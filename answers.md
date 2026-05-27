# Bài làm PBT_06 — CSS Frameworks (Bootstrap 5)
**Họ tên:** Lê Duy Bách  
**Track đã chọn: Track A — Bootstrap 5**

---

## PHẦN A — ĐỌC HIỂU

### Câu A1 — Grid System Bootstrap

**Phân tích HTML:**
```html
<div class="col-12 col-md-6 col-lg-3">Box</div>
```

| Kích thước | < 768px | 768px - 991px | ≥ 992px |
|------------|---------|---------------|---------|
| Số cột mỗi box | 12/12 = full width | 6/12 = nửa | 3/12 = 1/4 |
| Layout | 4 box xếp dọc (1 cột) | 2x2 (2 box mỗi hàng) | 4 box trên 1 hàng |

**`col-md-6` nghĩa là gì?**

`col-md-6` = từ breakpoint `md` (≥ 768px) trở lên, element chiếm 6/12 cột = 50% chiều rộng row.

**Tại sao không cần viết `col-sm-12`?**

Vì Bootstrap dùng "mobile-first approach". Khi viết `col-12`, nó áp dụng cho TẤT CẢ kích thước bắt đầu từ xs (< 576px). Các class như `col-md-6` sẽ override `col-12` từ breakpoint md trở lên. Nên `col-12 col-md-6 col-lg-3` là đủ — không cần `col-sm-12` vì `col-12` đã cover xs và sm rồi.

---

### Câu A2 — Utilities & Components

**1. `d-none d-md-block` nghĩa là gì?**

- `d-none` — ẩn element ở MỌI kích thước (mặc định display: none)
- `d-md-block` — từ breakpoint md (≥ 768px) trở lên, đặt display: block

→ Element này ẩn trên mobile (< 768px), hiện trên tablet và desktop.

Ví dụ thực tế: Sidebar filter, menu dọc — ẩn trên mobile, hiện từ tablet trở lên.

**2. Spacing utilities:**

| Class | Ý nghĩa |
|-------|---------|
| `mt-3` | margin-top: 1rem (16px) — thang điểm 3 = 0.25rem × 4 |
| `px-4` | padding-left + padding-right: 1.5rem (24px) |
| `mb-auto` | margin-bottom: auto — dùng để đẩy element xuống đáy trong flex container |
| `py-2` | padding-top + padding-bottom: 0.5rem |
| `ms-auto` | margin-start (margin-left): auto — đẩy element sang phải trong flex |

Thang điểm Bootstrap: 0=0, 1=0.25rem, 2=0.5rem, 3=1rem, 4=1.5rem, 5=3rem

**3. Sự khác nhau `.container`, `.container-fluid`, `.container-md`:**

- `.container` — có max-width cố định ở mỗi breakpoint (responsive container), có margin auto hai bên
- `.container-fluid` — luôn width: 100%, không bao giờ có max-width, full-width ở mọi kích thước
- `.container-md` — fluid (100%) trên mobile và sm, nhưng có max-width cố định từ md (768px) trở lên

---

## PHẦN C — PHÂN TÍCH

### Câu C1 — Tùy biến Bootstrap

**1. Đổi màu `$primary` sang `#E63946`:**

Cần:
- Cài Sass: `npm install sass`
- Copy file `_variables.scss` của Bootstrap vào project
- Định nghĩa lại biến TRƯỚC khi import Bootstrap:
  ```scss
  // custom.scss
  $primary: #E63946;  // override TRƯỚC khi @import
  
  @import "bootstrap/scss/bootstrap";
  ```
- Compile: `sass custom.scss custom.css`

**2. Tại sao không nên override trực tiếp `.btn-primary { background: red; }`?**

Khi override trực tiếp, CSS specificity có thể gây conflict với các state khác (`:hover`, `:active`, `:focus`). Bootstrap tạo ra `.btn-primary:hover`, `.btn-primary:focus`, `btn-check:checked+.btn-primary`, v.v. — nếu chỉ đổi `.btn-primary` thì các state này vẫn dùng màu cũ.

Với SASS variables, Bootstrap tự generate ra TẤT CẢ states, active states, disabled states từ 1 biến duy nhất — nhất quán, không bị thiếu sót.

---

### Câu C2 — So sánh CSS thuần vs Bootstrap

Tạo 1 navbar responsive + 1 product card:

**CSS thuần (từ PBT_04):**
- Navbar: ~40 dòng CSS
- Card: ~35 dòng CSS
- Responsive navbar (hamburger): cần thêm JS + ~20 dòng CSS nữa
- **Tổng: ~95 dòng CSS + JS**

**Bootstrap:**
- Navbar: ~15 dòng HTML (chủ yếu class Bootstrap), 0 dòng CSS
- Card: ~8 dòng HTML, 0 dòng CSS
- Responsive: tự động có nhờ `navbar-expand-lg`
- **Tổng: ~23 dòng HTML, 0 dòng CSS tùy chỉnh**

| Tiêu chí | CSS thuần | Bootstrap |
|---------|-----------|-----------|
| Số dòng CSS | ~95 dòng | ~0-5 dòng |
| Thời gian | Lâu hơn (30-60 phút) | Nhanh hơn (10-15 phút) |
| Tùy biến | Tự do hoàn toàn | Hơi bị giới hạn bởi Bootstrap conventions |
| File size | Nhỏ (chỉ CSS cần thiết) | Lớn hơn (load cả Bootstrap ~30KB gzip) |

**Khi NÊN dùng Bootstrap:**
- Project cần làm nhanh, deadline gấp
- Team nhiều người cần consistency
- Admin dashboard, back-office tools

**Khi KHÔNG NÊN dùng Bootstrap:**
- Landing page cần design độc đáo, sáng tạo cao
- Project quan tâm đến performance (trang tải nặng hơn)
- Khi muốn học hiểu CSS sâu (Bootstrap ẩn đi quá nhiều)
