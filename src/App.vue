<template>
  <v-app>
    <v-app-bar color="#2E4A3A">
      <v-container class="d-flex align-center">
        <v-app-bar-title>
          <img alt="" class="tomato-icon" :src="tomatoIcon" />
          <span class="ms-2">番茄鐘</span>
        </v-app-bar-title>

        <v-btn v-for="link in links" :key="link.to" :prepend-icon="link.icon" :to="link.to">
          {{ link.text }}
        </v-btn>
      </v-container>
    </v-app-bar>

    <!-- 首頁使用深紅色底色 -->
    <v-main :class="{ 'bg-red-darken-4': route.path === '/' }">
      <!-- Component 代表目前應該顯示的頁面元件 -->
      <router-view v-slot="{ Component }">
        <!--
          keep-alive 被包住的內容不會被銷毀
          include 指定要保留的元件名稱
        -->
        <!-- component 動態元件，用 is 定義顯示什麼元件 -->
        <keep-alive include="index">
          <component :is="Component" />
        </keep-alive>
      </router-view>
    </v-main>

    <v-footer app class="justify-center">
      <a
        href="https://www.flaticon.com/free-icons/pomodoro-technique"
        title="pomodoro technique icons"
      >
        Pomodoro technique icons created by Magnific - Flaticon
      </a>
    </v-footer>
  </v-app>
</template>

<script setup>
import { useRoute } from 'vue-router'
import tomatoIcon from '@/assets/tomato.svg'

const route = useRoute()

const links = [
  { icon: 'mdi-home', to: '/', text: '首頁' },
  { icon: 'mdi-format-list-checkbox', to: '/list', text: '事項' },
  { icon: 'mdi-cog', to: '/settings', text: '設定' },
]
</script>

<style scoped>
.tomato-icon {
  width: 28px;
  height: 28px;
  vertical-align: middle;
}
</style>
