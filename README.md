# PinkStorm Football Highlights

Bộ rule, skill và prompt cho Codex dựng highlight bóng đá sân 7 của FC PinkStorm. Repo không chứa video, nhạc hoặc logo và không tự động tải hay đăng YouTube.

## 1. Cài trên Mac hoặc Windows

Mở Terminal trên Mac hoặc PowerShell trên Windows và chạy:

```sh
git clone https://github.com/AnhQuan4554/pinkstorm-football-highlights-skill.git
cd pinkstorm-football-highlights-skill
```

Trong Codex Desktop, chọn **thư mục vừa clone** làm local project rồi mở chat mới. Nếu dùng Codex CLI, chạy `codex` từ thư mục đó. Giữ nguyên thư mục ẩn `.agents`: Codex dùng nó để tìm skill của repo.

## 2. Dựng một trận

Mở [mẫu lệnh mỗi trận](prompts/FIRST-RUN.md), hoặc gửi thẳng lệnh này rồi điền thông tin:

```text
Dùng $pinkstorm-football-highlights và prompts/FIRST-RUN.md.
Video trên máy này: [đường dẫn đầy đủ tới .MOV hoặc .MP4].
Đội trái / phải trên bảng tỷ số: [tên và màu áo].
Tỷ số cuối theo thứ tự trái–phải: [nếu biết]. Dựng timeline nháp để tôi duyệt; không export.
```

Chọn GPT-6.1 Sol mức Medium nếu có trong picker. Nếu skill không hiện, kiểm tra đã mở đúng thư mục repo rồi mở chat Codex mới. Nếu Codex không đọc được đường dẫn video nằm ngoài workspace, cấp quyền đọc đúng đường dẫn hoặc đặt bản sao trong `input/`; không commit thư mục này.

Ưu tiên timeline ChatCut chỉnh sửa được. Bản nháp ngang 16:9, mở bằng tên hai đội, ưu tiên bàn và pha nguy hiểm, replay chậm bàn đã xác nhận. Tắt tiếng gốc; chỉ dùng audio người dùng cung cấp. Chỉ đổi tỷ số khi đủ bằng chứng. Khi xem nháp, có thể sửa bằng một câu, ví dụ: “12:34 trong video là bàn PinkStorm; 28:10 không vào; thêm pha ban bật ở 31:12.” Người dùng duyệt rồi tự bấm Export.

Mặc định giữ độ phân giải và fps thực của nguồn tốt nhất cho bản YouTube. Nếu có nguồn 1440p hoặc 2160p thì không hạ xuống 1080p; nếu chỉ có 1080p thì không phóng lên 4K. Có thể dựng với proxy nhẹ nhưng bản xuất phải dùng nguồn chất lượng cao nhất.

## 3. Preset Bình Minh và asset dùng lại

Xem [mẫu dựng Bình Minh](.agents/skills/pinkstorm-football-highlights/references/binh-minh-workflow.md). Trên **mỗi máy**, đặt bản logo chính thức và nhạc bạn muốn dùng vào `assets-local/` trong thư mục repo, hoặc chỉ đường dẫn riêng trong prompt. Git đồng bộ hướng dẫn và thông số dựng, **không** đồng bộ các file media. Chuyển logo và nhạc được phép dùng giữa hai máy bằng thư mục riêng nếu cần.

## 4. Đồng bộ hai máy

- **Trước khi làm:** vào thư mục repo, chạy `git pull --ff-only`, sau đó mở chat Codex mới để dùng rule mới.
- **Sau khi sửa:** chỉ stage các file rule, skill hoặc prompt đã sửa, xem lại bằng `git diff --cached`, rồi commit và `git push`. Máy kia chỉ cần pull.
- Video gốc, bản render, nhật ký trận và đường dẫn riêng của từng máy không đưa lên repo public. `.gitignore` đã loại các định dạng video phổ biến và các thư mục `input/`, `output/`, `reports/`.

## File chính

- [AGENTS.md](AGENTS.md): rule áp dụng cho project.
- [SKILL.md](.agents/skills/pinkstorm-football-highlights/SKILL.md): rà pha, kiểm bàn, cập nhật tỷ số và dựng nháp.
- [FIRST-RUN.md](prompts/FIRST-RUN.md): prompt điền cho từng trận.
