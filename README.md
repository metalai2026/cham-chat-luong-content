# Website chấm chất lượng content

Bot đánh giá chất lượng content social media và website theo thang 100 điểm. Anh chỉ cần dán content vào một ô, bot tự nhận diện và chấm điểm, chỉ ra vấn đề, bôi đỏ từ ngữ có khả năng bị hạn chế theo nền tảng và gợi ý cách sửa.

## Cách dùng

Mở `index.html` trên trình duyệt, hoặc bật GitHub Pages cho repo chứa file này (Settings → Pages → Deploy from a branch → `main` / root). Không cần cài đặt, không cần máy chủ, không cần API key.

1. Dán caption, kịch bản video, bài website hoặc landing page vào ô lớn.
2. Bấm **Chấm điểm ngay**. Ngữ cảnh bổ sung (nền tảng, ngành, sản phẩm, giá, độ tuổi, transcript video...) là tùy chọn, nằm trong mục thu gọn.
3. Xem điểm /100, phân loại Truyền thông / Tương tác / Chuyển đổi / Viết cho có, điểm từng tiêu chí, vấn đề kèm trích đoạn và cách sửa.
4. Bấm vào từng chỗ **bôi đỏ** trong content gốc để xem lý do, nền tảng áp dụng và từ thay thế tuân thủ hơn; thay một chạm hoặc áp dụng tất cả gợi ý an toàn rồi chấm lại.
5. Dùng 3 hook thay thế, CTA thay thế, bản viết lại gợi ý, chỉ số đo lường và A/B test ưu tiên ở cuối kết quả.

## Tiêu chí chấm

- Trọng số 100 điểm thay đổi theo dạng content (truyền thông nặng hook, tương tác nặng cảm xúc/comment/share/save, chuyển đổi nặng CTA).
- Phân loại 4 dạng theo tỷ lệ phần trăm; "viết cho có" là kết luận khi có từ 3 dấu hiệu: không mục tiêu rõ, không insight, nội dung chung chung, không bằng chứng, không CTA.
- Tệp khách 25–65 tuổi, chia 4 nhóm 25–34 / 35–44 / 45–54 / 55–65.
- Cấu trúc xét theo PAS, AIDA, HSSBC (Hook – Selling Point A – Selling Point B – Branding – Call To Action) và Storytelling.
- Trần điểm: bài chuyển đổi không CTA tối đa 69; không insight cụ thể tối đa 59; cam kết quá đà/gây hiểu lầm tối đa 49.
- Ngưỡng vận hành: từ 70 điểm mới đăng, từ 85 điểm mới test quảng cáo.
- Tỷ lệ mix tham chiếu: truyền thông 30–40%, tương tác 25–35%, chuyển đổi 25–35%, viết cho có tối đa 10%. Lịch sử chấm và thống kê mix lưu trong localStorage của trình duyệt.

## Bot và giới hạn bản v1

Bot chạy bằng bộ quy tắc và checklist chắt lọc từ 21 skill marketing liên quan (social, copywriting, copy-editing, content-strategy, marketing-psychology, customer-research, ad-creative, cro, offers, product-marketing, ai-seo, seo-audit, video, image, competitors, ab-testing, analytics, marketing-council, content-research-writer, competitive-ads-extractor, twitter-algorithm-optimizer), gộp thành 10 lăng kính chuyên gia và tự chọn lăng kính theo loại content.

Giới hạn nói thẳng:

- Chưa gọi API AI bên ngoài; điểm ổn định, cùng content cho cùng điểm, nhưng chưa đọc ngữ nghĩa sâu như mô hình AI thật.
- Chưa phân tích ảnh/video tự động; video chấm qua transcript và mô tả 3 giây đầu.
- Cảnh báo từ ngữ bôi đỏ là **khả năng bị hạn chế** theo quy tắc nền tảng tại thời điểm chấm, không khẳng định chắc chắn bài sẽ bị khóa/gỡ. Chính sách nền tảng thay đổi theo thời gian, ngành và hình ảnh/video đi kèm.
- Từ thay thế luôn hướng tới diễn đạt rõ ràng, tuân thủ hơn; bot không gợi ý viết lái để lách kiểm duyệt.
- Điểm trước khi đăng không thay thế số liệu hiệu quả thật sau khi đăng.

## Cấu trúc thư mục

- `index.html` — toàn bộ website trong một file (HTML/CSS/JS inline, chỉ dùng Google Fonts tùy chọn với font hệ thống dự phòng).
- `README.md` — file này.
