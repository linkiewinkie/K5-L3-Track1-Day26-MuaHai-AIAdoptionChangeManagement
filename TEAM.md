# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** HaiMua
- **Nhóm trưởng:** Nguyễn Xuân Khánh Linh

## Thành viên

| STT | Họ và tên | MSSV | GitHub | Vai trò | Phân công |
|---:|---|---|---|---|---|
| 1 | Nguyễn Xuân Khánh Linh | 2A202603801 | linkiewinkie | Nhóm trưởng · Điều phối · Đo lường và quyết định | Phạm vi và triệu chứng (P1, P2); Khối B, hai cấp chỉ số, luật Tiếp tục/Sửa/Dừng (D1–D3); memo (M1, M2); link trong README và nộp LMS |
| 2 | Đặng Minh Thu | 2A202604009 | minhthu27 | Workflow · Bằng chứng và QA | Quét năm vùng, nguyên nhân A1/A2, framework (C1–C3); Khối A, AS-IS/TO-BE, người–AI, kiểm soát và bàn giao, lộ trình 30–60–90 (T1–T3) |

## Lịch phối hợp · 120 phút

| Phút | Linh | Thu | Chốt chung |
|---|---|---|---|
| 0–12 | Viết phần Phạm vi | Ghi cách làm hiện tại và bằng chứng được phép dùng | Công cụ, người dùng, 2–4 workflow (`W#`), một triệu chứng |
| 12–40 | Định đơn vị quan sát, dữ liệu đo, baseline hoặc kế hoạch đo | Quét năm vùng, chọn nguyên nhân và framework | Mã `A1`, `A2` |
| 40–65 | Nháp chỉ số `M#` cho từng `A#` | AS-IS/TO-BE, kiểm soát, bàn giao, lộ trình | Người làm, AI hỗ trợ, người duyệt |
| 65–100 | Hoàn thiện Khối B và luật quyết định | Hoàn thiện Khối A; thử ca chuẩn, ca thiếu dữ liệu, ca AI trả sai | Mỗi `A#` nối ít nhất một `M#` |
| 100–120 | Viết memo, gắn link, nộp | Phản biện Khối B và memo, soát rubric | Cả hai giải thích được kết luận |

Hai người cùng sửa `report/dashboard-v2.md`: mỗi người chỉ sửa mục của mình, `git pull --rebase` trước khi push.

## INDIVIDUAL — Đóng góp của từng thành viên

Ghi việc thực tế đã làm, không chỉ chép lại phân công ban đầu.

### NguyenXuanKhanhLinh-2A202603801

- **Công việc đã làm:** _(điền sau khi làm)_
- **Minh chứng:** _(tệp, mục trong dashboard/memo hoặc commit)_
- **Điều đã học:** _(điền sau khi làm)_

### DangMinhThu-2A202604009

- **Công việc đã làm:** Mình quét năm vùng và chọn hai nguyên nhân gốc: A1 (nháp AI không truy được về chính sách hiện hành) và A2 (AI tách khỏi bước làm việc). Mình thiết kế bốn phép đo bằng chứng E1–E4, có người đo và hạn đo, lập phiếu đo và chạy thử luật xác nhận nguyên nhân trên số liệu giả lập (đã ghi rõ là chưa xác minh), nên A1/A2 vẫn là giả thuyết cho đến khi có số đo thật. Mình chọn Chuỗi kiểm soát tin cậy và Mollick, không chọn ADKAR vì chưa có dấu hiệu người dùng không muốn dùng. Mình viết Khối A; AS-IS/TO-BE cho W1–W3; phân công người–AI; kiểm soát ở ba thời điểm; tuyến bàn giao có hạn 4 giờ làm việc và đường lui khi GPT lỗi. Mình đi thử trên giấy ba ca (chuẩn, thiếu dữ liệu, AI sai nghe hợp lý), dựng lộ trình 30–60–90, đề xuất M1–M5 và soát rubric cho Khối B và memo.
- **Minh chứng:** [report/dashboard-v2.md](report/dashboard-v2.md): mục 2 (C1), 3 (C2), 4 (C3), 5 (Khối A), 6 (T1, T2), 7 (T3), 9 (phản biện và soát rubric); đề xuất chỉ số ở mục 8; [report/phieu-do-bang-chung.md](report/phieu-do-bang-chung.md) (phiếu đo E1–E4).
- **Điều đã học:** Agent có mở AI chưa có nghĩa là cách làm việc đã đổi. Cùng một triệu chứng "viết lại nháp" có thể do hai nguyên nhân khác nhau, nên phải thiết kế bằng chứng tách được chúng trước khi chọn can thiệp; nếu không, dễ rơi vào "đào tạo thêm". Mình cũng học được rằng ranh giới người–AI chỉ dùng được khi mỗi điểm bàn giao có người nhận, hạn phản hồi và đường lui. Khi chưa đo thì phải viết rõ "chưa đo" và kế hoạch đo thay vì điền số cho đẹp.
