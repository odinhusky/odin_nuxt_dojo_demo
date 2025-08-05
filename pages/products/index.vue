<template>
  <div class="grid grid-cols-4 gap-5">
    <div v-for="p in products" :key="p.id">
      <ProductCard :product="p" />
    </div>
  </div>
</template>

<script setup lang="ts">
  import type { ProductUnitType } from '~/src/types/product';

//  fetch the products
  const { data: products } = await useFetch<ProductUnitType[]>('https://fakestoreapi.com/products')
  
  definePageMeta({
    layout: 'product'
  })

  useHead({
    title: 'Odin Nuxt Dojo | Merch',
    meta: [
      { name: 'description', content: 'Odin Nuxt 3 Merch'}
    ]
  })
</script>

<style scoped>
</style>