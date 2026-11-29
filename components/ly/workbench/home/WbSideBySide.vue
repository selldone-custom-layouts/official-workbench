<!--
  Workbench: side by side: the three best sellers of the department with the richest spec (most filter keys, at least three tools),
  one row per filter key of that department (from the products' own spec); rows where all three agree are muted.
  "Open the full comparison" opens Selldone's comparison with those three.
-->
<template>
  <section v-if="dept" :aria-label="t('wb.home.sideBy', 'Side by side: {c}', { c: catTitle(dept) })" class="wb-sec wb-band wb-sbs">
    <div class="wrap">
      <wb-shead
        ><span>{{ t("wb.home.sideByK", "Side by side:") }}</span> <bdi>{{ catTitle(dept) }}</bdi></wb-shead
      >
      <div class="wb-mcmp" data-shop-text>
        <div class="wb-mcmp-h" role="row">
          <span></span>
          <router-link v-for="p in trio" :key="p.id" :to="productTo(p)"
            ><span class="wb-pic"><img :src="img(p)" :srcset="pset(p)" alt="" loading="lazy" sizes="56px" @error="dropSrcset" /></span><b><bdi>{{ shortTitle(p) }}</bdi></b><span class="money">{{ money(pv(p).now) }}</span></router-link
          >
        </div>
        <div v-for="r in rows" :key="r.key" :class="['wb-mcmp-r', { same: r.same }]" role="row">
          <span class="wb-mk"><bdi>{{ r.key }}</bdi></span>
          <span v-for="(v, i) in r.vals" :key="i"><bdi>{{ v }}</bdi></span>
        </div>
        <div class="wb-mcmp-f">
          <router-link :to="cmpTo" class="btn">{{ t("wb.home.openCmp", "Open the full comparison") }}<ly-icon name="arrow" /></router-link>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import WbShead from "./WbShead.vue";
import LyIcon from "../../LyIcon.vue";
import wbHome from "./wb-home";

export default {
  name: "WbSideBySide",
  components: { WbShead, LyIcon },
  mixins: [wbHome],
  computed: {
    dept() {
      return this.richCat || null;
    },
    trio() {
      return this.dept ? this.bySells(this.inCat(this.dept.id)).slice(0, 3) : [];
    },
    rows() {
      if (!this.dept) return [];
      return this.catFacets(this.dept.id)
        .slice(0, 8)
        .map((f) => {
          const vals = this.trio.map((p) => this.specVal(p, f.key) || "—");
          return { key: f.key, vals, same: vals.every((v) => v === vals[0]) };
        });
    },
    cmpTo() {
      return { name: window.$storefront.routes.COMPARISON_PAGE, query: { list: this.trio.map((p) => "p" + p.id).join("_") } };
    },
  },
};
</script>
