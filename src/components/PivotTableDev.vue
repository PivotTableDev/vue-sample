<script setup>
import { ref } from 'vue'
import { PTDMain } from '@pivottabledev/vue'

const pivotRef = ref(null)

const state = {
  id: 'ptd-state',
  dataset: {
    dataSource: {
      type: 'json',
      url: 'https://cdn.pivottable.dev/data/data.json',
    },
  },
  slice: {
    rows: [
      { name: 'Retail Category' },
      { name: 'Status' },
    ],
    columns: [
      { name: 'Country' },
    ],
    values: [
      { name: 'Price', aggregation: 'sum' },
    ],
  },
}
</script>

<template>
  <div class="pivot-wrapper">
    <div class="pivot-container">
      <PTDMain
        ref="pivotRef"
        :state="state"
      />
    </div>
  </div>
</template>
