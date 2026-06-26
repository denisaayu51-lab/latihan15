<template>
  <Layout>
    <div class="max-w-md">
      <h2 class="text-2xl font-bold text-gray-800 mb-4">Detail User</h2>

      <p v-if="loading" class="text-gray-500">Memuat...</p>
      <p v-if="error" class="text-red-500">{{ error }}</p>

      <div v-if="user" class="bg-white rounded-xl shadow p-6 flex flex-col items-center text-center">
        <img :src="user.avatar" class="w-28 h-28 rounded-full mb-4" />
        <h3 class="text-xl font-bold text-gray-800">{{ user.first_name }} {{ user.last_name }}</h3>
        <p class="text-gray-500 mb-1">{{ user.email }}</p>
        <p class="text-sm text-gray-400">ID: {{ user.id }}</p>
      </div>

      <router-link to="/users"
        class="inline-block mt-4 text-blue-500 hover:underline">
        ← Kembali ke Daftar
      </router-link>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const route = useRoute()
const user = ref(null)
const loading = ref(false)
const error = ref('')
const API_KEY = 'pub_8941782dcf603eb67b86ad4e453aa788a0a8647bed37f1d08a0b2f0d5de42ffd'

onMounted(async () => {
  loading.value = true
  try {
    const res = await axios.get(`https://reqres.in/api/users/${route.params.id}`, {
      headers: { 'x-api-key': API_KEY }
    })
    user.value = res.data.data
  } catch {
    error.value = 'Gagal memuat detail user.'
  } finally {
    loading.value = false
  }
})
</script>