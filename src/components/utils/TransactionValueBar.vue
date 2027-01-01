<template>
  <div class="transaction-value-bar" role="img" :aria-label="tooltipText">
    <div class="bar-track">
      <div class="bar-fill" :style="{ width: fillPercent + '%' }"></div>
    </div>
    <q-tooltip anchor="top middle" self="center middle">
      {{ tooltipText }}
    </q-tooltip>
  </div>
</template>

<script setup>
import { computed } from "vue";
import { useStoreAPIStatus } from "src/stores/storeAPIStatus";
import { tidyNumber } from "src/use/useUtils";

const props = defineProps({
  // Value of the transaction in sats
  sats: {
    type: Number,
    required: true,
  },
  // Optional explicit maximum (Maximum Invoice in sats). Falls back to the
  // service's Maximum Invoice (Sats) from the API status when not provided.
  maxSats: {
    type: Number,
    default: null,
  },
});

const storeApiStatus = useStoreAPIStatus();

// Maximum Invoice (Sats) used as the scale maximum for the bar
const maxInvoiceSats = computed(() => {
  if (props.maxSats != null && props.maxSats > 0) {
    return props.maxSats;
  }
  const fromStore = storeApiStatus.minMax?.sats?.max;
  if (fromStore != null && Number(fromStore) > 0) {
    return Number(fromStore);
  }
  return null;
});

const fillPercent = computed(() => {
  const max = maxInvoiceSats.value;
  if (!max) return 0;
  const sats = Number(props.sats) || 0;
  const percent = (Math.abs(sats) / max) * 100;
  return Math.min(100, Math.max(0, percent));
});

const tooltipText = computed(() => {
  const sats = tidyNumber(Number(props.sats) || 0, 0);
  const max = maxInvoiceSats.value;
  if (!max) {
    return `${sats} sats`;
  }
  return `${sats} sats — ${fillPercent.value.toFixed(
    1,
  )}% of Maximum Invoice (${tidyNumber(max, 0)} sats)`;
});
</script>

<style lang="scss" scoped>
.transaction-value-bar {
  display: block;
  width: 100%;
  min-width: 60px;
}

.bar-track {
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background-color: rgba(128, 128, 128, 0.25);
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  border-radius: 3px;
  background-color: var(--q-primary);
  transition: width 0.3s ease;
}
</style>