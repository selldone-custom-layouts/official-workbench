<!-- Workbench: the brands of the products as tiles (the name in the display face, how many departments it covers). -->
<template>
  <section v-if="brandNames.length" :aria-label="t('wb.hdr.brands', 'Brands')" class="wb-sec wb-brs">
    <div class="wrap">
      <wb-shead :more="t('wb.hdr.allBrands', 'All brands')" :title="t('wb.hdr.brands', 'Brands')" :to="{ name: 'WbBrands' }" />
      <div :class="['wb-brs-g', 'n' + Math.min(brandNames.length, 10)]">
        <router-link v-for="b in brandNames.slice(0, 10)" :key="b" :to="brandTo(b)">
          <b><bdi>{{ b }}</bdi></b>
          <span class="wb-mk">{{ t("wb.home.inDepts", { one: "In {n} department", other: "In {n} departments" }, { n: deptsOf(b) }) }}</span>
          <ly-icon name="arrow" />
        </router-link>
      </div>
    </div>
  </section>
</template>

<script>
import WbShead from "./WbShead.vue";
import LyIcon from "../../LyIcon.vue";
import wbHome from "./wb-home";

export default {
  name: "WbBrands",
  components: { WbShead, LyIcon },
  mixins: [wbHome],
  methods: {
    deptsOf(b) {
      return new Set(this.byBrand(b).map((p) => p.category_id)).size;
    },
  },
};
</script>
