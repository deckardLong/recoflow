# Giai đoạn 1: Thu thập dữ liệu (Tuần 1–4)

## Mục tiêu & ràng buộc

Đúng vậy — bước đầu tiên là thu thập dữ liệu, khớp với Giai đoạn 1 (tuần 1–4, Layer 1) trong roadmap đã đề xuất.

Về ngân sách free tier: AWS hiện có 2 chế độ tùy thời điểm tạo tài khoản — tài khoản tạo trước 15/7/2025 được 5GB S3 standard storage miễn phí trong 12 tháng đầu (kèm 20.000 GET/2.000 PUT request); tài khoản mới nhận $200 credit dùng cho mọi dịch vụ thay vì hạn mức GB cố định. Dù theo chế độ nào, đặt mục tiêu tổng dung lượng dữ liệu thô ở **1–3GB** — chi phí lưu trữ ngay cả khi hết ưu đãi chỉ khoảng 0.02–0.07 USD/tháng ($0.023/GB-tháng), gần như miễn phí vĩnh viễn.

## Bảng cỡ mẫu theo loại dữ liệu

| Loại dữ liệu | Cỡ mẫu đề xuất | Dung lượng ước tính | Vai trò |
| --- | --- | --- | --- |
| User-item interactions | 300.000–500.000 lượt | < 50 MB (Parquet) | Train CF/sequence model (candidate generation) |
| Catalog sản phẩm (text) | 10.000–50.000 sản phẩm | 50–200 MB | Content-based embedding, xử lý cold-start item mới |
| Review gắn nhãn | 10.000–20.000 review | 10–30 MB | Feature sentiment/spam bổ sung (không bắt buộc) |
| **Tổng** | — | **\~1–3 GB** kể cả embedding vector | Nằm trọn trong ngân sách free tier/gần miễn phí |

Cơ sở chọn cỡ mẫu: 300–500K interactions là mức đở để một sequence model (SASRec/GRU4Rec) học được pattern không tầm thường mà vẫn train nhanh trên CPU/GPU nhỏ — đúng bằng quy mô của bộ dữ liệu học thuật ViEcomRec (369.099 interactions, xem mục nguồn dữ liệu).

## Nguồn dữ liệu uy tín có sẵn (ưu tiên trước khi crawl)

Vì dữ liệu recommendation tiếng Việt sẵn có rất ít, nên ưu tiên 4 nguồn học thuật đã được công bố sau đây — rủi ro pháp lý gần như bằng 0 vì đã được công bố cho mục đích nghiên cứu:

| Nguồn | Nơi lấy | Nội dung | Vai trò cho đồ án |
| --- | --- | --- | --- |
| **ViEcomRec** | GitHub: linh222/face\_cleanser\_recommendation\_dataset | 369.099 user-item interactions thật trên ngành mỹ phẩm (face cleanser) tại sàn TMĐT Việt Nam; công bố tại hội nghị CSoNet 2023 | **Nguồn chính** cho ma trận tương tác — đã đúng định dạng recommendation, không phải tự dựng |
| ViSpamDetectionv2 / ViSpamReviews | HuggingFace: clapAI/ViSpamDetectionv2 | \~19.000–23.000 review gắn nhãn spam/không-spam từ Tiki & Shopee | Lọc review rác, làm text feature content-based |
| Vietnamese Amazon Reviews Corpus | HuggingFace: hzang97/tomtat | review\_id, reviewer\_id (ẩn danh), product\_id, category, rating | Bổ sung tín hiệu user-item-rating nếu cần đa dạng ngành hàng hơn ViEcomRec |
| Bộ dữ liệu UIT NLP Group | nlp.uit.edu.vn/datasets, github.com/kietnv/VietnameseDatasets | UIT-ViSFD (11K review điện thoại, ABSA), UIT-ABSA Hotel/Restaurant (7K) | Content/sentiment feature nếu mở rộng sang ngành dọc khác |

Lưu ý: một số bộ dữ liệu UIT (ví dụ UIT-ViQuAD) yêu cầu liên hệ qua email (kietnv@uit.edu.vn) để ký corpus user agreement trước khi nhận dữ liệu — nên liên hệ sớm trong tuần 1 nếu cần.

## Crawl bổ sung nếu thiếu

Chỉ crawl thêm nếu catalog từ ViEcomRec quá hẹp (chỉ ngành mỹ phẩm) và cần catalog đa ngành hơn để demo tổng quát hơn:

- **Domain đề xuất**: Tiki.vn — có trang/API tìm kiếm sản phẩm công khai được nhiều đồ án học thuật sử dụng, uy tín, dữ liệu chất lượng tốt.
- **Tránh** crawl trực tiếp Shopee/Lazada: cơ chế chống bot mạnh hơn và ToS nghiêm ngặt hơn — nếu cần dữ liệu từ 2 sàn này, ưu tiên các dataset học thuật đã có sẵn (mục trên) thay vì tự crawl.
- **Phạm vi**: chỉ lấy metadata sản phẩm công khai (tên, mô tả, category, giá, rating trung bình) — không crawl thông tin cá nhân người mua, không đăng nhập tài khoản để lấy dữ liệu riêng tư.
- **Cách làm an toàn**: tôn trọng robots.txt, thêm độ trễ 1–2 giây giữa các request, giới hạn số lượng (10.000–20.000 sản phẩm là đủ), crawl **một lần** rồi lưu tĩnh vào S3 Raw thay vì crawl liên tục.
- **Công cụ**: Python + requests/httpx + BeautifulSoup (hoặc Scrapy nếu cần quy mô lớn hơn); ghi lại thời điểm và nguồn crawl để trích dẫn trong luận văn.

## Lịch trình theo tuần

| Tuần | Công việc |
| --- | --- |
| 1 | Tải và khảo sát ViEcomRec + ViSpamDetectionv2 + Vietnamese Amazon Reviews Corpus; kiểm tra schema, phân bố nhãn, chất lượng tiếng Việt; liên hệ UIT nếu cần thêm dataset |
| 2 | Chốt domain chính (khuyến nghị giữ ngành mỹ phẩm của ViEcomRec để tận dụng trọn 369K interactions); nếu cần mở rộng catalog, crawl bổ sung Tiki theo giới hạn ở mục trên |
| 3 | Làm sạch, hợp nhất schema (user\_id, item\_id, rating/implicit signal, timestamp, item\_text); ghi vào S3 Stage dạng Parquet; đăng ký Glue Data Catalog |
| 4 | Dựng bảng Analytics (interaction matrix + item content) qua Athena; sinh embedding tiếng Việt cho mô tả sản phẩm bằng mô hình benchmark trên VN-MTEB; bàn giao cho Layer 2 (Model) |

Kết thúc tuần 4: có đủ dữ liệu sạch để bắt đầu train model baseline ở Giai đoạn 1 của roadmap kiến trúc.

## Lưu ý pháp lý/đạo đức

- Ưu tiên dataset học thuật công khai (ViEcomRec, UIT, HuggingFace) vì đã được công bố cho mục đích nghiên cứu — rủi ro pháp lý gần như bằng 0.
- Nếu crawl bổ sung: chỉ lấy dữ liệu công khai không gắn danh tính cá nhân, tuân thủ robots.txt, ghi rõ nguồn/thời điểm thu thập trong luận văn, không dùng cho mục đích thương mại.
- Loại bỏ hoặc ẩn danh hóa mọi trường có thể định danh người dùng (tên thật, email, số điện thoại) nếu xuất hiện trong review text trước khi đưa vào pipeline.