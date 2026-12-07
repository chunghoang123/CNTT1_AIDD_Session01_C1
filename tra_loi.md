# Bài C1: Chỉ ra từng dòng sai của diff và hậu quả

- **Dòng `const today = now.toISOString().slice(0, 10);`**: Lấy ngày theo giờ UTC thay vì giờ máy (`todayLocal(now)`). Hậu quả là vào buổi sáng sớm trước 07:00 theo giờ Việt Nam (ví dụ 06:30 ngày 08/12), `today` bị lùi về ngày hôm trước (`2026-12-07`), khiến danh sách hiển thị nhầm việc của ngày hôm qua thay vì hôm nay.
- **Dòng `return tasks.filter(t => t.due === today);`**: Thiếu điều kiện `!t.done` (chưa xong) theo định nghĩa của chị Linh. Hậu quả là các việc đã hoàn thành nhưng có hạn hôm nay (ví dụ T5 ngày `2026-12-07`) vẫn bị hiện ra trong mục "Hôm nay cần xong".
