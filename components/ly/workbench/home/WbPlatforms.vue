<!--
  Workbench: shop by battery platform: every "Tool Platform" the products' own spec names (at most six, the fullest
  first): its brand and name, a battery beside two tools on it, "Batteries" (the brand's products on that platform)
  and "Tools on it" (the brand's tools of that voltage). Hidden when no product names a platform.
-->
<template>
  <section v-if="shown.length" :aria-label="t('wb.home.platforms', 'Shop by battery platform')" class="wb-sec wb-pf">
    <div class="wrap">
      <wb-shead :more="t('wb.home.allBatt', 'All batteries')" :title="t('wb.home.platforms', 'Shop by battery platform')" :to="battTo" />
      <div :class="['wb-pf-g', 'n' + shown.length]">
        <article v-for="x in shown" :key="x.name" class="wb-pf-c">
          <div class="wb-pf-h">
            <span class="wb-k"><bdi>{{ x.brand }}</bdi></span>
            <b><bdi>{{ x.name }}</bdi></b>
          </div>
          <div :class="['wb-pf-imgs', { solo: !x.tools.length }]">
            <router-link :to="productTo(x.items[0])" class="wb-pic"><img :src="img(x.items[0])" :srcset="pset(x.items[0])" alt="" loading="lazy" sizes="96px" @error="dropSrcset" /></router-link>
            <router-link v-for="q in x.tools.slice(0, 2)" :key="q.id" :to="productTo(q)" class="wb-pic"><img :src="img(q)" :srcset="pset(q)" alt="" loading="lazy" sizes="64px" @error="dropSrcset" /></router-link>
          </div>
          <div class="wb-pf-a">
            <router-link :to="platTo(x)" class="btn sm wb-g">{{ t("wb.home.batteries", "Batteries") }}</router-link>
            <router-link v-if="x.tools.length" :to="toolsTo(x)" class="btn sm wb-o">{{ t("wb.home.toolsOn", "Tools on it") }}</router-link>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<script>
import WbShead from "./WbShead.vue";
import wbHome from "./wb-home";
import { catOf } from "../../ly";
import { catalogueRoute } from "../../../kalio/kalio-catalog";
import { specOf } from "../wb";

export default {
  name: "WbPlatforms",
  components: { WbShead },
  mixins: [wbHome],
  computed: {
    shown() {
      return this.platforms.slice(0, 6);
    },
    battTo() {
      const c = this.shown[0] && catOf(this.shown[0].items[0].category_id);
      return c ? this.catTo(c) : null;
    },
  },
  methods: {
    platTo(x) {
      const key = specOf(x.items[0], /^tool platform$/i)?.key || "Tool Platform";
      return catalogueRoute({ brand: x.brand, f: key + ":" + x.name });
    },
    toolsTo(x) {
      const v = specOf(x.tools[0], /^voltage$/i);
      return v ? catalogueRoute({ brand: x.brand, f: v.key + ":" + v.value }) : this.brandTo(x.brand);
    },
  },
};
</script>
