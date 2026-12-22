## 1. Khi chưa đặt thứ tự lớp cho `.overlay`, chuột phải vào tên phòng khám ở đầu trang, chọn Kiểm tra, phần tử được chọn là gì và vì sao?

- **Phần tử được chọn:** `<p class="site-name">` (`p.site-name`).
- **Lý do:** Trong CSS hiện có, `header` được đặt `position: sticky; z-index: 10;` nên có thứ tự lớp là `10`. Khi `.overlay` chưa khai báo `z-index` (mặc định là `auto`), nó xếp dưới `header`. Vì vậy `header` (và phần tử `<p class="site-name">` bên trong) nằm đè lên trên lớp phủ `.overlay`, nên khi chuột phải vào tên phòng khám ở đầu trang và chọn Kiểm tra, DevTools sẽ chọn trúng `p.site-name`.

## 2. Điểm tựa của nút "Đóng" là gì nếu bỏ `position` của `.dialog`?

- Điểm tựa của nút "Đóng" (`.close-link` có `position: absolute`) là **`.overlay`** (lớp phủ), không phải khung nhìn ban đầu.