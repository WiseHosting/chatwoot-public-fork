<script>
import TeamAvailability from 'widget/components/TeamAvailability.vue';
import { mapGetters } from 'vuex';
import { useRouter } from 'vue-router';
import configMixin from 'widget/mixins/configMixin';
import homeHero from 'widget/assets/images/home-hero.png';
export default {
  name: 'Home',
  components: {
    TeamAvailability,
  },
  mixins: [configMixin],
  setup() {
    const router = useRouter();
    return { router, homeHero };
  },
  computed: {
    ...mapGetters({
      availableAgents: 'agent/availableAgents',
      conversationSize: 'conversation/getConversationSize',
      unreadMessageCount: 'conversation/getUnreadMessageCount',
    }),
  },
  methods: {
    startConversation() {
      if (this.preChatFormEnabled && !this.conversationSize) {
        return this.router.replace({ name: 'prechat-form' });
      }
      return this.router.replace({ name: 'messages' });
    },
  },
};
</script>

<template>
  <div class="flex flex-col flex-1 bg-[#f6f7f8]">
    <div class="relative flex-1 overflow-hidden">
      <img
        :src="homeHero"
        alt=""
        class="absolute inset-0 h-full w-full object-cover opacity-50"
      />
      <div
        class="absolute inset-x-0 bottom-0 h-[42%] bg-[linear-gradient(180deg,rgba(214,231,249,0)_0%,rgba(166,201,245,0.58)_58%,rgba(108,161,234,0.82)_100%)]"
      />
      <div class="absolute inset-x-4 bottom-4">
        <div class="border border-b-[5px] border-[#b0b8c4] bg-white p-4">
          <TeamAvailability
            :available-agents="availableAgents"
            :has-conversation="!!conversationSize"
            :unread-count="unreadMessageCount"
            @start-conversation="startConversation"
          />

          <button
            class="mt-5 flex items-center justify-center w-full h-[52px] gap-2 text-[16px] font-semibold text-[#074294] bg-[radial-gradient(circle_at_50%_80%,#00b8ff_0%,#098ff2_60%,#1266e5_100%)] shadow-[0_7px_0_0_#074294]"
            @click="startConversation"
          >
            <span>
              {{
                conversationSize
                  ? $t('CONTINUE_CONVERSATION')
                  : $t('START_CONVERSATION')
              }}
            </span>
            <i class="i-lucide-chevron-right size-5" />
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
