<script setup>
import { computed, ref } from 'vue'
import { products } from '../data/products'
const search = ref('')
const category = ref('All')
const categories = ['All', 'Tops', 'Bottoms', 'Knitwear', 'Accessories']
const filteredProducts = computed(() => products.filter(p =>
  (category.value === 'All' || p.category === category.value) &&
  `${p.name} ${p.color}`.toLowerCase().includes(search.value.toLowerCase())
))
</script>

<template>
  <section class="page-hero"><p class="eyebrow">THE COLLECTION</p><h1>Pieces for<br><em>every day.</em></h1><p>Considered essentials. No complicated rules. Just good things to wear.</p></section>
  <section class="section-wrap shop-section">
    <div class="shop-toolbar">
      <div class="filters"><button v-for="c in categories" :key="c" :class="{ active: category === c }" @click="category = c">{{ c }}</button></div>
      <label class="search-box"><span>⌕</span><input v-model="search" placeholder="Search pieces..." aria-label="Search products"></label>
    </div>
    <p class="result-count">{{ filteredProducts.length }} PIECES</p>
    <div v-if="filteredProducts.length" class="product-grid">
      <article v-for="item in filteredProducts" :key="item.id" class="product-card">
        <div class="product-image"><img :src="item.image" :alt="item.name"><span v-if="item.tag" class="product-tag">{{ item.tag }}</span></div>
        <div class="product-meta"><div><h3>{{ item.name }}</h3><p>{{ item.color }} · {{ item.category }}</p></div><strong>${{ item.price }}</strong></div>
      </article>
    </div>
    <div v-else class="empty-state"><h2>No pieces found.</h2><p>Try another search or category.</p><button class="button button-dark" @click="search = ''; category = 'All'">CLEAR FILTERS</button></div>
  </section>
</template>
