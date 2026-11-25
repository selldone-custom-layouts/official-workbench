<!--
  Workbench: the field notes (design workbench.js blog()): the breadcrumb, the head ("Field notes", or the topic, tag,
  author or search it is narrowed to), the search (Selldone's own, by the address's ?search=), every post as a dated
  row (the date in mono, the title in the display face, the cover), newest first; "More posts" reads the next page;
  the departments as chips under them. No posts: an honest empty card.
-->
<template>
  <div class="ly ly-journal">
    <div class="wrap wb-lwrap">
      <nav :aria-label="t('wb.ls.crumbs', 'Breadcrumb')" class="wb-crumbs">
        <router-link :to="{ path: '/' }">{{ t("wb.ls.home", "Home") }}</router-link><ly-icon cls="sep" name="right" />
        <template v-if="filtered"><router-link :to="journalRoute()">{{ t("wb.ftr.notes", "Field notes") }}</router-link><ly-icon cls="sep" name="right" /></template>
        <span aria-current="page"><bdi>{{ filtered ? heading : t("wb.ftr.notes", "Field notes") }}</bdi></span>
      </nav>
      <div class="wb-lh">
        <div class="wb-lh-t">
          <span class="wb-k">{{ t("wb.art.journal", "Journal") }}</span>
          <h1 class="wb-lh1"><bdi>{{ filtered ? heading : t("wb.ftr.notes", "Field notes") }}</bdi></h1>
          <p class="wb-ld">{{ filtered ? lede : t("wb.art.notesP", "How to choose, use and look after your tools, written by the shop.") }}</p>
        </div>
        <form v-if="articles.length > 1 || filtered" class="bl-s wb-bls" role="search" @submit.prevent="search">
          <label class="sr" for="bl-q">{{ t("wb.art.search", "Search the field notes") }}</label><ly-icon name="search" /><input
            id="bl-q"
            v-model="q"
            :placeholder="t('wb.art.search', 'Search the field notes')"
            autocomplete="off"
            type="search"
            @input="searchSoon"
          />
        </form>
      </div>
    </div>
    <section :aria-label="t('ly.rd.posts', 'Posts')" class="sec-s wb-blog">
      <div class="wrap">
        <wb-note-rows v-if="articles.length" :posts="articles" />
        <div v-else-if="busy" :aria-label="t('ly.rd.loading', 'Loading the journal')" class="wb-nl" role="status">
          <span v-for="n in 3" :key="n" class="wb-nl-sk"></span>
        </div>
        <ly-empty
          v-else
          :text="filtered ? t('wb.art.noMatchP', 'Try a tool, a department or a brand.') : t('wb.art.noPostsP', 'The shop has not published any field notes yet.')"
          :title="filtered ? t('ly.rd.noMatchT', 'No post matches this') : t('ly.rd.noPostsT', 'No posts yet')"
          cls="boxed"
          :icon="filtered ? 'search' : 'doc'"
        >
          <template #acts>
            <router-link v-if="filtered" :to="journalRoute()" class="btn">{{ t("ly.rd.allPosts", "All posts") }}</router-link>
            <router-link v-else :to="{ path: '/' }" class="btn">{{ t("ly.rd.backShop", "Back to the shop") }}</router-link>
          </template>
        </ly-empty>
        <div v-if="articles.length && articles.length < total" class="ly-or-more ly-bl-more">
          <button :aria-disabled="busy ? 'true' : undefined" class="btn quiet" type="button" @click="loadMore">{{ t("ly.rd.morePosts", "More posts") }}</button>
        </div>
        <nav v-if="ly.cats.length" :aria-label="t('wb.hdr.departments', 'Departments')" class="wb-blog-cats">
          <span class="wb-k">{{ t("wb.hdr.departments", "Departments") }}</span>
          <router-link v-for="c in ly.cats" :key="c.id" :to="catTo(c)" class="chip"><bdi>{{ catTitle(c) }}</bdi></router-link>
        </nav>
      </div>
    </section>
  </div>
</template>

<script lang="ts">
import LyIcon from "@app-storefront/components/ly/LyIcon.vue";
import LyArt from "@app-storefront/components/ly/LyArt.vue";
import LyPost from "@app-storefront/components/ly/read/LyPost.vue";
import LyPt from "@app-storefront/components/ly/ui/LyPt.vue";
import LyEmpty from "@app-storefront/components/ly/ui/LyEmpty.vue";
import WbNoteRows from "@app-storefront/components/ly/workbench/WbNoteRows.vue";
import { catTitle, catTo, fmtDate, loadDm, ly } from "@app-storefront/components/ly/ly";
import { dropSrcset, photoSrcset } from "@app-storefront/components/kalio/kalio-catalog";
import { journalExtra, journalPage, journalRoute, postRoute } from "@app-storefront/components/kalio/pages/kalio-journal";
import { t } from "@app-storefront/components/kalio/i18n/kalio-i18n";

/* Twelve rows a page. */
const FIRST = 12;

export default {
  name: "StorefrontPageBlogsList",
  components: { LyIcon, LyArt, LyPost, LyPt, LyEmpty, WbNoteRows },
  inject: ["$shop"],

  data: () => ({ articles: [] as any[], total: 0, busy: false, page: 1, categories: [] as any[], q: "", ly }),

  computed: {
    current_category() {
      return this.$route.query.category || null;
    },
    current_tag() {
      return this.$route.query.tags || null;
    },
    current_search() {
      return this.$route.query.search || "";
    },
    current_author() {
      return this.$route.params.author || null;
    },
    current_author_id() {
      return this.$route.params.author_id || null;
    },
    filtered() {
      return !!(this.current_category || this.current_tag || this.current_search || this.current_author_id);
    },
    category() {
      return this.categories.find((it: any) => String(it.id) === String(this.current_category)) || null;
    },
    shopName() {
      const n = String(this.$shop?.title || "");
      return n.charAt(0).toUpperCase() + n.slice(1);
    },
    heading() {
      if (!this.filtered) return t("ly.rd.jrTitle", "The {shop} journal", { shop: this.shopName });
      if (this.current_category) return this.category?.title || this.category?.name || t("ly.rd.topic", "Topic");
      if (this.current_author_id) return this.articles[0]?.user?.name || this.current_author || t("ly.rd.author", "Author");
      if (this.current_tag) return `#${this.current_tag}`;
      return t("ly.rd.searchFor", "“{q}”", { q: String(this.current_search) });
    },
    crumbs() {
      const j = { label: t("ly.rd.journal", "Journal") };
      return this.filtered ? [{ ...j, to: journalRoute() }, { label: this.heading }] : [j];
    },
    lede() {
      if (this.current_category) return this.category?.description || t("ly.rd.ledeTopic", "Every post on this topic, newest first.");
      if (this.filtered) return t("ly.rd.ledeMatch", "The posts that match, newest first.");
      return t("ly.rd.jrLede", "Guides to the collections, and plain answers about delivery, pickup and ordering for a group.");
    },
    feature() {
      return this.filtered ? null : this.articles[0] || null;
    },
    rest() {
      return this.feature ? this.articles.slice(1) : this.articles;
    },
  },

  watch: {
    "$route.fullPath"() {
      this.load();
    },
    current_search: {
      handler(v: any) {
        if (document.activeElement?.id !== "bl-q") this.q = String(v || "");
      },
      immediate: true,
    },
  },

  created() {
    loadDm();
    this.setPageTitle?.(t("bakini.n.rd.journal", "Journal"));
    this.load();
    journalExtra()
      .then(({ categories }: any) => (this.categories = categories || []))
      .catch(() => {});
  },

  beforeUnmount() {
    clearTimeout(this.timer);
  },

  methods: {
    t,
    fmtDate,
    catTitle,
    catTo,
    /* The search field writes Selldone's ?search= (a pause after typing). */
    searchSoon() {
      clearTimeout(this.timer);
      this.timer = setTimeout(this.search, 450);
    },
    search() {
      clearTimeout(this.timer);
      const v = this.q.trim();
      if (v === String(this.current_search || "")) return;
      this.$router.replace({ query: { ...this.$route.query, search: v || undefined } });
    },
    postRoute,
    journalRoute,
    dropSrcset,
    image(a: any) {
      return a?.image ? window.CDN.GET_SHOP_IMAGE_PATH(a.image, null) : null;
    },
    srcset(a: any) {
      return photoSrcset(this.image(a));
    },
    query(offsetPage: number, limit: number) {
      return {
        page: offsetPage,
        limit,
        category: this.current_category,
        author: this.current_author,
        author_id: this.current_author_id,
        tag: this.current_tag,
        search: this.current_search,
      };
    },
    load() {
      const asked = this.$route.fullPath;
      this.busy = true;
      this.page = 1;
      journalPage(this.query(1, FIRST))
        .then(({ articles, total }: any) => {
          if (asked !== this.$route.fullPath) return;
          this.articles = articles || [];
          this.total = total || this.articles.length;
        })
        .catch(() => {
          this.articles = [];
          this.total = 0;
        })
        .finally(() => (this.busy = false));
    },
    /* The next thirteen. */
    loadMore() {
      if (this.busy) return;
      this.busy = true;
      this.page = (this.page || 1) + 1;
      journalPage(this.query(this.page, FIRST))
        .then(({ articles }: any) => {
          const seen = new Set(this.articles.map((a: any) => a.id));
          const fresh = (articles || []).filter((a: any) => !seen.has(a.id));
          this.articles = this.articles.concat(fresh);
          if (!fresh.length) this.total = this.articles.length;
        })
        .catch(() => {})
        .finally(() => (this.busy = false));
    },
  },
};
</script>
