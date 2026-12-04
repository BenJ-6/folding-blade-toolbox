<script setup lang="ts">
import {
  AppWindow,
  ArrowUpRight,
  Droplets,
  FileDown,
  FileText,
  Images,
  Languages,
  Palette,
  QrCode,
  RefreshCw,
  Scaling,
  ScanSearch,
  Terminal,
} from "lucide-vue-next";
import LocalBadge from "@/components/LocalBadge.vue";

const tools = [
  {
    to: "/compress",
    name: "图片压缩",
    description: "批量压缩 JPG、PNG、GIF，在画质与体积之间自由平衡。",
    icon: FileDown,
  },
  {
    to: "/resize",
    name: "调整图片大小",
    description: "按百分比、固定尺寸、最长边或裁剪批量调整图片尺寸。",
    icon: Scaling,
  },
  {
    to: "/convert",
    name: "格式转换",
    description: "JPG、PNG、GIF、SVG 互转，支持透明背景与矢量化。",
    icon: RefreshCw,
  },
  {
    to: "/watermark",
    name: "批量加水印",
    description: "文字或 Logo 水印，支持九宫格定位、平铺、旋转与透明度。",
    icon: Droplets,
  },
  {
    to: "/pdf",
    name: "图片转 PDF",
    description: "多张图片按顺序合并成 PDF，支持 A4 页面、页边距与质量调节。",
    icon: FileText,
  },
  {
    to: "/stitch",
    name: "长图拼接",
    description: "按顺序拼成纵向长图、横向长图或网格拼图，输出 PNG。",
    icon: Images,
  },
  {
    to: "/metadata",
    name: "图片信息",
    description: "查看尺寸与 EXIF 信息，一键清除拍摄设备、GPS 等元数据。",
    icon: ScanSearch,
  },
  {
    to: "/qrcode",
    name: "二维码",
    description: "生成自定义样式二维码，或从图片与摄像头中识别。",
    icon: QrCode,
  },
  {
    to: "/color",
    name: "颜色工具",
    description: "调色盘、渐变生成、对比度检查与图片取色。",
    icon: Palette,
  },
  {
    to: "/icon",
    name: "图标提取",
    description: "从 EXE、DLL、ICO 文件中提取内嵌图标，导出 PNG 或 ICO。",
    icon: AppWindow,
  },
  {
    to: "/pinyin",
    name: "中文转拼音",
    description: "把中文实时转换成带声调、无声调拼音或首字母缩写，并逐字对照。",
    icon: Languages,
  },
  {
    to: "/devtools",
    name: "开发工具",
    description: "解析 JWT、格式化 JSON，Base64 / URL 编解码、时间戳与哈希。",
    icon: Terminal,
  },
];
</script>

<template>
  <section class="mx-auto w-full max-w-[1180px]">
    <header
      class="relative mb-5 overflow-hidden rounded-2xl border border-line bg-surface px-7 py-8 shadow-card"
    >
      <div
        class="pointer-events-none absolute -top-24 -right-16 size-[260px] rounded-full bg-brand-gradient opacity-[0.13] blur-2xl"
      />
      <div class="relative">
        <div class="mb-4 flex items-center gap-3">
          <img src="/toolbox-logo.svg" alt="" width="40" height="40" class="rounded-[10px]" />
          <div>
            <p class="text-[11px] font-semibold tracking-[0.1em] text-ink-3">桌面工具集</p>
            <h1 class="text-[23px] font-bold tracking-[-0.02em]">折刀雀工具箱</h1>
          </div>
        </div>
        <p class="max-w-[560px] text-[13.5px] leading-[1.8] text-ink-2">
          一个持续扩展的多功能工具箱，图片、二维码、编码等常用处理都内置在应用里。
        </p>
        <div class="mt-4 flex flex-wrap items-center gap-2.5">
          <LocalBadge />
          <span class="text-[12px] leading-relaxed text-ink-3">
            带此标记的工具，所有处理都在你的电脑上完成。
          </span>
        </div>
      </div>
    </header>

    <p class="px-1 pb-2 text-[11px] font-semibold tracking-[0.08em] text-ink-3">全部工具</p>

    <div class="grid grid-cols-2 gap-4 max-[860px]:grid-cols-1">
      <RouterLink
        v-for="tool in tools"
        :key="tool.to"
        :to="tool.to"
        class="group flex items-start gap-4 rounded-xl border border-line bg-surface p-5 no-underline shadow-card transition-colors hover:border-line-strong hover:bg-surface-2"
      >
        <span
          class="flex size-10 shrink-0 items-center justify-center rounded-[10px] bg-brand-soft text-brand"
        >
          <component :is="tool.icon" :size="19" />
        </span>
        <span class="min-w-0 flex-1">
          <span class="mb-1 flex items-center gap-1.5 text-[14px] font-semibold text-ink">
            {{ tool.name }}
            <ArrowUpRight
              :size="14"
              class="text-ink-3 opacity-0 transition-opacity group-hover:opacity-100"
            />
          </span>
          <span class="block text-[12.5px] leading-[1.7] text-ink-3">{{ tool.description }}</span>
        </span>
      </RouterLink>
    </div>
  </section>
</template>
