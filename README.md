# 🎲 Oách Game — Sảnh game dân gian hiện đại
**Website phục vụ học tập và đang trong dự án cải tiến, phát triển. Sau đó sẽ được phát hành**

**Oách Game** là một sảnh trò chơi dân gian và chiến thuật theo phong cách **dân gian hiện đại** (tông màu gỗ óc chó, giấy dó và xanh cổ vịt). Toàn bộ dự án được đóng gói trong **1 tệp HTML duy nhất** (`oach-game.html`), không cần cài đặt, không cần đăng ký, không quảng cáo và có thể chơi ngay trên cả máy tính lẫn điện thoại[cite: 1].

---

## ✨ Điểm nổi bật

- **1 tệp tự chứa (Single-file):** Chỉ cần mở `oach-game.html` bằng trình duyệt là chơi ngay, hoạt động ngoại tuyến (chỉ tải thêm font chữ Google Fonts nếu có mạng)[cite: 1].
- **Tối ưu đa thiết bị:** Giao diện Responsive mượt mà trên cả Desktop và Mobile, hỗ trợ thao tác cảm ứng và phím tắt[cite: 1].
- **Âm thanh sống động:** Tích hợp sẵn bộ tổng hợp âm thanh bằng Web Audio API (có nút bật/tắt nhanh trên thanh tiêu đề)[cite: 1].
- **Lưu thống kê tự động:** Ghi nhận tổng số ván, chuỗi thắng Đoán chữ, điểm Ô ăn quan cao nhất và kỷ lục số phát bắn Bắn tàu qua `localStorage` (có cơ chế dự phòng trong bộ nhớ và nút đặt lại thống kê)[cite: 1].

---

## 🎮 Các trò chơi hiện có

### 1. Đoán chữ (Treo cổ / Ô chữ bí mật)
- **Kho từ phong phú:** 6 chủ đề Việt–Anh (*Đồ ăn Việt Nam, Phim & Nhạc, Địa danh, Đời sống & Trường học, Từ lóng, Từ vựng tiếng Anh*) với 3 mức độ (*Dễ, Vừa, Khó*) — tổng cộng 90 từ/cụm từ[cite: 1].
- **Chuẩn tiếng Việt:** Tách riêng chữ **D** và **Đ** trên bàn phím; các chữ cái còn lại tự động mở đủ dấu tiếng Việt[cite: 1].
- **Chế độ tự ra đề (2 người chuyền máy):** Hỗ trợ nhập từ bí mật có che ký tự (`password`) kèm gợi ý để đố bạn bè[cite: 1].
- **Tính năng phụ:** 3 bộ hình minh họa SVG (*Bóng bay, Người tuyết, Treo cổ*), nút *Gợi ý 1 chữ (-1 mạng)* và *Đoán cả cụm từ (-2 mạng nếu sai)*[cite: 1].

### 2. Ô ăn quan
- **Thiết kế truyền thống:** Bàn gỗ khung óc chó, mặt nỉ xanh cổ vịt họa tiết hoa sen cùng quân dân/quan bằng gỗ[cite: 1].
- **Chế độ chơi:** Đấu với **Bot 3 mức độ** (*Dễ, Vừa, Khó*) hoặc **2 người chung máy**[cite: 1].
- **Tùy chỉnh luật & tốc độ:**
  - Chọn tốc độ rải sỏi: `1x`, `1.25x`, `1.5x`, `2x`[cite: 1].
  - Tùy chỉnh giá trị 1 Quan (`5` hoặc `10` điểm) và bật/tắt luật **Quan non**[cite: 1].
  - Hỗ trợ **Hoàn tác** lượt đi và tự động tính toán vay/nợ dân khi hết quân[cite: 1].
- **Tương tác trực quan:** Chạm vào ô dân để hiện 2 mũi tên `← / →` mờ ngay trên ô[cite: 1].

### 3. Bắn tàu (Battleship)
- **Chế độ chơi:** Đấu với **Bot 3 mức độ** (từ bắn ngẫu nhiên, săn theo 8 hướng đến thuật toán mật độ xác suất ở mức Khó) hoặc **2 người chuyền máy** có màn hình che chống nhìn trộm[cite: 1].
- **Tùy chọn hải đồ:** Lưới `8×8` (4 tàu) hoặc `10×10` (5 tàu)[cite: 1].
- **Đặt tàu linh hoạt:** Hỗ trợ 4 hướng (*Ngang →, Dọc ↓, Chéo ↘, Chéo ↗*), ngăn chồng ô/cắt chéo chữ X, nhấn phím **`R`** để xoay nhanh hoặc bấm xếp ngẫu nhiên[cite: 1].
- **Kỹ năng đặc biệt (tùy chọn bật/tắt):**
  - **Radar 2×2:** Soi 4 ô để đếm số phần tàu địch (không mất lượt)[cite: 1].
  - **Bom ngang 3 ô:** Khai hỏa cùng lúc 3 ô liền kề trên 1 hàng ngang[cite: 1].
- **Hiệu ứng:** Đồ họa tàu thép SVG chi tiết kèm hiệu ứng nổ lửa, khói và sóng nước khi bắn trúng/trượt[cite: 1].

---

## 🗺️ Lộ trình phát triển (Sắp ra mắt)

- **Cờ cá ngựa:** 2–4 người hoặc ghép Bot linh hoạt[cite: 1].
- **Cờ tỷ phú:** 2–6 người với bản đồ tỉnh thành Việt hóa và chế độ chơi nhanh[cite: 1].

---

## 🚀 Cách chạy dự án

1. Tải tệp `oach-game.html` (hoặc clone repository này về máy).
2. Nhấp đúp vào `oach-game.html` để mở bằng bất kỳ trình duyệt hiện đại nào (Chrome, Edge, Safari, Firefox...).
3. Chọn trò chơi và thưởng thức!

---

## 🛠️ Công nghệ sử dụng

- **HTML5 / CSS3** (CSS Variables, Grid/Flexbox, Animations, Responsive Design)[cite: 1]
- **Vanilla JavaScript** (ES6+, không sử dụng framework hay thư viện ngoài)[cite: 1]
- **Inline SVG** (hình minh họa, tàu chiến, hoa sen, biểu tượng)[cite: 1]
- **Web Audio API** (tạo hiệu ứng âm thanh trực tiếp bằng code)[cite: 1]
