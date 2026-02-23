<script setup lang="ts">
import { VueFlow, useVueFlow } from '@vue-flow/core'
import { Background } from '@vue-flow/background'
import { Controls } from '@vue-flow/controls'
import { ref, reactive } from 'vue'

// Vue Flow Styles
import '@vue-flow/core/dist/style.css'
import '@vue-flow/core/dist/theme-default.css'
import '@vue-flow/controls/dist/style.css'

const { onPaneClick, onConnect, addEdges } = useVueFlow()

const nodes = ref([
  {
    id: '1',
    type: 'input',
    label: 'GitHub Source',
    position: { x: 50, y: 50 },
    class: 'gitops-node source-node',
    data: { icon: 'i-simple-icons-github' }
  },
  {
    id: '2',
    label: 'CI Build (Nuxt)',
    position: { x: 300, y: 150 },
    class: 'gitops-node build-node',
    data: { icon: 'i-heroicons-bolt' }
  },
  {
    id: '3',
    type: 'output',
    label: 'Production (K8s)',
    position: { x: 550, y: 50 },
    class: 'gitops-node deploy-node',
    data: { icon: 'i-heroicons-server-stack' }
  }
])

const edges = ref([
  { id: 'e1-2', source: '1', target: '2', animated: true, label: 'Trigger' },
  { id: 'e2-3', source: '2', target: '3', animated: true, label: 'Deploy' }
])

onConnect((params) => {
  addEdges([params])
})

const navItems = [
  { label: 'Explore', icon: 'i-heroicons-sparkles', to: '/' },
  { label: 'Workflow Editor', icon: 'i-heroicons-share', to: '/flow' },
  { label: 'Login Page', icon: 'i-heroicons-lock-closed', to: '/login' }
]
</script>

<template>
  <div class="flex h-screen bg-gray-50 dark:bg-gray-950 overflow-hidden font-sans">
    <!-- Sidebar -->
    <aside class="w-64 border-r border-gray-100 dark:border-gray-800 bg-white dark:bg-gray-900 hidden md:flex flex-col z-20">
      <div class="p-6 border-b border-gray-100 dark:border-gray-800 flex items-center space-x-2">
        <UIcon name="i-heroicons-sparkles" class="w-6 h-6 text-primary" />
        <span class="font-bold text-xl tracking-tight text-gray-900 dark:text-white">Boilerplate</span>
      </div>
      
      <div class="flex-1 overflow-auto py-4">
        <UNavigationMenu orientation="vertical" :items="navItems" class="px-2" />
        
        <div class="p-4 mt-4">
          <p class="text-xs font-bold text-gray-400 uppercase tracking-widest px-2 mb-4">Node Palette</p>
          <div class="space-y-2">
            <div class="p-3 bg-gray-50 dark:bg-gray-800 rounded-xl border border-gray-100 dark:border-gray-700 cursor-move flex items-center space-x-3 text-sm">
              <UIcon name="i-heroicons-plus-circle" class="text-primary" />
              <span>Generic Step</span>
            </div>
            <div class="p-3 bg-gray-50 dark:bg-gray-800 rounded-xl border border-gray-100 dark:border-gray-700 cursor-move flex items-center space-x-3 text-sm">
              <UIcon name="i-heroicons-shield-check" class="text-green-500" />
              <span>Security Scan</span>
            </div>
          </div>
        </div>
      </div>

      <div class="p-4 border-t border-gray-100 dark:border-gray-800">
        <UButton block to="/" variant="ghost" color="neutral" icon="i-heroicons-arrow-left">
          Back to Dashboard
        </UButton>
      </div>
    </aside>

    <!-- Main Content -->
    <main class="flex-1 flex flex-col overflow-hidden relative">
      <!-- Header -->
      <header class="h-16 border-b border-gray-100 dark:border-gray-800 bg-white/80 dark:bg-gray-900/80 backdrop-blur-md flex items-center justify-between px-8 z-10">
        <div class="flex items-center space-x-4">
          <UBreadcrumb :items="[{ label: 'Home', to: '/' }, { label: 'Workflow Editor' }]" />
          <UBadge color="primary" variant="subtle">Live Editor</UBadge>
        </div>
        <div class="flex items-center space-x-4">
          <UColorModeButton />
          <UButton color="neutral" icon="i-heroicons-cloud-arrow-up">Save Workflow</UButton>
        </div>
      </header>

      <!-- Flow Canvas -->
      <div class="flex-1 relative bg-white dark:bg-gray-950">
        <VueFlow
          v-model:nodes="nodes"
          v-model:edges="edges"
          :default-viewport="{ zoom: 1.2 }"
          :min-zoom="0.2"
          :max-zoom="4"
          fit-view-on-init
          class="gitops-flow"
        >
          <Background pattern-color="#aaa" :gap="16" />
          <Controls position="bottom-right" />
        </VueFlow>
      </div>
    </main>
  </div>
</template>

<style>
@reference "tailwindcss";

/* Global Vue Flow Overrides */
.gitops-flow .vue-flow__node {
  @apply rounded-2xl border-2 p-4 shadow-lg transition-all duration-300 backdrop-blur-md;
}

.gitops-node {
  min-width: 180px;
  @apply bg-white/90 dark:bg-gray-900/90 border-gray-200 dark:border-gray-800;
}

.source-node {
  @apply border-blue-500/50 shadow-blue-500/10;
}

.build-node {
  @apply border-blue-500/50;
}

.deploy-node {
  @apply border-green-500/50 shadow-green-500/10;
}

.vue-flow__edge-path {
  @apply stroke-blue-500/50 stroke-2;
}

.vue-flow__handle {
  @apply w-3 h-3 bg-blue-500 border-2 border-white dark:border-gray-950;
}

.vue-flow__controls {
  @apply bg-white/80! dark:bg-gray-900/80! backdrop-blur-md! border! border-gray-100! dark:border-gray-800! rounded-2xl! p-1! shadow-xl!;
}

.vue-flow__controls-button {
  @apply border-none! rounded-xl! hover:bg-gray-100! dark:hover:bg-gray-800! transition-colors;
}
</style>
