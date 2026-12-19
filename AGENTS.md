# FC PinkStorm football editing

- Khi user nhờ rà pha, dựng highlight, sửa tỷ số hoặc render trận sân 7, dùng skill .agents/skills/pinkstorm-football-highlights/SKILL.md. Chỉ đọc các file hỗ trợ cần thiết.
- Nguồn là một video iPhone ngang quay liên tục, có thể lia hoặc chỉ thấy một gôn. Dựng bản nháp trước rồi cho người dùng sửa các mốc thay vì chờ duyệt toàn bộ.
- YouTube 16:9, ưu tiên PinkStorm nhưng không bỏ bàn/cơ hội đáng kể của đối thủ. Giữ file nguồn nguyên vẹn. Tắt audio gốc, chỉ thêm audio người dùng gửi. Dừng ở timeline để người dùng duyệt và tự bấm Export. Không tự tải video tham chiếu, upload footage, xuất bản, hoặc thiết lập tự động lấy/đẩy dữ liệu.
- Dùng preset Bình Minh cho cách cắt, mix nhạc và chuyển cảnh: xem `references/binh-minh-workflow.md` trong thư mục skill. Tìm nhạc và logo chính thức do người dùng cung cấp trong `assets-local/` hoặc theo đường dẫn của máy hiện tại; không tự thay bằng asset khác. Giữ logo đọc được ở chuyển cảnh khoảng 1,1 giây. Nhạc lặp mượt đến hết nếu đã được chọn; nếu thiếu, để nháp im lặng và báo rõ.
- Mặc định giữ độ phân giải và tốc độ khung hình thực của bản nguồn chất lượng cao nhất: nguồn 1440p/2160p thì không hạ xuống 1080p, nguồn 1080p thì không phóng lên 4K. Dùng proxy nhẹ để dựng nếu cần nhưng xuất từ nguồn chất lượng cao; chỉ hạ chất lượng khi user yêu cầu hoặc khi có giới hạn đã báo rõ.
- Không khẳng định đã xem, dựng hay xuất khi công cụ chưa thực hiện được. Không thay model hoặc chi phí xuất tự động; lưu checkpoint cục bộ để có thể tiếp tục.
