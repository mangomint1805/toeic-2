# toeic-2

Kho phụ chứa **audio và hình** của các đề TOEIC mới cho web luyện đề
https://mangomint1805.github.io/toeic/ (web chính sắp chạm giới hạn 1 GB của GitHub Pages).

- `audio/tN/`, `img/tN/`: file của đề N. Trang làm bài của web chính tự lấy file ở đây với các đề mới.
- Nội dung câu hỏi (sách có bản quyền) **không** nằm trong repo này: để ở Firestore, học viên phải đăng nhập Google mới xem được.
- Audio nén giống web chính: MP3 mono 48 kbps · 24 kHz (`ffmpeg -i in.mp3 -c:a libmp3lame -b:a 48k -ar 24000 -ac 1 out.mp3`).

Bộ đề dự kiến:
- 63–72: 영단기 토익 실전 1000제 1 (bộ xanh cam), 10 đề
- Economy TOEIC 1000 Vol 1–5
