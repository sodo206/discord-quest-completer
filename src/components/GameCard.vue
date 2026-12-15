<script setup lang="ts">
const props = defineProps<{
  title: string;
  description?: string;
  imageUrl?: string;
  launchId?: string;
}>();

const emit = defineEmits(['launch']);

function launchGame() {
  emit('launch', props.launchId);
}
</script>

<template>
  <div class="panel overflow-hidden transition-transform duration-200 hover:-translate-y-0.5 hover:shadow-2xl">
    <div class="relative h-44 bg-surface-2">
      <img v-if="imageUrl" :src="imageUrl" alt="Game cover" class="h-full w-full object-cover" />
      <div v-else class="flex h-full w-full items-center justify-center">
        <span class="text-sm text-faint">No image</span>
      </div>
      <div class="pointer-events-none absolute inset-x-0 bottom-0 h-16 bg-gradient-to-t from-surface to-transparent"></div>
    </div>
    <div class="p-4">
      <h3 class="mb-1 text-sm font-semibold text-ink">{{ title }}</h3>
      <p v-if="description" class="mb-4 text-xs leading-relaxed text-muted">{{ description }}</p>
      <button type="button" class="btn btn-primary w-full" @click="launchGame">
        Launch
      </button>
    </div>
  </div>
</template>
