# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất thử nghiệm nhỏ ChấmNhanh trong 3 tháng với tối đa 30 trung tâm, giá 3.900.000 đồng/tháng gồm 600 bài, vượt thì 5.500 đồng/bài, vì kịch bản cơ sở có NPV 24 tháng +3,51 tỷ đồng nhưng kịch bản xấu là −3,23 tỷ đồng.

- **Vì sao trung tâm chịu trả:** một bài chấm tay tốn 10 phút giáo viên, khoảng 20.000 đồng. So với 25 triệu đồng tiền giáo viên chấm bài mỗi tháng, trung tâm nhỏ trả 15,6%, trung tâm lớn trả 57,4%.
- **Vì sao chưa Làm ngay:** kịch bản xấu hết tiền ở tháng 17.
- **Sau 3 tháng, chỉ mở rộng nếu đủ cả ba:** ít nhất 20 trung tâm trả phí, doanh thu ròng từ 5,2 triệu đồng/trung tâm/tháng, rời bỏ không quá 4,5%/tháng.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% (sau khi chia đối tác 20%, tính trên doanh thu ròng) | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 tháng | Sheet 4, D12 |
| NPV 24 tháng | +3.513 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −3.234 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 17 | Sheet 5, D47 |

Mô hình AI đắt nhưng biên trước khi chia đối tác vẫn 75,1%: giá neo vào 20.000 đồng giờ công giáo viên, còn chi phí chỉ 1.619 đồng/bài. Nếu so với doanh thu trước khi chia, biên sau chia là 55,1% (Sheet 2, B32), trên mốc 50%. Mọi số đầu vào là giả định của Đề bài 2, chưa đo thật.

## Slide 3 · Rủi ro

**Biến nguy hiểm nhất là doanh thu bình quân mỗi trung tâm.** Giảm 20% thì NPV mất 2,91 tỷ, còn 0,61 tỷ đồng. Lý do: 25% trung tâm lớn mang về 55% doanh thu. Nếu họ bỏ đi và chỉ còn trung tâm nhỏ thì NPV là −58 triệu đồng.

**Luật xử lý**

- **NẾU** doanh thu ròng bình quân (đã trừ phần đối tác) dưới 3,95 triệu đồng/trung tâm/tháng
- **TRONG** 2 tháng liên tiếp trên ít nhất 20 trung tâm
- **THÌ** dừng ký trung tâm mới và làm lại hạn mức, phí vượt trong 2 tuần
- **KHÔNG THÌ** không giảm phí cố định 3,9 triệu và không hạ phí vượt dưới giá sàn 4.858 đồng/bài để giữ khách

**Các mức "nguy" khác:** biên lợi nhuận gộp dưới 44,7%, CAC trên 16,45 triệu đồng, chia đối tác trên 39,3%. Trưởng sản phẩm xem số bài của từng trung tâm lớn mỗi thứ Hai.

**Nếu tiền mặt xuống dưới 1,5 tỷ đồng** (kịch bản xấu: tháng 5): cắt chi phí cố định từ 160 xuống 120 triệu đồng/tháng, bớt 1 trong 5 vị trí và thu gọn văn phòng.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
