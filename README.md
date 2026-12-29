# Vở tiếng Anh

Khóa tiếng Anh 36 tuần cho người Việt, từ con số 0 đến trung cấp cao, chạy ngay trong trình duyệt.

- 216 ngày học, 1.080 câu mẫu, ngữ pháp từ `am / is / are` đến câu điều kiện, bị động, tường thuật và đảo ngữ
- Nghe mẫu, nói thử với nhận giọng nói, ghi âm và nghe lại
- Bài tập chấm ngay, kiểm tra mỗi cuối tuần
- Luyện tập 12 chủ đề, mỗi chủ đề 6 dạng bài: từ vựng, nghe chép, xếp câu, sửa lỗi, đọc hiểu, nói (nội dung ở `data/practice.js`)
- Thẻ ôn từ giãn cách sau 1, 3, 7, 14, 30 ngày
- Tiến độ lưu trên trình duyệt, có thể tải tệp sao lưu

## Chạy trên máy

```bash
python3 -m http.server 8000
```

Mở http://localhost:8000. Không cần cài thêm gì. Nút "Nói thử" cần Chrome, Edge hoặc Safari; trình duyệt có thể gửi giọng nói đến dịch vụ nhận dạng của hãng.

## Sửa bài học

Mỗi tuần là một tệp trong `data/`. Mỗi dòng bắt đầu bằng một ký hiệu:

| Ký hiệu | Nội dung |
| --- | --- |
| `#` | Tên ngày |
| `w` | Câu mới, từ khóa đặt giữa `*`, nghĩa, mẹo đọc |
| `g`, `r` | Quy tắc ngữ pháp và các dòng ví dụ |
| `d` | Hội thoại: người nói, câu tiếng Anh, nghĩa |
| `c` | Câu chọn đáp án |
| `t` | Câu dịch, các đáp án cách nhau bằng `;` |
| `s` | Đề nói và viết |

Giữ nguyên thứ tự ngày và câu, vì tiến độ đã lưu dựa theo vị trí.
