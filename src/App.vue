<template>
  <div class="container-fluid p-0 d-flex min-vh-100 bg-light-subtle">
    <aside class="sidebar bg-white border-end d-flex flex-column position-fixed h-100" style="width: 280px; z-index: 1000;">
      <div class="p-4 text-center">
        <img src="@/assets/1.png" alt="Logo" class="img-fluid" style="max-height: 70px;" />
      </div>
      <nav class="nav flex-column px-3 gap-1 overflow-y-auto flex-grow-1">
        <a class="nav-link d-flex align-items-center text-secondary py-3 px-3 rounded-3 mb-1 fw-medium" href="#"><span class="material-icons me-3">grid_view</span> Tổng quan</a>
        <a class="nav-link d-flex align-items-center text-secondary py-3 px-3 rounded-3 mb-1 fw-medium" href="#"><span class="material-icons me-3">receipt_long</span> Quản Lý Hóa Đơn</a>
        <a class="nav-link d-flex align-items-center text-secondary py-3 px-3 rounded-3 mb-1 fw-medium" href="#"><span class="material-icons me-3">shopping_cart</span> Bán Hàng Tại Quầy</a>
        <a class="nav-link d-flex align-items-center justify-content-between text-secondary py-3 px-3 rounded-3 fw-medium" href="#"><div class="d-flex align-items-center"><span class="material-icons me-3">inventory_2</span> Quản Lý Sản Phẩm</div><span class="material-icons fs-6">expand_more</span></a>
        <a class="nav-link d-flex align-items-center justify-content-between text-secondary py-3 px-3 rounded-3 fw-medium" href="#"><div class="d-flex align-items-center"><span class="material-icons me-3">manage_accounts</span> Quản Lý Tài Khoản</div><span class="material-icons fs-6">expand_more</span></a>
        
        <div class="mb-1">
          <div class="sidebar-section-active d-flex align-items-center justify-content-between py-3 px-3 rounded-4 border border-danger-subtle cursor-pointer">
            <div class="d-flex align-items-center text-danger fw-bold"><span class="material-icons me-3">local_offer</span> Quản Lý Giảm Giá</div>
            <span class="material-icons fs-6 text-danger">expand_more</span>
          </div>
          <div class="mt-2 d-flex flex-column gap-1">
            <a class="nav-link py-3 px-3 ms-4 rounded-4 fw-bold sidebar-subitem-active border border-danger-subtle" href="#">Phiếu giảm giá</a>
            <a class="nav-link py-2 px-3 ms-4 rounded-4 text-secondary fw-medium sub-item-hover" href="#">Đợt giảm giá</a>
          </div>
        </div>
      </nav>
    </aside>

    <main class="flex-grow-1" style="margin-left: 280px;">
      <header class="navbar bg-white border-bottom px-4 sticky-top h-16 shadow-sm">
        <div class="container-fluid justify-content-end">
          <button class="btn btn-link text-secondary p-2 rounded-circle border-0 me-2" @click="toggleDarkMode">
            <span class="material-icons">{{ isDark ? 'light_mode' : 'dark_mode' }}</span>
          </button>
          <div class="vr mx-3 my-2 text-secondary opacity-25"></div>
          <div class="d-flex align-items-center gap-2 cursor-pointer">
            <span class="material-icons text-secondary fs-3">account_circle</span>
            <span class="material-icons small text-secondary">expand_more</span>
          </div>
        </div>
      </header>

      <div class="p-4 container-fluid">
        <div class="mb-4 d-flex justify-content-between align-items-center">
          <h2 class="h4 fw-bold text-uppercase m-0 tracking-wider">Phiếu Giảm Giá</h2>
        </div>

        <section class="card border-0 shadow-sm rounded-4 mb-4">
          <div class="card-body p-4">
            <h3 class="card-title h6 fw-bold mb-4 d-flex align-items-center">
              <span class="material-icons me-2 text-danger">filter_alt</span> Bộ lọc
            </h3>
            <div class="row g-3">
              <div class="col-md-4">
                <label class="form-label small fw-bold text-secondary">Tìm kiếm</label>
                <div class="input-group">
                  <span class="input-group-text bg-white border-end-0 text-secondary"><span class="material-icons fs-6">search</span></span>
                  <input type="text" class="form-control border-start-0 ps-0 rounded-end-3" placeholder="Tìm theo tên hoặc mã">
                </div>
              </div>
              <div class="col-md-4">
                <label class="form-label small fw-bold text-secondary">Ngày bắt đầu</label>
                <input type="datetime-local" class="form-control rounded-3">
              </div>
              <div class="col-md-4">
                <label class="form-label small fw-bold text-secondary">Ngày kết thúc</label>
                <input type="datetime-local" class="form-control rounded-3">
              </div>
              <div class="col-md-4 mt-3">
                <select class="form-select rounded-3">
                  <option>Chưa bắt đầu</option>
                  <option>Đang diễn ra</option>
                  <option>Kết thúc</option>
                </select>
              </div>
              <div class="col-md-8 mt-3 d-flex align-items-end justify-content-end">
                <button class="btn btn-outline-secondary px-4 rounded-3 d-flex align-items-center gap-2">
                  <span class="material-icons fs-6">refresh</span> Làm mới bộ lọc
                </button>
              </div>
            </div>
          </div>
        </section>

        <section class="card border-0 shadow-sm rounded-4 overflow-hidden">
          <div class="card-header bg-white p-4 border-0 d-flex justify-content-between align-items-center">
            <h3 class="h6 fw-bold m-0 text-dark">Danh sách phiếu giảm giá</h3>
            <div class="d-flex gap-2">
              <button class="btn btn-light border p-2 rounded-3 text-secondary"><span class="material-icons fs-5 align-middle">file_upload</span></button>
              <button class="btn btn-danger p-2 rounded-3 shadow-sm px-3 d-flex align-items-center gap-1">
                <span class="material-icons fs-5">add</span> Thêm mới
              </button>
            </div>
          </div>
          
          <div class="table-responsive">
            <table class="table align-middle mb-0">
              <thead class="bg-header-gray">
                <tr>
                  <th class="ps-4 text-center" style="width: 70px;">STT</th>
                  <th style="width: 100px;">Mã</th>
                  <th style="width: 250px;">Tên</th>
                  <th style="width: 120px;">Loại</th>
                  <th style="width: 150px;">Giá trị giảm</th>
                  <th style="width: 100px;">Số lượng</th>
                  <th style="width: 180px;">Ngày bắt đầu</th>
                  <th style="width: 180px;">Ngày kết thúc</th>
                  <th style="width: 150px;">Trạng thái</th>
                  <th class="text-center" style="width: 100px;">Hành động</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(v, i) in vouchers" :key="i">
                  <td class="ps-4 text-center">{{ i + 1 }}</td>
                  <td class="fw-medium">{{ v.ma }}</td>
                  <td>{{ v.ten }}</td>
                  <td>{{ v.loai }}</td>
                  <td>{{ v.giaTri }}</td>
                  <td>{{ v.soLuong }}</td>
                  <td class="small text-muted text-break">{{ v.batDau }}</td>
                  <td class="small text-muted text-break">{{ v.ketThuc }}</td>
                  <td>
                    <span class="status-badge-gray">Chưa bắt đầu</span>
                  </td>
                  <td class="text-center">
                    <button class="btn btn-link text-dark p-0">
                      <span class="material-icons fs-4">visibility</span>
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
          
          <div class="card-footer bg-white p-4 border-top d-flex justify-content-between align-items-center">
            <span class="small text-muted">Hiển thị 1 - 5 của 15 phiếu giảm giá</span>
            <nav>
              <ul class="pagination pagination-sm m-0 gap-1">
                <li class="page-item disabled"><a class="page-link rounded border-0" href="#"><span class="material-icons fs-6">chevron_left</span></a></li>
                <li class="page-item active"><a class="page-link rounded border-0 bg-danger" href="#">1</a></li>
                <li class="page-item"><a class="page-link rounded border-0" href="#">2</a></li>
                <li class="page-item"><a class="page-link rounded border-0" href="#">3</a></li>
                <li class="page-item"><a class="page-link rounded border-0" href="#"><span class="material-icons fs-6">chevron_right</span></a></li>
              </ul>
            </nav>
          </div>
        </section>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from "vue";

const isDark = ref(false);
const vouchers = ref([
  { ma: 'KM01', ten: 'Giảm 10% đơn hàng', loai: 'Công khai', giaTri: '20 %', soLuong: 1, batDau: '00:58:00 29/05/2026', ketThuc: '00:57:00 01/06/2026' },
  { ma: 'KM02', ten: 'Giảm 50k cho đơn hàng 300k', loai: 'Công khai', giaTri: '50000 VNĐ', soLuong: 1, batDau: '00:00:00 01/01/2026', ketThuc: '00:00:00 31/12/2026' },
  { ma: 'KM03', ten: 'Giảm 20% ngày lễ', loai: 'Công khai', giaTri: '20 %', soLuong: 1, batDau: '00:00:00 01/01/2026', ketThuc: '00:00:00 31/12/2026' },
  { ma: 'KM04', ten: 'Sale 1/6', loai: 'Cá nhân', giaTri: '20 %', soLuong: 1, batDau: '00:00:00 01/01/2026', ketThuc: '00:00:00 31/12/2026' },
  { ma: 'KM05', ten: 'Giảm 100k cho đơn hàng 1 triệu', loai: 'Công khai', giaTri: '20 %', soLuong: 1, batDau: '00:00:00 01/01/2026', ketThuc: '00:00:00 31/12/2026' },
]);

function toggleDarkMode() {
  isDark.value = !isDark.value;
  document.documentElement.setAttribute("data-bs-theme", isDark.value ? "dark" : "light");
}
</script>

<style scoped>
/* BACKGROUND XÁM CHO DÒNG STT, MÃ, TÊN... */
.bg-header-gray {
  background-color: #EDEDED !important; /* Màu xám nhạt như ảnh */
}

.bg-header-gray th {
  color: #212529 !important; /* Chữ đen đậm */
  font-weight: 700 !important;
  padding: 12px 8px !important;
  border: none !important;
  font-size: 0.88rem;
  vertical-align: middle;
  background-color: #EDEDED !important;
}

/* BADGE TRẠNG THÁI XÁM BO TRÒN */
.status-badge-gray {
  background-color: #6c757d;
  color: white;
  padding: 5px 15px;
  border-radius: 50px;
  font-size: 0.75rem;
  display: inline-block;
}

/* Sidebar & Layout Styles */
.h-16 { height: 4rem; }
.cursor-pointer { cursor: pointer; }
.sidebar-section-active { background-color: #fff1f2 !important; }
.sidebar-subitem-active { background-color: #fff1f2 !important; color: #ef4444 !important; }
.sub-item-hover:hover { color: #ef4444 !important; background-color: #f8f9fa; }

/* Table borders */
.table td { border-bottom: 1px solid #f1f3f5 !important; }

/* Dark mode overrides */
[data-bs-theme="dark"] .bg-header-gray { background-color: #2d3748 !important; }
[data-bs-theme="dark"] .bg-header-gray th { background-color: #2d3748 !important; color: #ffffff !important; }
[data-bs-theme="dark"] .sidebar, [data-bs-theme="dark"] .card { background-color: #1a202c !important; }
</style>