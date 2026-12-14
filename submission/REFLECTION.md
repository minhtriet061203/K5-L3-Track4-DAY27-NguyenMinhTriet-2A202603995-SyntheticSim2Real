# Phản tư và khai báo sử dụng AI · Lab Day 27

## 1. Khai báo sử dụng công cụ AI

- Công cụ đã dùng (ghi `Không sử dụng` nếu tự làm hoàn toàn): Claude (Anthropic).
- Mục đích sử dụng (giải thích khái niệm, gợi ý cú pháp NumPy, rà lỗi test...): Claude viết toàn bộ mã trong `starter/` (gồm sửa B1–B4 và `build_v2_recipe`), ghi 5 dự đoán trước khi chạy thí nghiệm (sau khi đã đọc tài liệu lab, gồm cả `BENCHMARK.md` có số tham chiếu), chạy pipeline và soạn `REPORT.md`.

## 2. Kiểm chứng độc lập

- Nêu ít nhất một kết quả hoặc đoạn mã bạn đã tự kiểm chứng bằng số đo / test (và nếu công cụ AI từng gợi ý sai, nêu rõ chỗ sai và cách phát hiện): Tôi chạy effective_sample_size với 980 mẫu trọng số 1 và 20 mẫu trọng số 10, kết quả khớp công thức Kish 1180²/2980 ≈ 467,25.