# Đề xuất và câu hỏi cho tác giả: Bài 06 (Điều khiển phi mô hình), dựng lại ngày 2026-12-30/31

Bài được làm theo quy trình NT-RL-17 (`../quy-trinh-dung-bai.md`) và yêu cầu chung của thầy ngày 2026-12-26/27. Vì chạy tự động, điều phối viên tự quyết mọi điểm; mỗi mục dưới đây ghi phương án đã chọn và phương án thầy có thể muốn đổi.

## 1. Sản phẩm và commit

| Sản phẩm | Commit | Ghi chú |
|---|---|---|
| Dàn bài | 5644d58 | `outline.md`, bảng số hiệu cũ → mới ở mục 6 |
| Ghi chú | 07da43e, 9551930 | 13 258 từ phần chính; 17 hình SVG; Định lý 06.18 (Sarsa), 06.24 (Q-learning) |
| Bài tập | 333a5e2, 8ccd07e | 06.7–06.13, từ Sutton–Barto 5.3, 5.4, 6.8–6.12; ba bài trỏ tới trang chiếu trùng đề |
| Storyboard | 4b3ca7c | 72 trang (11/22/13/18/8); ba vòng chấm |
| Deck | 92d36a1, e62db46, lượt sửa cuối | 72 trang, năm mạch; trung vị mật độ 35; khoảng 36 hình SVG |
| Dẫn chiếu 06.k ở Bài 07–11 | d4119b2, bcd7064, afb7538, 5ceeba2, 1fede47 | 58 dòng và ba chỗ "Bài 06, Mục k" ở deck 07; bảng chi tiết trong review-log |

## 2. Điểm cuối cùng

### Storyboard

| Vòng | Điểm |
|---|---|
| 1 | 7–8,5 |
| 2 | 7,5–8,5 |
| 3 | 8–9 |

Sau vòng 3 cả sáu phần đứng điểm. Điều phối viên sửa gọn một lượt rồi dừng chấm storyboard. Lý do: các vòng chấm deck đo lại đúng bảy tiêu chí ấy trên mặt trang thật.

### Deck

| Mạch | Vòng 1 | Vòng 2 | Vòng 3 | Vòng 4 |
|---|---|---|---|---|
| 1. Mở đầu | 7,5–8,5 | 8,5 | 8,5–9 | 8,5 |
| 2. Monte Carlo với ε-tham lam | 7,5–8 | 7,5–8,5 | 8–8,5 | — |
| 3. Sarsa | 8–8,5 | 8–8,5 | 8,5 | — |
| 4. Q-learning | 7,5–8,5 | 8–8,5 | 8–9 | 8,5–9 |
| 5. Tổng kết | 7,5–8,5 | 8–8,5 | 8–8,5 | — |

Mạch 2, 3, 5 đứng điểm lần hai ở vòng 3; mạch 1, 4 đứng điểm lần hai ở vòng 4. Theo quy trình §4, việc chấm dừng ở đó. Không mạch nào đạt đủ 9 ở mọi tiêu chí.

Chiến lược đã thử:
- **Sau vòng 2:** hình thay chữ cho các trang quá trình, so sánh và kết quả. Bốn hình mới: lịch ε, chính sách ε-mềm tốt nhất, chuỗi hội tụ Sarsa, tâm lùi sau lượt 2.
- **Sau vòng 3:** lấp đúng từng chỗ người chấm ghi "không rút ra được từ trang chiếu" trong phần kể lại, bằng một vế nghĩa, một đường tính hay một câu đối chiếu ở đúng chỗ.

Các vòng do Claude CLI chấm, vì Codex hết hạn mức; mạch 5 vòng 3 và mạch 1, 4 vòng 4 do Codex chấm. Báo cáo: `nhan-xet-{codex,claude}-mach{1..5}-2026-12-3{0,1}-vong{1..4}.md`.

## 3. Điểm thầy có thể muốn quyết lại

1. **TB11 với số thuần.**
   - Quyết định: điều phối viên đọc "≤ 4 ký hiệu nội dòng" là không tính các phân số thuần số (ví dụ $\tfrac{34}{19}$), và đặt số của ví dụ vào ô bảng khi bố cục cho phép.
   - Nếu thầy muốn tính cả số thuần, khoảng 10 trang ví dụ phải tách.
2. **Câu (d) của bài tập tổng hợp ở mạch 4** (Bài tập 06.6 của ghi chú, trang 4-15…4-17).
   - Người chấm cho rằng câu (d) lặp đáp án đã có ở trang 4-10. Biên tập viên đề xuất đổi (d) thành câu chứng minh "$\tfrac{32}{17} > \tfrac{34}{19}$; bằng nhau khi hai hành vi cùng tâm".
   - Điều phối viên giữ nguyên câu (d) để trang trùng ghi chú. Nếu thầy đồng ý đổi, phải sửa cả ghi chú.
3. **Bài tập 06.6 của ghi chú (9551930).**
   - (a) nay cho sẵn $q = (\tfrac{33}{17};\tfrac{30}{17};\tfrac{13}{17};-10)$ của Ví dụ 06.12 ngay trong đề.
   - (c) hỏi giả thiết nào của Định lý 06.24 thỏa.
4. **Ký hiệu chính sách hành vi.** Ghi chú Bài 06 mới viết $b$; ghi chú và deck Bài 07–08 vẫn viết $\pi_b$. Khi đồng bộ dẫn chiếu, điều phối viên không đổi ký hiệu của Bài 07–08; nên đổi khi dựng lại hai bài đó.
5. **Hai dẫn chiếu mới ở Bài 07–08.**
   - Bài 07 dòng 1105 nay trỏ "Nhận xét 06.3, Định nghĩa 06.4", vì nội dung câu đã chuyển sang Nhận xét 06.3.
   - Bài 08 thêm Nhận xét 06.26 ("cực đại là kỳ vọng theo chính sách đích").
6. **Notebook thực hành Bài 06.**
   - Các dẫn chiếu "ghi chú Bài 06, mục 2/4/5/6" trong ô Markdown theo mục cũ. Ghi chú mới có Sarsa ở mục 3, Q-learning ở mục 4, GLIE ở mục 2–3.
   - Notebook cũng không có ô điều khiển Monte Carlo, trong khi mạch 2 dạy thuật toán này.
   - Điều phối viên không sửa notebook, vì notebook có quy trình duyệt riêng. Đề xuất: sửa số mục, có thể thêm một ô MC.
7. **Hình lưới gió trong `exercises.md`** dùng đường dẫn `./img/…`, để tránh quy tắc bề rộng tối thiểu 900 px của trình xem áp vào hình. Có thể sửa ở `material-viewer-course.css` cho mọi bài.
8. **Hình ứng dụng ở trang 1-10** có thêm cột "trạng thái · hành động · thưởng" cho bốn hệ. Nội dung lấy từ Sutton–Barto §16.4, §16.5, §16.8, các mục đã dẫn trong ghi chú. Ghi chú chưa viết các thành phần này.
9. **Ba trang trần 50** ("Hội tụ:", "Ý tưởng chứng minh:"): 2-08 (42), 4-09 (49), 2-18. Chúng vượt trần 40 của trang nội dung thường, theo quy tắc nới của học phần.

## 4. Đề xuất trình bày còn lại (từ báo cáo vòng cuối, không làm vì đã dừng chấm)

- **Mạch 1:**
  - trang 1-05 chưa tự nói đích tối ưu;
  - hình cuối 1-07 chưa thể hiện cả hai bộ xác suất cùng lúc;
  - bước học xuyên hai lượt ở 1-07 chưa có dòng xác nhận.
- **Mạch 2:**
  - "4/ε" và giá trị "2" ở 2-03 chưa giải nghĩa;
  - mối nối SINH-LƯỢT – CHỌN-ε-THAM-LAM ở listing 2-12;
  - 2-03 và 2-08 vẫn chỉ là chữ.
- **Mạch 3:**
  - Robbins–Monro vẫn đến sau listing;
  - 3-10 so sánh bằng bảng chữ;
  - bước chọn ε-tham lam chưa gắn với cải thiện trong lớp ε-mềm.
- **Mạch 4:**
  - quy trình ở điểm cắt (4-08) chưa có hình;
  - cầu nối từ tính co tới cập nhật từng ô có nhiễu;
  - lập luận độ phủ ở 4-17.
- **Mạch 5:**
  - 5-01 còn dựa vào mạch trước cho thời điểm cập nhật;
  - 5-04 chưa giải thích trực giác về rủi ro thăm dò.
