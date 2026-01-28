<template>
  <div class="registration-container">
    <div class="registration-card">
      <div class="card-header">
        <h2>Create Account</h2>
        <p class="subtitle">Register to start using the Gold Calculator</p>
      </div>
      <form @submit.prevent="handleRegister" class="registration-form">
        <div v-if="errorMessage" class="error-message">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10"></circle>
            <line x1="12" y1="8" x2="12" y2="12"></line>
            <line x1="12" y1="16" x2="12.01" y2="16"></line>
          </svg>
          {{ errorMessage }}
        </div>
        <div class="form-group">
          <label for="name">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
              <circle cx="12" cy="7" r="4"></circle>
            </svg>
            Full Name
          </label>
          <input
            type="text"
            id="name"
            v-model="formData.name"
            required
            placeholder="Enter your full name"
            class="input-field"
          />
        </div>
        <div class="form-group">
          <label for="email">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
              <polyline points="22,6 12,13 2,6"></polyline>
            </svg>
            Email Address
          </label>
          <input
            type="email"
            id="email"
            v-model="formData.email"
            required
            placeholder="Enter your email"
            class="input-field"
          />
        </div>
        <div class="form-group">
          <label for="phone">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path>
            </svg>
            Phone Number
          </label>
          <input
            type="tel"
            id="phone"
            v-model="formData.phone"
            required
            placeholder="Enter your phone number"
            class="input-field"
          />
        </div>
        <div class="form-group">
          <label for="password">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
              <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
            </svg>
            Password
          </label>
          <input
            type="password"
            id="password"
            v-model="formData.password"
            required
            placeholder="Enter your password (min. 6 characters)"
            class="input-field"
            minlength="6"
          />
        </div>
        <button type="submit" class="submit-btn">
          <span>Create Account</span>
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="5" y1="12" x2="19" y2="12"></line>
            <polyline points="12 5 19 12 12 19"></polyline>
          </svg>
        </button>
        <div class="login-link">
          <p>Already have an account?</p>
          <a href="#" @click.prevent="goToLogin" class="login-btn-link">
            Login here
          </a>
        </div>
      </form>
    </div>
    
    <SuccessModal
      :show="showSuccessModal"
      title="Registration Successful!"
      message="Your account has been created successfully. You can now login."
      @close="handleModalClose"
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import SuccessModal from './SuccessModal.vue'

interface RegistrationData {
  name: string
  email: string
  phone: string
  password: string
}

const emit = defineEmits<{
  goToLogin: []
}>()

const formData = ref<RegistrationData>({
  name: '',
  email: '',
  phone: '',
  password: ''
})

const errorMessage = ref('')
const showSuccessModal = ref(false)

const handleRegister = () => {
  errorMessage.value = ''
  
  // Check if email already exists
  const registeredUsers = JSON.parse(localStorage.getItem('registeredUsers') || '[]')
  const existingUser = registeredUsers.find((u: any) => u.email === formData.value.email)
  
  if (existingUser) {
    errorMessage.value = 'Email already registered. Please login instead.'
    return
  }
  
  // Show success modal
  showSuccessModal.value = true
}

const handleModalClose = () => {
  showSuccessModal.value = false
  // Save user to localStorage
  const registeredUsers = JSON.parse(localStorage.getItem('registeredUsers') || '[]')
  registeredUsers.push({ ...formData.value })
  localStorage.setItem('registeredUsers', JSON.stringify(registeredUsers))
  // Redirect to login after modal closes
  setTimeout(() => {
    emit('goToLogin')
  }, 300)
}

const goToLogin = () => {
  emit('goToLogin')
}
</script>

<style scoped>
.registration-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
  position: relative;
  background-image: url('/img/gold.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.registration-container::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(17, 24, 39, 0.72) 0%, rgba(0, 0, 0, 0.55) 100%);
}

.registration-card {
  background: white;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1), 0 4px 10px rgba(0, 0, 0, 0.05);
  padding: 48px;
  width: 100%;
  max-width: 500px;
  position: relative;
  overflow: hidden;
  z-index: 1;
}

.registration-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #646cff 0%, #535bf2 100%);
}

.card-header {
  text-align: center;
  margin-bottom: 32px;
}

h2 {
  color: #1a1a1a;
  margin-bottom: 8px;
  font-size: 2em;
  font-weight: 700;
}

.subtitle {
  color: #666;
  font-size: 14px;
  margin: 0;
}

.registration-form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.error-message {
  background: #fee2e2;
  color: #dc2626;
  padding: 14px 16px;
  border-radius: 10px;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 10px;
  border: 1px solid #fecaca;
  animation: shake 0.3s;
}

.error-message svg {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-5px); }
  75% { transform: translateX(5px); }
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

label {
  color: #333;
  font-weight: 600;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 8px;
}

label svg {
  width: 18px;
  height: 18px;
  color: #646cff;
}

.input-field {
  padding: 14px 16px;
  border: 2px solid #e5e7eb;
  border-radius: 10px;
  font-size: 16px;
  transition: all 0.3s;
  color: #333;
  background: #fafafa;
}

.input-field:focus {
  outline: none;
  border-color: #646cff;
  background: white;
  box-shadow: 0 0 0 3px rgba(100, 108, 255, 0.1);
}

.input-field::placeholder {
  color: #9ca3af;
}

.submit-btn {
  background: linear-gradient(135deg, #646cff 0%, #535bf2 100%);
  color: white;
  border: none;
  padding: 16px;
  font-size: 16px;
  font-weight: 600;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s;
  margin-top: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  box-shadow: 0 4px 6px rgba(100, 108, 255, 0.2);
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(100, 108, 255, 0.3);
}

.submit-btn:active {
  transform: translateY(0);
}

.submit-btn svg {
  width: 20px;
  height: 20px;
}

.login-link {
  text-align: center;
  margin-top: 8px;
}

.login-link p {
  color: #666;
  font-size: 14px;
  margin-bottom: 8px;
}

.login-btn-link {
  color: #646cff;
  text-decoration: none;
  font-weight: 600;
  font-size: 15px;
  transition: all 0.2s;
  display: inline-block;
}

.login-btn-link:hover {
  color: #535bf2;
  text-decoration: underline;
}
</style>
