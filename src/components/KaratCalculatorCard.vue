<template>
  <div class="karat-card">
    <div class="karat-header">
      <h3>{{ karat }} Calculator</h3>
      <p class="karat-subtitle">Enter values to compute total amount (PHP)</p>
    </div>

    <form @submit.prevent="calculate" class="karat-form">
      <div class="form-group">
        <label :for="`weight-${karat}`">Weight</label>
        <input
          :id="`weight-${karat}`"
          v-model.number="formData.weight"
          type="number"
          required
          min="0"
          step="0.01"
          placeholder="Enter gold weight"
        />
      </div>

      <div class="form-group">
        <label :for="`rate-${karat}`">Gold Rate ({{ karat }}, per gram)</label>
        <input
          :id="`rate-${karat}`"
          v-model.number="formData.goldRate"
          type="number"
          required
          min="0"
          step="0.01"
          placeholder="Enter gold rate"
        />
      </div>

      <div class="form-group">
        <label :for="`making-${karat}`">Making Charge</label>
        <input
          :id="`making-${karat}`"
          v-model.number="formData.makingCharge"
          type="number"
          required
          min="0"
          step="0.01"
          placeholder="Enter making charge"
        />
      </div>

      <button type="submit" class="calc-btn">Calculate</button>
    </form>

    <div v-if="totalAmount > 0" class="result">
      <div class="row">
        <span>Gold Value ({{ formData.weight }}g × ₱{{ formData.goldRate.toFixed(2) }})</span>
        <span class="amt">₱{{ goldValue.toFixed(2) }}</span>
      </div>
      <div class="row">
        <span>Making Charge</span>
        <span class="amt">₱{{ formData.makingCharge.toFixed(2) }}</span>
      </div>
      <div class="row">
        <span>Subtotal</span>
        <span class="amt">₱{{ subtotal.toFixed(2) }}</span>
      </div>
      <div class="row">
        <span>Tax (12%)</span>
        <span class="amt">₱{{ taxAmount.toFixed(2) }}</span>
      </div>
      <div class="row total">
        <span>Total Amount</span>
        <span class="amt">₱{{ totalAmount.toFixed(2) }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

const props = defineProps<{
  karat: '24K' | '23K' | '22K' | '18K' | '14K' | '10K'
}>()

const formData = ref({
  weight: 0,
  goldRate: 0,
  makingCharge: 0
})

const goldValue = computed(() => formData.value.weight * formData.value.goldRate)
const subtotal = computed(() => goldValue.value + formData.value.makingCharge)
const taxAmount = computed(() => subtotal.value * 0.12)
const totalAmount = computed(() => subtotal.value + taxAmount.value)

const calculate = () => {
  // reactive computed values handle the math
  void props.karat
}
</script>

<style scoped>
.karat-card {
  background: rgba(255, 255, 255, 0.96);
  border-radius: 16px;
  border: 1px solid rgba(229, 231, 235, 0.9);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.06);
  padding: 22px;
}

.karat-header {
  margin-bottom: 14px;
}

.karat-header h3 {
  margin: 0;
  font-size: 18px;
  color: #111827;
}

.karat-subtitle {
  margin: 4px 0 0;
  color: #6b7280;
  font-size: 13px;
}

.karat-form {
  display: grid;
  gap: 12px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

label {
  font-size: 13px;
  font-weight: 600;
  color: #374151;
}

input {
  padding: 12px 14px;
  border: 2px solid #e5e7eb;
  border-radius: 12px;
  background: #fafafa;
  transition: all 0.2s;
  color: #111827;
}

input:focus {
  outline: none;
  border-color: #f59e0b;
  background: #fff;
  box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.15);
}

.calc-btn {
  background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
  color: white;
  border: none;
  padding: 12px 14px;
  border-radius: 12px;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.15s, box-shadow 0.15s;
  margin-top: 4px;
}

.calc-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 10px 16px rgba(245, 158, 11, 0.25);
}

.result {
  margin-top: 14px;
  background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
  border: 1px solid rgba(245, 158, 11, 0.35);
  border-radius: 14px;
  padding: 12px;
  display: grid;
  gap: 8px;
}

.row {
  background: rgba(255, 255, 255, 0.92);
  border-radius: 12px;
  padding: 10px 12px;
  display: flex;
  justify-content: space-between;
  gap: 10px;
  font-size: 14px;
}

.amt {
  font-weight: 700;
  color: #111827;
}

.total {
  background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
  color: white;
  font-weight: 800;
}

.total .amt {
  color: white;
}
</style>

