### KIẾN TRÚC TỔNG THỂ ###
Backend Runtime & Framework: Node.js 20+ + Express kết hợp Server-Side Rendering (SSR) để trả HTML đã có dữ liệu ngay từ server, đi cùng Thin Client (HTML/JS mỏng chỉ lo tương tác UI, gọi API, copy nhanh, chuyển tab/theme) và ưu tiên nạp tài nguyên giao diện qua CDN.
Giao diện cho tất cả: HTML/CSS/JS thuần kết hợp TailwindCSS
Môi trường triển khai: Render Web Service, kết nối PostgreSQL và cache/rate-limit phù hợp.
Phong cách: Cyberpunk + Galaxy Vũ Trụ sang trọng, lưới tọa độ mờ,thẻ kính mờ (glassmorphism),Dark / Light Mode: Nút chuyển chế độ sáng/tối đồng bộ từ lúc SSR render (tránh nháy giao diện) và lưu lựa chọn (cache)
Kiểu chữ: Space Grotesk
CDN & Fallback: Nạp TailwindCSS, Google Fonts (Space Grotesk, JetBrains Mono), Bootstrap Icons, Font Awesome, Chart.js (cho trang quản trị), ui-avatars.com và img.vietqr.io qua CDN; cấu hình CSZ tương thích và giữ phương án dự phòng khi mạng chậm hoặc chặn CDN.
# Sản Phẩm #
Tool (link)
Code (link)
Acc game random (tk|mk)
Account Pre (nhập gmail)
# HỆ THỐNG NẠP TIỀN/THANH TOÁN #
2 Phương Thức Nạp Tiền:
+ Ngân hàng
+ Thẻ Cào
Cổng Thanh Toán Ngân Hàng (VietQR)(SINH-MÃ-QR):"https://img.vietqr.io/image/<BANK_ID>-<ACCOUNT_NO>-<TEMPLATE>.svg?amount=<AMOUNT>&addInfo=<DESCRIPTION>&accountName=<ACCOUNT_NAME>"
Với: <BANK_ID>="ZaloPay",<ACCOUNT_NO>="0818709994",<TEMPLATE>="compact",<AMOUNT>={SỐ TIỀN},<DESCRIPTION>={NỘI DUNG CHUYỂN KHOẢN},<ACCOUNT_NAME>="Nguyễn Tiến"
Cổng Thanh toán Thè Cào:
# DỮ LIỆU #
6 bảng: users, products (tool, code, acc_random, acc_pre / link, stock, manual_email), product_stocks (tk|mk, is_sold), orders (kèm customer_note cho Gmail acc_pre), deposits_bank, deposits_card.
Index & Ràng buộc: Index các cột tra cứu/sắp xếp chính; chặn số dư âm (balance >= 0); chống trùng thẻ (code, serial) khi chờ xử lý hoặc đã thành công.
# LUỒNG #
Auth & Tài khoản: bcrypt (cost 12), JWT (HttpOnly cookie + Bearer), lấy thông tin user, đổi mật khẩu.
Nạp Bank (VietQR): Mã NT<userId>_<random>, QR ZaloPay - 0818709994 - Nguyễn Tiến, cộng tiền idempotent qua webhook (WEBHOOK_SECRET) hoặc Admin duyệt tay.
Nạp Thẻ cào: Ký md5(partner_key + code + serial), gửi /chargingws/v2, nhận callback và cộng actual_received idempotent trong transaction.
Mua hàng chống Race Condition: BEGIN -> khóa user FOR UPDATE -> check tiền -> lấy kho FOR UPDATE SKIP LOCKED (nếu acc_random) hoặc cấp link / lưu Gmail acc_pre -> trừ tiền, tạo đơn, COMMIT (hoặc ROLLBACK).

# API SHOP #
1. GET /home - Giao Diện Trang Chủ 
2. GET /login - Giao Diện Đăng Nhập (Có Đăng Xuất,xóa cookie/token(/logout))
3. GET /register - Giao Diện Đăng Ký 
4. GET /product/?id=.. - Xem Chi Tiết Sản Phẩm 
5. GET /nap-tien - Giao Diện Nạp Tiền (/nap-tien/#bank - nạp tiền bằng chuyển khoản, /nap-tien/#thecao - Nạp tiền bằng thẻ cào)
6. GET /history/buy - Giao Diện Lịch Sử Mua Hàng
7. GET /account - Giao Diện Thông Tin Tài Khoản
8. POST /api/v1/login - Gửi Thông tin Tk/mk shop để đăng nhập (max 5req/3 phút/IP, vi phạm chặn 30 phút)
{
    "success": true,
    "login": true
}
9. POST /api/v1/register - Gửi Thông Tin tk/mk/gmail đê đăng ký tài khoản shop (chặn 30p nếu 5 requests/3p)
{
    "success": true,
    "register": true
}
10. POST /api/v1/account - Lấy số tiền, thông tin account shop đang login
{
  "success": true,
  "user": {
    "avatar": "https://ui-avatars.com/api/?name=hwhhhhhhhhhwh&background=7c3aed&color=fff&size=40",
    "balance": 0,
    "created_at": "2026-08-29T06:33:41.53726+00:00",
    "email": "....@gmail.com",
    "id": ".....",
    "membership": "Member",
    "orders_count": 1,
    "phone": "0....",
    "username": "...."
  }
}
11. POST /api/v2/nap/bank - Khởi tạo link ảnh QrCode nạo tiền
12. POST /api/v2/nap/thecao - Gửi số seri,mã thẻ,loại thẻ,số tiền đến website gạch thẻ
14. POST /api/v3/history/buy - Lấy danh sách đơn hàng đã mua
{
    "success": true,
    "id": ...,
    "username": ...,
    "oder": [
        {
        ...
        }
        .....
        ]
}
15. POST /api/v3/buy/?id=.. - Gửi lệnh mua hàng, trừ tiền
16. POST /api/v1/password - Đổi lại Mật Khẩu acc shop
17. GET /dieu-khoan - điều khoản shop

# Hệ Thống Admin #
API Admin: GET /adins/shop/nmt/trum/admin - Giao diện Admin
Bảo mật Admin: Đăng nhập bằng Admin Key chuyên biệt hoặc phân quyền tài khoản Admin. (Key="NMT-SHOP-VIP-PRO-1311)
Thống kê & Báo cáo: Biểu đồ doanh thu theo ngày/tháng, tổng đơn hàng, số dư khách, số lượng sản phẩm tồn kho.
Quản lý Sản phẩm (CRUD): Thêm, sửa,sửa giá, xóa sản phẩm, phân nhóm danh mục.
Quản lý Kho hàng (Inventory Management): Giao diện nhập kho dạng text bulk cho Account/Tài khoản MXH.
Quản lý link tải xuống
Bảo mật API: Chống tấn công DDOS, giới hạn tần suất request (Rate Limiting), chống SQL Injection, mã hóa mật khẩu (Bcrypt).
Hiệu năng: Tốc độ phản hồi API dưới 100ms, khả năng chịu tải khi có nhiều người truy cập mua hàng cùng lúc (đặc biệt trong các đợt flash sale code/acc).
# Hệ Thống Hoạt Động #
# Bảo Mật - Client#
Bảo mật & Hiệu năng: SQL tham số $1..$n, escape XSS, body limit 100kb, rate limit 2 tầng, phản hồi nhanh (< 100ms ở điều kiện chuẩn), tránh giữ lock khi gọi API ngoài.
3 đợt xuất code: Đợt 1 (DB, middleware, layout SSR + CDN, server) -> Đợt 2 (services, routes) -> Đợt 3 (JS/CSS thin client, trang admin/biểu đồ, test).
Dữ liệu nhạy cảm trong lịch sử nạp / đơn hàng: Khi hiển thị lại lịch sử nạp thẻ hoặc quản lý ở phía client, cân nhắc che bớt hoặc kiểm soát hiển thị code thẻ nhạy cảm nếu không cần thiết, tránh lộ thông tin dư thừa.

