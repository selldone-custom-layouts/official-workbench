<!--
  Workbench: the spec card of a pro tool counter (design workbench.js card()). Three shapes, one look:

  - grid (default): the brand in mono capitals, "Kit" / "Bare tool" (only from the product's own spec) and a compare
    button on top; the tool on a white plate with the saving ("−20%") in its corner; the name (two lines); three key
    specs from the department's own filter keys (a dashed rule between them); the price with the struck was-price and
    "Add" (− n + in place) at the foot;
  - lead: the same card set large (the price-drop bento's first card): the name in the display face, the specs bigger;
  - mini: a line for the kit / bare tool panels (photo, name, price, Add).

  Nothing names a product, brand or price: all from the live record.
-->
<template>
  <article v-if="variant === 'mini'" :class="['wb-mini', cls]">
    <router-link :to="to" aria-hidden="true" class="wb-pic" tabindex="-1"><img :src="img" :srcset="srcset" alt="" decoding="async" loading="lazy" sizes="72px" @error="dropSrcset" /></router-link>
    <div class="wb-mini-b">
      <router-link :to="to" class="wb-c-t"><bdi>{{ product.title }}</bdi></router-link>
      <div class="wb-price">
        <span class="now money">{{ money(pv.now) }}</span><s v-if="pv.was" class="was money">{{ money(pv.was) }}</s>
      </div>
    </div>
    <div class="wb-mini-a"><ly-add :label="t('wb.card.add', 'Add')" :product="product" /></div>
  </article>

  <article v-else :class="['pc', 'wb-card', { 'wb-lead': variant === 'lead' }, cls]" :style="delay != null ? { '--d': delay + 'ms' } : null">
    <div class="wb-c-top">
      <router-link v-if="brand" :to="brandTo" class="wb-brand"><bdi>{{ brand }}</bdi></router-link>
      <span v-if="kit" :class="['wb-tag', kit.kind]">{{ kitWord }}</span>
      <button
        :aria-label="comparing ? t('wb.card.uncompare', 'Remove {name} from the comparison', { name: product.title }) : t('wb.card.compareOf', 'Compare {name}', { name: product.title })"
        :aria-pressed="comparing ? 'true' : 'false'"
        :class="['wb-cmpb', { on: comparing }]"
        type="button"
        @click="toggleCompare"
      >
        <ly-icon name="compare" />
      </button>
    </div>
    <router-link :to="to" aria-hidden="true" class="wb-pic" tabindex="-1">
      <img
        :loading="eager ? 'eager' : 'lazy'"
        :src="img"
        :srcset="srcset"
        :sizes="variant === 'lead' ? '(max-width: 760px) 90vw, 420px' : '(max-width: 760px) 44vw, 240px'"
        alt=""
        decoding="async"
        draggable="false"
        height="640"
        width="640"
        @error="dropSrcset"
      />
      <span v-if="pv.off > 0" class="wb-drop" dir="ltr">−{{ pv.off }}%</span>
    </router-link>
    <h3 class="pc-t wb-c-t">
      <router-link :to="to"><bdi>{{ product.title }}</bdi></router-link>
    </h3>
    <dl v-if="specs.length" class="wb-ks" data-shop-text>
      <div v-for="[k, v] in specs" :key="k">
        <dt>{{ k }}</dt>
        <dd><bdi>{{ v }}</bdi></dd>
      </div>
    </dl>
    <div class="wb-c-b">
      <div class="wb-price">
        <span class="now money">{{ money(pv.now) }}</span><s v-if="pv.was" class="was money">{{ money(pv.was) }}</s>
      </div>
      <div class="pc-add"><ly-add :label="t('wb.card.add', 'Add')" :product="product" /></div>
    </div>
  </article>
</template>

<script>
import LyIcon from "../LyIcon.vue";
import LyAdd from "../LyAdd.vue";
import { money, priceView, productImage, productTo } from "../ly";
import { catalogueRoute, dropSrcset, productSrcset } from "../../kalio/kalio-catalog";
import { currentCurrency } from "../../region-switcher/region";
import { keySpecs, kitOf } from "../workbench/wb";
import { t } from "../../kalio/i18n/kalio-i18n";

export default {
  name: "LyCard",
  components: { LyIcon, LyAdd },
  props: {
    product: { type: Object, required: true },
    variant: { type: String, default: "grid" },
    noCat: Boolean,
    eager: Boolean,
    cls: { type: [String, Array, Object], default: "" },
    delay: { type: Number, default: null },
  },
  computed: {
    shop() {
      return this.$store.getters.getShop;
    },
    pv() {
      void currentCurrency();
      return priceView(this.shop, this.product);
    },
    to() {
      return productTo(this.product);
    },
    img() {
      return productImage(this.product);
    },
    srcset() {
      return productSrcset(this.product);
    },
    brand() {
      return String(this.product.brand || "").trim();
    },
    brandTo() {
      return catalogueRoute({ brand: this.brand });
    },
    kit() {
      return kitOf(this.product);
    },
    kitWord() {
      return this.kit?.kind === "kit" ? t("wb.kit.kit", "Kit") : t("wb.kit.bare", "Bare tool");
    },
    specs() {
      return keySpecs(this.product, 3);
    },
    comparing() {
      return (this.$store.getters.getProductsComparison || []).some((p) => p.id === this.product.id);
    },
  },
  methods: {
    t,
    money,
    dropSrcset,
    toggleCompare() {
      if (this.comparing) this.removeFromProductComparison(this.product, null);
      else this.addToProductComparison(this.product, null, true);
    },
  },
};
</script>
