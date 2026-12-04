<script setup lang="ts">
import { computed, ref } from "vue";
import { Copy, Eraser, Languages, Wand2 } from "lucide-vue-next";
import { pinyin } from "pinyin-pro";
import { useToast } from "@/composables/useToast";
import { copyText } from "@/lib/clipboard";

const { notify } = useToast();

const input = ref("");
const surnameMode = ref(false);
const vMode = ref(false);

const converted = computed(() => {
  const text = input.value.trim();
  if (!text) {
    return null;
  }
  const options = {
    mode: surnameMode.value ? ("surname" as const) : ("normal" as const),
    nonZh: "consecutive" as const,
  };
  return {
    tone: pinyin(text, { ...options, toneType: "symbol" }),
    number: pinyin(text, { ...options, toneType: "num" }),
    plain: pinyin(text, { ...options, toneType: "none", v: vMode.value }),
    first: pinyin(text, { ...options, pattern: "first", toneType: "none", v: vMode.value }),
    chars: pinyin(text, { ...options, type: "all", toneType: "symbol" }),
  };
});

const outputRows = computed(() => {
  const data = converted.value;
  if (!data) {
    return [];
  }
  return [
    { label: "带声调拼音", value: data.tone },
    { label: "数字声调", value: data.number },
    { label: "无声调拼音", value: data.plain },
    { label: "首字母缩写", value: data.first },
  ];
});

const charRows = computed(() => {
  const data = converted.value;
  if (!data) {
    return [];
  }
  return data.chars.map((item) => ({
    char: item.origin.trim(),
    pinyin: item.isZh ? item.pinyin : "",
    isZh: item.isZh,
  }));
});

const chineseCount = computed(() => charRows.value.filter((item) => item.isZh).length);

function loadSample(): void {
  input.value = "折刀雀工具箱，本地处理更安心。";
  notify("已填入示例内容");
}

function clear(): void {
  input.value = "";
}

async function copy(value: string, label: string): Promise<void> {
  const ok = await copyText(value);
  notify(ok ? `${label}已复制` : "复制失败，请重试");
}

async function copyAll(): Promise<void> {
  const data = converted.value;
  if (!data) {
    return;
  }
  const text = [
    `带声调：${data.tone}`,
    `数字声调：${data.number}`,
    `无声调：${data.plain}`,
    `首字母：${data.first}`,
  ].join("\n");
  await copy(text, "全部结果");
}
</script>

<template>
  <div class="flex flex-col gap-5">
    <section class="overflow-hidden rounded-2xl border border-line bg-surface shadow-card">
      <header
        class="flex flex-wrap items-center justify-between gap-3 border-b border-line px-5 py-4"
      >
        <h2 class="flex items-center gap-2 text-sm font-semibold">
          <Languages :size="17" class="text-brand" />
          输入文本
        </h2>
        <div class="flex items-center gap-3">
          <button
            type="button"
            class="inline-flex items-center gap-1 text-[11.5px] text-ink-3 transition-colors hover:text-brand"
            @click="loadSample"
          >
            <Wand2 :size="13" />
            示例
          </button>
          <button
            type="button"
            class="inline-flex items-center gap-1 text-[11.5px] text-ink-3 transition-colors hover:text-danger disabled:opacity-40"
            :disabled="!input"
            @click="clear"
          >
            <Eraser :size="13" />
            清空
          </button>
        </div>
      </header>

      <div class="px-5 pt-4 pb-5">
        <textarea
          v-model="input"
          rows="3"
          spellcheck="false"
          class="field min-h-[84px] resize-y leading-[1.7]"
          placeholder="输入中文，拼音会实时显示在下方的「拼音结果」中…"
        />
        <div class="mt-3 flex flex-wrap items-center gap-4">
          <label class="inline-flex cursor-pointer items-center gap-2 text-[11.5px] text-ink-2">
            <input v-model="surnameMode" type="checkbox" class="size-3.5 accent-brand" />
            姓氏优先读音
          </label>
          <label class="inline-flex cursor-pointer items-center gap-2 text-[11.5px] text-ink-2">
            <input v-model="vMode" type="checkbox" class="size-3.5 accent-brand" />
            ü 写作 v
          </label>
          <span class="ml-auto text-[11px] text-ink-3 tabular-nums">{{ chineseCount }} 个汉字</span>
        </div>
      </div>
    </section>

    <div class="grid grid-cols-2 items-start gap-5 max-[980px]:grid-cols-1">
      <section class="overflow-hidden rounded-2xl border border-line bg-surface shadow-card">
        <header class="flex items-center justify-between gap-3 border-b border-line px-5 py-4">
          <h2 class="flex items-center gap-2 text-sm font-semibold">
            <Languages :size="16" class="text-brand" />
            拼音结果
          </h2>
          <button
            v-if="converted"
            type="button"
            class="inline-flex items-center gap-1 text-[11.5px] text-ink-3 transition-colors hover:text-brand"
            @click="copyAll"
          >
            <Copy :size="13" />
            复制全部
          </button>
        </header>

        <div class="flex flex-col gap-2.5 px-5 pt-4 pb-5">
          <template v-if="converted">
            <div
              v-for="row in outputRows"
              :key="row.label"
              class="flex items-start justify-between gap-3 rounded-lg border border-line bg-surface-2 px-3 py-2"
            >
              <div class="min-w-0">
                <p class="text-[10.5px] text-ink-3">{{ row.label }}</p>
                <p class="mt-0.5 font-mono text-[12px] font-medium break-all text-ink-2">
                  {{ row.value }}
                </p>
              </div>
              <button
                type="button"
                class="mt-0.5 grid size-7 shrink-0 place-items-center rounded-md text-ink-3 transition-colors hover:bg-surface-3 hover:text-brand"
                :title="`复制${row.label}`"
                @click="copy(row.value, row.label)"
              >
                <Copy :size="13" />
              </button>
            </div>
          </template>
          <p v-else class="text-[11.5px] text-ink-3">输入中文后显示对应拼音</p>
        </div>
      </section>

      <section class="overflow-hidden rounded-2xl border border-line bg-surface shadow-card">
        <header class="border-b border-line px-5 py-4">
          <h2 class="flex items-center gap-2 text-sm font-semibold">
            <Languages :size="16" class="text-brand" />
            逐字对照
          </h2>
        </header>

        <div class="px-5 pt-4 pb-5">
          <div v-if="charRows.length" class="flex flex-wrap gap-2">
            <div
              v-for="(item, index) in charRows"
              :key="index"
              class="flex max-w-[88px] min-w-[52px] flex-col items-center rounded-lg border border-line bg-surface-2 px-2 py-2"
            >
              <span class="max-w-full truncate text-[15px] font-medium text-ink">
                {{ item.char || "·" }}
              </span>
              <span
                class="mt-0.5 max-w-full truncate font-mono text-[11px]"
                :class="item.isZh ? 'text-brand' : 'text-ink-3'"
              >
                {{ item.pinyin || "—" }}
              </span>
            </div>
          </div>
          <p v-else class="text-[11.5px] text-ink-3">输入中文后显示每个汉字的读音</p>
        </div>
      </section>
    </div>
  </div>
</template>
