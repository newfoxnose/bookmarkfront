<template>
  <v-sheet
    class="py-16"
    color="secondary"
  >
    <v-container>
      <v-row align="center">
        <v-col cols="12" md="7">
          <v-list
            base-color="transparent"
            bg-color="transparent"
            class="px-2"
            lines="three"
            variant="flat"
          >
            <v-list-item
              v-for="(item, index) in customize"
              :key="item.title"
              class="ga-5"
              :class="{ 'bg-grey-lighten-5 elevation-5 rounded': index === 0 }"
            >
              <template #prepend>
                <v-icon
                  v-if="String(item.icon).startsWith('mdi-')"
                  :icon="item.icon"
                  color="primary"
                  size="56"
                />
                <img v-else :src="item.icon" width="75px" height="75px">
              </template>

              <template #title>
                <span class="text-h6 font-weight-bold">{{ item.title }}</span>
              </template>

              <template #subtitle>
                <span class="text-body-1 text-grey-darken-3">{{ item.subtitle }}</span>
              </template>
            </v-list-item>
          </v-list>
        </v-col>

        <v-col cols="12" md="5">
          <v-img src="/assets/customize_bg.png" style="border-radius: 10px;"/>
        </v-col>
      </v-row>
    </v-container>
  </v-sheet>
</template>

<script setup>
  const customize = [
    {
      icon: './assets/icons/todo.png',
      title: '日历与待办',
      subtitle:
        '个人日程与待办事项管理，支持事件记录与提醒，高效安排时间。',
    },
    {
      icon: 'mdi-fire',
      title: '热榜聚合',
      subtitle:
        '聚合各大平台热点资讯，一屏掌握实时热点，支持分平台刷新。',
    },
    {
      icon: 'mdi-book-open-variant',
      title: 'TXT电子书',
      subtitle:
        '在线阅读 TXT 格式电子书，自动记忆书签与阅读进度。',
    },
  ];
</script>
