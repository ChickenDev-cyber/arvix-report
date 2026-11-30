---
subtitle: "Từ thu thập mã nguồn LaTeX đa phiên bản đến xếp hạng trích dẫn theo nguyên tắc Zero External Knowledge"
subject: "HCMUS · Nhập môn Khoa học Dữ liệu"
---
# Báo cáo Khai thác, Phân tích & Đối sánh Dữ liệu arXiv

Đồ án môn **Nhập môn Khoa học Dữ liệu** (Khoa Công nghệ Thông tin, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM) xây dựng một quy trình xử lý dữ liệu học thuật khép kín trên tập bài báo arXiv theo năm phân vùng mã bài được giao. Toàn bộ hệ thống vận hành hoàn toàn trên CPU và tuân thủ ràng buộc **Zero External Knowledge** ở chặng học máy: mọi dự đoán liên kết tài liệu tham khảo chỉ sử dụng dữ liệu thu thập và phân tích từ hai chặng trước, không truy vấn API hay mô hình ngôn ngữ bên ngoài.

:::{note} Tóm tắt (Abstract)
Hệ thống tiếp nhận dải mã bài arXiv theo năm phân vùng thời gian, thu thập đầy đủ lịch sử phiên bản, mã nguồn LaTeX đã lọc tài nguyên nhị phân và mạng lưới tham chiếu từ Semantic Scholar. Dữ liệu thô sau đó được chuẩn hóa toán học, trích xuất và hợp nhất BibTeX, dựng cây phân cấp theo từng phiên bản và khử trùng lặp nội dung. Cuối cùng, bài toán đối sánh thực thể trích dẫn được mô hình hóa thành bài toán xếp hạng ứng viên nội bài báo và đánh giá bằng chỉ số Mean Reciprocal Rank tại top-5 (`MRR@5`).
:::

[Bắt đầu đọc Chương 1](01-crawling/index.md) · [Kho mã nguồn GitHub](https://github.com/ChickenDev-cyber/arxiv-data-science)

## Lộ trình ba giai đoạn (Milestones)

::::{grid} 1 1 3 3

:::{card} Thu thập dữ liệu (Crawling)
:header: Chương 1 · Milestone 1
:link: 01-crawling/index.md
:footer: Đầu ra: papers, references →
Dò tìm mã bài hợp lệ trên arXiv, truy xuất metadata đa phiên bản qua OAI-PMH (`arXivRaw`), tải gói nguồn TeX/BibTeX kèm lọc tệp hình ảnh và thu thập tham chiếu qua Semantic Scholar.
:::

:::{card} Phân tích cú pháp (Parsing)
:header: Chương 2 · Milestone 2
:link: 02-parsing/index.md
:footer: Đầu ra: elements, hierarchy, bibtex →
Hợp nhất mục tham khảo (`.bib`, `\bibitem`, AMSRefs), giải quyết lệnh nhúng tệp LaTeX, chuẩn hóa công thức toán, tách câu theo lát cắt bù trừ và dựng cây phân cấp có khử trùng lặp.
:::

:::{card} Đối sánh thực thể (Matching)
:header: Chương 3 · Milestone 3
:link: 03-matching/index.md
:footer: Đầu ra: predictions (MRR@5) →
Kiểm kê toàn vẹn khóa, kết hợp nhãn thủ công và quy tắc tự động, chia tập đánh giá theo cấp bài báo, rút trích đặc trưng nội bộ và huấn luyện mô hình xếp hạng top-5 ứng viên.
:::

::::

## Kiến trúc luồng dữ liệu khép kín

Sơ đồ dưới đây mô tả ranh giới đầu vào, đầu ra và sự phụ thuộc tuần tự giữa ba giai đoạn của hệ thống:

:::{figure} figures/pipeline-architecture.svg
:name: fig-pipeline-architecture
:alt: Sơ đồ kiến trúc ba giai đoạn từ thu thập dữ liệu đến xếp hạng trích dẫn
:width: 100%

Luồng dữ liệu khép kín qua ba Milestone và sáu bảng đầu ra định dạng Parquet.
:::

## Đặc tả dữ liệu và tái lập thực nghiệm

::::{tab-set}

:::{tab-item} Lược đồ 6 bảng Parquet
| Bảng | Giai đoạn | Vai trò trong pipeline |
|---|---|---|
| `papers` | Milestone 1 | Metadata gốc, tác giả, lịch sử phiên bản và nơi công bố |
| `references` | Milestone 1 | Tham chiếu có mã arXiv kèm thông tin đối chiếu thu thập từ nguồn ngoài |
| `elements` | Milestone 2 | Các phần tử văn bản, công thức, hình vẽ và tiêu đề đã khử trùng lặp |
| `hierarchy` | Milestone 2 | Quan hệ cha con giữa các phần tử trong cây tài liệu theo từng phiên bản |
| `bibtex` | Milestone 2 | Tài liệu tham khảo đã hợp nhất và chuẩn hóa khóa trích dẫn |
| `predictions` | Milestone 3 | Phân chia tập đánh giá, nhãn chuẩn và danh sách top-5 ứng viên dự đoán |
:::

:::{tab-item} Ràng buộc kỹ thuật
- **Vận hành trên CPU thuần:** mọi công đoạn thu thập, phân tích cú pháp, trích xuất đặc trưng và huấn luyện đều thiết kế để chạy ổn định trên môi trường giới hạn tài nguyên CPU.
- **Zero External Knowledge:** mô hình xếp hạng trích dẫn chỉ sử dụng thông tin nội sinh từ năm bảng dữ liệu của Milestone 1 và Milestone 2, không gọi API ngoài hoặc dùng mô hình ngôn ngữ lớn ở bước suy luận.
- **Tái lập khi biên dịch:** toàn bộ biểu đồ phân tích và bảng mẫu trong báo cáo được sinh tự động từ dữ liệu kết quả khi build sách.
:::

::::

## Thành viên, nhiệm vụ và đóng góp

Tập dữ liệu được chia thành năm phân vùng mã bài trên arXiv; mỗi thành viên đảm nhiệm song song phần vận hành trên dải dữ liệu cá nhân (bao gồm thu thập, phân tích cú pháp, gán nhãn thủ công và kiểm chứng chất lượng) cùng các module kỹ thuật cốt lõi qua ba Milestone:

| Thành viên | Dải ID arXiv | Nhiệm vụ kỹ thuật chính | Đóng góp |
|---|---|---|---|
| **Phạm Minh Trọng** (Leader) | `2504.17523` đến `2505.00665` | Thiết kế kiến trúc hợp đồng dữ liệu liên module, bộ điều phối `runner` kèm lưu điểm phục hồi, xử lý rate-limit liên tục và dò tìm mã bài xuyên ranh giới tháng (M1); phát triển phân hệ tích hợp toàn luồng parsing, khử trùng lặp liên phiên bản, lưu trữ Parquet phân mảnh và xuất bản giao dịch hai pha (M2); quản trị chiến lược chọn mẫu, chia tập theo bài báo, vận hành lượt chạy tổng hợp và đóng gói xuất bản sáu bảng dữ liệu (M3); gán nhãn thủ công phần bài báo được giao, rà soát và tích hợp mã nguồn toàn nhóm. | 100% |
| **Trịnh Nguyễn Huỳnh Nhi** | `2409.03594` đến `2409.08593` | Thu thập metadata và lịch sử phiên bản qua OAI-PMH, kiểm định chất lượng kho dữ liệu (M1); gom tệp đa nguồn theo đường biên dịch TeX thực tế (M2); kiểm kê, chuẩn hóa kiểu và kiểm tra toàn vẹn tham chiếu năm bảng đầu vào (M3); gán nhãn thủ công phần bài báo được giao. | 100% |
| **Ngô Mẫn Nhi** | `2501.12642` đến `2501.17641` | Khai thác mạng lưới trích dẫn qua Semantic Scholar, tra cứu ngày nộp gốc arXiv và xử lý phân trang/API (M1); trích xuất và chuyển đổi tài liệu tham khảo nội tuyến sang BibTeX chuẩn, hợp nhất khóa trích dẫn liên phiên bản (M2); thiết kế bộ quy tắc đối sánh tự động ba tầng và kiểm tra định mức nhãn (M3); gán nhãn thủ công phần bài báo được giao. | 100% |
| **Huỳnh Huy Hoàng** | `2503.06914` đến `2503.11913` | Thống kê kho dữ liệu, đo lường thời gian, RAM và dung lượng trên CPU (M1); dựng cây cấu trúc phân cấp tự động theo ngăn xếp và kiểm định bất biến cây (M2); đánh giá xếp hạng MRR@5 phân tầng và kiểm định độc lập toàn vẹn dữ liệu phát hành (M3); gán nhãn thủ công phần bài báo được giao. | 100% |
| **Nguyễn Phúc Khang** | `2506.20788` đến `2507.01658` | Tải và lọc gói nguồn toàn văn theo nguyên tắc chỉ giữ mã nguồn văn bản và thư mục tham khảo (M1); chuẩn hóa cú pháp LaTeX, chuẩn hóa công thức toán và tách câu theo lát cắt bù trừ kèm đối chiếu các bộ tách câu (M2); thiết kế đặc trưng nội bộ, huấn luyện và kiểm định chéo mô hình xếp hạng, thực hiện thí nghiệm che định danh và loại trừ đặc trưng (M3); gán nhãn thủ công phần bài báo được giao. | 100% |
