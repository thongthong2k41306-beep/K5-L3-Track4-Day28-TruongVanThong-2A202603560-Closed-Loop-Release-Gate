# Phản tư và khai báo sử dụng AI · Lab Day 28 (Buổi 13)

## 1. Khai báo sử dụng công cụ AI

- Công cụ đã dùng (ghi `Không sử dụng` nếu tự làm hoàn toàn): ChatGPT (Codex).
- Mục đích sử dụng: AI đọc tài liệu, điền dự đoán, triển khai CP1–CP5 và thử thách mở, chạy kiểm thử và tổng hợp số liệu vào báo cáo.

## 2. Kiểm chứng độc lập

- Nêu ít nhất một kết quả hoặc quy tắc cổng bạn đã tự kiểm chứng bằng số đo / kiểm thử đơn vị (nếu AI từng gợi ý sai, nêu rõ chỗ sai và cách phát hiện): Phép đối chiếu độc lập với đầu ra của cổng: tỷ lệ va chạm lưới của `v2_monolith` là 1,00, vượt ngưỡng rollback 0,40 nên quyết định phải là `ROLLBACK`, khớp với `release_sheet.json`. Bộ test công khai chạy với AI hỗ trợ đạt 26/26 ca. Dự đoán do AI hỗ trợ về ADE của DAgger bị lệch, kiểm tra lại bằng `cp2_open_vs_closed.json` cho thấy ADE giảm từ 0,800570 xuống 0,535378 m.
