<script setup>
import { toRef } from 'vue';
import { useRouter } from 'vue-router';
import FluentIcon from 'shared/components/FluentIcon/Index.vue';
import HeaderActions from './HeaderActions.vue';
import AvailabilityContainer from 'widget/components/Availability/AvailabilityContainer.vue';
import { useAvailability } from 'widget/composables/useAvailability';

const props = defineProps({
  avatarUrl: { type: String, default: '' },
  title: { type: String, default: '' },
  showPopoutButton: { type: Boolean, default: false },
  showBackButton: { type: Boolean, default: false },
  availableAgents: { type: Array, default: () => [] },
});

const availableAgents = toRef(props, 'availableAgents');

const router = useRouter();
const { isOnline } = useAvailability(availableAgents);

const onBackButtonClick = () => {
  router.replace({ name: 'home' });
};
</script>

<template>
  <header
    class="flex items-center justify-between w-full gap-3 px-4 py-4 border-b border-[#c5cbd3] bg-white"
  >
    <div class="flex items-center min-w-0">
      <button
        v-if="showBackButton"
        class="flex items-center justify-center w-6 h-6 ltr:-ml-1 rtl:-mr-1 ltr:mr-2 rtl:ml-2 text-[#073e91]"
        @click="onBackButtonClick"
      >
        <FluentIcon icon="chevron-left" size="20" />
      </button>
      <img
        v-if="avatarUrl"
        class="w-10 h-10 ltr:mr-2 rtl:ml-2 border border-[#00b8ff] object-cover"
        :src="avatarUrl"
        alt="avatar"
      />
      <div class="flex flex-col min-w-0 gap-0.5">
        <div
          class="flex items-center text-[16px] font-bold leading-6 text-[#073e91] min-w-0"
        >
          <span v-dompurify-html="title" class="truncate ltr:mr-1 rtl:ml-1" />
          <div
            :class="`h-1.5 w-1.5 rounded-full ${isOnline ? 'bg-[#00b8ff]' : 'hidden'}`"
          />
        </div>
        <AvailabilityContainer
          :agents="availableAgents"
          :show-header="false"
          :show-avatars="false"
          text-classes="text-[14px] leading-5 text-[#6b83af]"
        />
      </div>
    </div>
    <HeaderActions :show-popout-button="showPopoutButton" />
  </header>
</template>
