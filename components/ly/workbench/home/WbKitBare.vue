<!-- Workbench: kit or bare tool? Two panels side by side (battery and charger in the box, or the tool only), three tools
     each; only when the products' own spec has both. -->
<template>
  <section v-if="kits.length && bares.length" :aria-label="t('wb.home.kitOrBare', 'Kit or bare tool?')" class="wb-sec wb-kb">
    <div class="wrap">
      <wb-shead :title="t('wb.home.kitOrBare', 'Kit or bare tool?')" />
      <div class="wb-kb-g">
        <div class="wb-kb-p">
          <div class="wb-kb-h">
            <ly-icon name="box" /><span><b>{{ t("wb.ftr.kits", "Tool kits") }}</b><small>{{ t("wb.home.kitD", "Battery and charger in the box") }}</small></span
            ><router-link :to="kitTo('kit')" class="btn sm">{{ t("wb.home.seeAll", "See all") }}</router-link>
          </div>
          <ly-card v-for="p in kits.slice(0, 3)" :key="p.id" :product="p" variant="mini" />
        </div>
        <div class="wb-kb-p">
          <div class="wb-kb-h">
            <ly-icon name="battery" /><span><b>{{ t("wb.home.bare", "Bare tools") }}</b><small>{{ t("wb.home.bareD", "Already on the platform? Add the tool only.") }}</small></span
            ><router-link :to="kitTo('bare')" class="btn sm">{{ t("wb.home.seeAll", "See all") }}</router-link>
          </div>
          <ly-card v-for="p in bares.slice(0, 3)" :key="p.id" :product="p" variant="mini" />
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import WbShead from "./WbShead.vue";
import LyCard from "../../ui/LyCard.vue";
import LyIcon from "../../LyIcon.vue";
import wbHome from "./wb-home";

export default { name: "WbKitBare", components: { WbShead, LyCard, LyIcon }, mixins: [wbHome] };
</script>
