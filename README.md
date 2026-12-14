# toeic-2

Kho phụ chứa **audio và hình** của các đề TOEIC mới cho web luyện đề
https://mangomint1805.github.io/toeic/ (web chính sắp chạm giới hạn 1 GB của GitHub Pages).

- `audio/tN/`, `img/tN/`: file của đề N. Trang làm bài của web chính tự lấy file ở đây với các đề mới.
- Nội dung câu hỏi (sách có bản quyền) **không** nằm trong repo này: để ở Firestore, học viên phải đăng nhập Google mới xem được.
- Audio nén giống web chính: MP3 mono 48 kbps · 24 kHz (`ffmpeg -i in.mp3 -c:a libmp3lame -b:a 48k -ar 24000 -ac 1 out.mp3`).

Đang có:
- `t21`–`t26`: Listening (Part 1–4) của TOEIC 1000 Listening/Reading Test 1–6 (bộ xanh cam, 영단기 토익 실전 1000제). Phần Reading và Test 7–10 vẫn ở web chính.
- `t261`–`t263`: Hackers TOEIC Listening (Diagnostic Test 50 câu, Actual Test 1–2 mỗi đề 100 câu, format cũ: P1 10 · P2 30 · P3 30 · P4 30). Chỉ có Listening.

Dự kiến thêm: Economy TOEIC 1000 Vol 1–5.
