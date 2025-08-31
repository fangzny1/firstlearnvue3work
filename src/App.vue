<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router';
import welcome1  from "@/components/welcome.vue";
</script>

<template>
  <welcome1></welcome1>
  <p>
    <RouterLink to="/home" class="hovereffect" active-class="chooseeffect">主页</RouterLink>
    <RouterLink to="/news"class="hovereffect" active-class="chooseeffect">新闻</RouterLink>
    <RouterLink :to="{path:'/about'}"class="hovereffect"active-class="chooseeffect">关于</RouterLink>
  </p>
  <div class="main-content">
    <router-view></router-view>
  </div>
</template>

<style scoped>

p {
  display: flex;
  justify-content: center;
  gap: 1rem;
}

.hovereffect {
  color: hsla(210, 100%, 50%, 0.6);
  text-decoration: none;
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
  transition: all 0.3s ease;
}
.hovereffect:hover{
  box-shadow: 10px 0 50px hsla(320, 87%, 46%, 0.6);

}

.chooseeffect{
   box-shadow: 10px 0  hsla(320, 100%, 54%, 0.6);
}

.main-content{
  margin: 0px 100px;
  padding: 10px 10px;
  border-radius: 30px;
  height: 100vh;
  border: 1px solid black;
}

</style>
