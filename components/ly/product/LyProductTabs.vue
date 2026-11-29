<!--
  Workbench: the product's sections under the spec sheet (design workbench.js product()), lettered A, B, C… (a CSS
  counter, so a section that has nothing to show leaves no gap):

  - Against similar tools: this tool beside two of its department (the same kit or bare kind first, then best sellers),
    one row per filter key of the department from each product's own spec; rows where all agree are muted; "Open the
    full comparison" opens Selldone's comparison with the three;
  - Batteries that fit: for a bare tool, the products whose own "Tool Platform" names its brand and voltage;
  - Overview: the product's own article (Selldone's), else its highlights (pros), beside what is in the box (its own
    "Included Items");
  - Reviews: with none yet, an honest card and the shop's rating criteria, each "No score yet" (never stars or
    numbers); "Write the first review" asks a guest to sign in and opens Selldone's own review box for a signed-in
    shopper. With reviews: Selldone's.
-->
<template>
  <div class="wrap wb-pd-s">
    <section v-if="trio.length > 1" id="similar" aria-labelledby="h-similar" class="wb-psec">
      <div class="wb-shead">
        <span aria-hidden="true" class="wb-k wb-num"></span>
        <h2 id="h-similar">{{ t("wb.pd.vsSimilar", "Against similar tools") }}</h2>
        <router-link :to="cmpTo" class="btn wb-o sm wb-more">{{ t("wb.home.openCmp", "Open the full comparison") }}<ly-icon name="arrow" /></router-link>
      </div>
      <div class="wb-mcmp" data-shop-text>
        <div :style="{ '--n': trio.length }" class="wb-mcmp-h" role="row">
          <span></span>
          <router-link v-for="(x, i) in trio" :key="x.id" :class="{ me: !i }" :to="productTo(x)"
            ><span class="wb-pic"><img :src="img(x)" :srcset="pset(x)" alt="" loading="lazy" sizes="56px" @error="dropSrcset" /></span><b><bdi>{{ shortTitle(x) }}</bdi></b><span class="money">{{ money(pv(x).now) }}</span></router-link
          >
        </div>
        <div v-for="r in rows" :key="r.key" :class="['wb-mcmp-r', { same: r.same }]" :style="{ '--n': trio.length }" role="row">
          <span class="wb-mk"><bdi>{{ r.key }}</bdi></span>
          <span v-for="(v, i) in r.vals" :key="i"><bdi>{{ v }}</bdi></span>
        </div>
      </div>
    </section>

    <section v-if="fits.length" id="fits" aria-labelledby="h-fits" class="wb-psec">
      <div class="wb-shead">
        <span aria-hidden="true" class="wb-k wb-num"></span>
        <h2 id="h-fits">{{ t("wb.pd.fits", "Batteries that fit") }}</h2>
      </div>
      <p class="wb-ld">{{ t("wb.pd.fitsP", "Matched by platform and voltage from each battery's own specification.") }}</p>
      <div :class="['grid', 'wb-grid', 'g4', 'n' + Math.min(fits.length, 4)]">
        <ly-card v-for="q in fits.slice(0, 8)" :key="q.id" :product="q" />
      </div>
    </section>

    <section id="overview" aria-labelledby="h-overview" :class="['wb-psec', 'wb-two', { solo: !box.length }]">
      <div>
        <div class="wb-shead">
          <span aria-hidden="true" class="wb-k wb-num"></span>
          <h2 id="h-overview">{{ t("wb.pd.overview", "Overview") }}</h2>
        </div>
        <div v-if="articleBody" class="ly-pd-article wb-prose" data-shop-text v-html="articleBody"></div>
        <ul v-else-if="pros.length" class="wb-pros" data-shop-text>
          <li v-for="(x, i) in pros" :key="i"><ly-icon name="check" /><span><b><bdi>{{ x[0] }}</bdi></b><template v-if="x[1]"> <bdi>{{ x[1] }}</bdi></template></span></li>
        </ul>
        <p v-else class="wb-ld">{{ t("wb.pd.noOverview", "The full specification is above.") }}</p>
      </div>
      <aside v-if="box.length" class="wb-boxl" data-shop-text>
        <h3>{{ t("wb.pd.inBox", "In the box") }}</h3>
        <ul>
          <li v-for="x in box" :key="x"><ly-icon name="check" /><span><bdi>{{ x }}</bdi></span></li>
        </ul>
      </aside>
    </section>

    <section id="reviews" aria-labelledby="h-reviews" class="wb-psec">
      <div class="wb-shead">
        <span aria-hidden="true" class="wb-k wb-num"></span>
        <h2 id="h-reviews">{{ t("wb.pd.reviews", "Reviews") }}<template v-if="rated"> ({{ product.rate_count }})</template></h2>
      </div>
      <div v-if="!rated" :class="['revs', { 'ly-solo': !criteria.length }]">
        <ly-empty :text="noReviewsText" :title="t('ly.pd.noReviewsT', 'No reviews yet')" icon="star">
          <template v-if="!writing" #acts>
            <button class="btn sm" type="button" @click="write">{{ user ? t("ly.pd.writeFirst", "Write the first review") : t("ly.pd.signInReview", "Sign in to write a review") }}</button>
          </template>
        </ly-empty>
        <div v-if="criteria.length" class="crit">
          <h3 class="pd-sub">{{ t("ly.pd.willScore", "What reviews will score") }}</h3>
          <ul>
            <li v-for="c in criteria" :key="c">
              <span><bdi>{{ c }}</bdi></span><span aria-hidden="true" class="crit-bar"></span><span class="crit-v">{{ t("ly.pd.noScore", "No score yet") }}</span>
            </li>
          </ul>
        </div>
      </div>
      <div v-if="rated || writing" class="ly-rv-sd"><kalio-reviews /></div>
    </section>
  </div>
</template>

<script>
import LyIcon from "../LyIcon.vue";
import LyEmpty from "../ui/LyEmpty.vue";
import LyCard from "../ui/LyCard.vue";
import { catFacets, fitsFor, inBoxOf, kitOf, shortTitle, specMap } from "../workbench/wb";
import { bySells, ly, money, priceView, productImage, productTo } from "../ly";
import { currentCurrency } from "../../region-switcher/region";
import KalioReviews from "../../kalio/product/KalioReviews.vue";
import { dropSrcset, percentOff, productSrcset } from "../../kalio/kalio-catalog";
import { prosOf, ratingNames, specGroups, specValue, unitOf } from "../ly";
import { numberWord } from "./pd";
import { EventBus } from "@selldone/components-vue/utils/events/EventBus.ts";
import { t } from "../../kalio/i18n/kalio-i18n";

export default {
  name: "LyProductTabs",
  components: { LyIcon, LyEmpty, LyCard, KalioReviews },
  props: { product: { type: Object, required: true } },
  data: () => ({ cur: "desc", writing: false, ly }),
  computed: {
    user() {
      return this.$store.getters.getUser;
    },
    rated() {
      return Number(this.product.rate_count) > 0;
    },
    criteria() {
      return ratingNames(this.product);
    },
    pros() {
      return prosOf(this.product).filter((x) => x[0] || x[1]);
    },
    groups() {
      return specGroups(this.product);
    },
    fits() {
      void this.ly.products.length;
      return kitOf(this.product)?.kind === "bare" ? fitsFor(this.product) : [];
    },
    box() {
      return inBoxOf(this.product);
    },
    /* this tool and two of its department: the same kit or bare kind first, then best sellers */
    trio() {
      void this.ly.products.length;
      const p = this.product;
      const kind = kitOf(p)?.kind || null;
      const mates = bySells(this.ly.products.filter((q) => q.category_id === p.category_id && q.id !== p.id));
      mates.sort((a, b) => ((kitOf(b)?.kind || null) === kind ? 1 : 0) - ((kitOf(a)?.kind || null) === kind ? 1 : 0));
      return [p, ...mates.slice(0, 2)];
    },
    rows() {
      const keys = catFacets(this.product.category_id).map((x) => x.key);
      return keys.slice(0, 10).map((key) => {
        const vals = this.trio.map((x) => specMap(x)[key] || "—");
        return { key, vals, same: vals.every((v) => v === vals[0]) };
      });
    },
    cmpTo() {
      return { name: window.$storefront.routes.COMPARISON_PAGE, query: { list: this.trio.map((x) => "p" + x.id).join("_") } };
    },
    /* The lead: the finish, "Sold as one <unit>, and good with <pairing>",
       the saving. Words the product's own spec gives; nothing invented. */
    lead() {
      const p = this.product;
      const out = [];
      const finish = specValue(p, "Visual Finish") || specValue(p, "Surface");
      if (finish) out.push(finish.charAt(0).toUpperCase() + finish.slice(1).replace(/\.?$/, "."));
      const pairing = specValue(p, "Suggested Pairing");
      const unit = unitOf(p).toLowerCase();
      const off = percentOff(this.$store.getters.getShop, p);
      const sold = pairing ? t("ly.pd.soldPair", "Sold as one {unit}, and good with {pairing}.", { unit, pairing: pairing.toLowerCase() }) : t("ly.pd.sold", "Sold as one {unit}.", { unit });
      out.push(off > 0 ? `${sold} ${t("ly.pd.offIn", "{off}% off, already in the price.", { off })}` : sold);
      return out;
    },
    articleBody() {
      const body = this.product?.article_pack?.article?.body;
      return body && String(body).replace(/<[^>]*>/g, "").trim() ? body : null;
    },
    noReviewsText() {
      const n = this.criteria.length;
      if (!n) return t("ly.pd.noReviewsP0", "Be the first to review the {name}.", { name: this.product.title });
      return t("ly.pd.noReviewsP", "Be the first to review the {name}. Reviews are scored on the {n} points beside this note.", { name: this.product.title, n: numberWord(n).toLowerCase() });
    },
  },
  watch: {
    "product.id"() {
      this.cur = "desc";
      this.writing = false;
    },
  },
  methods: {
    t,
    money,
    productTo,
    shortTitle,
    pv(x) {
      void currentCurrency();
      return priceView(this.$store.getters.getShop, x);
    },
    img(x) {
      return productImage(x);
    },
    /* the 128px copy or a resized one at the size it is shown, the full photo as the src */
    pset(p) {
      return productSrcset(p);
    },
    dropSrcset,
    /* "No reviews yet" in the buy box and the section bar scroll to their section. */
    open() {
      this.go("reviews");
    },
    go(k) {
      document.getElementById(k)?.scrollIntoView({ behavior: window.matchMedia?.("(prefers-reduced-motion: reduce)")?.matches ? "auto" : "smooth", block: "start" });
    },
    write() {
      if (!this.user) {
        EventBus.$emit("need-login", true);
        return;
      }
      this.writing = true;
    },
  },
};
</script>
