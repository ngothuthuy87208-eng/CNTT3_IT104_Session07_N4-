1. **Khi chưa đặt thứ tự lớp cho `.overlay`, chuột phải vào tên phòng khám ở đầu trang, chọn Kiểm tra, phần tử được chọn là gì và vì sao?**
   - Phần tử được chọn là `p.site-name` (`<p class="site-name">`).
   - Vì `header` có `position: sticky; z-index: 10;` (tạo ngữ cảnh xếp chồng với thứ tự cao hơn phần tử định vị không có `z-index` rõ ràng là `auto` ở cùng ngữ cảnh gốc), nên `header` và nội dung bên trong nằm đè lên `.overlay`, khiến chuột phải tại tên phòng khám bắt trúng `p.site-name`.

2. **Điểm tựa của nút "Đóng" là gì nếu bỏ `position` của `.dialog`?**
   - Điểm tựa là `.overlay` (`<div class="overlay">`, đang có `position: fixed`).
   - Vì phần tử `position: absolute` (`.close-link`) lấy tổ tiên gần nhất có `position` khác `static` làm khối chứa định vị; khi bỏ `position: relative` của `.dialog`, tổ tiên gần nhất thỏa mãn là `.overlay` chứ không phải khung nhìn ban đầu.