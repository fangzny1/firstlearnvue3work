<template>
    <div>
       {{welcome}}
    </div>
    <button @click="changeWelcome">修改欢迎内容</button>
</template>

<script lang="ts" setup>
import { ref } from 'vue';

const welcome=ref('你好关于')

function changeWelcome(){
    const input=prompt('请输入修改内容')
    if(input!=null&&input!='')
{
    welcome.value=input
}
}


</script>

<style lang="scss" scoped>


</style>