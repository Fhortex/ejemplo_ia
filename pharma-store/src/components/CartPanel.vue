<template>
  <div class="cart-overlay" :class="{ open: isOpen }">
    <div class="cart-panel">
      <div class="cart-header">
        <h2>Carrito de Compras</h2>
        <button @click="$emit('close')" class="close-cart">×</button>
      </div>
      
      <div class="cart-items" v-if="items.length">
        <div v-for="item in items" :key="item.id" class="cart-item">
          <span class="item-icon">{{ item.image }}</span>
          <div class="item-details">
            <h4>{{ item.name }}</h4>
            <span class="item-price">${{ (item.price * item.quantity).toFixed(2) }}</span>
          </div>
          <div class="item-qty">
            <button @click="item.quantity > 1 && $emit('update-qty', item.id, item.quantity - 1)">-</button>
            <span>{{ item.quantity }}</span>
            <button @click="$emit('update-qty', item.id, item.quantity + 1)">+</button>
          </div>
          <button class="remove-btn" @click="$emit('remove', item.id)">🗑</button>
        </div>
      </div>
      
      <div class="cart-empty" v-else>
        <span class="empty-icon">🛒</span>
        <p>Tu carrito está vacío</p>
      </div>
      
      <div class="cart-footer" v-if="items.length">
        <div class="total">
          <span>Total:</span>
          <span class="total-price">${{ total.toFixed(2) }}</span>
        </div>
        <button class="checkout-btn" @click="$emit('checkout')">
          Finalizar Compra
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
const props = defineProps({
  isOpen: Boolean,
  items: Array
})
defineEmits(['close', 'remove', 'update-qty', 'checkout'])
const total = computed(() => props.items.reduce((sum, item) => sum + item.price * item.quantity, 0))
</script>

<style scoped>
.cart-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.5);
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.3s, visibility 0.3s;
  z-index: 1001;
}
.cart-overlay.open {
  opacity: 1;
  visibility: visible;
}
.cart-panel {
  position: absolute;
  right: 0;
  top: 0;
  bottom: 0;
  width: 100%;
  max-width: 400px;
  background: white;
  transform: translateX(100%);
  transition: transform 0.3s;
  display: flex;
  flex-direction: column;
}
.cart-overlay.open .cart-panel {
  transform: translateX(0);
}
.cart-header {
  padding: 20px;
  border-bottom: 1px solid #eee;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.cart-header h2 {
  margin: 0;
  font-size: 1.2rem;
}
.close-cart {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
}
.cart-items {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
}
.cart-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  background: #f9f9f9;
  border-radius: 8px;
  margin-bottom: 12px;
}
.item-icon {
  font-size: 1.5rem;
}
.item-details {
  flex: 1;
}
.item-details h4 {
  margin: 0 0 4px;
  font-size: 0.9rem;
}
.item-price {
  color: #2e7d32;
  font-weight: bold;
}
.item-qty {
  display: flex;
  align-items: center;
  gap: 8px;
}
.item-qty button {
  width: 24px;
  height: 24px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 4px;
  cursor: pointer;
}
.remove-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1rem;
}
.cart-empty {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #999;
}
.empty-icon {
  font-size: 4rem;
  margin-bottom: 16px;
}
.cart-footer {
  padding: 20px;
  border-top: 1px solid #eee;
}
.total {
  display: flex;
  justify-content: space-between;
  margin-bottom: 16px;
  font-size: 1.1rem;
}
.total-price {
  font-weight: bold;
  color: #2e7d32;
  font-size: 1.3rem;
}
.checkout-btn {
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
.checkout-btn:hover {
  background: #1b5e20;
}
</style>