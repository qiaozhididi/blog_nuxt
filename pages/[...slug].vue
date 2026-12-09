<template>
  <div class="h-screen w-full bg-black text-white overflow-hidden">
    <!-- Reveal Content：SSR 即渲染幻灯片结构，利于 SEO -->
    <div class="reveal theme-font-montserrat h-full w-full" ref="revealContainer">
      <div class="slides">
        
        <section 
          v-for="(slide, index) in config.slides" 
          :key="index"
          :data-slug="slide.slug"
          :style="slide.type !== 'projects' ? { background: slide.backgroundGradient || slide.backgroundColor } : {}"
        >
          
          <!-- Type: Hero -->
          <div v-if="slide.type === 'hero'" class="slide-content-wrapper">
            <h1 class="!text-3xl md:!text-7xl font-black mb-6 md:mb-8 tracking-tight relative z-10 text-center drop-shadow-2xl px-4">
              <span class="text-white break-words">
                {{ slide.title }}
              </span>
            </h1>
            <p class="text-sm md:text-2xl text-gray-200 mb-8 md:mb-12 relative z-10 fragment fade-up text-center font-light tracking-wide px-4">
              {{ slide.subtitle }}
            </p>
            <div v-if="slide.actionButton" class="relative z-10 fragment fade-up">
              <button @click.stop="handleHeroButtonClick(slide.actionButton.link)" class="btn-primary text-base md:text-lg px-6 py-2 md:px-8 md:py-3">
                {{ slide.actionButton.text }}
              </button>
            </div>
          </div>

          <!-- Type: Projects (Vertical Stack) -->
          <template v-else-if="slide.type === 'projects'">
            <!-- Cover Slide -->
            <section :data-slug="slide.cover?.slug" :style="{ background: slide.cover?.backgroundColor || '#111827' }">
              <div class="slide-content-wrapper">
                <h2 class="text-4xl md:text-6xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500 mb-6 md:mb-8 text-center">
                  {{ slide.cover?.title }}
                </h2>
                <p class="text-lg md:text-xl text-gray-400 text-center px-4">
                  {{ slide.cover?.subtitle }}
                </p>
                <div class="mt-8 md:mt-12 animate-bounce text-gray-500">
                  <Icon name="chevron-down" class="text-2xl md:text-3xl" />
                </div>
              </div>
            </section>

            <!-- Project Items -->
            <section 
              v-for="(item, itemIndex) in slide.items" 
              :key="itemIndex"
              :data-slug="item.slug"
              style="background: #1f2937"
            >
              <div class="slide-content-wrapper">
                <div class="flex flex-col lg:flex-row items-center justify-center gap-6 lg:gap-16 max-w-7xl mx-auto p-4 w-full min-h-screen lg:h-full lg:overflow-hidden">
                  <!-- Image Side -->
                  <div class="w-full lg:flex-1 flex justify-center items-center min-w-0">
                     <div class="relative group w-full max-w-[280px] md:max-w-md">
                       <div class="absolute -inset-1 bg-gradient-to-r from-pink-600 to-purple-600 rounded-xl blur opacity-20 group-hover:opacity-75 transition duration-1000 group-hover:duration-200"></div>
                       <img :src="resolvePath(item.image)" :alt="item.title" loading="lazy" decoding="async" class="relative w-full rounded-xl shadow-2xl object-cover transform transition duration-500 hover:scale-[1.02]" />
                     </div>
                  </div>
                  
                  <!-- Content Side -->
                  <div class="w-full lg:flex-1 text-center lg:text-left flex flex-col justify-center min-w-0">
                    <div class="flex items-center justify-center lg:justify-start gap-3 md:gap-4 mb-4 md:mb-6">
                      <div class="p-2 md:p-3 bg-gray-800 rounded-full shadow-lg">
                          <Icon :name="item.icon" class="text-2xl md:text-3xl text-purple-400" />
                      </div>
                      <h3 class="text-2xl md:text-4xl font-bold text-white">{{ item.title }}</h3>
                    </div>
                    <div class="prose prose-invert prose-sm md:prose-lg max-w-none mb-6 md:mb-8 mx-auto lg:mx-0">
                        <p class="text-gray-300 leading-relaxed text-base md:text-xl">
                          {{ item.text }}
                        </p>
                    </div>
                    <div class="flex justify-center lg:justify-start">
                        <button @click.stop="handleProjectClick(item.href)" class="btn-primary inline-flex items-center text-sm md:text-lg px-6 py-2 md:px-8 md:py-3">
                          <span>查看详情</span>
                        </button>
                    </div>
                  </div>
                </div>
              </div>
            </section>
          </template>

          <!-- Type: About -->
          <div v-else-if="slide.type === 'about'" class="slide-content-wrapper">
            <h2 class="text-3xl md:text-5xl font-bold mb-8 md:mb-12 text-white">{{ slide.title }}</h2>
            <div class="max-w-4xl mx-auto bg-gray-800/40 p-6 md:p-14 rounded-3xl backdrop-blur-md border border-gray-700/50 shadow-2xl mx-4">
              <p class="text-gray-200 text-base md:text-2xl leading-relaxed text-center md:text-left" v-html="slide.content"></p>
            </div>
          </div>

          <!-- Type: Contact -->
          <div v-else-if="slide.type === 'contact'" class="slide-content-wrapper">
            <h2 class="text-2xl md:text-4xl font-bold text-white mb-8 md:mb-10">{{ slide.title }}</h2>
            <div class="flex justify-center gap-6 md:gap-8 mb-12 md:mb-16">
              <a v-for="(link, lIndex) in slide.socialLinks" :key="lIndex" :href="link.href" :aria-label="link.name" target="_blank" class="text-gray-400 hover:text-white transition transform hover:scale-110">
                <Icon :name="link.icon" class="text-4xl md:text-5xl" />
              </a>
            </div>
            <p class="text-gray-500 text-xs md:text-base font-medium">
              {{ slide.copyright }}
            </p>
          </div>

          <!-- 首屏翻页提示（仅第一张幻灯片显示） -->
          <div v-if="index === 0" class="slide-nav-hint">
            <span class="hidden md:inline">向右探索</span>
            <Icon name="arrow-right" />
          </div>

        </section>

      </div>
    </div>

    <!-- 星际粒子星云背景：z-index 介于幻灯片背景与内容之间，pointer-events:none 不影响交互 -->
    <ParticleBackground />

    <!-- Reveal 客户端初始化前的遮罩：初始化完成或失败后移除 -->
    <div v-if="!revealReady" class="fixed inset-0 flex items-center justify-center bg-black z-50">
      <div v-if="initError" class="text-center px-4">
        <p class="text-red-500 text-xl mb-2">幻灯片加载失败</p>
        <p class="text-gray-400 text-sm break-all">{{ initError }}</p>
      </div>
      <div v-else class="animate-spin rounded-full h-16 w-16 border-t-2 border-b-2 border-purple-500"></div>
    </div>

    <!-- 移动端页面指示器（桌面端隐藏） -->
    <div v-if="config" class="mobile-page-indicator md:hidden">
      {{ currentIndex + 1 }} / {{ config.slides.length }}
    </div>

  </div>
</template>

<script setup lang="ts">
import { onMounted, nextTick, onUnmounted, watch } from 'vue';
import { useRoute, useRouter, onBeforeRouteUpdate } from 'vue-router';

// 仅引入 Reveal.js 的类型定义（不打包运行时代码）
// CSS + 运行时均改为 initReveal() 内动态 import，避免进主 CSS bundle（博客页不加载 reveal 样式与字体）
import type Reveal from 'reveal.js';

// 站点配置数据类型：根据 data/site-config.json 的结构定义
// 联合类型便于在模板中以 slide.type === 'projects' 做类型收窄
interface SlideItem {
  slug: string
  image: string
  icon: string
  title: string
  text: string
  href: string
}

interface SlideCover {
  slug: string
  title: string
  subtitle: string
  backgroundColor: string
}

interface SocialLink {
  icon: string
  name: string
  href: string
}

interface HeroSlide {
  type: 'hero'
  slug: string
  backgroundGradient?: string
  backgroundColor?: string
  title: string
  subtitle: string
  actionButton?: { text: string; link: string }
}

interface ProjectsSlide {
  type: 'projects'
  slug: string
  backgroundGradient?: string
  backgroundColor?: string
  cover?: SlideCover
  items: SlideItem[]
}

interface AboutSlide {
  type: 'about'
  slug: string
  backgroundGradient?: string
  backgroundColor?: string
  title: string
  content: string
}

interface ContactSlide {
  type: 'contact'
  slug: string
  backgroundGradient?: string
  backgroundColor?: string
  title: string
  socialLinks: SocialLink[]
  copyright: string
}

type Slide = HeroSlide | ProjectsSlide | AboutSlide | ContactSlide

interface SiteConfig {
  slides: Slide[]
}

// Reveal.js slidechanged 事件结构（@types/reveal.js 把 on 定义为 HTMLElement['addEventListener']，
// 缺少 indexh/indexv 字段，故在此精确化）
interface SlideChangedEvent extends Event {
  indexh: number
  indexv: number
  indexf?: number
  currentSlide?: HTMLElement
}

// 静态导入站点配置：SSG 下 useFetch 会因 baseURL 前缀在服务端取数据 404，
// 静态导入使 SSR/预渲染即可获得幻灯片数据（SEO + 无首屏 loading 闪烁）
// JSON 默认推断为字面量类型，用 as SiteConfig 收紧到结构化联合类型
import siteConfig from '~/data/site-config.json';

const route = useRoute();
const router = useRouter();

definePageMeta({
  key: 'blog-main',
  pageTransition: false, // 禁用页面过渡，避免 Reveal.js DOM 冲突
});

// 首页社交分享元信息：覆盖全局默认的 og:title/og:description
useHead({
  meta: [
    { property: 'og:title', content: '乔治弟弟_Blog' },
    { property: 'og:description', content: '探索代码的无限可能' },
  ],
})

function handleHeroButtonClick(link: string) {
  router.push(link);
}

function handleProjectClick(href: string) {
  if (href.startsWith('/') && !href.startsWith('//')) {
    router.push(href);
  } else {
    window.open(href, '_blank');
  }
}

const runtimeConfig = useRuntimeConfig();
function resolvePath(path: string) {
  if (path && path.startsWith('/') && !path.startsWith('http')) {
     return (runtimeConfig.app.baseURL.replace(/\/$/, '') + path);
  }
  return path;
}

// 站点配置通过文件顶部静态导入获取，无需运行时 fetch
const config = ref<SiteConfig>(siteConfig as SiteConfig);
// Reveal.js 客户端初始化状态：完成前显示 loading 遮罩。
// 幻灯片结构在 SSR 即渲染（保证 SEO），客户端初始化完成后移除遮罩避免裸露堆叠闪烁。
const revealReady = ref(false);
const initError = ref<string | null>(null);

let revealInstance: Reveal.Api | null = null;
const revealContainer = ref<HTMLElement | null>(null);
const currentIndex = ref(0);

// 处理路由更新（例如点击浏览器后退按钮）
// _from 为 vue-router NavigationGuard 签名要求的位置参数，下划线前缀标记故意未使用
onBeforeRouteUpdate((to, _from, next) => {
  if (!revealInstance || !config.value) {
    next();
    return;
  }

  const slugArray = Array.isArray(to.params.slug) ? to.params.slug : [to.params.slug || 'home'];
  const { h, v } = getIndicesFromSlug(slugArray as string[]);
  
  const current = revealInstance.getIndices();
  // 只有当目标幻灯片与当前不同时才跳转，避免循环
  if (current.h !== h || current.v !== v) {
    revealInstance.slide(h, v);
  }
  
  next();
});

onMounted(async () => {
  // 监听 config 变化，确保数据加载完成后再初始化
  watch(config, async (newConfig) => {
    if (newConfig) {
      await initReveal();
    }
  }, { immediate: true });
});

onUnmounted(() => {
  if (revealInstance) {
    // 必须调用 destroy() 清理 Reveal 绑定在 document 上的事件监听
    // （wheel/keydown/mousedown 等 9 个），否则 SPA 导航到其他页面后
    // 残留监听会捕获滚轮事件并触发 router.replace 跳回 PPT 页面
    revealInstance.destroy();
    revealInstance = null;
  }
  document.removeEventListener('mousedown', handleMouseDown);
  document.removeEventListener('mouseup', handleMouseUp);
});

// Helper: 根据 slug 获取 slide 索引
function getIndicesFromSlug(slugs: string[]) {
  if (!config.value || !config.value.slides) return { h: 0, v: 0 };
  
  const rootSlug = slugs[0] || 'home';
  const subSlug = slugs[1];

  let h = 0, v = 0;

  // 查找水平索引
  const hIndex = config.value.slides.findIndex((s: Slide) => s.slug === rootSlug);
  if (hIndex !== -1) {
    h = hIndex;
    const slide = config.value.slides[hIndex];
    
    // 如果有垂直子幻灯片
    if (subSlug && slide.type === 'projects') {
        // projects 类型比较特殊，第一个 section 是 cover，后面是 items
        // 我们的结构是:
        // section (h)
        //   section (cover, v=0) -> slug: cover
        //   section (item 1, v=1) -> slug: item.slug
        
        if (subSlug === 'cover') {
            v = 0;
        } else if (slide.items) {
            const itemIndex = slide.items.findIndex((item: SlideItem) => item.slug === subSlug);
            if (itemIndex !== -1) {
                v = itemIndex + 1; // +1 因为 cover 占了 v=0
            }
        }
    }
  }

  return { h, v };
}

// Helper: 根据索引获取 URL 路径
function getPathFromIndices(h: number, v: number) {
  if (!config.value || !config.value.slides) return '/';
  
  const slide = config.value.slides[h];
  if (!slide) return '/';

  const rootSlug = slide.slug || '';
  
  if (v > 0 && slide.type === 'projects' && slide.items) {
      // v=0 is cover (mapped to /projects)
      // v=1 is item[0] (mapped to /projects/slug)
      const item = slide.items[v - 1];
      if (item && item.slug) {
          return `/${rootSlug}/${item.slug}`;
      }
  }

  // 默认返回根 slug (例如 /projects, /about)
  // 如果是 home, 返回 /
  return rootSlug === 'home' ? '/' : `/${rootSlug}`;
}

// Variables for drag handling
let startX = 0;
let startY = 0;
let isDragging = false;
const DRAG_THRESHOLD = 50; // pixels

function handleMouseDown(e: MouseEvent) {
  // Ignore clicks on buttons or links to allow them to function
  if ((e.target as HTMLElement).closest('button, a')) return;
  
  startX = e.clientX;
  startY = e.clientY;
  isDragging = true;
}

function handleMouseUp(e: MouseEvent) {
  if (!isDragging) return;
  isDragging = false;
  
  const deltaX = e.clientX - startX;
  const deltaY = e.clientY - startY;
  
  // Determine dominant axis
  if (Math.abs(deltaX) > Math.abs(deltaY)) {
    // Horizontal
    if (Math.abs(deltaX) > DRAG_THRESHOLD) {
      if (deltaX > 0) {
        revealInstance?.left(); // Drag right -> go left (prev)
      } else {
        revealInstance?.right(); // Drag left -> go right (next)
      }
    }
  } else {
    // Vertical
    if (Math.abs(deltaY) > DRAG_THRESHOLD) {
       if (deltaY > 0) {
         revealInstance?.up(); // Drag down -> go up (prev)
       } else {
         revealInstance?.down(); // Drag up -> go down (next)
       }
    }
  }
}

async function initReveal() {
  await nextTick();
  
  // Retry mechanism for DOM element availability
  let retries = 0;
  while (!revealContainer.value && retries < 20) {
      await new Promise(r => setTimeout(r, 100));
      retries++;
  }

  if (!revealContainer.value) {
      initError.value = 'Reveal 容器未就绪';
      return;
  }
  
  setTimeout(async () => {
    // 确保组件没有被卸载
    if (!revealContainer.value) return;

    const revealEl = revealContainer.value;
    if (revealEl && !revealInstance) {
      try {
        // 动态导入 Reveal 样式：与 JS 一起在 PPT 页面按需加载，避免进主 CSS bundle
        // 博客页不加载 reveal.css + source-sans-pro 字体（2.1MB）
        // PPT 页面有 loading 遮罩，CSS 加载完才移除，无无样式闪烁
        await import('reveal.js/dist/reveal.css');
        await import('reveal.js/dist/theme/black.css');
        // Dynamic import for client-side only
        const Reveal = (await import('reveal.js')).default;
        const Markdown = (await import('reveal.js/plugin/markdown/markdown.esm.js')).default;

        // Check sections count
        const sectionCount = revealEl.querySelectorAll('.slides > section').length;
        if (sectionCount === 0) {
             initError.value = '未找到幻灯片内容';
             return;
        }

        // 根据当前路由计算初始 slide
        const slugArray = Array.isArray(route.params.slug) ? route.params.slug : [route.params.slug || 'home'];
        const { h, v } = getIndicesFromSlug(slugArray as string[]);

        // 初始化 Reveal 实例
        const deck = new Reveal(revealEl, {
            controls: true,
            progress: true,
            center: false, // 禁用垂直居中，让我们自己通过 CSS 控制布局
            hash: false, // 禁用默认 hash
            history: false, // 禁用默认 history，我们自己接管
            mouseWheel: true,
            transition: 'slide',
            plugins: [Markdown],
            touch: true,
            controlsTutorial: false,
            // Mobile Optimization
            width: "100%",
            height: "100%",
            margin: 0,
            minScale: 1.0,
            maxScale: 1.0,
            disableLayout: true, // 彻底禁用 Reveal 的尺寸计算，完全交给 CSS
        });

        // 保存实例
        revealInstance = deck;

        // 初始化
        await deck.initialize();
        
        // Force layout update
        deck.layout();
        
        // Add mouse drag listeners
        document.addEventListener('mousedown', handleMouseDown);
        document.addEventListener('mouseup', handleMouseUp);

        // 跳转到初始页面
        deck.slide(h, v);
        currentIndex.value = h;

        // 监听切换事件，更新 URL
        deck.on('slidechanged', (event) => {
            // Reveal.js 的 on 类型是 HTMLElement['addEventListener']，event 默认推断为 Event，
            // 缺少 indexh/indexv 字段，断言为 SlideChangedEvent 后访问
            const e = event as SlideChangedEvent;
            currentIndex.value = e.indexh;
            const h = e.indexh;
            const v = e.indexv;
            const newPath = getPathFromIndices(h, v);

            // 使用 router.replace 更新 URL
            if (route.path !== newPath) {
                 router.replace(newPath);
            }
        });

        // Reveal 初始化完成，移除 loading 遮罩
        revealReady.value = true;
      } catch (e) {
        console.error("Reveal initialization failed:", e);
        initError.value = e instanceof Error ? e.message : String(e);
      }
    }
  }, 100);
}
</script>

<style scoped>
/* 使用自定义类来控制内容居中，避免全局覆盖 section 导致 Reveal 计算错误 */
.slide-content-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  width: 100%;
  position: relative;
  z-index: 10;
}

/* 修复图片在 Reveal 中的默认样式 */
.reveal img {
    margin: 0;
    background: transparent;
    border: none;
    box-shadow: none;
}

/* 强制 section 全屏 */
:deep(.reveal .slides) {
    text-align: center;
    width: 100vw !important;
    height: 100vh !important;
    left: 0 !important;
    top: 0 !important;
    margin: 0 !important;
    transform: none !important; /* 禁用缩放，强制占满 */
}
:deep(.reveal .slides > section) {
    height: 100vh !important;
    width: 100vw !important;
    padding: 0 !important;
    top: 0 !important;
    left: 0 !important;
    margin: 0 !important;
    max-width: none !important; /* 覆盖 Reveal 默认的最大宽度限制 */
}
/* 修复 vertical stack 中的子 section */
:deep(.reveal .slides > section > section) {
    height: 100vh !important;
    width: 100vw !important;
    padding: 0 !important;
    top: 0 !important;
    left: 0 !important;
    margin: 0 !important;
}

/* 桌面端 Reveal controls 增强 */
:deep(.reveal .controls) {
  font-size: 24px;
}
:deep(.reveal .controls button) {
  opacity: 0.7;
  transition: opacity 0.2s;
}
:deep(.reveal .controls button:hover) {
  opacity: 1;
}

/* 移动端适配 */
@media (max-width: 767px) {
  :deep(.reveal) {
      overflow-y: auto !important;
      -webkit-overflow-scrolling: touch;
  }
  :deep(.reveal .slides) {
      height: auto !important;
      text-align: left;
      overflow: visible !important;
  }
  :deep(.reveal .slides > section) {
      height: auto !important;
      min-height: 100vh;
      margin-bottom: 0;
  }
  /* 移动端隐藏 Reveal 默认 controls（太小难点击，用底部指示器替代） */
  :deep(.reveal .controls) {
      display: none !important;
  }
  /* 移动端隐藏首屏翻页提示（用指示器替代） */
  .slide-nav-hint {
      display: none !important;
  }
}

/* 首屏翻页提示 */
.slide-nav-hint {
  position: absolute;
  bottom: 2rem;
  right: 2rem;
  color: rgba(255, 255, 255, 0.5);
  font-size: 0.875rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  z-index: 20;
  pointer-events: none;
  animation: hint-pulse 2s ease-in-out infinite;
}

@keyframes hint-pulse {
  0%, 100% { opacity: 0.5; transform: translateX(0); }
  50% { opacity: 1; transform: translateX(4px); }
}

/* 移动端页面指示器 */
.mobile-page-indicator {
  position: fixed;
  bottom: 1rem;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 0, 0, 0.5);
  color: white;
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.75rem;
  z-index: 100;
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  pointer-events: none;
}

/* 自定义动画 */
.animate-blob {
    animation: blob 7s infinite;
}
.animation-delay-2000 {
    animation-delay: 2s;
}
.animation-delay-4000 {
    animation-delay: 4s;
}
@keyframes blob {
    0% { transform: translate(0px, 0px) scale(1); }
    33% { transform: translate(30px, -50px) scale(1.1); }
    66% { transform: translate(-20px, 20px) scale(0.9); }
    100% { transform: translate(0px, 0px) scale(1); }
}
</style>