<!--
  Workbench: the top of the product page (design workbench.js product(): the spec sheet leads):

  - the gallery on the start side, which stays in view: the photo on a white plate (never drawn wider than about 1.4
    times its own pixels: the shop's photos are small) with the saving in its corner, one row of thumbnails
    (Selldone's own photos of the product);
  - beside it: the brand (its tools) and the SKU in mono, the name in the display face, "Kit" / "Bare tool" (only from
    the product's own spec), "No reviews yet" (the count once there are some) and the stock;
  - the buy box: the price with the struck was-price and "Save $x (n%)", the deal's clock only with a real end date,
    how to get it (the shop's own delivery ways, pickup only with a point, cash on delivery), the options (only real
    variants), "Add to cart" (then − n + in place), Compare and Save, returns;
  - the kit note (battery and charger in the box, or a bare tool with the batteries that fit below);
  - the spec sheet: every spec group of the product in the shop's own order (the department's filter keys marked),
    the SKU, and Print.

  Once the buy box has scrolled away, a buy bar: at the top of a wide window, at the foot of a phone. Every behaviour
  is Selldone's SProductOverview (through Kalio's); a product that needs more than a count keeps Selldone's own buy
  section.
-->
<template>
  <section :aria-label="$product.title" class="pd wb-pd">
    <div class="wrap wb-pdp-g">
      <div class="wb-pdp-l">
        <div class="pd-gal wb-gal">
          <div class="pd-main">
            <span v-if="pv.off > 0" class="wb-drop" dir="ltr">−{{ pv.off }}%</span>
            <img
              v-if="photo"
              :key="photo.src"
              :alt="photo.alt"
              :src="photo.src"
              :style="natW ? { maxWidth: Math.round(natW * 1.4) + 'px', maxHeight: Math.round(natW * 1.4) + 'px' } : null"
              decoding="async"
              height="640"
              loading="eager"
              width="640"
              @load="natW = $event.target.naturalWidth"
            />
          </div>
          <ul v-if="photos.length > 1" :aria-label="t('ly.pd.photos', 'Photos')" class="pd-th">
            <li v-for="(ph, i) in photos" :key="ph.src">
              <button :aria-label="t('ly.pd.photoN', 'Photo {n} of {total}', { n: i + 1, total: photos.length })" :aria-pressed="i === at ? 'true' : 'false'" class="pd-t" type="button" @click="at = i">
                <img :src="ph.thumb" alt="" loading="lazy" />
              </button>
            </li>
          </ul>
        </div>
      </div>

      <div class="wb-pdp-r">
        <div class="wb-ph">
          <p class="wb-brand">
            <router-link v-if="brand" :to="brandTo"><bdi>{{ brand }}</bdi></router-link
            ><template v-if="sku"><template v-if="brand"> · </template>{{ t("wb.card.sku", "SKU") }} <span dir="ltr">{{ sku }}</span></template>
          </p>
          <h1 class="pd-h wb-pd-h"><bdi>{{ $product.title }}</bdi></h1>
          <div class="wb-ph-m">
            <span v-if="kit" :class="['wb-tag', kit.kind]">{{ kit.kind === "kit" ? t("wb.kit.kit", "Kit") : t("wb.kit.bare", "Bare tool") }}</span>
            <a class="pd-rv" href="#reviews" @click.prevent="goReviews"><ly-icon name="star" />{{ reviewsWord }}</a>
            <span :class="['wb-stock', stock <= 0 ? 'out' : stock <= 5 ? 'low' : 'in']"
              ><ly-icon v-if="stock > 0" name="check" /><template v-if="stock <= 0">{{ t("wb.stock.out", "Out of stock") }}</template
              ><template v-else-if="stock <= 5">{{ t("wb.stock.low", "Only {n} left", { n: stock }) }}</template><template v-else>{{ t("wb.stock.in", "In stock") }}</template></span
            >
          </div>
        </div>

        <div class="pd-buy wb-buy">
          <div class="wb-buy-p">
            <div v-if="isSubscription" class="opts ly-sd-sub">
              <s-subscription-price-select v-model="selected_subscription_price" :disabled="!$product.quantity" :subscription-prices="subscription_prices" return-object></s-subscription-price-select>
            </div>
            <template v-else>
              <div class="wb-price lg pd-price"><span class="now money">{{ money(pv.now) }}</span><s v-if="pv.was" class="was money">{{ money(pv.was) }}</s></div>
              <p v-if="pv.save > 0" class="wb-save">{{ t("wb.pd.save", "Save {amount} ({n}%)", { amount: money(pv.save), n: pv.off }) }}</p>
              <p v-if="dealEndsAt" class="pd-stock ly-pd-deal"><ly-icon name="clock" />{{ t("ly.pd.dealEnds", "Deal ends in") }}{{ " " }}<bakini-deal-clock :end="dealEndsAt" mode="bare" /></p>
            </template>
            <s-product-section-tax></s-product-section-tax>
            <p v-if="!has_original_warranty" class="pd-u">{{ $t("product_info.fake") }}</p>
          </div>

          <div v-if="wayLines.length || payLine" class="wb-buy-w">
            <h3 class="wb-buy-h">{{ t("wb.pd.getIt", "How to get it") }}</h3>
            <ul class="wb-ways">
              <li v-for="l in wayLines" :key="l.key"><ly-icon :name="l.icon" /><span><b><bdi>{{ l.title }}</bdi></b><small v-if="l.line"><bdi>{{ l.line }}</bdi></small></span></li>
              <li v-if="payLine"><ly-icon name="cash" /><span><b>{{ payLine.title }}</b><small v-if="payLine.line"><bdi>{{ payLine.line }}</bdi></small></span></li>
            </ul>
          </div>

          <div v-if="tiles.length" class="opts">
            <p class="opts-l">
              {{ dimWord }}<span v-if="currentLabel" class="opts-v">{{ currentLabel }}</span>
            </p>
            <div :aria-label="dimWord" class="opts-g" role="radiogroup">
              <button
                v-for="tl in tiles"
                :key="tl.v.id"
                :aria-checked="current_variant && current_variant.id === tl.v.id ? 'true' : 'false'"
                :class="['opt', { '-out': !(tl.v.quantity > 0) }]"
                role="radio"
                type="button"
                @click="current_variant = tl.v"
              >
                <span class="opt-ph"><img v-if="tl.img" :src="tl.img" alt="" loading="lazy" /><i v-else-if="tl.swatch" :style="{ background: tl.swatch }" aria-hidden="true" class="ly-opt-sw"></i></span>
                <span class="opt-n">{{ tl.label }}</span>
                <small v-if="tl.price !== null" class="opt-p money">{{ money(tl.price) }}</small>
              </button>
            </div>
          </div>
          <div v-else-if="product_variants.length" class="opts ly-sd-variants">
            <s-product-section-variants v-model:current-variant="current_variant" v-model:filter="filter" v-model:selection-values="selection_values"></s-product-section-variants>
          </div>

          <div class="ly-sd-more">
            <s-product-section-service v-model:preferences="preferences"></s-product-section-service>
            <s-product-section-valuation
              v-if="preferences && preferences.valuation"
              :correspondingBasketItem="corresponding_basket_item"
              :current-variant="current_variant"
              :preferences="preferences"
            ></s-product-section-valuation>
            <s-product-section-extra-pricings
              :current-variant="current_variant"
              :preferences="preferences"
              :quantity="corresponding_basket_item?.count"
              :selected-vendor-product="selected_vendor_product"
              @select="(val) => $refs.buy_section?.triggerBuyButton(val.min)"
            ></s-product-section-extra-pricings>
          </div>

          <div id="pd-acts" ref="add" class="pd-acts wb-buy-a">
            <div class="pd-add">
              <ly-pd-add v-if="simple" :needs-choice="needsChoice" :product="$product" :variant="current_variant" />
              <s-product-section-buy-button
                v-else
                ref="buy_section"
                :can-buy="canBuy"
                :current-variant="current_variant"
                :hss-sticky-but-button="hssStickyButButton"
                :preferences="preferences"
                :quick-buy-mode="quickBuyMode"
                :selected-subscription-price="selected_subscription_price"
                :selected-vendor-product="selected_vendor_product"
                class="ly-sd-buy"
              ></s-product-section-buy-button>
            </div>
            <button :aria-label="t('wb.card.compareOf', 'Compare {name}', { name: $product.title })" :class="['wb-cmpb', 'lg', { on: comparing }]" type="button" @click="compareNow"><ly-icon name="compare" /></button>
            <button
              :aria-label="isSaved ? t('wb.card.unsave', 'Remove {name} from saved', { name: $product.title }) : t('wb.card.save', 'Save {name}', { name: $product.title })"
              :aria-pressed="isSaved ? 'true' : 'false'"
              :class="['wb-cmpb', 'lg', { on: isSaved }]"
              type="button"
              @click="save"
            >
              <ly-icon name="heart" />
            </button>
          </div>
          <p class="wb-buy-n"><ly-icon name="returns" /><router-link :to="{ name: 'WbDelivery' }">{{ t("wb.pd.returnsSee", "See delivery and returns") }}</router-link></p>
        </div>

        <div v-if="kit" :class="['wb-kitnote', kit.kind]">
          <ly-icon :name="kit.kind === 'kit' ? 'box' : 'battery'" />
          <div>
            <b>{{ kit.kind === "kit" ? t("wb.kit.kit", "Kit") : t("wb.kit.bare", "Bare tool") }}</b>
            <span v-if="kit.kind === 'kit'">{{ t("wb.pd.kitP", "Battery and charger in the box:") }} <bdi>{{ kit.text }}</bdi></span>
            <span v-else>{{ t("wb.pd.bareP", "Battery and charger sold separately.") }}<template v-if="fits.length">{{ " " }}{{ t("wb.pd.fitsBelow", "Batteries that fit are below.") }}</template></span>
          </div>
        </div>

        <section id="specs" :aria-label="t('wb.pd.sheet', 'Spec sheet')" class="wb-sheet" data-shop-text>
          <div class="wb-sheet-h">
            <span class="wb-k">{{ t("wb.pd.sheet", "Spec sheet") }}</span>
            <button class="btn quiet sm" type="button" @click="print"><ly-icon name="print" />{{ t("wb.pd.print", "Print") }}</button>
          </div>
          <div v-for="g in groups" :key="g.group" class="wb-sg">
            <h3 v-if="g.group"><bdi>{{ g.group }}</bdi></h3>
            <dl>
              <div v-for="r in g.rows" :key="r[0]" :class="{ hot: hot.includes(r[0]) }">
                <dt><bdi>{{ r[0] }}</bdi></dt>
                <dd><bdi>{{ r[1] }}</bdi></dd>
              </div>
            </dl>
          </div>
          <div v-if="sku" class="wb-sg">
            <dl>
              <div>
                <dt>{{ t("ly.pd.sku", "SKU") }}</dt>
                <dd dir="ltr">{{ sku }}</dd>
              </div>
            </dl>
          </div>
          <p v-if="!groups.length" class="wb-ld">{{ t("wb.pd.noSpec", "The shop has not listed a specification for this tool yet.") }}</p>
        </section>
      </div>
    </div>

    <!-- The buy bar once the buy box has scrolled away: at the top of a wide window, at the foot of a phone. -->
    <teleport to="body">
      <div class="ly ly-layers">
        <div :aria-hidden="barOn ? undefined : 'true'" :class="['buybar', 'wb-mbar', { on: barOn }]">
          <div class="wrap bb-in">
            <span class="bb-pl"><img v-if="photos[0]" :src="photos[0].thumb" alt="" /></span>
            <span class="bb-tx"
              ><b><bdi>{{ $product.title }}</bdi></b><span class="wb-price"><span class="now money">{{ money(pv.now) }}</span><s v-if="pv.was" class="was money">{{ money(pv.was) }}</s></span></span
            >
            <div class="bb-a">
              <ly-pd-add v-if="simple" :needs-choice="needsChoice" :product="$product" :variant="current_variant" />
              <button v-else class="btn sm" type="button" @click="toAdd">{{ t("wb.card.addCart", "Add to cart") }}</button>
            </div>
          </div>
        </div>
      </div>
    </teleport>
  </section>
</template>

<script>
import KalioProductOverview from "../../kalio/product/KalioProductOverview.vue";
import BakiniDealClock from "../../bakini/BakiniDealClock.vue";
import LyIcon from "../LyIcon.vue";
import LyIcLine from "../ui/LyIcLine.vue";
import LyPdAdd from "./LyPdAdd.vue";
import { catalogueRoute } from "../../kalio/kalio-catalog";
import { saved, toggleSaved } from "../../bakini/bakini";
import { catFacets, fitsFor, inBoxOf, keySpecs, kitOf, skuOf } from "../workbench/wb";
import { catOf, catTitle, catTo, ly, money, priceView, specGroups, unitOf } from "../ly";
import { deliveryLines, galleryOf, isEnglish, plural } from "./pd";
import { colourName, dealEnd, moneyOf, swatchBg, variantDimension } from "../../bakini/bakini";
import { currentCurrency } from "../../region-switcher/region";
import { fitInCircle } from "../../bakini/fit-in-circle";
import { fitOnResize } from "../ly-fit";
import { t } from "../../kalio/i18n/kalio-i18n";

export default {
  name: "LyProductOverview",
  extends: KalioProductOverview,
  components: { BakiniDealClock, LyIcon, LyIcLine, LyPdAdd },
  emits: ["reviews"],

  data() {
    return { at: 0, barOn: false, natW: 0, ly };
  },

  computed: {
    currency() {
      return currentCurrency();
    },
    cat() {
      return this.$product?.category || catOf(this.$product?.category_id);
    },
    catName() {
      return catTitle(this.cat);
    },
    unit() {
      return unitOf(this.$product);
    },
    pv() {
      void this.currency;
      return priceView(this.shop || this.$shop, this.$product, this.current_variant);
    },
    dealEndsAt() {
      return dealEnd(this.$product, this.current_variant);
    },
    photos() {
      return galleryOf(this.$product, this.current_variant);
    },
    photo() {
      return this.photos[Math.min(this.at, this.photos.length - 1)] || null;
    },
    stock() {
      const n = this.current_variant ? this.current_variant.quantity : this.$product.quantity;
      return Number(n) || 0;
    },
    stockLine() {
      const n = this.stock;
      if (isEnglish()) return t("ly.pd.inStockUnits", "In stock · {n} {units} ready", { n, units: plural(this.unit, n) });
      return t("ly.pd.inStockN", "In stock · {n} ready", { n });
    },
    reviewsWord() {
      const n = Number(this.$product.rate_count) || 0;
      return n ? t("ly.pd.reviewsN", { one: "{n} review", other: "{n} reviews" }, { n }) : t("ly.pd.noReviews", "No reviews yet");
    },
    lines() {
      return deliveryLines(this.shop || this.$shop);
    },
    wayLines() {
      return this.lines.filter((l) => l.key !== "pay");
    },
    payLine() {
      return this.lines.find((l) => l.key === "pay") || null;
    },
    brand() {
      return String(this.$product?.brand || "").trim();
    },
    brandTo() {
      return catalogueRoute({ brand: this.brand });
    },
    sku() {
      return skuOf(this.$product);
    },
    keys() {
      void this.ly.products.length;
      return keySpecs(this.$product, 6);
    },
    kit() {
      return kitOf(this.$product);
    },
    fits() {
      void this.ly.products.length;
      return this.kit?.kind === "bare" ? fitsFor(this.$product) : [];
    },
    box() {
      return inBoxOf(this.$product);
    },
    groups() {
      return specGroups(this.$product);
    },
    /* the department's filter keys, marked in the sheet */
    hot() {
      void this.ly.products.length;
      return this.$product?.category_id ? catFacets(this.$product.category_id).map((x) => x.key) : [];
    },
    isSaved() {
      return saved[this.$product.id] ?? !!this.$product.wishlist;
    },
    enabledVariants() {
      return this.product_variants.filter((v) => v.enable !== false && v.enable !== 0);
    },
    dimension() {
      return variantDimension(this.enabledVariants);
    },
    dimWord() {
      const k = this.dimension?.key;
      if (k === "color") return t("ly.pd.colour", "Colour");
      const w = this.dimension?.word || t("ly.pd.option", "Option");
      return w.charAt(0).toUpperCase() + w.slice(1);
    },
    /* One dimension: a tile per variant with its own photo and price. */
    tiles() {
      const d = this.dimension;
      if (!d || d.key === "mixed") return [];
      return this.enabledVariants.map((v) => {
        const own = v.pricing && v.price != null;
        return {
          v,
          img: v.image ? window.CDN.GET_SHOP_IMAGE_PATH(v.image, 128) : d.key === "color" ? null : window.CDN.GET_SHOP_IMAGE_PATH(this.$product.icon, 128),
          swatch: d.key === "color" ? swatchBg(v.color) : null,
          label: d.key === "color" ? colourName(v.color) || t("ly.pd.colour", "Colour") : v[d.key],
          price: own ? moneyOf(this.shop, this.$product, v, this.currency).now : null,
        };
      });
    },
    currentLabel() {
      const x = this.tiles.find((y) => this.current_variant && y.v.id === this.current_variant.id);
      return x ? x.label : "";
    },
    needsChoice() {
      return this.product_variants.length > 0 && !this.current_variant;
    },
    /* A plain product: the add box; anything Selldone's own button knows
       more about keeps that button. */
    simple() {
      const p = this.$product;
      if (!p || this.isSubscription) return false;
      if ((p.type || "PHYSICAL") !== "PHYSICAL") return false;
      if (this.preferences && (this.preferences.valuation || this.preferences.service)) return false;
      if (p.valuation || (p.extra_pricings && p.extra_pricings.length)) return false;
      return true;
    },
    comparing() {
      return (this.$store.getters.getProductsComparison || []).some((p) => p.id === this.$product.id);
    },
  },

  watch: {
    "$product.id"() {
      this.at = 0;
      this.natW = 0;
    },
    at() {
      this.natW = 0;
    },
    "current_variant.id"() {
      this.at = 0;
    },
    "pv.off"() {
      this.$nextTick(() => fitInCircle(this.$refs.off));
    },
  },

  mounted() {
    this.unfit = fitOnResize(() => fitInCircle(this.$refs.off));
    document.documentElement.classList.add("ly-buybar");
    this.$nextTick(() => fitInCircle(this.$refs.off));
    document.fonts?.ready?.then(() => fitInCircle(this.$refs.off));
    if (typeof IntersectionObserver !== "undefined" && this.$refs.add) {
      this.io = new IntersectionObserver(
        (entries) => {
          const e = entries[entries.length - 1];
          this.barOn = !!e && !e.isIntersecting;
        },
        /* the box counts as "in view" while it is anywhere below the top of the window, so the bar
           shows only once it has scrolled away above, and hides again on the way back up */
        { threshold: 0, rootMargin: "0px 0px 100000px 0px" },
      );
      this.io.observe(this.$refs.add);
    }
  },

  beforeUnmount() {
    this.unfit?.();
    document.documentElement.classList.remove("ly-buybar");
    this.io?.disconnect();
  },

  methods: {
    t,
    money,
    catTo,
    goReviews() {
      this.$emit("reviews");
    },
    goSpecs() {
      document.getElementById("specs")?.scrollIntoView({ behavior: window.matchMedia?.("(prefers-reduced-motion: reduce)")?.matches ? "auto" : "smooth", block: "start" });
    },
    save() {
      toggleSaved(this, this.$product);
    },
    /* Add this pastry to Selldone's comparison and open the Layout's compare
       page: what the shopper already compares, else this with two of its own
       collection's best sellers. */
    compareNow() {
      if (!this.comparing) this.addToProductComparison(this.$product, this.current_variant, true);
      const stored = (this.$store.getters.getProductsComparison || []).map((p) => ({ p: p.id, v: p.variant?.id || null }));
      let refs = stored.filter((r) => r.p !== this.$product.id);
      refs.unshift({ p: this.$product.id, v: this.current_variant?.id || null });
      if (refs.length < 2) {
        const mates = this.ly.products
          .filter((p) => p.category_id === this.$product.category_id && p.id !== this.$product.id)
          .sort((a, b) => (b.sells || 0) - (a.sells || 0))
          .slice(0, 2);
        refs = refs.concat(mates.map((p) => ({ p: p.id, v: null })));
      }
      const list = refs
        .slice(0, 4)
        .map((r) => `p${r.p}${r.v ? `v${r.v}` : ""}`)
        .join("_");
      this.$router.push({ name: window.$storefront.routes.COMPARISON_PAGE, query: { list } });
    },
    print() {
      window.print();
    },
    toAdd() {
      this.$refs.add?.scrollIntoView({ behavior: "smooth", block: "center" });
    },
  },
};
</script>
