<template>
  <Layout>
    <h2 class="text-2xl font-bold text-gray-800 mb-4">Daftar User</h2>

    <p v-if="loading" class="text-gray-500">Memuat data...</p>
    <p v-if="error" class="text-red-500">{{ error }}</p>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
      <div
        v-for="user in users"
        :key="user.id"
        class="bg-white rounded-xl shadow p-4 flex flex-col items-center text-center"
      >
        <img :src="user.avatar" class="w-20 h-20 rounded-full mb-3" />
        <p class="font-semibold text-gray-800">{{ user.first_name }} {{ user.last_name }}</p>
        <p class="text-sm text-gray-500 mb-3">{{ user.email }}</p>
        <router-link :to="`/users/${user.id}`"
          class="bg-blue-500 text-white px-4 py-1 rounded hover:bg-blue-600 text-sm transition">
          Lihat Detail
        </router-link>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const users = ref([])
const loading = ref(false)
const error = ref('')
const API_KEY = 'pub_8941782dcf603eb67b86ad4e453aa788a0a8647bed37f1d08a0b2f0d5de42ffd'

onMounted(async () => {
  loading.value = true
  try {
    const res = await axios.get('https://reqres.in/api/users', {
      headers: { 'x-api-key': API_KEY }
    })
    users.value = res.data.data
  } catch {
    error.value = 'Gagal memuat data user.'
  } finally {
    loading.value = false
  }
})
</script>