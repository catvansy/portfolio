# Mẫu CV AI Engineer Intern (Giống layout LaTeX 1 trang A4)

Mình tạo sẵn 3 định dạng chỉnh sửa + 1 bản PDF xem trước trong thư mục này để bạn chọn cách sửa tiện nhất:

1. **`cv-ai-engineer-intern.docx`** — Mở trực tiếp bằng **Microsoft Word** hoặc tải lên **Google Docs** để sửa chữ, chèn ảnh 3x4 vào khung bên trái rồi xuất PDF.
2. **`cv-ai-engineer-intern.html`** (kèm bản xuất sẵn **`cv-ai-engineer-intern.pdf`**) — Sửa trực tiếp bằng VS Code / Notepad, sau đó mở file `.html` bằng Edge/Chrome và bấm `Ctrl + P` -> **Save as PDF** (chọn A4, tắt Headers and footers). Để chèn ảnh thật, thay thẻ `<svg>...</svg>` trong `.photo-box` bằng `<img src="ten-anh.jpg" alt="Portrait" />`.
3. **`cv-ai-engineer-intern.tex`** — Copy dán vào **Overleaf** nếu muốn biên dịch bằng LaTeX thuần (ra đúng font Computer Modern chuẩn học thuật).

## Checklist bắt buộc trước khi gửi CV
- [ ] Thay toàn bộ các phần nằm trong dấu ngoặc vuông `[...]` (Họ tên, SĐT, Email, link GitHub thật, Trường, GPA, Ngày tháng).
- [ ] Chỉ giữ lại các kỹ năng trong `TECHNICAL SKILLS` mà bạn thực sự hiểu và trả lời được khi phỏng vấn.
- [ ] Hoàn thành 2 project và chạy `eval/run_eval.py` lấy **số liệu thật** điền vào các chỗ `[N]`, `[X]%`, `[Y]%`, `[M]`, `[A]%`, `[B]%`, `[C]%` (tuyệt đối không điền bừa số liệu khi chưa chạy).
- [ ] Kiểm tra lại bản PDF cuối cùng đảm bảo vừa khít **1 trang A4** và link GitHub/Portfolio bấm được.
