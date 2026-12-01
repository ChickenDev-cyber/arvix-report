---
kernelspec:
  name: python3
  display_name: Python 3
---

# 2.4 Đo lường Hiệu năng (Performance Benchmarking)

> **Người phụ trách:** Hoàng (`huynhhuyhoang2006@gmail.com`)  
> **Reviewer:** Phúc Khang (`@khang1108`)

Mục này trình bày kết quả đo hiệu năng thực tế của pipeline phân tích cú pháp (Milestone 2) trên **Google Colab CPU runtime**.

Nội dung gồm hai phần:
1. **Kết quả chạy thực tế** trên toàn bộ `25,000` bài báo của 5 thành viên bằng bộ tách câu dựa trên luật (`rule`).
2. **Thử nghiệm đối chiếu 4 bộ tách câu** (`rule`, `punkt`, `spacy`, `sat`) trên tập chẩn đoán `11` bài và dải `100` bài để giải thích cơ sở lựa chọn bộ tách câu cho quá trình chạy hàng loạt.

---

## 1. Môi trường thử nghiệm (Colab CPU)

Toàn bộ các phép đo Milestone 2 được chạy trên máy ảo Google Colab CPU tiêu chuẩn:

| Tiêu chí | Cấu hình máy ảo Google Colab |
|:---|:---|
| **Bộ vi xử lý (CPU)** | Intel(R) Xeon(R) CPU @ 2.20GHz — **2 vCPU** |
| **Dung lượng RAM hệ thống** | **12.67 GiB** (`13,605,818,368 bytes`) |
| **Hệ điều hành & Python** | Linux kernel 6.6.159+ (Ubuntu 22.04 LTS x86_64), CPython 3.13.18 |
| **Thư viện chính** | `pyarrow==23.0.1`, `psutil==5.9.5`, `spacy==3.8.18`, `wtpsplit==2.2.2` |
| **Phương pháp đo RAM** | Đo RSS thực tế của tiến trình qua `psutil.Process.memory_info().rss` |
| **Cơ chế xử lý bộ nhớ** | Xử lý cuốn chiếu từng bài báo, giải phóng cấu trúc cây ngay sau khi ghi xong |

---

## 2. Kết quả chạy thực tế toàn nhóm trên 25,000 bài (bộ tách câu `rule`)

Cả 5 thành viên đều chạy đồng nhất bộ tách câu **`rule`** trên 5 phân dải `5,000` bài độc lập. Kết quả tổng hợp như sau:

| STT | Chỉ số đo lường | Kết quả trên Colab CPU | Ghi chú |
|:---:|:---|:---:|:---|
| **I** | **THỜI GIAN THỰC THI (WALL TIME)** | | |
| **1** | **Thời gian chạy mỗi phân dải 5,000 bài** | **1.06h – 1.72h** (`3,807.28s – 6,203.72s`) | Hoàn tất trọn vẹn 5,000 bài/người trong một phiên chạy liên tục |
| **2** | **Thời gian trung bình mỗi bài báo** | **0.76s – 1.24s / bài** | Bao gồm đọc TeX, mở rộng đường dẫn, tách câu, dựng cây, khử trùng lặp và xuất Parquet |
| **3** | **Thời gian trung bình mỗi phiên bản có TeX** | **~460 – 780 ms / version** | Tính trên `37,967` phiên bản có nguồn TeX hợp lệ |
| **II** | **MỨC TIÊU THỤ BỘ NHỚ (RAM)** | | |
| **4** | **RAM đỉnh (Peak RSS)** | **674.16 – 701.77 MiB** | Chiếm dưới **5.5%** tổng `12.67 GiB` RAM của Colab, không gặp lỗi tràn bộ nhớ |
| **5** | **RAM trung bình (Mean RSS)** | **130.04 – 200.72 MiB** | Mức RAM giữ ổn định suốt phiên chạy nhờ giải phóng bộ nhớ sau từng bài |
| **III** | **DUNG LƯỢNG PARQUET ĐẦU RA (M2)** | | |
| **6** | **Tổng kích thước 3 bảng Parquet M2** | **1,117.27 MiB** (`1.091 GiB`) | Nén Snappy (`elements`: `902.35 MiB`, `hierarchy`: `88.50 MiB`, `bibtex`: `126.41 MiB`) |
| **7** | **Dung lượng trung bình mỗi phân dải** | **217.22 – 227.95 MiB / người** | Phân bổ đồng đều giữa 5 thành viên |

### Chi tiết hiệu năng theo từng thành viên

| Thành viên | Số bài xử lý | Thời gian chạy (Wall Time) | Tốc độ TB (s/bài) | RAM đỉnh (Peak RSS) | RAM TB (Mean RSS) | Trạng thái |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Huỳnh Nhi** (`huynh-nhi`) | 5,000 | **1.06 h** (`3,807.28 s`) | 0.76 s / bài | 693.34 MiB | 161.22 MiB | Hoàn tất (Exit 0) |
| **Mẫn Nhi** (`man-nhi`) | 5,000 | **1.63 h** (`5,863.15 s`) | 1.17 s / bài | 674.16 MiB | 157.37 MiB | Hoàn tất (Exit 0) |
| **Hoàng** (`hoang`) | 5,000 | **1.72 h** (`6,203.72 s`) | 1.24 s / bài | 701.77 MiB | 200.72 MiB | Hoàn tất (Exit 0) |
| **Minh Trọng** (`trong`) | 5,000 | **1.67 h** (`6,027.53 s`) | 1.21 s / bài | 676.53 MiB | 165.11 MiB | Hoàn tất (Exit 0) |
| **Phúc Khang** (`khang`) | 5,000 | **1.50 h** (`5,416.48 s`) | 1.08 s / bài | 689.44 MiB | 130.04 MiB | Hoàn tất (Exit 0) |
| **TOÀN NHÓM** | **25,000** | **1.06h – 1.72h / dải** | **1.09 s / bài (TB)** | **674.16 – 701.77 MiB** | **130.04 – 200.72 MiB** | **5/5 Hoàn tất** |

---

## 3. Trực quan hóa thời gian thực thi

```{code-cell} python
:tags: [remove-input]
import sys
from pathlib import Path
import plotly.graph_objects as go

root = next(p for p in [Path.cwd(), *Path.cwd().parents] if (p / "myst.yml").exists())
if str(root) not in sys.path:
    sys.path.insert(0, str(root))

from book.lib import unified

m2 = unified.load_json("m2_unified_summary")

owners = ["huynh-nhi", "man-nhi", "hoang", "trong", "khang"]
names = ["Huỳnh Nhi", "Mẫn Nhi", "Hoàng", "Minh Trọng", "Phúc Khang"]
wall_h = [round(m2["by_owner"][o]["benchmark"]["wall_hours"], 2) for o in owners]
speed_s = [round(m2["by_owner"][o]["benchmark"]["mean_seconds_per_processed_publication"], 2) for o in owners]

fig_m2_bench = go.Figure(data=[
    go.Bar(
        x=names,
        y=wall_h,
        text=[f"{h}h ({s}s/bài)" for h, s in zip(wall_h, speed_s)],
        textposition="outside",
        marker_color="#1f77b4"
    )
])

fig_m2_bench.update_layout(
    title="<b>Thời gian chạy thực tế Milestone 2 trên Colab 2 vCPU theo từng phân dải (bộ tách câu rule)</b>",
    xaxis_title="Thành viên phụ trách",
    yaxis_title="Thời gian thực thi (Giờ)",
    yaxis=dict(range=[0, 2.2]),
    template="plotly_white",
    height=400
)

unified.render_plotly(fig_m2_bench, height=400)
```

---

## 4. Thử nghiệm đối chiếu 4 bộ tách câu

Trước khi chạy chính thức 25,000 bài, nhóm tiến hành thử nghiệm so sánh 4 phương án tách câu:
1. **`rule`:** Bộ tách câu dựa trên biểu thức chính quy và danh sách viết tắt chuyên ngành, có kiểm tra vùng toán và lệnh trích dẫn.
2. **`punkt`:** Bộ tách câu không giám sát của NLTK (`punkt_tab English`).
3. **`spacy`:** Mô hình phân đoạn câu từ gói `spaCy` (`en_core_web_sm 3.8.0`).
4. **`sat`:** Mô hình mạng nơ-ron `Segment Any Text` (`wtpsplit 2.2.2`, `sat-3l-sm ONNX CPU`).

### A. Đánh giá trên tập chẩn đoán TeX 11 bài

Tập kiểm thử gồm `1,574` khối văn bản khoa học chứa công thức inline `$x_i$`, từ viết tắt (*et al.*, *vs.*, *e.g.*, *i.e.*), dấu ba chấm và cặp ngoặc trích dẫn.

```{code-cell} python
:tags: [remove-input]
import plotly.graph_objects as go
from book.lib import unified

tb = unified.load_json("m2_tokenizer_benchmark")
methods = tb["diagnostic_11_papers"]["methods"]

m_names = [m["label"] for m in methods]
contracts = [m["contract_passed"] / m["contract_total"] * 100 for m in methods]
diag = [m["diagnostic_passed"] / m["diagnostic_total"] * 100 for m in methods]

fig_diag = go.Figure(data=[
    go.Bar(
        name="Tuân thủ hợp đồng bảo toàn (40 tiêu chí)",
        x=m_names,
        y=contracts,
        text=[f"{v:.1f}%" for v in contracts],
        textposition="auto",
        marker_color="#2ca02c"
    ),
    go.Bar(
        name="Đạt ca chẩn đoán khó (12 ca)",
        x=m_names,
        y=diag,
        text=[f"{v:.1f}%" for v in diag],
        textposition="auto",
        marker_color="#ff7f0e"
    )
])

fig_diag.update_layout(
    barmode="group",
    title="<b>Đánh giá 4 bộ tách câu trên tập chẩn đoán TeX 11 bài</b>",
    xaxis_title="Bộ tách câu",
    yaxis_title="Tỷ lệ đạt (%)",
    yaxis=dict(range=[0, 115]),
    template="plotly_white",
    height=400,
    margin=dict(t=95),
    legend=dict(orientation="h", yanchor="bottom", y=1.05, xanchor="right", x=1)
)

unified.render_plotly(fig_diag, height=400)
```

| Phương pháp | Cấu hình | Ca chẩn đoán khó (12 ca) | Bảo toàn cấu trúc (40 tiêu chí) | Số câu tách được | Thời gian chạy |
|:---|:---|:---:|:---:|:---:|:---:|
| **`rule` (Chọn dùng)** | **Python + regex/vocab** | 7 / 12 | **40 / 40 (100.0%)** | 5,635 câu | **0.54s – 0.80s** |
| **`punkt`** | NLTK 3.10.4 (`punkt_tab`) | 8 / 12 | 38 / 40 (95.0%) | 5,630 câu | 0.79 s |
| **`spacy`** | spaCy 3.8.18 (`senter`) | **10 / 12** | 35 / 40 (87.5%) | 5,608 câu | 3.37 s |
| **`sat`** | wtpsplit 2.2.2 (`sat-3l-sm` ONNX) | 9 / 12 | 27 / 40 (67.5%) | 5,466 câu | 222.13 s |

### B. Đo lường mở rộng trên dải 100 bài báo

Thử nghiệm mở rộng trên 100 bài thực tế (`93` bài có nguồn TeX hợp lệ, `7,525` khối văn bản, `31,607` câu) giữa `spacy` và `sat` cho kết quả:

| Bộ tách câu | Cấu hình mẻ (Batch) | Thời gian (93 bài) | Tốc độ (s/ver) | RAM đỉnh (Peak RSS) | Ước tính trên 40,000 phiên bản |
|:---|:---:|:---:|:---:|:---:|:---:|
| **`spacy`** | Outer batch = 1 | 17.28 s | 0.186 s/ver | 151.54 MiB | ~2.06 giờ |
| **`spacy`** | Outer batch = 32 | 9.70 s | 0.104 s/ver | 163.59 MiB | ~1.16 giờ |
| **`sat`** | Outer batch = 1, Inner = 1 | 1,283.91 s (~21.4 phút) | 13.805 s/ver | 1,310.14 MiB | **~153.33 giờ** (~6.4 ngày liên tục) |

---

## 5. Lý do chọn bộ tách câu `rule` cho toàn bộ 25,000 bài

Từ các số liệu đo đạc trên, nhóm chọn **`rule`** làm bộ tách câu chạy chính thức cho toàn bộ 25,000 bài báo vì 3 lý do thực tế:

1. **Đạt 40/40 tiêu chí bảo toàn cấu trúc (100%):**
   - `rule` không cắt nhầm câu ở bên trong công thức toán inline `$x_i \dots y_i$`, khối phương trình hoặc trong ngoặc trích dẫn `\cite{...}`.
   - Các bộ tách câu học máy như `spacy` (35/40) hoặc `sat` (27/40) vẫn có tỷ lệ cắt đứt giữa các biểu thức toán hoặc viết tắt có dấu chấm.
2. **Phù hợp thời gian chạy trên Google Colab CPU:**
   - Bộ `rule` hoàn thành mỗi phân dải 5,000 bài trong **1.06h – 1.72h** (trung bình ~`1.09` giây/bài).
   - Ngược lại, `sat` ước tính mất **~153.33 giờ** (~`6.4` ngày chạy liên tục trên 2 vCPU) cho `40,000` phiên bản, vượt xa giới hạn thời gian một phiên Colab.
3. **Chiếm dụng bộ nhớ thấp và ít phụ thuộc:**
   - `rule` chỉ dùng Python thuần và biểu thức chính quy nên giữ RAM đỉnh ổn định ở mức **674.16 – 701.77 MiB**, không cần nạp mô hình ONNX/PyTorch như `sat` (`1,310.14 MiB` ngay ở thử nghiệm 100 bài).
