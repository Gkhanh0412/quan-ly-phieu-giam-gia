<template>
  <div class="container-fluid p-0 d-flex min-vh-100 bg-light">
    <aside
      class="sidebar bg-white border-end d-flex flex-column position-fixed h-100"
      style="width: 280px; z-index: 1000"
    >
      <div class="p-4 text-center">
        <img src="@/assets/1.png" alt="Logo" class="img-fluid" style="max-height: 80px" />
      </div>

      <nav class="nav flex-column px-3 gap-1 overflow-y-auto flex-grow-1">
        <a
          class="nav-link d-flex align-items-center text-secondary py-3 px-3 rounded-3 mb-1 fw-medium"
          href="#"
        >
          <span class="material-icons me-3">grid_view</span> Tổng quan
        </a>

        <div class="mb-1">
          <div
            class="nav-link d-flex align-items-center justify-content-between py-3 px-3 rounded-3 text-secondary fw-medium cursor-pointer"
          >
            <div class="d-flex align-items-center">
              <span class="material-icons me-3">inventory_2</span> Quản Lý Sản Phẩm
            </div>
            <span class="material-icons fs-6">expand_more</span>
          </div>
        </div>

        <a
          class="nav-link d-flex align-items-center text-secondary py-3 px-3 rounded-3 mb-1 fw-medium"
          href="#"
        >
          <span class="material-icons me-3">shopping_bag</span> Quản Lý Hóa Đơn
        </a>

        <a
          class="nav-link d-flex align-items-center text-secondary py-3 px-3 rounded-3 mb-1 fw-medium"
          href="#"
        >
          <span class="material-icons me-3">shopping_cart</span> Bán Hàng Tại Quầy
        </a>

        <div class="mb-1">
          <div
            class="nav-link d-flex align-items-center justify-content-between py-3 px-3 rounded-3 text-secondary fw-medium cursor-pointer"
          >
            <div class="d-flex align-items-center">
              <span class="material-icons me-3">group</span> Quản Lý Tài Khoản
            </div>
            <span class="material-icons fs-6">expand_more</span>
          </div>
        </div>

        <div class="mb-1">
          <div
            class="sidebar-active-custom d-flex align-items-center justify-content-between py-3 px-3 rounded-3 fw-bold cursor-pointer"
          >
            <div class="d-flex align-items-center">
              <span class="material-icons me-3 text-orange-red">local_offer</span> Quản Lý Giảm Giá
            </div>
            <span class="material-icons fs-6 text-orange-red">expand_more</span>
          </div>
          <div class="mt-2 d-flex flex-column gap-1">
            <a class="nav-link py-2 px-3 ms-4 rounded-3 fw-bold sub-item-active" href="#"
              >Phiếu giảm giá</a
            >
            <a class="nav-link py-2 px-3 ms-4 rounded-3 text-secondary fw-medium" href="#"
              >Đợt giảm giá</a
            >
          </div>
        </div>
      </nav>
    </aside>

    <main class="flex-grow-1" style="margin-left: 280px">
      <header class="navbar bg-white border-bottom px-4 sticky-top shadow-sm" style="height: 64px">
        <div class="container-fluid justify-content-end gap-3">
          <span class="material-icons text-secondary cursor-pointer">dark_mode</span>
          <div class="d-flex align-items-center gap-2 cursor-pointer border-start ps-3">
            <span class="material-icons text-secondary">account_circle</span>
            <span class="material-icons small text-secondary">expand_more</span>
          </div>
        </div>
      </header>

      <div class="p-4">
        <div v-if="viewMode === 'list'">
          <h2 class="h5 fw-bold mb-4 text-uppercase">Phiếu giảm giá</h2>

          <section class="card border-0 shadow-sm rounded-4 p-4 mb-4">
            <h3 class="h6 fw-bold mb-3">Bộ lọc</h3>
            <div class="row g-3">
              <div class="col-md-4">
                <label class="form-label small fw-bold">Tìm kiếm</label>
                <input
                  v-model="filters.keyword"
                  type="text"
                  class="form-control bg-light border-0"
                  placeholder="Tìm theo tên hoặc mã"
                />
              </div>
              <div class="col-md-4">
                <label class="form-label small fw-bold">Ngày bắt đầu</label>
                <input
                  v-model="filters.startDate"
                  type="date"
                  class="form-control bg-light border-0"
                />
              </div>
              <div class="col-md-4">
                <label class="form-label small fw-bold">Ngày kết thúc</label>
                <input
                  v-model="filters.endDate"
                  type="date"
                  class="form-control bg-light border-0"
                />
              </div>
              <div class="col-md-3 mt-3">
                <select v-model="filters.status" class="form-select bg-light border-0">
                  <option value="">Tất cả trạng thái</option>
                  <option value="Đang hoạt động">Đang hoạt động</option>
                  <option value="Chưa bắt đầu">Chưa bắt đầu</option>
                  <option value="Đã kết thúc">Đã kết thúc</option>
                </select>
              </div>
              <div class="col-md-9 mt-3 d-flex justify-content-end">
                <button
                  @click="resetFilters"
                  class="btn btn-outline-secondary px-4 rounded-pill small fw-bold"
                >
                  Làm mới bộ lọc
                </button>
              </div>
            </div>
          </section>

          <section class="card border-0 shadow-sm rounded-4 p-4">
            <div class="d-flex justify-content-between align-items-center mb-4">
              <h3 class="h6 fw-bold m-0">Danh sách phiếu giảm giá</h3>
              <button @click="openAddForm" class="btn btn-dark p-2 rounded-3">
                <span class="material-icons">add</span>
              </button>
            </div>
            <div class="table-responsive">
              <table class="table align-middle small">
                <thead>
                  <tr class="text-secondary border-bottom">
                    <th>STT</th>
                    <th>Mã</th>
                    <th>Tên</th>
                    <th>Loại</th>
                    <th>Số lượng</th>
                    <th>Bắt đầu</th>
                    <th>Kết thúc</th>
                    <th>Trạng thái</th>
                    <th class="text-center">Hành động</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(p, i) in filteredVouchers" :key="p.id">
                    <td>{{ i + 1 }}</td>
                    <td class="text-primary fw-bold">{{ p.maPhieuGiamGia }}</td>
                    <td>{{ p.tenPhieuGiamGia }}</td>
                    <td>
                      <span class="badge bg-light text-dark border">{{
                        p.loaiPhieuGiamGia ? 'Cá nhân' : 'Công khai'
                      }}</span>
                    </td>
                    <td>{{ p.soLuongSuDung }}</td>
                    <td>{{ formatDate(p.ngayBatDau) }}</td>
                    <td>{{ formatDate(p.ngayKetThuc) }}</td>
                    <td>
                      <span class="badge rounded-pill px-3 py-2" :class="getStatusClass(p)">{{
                        getStatusText(p)
                      }}</span>
                    </td>
                    <td class="text-center">
                      <button @click="viewDetail(p)" class="btn btn-sm btn-link p-0 text-secondary">
                        <span class="material-icons">visibility</span>
                      </button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </section>
        </div>

        <div v-else>
          <div class="d-flex align-items-center gap-2 mb-4">
            <button @click="viewMode = 'list'" class="btn btn-link p-0 text-dark">
              <span class="material-icons">arrow_back</span>
            </button>
            <h2 class="h5 fw-bold m-0 text-uppercase">
              {{
                isLocked
                  ? 'Chi tiết phiếu (Đã kết thúc)'
                  : voucherForm.id
                    ? 'Chi tiết phiếu giảm giá'
                    : 'Thêm phiếu giảm giá'
              }}
            </h2>
          </div>

          <div class="row g-4">
            <div :class="voucherForm.loaiPhieuGiamGia ? 'col-lg-7' : 'col-lg-12'">
              <div class="card border-0 shadow-sm rounded-4 p-4" :class="{ 'bg-light': isLocked }">
                <div class="row g-3">
                  <div class="col-12">
                    <label class="form-label fw-bold">Tên giảm giá</label>
                    <input
                      v-model="voucherForm.tenPhieuGiamGia"
                      :disabled="isLocked"
                      type="text"
                      class="form-control rounded-3"
                    />
                  </div>

                  <div class="col-md-6">
                    <label class="form-label fw-bold">Hình thức giảm</label>
                    <div class="d-flex gap-4 pt-1">
                      <label
                        ><input
                          type="radio"
                          v-model="voucherForm.hinhThucGiam"
                          :value="false"
                          :disabled="isLocked"
                        />
                        VNĐ</label
                      >
                      <label
                        ><input
                          type="radio"
                          v-model="voucherForm.hinhThucGiam"
                          :value="true"
                          :disabled="isLocked"
                        />
                        %</label
                      >
                    </div>
                  </div>
                  <div class="col-md-6">
                    <label class="form-label fw-bold">Giá trị giảm</label>
                    <input
                      v-model="voucherForm.soTienGiamToiDa"
                      :disabled="isLocked"
                      type="number"
                      class="form-control rounded-3"
                    />
                  </div>

                  <div class="col-md-6">
                    <label class="form-label fw-bold">Số lượng sử dụng</label>
                    <input
                      v-model="voucherForm.soLuongSuDung"
                      :disabled="isLocked"
                      type="number"
                      class="form-control rounded-3"
                    />
                  </div>
                  <div class="col-md-6">
                    <label class="form-label fw-bold">Hóa đơn tối thiểu</label>
                    <input
                      v-model="voucherForm.hoaDonToiThieu"
                      :disabled="isLocked"
                      type="number"
                      class="form-control rounded-3"
                    />
                  </div>
                  <div class="col-md-6">
                    <label class="form-label fw-bold">Ngày bắt đầu</label>
                    <input
                      v-model="voucherForm.ngayBatDau"
                      :disabled="isLocked"
                      type="date"
                      class="form-control rounded-3"
                    />
                  </div>
                  <div class="col-md-6">
                    <label class="form-label fw-bold">Ngày kết thúc</label>
                    <input
                      v-model="voucherForm.ngayKetThuc"
                      :disabled="isLocked"
                      type="date"
                      class="form-control rounded-3"
                    />
                  </div>

                  <div class="col-md-6">
                    <label class="form-label fw-bold">Loại phiếu</label>
                    <div class="d-flex gap-4 pt-1">
                      <label
                        ><input
                          type="radio"
                          v-model="voucherForm.loaiPhieuGiamGia"
                          :value="false"
                          :disabled="isLocked"
                        />
                        Công khai</label
                      >
                      <label
                        ><input
                          type="radio"
                          v-model="voucherForm.loaiPhieuGiamGia"
                          :value="true"
                          :disabled="isLocked"
                        />
                        Cá nhân</label
                      >
                    </div>
                  </div>

                  <div class="col-md-6" v-if="voucherForm.id">
                    <label class="form-label fw-bold">Trạng thái</label>
                    <div class="pt-1">
                      <span
                        class="badge rounded-pill px-3 py-2"
                        :class="getStatusClass(voucherForm)"
                      >
                        {{ getStatusText(voucherForm) }}
                      </span>
                    </div>
                  </div>
                </div>

                <div class="mt-5 d-flex justify-content-between align-items-center border-top pt-4">
                  <div>
                    <button
                      v-if="voucherForm.id"
                      @click="handleDelete(voucherForm.id)"
                      class="btn btn-outline-danger px-4 rounded-3 d-flex align-items-center gap-2"
                    >
                      <span class="material-icons fs-5">delete_outline</span> Xóa phiếu
                    </button>
                  </div>
                  <div class="d-flex gap-2">
                    <button @click="viewMode = 'list'" class="btn btn-outline-dark px-4 rounded-3">
                      Quay lại
                    </button>
                    <button
                      v-if="!isLocked"
                      @click="handleSave"
                      class="btn btn-primary px-4 rounded-3 shadow"
                    >
                      {{ voucherForm.id ? 'Cập nhật' : 'Thêm phiếu' }}
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <div v-if="voucherForm.loaiPhieuGiamGia" class="col-lg-5">
              <div class="card border-0 shadow-sm rounded-4 p-4 h-100">
                <h3 class="h6 fw-bold mb-3">Chọn khách hàng</h3>
                <input
                  v-if="!isLocked"
                  v-model="searchCustomer"
                  type="text"
                  class="form-control mb-3 bg-light border-0"
                  placeholder="Tìm kiếm khách hàng..."
                />
                <div class="table-responsive" style="max-height: 500px">
                  <table class="table align-middle small">
                    <thead class="bg-light sticky-top">
                      <tr>
                        <th v-if="!isLocked">
                          <input type="checkbox" @change="toggleAll" :checked="isAllSelected" />
                        </th>
                        <th>Họ tên</th>
                        <th>SĐT</th>
                      </tr>
                    </thead>
                    <tbody>
                      <tr v-for="c in filteredCustomers" :key="c.id">
                        <td v-if="!isLocked">
                          <input type="checkbox" v-model="selectedCustomerIds" :value="c.id" />
                        </td>
                        <td>{{ c.tenKhachHang }}</td>
                        <td>{{ c.soDienThoai }}</td>
                      </tr>
                    </tbody>
                  </table>
                </div>
                <div class="mt-2 small text-secondary">
                  Đã chọn: {{ selectedCustomerIds.length }} khách hàng
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, nextTick, watch } from 'vue'
import axios from 'axios'

const viewMode = ref('list')
const danhSachPhieu = ref([])
const customers = ref([])
const selectedCustomerIds = ref([])
const searchCustomer = ref('')
const isLocked = ref(false)
const filters = ref({ keyword: '', startDate: '', endDate: '', status: '' })

const voucherForm = ref({
  id: null,
  tenPhieuGiamGia: '',
  loaiPhieuGiamGia: false,
  hinhThucGiam: false,
  soTienGiamToiDa: 0,
  hoaDonToiThieu: 0,
  soLuongSuDung: 0,
  ngayBatDau: '',
  ngayKetThuc: '',
  trangThai: 1,
})

const calculateStatusValue = (startDate, endDate) => {
  if (!startDate || !endDate) return 2
  const now = new Date().setHours(0, 0, 0, 0)
  const start = new Date(startDate).setHours(0, 0, 0, 0)
  const end = new Date(endDate).setHours(0, 0, 0, 0)

  if (now < start) return 2
  if (now > end) return 0
  return 1
}

watch(
  () => [voucherForm.value.ngayBatDau, voucherForm.value.ngayKetThuc],
  ([newStart, newEnd]) => {
    if (newStart && newEnd) {
      const newStatus = calculateStatusValue(newStart, newEnd)
      voucherForm.value.trangThai = newStatus
      isLocked.value = newStatus === 0
    }
  },
)

const getStatusText = (p) => {
  const status = calculateStatusValue(p.ngayBatDau, p.ngayKetThuc)
  if (status === 1) return 'Đang hoạt động'
  if (status === 2) return 'Chưa bắt đầu'
  return 'Đã kết thúc'
}

const getStatusClass = (p) => {
  const s = getStatusText(p)
  return s === 'Đang hoạt động'
    ? 'bg-success'
    : s === 'Chưa bắt đầu'
      ? 'bg-warning text-dark'
      : 'bg-secondary'
}

const fetchData = async () => {
  try {
    const [pRes, cRes] = await Promise.all([
      axios.get('http://localhost:8080/api/admin/phieu-giam-gia'),
      axios.get('http://localhost:8080/api/admin/khach-hang'),
    ])
    danhSachPhieu.value = pRes.data
    customers.value = cRes.data
  } catch (e) {
    console.error(e)
  }
}

const openAddForm = () => {
  const today = new Date().toISOString().split('T')[0]
  voucherForm.value = {
    id: null,
    tenPhieuGiamGia: '',
    loaiPhieuGiamGia: false,
    hinhThucGiam: false,
    soTienGiamToiDa: 0,
    hoaDonToiThieu: 0,
    soLuongSuDung: 0,
    ngayBatDau: today,
    ngayKetThuc: '',
    trangThai: 2,
  }
  selectedCustomerIds.value = []
  isLocked.value = false
  viewMode.value = 'add'
}

const viewDetail = async (p) => {
  selectedCustomerIds.value = []
  searchCustomer.value = ''
  const actualStatus = calculateStatusValue(p.ngayBatDau, p.ngayKetThuc)
  voucherForm.value = { ...p, trangThai: actualStatus }
  isLocked.value = actualStatus === 0

  if (p.loaiPhieuGiamGia === true) {
    try {
      const res = await axios.get(`http://localhost:8080/api/admin/phieu-giam-gia-ca-nhan`)
      selectedCustomerIds.value = res.data
        .filter((item) => Number(item.idPhieuGiamGia) === Number(p.id))
        .map((i) => i.idKhachHang)
    } catch (e) {
      console.error(e)
    }
  }
  await nextTick()
  viewMode.value = 'detail'
}

const handleSave = async () => {
  const start = new Date(voucherForm.value.ngayBatDau)
  const end = new Date(voucherForm.value.ngayKetThuc)
  if (end < start) {
    alert('Lỗi: Ngày kết thúc không thể nhỏ hơn ngày bắt đầu!')
    return
  }
  voucherForm.value.trangThai = calculateStatusValue(
    voucherForm.value.ngayBatDau,
    voucherForm.value.ngayKetThuc,
  )
  try {
    const payload = {
      ...voucherForm.value,
      idKhachHangs: voucherForm.value.loaiPhieuGiamGia ? selectedCustomerIds.value : [],
    }
    if (voucherForm.value.id) {
      await axios.put(
        `http://localhost:8080/api/admin/phieu-giam-gia/${voucherForm.value.id}`,
        payload,
      )
    } else {
      await axios.post('http://localhost:8080/api/admin/phieu-giam-gia', payload)
    }
    alert('Lưu thành công!')
    viewMode.value = 'list'
    fetchData()
  } catch (e) {
    console.error(e)
    alert('Thao tác thất bại.')
  }
}

const handleDelete = async (id) => {
  if (confirm('Xóa phiếu giảm giá này?')) {
    await axios.delete(`http://localhost:8080/api/admin/phieu-giam-gia/${id}`)
    viewMode.value = 'list'
    fetchData()
  }
}

const formatDate = (d) => (d ? new Date(d).toLocaleDateString('vi-VN') : '---')
const resetFilters = () => (filters.value = { keyword: '', startDate: '', endDate: '', status: '' })

const filteredVouchers = computed(() => {
  return danhSachPhieu.value.filter((p) => {
    const matchesKey =
      !filters.value.keyword ||
      p.maPhieuGiamGia.toLowerCase().includes(filters.value.keyword.toLowerCase()) ||
      p.tenPhieuGiamGia.toLowerCase().includes(filters.value.keyword.toLowerCase())
    const matchesStatus = !filters.value.status || getStatusText(p) === filters.value.status
    const dStart = filters.value.startDate
      ? new Date(filters.value.startDate).setHours(0, 0, 0, 0)
      : null
    const dEnd = filters.value.endDate ? new Date(filters.value.endDate).setHours(0, 0, 0, 0) : null
    const matchesDate =
      (!dStart || new Date(p.ngayBatDau).setHours(0, 0, 0, 0) >= dStart) &&
      (!dEnd || new Date(p.ngayKetThuc).setHours(0, 0, 0, 0) <= dEnd)
    return matchesKey && matchesStatus && matchesDate
  })
})

const filteredCustomers = computed(() => {
  if (isLocked.value) return customers.value.filter((c) => selectedCustomerIds.value.includes(c.id))
  return customers.value.filter(
    (c) =>
      c.tenKhachHang.toLowerCase().includes(searchCustomer.value.toLowerCase()) ||
      c.soDienThoai.includes(searchCustomer.value),
  )
})

const isAllSelected = computed(
  () =>
    filteredCustomers.value.length > 0 &&
    filteredCustomers.value.every((c) => selectedCustomerIds.value.includes(c.id)),
)
const toggleAll = () => {
  if (isAllSelected.value) selectedCustomerIds.value = []
  else selectedCustomerIds.value = filteredCustomers.value.map((c) => c.id)
}

onMounted(fetchData)
</script>

<style scoped>
.sidebar-active-custom {
  background-color: #fff0f0 !important;
  color: #ff4d4f !important;
  border-radius: 8px;
}
.sub-item-active {
  background-color: #ffe5e5 !important;
  color: #ff4d4f !important;
  border-radius: 8px;
}
.nav-link:hover {
  background-color: #f8f9fa;
  color: #ff4d4f !important;
}
.text-orange-red {
  color: #ff4d4f !important;
}
.nav-link {
  transition: all 0.3s ease;
}
.cursor-pointer {
  cursor: pointer;
}
</style>
