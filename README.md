# LAGOM – Admin Demo

Bản xem trước giao diện quản trị LAGOM, tách khỏi giao diện khách hàng. Không có liên kết/nút Admin trong trang mua hàng.

## Mở giao diện

- Mở `admin.html` bằng trình duyệt để xem trực tiếp.
- Khi triển khai Vercel, `vercel.json` rewrite đường dẫn `/admin` sang `admin.html`.
- Repository: https://github.com/duccuong2020/lagom-admin-demo

## Đăng nhập xem trước

- Email: `admin@lagom.demo`
- Mật khẩu: `LagomDemo2026!`

Thông tin này chỉ dành cho bản giao diện demo. Đây là đăng nhập giả lập phía trình duyệt, không phải xác thực an toàn. Không sử dụng website này để quản lý đơn hàng, khách hàng, mật khẩu hoặc dữ liệu kinh doanh thật.

## Tính năng bản demo

- Dashboard với dữ liệu mẫu được gắn nhãn demo.
- Danh sách sản phẩm: tìm kiếm, lọc, thêm, sửa, ẩn/hiện, xóa.
- Danh mục và bộ sưu tập: thêm, sửa tên, xóa dữ liệu mẫu.
- Đơn hàng: tìm kiếm, lọc trạng thái, cập nhật trạng thái, xuất CSV.
- Kho hàng: cảnh báo tồn thấp, điều chỉnh và lịch sử trong trình duyệt.
- Nội dung website: chỉnh sửa bản nháp lưu trong localStorage.
- Responsive cho màn hình nhỏ.

Dữ liệu demo được lưu trong `localStorage` của trình duyệt. Xóa dữ liệu trang web sẽ xóa các thay đổi demo.

## Chưa có trong bản này

Supabase Authentication, Row Level Security, database, Storage, checkout production, giao dịch trừ tồn kho an toàn và đồng bộ dữ liệu với cửa hàng chưa được cấu hình. Không đưa secret/service-role key vào trình duyệt.
