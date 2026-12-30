---

## 2. Câu prompt mẫu để dùng Skill này

**Mẫu 1 — Chạy trọn bộ (Nhân vật + Video nền trong suốt + Môi trường + Game Clay Engine):**
Dùng skill `img2game-3d-pipeline` xử lý ảnh `assets/01_images/base.webp` ở chế độ `full`.
- ENV_THEME: "sân đình tiên hiệp Á Đông, nền đá rêu phong, cột gỗ đỏ, đèn lồng treo và hoa đào rơi"
- ENV_LIGHTING: "nắng hoàng hôn vàng cam dịu, đổ bóng mềm"
- ENV_LAYOUT: "sân vuông 24m x 24m, trống ở giữa 8m x 8m, có bậc thang đá, 4 cột trụ và cổng tam quan phía sau"
Tự động kiểm tra môi trường trước, nếu thiếu API key ở bước Potemkin3D thì dừng lại báo tôi.

**Mẫu 2 — Chỉ làm nhân vật 3D & xuất video nền trong suốt (nhanh, không tạo bối cảnh):
Dùng skill `img2game-3d-pipeline` xử lý ảnh `assets/01_images/nhan_vat_moi.png` ở chế độ `char_only`. Xuất `hero_final.glb` và render chuỗi PNG nền trong suốt 1080x1920 cho animation `idle` và `action_primary`.