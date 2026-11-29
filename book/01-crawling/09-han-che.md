# 1.9 Hạn chế và cơ chế chạy tiếp

> **Người phụ trách:** Mẫn Nhi (`@NhiNgo49`)  
> **Reviewer:** Hoàng (`huynhhuyhoang2006@gmail.com`)

---

## 1. Hạn chế của nguồn dữ liệu và quá trình thu thập

1. **Phụ thuộc dịch vụ bên ngoài.** Discovery và ngày nộp v1 phụ thuộc arXiv API; metadata phụ thuộc OAI-PMH; references phụ thuộc Semantic Scholar. Lỗi mạng, HTTP 429, lỗi server hoặc payload thay đổi có thể làm một task thành `partial`/`failed`.
2. **Nguồn references không phải kho lưu trữ đầy đủ tuyệt đối.** T4 chỉ thu được những mục Semantic Scholar trả về tại thời điểm truy vấn. Số mục có arXiv ID là một tập con của `raw_references`; không nên diễn giải số này thành tổng số trích dẫn của bài báo.
3. **Metadata có thể thiếu.** Ngày nộp của một reference chỉ được bổ sung nếu arXiv API trả về ID tương ứng và trường `published` hợp lệ. Module ghi nhận trường thiếu thay vì suy đoán.
4. **Discovery cần xác minh đầy đủ.** ID không xuất hiện trong phản hồi chưa đầy đủ không được xem là không tồn tại. Điều này làm tăng request khi phải xác minh riêng các ID còn mơ hồ.
5. **Giới hạn trang và tốc độ API.** T4 mặc định giới hạn 50 trang mới trong một lượt và phải tuân thủ khoảng chờ/rate limit của từng nguồn. Một bài có nhiều references hoặc gặp 429 có thể cần nhiều lần chạy.
6. **Benchmark phải có phạm vi rõ ràng.** Thời gian, RAM và dung lượng phụ thuộc môi trường, cache mode, số bài và trạng thái mạng. Không dùng benchmark mock hoặc máy cá nhân thay cho kết quả Colab CPU chính thức nếu yêu cầu môn học quy định môi trường đó.

## 2. Cơ chế phục hồi

Hệ thống quản lý trạng thái từng tác vụ bằng cơ sở dữ liệu quan hệ SQLite kèm khóa ghi an toàn. Khi khởi động lại sau gián đoạn, bộ điều phối khôi phục trạng thái và các kết quả đã xác nhận, chỉ thực thi lại những tác vụ còn thiếu hoặc gặp lỗi có thể thử lại:

- **Ở công đoạn Discovery:** lưu kết quả phân loại theo từng lô `100` ID; khi chạy tiếp chỉ cần truy vấn lại các ID chưa xác minh (`unresolved`).
- **Ở công đoạn References:** lưu checkpoint sau mỗi trang hợp lệ, giữ lại cache ngày nộp arXiv và lịch chờ API để tiếp tục đúng từ offset kế tiếp, đồng thời báo lỗi ngay nếu checkpoint sai phạm vi thay vì bỏ qua dữ liệu lỗi.

## 3. Hướng cải tiến và tối ưu đã áp dụng

- **Dò biên tháng theo tìm kiếm nhị phân $O(\log K)$:** Với các dải ID xuyên ranh giới tháng (`trong` quét `83.142` ID, `khang` quét `80.870` ID), việc quét tuyến tính $O(K)$ toàn bộ phần cuối tháng gây lãng phí hàng nghìn request. Chuyển sang dò tìm biên cuối tháng theo thuật toán tìm kiếm nhị phân $O(\log K)$ giúp giảm mạnh số lượt gọi Atom API.
- **Chuyển sang truy vấn theo lô Semantic Scholar (`S2 POST batch`):** Thay cho truy vấn đơn lẻ, cơ chế gọi lô giúp giảm thời gian chạy toàn bộ 5.000 bài/người xuống còn **`16,57` – `22,77` giờ** (giảm **`31,69%` – `47,72%`** so với mốc `26,02` – `35,48` giờ ban đầu), tổng `74.323` lượt gọi HTTP và hoàn tất `24.732 / 25.000` bài (`98,93%`).
- **Tối ưu retry và kiểm toán:** Theo dõi tỷ lệ `unresolved`, `partial`, `failed` theo nguồn; chỉ chạy lại các tác vụ có lỗi tạm thời sau thời gian chờ phù hợp, không thử lại lỗi dữ liệu không hợp lệ.

## 4. Tình trạng xác nhận trên dữ liệu thật (25.000 bài)

Trên bộ dữ liệu Milestone 1 cuối cùng của nhóm:
- **Toàn nhóm (25.000 bài):** Discovery hoàn tất `179.012` ứng viên $\rightarrow$ `25.000` bài; `40.896` phiên bản khai báo; `466.763` arXiv references (`99,77%` đủ metadata).
- **Riêng dải Mẫn Nhi (`man-nhi`):** `5.000/5.000` bài Discovery; `4.951/5.000` bài hoàn tất đầy đủ (`99,02%`); `4.995` bài hoàn tất truy vấn References (`78.635` arXiv refs ở đầu ra cuối với `100%` đủ metadata).

