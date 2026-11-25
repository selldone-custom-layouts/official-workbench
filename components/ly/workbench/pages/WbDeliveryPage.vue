<!--
  Workbench: delivery and returns, from the shop's own settings: each delivery way the shop runs (its name, where it
  reaches, its fee or "free", its windows and days, cash on delivery), the pickup point (only with one), the ways to
  pay (the shop's gateways) and how a return starts (from the order page). Nothing invented: a way without windows
  says nothing about windows; no fee is guessed.
-->
<template>
  <div class="ly wb-page wb-help-p">
    <div class="wrap wb-lwrap">
      <nav :aria-label="t('wb.ls.crumbs', 'Breadcrumb')" class="wb-crumbs">
        <router-link :to="{ path: '/' }">{{ t("wb.ls.home", "Home") }}</router-link><ly-icon cls="sep" name="right" /><span aria-current="page">{{ t("wb.hdr.delivery", "Delivery and returns") }}</span>
      </nav>
      <div class="wb-lhead plain">
        <span class="wb-k">{{ t("wb.hdr.help", "Help") }}</span>
        <h1 class="wb-lh1">{{ t("wb.hdr.delivery", "Delivery and returns") }}</h1>
        <p class="wb-ld">{{ t("wb.dl.lead", "How your order reaches you, what it costs and how to return it. The fee for your address is always shown at checkout before you pay.") }}</p>
      </div>

      <section :aria-label="t('wb.dl.ways', 'Delivery ways')" class="wb-psec wb-dl">
        <h2 class="wb-h">{{ t("wb.dl.ways", "Delivery ways") }}</h2>
        <div v-if="ways.length" class="wb-dl-g">
          <article v-for="w in ways" :key="w.id" class="wb-dl-c">
            <span class="wb-disc"><ly-icon :name="wayIcon(w.type)" /></span>
            <div>
              <h3><bdi>{{ w.title }}</bdi></h3>
              <p class="wb-ld">{{ note(w) }}</p>
              <dl>
                <div><dt>{{ t("wb.dl.fee", "Fee") }}</dt><dd>{{ fee(w) }}</dd></div>
                <div v-if="w.windows.length"><dt>{{ t("wb.dl.windows", "Delivery windows") }}</dt><dd>{{ w.windows.map(windowWord).join(", ") }}</dd></div>
                <div v-if="w.cod"><dt>{{ t("wb.dl.payment", "Payment") }}</dt><dd>{{ t("ly.pay.cod", "Cash on delivery") }}</dd></div>
              </dl>
              <router-link v-if="w.pickup" :to="{ name: 'WbPickup' }" class="qlink">{{ t("wb.dl.seePoint", "See the pickup point") }}<ly-icon name="arrow" /></router-link>
            </div>
          </article>
        </div>
        <ly-empty v-else :text="t('wb.dl.noneP', 'The shop shows its delivery ways at checkout.')" :title="t('wb.dl.noneT', 'Delivery ways come at checkout')" icon="truck" />
      </section>

      <section v-if="gateways.length" :aria-label="t('wb.dl.pay', 'Ways to pay')" class="wb-psec">
        <h2 class="wb-h">{{ t("wb.dl.pay", "Ways to pay") }}</h2>
        <ul class="wb-buy-n wb-dl-pay">
          <li v-for="g in gateways" :key="g.code || g.name"><ly-icon name="cash" /><span><b>{{ payName(g) }}</b><small v-if="g.description" data-shop-text dir="auto">{{ g.description }}</small></span></li>
        </ul>
      </section>

      <section :aria-label="t('wb.dl.returns', 'Returns')" class="wb-psec">
        <h2 class="wb-h">{{ t("wb.dl.returns", "Returns") }}</h2>
        <div class="wb-dl-r">
          <p>{{ t("wb.dl.returnsP", "Returns follow the shop's return policy for each product. To start a return or ask about one, open your order and message the shop from the order page.") }}</p>
          <router-link :to="{ name: r.HISTORY_ORDERS_PHYSICAL }" class="btn sm">{{ t("wb.dl.myOrders", "Your orders") }}</router-link>
        </div>
      </section>
    </div>
  </div>
</template>

<script>
import LyIcon from "../../LyIcon.vue";
import LyEmpty from "../../ui/LyEmpty.vue";
import { deliveryWays, money, payName, shopFacts, wayIconOf } from "../../ly";
import { windowWord } from "../../buy/ly-cart";
import { regionState } from "../../../region-switcher/region";
import { wayNote } from "../wb";
import { t } from "../../../kalio/i18n/kalio-i18n";

export default {
  name: "WbDeliveryPage",
  components: { LyIcon, LyEmpty },
  data: () => ({ region: regionState }),
  computed: {
    shop() {
      return this.$store.getters.getShop;
    },
    r() {
      return window.$storefront.routes;
    },
    ways() {
      return deliveryWays(this.shop);
    },
    /* one line per way to pay: a gateway the shop runs in several currencies (cash on delivery in USD, EUR…) is one way */
    gateways() {
      const seen = new Set();
      return (shopFacts(this.shop).gateways || []).filter((g) => {
        const k = payName(g) + "|" + String(g.description || "").trim();
        if (seen.has(k)) return false;
        seen.add(k);
        return true;
      });
    },
  },
  created() {
    this.setPageTitle?.(t("wb.hdr.delivery", "Delivery and returns"));
  },
  methods: {
    t,
    payName,
    windowWord,
    wayIcon: wayIconOf,
    note(w) {
      void this.region.language;
      return wayNote(w, t);
    },
    fee(w) {
      void this.region.currency;
      if (w.free || (!w.fee && !w.freeOver)) return t("wb.pk.free", "Free");
      const base = w.fee ? money(w.fee) : t("wb.dl.atCheckout", "Shown at checkout");
      return w.freeOver ? t("wb.dl.freeOver", "{fee}, free over {amount}", { fee: base, amount: money(w.freeOver, true) }) : base;
    },
  },
};
</script>
