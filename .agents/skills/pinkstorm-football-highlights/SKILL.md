---
name: pinkstorm-football-highlights
description: Rà video iPhone sân 7, chọn bàn và cơ hội của hai đội với ưu tiên FC PinkStorm, dựng nháp highlight YouTube 16:9, đối chiếu và sửa tỷ số theo mốc bàn.
---

# Quy trình dựng PinkStorm

## 1. Kiểm nguồn
- Xác nhận đúng một video đầu vào, đọc cục bộ được; kiểm thời lượng, chiều xoay, tiếng gốc và công cụ có thể xem khung hình. Không có video hoặc không xem được hình: báo rõ, không đoán pha.
- Ghi đội, màu áo thật, thứ tự trái/phải của scorebug và tỷ số cuối nếu được cung cấp. Nếu thiếu, vẫn dựng nháp; chỉ ẩn ô dữ liệu chưa chắc hoặc toàn scorebug nếu hai đội chưa thể phân biệt. Đổi sân giữa hiệp không đổi thứ tự scorebug. Nếu chỉ có phút thi đấu do người dùng nói, tìm vị trí tương ứng trong video; không coi tự động trùng timecode nguồn.

## 2. Rà một lượt và lưu mốc
- Chia nguồn thành cửa sổ 5–10 phút, gối đầu 10–15 giây; lưu tiến độ và mốc vào một bản ghi trận tại reports/. Tua nhanh rộng để tìm ứng viên rồi xem kỹ đoạn ngắn quanh cú sút hoặc giao giữa. Không dựa vào transcript, tiếng hò, một ảnh đơn hoặc cú lia. Gộp các lần thấy lại cùng pha tại ranh giới đoạn; không bỏ sót trước/sau ranh giới.
- Giữ mọi bàn nhìn được của cả hai đội. Ưu tiên pha PinkStorm: cơ hội rõ, cứu thua khó, sút sát gôn/trúng cột xà, phối hợp, qua người ngẫu hứng hay phòng ngự tốt. Giữ pha đối phương đủ hay hoặc giải thích diễn biến trận. Loại bóng chết, chuyền vô thưởng vô phạt, cảnh không thấy diễn biến. Một cú sút và cú đá bồi liên tục có thể là một clip.
- Mỗi mốc ghi theo mẫu ở references/event-log.md. Không quét lại toàn bộ sau khi user chỉ sửa một pha.

## 3. Chốt tỷ số không đoán bừa
- Bàn đã xác nhận: người dùng xác nhận, hoặc video cho thấy bóng qua vạch và không có dấu hiệu bị hủy. Ghi bằng chứng và đội được cộng, không tự gán cầu thủ.
- Khi gôn khuất: tìm giao bóng giữa sân và tua ngược lại; nếu là lần giao sau một bàn hợp lệ, đội thực sự giao bóng là đội vừa thủng lưới. Giao đầu trận/đầu hiệp, sau gián đoạn hoặc khi không rõ đội giao không phải bằng chứng. Nếu chỉ có tín hiệu gián tiếp, đánh dấu cần xác minh. Tỷ số FT là tổng đối chiếu, không dùng để bịa bàn hoặc timestamp.
- Dựng chronologically. Cộng ngay sau bàn xác nhận, không cộng tại cảnh giao lại; không cộng khi replay. Nếu một bàn chưa rõ có thể làm lệch chuỗi về sau, ẩn tỷ số từ đó đến mốc chắc tiếp theo; có thể hiện FT riêng ở cuối nếu user xác nhận. Nhận sửa dạng “mm:ss, bàn/không bàn, đội”, cập nhật nhật ký và tính lại mọi mốc sau đó.
 
## 4. Dựng và kiểm bản nháp
- Một bản ngang 16:9, ưu tiên recap đủ diễn biến cho đội; không giới hạn 2–4 phút và không kéo dài chỉ để giống video tham chiếu. Giữ trọn bàn và đường chuyền mở pha, bỏ thời gian chết. Bắt đầu khoảng 4–8 giây trước điểm chính, giữ thêm 2–4 giây sau; điều chỉnh theo pha. Giữ tiếng sân, cắt thẳng, ít hiệu ứng, tránh crop mất bóng; chỉ replay nếu giúp nhìn rõ. Dùng màu coral của PinkStorm, không mặc định màu áo thi đấu hay bên trái nếu user dặn khác. Không dùng nhạc từ video mẫu.
- Nếu có ChatCut đang mở đúng project/nguồn, dựng timeline nháp có thể chỉnh. Nếu không, chỉ dùng FFmpeg local khi đã kiểm được hình và có timecode thật. Lưu bản nháp mới ở output/, không ghi đè video gốc. Nếu chưa thể render, bàn giao mốc và nêu đúng blocker, không tự bật xuất cloud có phí.
- Kiểm các điểm vào/ra, bóng/gôn trong khung, không nhầm hai đội, thứ tự và mỗi lần nhảy tỷ số, tiếng gốc, đầu/cuối file. Gửi nháp và các mốc còn nghi; không tự upload hay đăng.
