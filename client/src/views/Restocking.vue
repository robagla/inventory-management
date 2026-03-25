<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your budget and get recommended items to restock based on demand forecasts</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Success banner -->
      <div v-if="successMessage" class="success-banner">
        {{ successMessage }}
      </div>

      <!-- Budget card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Budget</h3>
          <span class="budget-value">${{ budget.toLocaleString() }}</span>
        </div>
        <div class="slider-container">
          <input
            type="range"
            min="0"
            max="500000"
            step="1000"
            v-model.number="budget"
            class="budget-slider"
          />
          <div class="slider-labels">
            <span>$0</span>
            <span>$500,000</span>
          </div>
        </div>
        <p class="budget-summary">
          {{ recommendations.length }} item{{ recommendations.length !== 1 ? 's' : '' }} fit within budget
        </p>
      </div>

      <!-- Recommended Items card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
          <div class="summary-line">
            Selected: ${{ selectedTotal.toLocaleString() }} of ${{ budget.toLocaleString() }} budget &mdash; {{ selectedSkus.size }} item{{ selectedSkus.size !== 1 ? 's' : '' }}
          </div>
        </div>

        <div v-if="recommendations.length === 0" class="empty-state">
          No items fit within the current budget. Try increasing the budget.
        </div>
        <div v-else class="table-container">
          <table class="restocking-table">
            <thead>
              <tr>
                <th class="col-sku">SKU</th>
                <th class="col-name">Item Name</th>
                <th class="col-trend">Trend</th>
                <th class="col-qty">Qty to Order</th>
                <th class="col-cost">Unit Cost</th>
                <th class="col-total">Total Cost</th>
                <th class="col-select">Select</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.sku">
                <td class="col-sku"><code>{{ item.sku }}</code></td>
                <td class="col-name">{{ item.name }}</td>
                <td class="col-trend">
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td class="col-qty">{{ item.quantity.toLocaleString() }}</td>
                <td class="col-cost">${{ item.unit_cost.toLocaleString() }}</td>
                <td class="col-total"><strong>${{ item.total_cost.toLocaleString() }}</strong></td>
                <td class="col-select">
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(item.sku)"
                    @change="toggleSku(item.sku)"
                    class="row-checkbox"
                  />
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="card-footer">
          <button
            class="place-order-btn"
            :disabled="selectedSkus.size === 0 || submitting"
            @click="placeOrder"
          >
            <span v-if="submitting">Submitting...</span>
            <span v-else>Place Order ({{ selectedSkus.size }} item{{ selectedSkus.size !== 1 ? 's' : '' }})</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const successMessage = ref('')

    const allForecasts = ref([])
    const inventoryItems = ref([])

    const budget = ref(50000)
    const selectedSkus = ref(new Set())

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory()
        ])
        allForecasts.value = forecastsData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const candidates = computed(() => {
      return allForecasts.value
        .map(forecast => {
          const inv = inventoryItems.value.find(i => i.sku === forecast.item_sku)
          if (!inv) return null
          return {
            id: forecast.id,
            sku: forecast.item_sku,
            name: forecast.item_name,
            trend: forecast.trend,
            quantity: forecast.forecasted_demand,
            unit_cost: inv.unit_cost,
            total_cost: forecast.forecasted_demand * inv.unit_cost
          }
        })
        .filter(Boolean)
    })

    const recommendations = computed(() => {
      const TREND_PRIORITY = { increasing: 0, stable: 1, decreasing: 2 }
      const sorted = [...candidates.value].sort(
        (a, b) => (TREND_PRIORITY[a.trend] ?? 3) - (TREND_PRIORITY[b.trend] ?? 3)
      )
      let remaining = budget.value
      return sorted.map(item => {
        const fits = item.total_cost <= remaining
        if (fits) remaining -= item.total_cost
        return { ...item, recommended: fits }
      }).filter(item => item.recommended)
    })

    // Reset selection when recommendations change
    watch(recommendations, (newRecs) => {
      selectedSkus.value = new Set(newRecs.map(item => item.sku))
    })

    const selectedItems = computed(() => {
      return candidates.value.filter(item => selectedSkus.value.has(item.sku))
    })

    const selectedTotal = computed(() => {
      return selectedItems.value.reduce((sum, item) => sum + item.total_cost, 0)
    })

    const toggleSku = (sku) => {
      const next = new Set(selectedSkus.value)
      if (next.has(sku)) {
        next.delete(sku)
      } else {
        next.add(sku)
      }
      selectedSkus.value = next
    }

    const placeOrder = async () => {
      if (selectedSkus.value.size === 0) return
      submitting.value = true
      successMessage.value = ''
      try {
        const result = await api.submitRestockingOrder(selectedItems.value)
        successMessage.value = `Order ${result.order_number} submitted! Expected delivery in ${result.lead_time_days} days.`
        selectedSkus.value = new Set()
      } catch (err) {
        error.value = 'Failed to submit order: ' + err.message
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadData)

    return {
      loading,
      error,
      submitting,
      successMessage,
      budget,
      selectedSkus,
      recommendations,
      selectedItems,
      selectedTotal,
      toggleSku,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  /* inherits .main-content padding from App.vue */
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
  font-weight: 500;
}

.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.slider-container {
  margin: 1rem 0 0.5rem;
}

.budget-slider {
  width: 100%;
  height: 6px;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
}

.budget-slider::-moz-range-thumb {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 0.375rem;
  font-size: 0.75rem;
  color: #94a3b8;
}

.budget-summary {
  font-size: 0.875rem;
  color: #64748b;
  margin-top: 0.5rem;
}

.summary-line {
  font-size: 0.875rem;
  color: #64748b;
  font-weight: 500;
}

.restocking-table {
  table-layout: auto;
  width: 100%;
}

.col-sku {
  width: 120px;
}

.col-name {
  min-width: 200px;
}

.col-trend {
  width: 110px;
}

.col-qty {
  width: 120px;
}

.col-cost {
  width: 110px;
}

.col-total {
  width: 120px;
}

.col-select {
  width: 70px;
  text-align: center;
}

.row-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #2563eb;
}

.empty-state {
  padding: 3rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

.card-footer {
  display: flex;
  justify-content: flex-end;
  padding-top: 1rem;
  margin-top: 1rem;
  border-top: 1px solid #e2e8f0;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #cbd5e1;
  color: #94a3b8;
  cursor: not-allowed;
}
</style>
