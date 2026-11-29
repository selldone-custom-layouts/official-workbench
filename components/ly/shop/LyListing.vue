<!--
  Workbench: a department, a search, the price drops and every tool (design workbench.js listing() and dealsHead()).
  From the live catalogue (ly.ts, one read):

  - the breadcrumb and the head: a mono kicker, the name in the display face, the department's own line and its
    filter keys as tags; a search keeps its box; the price drops sit on a band with the live offers' line;
  - outside a department, every department as a chip;
  - the filter bar: one dropdown per filter (the departments a listing spans, brand, kit or bare tool, the
    department's own spec keys, price bands with boxes, on offer), each with the count it has on; Clear all; the sort
    and the view (a spec table, the default in a department on a wide screen, or spec cards);
  - the spec table: the tool (photo, brand and SKU, name, kit tag), one column per filter key, the price, compare and
    Add; the cards: the spec cards five a row;
  - a change dims the list in place with "Updating results…", then draws the new one (no motion when the visitor asks
    for less); nothing matches: an honest empty state with Clear all.
  ?brand=, ?kit=kit|bare, ?f=Key:Value|… and ?price=lo-hi open a filtered listing; ?search= inside a department
  searches that department (the header's scope).

  Nothing names a product, department or price: another shop gets its own.
-->
<template>
  <div class="ly ly-listing">
    <div :class="['wb-lwrap', { 'wb-dealhead': kind === 'deals' }]">
      <div class="wrap">
        <nav :aria-label="t('wb.ls.crumbs', 'Breadcrumb')" class="wb-crumbs">
          <router-link :to="{ path: '/' }">{{ t("wb.ls.home", "Home") }}</router-link><ly-icon cls="sep" name="right" />
          <template v-if="kind === 'category'"><router-link :to="allTo">{{ t("wb.hdr.shopAll", "Shop all") }}</router-link><ly-icon cls="sep" name="right" /></template>
          <span aria-current="page"><bdi>{{ headTitle }}</bdi></span>
        </nav>
        <div class="wb-lh">
          <div class="wb-lh-t">
            <span class="wb-k">{{ kicker }}</span>
            <h1 class="wb-lh1"><bdi>{{ headTitle }}</bdi></h1>
            <p v-if="kind === 'category' && catLead" class="wb-ld" data-shop-text>{{ catLead }}</p>
            <p v-else-if="headLead" class="wb-ld">{{ headLead }}</p>
          </div>
          <div v-if="kind === 'category' && facets.length" class="wb-lh-specs" data-shop-text>
            <span v-for="x in facets" :key="x.key"><bdi>{{ x.key }}</bdi></span>
          </div>
          <form v-if="kind === 'search'" class="pt-srch wb-lsrch" role="search" @submit.prevent="submitSearch">
            <label class="sr" for="ly-sq">{{ t("wb.hdr.searchLabel", "Search tools, brands and specs") }}</label>
            <ly-icon name="search" />
            <input id="ly-sq" :placeholder="t('wb.hdr.searchSpec', 'Search by name, SKU or spec')" :value="q" autocomplete="off" enterkeyhint="search" type="search" @input="q = $event.target.value" />
            <button class="btn sm" type="submit">{{ t("ly.ls.searchBtn", "Search") }}</button>
          </form>
        </div>
      </div>
    </div>

    <section :aria-label="sectionLabel" class="sec-s wb-lsec">
      <div class="wrap">
        <nav v-if="kind !== 'category' && !(kind === 'search' && ready && !base.length)" :aria-label="t('wb.hdr.departments', 'Departments')" class="wb-depchips">
          <router-link v-for="c in ly.cats" :key="c.id" :to="catTo(c)" class="chip"><bdi>{{ catTitle(c) }}</bdi></router-link>
        </nav>

        <!-- Search: nothing matches -->
        <template v-if="kind === 'search' && ready && !base.length">
          <ly-empty :text="noMatchLine" :title="search ? t('ly.ls.noMatchT', 'Nothing matches “{q}”', { q: search }) : t('ly.ls.searchT', 'Search the bakery')" cls="boxed" icon="search">
            <template v-if="popular.length" #acts>
              <router-link v-for="w in popular" :key="w" :to="searchTo(w)" class="chip">{{ w }}</router-link>
            </template>
          </ly-empty>
          <nav :aria-label="t('ly.ls.collections', 'Collections')" class="cchips">
            <ul>
              <li v-for="c in ly.cats" :key="c.id">
                <router-link :to="catTo(c)" class="cchip"><span class="cc-pl"><img v-if="topImg(c)" :src="topImg(c)" alt="" loading="lazy" /></span><span><bdi>{{ catTitle(c) }}</bdi></span></router-link>
              </li>
            </ul>
          </nav>
        </template>

        <template v-else>
          <!-- The filter bar: one dropdown per filter, the sort and the view. -->
          <div ref="bar" class="wb-fbar">
            <div :aria-label="t('ly.ls.filters', 'Filters')" class="wb-fbar-f" role="group">
            <div v-for="d in drops" :key="d.id" :class="['wb-fd', { open: fd === d.id }]">
              <button :aria-controls="'fd-' + d.id" :aria-expanded="fd === d.id ? 'true' : 'false'" :class="['wb-fb', { on: d.n }]" :data-shop-text="d.shop ? '' : undefined" type="button" @click="fd = fd === d.id ? '' : d.id">
                <span><bdi>{{ d.label }}</bdi></span><b v-if="d.n">{{ d.n }}</b><ly-icon cls="chev" name="down" />
              </button>
              <div :id="'fd-' + d.id" :class="['wb-fp', { wide: d.id === 'price' }]" :data-shop-text="d.shop ? '' : undefined">
                <template v-if="d.id === 'dept'">
                  <router-link v-for="c in deptList" :key="c.id" :to="catTo(c)" class="wb-fl"><bdi>{{ catTitle(c) }}</bdi><span class="wb-mk">{{ deptCount(c) }}</span></router-link>
                </template>
                <template v-else-if="d.id === 'price'">
                  <label v-for="b in bands" :key="b.min + '-' + b.max" class="ck-l"
                    ><span class="cbx-w"><input :checked="bandOn(b)" class="cbx" type="checkbox" @change="setBand(b)" /><ly-icon cls="cbx-i" name="check" /></span
                    ><span class="ck-t">{{ bandLabel(b) }}</span></label
                  >
                  <div class="rng-boxes">
                    <label class="mbox"
                      ><span>{{ sign }}</span
                      ><input :aria-label="t('ly.ls.minPrice', 'Minimum price')" :max="hi" :min="lo" :value="min" inputmode="numeric" type="number" @change="boxMin($event.target.value)"
                    /></label>
                    <span class="rng-to">{{ t("ly.ls.to", "to") }}</span>
                    <label class="mbox"
                      ><span>{{ sign }}</span
                      ><input :aria-label="t('ly.ls.maxPrice', 'Maximum price')" :max="hi" :min="lo" :value="max" inputmode="numeric" type="number" @change="boxMax($event.target.value)"
                    /></label>
                  </div>
                </template>
                <template v-else>
                  <label v-for="o in d.opts" :key="o.v" class="ck-l"
                    ><span class="cbx-w"><input :checked="o.on" class="cbx" type="checkbox" @change="o.set()" /><ly-icon cls="cbx-i" name="check" /></span
                    ><span class="ck-t"><bdi>{{ o.label }}</bdi></span></label
                  >
                </template>
              </div>
            </div>
            <button v-if="anyOffer && kind !== 'deals'" :aria-pressed="offer ? 'true' : 'false'" :class="['wb-fb', { on: offer }]" type="button" @click="setOffer(!offer)">
              <ly-icon name="tag" /><span>{{ t("ly.ls.onOffer", "On offer") }}</span>
            </button>
            <button v-if="active.length" class="wb-clear" type="button" @click="reset">{{ t("ly.ls.clearAll", "Clear all") }}</button>
            </div>
            <div class="wb-fbar-r">
              <span class="wb-count" aria-live="polite">{{ t("wb.ls.count", { one: "{n} tool", other: "{n} tools" }, { n: shown.length }) }}</span>
              <label class="wb-sort"
                ><span class="sr">{{ t("ly.ls.sort", "Sort") }}</span
                ><select :value="sort" @change="setSort($event.target.value)">
                  <option v-for="x in sorts" :key="x[0]" :value="x[0]">{{ x[1] }}</option>
                </select></label
              >
              <div :aria-label="t('wb.ls.view', 'View')" class="wb-views" role="group">
                <button :aria-label="t('wb.ls.table', 'Spec table')" :aria-pressed="view === 'list' ? 'true' : 'false'" type="button" @click="setView('list')"><ly-icon name="list" /></button>
                <button :aria-label="t('wb.ls.grid', 'Cards')" :aria-pressed="view === 'grid' ? 'true' : 'false'" type="button" @click="setView('grid')"><ly-icon name="grid" /></button>
              </div>
            </div>
          </div>

          <div v-if="active.length" class="actf wb-actf">
            <button v-for="x in active" :key="x.id" :aria-label="t('ly.ls.removeFilter', 'Remove filter {name}', { name: x.label })" class="chip on" type="button" @click="x.clear()">
              <span><bdi>{{ x.label }}</bdi></span><ly-icon name="close" />
            </button>
          </div>

          <p :class="['upd', { on: busy }]" aria-live="polite"><span aria-hidden="true" class="spin"></span>{{ t("ly.ls.updating", "Updating results…") }}</p>
          <div v-if="!ready" class="grid wb-grid">
            <div v-for="i in 10" :key="i" aria-hidden="true" class="pc ly-skel"><div class="pc-plate"></div><div class="pc-tx"><span class="sk-l"></span><span class="sk-l s"></span></div></div>
          </div>
          <template v-else-if="shown.length">
            <div v-if="view === 'list'" :class="['wb-tbl', { dim: busy }]" role="table" :aria-label="sectionLabel" data-shop-text>
              <div :style="{ '--c': cols.length }" class="wb-tr wb-th" role="row">
                <span role="columnheader">{{ t("wb.ls.tool", "Tool") }}</span>
                <span v-for="k in cols" :key="k" role="columnheader"><bdi>{{ k }}</bdi></span>
                <span role="columnheader">{{ t("ly.ls.price", "Price") }}</span>
                <span role="columnheader"><span class="sr">{{ t("wb.ls.actions", "Compare and add") }}</span></span>
              </div>
              <div v-for="p in shown" :key="p.id + ':' + drawn" :style="{ '--c': cols.length }" class="wb-tr" role="row">
                <router-link :to="productTo(p)" class="wb-td-t" role="cell"
                  ><span class="wb-pic"><img :src="img(p, true)" :srcset="pset(p)" alt="" loading="lazy" sizes="72px" @error="dropSrcset" /></span
                  ><span
                    ><span class="wb-brand"><bdi>{{ p.brand }}</bdi><template v-if="p.sku"> · <span dir="ltr">{{ p.sku }}</span></template></span><b><bdi>{{ shortTitle(p) }}</bdi></b
                    ><span v-if="kitOf(p)" :class="['wb-tag', kitOf(p).kind]">{{ kitOf(p).kind === "kit" ? t("wb.kit.kit", "Kit") : t("wb.kit.bare", "Bare tool") }}</span></span
                  ></router-link
                >
                <span v-for="k in cols" :key="k" :data-k="k" class="wb-td" role="cell"><bdi>{{ specOfKey(p, k) || "—" }}</bdi></span>
                <span class="wb-td-p" role="cell"
                  ><span class="wb-price"><span class="now money">{{ money(pv(p).now) }}</span><s v-if="pv(p).was" class="was money">{{ money(pv(p).was) }}</s></span></span
                >
                <span class="wb-td-a" role="cell">
                  <button
                    :aria-label="cmpOn(p) ? t('wb.card.uncompare', 'Remove {name} from the comparison', { name: p.title }) : t('wb.card.compareOf', 'Compare {name}', { name: p.title })"
                    :aria-pressed="cmpOn(p) ? 'true' : 'false'"
                    :class="['wb-cmpb', { on: cmpOn(p) }]"
                    type="button"
                    @click="cmpToggle(p)"
                  >
                    <ly-icon name="compare" /></button
                  ><ly-add :label="t('wb.card.add', 'Add')" :product="p" />
                </span>
              </div>
            </div>
            <div v-else ref="grid" :class="['grid', 'wb-grid', { dim: busy }]" :data-n="shown.length" :style="fitStyle">
              <ly-card v-for="(p, i) in shown" :key="p.id + ':' + drawn" :cls="animate ? 'fu' : ''" :delay="animate ? Math.min(i, 12) * 25 : null" :no-cat="kind === 'category'" :product="p" />
            </div>
          </template>
          <ly-empty v-if="ready && !shown.length" :text="t('wb.ls.noneP', 'Remove a filter or two to see more.')" :title="t('ly.ls.noneT', 'No pastries match these filters')" cls="boxed" icon="filter">
            <template #acts>
              <button class="btn sm" type="button" @click="reset">{{ t("ly.ls.clearAll", "Clear all") }}</button>
            </template>
          </ly-empty>

          <!-- Search: posts from the journal -->
          <div v-if="kind === 'search' && postHits.length" class="sr-posts">
            <h2 class="h3x">{{ t("wb.ls.fromNotes", "From the field notes") }}</h2>
            <wb-note-rows :posts="postHits" />
          </div>
        </template>
      </div>
    </section>
  </div>
</template>

<script>
import LyIcon from "../LyIcon.vue";
import LyPt from "../ui/LyPt.vue";
import LyEmpty from "../ui/LyEmpty.vue";
import LyCard from "../ui/LyCard.vue";
import LyAdd from "../LyAdd.vue";
import WbNoteRows from "../workbench/WbNoteRows.vue";
import { bySells, catOf, catTitle, catTo, closeLayer, ly, fmtDate, inCat, layer, loadDm, money, priceView, productImage, productTo, specGroups, specValue, toggleLayer } from "../ly";
import { dropSrcset, percentOff, productSrcset } from "../../kalio/kalio-catalog";
import { journalPage, postRoute } from "../../kalio/pages/kalio-journal";
import { currentCurrency, isRtl, regionState, signOf } from "../../region-switcher/region";
import { breakable } from "../../bakini/fit-in-circle";
import { t } from "../../kalio/i18n/kalio-i18n";
import { collectionPhoto } from "../ly-photos";
import { brands as allBrands, facetsOf, kitOf, priceBands, shortTitle, specMap } from "../workbench/wb";
import { catalogueRoute } from "../../kalio/kalio-catalog";

/* A spec key whose every value reads like a paragraph is a note, not a filter. */
const NOTE = 80;
/* A group with a value this long shows four values, then "Show N more". */
const LONG = 30;

export default {
  name: "LyListing",
  components: { LyIcon, LyPt, LyEmpty, LyCard, LyAdd, WbNoteRows },
  props: {
    categoryName: { type: String, default: null },
    search: { type: String, default: "" },
    deals: Boolean,
    initialSort: { type: String, default: "" },
  },
  /* fetched: the page's search-engine data (StorefrontSeo.updateProducts). */
  emits: ["fetched"],

  data: () => ({
    ly,
    layer,
    region: regionState,
    q: "",
    tab: "all",
    sort: "featured",
    f: {},
    brand: [],
    kit: "",
    offer: false,
    min: 0,
    max: 0,
    fd: "",
    view: "",
    busy: false,
    animate: false,
    drawn: 0,
    snapshot: null,
    moreOpen: {},
    posts: [],
    fitStyle: null,
    vw: typeof window === "undefined" ? 1440 : window.innerWidth,
  }),

  computed: {
    shop() {
      return this.$store.getters.getShop;
    },
    currency() {
      return currentCurrency();
    },
    sign() {
      return signOf(this.currency) || this.currency;
    },
    rtl() {
      void this.region.language;
      return isRtl();
    },
    ready() {
      return this.ly.ready;
    },
    id() {
      return this.kind === "category" ? "cat" : this.kind === "search" ? "sr" : this.kind === "deals" ? "dl" : "all";
    },
    kind() {
      if (this.categoryName) return "category";
      if (this.search) return "search";
      if (this.deals) return "deals";
      return "all";
    },
    kicker() {
      if (this.kind === "category") return t("wb.ls.dept", "Department");
      if (this.kind === "search") return t("ly.ls.search", "Search");
      if (this.kind === "deals") return t("wb.home.liveOffers", "Live offers");
      return t("wb.ls.catalog", "Catalog");
    },
    allTo() {
      return catalogueRoute({ sort: "featured" });
    },
    headTitle() {
      if (this.kind === "category") return this.search ? t("wb.ls.inDept", "“{q}” in {c}", { q: this.search, c: catTitle(this.cat) || "" }) : catTitle(this.cat) || this.categoryName || "";
      if (this.kind === "search") return this.search ? t("ly.ls.resultsFor", "Results for “{q}”", { q: this.search }) : t("ly.ls.search", "Search");
      if (this.kind === "deals") return t("wb.hdr.drops", "Price drops");
      if (this.brandQ) return this.brandQ;
      if (this.kitQ === "kit") return t("wb.ftr.kits", "Tool kits");
      if (this.kitQ === "bare") return t("wb.home.bare", "Bare tools");
      if (String(this.$route?.query?.sort || "") === "newest") return t("wb.hdr.whatsNew", "What's new");
      return t("wb.ls.all", "All tools");
    },
    headLead() {
      if (this.kind === "deals") return this.dealsLead;
      if (this.kind === "search") return "";
      if (this.brandQ) return t("wb.ls.brandLead", "Every {brand} tool in the shop.", { brand: this.brandQ });
      if (this.kitQ === "kit") return t("wb.ls.kitLead", "Cordless tools with the battery and charger in the box.");
      if (this.kitQ === "bare") return t("wb.ls.bareLead", "The tool alone: the battery and charger are sold separately.");
      return t("wb.ls.allLead", "Every tool in the shop, by department, brand and spec.");
    },
    kitQ() {
      return String(this.$route?.query?.kit || "");
    },
    deptList() {
      const ids = new Set(this.base.map((p) => p.category_id));
      return this.ly.cats.filter((c) => ids.has(c.id));
    },
    brandValues() {
      void this.ly.products;
      const set = new Set(this.base.map((p) => String(p.brand || "").trim()).filter(Boolean));
      return allBrands().filter((b) => set.has(b));
    },
    kitValues() {
      return ["kit", "bare"].filter((k) => this.base.some((p) => kitOf(p)?.kind === k));
    },
    bands() {
      return priceBands(this.prices).filter((b) => b.min < this.hi && (b.max == null || b.max > this.lo));
    },
    dealTop() {
      return this.kind === "deals" ? [...this.base].sort((a, b) => this.pv(b).off - this.pv(a).off || a.id - b.id).slice(0, 3) : [];
    },
    cat() {
      return this.ly.cats.find((c) => c.name === this.categoryName) || null;
    },
    /* The products this page starts from. */
    base() {
      const all = this.ly.products;
      if (this.kind === "category") {
        const list = this.cat ? inCat(this.cat.id) : all.filter((p) => String(p.category_id) === String(this.categoryName));
        if (!this.search) return list;
        const ids = new Set(list.map((p) => p.id));
        return this.matches(this.search).filter((p) => ids.has(p.id));
      }
      if (this.kind === "search") return this.matches(this.search);
      if (this.kind === "deals") return all.filter((p) => this.pv(p).save > 0);
      /* ?brand= (a Brands menu, the home's brand tiles): only that brand */
      if (this.brandQ) return all.filter((p) => String(p.brand || "").trim() === this.brandQ);
      return all;
    },
    brandQ() {
      return this.kind === "all" ? String(this.$route?.query?.brand || "").trim() : "";
    },
    brandLead() {
      return t("ly.ls.brandLead", { one: "{n} piece from {brand}.", other: "{n} pieces from {brand}." }, { n: this.base.length, brand: this.brandQ });
    },
    prices() {
      return this.base.map((p) => this.pv(p).now);
    },
    lo() {
      return this.prices.length ? Math.floor(Math.min(...this.prices)) : 0;
    },
    hi() {
      return this.prices.length ? Math.ceil(Math.max(...this.prices)) : 0;
    },
    pctA() {
      const span = this.hi - this.lo || 1;
      return ((this.min - this.lo) / span) * 100;
    },
    pctB() {
      const span = this.hi - this.lo || 1;
      return ((this.max - this.lo) / span) * 100;
    },
    anyOffer() {
      return this.base.some((p) => this.pv(p).save > 0);
    },
    /* Workbench: a department's filters from its products' own spec (wb.ts facetsOf): keys most of them share, with a
       few values each; other listings filter by department, brand, kit and price. */
    facets() {
      const list = facetsOf(this.base).map((x) => ({ ...x, long: x.values.some((v) => v.length > LONG) }));
      if (this.kind === "category") return list;
      return list.filter((x) => /^(power source|voltage)$/i.test(x.key) || this.f[x.key]);
    },
    /* the spec table's columns: a department's first four filter keys; elsewhere its power source and voltage */
    cols() {
      const keys = this.facets.map((x) => x.key);
      if (this.kind === "category") return keys.slice(0, this.vw < 1200 ? 3 : 4);
      return keys.filter((k) => /^(power source|voltage)$/i.test(k)).slice(0, 2);
    },
    /* one dropdown per filter */
    drops() {
      void this.region.language;
      const out = [];
      if (this.kind !== "category" && this.deptList.length > 1) out.push({ id: "dept", label: t("wb.hdr.departments", "Departments"), n: 0 });
      if (this.brandValues.length > 1)
        out.push({ id: "brand", label: t("wb.ls.brand", "Brand"), n: this.brand.length, opts: this.brandValues.map((v) => ({ v, label: v, on: this.brand.includes(v), set: () => this.toggleBrand(v) })) });
      if (this.kitValues.length)
        out.push({ id: "kit", label: t("wb.ls.kitOrBare", "Kit or bare tool"), n: this.kit ? 1 : 0, opts: this.kitValues.map((v) => ({ v, label: this.kitWord(v), on: this.kit === v, set: () => this.setKit(this.kit === v ? "" : v) })) });
      this.facets.forEach((x, i) =>
        out.push({ id: "f" + i, shop: true, label: x.key, n: (this.f[x.key] || []).length, opts: x.values.map((v) => ({ v, label: v, on: this.picked(x.key, v), set: () => this.toggle(x.key, v) })) }),
      );
      if (this.hi > this.lo) out.push({ id: "price", label: t("ly.ls.price", "Price"), n: this.min > this.lo || this.max < this.hi ? 1 : 0 });
      return out;
    },
    sorts() {
      const s = [
        ["featured", t("ly.ls.sFeatured", "Featured")],
        ["best", t("ly.ls.sBest", "Best sellers")],
        ["review", t("ly.ls.sReview", "Customer review")],
        ["low", t("ly.ls.sLow", "Price: low to high")],
        ["high", t("ly.ls.sHigh", "Price: high to low")],
        ["new", t("ly.ls.sNew", "Newest")],
      ];
      if (this.kind === "deals") return [["saving", t("ly.ls.sSaving", "Biggest saving")], ...s.filter((x) => x[0] !== "featured" && x[0] !== "review")];
      if (this.kind === "search") return s.filter((x) => x[0] !== "review").sort((a, b) => (a[0] === "best" ? -1 : b[0] === "best" ? 1 : 0));
      return s;
    },
    sortLabel() {
      return (this.sorts.find((s) => s[0] === this.sort) || this.sorts[0])[1];
    },
    list() {
      const l = this.base.filter((p) => {
        if (this.tab !== "all" && p.category_id !== this.tab) return false;
        const now = this.pv(p).now;
        if (this.hi > this.lo && (now < this.min - 0.001 || now > this.max + 0.001)) return false;
        if (this.offer && !(this.pv(p).save > 0)) return false;
        if (this.brand.length && !this.brand.includes(String(p.brand || "").trim())) return false;
        if (this.kit && kitOf(p)?.kind !== this.kit) return false;
        for (const k of Object.keys(this.f)) if (this.f[k].length && !this.f[k].includes(String(specValue(p, k)))) return false;
        return true;
      });
      return this.sorted(l);
    },
    shown() {
      return this.snapshot || this.list;
    },
    active() {
      const out = [];
      for (const k of Object.keys(this.f)) for (const v of this.f[k]) out.push({ id: k + ":" + v, label: v, clear: () => this.toggle(k, v) });
      if (this.offer) out.push({ id: "offer", label: t("ly.ls.onOffer", "On offer"), clear: () => this.setOffer(false) });
      for (const b of this.brand) out.push({ id: "brand:" + b, label: b, clear: () => this.toggleBrand(b) });
      if (this.kit) out.push({ id: "kit", label: this.kitWord(this.kit), clear: () => this.setKit("") });
      if (this.hi > this.lo && (this.min > this.lo || this.max < this.hi))
        out.push({
          id: "price",
          label: `${money(this.min, true)}–${money(this.max, true)}`,
          clear: () => {
            this.min = this.lo;
            this.max = this.hi;
            this.update();
          },
        });
      return out;
    },
    /* "25% off every piece" / "Up to 30% off", from the live deals. */
    offs() {
      void this.currency;
      return this.ly.products.map((p) => percentOff(this.shop, p)).filter((x) => x > 0);
    },
    offLine() {
      if (!this.offs.length) return "";
      const max = Math.max(...this.offs);
      const every = this.offs.length === this.ly.products.length && Math.min(...this.offs) === max;
      return every ? t("ly.ls.offEvery", "{off}% off every piece", { off: max }) : t("ly.ls.offUpTo", "Up to {off}% off", { off: max });
    },
    /* the collection's own photo for the title band, else its three best sellers */
    catPhoto() {
      return this.cat ? collectionPhoto(this.cat) || "" : "";
    },
    catCuts() {
      return this.cat ? bySells(inCat(this.cat.id)).slice(0, 3) : [];
    },
    catLead() {
      const desc = this.cat?.description || "";
      const off = this.offLine ? this.offLine.charAt(0).toUpperCase() + this.offLine.slice(1) + "." : "";
      return [desc, off].filter(Boolean).join(" ");
    },
    dealsLead() {
      if (!this.offLine) return t("ly.ls.dealsNone", "Offers show here when the bakery has some.");
      return t("ly.ls.dealsLead", "{off}, already in the price. No code to enter.", { off: this.offLine.charAt(0).toUpperCase() + this.offLine.slice(1) });
    },
    allLead() {
      return t("ly.ls.allLead", "Every piece on the counter, collection by collection.");
    },
    sectionLabel() {
      if (this.kind === "category") return catTitle(this.cat) || "";
      if (this.kind === "deals") return t("ly.ls.dealsAria", "Every piece on offer");
      return t("ly.ls.pastries", "Pastries");
    },
    tabCats() {
      if (this.kind === "category") return [];
      const ids = new Set(this.base.map((p) => p.category_id));
      return this.ly.cats.filter((c) => ids.has(c.id));
    },
    topSave() {
      return [...this.base].filter((p) => p.quantity > 0).sort((a, b) => this.pv(b).save - this.pv(a).save || a.id - b.id)[0] || null;
    },
    /* "Popular": the words most products share, from the live catalogue. */
    popular() {
      const count = new Map();
      const catWords = new Set(this.ly.cats.flatMap((c) => catTitle(c).toLowerCase().split(/\s+/)));
      for (const p of this.ly.products) {
        const seen = new Set();
        for (const w of String(p.title || "").split(/[^\p{L}]+/u)) {
          const k = w.toLowerCase();
          if (k.length < 4 || catWords.has(k) || catWords.has(k + "s") || seen.has(k)) continue;
          seen.add(k);
          count.set(k, (count.get(k) || 0) + 1);
        }
      }
      return [...count.entries()]
        .filter(([, n]) => n >= 2)
        .sort((a, b) => b[1] - a[1] || a[0].localeCompare(b[0]))
        .slice(0, 3)
        .map(([w]) => w.charAt(0).toUpperCase() + w.slice(1));
    },
    noMatchLine() {
      const ex = [...this.ly.cats.slice(0, 2).map((c) => catTitle(c).toLowerCase().replace(/s$/, "")), ...this.popular.map((w) => w.toLowerCase())].slice(0, 5);
      return ex.length ? t("ly.ls.noMatchP", "Search by pastry or flavour — {examples} — or start from a collection.", { examples: ex.join(", ") }) : t("ly.ls.noMatchP0", "Try another word, or start from a collection.");
    },
    searchPh() {
      const names = this.ly.cats.slice(0, 2).map((c) => catTitle(c).toLowerCase());
      return names.length ? t("ly.hdr.searchPh", "Search {examples}, flavours…", { examples: names.join(", ") }) : t("ly.hdr.searchPh0", "Search the bakery…");
    },
    /* Posts whose title or line has every word. */
    postHits() {
      const words = String(this.search || "").toLowerCase().split(/\s+/).filter(Boolean);
      if (!words.length) return [];
      return this.posts.filter((b) => words.every((w) => (String(b.title || "") + " " + String(b.description || "")).toLowerCase().includes(w))).slice(0, 3);
    },
  },

  watch: {
    base: {
      handler(list) {
        this.resetRange();
        this.snapshot = null;
        if (this.ready && (this.kind !== "category" || this.cat)) this.$emit("fetched", { parent: this.cat || null, products: list });
        this.$nextTick(() => this.fit());
      },
      immediate: true,
    },
    search: {
      handler(v) {
        this.q = v || "";
        this.tab = "all";
      },
      immediate: true,
    },
    categoryName() {
      this.f = {};
      this.offer = false;
      this.tab = "all";
      this.animate = false;
      this.moreOpen = {};
    },
    shown() {
      this.$nextTick(() => this.fit());
    },
  },

  created() {
    loadDm();
    /* ?kit=kit|bare, ?brand= (on any listing but a brand's own page), ?f=Key:Value|Key:Value (the mega menu's quick links) */
    if (this.kitQ === "kit" || this.kitQ === "bare") this.kit = this.kitQ;
    const bq = String(this.$route?.query?.brand || "").trim();
    if (bq && this.kind !== "all") this.brand = [bq];
    const fq = String(this.$route?.query?.f || "");
    if (fq)
      for (const part of fq.split("|")) {
        const i = part.indexOf(":");
        if (i > 0) {
          const k = part.slice(0, i);
          this.f = { ...this.f, [k]: [...(this.f[k] || []), part.slice(i + 1)] };
        }
      }
    let saved = "";
    try {
      saved = localStorage.getItem("wb-view") || "";
    } catch {
      saved = "";
    }
    this.view = saved === "list" || saved === "grid" ? saved : this.kind === "category" && this.vw >= 980 ? "list" : "grid";
    this.sort = this.kind === "deals" ? "saving" : this.kind === "search" ? "best" : { most_sales: "best", newest: "new", cheapest: "low", most_expensive: "high" }[this.initialSort] || "featured";
  },

  mounted() {
    /* a dropdown closes on a click outside it and on Esc (focus back on its button) */
    this.onDoc = (e) => {
      if (this.fd && !e.target.closest?.(".wb-fd.open")) this.fd = "";
    };
    this.onKey = (e) => {
      if (e.key === "Escape" && this.fd) {
        const btn = this.$el.querySelector?.(".wb-fd.open .wb-fb");
        this.fd = "";
        btn?.focus();
      }
    };
    this.onResize = () => {
      this.vw = window.innerWidth;
      this.fit();
    };
    document.addEventListener("click", this.onDoc, true);
    document.addEventListener("keydown", this.onKey);
    window.addEventListener("resize", this.onResize, { passive: true });
    if (this.kind === "search")
      journalPage({ page: 1, limit: 30 })
        .then(({ articles }) => (this.posts = articles || []))
        .catch(() => (this.posts = []));
  },

  beforeUnmount() {
    document.removeEventListener("click", this.onDoc, true);
    document.removeEventListener("keydown", this.onKey);
    window.removeEventListener("resize", this.onResize);
    clearTimeout(this.timer);
  },

  methods: {
    t,
    money,
    catTitle,
    catTo,
    productTo,
    postRoute,
    fmtDate,
    breakable,
    toggleLayer,
    closeLayer,
    pv(p) {
      void this.currency;
      return priceView(this.shop, p);
    },
    img(p, big = false) {
      return productImage(p, big ? null : 128);
    },
    /* the 128px copy or a resized one at the size it is shown, the full photo as the src */
    pset(p) {
      return productSrcset(p);
    },
    dropSrcset,
    topImg(c) {
      const top = bySells(inCat(c.id))[0];
      return top ? productImage(top, 128) : null;
    },
    postImg(b) {
      return b.image ? window.CDN.GET_SHOP_IMAGE_PATH(b.image, null) : null;
    },
    matches(q) {
      const words = String(q || "").toLowerCase().split(/\s+/).filter(Boolean);
      if (!words.length) return [];
      return this.ly.products
        .map((p) => {
          const title = String(p.title || "").toLowerCase();
          const hay = (title + " " + catTitle(catOf(p.category_id)) + " " + Object.values(p.spec || {}).flat().join(" ")).toLowerCase();
          let s = 0;
          for (const w of words) {
            if (title.includes(w)) s += 3;
            else if (hay.includes(w)) s += 1;
            else return { p, s: 0 };
          }
          return { p, s };
        })
        .filter((x) => x.s > 0)
        .sort((a, b) => b.s - a.s || (b.p.sells || 0) - (a.p.sells || 0))
        .map((x) => x.p);
    },
    sorted(l) {
      const out = [...l];
      const key = this.sort;
      if (key === "best") return bySells(out);
      if (key === "review") return out.sort((a, b) => (b.rate || 0) - (a.rate || 0) || (b.rate_count || 0) - (a.rate_count || 0));
      if (key === "low") return out.sort((a, b) => this.pv(a).now - this.pv(b).now || a.id - b.id);
      if (key === "high") return out.sort((a, b) => this.pv(b).now - this.pv(a).now || a.id - b.id);
      if (key === "new") return out.sort((a, b) => String(b.created_at || "").localeCompare(String(a.created_at || "")) || b.id - a.id);
      if (key === "saving") return out.sort((a, b) => this.pv(b).save - this.pv(a).save || a.id - b.id);
      return out;
    },
    resetRange() {
      this.min = this.lo;
      this.max = this.hi;
      /* ?price=lo-hi (a mega menu's price bands, a home tile) */
      const m = String(this.$route?.query?.price || "").match(/^([0-9]*)-([0-9]*)$/);
      if (m && this.hi > this.lo) {
        if (m[1]) this.min = Math.max(this.lo, Math.min(this.hi, Number(m[1])));
        if (m[2]) this.max = Math.min(this.hi, Math.max(this.min, Number(m[2])));
      }
    },
    /* Fewer results than columns: the cards keep their width and start the row (the owner, 23 Nov 2026: a lone result sat in the middle). */
    fit() {
      const g = this.$refs.grid;
      if (!g) return;
      const n = this.shown.length;
      const cs = getComputedStyle(g);
      const cols = parseInt(cs.getPropertyValue("--ly-cols"), 10) || 5;
      const gap = parseFloat(cs.columnGap) || 0;
      this.fitStyle = n && n < cols ? { gridTemplateColumns: `repeat(${n}, calc((100% - ${(cols - 1) * gap}px) / ${cols}))`, justifyContent: "start" } : null;
    },
    /* Dim, say "Updating results…", then draw the new list fading up. */
    update() {
      const still = window.matchMedia?.("(prefers-reduced-motion: reduce)")?.matches;
      if (still) {
        this.animate = false;
        this.snapshot = [...this.list];
        return;
      }
      this.busy = true;
      clearTimeout(this.timer);
      this.timer = setTimeout(() => {
        this.busy = false;
        this.animate = true;
        this.drawn++;
        this.snapshot = [...this.list];
      }, 300);
    },
    picked(k, v) {
      return !!(this.f[k] && this.f[k].includes(v));
    },
    toggle(k, v) {
      const cur = [...(this.f[k] || [])];
      const i = cur.indexOf(v);
      if (i >= 0) cur.splice(i, 1);
      else cur.push(v);
      this.f = { ...this.f, [k]: cur };
      this.update();
    },
    toggleBrand(b) {
      this.brand = this.brand.includes(b) ? this.brand.filter((x) => x !== b) : [...this.brand, b];
      this.update();
    },
    setKit(k) {
      this.kit = k;
      this.update();
    },
    kitWord(k) {
      return k === "kit" ? t("wb.ls.kits", "Kits (battery and charger)") : t("wb.ls.bares", "Bare tools (no battery)");
    },
    bandOn(b) {
      return this.min === Math.max(this.lo, b.min) && this.max === (b.max == null ? this.hi : Math.min(this.hi, b.max)) && !(this.min === this.lo && this.max === this.hi);
    },
    setBand(b) {
      if (this.bandOn(b)) {
        this.min = this.lo;
        this.max = this.hi;
      } else {
        this.min = Math.max(this.lo, b.min);
        this.max = b.max == null ? this.hi : Math.min(this.hi, b.max);
      }
      this.update();
    },
    bandLabel(b) {
      if (!b.min) return t("wb.ls.under", "Under {v}", { v: money(b.max, true) });
      if (b.max == null) return t("wb.ls.over", "{v} and up", { v: money(b.min, true) });
      return `${money(b.min, true)} – ${money(b.max, true)}`;
    },
    setOffer(v) {
      this.offer = v;
      this.update();
    },
    setSort(s) {
      this.sort = s;
      this.update();
    },
    setView(v) {
      this.view = v;
      try {
        localStorage.setItem("wb-view", v);
      } catch {
        /* private mode: the choice lasts for this page */
      }
    },
    shortTitle,
    kitOf,
    specOfKey(p, k) {
      return specMap(p)[k] || "";
    },
    deptCount(c) {
      return this.base.filter((p) => p.category_id === c.id).length;
    },
    cmpOn(p) {
      return (this.$store.getters.getProductsComparison || []).some((x) => x.id === p.id);
    },
    cmpToggle(p) {
      if (this.cmpOn(p)) this.removeFromProductComparison(p, null);
      else this.addToProductComparison(p, null, true);
    },
    setTab(id) {
      this.tab = id;
      this.update();
    },
    onMin(v) {
      this.min = Math.min(Number(v), this.max);
    },
    onMax(v) {
      this.max = Math.max(Number(v), this.min);
    },
    boxMin(v) {
      const n = parseFloat(v);
      this.min = isNaN(n) ? this.lo : Math.max(this.lo, Math.min(Math.round(n), this.max));
      this.update();
    },
    boxMax(v) {
      const n = parseFloat(v);
      this.max = isNaN(n) ? this.hi : Math.min(this.hi, Math.max(Math.round(n), this.min));
      this.update();
    },
    reset() {
      this.f = {};
      this.brand = [];
      this.kit = "";
      this.offer = false;
      this.resetRange();
      this.update();
    },
    searchTo(q) {
      return { name: window.$storefront.routes.SHOP_PAGE, query: { search: q } };
    },
    submitSearch() {
      const q = this.q.trim();
      if (!q) return;
      this.$router.push(this.searchTo(q));
    },
  },
};
</script>
