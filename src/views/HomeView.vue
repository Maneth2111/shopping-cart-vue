<template>
  <div class="px-6 max-w-7xl mx-auto">

    <!-- Hero Section -->
    <section>
      <div
        class="w-full relative my-6 py-16 px-8 md:px-12 rounded-2xl overflow-hidden bg-linear-to-br from-purple-500 to-indigo-500 flex flex-col md:flex-row items-center justify-between">

        <!-- Text content -->
        <div class="relative z-10 max-w-md">
          <p class="text-white/90 font-medium mb-2">Summer Sale</p>
          <h1 class="text-3xl md:text-4xl font-bold text-white leading-tight mb-2">
            Up to 50% Off <br /> On Selected Items
          </h1>
          <p class="text-white/80 mb-6">Shop the best products at the best prices</p>
          <button
            class="bg-white text-purple-600 font-semibold px-6 py-2.5 rounded-full hover:bg-purple-50 transition-colors duration-200">
            Shop Now
          </button>
        </div>

        <!-- Decorative product images -->
        <div class="relative z-10 hidden md:flex items-end gap-4 mt-8 md:mt-0">
          <img src="../assets/headphone.png" alt="headphone" class="w-40 h-40 object-contain drop-shadow-2xl" />
          <img src="../assets/watch.png" alt="watch" class="w-28 h-28 object-contain drop-shadow-2xl -mb-2" />
          <img src="../assets/camera.png" alt="camera" class="w-32 h-32 object-contain drop-shadow-2xl" />
        </div>
      </div>
    </section>

    <!-- Trust badges -->
    <section>
      <div class="grid grid-cols-2 md:grid-cols-4 gap-4 bg-white rounded-xl shadow-purple-50 shadow-md p-2">
        <div v-for="item in trustBadges" :key="item.title" class="flex gap-x-3 p-4 items-center">
          <div class="bg-purple-50 p-3 rounded-full shrink-0">
            <component :is="item.icon" :size="22" color="#7c3aed" :stroke-width="1.75" />
          </div>
          <div>
            <h2 class="font-semibold text-gray-800 text-sm">{{ item.title }}</h2>
            <p class="text-gray-400 text-xs">{{ item.subtitle }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Categories -->
    <section class="py-8">
      <div class="flex items-center justify-between mb-4">
        <h1 class="text-xl font-bold text-gray-800">Featured Categories</h1>
        <RouterLink to="/categories" class="text-purple-600 text-sm font-medium hover:underline">
          View All
        </RouterLink>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-6 gap-4">
        <RouterLink v-for="cat in categories" :key="cat.name" :to="cat.link"
          class="bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow duration-200 p-4 flex flex-col items-center text-center group">
          <div
            class="bg-purple-50 group-hover:bg-purple-100 transition-colors duration-200 p-4 rounded-full mb-3">
            <component :is="cat.icon" :size="26" color="#7c3aed" :stroke-width="1.75" />
          </div>
          <h2 class="font-medium text-gray-800 text-sm">{{ cat.name }}</h2>
          <p class="text-gray-400 text-xs">{{ cat.count }} items</p>
        </RouterLink>
      </div>
    </section>

    <!-- All Products -->
    <section class="py-6 border-t border-gray-100">
      <div class="flex items-center justify-between mb-1">
        <div>
          <h1 class="text-xl font-bold text-gray-800">All Products</h1>
          <p class="text-gray-400 text-xs">Showing 1-{{ products.length }} of 130 products</p>
        </div>

        <div class="relative">
          <label class="sr-only" for="sort-by">Sort by</label>
          <select id="sort-by"
            class="appearance-none border border-gray-200 rounded-lg text-sm text-gray-600 pl-3 pr-8 py-2 bg-white focus:outline-none focus:ring-2 focus:ring-purple-200">
            <option>Newest</option>
            <option>Price: Low to High</option>
            <option>Price: High to Low</option>
            <option>Most Popular</option>
          </select>
          <ChevronDown :size="14" class="absolute right-2.5 top-1/2 -translate-y-1/2 text-gray-400 pointer-events-none" />
        </div>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 mt-4">
        <div v-for="product in products" :key="product.name"
          class="bg-white rounded-xl shadow-sm hover:shadow-md transition-shadow duration-200 p-3 relative">

          <button type="button" @click="product.wishlisted = !product.wishlisted"
            class="absolute top-5 right-5 z-10 bg-white/90 hover:bg-white p-1.5 rounded-full shadow-sm transition-colors duration-200">
            <Heart :size="16" :class="product.wishlisted ? 'text-red-500' : 'text-gray-400'"
              :fill="product.wishlisted ? 'currentColor' : 'none'" />
            <span class="sr-only">Add to wishlist</span>
          </button>

          <img :src="product.image" :alt="product.name" class="w-full h-32 object-contain rounded-lg bg-gray-50 mb-3">

          <h2 class="font-medium text-gray-800 text-sm mb-1">{{ product.name }}</h2>
          <div class="flex items-center gap-2 mb-3">
            <span class="text-gray-900 font-semibold text-sm">${{ product.price }}</span>
            <span class="text-gray-400 text-xs line-through">${{ product.originalPrice }}</span>
            <span class="text-red-500 text-xs font-medium">-{{ product.discount }}%</span>
          </div>

          <button type="button"
            class="w-full bg-purple-600 hover:bg-purple-700 text-white text-sm font-medium py-2 rounded-lg transition-colors duration-200">
            Add to Cart
          </button>
        </div>
      </div>
    </section>

  </div>
</template>

<script setup lang="ts">
import { RouterLink } from 'vue-router'
import { reactive } from 'vue'
import {
  Truck,
  RotateCcw,
  ShieldCheck,
  Headphones,
  ShoppingBag,
  Home,
  Watch,
  Camera,
  Palette,
  Heart,
  ChevronDown,
} from '@lucide/vue'

// Import images directly so Vite processes and hashes them correctly.
// A plain string path like '../assets/headphone.png' assigned to a JS
// variable is NOT rewritten by Vite at build time — only static src=""
// attributes in <template> get that treatment. Importing gives us a
// resolved URL string that works in both dev and production builds.
import headphoneImg from '../assets/headphone.png'
import watchImg from '../assets/watch.png'
import cameraImg from '../assets/camera.png'
import shoesImg from '../assets/shoes.png'
// import backpackImg from '../assets/backpack.png'
// import sunglassesImg from '../assets/sunglasses.png'

const trustBadges = [
  { title: 'Free Shipping', subtitle: 'On orders over $80', icon: Truck },
  { title: '30 Days Return', subtitle: 'Money back guarantee', icon: RotateCcw },
  { title: 'Secure Payment', subtitle: '100% secure payment', icon: ShieldCheck },
  { title: '24/7 Support', subtitle: 'Dedicated support', icon: Headphones },
]

const categories = [
  { name: 'Electronics', count: 120, icon: Headphones, link: '/categories/electronics' },
  { name: 'Clothing', count: 84, icon: ShoppingBag, link: '/categories/clothing' },
  { name: 'Shoes', count: 68, icon: Watch, link: '/categories/shoes' },
  { name: 'Accessories', count: 92, icon: Camera, link: '/categories/accessories' },
  { name: 'Home & Living', count: 54, icon: Home, link: '/categories/home-living' },
  { name: 'Beauty', count: 48, icon: Palette, link: '/categories/beauty' },
]

const products = reactive([
  { name: 'Wireless Headphones', price: 59.99, originalPrice: 99.99, discount: 40, image: headphoneImg, wishlisted: false },
  { name: 'Smart Watch', price: 129.99, originalPrice: 199.99, discount: 35, image: watchImg, wishlisted: false },
  { name: 'DSLR Camera', price: 489.99, originalPrice: 599.99, discount: 25, image: cameraImg, wishlisted: false },
  { name: 'Running Shoes', price: 75.99, originalPrice: 110.99, discount: 30, image: shoesImg, wishlisted: false },
  { name: 'Backpack', price: 38.99, originalPrice: 65.99, discount: 30, image: shoesImg, wishlisted: false },
  { name: 'Sunglasses', price: 19.99, originalPrice: 28.99, discount: 30, image: watchImg, wishlisted: false },
])
</script>