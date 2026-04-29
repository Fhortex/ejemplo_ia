<template>
  <div class="product-card" @click="$emit('view', product)">
    <div class="product-image">{{ product.image }}</div>
    <div class="product-info">
      <span class="category">{{ product.category }}</span>
      <h3>{{ product.name }}</h3>
      <p>{{ product.description }}</p>
      <div class="product-footer">
        <span class="price">${{ product.price.toFixed(2) }}</span>
        <button @click.stop="$emit('add', product)" class="add-btn">
          Agregar
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({ product: Object })
defineEmits(['add', 'view'])
</script>

<style scoped>
.product-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}
.product-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 16px rgba(0,0,0,0.15);
}
.product-image {
  height: 120px;
  background: linear-gradient(135deg, #e8f5e9, #c8e6c9);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
}
.product-info {
  padding: 16px;
}
.category {
  font-size: 0.75rem;
  color: #2e7d32;
  background: #e8f5e9;
  padding: 4px 8px;
  border-radius: 4px;
}
h3 {
  margin: 8px 0;
  font-size: 1rem;
  color: #333;
}
p {
  font-size: 0.85rem;
  color: #666;
  margin-bottom: 12px;
}
.product-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.price {
  font-size: 1.25rem;
  font-weight: bold;
  color: #2e7d32;
}
.add-btn {
  background: #2e7d32;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
  transition: background 0.2s;
}
.add-btn:hover {
  background: #1b5e20;
}
</style>