---
kernelspec:
  name: python3
  display_name: Python 3
---
# 1.2 Khám phá bài báo (discovery)

> **Người phụ trách:** Mẫn Nhi (`@NhiNgo49`)  
> **Reviewer:** Hoàng (`huynhhuyhoang2006@gmail.com`)

---

## 1. Mục tiêu

Discovery tạo danh sách ID ứng viên theo dải được giao, gửi các ID đến arXiv API để xác minh bài tồn tại và phân loại từng ID thành:

- **Found:** API trả về entry có ID nằm trong batch được yêu cầu.
- **Excluded:** phản hồi Atom hợp lệ và đầy đủ xác nhận ID không xuất hiện trong feed.
- **Unresolved:** chưa đủ bằng chứng để kết luận, thường do lỗi request hoặc phản hồi không đầy đủ.

Việc phân biệt `excluded` và `unresolved` quan trọng: timeout, lỗi mạng hoặc phản hồi hỏng không được xem là bằng chứng một bài không tồn tại.

## 2. Cấu hình dải ID

Năm dải mã arXiv được phân công cho năm thành viên:

| Thành viên | Bắt đầu | Kết thúc |
|---|---:|---:|
| `khang` | 2025-06, ID 20788 | 2025-07, ID 1658 |
| `trong` | 2025-04, ID 17523 | 2025-05, ID 665 |
| `hoang` | 2025-03, ID 6914 | 2025-03, ID 11913 |
| `man-nhi` | 2025-01, ID 12642 | 2025-01, ID 17641 |
| `huynh-nhi` | 2024-09, ID 3594 | 2024-09, ID 8593 |

Các mốc được tính gộp cả hai đầu (`inclusive`). Bộ sinh ID tạo mã theo tháng với phần số thứ tự gồm năm chữ số, ví dụ `2501.12642`. Nếu dải đi qua tháng tiếp theo, hệ thống tăng tháng và bắt đầu lại số thứ tự theo mốc kết thúc đã cấu hình. Không thể suy luận số bài thực tế từ tổng số ID ứng viên vì nhiều ID cuối tháng không tồn tại.

## 3. Quy trình xử lý

```{mermaid}
flowchart TD
    A["Đọc RangeConfig"] --> B["Sinh candidate IDs"]
    B --> C["Chia batch tối đa 100 ID"]
    C --> D["Gửi arXiv Atom API"]
    D --> E{"Feed hợp lệ và đầy đủ?"}
    E -->|Có| F["Phân loại found / excluded"]
    E -->|Không hoặc payload lỗi| G["Xác minh từng ID còn mơ hồ"]
    G --> H{"Có entry hợp lệ?"}
    H -->|Có| I["Found"]
    H -->|Feed đầy đủ, không có entry| J["Excluded"]
    H -->|Request / payload chưa xác minh| K["Unresolved"]
    F --> L["Tổng hợp Result"]
    I --> L
    J --> L
    K --> L
```

### 3.1. Sinh ID và chia batch

Hệ thống duyệt từng tháng trong cấu hình để sinh danh sách ID ứng viên và chia thành các lô kích thước mặc định `100` ID (giới hạn tối đa cho mỗi truy vấn `id_list` của arXiv API). Khi chạy thử nghiệm giới hạn số lượng ứng viên, kết quả được đánh dấu `partial` kể cả khi mọi ID trong phạm vi thử đã được xác minh.

### 3.2. Gửi request và kiểm tra phản hồi

Hệ thống gửi danh sách ID tới arXiv Atom API và kiểm tra tính hợp lệ của XML, các entry lỗi, ID trả về ngoài danh sách hỏi và tính đầy đủ của phân trang. Phản hồi HTTP 200 không tự động đồng nghĩa với thành công nếu nội dung Atom feed bị cắt xén hoặc thiếu mục.

Client áp dụng timeout 30 giây, tối đa 3 lần thử cho mỗi request và khoảng nghỉ mặc định 3 giây giữa hai lần gọi. Các lỗi mạng, HTTP 429 và lỗi máy chủ (500, 502, 503, 504) được tự động thử lại, đồng thời tôn trọng thời gian chờ trong header `Retry-After` nếu có.

### 3.3. Xác minh ID còn mơ hồ

Nếu một lô nhiều ID cho phản hồi chưa đủ kết luận, hệ thống truy vấn riêng từng ID. Một ID chỉ bị đưa vào danh sách `excluded` khi phản hồi đơn lẻ hợp lệ và đầy đủ nhưng không chứa entry tương ứng; các trường hợp chưa đủ bằng chứng giữ ở trạng thái `unresolved`.

### 3.4. Checkpoint và chạy tiếp

Kết quả phân loại Discovery được lưu checkpoint theo từng lô. Các lô đã xác minh được tái sử dụng khi chạy tiếp; chỉ những ID ở trạng thái `unresolved` mới cần truy vấn lại, đồng thời đối chiếu thông tin dải ID và danh sách lô để tránh dùng nhầm dữ liệu của phạm vi khác.

## 4. Trạng thái kết quả

| Điều kiện | Trạng thái | Ý nghĩa |
|---|---|---|
| Duyệt hết dải và không còn ID `unresolved` | `success` | Discovery hoàn tất |
| Bị giới hạn số lượng hoặc còn ID `unresolved` nhưng có kết quả | `partial` | Có dữ liệu nhưng chưa hoàn tất |
| Không xác minh được dữ liệu hữu ích | `failed` | Không có kết quả đủ tin cậy |

Đầu ra lưu danh sách bài tìm thấy (`found`), các ID bị loại (`excluded`), các ID chưa xác minh (`unresolved`) kèm thông tin truy vết nguồn API và số lượng ứng viên đã kiểm tra.

## 5. Lựa chọn nguồn dữ liệu

Hệ thống sử dụng **arXiv Atom API** cho công đoạn Discovery (xác định danh sách ID tồn tại theo lô `id_list`), tách biệt với giao thức **OAI-PMH arXivRaw** dùng ở công đoạn Metadata để khai thác toàn bộ lịch sử phiên bản và chi tiết tác giả.

## 6. Dữ liệu và biểu đồ từ kết quả thực nghiệm

Toàn nhóm đã rà soát tổng cộng **179.012 ID ứng viên** để thu được đúng **25.000 bài báo hợp lệ** (5.000 bài/thành viên). Hai dải bắc ngang ranh giới tháng (`trong`: `2504.17523–2505.00665` quét `83.142` ID; `khang`: `2506.20788–2507.01658` quét `80.870` ID) phải quét cạn tới `99999` của tháng đầu trước khi chuyển tháng mới, trong khi 3 dải nội tháng (`hoang`, `man-nhi`, `huynh-nhi`) quét đúng `5.000` ID.

Riêng dải của Mẫn Nhi (`2501.12642` – `2501.17641`):
- Số ID ứng viên đã kiểm tra: `5.000 / 5.000` (chia 50 lô, `0` bị loại, `0` chưa xác minh).
- Thời gian thực thi Discovery: `168,5` giây trong đợt chạy chuẩn hóa.

```{code-cell} python
:tags: [remove-input]
import sys
from pathlib import Path
import plotly.graph_objects as go

root = next(p for p in [Path.cwd(), *Path.cwd().parents] if (p / "myst.yml").exists())
if str(root) not in sys.path:
    sys.path.insert(0, str(root))

from book.lib import unified

m1 = unified.load_json("m1_final_corpus")
owners = ["huynh-nhi", "man-nhi", "hoang", "trong", "khang"]
candidates = [m1["by_owner"][o]["range"]["discovery_candidates"] for o in owners]
found = [m1["by_owner"][o]["papers"] for o in owners]

fig = go.Figure(data=[
    go.Bar(name="ID ứng viên đã quét", x=owners, y=candidates, marker_color="#94a3b8", text=[f"{v:,}" for v in candidates], textposition="outside"),
    go.Bar(name="Bài hợp lệ tìm thấy", x=owners, y=found, marker_color="#2563eb", text=[f"{v:,}" for v in found], textposition="outside"),
])
fig.update_layout(
    title=f"Discovery toàn nhóm: {m1['total_discovery_candidates']:,} ứng viên → {m1['total_papers']:,} bài báo",
    yaxis_type="log",
    yaxis_title="Số lượng ID (thang log)",
    barmode="group",
    template="plotly_white",
)
unified.render_plotly(fig, height=380)
```

