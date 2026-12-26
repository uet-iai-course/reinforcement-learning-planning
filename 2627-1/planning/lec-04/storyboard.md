# Storyboard Bài 04: Giải MDP bằng quy hoạch động

- **Deck:** `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` (dựng lại toàn bộ theo NT-RL-14; tên tệp giữ, `data-slide-id` cũ bỏ theo NT-RL-15(g)).
- **Nguồn nội dung duy nhất:** ghi chú `materials/lec-04/lecture-note.md`, commit `2f7b184` (P1). Số liệu: `scratchpad/lec04/so-lieu/so-lieu.md` (khớp ghi chú, 0 sai lệch). Bài tập: 04.1–04.6 ở ghi chú; 04.7–04.15 ở `exercises.md`.
- **Quy tắc:** NT1–NT34, P1–P11, NT-RL-7–18, TB1–TB33 của `NGUYEN-TAC-HOC-PHAN.md`; `CLAUDE.md` của học phần, mục "Deck structure and content"; `tools/courses/rl-plan/luat-co-dinh.md`. Mọi chữ lên mặt trang và ghi chú diễn giả viết theo `no-ai-slop`, chế độ Edit.
- **Dàn ý:** `planning/lec-04/outline.md` (G1, đã chốt). Chỗ lệch dàn ý ở mục 7.
- **Số đếm:** cách đếm của `deck_lint.py` (âm tiết ngoài KaTeX, cộng 1 mỗi công thức nội dòng, cộng mọi âm tiết của nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, chữ trong `<pre>`, số trong ô bảng, ghi chú diễn giả không tính). Số ghi "(đo)" lấy từ `scratchpad/lec04/sb-work/dem_mat_do.py` chạy trên tệp này; ước lượng ghi "(ước)".
- **Quy ước viết mục "Mặt trang":** `câu nối:` là câu nối ≤ 12 chữ (kết quả thừa hưởng, nhu cầu mới); `hộp:` một hộp nhấn; `hiển thị:` công thức hiển thị; `chú giải:` dòng `.formula-legend`; `bảng:` một bảng (hàng thụt bốn dấu cách); `hình:` một tệp SVG với độ rộng đặt trên trang; `nguồn:` dòng nguồn trên mặt trang; `listing:` khối `pre.algo-listing` (→ là một TAB); "(hiện dần)" là `fragment`. Mọi chuỗi trong ngoặc kép lên mặt trang đúng chữ.
- **Số hiệu khối:** theo ghi chú (Định nghĩa 04.1 … Định lý 04.27); "(Định nghĩa 04.k)" hay "(Định lý 04.k)" tối đa một lần mỗi trang. Số của Bài 03 viết `03.k`.

## 1. Câu hỏi, luận điểm, mục tiêu, khung chung

### 1.1 Câu hỏi trung tâm

"Khi biết hàm động lực, phép lặp nào tính được giá trị của một chính sách và tìm được chính sách tối ưu?" (dàn ý 1.1; trang `L04-1-09`, nhắc lại ở `L04-6-01`).

Vòng 1 deck (2026-12-24): hộp ở `L04-1-09` và `L04-6-01` ghi gọn một dòng, "**Câu hỏi:** Biết hàm động lực $p$, phép lặp nào tính $\tD{v_\pi}$ và tìm $\tC{\pi_*}$?", để bỏ cờ `LINE20` và để hình tổng kết không chạm chân trang; nội dung không đổi.

### 1.2 Luận điểm bìa

**Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** bìa không có dòng luận điểm; các phương án dưới đây chỉ còn là lịch sử. Ý của câu cũ nằm ở ghi chú diễn giả của bìa.

"Lặp lại phép nhìn trước một bước đưa mọi bảng giá trị về nghiệm Bellman." (16 âm tiết, phương án 1 đã chốt ở G1, rủi ro 17.)

Vòng 1 deck (2026-12-24), theo nhận xét mạch 1: bìa ghi "Lặp phép nhìn trước một bước thay cho giải hệ và liệt kê." (13 âm tiết), để luận điểm nói rõ phép lặp thay cho hai con đường của Bài 03 (giải hệ cho đánh giá, liệt kê cho điều khiển).

- Giữ phương án 1. "Nhìn trước một bước" và "phương trình Bellman" sinh viên đã có ở Bài 03 (Định nghĩa 03.16, Định lý 03.5). Câu gói cả bốn thuật toán: đánh giá lặp và tại chỗ về $v_\pi$, lặp giá trị về $v_*$, lặp chính sách dùng cùng phép nhìn trước để cải thiện.
- Phương án đã xét và không chọn: "Lặp phương trình Bellman thu hẹp sai số theo hệ số chiết khấu." (17 âm tiết) nói đúng tính co nhưng bỏ phần tìm chính sách tối ưu, nên không trả lời nửa sau của câu hỏi trung tâm.
- Điều kiện của luận điểm (MDP hữu hạn, $0\le\gamma<1$, biết $p$, lịch phủ mọi trạng thái) nằm ở ghi chú diễn giả của bìa (NT11).

### 1.3 Mục tiêu học tập (NT-RL-13, NT34)

Trang `L04-1-03`: "Sau bài này, sinh viên có thể:" rồi năm dòng của dàn ý 1.3, mỗi dòng ≤ 12 âm tiết.

| # | Dòng trên trang | Âm tiết | Trang phục vụ | Bài tập |
|---|---|---:|---|---|
| 1 | Giải thích tính co của toán tử Bellman. | 9 | `L04-2-02`, `L04-2-03`, `L04-2-09`, `L04-5-03` | 04.2; 04.8 |
| 2 | Thực hiện đánh giá lặp, đồng bộ và tại chỗ. | 10 | `L04-2-01`, `L04-2-04`–`L04-2-08`, `L04-3-01`–`L04-3-03` | 04.1, 04.3; 04.7, 04.10 |
| 3 | Giải thích định lý cải thiện chính sách. | 8 | `L04-4-04`–`L04-4-06`, `L04-4-14` | 04.4; 04.11 |
| 4 | Thực hiện lặp chính sách, lặp giá trị; chứng minh tối ưu. | 12 | `L04-4-07`–`L04-4-09`, `L04-4-11`, `L04-4-12`, `L04-5-02`, `L04-5-04`, `L04-5-05`, `L04-5-13`, `L04-5-14` | 04.4, 04.5, 04.6; 04.9, 04.12, 04.14, 04.15 |
| 5 | So sánh điều kiện hội tụ của các phương pháp. | 11 | `L04-2-10`, `L04-3-04`, `L04-3-05`, `L04-4-10`–`L04-4-13`, `L04-5-06`, `L04-5-07`, `L04-5-10`, `L04-6-04`, `L04-6-05` | 04.2, 04.5; 04.11, 04.13 |

Sáu mục tiêu của ghi chú được giữ nghĩa: mục tiêu 1 và 2 của ghi chú ở dòng 1, 2; mục tiêu 3 ở dòng 3; mục tiêu 4 (lặp chính sách tới chính sách ổn định, chứng minh tối ưu) và 5 (lặp giá trị, chặn sai số) gộp ở dòng 4 và 5; mục tiêu 6 ở dòng 5. Mỗi trang nội dung phục vụ ít nhất một dòng; trang khung (bìa, tiên quyết, nội dung, vấn đề trung tâm, tổng kết) phục vụ cả bài.

### 1.4 Khung lý thuyết chung

- **Bài toán:** biết hàm động lực $p$ của một MDP hữu hạn; (1) đánh giá chính sách: cho $\pi$, tính $v_\pi$; (2) điều khiển: tìm $\pi_*$ với $v_{\pi_*}=v_*$.
- **Đối tượng:** $\mathcal S=\{s_1,\dots,s_n\}$ không kết thúc, $\mathcal A(s)$, $m=\max_s\lvert\mathcal A(s)\rvert$, $p(s',r\mid s,a)$, $\gamma$; bảng $V\in\mathbb R^n$ với $V=0$ ở trạng thái kết thúc; $T_\pi$, $T_*$; $Q_V(s,a)$; phần dư $\Delta_\pi(V)$, $\Delta_*(V)$; ngưỡng $\eta$, sai số cho phép $\varepsilon$, ngân sách $K$, $I_{\max}$; lịch $\sigma_0,\sigma_1,\dots$
- **Giả thiết chung:** các tập hữu hạn; luật của môi trường và chính sách không đổi theo thời gian; phần thưởng bị chặn; $0\le\gamma<1$; biết đủ $p$. $\gamma=1$ chỉ ở phản ví dụ.
- **Chuỗi định nghĩa → kết quả → phương pháp:** $v_\pi=T_\pi v_\pi$ → $T_\pi$ co → hội tụ $\gamma^k$, chặn phần dư → ĐÁNH-GIÁ-LẶP → tại chỗ, thứ tự quét → giá trị nhìn trước, định lý cải thiện → LẶP-CHÍNH-SÁCH, dừng hữu hạn, ổn định là tối ưu (cho cả sự tồn tại nghiệm) → $T_*$ co → LẶP-GIÁ-TRỊ → lặp chính sách tổng quát → bất đồng bộ.
- **Giới hạn:** cần $p$ đầy đủ; $O(n^2m)$ mỗi lượt quét; số lượt tăng như $1/(1-\gamma)$; mọi bảo đảm thuộc MDP đã cho, không thuộc môi trường liên tục mà nó xấp xỉ.
- Trên deck, khung nằm ở ba chỗ: dòng "Giả thiết:" của `L04-1-02`, sơ đồ neo của `L04-1-04`, bảng tổng kết `L04-6-03`, `L04-6-04`, `L04-6-05`. Trang "Khung chung" riêng (A09) bỏ (mục 7, lệch 2).

### 1.5 Ánh xạ NT-RL-14 (bài có hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển |
|---|---|---|
| 1 bài toán | `L04-1-05` | `L04-4-01` |
| 2 ví dụ | `L04-1-06` (xe đua, bốn chính sách) | `L04-4-02` (đổi hành động ở Mát) |
| 3 ứng dụng có nguồn | `L04-1-07` (mặt đường, động cơ xe buýt, tài xế) | `L04-4-03` (CartPole rời rạc hóa, notebook) |
| 4 tính chất | `L04-2-01`–`L04-2-04` | `L04-4-04`, `L04-4-05` |
| 5 ý tưởng + cập nhật tính tay | `L04-2-05`: $V_1=(2;1)$ | `L04-4-06`: tham lam theo $v_{\pi_{\mathrm{nh}}}$ cho luôn chậm |
| 6 listing + chạy tay | `L04-2-06`, `L04-2-07` | `L04-4-07`, `L04-4-08` |
| 7 cài đặt | `L04-2-08` | `L04-4-09` |
| 8 đánh giá | `L04-2-09`, `L04-2-10` | `L04-4-10`–`L04-4-13` |
| 9 cải tiến (vòng rút gọn) | mạch 3: tại chỗ, thứ tự quét | mạch 5: lặp giá trị (thêm chạy tay); lặp chính sách tổng quát; bất đồng bộ |
| 10 câu hỏi, bài tập | `L04-2-11`, `L04-2-12`; `L04-3-06`, `L04-3-07` | `L04-4-14`, `L04-4-15`; `L04-5-11`–`L04-5-14` (bài tổng hợp có lời giải) |

- **Vòng đủ** (ĐÁNH-GIÁ-LẶP ở mạch 2, LẶP-CHÍNH-SÁCH ở mạch 4): ý tưởng với một cập nhật tính tay → listing tách hàm con → chạy tay hiện dần ngay sau → "Cài đặt" (không mã) → "Hội tụ …" và chi phí.
- **Vòng rút gọn:** tại chỗ (`L04-3-01`–`L04-3-05`); lặp giá trị (`L04-5-01`–`L04-5-07`, có chạy tay ba lượt vì Bài 05 và Bài 11 dùng lại); lặp chính sách tổng quát (`L04-5-08`); bất đồng bộ (`L04-5-09`, `L04-5-10`). Mỗi vòng mở bằng giới hạn có số của thuật toán trước, có một cập nhật tính tay, listing chỉ tô dòng đổi, kết thúc bằng bảo đảm có giả thiết.

### 1.6 Màu (dùng lại bảng màu Bài 03)

| Macro | Lớp | Đại lượng | Màu |
|---|---|---|---|
| `\tA` | `term-a` | phần thưởng $r$, $r_\pi$, $R_{t+1}$ | #B15A2B |
| `\tB` | `term-b` | $\gamma$ | #1565C0 |
| `\tC` | `term-c` | chính sách $\pi$, $\pi(a\mid s)$, tên chính sách | #7B5EA7 |
| `\tD` | `term-d` | giá trị $V$, $v_\pi$, $v_*$, $Q_V$, $q_\pi$ | #00796B |

- $p$, $P_\pi$, phép $\max$ của $T_*$, $\Delta$, $\eta$, $\varepsilon$ không tô. Màu không bao giờ là kênh duy nhất: mỗi số hạng có nhãn hay chú giải bằng chữ.
- Hình: hành động màu #2F3E7A (chậm nét liền, nhanh nét đứt, luôn kèm chữ); nền vàng #FFE9A8 đánh dấu phần đổi; ô đổi của bảng chạy tay dùng `td.trace-cell-changed`.
- KaTeX: không `\tag`, không chữ Việt trong `\text{}`; trạng thái, hành động chữ đứng: $\mathrm M,\mathrm N,\mathrm Q$, $\mathrm{ch},\mathrm{nh}$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_{\mathrm{deu}}$; $\mathrm c_1,\dots,\mathrm c_5$.

### 1.7 Công thức trung tâm mỗi mạch (NT31, NT32)

| Mạch | Công thức | Số hạng có nhãn | Dòng thay số | Trang |
|---|---|---|---|---|
| 2 | $(T_\pi V)(s)=\sum_a\underbrace{\tC{\pi(a\mid s)}}_{(1)}\sum_{s',r}p(s',r\mid s,a)\bigl[\underbrace{\tA r}_{(2)}+\underbrace{\tB\gamma\tD{V(s')}}_{(3)}\bigr]$ | (1) xác suất chọn $a$; (2) thưởng bước đầu; (3) giá trị trạng thái kế, chiết khấu một lần | $\tfrac72=\tA2+\tB{\tfrac12}\cdot3$ (kiểm điểm bất động, `L04-2-01`); $V_1(\mathrm M)=\tA2+\tB{\tfrac12}(\tfrac12\cdot0+\tfrac12\cdot0)=2$, $V_2(\mathrm M)=\tfrac{11}4$ (`L04-2-05`) | `L04-2-01`, `L04-2-05` |
| 2 | $\lVert V-\tD{v_\pi}\rVert_\infty\le\dfrac{\underbrace{\Delta_\pi(V)}_{(1)}}{\underbrace{1-\tB\gamma}_{(2)}}$ | (1) đo được từ bảng; (2) nhỏ khi $\gamma$ gần 1 | $V_0=0$: $\Delta=2$, chặn $4\ge\tfrac72$; dòng hai là bất đẳng thức tam giác cộng tính co | `L04-2-04`, `L04-2-07` |
| 3 | $V(s)\leftarrow(T_\pi V)(s)$, đọc bảng hiện thời | dòng đổi của listing tô màu | $V(\mathrm N)\leftarrow1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$ | `L04-3-01`, `L04-3-03` |
| 4 | $\tD{Q_V}(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[\underbrace{\tA r}_{(1)}+\underbrace{\tB\gamma\tD{V(s')}}_{(2)}\bigr]$ | (1) thưởng của $a$ ở bước đầu; (2) giá trị phần còn lại theo bảng | $\tD{Q_V}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot(-\tfrac23)=\tfrac23$ | `L04-4-06` |
| 4 | $\tD{v_{\pi'}}-\tD{v_\pi}=(I-\tB\gamma P_{\pi'})^{-1}\bigl(T_{\pi'}\tD{v_\pi}-\tD{v_\pi}\bigr)$ | ma trận không âm nhân $d\ge0$ | $\tC{\pi_{\mathrm{nh}}}\to\tC{\pi_2}$: $d=(\tfrac43;0)$, hiệu thật $(\tfrac83;0)$ | `L04-4-04`, `L04-4-05` |
| 5 | $(T_*V)(s)=\underbrace{\max_a}_{(1)}\underbrace{\tD{Q_V}(s,a)}_{(2)}$ | (1) chọn hành động tốt nhất; (2) nhìn trước một bước theo $V$ | $V(\mathrm M)\leftarrow\max\{\tfrac23,-\tfrac23\}=\tfrac23$; từ $v_{\pi_{\mathrm{nh}}}$: $T_*V=T_{\pi_{\mathrm{ch}}}V=(\tfrac23;-\tfrac53)$ | `L04-5-01`, `L04-5-02` |
| 5 | $\tD{V_{t+1}}(\sigma_t)\leftarrow(T\tD{V_t})(\sigma_t)$, ô khác giữ | chỉ ô theo lịch đổi | $V(\mathrm N)=0$: $V(\mathrm M)\to\tfrac83\ne\tfrac72$ | `L04-5-09`, `L04-5-10` |

Mỗi trang có công thức trung tâm có một dòng "Trực quan." (NT32).

### 1.8 Ký hiệu và thuật ngữ

- Ký hiệu theo Bảng ký hiệu của ghi chú. Vector theo thứ tự $(\mathrm M;\mathrm N)$; $Q$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$; $\nu=\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N)$ chỉ ở ghi chú diễn giả.
- Thuật ngữ theo dàn ý mục 5 (VP-RL-11): tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu trên mặt trang. Lần đầu: quy hoạch động (dynamic programming) `L04-1-01` ghi chú diễn giả và `L04-1-05`; đánh giá chính sách (policy evaluation), điều khiển (control) `L04-1-05`; toán tử Bellman đánh giá (Bellman expectation operator), điểm bất động (fixed point) `L04-2-01`; lượt quét (sweep) `L04-2-05`; ánh xạ co (contraction mapping), tính đơn điệu (monotonicity) `L04-2-02`; phần dư Bellman (Bellman residual), ngưỡng (threshold) `L04-2-04` (dòng kết luận); ngân sách (budget) `L04-2-06`; cập nhật tại chỗ (in-place update), thứ tự quét (sweep order) `L04-3-01`; giá trị nhìn trước một bước (one-step lookahead) `L04-4-06`; định lý cải thiện chính sách (policy improvement theorem) `L04-4-04`; lặp chính sách (policy iteration) `L04-4-07`; chính sách ổn định (stable policy) `L04-4-11`; toán tử Bellman tối ưu (Bellman optimality operator) `L04-5-02`; lặp giá trị (value iteration) `L04-5-01`; lặp chính sách tổng quát (generalized policy iteration) `L04-5-08` (vòng 2: bỏ "lặp chính sách cải biên" khỏi mặt trang, câu hỏi cho tác giả); quy hoạch động bất đồng bộ (asynchronous dynamic programming), lịch cập nhật (update schedule) `L04-5-09`; rời rạc hóa (discretization) `L04-1-08`.
- Không dùng "chính sách Markov dừng" (rủi ro 3): "chính sách trên trạng thái".

### 1.9 Câu hỏi mỗi mạch và hiểu nhầm (NT33, TB22)

| Mạch | Trang | Câu hỏi | Đáp án đúng | Phương án sai ↔ hiểu nhầm |
|---|---|---|---|---|
| 1 | `L04-1-08` | Liệt kê trên CartPole rời rạc hóa (324 ô, hai hành động) cần giải bao nhiêu hệ, mỗi hệ bao nhiêu phép tính? | kết quả cụ thể: $2^{324}$ hệ, mỗi hệ $\approx2{,}3\cdot10^7$ | (không trắc nghiệm) nhầm thường gặp: $2\cdot324$ hệ, tức cộng thay cho nhân số lựa chọn ở mỗi ô |
| 2 | `L04-2-11` | $\gamma=0{,}9$, một lượt quét đổi bảng không quá $0{,}03$: sai số của bảng không vượt quá bao nhiêu? | C. $0{,}3$ | A. $0{,}03$: coi phần dư là sai số; B. $0{,}033$: chia cho $\gamma$ thay cho $1-\gamma$ (đọc nhầm mẫu số của `L04-2-04`; vòng 3 thay phương án $0{,}27$); D. $3$: lấy $1-\gamma=0{,}01$ |
| 3 | `L04-3-06` | Lượt tại chỗ đầu, Nóng trước Mát, từ $V_0=0$: $V(\mathrm M)$ bằng bao nhiêu? | B. $\tfrac94$ | A. $2$: đọc $V(\mathrm N)$ cũ, tức quay về lượt đồng bộ; C. $\tfrac52$: quên xác suất $\tfrac12$ của nhánh sang Nóng |
| 4 | `L04-4-14` | $\pi_2$ (chậm ở Mát, nhanh ở Nóng), $v_{\pi_2}=(2;-10)$: chính sách tham lam theo $v_{\pi_2}$ là gì? | B. luôn chậm | A. $\pi_1$: chọn theo phần thưởng tức thời ($2>1$ ở Mát, $1>-10$ ở Nóng); C. $\pi_2$ giữ nguyên: bỏ phần thưởng, chỉ so giá trị trạng thái kế ($0>-4$ ở Nóng) |
| 5 | `L04-5-11` | Xe đua, $T_*$: lịch nào không bảo đảm $V_t\to v_*$? | C. luân phiên Mát, Nóng trong $1\,000$ bước, sau đó chỉ Mát | A. $100$ bước đầu chỉ Mát, sau đó luân phiên: nghĩ đoạn bỏ sót hữu hạn làm hỏng hội tụ; B. Mát hai lần, Nóng một lần, lặp lại: nghĩ mọi trạng thái phải được cập nhật đều nhau |

Mỗi câu hỏi có đúng một phương án đúng (rủi ro 20); lời giải trên mặt trang (hiện dần).

### 1.10 Quy ước markup

- Mạch 1 `data-mach="mo-dau"`; mạch 2 `data-mach="chinh" data-bai-toan="1"`; mạch 3 `data-mach="cai-tien" data-bai-toan="1"`; mạch 4 `data-mach="chinh" data-bai-toan="2"`; mạch 5 `data-mach="cai-tien" data-bai-toan="2"`; mạch 6 `data-mach="tong-ket"`.
- Trang `bai-toan`, `vi-du`, `ung-dung` của mạch 1 mang `data-bai-toan="1"`. Bài toán 2 có `bai-toan`, `vi-du`, `ung-dung` ở đầu mạch 4 (`L04-4-01`–`L04-4-03`), vì `order_check.py` đòi bốn bước của mỗi bài toán theo thứ tự và mỗi trang chỉ mang một số bài toán.
- `data-thuat-toan`: `danh-gia-lap` (`L04-2-05`–`L04-2-12`), `danh-gia-tai-cho` (`L04-3-01`–`L04-3-07`), `lap-chinh-sach` (`L04-4-06`–`L04-4-15`), `lap-gia-tri` (`L04-5-01`, `L04-5-02`, `L04-5-04`–`L04-5-07`). `data-vai`: `chinh` ở `L04-2-06`, `L04-4-07`; `cai-tien` ở `L04-3-02`, `L04-5-04`. Lặp chính sách tổng quát và bất đồng bộ không mang `data-thuat-toan` (khung và một dòng cập nhật, không có vết chạy riêng ngoài một bước).
- Listing: `div.algo-listing-cols` (hai cột), `pre.algo-listing`, `span.algo-name`, `span.line-changed` (dòng đổi), `span.algo-comment` (chú thích "▷ …"), một TAB mỗi mức thụt. Mỗi thủ tục ≤ 20 dòng, mỗi cột ≤ 14 dòng.
- Chạy tay: `table.trace.calc`, mỗi lượt bấm một hàng `tr.trace-step.fragment` ứng một hàm con của listing; ô đổi `td.trace-cell-changed`; fragment chỉ thêm, không xóa.
- Hình nhiều lớp: `figure.trace-stack` với `-base`, `-l1`, … (mục 9).
- Mã trang `L04-k-mm` (NGUYEN-TAC-HOC-PHAN §5): bìa `L04-1-01`; trang tiêu đề mạch `L04-k-00`, `id="mach-k"`, `section.strand-title`. Ánh xạ từ mã dàn ý ở mục 7.
- Không có "Bước <số>" trên mặt trang hay trong ghi chú diễn giả; không mã trang trên mặt trang.

### 1.11 Sơ đồ neo (TB2)

- Năm khối của `anchor-chain-deck.svg`: "Hai bài toán" → "Đánh giá chính sách lặp" → "Tại chỗ, thứ tự quét" → "Lặp chính sách" → "Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ" (nhãn khối 5 của hình cần sửa, mục "Hình cần vẽ"); thẻ vai trò "bài toán", "thuật toán", "cải tiến"; dòng mạch dưới khối. Đặt ở `L04-1-04`.
- `anchor-chain-summary.svg` (năm khối, mỗi khối một thẻ bảo đảm và một thẻ giới hạn nét đứt mở khối kế) ở `L04-6-01`; câu trả lời bằng chữ ở `L04-6-02`.
- Trang tiêu đề mạch không có bản thu nhỏ: NT-RL-18 chỉ cho `h2` và `p.strand-keys`, như Bài 02, Bài 03. Bốn dải `anchor-chain-l2…l5.svg` không dùng (mục 8, điểm 1).

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề | Chức năng | Đầu vào | Đầu ra | Đóng góp cho câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---:|---:|
| 1. Mở đầu | `mo-dau` | không (bìa `L04-1-01`) | đặt hai bài toán khi biết $p$, ví dụ xe đua, ứng dụng, giới hạn của Bài 03 | Bài 03: giải hệ; chứng nhận một ứng viên, không tìm; sự tồn tại nghiệm của phương trình tối ưu chưa chứng minh | hai bài toán, câu hỏi trung tâm | nêu câu hỏi: tính $v_\pi$ không giải hệ, tìm $\pi_*$ không liệt kê | 9 | 12 |
| 2. Đánh giá chính sách lặp | `chinh`, bài toán 1 | `L04-2-00` (`#/2`) | $v_\pi$ là điểm bất động của $T_\pi$; $T_\pi$ co; ĐÁNH-GIÁ-LẶP đủ vòng | phương trình Bellman kỳ vọng, $\lVert\cdot\rVert_\infty$ | $V_k\to v_\pi$, ngưỡng $\eta=(1-\gamma)\varepsilon$, chi phí $O(n^2m)$ mỗi lượt | phép lặp thứ nhất: $V\leftarrow T_\pi V$ | 13 | 26 |
| 3. Cập nhật tại chỗ và thứ tự quét | `cai-tien`, bài toán 1 | `L04-3-00` (`#/3`) | một bảng, ghi đè; thứ tự quét đổi tốc độ, không đổi giới hạn | lượt đồng bộ bỏ phí giá trị mới | ĐÁNH-GIÁ-TẠI-CHỖ, cùng điểm bất động, cùng hệ số $\gamma$ | phép lặp đánh giá rẻ bộ nhớ hơn, cùng bảo đảm | 8 | 13 |
| 4. Lặp chính sách | `chinh`, bài toán 2 | `L04-4-00` (`#/4`) | giá trị nhìn trước, định lý cải thiện, LẶP-CHÍNH-SÁCH đủ vòng, dừng hữu hạn, ổn định là tối ưu | $v_\pi$ đánh giá được; Định lý 03.17 | chính sách tối ưu sau hữu hạn vòng; sự tồn tại nghiệm của phương trình tối ưu | phép lặp thứ hai: đánh giá ↔ cải thiện | 16 | 29 |
| 5. Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ | `cai-tien`, bài toán 2 | `L04-5-00` (`#/5`) | $T_*$ co; LẶP-GIÁ-TRỊ; khung GPI; lịch bất đồng bộ; bài tổng hợp | mỗi vòng lặp chính sách đánh giá tới hội tụ | $V_k\to v_*$ với chặn $\Delta_*/(1-\gamma)$; lặp chính sách tổng quát nối hai thuật toán; điều kiện "mọi trạng thái vô hạn lần" | phép lặp thứ ba: $V\leftarrow T_*V$, và lịch cập nhật | 15 | 28 |
| 6. Tổng kết | `tong-ket` | `L04-6-00` (`#/6`) | sơ đồ neo có bảo đảm và giới hạn, câu trả lời có điều kiện, kết quả, bảng phương pháp (bảo đảm, giới hạn), câu hỏi tự kiểm tra, bài tập, tài liệu | mạch 1–5 | câu trả lời của bài; nối Bài 05 | trả lời câu hỏi trung tâm kèm giả thiết | 9 | 12 |
| **Tổng** | | | | | | | **70** | **120** |

**Liên kết giữa các mạch.**

- 1 → 2: giải hệ chỉ dùng được cho phương trình tuyến tính và tốn $\tfrac23n^3$; phép thế bảng vào vế phải dùng được cả khi có $\max$, nên bài toán 1 đi trước để dựng phép lặp đó (mặt trang: `L04-1-02`, hình `L04-1-05`).
- 2 → 3: lượt đồng bộ ở Nóng vẫn đọc $V_0(\mathrm M)=0$ dù $V_1(\mathrm M)=2$ đã có.
- 3 → 4: đánh giá cho biết $\pi_1$ tốt đến đâu, không chỉ ra chính sách tốt hơn (mặt trang: câu nối của `L04-4-01`).
- 4 → 5: nếu vòng 2 của lặp chính sách đánh giá luôn chậm bằng lượt quét, từ $v_{\pi_{\mathrm{nh}}}$, thì cần 9 lượt, trong khi chính sách tham lam đã là $\pi_1$ từ lượt 1 (ghi chú §5, đoạn mở; mặt trang: câu nối của `L04-5-01`).
- 5 → 6: mọi thuật toán đọc $p$ ở mỗi phép cập nhật; giới hạn đó mở Bài 05.

## 3. Mục từng trang

### Mạch 1. Mở đầu

`#/1`, `data-mach="mo-dau"`, 9 trang, 12 phút. Ghi chú: đoạn mở, Mục tiêu, Kiến thức tiên quyết, `## 1.` Khung NT11; hiện dần được dùng (NT-RL-15(c)).

**Dòng dẫn (cho người viết, không lên trang):** mạch đặt hai bài toán khi biết hàm động lực trên xe đua và cho thấy giải hệ, liệt kê của Bài 03 không mở rộng được.

**Câu chuyện.** Bài 03 tính $v_\pi$ bằng giải hệ và chứng nhận được một ứng viên tối ưu. Khi biết $p$, còn hai bài toán: đánh giá một chính sách và tìm chính sách tối ưu. Xe đua có bốn chính sách tất định, nên giải bốn hệ $2\times2$ là đủ; ba ứng dụng thật lập MDP hữu hạn từ dữ liệu ở quy mô lớn hơn nhiều. Câu hỏi cuối mạch đếm: trên CartPole rời rạc hóa, liệt kê cần $2^{324}$ hệ, mỗi hệ khoảng $2{,}3\cdot10^7$ phép tính. Câu hỏi trung tâm đòi một phép lặp thay cho cả giải hệ lẫn liệt kê.

**Thứ tự trên deck:** `L04-1-01` → … → `L04-1-09`.

#### `L04-1-01` Bìa
- **Dữ liệu:** `data-buoc="bia"`.
- **Mặt trang:**
  - "Học tăng cường · Bài 04"
  - "Giải MDP bằng quy hoạch động"
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không tính (bìa).
- **Ghi chú diễn giả:** Quy hoạch động (dynamic programming) ở đây là các phép lặp dùng hàm động lực $p$ của một MDP hữu hạn. Phép lặp thay cho giải hệ ở bài toán đánh giá và thay cho liệt kê ở bài toán điều khiển. Khi $0\le\gamma\lt 1$, lặp toán tử đánh giá đưa mọi bảng về $v_\pi$, lặp toán tử tối ưu đưa mọi bảng về $v_*$; lịch cập nhật từng trạng thái cũng hội tụ khi mọi trạng thái được cập nhật vô hạn lần. Lặp chính sách dùng cùng phép nhìn trước để đổi chính sách. **Nguồn:** ghi chú bài giảng Bài 04, phần mở chương. (≈ 108 âm tiết)
- **Lý do:** khung NT11, NT-RL-8. **Mục tiêu:** khung. **Liên kết:** → tiên quyết.
- **Quyết định:** sửa `L04-A01` cũ (luận điểm mới, rủi ro 17). Nguồn: deck nguồn tr. 1. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** bỏ `p.thesis` khỏi mặt trang; ghi chú diễn giả giữ ý của câu cũ, viết thành câu thường.

#### `L04-1-02` Tiên quyết: phương trình Bellman kỳ vọng và tối ưu
- **Dữ liệu:** `data-buoc="tien-quyet"`.
- **Mặt trang:**
  - "**Giả thiết:** MDP hữu hạn, biết hàm động lực $p$, $\tB\gamma\lt 1$."
  - "**Nhắc lại:**"
  - hiển thị: $$\begin{aligned}\tD{v_\pi}(s)&=\htmlClass{trace-cell-changed}{\sum_a\tC{\pi(a\mid s)}}\sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\tD{v_\pi}(s')\bigr]\\ \tD v(s)&=\htmlClass{trace-cell-changed}{\max_{a}}\sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\tD v(s')\bigr]\end{aligned}$$
  - "Trên: tuyến tính; một ẩn mỗi trạng thái."
  - "Dưới: có $\max$; chỉ kiểm bảng cho sẵn; chưa rõ có nghiệm." (hiện dần)
  - "thưởng · chiết khấu · chính sách · giá trị"
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Dòng trên là phương trình Bellman kỳ vọng (Định lý 03.5); vế phải là trung bình theo chính sách, nên phương trình tuyến tính theo bảng. Khi $\gamma\lt 1$ hệ có đúng một nghiệm là $v_\pi$ (Định lý 03.10), giải bằng khử Gauss khoảng $\tfrac23n^3$ phép tính, với $n$ là số trạng thái không kết thúc (Thuật toán 03.11). Dòng dưới là phương trình Bellman tối ưu: trung bình thay bằng cực đại, nên phương trình không tuyến tính và không giải được bằng khử Gauss. Bài 03 chỉ dùng nó để chứng nhận một bảng cho sẵn là $v_*$ (Định lý 03.17), không cho cách tìm bảng đó và không chứng minh bảng đó tồn tại. Bốn màu của dòng chú giải giữ nguyên trong cả bài. **Nguồn:** ghi chú bài giảng Bài 04, mục Kiến thức tiên quyết. (≈ 139 âm tiết)
- **Lý do:** TB19 (nhắc đúng hai công thức sắp dùng), TB28 Đ7 (giả thiết chung một lần); thay trang "Khung chung" (mục 7, lệch 2). Hai dòng dưới công thức nêu hai giới hạn của Bài 03 mà bài này gỡ: giải hệ tốn $\tfrac23n^3$ và phương trình tối ưu chỉ kiểm được, chưa chứng minh có nghiệm (vòng 1, toàn bài E1, mạch 1 góp ý 1-02). **Mục tiêu:** khung. **Liên kết:** ← bìa; → mục tiêu.
- **Quyết định:** sửa `L04-A01b`, `L04-A01c` cũ (gộp hai trang; nhắc lại thay cho định nghĩa lại $v_*$, rủi ro 4). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): thay "hệ $n$ ẩn" bằng "một ẩn mỗi trạng thái" ($n$ chưa định nghĩa).

#### `L04-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - danh sách đánh số:
    - "Giải thích tính co của toán tử Bellman." (hiện dần)
    - "Thực hiện đánh giá lặp và tại chỗ." (hiện dần)
    - "Giải thích định lý cải thiện chính sách." (hiện dần)
    - "Thực hiện lặp chính sách, chứng minh tối ưu." (hiện dần)
    - "Thực hiện lặp giá trị, chặn sai số." (hiện dần)
    - "So sánh chi phí, hội tụ các phương pháp." (hiện dần)
- **Số đếm:** xem mục 4; trần 60; mỗi dòng ≤ 12 âm tiết (`OBJ12`).
- **Ghi chú diễn giả:** Sáu dòng theo đúng thứ tự sáu mục tiêu của ghi chú, nên số mục tiêu trong tệp bài tập trỏ đúng dòng. Dòng 1 gồm toán tử đánh giá và toán tử tối ưu. Dòng 2 gồm cách chọn ngưỡng dừng theo sai số cho phép. Dòng 3 gồm quy tắc phá hòa. Dòng 4 gồm chứng minh chính sách ổn định là tối ưu. Dòng 5 gồm cách trích chính sách tham lam từ lặp giá trị. Dòng 6 gồm chi phí mỗi lượt và giả thiết của lịch bất đồng bộ. **Nguồn:** ghi chú bài giảng Bài 04, mục Mục tiêu học tập. (≈ 106 âm tiết)
- **Lý do:** NT-RL-13, NT34 (bảng 1.3). **Mục tiêu:** khung. **Liên kết:** → nội dung.
- **Quyết định:** sửa `L04-A02` cũ (năm dòng định tính). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`, `class="compact"`.
- **Mặt trang:**
  - chồng lớp:
    - hình: `anchor-chain-deck.svg` (rộng 900 px)
  - hai cột:
    - danh sách đánh số:
      - "Mở đầu"
      - "Đánh giá chính sách lặp"
      - "Cập nhật tại chỗ và thứ tự quét"
    - danh sách đánh số:
      - "Lặp chính sách"
      - "Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ"
      - "Tổng kết"
- **Số đếm:** xem mục 4; trần 60. Tên mạch 2, 3, 4 trùng tiêu đề `##` của ghi chú (`NOTECOPY` theo luật, NT28); tên mạch 1, 5, 6 đặt theo khung của deck (mạch 5 rút gọn, mục 8, điểm 7). Sáu nhãn mới trên hình đều ≤ 5 âm tiết, không tính.
- **Ghi chú diễn giả:** Năm khối xếp theo thứ tự phụ thuộc. Khối 1 nêu hai bài toán. Khối 2 lặp toán tử đánh giá; khối 3 giữ một bảng và chọn thứ tự quét. Khối 4 xen kẽ đánh giá và cải thiện; khối 5 gộp cải thiện vào từng lượt quét, rồi bỏ yêu cầu quét đủ. Nhãn trên mỗi mũi tên là giới hạn của khối trước; dòng dưới cùng ghi khối nào thuộc mạch nào. **Nguồn:** ghi chú bài giảng Bài 04, §1, hình năm khối. (≈ 86 âm tiết)
- **Lý do:** TB2 (sơ đồ neo ở mở đầu). **Mục tiêu:** khung. **Liên kết:** ← mục tiêu; → bài toán.
- **Quyết định:** sửa `L04-A02b` cũ (sáu mạch mới, sơ đồ neo năm khối). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): cập nhật alt theo nhãn mới của hình neo.
- **Sửa 2026-12-26 (NT-RL-18):** tên mạch 5 theo tiêu đề `##` của ghi chú; tên dài xuống hai dòng, nên `anchor-chain-deck.svg` thu từ 900 xuống 800 px (chữ nhỏ nhất 15,3 px) để danh sách không chạm chân trang.

#### `L04-1-05` Bài toán: hai bài toán của quy hoạch động (dynamic programming)
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "**Đánh giá chính sách** (policy evaluation): cho $\tC\pi$, tính $\tD{v_\pi}$."
  - "**Điều khiển** (control): tìm $\tC{\pi_*}$ có giá trị lớn nhất ở mọi trạng thái."
  - chồng lớp:
    - hình: `two-problems-deck.svg` (rộng 740 px)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Đây là dự đoán và điều khiển của Nhận xét 02.17, khi hàm động lực biết đủ. Bài 03 giải bài toán thứ nhất bằng một hệ $n$ ẩn, khoảng $\tfrac23n^3$ phép tính cho mỗi chính sách. Bài toán thứ hai được giải bằng cách liệt kê các chính sách tất định, giải từng hệ, rồi chứng nhận chính sách tốt nhất. Hình đọc từ trái sang phải. Bài toán thứ nhất có cách giải, nhưng chi phí tăng gấp nghìn khi số trạng thái gấp mười. Bài toán thứ hai có $\max$, nên không thành hệ tuyến tính, và chưa biết chính sách tối ưu có tồn tại không. Mũi tên chung là cách của bài này: thế bảng vào vế phải rồi lặp, dùng được cả khi có $\max$. Xe đua có bốn chính sách tất định; CartPole rời rạc hóa có $2^{324}$. **Nguồn:** ghi chú bài giảng Bài 04, §1 và §1.1. (≈ 155 âm tiết)
- **Lý do:** bước 1 của NT-RL-14 (dự đoán hay điều khiển, tác tử có $p$, cần ra $v_\pi$ hay $\pi_*$, giới hạn). **Mục tiêu:** khung. **Liên kết:** ← nội dung; → ví dụ xe đua.
- **Quyết định:** thêm (dàn ý A07). Lệch dàn ý: trang này đứng trước ví dụ xe đua (A06), để thứ tự bài toán → ví dụ của NT-RL-14 và `order_check.py` đúng (mục 7, lệch 1); câu hỏi CartPole của A07 tách thành `L04-1-08`. Vòng 2 deck (2026-12-24): cập nhật alt theo nhãn mới của hình hai bài toán.

#### `L04-1-06` Ví dụ: xe đua và phép nhìn trước một bước
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - hai cột:
    - chồng lớp:
      - hình: `racing-mdp-slide.svg` (rộng 580 px)
    - bảng:
      - | liệt kê $2^2$ hệ | $\mathrm M$ | $\mathrm N$ | $\tD v(\mathrm M)$ | $\tD v(\mathrm N)$ |
      - | $\tC{\pi_1}$ | nhanh | chậm | $\tfrac72$ | $\tfrac52$ |
      - | luôn chậm | chậm | chậm | $2$ | $2$ |
      - | luôn nhanh | nhanh | nhanh | $-\tfrac23$ | $-10$ |
      - | $\tC{\pi_2}$ | chậm | nhanh | $2$ | $-10$ |
    - "$\tD3=\tfrac12\cdot\tD{\tfrac72}+\tfrac12\cdot\tD{\tfrac52}$" (hiện dần)
  - hiển thị (hiện dần): $$\begin{aligned}\mathrm M:&\ \max\bigl\{\bigl[\tA1+\tB{\tfrac12}\cdot\tD{\tfrac72}\bigr]_{\mathrm{ch}},\ \boxed{\tA2+\tB{\tfrac12}\cdot\tD3}_{\,\mathrm{nh}:\,\tC{\pi_1}}\bigr\}=\max\bigl\{\tfrac{11}4,\tfrac72\bigr\}=\tD{\tfrac72}\\ \mathrm N:&\ \max\bigl\{\boxed{\tA1+\tB{\tfrac12}\cdot\tD3}_{\,\mathrm{ch}:\,\tC{\pi_1}},\ \bigl[\tA{-10}+\tB{\tfrac12}\cdot\tD0\bigr]_{\mathrm{nh}}\bigr\}=\max\bigl\{\tfrac52,-10\bigr\}=\tD{\tfrac52}\end{aligned}$$
  - "**Kết luận:** $\tD{v_{\pi_1}}$ là nghiệm phương trình tối ưu: $\tC{\pi_1}$ tối ưu (Bài 03)." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Đây là xe đua của Bài 02 và Bài 03. Từ Mát, chậm giữ xe ở Mát, thưởng 1; nhanh cho thưởng 2, sang Mát hay Nóng mỗi khả năng một nửa. Từ Nóng, chậm cho thưởng 1; nhanh làm xe quá nhiệt, thưởng $-10$. Mỗi chính sách tất định giữ một loại cạnh ở mỗi nút, nên có $2\cdot2=4$ chính sách. Bốn cặp giá trị là nghiệm của bốn hệ $2\times2$ ở Bài 03. So bốn chính sách tất định chưa đủ để kết luận tối ưu, vì còn các chính sách ngẫu nhiên; kết luận đến từ chứng nhận: $v_{\pi_1}$ thỏa phương trình tối ưu (Ví dụ 03.10, Định lý 03.17). Ô viền là hành động $\pi_1$ chọn; số 3 là $\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$. Chọn đều có $v=(\tfrac{24}{17};-\tfrac{84}{17})$, dùng ở bài tập. **Nguồn:** Klein và Abbeel, CS188; ghi chú bài giảng Bài 04, Ví dụ 04.1. (≈ 146 âm tiết)
- **Lý do:** bước 2 của NT-RL-14 (ví dụ chung, cách làm thô là mốc so sánh), TB24, TB25. **Mục tiêu:** 2, 4 (dựng ví dụ). **Liên kết:** ← bài toán; → ứng dụng.
- **Quyết định:** sửa `L04-A04` cũ (mô hình hai trạng thái của deck nguồn tr. 17–21 thay bằng xe đua, lệch P1 của dàn ý). Nguồn: ghi chú Ví dụ 04.1. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): gắn `racing-mdp-slide.svg` (γ = 1/2, cạnh π1); bảng "liệt kê $2^2$ hệ"; thêm dòng $3=\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$; chỉ số hộp "nh: π1", "ch: π1"; Kết luận nêu kết quả Bài 03 ("là nghiệm phương trình tối ưu"). Vòng 3 deck (2026-12-25): tô ô $\tfrac72$, $\tfrac52$ của hàng $\pi_1$ (bước so bảng).

#### `L04-1-07` Ứng dụng: MDP hữu hạn lập từ dữ liệu
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "Ba MDP hữu hạn lập từ dữ liệu; cả ba cần nghiệm phương trình Bellman."
  - chồng lớp:
    - hình: `applications-dp-deck.svg` (rộng 1000 px)
  - "Golabi và cộng sự (1982); Rust (1987); Simão và cộng sự (2009)."
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Golabi, Kulkarni và Way (1982): tình trạng xuống cấp của mặt đường ở bang Arizona là trạng thái, phương án bảo trì là hành động, mạng đường khoảng 7 400 dặm; chính sách lập bằng quy hoạch tuyến tính. Rust (1987): người quản lý chọn thay động cơ xe buýt hay chạy tiếp theo số dặm đã chạy; mô hình dùng để ước lượng chi phí từ các quyết định đã ghi, bằng thuật toán điểm bất động lồng. Simão và cộng sự (2009): hơn 6 000 tài xế của Schneider National, quá nhiều trạng thái để lưu bảng, nên dùng quy hoạch động xấp xỉ; ô tô vàng đánh dấu chỗ các thuật toán của bài không chạy nguyên dạng. Golabi và Simão tìm chính sách; ở Rust, bài toán điều khiển nằm trong phép ước lượng. **Nguồn:** ghi chú bài giảng Bài 04, §1.2. (≈ 146 âm tiết)
- **Lý do:** bước 3 của NT-RL-14 (ứng dụng có nguồn ở ghi chú diễn giả và trang tài liệu); `order_check.py` `ung-dung-nguon`. **Mục tiêu:** khung. **Liên kết:** ← xe đua; → câu hỏi về quy mô.
- **Quyết định:** thêm (dàn ý A08; deck cũ không có trang ứng dụng). Chỉ nêu điều ghi chú xác nhận (rủi ro 6). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): câu dẫn "cả ba cần nghiệm phương trình Bellman" thay "cả ba cần điều khiển" (cột Rust ước lượng tham số).

#### `L04-1-08` Câu hỏi: liệt kê trên CartPole rời rạc hóa (discretization)
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp:
    - "**Câu hỏi:** CartPole của Bài 03: $n=324$ ô, $m=2$ hành động mỗi ô. Liệt kê giải bao nhiêu hệ?"
  - "**Lời giải:** $m^n=2^{324}$ hệ, cỡ $3{,}4\cdot10^{97}$, vì mỗi ô chọn độc lập." (hiện dần)
  - "Một hệ $\tfrac23\cdot324^3\approx2{,}3\cdot10^7$ phép tính; tổng cỡ $10^{105}$." (hiện dần)
- **Số đếm:** xem mục 4; trần 40. Không câu nối: hộp câu hỏi nối thẳng từ bảng bốn chính sách của `L04-1-06` (TB22).
- **Ghi chú diễn giả:** Mỗi ô chọn độc lập một trong hai hành động, nên số chính sách tất định là tích $2\cdot2\cdots2=2^{324}$, không phải tổng $2\cdot324$. Một hệ 324 ẩn tốn khoảng $\tfrac23\cdot324^3$ phép tính bằng khử Gauss. Giải một hệ thì làm được; giải $2^{324}$ hệ thì không. Bài toán điều khiển cần một quy trình chỉ đi qua ít chính sách. CartPole rời rạc hóa là mô hình của bài thực hành, đã gặp ở Tình huống 03.2. **Nguồn:** ghi chú bài giảng Bài 04, §1.1. (≈ 85 âm tiết)
- **Lý do:** "Câu hỏi:" của mạch 1 (dàn ý A07; NT33 dạng kết quả cụ thể); câu nối ra của mạch. **Mục tiêu:** khung. **Liên kết:** ← ứng dụng; → vấn đề trung tâm.
- **Quyết định:** tách từ A07 của dàn ý (mục 7, lệch 1). Số $\tfrac23\cdot324^3\approx2{,}3\cdot10^7$ theo ghi chú §1.1 (dàn ý ghi $324^3\approx3{,}4\cdot10^7$). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): câu hỏi viết $n=324$, $m=2$; lời giải viết $m^n=2^{324}$.

#### `L04-1-09` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`.
- **Mặt trang:**
  - hộp:
    - "**Câu hỏi:** Biết hàm động lực $p$, phép lặp nào tính $\tD{v_\pi}$ và tìm $\tC{\pi_*}$?"
- **Số đếm:** xem mục 4; trần 40. `NOTECOPY` theo luật (NT11, NT28).
- **Ghi chú diễn giả (câu trả lời có điều kiện theo mạch, NT11):** mạch 2: lặp toán tử đánh giá từ mọi bảng hội tụ về $v_\pi$ khi $\gamma<1$, và phần dư cho ngưỡng dừng. Mạch 3: một bảng ghi đè theo một thứ tự quét có cùng giới hạn. Mạch 4: lặp chính sách với đánh giá chính xác và quy tắc phá hòa dừng sau hữu hạn vòng ở một chính sách tối ưu. Mạch 5: lặp giá trị hội tụ về $v_*$; lịch bất đồng bộ cần mọi trạng thái được cập nhật vô hạn lần. (≈ 120 âm tiết)
- **Lý do:** NT11, TB20 (sau ví dụ mở bài, như Bài 03). **Mục tiêu:** khung. **Liên kết:** ← câu hỏi CartPole; → mạch 2.
- **Quyết định:** sửa `L04-A03` cũ (câu hỏi trung tâm mới). Lệch dàn ý: dàn ý đặt A05 trước ví dụ; storyboard đặt cuối mạch theo TB20 (mục 7, lệch 3).

**Thời lượng mạch 1:** bìa 0,5; tiên quyết 1,5; mục tiêu 1; nội dung 1; bài toán 2; ví dụ 2; ứng dụng 1,5; câu hỏi 1,5; vấn đề 1 → 12 phút.

### Mạch 2. Đánh giá chính sách lặp

`#/2`, `data-mach="chinh"`, `data-bai-toan="1"`, 13 trang, 26 phút. Ghi chú `## 2.` Thuật toán chính `ĐÁNH-GIÁ-LẶP` (`data-thuat-toan="danh-gia-lap"`), vòng đủ.

**Dòng dẫn (cho người viết, không lên trang):** mạch viết $v_\pi$ thành điểm bất động của toán tử Bellman đánh giá, chứng minh toán tử co theo chuẩn cực đại, rồi dựng thuật toán lặp có ngưỡng dừng gắn với sai số cho phép.

**Câu chuyện.** Vế phải của phương trình Bellman biến một bảng thành bảng mới, và $v_\pi$ là bảng không đổi; trên $\pi_1$, $(\tfrac72;\tfrac52)$ thế vào vế phải cho lại chính nó. Hai bảng $(4;0)$ và $0$ qua $T_{\pi_1}$ còn cách nhau 1 thay vì 4: phần thưởng triệt tiêu trong hiệu, chỉ còn $\gamma$ nhân trung bình của chênh lệch cũ. Sai số chứa $v_\pi$ nên chưa đo được; phần dư đo được và chặn sai số, cho ngưỡng $\eta=(1-\gamma)\varepsilon$. Hai tính chất đó cho thuật toán: thế bảng 0 vào vế phải được $(2;1)$, rồi lặp, dừng khi phần dư dưới ngưỡng. `ĐÁNH-GIÁ-LẶP` dừng ở lượt 9 trên xe đua; sai số giảm theo $\gamma^k$, mỗi lượt tốn $O(n^2m)$, số lượt tăng như $1/(1-\gamma)$.

**Thứ tự trên deck:** `L04-2-00` → `L04-2-01` → … → `L04-2-12` (vòng 1: tính chất `2-01`–`2-04` trước ý tưởng `2-05`; hội tụ `2-09` sau cài đặt; mã đánh lại theo thứ tự, bảng mã cũ → mới ở mục 7, lệch 15).

#### `L04-2-00` Đánh giá chính sách lặp (điểm vào mạch 2)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-2"`.
- **Mặt trang:** `span.strand-number` "2."; h2 "Đánh giá chính sách lặp"; `p.strand-keys` "phương trình Bellman kỳ vọng như điểm bất động của toán tử · tính đơn điệu và tính co của toán tử đánh giá · chặn sai số theo phần dư Bellman · ngưỡng dừng theo sai số cho phép · số lượt quét theo hệ số chiết khấu".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: giá trị của một chính sách là điểm bất động của một ánh xạ co, nên lặp ánh xạ đó từ bảng nào cũng hội tụ, không cần giải hệ. Thừa hưởng: phương trình Bellman kỳ vọng và chuẩn cực đại của Bài 03. Đầu ra: thuật toán đánh giá lặp với ngưỡng dừng bảo đảm sai số, và chi phí mỗi lượt. (≈ 85 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← vấn đề trung tâm; → toán tử đánh giá.
- **Quyết định:** sửa `L04-B00` cũ (tên mạch mới, không dòng dẫn).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "toán tử Bellman đánh giá · ánh xạ co · phần dư Bellman · ngưỡng dừng · lượt quét đồng bộ".

#### `L04-2-01` Tính $v_\pi$ không giải hệ: $v_\pi$ là điểm bất động
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Toán tử Bellman đánh giá (Bellman expectation operator):"
  - hiển thị: $$(T_\pi\tD V)(s)=\sum_{a}\underbrace{\tC{\pi(a\mid s)}}_{(1)}\sum_{s',r}p(s',r\mid s,a)\bigl[\underbrace{\tA r}_{(2)}+\underbrace{\tB\gamma\,\tD{V(s')}}_{(3)}\bigr]$$
  - chú giải: "(1) xác suất chọn $a$ · (2) thưởng · (3) giá trị kế, chiết khấu"
  - hiển thị (`aligned`, hai dòng): $$\begin{aligned}&\tC{\pi_1(\mathrm{nh}\mid\mathrm M)}=\tC{\pi_1(\mathrm{ch}\mid\mathrm N)}=1;\qquad p(\mathrm M\mid s,\tC{\pi_1(s)})=p(\mathrm N\mid s,\tC{\pi_1(s)})=\tfrac12\\&\tD{v_{\pi_1}}=T_{\pi_1}\tD{v_{\pi_1}}:\quad \bigl(\tfrac72;\tfrac52\bigr)=\bigl(\tA2+\tB{\tfrac12}\cdot3;\ \tA1+\tB{\tfrac12}\cdot3\bigr),\quad 3=\underbrace{\tfrac12}_{p}\cdot\tfrac72+\underbrace{\tfrac12}_{p}\cdot\tfrac52\end{aligned}$$
  - "**Trực quan.** Bảng vào, bảng ra; $\tD{v_\pi}$ là điểm bất động (fixed point)."
- **Số đếm:** xem mục 4; trần 40. Không câu nối: trang mở mạch, tiêu đề nêu bài toán của mạch (TB30). Dòng thay số thứ hai là phương trình Bellman của Bài 03 kiểm trên $\pi_1$, nên trang không cần thêm dòng "Nhắc lại:".
- **Ghi chú diễn giả:** đây là vế phải của phương trình Bellman ở Bài 03, viết thành một phép biến bảng. Định nghĩa có giả thiết MDP hữu hạn, chính sách trên trạng thái, $0\le\gamma<1$, và $V(s')=0$ khi $s'$ kết thúc. Tổng trong cùng là kỳ vọng theo phản hồi $(s',r)$. Dạng gọn $T_\pi V=r_\pi+\gamma P_\pi V$. Dòng thứ hai kiểm trên xe đua: $\pi_1$ lái nhanh ở Mát, chậm ở Nóng; ở cả hai trạng thái, trạng thái kế là Mát hay Nóng với xác suất một nửa, nên phần còn lại là $\tfrac12\cdot3$. Bảng $v_{\pi_1}$ không đổi qua $T_{\pi_1}$; một bảng khác thì đổi. Điểm bất động là nghiệm của hệ ở Bài 03, nhưng có thể tìm mà không khử ẩn. Nguồn: ghi chú Định nghĩa 04.1, đẳng thức (2.2). (≈ 160 âm tiết)
- **Lý do:** bước 4 của NT-RL-14 (tính chất của bài toán dùng để chọn cách giải); NT31 (công thức trung tâm của mạch, ba số hạng có nhãn, dòng thay số). Dòng kiểm trên $\pi_1$ theo vòng 1, mạch 2 góp ý P2. **Mục tiêu:** 1, 2. **Liên kết:** ← tiêu đề mạch; → khoảng cách giữa hai bảng sau một lần áp dụng.
- **Quyết định:** sửa `L04-B03`, `L04-B04` cũ (gộp phương trình Bellman kỳ vọng và toán tử thành một trang điểm bất động).

#### `L04-2-02` Tính đơn điệu và tính co của $T_\pi$
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - câu nối: "Để biết bảng ra gần $\tD{v_\pi}$ hơn, đo $\lVert U-V\rVert_\infty=\max_s\lvert U(s)-V(s)\rvert$:"
  - "**Mệnh đề.** MDP hữu hạn, mọi $\tC\pi$ trên trạng thái:"
  - hiển thị: $$\text{(a)}\ \ U\le V\ \Rightarrow\ T_\pi U\le T_\pi V\quad(\tB\gamma\ge0);\qquad \text{(b)}\ \ \lVert T_\pi U-T_\pi V\rVert_\infty\le\tB\gamma\,\lVert U-V\rVert_\infty\quad(0\le\tB\gamma<1)$$
  - "(a): tính đơn điệu (monotonicity); (b): ánh xạ co (contraction mapping)."
  - hình: `contraction-pair-deck.svg` (rộng 800 px, dưới mệnh đề, cao khoảng 420 px; $U=(4;0)$, $V=0$; vạch $\gamma\lVert U-V\rVert=2$; dưới hai nhóm cột ghi "$T_{\pi_1}U=(3;2)$" và "$T_{\pi_1}0=(2;1)$"; hai mũi tên từ cặp cột "4 ở Mát, 0 ở Nóng", một tới cột "1" ở Mát, một tới cột "1" ở Nóng, cùng nhãn "trung bình, nhân $\gamma$"; không lớp; mục "Hình cần vẽ")
- **Số đếm:** xem mục 4; trần 30 (có hình). Bốn nhãn mới của hình ≤ 5 âm tiết, không tính.
- **Ghi chú diễn giả:** ánh xạ co với hệ số $\beta<1$ là ánh xạ làm khoảng cách giữa hai bảng bất kỳ nhỏ đi ít nhất $\beta$ lần (Định nghĩa 04.2). Trên hình, $U=(4;0)$ và $V=(0;0)$ cách nhau 4; sau $T_{\pi_1}$ được $(3;2)$ và $(2;1)$, cách nhau 1, dưới vạch $\tfrac12\cdot4=2$. Bảng $T_{\pi_1}0=(2;1)$ dùng lại ở trang phần dư. Với $U=(2;2)$, tức $V$ cộng hằng số, khoảng cách sau đúng bằng $\gamma$ lần khoảng cách trước: hệ số $\gamma$ không giảm được. Tính đơn điệu (a) dùng khi so giá trị của hai chính sách ở mạch lặp chính sách. (≈ 130 âm tiết)
- **Lý do:** bước 4 (tính chất chính của bài toán 1, TB27). **Mục tiêu:** 1. **Liên kết:** ← điểm bất động; → ý tưởng chứng minh.
- **Quyết định:** gộp B03 và B04 của dàn ý (chuẩn cực đại đã có ở Bài 03, ánh xạ co phát biểu bằng chính câu (b)); sửa `L04-B06` cũ (mục 7, lệch 4). Vòng 1: đứng ngay sau điểm bất động (thứ tự mới của mạch 2, mục 7, lệch 15).

#### `L04-2-03` Ý tưởng chứng minh: tính co của $T_\pi$
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị: $$\begin{aligned}&T_\pi U-T_\pi V=\tB\gamma P_\pi(U-V)&&\text{(1)}\\&P_\pi\ge0\ \Rightarrow\ \bigl(U\le V\Rightarrow T_\pi U\le T_\pi V\bigr)&&\text{(2)}\\&\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty\ \Rightarrow\ \lVert T_\pi U-T_\pi V\rVert_\infty\le\tB\gamma\lVert U-V\rVert_\infty&&\text{(3)}\end{aligned}$$
  - danh sách đánh số:
    - "$T_\pi V=\tA{r_\pi}+\tB\gamma P_\pi V$: thưởng triệt tiêu; $\tA{r_{\pi_1}}=(2;1)$."
    - "Ma trận chuyển $P_\pi$ không âm."
    - "Tổng mỗi hàng không quá 1."
  - "**Trực quan.** $U=(4;0)$, $V=0$, mọi phần tử của $P_{\pi_1}$ là ½: ô mới lệch $\tB\gamma$ lần trung bình độ lệch cũ." (hiện dần)
  - hiển thị (hiện dần): $$T_{\pi_1}U-T_{\pi_1}V=(3;2)-(2;1)=\tB{\tfrac12}\bigl(\tfrac12\cdot4+\tfrac12\cdot0\bigr)(1;1)\ \le\ \tB{\tfrac12}\cdot4\,(1;1)$$
- **Số đếm:** xem mục 4; trần 50 (trang ý tưởng chứng minh, NT-RL-15(b); chốt G1 rủi ro 13). Lint áp 40: báo vượt ở trang này là báo sai theo chốt. Ba mục `ol` viết thường, không nhãn đậm (vòng 1: "Lộ trình.", "Đơn điệu.", "Co." không có trong danh sách nhãn).
- **Ghi chú diễn giả:** Ba mục trùng ba đoạn chứng minh Mệnh đề 04.3 của ghi chú. Dòng (1): $r_\pi$ không phụ thuộc bảng, nên mất khi lấy hiệu. Dòng (2): nhân ma trận không âm với một vector không dương cho một vector không dương. Dòng (3): thành phần $i$ của $P_\pi x$ là trung bình có trọng số của các $x_j$, trọng số không âm, tổng không quá 1, nên không vượt quá $\lVert x\rVert_\infty$. Dòng "Trực quan." dùng cặp bảng của trang trước: hiệu $U-V=(4;0)$; ở cả Mát và Nóng, $\pi_1$ đưa xe sang Mát hay Nóng mỗi khả năng một nửa, nên chênh lệch mới là $\tfrac12$ nhân trung bình của 4 và 0. Hàng có xác suất kết thúc có tổng nhỏ hơn 1, như hàng Nóng dưới luôn nhanh. **Nguồn:** ghi chú bài giảng Bài 04, Mệnh đề 04.3 và chứng minh. (≈ 142 âm tiết)
- **Lý do:** NT6, TB28 Đ8 (mục trùng chứng minh của ghi chú), Đ9 (ý tự giải thích cho bước co thành dòng "Trực quan." trên chính cặp bảng của mệnh đề; NT33: mạch chỉ có một "Câu hỏi:", ở `L04-2-11`). **Mục tiêu:** 1. **Liên kết:** ← mệnh đề; → phần dư chặn sai số.
- **Quyết định:** thêm (deck cũ chỉ phát biểu). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): viết $(1;1)$ thay $\mathbf 1$ ở dòng thay số.

#### `L04-2-04` Tính đúng: phần dư chặn sai số
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Hệ quả.** Phần dư Bellman (Bellman residual) chỉ cần bảng:"
  - hiển thị: $$\begin{aligned}&0\le\tB\gamma\lt 1:\ \ \Delta_\pi(\tD V)=\lVert T_\pi\tD V-\tD V\rVert_\infty,\quad \lVert\tD V-\tD{v_\pi}\rVert_\infty\le\underbrace{\Delta_\pi(\tD V)}_{(1)}\Big/\underbrace{(1-\tB\gamma)}_{(2)}\\&\lVert\tD V-\tD{v_\pi}\rVert_\infty\le\Delta_\pi(\tD V)+\lVert T_\pi\tD V-T_\pi\tD{v_\pi}\rVert_\infty\le\Delta_\pi(\tD V)+\tB\gamma\lVert\tD V-\tD{v_\pi}\rVert_\infty\end{aligned}$$
  - "(1) đo được · (2) $\tB\gamma=\tfrac12$: nhân 2"
  - hai cột:
    - chồng lớp:
      - hình: `residual-line-slide.svg` (rộng 655 px)
    - "**Ý tưởng chứng minh.** Chèn $T_\pi\tD V$; $T_\pi\tD{v_\pi}=\tD{v_\pi}$, tính co; chuyển vế." (hiện dần)
    - "**Kết luận:** phần dư $\le(1-\tB\gamma)\varepsilon$ thì sai số $\le\varepsilon$." (hiện dần)
- **Số đếm:** xem mục 4; trần 50 (tiêu đề "Tính đúng: …", chốt G1 rủi ro 13). Sai số thật $\tfrac72$ nằm trong dòng thay số, không cần chữ trong `\text{}`.
- **Ghi chú diễn giả:** Sai số $\lVert V-v_\pi\rVert$ chứa $v_\pi$, đại lượng cần tính, nên không dùng để dừng. Phần dư là mức thay đổi của bảng sau một lần áp dụng $T_\pi$, tính được. Dòng hai là bất đẳng thức tam giác cộng tính co; chuyển $\gamma\lVert V-v_\pi\rVert$ sang vế trái được chặn (Hệ quả 04.7). Bảng $(2;1)$ là $T_{\pi_1}0$ của hình tính co. Khi $V-v_\pi$ là hằng và chính sách không bao giờ kết thúc, chặn đạt dấu bằng. Với $\gamma=0{,}9$, chặn gấp mười phần dư. **Nguồn:** ghi chú bài giảng Bài 04, Hệ quả 04.7. (≈ 92 âm tiết)
- **Lý do:** bước 4 (tính chất cho điều kiện dừng; chỉ cần tính co và $v_\pi=T_\pi v_\pi$); NT31, NT32 (công thức trung tâm thứ hai của mạch, chú giải nói tác dụng của mẫu số); toàn bài E23 (dòng lý do, tiêu đề "Tính đúng"). **Mục tiêu:** 2, 5. **Liên kết:** ← tính co; → ý tưởng thuật toán.
- **Quyết định:** gộp `L04-B05`, `L04-B06b` cũ (định nghĩa phần dư nằm trong dòng hiển thị, một phần tử mới). Vòng 1: đứng trước ý tưởng (thứ tự mới, mục 7, lệch 15). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): gắn `residual-line-slide.svg` (thay dòng số thứ ba của hiển thị); khối chứng minh và Kết luận đặt cạnh hình.

#### `L04-2-05` Ý tưởng: lặp vế phải từ bảng 0
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="danh-gia-lap"`.
- **Mặt trang:**
  - "Không giải hệ: thế $\tD{V_0}=0$ vào vế phải của $\tC{\pi_1}$."
  - chồng lớp:
    - hình: `one-step-backup-base.svg` (rộng 840 px)
    - hình: `one-step-backup-l1.svg` (rộng 840 px) (hiện dần)
  - hiển thị: $$\tD{V_1}=(2;1),\qquad \tD{V_2}(\mathrm M)=\tA2+\tB{\tfrac12}\bigl(\tfrac12\cdot2+\tfrac12\cdot1\bigr)=\tfrac{11}4$$
  - "**Lượt quét** (sweep) đồng bộ $\tD{V_{k+1}}=T_\pi\tD{V_k}$: mọi ô đọc cùng bảng cũ."
  - "Sai số $\tfrac72\to\tfrac32\to\tfrac34$: tính co." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Hai trang trước cho hai điều: lặp $T_\pi$ kéo bảng về $v_\pi$, và phần dư cho biết khi nào dừng. $\pi_1$ lái nhanh ở Mát, chậm ở Nóng, nên xác suất chọn bằng 1 cho hành động đó. Lượt 1: ở Mát, nhanh cho thưởng 2 và hai lá có $V_0=0$, nên $V_1(\mathrm M)=2$; ở Nóng, chậm cho thưởng 1, nên $V_1(\mathrm N)=1$. Lượt 2 đọc $V_1$: cả hai trạng thái có trung bình trạng thái kế $\tfrac32$, nên $V_2=(\tfrac{11}4;\tfrac74)$. Sai số tới $v_{\pi_1}$ là $\tfrac72$, $\tfrac32$, $\tfrac34$. **Nguồn:** ghi chú bài giảng Bài 04, Ví dụ 04.2. (≈ 96 âm tiết)
- **Lý do:** bước 5 của NT-RL-14 (tính chất được khai thác: lặp tới điểm bất động, dừng theo phần dư; một cập nhật tính tay trên ví dụ chung). **Mục tiêu:** 2. **Liên kết:** ← phần dư; → listing.
- **Quyết định:** sửa `L04-B02` cũ (hai lượt quét trên xe đua thay mô hình hai trạng thái). Nguồn: ghi chú Ví dụ 04.2. Vòng 1: chuyển xuống sau các tính chất (mục 7, lệch 15). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): cập nhật alt hai lớp hình một bước (bỏ nhãn Δ).

#### `L04-2-06` Thuật toán: ĐÁNH-GIÁ-LẶP
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="danh-gia-lap"`, `data-vai="chinh"`, `class="listing"`.
- **Mặt trang:**
  - "Tính bảng sai số $\le\varepsilon$."
  - hai cột listing:
    - listing:
      ```
      ĐÁNH-GIÁ-LẶP(p, π, γ, η, K)
      →V ← 0 ∈ ℝⁿ;  k ← 0
      →lặp:
      →→W ← QUÉT-ĐỒNG-BỘ(p, π, γ, V)
      →→→▷ lặp Tπ: bảng co về vπ
      →→Δ ← ‖W − V‖∞  ▷ đo phần dư
      →→nếu Δ ≤ η: trả (V, Δ, k), "đạt ngưỡng"
      →→→▷ Δ ≤ η: sai số ≤ ε
      →→nếu k = K: trả (V, Δ, k),  ▷ bảo đảm dừng
      →→→"hết ngân sách, chưa đạt ngưỡng"
      →→V ← W;  k ← k + 1  ▷ nhận bảng
      ```
    - "**Đầu vào:** hàm động lực, chính sách, $\tB\gamma$, ngưỡng (threshold) $\eta=(1-\tB\gamma)\varepsilon$, ngân sách (budget) $K$."
    - "**Đầu ra:** bảng, phần dư, số lượt, nhãn dừng."
    - listing:
      ```
      QUÉT-ĐỒNG-BỘ(p, π, γ, V)
      →với mỗi s ∈ 𝒮:  ▷ V cố định cả lượt
      →→W(s) ← Σa π(a | s) Σ p(s′, r | s, a)·[r + γ·V(s′)]
      →→▷ V(s′) = 0 khi s′ kết thúc
      →trả W
      ```
- **Số đếm:** xem mục 4; trần 40 (chữ trong `pre` không tính).
- **Ghi chú diễn giả:** Thân chính có bốn việc: quét, đo phần dư, kiểm dừng, nhận bảng; tên trùng Thuật toán 04.8 của ghi chú. Dòng quét là một lần áp dụng $T_\pi$, nên bảng co về $v_\pi$; dòng kiểm dừng dùng chặn phần dư, nên nhãn "đạt ngưỡng" cho sai số không quá $\varepsilon$. Bảng trả về là $V$, bảng đã đo phần dư. Với nhãn "hết ngân sách", chặn $\Delta/(1-\gamma)$ vẫn đúng nhưng lớn hơn $\varepsilon$; dòng ngân sách bảo đảm thuật toán dừng. Hàm con giữ $V$ cố định cả lượt và ghi vào bảng thứ hai $W$. **Nguồn:** ghi chú bài giảng Bài 04, Thuật toán 04.8. (≈ 107 âm tiết)
- **Lý do:** bước 6 (TB31: câu bài toán, đầu vào, đầu ra, hàm con có tên); chú thích nối dòng với tính chất (vòng 1, mạch 2 góp ý P6). **Mục tiêu:** 2. **Liên kết:** ← ý tưởng; → chạy tay.
- **Quyết định:** sửa `L04-B05b` cũ (tách hàm con, thêm ngân sách và nhãn dừng). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-2-07` Chạy tay: ĐÁNH-GIÁ-LẶP trên $\pi_1$
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="danh-gia-lap"`.
- **Mặt trang:**
  - hiển thị: $$\tB\gamma=\tfrac12,\qquad \tD{v_{\pi_1}}=(\tfrac72;\tfrac52);\qquad \varepsilon=0{,}01\ \Rightarrow\ \eta=(1-\tB\gamma)\varepsilon=0{,}005$$
  - bảng:
    - | $k$ | $\tD V$ | quét: $\tD W$ | đo phần dư: $\Delta$ | chặn: $2\Delta$ | kiểm dừng |
    - | $0$ | $(0;0)$ | $(2;1)$ | $2$ | $4$ | tiếp |
    - | $1$ | $(2;1)$ | $(\tfrac{11}4;\tfrac74)$ | $\tfrac34$ | $\tfrac32$ | tiếp | (hiện dần)
    - | $2$ | $(\tfrac{11}4;\tfrac74)$ | $(\tfrac{25}8;\tfrac{17}8)$ | $\tfrac38$ | $\tfrac34$ | tiếp | (hiện dần)
    - | $3$ | $(\tfrac{25}8;\tfrac{17}8)$ | $(\tfrac{53}{16};\tfrac{37}{16})$ | $\tfrac3{16}$ | $\tfrac38$ | tiếp | (hiện dần)
    - | $4$–$7$ | ⋮ | ⋮ | giảm nửa | giảm nửa | tiếp | (hiện dần)
    - | $8$ | $(3{,}488;\,2{,}488)$ | $(3{,}494;\,2{,}494)$ | $\tfrac3{512}\approx0{,}0059$ | $\tfrac3{256}$ | tiếp | (hiện dần)
    - | $9$ | $(3{,}494;\,2{,}494)$ | $(3{,}497;\,2{,}497)$ | $\tfrac3{1024}\approx0{,}0029$ | $\tfrac3{512}$ | đạt ngưỡng | (hiện dần)
  - "Cột $\tD V$ tăng từ $\tD{V_1}\ge\tD{V_0}$ (đơn điệu (a)), dưới $\tD{v_{\pi_1}}$; $\lVert\tD{V_9}-\tD{v_{\pi_1}}\rVert_\infty=\tfrac3{512}$." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Mỗi hàng là một lần qua thân vòng lặp. Hàng đầu: quét cho $W=(2;1)$, phần dư 2, lớn hơn $\eta$, nên nhận bảng. Cột chặn là $\Delta/(1-\gamma)=2\Delta$, chặn sai số của bảng $V$ cùng hàng. Từ $k=1$, $W-V$ có hai thành phần bằng nhau, phần dư giảm một nửa mỗi hàng, $\Delta=\tfrac3{2^{k+1}}$, và chặn bằng đúng sai số thật. Lần đầu $\Delta\le0{,}005$ là $k=9$; thuật toán trả $V_9$ với nhãn "đạt ngưỡng". Sai số thật của $V_8$ là $\tfrac3{256}\approx0{,}0117$, trên $0{,}01$, nên ngưỡng không làm chạy thừa lượt nào. **Nguồn:** ghi chú bài giảng Bài 04, Ví dụ 04.4. (≈ 99 âm tiết)
- **Lý do:** bước 6 (chạy tay ngay sau listing, mỗi lượt bấm một hàm con, fragment chỉ thêm; NT23 ví dụ duy nhất của mạch); hàng "⋮" và cột chặn theo vòng 1 (toàn bài, mạch 2 P7). **Mục tiêu:** 2. **Liên kết:** ← listing; → cài đặt.
- **Quyết định:** thêm (deck cũ chạy trên mô hình hai trạng thái, `L04-B02`). Nguồn: ghi chú Ví dụ 04.4. Vòng 2 deck (2026-12-24): dòng cuối nối tính đơn điệu (a): cột $V$ tăng, dưới $v_{\pi_1}$. Vòng 3 deck (2026-12-25): bỏ nhãn "Nhắc lại:"; dòng cuối nói rõ cột tăng từ $V_1\ge V_0$ (đơn điệu (a)).

#### `L04-2-08` Cài đặt: ĐÁNH-GIÁ-LẶP
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-thuat-toan="danh-gia-lap"`.
- **Mặt trang:**
  - "Quá nhiệt: một ô cố định bằng 0."
  - "Trả $\tD V$, bảng mà chặn phần dư áp dụng."
  - "Ngưỡng cỡ làm tròn: có thể không đạt; ngân sách bảo đảm dừng."
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** notebook lưu hàm động lực thành hai mảng: `P[a, s, s2]` cỡ $(\lvert\mathcal A\rvert,n,n+1)$, cột cuối cho trạng thái kết thúc, và `R[a, s]` cỡ $(\lvert\mathcal A\rvert,n)$; giá trị thêm số 0 ở cột cuối trước khi nhân. Hàm `policy_evaluation` trả `V`, không trả `W`, như giả mã. Trên xe đua, ngay cả $\eta=10^{-15}$ vẫn đạt ngưỡng ở $k=51$; khi ngưỡng ở cỡ sai số làm tròn của số thực, phần dư có thể dao động quanh ngưỡng mà không xuống dưới, và $K$ bảo đảm thuật toán dừng. Mã đầy đủ ở ghi chú §2.3. (≈ 130 âm tiết)
- **Lý do:** bước 7 (điểm cài đặt, không mã trên trang); ba dòng nói rõ cột nào và vì sao cần ngân sách (vòng 1, mạch 2 P8). **Mục tiêu:** 2. **Liên kết:** ← chạy tay; → hội tụ.
- **Quyết định:** thêm.

#### `L04-2-09` Hội tụ: ĐÁNH-GIÁ-LẶP
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="danh-gia-lap"`.
- **Mặt trang:**
  - hai cột:
    - "**Hệ quả.** MDP hữu hạn, $\tB\gamma\lt 1$, mọi bảng đầu:"
    - hiển thị: $$\lVert\tD{V_k}-\tD{v_\pi}\rVert_\infty\le\tB\gamma^k\,\lVert\tD{V_0}-\tD{v_\pi}\rVert_\infty$$
    - "**Ý tưởng chứng minh.** $\tD{v_\pi}$ đứng yên; mỗi lượt co."
    - "**Lưu ý:** $\tB\gamma=1$, luôn chậm: không có điểm bất động." (hiện dần)
    - hiển thị (hiện dần): $$(T_{\pi_{\mathrm{ch}}}\tD V)(\mathrm M)=\tA1+\tD V(\mathrm M)$$
    - chồng lớp:
      - hình: `error-halving-deck.svg` (rộng 655 px)
- **Số đếm:** xem mục 4; trần 40 (trang "Hội tụ: …" có hình; chốt G1 rủi ro 13).
- **Ghi chú diễn giả:** Chứng minh một dòng: $V_k-v_\pi=T_\pi V_{k-1}-T_\pi v_\pi$, nên mỗi lượt nhân khoảng cách với không quá $\gamma$. Đó là định lý điểm bất động Banach trên $\mathbb R^n$ với $F=T_\pi$, $\beta=\gamma$: ánh xạ co có đúng một điểm bất động, và dãy lặp từ mọi điểm đầu hội tụ về nó với tốc độ $\beta^k$. Trên hình, sai số thật $\tfrac72,\tfrac32,\tfrac34,\tfrac38$ nằm dưới đường chặn. Dòng "Lưu ý": phương trình tại Mát thành $V(\mathrm M)=1+V(\mathrm M)$, vô nghiệm; đó là hệ suy biến của Ví dụ 03.5. **Nguồn:** ghi chú bài giảng Bài 04, Định lý 04.4, Hệ quả 04.5. (≈ 95 âm tiết)
- **Lý do:** bước 8 (hội tụ của thuật toán, đặt sau cài đặt để hình dùng đúng số của vết chạy); phản ví dụ cho giả thiết quyết định (TB27); dòng ý tưởng chứng minh theo toàn bài E22. **Mục tiêu:** 1, 5. **Liên kết:** ← cài đặt; → chi phí.
- **Quyết định:** sửa `L04-B06c` cũ (thêm hình sai số và phản ví dụ $\gamma=1$). Phản ví dụ theo ghi chú: phương trình tại Mát, không viết $TV=V+(1;1)$ cho mọi $V$ (số liệu B06). Vòng 1: chuyển từ sau ý tưởng chứng minh xuống sau cài đặt, đổi tiêu đề (mục 7, lệch 15). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): Lưu ý ghi "luôn chậm" (độ chính xác v2); rút "mỗi lượt co"; alt hình theo nhãn mới.

#### `L04-2-10` Chi phí: ĐÁNH-GIÁ-LẶP
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="danh-gia-lap"`.
- **Mặt trang:**
  - hai cột:
    - bảng:
      - | Mỗi lượt | $O(n^2m)$, $m$ hành động; hệ: $\tfrac23n^3$ |
      - | Phần dư | (b): $\Delta(\tD{V_k})\le\tB\gamma^k\Delta(\tD{V_0})$ |
      - | Số lượt | $k\ge\log\dfrac{\Delta(\tD{V_0})}{\eta}\Big/\log\dfrac1{\tB\gamma}$ |
      - | Xe đua | $\log400/\log2\approx8{,}6$: $k=9$ |
      - | Phương sai | 0; chệch $\le\varepsilon$ |
    - "Rẻ hơn giải hệ khi dưới $\tfrac{2n}{3m}$ lượt: xe đua $\tfrac23\lt 9$, giải hệ rẻ hơn." (hiện dần)
    - chồng lớp:
      - hình: `sweeps-vs-gamma-deck.svg` (rộng 655 px)
- **Số đếm:** xem mục 4; trần 30 (có hình; tiêu đề "Chi phí: …" không thuộc nhóm trần riêng).
- **Ghi chú diễn giả:** Một lượt duyệt mọi bộ $(s,a,s')$, tức $O(n^2m)$ với mô hình đặc. Phần dư là khoảng cách giữa hai bảng liên tiếp và $T_\pi$ co, nên phần dư giảm ít nhất $\gamma$ lần mỗi lượt; lấy log hai vế của $\gamma^k\Delta(V_0)\le\eta$ được chặn số lượt. Với $\gamma=\tfrac12$, $\Delta(V_0)=2$, $\eta=0{,}005$: chặn $8{,}64$, đủ 9 lượt, đúng số lượt thật. Với $\gamma=0{,}9$ và $\eta=10^{-3}$: chặn 73 lượt, thuật toán dừng ở 70. Một lượt tốn khoảng $n^2m$ phép tính, giải hệ $\tfrac23n^3$, nên phép lặp rẻ hơn khi số lượt dưới $\tfrac{2n}{3m}$. CartPole rời rạc hóa có $n=324$, $m=2$: ngưỡng 108 lượt; với $\gamma=0{,}99$, đánh giá chính sách theo dấu góc cần 218 lượt, nên ở cỡ này giải hệ còn rẻ hơn; ngưỡng tăng theo $n$, số lượt thì không. Xe đua có $n=m=2$: ngưỡng $\tfrac23$ lượt, cần 9 lượt, nên giải hệ rẻ hơn. Mô hình đã biết, không lấy mẫu: không có phương sai. **Nguồn:** ghi chú bài giảng Bài 04, §2.6, Ví dụ 04.5. (≈ 166 âm tiết)
- **Lý do:** bước 8 (chi phí mỗi lượt, số lượt có dòng sinh ra chặn và dòng thay số, trường hợp xấu nhất; toàn bài E20, mạch 2 P3). **Mục tiêu:** 5. **Liên kết:** ← hội tụ; → câu hỏi.
- **Quyết định:** sửa `L04-F01` cũ (chi phí một lượt chuyển từ mạch cuối về đây). Số theo ghi chú Ví dụ 04.5: 9 và 70 là số đo, 9 và 73 là chặn (số liệu B11). Vòng 1: đổi tiêu đề; dòng "Bảo đảm" bỏ vì đã nằm ở dòng kiểm dừng của listing và ở trang phần dư. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): định nghĩa $m$; thay số $\tfrac{2n}{3m}$ (CartPole 108, xe đua $\tfrac23$); hàng "Xe đua" mang dòng thay số; hàng Phương sai thêm "chệch $\le\varepsilon$". Vòng 3 deck (2026-12-25): hàng Xe đua "$k=9$"; fragment "xe đua $\tfrac23<9$, giải hệ rẻ hơn"; ghi chú thêm phép so.

#### `L04-2-11` Câu hỏi: phần dư và sai số
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="danh-gia-lap"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** $\tB\gamma=0{,}9$, một lượt đổi bảng không quá 0,03. Sai số của bảng trước lượt tối đa bao nhiêu?"
  - `ol type="A"`:
    - "0,03"
    - "0,033"
    - "0,3"
    - "3"
  - "**Lời giải:** C: $0{,}03/(1-\tB\gamma)=0{,}3$." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** câu hỏi của ghi chú §2.2. Phương án A coi phần dư là sai số. B là chặn đúng nhưng cho bảng sau lượt, $\gamma\Delta/(1-\gamma)$. D lấy $1-\gamma$ bằng $0{,}01$. Phần dư nhỏ chưa nói sai số nhỏ: với $\gamma=0{,}9$, chặn gấp mười lần phần dư. Trên xe đua với $\gamma=0{,}9$, phần dư lần đầu dưới $10^{-3}$ ở lượt 70, nhưng sai số thật khi đó là $0{,}0094$, gấp $9{,}4$ lần. (≈ 100 âm tiết)
- **Lý do:** "Câu hỏi:" của mạch sau ý chính cuối (NT33: mỗi phương án sai một hiểu nhầm, bảng 1.9). **Mục tiêu:** 2, 5. **Liên kết:** ← chi phí; → bài tập.
- **Quyết định:** thêm (dàn ý B12).

#### `L04-2-12` Bài tập: ba lượt đánh giá lặp cho chọn đều
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="danh-gia-lap"`.
- **Mặt trang:**
  - "Xe đua, $\tB\gamma=\tfrac12$, chọn đều, bắt đầu từ bảng 0."
  - `ol type="a"`:
    - "Viết $T_{\pi_{\mathrm{deu}}}\tD V$ thành hàm bậc nhất của $\tD V$."
    - "Tính ba lượt quét đồng bộ, các phần dư và các chặn sai số."
    - "So các chặn với sai số thật; $\tD{v_{\pi_{\mathrm{deu}}}}=(\tfrac{24}{17};-\tfrac{84}{17})$."
  - "Bài tập 04.1, ghi chú bài giảng."
- **Số đếm:** xem mục 4; trần 60 (trang "Bài tập: …" không có lời giải).
- **Ghi chú diễn giả:** bài kiểm việc viết toán tử cho một chính sách ngẫu nhiên và dùng chặn phần dư. Gợi ý: ở mỗi trạng thái lấy trung bình hai hành động với trọng số $\tfrac12$; nhanh ở Nóng cho $-10$ và kết thúc. Kết quả để đối chiếu: các chặn lớn hơn sai số thật nhưng không bằng, vì sai số ở Mát và ở Nóng khác nhau. Lời giải ở ghi chú. Bài 04.7, 04.8, 04.10 của tệp bài tập cũng thuộc mạch này. (≈ 90 âm tiết)
- **Lý do:** bước 10 (trang "Bài tập: …" cuối mạch; NT-RL-10). **Mục tiêu:** 2. **Liên kết:** ← câu hỏi; → mạch 3.
- **Quyết định:** sửa `L04-B08`, `L04-B08b` cũ (bài mới 04.1; lời giải không lên trang).

**Thời lượng mạch 2:** tiêu đề 0,5; điểm bất động 2,5; tính co 2,5; ý tưởng chứng minh 2,5; phần dư 2,5; ý tưởng 2; listing 2,5; chạy tay 3; cài đặt 1,5; hội tụ 2,5; chi phí 2; câu hỏi 1,5; bài tập 0,5 → 26 phút.

### Mạch 3. Cập nhật tại chỗ và thứ tự quét

`#/3`, `data-mach="cai-tien"`, `data-bai-toan="1"`, 8 trang, 13 phút. Ghi chú `## 3.` Cải tiến của bài toán 1, vòng rút gọn (`data-thuat-toan="danh-gia-tai-cho"`).

**Dòng dẫn (cho người viết, không lên trang):** mạch thay hai bảng bằng một bảng ghi đè, chứng minh lượt quét tại chỗ vẫn co với cùng hệ số và cùng điểm bất động, và cho thấy thứ tự quét chỉ đổi tốc độ.

**Câu chuyện.** Lượt đồng bộ giữ hai bảng, và ở lượt đầu Nóng tính từ $V_0(\mathrm M)=0$ dù $V_1(\mathrm M)=2$ đã có. Đọc ngay giá trị mới cho $V(\mathrm N)=\tfrac32$ thay cho 1, gần $\tfrac52$ hơn. Chỉ hàm quét của giả mã đổi: ghi đè từng trạng thái theo một thứ tự cố định. Sau hai lượt, sai số là $\tfrac58$ thay cho $\tfrac34$; một lượt tại chỗ là một ánh xạ co khác với cùng hệ số $\gamma$ và cùng điểm bất động $v_\pi$, nên ngưỡng dừng giữ nguyên. Trên dãy năm ô, quét ngược hướng chuyển xong trong một lượt, quét xuôi cần bốn.

**Thứ tự trên deck:** `L04-3-00` → … → `L04-3-07`.

#### `L04-3-00` Cập nhật tại chỗ và thứ tự quét (điểm vào mạch 3)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-3"`.
- **Mặt trang:** `span.strand-number` "3."; h2 "Cập nhật tại chỗ và thứ tự quét"; `p.strand-keys` "lượt quét tại chỗ dùng ngay giá trị vừa tính · điểm bất động chung với lượt quét đồng bộ · hệ số co như lượt quét đồng bộ · tốc độ hội tụ theo thứ tự quét · quét ngược hướng chuyển".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: ghi đè ngay vào một bảng vẫn hội tụ về cùng giá trị với cùng hệ số co, và thường nhanh hơn. Thừa hưởng: thuật toán đánh giá lặp, tính co của toán tử đánh giá, chặn phần dư. Đầu ra: thuật toán đánh giá tại chỗ và tác động của thứ tự quét. (≈ 75 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← bài tập mạch 2; → giới hạn của lượt đồng bộ.
- **Quyết định:** thêm (deck cũ đặt cập nhật tại chỗ ở `L04-F02`, trong mạch lịch cập nhật).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "cập nhật tại chỗ · thứ tự quét · cùng điểm bất động · cùng hệ số co · quét ngược hướng chuyển".

#### `L04-3-01` Ý tưởng: dùng ngay giá trị vừa tính
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="danh-gia-tai-cho"`.
- **Mặt trang:**
  - "Đồng bộ, 9 lượt: Nóng vẫn đọc 0 dù Mát đã có 2."
  - chồng lớp:
    - hình: `two-arrays-vs-one-base.svg` (rộng 820 px)
    - hình: `two-arrays-vs-one-l1.svg` (rộng 820 px) (hiện dần)
  - "**Cập nhật tại chỗ** (in-place update): ghi đè một bảng theo một thứ tự quét." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình). Phép tính $V(\mathrm N)\leftarrow1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$ nằm trên hình, không chép lên chữ (NT30).
- **Ghi chú diễn giả:** Giới hạn của thuật toán trước, bằng một con số: ở lượt đầu của $\pi_1$, Nóng cho 1 vì đọc $V_0(\mathrm M)=0$. Nếu Nóng đọc giá trị vừa ghi $V(\mathrm M)=2$, ta được $\tfrac32$, gần $v_{\pi_1}(\mathrm N)=\tfrac52$ hơn. Mỗi trạng thái đọc giá trị mới của các trạng thái đứng trước nó trong lượt và giá trị cũ của các trạng thái đứng sau. Công thức cập nhật giống lượt đồng bộ; khác ở chỗ chỉ giữ một bảng, nên bộ nhớ giảm một nửa, chi phí mỗi lượt như cũ. **Nguồn:** ghi chú bài giảng Bài 04, §3.1. (≈ 96 âm tiết)
- **Lý do:** bước 9 rồi bước 5 của NT-RL-14 (giới hạn có số mở vòng mới; một cập nhật tính tay). **Mục tiêu:** 2. **Liên kết:** ← tiêu đề mạch; → giả mã.
- **Quyết định:** sửa `L04-F02` cũ (chuyển về mạch 3, ví dụ trên xe đua). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-3-02` Thuật toán: ĐÁNH-GIÁ-TẠI-CHỖ
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="danh-gia-tai-cho"`, `data-vai="cai-tien"`, `class="listing"`.
- **Mặt trang:**
  - "Đo $\Delta$ trong lúc quét; bỏ bảng thứ hai."
  - hai cột:
    - "**Đầu vào:** như ĐÁNH-GIÁ-LẶP, thêm **thứ tự quét** (sweep order) $s_{(1)},\dots,s_{(n)}$."
    - "**Đầu ra:** bảng, $\Delta$, $k$ của lượt cuối; nhãn dừng."
  - hai cột listing:
    - listing:
      ```
      ĐÁNH-GIÁ-TẠI-CHỖ(p, π, γ, η, K, thứ tự)
      →V ← 0 ∈ ℝⁿ;  k ← 0
      →lặp:  ▷ quét rồi kiểm dừng
      →→(V, Δ) ← QUÉT-TẠI-CHỖ(p, π, γ, V, thứ tự)
      →→k ← k + 1
      →→nếu Δ ≤ η: trả (V, Δ, k), "đạt ngưỡng"
      →→nếu k = K: trả (V, Δ, k),
      →→→"hết ngân sách, chưa đạt ngưỡng"
      ```
    - listing:
      ```
      QUÉT-TẠI-CHỖ(p, π, γ, V, thứ tự)
      →Δ ← 0
      →với mỗi s theo thứ tự:  ▷ mỗi s một lần
      →→x ← Σa π(a | s) Σ p(s′, r | s, a)·[r + γ·V(s′)]
      →→→▷ đọc V hiện thời
      →→Δ ← max{Δ, |x − V(s)|}  ▷ so với V(s) cũ
      →→V(s) ← x  ▷ ghi đè ngay
      →trả (V, Δ)  ▷ sai số ≤ γΔ/(1−γ)
      ```
- **Số đếm:** xem mục 4; trần 40 (chữ trong `pre` không tính).
- **Ghi chú diễn giả:** Thân chính chỉ còn quét và kiểm dừng; hai dòng "đo phần dư" và "nhận bảng" của đánh giá đồng bộ biến mất, và $k$ tăng ngay sau lượt quét. $\Delta$ bây giờ là thay đổi lớn nhất giữa bảng đầu lượt và bảng cuối lượt, đo ngay trong lượt; bảng trả về là bảng cuối lượt. Dòng tính $x$ giống `QUÉT-ĐỒNG-BỘ`, nhưng đọc bảng hiện thời, gồm các giá trị vừa ghi trong cùng lượt. Mỗi trạng thái vẫn được cập nhật đúng một lần mỗi lượt; chi phí một lượt như `QUÉT-ĐỒNG-BỘ`, với một bảng. **Nguồn:** ghi chú bài giảng Bài 04, Thuật toán 04.10. (≈ 107 âm tiết)
- **Lý do:** bước 6 ở vòng rút gọn (chỉ tô dòng đổi so với listing trước). **Mục tiêu:** 2. **Liên kết:** ← ý tưởng; → chạy tay.
- **Quyết định:** thêm (deck cũ không có giả mã tại chỗ). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-3-03` Chạy tay: hai lượt tại chỗ, Mát trước Nóng
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="danh-gia-tai-cho"`.
- **Mặt trang:**
  - "**Nhắc lại:** bảng đầu 0, đích $\tD{v_{\pi_1}}=(\tfrac72;\tfrac52)$."
  - hiển thị: $$\left.\begin{aligned}\tD V(\mathrm M)&\leftarrow\tA2+\tB{\tfrac12}\bigl(\tfrac12\tD V(\mathrm M)+\tfrac12\tD V(\mathrm N)\bigr)\\\tD V(\mathrm N)&\leftarrow\tA1+\tB{\tfrac12}\bigl(\tfrac12\tD V(\mathrm M)+\tfrac12\tD V(\mathrm N)\bigr)\end{aligned}\right\}\ G_\pi\tD V$$
  - bảng:
    - | lượt | phép gán | đọc $(\tD V(\mathrm M);\tD V(\mathrm N))$ | mới | sai số | sai số đồng bộ | $\Delta$ |
    - | $1$ | $\tD V(\mathrm M)$, nhanh | $(0;0)$ | $2$ | $(\tfrac32;\tfrac52)$ |  |  | (hiện dần)
    - | $1$ | $\tD V(\mathrm N)$, chậm | $(2;0)$ | $\tfrac32$ | $(\tfrac32;1)$ | $(\tfrac32;\tfrac32)$ | $2$ | (hiện dần)
    - | $2$ | $\tD V(\mathrm M)$ | $(2;\tfrac32)$ | $\tfrac{23}8$ | $(\tfrac58;1)$ |  |  | (hiện dần)
    - | $2$ | $\tD V(\mathrm N)$ | $(\tfrac{23}8;\tfrac32)$ | $\tfrac{67}{32}$ | $(\tfrac58;\tfrac{13}{32})$ | $(\tfrac34;\tfrac34)$ | $\tfrac78$ | (hiện dần)
  - "Lượt 2: $\tfrac58$ so với $\tfrac34$; $G_\pi$ khác $T_\pi$." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Mọi phép gán dùng trung bình trạng thái kế $\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N)$ của bảng hiện thời; Mát cộng thưởng 2, Nóng cộng thưởng 1. Ô tô vàng là chỗ đọc giá trị vừa ghi. Hàng 2: Nóng đọc $V(\mathrm M)=2$ vừa ghi, nên được $1+\tfrac12\cdot1=\tfrac32$. Hàng 3: Mát đọc $(2;\tfrac32)$, được $2+\tfrac12\cdot\tfrac74=\tfrac{23}8$. Mỗi phép gán chỉ đổi sai số của ô vừa ghi. Sau lượt 2 sai số là $\tfrac58$, còn lượt đồng bộ cho $\tfrac34$. $G_\pi$ biến bảng đầu lượt thành bảng cuối lượt; nó phụ thuộc thứ tự quét. **Nguồn:** ghi chú bài giảng Bài 04, Ví dụ 04.6. (≈ 98 âm tiết)
- **Lý do:** bước 6 (một lượt chạy tay ngay sau listing, mỗi lượt bấm một phép gán; ví dụ chung). **Mục tiêu:** 2. **Liên kết:** ← listing; → vì sao vẫn hội tụ.
- **Quyết định:** thêm. Nguồn: ghi chú Ví dụ 04.6. Hàng "Nóng trước Mát" của ghi chú không lên trang: lượt 1 là câu hỏi `L04-3-06`, lượt 2–3 là Bài tập 04.3. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): ngoặc $\}\ G_\pi V$ cạnh hai phép gán: $G_\pi$ là một lượt tại chỗ.

#### `L04-3-04` Hội tụ: lượt quét tại chỗ
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="danh-gia-tai-cho"`.
- **Mặt trang:**
  - "**Mệnh đề.** MDP hữu hạn, $\tB\gamma\lt 1$, mọi thứ tự qua mỗi trạng thái một lần:"
  - hiển thị: $$\begin{aligned}&\text{(a)}\ \ \lVert G_\pi U-G_\pi V\rVert_\infty\le\tB\gamma\lVert U-V\rVert_\infty\\&\text{(b)}\ \ G_\pi\tD{v_\pi}=\tD{v_\pi},\qquad \lVert\tD V-\tD{v_\pi}\rVert_\infty\le\underbrace{\lVert G_\pi\tD V-\tD V\rVert_\infty}_{=\,\Delta}\Big/(1-\tB\gamma)\end{aligned}$$
  - bảng:
    - | $\displaystyle U=(4;0),\ V=0:\quad T_{\pi_1}U=(3;2)\ \ne\ G_{\pi_1}U=(3;\tfrac74),\qquad G_{\pi_1}V=(2;\tfrac32)$ | (hiện dần)
    - | $\displaystyle U-V=(4;0)\xrightarrow{\ \mathrm M\ }(1;0)\xrightarrow{\ \mathrm N\ }(1;\tfrac14)=G_{\pi_1}U-G_{\pi_1}V,\qquad 1\le\tB{\tfrac12}\cdot4$ | (hiện dần)
    - | $\displaystyle G_{\pi_1}\tD{v_{\pi_1}}=(\tfrac72;\tfrac52);\qquad V=0:\ \lVert V-\tD{v_{\pi_1}}\rVert_\infty=\tfrac72\ \le\ \Delta/(1-\tB\gamma)=2/\tB{\tfrac12}=4$ | (hiện dần)
  - "**Ý tưởng chứng minh.** Ô vừa gán đọc ô lệch $\le\lVert U-V\rVert_\infty$, nhân $\tB\gamma$; tại $\tD{v_\pi}$: phương trình Bellman."
  - "**Kết luận:** bảng trả về sai số $\le\tB\gamma\Delta/(1-\tB\gamma)$: (a) với $U=\tD{v_\pi}$, rồi (b); $\tD V=0$: $\tfrac32\le2$." (hiện dần)
- **Số đếm:** xem mục 4; trần 50 (trang "Hội tụ: …" không hình; chốt G1). Dòng thay số dùng cặp bảng của tính co ở mạch 2 (ghi chú Ví dụ 04.3); "Ý nghĩa: 7 lượt thay cho 9" chuyển sang câu nối của `L04-3-05`.
- **Ghi chú diễn giả:** Gọi $d=\lVert U-V\rVert_\infty$. Quy nạp theo phép gán: hai bảng hiện thời không bao giờ lệch quá $d$, và thành phần vừa ghi lệch không quá $\gamma d$; cuối lượt mọi thành phần đã ghi đúng một lần. Với bảng đầu $v_\pi$, mỗi phép gán ghi lại đúng giá trị cũ, nên $v_\pi$ là điểm bất động. Chặn phần dư lặp chứng minh của đánh giá đồng bộ. Dòng thay số dùng cặp bảng của trang tính co: từ $U=(4;0)$, Mát ghi 3, Nóng đọc 3 vừa ghi và được $\tfrac74$. Ngưỡng $\eta=(1-\gamma)\varepsilon$ của giả mã vẫn dùng được (Mệnh đề 04.11). **Nguồn:** ghi chú bài giảng Bài 04, Mệnh đề 04.11, Ví dụ 04.3. (≈ 113 âm tiết)
- **Lý do:** bước 8 ở vòng rút gọn (điểm bất động và điều kiện hội tụ). **Mục tiêu:** 5. **Liên kết:** ← chạy tay; → thứ tự quét.
- **Quyết định:** thêm. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 3 deck (2026-12-25): Kết luận nối (a) với $U=v_\pi$ rồi (b); thêm $V=0$: $\tfrac32\le2$; ý chứng minh rút gọn.

#### `L04-3-05` Thứ tự quét đổi tốc độ: dãy năm ô
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="danh-gia-tai-cho"`.
- **Mặt trang:**
  - "$\tB\gamma$ chỉ là chặn trên; xe đua chuyển hai chiều, tại chỗ lợi 2 lượt."
  - chồng lớp:
    - hình: `sweep-errors-slide.svg` (rộng 560 px) (hiện dần)
    - hình: `chain-five-order-deck.svg` (rộng 880 px) (hiện dần)
  - "Dãy năm ô, chuyển một chiều: quét ngược 1 lượt, quét xuôi 4." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Dãy năm ô $\mathrm c_1$ đến $\mathrm c_5$, $\mathrm c_5$ là đích; chính sách luôn sang phải; thưởng $-1$ mỗi bước, $+10$ khi vào đích; $\gamma=0{,}9$. Quét ngược $\mathrm c_4,\mathrm c_3,\mathrm c_2,\mathrm c_1$: $\mathrm c_4$ nhận 10 trước, $\mathrm c_3$ đọc ngay 10, và cứ thế. Quét xuôi, mỗi ô đọc ô bên phải trước khi ô đó được ghi, nên mọi bảng trùng bảng đồng bộ. Khi chuyển trạng thái chủ yếu đi một hướng, quét ngược hướng đó cho giá trị mới lan xa nhất (Nhận xét 04.12). Giới hạn không đổi theo thứ tự. Hình đầu: xe đua, Mát trước Nóng, tại chỗ 7 lượt, đồng bộ 9 lượt; cùng chặn $\gamma$, nên $\gamma$ chỉ là chặn trên. **Nguồn:** ghi chú bài giảng Bài 04, Ví dụ 04.7, Nhận xét 04.12. (≈ 125 âm tiết)
- **Lý do:** kết quả của cải tiến trên một ví dụ phụ chỉ để lại một dòng kết quả và một hình (NT23, TB25; rủi ro 7, 18). **Mục tiêu:** 5. **Liên kết:** ← hội tụ; → câu hỏi.
- **Quyết định:** sửa `L04-E06`, `L04-E06b` cũ (gộp, bỏ chạy tay bốn lượt). Số theo ghi chú Ví dụ 04.7 (vai số liệu đã tính lại, rủi ro 18). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): gắn `sweep-errors-slide.svg` (lớp đầu, mờ đi ở bước 1), hình dãy năm ô hiện ở bước 1; câu dẫn "$\gamma$ chỉ là chặn trên". Vòng 3 deck (2026-12-25): câu dẫn "xe đua chuyển hai chiều, tại chỗ lợi 2 lượt".

#### `L04-3-06` Câu hỏi: lượt tại chỗ, Nóng trước Mát
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="danh-gia-tai-cho"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** $\tC{\pi_1}$, bảng đầu 0, Nóng trước Mát. Một lượt tại chỗ cho giá trị nào ở Mát?"
  - `ol type="A"`:
    - "$2$"
    - "$\tfrac94$"
    - "$\tfrac52$"
  - "**Lời giải:** B." (hiện dần)
  - hiển thị (hiện dần): $$\tD V(\mathrm N)\leftarrow\tA1+\tB{\tfrac12}\bigl(\tfrac12\cdot0+\tfrac12\cdot0\bigr)=1,\qquad \tD V(\mathrm M)\leftarrow\tA2+\tB{\tfrac12}\bigl(\tfrac12\cdot0+\tfrac12\cdot1\bigr)=\tfrac94$$
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** phương án A đọc $V(\mathrm N)=0$ cũ, tức quay về lượt đồng bộ. Phương án C quên xác suất $\tfrac12$ của nhánh sang Nóng: $2+\tfrac12\cdot1$. Đáp án đúng đọc giá trị Nóng vừa ghi, với trọng số $\tfrac12$. Sai số sau lượt này là $\tfrac32$, như lượt đồng bộ và lượt Mát trước Nóng; từ lượt 2 hai thứ tự tại chỗ cho sai số khác nhau. (≈ 80 âm tiết)
- **Lý do:** "Câu hỏi:" của mạch (NT33, bảng 1.9), đồng thời là lượt 1 của bài tập kế tiếp. **Mục tiêu:** 2. **Liên kết:** ← thứ tự quét; → bài tập 04.3.
- **Quyết định:** thêm (dàn ý C06).

#### `L04-3-07` Bài tập: tại chỗ theo thứ tự Nóng trước Mát
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="danh-gia-tai-cho"`.
- **Mặt trang:**
  - "Từ bảng $(\tfrac94;1)$ sau lượt 1 của câu hỏi trước:"
  - danh sách đánh số:
    - "Viết đủ các phép gán của lượt 2 và lượt 3."
    - "Tính sai số sau mỗi lượt; so với đồng bộ và Mát trước Nóng."
    - "Các sai số ở mục b có trái với hệ số co chung $\tB\gamma$ không?"
  - "Bài tập 04.3, ghi chú bài giảng."
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** Bài kiểm việc chạy cập nhật tại chỗ đúng thứ tự và đọc đúng nghĩa của một chặn trên. Gợi ý: mỗi phép gán dùng trung bình hai giá trị của bảng hiện thời, gồm giá trị vừa ghi trong cùng lượt. Kết quả để đối chiếu: Nóng trước Mát chậm hơn Mát trước Nóng, nhanh hơn đồng bộ; hệ số $\gamma$ chỉ là chặn trên của tỉ số sai số. **Nguồn:** ghi chú bài giảng Bài 04, Bài tập 04.3. (≈ 81 âm tiết)
- **Lý do:** bước 10 (trang "Bài tập: …" cuối mạch). **Mục tiêu:** 2, 5. **Liên kết:** ← câu hỏi; → mạch 4.
- **Quyết định:** thêm (bài 04.3 của ghi chú). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

**Thời lượng mạch 3:** tiêu đề 0,5; ý tưởng 2; listing 2; chạy tay 2,5; hội tụ 2; thứ tự quét 1,5; câu hỏi 1,5; bài tập 1 → 13 phút.

### Mạch 4. Lặp chính sách

`#/4`, `data-mach="chinh"`, `data-bai-toan="2"`, 16 trang, 29 phút. Ghi chú `## 4.` và Tình huống 04.1. Thuật toán chính `LẶP-CHÍNH-SÁCH` (`data-thuat-toan="lap-chinh-sach"`), vòng đủ.

**Dòng dẫn (cho người viết, không lên trang):** mạch chứng minh định lý cải thiện chính sách, dùng giá trị nhìn trước để thỏa giả thiết của định lý, dựng lặp chính sách, rồi chứng minh nó dừng sau hữu hạn vòng ở một chính sách tối ưu, nên phương trình Bellman tối ưu có nghiệm.

**Câu chuyện.** Đánh giá được một chính sách chưa cho chính sách tốt hơn. Từ luôn nhanh, lái chậm một bước ở Mát rồi theo luôn nhanh cho $\tfrac23$, lớn hơn $-\tfrac23$; CartPole rời rạc hóa đặt cùng bài toán với $2^{324}$ chính sách. Giá trị nhìn trước gom phép thử đó cho mọi cặp, và chọn hành động lớn nhất ở mỗi trạng thái cho luôn chậm. Định lý cải thiện chính sách bảo đảm giá trị không giảm, qua chuỗi Neumann không âm. Lặp chính sách xen kẽ đánh giá và cải thiện: luôn nhanh → luôn chậm → $\pi_1$, rồi dừng. Quy tắc phá hòa làm mỗi vòng tăng chặt giá trị, nên thuật toán dừng; chính sách ổn định thỏa phương trình tối ưu nên tối ưu, và nghiệm của phương trình đó tồn tại. Trên CartPole, sáu vòng là đủ.

**Thứ tự trên deck:** `L04-4-00` → … → `L04-4-15` (vòng 1: định lý `4-04` và ý tưởng chứng minh `4-05` trước ý tưởng `4-06`; mã đánh lại, mục 7, lệch 15).

#### `L04-4-00` Lặp chính sách (điểm vào mạch 4)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-4"`.
- **Mặt trang:** `span.strand-number` "4."; h2 "Lặp chính sách"; `p.strand-keys` "định lý cải thiện chính sách qua giá trị nhìn trước · chính sách tham lam với quy tắc phá hòa giữ hành động cũ · số vòng hữu hạn của lặp chính sách · tính tối ưu của chính sách ổn định · sự tồn tại của chính sách tối ưu".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: chọn tham lam theo giá trị của chính sách hiện có không làm giá trị giảm, và lặp lại việc đó dừng ở một chính sách tối ưu. Thừa hưởng: cách tính $v_\pi$ (giải hệ hay lặp) và định lý chứng nhận tối ưu của Bài 03. Đầu ra: thuật toán lặp chính sách, bảo đảm dừng và tối ưu, sự tồn tại nghiệm của phương trình tối ưu. (≈ 95 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← bài tập mạch 3; → bài toán điều khiển.
- **Quyết định:** sửa `L04-C00`, `L04-D00` cũ (gộp hai mạch cải thiện và lặp chính sách thành một).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "giá trị nhìn trước một bước · định lý cải thiện chính sách · chính sách ổn định · dừng sau hữu hạn vòng · tồn tại chính sách tối ưu".

#### `L04-4-01` Bài toán: tìm chính sách tối ưu không cần liệt kê
- **Dữ liệu:** `data-buoc="bai-toan"`.
- **Mặt trang:**
  - "Đánh giá chưa chỉ ra chính sách tốt hơn."
  - "Tìm $\tC\pi$ có $\tD{v_\pi}=\tD{v_*}$, cận trên theo mọi chính sách."
  - "**Nhắc lại:** phương trình tối ưu, chưa rõ có nghiệm:"
  - hiển thị: $$\tD v(s)=\max_a\sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\tD v(s')\bigr]\quad\forall s$$
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** $v_*(s)$ là cận trên của $v_\pi(s)$ trên mọi chính sách trên trạng thái (Định nghĩa 03.14); một chính sách tối ưu đạt cận đó ở mọi trạng thái. Định lý 03.17 kiểm được một ứng viên, nhưng không cho cách tìm ứng viên. Bài 03 cũng chưa chứng minh phương trình tối ưu có nghiệm, nên chưa biết chính sách tối ưu có tồn tại không. Bài 03 giải hệ cho cả bốn chính sách tất định của xe đua; trên CartPole rời rạc hóa, cách đó cần $2^{324}$ hệ. **Nguồn:** ghi chú bài giảng Bài 04, §4.1. (≈ 98 âm tiết)
- **Lý do:** bước 1 của NT-RL-14 cho bài toán 2 (điều khiển; có $p$; cần $\pi_*$; giới hạn: số chính sách). **Mục tiêu:** khung. **Liên kết:** ← tiêu đề mạch; → ví dụ đổi hành động.
- **Quyết định:** thêm (dàn ý D01; ý của `L04-D01` cũ "Đánh giá lại sau mỗi lần cải thiện" chuyển vào câu chuyện của mạch). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-4-02` Ví dụ: đổi hành động một bước
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Luôn nhanh có $\tD{v_{\pi_{\mathrm{nh}}}}=(-\tfrac23;-10)$; thử chậm một bước ở Mát."
  - hình: `lookahead-switch-deck.svg` (rộng 900 px; hai cây nhìn trước theo $v_{\pi_{\mathrm{nh}}}$, gốc ghi "$q_{\pi_{\mathrm{nh}}}(\mathrm M,\cdot)$" và "$q_{\pi_{\mathrm{nh}}}(\mathrm N,\cdot)$", từ Mát và từ Nóng, nhánh chậm tô màu; phép tính ghi trên từng nhánh: Mát chậm "$1+\tfrac12\cdot(-\tfrac23)=\tfrac23$", Mát nhanh "$2+\tfrac12(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10))=-\tfrac23$", Nóng chậm "$1+\tfrac12(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10))=-\tfrac53$", Nóng nhanh "$-10$"; dưới các lá thẻ "từ đây: luôn nhanh"; không lớp; mục "Hình cần vẽ")
  - "Chậm một bước ở Mát: $-\tfrac23\to\tfrac23$; ở Nóng: $-10\to-\tfrac53$."
  - "Đổi ở mọi bước: chưa có bảo đảm." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** lái nhanh ở Nóng làm xe quá nhiệt ngay, nên luôn nhanh có giá trị thấp. Ở Mát, lái chậm một bước cho thưởng 1 và giữ xe ở Mát, sau đó theo luôn nhanh: $1+\tfrac12\cdot(-\tfrac23)=\tfrac23$. Nhánh nhanh, hành động của luôn nhanh, cho đúng $-\tfrac23$. Ở Nóng, chậm cho thưởng 1 rồi sang Mát hay ở Nóng, mỗi khả năng một nửa: $1+\tfrac12(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10))=-\tfrac53$, lớn hơn $-10$. Phép tính chỉ đổi một bước; chưa biết đổi ở mọi bước có còn tốt hơn không, và đó là câu hỏi của định lý cải thiện chính sách. (≈ 150 âm tiết)
- **Lý do:** bước 2 cho bài toán 2 (ví dụ chung cho thấy công cụ cũ chỉ đánh giá, không đổi chính sách). **Mục tiêu:** 3. **Liên kết:** ← bài toán; → ứng dụng.
- **Quyết định:** gộp `L04-C01`, `L04-C02` cũ (phép đổi hành động và hai nhánh, trên xe đua thay mô hình hai trạng thái). Lệch dàn ý: D02 "Ý tưởng" thành trang ví dụ, ý tưởng ở `L04-4-06` (mục 7, lệch 5).

#### `L04-4-03` Ứng dụng: chính sách cho CartPole rời rạc hóa
- **Dữ liệu:** `data-buoc="ung-dung"`.
- **Mặt trang:**
  - bảng:
    - |  | CartPole |
    - | Trạng thái | 324 ô |
    - | Mô hình | từ mẫu |
    - | Mốc | đẩy theo chiều nghiêng: 43,6 bước |
    - | Mỗi vòng | đổi nhiều ô |
    - | Ứng viên tất định | $2^{324}$ |
  - "Notebook thực hành Bài 04, `CartPole-v1`."
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Môi trường `CartPole-v1` của bài thực hành: vị trí, vận tốc của xe, góc và vận tốc góc của cột; hai hành động đẩy trái, đẩy phải; thưởng $+1$ mỗi bước; lượt kết thúc khi góc quá $12^\circ$ hay xe ra quá $2{,}4$, và bị cắt ở 500 bước. Notebook chia bốn biến thành $3\cdot3\cdot6\cdot6=324$ ô, ước lượng $\hat p$ từ 200 mẫu cho mỗi cặp ô–hành động, $\gamma=0{,}99$. Chính sách mốc đẩy theo dấu góc, giữ cột trung bình 43,6 bước. **Nguồn:** ghi chú bài giảng Bài 04, Tình huống 04.1; notebook thực hành Bài 04, mục 6–8. (≈ 98 âm tiết)
- **Lý do:** bước 3 cho bài toán 2 (ứng dụng có nguồn ở ghi chú diễn giả; `order_check.py` `ung-dung-nguon`). **Mục tiêu:** 4. **Liên kết:** ← ví dụ; → giá trị nhìn trước.
- **Quyết định:** sửa `L04-F05` cũ (CartPole rời rạc hóa đưa lên đầu mạch làm ứng dụng của bài toán điều khiển; dàn ý E10 chuyển từ mạch 5, mục 7, lệch 6). Vòng 2 deck (2026-12-24): hàng "Mỗi vòng: đổi nhiều ô" thay "Cần tìm".

#### `L04-4-04` Từ đổi một bước đến đổi hẳn: định lý cải thiện chính sách (policy improvement theorem)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định lý.** MDP hữu hạn, $\tB\gamma<1$, hai chính sách trên trạng thái:"
  - hiển thị: $$\underbrace{\textstyle\sum_a\tC{\pi'(a\mid s)}\,\tD{q_\pi}(s,a)-\tD{v_\pi}(s)}_{d(s)}\ \ge\ 0\ \ \forall s\quad\Longrightarrow\quad \tD{v_{\pi'}}-\tD{v_\pi}\ \ge\ d\ \ge\ 0;\qquad d(s)>0\ \Rightarrow\ \tD{v_{\pi'}}(s)>\tD{v_\pi}(s)$$
  - "**Diễn giải:** $d(s)$: lợi một bước đổi, sau đó theo $\tC\pi$."
  - "**Ý nghĩa:** chỉ đổi Mát sang chậm:" (hiện dần)
  - hiển thị (`aligned`, hiện dần từng dòng): $$\begin{aligned}&d=\bigl(\tfrac23-(-\tfrac23);\ -10-(-10)\bigr)=(\tfrac43;0)\\&\tD{v_{\pi_2}}-\tD{v_{\pi_{\mathrm{nh}}}}=(2;-10)-(-\tfrac23;-10)=(\tfrac83;0)\ \ge\ d\end{aligned}$$
- **Số đếm:** xem mục 4; trần 40. Giả thiết viết bằng $q_\pi$ của Bài 03, nên trang không cần ký hiệu mới $Q_V$ (vòng 1, toàn bài E11, mạch 4).
- **Ghi chú diễn giả:** $\sum_a\pi'(a\mid s)q_\pi(s,a)$ là lợi tức khi theo $\pi'$ một bước rồi theo $\pi$; $d(s)$ là phần hơn của nó so với $v_\pi(s)$. Kết luận nói lợi thật khi theo $\pi'$ ở mọi bước không nhỏ hơn lợi một bước, và chặt ở $s$ khi $d(s)>0$. Ví dụ là phép đổi của trang ví dụ: $\pi_{\mathrm{nh}}$ đổi Mát sang chậm thành $\pi_2$. Ở Mát $d=\tfrac23-(-\tfrac23)=\tfrac43$; ở Nóng hai chính sách cùng chọn nhanh, $d=0$. $v_{\pi_2}=(2;-10)$ ở bảng bốn chính sách, nên hiệu thật là $(\tfrac83;0)$: lợi ở Mát gấp đôi lợi một bước. Định lý 04.14 của ghi chú. (≈ 160 âm tiết)
- **Lý do:** bước 4 cho bài toán 2 (tính chất chính, TB27: giả thiết, kết luận bằng công thức, "Ý nghĩa:" có số trên chính ví dụ `L04-4-02`); vòng 1: đứng trước trang ý tưởng (toàn bài E11), $d$ và hiệu thật có tên (E21). **Mục tiêu:** 3. **Liên kết:** ← ứng dụng; → ý tưởng chứng minh.
- **Quyết định:** sửa `L04-C04b` cũ (thêm thế số; phản ví dụ chuyển sang trang ý tưởng chứng minh).

#### `L04-4-05` Ý tưởng chứng minh: định lý cải thiện chính sách
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị: $$\begin{aligned}&\tD{v_{\pi'}}-\tD{v_\pi}=(I-\tB\gamma P_{\pi'})^{-1}\bigl[\tA{r_{\pi'}}-(I-\tB\gamma P_{\pi'})\tD{v_\pi}\bigr]=(I-\tB\gamma P_{\pi'})^{-1}\,d\quad(1)\\&\qquad d=T_{\pi'}\tD{v_\pi}-\tD{v_\pi}=\textstyle\sum_a\tC{\pi'(a\mid\cdot)}\,\tD{q_\pi}(\cdot,a)-\tD{v_\pi}\\&(I-\tB\gamma P_{\pi'})^{-1}=\textstyle\sum_k\tB{\gamma^k}P_{\pi'}^k\ \ (2)\quad\Rightarrow\ \tD{v_{\pi'}}-\tD{v_\pi}=d+\tB\gamma P_{\pi'}d+\cdots\ge d\ \ (3)\end{aligned}$$
  - hai cột:
    - danh sách đánh số:
      - "Nghịch đảo của Bài 03."
      - "Hội tụ vì $\tB\gamma\lt 1$; mọi số hạng không âm."
      - "Số hạng đầu là giả thiết."
    - "**Lưu ý:** từ $\tC{\pi_1}$, chậm ở Mát: $d=(-\tfrac34;0)$; giá trị $(\tfrac72;\tfrac52)\to(2;2)$, giảm cả ở Nóng." (hiện dần)
    - chồng lớp:
      - hình: `neumann-stack-deck.svg` (rộng 660 px)
- **Số đếm:** xem mục 4; trần 40 (trang ý tưởng chứng minh có hình; chốt G1).
- **Ghi chú diễn giả:** Dòng (1): theo Định lý 03.10, $v_{\pi'}=(I-\gamma P_{\pi'})^{-1}r_{\pi'}$; viết $v_\pi=(I-\gamma P_{\pi'})^{-1}(I-\gamma P_{\pi'})v_\pi$ rồi lấy hiệu, được $(I-\gamma P_{\pi'})^{-1}(r_{\pi'}+\gamma P_{\pi'}v_\pi-v_\pi)$. Dòng (2): khai triển Neumann của Bài 03, mỗi $P_{\pi'}^k$ có phần tử không âm; $\gamma<1$ cho ma trận khả nghịch và chuỗi hội tụ. Dòng (3): mọi số hạng sau $d$ là ma trận không âm nhân vector không âm. Hình: dưới $\pi_2$, xe ở Mát giữ ở Mát, nên lợi $\tfrac43$ được nhận lại ở mỗi bước, nhân $\tfrac12$ mỗi lần: tổng $\tfrac43\cdot2=\tfrac83$. Dòng "Lưu ý": từ $\pi_1$, chậm ở Mát cho $d(\mathrm M)=\tfrac{11}4-\tfrac72<0$; luôn chậm có $(2;2)$, giá trị giảm ở Mát và cả ở Nóng, nơi chính sách không đổi, vì xe từ Nóng có thể sang Mát. Chứng minh không dùng $v_*$. **Nguồn:** ghi chú bài giảng Bài 04, chứng minh Định lý 04.14. (≈ 132 âm tiết)
- **Lý do:** NT6, TB28 Đ8 (ba dòng trùng chứng minh của ghi chú); hình biến chuỗi Neumann thành phép cộng nhìn thấy (vòng 1, mạch 4); phản ví dụ chỉ ra dòng nào gãy khi $d<0$. **Mục tiêu:** 3. **Liên kết:** ← định lý; → giá trị nhìn trước.
- **Quyết định:** sửa `L04-C05` cũ (chứng minh đầy đủ thành ba dòng ý tưởng; thêm hình và phản ví dụ). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-4-06` Ý tưởng: tham lam theo giá trị nhìn trước
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="lap-chinh-sach"`.
- **Mặt trang:**
  - "**Định nghĩa.** Giá trị nhìn trước (one-step lookahead):"
  - hiển thị: $$\tD{Q_V}(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[\underbrace{\tA r}_{(1)}+\underbrace{\tB\gamma\,\tD{V(s')}}_{(2)}\bigr],\qquad \tD{Q_{v_\pi}}=\tD{q_\pi}$$
  - "(1) thưởng của $a$ · (2) giá trị kế, chiết khấu"
  - hai cột:
    - hiển thị: $$\tD V=\tD{v_{\pi_{\mathrm{nh}}}}:\quad \tD{Q_V}(\mathrm M,\mathrm{ch})=\tA1+\tB{\tfrac12}\cdot\bigl(-\tfrac23\bigr)=\tfrac23$$
    - bảng:
      - | $\tD{Q_V}$ | chậm | nhanh | $\tD V$ |
      - | Mát | $\tfrac23$$\tfrac23$ | $\boxed{-\tfrac23}$ | $-\tfrac23$ |
      - | Nóng | $-\tfrac53$$-\tfrac53$ | $\boxed{-10}$ | $-10$ |
  - "**Trực quan.** Ô vàng ≥ ô viền (bằng cột $\tD V$): $d\ge0$: thỏa giả thiết định lý; ra luôn chậm." (hiện dần)
- **Số đếm:** xem mục 4; trần 40. Đường tính của $Q_V(\mathrm N,\mathrm{ch})=-\tfrac53$ nằm trên nhánh Nóng của hình `L04-4-02` (vòng 1, toàn bài E18).
- **Ghi chú diễn giả:** $Q_V(s,a)$ là lợi tức kỳ vọng khi làm $a$ một bước rồi nhận $V(s')$ cho phần còn lại; với $V=v_\pi$ nó là $q_\pi$. Cột $V$ bằng ô có viền, là hành động luôn nhanh đang chọn. Chọn cực đại ở mỗi trạng thái cho $\max_aQ_V(s,a)\ge Q_V(s,\pi(s))=V(s)$: giả thiết của định lý thỏa ở mọi trạng thái. Chậm lớn hơn ở cả hai trạng thái, nên chính sách tham lam là luôn chậm. Định lý cho hiệu không nhỏ hơn $d=(\tfrac43;\tfrac{25}3)$; hiệu thật là $(\tfrac83;12)$. **Nguồn:** ghi chú bài giảng Bài 04, Định nghĩa 04.13, Ví dụ 04.8. (≈ 96 âm tiết)
- **Lý do:** bước 5 (một cập nhật tính tay: một lần cải thiện trên ví dụ chung; NT31 công thức trung tâm của mạch); dòng "Trực quan." nối định lý với chính sách tham lam (vòng 1, toàn bài E5, E26). **Mục tiêu:** 3, 4. **Liên kết:** ← ý tưởng chứng minh; → listing.
- **Quyết định:** gộp `L04-C03`, `L04-C04`, `L04-C06` cũ (giá trị nhìn trước, chính sách tham lam, lần cải thiện thứ nhất). Nguồn: ghi chú Định nghĩa 04.13, Ví dụ 04.8. Vòng 1: chuyển xuống sau định lý và ý tưởng chứng minh. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-4-07` Thuật toán: LẶP-CHÍNH-SÁCH (policy iteration)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="lap-chinh-sach"`, `data-vai="chinh"`, `class="listing"`.
- **Mặt trang:**
  - hai cột:
    - "Một lần tham lam chưa tối ưu: lặp lại."
    - "**Đầu vào:** $p$, $\tB\gamma\lt 1$, $\pi^{(0)}$ tất định, $I_{\max}$."
    - "**Đầu ra:** chính sách, giá trị, nhãn dừng."
  - hai cột listing:
    - listing:
      ```
      LẶP-CHÍNH-SÁCH(p, γ, π⁽⁰⁾, Imax)
      →π ← π⁽⁰⁾
      →với i = 1, …, Imax:
      →→V ← ĐÁNH-GIÁ(π)  ▷ giải hệ: V = vπ
      →→π′ ← CẢI-THIỆN-THAM-LAM(V, π)
      →→nếu π′ = π: trả (π, V), "ổn định"
      →→→▷ chứng nhận: ô đang chọn đạt cực đại
      →→nếu i < Imax: π ← π′
      →trả (π, V), "chưa chứng nhận"
      ```
    - listing:
      ```
      CẢI-THIỆN-THAM-LAM(V, π)
      →▷ thỏa giả thiết định lý
      →với mỗi s ∈ 𝒮:
      →→Q(s, a) ← Σ p(s′, r | s, a)·[r + γ·V(s′)], mọi a
      →→nếu Q(s, π(s)) = maxa Q(s, a):
      →→→π′(s) ← π(s)  ▷ hòa: giữ
      →→ngược lại: π′(s) ← một a đạt maxa Q(s, a)
      →→→▷ đổi: d(s) > 0
      →trả π′
      ```
- **Số đếm:** xem mục 4; trần 40 (chữ trong `pre` không tính).
- **Ghi chú diễn giả:** Lặp chính sách (policy iteration). `ĐÁNH-GIÁ` gọi lại thuật toán giải hệ của Bài 03, cho đúng $v_\pi$. Hàm cải thiện tính giá trị nhìn trước của mọi cặp, rồi giữ hành động cũ nếu nó đạt cực đại: đó là quy tắc phá hòa, nên chính sách chỉ đổi ở trạng thái có hành động lớn hơn chặt. Với nhãn "chưa chứng nhận", thuật toán trả chính sách vừa được đánh giá cùng giá trị của nó. Mỗi vòng: một lần giải hệ khoảng $\tfrac23n^3$ phép tính, cộng một lần cải thiện $O(n^2m)$. **Nguồn:** ghi chú bài giảng Bài 04, Thuật toán 04.15. (≈ 104 âm tiết)
- **Lý do:** bước 6 (TB31; hàm con có tên, đánh giá gọi lại thuật toán đã có); chú thích nối mỗi dòng với một tính chất (vòng 1, toàn bài E7, E25). **Mục tiêu:** 4. **Liên kết:** ← ý tưởng; → chạy tay.
- **Quyết định:** sửa `L04-D03` cũ (tách hàm con, thêm quy tắc phá hòa, ngân sách, hai nhãn). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): câu dẫn nêu lý do phải lặp: "Một lần tham lam chưa tối ưu: lặp lại."

#### `L04-4-08` Chạy tay: LẶP-CHÍNH-SÁCH từ luôn nhanh
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="lap-chinh-sach"`.
- **Mặt trang:**
  - "**Nhắc lại:** $\tD V$ từ bảng mở đầu; cặp (chậm; nhanh); đậm: cực đại."
  - bảng:
    - | vòng | $\tC\pi$ | đánh giá: $\tD V$ | $\tD{Q_V}(\mathrm M,\cdot)$ | $\tD{Q_V}(\mathrm N,\cdot)$ | cải thiện: $\tC{\pi'}$ | kiểm dừng |
    - | $1$ | luôn nhanh | $(-\tfrac23;-10)$ | $(\mathbf{\tfrac23};-\tfrac23)$ | $(\mathbf{-\tfrac53};-10)$ | luôn chậm | đổi |
    - | $2$ | luôn chậm | $(2;2)$ | $(2;\mathbf3)$ | $(\mathbf2;-10)$ | $\tC{\pi_1}$ | đổi | (hiện dần)
    - | $3$ | $\tC{\pi_1}$ | $(\tfrac72;\tfrac52)$ | $(\tfrac{11}4;\mathbf{\tfrac72})$ | $(\mathbf{\tfrac52};-10)$ | $\tC{\pi_1}$ | ổn định | (hiện dần)
  - "$d=(\tfrac43;\tfrac{25}3)$, rồi $(1;0)$; lợi thật lớn hơn: $(\tfrac83;12)$, rồi $(\tfrac32;\tfrac12)$." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Cột $V$ là giá trị đã có ở bảng bốn chính sách của mạch mở đầu; số in đậm là cực đại mỗi cặp. Vòng 1 là phép tính của trang ý tưởng. Vòng 2: $Q_V(\mathrm M,\mathrm{nh})=2+\tfrac12\cdot2=3$ lớn hơn $Q_V(\mathrm M,\mathrm{ch})=2$, nên Mát đổi sang nhanh; ở Nóng, chậm giữ vì $2>-10$. Vòng 3: $\pi_1$ đã chọn hành động đạt cực đại ở cả hai trạng thái, nên thuật toán trả $\pi_1$ với nhãn "ổn định". Không có hòa nào ở ví dụ này. Hàm `policy_iteration` trong ghi chú trả cùng kết quả, lịch sử số trạng thái đổi hành động là $[2,1,0]$. Vòng 2 có $d(\mathrm N)=0$ mà giá trị ở Nóng vẫn tăng $\tfrac12$: định lý chỉ cho chặn dưới. Ba lần đánh giá, so với bốn hệ của phép liệt kê. **Nguồn:** ghi chú bài giảng Bài 04, Ví dụ 04.9. (≈ 141 âm tiết)
- **Lý do:** bước 6 (chạy tay ngay sau listing, mỗi lượt bấm một hàm con; ví dụ chung, NT23). **Mục tiêu:** 4. **Liên kết:** ← listing; → cài đặt.
- **Quyết định:** sửa `L04-D02` cũ (ba vòng trên xe đua). Nguồn: ghi chú Ví dụ 04.9. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): Nhắc lại thêm quy ước "đậm: cực đại"; bỏ $\gamma=\tfrac12$ để giữ trần 40. Vòng 3 deck (2026-12-25): bỏ tô cột $\pi'$ (chỉ tô ô cực đại).

#### `L04-4-09` Cài đặt: LẶP-CHÍNH-SÁCH
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-thuat-toan="lap-chinh-sach"`.
- **Mặt trang:**
  - hai cột:
    - danh sách:
      - "Sai số đánh giá tạo $d(s)$ dương giả: đổi qua lại; mất chứng nhận, mất bảo đảm dừng."
      - "Cách chữa: giải hệ; lệch dưới $\tau=10^{-9}$ coi là hòa."
    - chồng lớp:
      - hình: `pi-loop-slide.svg` (rộng 480 px)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Phép so `==` giữa hai số thực bằng nhau về lý thuyết có thể sai do làm tròn, và vòng lặp có thể đổi qua lại giữa hai hành động đồng hạng; `greedy_keep_ties` giữ hành động cũ khi nó kém cực đại không quá $\tau$. Với đánh giá lặp có ngưỡng, bảng chỉ gần $v_\pi$: nhãn "ổn định" mất tính chứng nhận và mệnh đề dừng hữu hạn không còn áp dụng (Nhận xét 04.19): sai số của bảng có thể làm lợi một bước tính được dương ở chỗ lợi thật bằng 0, nên giá trị không còn chắc tăng chặt qua mỗi lần đổi. Hình nhắc vòng của LẶP-CHÍNH-SÁCH: chỉ khi bước đánh giá cho đúng $v_\pi$, nhánh "π′ = π" mới là chứng nhận. Nhãn "chưa chứng nhận" trả $\pi$ đã đánh giá; $\pi'$ chưa đánh giá. **Nguồn:** ghi chú bài giảng Bài 04, Nhận xét 04.19; notebook thực hành Bài 04. (≈ 155 âm tiết)
- **Lý do:** bước 7. **Mục tiêu:** 4. **Liên kết:** ← chạy tay; → dừng hữu hạn.
- **Quyết định:** thêm. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): gắn `pi-loop-slide.svg`; mục 1 nêu vì sao đánh giá phải chính xác ($d(s)$ dương giả). Vòng 3 deck (2026-12-25): mục 1: "mất chứng nhận, mất bảo đảm dừng".

#### `L04-4-10` Hội tụ: lặp chính sách dừng sau hữu hạn vòng
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="lap-chinh-sach"`.
- **Mặt trang:**
  - "**Mệnh đề.** MDP hữu hạn, $\tB\gamma\lt 1$, đánh giá chính xác, giữ hành động cũ khi hòa, $I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$:"
  - hai cột:
    - "trả “ổn định” sau $I$ vòng; giá trị qua các vòng:" (hiện dần)
    - hiển thị (hiện dần): $$\begin{aligned}&I\le\textstyle\prod_s\lvert\mathcal A(s)\rvert,\\&\tD{v_{\pi^{(i+1)}}}\ge\tD{v_{\pi^{(i)}}},\\&\tD{v_{\pi^{(i+1)}}}\ne\tD{v_{\pi^{(i)}}}\ \ (i+1\lt I)\\&\tC{\pi^{(0)}},\tC{\pi^{(1)}},\tC{\pi^{(2)}}=\pi_{\mathrm{nh}},\pi_{\mathrm{ch}},\tC{\pi_1}\\&I=3\le4\end{aligned}$$
    - chồng lớp:
      - hình: `policy-lattice-path-base.svg` (rộng 660 px)
      - hình: `policy-lattice-path-l1.svg` (rộng 660 px) (hiện dần)
      - hình: `policy-lattice-path-l2.svg` (rộng 660 px) (hiện dần)
- **Số đếm:** xem mục 4; trần 40 (trang "Hội tụ: …" có hình; chốt G1).
- **Ghi chú diễn giả:** Mỗi vòng chưa dừng thỏa giả thiết của định lý cải thiện, và chặt ở trạng thái đổi hành động nhờ quy tắc giữ khi hòa; nên các chính sách qua các vòng đôi một khác nhau, và chỉ có hữu hạn chính sách tất định (Mệnh đề 04.17). Ngân sách $I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$ để thuật toán không dừng trước với nhãn "chưa chứng nhận". Trên hình, mỗi mũi tên đi lên và sang phải. Bỏ quy tắc giữ khi hòa thì vòng lặp có thể không dừng: trừ chi phí $\tfrac{25}2$ vào mọi thưởng, $\pi_1$ và luôn nhanh hòa ở Nóng, và quy tắc đổi khi hòa cho $\pi_1\to$ luôn nhanh $\to\pi_1\to\cdots$. **Nguồn:** ghi chú bài giảng Bài 04, Mệnh đề 04.17. (≈ 121 âm tiết)
- **Lý do:** bước 8 (điều kiện dừng có giả thiết quyết định trên mặt trang). **Mục tiêu:** 5. **Liên kết:** ← cài đặt; → tính tối ưu.
- **Quyết định:** sửa `L04-D05` cũ (thêm giả thiết phá hòa, hình đường đi). Vòng 1: mệnh đề viết theo toàn bài E6 (tăng chặt); dòng "Lưu ý" về phá hòa chuyển xuống ghi chú diễn giả để giữ trần (câu hỏi cho tác giả về ví dụ $c=\tfrac{25}2$). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): hiển thị thêm hai dòng $\pi^{(0)},\pi^{(1)},\pi^{(2)}=\pi_{\mathrm{nh}},\pi_{\mathrm{ch}},\pi_1$; $I=3\le4$.

#### `L04-4-11` Tính đúng: chính sách ổn định là tối ưu
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="lap-chinh-sach"`.
- **Mặt trang:**
  - "**Định lý.** MDP hữu hạn, $\tB\gamma<1$, $\tC\pi$ tất định và **ổn định** (stable policy):"
  - hiển thị: $$\tD{Q_{v_\pi}}(s,\tC{\pi(s)})=\max_a\tD{Q_{v_\pi}}(s,a)\ \ \forall s\ \ (\Leftrightarrow\ \tC{\pi'}=\tC\pi)\qquad\Longrightarrow\qquad \tD{v_\pi}(s)=\max_a\tD{Q_{v_\pi}}(s,a)\ \ \forall s$$
  - "(a) $\tD{v_\pi}$ thỏa phương trình tối ưu; (b) chính sách đó tối ưu;"
  - "(c) mệnh đề trước có chính sách ổn định: phương trình tối ưu có nghiệm."
  - "**Ý nghĩa:** $\tC{\pi_1}$ ổn định:" (hiện dần)
  - hiển thị (hiện dần): $$\max\{\tfrac{11}4,\tfrac72\}=\tfrac72=\tD{v_{\pi_1}}(\mathrm M),\qquad \max\{\tfrac52,-10\}=\tfrac52=\tD{v_{\pi_1}}(\mathrm N)$$
- **Số đếm:** xem mục 4; trần 50 (trang "Hội tụ: …" không hình; chốt G1).
- **Ghi chú diễn giả:** chính sách ổn định (stable policy) là chính sách mà phép cải thiện không đổi (Định nghĩa 04.16); với quy tắc phá hòa, đó đúng là lúc thuật toán trả nhãn "ổn định". Phần (c) là điều Bài 03 chỉ dẫn nguồn: nay nó được chứng minh bằng lặp chính sách. Tập chính sách gồm cả chính sách ngẫu nhiên, nhưng một chính sách tất định là đủ. Luôn chậm không ổn định, vì $Q(\mathrm M,\mathrm{nh})=3>2$. Phần (b) và (c) cùng cho một chính sách tất định tối ưu. Dòng thay số lấy từ vòng 3 của vết chạy. Thứ tự đi một chiều: mệnh đề dừng hữu hạn cho một chính sách ổn định, rồi định lý này cho nghiệm của phương trình tối ưu. (≈ 160 âm tiết)
- **Lý do:** bước 8 (tính đúng của kết quả trả về). **Mục tiêu:** 4, 5. **Liên kết:** ← dừng hữu hạn; → ý tưởng chứng minh.
- **Quyết định:** sửa `L04-D02b`, `L04-D04`, `L04-D04b` cũ (gộp chính sách ổn định, giá trị tối ưu, phương trình tối ưu vào một định lý; định nghĩa ổn định nằm trong giả thiết).

#### `L04-4-12` Ý tưởng chứng minh: dừng hữu hạn và tồn tại chính sách tối ưu
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị: $$\begin{aligned}&\tC{\pi^{(i+1)}}(s)\ne\tC{\pi^{(i)}}(s)\Rightarrow d(s)\gt 0\Rightarrow\tD{v_{\pi^{(i+1)}}}(s)\gt\tD{v_{\pi^{(i)}}}(s);&&\\&\quad\tD{v_{\pi^{(j)}}}\le\tD{v_{\pi^{(i)}}},\ \tD{v_{\pi^{(j)}}}\ne\tD{v_{\pi^{(i)}}}\ (j\lt i)\Rightarrow\tC{\pi^{(j)}}\ne\tC{\pi^{(i)}}\Rightarrow I\le\textstyle\prod_s\lvert\mathcal A(s)\rvert&&(1)\\&\max_a\tD{Q_{v_\pi}}(s,a)=\tD{Q_{v_\pi}}(s,\tC{\pi(s)})=\tD{v_\pi}(s)\ \ \forall s&&(2)\\&\tD{v_\pi}=\max_a\tD{Q_{v_\pi}}\Rightarrow T_{\pi'}\tD{v_\pi}\le\tD{v_\pi}\ \forall\tC{\pi'}\Rightarrow\tD{v_{\pi'}}\le\tD{v_\pi}\ \forall\tC{\pi'}\Rightarrow\tD{v_\pi}=\tD{v_*}&&(3)\end{aligned}$$
  - danh sách đánh số:
    - "Giữ khi hòa: chỗ đổi có $d(s)\gt 0$, nên tăng chặt; không gặp lại."
    - "Chính sách ổn định thỏa phương trình tối ưu."
    - "Cải thiện, chiều ngược: mọi $\tC{\pi'}$ có $d\le0$."
- **Số đếm:** xem mục 4; trần 50 (trang ý tưởng chứng minh; chốt G1). Không còn chữ Việt trong `\text{}`.
- **Ghi chú diễn giả:** Chuỗi đi một chiều. Dòng (1): mọi tập hành động khác rỗng nên có chính sách đầu $\pi^{(0)}$; mỗi vòng chưa dừng tăng chặt giá trị ở một trạng thái nhờ giữ khi hòa, và không giảm ở trạng thái nào; nên các chính sách đôi một khác nhau, và vì chỉ có hữu hạn chính sách tất định, thuật toán tới một chính sách ổn định. Dòng (2): ổn định cho cực đại bằng giá trị nhìn trước của hành động đang chọn, và giá trị đó bằng $v_\pi(s)$ vì $v_\pi=T_\pi v_\pi$. Dòng (3): $v_\pi=\max_aQ_{v_\pi}$ cho $T_{\pi'}v_\pi\le v_\pi$ với mọi $\pi'$, tức lợi một bước $d\le0$; định lý cải thiện theo chiều ngược cho $v_{\pi'}\le v_\pi$, nên $v_\pi=v_*$ và $\pi$ tối ưu, khớp Định lý 03.17. Không bước nào giả thiết trước $v_*$ tồn tại hay dùng định lý Banach. **Nguồn:** ghi chú bài giảng Bài 04, chứng minh Mệnh đề 04.17 và Định lý 04.18. (≈ 154 âm tiết)
- **Lý do:** NT6, TB28 Đ8; ý tưởng chứng minh của cả mệnh đề dừng hữu hạn và định lý tối ưu (vòng 1, toàn bài E24, mạch 4), xếp theo chiều chứng minh: dừng → ổn định → tối ưu → tồn tại; chuỗi không vòng quanh (chốt G1, rủi ro 2). **Mục tiêu:** 4. **Liên kết:** ← định lý; → chi phí trên CartPole.
- **Quyết định:** sửa `L04-E05b`, `L04-E05c` cũ (chứng minh tồn tại chuyển từ lặp giá trị sang lặp chính sách, sửa lỗi vòng quanh tr. 9 của deck nguồn). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): dòng (3) tự đủ: $v_\pi=\max_aQ_{v_\pi}\Rightarrow T_{\pi'}v_\pi\le v_\pi\Rightarrow v_{\pi'}\le v_\pi$; mục 3 "Cải thiện, chiều ngược".

#### `L04-4-13` Hội tụ và chi phí: LẶP-CHÍNH-SÁCH trên CartPole
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="lap-chinh-sach"`.
- **Mặt trang:**
  - "Mỗi vòng giải hệ rồi cải thiện; sáu vòng:"
  - hiển thị: $$n=324,\ m=2:\quad 6\bigl(\tfrac23n^3+n^2m\bigr)\approx6\,(2{,}3\cdot10^7+2\cdot10^5)\approx1{,}4\cdot10^8$$
  - hai cột:
    - chồng lớp:
      - hình: `pi-changes-cartpole-deck.svg` (rộng 600 px)
    - chồng lớp:
      - hình: `cartpole-return-slide.svg` (rộng 540 px) (hiện dần)
  - "**Lưu ý:** chệch do gộp ô: tối ưu cho MDP 324 ô, không cho CartPole liên tục." (hiện dần)
- **Số đếm:** xem mục 4; trần 40 (trang "Hội tụ …" có hình; chốt G1).
- **Ghi chú diễn giả:** Chặn của mệnh đề dừng hữu hạn tăng theo hàm mũ của $n$, nhưng số vòng thật nhỏ hơn rất nhiều: ba vòng trên xe đua, sáu vòng trên CartPole rời rạc hóa. Vòng đầu đổi hơn một nửa số ô; vòng 6 không đổi ô nào, và đó là phép kiểm "ổn định". Trên 100 lượt trong môi trường liên tục, chính sách tìm được giữ cột trung bình 343,4 bước, sai số chuẩn 9,2. Gộp trạng thái làm mất tính Markov, nên chính sách chỉ tối ưu cho MDP 324 ô (Tình huống 04.2). **Nguồn:** ghi chú bài giảng Bài 04, Tình huống 04.1, 04.2; notebook thực hành Bài 04, mục 6–8. (≈ 114 âm tiết)
- **Lý do:** bước 8 (chi phí mỗi vòng, số vòng đo được, kết quả của ứng dụng `L04-4-03`). **Mục tiêu:** 5. **Liên kết:** ← ý tưởng chứng minh; → câu hỏi.
- **Quyết định:** sửa `L04-F05b` cũ (số đo của notebook). Tiêu đề có "Hội tụ" để dùng trần của trang hội tụ (dàn ý D12 "Chi phí mỗi vòng"). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): gắn `cartpole-return-slide.svg` thay dòng 343,4/43,6; hiển thị chi phí sáu vòng $\approx1{,}4\cdot10^8$ với $n=324$, $m=2$. Vòng 3 deck (2026-12-25): Lưu ý nêu "chệch do gộp ô".

#### `L04-4-14` Câu hỏi: cải thiện từ $\pi_2$
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="lap-chinh-sach"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** $\tC{\pi_2}$: chậm ở Mát, nhanh ở Nóng, $\tD{v_{\pi_2}}=(2;-10)$. Tham lam cho chính sách nào?"
  - `ol type="A"`:
    - "$\tC{\pi_1}$"
    - "luôn chậm"
    - "$\tC{\pi_2}$, không đổi"
  - "**Lời giải:** B." (hiện dần)
  - bảng (hiện dần; ô lớn nhất mỗi hàng in đậm):

    | $\tD{Q_V}$ | chậm | nhanh |
    |---|---:|---:|
    | Mát | $\mathbf2$ | $0$ |
    | Nóng | $\mathbf{-1}$ | $-10$ |

- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** trung bình trạng thái kế là $\tfrac12\cdot2+\tfrac12\cdot(-10)=-4$. $Q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot2=2$, $Q(\mathrm M,\mathrm{nh})=2+\tfrac12\cdot(-4)=0$, $Q(\mathrm N,\mathrm{ch})=1-2=-1$, $Q(\mathrm N,\mathrm{nh})=-10$. Phương án A chọn theo phần thưởng tức thời. Phương án C bỏ phần thưởng, chỉ so giá trị trạng thái kế: ở Nóng, kết thúc cho 0 lớn hơn $-4$. Định lý cải thiện cho $v_{\pi_{\mathrm{ch}}}\ge(2;-1)$; giá trị thật là $(2;2)$. (≈ 110 âm tiết)
- **Lý do:** "Câu hỏi:" của mạch (NT33, bảng 1.9; câu tự kiểm tra 1 của ghi chú §4). **Mục tiêu:** 3, 4. **Liên kết:** ← chi phí; → bài tập.
- **Quyết định:** thêm. Lệch dàn ý: D13 hỏi vòng đầu từ chọn đều, trùng câu (a) của Bài tập 04.4 ở trang sau; câu hỏi đổi sang $\pi_2$ (mục 7, lệch 8).

#### `L04-4-15` Bài tập: lặp chính sách từ chọn đều
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="lap-chinh-sach"`.
- **Mặt trang:**
  - "Xe đua, $\tB\gamma=\tfrac12$, $\tD{v_{\pi_{\mathrm{deu}}}}=(\tfrac{24}{17};-\tfrac{84}{17})$."
  - `ol type="a"`:
    - "Tính $\tD{Q_V}$ theo $\tD{v_{\pi_{\mathrm{deu}}}}$ và chính sách tham lam."
    - "Kiểm giả thiết của định lý cải thiện; so chặn dưới với hiệu thật."
    - "Từ chính sách tham lam ở (a), chạy lặp chính sách tới khi dừng."
  - "Bài tập 04.4, ghi chú bài giảng."
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** bài kiểm một lần cải thiện từ chính sách ngẫu nhiên và việc đọc chặn dưới của định lý. Gợi ý: ở các cặp sang Mát hay Nóng mỗi khả năng một nửa, trung bình trạng thái kế là $-\tfrac{30}{17}$; phần (c) dùng lại bảng chạy tay. Kết quả để đối chiếu: tham lam là luôn chậm, ba lần đánh giá. Bài 04.11, 04.12, 04.13 của tệp bài tập cũng thuộc mạch này. (≈ 90 âm tiết)
- **Lý do:** bước 10. **Mục tiêu:** 3, 4. **Liên kết:** ← câu hỏi; → mạch 5.
- **Quyết định:** sửa `L04-C07`, `L04-C07b` cũ (bài mới 04.4; lời giải không lên trang). Ý của `L04-D06`, `L04-D06b` (kết luận dừng từ bảng gần đúng) thành dòng 2 của `L04-4-09`.

**Thời lượng mạch 4:** tiêu đề 0,5; bài toán 1,5; ví dụ 1,5; ứng dụng 1,5; định lý 2,5; ý tưởng chứng minh 2,5; ý tưởng 2,5; listing 2,5; chạy tay 3; cài đặt 1,5; dừng hữu hạn 2; ổn định là tối ưu 2; tồn tại 2; CartPole 1,5; câu hỏi 1,5; bài tập 0,5 → 29 phút.

### Mạch 5. Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ

`#/5`, `data-mach="cai-tien"`, `data-bai-toan="2"`, 15 trang, 28 phút. Ghi chú `## 5.` và Bài tập 04.5, 04.6. Cải tiến của bài toán 2, vòng rút gọn (`data-thuat-toan="lap-gia-tri"`), có chạy tay ba lượt vì Bài 05 và Bài 11 dùng lại.

**Dòng dẫn (cho người viết, không lên trang):** mạch gộp cải thiện vào từng lượt quét bằng toán tử Bellman tối ưu, chứng minh toán tử đó co, dựng lặp giá trị, đặt hai thuật toán vào khung lặp chính sách tổng quát, rồi bỏ yêu cầu quét đủ bằng một lịch cập nhật.

**Câu chuyện.** Vòng 2 của lặp chính sách cần 9 lượt để đánh giá luôn chậm, nhưng chính sách tham lam theo bảng đã là $\pi_1$ từ lượt 1. Thay kỳ vọng theo $\pi$ bằng cực đại theo hành động cho toán tử $T_*$; phép cực đại không tuyến tính, nhưng hai cực đại cách nhau không quá hiệu lớn nhất, nên $T_*$ vẫn co với hệ số $\gamma$. Lặp giá trị chỉ đổi dòng quét của đánh giá lặp, và chặn phần dư cho ngưỡng dừng như cũ. Hai thuật toán là hai đầu của một trục: đánh giá đến hội tụ hay đúng một lượt trước mỗi lần cải thiện. Cuối cùng, mỗi bước chỉ cần cập nhật một trạng thái, miễn lịch chọn mỗi trạng thái vô hạn lần; lịch bỏ sót Nóng hội tụ về $\tfrac83$ thay cho $\tfrac72$.

**Thứ tự trên deck:** `L04-5-00` → … → `L04-5-14` (mã giữ nguyên ở vòng 1).

#### `L04-5-00` Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ (điểm vào mạch 5)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-5"`.
- **Mặt trang:** `span.strand-number` "5."; h2 "Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ"; `p.strand-keys` "tính co của toán tử Bellman tối ưu · hội tụ của lặp giá trị và ngưỡng dừng theo phần dư · đánh giá một phần xen kẽ cải thiện · lịch cập nhật qua mỗi trạng thái vô hạn lần · chi phí của lặp chính sách so với lặp giá trị".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: cải thiện sau mỗi lượt quét, hay sau mỗi trạng thái, vẫn hội tụ về giá trị tối ưu, vì toán tử Bellman tối ưu cũng co. Thừa hưởng: lặp chính sách, sự tồn tại nghiệm của phương trình tối ưu, chặn phần dư. Đầu ra: lặp giá trị với ngưỡng dừng, khung lặp chính sách tổng quát, điều kiện hội tụ của lịch cập nhật. (≈ 95 âm tiết)
- **Lý do:** NT-RL-18. Tên "Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ" (điều phối viên chốt) dùng đúng như nhau ở h2, nhãn khối 5 của sơ đồ neo, `p.strand-keys` và "Nội dung". **Mục tiêu:** khung. **Liên kết:** ← bài tập mạch 4; → giới hạn của lặp chính sách.
- **Quyết định:** sửa `L04-E00` cũ.
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "toán tử Bellman tối ưu · tính co của $T_*$ · lặp chính sách tổng quát · quy hoạch động bất đồng bộ · lịch cập nhật".

#### `L04-5-01` Ý tưởng: cải thiện ngay trong lượt quét
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="lap-gia-tri"`.
- **Mặt trang:**
  - hai cột:
    - "Lặp chính sách, vòng 2: quét 9 lượt đánh giá luôn chậm; tham lam ra $\tC{\pi_1}$ từ lượt 1."
    - chồng lớp:
      - hình: `pi-vs-vi-sweeps-deck.svg` (rộng 730 px)
  - hiển thị: $$\tD{V_0}=(-\tfrac23;-10):\ \max\bigl\{\tD{Q_V}(\mathrm M,\mathrm{ch}),\tD{Q_V}(\mathrm M,\mathrm{nh})\bigr\}=\max\bigl\{\tfrac23,-\tfrac23\bigr\}=\tfrac23$$
  - "**Lặp giá trị** (value iteration): cực đại ngay trong lượt." (hiện dần)
  - hiển thị (hiện dần): $$\tD{V_1}=(\tfrac23;-\tfrac53):\ \max\bigl\{\tA1+\tB{\tfrac12}\cdot\tfrac23,\ \tA2+\tB{\tfrac12}\bigl(\tfrac12\cdot\tfrac23-\tfrac12\cdot\tfrac53\bigr)\bigr\}=\max\bigl\{\tfrac43{}_{\,\mathrm{ch}},\tfrac74{}_{\,\mathrm{nh}}\bigr\}$$
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Giới hạn của lặp chính sách, bằng số: nếu thay giải hệ bằng đánh giá lặp khởi động từ $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$, thì lặp $T_{\pi_{\mathrm{ch}}}$ cần 9 lượt để sai số tới $(2;2)$ dưới $0{,}01$. Hàng dưới của hình: chính sách tham lam theo bảng đã là $\pi_1$ từ lượt 1 và không đổi ở tám lượt còn lại; tám lượt đó chỉ làm chính xác giá trị của một chính sách sẽ bị bỏ. Ý tưởng: thay kỳ vọng theo $\pi$ bằng cực đại theo hành động ngay trong lượt quét. Khác đánh giá lặp ở chỗ chọn hành động trong lúc quét. Ở dòng lượt 2, $-\tfrac12=\tfrac12\cdot\tfrac23+\tfrac12\cdot(-\tfrac53)$ là giá trị kế trung bình khi chọn nhanh ở Mát. **Nguồn:** ghi chú bài giảng Bài 04, §5.1. (≈ 126 âm tiết)
- **Lý do:** bước 9 rồi bước 5 (giới hạn có số mở vòng mới; một cập nhật tính tay). **Mục tiêu:** 4. **Liên kết:** ← tiêu đề mạch; → toán tử $T_*$.
- **Quyết định:** gộp `L04-E01`, `L04-E01b` cũ (giới hạn có số và hình; mục 7, lệch 7). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): câu dẫn "Lặp chính sách, vòng 2 …" đặt cạnh hình; viết trung bình $-\tfrac12$ ra trong hiển thị. Vòng 3 deck (2026-12-25): nhãn ch/nh cho hai giá trị trong cực đại của $V_1$.

#### `L04-5-02` Toán tử Bellman tối ưu (Bellman optimality operator)
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-thuat-toan="lap-gia-tri"`.
- **Mặt trang:**
  - "**Định nghĩa.**"
  - hiển thị: $$(T_*\tD V)(s)=\underbrace{\max_{a}}_{(1)}\ \underbrace{\tD{Q_V}(s,a)}_{(2)}$$
  - chú giải: "(1) hành động tốt nhất · (2) nhìn trước"
  - "**Trực quan.** $T_*$ là cải thiện tham lam rồi một lượt $T_\pi$; từ $\tD{v_{\pi_{\mathrm{nh}}}}$, tham lam là luôn chậm:"
  - hiển thị: $$T_*\tD V=T_{\pi_{\mathrm{ch}}}\tD V=\bigl(\tfrac23;-\tfrac53\bigr)$$
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** thành phần (1) chọn hành động ở bước đầu; thành phần (2) là giá trị nhìn trước của trang lặp chính sách, theo bảng $V$. Phương trình tối ưu viết gọn là $V=T_*V$. Thay số từ $v_{\pi_{\mathrm{nh}}}$: ở Mát $\max\{\tfrac23,-\tfrac23\}=\tfrac23$, ở Nóng $\max\{-\tfrac53,-10\}=-\tfrac53$. Định lý chính sách ổn định là tối ưu đã cho nghiệm $v_*$ của phương trình tối ưu, nên $v_*$ là điểm bất động của $T_*$; tính duy nhất cần tính co ở trang sau (Định nghĩa 04.20). (≈ 135 âm tiết)
- **Lý do:** bước 4 ở vòng rút gọn (toán tử của cải tiến; NT31 công thức trung tâm của mạch, thay số, "Trực quan."). **Mục tiêu:** 1, 4. **Liên kết:** ← ý tưởng; → tính co.
- **Quyết định:** sửa `L04-E03` cũ (thêm nhãn số hạng, thay số; mục 7, lệch 7).

#### `L04-5-03` Ý tưởng chứng minh: tính co của $T_*$
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị (`aligned`, ba dòng, nhãn cuối dòng): $$\begin{aligned}&\bigl\lvert\max_af(a)-\max_ag(a)\bigr\rvert\le\max_a\lvert f(a)-g(a)\rvert&&\text{(1)}\\&\lvert\tD{Q_U}(s,a)-\tD{Q_V}(s,a)\rvert\le\tB\gamma\lVert U-V\rVert_\infty&&\text{(2)}\\&\lVert T_*U-T_*V\rVert_\infty\le\tB\gamma\lVert U-V\rVert_\infty\quad(0\le\tB\gamma<1)&&\text{(3)}\end{aligned}$$
  - hình: `max-gap-deck.svg` (rộng 800 px, cạnh danh sách, cao khoảng 370 px; vẽ lại trên xe đua ở Mát: $f=\tD{Q_{V_1}}(\mathrm M,\cdot)=(\tfrac43;\tfrac74)$, $g=\tD{Q_{V_0}}(\mathrm M,\cdot)=(\tfrac23;-\tfrac23)$ trên hai hành động chậm, nhanh; ngoặc "$\tfrac{13}{12}$" giữa $\max f$ và $\max g$, ngoặc "$\tfrac{29}{12}$" ở nhanh, vạch "$\gamma\lVert V_1-V_0\rVert_\infty=\tfrac{25}6$"; thêm dấu $a^\star$ ở hành động đạt $\max f$ và mũi tên từ vạch $\max f$ xuống $g(a^\star)$ nhãn "$\le\max g$"; không lớp; mục "Hình cần vẽ")
  - `ol` (số thứ tự trùng nhãn dòng):
    - "Hai hàm bất kỳ."
    - "Thưởng triệt tiêu; xác suất cộng lại không quá 1."
    - "Áp (1) với $f=\tD{Q_U}(s,\cdot)$, $g=\tD{Q_V}(s,\cdot)$, rồi cực đại theo $s$."
  - "**Trực quan.** Hành động đạt cực đại đổi theo bảng: không có $P_\pi$ chung." (hiện dần)
- **Số đếm:** xem mục 4; trần 40 (trang ý tưởng chứng minh có hình; chốt G1). Nếu vượt: bỏ hình, trần 50.
- **Ghi chú diễn giả:** dòng (1): gọi $a^\star$ là hành động đạt $\max f$; $\max f-\max g\le f(a^\star)-g(a^\star)$, rồi đổi vai. Hình cho hai hàm đạt cực đại ở hai hành động khác nhau: khoảng cách hai vạch vẫn không vượt đoạn dài nhất. Dòng (2): hiệu hai giá trị nhìn trước là $\gamma$ nhân một trung bình của $U-V$ với trọng số không âm, tổng không quá 1. Dòng (3): áp (1) với $f=Q_U(s,\cdot)$, $g=Q_V(s,\cdot)$, rồi lấy cực đại theo $s$. Tính đơn điệu của $T_*$ có cùng lý do: $U\le V$ cho $Q_U\le Q_V$ (Mệnh đề 04.21). (≈ 140 âm tiết)
- **Lý do:** NT6, TB28 Đ8 (ba dòng trùng chứng minh của ghi chú), Đ9 (ý tự giải thích về bước không dùng lại được thành dòng "Trực quan."; NT33). **Mục tiêu:** 1. **Liên kết:** ← toán tử; → thuật toán.
- **Quyết định:** sửa `L04-E03b` cũ (phát biểu thành ba dòng ý tưởng chứng minh).

#### `L04-5-04` Thuật toán: LẶP-GIÁ-TRỊ
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="lap-gia-tri"`, `data-vai="cai-tien"`, `class="listing"`.
- **Mặt trang:**
  - "Chỉ dòng quét đổi: cực đại thay kỳ vọng."
  - "**Đầu vào:** MDP hữu hạn ($p$), $\tB\gamma\lt 1$, bảng đầu, ngưỡng $\eta=(1-\tB\gamma)\varepsilon$, ngân sách $K$."
  - "**Đầu ra:** bảng, chính sách tham lam, phần dư, số lượt, nhãn dừng."
  - listing:
    ```
    LẶP-GIÁ-TRỊ(p, γ, V₀, η, K)
    →V ← V₀;  k ← 0
    →lặp:
    →→Q(s, a) ← Σ p(s′, r | s, a)·[r + γ·V(s′)],  mọi (s, a)  ▷ nhìn trước
    →→W(s) ← maxa Q(s, a);  πV(s) ← a đầu tiên đạt max  ▷ cực đại thay Σa π(a | s)·Q(s, a)
    →→Δ ← ‖W − V‖∞  ▷ phần dư Δ*(V) = ‖T*V − V‖∞
    →→nếu Δ ≤ η: trả (V, πV, Δ, k), "đạt ngưỡng"  ▷ V sai số ≤ ε; πV chưa chứng nhận
    →→nếu k = K: trả (V, πV, Δ, k), "hết ngân sách, chưa đạt ngưỡng"
    →→V ← W;  k ← k + 1
    ```
- **Số đếm:** xem mục 4; trần 40 (chữ trong `pre` không tính).
- **Ghi chú diễn giả:** Lặp giá trị (value iteration). So với đánh giá lặp, hai dòng tô màu thay `QUÉT-ĐỒNG-BỘ`: tính giá trị nhìn trước của mọi cặp từ cùng bảng $V$, rồi lấy cực đại và ghi lại hành động đạt cực đại; khi hòa, chọn hành động có chỉ số nhỏ nhất. Phần dư Bellman tối ưu $\Delta_*(V)$ đo mức thay đổi sau một lượt. Bảng trả về, chính sách trích và phần dư cùng tính từ một bảng $V$; $\pi_V$ chỉ dùng để trích chính sách. Chi phí mỗi lượt vẫn $O(n^2m)$, cộng phép cực đại. **Nguồn:** ghi chú bài giảng Bài 04, Thuật toán 04.22. (≈ 105 âm tiết)
- **Lý do:** bước 6 ở vòng rút gọn (chỉ tô dòng đổi). **Mục tiêu:** 4. **Liên kết:** ← tính co; → chạy tay.
- **Quyết định:** sửa `L04-E04` cũ (ngưỡng, ngân sách, nhãn dừng, chính sách trích). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): chú thích dòng trả: $\pi_V$ kém $v_*$ không quá $2\gamma\varepsilon/(1-\gamma)$ (phần đọc thêm). Vòng 3 deck (2026-12-25): rút chú thích dòng trả cho vừa khung.

#### `L04-5-05` Chạy tay: LẶP-GIÁ-TRỊ từ giá trị của luôn nhanh
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="lap-gia-tri"`.
- **Mặt trang:**
  - "**Nhắc lại:** $\tD{V_0}=\tD{v_{\pi_{\mathrm{nh}}}}$, $\tD{v_*}=(\tfrac72;\tfrac52)$; cặp (chậm; nhanh)."
  - bảng:
    - | $k$ | $\tD{V_k}$ | sai số | nhìn trước: $\tD{Q_V}(\mathrm M,\cdot)$ | $\tD{Q_V}(\mathrm N,\cdot)$ | cực đại: $\tD{V_{k+1}}$ | tham lam | $\Delta_*$ |
    - | $0$ | $(-\tfrac23;-10)$ | $\tfrac{25}2$ | $(\mathbf{\tfrac23};-\tfrac23)$ | $(\mathbf{-\tfrac53};-10)$ | $(\tfrac23;-\tfrac53)$ | luôn chậm | $\tfrac{25}3$ |
    - | $1$ | $(\tfrac23;-\tfrac53)$ | $\tfrac{25}6$ | $(\tfrac43;\mathbf{\tfrac74})$ | $(\mathbf{\tfrac34};-10)$ | $(\tfrac74;\tfrac34)$ | $\tC{\pi_1}$ | $\tfrac{29}{12}$ |
    - | $2$ | $(\tfrac74;\tfrac34)$ | $\tfrac74$ | $(\tfrac{15}8;\mathbf{\tfrac{21}8})$ | $(\mathbf{\tfrac{13}8};-10)$ | $(\tfrac{21}8;\tfrac{13}8)$ | $\tC{\pi_1}$ | $\tfrac78$ |
  - "$T_*$ co: phần dư giảm ít nhất nửa." (hiện dần)
  - hiển thị (hiện dần): $$\begin{aligned}&\eta=1:\ \Delta_*(\tD{V_2})=\tfrac78\le1\ \Rightarrow\ \lVert\tD{V_2}-\tD{v_*}\rVert_\infty\le2\cdot\tfrac78=\tfrac74\le\varepsilon=2\\&\pi_V=\tC{\pi_1}:\ \lVert\tD{v_*}-\tD{v_{\pi_V}}\rVert_\infty=0\le\tfrac{2\tB\gamma\varepsilon}{1-\tB\gamma}=4\end{aligned}$$
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Trung bình trạng thái kế của bảng hiện tại là $-\tfrac{16}3$, $-\tfrac12$, $\tfrac54$ ở ba hàng. Hàng đầu trùng một lượt đánh giá luôn chậm. Ở $k=1$, Mát: luôn chậm cho $\tfrac43$, cực đại chọn nhanh, $\tfrac74$; đó là chỗ lặp giá trị tách khỏi đánh giá luôn chậm. Cột sai số so với $v_*$ giảm một nửa mỗi lượt từ $k=2$. Dòng cuối kiểm tính co: $\tfrac{29}{12}\le\tfrac12\cdot\tfrac{25}3$, $\tfrac78\le\tfrac12\cdot\tfrac{29}{12}$. Với $\eta=0{,}005$, hàm `value_iteration` của ghi chú, chạy từ $v_{\pi_{\mathrm{nh}}}$, dừng ở $k=10$ với nhãn "đạt ngưỡng" và trả $\pi_1$; để sai số dưới $10^{-3}$, lặp giá trị cần 13 lượt. Dòng cuối chạm đủ bốn dòng của listing: nhìn trước, cực đại, phần dư, kiểm dừng và trả; với $\varepsilon=2$, bảng trả về là bảng của lượt 2, chưa nhận $\tD{V_3}$. Chính sách tham lam theo $\tD{V_2}$ là $\pi_1$, trùng chính sách tối ưu, nên mất mát bằng 0, dưới chặn $2\gamma\varepsilon/(1-\gamma)=4$. **Nguồn:** ghi chú bài giảng Bài 04, Ví dụ 04.10. (≈ 162 âm tiết)
- **Lý do:** bước 6 (chạy tay ngay sau listing; ví dụ chung). **Mục tiêu:** 4. **Liên kết:** ← listing; → bảo đảm khi dừng.
- **Quyết định:** sửa `L04-E02` cũ (ba lượt trên xe đua thay mô hình hai trạng thái; đặt ngay sau listing). Nguồn: ghi chú Ví dụ 04.10. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): dòng cuối là ví dụ "chưa chứng nhận": $\eta=1$, trả $V_2$, sai số $\tfrac74\le2$, $\pi_V=\pi_1$. Vòng 3 deck (2026-12-25): dòng kết thành khối công thức: $\Delta_*(V_2)=\tfrac78\le1$, sai số $\tfrac74\le2$, $\pi_V=\pi_1$, mất mát $0\le4$. Sửa độ chính xác v5 (2026-12-25): dòng 1 viết chặn "$\le2\cdot\tfrac78=\tfrac74$" thay dấu bằng.

#### `L04-5-06` Hội tụ: lặp giá trị và điều kiện dừng
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="lap-gia-tri"`.
- **Mặt trang:**
  - "**Hệ quả.** MDP hữu hạn, $\tB\gamma\lt 1$, lặp $T_*$ từ mọi bảng đầu:"
  - "(a) $\tD{v_*}$ là điểm bất động duy nhất: chính sách ổn định cho $\tD{v_\pi}=T_*\tD{v_\pi}$; co nên duy nhất;"
  - hiển thị: $$\text{(b)}\ \lVert\tD{V_k}-\tD{v_*}\rVert_\infty\le\tB\gamma^k\lVert\tD{V_0}-\tD{v_*}\rVert_\infty;\quad \text{(c)}\ \lVert\tD V-\tD{v_*}\rVert_\infty\le\frac{\Delta_*(\tD V)}{1-\tB\gamma}$$
  - hai cột:
    - "(b), (c): như đánh giá lặp, chỉ cần tính co."
    - hiển thị (hiện dần): $$\begin{aligned}&\text{(b)}\ \tB{\tfrac12}\cdot\tfrac{25}2=\tfrac{25}4\ge\tfrac{25}6\\&\text{(c)}\ 2\cdot\tfrac{29}{12}=\tfrac{29}6\ge\tfrac{25}6\end{aligned}$$
    - chồng lớp:
      - hình: `vi-bounds-slide.svg` (rộng 580 px) (hiện dần)
- **Số đếm:** xem mục 4; trần 50 (trang "Hội tụ: …" không hình; chốt G1). Phần (a) là dòng chữ để không có chữ Việt trong `\text{}`.
- **Ghi chú diễn giả:** (a) theo hai đường: hai điểm bất động của một ánh xạ co trùng nhau; hoặc định lý Banach cho đúng một điểm bất động, và định lý chứng nhận của Bài 03 cho nó bằng $v_*$. (b), (c) lặp chứng minh của đánh giá lặp với $T_*$ thay $T_\pi$ (Hệ quả 04.23). Nên ngưỡng $\eta=(1-\gamma)\varepsilon$ cho sai số của bảng không quá $\varepsilon$. Chính sách tham lam theo bảng đó có chặn riêng, $v_*-\tfrac{2\gamma\varepsilon}{1-\gamma}$, ở phần đọc thêm của ghi chú; trên CartPole chặn đó là $1{,}55$, trong khi chính sách trích thật sự tối ưu ở mọi ô. **Nguồn:** ghi chú bài giảng Bài 04, Hệ quả 04.23. (≈ 110 âm tiết)
- **Lý do:** bước 8 ở vòng rút gọn (bảo đảm có giả thiết, thay số từ chạy tay). **Mục tiêu:** 5. **Liên kết:** ← chạy tay; → so sánh.
- **Quyết định:** sửa `L04-E05`, `L04-E07` cũ (gộp hội tụ và điều kiện dừng; chứng minh tồn tại đã chuyển sang `L04-4-12`). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): gắn `vi-bounds-slide.svg`; bỏ dòng Ý nghĩa, thay số (b), (c) thành hai dòng; (a) nêu "chính sách ổn định cho $v_\pi=T_*v_\pi$".

#### `L04-5-07` So sánh lặp chính sách và lặp giá trị
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="lap-gia-tri"`.
- **Mặt trang:**
  - bảng:
    - |  | Một vòng | Dừng | Bảo đảm | Chính sách |
    - | Lặp chính sách | giải hệ $\tfrac23n^3$ + cải thiện | “ổn định”, hữu hạn vòng | chính sách tối ưu | đã chứng nhận |
    - | Lặp giá trị | một lượt $O(n^2m)$ | $\Delta_*\le\eta$ | sai số $\le\varepsilon$ | chưa chứng nhận |
  - hai cột:
    - "CartPole, sáu vòng so với 736 lượt:"
    - hiển thị: $$\begin{aligned}&n=324,\ m=2,\ \tB\gamma=0{,}99\\&6\bigl(\tfrac23n^3+n^2m\bigr)\approx1{,}4\cdot10^8\\&736\,n^2m\approx1{,}5\cdot10^8\end{aligned}$$
    - chồng lớp:
      - hình: `value-plane-paths-deck.svg` (rộng 650 px)
- **Số đếm:** xem mục 4; trần 60 (trang so sánh).
- **Ghi chú diễn giả:** Trên hình, lặp chính sách nhảy giữa giá trị của các chính sách; lặp giá trị đi qua các bảng không phải giá trị của chính sách nào, rồi tới $v_*$. Trên xe đua: ba lần đánh giá so với 13 lượt để sai số dưới $10^{-3}$. Mỗi vòng của lặp chính sách đắt hơn một lượt của lặp giá trị, nhưng số vòng nhỏ hơn nhiều. Trên CartPole rời rạc hóa với $\gamma=0{,}99$, một vòng gồm một lần giải hệ $324\times324$, còn lặp giá trị cần 736 lượt; chặn số lượt với phần dư đầu bằng 1 cho 917. Hai thuật toán trả cùng chính sách trên cả hai mô hình. **Nguồn:** ghi chú bài giảng Bài 04, Nhận xét 04.24; notebook thực hành Bài 04, mục 6.6, 7.2, 7.4. (≈ 131 âm tiết)
- **Lý do:** NT15, TB25 (bảng so sánh hai phương pháp trên cùng tiêu chí và cùng số liệu). **Mục tiêu:** 5. **Liên kết:** ← bảo đảm; → khung chung.
- **Quyết định:** thêm (Nhận xét 04.24; cột so sánh của `L04-G02` cũ chuyển về đây và về `L04-6-04`). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 3 deck (2026-12-25): chi phí CartPole thành khối công thức ba dòng; bỏ fragment kết.

#### `L04-5-08` Lặp chính sách tổng quát
- **Dữ liệu:** `data-buoc="cai-tien"`.
- **Mặt trang:**
  - "**Định nghĩa.** Lặp chính sách tổng quát (generalized policy iteration): xen kẽ đánh giá một phần với cải thiện."
  - hai cột:
    - chồng lớp:
      - hình: `gpi-axis-slide.svg` (rộng 600 px)
    - listing:
      ```
      TỔNG-QUÁT-ℓ(p, γ, V₀, π⁽⁰⁾, ℓ, K)
      →V ← V₀;  π ← π⁽⁰⁾  ▷ xe đua: V₀ = vnh
      →với k = 1, …, K:
      →→π ← CẢI-THIỆN-THAM-LAM(V, π)  ▷ Q: n²m
      →→V ← maxa Q  ▷ = T*V, dùng lại Q
      →→lặp ℓ − 1 lần: V ← TπV  ▷ n², thay giải hệ
      →trả (π, V)  ▷ sau K vòng
      →▷ ℓ = 2: luôn chậm, (2/3; −5/3) → (4/3; 3/4); π₁
      →▷ m = 2: 13·2 = 26; 7·3 = 21; 5·4 = 20 (×n²)
      →▷ ℓ = 1: lặp giá trị; ℓ → ∞: lặp chính sách
      ```
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Lặp chính sách tổng quát giữ cặp chính sách, bảng; đánh giá đưa bảng lại gần $v_\pi$ bằng một hay nhiều lượt $T_\pi$ ở một số trạng thái, cải thiện đặt chính sách tham lam theo bảng ở một số trạng thái (Định nghĩa 04.25). Mã giả là lặp chính sách cải biên của phần đọc thêm. Lặp giá trị ở đầu trái trục, vì một lượt $T_*$ bằng một lần cải thiện rồi một lượt $T_\pi$; lặp chính sách ở đầu phải. Ở giữa, mỗi vòng $\ell$ lượt đánh giá. Trên xe đua, $\ell=1,2,3$ cần 13, 7, 5 vòng, 13, 14, 15 lượt. Trong mã giả, lượt đầu của mỗi vòng dùng lại $Q$ của bước cải thiện nên trùng một lượt $T_*$; còn lại $\ell-1$ lượt $T_\pi$. Với $m=2$, một lượt cực đại tốn $2n^2$, một lượt $T_\pi$ tốn $n^2$: $13\cdot2=26$, $7\cdot3=21$, $5\cdot4=20$ đơn vị $n^2$. **Nguồn:** ghi chú bài giảng Bài 04, Định nghĩa 04.25 và phần đọc thêm. (≈ 162 âm tiết)
- **Lý do:** bước 9 (cải tiến dạng khung; không thuật toán mới, không `data-thuat-toan`). **Mục tiêu:** 4. **Liên kết:** ← so sánh; → bỏ yêu cầu quét đủ.
- **Quyết định:** sửa `L04-F04` cũ (hình trục ba điểm). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): gắn `gpi-axis-slide.svg`; Định nghĩa theo Định nghĩa 04.25 (độ chính xác v2); thêm listing TỔNG-QUÁT-ℓ với dòng đổi tô. Vòng 3 deck (2026-12-25): mã giả theo ghi chú: lượt đầu dùng lại $Q$ (= $T_*V$), $\ell-1$ lượt $T_\pi$, dừng sau $K$ vòng; chú thích vết xe đua $\ell=2$ và chi phí 26/21/20. Sửa độ chính xác v5 (2026-12-25): dòng khởi tạo ghi "xe đua: $V_0=v_{\mathrm{nh}}$".

#### `L04-5-09` Quy hoạch động bất đồng bộ (asynchronous dynamic programming)
- **Dữ liệu:** `data-buoc="cai-tien"`.
- **Mặt trang:**
  - "Thay 736 lượt × 324 ô: mỗi bước đổi một ô $\sigma_t$ do **lịch cập nhật** (update schedule) chọn:"
  - hiển thị: $$\tD{V_{t+1}}(\sigma_t)\leftarrow(T\tD{V_t})(\sigma_t),\quad T\in\{T_*,T_\pi\};\qquad \tD{V_{t+1}}(s)=\tD{V_t}(s)\ \ (s\ne\sigma_t)$$
  - hai cột:
    - chồng lớp:
      - hình: `schedule-grid-deck.svg` (rộng 800 px)
    - "Mỗi ô gán vô hạn lần: hội tụ; gán trước ô cần."
- **Số đếm:** xem mục 4; trần 30 (có hình). Bước tính tay ($\sigma_0=\mathrm M$ từ bảng 0: $\max\{1,2\}=2$; rồi Nóng: $\max\{\tfrac32,-10\}=\tfrac32$) nằm trên dải "tại chỗ" của hình, không chép lên chữ (NT30).
- **Ghi chú diễn giả:** $\sigma_t$ là trạng thái được cập nhật ở bước $t$; lịch $\sigma_0,\sigma_1,\dots$ là một dãy trạng thái bất kỳ (Thuật toán 04.26). Bước tính tay nằm trên dải "tại chỗ": từ bảng 0, Mát nhận $\max\{1,2\}=2$, rồi Nóng nhận $\max\{\tfrac32,-10\}=\tfrac32$. Lịch quét lần lượt mọi trạng thái cho đúng cập nhật tại chỗ của mạch 3; lịch cũng có thể ưu tiên trạng thái có phần dư lớn hay chỉ các trạng thái tác tử gặp khi tương tác. Một bước tốn $O(nm)$ với mô hình đặc. Lịch không giảm số trạng thái phải lưu. Lịch bất kỳ vẫn hội tụ khi mỗi trạng thái được cập nhật vô hạn lần. **Nguồn:** ghi chú bài giảng Bài 04, Thuật toán 04.26. (≈ 121 âm tiết)
- **Lý do:** bước 9 (vòng rút gọn trên hai trang: giới hạn có số, một dòng cập nhật, một bước tính tay; mục 7, lệch 9). **Mục tiêu:** 5. **Liên kết:** ← GPI; → điều kiện hội tụ.
- **Quyết định:** sửa `L04-F03` cũ (thêm giới hạn có số và một bước tay; listing thành một dòng hiển thị). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): câu "Lợi: gán trước ô cần, như quét ngược dãy năm ô." đặt cạnh hình; alt theo nhãn mới. Vòng 3 deck (2026-12-25): "Ý nghĩa: gán trước ô cần; lịch bất kỳ vẫn hội tụ." Sửa độ chính xác v5 (2026-12-25): câu kết kèm điều kiện "mỗi ô gán vô hạn lần" (Định lý 04.27).

#### `L04-5-10` Hội tụ: quy hoạch động bất đồng bộ
- **Dữ liệu:** `data-buoc="danh-gia"`.
- **Mặt trang:**
  - hai cột:
    - "**Định lý.** MDP hữu hạn, $\tB\gamma\lt 1$, $T=T_*$ hay $T_\pi$."
    - "Mỗi trạng thái **vô hạn lần**: hội tụ về điểm bất động."
    - "**Ý tưởng chứng minh.** Ô vừa gán lệch $\le\tB\gamma$ lần lệch lớn nhất; đoạn phủ đủ: cả bảng."
    - chồng lớp:
      - hình: `async-skip-deck.svg` (rộng 720 px)
  - hiển thị (hiện dần): $$\begin{aligned}&\tD V(\mathrm N)=0:\quad \tD V(\mathrm M)\leftarrow\max\{\tA1+\tfrac12\tD V(\mathrm M),\ \tA2+\tfrac14\tD V(\mathrm M)\}\\&\to\ x=\tfrac83\ \ \bigl(\tA2+\tfrac14x=x\bigr),\qquad \tfrac83\ne\tfrac72\end{aligned}$$
- **Số đếm:** xem mục 4; trần 40 (trang "Hội tụ: …" có hình; chốt G1).
- **Ghi chú diễn giả:** Chia lịch thành các khối, mỗi khối cập nhật mọi trạng thái ít nhất một lần; khối hữu hạn vì mỗi trạng thái xuất hiện vô hạn lần. Một bước không làm tăng sai số lớn nhất, vì thành phần vừa ghi có sai số không quá $\gamma$ lần sai số cũ; sau một khối, sai số giảm ít nhất $\gamma$ lần (Định lý 04.27). Phản ví dụ: với $V(\mathrm N)=0$ mãi, dãy ở Mát là $0, 2, \tfrac52, \tfrac{21}8,\dots$, tiến tới nghiệm của $V=2+\tfrac14V$, tức $\tfrac83$: hội tụ, nhưng về một số sai. **Nguồn:** ghi chú bài giảng Bài 04, Định lý 04.27, Ví dụ 04.11. (≈ 103 âm tiết)
- **Lý do:** bước 8 ở vòng rút gọn (giả thiết quyết định in đậm trên mặt trang, phản ví dụ khi bỏ nó). **Mục tiêu:** 5. **Liên kết:** ← bất đồng bộ; → câu hỏi.
- **Quyết định:** sửa `L04-F03b` cũ (hình mới, phản ví dụ của ghi chú Ví dụ 04.11). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): hiển thị hai dòng, thêm $x=\tfrac83$ từ $2+\tfrac14x=x$; alt theo nhãn mới.

#### `L04-5-11` Câu hỏi: lịch cập nhật
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp:
    - "**Câu hỏi:** Lịch nào **không** thỏa giả thiết định lý?"
  - danh sách đánh số:
    - "Nóng ở bước $2^k$; Mát ở bước khác."
    - "Mát, Mát, Nóng, lặp lại."
    - "Luân phiên 1 000 bước, rồi chỉ Mát."
  - "**Lời giải:** c: Nóng chỉ hữu hạn lần." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Giả thiết của định lý chỉ đòi mỗi trạng thái xuất hiện vô hạn lần, không đòi đều nhau hay từ đầu. Phương án a cập nhật Nóng ngày càng thưa nhưng vô hạn lần, nên vẫn thỏa giả thiết. Phương án b cập nhật Mát gấp đôi Nóng, mỗi khối dài ba bước. Phương án c: định lý không còn bảo đảm hội tụ; nói chung $V(\mathrm N)$ dừng ở một giá trị khác $v_*(\mathrm N)$, và Mát hội tụ về nghiệm ứng với giá trị đó, như ví dụ chỉ chọn Mát. **Nguồn:** ghi chú bài giảng Bài 04, Định lý 04.27, Ví dụ 04.11. (≈ 105 âm tiết)
- **Lý do:** "Câu hỏi:" của mạch (NT33, bảng 1.9). **Mục tiêu:** 5. **Liên kết:** ← hội tụ bất đồng bộ; → bài tập.
- **Quyết định:** sửa `L04-F06`, `L04-F06b` cũ (bài tập lịch bỏ sót thành câu hỏi trắc nghiệm; dàn ý E13). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-5-12` Bài tập: lặp giá trị với $\gamma=0{,}9$
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="lap-gia-tri"`.
- **Mặt trang:**
  - "Xe đua, $\tB\gamma=0{,}9$, $\tD{v_*}=(15{,}5;14{,}5)$; cần bảng có sai số $\le0{,}1$."
  - danh sách đánh số:
    - "Chọn ngưỡng cho lặp giá trị từ bảng 0."
    - "Chạy `value_iteration` của ghi chú: số lượt khi dừng, sai số thật; so với chặn số lượt."
    - "Vì sao chặn phần dư ở đây bằng đúng sai số thật?"
  - "Bài tập 04.5, ghi chú bài giảng."
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** Bài kiểm việc chọn ngưỡng từ sai số cho phép và đọc chặn số lượt. Gợi ý cho (c): chứng minh quy nạp rằng từ lượt 1, bảng bằng $v_*$ trừ cùng một số ở cả hai trạng thái, rồi xét giá trị nhìn trước của từng hành động. Kết quả để đối chiếu: ngưỡng $0{,}01$; thuật toán dừng trước chặn số lượt. Bài 04.9, 04.14, 04.15 của tệp bài tập dùng cùng kiến thức. **Nguồn:** ghi chú bài giảng Bài 04, Bài tập 04.5. (≈ 85 âm tiết)
- **Lý do:** bước 10. **Mục tiêu:** 4, 5. **Liên kết:** ← câu hỏi; → bài tổng hợp.
- **Quyết định:** thêm. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-5-13` Bài tập tổng hợp: chi phí mỗi bước đổi chính sách tối ưu
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "Xe đua, $\tB\gamma=\tfrac12$; mọi phần thưởng trừ chi phí $c=13$, kể cả khi vào Quá nhiệt."
  - bảng:
    - |  | chậm | nhanh |
    - | Mát | $\tA{-12}$ | $\tA{-11}$ |
    - | Nóng | $\tA{-12}$ | $\tA{-23}$ |
  - danh sách đánh số:
    - "Tính $\tD{v_{\pi_1}}$, $\tD{Q_{v_{\pi_1}}}$ và một bước cải thiện."
    - "Chạy lặp chính sách tới khi dừng; nêu chính sách và giá trị tối ưu."
    - "Giải thích bằng độ dài của lượt."
- **Số đếm:** xem mục 4; trần 60 (trang bài tập; lời giải ở trang sau).
- **Ghi chú diễn giả:** Bài tổng hợp dùng giá trị nhìn trước, định lý cải thiện, lặp chính sách và định lý ổn định là tối ưu trên cùng xe đua. Bảng phần thưởng đặt theo cùng bố cục với bảng của ví dụ xe đua. Gợi ý: với $\pi_1$, cộng hai phương trình Bellman để tìm trung bình trạng thái kế trước. **Nguồn:** ghi chú bài giảng Bài 04, Bài tập 04.6. (≈ 69 âm tiết)
- **Lý do:** NT-RL-10, mục "Example and exercise slides" (mỗi cụm chính có một bài với lời giải trên mặt trang); bài tổng hợp cuối mạch có thuật toán cuối cùng cần đến. **Mục tiêu:** 3, 4. **Liên kết:** ← bài tập 04.5; → lời giải.
- **Quyết định:** thêm (dàn ý E15). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

#### `L04-5-14` Bài tập tổng hợp: chi phí mỗi bước, lời giải
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "**Lời giải:**"
  - bảng:
    - | vòng | $\tC\pi$ | $\tD V$ | $\tD{Q_V}(\mathrm M,\cdot)$ | $\tD{Q_V}(\mathrm N,\cdot)$ | cải thiện |
    - | $1$ | $\tC{\pi_1}$ | $(-\tfrac{45}2;-\tfrac{47}2)$ | $(-\tfrac{93}4;\mathbf{-\tfrac{45}2})$ | $(-\tfrac{47}2;\mathbf{-23})$ | luôn nhanh | (hiện dần)
    - | $2$ | luôn nhanh | $(-\tfrac{67}3;-23)$ | $(-\tfrac{139}6;\mathbf{-\tfrac{67}3})$ | $(-\tfrac{70}3;\mathbf{-23})$ | ổn định | (hiện dần)
  - "Vòng 2: cực đại mỗi cặp $\tD{Q_V}(s,\cdot)$ bằng $\tD V(s)$, tức $\tD V=T_*\tD V$." (hiện dần)
  - "**Kết luận:** luôn nhanh tối ưu, $\tD{v_*}=(-\tfrac{67}3;-23)$: mỗi bước tốn ít nhất 11, kết thúc sớm có lợi." (hiện dần)
- **Số đếm:** xem mục 4; trần 40 (trang có "Lời giải:").
- **Ghi chú diễn giả:** Vòng 1: với $\pi_1$, cộng hai phương trình cho trung bình trạng thái kế $-23$, nên $v_{\pi_1}=(-11-\tfrac{23}2;\ -12-\tfrac{23}2)$. Ở Nóng, nhanh cho $-23>-\tfrac{47}2$: đổi sang nhanh. Vòng 2: với luôn nhanh, $v(\mathrm N)=-23$ và $v(\mathrm M)=-11+\tfrac12(\tfrac12v(\mathrm M)-\tfrac{23}2)$, cho $-\tfrac{67}3$. Hành động đang chọn đạt cực đại ở cả hai trạng thái: ổn định, nên tối ưu. Kiểm tra lại: bỏ sót chi phí khi vào Quá nhiệt cho $Q(\mathrm N,\mathrm{nh})=-10$ và kết luận sai. **Nguồn:** ghi chú bài giảng Bài 04, Bài tập 04.6, lời giải. (≈ 81 âm tiết)
- **Lý do:** lời giải trên mặt trang của bài tổng hợp (NT-RL-10; mỗi bước suy luận một hàng, kết luận ngắn). **Mục tiêu:** 3, 4. **Liên kết:** ← đề; → mạch 6.
- **Quyết định:** thêm. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

**Thời lượng mạch 5:** tiêu đề 0,5; ý tưởng 2; toán tử 2; ý tưởng chứng minh 2,5; listing 2; chạy tay 2,5; hội tụ 2; so sánh 1,5; GPI 2; bất đồng bộ 2; hội tụ bất đồng bộ 2; câu hỏi 1,5; bài tập 04.5 0,5; đề 04.6 1; lời giải 04.6 4 → 28 phút.

### Mạch 6. Tổng kết

`#/6`, `data-mach="tong-ket"`, 9 trang, 12 phút. Ghi chú `## Tóm tắt chương`, câu hỏi ôn cuối chương, `## Hướng dẫn đọc thêm và tài liệu tham khảo`. NT15, TB32, NT-RL-9; hiện dần được dùng (NT-RL-15(c)). Không khái niệm mới. Bài tổng hợp có lời giải đã ở cuối mạch 5 (`L04-5-13`, `L04-5-14`).

**Dòng dẫn (cho người viết, không lên trang):** mạch đặt lại sơ đồ neo với bảo đảm và giới hạn của từng khối, trả lời câu hỏi trung tâm có điều kiện, gom bảng kết quả và bảng phương pháp (bảo đảm, giới hạn), rồi câu hỏi tự kiểm tra, bài tập về nhà và tài liệu.

**Câu chuyện.** Sơ đồ neo trở lại, mỗi khối có một thẻ bảo đảm và một thẻ giới hạn mở khối kế. Câu hỏi trung tâm có bốn câu trả lời, mỗi câu kèm giả thiết: lặp toán tử đánh giá, đồng bộ hay tại chỗ, cho $v_\pi$ khi $\gamma<1$; lặp chính sách với đánh giá chính xác và giữ khi hòa dừng ở chính sách tối ưu; lặp giá trị cho bảng có sai số không quá $\varepsilon$; lịch bất đồng bộ hội tụ khi mọi trạng thái được cập nhật vô hạn lần. Mọi thuật toán đọc $p$ ở mỗi phép cập nhật; Bài 05 bỏ giả thiết đó.

**Thứ tự trên deck:** `L04-6-00` → … → `L04-6-08` (vòng 1: thêm `6-02` câu trả lời; bảng phương pháp, bảo đảm, giới hạn ở `6-04`, `6-05`; mã đánh lại, mục 7, lệch 15).

#### `L04-6-00` Tổng kết (điểm vào mạch 6)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-6"`.
- **Mặt trang:** `span.strand-number` "6."; h2 "Tổng kết"; `p.strand-keys` "điểm bất động của toán tử Bellman · tính co và chặn sai số theo phần dư · định lý cải thiện chính sách và sự tồn tại của chính sách tối ưu · lặp giá trị và lặp chính sách tổng quát · điều kiện hội tụ của quy hoạch động bất đồng bộ".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: bốn phép lặp của bài trả lời câu hỏi trung tâm, mỗi câu trả lời kèm một giả thiết không được bỏ. Thừa hưởng: tính co của hai toán tử Bellman, định lý cải thiện, bốn thuật toán và bài tổng hợp. Việc của mạch: gom kết quả, bảo đảm và giới hạn của từng phương pháp. (≈ 80 âm tiết)
- **Lý do:** NT15, NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← lời giải bài tổng hợp `L04-5-14`; → vấn đề trung tâm.
- **Quyết định:** sửa `L04-G00` cũ.
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "điểm bất động · tính co · phần dư · cải thiện chính sách · lịch cập nhật".

#### `L04-6-01` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - hộp:
    - "**Câu hỏi:** Biết hàm động lực $p$, phép lặp nào tính $\tD{v_\pi}$ và tìm $\tC{\pi_*}$?"
  - chồng lớp:
    - hình: `anchor-chain-summary-base.svg` (rộng 830 px)
    - hình: `anchor-chain-summary-l1.svg` (rộng 830 px) (hiện dần)
    - hình: `anchor-chain-summary-l2.svg` (rộng 830 px) (hiện dần)
    - hình: `anchor-chain-summary-l3.svg` (rộng 830 px) (hiện dần)
    - hình: `anchor-chain-summary-l4.svg` (rộng 830 px) (hiện dần)
- **Số đếm:** xem mục 4; trần 60 (tiêu đề "Tổng kết: …"). `NOTECOPY` ở câu hỏi trung tâm theo luật (NT11, NT28). Mọi thẻ ≤ 5 âm tiết, định tính (TB32). Câu trả lời bằng chữ chuyển sang trang sau.
- **Ghi chú diễn giả:** Sơ đồ neo của mở đầu trở lại, mỗi khối kèm điều nó bảo đảm và giới hạn mở khối kế. Giải hệ và liệt kê của Bài 03 mở đánh giá lặp. Đánh giá lặp hội tụ về $v_\pi$ nhưng đọc giá trị cũ, nên có cập nhật tại chỗ. Tại chỗ chỉ cho $v_\pi$, nên có lặp chính sách. Lặp chính sách cho chính sách tối ưu nhưng đánh giá tới hội tụ ở mỗi vòng, nên có lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ. Mọi khối đọc hàm động lực ở mỗi phép cập nhật; đó là giới hạn của cả bài. **Nguồn:** ghi chú bài giảng Bài 04, Tóm tắt chương; sơ đồ mở đầu §1. (≈ 120 âm tiết)
- **Lý do:** NT11, TB32 (sơ đồ neo cuối có bảo đảm và giới hạn, mỗi giới hạn mở khối kế; mục 7, lệch 10). **Mục tiêu:** khung. **Liên kết:** ← tiêu đề mạch; → câu trả lời.
- **Quyết định:** gộp `L04-G01`, `L04-G06` cũ. Vòng 1: danh sách câu trả lời chuyển sang `L04-6-02`; hình đặc tả lại theo mạch 6 góp ý 6-01. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): cập nhật alt hình neo tổng kết theo nhãn mới.

#### `L04-6-02` Tổng kết: trả lời câu hỏi trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - "**Giả thiết:** MDP hữu hạn, $\tB\gamma\lt 1$, biết $p$."
  - "Tính $\tD{v_\pi}$ không giải hệ: đánh giá lặp, tại chỗ hội tụ." (hiện dần)
  - "Tìm $\tC{\pi_*}$:" (hiện dần)
  - danh sách:
    - "Lặp chính sách (giải hệ, giữ khi hòa): tối ưu; phương trình tối ưu có nghiệm." (hiện dần)
    - "Lặp giá trị: sai số $\le\varepsilon$, chưa chứng nhận." (hiện dần)
  - "Bất đồng bộ (cả hai), mỗi trạng thái vô hạn lần: hội tụ." (hiện dần)
- **Số đếm:** xem mục 4; trần 60 (tiêu đề "Tổng kết: …").
- **Ghi chú diễn giả:** Mỗi dòng một điều kiện. Mục 1 trả lời nửa đầu của câu hỏi: toán tử đánh giá co với hệ số $\gamma$, phần dư cho ngưỡng $\eta=(1-\gamma)\varepsilon$, và một bảng ghi đè có cùng điểm bất động. Mục 2 và 3 trả lời nửa sau: lặp chính sách dừng ở một chính sách ổn định, chính sách đó tối ưu, và phương trình tối ưu có nghiệm; lặp giá trị cho bảng gần $v_*$, còn chính sách tham lam theo bảng đó có chặn riêng ở phần đọc thêm. Mục 4: lịch bất kỳ hội tụ khi mỗi trạng thái xuất hiện vô hạn lần. **Nguồn:** ghi chú bài giảng Bài 04, Tóm tắt chương, câu hỏi trung tâm. (≈ 120 âm tiết)
- **Lý do:** NT11, rl-plan/CLAUDE.md (trang "Vấn đề trung tâm" của mạch tổng kết nêu câu trả lời có điều kiện của cả bài); vòng 1: thêm theo quyết định điều phối, đủ cả câu trả lời cho lặp giá trị (toàn bài, mạch 6). **Mục tiêu:** khung. **Liên kết:** ← sơ đồ neo; → bảng kết quả.
- **Quyết định:** thêm (vòng 1; bảng "điều kiện hội tụ" cũ bỏ, nội dung gộp vào cột "Bảo đảm" của `L04-6-04`, `L04-6-05`). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): "không giải hệ" ở vế tính $v_\pi$; bất đồng bộ đặt cho cả hai vế.

#### `L04-6-03` Tổng kết: kết quả chính
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - bảng:
    - | Kết quả | Giả thiết | Công thức |
    - | $T_\pi,T_*$ co | $\tB\gamma\lt 1$ | $\lVert TU-TV\rVert_\infty\le\tB\gamma\lVert U-V\rVert_\infty$ | (hiện dần)
    - | Phần dư chặn sai số | $\tB\gamma\lt 1$ | $\lVert\tD V-\tD{v_\pi}\rVert_\infty\le\lVert T_\pi\tD V-\tD V\rVert_\infty/(1-\tB\gamma)$ | (hiện dần)
    - | Lợi một bước ≤ lợi thật | $T_{\pi'}\tD{v_\pi}\ge\tD{v_\pi}$, $\tB\gamma\lt 1$ | $\tD{v_{\pi'}}-\tD{v_\pi}\ge T_{\pi'}\tD{v_\pi}-\tD{v_\pi}\ge0$ | (hiện dần)
    - | Số vòng $I$ ≤ số chính sách | giải hệ, giữ khi hòa | $I\le\prod_s\lvert\mathcal A(s)\rvert$: tăng chặt | (hiện dần)
    - | Ổn định thì tối ưu | $\tC\pi$ ổn định, $\tB\gamma\lt 1$ | $\tD{v_\pi}=T_*\tD{v_\pi}\Rightarrow\tD{v_\pi}=\tD{v_*}$; co: duy nhất | (hiện dần)
    - | Bất đồng bộ hội tụ | $\tB\gamma\lt 1$, mỗi ô vô hạn lần | $\tD{V_t}\to\tD v,\ \tD v=T\tD v$: co theo đoạn | (hiện dần)
  - "Hàng 5; $P_{\pi'}^k$: chuyển $k$ bước theo $\tC{\pi'}$." (hiện dần)
  - hiển thị (hiện dần): $$\begin{gathered}\tD{v_{\pi'}}-\tD{v_\pi}=\textstyle\sum_{k}\tB\gamma^kP_{\pi'}^k(T_{\pi'}\tD{v_\pi}-\tD{v_\pi})\\ \tD{v_\pi}=T_*\tD{v_\pi}\Rightarrow T_{\pi'}\tD{v_\pi}\le\tD{v_\pi}\ \forall\tC{\pi'}\Rightarrow\tD{v_{\pi'}}\le\tD{v_\pi}\ \forall\tC{\pi'}\Rightarrow\tD{v_*}=\textstyle\sup_{\pi'}\tD{v_{\pi'}}=\tD{v_\pi}\end{gathered}$$
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** Hàng 1 đến 5 là Mệnh đề 04.3 và 04.21, Hệ quả 04.7, Định lý 04.14, Mệnh đề 04.17, Định lý 04.18. Mỗi giả thiết có phản ví dụ trong bài: $\gamma=1$ với luôn chậm cho $V(\mathrm M)=1+V(\mathrm M)$ vô nghiệm; đổi $\pi_1$ sang chậm ở Mát làm giá trị giảm; bỏ quy tắc giữ khi hòa, lặp chính sách có thể đổi qua lại. Dòng "Cách khác" đi qua đẳng thức của định lý cải thiện thay cho định lý chứng nhận của Bài 03: $P_{\pi'}^k$ không âm, nên mọi lợi một bước không dương cho $v_{\pi'}\le v_\pi$; $v_*$ là cận trên đúng của mọi $v_{\pi'}$ (Định nghĩa 03.14), và cận đó đạt ở $\pi'=\pi$. Hàng 4 dựng chính sách ổn định; $T_*$ co (hàng 1), nên điểm bất động $v_*$ là duy nhất. **Nguồn:** ghi chú bài giảng Bài 04, Mệnh đề 04.3, Hệ quả 04.7, Định lý 04.14, Mệnh đề 04.17, Định lý 04.18, Mệnh đề 04.21, Định lý 04.27. (≈ 160 âm tiết)
- **Lý do:** bảng tổng kết `Kết quả | Giả thiết không được bỏ | Công thức` (rl-plan/CLAUDE.md, TB32); vòng 1: cột "Kết quả" mang nghĩa của ký hiệu, giả thiết hàng 4 là giả thiết của định lý (mạch 6 góp ý 6-02 cũ). **Mục tiêu:** 1, 3, 5. **Liên kết:** ← câu trả lời; → bảng phương pháp.
- **Quyết định:** sửa `L04-G01b` cũ (năm hàng, thêm cột giả thiết). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): hàng 1 thêm "$v_*$ duy nhất"; hàng 4 "Số vòng $I$ ≤ số chính sách"; thêm hàng "Bất đồng bộ hội tụ". Vòng 3 deck (2026-12-25): hàng 4 "tăng chặt"; hàng 5 "co: duy nhất"; hàng 6 "co theo đoạn"; bỏ "tất định"; "Hàng 5;" thay "Cách khác cho hàng 5".

#### `L04-6-04` Tổng kết: phương pháp, bảo đảm và giới hạn
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - bảng:
    - | Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn |
    - | Đánh giá lặp | nhìn trước: $\tD V\leftarrow T_\pi\tD V$, $O(n^2m)$ | $p,\tC\pi,\tB\gamma$ | $\Delta\le\eta\Rightarrow$ sai số $\le\tfrac{\eta}{1-\gamma}$ | đọc bảng cũ | (hiện dần)
    - | Tại chỗ | đọc giá trị mới | $p,\tC\pi,\tB\gamma$, thứ tự | cùng $\tD{v_\pi}$; thứ tự tốt ít lượt | chỉ đánh giá | (hiện dần)
    - | Lặp chính sách | $\tD V=\tD{v_\pi}$ ($\tfrac23n^3$), rồi tham lam theo $\tD{Q_V}$ | $p,\tB\gamma,\tC{\pi^{(0)}}$ | ổn định: tối ưu; hữu hạn vòng | đánh giá tới hội tụ | (hiện dần)
- **Số đếm:** xem mục 4; trần 60. Bảng sáu hàng đo vượt 60 (97), nên tách thành hai trang ba hàng theo chuỗi khối, cùng tiêu đề (mục 7, lệch 16).
- **Ghi chú diễn giả:** Sáu phương pháp theo thứ tự xuất hiện, trên hai trang; hai hàng đầu giải bài toán đánh giá, hàng sau giải bài toán điều khiển. Cột "Dữ liệu dùng" có $p$ ở mọi hàng: mọi phép cập nhật lấy kỳ vọng theo hàm động lực. Cột "Bảo đảm" ghi cả điều kiện dừng; ngưỡng $\eta=(1-\gamma)\varepsilon$. Bỏ quy tắc giữ khi hòa, với chi phí $\tfrac{25}2$ lặp chính sách đổi qua lại giữa $\pi_1$ và luôn nhanh. Tại chỗ bớt một bảng và, tùy thứ tự quét, cần ít lượt hơn. Giới hạn "đánh giá tới hội tụ" mở hàng đầu của trang sau. **Nguồn:** ghi chú bài giảng Bài 04, Hệ quả 04.5, Mệnh đề 04.11, Mệnh đề 04.17. (≈ 120 âm tiết)
- **Lý do:** bảng `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Điều kiện dừng` của rl-plan/CLAUDE.md, cột "Điều kiện dừng" thành "Bảo đảm" (ghi kèm điều kiện dừng) và thêm cột "Giới hạn" (NT-RL-14, TB32); gộp bảng `Phương pháp | Giả thiết không được bỏ | Kết luận` (quyết định điều phối vòng 1; mục 7, lệch 16). **Mục tiêu:** 2, 4, 5. **Liên kết:** ← kết quả; → ba phương pháp còn lại.
- **Quyết định:** gộp `L04-G02`, `L04-G02b` cũ (vòng 1). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): chi phí $O(n^2m)$, $\tfrac23n^3$; "tham lam theo $Q_V$"; tại chỗ "đọc giá trị mới". Vòng 3 deck (2026-12-25): Bảo đảm viết bằng phép kéo theo; tại chỗ "thứ tự tốt ít lượt"; giới hạn lặp chính sách "đánh giá tới hội tụ".

#### `L04-6-05` Tổng kết: phương pháp, bảo đảm và giới hạn
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - bảng:
    - | Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn |
    - | Lặp giá trị | cực đại nhìn trước: $\tD V\leftarrow T_*\tD V$, $O(n^2m)$ | $p,\tB\gamma,\tD{V_0}$ | $\Delta_*\le\eta\Rightarrow$ sai số $\le\tfrac{\eta}{1-\gamma}$ | mỗi lượt cực đại, $O(n^2m)$ | (hiện dần)
    - | Tổng quát | tham lam, rồi $T_\pi^\ell$: rẻ hơn $T_*$ $m$ lần | $p,\tB\gamma,\ell$ | $\ell=1$: lặp giá trị; $\ell\to\infty$: lặp chính sách | quét mọi trạng thái | (hiện dần)
    - | Bất đồng bộ | ô $\sigma_t$ do lịch chọn: $\tD V(\sigma_t)\leftarrow(T\tD V)(\sigma_t)$ | $p,\tB\gamma$, lịch | vô hạn lần: hội tụ | mỗi bước đọc $p$ | (hiện dần)
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** Ba phương pháp của mạch 5: lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ. Lặp giá trị dùng chặn phần dư với $T_*$; số lượt tăng như $\tfrac1{1-\gamma}$. Lặp giá trị chỉ có một lượng đánh giá cố định mỗi vòng; lặp chính sách tổng quát cho chọn $\ell$, nằm giữa lặp giá trị và lặp chính sách; hai đầu đã có bảo đảm. Bỏ "vô hạn lần" thì lịch chỉ chọn Mát cho $\tfrac83$ thay cho $\tfrac72$. Mọi bảo đảm thuộc MDP đã cho; trên CartPole rời rạc hóa, đó là mô hình 324 ô ước lượng từ mẫu. Hàng cuối nêu giới hạn của cả bài: mọi phép cập nhật đọc hàm động lực. **Nguồn:** ghi chú bài giảng Bài 04, Hệ quả 04.23, Định nghĩa 04.25, Định lý 04.27. (≈ 130 âm tiết)
- **Lý do:** phần sau của bảng phương pháp (tách vì trần 60). **Mục tiêu:** 4, 5. **Liên kết:** ← ba phương pháp đầu; → câu hỏi tự kiểm tra.
- **Quyết định:** thêm (vòng 1, tách từ bảng sáu hàng). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): $T_*$ bằng lời ("cực đại nhìn trước"), chi phí $O(n^2m)$; "ô $\sigma_t$ do lịch chọn". Vòng 3 deck (2026-12-25): Bảo đảm bằng phép kéo theo; giới hạn lặp giá trị "mỗi lượt cực đại, $O(n^2m)$"; tổng quát "rẻ hơn $T_*$ $m$ lần".

#### `L04-6-06` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp:
    - "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - danh sách đánh số:
    - "“Ổn định” và “đạt ngưỡng”: mỗi nhãn bảo đảm gì, cần giả thiết nào?" (hiện dần)
    - "$\tB\gamma=0{,}99$, $\varepsilon=0{,}01$: chọn $\eta$ nào? $\eta=0{,}01$ cho chặn nào?" (hiện dần)
    - "$\tB\gamma=1$: tính co và chặn phần dư hỏng ở đâu?" (hiện dần)
    - "Cần chứng nhận, $n$ rất lớn: chọn phương pháp nào? Không biết $p$ thì sao?" (hiện dần)
- **Số đếm:** xem mục 4; trần 60 (tiêu đề "Tổng kết: …").
- **Ghi chú diễn giả:** Lời giải. Câu 1: "ổn định" cho chính sách tối ưu khi đánh giá chính xác; "đạt ngưỡng" cho $\lVert V-v_*\rVert_\infty\le\varepsilon$ khi $\gamma<1$, không chứng nhận chính sách trích. Câu 2: $\eta=10^{-4}$; với $\eta=0{,}01$, chặn là $1$, gấp trăm lần $\varepsilon$. Câu 3: tính co cho hệ số $\gamma=1$, nên không còn co; chặn phần dư chia cho $1-\gamma=0$, nên phần dư nhỏ không cho chặn sai số, và "đạt ngưỡng" mất bảo đảm. Phản ví dụ luôn chậm: $V(\mathrm M)=1+V(\mathrm M)$ vô nghiệm. Câu 4: lặp chính sách cho chứng nhận "ổn định", nhưng mỗi vòng giải một hệ khoảng $\tfrac23n^3$ phép tính; lặp giá trị rẻ hơn mỗi lượt, nhưng chính sách tham lam chưa chứng nhận. Không biết $p$: không phương pháp nào của bài chạy được, vì mỗi lượt lấy kỳ vọng theo $p$. **Nguồn:** ghi chú bài giảng Bài 04, câu hỏi ôn cuối chương. (≈ 147 âm tiết)
- **Lý do:** NT15, rl-plan/CLAUDE.md (mở bằng "Câu hỏi: trả lời và nêu kết quả đã dùng.", 2–4 câu). Vòng 1: câu 3 cũ (lặp giá trị trùng đánh giá $\pi_1$) gần trùng Bài tập 04.5(c), thay bằng câu bỏ giả thiết $\gamma<1$ theo mạch 6 góp ý 6-05; chỗ dựa: cột giả thiết của `L04-6-03`, dòng "Lưu ý" của `L04-2-09`, đọc thêm của ghi chú. **Mục tiêu:** 4, 5. **Liên kết:** ← bảng phương pháp; → bài tập về nhà.
- **Quyết định:** sửa `L04-G07` cũ. Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`. Vòng 2 deck (2026-12-24): câu 3 gọi tên "tính co và chặn phần dư"; câu 4 thêm "Không biết $p$ thì sao?"; ghi chú có lời giải.

#### `L04-6-07` Bài tập về nhà
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - bảng:
    - | Mục | Tệp bài tập | Ghi chú bài giảng |
    - | 2. Đánh giá chính sách lặp | 04.7, **04.8(c)**, 04.10 | 04.1, 04.2 |
    - | 3. Cập nhật tại chỗ |  | 04.3 |
    - | 4. Lặp chính sách | **04.11(b)**, 04.12, 04.13 | 04.4 |
    - | 5. Lặp giá trị, tổng quát, bất đồng bộ | **04.9(c)**, 04.14, 04.15 | 04.5, 04.6 |
  - "Bài in đậm nên làm trước."
  - "Ghi chú bài giảng · Bài tập"
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** Mỗi bài nằm ở mạch cung cấp kiến thức cuối cùng nó cần. Ba câu in đậm nên làm trước: 04.8(c) chạy đánh giá lặp cho giá trị hành động của $\pi_1$ từ bảng 0; 04.11(b) chạy giả mã gốc với chi phí $\tfrac{25}2$ và chứng tỏ nó không dừng; 04.9(c) chạy hai lượt lặp giá trị cho giá trị hành động. Bài 04.15 là bài lập trình trên bài toán người đánh bạc. Các bài ở cột "Ghi chú bài giảng" có lời giải trong ghi chú. **Nguồn:** tệp bài tập Bài 04; ghi chú bài giảng Bài 04, Bài tập củng cố. (≈ 104 âm tiết)
- **Lý do:** NT15, rl-plan/CLAUDE.md (`Mục | Bài tập`, liên kết trình xem). Ba câu được nêu thay cho ba trang riêng (bản giao việc: chỉ thêm trang khi còn ngân sách; mạch 6 đã có 9 trang). **Mục tiêu:** 1–5. **Liên kết:** ← câu hỏi tự kiểm tra; → tài liệu.
- **Quyết định:** sửa `L04-G05` cũ (theo bảng mạch của tệp bài tập). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.
- **Sửa 2026-12-26 (NT-RL-18):** ô mạch 5 ghi "5. Lặp giá trị, tổng quát, bất đồng bộ" theo tên mạch mới.

#### `L04-6-08` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`.
- **Mặt trang:**
  - danh sách:
    - "Sutton và Barto (2018), *Reinforcement Learning: An Introduction*, chương 4."
    - "Szepesvári (2010), *Algorithms for Reinforcement Learning*, §2.3–2.4, Phụ lục A."
    - "Bertsekas (2020), *Rollout, Policy Iteration, and Distributed Reinforcement Learning*, chương 5."
    - "Klein và Abbeel, CS188 (xe đua); Golabi (1982), Rust (1987), Simão (2009)."
  - "Giới hạn chung: mọi phương pháp trên cần $p$. Bài tiếp theo"
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** Sutton và Barto chương 4 đi cùng thứ tự với bài: đánh giá lặp, cải thiện, lặp chính sách, lặp giá trị, bất đồng bộ, lặp chính sách tổng quát. Szepesvári cho các chứng minh tính co và định lý Banach; Bertsekas cho lặp giá trị bất đồng bộ. Singh và Yee (1994) cho chặn của chính sách tham lam ở phần đọc thêm. Ví dụ xe đua theo bài giảng MDP của CS188 (Klein và Abbeel). Ba ứng dụng ở trang ứng dụng của mạch mở đầu: Golabi, Kulkarni và Way (1982); Rust (1987); Simão và cộng sự (2009). Notebook thực hành Bài 04 chạy các thuật toán trên CartPole rời rạc hóa. **Nguồn:** ghi chú bài giảng Bài 04, Hướng dẫn đọc thêm và tài liệu tham khảo. (≈ 130 âm tiết)
- **Lý do:** NT15 (trang cuối, một dòng nối bài sau). **Mục tiêu:** khung. **Liên kết:** ← bài tập; → Bài 05.
- **Quyết định:** tách từ `L04-G05` cũ (phần tài liệu đọc). Vòng 1 deck (2026-12-24): sửa theo các nhận xét `nhan-xet-claude-mach*-2026-12-24-vong1.md`.

**Thời lượng mạch 6:** tiêu đề 0,5; vấn đề trung tâm 1,5; trả lời 1,5; kết quả 2; phương pháp, bảo đảm và giới hạn 1,5 + 1,5; câu hỏi tự kiểm tra 2; bài tập về nhà 1; tài liệu 0,5 → 12 phút.

## 4. Mật độ đo từng trang

Đo bằng `dem_mat_do.py` (hàm `syll`, `n_inl`, `words`, `svg_labels` của `tools/deck/deck_lint.py`) trên mục "Mặt trang" của tệp này, lúc 20:58 ngày 2026-12-24, sau vòng sửa 3:

```
L04-1-01 | (không đếm)
L04-1-02 |  40 = 36+4inl+0bảng+0hình | trần lint 40 luật 40 | disp 1 li 0 inl 4 |
L04-1-03 |  55 = 55+0inl+0bảng+0hình | trần lint 60 luật 60 | disp 0 li 0 inl 0 |
L04-1-04 |  27 = 27+0inl+0bảng+0hình | trần lint 60 luật 60 hình | disp 0 li 6 inl 0 |
L04-1-05 |  24 = 21+3inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 0 li 0 inl 3 |
L04-1-06 |  28 = 13+1inl+14bảng+0hình | trần lint 30 luật 30 hình | disp 1 li 0 inl 1 |
L04-1-07 |  23 = 23+0inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 0 li 0 inl 0 |
L04-1-08 |  38 = 35+3inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 3 |
L04-1-09 |  25 = 25+0inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 0 | LINE20 25 "Câu hỏi: Khi biết hàm động lực"
L04-2-00 | (không đếm)
L04-2-01 |  36 = 34+2inl+0bảng+0hình | trần lint 40 luật 40 | disp 2 li 0 inl 2 |
L04-2-02 |  30 = 27+3inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 1 li 0 inl 3 |
L04-2-03 |  28 = 25+3inl+0bảng+0hình | trần lint 40 luật 50 | disp 2 li 3 inl 3 |
L04-2-04 |  50 = 46+4inl+0bảng+0hình | trần lint 40 luật 50 | disp 2 li 0 inl 4 | VƯỢT-LINT
L04-2-05 |  22 = 19+3inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 1 li 0 inl 3 |
L04-2-06 |  28 = 24+4inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 4 |
L04-2-07 |  29 = 7+3inl+19bảng+0hình | trần lint 40 luật 40 | disp 1 li 0 inl 3 |
L04-2-08 |  30 = 29+1inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 1 |
L04-2-09 |  34 = 30+4inl+0bảng+0hình | trần lint 30 luật 40 hình | disp 2 li 0 inl 4 | VƯỢT-LINT
L04-2-10 |  22 = 4+2inl+16bảng+0hình | trần lint 30 luật 30 hình | disp 0 li 0 inl 2 |
L04-2-11 |  29 = 27+2inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 4 inl 2 |
L04-2-12 |  47 = 43+4inl+0bảng+0hình | trần lint 60 luật 60 | disp 0 li 3 inl 4 |
L04-3-00 | (không đếm)
L04-3-01 |  27 = 27+0inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 0 li 0 inl 0 |
L04-3-02 |  30 = 26+4inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 4 |
L04-3-03 |  29 = 15+3inl+11bảng+0hình | trần lint 40 luật 40 | disp 1 li 0 inl 3 |
L04-3-04 |  48 = 44+4inl+0bảng+0hình | trần lint 40 luật 50 | disp 2 li 0 inl 4 | VƯỢT-LINT
L04-3-05 |  26 = 25+1inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 0 li 0 inl 1 |
L04-3-06 |  26 = 22+4inl+0bảng+0hình | trần lint 40 luật 40 | disp 1 li 3 inl 4 |
L04-3-07 |  54 = 52+2inl+0bảng+0hình | trần lint 60 luật 60 | disp 0 li 3 inl 2 |
L04-4-00 | (không đếm)
L04-4-01 |  28 = 26+2inl+0bảng+0hình | trần lint 40 luật 40 | disp 1 li 0 inl 2 |
L04-4-02 |  27 = 24+3inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 0 li 0 inl 3 |
L04-4-03 |  30 = 6+0inl+24bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 0 |
L04-4-04 |  30 = 27+3inl+0bảng+0hình | trần lint 40 luật 40 | disp 2 li 0 inl 3 |
L04-4-05 |  35 = 31+4inl+0bảng+0hình | trần lint 30 luật 40 hình | disp 1 li 3 inl 4 | VƯỢT-LINT
L04-4-06 |  36 = 31+1inl+4bảng+0hình | trần lint 40 luật 40 | disp 2 li 0 inl 1 |
L04-4-07 |  29 = 26+3inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 3 |
L04-4-08 |  39 = 19+3inl+17bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 3 |
L04-4-09 |  37 = 34+3inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 3 |
L04-4-10 |  28 = 25+3inl+0bảng+0hình | trần lint 30 luật 40 hình | disp 1 li 0 inl 3 |
L04-4-11 |  47 = 43+4inl+0bảng+0hình | trần lint 40 luật 50 | disp 2 li 0 inl 4 | VƯỢT-LINT
L04-4-12 |  29 = 28+1inl+0bảng+0hình | trần lint 40 luật 50 | disp 1 li 3 inl 1 |
L04-4-13 |  30 = 28+2inl+0bảng+0hình | trần lint 30 luật 40 hình | disp 0 li 0 inl 2 |
L04-4-14 |  30 = 22+4inl+4bảng+0hình | trần lint 40 luật 40 | disp 0 li 3 inl 4 |
L04-4-15 |  48 = 44+4inl+0bảng+0hình | trần lint 60 luật 60 | disp 0 li 3 inl 4 |
L04-5-00 | (không đếm)
L04-5-01 |  29 = 27+2inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 1 li 0 inl 2 |
L04-5-02 |  29 = 26+3inl+0bảng+0hình | trần lint 40 luật 40 | disp 2 li 0 inl 3 |
L04-5-03 |  38 = 34+4inl+0bảng+0hình | trần lint 30 luật 40 hình | disp 1 li 3 inl 4 | VƯỢT-LINT
L04-5-04 |  36 = 32+4inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 4 |
L04-5-05 |  30 = 17+3inl+10bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 3 |
L04-5-06 |  49 = 46+3inl+0bảng+0hình | trần lint 40 luật 50 | disp 2 li 0 inl 3 | VƯỢT-LINT
L04-5-07 |  58 = 10+2inl+46bảng+0hình | trần lint 60 luật 60 hình | disp 0 li 0 inl 2 |
L04-5-08 |  30 = 30+0inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 0 li 0 inl 0 | LINE20 23 "Định nghĩa. Lặp chính sách tổn"
L04-5-09 |  25 = 24+1inl+0bảng+0hình | trần lint 30 luật 30 hình | disp 1 li 0 inl 1 |
L04-5-10 |  40 = 36+4inl+0bảng+0hình | trần lint 30 luật 40 hình | disp 1 li 0 inl 4 | VƯỢT-LINT
L04-5-11 |  40 = 39+1inl+0bảng+0hình | trần lint 40 luật 40 | disp 0 li 3 inl 1 |
L04-5-12 |  52 = 49+3inl+0bảng+0hình | trần lint 60 luật 60 | disp 0 li 3 inl 3 |
L04-5-13 |  50 = 42+4inl+4bảng+0hình | trần lint 60 luật 60 | disp 0 li 3 inl 4 |
L04-5-14 |  40 = 27+4inl+9bảng+0hình | trần lint 40 luật 40 | disp 0 li 0 inl 4 |
L04-6-00 | (không đếm)
L04-6-01 |  25 = 25+0inl+0bảng+0hình | trần lint 60 luật 60 hình | disp 0 li 0 inl 0 | LINE20 25 "Câu hỏi: Khi biết hàm động lực"
L04-6-02 |  60 = 56+4inl+0bảng+0hình | trần lint 60 luật 60 | disp 0 li 4 inl 4 |
L04-6-03 |  60 = 17+0inl+43bảng+0hình | trần lint 60 luật 60 | disp 1 li 0 inl 0 |
L04-6-04 |  59 = 0+0inl+59bảng+0hình | trần lint 60 luật 60 | disp 0 li 0 inl 0 |
L04-6-05 |  58 = 0+0inl+58bảng+0hình | trần lint 60 luật 60 | disp 0 li 0 inl 0 |
L04-6-06 |  59 = 55+4inl+0bảng+0hình | trần lint 60 luật 60 | disp 0 li 3 inl 4 |
L04-6-07 |  43 = 12+0inl+31bảng+0hình | trần lint 60 luật 60 | disp 0 li 0 inl 0 |
L04-6-08 |  53 = 51+2inl+0bảng+0hình | trần lint 60 luật 60 | disp 0 li 4 inl 2 |
trang 70 đếm 64 trung vị 30.0 vượt luật 0 vượt lint 8
```

- **Trung vị 30** trên 64 trang đếm (NT17: ≤ 30); 33 trang ≤ 30. Không trang nào vượt trần theo luật.
- **Các cờ `VƯỢT-LINT`** (`L04-2-04`, `L04-2-09`, `L04-3-04`, `L04-4-05`, `L04-4-11`, `L04-5-03`, `L04-5-06`, `L04-5-10`) đều là trang "Ý tưởng chứng minh: …", "Hội tụ: …" hay "Tính đúng: …" trong trần 50 (40 có hình) của NT-RL-15(b); lint chỉ áp 40/30, nên đây là báo sai theo chốt của bản giao việc.
- **`LINE20` ở `L04-1-09`, `L04-6-01`:** câu hỏi trung tâm chép nguyên văn từ ghi chú (NT11, `NOTECOPY` theo luật).
- **Ký hiệu nội dòng (TB11):** mọi trang ≤ 4.
- **`CELL6`:** không còn; ô `L04-6-07` ghi "5. Lặp giá trị, biến thể" như nhãn khối 5 (mục 8, điểm 7).
- **"hình thiếu":** không còn; ba hình mới đã vẽ. Nhãn mới của vòng 2 (mục "Hình cần vẽ") đều ≤ 5 âm tiết, trừ các nhãn đã tính vào số đếm.
- Số đếm dùng nhãn hình đã vẽ; khi vẽ lại hình hay thêm lớp, người viết deck đo lại bằng `deck_lint.py --course rl-plan`.


### 4.1 Đo lại sau vòng 1 deck (2026-12-24)

Đo bằng `deck_lint.py --counts` trên HTML sau vòng sửa 1 (mỗi dòng: tổng, âm tiết, công thức nội dòng, chữ trong bảng, nhãn dài, có hình, trần 60). Các cờ còn lại đều thuộc ngoại lệ đã nhận ở mục này (trần 50 trang chứng minh và hội tụ, 40 khi có hình; `NOTECOPY` ở `L04-1-04`).

```
9 lint finding(s) in 70 slides
mật độ: trung vị 30 (trần deck 30), 31/64 trang nội dung trên 30; công thức nội dòng: trung vị 3; trang có hình: 21, trung vị 29
mức độ: chặn bàn giao 0, nghiêm trọng 8, trung bình 1, nhẹ 0
L04-1-04 | NOTECOPY | nghiêm trọng | "Cập nhật tại chỗ và thứ tự quét"
L04-1-06 | NOTES150 | trung bình | 152 > 150
L04-2-04 | SYLL40 | nghiêm trọng | 45 > 40: n = 39 âm tiết + 6 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-3-04 | SYLL40 | nghiêm trọng | 46 > 40: n = 41 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-4-05 | FIG30 | nghiêm trọng | 35 > 30: n = 31 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-4-11 | SYLL40 | nghiêm trọng | 47 > 40: n = 43 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-5-03 | FIG30 | nghiêm trọng | 38 > 30: n = 34 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-5-06 | SYLL40 | nghiêm trọng | 49 > 40: n = 46 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-5-10 | FIG30 | nghiêm trọng | 39 > 30: n = 35 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-1-02 | 38 | 34 | 4 | 0 | 0 | - | - | Tiên quyết: phương trình Bellman kỳ vọng và tối ưu
L04-1-03 | 57 | 57 | 0 | 0 | 0 | - | có | Mục tiêu học tập
L04-1-04 | 27 | 27 | 0 | 0 | 0 | có | có | Nội dung
L04-1-05 | 24 | 21 | 3 | 0 | 0 | có | - | Bài toán: hai bài toán của quy hoạch động (dynamic programming)
L04-1-06 | 30 | 11 | 3 | 16 | 0 | có | - | Ví dụ: xe đua và phép nhìn trước một bước
L04-1-07 | 24 | 24 | 0 | 0 | 0 | có | - | Ứng dụng: MDP hữu hạn lập từ dữ liệu
L04-1-08 | 40 | 37 | 3 | 0 | 0 | - | - | Câu hỏi: liệt kê trên CartPole rời rạc hóa (discretization)
L04-1-09 | 15 | 12 | 3 | 0 | 0 | - | - | Vấn đề trung tâm
L04-2-01 | 36 | 34 | 2 | 0 | 0 | - | - | Tính $v_\pi$ không giải hệ: $v_\pi$ là điểm bất động
L04-2-02 | 30 | 26 | 4 | 0 | 0 | có | - | Tính đơn điệu và tính co của $T_\pi$
L04-2-03 | 38 | 31 | 7 | 0 | 0 | - | - | Ý tưởng chứng minh: tính co của $T_\pi$
L04-2-04 | 45 | 39 | 6 | 0 | 0 | - | - | Tính đúng: phần dư chặn sai số
L04-2-05 | 27 | 23 | 4 | 0 | 0 | có | - | Ý tưởng: lặp vế phải từ bảng 0
L04-2-06 | 29 | 25 | 4 | 0 | 0 | - | - | Thuật toán: ĐÁNH-GIÁ-LẶP
L04-2-07 | 29 | 7 | 3 | 19 | 0 | - | - | Chạy tay: ĐÁNH-GIÁ-LẶP trên $\pi_1$
L04-2-08 | 30 | 29 | 1 | 0 | 0 | - | - | Cài đặt: ĐÁNH-GIÁ-LẶP
L04-2-09 | 29 | 26 | 3 | 0 | 0 | có | - | Hội tụ: ĐÁNH-GIÁ-LẶP
L04-2-10 | 30 | 10 | 3 | 17 | 0 | có | - | Chi phí: ĐÁNH-GIÁ-LẶP
L04-2-11 | 28 | 26 | 2 | 0 | 0 | - | - | Câu hỏi: phần dư và sai số
L04-2-12 | 47 | 43 | 4 | 0 | 0 | - | có | Bài tập: ba lượt đánh giá lặp cho chọn đều
L04-3-01 | 28 | 28 | 0 | 0 | 0 | có | - | Ý tưởng: dùng ngay giá trị vừa tính
L04-3-02 | 30 | 26 | 4 | 0 | 0 | - | - | Thuật toán: ĐÁNH-GIÁ-TẠI-CHỖ
L04-3-03 | 29 | 11 | 5 | 13 | 0 | - | - | Chạy tay: hai lượt tại chỗ, Mát trước Nóng
L04-3-04 | 46 | 41 | 5 | 0 | 0 | - | - | Hội tụ: lượt quét tại chỗ
L04-3-05 | 29 | 28 | 1 | 0 | 0 | có | - | Thứ tự quét đổi tốc độ: dãy năm ô
L04-3-06 | 25 | 21 | 4 | 0 | 0 | - | - | Câu hỏi: lượt tại chỗ, Nóng trước Mát
L04-3-07 | 57 | 55 | 2 | 0 | 0 | - | có | Bài tập: tại chỗ theo thứ tự Nóng trước Mát
L04-4-01 | 29 | 27 | 2 | 0 | 0 | - | - | Bài toán: tìm chính sách tối ưu không cần liệt kê
L04-4-02 | 27 | 24 | 3 | 0 | 0 | có | - | Ví dụ: đổi hành động một bước
L04-4-03 | 30 | 6 | 0 | 24 | 0 | - | - | Ứng dụng: chính sách cho CartPole rời rạc hóa
L04-4-04 | 30 | 27 | 3 | 0 | 0 | - | - | Từ đổi một bước đến đổi hẳn: định lý cải thiện chính sách (policy improvement theorem)
L04-4-05 | 35 | 31 | 4 | 0 | 0 | có | - | Ý tưởng chứng minh: định lý cải thiện chính sách
L04-4-06 | 40 | 33 | 3 | 4 | 0 | - | - | Ý tưởng: tham lam theo giá trị nhìn trước
L04-4-07 | 22 | 18 | 4 | 0 | 0 | - | - | Thuật toán: LẶP-CHÍNH-SÁCH (policy iteration)
L04-4-08 | 38 | 15 | 6 | 17 | 0 | - | - | Chạy tay: LẶP-CHÍNH-SÁCH từ luôn nhanh
L04-4-09 | 38 | 35 | 3 | 0 | 0 | - | - | Cài đặt: LẶP-CHÍNH-SÁCH
L04-4-10 | 28 | 25 | 3 | 0 | 0 | có | - | Hội tụ: lặp chính sách dừng sau hữu hạn vòng
L04-4-11 | 47 | 43 | 4 | 0 | 0 | - | - | Tính đúng: chính sách ổn định là tối ưu
L04-4-12 | 27 | 25 | 2 | 0 | 0 | - | - | Ý tưởng chứng minh: dừng hữu hạn và tồn tại chính sách tối ưu
L04-4-13 | 29 | 27 | 2 | 0 | 0 | có | - | Hội tụ và chi phí: LẶP-CHÍNH-SÁCH trên CartPole
L04-4-14 | 29 | 21 | 4 | 4 | 0 | - | - | Câu hỏi: cải thiện từ $\pi_2$
L04-4-15 | 48 | 44 | 4 | 0 | 0 | - | có | Bài tập: lặp chính sách từ chọn đều
L04-5-01 | 10 | 10 | 0 | 0 | 0 | có | - | Ý tưởng: cải thiện ngay trong lượt quét
L04-5-02 | 29 | 26 | 3 | 0 | 0 | - | - | Toán tử Bellman tối ưu (Bellman optimality operator)
L04-5-03 | 38 | 34 | 4 | 0 | 0 | có | - | Ý tưởng chứng minh: tính co của $T_*$
L04-5-04 | 36 | 32 | 4 | 0 | 0 | - | - | Thuật toán: LẶP-GIÁ-TRỊ
L04-5-05 | 30 | 16 | 4 | 10 | 0 | - | - | Chạy tay: LẶP-GIÁ-TRỊ từ giá trị của luôn nhanh
L04-5-06 | 49 | 46 | 3 | 0 | 0 | - | - | Hội tụ: lặp giá trị và điều kiện dừng
L04-5-07 | 60 | 17 | 7 | 36 | 0 | có | có | So sánh lặp chính sách và lặp giá trị
L04-5-08 | 29 | 25 | 4 | 0 | 0 | có | - | Lặp chính sách tổng quát
L04-5-09 | 18 | 17 | 1 | 0 | 0 | có | - | Quy hoạch động bất đồng bộ (asynchronous dynamic programming)
L04-5-10 | 39 | 35 | 4 | 0 | 0 | có | - | Hội tụ: quy hoạch động bất đồng bộ
L04-5-11 | 39 | 38 | 1 | 0 | 0 | - | - | Câu hỏi: lịch cập nhật
L04-5-12 | 55 | 52 | 3 | 0 | 0 | - | có | Bài tập: lặp giá trị với $\gamma=0{,}9$
L04-5-13 | 50 | 42 | 4 | 4 | 0 | - | có | Bài tập tổng hợp: chi phí mỗi bước đổi chính sách tối ưu
L04-5-14 | 40 | 27 | 4 | 9 | 0 | - | - | Bài tập tổng hợp: chi phí mỗi bước, lời giải
L04-6-01 | 15 | 12 | 3 | 0 | 0 | có | có | Tổng kết: vấn đề trung tâm
L04-6-02 | 59 | 55 | 4 | 0 | 0 | - | có | Tổng kết: trả lời câu hỏi trung tâm
L04-6-03 | 46 | 8 | 3 | 35 | 0 | - | có | Tổng kết: kết quả chính
L04-6-04 | 59 | 0 | 0 | 59 | 0 | - | có | Tổng kết: phương pháp, bảo đảm và giới hạn
L04-6-05 | 52 | 0 | 0 | 52 | 0 | - | có | Tổng kết: phương pháp, bảo đảm và giới hạn
L04-6-06 | 59 | 53 | 6 | 0 | 0 | - | có | Tổng kết: câu hỏi tự kiểm tra
L04-6-07 | 40 | 12 | 0 | 28 | 0 | - | có | Bài tập về nhà
L04-6-08 | 55 | 54 | 1 | 0 | 0 | - | có | Tài liệu tham khảo
```

### 4.2 Đo lại sau vòng 2 deck (2026-12-24)

Đo bằng `deck_lint.py --counts` sau vòng sửa 2 (cùng cột như mục 4.1). Các cờ còn lại thuộc ngoại lệ đã nhận: trần 50 cho trang chứng minh và hội tụ, 40 khi có hình (`L04-2-04`, `L04-3-04`, `L04-4-05`, `L04-4-11`, `L04-5-03`, `L04-5-06`, `L04-5-10`); `NOTECOPY` ở `L04-1-04`; `SVGLABEL5` ở `L04-4-13` là nhãn trục của hình mới, chuyển người vẽ (`hinh/yeu-cau-deck-v2.md`).

```
9 lint finding(s) in 70 slides
mật độ: trung vị 30 (trần deck 30), 31/64 trang nội dung trên 30; công thức nội dòng: trung vị 3; trang có hình: 24, trung vị 29
mức độ: chặn bàn giao 0, nghiêm trọng 8, trung bình 1, nhẹ 0
L04-1-04 | NOTECOPY | nghiêm trọng | "Cập nhật tại chỗ và thứ tự quét"
L04-2-04 | FIG30 | nghiêm trọng | 37 > 30: n = 32 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-3-04 | SYLL40 | nghiêm trọng | 46 > 40: n = 41 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-4-05 | FIG30 | nghiêm trọng | 35 > 30: n = 31 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-4-11 | SYLL40 | nghiêm trọng | 47 > 40: n = 43 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-4-13 | SVGLABEL5 | trung bình | 6 âm tiết: "số bước trung bình, 100 lượt"
L04-5-03 | FIG30 | nghiêm trọng | 38 > 30: n = 34 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-5-06 | FIG30 | nghiêm trọng | 40 > 30: n = 36 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-5-10 | FIG30 | nghiêm trọng | 39 > 30: n = 35 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-1-02 | 40 | 37 | 3 | 0 | 0 | - | - | Tiên quyết: phương trình Bellman kỳ vọng và tối ưu
L04-1-03 | 57 | 57 | 0 | 0 | 0 | - | có | Mục tiêu học tập
L04-1-04 | 27 | 27 | 0 | 0 | 0 | có | có | Nội dung
L04-1-05 | 24 | 21 | 3 | 0 | 0 | có | - | Bài toán: hai bài toán của quy hoạch động (dynamic programming)
L04-1-06 | 30 | 12 | 3 | 15 | 0 | có | - | Ví dụ: xe đua và phép nhìn trước một bước
L04-1-07 | 27 | 27 | 0 | 0 | 0 | có | - | Ứng dụng: MDP hữu hạn lập từ dữ liệu
L04-1-08 | 39 | 33 | 6 | 0 | 0 | - | - | Câu hỏi: liệt kê trên CartPole rời rạc hóa (discretization)
L04-1-09 | 15 | 12 | 3 | 0 | 0 | - | - | Vấn đề trung tâm
L04-2-01 | 36 | 34 | 2 | 0 | 0 | - | - | Tính $v_\pi$ không giải hệ: $v_\pi$ là điểm bất động
L04-2-02 | 30 | 26 | 4 | 0 | 0 | có | - | Tính đơn điệu và tính co của $T_\pi$
L04-2-03 | 38 | 31 | 7 | 0 | 0 | - | - | Ý tưởng chứng minh: tính co của $T_\pi$
L04-2-04 | 37 | 32 | 5 | 0 | 0 | có | - | Tính đúng: phần dư chặn sai số
L04-2-05 | 27 | 23 | 4 | 0 | 0 | có | - | Ý tưởng: lặp vế phải từ bảng 0
L04-2-06 | 29 | 25 | 4 | 0 | 0 | - | - | Thuật toán: ĐÁNH-GIÁ-LẶP
L04-2-07 | 30 | 8 | 3 | 19 | 0 | - | - | Chạy tay: ĐÁNH-GIÁ-LẶP trên $\pi_1$
L04-2-08 | 30 | 29 | 1 | 0 | 0 | - | - | Cài đặt: ĐÁNH-GIÁ-LẶP
L04-2-09 | 29 | 26 | 3 | 0 | 0 | có | - | Hội tụ: ĐÁNH-GIÁ-LẶP
L04-2-10 | 30 | 11 | 2 | 17 | 0 | có | - | Chi phí: ĐÁNH-GIÁ-LẶP
L04-2-11 | 28 | 26 | 2 | 0 | 0 | - | - | Câu hỏi: phần dư và sai số
L04-2-12 | 47 | 43 | 4 | 0 | 0 | - | có | Bài tập: ba lượt đánh giá lặp cho chọn đều
L04-3-01 | 28 | 28 | 0 | 0 | 0 | có | - | Ý tưởng: dùng ngay giá trị vừa tính
L04-3-02 | 30 | 26 | 4 | 0 | 0 | - | - | Thuật toán: ĐÁNH-GIÁ-TẠI-CHỖ
L04-3-03 | 29 | 11 | 5 | 13 | 0 | - | - | Chạy tay: hai lượt tại chỗ, Mát trước Nóng
L04-3-04 | 46 | 41 | 5 | 0 | 0 | - | - | Hội tụ: lượt quét tại chỗ
L04-3-05 | 25 | 24 | 1 | 0 | 0 | có | - | Thứ tự quét đổi tốc độ: dãy năm ô
L04-3-06 | 25 | 21 | 4 | 0 | 0 | - | - | Câu hỏi: lượt tại chỗ, Nóng trước Mát
L04-3-07 | 57 | 55 | 2 | 0 | 0 | - | có | Bài tập: tại chỗ theo thứ tự Nóng trước Mát
L04-4-01 | 29 | 27 | 2 | 0 | 0 | - | - | Bài toán: tìm chính sách tối ưu không cần liệt kê
L04-4-02 | 27 | 24 | 3 | 0 | 0 | có | - | Ví dụ: đổi hành động một bước
L04-4-03 | 29 | 6 | 0 | 23 | 0 | - | - | Ứng dụng: chính sách cho CartPole rời rạc hóa
L04-4-04 | 30 | 27 | 3 | 0 | 0 | - | - | Từ đổi một bước đến đổi hẳn: định lý cải thiện chính sách (policy improvement theorem)
L04-4-05 | 35 | 31 | 4 | 0 | 0 | có | - | Ý tưởng chứng minh: định lý cải thiện chính sách
L04-4-06 | 40 | 33 | 3 | 4 | 0 | - | - | Ý tưởng: tham lam theo giá trị nhìn trước
L04-4-07 | 25 | 21 | 4 | 0 | 0 | - | - | Thuật toán: LẶP-CHÍNH-SÁCH (policy iteration)
L04-4-08 | 40 | 18 | 5 | 17 | 0 | - | - | Chạy tay: LẶP-CHÍNH-SÁCH từ luôn nhanh
L04-4-09 | 30 | 28 | 2 | 0 | 0 | có | - | Cài đặt: LẶP-CHÍNH-SÁCH
L04-4-10 | 28 | 25 | 3 | 0 | 0 | có | - | Hội tụ: lặp chính sách dừng sau hữu hạn vòng
L04-4-11 | 47 | 43 | 4 | 0 | 0 | - | - | Tính đúng: chính sách ổn định là tối ưu
L04-4-12 | 30 | 27 | 3 | 0 | 0 | - | - | Ý tưởng chứng minh: dừng hữu hạn và tồn tại chính sách tối ưu
L04-4-13 | 28 | 22 | 0 | 0 | 6 | có | - | Hội tụ và chi phí: LẶP-CHÍNH-SÁCH trên CartPole
L04-4-14 | 29 | 21 | 4 | 4 | 0 | - | - | Câu hỏi: cải thiện từ $\pi_2$
L04-4-15 | 48 | 44 | 4 | 0 | 0 | - | có | Bài tập: lặp chính sách từ chọn đều
L04-5-01 | 29 | 28 | 1 | 0 | 0 | có | - | Ý tưởng: cải thiện ngay trong lượt quét
L04-5-02 | 29 | 26 | 3 | 0 | 0 | - | - | Toán tử Bellman tối ưu (Bellman optimality operator)
L04-5-03 | 38 | 34 | 4 | 0 | 0 | có | - | Ý tưởng chứng minh: tính co của $T_*$
L04-5-04 | 36 | 32 | 4 | 0 | 0 | - | - | Thuật toán: LẶP-GIÁ-TRỊ
L04-5-05 | 32 | 15 | 7 | 10 | 0 | - | - | Chạy tay: LẶP-GIÁ-TRỊ từ giá trị của luôn nhanh
L04-5-06 | 40 | 36 | 4 | 0 | 0 | có | - | Hội tụ: lặp giá trị và điều kiện dừng
L04-5-07 | 60 | 17 | 7 | 36 | 0 | có | có | So sánh lặp chính sách và lặp giá trị
L04-5-08 | 19 | 19 | 0 | 0 | 0 | có | - | Lặp chính sách tổng quát
L04-5-09 | 29 | 28 | 1 | 0 | 0 | có | - | Quy hoạch động bất đồng bộ (asynchronous dynamic programming)
L04-5-10 | 39 | 35 | 4 | 0 | 0 | có | - | Hội tụ: quy hoạch động bất đồng bộ
L04-5-11 | 39 | 38 | 1 | 0 | 0 | - | - | Câu hỏi: lịch cập nhật
L04-5-12 | 55 | 52 | 3 | 0 | 0 | - | có | Bài tập: lặp giá trị với $\gamma=0{,}9$
L04-5-13 | 50 | 42 | 4 | 4 | 0 | - | có | Bài tập tổng hợp: chi phí mỗi bước đổi chính sách tối ưu
L04-5-14 | 40 | 27 | 4 | 9 | 0 | - | - | Bài tập tổng hợp: chi phí mỗi bước, lời giải
L04-6-01 | 15 | 12 | 3 | 0 | 0 | có | có | Tổng kết: vấn đề trung tâm
L04-6-02 | 60 | 55 | 5 | 0 | 0 | - | có | Tổng kết: trả lời câu hỏi trung tâm
L04-6-03 | 59 | 8 | 3 | 48 | 0 | - | có | Tổng kết: kết quả chính
L04-6-04 | 59 | 0 | 0 | 59 | 0 | - | có | Tổng kết: phương pháp, bảo đảm và giới hạn
L04-6-05 | 60 | 0 | 0 | 60 | 0 | - | có | Tổng kết: phương pháp, bảo đảm và giới hạn
L04-6-06 | 58 | 51 | 7 | 0 | 0 | - | có | Tổng kết: câu hỏi tự kiểm tra
L04-6-07 | 40 | 12 | 0 | 28 | 0 | - | có | Bài tập về nhà
L04-6-08 | 55 | 54 | 1 | 0 | 0 | - | có | Tài liệu tham khảo
```

### 4.3 Đo lại sau vòng 3 deck (2026-12-25)

Vòng sửa gọn: không thêm trang, không thêm hình, không đổi thứ tự. Cờ còn lại là các ngoại lệ đã nhận ở mục 4.2; `SVGLABEL5` ở `L04-4-13` đã hết sau khi người vẽ sửa nhãn. Số đo các trang đã sửa ở vòng 3:

```
8 lint finding(s) in 70 slides
mật độ: trung vị 30 (trần deck 30), 30/64 trang nội dung trên 30; công thức nội dòng: trung vị 3; trang có hình: 24, trung vị 28.5
mức độ: chặn bàn giao 0, nghiêm trọng 8, trung bình 0, nhẹ 0
L04-1-04 | NOTECOPY | nghiêm trọng | "Cập nhật tại chỗ và thứ tự quét"
L04-2-04 | FIG30 | nghiêm trọng | 37 > 30: n = 32 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-3-04 | SYLL40 | nghiêm trọng | 48 > 40: n = 40 âm tiết + 8 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-4-05 | FIG30 | nghiêm trọng | 35 > 30: n = 31 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-4-11 | SYLL40 | nghiêm trọng | 47 > 40: n = 43 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-5-03 | FIG30 | nghiêm trọng | 38 > 30: n = 34 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-5-06 | FIG30 | nghiêm trọng | 40 > 30: n = 36 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-5-10 | FIG30 | nghiêm trọng | 39 > 30: n = 35 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài
L04-1-06 | 30 | 12 | 3 | 15 | 0 | có | - | Ví dụ: xe đua và phép nhìn trước một bước
L04-2-07 | 30 | 7 | 4 | 19 | 0 | - | - | Chạy tay: ĐÁNH-GIÁ-LẶP trên $\pi_1$
L04-2-10 | 30 | 13 | 2 | 15 | 0 | có | - | Chi phí: ĐÁNH-GIÁ-LẶP
L04-3-04 | 48 | 40 | 8 | 0 | 0 | - | - | Hội tụ: lượt quét tại chỗ
L04-3-05 | 28 | 27 | 1 | 0 | 0 | có | - | Thứ tự quét đổi tốc độ: dãy năm ô
L04-4-08 | 40 | 18 | 5 | 17 | 0 | - | - | Chạy tay: LẶP-CHÍNH-SÁCH từ luôn nhanh
L04-4-09 | 28 | 26 | 2 | 0 | 0 | có | - | Cài đặt: LẶP-CHÍNH-SÁCH
L04-4-13 | 26 | 26 | 0 | 0 | 0 | có | - | Hội tụ và chi phí: LẶP-CHÍNH-SÁCH trên CartPole
L04-5-01 | 29 | 28 | 1 | 0 | 0 | có | - | Ý tưởng: cải thiện ngay trong lượt quét
L04-5-04 | 36 | 32 | 4 | 0 | 0 | - | - | Thuật toán: LẶP-GIÁ-TRỊ
L04-5-05 | 25 | 12 | 3 | 10 | 0 | - | - | Chạy tay: LẶP-GIÁ-TRỊ từ giá trị của luôn nhanh
L04-5-07 | 43 | 7 | 0 | 36 | 0 | có | có | So sánh lặp chính sách và lặp giá trị
L04-5-08 | 19 | 19 | 0 | 0 | 0 | có | - | Lặp chính sách tổng quát
L04-5-09 | 30 | 29 | 1 | 0 | 0 | có | - | Quy hoạch động bất đồng bộ (asynchronous dynamic programming)
L04-6-03 | 60 | 5 | 3 | 52 | 0 | - | có | Tổng kết: kết quả chính
L04-6-04 | 59 | 0 | 0 | 59 | 0 | - | có | Tổng kết: phương pháp, bảo đảm và giới hạn
L04-6-05 | 60 | 0 | 0 | 60 | 0 | - | có | Tổng kết: phương pháp, bảo đảm và giới hạn
```

## 5. Hình dùng trên từng trang

Mọi hình đã có trong `img/lec-04/`; vòng 2 chỉ còn sửa nhãn ở mục "Hình cần vẽ". Hình chữ nhỏ (cỡ chữ 22–24 trên `viewBox` 820–1100) đặt rộng ≥ 800 px.

| Trang | Hình | Rộng | Vị trí | Lớp |
|---|---|---:|---|---|
| `L04-1-04` | `anchor-chain-deck.svg` | 1000 | trên danh sách | không |
| `L04-1-05` | `two-problems-deck.svg` | 900 | giữa trang | không |
| `L04-1-06` | `racing-mdp-deck.svg` | 620 | cột trái (mục 8, điểm 6) | không |
| `L04-1-07` | `applications-dp-deck.svg` | 1000 | giữa trang | không |
| `L04-2-02` | `contraction-pair-deck.svg` | 800 | dưới mệnh đề | không |
| `L04-2-05` | `one-step-backup-deck.svg` | 900 | giữa trang | không |
| `L04-2-09` | `error-halving-deck.svg` | 800 | dưới hệ quả | không |
| `L04-2-10` | `sweeps-vs-gamma-deck.svg` | 800 | dưới bảng | không |
| `L04-3-01` | `two-arrays-vs-one-deck.svg` | 1000 | giữa trang | `-base`, `-l1` (có) |
| `L04-3-05` | `chain-five-order-deck.svg` | 1000 | giữa trang | không |
| `L04-4-02` | `lookahead-switch-deck.svg` | 900 | giữa trang | `-base`, `-l1` (có; vòng 2 thêm nhãn gốc) |
| `L04-4-05` | `neumann-stack-deck.svg` | 760 | cạnh danh sách | không (đã vẽ) |
| `L04-4-10` | `policy-lattice-path-deck.svg` | 800 | dưới mệnh đề | `-base`, `-l1`, `-l2` (có) |
| `L04-4-13` | `pi-changes-cartpole-deck.svg` | 800 | giữa trang | không |
| `L04-5-01` | `pi-vs-vi-sweeps-deck.svg` | 900 | giữa trang | không |
| `L04-5-03` | `max-gap-deck.svg` | 800 | cạnh danh sách, dưới hiển thị | không |
| `L04-5-07` | `value-plane-paths-deck.svg` | 760 | cạnh bảng | không (đã vẽ) |
| `L04-5-08` | `gpi-loop-deck.svg` | 1000 | giữa trang | không |
| `L04-5-09` | `schedule-grid-deck.svg` | 900 | dưới hiển thị | không (đã vẽ) |
| `L04-5-10` | `async-skip-deck.svg` | 760 | dưới định lý | không |
| `L04-6-01` | `anchor-chain-summary.svg` | 1100 | dưới hộp câu hỏi | `-base`, `-l1`…`-l4` (có, vẽ lại thẻ) |

Mỗi mạch nội dung có ít nhất một hình (NT29): mạch 2 bốn hình, mạch 3 hai, mạch 4 bốn, mạch 5 sáu. Không dùng: `anchor-chain.svg`, `anchor-chain-l2…l5.svg` (mục 8, điểm 1) và các hình `dp04-*`, `bellman-choice.svg`, `cartpole.svg`, `convergence.svg`, `dp-cycle.svg`, `gridworld.svg`, `policy-evaluation.svg`, `two-state.svg` của deck cũ.


### 5.1 Độ rộng hình sau vòng 1 deck (2026-12-24)

Độ rộng giữ cỡ chữ hiển thị ≥ 15 px (rộng hiển thị / rộng `viewBox` × cỡ chữ nhỏ nhất). Hình mới và hình sửa chờ người vẽ nằm ở `hinh/yeu-cau-deck-v1.md` của điều phối viên.

| Trang | Hình | Rộng | Lớp |
|---|---|---:|---|
| `L04-1-04` | `anchor-chain-deck.svg` | 900 | không |
| `L04-1-05` | `two-problems-deck.svg` | 740 | không |
| `L04-1-06` | `racing-mdp-deck.svg` | 580 | không |
| `L04-1-07` | `applications-dp-deck.svg` | 1000 | không |
| `L04-2-02` | `contraction-pair-deck.svg` | 595 | không |
| `L04-2-05` | `one-step-backup-base.svg` | 840 | không |
| `L04-2-05` | `one-step-backup-l1.svg` | 840 | có |
| `L04-2-09` | `error-halving-deck.svg` | 655 | không |
| `L04-2-10` | `sweeps-vs-gamma-deck.svg` | 655 | không |
| `L04-3-01` | `two-arrays-vs-one-base.svg` | 820 | không |
| `L04-3-01` | `two-arrays-vs-one-l1.svg` | 820 | có |
| `L04-3-05` | `chain-five-order-deck.svg` | 880 | không |
| `L04-4-02` | `lookahead-switch-base.svg` | 720 | không |
| `L04-4-02` | `lookahead-switch-l1.svg` | 720 | có |
| `L04-4-05` | `neumann-stack-deck.svg` | 660 | không |
| `L04-4-10` | `policy-lattice-path-base.svg` | 660 | không |
| `L04-4-10` | `policy-lattice-path-l1.svg` | 660 | có |
| `L04-4-10` | `policy-lattice-path-l2.svg` | 660 | có |
| `L04-4-13` | `pi-changes-cartpole-deck.svg` | 800 | không |
| `L04-5-01` | `pi-vs-vi-sweeps-deck.svg` | 690 | không |
| `L04-5-03` | `max-gap-deck.svg` | 720 | không |
| `L04-5-07` | `value-plane-paths-deck.svg` | 650 | không |
| `L04-5-08` | `gpi-loop-deck.svg` | 840 | không |
| `L04-5-09` | `schedule-grid-deck.svg` | 760 | không |
| `L04-5-10` | `async-skip-deck.svg` | 720 | không |
| `L04-6-01` | `anchor-chain-summary-base.svg` | 830 | không |
| `L04-6-01` | `anchor-chain-summary-l1.svg` | 830 | có |
| `L04-6-01` | `anchor-chain-summary-l2.svg` | 830 | có |
| `L04-6-01` | `anchor-chain-summary-l3.svg` | 830 | có |
| `L04-6-01` | `anchor-chain-summary-l4.svg` | 830 | có |

### 5.2 Độ rộng hình sau vòng 2 deck (2026-12-24)

Hình trong lưới hai cột hiển thị bằng 95 % thuộc tính `width`, nên thuộc tính đặt lớn hơn ngưỡng cỡ chữ. Cỡ chữ nhỏ nhất đo trên trình duyệt sau vòng 2: 15,0 px. `pi-loop-slide.svg` gắn ở `L04-4-09` thay vì `L04-4-06` (trang 4-06 đã ở trần 40, không có chỗ cho hình).

| Trang | Hình | Rộng | Lớp |
|---|---|---:|---|
| `L04-1-06` | `racing-mdp-slide.svg` | 580 | không |
| `L04-2-04` | `residual-line-slide.svg` | 655 | không |
| `L04-3-05` | `sweep-errors-slide.svg` | 560 | lớp đầu, mờ đi ở bước 1 |
| `L04-3-05` | `chain-five-order-deck.svg` | 880 | hiện ở bước 1 |
| `L04-4-09` | `pi-loop-slide.svg` | 480 | không |
| `L04-4-13` | `pi-changes-cartpole-deck.svg` | 600 | không |
| `L04-4-13` | `cartpole-return-slide.svg` | 540 | hiện dần |
| `L04-5-01` | `pi-vs-vi-sweeps-deck.svg` | 730 | không |
| `L04-5-06` | `vi-bounds-slide.svg` | 580 | hiện dần |
| `L04-5-08` | `gpi-axis-slide.svg` | 600 | không |
| `L04-5-09` | `schedule-grid-deck.svg` | 800 | không |

## 6. Số trang và thời lượng

| Mạch | Trang | Phút | Trang nội dung đếm | Hình |
|---|---:|---:|---:|---:|
| 1. Mở đầu | 9 | 12 | 8 | 4 |
| 2. Đánh giá chính sách lặp | 13 | 26 | 12 | 4 |
| 3. Cập nhật tại chỗ và thứ tự quét | 8 | 13 | 7 | 2 |
| 4. Lặp chính sách | 16 | 29 | 15 | 4 |
| 5. Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ | 15 | 28 | 14 | 6 |
| 6. Tổng kết | 9 | 12 | 8 | 1 |
| **Tổng** | **70** | **120** | **64** | **21** |

- 70 trang ≤ 72, 6 mạch ≤ 8 (NT-RL-15). Dàn ý chốt 9/14/8/15/15/8; mạch 2 bớt một trang (gộp B03, B04), mạch 4 thêm một (trang ứng dụng CartPole chuyển từ mạch 5, `order_check.py` đòi `ung-dung` cho bài toán 2); vòng 1 thêm trang câu trả lời `L04-6-02` và tách bảng phương pháp thành `L04-6-04`, `L04-6-05`, bỏ bảng điều kiện hội tụ riêng (mạch 6: 8 → 9).
- 120 phút cho deck; 30 phút còn lại cho bài tập và notebook (rl-plan/CLAUDE.md).

## 7. Lệch so với dàn ý và bản giao việc

1. **Bài toán trước ví dụ ở mạch 1; câu hỏi CartPole tách riêng.** Dàn ý A06/A07 đổi chỗ: `L04-1-05` (bài toán) đứng trước `L04-1-06` (xe đua), theo NT-RL-14 bước 1 → 2. Câu hỏi liệt kê trên CartPole của A07 thành trang `L04-1-08`.
2. **Không có trang "Khung chung" (A09).** Khung nằm ở dòng "Giả thiết:" của `L04-1-02`, sơ đồ neo `L04-1-04` và bảng tổng kết `L04-6-03`–`L04-6-05`. Trang `L04-A03b` cũ ("Cấu trúc một phép cập nhật") bỏ.
3. **Vấn đề trung tâm ở cuối mạch 1** (`L04-1-09`), sau ví dụ và câu hỏi CartPole (TB20, như Bài 03); dàn ý đặt A05 trước ví dụ.
4. **Gộp B03 và B04 của dàn ý** thành `L04-2-02`: chuẩn cực đại là câu nối, ánh xạ co phát biểu bằng chính bất đẳng thức (b). Mạch 2 còn 13 trang.
5. **D02 thành trang ví dụ** (`L04-4-02`, đổi hành động ở Mát); ý tưởng tham lam ở `L04-4-06`, sau định lý cải thiện (phát biểu bằng $q_\pi$) và trang ý tưởng chứng minh, theo thứ tự tính chất → ý tưởng của mạch 2 (vòng 1, quyết định điều phối; mục 8, điểm 4).
6. **CartPole rời rạc hóa (E10) chuyển thành `L04-4-03`**, trang `ung-dung` của bài toán 2, vì `order_check.py` đòi bai-toan → vi-du → ung-dung → tinh-chat cho mỗi bài toán. Số đo của notebook ở `L04-4-13`, `L04-5-07`.
7. **Tách E01/E02:** `L04-5-01` (giới hạn có số và cập nhật tính tay), `L04-5-02` (định nghĩa $T_*$), rồi `L04-5-03` (ý tưởng chứng minh tính co).
8. **Câu hỏi mạch 4 đổi sang $\pi_2$** (`L04-4-14`): câu D13 của dàn ý (vòng đầu từ chọn đều) trùng câu (a) của Bài tập 04.4 ở `L04-4-15`.
9. **Quy hoạch động bất đồng bộ đi vòng rút gọn trên hai trang** (`L04-5-09`, `L04-5-10`), không `data-thuat-toan`, quy tắc cập nhật là một dòng hiển thị thay listing; lặp chính sách tổng quát (`L04-5-08`) cũng không `data-thuat-toan`.
10. **Tổng kết:** `anchor-chain-summary.svg` gộp vào `L04-6-01` cùng hộp câu hỏi; bốn câu trả lời có điều kiện ở `L04-6-02` (vòng 1, thêm); bảng điều kiện hội tụ cũ gộp vào bảng phương pháp, bảo đảm và giới hạn (lệch 16).
11. **Số liệu theo ghi chú, không theo dàn ý:** $\tfrac23\cdot324^3\approx2{,}3\cdot10^7$ (dàn ý: $324^3\approx3{,}4\cdot10^7$); 9 và 70 lượt là số đo, 9 và 73 là chặn; dãy năm ô theo Ví dụ 04.7 (quét ngược 1 lượt, xuôi 4).
12. **Câu hỏi tự kiểm tra** (`L04-6-06`): câu ôn 3 của ghi chú trùng câu hỏi mạch 5; vòng 1 thay bằng câu bỏ giả thiết $\gamma<1$ khi mọi lượt kết thúc (đọc thêm của ghi chú).
13. **Không thêm trang cho 04.8(c), 04.9(c), 04.11(b)** (bản giao việc: chỉ khi còn ngân sách); ba câu in đậm trong bảng `L04-6-07`.
14. **Bảng đối chiếu mã deck cũ → storyboard.**

    | Deck cũ | Storyboard | Quyết định |
    |---|---|---|
    | A01; A01b, A01c; A02; A02b | 1-01; 1-02; 1-03; 1-04 | sửa; gộp; sửa; sửa |
    | A03; A03b; A04; A05 | 1-09; —; 1-06; — | sửa; bỏ (lệch 2); sửa; bỏ (bài lợi tức ban đầu đã có ở Bài 03) |
    | B00; B01; B02 | 2-00; —; 2-02 | sửa; bỏ (ý vào 1-05); sửa |
    | B03, B04; B05, B06b; B05b | 2-01; 2-06; 2-07 | gộp; gộp; sửa |
    | B06; B06c; B07; B08, B08b | 2-03; 2-05; —; 2-12 | sửa; sửa; bỏ (giá trị chính xác thuộc Bài 03); sửa |
    | C00, D00; D01; C01, C02 | 4-00; 4-01; 4-02 | gộp; thêm; gộp |
    | C03, C04, C06; C04b; C05 | 4-04; 4-05; 4-06 | gộp; sửa; sửa |
    | C07, C07b; D06, D06b | 4-15; 4-09 | sửa; thành dòng cài đặt |
    | D02; D02b, D04, D04b; D03; D05 | 4-08; 4-11; 4-07; 4-10 | sửa; gộp; sửa; sửa |
    | E00; E01, E01b; E02; E03; E03b | 5-00; 5-01; 5-05; 5-02; 5-03 | sửa; gộp; sửa; sửa; sửa |
    | E04; E05, E07; E05b, E05c | 5-04; 5-06; 4-12 | sửa; gộp; chuyển sang lặp chính sách |
    | E06, E06b; E08, E08b | 3-05; — | gộp; bỏ (điểm bất động dãy năm ô thuộc ghi chú) |
    | F00; F01; F02 | —; 2-10; 3-01 | bỏ (mạch 6 cũ tách vào mạch 3, 5); sửa; sửa |
    | F03; F03b; F04 | 5-09; 5-10; 5-08 | sửa; sửa; sửa |
    | F05; F05b; F06, F06b | 4-03; 4-13; 5-11 | sửa; sửa; sửa |
    | G00; G01, G06; G01b; G02, G02b | 6-00; 6-01, 6-02; 6-03; 6-04, 6-05 | sửa; gộp rồi tách sơ đồ và câu trả lời; sửa; gộp rồi tách theo trần 60 |
    | G04, G04b; G05; G07 | —; 6-07, 6-08; 6-06 | bỏ (bài tổng hợp 04.6 ở 5-13, 5-14 thay); tách; sửa |

    Trang mới không có tiền thân: 1-05, 1-07, 1-08, 2-04, 2-08, 2-09, 2-11, 3-00, 3-02, 3-03, 3-04, 3-06, 3-07, 4-09, 4-14, 5-07, 5-12, 5-13, 5-14.

15. **Đánh lại mã ở vòng 1** (quyết định điều phối `quyet-dinh-sb-v1`, mạch 2, 4, 6):

    | Mạch | Mã trước vòng 1 → mã mới | Không đổi |
    |---|---|---|
    | 2 | 2-02→2-05, 2-03→2-02, 2-04→2-03, 2-05→2-09, 2-06→2-04, 2-07→2-06, 2-08→2-07, 2-09→2-08 | 2-00, 2-01, 2-10, 2-11, 2-12 |
    | 4 | 4-04→4-06, 4-05→4-04, 4-06→4-05 | các mã khác |
    | 6 | 6-02→6-03; 6-03 và 6-04 (điều kiện hội tụ) → 6-04, 6-05; 6-05→6-06, 6-06→6-07, 6-07→6-08; thêm 6-02 | 6-00, 6-01 |

    Mạch 2 theo thứ tự tính chất → ý tưởng → listing → chạy tay → cài đặt → hội tụ → chi phí; mạch 4 theo định lý (bằng $q_\pi$) → ý tưởng chứng minh → ý tưởng tham lam → listing.
16. **Bảng phương pháp, bảo đảm và giới hạn trên hai trang** (`L04-6-04`, `L04-6-05`): quyết định điều phối gộp hai bảng phương pháp thành một bảng sáu hàng `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn`; bảng đo 97 > 60, nên tách ba hàng mỗi trang theo chuỗi khối. Cột "Điều kiện dừng" của rl-plan/CLAUDE.md nằm trong cột "Bảo đảm"; bảng `Phương pháp | Giả thiết không được bỏ | Kết luận` gộp vào cột giữa của `L04-6-03` và cột "Bảo đảm".

## 8. Điểm chưa chắc cho điều phối viên

Điều phối viên đã chốt tám điểm của bản trước (2026-12-24, `date` lúc sửa: xem mục 4):

1. **Bản thu nhỏ sơ đồ neo trên trang tiêu đề mạch:** giữ theo NT-RL-18 (chỉ `h2` và `p.strand-keys`); `anchor-chain-l2…l5.svg` không dùng.
2. **TB11:** đã sửa. Mọi trang còn ≤ 4 ký hiệu nội dòng; phần thừa chuyển sang công thức hiển thị (`L04-2-07`), chữ (`L04-1-05`, `L04-2-09`, `L04-4-04`, `L04-4-11`, `L04-5-04`, `L04-5-10`) hay số viết thường không bọc KaTeX ở các phương án (`L04-2-11`) và câu hỏi (`L04-3-06`).
3. **NT33, một "Câu hỏi:" mỗi mạch:** đã sửa. Bốn trang ý tưởng chứng minh bỏ hộp "Câu hỏi:": `L04-2-03`, `L04-5-03` thành dòng "Trực quan."; `L04-4-05`, `L04-4-12` đưa ý vào ghi chú diễn giả. Vòng 1: năm trang "Bài tập: …" (`L04-2-12`, `L04-3-07`, `L04-4-15`, `L04-5-12`, `L04-5-13`) bỏ nhãn "Câu hỏi:" để mỗi mạch còn đúng một (NT33); mục "Example and exercise slides" của rl-plan/CLAUDE.md đòi nhãn này, nên nhãn của dòng đề bài là câu hỏi cho tác giả.
4. **`L04-4-06` đứng trước định lý:** vòng 1 đổi theo quyết định điều phối: định lý, ý tưởng chứng minh, rồi ý tưởng tham lam (mục 7, lệch 5).
5. **Nguồn của `L04-4-03`:** chấp nhận ghi chú và notebook.
6. **Chiều cao trang có hình 800 px dưới chữ** (`L04-2-02`, `L04-2-09`, `L04-2-10`, `L04-4-10`, `L04-5-03`, `L04-5-10`) và `racing-mdp-deck.svg` ở `L04-1-06`: người viết deck kiểm khi dựng; nếu tràn khung, thu hình về 720–760 px, không bớt chữ.
7. **Tên mạch 5:** "Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ" ở h2 của `L04-5-00` và "Nội dung" `L04-1-04`; nhãn khối 5 của `anchor-chain-deck.svg`, `anchor-chain-summary.svg` (hình đã vẽ, giới hạn 5 âm tiết) và bảng `L04-6-07` (ô ≤ 6 chữ) ghi "Lặp giá trị, biến thể"; `p.strand-keys` thay cụm trùng tên mạch bằng "tính co của $T_*$" (vòng 2). `materials/lec-04/exercises.md` (bảng mạch, dòng 17) còn tên cũ; tệp đó ngoài phạm vi ghi của storyboard.
8. **Ba bài 04.8(c), 04.9(c), 04.11(b):** chấp nhận, nằm trong bảng `L04-6-07`.

## Hình cần vẽ

Mọi nhãn ≤ 5 âm tiết, đặt trên phần tử; phần đổi tô nền vàng #FFE9A8; hành động chậm nét liền, nhanh nét đứt, kèm chữ; chữ ≥ 22 trên `viewBox` 800–1100. Ba hình mới (`neumann-stack-deck.svg`, `value-plane-paths-deck.svg`, `schedule-grid-deck.svg`) và các nhãn của vòng 1 đã vẽ (`scratchpad/lec04/hinh/danh-sach.md`).

**Khớp hình đã vẽ (vòng 2, đặc tả đã sửa theo hình; không vẽ lại).**

| Tệp | Trang | Hình đã vẽ |
|---|---|---|
| `schedule-grid-deck.svg` | `L04-5-09` | dải 3 ghi "lịch không đều" (giá trị $2,\tfrac52,\tfrac{13}8,\tfrac{97}{32},\dots$) |
| `neumann-stack-deck.svg` | `L04-4-05` | nhãn "nhân γ khi về Mát" |
| `chain-five-order-deck.svg` | `L04-3-05` | mũi tên "đọc ô chưa ghi" theo chiều dữ liệu, $\mathrm c_3\to\mathrm c_2$ |
| `anchor-chain-deck.svg`, `anchor-chain-summary*.svg` | `L04-1-04`, `L04-6-01` | khối 5 ghi "Lặp giá trị, biến thể" |
| `async-skip-deck.svg` | `L04-5-10` | bậc thang $\tfrac72,\tfrac32,\tfrac58$; "thiếu 5/6"; "giữ 0" |

**Sửa nhãn hay bổ sung (vòng 2, bắt buộc).**

| Tệp | Trang | Sửa |
|---|---|---|
| `contraction-pair-deck.svg` | `L04-2-02` | hai mũi tên từ cặp cột $(4;0)$, một tới cột Mát, một tới cột Nóng của $\lvert TU-TV\rvert=(1;1)$; nhãn chung "trung bình, nhân γ" |
| `one-step-backup-deck.svg` (`-base`, `-l1`) | `L04-2-05` | vòng 3: nhãn phần dư trên mũi tên từ bảng cũ, sai số cạnh gốc bảng mới; `-base`: "$\Delta(V_0)=2$", "sai số $V_1$: 3/2"; `-l1`: "$\Delta(V_1)=3/4$", "sai số $V_2$: 3/4" |
| `error-halving-deck.svg` | `L04-2-09` | vòng 3 thêm nhãn phụ "cần $v_\pi$" (đường $\gamma^k$), "đo được" (chấm $2\Delta$) |
| `error-halving-deck.svg` (vòng 2) | `L04-2-09` | số trên đỉnh cột $\tfrac72,\tfrac32,\tfrac34,\tfrac38,\tfrac3{16}$; chấm "chặn 2Δ" ($4,\tfrac32,\tfrac34,\tfrac38,\tfrac3{16}$), trùng đỉnh cột từ $k=1$ |
| `sweeps-vs-gamma-deck.svg` | `L04-2-10` | "chặn 73" cạnh cột 70; "tăng như $\tfrac1{1-\gamma}$" dọc đường bao; vòng 3: "n gấp 10: gấp 100" |
| `two-arrays-vs-one-deck.svg` (`-base`, `-l1`) | `L04-3-01` | mũi tên "thứ tự quét" từ ô Mát sang ô Nóng ở khung phải; vòng 3: nhãn "ở Nóng" thành "Nóng, giá trị cũ" |
| `lookahead-switch-deck.svg` (`-base`, `-l1`) | `L04-4-02` | nhãn gốc "$q_{\pi_{\mathrm{nh}}}(\mathrm M,\cdot)$", "$q_{\pi_{\mathrm{nh}}}(\mathrm N,\cdot)$" |
| `policy-lattice-path-deck.svg` (`-base`, `-l1`, `-l2`) | `L04-4-10` | bỏ hai nhãn "tăng chặt"; trục "$v(\mathrm{Mát})$", "$v(\mathrm{Nóng})$"; tọa độ bốn chấm; "2 · 2 = 4 chính sách"; mũi tên "vòng 1: đổi Mát, Nóng", "vòng 2: đổi Mát" |
| `pi-changes-cartpole-deck.svg` | `L04-4-13` | số 173, 87, 23, 10, 1, 0 trên cột; vạch "324 ô"; thẻ "chặn $2^{324}$ vòng" |
| `max-gap-deck.svg` | `L04-5-03` | vẽ lại trên xe đua ở Mát, hai hành động chậm, nhanh: $f=(\tfrac43;\tfrac74)$, $g=(\tfrac23;-\tfrac23)$; ngoặc "13/12" giữa $\max f$ và $\max g$, ngoặc "29/12" ở nhanh, vạch "$\gamma\lVert V_1-V_0\rVert_\infty=\tfrac{25}6$"; giữ $a^\star$ và "≤ max g" |
| `value-plane-paths-deck.svg` | `L04-5-07` | chú thích "nửa khoảng cách" ở chấm $V_2$ |
| `gpi-loop-deck.svg` | `L04-5-08` | dưới ba điểm trái "13 lượt", "14 lượt", "15 lượt"; dưới điểm phải "3 lần giải hệ"; ngoặc "tổng gần bằng"; nhãn trục "tham lam, rồi ℓ lượt"; vòng 3: bỏ "có bảo đảm", đầu trái "sai số ≤ ε", đầu phải "chính sách tối ưu", đoạn giữa "hội tụ: đọc thêm"; ở điểm $\ell=2$ "vòng 1: luôn chậm", "hai lượt: $(\tfrac23;-\tfrac53)\to(\tfrac43;\tfrac34)$", "vòng 2: $\pi_1$"; hai mũi tên vòng trái "đánh giá", "cải thiện" |
| `anchor-chain-summary.svg`, `-base`, `-l1`…`-l4` | `L04-6-01` | nhãn "biết p, γ<1" trên khối 1; thẻ: khối 1 "giải hệ $n^3$"; khối 2 "hội tụ về $v_\pi$" / "đọc giá trị cũ"; khối 3 "một bảng, cùng $v_\pi$" / "tìm π: liệt kê"; khối 4 "tối ưu; $v_*=T_*v_*$" / "đánh giá tới hội tụ"; khối 5 "hội tụ về $v_*$" / "mỗi bước đọc $p$" |
| `two-problems-deck.svg` | `L04-1-05` | vòng 3: chip "$p$" phía trên, hai mũi tên xuống hai hộp; "Bài 03: giải hệ" thành "giải hệ $n$ ẩn" |
| `applications-dp-deck.svg` | `L04-1-07` | vòng 3: chú giải "viền: nghiệm Bellman" |
| `chain-five-order-deck.svg` | `L04-3-05` | vòng 3: ô mẫu chú giải "đã đúng" |
| `pi-vs-vi-sweeps-deck.svg` | `L04-5-01` | vòng 3: trục ngang "lượt quét, từ $v_{\pi_{\mathrm{nh}}}$" |
| `schedule-grid-deck.svg` | `L04-5-09` | vòng 3: nhãn dải "mỗi cột: hai ô" (đồng bộ), "mỗi bước: một ô" (hai dải dưới), "lịch tùy chọn" (dải 3) |
| `async-skip-deck.svg` | `L04-5-10` | vòng 3: mức trung gian nhạt $\tfrac52$, $1$ giữa các bậc; tên lịch "tại chỗ: M, N, …" |
| `anchor-chain-summary.svg`, `-base`, `-l1`…`-l4` | `L04-6-01` | vòng 3: thẻ khối 4 "tối ưu; $v_*=T_*v_*$" |

Không dùng: `anchor-chain.svg`, `anchor-chain-l2…l5.svg` và các hình của deck cũ (mục 5).
