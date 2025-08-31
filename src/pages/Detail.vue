<template>
    <div v-if="currentNews">
       <h3>{{ currentNews.title }}</h3>
       <p>ID:{{ currentNews.id }}</p>
       <article>
        {{ currentNews.content }}
       </article>
    </div>
    <div v-else>
    <p>新闻不存在或正在加载中...</p>
  </div>
</template>

<script lang="ts" setup>
import { computed, ref } from 'vue';
import {useRoute} from 'vue-router';
import News from './News.vue';

const newsList = ref([
  { id: 's01', title: '第1条新闻：Vue的学习', content: 'Vue 是一个渐进式 JavaScript 框架...' },
  { id: 's02', title: '第2条新闻：React的挑战', content: 'React 以其组件化和虚拟DOM著称...' },
  { id: 's03', title: '第3条新闻：Angular的生态', content: 'Angular 是一个功能强大的平台...' },
  { id: 's04', title: '第4条新闻：Svelte的新思路', content: 'Svelte 在编译时就完成了响应式处理...' },
]);

const route=useRoute()

const currentNews=computed(()=>{


    return newsList.value.find(News=>News.id===route.params.id)
});



</script>

<style lang="scss" scoped>
.new-content{
    list-style: none;
    color: #6a5acd; /* 紫罗兰色 */}
 article {
    margin-top: 10px;
    color: #666;
  }
    h3 {
    color: #333;
  }
</style>