<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'
import DoughnutChart from './DoughnutChart.vue'

interface Transaction {
  id: number
  text: string
  amount: number
  category: string
  date: string
}

const categories = [
  { id: 'food', name: 'Еда', color: '#e67e22' },
  { id: 'rent', name: 'Жилье', color: '#3498db' },
  { id: 'transport', name: 'Транспорт', color: '#f1c40f' },
  { id: 'entertainment', name: 'Развлечения', color: '#9b59b6' },
  { id: 'salary', name: 'Зарплата', color: '#2ecc71' },
  { id: 'other', name: 'Прочее', color: '#95a5a6' },
]

const transactions = ref<Transaction[]>([])
const text = ref('')
const amount = ref<number | null>(null)
const selectedCategory = ref('food')
const filteredPeriod = ref('all')

// График:
const categoryData = computed(() => {
  const data: Record<string, number> = {}

// расходы по категориям
  transactions.value.forEach((t) => {
    const val = Math.abs(t.amount)
    data[t.category] = (data[t.category] || 0) + val
  })

  return {
    labels: Object.keys(data).map((id) => categories.find((c) => c.id === id)?.name || id),
    values: Object.values(data),
    colors: Object.keys(data).map((id) => categories.find((c) => c.id === id)?.color || '#ccc'),
  }
})

// Логика даты
const filteredTransaction = computed(() => {
  const now = new Date()

  return transactions.value.filter((t) => {
    const [day = 0, month = 0, year = 0] = t.date.split('.').map(Number)

    const tDate = new Date(year, month - 1, day)

    if (filteredPeriod.value === 'today') {
      return tDate.toDateString() === now.toDateString()
    }
    if (filteredPeriod.value === 'month') {
      return tDate.getMonth() === now.getMonth() && tDate.getFullYear() === now.getFullYear()
    }
    return true
  })
})

// Логика баланса
const total = computed(() => filteredTransaction.value.reduce((acc, t) => acc + t.amount, 0))
const income = computed(() =>
  filteredTransaction.value.filter((t) => t.amount > 0).reduce((acc, t) => acc + t.amount, 0),
)
const expenses = computed(() =>
  filteredTransaction.value.filter((t) => t.amount < 0).reduce((acc, t) => acc + t.amount, 0),
)

//скачивание чека
function exportReceipt() {
  let receipt = `--- МОЙ КОШЕЛЕК ---\n`
  receipt += `Период: ${filteredPeriod.value.toUpperCase()}\n`
  receipt += `Дата выгрузки: ${new Date().toLocaleString()}\n`
  receipt += `-------------------\n\n`

  filteredTransaction.value.forEach((t) => {
    const sign = t.amount > 0 ? '+' : ''
    receipt += `${t.date} | ${t.text.padEnd(15)} | ${sign}${t.amount} ₽\n`
  })

  receipt += `\n-------------------\n`
  receipt += `ИТОГО БАЛАНС: ${total.value} ₽\n`
  receipt += `ДОХОДЫ:       ${income.value} ₽\n`
  receipt += `РАСХОДЫ:      ${expenses.value} ₽\n`
  receipt += `\nСПАСИБО ЗА УЧЕТ!`

  const blob = new Blob([receipt], { type: 'text/plain' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = `receipt-${filteredPeriod.value}-${Date.now()}.txt`
  link.click()
  URL.revokeObjectURL(url) // Чистим память
}

function addTransaction() {
  if (!text.value || !amount.value) return
  transactions.value.push({
    id: Date.now(),
    text: text.value,
    amount: amount.value,
    category: selectedCategory.value,
    date: new Date().toLocaleDateString(),
  })
  text.value = ''
  amount.value = null
}

function deleteTransaction(id: number) {
  transactions.value = transactions.value.filter((t) => t.id !== id)
}

onMounted(() => {
  const saved = localStorage.getItem('my-money')
  if (saved) transactions.value = JSON.parse(saved)
})

watch(transactions, (val) => localStorage.setItem('my-money', JSON.stringify(val)), { deep: true })
</script>

<template>
  <div class="container">
    <h2>Мой кошелек</h2>

    <DoughnutChart v-if="categoryData.values.length > 0" :chart-data="categoryData" />
    <div class="filter-controls">
      <button :class="{ active: filteredPeriod === 'all' }" @click="filteredPeriod = 'all'">
        Все
      </button>
      <button :class="{ active: filteredPeriod === 'today' }" @click="filteredPeriod = 'today'">
        Сегодня
      </button>
      <button :class="{ active: filteredPeriod === 'month' }" @click="filteredPeriod = 'month'">
        Месяц
      </button>
    </div>

    <div class="balance">
      <h1 :class="{ 'minus-text': total < 0 }">{{ total }} ₽</h1>
      <div class="stats">
        <span class="plus">+{{ income }}</span>
        <span class="minus">{{ expenses }}</span>
      </div>
    </div>

    <div class="form">
      <input v-model="text" placeholder="Название" />
      <input v-model.number="amount" type="number" placeholder="Суммa (- или +)" />
      <select v-model="selectedCategory">
        <option v-for="cat in categories" :key="cat.id" :value="cat.id">{{ cat.name }}</option>
      </select>
      <button @click="addTransaction">Добавить</button>
    </div>

    <ul class="list">
      <TransitionGroup name="list">
        <li v-for="t in transactions" :key="t.id" :class="t.amount > 0 ? 'plus' : 'minus'">
          {{ t.text }} <span>{{ t.amount }}₽</span>
          <button @click="deleteTransaction(t.id)">x</button>
        </li>
      </TransitionGroup>
    </ul>
    <div class="export-container">
      <button class="export-btn" @click="exportReceipt"> Скачать чек (.txt)</button>
    </div>
  </div>
</template>
<style>
.container {
  max-width: 400px;
  margin: 30px auto;
  padding: 20px;
  background: #f4f7f6;
  border-radius: 15px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h2 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 20px;
}

.balance {
  text-align: center;
  background: white;
  padding: 15px;
  border-radius: 12px;
  margin-bottom: 20px;
}

.balance h1 {
  margin: 5px 0;
  transition: color 0.3s ease;
}

.minus-text {
  color: #e74c3c !important;
}

.inc-exp-container {
  display: flex;
  justify-content: space-around;
  background: white;
  padding: 15px;
  border-radius: 12px;
  margin-bottom: 20px;
}

.money.plus {
  color: #2ecc71;
  font-weight: bold;
}
.money.minus {
  color: #e74c3c;
  font-weight: bold;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 30px;
}

input,
select {
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 16px;
  outline: none;
}

input:focus,
select:focus {
  border-color: #3498db;
}

button {
  padding: 12px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
  transition: background 0.3s;
}

button:hover {
  background-color: #2980b9;
}

.list {
  list-style-type: none;
  padding: 0;
}

.list li {
  background: white;
  display: flex;
  justify-content: center; 
  align-items: center;
  gap: 20px; 
  padding: 12px;
  margin-bottom: 10px;
  border-radius: 8px;
  position: relative;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
}

.list li.plus {
  border-left: 5px solid #2ecc71;
}
.list li.minus {
  border-left: 5px solid #e74c3c;
}

.list li button {
  position: absolute;
  right: 10px;
  padding: 2px 8px;
  background: #ff7675;
  font-size: 12px;
}
.list li span:first-child {
  flex: 1;
  text-align: right;
  padding-right: 30px;
}

.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-enter-from {
  opacity: 0;
  transform: translateX(-30px);
}

.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

.list-move {
  transition: transform 0.5s ease;
}
.filter-controls {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 20px;
}

.filter-controls button {
  padding: 5px 15px;
  font-size: 14px;
  background-color: #ecf0f1;
  color: #7f8c8d;
}

.filter-controls button.active {
  background-color: #3498db;
  color: white;
}
.export-container {
  margin-top: 20px;
  text-align: center;
}

.export-btn {
  background-color: #27ae60 !important;
  width: 100%;
}

.export-btn:hover {
  background-color: #219150 !important;
}
</style>
