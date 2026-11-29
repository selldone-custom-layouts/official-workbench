<!--
  Workbench: every brand of the shop's products (the products' own brand field), each as a tile with its name, the
  departments it covers and four of its tools; "Shop <brand>" opens its listing. A shop whose products have no brand
  gets an honest empty state.
-->
<template>
  <div class="ly wb-page wb-brands-p">
    <div class="wrap wb-lwrap">
      <nav :aria-label="t('wb.ls.crumbs', 'Breadcrumb')" class="wb-crumbs">
        <router-link :to="{ path: '/' }">{{ t("wb.ls.home", "Home") }}</router-link><ly-icon cls="sep" name="right" /><span aria-current="page">{{ t("wb.hdr.brands", "Brands") }}</span>
      </nav>
      <div class="wb-lhead plain">
        <span class="wb-k">{{ t("wb.hdr.brands", "Brands") }}</span>
        <h1 class="wb-lh1">{{ t("wb.br.h", "Shop by brand") }}</h1>
        <p class="wb-ld">{{ t("wb.br.p", "Every brand in the shop, with the departments it covers.") }}</p>
      </div>
      <div v-if="!ly.ready" aria-hidden="true" class="wb-br-g"><div v-for="i in 4" :key="i" class="wb-br ly-skel"></div></div>
      <div v-else-if="list.length" class="wb-br-g">
        <section v-for="(b, i) in list" :key="b.name" :aria-label="b.name" class="wb-br">
          <router-link :class="['wb-bw-t', 's' + (i % 3)]" :to="brandTo(b.name)"><span class="brand-word"><bdi>{{ b.name }}</bdi></span></router-link>
          <div class="wb-br-c">
            <router-link v-for="c in b.cats" :key="c.id" :to="catTo(c, b.name)" class="chip"><bdi>{{ catTitle(c) }}</bdi></router-link>
          </div>
          <div class="wb-br-p">
            <router-link v-for="p in b.top" :key="p.id" :aria-label="p.title" :to="productTo(p)" class="wb-pic"><img :src="img(p)" :srcset="pset(p)" alt="" loading="lazy" sizes="120px" @error="dropSrcset" /></router-link>
          </div>
          <router-link :to="brandTo(b.name)" class="btn sm">{{ t("wb.br.shop", "Shop {brand}", { brand: b.name }) }}<ly-icon name="arrow" /></router-link>
        </section>
      </div>
      <ly-empty v-else :text="t('wb.br.noneP', 'The shop’s products do not name a brand yet.')" :title="t('wb.br.noneT', 'No brands yet')" cls="boxed" icon="tag">
        <template #acts><router-link :to="allTo" class="btn">{{ t("wb.ftr.allTools", "Shop all tools") }}</router-link></template>
      </ly-empty>
    </div>
  </div>
</template>

<script>
import LyIcon from "../../LyIcon.vue";
import LyEmpty from "../../ui/LyEmpty.vue";
import { bySells, catTitle, catTo as catRoute, loadDm, ly, productImage, productTo } from "../../ly";
import { catalogueRoute, dropSrcset, productSrcset } from "../../../kalio/kalio-catalog";
import { brands, byBrand } from "../wb";
import { t } from "../../../kalio/i18n/kalio-i18n";

export default {
  name: "WbBrandsPage",
  components: { LyIcon, LyEmpty },
  data: () => ({ ly }),
  computed: {
    list() {
      return brands().map((name) => {
        const ps = byBrand(name);
        const ids = new Set(ps.map((p) => p.category_id));
        return { name, cats: this.ly.cats.filter((c) => ids.has(c.id)), top: bySells(ps).slice(0, 4) };
      });
    },
    allTo() {
      return catalogueRoute({ sort: "featured" });
    },
  },
  created() {
    loadDm();
    this.setPageTitle?.(t("wb.hdr.brands", "Brands"));
  },
  methods: {
    t,
    catTitle,
    productTo,
    img(p) {
      return productImage(p);
    },
    /* the 128px copy or a resized one at the size it is shown, the full photo as the src */
    pset(p) {
      return productSrcset(p);
    },
    dropSrcset,
    brandTo(b) {
      return catalogueRoute({ brand: b });
    },
    catTo(c, b) {
      return { ...catRoute(c), query: { brand: b } };
    },
  },
};
</script>
