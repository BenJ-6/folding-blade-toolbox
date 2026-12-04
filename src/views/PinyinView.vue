<script setup lang="ts">
import PageHeader from "@/components/PageHeader.vue";
import PinyinTool from "@/components/PinyinTool.vue";
</script>

<template>
  <section class="mx-auto w-full max-w-[1180px]">
    <PageHeader
      title="中文转拼音"
      description="输入中文，实时查看带声调、数字声调、无声调拼音与首字母缩写"
    />

    <PinyinTool />
  </section>
</template>
