<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Allocate your budget to meet forecasted demand</p>
    </div>

    <div v-if="loading" class="loading">Loading demand forecasts...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Success banner -->
      <div v-if="successOrder" class="success-banner">
        Restocking order {{ successOrder }} submitted successfully! Check the Orders tab to track delivery.
      </div>

      <!-- Submission error -->
      <div v-if="submitError" class="error">{{ submitError }}</div>

      <!-- Budget Slider Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Budget Allocation</h3>
          <span class="budget-display">{{ formatCurrency(budget) }}</span>
        </div>
        <input
          v-model.number="budget"
          type="range"
          min="10000"
          max="500000"
          step="5000"
          class="budget-slider"
          :style="{ '--progress': sliderProgress }"
        />
        <div class="budget-info">
          <span class="budget-pill remaining">Budget remaining: {{ formatCurrency(remainingBudget) }}</span>
          <span class="budget-pill">Items selected: {{ selectedSkus.size }} / {{ recommendedItems.length }}</span>
        </div>
      </div>

      <!-- Recommended Items Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
          <span class="table-subtitle">Greedy selection by highest forecasted demand within budget</span>
        </div>

        <div v-if="recommendedItems.length === 0" class="empty-state">
          No items fit within the current budget. Try increasing the budget slider.
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th class="col-check">
                  <input type="checkbox" :checked="allSelected" @change="toggleAll" />
                </th>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Forecasted Demand</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
                <th>Lead Time</th>
                <th>Trend</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendedItems" :key="item.item_sku" :class="{ 'row-deselected': !selectedSkus.has(item.item_sku) }">
                <td class="col-check">
                  <input type="checkbox" :checked="selectedSkus.has(item.item_sku)" @change="toggleItem(item.item_sku)" />
                </td>
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td>{{ formatCurrency(item.forecasted_demand * item.unit_cost) }}</td>
                <td>{{ item.lead_time_days }} days</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
              </tr>
            </tbody>
          </table>
          <div class="table-footer">
            <span class="total-label">Total Selected Value:</span>
            <span class="total-value">{{ formatCurrency(totalCost) }}</span>
          </div>
        </div>
      </div>

      <!-- Place Order Button -->
      <div class="action-row">
        <button
          class="place-order-btn"
          :disabled="recommendedItems.filter(i => selectedSkus.has(i.item_sku)).length === 0 || submitting"
          @click="placeOrder"
        >
          {{ submitting ? 'Submitting...' : 'Place Restocking Order' }}
        </button>
      </div>

      <!-- Submitted Restocking Orders history -->
      <div v-if="restockingOrders.length > 0" class="card">
        <div class="card-header">
          <h3 class="card-title">Submitted Orders ({{ restockingOrders.length }})</h3>
        </div>
        <div class="table-container">
          <table class="restocking-orders-table">
            <thead>
              <tr>
                <th class="col-order-number">Order Number</th>
                <th class="col-items">Items</th>
                <th class="col-status">Status</th>
                <th class="col-date">Order Date</th>
                <th class="col-date">Expected Delivery</th>
                <th class="col-lead">Lead Time</th>
                <th class="col-value">Total Value</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="order in restockingOrders" :key="order.id">
                <td class="col-order-number"><strong>{{ order.order_number }}</strong></td>
                <td class="col-items">
                  <details class="items-details">
                    <summary class="items-summary">{{ order.items.length }} item(s)</summary>
                    <div class="items-dropdown">
                      <div v-for="item in order.items" :key="item.sku" class="item-entry">
                        <span class="item-name">{{ item.name }}</span>
                        <span class="item-meta">Qty: {{ item.quantity }} @ {{ formatCurrency(item.unit_cost) }}</span>
                      </div>
                    </div>
                  </details>
                </td>
                <td class="col-status"><span class="badge info">{{ order.status }}</span></td>
                <td class="col-date">{{ formatOrderDate(order.order_date) }}</td>
                <td class="col-date">{{ formatOrderDate(order.expected_delivery) }}</td>
                <td class="col-lead">{{ order.lead_time_days }} days</td>
                <td class="col-value"><strong>{{ formatCurrency(order.total_value) }}</strong></td>
              </tr>
            </tbody>
          </table>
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
    const forecasts = ref([])
    const budget = ref(100000)
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const successOrder = ref(null)
    const submitError = ref(null)
    const selectedSkus = ref(new Set())
    const restockingOrders = ref([])

    // Compute slider fill progress as a CSS percentage string
    const sliderProgress = computed(() => {
      return ((budget.value - 10000) / (500000 - 10000) * 100) + '%'
    })

    // Greedy selection: sort by forecasted_demand descending, skip null unit_cost,
    // then accumulate items that fit within budget
    const recommendedItems = computed(() => {
      const eligible = forecasts.value
        .filter(item => item.unit_cost != null)
        .slice()
        .sort((a, b) => b.forecasted_demand - a.forecasted_demand)

      const selected = []
      let spent = 0

      for (const item of eligible) {
        const itemCost = item.forecasted_demand * item.unit_cost
        if (spent + itemCost <= budget.value) {
          selected.push(item)
          spent += itemCost
        }
      }

      return selected
    })

    // Sync selectedSkus whenever the recommended list changes (e.g. budget slider moves)
    watch(recommendedItems, (newItems) => {
      selectedSkus.value = new Set(newItems.map(item => item.item_sku))
    }, { immediate: true })

    const toggleItem = (sku) => {
      const next = new Set(selectedSkus.value)
      if (next.has(sku)) {
        next.delete(sku)
      } else {
        next.add(sku)
      }
      selectedSkus.value = next
    }

    const allSelected = computed(() =>
      recommendedItems.value.length > 0 &&
      recommendedItems.value.every(item => selectedSkus.value.has(item.item_sku))
    )

    const toggleAll = () => {
      if (allSelected.value) {
        selectedSkus.value = new Set()
      } else {
        selectedSkus.value = new Set(recommendedItems.value.map(i => i.item_sku))
      }
    }

    // Sum only the checked items' costs
    const totalCost = computed(() => {
      return recommendedItems.value
        .filter(item => selectedSkus.value.has(item.item_sku))
        .reduce((sum, item) => sum + item.forecasted_demand * item.unit_cost, 0)
    })

    // Budget left after selection
    const remainingBudget = computed(() => budget.value - totalCost.value)

    const formatCurrency = (value) => {
      return value.toLocaleString('en-US', { style: 'currency', currency: 'USD' })
    }

    const formatOrderDate = (dateString) => {
      return new Date(dateString).toLocaleDateString('en-US', {
        year: 'numeric', month: 'short', day: 'numeric'
      })
    }

    const loadForecasts = async () => {
      try {
        loading.value = true
        error.value = null
        forecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const loadRestockingOrders = async () => {
      try {
        restockingOrders.value = await api.getRestockingOrders()
      } catch (err) {
        console.error('Failed to load restocking orders:', err)
      }
    }

    const placeOrder = async () => {
      const checkedItems = recommendedItems.value.filter(item => selectedSkus.value.has(item.item_sku))
      if (checkedItems.length === 0) return

      submitting.value = true
      submitError.value = null
      successOrder.value = null

      const items = checkedItems.map(item => ({
        sku: item.item_sku,
        name: item.item_name,
        quantity: item.forecasted_demand,
        unit_cost: item.unit_cost
      }))

      try {
        const response = await api.submitRestockingOrder(items)
        successOrder.value = response.order_number

        // Refresh the submitted orders list
        await loadRestockingOrders()

        // Clear success banner after 5 seconds
        setTimeout(() => {
          successOrder.value = null
        }, 5000)
      } catch (err) {
        submitError.value = 'Failed to submit restocking order: ' + err.message
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => {
      loadForecasts()
      loadRestockingOrders()
    })

    return {
      forecasts,
      budget,
      loading,
      error,
      submitting,
      successOrder,
      submitError,
      sliderProgress,
      recommendedItems,
      totalCost,
      remainingBudget,
      formatCurrency,
      formatOrderDate,
      placeOrder,
      selectedSkus,
      toggleItem,
      allSelected,
      toggleAll,
      restockingOrders
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  -webkit-appearance: none;
  height: 6px;
  border-radius: 3px;
  background: linear-gradient(to right, #2563eb var(--progress), #e2e8f0 var(--progress));
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-info {
  display: flex;
  gap: 1rem;
  margin-top: 0.75rem;
}

.budget-pill {
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  border-radius: 20px;
  padding: 0.25rem 0.875rem;
  font-size: 0.813rem;
  color: #475569;
  font-weight: 500;
}

.budget-pill.remaining {
  background: #eff6ff;
  border-color: #bfdbfe;
  color: #1d40af;
}

.table-subtitle {
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 400;
}

.empty-state {
  text-align: center;
  padding: 2.5rem;
  color: #64748b;
  font-size: 0.938rem;
}

.table-footer {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem;
  border-top: 2px solid #e2e8f0;
  margin-top: 0.25rem;
}

.total-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.total-value {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
}

.action-row {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 1.5rem;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.place-order-btn:not(:disabled):hover {
  background: #1d4ed8;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
}

.col-check {
  width: 44px;
  text-align: center;
}

.col-check input[type="checkbox"] {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #2563eb;
}

.row-deselected td {
  opacity: 0.4;
}

.restocking-orders-table {
  table-layout: fixed;
  width: 100%;
}
.col-order-number { width: 150px; }
.col-items { width: 160px; }
.col-status { width: 110px; }
.col-date { width: 140px; }
.col-lead { width: 100px; }
.col-value { width: 130px; }

.items-details { position: relative; }
.items-summary {
  cursor: pointer;
  color: #3b82f6;
  font-weight: 500;
  list-style: none;
  user-select: none;
  display: inline-block;
}
.items-summary::-webkit-details-marker { display: none; }
.items-summary::before {
  content: '▶';
  display: inline-block;
  margin-right: 0.375rem;
  font-size: 0.75rem;
  transition: transform 0.2s;
}
.items-details[open] .items-summary::before { transform: rotate(90deg); }
.items-summary:hover { color: #2563eb; text-decoration: underline; }
.items-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  margin-top: 0.5rem;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
  padding: 0.75rem;
  z-index: 10;
  min-width: 280px;
}
.item-entry {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  padding: 0.5rem;
  border-bottom: 1px solid #f1f5f9;
}
.item-entry:last-child { border-bottom: none; }
.item-name { font-size: 0.875rem; font-weight: 500; color: #0f172a; }
.item-meta { font-size: 0.813rem; color: #64748b; }
</style>
