<!--
  Workbench: the hero (design workbench.js home()): the full photo with the words on its dark side: the eyebrow, the
  line, "Shop all tools" and "Compare". No finder on the photo: the header's search and the department filters do
  the finding (the owner, 25 Nov 2026). On a phone the square photo sits above the words.
-->
<template>
  <section :aria-label="t('wb.home.heroAria', 'Featured')" :class="['wb-hero', { nophoto: !photo }]">
    <picture v-if="photo">
      <source v-if="photoSq" :srcset="photoSq" media="(max-width: 560px)" />
      <img :src="photo" alt="" class="wb-hero-img" decoding="async" fetchpriority="high" />
    </picture>
    <div class="wrap wb-hero-in">
      <div class="wb-hero-t">
        <span class="wb-k">{{ t("wb.home.heroK", "Spec sheet first") }}</span>
        <h1>{{ t("wb.home.heroH", "Find the tool by the numbers") }}</h1>
        <p>{{ t("wb.home.heroP", "Every tool lists its full specification, so you compare like with like.") }}</p>
        <div class="wb-hero-b">
          <router-link :to="shopTo" class="btn">{{ t("wb.ftr.allTools", "Shop all tools") }}</router-link>
          <router-link :to="compareTo" class="btn wb-o wb-light"><ly-icon name="compare" />{{ t("wb.ftr.compare", "Compare") }}</router-link>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import LyIcon from "../../LyIcon.vue";
import wbHome from "./wb-home";

export default {
  name: "WbHero",
  components: { LyIcon },
  mixins: [wbHome],
  computed: {
    photo() {
      return this.slot("hero");
    },
    photoSq() {
      return this.slot("hero-sq");
    },
    compareTo() {
      return { name: window.$storefront.routes.COMPARISON_PAGE };
    },
  },
};
</script>
