<template>
  <slot />
  <Toaster rich-colors position="top-right" :offset="16" />

  <!-- uu商城在线客服：所有前台页面右下角悬浮入口（后台 / setup 不显示） -->
  <template v-if="showCustomerService">
    <section
      v-if="customerServiceOpen"
      aria-label="在线客服窗口"
      class="fixed right-3 bottom-20 z-[60] flex h-[min(620px,calc(100dvh-6.5rem))] w-[min(400px,calc(100vw-1.5rem))] flex-col overflow-hidden rounded-2xl border bg-background shadow-2xl sm:right-5 sm:bottom-24"
    >
      <header class="flex shrink-0 items-center justify-between gap-3 border-b px-4 py-2.5">
        <span class="text-sm font-medium">在线客服</span>
        <span class="flex items-center gap-3 text-sm">
          <a
            href="https://cf-kefu-chat.uu59.workers.dev"
            target="_blank"
            rel="noopener noreferrer"
            class="text-muted-foreground underline-offset-4 hover:underline"
          >新窗口打开</a>
          <button
            type="button"
            aria-label="关闭在线客服"
            class="text-lg leading-none text-muted-foreground hover:text-foreground"
            @click="customerServiceOpen = false"
          >×</button>
        </span>
      </header>
      <iframe
        title="uu商城在线客服"
        src="https://cf-kefu-chat.uu59.workers.dev"
        class="min-h-0 w-full flex-1 border-0 bg-white"
        allow="clipboard-write"
      />
    </section>

    <button
      type="button"
      aria-label="联系客服"
      :aria-expanded="customerServiceOpen"
      class="fixed right-3 bottom-[max(0.75rem,env(safe-area-inset-bottom))] z-[60] flex items-center gap-2 rounded-full bg-[#ff4a1f] px-4 py-3 text-sm font-medium text-white shadow-[0_8px_24px_rgba(15,23,42,0.28)] transition hover:brightness-105 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#ff4a1f] sm:right-5 sm:bottom-[max(1.25rem,env(safe-area-inset-bottom))]"
      @click="customerServiceOpen = !customerServiceOpen"
    >
      <svg viewBox="0 0 24 24" class="size-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z" /></svg>
      <span>{{ customerServiceOpen ? "关闭客服" : "联系客服" }}</span>
    </button>
  </template>
</template>

<script setup lang="ts">
import { computed, ref } from "vue";
import { usePageContext } from "vike-vue/usePageContext";
import { Toaster } from "vue-sonner";
import "vue-sonner/style.css";
import "./tailwind.css";

const pageContext = usePageContext();
const customerServiceOpen = ref(false);
const showCustomerService = computed(
  () => !pageContext.routeParams?.adminPath && pageContext.urlPathname !== "/setup",
);
</script>
