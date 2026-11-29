<!--
  Workbench: two departments ranked by their key spec (a size, torque, capacity, range or voltage key of the
  department's own filters): six tools each, the value set large; the departments after the side-by-side one.
-->
<template>
  <div v-if="rowsOf.length" class="wb-srows">
    <section v-for="r in rowsOf" :key="r.c.id" :aria-label="catTitle(r.c)" class="wb-sec wb-srow">
      <div class="wrap">
        <wb-shead :more="t('wb.home.shopDept', 'Shop the department')" :to="catTo(r.c)"
          ><bdi>{{ catTitle(r.c) }}</bdi> <span class="wb-by">{{ t("wb.home.byK", "by {k}", { k: r.k }) }}</span></wb-shead
        >
        <div class="wb-hrow" data-shop-text>
          <router-link v-for="p in r.items" :key="p.id" :to="productTo(p)" class="wb-sv">
            <span class="wb-pic"><img :src="img(p)" :srcset="pset(p)" alt="" loading="lazy" sizes="160px" @error="dropSrcset" /></span>
            <span class="wb-sv-k"><bdi>{{ r.k }}</bdi></span>
            <b class="wb-sv-v"><bdi>{{ specVal(p, r.k) || "—" }}</bdi></b>
            <span class="wb-sv-t"><bdi>{{ p.title }}</bdi></span>
            <span class="money wb-sv-p">{{ money(pv(p).now) }}</span>
          </router-link>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
import WbShead from "./WbShead.vue";
import wbHome from "./wb-home";

const num = (v) => {
  const m = String(v || "").match(/-?\d+(?:[.,]\d+)?/);
  return m ? parseFloat(m[0].replace(",", ".")) : NaN;
};

export default {
  name: "WbSpecRows",
  components: { WbShead },
  mixins: [wbHome],
  computed: {
    rowsOf() {
      const side = this.richCat;
      const out = [];
      for (const c of this.bigCats) {
        if (out.length >= 2) break;
        if (side && c.id === side.id) continue;
        const k = this.rankKeyOf(c.id);
        if (!k) continue;
        const list = this.inCat(c.id).filter((p) => this.specVal(p, k));
        if (list.length < 3) continue;
        const numeric = list.every((p) => !isNaN(num(this.specVal(p, k))));
        const items = numeric ? [...list].sort((a, b) => num(this.specVal(b, k)) - num(this.specVal(a, k)) || (b.sells || 0) - (a.sells || 0)) : this.bySells(list);
        out.push({ c, k, items: items.slice(0, 6) });
      }
      return out;
    },
  },
};
</script>
