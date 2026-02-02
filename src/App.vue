<script setup>
import { ref, computed, onMounted } from 'vue'

const email = ref('')
const password = ref('')
const user = ref(null)

const register = () => {
  localStorage.setItem(
    'user',
    JSON.stringify({ email: email.value, password: password.value })
  )
  alert('Registered successfully')
}

const login = () => {
  const savedUser = JSON.parse(localStorage.getItem('user'))

  if (
    savedUser &&
    savedUser.email === email.value &&
    savedUser.password === password.value
  ) {
    user.value = savedUser
  } else {
    alert('Invalid credentials')
  }
}

const logout = () => {
  user.value = null
}

const goldRate = ref(0)
const grams = ref(0)
const makingCharge = ref(0)

const subtotal = computed(() =>
  goldRate.value * grams.value + makingCharge.value
)

const vat = computed(() => subtotal.value * 0.12)

const finalPrice = computed(() => subtotal.value + vat.value)

onMounted(() => {
  goldRate.value = 3800
})

const isRegisterDisabled = computed(() => {
  return !email.value || !password.value
})

</script>


<template>
  <div class="p-6 max-w-md mx-auto space-y-4">

    <h1 class="text-yellow-600 text-xl font-bold">
      Philippines Gold Rate Calculator
    </h1>

    <!-- AUTH -->
    <div v-if="!user" class="space-y-2">
      <input v-model="email" placeholder="Email" class="border p-2 w-full" />
      <input v-model="password" type="password" placeholder="Password" class="border p-2 w-full" />

      <div class="flex gap-2">
        <button @click="register" :disabled="isRegisterDisabled"
          class="px-4 py-2 text-white"
          :class="isRegisterDisabled
            ? 'bg-green-600 opacity-50 cursor-not-allowed'
            : 'bg-green-600'"
        >
          Register
        </button>
        <button @click="login" class="bg-blue-600 text-white px-4 py-2">
          Login
        </button>
      </div>
    </div>

    <div v-else class="space-y-3">
      <p class="text-sm text-gray-600">Logged in as {{ user.email }}</p>

      <label>
        Gold Rate (PHP / gram)
        <input v-model.number="goldRate" type="number" class="border p-2 w-full" />
      </label>

      <label>
        Grams
        <input v-model.number="grams" type="number" class="border p-2 w-full" />
      </label>

      <label>
        Making Charge (PHP)
        <input v-model.number="makingCharge" type="number" class="border p-2 w-full" />
      </label>

      <div class="bg-yellow-50 p-4 rounded">
        <p>Subtotal: ₱{{ subtotal.toFixed(2) }}</p>
        <p>VAT (12%): ₱{{ vat.toFixed(2) }}</p>
        <p class="font-bold">
          Final Price: ₱{{ finalPrice.toFixed(2) }}
        </p>
      </div>

      <button @click="logout" class="bg-red-600 text-white px-4 py-2">
        Logout
      </button>
    </div>
  </div>
</template>


