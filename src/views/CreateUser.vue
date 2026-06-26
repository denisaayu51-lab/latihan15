<template>
  <Layout>
    <div class="max-w-md">
      <h2 class="text-2xl font-bold text-gray-800 mb-4">Buat User Baru</h2>

      <div class="bg-white rounded-xl shadow p-6 flex flex-col gap-4">
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Nama</label>
          <input v-model="form.name" placeholder="Masukkan nama"
            class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:outline-none focus:ring-2 focus:ring-blue-400" />
        </div>
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Pekerjaan</label>
          <input v-model="form.job" placeholder="Masukkan pekerjaan"
            class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:outline-none focus:ring-2 focus:ring-blue-400" />
        </div>
        <button @click="createUser" :disabled="loading"
          class="bg-green-500 text-white py-2 rounded-lg hover:bg-green-600 transition disabled:opacity-50">
          {{ loading ? 'Mengirim...' : 'Buat User' }}
        </button>
      </div>

      <div v-if="result" class="mt-4 bg-green-50 border border-green-300 rounded-xl p-4">
        <h3 class="font-bold text-green-700 mb-2">✅ User Berhasil Dibuat!</h3>
        <p><span class="font-medium">ID:</span> {{ result.id }}</p>
        <p><span class="font-medium">Nama:</span> {{ result.name }}</p>
        <p><span class="font-medium">Pekerjaan:</span> {{ result.job }}</p>
        <p><span class="font-medium">Dibuat:</span> {{ result.createdAt }}</p>
      </div>

      <p v-if="error" class="mt-3 text-red-500">{{ error }}</p>
    </div>
  </Layout>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'
import Layout from '../components/Layout.vue'

const form = ref({ name: '', job: '' })
const result = ref(null)
const loading = ref(false)
const error = ref('')
const API_KEY = 'pub_8941782dcf603eb67b86ad4e453aa788a0a8647bed37f1d08a0b2f0d5de42ffd'

const createUser = async () => {
  if (!form.value.name || !form.value.job) {
    error.value = 'Nama dan pekerjaan wajib diisi!'
    return
  }
  loading.value = true
  error.value = ''
  result.value = null
  try {
    const res = await axios.post('https://reqres.in/api/users', {
      name: form.value.name,
      job: form.value.job,
    }, {
      headers: { 'x-api-key': API_KEY }
    })
    result.value = res.data
    form.value = { name: '', job: '' }
  } catch {
    error.value = 'Gagal membuat user.'
  } finally {
    loading.value = false
  }
}
</script>