# toeic-2

Kho phụ chứa **audio và hình** của các đề TOEIC mới cho web luyện đề
https://mangomint1805.github.io/toeic/ (web chính sắp chạm giới hạn 1 GB của GitHub Pages).

- `audio/tN/`, `img/tN/`: file của đề N. Trang làm bài của web chính tự lấy file ở đây với các đề mới.
- Nội dung câu hỏi (sách có bản quyền) **không** nằm trong repo này: để ở Firestore, học viên phải đăng nhập Google mới xem được.
- Audio nén giống web chính: MP3 mono 48 kbps · 24 kHz (`ffmpeg -i in.mp3 -c:a libmp3lame -b:a 48k -ar 24000 -ac 1 out.mp3`).

Đang có:
- `t21`–`t26`: Listening (Part 1–4) của TOEIC 1000 Listening/Reading Test 1–6 (bộ xanh cam, 영단기 토익 실전 1000제). Phần Reading và Test 7–10 vẫn ở web chính.
- `t261`–`t263`: Hackers TOEIC Listening (Diagnostic Test 50 câu, Actual Test 1–2 mỗi đề 100 câu, format cũ: P1 10 · P2 30 · P3 30 · P4 30). Chỉ có Listening.

- `t301`–`t395`: đề format cũ từ Economy TOEIC 1/2/4/5, Big Step TOEIC 3, Tomato Compact (`t301`–`310` Eco 1, `311`–`320` Eco 2, `331`–`340` Eco 4, `341`–`350` Eco 5, `351`–`354` Big Step 3, `361`–`375` Tomato Listening; Tomato Reading `381`–`395` không có media). File ở đây **mã hoá** (`*.x` = IV 12 byte + AES-256-GCM); khoá nằm trong dữ liệu đề ở Firestore (`data.mk`), trang làm bài giải mã bằng `assets/mx.js` của web chính. Audio 40 kbps · 22,05 kHz mono.
- `t401`–`t410`: ETS 2023 Test 1–10 (format mới, đủ 7 part), mã hoá giống trên.
