<!-- Workbench: field notes: the shop's four newest posts as rows (the date in mono, the title, the cover); Selldone's demo
     posts (another shop's pictures) are left out; hidden without posts. -->
<template>
  <section v-if="posts.length" :aria-label="t('wb.ftr.notes', 'Field notes')" class="wb-sec wb-notes">
    <div class="wrap">
      <wb-shead :more="t('wb.home.allPosts', 'All posts')" :title="t('wb.ftr.notes', 'Field notes')" :to="blogTo" />
      <wb-note-rows :posts="posts" />
    </div>
  </section>
</template>

<script>
import WbShead from "./WbShead.vue";
import WbNoteRows from "../WbNoteRows.vue";
import wbHome from "./wb-home";
import { isDemoPost, journalPage, journalRoute } from "../../../kalio/pages/kalio-journal";

export default {
  name: "WbNotes",
  components: { WbShead, WbNoteRows },
  mixins: [wbHome],
  data: () => ({ posts: [] }),
  computed: {
    blogTo() {
      return journalRoute();
    },
  },
  mounted() {
    journalPage({ page: 1, limit: 12 })
      .then(({ articles }) => {
        const list = (articles || []).filter((b) => !isDemoPost(b, this.shop)).sort((a, b) => String(b.created_at || "").localeCompare(String(a.created_at || "")));
        this.posts = list.slice(0, 4);
      })
      .catch(() => (this.posts = []));
  },
};
</script>
