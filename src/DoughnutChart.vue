<script setup lang="ts">
import { onMounted, ref, watch, onBeforeUnmount } from 'vue'
import Chart from 'chart.js/auto'

const props = defineProps<{
  chartData: {
    labels: string[]
    values: number[]
    colors: string[]
  }
}>()

const canvasRef = ref<HTMLCanvasElement | null>(null)
let chartInstance: Chart | null = null

const renderChart = () => {
  if (!canvasRef.value) return
  if (chartInstance) chartInstance.destroy()

  chartInstance = new Chart(canvasRef.value, {
    type: 'doughnut',
    data: {
      labels: props.chartData.labels,
      datasets: [
        {
          data: props.chartData.values,
          backgroundColor: props.chartData.colors,
          hoverOffset: 10,
        },
      ],
    },
    options: {
      responsive: true,
      plugins: {
        legend: { position: 'bottom' },
      },
    },
  })
}

watch(
  () => props.chartData,
  () => renderChart(),
  { deep: true },
)

onMounted(() => renderChart())

onBeforeUnmount(() => {
  if (chartInstance) chartInstance.destroy()
})
</script>

<template>
  <div class="chart-wrapper">
    <canvas ref="canvasRef"></canvas>
  </div>
</template>

<style scoped>
.chart-wrapper {
  max-width: 300px;
  margin: 0 auto 20px;
}
</style>
