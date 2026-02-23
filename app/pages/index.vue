<script setup lang="ts">
const columns = [{
  accessorKey: 'feature',
  header: 'Feature'
}, {
  accessorKey: 'status',
  header: 'Status'
}, {
  accessorKey: 'description',
  header: 'Description'
}]

const features: { feature: string, status: string, statusColor: 'success' | 'primary' | 'neutral' | 'secondary' | 'info' | 'warning' | 'error', description: string }[] = [{
  feature: 'Nuxt 4',
  status: 'Ready',
  statusColor: 'success',
  description: 'Using the new /app directory structure.'
}, {
  feature: 'Nuxt UI v4',
  status: 'Integrated',
  statusColor: 'primary',
  description: 'Built on Radix Vue and TanStack Table.'
}, {
  feature: 'Tailwind 4',
  status: 'Enabled',
  statusColor: 'success',
  description: 'Modern CSS-first framework.'
}, {
  feature: 'Dark Mode',
  status: 'Native',
  statusColor: 'neutral',
  description: 'Seamless theme switching.'
}]

const navItems = [
  { label: 'Explore', icon: 'i-heroicons-sparkles', to: '/' },
  { label: 'Workflow Editor', icon: 'i-heroicons-share', to: '/flow' },
  { label: 'Login Page', icon: 'i-heroicons-lock-closed', to: '/login' },
  { label: 'Components', icon: 'i-heroicons-cube', to: '#' },
  { label: 'Documentation', icon: 'i-heroicons-book-open', to: '#' }
]

const steps = [
  { 
    title: 'Initialize Nuxt', 
    command: 'npx create-nuxt-app@latest .', // Symbolic for npx usage
    details: 'This project uses Nuxt 4 (compatibility mode).'
  },
  { 
    title: 'Add Nuxt UI', 
    command: 'npm install @nuxt/ui', 
    details: 'v4 provides a unified UI system.'
  },
  { 
    title: 'CSS Configuration', 
    command: 'import "tailwindcss" \n @import "@nuxt/ui";', 
    details: 'Tailwind 4 is configured in main.css.'
  }
]
</script>

<template>
  <div class="flex h-screen bg-white dark:bg-gray-950 overflow-hidden font-sans">
    <!-- Sidebar -->
    <aside class="w-64 border-r border-gray-100 dark:border-gray-800 bg-gray-50/50 dark:bg-gray-900 hidden md:flex flex-col">
      <div class="p-6 border-b border-gray-100 dark:border-gray-800 flex items-center space-x-2">
        <UIcon name="i-heroicons-sparkles" class="w-6 h-6 text-primary" />
        <span class="font-bold text-xl tracking-tight text-gray-900 dark:text-white">Boilerplate</span>
      </div>
      
      <div class="flex-1 overflow-auto py-4">
        <UNavigationMenu orientation="vertical" :items="navItems" class="px-2" />
      </div>

      <div class="p-4 border-t border-gray-100 dark:border-gray-800">
        <UButton block to="/" variant="ghost" color="neutral" icon="i-heroicons-arrow-left">
          Back to Dashboard
        </UButton>
      </div>
    </aside>

    <!-- Main Content -->
    <main class="flex-1 flex flex-col overflow-hidden">
      <!-- Header -->
      <header class="h-16 border-b border-gray-100 dark:border-gray-800 bg-white/80 dark:bg-gray-900/80 backdrop-blur-md flex items-center justify-between px-8 z-10">
        <UBreadcrumb :items="[{ label: 'Home' }, { label: 'Explore' }]" />
        <div class="flex items-center space-x-4">
          <UColorModeButton />
          <UButton color="neutral" icon="i-heroicons-cloud-arrow-up">Save Workflow</UButton>
        </div>
      </header>

      <!-- Scrollable Area -->
      <div class="flex-1 overflow-auto p-8 space-y-12">
        <!-- Hero Section -->
        <section class="relative py-12 px-6 rounded-3xl overflow-hidden bg-gradient-to-br from-primary-500/10 via-transparent to-primary-500/10">
          <div class="max-w-3xl space-y-6">
            <UBadge variant="subtle" size="lg" icon="i-heroicons-bolt">Nuxt 4 + Nuxt UI v4</UBadge>
            <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 dark:text-white leading-tight">
              The Premium <br />
              <span class="text-primary">Boilerplate</span>
            </h1>
            <p class="text-xl text-gray-500 dark:text-gray-400 max-w-xl">
              A meticulously crafted starter template built with the latest technologies. 
              Clean architecture, unified UI, and modern developer experience.
            </p>
            <div class="flex items-center space-x-4 pt-4">
              <UButton size="xl" color="primary">View Docs</UButton>
              <UButton size="xl" variant="ghost" color="neutral" icon="i-heroicons-play-circle">Watch Demo</UButton>
            </div>
          </div>
        </section>

        <!-- Tech Stack Section -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
          <UCard class="shadow-sm border-gray-100 dark:border-gray-800">
            <template #header>
              <h3 class="text-lg font-bold">Tech Stack</h3>
            </template>
            <UTable :data="features" :columns="columns">
              <template #status-cell="{ row }">
                <UBadge :color="row.original.statusColor" variant="subtle" size="sm">{{ row.original.status }}</UBadge>
              </template>
            </UTable>
          </UCard>

          <UCard class="shadow-sm border-gray-100 dark:border-gray-800">
            <template #header>
              <h3 class="text-lg font-bold">How it was built</h3>
            </template>
            <div class="space-y-6">
              <div v-for="(step, index) in steps" :key="index" class="flex items-start space-x-4">
                <div class="flex-shrink-0 w-8 h-8 rounded-full bg-primary-100 dark:bg-primary-900/30 flex items-center justify-center text-primary font-bold">
                  {{ index + 1 }}
                </div>
                <div class="space-y-1">
                  <p class="font-semibold text-gray-900 dark:text-white">{{ step.title }}</p>
                  <p class="text-sm text-gray-500 dark:text-gray-400">{{ step.details }}</p>
                  <code class="block mt-2 p-2 bg-gray-100 dark:bg-gray-800 rounded text-xs font-mono select-all">
                    {{ step.command }}
                  </code>
                </div>
              </div>
            </div>
          </UCard>
        </div>

        <!-- Call to Action -->
        <footer class="py-12 border-t border-gray-100 dark:border-gray-800 text-center space-y-4">
          <h2 class="text-2xl font-bold">Ready to build your next big thing?</h2>
          <p class="text-gray-500 max-w-lg mx-auto">
            This boilerplate is yours to customize. No complex configurations, just pure development.
          </p>
          <UButton color="primary" size="lg" icon="i-heroicons-arrow-right" trailing>
            Start Developing
          </UButton>
        </footer>
      </div>
    </main>
  </div>
</template>

<style scoped>
.font-sans {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
}
</style>
