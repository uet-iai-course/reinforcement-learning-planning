# Storyboard Bài 06: Điều khiển phi mô hình

- **Deck:** `2627-1/lecture-06-dieu-khien-phi-mo-hinh.html` (dựng lại toàn bộ theo NT-RL-14; tên tệp giữ, `data-slide-id` cũ bỏ theo NT-RL-15(g)). Storyboard này thay storyboard của bản cũ (dãy năm ô, 76 trang); bản cũ còn trong lịch sử git.
- **Nguồn nội dung duy nhất:** ghi chú `materials/lec-06/lecture-note.md` (commit `07da43e`) (NT3, P1). Số liệu: dàn ý mục 3 (đã kiểm ở `scratchpad/lec06/kiem-g1/bao-cao.md`), `scratchpad/lec06/so-moi.md`. Số mới của storyboard (không có trong ghi chú) ghi ở mục 8, chờ vai độ chính xác kiểm. Bài tập: 06.1–06.6 ở "Bài tập củng cố" của ghi chú; 06.7–06.13 ở `exercises.md` (commit `333a5e2`); trang chiếu nêu đề 06.7 (`L06-2-21`), 06.10 (`L06-3-12`), 06.11 (`L06-4-14`) và bài tổng hợp 06.6 của ghi chú (`L06-4-15`–`L06-4-17`).
- **Quy tắc:** NT1–NT34, P1–P11, NT-RL-7–20, TB1–TB33 của `NGUYEN-TAC-HOC-PHAN.md`; `CLAUDE.md` của học phần, mục "Deck structure and content"; `tools/courses/rl-plan/luat-co-dinh.md`; yêu cầu chung của tác giả 2026-12-26/27 (bìa không luận điểm, khóa mạch là kiến thức thu được, khung khái niệm NT-RL-19, câu đủ nghĩa NT-RL-20, không mã nội bộ, không huy hiệu số, mọi tên được giải thích ở lần dùng đầu). Chữ mặt trang và ghi chú diễn giả viết theo `no-ai-slop`, chế độ Edit.
- **Dàn ý:** `planning/lec-06/outline.md` (G1, commit `5644d58`, cả mục "Sửa sau cổng G1"). Chỗ lệch dàn ý ở mục 7, bảng mã ở mục 7.1.
- **Số đếm:** cách đếm của `deck_lint.py` (âm tiết ngoài KaTeX, cộng 1 mỗi công thức nội dòng, cộng mọi âm tiết của nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, chữ trong `<pre>`, số trong ô bảng, ghi chú diễn giả không tính). Số ở từng mục trang là số đo ("đo") bằng `scratchpad/lec06/ra-sb/dem_mat_do.py` trên các chuỗi mặt trang của storyboard (cách đếm của `deck_lint.py`, đã đối chiếu trên Bài 05; chưa cộng nhãn hình dài hơn 5 âm tiết, nên nhãn hình giữ ≤ 5 âm tiết); người viết deck đo lại bằng `deck_lint.py`. Trang "Bài tập …, lời giải" có nhãn "Lời giải:" trên mặt trang, trần 40. Trần theo NT-RL-20 (nới 2026-12-27): trang chữ và trang có hình trần 40 (nhắm 30, trang có hình nhắm 20–30); trang so sánh, mục tiêu, nội dung, tổng kết, tài liệu và trang "Bài tập: …" không lời giải trần 80; trang "Hội tụ: …", "Ý tưởng chứng minh: …" không hình trần 50 (NT-RL-15(b)); trung vị deck ≤ 35.
- **Quy ước viết mục "Mặt trang":** `câu nối:` là câu nối ≤ 12 chữ (kết quả thừa hưởng, nhu cầu mới); `hộp:` một hộp nhấn; `hiển thị:` công thức hiển thị; `chú giải:` dòng `.formula-legend`; `bảng:` một bảng; `hình:` một tệp SVG trong `img/lec-06/` với độ rộng đặt trên trang; `listing:` khối `pre.algo-listing` (→ là một TAB); "(hiện dần k)" là `fragment` với `data-fragment-index="k"`. Chuỗi trong ngoặc kép lên mặt trang đúng chữ.
- **Số hiệu khối:** theo ghi chú (Định nghĩa 06.1 … Mệnh đề 06.31; Ví dụ 06.1 … 06.16; Tình huống 06.1, 06.2). "(Định nghĩa 06.k)" hay "(Định lý 06.k)" tối đa một lần mỗi trang. Số của bài trước viết `02.k` … `05.k`, chỉ ở ghi chú diễn giả, trừ dòng "Nhắc lại:".

## 1. Câu hỏi, bìa, mục tiêu, khung chung

### 1.1 Câu hỏi trung tâm

"Khi không biết hàm động lực, tìm một chính sách tốt từ các lượt tương tác thế nào?" (dàn ý 1.1; đoạn dẫn của ghi chú). Hộp "Câu hỏi:" ở `L06-1-11`; nhắc lại ở `L06-5-04` cùng câu trả lời có điều kiện. Câu trả lời từng mạch chỉ ở ghi chú diễn giả của `L06-1-11` (NT11).

### 1.2 Bìa (NT-RL-8, sửa 2026-12-26)

Bìa không có dòng luận điểm: `h3` "Học tăng cường và lập kế hoạch · Bài 06", `h1` "Điều khiển phi mô hình", tên trường, năm học (khuôn bìa deck 05). Ý trung tâm của bài ở trang "Vấn đề trung tâm" và ở ghi chú diễn giả của bìa.

### 1.3 Mục tiêu học tập (NT-RL-13, NT34)

Trang `L06-1-03`: "Sau bài này, sinh viên có thể:" rồi năm dòng, mỗi dòng ≤ 12 âm tiết, viết định tính. Dàn ý chọn sáu dòng; `luat-co-dinh.md` cho 3–5 dòng, nên bảy mục tiêu của ghi chú gộp thành năm dòng dưới đây, giữ năng lực "giải thích vì sao" và "kiểm lớp ε-mềm" (mục 7, lệch 1; cổng NT vòng 1). Dòng 2 là lần đầu "ε-tham lam" lên mặt trang: thêm "(ε-greedy)" (VP-RL-11), nên vượt 12 một âm tiết. "Monte Carlo" tính 4 âm tiết, "Sarsa" 2, "Q-learning" 3, "ε" 1.

| # | Dòng trên trang | Âm tiết | Mục tiêu của ghi chú | Trang phục vụ | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|---|
| 1 | Giải thích vì sao bảng giá trị trạng thái chưa đủ. | 11 | 1 | `L06-1-07`, `L06-1-08`, `L06-1-09`, `L06-2-01`, `L06-2-02` | 06.1 |
| 2 | Tính phân phối ε-tham lam (ε-greedy), kiểm lớp ε-mềm. | 13 | 2, 3 | `L06-2-03`–`L06-2-09`, `L06-2-20` | 06.1, 06.2; 06.7 |
| 3 | Chạy tay Monte Carlo, Sarsa và Q-learning. | 12 | 4, 5 | `L06-2-10`–`L06-2-15`, `L06-2-21`, `L06-3-02`–`L06-3-06`, `L06-3-11`, `L06-3-12`, `L06-4-04`–`L06-4-08` | 06.3, 06.4; 06.9, 06.10, 06.11, 06.12 |
| 4 | Phân biệt học theo chính sách và học khác chính sách. | 11 | 6 | `L06-4-01`–`L06-4-03`, `L06-4-10`–`L06-4-17` | 06.6; 06.8, 06.11, 06.13 |
| 5 | Kiểm giả thiết hội tụ của từng thuật toán. | 9 | 7 | `L06-2-16`–`L06-2-19`, `L06-3-07`–`L06-3-10`, `L06-4-09`, `L06-4-15`–`L06-4-17` | 06.5; 06.9, 06.13 |

- Mỗi mục tiêu có trang sinh viên làm đúng việc của động từ: dòng 1 ở `L06-1-07` (cùng bảng $V$, hai mô hình cho hai lựa chọn), `L06-2-02` (bảng $V$ cạnh bảng $Q$); dòng 2 ở `L06-2-04`, `L06-2-05`, `L06-2-06`, "Câu hỏi:" `L06-2-20`; dòng 3 ở `L06-2-13`, `L06-2-14`, `L06-3-05`, `L06-4-07`, "Câu hỏi:" `L06-3-11`, bài tập `L06-2-21`; dòng 4 ở `L06-4-03`, "Câu hỏi:" `L06-4-13`, bài tập `L06-4-14`, bài tổng hợp `L06-4-15`–`L06-4-17`; dòng 5 ở `L06-2-17` (ví dụ và phi ví dụ GLIE), `L06-3-07`, `L06-3-08`, `L06-4-09`.
- Trang khung (bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm, tiêu đề mạch, mạch "Tổng kết") phục vụ cả bài; trang bài toán, ví dụ và ứng dụng của mạch 1 cho dữ liệu của mọi mục tiêu.

### 1.4 Khung lý thuyết chung

- **Bài toán:** điều khiển phi mô hình: tác tử chỉ có các lượt tương tác do chính nó sinh, không đọc $p$; cần một chính sách $\pi$ có $v_\pi$ gần $v_*$, hay bảng $Q\approx q_*$ để lấy chính sách tham lam (Định nghĩa 06.1).
- **Đối tượng:** MDP hữu hạn có trạng thái kết thúc; $\mathcal A(s)$, $m(s)=\lvert\mathcal A(s)\rvert$; lượt $S_0,A_0,R_1,\dots,S_T$; bảng $Q$ trên cặp, $Q(s,\cdot)=0$ ở trạng thái kết thúc; tập hành động tham lam $\mathcal G_Q(s)$; chính sách ε-tham lam $\pi_\varepsilon$; mục tiêu cập nhật $Y_t$, sai số TD $\delta_t$; bước học $\alpha$ hay $\alpha_n(s,a)$; bộ đếm $N(s,a)$, $N(s)$; chính sách hành vi $b$, chính sách đích $\pi$.
- **Giả thiết:** $\mathcal S$, $\mathcal A$ hữu hạn; luật của môi trường không đổi; trạng thái có tính Markov; phần thưởng bị chặn; $0\le\gamma<1$; Monte Carlo cần lượt kết thúc; định lý hội tụ cần mọi cặp được cập nhật vô hạn lần và bước học Robbins–Monro theo cặp, Sarsa cần thêm GLIE (Nhận xét 06.16).
- **Chuỗi định nghĩa → kết quả → phương pháp:** $q_\pi$ → cải thiện theo $q_\pi$ không đọc $p$ (Nhận xét 06.3) → bảng $Q$ (Định nghĩa 06.4) → thăm dò, chính sách ε-tham lam, lớp ε-mềm (Định nghĩa 06.5, 06.6) → cải thiện trong lớp ε-mềm (Mệnh đề 06.7, Nhận xét 06.8) → điều khiển Monte Carlo theo khuôn lặp chính sách tổng quát, đánh giá bằng trung bình lợi tức (Thuật toán 06.9) → GLIE (Định nghĩa 06.11) → mục tiêu Sarsa (Định nghĩa 06.13), Sarsa (Thuật toán 06.14) → Robbins–Monro theo cặp, Định lý 06.18 → chính sách hành vi và đích (Định nghĩa 06.20) → mục tiêu Q-learning (Định nghĩa 06.21), Q-learning (Thuật toán 06.22) → Định lý 06.24 → thành tích khi học, khung mục tiêu chung (Nhận xét 06.25, 06.26).
- **Giới hạn:** bảng cần mọi cặp được cập nhật đủ nhiều; thăm dò có giá khi học; định lý chỉ tiệm cận; ô gộp quan sát làm mất tính Markov.
- Trên deck, khung nằm ở dòng "Nhắc lại:", "Ký hiệu:", "Giả thiết:" của `L06-1-02`, sơ đồ neo `L06-1-04`, `L06-5-01` và hai bảng `L06-5-02`, `L06-5-03`. Trang "Khung chung" riêng (A10 của dàn ý) bỏ (mục 7, lệch 3); khung cập nhật $Q\leftarrow Q+\alpha[Y-Q]$ chung cho ba thuật toán lên mặt trang ở chỗ nó được dùng: `L06-2-11` (Monte Carlo), câu nối `L06-3-04` (Sarsa), `L06-4-11` (ba mục tiêu).

### 1.5 Ánh xạ NT-RL-14 (một bài toán, hai mạch cải tiến)

| Bước | Điều khiển Monte Carlo (mạch 2, vòng đủ) | Sarsa (mạch 3, vòng rút gọn có đánh giá) | Q-learning (mạch 4, vòng rút gọn có đánh giá) |
|---|---|---|---|
| 1 bài toán | `L06-1-05` (tìm $\pi_*$ khi không biết $p$) | — | — |
| 2 ví dụ, mốc thô | `L06-1-06` (xe đua, hai lượt), `L06-1-07` (bảng $V$ không chọn được hành động), `L06-1-08`, `L06-1-09` (tham lam không thăm dò: $2$ so với $\tfrac72$) | — | — |
| 3 ứng dụng có nguồn | `L06-1-10` | — | — |
| 4 tính chất | `L06-2-01`–`L06-2-09` (cải thiện theo $q_\pi$; bảng $Q$; ε-tham lam; ε-mềm; Mệnh đề 06.7 và ý tưởng chứng minh; lặp chính sách ε-mềm) | — | — |
| 9 giới hạn có số | — | `L06-3-01`: ở lượt 1, $Q$ chỉ đổi sau bước thứ tư; dưới $\pi_{\mathrm{ch}}$ lượt không kết thúc, Monte Carlo không có lượt hoàn chỉnh dù $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=2$ | `L06-4-01`: với $\varepsilon=\tfrac23$ cố định, điểm dừng của Sarsa có $q(\mathrm M,\cdot)=(\tfrac{33}{17};\tfrac{30}{17})$, chọn chậm; $q_*(\mathrm M,\cdot)=(\tfrac{11}4;\tfrac72)$, chọn nhanh |
| 5 ý tưởng + cập nhật tính tay | `L06-2-10` (hình vòng lặp), `L06-2-11`: $G_0=\tfrac74$, $Q(\mathrm M,\mathrm{nh})=\tfrac74$, ở Mát nhanh $\tfrac34$ | `L06-3-02`: $Y_0=2$, $\delta_0=2$, $Q(\mathrm M,\mathrm{nh})=1$; `L06-3-03` | `L06-4-02`, `L06-4-03` (hành vi và đích); `L06-4-04`: cùng hàng Nóng, Sarsa đọc ô nhanh ($Y_2=2$), Q-learning đọc cực đại ($Y_2=\tfrac{19}8$); `L06-4-05`: $Q(\mathrm M,\mathrm{nh})=\tfrac{27}{16}$ |
| 6 listing + chạy tay | `L06-2-12`; `L06-2-13`, `L06-2-14` | `L06-3-04` (dòng đổi tô); `L06-3-05` | `L06-4-06` (dòng đổi tô); `L06-4-07` |
| 7 cài đặt | `L06-2-15` | `L06-3-06` | `L06-4-08` |
| 8 đánh giá | `L06-2-16`–`L06-2-19` (GLIE, điểm dừng với $\varepsilon$ cố định, không định lý với GLIE, chệch–phương sai, chi phí $O(T\,m)$) | `L06-3-07`–`L06-3-10` (Robbins–Monro theo cặp, Định lý 06.18, $\varepsilon$ cố định, so sánh) | `L06-4-09`–`L06-4-12` (Định lý 06.24, thành tích khi học, khung mục tiêu, so sánh) |
| 10 câu hỏi, bài tập | `L06-2-20`, `L06-2-21` (Bài tập 06.7) | `L06-3-11`, `L06-3-12` (Bài tập 06.10) | `L06-4-13`; `L06-4-14` (Bài tập 06.11); bài tổng hợp `L06-4-15`–`L06-4-17` (Bài tập 06.6, lời giải trên mặt trang) |

- **Vòng đủ** (điều khiển Monte Carlo lần ghé đầu tiên, chính sách ε-tham lam): ý tưởng với một cập nhật tính tay và câu "tương tự MC-LẦN-GHÉ-ĐẦU nhưng khác ở …" → listing tách ba thủ tục có tên → chạy tay hiện dần trên lượt 1, lượt 2 → "Cài đặt" (không mã; tên hàm khớp ghi chú ở ghi chú diễn giả) → GLIE, điểm dừng với $\varepsilon$ cố định, chệch–phương sai, chi phí và giới hạn chờ hết lượt.
- **Vòng rút gọn** (Sarsa, Q-learning): giới hạn có số của thuật toán trước → ý tưởng với một cập nhật tính tay, câu "tương tự … nhưng khác ở …" → định nghĩa mục tiêu → listing chỉ tô dòng đổi → chạy tay trên cùng lượt → cài đặt → đánh giá. Hai cải tiến có thêm trang đánh giá riêng (hội tụ; hiệu ứng của $\varepsilon$ cố định; so sánh), vì kế hoạch chung chuyển §5 cũ "Điều kiện hội tụ" vào bước đánh giá của từng thuật toán (dàn ý mục 2).
- **Quan hệ tổng quát–riêng nói rõ trên mặt trang** (yêu cầu tác giả): chính sách ε-tham lam với $\varepsilon=0$ là chính sách tham lam, với $\varepsilon=1$ là $\pi_{\mathrm{deu}}$ (`L06-2-05`); ε-tham lam là trường hợp riêng của ε-mềm (`L06-2-06`); điều khiển Monte Carlo theo khuôn lặp chính sách tổng quát, khác Monte Carlo của Bài 05 ở hai điểm, không gọi là trường hợp riêng (`L06-2-10`); trung bình mẫu là bước học nghịch đảo số lần cập nhật (`L06-2-11` chú giải và "Trực quan.", `L06-2-12` chú thích listing); mục tiêu Sarsa là mục tiêu TD đặt trên cặp (`L06-3-03`); `CẬP-NHẬT-TRUNG-BÌNH` là `CẬP-NHẬT-Q` với $y=G_t$ và bước $1/N$ (`L06-3-04`, ghi chú diễn giả); Robbins–Monro theo cặp là điều kiện của Bài 05 đặt cho từng cặp (`L06-3-07`); học theo chính sách là trường hợp $b=\pi$ (`L06-4-02`); Q-learning là Sarsa kỳ vọng với $\pi$ tham lam, Sarsa là bản lấy mẫu của Sarsa kỳ vọng (`L06-4-11`).

### 1.6 Màu (NT32; dàn ý mục 3, rủi ro 10)

| Macro | Lớp | Đại lượng | Màu |
|---|---|---|---|
| `\tA` | `term-a` | phần thưởng $r$, $R_{t+1}$ | #B15A2B |
| `\tB` | `term-b` | $\gamma$ | #1565C0 |
| `\tC` | `term-c` | mục tiêu cập nhật $Y$, $Y_t$, $G_t$ khi đóng vai mục tiêu | #7B5EA7 |
| `\tD` | `term-d` | giá trị $Q$, $q_\pi$, $q_*$, $V$, $v_\pi$, $v_*$ | #00796B |

- $\pi$, $\pi_\varepsilon$, $b$, $\varepsilon$, $\alpha$, $\delta_t$, $N$, $p$ không tô; chúng được đánh dấu bằng `\underbrace` và dòng chú giải. Màu giữ như Bài 05 (cùng bộ hình, `scratchpad/lec06/hinh/danh-sach.md`).
- Màu không bao giờ là kênh duy nhất: mỗi số hạng có nhãn hay chú giải bằng chữ.
- Hình: chậm nét liền, nhanh nét đứt, luôn kèm chữ; nền vàng #FFE9A8 đánh dấu phần đổi; ô đổi của bảng chạy tay dùng `td.trace-cell-changed`. Trong mục tiêu, $\tfrac12$ là $\gamma$ (xanh); trong quy tắc cập nhật, $\tfrac12$ là $\alpha$ (đen).
- KaTeX: không `\tag`, không chữ Việt trong `\text{}` (NT26); trạng thái và hành động chữ đứng: $\mathrm M$, $\mathrm N$, $\mathrm Q$, $\mathrm{ch}$, $\mathrm{nh}$, $\pi_{\mathrm{deu}}$, $\pi_{\mathrm{ch}}$, $\pi_1$. Nhãn `\underbrace` viết `_{(1)}`, chữ của nhãn ở dòng chú giải.

### 1.7 Công thức trung tâm mỗi mạch (NT31, NT32)

| Mạch | Công thức | Số hạng có nhãn | Dòng thay số (ví dụ của mạch) | Trang |
|---|---|---|---|---|
| 1 | $Q_V(\mathrm M,\mathrm{nh})=\tA2+\tB{\tfrac12}\bigl[p(\mathrm M\mid\mathrm M,\mathrm{nh})\tD V(\mathrm M)+p(\mathrm N\mid\mathrm M,\mathrm{nh})\tD V(\mathrm N)\bigr]$ | không là công thức trung tâm; hình `v-needs-p-slide.svg` đặt dấu hỏi lên hai xác suất | $\tD V=(\tfrac{93}{128};-\tfrac{117}{16})$ | `L06-1-07` |
| 2 | $\pi_\varepsilon(a\mid s)=\underbrace{\tfrac{\varepsilon}{m(s)}}_{(1)}+\underbrace{(1-\varepsilon)\tfrac{\mathbf 1\{a\in\mathcal G_Q(s)\}}{\lvert\mathcal G_Q(s)\rvert}}_{(2)}$ | (1) phần chọn đều, tổng $\varepsilon$; (2) phần khai thác, chia đều trên tập tham lam | $\varepsilon=\tfrac12$, $m=2$, một hành động tham lam: $\tfrac14+\tfrac12=\tfrac34$ và $\tfrac14$ | `L06-2-04` |
| 2 | $\tD{Q(S_t,A_t)}\leftarrow\underbrace{\tD{Q(S_t,A_t)}}_{(1)}+\underbrace{\tfrac1{N(S_t,A_t)}}_{(2)}\bigl[\underbrace{\tC{G_t}}_{(3)}-\tD{Q(S_t,A_t)}\bigr]$ | (1) ước lượng cũ; (2) nghịch đảo số lần cập nhật; (3) lợi tức lần ghé đầu | $\tC{G_0}=\tfrac74$, $\tD{Q(\mathrm M,\mathrm{nh})}\leftarrow0+1\cdot(\tfrac74-0)=\tfrac74$ (lượt 1); $\tfrac74+\tfrac12\bigl(-3-\tfrac74\bigr)=-\tfrac58$ (lượt 2) | `L06-2-11` (công thức, thay số lượt 1), `L06-2-14` (thay số lượt 2) |
| 3 | $\tC{Y_t}=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB\gamma\,\tD{Q(S_{t+1},A_{t+1})}}_{(2)}$, $\delta_t=\tC{Y_t}-\underbrace{\tD{Q(S_t,A_t)}}_{(3)}$ | (1) thưởng một bước; (2) giá trị kế tiếp, chiết khấu; (3) ước lượng hiện tại | $t=1$ lượt 1: $\tC{Y_1}=\tA1+\tB{\tfrac12}\cdot1=\tfrac32$, $\delta_1=\tfrac32$ | `L06-3-03` |
| 4 | $\tC{Y_t}=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB\gamma\max_{a'}\tD{Q(S_{t+1},a')}}_{(2)}$ | (1) thưởng một bước; (2) giá trị kế tiếp theo chính sách tham lam | $t=2$ lượt 1: $\tC{Y_2}=\tA2+\tB{\tfrac12}\max(\tfrac34;0)=\tfrac{19}8$, $Q(\mathrm M,\mathrm{nh})\leftarrow\tfrac{27}{16}$ | `L06-4-05` |
| 4 | $\tC{Y_t}=\tA{R_{t+1}}+\tB\gamma\sum_{a'}\underbrace{\pi(a'\mid S_{t+1})}_{(1)}\tD{Q(S_{t+1},a')}$ | (1) trọng số của chính sách đích; bảng thành phần: $\pi=\pi_\varepsilon$ Sarsa kỳ vọng, $\pi$ tham lam Q-learning, rút một $A_{t+1}$ Sarsa | $\tC{Y_2}=\tA2+\tB{\tfrac12}(\tfrac34\cdot\tfrac34+\tfrac14\cdot0)=\tfrac{73}{32}$, $Q(\mathrm M,\mathrm{nh})\leftarrow\tfrac{105}{64}$ (dòng hiển thị trên mặt trang) | `L06-4-11` |

- Mỗi trang có công thức trung tâm có một dòng "Trực quan." (NT31). Dòng thay số viết một phép tính mỗi dòng và kết thúc ở một số đã có trên trang trước hay sau (khuôn "đường tính và mắt xích" của Bài 05 vòng 3).
- Mỗi kết quả chính có một dòng "vì" hay "Ý tưởng chứng minh" trên mặt trang (bài học Bài 05): Nhận xét 06.3 (`L06-2-01`), Mệnh đề 06.7 (`L06-2-08`), GLIE của lịch $1/N(s)$ (`L06-2-17`, tích bằng 0), Nhận xét 06.12 (`L06-2-18`, ghi chú diễn giả), Định lý 06.18 (`L06-3-08`, ghi chú diễn giả, vì trần 50: vai trò của ba điều kiện), Nhận xét 06.19 (`L06-3-09`, hình rủi ro), Định lý 06.24 (`L06-4-09`, dòng "Ý tưởng chứng minh:"), Nhận xét 06.25 (`L06-4-10`, hình rủi ro).

### 1.8 Ký hiệu và thuật ngữ

- Ký hiệu theo Bảng ký hiệu của ghi chú. Bảng $Q$ theo thứ tự $(Q(\mathrm M,\mathrm{ch});Q(\mathrm M,\mathrm{nh});Q(\mathrm N,\mathrm{ch});Q(\mathrm N,\mathrm{nh}))$; phân phối ở một trạng thái viết (chậm; nhanh). Trên mặt trang, bảng $Q$ luôn là bảng hai hàng Mát, Nóng và hai cột chậm, nhanh (vòng 1, cổng NT); thứ tự bốn số chỉ dùng trong storyboard và ghi chú diễn giả. Vector giá trị trạng thái viết kèm "(Mát; Nóng)" ở lần dùng đầu (`L06-1-06`).
- Tên được giải thích ở lần dùng đầu trên mặt trang (yêu cầu tác giả 2026-12-27):
  - Mát (M), Nóng (N), Quá nhiệt (Q), chậm (ch), nhanh (nh): chú giải hình `racing-hidden-deck.svg` và dòng "**Ký hiệu:**" ở `L06-1-06`;
  - lượt 1, lượt 2: câu dẫn bảng ở `L06-1-06`;
  - $\pi_1$: dòng so sánh ở `L06-1-06` ("$\pi_1$: nhanh ở Mát, chậm ở Nóng"); $\pi_{\mathrm{ch}}$: dòng kết luận ở `L06-1-09` ("$\pi_{\mathrm{ch}}$: luôn chậm");
  - $\pi_{\mathrm{deu}}$: dòng "Ví dụ:" của `L06-2-01` ("$\pi_{\mathrm{deu}}$ chọn mỗi hành động $\tfrac12$");
  - tâm của chính sách ε-tham lam: dòng đầu của `L06-2-09`;
  - $m(s)$, $\mathcal G_Q(s)$: dòng "Ký hiệu:" của `L06-1-02` cho $m(s)$; câu trong định nghĩa ở `L06-2-04` cho $\mathcal G_Q(s)$;
  - $N(s,a)$, $N(s)$: "Đầu vào:" và chú thích listing ở `L06-2-12`;
  - $b$, $\pi$: định nghĩa ở `L06-4-02`.
- Thuật ngữ theo dàn ý mục 5 (VP-RL-11): tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu trên mặt trang. Lần đầu: điều khiển phi mô hình (model-free control) `L06-1-05` (tiêu đề); chính sách ε-tham lam (ε-greedy) `L06-1-03`; bảng giá trị hành động ước lượng (estimated action-value table) `L06-2-02`; khai thác (exploitation), thăm dò (exploration) `L06-2-03`; chính sách ε-mềm (ε-soft) `L06-2-06`; lặp chính sách tổng quát (generalized policy iteration) `L06-2-10`; tham lam trong giới hạn với thăm dò vô hạn (greedy in the limit with infinite exploration, GLIE) `L06-2-16`; Sarsa (state–action–reward–state–action) trên hình `L06-3-02`, gắn với từng phần tử của bộ năm; mục tiêu Sarsa (Sarsa target), sai số TD (TD error) `L06-3-03`; điều kiện Robbins–Monro theo cặp `L06-3-07`; chính sách hành vi (behavior policy), chính sách đích (target policy), học theo chính sách (on-policy), học khác chính sách (off-policy) `L06-4-02`; Sarsa kỳ vọng (Expected Sarsa), thiên lệch cực đại (maximization bias) `L06-4-11`.
- "TD" có tên đầy đủ "sai phân thời gian" ở lần đầu (`L06-1-02`, dòng "Nhắc lại:"). "Monte Carlo" là tên riêng, không chú tiếng Anh. Tên thuật toán viết hoa: MC-ĐIỀU-KHIỂN, SARSA, Q-LEARNING; tiêu đề `L06-2-12` viết đủ "Thuật toán điều khiển Monte Carlo (MC-ĐIỀU-KHIỂN)".
- "Chính sách đích", không "chính sách mục tiêu" (dàn ý rủi ro 11); "học theo chính sách" (on-policy), theo ghi chú.

### 1.9 Câu hỏi mỗi mạch và hiểu nhầm (NT33, TB22)

| Mạch | Trang | Câu hỏi | Đáp án đúng | Phương án sai ↔ hiểu nhầm (nguồn) |
|---|---|---|---|---|
| 1 | `L06-1-08` | Bảng thưởng trung bình bằng 0, luôn chọn ô lớn nhất, lần đầu chậm: khi nào lái nhanh ở Mát? | D. không bao giờ | A. ô chậm âm: nghĩ ước lượng của cặp được chọn sẽ tự hạ (notebook ô 18: "hành động có ước lượng thấp do vài mẫu đầu không may sẽ không được thử lại"); B. hết lượt; C. lần đồng hạng sau: quên rằng sau lần đầu hai ô không còn bằng nhau. Lời giải ở `L06-1-09` loại từng phương án |
| 2 | `L06-2-20` | Sau lượt 2 của Monte Carlo, $Q(\mathrm M,\cdot)=(-\tfrac12;-\tfrac58)$, $\varepsilon=\tfrac12$: xác suất lái nhanh? | A. $\tfrac14$ | B. $\tfrac12$: coi $\varepsilon$ là xác suất chọn hành động không tham lam (ghi chú §2.1 nêu đúng lỗi này); C. $0$: quên phần chọn đều; D. $\tfrac34$: nhầm hành động tham lam. KN của dàn ý (rủi ro 8): B–D là lỗi tính, không gọi là hiểu nhầm có nguồn |
| 3 | `L06-3-11` | Chuyển $t=1$ của lượt 2 là $(\mathrm M,\mathrm{nh},2,\mathrm N,\mathrm{nh})$; bảng Sarsa ngay trước là bảng $2\times2$ với hàng Mát $(\tfrac78;\tfrac32)$, hàng Nóng $(\tfrac34;-5)$. Ô (Mát, nhanh) mới? | B. $\tfrac12$ | A. $\tfrac{31}{16}$: dùng cực đại hàng Nóng thay hành động kế tiếp (Sutton và Barto, Bài tập 6.12, tr. 132: Sarsa và Q-learning có trùng nhau không); C. $\tfrac{101}{64}$: lấy trung bình theo ε-tham lam với $\varepsilon=\tfrac12$ (ghi ở dòng giải thích); D. $-\tfrac34$: dùng lợi tức $G_1=-3$ như Monte Carlo. Lệch dàn ý (mục 7, lệch 6) |
| 4 | `L06-4-13` | Đổi hành động kế tiếp ở Nóng: mục tiêu nào đổi? (dữ liệu của chuyển $t=1$, lượt 2, ở công thức lời giải) | B. Sarsa | A. không: quên Sarsa đọc hành động kế tiếp; C. Q-learning: đảo vai hai mục tiêu; D. cả hai: cùng hiểu nhầm "mục tiêu Q-learning dùng hành động kế tiếp của hành vi" (Sutton và Barto, Bài tập 6.11, 6.12, tr. 132). Lệch dàn ý (mục 7, lệch 7) |

- Mỗi câu hỏi có đúng một phương án đúng; "Lời giải:" trên mặt trang (fragment, hay trang kế ở mạch 1), phân biệt đáp án đúng với từng phương án sai; hình lời giải (nếu có) là fragment hiện cùng "Lời giải:".
- Câu hỏi đặt sau ý chính cuối của mạch (chi phí ở mạch 2, so sánh ở mạch 3 và mạch 4) và không hỏi lại số đã in ở trang trước (NT33): `L06-2-14` không in hành động tham lam hay phân phối ε-tham lam sau lượt 2; `L06-3-05` chỉ chạy lượt 1, bước $t=1$ của lượt 2 là câu hỏi.
- Cách dùng trên lớp (chỉ ở storyboard, VP5, VP8): giơ tay chọn phương án trong một phút, rồi bấm hiện lời giải.

### 1.10 Quy ước markup (`order_check.py`)

- Mạch 1 `data-mach="mo-dau"`; mạch 2 `data-mach="chinh" data-bai-toan="1"`; mạch 3, 4 `data-mach="cai-tien" data-bai-toan="1"`; mạch 5 `data-mach="tong-ket"`.
- Trang `bai-toan` (`L06-1-05`), `vi-du` (`L06-1-06`–`L06-1-09`), `ung-dung` (`L06-1-10`) mang `data-bai-toan="1"`; `tinh-chat` đầu tiên ở `L06-2-01`: thứ tự bài toán → ví dụ → ứng dụng → tính chất đúng.
- `data-thuat-toan`: `mc-dieu-khien` (`L06-2-10`–`L06-2-21`), `sarsa` (`L06-3-01`–`L06-3-12`), `q-learning` (`L06-4-01`–`L06-4-17`). `data-vai`: `chinh` ở `L06-2-12`; `cai-tien` ở `L06-3-04`, `L06-4-06`.
- Máy kiểm: `y-tuong` trước listing (`L06-2-10`, `L06-2-11`; `L06-3-02`, `L06-3-03`; `L06-4-02`–`L06-4-05`); trang ngay sau listing là `chay-tay` có `.fragment` (`L06-2-13`, `L06-3-05`, `L06-4-07`); vai `chinh` có `cai-dat` (`L06-2-15`) và `danh-gia` (`L06-2-16`) sau; vai `cai-tien` có `danh-gia` sau (`L06-3-07`, `L06-4-09`); mỗi mạch `chinh`/`cai-tien` có `cau-hoi` và `bai-tap`. Ghi chú diễn giả của `L06-1-10` có năm và "Nguồn".
- Listing: `div.algo-listing-cols` (hai cột, `code-left`), `pre.algo-listing` > `code.hljs.nohighlight[data-noescape data-trim]`, `span.algo-name`, `span.line-changed` (dòng đổi), `span.algo-comment` ("▷ …"), một TAB mỗi mức thụt. Mỗi thủ tục ≤ 20 dòng, mỗi cột ≤ 14 dòng.
- Chạy tay: `table.trace.calc`, mỗi lượt bấm một hàng `tr.trace-step.fragment[data-fragment-index]` ứng một lần chạy các dòng của listing được ghi ở ghi chú diễn giả; ô đổi `td.trace-cell-changed`; fragment chỉ thêm, không xóa.
- Hình nhiều lớp: `figure.trace-stack` với `anchor-chain-summary-base.svg` và ba lớp `-l1`…`-l3` ở `L06-5-01` (mới, mục "Hình cần vẽ").
- Mã trang `L06-k-mm` (NGUYEN-TAC-HOC-PHAN §5): bìa `L06-1-01`; trang tiêu đề mạch `L06-k-00`, `id="mach-k"`, `section.strand-title`. Ánh xạ từ mã dàn ý ở mục 7.1.
- Không có "Bước <số>" trên mặt trang hay trong ghi chú diễn giả; không mã trang, không huy hiệu số ngoài danh sách đánh số trên cùng trang; không nêu tên hay số hiệu bài sau trên mặt trang (`luat-co-dinh.md`).

### 1.11 Sơ đồ neo (TB2, NT-RL-14)

- `anchor-chain-slide.svg` (bốn khối nội dung và một ô "Tổng kết": "Điều khiển phi mô hình" → "Monte Carlo: giá trị hành động, ε-tham lam" → "Sarsa: mục tiêu một bước" → "Q-learning: mục tiêu cực đại" → "Tổng kết"; ô nét đứt dưới mỗi mũi tên ghi giới hạn mở khối sau: "tham lam thuần bị kẹt", "chờ hết lượt", "phụ thuộc thăm dò") ở `L06-1-04` (nhãn thứ ba sửa ở vòng 1, H4, cho khớp cạnh của `L06-5-01`).
- `anchor-chain-summary-base.svg` + ba lớp ở `L06-5-01`, hiện dần: điều kiện riêng dưới từng khối, điều kiện chung một lần dưới hai thuật toán một bước, giới hạn chỉ ở cạnh (H1 ở mục "Hình cần vẽ").
- Trang tiêu đề mạch không có bản thu nhỏ: NT-RL-18 chỉ cho `h2` và `p.strand-keys`, như deck 01–05. Ba dải `anchor-chain-l2…l4.svg` đã vẽ không dùng (mục 8, điểm 1).

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề mạch | Chức năng | Đầu vào | Đầu ra | Đóng góp cho câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---:|---:|
| 1. Mở đầu | `mo-dau` | không (bìa `L06-1-01`) | đặt bài toán điều khiển phi mô hình trên xe đua với hai lượt; bảng $V$ không chọn được hành động; mốc tham lam không thăm dò; ứng dụng | Bài 05: bảng $V$ của chính sách cố định từ các lượt; Bài 04: cải thiện chính sách đọc $p$; $v_*=(\tfrac72;\tfrac52)$ | bài toán; hai lượt; mốc $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$ so với $\tfrac72$ | nêu câu hỏi; cho thấy cần bảng theo cặp và cần thăm dò | 11 | 14 |
| 2. Điều khiển bằng Monte Carlo với chính sách ε-tham lam | `chinh`, bài toán 1 | `L06-2-00` (`#/2`) | cải thiện theo $q_\pi$; bảng $Q$; ε-tham lam, ε-mềm; Mệnh đề 06.7; lặp chính sách ε-mềm; MC-ĐIỀU-KHIỂN vòng đủ; GLIE; điểm dừng, chệch–phương sai, chi phí | cần bảng theo cặp và thăm dò; tham lam kẹt ở $2$ | bảng $(-\tfrac12;-\tfrac58;-\tfrac12;-10)$ sau hai lượt; điểm dừng với $\varepsilon=\tfrac12$ có giá trị $(\tfrac{140}{67};-\tfrac{112}{67})$; GLIE; chờ hết lượt | cách thứ nhất: trung bình lợi tức theo cặp, cải thiện ε-tham lam sau mỗi lượt | 22 | 38 |
| 3. Sarsa: mục tiêu một bước theo chính sách | `cai-tien`, bài toán 1 | `L06-3-00` (`#/3`) | mục tiêu Sarsa; SARSA; Robbins–Monro theo cặp; Định lý 06.18; $\varepsilon$ cố định; so với Monte Carlo | Monte Carlo chờ hết lượt; dưới $\pi_{\mathrm{ch}}$ không có lượt hoàn chỉnh | bảng $(0;\tfrac32;\tfrac34;-5)$ sau lượt 1; hội tụ về $q_*$ với GLIE; với $\varepsilon=\tfrac23$ cố định, điểm dừng chọn chậm ở Mát | cách thứ hai: cập nhật sau mỗi chuyển; với $\varepsilon$ cố định, nếu ổn định, đánh giá chính sách đang thăm dò | 13 | 24 |
| 4. Q-learning: học khác chính sách | `cai-tien`, bài toán 1 | `L06-4-00` (`#/4`) | chính sách hành vi và đích; mục tiêu Q-learning; Q-LEARNING; Định lý 06.24; thành tích khi học; khung mục tiêu; so sánh ba thuật toán; bài tổng hợp | Sarsa với $\varepsilon=\tfrac23$ cố định học chậm ở Mát | bảng $(\tfrac{59}{64};\tfrac{65}{32};\tfrac34;-\tfrac{15}2)$ sau hai lượt, tham lam $\pi_1$; hội tụ về $q_*$ với mọi hành vi giữ độ phủ; thành tích khi học $\tfrac{34}{19}<\tfrac{32}{17}$ | cách thứ ba: đánh giá chính sách tham lam từ dữ liệu của chính sách thăm dò | 18 | 32 |
| 5. Tổng kết | `tong-ket` | `L06-5-00` (`#/5`) | sơ đồ neo có bảo đảm và giới hạn; bảng ba phương pháp; bảng kết quả; câu trả lời có điều kiện; câu hỏi tự kiểm tra; bài tập về nhà; tài liệu | mạch 1–4 | câu trả lời của bài; giới hạn của bảng (mọi cặp phải được cập nhật riêng) | trả lời câu hỏi trung tâm kèm giả thiết | 8 | 12 |
| **Tổng** | | | | | | | **72** | **120** |

**Liên kết giữa các mạch.**

- 1 → 2: so hai hành động mà không đọc $p$ cần bảng theo cặp; thoát chỗ kẹt của tham lam thuần cần xác suất dương cho mọi hành động (mặt trang: câu nối `L06-2-01`, `L06-2-03`).
- 2 → 3: Monte Carlo chỉ đổi bảng sau bước thứ tư của lượt 1, và dưới $\pi_{\mathrm{ch}}$ không có lượt hoàn chỉnh nào dù $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=2$ (mặt trang: `L06-3-01`).
- 3 → 4: với $\varepsilon=\tfrac23$ cố định, tham lam theo điểm dừng của Sarsa lái chậm ở Mát, còn $\pi_*$ lái nhanh (mặt trang: `L06-3-09`, `L06-4-01`).
- 4 → 5: ba thuật toán cùng khung $Q\leftarrow Q+\alpha[Y-Q]$, khác mục tiêu; cả ba lưu một ô mỗi cặp, và một ô không học từ dữ liệu của ô khác (mặt trang: `L06-4-11`, `L06-4-12`, `L06-5-01`).

Số trang: 72 ≤ 72 (mục 6). Bảy trang nhiều hơn dàn ý (65): trang "Bài tập:" 06.11 cuối mạch 4 (vòng 1, quyết định 5 của điều phối viên); tách bài toán khỏi ví dụ bảng $V$, tách lời giải câu hỏi mạch 1, tách ý tưởng Monte Carlo thành hình vòng lặp và quy tắc cập nhật, tách GLIE thành định nghĩa và ví dụ, tách chạy tay Monte Carlo theo lượt, tách hành vi–đích thành định nghĩa và ví dụ, tách lời giải bài tổng hợp; bớt trang khung chung (A10). Danh sách ở mục 7.

## 3. Mục từng trang

### Mạch 1. Mở đầu

`#/1`, `data-mach="mo-dau"`, 11 trang, 14 phút; ghi chú §1.1–§1.3 và phần mở chương.

**Dòng dẫn (cho người viết, không lên trang).** Từ hai lượt xe đua và bảng $V$ của Bài 05, cho thấy hai thiếu sót: không so được hai hành động khi không đọc $p$, và chọn tham lam thuần thì kẹt ở giá trị $2$ thay cho $\tfrac72$.

**Câu chuyện.** Bài 05 học được bảng $V$ của một chính sách cố định từ các lượt. Bài toán của bài này đòi một chính sách tốt, và tác tử vẫn chỉ có các lượt. Xe đua với hàm động lực bị che cho hai lượt cụ thể; bảng $V$ học từ chúng chọn chậm hay nhanh tùy vào hai xác suất tác tử không có. Cách thô nhất, ghi một số cho mỗi cặp và luôn chọn số lớn nhất, kẹt ở lái chậm với giá trị $2$ so với $\tfrac72$. Hai thiếu sót đó là hai nhu cầu mà mạch 2 đáp ứng: một bảng theo cặp và một quy tắc chọn giữ xác suất dương cho mọi hành động.

**Thứ tự trên deck.** bìa → tiên quyết → mục tiêu → nội dung → bài toán → xe đua và hai lượt → bảng $V$ không chọn được hành động → câu hỏi về tham lam không thăm dò → lời giải: tham lam kẹt ở $2$ → ứng dụng → vấn đề trung tâm. Bài toán (`bai-toan`) đứng trước ví dụ (`vi-du`) theo `order_check.py`; dàn ý đặt xe đua (A06) trước bài toán (A07), xem mục 7, lệch 2.

**Cụm khái niệm.** "Bài toán điều khiển phi mô hình" (khái niệm cốt lõi, tầng gọn, NT-RL-19): bài toán `L06-1-05` → ví dụ số `L06-1-06` (hai lượt, đầu ra cần có $\pi_1$) → phi ví dụ trên mặt trang `L06-1-07`, dòng "Kết luận:" (cùng xe đua khi biết $p$: điều khiển có mô hình của Bài 04; vi phạm đúng một thuộc tính, "không đọc hàm động lực"; vòng 1, mạch 1 §3.2) → liên hệ thực tế `L06-1-10`. Từ ví dụ sang công thức: hai xác suất bị che ở `L06-1-06` là hai dấu hỏi trong $Q_V$ ở `L06-1-07`.

#### `L06-1-01` Điều khiển phi mô hình
- **Dữ liệu:** `data-buoc="bia"`; section ngoài `data-mach="mo-dau"`. Mã dàn ý A01.
- **Mặt trang:**
  - h3: "Học tăng cường và lập kế hoạch · Bài 06"
  - h1: "Điều khiển phi mô hình"
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không đếm (bìa). Không dòng luận điểm (NT-RL-8, sửa 2026-12-26).
- **Ghi chú diễn giả:** Bài 05 học bảng giá trị của một chính sách cố định từ các lượt. Bài này dùng cùng loại dữ liệu để tìm một chính sách tốt. Cách làm có ba phần: học giá trị của từng cặp trạng thái và hành động, giữ cho mọi hành động còn được thử, và cập nhật bảng bằng ba thuật toán: Monte Carlo, Sarsa, Q-learning. (≈ 75 âm tiết)
- **Lý do:** NT11, NT-RL-8. **Mục tiêu:** khung. **Liên kết:** → tiên quyết.
- **Quyết định:** sửa (bìa cũ có dòng luận điểm về "dãy năm ô"; bỏ theo NT-RL-8).

#### `L06-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`, `class="compact"`. Mã dàn ý A02.
- **Mặt trang:**
  - "**Nhắc lại:** Bài 05 đánh giá chính sách cố định bằng Monte Carlo, TD (sai phân thời gian), không cần $p$:"
  - hiển thị (`aligned`, hai dòng): $$\begin{aligned}\tD{V(s)}&\leftarrow\tD{V(s)}+\alpha\bigl[\tC Y-\tD{V(s)}\bigr]\\ \tC Y&=\tC{G_t}\ \ (\text{Monte Carlo}),\qquad \tC Y=\tA{R_{t+1}}+\tB\gamma\,\tD{V(S_{t+1})}\ \ (\text{TD(0)})\end{aligned}$$
  - "**Nhắc lại:** cải thiện tham lam theo bảng $\tD V$ cần $p$:"
  - hiển thị: $$\tD{Q_V(s,a)}=\tA{r(s,a)}+\tB\gamma\sum_{s'}p(s'\mid s,a)\,\tD{V(s')},\qquad \pi'(s)\in\arg\max_a \tD{Q_{v_\pi}(s,a)}\ \Rightarrow\ \tD{v_{\pi'}}\ge\tD{v_\pi}$$
  - "**Ký hiệu:** $m(s)$ là số hành động."
- **Số đếm:** đo 39; trần 40. Hai công thức hiển thị (TB12, công thức thứ nhất một khối `aligned`); bốn công thức nội dòng: $p$ hai lần, $\tD V$, $m(s)$. Trong `\text{}` chỉ có tên riêng "Monte Carlo" và "TD(0)" (NT26). Hai dòng "Nhắc lại:" đặt hai vùng: công cụ dự đoán không cần $p$, công cụ cải thiện cần $p$ (vòng 1, mạch 1 §4). Quy ước "giá trị ở trạng thái kết thúc bằng 0" chuyển xuống `L06-3-06`, nơi nó được dùng. Vòng 2: hai dòng "Nhắc lại:" đổi thứ tự, dự đoán một chính sách cố định trước, cải thiện cần $p$ sau, để thấy chỗ chuyển từ chính sách cố định sang chính sách được đổi (mạch 1 vòng 2 §4.2); "Ký hiệu:" rút còn một công thức nội dòng, trang còn bốn (TB11).
- **Ghi chú diễn giả:** Dòng đầu là quy tắc chung của Bài 05 cho một chính sách cố định: Monte Carlo lấy mục tiêu là lợi tức, TD(0) lấy phần thưởng một bước cộng giá trị chiết khấu của trạng thái kế. Bài này cần đổi chính sách. Dòng hai là Định nghĩa 04.13 và Định lý 04.14: chính sách tham lam theo giá trị nhìn trước một bước không kém chính sách cũ, và phép tính đó cần xác suất chuyển. Trung bình mẫu là trường hợp bước học $1/n$. Định lý 05.23 cho TD(0) hội tụ khi mọi trạng thái được cập nhật vô hạn lần và bước học thỏa điều kiện Robbins–Monro; điều kiện này được nhắc lại trên cặp ở mạch 3. (≈ 120 âm tiết)
- **Lý do:** NT11 ("Nhắc lại:" theo mục tiên quyết của ghi chú; "Ký hiệu:"); "TD" có tên đầy đủ ở lần đầu. **Mục tiêu:** khung. **Liên kết:** ← bìa; → mục tiêu.
- **Quyết định:** sửa (trang cũ nhắc dãy năm ô; nội dung mới theo mục tiên quyết của ghi chú).

#### `L06-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`. Mã dàn ý A03.
- **Mặt trang:**
Sau bài này, sinh viên có thể: rồi `ol` năm dòng của mục 1.3 (mỗi mục hiện dần).
- **Số đếm:** đo 54 (cả dòng mở); trần 80 (trang mục tiêu); mỗi dòng ≤ 12 âm tiết, trừ dòng 2 có "(ε-greedy)" ở lần đầu (NT-RL-13, VP-RL-11). Vòng 2: dòng 1 thành "Giải thích vì sao bảng giá trị trạng thái chưa đủ." (mạch 1 vòng 2 §4.3).
- **Ghi chú diễn giả:** Dòng một: giải thích vì sao bảng giá trị trạng thái không chọn được hành động khi không có mô hình. Dòng hai: tính phân phối của chính sách ε-tham lam theo một bảng, kể cả khi đồng hạng, và kiểm một chính sách có thuộc lớp ε-mềm không. Dòng ba: chạy tay điều khiển Monte Carlo, Sarsa và Q-learning trên hai lượt cho trước. Dòng bốn: nói chính sách nào sinh dữ liệu và chính sách nào được đánh giá. Dòng năm: với mỗi thuật toán, nêu giả thiết nào của định lý hội tụ đúng hay sai trên một lịch thăm dò và một lịch bước học cụ thể. (≈ 130 âm tiết)
- **Lý do:** NT11, NT-RL-13, NT34 (bảng ở mục 1.3). **Mục tiêu:** cả năm. **Liên kết:** ← tiên quyết; → nội dung.
- **Quyết định:** sửa `A03` của dàn ý (năm dòng theo bảy mục tiêu của ghi chú, giữ năng lực "giải thích vì sao" và "kiểm lớp ε-mềm" trên mặt trang; mục 7, lệch 1; cổng NT vòng 1).

#### `L06-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`. Mã dàn ý A04.
- **Mặt trang:**
  - `ol` có liên kết:
    - "Mở đầu" (`#/1`)
    - "Điều khiển bằng Monte Carlo với chính sách ε-tham lam" (`#/2`)
    - "Sarsa: mục tiêu một bước theo chính sách" (`#/3`)
    - "Q-learning: học khác chính sách" (`#/4`)
    - "Tổng kết" (`#/5`)
  - hình: `anchor-chain-slide.svg` (rộng 820 px, dưới danh sách; năm khối, thẻ vai trò "bài toán", "thuật toán", "cải tiến", "cải tiến"; nhãn "mạch 1"–"mạch 5" khớp danh sách đánh số; ba ô nét đứt "tham lam thuần bị kẹt", "chờ hết lượt", "phụ thuộc thăm dò"; nhãn thứ ba vẽ lại ở vòng 1, H4)
- **Số đếm:** đo 27 (nhãn hình ≤ 5 âm tiết, không cộng); trần 80 (trang nội dung). Năm mục danh sách: trang nội dung không chịu giới hạn bốn mục (`luat-co-dinh.md`). Nếu danh sách và hình 820 px tràn khung 1280×720, đặt hai cột (danh sách trái, hình phải 640 px; hình đo lại ≥ 15 px chữ).
- **Ghi chú diễn giả:** Khối đầu là bài toán: tìm chính sách khi chỉ có các lượt. Ba khối sau là ba thuật toán, xếp theo giới hạn mà thuật toán trước để lại. Chọn tham lam thuần thì kẹt, nên Monte Carlo thêm thăm dò. Monte Carlo chờ hết lượt mới cập nhật, nên Sarsa cập nhật sau mỗi chuyển. Sarsa học giá trị của chính sách còn thăm dò, nên Q-learning học thẳng giá trị của chính sách tham lam. (≈ 95 âm tiết)
- **Lý do:** NT11, TB2 (sơ đồ neo). **Mục tiêu:** khung. **Liên kết:** ← mục tiêu; → bài toán.
- **Quyết định:** sửa (bảy mạch của bản cũ thành năm; hình mới).

#### `L06-1-05` Bài toán điều khiển phi mô hình (model-free control)
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`. Mã dàn ý A07 (phần Định nghĩa 06.1).
- **Mặt trang:**
  - hộp "**Định nghĩa.**" (Định nghĩa 06.1):
    - "**Giả thiết:** MDP hữu hạn, động lực cố định, $\tB\gamma<1$."
    - "**Đầu vào:** các lượt tác tử tự sinh; không có $p$."
    - "**Đầu ra:** chính sách có giá trị gần $\tD{v_*}$, không phải $\tD{v_\pi}$."
  - hình: `observed-branch.svg` (mới, H2; rộng 760 px; từ Mát hai nhánh: "chậm" nét liền đậm, nhãn "đã chọn", tới "$+1$, Mát"; "nhanh" nét đứt mờ tới ô trống "?", nhãn "chưa có dữ liệu")
- **Số đếm:** đo 35 (nhãn hình ≤ 5 âm tiết, không tính); trần 40 (trang có hình). Hình thay câu "mỗi chuyển chỉ cho kết quả của hành động đã chọn" (NT30); câu nối nhắc Bài 05 bỏ vì `L06-1-02` đã nhắc. Vòng 2: "Đầu vào:" nêu tác tử tự đổi chính sách và không có $p$; "Đầu ra:" nêu tiêu chuẩn theo giá trị và phi ví dụ "không phải $v_\pi$" (bài toán dự đoán vi phạm đúng thuộc tính đầu ra; toàn bài vòng 2 mục 5A; mạch 1 vòng 2 §3.1). Vòng 2: vế "không phải $v_\pi$ cho trước" là phi ví dụ của bài toán, vi phạm đúng thuộc tính đầu ra (toàn bài vòng 2 A). "Tự" bỏ khỏi Đầu vào để bù. Vòng 3: Đầu vào thành câu "các lượt tác tử tự sinh"; "thấy đủ trạng thái" sang ghi chú diễn giả (MDP đã hàm ý).
- **Ghi chú diễn giả:** Bài toán khác bài toán dự đoán của Bài 05 ở hai chỗ. Đầu ra là một chính sách, không phải bảng giá trị của chính sách cho trước. Chính sách sinh dữ liệu do tác tử đặt và đổi trong khi học. Mỗi chuyển chỉ cho kết quả của hành động đã chọn: trên hình, nhánh lái nhanh ở Mát chưa được chọn nên không có dữ liệu. Bảng số theo cặp là bảng giá trị hành động, định nghĩa ở mạch 2. (≈ 100 âm tiết) Trạng thái thấy đủ: MDP được giả sử quan sát đầy đủ.
- **Lý do:** NT-RL-14 bước 1; NT-RL-19 (bài toán, phi ví dụ ở ghi chú diễn giả). **Mục tiêu:** khung, 1. **Liên kết:** ← nội dung; → xe đua cho bài toán một dữ liệu cụ thể.
- **Quyết định:** tách `A07` của dàn ý (định nghĩa bài toán thành trang riêng, đặt trước ví dụ; mục 7, lệch 2).

#### `L06-1-06` Ví dụ: xe đua khi hàm động lực bị che
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A06.
- **Mặt trang:**
  - hai cột. Trái: hình `racing-hidden-deck.svg` (rộng 560 px; ba nút Mát (M), Nóng (N), Quá nhiệt (Q); mỗi cạnh ghi hành động chậm (ch) hay nhanh (nh), dấu hỏi thay xác suất, phần thưởng; chú giải chữ viết tắt trên hình). Phải:
    - "$\tB\gamma=\tfrac12$; hai lượt từ Mát:"
    - bảng `Lượt | Dãy | Lợi tức`:

      | Lượt | Dãy | Lợi tức $(\tC{G_0},\tC{G_1},\dots)$ |
      |---|---|---|
      | 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(\tfrac74,-\tfrac12,-3,-10)$ |
      | 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(-\tfrac12,-3,-10)$ |

      Hai mũi tên (Mát, nhanh) của lượt 1 cùng kiểu viền, nối với hai lợi tức $\tfrac74$ và $-3$ cùng kiểu viền.
    - hiển thị (hiện dần): $$\tC{G_0}=\tA2+\tB{\tfrac12}\cdot\tA1+\tB{\tfrac14}\cdot\tA2+\tB{\tfrac18}\cdot(\tA{-10})=\tfrac74$$
  - "**Lưu ý:** nghiệm của Bài 04 chỉ để đối chiếu, tác tử không biết: $\pi_1$ nhanh ở Mát, chậm ở Nóng; $\tD{v_*}=(\tfrac72;\tfrac52)$ ở (Mát; Nóng)."
- **Số đếm:** đo 34; trần 40 (trang có hình). "Ký hiệu:" của chữ viết tắt chuyển vào chú giải hình (nhãn ≤ 5 âm tiết). Dòng "Lưu ý:" tách nghiệm đối chiếu khỏi dữ liệu của tác tử và nêu thứ tự vector (vòng 1, toàn bài 4.1; cổng NT). Nếu cột phải tràn ở 1280×720, bảng xuống dưới cả hai cột, hình giữ 560 px. Vòng 2: dòng hiển thị $G_0=\tfrac74$ cho đường tính lợi tức; hai lần (Mát, nhanh) của lượt 1 cùng kiểu viền với hai lợi tức (mạch 1 vòng 2 §3.3).
- **Ghi chú diễn giả:** Môi trường là xe đua của Bài 03, lấy từ Klein và Abbeel, CS188. Lái chậm ở Mát cho phần thưởng 1 và giữ xe ở Mát; lái nhanh ở Mát cho 2 rồi sang Mát hay Nóng, mỗi khả năng một nửa; lái chậm ở Nóng cho 1 rồi sang Mát hay Nóng; lái nhanh ở Nóng cho trừ 10 và làm xe quá nhiệt. Tác tử thấy trạng thái, hành động và phần thưởng của từng bước, không thấy các xác suất. Lợi tức tính ngược từ cuối lượt 1: $G_3=-10$, $G_2=2+\tfrac12(-10)=-3$, $G_1=1+\tfrac12(-3)=-\tfrac12$, $G_0=2+\tfrac12(-\tfrac12)=\tfrac74$. Cặp lái nhanh ở Mát xuất hiện hai lần trong lượt 1, với lợi tức $\tfrac74$ và $-3$. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 2 (ví dụ của bài toán); một môi trường cho cả bài (dàn ý mục 3). **Mục tiêu:** dữ liệu cho 1–4. **Liên kết:** ← bài toán; → bảng $V$ học từ hai lượt này.
- **Quyết định:** thêm (bản cũ dùng dãy năm ô).

#### `L06-1-07` Ví dụ: bảng $V$ không chọn được hành động
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A07 (phần Ví dụ 06.2).
- **Mặt trang:**
  - "**Nhắc lại:** lá ghi $\tD V$ của TD(0) sau hai lượt, $\alpha=\tfrac12$."
  - hình: `v-needs-p-slide.svg` (vẽ lại, H3; rộng 760 px; cây một bước từ Mát có cả hai nhánh: "chậm, +1" tới Mát $\tfrac{93}{128}$; "nhanh, +2" tách hai lá Mát $\tfrac{93}{128}$ và Nóng $-\tfrac{117}{16}$, hai cạnh ghi "?")
  - bảng:

    | $p(\mathrm M\mid\mathrm M,\mathrm{nh})$ | $\tD{Q_V(\mathrm M,\mathrm{ch})}$ | $\tD{Q_V(\mathrm M,\mathrm{nh})}$ | Chọn |
    |---|---|---|---|
    | $\tfrac12$ (thật) | $\approx1{,}36$ | $\approx0{,}35$ | chậm |
    | $1$ (môi trường khác) | $\approx1{,}36$ | $\approx2{,}36$ | nhanh |
  - hiển thị (`aligned`, ba dòng, hiện dần cùng hàng bảng; dòng ba dùng môi trường khác): $$\begin{aligned}\tD{Q_V(\mathrm M,\mathrm{ch})}&=\tA1+\tB{\tfrac12}\cdot\tfrac{93}{128}=\tfrac{349}{256}\\ \tD{Q_V(\mathrm M,\mathrm{nh})}&=\tA2+\tB{\tfrac12}\bigl(\tfrac12\cdot\tfrac{93}{128}+\tfrac12\cdot(-\tfrac{117}{16})\bigr)=\tfrac{181}{512}\\ \tD{Q_V(\mathrm M,\mathrm{nh})}&=\tA2+\tB{\tfrac12}\cdot1\cdot\tfrac{93}{128}=\tfrac{605}{256}\end{aligned}$$
  - "**Kết luận:** cùng $\tD V$, hai mô hình chọn khác nhau; thiếu $p$, cần số theo hành động."
- **Số đếm:** đo 35; trần 40 (trang có hình). Hàng thứ hai là một môi trường khác để thấy sự phụ thuộc vào $p$, không phải mô hình khớp hai lượt (vòng 1, mạch 1 §3.4); câu này ở ghi chú diễn giả. Vòng 2: "Nhắc lại:" nêu khởi tạo và chữ "ước lượng"; khối `aligned` ba dòng là đường tính của ba ô; hàng hai đổi nhãn "môi trường khác"; kết luận chỉ nói điều cây và bảng chứng tỏ (mạch 1 vòng 2 §3.4). Vòng 2, lượt mật độ: dòng "Nhắc lại:" rút gọn, giữ TD(0), hai lượt, $\alpha$. Vòng 3: Kết luận có vế lý do chuyển sang `L06-1-08` (thiếu $p$, cần số theo hành động).
- **Ghi chú diễn giả:** Đây là Ví dụ 05.10: TD(0) với bước học một nửa, bảng đầu bằng 0, trên hai lượt vừa xem. Bảng này là ước lượng, không phải giá trị đúng. Giá trị nhìn trước một bước của lái nhanh ở Mát là 2 cộng một nửa của tổng hai tích, mỗi tích là xác suất sang một trạng thái nhân giá trị ở lá. Với xác suất thật, lái nhanh được khoảng 0,35, nhỏ hơn 1,36 của lái chậm. Hàng thứ hai xét một môi trường khác, trong đó lái nhanh ở Mát luôn giữ xe ở Mát; môi trường này không sinh được hai lượt đã thấy, và chỉ dùng để cho thấy cùng bảng cho lựa chọn ngược lại. Khi biết $p$, như ở Bài 04, phép chọn làm được; đó là điều khiển có mô hình. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 2 (mốc thô thứ nhất: công cụ của Bài 05 không đủ); NT30 (cây một bước thay đoạn chữ). **Mục tiêu:** 1. **Liên kết:** ← hai lượt; → thử cách thô nhất có bảng theo cặp.
- **Quyết định:** tách `A07` của dàn ý (phần ví dụ thành trang riêng; mục 7, lệch 2).

#### `L06-1-08` Câu hỏi: chọn theo thưởng trung bình
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A08 (phần câu hỏi).
- **Mặt trang:**
  - bảng:

    | Thưởng trung bình | chậm | nhanh |
    |---|---:|---:|
    | Mát | $0$ | $0$ |
  - hộp "**Câu hỏi:** luôn chọn ô lớn nhất, đồng hạng chọn đều; lần đầu chậm. Khi nào lái nhanh ở Mát?"
  - `ol type="A"`: "Ô chậm âm.", "Hết lượt.", "Khi hai ô lại bằng nhau.", "Không bao giờ."
- **Số đếm:** đo 40; trần 40. Bốn phương án (TB13). Bảng hai ô thay dòng "Giả thiết:" (NT30); "thưởng trung bình" thay chữ $Q$, vì $Q$ chỉ dùng cho bảng giá trị hành động từ `L06-2-02` (vòng 1, mạch 1 §3.6). Không câu nối (khuôn trang câu hỏi). Vòng 2: "thử lại từ đầu" báo bảng mới bắt đầu từ $0$ (mạch 1 vòng 2 §3.5a). Vòng 2, lượt mật độ: "thử lại từ đầu" sang ghi chú diễn giả. Vòng 3: luật đồng hạng trong câu hỏi; phương án C đủ nghĩa.
- **Ghi chú diễn giả:** Đây là Ví dụ 06.3 của ghi chú, cách thô nhất có một số cho mỗi cặp: mỗi ô là trung bình các phần thưởng một bước mà cặp đó đã nhận. Ở mỗi bước, tác tử chọn ô lớn nhất ở trạng thái hiện tại; hai ô bằng nhau thì chọn đều, và lần đầu phép chọn đều cho lái chậm. Câu hỏi là cặp lái nhanh ở Mát có bao giờ nhận dữ liệu không. (≈ 85 âm tiết) Thử lại từ đầu với bảng thưởng trung bình bằng 0.
- **Lý do:** NT33 (câu hỏi của mạch 1 đặt trên mốc thô thứ hai); NT-RL-14 bước 2. **Mục tiêu:** 1. **Liên kết:** ← bảng $V$ không chọn được hành động; → lời giải.
- **Quyết định:** tách `A08` của dàn ý (câu hỏi và lời giải thành hai trang để lời giải có hình 760 px; mục 7, lệch 4). Dàn ý viết "được thử lại"; cặp chưa từng được chọn nên câu hỏi viết "được chọn lần đầu".

#### `L06-1-09` Lời giải: tham lam kẹt ở chính sách luôn chậm $\pi_{\mathrm{ch}}$
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A08 (phần lời giải).
- **Mặt trang:**
  - hình: `greedy-stuck-deck.svg` (rộng 760 px; vòng chậm ở Mát đậm, nhánh nhanh mờ ghi "không thử"; ô chậm $1$, ô nhanh $0$ mãi)
  - "**Lời giải:** D."
    - "A sai: thưởng chậm luôn dương."
    - "B sai: lượt không kết thúc."
    - "C sai: hai ô hết đồng hạng."
  - hiển thị: $$\tD{v_{\pi_{\mathrm{ch}}}(\mathrm M)}=\tA1+\tB{\tfrac12}\cdot\tA1+\tB{\tfrac14}\cdot\tA1+\cdots=2<\tfrac72=\tD{v_*(\mathrm M)}$$
  - "Ô chậm ghi thưởng $\tA1$, giá trị dài hạn là $2$: ô theo cặp cần ghi lợi tức."
- **Số đếm:** đo 40; trần 40 (trang có hình). Một công thức hiển thị: thưởng một bước là 1, giá trị dài hạn của chính sách luôn chậm là 2 (vòng 1, mạch 1 §3.6). Tên $\pi_{\mathrm{ch}}$ ở tiêu đề và trên hình. Vòng 2: ba dòng loại phương án rút ngắn; dòng mới nối thưởng một bước với lợi tức theo cặp bằng hai lần lái nhanh ở Mát của lượt 1 (mạch 1 vòng 2 §3.5c). Vòng 3: câu cuối dựa vào dòng hiển thị trên trang (thưởng 1, giá trị 2); cặp $\tfrac74$, $-3$ sang ghi chú diễn giả.
- **Ghi chú diễn giả:** Sau lần chọn đầu, ô lái chậm ở Mát bằng 1 và ô lái nhanh vẫn bằng 0, nên tác tử lái chậm mãi. Lượt không kết thúc và Nóng không bao giờ được ghé. Chính sách được thực hiện ở Mát là chính sách luôn chậm; giá trị của nó là tổng chiết khấu của các phần thưởng 1, tức 2, so với giá trị tối ưu ba rưỡi của Bài 04. Nhận xét 06.2: khi chọn tham lam, một cặp có ước lượng thấp hơn cực đại của hàng không được chọn, không nhận dữ liệu, và ước lượng sai của nó không được sửa. Mốc 2 ở Mát là con số các thuật toán của bài được so với. (≈ 130 âm tiết) Cùng thưởng 2, hai lần lái nhanh ở Mát có lợi tức $\tfrac74$ và $-3$; mạch 2 dùng cặp số này cho lần ghé đầu và phương sai.
- **Lý do:** NT33 (lời giải phân biệt đáp án đúng với từng phương án sai); NT-RL-14 bước 2 (mốc thô có số). **Mục tiêu:** 1. **Liên kết:** ← câu hỏi; → ứng dụng.
- **Quyết định:** tách `A08` của dàn ý (xem `L06-1-08`).

#### `L06-1-10` Ứng dụng: học điều khiển từ tương tác
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`. Mã dàn ý A09.
- **Mặt trang:**
  - câu nối: "Như xe đua, mỗi hệ chỉ thấy kết quả của hành động đã chọn."
  - hình: `applications-ctrl-deck.svg` (rộng 820 px; bốn hàng: tàu lượn theo cột khí nóng, bộ điều khiển bộ nhớ DRAM, DQN trên Atari, Lunar Lander của bài thực hành; cột hành động cần chọn và cột thuật toán)
- **Số đếm:** đo 14 (cộng nhãn hình dài hơn 5 âm tiết); trần 40 (trang có hình). Câu "Hai hàng giữa thay bảng bằng xấp xỉ hàm …" bỏ: nó dùng khái niệm chưa có (vòng 1, mạch 1 §3.7). Nguồn ở ghi chú diễn giả (`CLAUDE.md` của học phần: nguồn không lên mặt trang). Vòng 3: câu nối nối với xe đua (chỉ thấy kết quả của hành động đã chọn).
- **Ghi chú diễn giả:** Nguồn: Reddy và cộng sự (2016) học góc nghiêng cánh và góc tấn của tàu lượn bằng Sarsa một bước trên các ô thô, mỗi chiều ba khoảng (Sutton và Barto 2018, §16.8). Ipek và cộng sự (2008) dùng Sarsa chọn lệnh cho bộ điều khiển bộ nhớ, giá trị hành động lưu bằng mã hóa ô xếp (§16.4). DQN (Mnih và cộng sự 2015) dùng mục tiêu của Q-learning với mạng nơ-ron và hành vi ε-tham lam (§16.5). Bài thực hành chạy Sarsa và Q-learning trên bảng 2 187 ô, bốn hành động. (≈ 135 âm tiết)
- **Lý do:** NT-RL-14 bước 3 (ứng dụng có nguồn, năm ở ghi chú diễn giả theo `order_check.py`). **Mục tiêu:** khung. **Liên kết:** ← mốc tham lam; → vấn đề trung tâm.
- **Quyết định:** thêm (bản cũ không có trang ứng dụng riêng).

#### `L06-1-11` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`. Mã dàn ý A05.
- **Mặt trang:**
  - hộp "**Câu hỏi:** Khi không biết hàm động lực, tìm một chính sách tốt từ các lượt tương tác thế nào?"
- **Số đếm:** đo 20; trần 40. Chỉ một hộp "Câu hỏi:" (NT11); câu nối cũ bỏ, hai nhu cầu ở ghi chú diễn giả và ở câu nối `L06-2-01`, `L06-2-03`. Câu hỏi giữ đúng câu của ghi chú (NT3).
- **Ghi chú diễn giả:** Bài trả lời câu hỏi theo ba bước. Mạch 2 lấy trung bình lợi tức theo từng cặp và cải thiện bằng chính sách ε-tham lam sau mỗi lượt; cách này chờ hết lượt. Mạch 3, Sarsa, cập nhật sau mỗi chuyển bằng mục tiêu một bước, và học giá trị của chính sách đang thăm dò. Mạch 4, Q-learning, dùng mục tiêu cực đại để học giá trị tối ưu từ dữ liệu của chính sách thăm dò. Mỗi câu trả lời có điều kiện riêng về thăm dò và bước học. (≈ 120 âm tiết)
- **Lý do:** NT11 (một hộp "Câu hỏi:"; câu trả lời từng mạch chỉ ở ghi chú diễn giả). **Mục tiêu:** khung. **Liên kết:** ← ứng dụng; → mạch 2 thừa hưởng hai nhu cầu.
- **Quyết định:** sửa vị trí `A05` của dàn ý (từ sau nội dung về cuối mạch 1, như deck 05; câu hỏi đến sau khi hai thiếu sót đã có số; mục 7, lệch 2).

**Thời lượng mạch 1:** bìa 0,5; tiên quyết 1,5; mục tiêu 1; nội dung 1; bài toán 1,5; xe đua 2; bảng $V$ 2; câu hỏi 1,5; lời giải 1; ứng dụng 1; vấn đề trung tâm 1 → 14 phút.

### Mạch 2. Điều khiển bằng Monte Carlo với chính sách ε-tham lam

`#/2`, `data-mach="chinh" data-bai-toan="1"`, 22 trang (`L06-2-00`–`L06-2-21`), 38 phút; ghi chú §2.1–§2.4.

**Dòng dẫn (cho người viết, không lên trang).** Từ hai thiếu sót của mạch 1, dựng bảng $Q$ theo cặp, chính sách ε-tham lam, lớp ε-mềm và Mệnh đề 06.7; rồi thay $q_\pi$ bằng trung bình lợi tức để được điều khiển Monte Carlo, chạy tay trên hai lượt, và đánh giá: điểm dừng với $\varepsilon$ cố định, GLIE, chi phí, chờ hết lượt.

**Câu chuyện.** Giá trị hành động $q_\pi$ chọn được hành động tốt hơn mà không đọc $p$, nên tác tử lưu một bảng $Q$ theo cặp. Để mọi cặp còn được thử, chính sách ε-tham lam dành phần $\varepsilon$ chọn đều; mọi chính sách ε-tham lam thuộc lớp ε-mềm, và trong lớp này cải thiện ε-tham lam không làm giảm giá trị, rồi dừng ở chính sách ε-mềm tốt nhất, trên xe đua thiếu $\tfrac{189}{134}$ ở Mát so với $v_*$. Điều khiển Monte Carlo thay $q_\pi$ bằng trung bình lợi tức ở lần ghé đầu của từng cặp và đặt lại chính sách ε-tham lam sau mỗi lượt; hai lượt cho bảng $(-\tfrac12;-\tfrac58;-\tfrac12;-10)$. Với $\varepsilon$ cố định, điểm dừng là chính sách ε-mềm tốt nhất; muốn tiến tới $\pi_*$, thăm dò phải giảm theo GLIE, và với lịch đó chưa có định lý hội tụ. Mọi cập nhật chờ lượt kết thúc.

**Thứ tự trên deck.** tiêu đề → tính chất (giá trị hành động chọn được hành động; bảng $Q$; thăm dò và khai thác; ε-tham lam: định nghĩa, ví dụ và phi ví dụ; lớp ε-mềm; Mệnh đề 06.7 và ý tưởng chứng minh; lặp chính sách ε-mềm) → ý tưởng Monte Carlo (hình vòng lặp; quy tắc cập nhật có thay số) → listing → chạy tay lượt 1, lượt 2 → cài đặt → đánh giá (GLIE; hai lịch; hội tụ; chệch, phương sai và chi phí) → câu hỏi → bài tập. Không kết quả đánh giá nào nằm giữa ý tưởng và chạy tay (bài học Bài 05).

**Cụm khái niệm (NT-RL-19).**
- *Chính sách ε-tham lam* (tầng đủ): bài toán `L06-2-03` (tham lam thuần không sửa được ô chưa chọn) → định nghĩa và trực quan `L06-2-04` → ví dụ và phi ví dụ `L06-2-05` → quan hệ `L06-2-05` (trường hợp riêng $\varepsilon=0$, $\varepsilon=1$), `L06-2-06` (ε-tham lam ⊂ ε-mềm) → kiểm `L06-2-20`. Từ ví dụ sang công thức: hàng $(0;\tfrac74)$ của bảng sau lượt 1 (`L06-2-02`) là hàng được thay số ở `L06-2-04`, `L06-2-05`.
- *Bảng giá trị hành động ước lượng* (tầng gọn): `L06-2-02` (định nghĩa, ví dụ là bảng sau lượt 1, phi ví dụ trên mặt trang: "bảng $V$ chỉ có một số mỗi trạng thái, nên không phân biệt hai hành động").
- *Thăm dò và khai thác* (tầng gọn): `L06-2-03` (bảng hai hàng gắn với chỗ kẹt của mạch 1; phi ví dụ trên mặt trang: "chọn đều giữa hai ô bằng nhau vẫn là khai thác").
- *Thăm dò và khai thác* (tầng gọn): `L06-2-03` (ví dụ là hai lựa chọn ở Mát sau bước đầu của mạch 1).
- *Chính sách ε-mềm* (tầng gọn, dạng tổng quát của ε-tham lam): `L06-2-06` (ví dụ $(0{,}4;0{,}6)$, phi ví dụ $\pi_1$).
- *GLIE* (tầng gọn): `L06-2-16` → `L06-2-17` (ví dụ $1/n$; hai phi ví dụ $\tfrac12$ cố định và $1/n^2$).

#### `L06-2-00` Điều khiển bằng Monte Carlo với chính sách ε-tham lam (điểm vào mạch 2)
- **Dữ liệu:** `section.strand-title`, `id="mach-2"`, `data-buoc="tieu-de-mach"`. Mã dàn ý B00.
- **Mặt trang:**
  - h2: `span.strand-number` "2." + "Điều khiển bằng Monte Carlo với chính sách ε-tham lam"
  - `p.strand-keys strand-keys-list`, năm `span.key`:
    - "cải thiện theo giá trị hành động không cần mô hình"
    - "thăm dò bằng chính sách ε-tham lam"
    - "cải thiện không giảm giá trị trong lớp ε-mềm"
    - "điều khiển Monte Carlo ước lượng từng cặp bằng lợi tức"
    - "tham lam trong giới hạn với thăm dò vô hạn"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: bảng $V$ không so được hai hành động khi không đọc $p$, và chọn tham lam thuần kẹt ở giá trị 2. Việc của mạch: học bảng theo cặp, giữ thăm dò bằng chính sách ε-tham lam, cải thiện trong lớp ε-mềm, và thay giá trị đúng bằng trung bình lợi tức. Đầu ra: thuật toán điều khiển Monte Carlo, bảng sau hai lượt, điểm dừng với $\varepsilon$ cố định, điều kiện GLIE, và giới hạn: mọi cập nhật chờ hết lượt. (≈ 100 âm tiết)
- **Lý do:** NT-RL-18 (h2 và khóa là kiến thức thu được). **Mục tiêu:** 1, 2, 5. **Liên kết:** ← vấn đề trung tâm; → giá trị hành động.
- **Quyết định:** sửa `B00` của dàn ý (vòng 1: khóa nêu kiến thức thu được, không nêu kết luận thiếu điều kiện như "giữ xác suất dương", "để có thể tiến tới"; tên GLIE chỉ xuất hiện từ `L06-2-16`).

#### `L06-2-01` Giá trị hành động chọn được hành động
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B01.
- **Mặt trang:**
  - câu nối: "Phép chọn chỉ đọc một hàng của $\tD{q_\pi}$, lợi tức kỳ vọng theo cặp."
  - hiển thị (`aligned`, Nhận xét 06.3): $$\begin{aligned}\pi'(s)&\in\arg\max_a\tD{q_\pi(s,a)}\\ \max_a\tD{q_\pi(s,a)}&\ge\sum_a\pi(a\mid s)\,\tD{q_\pi(s,a)}=\tD{v_\pi(s)}\ \Rightarrow\ \tD{v_{\pi'}}\ge\tD{v_\pi}\end{aligned}$$
  - "**Ví dụ.** $\pi_{\mathrm{deu}}$ chọn mỗi hành động $\tfrac12$; số đúng, chỉ để đối chiếu."
  - bảng:

    | | $\tD{q_{\pi_{\mathrm{deu}}}}$, chậm | $\tD{q_{\pi_{\mathrm{deu}}}}$, nhanh | $\tD{v_{\pi_{\mathrm{deu}}}}$ | $\tD{v_{\pi_{\mathrm{ch}}}}$ (tham lam theo $\tD q$) |
    |---|---|---|---|---|
    | Mát | **$\tfrac{29}{17}$** | $\tfrac{19}{17}$ | $\tfrac{24}{17}$ | $2$ |
    | Nóng | **$\tfrac{2}{17}$** | $-10$ | $-\tfrac{84}{17}$ | $2$ |
- **Số đếm:** đo 35; trần 40. Câu nối nêu nghĩa của $q_\pi$ thay dòng "Nhắc lại:" riêng. Dòng "Ví dụ:" nói số trong bảng là giá trị đúng, chỉ để đối chiếu (vòng 1, toàn bài 4.1; mạch 2 §3.1). Cột cuối cách cột $\tD{q}$ bằng một đường kẻ dọc. Vòng 2: đầu cột cuối ghi "(tham lam theo $q$)", để thấy $\pi'=\pi_{\mathrm{ch}}$; "Ví dụ." theo danh sách nhãn (toàn bài vòng 2 K; mạch 2 vòng 2 §4.13).
- **Ghi chú diễn giả:** Dòng hai của công thức là lý do: cực đại của một hàng không nhỏ hơn trung bình có trọng số của chính hàng đó, và trung bình đó là $v_\pi(s)$; Định lý 04.14 cho kết luận. Phép chọn chỉ đọc hàng $q_\pi(s,\cdot)$, gồm $m(s)$ số, không đọc $p$: đây là chỗ giá trị hành động hơn bảng $V$. Ở ví dụ, chính sách chọn đều có giá trị tính ở Bài 04; tham lam chọn chậm ở cả hai trạng thái, tức chính sách luôn chậm, và giá trị ở Mát tăng từ khoảng 1,41 lên 2, ở Nóng từ âm 4,94 lên 2. (≈ 130 âm tiết)
- **Lý do:** NT-RL-14 bước 4 (tính chất thứ nhất, nối hai công cụ của mạch 1). **Mục tiêu:** 1. **Liên kết:** ← tiêu đề mạch; → tác tử chỉ có ước lượng của $q_\pi$.
- **Quyết định:** sửa (bản cũ "Bảng giá trị hành động" trên dãy năm ô; số mới theo Ví dụ 06.4).

#### `L06-2-02` Bảng giá trị hành động ước lượng
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B02.
- **Mặt trang:**
  - hộp "**Định nghĩa.**" (Định nghĩa 06.4): "Bảng giá trị hành động ước lượng (estimated action-value table) $\tD Q$: một số $\tD{Q(s,a)}$ mỗi cặp."
  - bảng (bảng $\tD V$ sau hai lượt bên trái, bảng $\tD Q$ sau lượt 1 bên phải, cùng hàng):

    | sau lượt 1 | $\tD V$ | $\tD Q$, chậm | $\tD Q$, nhanh |
    |---|---:|---:|---:|
    | Mát | $\tfrac{93}{128}$ | $0$ (chưa ghé) | **$\tC{G_0}=\tfrac74$** |
    | Nóng | $-\tfrac{117}{16}$ | **$\tC{G_1}=-\tfrac12$** | $\tC{G_3}=-10$ |

    Mỗi ô của $\tD Q$ ghi lợi tức lần ghé đầu của cặp trong lượt 1, lấy từ bảng lợi tức của xe đua.
  - "Bảng $\tD V$ không phân biệt hai hành động."
- **Số đếm:** đo 34; trần 40. Phi ví dụ viết thành câu đủ chủ vị, có thuộc tính bị vi phạm (cổng NT; NT-RL-20; nhãn "Phi ví dụ:" không thuộc danh sách nhãn). Ô $0$ có viền nét đứt và chữ "chưa ghé". Bảng $\tD Q$ luôn viết hai hàng Mát, Nóng và hai cột chậm, nhanh; không dùng vector bốn số (cổng NT, mạch 2 §3.6). Câu nối bỏ: định nghĩa nối thẳng với bảng đúng của `L06-2-01`. Vòng 2: ba ô của $Q$ ghi lợi tức lần ghé đầu ($G_0$, $G_1$, $G_3$), nối về bảng lợi tức của `L06-1-06`; dòng mô tả dưới bảng không lên chữ (mạch 2 vòng 2 §4.7; quyết định 2 của điều phối viên). Vòng 2, lượt mật độ: phi ví dụ rút còn "Bảng $V$ không phân biệt hai hành động". Vòng 3: ô góc bảng ghi "sau lượt 1".
- **Ghi chú diễn giả:** Tác tử không có giá trị đúng của trang trước, nên lưu một bảng ước lượng theo cặp. Bảng bên phải là lợi tức ở lần ghé đầu của mỗi cặp trong lượt 1; ô lái chậm ở Mát chưa được ghé nên giữ giá trị đầu 0. Bảng bên trái là bảng giá trị trạng thái học bằng TD(0) ở mạch 1: một số mỗi trạng thái, nên không có số để so hai hành động. Ở mỗi hàng, ô in đậm là ô lớn nhất. (≈ 100 âm tiết)
- **Lý do:** NT-RL-19 (khái niệm gọn: định nghĩa, ví dụ số, phi ví dụ nêu thuộc tính vi phạm). **Mục tiêu:** 1. **Liên kết:** ← giá trị hành động; → bảng chỉ được sửa ở cặp được chọn.
- **Quyết định:** thêm (bản cũ "Bảng giá trị hành động" không có phi ví dụ; số mới).

#### `L06-2-03` Thăm dò và khai thác
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B03.
- **Mặt trang:**
  - bảng:

    | | Ở Mát, sau lần đầu |
    |---|---|
    | Khai thác (exploitation): chọn ô lớn nhất | chậm, ô bằng 1 |
    | Thăm dò (exploration): thử hành động khác | nhanh: ô đang 0 được sửa |
  - "Cần trộn khai thác với thăm dò."
- **Số đếm:** đo 34; trần 40. Đầu cột gọi lại tình huống của `L06-1-08`, `L06-1-09` (vòng 1, mạch 2 §3.1). Phi ví dụ trên mặt trang (cổng NT): chọn đều giữa hai ô cùng lớn nhất là khai thác, vì hành động được chọn vẫn có ô lớn nhất. Câu nối cũ bỏ; ý "bảng chỉ được sửa ở cặp được chọn" nằm ở cột phải. Vòng 2: đầu cột "Ở Mát, sau lần đầu"; ô thăm dò "ô 0 có dữ liệu". Vế "vì ô nào cũng lớn nhất" ở ghi chú diễn giả (trần). Vòng 2, lượt mật độ: câu "chọn đều giữa hai ô bằng nhau vẫn là khai thác" sang ghi chú diễn giả; `L06-2-05` nêu trường hợp đồng hạng. Vòng 3: câu nêu bài toán mở ε-tham lam; ô thăm dò đủ nghĩa.
- **Ghi chú diễn giả:** Xét lại chỗ kẹt của mạch 1. Bảng chỉ được sửa ở những cặp mà chính sách chọn. Khai thác chọn ô lớn nhất, ở đây lái chậm với ô bằng 1. Thăm dò thử hành động khác để cập nhật ước lượng của chính hành động đó; chỉ khi lái nhanh ở Mát được chọn, ô bằng 0 mới nhận dữ liệu. Ở bước đầu của chỗ kẹt, hai ô cùng bằng 0 và phép chọn đều cho lái chậm: đó vẫn là khai thác, vì cả hai hành động đều có ô lớn nhất. (≈ 120 âm tiết) Chọn đều giữa hai ô bằng nhau vẫn là khai thác, vì ô nào cũng lớn nhất; lần chọn đầu ở chỗ kẹt là như vậy. Chọn đều giữa hai ô bằng nhau vẫn là khai thác.
- **Lý do:** NT-RL-19 (khái niệm gọn, ví dụ là chỗ kẹt đã có số); bài toán mở khái niệm ε-tham lam. **Mục tiêu:** 1. **Liên kết:** ← bảng $Q$; → quy tắc chọn giữ xác suất dương.
- **Quyết định:** sửa (bản cũ "Nhu cầu thăm dò"; nhãn "Nhu cầu" bỏ theo NT14; hình thu nhỏ của dàn ý thay bằng bảng vì hình đã ở `L06-1-09`).

#### `L06-2-04` Chính sách ε-tham lam (ε-greedy)
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B04.
- **Mặt trang:**
  - hộp "**Định nghĩa.**" (Định nghĩa 06.5): "Với $\varepsilon\in[0,1]$, ε-tham lam theo $\tD Q$:"
  - hiển thị (`aligned`, hai dòng): $$\begin{aligned}\pi_\varepsilon(a\mid s)&=\underbrace{\frac{\varepsilon}{m(s)}}_{(1)}+\underbrace{(1-\varepsilon)\,\frac{\mathbf 1\{a\in\mathcal G_Q(s)\}}{\lvert\mathcal G_Q(s)\rvert}}_{(2)}\\ \mathcal G_Q(s)&=\arg\max_a\tD{Q(s,a)}\end{aligned}$$
  - chú giải: "(1) phần chọn đều, tổng $\varepsilon$; (2) phần khai thác, chia đều trên tập tham lam."
  - hiển thị (thay số, Mát sau lượt 1): $$\tD{Q(\mathrm M,\cdot)}=(0;\tfrac74),\ \varepsilon=\tfrac12:\qquad \pi_\varepsilon(\mathrm{nh}\mid\mathrm M)=\tfrac14+\tfrac12=\tfrac34,\qquad \pi_\varepsilon(\mathrm{ch}\mid\mathrm M)=\tfrac14$$
  - "**Trực quan.** Với $\varepsilon>0$, mọi hành động có xác suất dương."
- **Số đếm:** đo 35; trần 40. Hai công thức hiển thị (TB12; khối `aligned` tính một). Dòng thay số gắn với hàng Mát sau lượt 1, có một hành động tham lam (vòng 1, mạch 2 §3.3). Dòng "Trực quan." sửa câu cũ "không cặp nào bị bỏ mãi", vốn mạnh hơn điều đã chứng minh (cổng NT; vòng 1, mạch 2 §3.2). Vòng 2: hộp định nghĩa gọi tên đối tượng "ε-tham lam theo $Q$" (mạch 2 vòng 2 §4.13). Vòng 2, lượt mật độ: "ở mỗi lần ghé" bỏ khỏi dòng Trực quan.
- **Ghi chú diễn giả:** Định nghĩa 06.5. Phần thứ nhất chia đều khối $\varepsilon$ cho mọi hành động; phần thứ hai chia khối còn lại cho các hành động đạt cực đại của hàng, chia đều khi đồng hạng. Ở Mát sau lượt 1, chỉ lái nhanh là tham lam, nên lái nhanh nhận một phần tư cộng một nửa, lái chậm nhận một phần tư. Xác suất dương ở mỗi lần ghé chưa bảo đảm mọi cặp được thử vô hạn lần: còn cần trạng thái được ghé vô hạn lần, và nếu $\varepsilon$ giảm thì giảm đủ chậm; điều này ở trang ba lịch thăm dò. (≈ 135 âm tiết)
- **Lý do:** NT31, NT32 (công thức trung tâm của mạch, số hạng có nhãn, dòng thay số, dòng "Trực quan."); NT-RL-19 (định nghĩa và trực quan). **Mục tiêu:** 1. **Liên kết:** ← thăm dò; → ví dụ và phi ví dụ.
- **Quyết định:** sửa (bản cũ "Chính sách ε-tham lam" không có nhãn số hạng và đồng hạng).

#### `L06-2-05` Chính sách ε-tham lam: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B05.
- **Mặt trang:**
  - hình: `eps-greedy-bars-slide.svg` (vẽ lại, H6; rộng 820 px; ba khung, mỗi thanh chia hai phần "chọn đều" và "khai thác" bằng nền và kiểu gạch, vạch sàn $\tfrac14$; khung trái "sau lượt 1": chậm $\tfrac14$, nhanh $\tfrac14+\tfrac12$; khung giữa "đồng hạng": mỗi thanh $\tfrac14+\tfrac14$; khung phải "luôn nhanh": chậm $0$, khoảng thiếu tới vạch được khoanh)
  - "**Ví dụ.** Đồng hạng thì phần khai thác chia đôi."
  - "Chính sách luôn nhanh không là ε-tham lam: lái chậm có $0<\tfrac14$."
  - "Với $\varepsilon=0$ được chính sách tham lam, với $\varepsilon=1$ được $\pi_{\mathrm{deu}}$."
- **Số đếm:** đo 33 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Câu nối bỏ: tên ba khung trên hình. Phi ví dụ viết thành câu (cổng NT). Hai trường hợp riêng chuyển từ `L06-2-06` lên đây, chủ thể là chính sách ε-tham lam (cổng NT).
- **Ghi chú diễn giả:** Ba phân phối ở Mát với $\varepsilon$ một nửa. Khung trái là bảng sau lượt 1: lái nhanh là tham lam, nhận phần chọn đều một phần tư và phần khai thác một nửa. Khung giữa là bảng toàn 0: hai hành động đồng hạng, phần khai thác chia đôi. Khung phải là chính sách luôn nhanh: lái chậm có xác suất 0, dưới sàn một phần tư, nên không phải ε-tham lam và ô lái chậm không được thử lại. DQN trên Atari dùng chính sách ε-tham lam với $\varepsilon$ giảm tuyến tính trong một triệu khung hình đầu rồi giữ nhỏ (Sutton và Barto 2018, §16.5, tr. 439). (≈ 145 âm tiết)
- **Lý do:** NT-RL-19 (hai ví dụ khác ở đặc điểm không thiết yếu, một phi ví dụ nêu đối tượng, thuộc tính vi phạm, lý do); NT30 (hình thay đoạn chữ). **Mục tiêu:** 1. **Liên kết:** ← định nghĩa; → lớp rộng hơn cho bước cải thiện.
- **Quyết định:** thêm.

#### `L06-2-06` Lớp ε-mềm: chính sách cũ chỉ cần giữ sàn
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B06.
- **Mặt trang:**
  - hộp "**Định nghĩa.**" (Định nghĩa 06.6): "$\pi$ là ε-mềm (ε-soft) nếu $\pi(a\mid s)\ge\varepsilon/m(s)$ với mọi $s$, $a$."
  - "Mọi chính sách ε-tham lam là ε-mềm."
  - "$\pi_1$ không ε-mềm với $\varepsilon=\tfrac12$: ở Mát, lái chậm có xác suất $0<\tfrac14$."
  - hình: `eps-soft-sets-slide.svg` (vẽ lại, H7; rộng 760 px; nhãn chung "ở Mát, $\varepsilon=\tfrac12$"; ba tập lồng nhau "mọi chính sách" ⊃ "ε-mềm" ⊃ "ε-tham lam"; điểm $(\tfrac14;\tfrac34)$, $(\tfrac12;\tfrac12)$, $(\tfrac34;\tfrac14)$ trong tập ε-tham lam; $(0{,}4;0{,}6)$ chỉ trong ε-mềm; $(0;1)$ ngoài ε-mềm)
- **Số đếm:** đo 32 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Câu nối bỏ. Phi ví dụ $\pi_1$ viết thành câu có thuộc tính bị vi phạm (cổng NT). Hình thêm điểm $(\tfrac34;\tfrac14)$ để đủ ba phân phối ε-tham lam, và ghi rõ phạm vi "ở Mát" (vòng 1, mạch 2 §3.3, §4). Vòng 2: tiêu đề nêu lý do chuyển từ `L06-2-05`: Mệnh đề 06.7 chỉ đòi chính sách cũ giữ sàn, nên cần lớp rộng hơn ε-tham lam (quyết định 3 của điều phối viên).
- **Ghi chú diễn giả:** Mọi chính sách ε-tham lam là ε-mềm: đó là chính sách ε-mềm dồn cả khối $1-\varepsilon$, chia đều, vào các hành động tham lam. Phân phối 0,4 và 0,6 là ε-mềm vì 0,4 không nhỏ hơn một phần tư, nhưng không là ε-tham lam theo bảng nào. Chính sách $\pi_1$ không là ε-mềm khi $\varepsilon$ dương: ở Mát, lái chậm có xác suất 0. Chính sách tham lam là ε-tham lam với $\varepsilon$ bằng 0 nhưng nằm ngoài lớp ε-mềm với $\varepsilon$ bằng một nửa. DQN và bài thực hành dùng chính sách ε-tham lam với $\varepsilon$ giảm tuyến tính rồi giữ ở một giá trị nhỏ. (≈ 145 âm tiết)
- **Lý do:** NT-RL-19 (quan hệ tổng quát–riêng nói trên mặt trang; ví dụ, phi ví dụ trên hình). **Mục tiêu:** 1. **Liên kết:** ← ví dụ ε-tham lam; → cải thiện trong lớp ε-mềm.
- **Quyết định:** thêm.

#### `L06-2-07` Cải thiện trong lớp ε-mềm
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B07.
- **Mặt trang:**
  - hộp "**Mệnh đề.**" (Mệnh đề 06.7):
    - "**Giả thiết:** MDP hữu hạn, $\tB\gamma<1$; $\pi$ là ε-mềm; $\pi'$ là ε-tham lam theo $\tD{q_\pi}$, cùng $\varepsilon<1$."
    - "**Kết luận:** với mọi $s$,"
    - hiển thị: $$\sum_a\pi'(a\mid s)\,\tD{q_\pi(s,a)}\ge\tD{v_\pi(s)},\qquad \tD{v_{\pi'}(s)}\ge\tD{v_\pi(s)}$$
  - "**Ví dụ.** $\pi_{\mathrm{deu}}$, $\varepsilon=\tfrac12$, $\pi'$ chậm với xác suất $\tfrac34$:"
  - hiển thị (`aligned`): $$\begin{aligned}\mathrm M:&\quad\tfrac34\cdot\tD{\tfrac{29}{17}}+\tfrac14\cdot\tD{\tfrac{19}{17}}=\tfrac{53}{34}\ \ge\ \tfrac{48}{34}=\tD{v_{\pi_{\mathrm{deu}}}(\mathrm M)}\\ \mathrm N:&\quad\tfrac34\cdot\tD{\tfrac{2}{17}}+\tfrac14\cdot(-10)=-\tfrac{41}{17}\ \ge\ -\tfrac{84}{17}=\tD{v_{\pi_{\mathrm{deu}}}(\mathrm N)}\end{aligned}$$
- **Số đếm:** đo 34; trần 40. Hai công thức hiển thị (TB12). Câu nối cũ bỏ: dòng "Giả thiết:" nói đúng điều đó. Chín công thức nội dòng (mục 8, điểm 3). Vòng 2: "Thay số:" thành "Ví dụ." (nhãn được phép).
- **Ghi chú diễn giả:** Bước cải thiện của trang trước cho chính sách tham lam, và chính sách đó không thăm dò. Mệnh đề thay nó bằng chính sách ε-tham lam theo giá trị hành động của chính sách cũ. Giả thiết then chốt là chính sách cũ thuộc lớp ε-mềm; không cần nó là ε-tham lam. Thay số từ chính sách chọn đều: chậm là tham lam ở cả hai trạng thái, nên chính sách mới chọn chậm ba phần tư; vế trái lớn hơn giá trị cũ ở cả Mát và Nóng. Khi $\varepsilon$ bằng 0, mệnh đề là bước cải thiện tham lam của trang giá trị hành động. (≈ 130 âm tiết)
- **Lý do:** NT-RL-14 bước 4 (kết quả chính của phần tính chất, có giả thiết và thay số). **Mục tiêu:** 1. **Liên kết:** ← lớp ε-mềm; → vì sao bất đẳng thức đúng.
- **Quyết định:** sửa (bản cũ "Cải thiện chính sách ε-tham lam" trên dãy năm ô). Kết luận theo ghi chú: không có vế "dấu bằng khi và chỉ khi" của dàn ý; vế đó là Nhận xét 06.8 ở `L06-2-09` (mục 7, lệch 5).

#### `L06-2-08` Ý tưởng chứng minh: cải thiện trong lớp ε-mềm
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`, `data-bai-toan="1"`. Mã dàn ý B08.
- **Mặt trang:**
  - `ol`:
    - "Tách $\pi$: phần chọn đều cộng $(1-\varepsilon)w$; $w\ge0$ vì $\pi$ là ε-mềm, tổng $w$ bằng 1."
    - hiển thị: $$w(a)=\frac{\pi(a\mid s)-\varepsilon/m(s)}{1-\varepsilon};\qquad \pi_{\mathrm{deu}},\ \varepsilon=\tfrac12:\ \ w(\mathrm{ch})=\frac{\tfrac12-\tfrac14}{\tfrac12}=\tfrac12$$
    - "Phần chọn đều giữ nguyên; trung bình theo $w$ không vượt cực đại:"
    - hiển thị (`aligned`, hai dòng, phần chọn đều gạch dưới cùng kiểu ở hai dòng): $$\begin{aligned}\tD{v_\pi(s)}&=\underline{\tfrac{\varepsilon}{m(s)}\textstyle\sum_a\tD{q_\pi(s,a)}}+(1-\varepsilon)\textstyle\sum_aw(a)\,\tD{q_\pi(s,a)}\\ &\le\underline{\tfrac{\varepsilon}{m(s)}\textstyle\sum_a\tD{q_\pi(s,a)}}+(1-\varepsilon)\max_a\tD{q_\pi(s,a)}=\textstyle\sum_a\pi'(a\mid s)\,\tD{q_\pi(s,a)}\end{aligned}$$
    - "Định lý cải thiện chính sách cho $\tD{v_{\pi'}}\ge\tD{v_\pi}$."
  - "**Lưu ý:** $\pi_1$ cho $w(\mathrm{ch})=-\tfrac12<0$."
- **Số đếm:** đo 42; trần 50 (trang "Ý tưởng chứng minh: …"). Hai công thức hiển thị (TB12). Tên định lý thay số hiệu "Định lý 04.14" (vòng 1, toàn bài 5.3). Ví dụ trọng số hợp lệ đặt trong công thức của $w$, phi ví dụ $\pi_1$ ở dòng "Lưu ý:" (vòng 1, mạch 2 §3.4). Câu nối bỏ. Vòng 2: dòng 1 nêu tổng $w$ bằng 1; dòng 3 nêu đúng lý do "trung bình theo $w$ không vượt cực đại" (mạch 2 vòng 2 §4.11).
- **Ghi chú diễn giả:** Cố định một trạng thái. Vì $\pi$ là ε-mềm, mỗi xác suất trừ đi sàn vẫn không âm, nên $w$ là một phân phối. Giá trị của chính sách cũ là phần chọn đều cộng trung bình theo $w$ của hàng giá trị hành động. Thay trung bình đó bằng cực đại, ta được vế trái của mệnh đề, vì chính sách ε-tham lam đặt khối $1-\varepsilon$ đúng vào cực đại. Bất đẳng thức này là giả thiết của Định lý 04.14, phát biểu cho mọi chính sách mới kể cả ngẫu nhiên. Với $\pi_1$, xác suất lái chậm ở Mát bằng 0, nhỏ hơn sàn, nên trọng số âm và lập luận gãy. (≈ 140 âm tiết)
- **Lý do:** NT4, NT6 (ý tưởng chứng minh của kết quả chính trên trang riêng, ba bước); bài học Bài 05 (mỗi kết quả chính có dòng "Ý tưởng chứng minh" trên mặt trang). **Mục tiêu:** 1. **Liên kết:** ← mệnh đề; → lặp lại bước cải thiện.
- **Quyết định:** sửa (bản cũ "Chứng minh: cải thiện chính sách ε-tham lam" là chứng minh đủ; còn ba bước, chứng minh đủ ở ghi chú).

#### `L06-2-09` Lặp chính sách ε-mềm trên xe đua
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B09.
- **Mặt trang:**
  - "**Ký hiệu:** tâm là chính sách tham lam ứng với phần khai thác."
  - bảng (đánh giá đúng rồi cải thiện ε-tham lam, $\varepsilon=\tfrac12$; ô in đậm là hành động thắng ở Mát, mũi tên từ ô đó tới tâm của hàng sau):

    | Vòng | Chính sách | $\tD{v(\mathrm M)}$ | $\tD{q(\mathrm M,\mathrm{ch})}$ | $\tD{q(\mathrm M,\mathrm{nh})}$ |
    |---:|---|---:|---:|---:|
    | 0 | $\pi_{\mathrm{deu}}$ | $\tfrac{24}{17}$ | **$\tfrac{29}{17}$** | $\tfrac{19}{17}$ |
    | 1 | tâm $\pi_{\mathrm{ch}}$ | $\tfrac{116}{57}$ | $\tfrac{115}{57}$ | **$\tfrac{119}{57}$** |
    | 2 | tâm $\pi_1$, dừng | $\tfrac{140}{67}$ | $\tfrac{137}{67}$ | **$\tfrac{141}{67}$** |
    | tối ưu | $\pi_1$ | $\tfrac72$ | $\tfrac{11}4$ | **$\tfrac72$** |
  - "**Kết luận:** dừng ở chính sách ε-mềm tốt nhất, dưới $\tD{v_*}$."
- **Số đếm:** đo 32; trần 40. Bảng có hai cột $q$ ở Mát, nguyên nhân đổi tâm (vòng 1, toàn bài 4.2; mạch 2 §3.4); bỏ số thập phân; bỏ cột $v(\mathrm N)$, nằm ở ghi chú diễn giả. Dòng cuối là giá của thăm dò (Nhận xét 06.8). Câu "coi phần chọn đều là một phần của môi trường" ở ghi chú diễn giả. Vòng 2: "Tâm:" thành "Ký hiệu:" và định nghĩa tâm là chính sách, khớp các ô "tâm $\pi_{\mathrm{ch}}$" (mạch 2 vòng 2 §4.1); câu về Nóng chuyển sang ghi chú diễn giả.
- **Ghi chú diễn giả:** Ví dụ 06.6: mỗi vòng giải giá trị đúng của chính sách hiện tại bằng phương trình Bellman, rồi lấy chính sách ε-tham lam theo giá trị hành động. Ở vòng 0, lái chậm thắng ở Mát nên tâm mới là luôn chậm; ở vòng 1, lái nhanh thắng nên tâm mới là $\pi_1$; ở vòng 2, lái nhanh vẫn thắng, tâm không đổi, phép lặp dừng. Giá trị ở Nóng đi từ trừ tám mươi tư phần mười bảy tới trừ một trăm mười hai phần sáu mươi bảy. Nhận xét 06.8: nếu coi phần chọn đều bắt buộc là một phần của môi trường, điểm dừng thỏa điều kiện tối ưu, nên nó là chính sách ε-mềm tốt nhất. Ở Mát còn thiếu một trăm tám mươi chín phần một trăm ba mươi tư so với giá trị tối ưu. (≈ 150 âm tiết) Ở Nóng, chính sách dừng vẫn lái nhanh với xác suất một phần tư và nhận trừ 10; đó là giá của thăm dò.
- **Lý do:** NT-RL-14 bước 4 (tính chất có số, đích của thuật toán với $\varepsilon$ cố định). **Mục tiêu:** 1. **Liên kết:** ← ý tưởng chứng minh; → tác tử phi mô hình không có giá trị đúng.
- **Quyết định:** thêm (bản cũ không có lặp chính sách ε-mềm có số). Bảng không hiện dần, khác dàn ý: NT-RL-15(c) chỉ cho fragment ở mở đầu, chạy tay, lời giải và tổng kết.

#### `L06-2-10` Ý tưởng: trung bình lợi tức của từng cặp trong lặp chính sách tổng quát (generalized policy iteration)
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B10 (phần ý tưởng).
- **Mặt trang:**
  - câu nối: "Mệnh đề cần $\tD{q_\pi}$ đúng; tác tử chỉ có lợi tức mẫu."
  - hình: `gpi-mc-slide.svg` (vẽ lại, H8; rộng 820 px; hai nút "chính sách" và "bảng $Q$"; mũi tên "sinh lượt" mang dãy phần thưởng $2,1,2,-10$ của lượt 1; mũi tên "đánh giá" ghi "lần ghé đầu"; nút bảng có hàng Mát $(0;\tfrac74)$; mũi tên "cải thiện" quay về chính sách, ở Mát $(\tfrac12;\tfrac12)\to(\tfrac14;\tfrac34)$)
  - "So với Monte Carlo của Bài 05, bảng ước lượng theo cặp và chính sách đổi sau mỗi lượt."
- **Số đếm:** đo 31 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Hai câu đủ chủ vị thay câu cũ "với hai thay đổi trên hình" (vòng 1, mạch 2 §3.5; cổng NT). Hình mang dữ liệu đi qua vòng lặp: dữ liệu từ đâu, ô nào đổi, chính sách mới dùng gì. Vòng 2: "lặp chính sách tổng quát (generalized policy iteration)" vào tiêu đề; "Khác Bài 05:" thành câu đủ chủ vị (mạch 2 vòng 2 §4.13).
- **Ghi chú diễn giả:** Lợi tức sau lần ghé đầu của một cặp có kỳ vọng $q_\pi(s,a)$ khi chính sách giữ cố định trong lượt; đó là lập luận của Bài 05 áp cho cặp. Điều khiển Monte Carlo thay giá trị đúng trong mệnh đề bằng trung bình các lợi tức đó, và đặt lại chính sách ε-tham lam theo bảng sau mỗi lượt. So với lặp chính sách tổng quát của Bài 04, bước đánh giá đưa bảng lại gần $q_\pi$ từng phần bằng mẫu, và bước cải thiện là ε-tham lam theo $Q$. Trên hình, lượt 1 đổi ô lái nhanh ở Mát thành bảy phần tư, và chính sách ở Mát đổi từ chọn đều sang ba phần tư lái nhanh. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (ý tưởng; câu "tương tự … khác ở …"); quan hệ với lặp chính sách tổng quát nói đúng chữ (yêu cầu tác giả). **Mục tiêu:** 2. **Liên kết:** ← lặp chính sách ε-mềm; → quy tắc cập nhật có thay số.
- **Quyết định:** tách `B10` của dàn ý (hình vòng lặp và quy tắc cập nhật thành hai trang để mỗi trang dưới trần 40; mục 7, lệch 8).

#### `L06-2-11` Quy tắc cập nhật của điều khiển Monte Carlo
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B10 (phần cập nhật tính tay).
- **Mặt trang:**
  - hiển thị: $$\tD{Q(S_t,A_t)}\leftarrow\underbrace{\tD{Q(S_t,A_t)}}_{(1)}+\underbrace{\frac1{N(S_t,A_t)}}_{(2)}\Bigl[\underbrace{\tC{G_t}}_{(3)}-\tD{Q(S_t,A_t)}\Bigr]$$
  - chú giải: "(1) ước lượng cũ; (2) nghịch đảo số lần cập nhật: ô là trung bình; (3) lợi tức."
  - hiển thị (thay số, lượt 1, $t=0$, từ $\tD Q=0$): $$\tC{G_0}=\tA2+\tB{\tfrac12}\cdot\tA1+\tB{\tfrac14}\cdot\tA2+\tB{\tfrac18}\cdot(\tA{-10})=\tfrac74,\qquad \tD{Q(\mathrm M,\mathrm{nh})}\leftarrow0+1\cdot\bigl(\tfrac74-0\bigr)=\tfrac74$$
  - "**Trực quan.** Chính sách cố định trong lượt, nên lợi tức lần ghé đầu có kỳ vọng $\tD{q_\pi(s,a)}$."
- **Số đếm:** đo 36; trần 40. Câu nối và câu "Sau lượt, ε-tham lam ở Mát đổi …" bỏ: hình `L06-2-10` đã mang số đó (cổng NT). Chú giải rút gọn (vòng 1, mạch 2 §6.3). Vòng 2: "Trực quan." nêu vì sao trung bình lợi tức thay được $q_\pi$ (mạch 2 vòng 2 §4.3); chú giải (3) rút còn "lợi tức". Vòng 2, lượt mật độ: vế "ô là trung bình" bỏ, công thức đã cho. Vòng 3: chú giải (2) nói số hạng làm gì (ô là trung bình).
- **Ghi chú diễn giả:** Quy tắc là khung chung của Bài 05 với mục tiêu là lợi tức và bước học một trên số lần cập nhật; với bước học đó, ô bằng trung bình mẫu các lợi tức đã dùng. Ở lượt 1, bước đầu là lần ghé đầu của cặp Mát, nhanh; lợi tức từ đó là bảy phần tư, nên ô nhận bảy phần tư. Trước lượt, hai hành động ở Mát đồng hạng, mỗi hành động một nửa; sau lượt, nhanh là tham lam và có ba phần tư. (≈ 105 âm tiết)
- **Lý do:** NT31, NT32 (công thức trung tâm thứ hai của mạch, nhãn số hạng, thay số, "Trực quan."); NT-RL-14 bước 5 (một cập nhật tính tay trước listing). **Mục tiêu:** 2. **Liên kết:** ← hình vòng lặp; → các bước của thuật toán.
- **Quyết định:** tách `B10` của dàn ý (xem `L06-2-10`).

#### `L06-2-12` Thuật toán điều khiển Monte Carlo (MC-ĐIỀU-KHIỂN)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`, `data-vai="chinh"`. Mã dàn ý B11.
- **Mặt trang:**
  - "**Đầu vào:** $\tB\gamma$, $K$ lượt, ngân sách $L$ bước; $\varepsilon$ hay lịch $\varepsilon_n(s)$ theo số lần ghé $s$; bước học hằng hay $1/N(s,a)$."
  - "**Đầu ra:** bảng $\tD Q$; chính sách ε-tham lam theo bảng."
  - listing hai cột (`div.algo-listing-cols code-left`):
    - trái:
      ```
      MC-ĐIỀU-KHIỂN(γ, ε, K, L)
      1   Q(s,a) ← 0, N(s,a) ← 0, N(s) ← 0
      2   lặp K lần:
      2.1 →  lượt ← SINH-LƯỢT(L)   ▷ cải thiện (Mệnh đề 06.7): mỗi bước A_t ← CHỌN-ε-THAM-LAM(Q, S_t, ε); Q giữ nguyên trong lượt
      →     nếu lượt bị cắt: bỏ lượt   ▷ thiếu lợi tức
      2.2 →  (G_0, …, G_{T−1}) ← TÍNH-LỢI-TỨC(lượt, γ)
      2.3 →  𝒱 ← ∅   ▷ tập cặp đã ghé
      →     với t = 0, …, T−1:
      →  →  nếu (S_t, A_t) ∉ 𝒱:   ▷ lần ghé đầu của cặp
      →  →  →  thêm (S_t, A_t) vào 𝒱
      →  →  →  CẬP-NHẬT-TRUNG-BÌNH(S_t, A_t, G_t)
      3   trả Q, N
      ```
    - phải:
      ```
      CHỌN-ε-THAM-LAM(Q, s, ε)
      1  N(s) ← N(s) + 1   ▷ số lần ghé s, cho lịch ε
      2  nếu dùng lịch: ε ← ε_{N(s)}(s)   ▷ dùng cho GLIE
      3  G ← argmax_a Q(s, a)
      4  rút a theo π_ε(· | s)   ▷ ε/m cho mọi a, cộng (1 − ε)/|G| cho a ∈ G
      5  trả a

      CẬP-NHẬT-TRUNG-BÌNH(s, a, g)
      1  N(s,a) ← N(s,a) + 1   ▷ số lần cập nhật cặp, cho bước học
      2  Q(s,a) ← Q(s,a) + α [g − Q(s,a)]   ▷ α = 1/N(s,a) khi không cho bước hằng
      ```
  - `span.algo-name` cho bốn tên thủ tục; `span.algo-comment` cho các dòng "▷ …"; một TAB mỗi mức thụt (→).
- **Số đếm:** đo 33 ngoài khối mã; trần 40. Cột trái 12 dòng, cột phải 10 dòng (≤ 14 mỗi cột). Tập cặp đã ghé viết $\mathcal V$ như ghi chú, không trùng bảng $V$; "Đầu vào:" có ngân sách bước; "Đầu ra:" khớp dòng 3; chú thích dòng 2.1 chỉ chỗ bước cải thiện; hai bộ đếm có chú thích riêng (cổng NT; vòng 1, mạch 2 §3.6). `SINH-LƯỢT`, `TÍNH-LỢI-TỨC` là thủ tục của Bài 05, không viết lại. Vòng 2: dòng 2.1 gọi CHỌN-ε-THAM-LAM, đầu thủ tục có ε; "Đầu vào:" nêu lịch theo số lần ghé; chú thích "dùng cho GLIE" (mạch 2 vòng 2 §4.9; toàn bài vòng 2 A). Vòng 2, lượt mật độ: "bộ đếm" của Đầu ra sang ghi chú diễn giả. Vòng 3: chú thích dòng 2.1 gọi tên bước cải thiện (Mệnh đề 06.7); dòng bỏ lượt ghi lý do.
- **Ghi chú diễn giả:** Số dòng theo Thuật toán 06.9 của ghi chú. Dòng 2.1 sinh một lượt bằng chính sách ε-tham lam theo bảng hiện tại; bảng giữ nguyên trong lượt, và lượt bị cắt trước khi kết thúc thì bỏ, vì không có lợi tức đầy đủ. Dòng 2.2 tính lợi tức ngược từ cuối lượt. Dòng 2.3 duyệt xuôi và chỉ cập nhật ở lần ghé đầu của mỗi cặp: tập $\mathcal V$ chứa cặp, không chứa trạng thái. Bước cải thiện không có dòng riêng: nó nằm trong phép chọn ε-tham lam, đọc bảng mới ở lượt sau. Với bước học một trên số lần cập nhật, ô là trung bình mẫu. (≈ 140 âm tiết) Đầu ra còn có bộ đếm $N(s,a)$.
- **Lý do:** NT-RL-14 bước 6 (listing tách hàm con có tên, lớp `listing`); vai `chinh` theo `order_check.py`. **Mục tiêu:** 2. **Liên kết:** ← quy tắc cập nhật; → chạy tay lượt 1.
- **Quyết định:** sửa (bản cũ tách "Đầu vào/các bước" thành hai trang; listing mới hai cột, tên khớp ghi chú).

#### `L06-2-13` Chạy tay điều khiển Monte Carlo, lượt 1
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B12 (phần lượt 1).
- **Mặt trang:**
  - câu nối: "Lượt 1, $\varepsilon=\tfrac12$, $\alpha_n=1/n$, từ $\tD Q=0$; lợi tức $(\tfrac74,-\tfrac12,-3,-10)$."
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment`:

    | $t$ | $(S_t,A_t)$ | Lần ghé đầu? | $\tC{G_t}$ | $N(S_t,A_t)$ | $\tD{Q(S_t,A_t)}$ mới |
    |---:|---|---|---:|---:|---|
    | 0 | (Mát, nhanh) | có | $\tfrac74$ | $1$ | $0+1\cdot(\tfrac74-0)=\tfrac74$ (hiện dần 1) |
    | 1 | (Nóng, chậm) | có | $-\tfrac12$ | $1$ | $-\tfrac12$ (hiện dần 2) |
    | 2 | (Mát, nhanh) | không | $-3$ | $1$ | giữ $\tfrac74$ (hiện dần 3) |
    | 3 | (Nóng, nhanh) | có | $-10$ | $1$ | $-10$ (hiện dần 4) |
  - (hiện dần 5) bảng nhỏ "Sau lượt 1" cùng khuôn `L06-2-02`:

    | $\tD Q$ | chậm | nhanh |
    |---|---:|---:|
    | Mát | $0$ | **$\tfrac74$** |
    | Nóng | **$-\tfrac12$** | $-10$ |
  - ô đổi của mỗi hàng là `td.trace-cell-changed`; hàng $t=2$ tô ô "không".
- **Số đếm:** đo 34; trần 40. Kết quả cuối lượt là bảng hai chiều, không vector bốn số (cổng NT; vòng 1, mạch 2 §3.6).
- **Ghi chú diễn giả:** Mỗi hàng là một vòng của dòng 2.3; hàng có lần ghé đầu gọi thủ tục cập nhật trung bình, tức hai dòng của nó: tăng bộ đếm, rồi kéo ô về lợi tức. Ở bước 2, cặp Mát, nhanh đã có ở bước 0, nên lợi tức trừ 3 không được dùng và ô giữ bảy phần tư. Sau lượt 1, tham lam theo bảng là nhanh ở Mát và chậm ở Nóng, tức $\pi_1$; chính sách ε-tham lam của lượt 2 chọn hai hành động đó với xác suất ba phần tư. (≈ 110 âm tiết)
- **Lý do:** NT23 (ví dụ của mạch, một phép tính mỗi hàng); NT-RL-14 bước 6 (chạy tay ngay sau listing, `order_check.py`). **Mục tiêu:** 2. **Liên kết:** ← listing; → lượt 2 đọc bảng mới.
- **Quyết định:** tách `B12` của dàn ý (hai lượt thành hai trang, mỗi trang ≤ 4 hàng hiện dần; mục 7, lệch 8).

#### `L06-2-14` Chạy tay điều khiển Monte Carlo, lượt 2
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B12 (phần lượt 2).
- **Mặt trang:**
  - câu nối: "Lượt 2 theo bảng sau lượt 1."
  - bảng cùng khuôn `L06-2-13`:

    | $t$ | $(S_t,A_t)$ | $\pi_\varepsilon(A_t\mid S_t)$ | Lần ghé đầu? | $\tC{G_t}$ | $N(S_t,A_t)$ | $\tD{Q(S_t,A_t)}$ mới |
    |---:|---|---:|---|---:|---:|---|
    | 0 | (Mát, chậm) | $\tfrac14$ | có | $-\tfrac12$ | $1$ | $-\tfrac12$ (hiện dần 1) |
    | 1 | (Mát, nhanh) | $\tfrac34$ | có | $-3$ | $2$ | $\tfrac74+\tfrac12(-3-\tfrac74)=-\tfrac58$ (hiện dần 2) |
    | 2 | (Nóng, nhanh) | $\tfrac14$ | có | $-10$ | $2$ | $-10+\tfrac12(-10+10)=-10$ (hiện dần 3) |
  - (hiện dần 3) "Bước thăm dò ở Nóng nhận $\tA{-10}$, kéo ô (Mát, nhanh) xuống."
  - (hiện dần 4) bảng nhỏ "Sau lượt 2" (không in đậm ô nào):

    | $\tD Q$ | chậm | nhanh |
    |---|---:|---:|
    | Mát | $-\tfrac12$ | $-\tfrac58$ |
    | Nóng | $-\tfrac12$ | $-10$ |
- **Số đếm:** đo 39; trần 40. Câu "tham lam là $\pi_{\mathrm{ch}}$, vì …" chuyển vào lời giải `L06-2-20`, để câu hỏi không lộ (cổng NT; quyết định 7 của điều phối viên). Vòng 2: cột $\pi_\varepsilon(A_t\mid S_t)$ đọc từ bảng sau lượt 1 và dòng "bước thăm dò ở Nóng … kéo xuống" cho lý do ô tụt (mạch 2 vòng 2 §4.4); không nói tâm mới, để `L06-2-20` còn là câu hỏi.
- **Ghi chú diễn giả:** Lượt 2 có hai bước thăm dò so với $\pi_1$: lái chậm ở Mát, rồi lái nhanh ở Nóng, và bước sau nhận trừ 10. Hàng $t=1$ là dòng thay số của quy tắc cập nhật: bộ đếm lên 2, bước học một nửa, ô đi từ bảy phần tư về trừ năm phần tám. Trung bình của hai lợi tức bảy phần tư và trừ 3 kéo ô lái nhanh xuống dưới ô lái chậm, dù giá trị tối ưu của lái nhanh ở Mát lớn hơn. Hai lượt chưa đủ để trung bình ổn định. (≈ 125 âm tiết)
- **Lý do:** NT23 (cùng khuôn bảng, cùng ví dụ); NT31 (dòng thay số của công thức trung tâm nằm ở hàng $t=1$). **Mục tiêu:** 2. **Liên kết:** ← lượt 1; → các quy ước cài đặt giữ kết quả này.
- **Quyết định:** tách `B12` của dàn ý (xem `L06-2-13`).

#### `L06-2-15` Cài đặt điều khiển Monte Carlo
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B13.
- **Mặt trang:**
  - `ul`:
    - "Đồng hạng thì chia đều; lấy ô đầu thì chậm được $\tfrac34$, không phải $\tfrac12$."
    - "Lần ghé đầu xét theo cặp."
    - "Lượt quá ngân sách bị bỏ vì thiếu lợi tức, có thể gây chệch."
- **Số đếm:** đo 35; trần 40. Câu nối bỏ. Hệ quả của việc bỏ lượt lên mặt trang (cổng NT; vòng 1, toàn bài 4.4). Độ dài $4/\varepsilon$ (chỉ đúng với tâm $\pi_1$) chuyển sang ghi chú diễn giả (vòng 1, toàn bài 4.4). Vòng 2: ba dòng thành câu; dòng hai có hệ quả trên lượt 2 (mạch 2 vòng 2 §4.10). Vòng 3: dòng đồng hạng có lý do bằng số ($\tfrac34$ thay $\tfrac12$ nếu lấy ô đầu); ví dụ lần ghé đầu sang ghi chú diễn giả.
- **Ghi chú diễn giả:** Ba quy ước giữ mã khớp với chạy tay. Đồng hạng chia đều khối khai thác, không lấy chỉ số đầu của hàm argmax, nếu không bảng toàn 0 luôn cho lái chậm. Lần ghé đầu xét theo cặp, tập đã ghé chứa cặp. Lượt dài quá ngân sách bị cắt và bỏ, vì không có lợi tức đầy đủ; các lượt bị bỏ là các lượt dài, nên trung bình của những lượt còn lại có thể chệch. Dưới chính sách ε-tham lam tâm $\pi_1$, lượt từ Nóng dài trung bình $4/\varepsilon$ bước, tám bước khi $\varepsilon$ một nửa. Hàm `mc_control` của ghi chú cài đặt thuật toán. (≈ 140 âm tiết) Lượt 2 cập nhật (Mát, nhanh) ở $t=1$, lần ghé đầu của cặp đó, dù Mát đã được ghé ở $t=0$.
- **Lý do:** NT-RL-14 bước 7 (cài đặt không mã, tên hàm ở ghi chú diễn giả khớp ghi chú). **Mục tiêu:** 2. **Liên kết:** ← chạy tay; → đánh giá: thuật toán dừng ở đâu.
- **Quyết định:** sửa (bản cũ "Kết thúc lượt, cắt ngắn và hết ngân sách" thuộc mạch Sarsa; ở đây theo Nhận xét 06.10).

#### `L06-2-16` Giảm thăm dò để tiến tới $\pi_*$: tham lam trong giới hạn với thăm dò vô hạn (greedy in the limit with infinite exploration, GLIE)
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B14 (phần định nghĩa).
- **Mặt trang:**
  - hộp "**Định nghĩa.**" (Định nghĩa 06.11): "Dãy $(\pi_t)$ theo các bảng $\tD{Q_t}$ là GLIE khi:"
    - "**thăm dò vô hạn:** hầu chắc chắn mọi cặp được chọn vô hạn lần;"
    - "**tham lam trong giới hạn:** xác suất tập tham lam $\pi_t(\mathcal G_{Q_t}(s)\mid s)\to1$ ở mọi $s$."
- **Số đếm:** đo 39; trần 40. Tên tiếng Anh đầy đủ ở tiêu đề (VP-RL-11; tiêu đề không đếm). Dãy chính sách nói rõ "theo các bảng $Q_t$" trên mặt trang (cổng NT). Câu nối bỏ; mối nối với giá của thăm dò ở `L06-2-09` nằm ở ghi chú diễn giả. Vòng 2: tiêu đề nêu lý do chuyển từ `L06-2-15` (giảm thăm dò để tiến tới $\pi_*$); "xác suất tập tham lam" đọc ký hiệu $\pi_t(\mathcal G\mid s)$ (quyết định 3; mạch 2 vòng 2 §4.5).
- **Ghi chú diễn giả:** Giữ $\varepsilon$ cố định phải trả giá của thăm dò, như ở trang lặp chính sách ε-mềm. Muốn tới chính sách tối ưu, thăm dò phải giảm về 0, nhưng đủ chậm. Định nghĩa 06.11 tách hai yêu cầu. Thăm dò vô hạn: mọi cặp được chọn vô hạn lần, hầu chắc chắn. Tham lam trong giới hạn: ở mỗi trạng thái, xác suất chọn một hành động tham lam theo bảng hiện tại tiến về 1. Hai yêu cầu kéo ngược nhau, và trang sau cho một lịch thỏa cả hai cùng hai lịch hỏng từng yêu cầu. (≈ 120 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (đánh giá: điều kiện để tiến tới $\pi_*$); NT-RL-19 (khái niệm gọn, ví dụ và phi ví dụ ở trang sau). **Mục tiêu:** 5. **Liên kết:** ← cài đặt; → hai lịch thăm dò.
- **Quyết định:** tách `B14` của dàn ý (định nghĩa và ví dụ thành hai trang; mục 7, lệch 8).

#### `L06-2-17` So sánh ba lịch thăm dò theo số lần ghé
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B14 (phần ví dụ và phi ví dụ).
- **Mặt trang:**
  - "**Giả thiết:** mỗi trạng thái được ghé vô hạn lần; lịch đếm theo $n=N(s)$; $m=2$."
  - "Với lịch $1/n$, xác suất không bao giờ thử một hành động từ lần ghé $n_0$ không vượt:"
  - hiển thị: $$\prod_{n\ge n_0}\Bigl(1-\frac1{2n}\Bigr)\le\exp\Bigl(-\sum_{n\ge n_0}\frac1{2n}\Bigr)=0\qquad(1-x\le e^{-x})$$
  - bảng `Lịch | Thăm dò vô hạn | Tham lam trong giới hạn`:

    | Lịch $\varepsilon_n(s)$ | Thăm dò vô hạn | Tham lam trong giới hạn |
    |---|---|---|
    | $1/n$ | có | có: khối tham lam $1-\tfrac1{2n}\to1$ |
    | $\tfrac12$ cố định | có | không: hành động kia giữ $\tfrac14$ |
    | $1/n^2$ | không: $\sum_n\tfrac1{2n^2}$ hữu hạn, chỉ thử hữu hạn lần; nhanh ở Nóng có thể không được thử lại | có |
- **Số đếm:** đo 74; trần 80 (trang so sánh; tiêu đề "So sánh …" theo `deck_lint.py`). Giả thiết của Ví dụ 06.9 lên mặt trang, câu dẫn cho tích, mắt xích "tổng hữu hạn nên thử hữu hạn lần" trong ô (cổng NT; vòng 1, toàn bài 4.3; mạch 2 §3.7). Vòng 2: bỏ "(ví dụ)", "(phi ví dụ)"; ô $1/n^2$ nêu hệ quả trên xe đua (mạch 2 vòng 2 §4.11; toàn bài vòng 2 M). Vòng 3: lý do $1-x\le e^{-x}$ trong dòng hiển thị.
- **Ghi chú diễn giả:** Ở lần ghé thứ $n$ với lịch một trên $n$, mỗi hành động có xác suất ít nhất một trên $2n$; tích các xác suất bỏ qua bằng 0 vì chuỗi điều hòa phân kỳ, nên mọi hành động được thử vô hạn lần. Với lịch một trên $n^2$, tổng các xác suất chọn hành động không tham lam hữu hạn, nên theo bổ đề Borel–Cantelli thứ nhất chỉ có hữu hạn lần chọn; trên xe đua, lái nhanh ở Nóng nhận trừ 10 ở mỗi lần thử, không trở lại thành tham lam, và sau một thời điểm không được chọn nữa. Lịch đếm theo lần ghé trạng thái, không theo số lượt: một lượt có thể ghé Nóng nhiều lần. (≈ 150 âm tiết)
- **Lý do:** NT-RL-19 (một ví dụ, hai phi ví dụ, mỗi phi ví dụ nêu thuộc tính vi phạm); NT30 (bảng thay ba đoạn chữ). **Mục tiêu:** 5. **Liên kết:** ← định nghĩa GLIE; → thuật toán có hội tụ không.
- **Quyết định:** tách `B14` của dàn ý (xem `L06-2-16`).

#### `L06-2-18` Hội tụ: điều khiển Monte Carlo
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B15.
- **Mặt trang:**
  - bảng `Lịch thăm dò | Kết luận và điều kiện`:

    | Lịch thăm dò | Kết luận |
    |---|---|
    | $\varepsilon$ cố định | nếu bảng $\tD Q$ ổn định: ε-mềm tốt nhất; gộp phần chọn đều vào môi trường, chính sách là tham lam theo giá trị của nó |
    | GLIE | Sutton và Barto (2018) không nêu định lý tổng quát; lợi tức một ô đến từ nhiều chính sách |
- **Số đếm:** đo 50; trần 50 (trang "Hội tụ: …"). Không câu nối (trang định lý). Cột "Kết luận và điều kiện" thay "Bảo đảm" để tách điểm dừng có điều kiện khỏi định lý hội tụ; cụm "khởi đầu thăm dò" bỏ khỏi mặt trang (vòng 1, toàn bài 4.3; mạch 2 §3.7). Tên Sutton và Barto trên mặt trang theo quyết định KN (mục 8, điểm 4). Vòng 2: ô "ε cố định" thêm lý do của Nhận xét 06.8 theo ghi chú (coi thăm dò bắt buộc là một phần môi trường), thay số $\tfrac{140}{67}$ đã có ở `L06-2-09`; ô GLIE giữ lý do "lợi tức một ô đến từ nhiều chính sách" (quyết định 1 của điều phối viên). Vòng 3: ô ε cố định có vế kết quả (Nhận xét 06.8); ô GLIE nói đúng phạm vi của Sutton và Barto.
- **Ghi chú diễn giả:** Hàng đầu là Nhận xét 06.12: nếu bảng ổn định, bước cải thiện cho lại chính sách cũ, nên chính sách là chính sách ε-mềm tốt nhất, như vòng 2 của trang lặp chính sách ε-mềm. Hàng hai: Sutton và Barto (2018, tr. 99) gọi hội tụ của Monte Carlo với khởi đầu thăm dò là câu hỏi mở, và không nêu định lý cho điều khiển Monte Carlo với GLIE. Lý do: các lợi tức gộp trong một ô sinh ra dưới nhiều chính sách khác nhau, nên không có chung một kỳ vọng $q_\pi$. Ví dụ ở mạch này: sau lượt 2, chính sách tham lam đổi từ $\pi_1$ sang chính sách luôn chậm. (≈ 145 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (đánh giá: hội tụ, giả thiết quyết định nêu trên mặt trang); P8/TB về khẳng định có nguồn (dàn ý rủi ro 5). **Mục tiêu:** 5. **Liên kết:** ← ba lịch thăm dò; → chi phí.
- **Quyết định:** sửa (bản cũ phát biểu thành định lý không nguồn ở mạch "Điều kiện hội tụ"; theo Nhận xét 06.12 và quyết định KN).

#### `L06-2-19` Chệch, phương sai và chi phí của điều khiển Monte Carlo
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B16.
- **Mặt trang:**
  - bảng `Tiêu chí | Điều khiển Monte Carlo`:

    | Tiêu chí | Điều khiển Monte Carlo |
    |---|---|
    | Chệch | không chệch khi chính sách cố định và không bỏ lượt |
    | Phương sai | lớn: (Mát, nhanh) nhận $\tfrac74$ rồi $-3$ |
    | Thời gian | $O(T\,m)$ mỗi lượt, mỗi bước đọc một hàng |
    | Bộ nhớ | $O(\lvert\mathcal S\rvert m)$ cho bảng, $O(T)$ cho lượt |
- **Số đếm:** đo 40; trần 40. Câu nối bỏ. Điều kiện "không bỏ lượt" lên mặt trang (cổng NT; vòng 1, toàn bài 4.4). Câu "với bước $1/N$, mỗi ô là trung bình mẫu" và giới hạn "chờ hết lượt" ở ghi chú diễn giả; giới hạn chờ hết lượt lên hình `L06-3-01`. Vòng 2: hàng "Thời gian" nêu vì sao $O(T\,m)$ (mỗi bước đọc một hàng, ghi chú Nhận xét 06.12); hàng "Bộ nhớ" riêng (quyết định 2).
- **Ghi chú diễn giả:** Với bước học một phần số lần cập nhật, mỗi ô là trung bình mẫu của các lợi tức nó đã nhận. Lợi tức ở lần ghé đầu không chệch cho giá trị của chính sách sinh lượt khi chính sách giữ cố định và không lượt nào bị bỏ. Phương sai lớn: cùng ô lái nhanh ở Mát nhận bảy phần tư ở lượt 1 và trừ 3 ở lượt 2. Mỗi bước của lượt đọc một hàng gồm $m$ hành động, nên một lượt tốn thời gian tỉ lệ với độ dài lượt nhân $m$. Mọi cập nhật chờ lượt kết thúc; đó là giới hạn mở mạch 3. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (chi phí, chệch–phương sai, giới hạn chờ hết lượt); giới hạn mở mạch 3. **Mục tiêu:** 2, 5. **Liên kết:** ← hội tụ; → câu hỏi.
- **Quyết định:** sửa `B16` của dàn ý (dòng số "lượt 2 kéo $Q(\mathrm M,\mathrm{nh})$ về $-\tfrac58$" đã ở `L06-2-14`, không lặp; thêm hàng chệch–phương sai theo Nhận xét 06.12).

#### `L06-2-20` Câu hỏi: xác suất lái nhanh sau lượt 2
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B17.
- **Mặt trang:**
  - "**Câu hỏi:** $\tD{Q(\mathrm M,\cdot)}=(-\tfrac12;-\tfrac58)$, $\varepsilon=\tfrac12$. Xác suất lái nhanh?"
  - `ol type="A"`: "$\tfrac14$", "$\tfrac12$", "$0$", "$\tfrac34$"
  - (hiện dần) "**Lời giải:** A. Tâm về chậm vì $-\tfrac12>-\tfrac58$; nhanh có $\tfrac{\varepsilon}2=\tfrac14$."
  - (hiện dần, cùng lúc) "B nhầm với $\varepsilon$; C bỏ phần chọn đều; D đảo tâm."
- **Số đếm:** đo 35; trần 40. Lời giải nói riêng từng phương án sai (quyết định 7 của điều phối viên). Bảng sau lượt 2 ở `L06-2-14` không in đậm ô thắng, nên câu hỏi không tra lại được (cổng NT). Vòng 2: lời giải nói ra sự đảo chiều "tâm lùi về chậm"; ba lý do loại thành mệnh đề có động từ (toàn bài vòng 2 B, I). Vòng 2, lượt mật độ: lời giải và lý do loại rút gọn, giữ đủ ba lý do.
- **Ghi chú diễn giả:** Phần chọn đều $\varepsilon$ chia cho hai hành động, mỗi hành động một phần tư; phần khai thác một nửa dồn vào lái chậm. Phương án B là lỗi đọc định nghĩa mà ghi chú nêu: xác suất chọn hành động không tham lam là $\varepsilon$ nhân phần hành động không tham lam, không phải $\varepsilon$. Phương án C quên số hạng chọn đều, coi chính sách là tham lam. Phương án D là phân phối sau lượt 1, khi nhanh còn là tham lam. (≈ 105 âm tiết)
- **Lý do:** NT33 (sau ý chính cuối của mạch; phương án B dựa trên lỗi ghi chú §2.1 nêu, C và D là lỗi tính, mục 1.9); lời giải phân biệt đáp án đúng với từng phương án sai (bài học Bài 05). **Mục tiêu:** 1. **Liên kết:** ← chi phí; → bài tập.
- **Quyết định:** giữ `B17` của dàn ý (lời giải thêm lý do loại B, C, D).

#### `L06-2-21` Bài tập: sơ đồ cập nhật của Monte Carlo cho giá trị hành động
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="mc-dieu-khien"`. Mã dàn ý B18.
- **Mặt trang:**
  - hình: `mc-backup-v.svg` (mới, H5; rộng 400 px, cột phải; sơ đồ cập nhật của Monte Carlo cho $v_\pi$: vòng tròn rỗng trên cùng, nhãn "nút gốc"; dưới là chuỗi chấm đặc và vòng tròn rỗng xen kẽ; ô vuông cuối, nhãn "kết thúc"; chú giải "○ trạng thái", "● cặp")
  - "Hình bên là sơ đồ cập nhật (backup diagram) của Monte Carlo cho $v_\pi$; điều khiển cần sơ đồ cho $q_\pi$."
  - "**Câu hỏi:**"
    - "(a) Mô tả sơ đồ cập nhật của phép ước lượng Monte Carlo cho $q_\pi$: nút gốc, các nút bên dưới và nút cuối."
    - "(b) So với sơ đồ của Monte Carlo cho $v_\pi$, nêu phần nào của sơ đồ thay đổi và lý do."
- **Số đếm:** đo 68; trần 80 (trang "Bài tập: …" không lời giải). Đề là Bài tập 06.7 của `exercises.md` (333a5e2): (a), (b) chép đúng; đoạn quy ước sơ đồ của đề do hình mang (vòng tròn rỗng, chấm đặc), câu dẫn rút từ đoạn đó (NT30). Vòng 2: "Hình:" thành câu đủ chủ vị, nối bài tập với mạch (điều khiển cần sơ đồ cho $q_\pi$).
- **Ghi chú diễn giả:** Bài tập 06.7 của tệp bài tập, theo Sutton và Barto, Bài tập 5.3. Đại lượng được cập nhật là giá trị của một cặp, nên nút gốc đổi. Lợi tức dùng trong cập nhật là tổng có chiết khấu của mọi phần thưởng từ cặp đó tới hết lượt. Bài nối hình vòng lặp của mạch này với sơ đồ quen thuộc của Bài 05. Lời giải ở tệp bài tập, không lên trang chiếu. (≈ 85 âm tiết)
- **Lý do:** NT-RL-14 bước 10; `luat-co-dinh.md` (trang "Bài tập: …" cuối mạch thuật toán nêu đề một bài của `exercises.md`, lời giải không trên mặt trang); `order_check.py` (mạch `chinh` có `bai-tap`). **Mục tiêu:** 3. **Liên kết:** ← câu hỏi; → mạch 3: Monte Carlo chờ hết lượt.
- **Quyết định:** sửa `B18` của dàn ý (Bài tập 06.2 của ghi chú thay bằng Bài tập 06.7 của `exercises.md`: đáp số của 06.2 đã in trong mạch, và luật cố định đòi bài của tệp bài tập; quyết định 4 của điều phối viên; mục 7, lệch 11).

**Thời lượng mạch 2:** tiêu đề 0,5; giá trị hành động 2; bảng $Q$ 1,5; thăm dò 1,5; ε-tham lam 2,5; ví dụ 1,5; ε-mềm 2; mệnh đề 2; ý tưởng chứng minh 2,5; lặp ε-mềm 2; ý tưởng 1,5; quy tắc cập nhật 1,5; listing 2,5; lượt 1 2; lượt 2 2; cài đặt 1,5; GLIE 1,5; ba lịch 2; hội tụ 1,5; chi phí 1,5; câu hỏi 1,5; bài tập 1 → 38 phút.

### Mạch 3. Sarsa: mục tiêu một bước theo chính sách

`#/3`, `data-mach="cai-tien" data-bai-toan="1"`, 13 trang (`L06-3-00`–`L06-3-12`), 24 phút; ghi chú §3.1–§3.3.

**Dòng dẫn (cho người viết, không lên trang).** Từ giới hạn "chờ hết lượt" có số, đặt mục tiêu TD của Bài 05 lên cặp, dùng hành động kế tiếp do chính sách chọn; chạy tay trên lượt 1; đánh giá bằng Robbins–Monro theo cặp, Định lý 06.18 và điểm dừng với $\varepsilon=\tfrac23$ cố định.

**Câu chuyện.** Monte Carlo chỉ đổi bảng sau bước thứ tư của lượt 1, và dưới chính sách luôn chậm thì lượt không kết thúc, nên không có lượt hoàn chỉnh nào dù $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=2$. Sarsa thay lợi tức bằng phần thưởng một bước cộng giá trị ước lượng của cặp kế tiếp mà chính sách chọn, nên cập nhật ngay sau mỗi chuyển; trên lượt 1, bảng thành $(0;\tfrac32;\tfrac34;-5)$. Với GLIE và bước học Robbins–Monro theo cặp, bảng hội tụ về $q_*$. Với $\varepsilon=\tfrac23$ cố định, nếu bảng ổn định, nó là giá trị của chính sách đang thăm dò, và tham lam theo bảng đó lái chậm ở Mát, khác $\pi_*$.

**Thứ tự trên deck.** tiêu đề → giới hạn có số → ý tưởng với một cập nhật tính tay → mục tiêu Sarsa → listing (dòng đổi tô) → chạy tay lượt 1 → cài đặt → đánh giá (Robbins–Monro theo cặp; Định lý 06.18; $\varepsilon$ cố định; so với Monte Carlo) → câu hỏi → bài tập.

**Cụm khái niệm.** *Điều kiện Robbins–Monro theo cặp* (tầng gọn, trường hợp con theo cặp của điều kiện ở Định lý 05.23): `L06-3-07` (định nghĩa; ví dụ $1/N(s,a)$; hai phi ví dụ: bước hằng $\tfrac12$, lịch theo thời gian chung). Sarsa và mục tiêu Sarsa đi theo các bước thuật toán của NT-RL-14, không theo khung khái niệm (dàn ý mục 2).

#### `L06-3-00` Sarsa: mục tiêu một bước theo chính sách (điểm vào mạch 3)
- **Dữ liệu:** `section.strand-title`, `id="mach-3"`, `data-buoc="tieu-de-mach"`. Mã dàn ý C00.
- **Mặt trang:**
  - h2: `span.strand-number` "3." + "Sarsa: mục tiêu một bước theo chính sách"
  - `p.strand-keys strand-keys-list`, năm `span.key`:
    - "mục tiêu một bước dùng hành động kế tiếp đã chọn"
    - "cập nhật từng cặp ngay sau mỗi chuyển"
    - "điều kiện Robbins–Monro theo cặp"
    - "GLIE và điều kiện bước học để Sarsa hội tụ"
    - "điểm dừng của Sarsa khi ε cố định"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: điều khiển Monte Carlo với bảng theo cặp và chính sách ε-tham lam, nhưng mọi cập nhật chờ lượt kết thúc. Việc của mạch: đặt mục tiêu một bước của TD(0) lên cặp, chạy tay trên lượt 1, và nêu điều kiện hội tụ. Đầu ra: thuật toán Sarsa, bảng sau lượt 1, Định lý 06.18 với GLIE, và giới hạn: với $\varepsilon$ cố định, bảng học giá trị của chính sách đang thăm dò. (≈ 95 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 3, 5. **Liên kết:** ← bài tập mạch 2; → giới hạn chờ hết lượt.
- **Quyết định:** sửa `C00` của dàn ý (vòng 1: khóa không nêu kết luận thiếu điều kiện; "hội tụ" đi cùng điều kiện bước học, "điểm dừng" thay "học giá trị của chính sách đang thăm dò"; không dải `anchor-chain-l3.svg`, mục 1.11).

#### `L06-3-01` Monte Carlo chờ hết lượt
- **Dữ liệu:** `data-buoc="cai-tien"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C01.
- **Mặt trang:**
  - câu nối: "Monte Carlo chỉ đổi bảng khi lượt kết thúc."
  - hình: `update-times-ctrl-slide.svg` (vẽ lại, H9; rộng 760 px; trục thời gian bốn chuyển của lượt 1, phần thưởng $2,1,2,-10$; hàng "Monte Carlo": ba ô cập nhật sau chuyển thứ tư, ghi ba cặp; lần thứ hai của (Mát, nhanh) nối nét mảnh về lần đầu, nhãn "đã ghé"; hàng "Sarsa": bốn ô, mỗi ô ngay dưới một chuyển; hai lần (Mát, nhanh) cùng kiểu viền; dòng dưới: vòng Mát → Mát, "chậm", thưởng $1$, "lặp mãi", ghi $1+\tfrac12+\tfrac14+\cdots=2$)
  - "Chính sách luôn chậm (giá trị $2$ ở Mát) và cả $\pi_*$ không kết thúc lượt, nên Monte Carlo không có lượt để học."
- **Số đếm:** đo 33 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Câu cuối thay "không có lợi tức nào" để không gợi ý lợi tức chiết khấu không tồn tại (vòng 1, mạch 3 §4.2). Hình cho thấy cả thời điểm lẫn số lần cập nhật một cặp. Vòng 2: câu cuối nêu cả $\pi_*$ cũng không kết thúc lượt từ Mát, nên giới hạn chạm tới chính đích của bài toán điều khiển (mạch 3 vòng 2 §4b). Vòng 3: câu cuối thành câu đủ nghĩa.
- **Ghi chú diễn giả:** Trên lượt 1, hai hàng của hình cập nhật cùng các ô, chỉ khác thời điểm: Monte Carlo đợi tới bước thứ tư mới có lợi tức. Chỉ lái nhanh ở Nóng dẫn tới Quá nhiệt, nên dưới chính sách luôn chậm, và cả dưới $\pi_1$, lượt bắt đầu ở Mát không bao giờ kết thúc. Giá trị của lái chậm ở Mát dưới chính sách luôn chậm là 2, nhưng Monte Carlo không có mẫu nào. Dưới chính sách ε-tham lam tâm $\pi_1$, lượt từ Nóng dài trung bình bốn trên $\varepsilon$ bước, nên khi thăm dò giảm, mỗi lượt càng dài. (≈ 135 âm tiết)
- **Lý do:** NT-RL-14 bước 9 (giới hạn của thuật toán trước bằng một con số mở cải tiến); NT30 (hình thời điểm cập nhật). **Mục tiêu:** 3. **Liên kết:** ← tiêu đề mạch; → cập nhật sau một bước.
- **Quyết định:** thêm (bản cũ mở Sarsa bằng định nghĩa mục tiêu).

#### `L06-3-02` Ý tưởng: một bước rồi dùng giá trị của cặp kế tiếp
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C02.
- **Mặt trang:**
  - câu nối: "Sarsa dùng một chuyển quan sát được; bảng hiện tại ước lượng phần tương lai."
  - hiển thị ("**Nhắc lại:**" Bellman kỳ vọng cho giá trị hành động): $$\tD{q_\pi(s,a)}=\mathbb E_\pi\bigl[\tA{R_{t+1}}+\tB\gamma\,\tD{q_\pi(S_{t+1},A_{t+1})}\bigm|S_t=s,A_t=a\bigr]$$
  - hình: `sarsa-backup-slide.svg` (vẽ lại, H10; rộng 760 px; hàng trên: bộ năm Mát → nhanh → $2$ → Nóng → chậm, trên mỗi phần tử một chữ S, A, R, S, A và tên "state", "action", "reward", "state", "action"; hàng dưới: bảng $Q$ hai hàng Mát, Nóng, hai cột chậm, nhanh, toàn $0$; ô (Nóng, chậm) khoanh, nhãn "ô được đọc", nối vào số hạng $0$ của $2+\tfrac12\cdot0=2$; mũi tên từ mục tiêu $2$ về ô (Mát, nhanh), nhãn "ô được sửa", ghi $0\to1$; nhãn "chiết khấu" dưới $\tfrac12$ của mục tiêu, "bước học" dưới $\tfrac12$ của $0+\tfrac12(2-0)=1$)
  - "Tương tự TD(0) của Bài 05, nhưng đọc giá trị của cặp kế tiếp thay vì trạng thái."
- **Số đếm:** đo 33 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Hình chỉ ra ô được đọc, ô được sửa và vì sao hai ô khác nhau (vòng 1, mạch 3 §4.3, ưu tiên 2). Tên đầy đủ của Sarsa nằm trên hình, gắn với từng phần tử của bộ năm (vòng 1, mạch 3 §4.4). Vòng 2: câu so với TD(0) thành câu đủ nghĩa (mạch 3 vòng 2 §4l).
- **Ghi chú diễn giả:** TD(0) thay lợi tức bằng phần thưởng một bước cộng giá trị chiết khấu của trạng thái kế. Đặt phép thay đó lên cặp: sau một chuyển, cộng phần thưởng với giá trị ước lượng của cặp kế tiếp mà chính sách chọn. Ở chuyển đầu của lượt 1, bảng bằng 0, bước học một nửa: mục tiêu là 2, sai số là 2, nên ô Mát, nhanh thành 1. Bảng đổi sau một chuyển, ba bước trước khi lượt kết thúc. Con số trùng $V(\mathrm M)=1$ của TD(0) ở Bài 05 vì bảng đầu và bước học như nhau. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (ý tưởng, một cập nhật tính tay, câu "tương tự … khác ở …"). **Mục tiêu:** 3. **Liên kết:** ← giới hạn; → định nghĩa mục tiêu.
- **Quyết định:** thêm.

#### `L06-3-03` Mục tiêu Sarsa và sai số TD
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C03.
- **Mặt trang:**
  - hộp "**Định nghĩa.**" (Định nghĩa 06.13): "Mục tiêu Sarsa (Sarsa target), sai số TD (TD error):"
  - hiển thị: $$\tC{Y_t}=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB\gamma\,\tD{Q(S_{t+1},A_{t+1})}}_{(2)},\qquad \delta_t=\tC{Y_t}-\underbrace{\tD{Q(S_t,A_t)}}_{(3)}$$
  - chú giải: "(1) thưởng một bước; (2) giá trị cặp kế tiếp do chính sách chọn; (3) ước lượng cũ."
  - hiển thị (thay số, lượt 1, $t=1$, sau bước đầu): $$\tC{Y_1}=\tA1+\tB{\tfrac12}\cdot\tD{Q(\mathrm M,\mathrm{nh})}=1+\tfrac12\cdot1=\tfrac32,\qquad \delta_1=\tfrac32-0=\tfrac32$$
  - "**Trực quan.** Sai số dương làm tăng ô vừa dùng."
- **Số đếm:** đo 40; trần 40. Hai công thức hiển thị (TB12). Dòng thay số tính cả mục tiêu và sai số; dòng "Trực quan." nói tác dụng của sai số (vòng 1, mạch 3 §4.4). Tên tiếng Anh "Sarsa target", "TD error" theo Định nghĩa 06.13 (thống nhất mục 1.8). Quy ước ở trạng thái kết thúc nằm ở listing `L06-3-04` và hình `L06-3-06`. Vòng 2: chú giải (2) nói hành động kế tiếp do chính sách chọn (mạch 3 vòng 2 §4h).
- **Ghi chú diễn giả:** Định nghĩa 06.13. Số hạng một là phần thưởng quan sát được; số hạng hai đứng chỗ phần đuôi chiết khấu của lợi tức, chưa biết sau một bước, nên lấy từ bảng; số hạng ba là ước lượng đang có của cặp vừa thực hiện. Khi bảng bằng $q_\pi$ và hành động kế tiếp rút theo $\pi$, phương trình Bellman cho kỳ vọng của mục tiêu bằng $q_\pi(S_t,A_t)$. Ở $t=1$, ô của cặp kế tiếp vừa thành 1 ở bước trước, nên mục tiêu là ba phần hai, sai số dương, và ô Nóng, chậm tăng. Khi trạng thái kế tiếp kết thúc, mục tiêu chỉ là phần thưởng. (≈ 140 âm tiết)
- **Lý do:** NT31, NT32 (công thức trung tâm của mạch, ba số hạng có nhãn, dòng thay số, "Trực quan."); quan hệ tổng quát–riêng với TD(0). **Mục tiêu:** 3. **Liên kết:** ← ý tưởng; → thuật toán.
- **Quyết định:** sửa (bản cũ "Mục tiêu Sarsa" trên dãy năm ô, không nhãn số hạng).

#### `L06-3-04` Thuật toán Sarsa dạng bảng (SARSA)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`, `data-vai="cai-tien"`. Mã dàn ý C04.
- **Mặt trang:**
  - câu nối: "Dòng tô khác MC-ĐIỀU-KHIỂN: hành động kế tiếp được chọn trước khi cập nhật."
  - listing hai cột (`div.algo-listing-cols code-left`; dòng `span.line-changed` đánh dấu [đổi]; hai lời gọi `CHỌN-ε-THAM-LAM` cùng kiểu tô):
    - trái:
      ```
      SARSA(γ, K, L)
      1   Q(s,a) ← 0, N(s,a) ← 0, N(s) ← 0
      2   lặp K lần:
      2.1 →  quan sát S_0; A_0 ← CHỌN-ε-THAM-LAM(Q, S_0, ε); t ← 0
      2.2 →  thực hiện A_t, quan sát R_{t+1}, S_{t+1}
      2.3 →  nếu S_{t+1} không kết thúc:                        [đổi]
      →  →  A_{t+1} ← CHỌN-ε-THAM-LAM(Q, S_{t+1}, ε)   ▷ theo bảng hiện tại   [đổi]
      →     ngược lại: A_{t+1} ← rỗng                            [đổi]
      2.4 →  y ← MỤC-TIÊU-SARSA(R_{t+1}, S_{t+1}, A_{t+1})        [đổi]
      →     CẬP-NHẬT-Q(S_t, A_t, y)                             [đổi]
      2.5 →  nếu S_{t+1} kết thúc hay t + 1 = L: sang lượt mới
      →     ngược lại: t ← t + 1, về dòng 2.2   ▷ thực hiện đúng A_{t+1}
      3   trả Q, N
      ```
    - phải:
      ```
      MỤC-TIÊU-SARSA(r, s′, a′)                                 [đổi]
      1  nếu s′ kết thúc: trả r
      2  trả r + γ Q(s′, a′)

      CẬP-NHẬT-Q(s, a, y)
      1  N(s,a) ← N(s,a) + 1; α ← α_{N(s,a)}(s,a) khi dùng lịch
      2  Q(s,a) ← Q(s,a) + α [y − Q(s,a)]
      ```
  - "**Đầu vào:** như MC-ĐIỀU-KHIỂN; bước học hằng hoặc lịch $\alpha_n(s,a)$."
  - "Bảng đổi thì chính sách đổi theo."
- **Số đếm:** đo 31 ngoài khối mã; trần 40. Cột trái 13 dòng, cột phải 6 dòng (≤ 14). Câu nối theo cổng NT (câu đủ chủ vị). Nhánh "ngược lại: $A_{t+1}$ ← rỗng" để biến không chưa gán khi trạng thái kế tiếp kết thúc, như `a2 = None` của hàm `sarsa` trong ghi chú (vòng 1, mạch 3 §4.5). Câu cuối chỉ chỗ cải thiện chính sách nằm trong thuật toán (vòng 1, mạch 3 §4.5, Ý đồ của mạch). Chú thích "với $y=G_t$ là CẬP-NHẬT-TRUNG-BÌNH" chuyển vào ghi chú diễn giả, kèm điều kiện bước học (vòng 1, mạch 3 §5.1). Vòng 2: câu nối nói dòng tô khác MC-ĐIỀU-KHIỂN ở đâu (mạch 3 vòng 2 §4k). Vòng 2, lượt mật độ: dòng cuối rút còn "Bảng đổi thì chính sách đổi theo"; vế lý do ở ghi chú diễn giả.
- **Ghi chú diễn giả:** Số dòng theo Thuật toán 06.14. So với điều khiển Monte Carlo có ba chỗ đổi: tính lợi tức và duyệt xuôi bị bỏ; hành động kế tiếp được chọn ở dòng 2.3, trước khi cập nhật, để mục tiêu dùng đúng hành động sẽ thực hiện; mục tiêu và cập nhật chạy sau mỗi chuyển. Thay mục tiêu bằng lợi tức thì thủ tục cập nhật này thành thủ tục cập nhật của Monte Carlo; muốn đúng trung bình mẫu, bước học còn phải bằng nghịch đảo số lần cập nhật. Dòng 2.5 cho phép cắt lượt ở $L$ bước. (≈ 140 âm tiết) Mỗi lần chọn đọc bảng hiện tại, nên bảng đổi thì chính sách đổi theo.
- **Lý do:** NT-RL-14 bước 6 (vòng rút gọn: chỉ chỗ thay đổi được tô); vai `cai-tien`. **Mục tiêu:** 3. **Liên kết:** ← mục tiêu; → chạy tay lượt 1.
- **Quyết định:** sửa (bản cũ "Thuật toán Sarsa" không đánh dấu dòng đổi).

#### `L06-3-05` Chạy tay Sarsa, lượt 1
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C05.
- **Mặt trang:**
  - câu nối: "Lượt 1, $\alpha=\tfrac12$, $\varepsilon=\tfrac12$, từ $\tD Q=0$; mỗi hàng là dòng 2.2–2.4."
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment`:

    | $t$ | Bộ năm | $\tC{Y_t}$ | $\delta_t$ | Giá trị mới |
    |---:|---|---|---:|---|
    | 0 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N,\mathrm{ch})$ | $2+\tfrac12\cdot0=2$ | $2$ | $\tD{Q(\mathrm M,\mathrm{nh})}=0+\tfrac12\cdot2=1$ (hiện dần 1) |
    | 1 | $(\mathrm N,\mathrm{ch},\tA1,\mathrm M,\mathrm{nh})$ | $1+\tfrac12\cdot1=\tfrac32$ | $\tfrac32$ | $\tD{Q(\mathrm N,\mathrm{ch})}=\tfrac34$ (hiện dần 2) |
    | 2 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N,\mathrm{nh})$ | $2+\tfrac12\cdot0=2$ | $1$ | $\tD{Q(\mathrm M,\mathrm{nh})}=1+\tfrac12\cdot1=\tfrac32$ (hiện dần 3) |
    | 3 | $(\mathrm N,\mathrm{nh},\tA{-10},\mathrm Q,\text{–})$ | $-10$ | $-10$ | $\tD{Q(\mathrm N,\mathrm{nh})}=-5$ (hiện dần 4) |
  - (hiện dần 3, cạnh hàng $t=2$) hàng Nóng thu nhỏ: ô chậm $\tfrac34$ không tô, ô nhanh $0$ khoanh nét đứt, nhãn thăm dò, nối vào số hạng $0$ của mục tiêu
  - (hiện dần 5) bảng nhỏ, nhãn Sau lượt 1, cùng khuôn `L06-2-13`, chú thích dưới bảng "in đậm: tham lam":

    | $\tD Q$ | chậm | nhanh |
    |---|---:|---:|
    | Mát | $0$ | **$\tfrac32$** |
    | Nóng | **$\tfrac34$** | $-5$ |
  - (hiện dần 2) "Ở $t=1$, chọn nhanh theo ô vừa sửa: $1>0$."
- **Số đếm:** đo 33; trần 40. Hàng $t=2$ được làm nổi: Sarsa đọc ô nhanh bằng $0$ dù ô chậm bằng $\tfrac34$ (vòng 1, mạch 3 §4.6). Kết quả là bảng hai chiều (cổng NT); ô in đậm là hành động tham lam, tức $\pi_1$. Lượt 2 không chạy trên trang: bước $t=1$ của lượt 2 là câu hỏi `L06-3-11` (NT33); bảng sau lượt 2 ở `L06-4-07`. Vòng 2: chú thích "in đậm: tham lam" dưới bảng sau lượt 1, nhãn "thăm dò" ở ô được chọn tại $t=2$ (mạch 3 vòng 2 §4e; quyết định của điều phối viên, mạch 3); dòng cuối rút gọn để bù. Vòng 3: dòng "Ở $t=1$" cho thấy chính sách đổi ngay trong lượt.
- **Ghi chú diễn giả:** Hàng $t=1$: hành động kế tiếp là lái nhanh ở Mát, và ô đó vừa thành 1 ở hàng trước, nên mục tiêu là ba phần hai. Hàng $t=2$: hành động kế tiếp là bước thăm dò lái nhanh ở Nóng, ô đó còn bằng 0, nên mục tiêu là 2 và ô Mát, nhanh lên ba phần hai. Hàng $t=3$: xe vào Quá nhiệt, không chọn hành động kế tiếp, mục tiêu là phần thưởng. So với Monte Carlo sau lượt 1, bảng khác ở ba ô, cùng chính sách tham lam $\pi_1$. (≈ 125 âm tiết) Sarsa đọc ô của hành động đã chọn, kể cả khi đó là bước thăm dò.
- **Lý do:** NT23 (ví dụ của mạch, cùng lượt 1 với mạch 2); NT-RL-14 bước 6 (chạy tay ngay sau listing). **Mục tiêu:** 3. **Liên kết:** ← listing; → cài đặt.
- **Quyết định:** sửa `C05` của dàn ý (bỏ dòng kết quả lượt 2 để câu hỏi không lặp số đã in; mục 7, lệch 6).

#### `L06-3-06` Cài đặt Sarsa
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C06.
- **Mặt trang:**
  - câu nối: "Hành động kế tiếp được chọn một lần, dùng trong mục tiêu, rồi thực hiện."
  - hình: `sarsa-end-cases-deck.svg` (mới, H11; rộng 760 px; trục thời gian của lượt 1 như `L06-3-01`; ba nhánh: "lượt tiếp tục" ở $t=1$: chọn, đọc, thực hiện; "bị cắt" ở $L=3$, xe ở Nóng: mục tiêu vẫn đọc ô (Nóng, nhanh), rồi dừng; "quá nhiệt" ở $t=3$: mục tiêu $-10$, không chọn; hai dấu cắt trên trục)
  - "Trạng thái kết thúc có giá trị $0$; điểm cắt không kết thúc, nên vẫn đọc ô kế tiếp."
  - "Dưới chính sách luôn chậm, $\alpha=\tfrac12$:"
  - hiển thị: $$\tD{Q(\mathrm M,\mathrm{ch})}:\ 0\to\tfrac12\to\tfrac78\to\tfrac{37}{32}\to\cdots\to2=\tA1+\tB{\tfrac12}\cdot2$$
- **Số đếm:** đo 40 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Sơ đồ ba nhánh thay danh sách cũ, tách hành động được thực hiện khỏi hành động chỉ dùng để tính mục tiêu ở điểm cắt (vòng 1, mạch 3 §4.7, ưu tiên 1). Quy ước giá trị ở trạng thái kết thúc chuyển từ `L06-1-02` xuống đây, nơi nó được dùng. Câu "mỗi cặp cần bộ đếm riêng" ở ghi chú diễn giả (vòng 1, mạch 3 §4.8). Vòng 2: dòng cuối đóng con số mở mạch: dưới chính sách luôn chậm, Sarsa sửa ô (Mát, chậm) ở mỗi chuyển, về điểm bất động $2$ (Nhận xét 06.15; mạch 3 vòng 2 §4a); câu về điểm cắt nêu lý do nhánh bị cắt vẫn đọc ô kế tiếp (§4f). Câu "bước học theo $N(s,a)$ cần một bộ đếm cho mỗi cặp" ở ghi chú diễn giả, là lý do chuyển sang `L06-3-07`.
- **Ghi chú diễn giả:** Nhận xét 06.15. Khi lượt tiếp tục, hành động kế tiếp được chọn một lần, dùng trong mục tiêu, rồi thực hiện; nếu chọn lại sau cập nhật, hành động thực hiện không còn là hành động mục tiêu đã đọc. Ở điểm cắt, trạng thái chưa kết thúc, nên vẫn chọn hành động và mục tiêu vẫn đọc bảng, như TD(0) ở Bài 05, rồi lượt dừng. Khi xe vào Quá nhiệt, mục tiêu chỉ là phần thưởng. Mỗi cặp cần bộ đếm riêng, vì các cặp được gặp với tần suất khác nhau. Hàm `sarsa_target` và `sarsa` của ghi chú cài đặt thuật toán. (≈ 145 âm tiết) Bước học theo $N(s,a)$ cần một bộ đếm riêng cho mỗi cặp; điều kiện trên lịch đó là nội dung của trang sau.
- **Lý do:** NT-RL-14 bước 7 (cài đặt không mã; tên hàm khớp ghi chú ở ghi chú diễn giả). **Mục tiêu:** 3. **Liên kết:** ← chạy tay; → giả thiết của định lý hội tụ.
- **Quyết định:** sửa (bản cũ "Kết thúc lượt, cắt ngắn và hết ngân sách"; theo Nhận xét 06.15).

#### `L06-3-07` Điều kiện Robbins–Monro theo cặp
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C07.
- **Mặt trang:**
  - hộp "**Định nghĩa.**" (Định nghĩa 06.17): "Bước $\tfrac12$ chỉ để tính tay; định lý cần:"
  - hiển thị: $$\alpha_n(s,a)\in(0,1],\qquad\sum_{n\ge1}\alpha_n(s,a)=\infty,\qquad\sum_{n\ge1}\alpha_n(s,a)^2<\infty\qquad\forall(s,a)$$
  - bảng `Lịch | Tổng thứ nhất vô hạn | Tổng thứ hai hữu hạn`:

    | Lịch | $\sum\alpha=\infty$ | $\sum\alpha^2<\infty$ |
    |---|---|---|
    | Tác dụng | sửa sai lệch đầu | nhiễu tắt dần |
    | $1/N(s,a)$ | có | có |
    | $\tfrac12$ hằng | có | **không** |
    | $1/(t+1)$, cặp ở $t=2^n$ | **không** | có |
    | $\max(0{,}05;n^{-0{,}6})$, thực hành | có | **không** |
- **Số đếm:** đo 34; trần 40. Một công thức hiển thị. Miền $(0,1]$ theo Định nghĩa 06.17 (vòng 1, mạch 3 §4.8). Hàng "Tác dụng" nói tác dụng của từng tổng; cột "có/không" thay các nhãn "ví dụ", "phi ví dụ" dài; ô "không" in đậm ở tổng bị vi phạm (vòng 1, mạch 3 §4.8; toàn bài 4.5). Câu mở "bước hằng vừa dùng chưa bảo đảm hội tụ" ở ghi chú diễn giả (vòng 1, mạch 3 §3.2). Vòng 2: câu định nghĩa nói quan hệ với điều kiện của Bài 05 và lý do theo cặp; $(0,1]$ vào dòng hiển thị; hàng liên hệ thực tế $\max(0{,}05;n^{-0{,}6})$ của bài thực hành (ghi chú §3.3; mạch 3 vòng 2 §4g; toàn bài vòng 2 J). Vòng 3: câu mở giải mâu thuẫn bề ngoài với bước $\tfrac12$ của các ví dụ.
- **Ghi chú diễn giả:** Bước học hằng một nửa vừa dùng giúp tính tay dễ, nhưng chưa bảo đảm hội tụ. Mỗi ô của bảng là một dãy ước lượng riêng, nhận một mẫu ở mỗi lần cặp của nó được cập nhật, nên điều kiện đặt cho từng cặp. Tổng thứ nhất vô hạn để ô đi được tới đích từ bất kỳ giá trị đầu nào; tổng thứ hai hữu hạn để nhiễu của mục tiêu tắt dần. Bước hằng vi phạm tổng thứ hai: ô dao động mãi quanh kỳ vọng của mục tiêu. Lịch đếm theo thời gian chung có thể vi phạm tổng thứ nhất: cặp chỉ được cập nhật ở các bước hai mũ $n$ có tổng bước học hữu hạn. (≈ 145 âm tiết) Điều kiện đếm theo lần cập nhật thứ $n$ của từng cặp, không theo bước chung. Bước hằng $\tfrac12$ hội tụ ở ví dụ vì chuyển dưới chính sách luôn chậm là tất định; khi có nhiễu, nó không thỏa tổng thứ hai.
- **Lý do:** NT-RL-19 (khái niệm gọn: định nghĩa, ví dụ, hai phi ví dụ nêu tổng bị vi phạm); quan hệ tổng quát–riêng với Định lý 05.23. **Mục tiêu:** 5. **Liên kết:** ← cài đặt; → định lý hội tụ.
- **Quyết định:** sửa `C07` của dàn ý (giả thiết nền của Nhận xét 06.16 chuyển vào dòng "Giả thiết:" của `L06-3-08`; thêm phi ví dụ theo thời gian chung của ghi chú).

#### `L06-3-08` Hội tụ: Sarsa dạng bảng
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C08.
- **Mặt trang:**
  - hộp "**Định lý.**" (Định lý 06.18):
    - "**Giả thiết:** giả thiết nền (MDP hữu hạn, thưởng bị chặn); $(\pi_t)$ là GLIE; bước học Robbins–Monro theo cặp."
    - "**Kết luận:** $\tD{Q_t}\to\tD{q_*}$ hầu chắc chắn."
  - "**Ý tưởng chứng minh.** GLIE làm mục tiêu Sarsa dần đọc ô lớn nhất kế tiếp; Robbins–Monro làm nhiễu tắt dần."
- **Số đếm:** đo 48; trần 50 (trang "Hội tụ: …", NT-RL-15(b)). Không câu nối (trang định lý). Đủ giả thiết nền của Nhận xét 06.16 ($Q_0$ hữu hạn, bước học chọn trước mẫu) và điều kiện chạy vô hạn của Định lý 06.18 (cổng NT; vòng 1, mạch 3 §4.9, ưu tiên 1). Tên "giả thiết nền" được giải thích ở đây và dùng lại ở `L06-4-09`. Vai trò của ba điều kiện và ý tưởng chứng minh ở ghi chú diễn giả (trần 50 không còn chỗ). Sáu công thức nội dòng (mục 8, điểm 3). Vòng 2: dòng "Ý tưởng chứng minh." hai bước (quyết định chiến lược 1 của điều phối viên); giả thiết nền ghi nghĩa trong ngoặc, bỏ lặp chữ "Giả thiết: giả thiết nền:" (mạch 3 vòng 2 §4c, §4m). Vế "tham lam theo bảng tối ưu từ một thời điểm" của Kết luận ở ghi chú diễn giả (trần 50). Vòng 3: "mục tiêu tối ưu" thành "đọc ô lớn nhất kế tiếp"; "mẫu theo $p$" sang ghi chú diễn giả (trần 50).
- **Ghi chú diễn giả:** Nguồn: Singh, Jaakkola, Littman và Szepesvári (2000); Szepesvári (2010), trang 67. "Mẫu theo $p$" nghĩa là mẫu kế tiếp có phân phối $p$ bất kể lịch sử. Mỗi điều kiện làm một việc. Thăm dò vô hạn, phần đầu của GLIE, giữ cho mọi ô tiếp tục nhận dữ liệu. Tham lam trong giới hạn đưa trung bình theo chính sách của mục tiêu về cực đại của hàng, tức về toán tử Bellman tối ưu: khoảng cách giữa hai đại lượng không vượt xác suất chọn hành động không tham lam nhân độ rộng của hàng. Robbins–Monro theo cặp làm nhiễu của mẫu tắt dần. Kết luận còn cho chính sách tham lam theo bảng là tối ưu từ một thời điểm ngẫu nhiên trở đi, không biết trước. Định lý chỉ tiệm cận, không cho tốc độ. (≈ 160 âm tiết) Từ đó, chính sách tham lam theo bảng tối ưu từ một thời điểm ngẫu nhiên, không biết trước. "Ô lớn nhất kế tiếp" là phần $\max_{a'}Q(S_{t+1},a')$ của phương trình Bellman tối ưu. Giả thiết nền còn gồm mẫu theo $p$ và bước học chọn trước mẫu.
- **Lý do:** NT-RL-14 bước 8 (đánh giá: hội tụ, giả thiết quyết định trên mặt trang); dòng "Ý tưởng chứng minh" của kết quả chính (bài học Bài 05). **Mục tiêu:** 5. **Liên kết:** ← Robbins–Monro theo cặp; → khi $\varepsilon$ không giảm.
- **Quyết định:** sửa (bản cũ "Hội tụ của Sarsa dạng bảng" ở mạch hội tụ riêng; nguồn theo tiêu đề Định lý 06.18 của ghi chú, khác dàn ý; mục 7, lệch 9).

#### `L06-3-09` Sarsa với $\varepsilon$ cố định
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C09.
- **Mặt trang:**
  - câu nối: "Với $\varepsilon=\tfrac12$, điểm dừng vẫn chọn nhanh; với $\varepsilon=\tfrac23$, chính sách ε-tham lam tâm chậm có:"
  - hiển thị: $$v=r_\pi+\tB\gamma P_\pi v\ \Rightarrow\ v=\bigl(\tfrac{32}{17};-\tfrac{48}{17}\bigr),\quad q(\mathrm M,\mathrm{ch})=\tA1+\tB{\tfrac12}v(\mathrm M)=\tfrac{33}{17},\quad q(\mathrm M,\mathrm{nh})=\tA2+\tB{\tfrac12}\cdot\tfrac12\bigl(v(\mathrm M)+v(\mathrm N)\bigr)=\tfrac{30}{17}$$
  - "**Nhận xét.** Bảng ổn định thì mục tiêu trung bình bằng bảng, nên bảng là giá trị của chính sách ε-tham lam theo nó."
  - hình: `eps-threshold-slide.svg` (vẽ lại, H12; rộng 760 px; tiêu đề hình "điểm dừng, giá trị đúng"; hiệu $q(\mathrm M,\mathrm{nh})-q(\mathrm M,\mathrm{ch})$ theo $\varepsilon$: $\tfrac34$ ở $0$, $\tfrac4{67}$ ở $\tfrac12$ nhãn "nhanh", $0$ ở $\tfrac6{11}$ nhãn "đồng hạng", $-\tfrac3{17}$ ở $\tfrac23$ nhãn "chậm", $-\tfrac{10}{17}$ ở $1$; vùng trên trục nhãn "ưu tiên nhanh", vùng dưới "ưu tiên chậm"; cạnh điểm $\tfrac23$ ghi $\tfrac{30}{17}-\tfrac{33}{17}=-\tfrac3{17}$ và nhánh nhỏ Mát → Nóng → Quá nhiệt, cạnh cuối ghi "nhanh", $\tfrac13$, $-10$; điểm $\varepsilon=\tfrac23$ tô)
- **Số đếm:** đo 40 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Hình nối mức thăm dò với nguy cơ Quá nhiệt và đổi dấu của hiệu (vòng 1, mạch 3 §4.10, ưu tiên 2; toàn bài 4.6). Nhận xét có điều kiện "bảng ổn định" (ưu tiên 1). Tiêu đề hình ghi số là giá trị đúng ở điểm dừng, không phải giá trị học sau hai lượt (vòng 1, toàn bài 4.1). Vòng 2: dòng hiển thị cho đường tính $\tfrac{33}{17}$, $\tfrac{30}{17}$ từ $v$ của tâm $\pi_{\mathrm{ch}}$ (Ví dụ 06.12; quyết định 2); "Nhận xét." nêu lý do của điểm dừng (Nhận xét 06.19; mạch 3 vòng 2 §4d). Vòng 3: câu nối nói vì sao chọn $\varepsilon=\tfrac23$ và gọi đúng đối tượng; $\tfrac14$ viết $\gamma\cdot\tfrac12$; $v$ là nghiệm của hệ ở `L06-4-16`.
- **Ghi chú diễn giả:** Nhận xét 06.19: điểm dừng là bảng mà gia số kỳ vọng bằng 0 ở mọi cặp, tức giá trị của chính sách ε-tham lam theo chính bảng đó. Các số trên hình giải bằng phương trình Bellman, không đến từ hai lượt chạy tay. Với $\varepsilon$ bằng hai phần ba và tâm luôn chậm, giá trị ở Mát là ba mươi hai phần mười bảy, và tham lam theo bảng cho lại tâm luôn chậm. Lái nhanh ở Mát đưa xe sang Nóng, nơi chính sách thăm dò vẫn lái nhanh với xác suất một phần ba và nhận trừ 10. Với $\varepsilon$ một nửa, hiệu là bốn phần sáu mươi bảy, dương, nên Sarsa vẫn chọn nhanh ở Mát như chính sách tối ưu. (≈ 150 âm tiết) Sarsa tính cả rủi ro lái nhanh ở Nóng, nên với ε lớn điểm dừng chọn chậm.
- **Lý do:** NT-RL-14 bước 8 (đánh giá có số; điểm dừng mở mạch 4); dàn ý rủi ro 3 ($\varepsilon=\tfrac23$ ghi trên trang). **Mục tiêu:** 4, 5. **Liên kết:** ← định lý; → so với Monte Carlo.
- **Quyết định:** sửa `C09` của dàn ý (hàng $\varepsilon=\tfrac12$ chỉ trên hình và ở ghi chú; ký hiệu $q_{\tilde\pi}$ theo ghi chú).

#### `L06-3-10` So sánh: điều khiển Monte Carlo và Sarsa
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C10.
- **Mặt trang:**
  - câu nối: "Cùng khung cập nhật, khác mục tiêu."
  - bảng (theo ghi chú §3.3):

    | Tiêu chí | Điều khiển Monte Carlo | Sarsa |
    |---|---|---|
    | Mục tiêu $\tC{Y_t}$ | $\tC{G_t}$ | $\tA{R_{t+1}}+\tB\gamma\,\tD{Q(S_{t+1},A_{t+1})}$ |
    | Cập nhật | sau khi lượt kết thúc | sau mỗi chuyển, cả khi lượt không kết thúc |
    | Chệch so với $\tD{q_\pi}$ | không, khi chính sách cố định và không bỏ lượt | có thể, khi $\tD Q\ne\tD{q_\pi}$ |
    | Hội tụ về $\tD{q_*}$ | chưa có định lý | giả thiết nền, GLIE, Robbins–Monro theo cặp |
    | Bộ nhớ thêm | $T$ chuyển của lượt | một chuyển |
- **Số đếm:** đo 70; trần 80 (trang so sánh). Gộp hai hàng "Cập nhật lúc nào", "Cần lượt kết thúc"; điều kiện "không bỏ lượt" của Monte Carlo; "chưa có định lý" thay "câu hỏi mở" (cổng NT; vòng 1, mạch 3 §4.11, ưu tiên 1). Hàng phương sai đề xuất bị bác: ghi chú không có khẳng định về phương sai của Sarsa (NT3). Hàng chi phí đổi thành bộ nhớ thêm; cả hai đọc một hàng $m$ ô mỗi lần chọn, ghi ở ghi chú diễn giả.
- **Ghi chú diễn giả:** Hai thuật toán dùng cùng quy tắc kéo ô về mục tiêu và cùng chính sách ε-tham lam; chúng khác ở mục tiêu. Mục tiêu Monte Carlo là lợi tức thật của lượt, không chệch khi chính sách cố định và không lượt nào bị bỏ, nhưng phải đợi lượt kết thúc. Mục tiêu Sarsa có ngay sau một chuyển nhưng đọc một ô của bảng, nên chệch khi bảng còn sai. Sutton và Barto gọi hội tụ của điều khiển Monte Carlo là câu hỏi mở (trang 99). Mỗi lần chọn, cả hai đọc một hàng có $m$ ô; Monte Carlo nhớ thêm cả lượt. (≈ 130 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (đánh giá bằng so sánh cùng tiêu chí); ý chính cuối của mạch trước câu hỏi. **Mục tiêu:** 3, 5. **Liên kết:** ← $\varepsilon$ cố định; → câu hỏi.
- **Quyết định:** giữ `C10` của dàn ý (hàng tiêu chí theo bảng của ghi chú).

#### `L06-3-11` Câu hỏi: một bước Sarsa ở lượt 2
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C11.
- **Mặt trang:**
  - "**Câu hỏi:** lượt 2, chuyển $(\mathrm M,\mathrm{nh},\tA2,\mathrm N,\mathrm{nh})$, $\alpha=\tfrac12$."
  - bảng nhỏ cùng khuôn `L06-3-05`:

    | $\tD Q$ | chậm | nhanh |
    |---|---:|---:|
    | Mát | $\tfrac78$ | $\tfrac32$ |
    | Nóng | $\tfrac34$ | $-5$ |
  - "Ô (Mát, nhanh) mới bằng bao nhiêu?"
  - `ol type="A"`: "$\tfrac{31}{16}$", "$\tfrac12$", "$\tfrac{101}{64}$", "$-\tfrac34$"
  - (hiện dần) "**Lời giải:** B."; ô $-5$ được khoanh trên bảng, nhãn đã chọn
  - (hiện dần, cùng lúc) hiển thị: $$\tC{Y_1}=\tA2+\tB{\tfrac12}\cdot(-5)=-\tfrac12,\qquad \tD{Q(\mathrm M,\mathrm{nh})}\leftarrow\tfrac32+\tfrac12\bigl(-\tfrac12-\tfrac32\bigr)=\tfrac12$$
  - (hiện dần, cùng lúc) bảng nhỏ:

    | Phương án | Mục tiêu đã dùng |
    |---|---|
    | A | $2+\tfrac12\max(\tfrac34;-5)$ |
    | C | $2+\tfrac12\bigl(\tfrac34\cdot\tfrac34+\tfrac14\cdot(-5)\bigr)$ |
    | D | $\tC{G_1}=-3$ |
- **Số đếm:** đo 34; trần 40. Không câu nối (khuôn trang câu hỏi). Dữ liệu đặt trong bảng $2\times2$ thay chuỗi công thức nội dòng (vòng 1, mạch 3 §5.3); $\varepsilon=\tfrac12$ ghi ở dòng giải thích phương án C để kiểm được phương án đó (vòng 1, mạch 3 §4.12). Lời giải nói riêng từng phương án sai (quyết định 7 của điều phối viên); ô $-5$ khoanh khi lời giải hiện, theo hình đề xuất của mạch 3 §4.12. Vòng 2: câu hỏi thành câu đủ nghĩa; ba phương án nhiễu thành bảng `Phương án | Mục tiêu đã dùng`, ô công thức báo trước ba cách đọc của `L06-4-11` (toàn bài vòng 2 I; mạch 3 vòng 2 §4j). Vòng 2, lượt mật độ: câu hỏi rút gọn.
- **Ghi chú diễn giả:** Mục tiêu Sarsa đọc ô của cặp kế tiếp mà chính sách thật sự chọn, ở đây lái nhanh ở Nóng, ô bằng trừ 5 sau bước thăm dò của lượt 1. Phương án A dùng cực đại của hàng Nóng, ba phần tư: đó là mục tiêu của Q-learning ở mạch sau, cho ba mươi mốt phần mười sáu. Phương án C lấy trung bình hàng Nóng với xác suất ba phần tư cho chậm và một phần tư cho nhanh, cho một trăm lẻ một phần sáu mươi tư. Phương án D dùng lợi tức trừ 3 của lượt 2 như Monte Carlo với bước học một nửa. (≈ 140 âm tiết)
- **Lý do:** NT33 (sau ý chính cuối; phương án A dựa trên hiểu nhầm có nguồn, mục 1.9; lời giải loại từng phương án). **Mục tiêu:** 3. **Liên kết:** ← so sánh; → bài tập.
- **Quyết định:** sửa `C11` của dàn ý (đổi sang chuyển $t=1$ của lượt 2: ở chuyển $t=2$ của lượt 1, giá trị $\tfrac32$ đã in ở `L06-3-05`, trái NT33; mục 7, lệch 6).

#### `L06-3-12` Bài tập: sai số Monte Carlo của giá trị hành động là tổng các sai số TD
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="sarsa"`. Mã dàn ý C12.
- **Mặt trang:**
  - "Một lượt kết thúc tại $T<\infty$, $\tC{G_T}=0$. Bảng $\tD Q$ có $\tD{Q(S_T,\cdot)}=0$; sai số TD của Sarsa:"
  - hiển thị: $$\delta_t=\tA{R_{t+1}}+\tB\gamma\,\tD{Q(S_{t+1},A_{t+1})}-\tD{Q(S_t,A_t)}$$
  - "Quy ước $\tD{Q(S_T,A_T)}=0$: không có hành động sau trạng thái kết thúc."
  - "**Câu hỏi:**"
    - "(a) Giả sử $\tD Q$ giữ cố định trong lượt. Chứng minh $\tC{G_t}-\tD{Q(S_t,A_t)}=\sum_{k=t}^{T-1}\tB\gamma^{k-t}\delta_k$ với mọi $t=0,\dots,T-1$."
    - "(b) Chỉ ra bước nào của chứng minh dùng giả thiết $\tD Q$ cố định, và đẳng thức thay đổi thế nào khi $\tD Q$ được cập nhật sau mỗi chuyển như trong SARSA."
- **Số đếm:** đo 77; trần 80 (trang "Bài tập: …" không lời giải). Một công thức hiển thị. Câu (a), (b) chép đúng Bài tập 06.10 của `exercises.md` (333a5e2); đoạn dữ kiện rút gọn cùng nội dung (lượt, $G_T=0$, $Q(S_T,\cdot)=0$, quy ước ở trạng thái kết thúc), đoạn nhắc đẳng thức (6.6) cho bảng $V$ chuyển vào ghi chú diễn giả, để giữ trần 80. Tiêu đề giữ tên bài trong `exercises.md`; đề xuất đổi tiêu đề bị bác vì điều kiện "bảng cố định" đã nằm ở câu (a) (vòng 1, mạch 3 §4.13). Gợi ý của tệp bài tập ở ghi chú diễn giả. Vòng 2: "Thuật toán 06.14" thành "SARSA", tên listing trên deck (toàn bài vòng 2 J).
- **Ghi chú diễn giả:** Bài tập 06.10 của tệp bài tập, theo Sutton và Barto, Bài tập 6.8. Với bảng giá trị trạng thái giữ cố định, đẳng thức tương ứng là Mệnh đề 05.17 của Bài 05. Gợi ý của tệp bài tập: cộng và trừ $\gamma Q(S_{t+1},A_{t+1})$, rồi dùng hệ thức truy hồi của lợi tức để đưa về cùng biểu thức tại $t+1$. Ở câu (b), Sarsa chỉ đổi ô của cặp vừa thực hiện ở mỗi bước. Lời giải ở tệp bài tập, không lên trang chiếu. (≈ 105 âm tiết)
- **Lý do:** NT-RL-14 bước 10; `order_check.py` (mạch `cai-tien` có `bai-tap`); bài chỉ cần kiến thức của mạch 3. **Mục tiêu:** 3, 5. **Liên kết:** ← câu hỏi; → mạch 4: Sarsa học giá trị của chính sách đang thăm dò.
- **Quyết định:** sửa `C12` của dàn ý (đánh số bài tập mới của điều phối viên: Bài tập 06.4 của ghi chú xếp vào mạch 4 vì câu (b), (c) cần Q-learning; trang dùng Bài tập 06.10, đề xuất của người viết bài tập; mục 7, lệch 11).

**Thời lượng mạch 3:** tiêu đề 0,5; giới hạn 1,5; ý tưởng 2; mục tiêu 2,5; listing 2,5; chạy tay 2,5; cài đặt 1,5; Robbins–Monro 2; định lý 2,5; $\varepsilon$ cố định 2; so sánh 2; câu hỏi 1,5; bài tập 1 → 24 phút.

### Mạch 4. Q-learning: học khác chính sách

`#/4`, `data-mach="cai-tien" data-bai-toan="1"`, 18 trang (`L06-4-00`–`L06-4-17`), 32 phút; ghi chú §4.1–§4.4, Bài tập 06.6 của ghi chú, Bài tập 06.11 của `exercises.md`.

**Dòng dẫn (cho người viết, không lên trang).** Từ điểm dừng của Sarsa với $\varepsilon=\tfrac23$ cố định, tách chính sách hành vi khỏi chính sách đích, lấy đích tham lam để được mục tiêu cực đại; chạy tay cạnh Sarsa trên cùng hai lượt; đánh giá bằng Định lý 06.24, thành tích khi học, ba cách đọc hàng kế tiếp và bảng so sánh ba thuật toán; kết bằng Bài tập 06.11 rồi bài tổng hợp 06.6 có lời giải.

**Câu chuyện.** Với $\varepsilon=\tfrac23$ cố định, Sarsa dừng ở giá trị của chính sách đang thăm dò và chọn chậm ở Mát, còn $q_*$ chọn nhanh. Chính sách sinh dữ liệu (hành vi) và chính sách mà mục tiêu đánh giá (đích) có thể khác nhau. Lấy đích là chính sách tham lam, mục tiêu thành phần thưởng cộng cực đại của hàng kế tiếp, mục tiêu của phương trình Bellman tối ưu, và không cần hành động kế tiếp của hành vi. Trên hai lượt, Q-learning cho bảng $(\tfrac{59}{64};\tfrac{65}{32};\tfrac34;-\tfrac{15}2)$, tham lam $\pi_1$, trong khi Sarsa cho $\pi_{\mathrm{ch}}$. Với mọi hành vi giữ độ phủ và bước học Robbins–Monro theo cặp, bảng hội tụ về $q_*$, kể cả khi $\varepsilon$ cố định; cái giá là, với cùng $\varepsilon$ cố định, hành vi khi học thu không hơn hành vi của Sarsa: ở hai điểm dừng với $\varepsilon=\tfrac23$, $\tfrac{34}{19}$ so với $\tfrac{32}{17}$ ở Mát; với $\varepsilon=\tfrac12$ hai thuật toán cùng chọn nhanh ở Mát.

**Thứ tự trên deck.** tiêu đề → giới hạn có số → hành vi và đích (định nghĩa; ví dụ và phi ví dụ) → ý tưởng với một cập nhật tính tay → mục tiêu Q-learning → listing (dòng đổi tô) → chạy tay hai lượt cạnh Sarsa → cài đặt → đánh giá (Định lý 06.24; thành tích khi học; ba cách đọc hàng kế tiếp; so sánh ba thuật toán) → câu hỏi → bài tập 06.11 → bài tổng hợp và lời giải.

**Cụm khái niệm.** *Chính sách hành vi, chính sách đích; học theo và khác chính sách* (tầng gọn): `L06-4-02` (định nghĩa, quan hệ $b=\pi$ là trường hợp riêng) → `L06-4-03` (hai ví dụ: Sarsa, Monte Carlo của Bài 05; phi ví dụ trên mặt trang: "trung bình lợi tức của các lượt chọn đều không đánh giá $\pi_1$ …, vì dữ liệu do chính sách khác sinh ra"; ví dụ học khác chính sách là Q-learning ở `L06-4-04`; liên hệ DQN ở ghi chú diễn giả). *Sarsa kỳ vọng* (phụ, `L06-4-11`: định nghĩa trong chú giải, ví dụ $\tfrac{73}{32}$ trên mặt trang), *thiên lệch cực đại* (phụ, ghi chú diễn giả `L06-4-11`).

#### `L06-4-00` Q-learning: học khác chính sách (điểm vào mạch 4)
- **Dữ liệu:** `section.strand-title`, `id="mach-4"`, `data-buoc="tieu-de-mach"`. Mã dàn ý D00.
- **Mặt trang:**
  - h2: `span.strand-number` "4." + "Q-learning: học khác chính sách"
  - `p.strand-keys strand-keys-list`, năm `span.key`:
    - "hai vai của chính sách khi học từ tương tác"
    - "mục tiêu cực đại của Q-learning"
    - "độ phủ và điều kiện bước học để Q-learning hội tụ"
    - "với ε cố định, tại điểm dừng, hành vi của Sarsa thu không ít hơn hành vi của Q-learning"
    - "ba cách đọc hàng giá trị kế tiếp"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: Sarsa cập nhật sau mỗi chuyển, nhưng với $\varepsilon$ cố định nó học giá trị của chính sách đang thăm dò. Việc của mạch: tách chính sách sinh dữ liệu khỏi chính sách được đánh giá, lấy chính sách được đánh giá là tham lam, và chạy tay trên cùng hai lượt. Đầu ra: thuật toán Q-learning, định lý hội tụ không cần GLIE, cái giá về thành tích khi học, và một khung mục tiêu chung cho ba thuật toán. (≈ 100 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 3, 4, 5. **Liên kết:** ← bài tập mạch 3; → giới hạn của Sarsa.
- **Quyết định:** sửa `D00` của dàn ý (vòng 1: khóa hội tụ có điều kiện bước học; khóa thành tích "không ít hơn" với điều kiện ε cố định, theo Nhận xét 06.25 và quyết định của điều phối viên; tên Sarsa kỳ vọng rời khỏi khóa; không dải `anchor-chain-l4.svg`, mục 1.11).

#### `L06-4-01` Sarsa học giá trị của chính sách đang thăm dò
- **Dữ liệu:** `data-buoc="cai-tien"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D01.
- **Mặt trang:**
  - câu nối: "Với $\varepsilon=\tfrac23$ cố định, điểm dừng của Sarsa chọn chậm ở Mát."
  - hình: `sarsa-vs-qstar-bars-deck.svg` (rộng 760 px; trái: điểm dừng của Sarsa, chậm $\tfrac{33}{17}$, nhanh $\tfrac{30}{17}$, chọn chậm; phải: $q_*$, chậm $\tfrac{11}4$, nhanh $\tfrac72$, chọn nhanh)
  - "Muốn học $\tD{q_*}$ khi hành vi vẫn thăm dò, không giảm ε, cần mục tiêu đánh giá chính sách tham lam."
- **Số đếm:** đo 33 (cộng nhãn hình dài); trần 40 (trang có hình). Vòng 3: câu cuối nói vì sao Sarsa với GLIE chưa đủ (phải giảm ε).
- **Ghi chú diễn giả:** Khi học, tác tử phải thăm dò; sau khi học, chính sách được dùng là chính sách tham lam. Sarsa đánh giá chính sách đang thăm dò, nên với $\varepsilon$ hai phần ba nó tính cả rủi ro lái nhanh ở Nóng vào giá trị của lái nhanh ở Mát, và chọn chậm. Giá trị tối ưu chọn nhanh ở Mát, vì chính sách tối ưu không bao giờ lái nhanh ở Nóng. Trên hai lượt, Sarsa cũng đã chọn chậm ở Mát: ở chuyển $t=1$ của lượt 2, mục tiêu đọc ô trừ 5 của bước thăm dò ở Nóng. (≈ 125 âm tiết) Sarsa với GLIE cũng về $q_*$, nhưng phải giảm ε; Q-learning cho phép giữ ε cố định trong khi học.
- **Lý do:** NT-RL-14 bước 9 (giới hạn có số của thuật toán trước). **Mục tiêu:** 4. **Liên kết:** ← tiêu đề mạch; → tách hai vai của chính sách.
- **Quyết định:** thêm.

#### `L06-4-02` Chính sách hành vi và chính sách đích
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D02 (phần định nghĩa).
- **Mặt trang:**
  - hộp "**Định nghĩa.**" (Định nghĩa 06.20), `ul`:
    - "Chính sách hành vi (behavior policy) $b$ sinh dữ liệu."
    - "Chính sách đích (target policy) $\pi$ được học."
    - "Học khác chính sách (off-policy): học $\pi$ từ dữ liệu của $b$."
    - "Học theo chính sách (on-policy): trường hợp $b=\pi$."
- **Số đếm:** đo 40; trần 40. Bốn mục (TB13); bốn công thức nội dòng. Mỗi mục là câu có chủ thể và hành động (vòng 1, mạch 4 §6.3). Câu nối bỏ: giới hạn ở `L06-4-01` dẫn thẳng vào định nghĩa. Vòng 2: mục 3 nêu nghĩa chính của Định nghĩa 06.20 (đánh giá $\pi$ từ dữ liệu của $b$), để phi ví dụ ở `L06-4-03` vi phạm đúng thuộc tính đã nêu; mục 4 rút gọn (mạch 4 vòng 2 §4.1). Vòng 3: học theo chính sách là trường hợp $b=\pi$ của học khác chính sách.
- **Ghi chú diễn giả:** Chính sách hành vi chọn các hành động khi tương tác; chính sách đích là chính sách mà mục tiêu cập nhật ước lượng giá trị. Một phương pháp học khác chính sách ước lượng giá trị của chính sách đích từ dữ liệu do chính sách hành vi sinh, và hai chính sách được phép khác nhau. Học theo chính sách là trường hợp riêng khi hai chính sách trùng nhau. Cả điều khiển Monte Carlo và Sarsa đều học theo chính sách. (≈ 100 âm tiết)
- **Lý do:** NT-RL-19 (khái niệm gọn: định nghĩa; quan hệ trường hợp riêng $b=\pi$ trên mặt trang). **Mục tiêu:** 4. **Liên kết:** ← giới hạn; → ví dụ và phi ví dụ.
- **Quyết định:** tách `D02` của dàn ý (định nghĩa và ví dụ thành hai trang; mục 7, lệch 8). Thuật ngữ "học theo chính sách" theo ghi chú (dàn ý viết "học cùng chính sách"; mục 7, lệch 10).

#### `L06-4-03` Hành vi và đích: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D02 (phần ví dụ).
- **Mặt trang:**
  - hình: `behavior-target.svg` (rộng 760 px; $b$ chọn hành động → môi trường trả mẫu chuyển → mẫu và bảng $Q$ cho mục tiêu theo $\pi$ → cập nhật $Q$)
  - "**Ví dụ.** Sarsa: $b=\pi=\pi_\varepsilon$. Monte Carlo của Bài 05: $b=\pi=\pi_{\mathrm{deu}}$."
  - "Trung bình lợi tức của các lượt chọn đều không đánh giá $\pi_1$: kỳ vọng $\tfrac{24}{17}\ne\tfrac72$, vì lợi tức chứa các hành động chọn đều."
- **Số đếm:** đo 35 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Câu nối bỏ: hình mang vị trí của $b$ và $\pi$ (vòng 1, mạch 4 §6.2). Phi ví dụ viết thành câu đủ chủ vị có thuộc tính bị vi phạm, không nhãn "Phi ví dụ:" (cổng NT; mạch 4 §6.3). Bốn công thức nội dòng. Vòng 2: "Ví dụ." theo danh sách nhãn; phi ví dụ nêu lý do là lợi tức cả lượt chứa các hành động chọn đều, dọn đường cho mục tiêu một bước (mạch 4 vòng 2 §4.1). Vòng 2, lượt mật độ: "cả lượt" bỏ.
- **Ghi chú diễn giả:** Hai ví dụ đều học theo chính sách, khác ở dữ liệu: Sarsa đổi chính sách trong khi học, Monte Carlo của Bài 05 giữ chính sách cố định. Câu thứ hai: dữ liệu đến từ chính sách chọn đều, khác $\pi_1$, nên trung bình lợi tức ở Mát có kỳ vọng hai mươi bốn phần mười bảy, giá trị của chính sách chọn đều, không phải ba rưỡi của $\pi_1$. Q-learning ở trang sau là ví dụ học khác chính sách: hành vi ε-tham lam, đích tham lam. DQN có hành vi ε-tham lam và mục tiêu đánh giá chính sách tham lam, nên cập nhật được từ các chuyển cũ đã lưu (Sutton và Barto 2018, §16.5). (≈ 150 âm tiết)
- **Lý do:** NT-RL-19 (hai ví dụ khác ở đặc điểm không thiết yếu; phi ví dụ nêu đối tượng, thuộc tính vi phạm, lý do; liên hệ thực tế có nguồn); NT30 (hình hai nhánh). **Mục tiêu:** 4. **Liên kết:** ← định nghĩa; → chọn đích tham lam.
- **Quyết định:** tách `D02` của dàn ý (xem `L06-4-02`).

#### `L06-4-04` Ý tưởng: mục tiêu của phương trình Bellman tối ưu
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D03.
- **Mặt trang:**
  - câu nối: "Lượt 1, $t=2$: hai cách chọn ở Nóng."
  - hiển thị ("**Nhắc lại:**"): $$\tD{q_*(s,a)}=\mathbb E\bigl[\tA{R_{t+1}}+\tB\gamma\max_{a'}\tD{q_*(S_{t+1},a')}\bigm|S_t=s,A_t=a\bigr]$$
  - hình: `figure.trace-stack` gồm `two-reads-deck-base.svg`, `two-reads-deck-l1.svg`, `two-reads-deck-l2.svg` (hiện dần; bản gộp `two-reads-deck.svg` cho bản in) (mới, H13; rộng 760 px; trái: Mát → "nhanh", $+2$ → Nóng; giữa: một hàng bảng Nóng, ô "chậm $\tfrac34$", ô "nhanh $0$"; trên hàng, mũi tên nét đứt "hành vi chọn nhanh" vào ô $0$; dưới hàng, mũi tên nét liền "đích chọn chậm" vào ô $\tfrac34$; phải: hai kết quả song song, "Sarsa" $Y=2+\tfrac12\cdot0=2$, "Q-learning" $Y=2+\tfrac12\cdot\tfrac34=\tfrac{19}8$; hiện dần: xe tới Nóng, Sarsa đọc, Q-learning đọc)
  - "Q-learning tương tự Sarsa, nhưng đọc ô lớn nhất của hàng kế tiếp thay cho ô của hành động kế tiếp."
- **Số đếm:** đo 29 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Một công thức hiển thị; phép cập nhật chuyển sang dòng thay số của `L06-4-05`. Hình dùng cùng một hàng Nóng cho hai cách đọc, cô lập đúng một khác biệt (vòng 1, mạch 4 §4.1, ưu tiên 1; toàn bài 4.6). Vòng 2: câu so với Sarsa thành câu đủ chủ vị (mạch 4 vòng 2 §4.2). Vòng 2, lượt mật độ: câu nối rút gọn; hình mang hai cách chọn ở Nóng.
- **Ghi chú diễn giả:** Trong phương trình Bellman tối ưu, cực đại nằm trong kỳ vọng, và kỳ vọng chỉ lấy theo môi trường, không theo chính sách nào. Thay ô của hành động kế tiếp trong mục tiêu Sarsa bằng cực đại của hàng kế tiếp, ta được một mục tiêu có chính sách đích tham lam, bất kể hành vi chọn gì. Ở chuyển này, hành vi chọn bước thăm dò lái nhanh ở Nóng, ô bằng 0; cực đại của hàng Nóng là ba phần tư của lái chậm. Sarsa cho mục tiêu 2, Q-learning cho mười chín phần tám. (≈ 125 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (ý tưởng, một cập nhật tính tay trên cùng chuyển với Sarsa, câu "tương tự … khác ở …"). **Mục tiêu:** 3, 4. **Liên kết:** ← hành vi và đích; → định nghĩa mục tiêu.
- **Quyết định:** sửa `D03` của dàn ý (dàn ý viết "cùng bảng với C11"; câu hỏi mạch 3 đổi chuyển, nên trang này dùng bảng của `L06-3-05` hàng $t=2$).

#### `L06-4-05` Mục tiêu Q-learning
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D04.
- **Mặt trang:**
  - hộp "**Định nghĩa.**" (Định nghĩa 06.21), hiển thị: $$\tC{Y_t}=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB\gamma\max_{a'\in\mathcal A(S_{t+1})}\tD{Q(S_{t+1},a')}}_{(2)}$$
  - chú giải: "(1) thưởng một bước; (2) giá trị kế tiếp theo tham lam."
  - hiển thị (thay số, lượt 1, $t=2$, cùng chuyển với `L06-4-04`): $$\tC{Y_2}=\tA2+\tB{\tfrac12}\max\bigl(\tfrac34;0\bigr)=\tfrac{19}8,\qquad \tD{Q(\mathrm M,\mathrm{nh})}\leftarrow\underbrace{1}_{t=0}+\underbrace{\tfrac12}_{\alpha}\bigl(\tfrac{19}8-1\bigr)=\tfrac{27}{16}$$
  - "**Trực quan.** Phân phối chuyển khi biết cặp không phụ thuộc hành vi; khi $\tD Q=\tD{q_*}$, mục tiêu có kỳ vọng $\tD{q_*}$."
- **Số đếm:** đo 35; trần 40. Hai công thức hiển thị (TB12). Thay số dùng lại chuyển lượt 1, $t=2$ của trang trước, như bảng công thức trung tâm mục 1.7; phép tính $\tfrac{59}{32}$ ở đúng hàng của `L06-4-07` (vòng 1, mạch 4 §3.2). Không câu nối; hai phép thay thế (môi trường cho một mẫu chuyển, bảng ước lượng giá trị tốt nhất ở trạng thái kế) ở ghi chú diễn giả (vòng 1, mạch 4 §4.2). Quy ước ở trạng thái kết thúc ở bảng của `L06-4-08`. Vòng 2: $\alpha$ có nhãn trong dòng thay số; "Trực quan." nêu lý do dữ liệu của hành vi dùng được cho đích tham lam (phân phối chuyển khi biết cặp không phụ thuộc hành vi), chuyển từ câu nối cũ của `L06-4-08` (quyết định của điều phối viên, mạch 4; mạch 4 vòng 2 §4.1, §4.2). Vòng 2, lượt mật độ: chú giải (2) rút gọn. Vòng 3: số 1 có nhãn $t=0$ trong dòng thay số.
- **Ghi chú diễn giả:** Có hai phép thay thế. Môi trường cho một mẫu chuyển, thay kỳ vọng theo phần thưởng và trạng thái kế. Bảng hiện tại ước lượng giá trị tốt nhất ở trạng thái kế, thay $q_*$. Số hạng hai là giá trị của trạng thái kế tiếp khi từ đó đi theo chính sách tham lam theo bảng; đó là chính sách đích. Mục tiêu không dùng hành động kế tiếp, nên chỉ cần bộ bốn. Ở chuyển lượt 1, $t=2$, mục tiêu là mười chín phần tám, ô Mát, nhanh thành hai mươi bảy phần mười sáu, còn Sarsa cho ba phần hai. Khi bảng đã đúng, kỳ vọng của mục tiêu bằng giá trị tối ưu của cặp, bất kể hành vi. (≈ 150 âm tiết)
- **Lý do:** NT31, NT32 (công thức trung tâm của mạch, nhãn số hạng, thay số, "Trực quan."). **Mục tiêu:** 3. **Liên kết:** ← ý tưởng; → thuật toán.
- **Quyết định:** sửa (bản cũ "Mục tiêu Q-learning" không nhãn số hạng; thay số mới ở lượt 2, $t=0$).

#### `L06-4-06` Thuật toán Q-learning dạng bảng (Q-LEARNING)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`, `data-vai="cai-tien"`. Mã dàn ý D05.
- **Mặt trang:**
  - câu nối: "Mục tiêu không cần hành động kế tiếp, nên chọn nó sau cập nhật."
  - listing hai cột (`div.algo-listing-cols code-left`; dòng `span.line-changed` đánh dấu [đổi]):
    - trái:
      ```
      Q-LEARNING(γ, K, L)
      1   Q(s,a) ← 0, N(s,a) ← 0, N(s) ← 0
      2   lặp K lần:
      2.1 →  quan sát S_0; t ← 0                                  [đổi]
      2.2 →  A_t ← CHỌN-ε-THAM-LAM(Q, S_t, ε)   ▷ hành vi b         [đổi]
      →     thực hiện A_t, quan sát R_{t+1}, S_{t+1}
      2.3 →  y ← MỤC-TIÊU-Q-LEARNING(R_{t+1}, S_{t+1})            [đổi]
      →     CẬP-NHẬT-Q(S_t, A_t, y)
      2.4 →  nếu S_{t+1} kết thúc hay t + 1 = L: sang lượt mới
      →     ngược lại: t ← t + 1, về dòng 2.2
      3   trả Q, N   ▷ chính sách học được: tham lam theo Q
      ```
    - phải:
      ```
      MỤC-TIÊU-Q-LEARNING(r, s′)                                  [đổi]
      1  nếu s′ kết thúc: trả r
      2  trả r + γ max_{a′} Q(s′, a′)   ▷ đích tham lam
      ```
  - "**Đầu vào:** như SARSA; hành vi bất kỳ chọn mọi cặp vô hạn lần (độ phủ), ở đây ε-tham lam."
- **Số đếm:** đo 34 ngoài khối mã; trần 40. Cột trái 11 dòng, cột phải 3 dòng. `CẬP-NHẬT-Q` giữ nguyên, không in lại. Câu nối thành câu đủ chủ vị (vòng 1, mạch 4 §6.3). Vòng 2: câu nối có lý do chọn sau cập nhật; "Đầu vào:" gọi tên độ phủ ở lần đầu; chú thích "đích tham lam" trong listing (mạch 4 vòng 2 §4.7; toàn bài vòng 2 J). Vòng 2, lượt mật độ: câu nối rút gọn, giữ lý do.
- **Ghi chú diễn giả:** Số dòng theo Thuật toán 06.22. Thủ tục mục tiêu cực đại thay thủ tục mục tiêu Sarsa; không còn bước chọn trước, vì mục tiêu không cần hành động kế tiếp: hành động ở trạng thái kế được chọn ở đầu bước sau, theo bảng vừa cập nhật. Thủ tục cập nhật giữ nguyên. Đầu ra là bảng; chính sách học được là chính sách tham lam theo bảng, khác chính sách hành vi dùng khi học. (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (vòng rút gọn, chỉ dòng đổi được tô); vai `cai-tien`. **Mục tiêu:** 3. **Liên kết:** ← mục tiêu; → chạy tay cạnh Sarsa.
- **Quyết định:** sửa (bản cũ không đánh dấu dòng đổi so với Sarsa).

#### `L06-4-07` Chạy tay Q-learning cạnh Sarsa trên hai lượt
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D06.
- **Mặt trang:**
  - câu nối: "Hai lượt, $\alpha=\gamma=\varepsilon=\tfrac12$, bảng riêng từ $0$."
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment`:

    | Lượt, $t$ | Bộ bốn | $\tC{Y_t}$ Sarsa | $\tC{Y_t}$ Q-learning | Q-learning, giá trị mới |
    |---|---|---:|---|---|
    | 1, 0 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N)$ | $2+\tfrac12\cdot0=2$ | $2+\tfrac12\max(0;0)=2$ | $\tD{Q(\mathrm M,\mathrm{nh})}=1$ (hiện dần 1) |
    | 1, 1 | $(\mathrm N,\mathrm{ch},\tA1,\mathrm M)$ | $1+\tfrac12\cdot1=\tfrac32$ | $1+\tfrac12\max(0;1)=\tfrac32$ | $\tD{Q(\mathrm N,\mathrm{ch})}=\tfrac34$ (hiện dần 2) |
    | 1, 2 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N)$ | $2+\tfrac12\cdot0=2$ | $2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$ | $\tD{Q(\mathrm M,\mathrm{nh})}=\tfrac{27}{16}$ (hiện dần 3) |
    | 1, 3 | $(\mathrm N,\mathrm{nh},\tA{-10},\mathrm Q)$ | $-10$ | $-10$ | $\tD{Q(\mathrm N,\mathrm{nh})}=-5$ (hiện dần 4) |
    | 2, 0 | $(\mathrm M,\mathrm{ch},\tA1,\mathrm M)$ | $1+\tfrac12\cdot\tfrac32=\tfrac74$ | $1+\tfrac12\max(0;\tfrac{27}{16})=\tfrac{59}{32}$ | $\tD{Q(\mathrm M,\mathrm{ch})}=\tfrac{59}{64}$ (hiện dần 5) |
    | 2, 1 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N)$ | $2+\tfrac12\cdot(-5)=-\tfrac12$ | $2+\tfrac12\max(\tfrac34;-5)=\tfrac{19}8$ | $\tD{Q(\mathrm M,\mathrm{nh})}=\tfrac{27}{16}+\tfrac12\cdot\tfrac{11}{16}=\tfrac{65}{32}$ (hiện dần 6) |
    | 2, 2 | $(\mathrm N,\mathrm{nh},\tA{-10},\mathrm Q)$ | $-10$ | $-10$ | $\tD{Q(\mathrm N,\mathrm{nh})}=-\tfrac{15}2$ (hiện dần 7) |
  - (hiện dần 8) hai bảng nhỏ cạnh nhau, chú thích chung Sau hai lượt, cùng khuôn `L06-2-13`, ô in đậm là hành động tham lam:

    | Q-learning | chậm | nhanh |
    |---|---:|---:|
    | Mát | $\tfrac{59}{64}$ | **$\tfrac{65}{32}$** |
    | Nóng | **$\tfrac34$** | $-\tfrac{15}2$ |

    | Sarsa | chậm | nhanh |
    |---|---:|---:|
    | Mát | **$\tfrac78$** | $\tfrac12$ |
    | Nóng | **$\tfrac34$** | $-\tfrac{15}2$ |
  - ô khác nhau giữa hai cột mục tiêu tô hai kiểu, chú thích dưới bảng: nền vàng, nhãn đọc ô khác, ở hàng (1, 2) và (2, 1); viền đậm, nhãn bảng đã khác, ở hàng (2, 0).
  - (hiện dần 8) "Sau hai lượt, ở Mát: Q-learning nhanh, Sarsa chậm."
- **Số đếm:** đo 35; trần 40. Câu nối ghi đủ tham số và hai bảng riêng (vòng 1, mạch 4 §4.3, ưu tiên 2). Kết quả là hai bảng hai chiều, chú thích "sau hai lượt", không vector bốn số (cổng NT; mạch 4 §6.2). Bảng chín hàng: người dựng đo ở 1280×720; nếu tràn, hai bảng kết quả đặt cạnh bảng tính, không tách trang. Vòng 2: cột Sarsa ghi biểu thức như cột Q-learning; hai kiểu tô tách hai nguyên nhân khác biệt, "đọc ô khác" và "bảng đã khác" (quyết định của điều phối viên; toàn bài vòng 2 E, H). Câu "hai bảng này chưa là điểm dừng" ở ghi chú diễn giả (trần). Vòng 2, lượt mật độ: câu nối rút gọn. Vòng 3: câu đọc kết quả sau hai lượt; ô (2, 1) tô đúng nguyên nhân (đọc ô khác).
- **Ghi chú diễn giả:** Mỗi hàng là một lần chạy dòng 2.2–2.3. Hai mục tiêu khác nhau lần đầu ở $t=2$ của lượt 1, chuyển của trang ý tưởng. Ở $t=1$ của lượt 2, khoảng cách lớn hơn: Sarsa đọc trừ 5, Q-learning vẫn đọc ba phần tư. Sau hai lượt, Q-learning chọn nhanh ở Mát như chính sách tối ưu; Sarsa chọn chậm. Đây là kết quả hữu hạn với bước học hằng một nửa, không thỏa Robbins–Monro: nó chưa nói gì về điểm dừng hay giới hạn hội tụ. (≈ 115 âm tiết) Hai bảng sau hai lượt với bước học hằng chưa là điểm dừng, cũng chưa là giới hạn của định lý.
- **Lý do:** NT23 (cùng ví dụ, so hai công cụ trên cùng số); NT-RL-14 bước 6 (chạy tay trên cùng lượt). **Mục tiêu:** 3, 4. **Liên kết:** ← listing; → cài đặt.
- **Quyết định:** giữ `D06` của dàn ý. Hàng của lượt 2 cột Sarsa chứa lời giải của câu hỏi `L06-3-11`, nay in sau câu hỏi đó.

#### `L06-4-08` Cài đặt Q-learning
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D07.
- **Mặt trang:**
  - câu nối: "Mục tiêu Q-learning ở ba trường hợp cuối lượt:"
  - bảng `Trường hợp | Mục tiêu`:

    | Trường hợp | Mục tiêu $\tC{Y_t}$ |
    |---|---|
    | lượt tiếp tục | $\tA{R_{t+1}}+\tB\gamma\max_{a'}\tD{Q(S_{t+1},a')}$ |
    | kết thúc | $\tA{R_{t+1}}$ |
    | bị cắt ở $L$ | $\tA{R_{L}}+\tB\gamma\max_{a'}\tD{Q(S_L,a')}$ |
  - "Sau khi học, dùng chính sách tham lam theo $\tD Q$, tắt thăm dò."
- **Số đếm:** đo 34; trần 40. Câu nối thay cụm "trọng số sửa" chưa được giải thích (vòng 1, mạch 4 §4.2). Ba trường hợp kết thúc thành bảng có chủ thể (cổng NT; NT30). Đánh giá chính sách học được bằng tham lam, tắt thăm dò, ở ghi chú diễn giả. Vòng 2: câu nối cũ lên `L06-4-05`; câu nối mới nói chính sách học được đánh giá bằng tham lam, tắt thăm dò, ý mà `L06-4-10` dùng (mạch 4 vòng 2 §4.1). Vòng 3: câu nối dẫn bảng; câu về chính sách đem dùng sau khi học.
- **Ghi chú diễn giả:** Nhận xét 06.23: phân phối của phần thưởng và trạng thái kế khi biết cặp là $p$, không phụ thuộc hành vi, nên mục tiêu không cần sửa theo hành vi. Hành vi chỉ quyết định cặp nào được cập nhật và bao nhiêu lần. Ở điểm cắt, trạng thái chưa kết thúc nên mục tiêu vẫn đọc cực đại của hàng. Bài thực hành đo chính sách học được bằng chính sách tham lam trên các hạt giống ngẫu nhiên (random seed) kiểm tra, và đo cả hành vi với $\varepsilon$ nhỏ. Hàm `q_learning_target` và `q_learning` của ghi chú cài đặt thuật toán. (≈ 130 âm tiết) Cực đại chỉ lấy trên các hành động hợp lệ.
- **Lý do:** NT-RL-14 bước 7 (cài đặt không mã). **Mục tiêu:** 3, 4. **Liên kết:** ← chạy tay; → định lý hội tụ.
- **Quyết định:** sửa (bản cũ "Dữ liệu hành vi trong Q-learning"; Nhận xét 06.23 lên câu nối).

#### `L06-4-09` Hội tụ: Q-learning dạng bảng
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D08.
- **Mặt trang:**
  - hộp "**Định lý.**" (Định lý 06.24):
    - "**Giả thiết:** giả thiết nền; độ phủ (kể cả ε cố định): mọi cặp được cập nhật vô hạn lần; bước học Robbins–Monro theo cặp."
    - "**Kết luận:** $\tD{Q_t}\to\tD{q_*}$ hầu chắc chắn."
  - "**Ý tưởng chứng minh.** Mục tiêu lấy mẫu toán tử Bellman tối ưu, một toán tử co."
- **Số đếm:** đo 50; trần 50 (trang "Hội tụ: …"). Không câu nối (trang định lý). "Giả thiết nền" được liệt kê ở `L06-3-08`. Cụm "kể cả khi hành vi giữ $\varepsilon$ cố định" chuyển vào ghi chú diễn giả; "hành vi tùy ý" giữ trên mặt trang (vòng 1, mạch 4 §4.3; cổng NT). Vòng 2: "độ phủ" có nghĩa trên mặt trang; "Ý tưởng chứng minh." theo danh sách nhãn và thành câu (mạch 4 vòng 2 §4.3). Câu "không cần GLIE" ở ghi chú diễn giả (trần 50). Vòng 3: vế "kể cả ε cố định".
- **Ghi chú diễn giả:** Nguồn: Watkins và Dayan (1992); Jaakkola, Jordan và Singh (1994); Tsitsiklis (1994); phát biểu ở Sutton và Barto (2018, tr. 131) và Szepesvári (2010, tr. 56–57). Định lý không cần GLIE, nên đúng cả khi hành vi giữ $\varepsilon$ cố định. Bước học hằng một nửa của hai lượt chạy tay không thỏa Robbins–Monro. Mục tiêu là một mẫu của toán tử Bellman tối ưu; toán tử này co theo chuẩn cực đại trên cặp, như Mệnh đề 04.21, nên trong cập nhật kỳ vọng sai số cực đại giảm. Bỏ độ phủ, ô lái nhanh ở Mát của chỗ kẹt giữ 0; bỏ Robbins–Monro, ô dao động mãi quanh kỳ vọng của mục tiêu. (≈ 150 âm tiết) Không cần GLIE: hành vi giữ ε cố định vẫn có độ phủ.
- **Lý do:** NT-RL-14 bước 8 (hội tụ, giả thiết quyết định trên mặt trang); dòng "Ý tưởng chứng minh" (bài học Bài 05). **Mục tiêu:** 5. **Liên kết:** ← cài đặt; → cái giá khi còn thăm dò.
- **Quyết định:** sửa (bản cũ "Hội tụ của Q-learning dạng bảng" và "Vai trò của từng giả thiết" ở mạch hội tụ riêng; ba ý "bỏ giả thiết" về ghi chú diễn giả).

#### `L06-4-10` Thành tích khi học và sau khi học
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D09.
- **Mặt trang:**
  - câu nối: "Ở hai điểm dừng với $\varepsilon=\tfrac23$, hành vi của Sarsa là chính sách ε-mềm tốt nhất."
  - hình: `behavior-risk-deck.svg` (mới, H14; rộng 820 px; hai cột "Sarsa" và "Q-learning"; ở Mát, xác suất lái nhanh của hành vi: $\tfrac13$ (tâm chậm) và $\tfrac23$ (tâm nhanh); cạnh Mát → Nóng của lái nhanh tô đậm; nhánh chung Nóng → Quá nhiệt, nhãn "nhanh", $\tfrac13$, $-10$, tô đỏ; dưới mỗi cột, ô "tắt thăm dò" ghi $2$ và $\tfrac72$)
  - "Khi học, hành vi của Q-learning tới Nóng thường hơn, nên chịu phạt nhiều hơn."
- **Số đếm:** đo 31 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Hàng "hành vi khi học" bỏ khỏi mặt trang để câu (d) của bài tổng hợp không lộ (quyết định 6 của điều phối viên; cổng NT); hàng "tắt thăm dò" nằm trên hình. Câu mở có điều kiện "hai điểm dừng" (vòng 1, mạch 4 §4.3). Hình rủi ro thay câu "vì hành vi của nó là ε-mềm tốt nhất" (vòng 1, mạch 4 §4.4; toàn bài 4.6). Dòng $\varepsilon=\tfrac12$ chặn việc học thuộc một thứ hạng sai (mạch 4 §4.4). Vòng 2: câu nối là dòng lý do của "hành vi Sarsa thu không ít hơn": ở hai điểm dừng, hành vi của Sarsa là chính sách ε-mềm tốt nhất (Nhận xét 06.25; quyết định của điều phối viên). Vòng 2, lượt mật độ: dòng $\varepsilon=\tfrac12$ sang ghi chú diễn giả.
- **Ghi chú diễn giả:** Nhận xét 06.25: điểm dừng của Q-learning không phụ thuộc hành vi, nhưng lợi tức thu được trong khi học là lợi tức của hành vi. Với $\varepsilon$ cố định, hành vi của Sarsa là chính sách ε-mềm tốt nhất, nên thu không ít hơn hành vi của Q-learning. Trên hình, hành vi của Q-learning lái nhanh ở Mát với xác suất hai phần ba, tới Nóng thường hơn, nơi bước thăm dò lái nhanh và nhận trừ 10. Sau khi tắt thăm dò, thứ tự đảo: Sarsa dùng chính sách luôn chậm, thu 2; Q-learning dùng $\pi_1$, thu ba rưỡi. Bài toán đi men vách đá của Sutton và Barto (2018, Ví dụ 6.6) cho cùng hiện tượng. (≈ 150 âm tiết) Với $\varepsilon=\tfrac12$, cả hai thuật toán cùng chọn nhanh ở Mát, nên khác biệt này chỉ có khi ε đủ lớn.
- **Lý do:** NT-RL-14 bước 8 (đánh giá có số, cái giá của học khác chính sách); dàn ý rủi ro 4 (vách đá một câu có nguồn ở ghi chú diễn giả). **Mục tiêu:** 4. **Liên kết:** ← định lý; → một khung cho ba mục tiêu.
- **Quyết định:** giữ `D09` của dàn ý (câu vách đá ở ghi chú diễn giả, nguồn không lên mặt trang).

#### `L06-4-11` Ba cách đọc hàng giá trị kế tiếp
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D10.
- **Mặt trang:**
  - câu nối: "Hai mục tiêu đọc hàng kế tiếp khác nhau; tại $t=2$, lượt 1."
  - hiển thị (Nhận xét 06.26): $$\tC{Y_t}=\tA{R_{t+1}}+\tB\gamma\sum_{a'}\underbrace{\pi(a'\mid S_{t+1})}_{(1)}\,\tD{Q(S_{t+1},a')}$$
  - chú giải: "(1) chính sách đích: ε-tham lam cho Sarsa kỳ vọng (Expected Sarsa), tham lam cho Q-learning."
  - hình: `expected-sarsa-weights-deck.svg` (mới, H15, thay `three-targets-axis-deck.svg`; rộng 640 px; hàng Nóng hai ô "chậm $\tfrac34$", "nhanh $0$", nhãn "giá trị"; ngay trên, hai xác suất $\tfrac34$, $\tfrac14$, nhãn "xác suất"; hai đường nối mỗi xác suất với ô được nhân)
  - hiển thị (`aligned`, thay số): $$\begin{aligned}\tC{Y_2}&=\tA2+\tB{\tfrac12}\bigl(\tfrac34\cdot\tfrac34+\tfrac14\cdot0\bigr)=\tfrac{73}{32}\\ \tD{Q(\mathrm M,\mathrm{nh})}&\leftarrow1+\tfrac12\bigl(\tfrac{73}{32}-1\bigr)=\tfrac{105}{64}\end{aligned}$$
  - "**Trực quan.** Sarsa lấy một mẫu của tổng, cùng kỳ vọng."
- **Số đếm:** đo 40 (nhãn hình ≤ 5 âm tiết); trần 40 (trang có hình). Hai công thức hiển thị (TB12). Tiêu đề đổi để không trùng "ba thuật toán" của `L06-4-12` (vòng 1, mạch 4 §3.2). Dòng thay số $\tfrac{73}{32}$ lên mặt trang (cổng NT; mạch 4 §4.5, ưu tiên 1); hình trọng số thay trục số bảy giá trị. Vòng 2: câu nối nêu lý do chuyển từ `L06-4-10` (ba thuật toán chỉ khác mục tiêu; quay về cùng bước); chú giải (1) gọi tên chính sách đích; "Trực quan." nêu cùng kỳ vọng (Nhận xét 06.26; quyết định 3). Vòng 3: câu nối nêu lý do từ `L06-4-10`; nguồn $(\tfrac34;\tfrac14)$ ở mục "Hình cần sửa khi dựng".
- **Ghi chú diễn giả:** Với $\varepsilon$ một nửa, chính sách ε-tham lam ở Nóng là ba phần tư chậm, một phần tư nhanh. Hai số ba phần tư trên hình khác nghĩa: một là xác suất, một là giá trị. Lấy trung bình theo chính sách được bảy mươi ba phần ba mươi hai; Sarsa đọc ô nhanh bằng 0 và được 2, Q-learning đọc cực đại và được mười chín phần tám. Sarsa là bản lấy mẫu một hành động của Sarsa kỳ vọng: hai mục tiêu có cùng kỳ vọng khi biết trạng thái kế, và Sarsa kỳ vọng không mang nhiễu của phép rút. Phép cực đại trên các ước lượng có nhiễu cho giá trị chệch lên, gọi là thiên lệch cực đại (maximization bias; Sutton và Barto 2018, §6.7). (≈ 150 âm tiết)
- **Lý do:** NT31, NT32 (công thức có nhãn, bảng thành phần trong chú giải, thay số trên hình, "Trực quan."); quan hệ tổng quát–riêng (yêu cầu tác giả). **Mục tiêu:** 3, 4. **Liên kết:** ← thành tích; → so sánh ba thuật toán.
- **Quyết định:** giữ `D10` của dàn ý (thiên lệch cực đại chỉ ở ghi chú diễn giả, không nêu bài sau, `luat-co-dinh.md`).

#### `L06-4-12` So sánh: điều khiển Monte Carlo, Sarsa và Q-learning
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D11.
- **Mặt trang:**
  - bảng (theo ghi chú §4.4):

    | Tiêu chí | Điều khiển Monte Carlo | Sarsa | Q-learning |
    |---|---|---|---|
    | Mục tiêu $\tC{Y_t}$ | $\tC{G_t}$ | $\tA{R_{t+1}}+\tB\gamma\tD{Q(S_{t+1},A_{t+1})}$ | $\tA{R_{t+1}}+\tB\gamma\max_{a'}\tD{Q(S_{t+1},a')}$ |
    | Dữ liệu trước cập nhật | cả lượt | bộ năm | bộ bốn |
    | Chính sách được đánh giá | ε-tham lam đang dùng | ε-tham lam đang dùng | tham lam theo $\tD Q$ |
    | Theo hay khác chính sách | theo | theo | khác |
    | Hội tụ về $\tD{q_*}$ | chưa có định lý, kể cả với GLIE | GLIE, Robbins–Monro theo cặp | độ phủ, Robbins–Monro theo cặp |
    | Bộ nhớ thêm | $T$ chuyển của lượt | một chuyển | một chuyển |
- **Số đếm:** đo 75; trần 80 (trang so sánh). Câu nối bỏ (lặp tiêu đề; vòng 1, mạch 4 §6.2). "Chưa có định lý" thay "câu hỏi mở" (cổng NT; mạch 4 §5.2). Hàng chi phí đổi thành bộ nhớ thêm, như `L06-3-10`. Vòng 2: ô Monte Carlo "chưa có định lý, kể cả với GLIE" (mạch 4 vòng 2 §4.7).
- **Ghi chú diễn giả:** Hàng mục tiêu là chỗ khác duy nhất trong quy tắc cập nhật; các hàng sau là hệ quả của nó. Lợi tức cần cả lượt; mục tiêu Sarsa cần bộ năm vì đọc hành động kế tiếp; mục tiêu cực đại chỉ cần bộ bốn. Hai thuật toán đầu đánh giá chính sách đang dùng, nên học theo chính sách; Q-learning đánh giá chính sách tham lam, nên học khác chính sách. Với điều khiển Monte Carlo, Sutton và Barto gọi hội tụ với khởi đầu thăm dò là câu hỏi mở và không nêu định lý với GLIE. Cả ba lưu một ô mỗi cặp. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (so sánh cùng tiêu chí; ý chính cuối của mạch nội dung cuối). **Mục tiêu:** 3, 4, 5. **Liên kết:** ← khung mục tiêu; → câu hỏi.
- **Quyết định:** giữ `D11` của dàn ý.

#### `L06-4-13` Câu hỏi: mục tiêu nào đọc hành động kế tiếp
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D12.
- **Mặt trang:**
  - hiển thị (dữ liệu của câu hỏi): $$t=1:\ (\mathrm M,\mathrm{nh},\tA2,\mathrm N),\qquad A_2:\ \mathrm{nh}\to\mathrm{ch}$$
  - "**Câu hỏi:** lượt 2, đổi $A_2$ như dòng trên: mục tiêu nào đổi?"
  - `ol type="A"`: "Không", "Sarsa", "Q-learning", "Cả hai"
  - (hiện dần) "**Lời giải:** B."
  - (hiện dần, cùng lúc) hiển thị: $$\text{Sarsa: }\ \tA2+\tB{\tfrac12}\cdot(-5)=-\tfrac12\ \to\ \tA2+\tB{\tfrac12}\cdot\tfrac34=\tfrac{19}8;\qquad \text{Q-learning: }\ \tA2+\tB{\tfrac12}\max\bigl(\tfrac34;-5\bigr)=\tfrac{19}8$$
  - (hiện dần, cùng lúc) "A sai: Sarsa đọc ô của hành động kế tiếp. C, D sai: Q-learning chỉ đọc ô lớn nhất."
- **Số đếm:** đo 40; trần 40. Không câu nối (khuôn trang câu hỏi). Câu hỏi không in dữ liệu: dữ liệu (lượt 2, $t=1$, hàng Nóng $(\tfrac34;-5)$ ở cả hai bảng) nằm trong công thức lời giải (vòng 1, mạch 4 §6.2). Lời giải nói riêng từng phương án sai (cổng NT; quyết định 7). "Sarsa", "Q-learning" trong `\text{}` là tên riêng. Vòng 2: dữ liệu của câu hỏi ở dòng hiển thị; lý do loại thành câu (mạch 4 vòng 2 §4.7; toàn bài vòng 2 I).
- **Ghi chú diễn giả:** Chuyển đang xét là bước $t=1$ của lượt 2: từ Mát lái nhanh, nhận 2, tới Nóng; ở cả hai bảng, hàng Nóng là ba phần tư và trừ 5. Mục tiêu Sarsa đọc ô của hành động kế tiếp, nên đổi theo lựa chọn của hành vi: từ trừ một nửa lên mười chín phần tám. Mục tiêu Q-learning đọc cực đại của hàng Nóng, nên hành động kế tiếp chỉ quyết định chuyển sau. Khi hành vi chọn đúng hành động tham lam, hai mục tiêu bằng nhau. Hiểu nhầm này là chỗ Sutton và Barto hỏi ở Bài tập 6.11 và 6.12. (≈ 130 âm tiết)
- **Lý do:** NT33 (sau ý chính cuối; trắc nghiệm trên hiểu nhầm có nguồn, mục 1.9; lời giải trên mặt trang). **Mục tiêu:** 4. **Liên kết:** ← so sánh; → bài tổng hợp.
- **Quyết định:** sửa `D12` của dàn ý (câu hỏi "bảng Q-learning hội tụ về đâu với $\varepsilon=\tfrac23$" trùng kết luận đã in ở `L06-4-09` và câu (c) của bài tổng hợp, trái NT33; mục 7, lệch 7).

#### `L06-4-14` Bài tập: Q-learning và Sarsa khi chọn hành động tham lam
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý: không có (trang mới, vòng 1).
- **Mặt trang:**
  - "SARSA và Q-LEARNING dùng cùng bước học $\alpha$, cùng bảng khởi tạo ($\tD Q=0$ ở trạng thái kết thúc) và cùng quy tắc chọn: hành động tham lam theo bảng hiện tại, phá hòa tất định như nhau."
  - "**Câu hỏi:**"
    - "(a) Xác định Q-learning có là cùng một thuật toán với Sarsa không."
    - "(b) Xác định hai thuật toán có luôn chọn cùng các hành động và thực hiện cùng các cập nhật trên cùng một môi trường không."
- **Số đếm:** đo 78; trần 80 (trang "Bài tập: …" không lời giải). Đề là Bài tập 06.11 của `exercises.md` (333a5e2): (a), (b) chép đúng; câu dẫn rút gọn cùng nội dung, và hai đoạn mô tả từng bước của Sarsa và Q-learning thay bằng tên hai listing `L06-3-04`, `L06-4-06`, để giữ trần 80. Trang mới của vòng 1 (quyết định 5 của điều phối viên).
- **Ghi chú diễn giả:** Bài tập 06.11 của tệp bài tập, theo Sutton và Barto, Bài tập 6.12. Khi hai thuật toán chọn tham lam, mục tiêu Sarsa đọc ô của hành động tham lam ở trạng thái kế, tức cực đại của hàng, nên mục tiêu có vẻ trùng mục tiêu Q-learning. Câu (b) hỏi về thứ tự: Sarsa chọn hành động kế tiếp trước khi cập nhật, Q-learning chọn sau khi cập nhật. Khi một chuyển quay lại đúng trạng thái vừa rời, bảng vừa đổi có thể đổi hành động tham lam. Lời giải, với phản ví dụ trên xe đua, ở tệp bài tập. (≈ 125 âm tiết)
- **Lý do:** NT-RL-14 bước 10; `luat-co-dinh.md` (mỗi mạch thuật toán có một trang "Bài tập: …" nêu đề một bài của `exercises.md`, lời giải không trên mặt trang); `order_check.py`. **Mục tiêu:** 4. **Liên kết:** ← câu hỏi về mục tiêu đọc hành động kế tiếp; → bài tổng hợp.
- **Quyết định:** thêm.

#### `L06-4-15` Bài tập tổng hợp: Sarsa và Q-learning khi $\varepsilon$ cố định
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D13.
- **Mặt trang:**
  - "Xe đua, $\tB\gamma=\tfrac12$, $\varepsilon=\tfrac23$, bước học Robbins–Monro theo cặp."
  - hình: `racing-model-deck.svg` (vẽ lại thu gọn, H16, từ hình xe đua của Bài 02; rộng 520 px, cột phải; nhãn chung "mô hình, để đối chiếu"; Mát: "chậm" $+1$ về Mát; "nhanh" $+2$, xác suất $\tfrac12$ về Mát, $\tfrac12$ sang Nóng; Nóng: "chậm" $+1$, xác suất $\tfrac12$ về Mát, $\tfrac12$ ở Nóng; "nhanh" $-10$ vào Quá nhiệt)
  - "**Câu hỏi:**"
    - "(a) Chứng tỏ $\tD q$ của chính sách tâm $\pi_{\mathrm{ch}}$ là điểm dừng của Sarsa."
    - "(b) Tính $\tD q$ của chính sách tâm $\pi_1$; chứng tỏ đó không là điểm dừng."
    - "(c) Bảng Q-learning hội tụ về đâu, nhờ giả thiết nào? Tham lam theo bảng đó là gì?"
    - "(d) So giá trị ở Mát khi học và sau khi tắt thăm dò, cho hai thuật toán."
- **Số đếm:** đo 76 (nhãn hình ≤ 5 âm tiết); trần 80 (trang "Bài tập: …" không lời giải). "cố định" bỏ khỏi dòng dữ kiện vì tiêu đề đã có; nghĩa của "tâm" nhắc lại vì lần định nghĩa ở `L06-2-09` cách hơn năm trang (cổng NT, TB11). Câu (a) và (c) sửa theo cổng NT để không hỏi lại số đã in ở `L06-3-09` và kết luận đã in ở `L06-4-09`; câu (a) gốc "Tính $q$ …" của Bài tập 06.6 thành "Chứng tỏ …" (mục 7, lệch 13; đề xuất sửa ghi chú cho tác giả, NT3). Hình mô hình với nhãn "mô hình, để đối chiếu" tách việc kiểm chứng bằng mô hình khỏi việc học từ mẫu (vòng 1, toàn bài 4.1; mạch 4 §4.6, ưu tiên 1). Gợi ý chuyển vào ghi chú diễn giả. Vòng 2: "chính sách tâm" thay "tâm" ở (a), (b); (c) giữ vế "tham lam theo bảng đó" như Bài tập 06.6 của ghi chú, cần cho (d) (mạch 4 vòng 2 §4.6). Dòng nhắc nghĩa "tâm" bỏ: (a), (b) đã gọi đúng đối tượng.
- **Ghi chú diễn giả:** Bài tập 06.6 của ghi chú. Gợi ý: một điểm dừng của Sarsa là $q$ của chính sách ε-tham lam theo chính nó; tính $q$, rồi kiểm tham lam theo $q$ có cho lại tâm đã giả sử không. Với $\varepsilon$ hai phần ba, hành động tham lam có xác suất hai phần ba, hành động kia một phần ba. Xác suất chuyển trên hình chỉ dùng để kiểm chứng kết quả bằng phương trình Bellman; Sarsa và Q-learning chỉ dùng các chuyển quan sát được. Câu (c) kiểm giả thiết độ phủ; câu (d) so hai loại thành tích. (≈ 120 âm tiết)
- **Lý do:** bài tổng hợp cuối mạch nội dung cuối (`luat-co-dinh.md`; NT-RL-14 bước 10). **Mục tiêu:** 4, 5. **Liên kết:** ← câu hỏi; → lời giải.
- **Quyết định:** giữ `D13` của dàn ý.

#### `L06-4-16` Bài tập tổng hợp, lời giải: điểm dừng của Sarsa
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D14 (phần (a), (b)).
- **Mặt trang:**
  - "**Lời giải:**"
  - (hiện dần 1) "(a) $\tfrac23$, $\tfrac13$: xác suất; $\tB{\tfrac14}=\tB\gamma\cdot\tfrac12$. (b) ở Mát: đổi chỗ hai số."
  - (hiện dần 1) hiển thị (`aligned`): $$\begin{aligned}\tD{v(\mathrm M)}&=\tfrac23\bigl(\tA1+\tB{\tfrac12}\tD{v(\mathrm M)}\bigr)+\tfrac13\bigl(\tA2+\tB{\tfrac14}\tD{v(\mathrm M)}+\tB{\tfrac14}\tD{v(\mathrm N)}\bigr)\\ \tD{v(\mathrm N)}&=\tfrac23\bigl(\tA1+\tB{\tfrac14}\tD{v(\mathrm M)}+\tB{\tfrac14}\tD{v(\mathrm N)}\bigr)+\tfrac13\cdot(\tA{-10})\end{aligned}$$
  - (hiện dần 2) hiển thị: $$\tD v=\bigl(\tfrac{32}{17};-\tfrac{48}{17}\bigr),\qquad \tD{q(\mathrm M,\mathrm{ch})}=\tA1+\tB{\tfrac12}\cdot\tfrac{32}{17}=\tfrac{33}{17}$$
  - (hiện dần 3) bảng:

    | $\tD q$ | $\tD v$ | Mát, chậm | Mát, nhanh | Nóng, chậm | Nóng, nhanh | Tham lam ở Mát |
    |---|---|---:|---:|---:|---:|---|
    | (a) tâm $\pi_{\mathrm{ch}}$ | $(\tfrac{32}{17};-\tfrac{48}{17})$ | $\tfrac{33}{17}$ | $\tfrac{30}{17}$ | $\tfrac{13}{17}$ | $-10$ | chậm, đúng tâm: dừng |
    | (b) tâm $\pi_1$ | $(\tfrac{34}{19};-\tfrac{54}{19})$ | $\tfrac{36}{19}$ | $\tfrac{33}{19}$ | $\tfrac{14}{19}$ | $-10$ | chậm, khác tâm: không dừng |
- **Số đếm:** đo 40; trần 40. Hai công thức hiển thị (TB12). Hệ số của hệ được chú giải: xác suất của chính sách, xác suất của môi trường; dòng mẫu từ $v$ sang $q$; kết quả trung gian $v=(\tfrac{34}{19};-\tfrac{54}{19})$ của câu (b) (vòng 1, toàn bài 4.7; mạch 4 §4.6). Bảng $q$ một hàng mỗi tâm, cột ghi rõ cặp, thay hai vector bốn số (cổng NT). Vòng 2: cột cuối ghi chuẩn kiểm điểm dừng (tham lam ở Mát so với tâm) (mạch 4 vòng 2 §4.6). Vòng 3: đường tính của hệ (b).
- **Ghi chú diễn giả:** Câu (a): rút gọn hệ cho bảy lần $v(\mathrm M)$ bằng 16 cộng $v(\mathrm N)$, và năm lần $v(\mathrm N)$ bằng trừ 16 cộng $v(\mathrm M)$; nghiệm là ba mươi hai phần mười bảy và trừ bốn mươi tám phần mười bảy. Giá trị hành động lấy từ phương trình một bước, như dòng mẫu cho lái chậm ở Mát. Tham lam chọn chậm ở cả hai trạng thái, đúng tâm đã giả sử, nên mục tiêu kỳ vọng ở mọi cặp bằng bảng: đây là điểm dừng. Câu (b): với tâm $\pi_1$, hệ cho ba mươi tư phần mười chín ở Mát; tham lam theo bảng chọn chậm ở Mát, khác tâm, nên Sarsa rời bảng này. (≈ 150 âm tiết)
- **Lý do:** bài tổng hợp có "Lời giải:" trên mặt trang (`luat-co-dinh.md`), một bước suy luận mỗi dòng. **Mục tiêu:** 4, 5. **Liên kết:** ← đề; → câu (c), (d).
- **Quyết định:** tách `D14` của dàn ý (lời giải hai trang; mục 7, lệch 8).

#### `L06-4-17` Bài tập tổng hợp, lời giải: Q-learning và thành tích
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning"`. Mã dàn ý D14 (phần (c), (d)).
- **Mặt trang:**
  - "**Lời giải:**"
  - (hiện dần 1) "(c) $\varepsilon>0$, Nóng tới được từ Mát: có độ phủ; bảng về $\tD{q_*}$, tham lam là $\pi_1$."
  - (hiện dần 2) bảng:

    | Ở Mát | Sarsa | Q-learning |
    |---|---:|---:|
    | hành vi khi học | $\tfrac{32}{17}$, tâm $\pi_{\mathrm{ch}}$ | $\tfrac{34}{19}$, tâm $\pi_1$ |
    | tham lam, tắt thăm dò | $2$ | $\tfrac72$ |
- **Số đếm:** đo 34; trần 40. Câu (c) nêu vì sao độ phủ thỏa trên xe đua, không khẳng định cho mọi MDP (vòng 1, mạch 4 §5.2). Cột "câu (a)", "câu (b)" cho thấy hai giá trị hành vi lấy từ đâu: chính sách ở câu (b) không là điểm dừng của Sarsa nhưng là hành vi của Q-learning tại điểm dừng (vòng 1, mạch 4 §4.6). Nhãn "**Lời giải:**" trên mặt trang, trần 40 của trang có lời giải. Vòng 2: (c) gọi tên độ phủ và nêu tham lam là $\pi_1$; bảng ghi "tâm $\pi_{\mathrm{ch}}$", "tâm $\pi_1$", trỏ về hai hàng của `L06-4-16`, nơi $\tfrac{32}{17}$ và $\tfrac{34}{19}$ được tính (quyết định 2). Vòng 2, lượt mật độ: (c) rút gọn.
- **Ghi chú diễn giả:** Câu (c): với $\varepsilon$ dương, mọi hành động có xác suất dương ở mỗi lần ghé; mỗi lượt bắt đầu ở Mát và lái nhanh tới được Nóng, nên khi chạy vô hạn, mọi cặp được cập nhật vô hạn lần. Với bước học Robbins–Monro theo cặp, Định lý 06.24 cho bảng về $q_*$, bằng mười một phần tư, ba rưỡi, năm phần hai và trừ 10, không cần GLIE. Câu (d): hành vi của Q-learning là chính sách ε-tham lam theo $q_*$, tức tâm $\pi_1$ của câu (b), dù chính sách này không là điểm dừng của Sarsa. Khi học, Sarsa thu không ít hơn; sau khi tắt thăm dò, Q-learning cho chính sách tối ưu. (≈ 150 âm tiết)
- **Lý do:** như `L06-4-16`. **Mục tiêu:** 4, 5. **Liên kết:** ← lời giải (a), (b); → mạch 5: ba thuật toán, một khung cập nhật, ba mục tiêu.
- **Quyết định:** tách `D14` của dàn ý (xem `L06-4-16`). Hàng "hành vi khi học" chỉ in ở lời giải (quyết định 6 của điều phối viên).

**Thời lượng mạch 4:** tiêu đề 0,5; giới hạn 1,5; hành vi và đích 2; ví dụ 2; ý tưởng 2; mục tiêu 2; listing 2; chạy tay 3; cài đặt 1,5; định lý 2,5; thành tích 1,5; ba cách đọc 2; so sánh 1,5; câu hỏi 1,5; bài tập 06.11 1,5; đề bài tổng hợp 1,5; lời giải (a)(b) 2; lời giải (c)(d) 1,5 → 32 phút.

### Mạch 5. Tổng kết

`#/5`, `data-mach="tong-ket"`, 8 trang (`L06-5-00`–`L06-5-07`), 12 phút; ghi chú "Tóm tắt chương", "Câu hỏi ôn cuối chương", "Hướng dẫn đọc thêm và tài liệu tham khảo". Không khái niệm mới (NT15); fragment được dùng (NT-RL-15(c)); tổng kết viết định tính, số chỉ khi là điều kiện hay kết luận (`luat-co-dinh.md`).

**Dòng dẫn (cho người viết, không lên trang).** Gom bảo đảm và giới hạn của ba thuật toán lên sơ đồ neo, rồi vào bảng phương pháp, rồi bảng kết quả, rồi trả lời câu hỏi trung tâm có điều kiện.

**Câu chuyện.** Ba thuật toán dùng một khung cập nhật cho bảng giá trị hành động và khác nhau ở mục tiêu. Mỗi mục tiêu kéo theo dữ liệu cần trước cập nhật, chính sách được đánh giá và điều kiện hội tụ. Câu trả lời cho câu hỏi trung tâm là một danh sách có điều kiện, và cả ba cùng một giới hạn: một ô cho mỗi cặp, mọi cặp phải được thử.

#### `L06-5-00` Tổng kết (điểm vào mạch 5)
- **Dữ liệu:** `section.strand-title`, `id="mach-5"`, `data-buoc="tieu-de-mach"`. Mã dàn ý E00.
- **Mặt trang:**
  - h2: `span.strand-number` "5." + "Tổng kết"
  - `p.strand-keys strand-keys-list`, ba `span.key`:
    - "một khung cập nhật, ba mục tiêu"
    - "điều kiện hội tụ và điểm dừng của từng thuật toán"
    - "chính sách được học và hành vi khi thăm dò"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: ba thuật toán điều khiển phi mô hình trên cùng xe đua và cùng hai lượt. Việc của mạch: đặt cơ chế, bảo đảm và giới hạn của chúng cạnh nhau, rồi trả lời câu hỏi trung tâm. Đầu ra: câu trả lời có điều kiện, và giới hạn chung của biểu diễn bảng. (≈ 70 âm tiết)
- **Lý do:** NT-RL-18, NT15. **Mục tiêu:** cả năm. **Liên kết:** ← bài tổng hợp; → sơ đồ neo.
- **Quyết định:** sửa `E00` của dàn ý (vòng 1: ba khóa ngắn, không đặt GLIE, Robbins–Monro và độ phủ cạnh nhau như thể cả ba thuật toán cùng cần; sơ đồ neo đủ khối ở `L06-5-01`, NT-RL-18).

#### `L06-5-01` Tổng kết: chuỗi ba thuật toán
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E00 (phần sơ đồ neo).
- **Mặt trang:**
  - `figure.trace-stack`: `anchor-chain-summary-base.svg` (rộng 900 px; khối bài toán có một hàng giá trị hai ô chậm, nhanh, nhãn "chưa biết"; ba khối Monte Carlo, Sarsa, Q-learning; cạnh Monte Carlo → Sarsa nhãn "chờ hết lượt"; cạnh Sarsa → Q-learning nhãn "phụ thuộc thăm dò"; chân hình "dữ liệu riêng từng cặp") và ba lớp hiện dần:
    - (hiện dần 1) `anchor-chain-summary-l1.svg`: dưới khối Monte Carlo, ba dòng "ε cố định", "bảng ổn định", "ε-mềm tốt nhất"
    - (hiện dần 2) `anchor-chain-summary-l2.svg`: dưới khối Sarsa, "thêm GLIE"; một thanh chung dưới hai khối Sarsa và Q-learning, hai dòng "giả thiết nền", "Robbins–Monro theo cặp", mũi tên tới "$q_*$"
    - (hiện dần 3) `anchor-chain-summary-l3.svg`: dưới khối Q-learning, "thêm độ phủ"; trong khối, ô cực đại khoanh, ô hành vi chọn nét đứt, nhãn "hành vi thu không hơn"
  - (hiện dần 1, dưới hình) "Monte Carlo với GLIE chưa có định lý: lợi tức của một ô đến từ nhiều chính sách."
  - (hiện dần 3, dưới hình) "Độ phủ: mọi cặp được cập nhật vô hạn lần. Cùng ε cố định, hành vi của Q-learning thu không hơn Sarsa; tắt thăm dò, chính sách của nó tối ưu."
- **Số đếm:** đo 49 (hai dòng dưới hình, 43; nhãn hình ≤ 5 âm tiết trừ "Robbins–Monro theo cặp", cộng 6); trần 80 (trang "Tổng kết: …"). Câu nối "Mỗi khối mở bằng giới hạn của khối trước" bỏ: hai nhãn cạnh mang nó (vòng 1, mạch 5 §4). Vòng 2: hai dòng dưới hình đưa lên mặt trang lý do của "Monte Carlo với GLIE chưa có định lý" (quyết định 1), nghĩa của độ phủ và đánh đổi có điều kiện của Nhận xét 06.25 (mạch 5 vòng 2 §4, ý 2–4). Nhãn cạnh đầu, ô hành vi nền vàng và trục thời gian nhỏ chưa làm: hình đã vẽ.
- **Ghi chú diễn giả:** Mạch 1 cho hai nhu cầu: bảng theo cặp và thăm dò. Điều khiển Monte Carlo đáp ứng cả hai; với $\varepsilon$ cố định, nếu bảng ổn định, nó dừng ở chính sách ε-mềm tốt nhất, nhưng phải chờ hết lượt. Sarsa cập nhật sau mỗi chuyển; mục tiêu của nó còn phụ thuộc hành vi đang thăm dò. Hai thuật toán một bước cùng cần giả thiết nền và bước học Robbins–Monro theo cặp; Sarsa cần thêm GLIE, Q-learning chỉ cần mọi cặp được cập nhật vô hạn lần. Với $\varepsilon$ cố định, hành vi của Q-learning khi học thu không hơn hành vi của Sarsa. (≈ 140 âm tiết)
- **Lý do:** NT15, TB2 (sơ đồ neo của tổng kết có lớp). **Mục tiêu:** cả năm. **Liên kết:** ← tiêu đề mạch; → ba phương pháp.
- **Quyết định:** sửa (hình H1 vẽ lại theo vòng 1: điều kiện chung đặt một lần dưới hai thuật toán một bước; nhãn giới hạn chỉ ở cạnh, không lặp ở khối; "hành vi thu không hơn" thay "hành vi thu ít hơn"; quyết định 8 của điều phối viên, cổng NT).

#### `L06-5-02` Tổng kết: ba phương pháp
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E02.
- **Mặt trang:**
  - hiển thị: $$\tD{Q(S_t,A_t)}\leftarrow\underbrace{\tD{Q(S_t,A_t)}}_{(1)}+\underbrace{\alpha}_{(2)}\bigl[\underbrace{\tC{Y_t}}_{(3)}-\tD{Q(S_t,A_t)}\bigr]$$
  - chú giải: "(1) ước lượng cũ; (2) bước học; (3) mục tiêu: lợi tức, hoặc thưởng cộng giá trị kế tiếp chiết khấu."
  - bảng `Phương pháp | Mục tiêu | Dữ liệu dùng | Bảo đảm | Giới hạn` (hàng hiện dần; hàng Sarsa giữ nguyên khi hiện hàng Q-learning; phần hành động được chọn và phần cực đại tô nền):

    | Phương pháp | Mục tiêu (3) | Dữ liệu dùng | Bảo đảm | Giới hạn |
    |---|---|---|---|---|
    | Monte Carlo | $\tC{G_t}$, trung bình mẫu | cả lượt | ε cố định: ε-mềm tốt nhất | chờ hết lượt |
    | Sarsa | $\tA{R_{t+1}}+\tB\gamma\,\tD{Q(S_{t+1},A_{t+1})}$ | bộ năm | thêm GLIE: tối ưu | ε cố định: giá trị thăm dò |
    | Q-learning | $\tA{R_{t+1}}+\tB\gamma\max_{a'}\tD{Q(S_{t+1},a')}$ | bộ bốn | thêm độ phủ: tối ưu | khi học thu không hơn Sarsa; mỗi cặp một ô |
- **Số đếm:** đo 80; trần 80 (trang "Tổng kết: …"). Một công thức hiển thị; bốn công thức nội dòng (ba mục tiêu và tiêu đề cột). Điều kiện chung của hai thuật toán một bước (giả thiết nền, Robbins–Monro theo cặp) nằm trên sơ đồ neo `L06-5-01` và bảng `L06-5-03`, không lặp ở đây, theo quyết định của điều phối viên về trang tổng kết. Cột "Bảo đảm", "Giới hạn" khôi phục, cột "Điều kiện dừng" bỏ (đã ở `L06-2-15`, `L06-3-06`, `L06-4-08`) (cổng NT; vòng 1, mạch 5 §4, điểm trừ chính). Hai mục tiêu một bước viết đủ phần thưởng và chiết khấu (mạch 5 §4). Vòng 2: chú giải (3) gọi tên thưởng và chiết khấu, màu không là kênh duy nhất; tiêu đề cột "Mục tiêu (3)" giải phóng một công thức nội dòng cho bước học $1/N$ của Monte Carlo; "Bảo đảm" nói hội tụ về đâu; giới hạn của Q-learning có điều kiện "cùng ε" (mạch 5 vòng 2 §4). Vế "mỗi cặp một ô riêng" ở ghi chú diễn giả (trần 80). Vòng 3: chú giải (3) đúng cho $G_t$; Monte Carlo ghi "trung bình mẫu" thay $\alpha=1/N$; giới hạn chung "mỗi cặp một ô" ở hàng Q-learning.
- **Ghi chú diễn giả:** Công thức trên cùng là khung chung: mỗi phương pháp kéo ô của cặp vừa thực hiện về một mục tiêu. Cột mục tiêu là chỗ khác duy nhất; các cột sau là hệ quả. Lợi tức cần cả lượt; mục tiêu Sarsa cần bộ năm vì đọc ô của hành động kế tiếp; mục tiêu cực đại chỉ cần bộ bốn. Với Monte Carlo, bước học là nghịch đảo số lần cập nhật, nên mỗi ô là trung bình mẫu. Hai thuật toán một bước còn cần giả thiết nền và bước học Robbins–Monro theo cặp. Mỗi giới hạn mở phương pháp ở hàng dưới, trừ giới hạn của Q-learning: đó là cái giá của học khác chính sách. (≈ 130 âm tiết) Giới hạn chung của cả ba: mỗi cặp một ô riêng, một ô không học từ dữ liệu của ô khác.
- **Lý do:** NT15; `CLAUDE.md` của học phần (bảng phương pháp của bài nhiều thuật toán, có giới hạn mở cải tiến tiếp theo, TB32). **Mục tiêu:** 2, 3. **Liên kết:** ← sơ đồ neo; → kết quả chính.
- **Quyết định:** sửa `E02` của dàn ý (vòng 1: đổi chỗ với bảng kết quả chính, theo thứ tự của điều phối viên; cột theo cổng NT).

#### `L06-5-03` Tổng kết: kết quả chính và điều kiện hội tụ
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E01 (gộp E03).
- **Mặt trang:**
  - bảng `Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán` (hai nhóm hàng hiện dần: hàng cải thiện, rồi ba hàng của quá trình học):

    | Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán |
    |---|---|---|
    | Cải thiện ε-tham lam ($\varepsilon=0$: tham lam) | $\pi$ ε-mềm, $\pi'$ theo giá trị đúng, cùng ε | $\tD{v_{\pi'}}\ge\tD{v_\pi}$, vì cực đại ≥ trung bình |
    | Monte Carlo, Sarsa, ε cố định | bảng ổn định | ε-mềm tốt nhất: tham lam theo giá trị của chính nó |
    | Monte Carlo với GLIE | — | chưa có định lý |
    | Hội tụ của Sarsa, Q-learning | giả thiết nền, Robbins–Monro theo cặp; Sarsa thêm GLIE, Q-learning thêm độ phủ | $\tD{Q_t}\to\tD{q_*}$ |
- **Số đếm:** đo 76; trần 80 (trang "Tổng kết: …"). Không câu nối (trang khung NT15). Bốn công thức nội dòng: ba ở cột công thức, một ở hàng hai, $\pi$ tính chung (quyết định của điều phối viên). Hàng thành tích chuyển lên sơ đồ neo và cột "Giới hạn" của `L06-5-02` (vòng 1, mạch 5 §4). Hàng cải thiện ε-tham lam ghi "theo giá trị đúng"; "Monte Carlo với GLIE" là hàng riêng; nghĩa của "độ phủ" ở dòng dưới hình `L06-5-01` (vòng 2, mục này sửa cho khớp mặt trang). Hai hàng hội tụ gộp một hàng: điều kiện chung trước, điều kiện riêng sau (mạch 5 §6, quyết định của điều phối viên về sơ đồ neo). Hai dòng lý do lên mặt trang ở vòng 2: "vì cực đại ≥ trung bình" ở hàng cải thiện, lý do của Monte Carlo với GLIE ở dòng dưới hình `L06-5-01`. Vòng 2: hai hàng cải thiện gộp một (ε = 0 là tham lam; Mệnh đề 06.7 đúng với 0 ≤ ε < 1), hàng có lý do "cực đại ≥ trung bình"; "Monte Carlo với GLIE" thành hàng riêng; hàng Sarsa ghi cùng kết luận với hàng Monte Carlo (Nhận xét 06.8, 06.19) (mạch 5 vòng 2 §4; quyết định 1). Vòng 3: hai hàng ε cố định gộp một, có dòng "vì"; mô tả nhóm hàng sửa khớp bảng.
- **Ghi chú diễn giả:** Hai hàng đầu là bảo đảm của một bước cải thiện khi biết đúng giá trị; lý do là cực đại không nhỏ hơn trung bình có trọng số. Hai hàng giữa mô tả điểm dừng nếu bảng ổn định, không phải định lý hội tụ. Hàng cuối gộp hai định lý của một quá trình học ngẫu nhiên; Sarsa cần thêm GLIE, Q-learning chỉ cần mọi cặp được cập nhật vô hạn lần. Cả hai cần giả thiết nền: MDP hữu hạn, thưởng bị chặn, $\gamma$ nhỏ hơn 1, bảng đầu hữu hạn, mẫu theo $p$, bước học chọn trước mẫu. Điều khiển Monte Carlo không có định lý tương ứng vì các lợi tức trong một ô đến từ nhiều chính sách. (≈ 140 âm tiết)
- **Lý do:** NT15; `CLAUDE.md` của học phần (bảng kết quả của mạch tổng kết). **Mục tiêu:** 1, 5. **Liên kết:** ← ba phương pháp; → vấn đề trung tâm.
- **Quyết định:** sửa `E01` của dàn ý (gộp `E03`: mỗi định lý hội tụ một hàng có giả thiết không được bỏ; vòng 1: đặt sau bảng phương pháp; mục 7, lệch 12).

#### `L06-5-04` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E04.
- **Mặt trang:**
  - hộp "**Câu hỏi:** Khi không biết hàm động lực, tìm một chính sách tốt từ các lượt tương tác thế nào?"
  - `ul` (mỗi mục hiện dần):
    - "Học giá trị từng cặp, không cần $p$; tham lam theo $\tD{q_*}$ cho $\pi_*$."
    - "Q-learning hội tụ nhờ độ phủ, Robbins–Monro theo cặp; Sarsa cần thêm GLIE."
    - "Với ε cố định, bảng ổn định của Monte Carlo, Sarsa cho chính sách ε-mềm tốt nhất."
    - "Cùng ε: khi học, Sarsa thu không ít hơn; tắt thăm dò, Q-learning không kém."
- **Số đếm:** đo 79; trần 80 (trang "Tổng kết: …"). Câu đủ chủ vị (cổng NT); mục đầu nêu cách lấy chính sách từ bảng (vòng 1, mạch 5 §4, câu được ưu tiên); dòng hiện dần cuối bỏ ở vòng 2 (xem dưới). Ba công thức nội dòng. Vòng 2: bốn mục có đánh đổi khi học và sau khi học (Nhận xét 06.25), mục 1 nói không cần $p$; dòng "ô lân cận" bỏ, vì Mát và Nóng không có quan hệ lân cận, và chân hình `L06-5-01` đã mang ý một ô không học từ ô khác (mạch 5 vòng 2 §4). "Giả thiết nền" không lặp ở mục 2 vì trần 80; nó ở bảng `L06-5-03`.
- **Ghi chú diễn giả:** Câu trả lời có điều kiện cho cả bài, trong phạm vi giả thiết nền. Bảng giá trị hành động bỏ được hàm động lực khỏi bước cải thiện, và chính sách tham lam theo giá trị tối ưu là chính sách tối ưu; chính sách ε-tham lam giữ cho mọi cặp còn nhận dữ liệu. Ba thuật toán cho ba mức bảo đảm, mỗi mức gắn với một giả thiết về thăm dò và bước học. Giới hạn chung: một ô không học được từ dữ liệu của ô khác; trên Lunar Lander rời rạc hóa, sau ba nghìn lượt Sarsa mới cập nhật 4 784 trong 8 748 cặp. Nguồn của các định lý: Singh và cộng sự (2000); Watkins và Dayan (1992). (≈ 150 âm tiết)
- **Lý do:** NT11, NT15 (câu trả lời có điều kiện cho cả bài, nguồn ở ghi chú diễn giả). **Mục tiêu:** cả năm. **Liên kết:** ← kết quả chính; → câu hỏi tự kiểm tra.
- **Quyết định:** sửa (bản cũ "Trả lời vấn đề trung tâm" theo bảy mạch; vòng 1: câu đủ chủ vị, cách lấy chính sách, giới hạn chung).

#### `L06-5-05` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E05.
- **Mặt trang:**
  - "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - `ol` (mỗi câu hiện dần):
    - "Sarsa có ε dương cố định và bước học $1/N(s,a)$. Có bảo đảm hội tụ về $\tD{q_*}$ không? Nếu ổn định, bảng đánh giá chính sách nào?"
    - "Vì sao cải thiện ε-tham lam không bảo đảm giá trị tăng sau mỗi lượt Monte Carlo?"
    - "Trong ba thuật toán, thuật toán nào dùng được các chuyển cũ của chính sách khác mà không phải sửa công thức mục tiêu?"
- **Số đếm:** đo 78; trần 80 (trang "Tổng kết: …"). Câu 1 không gợi ý phải chọn một định lý; câu 3 giới hạn trong ba thuật toán (vòng 1, mạch 5 §4). Hai công thức nội dòng. Vòng 2: câu 3 đổi "giữ nguyên mục tiêu" thành "không phải sửa công thức mục tiêu" (mạch 5 vòng 2 §4).
- **Ghi chú diễn giả:** Câu 1: không, vì $\varepsilon$ cố định vi phạm tham lam trong giới hạn; nếu ổn định, bảng là giá trị của chính sách ε-tham lam theo chính nó, chính sách ε-mềm tốt nhất. Câu 2: mệnh đề cần giá trị đúng của chính sách hiện tại; thuật toán chỉ có trung bình của một số hữu hạn lợi tức từ nhiều chính sách, và sau lượt 2, chính sách tham lam đổi từ $\pi_1$ sang chính sách luôn chậm, có giá trị nhỏ hơn. Câu 3: Q-learning, vì mục tiêu không dùng hành động của hành vi ở trạng thái kế; dữ liệu cũ còn phải đủ độ phủ thì định lý mới áp dụng. (≈ 150 âm tiết)
- **Lý do:** NT15 (mở bằng "Câu hỏi: trả lời và nêu kết quả đã dùng.", ba câu ngắn theo câu hỏi ôn cuối chương của ghi chú). **Mục tiêu:** 3, 4, 5. **Liên kết:** ← vấn đề trung tâm; → bài tập về nhà.
- **Quyết định:** sửa (bản cũ có câu hỏi trên dãy năm ô; vòng 1: lời câu 1, 3 theo mạch 5 §4).

#### `L06-5-06` Bài tập về nhà
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E06.
- **Mặt trang:**
  - bảng `Mạch | Bài trong ghi chú | Bài trong tệp bài tập` (mỗi bài xếp vào mạch cấp kiến thức cuối nó cần):

    | Mạch | Bài trong ghi chú | Bài trong tệp bài tập |
    |---|---|---|
    | 2. Điều khiển Monte Carlo | 06.1, 06.2, 06.3 | 06.7, 06.9 |
    | 3. Sarsa | — | 06.10, 06.12, 06.13 |
    | 4. Q-learning | 06.4, 06.5, 06.6 | 06.8, 06.11 |
  - "Ghi chú bài giảng · Bài tập" (hai liên kết xem tài liệu `material-viewer.html?doc=materials/lec-06/lecture-note.md&deck=…` và `…exercises.md…`)
- **Số đếm:** đo 22; trần 80. Tên mục rút gọn để tra nhanh, giữ số mạch (vòng 1, mạch 5 §4). Vòng 2: cột "Mục" thành "Mạch" (mạch 5 vòng 2 §4).
- **Ghi chú diễn giả:** Bài 06.7, 06.10, 06.11 và 06.6 đã có đề trên trang chiếu; bài 06.6 có lời giải ở cuối mạch 4. Hai bài 06.12 và 06.13 là bài lập trình trên lưới gió, dùng Sarsa với tám hay chín nước đi và với gió ngẫu nhiên. Bài 06.4 và 06.5 của ghi chú xếp vào mục 4 vì cần mục tiêu Q-learning và định lý hội tụ của nó. (≈ 95 âm tiết)
- **Lý do:** NT15; `CLAUDE.md` của học phần (bảng `Mục | Bài tập` theo mạch cấp kiến thức cuối; liên kết xem tài liệu). **Mục tiêu:** cả năm. **Liên kết:** ← câu hỏi tự kiểm tra; → tài liệu.
- **Quyết định:** sửa `E06` của dàn ý (số bài theo bản đánh số mới của `exercises.md`, điều phối viên chấp nhận; bài 06.4, 06.5 ở mục 4).

#### `L06-5-07` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`. Mã dàn ý E07.
- **Mặt trang:**
  - `ul`:
    - "Sutton và Barto (2018), *Reinforcement Learning: An Introduction*, ấn bản 2: §5.2–5.4, §6.4–6.7, §16.4, §16.5, §16.8."
    - "Szepesvári (2010), *Algorithms for Reinforcement Learning*: §4.3.1, §4.4."
    - "Watkins và Dayan (1992): hội tụ của Q-learning. Singh, Jaakkola, Littman và Szepesvári (2000): hội tụ của Sarsa."
    - "Mnih và cộng sự (2015): Atari. Reddy và cộng sự (2016): tàu lượn. Ipek và cộng sự (2008): bộ nhớ DRAM."
  - dòng cuối: liên kết "Bài tiếp theo" tới deck kế tiếp (không ghi số hay tên bài trên mặt trang, `luat-co-dinh.md`).
- **Số đếm:** đo 66; trần 80 (trang tài liệu). Mục đích đọc gắn với hai nhóm công trình cuối (vòng 1, mạch 5 §4).
- **Ghi chú diễn giả:** Sutton và Barto chương 5 và 6 là nguồn chính của điều khiển Monte Carlo, Sarsa và Q-learning; chương 16 cho ba ứng dụng. Szepesvári cho phát biểu hội tụ của Q-learning và Sarsa. Hai bài báo gốc chứng minh hội tụ. Danh sách đầy đủ, có số trang, ở cuối ghi chú bài giảng, kể cả xe đua của Klein và Abbeel, CS188. Bài sau thay bảng bằng một hàm có tham số dùng chung giữa các trạng thái. (≈ 105 âm tiết)
- **Lý do:** NT15, `CLAUDE.md` của học phần (trang cuối "Tài liệu tham khảo" với liên kết bài sau). **Mục tiêu:** khung. **Liên kết:** ← bài tập về nhà; → bài sau.
- **Quyết định:** sửa (bản cũ gộp "Bài tập về nhà và tài liệu đọc"; deck nguồn của dàn ý không lên mặt trang, nó có trong danh sách tài liệu của ghi chú bài giảng).

**Thời lượng mạch 5:** tiêu đề 0,5; sơ đồ neo 2; ba phương pháp 2; kết quả chính 2,5; vấn đề trung tâm 2; câu hỏi tự kiểm tra 1,5; bài tập về nhà 1; tài liệu 0,5 → 12 phút.

## 4. Mật độ

Số đếm trong các mục trang là số đo bằng `scratchpad/lec06/ra-sb/dem_mat_do.py` trên các chuỗi mặt trang (cách đếm của `deck_lint.py`: âm tiết ngoài KaTeX, cộng một cho mỗi `$…$` nội dòng; trong ô bảng chỉ đếm chữ, không đếm số và công thức; tiêu đề, công thức hiển thị, khối mã và ghi chú diễn giả không đếm). Nhãn hình giữ ≤ 5 âm tiết nên không cộng, trừ "Robbins–Monro theo cặp" trên `L06-5-01` (cộng 6). Người dựng đo lại bằng `deck_lint.py --course rl-plan` sau khi dựng và sửa theo thứ tự NT30 → chuyển sang ghi chú diễn giả → tách.

| Loại trang | Trần | Trang | Lớn nhất đo được |
|---|---:|---|---:|
| nội dung, có hay không có hình, kể cả "Bài tập …, lời giải" | 40 | mọi trang khác | 40 |
| "Hội tụ: …", "Ý tưởng chứng minh: …" | 50 | `L06-2-08` 42, `L06-2-18` 49, `L06-3-08` 49, `L06-4-09` 45 | 49 |
| mục tiêu, nội dung, so sánh, tổng kết, tài liệu, "Bài tập: …" không lời giải | 80 | `L06-1-03`, `L06-1-04`, `L06-2-17`, `L06-2-21`, `L06-3-10`, `L06-3-12`, `L06-4-12`, `L06-4-14`, `L06-4-15`, `L06-5-01`–`L06-5-07` | 80 (`L06-5-04`) |

- Trung vị đo của 67 trang có đếm (trừ bìa và các trang tiêu đề mạch), sau vòng 2: 35, bằng đích của bản giao việc. Không trang nào vượt trần.
- Trang trần 40 sát trần (39–40) sau vòng 2: `L06-1-05`, `L06-2-19`, `L06-3-03`, `L06-3-06`, `L06-3-07`, `L06-3-09`, `L06-4-02`, `L06-4-11`, `L06-4-13`, `L06-4-16` 40; `L06-1-02`, `L06-1-09`, `L06-2-14`, `L06-2-15`, `L06-2-16` 39. Trang trần 80 sát trần: `L06-5-02` 80, `L06-5-04` 79, `L06-4-14`, `L06-5-05` 78. Nếu số đo của `deck_lint.py` cao hơn, mục trang ghi câu chuyển sang ghi chú diễn giả trước.
- Giới hạn khác: ≤ 4 mục danh sách (TB13), ≤ 2 công thức hiển thị (TB12; khối `aligned` tính một), ≤ 1 hộp chữ. TB11 (≤ 4 ký hiệu nội dòng mỗi trang): mười hai trang vượt khi đếm mọi `$…$` nội dòng (mục 8, điểm 3). Trang tổng kết giữ khoảng ≤ 4 công thức nội dòng mỗi trang (quyết định mạch 5 của điều phối viên).
- Listing: `L06-2-12`, `L06-3-04`, `L06-4-06`, mỗi listing một trang riêng (TB14); số đếm không tính khối mã, chỉ tính chú thích ngoài khối.

## 5. Hình theo trang

Mọi hình ở `img/lec-06/` (viewBox rộng 1100, chữ nhỏ nhất 22 đơn vị). Hình "xong" đã vẽ theo `scratchpad/lec06/hinh/danh-sach.md`; H1–H16 đã vẽ theo mục "Hình cần vẽ" (danh sách `scratchpad/lec06/hinh2/danh-sach.md`). Bảy hình ghi chú đang dẫn được vẽ thành bản mới hậu tố `-slide.svg`; người dựng deck dùng tên ở cột "Hình". Rộng đặt trên trang ≥ 760 px để chữ ≥ 15 px, trừ hình đặt ở cột phải (`racing-hidden-deck.svg` 560 px, `mc-backup-v.svg` 400 px, `expected-sarsa-weights-deck.svg` 640 px, `racing-model-deck.svg` 520 px): người dựng chọn viewBox của các hình này hẹp hơn để chữ vẫn ≥ 15 px.

| Trang | Hình | Rộng | Trạng thái |
|---|---|---:|---|
| `L06-1-04` | `anchor-chain-slide.svg` | 820 | đã vẽ, tên mới (H4) |
| `L06-1-05` | `observed-branch.svg` | 760 | đã vẽ (H2) |
| `L06-1-06` | `racing-hidden-deck.svg` | 560 | xong |
| `L06-1-07` | `v-needs-p-slide.svg` | 760 | đã vẽ, tên mới (H3) |
| `L06-1-09` | `greedy-stuck-deck.svg` | 760 | xong |
| `L06-1-10` | `applications-ctrl-deck.svg` | 820 | xong |
| `L06-2-05` | `eps-greedy-bars-slide.svg` | 820 | đã vẽ, tên mới (H6) |
| `L06-2-06` | `eps-soft-sets-slide.svg` | 760 | đã vẽ, tên mới (H7) |
| `L06-2-10` | `gpi-mc-slide.svg` | 820 | đã vẽ, tên mới (H8) |
| `L06-2-21` | `mc-backup-v.svg` | 400 | đã vẽ (H5) |
| `L06-3-01` | `update-times-ctrl-slide.svg` | 760 | đã vẽ, tên mới (H9) |
| `L06-3-02` | `sarsa-backup-slide.svg` | 760 | đã vẽ, tên mới (H10) |
| `L06-3-06` | `sarsa-end-cases-deck.svg` | 760 | đã vẽ (H11) |
| `L06-3-09` | `eps-threshold-slide.svg` | 760 | đã vẽ, tên mới (H12) |
| `L06-4-01` | `sarsa-vs-qstar-bars-deck.svg` | 760 | xong |
| `L06-4-03` | `behavior-target.svg` | 760 | xong (vẽ lại trước vòng 1) |
| `L06-4-04` | `two-reads-deck-base.svg`, `-l1.svg`, `-l2.svg` (`figure.trace-stack`); bản gộp `two-reads-deck.svg` | 760 | đã vẽ (H13) |
| `L06-4-10` | `behavior-risk-deck.svg` | 820 | đã vẽ (H14) |
| `L06-4-11` | `expected-sarsa-weights-deck.svg` | 640 | đã vẽ (H15), thay `three-targets-axis-deck.svg` |
| `L06-4-15` | `racing-model-deck.svg` | 520 | đã vẽ, thu gọn (H16) |
| `L06-5-01` | `anchor-chain-summary-base.svg`, `-l1.svg`, `-l2.svg`, `-l3.svg` | 900 | đã vẽ (H1) |

- Bảng HTML (không vẽ thêm hình): `L06-1-06`, `L06-1-07`, `L06-1-08`, `L06-2-01`, `L06-2-02`, `L06-2-03`, `L06-2-09`, `L06-2-13`, `L06-2-14`, `L06-2-17`, `L06-2-18`, `L06-2-19`, `L06-3-05`, `L06-3-07`, `L06-3-10`, `L06-3-11`, `L06-4-07`, `L06-4-08`, `L06-4-12`, `L06-4-16`, `L06-4-17`, `L06-5-02`, `L06-5-03`, `L06-5-06`.
- Mạch nội dung nào cũng có ít nhất một hình (NT29): mạch 2 bốn hình, mạch 3 bốn hình, mạch 4 sáu hình.
- `three-targets-axis-deck.svg` không còn dùng. `anchor-chain-l2.svg`, `-l3.svg`, `-l4.svg` đã vẽ nhưng không dùng (mục 1.11; mục 8, điểm 1).

## 6. Số trang và thời lượng

| Mạch | Trang | Phút |
|---|---:|---:|
| 1. Mở đầu | 11 | 14 |
| 2. Điều khiển bằng Monte Carlo với chính sách ε-tham lam | 22 | 38 |
| 3. Sarsa: mục tiêu một bước theo chính sách | 13 | 24 |
| 4. Q-learning: học khác chính sách | 18 | 32 |
| 5. Tổng kết | 8 | 12 |
| **Tổng** | **72** | **120** |

72 ≤ 72 (NT-RL-14): không còn chỗ cho trang tách thêm; trang nào cần tách phải gộp hay bỏ một trang khác. Thời lượng từng trang ở dòng "Thời lượng mạch k" cuối mỗi mạch. So với dàn ý (65 trang; 14/38/26/30/12 phút): mạch 1 thêm một trang (tách A07, A08), mạch 2 thêm ba (tách B10, B12, B14), mạch 4 thêm ba (tách D02, D14; trang "Bài tập:" 06.11 mới ở vòng 1); mạch 3 bớt 2 phút và mạch 4 thêm 2 phút vì các trang tách mới. Trang 06.11 lấy 1,5 phút từ ba trang đánh giá của mạch 4 (thành tích, so sánh, lời giải (c)(d), mỗi trang bớt 0,5).

## 7. Lệch so với dàn ý

Dàn ý: `planning/lec-06/outline.md` (commit `5644d58`). Mỗi lệch ghi ở mục trang liên quan; danh sách dưới đây để điều phối viên ghi vào `review-log.md`.

1. **Mục tiêu: sáu dòng thành năm.** `luat-co-dinh.md` cho 3–5 dòng; dòng 1 và 2 của dàn ý gộp thành "Cải thiện chính sách ε-tham lam (ε-greedy) theo giá trị hành động." (`L06-1-03`, mục 1.3).
2. **Thứ tự mạch 1.** Bài toán (`L06-1-05`) đứng trước xe đua (`L06-1-06`) theo `order_check.py` (`bai-toan` → `vi-du` → `ung-dung`); A07 của dàn ý tách thành `L06-1-05` (bài toán) và `L06-1-07` (bảng $V$ không chọn được hành động); "Vấn đề trung tâm" (A05) chuyển xuống cuối mạch 1 (`L06-1-11`), sau khi hai nhu cầu đã có ví dụ.
3. **Bỏ trang "Khung chung" (A10).** Khung nằm trên các trang tiên quyết, nội dung, tổng kết; khung cập nhật $Q\leftarrow Q+\alpha[Y-Q]$ lên mặt trang ở chỗ nó được dùng (mục 1.4).
4. **Câu hỏi và lời giải của mạch 1 thành hai trang** (`L06-1-08`, `L06-1-09`), để lời giải có hình `greedy-stuck-deck.svg` 760 px.
5. **Kết luận Mệnh đề 06.7 theo ghi chú.** Dàn ý thêm vế "dấu bằng khi và chỉ khi"; ghi chú không có vế đó trong mệnh đề. Vế này nằm ở Nhận xét 06.8, trên `L06-2-09` (`L06-2-07`).
6. **Câu hỏi mạch 3 đổi.** Dàn ý hỏi giá trị mới ở chuyển đầu lượt 2; câu đó là thế số một bước giống `L06-3-02`. Câu mới hỏi chuyển $t=1$ của lượt 2, nơi hành động kế tiếp là bước thăm dò, với bốn phương án từ bốn mục tiêu (Sarsa, cực đại, kỳ vọng, Monte Carlo) (`L06-3-11`). Chạy tay Sarsa (`L06-3-05`) vì thế chỉ in lượt 1; lượt 2 nằm ở `L06-4-07`.
7. **Câu hỏi mạch 4 đổi.** Dàn ý hỏi "bảng Q-learning hội tụ về đâu với $\varepsilon=\tfrac23$"; kết luận này đã in ở `L06-4-09` và là câu (c) của bài tổng hợp, trái NT33. Câu mới hỏi mục tiêu nào đổi khi hành vi đổi hành động kế tiếp (`L06-4-13`).
8. **Tách trang để giữ trần mật độ.** B10 → `L06-2-10` (ý tưởng) + `L06-2-11` (quy tắc cập nhật); B12 → `L06-2-13` + `L06-2-14` (chạy tay hai lượt); B14 → `L06-2-16` (định nghĩa GLIE) + `L06-2-17` (ba lịch); D02 → `L06-4-02` (định nghĩa) + `L06-4-03` (ví dụ và phi ví dụ); D14 → `L06-4-16` + `L06-4-17` (lời giải bài tổng hợp).
9. **Nguồn Định lý 06.18 theo tiêu đề của ghi chú** (Singh, Jaakkola, Littman và Szepesvári 2000; Szepesvári 2010, tr. 67), không theo dòng nguồn của dàn ý (`L06-3-08`).
10. **Thuật ngữ "học theo chính sách"** theo ghi chú; dàn ý viết "học cùng chính sách" (`L06-4-00`, `L06-4-02`, `L06-5-00`).
11. **Bài tập cuối mạch 3.** Dàn ý đặt Bài tập 06.4 của ghi chú; theo bản đánh số mới của `exercises.md` (điều phối viên chấp nhận), 06.4 và 06.5 xếp vào mạch 4 vì câu (b), (c) cần Q-learning. Trang `L06-3-12` dùng Bài tập 06.10 của tệp bài tập (sai số Monte Carlo là tổng các sai số TD của Sarsa), đề xuất của người viết bài tập. Ở vòng 1, Bài tập 06.2 của ghi chú ở cuối mạch 2 (B18) thay bằng Bài tập 06.7 của tệp bài tập (`L06-2-21`): đáp số của 06.2 đã in trong mạch, và luật cố định đòi bài của tệp bài tập (quyết định 4 của điều phối viên).
12. **Tổng kết.** Sơ đồ neo đủ khối của E00 chuyển từ trang tiêu đề mạch sang `L06-5-01` (NT-RL-18: trang tiêu đề mạch không có hình). Thứ tự vòng 1 (quyết định mạch 5 của điều phối viên): sơ đồ neo → ba phương pháp (E02, `L06-5-02`) → kết quả chính (E01 gộp E03, `L06-5-03`) → vấn đề trung tâm → tự kiểm tra → bài tập về nhà → tài liệu; dàn ý đặt E01 trước E02. Bảng ba phương pháp có cột `Mục tiêu | Dữ liệu dùng | Bảo đảm | Giới hạn` (cổng NT), không có cột "Quy tắc cập nhật" riêng vì dòng hiển thị chung của trang đã nêu quy tắc. Tiêu đề trang theo khuôn "Tổng kết: …".
13. **Bài tổng hợp 06.6 sửa câu hỏi.** Câu (a) "Tính $q$ của tâm $\pi_{\mathrm{ch}}$" thành "Chứng tỏ $q$ của tâm $\pi_{\mathrm{ch}}$ là một điểm dừng", câu (c) thành "Giả thiết nào của định lý hội tụ được thỏa?", để đề không hỏi lại số đã in ở `L06-3-09` và kết luận đã in ở `L06-4-09` (cổng NT, NT33). Ghi chú giữ đề gốc; đề xuất sửa Bài tập 06.6 của ghi chú cho tác giả (NT3). Hình `racing-model-deck.svg` thêm cạnh đề, nhãn "mô hình, để đối chiếu" (`L06-4-15`).
14. **Trang "Bài tập:" 06.11 mới cuối mạch 4** (`L06-4-14`), trước bài tổng hợp, theo quyết định 5 của điều phối viên: dàn ý chỉ có bài tổng hợp ở mạch 4. Số trang lên 72.
15. **Trang `L06-4-11` đổi tiêu đề** từ "Một khung mục tiêu cho ba thuật toán" thành "Ba cách đọc hàng giá trị kế tiếp", hình `expected-sarsa-weights-deck.svg` thay `three-targets-axis-deck.svg` (D10 của dàn ý; vòng 1, mạch 4).

Lệch nhỏ khác, ghi ở mục trang: `L06-2-09` bảng không hiện dần (bảng nội dung, không phải chạy tay); khóa của các trang tiêu đề mạch 2–4 sửa câu chữ (`L06-2-00`, `L06-3-00`, `L06-4-00`); `L06-4-04` dùng bảng của lượt 1 ở $t=2$; giả thiết nền của Sarsa lên `L06-3-08` thay vì `L06-3-07` (vòng 1: không chuyển lên `L06-1-02`, vì trang đó đã ở trần); `L06-1-08` hỏi khi nào lái nhanh ở Mát thay cho "cặp được thử lại khi nào" (cặp chưa từng được chọn); thời lượng mạch 3 là 24 phút, mạch 4 là 32 phút (dàn ý 26 và 30).

### 7.1 Bảng mã

| Mã dàn ý | Trang mới | Mã dàn ý | Trang mới |
|---|---|---|---|
| A01 | `L06-1-01` | C00–C12 | `L06-3-00`–`L06-3-12` (C12 đổi bài, lệch 11) |
| A02 | `L06-1-02` | D00 | `L06-4-00` |
| A03 | `L06-1-03` | D01 | `L06-4-01` |
| A04 | `L06-1-04` | D02 | `L06-4-02`, `L06-4-03` |
| A05 | `L06-1-11` | D03 | `L06-4-04` |
| A06 | `L06-1-06` | D04 | `L06-4-05` |
| A07 | `L06-1-05`, `L06-1-07` | D05 | `L06-4-06` |
| A08 | `L06-1-08`, `L06-1-09` | D06 | `L06-4-07` |
| A09 | `L06-1-10` | D07 | `L06-4-08` |
| A10 | bỏ | D08 | `L06-4-09` |
| B00–B09 | `L06-2-00`–`L06-2-09` | D09 | `L06-4-10` |
| B10 | `L06-2-10`, `L06-2-11` | D10 | `L06-4-11` (đổi tiêu đề, lệch 15) |
| B11 | `L06-2-12` | D11 | `L06-4-12` |
| B12 | `L06-2-13`, `L06-2-14` | D12 | `L06-4-13` (câu hỏi mới, lệch 7) |
| B13 | `L06-2-15` | D13 | `L06-4-15` (câu (a), (c) sửa, lệch 13) |
| B14 | `L06-2-16`, `L06-2-17` | D14 | `L06-4-16`, `L06-4-17` |
| B15 | `L06-2-18` | (mới) | `L06-4-14` (Bài tập 06.11, lệch 14) |
| B16 | `L06-2-19` | E00 | `L06-5-00`, `L06-5-01` |
| B17 | `L06-2-20` | E02 | `L06-5-02` (lệch 12) |
| B18 | `L06-2-21` (Bài tập 06.7, lệch 11) | E01, E03 | `L06-5-03` (lệch 12) |
| | | E04–E07 | `L06-5-04`–`L06-5-07` |

## 8. Điểm chưa chắc

1. **Trang tiêu đề mạch 2–4 không có bản thu nhỏ sơ đồ neo.** Dàn ý (mục 2) đặt `anchor-chain-l2.svg`…`-l4.svg` trên các trang này; NT-RL-18 cấm hình trên trang tiêu đề mạch. Storyboard theo NT-RL-18; ba tệp đã vẽ không dùng. Vòng 1: đề xuất đặt bản thu nhỏ lên trang tiêu đề mạch bị bác (quyết định của điều phối viên).
2. **Số đếm đo trên storyboard, chưa đo trên deck.** Trung vị đo 35; năm trang ở 40, năm trang ở 39 và `L06-4-09` ở 50 (mục 4). Nhãn hình chưa vẽ chưa được đo; người dựng đo bằng `deck_lint.py` sau khi vẽ và chuyển câu sang ghi chú diễn giả nếu số đo vượt trần.
3. **TB11 theo chữ của luật ("≤ 4 ký hiệu nội dòng mỗi trang").** Đếm mọi `$…$` nội dòng ngoài hình và ô bảng, các trang sau vượt 4: `L06-1-02` 5, `L06-1-07` 5, `L06-2-06` 7, `L06-2-07` 10, `L06-2-08` 7, `L06-2-12` 7 (chú thích listing), `L06-2-16` 5, `L06-2-20` 9, `L06-3-08` 5, `L06-3-11` 8, `L06-3-12` 10, `L06-4-15` 6. Phần lớn là phân số của ví dụ chạy và ký hiệu đã có. Hai cách (cổng NT, mức nhẹ): điều phối viên ghi cách đọc "ký hiệu mới" vào `review-log.md`, hoặc người dựng đưa các phân số vào ô bảng hay dòng hiển thị khi dựng; storyboard chưa đổi để giữ trung vị 35.
4. **Tên Sutton và Barto trên mặt trang `L06-2-18`**, theo quyết định KN của dàn ý ("chưa có định lý" cần chủ thể); NT-RL-15 muốn nguồn ở ghi chú diễn giả. Vòng 1 thay "câu hỏi mở" bằng "chưa có định lý hội tụ" (cổng NT), giữ nguồn.
5. **Phương án nhiễu của câu hỏi mạch 2** một phần là lỗi tính (bỏ $\gamma$, đọc nhầm hàng), không phải hiểu nhầm có nguồn (NT33). Vòng 1: lời giải trên mặt trang của cả bốn câu hỏi loại từng phương án nhiễu (`L06-1-09`, `L06-2-20`, `L06-3-11`, `L06-4-13`).
6. **`L06-4-10` và `L06-4-17`.** Vòng 1 bỏ hàng "hành vi khi học" khỏi `L06-4-10` để câu (d) của bài tổng hợp không lộ (quyết định 6 của điều phối viên); hình rủi ro chỉ in xác suất lái nhanh và giá trị khi tắt thăm dò. Còn lại: hai giá trị khi tắt thăm dò, $2$ và $\tfrac72$, đã in từ mạch 1, nên không coi là lộ.
7. **Trang định lý không có câu nối** (`L06-2-18`, `L06-3-08`, `L06-4-09`), theo khuôn deck 05; mối nối ở dòng "Liên kết" và ghi chú diễn giả.
8. **`L06-4-07` có tám bước hiện dần** (bảy hàng và hai bảng kết quả $2\times2$ cạnh nhau); nếu tràn ở 1280×720, đặt hai bảng kết quả ở bên phải bảng vết, cột năm của bảng vết rút còn giá trị mới.
9. **`L06-3-12` dùng bài chứng minh** (06.10) thay bài tính; bài tính lượt 1 trong gợi ý cho đường vào cụ thể.
10. **Đề xuất sửa ghi chú cho tác giả (NT3).** Bài tập 06.6 của ghi chú, câu (a) và (c), theo đề đã sửa trên `L06-4-15` (mục 7, lệch 13). Ghi chú chưa đổi; deck theo đề đã sửa vì đề gốc hỏi lại số và kết luận đã in.
11. **`L06-4-14` dùng tên hai listing** (SARSA, Q-LEARNING) thay hai đoạn mô tả từng bước của Bài tập 06.11; nếu người dựng thấy cần, đặt hai listing thu nhỏ ở ghi chú diễn giả, không trên mặt trang (trần 80, đo 77).

## 9. Khung khái niệm (NT-RL-19)

| Khái niệm | Tầng | Trang | Ví dụ | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Nguồn liên hệ thực tế |
|---|---|---|---|---|---|---|
| Bảng giá trị hành động $Q$ | cốt lõi, tầng gọn | `L06-2-01`–`L06-2-02` | bảng $2\times2$ sau lượt 1, hàng Mát $(0;\tfrac74)$, chọn nhanh ở Mát | bảng $V$ cạnh bảng $Q$ trên `L06-2-02`: "chỉ có một số mỗi trạng thái, nên không phân biệt hai hành động" | tham lam theo $q_\pi$ không đọc $p$ (Nhận xét 06.3) | Lunar Lander rời rạc hóa, 8 748 cặp (notebook) |
| Thăm dò và khai thác | cầu nối, tầng gọn | `L06-2-03` | khai thác: chậm, ô bằng 1; thăm dò: nhanh, ô 0 được sửa | "chọn đều giữa hai ô bằng nhau vẫn là khai thác" (không thử hành động có ước lượng thấp hơn) | chỗ kẹt của `L06-1-09` | — |
| Chính sách ε-tham lam, lớp ε-mềm | cốt lõi, tầng đầy đủ | `L06-2-04`–`L06-2-09` | $\varepsilon=\tfrac12$: $(\tfrac14;\tfrac34)$; đồng hạng $(\tfrac12;\tfrac12)$ | `L06-2-05`: chính sách luôn nhanh (lái chậm $0<\tfrac14$, dưới sàn $\varepsilon/m$); `L06-2-06`: $\pi_1$ không ε-mềm; $(0{,}4;0{,}6)$ ε-mềm nhưng không ε-tham lam (trên hình) | tham lam ($\varepsilon=0$) và $\pi_{\mathrm{deu}}$ ($\varepsilon=1$) là trường hợp riêng; ε-tham lam ⊂ ε-mềm | DQN chọn hành động ε-tham lam (Mnih và cộng sự 2015) |
| GLIE, Robbins–Monro theo cặp | cốt lõi, tầng gọn | `L06-2-16`–`L06-2-17`, `L06-3-07` | $\varepsilon_n(s)=1/n$; $\alpha=1/N(s,a)$ | $\varepsilon$ cố định (không tham lam trong giới hạn); $\varepsilon_n=1/n^2$ (thăm dò hữu hạn); $\alpha=\tfrac12$ hằng ($\sum\alpha^2=\infty$); $1/(t+1)$ theo bước chung, cặp ở $t=2^n$ ($\sum\alpha<\infty$) | điều kiện bước học của Bài 05 đặt cho từng cặp | — |
| Mục tiêu Sarsa | cốt lõi, theo bước thuật toán (NT-RL-14) | `L06-3-02`–`L06-3-06` | $Y_0=2+\tfrac12\cdot0=2$ trên lượt 1 | $G_t$ (chờ hết lượt); cực đại hàng (không đọc hành động kế tiếp) | mục tiêu TD(0) đặt trên cặp; bản lấy mẫu của Sarsa kỳ vọng | bay lượn theo cột khí nóng, Sarsa một bước (Reddy và cộng sự 2016); bộ nhớ DRAM (Ipek và cộng sự 2008) |
| Chính sách hành vi, chính sách đích | cốt lõi, tầng gọn | `L06-4-02`–`L06-4-03` | Sarsa: $b=\pi=\pi_\varepsilon$; Monte Carlo của Bài 05: $b=\pi=\pi_{\mathrm{deu}}$; học khác chính sách: Q-learning (`L06-4-04`) | trung bình lợi tức của các lượt chọn đều không đánh giá $\pi_1$: kỳ vọng $\tfrac{24}{17}\ne\tfrac72$ (dữ liệu do chính sách khác sinh ra) | học theo chính sách là trường hợp $b=\pi$ | DQN: hành vi ε-tham lam, mục tiêu Q-learning (Mnih và cộng sự 2015) |
| Mục tiêu Q-learning | cốt lõi, theo bước thuật toán (NT-RL-14) | `L06-4-04`–`L06-4-08` | $Y_2=2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$ | mục tiêu Sarsa ở cùng chuyển, $2$ (đọc hành động thăm dò) | Sarsa kỳ vọng với $\pi$ tham lam (Nhận xét 06.26) | Lunar Lander, bài thực hành |

## Hình cần vẽ

Chung cho mọi hình: SVG trong `img/lec-06/`, `role="img"` và `aria-label` tả điều hình khẳng định; viewBox rộng 1100 (hình ở cột phải: viewBox theo tỉ lệ cột, chữ trên trang ≥ 15 px); chữ ≥ 22 đơn vị; nhãn gắn trên phần tử, ≤ 5 âm tiết; số viết đúng như mặt trang; màu đại lượng theo `\tA`…`\tD` của deck (phần thưởng `term-a`, chiết khấu `term-b`, mục tiêu `term-c`, giá trị `term-d`), không dùng màu một mình: phần được tô còn có viền đậm, gạch hay nét đứt. Phần đổi so với hình trước của cùng mạch được tô.

**H1. Sơ đồ neo của tổng kết** (`L06-5-01`, vẽ mới; mô tả sửa ở vòng 1): `anchor-chain-summary-base.svg` và ba lớp `anchor-chain-summary-l1.svg`, `-l2.svg`, `-l3.svg`, xếp chồng trong `figure.trace-stack` theo khuôn `img/lec-05/anchor-chain-summary*.svg`, cùng viewBox, mỗi lớp trong suốt ngoài phần của nó; rộng 900 px.
- Nền: khối "bài toán" có một hàng giá trị hai ô "chậm", "nhanh", nhãn "chưa biết"; ba khối "Monte Carlo", "Sarsa", "Q-learning" theo thứ tự của `anchor-chain-slide.svg`; cạnh Monte Carlo → Sarsa nhãn "chờ hết lượt"; cạnh Sarsa → Q-learning nhãn "phụ thuộc thăm dò"; chân hình "dữ liệu riêng từng cặp".
- Lớp 1, dưới khối Monte Carlo: ba dòng "ε cố định", "bảng ổn định", "ε-mềm tốt nhất".
- Lớp 2, dưới khối Sarsa: "thêm GLIE"; một thanh chung dưới hai khối Sarsa và Q-learning, hai dòng "giả thiết nền", "Robbins–Monro theo cặp", mũi tên tới "$q_*$".
- Lớp 3, dưới khối Q-learning: "thêm độ phủ"; trong khối, ô cực đại khoanh, ô hành vi chọn nét đứt, nhãn "hành vi thu không hơn".
- Tô: lớp đang hiện. Điều kiện chung đặt một lần trên thanh chung; nhãn giới hạn chỉ ở cạnh, không lặp ở khối.
- Thay: câu nối "Mỗi khối mở bằng giới hạn của khối trước" và hai hàng "bảo đảm/giới hạn" lặp ở mỗi khối của bản trước.

**H2. Nhánh đã quan sát** (`L06-1-05`, mới, `observed-branch.svg`, 760 px).
- Phần tử: nút Mát; hai nhánh "chậm" và "nhanh".
- Nhãn và số: nhánh "chậm" nét liền đậm, nhãn "đã chọn", tới ô "$+1$, Mát"; nhánh "nhanh" nét đứt mờ, tới ô trống "?", nhãn "chưa có dữ liệu".
- Tô: nhánh đã chọn.
- Thay: câu "mỗi chuyển chỉ cho kết quả của hành động đã chọn".

**H3. Bảng $V$ cần $p$** (`L06-1-07`, vẽ lại thành `v-needs-p-slide.svg`, 760 px).
- Phần tử: cây một bước từ Mát, đủ hai nhánh.
- Nhãn và số: "chậm, +1" tới lá Mát $\tfrac{93}{128}$; "nhanh, +2" tách hai lá Mát $\tfrac{93}{128}$ và Nóng $-\tfrac{117}{16}$; hai cạnh của nhánh nhanh ghi "?".
- Tô: hai dấu "?" (xác suất tác tử không có).
- Thay: câu tả hai xác suất bị che; khớp hai dấu hỏi trong dòng $Q_V$ của trang.

**H4. Sơ đồ neo của bài** (`L06-1-04`, sửa nhãn, tệp `anchor-chain-slide.svg`, 820 px).
- Đổi duy nhất: ô nét đứt thứ ba "học giá trị thăm dò" thành "phụ thuộc thăm dò", cho khớp cạnh Sarsa → Q-learning của H1. Năm khối, thẻ vai trò, nhãn "mạch 1"–"mạch 5" giữ nguyên.

**H5. Sơ đồ cập nhật của Monte Carlo cho $v_\pi$** (`L06-2-21`, mới, `mc-backup-v.svg`, 400 px, cột phải).
- Phần tử: vòng tròn rỗng trên cùng, nhãn "nút gốc"; dưới là chuỗi chấm đặc và vòng tròn rỗng xen kẽ, bốn tầng; ô vuông cuối, nhãn "kết thúc"; chú giải "○ trạng thái", "● cặp".
- Tô: không; hình là quy ước của đề, không phải lời giải.
- Thay: đoạn quy ước sơ đồ của đề Bài tập 06.7 (vòng tròn rỗng là trạng thái, chấm đặc là cặp).

**H6. Thanh xác suất ε-tham lam** (`L06-2-05`, vẽ lại thành `eps-greedy-bars-slide.svg`, 820 px).
- Phần tử: ba khung "sau lượt 1", "đồng hạng", "luôn nhanh"; mỗi khung hai thanh "chậm", "nhanh"; mỗi thanh chia hai phần "chọn đều" và "khai thác" bằng nền và kiểu gạch; vạch sàn $\tfrac14$.
- Số: khung trái chậm $\tfrac14$, nhanh $\tfrac14+\tfrac12$; khung giữa mỗi thanh $\tfrac14+\tfrac14$; khung phải chậm $0$, nhanh $1$.
- Tô: khoảng thiếu từ $0$ tới vạch $\tfrac14$ ở khung phải, khoanh.
- Thay: câu nối nêu ba trường hợp và phần lời của ví dụ.

**H7. Ba tập lồng nhau** (`L06-2-06`, vẽ lại thành `eps-soft-sets-slide.svg`, 760 px).
- Phần tử: nhãn chung "ở Mát, $\varepsilon=\tfrac12$"; ba tập lồng nhau "mọi chính sách" ⊃ "ε-mềm" ⊃ "ε-tham lam".
- Số: điểm $(\tfrac14;\tfrac34)$, $(\tfrac12;\tfrac12)$, $(\tfrac34;\tfrac14)$ trong tập ε-tham lam; $(0{,}4;0{,}6)$ chỉ trong ε-mềm; $(0;1)$ ngoài ε-mềm.
- Tô: điểm $(0{,}4;0{,}6)$ (ε-mềm nhưng không ε-tham lam).
- Thay: câu nối và câu tả quan hệ hai lớp ngoài câu "Mọi chính sách ε-tham lam là ε-mềm."

**H8. Vòng lặp điều khiển Monte Carlo có dữ liệu** (`L06-2-10`, vẽ lại thành `gpi-mc-slide.svg`, 820 px).
- Phần tử: hai nút "chính sách" và "bảng $Q$"; ba mũi tên "sinh lượt", "đánh giá", "cải thiện".
- Số: mũi tên "sinh lượt" mang dãy phần thưởng $2,1,2,-10$ của lượt 1; mũi tên "đánh giá" ghi "lần ghé đầu"; nút bảng có hàng Mát $(0;\tfrac74)$; mũi tên "cải thiện" ghi ở Mát $(\tfrac12;\tfrac12)\to(\tfrac14;\tfrac34)$.
- Tô: ô (Mát, nhanh) vừa đổi và phân phối mới.
- Thay: câu cũ "với hai thay đổi trên hình" và phần lời tả dữ liệu đi qua vòng lặp.

**H9. Thời điểm cập nhật** (`L06-3-01`, vẽ lại thành `update-times-ctrl-slide.svg`, 760 px).
- Phần tử: trục thời gian bốn chuyển của lượt 1; hàng "Monte Carlo", hàng "Sarsa"; dòng dưới cho chính sách luôn chậm.
- Số: phần thưởng $2,1,2,-10$; hàng Monte Carlo ba ô cập nhật sau chuyển thứ tư, ghi ba cặp; lần thứ hai của (Mát, nhanh) nối nét mảnh về lần đầu, nhãn "đã ghé"; hàng Sarsa bốn ô, mỗi ô ngay dưới một chuyển, hai lần (Mát, nhanh) cùng kiểu viền; dòng dưới vòng Mát → Mát, "chậm", thưởng $1$, "lặp mãi", ghi $1+\tfrac12+\tfrac14+\cdots=2$.
- Tô: khoảng chờ của hàng Monte Carlo.
- Thay: câu tả thời điểm và số lần cập nhật mỗi cặp.

**H10. Sơ đồ cập nhật Sarsa** (`L06-3-02`, vẽ lại thành `sarsa-backup-slide.svg`, 760 px).
- Phần tử: hàng trên bộ năm Mát → nhanh → $2$ → Nóng → chậm, trên mỗi phần tử một chữ S, A, R, S, A và tên "state", "action", "reward", "state", "action"; hàng dưới bảng $Q$ hai hàng Mát, Nóng, hai cột chậm, nhanh, toàn $0$.
- Nhãn và số: ô (Nóng, chậm) khoanh, nhãn "ô được đọc", nối vào số hạng $0$ của $2+\tfrac12\cdot0=2$; mũi tên từ mục tiêu $2$ về ô (Mát, nhanh), nhãn "ô được sửa", ghi $0\to1$; nhãn "chiết khấu" dưới $\tfrac12$ của mục tiêu, "bước học" dưới $\tfrac12$ của $0+\tfrac12(2-0)=1$.
- Tô: ô được đọc và ô được sửa, hai kiểu viền khác nhau.
- Thay: câu tả ô nào được đọc, ô nào được sửa, và dòng tên đầy đủ của Sarsa.

**H11. Ba trường hợp ở cuối bước Sarsa** (`L06-3-06`, mới, `sarsa-end-cases-deck.svg`, 760 px).
- Phần tử: trục thời gian của lượt 1 như H9; ba nhánh "lượt tiếp tục", "bị cắt", "quá nhiệt"; hai dấu cắt trên trục.
- Nhãn và số: "lượt tiếp tục" ở $t=1$: "chọn", "đọc", "thực hiện"; "bị cắt" ở $L=3$, xe ở Nóng: mục tiêu vẫn đọc ô (Nóng, nhanh), rồi "dừng"; "quá nhiệt" ở $t=3$: mục tiêu $-10$, "không chọn".
- Tô: hành động chỉ dùng để tính mục tiêu ở điểm cắt (nét đứt), tách khỏi hành động được thực hiện (nét liền).
- Thay: danh sách cũ ba trường hợp cài đặt.

**H12. Hiệu hai giá trị ở Mát theo $\varepsilon$** (`L06-3-09`, vẽ lại thành `eps-threshold-slide.svg`, 760 px).
- Phần tử: tiêu đề hình "điểm dừng, giá trị đúng"; trục $\varepsilon$ từ $0$ tới $1$; đường hiệu $q(\mathrm M,\mathrm{nh})-q(\mathrm M,\mathrm{ch})$; vùng trên trục "ưu tiên nhanh", vùng dưới "ưu tiên chậm".
- Số: $\tfrac34$ ở $0$; $\tfrac4{67}$ ở $\tfrac12$, nhãn "nhanh"; $0$ ở $\tfrac6{11}$, nhãn "đồng hạng"; $-\tfrac3{17}$ ở $\tfrac23$, nhãn "chậm"; $-\tfrac{10}{17}$ ở $1$; cạnh điểm $\tfrac23$ ghi $\tfrac{30}{17}-\tfrac{33}{17}=-\tfrac3{17}$ và nhánh nhỏ Mát → Nóng → Quá nhiệt, cạnh cuối "nhanh", $\tfrac13$, $-10$.
- Tô: điểm $\varepsilon=\tfrac23$ và nhánh Quá nhiệt.
- Thay: câu nối mức thăm dò với nguy cơ Quá nhiệt; tiêu đề hình chặn cách đọc số là giá trị học sau hai lượt.

**H13. Hai cách đọc hàng Nóng** (`L06-4-04`, mới, `two-reads-deck-base.svg`, `-l1.svg`, `-l2.svg` xếp `figure.trace-stack`, bản gộp `two-reads-deck.svg`, 760 px).
- Phần tử: trái Mát → "nhanh", $+2$ → Nóng; giữa một hàng bảng Nóng, ô "chậm $\tfrac34$", ô "nhanh $0$"; phải hai kết quả song song.
- Nhãn và số: trên hàng, mũi tên nét đứt "hành vi chọn nhanh" vào ô $0$; dưới hàng, mũi tên nét liền "đích chọn chậm" vào ô $\tfrac34$; "Sarsa" $Y=2+\tfrac12\cdot0=2$; "Q-learning" $Y=2+\tfrac12\cdot\tfrac34=\tfrac{19}8$.
- Hiện dần: xe tới Nóng → Sarsa đọc → Q-learning đọc.
- Tô: ô mà mỗi thuật toán đọc.
- Thay: câu tả khác biệt duy nhất giữa hai mục tiêu và dòng cập nhật (chuyển sang `L06-4-05`).

**H14. Rủi ro của hành vi khi học** (`L06-4-10`, mới, `behavior-risk-deck.svg`, 820 px).
- Phần tử: hai cột "Sarsa" và "Q-learning"; mỗi cột một sơ đồ Mát → Nóng → Quá nhiệt; dưới mỗi cột ô "tắt thăm dò".
- Số: xác suất lái nhanh ở Mát của hành vi $\tfrac13$ (tâm chậm) và $\tfrac23$ (tâm nhanh); nhánh chung Nóng → Quá nhiệt, nhãn "nhanh", $\tfrac13$, $-10$; ô "tắt thăm dò" ghi $2$ và $\tfrac72$.
- Tô: cạnh Mát → Nóng của lái nhanh (đậm) và nhánh Quá nhiệt (đỏ, có gạch).
- Thay: câu "vì hành vi của nó là ε-mềm tốt nhất" và hàng "tắt thăm dò" của bảng cũ. Không in giá trị của hành vi khi học (câu (d) của bài tổng hợp).

**H15. Trọng số của Sarsa kỳ vọng** (`L06-4-11`, mới, `expected-sarsa-weights-deck.svg`, 640 px; thay `three-targets-axis-deck.svg`).
- Phần tử: hàng Nóng hai ô "chậm $\tfrac34$", "nhanh $0$", nhãn "giá trị"; ngay trên, hai xác suất $\tfrac34$, $\tfrac14$, nhãn "xác suất"; hai đường nối mỗi xác suất với ô được nhân.
- Tô: hai đường nối.
- Thay: trục số bảy giá trị của bản cũ; khớp dòng hiển thị $\tfrac{73}{32}$ của trang.

**H16. Mô hình xe đua để đối chiếu** (`L06-4-15`, vẽ lại thu gọn từ hình xe đua của Bài 02, `racing-model-deck.svg`, 520 px, cột phải).
- Phần tử: ba nút Mát, Nóng, Quá nhiệt; nhãn chung "mô hình, để đối chiếu".
- Số: Mát, "chậm" $+1$ về Mát; Mát, "nhanh" $+2$, xác suất $\tfrac12$ về Mát, $\tfrac12$ sang Nóng; Nóng, "chậm" $+1$, xác suất $\tfrac12$ về Mát, $\tfrac12$ ở Nóng; Nóng, "nhanh" $-10$ vào Quá nhiệt.
- Tô: không; nhãn chung tách việc kiểm bằng mô hình khỏi việc học từ mẫu.
- Thay: đoạn mô tả mô hình trong đề Bài tập 06.6.

## Xử lý vòng 1

Nguồn: quyết định của điều phối viên (`scratchpad/lec06/xu-ly-sb-v1.md`), cổng NT (`ra-sb/cong-nt.md`), sáu bản chấm vòng 1 (`nhan-xet-codex-storyboard-{toan-bai,mach1..mach5}-2026-12-30-vong1.md`).

| Mục | Trang | Đã làm |
|---|---|---|
| Mật độ (chặn bàn giao; quyết định 3) | mọi trang | đo bằng `dem_mat_do.py` sau mỗi mạch; hình thay chữ (H2–H16), lời giảng sang ghi chú diễn giả; trung vị 35, không trang nào vượt trần; dòng "Số đếm" ghi số đo |
| Bài tập trên mặt trang (quyết định 4) | `L06-2-21`, `L06-4-14` | 06.2 của ghi chú thay bằng 06.7 của `exercises.md`; trang mới 06.11 trước bài tổng hợp; đề (a), (b) chép đúng 333a5e2; 72 trang |
| Bảng phương pháp có "Bảo đảm", "Giới hạn" (quyết định 5) | `L06-5-02` | cột `Mục tiêu \| Dữ liệu dùng \| Bảo đảm \| Giới hạn` |
| "không ít hơn" (quyết định 6) | `L06-4-00`, `L06-4-10`, `L06-5-01`, `L06-5-02`, mục 2, câu chuyện mạch 4 | quan hệ không chặt; thêm dòng $\varepsilon=\tfrac12$ hai thuật toán cùng chọn nhanh |
| Lộ lời giải (quyết định 7) | `L06-2-14`, `L06-2-20`, `L06-4-10`, `L06-4-13`, `L06-4-15` | bỏ hành động tham lam sau lượt 2; bỏ hàng "hành vi khi học"; câu hỏi mạch 4 không in dữ liệu trả lời; câu (a), (c) bài tổng hợp sửa (lệch 13) |
| Lời giải từng phương án nhiễu | `L06-1-09`, `L06-2-20`, `L06-3-11`, `L06-4-13` | mỗi phương án sai một dòng lý do |
| Thăm dò và khai thác có phi ví dụ | `L06-2-03`, mục 9 | bảng hai hàng; câu "Chọn đều giữa hai ô bằng nhau vẫn là khai thác." |
| Phi ví dụ đủ ba điều | `L06-2-02`, `L06-2-05`, `L06-2-06`, `L06-4-03` | phi ví dụ thành câu có thuộc tính bị vi phạm |
| Trường hợp riêng có chủ thể | `L06-2-05` | chuyển từ `L06-2-06`, chủ thể là chính sách ε-tham lam |
| Ký hiệu trước khi dùng | `L06-1-05`, `L06-2-04`, `L06-2-16`, `L06-4-15` | "bảng số theo cặp $\tD Q$"; bỏ $a^\star$, chú giải "phần khai thác, chia đều trên tập tham lam"; $\mathcal G$ là tập tham lam; nhắc nghĩa "tâm" |
| Thứ tự vector | `L06-1-06`, `L06-2-02`, `L06-2-13`, mục 1.8 | bảng $2\times2$ trên mặt trang; "(Mát; Nóng)" ở lần đầu |
| Mục tiêu 1 mất năng lực | `L06-1-03`, mục 1.3 | giữ "giải thích vì sao" và "kiểm lớp ε-mềm"; bảng mục tiêu → trang → bài tập cập nhật |
| Khác Monte Carlo Bài 05 | `L06-2-10` | hai câu đủ chủ vị; H8 có dữ liệu |
| Điều kiện của ghi chú | `L06-2-15`, `L06-2-17`, `L06-3-10`, `L06-4-12` | bỏ "lượt dài trung bình $4/\varepsilon$" (chỉ đúng với tâm $\pi_1$); giả thiết của Ví dụ 06.9 lên `L06-2-17`; "chưa có định lý" thay "câu hỏi mở" |
| Tiêu đề tổng kết; thứ tự mạch 5 | `L06-5-01`–`L06-5-06` | "Tổng kết: …", "Bài tập về nhà"; thứ tự sơ đồ neo → ba phương pháp → kết quả → vấn đề trung tâm → tự kiểm tra → bài tập → tài liệu (lệch 12) |
| Câu đủ chủ vị | `L06-1-11`, `L06-2-09`, `L06-2-15`, `L06-2-19`, `L06-3-04`, `L06-3-08`, `L06-4-06`, `L06-4-08`, `L06-5-04` | viết lại câu cụt, câu nhãn–cụm |
| Listing | `L06-2-12` | $\mathcal V$ thay "V"; ngân sách $L$ ở "Đầu vào:" |
| Ba mục tiêu trên cùng bảng | `L06-4-11` | đổi tiêu đề "Ba cách đọc hàng giá trị kế tiếp"; H15 thay trục số; dòng thay số $\tfrac{73}{32}$, $\tfrac{105}{64}$ (lệch 15) |
| Sơ đồ cập nhật, giá trị ở trạng thái kết thúc | `L06-3-02`, `L06-3-06` | H10 ô đọc/ô sửa, tên đầy đủ Sarsa; H11 ba trường hợp; câu "Ở trạng thái kết thúc, giá trị bằng $0$." |
| Hình nối thăm dò với rủi ro | `L06-3-09`, `L06-4-10` | H12, H14 |
| Tách mô hình khỏi học từ mẫu | `L06-4-15`, `L06-2-01` | H16 "mô hình, để đối chiếu"; "giá trị đúng để đối chiếu" |
| Hai cách đọc một hàng | `L06-4-04`, `L06-4-05` | H13; thay số lượt 1, $t=2$ ($\tfrac{19}8$, $\tfrac{27}{16}$) |
| Nguồn DQN trong ghi chú diễn giả | `L06-2-05` | thêm Sutton và Barto 2018, §16.5, tr. 439 |
| Mục 1.3, 1.5, 1.7–1.11, 2, 4–9 | các mục chung | cập nhật theo mặt trang mới; 72 trang; lệch 11–15 |
| TB11 theo chữ của luật | mười hai trang (mục 8, điểm 3) | chưa sửa: chờ điều phối viên chọn cách đọc hay đưa phân số vào ô bảng |
| Bác: nguồn trên mặt trang `L06-1-10` | `L06-1-10` | không làm (nguồn ở ghi chú diễn giả, NT-RL-15) |
| Bác: xác suất thay thế $\tfrac45$ | `L06-1-06`, `L06-1-07` | không làm (quyết định của điều phối viên) |
| Bác: bản thu nhỏ sơ đồ neo trên trang tiêu đề mạch | `L06-2-00`, `L06-3-00`, `L06-4-00` | không làm (NT-RL-18) |
| Bác: đổi cấu trúc lớn | mạch 4 (đổi chỗ `L06-4-09`, `L06-4-11`), toàn bài | không làm; để tác giả |
| Bác: hàng "phương sai" | `L06-3-10` | không làm: ghi chú không có khẳng định đó (NT3) |
| Bác: tiêu đề mới cho bài tập mạch 3 | `L06-3-12` | giữ tiêu đề của `exercises.md` |
| Không làm: giả thiết nền lên `L06-1-02` | `L06-3-08` | giữ trên trang định lý; `L06-1-02` ở trần |

## Xử lý vòng 2

Theo `scratchpad/lec06/xu-ly-sb-v2.md` của điều phối viên và sáu báo cáo `nhan-xet-*-storyboard-*-2026-12-30-vong2.md`. Đo bằng `ra-sb/dem_mat_do.py`: 72 trang, trung vị 35 trên 67 trang có đếm, không trang vượt trần. Chi tiết từng trang ở dòng "Vòng 2:" của mục "Số đếm".

| Mục | Trang | Đã làm |
|---|---|---|
| Chiến lược 1: dòng "vì" cho kết quả chính | `L06-3-08`, `L06-3-09`, `L06-5-01`, `L06-5-03`, `L06-4-10` | "Ý tưởng chứng minh." hai bước cho Định lý 06.18; lý do của điểm dừng (Nhận xét 06.19); lý do Monte Carlo với GLIE chưa có định lý; "cực đại ≥ trung bình" cho $v_{\pi'}\ge v_\pi$; lý do hành vi Sarsa thu không ít hơn |
| Chiến lược 2: mọi số có đường tính | `L06-1-06`, `L06-1-07`, `L06-2-02`, `L06-3-09`, `L06-4-07`, `L06-4-17`, `L06-2-19` | $\tfrac74$, ba giá trị $Q_V$, ô $Q$ ghi lợi tức nguồn, $\tfrac{33}{17}$ và $\tfrac{30}{17}$ từ $v$, cột Sarsa có biểu thức, $\tfrac{34}{19}$ trỏ về hàng tâm $\pi_1$, $O(Tm)$ có lý do |
| Chiến lược 3: lý do chuyển trang | 2-05→06, 2-15→16, 3-06→07, 4-10→11, 4-03→08 | tiêu đề `L06-2-06`, `L06-2-16`; dòng bước học theo cặp ở ghi chú `L06-3-06`; câu nối `L06-4-11`; lý do dữ liệu hành vi lên `L06-4-05` |
| Mạch 1 | `L06-1-02`, `L06-1-05`–`L06-1-09` | chính sách cố định rồi đổi; đường tính lợi tức và khởi tạo; lý do phải học lợi tức; phi ví dụ của bài toán ở "Đầu ra:" |
| Mạch 2 | `L06-2-08`, `L06-2-09`, `L06-2-12`, `L06-2-14`, `L06-2-16`, `L06-2-17`, `L06-2-20` | tổng $w$ bằng 1; nghĩa "tâm"; listing gọi CHỌN-ε-THAM-LAM; đảo chiều sau lượt 2; nghĩa $\pi_t(\mathcal G\mid s)$; lý do ô $1/n^2$ |
| Mạch 3 | `L06-3-01`–`L06-3-11` | con số $2$ của chính sách luôn chậm được đóng ở `L06-3-06`; nghĩa ô in đậm; lý do điểm cắt vẫn đọc ô kế tiếp; $A_{t+1}$ do chính sách chọn; hàng bước học của bài thực hành; phương án nhiễu thành bảng |
| Mạch 4 | `L06-4-02`–`L06-4-17` | nghĩa chính của học khác chính sách; lý do dữ liệu hành vi dùng được; $\alpha$ có nhãn; lý do chọn sau cập nhật; hai kiểu tô ở `L06-4-07`; độ phủ có nghĩa ở `L06-4-06`, `L06-4-09`; câu hỏi `L06-4-13` có dữ liệu |
| Mạch 5 | `L06-5-01`–`L06-5-06` | GLIE thành hàng riêng; giới hạn Q-learning có điều kiện; bước học $1/N$ của Monte Carlo; đánh đổi khi học và sau khi học; bỏ "ô lân cận"; sửa lời câu 3; cột "Mạch" |
| Toàn bài: cụm cụt, nhãn | `L06-3-12`, `L06-4-03`, `L06-4-04`, `L06-4-09`, `L06-4-11`, `L06-4-13`, `L06-4-00` | "Ví dụ.", "Ý tưởng chứng minh." có dấu chấm; câu đủ chủ vị; tên listing thay số hiệu khối; khóa mạch 4 có "tại điểm dừng" |
| Tên hình thật | mục trang, mục 5, "Hình cần vẽ" | bảy hình `*-slide.svg`; H13 thành `figure.trace-stack` ba lớp và bản gộp |
| Lượt mật độ | 19 trang | chuyển câu sang ghi chú diễn giả hoặc rút gọn để trung vị về 35 |
| Chưa làm: hình đã vẽ | `L06-1-04`, `L06-1-10`, `L06-2-05`, `L06-3-06`, `L06-4-10`, `L06-5-01` | hình nhỏ trong khối sơ đồ neo; hình tàu lượn; khung $(0{,}4;0{,}6)$ và nhãn "trước lượt 1"; nhánh thứ tư (thay bằng dòng hiển thị); hình thu nhỏ ngưỡng; nhãn cạnh đầu, nền vàng cho ô hành vi chọn, trục thời gian nhỏ ở sơ đồ neo tổng kết |
| Chưa làm: trần | `L06-3-08`, `L06-4-09`, `L06-5-02`, `L06-5-04`, `L06-4-07` | vế "tham lam theo bảng tối ưu từ một thời điểm", "không cần GLIE", "mỗi cặp một ô riêng", "giả thiết nền" ở mục 2 của `L06-5-04`, câu "chưa là điểm dừng" ở ghi chú diễn giả |
| Để tác giả | toàn bài | số ký hiệu nội dòng (TB11) ở các trang câu hỏi và bảng; "chính sách tốt" so với "gần $\pi_*$" ở câu hỏi trung tâm; liên hệ thực tế riêng cho từng khái niệm |
| Bác | — | "lộ đáp án" do hiện dần; đổi cấu trúc mạch, thêm trang quá 72 |

## Hình cần sửa khi dựng

Các hình dưới đây đã vẽ ở `img/lec-06/`; người dựng deck sửa nhãn hoặc thêm lớp, giữ chữ nhỏ nhất 22 đơn vị, nhãn ≤ 5 âm tiết.

| Tệp | Trang | Sửa gì |
|---|---|---|
| `anchor-chain-slide.svg` | `L06-1-04` | nhãn thứ ba "phụ thuộc thăm dò" thành "học giá trị thăm dò", khớp hình của ghi chú; hai nhãn kia viết thành cụm có chủ thể: "tham lam bị kẹt", "chờ hết lượt" |
| `greedy-stuck-deck.svg` | `L06-1-09` | ba trạng thái hiện dần của hai ô Mát (chậm, nhanh): "ban đầu" 0 và 0; "sau lần 1" 1 và 0, vòng chậm đậm; "mãi về sau" 1 và 0, nhánh nhanh mờ "không thử" |
| `two-reads-deck-base.svg`, `-l1.svg`, `-l2.svg` | `L06-4-04` | thêm ô "Mát, nhanh: 1" nhãn "ô cũ"; nhãn nét liền "đích tham lam: chậm"; hai nhãn nối từ công thức "Nhắc lại:" xuống hình: "bảng thay $q_*$" (tới hàng Nóng), "mẫu thay kỳ vọng" (tới mũi tên Mát → Nóng) |
| `expected-sarsa-weights-deck.svg` | `L06-4-11` | nhãn "ε = ½, tâm chậm" cạnh cặp xác suất $(\tfrac34;\tfrac14)$ |
| `anchor-chain-summary-base.svg` | `L06-5-01` | nhãn cạnh bài toán → Monte Carlo: "cần giá trị từng cặp"; ô hành vi chọn tô nền vàng, nhãn "hành vi chọn" (bỏ nét đứt, vì nét đứt là "nhanh") |

## Xử lý vòng 3

Theo `scratchpad/lec06/xu-ly-sb-v3.md`: sửa gọn tại chỗ, không thêm trang hay khái niệm. Đo bằng `ra-sb/dem_mat_do.py`: 72 trang, trung vị 35 trên 67 trang có đếm, không trang vượt trần. Chi tiết ở dòng "Vòng 3:" của mục "Số đếm" từng trang.

| Mục | Trang | Đã làm |
|---|---|---|
| Mạch 1 | `L06-1-05`, `L06-1-07`–`L06-1-10` | luật đồng hạng trong câu hỏi; phương án C và "Đầu vào:" đủ nghĩa; lý do chuyển 1-07 → 08 ở "Kết luận:", 1-09 → 10 ở câu nối; câu cuối 1-09 dựa vào dòng hiển thị trên trang |
| Mạch 2 | `L06-2-02`, `L06-2-03`, `L06-2-11`, `L06-2-12`, `L06-2-15`, `L06-2-17`, `L06-2-18` | "sau lượt 1"; câu nêu bài toán; số hạng (2) có tác dụng; dòng 2.1 là bước cải thiện; lý do đồng hạng; lý do $\le\exp$; vế kết quả của Nhận xét 06.8. `L06-2-17` đã là bảng ba hàng |
| Mạch 3 | `L06-3-01`, `L06-3-05`, `L06-3-07`, `L06-3-08`, `L06-3-09` | chính sách đổi ở $t=1$; bước $\tfrac12$ chỉ để tính tay; "mục tiêu tối ưu" có nghĩa; lý do đổi ε; đối tượng của $q$ gọi đúng; $\tfrac14=\gamma\cdot\tfrac12$; $v$ có đường tính; câu cụt ở 3-01 |
| Mạch 4 | `L06-4-01`, `L06-4-02`, `L06-4-05`, `L06-4-07`–`L06-4-09`, `L06-4-11`, `L06-4-16` | vì sao Sarsa với GLIE chưa đủ; trường hợp $b=\pi$; nhãn của số 1; câu đọc kết quả và tô đúng ô (2, 1); câu nối dẫn bảng; "kể cả ε cố định"; lý do chuyển 4-10 → 11; đường tính hệ (b) |
| Mạch 5 | `L06-5-02`, `L06-5-03` | "mỗi cặp một ô" ở hàng Q-learning; chú giải (3) đúng cho $G_t$; "trung bình mẫu" thay $1/N$ không định nghĩa; dòng "vì" cho điểm dừng với ε cố định |
| Hình | mục "Hình cần sửa khi dựng" | `L06-1-04`, `L06-1-09`, `L06-4-04`, `L06-4-11`, `L06-5-01` |
| Bù mật độ | `L06-1-05`, `L06-1-09`, `L06-2-15`, `L06-3-05`, `L06-3-07`, `L06-3-08`, `L06-3-09`, `L06-4-08` | câu chuyển sang ghi chú diễn giả, ghi ở dòng "Vòng 3:" |
