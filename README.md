# Báo cáo đồ án Khai thác, Phân tích và Đối sánh Dữ liệu arXiv

Đây là kho lưu trữ báo cáo Jupyter Book cho đồ án môn Nhập môn Khoa học Dữ liệu (Khoa Công nghệ Thông tin, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM). Báo cáo tổng hợp kết quả thực nghiệm của nhóm 02 qua ba giai đoạn trên tập 25,000 bài báo arXiv: thu thập dữ liệu (Milestone 1), phân tích cú pháp LaTeX/BibTeX (Milestone 2) và đối sánh trích dẫn theo nguyên tắc không dùng tri thức bên ngoài (Milestone 3).

Bản báo cáo trực tuyến được xuất bản tại [https://chickendev-cyber.github.io/arvix-report/](https://chickendev-cyber.github.io/arvix-report/), tương ứng với mã nguồn xử lý dữ liệu tại [https://github.com/ChickenDev-cyber/arxiv-data-science](https://github.com/ChickenDev-cyber/arxiv-data-science).

## Thành viên và phân vùng dữ liệu

Tập dữ liệu gồm năm dải mã arXiv liên tiếp, mỗi dải 5,000 bài báo:

| Thành viên | Dải arXiv ID | Phần việc chính |
| :--- | :--- | :--- |
| Phạm Minh Trọng | `2504.17523 - 2505.00665` | Đặc tả dữ liệu dùng chung, điều phối pipeline và đóng gói 6 bảng dữ liệu |
| Trịnh Nguyễn Huỳnh Nhi | `2409.03594 - 2409.08593` | Thu thập metadata OAI-PMH, kiểm định chất lượng và schema dữ liệu |
| Ngô Mẫn Nhi | `2501.12642 - 2501.17641` | Thu thập tham chiếu Semantic Scholar, dựng cây phân cấp và gán nhãn |
| Huỳnh Huy Hoàng | `2503.06914 - 2503.11913` | Thống kê kho dữ liệu, đo benchmark CPU và đánh giá MRR@5 |
| Nguyễn Phúc Khang | `2506.20788 - 2507.01658` | Lọc mã nguồn TeX, chuẩn hóa văn bản, trích xuất đặc trưng và huấn luyện mô hình |

## Cấu trúc thư mục

```text
arvix-report/
├── myst.yml                       # Cấu hình dự án và mục lục MyST / Jupyter Book
├── requirements.txt               # Gộp thư viện từ reqs/ và plotly
├── reqs/                          # Thư viện riêng của từng thành viên
├── CODEOWNERS                     # Quy định người phụ trách duyệt từng file
├── .github/workflows/deploy.yml   # Build HTML và deploy lên GitHub Pages khi push main
├── data/
│   └── unified/                   # Số liệu tổng hợp JSON và các file mẫu CSV
├── scripts/                       # Script trích xuất số liệu trung gian
├── tests/
│   └── test_unified.py            # Kiểm tra cấu trúc dữ liệu unified trước khi build
└── book/
    ├── index.md                   # Trang chủ và bảng chỉ số tổng hợp M1, M2, M3
    ├── figures/                   # Sơ đồ kiến trúc và luồng xử lý dạng SVG
    ├── lib/
    │   └── unified.py             # Module đọc JSON và render biểu đồ Plotly
    ├── 01-crawling/               # Chương 1: Milestone 1 (Crawling)
    ├── 02-parsing/                # Chương 2: Milestone 2 (Parsing)
    └── 03-matching/               # Chương 3: Milestone 3 (Matching)
```

Toàn bộ bảng biểu và biểu đồ tương tác trong sách được tạo tự động khi build từ các file tổng hợp trong `data/unified/` thông qua `book/lib/unified.py`. Kho lưu trữ chỉ chứa số liệu tổng hợp này cùng các file mẫu 12 dòng trong `data/unified/samples/`; dữ liệu gốc (`.tex`, `.bib`, các bảng Parquet đầy đủ) nằm tách riêng khỏi repo báo cáo.

## Cài đặt và xem báo cáo trên máy

Yêu cầu Python 3.10 trở lên (môi trường CI trên GitHub Actions dùng Python 3.11). Từ thư mục gốc `arvix-report/`, khởi tạo môi trường ảo và cài đặt các gói phụ thuộc:

```bash
python -m venv .venv
source .venv/bin/activate        # Trên Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Chạy kiểm tra dữ liệu đầu vào trước khi biên dịch báo cáo:

```bash
python -m pytest tests/test_unified.py
```

Để mở máy chủ xem trực tiếp và tự động cập nhật khi chỉnh sửa file Markdown:

```bash
python -m jupyter_book start --execute
```

Nếu muốn build sẵn bản HTML tĩnh giống quy trình triển khai lên GitHub Pages, chạy:

```bash
python -m jupyter_book build --html --execute
python -m http.server 3000 --directory _build/html
```

Sau khi server khởi động, mở trình duyệt tại `http://localhost:3000` (hoặc cổng được `jupyter_book start` in ra trong terminal). Nếu xuất ra HTML tĩnh, cần chạy lại với cờ `--execute` sau khi chỉnh sửa code cell để cập nhật đầu ra của bảng và biểu đồ.
