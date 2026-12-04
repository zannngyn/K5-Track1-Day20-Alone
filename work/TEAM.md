# Nhóm alone

| | Họ tên | GitHub |
|---|---|---|
| Người 1 | Nguyễn Thế Văn | [zannngyn](https://github.com/zannngyn) |
| Người 2 | Bảo | — |

## Phạm vi công việc theo 4 chặng

| Phần | Người thực hiện | Soát chéo |
|---|---|---|
| Chặng 1 · Hiểu sản phẩm | Nguyễn Thế Văn & Bảo | Soát chéo |
| Chặng 2 · Bộ metric & Ngã rẽ | Nguyễn Thế Văn & Bảo | Soát chéo |
| Chặng 2 · Dashboard (Phần A & B) | Nguyễn Thế Văn & Bảo | Soát chéo |
| Chặng 3 · Gắn tay 30 tin & Bộ nhãn B | Nguyễn Thế Văn & Bảo | Chốt nhãn cùng nhau |
| Chặng 4 · Phân nhóm, pro user & Trả lời sếp | Nguyễn Thế Văn & Bảo | Soát chéo |

Hai người đều nắm và bảo vệ được mọi phần.

## Chi tiết từng chặng

### Chặng 1 · Hiểu sản phẩm (~30')
* Dùng thử 6 bước trên Preclass, chụp màn hình câu hỏi Snoop và câu trả lời, tự đánh giá mức độ giúp hiểu bài.
* Lập **Bản đồ dấu vết** nối từng thao tác với file, sự kiện, cột trong `data/`, chỉ ra chỗ dấu vết có thể nói sai (`video_ended` do tua cuối, câu nút cùng `kieu = question`).
* Viết **Core Action Card** cho cả sản phẩm và 3 tính năng (Xem video, Trợ giảng AI, Sổ hiểu bài).
* Chạy [`scripts/c1_nhip.py`](scripts/c1_nhip.py) và thống kê trên `02_app_sessions.csv`, `04_video_events.csv` để rút ra **kết luận nhịp** theo tuần/đợt buổi học.

### Chặng 2 · Đo và dựng dashboard (~75')
* **Bước 1:** Xây dựng bộ 8 metric (North Star, Activation, Retention đủ 6 thành phần, Engagement 3 tính năng, Chỉ số canh chừng) và 3 giả thuyết cần kiểm chứng.
* **Bước 2–3:** Chạy [`scripts/c2_loc_nga_re.py`](scripts/c2_loc_nga_re.py) lọc 79 tài khoản test/UAT/nội bộ (`2.115 → 2.036`, còn **588** người hoạt động trong `07/10–30/11`), lưu tập sạch vào [`clean/hoc_vien.csv`](clean/hoc_vien.csv); tính cả hai phương án cho 5 ngã rẽ N1–N5.
* **Bước 4–5:** Kiểm tay 10 cặp `người × video` (`Khớp 8/10`), đối chiếu kết quả với AI độc lập, xuất bảng tổng hợp và dựng phần A + B của [`dashboard/dashboard.png`](dashboard/dashboard.png).

### Chặng 3 · Gắn nhãn log chat (~45')
* Gắn tay phiếu 30 tin (`data/hand_label_sheet.csv`) và đối soát `nhan_chot` chặt chẽ theo 11 luật bộ A (`work/3-labeling/hand-labels.csv`).
* Rút mẫu ngẫu nhiên 50 tin (`random_state = 42`) xây dựng 7 nhãn bộ B kèm 4 luật phân xử trong [`3-labeling/codebook-B.md`](3-labeling/codebook-B.md).
* Chạy model `gpt-5.4-mini-2026-03-17` với [`prompt_v1.txt`](3-labeling/prompt_v1.txt) và [`prompt_v2.txt`](3-labeling/prompt_v2.txt) trên phiếu 30 tin, chọn `v1 + ép luật 1` (đạt **24/30 = 80%**, **25/30 = 83%** sau ép luật 1) để gắn mẫu 300 tin (`labels.csv`), vẽ B4 bằng [`scripts/c3_doc_ket_qua.py`](scripts/c3_doc_ket_qua.py).

### Chặng 4 · Phân nhóm, pro user, trả lời sếp (~30')
* Chạy [`scripts/c4_phan_nhom.py`](scripts/c4_phan_nhom.py) chia 588 người thành 3 nhóm (`Ghé qua`, `Học đều`, `Học chủ động`), xuất phần C của dashboard và chọn 4 pro user.
* Đọc log của 4 pro user, tự chấm tay 20 câu trả lời của AI (5 câu/người), rút ra 2 insight có mã tin dẫn chứng, đề xuất sản phẩm, sự kiện còn thiếu và viết mục **Trả lời sếp** ở cuối [`4-segments.md`](4-segments.md).
