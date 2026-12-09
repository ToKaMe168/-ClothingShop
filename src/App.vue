<script setup>
import { ref } from 'vue'
import { RouterLink, RouterView } from 'vue-router'
const menuOpen = ref(false)
const closeMenu = () => { menuOpen.value = false }
</script>

<template>
  <div class="app-shell">
    <div class="announcement">COMPLIMENTARY SHIPPING ON ORDERS OVER $75</div>
    <header class="site-header">
      <RouterLink class="wordmark" to="/" @click="closeMenu">CLOTH<span>ING.</span></RouterLink>
      <button class="menu-toggle" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">☰</button>
      <nav :class="{ 'nav-open': menuOpen }">
        <RouterLink to="/" @click="closeMenu">Home</RouterLink>
        <RouterLink to="/products" @click="closeMenu">Shop</RouterLink>
        <RouterLink to="/about" @click="closeMenu">Our Story</RouterLink>
      </nav>
      <a class="header-note" href="mailto:hello@clothingshop.example">NEED HELP? CONTACT US</a>
    </header>
    <main><RouterView /></main>
    <footer class="site-footer">
      <div><RouterLink class="wordmark footer-mark" to="/">CLOTH<span>ING.</span></RouterLink><p>Everyday pieces. Better choices.</p></div>
      <div class="footer-links"><RouterLink to="/products">Shop collection</RouterLink><RouterLink to="/about">About us</RouterLink><a href="mailto:hello@clothingshop.example">Email us</a></div>
      <small>© 2026 ClothingShop. Made for everyday living.</small>
    </footer>
  </div>
</template>
