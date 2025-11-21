<template>
  <div id="app">
    <UserLogin
      v-if="!isLoggedIn"
      @loginSuccess="isLoggedIn = true"
    />
    <UserDashboard
      v-else
      @logout="isLoggedIn = false"
    />
  </div>
</template>

<script>
import UserLogin from './components/UserLogin.vue';        // SOAL: Definisikan variabel import (Done)
import UserDashboard from './components/UserDashboard.vue'; // SOAL: Definisikan variabel import (Done)

export default {
  name: 'App',
  components: {
    // SOAL: panggil components yang akan digunakan (Done)
    UserLogin,
    UserDashboard
  },
  data() {
    return {
      isLoggedIn: false
    };
  }
};
</script>

<style>
body {
  font-family: Arial, sans-serif;
}
</style>