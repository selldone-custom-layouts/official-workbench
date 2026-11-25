<!-- Workbench: two photo promos: batteries matched to the platform (the department of the platforms' batteries, only with
     a platform) and how delivery works (the shop's own door way, else its first way). Each needs its photo. -->
<template>
  <section v-if="cards.length" :aria-label="t('wb.home.duo', 'Batteries and delivery')" :class="['wrap', 'wb-sec', 'wb-duo', 'n' + cards.length]">
    <router-link v-for="c in cards" :key="c.k" :to="c.to" class="wb-duo-c">
      <img :src="c.photo" alt="" loading="lazy" />
      <span>
        <span class="wb-k">{{ c.kick }}</span>
        <b>{{ c.title }}</b>
        <span class="btn sm">{{ c.btn }}</span>
      </span>
    </router-link>
  </section>
</template>

<script>
import wbHome from "./wb-home";
import { catOf } from "../../ly";

export default {
  name: "WbDuo",
  mixins: [wbHome],
  computed: {
    cards() {
      void this.region.language;
      const out = [];
      const batt = this.slot("promo-battery");
      const pf = this.platforms[0];
      const bc = pf && catOf(pf.items[0].category_id);
      if (batt && bc) out.push({ k: "batt", photo: batt, to: this.catTo(bc), kick: this.t("wb.home.power", "Power"), title: this.t("wb.home.duo1", "Batteries matched to your platform"), btn: this.t("wb.home.findFit", "Find what fits") });
      const del = this.slot("promo-delivery");
      const w = this.doorWays[0] || this.ways[0];
      if (del && w) out.push({ k: "del", photo: del, to: { name: "WbDelivery" }, kick: this.t("wb.home.delivery", "Delivery"), title: this.note(w), btn: this.t("wb.home.howWorks", "How delivery works") });
      return out;
    },
  },
};
</script>
