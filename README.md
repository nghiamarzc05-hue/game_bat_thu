# 🌾 Nông Trại & Thú Bảo Miền Tây – RPG 2D

![RPG Miền Tây](https://img.shields.io/badge/Genre-2D%20Canvas%20RPG-yellow)
![Language](https://img.shields.io/badge/Language-Nam%20B%E1%BB%99%20Vi%E1%BB%87t%20Nam-green)
![License](https://img.shields.io/badge/License-MIT-blue)

Game nhập vai 2D phong cách **Nông Trại & Săn Bắt Thú Bảo Miền Tây** chạy trực tiếp trên trình duyệt web (HTML5 Canvas), thiết kế **offline-first** theo giờ thực kể cả khi tắt game.

---

## 🌟 Tính Năng Nổi Bật

### 🏡 1. Nông Trại Trung Tâm & Kinh Tế Ổn Định
* **Sân Nông Trại & Map Nhà Riêng**: Ngoài sân có **Nhà Của Bạn**, **Ao Cá** và **8 cổng** đi vòng tròn 8 vùng đất; đi tới cửa nhà vào **map Nhà riêng** (`Trong Nhà`) gồm **Ruộng 5×5**, **4 Chuồng Chăn Nuôi**, **Khu Thả Thú Bảo** và **Khu Bếp Nấu** vật lý.
* **Mở rộng đất trồng (4 → 25 ô)**: Ô đầu miễn phí, mua thêm ở Phú Ông tại Chợ (từ `100.000đ` tăng dần `+20%/ô`, tối đa `1.000.000đ/ô`).
* **30 Cây Trồng (4 nhóm)**: Lương thực (`Lúa`, `Bắp`, `Khoai Lang`, `Khoai Mì`, `Lúa Mì`), Rau màu (`Xà Lách`, `Rau Muống`, `Rau Nhút`, `Ngò Gai`, `Ngò Rí`, `Húng Quế`, `Dưa Leo`, `Chuối`, `Dưa Hấu`, `Dưa Gang`), Cây ăn trái thu 3 lần (`Xoài`, `Dừa`, `Đu Đủ`, `Quýt Cái Bè`, `Mít`, `Vú Sữa`, `Sầu Riêng`), và 8 Cây kiểng (+ `Sen Cổ`).
* **Phân bón & Độ ẩm thực**: Tưới nước giữ ẩm **1 giờ thực**; đất khô giảm tốc độ lớn còn `0,5×`; cây chín để quá **48 giờ thực** sẽ héo. Phân `Ure` (+30%, chai đất sau 4 lần), `Phân Chuồng` (+35% & cải tạo đất), `Bùn Phù Sa` (+50% cho 4 ô & cải tạo đất).

### 🐄 2. Chăn Nuôi, Bếp 13 Món & Đơn Đặt Hàng
* **4 loại chuồng**: `Gà`, `Vịt`, `Heo`, `Bò` (xây `50k`/`100k`), cho ăn 1 lần bằng nông sản, thu `Trứng` (30 phút, chứa 10), `Sữa Bò` (1 giờ, con cái), `Thịt` (2 ngày). Chuồng xuống cấp theo thời gian thực sau 3 ngày không bảo trì.
* **Bếp Nấu Trong Nhà**: Đi lại gần khu **Bếp Nấu** trong map Nhà để nấu **13 món ăn miền Tây** (bán Chợ / giao đơn) và chế **Thuốc Thảo Dược** (`🧪` hồi 100% MaxHP); có **cảnh báo 10 giây trước khi khét** cho món khó (`Bánh Chuối Hấp`, `Cá Lốc Nướng Trui`). Hỗ trợ mua **bếp thứ 2** (`50k`, thành 4 ô) và thuê (`10k/ngày`) hoặc mua **người phụ bếp** (`150k`) đứng cạnh bếp trong nhà.
* **Đơn đặt hàng**: 5 đơn cơ bản mỗi ngày + 5–10 đơn chợ ngẫu nhiên, trả giá **×1,5**, đơn hết ngày không phạt; đơn đặc biệt của Phú Ông thưởng thêm kim cương.

### 🐾 3. Hệ Thống Thú Bảo (16 Loài · 6 Hệ · Thả Sân)
* **Thả chạy tự do trong Khu Thú Bảo (map Nhà)**: tối đa **5 Thú Bảo** cùng lúc; bấm vào thú để coi tên và tư chất (`S–F`).
* **Chiến đấu theo lượt & Bắt thú**: Đánh Thường, Tuyệt Chiêu (`×2,2`, hồi chiêu 2 lượt), chọn thủ công `🧺 Nơm Thường` (`2.000đ`) hoặc `🕸️ Nơm Bắt Thần Kỳ` (`+40%` tỉ lệ bắt, rớt 5% khi câu cá/xới đất/mở Bình Cổ). Thắng thú hoang `+2.000đ`, thua còn 25% MaxHP.

### 🎣 4. Câu Cá Lắp Bộ 5 Món & Giá Cá Cố Định
* **Giá cá cố định theo loài** (`1.000đ – 20.000đ/con`), cân nặng chỉ lưu kỷ lục; rác `1.000đ`, vỏ ốc `5.000đ`.
* **5 bộ phận lắp bộ (không nâng cấp)**: `Cần`, `Dây`, `Lưỡi`, `Phao`, `Chì` cùng các loại mồi (`Trùn`, `Chuối`, `Bắp`, `Trùn Chỉ`, `Dế Cơm`, `Tép Tẩm Hương`, `Bí Truyền Thần Mồi`), hiển thị đầy đủ chỉ số `+ / −` và lý do ngay trong game.
* **Hụt nền 30% → 10%**, chỉ quay tỉ lệ **gãy đồ khi giật hụt** (đứt dây mất dây + lưỡi + phao + chì đang lắp; câu trúng không gãy).

### 🗺️ 5. Bản Đồ Vòng Tròn 8 Điểm, Đồ Nhặt, Thời Tiết & Tân Thủ
* **Vòng tròn 8 vùng quanh Nông Trại**: `Ruộng Bỏ Hoang → Đồng Cỏ → Rừng Sương Mù → Chợ → Biển Khơi → Hồ Sen → Hầm Mỏ → Núi Cao → Ruộng Bỏ Hoang`. Bản đồ thế giới có sương mù dấu `?` (chỉ xem, không dịch chuyển nhanh).
* **Chợ Miền Tây**: trung tâm mua/bán duy nhất với **7 gian hàng** có 7 người bán đứng tại sạp kèm thoại miền Tây (đi lại gần bấm vào người bán để mở: `Hạt Giống`, `Phân Bón`, `Đồ Câu`, `Gia Súc & Thú Cưỡi`, `Thu Mua`, `Đơn Hàng`, `Phú Ông`).
* **Đồ nhặt đặc sản** (reset mỗi **1 giờ thực**, ra/vào map không reset): Kim cương/Rương `5%`, Thảo Dược / Nấm Rừng / Củ Sen `10%`.
* **Thời tiết động**: mỗi đợt dài **120 giây (2 phút)** (`Mưa` tự ẩm ruộng & +10% cá cắn nhanh, `Nắng Đẹp` cây lớn +10% & đất khô nhanh hơn, `Sương Mù` thêm thú hoang).
* **Thú cưỡi ở Gian Gia Súc**: `Cưỡi Heo` (`30 💎`), `Xe Đạp` (`50 💎`), `Xe Honda Dream` (`100 💎`).
* **Hướng dẫn 8 bước & Quy đổi Save Cũ**: người mới khởi đầu `30.000đ` và sẵn **5 phần mồi trùn** để câu ngay, đi theo chuỗi 8 bước (`+2.000đ/bước`, `+10.000đ` cuối chuỗi, có nút `Bỏ qua`) mở khóa Điểm Danh (`5k → 30k + 10 💎`), Nhiệm Vụ Ngày (`5k/8k/10k` + `15k`) và Thành Tựu. Save cũ tự quy đổi sang hệ mới và bảo toàn tiền, kim cương, thú, túi đồ, đất.

---

## 🎮 Điều Khiển
* **Di chuyển**: `WASD` / Mũi tên, click chuột trên map hoặc Joystick cảm ứng trên Mobile.
* **Tương tác**: Phím `E` / `Space` hoặc nút ngữ cảnh bên phải.

---

## 🔐 Bảo Mật & Kiến Trúc
* Toàn bộ game nằm trong [index.html](file:///C:/Users/nghia/Desktop/New%20game/index.html) (HTML5 Canvas + Vanilla ES6+), lưu tự động vào `localStorage` mỗi 30 giây và đồng bộ tùy chọn qua Firebase Auth + Firestore khi đăng nhập.
* Tính năng PK/giao dịch online giữ tắt (`FEATURE_PK_TRADE_ENABLED = false`); không ghi trường `password` plaintext lên Firestore.

---

## 📄 Giấy Phép
Dự án phát hành theo [MIT License](LICENSE).
