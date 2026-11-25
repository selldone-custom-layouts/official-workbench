<!-- Workbench: price drops as a bento: the biggest saving set large beside eight more spec cards; only with live offers. -->
<template>
  <section v-if="offers.length" :aria-label="t('wb.hdr.drops', 'Price drops')" class="wb-sec wb-band wb-drops">
    <div class="wrap">
      <wb-shead :more="t('wb.home.allDrops', 'All price drops')" :title="t('wb.hdr.drops', 'Price drops')" :to="dealsTo" />
      <div :class="['wb-bento', { solo: offers.length === 1 }]">
        <ly-card :product="offers[0]" variant="lead" />
        <div v-if="offers.length > 1" :class="['wb-bento-g', 'n' + rest.length]">
          <ly-card v-for="p in rest" :key="p.id" :product="p" />
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import WbShead from "./WbShead.vue";
import LyCard from "../../ui/LyCard.vue";
import wbHome from "./wb-home";

export default {
  name: "WbDrops",
  components: { WbShead, LyCard },
  mixins: [wbHome],
  computed: {
    /* eight beside the lead (four a row), never a row with one card: 1–3, 4, 6 or 8 */
    rest() {
      const r = this.offers.slice(1, 9);
      return r.length > 4 && r.length % 4 ? r.slice(0, r.length - (r.length % 4)) : r;
    },
  },
};
</script>
