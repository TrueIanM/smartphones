<!--
  CartItem.vue
  Displays a single item in the shopping cart with image, name, quantity, and remove button.
-->

<template>
  <div class="cart_item">
    <!-- Item image -->
    <img :src="image_src" alt="Cart Item" />
    <div class="column">
      <!-- Item name -->
      <h3 class="item_name">
        {{ item_name }}
      </h3>
      <div class="row">
        <!-- Item quantity -->
        <h4>Quantity :{{ quantity }}</h4>
        <!-- Remove item button -->
        <button class="remove">Remove</button>
      </div>
    </div>
  </div>
</template>

<script setup>
// Props for cart item details
const props = defineProps({
  image_src: String,
  item_name: String,
  quantity: Number,
});
</script>

<style scoped>
.remove {
  color: red;
  cursor: pointer;
}
.cart_item {
  margin: 20px auto;
  display: flex;
  gap: 20px;
  flex-direction: column;
}
.cart_item img {
  width: 100%;
}
.row {
  display: flex;
  gap: 10px;
}
.item_name {
  font-weight: 600;
}
.row button {
  border: none;
  background: transparent;
  cursor: pointer;
}
@media (min-width: 600px) {
  .cart_item {
    flex-direction: row;
  }
  .cart_item img {
    width: 200px;
  }
}
</style>
