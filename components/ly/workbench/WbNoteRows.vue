<!-- Workbench: field-note rows (the home and the journal): the date in mono, the title in the display face, the cover. -->
<template>
  <div class="wb-nl">
    <router-link v-for="b in posts" :key="b.id" :to="postRoute(b)">
      <time v-if="b.created_at" :datetime="b.created_at" class="wb-nl-d">{{ day(b.created_at) }}</time><span v-else class="wb-nl-d"></span>
      <span class="wb-nl-t"><b><bdi>{{ b.title }}</bdi></b><small v-if="b.desc || b.description"><bdi>{{ b.desc || b.description }}</bdi></small></span>
      <span class="wb-photo"><img v-if="b.image" :src="img(b)" alt="" loading="lazy" /></span>
      <ly-icon name="arrow" />
    </router-link>
  </div>
</template>

<script>
import LyIcon from "../LyIcon.vue";
import { postRoute } from "../../kalio/pages/kalio-journal";

export default {
  name: "WbNoteRows",
  components: { LyIcon },
  props: { posts: { type: Array, default: () => [] } },
  methods: {
    postRoute,
    img(b) {
      return window.CDN.GET_SHOP_IMAGE_PATH(b.image, null);
    },
    day(iso) {
      const d = new Date(iso);
      if (isNaN(d.getTime())) return "";
      try {
        return d.toLocaleDateString(document.documentElement.lang || "en", { year: "numeric", month: "2-digit", day: "2-digit" });
      } catch {
        return d.toDateString();
      }
    },
  },
};
</script>
