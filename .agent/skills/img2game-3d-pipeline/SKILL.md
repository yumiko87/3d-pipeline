---
name: live-portrait-local
description: Tạo nhân vật chân dung động cho web game (chớp mắt, mỉm cười khép môi 5 frame, áo quần thở, tóc/tay áo đung đưa tự nhiên, tay cử động mượt) chạy 100% local bằng FasterLivePortrait ONNX + WebGL Shader, không phụ thuộc API cloud.
---

# Quy trình Live Portrait Local (ONNX + WebGL Hybrid)

## Bước 0: Kiểm tra môi trường Local
- Kiểm tra sự tồn tại của---
name: img2game-3d-pipeline
description: Chuyển đổi ảnh nhân vật 2D tĩnh bất kỳ (có hoặc không có đạo cụ) thành mô hình 3D hoàn chỉnh có xương, chuyển động, video nền trong suốt, môi trường 3D (Potemkin3D) và dự án game 3D (Clay Engine). Tối ưu cho máy CPU-only không có VGA rời (AMD Ryzen + iGPU).
---

# Pipeline 2D-to-3D Game & Video (CPU-Only)

## Ràng buộc phần cứng & Công cụ
- **Môi trường chạy:** Máy tính không có GPU NVIDIA (không chạy PyTorch/CUDA local).
- **Phân bổ tác vụ:**
  - Sinh ảnh & Dựng khối 3D thô: Dùng khả năng tạo ảnh của Agent + Cloud GPU miễn phí qua `gradio_client` (Hugging Face Space `tencent/Hunyuan3D-2`).
  - Xử lý lưới & Gắn xương: Dùng tool Rust/WASM chạy thuần CPU (`Hullyeah` MCP, `BoneDry` CLI/MCP).
  - Hoàn thiện, ghép texture & render video: `Blender` headless (`bpy` + `BLENDER_EEVEE_NEXT`).
  - Môi trường 3D: `Blender` blockout + `Potemkin3D`.
  - Game 3D: `Clay Engine` (TypeScript).

## Tham số đầu vào cần trích xuất từ yêu cầu người dùng
- `IMAGE_PATH`: Đường dẫn ảnh nhân vật gốc (bắt buộc nếu làm nhân vật).
- `MODE`: `full` (mặc định: nhân vật + video + môi trường + game) | `char_only` (chỉ nhân vật + video) | `env_only` (chỉ môi trường).
- `ENV_THEME`: Chủ đề bối cảnh (nếu cần tạo môi trường).
- `ENV_LIGHTING`: Ánh sáng bối cảnh (mặc định: "ánh nắng chiều vàng dịu, đổ bóng mềm").
- `ENV_LAYOUT`: Bố cục sân/bản đồ (mặc định: "sân vuông 24m x 24m, trung tâm trống 8m x 8m, có bậc thang, cột trụ và tường bao").

---

## Quy trình thực thi

### Bước 0: Kiểm tra môi trường (Chỉ chạy khi thiếu công cụ)
1. Kiểm tra `node -v` (>= 22.12.0), `python --version`, `blender --version`.
2. Đảm bảo đã có thư viện Python: `pillow`, `rembg`, `onnxruntime`, `gradio_client`.
3. Kiểm tra kết nối `hullyeah` MCP (`npx -y -p hullyeah-3d hullyeah-3d-mcp`), `bonedry` CLI/MCP, và repo `./tools/potemkin3D`.
4. Tạo cấu trúc thư mục: `assets/01_images`, `assets/02_raw_glb`, `assets/03_clean_glb`, `assets/04_rigged`, `assets/05_env`, `output/video/frames`, `scripts`, `game`.

### Bước 1: Phân tích ảnh, Tạo `manifest.json` & Dựng 3D thô (Cloud)
*(Bỏ qua nếu `MODE == env_only`)*
1. Phân tích `IMAGE_PATH` và ghi file `assets/manifest.json`:
   ```json
   {
     "has_prop": true,
     "prop_name": "staff | fan | sword | null",
     "prop_hand": "right | left | both | null",
     "hair_physics": true,
     "cloth_physics": true,
     "style_tags": "mô tả ngắn phong cách trang phục và màu sắc"
   } thư mục `tools/FasterLivePortrait`, môi trường `.venv-liveportrait`, bộ weights ONNX (`checkpoints/liveportrait_onnx/`) và script CLI `scripts/retarget_face.py`.
- Nếu chưa có, clone `https://github.com/warmshao/FasterLivePortrait`, tạo venv Python 3.12, cài `onnxruntime-directml` (Windows/AMD/Intel) hoặc `onnxruntime-gpu`/`onnxruntime` cùng `opencv-python`, `pillow`, `numpy`, và tải weights ONNX vào `tools/FasterLivePortrait/checkpoints/liveportrait_onnx`.

## Bước 1: Tạo vùng mặt (Polygon ROI) & Bản đồ chuyển động (`motion_masks.webp`)
- Đọc kích thước ảnh gốc bằng `Pillow`.
- Xác định vùng mặt `face_roi (x, y, w, h)` và tạo **mặt nạ đa giác nghiêng theo góc đầu** chỉ ôm trọn 2 mắt, lông mày, mũi, miệng và má — tuyệt đối cắt bỏ trâm cài, phụ kiện và phần tóc mái phủ trán.
- Tạo `motion_masks.webp` (3 kênh RGB, lưu `lossless=True` để tránh lem màu giữa các kênh):
  - **Kênh R (Nhịp thở):** Vùng ngực, vai, thân áo quần (phồng/nâng nhẹ), giảm mềm trước vùng cổ và trừ vùng tay cầm vật phẩm.
  - **Kênh G (Gió):** Chỉ vẽ polygon bám sát **ngọn tóc mai rủ tự do, dây tua rua (tassels) và vạt tay áo**.
    - Với lọn tóc rủ: **làm mềm viền ngang** (`GaussianBlur` bất đẳng hướng, ví dụ `sigmaX=6.5, sigmaY=1.8`) và giữ **gradient tăng đều từ `0` (gốc tóc phía trên) đến `1` (ngọn tóc phía dưới)**.
    - **Khóa cứng `G = 0`** cho toàn bộ khuôn mặt (`face_roi`), mũ lông, vương miện, phụ kiện kim loại và vùng tay cầm vật phẩm.
  - **Kênh B (Tay + vật cầm):** Giữ **plateau đồng nhất `255`** trên toàn bộ bàn tay, ngón tay và vật cầm để xoay cứng không méo hình; tạo **vùng chuyển tiếp gradient mềm (smoothstep)** ở đoạn khớp cổ tay để nối mượt với cánh tay, tránh lệch/xé mép cổ tay.
- Xuất ảnh `debug_zones.png` để kiểm chứng trực quan trước khi đóng gói.

## Bước 2: Sinh 4 biến thể biểu cảm bằng LivePortrait ONNX (Không dùng Nano Banana)
- Lót nền xám trung tính `#808080` cho ảnh gốc RGBA để tránh lỗi viền trong suốt.
- **Quy tắc biểu cảm cười bắt buộc:** mỉm cười nhếch khóe môi nhẹ nhàng, không lộ răng, giữ nguyên độ dày môi gốc — tuyệt đối không ép nén tâm môi gây hiện tượng mím môi/mỏng môi.
- Gọi script offline `tools/FasterLivePortrait/scripts/retarget_face.py`:
  - **Không dùng lực ép nén `stitching_lip.onnx` hay trục tách môi `k20_y`/`k19_y`**.
  - Chỉ biến dạng thuần khóe môi & mở rộng ngang cực nhẹ (`k14_y -= 0.014 * s`, `k19_x += 0.004 * s`, `k17_x += 0.004 * s`, `k3_y/k7_y -= 0.001 * s`) để nâng 2 khóe môi tự nhiên trong khi giữ nguyên phom & độ dày tâm môi gốc.
  - Xuất 4 ảnh biến thể tại thư mục tạm:
    1. `half_blink.png`: Nhắm hờ mắt (~50%).
    2. `full_blink.png`: Nhắm hẳn mắt tự nhiên.
    3. `half_smile.png`: **Đúng 50% biên độ của `gentle_smile`** (`strength = 0.5`).
    4. `gentle_smile.png`: Mỉm cười nhếch khóe môi nhẹ tự nhiên (`strength = 1.0`), môi giữ nguyên độ dày gốc, không lộ răng.
- Không gọi API cloud hay công cụ tạo ảnh ngoài.

## Bước 3: Căn chỉnh, Đóng gói 5 Frame & Nghiệm thu Trực quan (Pass/Fail Gate)
- Dùng `cv2.findTransformECC` (`MOTION_TRANSLATION`) căn chỉnh cả 4 biến thể khớp tuyệt đối với ảnh gốc.
- Cắt vùng `face_roi` của ảnh gốc (`idle`) và 4 biến thể; áp **mặt nạ đa giác nghiêng** kèm làm mờ hướng vào trong (`inward distance-transform feather = 18px`, khóa `alpha = 0` ngoài biên polygon) vào kênh Alpha.
- Ghép ngang thành **chuẩn 5 frame** trong `face_sprite.webp` (`quality=88`):
  `["idle", "half_blink", "full_blink", "half_smile", "gentle_smile"]`.
- **Gate nghiệm thu trực quan bắt buộc:** soi `face_sprite.webp` ở độ phân giải cao:
  1. So sánh trực quan **độ dày môi giữa Frame 1 (`idle`) và Frame 5 (`gentle_smile`)**: độ dày tâm môi phải gần như giữ nguyên 1:1 (không bị ép mỏng/mím môi).
  2. Xác nhận **0 điểm lộ răng**, chỉ 2 khóe môi nhếch lên nhẹ nhàng; Frame 4 (`half_smile`) nằm đúng trung gian 50% giữa Frame 1 và Frame 5.
  3. **Nếu chưa đạt tiêu chí:** dừng đóng gói, chỉnh lại biên độ khóe môi rồi sinh lại.
- Lưu `base.webp` (`quality=90`), `motion_masks.webp` (`lossless=True`) và `manifest.json` (chứa `baseSize`, `face_roi`, `face_mask`, `featherPx`, `frames` 5 phần tử, `motion`, `ecc`).

## Bước 4: Dựng `preview.html` (WebGL 60fps) & Kiểm thử
- Tạo/cập nhật `preview.html` dùng WebGL Fragment Shader 60fps đọc `base.webp`, `motion_masks.webp`, `face_sprite.webp` và `manifest.json`:
  - **Sóng gió tần số thấp kiểu con lắc từ trên xuống dưới** (tránh sóng cao tần làm vặn lọn tóc):
    `sin(uTime * 1.85 - uv.y * 4.0)` với biên độ ngang `0.0024` và dọc `0.0008` (có thể pha nhẹ sóng phụ tần số thấp).
  - **Biên độ cử động tay nhỏ, tự nhiên** (tránh giật/xé cổ tay):
    `theta = sin(handPhase) * 0.006 * uHandAmp`, `bobY = sin(handPhase - 0.8) * 0.0012 * uHandAmp`.
  - **Quy trình chuyển tiếp nụ cười mượt trong `ExpressionController`** dùng đường cong `sine ease-in-out` (`0.5 - 0.5 * cos(π * x)`) qua frame trung gian `half_smile` với bộ timing chuẩn:
    `idle (0) → half_smile (3) (420ms) → gentle_smile (4) (450ms) → giữ gentle_smile (1600ms) → half_smile (3) (450ms) → idle (0) (420ms)`.
- Tích hợp HUD có: `FPS`, `Biểu cảm`, `Test Blink`, `Test Smile`, `Debug Masks: ON/OFF`, và thanh trượt chỉnh `Nhịp thở`, `Gió (Tóc/Áo)`, `Cử động tay`.
- Chạy local HTTP server (vd: `python -m http.server 8765`) và mở `preview.html` bằng Browser tích hợp của Antigravity:
  - Bật `Debug Masks: ON` xác nhận mặt, mũ lông, phụ kiện cứng tối đen (`G = 0`), tóc mai mềm viền ngang, cổ tay có gradient mềm.
  - Tắt `Debug Masks` kiểm tra mắt chớp, nụ cười khép môi chuyển mượt qua `half_smile`, tóc đung đưa kiểu con lắc, tay đung đưa nhẹ mượt mà không rách mép cổ tay.
- Báo cáo tổng dung lượng toàn bộ asset xuất ra.

## Bước 5: Xuất Batch & Animated RGBA WebP Tối Ưu (`assets/animated/<id>.webp`)
- Với danh sách nhiều nhân vật trong `assets/raw/`:
  1. Chạy `tools/FasterLivePortrait/scripts/retarget_face.py` cho từng ảnh để sinh 4 biến thể ONNX offline vào `assets/hybrid/fast_char_<id>/_tmp_onnx`.
  2. Chạy `tools/FasterLivePortrait/scripts/build_hybrid_packs.py --ids ...` để đóng gói đồng loạt `base.webp`, `face_sprite.webp` (5 frame), `motion_masks.webp` (`lossless=True`), `manifest.json`, `debug_zones.png`, `preview.html` (template độc lập), và kiểm tra `g_face_roi == 0`, `g_hand == 0`.
  3. Chạy `tools/FasterLivePortrait/scripts/export_animated_webp.py --all --quality 68 --alpha-quality 70 --method 4` để xuất ảnh động RGBA WebP lặp vô hạn `4.0s` tối ưu cho thẻ `<img src="...">` thuần không cần WebGL/JS:
     - **Timeline biến thiên (`30 frame`, tổng đúng `4000ms`):** giữ `4 frame × 55ms` cho cú chớp mắt sắc nét (`220ms`) và `~130–160ms` cho các đoạn thở/gió/cười mượt.
     - **Tối ưu nén WebP (giảm ~59% so với xuất thô và ~30% so với bản 46 frame cũ):**
       - Làm sạch nhiễu alpha ở biên (`<= 12 → 0`, `>= 242 → 255`, giữ mượt dải AA `13..241`).
       - Xóa RGB ẩn tại các điểm trong suốt (`alpha == 0 → RGB = 0`).
       - Khóa bit-identical các pixel tĩnh hoàn toàn về Frame 0 để `libwebp` delta-encode chỉ vùng chuyển động.
       - Tham số encoder: `lossless=False`, `quality=68`, `alpha_quality=70`, `method=4`, `minimize_size=True`, `loop=0`, `background=(0, 0, 0, 0)`.
- Cập nhật `assets/animated/preview.html` hiển thị lưới ảnh động + nút **Nền caro kiểm tra Alpha**, mở trên trình duyệt tích hợp xác nhận biên trong suốt sạch (không viền xám).
