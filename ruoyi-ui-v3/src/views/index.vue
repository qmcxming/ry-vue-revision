<template>
  <div class="app-container home">
    <el-card shadow="never">
      <div class="card-info">
        <el-avatar :src="userStore.avatar" style="background-color: var(--el-color-primary)">{{
          userStore.nickName.charAt(0)
        }}</el-avatar>
        {{ greeting() + '呀' }}，{{ userStore.nickName }}！
      </div>
    </el-card>
  </div>
</template>

<script setup name="Index">
import useUserStore from '@/store/modules/user';

const userStore = useUserStore();

// 根据时间返回问候语
const greeting = () => {
  const hour = new Date().getHours();
  if (hour < 6) {
    return '凌晨好';
  } else if (hour < 9) {
    return '早上好';
  } else if (hour < 12) {
    return '上午好';
  } else if (hour < 14) {
    return '中午好';
  } else if (hour < 17) {
    return '下午好';
  } else if (hour < 19) {
    return '傍晚好';
  } else if (hour < 22) {
    return '晚上好';
  } else {
    return '夜里好';
  }
}
</script>

<style scoped lang="scss">
.app-container {
  background-color: var(--el-index-bg-color);
  height: calc(100vh - 84px);

  .card-info {
    display: flex;
    align-items: center;
    gap: 10px;
  }
}
</style>

