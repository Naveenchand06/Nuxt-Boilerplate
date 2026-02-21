<script setup lang="ts">
definePageMeta({
  layout: false
})

const router = useRouter()
const toast = useToast()

const state = reactive({
  email: '',
  password: ''
})

const loading = ref(false)

async function onSubmit() {
  loading.value = true
  // Mock login delay
  await new Promise(resolve => setTimeout(resolve, 1000))
  
  toast.add({
    title: 'Success',
    description: 'Logged in successfully!',
    color: 'success'
  })
  
  router.push('/')
}
</script>

<template>
  <div class="min-h-screen flex items-center justify-center relative overflow-hidden bg-gray-50 dark:bg-gray-950 px-4">
    <!-- Animated Gradient Background -->
    <div class="absolute inset-0 z-0">
      <div class="absolute inset-0 bg-gradient-to-br from-primary-500/20 via-transparent to-primary-600/20 animate-pulse"></div>
      <div class="absolute top-[-10%] left-[-10%] w-[40%] h-[40%] bg-primary-400/10 rounded-full blur-[120px]"></div>
      <div class="absolute bottom-[-10%] right-[-10%] w-[40%] h-[40%] bg-primary-600/10 rounded-full blur-[120px]"></div>
    </div>

    <!-- Theme Toggle -->
    <div class="absolute top-6 right-6 z-20">
      <UColorModeButton />
    </div>

    <!-- Login Card -->
    <UCard class="w-full max-w-md shadow-2xl border-gray-200/50 dark:border-gray-800/50 backdrop-blur-xl bg-white/80 dark:bg-gray-900/80 z-10 transition-all duration-300 hover:shadow-primary-500/10">
      <template #header>
        <div class="flex flex-col items-center text-center space-y-3">
          <div class="p-4 bg-primary-100 dark:bg-primary-900/30 rounded-2xl shadow-inner">
            <UIcon name="i-heroicons-sparkles" class="w-10 h-10 text-primary" />
          </div>
          <div class="space-y-1">
            <h1 class="text-3xl font-extrabold tracking-tight text-gray-900 dark:text-white">Boilerplate</h1>
            <p class="text-sm text-gray-500 dark:text-gray-400">Welcome back! Please sign in to continue.</p>
          </div>
        </div>
      </template>

      <UForm :state="state" @submit="onSubmit" class="space-y-6 py-2">
        <UFormField label="Email address" name="email">
          <UInput 
            v-model="state.email" 
            placeholder="admin@boilerplate.com" 
            icon="i-heroicons-envelope"
            size="xl"
            variant="outline"
            class="w-full transition-shadow focus-within:ring-2 focus-within:ring-primary-500/20"
          />
        </UFormField>

        <UFormField label="Password" name="password">
          <UInput 
            v-model="state.password" 
            type="password" 
            placeholder="••••••••" 
            icon="i-heroicons-lock-closed"
            size="xl"
            variant="outline"
            class="w-full transition-shadow focus-within:ring-2 focus-within:ring-primary-500/20"
          />
        </UFormField>

        <div class="flex items-center justify-between text-sm">
          <UCheckbox label="Stay signed in" />
          <ULink to="#" class="font-medium text-primary hover:text-primary-600 underline-offset-4 hover:underline">
            Forgot password?
          </ULink>
        </div>

        <UButton 
          type="submit" 
          block 
          size="xl" 
          :loading="loading"
          class="shadow-lg shadow-primary-500/20 font-bold"
        >
          Sign In
        </UButton>
      </UForm>

      <template #footer>
        <div class="text-center space-y-4">
          <p class="text-xs text-gray-500 dark:text-gray-400">
            Don't have an account? 
            <ULink to="#" class="text-primary font-semibold hover:underline">Create one</ULink>
          </p>
          <div class="flex items-center justify-center space-x-4 border-t border-gray-100 dark:border-gray-800 pt-4">
            <UButton icon="i-simple-icons-github" variant="ghost" color="gray" size="sm" />
            <UButton icon="i-simple-icons-google" variant="ghost" color="gray" size="sm" />
          </div>
        </div>
      </template>
    </UCard>
  </div>
</template>

<style scoped>
@keyframes pulse {
  0%, 100% { opacity: 0.8; }
  50% { opacity: 0.5; }
}
.animate-pulse {
  animation: pulse 4s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}
</style>
