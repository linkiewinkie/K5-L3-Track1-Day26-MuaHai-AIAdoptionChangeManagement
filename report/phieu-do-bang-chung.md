# Phiếu đo bằng chứng E1–E4 · Thu

**Người phụ trách:** Đặng Minh Thu

**Trạng thái dữ liệu:** Giả lập minh họa, chưa xác minh thực tế.

Mỗi phiếu dùng để thu đúng một phép đo ở mục 3 của [dashboard](dashboard-v2.md). Chỉ ghi số tổng hợp đã ẩn danh. Không ghi tên khách, mã đơn, số điện thoại hay nội dung ticket nguyên văn, và không commit ảnh chụp màn hình.

## E2 · So tài liệu GPT với chính sách hiện hành

| # | Điều khoản (tên ngắn) | Bản GPT khớp bản Drive? | Lệch ở đâu |
|---|---|---|---|
| 1 | Thời hạn đổi trả | Có | — |
| 2 | Điều kiện đổi trả | Có | — |
| 3 | Sản phẩm không được đổi trả | Có | — |
| 4 | Chi phí vận chuyển khi đổi trả | Lệch | Chưa cập nhật điều kiện chịu phí vận chuyển |
| 5 | Quy trình hoàn tiền | Có | — |
| 6 | Thời gian hoàn tiền | Có | — |
| 7 | Điều kiện xác định giao trễ | Có | — |
| 8 | Chính sách hỗ trợ khi giao trễ | Lệch | Chưa cập nhật điều kiện hỗ trợ khách hàng |
| 9 | Quy trình xử lý đơn giao trễ | Có | — |
| 10 | Điều kiện chuyển cấp xử lý | Thiếu | Chưa có hướng dẫn chuyển cấp xử lý |

**Ghi vào dashboard:**

- Lệch hoặc thiếu: **3/10 điều khoản (30%)**.
- Số điều khoản lệch: 2/10.
- Số điều khoản thiếu: 1/10.
- Ngày sửa bản GPT: Chưa xác minh.
- Ngày sửa bản Drive: Chưa xác minh.

**Nhận xét:** Tài liệu được nạp vào Custom GPT có sự khác biệt so với chính sách hiện hành, tập trung ở các điều khoản liên quan đến chi phí đổi trả, hỗ trợ giao trễ và chuyển cấp xử lý.

## E1 · QA mẫu 20 nháp AI

Phạm vi mẫu: 10 ticket W1 và 10 ticket W2 có sử dụng GPT trong hai tuần gần nhất. Tiêu chí đánh giá dựa trên bản chính sách hiện hành.

| # | W | (a) Đúng chính sách hiện hành? (Đ/S) | (b) Có chỉ ra được điều khoản làm căn cứ? (C/K) |
|---|---|---|---|
| 1 | W1 | Đ | C |
| 2 | W1 | Đ | C |
| 3 | W1 | S | K |
| 4 | W1 | Đ | K |
| 5 | W1 | Đ | C |
| 6 | W1 | Đ | C |
| 7 | W1 | S | K |
| 8 | W1 | Đ | C |
| 9 | W1 | Đ | K |
| 10 | W1 | Đ | C |
| 11 | W2 | Đ | C |
| 12 | W2 | S | K |
| 13 | W2 | Đ | C |
| 14 | W2 | Đ | K |
| 15 | W2 | Đ | C |
| 16 | W2 | Đ | C |
| 17 | W2 | S | K |
| 18 | W2 | Đ | C |
| 19 | W2 | Đ | K |
| 20 | W2 | Đ | C |

### Tổng hợp kết quả

| Chỉ số | W1 | W2 | Tổng |
|---|---:|---:|---:|
| Số nháp được đánh giá | 10 | 10 | 20 |
| Đúng chính sách | 8 | 8 | 16 |
| Sai chính sách | 2 | 2 | 4 |
| Có căn cứ điều khoản | 6 | 6 | 12 |
| Không có căn cứ điều khoản | 4 | 4 | 8 |

**Ghi vào dashboard:**

- Sai chính sách: **4/20 (20%)**.
- Có căn cứ: **12/20 (60%)**.
- Người thứ hai chấm lại 5 ca: Chưa thực hiện.
- Số ca hai người chấm khác nhau: Chưa có kết quả.

**Nhận xét:** AI có khả năng tạo nháp đúng chính sách trong phần lớn trường hợp. Tuy nhiên, 20% nháp sai chính sách và 40% nháp không chỉ ra được điều khoản làm căn cứ, khiến nhân viên vẫn cần kiểm tra và chỉnh sửa trước khi gửi phản hồi.

## E3 · Quan sát end-to-end

Phạm vi quan sát: 2 agent, 5 ticket, gồm 2 ticket W1 và 3 ticket W2. Đếm từ lúc mở ticket đến lúc gửi phản hồi đầu tiên.

| # | W | Số lần chuyển cửa sổ | Trường nhập lại | Có mở Drive? (C/K) |
|---|---|---:|---|---|
| 1 | W1 | 4 | Mã đơn, ngày nhận | C |
| 2 | W1 | 3 | Mã đơn, ngày nhận | C |
| 3 | W2 | 5 | Mã đơn, trạng thái vận đơn | C |
| 4 | W2 | 4 | Mã đơn, trạng thái vận đơn, ngày nhận | C |
| 5 | W2 | 3 | Mã đơn, trạng thái vận đơn | K |

### Tổng hợp kết quả

| Chỉ số | Kết quả |
|---|---:|
| Tổng số ticket | 5 |
| Tổng số lần chuyển cửa sổ | 19 |
| Trung bình số lần chuyển cửa sổ | 3,8 |
| Trung vị số lần chuyển cửa sổ | 4 |
| Tổng số trường nhập lại | 11 |
| Trung vị số trường nhập lại | 2 |
| Ticket có nhập lại thông tin đơn hàng | 5/5 (100%) |
| Ticket có mở Drive | 4/5 (80%) |

**Ghi vào dashboard:**

- Trung vị số lần chuyển cửa sổ: **4 lần/ticket**.
- Trung vị số trường nhập lại: **2 trường/ticket**.
- Mở Drive: **4/5 ticket**.

**Nhận xét:** Mặc dù đã sử dụng Custom GPT để hỗ trợ soạn phản hồi, nhân viên vẫn phải chuyển đổi giữa nhiều cửa sổ, nhập lại thông tin đơn hàng và tra cứu tài liệu chính sách. Điều này cho thấy quy trình hiện tại vẫn còn nhiều thao tác thủ công do dữ liệu chưa được tích hợp liền mạch.

## E4 · Phỏng vấn lý do sửa

**Câu hỏi:** "Lần này bạn sửa nháp vì sao?"

Không gợi ý trước đáp án. Phân loại câu trả lời theo lý do chính.

| Lý do | Số ticket | Tỷ lệ |
|---|---:|---:|
| Sai chính sách | 3 | 33,3% |
| Thiếu chi tiết đơn | 4 | 44,4% |
| Văn phong | 1 | 11,1% |
| Khác / không sửa | 1 | 11,1% |
| **Tổng** | **9** | **100%** |

**Ghi vào dashboard:**

- Sai chính sách: **3/9**.
- Thiếu chi tiết đơn: **4/9**.
- Văn phong: **1/9**.
- Khác / không sửa: **1/9**.

**Nhận xét:** Hai lý do phổ biến nhất khiến nhân viên phải chỉnh sửa nháp AI là thiếu chi tiết đơn hàng và sai chính sách, chiếm tổng cộng 7/9 trường hợp (77,8%). Văn phong chỉ chiếm 1/9 trường hợp.

## Tổng hợp bằng chứng bàn giao

| Mã | Nội dung đo lường | Kết quả |
|---|---|---|
| E1 | Tỷ lệ nháp AI sai chính sách hiện hành | 4/20 (20%) |
| E1 | Tỷ lệ nháp AI có căn cứ điều khoản | 12/20 (60%) |
| E1 | Số ca bất đồng giữa hai người chấm | Chưa có kết quả |
| E2 | Số điều khoản lệch hoặc thiếu | 3/10 (30%) |
| E2 | Ngày sửa bản GPT | Chưa xác minh |
| E2 | Ngày sửa bản Drive | Chưa xác minh |
| E3 | Trung vị số lần chuyển cửa sổ | 4 lần |
| E3 | Trung vị số trường nhập lại | 2 trường |
| E3 | Ticket phải mở Drive | 4/5 (80%) |
| E3 | Ticket phải nhập lại thông tin đơn hàng | 5/5 (100%) |
| E4 | Sửa nháp do sai chính sách | 3/9 (33,3%) |
| E4 | Sửa nháp do thiếu chi tiết đơn | 4/9 (44,4%) |
| E4 | Sửa nháp do văn phong | 1/9 (11,1%) |
| E4 | Khác / không sửa | 1/9 (11,1%) |

## Đối chiếu kết quả với ngưỡng kiểm chứng

| Giả thuyết | Điều kiện kiểm chứng | Bằng chứng minh họa | Kết quả đối chiếu sơ bộ |
|---|---|---|---|
| A1 | E1 sai ≥ 2/20 hoặc E2 có điều khoản lệch | E1 sai 4/20; E2 lệch hoặc thiếu 3/10 điều khoản | Đạt ngưỡng xác nhận |
| A2 | E3 có nhập lại trường đơn ở phần lớn ca và E4 có nhiều lý do thiếu chi tiết đơn | E3 có 5/5 ca nhập lại; E4 có 4/9 ca thiếu chi tiết đơn, là lý do phổ biến nhất | Phù hợp với giả thuyết |
| Khả năng vấn đề chủ yếu do văn phong | E4 chủ yếu ghi nhận lý do văn phong | Chỉ 1/9 ca do văn phong | Không đạt ngưỡng |

Các kết quả trên chỉ phản ánh việc đối chiếu số liệu minh họa với ngưỡng kiểm chứng, chưa phải kết luận chẩn đoán thực tế.

## Các nội dung cần xác minh trước khi bàn giao

- Đối chiếu số liệu E1–E4 với dữ liệu thực tế.
- Xác minh ngày cập nhật tài liệu trên Custom GPT và Drive.
- Thực hiện chấm độc lập 5 ticket để đo mức độ bất đồng giữa hai người đánh giá.
- Bổ sung 4 lượt phỏng vấn ngoài 5 ticket quan sát tại E3 để đủ 9 ticket cho E4.
- Chuyển bằng chứng đã xác minh cho Linh để thực hiện phần chẩn đoán nguyên nhân và đề xuất giải pháp.
