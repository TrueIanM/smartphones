<!--
  CartItem.vue
  Displays a single item in the shopping cart with image, name, quantity, and remove button.
  Minimal professional comments added for clarity.
-->

<template>
  <div class="cart_item">
    <!-- Item image -->
    <img :src="image_src" alt="Cart Item" />

    <div class="column">
      <!-- Item name -->
      <h3 class="item_name">{{ item_name }}</h3>

      <div class="row">
        <!-- Item quantity -->
        <h4>Quantity: {{ quantity }}</h4>
        <!-- Button to remove item from cart -->
        <button class="remove">Remove</button>
      </div>
    </div>
  </div>
</template>

<script setup>
// Props received from parent for each cart item
const props = defineProps({
  image_src: String, // URL for the item image
  item_name: String, // Name of the cart item
  quantity: Number, // Quantity of this item in cart
});
</script>

<style scoped>
.avatar img {
  height: 50px;
  width: 50px;
  border-radius: 50%;
}
.avatar_min img {
  height: 30px;
  width: 30px;
  border-radius: 50%;
}
.avatar,
.avatar_min {
  margin: 0 15px 10px 0;
}
.row,
.inner-row {
  display: flex;
}
.inner-row {
  align-items: center;
  gap: 10px;
  margin-bottom: 5px;
}
h4 {
  font-size: 13px;
  font-weight: 600;
  color: var(--vt-c-text-light-1);
}
h5 {
  color: var(--vt-c-text-light-1);
}
p {
  color: #000;
}
.time-label {
  font-weight: 600;
}
</style>
