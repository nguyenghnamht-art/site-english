# Site English – Hướng dẫn sử dụng

Ứng dụng học từ vựng tiếng Anh cho kỹ sư công trường ngầm (cọc khoan nhồi, tường vây, đào đất, tầng hầm, hầm, bê tông, an toàn, họp và báo cáo).

Phiên bản: 17/12/2026 (v2)

## Cách mở

**Cách 1, dùng link Claude (đủ tính năng nhất):**
https://claude.ai/artifact/9YnF16A6sAoHHoGnDRp6s9

**Cách 2, mở file trong máy:**
- Mở `index.html` bằng Chrome hoặc Edge.
- Nếu mic không chạy khi mở file trực tiếp: mở thư mục bằng VS Code, cài extension **Live Server**, bấm chuột phải vào `index.html` rồi chọn **Open with Live Server**.

## Tính năng nào chạy ở đâu

| Tính năng | Link Claude | Mở file trong máy |
|---|---|---|
| Thẻ từ, hình minh họa, câu sử dụng, ngữ pháp | Có | Có |
| Nghe phát âm | Có (giọng Claude) | Có (giọng của trình duyệt) |
| Luyện nói, chấm từng từ | Có | Có (Chrome/Edge, cần cho phép mic) |
| Nghe chọn nghĩa, hội thoại mẫu, bài kiểm tra 10 câu | Có | Có |
| Hội thoại với AI, nút "Hỏi AI giải thích kỹ" | Có | Không |
| Lưu tiến độ | Lưu theo tài khoản Claude, sang máy khác vẫn còn | Chỉ lưu trên trình duyệt của máy đó |

## Khi micro không dùng được

- **Mở trong Zalo, Facebook, Messenger…:** trình duyệt bên trong các ứng dụng này chặn micro. Bấm "Sao chép link app" trên trang (hoặc nút ⋯ chọn "Mở bằng trình duyệt"), rồi mở bằng Chrome hoặc Safari.
- **iPhone/iPad với link Claude:** chưa chấm điểm nói được. Dùng nút "Ghi âm để tự nghe" để thu giọng rồi nghe lại so với giọng mẫu, hoặc luyện nói trên máy tính hay điện thoại Android.
- **Máy tính:** dùng Chrome, Edge hoặc app Claude (cửa sổ chính). Nếu trang báo mic bị từ chối, bấm biểu tượng ổ khóa cạnh thanh địa chỉ, cho phép Micro, rồi tải lại trang.

## Nội dung

- **Level 1:** 180 mục, 7 chủ đề, 28 bài (có chủ đề "Câu ngắn hằng ngày").
- **Level 2:** 180 mục, 8 chủ đề, 30 bài (có thêm "Thời gian", "Câu giao tiếp ngắn" và hội thoại mẫu 12 câu cho mỗi chủ đề).

## Các bước trong mỗi bài

1. Học từ
2. Nghe chọn nghĩa
3. Luyện nói câu
4. Hội thoại mẫu (từ Level 2)
5. Hội thoại với AI (link Claude: dùng Claude. Bản web GitHub / mở file trong máy: dùng Google Gemini miễn phí, cần nhập khóa API một lần)

Thêm vào đó:
- **Danh sách từ:** tìm kiếm và đánh dấu Đã thuộc.
- **Kiểm tra:** 10 câu, chỉ lấy từ những từ đã thuộc. Từ trả lời sai sẽ chuyển về "Chưa thuộc" cho đến khi bạn học lại và bấm "Đã thuộc".

## Ghi chú

- Toàn bộ app nằm trong một file `index.html`, không cần cài đặt hay mạng nội bộ. Font chữ tải từ Google Fonts, nếu mất mạng thì app dùng font có sẵn của máy.
- Tiến độ trên link Claude và tiến độ khi mở file trong máy là hai nơi lưu riêng, không tự đồng bộ với nhau.


## Bật Hội thoại AI trên điện thoại (bản web GitHub)

Link: https://nguyenghnamht-art.github.io/site-english/

1. Mở https://aistudio.google.com/apikey, đăng nhập tài khoản Google.
2. Bấm **Create API key**, sao chép khóa (dạng AIza…).
3. Trong app, vào bước **Hội thoại với AI**, dán khóa và bấm **Lưu khóa**.

Khóa chỉ lưu trong trình duyệt trên máy đó. Gói miễn phí của Google có giới hạn số lượt mỗi phút/ngày; nếu app báo "AI đang bận" thì đợi một lát. Muốn đổi khóa: bấm **Đổi / xóa khóa**. Không chia sẻ khóa cho người khác.
