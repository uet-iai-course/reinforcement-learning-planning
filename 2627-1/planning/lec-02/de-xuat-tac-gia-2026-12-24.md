# Đề xuất cho tác giả: Bài 02 dựng lại (2026-12-24)

Lượt dựng lại Bài 02 chạy tự động hoàn toàn theo `planning/quy-trinh-dung-bai.md` (NT-RL-17). Tệp này gom bốn nhóm việc:
- các quyết định điều phối viên đã làm thay tác giả;
- các chỗ đã sửa ghi chú;
- các điểm chấm còn thiếu;
- các đề xuất chờ tác giả duyệt.

Chi tiết từng vòng nằm trong `review-log.md`.

## 1. Điểm chấm còn thiếu khi dừng

Người chấm độc lập là Claude CLI (Opus 5.5, effort high), chạy thay Codex vì Codex đã hết lượt. Một mạch đạt khi mọi tiêu chí bắt buộc ≥ 9. Mạch dừng khi đứng điểm lần thứ hai, sau một lần đổi chiến lược.

**Storyboard** (3 vòng): điểm tăng từ 7,0–8 lên 8,0–9. Phần toàn bài đứng điểm lần hai thì dừng, làm một lượt sửa gọn, rồi chuyển sang dựng deck.

**Deck:**

| Mạch | Vòng cuối | Điểm cuối | Tiêu chí còn dưới 9 | Chiến lược đã thử |
|---|---|---|---|---|
| 1. Mở đầu | 4 | 8,5–9 | Mạch dẫn dắt 8,5 (Trực quan hóa 8,5 được miễn ở mạch mở đầu) | bảng số và "Kết luận:" ở `1-05`; câu dẫn |
| 2. Mẫu chuyển và ranh giới | 5 | **9 (đạt, STOP: passed)** | không | dòng tích ⅛ riêng ở `2-04`; viết lại `2-05` (bộ đếm thuộc môi trường) |
| 3. Tính Markov và MDP hữu hạn | 3 | 8,0–9 | Mạch dẫn dắt 8,0 | tách `3-08` (dùng trang thứ 72); hình đối chứng `3-04` |
| 4. Lợi tức chiết khấu | 4 | 8,5–9 | Ý đồ, Hiểu trực quan, Mạch dẫn dắt, Liên kết 8,5 | hình, công thức có nhãn và "Kết luận:" ở `4-05` |
| 5. Chính sách và hàm giá trị | 3 | 8,5 | cả bảy tiêu chí 8,5 | hình có số ở `5-01` |
| 6. Thiết kế phần thưởng | 3 | 8,5–9 | Ý đồ, Hiểu trực quan, Mạch dẫn dắt, Trực quan hóa, Liên kết 8,5 | bảng có số ở `6-11` |
| 7. Tổng kết | 5 | 8,5–9 | Ý đồ, Mạch dẫn dắt, Liên kết, Cân bằng 8,5 | đổi thứ tự 7-01 → 7-03 → 7-02; câu nối "Từ bảng: …" |

Các điểm trừ còn lại có chung một mẫu, giống Bài 01: người chấm muốn mỗi lần chuyển trang có một câu lý do, và muốn có trang kiểm tra riêng cho từng khái niệm. Deck đã ở trần 72 trang, trung vị mật độ 30 và 29/65 trang trên 30 âm tiết, nên các đề xuất thêm trang hoặc thêm chữ đều bị bác.

## 2. Ghi chú bài giảng đã sửa (tác giả xem lại)

1. **Nguồn ví dụ xe đua** (commit `2b3f2ef`): ví dụ xe đua ba trạng thái trùng hoàn toàn với MDP xe đua trong bài giảng CS188 của UC Berkeley (Klein, Abbeel): cùng trạng thái, xác suất và phần thưởng. Người chấm deck vòng 2 phát hiện chỗ này. Theo GC25, ví dụ chép phải dẫn nguồn ngay trong thân bài.
   - Đã thêm vào tiêu đề Ví dụ 02.1: "(Xe đua ba trạng thái; Klein và Abbeel, CS188)".
   - Đã thêm một mục Tài liệu tham khảo.
   - Deck ghi nguồn dưới hình `1-06` và ở trang Tài liệu tham khảo.

## 3. Đề xuất chờ tác giả

1. **Mệnh đề 02.20 với $\gamma=1$.** Định hình theo thế năng được phát biểu cho $\gamma<1$. Lời giải Bài tập 02.21 (robot mê cung, $\gamma=1$) cần một ý gần với mệnh đề này. Deck (`6-13`) dùng lập luận trực tiếp thay cho mệnh đề: mọi đường thoát có lợi tức $1-\Phi(S_0)$ sau định hình. Đề xuất: mở rộng phát biểu của Mệnh đề 02.20 cho nhiệm vụ theo lượt với $\gamma=1$ (Ng và cộng sự 1999 có trường hợp này), hoặc giữ nguyên như hiện nay.
2. **"POMDP" và "minimax" trong danh sách giữ tiếng Anh của VP-RL-11.** Ghi chú dùng "POMDP" một lần, trong ngoặc, sau tên tiếng Việt; VP2 đã cho phép, nên chưa đổi quy định. Đề xuất thêm hai tên này vào danh sách giữ của VP-RL-11 (nguồn: outline mục 8, rủi ro 16).
3. **Phạm vi giả thiết "$\gamma<1$ hoặc lượt chắc chắn kết thúc".** Định nghĩa 02.14 ($v_\pi$) có cả hai nhánh. Mệnh đề 02.18 (cộng hằng số) và 02.20 (định hình) chỉ phát biểu cho $\gamma<1$. Ở bản 3, deck đã mở rộng giả thiết của 02.18 và 02.20, rồi đã thu về theo ghi chú. Đề xuất: tác giả cân nhắc mở rộng hai mệnh đề này để khớp với Định nghĩa 02.14.
4. **Ví dụ xe đạp đạp vòng tròn** (Ng và cộng sự 1999) được giữ ở mạch 6, dù vòng thưởng dương cũng dựng được trên xe đua. Câu hỏi `6-11` đã làm việc đó.

## 4. Bài khác

1. **Bài 03 còn các tham chiếu "02.k" cũ:** 50 chỗ, trong ghi chú và deck của Bài 03. Đánh số của Bài 02 đã đổi toàn bộ, gồm cả định nghĩa, mệnh đề và bài tập. Các tham chiếu này chưa được vá, vì Bài 03 sẽ được dựng lại ngay sau Bài 02; lượt dựng lại đó sẽ:
   - dẫn đúng số mới của Bài 02;
   - bỏ phần trùng với Bài 02 (MDP hữu hạn, lợi tức, $v_\pi$, $q_\pi$), vì Bài 02 nay đã định nghĩa các khái niệm này; Bài 03 chỉ nhắc lại rồi đi vào phương trình Bellman.
2. **Ba mục của Bài 01 về Bài 02** (đề xuất Bài 01, mục 4) đã giải quyết trong bản dựng lại:
   - "thua nhận −1": deck cũ đã thay toàn bộ;
   - "luật phần thưởng thuộc môi trường": mạch 2 có trang Ranh giới tác tử–môi trường;
   - "quỹ đạo": Bài 02 tự định nghĩa quỹ đạo.

## 5. Công cụ

- `deck_lint.py` chưa biết trần 40 của trang "Ý tưởng chứng minh" khi trang có hình, nên vẫn báo FIG30 ở `L02-3-04` (40/40). Đề xuất như ở Bài 01: thêm nhóm trần theo tiêu đề vào `deck_lint.py`.
- `NOTECOPY` ở `L02-1-04` (ba mục): tên mạch trên trang "Nội dung" trùng với tiêu đề mục của ghi chú. Đây là chủ ý.

## 6. Quyết định của điều phối viên (đã ghi vào `tools/courses/rl-plan/luat-co-dinh.md`)

- Một mệnh đề có nhiều câu (a), (b) tính là một phần tử mới.
- Bài khái niệm không có thuật toán dùng bảng tổng kết ba cột; giới hạn ghi ở trang trả lời câu hỏi trung tâm.
- Trang "So sánh …" hoặc "Tổng kết: …" có hình vẫn dùng trần 60.
- Được nêu giới hạn cụ thể của công cụ vừa học, nhưng không nêu tên hay số hiệu bài sau. Liên kết sang bài sau chỉ nằm ở trang Tài liệu tham khảo (NT9).
- Phản ví dụ dựng trên chính ví dụ chung tính là một lần dùng lại ví dụ đó (TB25).
- Phần thưởng luôn tô màu `\tA` trên mọi hình.
- Không có hệ thức một bước ở bất cứ đâu trong Bài 02. Hệ thức truy hồi của lợi tức $G_t=R_{t+1}+\gamma G_{t+1}$ (Mệnh đề 02.10) thì được dùng.
