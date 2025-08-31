<template>
    <p>
      
        <div v-for="News in news" :key='News.id'>
              <router-link :to="`/news/detail/${News.id}`">{{ News.title }}</router-link>
        </div>

    </p>
<p>
    <router-view></router-view>
</p>

</template>

<script lang="ts" setup>
import { ref,reactive } from 'vue';

let news =reactive([ { id: 's01', title: '第1条新闻：Vue的学习', content: 'Vue 是一个渐进式 JavaScript 框架...' },
  { id: 's02', title: '第2条新闻：React的挑战', content: 'React 以其组件化和虚拟DOM著称...' },
  { id: 's03', title: '第3条新闻：Angular的生态', content: 'Angular 是一个功能强大的平台...' },
  { id: 's04', title: '第4条新闻：Svelte的新思路', content: 'Svelte 在编译时就完成了响应式处理...' },
])



</script>

<style lang="scss" scoped>


</style>