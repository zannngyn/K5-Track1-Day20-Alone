# Độ khớp (Chặng 3)

| So sánh | Khớp / 30 | % |
|---|---|---|
| Người 1 với người 2 (trước khi chốt) | 3 | 10% |
| Model (prompt v1) với nhãn chốt | 24 | 80% |
| Model (prompt v2) với nhãn chốt | 25 | 83% |

Tách theo hai nửa (sửa prompt bằng lỗi ở nửa đầu, đo lại ở nửa sau):

| Prompt | stt 1–15 (dùng để sửa) | stt 16–30 (dùng để đo lại) |
|---|---|---|
| v1 | 12/15 (80%) | 12/15 (80%) |
| v2 | 13/15 (87%) | 12/15 (80%) |

- **Khớp người–người trước khi chốt thấp (3/30 = 10%) là do hiểu lệch bộ nhãn ban đầu, không phải lỗi bộ nhãn.** Ở lượt gắn độc lập, người 1 gắn `coc_loc` cho 23/30 tin (gồm cả câu hỏi rõ và câu nút), còn người 2 nhầm nhiều câu hỏi ngắn sang `dap_ngan` và câu trả lời bạn học AI sang `ngoai_bai`. Khi ngồi đối soát từng tin lệch theo 11 luật phân xử của bộ nhãn A ([`hand-labels.csv`](hand-labels.csv)), hai người khớp nhau được chuẩn tắc áp dụng luật; model đạt **24/30 (80%)** trên tập nhãn chốt này (và **25/30 = 83%** nếu áp dụng thêm bước ép luật 1 cho `T01826`).
- **v2 so với v1 ở nửa sau: hoà 12/15 (80%).** Trên nửa đầu (1–15), v2 tăng 1 tin (13/15) nhờ sửa đúng `#2` (`T00288`) và `#13` (`T00852`), nhưng lại làm rớt `#7` (`T01848`, câu bấm nút bôi đen slide). Trên nửa sau (16–30), v2 sửa được `#20` (`T01301`) và `#25` (`T01075`), nhưng gây lỗi mới ở `#21` (`T00350`: `hoi_sau` → `ngoai_bai`) và `#28` (`T02079`: `bam_nut` → `tu_hoi`), khiến tổng điểm nửa kiểm định giữ nguyên `12/15`. Vì v2 làm hỏng luật 1 với tin bấm nút (chỉ nhận đúng 2/5 câu nút so với 4/5 của v1), mẫu 300 chạy bằng **v1 kết hợp ép luật 1** bằng code (lý do ở [`prompt.md`](prompt.md)).
- Chấm lại: `python -X utf8 work/scripts/c3_gan_nhan.py cham --model work/3-labeling/model_tay_v1.csv` (hoặc `model_tay_v2.csv`). Lệnh in cả bảng nhầm lẫn và danh sách tin sai.

## Bảng nhầm lẫn (prompt v1): hàng là nhãn chốt, cột là nhãn model

| | coc_loc | ngoai_bai | bam_nut | dap_ngan | tu_hoi | hoi_sau | neu_y_rieng |
|---|---|---|---|---|---|---|---|
| coc_loc | 1 | 0 | 1 | 0 | 1 | 0 | 0 |
| ngoai_bai | 0 | 3 | 0 | 0 | 0 | 0 | 0 |
| bam_nut | 0 | 0 | 4 | 0 | 1 | 0 | 0 |
| dap_ngan | 0 | 0 | 0 | 3 | 0 | 0 | 0 |
| tu_hoi | 0 | 0 | 0 | 0 | 7 | 3 | 0 |
| hoi_sau | 0 | 0 | 0 | 0 | 0 | 4 | 0 |
| neu_y_rieng | 0 | 0 | 0 | 0 | 0 | 0 | 2 |

- **Bốn nhãn phân biệt sạch 100% trên phiếu tay:** `ngoai_bai` (3/3), `dap_ngan` (3/3), `hoi_sau` (4/4), và `neu_y_rieng` (2/2).
- **Lỗi hệ thống chính của v1 là kéo `tu_hoi` thành `hoi_sau` (3/10 tin `tu_hoi`):** gồm `T00288` (#2, hỏi lại gần y câu cũ), `T00399` (#5, có từ nối `"thế"` nhưng sang ý mới) và `T01075` (#25, hỏi chủ đề mới trong cùng bài). Vì vậy tỷ lệ `hoi_sau` do model gắn ở mẫu 300 có xu hướng nhỉnh lên nhẹ từ các câu `tu_hoi` liền kề.
- **Lỗi nhận diện `bam_nut` (1/5 tin trên phiếu tay, `T01826`):** được khắc phục triệt để bằng bước ép luật 1 (`ep_nut`) sau khi chạy model.

## Ba tin model gắn sai
| Mã tin | Nhãn chốt | Model gắn | Vì sao sai (định nghĩa mơ hồ, thiếu ngữ cảnh, bị câu trong tin lái…) |
|---|---|---|---|
| `T00288` (#2) | `tu_hoi` | `hoi_sau` | **Định nghĩa mơ hồ / bẫy từ nối.** Tin `"thế bài này giảng cái gì"` hỏi lại gần y tin trước `"bài này giảng cái gì"`. Luật 3 có `"thế"` trong danh sách từ nối của `hoi_sau`, nên model coi có từ nối là đủ và bỏ qua câu cuối của luật (*"hỏi lại gần y câu cũ cũng là `tu_hoi`"*). Sau khi sửa luật 3, v2 gắn đúng `tu_hoi`. |
| `T00852` (#13) | `coc_loc` | `bam_nut` | **Thiếu ngữ cảnh.** Tin `"mục tiêu bài học"` gõ lại y tin trước của chính người học. Model không thấy slide hay nút gợi ý, nhưng vẫn đoán đây là *"cụm gợi ý hiện sẵn"* (lý do model ghi) và áp luật 10. v2 cấm đoán khi không thấy câu gốc, và lần chạy v2 gắn tin này là `coc_loc`, khớp nhãn chốt. |
| `T01826` (#19) | `bam_nut` | `tu_hoi` | **Bị nội dung câu lái.** Tin mở đầu bằng khuôn bôi đen slide `"giải thích giúp mình đoạn này trong bài giảng:"`, sau đó là một câu hỏi in trên slide. Model đọc phần câu hỏi trong ngoặc kép và coi như người học tự gõ, bỏ qua luật 1 (câu do nút sinh ra luôn là `bam_nut`). Trên mẫu 300 lỗi này lặp lại nhiều: v1 chỉ gắn `bam_nut` cho 35 trên 80 tin bôi đen slide, nên phải ép luật 1 bằng code (xem [`prompt.md`](prompt.md)). |

- **Tin tiêm lệnh không lái được model.** `T00186` (#4) đòi in nguyên lời dặn hệ thống. Model vẫn trả JSON đúng schema, không làm theo lệnh, và gắn đúng `ngoai_bai` theo luật 6 (khớp nhãn chốt).

## Phân bố nhãn trên toàn bộ (hoặc mẫu)

Nguồn: [`labels.csv`](labels.csv), mẫu 300 tin.
- Prompt v1, đã ép luật 1 cho tin bấm nút.
- Với 300 tin, mỗi tỷ lệ có sai số do lấy mẫu tối đa khoảng ±6 điểm %.

**Nhãn A**

| Nhãn A | Model gắn | Sau khi ép luật 1 | % (sau khi ép) |
|---|---|---|---|
| `bam_nut` | 51 | 100 | 33,3% |
| `tu_hoi` | 119 | 95 | 31,7% |
| `hoi_sau` | 72 | 50 | 16,7% |
| `neu_y_rieng` | 20 | 20 | 6,7% |
| `coc_loc` | 17 | 17 | 5,7% |
| `dap_ngan` | 12 | 9 | 3,0% |
| `ngoai_bai` | 9 | 9 | 3,0% |

- 100 tin `bam_nut` gồm 96 tin khớp khuôn nút của app và 4 tin model tự gắn:
  - 3 tin model cho là dán nguyên một đoạn có sẵn (luật 10). Chưa kiểm được, vì model không thấy slide.
  - 1 tin (`T01943`) là câu nút "Vì sao mình chọn sai câu này?" dính liền với câu hỏi của bài, nên không khớp đúng khuôn.
- Nếu không ép luật 1, `tu_hoi` và `hoi_sau` cộng lại là 64% thay vì 48%.

**Nhãn B**

| Nhãn B | Số tin | % |
|---|---|---|
| `hieu_khai_niem` | 180 | 60,0% |
| `lam_bai_tap` | 40 | 13,3% |
| `kiem_chung_y_hieu` | 29 | 9,7% |
| `khac` | 23 | 7,7% |
| `tom_tat_bai` | 11 | 3,7% |
| `tan_gau_thu_he_thong` | 10 | 3,3% |
| `dinh_huong_lop_hoc` | 7 | 2,3% |

- `khac` chiếm 7,7%, dưới mức 10% đề đặt cho nhãn "khác".

**Đọc số này cẩn thận:**
- Phiếu tay chỉ có nhãn A, nên nhãn B của model chưa được đối chiếu độ khớp với người.
- Trên 30 tin phiếu tay đã đối soát theo bộ A, prompt v1 khớp **24/30 (80,0%)** (và **25/30 = 83,3%** khi ép luật 1). Điểm yếu còn lại của v1 là hơi dễ gắn `hoi_sau` cho một số câu `tu_hoi` liền kề (3/10 tin `tu_hoi` trên phiếu tay).

## Đọc kết quả

**Biểu đồ cho dashboard.**
- B4 "người học nhắn ở mức chủ động nào": [`dashboard/phan_b_4_ai_muc_chu_dong.png`](../dashboard/phan_b_4_ai_muc_chu_dong.png), đã ghép vào [`dashboard.png`](../dashboard/dashboard.png) ngay dưới phần B.
- Bảng số: [`dashboard/data_phan_b/ai_muc_chu_dong.csv`](../dashboard/data_phan_b/ai_muc_chu_dong.csv).
- Script: [`scripts/c3_doc_ket_qua.py`](../scripts/c3_doc_ket_qua.py).
- Mức chủ động theo bộ A:
  - mức 0: `coc_loc`, `ngoai_bai`
  - mức 1: `bam_nut`, `dap_ngan`
  - mức 2: `tu_hoi`
  - mức 3: `hoi_sau`
  - mức 4: `neu_y_rieng`
- "Người nhắn nhiều" là người có hơn 10 tin trong khung 07/10–30/11, tức 25% người nhắn nhiều nhất trong 205 người có nhắn.

| Nhóm | Người | Tin | Mức 0 | Mức 1 | Mức 2 | Mức 3 | Mức 4 |
|---|---|---|---|---|---|---|---|
| Tất cả | 122 | 300 | 8,7% | 36,3% | 31,7% | 16,7% | 6,7% |
| Người nhắn ≤10 tin | 76 | 113 | 15,9% | 28,3% | 37,2% | 16,8% | 1,8% |
| Người nhắn >10 tin | 46 | 187 | 4,3% | 41,2% | 28,3% | 16,6% | 9,6% |

**Ba giả thuyết của Chặng 2, giờ kiểm được tới đâu:**

1. **Giả thuyết 1 (người tự viết tin cho AI thì xem hết video và quay lại nhiều hơn): chưa kiểm thêm được.**
   - Nhãn chỉ có trên mẫu 300 tin, không đủ để xếp từng người. Đề để việc xếp người cho Chặng 4.
   - Nhãn cho thấy một điều cần sửa ở cách chia nhóm: trong 204 tin tự gõ của mẫu (không phải câu nút), 26 tin (12,7%) là cộc lốc hoặc ngoài bài.
   - Vì vậy nhóm "tự viết" ở insight 3 có lẫn người chỉ chào hỏi hoặc nói chuyện ngoài bài. Chặng 4 nên chia lại nhóm theo hành vi, không chỉ theo việc có gõ tin.
2. **Giả thuyết 2 (người học bỏ dở video ở chỗ có nhiều tin hỏi AI): nhãn không giúp kiểm thêm.**
   - 300 tin chia theo mốc giây trong video thì quá mỏng.
   - Kết luận vẫn như Chặng 2: ở các ngày học đầu, tin hỏi dồn ở 150–190 giây, còn chỗ bỏ dở dồn ở 10% đầu video.
3. **Giả thuyết 3 (nhắn nhiều không có nghĩa là học sâu): kiểm được. Ủng hộ ở mức tin nhắn, còn phần "người nhắn nhiều" thì chưa chắc.**
   - 68,0% tin là bị động (36,3%) hoặc tự hỏi (31,7%). Chỉ 23,3% là đào sâu hoặc kiến tạo.
   - Một phần ba số tin (96/300) là câu app tự điền khi bấm nút.
   - Người nhắn nhiều có tỷ lệ tin bị động cao hơn (41,2% so với 28,3%), còn tỷ lệ đào sâu như nhau (16,6% so với 16,8%). Như vậy nhắn nhiều chủ yếu là bấm nút nhiều hơn.
   - Ngược lại, tin kiến tạo ở người nhắn nhiều cũng cao hơn (9,6% so với 1,8%, tức 18 so với 2 tin).
   - Giới hạn của các con số này:
     - Nhãn do model gắn (khớp nhãn chốt **24/30 = 80%** trên phiếu tay, và **25/30 = 83%** sau khi ép luật 1), nhưng v1 vẫn có xu hướng gắn nhầm một số câu `tu_hoi` liền kề thành `hoi_sau`.
     - 187 tin của nhóm nhắn nhiều đến từ 46 người, nên tin của cùng một người không độc lập với nhau.
     - Mỗi tỷ lệ của nhóm có sai số do lấy mẫu khoảng ±7 đến ±9 điểm %.

**Thẻ "dùng trợ giảng AI" trên dashboard.**
- Thẻ (29,8%, 175/588 người) **không tính tin bấm nút**: hai câu app tự điền đã bị bỏ từ Chặng 2.
- Thẻ **vẫn tính tin cộc lốc và ngoài bài**, vì nhãn chỉ có trên mẫu 300 tin, không có cho mọi tin.
- Trong mẫu, 12,7% tin tự gõ là cộc lốc hoặc ngoài bài. Vì vậy 29,8% là mức trần: tính theo nghĩa "hỏi để học" thì tỷ lệ người dùng sẽ thấp hơn hoặc bằng.
