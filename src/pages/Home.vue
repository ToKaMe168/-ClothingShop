<script setup>
import { products } from '../data/products'
const featured = products.slice(0, 3)
</script>

<template>
  <section class="hero">
    <div class="hero-copy">
      <p class="eyebrow">THE EVERYDAY EDIT · 2026</p>
      <h1>Good clothes.<br><em>Good days.</em></h1>
      <p class="hero-description">Thoughtful essentials for wherever the day takes you. Easy to wear, easy to love.</p>
      <RouterLink class="button button-dark" to="/products">EXPLORE THE COLLECTION <span>↗</span></RouterLink>
    </div>
    <div class="hero-image" role="img" aria-label="Minimal everyday fashion editorial"></div>
    <div class="hero-index">01 <span>—</span> 03</div>
  </section>

  <section class="section-wrap intro-row">
    <p class="eyebrow">LESS, BUT BETTER</p>
    <h2>A wardrobe that works<br>as hard as you do.</h2>
    <p>From slow mornings to last-minute plans, discover versatile pieces made to fit your real life.</p>
  </section>

  <section class="section-wrap">
    <div class="section-heading"><div><p class="eyebrow">HANDPICKED FOR YOU</p><h2>Shop the favorites</h2></div><RouterLink class="text-link" to="/products">VIEW ALL PRODUCTS ↗</RouterLink></div>
    <div class="product-grid home-grid">
      <article v-for="item in featured" :key="item.id" class="product-card">
        <div class="product-image"><img :src="item.image" :alt="item.name"><span v-if="item.tag" class="product-tag">{{ item.tag }}</span></div>
        <div class="product-meta"><div><h3>{{ item.name }}</h3><p>{{ item.color }} · {{ item.category }}</p></div><strong>${{ item.price }}</strong></div>
      </article>
    </div>
  </section>
  <section class="quote-band"><p class="eyebrow">OUR POINT OF VIEW</p><h2>Style should feel like <em>you.</em></h2><RouterLink to="/about" class="text-link">GET TO KNOW US ↗</RouterLink></section>
</template>
