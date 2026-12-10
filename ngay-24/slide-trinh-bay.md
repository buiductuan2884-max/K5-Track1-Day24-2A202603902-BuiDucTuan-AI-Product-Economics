# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất thử nghiệm nhỏ: giữ trợ lý hoàn phí ở 6 depot đang chạy thử thêm 3 tháng (đến 31/03/2027), giá nội bộ 7.200 đ mỗi yêu cầu, vì kịch bản cơ sở có NPV +291 triệu nhưng kịch bản xấu NPV −851 triệu và hết tiền ở tháng 18.

- Giá 7.200 đ = 60% của 12.000 đ nhân viên tự làm một yêu cầu. Không nâng lên giá sàn 11.003 đ, vì khi đó depot tự làm còn rẻ hơn.
- Điều kiện mở cả 12 depot: chi phí mỗi việc ≤ 2.880 đ (biên gộp 60%) trong 4 tuần liền. Hiện tại là 3.668 đ, trong đó riêng làm lại khi trợ lý sai đã là 1.887 đ.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 3.668 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 49,1% | Sheet 4, C7 |
| LTV ÷ CAC | 66,8 | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 10,7 | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 0,75 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 2,9 | Sheet 4, D12 |
| NPV 24 tháng | 291,1 triệu đ | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −850,8 triệu đ | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 18 | Sheet 5, D47 |

LTV tính trên lợi nhuận gộp: 13,35 triệu đ mỗi depot mỗi tháng ở kịch bản cơ sở, 5,14 triệu ở kịch bản xấu. Mỗi depot thu được nhiều tiền hơn số đã bỏ ra để mở nó. Cái khó là chi phí cố định 40 triệu mỗi tháng: phải có đủ depot dùng thật mới bù được.

## Slide 3 · Rủi ro

- Biến nguy hiểm nhất là doanh thu bình quân mỗi depot. Giảm 20% thì NPV từ +291 xuống −288 triệu. 55,6% doanh thu đến từ 3 đến 4 depot lớn; nếu các depot lớn bỏ thì NPV còn −227 triệu.
- Luật xử lý: NẾU doanh thu nội bộ bình quân dưới 24,5 triệu đ/depot/tháng TRONG 4 tuần liên tiếp, trên ít nhất 3 depot đang dùng, THÌ dừng mở depot mới và gặp trưởng các depot đó ngay trong tuần để tìm lý do họ tắt trợ lý; KHÔNG THÌ không hạ giá 7.200 đ để kéo depot quay lại.
- Mức cảnh báo, trưởng nhóm CSKH xem hằng tuần: doanh thu bình quân 24.477.423 đ/depot (nguy), biên gộp 39,0% (nguy), chi phí cố định tối đa 54,1 triệu đ/tháng (đáng lo).

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->

Bộ 3 slide: [PDF](https://github.com/buiductuan2884-max/K5-Track1-Day24-2A202603902-BuiDucTuan-AI-Product-Economics/blob/main/ngay-24/slide-trinh-bay.pdf) · [PowerPoint](https://github.com/buiductuan2884-max/K5-Track1-Day24-2A202603902-BuiDucTuan-AI-Product-Economics/blob/main/ngay-24/slide-trinh-bay.pptx)
