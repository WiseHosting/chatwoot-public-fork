<script>
import FluentIcon from 'shared/components/FluentIcon/Index.vue';

export default {
  name: 'FooterReplyTo',
  components: { FluentIcon },
  props: {
    inReplyTo: {
      type: Object,
      default: () => {},
    },
  },
  emits: ['dismiss'],
  computed: {
    replyToAttachment() {
      if (!this.inReplyTo?.attachments?.length) {
        return '';
      }

      const [{ file_type: fileType } = {}] = this.inReplyTo.attachments;
      return this.$t(`ATTACHMENTS.${fileType}.CONTENT`);
    },
  },
};
</script>

<template>
  <div
    class="mx-4 mb-4 border border-[#ebedf0] bg-[#ebedf0] px-3 py-2 text-[14px] leading-5 text-[#022154] flex items-center gap-2"
  >
    <div class="items-center flex-grow truncate">
      <strong>{{ $t('FOOTER_REPLY_TO.REPLY_TO') }}</strong>
      {{ inReplyTo.content || replyToAttachment }}
    </div>
    <button
      class="items-end flex-shrink-0 p-1 text-[#022154]"
      @click="$emit('dismiss')"
    >
      <FluentIcon icon="dismiss" size="12" />
    </button>
  </div>
</template>
