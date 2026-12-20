<template>
  <v-sheet
    id="0"
    class="d-flex justify-center align-center text-center flex-column"
    color="primary"
    min-height="600"
  >
    <div class="text-h3 font-weight-medium mb-5">
      全能书签网
    </div>

    <div class="text-h6 font-weight-light mb-5" style="max-width: 560px;">
      一站式在线工具箱，集书签管理、随手记、笔记、RSS阅读器、文件中转、密码管理、OCR识别、热榜、TXT电子书、数据抓取、网站状态监控等功能于一体，通过插件广场自由定制，全面提升你的在线效率。
    </div>

    <div class="d-flex ga-5 flex-1-1-auto flex-wrap justify-center px-4">
      <v-btn
        :block="$vuetify.display.mdAndDown"
        color="#FF6B6B"
        :href="`#4`"
        flat
        height="55"
        rounded
        text="开始使用"
        width="150"
      />
    </div>
  </v-sheet>
</template>
