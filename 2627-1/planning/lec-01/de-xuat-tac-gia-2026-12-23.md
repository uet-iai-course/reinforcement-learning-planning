# Đề xuất cho tác giả: Bài 01 dựng lại (2026-12-23)

Lượt dựng lại Bài 01 chạy tự động hoàn toàn theo `planning/quy-trinh-dung-bai.md` (NT-RL-17; nhật ký yêu cầu thay đổi hàng 70–71). Tệp này gom các quyết định điều phối viên đã làm thay tác giả, các chỗ sửa ghi chú theo NT3, các điểm chấm còn thiếu và các đề xuất chờ tác giả duyệt. Chi tiết từng vòng: `review-log.md`.

## 1. Điểm chấm còn thiếu khi dừng

Người chấm độc lập: Claude CLI (Opus 5.5, effort high) thay Codex hết lượt. Đạt khi mọi tiêu chí bắt buộc ≥ 9. Mạch dừng khi đứng điểm lần thứ hai (sau một lần đổi chiến lược).

| Mạch | Vòng cuối | Điểm cuối | Tiêu chí còn dưới 9 | Chiến lược đã thử |
|---|---|---|---|---|
| 1. Mở đầu | 4 | 8,5–9 | Ý đồ 8,5; Mạch dẫn dắt 8,5 (bắt buộc với mạch mở đầu) | viết lại trang mở và câu dẫn (1-05, 1-06, "Vấn đề trung tâm") |
| 2. Tác tử, môi trường và tín hiệu học | 3 | 8,0–8,5 | Mạch dẫn dắt 8,0; các tiêu chí khác 8,5 | bảng thời gian thay chữ (2-03), câu nối, định nghĩa trạng thái theo ghi chú; dời 2-04 về cuối mạch |
| 3. Phần thưởng và lợi tức | 3 | 8,5–9 | Mạch dẫn dắt, Trực quan hóa, Liên kết, Từ lý thuyết 8,5 | viết lại câu dẫn; đổi chỗ 3-05/3-06 |
| 4. Chính sách, hàm giá trị và mô hình | 3 | 8,5 | cả bảy tiêu chí 8,5 | hình thay chữ ở 4-04, 4-07, 4-08; trật tự vấn đề → trực giác → định nghĩa ở 4-09 |
| 5. Học giá trị thế cờ bằng sai phân thời gian | 3 | 8,0–8,5 | Mạch dẫn dắt 8,0; Cân bằng 8,0 | hình thay chữ (cập nhật ván 1, điểm dừng), câu dẫn |
| 6. Thăm dò bằng nước ε-tham lam | 3 | 8,5–9 | Hiểu trực quan, Mạch dẫn dắt, Trực quan hóa, Cân bằng, Từ lý thuyết 8,5 | bảng ở 6-02, nhãn bỏ cập nhật ở 6-04, nghĩa của bước học ở 6-07 |
| 7. Tổng kết | 3 | 8,5–9 | Ý đồ, Mạch dẫn dắt, Bảng phương pháp và giới hạn 8,5 | đổi thứ tự 7-01 → 7-03 → 7-02; câu dẫn giữa các trang tổng kết |

Mẫu chung của các điểm trừ còn lại: người chấm muốn mỗi chuyển trang có một câu lý do trên mặt trang, và muốn thêm trang kiểm tra cho nửa sau của mạch 2, 3. Deck đang ở trần 72 trang và trần mật độ, nên các đề xuất thêm trang hay thêm chữ đã bị bác bỏ. Nếu tác giả nới trần trang (ví dụ 76) cho bài khái niệm, mạch 2, 3, 5 có chỗ cho một trang "Câu hỏi:" riêng.

## 2. Ghi chú bài giảng sửa theo NT3 (tự động; tác giả xem lại)

1. **§5.4, thêm một đoạn 88 từ** (commit c7c13c4): điểm dừng của phép cập nhật (mục tiêu trung bình bằng $V(\tilde s)$), độ chệch (mục tiêu là ước lượng, có thể còn $0{,}5$ khởi tạo), phương sai (sau ván thua $V(\tilde s_1)=0{,}25$, trong khi xác suất thắng sau nước 1 là $\tfrac23$). Trước: §5.4 chỉ có các gạch đầu dòng chi phí, hội tụ. Lý do: trang `L01-5-08` của deck cần ba ý này (NT3).

## 3. Đề xuất sửa ghi chú, chờ tác giả

1. **Ký hiệu kỳ vọng ở mục Kiến thức tiên quyết** dùng $X$, trùng tên người chơi X. Deck dùng $W$ (điều kiện theo $Z$). Đề xuất đổi ghi chú sang $W$, $Z$.
2. **$O_t$ (quan sát) và người chơi O** dùng cùng chữ. Deck tránh đặt "O" trần cạnh $O_t$ trên một trang. Đề xuất cân nhắc gọi người chơi là "đối thủ" ở các chỗ có $O_t$, hoặc giữ nguyên.
3. **$\tilde s_{\text{đầu}}$ → $\tilde s_0$** trong ghi chú (gọn, khớp chỉ số thời gian).
4. **Ba đề nghị 2026-11-13 đã áp trong bản dựng lại** (outline mục 8, mục 10): định nghĩa cây trò chơi; Nhận xét 01.22 cũ sửa "hoặc khi mọi lượt kết thúc"; bỏ câu "$w$ xảy ra được với xác suất dương" ở bài tập 01.15 cũ.
5. **"minimax"** thêm vào danh sách giữ tiếng Anh của VP-RL-11 (outline mục 8, mục 14).

## 4. Bài khác

1. **Deck Bài 02, ghi chú diễn giả** (gần dòng 145) vẫn viết "thua nhận $-1$", trong khi Bài 01 dùng $(1,0,0)$; chỗ dẫn đã trỏ sang Ví dụ 01.8 (đổi mã hóa). Đề xuất sửa câu ở lượt dựng lại Bài 02.
2. **Bài 02 dẫn ý "luật phần thưởng thuộc môi trường"** (bài tập 02 dòng 64, ghi chú 02 dòng 106); Bài 01 mới không còn câu nói rõ ý này. Đề xuất: Bài 02 tự phát biểu ý này khi dựng lại.
3. **"quỹ đạo"** ở ghi chú Bài 02 (dòng 268) dẫn Định nghĩa 01.7, mà định nghĩa này không dùng từ đó (bản cũ cũng vậy).

## 5. Quyết định cấu trúc và luật điều phối viên đã chốt (đã ghi vào `tools/courses/rl-plan/luat-co-dinh.md`)

- Bài 01–03 là bài khái niệm: thuật toán chính đi vòng rút gọn có trang "Cài đặt"; mạch khái niệm (phân tích một bước) không đòi vòng thuật toán.
- Trang "Mục tiêu", "Nội dung" miễn trần 4 mục; trang "Hội tụ: …"/"Ý tưởng chứng minh: …" trần 50 (40 khi có hình); `deck_lint.py` chưa biết trần này nên báo SYLL40 ở `L01-6-07` (45/50). **Đề xuất công cụ:** thêm nhóm trần 50 vào `deck_lint.py` theo tiêu đề.
- Ví dụ phụ robot dãy bốn ô được giữ như hình kết quả (trạng thái khác quan sát).
- Hình neo thu nhỏ trên trang tiêu đề mạch bị bỏ (rl-plan/CLAUDE.md và NT-RL-18).
- `NOTECOPY` ở `L01-1-03`, `L01-1-04`: mục tiêu và tên mạch trùng tiêu đề trong ghi chú, là chủ ý.

## 6. Hạ tầng

- Máy chỉ có hai suất `claude -p`, dùng chung với phiên ds-foundation (phiên đó chạy tới ba lượt cùng lúc); lượt chấm của Bài 01 nhiều lần phải chờ. Điều phối viên chạy một số đợt với MAXJ=3–4, vẫn giữ ngưỡng bộ nhớ 3 GiB (bộ nhớ khả dụng luôn ≈ 12 GiB).
