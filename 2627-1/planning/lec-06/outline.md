# Dàn ý Bài 06: Điều khiển phi mô hình (dựng lại theo NT-RL-14, GC-RL-20, GC-RL-23, NT-RL-18–20)

Bản kế hoạch G1 của lượt dựng lại 2026-12-30 (`planning/quy-trinh-dung-bai.md` mục 3, dòng G1). Bản này thay dàn ý cũ (deck 76 trang theo quy tắc cũ, ví dụ dãy năm ô A–E với $\gamma=1$, bước học $0{,}8$); bản cũ còn trong lịch sử git. Ba tệp `analysis.md`, `storyboard.md`, `revision-plan-2026-10-12.md` là kế hoạch của bản cũ, không dùng làm đặc tả.

**Căn cứ.**
- Quy định: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL-1–23, NT-RL-8, NT-RL-13–20, TB1–TB33, VP-RL-3, VP-RL-11, BT-RL-1) và `tools/courses/rl-plan/luat-co-dinh.md`. Yêu cầu chung của tác giả 2026-12-26/27 (`scratchpad/brief-chung.md`): bìa không có luận điểm; dòng từ khóa mạch là kiến thức thu được; khái niệm mới theo khung GC-RL-23/NT-RL-19; trường hợp riêng nói rõ là trường hợp riêng; câu đủ nghĩa (NT-RL-20); không mã nội bộ trên mặt trang; trần mật độ nới (trang có hình 40, trang so sánh và tổng kết 80, trung vị ≤ 35).
- Trình tự: `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 4, hàng 06 (bài toán: tìm $\pi_*$ khi không biết mô hình; tính chất: cần $q$ thay $v$, cải thiện ε-tham lam → điều khiển Monte Carlo; cải tiến: Sarsa, Q-learning khác chính sách; §5 cũ "Điều kiện hội tụ" chuyển vào bước đánh giá của từng thuật toán; §6 Đọc thêm giữ). Hàng 07: xấp xỉ hàm thuộc Bài 07; DQN kép thuộc Bài 09.
- Báo cáo phân tích nguồn G1b `scratchpad/lec06/phan-tich-nguon.md` (song song; số trang và nguồn ứng dụng đánh dấu "(G1b)" là phần vai b kiểm lại).
- Deck nguồn `RL-hk2-2025-2026/lecture-06-model-free-control.pdf` (30 trang); Sutton và Barto (2018), tệp `/data/tqlong/qa/sources/sutton-barto-rl2020/original.pdf`, trang in = trang PDF − 22: §5.2 (tr. in 96–97), §5.3 (97–100), §5.4 (100–103), §6.4 (129–131), §6.5 (131–133), §6.6 (133–134), §6.7 (134–136), Ví dụ 6.5 lưới gió (130), Ví dụ 6.6 đi men vách đá (132), §16.4 (432–436), §16.5 (436–441), §16.8 (453–457).
- Ghi chú và outline mới của Bài 01–05 (Bài 05: commit 4afc7bb). Số hiệu dẫn dưới đây đã kiểm bằng `grep '^::: '` trên các ghi chú đó (mục 6.3).

**Ranh giới với Bài 01–05 (đã chốt, không bàn lại).** Bài 06 chỉ "Nhắc lại:", không định nghĩa lại:
- lượt, thời điểm kết thúc (Định nghĩa 01.7); chính sách, chính sách tất định là trường hợp riêng (Định nghĩa 01.11, 01.12); có mô hình và phi mô hình (Định nghĩa 01.15);
- mẫu chuyển (Định nghĩa 02.1); một chuỗi bốn bước của xe đua (Ví dụ 02.2, chính là lượt 1); cắt lượt (Định nghĩa 02.3); MDP hữu hạn (Định nghĩa 02.8); lợi tức chiết khấu, truy hồi và chặn (Định nghĩa 02.9, Mệnh đề 02.10); $v_\pi$, $q_\pi$ (Định nghĩa 02.14, 02.15); dự đoán và điều khiển (Nhận xét 02.17);
- $q_\pi$ theo $v_\pi$ và ngược lại (Mệnh đề 03.3, 03.4); giá trị tối ưu, chính sách tối ưu, chính sách tham lam (Định nghĩa 03.14, 03.16); phương trình Bellman tối ưu cho $q_*$ (Hệ quả 03.18); xe đua và năm chính sách $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_2$, $\pi_{\mathrm{deu}}$ (Ví dụ 03.1);
- định lý cải thiện chính sách (Định lý 04.14); lặp chính sách (Thuật toán 04.15); toán tử $T_*$ và tính co (Định nghĩa 04.20, Mệnh đề 04.21); lặp chính sách tổng quát (Định nghĩa 04.25); $v_*=(\tfrac72;\tfrac52)$, $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ của xe đua với $\gamma=\tfrac12$ (Bài 04, dòng 766, 1160);
- mô hình đếm (Định nghĩa 05.2); lần ghé (Định nghĩa 05.3); ước lượng Monte Carlo (Định nghĩa 05.5); trung bình gia tăng (Mệnh đề 05.6); mục tiêu cập nhật, bước học, quy tắc cập nhật (Định nghĩa 05.7); MC-LẦN-GHÉ-ĐẦU (Thuật toán 05.9); mục tiêu TD, sai số TD, mục tiêu bootstrap (Định nghĩa 05.16); TD(0) (Thuật toán 05.18); trạng thái kết thúc và lượt bị cắt trong TD(0) (Nhận xét 05.19); hội tụ TD(0) và điều kiện Robbins–Monro (Định lý 05.23, Bài tập 05.4); lượt 1, lượt 2 của xe đua (Ví dụ 05.1).

Bài 06 mở từ đúng giới hạn Bài 05 để lại: Bài 05 chỉ dự đoán cho một $\pi$ cố định, và bảng $V$ học được không chọn được hành động khi không có mô hình, vì $Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s')$ đọc $p$. Muốn tìm $\pi_*$ thì phải học $q$ và phải thăm dò.

**Ranh giới với Bài 07 trở đi.** Bảng $Q$ hữu hạn, không xấp xỉ hàm (Bài 07); DQN, bộ nhớ phát lại, mạng mục tiêu (Bài 08); thiên lệch cực đại chỉ một câu, Q-learning kép thuộc Bài 09; tỉ số lấy mẫu quan trọng chỉ ở Đọc thêm (Bài 10 dẫn lại nó); không có Sarsa $n$ bước hay Sarsa($\lambda$).

Mọi con số dưới đây đã tính bằng phân số đúng trong `scratchpad/lec06/g1a/xe_dua6.py`, `luot6.py`, `them6.py`, `scan_eps.py`, `safe.py`, `sim_safe.py` (`/data/tqlong/lectures/.venv/bin/python`). Vai số liệu (G1c) dựng lại toàn bộ trong `scratchpad/lec06/so-lieu/`, vai độ chính xác tính lại độc lập; vai b có script riêng ở `scratchpad/lec06/nguon/` để đối chiếu.

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.1 Câu hỏi trung tâm (một ý)

**Khi không biết hàm động lực, tìm một chính sách tốt từ các lượt tương tác thế nào?**

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" chỉ có câu trên (TB20, NT11). Câu trả lời có điều kiện của từng mạch đặt ở ghi chú diễn giả và ở trang "Vấn đề trung tâm" của mạch Tổng kết.
- Đoạn dẫn của ghi chú (GC16, GC-RL-1) nêu câu hỏi trên cùng bốn đối tượng chính:
  - bảng giá trị hành động $Q(s,a)$, dùng để cải thiện chính sách mà không đọc $p$;
  - chính sách ε-tham lam và lớp chính sách ε-mềm, cùng mệnh đề cải thiện trong lớp ε-mềm;
  - một khung cập nhật $Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha\,[Y_t-Q(S_t,A_t)]$ với ba mục tiêu: lợi tức $G_t$ (điều khiển Monte Carlo), $R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$ (Sarsa), $R_{t+1}+\gamma\max_aQ(S_{t+1},a)$ (Q-learning);
  - chính sách hành vi và chính sách đích, học cùng chính sách và khác chính sách, cùng giả thiết hội tụ (GLIE, Robbins–Monro theo cặp, mọi cặp được cập nhật vô hạn lần).
- Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26).

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Bài 05 học được bảng $V$ của xe đua từ hai lượt, nhưng để biết ở Mát nên lái chậm hay nhanh phải tính $r(\mathrm M,a)+\gamma\sum_{s'}p(s'\mid\mathrm M,a)V(s')$, mà $p$ bị che; còn nếu chỉ chọn hành động tham lam theo một bảng giá trị hành động khởi tạo bằng $0$, lần chọn chậm đầu tiên làm $Q(\mathrm M,\mathrm{ch})>0=Q(\mathrm M,\mathrm{nh})$, xe lái chậm mãi với giá trị $2$, trong khi $v_*(\mathrm M)=\tfrac72$.
2. Giá trị hành động chọn được hành động mà không cần $p$, và chính sách ε-tham lam giữ xác suất $\tfrac\varepsilon2$ cho mỗi hành động; trong lớp chính sách ε-mềm, cải thiện ε-tham lam không làm giảm giá trị: từ chọn đều, $v=(\tfrac{24}{17};-\tfrac{84}{17})$ tăng lên $(\tfrac{116}{57};-\tfrac{32}{19})$ rồi dừng ở $(\tfrac{140}{67};-\tfrac{112}{67})$ với $\varepsilon=\tfrac12$, thấp hơn $v_*$ đúng bằng giá của thăm dò.
3. Điều khiển Monte Carlo thay $q_\pi$ bằng trung bình lợi tức của từng cặp và cải thiện ε-tham lam sau mỗi lượt: lượt 1 cho $Q(\mathrm M,\mathrm{nh})=\tfrac74$, chính sách đổi sang nhanh ở Mát; lượt 2 kéo về $-\tfrac58$ và chính sách đổi lại sang chậm, vì hai lượt chưa đủ để trung bình ổn định.
4. Monte Carlo chờ hết lượt, và dưới chính sách luôn chậm lượt không bao giờ kết thúc; Sarsa thay lợi tức bằng $R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$, cập nhật sau mỗi chuyển, và với GLIE cùng bước học Robbins–Monro theo cặp thì hội tụ về $q_*$; với $\varepsilon$ cố định, Sarsa học giá trị của chính sách đang thăm dò, và khi $\varepsilon=\tfrac23$ chính sách tham lam theo điểm dừng đó là lái chậm ở Mát.
5. Q-learning dùng mục tiêu $R_{t+1}+\gamma\max_aQ(S_{t+1},a)$ của phương trình Bellman tối ưu, tách chính sách hành vi khỏi chính sách đích: trên cùng lượt 1, nó khác Sarsa từ bước $t=2$ ($\tfrac{19}8$ so với $2$), sau lượt 2 đã chọn nhanh ở Mát, và hội tụ về $q_*$ với mọi hành vi giữ độ phủ; cái giá là khi vẫn thăm dò với $\varepsilon=\tfrac23$, hành vi của nó thu $\tfrac{34}{19}$, kém $\tfrac{32}{17}$ của Sarsa.

### 1.3 Mục tiêu học tập

**Deck** (NT-RL-13: mở bằng "Sau bài này, sinh viên có thể:", 8 âm tiết; `luat-co-dinh.md`: 3–5 dòng; bản giao việc: 5–7; chọn 6; mỗi dòng ≤ 12 âm tiết; trần 80 theo NT-RL-20; "Monte Carlo" tính 4 âm tiết, "Sarsa" 2, "Q-learning" 3):

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| 1 | Chọn hành động từ bảng giá trị hành động. | 9 | 2 | 06.2; 06.7 |
| 2 | Tính xác suất của chính sách ε-tham lam. | 9 | 2 | 06.1 |
| 3 | Thực hiện điều khiển Monte Carlo trên lượt cho trước. | 12 | 2 | 06.3; 06.8 |
| 4 | Thực hiện từng cập nhật Sarsa và Q-learning. | 11 | 3, 4 | 06.4; 06.9, 06.12, 06.13 |
| 5 | Phân biệt học cùng chính sách và khác chính sách. | 10 | 4 | 06.6; 06.10, 06.11 |
| 6 | Kiểm giả thiết hội tụ của từng thuật toán. | 9 | 2, 3, 4 | 06.5 |

Tổng 60 âm tiết (ε tính một âm tiết), cộng dòng mở 8: 68 ≤ 80. Dòng 2 là lần đầu "ε-tham lam" lên mặt trang: thêm "(ε-greedy)" (VP-RL-11; vẫn ≤ 80). Số bài tập theo mục 7.

**Ghi chú** (danh sách đầy đủ, mỗi dòng động từ + đối tượng):

1. Giải thích vì sao bảng giá trị trạng thái không chọn được hành động khi không có mô hình, và chọn hành động tham lam từ một bảng giá trị hành động.
2. Tính phân phối của chính sách ε-tham lam, kể cả khi nhiều hành động đồng hạng; nhận ra tham lam ($\varepsilon=0$) và chọn đều ($\varepsilon=1$) là trường hợp riêng, và kiểm một chính sách có thuộc lớp ε-mềm không.
3. Kiểm điều kiện và kết luận của mệnh đề cải thiện chính sách trong lớp ε-mềm bằng số, và chỉ ra giá của thăm dò so với $v_*$.
4. Chạy điều khiển Monte Carlo lần ghé đầu tiên của cặp trên một vài lượt, cập nhật bảng và chính sách sau mỗi lượt.
5. Chạy Sarsa và Q-learning trên cùng các lượt, chỉ ra bước đầu tiên hai mục tiêu khác nhau, và xử lý đúng chuyển vào trạng thái kết thúc và lượt bị cắt ngắn.
6. Phân biệt chính sách hành vi với chính sách đích, học cùng chính sách với khác chính sách, và giải thích giới hạn của Sarsa khi $\varepsilon$ cố định so với giới hạn của Q-learning.
7. Phát biểu đủ giả thiết hội tụ của Sarsa và Q-learning dạng bảng (GLIE, Robbins–Monro theo cặp, độ phủ, $\gamma<1$, tính Markov), kiểm chúng trên một cấu hình cho trước, và nêu chi phí mỗi cập nhật.

## 2. Bố cục mạch (GC-RL-20, NT-RL-14; một bài toán, hai mạch cải tiến)

Bài 06 có một bài toán: điều khiển khi không có mô hình, tức tìm $\pi_*$ (hay một chính sách gần $\pi_*$) từ các lượt. Bố cục chuẩn cho bài một bài toán có hai cải tiến (NT-RL-14): mạch 1 giới thiệu (bước 1–3); mạch 2 tính chất và thuật toán chính (bước 4–8, 10); mạch cải tiến tách hai (mạch 3 Sarsa, mạch 4 Q-learning; bước 9 rồi 5–8, 10); mạch 5 "Tổng kết". Không có mạch "Phụ lục": chứng minh dài và nội dung khác chính sách có trọng số nằm ở `## Đọc thêm: …` của ghi chú.

| Bước | Mạch | Nội dung |
|---|---|---|
| 1–3 bài toán, ví dụ, ứng dụng | 1 | điều khiển khi hàm động lực bị che; xe đua với hai lượt; bảng $V$ của Bài 05 không chọn được hành động; mốc so sánh: tham lam không thăm dò kẹt ở luôn chậm ($2$ so với $\tfrac72$); bay lượn theo cột khí nóng (Sarsa), bộ điều khiển bộ nhớ (Sarsa), DQN trên Atari (mục tiêu Q-learning), notebook Lunar Lander |
| 4 tính chất | 2 | cải thiện theo $q_\pi$ không đọc $p$ (Định lý 04.14 đọc theo $q$); chính sách ε-tham lam, lớp ε-mềm; cải thiện ε-tham lam không làm giảm giá trị trong lớp ε-mềm (Mệnh đề 06.7); lặp chính sách ε-mềm dừng ở chính sách ε-mềm tốt nhất |
| 5 ý tưởng + một cập nhật tính tay | 2 | thay $q_\pi$ bằng trung bình lợi tức của cặp, cải thiện sau mỗi lượt (lặp chính sách tổng quát): lượt 1 cho $Q(\mathrm M,\mathrm{nh})=\tfrac74$ |
| 6 listing + chạy tay | 2 | `MC-ĐIỀU-KHIỂN`; hai lượt |
| 7 cài đặt | 2 | bảng $\lvert\mathcal S\rvert\times\lvert\mathcal A\rvert$, chia đều khi đồng hạng, lần ghé đầu của cặp, lượt phải kết thúc, đặt trần độ dài lượt |
| 8 đánh giá | 2 | $\varepsilon$ cố định: điểm dừng là chính sách ε-mềm tốt nhất; GLIE; Sutton và Barto không nêu định lý hội tụ cho điều khiển Monte Carlo ε-mềm với GLIE; chi phí $O(T\,m)$ mỗi lượt, chờ hết lượt |
| 9 cải tiến 1 (bootstrap theo cặp) | 3 | giới hạn: chờ hết lượt, lượt dưới luôn chậm không kết thúc; Sarsa, chạy tay; Robbins–Monro theo cặp, Định lý 06.18 (GLIE); $\varepsilon$ cố định cho giá trị của chính sách thăm dò; chi phí $O(m)$ mỗi chuyển (đọc một hàng của $Q$) |
| 9 cải tiến 2 (khác chính sách) | 4 | giới hạn: Sarsa với $\varepsilon=\tfrac23$ học chậm ở Mát; Q-learning, chạy tay trên cùng dữ liệu; Định lý 06.24; hiệu năng khi còn thăm dò; Sarsa kỳ vọng như khung chung; chi phí $O(\lvert\mathcal A\rvert)$ mỗi chuyển |
| 10 bài tập | 2, 3, 4 | "Câu hỏi:" sau ý chính cuối của mỗi mạch; "Bài tập: …" cuối mạch 2, 3; bài tổng hợp có lời giải cuối mạch 4 |

Năm mạch, ≤ 8 (NT-RL-15(a)). Mạch 5 "Tổng kết" (TB32, NT-RL-9, GC-RL-15).

**Vòng đủ và vòng rút gọn.**
- Thuật toán chính (điều khiển Monte Carlo lần ghé đầu tiên, chính sách ε-tham lam) đi đủ bước 5–8: ý tưởng với một cập nhật tính tay → listing tách hàm con → chạy tay hiện dần → "Cài đặt" (không mã) → điểm dừng, GLIE, chi phí.
- Sarsa đi vòng rút gọn về listing (chỉ dòng đổi so với listing Monte Carlo được tô), nhưng có chạy tay đủ lượt 1 và hai trang đánh giá (hội tụ; $\varepsilon$ cố định), vì kế hoạch chung chuyển §5 cũ "Điều kiện hội tụ" vào bước đánh giá của từng thuật toán, và Định lý 06.18 là định lý hội tụ đầu tiên của bài.
- Q-learning đi vòng rút gọn (dòng đổi so với listing Sarsa), có chạy tay trên cùng lượt 1, lượt 2 với cột Sarsa để so, hai trang đánh giá (hội tụ; hiệu năng khi còn thăm dò). Định lý 06.24 là kết quả Bài 07, 08, 09, 11 dẫn nhiều nhất (mục 6.2), nên phát biểu đủ giả thiết.

**Sơ đồ neo** (TB2, NT-RL-14): bốn khối "Điều khiển không có mô hình" → "Monte Carlo: bảng $Q$ và ε-tham lam" → "Sarsa: mục tiêu một bước" → "Q-learning: mục tiêu cực đại". Vẽ ở trang "Nội dung"; trang tiêu đề mạch 2–4 có bản thu nhỏ, khối của mạch được tô; "Tổng kết" dùng lại sơ đồ, thêm dòng giới hạn dưới mỗi khối (TB32). Nhãn ≤ 5 âm tiết, tự đủ nghĩa (NT-RL-20). Hình `chapter-structure.svg` cũ (ba tầng, nhãn "Mục 1–5") bỏ: nhãn mục là mã nội bộ.

**Khung chung** (CLAUDE.md của học phần):
- Bài toán trung tâm như 1.1.
- Đối tượng chung: MDP hữu hạn có trạng thái kết thúc, hàm động lực $p$ không được đọc; tập hành động hữu hạn $\mathcal A(s)$, $m(s)=\lvert\mathcal A(s)\rvert$; các lượt $S_0,A_0,R_1,\dots,S_T$; bảng $Q$ trên cặp, $Q(s,\cdot)=0$ ở trạng thái kết thúc; chính sách ε-tham lam $\pi_\varepsilon$ theo $Q$; mục tiêu cập nhật $Y_t$; bước học $\alpha$ hoặc $\alpha_n(s,a)$; bộ đếm $N(s,a)$; chính sách hành vi $b$ và chính sách đích $\pi$.
- Giả thiết: $\mathcal S$, $\mathcal A$ hữu hạn; luật của môi trường không đổi; $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma<1$; Monte Carlo cần lượt kết thúc; định lý hội tụ cần mọi cặp được cập nhật vô hạn lần và bước học Robbins–Monro theo cặp, Sarsa cần thêm GLIE.
- Chuỗi định nghĩa → kết quả → phương pháp: $q_\pi$ (Định nghĩa 02.15) → cải thiện theo $q_\pi$ không đọc $p$ (Định lý 04.14) → bảng $Q$ → thăm dò, ε-tham lam, ε-mềm → cải thiện trong lớp ε-mềm (Mệnh đề 06.7) → khuôn lặp chính sách tổng quát (Định nghĩa 04.25) với đánh giá từng phần bằng trung bình mẫu và cải thiện ε-tham lam: điều khiển Monte Carlo → GLIE → mục tiêu một bước $R+\gamma Q(S',A')$ (Định nghĩa 05.16 trên cặp): Sarsa → Robbins–Monro theo cặp, Định lý 06.18 → chính sách hành vi, chính sách đích → mục tiêu cực đại (Hệ quả 03.18): Q-learning → Định lý 06.24 (toán tử Bellman tối ưu trên $Q$ co, Mệnh đề 06.31, chứng minh như Mệnh đề 04.21).
- Giới hạn: bảng cần $\lvert\mathcal S\rvert\cdot\lvert\mathcal A\rvert$ ô được cập nhật đủ nhiều (notebook: 4 784/8 748 cặp được cập nhật, trung vị 17 lần); thăm dò có giá khi học; định lý chỉ tiệm cận; ô gộp quan sát làm mất tính Markov.

**Các cặp tổng quát–riêng nói rõ trên mặt trang và trong ghi chú** (yêu cầu chung của tác giả):
- tham lam là ε-tham lam với $\varepsilon=0$; với hai hành động, chọn đều $\pi_{\mathrm{deu}}$ là ε-tham lam với $\varepsilon=1$;
- chính sách ε-tham lam là trường hợp riêng của chính sách ε-mềm (khối $1-\varepsilon$ dồn vào hành động tham lam);
- (không phải cặp tổng quát–riêng, nói đúng như vậy) điều khiển Monte Carlo theo khuôn của lặp chính sách tổng quát (Định nghĩa 04.25), với hai thay đổi: bước đánh giá đưa $Q$ lại gần $q_\pi$ từng phần bằng trung bình lợi tức mẫu, thay cho lượt cập nhật $T_\pi$; bước cải thiện đặt $\pi$ thành ε-tham lam theo $Q$, thay cho tham lam theo $V$. Không viết "trường hợp riêng của Định nghĩa 04.25": định nghĩa đó chỉ cho lượt $T_\pi$ và cải thiện tham lam;
- Sarsa và Q-learning (và Monte Carlo) có cùng khung $Q\leftarrow Q+\alpha[Y-Q]$, chỉ khác mục tiêu $Y$;
- mục tiêu Sarsa là mục tiêu TD (Định nghĩa 05.16) đặt trên cặp;
- Sarsa kỳ vọng có mục tiêu $R+\gamma\sum_a\pi(a\mid S')Q(S',a)$; với $\pi$ tham lam nó là Q-learning, và Sarsa là bản lấy mẫu của nó;
- Robbins–Monro theo cặp là điều kiện Robbins–Monro của Định lý 05.23 đặt cho từng cặp;
- học cùng chính sách là trường hợp $b=\pi$ của học khác chính sách.

**Liên kết trên mỗi trang** (bài học Bài 01, giữ như Bài 05): mỗi trang nội dung có một câu nối ≤ 12 chữ nêu kết quả được thừa hưởng và nhu cầu mới, tính vào mật độ; storyboard ghi câu này cho từng trang. Mặt trang giữ đúng mức chắc chắn của ghi chú.

**Lệch P1 so với deck nguồn** (ghi vào `review-log.md`; vai b bổ sung ở `phan-tich-nguon.md` mục 1):
- ví dụ chung đổi từ dãy năm ô (deck nguồn tr. 15–18, 21; ghi chú cũ) sang xe đua của Bài 02–05 với $\gamma=\tfrac12$ (TB25; mục 3);
- deck nguồn tr. 3–5 (nhắc lại dự đoán Monte Carlo, TD(0)) còn một trang "Tiên quyết và quy ước"; tr. 22–23 (bảng phân loại thuật toán) bỏ, vì ngoài câu hỏi trung tâm;
- deck nguồn tr. 19 (lấy mẫu quan trọng cho Sarsa khác chính sách) chuyển sang Đọc thêm của ghi chú, không lên deck;
- deck nguồn tr. 26 phát biểu "điều khiển Monte Carlo GLIE hội tụ về $q_*$" không có chứng minh hay nguồn; ghi chú cũ (Nhận xét 06.23) đã sửa thành nhận xét không có định lý; bản mới giữ cách viết của ghi chú (mạch 2, B15; mục 8, rủi ro 5);
- deck nguồn tr. 29 (chặn Hoeffding cho đánh giá Monte Carlo) sang Đọc thêm (Mệnh đề 06.29), vì Bài 11 dẫn nó;
- thêm mốc so sánh "tham lam không thăm dò" ở mạch 1 (NT-RL-14 bước 2) và so sánh Sarsa–Q-learning khi $\varepsilon=\tfrac23$ trên chính xe đua thay cho đi men vách đá (Sutton và Barto Ví dụ 6.6 chỉ còn một câu có nguồn).

### Mạch 1. Mở đầu (khung NT11; mã `L06-A`, 10 trang)

Không có trang tiêu đề mạch (NT-RL-18 chỉ cho mạch 2–5). Câu chuyện: Bài 05 đánh giá một chính sách cố định từ các lượt; muốn chọn hành động tốt hơn mà không đọc $p$, bảng $V$ không đủ và tham lam thuần không thử hành động khác.

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | A01 | (bìa) | tên bài, học phần, học kỳ; không dòng luận điểm | — |
| 2 | A02 | Tiên quyết và quy ước | "Nhắc lại:" Định nghĩa 02.15 ($q_\pi$), Mệnh đề 03.3 ($q_\pi$ theo $v_\pi$, đọc $p$), Định lý 04.14 (cải thiện tham lam), Định nghĩa 05.7 (quy tắc cập nhật với mục tiêu $Y$), Thuật toán 05.9, 05.18; "Ký hiệu:" $m(s)=\lvert\mathcal A(s)\rvert$, bảng $Q$ với $Q(s,\cdot)=0$ ở trạng thái kết thúc | — |
| 3 | A03 | Mục tiêu học tập | bảng 1.3 | — |
| 4 | A04 | Nội dung | sơ đồ neo bốn khối + "Tổng kết" | `anchor-chain-deck.svg` |
| 5 | A05 | Vấn đề trung tâm | hộp "Câu hỏi:" 1.1 | — |
| 6 | A06 | Xe đua khi hàm động lực bị che | đồ thị xe đua: cạnh ghi hành động và phần thưởng, xác suất thay bằng dấu hỏi; $\gamma=\tfrac12$; hai lượt của Bài 05 (mục 3); "Đầu ra cần có: chính sách"; $v_*=(\tfrac72;\tfrac52)$ chỉ dùng để so, tác tử không biết | `racing-hidden-deck.svg` (dùng lại từ `img/lec-05/`, thêm nhãn hành động) |
| 7 | A07 | Bài toán điều khiển phi mô hình | Định nghĩa 06.1 dạng trang: "Đầu vào:" tương tác hay các lượt, không đọc $p$; "Đầu ra:" chính sách $\pi\approx\pi_*$ (hay bảng $Q\approx q_*$); giới hạn: mỗi chuyển chỉ cho kết quả của hành động đã chọn; Ví dụ 06.2: bảng $V=(\tfrac{93}{128};-\tfrac{117}{16})$ của TD(0) Bài 05 không chọn được hành động ở Mát, vì $Q_V(\mathrm M,\mathrm{nh})=2+\tfrac12[p(\mathrm M\mid\mathrm M,\mathrm{nh})V(\mathrm M)+p(\mathrm N\mid\mathrm M,\mathrm{nh})V(\mathrm N)]$ cần hai xác suất bị che | `v-needs-p-deck.svg` (hai nhánh từ Mát, dấu hỏi trên nhánh) |
| 8 | A08 | Mốc so sánh: tham lam không thăm dò | Ví dụ 06.3: bảng $Q=0$, chọn tham lam, đồng hạng thì chọn đều; nếu lần đầu chọn chậm ở Mát thì mọi phần thưởng nhận được sau đó bằng $1$, nên mọi ước lượng của $Q(\mathrm M,\mathrm{ch})$ dựng từ dữ liệu đã thấy (trung bình phần thưởng một bước, lợi tức của đoạn lượt đã đi, mục tiêu một bước) đều dương, còn $Q(\mathrm M,\mathrm{nh})=0$ mãi, xe lái chậm mãi: giá trị $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$, so với $v_*(\mathrm M)=\tfrac72$; "Câu hỏi:" mạch 1 | `greedy-stuck-deck.svg` (vòng tự chuyển Mát tô đậm, nhánh nhanh mờ) |
| 9 | A09 | Ứng dụng: học điều khiển từ tương tác | bảng mỗi hàng một hệ thống (ô ≤ 6 âm tiết, `CELL6`): bay lượn theo cột khí nóng: Sarsa một bước, bảng (Reddy và cộng sự 2016; Sutton và Barto §16.8, tr. in 453–457; Tình huống 01.6); bộ điều khiển bộ nhớ DRAM: Sarsa với mã hóa ô xếp (Ipek và cộng sự 2008; §16.4, tr. in 432–436); DQN trên Atari: mục tiêu Q-learning với mạng nơ-ron, hành vi ε-tham lam (Mnih và cộng sự 2015; §16.5, tr. in 436–441; Tình huống 01.3); notebook: Sarsa và Q-learning trên Lunar Lander rời rạc hóa 2 187 ô; nguồn ở ghi chú diễn giả (G1b) | `applications-ctrl-deck.svg` hoặc bảng |
| 10 | A10 | Khung chung | đối tượng, giả thiết, chuỗi định nghĩa → kết quả → phương pháp (mục 2, "Khung chung"), bảng ba cột | — |

- **Câu vào:** bìa. **Câu ra** (A10): "Muốn chọn hành động mà không đọc $p$, học giá trị của cặp."
- **Câu hỏi** (A08): "Bảng $Q=0$, tác tử chọn tham lam và lần đầu chọn chậm ở Mát. Hành động nhanh ở Mát được thử lại khi nào?" Phương án: sau vài lượt khi $Q(\mathrm M,\mathrm{ch})$ giảm / khi lượt kết thúc / không bao giờ / khi $\alpha$ đủ nhỏ; lời giải trên mặt trang (fragment): không bao giờ, vì mọi phần thưởng sau lần chọn chậm đầu tiên bằng $1$, nên ước lượng của (Mát, chậm) luôn dương, còn ước lượng của (Mát, nhanh) giữ $0$. Hiểu lầm có nguồn: notebook ô 18 ("các hành động có ước lượng thấp do vài mẫu đầu không may sẽ không được thử lại") và Sutton và Barto §2.2, §5.3 (vai b ghi trang).
- **Ví dụ của mạch** (NT23): không tính tay; dữ liệu và hai dòng kết quả (Ví dụ 06.2, 06.3).
- **Ghi chú:** `## 1. Điều khiển khi không có mô hình` (≈ 1 200 từ): đoạn mở (≈ 150: kết quả thừa hưởng, bài toán, hình sơ đồ neo); `### 1.1 Xe đua khi hàm động lực bị che` (≈ 450: Ví dụ 06.1, Định nghĩa 06.1, Ví dụ 06.2); `### 1.2 Mốc so sánh: tham lam không thăm dò` (≈ 250: Ví dụ 06.3, Nhận xét 06.2); `### 1.3 Ứng dụng` (≈ 250: ba hệ thống có nguồn); "Câu hỏi tự kiểm tra" (≈ 100).
- **Bỏ** so với bản cũ: dãy năm ô và Ví dụ 06.1–06.3 cũ trên nó; Nhận xét 06.2 cũ (vòng B–C); hình `chapter-structure.svg` (nhãn "Mục k").

### Mạch 2. Điều khiển bằng Monte Carlo với chính sách ε-tham lam (tính chất + thuật toán chính, vòng đủ; mã `L06-B`, 19 trang)

Câu chuyện: giá trị hành động chọn được hành động không cần $p$; để mọi cặp tiếp tục được thử, chính sách giữ xác suất $\tfrac\varepsilon{m}$ cho mỗi hành động; trong lớp chính sách ε-mềm, cải thiện ε-tham lam không làm giảm giá trị và dừng ở chính sách ε-mềm tốt nhất; điều khiển Monte Carlo thay $q_\pi$ bằng trung bình lợi tức của từng cặp và cải thiện sau mỗi lượt; với $\varepsilon$ cố định nó dừng ở chính sách ε-mềm tốt nhất, còn muốn tới $\pi_*$ thì $\varepsilon$ phải giảm theo GLIE; mọi cập nhật chờ hết lượt.

Trang tiêu đề `L06-B00`, `id="mach-2"`: "2." + h2 "Điều khiển bằng Monte Carlo với chính sách ε-tham lam" + `p.strand-keys strand-keys-list`, năm cụm (kiến thức thu được, NT-RL-18):
- chính sách tham lam theo giá trị hành động không cần hàm động lực
- chính sách ε-tham lam giữ xác suất dương cho mọi hành động
- cải thiện ε-tham lam không làm giảm giá trị trong lớp ε-mềm
- điều khiển Monte Carlo là lặp chính sách tổng quát với đánh giá bằng trung bình lợi tức
- tham lam trong giới hạn với thăm dò vô hạn để tiến tới chính sách tối ưu

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | B00 | (tiêu đề mạch) | như trên | `anchor-chain-l2.svg` |
| 2 | B01 | Giá trị hành động chọn được hành động | "Nhắc lại:" Định nghĩa 02.15, Định lý 04.14; Nhận xét 06.3: $\pi'(s)\in\arg\max_aq_\pi(s,a)$ chỉ đọc bảng $q_\pi$; Ví dụ 06.4: $q_{\pi_{\mathrm{deu}}}=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$, tham lam cho $\pi_{\mathrm{ch}}$, giá trị tăng từ $\tfrac{24}{17}\approx1{,}41$ lên $2$ ở Mát | bảng 2×2 tô cực đại hàng |
| 3 | B02 | Bảng giá trị hành động ước lượng | Định nghĩa 06.4 (gọn, mức hai của $q_\pi$): mảng $Q\in\mathbb R^{\lvert\mathcal S\rvert\times\lvert\mathcal A\rvert}$, $Q(s,\cdot)=0$ ở trạng thái kết thúc, ước lượng $q_\pi$ hay $q_*$; ví dụ: bảng sau lượt 1 (B12); phi ví dụ NT-RL-20: "Bảng $V$ của Bài 05 không là bảng giá trị hành động: mỗi trạng thái chỉ có một số, nên hai hành động ở Mát không phân biệt được nếu không đọc $p$." | bảng $V$ cạnh bảng $Q$ |
| 4 | B03 | Thăm dò và khai thác | gọn: khai thác chọn hành động có $Q$ lớn nhất, thăm dò chọn hành động khác để sửa ước lượng của nó; dùng lại Ví dụ 06.3: không thăm dò thì $Q(\mathrm M,\mathrm{nh})$ không bao giờ được cập nhật | `greedy-stuck-deck.svg` (thu nhỏ) |
| 5 | B04 | Chính sách ε-tham lam | Định nghĩa 06.5 (đủ tầng): $\pi_\varepsilon(a\mid s)=\tfrac\varepsilon{m(s)}+(1-\varepsilon)\tfrac{\mathbf 1\{a\in\mathcal G_Q(s)\}}{\lvert\mathcal G_Q(s)\rvert}$, `\underbrace` hai số hạng: phần chọn đều, phần khai thác chia đều cho các hành động đồng hạng; thế số $\varepsilon=\tfrac12$, $m=2$: hành động tham lam $\tfrac34$, hành động kia $\tfrac14$ | — |
| 6 | B05 | Chính sách ε-tham lam: ví dụ và phi ví dụ | ví dụ 1: bảng sau lượt 1 của Monte Carlo, $\varepsilon=\tfrac12$: ở Mát nhanh $\tfrac34$, chậm $\tfrac14$; ví dụ 2 khác ở số hành động đồng hạng: bảng $Q=0$ cho $\tfrac12,\tfrac12$ (đồng hạng là đặc điểm không thiết yếu); phi ví dụ NT-RL-20: "Chính sách chọn nhanh ở Mát với xác suất $1$ không là ε-tham lam với $\varepsilon=\tfrac12$: lái chậm có xác suất $0$, nhỏ hơn $\tfrac\varepsilon2=\tfrac14$, nên cặp (Mát, chậm) không được thử lại." | hai thanh xác suất cùng khung |
| 7 | B06 | Tham lam, chọn đều và lớp ε-mềm | Định nghĩa 06.6 (gọn): $\pi$ là ε-mềm khi $\pi(a\mid s)\ge\tfrac\varepsilon{m(s)}$ với mọi $s,a$; câu "là trường hợp riêng": ε-tham lam ⊂ ε-mềm; tham lam là ε-tham lam với $\varepsilon=0$; với $m=2$, $\pi_{\mathrm{deu}}$ là ε-tham lam với $\varepsilon=1$ và là ε-mềm với mọi $\varepsilon\le1$; ví dụ ε-mềm không ε-tham lam: $(0{,}4;0{,}6)$ với $\varepsilon=\tfrac12$ | tập lồng nhau: tham lam ⊂ … , ε-tham lam ⊂ ε-mềm |
| 8 | B07 | Cải thiện trong lớp ε-mềm | Mệnh đề 06.7 ("Giả thiết:" MDP hữu hạn, $0\le\gamma<1$, $0\le\varepsilon<1$; $\pi$ ε-mềm, $\pi'$ ε-tham lam theo $q_\pi$ với cùng $\varepsilon$; "Kết luận:" $v_{\pi'}\ge v_\pi$; $v_{\pi'}=v_\pi$ ở mọi trạng thái khi và chỉ khi $\pi$ là chính sách ε-mềm tốt nhất); thế số từ $\pi_{\mathrm{deu}}$, $\varepsilon=\tfrac12$: $\sum_a\pi'(a\mid\mathrm M)q_\pi(\mathrm M,a)=\tfrac34\cdot\tfrac{29}{17}+\tfrac14\cdot\tfrac{19}{17}=\tfrac{53}{34}\ge\tfrac{24}{17}$ | — |
| 9 | B08 | Ý tưởng chứng minh: cải thiện trong lớp ε-mềm | ba bước: viết $\pi'$ thành phần chọn đều cộng khối $1-\varepsilon$ ở cực đại; cực đại ≥ trung bình có trọng số $\tfrac{\pi(a\mid s)-\varepsilon/m}{1-\varepsilon}$ (trọng số không âm vì $\pi$ ε-mềm); áp Định lý 04.14, vốn đã phát biểu cho $\pi'$ ngẫu nhiên (trần 50) | — |
| 10 | B09 | Lặp chính sách ε-mềm trên xe đua | Ví dụ 06.6, bảng vòng / chính sách tâm / $v$ / tham lam theo $q$: $\pi_{\mathrm{deu}}$: $(\tfrac{24}{17};-\tfrac{84}{17})$ → ε-tham lam quanh $\pi_{\mathrm{ch}}$: $(\tfrac{116}{57};-\tfrac{32}{19})$ → ε-tham lam quanh $\pi_1$: $(\tfrac{140}{67};-\tfrac{112}{67})$, dừng; so với $v_*=(\tfrac72;\tfrac52)$: giá của thăm dò (Nhận xét 06.8) | bảng hiện dần |
| 11 | B10 | Ý tưởng: trung bình lợi tức của từng cặp | thay $q_\pi$ bằng trung bình lợi tức sau lần ghé đầu của cặp, cải thiện ε-tham lam sau mỗi lượt; "tương tự MC-LẦN-GHÉ-ĐẦU (Thuật toán 05.9) nhưng khác ở: cặp thay trạng thái, chính sách đổi sau mỗi lượt"; một cập nhật tính tay: lượt 1, $G_0=\tfrac74$ cho $Q(\mathrm M,\mathrm{nh})=\tfrac74$, ε-tham lam ở Mát chuyển sang nhanh; quan hệ với Định nghĩa 04.25 nói đúng chữ: "theo khuôn của lặp chính sách tổng quát, với đánh giá từng phần bằng trung bình mẫu thay cho lượt $T_\pi$ và cải thiện ε-tham lam thay cho tham lam" | `gpi-mc-deck.svg` (vòng đánh giá bằng mẫu ↔ cải thiện ε-tham lam) |
| 12 | B11 | Thuật toán MC-ĐIỀU-KHIỂN | Thuật toán 06.9: `CHỌN-ε-THAM-LAM(Q, s, ε)`, `SINH-LƯỢT(π_ε)`, `TÍNH-LỢI-TỨC(lượt, γ)` (Thuật toán 05.9), `CẬP-NHẬT-TRUNG-BÌNH(s, a, g)`; "Đầu vào:" $\gamma$, $\varepsilon$ cố định hay lịch theo số lần ghé trạng thái $\varepsilon_n(s)=1/N(s)$, số lượt $K$; "Đầu ra:" $Q$, $\pi_\varepsilon$; ≤ 20 dòng, hai cột | — |
| 13 | B12 | Chạy tay trên hai lượt | bảng lượt / $t$ / $(S_t,A_t)$ / lần ghé đầu? / $G_t$ / $N(s,a)$ / $Q(s,a)$ / hành động tham lam sau lượt, mỗi fragment một lời gọi hàm con (mục 3) | — |
| 14 | B13 | Cài đặt | không mã: $Q$ là mảng $\lvert\mathcal S\rvert\times\lvert\mathcal A\rvert$, hàng của trạng thái kết thúc bằng $0$; chia đều khối khai thác khi đồng hạng (không lấy chỉ số đầu của `argmax`); lần ghé đầu của cặp theo thời điểm nhỏ nhất; đặt trần độ dài lượt và bỏ lượt bị cắt (Nhận xét 06.10); $N(s,a)$ riêng mỗi cặp | — |
| 15 | B14 | Tham lam trong giới hạn với thăm dò vô hạn | Định nghĩa 06.11 (gọn): mọi cặp được thử vô hạn lần, và ở mỗi trạng thái xác suất chọn hành động không tham lam tiến về $0$, tức $\pi_t(\mathcal G_{Q_t}(s)\mid s)\to1$ ($\mathcal G_{Q}(s)$: tập hành động đạt cực đại của hàng $Q(s,\cdot)$, đồng hạng chia đều như Định nghĩa 06.5); ví dụ (Ví dụ 06.9): ở lần ghé thứ $n$ của trạng thái $s$ dùng $\varepsilon_n(s)=1/n$, với $n=N(s)$ (Singh và cộng sự 2000, theo Sutton và Barto tr. in 129); xác suất thử hành động kia ở lần ghé thứ $n$ là $\tfrac1{2n}$, và xác suất không thử lần nào từ lần ghé $n_0$ trở đi là $\prod_{n\ge n_0}(1-\tfrac1{2n})\le e^{-\sum_{n\ge n_0}1/(2n)}=0$; phi ví dụ NT-RL-20: "$\varepsilon$ cố định bằng $\tfrac12$ không thỏa điều kiện tham lam trong giới hạn: hành động không tham lam ở Mát luôn có xác suất $\tfrac14$." Phi ví dụ thứ hai một dòng: "Lịch $\varepsilon_n(s)=1/n^2$ không thỏa điều kiện thăm dò vô hạn: số lần thử kỳ vọng ở mỗi trạng thái không vượt $\sum_n\tfrac1{2n^2}=\tfrac{\pi^2}{12}$, nên chỉ hữu hạn lần thử, hầu chắc chắn." | — |
| 16 | B15 | Hội tụ: điều khiển Monte Carlo | Nhận xét 06.12: với $\varepsilon$ cố định, nếu bảng ổn định thì chính sách là chính sách ε-mềm tốt nhất, trên xe đua $(\tfrac{140}{67};-\tfrac{112}{67})$; "Sutton và Barto không nêu định lý hội tụ cho điều khiển Monte Carlo ε-mềm với GLIE; với khởi đầu thăm dò, họ gọi hội tụ là câu hỏi mở (tr. in 99)"; lý do khó: lợi tức trong một ô đến từ nhiều chính sách khác nhau; deck nguồn tr. 26 không có chứng minh (trần 50) | — |
| 17 | B16 | Chi phí: chờ hết lượt | thời gian $O(T\,m)$ mỗi lượt (lấy mẫu ε-tham lam đọc một hàng), bộ nhớ $O(\lvert\mathcal S\rvert m)$ cho $Q$, $N$ và $O(T)$ cho lượt đang chạy; số trên hai lượt: lượt 2 kéo $Q(\mathrm M,\mathrm{nh})$ về $-\tfrac58$ và chính sách đổi sang chậm ở Mát, khác $\pi_*$ | — |
| 18 | B17 | Câu hỏi: xác suất của chính sách ε-tham lam | "Bảng sau lượt 2 của Monte Carlo có $Q(\mathrm M,\cdot)=(-\tfrac12;-\tfrac58)$, $\varepsilon=\tfrac12$. Xác suất chọn nhanh ở Mát?" Phương án $\tfrac14$ / $\tfrac12$ (hiểu $\varepsilon$ là xác suất chọn hành động không tham lam) / $0$ (quên phần chọn đều) / $\tfrac34$ (nhầm hành động tham lam); lời giải trên mặt trang: $\tfrac\varepsilon2=\tfrac14$ | — |
| 19 | B18 | Bài tập: cải thiện ε-tham lam từ chọn đều | đề Bài tập 06.2 (chỉ đề) | — |

- **Câu vào:** "Muốn chọn hành động mà không đọc $p$, học giá trị của cặp." **Câu ra** (B18): "Mọi cập nhật vẫn chờ lượt kết thúc."
- **Câu hỏi:** B17, sau ý chính cuối (hội tụ, chi phí). Hiểu lầm "$\varepsilon$ là xác suất chọn hành động không tham lam" có ở deck nguồn tr. 17 hay không: vai b kiểm (`phan-tich-nguon.md` mục 6); nếu không có nguồn thì đổi phương án theo GC11 (mục 8, rủi ro 8).
- **Ví dụ của mạch** (NT23): điều khiển Monte Carlo trên lượt 1, lượt 2 (B10 bước đầu, B12 bảng đủ, B16 dòng kết quả). B01, B07, B09 là thế số trên cùng xe đua với chính sách đã biết, không phải chạy thuật toán.
- **Khái niệm** (GC-RL-23, NT-RL-19): chính sách ε-tham lam (đủ tầng, B04–B06 cùng B17); bảng giá trị hành động ước lượng (gọn, mức hai của $q_\pi$, B02); thăm dò và khai thác (gọn, B03); chính sách ε-mềm (gọn, B06, dạng tổng quát của ε-tham lam); GLIE (gọn, B14). Bảng khái niệm ở cuối mục 2.
- **Ghi chú:** `## 2. Điều khiển bằng Monte Carlo với chính sách ε-tham lam` (≈ 3 600 từ):
  - đoạn mở (≈ 80);
  - `### 2.1 Cải thiện chính sách từ giá trị hành động` (≈ 500): Nhận xét 06.3, Ví dụ 06.4, Định nghĩa 06.4 (ví dụ, phi ví dụ bảng $V$);
  - `### 2.2 Thăm dò và chính sách ε-tham lam` (≈ 800): đoạn thăm dò và khai thác, Định nghĩa 06.5, Ví dụ 06.5 (hai ví dụ, phi ví dụ), Định nghĩa 06.6 và câu trường hợp riêng, liên hệ thực tế (DQN: $\varepsilon$ giảm tuyến tính từ $1$ về $0{,}1$; Mnih và cộng sự 2015, G1b kiểm số);
  - `### 2.3 Cải thiện trong lớp ε-mềm` (≈ 700): Mệnh đề 06.7 có chứng minh, Ví dụ 06.6, Nhận xét 06.8 (chính sách ε-mềm tốt nhất; giá của thăm dò; Sutton và Barto §5.4, tr. in 102–103 dẫn cách nhìn "môi trường có thăm dò bắt buộc");
  - `### 2.4 Thuật toán điều khiển Monte Carlo` (≈ 650): Ví dụ 06.7 (một cập nhật), Thuật toán 06.9, Ví dụ 06.8 (chạy tay);
  - `### 2.5 Cài đặt` (≈ 150 + khối ```` ```python fold ```` `epsilon_greedy_probs`, `epsilon_greedy_action` (tên notebook ô 19), `mc_control`): Nhận xét 06.10;
  - `### 2.6 Hội tụ và chi phí` (≈ 600): Định nghĩa 06.11, Ví dụ 06.9, Nhận xét 06.12;
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: §1.1 (1 754 → 500; dãy năm ô bỏ), §1.2 (758 → 600), §1.3 (1 806 → 700; Nhận xét 06.5 cũ thành một câu "Nhắc lại:"), §2.1–2.3 (1 908 → 800), §5.2 (883 → 350, phần GLIE), Nhận xét 06.23 cũ (→ Nhận xét 06.12).

### Mạch 3. Sarsa: mục tiêu một bước theo chính sách (cải tiến 1; mã `L06-C`, 13 trang)

Câu chuyện: Monte Carlo chờ hết lượt, và nếu chính sách lái chậm ở cả hai trạng thái thì lượt không bao giờ kết thúc; mục tiêu TD của Bài 05 đặt trên cặp dùng $Q(S_{t+1},A_{t+1})$ của hành động kế tiếp mà chính sách thật sự chọn, nên cập nhật được ngay sau mỗi chuyển; với GLIE và bước học Robbins–Monro theo cặp, Sarsa dạng bảng hội tụ về $q_*$; với $\varepsilon$ cố định nó học giá trị của chính sách đang thăm dò.

Trang tiêu đề `L06-C00`, `id="mach-3"`: "3." + h2 "Sarsa: mục tiêu một bước theo chính sách" + `p.strand-keys strand-keys-list`, bốn cụm:
- mục tiêu Sarsa gồm phần thưởng và giá trị của cặp kế tiếp do chính sách chọn
- cập nhật Sarsa có ngay sau mỗi chuyển, không chờ lượt kết thúc
- điều kiện Robbins–Monro của bước học đặt cho từng cặp trạng thái–hành động
- Sarsa với tham lam trong giới hạn hội tụ về giá trị hành động tối ưu

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | C00 | (tiêu đề mạch) | như trên | `anchor-chain-l3.svg` |
| 2 | C01 | Monte Carlo chờ hết lượt | giới hạn bằng số: ở lượt 1, $Q$ chỉ đổi sau bước thứ tư; dưới $\pi_{\mathrm{ch}}$ và cả dưới $\pi_*=\pi_1$ (nhanh ở Mát, chậm ở Nóng), lượt từ Mát không bao giờ vào Quá nhiệt, nên Monte Carlo không có lợi tức nào, dù $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=2$; dưới ε-tham lam quanh $\pi_1$, độ dài trung bình từ Nóng là $4/\varepsilon$ (G1b 9.5), nên GLIE làm lượt dài dần | `update-times-ctrl-deck.svg` (thời điểm cập nhật của hai phương pháp trên lượt 1) |
| 3 | C02 | Ý tưởng: một bước rồi dùng giá trị của cặp kế tiếp | "Nhắc lại:" Định nghĩa 05.16, Hệ quả 03.6 (Bellman kỳ vọng cho $q_\pi$); một cập nhật tính tay, chuyển đầu của lượt 1, $\alpha=\tfrac12$, $Q=0$: $Y_0=2+\tfrac12Q(\mathrm N,\mathrm{ch})=2$, $\delta_0=2$, $Q(\mathrm M,\mathrm{nh})=1$; "tương tự TD(0) (Thuật toán 05.18) nhưng khác ở: cặp thay trạng thái, và hành động kế tiếp được chọn trước khi cập nhật" | `sarsa-backup-deck.svg` (bộ năm $S,A,R,S',A'$) |
| 4 | C03 | Mục tiêu Sarsa và sai số TD | Định nghĩa 06.13, `\underbrace` ba số hạng: phần thưởng một bước, giá trị chiết khấu của cặp kế tiếp, ước lượng hiện tại; $Y_t=R_{t+1}$ khi $S_{t+1}$ kết thúc; câu "mục tiêu Sarsa là mục tiêu TD của Bài 05 đặt trên cặp"; thế số $t=1$: $Y_1=1+\tfrac12\cdot1=\tfrac32$; thế số $t=3$: chuyển vào Quá nhiệt, $Y_3=-10$ | — |
| 5 | C04 | Thuật toán SARSA | Thuật toán 06.14: dòng đổi so với Thuật toán 06.9 được tô: bỏ `TÍNH-LỢI-TỨC`, chọn $A'$ bằng `CHỌN-ε-THAM-LAM` trước, gọi `MỤC-TIÊU-SARSA(r, s′, a′)` và `CẬP-NHẬT-Q(s, a, y, α)` sau mỗi chuyển | — |
| 6 | C05 | Chạy tay Sarsa trên lượt 1 | bảng $t$ / bộ năm / $Y_t$ / $\delta_t$ / giá trị mới, bốn hàng hiện dần (mục 3); dòng kết quả lượt 2: $Q=(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$, tham lam ở Mát chuyển sang chậm | — |
| 7 | C06 | Cài đặt | không mã: chọn $A_{t+1}$ trước khi cập nhật và dùng đúng hành động đó ở bước sau; chuyển vào trạng thái kết thúc dùng $Y=R$, không lấy $A_{t+1}$; lượt bị cắt ngắn: mục tiêu ở điểm cắt vẫn bootstrap (Nhận xét 06.15, như Nhận xét 05.19); bước học theo $N(s,a)$ hay bước hằng | — |
| 8 | C07 | Giả thiết nền và Robbins–Monro theo cặp | Nhận xét 06.16 (giả thiết nền: MDP hữu hạn, động lực dừng, phần thưởng bị chặn, $0\le\gamma<1$, mẫu theo $p(\cdot\mid s,a)$); Định nghĩa 06.17: $\sum_n\alpha_n(s,a)=\infty$, $\sum_n\alpha_n(s,a)^2<\infty$ cho mọi cặp; câu "là điều kiện của Định lý 05.23 đặt cho từng cặp"; ví dụ $\alpha=1/N(s,a)$; phi ví dụ bước hằng $\tfrac12$ | — |
| 9 | C08 | Hội tụ: Sarsa dạng bảng | Định lý 06.18 ("Giả thiết:" Nhận xét 06.16, dãy chính sách GLIE, Định nghĩa 06.17; "Kết luận:" $Q_t\to q_*$ hầu chắc chắn; Singh, Jaakkola, Littman và Szepesvári 2000, không có tệp: dẫn qua Sutton và Barto tr. in 129–130 và Szepesvári 2010, bỏ số trang của ghi chú cũ); "Bảo đảm:" một dòng: kết quả tiệm cận, không cho tốc độ (trần 50) | — |
| 10 | C09 | Sarsa với $\varepsilon$ cố định | Nhận xét 06.19, Ví dụ 06.12: với $\varepsilon$ cố định, điểm dừng của Sarsa là $q$ của chính sách ε-tham lam theo chính nó; $\varepsilon=\tfrac12$: $q=(\tfrac{137}{67};\tfrac{141}{67};\tfrac{74}{67};-10)$, tham lam vẫn là $\pi_1$; $\varepsilon=\tfrac23$: $q=(\tfrac{33}{17};\tfrac{30}{17};\tfrac{13}{17};-10)$, tham lam là $\pi_{\mathrm{ch}}$; ngưỡng đổi chính sách $\varepsilon=\tfrac6{11}\approx0{,}545$ (G1c tính lại dạng đóng) | thanh hiệu $q(\mathrm M,\mathrm{nh})-q(\mathrm M,\mathrm{ch})$ theo $\varepsilon$ |
| 11 | C10 | So sánh: Monte Carlo và Sarsa | bảng Tiêu chí / điều khiển Monte Carlo / Sarsa: mục tiêu; cập nhật lúc nào; cần lượt kết thúc; chệch theo bảng; điều kiện hội tụ; chi phí mỗi chuyển ($O(m)$ cả hai, Monte Carlo thêm bộ nhớ $O(T)$) | — |
| 12 | C11 | Câu hỏi: một bước Sarsa | "Ở chuyển $t=2$ của lượt 1, bảng ngay trước là $Q(\mathrm M,\mathrm{nh})=1$, $Q(\mathrm N,\cdot)=(\tfrac34;0)$, hành động kế tiếp là nhanh. $Q(\mathrm M,\mathrm{nh})$ mới?" Phương án $\tfrac32$ / $\tfrac{27}{16}$ (dùng cực đại, tức mục tiêu Q-learning) / $\tfrac{105}{64}$ (dùng kỳ vọng theo ε-tham lam, tức Sarsa kỳ vọng) / $-1$ (dùng lợi tức $G_2=-3$ làm mục tiêu); lời giải trên mặt trang: $Y=2+\tfrac12\cdot0=2$, $Q=1+\tfrac12(2-1)=\tfrac32$ | — |
| 13 | C12 | Bài tập: Sarsa với thứ tự lượt đảo ngược | đề Bài tập 06.4 (chỉ đề) | — |

- **Câu vào:** "Mọi cập nhật vẫn chờ lượt kết thúc." **Câu ra** (C12): "Sarsa học giá trị của chính sách đang thăm dò."
- **Câu hỏi:** C11, sau ý chính cuối (so sánh). Phương án $\tfrac{27}{16}$ cũng là bước nối sang mạch 4 (D03 dùng lại cùng chuyển). Hiểu lầm "Sarsa và Q-learning cho cùng cập nhật" có nguồn: Sutton và Barto Bài tập 6.12 (tr. in 132).
- **Ví dụ của mạch** (NT23): Sarsa trên lượt 1 với $\alpha=\tfrac12$, $\varepsilon=\tfrac12$ từ $Q=0$ (C02 bước đầu, C03 thế số, C05 bảng đủ, dòng kết quả lượt 2). C09 là kết quả có số của điểm dừng, tính bằng giải hệ trên xe đua, không chạy tay.
- **Khái niệm:** sai số TD trên cặp (phụ, nhắc lại Định nghĩa 05.16); Robbins–Monro theo cặp (gọn, C07, trường hợp con theo cặp của điều kiện ở Định lý 05.23). Sarsa và mục tiêu Sarsa là thuật toán (NT-RL-14), không đi khung GC-RL-23.
- **Ghi chú:** `## 3. Sarsa: mục tiêu một bước theo chính sách` (≈ 2 300 từ):
  - đoạn mở (≈ 80: giới hạn bằng số);
  - `### 3.1 Mục tiêu một bước cho giá trị hành động` (≈ 450): Ví dụ 06.10 (một bước), Định nghĩa 06.13;
  - `### 3.2 Thuật toán Sarsa` (≈ 600): Thuật toán 06.14, Ví dụ 06.11 (lượt 1, kết quả lượt 2), Nhận xét 06.15 (kết thúc, cắt ngắn, hết ngân sách);
  - `### 3.3 Cài đặt` (≈ 100 + khối fold `sarsa_target`, `td_step`, `sarsa`, tên khớp notebook ô 23, 25);
  - `### 3.4 Hội tụ, ε cố định và chi phí` (≈ 950): Nhận xét 06.16, Định nghĩa 06.17, Định lý 06.18 (dẫn, chứng minh ngoài phạm vi; ý chứng minh ở Đọc thêm), Nhận xét 06.19 (ε cố định, Ví dụ 06.12; chi phí; so sánh với Monte Carlo), một đoạn "Trong thực hành." dẫn notebook mục 10;
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: §3.1 (658 → 450), §3.2 (1 211 → 600; Ví dụ 06.9, 06.10 trên dãy năm ô bỏ), §5.1 (243 → bỏ, thành một câu), §5.3 (382 → 250), phần Sarsa của §5.4 (≈ 700 → 500).

### Mạch 4. Q-learning: học khác chính sách (cải tiến 2; mã `L06-D`, 15 trang)

Câu chuyện: bảng Sarsa phụ thuộc chính sách sinh dữ liệu: với $\varepsilon=\tfrac23$ cố định, tham lam theo điểm dừng của Sarsa là lái chậm ở Mát, trong khi $\pi_*$ lái nhanh; tách chính sách sinh dữ liệu (hành vi) khỏi chính sách mà mục tiêu đánh giá (đích); lấy đích tham lam, mục tiêu thành $R+\gamma\max_aQ(S',a)$ của phương trình Bellman tối ưu, không cần tỉ số lấy mẫu quan trọng; với mọi hành vi giữ độ phủ và bước học Robbins–Monro theo cặp, Q-learning dạng bảng hội tụ về $q_*$; cái giá: hành vi khi còn thăm dò có thể thu ít hơn hành vi của Sarsa.

Trang tiêu đề `L06-D00`, `id="mach-4"`: "4." + h2 "Q-learning: học khác chính sách" + `p.strand-keys strand-keys-list`, năm cụm:
- chính sách hành vi sinh dữ liệu, chính sách đích là chính sách được đánh giá
- mục tiêu Q-learning lấy cực đại giá trị hành động ở trạng thái kế tiếp
- Q-learning hội tụ về giá trị hành động tối ưu với mọi hành vi giữ độ phủ
- Sarsa và Q-learning khác nhau ở thành tích khi còn thăm dò
- một khung mục tiêu chung cho Sarsa, Sarsa kỳ vọng và Q-learning

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | D00 | (tiêu đề mạch) | như trên | `anchor-chain-l4.svg` |
| 2 | D01 | Sarsa học giá trị của chính sách đang thăm dò | giới hạn bằng số: $\varepsilon=\tfrac23$: điểm dừng của Sarsa có $q(\mathrm M,\cdot)=(\tfrac{33}{17};\tfrac{30}{17})$, chọn chậm; $q_*(\mathrm M,\cdot)=(\tfrac{11}4;\tfrac72)$, chọn nhanh; trên hai lượt, Sarsa đã chọn chậm ở Mát ($\tfrac78>\tfrac12$) vì mục tiêu ở $t=1$ của lượt 2 đọc $Q(\mathrm N,\mathrm{nh})=-5$ của bước thăm dò | hai thanh $q(\mathrm M,\cdot)$ cạnh nhau |
| 3 | D02 | Chính sách hành vi và chính sách đích | Định nghĩa 06.20 (gọn): chính sách hành vi $b$ chọn hành động sinh dữ liệu; chính sách đích $\pi$ là chính sách mà mục tiêu đánh giá; cùng chính sách khi $\pi=b$, khác chính sách khi $\pi\ne b$; câu "học cùng chính sách là trường hợp $b=\pi$"; ví dụ: Sarsa có $\pi=b=\pi_\varepsilon$; ví dụ thứ hai khác ở dữ liệu: Monte Carlo của Bài 05 đánh giá $\pi_{\mathrm{deu}}$ từ lượt sinh bởi $\pi_{\mathrm{deu}}$; phi ví dụ NT-RL-20: "Đánh giá $\pi_1$ bằng trung bình lợi tức của các lượt sinh bởi $\pi_{\mathrm{deu}}$ không là học cùng chính sách: dữ liệu đến từ $b=\pi_{\mathrm{deu}}\ne\pi_1$, nên trung bình đó có kỳ vọng $v_{\pi_{\mathrm{deu}}}$, không phải $v_{\pi_1}$." Liên hệ thực tế: DQN học từ bộ nhớ các chuyển cũ, hành vi ε-tham lam, mục tiêu tham lam (Mnih và cộng sự 2015) | sơ đồ hai hộp $b$ → dữ liệu → mục tiêu theo $\pi$ |
| 4 | D03 | Ý tưởng: mục tiêu của phương trình Bellman tối ưu | "Nhắc lại:" Hệ quả 03.18, $q_*(s,a)=\mathbb E[R+\gamma\max_{a'}q_*(S',a')]$; một cập nhật tính tay trên chuyển $t=2$ của lượt 1, cùng bảng với C11: $Y=2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$, $Q(\mathrm M,\mathrm{nh})=\tfrac{27}{16}$, so với Sarsa $\tfrac32$; "tương tự Sarsa nhưng khác ở: cực đại thay hành động kế tiếp do hành vi chọn" | — |
| 5 | D04 | Mục tiêu Q-learning | Định nghĩa 06.21, `\underbrace` ba số hạng; $Y_t=R_{t+1}$ khi $S_{t+1}$ kết thúc; mục tiêu chỉ cần bộ bốn $(S_t,A_t,R_{t+1},S_{t+1})$; Nhận xét 06.23 một dòng: không cần tỉ số lấy mẫu quan trọng, vì mục tiêu không dùng hành động do $b$ lấy mẫu ở $S_{t+1}$ | — |
| 6 | D05 | Thuật toán Q-LEARNING | Thuật toán 06.22: dòng đổi so với Thuật toán 06.14 được tô: `MỤC-TIÊU-Q-LEARNING(r, s′)` thay `MỤC-TIÊU-SARSA`; hành động kế tiếp chọn sau cập nhật | — |
| 7 | D06 | Chạy tay Q-learning trên hai lượt | bảng $t$ / bộ bốn / $Y_t$ Sarsa / $Y_t$ Q-learning / $Q$ mới, hiện dần; lượt 1 khác nhau từ $t=2$; sau lượt 2: Q-learning $(\tfrac{59}{64};\tfrac{65}{32};\tfrac34;-\tfrac{15}2)$, tham lam là $\pi_1$; Sarsa $(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$, tham lam là $\pi_{\mathrm{ch}}$ | — |
| 8 | D07 | Cài đặt | không mã: $\max$ trên hàng $Q(S_{t+1},\cdot)$ chỉ lấy hành động hợp lệ; chuyển vào trạng thái kết thúc dùng $Y=R$; lượt bị cắt vẫn bootstrap; đánh giá chính sách học được bằng chính sách tham lam, tắt thăm dò, hạt giống mới (notebook mục 8.2) | — |
| 9 | D08 | Hội tụ: Q-learning dạng bảng | Định lý 06.24 ("Giả thiết:" Nhận xét 06.16, mọi cặp được cập nhật vô hạn lần, Định nghĩa 06.17, hành vi tùy ý; "Kết luận:" $Q_t\to q_*$ hầu chắc chắn; Watkins và Dayan 1992, không có tệp: dẫn qua Sutton và Barto tr. in 131 và Szepesvári 2010 tr. 56–57, bỏ số trang "tr. 282" của ghi chú cũ); "Bảo đảm:" không cần GLIE; Ý nghĩa: mỗi cập nhật là bản lấy mẫu của toán tử Bellman tối ưu trên bảng $Q$, và toán tử đó co theo chuẩn cực đại trên cặp (chứng minh như Mệnh đề 04.21: áp phần (a) cho từng $s'$) (trần 50) | — |
| 10 | D09 | Thành tích khi học và sau khi học | Nhận xét 06.25, Ví dụ 06.15, $\varepsilon=\tfrac23$ cố định: hành vi của Sarsa (ε-tham lam quanh $\pi_{\mathrm{ch}}$) thu $v(\mathrm M)=\tfrac{32}{17}\approx1{,}88$; hành vi của Q-learning (ε-tham lam quanh $\pi_1$) thu $\tfrac{34}{19}\approx1{,}79$; tắt thăm dò: chính sách tham lam của Sarsa thu $2$, của Q-learning thu $\tfrac72$; một câu có nguồn: đi men vách đá cho cùng hiện tượng (Sutton và Barto Ví dụ 6.6, tr. in 132) | bảng 2×2 hành vi/tham lam × Sarsa/Q-learning |
| 11 | D10 | Một khung mục tiêu cho ba thuật toán | Nhận xét 06.26: $Y=R+\gamma\sum_a\pi(a\mid S')Q(S',a)$; Sarsa kỳ vọng với $\pi=\pi_\varepsilon$; Q-learning là trường hợp $\pi$ tham lam; Sarsa là bản lấy mẫu một hành động; thế số trên bảng của C11: Sarsa $2$, Sarsa kỳ vọng $\tfrac{73}{32}$, Q-learning $\tfrac{19}8$; một câu: cực đại trên ước lượng nhiễu chệch lên (Sutton và Barto §6.7, tr. in 134–136), Bài 09 xử lý | thanh ba mục tiêu trên một trục |
| 12 | D11 | So sánh ba thuật toán | bảng Tiêu chí / Monte Carlo / Sarsa / Q-learning: mục tiêu; dữ liệu cần trước cập nhật; chính sách được đánh giá; cùng hay khác chính sách; điều kiện hội tụ; chi phí mỗi chuyển (trần 80) | — |
| 13 | D12 | Câu hỏi: chính sách mà bảng đánh giá | "Hành vi là ε-tham lam với $\varepsilon=\tfrac23$ cố định. Bảng Q-learning hội tụ về đâu?" phương án $q_*$ / $q$ của chính sách ε-tham lam (nhầm với Sarsa) / không hội tụ vì $\varepsilon$ không giảm (nhầm cần GLIE) / $q_{\pi_{\mathrm{deu}}}$; lời giải trên mặt trang: $q_*$, khi bước học thỏa Robbins–Monro theo cặp; hiểu lầm có nguồn: Sutton và Barto Bài tập 6.11, 6.12 (tr. in 132) | — |
| 14 | D13 | Bài tập tổng hợp: Sarsa và Q-learning khi $\varepsilon$ cố định | đề Bài tập 06.6 | — |
| 15 | D14 | Bài tập tổng hợp: Sarsa và Q-learning khi $\varepsilon$ cố định, lời giải | "Lời giải:" hiện dần: điểm dừng của Sarsa là $q$ của chính sách ε-tham lam theo chính nó (giải hệ hai ẩn: $(\tfrac{32}{17};-\tfrac{48}{17})$); điểm dừng của Q-learning là $q_*$; tham lam: $\pi_{\mathrm{ch}}$ và $\pi_1$; thành tích khi học $\tfrac{32}{17}$ và $\tfrac{34}{19}$; sau khi tắt thăm dò $2$ và $\tfrac72$ | — |

- **Câu vào:** "Sarsa học giá trị của chính sách đang thăm dò." **Câu ra** (D14): "Ba thuật toán, một khung cập nhật, ba mục tiêu."
- **Câu hỏi:** D12, sau ý chính cuối (so sánh). Bài "Bài tập: …" của mạch là bài tổng hợp D13–D14 (lời giải trên mặt trang, cuối mạch nội dung cuối; `luat-co-dinh.md`).
- **Ví dụ của mạch** (NT23): Q-learning trên lượt 1, lượt 2 cùng dữ liệu của Sarsa (D03 bước đầu, D06 bảng đủ với cột Sarsa). D01, D09, D14 là điểm dừng tính bằng giải hệ trên xe đua.
- **Khái niệm:** chính sách hành vi và chính sách đích; học cùng chính sách và khác chính sách (gọn, D02, theo GC-RL-23 dòng "Bài 04–13"); Sarsa kỳ vọng (phụ, D10, một nhận xét, không thuật toán riêng); thiên lệch cực đại (phụ, một câu).
- **Ghi chú:** `## 4. Q-learning: học khác chính sách` (≈ 2 400 từ):
  - đoạn mở (≈ 80: giới hạn bằng số);
  - `### 4.1 Chính sách hành vi và chính sách đích` (≈ 450): Định nghĩa 06.20 (ví dụ, phi ví dụ, liên hệ DQN);
  - `### 4.2 Mục tiêu cực đại` (≈ 350): Ví dụ 06.13 (một bước), Định nghĩa 06.21;
  - `### 4.3 Thuật toán Q-learning` (≈ 550): Thuật toán 06.22, Ví dụ 06.14 (hai lượt, cột Sarsa), Nhận xét 06.23 (một bước, không tỉ số lấy mẫu quan trọng);
  - `### 4.4 Cài đặt` (≈ 80 + khối fold `q_learning_target`, `q_learning`, tên khớp notebook ô 30, 32);
  - `### 4.5 Hội tụ, thành tích khi thăm dò và chi phí` (≈ 800): Định lý 06.24 (dẫn; ý chứng minh ở Đọc thêm), Nhận xét 06.25 (Ví dụ 06.15; đi men vách đá một câu), Nhận xét 06.26 (khung mục tiêu, Ví dụ 06.16 Sarsa kỳ vọng một bước, thiên lệch cực đại một câu), chi phí, "Trong thực hành." dẫn notebook mục 8.2;
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: §4.1 (476 → 450), §4.2 (403 → 350), §4.3 (1 364 → 550; Ví dụ 06.11–06.13 cũ trên dãy năm ô và tàu đổ bộ bỏ, Ví dụ 06.13 còn một câu ở Tình huống 06.1), phần Q-learning và danh sách "bỏ từng giả thiết" của §5.4 (≈ 800 → 450).

### Mạch 5. Tổng kết (mã `L06-E`, 8 trang)

Trang tiêu đề `L06-E00`, `id="mach-5"`: "5." + h2 "Tổng kết" + `p.strand-keys strand-keys-list`, ba cụm:
- một khung cập nhật cho giá trị hành động với ba mục tiêu
- giả thiết hội tụ của từng thuật toán: tham lam trong giới hạn, Robbins–Monro theo cặp, độ phủ
- học cùng chính sách đánh giá hành vi, học khác chính sách đánh giá chính sách đích

Không khái niệm mới (TB32, NT15); fragment được dùng (NT-RL-15(c)).

| # | Mã | Tiêu đề | Nội dung chính |
|---|---|---|---|
| 1 | E00 | (tiêu đề mạch) | sơ đồ neo đủ bốn khối, mỗi khối một dòng giới hạn |
| 2 | E01 | Kết quả chính | bảng `Kết quả \| Giả thiết không được bỏ \| Công thức hoặc thuật toán`: Nhận xét 06.3, Mệnh đề 06.7, Nhận xét 06.12, Định lý 06.18, Nhận xét 06.19, Định lý 06.24, Nhận xét 06.25 |
| 3 | E02 | Ba phương pháp | bảng `Phương pháp \| Quy tắc cập nhật \| Dữ liệu dùng \| Điều kiện dừng \| Giới hạn`: điều khiển Monte Carlo, Sarsa, Q-learning |
| 4 | E03 | Điều kiện hội tụ | bảng `Phương pháp \| Giả thiết không được bỏ \| Kết luận` (Monte Carlo: điểm dừng với $\varepsilon$ cố định, không định lý với GLIE) |
| 5 | E04 | Vấn đề trung tâm | câu trả lời có điều kiện cho cả bài; nguồn ở ghi chú diễn giả |
| 6 | E05 | Câu hỏi tự kiểm tra | "Câu hỏi: trả lời và nêu kết quả đã dùng." + 3 câu ngắn (khái niệm và vận dụng) |
| 7 | E06 | Bài tập về nhà | bảng `Mục \| Bài tập` theo mạch cấp kiến thức cuối (mục 7); dòng "Ghi chú bài giảng · Bài tập" |
| 8 | E07 | Tài liệu tham khảo | Sutton và Barto §5.2–5.4, §6.4–6.7, §16.4, §16.5, §16.8; Watkins và Dayan (1992); Singh và cộng sự (2000); Mnih và cộng sự (2015); Reddy và cộng sự (2016); Ipek và cộng sự (2008); deck nguồn; một dòng nối Bài 07: bảng $Q$ không còn đủ khi trạng thái liên tục, cần xấp xỉ hàm |

- **Ghi chú:** `## Tình huống áp dụng và ứng dụng` (≈ 800), `## Tóm tắt chương` (≈ 450), `## Bài tập củng cố` (≈ 900), mục 4.

### Tổng số trang và thời gian

| Mạch | Trang | Phút (dự kiến) |
|---|---:|---:|
| 1. Mở đầu | 10 | 14 |
| 2. Điều khiển bằng Monte Carlo với chính sách ε-tham lam | 19 | 38 |
| 3. Sarsa: mục tiêu một bước theo chính sách | 13 | 26 |
| 4. Q-learning: học khác chính sách | 15 | 30 |
| 5. Tổng kết | 8 | 12 |
| **Tổng** | **65** | **120** |

65 ≤ 70 ≤ 72. Dự phòng tới 70 trang cho tách trang vượt mật độ ở G4–G5 (ứng viên: B07, B15, C09, D09).

### Bảng khái niệm (GC-RL-23, NT-RL-19; storyboard chép và điền đủ cột)

| Khái niệm | Tầng | Trang | Ví dụ | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Liên hệ thực tế (nguồn) |
|---|---|---|---|---|---|---|
| chính sách ε-tham lam | đầy đủ | B04–B06, B17 | bảng sau lượt 1, $\varepsilon=\tfrac12$: nhanh $\tfrac34$, chậm $\tfrac14$; bảng $Q=0$: đồng hạng, $\tfrac12,\tfrac12$ | chọn nhanh ở Mát với xác suất $1$: chậm có xác suất $0<\tfrac14$ (vi phạm xác suất tối thiểu $\tfrac\varepsilon m$) | trường hợp riêng của ε-mềm; tham lam là $\varepsilon=0$; $\pi_{\mathrm{deu}}$ là $\varepsilon=1$ khi $m=2$ | DQN trên Atari: $\varepsilon$ giảm từ $1$ về $0{,}1$ (Mnih và cộng sự 2015; G1b kiểm số) |
| chính sách ε-mềm | gọn | B06–B08 | $\pi_{\mathrm{deu}}$; $(0{,}4;0{,}6)$ với $\varepsilon=\tfrac12$ | $\pi_1$ tất định: hành động kia có xác suất $0$ | tổng quát của ε-tham lam; lớp mà Mệnh đề 06.7 cải thiện trong đó | tùy chọn |
| bảng giá trị hành động ước lượng | gọn | B02 | bảng sau lượt 1 của Monte Carlo | bảng $V$ của Bài 05 (một số mỗi trạng thái) | mức hai của $q_\pi$ (Định nghĩa 02.15); ước lượng $q_\pi$ hay $q_*$ | notebook: 2 187 ô × 4 hành động |
| thăm dò và khai thác | gọn | B03 | ε-tham lam thử chậm ở Mát với xác suất $\tfrac14$ | tham lam thuần (Ví dụ 06.3) | ε-tham lam là một cách thăm dò | tùy chọn (Bài 01 đã có bài toán chọn lặp lại) |
| GLIE | gọn | B14, C08 | $\varepsilon_n(s)=1/N(s)$ | $\varepsilon$ cố định $\tfrac12$ (không tham lam trong giới hạn); $\varepsilon_n(s)=1/N(s)^2$ (thăm dò hữu hạn lần, h.c.c.) | điều kiện thêm của Định lý 06.18; Q-learning không cần | notebook: $\varepsilon_{\min}=0{,}05$ không thỏa (Tình huống 06.2) |
| chính sách hành vi, chính sách đích; cùng và khác chính sách | gọn | D02, D12 | Sarsa: $\pi=b$; Monte Carlo Bài 05 | đánh giá $\pi_1$ bằng lượt của $\pi_{\mathrm{deu}}$ không là cùng chính sách | cùng chính sách là trường hợp $b=\pi$ | DQN: hành vi ε-tham lam, đích tham lam (Mnih và cộng sự 2015) |
| Robbins–Monro theo cặp | gọn | C07 | $\alpha=1/N(s,a)$ | bước hằng $\tfrac12$ ($\sum\alpha^2=\infty$); notebook có sàn $0{,}05$ | điều kiện của Định lý 05.23 đặt cho từng cặp | notebook mục 10 |
| Sarsa kỳ vọng; thiên lệch cực đại | phụ | D10 | một mục tiêu $\tfrac{73}{32}$ | — | khung mục tiêu chung | — |
| $q_\pi$, chính sách tham lam, lặp chính sách tổng quát, lần ghé, mục tiêu TD | nhắc lại (Định nghĩa 02.15, 03.16, 04.25, 05.3, 05.16) | A02, B01, B10, C02 | — | — | — | — |

## 3. Ví dụ chung: xe đua với hai lượt của Bài 05 (Bài 02–05; CS188, Klein và Abbeel)

KN đã chọn: **xe đua** làm ví dụ chung xuyên bài (TB25), dữ liệu của Ví dụ 03.1, $\gamma=\tfrac12$, hai hành động ở mỗi trạng thái ($m=2$), lượt bắt đầu ở Mát. Lý do:
- $v_*=(\tfrac72;\tfrac52)$, $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$, $\pi_*=\pi_1$ (nhanh ở Mát, chậm ở Nóng) đã có ở Bài 03–04, nên mọi bảng học được so được với nghiệm đúng;
- lượt 1, lượt 2 của Bài 05 (Ví dụ 05.1) đã có sẵn hành động; cả hai lượt đều khả dĩ dưới chính sách ε-tham lam với $\varepsilon=\tfrac12$ theo bảng đang học của cả ba thuật toán (mỗi hành động có xác suất $\tfrac14$, $\tfrac12$ hay $\tfrac34$, kiểm ở `luot6.py`), nên dùng lại được mà không bịa thêm dữ liệu;
- trên chính hai lượt này, Sarsa và Q-learning khác nhau từ bước $t=2$ của lượt 1, và sau lượt 2 cho hai chính sách tham lam khác nhau ($\pi_{\mathrm{ch}}$ với $\pi_1$);
- tự chuyển chậm ở Mát cho hai phi ví dụ có số: tham lam không thăm dò kẹt ở $\pi_{\mathrm{ch}}$ (giá trị $2$), và dưới $\pi_{\mathrm{ch}}$ lượt không kết thúc (Monte Carlo không có mẫu);
- nhánh nhanh ở Nóng (phần thưởng $-10$, kết thúc) là "vách đá" của xe đua: với $\varepsilon>\tfrac6{11}$, chính sách ε-mềm tốt nhất lái chậm ở Mát, nên khác biệt an toàn–tối ưu của Sarsa và Q-learning có số ngay trên ví dụ chung, không cần đi men vách đá (Sutton và Barto Ví dụ 6.6 chỉ còn một câu có nguồn, GC25).

Không dùng ví dụ phụ. Bỏ dãy năm ô A–E ($\gamma=1$, bước học $0{,}8$), tàu đổ bộ một chuyển (Ví dụ 06.13 cũ) và lưới gió (chỉ còn trong đề Bài tập 06.12 của `exercises.md`).

**Dữ liệu** (Ví dụ 03.1; xác suất chỉ dùng để tính nghiệm đúng, tác tử không đọc):

| $(s,a)$ | Kết quả | $r$ | $p$ |
|---|---|---:|---:|
| (Mát, chậm) | Mát | $1$ | $1$ |
| (Mát, nhanh) | Mát / Nóng | $2$ | $\tfrac12$ / $\tfrac12$ |
| (Nóng, chậm) | Mát / Nóng | $1$ | $\tfrac12$ / $\tfrac12$ |
| (Nóng, nhanh) | Quá nhiệt (kết thúc) | $-10$ | $1$ |

**Các lượt** (như Bài 05; mọi lượt bắt đầu ở Mát):

| Lượt | Dãy (trạng thái, hành động, phần thưởng) | $G_0,G_1,\dots$ | Xác suất hành động dưới ε-tham lam, $\varepsilon=\tfrac12$ |
|---|---|---|---|
| lượt 1 (Ví dụ 02.2) | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $\tfrac74,-\tfrac12,-3,-10$ | Sarsa, Q-learning: $\tfrac12\cdot\tfrac12\cdot\tfrac34\cdot\tfrac14=\tfrac3{64}$; Monte Carlo (bảng $0$ cả lượt): $\tfrac1{16}$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $-\tfrac12,-3,-10$ | cả ba: $\tfrac14\cdot\tfrac34\cdot\tfrac14=\tfrac3{64}$ (chậm ở Mát và nhanh ở Nóng là bước thăm dò) |

Tham số chạy tay: $Q_0=0$, $\alpha=\tfrac12$ (Sarsa, Q-learning), $\alpha_n=1/N(s,a)$ (Monte Carlo), $\varepsilon=\tfrac12$. Bộ tham số trùng Bài 05 ($\alpha=\tfrac12$ cho TD(0)), nên cột $Q(\mathrm M,\mathrm{nh})$ đầu tiên trùng $V(\mathrm M)=1$ của Ví dụ 05.8. Thứ tự bảng $Q$ trong mục này: $(Q(\mathrm M,\mathrm{ch});Q(\mathrm M,\mathrm{nh});Q(\mathrm N,\mathrm{ch});Q(\mathrm N,\mathrm{nh}))$.

**Bảng số** (phân số đúng; script ở `scratchpad/lec06/g1a/`):

| Đối tượng | Số | Dùng ở |
|---|---|---|
| nghiệm đúng | $v_*=(\tfrac72;\tfrac52)$; $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$; $\pi_*=\pi_1$; $v_{\pi_{\mathrm{ch}}}=(2;2)$, $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=2$ | A06, A08, B09, D01, D09 |
| giá trị hành động của chọn đều | $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$; $q_{\pi_{\mathrm{deu}}}=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$; tham lam theo nó là $\pi_{\mathrm{ch}}$, giá trị $(2;2)$ | B01, Ví dụ 06.4 |
| bảng $V$ không chọn được hành động | $V=(\tfrac{93}{128};-\tfrac{117}{16})$ (TD(0) Bài 05 sau hai lượt); $Q_V(\mathrm M,\mathrm{nh})$ cần $p(\cdot\mid\mathrm M,\mathrm{nh})$ | A07, Ví dụ 06.2 |
| ε-tham lam, $\varepsilon=\tfrac12$, $m=2$ | hành động tham lam $\tfrac34$, hành động kia $\tfrac14$; đồng hạng: $\tfrac12$, $\tfrac12$ | B04, B05, B17 |
| cải thiện ε-tham lam từ $\pi_{\mathrm{deu}}$ ($\varepsilon=\tfrac12$) | $\sum_a\pi'(a\mid s)q_{\pi_{\mathrm{deu}}}(s,a)$: Mát $\tfrac{53}{34}\ge\tfrac{24}{17}$, Nóng $-\tfrac{41}{17}\ge-\tfrac{84}{17}$ | B07, Bài tập 06.2 |
| lặp chính sách ε-mềm ($\varepsilon=\tfrac12$) | vòng 0: $\pi_{\mathrm{deu}}$, $v=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$, tham lam $\pi_{\mathrm{ch}}$; vòng 1: ε-tham lam quanh $\pi_{\mathrm{ch}}$, $v=(\tfrac{116}{57};-\tfrac{32}{19})\approx(2{,}035;-1{,}684)$, $q=(\tfrac{115}{57};\tfrac{119}{57};\tfrac{62}{57};-10)$, tham lam $\pi_1$; vòng 2: ε-tham lam quanh $\pi_1$, $v=(\tfrac{140}{67};-\tfrac{112}{67})\approx(2{,}090;-1{,}672)$, $q=(\tfrac{137}{67};\tfrac{141}{67};\tfrac{74}{67};-10)$, tham lam $\pi_1$: dừng | B09, C09, Ví dụ 06.6 |
| điều khiển Monte Carlo lần ghé đầu, $1/N$ | lượt 1: $(0;\tfrac74;-\tfrac12;-10)$ ($t=2$ không là lần ghé đầu của (Mát, nhanh)), tham lam $\pi_1$; lượt 2: $(-\tfrac12;-\tfrac58;-\tfrac12;-10)$, tham lam $\pi_{\mathrm{ch}}$ | B10, B12, B16, B17 |
| điều khiển Monte Carlo, $\alpha=\tfrac12$ | lượt 1: $(0;\tfrac78;-\tfrac14;-5)$; lượt 2: $(-\tfrac14;-\tfrac{17}{16};-\tfrac14;-\tfrac{15}2)$, tham lam $\pi_{\mathrm{ch}}$ | Bài tập 06.3 |
| Monte Carlo mọi lần ghé, $1/N$ | lượt 1: $(0;-\tfrac58;-\tfrac12;-10)$; lượt 2: $(-\tfrac12;-\tfrac{17}{12};-\tfrac12;-10)$ | Bài tập 06.3 (câu so sánh), không lên deck |
| Sarsa, lượt 1, $\alpha=\tfrac12$, $Q_0=0$ | $t=0$ (M,nh,2,N,ch): $Y=2$, $\delta=2$, $Q(\mathrm M,\mathrm{nh})=1$; $t=1$ (N,ch,1,M,nh): $Y=\tfrac32$, $\delta=\tfrac32$, $Q(\mathrm N,\mathrm{ch})=\tfrac34$; $t=2$ (M,nh,2,N,nh): $Y=2$, $\delta=1$, $Q(\mathrm M,\mathrm{nh})=\tfrac32$; $t=3$ (N,nh,−10,Q): $Y=-10$, $\delta=-10$, $Q(\mathrm N,\mathrm{nh})=-5$; bảng $(0;\tfrac32;\tfrac34;-5)$ | C02, C03, C05, C11 |
| Sarsa, lượt 2 tiếp | $t=0$ (M,ch,1,M,nh): $Y=\tfrac74$, $Q(\mathrm M,\mathrm{ch})=\tfrac78$; $t=1$ (M,nh,2,N,nh): $Y=-\tfrac12$, $\delta=-2$, $Q(\mathrm M,\mathrm{nh})=\tfrac12$; $t=2$: $Y=-10$, $Q(\mathrm N,\mathrm{nh})=-\tfrac{15}2$; bảng $(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$, tham lam $\pi_{\mathrm{ch}}$ | C05 (dòng kết quả), D01, D06 |
| Q-learning, lượt 1 | $t=0$: $Y=2$, $Q(\mathrm M,\mathrm{nh})=1$; $t=1$: $Y=1+\tfrac12\max(0;1)=\tfrac32$, $Q(\mathrm N,\mathrm{ch})=\tfrac34$; $t=2$: $Y=2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$, $\delta=\tfrac{11}8$, $Q(\mathrm M,\mathrm{nh})=\tfrac{27}{16}$ (khác Sarsa $\tfrac32$); $t=3$: $Q(\mathrm N,\mathrm{nh})=-5$; bảng $(0;\tfrac{27}{16};\tfrac34;-5)$ | D03, D06 |
| Q-learning, lượt 2 tiếp | $t=0$: $Y=1+\tfrac12\cdot\tfrac{27}{16}=\tfrac{59}{32}$, $Q(\mathrm M,\mathrm{ch})=\tfrac{59}{64}$; $t=1$: $Y=2+\tfrac12\cdot\tfrac34=\tfrac{19}8$, $\delta=\tfrac{11}{16}$, $Q(\mathrm M,\mathrm{nh})=\tfrac{65}{32}$; $t=2$: $Q(\mathrm N,\mathrm{nh})=-\tfrac{15}2$; bảng $(\tfrac{59}{64};\tfrac{65}{32};\tfrac34;-\tfrac{15}2)$, tham lam $\pi_1$ | D06 |
| thứ tự lượt đảo ngược (lượt 2 rồi lượt 1) | Sarsa $(\tfrac12;\tfrac12;\tfrac78;-\tfrac{15}2)$, đồng hạng ở Mát; Q-learning $(\tfrac12;\tfrac{63}{32};\tfrac78;-\tfrac{15}2)$, tham lam $\pi_1$ | Bài tập 06.4 |
| ba mục tiêu trên cùng bảng ($t=2$ lượt 1, $Q(\mathrm N,\cdot)=(\tfrac34;0)$, $\varepsilon=\tfrac12$) | Sarsa $2$; Sarsa kỳ vọng $2+\tfrac12(\tfrac34\cdot\tfrac34+\tfrac14\cdot0)=\tfrac{73}{32}$; Q-learning $\tfrac{19}8$; giá trị mới tương ứng $\tfrac32$, $\tfrac{105}{64}$, $\tfrac{27}{16}$ | C11, D03, D10 |
| điểm dừng của Sarsa, $\varepsilon$ cố định | chính sách ε-mềm tốt nhất (ε-tham lam theo chính $q$ của nó): $\varepsilon=\tfrac12$: tâm $\pi_1$, $q=(\tfrac{137}{67};\tfrac{141}{67};\tfrac{74}{67};-10)$; $\varepsilon=\tfrac23$: tâm $\pi_{\mathrm{ch}}$, $v=(\tfrac{32}{17};-\tfrac{48}{17})$, $q=(\tfrac{33}{17};\tfrac{30}{17};\tfrac{13}{17};-10)$; $\varepsilon=\tfrac34$: tâm $\pi_{\mathrm{ch}}$, $v(\mathrm M)=\tfrac{148}{83}$; ngưỡng đổi tâm $\varepsilon=\tfrac6{11}$ (`thresh.py`, chia đôi; G1c lấy dạng đóng) | C09, D01, D14 |
| thành tích khi học và sau khi học, $\varepsilon=\tfrac23$ | hành vi quanh $\pi_{\mathrm{ch}}$ (Sarsa): $v=(\tfrac{32}{17};-\tfrac{48}{17})\approx(1{,}882;-2{,}824)$; hành vi quanh $\pi_1$ (Q-learning): $v=(\tfrac{34}{19};-\tfrac{54}{19})\approx(1{,}789;-2{,}842)$; tắt thăm dò: $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$, $v_{\pi_1}(\mathrm M)=\tfrac72$ | D09, D14, Bài tập 06.6 |
| mô phỏng kiểm điểm dừng (`sim_safe.py`, hạt giống 0, 50 000 lượt, $\alpha_n=N^{-0{,}7}$) | Sarsa $\varepsilon=\tfrac12$: $(2{,}044;2{,}12;1{,}134;-10)$; Sarsa $\varepsilon=\tfrac23$: $(1{,}942;1{,}765;0{,}799;-10)$; Q-learning cả hai $\varepsilon$: $\approx(2{,}75;3{,}50;2{,}51;-10)$ | chỉ kiểm, không lên deck; nếu ghi chú dùng thì một câu có hạt giống (mục 8, rủi ro 6) |
| GLIE | lịch theo lần ghé trạng thái, $n=N(s)$: $\varepsilon_n=1/n$: xác suất thử hành động không tham lam ở lần ghé thứ $n$ là $\tfrac1{2n}$, $\sum_n\tfrac1{2n}=\infty$, $\prod_{n\ge n_0}(1-\tfrac1{2n})=0$ với mọi $n_0$, $\varepsilon_n\to0$; $\varepsilon_n=1/n^2$: $\sum_n\tfrac1{2n^2}=\tfrac{\pi^2}{12}<\infty$ lần thử kỳ vọng; ở Nóng, khi tham lam là chậm, xác suất không bao giờ thử nhanh $\prod_{n\ge1}(1-\tfrac1{2n^2})=\tfrac{\sin(\pi/\sqrt2)}{\pi/\sqrt2}\approx0{,}358$ (chỉ cho ghi chú diễn giả) | B14, Bài tập 06.5 |

**Notebook Lunar Lander** (số đã nhúng; vai b đối chiếu lại ở `phan-tich-nguon.md` mục 8): $\gamma=0{,}99$; lưới 2 187 ô, 8 748 cặp; Sarsa: 1 334 ô được ghé, 4 784 cặp có $n>0$, trung vị $n=17$; Q-learning: 1 347 ô, 4 560 cặp, trung vị 18; $\varepsilon$ cuối $0{,}05$ (khối tham lam $0{,}9625$, GLIE cần $\to1$); bước học có sàn $0{,}05$ (`step_size(n, power=0.6, floor=0.05)`), nên $\sum\alpha^2=\infty$; ví dụ tính tay ô 23 và ô 30 (chỉ số từ 0; hàm `sarsa_target`, `q_learning_target`) ($\gamma=0{,}99$, $\alpha=0{,}1$, hàng $(2;5;5;1)$): Sarsa $2{,}748$, Q-learning dùng $\max=5$.

**Ký hiệu và màu** (NT32, một đại lượng một màu trong cả deck, không chỉ dựa vào màu): `\tA` phần thưởng $r$, $R_{t+1}$; `\tB` hệ số chiết khấu $\gamma$; `\tC` mục tiêu cập nhật $Y$ (như Bài 05, vì ba thuật toán chỉ khác ở $Y$); `\tD` giá trị ($Q$, $q_\pi$, $q_*$, $V$). Chính sách $\pi$, $b$ và $\varepsilon$ không tô màu riêng, đánh dấu bằng `\underbrace` (mục 8, rủi ro 10).

**Tên hàm** (ghi chú, deck, notebook): `CHỌN-ε-THAM-LAM` ↔ `epsilon_greedy_action` (phân phối: `epsilon_greedy_probs`); `TÍNH-LỢI-TỨC` ↔ `compute_returns` (Bài 05); `CẬP-NHẬT-TRUNG-BÌNH`, `MC-ĐIỀU-KHIỂN` ↔ `mc_control` (chỉ trong ghi chú; notebook không có Monte Carlo); `MỤC-TIÊU-SARSA` ↔ `sarsa_target`; `CẬP-NHẬT-Q` ↔ `td_step`; `SARSA` ↔ `sarsa`; `MỤC-TIÊU-Q-LEARNING` ↔ `q_learning_target`; `Q-LEARNING` ↔ `q_learning`; Sarsa kỳ vọng ↔ `expected_sarsa_target` (notebook ô 80, phần gợi mở). Chữ ký trong ghi chú giữ đủ tham số của notebook hoặc ghi rõ phần bỏ.

## 4. Kế hoạch cắt chữ (GC-RL-4, GC30)

Số đo bản hiện tại (`count_note_words.py 06`): raw 25 662, **prose 21 739**, toàn bộ ở phần chính (main 21 739, Đọc thêm 0 vì mục §6 chưa có dấu `<!-- note-collapsed -->`, mã 0); cờ "GC-RL-4 main > 16000". Đo theo mục bằng `scratchpad/lec06/g1a/sec_count.py` (cột prose). **Đích: phần chính ≈ 12 900 prose (khoảng 9 500–13 000, trần 16 000); Đọc thêm ≈ 2 600 (≤ 4 000); mã không tính.** Mỗi tiểu mục giữ trong ngân sách + 10%; người viết đo sau mỗi đợt 150 dòng bằng `tools/docs/note_checks.py` và `count_note_words.py`.

| Mục mới | Lấy từ mục cũ (prose cũ) | Từ đích | Việc |
|---|---|---:|---|
| Đoạn dẫn, Mục tiêu, Tiên quyết, Bảng ký hiệu | đầu 88, Mục tiêu 264, Tiên quyết 630, Bảng ký hiệu 554 | 1 000 | viết lại; tiên quyết nhắc số hiệu mới của Bài 01–05 (mục 6.3), công cụ xác suất (luật kỳ vọng lặp, chuỗi $\sum n^{-p}$), kết thúc bằng "**Câu hỏi ôn nhanh.**"; "chính sách dừng" (14 lần) đổi thành "chính sách trên trạng thái" (Nhận xét 02.12), như Bài 05; bảng ký hiệu ≤ 15 dòng; bỏ đoạn đếm "Bài tập 06.1–06.13 nằm trong ghi chú" |
| §1 Điều khiển khi không có mô hình | §1 mở 481 | 1 200 | viết mới quanh xe đua; mốc tham lam không thăm dò; §1.3 ứng dụng có nguồn |
| §2 Điều khiển bằng Monte Carlo với chính sách ε-tham lam | §1.1 1 754, §1.2 758, §1.3 1 806, §2 mở 60, §2.1 546, §2.2 473, §2.3 889, phần GLIE của §5.2 (≈ 500), Nhận xét 06.23 (≈ 120) | 3 600 | bỏ dãy năm ô và Ví dụ 06.1–06.8 cũ; Định nghĩa 06.1, 06.3, 06.4 cũ giữ ý, viết lại trên xe đua theo khung GC-RL-23; Nhận xét 06.2 (vòng B–C), 06.5 (nhắc lại $T_\pi$) bỏ; Mệnh đề 06.6 cũ giữ chứng minh; Định nghĩa 06.8 cũ (lần ghé đầu của cặp) thành một câu "Nhắc lại: Định nghĩa 05.3, áp cho cặp" trong Thuật toán 06.9 |
| §3 Sarsa: mục tiêu một bước theo chính sách | §3 mở 66, §3.1 658, §3.2 1 211, §5 mở 87, §5.1 243, §5.3 382, phần Sarsa của §5.4 (≈ 700) | 2 300 | Ví dụ 06.9, 06.10 cũ (năm mẫu của dãy năm ô) bỏ; Nhận xét 06.20 cũ thành Nhận xét 06.16 (bỏ câu dãy năm ô); Định lý 06.22 cũ thành Định lý 06.18, bỏ nhãn "Điều kiện áp dụng." (GC-RL-7; 5 chỗ trong ghi chú cũ); "sai lệch Sarsa" đổi thành "sai số TD" (đề nghị chờ từ đợt 2026-11-13, `review-log.md` dòng 1836) |
| §4 Q-learning: học khác chính sách | §4 mở 93, §4.1 476, §4.2 403, §4.3 1 364, phần còn lại của §5.4 (≈ 870) | 2 400 | Ví dụ 06.11–06.13 cũ bỏ (06.13 tàu đổ bộ còn một câu ở Tình huống 06.1); danh sách "bỏ từng giả thiết" của §5.4 cũ còn ba gạch có số trên xe đua (bỏ độ phủ: Ví dụ 06.3; bỏ Robbins–Monro: bước hằng; bỏ GLIE: Ví dụ 06.12), hai gạch còn lại ($\gamma=1$, tính Markov) sang Đọc thêm và Tình huống 06.1 |
| Tình huống áp dụng và ứng dụng | 1 403 | 800 | Tình huống 06.1 (Sarsa và Q-learning trên Lunar Lander, notebook, một lần chạy đã nhúng; mất tính Markov khi gộp ô); Tình huống 06.2 mới (lịch $\varepsilon_{\min}=0{,}05$ và bước học có sàn $0{,}05$ của notebook: GLIE và Robbins–Monro không thỏa, giả thiết bị vi phạm có thật); Tình huống 06.2 cũ (vòng B–C) bỏ |
| Tóm tắt chương | 1 068 | 450 | 5–8 gạch có công thức và số hiệu (GC-RL-3), rồi "**Câu hỏi ôn cuối chương.**"; một câu nối ra (Bài 07 cần xấp xỉ hàm) |
| Bài tập củng cố | 564 + 510 + 961 | 900 | sáu bài mới trên xe đua (mục 7); Bài tập 06.1–06.13 cũ bỏ |
| Hướng dẫn đọc thêm và tài liệu tham khảo | 438 | 300 | giữ nguồn có tệp; Watkins và Dayan (1992), Singh và cộng sự (2000) vai b ghi có tệp hay không (`phan-tich-nguon.md` mục 3) |
| **Phần chính** | **21 739** | **≈ 12 950** | |

**Cắt hẳn** (không chuyển sang Đọc thêm):
- dãy năm ô A–E (27 lần trong ghi chú, 12 trong deck) và mọi ví dụ, bài tập trên nó (Ví dụ 06.1–06.12, 06.14, 06.15 cũ; Bài tập 06.1, 06.3, 06.4, 06.5, 06.10, 06.11 cũ);
- tàu đổ bộ một chuyển (Ví dụ 06.13, Bài tập 06.12, 06.13 cũ); Bài tập 06.2, 06.6–06.9 cũ (thay bằng bài trên xe đua, ý của 06.9 cũ chuyển vào Tình huống 06.2);
- phần trùng Bài 02–05: Nhận xét 06.5 cũ (toán tử $T_\pi$), đoạn tiên quyết dài về $T_\pi$, $T_*$ (giữ một câu và số hiệu);
- nhãn "Điều kiện áp dụng." (GC-RL-7) và nhãn "**Bước k**" trong chứng minh (GC-RL-20);
- hình `chapter-structure.svg` (nhãn "Mục 1–5") và chú thích dài của nó.

**Đọc thêm** (`<!-- note-collapsed -->` + `## Đọc thêm: Khởi đầu thăm dò, ý chứng minh hội tụ và học khác chính sách có trọng số`, ≈ 2 650 từ):

| Tiểu mục | Nội dung | Từ |
|---|---|---:|
| Monte Carlo với khởi đầu thăm dò | mỗi lượt bắt đầu ở một cặp chọn ngẫu nhiên với xác suất dương; không dùng được khi không chọn được trạng thái đầu (xe đua luôn bắt đầu ở Mát); hội tụ là câu hỏi mở (Sutton và Barto §5.3, tr. in 99; Tsitsiklis 2002, vai b kiểm tệp); cần cho Bài tập 06.8 (Sutton và Barto Bài tập 5.4) | 400 |
| Khi các giả thiết không thỏa | $\gamma=1$ (đường đi ngắn nhất ngẫu nhiên, Bertsekas và Tsitsiklis 1996 §2.2, §5.6, vai b kiểm tệp); mất tính Markov khi gộp ô | 300 |
| Dự đoán TD(0) khác chính sách | Định nghĩa 06.27 (tỉ số lấy mẫu quan trọng, điều kiện hỗ trợ), Mệnh đề 06.28 (từ Định nghĩa 06.24, Mệnh đề 06.25 cũ; Bài 07, 10 dẫn 06.24) | 500 |
| Sai số khi đánh giá một chính sách cố định | Mệnh đề 06.29 (chặn Hoeffding, deck nguồn tr. 29; Bài 11 dẫn 06.26 cũ), Nhận xét 06.30 | 450 |
| Ý chứng minh hội tụ của Q-learning (đặt sau hai tiểu mục trên để giữ số 06.27–06.30 mà Bài 07–11 dẫn) | Mệnh đề 06.31 (toán tử Bellman tối ưu trên bảng $Q$: $(T_*^{Q}Q)(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\max_{a'}Q(s',a')$; "Kết luận:" $\lVertT_*^{Q}Q-T_*^{Q}Q'\rVert_\infty\le\gamma\lVert Q-Q'\rVert_\infty$ theo chuẩn cực đại trên cặp, và $q_*$ là điểm bất động duy nhất (Hệ quả 03.18, Định lý 04.4); chứng minh một dòng: Mệnh đề 04.21(a) cho $\lvert\max_{a'}Q(s',a')-\max_{a'}Q'(s',a')\rvert\le\lVert Q-Q'\rVert_\infty$ ở từng $s'$); cập nhật = $(T_*^{Q}Q)(s,a)-Q(s,a)$ cộng nhiễu kỳ vọng $0$; Robbins–Monro theo cặp tắt nhiễu; nối Đọc thêm của Bài 05 (xấp xỉ ngẫu nhiên); vì sao Sarsa cần thêm GLIE (mục tiêu kỳ vọng là toán tử của $\pi_t$ trên $Q$, chỉ tiến về $T_*^{Q}$ khi $\pi_t$ tham lam dần) | 750 |
| Thiên lệch cực đại | một đoạn: $\mathbb E[\max_aQ]\ge\max_a\mathbb E[Q]$; Sutton và Barto §6.7, Ví dụ 6.7 (tr. in 134–135); Bài 09 dùng | 250 |

## 5. Bảng thuật ngữ Việt–Anh (VP-RL-11: tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu)

| Tiếng Việt | Tiếng Anh | Lần đầu | Ghi chú |
|---|---|---|---|
| điều khiển (tìm chính sách) | control | đoạn dẫn, A07 | Nhận xét 02.17 |
| phi mô hình | model-free | đoạn dẫn, A01 | Định nghĩa 01.15 |
| điều khiển phi mô hình | model-free control | Định nghĩa 06.1 | tên bài |
| giá trị hành động; hàm giá trị hành động | action value; action-value function | Kiến thức tiên quyết | Định nghĩa 02.15 |
| bảng giá trị hành động ước lượng | estimated action-value table | Định nghĩa 06.4 | ký hiệu $Q$; $q_\pi$, $q_*$ cho giá trị thật |
| chính sách tham lam | greedy policy | Kiến thức tiên quyết | Định nghĩa 03.16 |
| thăm dò; khai thác | exploration; exploitation | §2.2 | |
| chính sách ε-tham lam | ε-greedy policy | Định nghĩa 06.5, A03 | |
| chính sách ε-mềm | ε-soft policy | Định nghĩa 06.6 | |
| đồng hạng (các hành động cực đại) | ties | Định nghĩa 06.5 | quy ước chia đều như notebook ô 18 |
| chính sách ε-mềm tốt nhất | best ε-soft policy | Nhận xét 06.8 | Sutton và Barto §5.4 |
| lặp chính sách tổng quát | generalized policy iteration (GPI) | Kiến thức tiên quyết | Định nghĩa 04.25 |
| điều khiển Monte Carlo | Monte Carlo control | Thuật toán 06.9 | giữ "Monte Carlo" (tên riêng) |
| khởi đầu thăm dò | exploring starts | §2.2 (một câu), Đọc thêm | Sutton và Barto §5.3 |
| tham lam trong giới hạn với thăm dò vô hạn | greedy in the limit with infinite exploration (GLIE) | Định nghĩa 06.11 | giữ "GLIE" sau lần đầu |
| Sarsa | Sarsa (state–action–reward–state–action) | Thuật toán 06.14 | giữ tên riêng; một câu giải thích tên theo bộ năm |
| mục tiêu Sarsa; sai số TD | Sarsa target; TD error | Định nghĩa 06.13 | "sai số TD" thay "sai lệch Sarsa" của bản cũ |
| học cùng chính sách; học khác chính sách | on-policy learning; off-policy learning | Định nghĩa 06.20 | |
| chính sách hành vi; chính sách đích | behavior policy; target policy | Định nghĩa 06.20 | GC-RL-23 gọi "chính sách mục tiêu"; bản này giữ "chính sách đích" của ghi chú cũ và Bài 07, 08 (Định nghĩa 06.14 cũ được Bài 07, 08 dẫn với tên này), tránh trùng với "mục tiêu cập nhật" (mục 8, rủi ro 11) |
| Q-learning; mục tiêu Q-learning | Q-learning; Q-learning target | Định nghĩa 06.21 | giữ tên riêng |
| mục tiêu cực đại | max target | §4.2 | |
| độ phủ (mọi cặp được cập nhật vô hạn lần) | coverage | Nhận xét 06.16 | |
| điều kiện Robbins–Monro theo cặp | per-pair Robbins–Monro conditions | Định nghĩa 06.17 | |
| Sarsa kỳ vọng | Expected Sarsa | Nhận xét 06.26 | |
| thiên lệch cực đại | maximization bias | Nhận xét 06.26, Đọc thêm | Bài 09 |
| tỉ số lấy mẫu quan trọng | importance sampling ratio | Đọc thêm | Bài 10 dẫn |
| bộ năm; bộ bốn | quintuple; quadruple | Thuật toán 06.14, Định nghĩa 06.21 | $(S_t,A_t,R_{t+1},S_{t+1},A_{t+1})$ |
| lượt bị cắt ngắn; trạng thái kết thúc | truncated episode; terminal state | Kiến thức tiên quyết | Định nghĩa 02.3 |
| mã hóa ô xếp | tile coding | §1.3 | chỉ trong câu ứng dụng; Bài 07 định nghĩa |

## 6. Bảng số hiệu cũ → mới

### 6.1 Khối có số (một bộ đếm cho Định nghĩa/Định lý/Mệnh đề/Bổ đề/Hệ quả/Nhận xét/Thuật toán)

| Mới | Khối | Mục | Cũ |
|---|---|---|---|
| Định nghĩa 06.1 | Bài toán điều khiển phi mô hình | §1.1 | mới |
| Nhận xét 06.2 | Mốc so sánh: tham lam không thăm dò | §1.2 | mới (Nhận xét 06.2 cũ "Vòng B–C" bỏ) |
| Nhận xét 06.3 | Cải thiện theo giá trị hành động không đọc hàm động lực (Định lý 04.14 đọc theo $q_\pi$) | §2.1 | mới; thay Nhận xét 06.5 cũ (nhắc lại $T_\pi$, bỏ) |
| Định nghĩa 06.4 | Bảng giá trị hành động ước lượng | §2.1 | Định nghĩa 06.1 |
| Định nghĩa 06.5 | Chính sách ε-tham lam | §2.2 | Định nghĩa 06.3 |
| Định nghĩa 06.6 | Chính sách ε-mềm | §2.2 | Định nghĩa 06.4 |
| Mệnh đề 06.7 | Cải thiện chính sách ε-tham lam | §2.3 | Mệnh đề 06.6 |
| Nhận xét 06.8 | Chính sách ε-mềm tốt nhất và giá của thăm dò | §2.3 | Nhận xét 06.7 (viết lại) |
| Thuật toán 06.9 | Điều khiển Monte Carlo lần ghé đầu, MC-ĐIỀU-KHIỂN | §2.4 | Thuật toán 06.9; Định nghĩa 06.8 gộp vào |
| Nhận xét 06.10 | Lượt, ngân sách và lượt bị cắt trong điều khiển Monte Carlo | §2.5 | Nhận xét 06.10 |
| Định nghĩa 06.11 | Tham lam trong giới hạn với thăm dò vô hạn (GLIE) | §2.6 | Định nghĩa 06.18 |
| Nhận xét 06.12 | Điểm dừng với ε cố định, hội tụ với GLIE và chi phí của điều khiển Monte Carlo | §2.6 | Nhận xét 06.23 |
| Định nghĩa 06.13 | Mục tiêu Sarsa và sai số TD | §3.1 | Định nghĩa 06.11 |
| Thuật toán 06.14 | Sarsa dạng bảng | §3.2 | Thuật toán 06.12 |
| Nhận xét 06.15 | Kết thúc lượt, cắt ngắn và hết ngân sách | §3.2 | Nhận xét 06.13 |
| Nhận xét 06.16 | Giả thiết nền của các định lý hội tụ | §3.4 | Nhận xét 06.20 |
| Định nghĩa 06.17 | Điều kiện Robbins–Monro theo cặp | §3.4 | Định nghĩa 06.19 |
| Định lý 06.18 | Hội tụ của Sarsa dạng bảng với GLIE | §3.4 | Định lý 06.22 |
| Nhận xét 06.19 | Sarsa với ε cố định; chi phí | §3.4 | mới (một phần gạch "Bỏ GLIE" của §5.4 cũ) |
| Định nghĩa 06.20 | Chính sách hành vi, chính sách đích; học cùng và khác chính sách | §4.1 | Định nghĩa 06.14 |
| Định nghĩa 06.21 | Mục tiêu Q-learning | §4.2 | Định nghĩa 06.15 |
| Thuật toán 06.22 | Q-learning dạng bảng | §4.3 | Thuật toán 06.16 |
| Nhận xét 06.23 | Q-learning một bước và dữ liệu hành vi | §4.3 | Nhận xét 06.17 |
| Định lý 06.24 | Hội tụ của Q-learning dạng bảng | §4.5 | Định lý 06.21 |
| Nhận xét 06.25 | Thành tích khi học và sau khi học | §4.5 | mới (thay câu đi men vách đá của §5.4 cũ) |
| Nhận xét 06.26 | Một khung mục tiêu: Sarsa, Sarsa kỳ vọng, Q-learning; thiên lệch cực đại | §4.5 | mới |
| Định nghĩa 06.27 | Tỉ số lấy mẫu quan trọng và điều kiện hỗ trợ | Đọc thêm | Định nghĩa 06.24 |
| Mệnh đề 06.28 | Kỳ vọng có điều kiện của gia số TD(0) khác chính sách | Đọc thêm | Mệnh đề 06.25 |
| Mệnh đề 06.29 | Chặn Hoeffding cho đánh giá một chính sách cố định | Đọc thêm | Mệnh đề 06.26 |
| Nhận xét 06.30 | Độ rộng của lợi tức và trường hợp $\gamma=1$ | Đọc thêm | Nhận xét 06.27 |
| Mệnh đề 06.31 | Tính co của toán tử Bellman tối ưu trên bảng $Q$ | Đọc thêm | mới (thay cách dẫn thẳng Mệnh đề 04.21, vốn phát biểu cho $V$) |
| — | (bỏ) Lần ghé đầu tiên của cặp và bộ đếm | — | Định nghĩa 06.8 → một câu trong Thuật toán 06.9 (Định nghĩa 05.3 áp cho cặp) |
| — | (bỏ) Vòng B–C; nhắc lại toán tử Bellman | — | Nhận xét 06.2, 06.5 |

**Ví dụ** (bộ đếm riêng): 06.1 xe đua khi hàm động lực bị che, hai lượt; 06.2 bảng $V$ không chọn được hành động; 06.3 tham lam không thăm dò kẹt ở $\pi_{\mathrm{ch}}$; 06.4 $q_{\pi_{\mathrm{deu}}}$ và chính sách tham lam; 06.5 ε-tham lam trên xe đua (hai ví dụ, phi ví dụ); 06.6 lặp chính sách ε-mềm; 06.7 một cập nhật Monte Carlo; 06.8 chạy tay MC-ĐIỀU-KHIỂN; 06.9 lịch $\varepsilon_n(s)=1/N(s)$ và $1/N(s)^2$; 06.10 một bước Sarsa; 06.11 chạy tay Sarsa; 06.12 điểm dừng của Sarsa với $\varepsilon=\tfrac12$ và $\tfrac23$; 06.13 một bước Q-learning; 06.14 chạy tay Q-learning cạnh Sarsa; 06.15 thành tích khi học và sau khi học; 06.16 ba mục tiêu trên cùng bảng. Ví dụ 06.k cũ không được dẫn ngoài Bài 06 (đã kiểm bằng `refs.py`).

**Tình huống:** 06.1 Sarsa và Q-learning trên Lunar Lander (giữ số); 06.2 lịch thăm dò và bước học của notebook không thỏa giả thiết hội tụ (mới; 06.2 cũ "Vòng B–C" bỏ). Không bài nào khác dẫn Tình huống 06.k.

**Bài tập:** ghi chú 06.1–06.6 (Bài tập củng cố), `exercises.md` 06.7–06.13 (mục 7). Không bài nào khác dẫn Bài tập 06.k (kiểm bằng `refs.py`).

### 6.2 Tham chiếu "06.k" trong Bài 07–13 (58 dòng; Bài 12, 13, notebook và `index.html` không có)

Lấy bằng `scratchpad/lec06/g1a/refs.py 06 07 … 13` (ghi chú, bài tập, notebook, deck; kết quả ở `refs06_out.tsv`); đối chiếu `grep -rnE '(^|[^0-9.])06\.[0-9]+'` trên cùng phạm vi trừ notebook cho cùng 58 dòng. Bài 01–05 mới không có chỗ dẫn 06.k. Cột cuối là số mới dự kiến; vai đồng bộ (G6) sửa từng dòng sau khi ghi chú Bài 06 chốt số. Viết tắt chỉ dùng trong bảng: Đ định nghĩa, ĐL định lý, MĐ mệnh đề, NX nhận xét, TT thuật toán.

| Tệp | Dòng | Số cũ → số mới |
|---|---|---|
| `materials/lec-07/lecture-note.md` | 28 | Đ 06.19 → Đ 06.17 |
|  | 29 | Đ 06.3 → Đ 06.5; Đ 06.11 → Đ 06.13; Đ 06.14 → Đ 06.20; Đ 06.15 → Đ 06.21 |
|  | 30 | Đ 06.24 → Đ 06.27 |
|  | 31 | Đ 06.18 → Đ 06.11; Đ 06.19 → Đ 06.17; ĐL 06.21 → ĐL 06.24; ĐL 06.22 → ĐL 06.18 |
|  | 90 | ĐL 06.21 → ĐL 06.24 |
|  | 1105 | Đ 06.1 → Đ 06.4 |
|  | 1143 | Đ 06.3 → Đ 06.5 |
|  | 1166 | Đ 06.11 → Đ 06.13 |
|  | 1226 | ĐL 06.22 → ĐL 06.18 |
|  | 1319 | Đ 06.15 → Đ 06.21; ĐL 06.21 → ĐL 06.24 |
|  | 1384 | ĐL 06.21 → ĐL 06.24 |
|  | 1458 | Đ 06.14 → Đ 06.20 |
|  | 1467 | ĐL 06.21 → ĐL 06.24 |
|  | 1500 | Đ 06.24 → Đ 06.27 |
| `materials/lec-08/lecture-note.md` | 21 | Đ 06.15 → Đ 06.21; TT 06.16 → TT 06.22 |
|  | 31 | Đ 06.3 → Đ 06.5; Đ 06.14 → Đ 06.20; NX 06.17 → NX 06.23 |
|  | 32 | Đ 06.19 → Đ 06.17; ĐL 06.21 → ĐL 06.24 |
|  | 83 | TT 06.16 → TT 06.22 |
|  | 979 | ĐL 06.21 → ĐL 06.24 |
|  | 1152 | TT 06.16 → TT 06.22 |
|  | 1164 | TT 06.16 → TT 06.22 |
|  | 1174 | ĐL 06.21 → ĐL 06.24 |
|  | 1178 | ĐL 06.21 → ĐL 06.24; Đ 06.19 → Đ 06.17 |
|  | 1188 | ĐL 06.21 → ĐL 06.24 |
|  | 1603 | Đ 06.3 → Đ 06.5; Đ 06.14 → Đ 06.20; Đ 06.15 → Đ 06.21; Đ 06.19 → Đ 06.17; TT 06.16 → TT 06.22; NX 06.17 → NX 06.23; ĐL 06.21 → ĐL 06.24 |
| `lecture-08-deep-q-learning.html` | 31 | Đ 06.3 → Đ 06.5; Đ 06.14 → Đ 06.20; Đ 06.15 → Đ 06.21; NX 06.17 → NX 06.23 |
|  | 39 | Đ 06.19 → Đ 06.17; ĐL 06.21 → ĐL 06.24 |
|  | 50 | Đ 06.3 → Đ 06.5; ĐL 06.21 → ĐL 06.24 |
|  | 167 | Đ 06.15 → Đ 06.21 |
|  | 178 | Đ 06.15 → Đ 06.21 |
|  | 237 | NX 06.17 → NX 06.23 |
|  | 490 | ĐL 06.21 → ĐL 06.24 |
|  | 576 | TT 06.16 → TT 06.22 |
|  | 585 | ĐL 06.21 → ĐL 06.24 |
| `materials/lec-09/lecture-note.md` | 27 | ĐL 06.21 → ĐL 06.24 |
|  | 123 | ĐL 06.21 → ĐL 06.24 |
|  | 415 | ĐL 06.21 → ĐL 06.24 |
| `materials/lec-10/lecture-note.md` | 26 | Đ 06.24 → Đ 06.27 |
|  | 1094 | Đ 06.24 → Đ 06.27 |
|  | 2157 | Đ 06.24 → Đ 06.27 |
| `lecture-10-trpo-va-ppo.html` | 632 | Đ 06.24 → Đ 06.27 |
| `materials/lec-11/lecture-note.md` | 26 | Đ 06.3 → Đ 06.5; Đ 06.15 → Đ 06.21; Đ 06.19 → Đ 06.17; TT 06.16 → TT 06.22; NX 06.20 → NX 06.16; ĐL 06.21 → ĐL 06.24 |
|  | 27 | MĐ 06.26 → MĐ 06.29 |
|  | 29 | MĐ 06.26 → MĐ 06.29 |
|  | 81 | Đ 06.19 → Đ 06.17; NX 06.20 → NX 06.16; ĐL 06.21 → ĐL 06.24 |
|  | 136 | ĐL 06.21 → ĐL 06.24 |
|  | 220 | Đ 06.19 → Đ 06.17 |
|  | 230 | NX 06.20 → NX 06.16 |
|  | 234 | ĐL 06.21 → ĐL 06.24 (ba lần); TT 06.16 → TT 06.22; NX 06.20 → NX 06.16; Đ 06.19 → Đ 06.17 |
|  | 237 | ĐL 06.21 → ĐL 06.24 |
|  | 1545 | TT 06.16 → TT 06.22 |
|  | 1776 | Đ 06.19 → Đ 06.17 |
| `lecture-11-lap-ke-hoach-dua-tren-mo-hinh.html` | 78 | ĐL 06.21 → ĐL 06.24 |
|  | 85 | ĐL 06.21 → ĐL 06.24 (hai lần); NX 06.20 → NX 06.16; Đ 06.19 → Đ 06.17 (hai lần) |
|  | 281 | NX 06.20 → NX 06.16; ĐL 06.21 → ĐL 06.24 (hai lần) |
|  | 318 | Đ 06.19 → Đ 06.17 (hai lần) |
|  | 445 | MĐ 06.26 → MĐ 06.29 |
|  | 720 | TT 06.16 → TT 06.22 |

Đọc cả câu khi sửa (vai G6): các dòng đầu chương (lec-07:28–31, lec-08:21, 31–32, lec-10:26, lec-11:26–29) là đoạn tiên quyết nêu lại nội dung; Nhận xét 06.16 mới không còn câu "dãy năm ô"; Định nghĩa 06.27 và Mệnh đề 06.29 nằm ở Đọc thêm (vùng thu gọn), câu dẫn ở Bài 10, 11 nên nói "(Đọc thêm của Bài 06)" hay giữ số là đủ (mục 8, rủi ro 12). Ngoài bảng: notebook Bài 06 dẫn mục của ghi chú cũ (ô 15 "mục 2.1", ô 18 "mục 2.3, 2.5", ô 20 "mục 6…", ô 22 "mục 4.4", ô 24 "mục 4.5", ô 28 "mục 4.4–4.7", ô 29 "mục 5.3, 5.6", ô 31 "mục 5.4", ô 33 "mục 5.1–5.7", ô 54 "mục 6.4", ô 56 "mục 6.1–6.5"); các số này đã lệch với ghi chú hiện tại và sẽ lệch tiếp với ghi chú mới. Không sửa notebook trong lượt này (bản giao việc), ghi vào `de-xuat-tac-gia-*.md` danh sách ô cần đổi số mục.

### 6.3 Tham chiếu 01.k–05.k trong Bài 06 hiện có (42 dòng; để kiểm khi viết lại)

Lấy bằng `refs.py 0k 06` (kết quả `refs0105_in06.tsv`). Mọi số đã đối chiếu với danh sách khối của ghi chú mới Bài 01–05 (`grep '^::: '`): đúng nội dung ở mọi dòng. Ghi chú mới viết lại các câu này; danh sách dùng để kiểm số còn đúng nghĩa.

| Tệp | Dòng | Số | Kiểm |
|---|---|---|---|
| ghi chú | 21 | Định nghĩa 02.4, 02.7, 02.8, 02.9, 03.8; Mệnh đề 02.10(b) | đúng; dòng mới chỉ giữ 02.8, 02.9, 02.10 |
| | 22 | Định nghĩa 02.7, 02.14, 02.15; Bổ đề 03.2(c), (d); Mệnh đề 03.3, 03.4 | đúng (03.2 có (a)–(d)) |
| | 23 | Định nghĩa 04.1, 04.2; Mệnh đề 04.3; Hệ quả 04.5 | đúng; dòng mới bỏ (Bài 06 không dùng $T_\pi$ ngoài Nhận xét 06.3) |
| | 24 | Định nghĩa 03.16; Định lý 04.14 | đúng |
| | 25 | Định nghĩa 03.14, 04.20; Hệ quả 03.18; Mệnh đề 04.21; Định lý 04.18, 04.29 | đúng (04.18(c): có chính sách tất định tối ưu; 04.29: chính sách phụ thuộc lịch sử) |
| | 26 | Định nghĩa 05.3, 05.5; Mệnh đề 05.6; Thuật toán 05.9 | đúng (đã đồng bộ ở G6 Bài 05) |
| | 27 | Định nghĩa 05.7, 05.16; Thuật toán 05.18 | đúng |
| | 28 | Định lý 05.23; Bài tập 05.4 (hai lần) | đúng |
| | 86 | Định lý 04.14; Thuật toán 05.9, 05.18 | đúng |
| | 149 | Định nghĩa 02.15 | đúng; thuộc dãy năm ô (bỏ) |
| | 175 | Định nghĩa 03.14; Hệ quả 03.18; Mệnh đề 03.3; Định lý 04.18(c) | đúng; thuộc Định nghĩa 06.1 cũ |
| | 280, 301, 357, 397, 408 | Định nghĩa 03.16; Định lý 04.14 | đúng; dùng ở §2.1–2.3 mới (Nhận xét 06.3, Mệnh đề 06.7) |
| | 325, 334 | Định nghĩa 04.1; Mệnh đề 04.3; Hệ quả 04.5 | đúng; thuộc Nhận xét 06.5 cũ (bỏ) |
| | 384, 386 | Mệnh đề 03.4, 03.3 | đúng |
| | 456, 487, 499, 501, 585, 604 | Thuật toán 05.9; Định nghĩa 05.3; Mệnh đề 05.6 | đúng |
| | 629, 699 | Định nghĩa 05.16, 03.8; Định lý 05.23 | đúng (03.8: ma trận chuyển và vector phần thưởng của chính sách) |
| | 1033, 1102, 1133 | Định lý 05.23 | đúng |
| | 1043, 1045, 1047 | Hệ quả 03.18; Mệnh đề 04.21(a), (c) | đúng (04.21 có (a)–(c)); dùng ở Đọc thêm (ý chứng minh Q-learning) |
| | 1207, 1529 | Bài tập 05.4 | đúng |
| | 1519 | Định nghĩa 03.14; Mệnh đề 03.3 | đúng; thuộc Bài tập 06.8 cũ (bỏ) |
| `exercises.md` | 146 | Mệnh đề 05.6 | đúng |

Số mới của Bài 01–05 cần dùng thêm (chưa có trong Bài 06 cũ): Định nghĩa 01.11, 01.12, 01.15, 01.19; Tình huống 01.3, 01.6; Định nghĩa 02.1, 02.3; Ví dụ 02.2; Nhận xét 02.12, 02.17; Hệ quả 03.6; Ví dụ 03.1; Thuật toán 04.15; Định nghĩa 04.25; Định nghĩa 05.2; Ví dụ 05.1, 05.8; Nhận xét 05.19.

## 7. Bài tập

**Ghi chú, "Bài tập củng cố"** (dựng trên xe đua, có gợi ý và lời giải; số đã tính ở mục 3; BT9 cho phép vì là bài của ghi chú, không thuộc `exercises.md`):

| Số | Mức | Đề | Mạch | Số đã tính |
|---|---|---|---|---|
| 06.1 | nhận biết | Với $\varepsilon=\tfrac12$: phân phối ε-tham lam ở Mát theo ba bảng ($Q(\mathrm M,\cdot)=(0;\tfrac74)$, $(0;0)$, $(\tfrac78;\tfrac12)$); với $\varepsilon=0$ và $\varepsilon=1$; xếp bốn chính sách $\pi_1$, $\pi_{\mathrm{deu}}$, $(0{,}4;0{,}6)$, $(0{,}1;0{,}9)$ vào ε-mềm hay không, có lý do | 2 | $(\tfrac14;\tfrac34)$, $(\tfrac12;\tfrac12)$, $(\tfrac34;\tfrac14)$; $\varepsilon=0$: tham lam, $\varepsilon=1$: $\pi_{\mathrm{deu}}$; ε-mềm: $\pi_{\mathrm{deu}}$, $(0{,}4;0{,}6)$; không: $\pi_1$, $(0{,}1;0{,}9)$ vì $0<\tfrac14$, $0{,}1<\tfrac14$ |
| 06.2 | tính toán | Từ $v_{\pi_{\mathrm{deu}}}$ tính $q_{\pi_{\mathrm{deu}}}$ (Mệnh đề 03.3), lập $\pi'$ ε-tham lam với $\varepsilon=\tfrac12$, kiểm bất đẳng thức của Mệnh đề 06.7 ở hai trạng thái, giải $v_{\pi'}$ và so | 2 | $q=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$; $\tfrac{53}{34}\ge\tfrac{24}{17}$, $-\tfrac{41}{17}\ge-\tfrac{84}{17}$; $v_{\pi'}=(\tfrac{116}{57};-\tfrac{32}{19})$ |
| 06.3 | tính toán | Điều khiển Monte Carlo lần ghé đầu với $\alpha=\tfrac12$ trên lượt 1, 2; so với $1/N$; chính sách ε-tham lam sau mỗi lượt; một câu về mọi lần ghé | 2 | $\alpha=\tfrac12$: $(0;\tfrac78;-\tfrac14;-5)$ rồi $(-\tfrac14;-\tfrac{17}{16};-\tfrac14;-\tfrac{15}2)$; $1/N$: $(-\tfrac12;-\tfrac58;-\tfrac12;-10)$; mọi lần ghé $1/N$: $(-\tfrac12;-\tfrac{17}{12};-\tfrac12;-10)$ |
| 06.4 | tính toán | Sarsa và Q-learning, $\alpha=\tfrac12$, với lượt 2 rồi lượt 1; so với thứ tự thuận; phân phối ε-tham lam ở Mát sau cùng | 3, 4 | Sarsa $(\tfrac12;\tfrac12;\tfrac78;-\tfrac{15}2)$, đồng hạng ở Mát: $(\tfrac12;\tfrac12)$; Q-learning $(\tfrac12;\tfrac{63}{32};\tfrac78;-\tfrac{15}2)$, $(\tfrac14;\tfrac34)$ |
| 06.5 | chứng minh | (a) với lịch $\varepsilon_n(s)=1/n$ ở lần ghé thứ $n$ của $s$, xác suất không thử hành động không tham lam từ lần ghé $n_0$ trở đi bằng $0$; với $1/n^2$, số lần thử kỳ vọng hữu hạn; (b) $\varepsilon$ cố định vi phạm điều kiện nào của GLIE; (c) lịch của notebook ($\varepsilon$ giảm tuyến tính về $0{,}05$, bước học sàn $0{,}05$) vi phạm giả thiết nào của Định lý 06.18, 06.24 | 2, 3 | $\prod_{n\ge n_0}(1-\tfrac1{2n})\le e^{-\sum_{n\ge n_0}1/(2n)}=0$; $\sum\tfrac1{2n^2}=\tfrac{\pi^2}{12}$; khối tham lam $0{,}9625\not\to1$; $\sum0{,}05^2=\infty$ |
| 06.6 | vận dụng (tổng hợp, lời giải trên deck D13–D14) | $\varepsilon=\tfrac23$ cố định: điểm dừng của Sarsa và của Q-learning, chính sách tham lam theo mỗi điểm dừng, thành tích của hành vi khi học và của chính sách tham lam sau khi tắt thăm dò | 4 | Sarsa: $q=(\tfrac{33}{17};\tfrac{30}{17};\tfrac{13}{17};-10)$, $\pi_{\mathrm{ch}}$; Q-learning: $q_*$, $\pi_1$; khi học $\tfrac{32}{17}$ và $\tfrac{34}{19}$; sau khi học $2$ và $\tfrac72$ |

**`exercises.md`** (BT-RL-1: chỉ bài của Sutton và Barto; số nối tiếp 06.7; dữ liệu nêu lại trong đề; giữ lời giải cũ đã rà khi nội dung không đổi, sửa số hiệu và dẫn chiếu; trang in đã kiểm trên tệp PDF, trang in = trang PDF − 22):

| Số | Nguồn | Trang in | Mức | Dữ liệu | Mạch | Cũ |
|---|---|---:|---|---|---|---|
| 06.7 | S–B 5.3 | 97 | nhận biết | sơ đồ dự phòng Monte Carlo cho $q_\pi$ | 2 | 06.14 |
| 06.8 | S–B 5.4 | 99 | tính toán | sửa mã giả Monte Carlo khởi đầu thăm dò sang trung bình gia tăng; dữ liệu và mã giả nêu lại trong đề (Đọc thêm có mô tả) | 2 | 06.16 |
| 06.9 | S–B 6.8 | 129 | chứng minh | sai số Monte Carlo của giá trị hành động là tổng chiết khấu các sai số TD của Sarsa (bảng cố định), như Mệnh đề 05.17 | 3 | 06.17 |
| 06.10 | S–B 6.11 | 132 | nhận biết | vì sao Q-learning là phương pháp khác chính sách | 4 | 06.15 |
| 06.11 | S–B 6.12 | 132 | tính toán | Q-learning và Sarsa khi hành động được chọn tham lam: có trùng nhau không | 4 | 06.18 |
| 06.12 | S–B 6.9 | 131 | vận dụng [Lập trình] | lưới gió với nước đi của quân vua (dữ kiện Ví dụ 6.5, tr. in 130) | 3 | 06.19 |
| 06.13 | S–B 6.10 | 131 | vận dụng [Lập trình] | lưới gió với gió ngẫu nhiên, nước đi của quân vua | 3 | mới |

Không dùng: S–B 5.1, 5.2 (Bài 05: Bài tập 05.7), 5.5, 5.9 (Bài 05), 5.6–5.8, 5.10–5.15 (lấy mẫu quan trọng, điều khiển Monte Carlo khác chính sách; ngoài phạm vi chính, Đọc thêm chỉ có dự đoán), 6.7 (TD khác chính sách có trọng số; ngoài mục tiêu học tập), 6.13 (Sarsa kỳ vọng kép, Bài 09), 6.14 (trạng thái sau hành động, §6.8). Mục tiêu 2 (xác suất ε-tham lam) và mục tiêu 6 (kiểm giả thiết hội tụ) không có bài Sutton và Barto phù hợp: dựa vào Bài tập 06.1, 06.5 của ghi chú (BT9; ghi lý do vào `review-log.md`).

**Deck:** "Bài tập: …" cuối mạch 2 (06.2), mạch 3 (06.4); bài tổng hợp 06.6 có lời giải ở D13–D14. Trang E06 xếp 06.1, 06.3, 06.5 và 06.7–06.13 theo mạch ở hai bảng trên.

## 8. Rủi ro và việc KN phải quyết

1. **Bố cục: mạch 2 dài 19 trang.** NT-RL-14 đặt tính chất (bước 4) và thuật toán chính (bước 5–8) chung một mạch. Tính chất của Bài 06 nặng (giá trị hành động, ε-tham lam, ε-mềm, Mệnh đề 06.7, lặp chính sách ε-mềm), nên mạch 2 dài hơn mạch 2 của Bài 05 (16 trang). Phương án khác: tách "2. Giá trị hành động và thăm dò" (B00–B09) và "3. Điều khiển Monte Carlo" (B10–B18), thành sáu mạch.
   KN: giữ năm mạch theo NT-RL-14 (bố cục chuẩn, câu hỏi trung tâm có một mạch tính chất); chỉ tách nếu vòng chấm storyboard toàn bài trừ điểm "mạch dẫn dắt" vì độ dài mạch 2.
2. **Hai lượt chọn sẵn, cả hai kết thúc sớm bằng $-10$.** Mọi bảng đều thấp hơn $q_*$; Monte Carlo sau lượt 2 và Sarsa sau lượt 2 chọn chậm ở Mát. Sinh viên có thể nghĩ thuật toán "sai". Kế hoạch: ghi chú nói "hai lượt quan sát được" như Bài 05; B16 và C05 nói rõ nguyên nhân (hai lượt, một bước thăm dò nhận $-10$); điểm dừng có số (B09, C09, D09) cho thấy đích đúng.
   KN: giữ lượt 1, lượt 2 của Bài 05 (G1b 9.6 cùng kết luận; lượt sinh bằng hạt giống dài và mẫu số $2^k$).
3. **Hai giá trị $\varepsilon$ trong một bài.** Chạy tay dùng $\varepsilon=\tfrac12$ (xác suất $\tfrac34$, $\tfrac14$); so sánh an toàn–tối ưu cần $\varepsilon>\tfrac6{11}$, nên dùng $\varepsilon=\tfrac23$ (mẫu số 17, 19). Ở $\varepsilon=\tfrac12$, Sarsa và Q-learning có cùng chính sách tham lam ở điểm dừng.
   KN: dùng $\varepsilon=\tfrac23$ cho C09 (hai giá trị), D01, D09, D14 và Bài tập 06.6, mỗi trang ghi rõ "$\varepsilon=\tfrac23$ cố định"; ngưỡng $\tfrac6{11}$ một câu ở C09 với $q=(2;2;1;-10)$ (G1b 9.2). Không dùng $\varepsilon=\tfrac34$.
4. **Đi men vách đá (Sutton và Barto Ví dụ 6.6) chỉ còn một câu.** Xe đua với $\varepsilon=\tfrac23$ cho cùng hiện tượng có số đúng (G1b 9.2, 9.5; `sim_safe.py`). Rủi ro: người chấm hay người đọc quen hình vách đá.
   KN: chỉ một câu có nguồn ở D09 và Nhận xét 06.25 (GC25); không vẽ lại Hình 6.4; không thêm ví dụ phụ.
5. **Hội tụ của điều khiển Monte Carlo.** Deck nguồn tr. 26 phát biểu thành định lý không nguồn; Sutton và Barto tr. in 99 ghi là câu hỏi mở cho biến thể khởi đầu thăm dò; ghi chú cũ (Nhận xét 06.23) đã viết đúng. Mô phỏng (G1b 9.5) cho thấy Monte Carlo GLIE tiến tới $q_*$ trên xe đua.
   KN: Nhận xét 06.12 nêu (i) điểm dừng với $\varepsilon$ cố định là chính sách ε-mềm tốt nhất, có số; (ii) với GLIE: "Sutton và Barto không nêu định lý hội tụ cho điều khiển Monte Carlo ε-mềm với GLIE; với khởi đầu thăm dò, họ gọi hội tụ là câu hỏi mở (tr. in 99)", không viết "không có định lý" như sự thật của tài liệu (có kết quả từng phần sau Tsitsiklis 2002); (iii) không đưa số mô phỏng lên mặt trang. Ghi lệch P1 so với deck nguồn tr. 26 vào `review-log.md`.
6. **Số mô phỏng.** `sim_safe.py` và G1b 9.5 có số mô phỏng của học phần (không thuộc notebook). GC-RL-9 chỉ cho dùng số đã nhúng của notebook làm đường học; NT-RL-14 bước 8 không cho số không nguồn.
   KN: như Bài 05: chỉ ở ghi chú diễn giả, hoặc một câu ghi chú kèm "mô phỏng của học phần, hạt giống 0, 50 000 lượt" và script đặt ở `tools/courses/rl-plan/` (không ở repo); mặt trang chỉ dùng số đúng (phân số).
7. **Sarsa với $\varepsilon$ cố định "hội tụ".** Định lý 06.18 không phủ $\varepsilon$ cố định; nhận định "điểm dừng là $q$ của chính sách ε-mềm tốt nhất" là nói về điểm bất động của cập nhật kỳ vọng, không phải định lý hội tụ. G1b lưu ý: không viết $\tilde q_*$ của "môi trường mới" (Sutton và Barto tr. in 102), vì nó khác $q_{\tilde\pi}$ ở bước đầu.
   KN: Nhận xét 06.19 viết "nếu bảng ổn định thì …" (điều kiện nêu trên mặt trang C09), ký hiệu $q_{\tilde\pi}$; dẫn Sutton và Barto §5.4 cho lập luận lớp ε-mềm; mô phỏng chỉ ở ghi chú diễn giả.
8. **Câu hỏi có hiểu lầm cần nguồn (GC11, NT33).** B17 ("$\varepsilon$ là xác suất chọn hành động không tham lam"), C11 (dùng cực đại hay kỳ vọng thay hành động kế tiếp), D12 ("Q-learning cần GLIE", "Q-learning học giá trị của hành vi"). Nguồn đề nghị: Sutton và Barto Bài tập 6.11, 6.12 (tr. in 132) cho C11, D12; deck nguồn tr. 8 ("cần hiệu chỉnh… importance sampling", G1b lỗi 5–6) và tr. 19 cho D12; B17 chưa có nguồn.
   KN: B17 giữ câu hỏi nhưng phương án sai chỉ là lỗi tính (quên phần chọn đều, nhầm hành động tham lam), không gọi là hiểu lầm có nguồn; vai b bổ sung nguồn nếu tìm thấy (`phan-tich-nguon.md` mục 6).
9. **Ứng dụng.** Ba hệ thống: bay lượn (Reddy và cộng sự 2016, Sarsa một bước; Sutton và Barto §16.8, tr. in 455–456 nêu "one-step Sarsa"), bộ điều khiển bộ nhớ (Ipek và cộng sự 2008; §16.4, tr. in 434 "used Sarsa … tile coding"), DQN (Mnih và cộng sự 2015; §16.5, tr. in 436–441). Cả ba dùng xấp xỉ hàm hoặc ô gộp, không phải bảng thuần; Bài 01 đã có Tình huống 01.3 (DQN) và 01.6 (bay lượn).
   KN: giữ ba hệ thống, nói đúng dạng ("cập nhật Sarsa một bước", "mục tiêu Q-learning với mạng nơ-ron"), "Nhắc lại: Tình huống 01.3, 01.6" thay vì kể lại; số liệu hiệu năng chỉ khi G1b kiểm được trên tệp (mục 4 của `phan-tich-nguon.md`, chưa có lúc viết dàn ý); Ví dụ 5.3 blackjack (khớp chiến lược của Thorp trừ một nấc, Sutton và Barto tr. in 99–100) là ứng viên thứ tư cho Monte Carlo, một dòng ở §1.3.
10. **Màu `\tC`.** Bài 03–04 dùng `\tC` cho chính sách, Bài 05 cho mục tiêu $Y$. Bài 06 có $\pi_\varepsilon$ và $Y$ trên cùng trang listing.
    KN: `\tC` = $Y$ như Bài 05 (ba thuật toán chỉ khác $Y$); $\pi$, $b$, $\varepsilon$ không màu, phân biệt bằng `\underbrace` và chú giải (NT32).
11. **"Chính sách đích" hay "chính sách mục tiêu".** GC-RL-23 (ví dụ áp dụng cho Bài 06) viết "chính sách mục tiêu"; ghi chú Bài 06 cũ, Bài 07, 08, 10 viết "chính sách đích" (29 lần); "mục tiêu" đã dùng cho mục tiêu cập nhật $Y$.
    KN: giữ "chính sách đích (target policy)" để tránh hai nghĩa của "mục tiêu"; ghi vào `de-xuat-tac-gia-*.md` đề nghị sửa chữ trong GC-RL-23.
12. **Đánh số lại 58 dòng tham chiếu ở Bài 07–11** (mục 6.2). Định lý 06.21 (Q-learning) được dẫn nhiều nhất (≈ 30 lần) và đổi thành 06.24; Định nghĩa 06.24 (tỉ số lấy mẫu quan trọng, Bài 07, 10 dẫn) và Mệnh đề 06.26 (Hoeffding, Bài 11 dẫn) chuyển vào vùng Đọc thêm thu gọn với số 06.27, 06.29.
    KN: giao G6 sửa sau khi ghi chú chốt số; chấp nhận để Bài 10, 11 dẫn khối nằm ở Đọc thêm (GC-RL-21 chỉ cấm đặt kiến thức tiên quyết của mạch chính *của Bài 06* vào đó); notebook giữ nguyên, danh sách ô dẫn số mục cũ vào `de-xuat-tac-gia-*.md`.
13. **Khởi đầu thăm dò chỉ ở Đọc thêm, nhưng Bài tập 06.8 (Sutton và Barto 5.4) sửa mã giả của nó.** Mã giả nêu lại trong đề (BT-RL-1 cho phép dữ liệu nêu lại).
    KN: chấp nhận; §2.2 có một câu "khởi đầu thăm dò" (cách thăm dò khác, không dùng được khi lượt luôn bắt đầu ở Mát).
14. **Sarsa kỳ vọng: mức trình bày.** Kế hoạch chung không gọi tên; notebook ô 80 có `expected_sarsa_target` ở phần gợi mở; Sutton và Barto §6.6 coi nó tổng quát hóa Q-learning. Chạy tay quá một bước cho mẫu số 256 (G1b 9.3).
    KN: chỉ Nhận xét 06.26 và trang D10 (một mục tiêu trên cùng bảng, $\tfrac{73}{32}$), làm cặp tổng quát–riêng; không thuật toán, không chạy tay, không định lý.
15. **Mệnh đề 06.7: dấu bằng.** Kết luận "dấu bằng khi và chỉ khi $\pi$ là chính sách ε-mềm tốt nhất" dựa vào lập luận "môi trường mới" của Sutton và Barto tr. in 102–103; G1b lưu ý $\tilde q_*$ khác $q_{\tilde\pi}$.
    KN: phát biểu (a) $v_{\pi'}\ge v_\pi$ có chứng minh đủ; (b) phần "dấu bằng" thành một câu dẫn Sutton và Barto §5.4, kiểm bằng số trên xe đua (vòng 2 của Ví dụ 06.6 dừng), không chứng minh trong phần chính; vai độ chính xác kiểm câu này.
16. **Chi phí mỗi chuyển.** Sarsa đọc một ô $Q(S',A')$ nhưng phải lấy mẫu ε-tham lam (đọc cả hàng để tìm cực đại): $O(m)$; Q-learning $O(m)$ cho $\max$; Sarsa kỳ vọng $O(m)$. Bản cũ ghi "$O(1)$" cho Sarsa ở một chỗ (vai b kiểm).
    KN: ghi $O(m)$ cho cả ba, nói rõ phép đọc hàng; bộ nhớ $O(\lvert\mathcal S\rvert m)$.
17. **Câu "Q-learning trên lượt 1 trùng TD(0) trên lượt 1" (G1b 9.3).** Chỉ đúng một phần: bốn mục tiêu $Y_0..Y_3$ trùng, vì cực đại của hàng kế tiếp bằng ô vừa học; ba giá trị mới đầu trùng; ở bước cuối giá trị khác, vì $V(\mathrm N)$ gộp hai hành động: TD(0) đưa $V(\mathrm N)$ từ $\tfrac34$ về $-\tfrac{37}8$, Q-learning đưa ô khác $Q(\mathrm N,\mathrm{nh})$ từ $0$ về $-5$. Không phải tính chất chung.
    KN: ghi chú diễn giả D06 viết "các mục tiêu trùng, vì cực đại của hàng kế tiếp bằng ô vừa học; giá trị khác ở bước cuối vì $V(\mathrm N)$ gộp hai hành động"; không lên mặt trang.
18. **Nhãn cũ bị cấm và thuật ngữ cũ.** "Điều kiện áp dụng." (5 chỗ), "chính sách dừng" (14 chỗ ghi chú, 1 deck), "sai lệch Sarsa" (ghi chú 4, bài tập 4, deck 3), "dãy năm ô" (27 + 12). `note_checks.py` và `grep` phải không còn.
    KN: ghi nhận; người viết ghi chú và người sửa `exercises.md` đổi hết.
19. **Độ dài.** Phần chính dự kiến ≈ 12 950 (trần 16 000), Đọc thêm ≈ 2 650. Rủi ro tràn ở §2 (3 600, có Mệnh đề 06.7 với chứng minh và khung GC-RL-23 cho năm khái niệm).
    KN: đo sau mỗi đợt 150 dòng; chứng minh dài và phần "môi trường mới" sang Đọc thêm trước khi cắt ví dụ; vượt 13 000 cần lý do trong `review-log.md`.
20. **Notebook không có điều khiển Monte Carlo.** Thuật toán chính của bài không có bản chạy được trong notebook (BT-RL-7 nói notebook là bản chạy được của các hàm).
    KN: hàm `mc_control` chỉ ở ghi chú (khối fold, chạy được trong scratchpad, `assert` khớp Ví dụ 06.8); ghi vào `de-xuat-tac-gia-*.md` đề nghị thêm một ô Monte Carlo vào notebook ở lượt sau; không sửa notebook trong lượt này.
21. **Lượt của điều khiển Monte Carlo dưới GLIE trên xe đua.** Lượt chỉ kết thúc qua nhanh ở Nóng, hành động không tham lam khi tâm là $\pi_1$. Với $\varepsilon_n(s)=1/N(s)$, xác suất lượt chưa kết thúc sau $n$ lần ghé Nóng nữa là $\prod(1-\tfrac1{2j})\to0$, nên mỗi lượt kết thúc hầu chắc chắn, nhưng độ dài kỳ vọng vô hạn; mô phỏng (`g1a/glie_n.py`, 2 000 lượt, ba hạt giống) đều gặp lượt dài quá $2\cdot10^5$ bước sau 3–8 lượt. Với $1/N(s)^2$, xác suất không bao giờ thử nhanh ở Nóng là $\approx0{,}358$, nên với xác suất dương có lượt không kết thúc. Sarsa và Q-learning không gặp chuyện này (cập nhật sau mỗi chuyển).
    KN: Ví dụ 06.9 chỉ dùng hai lịch để minh họa Định nghĩa 06.11 (tổng và tích theo lần ghé, không mô phỏng); Nhận xét 06.10 (lượt, ngân sách, lượt bị cắt) thêm một câu: trên xe đua, khi $\varepsilon\to0$, lượt dài ra như $4/\varepsilon$ ở Nóng, nên điều khiển Monte Carlo cần ngân sách bước mỗi lượt; số mô phỏng không lên mặt trang (cùng quyết định với rủi ro 5 (iii)).

### Sửa sau cổng G1 (báo cáo độ chính xác `kiem-g1/bao-cao.md`, KN chấp nhận 3 + 6 mục, 2026-12-30)

| Phát hiện | Chỗ đã sửa | Nội dung mới |
|---|---|---|
| 1 (nghiêm trọng) GLIE, chỉ số $k$ | B11, B14, bảng khái niệm hàng GLIE, mục 3 hàng GLIE, mục 6.1 danh sách Ví dụ (06.9), mục 7 Bài tập 06.5(a) và lời giải, rủi ro 21 (mới) | lịch theo lần ghé trạng thái $\varepsilon_n(s)=1/N(s)$ (Singh và cộng sự 2000, theo Sutton và Barto tr. in 129); thăm dò vô hạn vì $\prod_{n\ge n_0}(1-\tfrac1{2n})=0$; phi ví dụ $1/N(s)^2$: số lần thử kỳ vọng $\le\tfrac{\pi^2}{12}$, hữu hạn h.c.c.; kiểm lại trên xe đua (`g1a/glie_n.py`): $1/N(s)$ thỏa GLIE nhưng lượt Monte Carlo có độ dài kỳ vọng vô hạn, $1/N(s)^2$ để lại lượt không kết thúc với xác suất $\approx0{,}358$ |
| 2 (trung bình) Monte Carlo và Định nghĩa 04.25 | mục 2 "Khung chung" (chuỗi), "Các cặp tổng quát–riêng" (mục thứ ba), B10 | Định nghĩa 04.25 chỉ cho "lượt cập nhật $T_\pi$" và "tham lam theo $V$"; viết "theo khuôn của lặp chính sách tổng quát, với đánh giá từng phần bằng trung bình mẫu thay cho lượt $T_\pi$, cải thiện ε-tham lam thay cho tham lam"; bỏ "trường hợp riêng" |
| 3 (trung bình) toán tử trên $Q$ | mục 2 "Khung chung" (chuỗi), D08, mục 4 Đọc thêm (tiểu mục chuyển xuống sau 06.29–06.30, 750 từ, tổng ≈ 2 650), mục 6.1 (Mệnh đề 06.31 mới), rủi ro 19 | Mệnh đề 06.31 ở Đọc thêm: $T_*^{Q}$ trên bảng $Q$ co hệ số $\gamma$, điểm bất động $q_*$; chứng minh bằng Mệnh đề 04.21(a) ở từng $s'$; D08 viết "chứng minh như Mệnh đề 04.21"; số 06.27–06.30 giữ nguyên |
| nhẹ (i) Mệnh đề 06.7 | B07, B08 | thêm "MDP hữu hạn, $0\le\gamma<1$, $0\le\varepsilon<1$"; "$v_{\pi'}=v_\pi$ ở mọi trạng thái khi và chỉ khi …"; B08 nói Định lý 04.14 đã phát biểu cho $\pi'$ ngẫu nhiên |
| nhẹ (ii) "giới hạn" | mục 1.2 câu 4, câu chuyện mạch 4 | "tham lam theo điểm dừng" |
| nhẹ (iii) Q-learning và TD(0) | rủi ro 17 và KN | mục tiêu trùng; giá trị bước cuối khác ($V(\mathrm N)=-\tfrac{37}8$, $Q(\mathrm N,\mathrm{nh})=-5$) vì $V(\mathrm N)$ gộp hai hành động |
| nhẹ (iv) chi phí | mục 2 bảng bước, hàng 8 và 9; B16 | $O(T\,m)$ mỗi lượt, $O(m)$ mỗi chuyển |
| nhẹ (v) câu "học phần không có định lý" | mục 2 bảng bước hàng 8, B15, rủi ro 5 KN (ii) | "Sutton và Barto không nêu định lý hội tụ cho điều khiển Monte Carlo ε-mềm với GLIE; với khởi đầu thăm dò, họ gọi hội tụ là câu hỏi mở (tr. in 99)" |
| nhẹ (vi) Định nghĩa 06.11 khi đồng hạng; số ô notebook | B14; mục 3 đoạn notebook | "$\pi_t(\mathcal G_{Q_t}(s)\mid s)\to1$", xác suất chọn hành động không tham lam tiến về $0$; ô 23 và ô 30 (chỉ số từ 0) |
