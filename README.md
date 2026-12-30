# Chém Con Cá Đó! (Slice That Fish!)

Game chém cá phản xạ trên bàn thớt gỗ lấy cảm hứng từ **Slice That Fish!**, chơi trực tiếp trên trình duyệt (máy tính & điện thoại).

## Chế độ độ khó
- **Dễ** (24 loài cá · Cấp 1 → 24)
- **Trung bình** (24 loài cá · Cấp 1 → 24)
- **Trung bình khó** (24 loài cá · Cấp 1 → 24)
- **Siêu khó** (**Đấu Trường 5 BOSS** huyền thoại trên bàn đá tối & thớt gỗ hun khói — Boss cuối bất khả xâm phạm!)

## Điều khiển
- **Chuột / Chạm màn hình / `Space`**: Chém
- **`U`** hoặc nút **Kỹ năng**: Mở bảng nâng cấp hồi dao nhanh
- **`Q`** hoặc nút **Xoay**: Xoay màn hình 90° (tiện chơi cả PC & điện thoại)
- **`R`**: Chơi lại màn
- **`M`**: Bật/tắt âm thanh

## Tính năng nổi bật
- **Cá 3D WebGL uốn cong thật (không cần thư viện ngoài, tự fallback 2D nếu máy không hỗ trợ WebGL)**:
  - Thân cá 3D có độ khối thật (~42×24 lưới thân + vây lưng, đuôi, vây ngực, vây bụng/hậu môn, mắt 3D bóng có đốm sáng, sừng 3D cho Boss) kết hợp ánh xạ **6 model cá thật + 5 Boss lossless WebP (`~354–496 KB`/model)** và tô bóng ướt wet PBR + vảy nổi 3D
  - **Uốn cong sống lưng giữ nguyên chiều dài (arc-length)**: Chém gần đầu cá **uốn cong ngược đầu lên chữ J** né dao; chém gần đuôi cá **quẫy dựng đứng đuôi**; lăn trục lộ **lưng vằn & bụng trắng bóng**, **đổ bóng cong stencil mềm** trực tiếp lên thớt gỗ
  - **Phản xạ sống động**: Cá thở phập phồng, rung vây ngực độc lập, tự ngẩng đầu/vểnh đuôi nhìn theo dao khi rình, và **đứng thẳng lên bằng đuôi nhảy Ragtime**
- **Tối ưu siêu mượt 60 FPS**:
  - **Giới hạn vết chém trên thớt tối đa 50 đường (FIFO)**: Chém tới đường 51 sẽ tự bỏ đường cũ nhất (đường 1) và giữ nguyên hiệu năng mượt mà
  - **Lazy loading & viewport culling**: Chỉ tải đúng model của con cá đang chơi (~480 KB), tải trước đúng 1 model kế tiếp khi rảnh; cắt bỏ hiệu ứng ngoài khung hình & cache nền bàn thớt (`bgCache`)
- **Map cổ điển mở rộng bề ngang (`1160×840`)**: Giữ nguyên chiều dài thớt, mở rộng mặt cắt cho thoải mái (bỏ hẳn lia camera & minimap); nền thớt và background nhẹ mắt để tập trung hoàn toàn vào độ nét của cá
- **Dùng vàng nâng cấp Kỹ Năng Hồi Dao** giúp giảm hồi dao & độ khựng khi chém liên tiếp (giá khởi điểm **1.000 xu**, mỗi cấp tăng **500 xu**: **1.000 → 1.500 → 2.000 → 2.500 → ...**)
- **5 Đại Boss Siêu khó** (*Thiết Lân Long Ngư*, *Huyết Diễm Ma Ngư*, *Băng Hải Thiên Vương*, *U Minh Lôi Đế*, *Chí Tôn Vô Thượng*) với hào quang, tia năng lượng xoay quanh và bảng tên Boss riêng
- **10 mẫu dao VFX mở khóa miễn phí toàn bộ** (thép, sóng, lửa, sấm sét, cầu vồng, vàng ròng, băng giá, huyết nguyệt, độc long, thiên hà)
- **Khóa chế độ & chống bịp**: Vào trận khóa cứng chế độ, đếm giờ trực tiếp (`mm:ss.t`), hiện dấu **`KHÓA TỪ ĐẦU`** trên bảng thắng; muốn đổi chế độ bắt buộc bấm **Đầu hàng**
- **6 hiệu ứng né tầm gần** (đứng yên **3.5 giây** mới tự nhảy khi người chơi không chém) & **3 màn biểu diễn troll** (chắp vây cảm ơn, mặc váy đỏ nhảy Ragtime, đeo kính râm cà khịa)
