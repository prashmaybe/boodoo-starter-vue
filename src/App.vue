<script setup lang="ts">
import { ref } from 'vue';
import { useDisclosure } from 'boodoo/vue';

const dark = ref(false);
const { isOpen, toggle } = useDisclosure(false);

function toggleTheme() {
  dark.value = !dark.value;
  document.documentElement.setAttribute('data-boodoo-theme', dark.value ? 'dark' : 'light');
}
</script>

<template>
  <div class="min-vh-100 d-flex flex-column">
    <header class="navbar navbar-expand-lg border-bottom bg-body">
      <div class="container">
        <a class="navbar-brand fw-bold" href="/"><span>boodoo + vue</span></a>
        <button type="button" class="btn btn-outline-secondary btn-sm" @click="toggleTheme">
          <span>{{ dark ? 'Light Mode' : 'Dark Mode' }}</span>
        </button>
      </div>
    </header>

    <main class="container py-5 flex-grow-1">
      <section class="text-center mb-5">
        <span class="badge bg-primary mb-2">Vue 3 + TypeScript + Vite</span>
        <h1 class="display-5 fw-bold mb-3">Boodoo Vue Starter</h1>
        <p class="lead text-muted mb-4">
          Composition API, Boodoo CSS, and TypeScript ready out of the box.
        </p>
        <button type="button" class="btn btn-primary" @click="toggle">
          <span>{{ isOpen ? 'Hide Details' : 'Show Details' }}</span>
        </button>
        <div v-if="isOpen" class="alert alert-info mt-4 text-start" role="status">
          <p class="mb-0">
            Powered by <code>useDisclosure</code> from <code>boodoo/vue</code>.
          </p>
        </div>
      </section>

      <section class="row g-4">
        <div class="col-md-4">
          <div class="card h-100">
            <div class="card-body">
              <h2 class="h5 card-title">Composition API</h2>
              <p class="card-text text-muted">Reactive composables from <code>boodoo/vue</code>.</p>
            </div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card h-100">
            <div class="card-body">
              <h2 class="h5 card-title">Design Tokens</h2>
              <p class="card-text text-muted">Shared spacing, color, and typography tokens.</p>
            </div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card h-100">
            <div class="card-body">
              <h2 class="h5 card-title">Dark Mode</h2>
              <p class="card-text text-muted">Runtime theme switching with zero rebuilds.</p>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-top py-4">
      <div class="container text-center">
        <p class="text-muted mb-0">Built with Boodoo Framework</p>
      </div>
    </footer>
  </div>
</template>
