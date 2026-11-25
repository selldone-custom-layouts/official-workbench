<!-- Workbench: a section head: the section's number in a mono tag (a CSS counter, so a hidden section never leaves a
     gap; letters on the product page), the title in the display face, an optional "more" button. -->
<template>
  <div class="wb-shead">
    <span aria-hidden="true" class="wb-k wb-num"></span>
    <h2><slot>{{ title }}</slot></h2>
    <router-link v-if="to && more" :to="to" class="btn wb-o sm wb-more">{{ more }}<ly-icon name="arrow" /></router-link>
  </div>
</template>

<script>
import LyIcon from "../../LyIcon.vue";

export default {
  name: "WbShead",
  components: { LyIcon },
  props: {
    title: { type: String, default: "" },
    more: { type: String, default: "" },
    to: { type: [Object, String], default: null },
  },
};
</script>
