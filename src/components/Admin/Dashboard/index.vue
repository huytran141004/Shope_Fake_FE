<template>
  <div class="container-fluid py-3 bg-light min-vh-100">
    <!-- Thanh bộ lọc nhanh (mock UI) -->
    <div class="row g-2 align-items-center mb-3">
      <div class="col">
        <div class="d-flex align-items-center">
          <i class="bi bi-speedometer2 text-primary me-2"></i>
          <h5 class="mb-0">Tổng quan</h5>
        </div>
      </div>
      <div class="col-auto ms-auto">
        <button class="btn btn-sm btn-primary" @click="loadData" :disabled="isLoading">
          <i class="bi bi-arrow-clockwise me-1" :class="{ 'fa-spin': isLoading }"></i>
          {{ isLoading ? 'Đang tải...' : 'Làm mới' }}
        </button>
      </div>
    </div>

    <!-- KPI Cards -->
    <div class="row g-3 mb-3">
      <div class="col-12 col-md-6 col-xl-3">
        <div class="card shadow-sm border-0 h-100 border-top border-3 border-warning">
          <div class="card-body">
            <div class="d-flex justify-content-between align-items-start">
              <div>
                <div class="text-muted small">Số lượng quán ăn</div>
                <div class="display-6 fw-bold">{{ formatNumber(tongQuan.tong_quan_an) }}</div>
              </div>
              <span class="badge bg-warning-subtle text-warning rounded-circle d-inline-flex align-items-center justify-content-center" style="width: 42px; height: 42px;"><i class="bi bi-shop"></i></span>
            </div>
          </div>
        </div>
      </div>
      <div class="col-12 col-md-6 col-xl-3">
        <div class="card shadow-sm border-0 h-100 border-top border-3 border-info">
          <div class="card-body">
            <div class="d-flex justify-content-between align-items-start">
              <div>
                <div class="text-muted small">Số lượng món ăn</div>
                <div class="display-6 fw-bold">{{ formatNumber(tongQuan.tong_mon_an) }}</div>
              </div>
              <span class="badge bg-info-subtle text-info rounded-circle d-inline-flex align-items-center justify-content-center" style="width: 42px; height: 42px;"><i class="bi bi-egg-fried"></i></span>
            </div>
          </div>
        </div>
      </div>
      <div class="col-12 col-md-6 col-xl-3">
        <div class="card shadow-sm border-0 h-100 border-top border-3 border-success">
          <div class="card-body">
            <div class="d-flex justify-content-between align-items-start">
              <div>
                <div class="text-muted small">Giá trị bán được</div>
                <div class="h2 fw-bold">{{ formatVND(tongQuan.tong_doanh_thu) }}</div>
              </div>
              <span class="badge bg-success-subtle text-success rounded-circle d-inline-flex align-items-center justify-content-center" style="width: 42px; height: 42px;"><i class="bi bi-cash-coin"></i></span>
            </div>
          </div>
        </div>
      </div>
      <div class="col-12 col-md-6 col-xl-3">
        <div class="card shadow-sm border-0 h-100 border-top border-3 border-primary">
          <div class="card-body">
            <div class="d-flex justify-content-between align-items-start">
              <div>
                <div class="text-muted small">Đơn hàng (tổng)</div>
                <div class="display-6 fw-bold">{{ formatNumber(tongQuan.tong_don_hang) }}</div>
              </div>
              <span class="badge bg-primary-subtle text-primary rounded-circle d-inline-flex align-items-center justify-content-center" style="width: 42px; height: 42px;"><i class="bi bi-bag-check"></i></span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Hàng 2: Thống kê đơn hàng & danh sách gần đây -->
    <div class="row g-3 mb-3">
      <!-- Khối thống kê đơn hàng theo trạng thái -->
      <div class="col-12 col-xl-8">
        <div class="card shadow-sm border-0 h-100">
          <div class="card-header bg-white border-0">
            <div class="d-flex align-items-center justify-content-between">
              <h6 class="mb-0">Thống kê đơn hàng</h6>
            </div>
          </div>
          <div class="card-body">
            <div class="row g-3">
              <div class="col-12 col-md-4" v-for="b in orderSummary" :key="b.key">
                <div class="border rounded-3 p-3 h-100">
                  <div class="d-flex align-items-center justify-content-between mb-1">
                    <div class="fw-bold">{{ b.title }}</div>
                    <span class="badge" :class="'bg-' + b.color + '-subtle text-' + b.color">{{ b.percent }}%</span>
                  </div>
                  <div class="d-flex align-items-end justify-content-between mb-2">
                    <div class="display-6 fw-bold mb-0">{{ formatNumber(b.count) }}</div>
                    <span class="small text-muted">đơn</span>
                  </div>
                  <div class="progress" style="height: 6px;">
                    <div class="progress-bar" :class="'bg-' + b.color" role="progressbar" :style="{ width: b.percent + '%' }"></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <!-- Khối đơn gần đây (dùng tạm donHangTheoTrangThai liệt kê) -->
      <div class="col-12 col-xl-4">
        <div class="card shadow-sm border-0 h-100">
          <div class="card-header bg-white border-0 d-flex justify-content-between align-items-center">
            <h6 class="mb-0">Tổng tiền theo trạng thái</h6>
          </div>
          <div class="card-body p-0">
            <ul class="list-group list-group-flush">
              <li class="list-group-item" v-for="s in listTrangThaiWithPercent" :key="s.trang_thai">
                <div class="d-flex justify-content-between align-items-center mb-1">
                  <div>
                    <span class="badge me-2" :class="'bg-' + s.color + '-subtle text-' + s.color">{{ s.ten_trang_thai }}</span>
                    <small class="text-muted">{{ formatNumber(s.so_luong) }} đơn</small>
                  </div>
                  <div class="fw-bold">{{ formatVND(s.tong_tien) }}</div>
                </div>
                <div class="progress" style="height: 5px;">
                  <div class="progress-bar" :class="'bg-' + s.color" role="progressbar" :style="{ width: s.percentAmount + '%' }"></div>
                </div>
              </li>
              <li class="list-group-item text-center text-muted" v-if="!(listTrangThaiWithPercent && listTrangThaiWithPercent.length)">Không có dữ liệu</li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <!-- Hàng 3: Bảng và biểu đồ -->
    <div class="row g-3">
      <div class="col-12 col-xl-6">
        <div class="card shadow-sm border-0 h-100">
          <div class="card-header bg-white border-0 d-flex justify-content-between align-items-center">
            <h6 class="mb-0">Giá trị đơn hàng theo trạng thái</h6>
            <span class="badge bg-light text-muted">VNĐ</span>
          </div>
          <div class="card-body" style="height: 320px;">
            <canvas ref="statusValueLineChart"></canvas>
          </div>
        </div>
      </div>
      <div class="col-12 col-xl-6">
        <div class="card shadow-sm border-0 h-100">
          <div class="card-header bg-white border-0 d-flex justify-content-between align-items-center">
            <h6 class="mb-0">Doanh thu theo tháng</h6>
          </div>
          <div class="card-body" style="height: 320px;">
            <canvas ref="revenueChart"></canvas>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script>
import axios from 'axios'
import { Chart, registerables } from 'chart.js'
import { ref, reactive, computed, onMounted, toRefs } from 'vue'
Chart.register(...registerables)

export default {
  name: 'AdminDashboard',
  setup() {
    const revenueChart = ref(null)
    const revenueChartInstance = ref(null)
    const statusValueLineChart = ref(null)
    const statusValueLineChartInstance = ref(null)

    const state = reactive({
      tongQuan: {
        tong_quan_an: 0,
        tong_mon_an: 0,
        tong_khach_hang: 0,
        tong_don_hang: 0,
        tong_doanh_thu: 0,
      },
      donHangTheoTrangThai: [],
      doanhThuTheoThang: [],
    })

    const isLoading = ref(false)

    const totalOrders = computed(() => state.donHangTheoTrangThai.reduce((a,b)=>a + (b.so_luong||0), 0))
    const totalAmount = computed(() => state.donHangTheoTrangThai.reduce((a,b)=>a + (b.tong_tien||0), 0))

    const mapColor = (status) => {
      switch (status) {
        case 2: return 'primary' // đã xác nhận
        case 3: return 'warning' // đang giao
        case 4: return 'success' // đã giao
        case 5: return 'danger'  // đã hủy
        default: return 'secondary'
      }
    }

    const orderSummary = computed(() => {
      const items = [2,3,4].map(st => {
        const rec = state.donHangTheoTrangThai.find(x => x.trang_thai === st) || {}
        const count = rec.so_luong || 0
        const percent = totalOrders.value ? Math.round(count * 100 / totalOrders.value) : 0
        return {
          key: st,
          title: st === 2 ? 'Đã xác nhận' : st === 3 ? 'Đang giao hàng' : 'Đã giao hàng',
          count, percent,
          color: mapColor(st),
        }
      })
      return items
    })

    const listTrangThaiWithPercent = computed(() => {
      return (state.donHangTheoTrangThai || []).map(s => {
        const percentAmount = totalAmount.value ? Math.round((s.tong_tien||0) * 100 / totalAmount.value) : 0
        return {
          ...s,
          color: mapColor(s.trang_thai),
          percentAmount,
        }
      })
    })

    const formatVND = (n) => new Intl.NumberFormat('vi-VN', { style:'currency', currency:'VND' }).format(n||0)
    const formatNumber = (n) => new Intl.NumberFormat('vi-VN').format(n||0)

    const drawRevenueChart = () => {
      if (!revenueChart.value) return
      const ctx = revenueChart.value.getContext('2d')
      if (revenueChartInstance.value) revenueChartInstance.value.destroy()
      revenueChartInstance.value = new Chart(ctx, {
        type: 'bar',
        data: {
          labels: state.doanhThuTheoThang.map(i=>i.ten_thang),
          datasets: [{
            label: 'Doanh thu (VNĐ)',
            data: state.doanhThuTheoThang.map(i=>i.doanh_thu),
            backgroundColor: 'rgba(13,110,253,.25)',
            borderColor: '#0d6efd',
            borderWidth: 1,
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { display: false } },
          scales: { y: { beginAtZero: true, ticks: { callback: (v)=>formatVND(v) } } }
        }
      })
    }

    const drawStatusValueLineChart = () => {
      if (!statusValueLineChart.value) return
      const ctx = statusValueLineChart.value.getContext('2d')
      if (statusValueLineChartInstance.value) statusValueLineChartInstance.value.destroy()

      const labels = (state.donHangTheoTrangThai || []).map(s => s.ten_trang_thai)
      const data = (state.donHangTheoTrangThai || []).map(s => s.tong_tien || 0)

      statusValueLineChartInstance.value = new Chart(ctx, {
        type: 'line',
        data: {
          labels,
          datasets: [{
            label: 'Tổng tiền (VNĐ)',
            data,
            borderColor: '#0d6efd',
            backgroundColor: 'rgba(13,110,253,.15)',
            tension: 0.3,
            pointRadius: 3,
            fill: false,
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { display: false }, tooltip: { callbacks: { label: (ctx) => `${ctx.dataset.label}: ${formatVND(ctx.raw)}` } } },
          scales: {
            y: { beginAtZero: true, ticks: { callback: (v) => formatVND(v) } },
          }
        }
      })
    }

    const loadData = async () => {
      if (isLoading.value) return
      isLoading.value = true
      try {
        const res = await axios.get(`http://127.0.0.1:8000/api/admin/thong-ke/dashboard`, {
          headers: { Authorization: 'Bearer ' + localStorage.getItem('nhan_vien_login') }
        })
        if (res.data?.status) {
          if (res.data.data.tong_quan) Object.assign(state.tongQuan, res.data.data.tong_quan)
          state.donHangTheoTrangThai = Array.isArray(res.data.data.don_hang_theo_trang_thai) ? res.data.data.don_hang_theo_trang_thai : []
          state.doanhThuTheoThang = Array.isArray(res.data.data.doanh_thu_theo_thang) ? res.data.data.doanh_thu_theo_thang : []
          drawRevenueChart()
          drawStatusValueLineChart()
        }
      } finally { isLoading.value = false }
    }

    onMounted(loadData)

    return {
      revenueChart,
      statusValueLineChart,
      ...toRefs(state),
      orderSummary, totalOrders, totalAmount,
      listTrangThaiWithPercent,
      formatVND, formatNumber, loadData, isLoading,
    }
  }
}
</script>
<style>
</style>