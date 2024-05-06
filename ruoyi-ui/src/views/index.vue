<template>
  <div class="app-container home">
    <h2>欢迎登录 {{ name }}</h2>
  </div>
</template>

<script>
import { mapGetters } from 'vuex';

export default {
  name: "Index",
  data() {
    return {};
  },
  computed: {
    ...mapGetters([
      'name'
    ])
  },
  methods: {}
};
</script>

<style scoped lang="scss">
.home {}
</style>

