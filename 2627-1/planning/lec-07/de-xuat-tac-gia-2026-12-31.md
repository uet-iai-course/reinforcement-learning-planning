# Đề xuất và câu hỏi cho tác giả: Bài 07 (Xấp xỉ hàm), dựng lại ngày 2026-12-31

Bài được làm theo quy trình NT-RL-17 (`../quy-trinh-dung-bai.md`) và yêu cầu chung của thầy ngày 2026-12-26/27. Vì chạy tự động, điều phối viên tự quyết mọi điểm. Mỗi mục dưới đây ghi phương án đã chọn và phương án thầy có thể muốn đổi.

## 1. Sản phẩm và commit

| Sản phẩm | Commit | Ghi chú |
|---|---|---|
| Dàn bài | 7ae6f9d | `outline.md`, bảng số hiệu cũ → mới ở mục 6 |
| Ghi chú | d3fa9cf, dd21883 | phần chính khoảng 13 600 từ, phần đọc thêm 1 200; 14 hình SVG. dd21883 sửa họ đa thức: bậc toàn phần ≤ 2, 15 tích, $d=3\cdot15+3=48$ |
| Bài tập | 87ff9ad | 07.7–07.15, từ Sutton–Barto 9.1, 10.1, 9.2, 9.3, 9.5, 9.6, 11.4, 10.2, 11.3 |
| Storyboard | 956e98f, lượt cuối | 72 trang (10/17/13/12/12/8); hai vòng chấm; đồng bộ với deck cuối ở G6 |
| Deck | 1516448, 295d350 | 72 trang, sáu mạch; trung vị mật độ 35; 36 trang có hình; khoảng 50 SVG mới hay sửa |
| Dẫn chiếu 07.k ở Bài 08, Bài 10 | 45bf4c8, 7504d19 | 39 dòng (Bài 08: 24 ghi chú, 10 deck; Bài 10: 5). Bài 09, 11–13 không có dẫn chiếu tới Bài 07 |

## 2. Điểm cuối cùng

### Storyboard

| Phần | Vòng 1 | Vòng 2 |
|---|---|---|
| Toàn bài | 7–8,5 | 8–8,5 |
| Mạch 1–5 | 7–8,5 | 8–8,5 |
| Mạch 6 | 7–8,5 | 7,5–8,5 |

Sau vòng 2, mạch 2, 3, 6 đứng điểm lần đầu. Vì ngân sách 12 giờ, điều phối viên sửa một lượt rồi sang dựng deck, không chấm storyboard vòng 3. Các vòng chấm deck đo lại đúng bảy tiêu chí ấy trên mặt trang thật.

### Deck

| Mạch | Vòng 1 | Vòng 2 | Vòng 3 | Vòng 4 |
|---|---|---|---|---|
| 1. Mở đầu | 7,5–8,5 | 8–8,5 | 8,5 | 8,5–9 |
| 2. Monte Carlo gradient | 7,5–8 | 8–8,5 | 8,5 | 8,5–9 |
| 3. TD(0) bán gradient | 7,5–8 | 8–8,5 | 8–9 | 8–9 |
| 4. Sarsa bán gradient | 7,5–8 | 8–8,5 | 8–8,5 | 8–8,5 |
| 5. Q-learning bán gradient, bộ ba bất ổn | 7,5–8,5 | 8–8,5 | 8,5–9 | 8,5–9 |
| 6. Tổng kết | 7,5–8,5 | 7,5–9 | 8–9 | 8,5–9 |

- **Dừng chấm:** cả sáu mạch đứng điểm lần đầu ở vòng 3 và lần hai ở vòng 4, nên việc chấm dừng theo quy trình §4. Không mạch nào đạt đủ 9 ở mọi tiêu chí.
- **Tiêu chí thấp nhất:** "Mạch dẫn dắt" ở mạch 3 và mạch 4 (8,0), "Trực quan hóa" ở mạch 3 (8,0).
- **Người chấm:** mọi vòng do Claude CLI chấm, vì Codex hết hạn mức. Báo cáo: `nhan-xet-claude-mach{1..6}-2026-12-31-vong{1..4}.md`.

Chiến lược đã thử:
- **Sau vòng 1 và 2:** hình thay chữ. Có bảy hình mới:
  - quỹ đạo $w$ của Monte Carlo gradient;
  - phần sai số được sửa ($\kappa$);
  - lực kéo về $w_{\mathrm{MC}}$;
  - dải lợi tức ở Mát;
  - dòng thời gian Sarsa tham lam;
  - parabol $\overline{\mathrm{VE}}$;
  - bản riêng của hình tham số dùng chung cho trang 1-08.
- **Sau vòng 3:** lấp đúng từng chỗ mà phần kể lại của người chấm ghi "không rút ra được từ trang chiếu", bằng một vế nghĩa, một đường tính hay một câu đối chiếu ở đúng chỗ. Vòng 4 chỉ tăng 0–0,2 điểm trung bình.

Mỗi lượt sửa đều qua kiểm độ chính xác. Tổng cộng có hai lỗi trung bình và 19 lỗi nhẹ, đều đã sửa. Các lỗi tiêu biểu:
- listing Sarsa ở 4-06 lệch Thuật toán 07.23;
- trường hợp Sarsa không nhất quán ở 5-04;
- số làm tròn nằm trong đẳng thức ở 2-07.

## 3. Điểm thầy có thể muốn quyết lại

1. **Hình parabol $\overline{\mathrm{VE}}$ ở trang Tổng kết (6-04).** Vòng 2 vẽ bằng số thật của xe đua: đáy 6,46, TD 6,55, tỉ số 76/75. Vòng 3 người chấm dẫn TB32 (Tổng kết phải định tính), nên hình được vẽ lại không số. Số thật còn ở mạch 3. Nếu thầy muốn giữ số ở Tổng kết, bản có số nằm trong lịch sử commit 1516448.
2. **Dùng lại hình ở mạch 1.** Trang 1-06 dùng hình $v$ so với $q$ của 4-01; trang 1-08 dùng bản riêng của hình tham số dùng chung (2-03). Điều phối viên giữ để hai mạch nối nhau. Nếu thầy muốn mỗi hình chỉ xuất hiện một lần, cần hai hình mở đầu khác.
3. **Trang 6-02 và 6-03 đổi nội dung** ở vòng 1: bảng phương pháp đứng trước bảng kết quả; mã trang giữ nguyên.
4. **NOTECOPY ở trang Nội dung (1-04).** Tên mạch 5 "Q-learning bán gradient và bộ ba bất ổn" trùng tiêu đề mục ghi chú. Điều phối viên giữ, như Bài 06, vì trang Nội dung phải khớp tên mạch.
5. **Đề xuất đổi cấu trúc không làm:**
   - tách 3-07 (toán tử Bellman chiếu) thành hai trang;
   - đưa 3-09 hay phần dựng hệ $\mathbf A w=\mathbf c$ của mạch 4 vào mạch Phụ lục.

   Deck đang đúng 72 trang. Nếu thầy đồng ý một mạch Phụ lục sau Tài liệu tham khảo, có thể đặt ở đó:
   - chứng minh dừng của TD(0);
   - phần dựng hàng nhanh của $\mathbf A$, $\mathbf c$ cho Sarsa ($-\tfrac{15}{128}$, $\tfrac{43}{128}$, $-\tfrac5{12}$).
6. **Nội dung người chấm cần nhưng ghi chú chưa có:**
   - số $-\tfrac73$ ở mạch 3;
   - phương sai lợi tức 3,9 và 28,9 ở mạch 2;
   - Samuel (cờ đam) như ví dụ TD ở 3-10;
   - Lunar Lander ở 2-02 và 2-06.

   Điều phối viên không thêm số chưa có trong ghi chú (NT3). Nếu thầy muốn, có thể bổ sung vào ghi chú trước.
7. **Ý "hành vi đổi theo $w$ thì có thể dao động" (mạch 4).** Trên xe đua, $\pi_{\mathrm{ch}}$ là ứng viên nhất quán duy nhất, nên không có lượt chạy lật chính sách để vẽ. Deck giữ ý này bằng một câu dẫn Gordon (1996), qua Sutton và Barto. Muốn có hình thì cần thêm một ví dụ tính tay thứ hai, trái TB25.
8. **Dẫn chiếu ở Bài 08 dòng 109:** bỏ "Ví dụ 07.1", vì ví dụ mới cho $1\,896$ ô (notebook Bài 07), còn câu của Bài 08 nói $1\,935$ ô (notebook Bài 05).
9. **Notebook (chưa sửa, vì có quy trình duyệt riêng):**
   - **Notebook Bài 07:** tên hàm `returns`, `mc_linear`, `td0_linear`, `train_linear`, trong khi ghi chú dùng `mc_gradient`, `td0_semi_gradient`. `x_sa(f, a)` mã hóa bốn khối; ghi chú dùng $e_a\otimes x(s)$. $\overline{\mathrm{VE}}$ có hệ số ½; $\Phi$ dùng cho thế năng; dẫn số mục ghi chú cũ.
   - **Notebook Bài 08**, các ô 64, 93, 94, 96:

     | Dẫn chiếu cũ | Số mới |
     |---|---|
     | Định nghĩa 07.38 | 07.29 |
     | Nhận xét 07.39 | 07.30 hoặc 07.25, tùy ý câu |

     Bảng chi tiết nằm trong review-log, dòng G6.

## 4. Đề xuất trình bày còn lại (từ báo cáo vòng 4, không làm vì đã dừng chấm)

- **Mạch 1:**
  - 1-05: nói thừa số nào của $3\cdot4^5\cdot3$ ứng với biến nào, và nối "ô" với "trạng thái hay cặp";
  - 1-06: ô $\hat q$ chưa có số;
  - 1-09: đường tính 154 hàm cos;
  - "Lunar Lander (tàu đáp)" ở lần đầu.
- **Mạch 2:**
  - 2-08: nhãn "6/8 bước, 2/8 bước", nối hộp $-24/17$ với gradient;
  - 2-11: cho $\kappa$ một nghĩa không vòng tròn, kèm vạch trần 1 trên hình;
  - 2-04, 2-12: đặt tên cho $h$.
- **Mạch 3:**
  - 3-03 sửa trước hết;
  - 3-07 tách hai trang (xem mục 3.5);
  - "Mạch dẫn dắt" và "Trực quan hóa" còn 8,0.
- **Mạch 4:**
  - 4-09: phần dựng $\mathbf A$, $\mathbf c$;
  - 4-07: lưới $2\times2$ các $\hat q$ ở lượt bấm 8;
  - 4-06: chú thích "như MC-GRADIENT";
  - 4-02: "Sarsa dạng bảng là trường hợp riêng với chỉ thị cặp".
- **Mạch 5:**
  - 5-04: cho thấy "gần hơn" đúng hướng;
  - 5-03: tô màu nhất quán và lý do phát lại được;
  - 5-05: gọi tên mảnh hai trạng thái và vẽ quá trình phân kỳ;
  - 5-06: "theo chính sách" là đánh giá chính sách nào.
- **Mạch 6:**
  - 6-04: câu trả lời khẳng định cho TD và cho điều khiển;
  - 6-01: nối ký hiệu với nhãn bảo đảm;
  - 6-03: nêu cơ chế phân kỳ, bỏ ký hiệu chưa định nghĩa.
