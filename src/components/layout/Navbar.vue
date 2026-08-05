<template>
  <nav class="bg-white shadow-lg sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between h-16">
        <!-- Logo -->
        <div class="flex items-center">
          <RouterLink to="/" class="flex items-center group">
            <div class="bg-purple-600 group-hover:bg-purple-700 p-2 rounded-lg transition-colors duration-300">
              <ShoppingBag class="text-white h-5 w-5" />
            </div>
            <span class="ml-3 text-xl font-bold text-gray-800 group-hover:text-purple-600 transition-colors duration-300">
              ShopVue
            </span>
          </RouterLink>
        </div>

        <!-- Main nav -->
        <div class="hidden md:flex items-center space-x-1">
          <RouterLink to="/" :class="['nav-link px-4 py-2 flex items-center rounded-lg transition-colors duration-200', navClass('/')]">
            Home
          </RouterLink>
          <RouterLink to="/shop" :class="['nav-link px-4 py-2 flex items-center rounded-lg transition-colors duration-200', navClass('/shop')]">
            Shop
          </RouterLink>
          <RouterLink to="/categories" :class="['nav-link px-4 py-2 flex items-center rounded-lg transition-colors duration-200', navClass('/categories')]">
            Categories
          </RouterLink>
          <RouterLink to="/contact" :class="['nav-link px-4 py-2 flex items-center rounded-lg transition-colors duration-200', navClass('/contact')]">
            Contact
          </RouterLink>
          <RouterLink to="/about" :class="['nav-link px-4 py-2 flex items-center rounded-lg transition-colors duration-200', navClass('/about')]">
            About
          </RouterLink>

          <form action="/search" class="max-w-xs w-full px-4">
            <div class="relative">
              <input type="text" name="q"
                class="w-full border border-gray-200 h-9 shadow-sm px-4 pr-9 rounded-full text-sm focus:outline-none focus:ring-2 focus:ring-purple-200"
                placeholder="Search products...">
              <button type="submit" class="absolute top-1/2 -translate-y-1/2 right-3">
                <Search class="text-gray-400 h-4 w-4" />
              </button>
            </div>
          </form>
        </div>

        <!-- Right actions -->
        <div class="flex items-center space-x-3">
          <button class="p-2 text-gray-500 hover:text-purple-600 rounded-full hover:bg-gray-100 transition-colors duration-200">
            <Heart class="text-gray-500 h-5 w-5" />
            <span class="sr-only">Wishlist</span>
          </button>

          <button class="p-2 text-gray-500 hover:text-purple-600 rounded-full hover:bg-gray-100 transition-colors duration-200 relative">
            <ShoppingCart class="text-gray-500 h-5 w-5" />
            <span class="sr-only">Cart</span>
          </button>

          <button class="p-2 text-gray-500 hover:text-purple-600 rounded-full hover:bg-gray-100 transition-colors duration-200 relative">
            <Bell class="text-gray-500 h-5 w-5" />
            <span class="sr-only">Notifications</span>
            <span class="absolute top-1 right-1 h-2.5 w-2.5 rounded-full bg-red-500 border-2 border-white"></span>
          </button>

          <div class="hidden md:block h-6 w-px bg-gray-200"></div>

          <div class="dropdown relative">
            <button class="flex items-center space-x-2 focus:outline-none group">
              <div class="relative">
                <div class="h-9 w-9 rounded-full bg-purple-100 flex items-center justify-center text-purple-600 overflow-hidden">
                  <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="User" class="h-full w-full object-cover">
                </div>
                <span class="absolute bottom-0 right-0 h-2.5 w-2.5 rounded-full bg-green-500 border-2 border-white"></span>
              </div>
              <div class="hidden lg:flex flex-col items-start">
                <span class="text-sm font-medium text-gray-700 group-hover:text-purple-600 transition-colors duration-200">
                  John Doe
                </span>
                <span class="text-xs text-gray-500">Admin</span>
              </div>
              <ChevronDown class="hidden lg:inline text-gray-500 group-hover:text-purple-600 h-3 w-3" />
            </button>

            <div class="dropdown-menu absolute right-0 mt-2 w-64 bg-white rounded-lg shadow-xl py-1 z-50 opacity-0 invisible transition-all duration-300 transform -translate-y-2 border border-gray-100">
              <div class="px-4 py-3 border-b border-gray-100">
                <div class="flex items-center">
                  <div class="h-10 w-10 rounded-full bg-purple-100 flex items-center justify-center text-purple-600 overflow-hidden mr-3">
                    <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="User" class="h-full w-full object-cover">
                  </div>
                  <div>
                    <p class="font-medium text-gray-900">John Doe</p>
                    <p class="text-sm text-gray-500">john@example.com</p>
                  </div>
                </div>
              </div>
              <a href="#" class="px-4 py-2.5 text-gray-700 hover:bg-purple-50 hover:text-purple-600 flex items-center transition-colors duration-200">
                <UserCircle class="mr-3 text-gray-400 h-4.5 w-4.5" />
                My Profile
              </a>
              <a href="#" class="px-4 py-2.5 text-gray-700 hover:bg-purple-50 hover:text-purple-600 flex items-center transition-colors duration-200">
                <Settings class="mr-3 text-gray-400 h-4.5 w-4.5" />
                Account Settings
              </a>
              <a href="#" class="px-4 py-2.5 text-gray-700 hover:bg-purple-50 hover:text-purple-600 flex items-center transition-colors duration-200">
                <Mail class="mr-3 text-gray-400 h-4.5 w-4.5" />
                Messages
                <span class="ml-auto bg-purple-600 text-white text-xs font-bold px-2 py-0.5 rounded-full">3</span>
              </a>
              <div class="border-t border-gray-100 my-1"></div>
              <a href="#" class="px-4 py-2.5 text-gray-700 hover:bg-purple-50 hover:text-purple-600 flex items-center transition-colors duration-200">
                <LogOut class="mr-3 text-gray-400 h-4.5 w-4.5" />
                Sign out
              </a>
            </div>
          </div>

          <button id="mobile-menu-button" class="md:hidden p-2 text-gray-600 hover:text-purple-600 rounded-lg hover:bg-gray-100 transition-colors duration-200">
            <Menu class="text-gray-600 h-5.5 w-5.5" />
            <span class="sr-only">Menu</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div id="mobile-menu" class="mobile-menu md:hidden bg-white border-t border-gray-200">
      <div class="px-2 pt-2 pb-4 space-y-1">
        <RouterLink to="/" :class="['px-4 py-3 rounded-lg text-base font-medium flex items-center transition-colors duration-200', navClass('/')]">
          <Home class="mr-3 text-purple-600 h-4.5 w-4.5" />
          Home
        </RouterLink>
        <RouterLink to="/shop" :class="['px-4 py-3 rounded-lg text-base font-medium flex items-center transition-colors duration-200', navClass('/shop')]">
          <ShoppingBag class="mr-3 text-purple-600 h-4.5 w-4.5" />
          Shop
        </RouterLink>
        <RouterLink to="/categories" :class="['px-4 py-3 rounded-lg text-base font-medium flex items-center transition-colors duration-200', navClass('/categories')]">
          <Grid2x2 class="mr-3 text-purple-600 h-4.5 w-4.5" />
          Categories
        </RouterLink>
        <RouterLink to="/deals" :class="['px-4 py-3 rounded-lg text-base font-medium flex items-center transition-colors duration-200', navClass('/deals')]">
          <Tag class="mr-3 text-purple-600 h-4.5 w-4.5" />
          Deals
        </RouterLink>
        <RouterLink to="/about" :class="['px-4 py-3 rounded-lg text-base font-medium flex items-center transition-colors duration-200', navClass('/about')]">
          <Info class="mr-3 text-purple-600 h-4.5 w-4.5" />
          About
        </RouterLink>
        <div class="border-t border-gray-200 pt-2 mt-2">
          <a href="#" class="px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-purple-600 hover:bg-purple-50 flex items-center transition-colors duration-200">
            <UserCircle class="mr-3 text-gray-400 h-4.5 w-4.5" />
            Profile
          </a>
          <a href="#" class="px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-purple-600 hover:bg-purple-50 flex items-center transition-colors duration-200">
            <Settings class="mr-3 text-gray-400 h-4.5 w-4.5" />
            Settings
          </a>
          <a href="#" class="px-4 py-3 rounded-lg text-base font-medium text-gray-700 hover:text-purple-600 hover:bg-purple-50 flex items-center transition-colors duration-200">
            <LogOut class="mr-3 text-gray-400 h-4.5 w-4.5" />
            Sign Out
          </a>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { RouterLink, useRoute } from 'vue-router'
import {
  ShoppingBag,
  Search,
  Heart,
  ShoppingCart,
  Bell,
  ChevronDown,
  UserCircle,
  Settings,
  Mail,
  LogOut,
  Menu,
  Home,
  Grid2x2,
  Tag,
  Info,
} from '@lucide/vue'

const route = useRoute()

const isActive = (path: string) => route.path === path
const isActivePrefix = (path: string) => route.path.startsWith(path)

const navClass = (path: string) => {
  const active = isActive(path) || (path !== '/' && isActivePrefix(path))
  return active
    ? 'text-purple-600 bg-purple-50 shadow-sm'
    : 'text-gray-700 hover:text-purple-600 hover:bg-purple-50'
}
</script>