<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

// Three.js 星际星云粒子背景
// 结构：主星云（螺旋星系 Points）+ 远景星野 + 鼠标彗星光点
// 交互：相机视差跟随 + 鼠标引力涟漪（shader uniform）+ 彗星弹性跟随
// 仅在 PPT/首页（pages/[...slug].vue）按需挂载，three 通过动态 import 加载

const canvasRef = ref<HTMLCanvasElement | null>(null)

let cleanup: (() => void) | null = null

onMounted(async () => {
  if (!canvasRef.value) return
  try {
    const THREE = await import('three')
    cleanup = createScene(THREE, canvasRef.value)
  } catch (e) {
    // WebGL 不可用（极老浏览器/驱动禁用）时静默降级为透明背景
    console.warn('ParticleBackground: WebGL 初始化失败', e)
  }
})

onUnmounted(() => {
  cleanup?.()
  cleanup = null
})

// 粒子数随屏幕面积缩放，限制上限保护低端设备
function getParticleCount() {
  const area = window.innerWidth * window.innerHeight
  return Math.min(6000, Math.max(1200, Math.floor(area / 350)))
}

function createScene(THREE: typeof import('three'), canvas: HTMLCanvasElement) {
  const renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: false })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setSize(window.innerWidth, window.innerHeight)

  const scene = new THREE.Scene()
  const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 200)
  camera.position.set(0, 2.2, 7.5)
  camera.lookAt(0, 0, 0)

  // ---------- 主星云：螺旋星系 ----------
  const COUNT = getParticleCount()
  const ARMS = 3 // 旋臂数量
  const RADIUS = 5 // 星系半径
  const SPIN = 1.8 // 旋臂扭转系数
  const positions = new Float32Array(COUNT * 3)
  const colors = new Float32Array(COUNT * 3)
  const sizes = new Float32Array(COUNT)
  const phases = new Float32Array(COUNT)

  // 靛蓝 → 紫 → 青 配色：内圈亮青白，中圈紫，外圈靛蓝
  const innerColor = new THREE.Color('#a5f3fc')
  const midColor = new THREE.Color('#c084fc')
  const outerColor = new THREE.Color('#6366f1')
  const tmpColor = new THREE.Color()

  for (let i = 0; i < COUNT; i++) {
    // 接近均匀分布（指数 0.9 略偏内圈），避免粒子在中心堆叠成光斑
    const r = Math.pow(Math.random(), 0.9) * RADIUS
    const t = r / RADIUS
    const armAngle = ((i % ARMS) / ARMS) * Math.PI * 2
    const spinAngle = r * SPIN
    // 随机散布：收紧幅度让旋臂结构清晰，越靠外越松散
    const spread = 0.25 + t * 0.8
    const dx = (Math.random() - 0.5) * spread
    const dy = (Math.random() - 0.5) * spread * 0.5
    const dz = (Math.random() - 0.5) * spread

    positions[i * 3] = Math.cos(armAngle + spinAngle) * r + dx
    positions[i * 3 + 1] = dy
    positions[i * 3 + 2] = Math.sin(armAngle + spinAngle) * r + dz

    // 内圈 → 中圈 → 外圈 三段渐变混色
    if (t < 0.5) tmpColor.lerpColors(innerColor, midColor, t * 2)
    else tmpColor.lerpColors(midColor, outerColor, (t - 0.5) * 2)
    // 少量白色粒子充当"亮星"
    if (Math.random() < 0.05) tmpColor.set('#ffffff')
    colors[i * 3] = tmpColor.r
    colors[i * 3 + 1] = tmpColor.g
    colors[i * 3 + 2] = tmpColor.b

    sizes[i] = 1.0 + Math.random() * 2.5
    phases[i] = Math.random() * Math.PI * 2
  }

  const geometry = new THREE.BufferGeometry()
  geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  geometry.setAttribute('aColor', new THREE.BufferAttribute(colors, 3))
  geometry.setAttribute('aSize', new THREE.BufferAttribute(sizes, 1))
  geometry.setAttribute('aPhase', new THREE.BufferAttribute(phases, 1))

  // 顶点着色器：鼠标引力 + 相位闪烁 + 尺寸衰减
  const vertexShader = /* glsl */ `
    attribute vec3 aColor;
    attribute float aSize;
    attribute float aPhase;
    uniform float uTime;
    uniform vec3 uMouse;
    uniform float uMouseStrength;
    varying vec3 vColor;
    varying float vGlow;

    void main() {
      vec3 pos = position;
      // 鼠标引力：指数衰减，越靠近引力越强，粒子被轻微吸引
      float dist = distance(pos, uMouse);
      float influence = uMouseStrength * exp(-dist * dist * 0.12);
      pos += (uMouse - pos) * influence * 0.35;

      vec4 mvPosition = modelViewMatrix * vec4(pos, 1.0);
      // 尺寸随深度衰减 + 相位闪烁（呼吸感）
      float twinkle = 0.75 + 0.35 * sin(uTime * 1.5 + aPhase);
      gl_PointSize = aSize * twinkle * (110.0 / -mvPosition.z);
      gl_Position = projectionMatrix * mvPosition;
      vColor = aColor;
      vGlow = influence;
    }
  `

  // 片元着色器：柔和圆点光晕，靠近鼠标时提亮
  const fragmentShader = /* glsl */ `
    varying vec3 vColor;
    varying float vGlow;

    void main() {
      float d = distance(gl_PointCoord, vec2(0.5));
      // 中心亮核 + 外围光晕的径向衰减（低透明度，避免 additive 叠加过曝）
      float core = smoothstep(0.5, 0.0, d);
      float alpha = pow(core, 3.0);
      vec3 color = vColor * (0.85 + vGlow * 1.2);
      gl_FragColor = vec4(color, alpha * (0.32 + vGlow * 0.5));
    }
  `

  const material = new THREE.ShaderMaterial({
    uniforms: {
      uTime: { value: 0 },
      uMouse: { value: new THREE.Vector3(999, 999, 999) },
      uMouseStrength: { value: 0 },
    },
    vertexShader,
    fragmentShader,
    transparent: true,
    depthWrite: false,
    blending: THREE.AdditiveBlending,
  })

  const galaxy = new THREE.Points(geometry, material)
  // 静态倾斜：接近俯视角度展示旋臂结构，避免侧视聚成一条光带
  galaxy.rotation.x = -0.9
  scene.add(galaxy)

  // ---------- 远景星野：静态白色星点增加纵深 ----------
  const STAR_COUNT = 700
  const starPositions = new Float32Array(STAR_COUNT * 3)
  for (let i = 0; i < STAR_COUNT; i++) {
    // 分布在半径 25~55 的球壳内，避免与主星云重叠
    const r = 25 + Math.random() * 30
    const theta = Math.random() * Math.PI * 2
    const phi = Math.acos(2 * Math.random() - 1)
    starPositions[i * 3] = r * Math.sin(phi) * Math.cos(theta)
    starPositions[i * 3 + 1] = r * Math.cos(phi)
    starPositions[i * 3 + 2] = r * Math.sin(phi) * Math.sin(theta)
  }
  const starGeometry = new THREE.BufferGeometry()
  starGeometry.setAttribute('position', new THREE.BufferAttribute(starPositions, 3))
  const starMaterial = new THREE.PointsMaterial({
    color: new THREE.Color('#e0e7ff'),
    size: 0.6,
    sizeAttenuation: true,
    transparent: true,
    opacity: 0.7,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
  })
  const stars = new THREE.Points(starGeometry, starMaterial)
  scene.add(stars)

  // ---------- 鼠标彗星：单粒子光点弹性跟随 ----------
  const cometGeometry = new THREE.BufferGeometry()
  cometGeometry.setAttribute('position', new THREE.BufferAttribute(new Float32Array(3), 3))
  cometGeometry.setAttribute('aColor', new THREE.BufferAttribute(new Float32Array([0.65, 0.9, 1]), 3))
  cometGeometry.setAttribute('aSize', new THREE.BufferAttribute(new Float32Array([22]), 1))
  cometGeometry.setAttribute('aPhase', new THREE.BufferAttribute(new Float32Array([0]), 1))
  const cometMaterial = material.clone()
  // 彗星独立 uniforms，避免与星云共享引力参数
  cometMaterial.uniforms = {
    uTime: { value: 0 },
    uMouse: { value: new THREE.Vector3(999, 999, 999) },
    uMouseStrength: { value: 0 },
  }
  const comet = new THREE.Points(cometGeometry, cometMaterial)
  scene.add(comet)

  // ---------- 鼠标状态 ----------
  const mouseNDC = new THREE.Vector2(0, 0)
  const mouseTarget = new THREE.Vector3()
  // 彗星初始置于远处，鼠标首次移动前不出现在星系中心（防止中心过曝）
  const cometPos = new THREE.Vector3(999, 999, 999)
  let mouseActive = false
  let lastMoveTime = 0

  function onMouseMove(e: MouseEvent) {
    mouseNDC.set((e.clientX / window.innerWidth) * 2 - 1, -(e.clientY / window.innerHeight) * 2 + 1)
    mouseActive = true
    lastMoveTime = performance.now()
  }

  function onResize() {
    camera.aspect = window.innerWidth / window.innerHeight
    camera.updateProjectionMatrix()
    renderer.setSize(window.innerWidth, window.innerHeight)
  }

  window.addEventListener('mousemove', onMouseMove, { passive: true })
  window.addEventListener('resize', onResize)

  // 将屏幕 NDC 坐标投射到 z=0 平面，得到鼠标在星云所在平面的世界坐标
  function projectMouse() {
    const vec = new THREE.Vector3(mouseNDC.x, mouseNDC.y, 0.5).unproject(camera)
    const dir = vec.sub(camera.position).normalize()
    const dist = -camera.position.z / dir.z
    mouseTarget.copy(camera.position).add(dir.multiplyScalar(dist))
  }

  // ---------- 渲染循环 ----------
  const startTime = performance.now()
  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  let rafId = 0
  let running = true

  function renderFrame(elapsed: number) {
    // 星系缓慢自转 + 星野反向微转
    galaxy.rotation.y = elapsed * 0.06
    stars.rotation.y = -elapsed * 0.015

    // 相机视差：鼠标驱动轻微偏移（lerp 平滑）
    camera.position.x += (mouseNDC.x * 1.2 - camera.position.x) * 0.05
    camera.position.y += (2.2 + mouseNDC.y * 0.8 - camera.position.y) * 0.05
    camera.lookAt(0, 0, 0)

    projectMouse()
    // 引力强度：移动时增强，静止 1.5s 后衰减（统一用 performance.now 计时）
    const targetStrength = mouseActive && performance.now() - lastMoveTime < 1500 ? 1 : 0
    material.uniforms.uMouseStrength.value += (targetStrength - material.uniforms.uMouseStrength.value) * 0.06
    material.uniforms.uMouse.value.lerp(mouseTarget, 0.12)
    material.uniforms.uTime.value = elapsed

    // 彗星弹性跟随鼠标
    cometPos.lerp(mouseActive ? mouseTarget : cometPos, 0.18)
    const posAttr = cometGeometry.getAttribute('position') as import('three').BufferAttribute
    posAttr.setXYZ(0, cometPos.x, cometPos.y, cometPos.z)
    posAttr.needsUpdate = true
    cometMaterial.uniforms.uTime.value = elapsed

    renderer.render(scene, camera)
  }

  function loop() {
    if (!running) return
    renderFrame((performance.now() - startTime) / 1000)
    rafId = requestAnimationFrame(loop)
  }

  function onVisibility() {
    // 页面隐藏时暂停 rAF 省电，回到页面时继续
    if (document.hidden) {
      running = false
      cancelAnimationFrame(rafId)
    } else if (!running) {
      running = true
      loop()
    }
  }

  if (reducedMotion) {
    // 尊重系统"减少动态"设置：只渲染静态一帧
    renderFrame(0)
  } else {
    document.addEventListener('visibilitychange', onVisibility)
    loop()
  }

  // ---------- 清理 ----------
  return () => {
    running = false
    cancelAnimationFrame(rafId)
    document.removeEventListener('visibilitychange', onVisibility)
    window.removeEventListener('mousemove', onMouseMove)
    window.removeEventListener('resize', onResize)
    geometry.dispose()
    starGeometry.dispose()
    cometGeometry.dispose()
    material.dispose()
    starMaterial.dispose()
    cometMaterial.dispose()
    renderer.dispose()
  }
}
</script>

<template>
  <!-- z-index 介于幻灯片背景与文字内容之间；screen 混合模式让粒子叠加在深色渐变上发光 -->
  <canvas ref="canvasRef" class="fixed inset-0 z-[1] pointer-events-none" style="mix-blend-mode: screen" aria-hidden="true" />
</template>
