# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| NV0 · gom đầu vào | Claude (Claude Code) đọc repo Lab Day13 và Day23, liệt kê số có thể dùng lại và những số còn thiếu (giá bán, CAC, tỷ lệ rời bỏ, tiền mặt) | Chọn làm trên trợ lý hoàn phí LogiX-VN của Day13 thay cho đề giả định | Mở các link ở sheet 0, cột E bằng cửa sổ ẩn danh; repo Day13, Day23 đều Public |
| Phần A · ba báo cáo | Claude lập ba báo cáo và viết câu 1 đến 4 và Bài 5 | Duyệt lại cách phân loại từng giao dịch ở G7:G17 | Mọi ô tự kiểm ở cột G báo Đạt; tổng lỗ 3 tháng −174 và dòng tiền kinh doanh −19 khớp với đề |
| NV1 · chi phí mỗi việc | Claude cộng lại `logix_runs.csv` (1.624 lần chạy, 3.554 token vào, 452 token ra) và đưa phút xem lại, phút làm lại [simulated] vào sheet 1 | Duyệt việc dùng giá Claude Haiku 4.5 ở sheet 9 (gần bằng giá giả định của Day13) | Cộng lại các cột của CSV bằng script; tiền token 206 đ/việc so với 204,7 đ ở bang_chi_phi.md của Day13, lệch do làm tròn giá |
| NV2, NV3 · giá, ba kịch bản | Claude đề xuất cách mô hình hoá dự án nội bộ (mỗi depot là một khách, 0,5 depot mới mỗi tháng) và các giả định giá, CAC, rời bỏ, ngân sách, mỗi số kèm lý do và cách đo | Duyệt các giả định có nhãn "Giả định" ở sheet 2, 3, 6 | Chạy `tom_tat.py`; kịch bản xấu đủ sốc (Đạt); giữ cảnh báo B19 và biên 49,1%, giải thích ở sheet 7 thay vì sửa số |
| NV4, NV5 · quyết định, slide | Claude viết bản nháp 5 câu ở sheet 7 và 3 slide từ số trong file | Đọc lại và sửa câu chữ theo ý mình | `kiem_nop_bai.py` đối chiếu số trên Slide 2 với file Excel |
