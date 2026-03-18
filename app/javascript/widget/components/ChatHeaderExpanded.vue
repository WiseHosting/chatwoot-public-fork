<script setup>
import { useMessageFormatter } from 'shared/composables/useMessageFormatter';

defineProps({
  avatarUrl: {
    type: String,
    default: '',
  },
  introHeading: {
    type: String,
    default: '',
  },
  introBody: {
    type: String,
    default: '',
  },
});

const { formatMessage } = useMessageFormatter();
</script>

<template>
  <header class="px-4 pt-4 pb-4 border-b border-[#c5cbd3] bg-[#f6f7f8]">
    <div class="flex items-start justify-start">
      <img
        v-if="avatarUrl"
        class="h-12 w-12 border border-[#00b8ff] object-cover"
        :src="avatarUrl"
        alt="Avatar"
      />
    </div>
    <h2
      v-dompurify-html="introHeading"
      class="mt-5 text-[24px] leading-8 font-bold text-[#073e91] line-clamp-3"
    />
    <p
      v-dompurify-html="formatMessage(introBody)"
      class="mt-1 text-[18px] leading-6 text-[#6b83af] [&_a]:underline line-clamp-3"
    />
  </header>
</template>
