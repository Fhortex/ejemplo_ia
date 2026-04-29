<template>
  <div class="modal-overlay" @click="$emit('close')">
    <div class="modal" @click.stop>
      <button class="close-btn" @click="$emit('close')">×</button>
      <div class="modal-header">
        <div class="modal-icon">{{ product.image }}</div>
      </div>
      <div class="modal-body">
        <span class="category">{{ product.category }}</span>
        <h2>{{ product.name }}</h2>
        <p class="description">{{ product.description }}</p>
        <div class="details">
          <div class="detail">
            <span class="label">Precio</span>
            <span class="value">${{ product.price.toFixed(2) }}</span>
          </div>
          <div class="detail">
            <span class="label">Stock</span>
            <span class="value">{{ product.stock }} unidades</span>
          </div>
        </div>
        <div class="quantity-selector">
          <button @click="qty > 1 && qty--">-</button>
          <span>{{ qty }}</span>
          <button @click="qty++">+</button>
        </div>
        <button class="add-cart-btn" @click="$emit('add', product, qty)">
          Agregar al Carrito
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
defineProps({ product: Object })
defineEmits(['close', 'add'])
const qty = ref(1)
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}
.modal {
  background: white;
  border-radius: 16px;
  width: 90%;
  max-width: 400px;
  position: relative;
  overflow: hidden;
}
.close-btn {
  position: absolute;
  top: 12px;
  right: 12px;
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #666;
}
.modal-header {
  background: linear-gradient(135deg, #e8f5e9, #c8e6c9);
  padding: 32px;
  text-align: center;
}
.modal-icon {
  font-size: 4rem;
}
.modal-body {
  padding: 24px;
}
.category {
  font-size: 0.8rem;
  color: #2e7d32;
  background: #e8f5e9;
  padding: 4px 10px;
  border-radius: 4px;
}
h2 {
  margin: 12px 0;
  color: #333;
}
.description {
  color: #666;
  margin-bottom: 16px;
}
.details {
  display: flex;
  gap: 24px;
  margin-bottom: 20px;
}
.detail {
  display: flex;
  flex-direction: column;
}
.label {
  font-size: 0.8rem;
  color: #999;
}
.value {
  font-weight: bold;
  color: #333;
}
.quantity-selector {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-bottom: 20px;
}
.quantity-selector button {
  width: 36px;
  height: 36px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1.2rem;
}
.quantity-selector span {
  font-size: 1.2rem;
  font-weight: bold;
}
.add-cart-btn {
  width: 100%;
  background: #2e7d32;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}
.add-cart-btn:hover {
  background: #1b5e20;
}
</style>