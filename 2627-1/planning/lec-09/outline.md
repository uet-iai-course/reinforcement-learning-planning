# Dàn ý Bài 09: DQN kép và gradient chính sách (dựng lại theo NT-RL-14, GC-RL-20, GC-RL-23, NT-RL-18–20)

Bản kế hoạch G1 của lượt dựng lại 2026-12-31 (`planning/quy-trinh-dung-bai.md` mục 3, dòng G1). Bản này thay dàn ý cũ (đợt sửa 2026-10-28: deck 67 trang theo quy tắc cũ, bảy mạch; ghi chú 21 056 từ `prose`; ví dụ chung là bài toán một bước hai hành động, lưới gộp trạng thái và mẫu chuyển $Q_{\theta^-}(s',\cdot)=(5;4)$, $Q_\theta(s',\cdot)=(3;6)$ với $\gamma=0{,}9$); bản cũ còn trong lịch sử git. `storyboard.md`, `note-for-author.md` và `review-log.md` hiện có là của bản cũ. Các ý trong `note-for-author.md` được giữ khi không trái bản này (mục 8, KN 14).

**Căn cứ.**
- Quy định: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL-1–23, BT-RL-1, BT-RL-6, NT-RL-8, NT-RL-13–20, TB1–TB33, VP-RL-3, VP-RL-4, VP-RL-11) và `tools/courses/rl-plan/luat-co-dinh.md`. Yêu cầu chung của tác giả 2026-12-26/27 (`scratchpad/brief-chung.md`): bìa không có luận điểm; dòng từ khóa mạch là kiến thức thu được; khái niệm mới theo khung GC-RL-23/NT-RL-19; trường hợp riêng gọi đúng tên "trường hợp riêng"; câu đủ nghĩa (NT-RL-20); không mã nội bộ, không huy hiệu số; trần mật độ: trang có hình 40, trang so sánh hay tổng hợp 80, trung vị ≤ 35.
- Trình tự: `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 4, hàng 09: bài toán (1) chệch dương của phép cực đại, (2) học trực tiếp chính sách tham số hóa; tính chất → thuật toán chính: (1) tách chọn và đánh giá → DQN kép, (2) định lý gradient chính sách, hàm điểm → REINFORCE; cải tiến: không có trong bài (cải tiến của REINFORCE ở Bài 10); bố cục 5 mạch, bớt hai mạch cải tiến.
- Đồng bộ ký hiệu với Bài 08 mới (`planning/lec-08/de-xuat-tac-gia-2026-12-31.md` mục 3.6): bước học $\alpha$, cỡ lô $\lvert B\rvert$, hệ số $\tfrac1{2\lvert B\rvert}$ trong $L_B$; không dùng $\eta$, $b$ (cỡ lô), $1/b$.
- Nguồn: deck nguồn `RL-hk2-2025-2026/lecture09-ddqn-and-policy-gradient-part1.pdf` (40 trang; tệp tự ghi "Bài giảng 10"); Sutton và Barto (2018), `/data/tqlong/qa/sources/sutton-barto-rl2020/original.pdf`, trang in = trang PDF − 22: §6.7 (tr. in 134–136: độ chệch của phép cực đại, Ví dụ 6.7, học kép, hộp Double Q-learning, Bài tập 6.13), §13.1 (tr. in 322–324: sở thích hành động, softmax (13.2), sở thích tuyến tính (13.3), Ví dụ 13.1 hành lang ngắn, Bài tập 13.1), §13.2 (tr. in 324–326: xác suất hành động của ε-tham lam có thể đổi đột ngột khi hành động cực đại đổi; $J(\theta)=v_{\pi_\theta}(s_0)$; định lý gradient chính sách), §13.3 (tr. in 326–329: REINFORCE, hộp mã giả, Bài tập 13.2, 13.3, phát biểu hội tụ tới cực đại địa phương tr. 329), §13.4 (tr. in 329: đường cơ sở, chỉ dùng ở câu nối sang Bài 10), §13.7 (tr. in 335–336: chính sách Gaussian, Bài tập 13.4, 13.5), §16.5 (DQN); van Hasselt (2010), van Hasselt, Guez và Silver (2016), Williams (1992): vai b định vị tệp, định lý và kết quả có số (`scratchpad/lec09/phan-tich-nguon.md`).
- Báo cáo phân tích nguồn G1b `scratchpad/lec09/phan-tich-nguon.md` (đọc khi viết mục 3, 7, 8: lỗi của deck nguồn và ghi chú cũ ở mục 6, số của van Hasselt 2010, 2016 và Williams 1992 ở mục 3 của báo cáo). Số liệu sơ bộ của vai b (`scratchpad/lec09/vi_du_chung.out`, mục A1–A4, B2, C2, D2, E1–E2) đã có và trùng số của bản này ở mọi điểm chung đã so (mục 3).
- Ghi chú và outline mới của Bài 06 (ghi chú 9551930), Bài 07 (ghi chú dd21883, deck 75181de), Bài 08 (ghi chú 5a95fb0/4813a34, deck ea05aec). Số hiệu dẫn dưới đây kiểm bằng `grep '^::: '` trên ba ghi chú đó (mục 6.3).

**Ranh giới với Bài 01–08 (đã chốt, không bàn lại).** Bài 09 chỉ "Nhắc lại:", không định nghĩa lại:
- xe đua, $\gamma=\tfrac12$, trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$, kết thúc), hành động chậm ($\mathrm{ch}$), nhanh ($\mathrm{nh}$); $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$, $\pi_*$ nhanh ở Mát, chậm ở Nóng (Ví dụ 03.1, 03.10); quan sát mức nóng $o(\mathrm M)=1$, $o(\mathrm N)=2$ (Ví dụ 07.2, 08.2); lượt 1: $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$; lượt 2: $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ (Ví dụ 02.2, 05.1, 07.2);
- Q-learning dạng bảng (Thuật toán 06.22), Định lý 06.24, chính sách hành vi $b$ và học khác chính sách (Định nghĩa 06.20), Nhận xét 06.26 (khung mục tiêu; thiên lệch cực đại được nêu tên);
- đặc trưng cặp $x(s)\otimes e_a$ và lớp chính sách tham lam đạt được (Định nghĩa 07.21, Ví dụ 07.13: chỉ "luôn chậm" hay "luôn nhanh"); Q-learning bán gradient (Định nghĩa 07.26); bộ ba bất ổn (Định nghĩa 07.29, Nhận xét 07.30); Monte Carlo cho lợi tức và $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (Bài 05);
- mạng Q $\mathbf q_\theta(o)$ (Định nghĩa 08.2), mạng không tầng ẩn là hàm tuyến tính của Bài 07 (Hệ quả 08.3), hàm mất mát TD với mục tiêu dừng gradient $L_B(\theta)=\tfrac1{2\lvert B\rvert}\sum_{i\in B}(\operatorname{sg}(y_i)-q_i)^2$ (Định nghĩa 08.4), bộ nhớ phát lại (Định nghĩa 08.8), mạng mục tiêu $\theta^-$ và chu kỳ $C$ (Định nghĩa 08.10), mẫu chuyển sáu thành phần và mục tiêu DQN (Định nghĩa 08.11), DQN với các hàm con `LƯU-MẪU`, `RÚT-LÔ`, `MỤC-TIÊU-DQN`, `BƯỚC-GRADIENT`, `ĐỒNG-BỘ` (Thuật toán 08.12), chạy tay DQN trên lượt 1 (Ví dụ 08.11: $\theta=(\tfrac38;-\tfrac{129}{64})$, $\theta^-=(\tfrac38;\tfrac{15}{32})$, $k_{\mathrm{opt}}=3$), Hệ quả 08.13, Nhận xét 08.14 (cài đặt), Nhận xét 08.17 (phạm vi bảo đảm), SGD, RMSProp, Adam (Định nghĩa 08.18).

Bài 09 mở từ giới hạn Bài 08 để lại ở trang "Tổng kết" và cuối ghi chú (dòng 1103: "Bài 09 xét độ chệch dương do phép cực đại trong mục tiêu của DQN gây ra, cùng Double DQN"): mục tiêu DQN lấy cực đại trên chính các giá trị ước lượng có sai số.

**Ranh giới với Bài 10 (không đưa vào Bài 09).** Phương sai của REINFORCE chỉ được đo và nêu thành giới hạn ở bước đánh giá (mạch 4) và ở "Tổng kết"; đường cơ sở không chệch, hàm lợi thế, actor–critic, GAE, TRPO, PPO thuộc Bài 10 (mục 8, KN 8). Ghi chú Bài 10 dẫn 34 chỗ tới số hiệu Bài 09 (mục 6.2); mọi kết quả Bài 10 dẫn đều còn trong bài mới, chỉ đổi số.

Mọi con số dưới đây tính bằng phân số đúng trong `scratchpad/lec09/plan/` (`vi_du_chung9.py`, `pg9.py`, `pg9b.py`, `pg9c.py`, `pg9d.py`, `bt9.py`, `xe_dua_pg.py`; `/data/tqlong/lectures/.venv/bin/python`); số thập phân chỉ ở chỗ có $\sigma(\cdot)$ hay $e^x$. Vai số liệu (G1c) dựng lại toàn bộ ở thư mục riêng, vai độ chính xác tính lại độc lập (mục 8, KN 16).

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.0 Tiêu đề bài (VP-RL-11)

**Bài 09 — DQN kép và gradient chính sách**; tiêu đề đầy đủ ở bìa: "DQN kép và gradient chính sách: tách chọn khỏi đánh giá, học trực tiếp chính sách". Lần đầu trên mặt trang và trong ghi chú: "DQN kép (Double DQN)", "học kép (double learning)", "Q-learning kép (Double Q-learning)", "gradient chính sách (policy gradient)". "DQN", "Q-learning", "REINFORCE" thuộc danh sách giữ của VP-RL-11; "DQN kép" là tên Việt hóa theo đúng ví dụ của VP-RL-11. Tên tệp deck `lecture-09-double-dqn-va-gradient-chinh-sach.html` giữ (NT-RL-15(g); đổi tên làm gãy liên kết của `index.html`, `exercises.md` Bài 09–10 và notebook; mục 8, KN 1).

### 1.1 Câu hỏi trung tâm (một ý)

**Phép cực đại trên giá trị hành động ước lượng gây ra hai hại: mục tiêu học bị chệch lên và chính sách tham lam đổi hành động đột ngột. Làm thế nào để bớt hại thứ nhất, và bỏ hẳn phép cực đại khi chọn hành động?**

Một ý: phép cực đại trên ước lượng. Kiểm với nguồn trước khi dùng (bản giao việc yêu cầu):
- hại thứ nhất: Sutton và Barto tr. in 134 ("a maximum over estimated values is used implicitly as an estimate of the maximum value, which can lead to a significant positive bias"), deck nguồn tr. 12–13;
- hại thứ hai: Sutton và Barto tr. in 324 (§13.2: với ε-tham lam, xác suất hành động "may change dramatically for an arbitrarily small change in the estimated action values, if that change results in a different action having the maximal value"; tham số hóa liên tục cho xác suất đổi mượt và là lý do chính có bảo đảm hội tụ mạnh hơn) và tr. in 322–323 (§13.1: ε-tham lam không tiến tới chính sách tất định, phương pháp giá trị hành động không có cách tự nhiên để tìm chính sách ngẫu nhiên tối ưu khi xấp xỉ hàm gộp trạng thái); deck nguồn tr. 23–25 ("hàm Q với arg max quá tất định");
- cách giải: tách chọn khỏi đánh giá (§6.7, deck nguồn tr. 14–16) và chính sách tham số hóa chọn hành động "without consulting a value function" (tr. in 321).

Gợi ý của bản giao việc đúng với nguồn, với một điều chỉnh: học trực tiếp chính sách bỏ phép cực đại ở *bước chọn hành động*; REINFORCE còn bỏ luôn mục tiêu bootstrap vì dùng lợi tức Monte Carlo, nên câu "bỏ phép cực đại" đúng cho cả hai chỗ ở REINFORCE, nhưng không đúng cho actor–critic của Bài 10 (critic không cần phép cực đại vì ước lượng $v_\pi$, Bài 10 tự nói). Câu nối giữa hai nửa (mạch 1 trang "Hai bài toán của bài", mạch 2 trang cuối, mạch 3 trang đầu): "DQN kép vẫn chọn hành động bằng phép cực đại. Trên xe đua với đặc trưng mức nóng, mọi chính sách tham lam cho lợi tức kỳ vọng từ Mát không quá $2$, còn một chính sách ngẫu nhiên trên cùng đặc trưng đạt $\tfrac{308}{135}\approx2{,}28$."

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" chỉ có câu in đậm trên (TB20, NT11). Câu trả lời có điều kiện của từng mạch ở ghi chú diễn giả và ở trang "Vấn đề trung tâm" của mạch "Tổng kết".
- Đoạn dẫn của ghi chú (GC16, GC-RL-1) nêu câu hỏi cùng năm đối tượng chính:
  - độ chệch của phép cực đại $\beta=\mathbb E[\max_a\widehat Q_a]-\max_aq_a$;
  - mục tiêu DQN kép $y_i=R_i+\gamma(1-Z_i)\,Q_{\theta^-}\bigl(O'_i,\arg\max_{a'}Q_\theta(O'_i,a')\bigr)$;
  - chính sách tham số hóa $\pi_\theta(a\mid s)$, chính sách softmax theo sở thích $h(s,a,\theta)=\theta^\top x(s,a)$;
  - hàm mục tiêu $J(\theta)=\mathbb E_{\pi_\theta}[G_0]$ và hàm điểm $\psi_\theta(s,a)=\nabla_\theta\log\pi_\theta(a\mid s)$;
  - định lý gradient chính sách $\nabla J(\theta)=\mathbb E_{\pi_\theta}\bigl[\sum_t\gamma^tG_t\,\psi_\theta(S_t,A_t)\bigr]$ và REINFORCE.
- Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26).

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Ở cuối lượt 1 của DQN trên xe đua (Ví dụ 08.11), mạng trực tuyến đã học từ mẫu kết thúc rằng "nhanh" ở Nóng rất tệ ($Q_\theta(\mathrm N,\mathrm{nh})=-\tfrac{129}{32}$), nhưng mạng mục tiêu chưa đồng bộ vẫn báo $Q_{\theta^-}(\mathrm N,\mathrm{nh})=\tfrac{15}{16}>Q_{\theta^-}(\mathrm N,\mathrm{ch})=\tfrac34$, nên mục tiêu DQN của $\tau_0$ lấy giá trị của "nhanh", hành động có $q_*(\mathrm N,\mathrm{nh})=-10$: $y=2+\tfrac12\cdot\tfrac{15}{16}=\tfrac{79}{32}$.
2. Khi mỗi ước lượng không chệch nhưng có nhiễu, phép cực đại vẫn chệch lên: ở Mát, $q_*(\mathrm M,\cdot)=(\tfrac{11}4;\tfrac72)$ với nhiễu $\pm1$ độc lập cho $\mathbb E[\max_a\widehat Q_a]=\tfrac{61}{16}$, cao hơn $\tfrac72$ một lượng $\tfrac5{16}$; chọn bằng một bản và đánh giá bằng bản độc lập thứ hai cho $\tfrac{53}{16}$, chệch $-\tfrac3{16}$, không còn chệch lên.
3. DQN kép dùng lại hai mạng sẵn có của DQN: mạng trực tuyến chọn, mạng mục tiêu đánh giá; trên $\tau_0$, mục tiêu hạ từ $\tfrac{79}{32}$ xuống $\tfrac{19}8$, và khi $\theta^-=\theta$ (ngay sau đồng bộ) DQN kép trùng DQN, nên trên lượt 1 hai thuật toán cho cùng $\theta$ tới bước $t=4$ và chỉ tách nhau từ bước $t=5$.
4. DQN kép vẫn chọn hành động bằng phép cực đại: với đặc trưng mức nóng, mọi chính sách tham lam chỉ là "luôn chậm" ($J=2$) hay "luôn nhanh" ($J=-\tfrac23$), và hành động tham lam ở Nóng nhảy từ "chậm" sang "nhanh" khi hiệu hai tham số đổi dấu; chính sách softmax trên cùng đặc trưng với $\theta=(0;-\ln3)$ cho $J=\tfrac{308}{135}\approx2{,}28$, và định lý gradient chính sách viết $\nabla J$ thành kỳ vọng theo lượt của $\sum_t\gamma^tG_t\psi_t$, tại $\theta=0$ bằng $(\tfrac{414}{289};-\tfrac{414}{289})\approx(1{,}43;-1{,}43)$.
5. REINFORCE lấy một lượt làm mẫu của kỳ vọng đó: lượt 1 cho $\widehat g=(\tfrac12;-\tfrac12)$, với $\alpha=\tfrac14$ đưa $J$ từ $\tfrac{24}{17}\approx1{,}41$ lên $\approx1{,}75$; ước lượng không chệch nhưng ba lượt khác nhau cho ba bước khác xa nhau ($\lVert\widehat g\rVert$ từ $\tfrac{\sqrt2}2$ tới $\tfrac{13\sqrt2}2$), độ lệch chuẩn mỗi tọa độ $\approx2{,}35$ so với trung bình $1{,}43$, và khoảng $27\%$ số lượt đẩy $\theta_{\mathrm{nh}}$ sai chiều; phương sai này là bài toán của Bài 10.

### 1.3 Mục tiêu học tập

**Deck** (NT-RL-13: mở bằng "Sau bài này, sinh viên có thể:", 8 âm tiết; bản giao việc: 5–7; chọn 7; mỗi dòng ≤ 12 âm tiết; trần 80 theo NT-RL-20; "DQN" tính 3 âm tiết, "REINFORCE" 3, "gradient" 3):

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| 1 | Tính độ chệch của phép cực đại. | 7 | 2 | 09.1, 09.2 |
| 2 | Tính mục tiêu DQN kép trên một lô. | 10 | 2 | 09.3, 09.4; 09.12 |
| 3 | Chạy tay một bước Q-learning kép. | 8 | 2 | 09.4; 09.12 |
| 4 | Viết chính sách softmax và hàm điểm. | 8 | 3 | 09.5, 09.6, 09.7; 09.13, 09.14 |
| 5 | Phát biểu định lý gradient chính sách. | 9 | 3 | 09.8; 09.15 |
| 6 | Chạy tay REINFORCE trên một lượt. | 8 | 4 | 09.9, 09.10; 09.16 |
| 7 | Nêu vì sao REINFORCE có phương sai lớn. | 10 | 4 | 09.10, 09.11; — |

Tổng 60 âm tiết ("softmax" tính 2), cộng dòng mở 8: 68 ≤ 80. Ánh xạ deck → ghi chú: dòng 1 → mục 1–2; dòng 2–3 → mục 3; dòng 4 → mục 4; dòng 5 → mục 5; dòng 6 → mục 6; dòng 7 → mục 6–7. Dòng 2 là lần đầu "DQN kép" lên mặt trang ngoài bìa; "(Double DQN)" đã ở bìa và trang "Nội dung" (VP-RL-11). Số bài tập theo mục 7.

**Ghi chú, "Mục tiêu học tập"** (GC-RL-1; mỗi mục một động từ và một đối tượng đo được, ≈ 260 từ):
1. Tính độ chệch của phép cực đại trên các ước lượng không chệch có nhiễu, và nêu điều kiện để độ chệch bằng $0$.
2. Tính ước lượng kép, và chỉ ra giả thiết nào làm nó không chệch lên.
3. Tính mục tiêu DQN, mục tiêu DQN kép và một cập nhật Q-learning kép trên cùng mẫu chuyển, và giải thích vì sao DQN kép trùng DQN ngay sau mỗi lần đồng bộ.
4. Viết chính sách softmax theo sở thích tuyến tính và chính sách Gaussian, tính hàm mục tiêu $J(\theta)$ trên một MDP nhỏ, và tính hàm điểm của hai chính sách đó.
5. Phát biểu định lý gradient chính sách cùng các giả thiết, và kiểm nó trên một MDP nhỏ bằng sai phân hữu hạn.
6. Chạy tay REINFORCE trên một lượt, và giải thích vì sao ước lượng gradient không chệch nhưng có phương sai lớn.
7. Nêu chi phí, phạm vi bảo đảm và nguồn phương sai của DQN kép và REINFORCE, và chỉ ra giới hạn nào mở Bài 10.

Mục 7 ứng với phần đánh giá của mạch 2 và mạch 4.

## 2. Bố cục mạch (GC-RL-20, NT-RL-14; hai bài toán, không có mạch cải tiến)

Bài 09 có hai bài toán nối nhau qua phép cực đại. Bố cục theo NT-RL-14 cho bài hai bài toán, bỏ hai mạch cải tiến vì cải tiến của cả hai thuật toán chính nằm ở bài khác (DQN kép là cải tiến của DQN Bài 08 nhưng ở bài này là thuật toán chính của bài toán 1; cải tiến của REINFORCE ở Bài 10):
- mạch 1 giới thiệu hai bài toán (bước 1–3 của mỗi bài toán) trong khung NT11;
- mạch 2 bài toán 1: tính chất (bước 4: độ chệch của phép cực đại, ước lượng kép), thuật toán chính DQN kép (bước 5–8), thuật toán phụ Q-learning kép dạng bảng (vòng rút gọn), bước 10;
- mạch 3 bài toán 2, tính chất (bước 4): chính sách tham số hóa, hàm mục tiêu, cách làm thô bằng sai phân hữu hạn, hàm điểm, định lý gradient chính sách; bước 10 (chỉ "Câu hỏi:" và một trang "Bài tập: …");
- mạch 4 bài toán 2, thuật toán chính REINFORCE (bước 5–8, 10), bài tổng hợp có lời giải ở cuối (TB32);
- mạch 5 "Tổng kết".

Năm mạch, ≤ 8 (NT-RL-15(a)); không có mạch "Phụ lục": chứng minh dài ở `## Đọc thêm: …` của ghi chú. Tách bước 4 của bài toán 2 (mạch 3) khỏi bước 5–8 (mạch 4) lệch mẫu "một mạch cho tính chất và thuật toán chính", như Bài 08 đã làm (KN 3 của Bài 08, điều phối viên chấp nhận 2026-12-31); lý do và phương án gộp ở mục 8, KN 3.

| Bước | Mạch | Nội dung |
|---|---|---|
| 1–3 bài toán 1 | 1 | mục tiêu DQN cuối lượt 1 của Ví dụ 08.11 lấy giá trị của "nhanh" ở Nóng ($\tfrac{15}{16}$ so với $q_*=-10$); DQN trên CartPole của notebook Bài 08 báo $108{,}5$ trong khi mọi lợi tức $<100$; bài toán: mục tiêu bootstrap không chệch lên khi các giá trị ước lượng có sai số; ứng dụng: DQN kép trên Atari (van Hasselt và cộng sự 2016), notebook Lunar Lander, Flappy Bird |
| 1–3 bài toán 2 | 1 | với đặc trưng mức nóng, mọi chính sách tham lam là "luôn chậm" ($J=2$) hay "luôn nhanh" ($J=-\tfrac23$); hành động tham lam ở Nóng đổi hẳn khi $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$ đổi dấu; chính sách softmax trên cùng đặc trưng đạt $\tfrac{308}{135}$; bài toán: tìm $\theta$ cực đại hóa lợi tức kỳ vọng của $\pi_\theta$ từ các lượt, không có mô hình; ứng dụng: mạng chính sách của AlphaGo học bằng gradient chính sách (Sutton và Barto §16.6, vai b kiểm), notebook CartPole, Lunar Lander, Flappy Bird; hành lang ngắn (Sutton và Barto Ví dụ 13.1) ở ghi chú diễn giả và bài tập |
| 4 bài toán 1 | 2 | độ chệch của phép cực đại (khái niệm đầy đủ), Mệnh đề 09.2 ($\beta\ge0$, điều kiện dấu bằng); ước lượng kép (gọn), Mệnh đề 09.4 (không chệch lên khi hai bản độc lập) |
| 5–8 DQN kép | 2 | ý tưởng và một mục tiêu tính tay trên $\tau_0$; listing là Thuật toán 08.12 với hàm con `MỤC-TIÊU-DQN-KÉP` thay `MỤC-TIÊU-DQN`; chạy tay lượt 1 và bước $t=5$; cài đặt; chi phí, kết quả có nguồn, phạm vi bảo đảm |
| thuật toán phụ | 2 | Q-learning kép dạng bảng: listing chỉ đổi dòng cập nhật của Thuật toán 06.22, một bước tính tay trên lượt 1, đánh giá một dòng (van Hasselt 2010) |
| 4 bài toán 2 | 3 | chính sách tham số hóa (đầy đủ), softmax và Gaussian (phụ, hai ví dụ của khái niệm), hàm mục tiêu $J$ (gọn), sai phân hữu hạn là cách làm thô, hàm điểm (đầy đủ), Mệnh đề 09.15, 09.16, Bổ đề 09.18, 09.19, Định lý 09.20, Hệ quả 09.21, kiểm số trên xe đua |
| 5–8 REINFORCE | 4 | ý tưởng và một cập nhật trên lượt 2; listing tách hàm con; chạy tay lượt 1; cài đặt; không chệch, phương sai, bỏ $\gamma^t$, hội tụ và chi phí |
| 9 cải tiến | — | không có trong bài: giới hạn có số (phương sai của $\widehat g$) nêu ở mạch 4 và "Tổng kết", mở Bài 10 |
| 10 bài tập | 2, 3, 4 | "Câu hỏi:" sau ý chính cuối của mỗi mạch; "Bài tập: …" cuối mạch 2, 3, 4; bài tổng hợp có lời giải cuối mạch 4 |

**Vòng đủ và vòng rút gọn.**
- DQN kép (thuật toán chính, mạch 2) đi đủ bước 5–8: ý tưởng với một mục tiêu tính tay (B07) → listing (B09) → chạy tay hiện dần (B10–B11) → "Cài đặt" (B12, không mã) → chi phí, kết quả có nguồn, phạm vi bảo đảm (B13–B14). Listing chỉ tô hàm con đổi so với Thuật toán 08.12; thân chính gọi lại các hàm con của Bài 08 (NT-RL-14 bước 6: "hàm con đã có ở thuật toán hay bài trước thì chỉ gọi lại").
- Q-learning kép dạng bảng (thuật toán phụ, mạch 2) đi vòng rút gọn: ý tưởng một câu, listing chỉ ghi dòng đổi so với Thuật toán 06.22, một bước tính tay, đánh giá một dòng (B15–B16).
- REINFORCE (thuật toán chính, mạch 4) đi đủ bước 5–8: một cập nhật tính tay (D01) → listing (D02) → chạy tay hiện dần (D03–D04) → "Cài đặt" (D05) → không chệch, phương sai, bỏ $\gamma^t$, hội tụ, chi phí (D06–D09).
- Sai phân hữu hạn (mạch 3) là cách làm thô của bài toán 2 (NT-RL-14 bước 2: mốc so sánh): không có listing; một phép tính trên xe đua và đếm số lượt cần cho mỗi ước lượng gradient (C06).

**Sơ đồ neo** (TB2, NT-RL-14): hai chuỗi nối bằng một khối chung. Khối chung "phép cực đại trên ước lượng" ở giữa; nhánh trái "mục tiêu chệch lên" → "DQN kép"; nhánh phải "chính sách nhảy bậc" → "chính sách tham số hóa, định lý gradient chính sách" → "REINFORCE". Nhãn mỗi dòng ≤ 5 âm tiết, tự đủ nghĩa (NT-RL-20): "phép cực đại" / "trên ước lượng"; "mục tiêu" / "chệch lên"; "DQN kép" / "tách chọn, đánh giá"; "chính sách" / "đổi đột ngột"; "chính sách" / "tham số hóa"; "định lý" / "gradient chính sách"; "REINFORCE" / "lấy mẫu lượt". Vẽ ở trang "Nội dung"; trang tiêu đề mạch 2–5 có bản thu nhỏ, khối của mạch được tô; "Tổng kết" dùng lại, thêm dòng giới hạn dưới mỗi khối thuật toán (TB32). Hình cũ `central-problem.svg` (hai hàng, có "Mục 2"…"Mục 6") không dùng lại vì nhãn trỏ số mục và không có khối chung (mục 8, KN 11).

**Khung chung** (CLAUDE.md của học phần):
- Bài toán trung tâm như 1.1.
- Đối tượng chung: MDP có trạng thái kết thúc, $0\le\gamma<1$, tập hành động hữu hạn $\mathcal A$ (Gaussian: $\mathcal A=\mathbb R$, chỉ ở mạch 3); tác tử không đọc được động lực $p$; quan sát coi là trạng thái ($O_t=S_t$) trừ khi nói rõ, như ghi chú cũ và `note-for-author.md`; nửa 1: mạng trực tuyến $\mathbf q_\theta$, mạng mục tiêu $\mathbf q_{\theta^-}$, bộ nhớ $\mathcal D$, lô $B$, mục tiêu $y_i$, cờ $Z_i$, $U_i$, bước học $\alpha$, chu kỳ $C$ (như Bài 08); hai bản ước lượng $\widehat Q^A$, $\widehat Q^B$; hai bảng $Q_1$, $Q_2$; nửa 2: chính sách $\pi_\theta(a\mid s)$ với $\theta\in\mathbb R^d$, sở thích $h(s,a,\theta)=\theta^\top x(s,a)$, hàm mục tiêu $J(\theta)$, hàm điểm $\psi_\theta(s,a)$, quỹ đạo $\tau$, lợi tức $G_t$, ước lượng $\widehat g$.
- Chữ $\theta$ có hai vai: tham số mạng Q ở mạch 1–2, tham số chính sách ở mạch 3–4; hai vai không cùng công thức (như ghi chú cũ; mục 8, KN 6). Trên xe đua, cả hai vai viết $\theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ và đều nhân với $o(s)$: mạng Q không tầng ẩn $Q_\theta(o,a)=o\,\theta_a$ và sở thích $h(s,a,\theta)=o(s)\,\theta_a$ dùng cùng đặc trưng $x(s,a)=o(s)\,e_a$ của Bài 07–08. Điểm chung này được nói một câu ở C02.
- Giả thiết: nửa 1: $\lvert R\rvert\le R_{\max}$, ước lượng khả tích; DQN kép không có giả thiết bảo đảm hội tụ (như Nhận xét 08.17). Nửa 2 (G1)–(G4) như ghi chú cũ và Bài 10 dẫn: (G1) phân phối đầu và động lực không phụ thuộc $\theta$, trạng thái Markov; (G2) $\pi_\theta(\cdot\mid s)$ khả vi theo $\theta$, miền hỗ trợ không đổi theo $\theta$; (G3) $\lvert R_{t+1}\rvert\le R_{\max}$, $T\le T_{\max}$ hầu chắc chắn; (G4) softmax hay Gaussian phương sai cố định với đặc trưng bị chặn. Xe đua vi phạm $T\le T_{\max}$ (lượt có thể dài tùy ý); mục 8, KN 7 nêu cách xử lý.
- Chuỗi định nghĩa → kết quả → phương pháp: độ chệch của phép cực đại, $\beta\ge0$ (Mệnh đề 09.2) → ước lượng kép, không chệch lên (Mệnh đề 09.4) → mục tiêu DQN kép; với $\theta^-=\theta$ là mục tiêu DQN (Hệ quả 09.7) → DQN kép, Q-learning kép → giới hạn: chọn hành động vẫn bằng phép cực đại → chính sách tham số hóa, $J(\theta)$ → hàm điểm, $\mathbb E[\psi]=0$ (Mệnh đề 09.16) → định lý gradient chính sách (Định lý 09.20) → REINFORCE, không chệch (Hệ quả 09.23) → giới hạn: phương sai (Bài 10).
- Giới hạn: DQN kép giảm, không bỏ, độ chệch lên vì $\theta^-$ là bản sao trễ của $\theta$; ước lượng kép có thể chệch âm; DQN kép giữ đủ ba yếu tố của bộ ba bất ổn; REINFORCE học theo chính sách, mỗi lượt dùng một lần, phương sai lớn, chỉ hội tụ tới cực đại địa phương với bước học giảm (Sutton và Barto tr. in 329).

**Các cặp tổng quát–riêng nói rõ trên mặt trang và trong ghi chú** (yêu cầu chung của tác giả; đã kiểm từng cặp):
- mục tiêu DQN là trường hợp riêng của mục tiêu DQN kép khi $\theta^-=\theta$: hành động do $\theta$ chọn được chính $\theta$ đánh giá, nên $Q_\theta(O',\arg\max_{a'}Q_\theta(O',a'))=\max_{a'}Q_\theta(O',a')$; tổng quát hơn, hai mục tiêu bằng nhau mỗi khi hai mạng chọn cùng một hành động ở $O'$ (Hệ quả 09.7). Kiểm trên lượt 1: ở $t=4$, $\theta^-=\theta=(\tfrac38;\tfrac{15}{32})$ vừa đồng bộ, hai mục tiêu cùng $\tfrac{79}{32}$ (mục 3);
- phép cực đại là trường hợp riêng của ước lượng kép khi $\widehat Q^B=\widehat Q^A$ (bỏ giả thiết độc lập): khi đó $\widehat Q^B_{a^*}=\max_a\widehat Q^A_a$; ở Mát cho lại $\tfrac{61}{16}$;
- Q-learning kép và DQN kép không phải cặp tổng quát–riêng: cùng nguyên tắc học kép, khác cách tạo bản thứ hai (hai bảng trên hai nửa mẫu so với bản sao trễ); ghi chú nói "cùng nguyên tắc", không nói "trường hợp riêng";
- chính sách softmax với sở thích tuyến tính $h=\theta^\top x(s,a)$ là trường hợp riêng của chính sách softmax theo sở thích $h(s,a,\theta)$ bất kỳ (Sutton và Barto tr. in 322: sở thích có thể do mạng nơ-ron tính), và cả hai là trường hợp riêng của chính sách tham số hóa; chính sách Gaussian phương sai cố định là trường hợp riêng của Gaussian có $\sigma(s,\theta)$ học được (tr. in 335, Bài tập 09.7);
- chính sách tất định không thuộc lớp softmax (mọi xác suất trong $(0,1)$) mà là giới hạn của nó: trên xe đua, $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}\to-\infty$ cho "luôn chậm", $J\to2$; câu này nối với Bài 01–02 (chính sách tất định là trường hợp con của chính sách ngẫu nhiên), nhưng phải nói rõ: trong lớp chính sách ngẫu nhiên, có; trong lớp softmax, chỉ là giới hạn;
- softmax hai hành động là hàm logistic của hiệu hai sở thích: $\pi_\theta(\mathrm{nh}\mid s)=\sigma(o(s)(\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}))$ (Sutton và Barto Bài tập 13.5(a), Bài tập 09.16);
- định lý gradient chính sách với lượt một bước ($T=1$) cho $\nabla J=\mathbb E[R_1\,\psi_\theta(S_0,A_0)]$, trường hợp riêng mà Bài 10 dùng (ghi chú Bài 10 dòng 107); trên xe đua không có lượt một bước, nên cặp này chỉ ở ghi chú, một câu sau Định lý 09.20;
- học theo chính sách là điều kiện của REINFORCE: lượt phải do chính $\pi_\theta$ sinh ra; khác DQN kép, vốn học khác chính sách nhờ mục tiêu một bước (Mệnh đề 08.9). Tình huống 09.2 nêu giả thiết bị vi phạm khi dùng bộ nhớ phát lại cho REINFORCE.

**Liên kết trên mỗi trang** (giữ như Bài 05–08): mỗi trang nội dung có một câu nối ≤ 12 chữ nêu kết quả được thừa hưởng và nhu cầu mới, tính vào mật độ; storyboard ghi câu này cho từng trang. Mặt trang giữ đúng mức chắc chắn của ghi chú.

**Lệch P1 so với deck nguồn** (ghi vào `review-log.md`; G1b mục 1 có bản đồ từng trang):
- deck nguồn tr. 3–11 (vấn đề của DQN, bộ nhớ phát lại, mạng mục tiêu, Algorithm 1, Atari, câu hỏi thảo luận) trùng Bài 08: chỉ còn "Nhắc lại:" ở A02 và số của Ví dụ 08.11 ở A06;
- tr. 12–13 (sai lệch cực đại, nhiễu $\varepsilon_a$) thành B01–B04, với ví dụ xe đua thay mô tả bằng lời; "sai lệch cực đại" đổi thành "độ chệch của phép cực đại" (bảng thuật ngữ cũ);
- tr. 14–16 (ý tưởng tách, mục tiêu DDQN, đối chiếu) thành B05–B08; tr. 17 (ba tác động) chỉ giữ điều có số trong van Hasselt và cộng sự (2016), ở B13; "chất lượng chính sách tốt hơn" không nguồn số thì bỏ;
- tr. 18 (DDQN không sửa được gì) thành B14; tr. 19 (bộ tối ưu và DDQN) bỏ, chỉ một câu ở ghi chú diễn giả B14: bộ tối ưu đổi cách đi tới mục tiêu, DQN kép đổi mục tiêu (đã có ở Nhận xét 08.19);
- tr. 20–21 (hộp Double Q-learning, lặp hai lần) thành B15–B16, một listing chỉ ghi dòng đổi; tr. 20 có chữ tiếng Anh: viết lại tiếng Việt;
- tr. 22–25 (dựa trên giá trị và dựa trên chính sách, lưới gộp ô xám): ý giữ ở A08 và C01 nhưng ví dụ đổi sang xe đua với đặc trưng mức nóng (TB25, một ví dụ chung); lưới ô xám còn ở ghi chú `## Đọc thêm` (≈ 300 từ) và ghi chú diễn giả C01, kèm lưu ý sai khác có chủ ý đã ghi ở `note-for-author.md` (mục 8, KN 4);
- tr. 26–29 (phân phối đều, phân loại, Gaussian, đặc trưng khoảng cách) gộp vào C01–C04; phân phối đều là trường hợp $\theta=0$ của softmax trên xe đua;
- tr. 30–32 ($J(\theta)=V^\pi(s_1)$, leo đồi, di truyền, bước tăng gradient) thành C05; leo đồi và giải thuật di truyền chỉ một câu ở ghi chú diễn giả (không nguồn số);
- tr. 33 (sai phân hữu hạn) thành C06, vai cách làm thô;
- tr. 34–38 (hàm điểm, softmax, Gaussian, quiz) thành C07–C09; quiz tr. 35, 37 thành "Câu hỏi:" C15; "vấn đề của chính sách Gaussian là gì?" (tr. 38) không có câu trả lời ở nguồn: trả lời bằng điều có nguồn (Sutton và Barto tr. in 335: $\sigma$ phải dương, nên tham số hóa $\sigma=e^{\theta_\sigma^\top x}$) ở ghi chú;
- tr. 39 (định lý gradient chính sách dạng $\mathbb E[\nabla\log\pi\,Q^\pi]$) thành C10–C14, thêm giả thiết (G1)–(G4), dạng quỹ đạo và dạng phân bố chiếm dụng;
- tr. 40 (REINFORCE, $v_t$, vòng $t=1$ đến $T-1$) thành D01–D09; ký hiệu $v_t$ đổi thành $G_t$, chỉ số $t=1$ đổi thành $t=0$; cập nhật trong vòng (nguồn và hộp Sutton và Barto tr. in 328 cập nhật $\theta$ sau từng bước) đổi thành cộng dồn tại $\theta_{\mathrm{old}}$ rồi cập nhật một lần, như ghi chú cũ và Bài 10 (mục 8, KN 9);
- lỗi và chỗ thiếu của deck nguồn (G1b mục 6 kiểm lại): tr. 1 ghi "Bài giảng 10"; tr. 15–16 không có cờ kết thúc; tr. 30 $J(\theta)=V^\pi(s_1)$ với $r(s_1)$ là phần thưởng theo trạng thái, khác quy ước $R_{t+1}$ của học phần; tr. 39 không nêu giả thiết của định lý; tr. 40 thiếu $\gamma^t$.
- thêm: ví dụ chung xe đua cho cả hai nửa (TB25), ước lượng kép với số (Mệnh đề 09.4), Hệ quả 09.7, chạy tay DQN kép nối tiếp Ví dụ 08.11, kiểm định lý bằng sai phân hữu hạn trên xe đua, phép đo phương sai trên xe đua, bỏ $\gamma^t$ (Nota và Thomas 2020, như ghi chú cũ; vai b kiểm tệp).

### Mạch 1. Mở đầu (khung NT11; mã `L09-A`, 11 trang)

Không có trang tiêu đề mạch (NT-RL-18 chỉ cho mạch 2–5). Câu chuyện: Bài 08 dựng DQN với bộ nhớ phát lại và mạng mục tiêu; trên chính lượt 1 của Ví dụ 08.11, mục tiêu DQN dựa vào giá trị ước lượng của một hành động thực ra dẫn tới quá nhiệt, vì phép cực đại chọn ước lượng lớn nhất; cũng phép cực đại đó, khi chọn hành động, chỉ cho chính sách tất định và làm hành động đổi hẳn khi tham số đổi ít; bài có hai bài toán: bớt độ chệch lên của mục tiêu, và học chính sách mà không chọn hành động bằng phép cực đại.

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | A01 | (bìa) | "DQN kép và gradient chính sách: tách chọn khỏi đánh giá, học trực tiếp chính sách", học phần, học kỳ; không dòng luận điểm | — |
| 2 | A02 | Tiên quyết và quy ước | "Nhắc lại:" mục tiêu DQN, mạng mục tiêu, DQN (Định nghĩa 08.10, 08.11, Thuật toán 08.12), Q-learning dạng bảng (Thuật toán 06.22), đặc trưng $x(s)\otimes e_a$ và lớp chính sách tham lam (Ví dụ 07.13), lợi tức và $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (Bài 02, 05); "Ký hiệu:" $\theta$ hai vai (mạch 1–2: mạng Q; mạch 3–4: chính sách), $O_t=S_t$, $\log$ là logarit tự nhiên, $\sigma(z)=1/(1+e^{-z})$ | — |
| 3 | A03 | Mục tiêu học tập | bảng 1.3 | — |
| 4 | A04 | Nội dung | sơ đồ neo + "Tổng kết" | `anchor-max-deck.svg` (mới) |
| 5 | A05 | Vấn đề trung tâm | hộp "Câu hỏi:" 1.1 | — |
| 6 | A06 | Mục tiêu DQN dựa vào một hành động tệ | Ví dụ 09.1: cuối lượt 1 của DQN (Ví dụ 08.11): $\theta=(\tfrac38;-\tfrac{129}{64})$, $\theta^-=(\tfrac38;\tfrac{15}{32})$; ở Nóng ($o=2$): $\mathbf q_\theta(2)=(\tfrac34;-\tfrac{129}{32})$, $\mathbf q_{\theta^-}(2)=(\tfrac34;\tfrac{15}{16})$; mục tiêu DQN của $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$: $y=2+\tfrac12\max(\tfrac34;\tfrac{15}{16})=\tfrac{79}{32}$, giá trị lấy từ "nhanh", trong khi $q_*(\mathrm N,\mathrm{nh})=-10$ | bảng hai hàng ($\theta$, $\theta^-$) × hai cột (chậm, nhanh) ở Nóng, ô được phép cực đại lấy tô |
| 7 | A07 | Giá trị ước lượng vượt mọi lợi tức trên CartPole | Ví dụ 09.2 (giữ ý của Ví dụ 09.1 cũ, rút gọn): phần thưởng $1$ mỗi bước, $\gamma=0{,}99$: mọi lợi tức $<100$; một lần chạy của notebook Bài 08 cho $\max_aQ_\theta(O_0,a)=108{,}5$ khi lợi tức thực là $99{,}3$; một dòng: độ vượt này có cả nguồn khác ngoài phép cực đại (sai số xấp xỉ, dữ liệu đổi theo hành vi) | `cartpole-overestimate.svg` (dùng lại, sửa nhãn ≤ 5 âm tiết) |
| 8 | A08 | Chính sách tham lam trên đặc trưng mức nóng | Ví dụ 09.3: với $x(s,a)=o(s)\,e_a$, mọi chính sách tham lam là "luôn chậm" ($J=v(\mathrm M)=2$) hay "luôn nhanh" ($J=-\tfrac23$) (Ví dụ 07.13); hành động tham lam ở Nóng đổi từ "chậm" sang "nhanh" khi $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$ qua $0$ (như giữa bước $t=2$ và $t=3$ của Ví dụ 08.11); chính sách chọn "nhanh" với xác suất $\tfrac14$ ở Mát và $\tfrac1{10}$ ở Nóng, cũng chỉ phụ thuộc $o(s)$, cho $J=\tfrac{308}{135}\approx2{,}28>2$; $\pi_*$ cho $\tfrac72$ nhưng không đạt được trên đặc trưng này | bảng ba chính sách / $\pi(\mathrm{nh}\mid\mathrm M)$ / $\pi(\mathrm{nh}\mid\mathrm N)$ / $J$ |
| 9 | A09 | Hai bài toán của bài | dạng trang của mục 1.3 ghi chú: bài toán 1: "Đầu vào:" các mẫu chuyển như DQN; "Đầu ra:" mục tiêu bootstrap không chệch lên khi giá trị ước lượng có sai số; bài toán 2: "Đầu vào:" các lượt do chính $\pi_\theta$ sinh, không có mô hình; "Đầu ra:" $\theta$ làm lợi tức kỳ vọng từ trạng thái đầu lớn nhất trong một lớp chính sách khả vi; câu nối hai bài toán (mục 1.1); "Câu hỏi:" mạch 1 | — |
| 10 | A10 | Ứng dụng: học kép và gradient chính sách | bảng mỗi hàng một hệ thống (ô ≤ 6 âm tiết, `CELL6`): DQN kép trên 49 trò chơi Atari (van Hasselt và cộng sự 2016; số do vai b kiểm); mạng chính sách của AlphaGo học tiếp bằng gradient chính sách qua tự chơi (Sutton và Barto §16.6; vai b kiểm trang); notebook của bài: DQN kép và REINFORCE trên CartPole, Lunar Lander, Flappy Bird (và notebook Breakout); nguồn ở ghi chú diễn giả | bảng, không ảnh raster |
| 11 | A11 | Khung chung | đối tượng, giả thiết, chuỗi định nghĩa → kết quả → phương pháp (mục 2, "Khung chung"), bảng ba cột hai hàng (nửa 1, nửa 2) | — |

- **Câu vào:** bìa. **Câu ra** (A11): "Phép cực đại làm lệch mục tiêu và làm chính sách nhảy bậc."
- **Câu hỏi** (A09): "Trên xe đua, với $x(s,a)=o(s)\,e_a$, một chính sách chọn 'nhanh' với xác suất $\tfrac14$ ở Mát và $\tfrac1{10}$ ở Nóng. So với chính sách tham lam tốt nhất trên cùng đặc trưng, lợi tức kỳ vọng từ Mát của nó thế nào?" Phương án: thấp hơn, vì chính sách tối ưu của MDP là tất định (nhầm lẫn có nguồn: chuyển kết luận dạng bảng sang lớp bị giới hạn; Sutton và Barto tr. in 323 nói ngược lại cho xấp xỉ hàm) / bằng nhau / cao hơn: $\tfrac{308}{135}$ so với $2$ / không so được vì chính sách ngẫu nhiên không có giá trị (nhầm $v_\pi$ chỉ cho chính sách tất định); lời giải trên mặt trang (fragment): cao hơn, $\tfrac{308}{135}\approx2{,}28>2$.
- **Ví dụ của mạch** (NT23): không chạy tay thuật toán; số của Ví dụ 08.11 và một bảng ba giá trị $J$.
- **Ghi chú:** `## 1. Phép cực đại trong học giá trị hành động` (≈ 1 150 từ): đoạn mở (≈ 150: kết quả thừa hưởng, hai bài toán, hình sơ đồ neo); `### 1.1 Mục tiêu DQN chệch lên` (≈ 350: Ví dụ 09.1, 09.2); `### 1.2 Chính sách tham lam bị giới hạn và đổi đột ngột` (≈ 300: Ví dụ 09.3, câu có nguồn Sutton và Barto tr. in 322–324); `### 1.3 Hai bài toán của chương` (≈ 150: hai bài toán dạng "đầu vào, đầu ra, giới hạn", không đánh số khối; mục 8, KN 5); `### 1.4 Ứng dụng` (≈ 120); "Câu hỏi tự kiểm tra" (≈ 80).
- **Bỏ** so với bản cũ: đoạn "Câu trả lời của từng mục" (≈ 450 từ, dòng 100–108 cũ: thuộc "Tổng kết"); hình `central-problem.svg`; lưới gộp trạng thái của §4 cũ sang Đọc thêm.

### Mạch 2. Chệch dương của phép cực đại và DQN kép (bài toán 1: tính chất, thuật toán chính, thuật toán phụ; mã `L09-B`, 19 trang)

Câu chuyện: phép cực đại trên các ước lượng không chệch có nhiễu cho kỳ vọng không nhỏ hơn giá trị đúng lớn nhất, vì cùng các ước lượng vừa chọn hành động thắng vừa báo giá trị của nó; ở Mát của xe đua, độ chệch là $\tfrac5{16}$, ở Nóng là $0$ vì hai giá trị đúng cách nhau xa so với nhiễu; chọn bằng một bản và đánh giá bằng bản độc lập thứ hai thì kỳ vọng không vượt giá trị đúng lớn nhất ($\tfrac{53}{16}$ ở Mát, chệch $-\tfrac3{16}$); DQN kép dùng mạng trực tuyến làm bản chọn và mạng mục tiêu làm bản đánh giá, nên chỉ đổi một hàm con của DQN; ngay sau đồng bộ, $\theta^-=\theta$ và DQN kép trùng DQN; hai mạng là bản sao trễ của nhau nên giả thiết độc lập chỉ thỏa gần đúng, độ chệch giảm phải đo bằng thực nghiệm; Q-learning kép dạng bảng học hai bảng trên hai nửa mẫu, gần giả thiết độc lập hơn.

Trang tiêu đề `L09-B00`, `id="mach-2"`: "2." + h2 "Chệch dương của phép cực đại và DQN kép" + `p.strand-keys strand-keys-list`, năm cụm (kiến thức thu được, NT-RL-18):
- phép cực đại trên ước lượng không chệch cho kỳ vọng không nhỏ hơn giá trị đúng lớn nhất
- ước lượng kép với hai bản độc lập không chệch lên
- mục tiêu DQN kép: mạng trực tuyến chọn, mạng mục tiêu đánh giá
- mục tiêu DQN là mục tiêu DQN kép khi hai mạng trùng nhau
- Q-learning kép cập nhật một trong hai bảng ở mỗi bước

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | B00 | (tiêu đề mạch) | như trên | `anchor-max-l2.svg` |
| 2 | B01 | Độ chệch của phép cực đại | nhu cầu: A06; trực quan một câu: phép cực đại ưu tiên hành động có nhiễu dương; Định nghĩa 09.1 (đầy đủ tầng): ước lượng $\widehat Q_a=q_a+\varepsilon_a$, $\mathbb E[\varepsilon_a]=0$; $\beta=\mathbb E[\max_a\widehat Q_a]-\max_aq_a$; hai thuộc tính có nhãn đậm: tính cho một trạng thái kế cố định; so kỳ vọng của giá trị báo cáo với giá trị đúng lớn nhất; `\underbrace` hai phần | — |
| 3 | B02 | Độ chệch ở Mát: bốn cặp nhiễu | Ví dụ 09.4 (ví dụ 1, tính tay): $q_*(\mathrm M,\cdot)=(\tfrac{11}4;\tfrac72)$, nhiễu $\pm1$ độc lập xác suất $\tfrac12$; bảng bốn cặp $(\widehat Q_{\mathrm{ch}};\widehat Q_{\mathrm{nh}})$: $(\tfrac74;\tfrac52)$, $(\tfrac74;\tfrac92)$, $(\tfrac{15}4;\tfrac52)$, $(\tfrac{15}4;\tfrac92)$; cực đại $\tfrac52,\tfrac92,\tfrac{15}4,\tfrac92$; $\mathbb E[\max]=\tfrac{61}{16}$; $\beta=\tfrac{61}{16}-\tfrac72=\tfrac5{16}$; mục tiêu của $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$ chệch $\tfrac12\cdot\tfrac5{16}=\tfrac5{32}$ | bảng bốn hàng, cực đại tô |
| 4 | B03 | Độ chệch: ví dụ và phi ví dụ | ví dụ 2 khác ở đặc điểm không thiết yếu: ở Nóng, $q_*(\mathrm N,\cdot)=(\tfrac52;-10)$, cùng nhiễu: $\widehat Q_{\mathrm{ch}}\ge\tfrac32>-9\ge\widehat Q_{\mathrm{nh}}$, nên $\beta=0$; độ lớn của $\beta$ phụ thuộc khoảng cách hai giá trị đúng (hai hành động, nhiễu $\pm1$: $\beta=\max(0;\tfrac{2-d}4)$, $d=\lvert q_1-q_2\rvert$; vai b A1); phi ví dụ NT-RL-20: "Ước lượng $\widehat Q_a=q_a-1$ ở mọi hành động chệch xuống một đơn vị. Nó vi phạm giả thiết không chệch, nên phép cực đại cho $\beta=-1<0$"; liên hệ thực tế: CartPole (A07) | hai bảng nhỏ cùng khung: Mát, Nóng |
| 5 | B04 | Phép cực đại không chệch xuống | Mệnh đề 09.2 ("Giả thiết:" $\mathcal A$ hữu hạn, ước lượng khả tích; "Kết luận:" $\mathbb E[\max_a\widehat Q_a]\ge\max_a\mathbb E[\widehat Q_a]$; với ước lượng không chệch $\beta\ge0$; dấu bằng khi và chỉ khi một hành động có giá trị đúng lớn nhất luôn đạt cực đại của ước lượng); "Chứng minh." một dòng: $\max_a\widehat Q_a\ge\widehat Q_b$ với mọi $b$, lấy kỳ vọng rồi cực đại theo $b$; tính chất có số: $m$ hành động cùng giá trị, nhiễu $\pm1$: $\beta=1-2^{1-m}$ ($m=2$: $\tfrac12$; $m=4$: $\tfrac78$; vai b A2) | — |
| 6 | B05 | Ước lượng kép | Định nghĩa 09.3 (gọn): hai bản $\widehat Q^A$, $\widehat Q^B$; $a^*=\arg\max_a\widehat Q^A_a$ (hòa chọn hành động đầu); ước lượng kép $\widehat Q^B_{a^*}$; ví dụ ở Mát: bản A chọn "nhanh" ở ba cặp, "chậm" ở một: $\mathbb E[\widehat Q^B_{a^*}]=\tfrac34\cdot\tfrac72+\tfrac14\cdot\tfrac{11}4=\tfrac{53}{16}$, chệch $-\tfrac3{16}$; phi ví dụ NT-RL-20: "Nếu bản B chính là bản A, bản đánh giá biết hành động nào đã thắng. Ước lượng trở về phép cực đại và cho lại $\tfrac{61}{16}$" (trường hợp riêng, nêu tên); Sutton và Barto tr. in 135 (chia mẫu làm hai tập) | hai hàng bản A, bản B; mũi tên "chọn" ở A, "đánh giá" ở B |
| 7 | B06 | Ước lượng kép không chệch lên | Mệnh đề 09.4 ("Giả thiết:" hai vector độc lập, $\widehat Q^B$ không chệch, khả tích, $a^*$ là hàm của $\widehat Q^A$; "Kết luận:" $\mathbb E[\widehat Q^B_{a^*}]=\mathbb E[q_{a^*}]\le\max_aq_a$; dấu bằng khi bản A luôn chọn đúng); "Ý tưởng chứng minh" ba dòng (điều kiện theo bản A, tính chất tháp, $q_{a^*}\le\max q$); hệ quả có số: ở Mát độ chệch $-\tfrac3{16}$, nhỏ hơn về độ lớn so với $+\tfrac5{16}$ của một bản | — |
| 8 | B07 | Ý tưởng DQN kép: một mục tiêu | "tương tự DQN nhưng khác ở: hành động ở $O'$ do mạng trực tuyến chọn, mạng mục tiêu đánh giá"; một mục tiêu tính tay (Ví dụ 09.5) trên $\tau_0$ với $\theta$, $\theta^-$ của A06: $a^*=\arg\max\mathbf q_\theta(2)=\mathrm{ch}$ ($\tfrac34>-\tfrac{129}{32}$); $y=2+\tfrac12\,Q_{\theta^-}(2,\mathrm{ch})=2+\tfrac12\cdot\tfrac34=\tfrac{19}8$; DQN: $\tfrac{79}{32}$; hiệu $\tfrac3{32}=\tfrac12(\tfrac{15}{16}-\tfrac34)$ | bảng hai hàng của A06, thêm khung "chọn" ở hàng $\theta$, mũi tên "đánh giá" sang hàng $\theta^-$ (`ddqn-example.svg` vẽ lại với số xe đua) |
| 9 | B08 | Mục tiêu DQN kép | Định nghĩa 09.5 (gọn): $y_i=R_i+\gamma(1-Z_i)\,Q_{\theta^-}(O'_i,a_i^*)$, $a_i^*=\arg\max_{a'}Q_\theta(O'_i,a')$, cả hai không lấy gradient; `\underbrace` ba phần: phần thưởng, mặt nạ kết thúc, giá trị do $\theta^-$ báo tại hành động do $\theta$ chọn; Hệ quả 09.7 (trường hợp riêng): khi $\theta^-=\theta$, hay khi hai mạng cùng chọn một hành động ở $O'_i$, mục tiêu DQN kép bằng mục tiêu DQN; khi $Z_i=0$ luôn có $y^{\text{kép}}_i\le y^{\text{DQN}}_i$; trên A06: $\tfrac{19}8<\tfrac{79}{32}$ | — |
| 10 | B09 | Thuật toán DQN kép | Thuật toán 09.6: "Đầu vào:", "Đầu ra:" như Thuật toán 08.12; thân chính gọi `CHỌN-ε-THAM-LAM`, `LƯU-MẪU`, `RÚT-LÔ`, `MỤC-TIÊU-DQN-KÉP` (tô), `BƯỚC-GRADIENT`, `ĐỒNG-BỘ`; hàm con mới: `MỤC-TIÊU-DQN-KÉP`$(B,\theta,\theta^-,\gamma)$: $a_i^*\leftarrow\arg\max_{a'}Q_\theta(O'_i,a')$; $y_i\leftarrow R_i+\gamma(1-Z_i)Q_{\theta^-}(O'_i,a_i^*)$; ≤ 14 dòng mỗi cột | — |
| 11 | B10 | Chạy tay DQN kép trên lượt 1 và một bước tiếp | Ví dụ 09.6: $N=4$, $\lvert B\rvert=2$, $N_{\mathrm{start}}=2$, $F=1$, $C=2$, $\alpha=\tfrac14$, lô như Ví dụ 08.11 ở $t=2,3,4$ và lô $\{\tau_2,\sigma_0\}$ ở $t=5$ ($\sigma_0=(\mathrm M,\mathrm{ch},1,\mathrm M)$, chuyển đầu của lượt 2, ghi đè $\tau_0$); mỗi fragment một hàm con; bảng như Ví dụ 08.11 thêm cột $a^*$: $t=2,3$: $\theta^-=0$, mọi giá trị ở $O'$ bằng $0$, hai mục tiêu trùng; $t=4$: $\theta^-=\theta$ vừa đồng bộ, trùng (Hệ quả 09.7); $t=5$: $a^*(\tau_2)=\mathrm{ch}$, $a^*(\sigma_0)=\mathrm{ch}$; $y=(\tfrac{19}8;\tfrac{19}{16})$, $q=(-\tfrac{129}{64};\tfrac38)$, $\delta=(\tfrac{281}{64};\tfrac{13}{16})$, $\theta=(\tfrac{61}{128};-\tfrac{751}{512})$, $k_{\mathrm{opt}}=4$, đồng bộ | — |
| 12 | B11 | Chạy tay: so với DQN | dòng kết quả ở $t=5$: DQN $y=(\tfrac{79}{32};\tfrac{79}{64})$, $\delta=(\tfrac{287}{64};\tfrac{55}{64})$, $\theta=(\tfrac{247}{512};-\tfrac{745}{512})$; DQN kép $\theta=(\tfrac{244}{512};-\tfrac{751}{512})$: cả hai tọa độ nhỏ hơn; ở $\sigma_0$, DQN kép chọn "chậm" ở Mát dù $q_*(\mathrm M,\mathrm{nh})>q_*(\mathrm M,\mathrm{ch})$, vì $\theta_{\mathrm{nh}}$ dùng chung cho hai trạng thái: mục tiêu thấp hơn không có nghĩa là đúng hơn ở mọi mẫu | — |
| 13 | B12 | Cài đặt | không mã: tính $a^*$ bằng mạng trực tuyến trên $O'$ trong khối không lấy gradient, lấy giá trị của mạng mục tiêu tại chỉ số đó (`argmax`, `gather`), nhân mặt nạ $1-Z$; cờ cắt ngắn $U$ không vào mục tiêu; mỗi bước tối ưu ba lần tính xuôi trên lô (mạng trực tuyến trên $O$ và $O'$, mạng mục tiêu trên $O'$) so với hai của DQN; notebook: `dqn_loss_double`, tùy chọn `double` (vai b kiểm tên) | — |
| 14 | B13 | Đánh giá: chi phí và kết quả có nguồn | chi phí: thêm một lần tính xuôi mỗi bước tối ưu, không thêm tham số, không thêm bộ nhớ (van Hasselt và cộng sự 2016); kết quả (van Hasselt và cộng sự 2016, vai b kiểm trang): đánh giá cao xuất hiện ở cả 49 trò Atari (tr. 5); trung vị điểm chuẩn hóa $93{,}5\%$ (DQN) và $114{,}7\%$ (DQN kép), cùng siêu tham số của DQN (Bảng 1, tr. 5); ở Wizard of Wor và Asterix, giá trị ước lượng của DQN tăng vọt đúng lúc điểm giảm (Hình 3); notebook: so ghép cặp trên Lunar Lander (Tình huống 09.1) | bảng |
| 15 | B14 | Đánh giá: phạm vi bảo đảm | Nhận xét 09.9: $\theta^-$ là bản sao trễ của $\theta$, huấn luyện trên cùng bộ nhớ, nên Mệnh đề 09.4 không áp dụng; độ chệch lên giảm nhưng không bảo đảm hết; ước lượng kép có thể chệch âm (B05); DQN kép đổi mục tiêu, không đổi ba yếu tố của bộ ba bất ổn (Nhận xét 08.17); cận dưới của van Hasselt và cộng sự (2016, Định lý 1) cho mục tiêu DQN, nếu vai b xác nhận giả thiết và trang | — |
| 16 | B15 | Q-learning kép dạng bảng | thuật toán phụ, vòng rút gọn: ý tưởng một câu ("tương tự Q-learning nhưng khác ở: hai bảng, mỗi bước cập nhật một bảng, bảng kia đánh giá"); Thuật toán 09.10: listing Thuật toán 06.22, tô hai dòng đổi: hành vi theo $Q_1+Q_2$; với xác suất $\tfrac12$ cập nhật $Q_1$ với mục tiêu $R+\gamma(1-Z)\,Q_2(S',\arg\max_aQ_1(S',a))$, ngược lại đổi vai (Sutton và Barto tr. in 136) | — |
| 17 | B16 | Q-learning kép: một bước tính tay | Ví dụ 09.7: lượt 1, $Q_1=Q_2=0$, $\alpha=\tfrac14$, đồng xu $Q_1,Q_2,Q_1,Q_2$, hòa chọn "chậm": $\tau_0\to Q_1(\mathrm M,\mathrm{nh})=\tfrac12$; $\tau_1\to Q_2(\mathrm N,\mathrm{ch})=\tfrac14$; $\tau_2$: $a^*=\arg\max Q_1(\mathrm N,\cdot)=\mathrm{ch}$, $y=2+\tfrac12\cdot\tfrac14=\tfrac{17}8$, $Q_1(\mathrm M,\mathrm{nh})=\tfrac12+\tfrac14(\tfrac{17}8-\tfrac12)=\tfrac{29}{32}$; $\tau_3\to Q_2(\mathrm N,\mathrm{nh})=-\tfrac52$; Q-learning một bảng cùng lượt: $Q(\mathrm M,\mathrm{nh})=\tfrac{117}{128}$, $Q(\mathrm N,\mathrm{ch})=\tfrac5{16}$; đánh giá một dòng: hội tụ tới $q_*$ dưới giả thiết như Định lý 06.24 (van Hasselt 2010; vai b kiểm), bộ nhớ gấp đôi, tính toán mỗi bước như Q-learning (Sutton và Barto tr. in 135); Ví dụ 6.7 của Sutton và Barto ở ghi chú diễn giả | — |
| 18 | B17 | Câu hỏi: hai mục tiêu ngay sau đồng bộ | "Ngay sau một lần đồng bộ ($\theta^-=\theta$), mục tiêu DQN kép của một mẫu chuyển không kết thúc so với mục tiêu DQN thế nào?" Phương án: luôn nhỏ hơn (nghĩ DQN kép luôn hạ mục tiêu) / bằng nhau / lớn hơn / tùy phần thưởng; lời giải trên mặt trang: bằng nhau, Hệ quả 09.7; trên lượt 1, bước $t=4$ cho cùng $\tfrac{79}{32}$ | — |
| 19 | B18 | Bài tập: Q-learning kép kỳ vọng | đề Bài tập 09.12 (Sutton và Barto Bài tập 6.13, chỉ đề) | — |

- **Câu vào:** "Phép cực đại làm lệch mục tiêu và làm chính sách nhảy bậc." **Câu ra** (B18): "Hành động vẫn được chọn bằng phép cực đại."
- **Câu hỏi:** B17, sau ý chính cuối (B16 là thuật toán phụ; ý chính cuối của thuật toán chính là B14). Hiểu lầm có nguồn: deck nguồn tr. 17 (DDQN "giảm sai lệch đánh giá quá cao", dễ đọc thành "mục tiêu luôn thấp hơn"); van Hasselt và cộng sự (2016) chọn $\theta^-$ làm bản đánh giá với lý do tiết kiệm tính toán, không vì độc lập (vai b kiểm câu).
- **Ví dụ của mạch** (NT23): DQN kép trên lượt 1 và bước $t=5$ (B07 một mục tiêu, B10 bảng đủ, B11 kết quả). B02–B06 là ví dụ của tính chất (bước 4), B16 là bước tay của thuật toán phụ.
- **Khái niệm** (GC-RL-23, NT-RL-19): độ chệch của phép cực đại (đầy đủ, B01–B04, nhu cầu A06), ước lượng kép (gọn, B05–B06), mục tiêu DQN kép (gọn, B08). Bảng khái niệm ở cuối mục 2.
- **Ghi chú:** `## 2. Chệch dương của phép cực đại và DQN kép` (≈ 3 200 từ):
  - đoạn mở (≈ 80);
  - `### 2.1 Độ chệch của phép cực đại` (≈ 700): Định nghĩa 09.1, Ví dụ 09.4 (Mát, Nóng, phi ví dụ), Mệnh đề 09.2 có chứng minh;
  - `### 2.2 Ước lượng kép` (≈ 500): Định nghĩa 09.3, Ví dụ 09.5 cũ thành câu trong Định nghĩa, Mệnh đề 09.4 có chứng minh;
  - `### 2.3 Thuật toán DQN kép` (≈ 800 + khối ```` ```python fold ```` `double_dqn_target`): Ví dụ 09.5 (một mục tiêu), Định nghĩa 09.5, Thuật toán 09.6, Hệ quả 09.7, Ví dụ 09.6 (chạy tay);
  - `### 2.4 Cài đặt` (≈ 250): Nhận xét 09.8;
  - `### 2.5 Chi phí, kết quả thực nghiệm và phạm vi bảo đảm` (≈ 400): Nhận xét 09.9;
  - `### 2.6 Q-learning kép dạng bảng` (≈ 350 + khối fold `double_q_update`): Thuật toán 09.10, Ví dụ 09.7;
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: §2 "Phép cực đại trong mục tiêu DQN" (519 → 0, ý sang §1.1), §2 "Độ chệch…" (1 298 → 700; Ví dụ 09.2–09.3 thay bằng số xe đua, phản ví dụ Cauchy sang Đọc thêm, Nhận xét 09.3 thành phương án sai của "Câu hỏi:"), §3 "Ước lượng kép" (840 → 500), "Mục tiêu và thuật toán Double DQN" (570 → 800 vì thêm chạy tay), "Phạm vi" (284 → 450 cùng kết quả có nguồn), "Double Q-learning" (894 → 350; bảng ba phương pháp sang "Tổng kết").

### Mạch 3. Chính sách tham số hóa và định lý gradient chính sách (bài toán 2: tính chất; mã `L09-C`, 17 trang)

Câu chuyện: thay vì suy chính sách từ phép cực đại trên $Q$, chúng ta học trực tiếp một phân phối hành động $\pi_\theta(\cdot\mid s)$ khả vi theo $\theta$; chính sách softmax theo sở thích tuyến tính trên đúng đặc trưng mức nóng của Bài 07–08 cho xác suất đổi mượt theo $\theta$ và đạt $J=\tfrac{308}{135}$, hơn mọi chính sách tham lam trên đặc trưng đó; độ tốt của $\theta$ là $J(\theta)=\mathbb E_{\pi_\theta}[G_0]$, tính được trên xe đua bằng hệ Bellman nhưng tác tử không có mô hình; cách làm thô ước lượng gradient bằng sai phân hữu hạn, cần ước lượng $J$ tại $d+1$ điểm, mỗi điểm nhiều lượt; hàm điểm $\nabla_\theta\log\pi_\theta$ viết đạo hàm của một kỳ vọng thành kỳ vọng tính được từ mẫu, có trung bình $0$ theo hành động; với xác suất quỹ đạo, động lực bị khử khi lấy $\nabla\log$, và định lý gradient chính sách viết $\nabla J$ thành kỳ vọng theo lượt của $\sum_t\gamma^tG_t\psi_t$; trên xe đua tại $\theta=0$, định lý cho $(\tfrac{414}{289};-\tfrac{414}{289})$, sai phân với $\epsilon=0{,}1$ cho $(1{,}402;-1{,}452)$.

Trang tiêu đề `L09-C00`, `id="mach-3"`: "3." + h2 "Chính sách tham số hóa và định lý gradient chính sách" + `p.strand-keys strand-keys-list`, năm cụm:
- chính sách tham số hóa là phân phối hành động khả vi theo tham số
- chính sách ngẫu nhiên có thể tốt hơn mọi chính sách tham lam trên cùng đặc trưng
- hàm điểm của chính sách softmax: đặc trưng trừ đặc trưng trung bình
- kỳ vọng của hàm điểm theo hành động bằng không
- định lý gradient chính sách viết gradient của lợi tức kỳ vọng thành kỳ vọng theo lượt

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | C00 | (tiêu đề mạch) | như trên | `anchor-max-l3.svg` |
| 2 | C01 | Chính sách tham số hóa | nhu cầu: A08; trực quan: một núm $\theta$ vặn xác suất, không qua phép cực đại; Định nghĩa 09.11 (đầy đủ tầng): $\pi_\theta(\cdot\mid s)$ là phân phối trên $\mathcal A$ với mỗi $s$; ba thuộc tính có nhãn đậm: phân phối trên hành động, khả vi theo $\theta\in\mathbb R^d$, mọi xác suất dương (Sutton và Barto tr. in 322, để còn khám phá) | sơ đồ: $s$ → $\theta$ → phân phối hai cột |
| 3 | C02 | Chính sách softmax trên xe đua | Định nghĩa 09.12(a) (phụ): softmax theo sở thích $h(s,a,\theta)$, sở thích tuyến tính $h=\theta^\top x(s,a)$; ví dụ 1 (Ví dụ 09.8): $x(s,a)=o(s)\,e_a$, cùng đặc trưng của Bài 07–08: $\pi_\theta(\mathrm{nh}\mid s)=\sigma(o(s)(\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}))$; $\theta=0$: $\tfrac12$ ở cả hai; $\theta=(0;-\ln3)$: $\tfrac14$ ở Mát, $\tfrac1{10}$ ở Nóng; một câu: cùng đặc trưng với mạng Q không tầng ẩn (Hệ quả 08.3) | hai thanh xác suất cho hai $\theta$ |
| 4 | C03 | Chính sách tham số hóa: ví dụ và phi ví dụ | ví dụ 2 khác ở đặc điểm không thiết yếu (miền hành động liên tục): Định nghĩa 09.12(b), Gaussian $\mathcal N(\mu_\theta(s),\sigma^2)$, $\mu_\theta(s)=\theta^\top x(s)$, $\sigma$ cố định; phi ví dụ NT-RL-20: "Chính sách ε-tham lam theo $Q_w$ có tham số $w$ nhưng không khả vi theo $w$. Khi hiệu hai giá trị ở Nóng đổi dấu, xác suất chọn 'nhanh' nhảy từ $\tfrac\varepsilon2$ lên $1-\tfrac\varepsilon2$"; liên hệ thực tế: mạng chính sách của AlphaGo (softmax trên nước đi; vai b kiểm), notebook (softmax trên CartPole, Lunar Lander, Flappy Bird) | hai hình nhỏ cùng khung: xác suất theo $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$ của softmax (đường cong) và của ε-tham lam (bậc thang) |
| 5 | C04 | Trường hợp riêng và chính sách tất định | tập lồng: softmax tuyến tính ⊂ softmax theo sở thích (sở thích do mạng tính; Sutton và Barto tr. in 322) ⊂ chính sách tham số hóa; Gaussian $\sigma$ cố định ⊂ Gaussian $\sigma$ học được; chính sách tất định là giới hạn của softmax, không thuộc lớp: $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}\to-\infty$ cho "luôn chậm"; softmax hai hành động là hàm logistic (Bài tập 09.16) | tập lồng, có công thức nối |
| 6 | C05 | Hàm mục tiêu | Định nghĩa 09.13 (gọn): $J(\theta)=\mathbb E_{\pi_\theta}[G_0]=v_{\pi_\theta}(s_0)$ (Sutton và Barto (13.4), có chiết khấu); khác mục tiêu hồi quy $y_i$ của mạch 2; trên xe đua (Ví dụ 09.9), $s_0=\mathrm M$, giải hệ Bellman: $J(0)=\tfrac{24}{17}\approx1{,}41$; $J(0;-\ln3)=\tfrac{308}{135}\approx2{,}28$; cực đại trên lớp $\approx2{,}29$ tại $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}\approx-1{,}27$; tham lam tốt nhất $2$; bước tăng gradient $\theta\leftarrow\theta+\alpha\,\widehat{\nabla J}$ | đồ thị $J$ theo $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$, vạch ngang $2$ |
| 7 | C06 | Cách làm thô: sai phân hữu hạn | $\partial_kJ\approx(J(\theta+\epsilon u_k)-J(\theta))/\epsilon$; trên xe đua tại $\theta=0$, $\epsilon=0{,}1$, với $J$ tính đúng: $(1{,}402;-1{,}452)$; khi $J$ chỉ ước lượng được từ lượt, mỗi tọa độ cần thêm một ước lượng $J$ từ nhiều lượt, $d+1$ ước lượng cho một gradient; sai số của hai ước lượng $J$ bị chia cho $\epsilon$ (deck nguồn tr. 33: "đơn giản, nhiễu lớn, kém hiệu quả") | — |
| 8 | C07 | Hàm điểm | nhu cầu: C06; trực quan: hướng làm tăng log xác suất của hành động đã làm; đẳng thức $\nabla_\theta\pi_\theta=\pi_\theta\nabla_\theta\log\pi_\theta$; Định nghĩa 09.14 (đầy đủ tầng): $\psi_\theta(s,a)=\nabla_\theta\log\pi_\theta(a\mid s)$; thuộc tính: vector cùng chiều $\theta$, xác định khi $\pi_\theta(a\mid s)>0$ | — |
| 9 | C08 | Hàm điểm của softmax và Gaussian | Mệnh đề 09.15: (a) softmax tuyến tính: $\psi=x(s,a)-\sum_b\pi_\theta(b\mid s)x(s,b)$ (Sutton và Barto (13.9), Bài tập 13.3); (b) Gaussian $\sigma$ cố định: $\psi=(a-\mu_\theta(s))\,x(s)/\sigma^2$; ví dụ 1 trên xe đua tại $\theta=0$: $\psi(\mathrm M,\mathrm{ch})=(\tfrac12;-\tfrac12)$, $\psi(\mathrm M,\mathrm{nh})=(-\tfrac12;\tfrac12)$, $\psi(\mathrm N,\mathrm{ch})=(1;-1)$, $\psi(\mathrm N,\mathrm{nh})=(-1;1)$; ví dụ 2 (Gaussian): $x(s)=(1;2)$, $\theta=0$, $\sigma^2=1$, $a=1{,}5$: $\psi=(1{,}5;3)$ | bảng bốn cặp $(s,a)$ / $\pi$ / $\psi$ |
| 10 | C09 | Hàm điểm: kỳ vọng bằng không và phi ví dụ | Mệnh đề 09.16 ($\mathbb E_{A\sim\pi_\theta(\cdot\mid s)}[c\,\psi_\theta(s,A)]=0$ với $c$ không phụ thuộc $A$, cần miền hỗ trợ không đổi); kiểm ở Mát: $\tfrac12(\tfrac12;-\tfrac12)+\tfrac12(-\tfrac12;\tfrac12)=0$; phi ví dụ NT-RL-20: "Chính sách tất định 'luôn chậm' có $\pi(\mathrm{nh}\mid s)=0$. Hàm điểm của 'nhanh' không xác định vì $\log0$, nên chính sách này không có gradient theo kiểu trên"; liên hệ thực tế: thư viện tính $\psi$ bằng tự động lấy đạo hàm của $\log\pi$ | — |
| 11 | C10 | Quỹ đạo và xác suất quỹ đạo | Định nghĩa 09.17 (phụ): $\tau=(S_0,A_0,R_1,\dots,S_T)$, $p_\theta(\tau)=\mu_0(S_0)\prod_t\pi_\theta(A_t\mid S_t)\,p(S_{t+1},R_{t+1}\mid S_t,A_t)$; Bổ đề 09.18: $\nabla\log p_\theta(\tau)=\sum_t\psi_t$, động lực bị khử; trên lượt 1 tại $\theta=0$: $p_\theta(\text{lượt 1})=\tfrac1{128}$ ($\tfrac12$ mỗi hành động, $\tfrac12$ mỗi chuyển ngẫu nhiên), $\sum_t\psi_t=(-1;1)$ | dòng thời gian bốn bước, mỗi bước một thừa số |
| 12 | C11 | Định lý gradient chính sách | Định lý 09.20 ("Giả thiết:" (G1)–(G4), với (G3) theo mục 8, KN 7; "Kết luận:" $\nabla J(\theta)=\mathbb E_{\pi_\theta}[\sum_{t=0}^{T-1}\gamma^tG_t\,\psi_\theta(S_t,A_t)]$); `\underbrace` ba phần: trọng số chiết khấu, lợi tức từ $t$, hàm điểm; "Ý nghĩa:" không cần đạo hàm của động lực, nên ước lượng được từ lượt mà không có mô hình; trường hợp riêng $T=1$ ở ghi chú | — |
| 13 | C12 | Ý tưởng chứng minh: định lý gradient chính sách | bốn bước: $\nabla J=\nabla\int p_\theta G_0=\mathbb E[G_0\nabla\log p_\theta]$ (đổi thứ tự đạo hàm và tích phân, cần (G3), (G4)); Bổ đề 09.18 thay $\nabla\log p_\theta$ bằng $\sum_t\psi_t$; Bổ đề 09.19: phần thưởng trước $t$ nhân $\psi_t$ có kỳ vọng $0$ (Mệnh đề 09.16 và tính chất tháp); còn lại $\sum_t\gamma^tG_t\psi_t$ | dòng thời gian: phần thưởng trước $t$ mờ, sau $t$ đậm (`past-reward-timeline.svg` dùng lại, sửa nhãn) |
| 14 | C13 | Kiểm định lý trên xe đua | Ví dụ 09.10: tại $\theta=0$, từ hệ Bellman: $\nabla J(0)=(\tfrac{414}{289};-\tfrac{414}{289})\approx(1{,}433;-1{,}433)$; sai phân $\epsilon=0{,}1$: $(1{,}402;-1{,}452)$; kỳ vọng đúng của $\sum_t\gamma^tG_t\psi_t$ dưới $\pi_0$ (tính bằng chuỗi hấp thụ): $(\tfrac{414}{289};-\tfrac{414}{289})$, trùng $\nabla J(0)$; diễn giải: giảm xác suất "nhanh" làm tăng $J$ tại chính sách đều | bảng ba cách, cùng cột |
| 15 | C14 | Dạng phân bố chiếm dụng | Hệ quả 09.21 (gọn, Bài 10 dùng): $\nabla J=\tfrac1{1-\gamma}\mathbb E_{S\sim\nu^\pi_\gamma,A\sim\pi_\theta}[q_\pi(S,A)\psi_\theta(S,A)]$, $\nu^\pi_\gamma(s)=(1-\gamma)\sum_t\gamma^t\Pr(S_t=s)$; thêm giả thiết MDP hữu hạn, trạng thái hấp thụ; chứng minh ở Đọc thêm; một câu nối deck nguồn tr. 39 ($\mathbb E[\nabla\log\pi\,Q^\pi]$) | — |
| 16 | C15 | Câu hỏi: hàm điểm của hành động hiếm | "Tại $\theta=(0;-\ln3)$, ở Mát $\pi_\theta(\mathrm{nh}\mid\mathrm M)=\tfrac14$. Hàm điểm $\psi_\theta(\mathrm M,\mathrm{nh})$ bằng?" Phương án $(0;1)$ (quên trừ đặc trưng trung bình) / $(-\tfrac34;\tfrac34)$ / $(-\tfrac14;\tfrac14)$ (nhầm trọng số) / $(\tfrac34;-\tfrac34)$ (nhầm dấu); lời giải trên mặt trang: $x(\mathrm M,\mathrm{nh})-\mathbb E[x]=(0;1)-(\tfrac34;\tfrac14)=(-\tfrac34;\tfrac34)$; hành động hiếm có hàm điểm dài hơn | — |
| 17 | C16 | Bài tập: hàm điểm của softmax tuyến tính | đề Bài tập 09.14 (Sutton và Barto Bài tập 13.3, chỉ đề) | — |

- **Câu vào:** "Hành động vẫn được chọn bằng phép cực đại." **Câu ra** (C16): "Gradient là một kỳ vọng theo lượt; cần lấy mẫu nó."
- **Câu hỏi:** C15, sau ý chính cuối của phần hàm điểm; định lý có phép kiểm số riêng ở C13. Hiểu lầm có nguồn: deck nguồn tr. 35 (quiz hàm điểm softmax), Sutton và Barto tr. in 327 (hành động ít được chọn có hàm điểm chia cho xác suất nhỏ).
- **Ví dụ của mạch** (NT23): chính sách softmax trên xe đua: $J$ (C05), hàm điểm (C08), kiểm định lý (C13). Không có thuật toán nên không có lượt chạy tay; ví dụ tính tay của mạch là C13.
- **Khái niệm:** chính sách tham số hóa (đầy đủ, C01–C04), hàm điểm (đầy đủ, C07–C09), hàm mục tiêu (gọn, C05), softmax và Gaussian (phụ, hai ví dụ của chính sách tham số hóa), quỹ đạo và xác suất quỹ đạo (phụ, C10). Định lý gradient chính sách là tính chất của bài toán (bước 4), theo TB27, TB28 (phát biểu đủ, trang "Ý tưởng chứng minh: …").
- **Ghi chú:** `## 3. Chính sách tham số hóa và định lý gradient chính sách` (≈ 3 150 từ):
  - đoạn mở (≈ 80);
  - `### 3.1 Chính sách tham số hóa` (≈ 800): Định nghĩa 09.11, Định nghĩa 09.12 (softmax, Gaussian), Ví dụ 09.8 (xe đua, phi ví dụ ε-tham lam, trường hợp riêng);
  - `### 3.2 Hàm mục tiêu và sai phân hữu hạn` (≈ 450): Định nghĩa 09.13, Ví dụ 09.9 ($J$ trên xe đua, sai phân);
  - `### 3.3 Hàm điểm` (≈ 700): Định nghĩa 09.14, Mệnh đề 09.15 có chứng minh, Mệnh đề 09.16 có chứng minh, hai ví dụ trong khối Mệnh đề 09.15;
  - `### 3.4 Định lý gradient chính sách` (≈ 1 000): Định nghĩa 09.17, Bổ đề 09.18, 09.19, Định lý 09.20 có chứng minh, Hệ quả 09.21 (chứng minh sang Đọc thêm), Ví dụ 09.10 (kiểm số);
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: §4 (2 353 → 800; lưới gộp sang Đọc thêm, Nhận xét 09.9, 09.13 thành câu), §5 (3 335 → 1 150; bài toán một bước thay bằng xe đua; Ví dụ 09.12–09.14 cũ bỏ; Mệnh đề 09.18 Gaussian gộp vào Mệnh đề 09.15(b); Nhận xét 09.19 cũ thành phương án của "Câu hỏi:"), §6 "Tỉ số xác suất…" và "Định lý…" (1 959 → 1 000; chứng minh Hệ quả 09.24 cũ sang Đọc thêm).

### Mạch 4. Học trực tiếp chính sách: REINFORCE (bài toán 2: thuật toán chính, vòng đủ; mã `L09-D`, 14 trang)

Câu chuyện: REINFORCE thu một lượt bằng chính $\pi_\theta$, tính $G_t$ ngược từ cuối lượt, cộng $\gamma^tG_t\psi_t$ và đi một bước tăng gradient; trên lượt 2, "nhanh" dẫn tới $-10$ nên xác suất "nhanh" giảm ở cả hai trạng thái; chạy tay trên lượt 1 cho $\widehat g=(\tfrac12;-\tfrac12)$; theo Định lý 09.20, kỳ vọng của $\widehat g$ là $\nabla J$, nên ước lượng không chệch; nhưng ba lượt khác nhau từ cùng $\theta=0$ cho ba bước có độ dài gấp $1$, $6$ và $13$ lần nhau, và một phần tư số lượt đẩy sai chiều; bỏ $\gamma^t$ làm kỳ vọng thành khoảng $11$ thay vì $1{,}43$; với bước học giảm theo điều kiện Robbins–Monro, REINFORCE tiến tới một cực đại địa phương; phương sai lớn của $\widehat g$ là bài toán của Bài 10.

Trang tiêu đề `L09-D00`, `id="mach-4"`: "4." + h2 "Học trực tiếp chính sách: REINFORCE" + `p.strand-keys strand-keys-list`, năm cụm:
- REINFORCE cộng lợi tức nhân hàm điểm trên một lượt rồi đi một bước tăng gradient
- ước lượng gradient của REINFORCE không chệch
- REINFORCE học theo chính sách: mỗi lượt dùng một lần
- bỏ trọng số chiết khấu theo bước làm ước lượng chệch
- phương sai lớn của ước lượng gradient từ một lượt

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | D00 | (tiêu đề mạch) | như trên | `anchor-max-l4.svg` |
| 2 | D01 | Ý tưởng REINFORCE: một cập nhật | "tương tự Monte Carlo (Bài 05) ở chỗ dùng lợi tức của cả lượt, nhưng khác ở: cập nhật tham số chính sách theo hàm điểm, không cập nhật giá trị"; một cập nhật tính tay (Ví dụ 09.11): lượt 2 tại $\theta=0$, $\gamma=\tfrac12$: $G=(-\tfrac12;-3;-10)$; $\gamma^tG_t=(-\tfrac12;-\tfrac32;-\tfrac52)$; đóng góp $(-\tfrac14;\tfrac14)$, $(\tfrac34;-\tfrac34)$, $(\tfrac52;-\tfrac52)$; $\widehat g=(3;-3)$; $\alpha=\tfrac14$: $\theta=(\tfrac34;-\tfrac34)$; $\pi(\mathrm{nh}\mid\mathrm M)$ từ $0{,}5$ xuống $\approx0{,}18$, $\pi(\mathrm{nh}\mid\mathrm N)$ xuống $\approx0{,}05$ | — |
| 3 | D02 | Thuật toán REINFORCE | Thuật toán 09.22: "Đầu vào:" chính sách khả vi $\pi_\theta$, $\alpha>0$, $\gamma$, số lượt; "Đầu ra:" $\theta$; vòng mỗi lượt: `THU-LƯỢT`$(\pi_\theta)$ (lượt kết thúc), `LỢI-TỨC`$(R_{1:T},\gamma)$ (ngược từ $G_T=0$), `HÀM-ĐIỂM`$(\theta,S_t,A_t)$, `CẬP-NHẬT-CHÍNH-SÁCH`$(\theta,\widehat g,\alpha)$ với $\widehat g=\sum_t\gamma^tG_t\psi_t$ tính tại $\theta$ cũ; ≤ 14 dòng | — |
| 4 | D03 | Chạy tay REINFORCE trên lượt 1 | Ví dụ 09.12: $\theta=0$, $\alpha=\tfrac14$; mỗi fragment một hàm con; bảng $t$ / $(S_t,A_t,R_{t+1})$ / $G_t$ / $\gamma^tG_t$ / $\psi_t$ / đóng góp: $t=0$ $(\mathrm M,\mathrm{nh},2)$: $\tfrac74$, $\tfrac74$, $(-\tfrac12;\tfrac12)$, $(-\tfrac78;\tfrac78)$; $t=1$ $(\mathrm N,\mathrm{ch},1)$: $-\tfrac12$, $-\tfrac14$, $(1;-1)$, $(-\tfrac14;\tfrac14)$; $t=2$ $(\mathrm M,\mathrm{nh},2)$: $-3$, $-\tfrac34$, $(-\tfrac12;\tfrac12)$, $(\tfrac38;-\tfrac38)$; $t=3$ $(\mathrm N,\mathrm{nh},-10)$: $-10$, $-\tfrac54$, $(-1;1)$, $(\tfrac54;-\tfrac54)$ | — |
| 5 | D04 | Chạy tay: kết quả | $\widehat g=(\tfrac12;-\tfrac12)$; $\theta=(\tfrac18;-\tfrac18)$; $\pi(\mathrm{nh}\mid\mathrm M)\approx0{,}44$, $\pi(\mathrm{nh}\mid\mathrm N)\approx0{,}38$; $J$ từ $\tfrac{24}{17}\approx1{,}41$ lên $\approx1{,}75$; diễn giải: hành động "nhanh" ở $t=0$ có $G_0>0$ nên được tăng, ba hạng sau giảm "nhanh" mạnh hơn | — |
| 6 | D05 | Cài đặt | không mã: lấy mẫu hành động từ $\pi_\theta$, không lấy cực đại; tính $G_t$ ngược sau khi lượt kết thúc; hàm mất mát thay thế $-\sum_t\gamma^tG_t\log\pi_\theta(A_t\mid S_t)$ với $G_t$ là hằng, tự động lấy đạo hàm cho $-\widehat g$; giữ $\theta$ cố định trong lượt; lượt bị cắt ngắn không cho $G_t$ đúng; không dùng lại lượt cũ (Tình huống 09.2); hạt giống và số lượt đánh giá như Bài 08; notebook: tên hàm do vai b kiểm | — |
| 7 | D06 | Đánh giá: không chệch | Hệ quả 09.23 ("Giả thiết:" (G1)–(G4), lượt do $\pi_\theta$ sinh; "Kết luận:" $\mathbb E[\widehat g]=\nabla J(\theta)$); trên xe đua: kỳ vọng đúng của $\widehat g$ dưới $\pi_0$ bằng $(\tfrac{414}{289};-\tfrac{414}{289})$, đúng $\nabla J(0)$ ở C13; phi ví dụ một dòng: lượt do chính sách khác sinh thì kết luận không còn | — |
| 8 | D07 | Đánh giá: phương sai | Ví dụ 09.13: ba lượt từ $\theta=0$, $\alpha=\tfrac14$: bảng lượt / xác suất dưới $\pi_0$ / $\widehat g$ / $J$ sau bước: lượt 1: $\tfrac1{128}$, $(\tfrac12;-\tfrac12)$, $\approx1{,}75$; lượt 2: $\tfrac1{16}$, $(3;-3)$, $\approx2{,}28$; $(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{nh},-10,\mathrm Q)$: $\tfrac18$, $(\tfrac{13}2;-\tfrac{13}2)$, $\approx2{,}07$; bước kỳ vọng $\alpha\nabla J$: $J\approx2{,}16$; số đúng dưới $\pi_0$: độ lệch chuẩn mỗi tọa độ $\approx2{,}355$, trung bình $\tfrac{414}{289}\approx1{,}43$, $\Pr(\widehat g_{\mathrm{nh}}>0)\approx0{,}268$ (đẩy sai chiều), độ dài lượt trung bình $8$ | bảng + đoạn thẳng ba bước trên trục $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$ |
| 9 | D08 | Đánh giá: bỏ trọng số chiết khấu theo bước | Ví dụ 09.14: lượt 1 không có $\gamma^t$: $\sum_tG_t\psi_t=(\tfrac{81}8;-\tfrac{81}8)$ thay vì $(\tfrac12;-\tfrac12)$; kỳ vọng đúng $(11;-11)$, khác $\nabla J\approx(1{,}43;-1{,}43)$; kết luận có nguồn: ước lượng khi bỏ $\gamma^t$ không là gradient của $J$ (Nota và Thomas 2020; vai b kiểm), Sutton và Barto tr. in 328 giữ $\gamma^t$ | — |
| 10 | D09 | Đánh giá: hội tụ và chi phí | Nhận xét 09.25: với $\alpha$ đủ nhỏ, kỳ vọng của $J$ tăng; với $\alpha$ giảm theo điều kiện xấp xỉ ngẫu nhiên chuẩn, hội tụ tới cực đại địa phương (Sutton và Barto tr. in 329); chi phí mỗi lượt: $T$ lần tính $\pi_\theta$ và $\psi$, $O(Td)$ với sở thích tuyến tính; bộ nhớ: một lượt; mỗi lượt dùng một lần, khác DQN kép dùng lại mẫu trong bộ nhớ; kết quả có nguồn: REINFORCE trên hành lang ngắn tiến tới $v_*(s_0)$ với bước học phù hợp (Sutton và Barto Hình 13.1, tr. in 328) | — |
| 11 | D10 | Câu hỏi: ước lượng không chệch có làm $J$ tăng mỗi bước không | "REINFORCE cho $\mathbb E[\widehat g]=\nabla J$. Sau mỗi lượt, $J$ có chắc tăng không?" Phương án: có, vì không chệch (nhầm kỳ vọng với từng lượt; Nhận xét 09.27 cũ) / có, nếu $\alpha$ đủ nhỏ (đúng theo kỳ vọng, không theo từng lượt) / không: một lượt có thể đẩy sai chiều, như $27\%$ số lượt trên xe đua / không bao giờ; lời giải trên mặt trang: phương án ba | — |
| 12 | D11 | Bài tập: đơn vị Bernoulli–logistic | đề Bài tập 09.16 (Sutton và Barto Bài tập 13.5, chỉ đề) | — |
| 13 | D12 | Bài tập tổng hợp | bài tổng hợp (Bài tập 09.10 của ghi chú, TB32): lượt $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ tại $\theta=(\tfrac34;-\tfrac34)$; (a) hàm điểm ba bước; (b) $\widehat g$; (c) so với mục tiêu DQN kép của chuyển $(\mathrm M,\mathrm{nh},2,\mathrm N)$ ở mạch 2: REINFORCE không bootstrap, nên không có phép cực đại nào trong cập nhật; số do G1c tính | — |
| 14 | D13 | Bài tập tổng hợp: lời giải | "Lời giải:" từng bước một dòng, kết luận ngắn | — |

- **Câu vào:** "Gradient là một kỳ vọng theo lượt; cần lấy mẫu nó." **Câu ra** (D13): "Ước lượng từ một lượt không chệch nhưng dao động mạnh."
- **Câu hỏi:** D10, sau ý chính cuối (D09). Hiểu lầm có nguồn: Nhận xét 09.27 cũ, mục 3; Sutton và Barto tr. in 329 ("may be of high variance and thus produce slow learning").
- **Ví dụ của mạch** (NT23): REINFORCE trên lượt 1 (D01 một cập nhật trên lượt 2, D03–D04 bảng đủ trên lượt 1); D07–D08 là phép đo trên cùng xe đua.
- **Khái niệm:** không có khái niệm mới tầng đầy đủ hay gọn; "hàm mất mát thay thế" là phụ (D05).
- **Ghi chú:** `## 4. Học trực tiếp chính sách: REINFORCE` (≈ 2 200 từ):
  - đoạn mở (≈ 80);
  - `### 4.1 Ý tưởng và một cập nhật` (≈ 250): Ví dụ 09.11;
  - `### 4.2 Thuật toán REINFORCE` (≈ 550 + khối fold `returns`, `score_softmax`, `reinforce_update`): Thuật toán 09.22, Ví dụ 09.12;
  - `### 4.3 Cài đặt` (≈ 250): Nhận xét 09.24;
  - `### 4.4 Độ chệch, phương sai, hội tụ và chi phí` (≈ 950): Hệ quả 09.23 có chứng minh hai dòng, Ví dụ 09.13, 09.14, Nhận xét 09.25;
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: §6 "Thuật toán REINFORCE" (1 287 → 1 050; Ví dụ 09.19–09.21 cũ thay bằng xe đua; Nhận xét 09.27 thành phương án sai của "Câu hỏi:" và một câu ở Nhận xét 09.25).

### Mạch 5. Tổng kết (NT15, TB32; mã `L09-E`, 7 trang)

| # | Mã | Tiêu đề | Nội dung chính |
|---|---|---|---|
| 1 | E00 | (tiêu đề mạch) | "5." + h2 "Tổng kết" + `p.strand-keys`: bốn cụm: mục tiêu DQN kép giảm độ chệch lên của phép cực đại · chính sách softmax đổi xác suất mượt theo tham số · định lý gradient chính sách cho gradient từ lượt mẫu · REINFORCE không chệch nhưng phương sai lớn |
| 2 | E01 | Kết quả của bài | bảng `Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán`: Mệnh đề 09.2; Mệnh đề 09.4; Hệ quả 09.7; Mệnh đề 09.16; Định lý 09.20; Hệ quả 09.23 (trần 80) |
| 3 | E02 | Phương pháp và giới hạn | bảng `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Giới hạn`: DQN (Bài 08), DQN kép, Q-learning kép, REINFORCE; cột "Giới hạn" nêu giới hạn đã mở bước sau (TB32, NT-RL-14) |
| 4 | E03 | Vấn đề trung tâm | các câu trả lời có điều kiện cho câu hỏi 1.1, hiện dần (NT-RL-15(c)) |
| 5 | E04 | Câu hỏi tự kiểm tra | "Câu hỏi: trả lời và nêu kết quả đã dùng."; ba câu: (1) độ chệch ở Nóng bằng $0$ vì sao; (2) mục tiêu DQN kép ngay sau đồng bộ; (3) vì sao REINFORCE không dùng được bộ nhớ phát lại không hiệu chỉnh |
| 6 | E05 | Bài tập về nhà | bảng `Mục | Bài tập` cho 09.12–09.16 (mục 7), liên kết viewer "Ghi chú bài giảng · Bài tập" |
| 7 | E06 | Tài liệu tham khảo | Sutton và Barto §6.7, §13.1–13.4, §13.7, §16.5–16.6; van Hasselt (2010); van Hasselt, Guez và Silver (2016); Williams (1992); Nota và Thomas (2020); dòng nối Bài 10: "phương sai của REINFORCE: đường cơ sở, actor–critic" |

- **Câu vào:** "Ước lượng từ một lượt không chệch nhưng dao động mạnh." **Câu ra:** dòng nối Bài 10 ở E06.
- **Ghi chú:** không có mục `## 5.` riêng; "Tổng kết" của deck ứng với "Tình huống áp dụng và ứng dụng", "Tóm tắt chương", "Bài tập củng cố" của ghi chú (như Bài 08).

### Tổng số trang

| Mạch | Mã | Trang | Thuật toán | Vòng |
|---|---|---:|---|---|
| 1 Mở đầu | L09-A | 11 | — | — |
| 2 Chệch dương của phép cực đại và DQN kép | L09-B | 19 | DQN kép; Q-learning kép | đủ; rút gọn |
| 3 Chính sách tham số hóa và định lý gradient chính sách | L09-C | 17 | — (sai phân hữu hạn là cách làm thô, không listing) | — |
| 4 Học trực tiếp chính sách: REINFORCE | L09-D | 14 | REINFORCE | đủ |
| 5 Tổng kết | L09-E | 7 | — | — |
| **Tổng** | | **68** | | |

68 ≤ 70 nhắm, ≤ 72 trần (NT-RL-15(a)); dư 2–4 trang cho storyboard (Bài 08 storyboard thêm 6 trang so với G1). Thời lượng dự kiến (120 phút): mạch 1 ≈ 14, mạch 2 ≈ 36, mạch 3 ≈ 32, mạch 4 ≈ 28, mạch 5 ≈ 10.

### Bảng khái niệm (GC-RL-23, NT-RL-19)

| Khái niệm | Tầng | Trang | Ví dụ | Phi ví dụ | Quan hệ | Liên hệ thực tế |
|---|---|---|---|---|---|---|
| độ chệch của phép cực đại | đầy đủ | B01–B04 (nhu cầu A06) | Mát: $\tfrac5{16}$; Nóng: $0$ | ước lượng chệch xuống $q_a-1$: $\beta=-1$ | Mệnh đề 09.2; tăng theo số hành động; giảm khi khoảng cách giá trị tăng | CartPole $108{,}5>100$ (A07); Atari (van Hasselt 2016) |
| chính sách tham số hóa | đầy đủ | C01–C04 (nhu cầu A08) | softmax trên xe đua; Gaussian | ε-tham lam theo $Q_w$: không khả vi, xác suất nhảy | trường hợp riêng: softmax tuyến tính, Gaussian $\sigma$ cố định; tất định là giới hạn | AlphaGo (vai b kiểm); notebook |
| hàm điểm | đầy đủ | C07–C09 (nhu cầu C06) | xe đua tại $\theta=0$; Gaussian $a=1{,}5$ | chính sách tất định: $\log0$ | Mệnh đề 09.15, 09.16; Bổ đề 09.18 | tự động lấy đạo hàm $\log\pi$ (notebook) |
| ước lượng kép | gọn | B05–B06 | Mát: $\tfrac{53}{16}$ | bản B là bản A: về phép cực đại | Mệnh đề 09.4; trường hợp riêng $\widehat Q^B=\widehat Q^A$ | DQN kép, Q-learning kép |
| hàm mục tiêu $J$ | gọn | C05 | $J(0)=\tfrac{24}{17}$, $J(0;-\ln3)=\tfrac{308}{135}$ | mục tiêu hồi quy $y_i$ (một câu) | $J=v_{\pi_\theta}(s_0)$ | — |
| mục tiêu DQN kép | gọn | B07–B08 | $\tau_0$: $\tfrac{19}8$ | — (phi ví dụ là mục tiêu DQN, đã có ở A06) | Hệ quả 09.7 | van Hasselt 2016 |
| chính sách softmax, Gaussian | phụ | C02–C03 | — | — | — | — |
| quỹ đạo, xác suất quỹ đạo | phụ | C10 | lượt 1: $\tfrac1{128}$ | — | — | — |
| hàm mất mát thay thế | phụ | D05 | — | — | — | notebook |

Ba khái niệm đầy đủ, ba gọn: trong giới hạn "đầy đủ ≤ 4" của GC-RL-23. Mục tiêu DQN kép là thành phần của thuật toán, nên chỉ cần định nghĩa, một ví dụ, một quan hệ (tầng gọn).

## 3. Ví dụ chung

**Chọn: xe đua của Bài 03–08, $\gamma=\tfrac12$, với quan sát mức nóng $o(\mathrm M)=1$, $o(\mathrm N)=2$ và đặc trưng $x(s,a)=o(s)\,e_a$ cho cả hai nửa.** Lý do:
- nửa 1 nối thẳng Ví dụ 08.11: trạng thái cuối lượt 1 của DQN ($\theta=(\tfrac38;-\tfrac{129}{64})$, $\theta^-=(\tfrac38;\tfrac{15}{32})$) đã có một chỗ mạng trực tuyến và mạng mục tiêu chọn khác nhau ở Nóng, nên mục tiêu DQN kép khác mục tiêu DQN mà không cần dựng số mới;
- giá trị đúng $q_*$ đã biết, nên độ chệch của phép cực đại tính được so với giá trị đúng; Mát có hai giá trị gần nhau ($\tfrac{11}4$, $\tfrac72$) cho $\beta>0$, Nóng có hai giá trị xa nhau ($\tfrac52$, $-10$) cho $\beta=0$: một cặp ví dụ trên cùng môi trường cho tính chất "độ chệch lớn khi giá trị gần nhau";
- nửa 2 dùng lại đúng đặc trưng của Bài 07–08, nên giới hạn đã chứng minh ở Ví dụ 07.13 (chỉ "luôn chậm" hay "luôn nhanh") thành nhu cầu cho chính sách tham số hóa, và chính sách softmax trên cùng đặc trưng vượt mọi chính sách tham lam ($\approx2{,}29$ so với $2$), đúng điều Sutton và Barto tr. in 323 nói về xấp xỉ hàm, không cần ví dụ thứ hai;
- $J(\theta)$ giải được bằng hệ Bellman hai ẩn với phân số khi xác suất hữu tỉ, nên định lý gradient chính sách kiểm được bằng số đúng;
- lượt 1 và lượt 2 của Bài 05–08 là lượt hợp lệ của chính sách đều $\pi_0$ ($\theta=0$), nên REINFORCE chạy tay trên đúng hai lượt sinh viên đã thấy.

Thay cho ví dụ của ghi chú cũ: mẫu chuyển $(5;4)$, $(3;6)$ với $\gamma=0{,}9$ (số đúng: $5{,}5$, $4{,}6$, ô $4\to4{,}06$, vai b B1 kiểm lại, khớp) bỏ; nhiễu $\pm1$ quanh $(0;0)$ còn một dòng ở B04 ($\beta=\tfrac12$); bài toán một bước $\theta=(\log2;0)$ bỏ (Bài 10 dùng bài toán một bước của riêng nó, ghi chú Bài 10 dòng 107, không dẫn số của Bài 09); lưới gộp ô xám sang Đọc thêm; hành lang ngắn giữ trong `exercises.md` (09.13, 09.16) và ghi chú diễn giả. Vai b (`vi_du_chung.out`) đề xuất cùng môi trường và cùng đặc trưng; mọi số chung đã so trùng (A1, A2, A4, C2, D2, E1, E2). Một khác biệt: vai b chạy REINFORCE với $\alpha=\tfrac14$ như bản này; vai b B2–B3 dùng cặp $\theta$ khác cho DQN kép, bản này giữ trạng thái của Ví dụ 08.11 để nối Bài 08 (mục 8, KN 2).

**Số liệu cần tính và nghiệm đúng** (G1c tính lại toàn bộ; dấu $\approx$ là số làm tròn của $\sigma$ hay $e^x$):

*(a) Độ chệch của phép cực đại* (`vi_du_chung9.py` mục 1; nhiễu $\varepsilon_a\in\{-1;1\}$ độc lập, xác suất $\tfrac12$):
- Mát, $q=(\tfrac{11}4;\tfrac72)$: bốn cặp $(\tfrac74;\tfrac52)$, $(\tfrac74;\tfrac92)$, $(\tfrac{15}4;\tfrac52)$, $(\tfrac{15}4;\tfrac92)$, cực đại $\tfrac52,\tfrac92,\tfrac{15}4,\tfrac92$, $\mathbb E[\max]=\tfrac{61}{16}$, $\beta=\tfrac5{16}$;
- Nóng, $q=(\tfrac52;-10)$: cực đại luôn là $\widehat Q_{\mathrm{ch}}\in\{\tfrac32;\tfrac72\}$, $\mathbb E[\max]=\tfrac52$, $\beta=0$;
- $(0;0)$: $\beta=\tfrac12$; $m$ hành động cùng giá trị: $\beta=1-2^{1-m}$ (vai b A2); hai hành động cách nhau $d$: $\beta=\max(0;\tfrac{2-d}4)$ (vai b A1; Mát $d=\tfrac34$: $\tfrac5{16}$ ✓);
- mục tiêu của $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$ chệch $\gamma\beta=\tfrac5{32}$.

*(b) Ước lượng kép ở Mát*: bản A chọn "nhanh" ở $(\tfrac74;\tfrac52)$, $(\tfrac74;\tfrac92)$, $(\tfrac{15}4;\tfrac92)$, "chậm" ở $(\tfrac{15}4;\tfrac52)$: $\Pr(a^*=\mathrm{nh})=\tfrac34$; $\mathbb E[\widehat Q^B_{a^*}]=\tfrac34\cdot\tfrac72+\tfrac14\cdot\tfrac{11}4=\tfrac{53}{16}$, chệch $-\tfrac3{16}$; ở Nóng: $\Pr(a^*=\mathrm{ch})=1$, chệch $0$; mục tiêu kỳ vọng của $\tau_1$: $\tfrac{85}{32}$ so với $\tfrac{11}4=\tfrac{88}{32}$ (vai b A4).

*(c) Mục tiêu DQN và DQN kép tại cuối Ví dụ 08.11* ($\theta=(\tfrac38;-\tfrac{129}{64})$, $\theta^-=(\tfrac38;\tfrac{15}{32})$): $\mathbf q_\theta(1)=(\tfrac38;-\tfrac{129}{64})$, $\mathbf q_\theta(2)=(\tfrac34;-\tfrac{129}{32})$, $\mathbf q_{\theta^-}(1)=(\tfrac38;\tfrac{15}{32})$, $\mathbf q_{\theta^-}(2)=(\tfrac34;\tfrac{15}{16})$.

| Mẫu chuyển | $y$ DQN | $a^*$ (mạng trực tuyến) | $y$ DQN kép |
|---|---|---|---|
| $(\mathrm M,\mathrm{nh},2,\mathrm N)$ ($\tau_0$, $\tau_2$) | $2+\tfrac12\cdot\tfrac{15}{16}=\tfrac{79}{32}$ | chậm | $2+\tfrac12\cdot\tfrac34=\tfrac{19}8$ |
| $(\mathrm N,\mathrm{ch},1,\mathrm M)$ ($\tau_1$) | $1+\tfrac12\cdot\tfrac{15}{32}=\tfrac{79}{64}$ | chậm | $1+\tfrac12\cdot\tfrac38=\tfrac{19}{16}$ |
| $(\mathrm M,\mathrm{ch},1,\mathrm M)$ ($\sigma_0$) | $\tfrac{79}{64}$ | chậm | $\tfrac{19}{16}$ |
| $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ ($\tau_3$, $Z=1$) | $-10$ | — | $-10$ |

*(d) Chạy tay DQN kép* (`vi_du_chung9.py` mục 3; $N=4$, $\lvert B\rvert=2$, $N_{\mathrm{start}}=2$, $F=1$, $C=2$, $\alpha=\tfrac14$, $\theta_0=0$; hòa chọn "chậm"):

| $t$ | lô | $y$ (DQN kép) | $q$ | $\delta$ | $\theta$ sau bước | $k_{\mathrm{opt}}$, đồng bộ | DQN ở cùng bước |
|---:|---|---|---|---|---|---|---|
| 1 | (chưa tối ưu) | | | | $(0;0)$ | $0$ | như nhau |
| 2 | $\{\tau_0,\tau_1\}$ | $(2;1)$ | $(0;0)$ | $(2;1)$ | $(\tfrac14;\tfrac14)$ | $1$ | như nhau ($\theta^-=0$) |
| 3 | $\{\tau_1,\tau_2\}$ | $(1;2)$ | $(\tfrac12;\tfrac14)$ | $(\tfrac12;\tfrac74)$ | $(\tfrac38;\tfrac{15}{32})$ | $2$, $\theta^-\leftarrow\theta$ | như nhau ($\theta^-=0$) |
| 4 | $\{\tau_0,\tau_3\}$ | $(\tfrac{79}{32};-10)$ | $(\tfrac{15}{32};\tfrac{15}{16})$ | $(2;-\tfrac{175}{16})$ | $(\tfrac38;-\tfrac{129}{64})$ | $3$ | như nhau ($\theta^-=\theta$, Hệ quả 09.7) |
| 5 | $\{\tau_2,\sigma_0\}$ | $(\tfrac{19}8;\tfrac{19}{16})$ | $(-\tfrac{129}{64};\tfrac38)$ | $(\tfrac{281}{64};\tfrac{13}{16})$ | $(\tfrac{61}{128};-\tfrac{751}{512})$ | $4$, $\theta^-\leftarrow\theta$ | $y=(\tfrac{79}{32};\tfrac{79}{64})$, $\delta=(\tfrac{287}{64};\tfrac{55}{64})$, $\theta=(\tfrac{247}{512};-\tfrac{745}{512})$ |

Bước $t=5$ viết đủ: $\theta_{\mathrm{ch}}=\tfrac38+\tfrac18\cdot\tfrac{13}{16}=\tfrac{61}{128}$ (chỉ $\sigma_0$ có $A=\mathrm{ch}$, $o=1$); $\theta_{\mathrm{nh}}=-\tfrac{129}{64}+\tfrac18\cdot\tfrac{281}{64}=-\tfrac{751}{512}$. Phương án lô dự phòng $\{\tau_1,\sigma_0\}$ (chỉ đổi $\theta_{\mathrm{ch}}$): DQN kép $\theta=(\tfrac{75}{128};-\tfrac{129}{64})$, DQN $(\tfrac{309}{512};-\tfrac{129}{64})$; mục 8, KN 2.

*(e) Q-learning kép dạng bảng trên lượt 1* ($\alpha=\tfrac14$, $Q_1=Q_2=0$, đồng xu $Q_1,Q_2,Q_1,Q_2$, hòa chọn "chậm"; trùng vai b C2): $Q_1(\mathrm M,\mathrm{nh})$: $0\to\tfrac12$ ($y=2$); $Q_2(\mathrm N,\mathrm{ch})$: $0\to\tfrac14$ ($y=1$); $Q_1(\mathrm M,\mathrm{nh})$: $\tfrac12\to\tfrac{29}{32}$ ($a^*=\mathrm{ch}$ theo $Q_1(\mathrm N,\cdot)=(0;0)$, $y=2+\tfrac12Q_2(\mathrm N,\mathrm{ch})=\tfrac{17}8$); $Q_2(\mathrm N,\mathrm{nh})$: $0\to-\tfrac52$ ($y=-10$). Q-learning một bảng, cùng $\alpha$: $Q(\mathrm M,\mathrm{nh})=\tfrac{117}{128}$, $Q(\mathrm N,\mathrm{ch})=\tfrac5{16}$, $Q(\mathrm N,\mathrm{nh})=-\tfrac52$.

*(f) Chính sách softmax và $J$* (`pg9.py`, `xe_dua_pg.py`): $\pi_\theta(\mathrm{nh}\mid s)=\sigma(o(s)\Delta)$, $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$; $J=v_\pi(\mathrm M)$ từ hệ $v(\mathrm M)=p_{\mathrm M}(2+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N))+(1-p_{\mathrm M})(1+\tfrac12v(\mathrm M))$, $v(\mathrm N)=-10p_{\mathrm N}+(1-p_{\mathrm N})(1+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N))$:
- $(p_{\mathrm M};p_{\mathrm N})=(0;0)$: $J=2$; $(1;1)$: $J=-\tfrac23$; $(1;0)$ ($\pi_*$): $\tfrac72$; $(\tfrac12;\tfrac12)$ ($\theta=0$): $J=\tfrac{24}{17}$, $v(\mathrm N)=-\tfrac{84}{17}$;
- $\theta=(0;-\ln3)$: $(\tfrac14;\tfrac1{10})$, $J=\tfrac{308}{135}\approx2{,}281$, $v(\mathrm N)=\tfrac8{15}$; $\theta=(0;-\ln2)$: $(\tfrac13;\tfrac15)$, $J=\tfrac{58}{27}\approx2{,}148$;
- cực đại trên lớp: $J\approx2{,}291$ tại $\Delta\approx-1{,}27$ ($p_{\mathrm M}\approx0{,}22$, $p_{\mathrm N}\approx0{,}073$); lớp $x(s,a)=e_a$ (cùng xác suất ở hai trạng thái): cực đại $\approx2{,}12$ tại $p\approx0{,}13$ (chỉ ở ghi chú, một câu).

*(g) Hàm điểm tại $\theta=0$*: $\psi(\mathrm M,\mathrm{ch})=(\tfrac12;-\tfrac12)$, $\psi(\mathrm M,\mathrm{nh})=(-\tfrac12;\tfrac12)$, $\psi(\mathrm N,\mathrm{ch})=(1;-1)$, $\psi(\mathrm N,\mathrm{nh})=(-1;1)$; tại $\theta=(0;-\ln3)$: $\psi(\mathrm M,\mathrm{nh})=(-\tfrac34;\tfrac34)$, $\psi(\mathrm M,\mathrm{ch})=(\tfrac14;-\tfrac14)$; Gaussian $x=(1;2)$, $\theta=0$, $\sigma^2=1$, $a=1{,}5$: $\psi=(1{,}5;3)$.

*(h) Gradient đúng và sai phân tại $\theta=0$*: $\partial J/\partial p_{\mathrm M}=-\tfrac{280}{289}$, $\partial J/\partial p_{\mathrm N}=-\tfrac{688}{289}$, $\sigma'(0)=\tfrac14$: $\partial J/\partial\Delta=-\tfrac{280}{289}\cdot\tfrac14-\tfrac{688}{289}\cdot\tfrac12=-\tfrac{414}{289}$; $\nabla J(0)=(\tfrac{414}{289};-\tfrac{414}{289})\approx(1{,}4325;-1{,}4325)$; sai phân một phía $\epsilon=0{,}1$: $(1{,}4023;-1{,}4523)$.

*(i) REINFORCE tại $\theta=0$, $\gamma=\tfrac12$, $\alpha=\tfrac14$*:
- lượt 2 $(\mathrm M,\mathrm{ch},1)$, $(\mathrm M,\mathrm{nh},2)$, $(\mathrm N,\mathrm{nh},-10)$: $G=(-\tfrac12;-3;-10)$, $\gamma^tG_t=(-\tfrac12;-\tfrac32;-\tfrac52)$, $\widehat g=(3;-3)$, $\theta=(\tfrac34;-\tfrac34)$, $p_{\mathrm M}\approx0{,}182$, $p_{\mathrm N}\approx0{,}047$, $J\approx2{,}279$;
- lượt 1: $G=(\tfrac74;-\tfrac12;-3;-10)$, $\gamma^tG_t=(\tfrac74;-\tfrac14;-\tfrac34;-\tfrac54)$, $\widehat g=(\tfrac12;-\tfrac12)$, $\theta=(\tfrac18;-\tfrac18)$, $p_{\mathrm M}\approx0{,}438$, $p_{\mathrm N}\approx0{,}378$, $J\approx1{,}746$; bỏ $\gamma^t$: $(\tfrac{81}8;-\tfrac{81}8)$;
- lượt ngắn $(\mathrm M,\mathrm{nh},2)$, $(\mathrm N,\mathrm{nh},-10)$: $G=(-3;-10)$, $\widehat g=(\tfrac{13}2;-\tfrac{13}2)$, $\theta=(\tfrac{13}8;-\tfrac{13}8)$, $J\approx2{,}073$;
- xác suất dưới $\pi_0$: lượt 1 $\tfrac1{128}$, lượt 2 $\tfrac1{16}$, lượt ngắn $\tfrac18$; bước kỳ vọng $\alpha\nabla J(0)=(\tfrac{207}{578};-\tfrac{207}{578})$, $J\approx2{,}161$;
- số đúng dưới $\pi_0$ (G1c, `g1c/kiem-so.md`): trung bình $\widehat g=(\tfrac{414}{289};-\tfrac{414}{289})$, độ lệch chuẩn mỗi tọa độ $\approx2{,}355$, $\Pr(\widehat g_{\mathrm{nh}}>0)\approx0{,}268$, độ dài lượt trung bình đúng bằng $8$; bỏ $\gamma^t$: trung bình đúng $(11;-11)$.

*(j) Chính sách tham lam nhảy bậc*: với ε-tham lam theo $Q_w$ trên đặc trưng $o(s)e_a$, $\pi(\mathrm{nh}\mid\mathrm N)$ nhảy từ $\tfrac\varepsilon2$ lên $1-\tfrac\varepsilon2$ khi $w_{\mathrm{nh}}-w_{\mathrm{ch}}$ qua $0$; softmax: $\sigma(2\Delta)$, tại $\Delta=\pm0{,}01$: $0{,}495$ và $0{,}505$; trong Ví dụ 08.11, $\theta=(\tfrac14;\tfrac14)\to(\tfrac38;\tfrac{15}{32})\to(\tfrac38;-\tfrac{129}{64})$: tham lam ở Nóng hòa → nhanh → chậm; softmax cùng $\theta$: $0{,}5\to0{,}547\to0{,}008$.

## 4. Kế hoạch cắt chữ (GC-RL-4, GC30)

Ghi chú cũ: $21\,056$ từ `prose` (đếm từng mục bằng `scratchpad/lec09/plan/section_words.py`, cùng cách đếm `count_note_words.py`; Đọc thêm $0$). Đích: thân $\approx12\,970$ (khoảng $9\,500$–$13\,000$, trần $16\,000$); Đọc thêm $\approx2\,800$ (trần $4\,000$, khối `<!-- note-collapsed -->`, GC-RL-21). Cắt $\approx8\,090$ từ thân: $\approx2\,800$ sang Đọc thêm, $\approx5\,290$ cắt hẳn hay nén. Khối mã ```` ```python fold ```` không tính.

| Mục mới | Lấy từ mục cũ (prose cũ) | Từ đích | Việc |
|---|---|---:|---|
| tiêu đề, đoạn dẫn, mục tiêu | tiêu đề 160, Mục tiêu 278 | 420 | viết lại theo 1.1–1.3; bảy mục tiêu ghi chú; bỏ dòng "Sản phẩm:" sau mỗi mục tiêu (GC28) |
| Kiến thức tiên quyết | 544 | 450 | nhóm: DQN và mạng mục tiêu (Bài 08), Q-learning dạng bảng (Bài 06), đặc trưng và lớp chính sách tham lam (Bài 07), lợi tức và giá trị (Bài 02–05), xác suất (Jensen chỉ còn một câu vì chứng minh dùng cách không qua Jensen; kỳ vọng có điều kiện); đổi $\eta$ thành $\alpha$, $b$ (cỡ lô) thành $\lvert B\rvert$, $\tfrac1b$ thành $\tfrac1{2\lvert B\rvert}$ (dòng 21, 24 cũ); "Câu hỏi ôn nhanh." |
| Bảng ký hiệu | 715 | 400 | một nghĩa mỗi chữ; bỏ năm nghĩa cục bộ ($\eta$, $C$, $N$, $n$, $p$) bằng cách đổi chữ: cận chuẩn hàm điểm viết $K_\psi$, số lượt viết $M$ (hay "số lượt" bằng chữ), xác suất của lưới chỉ ở Đọc thêm; $\epsilon_{\mathrm{exp}}$ thành $\varepsilon$ như Bài 08; $\phi$ thành $x$ (Sutton và Barto, Bài 07–08); $\mu$ (trung bình Gaussian) giữ, phân phối đầu viết $\mu_0$ như Bài 10; $P$ thành $p$ như Bài 03–08 |
| §1 Phép cực đại trong học giá trị hành động | §1 cũ 976, "Phép cực đại trong mục tiêu DQN" 519 | 1 150 | Ví dụ 09.1 mới (xe đua), Ví dụ 09.2 (CartPole, giữ, từ 300 xuống 150), Ví dụ 09.3 mới; bỏ "Câu trả lời của từng mục" (≈ 450) |
| §2.1 Độ chệch của phép cực đại | 1 298 | 700 | Định nghĩa 09.1 giữ; Ví dụ 09.2–09.3 cũ thay bằng Ví dụ 09.4 (Mát, Nóng); Mệnh đề 09.2 giữ, chứng minh chỉ còn cách "max ≥ từng thành phần" (Jensen một câu); phản ví dụ Cauchy sang Đọc thêm; Nhận xét 09.3 bỏ (bốn nhầm lẫn thành phương án của "Câu hỏi:" và một câu); "Trong thực hành." giữ một đoạn |
| §2.2 Ước lượng kép | 840 | 500 | Định nghĩa 09.3 mới (trước là chữ nghiêng trong văn); Ví dụ 09.4, 09.5 cũ thay bằng số ở Mát trong Định nghĩa và sau Mệnh đề; Mệnh đề 09.4 giữ với chứng minh; "Câu hỏi" bốn hay tám bản sang Đọc thêm |
| §2.3 Thuật toán DQN kép | "Mục tiêu và thuật toán Double DQN" 570 | 800 | Ví dụ 09.6 cũ thay bằng Ví dụ 09.5 (xe đua); thêm Định nghĩa 09.5, Hệ quả 09.7, Ví dụ 09.6 (chạy tay); Thuật toán 09.5 cũ thành 09.6 theo listing tách hàm con của Thuật toán 08.12 |
| §2.4 Cài đặt | "Trong thực hành" của mục trên (≈ 100) | 250 | Nhận xét 09.8 mới; tên hàm notebook |
| §2.5 Chi phí, kết quả, phạm vi | "Phạm vi" 284 | 400 | Nhận xét 09.6 cũ thành 09.9; thêm số của van Hasselt và cộng sự (2016) |
| §2.6 Q-learning kép dạng bảng | 894 | 350 | Ví dụ 09.7 cũ thay bằng lượt 1; bảng ba phương pháp sang E02 và "Tóm tắt chương"; Nhận xét 09.8 cũ bỏ (phương án "Câu hỏi:", một câu) |
| §3.1 Chính sách tham số hóa | §4 cũ 85 + 1 220 + 1 048 | 800 | lưới gộp (Ví dụ 09.8, 09.9 cũ, ≈ 900) sang Đọc thêm rút còn 300; Ví dụ 09.10 cũ (bốn hành động) bỏ; Định nghĩa 09.10–09.12 cũ thành 09.11–09.12; Nhận xét 09.9, 09.13 cũ thành hai câu |
| §3.2 Hàm mục tiêu và sai phân | 191 + 829 + 376 | 450 | Ví dụ 09.11–09.13 cũ (bài toán một bước, lượt hai bước) thay bằng Ví dụ 09.9 (xe đua) |
| §3.3 Hàm điểm | 487 + 749 + 703 | 700 | Ví dụ 09.14, 09.15, 09.16 cũ gộp vào Mệnh đề 09.15 (hai ví dụ ngắn); Mệnh đề 09.16, 09.17, 09.18 cũ thành 09.15(a), 09.16, 09.15(b); Nhận xét 09.19 cũ bỏ |
| §3.4 Định lý gradient chính sách | 86 + 1 188 + 771 | 1 000 | Ví dụ 09.17, 09.18 cũ bỏ (thay bằng Ví dụ 09.10); Bổ đề 09.21, 09.22 và Định lý 09.23 cũ giữ chứng minh; chứng minh Hệ quả 09.24 cũ (≈ 450) sang Đọc thêm |
| §4 REINFORCE | 1 287 | 2 200 | Ví dụ 09.19–09.21 cũ thay bằng Ví dụ 09.11–09.14; thêm listing tách hàm con, chạy tay, cài đặt, đánh giá; Nhận xét 09.27 cũ thành câu hỏi và một câu |
| Tình huống áp dụng | 1 001 | 450 | Tình huống 09.1, 09.2 giữ, mỗi tình huống ≈ 220 |
| §7 cũ "Tổng kết và chuyển tiếp" | 1 463 | 0 | bỏ khỏi ghi chú: bảng kết quả, so sánh, trả lời vấn đề trung tâm thuộc deck mạch 5 và "Tóm tắt chương" |
| Tóm tắt chương | 580 | 400 | bảy gạch đầu dòng có công thức và số; "Câu hỏi ôn cuối chương" có lời giải thu gọn |
| Bài tập củng cố | 36 + 169 + 720 + 557 | 900 | mười một bài, số liệu xe đua (mục 7) |
| Hướng dẫn đọc thêm, tài liệu | 335 | 250 | |
| đoạn mở và "Câu hỏi tự kiểm tra" của §2, §3 | mới | 400 | mỗi mục: đoạn mở ≈ 80, tự kiểm tra ≈ 120 (§1 và §4 đã tính trong hàng của mục) |
| **Tổng thân** | **21 056** | **≈ 12 970** | |
| `## Đọc thêm: Chứng minh, phản ví dụ và ví dụ của giáo trình` | — | ≈ 2 800 | chứng minh Hệ quả 09.21 (450); phản ví dụ khả tích và không chệch của Mệnh đề 09.2 (200); nhiều bản ước lượng, $\beta=1-2^{1-m}$, nhiễu đều (300); cận dưới của van Hasselt và cộng sự 2016, Định lý 1 (400, nếu vai b xác nhận); Ví dụ 6.7 của Sutton và Barto và định lý hội tụ của Q-learning kép (350); lưới gộp ô xám của deck nguồn (300); Gaussian có $\sigma$ học được (300); vì sao bỏ $\gamma^t$ làm chệch (300); kỳ vọng của độ dài lượt trên xe đua và điều kiện (G3) (200) |

**Câu khung lặp (GC28).** Ghi chú cũ có 42 cụm câu khung lặp (`note_checks.py`). Xử lý:
- dòng "Sản phẩm:" sau mỗi mục tiêu (5 chỗ): bỏ;
- "**Kiểm tra lại.**" ở cuối mọi khối `example` (≈ 18 chỗ): bỏ khỏi ví dụ; chỉ giữ ở lời giải bài tập theo mẫu của `exercises.md` (BT-RL-x), không phải ở ghi chú;
- "**Diễn giải.**" ở mọi ví dụ (≈ 14 chỗ): chỉ giữ khi câu diễn giải nêu điều mới so với dòng kết quả; trong ví dụ, kết quả viết thành câu thường;
- "**Dữ kiện.**", "**Tính …**" làm nhãn bước trong ví dụ: giữ "Dữ kiện." khi ví dụ tự chứa số (GC-RL: khối tự chứa dữ liệu), bỏ nhãn bước khác, thay bằng câu nối;
- "**Phạm vi.**", "**Điều kiện áp dụng.**" trong mệnh đề (≈ 6 chỗ): "Điều kiện áp dụng." bỏ (GC21, GC-RL-7 cấm nhãn này); "Phạm vi." chỉ giữ khi là điều kiện dương;
- "Nhầm lẫn thường gặp về …" thành bốn khối `remark` (Nhận xét 09.3, 09.8, 09.13, 09.19, 09.27 cũ): bỏ dạng khối; nhầm lẫn có nguồn chuyển thành phương án sai của "Câu hỏi:" ở deck và một câu trong văn (GC11);
- "*Nguồn: …*" cuối mỗi mục (6 chỗ): bỏ (GC25: dẫn trong thân chỉ cho hình, số liệu chép và kết quả không chứng minh; tài liệu ở cuối chương đủ);
- "**Trong thực hành.**" (≥ 7 chỗ): tối đa một lần mỗi mục `##` (GC14, GC-RL-9).
Người viết G2 chạy `note_checks.py` sau mỗi phần ≈ 150 dòng; đích: không còn cụm nào vượt ngưỡng của GC28.

## 5. Bảng thuật ngữ Việt–Anh (VP2, VP-RL-11)

Tiếng Việt đứng trước; tên tiếng Anh trong ngoặc ở lần đầu trên mặt trang và trong ghi chú, sau đó chỉ tiếng Việt. Các thuật ngữ đã có ở Bài 01–08 (lợi tức, chính sách tham lam, mạng mục tiêu, bộ nhớ phát lại, lô, mục tiêu DQN, bộ ba bất ổn) không nhắc tiếng Anh lại.

| Tiếng Việt | Tiếng Anh | Ghi chú dùng |
|---|---|---|
| độ chệch của phép cực đại | maximization bias | Sutton và Barto §6.7; bỏ "sai lệch cực đại" (deck nguồn), "thiên lệch cực đại" (Nhận xét 06.26 dùng; ghi chú Bài 09 viết một lần "còn gọi là thiên lệch cực đại, Nhận xét 06.26") |
| đánh giá cao | overestimation | chỉ khi nói về số của van Hasselt và cộng sự (2016); trong định nghĩa dùng "chệch lên" |
| chệch lên, chệch xuống (chệch âm) | positive bias, negative bias / underestimation | |
| ước lượng kép | double estimator | van Hasselt (2010) |
| ước lượng đơn | single estimator | chỉ ở ghi chú, một lần |
| học kép | double learning | Sutton và Barto tr. in 135 |
| Q-learning kép | Double Q-learning | "Q-learning" giữ theo VP-RL-11 |
| DQN kép | Double DQN (DDQN) | không viết "DDQN" trên mặt trang |
| mục tiêu DQN kép | Double DQN target | |
| hành động được chọn, $a^*$ | — | "chọn" và "đánh giá" là hai động từ cố định của nửa 1 |
| chính sách tham số hóa | parameterized policy | |
| sở thích hành động | action preference | $h(s,a,\theta)$; Sutton và Barto (13.2) |
| sở thích tuyến tính | linear preferences | (13.3) |
| chính sách softmax | softmax policy (soft-max in action preferences) | "softmax" giữ nguyên, không dịch |
| chính sách Gaussian | Gaussian policy | "Gaussian" giữ; ghi chú viết "phân phối chuẩn (Gaussian)" một lần |
| hàm mục tiêu | objective (performance measure) | $J(\theta)$; Sutton và Barto gọi "performance measure" |
| tăng gradient | gradient ascent | |
| sai phân hữu hạn | finite differences | |
| hàm điểm | score function | Sutton và Barto gọi $\nabla\ln\pi$ là "eligibility vector" (tr. in 328); Williams (1992) "characteristic eligibility"; ghi chú nêu một lần |
| mẹo tỉ số khả năng | likelihood-ratio trick | đẳng thức $\nabla\pi=\pi\nabla\log\pi$; chỉ ở ghi chú |
| quỹ đạo, xác suất quỹ đạo | trajectory, trajectory probability | "quỹ đạo" đã có ở Định nghĩa 02.3 |
| định lý gradient chính sách | policy gradient theorem | |
| phân bố chiếm dụng chiết khấu | discounted state-occupancy distribution | $\nu^\pi_\gamma$; Bài 10 dùng cùng tên và ký hiệu (mục 8, KN 19) |
| miền hỗ trợ | support | (G2) |
| REINFORCE | REINFORCE | giữ theo VP-RL-11; ghi chú nêu nguồn gốc tên (Williams 1992) trong một câu |
| ước lượng gradient | gradient estimator | $\widehat g$ |
| hàm mất mát thay thế | surrogate loss | chỉ ở "Cài đặt" |
| học theo chính sách, học khác chính sách | on-policy, off-policy | đã có ở Định nghĩa 06.20 |
| đường cơ sở | baseline | chỉ ở dòng nối Bài 10 (E06, Bài tập 09.11); không định nghĩa |
| phương sai | variance | |
| lượt ngắn | — | tên của lượt $(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ trong ví dụ |

## 6. Bảng đánh số và dẫn chiếu

### 6.1 Số cũ → số mới (ghi chú; một bộ đếm cho Định nghĩa…Thuật toán, bộ đếm riêng cho Ví dụ và Bài tập)

| Số cũ | Tên cũ | Số mới | Ghi chú |
|---|---|---|---|
| Định nghĩa 09.1 | độ chệch của phép cực đại | Định nghĩa 09.1 | |
| Mệnh đề 09.2 | $\beta\ge0$ | Mệnh đề 09.2 | thêm điều kiện dấu bằng |
| Nhận xét 09.3 | nhầm lẫn về độ chệch | bỏ | phương án sai của "Câu hỏi:" |
| (văn bản) | ước lượng kép | Định nghĩa 09.3 | mới thành khối |
| Mệnh đề 09.4 | ước lượng kép không chệch lên | Mệnh đề 09.4 | |
| (văn bản) | mục tiêu Double DQN | Định nghĩa 09.5 | mới thành khối |
| Thuật toán 09.5 | Double DQN | Thuật toán 09.6 | listing tách hàm con |
| — | | Hệ quả 09.7 | mới: $\theta^-=\theta$ |
| — | | Nhận xét 09.8 | mới: cài đặt DQN kép |
| Nhận xét 09.6 | phạm vi Double DQN | Nhận xét 09.9 | thêm số có nguồn |
| Thuật toán 09.7 | Double Q-learning | Thuật toán 09.10 | |
| Nhận xét 09.8 | nhầm lẫn về Double Q-learning | bỏ | |
| Nhận xét 09.9 | lưới gộp trạng thái | Đọc thêm, không số | |
| Định nghĩa 09.10 | chính sách tham số hóa | Định nghĩa 09.11 | |
| Định nghĩa 09.11 | chính sách softmax | Định nghĩa 09.12(a) | |
| Định nghĩa 09.12 | chính sách Gaussian | Định nghĩa 09.12(b) | |
| Nhận xét 09.13 | nhầm lẫn về chính sách ngẫu nhiên | bỏ | một câu ở §3.1 |
| Định nghĩa 09.14 | hàm mục tiêu $J$ | Định nghĩa 09.13 | |
| Định nghĩa 09.15 | hàm điểm | Định nghĩa 09.14 | |
| Mệnh đề 09.16 | hàm điểm softmax | Mệnh đề 09.15(a) | |
| Mệnh đề 09.17 | $\mathbb E[\psi]=0$ | Mệnh đề 09.16 | |
| Mệnh đề 09.18 | hàm điểm Gaussian | Mệnh đề 09.15(b) | |
| Nhận xét 09.19 | nhầm lẫn về hàm điểm | bỏ | |
| Định nghĩa 09.20 | quỹ đạo, xác suất quỹ đạo | Định nghĩa 09.17 | |
| Bổ đề 09.21 | $\nabla\log p_\theta(\tau)=\sum\psi_t$ | Bổ đề 09.18 | |
| Bổ đề 09.22 | phần thưởng quá khứ | Bổ đề 09.19 | |
| Định lý 09.23 | gradient chính sách | Định lý 09.20 | giữ nhãn (G1)–(G4) |
| Hệ quả 09.24 | dạng chiếm dụng | Hệ quả 09.21 | giữ ký hiệu $\nu^\pi_\gamma$ (Bài 10 dòng 1003); chứng minh sang Đọc thêm |
| Thuật toán 09.25 | REINFORCE | Thuật toán 09.22 | |
| Hệ quả 09.26 | không chệch | Hệ quả 09.23 | |
| — | | Nhận xét 09.24 | mới: cài đặt REINFORCE |
| Nhận xét 09.27 | nhầm lẫn về REINFORCE | Nhận xét 09.25 (đánh giá) | nội dung về phương sai và hội tụ chuyển vào; dạng "nhầm lẫn" bỏ |
| Ví dụ 09.1 | CartPole $108{,}5$ | Ví dụ 09.2 | |
| Ví dụ 09.2, 09.3 | nhiễu $\pm1$, khoảng cách | Ví dụ 09.4 | số xe đua |
| Ví dụ 09.4, 09.5 | ước lượng kép | trong Định nghĩa 09.3, sau Mệnh đề 09.4 | |
| Ví dụ 09.6 | mục tiêu $5{,}5$ / $4{,}6$ | Ví dụ 09.5 | số xe đua |
| Ví dụ 09.7 | Double Q-learning $4\to4{,}06$ | Ví dụ 09.7 | số xe đua |
| Ví dụ 09.8, 09.9 | lưới gộp | Đọc thêm | |
| Ví dụ 09.10–09.13 | bài toán một bước, $J$, sai phân | Ví dụ 09.8, 09.9 | số xe đua |
| Ví dụ 09.14–09.16 | hàm điểm | trong Mệnh đề 09.15 | |
| Ví dụ 09.17, 09.18 | quỹ đạo, định lý | Ví dụ 09.10 | |
| Ví dụ 09.19 | một cập nhật REINFORCE | Ví dụ 09.11, 09.12 | |
| Ví dụ 09.20 | phương sai | Ví dụ 09.13 | |
| Ví dụ 09.21 | bỏ $\gamma^t$ | Ví dụ 09.14 | |
| — | | Ví dụ 09.1, 09.3, 09.6 | mới |
| Tình huống 09.1, 09.2 | | Tình huống 09.1, 09.2 | giữ |
| Bài tập 09.1–09.11 | | Bài tập 09.1–09.11 | nội dung theo mục 7.1; Bài tập 09.7 giữ nguyên nội dung câu (a) |
| Bài tập 09.12–09.17 (`exercises.md`) | | Bài tập 09.12–09.16 | năm bài của Sutton và Barto, mục 7.2 |
| Bài tập 09.12, 09.13, 09.14, 09.15, 09.16, 09.17 (`exercises.md`) | Sarsa kỳ vọng kép; hành lang ngắn, chính sách tất định; hàm điểm softmax; định lý có chiết khấu; xác suất tối ưu trên hành lang ngắn; Bernoulli–logistic | 09.12; 09.13 (câu dẫn); 09.14; 09.15; 09.13; 09.16 | 09.13 cũ và 09.16 cũ gộp thành 09.13 mới |

### 6.2 Dẫn chiếu tới số Bài 09 trong Bài 10–13 (`scratchpad/lec09/plan/refs.py`, kết quả `refs.txt`)

Bài 11–13 không dẫn số nào của Bài 09 (chỗ khớp duy nhất ở `materials/lec-12` là số arXiv 2109.11251). Bài 10 có 34 chỗ; mọi kết quả được dẫn còn trong bài mới. Bảng cho người sửa Bài 10 (vai G5 theo `quy-trinh-dung-bai.md`; sửa Bài 10 cần lượt riêng, mục 8, KN 13):

| Tệp | Dòng | Số cũ | Số mới |
|---|---|---|---|
| `materials/lec-10/exercises.md` | 15 | Định nghĩa 09.20; Bổ đề 09.21 | Định nghĩa 09.17; Bổ đề 09.18 |
| | 21 | Định nghĩa 09.15 | Định nghĩa 09.14 |
| | 294 | Mệnh đề 09.18 | Mệnh đề 09.15(b) |
| | 296 | Bài tập 09.7(a) | Bài tập 09.7(a) (không đổi) |
| | 311 | Mệnh đề 09.17 | Mệnh đề 09.16 |
| `materials/lec-10/lecture-note.md` | 28 | Định nghĩa 09.10, 09.11, 09.14 | Định nghĩa 09.11, 09.12, 09.13 |
| | 29 | Định nghĩa 09.15; Mệnh đề 09.16, 09.17 | Định nghĩa 09.14; Mệnh đề 09.15, 09.16 |
| | 30 | Định nghĩa 09.20; Bổ đề 09.21, 09.22 | Định nghĩa 09.17; Bổ đề 09.18, 09.19 |
| | 31 | Định lý 09.23; Hệ quả 09.24 | Định lý 09.20; Hệ quả 09.21 |
| | 39 | Hệ quả 09.24 | Hệ quả 09.21 |
| | 40 | Thuật toán 09.25; Hệ quả 09.26; Nhận xét 09.27; Ví dụ 09.20, 09.21 | Thuật toán 09.22; Hệ quả 09.23; Nhận xét 09.25; Ví dụ 09.13, 09.14 |
| | 100 | Thuật toán 09.25 | Thuật toán 09.22 |
| | 102 | Định lý 09.23; Hệ quả 09.26; Ví dụ 09.21 | Định lý 09.20; Hệ quả 09.23; Ví dụ 09.14 |
| | 107 | Mệnh đề 09.16 | Mệnh đề 09.15(a) |
| | 181 | Hệ quả 09.26 | Hệ quả 09.23 |
| | 220 | Mệnh đề 09.17 | Mệnh đề 09.16 |
| | 256 | Thuật toán 09.25 | Thuật toán 09.22 |
| | 258 | Bổ đề 09.22 | Bổ đề 09.19 |
| | 261 | Định lý 09.23 | Định lý 09.20 |
| | 272 | Hệ quả 09.26; Định lý 09.23 | Hệ quả 09.23; Định lý 09.20 |
| | 283 | Mệnh đề 09.17 | Mệnh đề 09.16 |
| | 314 | Hệ quả 09.26 | Hệ quả 09.23 |
| | 339 | Mệnh đề 09.17 | Mệnh đề 09.16 |
| | 383, 389 | Hệ quả 09.24 | Hệ quả 09.21 |
| | 414 | Hệ quả 09.24; Mệnh đề 09.17 | Hệ quả 09.21; Mệnh đề 09.16 |
| | 461 | Thuật toán 09.25 | Thuật toán 09.22 |
| | 478 | Định nghĩa 09.11; Mệnh đề 09.16 | Định nghĩa 09.12(a); Mệnh đề 09.15(a) |
| | 592 | Định lý 09.23 | Định lý 09.20 |
| | 929 | Ví dụ 09.21 | Ví dụ 09.14 |
| | 1003, 1128, 1153 | Hệ quả 09.24 | Hệ quả 09.21 |
| `lecture-10-trpo-va-ppo.html` | 33 | Thuật toán 09.25; Hệ quả 09.26; Định nghĩa 09.15 | Thuật toán 09.22; Hệ quả 09.23; Định nghĩa 09.14 |
| | 82 | Mệnh đề 09.16 | Mệnh đề 09.15(a) |
| | 234 | Mệnh đề 09.17 | Mệnh đề 09.16 |

Điều kiện để bảng đúng: Bài 10 dòng 107 dùng bài toán một bước của riêng nó và chỉ dẫn công thức hàm điểm; dòng 40, 102, 929 dẫn Ví dụ 09.20, 09.21 cũ theo ý (phương sai, bỏ $\gamma^t$ làm chệch), không theo số, nên Ví dụ 09.13, 09.14 mới thay được; dòng 1003 cần Hệ quả 09.21 giữ tên $\nu^\pi_\gamma$ và câu "dồn phần khối còn lại vào trạng thái hấp thụ"; dòng 1128 cần "các giả thiết của Hệ quả 09.21" giữ như Hệ quả 09.24 cũ. Người viết G2 kiểm từng dòng bằng `refs.py` sau khi ghi chú mới xong.

### 6.3 Dẫn chiếu tới Bài 01–08 trong Bài 09

Ghi chú cũ dẫn 37 số của Bài 02–08; mọi số đều có trong ghi chú mới của bài tương ứng với đúng loại khối (kiểm bằng `grep '^::: '`): Định nghĩa 02.3, 02.9, 02.15; Nhận xét 02.12; Bổ đề 03.2 (có phần (d)); Mệnh đề 03.4; Định nghĩa 03.14; Hệ quả 03.18; Định lý 04.18 (có phần (c)), 04.29; Định lý 06.24; Định nghĩa 08.4, 08.8, 08.10, 08.11, 08.18; Nhận xét 08.7, 08.17; Thuật toán 08.12. Bản mới dùng thêm: Ví dụ 02.2, 03.1, 03.10, 05.1, 07.2, 07.13, 08.2, 08.11; Định nghĩa 06.20, 07.21, 07.26, 07.29; Thuật toán 06.22; Nhận xét 06.26, 07.30, 08.14, 08.19; Hệ quả 08.3, 08.13; Mệnh đề 08.9; Định nghĩa 08.2 (Mạng Q), khác Ví dụ 08.2 (Xe đua với quan sát mức nóng).

Số sai ở tệp khác của Bài 09 (sửa khi dựng lại, không dẫn lại):
- deck cũ: "Định nghĩa 03.4" (là Mệnh đề 03.4), "Định nghĩa 03.9" (là Mệnh đề 03.9), "Bổ đề 03.20" (là Nhận xét 03.20); deck được dựng lại toàn bộ;
- notebook `thuc-hanh-double-dqn-reinforce-breakout.ipynb`: "Nhận xét 08.21" không có trong Bài 08 mới;
- hai notebook dẫn số Bài 09 cũ (Thuật toán 09.5 ×14, 09.25 ×30, Hệ quả 09.26 ×12, Ví dụ 09.1–09.21, Bài tập 09.9…) và kiểm bằng `assert` các số của ví dụ cũ ($5{,}5$; $4{,}6$; $4{,}06$; bài toán một bước); mục 8, KN 12;
- `exercises.md` dẫn số cũ (Định nghĩa 09.10, 09.11, 09.14, 09.15; Mệnh đề 09.16, 09.17, 09.4; Định lý 09.23; Hệ quả 09.24; Thuật toán 09.7, 09.25; Ví dụ 09.8): đổi theo 6.1 ở lượt G4.

## 7. Bài tập

### 7.1 "Bài tập củng cố" của ghi chú (BT-RL-6: Bài 08–10 chỉ đặt bài tập của ghi chú ở mục này; ba mức, mỗi bài có `hint` và `solution`)

Mười một bài, giữ số 09.1–09.11 để `exercises.md` dùng 09.12–09.16. Mọi bài dùng số xe đua, trừ 09.7 (Bài 10 dẫn câu (a)) và 09.11 (bài toán một bước, dữ liệu viết lại trong khối). Số trong cột "Đáp số" tính bằng `scratchpad/lec09/plan/bt9.py` và `vi_du_chung9.py`; G1c tính lại.

| Số | Mức | Tên | Nội dung | Đáp số sơ bộ | Mục tiêu |
|---|---|---|---|---|---|
| 09.1 | nhận biết | Phép cực đại trên ước lượng không chệch | nhiễu $\pm3$ thay $\pm1$ ở Mát và ở Nóng | Mát $\beta=\tfrac{21}{16}$; Nóng $0$ | 1 |
| 09.2 | tính toán | Độ chệch khi một hành động tốt hơn | hai hành động cách nhau $d$, nhiễu $\pm c$: chứng minh $\beta=\max(0;\tfrac{2c-d}4)$; kiểm với Mát | $c=1$: $\tfrac5{16}$ | 1 |
| 09.3 | tính toán | Mục tiêu DQN và DQN kép với cờ kết thúc | lô $\{\tau_1,\tau_3\}$ tại $\theta$, $\theta^-$ cuối Ví dụ 08.11, có $Z$ và $U$ (giữ ý của Bài tập 09.11 cũ) | $\tau_1$: $\tfrac{79}{64}$ và $\tfrac{19}{16}$; $\tau_3$: $-10$ cả hai | 2 |
| 09.4 | tính toán | Nhánh còn lại của Q-learning kép | lượt 1 với đồng xu $Q_1,Q_1,Q_2,Q_2$, $Q_1=Q_2=0$, $\alpha=\tfrac14$, hòa chọn "chậm" (giữ ý của Bài tập 09.3 cũ); thứ tự $Q_2,Q_1,Q_2,Q_1$ chỉ cho ảnh gương của Ví dụ 09.7 | $Q_1(\mathrm M,\mathrm{nh})=\tfrac12$ ($y=2$); $Q_1(\mathrm N,\mathrm{ch})=\tfrac14$ ($a^*=\mathrm{nh}$ theo $Q_1(\mathrm M,\cdot)=(0;\tfrac12)$, $y=1+\tfrac12Q_2(\mathrm M,\mathrm{nh})=1$, Q-learning cho $\tfrac54$); $Q_2(\mathrm M,\mathrm{nh})=\tfrac{17}{32}$ ($y=\tfrac{17}8$); $Q_2(\mathrm N,\mathrm{nh})=-\tfrac52$ (`plan/dq9.py`, khớp `g1c.py` hàm `dql`) | 2, 3 |
| 09.5 | nhận biết | Hàm điểm softmax và Gaussian | tại $\theta=(0;-\ln3)$ cả bốn cặp; Gaussian với $x=(1;2)$, $a=-\tfrac12$ | $\psi(\mathrm M,\mathrm{nh})=(-\tfrac34;\tfrac34)$; $\psi(\mathrm N,\mathrm{nh})=(-\tfrac95;\tfrac95)$ | 4 |
| 09.6 | tính toán | Sai phân trung tâm | $(J(\theta+\epsilon u_k)-J(\theta-\epsilon u_k))/(2\epsilon)$ tại $\theta=0$, $\epsilon=0{,}1$; so với sai phân một phía và $\tfrac{414}{289}$ | $1{,}4273$ so với $1{,}4325$ | 4, 5 |
| 09.7 | chứng minh | Học độ lệch chuẩn Gaussian | giữ nguyên câu (a) $\partial\log\pi/\partial\omega=(a-\mu)^2/\sigma^2-1$ với $\sigma=e^\omega$ (Bài 10 dẫn); câu (b) kỳ vọng bằng $0$ | — | 4 |
| 09.8 | tính toán | Kiểm định lý gradient chính sách tại một tham số khác | tại $\theta=(0;-\ln3)$: tính $\nabla J$ từ hệ Bellman | $(\tfrac{718}{6075};-\tfrac{718}{6075})\approx(0{,}118;-0{,}118)$ (G1c kiểm phân số) | 5 |
| 09.9 | tính toán | Một cập nhật REINFORCE trên lượt ngắn | lượt $(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ tại $\theta=0$, $\alpha=\tfrac14$ | $\widehat g=(\tfrac{13}2;-\tfrac{13}2)$; $J\approx2{,}07$ | 6 |
| 09.10 | vận dụng | Tổng hợp trên xe đua | lượt 2 tại $\theta=(\tfrac34;-\tfrac34)$ (sau Ví dụ 09.11); (a) hàm điểm; (b) $\widehat g$; (c) $J$ trước và sau bước $\alpha=\tfrac14$; (d) so với mục tiêu DQN kép của $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $\widehat g\approx(5{,}90;-5{,}90)$; $J$ từ $\approx2{,}279$ xuống $\approx2{,}023$: bước vượt cực đại của lớp | 6, 7 |
| 09.11 | vận dụng | Cộng một hằng vào phần thưởng | bài toán một bước của Bài tập 09.9 cũ, dữ liệu viết lại; kỳ vọng của $\widehat g$ không đổi, phương sai $\tfrac49$, $\tfrac{16}9$, $0$ (vai b mục 6 xác nhận); một câu: trên xe đua, cộng hằng đổi cả $\nabla J$ vì độ dài lượt phụ thuộc $\theta$ | $\tfrac49$; $\tfrac{16}9$; $0$ | 7 |

D12–D13 của deck dùng Bài tập 09.10 với lời giải trên mặt trang (TB32). Bài tập 09.10 cho thấy một lượt có thể làm $J$ giảm dù ước lượng không chệch, nối với "Câu hỏi:" D10. Bài 09.4 cũ (xác suất khác $\tfrac12$ ở ô xám) và 09.6 cũ (sai phân trung tâm trên bài toán một bước) thay bằng 09.6 mới trên xe đua; ô xám sang Đọc thêm (KN 4).

### 7.2 `exercises.md` (BT-RL-1: chỉ bài tập của giáo trình chính, Sutton và Barto 2018)

Sáu bài cũ dùng năm bài của Sutton và Barto (6.13, 13.1, 13.2, 13.3, 13.5), vì 13.1 bị tách làm hai (vai b, `phan-tich-nguon.md` mục 5.2; đã đối chiếu tr. in 323–324, 328). Bộ mới giữ năm bài đó và đánh số lại 09.12–09.16. Không thêm Bài tập 13.4 (Bài tập 10.17 của Bài 10) và 2.9 (Bài 10 đã dùng).

| Số | Nguồn | Mạch (mục `Mạch | Mở phần | Bài tập`) | Giữ hay sửa |
|---|---|---|---|---|
| 09.12 | Sutton và Barto Bài tập 6.13 (Q-learning kép kỳ vọng, ε-tham lam) | 2 | giữ; đổi "Double Expected Sarsa" thành "Sarsa kỳ vọng kép (Double Expected Sarsa)" theo VP-RL-11; đề ở B18 |
| 09.13 | ghi cũ "Bài tập 13.1, phần thứ nhất": sai; Sutton và Barto Bài tập 13.1 (tr. in 324, PDF 346) chỉ hỏi biểu thức đúng của xác suất tối ưu chọn "phải" trong Ví dụ 13.1; câu (a)–(c) của 09.13 dựng từ dữ kiện Ví dụ 13.1 (tr. in 323) | 3 | **sửa: gộp vào 09.16** thành các câu dẫn (chính sách tất định kẹt, $J(\tfrac12)=-12$) trước câu hỏi của sách. Không còn bài nào của giáo trình thay được: Bài tập 2.9 (softmax hai hành động là hàm logistic, tr. in 37) và 13.4 đã dùng ở Bài 10, §6.7 chỉ có 6.13, chương 13 dừng ở 13.5, §16.5 không có bài tập. Bộ mới còn năm bài, đánh số lại: 09.12 (6.13), 09.13 (13.1, gộp), 09.14 (13.3), 09.15 (13.2), 09.16 (13.5); Bài 10 không dẫn số nào trong khoảng này (mục 6.2) |
| 09.14 | Bài tập 13.3 (hàm điểm softmax tuyến tính) | 3 | giữ; đề ở C16 |
| 09.15 | Bài tập 13.2 (tr. in 328, PDF 350: tổng quát hóa hộp tr. 199, (13.5), chứng minh tr. 325 và (13.8) để có thừa số $\gamma^t$) | 4 | **sửa giả thiết**: đề sách không đặt $T\le T_{\max}$, còn đề cũ đặt "$T\le T_{\max}$ dưới mọi $\pi_\theta$", điều này loại chính hành lang ngắn mà phần "Hướng dẫn" của tệp dùng. Thay bằng: MDP hữu hạn, dưới mọi $\pi_\theta$ lượt kết thúc với xác suất 1 từ mọi trạng thái (khi đó độ dài lượt có đuôi hình học, $\mathbb E[T]<\infty$), $0\le\gamma\le1$; lời giải chứng minh phép đổi thứ tự tổng và đạo hàm bằng đuôi hình học, như lập luận của sách (tr. in 325). Giả thiết này rộng hơn (G3) của Định lý 09.20 (KN 7 giữ (G3)), nên đề ghi rõ khác biệt trong một câu; số mới 09.15 giữ nguyên; mạch 4 vì cần Thuật toán 09.22 |
| 09.16 cũ | Bài tập 13.1 (xác suất tối ưu trên hành lang ngắn) | 3 | gộp với 09.13 cũ thành 09.13 mới; số kiểm của vai b: $p^*=2-\sqrt2\approx0{,}586$, $J^*=-(6+4\sqrt2)\approx-11{,}66$ |
| 09.17 cũ | Bài tập 13.5 (đơn vị Bernoulli–logistic) | 4 | giữ đề; số mới 09.16; đề ở D11 |

Đánh số lại kéo theo bốn chỗ ngoài mục 7.2, đã sửa theo duyệt của điều phối viên 2026-12-31: bảng 1.3 (dòng 4: "09.13, 09.14, 09.16" thành "09.13, 09.14"; dòng 6: "09.17" thành "09.16"), trang D11 (Bài tập 09.17 thành 09.16), trang E05 (09.12–09.17 thành 09.12–09.16), hàng cuối bảng 6.1. Hai phương án nếu không muốn đánh số lại: giữ 09.13 làm bài dựng thì trái BT-RL-1; để trống số 09.13 thì tệp có lỗ trong dãy số.
KN: chốt gộp 09.13 cũ vào 09.16 cũ và đánh số lại 09.12–09.16 (đề xuất), rồi sửa bốn chỗ trên; chốt giả thiết mới của 09.15.
Chốt (điều phối viên 2026-12-31): gộp 09.13 vào bài hành lang ngắn thành các câu dẫn, đánh số lại 09.12–09.16; không tệp nào ngoài Bài 09 dẫn tới 09.12–09.17.

Việc của lượt G4: đổi số dẫn theo 6.1; thay chữ "mini-batch", $\eta$ nếu có; liên kết "Trùng trang chiếu" theo mã trang mới; câu nối với ví dụ xe đua khi lời giải dùng ý của ghi chú (không đổi đề của giáo trình).

## 8. Rủi ro và quyết định

Mỗi mục: quyết định của bản này, lý do, phương án khác. Dòng "KN:" là việc điều phối viên chốt hay chuyển tác giả.

1. **Tên tệp deck.** Giữ `lecture-09-double-dqn-va-gradient-chinh-sach.html` dù tiêu đề là "DQN kép". Đổi tên làm gãy liên kết của `index.html`, `exercises.md` Bài 09–10, notebook và các mã `#/N` đã dẫn.
   KN: giữ tên tệp (đề xuất); đổi tên chỉ khi tác giả yêu cầu, cùng lượt sửa liên kết.
   Chốt (điều phối viên 2026-12-31): giữ tên tệp.
2. **Chạy tay DQN kép nối Ví dụ 08.11.** Dùng đúng chuỗi lô và tham số của Ví dụ 08.11 ($N=4$, $\lvert B\rvert=2$, $C=2$, $\alpha=\tfrac14$); bước $t=1$–$4$ trùng DQN, bước $t=5$ với lô $\{\tau_2,\sigma_0\}$ cho hai kết quả khác nhau ở cả hai tọa độ. Vai b đề xuất cặp $\theta=(\tfrac74;\tfrac92)$, $\theta^-=(\tfrac{15}4;\tfrac52)$ (mục tiêu $\tfrac{23}8$ và $\tfrac94$), số gọn hơn nhưng không nối Bài 08. Phương án dự phòng: lô $\{\tau_1,\sigma_0\}$ (chỉ đổi $\theta_{\mathrm{ch}}$, số gọn hơn).
   KN: chốt lô ở $t=5$ ($\{\tau_2,\sigma_0\}$ hay $\{\tau_1,\sigma_0\}$); chốt việc chạy tay bắt đầu từ $\theta=0$ (lặp bốn dòng của Ví dụ 08.11) hay bắt đầu ở $t=4$ với "Nhắc lại:" bốn dòng đầu.
   Chốt (điều phối viên 2026-12-31): lô $\{\tau_2,\sigma_0\}$ ở $t=5$; ghi chú viết đủ bảng $t=1$–$5$; deck bắt đầu từ trạng thái sau $t=4$, với "Nhắc lại:" $\theta$, $\theta^-$.
3. **Mạch 3 và mạch 4 tách nhau.** Gộp lại thành một mạch 31 trang, có hai "Câu hỏi:" và hai trang tiêu đề bị mất, vượt độ dài một mạch của Bài 05–08 (≤ 22). Bài 08 đã tách như vậy.
   KN: chốt tách (đề xuất) hay gộp.
   Chốt (điều phối viên 2026-12-31): tách mạch 3 và mạch 4.
4. **Lưới gộp ô xám của deck nguồn tr. 23–25.** Sang `## Đọc thêm` (≈ 300 từ) và ghi chú diễn giả C01; ví dụ chính là xe đua với đặc trưng mức nóng (TB25, một ví dụ chung). Nguồn của lưới chưa kiểm (vai b: có thể là Silver 2015, chưa có tệp); ghi chú cũ ghi nhầm nguồn là Sutton và Barto Ví dụ 13.1 (hành lang ngắn).
   KN: chốt chuyển lưới sang Đọc thêm; ghi nguồn là "deck nguồn tr. 23–25", không dẫn Silver khi chưa có tệp.
   Chốt (điều phối viên 2026-12-31): lưới sang Đọc thêm, nguồn ghi "deck nguồn tr. 23–25".
5. **Hai bài toán không đánh số khối.** Trang A09 và `### 1.3` ghi "Đầu vào/Đầu ra" dạng chữ, không thành Định nghĩa (bài toán chưa là khái niệm, như Bài 07–08).
   KN: chốt.
   Chốt (điều phối viên 2026-12-31): chốt.
6. **Chữ $\theta$ có hai vai.** Bài 08 dùng $\theta$ cho mạng Q, Sutton và Barto và Bài 10 dùng $\theta$ cho chính sách; đổi một trong hai phá dẫn chiếu. Hai vai không cùng xuất hiện trong một công thức; trang A02 và bảng ký hiệu ghi rõ hai vai.
   KN: chốt giữ $\theta$ cho cả hai.
   Chốt (điều phối viên 2026-12-31): $\theta$ cho cả hai vai, ghi rõ ở bảng ký hiệu.
7. **Giả thiết (G3) và ví dụ xe đua.** (G3) đòi $T\le T_{\max}$ hầu chắc chắn; lượt xe đua dài tùy ý (độ dài trung bình $\approx8$ dưới $\pi_0$, đuôi hình học). Giữ (G1)–(G4) đúng như Bài 10 dẫn; thêm sau Định lý 09.20 một câu có nguồn: với MDP hữu hạn và $0\le\gamma<1$, kết luận còn đúng khi bỏ $T\le T_{\max}$ (Sutton và cộng sự 2000, Định lý 1; vai b kiểm tr. 3); kiểm số ở C13 đứng trên câu đó. Phương án khác: thay (G3) bằng "lượt kết thúc hầu chắc chắn, độ dài có kỳ vọng hữu hạn" và chứng minh lại, nhưng Bài 10 dòng 102, 1128 dẫn (G1)–(G4) và có thể dùng cận $T_{\max}$ trong chứng minh.
   KN: chốt giữ (G3) cùng câu dẫn Sutton và cộng sự (2000) (đề xuất); nếu đổi (G3), Bài 10 phải rà lại các chứng minh dùng $T_{\max}$.
   Chốt (điều phối viên 2026-12-31): giữ (G3); câu dẫn Sutton và cộng sự (2000) chỉ thêm sau khi G2 kiểm trang; không kiểm được thì bỏ câu, giữ (G3).
8. **Ranh giới với Bài 10.** Không định nghĩa đường cơ sở, hàm lợi thế, actor–critic. Phương sai chỉ đo (D07) và nêu thành giới hạn (D09, E02, E06). Bài tập 09.11 (cộng hằng vào phần thưởng) giữ ở mức "phương sai đổi, kỳ vọng không đổi" trên bài toán một bước, không dùng từ "đường cơ sở" trong đề. Vai b đề xuất một lượt ba bước của hành lang ngắn có $\widehat g=(-1;1)$ ngược hướng gradient đúng làm cầu sang Bài 10: không đưa vào deck Bài 09 (đã có $27\%$ lượt sai chiều trên xe đua), để Bài 10 dùng nếu cần.
   KN: chốt ranh giới; chốt "đường cơ sở" chỉ xuất hiện ở dòng nối E06.
   Chốt (điều phối viên 2026-12-31): chốt ranh giới.
9. **REINFORCE cộng dồn tại $\theta_{\mathrm{old}}$.** Thuật toán 09.22 tính $\widehat g$ trên cả lượt tại tham số cũ rồi cập nhật một lần, như ghi chú cũ và Bài 10 (dòng 40, 100). Hộp của Sutton và Barto (tr. in 328) và deck nguồn tr. 40 cập nhật sau từng bước; ghi chú nêu khác biệt trong một câu ở Nhận xét 09.24: hai cách trùng nhau khi $\alpha\to0$, và chỉ cách cộng dồn là mẫu của $\nabla J(\theta_{\mathrm{old}})$.
   KN: chốt.
   Chốt (điều phối viên 2026-12-31): chốt.
10. **Bước học $\alpha=\tfrac14$ cho mọi ví dụ.** Dùng chung cho DQN kép (như Ví dụ 08.11), Q-learning kép và REINFORCE. Bản $\alpha=\tfrac12$ của Q-learning kép (số $1$, $\tfrac12$, $\tfrac{13}8$, $-5$) gọn hơn nhưng khác Bài 06–08.
    KN: chốt $\alpha=\tfrac14$.
    Chốt (điều phối viên 2026-12-31): $\alpha=\tfrac14$.
11. **Hình.** Không dùng lại `central-problem.svg` (nhãn trỏ "Mục 2…6", không có khối chung); vẽ mới `anchor-max-deck.svg` và bốn bản thu nhỏ; vẽ lại `ddqn-example.svg` với số xe đua; giữ `cartpole-overestimate.svg`, `past-reward-timeline.svg` sau khi sửa nhãn ≤ 5 âm tiết. Hình mới vẽ trước khi viết deck (bài học Bài 02).
    KN: chốt danh sách hình; G1c hay người vẽ hình kiểm số trên từng hình.
    Chốt (điều phối viên 2026-12-31): chốt danh sách hình; số trên hình do người vẽ kiểm bằng script, điều phối viên tính lại.
12. **Notebook.** Hai notebook dẫn số Bài 09 cũ (Thuật toán 09.5, 09.25, Hệ quả 09.26, Ví dụ 09.1–09.21) và kiểm bằng `assert` số của ví dụ cũ; notebook Breakout dẫn "Nhận xét 08.21" không còn trong Bài 08. Đổi ví dụ của ghi chú làm notebook lệch ghi chú. Phương án: (a) lượt riêng sửa số dẫn và thêm ô kiểm chạy tay trên xe đua (cần tác giả đồng ý vì đụng notebook đã công bố); (b) chỉ sửa số dẫn; (c) giữ nguyên, ghi lệch vào `note-for-author.md`.
    KN: chọn (a), (b) hay (c); đề xuất (b) trong lượt này, (a) khi tác giả yêu cầu.
    Chốt (điều phối viên 2026-12-31): phương án (b): chỉ sửa số dẫn trong notebook ở G6; lệch ví dụ ghi vào đề xuất tác giả.
13. **Dẫn chiếu từ Bài 10.** 34 chỗ ở 6.2 phải đổi số sau khi ghi chú Bài 09 mới được duyệt; commit riêng cho Bài 10 (không trộn hai bài trong một commit).
    KN: chốt thời điểm và vai sửa Bài 10.
    Chốt (điều phối viên 2026-12-31): sửa dẫn chiếu Bài 10 ở G6, commit riêng.
14. **`note-for-author.md` cũ.** Giữ các ý không trái bản này ($O_t=S_t$, sai khác có chủ ý của lưới, dạng cộng dồn của REINFORCE); ý trái bản này (ví dụ chung cũ, bảy mạch) ghi "đã thay" kèm ngày.
    KN: chốt; G2 cập nhật tệp.
    Chốt (điều phối viên 2026-12-31): chốt.
15. **Tầng của chính sách Gaussian và nguồn của ứng dụng AlphaGo.** Gaussian là ví dụ 2 của chính sách tham số hóa (tầng phụ), hàm điểm ở Mệnh đề 09.15(b), $\sigma$ học được ở Đọc thêm và Bài tập 09.7; giữ vì Bài 10 dẫn Mệnh đề 09.18 cũ và Bài tập 09.7(a). Ứng dụng AlphaGo (A10, C03) dựa trên Sutton và Barto §16.6; vai b chưa kiểm trang.
    KN: chốt tầng phụ cho Gaussian; G2 kiểm trang §16.6 hoặc bỏ AlphaGo, thay bằng ứng dụng đã kiểm.
    Chốt (điều phối viên 2026-12-31): Gaussian tầng phụ; AlphaGo: G2 kiểm §16.6, không kiểm được thì bỏ.
16. **Vai số liệu (G1c).** Dựng lại toàn bộ số của mục 3 và mục 7.1 ở thư mục riêng: bảng độ chệch (Mát, Nóng, $\pm1$, $\pm3$, $m$ hành động), bảng chạy tay DQN kép và DQN (cả hai lô dự phòng), Q-learning kép (hai thứ tự đồng xu), $J$ và $\nabla J$ bằng phân số đúng (gồm $\tfrac{414}{289}$, $\tfrac{718}{6075}$), sai phân một phía và trung tâm, REINFORCE trên ba lượt và Bài tập 09.10, độ dài lượt trung bình đúng dưới $\pi_0$ (chuỗi hấp thụ), phương sai đúng của $\widehat g$ nếu tính được bằng đệ quy (nếu không, giữ Monte Carlo kèm hạt giống và số lượt).
    KN: chốt danh sách; số nào lệch thì G1c thắng và mục 3 được sửa trước G2.
    Chốt (điều phối viên 2026-12-31): đã giao G1c; số lệch thì G1c thắng.
17. **Ví dụ CartPole.** $108{,}5$ và $99{,}3$ là một lần chạy của notebook Bài 08 (ô 44); notebook Bài 09 cho DQN kép $Q_0=116{,}96$ ở hạt giống 1 (vai b), tức DQN kép cũng vượt cận $100$ trên CartPole. Ghi "một lần chạy", cận $100$ có chứng minh một dòng; không so DQN với DQN kép trên số này.
    KN: chốt; nếu tác giả muốn so hai thuật toán thì dùng số trung bình nhiều hạt giống của Tình huống 09.1.
    Chốt (điều phối viên 2026-12-31): chốt.
18. **Thứ tự trong mạch 2.** Q-learning kép (thuật toán phụ) đặt sau DQN kép, theo thứ tự nguồn (deck tr. 20–21 sau tr. 15–19) và vì nó là bản dạng bảng của cùng nguyên tắc. Phương án khác theo lịch sử (van Hasselt 2010 trước 2016): Q-learning kép trước, làm cầu từ ước lượng kép sang DQN kép.
    KN: chốt thứ tự (đề xuất: theo nguồn).
    Chốt (điều phối viên 2026-12-31): theo nguồn.
19. **Hệ quả 09.21 và ký hiệu phân bố chiếm dụng.** Ghi chú viết $\nu^\pi_\gamma$ như Hệ quả 09.24 cũ (Bài 10 dòng 1003 dẫn tên này); deck C14 cũng dùng $\nu^\pi_\gamma$ để một chữ một nghĩa trong hai bài.
    KN: chốt $\nu^\pi_\gamma$ (C14 đã viết theo ký hiệu này).
    Chốt (điều phối viên 2026-12-31): $\nu^\pi_\gamma$.
20. **Bảo đảm của Q-learning kép và tên Rainbow.** Theo vai b, Định lý 1 của van Hasselt (2010) có sáu điều kiện (thêm MDP ergodic, phương sai phần thưởng hữu hạn) và chỉ có phác thảo chứng minh; ghi chú nêu đủ sáu điều kiện và chữ "phác thảo". Rainbow gộp sáu mở rộng (Hessel và cộng sự 2018): ghi chú nêu đủ sáu hoặc không liệt kê.
    KN: chốt.
    Chốt (điều phối viên 2026-12-31): nêu đủ sáu điều kiện, có chữ "phác thảo"; Rainbow nêu đủ sáu mở rộng.
21. **Độ dài.** Mạch 2 có 19 trang và hai thuật toán; nếu storyboard vượt 70 trang, cắt trước tiên B03 (gộp phi ví dụ vào B02) và B11 (gộp vào B10), sau đó C04. Ghi chú: thân ≈ 12 970 từ, sát trần mềm 13 000; nếu G2 vượt 13 500, chuyển Tình huống 09.2 rút gọn và đoạn "Trong thực hành" của §3 sang Đọc thêm.
    KN: chốt thứ tự cắt.
    Chốt (điều phối viên 2026-12-31): chốt thứ tự cắt.
