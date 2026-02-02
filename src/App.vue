<script setup>
import { ref, computed, onMounted } from 'vue'

// AUTH (demo only)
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

// GOLD PRICING
const goldRate = ref(0) // base 24K price per gram
const grams = ref(0)
const makingCharge = ref(0)

// KARATS
const karat = ref(24)

const karatMultipliers = {
  24: 1,
  22: 0.916,
  18: 0.75,
  14: 0.585,
}

// COMPUTED PRICES
const adjustedGoldRate = computed(() => {
  return goldRate.value * karatMultipliers[karat.value]
})

const subtotal = computed(() =>
  adjustedGoldRate.value * grams.value + makingCharge.value
)

const vat = computed(() => subtotal.value * 0.12)

const finalPrice = computed(() => subtotal.value + vat.value)

// DEMO PH RATE
onMounted(() => {
  goldRate.value = 3800 // 24K PHP / gram
})

// UI STATE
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
      <input
        v-model="email"
        placeholder="Email"
        class="border p-2 w-full"
      />

      <input
        v-model="password"
        type="password"
        placeholder="Password"
        class="border p-2 w-full"
      />

      <div class="flex gap-2">
        <button
          @click="register"
          :disabled="isRegisterDisabled"
          class="px-4 py-2 text-white"
          :class="isRegisterDisabled
            ? 'bg-green-600 opacity-50 cursor-not-allowed'
            : 'bg-green-600'"
        >
          Register
        </button>

        <button
          @click="login"
          class="bg-blue-600 text-white px-4 py-2"
        >
          Login
        </button>
      </div>
    </div>

    <!-- CALCULATOR -->
    <div v-else class="space-y-3">
      <p class="text-sm text-gray-600">
        Logged in as {{ user.email }}
      </p>

      <label>
        Gold Rate (PHP / gram — 24K)
        <input
          v-model.number="goldRate"
          type="number"
          class="border p-2 w-full"
        />
      </label>

      <label>
        Karat
        <select v-model.number="karat" class="border p-2 w-full">
          <option :value="24">24K</option>
          <option :value="22">22K</option>
          <option :value="18">18K</option>
          <option :value="14">14K</option>
        </select>
      </label>

      <label>
        Grams
        <input
          v-model.number="grams"
          type="number"
          class="border p-2 w-full"
        />
      </label>

      <label>
        Making Charge (PHP)
        <input
          v-model.number="makingCharge"
          type="number"
          class="border p-2 w-full"
        />
      </label>

      <div class="bg-yellow-50 p-4 rounded space-y-1">
        <p class="text-sm text-gray-600">
          Effective Rate: ₱{{ adjustedGoldRate.toFixed(2) }} / gram ({{ karat }}K)
        </p>
        <p>Subtotal: ₱{{ subtotal.toFixed(2) }}</p>
        <p>VAT (12%): ₱{{ vat.toFixed(2) }}</p>
        <p class="font-bold">
          Final Price: ₱{{ finalPrice.toFixed(2) }}
        </p>
      </div>

      <button
        @click="logout"
        class="bg-red-600 text-white px-4 py-2"
      >
        Logout
      </button>
    </div>
  </div>
</template>
