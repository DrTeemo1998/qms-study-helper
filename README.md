# QMS Study Helper

App tĩnh hỗ trợ học nhanh cho bài QMS hàng tháng: tách link bước 1 / bước 2 từ QR hoặc text dán vào, tóm tắt bản tin, tạo flashcard điền khuyết, checklist làm bài, bấm giờ và lưu lịch sử điểm từng tháng.

Người dùng tự trả lời các câu hỏi và tự bấm Gửi. App không tự chọn đáp án và không tự nộp bài.

## Cách dùng

1. Tải ảnh QR lên, dán ảnh QR bằng Ctrl+V, hoặc quét QR rồi dán link. App đọc QR trong trình duyệt bằng BarcodeDetector hoặc thư viện jsQR dự phòng.
2. Bấm **Tách link tự động**, kiểm tra đúng tháng/chủ đề.
3. Mở bản tin bước 1, copy phần text chính dán vào app.
4. Bấm **Tóm tắt + tạo flashcard**, đọc ý chính và tự kiểm tra.
5. Mở bài test bước 2, tự làm đủ 10 câu, tự bấm Gửi.
6. Ghi điểm vào lịch sử. Xuất JSON định kỳ để giữ dữ liệu khi đổi máy.

Dữ liệu chỉ lưu trong `localStorage` của trình duyệt. Không có server và không gửi nội dung bản tin đi đâu.

## Chạy local

Mở trực tiếp `index.html` hoặc phục vụ thư mục này bằng bất kỳ static server nào.
