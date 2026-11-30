# 🌾 Nông Trại & Thú Bảo Miền Tây – RPG 2D

![RPG Miền Tây](https://img.shields.io/badge/Genre-2D%20Canvas%20RPG-yellow)
![Language](https://img.shields.io/badge/Language-Nam%20B%E1%BB%99%20Vi%E1%BB%87t%20Nam-green)
![License](https://img.shields.io/badge/License-MIT-blue)

Game nhập vai 2D phong cách **Nông Trại & Săn Bắt Thú Bảo Miền Tây** chạy mượt mà trực tiếp trên trình duyệt web (HTML5 Canvas), sử dụng thuần ngôn ngữ Nam Bộ cực kỳ thân thiện và dí dỏm!

---

## 🌟 Tính Năng Nổi Bật

### 🌾 1. Nông Trại & Bếp Nấu Miền Tây
* **Trồng chọt & Thu hoạch**: Gieo hạt Lúa Vàng, Bắp Nếp, Chuối Xiêm, Sen Hồng.
* **Bếp Nấu Bà Tư**: Chế biến *Cơm Lúa Trắng, Bánh Bắp Ngọt, Chuối Nướng Mật, Chè Sen Nhung* giúp hồi máu cấp tốc hoặc tăng Máu tối đa cho Thú Bảo.

### 🐾 2. Hệ Thống Thú Bảo (16 Loài · 6 Hệ Thuộc Tính)
* **Xuất hiện trực tiếp trên Map (Wild Pet NPCs)**: Thú hoang di chuyển tự do bằng Pixel Physics, tự đổi hướng, nảy tường và cảnh báo dấu `!` khi bạn lại gần.
* **6 Hệ Thuộc tính**: ⚡ **Lôi** · ⛰️ **Thổ** · 🔥 **Hỏa** · 💧 **Thủy** · 🌿 **Mộc** · ✨ **Đặc Biệt**.
* **7 Cấp Tư Chất (S, A, B, C, D, E, F)**:
  - **Sức mạnh khởi điểm Cấp 1**: Tư chất S (+25% chỉ số gốc), F (-30% chỉ số gốc).
  - **Tăng trưởng khi Level Up**: S (+15% chỉ số/cấp), F (+4% chỉ số/cấp).
* **Đồ họa SVG Animated**: Thú cưng như *Gà Đá Chọi* và *Chó Cỏ Giữ Nhà* sở hữu hiệu ứng hoạt họa SVG cực nét (thở, nháy sét, lơ lửng đá).
* **Quản lý & Bán Pet**: Xem trang thông tin chi tiết từng Pet, xuất trận hoặc **Bán Pet** lấy Tiền.

### ⚔️ 3. Cơ Chế Chiến Đấu & Bắt Thú
* **Đụng là đánh**: Đi lại gần đụng thú hoang trên map để mở màn hình chiến đấu.
* **Quy tắc chiến đấu theo lượt nghiêm ngặt**: Ra chiêu ➔ Đợi đối thủ phản đòn ➔ Đến lượt kế tiếp. Có thời gian hồi chiêu (Cooldown 2 lượt) cho Tuyệt kỹ để chống spam chiêu.
* **Hành động chiến đấu**: *Đánh Thường*, *Tuyệt Chiêu* (Hồi chiêu 2 lượt), *Quăng Nơm* (Bắt thú), *Tẩu Thoát* an toàn khi yếu máu.
* **Tự động hồi máu**: Thú bảo hồi **5%–10% MaxHP mỗi giờ** khi nghỉ ngơi ngoài trận đấu, tùy theo tư chất (E: 5%, D: 6%, C: 7%, B: 8%, A: 9%, S: 10%).

### 🌤️ 4. Thế Giới 8 Bản Đồ & Hệ Thống Thời Tiết Động (Dynamic Weather)
* **8 Bản đồ**: 🏡 Nông Trại, 🌾 Đồng Ruộng, 🌫️ Rừng Sương Mù, 🪷 Hồ Sen, ⛏️ Hầm Mỏ, 🏔️ Núi Cao, 🌿 Đồng Cỏ, 🌊 Biển Khơi.
* **Chu kỳ thời gian**: Ngày ☀️ -> Hoàng Hôn 🌇 -> Đêm Trăng 🌙 -> Bình Minh 🌅 (Út có đèn lồng ấm áp soi đường khi trời tối).
* **Các kiểu thời tiết sống động**:
  - ☀️ **Nắng Đẹp**: Tia nắng chiếu xiên (God-rays / Volumetric Sunbeams) xuyên qua tán dừa.
  - 🍃 **Gió Lộng Nam Bộ**: Những luồng gió thổi cuốn theo lá cây và làm rặng dừa đung đưa mạnh mẽ.
  - 🌦️ **Mưa Bóng Mây**: Giọt mưa nhẹ hạt rơi nghiêng, mặt đất có vũng nước bắn tung tóe.
  - 🌧️ **Mưa Dông Sấm Chớp**: Bầu trời tối sầm, gió rít giật mạnh và tia sét chớp sáng rạch ngang chân trời.
  - 🌫️ **Sương Mù Buổi Sớm**: Từng dải sương khói bồng bềnh trôi nhẹ trên mặt đất và mặt sông.
  - ☁️ **Trời Râm Mát**: Ánh sáng dịu nhẹ dễ chịu.
  - 🌈 **Cầu Vồng Sau Mưa**: Cơ hội hiếm xuất hiện vòng cung cầu vồng 7 sắc rực rỡ bắc ngang bầu trời sau mỗi cơn mưa!
* **Hiệu ứng đồ họa**: Vignette tối góc, hạt sáng/đom đóm lơ lửng, cổng dịch chuyển huyền ảo, Minimap góc dưới màn hình.

### 💾 5. Hệ Thống Lưu Game & Hướng Dẫn Tân Thủ
* **📖 Sổ Tay Hướng Dẫn Tân Thủ**: Ấn nút `📖` trên thanh HUD để xem lại toàn bộ bí kíp trồng chọt, bắt thú, tư chất S-F và chiến đấu. Nếu là người chơi mới, bảng hướng dẫn sẽ tự động bật lên khi lần đầu vào game!
* **💾 Lưu & Tải Tiến Trình (Offline-First: LocalStorage + Firebase)**:
  - Game hoạt động theo hướng **offline-first**: luôn lưu vào **LocalStorage** của trình duyệt (tự động mỗi **30 giây**, hoặc sau khi thắng trận / bắt pet mới / mua bán) và có thể chơi đầy đủ khi mất mạng hoặc chưa đăng nhập. Người chơi có thể bấm nút `💾` trên thanh HUD để lưu chủ động bất kỳ lúc nào.
  - Khi **đăng nhập tài khoản** và có mạng, dữ liệu lưu tự động chỉ được đồng bộ lên **Firebase (Auth Profile + Firestore)** khi có thay đổi so với lần đồng bộ trước và giãn cách tối thiểu **3 phút** giữa hai lần tự động; lưu tay (`💾`) và đăng xuất sẽ đồng bộ ngay.
  - Khi mở game: bản lưu trong máy được tải trước, bản trên mây chạy song song với giới hạn chờ **4 giây** — nếu bản trên mây mới hơn và hợp lệ thì được áp dụng, ngược lại dùng bản lưu trên máy. Trường hợp dữ liệu lưu bị hỏng, game tự khôi phục trạng thái mặc định và vẫn mở khóa điều khiển bình thường.
  - Mỗi khi F5 hoặc mở lại trình duyệt, tiến trình game (Tiền, Bản đồ hiện tại, Vị trí nhân vật, Túi đồ, Thú bảo) được khôi phục từ bản lưu gần nhất.
  - Có sẵn nút **Xóa Dữ Liệu & Chơi Lại Từ Đầu** trong sổ tay tân thủ.

### 🎮 6. Điều Khiển
* **Di chuyển**: Phím `WASD` / Mũi tên.
* **Click-to-move**: Click chuột trên map để nhân vật tự dò đường tới vị trí mong muốn.
* **Tương tác**: Phím `E` / `Space` hoặc bước vào ô cổng dịch chuyển.

### 📋 7. Điểm Danh, Nhiệm Vụ Ngày & Thành Tựu (Offline)
* **Nút `📋 Hằng ngày` trên HUD**: Mở bảng gồm 3 tab **Điểm danh | Nhiệm vụ | Thành tựu**, kèm chấm đỏ thông báo khi có phần thưởng chưa nhận.
* **Điểm danh hằng ngày**: Chuỗi 7 ngày liên tiếp (ngày 1–6 thưởng từ 100 đến 500 vàng, ngày 7 thưởng **10 kim cương**), hết ngày 7 quay lại ngày 1; bỏ lỡ 1 ngày sẽ reset chuỗi về ngày 1.
* **Nhiệm vụ ngày**: Mỗi ngày rút ngẫu nhiên 3 nhiệm vụ không trùng từ 7 loại hoạt động (trồng cây, thu hoạch, câu cá, thắng trận, nấu ăn, bắt thú, kiếm vàng); hoàn thành cả 3 nhận thêm **200 vàng**.
* **Thành tựu**: 22 cột mốc tích lũy và sưu tập (thu hoạch, câu cá, thắng trận, bắt thú, nấu ăn, kiếm vàng, sưu tầm 8/16 loài, thú đạt Lv.10/Lv.20, chuỗi điểm danh 7 ngày).
* Cả 3 hệ thống chạy hoàn toàn cục bộ theo ngày giờ trên thiết bị, không phát sinh request mạng riêng và tự động lưu cùng tiến trình save hiện có.

### 🌦️ 8. Mùa Vụ & Chợ Giá Theo Ngày (Offline)
* **Chu kỳ 4 mùa (3 ngày thật / mùa, đủ 12 ngày 1 vòng)**: `🌸 Xuân → ☀️ Hạ → 🍂 Thu → ❄️ Đông`, suy ra từ ngày local của thiết bị kể từ mốc `2026-01-01`. Giao diện hiển thị nhãn mùa trên HUD, phủ màu nhẹ toàn màn hình và thông báo 1 lần khi sang mùa mới.
* **Ảnh hưởng mùa lên cây trồng**: Không khóa bất kỳ cây/cá/thú nào. Cây trồng đúng mùa hợp mọc nhanh hơn **20%** (thời gian `× 0.8`) và giá bán nông sản tăng **20%** (`× 1.2`); cây trồng trái mùa đối nghịch (cách 2 mùa) mọc chậm hơn **25%** (`× 1.25`).
* **Ảnh hưởng mùa lên cá & thú hoang**: Khi câu cá, 3 loài cá đang mùa có trọng số xuất hiện `× 1.5` trong nhóm cá của bản đồ hiện tại. Hệ thống thú hoang xuất hiện theo danh sách cố định từng bản đồ (`forEach` không có trọng số ngẫu nhiên theo loài) nên không áp trọng số nhân riêng.
* **Chợ giá theo ngày (Tab `💰 Bán Hàng` & Túi đồ)**: Giá bán nông sản và thủy sản biến động tất định theo ngày trong khoảng **0.70× – 1.50×** (làm tròn bội `0.05`), cộng thêm **1 mặt hàng sốt giá** mỗi ngày bán giá **× 2.00** (nhân chồng với hệ số mùa nếu là nông sản hợp mùa). Giá mua hạt giống, vật phẩm và đồ câu không thay đổi. Cả mùa vụ và chợ giá đều chạy cục bộ và không phát sinh request mạng thêm.

---

## 🚀 Hướng Dẫn Đăng Lên GitHub Pages (Miễn Phí)

1. Tạo một repository mới trên GitHub (Ví dụ: `nong-trai-mien-tay`).
2. Tải các file trong thư mục này lên repository (`index.html`, `README.md`, `LICENSE`, `.gitignore`).
3. Vào phần **Settings** -> **Pages** của repository trên GitHub.
4. Tại mục **Build and deployment / Branch**, chọn `main` (hoặc `master`) và chọn thư mục `/ (root)` -> ấn **Save**.
5. Đợi khoảng 1-2 phút, GitHub sẽ cấp cho bạn một đường link game dạng:
   `https://<ten-user>.github.io/nong-trai-mien-tay/`

---

## 🧱 Kiến Trúc
* Toàn bộ game nằm trong một file `index.html` duy nhất (khoảng 8.200 dòng gồm HTML, CSS và JavaScript). Cách này giúp triển khai lên GitHub Pages đơn giản, không cần bước build, phù hợp quy mô đồ án cá nhân.
* Nếu phát triển tiếp ở quy mô lớn hơn, hướng tách module dự kiến: dữ liệu game (loài thú, vật phẩm, công thức nấu ăn) tách thành các file dữ liệu riêng; engine (vòng lặp game, bản đồ, chiến đấu) và giao diện (HUD, cửa sổ) tách thành các module ES riêng; lớp đồng bộ Firebase tách thành một module độc lập.

---

## 🛠️ Công Nghệ Sử Dụng
* **HTML5 Canvas & Pure Vanilla JavaScript (ES6+)**
* **TailwindCSS (CDN)** cho UI glassmorphism hiện đại
* **FontAwesome 6.4** cho icons
* **SVG & CSS Animations** cho hiệu ứng Thú Bảo

---

## 🔐 Bảo Mật Dữ Liệu
* Firebase config trong frontend là thông tin công khai theo thiết kế của Firebase; việc bảo vệ dữ liệu người chơi dựa vào Firestore Security Rules.
* Rules hiện tại yêu cầu người dùng phải đăng nhập mới đọc/ghi được dữ liệu, chặn toàn bộ truy cập ẩn danh từ bên ngoài.
* API key của project được giới hạn chỉ dùng với các API cần thiết (API restrictions trong Google Cloud Console).
* API key còn được giới hạn theo website (HTTP referrers): chỉ domain GitHub Pages của game và localhost lúc phát triển mới dùng được key này.
* Mật khẩu tài khoản do **Firebase Authentication** quản lý (đăng ký/đăng nhập qua Firebase Auth, tên tài khoản được ánh xạ thành email nội bộ của game); tài liệu người chơi trên **Firestore không ghi và không đọc field `password`**, và panel quản trị cũng không hiển thị mật khẩu.
* Dữ liệu tài khoản cục bộ trong `localStorage` chỉ lưu trên chính trình duyệt của người chơi để hỗ trợ đăng nhập và chơi tiếp khi ngoại tuyến, không gửi lên Firestore.
* Tài khoản admin trong game chỉ là tiện ích phía client (hiển thị panel quản trị và danh sách người chơi online), không phải cơ chế phân quyền phía server; tài khoản admin vẫn được bảo vệ bằng mật khẩu Firebase Authentication như mọi tài khoản khác.

---

## 📄 Giấy Phép
Dự án được phát hành theo giấy phép [MIT License](LICENSE).
