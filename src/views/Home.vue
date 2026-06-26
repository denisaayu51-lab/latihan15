<template>
  <Layout>
    <div class="max-w-xl">
      <h2 class="text-2xl font-bold text-gray-800 mb-3">Selamat Datang! 👋</h2>
      <p class="text-gray-600 mb-6">Ini adalah aplikasi manajemen user sederhana yang dibuat menggunakan Vue 3, Tailwind CSS, dan ReqRes API.</p>
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <router-link to="/users"
          class="bg-blue-500 text-white text-center px-4 py-3 rounded-lg hover:bg-blue-600 transition">
          👥 Lihat Daftar User
        </router-link>
        <router-link to="/create"
          class="bg-green-500 text-white text-center px-4 py-3 rounded-lg hover:bg-green-600 transition">
          ➕ Buat User Baru
        </router-link>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '../components/Layout.vue'
</script>