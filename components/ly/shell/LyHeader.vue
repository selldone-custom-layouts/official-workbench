<!--
  Workbench: the pro counter's header (design workbench.js header()):

  - the dark service strip, in mono: door delivery (the truck way, in the shop's own words), pickup (only when the
    shop has a pickup point, with its city) and pay on delivery (only with a cash-on-delivery gateway or way); on the
    end side Track order, Delivery and returns and the language & currency pill;
  - the header: the bolt glyph and the wordmark with its sub-line, the Departments button (a mega menu: every
    department with its own image and quick links from two of its own spec keys), the search with a department
    scope (suggestions from the live catalogue while typing: name, SKU, brand and spec; Enter opens every result,
    inside the chosen department when one is picked), compare (with the number of tools picked), saved tools, the
    account and the cart with its count and total;
  - the spec strip: Price drops (only with live offers), the catalogue's own power sources and voltages, Tool kits and
    Bare tools (only when the products' own spec has them), Brands and Field notes;
  - phone (≤ 979 px): the menu button, the wordmark, the account and the cart; the search under them; the strip
    scrolls sideways; the menu is a panel from the start side.

  Every layer opens on a click and closes on a second click, Esc, a click outside or a page change (ly.ts layers).
-->
<template>
  <div v-if="!$store.getters.getIsNative" class="ly ly-hdrwrap wb-hdrwrap">
    <a class="skip" href="#main" @click.prevent="skip">{{ t("ly.hdr.skip", "Skip to content") }}</a>

    <div class="wb-top">
      <div class="wrap wb-top-in">
        <ul class="wb-perks">
          <li v-if="doorWay"><ly-icon :name="wayIcon(doorWay.type)" /><span>{{ doorLine }}</span></li>
          <li v-if="point" class="wb-hide-sm"><ly-icon name="store" /><span>{{ pickupLine }}</span></li>
          <li v-if="cod" class="wb-hide-sm"><ly-icon name="cash" /><span>{{ t("wb.hdr.payOnDelivery", "Pay on delivery") }}</span></li>
        </ul>
        <nav :aria-label="t('wb.hdr.serviceNav', 'Shop services')" class="wb-top-r">
          <router-link :to="ordersTo" class="wb-hide-sm">{{ t("wb.hdr.track", "Track order") }}</router-link>
          <router-link :to="{ name: 'WbDelivery' }" class="wb-hide-sm">{{ t("wb.hdr.delivery", "Delivery and returns") }}</router-link>
          <button
            v-if="regionOn"
            :key="regionKey"
            :aria-expanded="is('rgp') ? 'true' : 'false'"
            :aria-label="t('ly.hdr.regionAria', 'Language and currency: {value}', { value: regionShort })"
            aria-controls="rgp"
            class="wb-region rs-pick__btn"
            type="button"
            @click="toggle('rgp', $event)"
          >
            <ly-icon name="globe" /><span dir="ltr">{{ regionShort }}</span><ly-icon cls="chev" name="down" />
          </button>
        </nav>
      </div>
    </div>

    <header id="hdr" class="hdr wb-head">
      <div class="wrap wb-head-in">
        <button
          :aria-expanded="is('menu') ? 'true' : 'false'"
          :aria-label="t('ly.hdr.menu', 'Menu')"
          aria-controls="menu"
          class="wb-ib menu-btn"
          type="button"
          @click="toggle('menu', $event)"
        >
          <ly-icon name="menu" />
        </button>
        <router-link :aria-label="t('ly.logo.homeOf', '{name}, home', { name: shopName })" :to="{ path: '/' }" class="wb-logo">
          <span aria-hidden="true" class="wb-mark"><ly-icon name="bolt" /></span>
          <span class="wb-word"><ly-logo :to="null" /><small aria-hidden="true">{{ t("wb.hdr.sub", "Tools · spec sheets · parts") }}</small></span>
        </router-link>

        <button v-if="cats.length" :aria-expanded="is('dd-shop') ? 'true' : 'false'" aria-controls="dd-shop" class="btn wb-deptb" type="button" @click="toggle('dd-shop', $event)">
          <ly-icon name="grid" />{{ t("wb.hdr.departments", "Departments") }}<ly-icon cls="chev" name="down" />
        </button>

        <!-- Search: a department scope, suggestions while typing (the live catalogue); Enter opens every result. -->
        <div id="srch" :class="['wb-search', { open: is('srch') && !!query }]" role="search">
          <form class="wb-sf" @submit.prevent="submit()">
            <label class="sr" for="wb-scope">{{ t("wb.hdr.scope", "Search in") }}</label>
            <select v-if="cats.length > 1" id="wb-scope" v-model="scope" class="wb-scope">
              <option :value="0">{{ t("wb.hdr.allDepts", "All departments") }}</option>
              <option v-for="c in cats" :key="c.id" :value="c.id">{{ catTitle(c) }}</option>
            </select>
            <label class="sr" for="wb-q">{{ t("wb.hdr.searchLabel", "Search tools, brands and specs") }}</label>
            <input
              id="wb-q"
              ref="q"
              :placeholder="t('wb.hdr.searchSpec', 'Search by name, SKU or spec')"
              :value="q"
              autocomplete="off"
              enterkeyhint="search"
              type="search"
              @focus="onFocus"
              @input="onInput($event.target.value)"
              @keydown.down.prevent="move(1)"
              @keydown.up.prevent="move(-1)"
            />
            <button :aria-label="t('ly.hdr.search', 'Search')" class="wb-sgo" type="submit"><ly-icon name="search" /></button>
          </form>
          <div v-if="is('srch') && query" class="wb-sout">
            <ul v-if="hits.length" class="srch-list" role="listbox">
              <li v-for="(p, i) in hits" :key="p.id">
                <router-link :class="{ hl: i === cursor }" :to="productTo(p)" role="option">
                  <span class="th"><img :src="thumb(p)" alt="" /></span>
                  <span class="tx"
                    ><b><bdi>{{ p.title }}</bdi></b><small><bdi>{{ catTitle(catOf(p.category_id)) }}</bdi><template v-if="p.sku"> · <span dir="ltr">{{ p.sku }}</span></template></small></span
                  >
                  <span class="money">{{ money(priceView(shop, p).now) }}</span>
                </router-link>
              </li>
            </ul>
            <p v-if="!hits.length" class="srch-hint">{{ t("ly.hdr.noMatch", "Nothing matches “{q}”. Try another word.", { q: query }) }}</p>
            <router-link v-else :to="searchTo(query)" class="srch-all">{{ t("ly.hdr.allFor", "See every result for “{q}”", { q: query }) }}<ly-icon name="arrow" /></router-link>
          </div>
        </div>

        <nav :aria-label="t('wb.hdr.yourTools', 'Your tools')" class="wb-acts">
          <router-link :aria-label="t('wb.hdr.compareN', 'Compare, {n} picked', { n: compareN })" :to="compareTo" class="wb-ib wb-hide-md">
            <ly-icon name="compare" /><span v-if="compareN" class="count">{{ compareN }}</span>
          </router-link>
          <router-link :aria-label="t('wb.hdr.saved', 'Saved tools')" :to="savedTo" class="wb-ib wb-hide-md"><ly-icon name="heart" /></router-link>
          <router-link :aria-label="signedIn ? t('ly.hdr.account', 'Account') : t('wb.hdr.signIn', 'Sign in')" :to="accountTo" class="wb-ib"><ly-icon name="user" /></router-link>
          <button
            :aria-expanded="is('drawer') ? 'true' : 'false'"
            :aria-label="t('ly.hdr.bagAria', { one: 'Bag, {n} piece', other: 'Bag, {n} pieces' }, { n: units })"
            aria-controls="drawer"
            class="wb-cart bag-btn"
            type="button"
            @click="toggle('drawer', $event)"
          >
            <ly-icon name="cart" /><span v-if="units" class="wb-cart-n">{{ units > 99 ? "99+" : units }}</span><span v-if="vw > 760" class="money wb-cart-t">{{ money(cartTotal) }}</span>
          </button>
        </nav>
      </div>

      <nav :aria-label="t('wb.hdr.bySpec', 'Shop by spec')" class="wb-strip">
        <div class="wrap wb-strip-in">
          <router-link v-if="hasOffers" :to="dealsTo" class="wb-deal"><ly-icon name="tag" />{{ t("wb.hdr.drops", "Price drops") }}</router-link>
          <router-link v-for="v in strip" :key="v.key + v.value" :to="specTo(v)"><bdi>{{ v.value }}</bdi></router-link>
          <router-link v-if="hasKits" :to="kitTo('kit')">{{ t("wb.ftr.kits", "Tool kits") }}</router-link>
          <router-link v-if="hasBare" :to="kitTo('bare')">{{ t("wb.home.bare", "Bare tools") }}</router-link>
          <router-link v-if="!strip.length" :to="shopTo">{{ t("wb.ftr.allTools", "Shop all tools") }}</router-link>
          <router-link v-if="brandList.length" :to="{ name: 'WbBrands' }">{{ t("wb.hdr.brands", "Brands") }}</router-link>
          <router-link :to="blogTo">{{ t("wb.ftr.notes", "Field notes") }}</router-link>
        </div>
      </nav>

      <!-- Departments: every department with its image and two of its own spec keys as quick links. -->
      <div id="dd-shop" :class="['dd', 'wb-mega', { open: is('dd-shop') }]">
        <div class="wrap">
          <div class="wb-mega-in">
            <div v-for="m in mega" :key="m.c.id" class="wb-mg">
              <router-link :to="catTo(m.c)" class="wb-mg-h"><span class="wb-pic"><img v-if="catImg(m.c)" :src="catImg(m.c)" alt="" loading="lazy" /></span><b><bdi>{{ catTitle(m.c) }}</bdi></b></router-link>
              <div v-for="f in m.keys" :key="f.key" class="wb-mg-k" data-shop-text>
                <small><bdi>{{ f.key }}</bdi></small>
                <router-link v-for="v in f.values" :key="v" :to="catTo(m.c, { f: f.key + ':' + v })"><bdi>{{ v }}</bdi></router-link>
              </div>
            </div>
          </div>
        </div>
      </div>
    </header>

    <teleport to="body">
      <div :dir="rtl ? 'rtl' : 'ltr'" class="ly ly-layers">
        <div v-if="regionOn" id="rgp" ref="rgp" :aria-label="t('region.title', 'Language & currency')" :class="['rgp', 'rs-pop', { open: is('rgp') }]" :style="rgpPos" role="dialog">
          <p class="dd-h">{{ regionTitle }}</p>
          <region-chips :key="regionKey" @picked="closeLayer()" />
          <p v-if="regionNote" class="rgp-note">{{ regionNote }}</p>
        </div>

        <!-- The phone menu: a panel from the start side. -->
        <nav id="menu" :aria-label="t('ly.hdr.menu', 'Menu')" :class="['panel', 'menu', 'wb-menu', { open: is('menu') }]">
          <div class="pn-hd">
            <span class="pn-t">{{ t("wb.hdr.departments", "Departments") }}</span>
            <button :aria-label="t('ly.hdr.closeMenu', 'Close menu')" class="ibtn x" type="button" @click="closeLayer()"><ly-icon name="close" /></button>
          </div>
          <ul class="wb-menu-links">
            <li v-if="hasOffers"><router-link :to="dealsTo" class="hot"><ly-icon name="tag" />{{ t("wb.hdr.drops", "Price drops") }}</router-link></li>
            <li><router-link :to="compareTo"><ly-icon name="compare" />{{ t("wb.hdr.compare", "Compare tools") }}</router-link></li>
            <li v-if="brandList.length"><router-link :to="{ name: 'WbBrands' }"><ly-icon name="layers" />{{ t("wb.hdr.brands", "Brands") }}</router-link></li>
          </ul>
          <p class="wb-menu-h">{{ t("wb.hdr.departments", "Departments") }}</p>
          <ul class="pn-list wb-menu-cats">
            <li v-for="c in menuCats" :key="c.id">
              <router-link :to="catTo(c)">
                <span class="th"><img v-if="catImg(c)" :src="catImg(c)" alt="" loading="lazy" /></span><span><bdi>{{ catTitle(c) }}</bdi></span><ly-icon cls="chev" name="right" />
              </router-link>
            </li>
            <li v-if="menuRest.length">
              <button :aria-expanded="moreOpen ? 'true' : 'false'" class="pn-more" type="button" @click="moreOpen = !moreOpen">
                <span class="th"><ly-icon :name="moreOpen ? 'up' : 'down'" /></span
                ><span>{{ moreOpen ? t("ly.hdr.fewer", "Show fewer") : t("ly.hdr.more", "Show {n} more", { n: menuRest.length }) }}</span>
              </button>
            </li>
          </ul>
          <p class="wb-menu-h">{{ t("wb.hdr.help", "Help") }}</p>
          <ul class="wb-menu-links">
            <li><router-link :to="ordersTo"><ly-icon name="order" />{{ t("wb.hdr.track", "Track order") }}</router-link></li>
            <li v-if="point"><router-link :to="{ name: 'WbPickup' }"><ly-icon name="store" />{{ t("wb.hdr.pickupPoint", "Pickup point") }}</router-link></li>
            <li><router-link :to="{ name: 'WbDelivery' }"><ly-icon name="truck" />{{ t("wb.hdr.delivery", "Delivery and returns") }}</router-link></li>
            <li><router-link :to="{ name: 'ShopFAQ' }"><ly-icon name="info" />{{ t("wb.hdr.faq", "Help and FAQ") }}</router-link></li>
            <li><router-link :to="savedTo"><ly-icon name="heart" />{{ t("wb.hdr.saved", "Saved tools") }}</router-link></li>
            <li><router-link :to="accountTo"><ly-icon name="user" />{{ signedIn ? t("ly.hdr.account", "Account") : t("wb.hdr.signIn", "Sign in") }}</router-link></li>
          </ul>
          <button v-if="regionOn" :key="regionKey" aria-controls="langsheet" class="pn-rg rs-row wb-menu-rg" type="button" @click="openLayer('langsheet', $event.currentTarget)">
            <ly-icon name="globe" /><span>{{ t("region.title", "Language & currency") }}</span><span class="pn-rg-v" dir="ltr">{{ regionShort }}</span><ly-icon cls="chev" name="right" />
          </button>
        </nav>

        <!-- The language & currency sheet (phone). -->
        <div v-if="regionOn" id="langsheet" :aria-label="t('region.title', 'Language & currency')" :class="['ly-sheet', 'rs-sheet', { open: is('langsheet') }]" aria-modal="true" role="dialog">
          <div class="pn-hd">
            <h2 class="pn-t">{{ t("region.title", "Language & currency") }}</h2>
            <button :aria-label="t('ly.hdr.close', 'Close')" class="ibtn x" type="button" @click="closeLayer()"><ly-icon name="close" /></button>
          </div>
          <div class="sh-body">
            <region-chips :key="regionKey" />
            <p v-if="regionNote" class="rgp-note">{{ regionNote }}</p>
            <button class="btn block" type="button" @click="closeLayer()">{{ t("region.done", "Done") }}</button>
          </div>
        </div>

        <div :class="['scrim', { open: scrim }]" @click="closeLayer()"></div>
        <ly-bag-drawer />
      </div>
      <ly-quick-view />
    </teleport>
  </div>
</template>

<script>
import LyLogo from "../LyLogo.vue";
import LyIcon from "../LyIcon.vue";
import LyBagDrawer from "./LyBagDrawer.vue";
import LyQuickView from "../ui/LyQuickView.vue";
import RegionChips from "../../region-switcher/RegionChips.vue";
import { EventBus } from "@selldone/components-vue/utils/events/EventBus.ts";
import { catalogueRoute, dealsRoute } from "../../kalio/kalio-catalog";
import { currencies, currentCurrency, currentLanguage, hasChoice, isRtl, regionState, showLanguages } from "../../region-switcher/region";
import {
  bySells,
  catImage,
  catOf,
  catTitle,
  catTo as catRoute,
  closeLayer,
  closeOnRoute,
  deliveryWays,
  inCat,
  isLocalWay,
  isModal,
  layer,
  loadDm,
  ly,
  money,
  openLayer,
  priceView,
  productImage,
  productTo,
  shopFacts,
  toggleLayer,
  wayIconOf,
  wireLayers,
} from "../ly";
import { shownCount } from "../../kalio/kalio-basket";
import { brands, byBrand, catFacets, firstPickupPoint, kitOf, offersOf, stripValues } from "../workbench/wb";
import { journalRoute } from "../../kalio/pages/kalio-journal";
import { t } from "../../kalio/i18n/kalio-i18n";

export default {
  name: "LyHeader",
  components: { LyLogo, LyIcon, LyBagDrawer, LyQuickView, RegionChips },
  props: {
    showSearch: { type: Boolean, default: true },
  },
  emits: ["search", "clear"],

  data: () => ({ q: "", scope: 0, cursor: -1, moreOpen: false, rgpPos: {}, vw: typeof window === "undefined" ? 1440 : window.innerWidth, layer, ly, region: regionState }),

  computed: {
    shop() {
      return this.$store.getters.getShop;
    },
    rtl() {
      void this.region.language;
      return isRtl();
    },
    cats() {
      return this.ly.cats;
    },
    ways() {
      return deliveryWays(this.shop);
    },
    /* The way that reaches the door with no real limit (a truck), else the courier in town. */
    doorWay() {
      return this.ways.find((w) => !w.pickup && !isLocalWay(w) && w.type !== "Global" && w.type !== "Post") || this.ways.find((w) => !w.pickup) || null;
    },
    doorLine() {
      void this.region.language;
      const w = this.doorWay;
      if (!w) return "";
      if (w.type === "Global" || w.type === "Post") return t("wb.hdr.ships", "Ships to your address");
      return isLocalWay(w) ? t("wb.hdr.within", "Delivered within {km} km", { km: w.distance }) : t("wb.hdr.toDoor", "Delivered to your door");
    },
    point() {
      return firstPickupPoint(this.shop);
    },
    pickupLine() {
      void this.region.language;
      const city = String(this.point?.city || "").trim();
      return city ? t("wb.hdr.pickupIn", "Pickup in {city}", { city }) : t("wb.hdr.pickup", "Pickup available");
    },
    cod() {
      const f = shopFacts(this.shop);
      return !!(f.gateway?.cod || (f.gateways || []).some((g) => g.cod) || this.ways.some((w) => w.cod));
    },
    signedIn() {
      return !!this.$store.getters.getUser;
    },
    userName() {
      const u = this.$store.getters.getUser || {};
      return String(u.name || "").split(/\s+/)[0] || t("ly.hdr.account", "Account");
    },
    basket() {
      return this.getBaskets().find((b) => b?.type === "PHYSICAL") || this.getBaskets().find((b) => b?.items?.length) || null;
    },
    units() {
      return this.getBaskets().reduce((sum, b) => sum + (b?.items || []).reduce((n, it) => n + (it.count || 0), 0), 0);
    },
    /* The cart's total now (the items' prices after their savings), as the drawer sums it. */
    cartTotal() {
      void this.region.currency;
      let total = 0;
      for (const it of this.basket?.items || []) {
        const n = shownCount(it.product || { id: it.product_id }, it);
        total += (it.price || 0) * n - (it.offer_amount || 0);
      }
      return Math.max(0, total);
    },
    scrim() {
      return !!this.layer.open && isModal(this.layer.open);
    },
    regionKey() {
      return t("region.title", "Language & currency") + this.region.words;
    },
    regionOn() {
      void this.shop;
      return hasChoice();
    },
    regionShort() {
      void this.region.currency;
      void this.region.language;
      void this.shop;
      return `${currentLanguage().toUpperCase()} · ${currentCurrency()}`;
    },
    regionTitle() {
      void this.shop;
      return showLanguages() ? t("region.title", "Language & currency") : t("region.currency", "Currency");
    },
    regionNote() {
      void this.shop;
      if (currencies().length <= 1 && !showLanguages()) return "";
      return t("region.note", "Prices everywhere change at once: cards, filters, bag and checkout.");
    },
    shopName() {
      const n = this.shop?.title || "";
      return n.charAt(0).toUpperCase() + n.slice(1);
    },
    menuCats() {
      return this.cats.length <= 8 || this.moreOpen ? this.cats : this.cats.slice(0, 6);
    },
    menuRest() {
      return this.cats.length <= 8 ? [] : this.cats.slice(6);
    },
    /* every department with two of its own spec keys (not its "type" row), four values each */
    mega() {
      return this.cats.map((c) => ({
        c,
        keys: catFacets(c.id)
          .filter((f) => !/\btype$/i.test(f.key))
          .slice(0, 2)
          .map((f) => ({ key: f.key, values: f.values.slice(0, 4) })),
      }));
    },
    strip() {
      void this.ly.products.length;
      return stripValues();
    },
    hasOffers() {
      void this.region.currency;
      return offersOf(this.shop).length > 0;
    },
    hasKits() {
      return this.ly.products.some((p) => kitOf(p)?.kind === "kit");
    },
    hasBare() {
      return this.ly.products.some((p) => kitOf(p)?.kind === "bare");
    },
    compareN() {
      return (this.$store.getters.getProductsComparison || []).length;
    },
    blogTo() {
      return journalRoute();
    },
    brandList() {
      return brands().map((name) => {
        const list = byBrand(name);
        return { name, n: list.length, top: bySells(list)[0] || null };
      });
    },
    query() {
      return this.q.trim();
    },
    hits() {
      const q = this.query.toLowerCase();
      if (!q) return [];
      const words = q.split(/\s+/).filter(Boolean);
      const score = (p) => {
        const title = String(p.title || "").toLowerCase();
        const hay = (title + " " + String(p.sku || "") + " " + String(p.brand || "") + " " + catTitle(catOf(p.category_id)) + " " + Object.values(p.spec || {}).flat().join(" ")).toLowerCase();
        let s = 0;
        for (const w of words) {
          if (title.includes(w)) s += 3;
          else if (hay.includes(w)) s += 1;
          else return 0;
        }
        return s;
      };
      return this.ly.products
        .filter((p) => !this.scope || p.category_id === this.scope)
        .map((p) => ({ p, s: score(p) }))
        .filter((x) => x.s > 0)
        .sort((a, b) => b.s - a.s || (b.p.sells || 0) - (a.p.sells || 0))
        .slice(0, 6)
        .map((x) => x.p);
    },
    r() {
      return window.$storefront.routes;
    },
    dealsTo() {
      return dealsRoute();
    },
    shopTo() {
      return catalogueRoute({ sort: "featured" });
    },
    newTo() {
      return catalogueRoute({ sort: "newest" });
    },
    savedTo() {
      return { name: this.r.USER_FAVORITES_PAGE };
    },
    compareTo() {
      return { name: this.r.COMPARISON_PAGE };
    },
    ordersTo() {
      return { name: this.r.HISTORY_ORDERS_PHYSICAL };
    },
    accountTo() {
      return { name: "KalioAccountHome" };
    },
  },

  watch: {
    "layer.open"(id) {
      if (id === "rgp") this.$nextTick(() => this.place());
      if (id !== "menu" && id !== "langsheet") this.moreOpen = false;
    },
    query() {
      this.cursor = -1;
    },
    "$route.query.search": {
      handler(v) {
        this.q = v ? String(v) : "";
      },
      immediate: true,
    },
  },

  created() {
    loadDm();
    wireLayers();
    closeOnRoute(this.$router);
  },

  mounted() {
    this.onResize = () => {
      /* the cart's total only where it fits */
      this.vw = window.innerWidth;
      if (this.layer.open === "rgp") this.place();
    };
    window.addEventListener("resize", this.onResize, { passive: true });
    this.openBag = () => openLayer("drawer");
    EventBus.$on("bakini:open-cart", this.openBag);
    EventBus.$on("ly:open-bag", this.openBag);
  },

  beforeUnmount() {
    window.removeEventListener("resize", this.onResize);
    EventBus.$off("bakini:open-cart", this.openBag);
    EventBus.$off("ly:open-bag", this.openBag);
  },

  methods: {
    t,
    money,
    priceView,
    catTitle,
    catOf,
    productTo,
    openLayer,
    closeLayer,
    wayIcon: wayIconOf,
    catTo(c, query = null) {
      const to = catRoute(c);
      return query ? { ...to, query } : to;
    },
    brandTo(b) {
      return catalogueRoute({ brand: b });
    },
    is(id) {
      return this.layer.open === id;
    },
    toggle(id, e) {
      toggleLayer(id, e?.currentTarget || null);
    },
    catImg(c) {
      const own = catImage(c, 128);
      if (own) return own;
      const top = bySells(inCat(c.id))[0];
      return top ? productImage(top, 128) : null;
    },
    thumb(p) {
      return productImage(p, 128);
    },
    onFocus() {
      if (this.query && this.layer.open !== "srch") openLayer("srch", this.$refs.q);
    },
    onInput(v) {
      this.q = v;
      if (this.query && this.layer.open !== "srch") openLayer("srch", this.$refs.q);
    },
    place() {
      const btn = document.querySelector('[aria-controls="rgp"]');
      const el = this.$refs.rgp;
      if (!btn || !el) return;
      const r = btn.getBoundingClientRect();
      const w = el.offsetWidth || 300;
      const left = Math.max(12, Math.min(window.innerWidth - w - 12, r.right - w));
      this.rgpPos = { top: `${r.bottom + 8}px`, left: `${left}px` };
    },
    move(d) {
      const n = this.hits.length;
      if (!n) return;
      if (this.layer.open !== "srch") openLayer("srch", this.$refs.q);
      this.cursor = (this.cursor + d + n) % n;
    },
    searchTo(q) {
      const c = this.scope ? this.cats.find((x) => x.id === this.scope) : null;
      return c ? this.catTo(c, { search: q }) : { name: this.r.SHOP_PAGE, query: { search: q } };
    },
    specTo(v) {
      return catalogueRoute({ f: v.key + ":" + v.value });
    },
    kitTo(kind) {
      return catalogueRoute({ kit: kind });
    },
    submit() {
      if (this.cursor >= 0 && this.hits[this.cursor]) {
        this.$router.push(productTo(this.hits[this.cursor]));
        return;
      }
      const text = this.query;
      closeLayer(true);
      this.$refs.q?.blur();
      if (!text) return this.$emit("clear");
      if (this.scope) return this.$router.push(this.searchTo(text));
      this.$emit("search", { search: text, search_type: null });
    },
    skip() {
      const m = document.getElementById("main") || document.querySelector("main");
      if (m) {
        m.setAttribute("tabindex", "-1");
        m.focus();
      }
    },
  },
};
</script>
