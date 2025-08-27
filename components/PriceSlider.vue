<!--
  PriceRangeSlider.vue
  A dual-thumb slider for selecting a price range with live min/max display.
-->

<template>
  <div class="slider-container">
    <!-- Slider track and thumbs -->
    <div class="slider-wrapper">
      <div class="track"></div>

      <!-- Minimum thumb -->
      <div
        class="thumb"
        :style="{ left: `${minPercent}%` }"
        @mousedown="startDrag('min')"
      >
        <span class="tooltip">{{ minPrice }}</span>
      </div>

      <!-- Maximum thumb -->
      <div
        class="thumb"
        :style="{ left: `${maxPercent}%` }"
        @mousedown="startDrag('max')"
      >
        <span class="tooltip">{{ maxPrice }}</span>
      </div>

      <!-- Selected range highlight -->
      <div
        class="range"
        :style="{
          left: `${minPercent}%`,
          width: `${maxPercent - minPercent}%`,
        }"
      ></div>
    </div>

    <!-- Display min and max prices -->
    <div class="price-labels">
      <span>Min: {{ minPrice }}</span>
      <span>Max: {{ maxPrice }}</span>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

// Props for minimum and maximum allowed prices
const props = defineProps({ min: Number, max: Number });

// Reactive state for current min/max prices and percentages
const minPrice = ref(props.min);
const maxPrice = ref(props.max);
const minBound = props.min;
const maxBound = props.max;
const minPercent = ref(0);
const maxPercent = ref(100);
const dragging = ref(null);

// Start dragging a thumb
const startDrag = (type) => {
  dragging.value = type;
  document.addEventListener("mousemove", onDrag);
  document.addEventListener("mouseup", stopDrag);
};

// Stop dragging
const stopDrag = () => {
  dragging.value = null;
  document.removeEventListener("mousemove", onDrag);
  document.removeEventListener("mouseup", stopDrag);
};

// Handle drag movement and update values
const onDrag = (e) => {
  const slider = document.querySelector(".slider-wrapper");
  const rect = slider.getBoundingClientRect();
  const sliderWidth = rect.width;
  const offsetX = e.clientX - rect.left;
  const percent = Math.min(Math.max((offsetX / sliderWidth) * 100, 0), 100);

  if (dragging.value === "min" && percent < maxPercent.value) {
    minPercent.value = percent;
    minPrice.value = Math.round(
      minBound + (percent / 100) * (maxBound - minBound)
    );
  }

  if (dragging.value === "max" && percent > minPercent.value) {
    maxPercent.value = percent;
    maxPrice.value = Math.round(
      minBound + (percent / 100) * (maxBound - minBound)
    );
  }
};

// Initialize thumb positions on mount
onMounted(() => {
  minPercent.value =
    ((minPrice.value - minBound) / (maxBound - minBound)) * 100;
  maxPercent.value =
    ((maxPrice.value - minBound) / (maxBound - minBound)) * 100;
});
</script>

<style scoped>
.slider-container {
  width: 90%;
  max-width: 600px;
  margin: 40px 10px 10px 0;
}

.slider-wrapper {
  position: relative;
  height: 10px;
  background: #ddd;
  border-radius: 5px;
  user-select: none;
}

.track {
  position: absolute;
  width: 100%;
  height: 100%;
  background: #ccc;
  border-radius: 5px;
}

.range {
  position: absolute;
  height: 100%;
  background: #3498db;
  border-radius: 5px;
}

.thumb {
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 20px;
  height: 20px;
  background: #3498db;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  justify-content: center;
  align-items: center;
}

.tooltip {
  position: absolute;
  top: -30px;
  padding: 3px 8px;
  background: var(--genz-color-brand-1);
  color: #fff;
  font-size: 12px;
  font-weight: 600;
  border-radius: 4px;
  white-space: nowrap;
  transform: translateX(-50%);
}

.thumb:hover .tooltip {
  display: block;
}

.price-labels {
  margin-top: 20px;
  display: flex;
  justify-content: space-between;
}
</style>
