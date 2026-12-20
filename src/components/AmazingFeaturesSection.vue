<template>
  <v-sheet id="features" class="text-center py-16">
    <div class="text-h4 font-weight-medium">
      插件广场 · 丰富功能
    </div>

    <div class="text-body-1 text-medium-emphasis my-5">
      所有功能均可在插件广场按需添加到常用菜单，即开即用，自由组合
    </div>

    <v-container>
      <v-row>
        <v-col
          v-for="item in features"
          :key="item.title"
          class="d-flex ga-5 pa-5 text-left"
          cols="12"
          md="4"
        >
          <div class="mt-2">
            <v-icon
              v-if="String(item.icon).startsWith('mdi-')"
              :icon="item.icon"
              color="primary"
              size="40"
            />
            <v-img v-else :src="item.icon" width="40" />
          </div>

          <div>
            <div class="text-h6 font-weight-bold">
              {{ item.title }}
            </div>

            <div class="text-body-1 text-medium-emphasis mt-2">
              {{ item.description }}
            </div>
          </div>
        </v-col>
      </v-row>
    </v-container>
  </v-sheet>
</template>

<script setup>
  const features = [
    {
      icon: 'mdi-notebook-outline',
      title: '随手记',
      description:
        '快速记录灵感与待办，即写即存，简单便捷。',
    },
    {
      icon: '/assets/icons/netdisk.png',
      title: '文件中转',
      description:
        '临时文件存储与分享，支持多种格式，随时随地访问。',
    },
    {
      icon: 'mdi-book-open-page-variant',
      title: '笔记',
      description:
        '富文本与 Markdown 双模式编辑，标签分类、快速检索。',
    },
    {
      icon: 'mdi-key-variant',
      title: '密码管理',
      description:
        '安全存储和管理账号密码，集中保管，不再遗忘。',
    },
    {
      icon: 'mdi-web',
      title: '监控网站状态',
      description:
        '实时监控关注的网站状态与状态码，故障及时发现。',
    },
    {
      icon: 'mdi-database-search',
      title: '数据抓取',
      description:
        '抓取网页数据，支持请求配置与多种数据格式导出。',
    },
    {
      icon: 'mdi-book-open-variant',
      title: 'TXT电子书',
      description:
        '在线阅读 TXT 电子书，支持书签与阅读进度记忆。',
    },
    {
      icon: 'mdi-fire',
      title: '热榜',
      description:
        '聚合各大平台热点资讯，实时掌握全网热点。',
    },
    {
      icon: '/assets/icons/cards.png',
      title: '单词卡',
      description:
        '管理个人单词卡，支持单词收藏与对照记忆。',
    },
    {
      icon: '/assets/icons/rss.png',
      title: 'RSS阅读器',
      description:
        '订阅喜欢的博客与新闻源，一站式集中阅读。',
    },
    {
      icon: 'mdi-calendar',
      title: '日历',
      description:
        '个人日历与日程管理，支持事件记录与提醒。',
    },
    {
      icon: '/assets/icons/ocr.png',
      title: 'OCR识别',
      description:
        '图片文字识别，支持多种语言，快速提取图片中的文字。',
    },
    {
      icon: '/assets/icons/dict.png',
      title: '词典大全',
      description:
        '集成成语、英汉/汉英词典、新华字典、辞海、古诗词等。',
    },
    {
      icon: 'mdi-lightbulb-on-outline',
      title: '俗语',
      description:
        '汇集谜语、歇后语、脑筋急转弯，点击刷新随机一条。',
    },
    {
      icon: '/assets/icons/more.png',
      title: '更多功能持续更新',
      description:
        '插件广场不定期上新，可自由添加到常用菜单。',
    },
  ]
</script>
