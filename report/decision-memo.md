# Memo quyết định — ChatGPT Team hỗ trợ soạn phản hồi ticket CSKH

**Ngày:** 12/12/2026 · **Quyết định: SỬA.** Đây là đề xuất có điều kiện: M1 mới có một phần baseline, M2–M5 **chưa đo**, chưa chạy pilot.

**Triệu chứng và nguyên nhân.** Nhân viên CSKH tuyến 1 mở GPT để tạo nháp ở W1 (đổi trả) và W2 (giao trễ), sau đó mở lại tài liệu chính sách và viết lại nội dung trước khi gửi. Hai nguyên nhân đang giả định: **A1**, nháp không truy được về chính sách hiện hành; **A2**, AI tách khỏi bước làm việc nên phải nhập lại chi tiết đơn. A2 cũng ảnh hưởng việc bàn giao hoàn tiền ở W3.

**Bằng chứng và framework.** Linh và Thu đo ngày 10/12/2026 (mẫu nhỏ, chưa chấm chéo): 4/20 nháp sai chính sách (E1), 3/10 điều khoản lệch hoặc thiếu (E2), 5/5 ticket phải nhập lại thông tin đơn (E3), 4/9 lý do sửa là thiếu chi tiết đơn (E4). Chuỗi kiểm soát tin cậy cho thấy thiếu lớp kiểm trước, trong và sau khi AI tạo nháp, nên thiết kế thêm bảng chính sách có mã, dẫn mã bắt buộc và QA. Mollick giữ quyền gửi ở agent và quyết định hoàn tiền ở tuyến 2.

**Can thiệp chính.**

1. **A1:** Người phụ trách chính sách lập bảng có mã điều khoản và ngày hiệu lực; Admin cấu hình GPT phải dẫn mã hoặc trả `KHÔNG ĐỦ CĂN CỨ`; agent kiểm 2 điểm. Xong khi 100% điều khoản W1/W2 có mã và 3 ca thử qua.
2. **A2:** Trưởng nhóm CSKH đặt macro 4 trường không chứa dữ liệu định danh và mẫu tóm tắt chuyển cấp. Xong khi agent pilot dùng được ở 3 ca thử.

**Vì sao Sửa.** Cách dùng hiện tại không có lớp nào chặn nháp dùng chính sách cũ, nên chưa thể *Tiếp tục* nguyên trạng. Chưa có bằng chứng về rủi ro không kiểm soát được, nên chưa *Dừng*. Chỉ chuyển sang **Tiếp tục** khi M4 = 0, M1 ≥ 95%, M5 ≥ 90% trong 2 tuần liền và M2 giảm ≥ 30% hoặc M3 giảm ≥ 15%. **Dừng** pilot nếu M1 < 80% ở mốc 60 ngày hoặc có ≥ 2 phản hồi sai gây thiệt hại tiền. Tốc độ tốt hơn (M3) không bù được M4 hoặc M1 không đạt.

**Việc tiếp theo.**

| Việc | Người | Hạn | Kiểm lại bằng |
|---|---|---|---|
| Xác minh ngày sửa bản tài liệu trong GPT và trên Drive (E2) | Thu | 16/12/2026 | Ghi hai ngày vào phiếu đo |
| Chấm chéo 5 ca E1 (Thu đã chấm lần đầu) | Linh | 19/12/2026 | [Phiếu đo](phieu-do-bang-chung.md); E1/E2 không lệch thì hạ A1 và chẩn đoán lại |
| Thu baseline M1–M5 trước khi đổi GPT | Linh cùng Trưởng nhóm CSKH | 26/12/2026 | Đủ cỡ mẫu ở dashboard mục 8 |
| Đánh giá mốc 30 ngày: mở pilot hay sửa nền | Linh, Thu | 11/01/2027 | Baseline, bảng chính sách và 3 ca thử |

**Sử dụng AI.** Claude Code soạn nháp mục 1, mục 8 của dashboard và memo này từ đề bài và phần chẩn đoán, thiết kế trong repo. Người học chọn dùng tình huống CSKH để hai phần khớp nhau. So với bản nháp đầu, nhóm giữ quyết định Sửa, năm chỉ số M1–M5 và các ngưỡng; sửa cách tính và cách lấy baseline của M4, M5, làm rõ luật Sửa (khi M2 hoặc M3 xấu hơn baseline, khi M1 dưới 95%) và đổi nhãn E1–E4 từ giả lập sang số đo ngày 10/12. Claude Code rà lại link nội bộ và đối chiếu ngưỡng giữa memo với dashboard; số E1–E4 do Linh và Thu xác nhận, AI không kiểm chứng được.
