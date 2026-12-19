---
name: pinkstorm-football-highlights
description: Rà video iPhone sân 7, chọn bàn và cơ hội của hai đội với ưu tiên FC PinkStorm, dựng nháp highlight YouTube 16:9, đối chiếu và sửa tỷ số theo mốc bàn.
---

# Quy trình dựng PinkStorm

Dùng [mẫu Bình Minh](references/binh-minh-workflow.md) cho nhịp dựng, nhạc, chuyển cảnh và kiểm bản duyệt. Các thông số của trận mẫu là điểm xuất phát, không phải chỉ tiêu cố định.

## 1. Kiểm nguồn
- Xác nhận đúng một video trận từ file đọc được hoặc media đã import vào đúng project ChatCut; kiểm thời lượng, chiều xoay, khả năng xem khung hình và audio riêng nếu có. Không có video hoặc không xem được hình: báo rõ, không đoán pha.
- Kiểm thông số thực của file nguồn (độ phân giải và fps), không suy ra từ tên file hoặc menu YouTube. Nếu có nhiều bản của cùng một trận, ưu tiên bản tốt nhất còn có sẵn, ví dụ 1440p hoặc 2160p nếu nguồn có chất lượng đó. Không tự tải nguồn mới nếu chưa được yêu cầu.
- Ghi đội, màu áo thật, thứ tự trái/phải của scorebug và tỷ số cuối nếu được cung cấp. Nếu thiếu, vẫn dựng nháp; chỉ ẩn ô dữ liệu chưa chắc hoặc toàn scorebug nếu hai đội chưa thể phân biệt. Đổi sân giữa hiệp không đổi thứ tự scorebug. Nếu chỉ có phút thi đấu do người dùng nói, tìm vị trí tương ứng trong video; không coi tự động trùng timecode nguồn.

## 2. Rà một lượt và lưu mốc
- Chia nguồn thành cửa sổ 5–10 phút, gối đầu 10–15 giây; lưu tiến độ và mốc vào một bản ghi trận tại reports/. Tua nhanh rộng để tìm ứng viên rồi xem kỹ đoạn ngắn quanh cú sút hoặc giao giữa. Không dựa vào transcript, tiếng hò, một ảnh đơn hoặc cú lia. Gộp các lần thấy lại cùng pha tại ranh giới đoạn; không bỏ sót trước/sau ranh giới.
- Giữ mọi bàn đã xác nhận của hai đội nếu có hình dùng được. Sau đó ưu tiên các pha thực sự có thể thành bàn: áp sát khung thành với bóng trong tầm xử lý, đối mặt, sút trúng đích hoặc sát gôn, trúng cột/xà, cứu thua và đá bồi. Ưu tiên PinkStorm khi các pha tương đương, nhưng không bỏ cơ hội rõ của đối thủ. Không giữ mọi cú sút yếu hoặc mọi lần đưa bóng vào phần sân đối phương.
- Giữ ban bật, qua người hay phòng ngự nếu đáng xem hoặc tạo ra/ngăn một pha nguy hiểm. Loại bóng chết, chuyền vô thưởng vô phạt và cảnh không thấy diễn biến. Sút và đá bồi liền nhau có thể gộp một clip.
- Khi người dùng gửi mốc highlight trong lúc dựng, coi đó là mốc tìm kiếm, không phải điểm cắt. Tìm mốc trong video nguồn (nếu ghi là mốc trên timeline nháp, đối chiếu về nguồn), bắt đầu xem khoảng 3 giây trước mốc, rồi xem tiếp đến khi pha kết thúc. Nếu pha đã diễn ra lúc bắt đầu xem, lùi thêm đến đường chuyền, pha đoạt bóng hoặc nhịp mở đầu cần thiết. Tự chọn điểm vào/ra dựa trên diễn biến thực tế, giữ trọn đợt bóng, kể cả đá bồi hoặc cứu thua nối tiếp; không cắt cứng theo công thức mốc trừ 3 giây. Tự đối chiếu hình để phân loại pha, không mặc định là bàn; nếu không thấy rõ thì ghi cần xác minh. Nếu pha đã có, chỉnh clip hiện tại và cập nhật nhật ký thay vì chèn trùng.
- Mỗi mốc ghi theo mẫu ở references/event-log.md. Không quét lại toàn bộ sau khi user chỉ sửa một pha.

## 3. Chốt tỷ số không đoán bừa
- Bàn đã xác nhận: người dùng xác nhận, hoặc video cho thấy bóng qua vạch và không có dấu hiệu bị hủy. Ghi bằng chứng và đội được cộng, không tự gán cầu thủ.
- Khi gôn khuất: tìm giao bóng giữa sân và tua ngược lại; nếu là lần giao sau một bàn hợp lệ, đội thực sự giao bóng là đội vừa thủng lưới. Giao đầu trận/đầu hiệp, sau gián đoạn hoặc khi không rõ đội giao không phải bằng chứng. Nếu chỉ có tín hiệu gián tiếp, đánh dấu cần xác minh. Tỷ số FT là tổng đối chiếu, không dùng để bịa bàn hoặc timestamp.
- Dựng chronologically. Cộng ngay sau bàn xác nhận, không cộng tại cảnh giao lại; không cộng khi replay. Nếu một bàn chưa rõ có thể làm lệch chuỗi về sau, ẩn tỷ số từ đó đến mốc chắc tiếp theo; có thể hiện FT riêng ở cuối nếu user xác nhận. Nhận sửa dạng “mm:ss, bàn/không bàn, đội”, cập nhật nhật ký và tính lại mọi mốc sau đó.

## 4. Dựng bản nháp và bàn giao để duyệt
- Bản ngang 16:9. Mở bằng tiêu đề “PinkStorm FC vs [tên đối thủ]”, có thể đặt trên cảnh sân; thiếu tên thì dùng nhãn tạm, không tự đoán. Sau tiêu đề, dựng theo thứ tự trận. Giữ đường chuyền mở pha, kết quả và phản ứng cần thiết; cắt thời gian chết, không ép thời lượng. Mốc tham khảo: vào trước điểm chính 4–8 giây và ra sau 2–4 giây; nới nếu cần hiểu pha phối hợp.
- Cho người xem thấy bàn ở tốc độ thật trước. Sau mỗi bàn xác nhận có hình đủ rõ, chèn một replay từ chính nguồn, gắn nhãn “REPLAY” và tua chậm chọn lọc ở cú dứt điểm/khoảnh khắc bóng qua vạch (thường 0,5–0,75×, tùy độ mượt). Zoom nhẹ chỉ khi vẫn thấy bóng và khung thành; ưu tiên giữ góc rộng nếu zoom làm mất ngữ cảnh. Không dựng lại bàn khuất, không replay như bàn với pha còn nghi, không cộng tỷ số lần nữa. Hết replay thì trở lại diễn biến trận.
- Tắt toàn bộ tiếng gốc, kể cả replay. Đặt nhạc đã được người dùng chọn trên track riêng; lặp vừa đủ đến hết, nối bằng crossfade ngắn và fade đầu/cuối. Kiểm mức âm, không vỡ tiếng và không bị hụt hoặc gãy ở chỗ lặp. Không tự tái sử dụng `Stay With Me` cho trận khác nếu người dùng chưa chọn. Nếu chưa có nhạc, để bản nháp im lặng.
- Dùng logo chính thức FC PinkStorm do người dùng cung cấp. Preset chuyển cảnh logo khoảng 1,1 giây, có nhịp giữ ngắn để đọc được logo trên điện thoại; chỉ dùng ở điểm chuyển hợp lý (ví dụ vào replay hoặc sang phần mới), không che bóng/gôn lúc then chốt. Nếu thiếu logo, dùng cắt thẳng và báo thiếu, không lấy logo trên mạng hay tự vẽ thay.
- Dùng đúng project ChatCut, dựng bằng các clip và track chỉnh sửa được, mở timeline để người dùng theo dõi khi công cụ cho phép. Giữ nguyên file gốc. Nếu không có ChatCut hoặc không xem được footage, bàn giao các mốc đã xác minh và báo rõ phần còn thiếu. Không tự render hoặc export, kể cả bằng FFmpeg; người dùng duyệt rồi tự bấm Export. Không tự upload footage hay đăng video.
- Chất lượng bàn giao: đặt timeline và gợi ý thiết lập Export theo độ phân giải và fps của nguồn chất lượng cao nhất, phù hợp tỷ lệ đầu ra. Với bản YouTube ngang, giữ 1440p/2160p và fps gốc (ví dụ 2160p60), không mặc định 1080p; không tăng fps hoặc phóng nguồn thấp lên để gắn nhãn chất lượng cao. Có thể dùng proxy để tua mượt, nhưng phải dùng lại nguồn tốt nhất khi xuất. Nếu giới hạn công cụ hoặc nền tảng buộc hạ, báo trước và để người dùng quyết định. Khi có file đã xuất, kiểm thông số thực và đối chiếu với nguồn trước khi bàn giao bản cuối.
- Kiểm tiêu đề, thứ tự pha, bóng/gôn còn trong khung, replay mượt, tỷ số chỉ nhảy một lần mỗi bàn, logo có nhịp giữ dễ thấy, nhạc chạy đến hết và audio gốc đã tắt. Gửi timeline nháp cùng các pha còn nghi để người dùng chỉ mốc sửa.
