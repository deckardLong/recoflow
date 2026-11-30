# Đề xuất kiến trúc Recommendation Platform theo Layer

Nov 29, 2026 · @Deckard

## Tổng quan & nguyên tắc thiết kế

Nguyên tắc xuyên suốt: **serverless-first, batch-first, mở rộng dần**. Mỗi layer bắt đầu bằng phương án rẻ/miễn phí, có cùng mental model với phương án production đầy đủ, để sau này nâng cấp không phải viết lại từ đầu.

- Ưu tiên dịch vụ không tốn phí khi không chạy (serverless, pay-per-use) hơn dịch vụ có sàn chi phí cố định (cluster, control plane luôn bật).
- Batch trước, streaming chỉ thêm khi cần demo một tính năng thời gian thực cụ thể.
- Mỗi layer chọn MỘT công nghệ chính làm backbone, tránh dàn trải nhiều công cụ cùng chức năng.
- Agent/LLM là lớp bổ sung phía trên pipeline ML truyền thống, không thay thế orchestrator hay logic huấn luyện mô hình.

## Layer 1 — Data Lake & Data Pipeline

| Thành phần | Công nghệ đề xuất | Lý do chọn | Chi phí/tháng (ước tính) |
| --- | --- | --- | --- |
| Lưu trữ data lake | S3 3 tầng: Raw → Stage → Analytics | Chuẩn prescriptive guidance của AWS; versioning ở tầng Raw | \~5–15 USD cho vài GB–TB |
| Catalog & ETL | AWS Glue Data Catalog + Glue Jobs (on-demand, không chạy theo lịch) | Free tier 1 triệu object/request; $0.44/DPU-giờ cho job | Gần 0 nếu chạy on-demand |
| Truy vấn | Amazon Athena | Pay-per-query-scan, không cần quản lý hạ tầng, phù hợp truy vấn ad hoc | Theo dung lượng quét, thường vài USD |
| Streaming (tùy chọn) | Kinesis Data Streams + Lambda | Chỉ thêm nếu cần demo re-ranking theo clickstream thời gian thực | Thấp nếu traffic nhỏ |
| **Bỏ qua** | EMR, Redshift, MSK | Không có free tier, sàn chi phí cao, vượt quá nhu cầu quy mô đồ án | — |

Pipeline tham khảo: *raw events → S3 (3 tầng) → Glue ETL (Parquet) → feature table → model training*. Batch (hourly/daily) xử lý phần lớn feature (catalog, hồ sơ người dùng); chỉ thêm nhánh streaming nhẹ nếu muốn trình diễn real-time re-ranking.

## Layer 2 — Model (ML Models)

| Giai đoạn | Kỹ thuật | Công cụ | Ghi chú |
| --- | --- | --- | --- |
| Baseline | Collaborative filtering / matrix factorization | RecBole | Dễ cài, xử lý được cold-start thấp, đo Recall@K/NDCG@K |
| Nâng cao | Sequence/two-tower: SASRec, GRU4Rec, BERT4Rec | RecBole (73 model có sẵn, cùng pipeline load/evaluate) | Đổi qua lại giữa các model mà không cần viết lại data loader |
| Nội dung tiếng Việt | Content-based bằng embedding văn bản | Mô hình benchmark trên VN-MTEB | Dùng cho phần tử mới (cold-start item) |
| Pipeline chuẩn | Candidate generation → Scoring → Re-ranking | Two-tower cho retrieval, FAISS/ANN cho tìm kiếm lân cận | Theo đúng mô hình 3 giai đoạn ngành công nghiệp dùng |

RecBole được chọn làm **backbone duy nhất** vì có thiết kế module tách biệt data/model/evaluation — một sinh viên có thể thử nhiều kiến trúc (matrix factorization → GRU4Rec → SASRec → BERT4Rec) trên cùng một hạ tầng đánh giá, tránh viết lại pipeline cho mỗi thí nghiệm.

## Layer 3 — Model Serving

| Lựa chọn | Độ phức tạp setup | Chi phí/tháng (ước tính) | Khi nào dùng |
| --- | --- | --- | --- |
| **BentoML** (khuyến nghị chính) | \~30 phút, thuần Python, không cần K8s | \~30 USD (EC2 CPU nhỏ) hoặc gần 0 nếu qua Lambda | Giai đoạn phát triển/demo, đúng mental model REST API quen thuộc |
| SageMaker Serverless Inference | Thấp, cấu hình qua console/SDK | Gần 0 USD trong free tier (150.000 giây/tháng, 2 tháng đầu) | Traffic demo thưa thớt, muốn AWS-native |
| TorchServe | Trung bình (\~1 giờ, đóng gói MAR) | \~30–150 USD | Nếu pipeline thuần PyTorch |
| SageMaker real-time endpoint | Thấp nhưng trả theo instance 24/7 | \~150–300+ USD/instance | Cần độ trễ thấp ổn định liên tục |
| Triton / KServe | Cao (2–4 giờ – 1–2 ngày, cần K8s/EKS) | \~73 USD (control plane) + GPU node | Chỉ khi đã thành thạo Kubernetes và cần hiệu năng GPU tối đa |

Về vector search: dùng **pgvector trên RDS Postgres** (pay-per-use, tận dụng kỹ năng SQL/Django ORM sẵn có) thay vì OpenSearch k-NN — phù hợp quy mô catalog vừa phải của đồ án.

## Layer 4 — Workflow Orchestration

| Lựa chọn | Mô hình chi phí | Chi phí sàn/tháng | Khuyến nghị |
| --- | --- | --- | --- |
| **AWS Step Functions** | Trả theo state transition | 4.000 transition miễn phí/tháng, không hết hạn sau 12 tháng | Dùng cho tác vụ glue phản ứng sự kiện (trigger deploy, thông báo) |
| **GitHub Actions** | Miễn phí cho repo cá nhân/sinh viên | \~0 USD | Thay thế Airflow cho DAG đơn giản (lint → train → eval → deploy) |
| Amazon MWAA (Airflow quản lý) | Trả theo environment | \~365 USD/tháng (môi trường Small) | **Tránh** cho quy mô đồ án, trừ khi có AWS credit |
| Airflow tự host | Hạ tầng tự quản | \~150–400 USD/tháng | Chỉ cần nếu muốn demo lềnh portablity đa-cloud |

Kết luận: dùng **GitHub Actions** cho DAG huấn luyện/đánh giá định kỳ, kết hợp **Step Functions free tier** cho glue phản ứng sự kiện — bỏ hoàn toàn MWAA.

## Layer 5 — MLOps

| Cấu phần | Công cụ đề xuất | Lý do |
| --- | --- | --- |
| Experiment tracking & registry | MLflow | Miễn phí, tự host; có thể bật đồng bộ sang SageMaker Model Registry khi cần governance |
| Versioning dữ liệu | DVC hoặc S3/Parquet có version | Nhẹ, không cần hạ tầng riêng |
| CI/CD | GitHub Actions | Đủ cho quy mô nhỏ/vừa: lint/test → train → so sánh ngưỡng NDCG/Recall → đăng ký MLflow → duyệt thủ công → deploy |
| Monitoring / drift | **Evidently AI** (không dùng SageMaker Model Monitor) | SageMaker Model Monitor **đã ngừng nhận khách hàng mới**; Evidently AI miễn phí, mã nguồn mở, hỗ trợ Report/Test Suite/dashboard |
| Triển khai mô hình mới | Shadow → canary → full rollout | Không bao giờ chuyển 100% traffic ngay lập tức sang mô hình mới |

Chi phí ước tính cho toàn bộ stack MLOps này: **dưới 10 USD/tháng** — nguyên tắc nền tảng là "bắt đầu với MLflow + DVC + 1 container Docker, chưa cần Kubernetes hay orchestration phức tạp".

## Layer 6 — Multi-Agent

**Nguyên tắc quan trọng nhất của layer này**: agent LangGraph là **lớp hội thoại/giải thích nằm trên** pipeline ML, không phải orchestrator thay thế Step Functions/GitHub Actions. Đây là khuyến nghị trực tiếp từ Astronomer (nhà duy trì Apache Airflow): "macro orchestration" (lịch chạy, retry, kết nối) do Airflow/Step Functions đảm nhiệm; "micro orchestration" (chuỗi gọi tối của agent) nằm bên trong một task duy nhất.

| Hạng mục | Đề xuất | Ghi chú |
| --- | --- | --- |
| Vai trò agent | Lớp hội thoại gọi vào API serving (BentoML/SageMaker) và giải thích gợi ý | Mô phỏng mẫu Amazon Bedrock Agents + Amazon Personalize mà AWS đã công bố chính thức |
| Framework | LangGraph (pattern supervisor hoặc network) | Tách biệt hoàn toàn khỏi pipeline huấn luyện/orchestration qua một API rõ ràng |
| Agentic retraining (tùy chọn, stretch goal) | Agent gợi ý thời điểm retrain dựa trên tín hiệu drift từ Evidently | **Luôn giữ bước duyệt của con người** — nghiên cứu agentic MLOps (ví dụ DARE) còn sơ khởi, không nên để agent tự động promote model lên production |

Rủi ro cần tránh: gộp agent framework làm orchestrator cấp cao sẽ làm mất khả năng audit (quyền hạn nằm rái trong code thay vì tập trung ở Airflow connections), và retry của Airflow có thể lặp lại toàn bộ chuỗi gọi LLM nếu không checkpoint đúng.

## Roadmap triển khai theo layer

| Giai đoạn | Tuần | Layer trọng tâm | Deliverable chính |
| --- | --- | --- | --- |
| 1 — Nền tảng | 1–4 | Layer 1 (Data) + Layer 2 (Model baseline) | S3 3 tầng + Glue/Athena hoạt động; model collaborative filtering/matrix factorization qua RecBole, đánh giá bằng Recall@K/NDCG@K |
| 2 — Nâng cao & Serving | 5–8 | Layer 2 (Model nâng cao) + Layer 3 (Serving) | Thêm SASRec/GRU4Rec; đóng gói bằng BentoML (hoặc thử song song SageMaker Serverless); pgvector cho ANN |
| 3 — Orchestration & MLOps | 9–11 | Layer 4 (Orchestration) + Layer 5 (MLOps) | GitHub Actions CI/CD + MLflow registry + Evidently AI monitoring; Step Functions cho glue sự kiện |
| 4 — Multi-Agent (nếu còn thời gian) | 12–14 | Layer 6 (Agent) | Agent LangGraph làm lớp hội thoại/giải thích trên API serving; stretch goal: gợi ý retrain có duyệt người |

Mỗi giai đoạn xây trên nền giai đoạn trước — không cần hoàn thành layer này 100% mới bắt đầu layer sau, nhưng nên có bản demo chạy được ở cuối mỗi giai đoạn.

## Ngân sách AWS ước tính

| Hạng mục | Chi phí/tháng (lạc quan) | Chi phí/tháng (nếu chạy liên tục/GPU) |
| --- | --- | --- |
| S3 + Glue + Athena | 5–20 USD | 5–20 USD |
| SageMaker Studio/notebook | 0–20 USD | 0–20 USD |
| Training (GPU/CPU thỉnh thoảng) | 10–50 USD | 150–400+ USD (GPU liên tục) |
| Serving | Gần 0 (serverless/free tier) | 150–300+ USD (real-time endpoint 24/7) |
| DynamoDB/monitoring cơ bản | Vài USD | Vài USD |
| **Tổng** | **\~20–100 USD/tháng** | **\~150–400+ USD/tháng** |

Chênh lệch chủ yẽu đến từ việc chạy GPU training liên tục hoặc real-time endpoint 24/7 thay vì theo lịch/on-demand — nên là lựa chọn mặc định cho quy mô đồ án.

## Kết luận & rủi ro cần lưu ý

Hai phát hiện đảo ngược trực giác "cứ chọn dịch vụ AWS-native là an toàn nhất":

- **SageMaker Model Monitor đã ngừng nhận khách hàng mới** — nên dùng Evidently AI (mã nguồn mở) cho monitoring/drift ngay từ đầu.
- **MWAA có sàn chi phí \~365 USD/tháng** — gần như loại trừ khỏi ngân sách sinh viên; dùng GitHub Actions + Step Functions free tier thay thế.

Chiến lược bền vững hơn: xây trên công cụ mã nguồn mở di động (MLflow, Evidently, GitHub Actions, RecBole) có đường nâng cấp rõ ràng sang dịch vụ AWS tương ứng khi quy mô thực sự đòi hỏi (ví dụ: MLflow → SageMaker Model Registry qua tính năng đồng bộ có sẵn). Cách này giữ chi phí thấp, không khóa chặt vào một nhà cung cấp, mà vẫn trình bày đầy đủ các khái niệm production-grade mà luận văn/đồ án cần chứng minh.