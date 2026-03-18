<script setup>
import AvailabilityContainer from 'widget/components/Availability/AvailabilityContainer.vue';

defineProps({
  availableAgents: { type: Array, default: () => [] },
});
</script>

<template>
  <div class="flex flex-col gap-1.5 w-full">
    <AvailabilityContainer :agents="availableAgents" show-header show-avatars />
  </div>
</template>
