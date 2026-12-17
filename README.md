# Học mỗi ngày

App học tiếng Trung (buôn bán linh kiện điện thoại) và tiếng Anh (công việc IT) 5–10 phút mỗi ngày, bằng thẻ ghi nhớ lặp lại ngắt quãng.

- **Tiếng Trung:** ôn HSK1, số và tiền, tên linh kiện, chất lượng hàng, mặc cả, thanh toán, câu nhắn WeChat.
- **Tiếng Anh:** họp daily, code review, email, tiếng Anh kiểu Ấn Độ.
- Có trắc nghiệm, nghe phát âm (giọng của trình duyệt), tra từ vựng, và tình huống luyện viết câu kèm câu mẫu.

Toàn bộ app nằm trong một file `index.html`, không cần cài đặt hay build. Tiến độ học được lưu trong trình duyệt (localStorage).

Sửa nội dung: các thẻ nằm trong biến `T` của `index.html`, mỗi dòng một thẻ, các trường cách nhau bằng dấu `|`.

Hình minh họa được vẽ bằng SVG ngay trong file. Bảng `CA` gán mỗi thẻ (theo chữ ở mặt trước) với một cảnh; thẻ mới chưa có hình sẽ dùng hình của chủ đề trong `TA`.
