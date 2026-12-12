# Dashboard Hành Động v2 · Nhóm HaiMua

> **Trạng thái tệp.** Mục 2–7 (C1–C3, Khối A, T1–T3) do **Đặng Minh Thu** viết. Mục 1 (Phạm vi) và mục 8 (Khối B, luật quyết định) do **Nguyễn Xuân Khánh Linh** chốt theo phân công trong [TEAM.md](../TEAM.md).
>
> **Quy ước bằng chứng.** Số liệu E1–E4 ở mục 3 là **số đo thật do Linh và Thu đo ngày 10/12/2026**, đã ẩn danh (chi tiết ở [phiếu đo](phieu-do-bang-chung.md)). Mẫu nhỏ và chưa chấm chéo. M1 mới có một phần baseline từ E1; M2–M5 `Chưa đo`. Các con số như cỡ mẫu, hạn phản hồi hay luật tắt AI là **tham số thiết kế nhóm đã chốt**, không phải kết quả đã đo. Không có ô nào thay bằng 0 hoặc số ước lượng.

---

## 1. Phạm vi và triệu chứng (P1, P2 · Linh)

| Mục | Nội dung |
|---|---|
| Công cụ AI | **ChatGPT Team**: một Custom GPT nội bộ "Trợ lý CSKH" được nạp tài liệu chính sách đổi trả và giao hàng, dùng để **soạn nháp phản hồi ticket**. |
| Nhóm người dùng chính | **Nhân viên CSKH tuyến 1** của một cửa hàng bán lẻ online (tổng số người: chưa thống kê, ghi lại khi thu baseline trước 26/12/2026; lượt đo 10/12 quan sát 2 agent ở E3 và phỏng vấn 3 agent ở E4). |
| Vai trò khác (không phải người dùng chính) | Trưởng nhóm CSKH (owner workflow, QA); Người phụ trách chính sách (owner tài liệu); CSKH tuyến 2 / Trưởng ca (nhận chuyển cấp, duyệt hoàn tiền); Admin workspace (quyền, cấu hình GPT). |
| Mục tiêu công việc | Khách nhận phản hồi **đúng chính sách hiện hành** và **đủ chi tiết đơn** ngay ở lần phản hồi đầu. Ca xong khi phản hồi đầu đã gửi và ticket không bị mở lại vì sai thông tin. |

| Mã | Workflow | Bắt đầu | Đầu vào | Đầu ra / kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|
| **W1** | Trả lời câu hỏi chính sách đổi trả | Ticket mới loại "Đổi trả" được gán cho agent tuyến 1 | Nội dung ticket, ngày nhận hàng, tình trạng sản phẩm, chính sách đổi trả | Phản hồi đầu được gửi cho khách | Hàng lỗi cần giám định; khách doanh nghiệp |
| **W2** | Xử lý khiếu nại giao hàng trễ | Ticket loại "Giao hàng" | Nội dung ticket, trạng thái vận đơn, chính sách bồi thường giao trễ | Phản hồi đầu nêu tình trạng và phương án | Mất hàng, đơn cần mở điều tra với hãng vận chuyển |
| **W3** | Chuyển cấp yêu cầu hoàn tiền | Ticket W1/W2 có yêu cầu hoàn tiền | Tóm tắt ca, căn cứ chính sách | Ca được tuyến 2 **nhận** (gán và xác nhận) | Quyết định hoàn tiền (thuộc tuyến 2, không do tuyến 1) |

**Triệu chứng quan sát được.** Ở **bước soạn phản hồi đầu của W1/W2**, agent tuyến 1 có mở GPT để tạo nháp, nhưng sau đó **mở lại tài liệu chính sách trên Drive để đối chiếu và viết lại phần nội dung chính sách/chi tiết đơn** trước khi gửi. Dấu hiệu: bản gửi khách khác nội dung chính của bản nháp AI; agent phải chuyển qua lại nhiều cửa sổ. **Đo ngày 10/12/2026:** 5/5 ticket quan sát phải nhập lại thông tin đơn và 4/5 ticket phải mở Drive (E3). Tỷ lệ viết lại nội dung (M2): **Chưa đo**, sẽ đếm trong kỳ baseline.

**Một ca bị tính là có triệu chứng** khi agent phải **viết lại nội dung** nháp AI (đổi ý chính sách hoặc chi tiết đơn) trước khi gửi. Chỉ sửa câu chữ, xưng hô hoặc định dạng thì không tính.

**Đơn vị quan sát:** **một ticket**, tính ở lần phản hồi đầu. Ticket trùng (khách gửi lại cùng yêu cầu) tính một lần. Ticket ngoài phạm vi W1–W3 bị loại. Ca có yêu cầu hoàn tiền vừa tính ở W1/W2 (soạn phản hồi), vừa theo dõi riêng ở W3 (chuyển cấp). Ticket không dùng AI ghi riêng là "không dùng AI": loại khỏi mẫu số của M1, M2 nhưng vẫn tính vào M3 để không che mất việc agent bỏ công cụ.

---

## 2. Quét năm vùng (C1 · Thu)

Trạng thái gồm: `Có tín hiệu` / `Chưa thấy` / `Chưa đủ dữ liệu`. Chỉ ghi `Chưa thấy` khi đã kiểm tra mà không thấy tín hiệu.

| Vùng | Tín hiệu đã thấy | Điều chưa biết / cách kiểm | Trạng thái |
|---|---|---|---|
| **Sẵn sàng** | Tài liệu nạp vào GPT không ghi ngày hiệu lực và không có owner cập nhật. Chưa có quy định rõ được dán thông tin gì của khách vào GPT. | Bản trong GPT có cũ hơn bản trên Drive không? Kiểm bằng cách so ngày sửa và nội dung từng điều khoản (E2). | Có tín hiệu |
| **Workflow** | GPT nằm ngoài helpdesk. Agent copy nội dung ticket sang GPT, tự tra trạng thái đơn ở hệ thống khác, rồi dán kết quả ngược lại. | Mỗi ticket chuyển cửa sổ mấy lần, nhập lại mấy trường? Đo bằng quan sát end-to-end (E3). | Có tín hiệu |
| **Con người** | Agent vẫn mở GPT, nên chưa thấy dấu hiệu "không muốn dùng". Có thể có khác biệt về kỹ năng viết prompt. | Viết lại vì không tin nội dung hay vì không biết cách dùng? Kiểm bằng phỏng vấn lý do sửa (E4) và so prompt giữa các agent. | Chưa đủ dữ liệu |
| **Tin cậy** | Nháp AI **không phải lúc nào cũng** chỉ ra điều khoản làm căn cứ (E1: 8/20 nháp không có, trong đó có cả 4 nháp sai). Nháp có dẫn căn cứ cũng không kèm phiên bản hay ngày hiệu lực, nên agent không biết căn cứ đó còn hiện hành không và không xác minh nhanh được. Chưa có kênh báo lỗi AI hay người xử lý lỗi lặp. | Tỷ lệ nháp sai chính sách hiện hành là bao nhiêu? Kiểm bằng QA mẫu (E1). | Có tín hiệu |
| **Đo lường** | Hiện chỉ biết "có dùng GPT" (lượt mở). Không có trường nào ghi việc nháp được dùng hay bị viết lại, cũng không có baseline thời gian soạn. | Helpdesk có lưu thời điểm mở ticket và gửi phản hồi đầu không? Kiểm với Admin. | Có tín hiệu (thiếu đo) |

**Chọn vùng xử lý:** **Tin cậy + Sẵn sàng** (A1) và **Workflow** (A2). Hai vùng này giải thích trực tiếp vì sao agent phải "mở lại tài liệu và viết lại". Vùng Con người giữ ở dạng giả thuyết cạnh tranh (xem mục 3). Vùng Đo lường được xử lý bằng Khối B, không xếp là nguyên nhân gốc.

---

## 3. Nguyên nhân gốc và bằng chứng (C2 · Thu)

### Bằng chứng cần có (phép đo, phạm vi, đơn vị, hạn chế)

| Mã | Phép đo / quan sát | Phạm vi và đơn vị | Kết quả (đã ẩn danh) | Hạn chế |
|---|---|---|---|---|
| **E1** | QA mẫu nháp AI: chấm từng nháp theo hai câu hỏi (a) đúng chính sách **hiện hành** không; (b) có chỉ ra được điều khoản làm căn cứ không | Ngẫu nhiên 20 ticket W1/W2 có dùng GPT trong 2 tuần gần nhất (10 W1, 10 W2); đơn vị: nháp | *Đo 10/12:* sai chính sách **4/20** (W1 2/10, W2 2/10) · có căn cứ **12/20** · cả 4 nháp sai đều không có căn cứ · chưa chấm chéo 5 ca | Một người chấm (Thu); Linh chấm lại độc lập 5 ca trước 19/12/2026 để kiểm độ nhất quán |
| **E2** | So từng điều khoản giữa bản tài liệu trong GPT và bản hiện hành trên Drive | Toàn bộ điều khoản đổi trả và giao trễ; đơn vị: điều khoản | *Đo 10/12:* lệch hoặc thiếu **3/10** điều khoản (lệch 2: phí vận chuyển đổi trả, hỗ trợ giao trễ; thiếu 1: điều kiện chuyển cấp) · ngày sửa hai bản: chưa xác minh | Chỉ cho biết tài liệu cũ, chưa cho biết lỗi xuất hiện thường xuyên đến đâu |
| **E3** | Quan sát end-to-end: đếm số lần chuyển cửa sổ và số trường nhập lại (mã đơn, trạng thái vận đơn, ngày nhận hàng) | 5 ticket W1/W2 (ít nhất 2 mỗi loại), 2 agent; đơn vị: ticket | *Đo 10/12:* 5 ticket (2 W1, 3 W2) · trung vị chuyển cửa sổ **4 lần/ticket** · trung vị trường nhập lại **2/ticket** · nhập lại thông tin đơn **5/5** · mở Drive **4/5** | Mẫu nhỏ; người được quan sát có thể làm khác ngày thường |
| **E4** | Phỏng vấn ngắn sau ca: "Lần này bạn sửa nháp vì sao?" (chọn: sai chính sách / thiếu chi tiết đơn / văn phong / khác) | 3 agent, mỗi người 3 ticket (9 ticket); đơn vị: lý do / ticket | *Đo 10/12:* thiếu chi tiết đơn **4/9** · sai chính sách **3/9** · văn phong **1/9** · khác/không sửa **1/9** | Tự khai báo; chỉ dùng để phân biệt nguyên nhân, không dùng làm số kết quả |

### Nguyên nhân được chọn

| Mã | Nguyên nhân gốc | Bằng chứng | Vì sao giải thích được triệu chứng | Cách giải thích khác và cách loại trừ |
|---|---|---|---|---|
| **A1** | **Nháp AI không truy được về chính sách hiện hành.** Một phần nháp không dẫn điều khoản (E1: 8/20). Phần có dẫn lại dựa trên tài liệu không có phiên bản hay ngày hiệu lực và không có owner cập nhật (E2: 3/10 điều khoản lệch hoặc thiếu). Vì vậy agent không biết nháp nào tin được và phải tự mở lại tài liệu gốc. | E1, E2, E4 (lý do "sai chính sách") | Khi không có căn cứ để kiểm, cách an toàn duy nhất là đọc lại chính sách. Điều này khớp đúng hành vi "mở Drive, đối chiếu, viết lại". | *Agent thiếu kỹ năng prompt?* Nếu E1 cho thấy nháp đúng nhưng agent vẫn viết lại, hoặc E4 chủ yếu ghi "văn phong", thì A1 yếu đi và cần xét ADKAR (Knowledge/Ability). |
| **A2** | **AI bị tách khỏi bước làm việc.** GPT không thấy dữ liệu ticket/đơn, nên nháp chung chung; agent phải nhập lại chi tiết đơn trước và sau khi dùng AI. | E3, E4 (lý do "thiếu chi tiết đơn") | Nháp thiếu chi tiết đơn nên agent phải viết lại phần đó, và việc chuyển cửa sổ khiến thời gian soạn không giảm. | *Ticket W2 vốn phức tạp?* Tách kết quả E3 theo W1/W2. Nếu W1 (ít chi tiết đơn) vẫn bị viết lại nhiều, nguyên nhân nghiêng về A1. |

**Điều kiện giữ kết luận:** nếu E1 và E2 không cho thấy sai lệch chính sách (nháp sai chính sách dưới 2/20 ở E1 **và** E2 không có điều khoản nào lệch), A1 bị hạ thành giả thuyết và nhóm phải chẩn đoán lại vùng Con người. **Áp luật vào số đo ngày 10/12:**

| Giả thuyết | Ngưỡng | Số đo 10/12 | Kết quả đối chiếu |
|---|---|---|---|
| A1 | E1 sai ≥ 2/20 **hoặc** E2 có điều khoản lệch | E1 4/20; E2 3/10 | Đạt ngưỡng xác nhận |
| A2 | E3 nhập lại trường đơn ở phần lớn ca **và** E4 nhiều lý do "thiếu chi tiết đơn" | E3 5/5; E4 4/9 (lý do nhiều nhất) | Phù hợp |
| Giải thích khác: văn phong / kỹ năng prompt | E4 chủ yếu ghi "văn phong" | 1/9 | Không đạt, chưa cần xét ADKAR |

Số đo cũng cho thấy cả 4 nháp sai đều không dẫn điều khoản. Điều này ủng hộ lựa chọn can thiệp "bắt buộc dẫn mã điều khoản" của A1. **A1 và A2 đã có bằng chứng đo thật, nhưng mẫu nhỏ và chưa chấm chéo.** Kết luận chỉ được chốt sau khi Linh chấm chéo 5 ca của E1 (hạn 19/12/2026), trước khi bắt đầu pilot (mục 7).

---

## 4. Chọn framework (C3 · Thu)

| Framework | Vì sao chọn (vùng cần phân tích) | Kết quả phân tích | Thay đổi gì trong thiết kế |
|---|---|---|---|
| **Chuỗi kiểm soát tin cậy** (cho A1) | Lỗi chính sách không bị chặn ở lớp nào. Agent đang tự làm lớp kiểm soát duy nhất, bằng cách đọc lại toàn bộ tài liệu. | **Trước:** không có lớp kiểm phiên bản tài liệu và không có owner. **Trong:** không bắt buộc dẫn căn cứ và không có trạng thái "không đủ căn cứ". **Sau:** không QA mẫu, không có sổ lỗi, không xử lý lỗi lặp. | (1) Lập bảng chính sách có **mã điều khoản và ngày hiệu lực**, có owner cập nhật. (2) GPT phải dẫn mã điều khoản, không có căn cứ thì trả `KHÔNG ĐỦ CĂN CỨ`. (3) Agent chỉ đối chiếu mã điều khoản thay vì đọc lại cả tài liệu. (4) QA hằng tuần và luật tắt AI theo loại yêu cầu khi lỗi lặp lại. |
| **Mollick** (Just Me / Delegated / Automated) | Chưa rõ AI được làm gì và người phải giữ quyết định nào, nhất là ở W3 (tiền). | W1, W2: soạn nháp là **Delegated** (AI làm, agent kiểm). W3: quyết định hoàn tiền là **Just Me** (tuyến 2); AI chỉ tóm tắt ca (Delegated). **Không bước nào được Automated**, vì gửi sai chính sách tác động trực tiếp tới khách và tiền. | Không cho gửi phản hồi tự động. Agent là người duyệt cuối ở W1/W2. AI không được hứa hoàn tiền: GPT có chỉ dẫn "không đề xuất số tiền hoàn". |
| ADKAR (không chọn làm chính) | Chưa có bằng chứng về Desire hay Knowledge. Agent vẫn mở GPT, nên vấn đề không nằm ở việc không muốn dùng. | Chưa chấm. | Chỉ dùng nếu E1/E4 loại A1 (xem điều kiện ở mục 3). Không đưa "đào tạo prompt" vào làm can thiệp chính. |

---

## 5. Khối A · Chẩn đoán và can thiệp (Thu)

| `A#` | Triệu chứng · vùng · workflow | Bằng chứng → nguyên nhân gốc | Framework | Can thiệp chính · owner · dấu hiệu hoàn thành | Chỉ số liên kết |
|---|---|---|---|---|---|
| **A1** | Agent mở lại Drive và viết lại phần chính sách · **Tin cậy + Sẵn sàng** · **W1, W2** | E1, E2, E4 → nháp không truy được về chính sách hiện hành; tài liệu không có phiên bản và không có owner | Chuỗi kiểm soát tin cậy | **Bảng chính sách có mã và ngày hiệu lực**, nạp lại vào GPT. Chỉ dẫn bắt buộc dẫn mã, không có căn cứ thì trả `KHÔNG ĐỦ CĂN CỨ`. Agent kiểm theo checklist 2 điểm. Owner: **Người phụ trách chính sách** (bảng), **Admin** (cấu hình GPT). Xong khi: 100% điều khoản W1/W2 có mã; 3 ca thử (mục 6.4) đều qua. | **M1** (sản phẩm), **M2**, **M4** |
| **A2** | Agent nhập lại chi tiết đơn và chuyển nhiều cửa sổ · **Workflow** · **W1, W2, W3** | E3, E4 → AI tách khỏi bước làm việc, không có dữ liệu ca | Mollick (ranh giới), Chuỗi kiểm soát (đầu vào) | **Mẫu đầu vào 4 trường** (loại yêu cầu, trạng thái đơn, số ngày từ khi nhận hàng, yêu cầu của khách), **không chứa dữ liệu định danh**, đặt thành macro trong helpdesk để copy một lần. Thêm mẫu tóm tắt chuyển cấp W3. Owner: **Trưởng nhóm CSKH**. Xong khi: macro có trên helpdesk và agent pilot dùng được ở 3 ca thử. | **M2**, **M3**, **M5** |

---

## 6. Thiết kế can thiệp (T1, T2 · Thu)

### 6.1 AS-IS và TO-BE (cùng đơn vị: một ticket, cùng điểm bắt đầu và kết thúc)

**W1/W2 · Soạn phản hồi đầu**

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu / kết thúc | Ticket W1/W2 được gán → gửi phản hồi đầu | **Giữ nguyên** để so sánh được trước và sau |
| Bước 1 · Thu thập | Agent đọc ticket, tự tra trạng thái đơn ở hệ thống khác | Agent điền **macro 4 trường** (không có dữ liệu định danh) ngay trong helpdesk *(A2)* |
| Bước 2 · Tạo nháp | Copy tự do sang GPT; GPT trả nháp chung chung, lúc có lúc không dẫn điều khoản, và không ghi phiên bản hay ngày hiệu lực | Dán macro vào GPT. GPT trả nháp **kèm mã điều khoản** (VD `DT-03 · hiệu lực dd/mm/yyyy`) hoặc `KHÔNG ĐỦ CĂN CỨ` *(A1)* · **Delegated** |
| Bước 3 · Kiểm | Mở Drive, đọc lại chính sách, viết lại | **Checklist 2 điểm:** (a) mã điều khoản có trong bảng hiện hành và đúng ý; (b) chi tiết đơn khớp ticket. Chỉ mở bảng ở dòng mã được dẫn *(A1)* · **Just Me** (duyệt) |
| Bước 4 · Gửi | Agent gửi | Agent gửi. Tick trường **"Nháp AI: dùng / sửa câu chữ / viết lại nội dung"** (dữ liệu cho M2) |
| Người quyết định đầu ra | Agent | **Agent** là người duyệt cuối. AI không gửi trực tiếp |

**W3 · Chuyển cấp hoàn tiền**

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu / kết thúc | Khách yêu cầu hoàn tiền → tuyến 2 xử lý | Khách yêu cầu hoàn tiền → **tuyến 2 xác nhận đã nhận** (kết thúc đo của W3) |
| Bàn giao | Nhắn chat cho tuyến 2, không cố định thông tin kèm theo | Gán ticket vào **nhóm "Tuyến 2 – Hoàn tiền"** trên helpdesk, kèm **tóm tắt ca do AI soạn và agent kiểm** (4 trường + mã điều khoản + lý do chuyển) *(A2)* |
| Quyết định | Không rõ ai quyết | **Tuyến 2 / Trưởng ca quyết định hoàn tiền (Just Me)**. AI và tuyến 1 không hứa số tiền với khách |

### 6.2 Phân công người–AI và owner

| Bước | Người làm | AI hỗ trợ | Người duyệt / chịu trách nhiệm | Mức Mollick |
|---|---|---|---|---|
| Duy trì bảng chính sách | Người phụ trách chính sách | — | Người phụ trách chính sách | Just Me |
| Cấu hình GPT (chỉ dẫn, tài liệu) | Admin workspace | — | Trưởng nhóm CSKH | Just Me |
| Soạn nháp W1/W2 | — | Tạo nháp có dẫn mã điều khoản | Agent tuyến 1 | Delegated |
| Gửi phản hồi khách | Agent tuyến 1 | — | Agent tuyến 1 | Just Me |
| Tóm tắt ca W3 | — | Tạo tóm tắt | Agent tuyến 1 kiểm trước khi chuyển | Delegated |
| Quyết định hoàn tiền | Tuyến 2 / Trưởng ca | — | Trưởng ca | Just Me |
| QA mẫu, sổ lỗi AI | Trưởng nhóm CSKH | — | Trưởng nhóm CSKH | Just Me |

### 6.3 Kiểm soát ở ba thời điểm và bàn giao

| Thời điểm | Kiểm soát | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| **Trước khi AI xử lý** | GPT chỉ được nạp **bảng chính sách hiện hành** (có ngày hiệu lực). Khi chính sách đổi, owner cập nhật bảng và Admin nạp lại **trong 1 ngày làm việc**. Đầu vào chỉ là macro 4 trường; **cấm dán tên, SĐT, địa chỉ, mã định danh khách**. | Người phụ trách chính sách; Admin | Ngày hiệu lực trên bảng khớp bản trong GPT (kiểm hằng tuần); số lần phát hiện dữ liệu định danh trong QA |
| **Khi có đầu ra AI** | Nháp không có mã điều khoản, hoặc ghi `KHÔNG ĐỦ CĂN CỨ`, thì **không được dùng**: agent dùng macro mẫu cũ hoặc chuyển tuyến 2. Mã điều khoản không khớp bảng thì bỏ nháp và báo vào sổ lỗi. Câu "nghe hợp lý" mà không có mã thì **bị chặn**, không gửi. | Agent tuyến 1 | Trường "Nháp AI: dùng/sửa/viết lại"; số mục trong sổ lỗi |
| **Sau khi gửi** | QA mẫu hằng tuần (20 ticket ngẫu nhiên có dùng AI). Lỗi ghi vào **sổ lỗi AI** (loại yêu cầu, mã điều khoản, mô tả). Một phản hồi sai chính sách đã đến khách: Trưởng nhóm liên hệ sửa với khách **trong 1 ngày làm việc**. **Cùng loại lỗi lặp ≥ 2 lần/tuần: tắt AI cho loại yêu cầu đó**, quay về macro cũ đến khi owner sửa bảng và 3 ca thử qua lại. | Trưởng nhóm CSKH | M1, M4; số lần tắt hoặc bật lại theo loại yêu cầu |

**Tuyến bàn giao**

| Điều kiện kích hoạt | Người chuyển → người nhận | Thông tin tối thiểu | Hạn phản hồi | Quá hạn / lỗi |
|---|---|---|---|---|
| GPT trả `KHÔNG ĐỦ CĂN CỨ`, hoặc ca không có điều khoản tương ứng | Agent tuyến 1 → Tuyến 2 (nhóm trên helpdesk) | 4 trường + câu hỏi chưa có căn cứ | 4 giờ làm việc | Quá hạn thì Trưởng ca nhận. Đồng thời báo Người phụ trách chính sách bổ sung điều khoản |
| Khách yêu cầu hoàn tiền (W3) | Agent tuyến 1 → Tuyến 2 – Hoàn tiền | Tóm tắt ca đã kiểm + mã điều khoản + lý do | 4 giờ làm việc | Quá hạn thì Trưởng ca nhận và gửi khách thông báo "đang xử lý" |
| Phát hiện nháp sai chính sách | Agent → Trưởng nhóm CSKH (sổ lỗi) | Loại yêu cầu, mã điều khoản, mô tả lỗi | Ghi ngay; Trưởng nhóm xem trong tuần | Lặp ≥ 2 lần/tuần thì tắt AI cho loại đó |
| GPT không truy cập được hoặc lỗi hệ thống | Agent tự xử lý (**đường lui**) | — | — | Dùng **macro mẫu cũ + bảng chính sách**; ticket vẫn hoàn tất, ghi "không dùng AI" |

### 6.4 Thử ba ca

| Ca | Diễn biến theo TO-BE | Kết quả cần thấy |
|---|---|---|
| **Ca chuẩn** · W1 đổi trả trong hạn | Macro 4 trường → GPT dẫn `DT-xx` → agent kiểm 2 điểm → gửi, tick "dùng" | Không mở Drive; có mã điều khoản đúng |
| **Ca thiếu dữ liệu** · W2 không có trạng thái vận đơn | Macro thiếu trường → GPT trả `KHÔNG ĐỦ CĂN CỨ` | Agent không gửi nháp; tra trạng thái hoặc chuyển tuyến 2 theo bảng bàn giao |
| **Ca AI trả sai nghe hợp lý** · GPT trích điều khoản đổi trả cũ | Agent đối chiếu mã thì thấy lệch ngày hiệu lực hoặc nội dung → bỏ nháp, ghi sổ lỗi | Không có phản hồi sai đến khách; lỗi vào sổ và được tính cho luật "lặp ≥ 2 lần" |

---

## 7. Lộ trình 30–60–90 ngày (T3 · Thu)

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu xem tại mốc | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| **0–30** | Đo phần baseline M1–M5 còn thiếu theo cách ở Khối B. Chấm chéo 5 ca E1, xác minh ngày sửa hai bản (E1–E4 đã đo lượt đầu ngày 10/12). Lập bảng chính sách có mã và ngày hiệu lực. Cấu hình lại GPT. Làm macro 4 trường và mẫu tóm tắt W3. Ban hành quy định không dán dữ liệu định danh. Thử 3 ca. | Trưởng nhóm CSKH (chính); Người phụ trách chính sách; Admin | Baseline M1–M5; kết quả E1–E4; checklist 3 ca | Có baseline với đủ cỡ mẫu đã định; 100% điều khoản W1/W2 có mã; 3 ca thử qua; A1/A2 được bằng chứng xác nhận | Không bắt đầu pilot. Nếu E1/E4 bác A1/A2 thì quay lại chẩn đoán. Thiếu nền (bảng, quyền) thì kéo dài chặng sửa nền thêm 2 tuần |
| **31–60** | Pilot với 3 agent trên W1, W2, W3. QA hằng tuần, duy trì sổ lỗi. Hỗ trợ tại chỗ tuần đầu. Sửa điểm vướng của macro và chỉ dẫn GPT. | Trưởng nhóm CSKH; agent pilot | M1, M2, M4 hằng tuần; M3, M5 cuối chặng | M1 và M4 đạt ngưỡng ở Khối B; agent pilot tick trường "Nháp AI" ở ≥ 90% ticket (để dữ liệu dùng được) | M4 vượt ngưỡng: tắt AI cho loại yêu cầu bị lỗi, giữ phần còn lại. M1 dưới ngưỡng: thu hẹp về W1, sửa bảng chính sách rồi đo lại 2 tuần |
| **61–90** | So M1–M5 với baseline trên cùng định nghĩa ca. Chốt owner vận hành lâu dài (bảng chính sách, QA). Đánh giá rủi ro trước khi mở rộng sang toàn nhóm tuyến 1. | Trưởng nhóm CSKH đề xuất; quản lý CSKH quyết định | M1–M5 trước và sau; sổ lỗi 8 tuần | Đạt mọi ngưỡng chất lượng và rủi ro (M1, M4) **và** ít nhất một chỉ số workflow (M2 hoặc M3) cải thiện; có owner vận hành được giao chính thức | Chỉ cải thiện tốc độ mà chất lượng không đạt thì **Sửa** và không mở rộng. Rủi ro không kiểm soát được thì **Dừng**, quay về macro cũ và bàn giao sổ lỗi cho owner chính sách |

---

## 8. Khối B · Đo lường và quyết định (D1–D3 · Linh)

Mọi ngưỡng là **tham số thiết kế**, chưa phải kết quả. Baseline còn thiếu thu trong 13/12–26/12/2026, **trước khi đổi GPT**, do owner từng dòng thực hiện. Tỷ lệ có mẫu số bằng 0 ghi `Chưa đo`, không ghi 0%. So trước–sau dùng cùng định nghĩa ca ở mục 1 và tách riêng W1, W2.

| `M#` | Cấp | Định nghĩa · công thức | Baseline và cách đo | Target · ngưỡng xấu | Dữ liệu đo · kỳ | Owner | Hành động nếu xấu | Nối `A#` |
|---|---|---|---|---|---|---|---|---|
| **M1** | Sản phẩm | Nháp đạt kiểm (%) = nháp đúng chính sách hiện hành **và** dẫn đúng mã / nháp được QA | **Đúng chính sách: 16/20 (80%)**, đo 10/12 (E1), chưa chấm chéo. So trước–sau trên phần này vì AS-IS chưa có mã; phần dẫn mã chỉ áp dụng từ pilot | ≥ 95% (≥ 38/40 trong 2 tuần liền). Dưới 95% là xấu; dưới 80% ở mốc 60 ngày thì Dừng | QA ngẫu nhiên 20 ticket/tuần, chấm chéo 5 | Trưởng nhóm CSKH | Sửa bảng chính sách hoặc chỉ dẫn GPT, thu hẹp về W1 | A1 |
| **M2** | Workflow | Viết lại nội dung (%) = ticket W1/W2 bị viết lại nội dung / ticket W1/W2 có dùng AI | Chưa đo. Đếm tay 40 ticket trong 13/12–26/12/2026, trước khi đổi GPT | Giảm ≥ 30% (tương đối) so với baseline. Giảm ít hơn là xấu | Trường "Nháp AI" trên helpdesk, hằng tuần | Trưởng nhóm CSKH | Phân loại lý do: sai chính sách → xử lý A1; thiếu chi tiết đơn → xử lý A2 | A1, A2 |
| **M3** | Workflow | Trung vị số phút từ lúc gán ticket đến lúc gửi phản hồi đầu, tách W1, W2 | Chưa đo. Timestamp helpdesk 4 tuần trước pilot | Giảm ≥ 15% so với baseline. Tăng là xấu | Timestamp helpdesk, 2 tuần/lần | Trưởng nhóm CSKH | Quan sát lại 5 ticket (như E3) để tìm bước còn nhập lại | A2 |
| **M4** | Workflow (rủi ro) | Số phản hồi sai chính sách **đã đến khách** mỗi tuần = số ca sai trong 20 phản hồi đã gửi được QA + số ca sai phát hiện qua khiếu nại (ca trùng tính một lần). Ghi kèm số ticket có dùng AI trong tuần | Chưa đo. Trong 2 tuần 13/12–26/12/2026, mỗi tuần rà 20 phản hồi đã gửi có dùng AI và toàn bộ khiếu nại W1/W2, cùng cỡ mẫu và kỳ đo với pilot | 0. Từ 1 ca là xấu; cùng loại lỗi ≥ 2 lần/tuần thì tắt AI cho loại đó | QA 20 phản hồi đã gửi/tuần và khiếu nại; hằng tuần. Sổ lỗi AI chỉ có từ pilot nên dùng để cảnh báo, không dùng để so trước–sau | Trưởng nhóm CSKH | Liên hệ sửa với khách trong 1 ngày làm việc; sửa điều khoản; tắt AI theo loại | A1 |
| **M5** | Workflow | Chuyển cấp đúng hạn (%) = ca tuyến 2 xác nhận nhận trong 4 giờ làm việc / ca chuyển. Tính từ lúc tuyến 1 chuyển đến lúc tuyến 2 xác nhận; ca không có xác nhận tính là không đúng hạn | Chưa đo. AS-IS chuyển qua chat nên đếm từ tin nhắn của 4 tuần trước pilot: giờ tuyến 1 gửi yêu cầu và giờ tuyến 2 trả lời nhận; chỉ ghi số tổng hợp | ≥ 90%. Dưới 90% là xấu | Từ pilot: lịch sử gán và xác nhận ticket trên helpdesk, hằng tuần. Nguồn khác baseline nhưng cùng mốc đầu–cuối | Trưởng ca | Trưởng ca trực nhóm Tuyến 2; rà thông tin tối thiểu khi chuyển | A2 |

**Điều kiện dữ liệu:** trường "Nháp AI" phải được tick ở ≥ 90% ticket có dùng AI. Dưới mức này thì M2 chưa được dùng để kết luận.

### Luật Tiếp tục / Sửa / Dừng (D3)

Xét từ trên xuống, gặp điều kiện nào trước thì áp dụng. Thứ tự ưu tiên khi chỉ số trái chiều: **M4 (rủi ro) → M1 (chất lượng) → M2, M3 (workflow) → lượt dùng**. Ví dụ: M3 tốt lên nhưng M2 hoặc M1 xấu thì **Sửa**, không Tiếp tục.

| Ưu tiên | Quyết định | Điều kiện và kỳ đo | Hành động · người làm | Kiểm lại |
|---:|---|---|---|---|
| 1 | **Dừng theo loại yêu cầu** | Bất kỳ tuần nào: cùng loại lỗi chính sách lặp ≥ 2 lần | Tắt AI cho loại đó, dùng macro cũ. Trưởng nhóm CSKH | Bật lại khi điều khoản đã sửa và 3 ca thử qua |
| 2 | **Dừng pilot** | Bất kỳ lúc nào: ≥ 2 phản hồi sai gây thiệt hại tiền trong pilot, hoặc dữ liệu định danh khách lại bị dán vào GPT sau khi đã chấn chỉnh. Mốc 60 ngày: M1 < 80% | Quay về macro cũ, bàn giao sổ lỗi cho Người phụ trách chính sách. Trưởng nhóm đề xuất, quản lý CSKH quyết | Chỉ thử lại khi có kiểm soát mới và 3 ca thử qua |
| 3 | **Sửa** | Cuối mỗi kỳ 2 tuần: M4 ≥ 1, M1 < 95%, M5 < 90%, độ phủ tick < 90%, chưa có baseline hoặc dưới 40 nháp QA. Từ mốc 60 ngày: (M2 giảm < 30% và M3 giảm < 15%), hoặc M2 tăng, hoặc M3 tăng so với baseline | Làm hành động khi xấu của chỉ số tương ứng, không mở rộng. Giữ phạm vi pilot, trừ khi M1 < 95%: thu hẹp về W1, mở lại phần còn lại khi M1 đạt 2 tuần liền. Owner chỉ số | Kỳ 2 tuần kế tiếp |
| 4 | **Tiếp tục (trong pilot)** | 2 tuần liền: M4 = 0, M1 ≥ 95%, M5 ≥ 90%, độ phủ tick ≥ 90%; M2 giảm ≥ 30% hoặc M3 giảm ≥ 15%, và không chỉ số nào trong hai xấu hơn baseline | Giữ 3 agent trên W1–W3. Trưởng nhóm CSKH | Mỗi 2 tuần |
| 5 | **Mở rộng** | Mốc 90 ngày: đạt điều kiện Tiếp tục 2 kỳ liền và có owner vận hành bảng chính sách, QA | Mở cho toàn tuyến 1. Trưởng nhóm đề xuất, quản lý CSKH quyết | 30 ngày sau khi mở rộng |

Mốc đánh giá nếu bắt đầu 13/12/2026: 30 ngày (11/01/2027), 60 ngày (10/02/2027), 90 ngày (12/03/2027).

---

## 9. Phản biện và soát rubric (Thu · phút 100–120)

| Tiêu chí | Tự đánh giá phần đã có | Việc còn thiếu · ai làm |
|---|---|---|
| C1 | Đủ năm vùng; vùng Con người ghi `Chưa đủ dữ liệu` và có cách kiểm | — |
| C2 | Có A1, A2, phép đo E1–E4, cách loại trừ giải thích khác và áp luật vào **số đo ngày 10/12** (mẫu nhỏ) | Thu xác minh ngày sửa hai bản tài liệu; Linh chấm chéo 5 ca E1 |
| C3 | Mỗi framework chỉ ra được thay đổi thiết kế cụ thể | — |
| T1, T2 | AS-IS/TO-BE cùng điểm đầu–cuối; mỗi bàn giao có người nhận, hạn và đường lui; đã thử ba ca | — |
| T3 | Ba mốc có người phụ trách, điều kiện qua và việc làm nếu không qua | Ngưỡng ở cột "Điều kiện qua mốc" phải dùng đúng số Linh chốt ở Khối B |
| D1 | M1 cấp sản phẩm; M2–M5 cấp workflow; A1 → M1, M2, M4; A2 → M2, M3, M5 | — |
| D2, D3 | Đã có công thức, nguồn dữ liệu, owner, hành động, target và luật Tiếp tục/Sửa/Dừng (mục 8, Linh bổ sung) | Đo baseline |
| M1, M2 | [Memo](decision-memo.md) ghi *đề xuất có điều kiện*, dùng đúng mã A#/M# (Linh bổ sung) | — |

**Câu hỏi phản biện gửi Linh khi viết Khối B và memo:**
1. Nếu M3 (tốc độ) giảm nhưng M2 (viết lại) tăng thì quyết định là gì? Đề xuất của Thu: ưu tiên M4 → M1 → M2 → M3; tốc độ tốt không bù được chất lượng xấu.
2. Mẫu số của M1 nhỏ (20 nháp/tuần): ngưỡng nên xét theo 2 tuần liên tiếp để tránh kết luận theo một tuần lệch.
3. Memo không được ghi "pilot thành công". Nếu trích số E1–E4, phải ghi kèm ngày đo, cỡ mẫu và "chưa chấm chéo".
