<template>
  <aside class="bg-gray-800 text-white w-full md:w-56 min-h-screen p-6">
    <nav class="flex flex-col gap-3">
      <router-link to="/"
        class="px-4 py-2 rounded hover:bg-blue-500 transition"
        active-class="bg-blue-600">
        🏠 Home
      </router-link>
      <router-link to="/users"
        class="px-4 py-2 rounded hover:bg-blue-500 transition"
        active-class="bg-blue-600">
        👥 Daftar User
      </router-link>
      <router-link to="/create"
        class="px-4 py-2 rounded hover:bg-blue-500 transition"
        active-class="bg-blue-600">
        ➕ Buat User
      </router-link>
    </nav>
  </aside>
</template>