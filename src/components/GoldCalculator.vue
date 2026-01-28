<template>
  <div class="calculator-container">
    <div class="calculator-card">
      <div class="header">
        <h2>Gold Price Calculator - Philippines</h2>
        <p class="welcome-text">Welcome, {{ userName }}!</p>
      </div>
      <div class="six-grid">
        <KaratCalculatorCard karat="24K" />
        <KaratCalculatorCard karat="23K" />
        <KaratCalculatorCard karat="22K" />
        <KaratCalculatorCard karat="18K" />
        <KaratCalculatorCard karat="14K" />
        <KaratCalculatorCard karat="10K" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import KaratCalculatorCard from './KaratCalculatorCard.vue'

defineProps<{
  userName: string
}>()
</script>

<style scoped>
.calculator-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
  position: relative;
  background-image: url('/img/gold2.webp');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.calculator-container::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(17, 24, 39, 0.72) 0%, rgba(0, 0, 0, 0.55) 100%);
}

.calculator-card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1), 0 1px 3px rgba(0, 0, 0, 0.08);
  padding: 40px;
  width: 100%;
  max-width: 1100px;
  position: relative;
  z-index: 1;
}

.header {
  margin-bottom: 30px;
}

h2 {
  color: #1a1a1a;
  margin-bottom: 10px;
  font-size: 2em;
  text-align: center;
}

.welcome-text {
  color: #666;
  text-align: center;
  font-size: 1.1em;
}

.six-grid {
  margin-top: 18px;
  display: grid;
  grid-template-columns: repeat(1, minmax(0, 1fr));
  gap: 16px;
}

@media (min-width: 900px) {
  .six-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
