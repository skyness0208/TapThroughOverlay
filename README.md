# TapThrough Overlay (Android 14+)

Ứng dụng phủ ảnh toàn màn hình bằng `TYPE_ACCESSIBILITY_OVERLAY`:
- Hiển thị ảnh phủ kín 100% độ đậm mà không bị Android 12–14+ chặn chạm xuyên qua (vì cửa sổ Trợ năng là *trusted window*).
- Cú chạm vật lý đi thẳng xuống ứng dụng bên dưới **ngay lập tức** để chuyển tab / bấm nút **trước**.
- Một cửa sổ `0x0` trong suốt có cờ `FLAG_WATCH_OUTSIDE_TOUCH` bắt sự kiện `ACTION_OUTSIDE`, đếm số lần chạm (1, 2 hoặc 3 lần) và chỉ ẩn ảnh sau độ trễ tùy chỉnh (`0–1000 ms`, mặc định `150 ms`).

## Cách build APK
1. Mở thư mục `TapThroughOverlay` bằng **Android Studio** (bản Koala / Ladybug trở lên).
2. Chờ Gradle đồng bộ (Sync Project with Gradle Files).
3. Vào **Build → Build Bundle(s) / APK(s) → Build APK(s)** để xuất file `.apk` cài lên máy.

## Cách bật trên Android 14+ (khi cài APK ngoài)
1. Cài file APK vào điện thoại.
2. Vào **Cài đặt → Ứng dụng → TapThrough Overlay → Dấu 3 chấm (góc trên phải) → Cho phép cài đặt bị hạn chế (Allow restricted settings)**.
3. Mở **TapThrough Overlay → Mở cài đặt Trợ năng → TapThrough Overlay → Bật**.

## Cách sử dụng
1. Chọn ảnh từ thư viện (ứng dụng tự sao chép vào bộ nhớ riêng để không mất quyền truy cập).
2. Chỉnh **Số lần chạm để ẩn ảnh** (1, 2 hoặc 3 lần) và **Độ trễ ẩn ảnh** (khuyến nghị `125–250 ms` nếu muốn thấy tab bên dưới chuyển xong hẳn rồi ảnh mới biến mất).
3. Thêm ô **Ảnh phủ** vào thanh **Cài đặt nhanh (Quick Settings)** hoặc dùng nút **Hiện ảnh phủ sau 3 giây** để bật lớp phủ trực tiếp trên ứng dụng đích.
4. Chạm bất kỳ đâu trên màn hình: nút/tab bên dưới nhận cú chạm ngay lập tức, sau đó ảnh phủ tự ẩn.
