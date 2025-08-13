<template>
  <div
    class="min-h-screen bg-gradient-to-br from-slate-900 via-purple-900 to-slate-900 flex items-center justify-center overflow-hidden relative"
  >
    <!-- 背景装饰元素 -->
    <div class="absolute inset-0 overflow-hidden">
      <div
        class="absolute -top-20 -right-20 w-40 h-40 sm:w-60 sm:h-60 lg:w-80 lg:h-80 bg-purple-500 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-pulse"
      ></div>
      <div
        class="absolute -bottom-20 -left-20 w-40 h-40 sm:w-60 sm:h-60 lg:w-80 lg:h-80 bg-blue-500 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-pulse delay-1000"
      ></div>
      <div
        class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-48 h-48 sm:w-72 sm:h-72 lg:w-96 lg:h-96 bg-indigo-500 rounded-full mix-blend-multiply filter blur-xl opacity-10 animate-pulse delay-500"
      ></div>
    </div>

    <!-- 星空效果 -->
    <div class="absolute inset-0">
      <div
        v-for="star in stars"
        :key="star.id"
        :class="star.class"
        :style="{
          left: star.left + '%',
          top: star.top + '%',
          animationDelay: star.delay + 's',
        }"
        class="absolute w-1 h-1 bg-white rounded-full animate-pulse opacity-60"
      ></div>
    </div>

    <!-- 主要内容 -->
    <div
      class="relative z-10 text-center px-4 sm:px-6 max-w-xs sm:max-w-2xl lg:max-w-4xl mx-auto"
    >
      <!-- Logo/图标 -->
      <div
        class="mb-4 sm:mb-6 lg:mb-8 animate-fade-in-up"
        style="animation-delay: 0.2s"
      >
        <div
          class="w-16 h-16 sm:w-20 sm:h-20 lg:w-24 lg:h-24 mx-auto mb-3 sm:mb-4 lg:mb-6 bg-gradient-to-r from-purple-400 to-blue-400 rounded-full flex items-center justify-center shadow-2xl"
        >
          <svg
            class="w-8 h-8 sm:w-10 sm:h-10 lg:w-12 lg:h-12 text-white"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M13 10V3L4 14h7v7l9-11h-7z"
            ></path>
          </svg>
        </div>
      </div>

      <!-- 主标题 -->
      <h1
        class="text-3xl sm:text-4xl md:text-5xl lg:text-7xl font-bold text-white mb-3 sm:mb-4 lg:mb-6 animate-fade-in-up"
        style="animation-delay: 0.4s"
      >
        <span
          class="bg-gradient-to-r from-purple-400 via-pink-400 to-blue-400 bg-clip-text text-transparent"
        >
          欢迎来到
        </span>
        <br />
        <span class="text-white">未来世界</span>
      </h1>

      <!-- 副标题 -->
      <p
        class="text-sm sm:text-lg md:text-xl lg:text-2xl text-gray-300 mb-4 sm:mb-6 lg:mb-8 leading-relaxed animate-fade-in-up"
        style="animation-delay: 0.6s"
      >
        探索无限可能，创造非凡体验
        <br />
        <span class="text-purple-300">让科技点亮生活的每一个瞬间</span>
      </p>

      <!-- 按钮组 -->
      <div
        class="flex flex-col sm:flex-row gap-3 sm:gap-4 justify-center items-center animate-fade-in-up"
        style="animation-delay: 0.8s"
      >
        <button
          @click="handleStart"
          class="group relative px-6 py-3 sm:px-8 sm:py-4 bg-gradient-to-r from-purple-500 to-blue-500 text-white font-semibold rounded-full shadow-2xl hover:shadow-purple-500/25 transition-all duration-300 transform hover:scale-105 hover:-translate-y-1 text-sm sm:text-base"
        >
          <span class="relative z-10">开始探索</span>
          <div
            class="absolute inset-0 bg-gradient-to-r from-purple-600 to-blue-600 rounded-full opacity-0 group-hover:opacity-100 transition-opacity duration-300"
          ></div>
        </button>

        <button
          @click="handleLearnMore"
          class="px-6 py-3 sm:px-8 sm:py-4 border-2 border-purple-400 text-purple-300 font-semibold rounded-full hover:bg-purple-400 hover:text-white transition-all duration-300 transform hover:scale-105 text-sm sm:text-base"
        >
          了解更多
        </button>
      </div>

      <!-- 特性展示 -->
      <div
        class="mt-8 sm:mt-12 lg:mt-16 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6 lg:gap-8 animate-fade-in-up"
        style="animation-delay: 1s"
      >
        <div
          v-for="feature in features"
          :key="feature.id"
          class="bg-white/10 backdrop-blur-sm rounded-2xl p-4 sm:p-6 border border-white/20 hover:bg-white/20 transition-all duration-300 transform hover:scale-105"
        >
          <div
            class="w-10 h-10 sm:w-12 sm:h-12 bg-gradient-to-r from-purple-400 to-blue-400 rounded-lg flex items-center justify-center mb-3 sm:mb-4 mx-auto"
          >
            <component
              :is="feature.icon"
              class="w-5 h-5 sm:w-6 sm:h-6 text-white"
            />
          </div>
          <h3 class="text-lg sm:text-xl font-semibold text-white mb-2">
            {{ feature.title }}
          </h3>
          <p class="text-gray-300 text-xs sm:text-sm">
            {{ feature.description }}
          </p>
        </div>
      </div>

      <!-- 滚动提示 -->
      <div class="mt-8 sm:mt-12 lg:mt-16 animate-bounce">
        <svg
          class="w-5 h-5 sm:w-6 sm:h-6 text-purple-300 mx-auto"
          fill="none"
          stroke="currentColor"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M19 14l-7 7m0 0l-7-7m7 7V3"
          ></path>
        </svg>
        <p class="text-purple-300 text-xs sm:text-sm mt-2">向下滚动探索更多</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

// 星空数据
const stars = ref([]);

// 特性数据
const features = ref([
  {
    id: 1,
    title: "创新设计",
    description: "前沿的用户界面设计，带来极致的视觉体验",
    icon: "SparklesIcon",
  },
  {
    id: 2,
    title: "智能交互",
    description: "基于AI的智能交互系统，让操作更加直观",
    icon: "CpuChipIcon",
  },
  {
    id: 3,
    title: "无缝体验",
    description: "跨平台无缝体验，随时随地享受服务",
    icon: "DevicePhoneMobileIcon",
  },
]);

// 图标组件
const SparklesIcon = {
  template: `<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"></path></svg>`,
};

const CpuChipIcon = {
  template: `<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z"></path></svg>`,
};

const DevicePhoneMobileIcon = {
  template: `<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.5 1.5H8.25A2.25 2.25 0 006 3.75v16.5a2.25 2.25 0 002.25 2.25h7.5A2.25 2.25 0 0018 20.25V3.75a2.25 2.25 0 00-2.25-2.25H13.5m-3 0V3h3V1.5m-3 0h3m-3 18.75h3"></path></svg>`,
};

// 生成星空
const generateStars = () => {
  for (let i = 0; i < 50; i++) {
    stars.value.push({
      id: i,
      left: Math.random() * 100,
      top: Math.random() * 100,
      delay: Math.random() * 3,
      class: Math.random() > 0.5 ? "animate-pulse" : "animate-ping",
    });
  }
};

// 事件处理
const handleStart = () => {
  console.log("开始探索");
  // 这里可以添加路由跳转或其他逻辑
};

const handleLearnMore = () => {
  console.log("了解更多");
  // 这里可以添加更多信息展示逻辑
};

onMounted(() => {
  generateStars();
});
</script>

<style scoped>
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.8s ease-out forwards;
  opacity: 0;
}

/* 自定义滚动条 */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.1);
}

::-webkit-scrollbar-thumb {
  background: linear-gradient(to bottom, #8b5cf6, #3b82f6);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(to bottom, #7c3aed, #2563eb);
}

/* 针对800x600的特殊优化 */
@media (max-width: 900px) and (max-height: 700px) {
  .animate-fade-in-up {
    animation-duration: 0.6s;
  }

  /* 确保内容不会溢出 */
  .min-h-screen {
    min-height: 600px;
    height: 600px;
    overflow-y: auto;
  }
}

/* 针对非常小的屏幕进一步优化 */
@media (max-width: 480px) {
  .min-h-screen {
    padding: 1rem 0;
  }
}
</style>
