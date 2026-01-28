<script setup lang="ts">
import { ref } from 'vue'
import UserRegistration from './components/UserRegistration.vue'
import Login from './components/Login.vue'
import GoldCalculator from './components/GoldCalculator.vue'

type View = 'register' | 'login' | 'calculator'

const currentView = ref<View>('login')
const userData = ref<{ name: string; email: string } | null>(null)


const handleLoggedIn = (data: { name: string; email: string }) => {
  userData.value = data
  currentView.value = 'calculator'
}

const handleGoToRegister = () => {
  currentView.value = 'register'
}

const handleGoToLogin = () => {
  currentView.value = 'login'
}
</script>

<template>
  <div class="app-container">
    <UserRegistration 
      v-if="currentView === 'register'" 
      @go-to-login="handleGoToLogin"
    />
    <Login 
      v-else-if="currentView === 'login'"
      @logged-in="handleLoggedIn"
      @go-to-register="handleGoToRegister"
    />
    <GoldCalculator 
      v-else-if="currentView === 'calculator'"
      :user-name="userData?.name || 'User'" 
    />
  </div>
</template>

<style scoped>
.app-container {
  width: 100%;
  min-height: 100vh;
}
</style>
