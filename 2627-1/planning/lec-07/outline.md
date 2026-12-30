# Dàn ý Bài 07: Xấp xỉ hàm (dựng lại theo NT-RL-14, GC-RL-20, GC-RL-23, NT-RL-18–20)

Bản kế hoạch G1 của lượt dựng lại 2026-12-31 (`planning/quy-trinh-dung-bai.md` mục 3, dòng G1). Bản này thay dàn ý cũ (deck 75 trang theo quy tắc cũ; ví dụ chuỗi năm trạng thái A–E với $\gamma=1$, hai trạng thái đặc trưng 1 và 2 với $\gamma=0{,}9$, mã hóa bốn khối); bản cũ còn trong lịch sử git. `note-for-author.md` và các tệp phân tích cũ trong thư mục này là của bản cũ, không dùng làm căn cứ.

**Căn cứ.**
- Quy định: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL-1–23, NT-RL-8, NT-RL-13–20, TB1–TB33, VP-RL-3, VP-RL-11, BT-RL-1) và `tools/courses/rl-plan/luat-co-dinh.md`. Yêu cầu chung của tác giả 2026-12-26/27 (`scratchpad/brief-chung.md`): bìa không có luận điểm; dòng từ khóa mạch là kiến thức thu được; khái niệm mới theo khung GC-RL-23/NT-RL-19; trường hợp riêng gọi đúng tên "trường hợp riêng"; câu đủ nghĩa (NT-RL-20); không mã nội bộ, không nhãn huy hiệu; trần mật độ: trang có hình 40, trang so sánh hoặc tổng hợp 80, trung vị ≤ 35.
- Trình tự: `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 4, hàng 07 (bài toán 1: dự đoán với $\hat v(s,w)$; bài toán 2: điều khiển với $\hat q(s,a,w)$; thuật toán chính: mục tiêu $\overline{\mathrm{VE}}$ → Monte Carlo gradient; Sarsa bán gradient; cải tiến: TD(0) bán gradient và điểm cố định Bellman chiếu; Q-learning bán gradient và bộ ba bất ổn).
- Báo cáo phân tích nguồn G1b `scratchpad/lec07/phan-tich-nguon.md` (song song; số trang và nguồn ứng dụng đánh dấu "(G1b)" là phần vai b đã kiểm) và `scratchpad/lec07/ket-qua-tinh.txt`.
- Deck nguồn `RL-hk2-2025-2026/lecture-07.pdf` (45 trang; chỉ dùng tr. 22–41, tr. 3–20 trùng Bài 06, quyết định KN 5); Sutton và Barto (2018), tệp `/data/tqlong/qa/sources/sutton-barto-rl2020/original.pdf`, trang in = trang PDF − 22: §9.1 (tr. in 198), §9.2 (199–200), §9.3 (200–204), §9.4 (204–209; (9.14) ở tr. 207, nhận xét bài toán theo lượt ở tr. 208), §9.5 (210–222), §9.6 (222–223), §10.1 (243–246), §11.1 (258–259), §11.2 (260–263), §11.3 (264–265), §16.2 (426–429), §16.4 (432–436); Szepesvári (2010), `/data/tqlong/qa/sources/szepesvari-algorithms-rl-2010-20261119/` (tr. PDF 30–31, hội tụ TD tuyến tính, G1b mục 3; chỉ dùng để kiểm, không trích cận).
- Ghi chú và outline mới của Bài 01–06 (Bài 06: outline 2026-12-30). Số hiệu dẫn dưới đây đã kiểm bằng `grep '^::: '` trên các ghi chú đó (mục 6.3; G1b G9 kiểm độc lập bằng `check_refs.py`, cùng kết luận).

**Ranh giới với Bài 01–06 (đã chốt, không bàn lại).** Bài 07 chỉ "Nhắc lại:", không định nghĩa lại:
- lượt, thời điểm kết thúc (Định nghĩa 01.7); chính sách (Định nghĩa 01.11, 01.12); có mô hình và phi mô hình (Định nghĩa 01.15);
- lợi tức chiết khấu, truy hồi (Định nghĩa 02.9, Mệnh đề 02.10(a)); $v_\pi$, $q_\pi$ (Định nghĩa 02.14, 02.15); dự đoán và điều khiển (Nhận xét 02.17);
- phương trình Bellman cho $v_\pi$ dạng ma trận $v_\pi=r_\pi+\gamma P_\pi v_\pi$ (Định nghĩa 03.8, Mệnh đề 03.9, Định lý 03.10); chính sách tối ưu, tham lam (Định nghĩa 03.14, 03.16); Bellman tối ưu cho $q_*$ (Hệ quả 03.18); xe đua và các chính sách $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_{\mathrm{deu}}$ (Ví dụ 03.1);
- toán tử $T_\pi$ và tính co theo chuẩn cực đại (Định nghĩa 04.1, 04.2, Mệnh đề 04.3, Hệ quả 04.5); Định lý 04.18(c); $v_*=(\tfrac72;\tfrac52)$, $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ của xe đua với $\gamma=\tfrac12$;
- lần ghé, lần ghé đầu, mọi lần ghé (Định nghĩa 05.3); mục tiêu cập nhật, bước học, quy tắc cập nhật (Định nghĩa 05.7); MC-LẦN-GHÉ-ĐẦU và biến thể mọi lần ghé (Thuật toán 05.9, dòng 2.3); bước học hằng (Nhận xét 05.14); mục tiêu TD, sai số TD (Định nghĩa 05.16); TD(0) (Thuật toán 05.18); Robbins–Monro (Định lý 05.23); hai lượt của xe đua (Ví dụ 05.1), chạy tay TD(0) (Ví dụ 05.10: $(\tfrac{27}{16};-\tfrac{37}8)$ rồi $(\tfrac{93}{128};-\tfrac{117}{16})$ với $\alpha=\tfrac12$);
- ε-tham lam (Định nghĩa 06.5), GLIE (Định nghĩa 06.11), mục tiêu Sarsa (Định nghĩa 06.13), SARSA (Thuật toán 06.14), Robbins–Monro theo cặp (Định nghĩa 06.17), Định lý 06.18; chính sách hành vi $b$, chính sách đích $\pi$, học theo và khác chính sách (Định nghĩa 06.20); mục tiêu Q-learning (Định nghĩa 06.21), Q-LEARNING (Thuật toán 06.22), Định lý 06.24; tỉ số lấy mẫu quan trọng (Định nghĩa 06.27, ở Đọc thêm của Bài 06); chạy tay Sarsa và Q-learning (Ví dụ 06.11, 06.14: Sarsa $(0;\tfrac32;\tfrac34;-5)$ → $(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$; Q-learning $(0;\tfrac{27}{16};\tfrac34;-5)$ → $(\tfrac{59}{64};\tfrac{65}{32};\tfrac34;-\tfrac{15}2)$).

Bài 07 mở từ đúng giới hạn Bài 05–06 để lại: bảng $V$ hay $Q$ có một ô cho mỗi trạng thái hay cặp, nên (i) không lưu được khi không gian trạng thái lớn hay liên tục, (ii) mỗi ô chỉ học từ lần ghé của chính nó, nên trong không gian lớn đa số ô có rất ít lần ghé, (iii) cập nhật một ô không đổi giá trị của trạng thái gần nó. Notebook Lunar Lander của Bài 06: 4 784/8 748 cặp được cập nhật, trung vị 17 lần.

**Ranh giới với Bài 08 trở đi.** Bài 07 dừng ở bộ ba bất ổn; bộ ba này mở Bài 08. Mạng nơ-ron sâu, bộ nhớ phát lại, mạng mục tiêu thuộc Bài 08; Q-learning kép thuộc Bài 09; gradient chính sách thuộc Bài 10. Không có TD($\lambda$), TD $n$ bước, LSTD, gradient-TD hay TD có nhấn mạnh (emphatic TD); LSTD chỉ còn một câu ở "Cài đặt" của mạch 3 vì notebook có `lstd`.

Mọi con số dưới đây đã tính bằng phân số đúng trong `scratchpad/lec07/g1a/` (`xe_dua7.py`, `luot7.py`, `scan_x.py`, `scan_alpha.py`, `dieu_khien7.py`, `q_fp7.py`, `deu7.py`, `them7.py`, `fv7.py`, `manh7.py`; `/data/tqlong/lectures/.venv/bin/python`); `mo_phong7.py` chỉ mô phỏng số thực để kiểm. Vai số liệu (G1c) dựng lại toàn bộ ở thư mục riêng, vai độ chính xác tính lại độc lập. Điều phối viên đã tính lại và xác nhận $v_{\pi_{\mathrm{deu}}}$, $\mu$, $w_{\mathrm{MC}}$, $w_{\mathrm{TD}}$ (tin nhắn 2026-12-31).

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.1 Câu hỏi trung tâm (một ý)

**Khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào?**

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" chỉ có câu trên (TB20, NT11). Câu trả lời có điều kiện của từng mạch ở ghi chú diễn giả và ở trang "Vấn đề trung tâm" của mạch Tổng kết.
- Đoạn dẫn của ghi chú (GC16, GC-RL-1) nêu câu hỏi trên cùng bốn đối tượng chính:
  - hàm giá trị tuyến tính $\hat v(s,w)=w^\top x(s)$ với vectơ đặc trưng $x(s)\in\mathbb R^d$, $d\ll\lvert\mathcal S\rvert$, và giá trị hành động $\hat q(s,a,w)=w^\top x(s,a)$;
  - sai số giá trị $\overline{\mathrm{VE}}(w)=\sum_s\mu(s)\,[v_\pi(s)-\hat v(s,w)]^2$ với phân bố ghé theo lượt $\mu$;
  - một khung cập nhật $w\leftarrow w+\alpha\,[Y_t-\hat v(S_t,w)]\,x(S_t)$ với ba mục tiêu: lợi tức $G_t$ (Monte Carlo gradient), $R_{t+1}+\gamma\hat v(S_{t+1},w)$ (TD(0) bán gradient), và hai mục tiêu trên cặp của Sarsa và Q-learning;
  - điểm cố định TD $\mathbf A w=\mathbf c$ (điểm cố định của toán tử Bellman chiếu) và bộ ba bất ổn: xấp xỉ hàm, bootstrap, học khác chính sách.
- Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26).

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Bảng của Bài 05–06 cần một ô cho mỗi trạng thái và chỉ học ô được ghé: trên Lunar Lander, lưới 9 216 ô chỉ có 1 896 ô được ghé sau 2 000 lượt; thay bảng bằng một hàm có ít tham số, như xe đua với một tham số $w$ và "mức nóng" $x(\mathrm M)=1$, $x(\mathrm N)=2$, thì một cập nhật ở Mát đổi luôn giá trị ở Nóng.
2. Khi số tham số ít hơn số trạng thái, không làm đúng được mọi trạng thái, nên phải cân sai số theo tần suất ghé $\mu$; dưới chính sách chọn đều, $\mu=(\tfrac34;\tfrac14)$, và cực tiểu của $\overline{\mathrm{VE}}$ là $w_{\mathrm{MC}}=-\tfrac{96}{119}\approx-0{,}807$, khác $v_\pi=(\tfrac{24}{17};-\tfrac{84}{17})$ vì một đường thẳng qua gốc không đi qua được cả hai giá trị.
3. Monte Carlo gradient lấy lợi tức làm mục tiêu và đi một bước gradient ngẫu nhiên của $\overline{\mathrm{VE}}$ sau mỗi lần ghé; với bước học Robbins–Monro nó hội tụ về $w_{\mathrm{MC}}$; với đặc trưng chỉ thị nó là Monte Carlo dạng bảng của Bài 05; cái giá là chờ hết lượt.
4. TD(0) bán gradient thay lợi tức bằng $R_{t+1}+\gamma\hat v(S_{t+1},w)$ và bỏ phần đạo hàm qua mục tiêu, nên không còn là gradient của hàm nào; theo chính sách, nó hội tụ về điểm cố định $w_{\mathrm{TD}}=-\tfrac{36}{35}\approx-1{,}029$ của toán tử Bellman chiếu, với $\overline{\mathrm{VE}}$ lớn hơn cực tiểu một chút ($\tfrac{76}{75}$ lần).
5. Điều khiển thay $\hat v$ bằng $\hat q$: Sarsa bán gradient học theo chính sách ε-tham lam và có điểm dừng nhất quán $w\approx(1{,}019;-0{,}885)$ trên xe đua; Q-learning bán gradient học khác chính sách, và khi gặp đủ ba yếu tố xấp xỉ hàm, bootstrap, khác chính sách thì tham số có thể phân kỳ: trên mảnh hai trạng thái $w\to2w$ của Sutton và Barto, $w$ nhân $\tfrac98$ sau mỗi cập nhật; đó là bài toán Bài 08 phải xử lý.

### 1.3 Mục tiêu học tập

**Deck** (NT-RL-13: mở bằng "Sau bài này, sinh viên có thể:", 8 âm tiết; bản giao việc: 5–7; chọn 7; mỗi dòng ≤ 12 âm tiết; trần 80 theo NT-RL-20; "Monte Carlo" tính 4 âm tiết, "gradient" 3, "TD" 2, "Sarsa" 2, "Q-learning" 3):

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| 1 | Viết hàm giá trị tuyến tính theo đặc trưng. | 9 | 2 | 07.1; 07.7 |
| 2 | Tính sai số giá trị với phân bố ghé. | 9 | 2 | 07.2; 07.12 |
| 3 | Chạy tay Monte Carlo gradient. | 9 | 2 | 07.3; 07.11 |
| 4 | Tìm điểm cố định của TD bán gradient. | 11 | 3 | 07.4 |
| 5 | So sánh nghiệm Monte Carlo và nghiệm TD. | 11 | 3 | 07.4; 07.12 |
| 6 | Thực hiện Sarsa, Q-learning bán gradient. | 11 | 4, 5 | 07.5; 07.13, 07.14 |
| 7 | Nhận ra bộ ba bất ổn trong một thuật toán. | 10 | 5 | 07.6; 07.15 |

Tổng 70 âm tiết, cộng dòng mở 8: 78 ≤ 80. Dòng 1 là lần đầu "đặc trưng" lên mặt trang: thêm "(feature)" (VP-RL-11). Số bài tập theo mục 7.

**Ghi chú, "Mục tiêu học tập"** (GC-RL-1; mỗi mục một động từ và một đối tượng đo được, ≈ 250 từ):
1. Viết hàm giá trị tuyến tính theo vectơ đặc trưng, chỉ ra đặc trưng chỉ thị cho lại bảng tra, và tính một cập nhật lan sang trạng thái khác thế nào.
2. Tính phân bố ghé theo lượt $\mu$ từ $\eta=h+P_\pi^\top\eta$, tính $\overline{\mathrm{VE}}$ và nghiệm cực tiểu của nó cho hàm tuyến tính.
3. Viết và chạy tay Monte Carlo gradient, giải thích vì sao cập nhật là bước gradient ngẫu nhiên của $\overline{\mathrm{VE}}$ và nêu giả thiết hội tụ.
4. Viết và chạy tay TD(0) bán gradient, chỉ ra phần gradient bị bỏ, tính ma trận $\mathbf A$, vectơ $\mathbf c$ và điểm cố định TD, kiểm phương trình Bellman chiếu.
5. So sánh nghiệm Monte Carlo và điểm cố định TD theo $\overline{\mathrm{VE}}$ và theo cận (9.14) của Sutton và Barto, nêu giả thiết theo chính sách của định lý hội tụ.
6. Viết và chạy tay Sarsa và Q-learning bán gradient với đặc trưng cặp, chỉ ra lớp chính sách tham lam mà đặc trưng cho phép.
7. Nhận ra ba yếu tố của bộ ba bất ổn trong một thuật toán cho trước, tính hệ số khuếch đại trên mảnh hai trạng thái, và nói khi nào bỏ một yếu tố thì có bảo đảm.

## 2. Bố cục mạch (GC-RL-20, NT-RL-14; hai bài toán, mỗi bài toán một mạch cải tiến)

Bài 07 có hai bài toán: (1) dự đoán $v_\pi$ bằng hàm có tham số $\hat v(s,w)$; (2) điều khiển bằng hàm giá trị hành động có tham số $\hat q(s,a,w)$. Bố cục chuẩn cho bài hai bài toán (NT-RL-14): mạch 1 giới thiệu cả hai bài toán (bước 1–3); mạch 2 tính chất của bài toán 1 (bước 4) và thuật toán chính Monte Carlo gradient (bước 5–8, 10); mạch 3 cải tiến TD(0) bán gradient (bước 9, lặp nhanh 5–8, 10); mạch 4 bài toán 2 với thuật toán chính Sarsa bán gradient (bước 4–8, 10); mạch 5 cải tiến Q-learning bán gradient và bộ ba bất ổn (bước 9, 5–8, 10); mạch 6 "Tổng kết". Sáu mạch, ≤ 8 (NT-RL-15(a)). Không có mạch "Phụ lục": chứng minh dài nằm ở `## Đọc thêm: …` của ghi chú.

| Bước | Mạch | Nội dung |
|---|---|---|
| 1–3 bài toán, ví dụ, ứng dụng | 1 | bảng không đủ khi trạng thái nhiều (Lunar Lander: 9 216 ô, 1 896 được ghé); hai bài toán: dự đoán với $\hat v(s,w)$, điều khiển với $\hat q(s,a,w)$; xe đua với một tham số; mốc so sánh: bảng dạng Bài 05 trên xe đua (hai ô, đúng $v_\pi$) và hằng số $\hat v\equiv0$ ($\overline{\mathrm{VE}}=\tfrac{2196}{289}\approx7{,}60$); ứng dụng: cờ đam của Samuel (hàm chấm điểm tuyến tính), bộ điều khiển bộ nhớ DRAM (Sarsa, mã hóa ô xếp), mốc tuyến tính trên Atari trước DQN, notebook Lunar Lander và Flappy Bird |
| 4 tính chất (bài toán 1) | 2 | hàm giá trị tuyến tính theo đặc trưng; đặc trưng chỉ thị cho lại bảng; một cập nhật lan theo tích vô hướng đặc trưng; phân bố ghé theo lượt $\mu$; $\overline{\mathrm{VE}}$ và nghiệm cực tiểu $\Sigma_\mu w=z_\mu$ |
| 5 ý tưởng + một cập nhật tính tay | 2 | thay $v_\pi(S_t)$ chưa biết bằng $G_t$, đi một bước gradient ngẫu nhiên: $t=0$ lượt 1, $e=\tfrac74$, $w=\tfrac7{16}$ |
| 6 listing + chạy tay | 2 | `MC-GRADIENT`; hai lượt, mọi lần ghé (mục 8, rủi ro 1) |
| 7 cài đặt | 2 | đặc trưng của trạng thái kết thúc bằng $0$; bước học theo $\mathbb E\lVert x\rVert^2$ (quy tắc (9.19) của Sutton và Barto, notebook dùng); lượt bị cắt ngắn không cho $G_t$ đúng |
| 8 đánh giá | 2 | gradient thật của $\overline{\mathrm{VE}}$; với Robbins–Monro hội tụ về cực tiểu; chi phí $O(d)$ mỗi bước, bộ nhớ $O(d+T)$; phương sai của $G_t$; chờ hết lượt |
| 9 cải tiến 1 (bootstrap) | 3 | giới hạn: chờ hết lượt, phương sai; mục tiêu TD; bán gradient; TD(0) bán gradient, chạy tay trên cùng hai lượt; đặc trưng chỉ thị cho lại TD(0) Bài 05; điểm cố định $\mathbf Aw=\mathbf c$, toán tử Bellman chiếu; định lý hội tụ theo chính sách; cận (9.14) của Sutton và Barto, chỉ trích dẫn; so sánh với Monte Carlo trên cùng số |
| 4 tính chất (bài toán 2) | 4 | $\hat v$ không chọn được hành động khi không có mô hình; đặc trưng cặp $x(s,a)=x(s)\otimes e_a$; lớp chính sách tham lam do đặc trưng quyết định (trên xe đua chỉ $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$); đặc trưng chỉ thị cặp cho lại bảng $Q$ |
| 5–8 thuật toán chính (bài toán 2) | 4 | Sarsa bán gradient: một cập nhật, listing, chạy tay hai lượt, cài đặt, điểm dừng với $\varepsilon$ cố định, chi phí $O(d\,\lvert\mathcal A\rvert)$ mỗi chuyển |
| 9 cải tiến 2 (khác chính sách) | 5 | giới hạn: Sarsa học giá trị của hành vi ε-tham lam; Q-learning bán gradient, chạy tay trên cùng dữ liệu; điểm dừng; mảnh hai trạng thái phân kỳ; bộ ba bất ổn; vì sao xe đua với $\gamma=\tfrac12$ không phân kỳ |
| 10 bài tập | 2, 3, 4, 5 | "Câu hỏi:" sau ý chính cuối của mỗi mạch; "Bài tập: …" cuối mạch 2, 3, 4; bài tổng hợp có lời giải cuối mạch 5 |

**Vòng đủ và vòng rút gọn.**
- Monte Carlo gradient (thuật toán chính của bài toán 1) đi đủ bước 5–8: ý tưởng với một cập nhật tính tay → listing tách hàm con → chạy tay hiện dần trên hai lượt → "Cài đặt" (không mã) → hội tụ, chi phí.
- TD(0) bán gradient đi vòng rút gọn: listing chỉ tô dòng đổi so với `MC-GRADIENT` (mục tiêu, thời điểm cập nhật), chạy tay trên cùng hai lượt với cột Monte Carlo để so, rồi đánh giá đủ (điểm cố định, định lý hội tụ, cận trích dẫn), vì đây là kết quả Bài 08 và Bài 10 dẫn (mục 6.2).
- Sarsa bán gradient (thuật toán chính của bài toán 2) đi đủ bước 5–8, nhưng listing chỉ tô dòng đổi so với Thuật toán 06.14 (bảng $Q$ thành $w$, cập nhật ô thành cập nhật vectơ), vì vòng điều khiển đã có ở Bài 06.
- Q-learning bán gradient đi vòng rút gọn (dòng đổi so với listing Sarsa bán gradient), chạy tay trên cùng hai lượt với cột Sarsa; đánh giá là phần chính của mạch: điểm dừng, mảnh phân kỳ, bộ ba bất ổn.

**Sơ đồ neo** (TB2, NT-RL-14): hai hàng. Hàng "Dự đoán": "Hàm tuyến tính và sai số giá trị" → "Monte Carlo gradient" → "TD(0) bán gradient". Hàng "Điều khiển": "Sarsa bán gradient" → "Q-learning bán gradient". Mũi tên dọc từ "TD(0) bán gradient" xuống "Sarsa bán gradient" ghi "mục tiêu trên cặp". Vẽ ở trang "Nội dung"; trang tiêu đề mạch 2–5 có bản thu nhỏ, khối của mạch được tô; "Tổng kết" dùng lại sơ đồ, thêm dòng giới hạn dưới mỗi khối (TB32). Nhãn ≤ 5 âm tiết mỗi dòng, tự đủ nghĩa (NT-RL-20): "Monte Carlo gradient" (7 âm tiết) viết hai dòng "Monte Carlo" / "gradient"; không dùng chữ tắt "MC" trên mặt trang. Hình `chapter-map.svg` cũ (nhãn "Mục k") bỏ: nhãn mục là mã nội bộ.

**Khung chung** (CLAUDE.md của học phần):
- Bài toán trung tâm như 1.1.
- Đối tượng chung: MDP hữu hạn có trạng thái kết thúc (định lý), không gian lớn hay liên tục (ứng dụng); hàm động lực $p$ không được đọc; chính sách $\pi$ (dự đoán) hay hành vi $b$ (điều khiển); vectơ đặc trưng $x(s)\in\mathbb R^d$, $x(\text{kết thúc})=0$; tham số $w\in\mathbb R^d$; $\hat v(s,w)=w^\top x(s)$, $\hat q(s,a,w)=w^\top x(s,a)$; mục tiêu cập nhật $Y_t$; bước học $\alpha$ hay $\alpha_t$; phân bố ghé theo lượt $\mu$; ma trận đặc trưng $\Phi$, $D=\mathrm{diag}(\mu)$, $P_\pi$, $r_\pi$.
- Giả thiết: $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma<1$; lượt kết thúc với xác suất $1$ dưới $\pi$; đặc trưng bị chặn; cột của $\Phi$ độc lập tuyến tính trên các trạng thái có $\mu(s)>0$; bước học Robbins–Monro cho định lý hội tụ; định lý TD cần dữ liệu theo chính sách.
- Chuỗi định nghĩa → kết quả → phương pháp: bảng tra (Bài 05) → hàm tuyến tính theo đặc trưng, bảng là trường hợp riêng (đặc trưng chỉ thị) → cập nhật lan qua tích vô hướng đặc trưng → phân bố ghé theo lượt $\mu$ → $\overline{\mathrm{VE}}$, nghiệm cực tiểu $\Sigma_\mu w=z_\mu$ → gradient ngẫu nhiên với mục tiêu không chệch $G_t$: Monte Carlo gradient → mục tiêu TD (Định nghĩa 05.16) và bán gradient: TD(0) bán gradient → hướng trung bình $\mathbf c-\mathbf Aw$, điểm cố định TD, toán tử Bellman chiếu $\Pi T_\pi$ → $\mathbf A$ xác định dương khi theo chính sách: hội tụ (cận sai số trích dẫn từ Sutton và Barto (9.14)) → đặc trưng cặp, ε-tham lam theo $\hat q$: Sarsa bán gradient → mục tiêu cực đại (Định nghĩa 06.21): Q-learning bán gradient → phân bố cập nhật khác chính sách làm mất tính xác định dương: bộ ba bất ổn.
- Giới hạn: đặc trưng do người thiết kế chọn và quyết định cả sai số tốt nhất lẫn lớp chính sách tham lam; định lý chỉ cho hàm tuyến tính và dữ liệu theo chính sách; điểm cố định TD không là cực tiểu của $\overline{\mathrm{VE}}$; Sarsa và Q-learning với xấp xỉ hàm không có định lý hội tụ chung; ba yếu tố cùng lúc có thể làm $w$ phân kỳ.

**Các cặp tổng quát–riêng nói rõ trên mặt trang và trong ghi chú** (yêu cầu chung của tác giả):
- bảng tra là trường hợp riêng của hàm tuyến tính, với đặc trưng chỉ thị $x(s)=e_s$, $d=\lvert\mathcal S\rvert$ (Sutton và Barto Bài tập 9.1, tr. in 209); khi đó Monte Carlo gradient mọi lần ghé với bước học hằng là biến thể mọi lần ghé của Thuật toán 05.9 với bước học hằng (Nhận xét 05.14), và TD(0) bán gradient là TD(0) của Thuật toán 05.18: cùng $\alpha=\tfrac12$ và cùng hai lượt, kết quả trùng Ví dụ 05.10, $(\tfrac{27}{16};-\tfrac{37}8)$ rồi $(\tfrac{93}{128};-\tfrac{117}{16})$;
- gộp trạng thái là trường hợp riêng của hàm tuyến tính (đặc trưng chỉ thị của nhóm); trên xe đua, $x=(1;1)$ gộp hai trạng thái thành một nhóm;
- Sarsa bán gradient với đặc trưng chỉ thị cặp $x(s,a)=e_{(s,a)}$ là Sarsa dạng bảng của Thuật toán 06.14; Q-learning bán gradient với đặc trưng đó là Thuật toán 06.22; với $\alpha=\tfrac12$, $\varepsilon=\tfrac12$ và cùng hai lượt, kết quả trùng Bài 06;
- Monte Carlo gradient là gradient ngẫu nhiên thật của $\overline{\mathrm{VE}}$ (mục tiêu $G_t$ không chứa $w$); TD(0) bán gradient không là gradient của hàm nào (nói đúng như vậy, không phải cặp tổng quát–riêng): nó bỏ số hạng $-\gamma x(S_{t+1})$ của gradient sai số TD bình phương (Ví dụ 07.9: tại $t=1$ lượt 1, hướng bán gradient $\tfrac12$, hướng gradient đầy đủ $\tfrac38$);
- Monte Carlo gradient, TD(0) bán gradient, Sarsa và Q-learning bán gradient có cùng khung $w\leftarrow w+\alpha[Y_t-\hat v_t]\nabla\hat v_t$, chỉ khác mục tiêu $Y_t$ và đối tượng ($\hat v$ hay $\hat q$);
- học theo chính sách là trường hợp $b=\pi$ của học khác chính sách (Định nghĩa 06.20).

**Liên kết trên mỗi trang** (bài học Bài 01, giữ như Bài 05–06): mỗi trang nội dung có một câu nối ≤ 12 chữ nêu kết quả được thừa hưởng và nhu cầu mới, tính vào mật độ; storyboard ghi câu này cho từng trang. Mặt trang giữ đúng mức chắc chắn của ghi chú.

**Lệch P1 so với deck nguồn** (ghi vào `review-log.md`; G1b mục 1 có bản đồ từng trang):
- deck nguồn tr. 1–21 (bìa, dàn bài, hội tụ MC/Sarsa dạng bảng, GLIE, phác thảo chứng minh năm bước) bỏ: trùng Bài 06 (Định nghĩa 06.11, Định lý 06.18, Mệnh đề 06.31) và phác thảo không chặt (G1b N1); tr. 42–44 (kết quả 2020 của Jin và cộng sự, sáu hạn chế mở, $\tilde O(d/\varepsilon^2)$ không nguồn) bỏ (G1b N10, N11); một ý của tr. 43 (TD tối ưu điểm cố định chiếu, không trực tiếp chất lượng điều khiển) giữ một câu ở mạch 3;
- ví dụ chung đổi từ chuỗi A–B–C–D–E (deck nguồn tr. 40; nhãn hình chồng nhau, không nguồn, G1b N12) sang xe đua của Bài 02–06 với một đặc trưng vô hướng (TB25; mục 3);
- deck nguồn tr. 31 mã hóa bốn khối $(\phi;e_a;\phi\otimes e_a;1)$ không đủ hạng cột (G1b N5): bản mới dùng $x(s)\otimes e_a$ (Sutton và Barto §10.1 xếp chồng theo hành động); mã hóa bốn khối của notebook chỉ còn ở Tình huống 07.2 và Đọc thêm;
- deck nguồn tr. 32 gọi chung "SGD/semi-gradient" (G1b N6): bản mới tách gradient thật (Monte Carlo) khỏi bán gradient (TD), có hướng gradient đầy đủ làm phi ví dụ;
- deck nguồn tr. 34 "hội tụ nếu dữ liệu iid" (G1b N7): bản mới nêu giả thiết của Sutton và Barto tr. in 202, 205 (mục tiêu không chệch, Robbins–Monro, $\Sigma_\mu$ xác định dương cho nghiệm duy nhất);
- deck nguồn tr. 37 nêu "projected Bellman" mà không định nghĩa (G1b N9): bản mới định nghĩa phép chiếu có trọng số, $\mathbf A$, $\mathbf c$, kiểm bằng số trên xe đua;
- thêm mảnh hai trạng thái $w\to2w$ của Sutton và Barto §11.2 (tr. in 260–261) làm ví dụ phân kỳ có nguồn (quyết định KN 4); deck nguồn tr. 41 chỉ liệt kê bộ ba;
- ký hiệu $V^\pi$, $Q^\pi$ (tr. 23) đổi thành $v_\pi$, $q_\pi$ (G1b N4); Tsitsiklis–Van Roy ghi 1997 (G1b N12b).

### Mạch 1. Mở đầu (khung NT11; mã `L07-A`, 10 trang)

Không có trang tiêu đề mạch (NT-RL-18 chỉ cho mạch 2–6). Câu chuyện: bảng của Bài 05–06 cần một ô mỗi trạng thái và chỉ học ô được ghé; một hàm ít tham số dùng chung thông tin giữa các trạng thái; điều đó đặt ra hai bài toán: dự đoán với $\hat v(s,w)$ và điều khiển với $\hat q(s,a,w)$.

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | A01 | (bìa) | tên bài, học phần, học kỳ; không dòng luận điểm | — |
| 2 | A02 | Tiên quyết và quy ước | "Nhắc lại:" $v_\pi=r_\pi+\gamma P_\pi v_\pi$ (Định lý 03.10), Định nghĩa 05.7 (quy tắc cập nhật với mục tiêu), Định nghĩa 05.16 (mục tiêu TD), Thuật toán 06.14, 06.22; "Ký hiệu:" $x(s)\in\mathbb R^d$, $w\in\mathbb R^d$, $\nabla$ theo $w$, $x(\text{kết thúc})=0$; tích vô hướng $w^\top x$ | — |
| 3 | A03 | Mục tiêu học tập | bảng 1.3 | — |
| 4 | A04 | Nội dung | sơ đồ neo hai hàng + "Tổng kết" | `anchor-two-rows-deck.svg` |
| 5 | A05 | Vấn đề trung tâm | hộp "Câu hỏi:" 1.1 | — |
| 6 | A06 | Bảng tra khi trạng thái nhiều | Ví dụ 07.1: Lunar Lander, lưới $9\,216$ ô, $1\,896$ ô được ghé ($\approx20{,}6\%$) sau $2\,000$ lượt (notebook, số đã nhúng); ba giới hạn: bộ nhớ, ít lần ghé mỗi ô, không lan sang ô gần | `tabular-vs-parametric.svg` (dùng lại, sửa nhãn ≤ 5 âm tiết) |
| 7 | A07 | Xe đua với một tham số | Ví dụ 07.2: xe đua, $\gamma=\tfrac12$, $\pi_{\mathrm{deu}}$, hai lượt của Bài 05; "mức nóng" $x(\mathrm M)=1$, $x(\mathrm N)=2$, $\hat v(s,w)=w\,x(s)$; bảng hai ô so với một tham số; mốc so sánh: bảng đúng $v_\pi=(\tfrac{24}{17};-\tfrac{84}{17})$, hằng số $0$ | `racing-feature-deck.svg` (đồ thị xe đua của Bài 05, thêm nhãn $x=1$, $x=2$ dưới hai nút) |
| 8 | A08 | Hai bài toán của bài | Định nghĩa 07.1 dạng trang: "Đầu vào:" lượt của $\pi$ (dự đoán) hay tương tác (điều khiển), vectơ đặc trưng $x$; "Đầu ra:" $w$ để $\hat v(\cdot,w)\approx v_\pi$, hay $w$ để chính sách ε-tham lam theo $\hat q(\cdot,\cdot,w)$ tốt; "Câu hỏi:" mạch 1 | — |
| 9 | A09 | Ứng dụng: hàm giá trị tuyến tính | bảng mỗi hàng một hệ thống (ô ≤ 6 âm tiết, `CELL6`): cờ đam của Samuel: hàm chấm điểm tuyến tính (Sutton và Barto §16.2, tr. in 426–427); bộ điều khiển bộ nhớ DRAM: Sarsa, mã hóa ô xếp 32 lưới (Ipek và cộng sự 2008; §16.4, tr. in 434); Atari trước DQN: đặc trưng thiết kế tay, hàm tuyến tính (Bellemare và cộng sự 2013; §16.5, tr. in 438); notebook: Lunar Lander (dự đoán), Flappy Bird (điều khiển); nguồn ở ghi chú diễn giả (G1b mục 4) | `applications-linear-deck.svg` (bảng, không ảnh raster) |
| 10 | A10 | Khung chung | đối tượng, giả thiết, chuỗi định nghĩa → kết quả → phương pháp (mục 2, "Khung chung"), bảng ba cột | — |

- **Câu vào:** bìa. **Câu ra** (A10): "Một hàm ít tham số thay bảng; cần đo nó sai bao nhiêu."
- **Câu hỏi** (A08): "Trên xe đua với $\hat v(s,w)=w\,x(s)$, $x=(1;2)$, một cập nhật ở Mát tăng $w$ thêm $\tfrac7{16}$. Giá trị ước lượng ở Nóng đổi bao nhiêu?" Phương án: $0$ (nghĩ như bảng: chỉ ô được ghé đổi) / $\tfrac7{16}$ / $\tfrac78$ / không tính được khi chưa ghé Nóng; lời giải trên mặt trang (fragment): $\hat v(\mathrm N)$ tăng $2\cdot\tfrac7{16}=\tfrac78$, vì $\hat v(\mathrm N,w)=2w$. Hiểu lầm có nguồn: Sutton và Barto tr. in 198 tách cập nhật dạng bảng (một ô) khỏi khái quát hóa của xấp xỉ hàm.
- **Ví dụ của mạch** (NT23): không tính tay thuật toán; dữ liệu xe đua và một dòng kết quả (Ví dụ 07.2).
- **Ghi chú:** `## 1. Từ bảng tra đến hàm có tham số` (≈ 1 000 từ): đoạn mở (≈ 150: kết quả thừa hưởng, bài toán, hình sơ đồ neo); `### 1.1 Giới hạn của bảng tra` (≈ 250: Ví dụ 07.1); `### 1.2 Xe đua với một tham số và hai bài toán` (≈ 350: Ví dụ 07.2, Định nghĩa 07.1, Định nghĩa 07.2); `### 1.3 Ứng dụng` (≈ 150: ba hệ thống có nguồn); "Câu hỏi tự kiểm tra" (≈ 100).
- **Bỏ** so với bản cũ: §1.1 dài (378 → 250, giữ số Lunar Lander), hình `chapter-map.svg`.

### Mạch 2. Dự đoán: sai số giá trị và Monte Carlo gradient (tính chất + thuật toán chính, vòng đủ; mã `L07-B`, 16 trang)

Câu chuyện: thay bảng bằng $\hat v(s,w)=w^\top x(s)$; bảng là trường hợp riêng với đặc trưng chỉ thị; một cập nhật ở một trạng thái lan sang mọi trạng thái có đặc trưng không trực giao; vì không làm đúng được mọi trạng thái, sai số được cân theo phân bố ghé theo lượt $\mu$, và cực tiểu của $\overline{\mathrm{VE}}$ là nghiệm của hệ chuẩn $\Sigma_\mu w=z_\mu$; Monte Carlo gradient thay $v_\pi(S_t)$ chưa biết bằng lợi tức $G_t$ và đi một bước gradient ngẫu nhiên sau mỗi lần ghé; với bước học Robbins–Monro nó hội tụ về cực tiểu đó; nó chờ hết lượt.

Trang tiêu đề `L07-B00`, `id="mach-2"`: "2." + h2 "Dự đoán: sai số giá trị và Monte Carlo gradient" + `p.strand-keys strand-keys-list`, năm cụm (kiến thức thu được, NT-RL-18):
- hàm giá trị tuyến tính theo vectơ đặc trưng, bảng tra là trường hợp riêng
- một cập nhật đổi giá trị của mọi trạng thái có đặc trưng chung
- sai số giá trị cân theo tần suất ghé trạng thái trong một lượt
- cực tiểu của sai số giá trị là nghiệm của một hệ tuyến tính
- Monte Carlo gradient là gradient ngẫu nhiên của sai số giá trị

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | B00 | (tiêu đề mạch) | như trên | `anchor-two-rows-l2.svg` |
| 2 | B01 | Hàm giá trị tuyến tính | Định nghĩa 07.3 (đầy đủ tầng): $\hat v(s,w)=w^\top x(s)=\sum_{i=1}^dw_ix_i(s)$, `\underbrace` hai thành phần: tham số dùng chung $w$, đặc trưng cố định $x(s)$; $\nabla\hat v(s,w)=x(s)$; vectơ đặc trưng (gọn, GC-RL-23 dòng 101); thế số $x=(1;2)$, $w=-1$: $\hat v=(-1;-2)$ | — |
| 3 | B02 | Đặc trưng: ví dụ và phi ví dụ | ví dụ 1: mức nóng $x=(1;2)$, $d=1$; ví dụ 2 (trường hợp riêng: bảng tra, Hệ quả 07.4): đặc trưng chỉ thị $x(\mathrm M)=(1;0)$, $x(\mathrm N)=(0;1)$, $d=2$, $\hat v(s,w)=w_s$; ví dụ 3 (trường hợp riêng: gộp trạng thái): $x=(1;1)$, hai trạng thái cùng giá trị; đặc điểm không thiết yếu: $d$, số chiều; phi ví dụ NT-RL-20: "$\hat v(s,w)=\max(0;w\,x(s))$ không là hàm tuyến tính theo $w$: gradient bằng $0$ khi $w\,x(s)<0$, nên không viết được $\hat v=w^\top x(s)$ với $x$ cố định"; liên hệ thực tế: notebook Lunar Lander, Fourier bậc 3, $d=156$ | ba cột đặc trưng cạnh nhau |
| 4 | B03 | Một cập nhật lan sang trạng thái khác | Mệnh đề 07.5 (gọn, khái quát hóa): sau $w'=w+\alpha e\,x(s)$, mọi $s'$ có $\hat v(s',w')-\hat v(s',w)=\alpha e\,x(s)^\top x(s')$; Ví dụ 07.4: tại Mát $\alpha e=\tfrac7{16}$: $\hat v(\mathrm M)$ tăng $\tfrac7{16}$, $\hat v(\mathrm N)$ tăng $\tfrac78$; đặc trưng chỉ thị: $x(\mathrm M)^\top x(\mathrm N)=0$, không lan | `shared-parameter-effect.svg` (vẽ lại với số xe đua) |
| 5 | B04 | Phân bố ghé theo lượt | Định nghĩa 07.6 (gọn): $\eta(s)=h(s)+\sum_{\bar s}\eta(\bar s)P_\pi(\bar s,s)$, $\mu=\eta/\sum\eta$ (Sutton và Barto (9.2)–(9.3), tr. in 199); xe đua, $h=(1;0)$, $P_\pi=\bigl(\begin{smallmatrix}3/4&1/4\\1/4&1/4\end{smallmatrix}\bigr)$: $\eta=(6;2)$, lượt dài trung bình $8$ bước, $\mu=(\tfrac34;\tfrac14)$ | đồ thị xe đua dưới $\pi_{\mathrm{deu}}$, cạnh ghi $P_\pi$, nút ghi $\eta$ |
| 6 | B05 | Sai số giá trị | Định nghĩa 07.7 (đầy đủ tầng): $\overline{\mathrm{VE}}(w)=\sum_s\mu(s)\,[v_\pi(s)-\hat v(s,w)]^2$, `\underbrace` hai số hạng: trọng số ghé, sai số bình phương tại $s$; không có hệ số $\tfrac12$ (Sutton và Barto (9.1)); thế số $w=0$: $\tfrac34(\tfrac{24}{17})^2+\tfrac14(\tfrac{84}{17})^2=\tfrac{2196}{289}\approx7{,}60$; "Trực quan." một dòng | — |
| 7 | B06 | Sai số giá trị: ví dụ và phi ví dụ | ví dụ 1: $\overline{\mathrm{VE}}(-\tfrac{96}{119})=\tfrac{13068}{2023}\approx6{,}46$; ví dụ 2 khác ở trọng số: trọng số đều $(\tfrac12;\tfrac12)$ cho cực tiểu $-\tfrac{144}{85}\approx-1{,}694$, với $\overline{\mathrm{VE}}=\tfrac{56628}{7225}\approx7{,}84$ theo $\mu$ (đặc điểm thiết yếu: trọng số quyết định nghiệm); phi ví dụ NT-RL-20: "Sai số lớn nhất $\max_s\lvert v_\pi(s)-\hat v(s,w)\rvert$ không là sai số giá trị: nó không dùng trọng số ghé, nên trạng thái hiếm gặp có vai trò như trạng thái gặp nhiều"; liên hệ thực tế: bước ngẫu nhiên 1 000 trạng thái, trạng thái 100 được trọng số hơn 3 lần trạng thái 1 (Sutton và Barto Ví dụ 9.1, tr. in 203–204) | — |
| 8 | B07 | Nghiệm cực tiểu của sai số giá trị | Mệnh đề 07.8 ("Giả thiết:" hàm tuyến tính, $\Sigma_\mu=\sum_s\mu(s)x(s)x(s)^\top$ khả nghịch; "Kết luận:" $\nabla\overline{\mathrm{VE}}(w)=-2\sum_s\mu(s)[v_\pi(s)-w^\top x(s)]x(s)$, cực tiểu duy nhất $w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu$, $z_\mu=\sum_s\mu(s)v_\pi(s)x(s)$); thế số: $\Sigma_\mu=\tfrac74$, $z_\mu=-\tfrac{24}{17}$, $w_{\mathrm{MC}}=-\tfrac{96}{119}$, $\hat v=(-\tfrac{96}{119};-\tfrac{192}{119})$ | đường cong $\overline{\mathrm{VE}}(w)$, đánh dấu $w=0$ và $w_{\mathrm{MC}}$ |
| 9 | B08 | Ý tưởng: lợi tức thay giá trị chưa biết | gradient của Mệnh đề 07.8 cần $v_\pi(S_t)$; thay bằng $G_t$, mục tiêu không chệch (Mệnh đề 07.9); một cập nhật tính tay (Ví dụ 07.6): lượt 1, $t=0$, $S_0=\mathrm M$, $G_0=\tfrac74$, $e=\tfrac74-0$, $w=0+\tfrac14\cdot\tfrac74\cdot1=\tfrac7{16}$; "tương tự Monte Carlo mọi lần ghé của Bài 05 nhưng khác ở: cập nhật $w$ chung thay cho một ô" | — |
| 10 | B09 | Thuật toán MC-GRADIENT | Thuật toán 07.10: `SINH-LƯỢT(π)`, `TÍNH-LỢI-TỨC(lượt, γ)` (Thuật toán 05.9), `CẬP-NHẬT-GRADIENT(w, x, Y, α)`: $w\leftarrow w+\alpha[Y-w^\top x]x$; "Đầu vào:" $\pi$, $x(\cdot)$, $\gamma$, $\alpha$ hay lịch $\alpha_k$, số lượt $K$; "Đầu ra:" $w$; mọi lần ghé (mục 8, rủi ro 1); ≤ 16 dòng | — |
| 11 | B10 | Chạy tay trên hai lượt | bảng lượt / $t$ / $S_t$ / $x(S_t)$ / $G_t$ / $\hat v(S_t,w)$ / $e$ / $w$, mỗi fragment một lời gọi `CẬP-NHẬT-GRADIENT` (mục 3); dòng kết quả: $w=-5$ sau mỗi lượt, vì bước cuối ở Nóng có $\alpha\lVert x(\mathrm N)\rVert^2=1$ (Bài tập 07.3; Sutton và Barto Bài tập 9.6) | — |
| 12 | B11 | Cài đặt | không mã: $x(\text{kết thúc})=0$; bước học $\alpha=c/\mathbb E\lVert x(S)\rVert^2$ với $c$ nhỏ (Sutton và Barto (9.19), tr. in 222–223; notebook dùng); trên xe đua $\mathbb E_\mu\lVert x\rVert^2=\tfrac74$, nên $\alpha=\tfrac14$ ứng với $c=\tfrac7{16}$; lượt bị cắt ngắn không cho $G_t$ đúng, bỏ hay đánh dấu; tính $G_t$ ngược từ cuối lượt; $\alpha$ hằng để theo dõi chính sách đổi (bài 4) | — |
| 13 | B12 | Hội tụ và chi phí: Monte Carlo gradient | Định lý 07.12 ("Giả thiết:" $\pi$ cố định, lượt độc lập cùng phân phối, kết thúc với xác suất $1$, đặc trưng và phần thưởng bị chặn, $\Sigma_\mu$ khả nghịch, $\alpha_k$ Robbins–Monro theo lượt; "Kết luận:" $w_k\to w_{\mathrm{MC}}$ với xác suất $1$; dẫn theo Sutton và Barto tr. in 202, 205); "Bảo đảm:" gradient thật nên cực tiểu toàn cục; chi phí $O(d)$ mỗi bước, bộ nhớ $O(d+T)$ | — |
| 14 | B13 | Ý tưởng chứng minh: hội tụ của Monte Carlo gradient | ba bước: tổng cập nhật của một lượt có kỳ vọng $\sum_s\eta(s)[v_\pi(s)-w^\top x(s)]x(s)=-\tfrac12(\sum\eta)\nabla\overline{\mathrm{VE}}(w)$ khi $w$ giữ cố định trong lượt; hàm bậc hai lồi chặt có một cực tiểu; Robbins–Monro triệt nhiễu (Định lý 05.23); trên xe đua: $\tfrac72w+\tfrac{48}{17}=0$ tại $w_{\mathrm{MC}}$ | — |
| 15 | B14 | Câu hỏi: Monte Carlo gradient hội tụ về đâu | "Chạy Monte Carlo gradient với $x=(1;2)$ và $\alpha_k$ Robbins–Monro rất lâu. $\hat v(\mathrm M,w_k)$ tiến về?" Phương án $\tfrac{24}{17}=v_\pi(\mathrm M)$ (nghĩ mục tiêu không chệch thì ước lượng không chệch) / $-\tfrac{96}{119}$ / $0$ / không hội tụ; lời giải trên mặt trang: $-\tfrac{96}{119}$, vì đường $\hat v=w\,x$ không qua cả hai điểm $v_\pi$ | — |
| 16 | B15 | Bài tập: sai số giá trị với trọng số đều | đề Bài tập 07.2 (chỉ đề) | — |

- **Câu vào:** "Một hàm ít tham số thay bảng; cần đo nó sai bao nhiêu." **Câu ra** (B15): "Monte Carlo gradient chờ hết lượt mới có mục tiêu."
- **Câu hỏi:** B14, sau ý chính cuối (hội tụ). Hiểu lầm có nguồn: deck nguồn tr. 33 ghi "ưu: không chệch" cho Monte Carlo với hàm xấp xỉ, không tách mục tiêu không chệch khỏi nghiệm không chệch (G1b mục 1).
- **Ví dụ của mạch** (NT23): Monte Carlo gradient trên lượt 1, lượt 2 (B08 bước đầu, B10 bảng đủ). B01–B07 là thế số trên cùng xe đua với $\pi_{\mathrm{deu}}$ đã biết, không phải chạy thuật toán.
- **Khái niệm** (GC-RL-23, NT-RL-19): hàm giá trị tuyến tính (đầy đủ, B01–B02 cùng B14), vectơ đặc trưng (gọn, B01–B02), khái quát hóa (gọn, B03), phân bố ghé theo lượt (gọn, B04), sai số giá trị (đầy đủ, B05–B07). Bảng khái niệm ở cuối mục 2.
- **Ghi chú:** `## 2. Dự đoán: sai số giá trị và Monte Carlo gradient` (≈ 3 000 từ):
  - đoạn mở (≈ 80);
  - `### 2.1 Hàm giá trị tuyến tính theo đặc trưng` (≈ 700): Định nghĩa 07.3, Ví dụ 07.3 (ba ví dụ, phi ví dụ, liên hệ thực tế), Hệ quả 07.4 có chứng minh hai dòng, Mệnh đề 07.5, Ví dụ 07.4;
  - `### 2.2 Sai số giá trị` (≈ 800): Định nghĩa 07.6, Ví dụ 07.5 ($\eta$, $\mu$), Định nghĩa 07.7, Ví dụ 07.5 tiếp (ví dụ, phi ví dụ), Mệnh đề 07.8 có chứng minh;
  - `### 2.3 Thuật toán Monte Carlo gradient` (≈ 650): Ví dụ 07.6 (một cập nhật), Mệnh đề 07.9 có chứng minh (lợi tức không chệch theo Mệnh đề 02.10(a) và Định nghĩa 02.14; cập nhật là bước gradient ngẫu nhiên), Thuật toán 07.10, Ví dụ 07.7 (chạy tay);
  - `### 2.4 Cài đặt` (≈ 150 + khối ```` ```python fold ```` `compute_returns`, `mc_gradient` (notebook: `mc_linear`, ô 27)): Nhận xét 07.11;
  - `### 2.5 Hội tụ và chi phí` (≈ 500): Định lý 07.12 với ý chứng minh, Nhận xét 07.13 (chi phí, phương sai, chờ hết lượt);
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: §1.2 (840 → 450; Mệnh đề 07.2, Hệ quả 07.3 giữ ý), §1.3 (639 → 500; $J_\mu=\tfrac12\overline{\mathrm{VE}}$ bỏ, theo quyết định KN 2), §1.4 (1 237 → 150; mã hóa bốn khối và nhập nhằng sang Đọc thêm và Tình huống 07.2), §2.1–2.3 (2 079 → 1 300; Bổ đề 07.16 sang Đọc thêm; Định lý 07.17 viết lại cho dữ liệu theo lượt; Nhận xét 07.18 thành một câu).

### Mạch 3. TD(0) bán gradient và điểm cố định chiếu (cải tiến 1; mã `L07-C`, 14 trang)

Câu chuyện: Monte Carlo gradient chờ hết lượt và mang phương sai của cả lợi tức; mục tiêu TD của Bài 05 cho cập nhật ngay sau mỗi chuyển, nhưng mục tiêu chứa $w$, nên bước cập nhật chỉ lấy đạo hàm qua ước lượng hiện tại: bán gradient; với đặc trưng chỉ thị nó là TD(0) của Bài 05; hướng trung bình là $\mathbf c-\mathbf Aw$, điểm dừng là điểm cố định của toán tử Bellman chiếu; dưới dữ liệu theo chính sách $\mathbf A$ xác định dương, TD hội tụ về đó; Sutton và Barto (9.14) chặn sai số giá trị của nó bằng $\tfrac1{1-\gamma}$ lần cực tiểu ở bài toán liên tục; trên xe đua, điểm cố định $-\tfrac{36}{35}$ khác cực tiểu $-\tfrac{96}{119}$ một chút.

Trang tiêu đề `L07-C00`, `id="mach-3"`: "3." + h2 "TD(0) bán gradient và điểm cố định chiếu" + `p.strand-keys strand-keys-list`, năm cụm:
- mục tiêu TD cho cập nhật ngay sau mỗi chuyển
- bán gradient bỏ đạo hàm qua mục tiêu, nên không là gradient của hàm nào
- với đặc trưng chỉ thị, TD(0) bán gradient là TD(0) dạng bảng
- điểm dừng là điểm cố định của toán tử Bellman chiếu
- theo chính sách thì hội tụ, sai số trong một hệ số của cực tiểu

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | C00 | (tiêu đề mạch) | như trên | `anchor-two-rows-l3.svg` |
| 2 | C01 | Mục tiêu TD thay lợi tức | giới hạn: lượt 1 có bốn bước trước khi Monte Carlo có mục tiêu đầu tiên; mục tiêu TD $Y_t=R_{t+1}+\gamma\hat v(S_{t+1},w)$ (Định nghĩa 05.16 với $\hat v$); một cập nhật tính tay (Ví dụ 07.8): lượt 1, $t=0$, $Y_0=2+\tfrac12\cdot0$, $\delta_0=2$, $w=\tfrac12$ | dải lượt 1, đánh dấu thời điểm có mục tiêu của hai phương pháp |
| 3 | C02 | Cập nhật bán gradient | Định nghĩa 07.14 (đầy đủ tầng): $w\leftarrow w+\alpha\,\delta_t\,\nabla\hat v(S_t,w)$, $\delta_t=R_{t+1}+\gamma\hat v(S_{t+1},w)-\hat v(S_t,w)$; `\underbrace`: mục tiêu giữ như hằng số, đạo hàm chỉ qua ước lượng hiện tại; so với gradient đầy đủ của $\tfrac12\delta_t^2$: $-\delta_t[\gamma x(S_{t+1})-x(S_t)]$ | — |
| 4 | C03 | Bán gradient: ví dụ và phi ví dụ | ví dụ 1: lượt 1, $t=1$ sau $w=\tfrac12$: $\delta_1=1+\tfrac12\cdot\tfrac12-1=\tfrac14$, hướng $\delta_1x(\mathrm N)=\tfrac12$; ví dụ 2 khác ở đặc trưng: chỉ thị, hướng chỉ ở thành phần Nóng; phi ví dụ NT-RL-20: "Hướng $\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]=\tfrac38$ không là bán gradient: nó lấy cả đạo hàm qua mục tiêu, nên là gradient đầy đủ của $\tfrac12\delta_1^2$" (Ví dụ 07.9); "Monte Carlo gradient là gradient thật: $G_t$ không chứa $w$"; liên hệ thực tế: cờ đam của Samuel cập nhật về phía giá trị của vị trí kế (Sutton và Barto tr. in 427) | hai mũi tên trên trục $w$: $\tfrac12$ và $\tfrac38$ |
| 5 | C04 | Thuật toán TD0-BÁN-GRADIENT | Thuật toán 07.15: dòng đổi so với `MC-GRADIENT` được tô: cập nhật trong vòng lặp bước, mục tiêu `MỤC-TIÊU-TD(r, s', w, γ)` (bằng $r$ khi $s'$ kết thúc), dùng lại `CẬP-NHẬT-GRADIENT`; "Đầu vào:", "Đầu ra:" như B09 | — |
| 6 | C05 | Chạy tay trên hai lượt | bảng lượt / $t$ / chuyển / $Y_t$ / $\delta_t$ / $w$, cột $w$ của Monte Carlo để so (mục 3); dòng kết quả: hai phương pháp đi đường khác nhau trong lượt, cùng $w=-5$ cuối lượt vì bước cuối giống nhau | — |
| 7 | C06 | Trường hợp riêng: đặc trưng chỉ thị | Hệ quả 07.16: với $x(s)=e_s$, $\delta_t\,x(S_t)$ chỉ khác $0$ ở thành phần $S_t$, nên Thuật toán 07.15 là TD(0) của Thuật toán 05.18; thế số $\alpha=\tfrac12$: $(\tfrac{27}{16};-\tfrac{37}8)$ rồi $(\tfrac{93}{128};-\tfrac{117}{16})$, trùng Ví dụ 05.10 | — |
| 8 | C07 | Hướng trung bình và điểm cố định TD | Mệnh đề 07.18 (a): khi dữ liệu theo $\mu$ và $w$ giữ cố định, kỳ vọng của $\delta_tx(S_t)$ bằng $\mathbf c-\mathbf Aw$, $\mathbf A=\Phi^\top D(I-\gamma P_\pi)\Phi$, $\mathbf c=\Phi^\top Dr_\pi$ (Định nghĩa 07.17, gọn); điểm cố định TD $\mathbf Aw_{\mathrm{TD}}=\mathbf c$; thế số $\mathbf A=\tfrac{35}{32}$, $\mathbf c=-\tfrac98$, $w_{\mathrm{TD}}=-\tfrac{36}{35}$; "Ký hiệu:" $\mathbf c$ là vectơ Sutton và Barto gọi $\mathbf b$ ($b$ đã là chính sách hành vi) | — |
| 9 | C08 | Điểm cố định của toán tử Bellman chiếu | Định nghĩa 07.17 tiếp (gọn): phép chiếu $\Pi v=\Phi\arg\min_w\lVert v-\Phi w\rVert_\mu^2$; Mệnh đề 07.18 (b): $\mathbf Aw=\mathbf c$ khi và chỉ khi $\Phi w=\Pi T_\pi\Phi w$; kiểm số: $T_\pi(\Phi w_{\mathrm{TD}})=(\tfrac67;-\tfrac{171}{35})$, chiếu lên đường $w\,x$ được hệ số $-\tfrac{36}{35}$; ví dụ khác: gộp $x=(1;1)$ cho $w_{\mathrm{TD}}=0$, $w_{\mathrm{MC}}=-\tfrac3{17}$; phi ví dụ: $\Phi w_{\mathrm{MC}}=\Pi v_\pi$ là chiếu của nghiệm đúng, không là điểm cố định của $\Pi T_\pi$ | `projected-bellman.svg` (vẽ lại: mặt phẳng hai chiều $(v(\mathrm M),v(\mathrm N))$, đường $\{w\,x\}$, điểm $v_\pi$, $\Pi v_\pi$, $\Phi w_{\mathrm{TD}}$, $T_\pi\Phi w_{\mathrm{TD}}$) |
| 10 | C09 | Hội tụ: TD(0) bán gradient | Định lý 07.19 ("Giả thiết:" dữ liệu theo chính sách $\pi$ (lượt độc lập, kết thúc với xác suất $1$), hàm tuyến tính, cột $\Phi$ độc lập trên $\{\mu>0\}$, đặc trưng và phần thưởng bị chặn, $\alpha_k$ Robbins–Monro, $0\le\gamma<1$; "Kết luận:" $\mathbf A$ xác định dương, $w_k\to w_{\mathrm{TD}}$ với xác suất $1$); dẫn theo Sutton và Barto tr. in 206–208 và Tsitsiklis–Van Roy (1997) qua Sutton và Barto; "Bảo đảm:" một dòng trích dẫn, không chứng minh (GC25): ở bài toán liên tục, $\overline{\mathrm{VE}}(w_{\mathrm{TD}})\le\tfrac1{1-\gamma}\min_w\overline{\mathrm{VE}}(w)$ (Sutton và Barto (9.14), tr. in 207); trên xe đua chỉ nêu tỉ số đo được $\tfrac{76}{75}$ | — |
| 11 | C10 | Ý tưởng chứng minh: $\mathbf A$ xác định dương | ba bước theo lập luận tổng cột của Sutton và Barto (tr. in 206–207), đặt cho phân bố theo lượt: $\mathbf A=\Phi^\top M\Phi$ với $M=D(I-\gamma P_\pi)$; đường chéo của $M$ dương, phần ngoài đường chéo không dương; tổng hàng và tổng cột của $M$ không âm ($\mathbf 1^\top M=(1-\gamma)\mu^\top+\gamma h^\top/\textstyle\sum\eta\ge0$, G1b G4), nên $M+M^\top$ xác định dương và $\mathbf A$ xác định dương khi cột $\Phi$ độc lập; trên xe đua $\mathbf A=\tfrac{35}{32}>0$ (trần 50) | — |
| 12 | C11 | So sánh Monte Carlo gradient và TD(0) bán gradient | bảng `Tiêu chí \| Monte Carlo gradient \| TD(0) bán gradient`: mục tiêu; chệch của mục tiêu; phương sai; lúc cập nhật; điểm hội tụ ($-\tfrac{96}{119}$, $-\tfrac{36}{35}$); $\overline{\mathrm{VE}}$ ($\approx6{,}460$; $\approx6{,}546$); bảo đảm (gradient thật; điểm cố định, chỉ theo chính sách); chi phí $O(d)$ mỗi bước; cài đặt ($x(\text{kết thúc})=0$, mục tiêu bằng $r$ ở bước cuối; nghiệm theo lô LSTD giải thẳng $\mathbf Aw=\mathbf c$, notebook có `lstd`) | — |
| 13 | C12 | Câu hỏi: TD(0) bán gradient hội tụ về đâu | "Theo chính sách, $\alpha_k$ Robbins–Monro, $x=(1;2)$. TD(0) bán gradient hội tụ về?" Phương án $-\tfrac{96}{119}$ (nghĩ TD là gradient ngẫu nhiên của $\overline{\mathrm{VE}}$) / $-\tfrac{36}{35}$ / phân kỳ vì không là gradient / $v_\pi$; lời giải: $-\tfrac{36}{35}$, nghiệm của $\tfrac{35}{32}w=-\tfrac98$ | — |
| 14 | C13 | Bài tập: điểm cố định với gộp trạng thái | đề Bài tập 07.4 (chỉ đề) | — |

- **Câu vào:** "Monte Carlo gradient chờ hết lượt mới có mục tiêu." **Câu ra** (C13): "Dự đoán xong; muốn chọn hành động, cần giá trị của cặp."
- **Câu hỏi:** C12. Hiểu lầm có nguồn: deck nguồn tr. 32 gọi chung "SGD/semi-gradient" (G1b N6); Sutton và Barto tr. in 202 nói rõ bán gradient không là gradient thật.
- **Ví dụ của mạch** (NT23): TD(0) bán gradient trên lượt 1, lượt 2 (C01 bước đầu, C05 bảng đủ). C07–C09 là thế số của điểm cố định, không chạy thuật toán.
- **Khái niệm:** cập nhật bán gradient (đầy đủ, C02–C03 cùng C12); điểm cố định TD và toán tử Bellman chiếu (gọn, C07–C08).
- **Ghi chú:** `## 3. TD(0) bán gradient và điểm cố định chiếu` (≈ 2 500 từ):
  - đoạn mở (≈ 80);
  - `### 3.1 Mục tiêu TD và cập nhật bán gradient` (≈ 650): Ví dụ 07.8, Định nghĩa 07.14, Ví dụ 07.9 (ví dụ, phi ví dụ gradient đầy đủ, liên hệ thực tế);
  - `### 3.2 Thuật toán TD(0) bán gradient` (≈ 450): Thuật toán 07.15, Ví dụ 07.10 (chạy tay, cột Monte Carlo), Hệ quả 07.16 có chứng minh;
  - `### 3.3 Điểm cố định TD và toán tử Bellman chiếu` (≈ 650): Định nghĩa 07.17, Mệnh đề 07.18 có chứng minh, Ví dụ 07.11 (số xe đua, kiểm phép chiếu);
  - `### 3.4 Cài đặt, hội tụ và cận sai số` (≈ 550 + khối fold `td0_semi_gradient` (notebook: `td0_linear`, ô 33)): Định lý 07.19 (ý chứng minh $\mathbf A$ xác định dương; chứng minh đủ ở Đọc thêm), Nhận xét 07.20 (so sánh; cận (9.14) của Sutton và Barto trích dẫn, không chứng minh; LSTD một câu), Ví dụ 07.12 ($\overline{\mathrm{VE}}$ hai nghiệm);
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: §3.1 (803 → 650; Mệnh đề 07.20 độ chệch mục tiêu TD thành một câu), §3.2 (1 660 → 900; Bổ đề 07.27, Mệnh đề 07.28 chuyển sang Đọc thêm dưới dạng theo lượt; Định lý 07.29 viết lại cho bài toán theo lượt), §3.3 (391 → 250); Ví dụ 07.10, 07.11 cũ (hình chiếu, hai trạng thái $\gamma=0{,}9$) bỏ, thay bằng xe đua.

### Mạch 4. Điều khiển: Sarsa bán gradient (bài toán 2: tính chất + thuật toán chính; mã `L07-D`, 11 trang)

Câu chuyện: $\hat v$ không chọn được hành động khi không đọc $p$ (như Bài 06 với bảng $V$), nên học $\hat q(s,a,w)=w^\top x(s,a)$; đặc trưng cặp $x(s)\otimes e_a$ cho mỗi hành động một khối tham số; đặc trưng quyết định lớp chính sách tham lam đạt được: trên xe đua chỉ $\pi_{\mathrm{ch}}$ và $\pi_{\mathrm{nh}}$, không có $\pi_*=\pi_1$; với đặc trưng chỉ thị cặp ta có lại bảng $Q$ của Bài 06; Sarsa bán gradient đặt mục tiêu Sarsa vào khung bán gradient; với $\varepsilon$ cố định nó có điểm dừng nhất quán, nhưng không có định lý hội tụ chung khi chính sách đổi theo $w$.

Trang tiêu đề `L07-D00`, `id="mach-4"`: "4." + h2 "Điều khiển: Sarsa bán gradient" + `p.strand-keys strand-keys-list`, bốn cụm:
- giá trị hành động có tham số chọn được hành động không cần hàm động lực
- đặc trưng của cặp quyết định các chính sách tham lam đạt được
- với đặc trưng chỉ thị cặp, Sarsa bán gradient là Sarsa dạng bảng
- với ε cố định, Sarsa bán gradient có điểm dừng nhất quán với chính sách của nó

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | D00 | (tiêu đề mạch) | như trên | `anchor-two-rows-l4.svg` |
| 2 | D01 | Giá trị hành động có tham số | "Nhắc lại:" Định nghĩa 06.5 (ε-tham lam), Thuật toán 06.14; chọn hành động theo $\hat v$ cần $p$ (Ví dụ 06.2 của Bài 06); $\hat q(s,a,w)=w^\top x(s,a)$, $\nabla\hat q=x(s,a)$; chính sách ε-tham lam theo $\hat q(s,\cdot,w)$ (Định nghĩa 07.21, phần b) | — |
| 3 | D02 | Đặc trưng cặp | Định nghĩa 07.21 (gọn): $x(s,a)=x(s)\otimes e_a$, $d\,\lvert\mathcal A\rvert$ thành phần (Sutton và Barto §10.1); xe đua: $w=(w_{\mathrm{ch}};w_{\mathrm{nh}})$, $\hat q(\mathrm M,a)=w_a$, $\hat q(\mathrm N,a)=2w_a$; ví dụ: $w=(\tfrac58;-5)$ cho $\hat q=(\tfrac58;-5;\tfrac54;-10)$; trường hợp riêng: đặc trưng chỉ thị cặp $e_{(s,a)}$ là bảng $Q$ (Hệ quả 07.22) | bảng $2\times2$ của $\hat q$ với hai tham số tô màu theo cột |
| 4 | D03 | Đặc trưng quyết định chính sách tham lam | tính chất: $\hat q(s,\mathrm{nh})-\hat q(s,\mathrm{ch})=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ cùng dấu ở Mát và Nóng, nên chính sách tham lam chỉ là $\pi_{\mathrm{ch}}$ hay $\pi_{\mathrm{nh}}$; phi ví dụ NT-RL-20: "$\pi_1$ (nhanh ở Mát, chậm ở Nóng) không là chính sách tham lam theo $\hat q$ nào: dấu của hiệu đổi giữa hai trạng thái, đặc trưng không cho phép"; giá: $v_{\pi_{\mathrm{ch}}}=(2;2)$, $v_{\pi_1}=v_*=(\tfrac72;\tfrac52)$ | — |
| 5 | D04 | Ý tưởng: mục tiêu Sarsa trên đặc trưng cặp | mục tiêu $Y_t=R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w)$ (Định nghĩa 06.13 với $\hat q$), cập nhật bán gradient; "tương tự Thuật toán 06.14 nhưng khác ở: cập nhật vectơ $w$ thay một ô"; một cập nhật tính tay: lượt 1, $t=0$: $Y_0=2+\tfrac12\cdot0$, $\delta_0=2$, $w=(0;\tfrac12)$ | — |
| 6 | D05 | Thuật toán SARSA-BÁN-GRADIENT | Thuật toán 07.23: dòng đổi so với Thuật toán 06.14 được tô: `CHỌN-ε-THAM-LAM(ŵ, s, ε)` đọc $\hat q(s,\cdot,w)$, chọn $A'$ trước khi cập nhật, `CẬP-NHẬT-GRADIENT` với $x(S,A)$; mục tiêu bằng $R$ khi $S'$ kết thúc; "Đầu vào:" $x(\cdot,\cdot)$, $\gamma$, $\alpha$, $\varepsilon$, $K$; "Đầu ra:" $w$ | — |
| 7 | D06 | Chạy tay trên hai lượt | bảng lượt / $t$ / bộ năm / $Y_t$ / $\delta_t$ / $w$ (mục 3): lượt 1 $(0;\tfrac12)\to(\tfrac58;\tfrac12)\to(\tfrac58;1)\to(\tfrac58;-5)$; lượt 2 $(\tfrac3{32};-5)\to(\tfrac3{32};-\tfrac92)\to(\tfrac3{32};-5)$; dòng kết quả: tham lam chọn chậm ở cả hai trạng thái; xác suất mỗi hành động của hai lượt dưới ε-tham lam ≥ $\tfrac14$ | — |
| 8 | D07 | Cài đặt | không mã: $\hat q(S',\cdot,w)$ tính cho mọi hành động ($\lvert\mathcal A\rvert$ tích vô hướng); chia đều khi đồng hạng (Định nghĩa 06.5); $x(\text{kết thúc},\cdot)=0$; bước học theo $\mathbb E\lVert x(S,A)\rVert^2$; notebook Flappy Bird dùng mã hóa bốn khối (không đủ hạng, Đọc thêm); hành động liên tục ngoài phạm vi | — |
| 9 | D08 | Điểm dừng và chi phí: Sarsa bán gradient | Nhận xét 07.25: với $\varepsilon=\tfrac12$ cố định, điểm $w=(\tfrac{743}{729};-\tfrac{215}{243})\approx(1{,}019;-0{,}885)$ là điểm cố định TD của chính sách ε-tham lam quanh $\pi_{\mathrm{ch}}$, và tham lam theo nó lại là $\pi_{\mathrm{ch}}$: nhất quán (Ví dụ 07.16); với đặc trưng chỉ thị cặp, điểm tương ứng là $q=(\tfrac{115}{57};\tfrac{119}{57};\tfrac{62}{57};-10)$ (vòng 1 của Ví dụ 06.6, Bài 06); "Bảo đảm:" chỉ khi chính sách cố định: hội tụ như TD(0), cùng loại cận (Sutton và Barto tr. in 208, 244); khi chính sách đổi theo $w$: không có định lý chung; chi phí $O(d\lvert\mathcal A\rvert)$ mỗi chuyển | — |
| 10 | D09 | Câu hỏi: đặc trưng và chính sách tối ưu | "Với $x(s,a)=x(s)\otimes e_a$, $x=(1;2)$, Sarsa bán gradient chạy rất lâu với GLIE có tới $\pi_*=\pi_1$ không?" Phương án: có, như Định lý 06.18 (nghĩ định lý dạng bảng còn đúng) / có khi $\alpha$ đủ nhỏ / không, vì $\pi_1$ không là tham lam theo $\hat q$ nào / không, vì Sarsa luôn phân kỳ với xấp xỉ hàm; lời giải: không, theo D03 | — |
| 11 | D10 | Bài tập: Sarsa và Q-learning trên cùng chuyển | đề Bài tập 07.5 (chỉ đề) | — |

- **Câu vào:** "Dự đoán xong; muốn chọn hành động, cần giá trị của cặp." **Câu ra** (D10): "Sarsa học giá trị của chính sách đang thăm dò."
- **Câu hỏi:** D09. Hiểu lầm: chuyển kết luận của Định lý 06.18 (bảng) sang xấp xỉ hàm; Sutton và Barto tr. in 244 chỉ nói hội tụ khi chính sách hằng.
- **Ví dụ của mạch** (NT23): Sarsa bán gradient trên lượt 1, lượt 2 (D04 bước đầu, D06 bảng đủ). D08 là thế số điểm dừng, không chạy thuật toán.
- **Khái niệm:** đặc trưng cặp (gọn, D02–D03). Bảng khái niệm ở cuối mục 2.
- **Ghi chú:** `## 4. Điều khiển: Sarsa bán gradient` (≈ 1 500 từ):
  - đoạn mở (≈ 80);
  - `### 4.1 Giá trị hành động có tham số và đặc trưng cặp` (≈ 500): Định nghĩa 07.21, Ví dụ 07.13 (xe đua, lớp chính sách tham lam, phi ví dụ $\pi_1$), Hệ quả 07.22;
  - `### 4.2 Thuật toán Sarsa bán gradient` (≈ 450): Ví dụ 07.14 (một cập nhật), Thuật toán 07.23, Ví dụ 07.15 (chạy tay);
  - `### 4.3 Cài đặt, điểm dừng và chi phí` (≈ 350 + khối fold `x_sa`, `epsilon_greedy_action`, `sarsa_semi_gradient` (notebook Flappy Bird: `x_sa`, `egreedy`, `train_linear`)): Nhận xét 07.24 (cài đặt), Nhận xét 07.25, Ví dụ 07.16 (điểm dừng);
  - "Câu hỏi tự kiểm tra" (≈ 100).
- **Lấy từ** bản cũ: §4.1 (496 → 300), §4.2 (569 → 450), §4.3 (516, chuỗi năm trạng thái: bỏ); Mệnh đề 07.32 cũ (hiệu hai hành động trên chuỗi năm trạng thái) thay bằng tính chất D03 trên xe đua.

### Mạch 5. Q-learning bán gradient và bộ ba bất ổn (cải tiến 2; mã `L07-E`, 12 trang)

Câu chuyện: Sarsa học giá trị của chính sách đang thăm dò; muốn học giá trị của chính sách tham lam thì dùng mục tiêu cực đại của Bài 06; Q-learning bán gradient khác Sarsa từ bước $t=2$ của lượt 1; trên xe đua với $\gamma=\tfrac12$ nó có điểm dừng nhất quán; nhưng khi phân bố cập nhật không theo chính sách đích, cùng với bootstrap và xấp xỉ hàm, tham số có thể phân kỳ: mảnh hai trạng thái của Sutton và Barto nhân $w$ với $1+\alpha(2\gamma-1)$ sau mỗi cập nhật; ba yếu tố đó là bộ ba bất ổn, bỏ một yếu tố thì có bảo đảm; Bài 08 xử lý bộ ba này cho mạng sâu.

Trang tiêu đề `L07-E00`, `id="mach-5"`: "5." + h2 "Q-learning bán gradient và bộ ba bất ổn" + `p.strand-keys strand-keys-list`, bốn cụm:
- mục tiêu cực đại học giá trị của chính sách tham lam từ dữ liệu thăm dò
- phân bố cập nhật khác chính sách có thể làm tham số phân kỳ
- bộ ba bất ổn: xấp xỉ hàm, bootstrap, học khác chính sách
- bỏ một trong ba yếu tố thì có bảo đảm ổn định

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | E00 | (tiêu đề mạch) | như trên | `anchor-two-rows-l5.svg` |
| 2 | E01 | Mục tiêu cực đại với giá trị có tham số | giới hạn: điểm dừng của Sarsa là giá trị của chính sách ε-tham lam; Định nghĩa 07.26: $Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$ (Định nghĩa 06.21 với $\hat q$); chính sách hành vi $b$ ε-tham lam, chính sách đích tham lam | — |
| 3 | E02 | Thuật toán Q-LEARNING-BÁN-GRADIENT | Thuật toán 07.27: dòng đổi so với Thuật toán 07.23 được tô: `MỤC-TIÊU-CỰC-ĐẠI(r, s', w, γ)`, không cần $A'$ trước khi cập nhật; chi phí $O(d\lvert\mathcal A\rvert)$ mỗi chuyển | — |
| 4 | E03 | Chạy tay trên hai lượt, cột Sarsa | bảng như D06, thêm cột Sarsa: lượt 1 khác từ $t=2$: $Y_2=2+\tfrac12\max(\tfrac54;1)=\tfrac{21}8$ so với $\tfrac52$, $w=(\tfrac58;\tfrac{33}{32})$; cuối lượt 1 cả hai $(\tfrac58;-5)$; lượt 2: Q-learning $(\tfrac{51}{64};-5)$, Sarsa $(\tfrac3{32};-5)$; tham lam: chậm ở cả hai | — |
| 5 | E04 | Điểm dừng khi học khác chính sách | Ví dụ 07.18: hành vi ε-tham lam quanh $\pi_{\mathrm{ch}}$ ($\varepsilon=\tfrac12$): $w=(\tfrac75;-\tfrac{19}{36})\approx(1{,}4;-0{,}528)$; hành vi $\pi_{\mathrm{deu}}$: $w=(\tfrac54;-\tfrac{179}{112})\approx(1{,}25;-1{,}598)$; cả hai nhất quán (tham lam $\pi_{\mathrm{ch}}$); so Sarsa $(1{,}019;-0{,}885)$; "Bảo đảm:" Định lý 06.24 chỉ cho bảng; với xấp xỉ tuyến tính, kết quả đã biết cần điều kiện chặt về phân bố mẫu (Melo và cộng sự 2008, qua Szepesvári §4.3.2) | — |
| 6 | E05 | Mảnh hai trạng thái phân kỳ | Mệnh đề 07.28 (Sutton và Barto §11.2, tr. in 260–261): hai trạng thái, đặc trưng $1$ và $2$, chuyển $s_1\to s_2$ thưởng $0$ là chuyển duy nhất được cập nhật; $\delta=(2\gamma-1)w$, $w_{n+1}=[1+\alpha(2\gamma-1)]w_n$; phân kỳ khi $\gamma>\tfrac12$ với mọi $\alpha>0$, $w_0\ne0$; Ví dụ 07.19: $\alpha=\tfrac14$, $\gamma=\tfrac34$: $w=1,\tfrac98,\tfrac{81}{64},\tfrac{729}{512}$; vượt $10$ sau $20$ cập nhật | `two-state-offpolicy.svg` (vẽ lại, nhãn $w$ và $2w$) |
| 7 | E06 | Vì sao mảnh này phân kỳ | chỉ chuyển $s_1\to s_2$ được cập nhật vì hành vi chọn hành động mà chính sách đích không chọn ($\rho=0$ ở chuyển khác, Sutton và Barto tr. in 260–261); theo chính sách, chuyển ra khỏi $s_2$ (về kết thúc, thưởng $0$) cũng được cập nhật: với hai chuyển cùng tần suất, $\mathbf A=\tfrac12(1-2\gamma)+\tfrac12\cdot4=\tfrac74>0$, ổn định; xe đua: với $x=(1;2)$, $\gamma=\tfrac12$, mỗi loại chuyển góp vào $\mathbf A$ một số dương ($\tfrac12$, $\tfrac14$, $\tfrac52$, $4$), nên mọi phân bố cập nhật cho $\mathbf A>0$: xe đua không phân kỳ (quyết định KN 4) | — |
| 8 | E07 | Bộ ba bất ổn | Định nghĩa 07.29 (đầy đủ tầng): ba yếu tố cùng có mặt: xấp xỉ hàm (tham số dùng chung), bootstrap (mục tiêu chứa $w$), học khác chính sách (phân bố cập nhật khác phân bố của chính sách đích); khi đủ ba, $\mathbf A$ có thể không xác định dương và $w$ có thể phân kỳ (Sutton và Barto §11.3, tr. in 264); "Trực quan." một dòng: lời hứa của mục tiêu bootstrap không được kiểm lại ở trạng thái kế | `deadly-triad.svg` (vẽ lại: ba vòng, vùng giao tô; nhãn ≤ 5 âm tiết) |
| 9 | E08 | Bộ ba bất ổn: ví dụ và phi ví dụ | bảng `Thuật toán \| Xấp xỉ hàm \| Bootstrap \| Khác chính sách \| Bảo đảm`: Q-learning bán gradient trên mảnh hai trạng thái: có, có, có: phân kỳ; Baird: TD(0) bán gradient khác chính sách, phân kỳ với mọi $\alpha>0$ (Sutton và Barto tr. in 261–262, chỉ kết quả); phi ví dụ 1: Q-learning dạng bảng (không xấp xỉ hàm): Định lý 06.24; phi ví dụ 2: TD(0) bán gradient theo chính sách: Định lý 07.19; phi ví dụ 3: Monte Carlo gradient (không bootstrap): gradient thật; liên hệ thực tế: DQN có đủ ba yếu tố (Bài 08) | — |
| 10 | E09 | Câu hỏi: nhận ra bộ ba bất ổn | "Thuật toán nào có đủ ba yếu tố?" Phương án: Q-learning dạng bảng (nghĩ "Q-learning là khác chính sách" là đủ) / TD(0) bán gradient theo chính sách / Q-learning bán gradient với hành vi ε-tham lam / Monte Carlo gradient; lời giải: Q-learning bán gradient | — |
| 11 | E10 | Bài tập: mảnh hai trạng thái | đề Bài tập 07.6 (tổng hợp): hệ số, số cập nhật để vượt $10$, thêm chuyển theo chính sách | — |
| 12 | E11 | Bài tập: mảnh hai trạng thái, lời giải | lời giải từng bước hiện dần: $1+\tfrac14(2\cdot\tfrac34-1)=\tfrac98$; $(\tfrac98)^{19}\approx9{,}37$, $(\tfrac98)^{20}\approx10{,}55$; theo chính sách $\mathbf A=\tfrac74>0$, hệ số kỳ vọng $1-\tfrac14\cdot\tfrac74=\tfrac9{16}$; với $\gamma=\tfrac12$ hệ số bằng $1$ | — |

- **Câu vào:** "Sarsa học giá trị của chính sách đang thăm dò." **Câu ra** (E11): "Đủ ba yếu tố thì không có bảo đảm; Bài 08 cần mạng sâu ổn định hơn."
- **Câu hỏi:** E09. Hiểu lầm có nguồn: Sutton và Barto tr. in 263 nêu phản ví dụ cho Q-learning với xấp xỉ hàm, trái với kết luận dạng bảng.
- **Ví dụ của mạch** (NT23): Q-learning bán gradient trên lượt 1, lượt 2 (E03); ví dụ phân kỳ là mảnh hai trạng thái (E05, E11).
- **Khái niệm:** bộ ba bất ổn (đầy đủ, E07–E08 cùng E09); phản ví dụ Baird (phụ, chỉ kết quả).
- **Ghi chú:** `## 5. Q-learning bán gradient và bộ ba bất ổn` (≈ 1 600 từ):
  - đoạn mở (≈ 80);
  - `### 5.1 Q-learning bán gradient` (≈ 550): Định nghĩa 07.26, Thuật toán 07.27, Ví dụ 07.17 (chạy tay, cột Sarsa), Ví dụ 07.18 (điểm dừng);
  - `### 5.2 Phân kỳ khi học khác chính sách` (≈ 400): Mệnh đề 07.28 có chứng minh, Ví dụ 07.19, đoạn vì sao xe đua không phân kỳ;
  - `### 5.3 Bộ ba bất ổn` (≈ 450 + khối fold `q_learning_semi_gradient`): Định nghĩa 07.29, Ví dụ 07.20 (ví dụ, ba phi ví dụ, liên hệ thực tế), Nhận xét 07.30 (đọc đúng khẳng định: điều kiện đủ để có nguy cơ, không phải định lý phân kỳ; bỏ yếu tố nào mất gì; giới hạn mở Bài 08);
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: §5.1 (744 → 550), §5.2 (1 090 → 850; Ví dụ 07.15 cũ $\gamma=0{,}9$, $\alpha=0{,}1$ thay bằng $\alpha=\tfrac14$, $\gamma=\tfrac34$; Nhận xét 07.39 cũ giữ ý); §6 (504: bỏ, một câu phạm vi vào Nhận xét 07.30).

### Mạch 6. Tổng kết (mã `L07-F`, 7 trang)

Trang tiêu đề `L07-F00`, `id="mach-6"`: "6." + h2 "Tổng kết" + `p.strand-keys strand-keys-list`, ba cụm:
- một khung cập nhật bán gradient với bốn mục tiêu
- giả thiết theo chính sách của các bảo đảm hội tụ
- đặc trưng quyết định sai số tốt nhất và chính sách đạt được

Không khái niệm mới (TB32, NT15); fragment được dùng (NT-RL-15(c)).

| # | Mã | Tiêu đề | Nội dung chính |
|---|---|---|---|
| 1 | F00 | (tiêu đề mạch) | sơ đồ neo đủ hai hàng, mỗi khối một dòng giới hạn |
| 2 | F01 | Kết quả chính | bảng `Kết quả \| Giả thiết không được bỏ \| Công thức hoặc thuật toán`: Hệ quả 07.4, Mệnh đề 07.8, Định lý 07.12, Hệ quả 07.16, Mệnh đề 07.18, Định lý 07.19, Mệnh đề 07.28 (trần 80) |
| 3 | F02 | Bốn phương pháp | bảng `Phương pháp \| Mục tiêu \| Dữ liệu dùng \| Bảo đảm \| Giới hạn`: Monte Carlo gradient, TD(0) bán gradient, Sarsa bán gradient, Q-learning bán gradient (trần 80) |
| 4 | F03 | Vấn đề trung tâm | câu trả lời có điều kiện cho cả bài; nguồn ở ghi chú diễn giả |
| 5 | F04 | Câu hỏi tự kiểm tra | "Câu hỏi: trả lời và nêu kết quả đã dùng." + 3 câu ngắn (bảng là trường hợp riêng nào; vì sao TD không là gradient; ba yếu tố của bộ ba) |
| 6 | F05 | Bài tập về nhà | bảng `Mục \| Bài tập` theo mạch cấp kiến thức cuối (mục 7); dòng "Ghi chú bài giảng · Bài tập" |
| 7 | F06 | Tài liệu tham khảo | Sutton và Barto §9.1–9.6, §10.1, §11.1–11.3, §16.2, §16.4, §16.5; Tsitsiklis và Van Roy (1997); Szepesvári (2010); Ipek và cộng sự (2008); Samuel (1959); Bellemare và cộng sự (2013); deck nguồn; một dòng nối Bài 08: mạng sâu có đủ bộ ba bất ổn, cần bộ nhớ phát lại và mạng mục tiêu |

- **Ghi chú:** `## Tình huống áp dụng và ứng dụng` (≈ 700), `## Tóm tắt chương` (≈ 450), `## Bài tập củng cố` (≈ 800), mục 4.

### Tổng số trang và thời gian

| Mạch | Trang | Phút (dự kiến) |
|---|---:|---:|
| 1. Mở đầu | 10 | 14 |
| 2. Dự đoán: sai số giá trị và Monte Carlo gradient | 16 | 30 |
| 3. TD(0) bán gradient và điểm cố định chiếu | 14 | 28 |
| 4. Điều khiển: Sarsa bán gradient | 11 | 20 |
| 5. Q-learning bán gradient và bộ ba bất ổn | 12 | 20 |
| 6. Tổng kết | 7 | 8 |
| **Tổng** | **70** | **120** |

70 ≤ 72. Dự phòng 2 trang cho tách trang vượt mật độ ở G4–G5 (ứng viên: B12, C09, C11, D08). Nếu cần thêm, gộp B13 vào B12 trước khi vượt 72.

### Bảng khái niệm (GC-RL-23, NT-RL-19; storyboard chép và điền đủ cột)

| Khái niệm | Tầng | Trang | Ví dụ | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Liên hệ thực tế (nguồn) |
|---|---|---|---|---|---|---|
| hàm giá trị tuyến tính | đầy đủ | B01–B03, B14 | $x=(1;2)$, $w=-1$: $\hat v=(-1;-2)$; đặc trưng chỉ thị; gộp $x=(1;1)$ | $\max(0;w\,x(s))$ (không tuyến tính theo $w$, gradient không là $x(s)$ cố định) | bảng tra và gộp trạng thái là trường hợp riêng | notebook Lunar Lander, Fourier $d=156$; cờ đam của Samuel (Sutton và Barto tr. in 426) |
| vectơ đặc trưng | gọn (GC-RL-23 dòng 101) | B01–B02 | mức nóng $(1;2)$; chỉ thị $e_s$ | đặc trưng đổi theo $w$ trong lúc học (không cố định) | cột của $\Phi$; quyết định $\Sigma_\mu$ | mã hóa ô xếp 32 lưới của bộ điều khiển bộ nhớ (§16.4, tr. in 434) |
| khái quát hóa (mức lan) | gọn | B03 | cập nhật ở Mát đổi $\hat v(\mathrm N)$ thêm $\tfrac78$ | đặc trưng chỉ thị: $x(\mathrm M)^\top x(\mathrm N)=0$, không lan | hệ quả của tham số dùng chung | tùy chọn |
| phân bố ghé theo lượt $\mu$ | gọn | B04 | $\eta=(6;2)$, $\mu=(\tfrac34;\tfrac14)$ | trọng số đều $(\tfrac12;\tfrac12)$: không phải tần suất ghé (đây cũng là trọng số của lần ghé đầu, mục 8 rủi ro 1) | trọng số của $\overline{\mathrm{VE}}$ và của $D$ trong $\mathbf A$ | bước ngẫu nhiên 1 000 trạng thái (Ví dụ 9.1, tr. in 203–204) |
| sai số giá trị $\overline{\mathrm{VE}}$ | đầy đủ | B05–B07 | $\overline{\mathrm{VE}}(0)=\tfrac{2196}{289}$, $\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{13068}{2023}$ | sai số cực đại $\max_s\lvert v_\pi-\hat v\rvert=\tfrac{396}{119}$ (không trọng số ghé) | Monte Carlo gradient cực tiểu nó; TD không | ví dụ 9.1 của Sutton và Barto |
| cập nhật bán gradient | đầy đủ | C02–C03, C12 | $\delta_1x(\mathrm N)=\tfrac12$ | gradient đầy đủ $\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]=\tfrac38$; Monte Carlo gradient (mục tiêu không chứa $w$) | khung chung của TD, Sarsa, Q-learning với xấp xỉ hàm | cờ đam của Samuel (tr. in 427); notebook `td0_linear` |
| điểm cố định TD, toán tử Bellman chiếu | gọn | C07–C08 | $w_{\mathrm{TD}}=-\tfrac{36}{35}$; gộp: $0$ | $\Pi v_\pi=\Phi w_{\mathrm{MC}}$ (chiếu nghiệm đúng, không phải điểm cố định) | nghiệm của $\mathbf Aw=\mathbf c$; LSTD giải thẳng | notebook `lstd` |
| đặc trưng cặp | gọn | D02–D03 | $x(s)\otimes e_a$: $\hat q(\mathrm N,a)=2w_a$ | không có $w$ cho tham lam $=\pi_1$ | đặc trưng chỉ thị cặp là bảng $Q$ | mã hóa bốn khối của notebook Flappy Bird |
| bộ ba bất ổn | đầy đủ | E07–E08, E09 | Q-learning bán gradient trên mảnh hai trạng thái; Baird | Q-learning dạng bảng; TD theo chính sách; Monte Carlo gradient | mở Bài 08 | DQN (Bài 08); Sutton và Barto §11.3 |
| gộp trạng thái, mã hóa ô xếp, Fourier, phản ví dụ Baird | phụ | B02, A09, E08 | — | — | — | — |
| lần ghé, mục tiêu TD, ε-tham lam, chính sách hành vi và đích | nhắc lại (Định nghĩa 05.3, 05.16, 06.5, 06.20) | A02, C01, D01, E01 | — | — | — | — |

## 3. Ví dụ chung: xe đua với một đặc trưng vô hướng (Bài 02–06; CS188, Klein và Abbeel)

KN đã chọn (điều phối viên xác nhận 2026-12-31): **xe đua** dưới chính sách chọn đều $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, lượt bắt đầu ở Mát, với **một** đặc trưng "mức nóng" $x(\mathrm M)=1$, $x(\mathrm N)=2$ cho dự đoán và $x(s,a)=x(s)\otimes e_a$ cho điều khiển. Lý do:
- $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$, $q_*$, $\pi_*$ và hai lượt đã có ở Bài 03–06, nên mọi $w$ học được so được với nghiệm đúng và với bảng của Bài 05–06;
- một tham số, hai trạng thái: đường $\{w\,x\}$ là một đường thẳng trong mặt phẳng $(v(\mathrm M),v(\mathrm N))$, nên phép chiếu, $v_\pi$, $\Phi w_{\mathrm{MC}}$, $\Phi w_{\mathrm{TD}}$ vẽ được trên một hình hai chiều với số đúng;
- $v_\pi$ không nằm trên đường đó ($\tfrac{-84/17}{24/17}=-\tfrac72\ne2$), nên $\overline{\mathrm{VE}}>0$, $w_{\mathrm{MC}}\ne w_{\mathrm{TD}}$, và khác biệt Monte Carlo–TD có số;
- đặc trưng $1$ và $2$ trùng đặc trưng của mảnh hai trạng thái $w\to2w$ (Sutton và Barto §11.2), nên ví dụ phân kỳ của mạch 5 dùng cùng hình dạng $\hat v=w$, $\hat v=2w$;
- đặc trưng chỉ thị trên cùng xe đua cho lại đúng số của Ví dụ 05.10 và Ví dụ 06.11, 06.14 (cặp tổng quát–riêng có số);
- đặc trưng cặp $x(s)\otimes e_a$ không biểu diễn được $\pi_*=\pi_1$ làm chính sách tham lam: một phi ví dụ có số cho mệnh đề "đặc trưng quyết định chính sách đạt được".

Ví dụ phụ duy nhất: mảnh hai trạng thái của Sutton và Barto §11.2 (quyết định KN 4), vì xe đua với $\gamma=\tfrac12$ không phân kỳ dưới bất kỳ phân bố cập nhật nào (E06). Bỏ: chuỗi năm trạng thái A–E, hai trạng thái đặc trưng 1 và 2 với $\gamma=0{,}9$ của bản cũ, Ví dụ 07.5 cũ (Kronecker).

**Dữ liệu** (Ví dụ 03.1; xác suất chỉ dùng để tính nghiệm đúng, tác tử không đọc):

| $(s,a)$ | Kết quả | $r$ | $p$ |
|---|---|---:|---:|
| (Mát, chậm) | Mát | $1$ | $1$ |
| (Mát, nhanh) | Mát / Nóng | $2$ | $\tfrac12$ / $\tfrac12$ |
| (Nóng, chậm) | Mát / Nóng | $1$ | $\tfrac12$ / $\tfrac12$ |
| (Nóng, nhanh) | Quá nhiệt (kết thúc) | $-10$ | $1$ |

Dưới $\pi_{\mathrm{deu}}$: $P_\pi=\bigl(\begin{smallmatrix}3/4&1/4\\1/4&1/4\end{smallmatrix}\bigr)$ (hàng Nóng còn $\tfrac12$ vào kết thúc), $r_\pi=(\tfrac32;-\tfrac92)$.

**Các lượt** (như Bài 05–06; mọi lượt bắt đầu ở Mát):

| Lượt | Dãy | $G_0,G_1,\dots$ |
|---|---|---|
| lượt 1 (Ví dụ 02.2) | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $\tfrac74,-\tfrac12,-3,-10$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $-\tfrac12,-3,-10$ |

Tham số chạy tay: $w_0=0$, $\alpha=\tfrac14$ (cả bốn thuật toán), $\varepsilon=\tfrac12$ (điều khiển); kiểm trường hợp riêng với đặc trưng chỉ thị dùng $\alpha=\tfrac12$ của Bài 05–06 (mục 8, rủi ro 3). **Cho người viết ghi chú:** với $\alpha=\tfrac14$, bước cuối mỗi lượt (chuyển $\mathrm N\to\mathrm Q$) cho $w=-5$ bất kể $w$ trước đó, vì $\alpha\,x(\mathrm N)^2=1$ nên cập nhật khớp đúng mẫu cuối ($\hat v(\mathrm N)=2w=-10$); ghi chú phải nói rõ điều này ngay ở lượt chạy tay đầu tiên (Ví dụ 07.7), hoặc đổi sang $\alpha$ khác nếu số vẫn gọn; người viết tự chọn và ghi lý do vào `review-log.md` (rủi ro 2). Hai lượt khả dĩ dưới ε-tham lam theo $\hat q$ đang học: mỗi hành động có xác suất $\tfrac14$ hay $\tfrac34$ (hay $\tfrac12$ khi đồng hạng) ở mọi bước (`dieu_khien7.py`). Thứ tự $w$ cho điều khiển: $(w_{\mathrm{ch}};w_{\mathrm{nh}})$; bảng $\hat q$: $(\hat q(\mathrm M,\mathrm{ch});\hat q(\mathrm M,\mathrm{nh});\hat q(\mathrm N,\mathrm{ch});\hat q(\mathrm N,\mathrm{nh}))$.

**Bảng số** (phân số đúng; script ở `scratchpad/lec07/g1a/`):

| Đối tượng | Số | Dùng ở |
|---|---|---|
| nghiệm đúng | $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$; $v_*=(\tfrac72;\tfrac52)$; $v_{\pi_{\mathrm{ch}}}=(2;2)$; $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$ | A07, B05, D03 |
| phân bố ghé theo lượt | $h=(1;0)$, $\eta=(6;2)$ (giải $\eta_{\mathrm M}=1+\tfrac34\eta_{\mathrm M}+\tfrac14\eta_{\mathrm N}$, $\eta_{\mathrm N}=\tfrac14\eta_{\mathrm M}+\tfrac14\eta_{\mathrm N}$), độ dài trung bình $8$, $\mu=(\tfrac34;\tfrac14)$ | B04 |
| mức lan | cập nhật $\alpha e=\tfrac7{16}$ ở Mát: $\hat v(\mathrm M)$ $+\tfrac7{16}$, $\hat v(\mathrm N)$ $+\tfrac78$ | A08, B03 |
| $\overline{\mathrm{VE}}$ | $\overline{\mathrm{VE}}(0)=\tfrac{2196}{289}\approx7{,}599$; $\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{13068}{2023}\approx6{,}460$; $\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\tfrac{331056}{50575}\approx6{,}546$; tỉ số $\tfrac{76}{75}$ (chỉ nêu tỉ số; cận (9.14) không thế số vì là kết quả cho bài toán liên tục); sai số cực đại tại $w_{\mathrm{MC}}$: $\tfrac{396}{119}$ | B05–B07, C09, C11 |
| nghiệm cực tiểu | $\Sigma_\mu=\tfrac74$, $z_\mu=-\tfrac{24}{17}$, $w_{\mathrm{MC}}=-\tfrac{96}{119}\approx-0{,}807$, $\hat v=(-\tfrac{96}{119};-\tfrac{192}{119})$; $\nabla\overline{\mathrm{VE}}(w)=\tfrac72w+\tfrac{48}{17}$ ($\tfrac{48}{17}$ tại $0$, $0$ tại $w_{\mathrm{MC}}$, $-\tfrac{66}{85}$ tại $w_{\mathrm{TD}}$) | B07, B13 |
| trọng số đều (phi ví dụ của $\mu$) | cực tiểu với trọng số $(\tfrac12;\tfrac12)$: $-\tfrac{144}{85}\approx-1{,}694$, $\overline{\mathrm{VE}}_\mu=\tfrac{56628}{7225}\approx7{,}838$ | B06, Bài tập 07.2 |
| Monte Carlo gradient mọi lần ghé, $\alpha=\tfrac14$ | lượt 1: $(S,G,\hat v,e,w)$ = (M, $\tfrac74$, $0$, $\tfrac74$, $\tfrac7{16}$), (N, $-\tfrac12$, $\tfrac78$, $-\tfrac{11}8$, $-\tfrac14$), (M, $-3$, $-\tfrac14$, $-\tfrac{11}4$, $-\tfrac{15}{16}$), (N, $-10$, $-\tfrac{15}8$, $-\tfrac{65}8$, $-5$); lượt 2: (M, $-\tfrac12$, $-5$, $\tfrac92$, $-\tfrac{31}8$), (M, $-3$, $-\tfrac{31}8$, $\tfrac78$, $-\tfrac{117}{32}$), (N, $-10$, $-\tfrac{117}{16}$, $-\tfrac{43}{16}$, $-5$) | B08, B10 |
| Monte Carlo gradient lần ghé đầu, $\alpha=\tfrac14$ (phi ví dụ của vai trò $\mu$; Bài tập 07.2(d), 07.3; KN 3) | lượt 1: (M, $\tfrac74$, $e=\tfrac74$, $w=\tfrac7{16}$), (N, $-\tfrac12$, $e=-\tfrac{11}8$, $w=-\tfrac14$); lượt 2: (M, $-\tfrac12$, $e=-\tfrac14$, $w=-\tfrac5{16}$), (N, $-10$, $e=-\tfrac{75}8$, $w=-5$); điểm giới hạn $-\tfrac{144}{85}$ (trọng số lần ghé đầu $(\tfrac12;\tfrac12)$, vì mỗi lượt ghé cả Mát và Nóng) | rủi ro 1 |
| TD(0) bán gradient, $\alpha=\tfrac14$ | lượt 1: $(Y,\delta,w)$ = $(2;2;\tfrac12)$, $(\tfrac54;\tfrac14;\tfrac58)$, $(\tfrac{21}8;2;\tfrac98)$, $(-10;-\tfrac{49}4;-5)$; lượt 2: $(-\tfrac32;\tfrac72;-\tfrac{33}8)$, $(-\tfrac{17}8;2;-\tfrac{29}8)$, $(-10;-\tfrac{11}4;-5)$ | C01, C05 |
| bán gradient và gradient đầy đủ | lượt 1, $t=1$, $w=\tfrac12$: $\delta_1=\tfrac14$; hướng bán gradient $\delta_1x(\mathrm N)=\tfrac12$; hướng gradient đầy đủ $\delta_1[x(\mathrm N)-\gamma x(\mathrm M)]=\tfrac38$ | C03 |
| điểm cố định TD | $\mathbf A=\tfrac{35}{32}$, $\mathbf c=-\tfrac98$, $w_{\mathrm{TD}}=-\tfrac{36}{35}\approx-1{,}029$, $\hat v=(-\tfrac{36}{35};-\tfrac{72}{35})$; $T_\pi(\Phi w_{\mathrm{TD}})=(\tfrac67;-\tfrac{171}{35})$, chiếu được $-\tfrac{36}{35}$; đóng góp vào $\mathbf A$ theo cặp: (M,ch) $\tfrac12$, (M,nh) $\tfrac14$, (N,ch) $\tfrac52$, (N,nh) $4$ | C07–C09, E06 |
| đặc trưng khác (bài tập) | gộp $x=(1;1)$: $w_{\mathrm{MC}}=-\tfrac3{17}$, $w_{\mathrm{TD}}=0$, tỉ số $\overline{\mathrm{VE}}$ $\tfrac{244}{243}$; $x=(1;-1)$: $w_{\mathrm{MC}}=\tfrac{39}{17}$, $w_{\mathrm{TD}}=\tfrac{36}{13}$, $\mathbf A=\tfrac{13}{16}$, $\mathbf c=\tfrac94$, tỉ số $\tfrac{556}{507}$; chỉ thị: $w_{\mathrm{MC}}=w_{\mathrm{TD}}=v_\pi$, $\overline{\mathrm{VE}}=0$ | C08, Bài tập 07.4 |
| trường hợp riêng: đặc trưng chỉ thị, $\alpha=\tfrac12$ | TD(0): $(\tfrac{27}{16};-\tfrac{37}8)$ rồi $(\tfrac{93}{128};-\tfrac{117}{16})$ (= Ví dụ 05.10); Monte Carlo mọi lần ghé, bước hằng: $(-\tfrac{17}{16};-\tfrac{41}8)$ rồi $(-\tfrac{121}{64};-\tfrac{121}{16})$; Monte Carlo lần ghé đầu, bước hằng: $(\tfrac78;-\tfrac14)$ rồi $(\tfrac3{16};-\tfrac{41}8)$ | B02, C06, Bài tập 07.1 |
| bước cuối của lượt ($\alpha x(\mathrm N)^2=1$) | ở chuyển $\mathrm N\to\mathrm Q$: $w\leftarrow w+\alpha(-10-2w)\cdot2=(1-4\alpha)w-20\alpha$; $\alpha=\tfrac14$: $w=-5$ với mọi $w$ trước đó; $\alpha=\tfrac18$: $w=\tfrac w2-\tfrac52$ | B10, C05, Bài tập 07.3 |
| Sarsa bán gradient, $x(s)\otimes e_a$, $\alpha=\tfrac14$ | lượt 1: $(Y,\delta,w)$ = $(2;2;(0;\tfrac12))$, $(\tfrac54;\tfrac54;(\tfrac58;\tfrac12))$, $(\tfrac52;2;(\tfrac58;1))$, $(-10;-12;(\tfrac58;-5))$; lượt 2: $(-\tfrac32;-\tfrac{17}8;(\tfrac3{32};-5))$, $(-3;2;(\tfrac3{32};-\tfrac92))$, $(-10;-1;(\tfrac3{32};-5))$; tham lam chậm ở cả hai | D04, D06 |
| Q-learning bán gradient, $\alpha=\tfrac14$ | lượt 1 như Sarsa tới $t=1$; $t=2$: $Y=\tfrac{21}8$, $\delta=\tfrac{17}8$, $w=(\tfrac58;\tfrac{33}{32})$; $t=3$: $\delta=-\tfrac{193}{16}$, $w=(\tfrac58;-5)$; lượt 2: $Y=\tfrac{21}{16}$, $\delta=\tfrac{11}{16}$, $w=(\tfrac{51}{64};-5)$; $Y=\tfrac{179}{64}$, $\delta=\tfrac{499}{64}$, $w=(\tfrac{51}{64};-\tfrac{781}{256})$; $\delta=-\tfrac{499}{128}$, $w=(\tfrac{51}{64};-5)$ | E03 |
| trường hợp riêng: chỉ thị cặp, $\alpha=\tfrac12$ | Sarsa $(0;\tfrac32;\tfrac34;-5)$ rồi $(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$ (= Ví dụ 06.11); Q-learning $(0;\tfrac{27}{16};\tfrac34;-5)$ rồi $(\tfrac{59}{64};\tfrac{65}{32};\tfrac34;-\tfrac{15}2)$ (= Ví dụ 06.14) | D02, Bài tập 07.5 |
| lớp chính sách tham lam | $\hat q(s,\mathrm{nh})-\hat q(s,\mathrm{ch})=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$; chỉ $\pi_{\mathrm{ch}}$ ($v=(2;2)$) hay $\pi_{\mathrm{nh}}$ ($v=(-\tfrac23;-10)$); $\pi_1$ ($v_*$) không đạt | D03 |
| điểm dừng Sarsa, $\varepsilon=\tfrac12$ cố định | quanh $\pi_{\mathrm{ch}}$: phân bố cặp $(\tfrac58;\tfrac5{24};\tfrac18;\tfrac1{24})$, $w=(\tfrac{743}{729};-\tfrac{215}{243})\approx(1{,}019;-0{,}885)$, tham lam $\pi_{\mathrm{ch}}$: nhất quán; quanh $\pi_{\mathrm{nh}}$: không nhất quán; chỉ thị cặp: $q=(\tfrac{115}{57};\tfrac{119}{57};\tfrac{62}{57};-10)$ (= vòng 1 Ví dụ 06.6); hành vi $\pi_{\mathrm{deu}}$ (bài tập): $(\tfrac{67}{245};-\tfrac{571}{245})$ | D08 |
| điểm dừng Q-learning | hành vi ε-tham lam quanh $\pi_{\mathrm{ch}}$: $\mathbf A=\bigl(\begin{smallmatrix}5/8&0\\-5/32&3/8\end{smallmatrix}\bigr)$, $\mathbf c=(\tfrac78;-\tfrac5{12})$, $w=(\tfrac75;-\tfrac{19}{36})$, $\hat q=(\tfrac75;-\tfrac{19}{36};\tfrac{14}5;-\tfrac{19}{18})$, nhất quán; hành vi $\pi_{\mathrm{deu}}$: $w=(\tfrac54;-\tfrac{179}{112})$, nhất quán | E04 |
| mảnh hai trạng thái ($\alpha=\tfrac14$) | hệ số $1+\tfrac14(2\gamma-1)$: $\gamma=\tfrac12$: $1$; $\gamma=\tfrac34$: $\tfrac98$, $w=1,\tfrac98,\tfrac{81}{64},\tfrac{729}{512},\tfrac{6561}{4096}$, vượt $10$ ở $n=20$ ($\approx10{,}55$), $w_{30}\approx34{,}2$; $\gamma=\tfrac9{10}$: $\tfrac65$; theo chính sách (thêm $s_2\to$ kết thúc, cùng tần suất): $\mathbf A=\tfrac74$, hệ số kỳ vọng $\tfrac9{16}$ | E05, E06, E11 |
| mô phỏng kiểm (`mo_phong7.py`, hạt giống 0–2, 200 000 lượt) | Monte Carlo $\approx-0{,}75\ldots-0{,}82$; TD $\approx-0{,}99\ldots-1{,}04$; Sarsa $\approx(1{,}013\ldots1{,}021;-0{,}89)$; Q-learning $\approx(1{,}397;-0{,}53)$; hành vi $\pi_{\mathrm{deu}}$: Sarsa $(0{,}297;-2{,}294)$, Q-learning $(1{,}255;-1{,}569)$ | chỉ kiểm, không lên deck (mục 8, rủi ro 9) |

**Notebook** (số đã nhúng, từ ghi chú cũ; vai b đối chiếu lại): Lunar Lander dự đoán: chính sách $0{,}1$ ngẫu nhiên đều + bộ điều khiển viết tay, $2\,000$ lượt huấn luyện, $500$ kiểm tra, $\gamma=0{,}99$, cắt ở $1\,000$ bước; Fourier bậc 3 cộng hai cờ chân, $d=156$; $J_{\mathrm{kt}}$: $5\,797{,}1$ ($\hat v\equiv0$), $3\,021{,}2$ (hằng số), $1\,626{,}8$ (bảng $9\,216$ ô), $2\,190{,}1$ và $1\,855{,}2$ (Monte Carlo và TD một lượt), $1\,481{,}0$ (Monte Carlo theo lô), $1\,622{,}2$ (LSTD). Flappy Bird điều khiển: mã hóa bốn khối `four3`, $d=771$, $4\,000$ lượt, $\lVert w\rVert$ cuối $6{,}86$ (Q-learning) và $5{,}08$ (Sarsa); `poly2` ($d=48$): $\lVert w\rVert$ lớn nhất $1\,895{,}1$ (Q-learning) và $15{,}1$ (Sarsa) qua ba hạt giống.

**Ký hiệu và màu** (NT32, một đại lượng một màu trong cả deck, không chỉ dựa vào màu): `\tA` phần thưởng $r$, $R_{t+1}$; `\tB` hệ số chiết khấu $\gamma$; `\tC` mục tiêu cập nhật $Y_t$ (như Bài 05–06; Sutton và Barto (9.7) viết $U_t$, bảng ký hiệu ghi tương ứng); `\tD` giá trị ($\hat v$, $\hat q$, $v_\pi$). Đặc trưng $x$ và tham số $w$ không tô màu riêng, đánh dấu bằng `\underbrace`.

**Tên hàm** (ghi chú, deck, notebook): `TÍNH-LỢI-TỨC` ↔ `compute_returns` (Bài 05); `CẬP-NHẬT-GRADIENT` ↔ `gradient_step`; `MC-GRADIENT` ↔ `mc_gradient` (notebook Lunar Lander: `mc_linear`); `MỤC-TIÊU-TD` ↔ `td_target`; `TD0-BÁN-GRADIENT` ↔ `td0_semi_gradient` (notebook: `td0_linear`); `ĐẶC-TRƯNG-CẶP` ↔ `x_sa` (cả hai notebook); `CHỌN-ε-THAM-LAM` ↔ `epsilon_greedy_action` (Flappy Bird: `egreedy`); `SARSA-BÁN-GRADIENT` ↔ `sarsa_semi_gradient`; `MỤC-TIÊU-CỰC-ĐẠI` ↔ `max_target`; `Q-LEARNING-BÁN-GRADIENT` ↔ `q_learning_semi_gradient` (notebook: `train_linear` với cờ thuật toán). Notebook giữ tên cũ; bảng tương ứng ghi trong ghi chú ở mục "Cài đặt".

## 4. Kế hoạch cắt chữ (GC-RL-4, GC30)

Số đo bản hiện tại (`count_note_words.py 07`): raw 20 766, **prose 16 804**, toàn bộ ở phần chính (main 16 804, Đọc thêm 0, mã 0); cờ "GC-RL-4 main > 16000". Đo theo mục bằng cùng quy tắc đếm prose của `count_note_words.py`, cắt theo tiêu đề `##`/`###`. **Đích: phần chính ≈ 12 800 prose (khoảng 9 500–13 000, trần 16 000); Đọc thêm ≈ 2 350 (≤ 4 000); mã không tính.** Mỗi tiểu mục giữ trong ngân sách + 10%; người viết đo sau mỗi đợt 150 dòng.

| Mục mới | Lấy từ mục cũ (prose cũ) | Từ đích | Việc |
|---|---|---:|---|
| Đoạn dẫn, Mục tiêu, Tiên quyết, Bảng ký hiệu | đầu 32, Mục tiêu 269, Tiên quyết 577, Bảng ký hiệu 615 | 1 000 | viết lại; tiên quyết nhắc số hiệu mới của Bài 02–06 (mục 6.3; 27 dòng đã kiểm đúng), công cụ đại số tuyến tính (gradient của dạng bậc hai, ma trận xác định dương, chuẩn có trọng số), kết thúc bằng "**Câu hỏi ôn nhanh.**"; bảng ký hiệu ≤ 16 dòng, một dòng tương ứng ký hiệu Sutton và Barto ($\mathbf b\leftrightarrow\mathbf c$, $U_t\leftrightarrow Y_t$, $\mathbf X\leftrightarrow\Phi$); $\pi_b$ đổi thành $b$ |
| §1 Từ bảng tra đến hàm có tham số | §1 mở 330, §1.1 378 | 1 000 | viết mới quanh xe đua; giữ số Lunar Lander (Ví dụ 07.1); hai bài toán (Định nghĩa 07.1, 07.2); §1.3 ứng dụng có nguồn |
| §2 Dự đoán: sai số giá trị và Monte Carlo gradient | §1.2 840, §1.3 639, phần đặc trưng của §1.4 (≈ 300), §2 mở 48, §2.1 369, §2.2 696, §2.3 1 014 | 3 000 | Định nghĩa 07.1, 07.5 cũ viết lại theo khung GC-RL-23 (ví dụ, phi ví dụ, liên hệ thực tế); $J_\mu=\tfrac12\overline{\mathrm{VE}}$ bỏ (KN 2); Định nghĩa 07.6 cũ (ma trận đặc trưng) vào bảng ký hiệu; Ví dụ 07.2, 07.3, 07.7, 07.8 cũ thay bằng xe đua; Định lý 07.17 cũ (mẫu độc lập theo $\mu$) viết lại cho dữ liệu theo lượt; Bổ đề 07.16 cũ sang Đọc thêm; Nhận xét 07.18 thành một câu trong ý chứng minh |
| §3 TD(0) bán gradient và điểm cố định chiếu | §3 mở 40, §3.1 803, §3.2 1 660, §3.3 391 | 2 500 | Ví dụ 07.9–07.11 cũ ($\gamma=0{,}9$, $w_{\mathrm{TD}}=\tfrac{20}{19}$) thay bằng xe đua; Mệnh đề 07.20 cũ (độ chệch mục tiêu TD) thành một câu; Bổ đề 07.27, Mệnh đề 07.28 cũ (chuẩn $d_\pi$, bài toán liên tục) viết lại cho phân bố theo lượt và chuyển chứng minh sang Đọc thêm; Định lý 07.29 cũ viết lại, nhãn "Điều kiện áp dụng." bỏ (GC-RL-7) |
| §4 Điều khiển: Sarsa bán gradient | §4 mở 78, §4.1 496, §4.2 569, §4.3 516 | 1 500 | §4.3 (chuỗi năm trạng thái, Mệnh đề 07.32) bỏ; thêm tính chất "đặc trưng quyết định lớp chính sách tham lam" và Hệ quả 07.22; Nhận xét 07.34 cũ thành Nhận xét 07.25 với điểm dừng có số |
| §5 Q-learning bán gradient và bộ ba bất ổn | §5 mở 65, §5.1 744, §5.2 1 090, §6 mở 73, §6.1 170 | 1 600 | Ví dụ 07.15 cũ thay bằng $\alpha=\tfrac14$, $\gamma=\tfrac34$ (Bài 08 dẫn, mục 6.2); §6.1 (phạm vi) thành một đoạn trong Nhận xét 07.30; thêm đoạn "vì sao xe đua không phân kỳ" |
| Tình huống áp dụng và ứng dụng | 852 | 700 | Tình huống 07.1 (Lunar Lander dự đoán, giữ số đã nhúng, rút phần kiểm giả thiết thành danh sách ba dòng); Tình huống 07.2 (Flappy Bird, Q-learning tuyến tính với mã hóa bốn khối: giả thiết bị vi phạm có thật: khác chính sách, cột không độc lập, bước hằng) |
| Tóm tắt chương | 726 | 450 | 5–8 gạch có công thức và số (GC-RL-3), rồi "**Câu hỏi ôn cuối chương.**"; một câu nối ra Bài 08 |
| Bài tập củng cố | 259 + 120 + 412 | 800 | sáu bài mới trên xe đua và mảnh hai trạng thái (mục 7); Bài tập 07.1–07.19 cũ bỏ |
| Hướng dẫn đọc thêm và tài liệu tham khảo | 365 | 250 | nguồn có tệp; Tsitsiklis và Van Roy (1997), Bertsekas và Tsitsiklis (1996) ghi "dẫn qua Sutton và Barto" (G1b mục 3) |
| **Phần chính** | **16 804** | **≈ 12 800** | |

**Cắt hẳn** (không chuyển sang Đọc thêm):
- chuỗi năm trạng thái A–E (§4.3, Ví dụ 07.12–07.14 cũ, Mệnh đề 07.32 cũ, Bài tập trên nó) và hai trạng thái $\gamma=0{,}9$ (Ví dụ 07.11 cũ);
- §6.2 "Năm bước phân tích một quy tắc cập nhật" (331) và Ví dụ 07.16 cũ, Nhận xét 07.41 cũ: phần siêu nhận thức, không có trong nguồn (G1b G6);
- Mệnh đề 07.10 cũ (nhập nhằng) và Ví dụ 07.6 cũ: còn một câu ở Ví dụ 07.3 (hai trạng thái cùng đặc trưng thì cùng giá trị ước lượng, gộp $x=(1;1)$);
- Nhận xét 07.4 cũ (các lớp hàm khác): một câu ở §1.3, mạng nơ-ron thuộc Bài 08;
- nhãn "Điều kiện áp dụng." (GC-RL-7), nhãn "**Bước k**" trong chứng minh (GC-RL-20), các câu "Nhầm lẫn thường gặp" không nguồn (GC11), "sai lệch" cho sai số Monte Carlo (đổi thành "sai số");
- hình `chapter-map.svg` (nhãn "Mục k"), `five-state-features.svg`, `chain-strip-dc.svg`, `two-state-features.svg` (thay bằng hình xe đua).

**Đọc thêm** (`<!-- note-collapsed -->` + `## Đọc thêm: Ma trận của TD theo lượt, sai số lợi tức và đặc trưng thường dùng`, ≈ 2 350 từ):

| Tiểu mục | Nội dung | Từ |
|---|---|---:|
| $\mathbf A$ xác định dương với phân bố theo lượt | Mệnh đề 07.31: lập luận tổng cột của Sutton và Barto (tr. in 206–207) đặt cho $\eta=h+P_\pi^\top\eta$; không phát biểu cận sai số theo lượt (Sutton và Barto tr. in 208 chỉ nói có cận "hơi khác", nguồn Bertsekas và Tsitsiklis 1996 không có tệp) | 600 |
| Định lý hội tụ TD tuyến tính: giả thiết kỹ thuật | dạng liên tục (chuỗi ergodic, phân bố dừng); điều kiện của Tsitsiklis và Van Roy (1997) dẫn qua Sutton và Barto tr. in 206–208; vì sao cần theo chính sách (mạch 5) | 400 |
| Sai số lợi tức và sai số giá trị | Bổ đề 07.32: $\mathbb E_\mu[(G-\hat v(S,w))^2]=\overline{\mathrm{VE}}(w)+\mathbb E_\mu[\mathrm{Var}(G\mid S)]$ (Bổ đề 07.16 cũ; Sutton và Barto Bài tập 11.4 là `exercises.md` 07.12) | 350 |
| Dựng đặc trưng | đa thức, Fourier, mã hóa thô, mã hóa ô xếp (một lưới là gộp trạng thái; quy tắc $\alpha=\tfrac1{10n}$, Sutton và Barto tr. in 218), băm; Nhận xét 07.33: mã hóa bốn khối $(x;e_a;x\otimes e_a;1)$ của deck nguồn và notebook không đủ hạng cột (Nhận xét 07.9 cũ) | 700 |
| Phản ví dụ Baird và phản ví dụ Tsitsiklis–Van Roy | Nhận xét 07.34: kết quả, không tính tay (Sutton và Barto tr. in 261–263; (11.10)); phương pháp không ngoại suy ổn định (tr. in 264) | 300 |

## 5. Bảng thuật ngữ Việt–Anh (VP-RL-11: tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu)

| Tiếng Việt | Tiếng Anh | Lần đầu | Ghi chú |
|---|---|---|---|
| xấp xỉ hàm | function approximation | đoạn dẫn, A01 | tên bài |
| bảng tra; phương pháp dạng bảng | lookup table; tabular method | §1.1, A06 | |
| hàm giá trị có tham số; tham số (trọng số) | parameterized value function; parameters (weights) | Định nghĩa 07.1 | $w\in\mathbb R^d$; "trọng số" chỉ dùng cho $\mu$ để tránh hai nghĩa |
| khái quát hóa | generalization | §1.1, Mệnh đề 07.5 | |
| bài toán dự đoán với xấp xỉ hàm; bài toán điều khiển với xấp xỉ hàm | prediction / control with function approximation | Định nghĩa 07.1, 07.2 | |
| hàm giá trị tuyến tính | linear value function | Định nghĩa 07.3, A03 | |
| vectơ đặc trưng; đặc trưng; hàm cơ sở | feature vector; feature; basis function | Định nghĩa 07.3 | $x(s)$ |
| ma trận đặc trưng | feature matrix | Bảng ký hiệu | $\Phi$ (Sutton và Barto: $\mathbf X$) |
| đặc trưng chỉ thị | one-hot (indicator) features | Ví dụ 07.3, Hệ quả 07.4 | |
| gộp trạng thái | state aggregation | Ví dụ 07.3 | Sutton và Barto tr. in 203 |
| phân bố ghé theo lượt; phân bố theo chính sách | on-policy distribution (episodic) | Định nghĩa 07.6 | $\eta$: số bước trung bình ở $s$ trong một lượt |
| sai số giá trị | mean squared value error ($\overline{\mathrm{VE}}$) | Định nghĩa 07.7, A03 | không hệ số $\tfrac12$ |
| hệ phương trình chuẩn | normal equations | Mệnh đề 07.8 | $\Sigma_\mu w=z_\mu$ |
| gradient ngẫu nhiên | stochastic gradient descent (SGD) | §2.3 | |
| Monte Carlo gradient | gradient Monte Carlo | Thuật toán 07.10 | giữ "Monte Carlo" (tên riêng) |
| mục tiêu cập nhật | update target | Kiến thức tiên quyết | Định nghĩa 05.7, $Y_t$ |
| bán gradient; cập nhật bán gradient | semi-gradient; semi-gradient update | Định nghĩa 07.14, A03 | |
| gradient đầy đủ (của sai số TD bình phương) | full (residual) gradient | Ví dụ 07.9 | chỉ làm phi ví dụ |
| TD(0) bán gradient | semi-gradient TD(0) | Thuật toán 07.15 | |
| điểm cố định TD | TD fixed point | Định nghĩa 07.17 | $w_{\mathrm{TD}}$ |
| phép chiếu có trọng số | weighted projection | Định nghĩa 07.17 | $\Pi$ |
| toán tử Bellman chiếu; phương trình Bellman chiếu | projected Bellman operator; projected Bellman equation | Mệnh đề 07.18 | $\Pi T_\pi$ |
| xác định dương | positive definite | Định lý 07.19 | |
| bình phương tối thiểu TD (một câu) | least-squares TD (LSTD) | Nhận xét 07.20 | notebook `lstd` |
| đặc trưng cặp | state–action features | Định nghĩa 07.21 | $x(s)\otimes e_a$ |
| tích Kronecker | Kronecker product | Định nghĩa 07.21 | $\otimes$ |
| Sarsa bán gradient | semi-gradient Sarsa | Thuật toán 07.23 | |
| Q-learning bán gradient | semi-gradient Q-learning | Thuật toán 07.27 | |
| chính sách hành vi; chính sách đích | behavior policy; target policy | Kiến thức tiên quyết | Định nghĩa 06.20; $b$, $\pi$ |
| phân bố cập nhật | distribution of updates | §5.2 | Sutton và Barto tr. in 258 |
| bộ ba bất ổn | deadly triad | Định nghĩa 07.29, A03 | |
| bootstrap (mục tiêu dùng ước lượng hiện tại) | bootstrapping | Kiến thức tiên quyết | Định nghĩa 05.16 |
| phản ví dụ Baird | Baird's counterexample | Ví dụ 07.20, Đọc thêm | |
| mã hóa ô xếp; mã hóa thô; cơ sở Fourier; đa thức | tile coding; coarse coding; Fourier basis; polynomial features | §1.3 (một câu), Đọc thêm | |
| mã hóa bốn khối | four-block encoding | Tình huống 07.2, Đọc thêm | tên của học phần, không phải thuật ngữ chuẩn; nói rõ là tên đặt cho mã hóa của notebook |
| lượt bị cắt ngắn; trạng thái kết thúc | truncated episode; terminal state | Kiến thức tiên quyết | Định nghĩa 02.3 |

## 6. Bảng số hiệu cũ → mới

### 6.1 Khối có số (một bộ đếm cho Định nghĩa/Định lý/Mệnh đề/Bổ đề/Hệ quả/Nhận xét/Thuật toán)

| Mới | Khối | Mục | Cũ |
|---|---|---|---|
| Định nghĩa 07.1 | Bài toán dự đoán với xấp xỉ hàm | §1.2 | phần bài toán của 07.5 |
| Định nghĩa 07.2 | Bài toán điều khiển với xấp xỉ hàm | §1.2 | mới |
| Định nghĩa 07.3 | Hàm giá trị tuyến tính, vectơ đặc trưng | §2.1 | 07.1 |
| Hệ quả 07.4 | Đặc trưng chỉ thị cho lại bảng tra (trường hợp riêng) | §2.1 | 07.3 |
| Mệnh đề 07.5 | Một cập nhật lan theo tích vô hướng đặc trưng | §2.1 | 07.2 |
| Định nghĩa 07.6 | Phân bố ghé theo lượt | §2.2 | phần $\mu$ của 07.5 |
| Định nghĩa 07.7 | Sai số giá trị $\overline{\mathrm{VE}}$ | §2.2 | 07.5 (bỏ $J_\mu=\tfrac12\overline{\mathrm{VE}}$) |
| Mệnh đề 07.8 | Nghiệm cực tiểu của sai số giá trị tuyến tính | §2.2 | phần $w_{\mathrm{MC}}$ của 07.17 |
| Mệnh đề 07.9 | Lợi tức là mục tiêu không chệch; cập nhật Monte Carlo là bước gradient ngẫu nhiên | §2.3 | 07.12, 07.13, 07.14 |
| Thuật toán 07.10 | MC-GRADIENT | §2.3 | 07.15 |
| Nhận xét 07.11 | Cài đặt Monte Carlo gradient | §2.4 | mới |
| Định lý 07.12 | Hội tụ của Monte Carlo gradient tuyến tính | §2.5 | 07.17 (viết lại cho dữ liệu theo lượt) |
| Nhận xét 07.13 | Chi phí và phương sai của Monte Carlo gradient | §2.5 | 07.18, một câu của 07.11 |
| Định nghĩa 07.14 | Mục tiêu TD, sai số TD và cập nhật bán gradient | §3.1 | 07.19, 07.21 |
| Thuật toán 07.15 | TD0-BÁN-GRADIENT | §3.2 | 07.22, 07.23 (kết thúc, cắt ngắn vào listing) |
| Hệ quả 07.16 | Đặc trưng chỉ thị: TD(0) bán gradient là TD(0) dạng bảng | §3.2 | mới |
| Định nghĩa 07.17 | Phép chiếu có trọng số, ma trận $\mathbf A$, vectơ $\mathbf c$, điểm cố định TD | §3.3 | 07.24 |
| Mệnh đề 07.18 | Hướng cập nhật trung bình; điểm cố định TD là điểm cố định của $\Pi T_\pi$ | §3.3 | 07.25, 07.26 |
| Định lý 07.19 | Hội tụ của TD(0) bán gradient tuyến tính | §3.4 | 07.29 (viết lại cho bài toán theo lượt; phát biểu 07.28 vào kết luận (a)) |
| Nhận xét 07.20 | So sánh Monte Carlo gradient và TD(0) bán gradient; cận (9.14) trích dẫn | §3.4 | 07.30, một câu của 07.20 |
| Định nghĩa 07.21 | Đặc trưng cặp; chính sách ε-tham lam theo $\hat q$ | §4.1 | 07.31 |
| Hệ quả 07.22 | Đặc trưng chỉ thị cặp: Sarsa và Q-learning bán gradient là bản dạng bảng | §4.1 | mới |
| Thuật toán 07.23 | SARSA-BÁN-GRADIENT | §4.2 | 07.33 |
| Nhận xét 07.24 | Cài đặt điều khiển với đặc trưng cặp | §4.3 | mới |
| Nhận xét 07.25 | Điểm dừng, bảo đảm và chi phí của Sarsa bán gradient | §4.3 | 07.34 |
| Định nghĩa 07.26 | Mục tiêu Q-learning với xấp xỉ hàm | §5.1 | 07.35 |
| Thuật toán 07.27 | Q-LEARNING-BÁN-GRADIENT | §5.1 | 07.36 |
| Mệnh đề 07.28 | Phân kỳ trên mảnh hai trạng thái | §5.2 | 07.37 |
| Định nghĩa 07.29 | Bộ ba bất ổn | §5.3 | 07.38 |
| Nhận xét 07.30 | Đọc đúng khẳng định về bộ ba bất ổn; phạm vi các bảo đảm | §5.3 | 07.39, 07.40 |
| Mệnh đề 07.31 | $\mathbf A$ xác định dương với phân bố theo lượt | Đọc thêm | 07.27, 07.28 (bản liên tục) |
| Bổ đề 07.32 | Sai số lợi tức bằng sai số giá trị cộng phương sai | Đọc thêm | 07.16 |
| Nhận xét 07.33 | Đặc trưng thường dùng; mã hóa bốn khối không đủ hạng cột | Đọc thêm | 07.4, 07.7, 07.8, 07.9 |
| Nhận xét 07.34 | Phản ví dụ Baird và phản ví dụ Tsitsiklis–Van Roy | Đọc thêm | mới |

Bỏ: 07.6 (ma trận đặc trưng: vào bảng ký hiệu), 07.10 (nhập nhằng: một câu ở Ví dụ 07.3), 07.11 (sai số xấp xỉ và sai số ước lượng: một câu ở Nhận xét 07.13), 07.20 (độ chệch mục tiêu TD: một câu ở Nhận xét 07.20), 07.32 (chuỗi năm trạng thái), 07.41 (năm bước phân tích).

**Ví dụ** (bộ đếm riêng): 07.1 Lunar Lander, bảng $9\,216$ ô (cũ 07.1); 07.2 xe đua với một tham số (mới); 07.3 đặc trưng: ví dụ và phi ví dụ (cũ 07.4, 07.6); 07.4 mức lan trên xe đua (cũ 07.2); 07.5 phân bố ghé và sai số giá trị trên xe đua (mới; thay 07.7 cũ); 07.6 một cập nhật Monte Carlo gradient (cũ 07.8); 07.7 chạy tay MC-GRADIENT (mới); 07.8 một cập nhật TD bán gradient (cũ 07.9); 07.9 bán gradient và gradient đầy đủ (mới); 07.10 chạy tay TD0-BÁN-GRADIENT (mới); 07.11 điểm cố định TD trên xe đua (thay 07.10, 07.11 cũ); 07.12 sai số giá trị của hai nghiệm (mới); 07.13 đặc trưng cặp và lớp chính sách tham lam (mới); 07.14 một cập nhật Sarsa bán gradient (mới); 07.15 chạy tay SARSA-BÁN-GRADIENT (mới; số 07.15 cũ là ví dụ phân kỳ, xem 6.2); 07.16 điểm dừng của Sarsa (mới); 07.17 chạy tay Q-LEARNING-BÁN-GRADIENT cạnh Sarsa (mới); 07.18 điểm dừng của Q-learning (mới); 07.19 số của mảnh hai trạng thái (cũ 07.15); 07.20 bộ ba bất ổn: ví dụ và phi ví dụ (mới). Bỏ: cũ 07.3, 07.5, 07.12–07.14, 07.16. **Tình huống** 07.1 (Lunar Lander), 07.2 (Flappy Bird) giữ số.

### 6.2 Tham chiếu "07.k" trong Bài 08–13 (39 dòng; Bài 09 chỉ một chỗ dẫn mục notebook, Bài 11–13, `index.html` không có)

Ánh xạ dùng chung: Định nghĩa 07.1 → 07.3; Mệnh đề 07.2 → 07.5; Định nghĩa 07.19 → 07.14; Định nghĩa 07.21 → 07.14; Thuật toán 07.22 → 07.15; Định lý 07.29 → 07.19; Định nghĩa 07.35 → 07.26; Thuật toán 07.36 → 07.27; Mệnh đề 07.37 → 07.28; Định nghĩa 07.38 → 07.29; Nhận xét 07.39 → 07.30; Ví dụ 07.1 → 07.1; Ví dụ 07.15 → 07.19.

| Tệp | Dòng | Số cũ → số mới |
|---|---|---|
| `2627-1/lecture-08-deep-q-learning.html` | 39 | Đ 07.35 → 07.26; MĐ 07.37 → 07.28; Đ 07.38 → 07.29 |
| | 108 | MĐ 07.2 → 07.5 |
| | 126 | Đ 07.1 → 07.3 |
| | 148 | MĐ 07.37 → 07.28 (hai chỗ); Đ 07.21 → 07.14 |
| | 167 | Đ 07.19 → 07.14 (cùng dòng có 07.35 → 07.26) |
| | 277 | Đ 07.35 → 07.26 |
| | 517 | MĐ 07.37 → 07.28 (hai chỗ); Ví dụ 07.15 → 07.19 (số khác, xem dưới) |
| | 565 | Đ 07.38 → 07.29 |
| | 576 | Đ 07.35 → 07.26; TT 07.36 → 07.27 |
| | 585 | MĐ 07.37 → 07.28 |
| `2627-1/materials/lec-08/lecture-note.md` | 33 | Đ 07.35 → 07.26 |
| | 34 | MĐ 07.37 → 07.28 (hai chỗ); Đ 07.38 → 07.29 |
| | 72 | MĐ 07.37 → 07.28 |
| | 83 | Đ 07.35 → 07.26 |
| | 109 | Ví dụ 07.1 → 07.1 (giữ) |
| | 118 | MĐ 07.2 → 07.5 |
| | 158 | Đ 07.1 → 07.3 |
| | 235 | Đ 07.21 → 07.14 |
| | 246 | MĐ 07.37 → 07.28 |
| | 627 | Đ 07.35 → 07.26 |
| | 992 | Đ 07.38 → 07.29; MĐ 07.37 → 07.28 |
| | 1038 | Đ 07.38 → 07.29 |
| | 1046 | MĐ 07.37 → 07.28 |
| | 1059 | Đ 07.38 → 07.29; MĐ 07.37 → 07.28 |
| | 1063, 1069, 1115 | ĐL 07.29 → 07.19 (giả thiết đổi: bản mới phát biểu cho bài toán theo lượt; câu dẫn của Bài 08 nói "giả thiết theo chính sách" vẫn đúng) |
| | 1074, 1076 | NX 07.39 → 07.30 |
| | 1152 | Đ 07.35 → 07.26; TT 07.36 → 07.27 |
| | 1165 | TT 07.36 → 07.27 |
| | 1179 | Đ 07.38 → 07.29; MĐ 07.37 → 07.28 |
| | 1184 | MĐ 07.37 → 07.28 |
| | 1603 | Đ 07.1 → 07.3; Đ 07.21 → 07.14; Đ 07.35 → 07.26; Đ 07.38 → 07.29; MĐ 07.2 → 07.5; MĐ 07.37 → 07.28; ĐL 07.29 → 07.19; TT 07.36 → 07.27; NX 07.39 → 07.30; Ví dụ 07.1 giữ |
| `2627-1/materials/lec-10/lecture-note.md` | 25 | Đ 07.19, 07.21 → 07.14 (gộp thành một số); TT 07.22 → 07.15 |
| | 545 | Đ 07.19 → 07.14 |
| | 625 | Đ 07.21 → 07.14 |
| | 649 | TT 07.22 → 07.15 |
| | 704 | Đ 05.16 và 07.19 → Đ 05.16 và 07.14 |
| `2627-1/materials/lec-08/thuc-hanh-dqn-cartpole-lunarlander-flappybird.ipynb` | ô 64, 96 | Đ 07.38 → 07.29; NX 07.39 → 07.30 |
| | ô 93, 94 | NX 07.39 → 07.30 |
| `2627-1/materials/lec-09/lecture-note.md` | 417 | "Bài thực hành Flappy Bird của Bài 07 (mục 13)": số mục notebook, không đổi |

`lec-10` dòng 2902 "07.06347" là số, không phải chỗ dẫn. **Lưu ý cho G6:** Bài 08 dòng 517 (deck) và dòng 1090–1119 (ghi chú) tính lại mảnh hai trạng thái với $\alpha=0{,}1$, $\gamma=0{,}9$ (hệ số $1{,}08$) trên dữ liệu tự nêu; Ví dụ 07.19 mới dùng $\alpha=\tfrac14$, $\gamma=\tfrac34$ (hệ số $\tfrac98$). Câu dẫn "Ví dụ 07.15" của Bài 08 đổi thành "Mệnh đề 07.28" (công thức chung theo $\alpha$, $\gamma$), giữ số $1{,}08$ của Bài 08 (mục 8, rủi ro 6). Tên khối cũng đổi ở vài chỗ: Định nghĩa 07.19 và 07.21 cũ gộp thành Định nghĩa 07.14, nên "Định nghĩa 07.19 và 07.21" thành "Định nghĩa 07.14".

### 6.3 Tham chiếu 01.k–06.k trong Bài 07 hiện có (27 dòng; để kiểm khi viết lại)

Đã kiểm bằng `grep '^::: '` trên ghi chú mới của Bài 02–06 (G1b G9 kiểm độc lập bằng `check_refs.py`, 40 chỗ, cùng kết luận): mọi số còn tồn tại và đúng nghĩa; Định lý 04.18 có phần (c), Mệnh đề 05.20 có phần (b), Mệnh đề 02.10 có phần (a). Không cần đổi số; người viết ghi chú mới dẫn lại theo bảng dưới khi dùng.

| Dòng (ghi chú cũ) | Chỗ dẫn | Ghi chú |
|---|---|---|
| 23 | Đ 02.9, 02.14, 02.15; MĐ 02.10(a); MĐ 03.3; Đ 03.14; HQ 03.18; ĐL 04.18(c) | giữ |
| 24 | Đ 03.8, MĐ 03.9, ĐL 03.10, Đ 04.1, 04.2, MĐ 04.3, HQ 04.5 | giữ; tiên quyết của §3 |
| 25 | Đ 03.8 | giữ |
| 27 | Đ 05.3, 05.7, 05.16; TT 05.9, 05.18 | giữ; thêm "biến thể mọi lần ghé, dòng 2.3 của Thuật toán 05.9" và Nhận xét 05.14 (bước học hằng) |
| 28 | ĐL 05.23, NX 05.14, Đ 06.17 | giữ |
| 29 | Đ 06.5, 06.13, 06.20, 06.21 | giữ |
| 30 | Đ 06.27 | giữ; nằm ở Đọc thêm của Bài 06, chỉ dùng trong Đọc thêm của Bài 07 |
| 31 | Đ 06.11, 06.17; ĐL 06.18, 06.24 | giữ |
| 90, 1319, 1384, 1467 | ĐL 06.24 | giữ |
| 526 | Đ 02.14 | giữ |
| 611 | Đ 05.3 | giữ |
| 613 | MĐ 05.26 | ghi chú mới không dùng (theo lô ngoài phạm vi chính) |
| 678 | ĐL 05.12, 05.13 | giữ nếu §2.3 dẫn lợi tức không chệch |
| 734 | Đ 05.16 | giữ |
| 788 | ĐL 03.5 | giữ (co của $T_\pi$) |
| 791 | MĐ 05.20(b) | giữ |
| 879 | HQ 04.5 | giữ |
| 1080 | NX 05.22 | giữ |
| 1105 | NX 06.3, Đ 06.4 | giữ |
| 1143 | Đ 06.5 | giữ |
| 1166 | Đ 06.13 | giữ |
| 1226 | ĐL 06.18 | giữ |
| 1458 | Đ 06.20 | giữ |
| 1500 | Đ 06.27 | giữ |

Chỗ dẫn mới cần thêm (đã kiểm có): Ví dụ 05.1, 05.6, 05.10; Ví dụ 06.2, 06.6, 06.11, 06.14; Thuật toán 06.14, 06.22; Ví dụ 03.1.

## 7. Bài tập

**Ghi chú, "Bài tập củng cố"** (dựng trên xe đua và mảnh hai trạng thái, có gợi ý và lời giải; số đã tính ở mục 3; BT9 cho phép vì là bài của ghi chú, không thuộc `exercises.md`):

| Số | Mức | Đề | Mạch | Số đã tính |
|---|---|---|---|---|
| 07.1 | nhận biết | (a) viết ma trận đặc trưng $\Phi$ của ba đặc trưng: mức nóng $(1;2)$, chỉ thị, gộp $(1;1)$; (b) hàm nào tuyến tính theo $w$: $w\,x(s)$, $\max(0;w\,x(s))$, $w_1+w_2x(s)$, $w^2x(s)$; (c) với đặc trưng chỉ thị và $\alpha=\tfrac12$, chạy TD(0) bán gradient trên lượt 1 và so với Ví dụ 05.10 | 2, 3 | (b) tuyến tính: thứ nhất và thứ ba; (c) $(\tfrac{27}{16};-\tfrac{37}8)$ |
| 07.2 | tính toán | (a) giải $\eta=h+P_\pi^\top\eta$, tính $\mu$ và độ dài lượt trung bình; (b) $\overline{\mathrm{VE}}(0)$, $w_{\mathrm{MC}}$, $\overline{\mathrm{VE}}(w_{\mathrm{MC}})$; (c) cực tiểu với trọng số đều và $\overline{\mathrm{VE}}$ của nó theo $\mu$; (d) giải thích vì sao trọng số của Monte Carlo lần ghé đầu trên xe đua là $(\tfrac12;\tfrac12)$ | 2 | $\eta=(6;2)$, $8$, $\mu=(\tfrac34;\tfrac14)$; $\tfrac{2196}{289}$, $-\tfrac{96}{119}$, $\tfrac{13068}{2023}$; $-\tfrac{144}{85}$, $\tfrac{56628}{7225}$; mỗi lượt ghé cả hai trạng thái |
| 07.3 | tính toán | Monte Carlo gradient lần ghé đầu với $\alpha=\tfrac14$ trên lượt 1, 2; so với mọi lần ghé; chứng minh ở chuyển $\mathrm N\to\mathrm Q$: $w\leftarrow(1-4\alpha)w-20\alpha$, nên với $\alpha=\tfrac14$ mọi lượt kết thúc với $w=-5$; với $\alpha=\tfrac18$ | 2 | lần ghé đầu: $\tfrac7{16},-\tfrac14$; $-\tfrac5{16},-5$; mọi lần ghé: mục 3; $\alpha=\tfrac18$: $w=\tfrac w2-\tfrac52$ |
| 07.4 | tính toán | gộp $x=(1;1)$: tính $\mathbf A$, $\mathbf c$, $w_{\mathrm{TD}}$, $w_{\mathrm{MC}}$, tỉ số $\overline{\mathrm{VE}}$; kiểm $\Pi T_\pi(\Phi w_{\mathrm{TD}})=\Phi w_{\mathrm{TD}}$ | 3 | $w_{\mathrm{TD}}=0$, $w_{\mathrm{MC}}=-\tfrac3{17}$, tỉ số $\tfrac{244}{243}$; $T_\pi(0)=r_\pi=(\tfrac32;-\tfrac92)$, chiếu $\tfrac34\cdot\tfrac32-\tfrac14\cdot\tfrac92=0$ |
| 07.5 | tính toán | đặc trưng $x(s)\otimes e_a$, $w=(\tfrac58;\tfrac12)$ sau $t=1$ của lượt 1: mục tiêu Sarsa và Q-learning ở $t=2$, giá trị $w$ mới; chứng minh chính sách tham lam chỉ là $\pi_{\mathrm{ch}}$ hay $\pi_{\mathrm{nh}}$; với đặc trưng chỉ thị cặp và $\alpha=\tfrac12$, chạy Q-learning trên lượt 1 và so với Ví dụ 06.14 | 4, 5 | $Y=\tfrac52$, $w=(\tfrac58;1)$; $Y=\tfrac{21}8$, $w=(\tfrac58;\tfrac{33}{32})$; $(0;\tfrac{27}{16};\tfrac34;-5)$ |
| 07.6 | vận dụng (tổng hợp, lời giải trên deck E10–E11) | mảnh hai trạng thái, $\alpha=\tfrac14$: hệ số mỗi cập nhật theo $\gamma$; với $\gamma=\tfrac34$ số cập nhật để $w$ vượt $10$ khi $w_0=1$; thêm chuyển $s_2\to$ kết thúc (thưởng $0$) cùng tần suất: $\mathbf A$ và hệ số kỳ vọng; nêu ba yếu tố của bộ ba có mặt ở bản gốc và yếu tố nào mất ở bản thêm chuyển | 5 | $1+\tfrac14(2\gamma-1)$; $\tfrac98$, $n=20$; $\mathbf A=\tfrac74$, $\tfrac9{16}$; bản thêm chuyển là theo chính sách |

**`exercises.md`** (BT-RL-1: chỉ bài của Sutton và Barto; số nối tiếp 07.7; dữ liệu nêu lại trong đề; giữ lời giải cũ đã rà khi nội dung không đổi, sửa số hiệu và dẫn chiếu; trang in đã kiểm trên tệp PDF, trang in = trang PDF − 22; G1b mục 5):

| Số | Nguồn | Trang in | Mức | Nội dung | Mạch | Cũ |
|---|---|---:|---|---|---|---|
| 07.7 | S–B 9.1 | 209 | nhận biết | dạng bảng là trường hợp riêng của xấp xỉ tuyến tính; vectơ đặc trưng là gì; lời giải thêm câu TD(0) với số xe đua | 2 | 07.20 |
| 07.8 | S–B 9.2 | 211 | tính toán | vì sao (9.17) cho $(n+1)^k$ đặc trưng | 2 | 07.21 |
| 07.9 | S–B 9.3 | 211 | tính toán | tìm $n$, $c_{i,j}$ cho vectơ đặc trưng đa thức cho trước | 2 | 07.22 |
| 07.10 | S–B 9.5 | 223 | tính toán | bước học cho mã hóa ô xếp 7 chiều, 98 lưới, học sau khoảng 10 lần gặp | 2 | 07.23 |
| 07.11 | S–B 9.6 | 223 | chứng minh | với $\tau=1$ và $x^\top x=\mathbb E[x^\top x]$, (9.19) xóa sai số trong một cập nhật; liên hệ bước cuối $\alpha x(\mathrm N)^2=1$ của xe đua | 2 | 07.24 |
| 07.12 | S–B 11.4 | 275 | chứng minh | sai số lợi tức bằng $\overline{\mathrm{VE}}$ cộng phương sai (Bổ đề 07.32) | 2, 3 | 07.26 |
| 07.13 | S–B 10.1 | 248 | nhận biết | Monte Carlo cho điều khiển với xấp xỉ hàm; vì sao Sutton và Barto không cho mã giả; chạy trên xe leo núi ra sao | 4 | 07.27 |
| 07.14 | S–B 10.2 | 248 | tính toán | mã giả Sarsa kỳ vọng một bước bán gradient | 5 | 07.28 |
| 07.15 | S–B 11.3 | 264 | vận dụng [Lập trình] | Q-learning bán gradient trên phản ví dụ Baird; chỉ ra trọng số phân kỳ (dữ kiện Hình 11.1 nêu lại trong đề) | 5 | mới |

Không dùng: S–B 9.4 (định tính, mã hóa ô xếp), 9.7, 9.8 (nơ-ron logistic, phi tuyến, thuộc Bài 08; 9.7 là 07.25 cũ, mục 8 rủi ro 15), 10.3 ($n$ bước), 10.4–10.9 (thưởng trung bình), 11.1, 11.2 ($n$ bước, Q($\sigma$)).

**Deck:** "Bài tập: …" cuối mạch 2 (07.2), mạch 3 (07.4), mạch 4 (07.5); bài tổng hợp 07.6 có lời giải ở E10–E11. Trang F05 xếp 07.1, 07.3 và 07.7–07.15 theo mạch ở hai bảng trên.

## 8. Rủi ro và việc KN phải quyết

Các quyết định ký hiệu và nguồn KN đã chốt (tin nhắn của điều phối viên 2026-12-31):
- KN 1: chính sách hành vi giữ $b$ như Bài 06; vectơ vế phải của hệ điểm cố định TD là $\mathbf c$ ($\mathbf A\mathbf w=\mathbf c$); bảng ký hiệu ghi một dòng tương ứng với $\mathbf b$ của Sutton và Barto.
- KN 2: $\overline{\mathrm{VE}}$ không có hệ số $\tfrac12$, như Sutton và Barto (9.1); notebook có $\tfrac12$ và dùng $\Phi$ cho thế năng: chỉ ghi vào danh sách đồng bộ notebook, không sửa notebook.
- KN 3 (thay KN 3 cũ "lần ghé đầu", điều phối viên tính lại và chấp nhận 2026-12-31): Monte Carlo gradient dùng **mọi lần ghé**, như hộp "Gradient Monte Carlo" của Sutton và Barto (tr. in 202); lần ghé đầu tới $-\tfrac{144}{85}$ với trọng số $(\tfrac12;\tfrac12)$, không tới $w_{\mathrm{MC}}$, nên chỉ còn làm phi ví dụ có số của vai trò $\mu$ (Nhận xét 07.13, Bài tập 07.2(d), 07.3).
- KN 6 (điều phối viên 2026-12-31): không dùng cận theo lượt $\tfrac1{1-\gamma^2}$ tự suy ra; ghi chú chỉ phát biểu cận $\overline{\mathrm{VE}}(w_{\mathrm{TD}})\le\tfrac1{1-\gamma}\min\overline{\mathrm{VE}}$ của Sutton và Barto (9.14), bài toán liên tục, như kết quả trích dẫn, không chứng minh (GC25); trên ví dụ chỉ nêu tỉ số $\tfrac{76}{75}$.
- KN 4: ví dụ phân kỳ là mảnh $w\to2w$ của Sutton và Barto (tr. in 260), có nguồn; ghi rõ vì sao xe đua với $\gamma=\tfrac12$ không phân kỳ (E06).
- KN 5: deck nguồn chỉ dùng tr. 22–41; tr. 3–20 trùng Bài 06.

1. **Monte Carlo gradient: lần ghé đầu hay mọi lần ghé (đã giải quyết, KN 3 mới).** Monte Carlo gradient lần ghé đầu cập nhật mỗi trạng thái tối đa một lần mỗi lượt, nên trọng số tiệm cận là xác suất ghé $s$ trong một lượt, không phải $\mu$; trên xe đua mọi lượt ghé cả Mát và Nóng, nên trọng số là $(\tfrac12;\tfrac12)$ và điểm tới là $-\tfrac{144}{85}\approx-1{,}694$, với $\overline{\mathrm{VE}}_\mu\approx7{,}84$, lớn hơn của $w_{\mathrm{TD}}$ ($\approx6{,}55$) (`fv7.py`). Khớp Bài 05 giữ được: biến thể mọi lần ghé của Thuật toán 05.9 (ghi chú Bài 05 dòng 408) và bước học hằng (Nhận xét 05.14).
   KN: Thuật toán 07.10 dùng mọi lần ghé; Nhận xét 07.13 một câu và Bài tập 07.2(d), 07.3 cho lần ghé đầu với điểm tới $-\tfrac{144}{85}$; Ví dụ 05.6 là trường hợp riêng của lần ghé đầu, nêu ở Bài tập 07.3.
2. **$\alpha=\tfrac14$ trùng hợp: $w=-5$ sau mỗi lượt.** Vì $\alpha x(\mathrm N)^2=1$, mỗi cập nhật ở Nóng đặt $\hat v(\mathrm N)$ đúng bằng mục tiêu; cả hai lượt kết thúc bằng $\mathrm N\to\mathrm Q$ (mục tiêu $-10$ cho cả Monte Carlo và TD), nên mọi thuật toán dự đoán kết thúc lượt với $w=-5$, và Sarsa, Q-learning kết thúc với $w_{\mathrm{nh}}=-5$. Sinh viên có thể nghĩ hai phương pháp "giống nhau". Bước học khác cho mẫu số lớn ($\alpha=\tfrac18$: $131\,072$; $\alpha=\tfrac15$: $78\,125$; `scan_alpha.py`, `a15.py`).
   KN: mặc định giữ $\alpha=\tfrac14$ (người viết ghi chú được đổi nếu tìm được $\alpha$ khác cho số gọn, ghi lý do, mục 3); nói rõ trùng hợp ở Ví dụ 07.7, B10, C05 (dòng kết quả) và dùng nó: Bài tập 07.3 và `exercises.md` 07.11 (Sutton và Barto Bài tập 9.6); so sánh Monte Carlo–TD dựa vào các bước giữa lượt (đường đi khác nhau) và điểm hội tụ, không vào $w$ cuối lượt.
3. **Hai bước học trong một bài.** Chạy tay dùng $\alpha=\tfrac14$; kiểm trường hợp riêng với Bài 05–06 cần $\alpha=\tfrac12$.
   KN: mỗi trang trường hợp riêng (B02, C06, D02) ghi "$\alpha=\tfrac12$ như Bài 05" (hay Bài 06); không chạy tay đặc trưng mức nóng với $\alpha=\tfrac12$ ($\alpha x(\mathrm N)^2=2$, vượt quá).
4. **Cận sai số cho bài toán theo lượt (đã giải quyết, KN 6).** Sutton và Barto (9.14) phát biểu $\tfrac1{1-\gamma}$ cho bài toán liên tục (tr. in 207); tr. 208 chỉ nói bài toán theo lượt có cận "hơi khác nhưng liên quan" (Bertsekas và Tsitsiklis 1996, không có tệp). Bản trước của dàn ý đề nghị một cận $\tfrac1{1-\gamma^2}$ tự suy ra cho $\mu$ theo lượt; KN 6 bỏ đề nghị đó.
   KN: Nhận xét 07.20 và trang C09 chỉ trích dẫn (9.14) với điều kiện "bài toán liên tục", không chứng minh (GC25), không thế số vào cận; trên xe đua chỉ nêu tỉ số đo được $\overline{\mathrm{VE}}(w_{\mathrm{TD}})/\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{76}{75}$. Không có Mệnh đề cận ở Đọc thêm; Đọc thêm chỉ giữ Mệnh đề 07.31 ($\mathbf A$ xác định dương, lập luận tổng cột của Sutton và Barto đặt cho phân bố theo lượt); vai độ chính xác kiểm lại mệnh đề này.
5. **Hội tụ hầu chắc chắn của TD tuyến tính theo lượt không có nguồn gốc có tệp.** Tsitsiklis và Van Roy (1997) và Bertsekas và Tsitsiklis (1996) không có trong `/data/tqlong/qa/sources/`.
   KN: Định lý 07.19(a) phần "$\mathbf A$ xác định dương" có chứng minh (Mệnh đề 07.31, Đọc thêm); phần "$w_k\to w_{\mathrm{TD}}$ với xác suất 1" ghi "theo Sutton và Barto tr. in 206–208, dẫn Tsitsiklis và Van Roy (1997)"; không viết chi tiết điều kiện kỹ thuật ngoài những gì Sutton và Barto nêu.
6. **Bài 08 dùng số của mảnh hai trạng thái cũ ($\alpha=0{,}1$, $\gamma=0{,}9$, hệ số $1{,}08$).** Ví dụ 07.19 mới dùng $\alpha=\tfrac14$, $\gamma=\tfrac34$ (hệ số $\tfrac98$) cho khớp bước học của bài.
   KN: G6 đổi câu dẫn "Ví dụ 07.15" của Bài 08 thành "Mệnh đề 07.28" (công thức chung $1+\alpha(2\gamma-1)$), Bài 08 giữ số $1{,}08$ trên dữ liệu tự nêu; ghi vào `de-xuat-tac-gia-*.md` để lượt dựng lại Bài 08 chọn lại tham số. Phương án khác (giữ $\gamma=\tfrac9{10}$ với $\alpha=\tfrac14$, hệ số $\tfrac65$) cũng được, nhưng vẫn không trùng $1{,}08$.
7. **Đặc trưng điều khiển không biểu diễn được $\pi_*$.** Cố ý: D03 là tính chất của bài toán 2 có số. Rủi ro: sinh viên đọc là "Sarsa sai".
   KN: D03, D09 nói đây là giới hạn của đặc trưng (đúng mọi thuật toán dùng đặc trưng này); ghi chú đề nghị đặc trưng $x(s)\otimes e_a$ với $x$ chỉ thị để có lại bảng (Hệ quả 07.22).
8. **Bộ ba bất ổn không hiện trên xe đua.** Mọi loại chuyển góp số dương vào $\mathbf A$ với $x=(1;2)$, $\gamma=\tfrac12$ (`q_fp7.py`), nên không có phân bố cập nhật nào làm hướng kỳ vọng phân kỳ.
   KN: dùng mảnh hai trạng thái (KN 4); E06 nêu bốn đóng góp dương và điều kiện $\gamma>\tfrac12$ của mảnh.
9. **Số mô phỏng.** `mo_phong7.py` có số mô phỏng của học phần (không thuộc notebook). GC-RL-9 và NT-RL-14 bước 8 không cho số không nguồn trên mặt trang.
   KN: như Bài 05–06: chỉ ở ghi chú diễn giả, hoặc một câu trong ghi chú kèm "mô phỏng của học phần, hạt giống 0–2, 200 000 lượt"; mặt trang chỉ dùng phân số đúng.
10. **Phân số xấu.** Điểm dừng Sarsa $(\tfrac{743}{729};-\tfrac{215}{243})$, bước giữa lượt 2 của Q-learning $-\tfrac{781}{256}$, điểm dừng Q-learning với $\pi_{\mathrm{deu}}$ $-\tfrac{179}{112}$.
    KN: mặt trang ghi số thập phân ba chữ số kèm phân số ở ghi chú; bảng chạy tay ghi đủ phân số (một phép tính mỗi dòng, NT23).
11. **Ký hiệu mục tiêu.** Bài 05–06 dùng $Y_t$, Sutton và Barto (9.7) dùng $U_t$; bản cũ dùng "mục tiêu cập nhật" với ký hiệu khác nhau theo mục.
    KN: $Y_t$ trong cả bài, màu `\tC`; bảng ký hiệu ghi $U_t$ của Sutton và Barto.
12. **Notebook không đổi.** Hai notebook dẫn "mục k" của ghi chú cũ (nhiều ô), dùng $\overline{\mathrm{VE}}$ có $\tfrac12$, $\Phi$ cho thế năng, mã hóa bốn khối và tên hàm cũ (`mc_linear`, `td0_linear`, `train_linear`).
    KN: không sửa notebook ở lượt này; người viết ghi chú lập danh sách ô cần đồng bộ (số mục, $\tfrac12$, tên hàm) vào `de-xuat-tac-gia-*.md`; ghi chú có bảng tên hàm tương ứng ở mục "Cài đặt".
13. **Nhãn và thuật ngữ cũ bị cấm.** "Điều kiện áp dụng.", "**Bước k**" trong chứng minh, "sai lệch" cho sai số Monte Carlo, $\pi_b$, các câu "Nhầm lẫn thường gặp" không nguồn, hình có nhãn "Mục k".
    KN: người viết ghi chú đổi hết; `note_checks.py` và `grep` phải không còn.
14. **Độ dài.** Phần chính dự kiến ≈ 12 800 (trần 16 000, đích 9 500–13 000), Đọc thêm ≈ 2 350. Rủi ro tràn ở §2 (3 000, năm khái niệm, hai đầy đủ tầng) và §3 (2 500, định lý hội tụ và điểm cố định).
    KN: đo sau mỗi đợt 150 dòng; chứng minh dài sang Đọc thêm trước khi cắt ví dụ; vượt 13 000 cần lý do trong `review-log.md`.
15. **Bài tập 9.7 cũ bị bỏ** (nơ-ron logistic, phi tuyến). Bài 08 có thể cần.
    KN: bỏ khỏi Bài 07; ghi vào `de-xuat-tac-gia-*.md` đề nghị đưa vào `exercises.md` của Bài 08 khi dựng lại.
16. **Tầng khái niệm.** GC-RL-23 dòng 101 xếp "đặc trưng (Bài 07)" vào tầng gọn. Bản này đặt "hàm giá trị tuyến tính" ở tầng đầy đủ và "vectơ đặc trưng" ở tầng gọn trong cùng trang B01–B02; bốn khái niệm đầy đủ (hàm giá trị tuyến tính, sai số giá trị, bán gradient, bộ ba bất ổn) là trần của GC-RL-23.
    KN: chấp nhận; nếu cổng NT cho rằng "bán gradient" là phần của thuật toán (NT-RL-14) chứ không là khái niệm định nghĩa, hạ nó xuống gọn và giữ ba khái niệm đầy đủ.
17. **Định lý 07.12 với cập nhật trong lượt.** Hộp của Sutton và Barto cập nhật tuần tự sau khi lượt kết thúc, nên $w$ đổi giữa các lần ghé của cùng lượt; ý chứng minh (B13) giữ $w$ cố định trong lượt.
    KN: ý chứng minh nói rõ "khi $w$ giữ cố định trong lượt"; định lý dẫn theo Sutton và Barto tr. in 202, 205 với giả thiết Robbins–Monro; sai khác do cập nhật trong lượt có bậc $\alpha^2$, một câu trong ghi chú, không lên deck.
18. **Kết quả về Q-learning tuyến tính không có tệp.** Melo, Meyn và Ribeiro (2008) chỉ dẫn được qua Szepesvári §4.3.2 (G1b mục 3).
    KN: E04 và Nhận xét 07.30 dẫn "theo Szepesvári (2010)"; không phát biểu điều kiện.
19. **Hiểu lầm của các câu hỏi cần nguồn (GC11, NT33).** A08: Sutton và Barto tr. in 198; B14: deck nguồn tr. 33; C12: deck nguồn tr. 32 (G1b N6); D09: Sutton và Barto tr. in 244; E09: Sutton và Barto tr. in 263.
    KN: giữ; vai b kiểm lại trích dẫn trang trước G4.
20. **Mạch 2 dài 16 trang.** Tính chất của bài toán 1 có năm khái niệm (hàm tuyến tính, đặc trưng, khái quát hóa, $\mu$, $\overline{\mathrm{VE}}$) trước thuật toán chính.
    KN: giữ sáu mạch theo NT-RL-14; chỉ tách "2. Hàm tuyến tính và sai số giá trị" khỏi "3. Monte Carlo gradient" (bảy mạch) nếu vòng chấm storyboard trừ điểm "mạch dẫn dắt" vì độ dài.
