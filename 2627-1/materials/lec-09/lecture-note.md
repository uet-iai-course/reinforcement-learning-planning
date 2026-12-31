# Bài 09 — DQN kép và gradient chính sách

Ở Bài 08, mạng Q sâu (deep Q-network, DQN; Thuật toán 08.12) học giá trị hành động và dùng phép cực đại trên giá trị ước lượng ở hai chỗ: trong mục tiêu bootstrap và khi chọn hành động tham lam. Câu hỏi trung tâm: làm thế nào để học khi phép cực đại trên giá trị ước lượng làm mục tiêu chệch lên và làm chính sách đổi hành động đột ngột? Bài gồm năm đối tượng:

- độ chệch của phép cực đại (maximization bias) trên các ước lượng không chệch;
- mục tiêu DQN kép (Double DQN), trong đó mạng trực tuyến chọn hành động và mạng mục tiêu đánh giá hành động đó;
- chính sách tham số hóa (parameterized policy), với ví dụ chính là chính sách softmax theo sở thích tuyến tính;
- hàm mục tiêu của chính sách và hàm điểm (score function), gradient của log xác suất hành động;
- định lý gradient chính sách (policy gradient theorem) và thuật toán REINFORCE, thuật toán lấy một lượt làm mẫu của gradient.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Tính độ chệch của phép cực đại trên các ước lượng không chệch có nhiễu, và nêu điều kiện để độ chệch bằng $0$.
2. Tính ước lượng kép, và chỉ ra giả thiết làm nó không chệch lên.
3. Tính mục tiêu DQN, mục tiêu DQN kép và một cập nhật Q-learning kép trên cùng mẫu chuyển, và giải thích vì sao DQN kép trùng DQN ngay sau mỗi lần đồng bộ.
4. Viết chính sách softmax theo sở thích tuyến tính và chính sách Gaussian, tính hàm mục tiêu $J(\theta)$ trên một MDP nhỏ, và tính hàm điểm của hai chính sách đó.
5. Phát biểu định lý gradient chính sách cùng các giả thiết, và kiểm nó trên một MDP nhỏ bằng sai phân hữu hạn.
6. Chạy tay REINFORCE trên một lượt, và giải thích vì sao ước lượng gradient không chệch nhưng có phương sai lớn.
7. Nêu chi phí, phạm vi bảo đảm và nguồn phương sai của DQN kép và REINFORCE.

<!-- note-topic-id: lec-09-topic-15 -->
## Kiến thức tiên quyết

Số hiệu `0k.j` chỉ ghi chú Bài 0k; `09.j` chỉ ghi chú này.

- **Xe đua** (Ví dụ 03.1, 03.10, 07.13, 08.2). Trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$) và Quá nhiệt ($\mathrm Q$, kết thúc); hành động chậm ($\mathrm{ch}$) và nhanh ($\mathrm{nh}$). Chậm ở Mát cho phần thưởng $1$ và ở lại Mát; nhanh ở Mát cho $2$ và sang Mát hay Nóng với xác suất $\tfrac12$; chậm ở Nóng cho $1$ và sang Mát hay Nóng với xác suất $\tfrac12$; nhanh ở Nóng cho $-10$ và vào Quá nhiệt. Với $\gamma=\tfrac12$, $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$; chính sách tối ưu $\pi_*$ lái nhanh ở Mát, chậm ở Nóng, và $v_*=(\tfrac72;\tfrac52)$. Quan sát là mức nóng $o(\mathrm M)=1$, $o(\mathrm N)=2$; với đặc trưng $x(s,a)=o(s)\,e_a$, trong đó $e_a$ là vector đơn vị của hành động $a$, mọi chính sách tham lam chỉ là "luôn chậm" hay "luôn nhanh".
- **Hai lượt của xe đua** (Ví dụ 05.1, Định nghĩa 02.9). Lượt 1: $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$. Lượt 2: $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$; chuyển đầu của lượt 2 viết $\tau'_0$. Cả hai lượt do chính sách đều sinh. Lợi tức chiết khấu thỏa $G_t=R_{t+1}+\gamma G_{t+1}$ với $G_T=0$.
- **Q-learning và mục tiêu cực đại** (Thuật toán 06.22, Định lý 06.24, Nhận xét 06.26). Q-learning dạng bảng dùng mục tiêu $R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a')$; Nhận xét 06.26 đã nêu rằng phép cực đại trên một bảng có nhiễu thiên lệch lên.
- **DQN** (Định nghĩa 08.4, 08.8, 08.10, 08.11, Thuật toán 08.12, Mệnh đề 08.9, Ví dụ 08.11). Mạng trực tuyến $\theta$ học từ lô $B$ rút đều trong bộ nhớ phát lại $\mathcal D$; mục tiêu $y_i=R_i+\gamma(1-Z_i)\max_{a'}Q_{\theta^-}(O'_i,a')$ tính bằng mạng mục tiêu $\theta^-$, và $\theta^-\leftarrow\theta$ sau mỗi $C$ bước tối ưu. Trên xe đua, mạng không tầng ẩn $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ là hàm tuyến tính của Bài 07 (Hệ quả 08.3).
- **Hàm giá trị của một chính sách** (Định nghĩa 02.14, 02.15, Mệnh đề 03.4, Định lý 03.10). Với chính sách $\pi$ cố định trên MDP hữu hạn và $\gamma<1$, $v_\pi$ là nghiệm duy nhất của hệ Bellman kỳ vọng $v_\pi(s)=\sum_a\pi(a\mid s)\bigl[r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\,v_\pi(s')\bigr]$, với $v_\pi=0$ ở trạng thái kết thúc.
- **Xác suất và giải tích** (kiến thức nền). Tính chất tháp $\mathbb E\bigl[\mathbb E[X\mid Y]\bigr]=\mathbb E[X]$; quy tắc chuỗi; $\nabla\log f=\nabla f/f$ khi $f>0$; hàm logistic $\Lambda(z)=1/(1+e^{-z})$ có $\Lambda'(z)=\Lambda(z)\bigl(1-\Lambda(z)\bigr)$.

**Câu hỏi ôn nhanh.**

1. Tính $G_3$, $G_2$, $G_1$, $G_0$ của lượt 1 với $\gamma=\tfrac12$.
2. Cuối Ví dụ 08.11, $\theta^-=(\tfrac38;\tfrac{15}{32})$. Tính $\mathbf q_{\theta^-}(2)$ và mục tiêu DQN của $\tau_0$.
3. Tính $\dfrac{d}{dz}\log\Lambda(z)$ và giá trị của nó tại $z=0$.

::: solution Lời giải câu hỏi ôn nhanh
1. Tính ngược từ $G_4=0$: $G_3=-10$; $G_2=2+\tfrac12(-10)=-3$; $G_1=1+\tfrac12(-3)=-\tfrac12$; $G_0=2+\tfrac12\bigl(-\tfrac12\bigr)=\tfrac74$.
2. $\mathbf q_{\theta^-}(2)=2\,(\tfrac38;\tfrac{15}{32})=(\tfrac34;\tfrac{15}{16})$; $y=2+\tfrac12\max(\tfrac34;\tfrac{15}{16})=2+\tfrac{15}{32}=\tfrac{79}{32}$.
3. $\dfrac{d}{dz}\log\Lambda(z)=\dfrac{\Lambda'(z)}{\Lambda(z)}=1-\Lambda(z)$; tại $z=0$ bằng $\tfrac12$.
:::

## Bảng ký hiệu

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $\mathcal S$; $\mathcal S^+$; $\mathcal A$; $\lvert\mathcal A\rvert$ | tập trạng thái không kết thúc; $\mathcal S$ thêm trạng thái kết thúc; tập hành động; số hành động | tập hữu hạn; tập hữu hạn; tập hữu hạn, hay $\mathbb R$ với chính sách Gaussian; số nguyên dương |
| $S_t$; $A_t$; $R_{t+1}$; $T$ | trạng thái, hành động ở bước $t$; phần thưởng sau $A_t$; bước kết thúc của lượt | phần tử của $\mathcal S$, $\mathcal A$; $\lvert R_{t+1}\rvert\le R_{\max}$; số nguyên dương ngẫu nhiên |
| $\gamma$; $G_t$ | hệ số chiết khấu; lợi tức chiết khấu từ bước $t$ | $[0,1)$; $\mathbb R$ |
| $\mu_0$; $p(s',r\mid s,a)$, $p(s'\mid s,a)$; $r(s,a)$ | phân phối trạng thái đầu; động lực và xác suất chuyển; phần thưởng kỳ vọng | phân phối trên $\mathcal S$; xác suất; $\mathbb R$ |
| $q_a$; $\widehat Q_a$; $\xi_a$ | giá trị đúng của hành động $a$ tại một trạng thái; ước lượng của nó; nhiễu $\widehat Q_a-q_a$ | $\mathbb R$; biến ngẫu nhiên; $\mathbb E[\xi_a]=0$ |
| $\beta$; $\widehat Q^A$, $\widehat Q^B$; $a^*$; $Q_1$, $Q_2$ | độ chệch của phép cực đại; hai bản ước lượng; hành động bản $A$ chọn; hai bảng của Q-learning kép | $\mathbb R$; vector ngẫu nhiên trong $\mathbb R^{\lvert\mathcal A\rvert}$; phần tử của $\mathcal A$; bảng trên $\mathcal S\times\mathcal A$ |
| $\theta$ | tham số mạng Q ở mục 1–2; tham số chính sách ở mục 3–4 | $\mathbb R^d$ |
| $\theta^-$; $\mathbf q_\theta(o)$; $Q_\theta(o,a)$ | tham số mạng mục tiêu; vector giá trị hành động tại quan sát $o$; thành phần ứng với $a$ | $\mathbb R^d$; $\mathbb R^{\lvert\mathcal A\rvert}$; $\mathbb R$ |
| $(O_i,A_i,R_i,O'_i,Z_i,U_i)$; $\tau_k$; $\tau'_k$ | mẫu chuyển thứ $i$ của lô (Định nghĩa 08.11), với cờ kết thúc $Z_i$ và cờ cắt ngắn $U_i$; chuyển thứ $k$ của lượt 1; của lượt 2 | bộ sáu thành phần, $Z_i,U_i\in\{0,1\}$; mẫu chuyển; mẫu chuyển |
| $y_i$; $q_i$; $\delta_i$ | mục tiêu; dự đoán $Q_\theta(O_i,A_i)$; sai số sai phân thời gian (temporal difference, TD) $y_i-q_i$ | $\mathbb R$ |
| $B$; $\lvert B\rvert$; $\mathcal D$; $N$ | lô; cỡ lô; bộ nhớ phát lại; dung lượng bộ nhớ | tập mẫu; số nguyên dương; tập mẫu; số nguyên dương |
| $\alpha$; $\varepsilon$ | bước học; xác suất khám phá | $(0,\infty)$; $[0,1]$ |
| $\pi_\theta(a\mid s)$; $h(s,a,\theta)$; $x(s,a)$ | chính sách tham số hóa; sở thích hành động; vector đặc trưng của cặp | xác suất; $\mathbb R$; $\mathbb R^d$ |
| $x(s)$; $\mu_\theta(s)$; $\sigma$ | đặc trưng trạng thái; trung bình và độ lệch chuẩn của chính sách Gaussian | $\mathbb R^d$; $\mathbb R$; $(0,\infty)$ |
| $J(\theta)$; $\psi_\theta(s,a)$; $\widehat g$ | hàm mục tiêu; hàm điểm; ước lượng gradient từ một lượt | $\mathbb R$; $\mathbb R^d$; $\mathbb R^d$ |
| $\zeta$; $p_\theta(\zeta)$; $\nu^\pi_\gamma$ | quỹ đạo của một lượt; xác suất quỹ đạo; phân bố chiếm dụng chiết khấu | dãy; $[0,1]$; phân phối trên $\mathcal S^+$ |
| $\epsilon$; $K_x$; $K_\psi$; $T_{\max}$; $M$ | bước của sai phân hữu hạn; cận của $\lVert x\rVert$; cận của $\lVert\psi_\theta\rVert$; cận của $T$; số lượt | $(0,\infty)$; $(0,\infty)$; $(0,\infty)$; số nguyên dương; số nguyên dương |
| $\Delta$; $p_{\mathrm M}$, $p_{\mathrm N}$ | hiệu $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$ trên xe đua; xác suất chọn nhanh ở Mát, ở Nóng | $\mathbb R$; $(0,1)$ |

Các ký hiệu $N_{\mathrm{start}}$, $F$, $C$, $k_{\mathrm{opt}}$ và ngân sách $T_{\mathrm{env}}$ bước môi trường của DQN kép giữ nghĩa ở Thuật toán 08.12. Vector viết theo cột, $(a;b)$. Trên xe đua, tham số viết $\theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ ở cả hai vai: mạng Q không tầng ẩn $Q_\theta(o,a)=o\,\theta_a$ và sở thích $h(s,a,\theta)=o(s)\,\theta_a$ dùng cùng đặc trưng $x(s,a)=o(s)\,e_a$; hai vai không xuất hiện trong cùng một công thức. Quan sát trùng trạng thái, $O_t=S_t$, nên $Q_\theta(\mathrm N,a)$ và $Q_\theta(2,a)$ chỉ cùng một số. Tên trạng thái và hành động viết chữ đứng, chữ nghiêng dành cho biến.

## 1. Phép cực đại trong học giá trị hành động

DQN dùng phép cực đại trên giá trị ước lượng ở hai chỗ. Mục tiêu $y_i=R_i+\gamma(1-Z_i)\max_{a'}Q_{\theta^-}(O'_i,a')$ lấy giá trị lớn nhất trong các giá trị mạng mục tiêu báo tại $O'_i$, và chính sách tham lam chọn $\arg\max_aQ_\theta(o,a)$. Cả hai chỗ đều nhận giá trị có sai số.

![Sơ đồ neo của chương. Khối chung ở giữa ghi "phép cực đại trên ước lượng". Nhánh trái: "mục tiêu chệch lên" dẫn tới "DQN kép". Nhánh phải: "chính sách đổi đột ngột" dẫn tới "chính sách tham số hóa", "định lý gradient chính sách", rồi "REINFORCE". Hai nhánh gặp nhau ở khối "Tổng kết".](img/lec-09/anchor-max-deck.svg)

Nhánh trái của hình giữ phép cực đại khi chọn hành động trong mục tiêu, nhưng đánh giá hành động được chọn bằng một bản ước lượng khác. Nhánh phải bỏ phép cực đại khỏi bước chọn hành động bằng cách học trực tiếp một chính sách khả vi.

<!-- note-topic-id: lec-09-topic-01 -->
### 1.1 Mục tiêu DQN chệch lên

::: example Ví dụ 09.1 (Mục tiêu DQN cuối lượt 1 lấy giá trị của hành động nhanh ở Nóng)
**Dữ kiện.** Cuối Ví dụ 08.11, sau bốn bước môi trường của lượt 1, mạng trực tuyến có $\theta=(\tfrac38;-\tfrac{129}{64})$ và mạng mục tiêu có $\theta^-=(\tfrac38;\tfrac{15}{32})$, đồng bộ ở $k_{\mathrm{opt}}=2$; $\gamma=\tfrac12$.

**Hai mạng ở Nóng.** Với $o=2$:

$$
\mathbf q_\theta(2)=2\,(\tfrac38;-\tfrac{129}{64})=(\tfrac34;-\tfrac{129}{32}),\qquad \mathbf q_{\theta^-}(2)=2\,(\tfrac38;\tfrac{15}{32})=(\tfrac34;\tfrac{15}{16}).
$$

**Mục tiêu DQN của $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$.**

$$
y=2+\tfrac12\max(\tfrac34;\tfrac{15}{16})=2+\tfrac12\cdot\tfrac{15}{16}=\tfrac{79}{32}.
$$

**So với giá trị đúng.** Mục tiêu đúng của $\tau_0$ là $2+\tfrac12v_*(\mathrm N)=2+\tfrac12\cdot\tfrac52=\tfrac{13}4$. Phép cực đại chọn nhanh vì mạng mục tiêu báo $\tfrac{15}{16}$ cho nhanh ở Nóng, trong khi $q_*(\mathrm N,\mathrm{nh})=-10$ là giá trị hành động nhỏ nhất của xe đua: chệch lên nằm ở giá trị của hành động được chọn. Mạng trực tuyến đã học từ $\tau_3$ rằng nhanh ở Nóng có giá trị âm ($-\tfrac{129}{32}$), nhưng mạng mục tiêu chưa đồng bộ lại sau bước đó. Mục tiêu $\tfrac{79}{32}$ vẫn thấp hơn $\tfrac{13}4$, vì mạng mới học bốn bước và cả hai giá trị nó báo ở Nóng còn thấp hơn $v_*(\mathrm N)=\tfrac52$.
:::

Một mẫu chỉ cho thấy phép cực đại chọn hành động có sai số dương lớn nhất; chiều của độ chệch là một phát biểu về kỳ vọng. Trên CartPole, giá trị mạng báo vượt cận của mọi lợi tức.

::: example Ví dụ 09.2 (Giá trị ước lượng trên CartPole)
**Dữ kiện.** CartPole: mỗi bước giữ được cột cho phần thưởng $1$; $\gamma=0{,}99$; lượt bị cắt ở bước $500$. Một lần chạy notebook của Bài 08 cho, tại quan sát đầu $O_0$ của một lượt đánh giá, $\max_aQ_\theta(O_0,a)=108{,}5$, với lợi tức thực tế $G_0=99{,}3$.

**Cận của mọi lợi tức.** Mọi lợi tức chiết khấu nhỏ hơn $\sum_{k\ge0}0{,}99^k=\dfrac1{1-0{,}99}=100$; với giới hạn $500$ bước, lợi tức lớn nhất là $\dfrac{1-0{,}99^{500}}{0{,}01}\approx99{,}3$.

**So sánh.** $108{,}5-100=8{,}5>0$, nên $108{,}5$ không là giá trị đúng của chính sách nào.
:::

![Trục số từ 90 đến 110. Vạch nét đứt tại 100 ghi cận 1 chia (1 trừ gamma) của mọi lợi tức. Hình tròn tại 99,3 ghi lợi tức thực tế của một lượt cắt ở bước 500. Hình thoi tại 108,5 ghi giá trị ước lượng lớn nhất tại quan sát đầu. Ngoặc từ 100 đến 108,5 ghi vượt cận 8,5.](img/lec-09/cartpole-overestimate.svg)

Trong hình, phép cực đại trong mục tiêu là một nguồn của phần vượt $8{,}5$; sai số xấp xỉ của mạng và dữ liệu thay đổi theo hành vi là các nguồn khác.

<!-- note-topic-id: lec-09-topic-06 -->
### 1.2 Chính sách tham lam bị giới hạn và đổi đột ngột

Chỗ thứ hai của phép cực đại là bước chọn hành động. Trên xe đua với đặc trưng mức nóng, phép cực đại giới hạn những chính sách đạt được và đổi hành động đột ngột khi $\Delta$ đổi dấu.

::: example Ví dụ 09.3 (Chính sách tham lam trên đặc trưng mức nóng)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, mạng không tầng ẩn $Q_\theta(s,a)=o(s)\,\theta_a$; $J$ là lợi tức kỳ vọng từ Mát.

**Lớp chính sách tham lam.** $Q_\theta(s,\mathrm{nh})-Q_\theta(s,\mathrm{ch})=o(s)\,\Delta$ với $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$, cùng dấu ở Mát và Nóng vì $o(s)>0$. Chính sách tham lam là "luôn chậm" khi $\Delta<0$ và "luôn nhanh" khi $\Delta>0$ (Ví dụ 07.13).

**Giá trị của hai chính sách.** "Luôn chậm" ở lại Mát và nhận $1$ mỗi bước: $J=\dfrac1{1-\frac12}=2$. "Luôn nhanh": $v(\mathrm N)=-10$ và $v(\mathrm M)=2+\tfrac12\bigl(\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)\bigr)$, nên $\tfrac34v(\mathrm M)=2-\tfrac52=-\tfrac12$ và $J=-\tfrac23$.

**Đổi đột ngột trong Ví dụ 08.11.** Qua các bước $t=2,3,4$, $\theta$ đi $(\tfrac14;\tfrac14)\to(\tfrac38;\tfrac{15}{32})\to(\tfrac38;-\tfrac{129}{64})$, nên $\mathbf q_\theta(2)$ đi $(\tfrac12;\tfrac12)\to(\tfrac34;\tfrac{15}{16})\to(\tfrac34;-\tfrac{129}{32})$: hành động tham lam ở Nóng là đồng hạng, rồi nhanh, rồi chậm. Xác suất chọn nhanh ở Nóng nhảy giữa $0$ và $1$.

**Một chính sách ngẫu nhiên.** Chọn nhanh với xác suất $p_{\mathrm M}=\tfrac14$ ở Mát và $p_{\mathrm N}=\tfrac1{10}$ ở Nóng cho $J>2$: hệ Bellman kỳ vọng hai ẩn rút gọn thành $9v(\mathrm M)=20+v(\mathrm N)$ và $31v(\mathrm N)=9v(\mathrm M)-4$, nên $J=v(\mathrm M)=\tfrac{308}{135}\approx2{,}28$.
:::

Chính sách ngẫu nhiên này dùng cùng đặc trưng mức nóng: xác suất chọn nhanh ở trạng thái $s$ là $\Lambda(o(s)\Delta)$ với $\Delta=-\ln3$, vì $\Lambda(-\ln3)=\tfrac14$ và $\Lambda(-2\ln3)=\tfrac1{10}$; xác suất này đổi liên tục theo $\theta$. Cùng các $\theta$ của Ví dụ 08.11, $\Lambda(2\Delta)$ đi $0{,}5\to0{,}547\to0{,}008$ thay cho đồng hạng, $1$, $0$. Chính sách tối ưu $\pi_*$ cho $J=\tfrac72$ nhưng cần nhanh ở Mát và chậm ở Nóng, nên không là chính sách tham lam nào trên đặc trưng này.

<!-- note-topic-id: lec-09-topic-16 -->
### 1.3 Hai bài toán của chương

Bài toán thứ nhất giữ khung của DQN. Đầu vào là các mẫu chuyển $(O_i,A_i,R_i,O'_i,Z_i)$ trong bộ nhớ phát lại, cùng mạng trực tuyến và mạng mục tiêu. Đầu ra là một mục tiêu bootstrap không chệch lên khi các giá trị ước lượng có sai số. Tác tử không biết $q_*$, và sai số của các giá trị mạng báo không quan sát được.

Bài toán thứ hai bỏ hàm giá trị khỏi bước chọn hành động. Đầu vào là các lượt do chính chính sách $\pi_\theta$ sinh ra, không có mô hình $p$. Đầu ra là tham số $\theta$ cực đại hóa lợi tức kỳ vọng từ trạng thái đầu, trong một lớp chính sách khả vi theo $\theta$. Tác tử chỉ có các lượt đã chạy, nên phải ước lượng mọi đại lượng từ chúng.

Hai bài toán nối nhau qua phép cực đại. DQN kép vẫn chọn hành động bằng phép cực đại, nên trên xe đua với đặc trưng mức nóng nó chỉ đạt các chính sách tham lam, với lợi tức kỳ vọng từ Mát không quá $2$; bài toán thứ hai tìm một chính sách ngẫu nhiên tốt hơn trên cùng đặc trưng.

<!-- note-topic-id: lec-09-topic-18 -->
### 1.4 Ứng dụng

- **DQN kép trên Atari.** van Hasselt, Guez và Silver (2016) đổi đúng một dòng của DQN, dòng tính mục tiêu, và chạy trên $49$ trò Atari với cùng kiến trúc và siêu tham số của DQN.
- **Mạng chính sách của AlphaGo.** Mạng chính sách học tăng cường của AlphaGo được khởi tạo bằng trọng số của một mạng học có giám sát trên nước đi của chuyên gia, rồi được cải thiện bằng gradient chính sách qua các ván tự chơi; nó thắng hơn $80\%$ số ván khi đấu với mạng học có giám sát (Sutton và Barto 2018, tr. 444–446).
- **Notebook của chương.** `thuc-hanh-double-dqn-reinforce-cartpole-lunarlander-flappybird.ipynb` chạy DQN, DQN kép và REINFORCE trên CartPole, Lunar Lander và Flappy Bird; `thuc-hanh-double-dqn-reinforce-breakout.ipynb` chạy DQN kép và REINFORCE trên Breakout.

**Câu hỏi tự kiểm tra.**

1. Ở Ví dụ 09.1, nếu mạng mục tiêu vừa đồng bộ, $\theta^-=\theta=(\tfrac38;-\tfrac{129}{64})$, mục tiêu DQN của $\tau_0$ bằng bao nhiêu?
2. Với đặc trưng mức nóng, có $\theta$ nào làm chính sách tham lam chọn nhanh ở Mát và chậm ở Nóng không? Giải thích bằng dấu của $o(s)\Delta$.
3. Với $\gamma=0{,}9$ và phần thưởng $1$ mỗi bước như CartPole, cận của mọi lợi tức chiết khấu là bao nhiêu?

::: solution Lời giải câu hỏi tự kiểm tra
1. $\mathbf q_\theta(2)=(\tfrac34;-\tfrac{129}{32})$, cực đại là $\tfrac34$ của chậm, nên $y=2+\tfrac12\cdot\tfrac34=\tfrac{19}8$.
2. Không. Chọn nhanh ở Mát cần $1\cdot\Delta>0$, chọn chậm ở Nóng cần $2\Delta<0$; hai điều kiện mâu thuẫn.
3. $\sum_{k\ge0}0{,}9^k=\dfrac1{1-0{,}9}=10$.
:::

Mục tiêu DQN của $\tau_0$ ở Ví dụ 09.1 lấy giá trị lớn nhất trong hai giá trị có sai số, nhưng một mẫu không cho biết sai số ấy đẩy mục tiêu về phía nào theo kỳ vọng.

## 2. Chệch dương của phép cực đại và DQN kép

Chúng ta xét phép cực đại trên các ước lượng không chệch tại một trạng thái, rồi sửa mục tiêu của DQN.

<!-- note-topic-id: lec-09-topic-02 -->
### 2.1 Độ chệch của phép cực đại

::: definition Định nghĩa 09.1 (Độ chệch của phép cực đại)
Xét một trạng thái cố định với tập hành động hữu hạn $\mathcal A$. Với mỗi $a\in\mathcal A$, $q_a$ là giá trị đúng của hành động $a$ và $\widehat Q_a=q_a+\xi_a$ là ước lượng của nó, với nhiễu $\xi_a$ khả tích. Ước lượng $\widehat Q_a$ không chệch khi $\mathbb E[\xi_a]=0$. **Độ chệch của phép cực đại** (maximization bias) là

$$
\beta=\mathbb E\Bigl[\max_{a\in\mathcal A}\widehat Q_a\Bigr]-\max_{a\in\mathcal A}q_a .
$$

Khi $\beta>0$, phép cực đại **đánh giá cao** (overestimation) giá trị lớn nhất, hay chệch lên; khi $\beta<0$, nó chệch xuống.
:::

Nhận xét 06.26 gọi hiện tượng này là thiên lệch cực đại. Trong mục tiêu DQN, $\widehat Q_a$ đóng vai $Q_{\theta^-}(O'_i,a)$ và $q_a$ đóng vai $q_*(O'_i,a)$.

::: example Ví dụ 09.4 (Độ chệch ở Mát và ở Nóng)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$. Nhiễu $\xi_{\mathrm{ch}}$, $\xi_{\mathrm{nh}}$ độc lập, mỗi nhiễu bằng $-1$ hay $1$ với xác suất $\tfrac12$, nên mỗi ước lượng không chệch.

**Ở Mát**, $q=(q_*(\mathrm M,\mathrm{ch});q_*(\mathrm M,\mathrm{nh}))=(\tfrac{11}4;\tfrac72)$. Bốn cặp đồng xác suất $\tfrac14$:

| $(\widehat Q_{\mathrm{ch}};\widehat Q_{\mathrm{nh}})$ | $(\tfrac74;\tfrac52)$ | $(\tfrac74;\tfrac92)$ | $(\tfrac{15}4;\tfrac52)$ | $(\tfrac{15}4;\tfrac92)$ |
|---|---|---|---|---|
| $\max_a\widehat Q_a$ | $\tfrac52$ | $\tfrac92$ | $\tfrac{15}4$ | $\tfrac92$ |

$$
\mathbb E\bigl[\max_a\widehat Q_a\bigr]=\tfrac14\bigl(\tfrac{10}4+\tfrac{18}4+\tfrac{15}4+\tfrac{18}4\bigr)=\tfrac{61}{16},\qquad \beta=\tfrac{61}{16}-\tfrac{56}{16}=\tfrac5{16}.
$$

Mục tiêu của $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$ là $1+\gamma\max_a\widehat Q_a$, nên chệch $\gamma\beta=\tfrac5{32}$.

**Ở Nóng**, $q=(\tfrac52;-10)$. Với mọi cặp nhiễu, $\widehat Q_{\mathrm{ch}}\ge\tfrac32>-9\ge\widehat Q_{\mathrm{nh}}$, nên cực đại luôn là $\widehat Q_{\mathrm{ch}}$, $\mathbb E[\max_a\widehat Q_a]=\tfrac52$ và $\beta=0$.
:::

![Hai khung cùng bố cục. Khung Mát: bốn cặp ước lượng của chậm và nhanh, ô cực đại của mỗi cặp được tô; trung bình của cực đại là 61/16, cao hơn 7/2, độ chệch 5/16. Khung Nóng: cực đại luôn ở chậm; trung bình 5/2, độ chệch 0.](img/lec-09/max-bias-mat-nong.svg)

Ở Mát, hai giá trị đúng cách nhau $\tfrac34$, nhỏ hơn $2$, độ lệch lớn nhất mà hai nhiễu $\pm1$ tạo ra giữa hai ước lượng, nên ở cặp $(\tfrac{15}4;\tfrac52)$ hành động chậm thắng với giá trị $\tfrac{15}4>\tfrac72$, và ở cặp $(\tfrac74;\tfrac92)$ nhiễu dương của nhanh đi thẳng vào cực đại. Ở Nóng, hai giá trị cách nhau $\tfrac{25}2$, nên nhiễu không đổi được hành động thắng. Tổng quát, với hai hành động có giá trị đúng cách nhau $d\ge0$ và nhiễu $\pm c$ độc lập, $\beta=\max\bigl(0;\tfrac{2c-d}4\bigr)$ (Bài tập 09.2); ở Mát, $c=1$, $d=\tfrac34$ cho $\tfrac5{16}$.

Bỏ giả thiết không chệch thì dấu của $\beta$ không còn xác định. Ước lượng tất định $\widehat Q_a=q_a-1$ có $\mathbb E[\xi_a]=-1$, vi phạm giả thiết không chệch, và cho $\max_a\widehat Q_a=\max_aq_a-1$, tức $\beta=-1<0$. Ngược lại, trừ $\tfrac18$ khỏi cả hai ước lượng ở Mát của Ví dụ 09.4 làm mỗi ước lượng chệch xuống, nhưng vẫn cho $\beta=\tfrac5{16}-\tfrac18=\tfrac3{16}>0$.

::: proposition Mệnh đề 09.2 (Phép cực đại trên ước lượng không chệch chệch lên)
**Giả thiết.** $\mathcal A$ hữu hạn; các $\widehat Q_a$, $a\in\mathcal A$, là biến ngẫu nhiên khả tích trên cùng một không gian xác suất, không chệch: $\mathbb E[\widehat Q_a]=q_a$.

**Kết luận.** $\beta\ge0$. Dấu bằng xảy ra khi và chỉ khi có một $a^\circ\in\arg\max_aq_a$ với $\widehat Q_{a^\circ}=\max_a\widehat Q_a$ hầu chắc chắn.
:::

::: proof Chứng minh
**Bất đẳng thức.** Lấy $a^\circ\in\arg\max_aq_a$. Ở mọi hiện thực, $\max_a\widehat Q_a\ge\widehat Q_{a^\circ}$. Lấy kỳ vọng hai vế: $\mathbb E[\max_a\widehat Q_a]\ge\mathbb E[\widehat Q_{a^\circ}]=q_{a^\circ}=\max_aq_a$, tức $\beta\ge0$.

**Dấu bằng.** Biến $D=\max_a\widehat Q_a-\widehat Q_{a^\circ}$ không âm và có $\mathbb E[D]=\beta$. Một biến không âm có kỳ vọng $0$ khi và chỉ khi nó bằng $0$ hầu chắc chắn, nên $\beta=0$ khi và chỉ khi $D=0$ hầu chắc chắn. Nếu điều đó đúng với một $a^\circ$ thì $\beta=0$; ngược lại, $\beta=0$ cho $D=0$ với mọi $a^\circ\in\arg\max_aq_a$. $\square$
:::

Cũng có thể dùng bất đẳng thức Jensen: hàm $x\mapsto\max_ax_a$ lồi, nên $\mathbb E[\max_a\widehat Q_a]\ge\max_a\mathbb E[\widehat Q_a]$. Ở Nóng, $a^\circ=\mathrm{ch}$ thắng ở mọi cặp, đúng điều kiện dấu bằng; ở Mát, $a^\circ=\mathrm{nh}$ thua ở cặp $(\tfrac{15}4;\tfrac52)$, nên $\beta>0$.

Độ chệch tăng theo số hành động có giá trị gần nhau. Với $m$ hành động cùng giá trị đúng và nhiễu $\pm1$ độc lập, cực đại bằng $1$ trừ khi mọi nhiễu bằng $-1$, với xác suất $2^{-m}$, nên $\beta=1-2\cdot2^{-m}=1-2^{1-m}$: $\tfrac12$ với $m=2$, $\tfrac78$ với $m=4$.

**Trong thực hành.** Trong DQN, nhiễu là sai số của mạng mục tiêu, các sai số này phụ thuộc nhau vì dùng chung tham số, và không có gì bảo đảm chúng không chệch. Phép cực đại ưu tiên hành động có sai số dương lớn. Qua bootstrap, độ chệch ở trạng thái kế đi vào mục tiêu của cặp trước, rồi vào ước lượng của cặp đó, và ước lượng ấy lại đứng trong phép cực đại của các mục tiêu khác.

<!-- note-topic-id: lec-09-topic-17 -->
### 2.2 Ước lượng kép

Trong chứng minh của Mệnh đề 09.2, cùng một vector $\widehat Q$ vừa quyết định hành động thắng vừa cho giá trị báo về. Tách hai vai đó bằng hai bản ước lượng.

::: definition Định nghĩa 09.3 (Ước lượng kép)
Cho hai vector ước lượng $\widehat Q^A=(\widehat Q^A_a)_{a\in\mathcal A}$ và $\widehat Q^B=(\widehat Q^B_a)_{a\in\mathcal A}$ tại cùng một trạng thái. Bản $A$ chọn hành động $a^*=\arg\max_a\widehat Q^A_a$, hòa thì chọn hành động đứng trước trong một thứ tự cố định (trên xe đua là chậm). **Ước lượng kép** (double estimator) của $\max_aq_a$ là $\widehat Q^B_{a^*}$: giá trị bản $B$ báo cho hành động bản $A$ chọn. Phép cực đại $\max_a\widehat Q^A_a$ dùng một bản cho cả hai việc và được gọi là ước lượng đơn (single estimator).
:::

Ở Mát, lấy $\widehat Q^B$ độc lập với $\widehat Q^A$ và cùng phân phối nhiễu như Ví dụ 09.4. Bản $A$ chọn nhanh ở ba cặp $(\tfrac74;\tfrac52)$, $(\tfrac74;\tfrac92)$, $(\tfrac{15}4;\tfrac92)$, và chọn chậm ở cặp $(\tfrac{15}4;\tfrac52)$. Khi biết bản $A$, kỳ vọng của $\widehat Q^B_{a^*}$ là $q_{a^*}$, nên

$$
\mathbb E\bigl[\widehat Q^B_{a^*}\bigr]=\tfrac34\cdot\tfrac72+\tfrac14\cdot\tfrac{11}4=\tfrac{42}{16}+\tfrac{11}{16}=\tfrac{53}{16},
$$

chệch $\tfrac{53}{16}-\tfrac{56}{16}=-\tfrac3{16}$. Ở Nóng, bản $A$ luôn chọn chậm, nên độ chệch bằng $0$. Mục tiêu kỳ vọng của $\tau_1$ thành $1+\tfrac12\cdot\tfrac{53}{16}=\tfrac{85}{32}$, so với giá trị đúng $1+\tfrac12\cdot\tfrac72=\tfrac{88}{32}$ và $1+\tfrac12\cdot\tfrac{61}{16}=\tfrac{93}{32}$ của ước lượng đơn.

![Ở Mát: bốn cặp ước lượng của bản A, mỗi cặp ghi hành động bản A chọn (nhanh ba lần, chậm một lần); bên dưới, bản B đánh giá hành động đó. Kỳ vọng ba phần tư nhân 7/2 cộng một phần tư nhân 11/4 bằng 53/16, chệch âm 3/16.](img/lec-09/double-estimator-mat.svg)

Hình cho thấy nhiễu của bản $A$ chỉ quyết định hành động nào được đánh giá; giá trị đọc từ bản $B$ không mang nhiễu đó. Khi $\widehat Q^B=\widehat Q^A$, ước lượng kép thành $\widehat Q^A_{a^*}=\max_a\widehat Q^A_a$: phép cực đại là trường hợp riêng của ước lượng kép khi hai bản trùng nhau, và ở Mát cho lại $\tfrac{61}{16}$. Trường hợp này vi phạm giả thiết độc lập của mệnh đề sau.

::: proposition Mệnh đề 09.4 (Ước lượng kép không chệch lên)
**Giả thiết.** $\mathcal A$ hữu hạn; $\widehat Q^A$ và $\widehat Q^B$ là hai vector ngẫu nhiên độc lập; mỗi $\widehat Q^B_a$ khả tích và $\mathbb E[\widehat Q^B_a]=q_a$; $a^*$ là một hàm của $\widehat Q^A$.

**Kết luận.** $\mathbb E[\widehat Q^B_{a^*}]=\mathbb E[q_{a^*}]\le\max_aq_a$. Dấu bằng xảy ra khi và chỉ khi $a^*\in\arg\max_aq_a$ hầu chắc chắn.
:::

::: proof Chứng minh
**Điều kiện theo bản $A$.** Vì $a^*$ là hàm của $\widehat Q^A$ và $\widehat Q^B$ độc lập với $\widehat Q^A$,

$$
\mathbb E\bigl[\widehat Q^B_{a^*}\bigm|\widehat Q^A\bigr]=\sum_{a\in\mathcal A}\mathbf 1\{a^*=a\}\,\mathbb E\bigl[\widehat Q^B_a\bigr]=q_{a^*}.
$$

**Lấy kỳ vọng.** Theo tính chất tháp, $\mathbb E[\widehat Q^B_{a^*}]=\mathbb E\bigl[\mathbb E[\widehat Q^B_{a^*}\mid\widehat Q^A]\bigr]=\mathbb E[q_{a^*}]$, và $q_{a^*}\le\max_aq_a$ ở mọi hiện thực.

**Dấu bằng.** $\max_aq_a-q_{a^*}\ge0$ có kỳ vọng $0$ khi và chỉ khi nó bằng $0$ hầu chắc chắn, tức $a^*\in\arg\max_aq_a$ hầu chắc chắn. $\square$
:::

Kết luận vẫn đúng khi bản $A$ chệch và khi các thành phần của mỗi vector phụ thuộc nhau. Khi bản $A$ chọn sai với xác suất dương, ước lượng kép chệch xuống, như $-\tfrac3{16}$ ở Mát; ở ví dụ này, độ lớn $\tfrac3{16}$ nhỏ hơn độ chệch $\tfrac5{16}$ của ước lượng đơn.

<!-- note-topic-id: lec-09-topic-03 -->
### 2.3 Thuật toán DQN kép và cài đặt

Mục tiêu DQN dùng mạng mục tiêu $\theta^-$ vừa để chọn vừa để đánh giá hành động tại $O'_i$, tức là ước lượng đơn. DQN đã có sẵn một mạng thứ hai, mạng trực tuyến $\theta$. DQN kép (van Hasselt, Guez và Silver 2016) giao cho mạng trực tuyến vai bản $A$, chọn hành động, và cho mạng mục tiêu vai bản $B$, đánh giá hành động đó.

::: example Ví dụ 09.5 (Một mục tiêu DQN kép trên $\tau_0$)
**Dữ kiện.** Như Ví dụ 09.1: $\mathbf q_\theta(2)=(\tfrac34;-\tfrac{129}{32})$, $\mathbf q_{\theta^-}(2)=(\tfrac34;\tfrac{15}{16})$, $\gamma=\tfrac12$; mẫu $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $Z=0$.

**Mạng trực tuyến chọn.** $a^*=\arg\max_{a'}Q_\theta(2,a')=\mathrm{ch}$, vì $\tfrac34>-\tfrac{129}{32}$.

**Mạng mục tiêu đánh giá.** $Q_{\theta^-}(2,\mathrm{ch})=\tfrac34$, nên

$$
y^{\text{kép}}=2+\tfrac12\cdot\tfrac34=\tfrac{19}8=\tfrac{76}{32}.
$$

**So với DQN.** $y^{\mathrm{DQN}}-y^{\text{kép}}=\tfrac{79}{32}-\tfrac{76}{32}=\tfrac3{32}=\tfrac12\bigl(\tfrac{15}{16}-\tfrac34\bigr)$: hiệu là $\gamma$ nhân phần mạng mục tiêu báo thêm cho nhanh so với chậm. Cả hai mục tiêu thấp hơn mục tiêu đúng $\tfrac{13}4=\tfrac{104}{32}$, và $y^{\text{kép}}$ xa hơn: DQN kép bỏ giá trị bị đánh giá quá cao của nhanh, nhưng không sửa sai số chung của các giá trị ở Nóng.
:::

![Ở Nóng, hai hàng giá trị. Hàng trên, mạng mục tiêu: chậm 3/4, nhanh 15/16. Hàng dưới, mạng trực tuyến: chậm 3/4, nhanh âm 129/32. DQN lấy cực đại của hàng mạng mục tiêu, 15/16 của nhanh, và cho mục tiêu 79/32. DQN kép: mạng trực tuyến chọn chậm, mạng mục tiêu đánh giá chậm bằng 3/4, mục tiêu 19/8.](img/lec-09/ddqn-example.svg)

Trong hình, mũi tên của DQN kép đi từ hàng dưới lên hàng trên: hàng dưới, mạng trực tuyến, chỉ quyết định cột; giá trị được đọc ở hàng trên, mạng mục tiêu.

::: definition Định nghĩa 09.5 (Mục tiêu DQN kép)
Với mạng trực tuyến $\theta$, mạng mục tiêu $\theta^-$ và mẫu chuyển $(O_i,A_i,R_i,O'_i,Z_i)$, **mục tiêu DQN kép** là

$$
y_i=R_i+\gamma\,(1-Z_i)\,Q_{\theta^-}(O'_i,a^*_i),\qquad a^*_i=\arg\max_{a'}Q_\theta(O'_i,a'),
$$

với hòa phá theo một thứ tự cố định của $\mathcal A$. $a^*_i$ và $Q_{\theta^-}(O'_i,a^*_i)$ được tính mà không lấy gradient; $y_i$ là hằng số trong hàm mất mát $L_B(\theta)=\tfrac1{2\lvert B\rvert}\sum_i(\operatorname{sg}(y_i)-q_i)^2$ của Định nghĩa 08.4, với $\operatorname{sg}$ là phép dừng gradient. Cờ cắt ngắn $U_i$ không vào mục tiêu.
:::

::: algorithm Thuật toán 09.6 (DQN kép)
**Đầu vào.** Như Thuật toán 08.12: mạng Q $Q_\theta$ với cách khởi tạo $\theta_0$; $\gamma$; lịch khám phá $\varepsilon_t$; bước học $\alpha$; $N$; $\lvert B\rvert$; $N_{\mathrm{start}}\ge\lvert B\rvert$; $F$; $C$; ngân sách $T_{\mathrm{env}}$ bước môi trường.

**Đầu ra.** Tham số $\theta$.

`DQN-KÉP`$(T_{\mathrm{env}})$, với các tham số khác ở Đầu vào
1. $\theta\leftarrow\theta_0$; $\theta^-\leftarrow\theta$; $\mathcal D\leftarrow\varnothing$; $k_{\mathrm{opt}}\leftarrow0$; quan sát $O$.
2. Với $t=1,\dots,T_{\mathrm{env}}$:
   1. **Chọn và tương tác:** $A\leftarrow$ `CHỌN-ε-THAM-LAM`$(\mathbf q_\theta(O),\varepsilon_t)$; thực hiện $A$, quan sát $R$, $O'$, $Z$, $U$.
   2. **Lưu:** `LƯU-MẪU`$(\mathcal D,(O,A,R,O',Z,U),N)$.
   3. **Đặt lại:** nếu $Z=1$ hoặc $U=1$, bắt đầu lượt mới và gán cho $O$ quan sát đầu của lượt đó; ngược lại $O\leftarrow O'$.
   4. **Tối ưu:** nếu $\lvert\mathcal D\rvert\ge N_{\mathrm{start}}$ và $t\bmod F=0$:
      1. $B\leftarrow$ `RÚT-LÔ`$(\mathcal D,\lvert B\rvert)$;
      2. $y_i\leftarrow$ `MỤC-TIÊU-DQN-KÉP`$(R_i,O'_i,Z_i,\theta,\theta^-,\gamma)$ với mỗi mẫu $i$ của $B$ (dòng đổi so với Thuật toán 08.12);
      3. $\theta\leftarrow$ `BƯỚC-GRADIENT`$(\theta,B,y,\alpha)$; $k_{\mathrm{opt}}\leftarrow k_{\mathrm{opt}}+1$;
      4. `ĐỒNG-BỘ`$(\theta^-,\theta,k_{\mathrm{opt}},C)$.
3. Trả $\theta$.

`MỤC-TIÊU-DQN-KÉP`$(r,o',z,\theta,\theta^-,\gamma)$
1. Nếu $z=1$, trả $r$.
2. $a^*\leftarrow\arg\max_{a'}[\mathbf q_\theta(o')]_{a'}$, hòa thì chọn hành động đứng trước.
3. Trả $r+\gamma\,[\mathbf q_{\theta^-}(o')]_{a^*}$.

`CHỌN-ε-THAM-LAM`, `LƯU-MẪU`, `RÚT-LÔ`, `BƯỚC-GRADIENT`, `ĐỒNG-BỘ` như Thuật toán 08.12.
:::

::: corollary Hệ quả 09.7 (Mục tiêu DQN kép không lớn hơn mục tiêu DQN; trùng khi $\theta^-=\theta$)
**Giả thiết.** Mẫu chuyển $i$ với $Z_i=0$; $\theta$, $\theta^-$ bất kỳ; $\gamma\ge0$.

**Kết luận.** $y_i^{\text{kép}}\le y_i^{\mathrm{DQN}}$. Dấu bằng xảy ra khi $a^*_i\in\arg\max_{a'}Q_{\theta^-}(O'_i,a')$, tức hai mạng chọn cùng hành động ở $O'_i$; nói riêng, khi $\theta^-=\theta$. Khi $Z_i=1$, hai mục tiêu cùng bằng $R_i$.
:::

::: proof Chứng minh
$Q_{\theta^-}(O'_i,a^*_i)\le\max_{a'}Q_{\theta^-}(O'_i,a')$, với dấu bằng khi $a^*_i$ là một hành động cực đại của mạng mục tiêu; nhân với $\gamma\ge0$ rồi cộng $R_i$. Khi $\theta^-=\theta$, $a^*_i=\arg\max_{a'}Q_\theta(O'_i,a')$ là hành động cực đại của chính mạng đánh giá. $\square$
:::

Ngay sau mỗi lần `ĐỒNG-BỘ`, $\theta^-=\theta$, nên bước tối ưu kế tiếp của DQN kép tính đúng các mục tiêu của DQN. Hai thuật toán chỉ tách nhau khi $\theta$ đã đi khỏi $\theta^-$.

::: example Ví dụ 09.6 (Chạy tay DQN kép trên lượt 1 và bước đầu của lượt 2)
**Dữ kiện.** Như Ví dụ 08.11: xe đua, mạng không tầng ẩn, $\theta_0=(0;0)$, $\gamma=\tfrac12$, $\alpha=\tfrac14$, $N=4$, $\lvert B\rvert=2$, $N_{\mathrm{start}}=2$, $F=1$, $C=2$, hòa chọn chậm. Ở bước $t\le4$, `LƯU-MẪU` thêm $\tau_{t-1}$ của lượt 1; ở $t=5$, nó thêm $\tau'_0=(\mathrm M,\mathrm{ch},1,\mathrm M)$, chuyển đầu của lượt 2, ghi đè $\tau_0$. Các lô rút được: $\{\tau_0,\tau_1\}$, $\{\tau_1,\tau_2\}$, $\{\tau_0,\tau_3\}$, $\{\tau_2,\tau'_0\}$.

| $t$ | Lô | $y$ (DQN kép) | $q$ | $\delta$ | $\theta$ sau bước | $k_{\mathrm{opt}}$, `ĐỒNG-BỘ` | DQN ở cùng bước |
|---:|---|---|---|---|---|---|---|
| 1 | (chưa tối ưu) | | | | $(0;0)$ | $0$ | như nhau |
| 2 | $\{\tau_0,\tau_1\}$ | $(2;1)$ | $(0;0)$ | $(2;1)$ | $(\tfrac14;\tfrac14)$ | $1$ | như nhau |
| 3 | $\{\tau_1,\tau_2\}$ | $(1;2)$ | $(\tfrac12;\tfrac14)$ | $(\tfrac12;\tfrac74)$ | $(\tfrac38;\tfrac{15}{32})$ | $2$, $\theta^-\leftarrow\theta$ | như nhau |
| 4 | $\{\tau_0,\tau_3\}$ | $(\tfrac{79}{32};-10)$ | $(\tfrac{15}{32};\tfrac{15}{16})$ | $(2;-\tfrac{175}{16})$ | $(\tfrac38;-\tfrac{129}{64})$ | $3$ | như nhau |
| 5 | $\{\tau_2,\tau'_0\}$ | $(\tfrac{19}8;\tfrac{19}{16})$ | $(-\tfrac{129}{64};\tfrac38)$ | $(\tfrac{281}{64};\tfrac{13}{16})$ | $(\tfrac{61}{128};-\tfrac{751}{512})$ | $4$, $\theta^-\leftarrow\theta$ | $y=(\tfrac{79}{32};\tfrac{79}{64})$, $\theta=(\tfrac{247}{512};-\tfrac{745}{512})$ |

**Bước $t=2,3$.** $\theta^-=(0;0)$, nên $Q_{\theta^-}(O',a)=0$ với mọi $a$, và mục tiêu không phụ thuộc hành động được chọn.

**Bước $t=4$.** $\theta^-=\theta=(\tfrac38;\tfrac{15}{32})$ vừa đồng bộ ở $t=3$; theo Hệ quả 09.7, mục tiêu của $\tau_0$ là $\tfrac{79}{32}$ như DQN. Hai thuật toán cho cùng $\theta=(\tfrac38;-\tfrac{129}{64})$.

**Bước $t=5$, mục tiêu.** $\theta=(\tfrac38;-\tfrac{129}{64})\ne\theta^-=(\tfrac38;\tfrac{15}{32})$. Với $\tau_2$, mạng trực tuyến chọn chậm ở Nóng và $y=2+\tfrac12\cdot\tfrac34=\tfrac{19}8$. Với $\tau'_0$, $\mathbf q_\theta(1)=(\tfrac38;-\tfrac{129}{64})$ chọn chậm ở Mát và $y=1+\tfrac12\cdot\tfrac38=\tfrac{19}{16}$.

**Bước $t=5$, cập nhật.** Cả hai mẫu có $o=1$; $\tau_2$ chỉ đổi $\theta_{\mathrm{nh}}$, $\tau'_0$ chỉ đổi $\theta_{\mathrm{ch}}$:

$$
\theta_{\mathrm{ch}}=\tfrac38+\tfrac18\cdot\tfrac{13}{16}=\tfrac{48}{128}+\tfrac{13}{128}=\tfrac{61}{128},\qquad
\theta_{\mathrm{nh}}=-\tfrac{129}{64}+\tfrac18\cdot\tfrac{281}{64}=-\tfrac{1032}{512}+\tfrac{281}{512}=-\tfrac{751}{512}.
$$

**DQN ở bước $t=5$.** $y=(2+\tfrac12\cdot\tfrac{15}{16};\,1+\tfrac12\max(\tfrac38;\tfrac{15}{32}))=(\tfrac{79}{32};\tfrac{79}{64})$, $\delta=(\tfrac{287}{64};\tfrac{55}{64})$, nên $\theta_{\mathrm{ch}}=\tfrac{192}{512}+\tfrac{55}{512}=\tfrac{247}{512}$ và $\theta_{\mathrm{nh}}=-\tfrac{1032}{512}+\tfrac{287}{512}=-\tfrac{745}{512}$.
:::

Ở $\tau'_0$, DQN kép chọn chậm ở Mát, dù $q_*(\mathrm M,\mathrm{nh})=\tfrac72>q_*(\mathrm M,\mathrm{ch})=\tfrac{11}4$: tham số $\theta_{\mathrm{nh}}$ dùng chung cho hai trạng thái, và mẫu kết thúc $\tau_3$ ở Nóng đã kéo nó xuống. Giá trị đúng mà mục tiêu của $\tau'_0$ cần ước lượng là $1+\tfrac12\cdot\tfrac72=\tfrac{11}4$; DQN cho $\tfrac{79}{64}$, DQN kép cho $\tfrac{76}{64}$, nên trên mẫu này mục tiêu thấp hơn lại xa giá trị đúng hơn.

Hàm dưới đây cài đặt `MỤC-TIÊU-DQN-KÉP`, rồi Thuật toán 09.6; `train_double_dqn` dùng lại `Replay`, `epsilon_greedy_action`, `gradient_step_batch` và `q_net` của Bài 08, với tham số `T_env` là ngân sách $T_{\mathrm{env}}$.

```python fold
def double_dqn_target(r, o2, z, theta, theta_tgt, gamma, n_actions):
    # MỤC-TIÊU-DQN-KÉP(R, O', Z, θ, θ⁻, γ) (Định nghĩa 09.5): y = R + γ (1 − Z) Q_θ⁻(O', a*)
    # a* = argmax_a' Q_θ(O', a'): mạng trực tuyến θ chọn, mạng mục tiêu θ⁻ đánh giá; cả hai không lấy gradient
    # hòa: chọn hành động có chỉ số nhỏ nhất ("chậm"); cờ cắt ngắn U không vào mục tiêu
    if z:
        return r
    q_online = q_net(theta, o2, n_actions)
    a_star = max(range(n_actions), key=q_online.__getitem__)
    return r + gamma * q_net(theta_tgt, o2, n_actions)[a_star]
```

```python fold
def train_double_dqn(env, d, n_actions, T_env, gamma, eps_fn, alpha, N, B, N_start, F, C, rng):
    # DQN kép (Thuật toán 09.6): Thuật toán 08.12 (train_dqn) với MỤC-TIÊU-DQN-KÉP thay MỤC-TIÊU-DQN
    # T_env: ngân sách bước môi trường; tối ưu khi |D| ≥ N_start và t mod F = 0; ĐỒNG-BỘ sau mỗi C bước tối ưu
    theta = [0] * (d * n_actions)
    theta_tgt, D, k_opt = list(theta), Replay(N), 0     # θ⁻ ← θ; k_opt: bộ đếm bước tối ưu
    o, _ = env.reset()
    for t in range(1, T_env + 1):                            # t: bộ đếm bước môi trường
        a = epsilon_greedy_action(q_net(theta, o, n_actions), eps_fn(t), rng)
        o2, r, z, u, _ = env.step(a)
        D.add((o, a, r, o2, z, u))                       # LƯU-MẪU
        o = env.reset()[0] if z or u else o2             # đặt lại khi Z ∨ U
        if len(D) >= N_start and t % F == 0:
            batch = D.sample(B, rng)                     # RÚT-LÔ
            y = [double_dqn_target(r_, o2_, z_, theta, theta_tgt, gamma, n_actions)   # dòng đổi: θ chọn, θ⁻ đánh giá
                 for _, _, r_, o2_, z_, _ in batch]
            theta = gradient_step_batch(theta, batch, y, alpha, n_actions)
            k_opt += 1
            if k_opt % C == 0:                           # ĐỒNG-BỘ: θ⁻ ← θ
                theta_tgt = list(theta)
    return theta
```

<!-- note-topic-id: lec-09-topic-19 -->

::: remark Nhận xét 09.8 (Cài đặt DQN kép)
- **Ba lần tính xuôi.** Mỗi bước tối ưu tính mạng $\theta$ trên $O_i$ để lấy dự đoán $q_i$, có gradient; mạng $\theta$ trên $O'_i$ để chọn $a^*_i$, không gradient; mạng $\theta^-$ trên $O'_i$ để đánh giá. DQN cần hai lần, vì phép cực đại và giá trị cùng lấy từ $\mathbf q_{\theta^-}(O'_i)$.
- **Không gradient qua mục tiêu.** Trong PyTorch, cả $\arg\max$ theo mạng trực tuyến lẫn `gather` theo mạng mục tiêu nằm trong `torch.no_grad()`, để không dựng đồ thị tính toán cho hai lần tính xuôi trên $O'_i$. `argmax` chỉ trả chỉ số; giá trị phải đọc từ `tgt_net(O2)`, vì đọc từ `q_net(O2)` cho lại ước lượng đơn của mạng trực tuyến và đưa gradient vào mục tiêu.
- **Mặt nạ.** Phần bootstrap nhân với $1-Z_i$; cờ $U_i$ không vào mục tiêu, như Nhận xét 08.14.
- **Trong notebook.** Hàm `dqn_loss(q_net, tgt_net, batch, gamma, double=False)` của notebook chương có một nhánh `double`: `a_star = q_net(O2).argmax(dim=1, keepdim=True)`, rồi `tgt_net(O2).gather(1, a_star)`. Hàm mất mát lấy trung bình bình phương sai số, không có $\tfrac12$, như Nhận xét 08.14.
:::

<!-- note-topic-id: lec-09-topic-04 -->
### 2.4 Chi phí, kết quả thực nghiệm và phạm vi bảo đảm

::: remark Nhận xét 09.9 (Chi phí, kết quả và phạm vi của DQN kép)
**Chi phí.** So với DQN, mỗi bước tối ưu thêm một lần tính xuôi của mạng trực tuyến trên $\lvert B\rvert$ quan sát kế; không thêm tham số, không thêm bộ nhớ. van Hasselt, Guez và Silver (2016) chọn mạng mục tiêu làm bản thứ hai vì nó có sẵn trong DQN và gần như không tốn thêm tính toán.

**Kết quả trên Atari.** Trên $49$ trò, với cùng siêu tham số đã chỉnh cho DQN, điểm chuẩn hóa theo người chơi có trung vị $93{,}5\%$ ở DQN và $114{,}7\%$ ở DQN kép, trung bình $241{,}1\%$ và $330{,}3\%$ (van Hasselt và cộng sự 2016, Bảng 1). Với lượt bắt đầu từ trạng thái do người chơi tạo, trung vị là $47{,}5\%$ và $88{,}4\%$, và $116{,}7\%$ với DQN kép đã chỉnh siêu tham số (Bảng 2). Ở Wizard of Wor và Asterix, giá trị ước lượng của DQN tăng vọt đúng lúc điểm giảm (Hình 3). Ở Pong, DQN đạt chính sách tối ưu dù hơi đánh giá cao.

**Trong một tác tử nhiều thành phần.** Rainbow ghép sáu mở rộng của DQN: DQN kép (double DQN), phát lại ưu tiên (prioritized replay), mạng tách hai nhánh (dueling networks), mục tiêu nhiều bước (multi-step targets), học phân phối của lợi tức (distributional RL) và mạng nhiễu (noisy nets). Bỏ riêng DQN kép khỏi Rainbow làm trung vị điểm thay đổi ít, có trò lợi, có trò hại. Trong Rainbow, giá trị bị giới hạn trong giá đỡ $[-10,10]$ của phân phối lợi tức, trong khi lợi tức thật thường lớn hơn $10$, nên tác tử bỏ DQN kép đánh giá thấp chứ không đánh giá cao (Hessel và cộng sự 2018, tr. 6).

**Giới hạn.** Mạng mục tiêu là bản sao trễ của mạng trực tuyến, học trên cùng bộ nhớ, nên Mệnh đề 09.4 cho hướng giảm độ chệch, không cho số; ước lượng kép cũng có thể chệch xuống. Xấp xỉ hàm, bootstrap và học khác chính sách vẫn có mặt, nên bộ ba bất ổn của Nhận xét 08.17 vẫn áp dụng cho DQN kép.
:::

<!-- note-topic-id: lec-09-topic-05 -->
### 2.5 Q-learning kép dạng bảng

Q-learning kép (Double Q-learning; van Hasselt 2010) dùng học kép (double learning) trên bảng: nó giữ hai bảng $Q_1$, $Q_2$, và ở mỗi bước, một đồng xu chọn bảng được cập nhật. Bảng được cập nhật chọn hành động ở trạng thái kế, bảng kia đánh giá. Khác DQN kép, bản thứ hai là một bảng học riêng, không phải bản sao trễ. Hai bảng vẫn phụ thuộc nhau, vì mục tiêu của bảng này lấy giá trị của bảng kia, nên Mệnh đề 09.4 chỉ cho định hướng, và Q-learning kép có thể chệch xuống (van Hasselt 2010, tr. 4).

::: algorithm Thuật toán 09.10 (Q-learning kép dạng bảng)
**Đầu vào.** Như Thuật toán 06.22, với bước học $\alpha$; chính sách hành vi là chính sách $\varepsilon$-tham lam theo $Q_1+Q_2$.

**Đầu ra.** Hai bảng $Q_1$, $Q_2$; chính sách học được là chính sách tham lam theo $Q_1+Q_2$.

Như `Q-LEARNING` của Thuật toán 06.22, với hai bảng khởi tạo bằng $0$ và hai dòng đổi:
- dòng 2.2: $A_t\leftarrow$ `CHỌN-ε-THAM-LAM`$(Q_1+Q_2,S_t,\varepsilon)$;
- dòng 2.3: với xác suất $\tfrac12$, `CẬP-NHẬT-KÉP`$(Q_1,Q_2,S_t,A_t,R_{t+1},S_{t+1})$; ngược lại `CẬP-NHẬT-KÉP`$(Q_2,Q_1,S_t,A_t,R_{t+1},S_{t+1})$.

`CẬP-NHẬT-KÉP`$(Q_u,Q_e,s,a,r,s')$
1. Nếu $s'$ kết thúc, $y\leftarrow r$; ngược lại $a^*\leftarrow\arg\max_{a'}Q_u(s',a')$, hòa thì chọn hành động đứng trước, và $y\leftarrow r+\gamma\,Q_e(s',a^*)$.
2. $Q_u(s,a)\leftarrow Q_u(s,a)+\alpha\,[y-Q_u(s,a)]$.
:::

::: example Ví dụ 09.7 (Q-learning kép trên lượt 1)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $\alpha=\tfrac14$, $Q_1=Q_2=0$; lượt 1; đồng xu lần lượt chọn $Q_1$, $Q_2$, $Q_1$, $Q_2$; hòa chọn chậm.

| Bước | Mẫu | Bảng cập nhật | $a^*$ | $y$ | Giá trị mới |
|---:|---|---|---|---|---|
| 0 | $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $Q_1$ | chậm, theo $Q_1(\mathrm N,\cdot)=(0;0)$ | $2+\tfrac12Q_2(\mathrm N,\mathrm{ch})=2$ | $Q_1(\mathrm M,\mathrm{nh})=\tfrac12$ |
| 1 | $(\mathrm N,\mathrm{ch},1,\mathrm M)$ | $Q_2$ | chậm, theo $Q_2(\mathrm M,\cdot)=(0;0)$ | $1+\tfrac12Q_1(\mathrm M,\mathrm{ch})=1$ | $Q_2(\mathrm N,\mathrm{ch})=\tfrac14$ |
| 2 | $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $Q_1$ | chậm, theo $Q_1(\mathrm N,\cdot)=(0;0)$ | $2+\tfrac12\cdot\tfrac14=\tfrac{17}8$ | $Q_1(\mathrm M,\mathrm{nh})=\tfrac12+\tfrac14\bigl(\tfrac{17}8-\tfrac12\bigr)=\tfrac{29}{32}$ |
| 3 | $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ | $Q_2$ | — | $-10$ | $Q_2(\mathrm N,\mathrm{nh})=-\tfrac52$ |

**So với Q-learning một bảng.** Ở bước 1, Q-learning dùng $\max_{a'}Q(\mathrm M,a')=Q(\mathrm M,\mathrm{nh})=\tfrac12$, chính giá trị bước 0 vừa ghi, nên $y=\tfrac54$ và $Q(\mathrm N,\mathrm{ch})=\tfrac5{16}$. Ở Q-learning kép, bảng $Q_2$ chọn ở Mát và bảng $Q_1$ đánh giá chậm bằng $0$, nên $y=1$. Ở bước 2, Q-learning dùng $y=2+\tfrac12\max(\tfrac5{16};0)=\tfrac{69}{32}$ và cho $Q(\mathrm M,\mathrm{nh})=\tfrac12+\tfrac14\bigl(\tfrac{69}{32}-\tfrac12\bigr)=\tfrac{117}{128}$; bước 3 cho $Q(\mathrm N,\mathrm{nh})=-\tfrac52$. Hết lượt, các giá trị của Q-learning kép, $Q_1(\mathrm M,\mathrm{nh})=\tfrac{116}{128}$ và $Q_2(\mathrm N,\mathrm{ch})=\tfrac14$, đều nhỏ hơn $\tfrac{117}{128}$ và $\tfrac5{16}$ của Q-learning một bảng.
:::

```python fold
def double_q_update(Q_upd, Q_eval, s, a, r, s2, z, alpha, gamma):
    # dòng đổi của Q-learning kép (Thuật toán 09.10) cho bảng được đồng xu chọn:
    # a* = argmax_a' Q_upd(S', a') (hòa: chỉ số nhỏ nhất, "chậm"); y = R + γ (1 − Z) Q_eval(S', a*)
    # Q_upd(S, A) ← Q_upd(S, A) + α (y − Q_upd(S, A)); bảng: Q[s] là danh sách giá trị theo hành động
    a_star = max(range(len(Q_upd[s2])), key=Q_upd[s2].__getitem__)
    y = r + gamma * (1 - z) * Q_eval[s2][a_star]
    Q_upd[s][a] += alpha * (y - Q_upd[s][a])
    return a_star, y
```

Q-learning kép hội tụ với xác suất $1$ tới $q_*$ (van Hasselt 2010, Định lý 1) khi:

- MDP hữu hạn và ergodic: dưới mỗi chính sách dừng, từ mọi trạng thái đều tới được mọi trạng thái;
- $\gamma\in[0,1)$ và giá trị lưu ở dạng bảng;
- cả hai bảng được cập nhật vô hạn lần ở mọi cặp trạng thái–hành động;
- bước học $\alpha_t(s,a)\in[0,1]$ thỏa điều kiện Robbins–Monro $\sum_t\alpha_t(s,a)=\infty$, $\sum_t\alpha_t(s,a)^2<\infty$, và bằng $0$ ngoài cặp được cập nhật;
- phương sai phần thưởng hữu hạn.

Bài báo chỉ trình bày phác thảo chứng minh. Q-learning kép cần gấp đôi bộ nhớ của Q-learning nhưng không tăng lượng tính toán ở mỗi bước.

**Câu hỏi tự kiểm tra.**

1. Ở Ví dụ 09.4, đổi nhiễu thành $\pm\tfrac14$ ở Mát. Tính $\beta$.
2. Ở Ví dụ 09.6, giả sử $C=1$. DQN kép và DQN có cho cùng $\theta$ sau bước $t=5$ không? Giải thích.
3. Ở bước 2 của Ví dụ 09.7, nếu bảng $Q_1$ vừa chọn vừa đánh giá hành động ở Nóng, mục tiêu bằng bao nhiêu? So với $\tfrac{17}8$.

::: solution Lời giải câu hỏi tự kiểm tra
1. $d=\tfrac34>2c=\tfrac12$, nên $\beta=\max\bigl(0;\tfrac{1/2-3/4}4\bigr)=0$: với $\widehat Q_{\mathrm{nh}}\ge\tfrac{13}4>\tfrac{12}4\ge\widehat Q_{\mathrm{ch}}$, nhanh luôn thắng.
2. Có. Với $C=1$, sau mỗi bước tối ưu $\theta^-\leftarrow\theta$, nên trước mỗi bước tối ưu $\theta^-=\theta$; theo Hệ quả 09.7, hai mục tiêu trùng nhau ở mọi bước, và quy nạp theo $t$ cho cùng $\theta$.
3. $Q_1(\mathrm N,\cdot)=(0;0)$, nên $y=2+\tfrac12\max(0;0)=2$, nhỏ hơn $\tfrac{17}8$. Ước lượng kép không phải lúc nào cũng cho mục tiêu thấp hơn: ở đây bảng $Q_2$ đã học $Q_2(\mathrm N,\mathrm{ch})=\tfrac14$ từ bước 1, còn $Q_1(\mathrm N,\cdot)$ vẫn bằng $0$.
:::

DQN kép bớt độ chệch của mục tiêu, nhưng chính sách học được vẫn là chính sách tham lam theo giá trị ước lượng, nên trên đặc trưng mức nóng vẫn chỉ là "luôn chậm" hay "luôn nhanh".

## 3. Chính sách tham số hóa và định lý gradient chính sách

Từ mục này, $\theta$ là tham số của chính sách, và chúng ta học trực tiếp $\theta$ bằng gradient của lợi tức kỳ vọng.

<!-- note-topic-id: lec-09-topic-09 -->
### 3.1 Chính sách tham số hóa

::: definition Định nghĩa 09.11 (Chính sách tham số hóa)
Cho $\theta\in\mathbb R^d$. Một **chính sách tham số hóa** (parameterized policy) là một họ $\{\pi_\theta\}$, trong đó với mỗi $s\in\mathcal S$, $\pi_\theta(\cdot\mid s)$ là một phân phối trên $\mathcal A$: hàm xác suất khi $\mathcal A$ hữu hạn, hàm mật độ khi $\mathcal A=\mathbb R$. Với mỗi $s$, $a$, ánh xạ $\theta\mapsto\pi_\theta(a\mid s)$ khả vi và $\pi_\theta(a\mid s)>0$.
:::

Tác tử dùng $\pi_\theta$ theo hai cách: để điều khiển, nó lấy mẫu $A_t\sim\pi_\theta(\cdot\mid S_t)$; để học, nó chỉnh $\theta$ sao cho hành động dẫn tới lợi tức cao có xác suất lớn hơn. Chính sách tham số hóa là một chính sách trên trạng thái (Nhận xét 02.12), có thêm một tham số khả vi.

::: definition Định nghĩa 09.12 (Chính sách softmax và chính sách Gaussian)
(a) Cho $\mathcal A$ hữu hạn và **sở thích hành động** (action preference) $h(s,a,\theta)\in\mathbb R$ khả vi theo $\theta$. **Chính sách softmax** là

$$
\pi_\theta(a\mid s)=\frac{e^{h(s,a,\theta)}}{\sum_{b\in\mathcal A}e^{h(s,b,\theta)}}.
$$

Với vector đặc trưng $x(s,a)\in\mathbb R^d$ cố định, **sở thích tuyến tính** là $h(s,a,\theta)=\theta^\top x(s,a)$.

(b) Cho $\mathcal A=\mathbb R$, đặc trưng trạng thái $x(s)\in\mathbb R^d$ cố định và độ lệch chuẩn $\sigma>0$ cố định. **Chính sách Gaussian** lấy hành động theo phân phối chuẩn (Gaussian) $\mathcal N\bigl(\mu_\theta(s),\sigma^2\bigr)$, với trung bình $\mu_\theta(s)=\theta^\top x(s)$:

$$
\pi_\theta(a\mid s)=\frac1{\sqrt{2\pi}\,\sigma}\exp\Bigl(-\frac{(a-\mu_\theta(s))^2}{2\sigma^2}\Bigr).
$$
:::

Softmax đổi sở thích thành xác suất bằng hàm mũ rồi chuẩn hóa. Mọi hành động có xác suất dương, và cộng cùng một hằng vào mọi sở thích không đổi chính sách. Với hai hành động, $\pi_\theta(a_1\mid s)=\Lambda\bigl(h(s,a_1,\theta)-h(s,a_2,\theta)\bigr)$: softmax hai hành động là hàm logistic của hiệu hai sở thích. Hai chính sách của định nghĩa khác nhau ở tập hành động, hữu hạn hay $\mathbb R$, và cùng là chính sách tham số hóa, vì mỗi $\pi_\theta(\cdot\mid s)$ là một phân phối dương, khả vi theo $\theta$. Mạng chính sách của AlphaGo là một $\pi_\theta$ như vậy, với $s$ là thế cờ và $a$ là nước đi.

::: example Ví dụ 09.8 (Chính sách softmax trên xe đua)
**Dữ kiện.** Đặc trưng $x(s,a)=o(s)\,e_a$ của Bài 07–08, nên $h(s,a,\theta)=o(s)\,\theta_a$; $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$.

**Xác suất chọn nhanh.** $\pi_\theta(\mathrm{nh}\mid s)=\Lambda\bigl(o(s)\theta_{\mathrm{nh}}-o(s)\theta_{\mathrm{ch}}\bigr)=\Lambda(o(s)\Delta)$, tức $p_{\mathrm M}=\Lambda(\Delta)$ và $p_{\mathrm N}=\Lambda(2\Delta)$.

**Hai giá trị của $\theta$.** $\theta=(0;0)$ cho $p_{\mathrm M}=p_{\mathrm N}=\tfrac12$, chính sách đều của lượt 1 và lượt 2. $\theta=(0;-\ln3)$ cho $p_{\mathrm M}=\dfrac1{1+e^{\ln3}}=\tfrac14$ và $p_{\mathrm N}=\dfrac1{1+e^{2\ln3}}=\tfrac1{10}$, chính sách ngẫu nhiên của Ví dụ 09.3.
:::

Sở thích $h(s,a,\theta)=o(s)\,\theta_a$ trùng giá trị $Q_\theta(o(s),a)$ của mạng Q không tầng ẩn (Hệ quả 08.3). Chính sách tham lam theo $Q_\theta$ chọn hành động có sở thích lớn nhất với xác suất $1$; chính sách softmax chọn nó với xác suất $\Lambda(o(s)\lvert\Delta\rvert)<1$.

![Xác suất chọn nhanh ở Nóng theo hiệu Delta bằng theta nhanh trừ theta chậm, Delta từ âm 2 đến 2. Đường softmax đổi mượt qua 0,5 tại Delta bằng 0. Đường ε-tham lam với ε bằng 0,2 là hàm bậc thang: bằng ε chia 2 khi Delta âm, nhảy lên 1 trừ ε chia 2 khi Delta dương.](img/lec-09/softmax-vs-greedy.svg)

Hình đặt hai chính sách trên cùng trục $\Delta$. Chính sách $\varepsilon$-tham lam theo $Q_\theta$ không là chính sách tham số hóa: $\pi(\mathrm{nh}\mid\mathrm N)$ nhảy từ $\tfrac\varepsilon2$ lên $1-\tfrac\varepsilon2$ khi $\Delta$ qua $0$, nên không liên tục theo $\theta$ tại $\Delta=0$, vi phạm điều kiện khả vi của Định nghĩa 09.11. Chính sách tất định "luôn chậm" cũng không thuộc lớp softmax, vì nó gán xác suất $0$ cho nhanh; nó là giới hạn của lớp khi $\Delta\to-\infty$, với $J\to2$.

Các lớp chính sách lồng nhau như sau. Softmax với sở thích tuyến tính là trường hợp riêng của softmax với sở thích bất kỳ, chẳng hạn sở thích do một mạng nơ-ron tính; cả hai là trường hợp riêng của chính sách tham số hóa. Chính sách Gaussian với $\sigma$ cố định là trường hợp riêng của chính sách Gaussian có $\sigma$ học được.

<!-- note-topic-id: lec-09-topic-07 -->
### 3.2 Hàm mục tiêu và sai phân hữu hạn

Bài toán thứ hai cần một số cho mỗi $\theta$ để so các chính sách.

::: definition Định nghĩa 09.13 (Hàm mục tiêu)
Cho MDP có trạng thái kết thúc, phân phối trạng thái đầu $\mu_0$ và $0\le\gamma<1$. **Hàm mục tiêu** (objective, performance measure) của chính sách $\pi_\theta$ là lợi tức chiết khấu kỳ vọng từ trạng thái đầu:

$$
J(\theta)=\mathbb E_{\pi_\theta}[G_0]=\sum_s\mu_0(s)\,v_{\pi_\theta}(s).
$$

Khi lượt luôn bắt đầu ở $s_0$, $J(\theta)=v_{\pi_\theta}(s_0)$.
:::

Mục tiêu hồi quy $y_i$ của DQN không là một hàm mục tiêu theo nghĩa này: nó là nhãn của một mẫu chuyển, giữ cố định trong hàm mất mát, còn $J(\theta)$ là lợi tức kỳ vọng của cả chính sách và là đại lượng cần cực đại hóa. Phép **tăng gradient** (gradient ascent) $\theta\leftarrow\theta+\alpha\,\nabla J(\theta)$ đi theo hướng tăng nhanh nhất của $J$; tác tử không biết $p$, nên phải ước lượng $\nabla J$ từ các lượt.

::: example Ví dụ 09.9 (Hàm mục tiêu trên xe đua)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, lượt bắt đầu ở Mát, chính sách softmax của Ví dụ 09.8; $J=v_\pi(\mathrm M)$.

**Hệ Bellman kỳ vọng.**

$$
\begin{aligned}
v(\mathrm M)&=p_{\mathrm M}\bigl(2+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N)\bigr)+(1-p_{\mathrm M})\bigl(1+\tfrac12v(\mathrm M)\bigr),\\
v(\mathrm N)&=-10\,p_{\mathrm N}+(1-p_{\mathrm N})\bigl(1+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N)\bigr).
\end{aligned}
$$

**Tại $\theta=(0;-\ln3)$**, $p_{\mathrm M}=\tfrac14$, $p_{\mathrm N}=\tfrac1{10}$. Hai phương trình thành $\tfrac9{16}v(\mathrm M)=\tfrac54+\tfrac1{16}v(\mathrm N)$ và $\tfrac{31}{40}v(\mathrm N)=-\tfrac1{10}+\tfrac9{40}v(\mathrm M)$. Từ phương trình sau, $v(\mathrm N)=\tfrac{9v(\mathrm M)-4}{31}$; thế vào phương trình đầu, $279\,v(\mathrm M)=620+9\,v(\mathrm M)-4$, nên $J=v(\mathrm M)=\tfrac{616}{270}=\tfrac{308}{135}\approx2{,}281$ và $v(\mathrm N)=\tfrac8{15}$.

**Các giá trị khác.**

| $\theta$ | $(p_{\mathrm M};p_{\mathrm N})$ | $J$ |
|---|---|---|
| $(0;0)$ | $(\tfrac12;\tfrac12)$ | $\tfrac{24}{17}\approx1{,}412$ |
| $(0;-\ln2)$ | $(\tfrac13;\tfrac15)$ | $\tfrac{58}{27}\approx2{,}148$ |
| $(0;-\ln3)$ | $(\tfrac14;\tfrac1{10})$ | $\tfrac{308}{135}\approx2{,}281$ |
| $\approx(0;-1{,}27)$ | $(0{,}219;0{,}073)$ | $\approx2{,}291$, lớn nhất trên lớp (tìm bằng tính số) |
:::

![Đường J theo Delta trên xe đua, Delta từ âm 6 đến 2. Hai vạch ngang: tại 2 ghi chính sách tham lam tốt nhất, luôn chậm; tại âm 2/3 ghi luôn nhanh. Điểm Delta bằng 0 ghi 24/17; điểm Delta bằng âm ln 3 ghi 308/135; đỉnh khoảng 2,29 tại Delta khoảng âm 1,27. Khi Delta giảm về âm vô cùng, đường tiến về 2.](img/lec-09/j-softmax-curve.svg)

Đường trong hình nằm trên vạch $2$ ở một khoảng $\Delta$ quanh đỉnh: trên khoảng đó, chính sách softmax tốt hơn mọi chính sách tham lam trên cùng đặc trưng. Bốn góc của lớp chính sách ngẫu nhiên cho $J=2$ với $(p_{\mathrm M};p_{\mathrm N})=(0;0)$ và $(0;1)$, $J=-\tfrac23$ với $(1;1)$ và $J=\tfrac72$ với $(1;0)$, tức $\pi_*$; lớp softmax chỉ chứa các $(p_{\mathrm M};p_{\mathrm N})=(\Lambda(\Delta);\Lambda(2\Delta))$, nên không tới được $\pi_*$. Với đặc trưng $x(s,a)=e_a$, xác suất chọn nhanh bằng nhau ở hai trạng thái, và $J$ lớn nhất chỉ khoảng $2{,}12$, tại xác suất khoảng $0{,}13$.

<!-- note-topic-id: lec-09-topic-14 -->
Cách trực tiếp nhất để ước lượng gradient là sai phân hữu hạn (finite differences): với vector đơn vị $e_k$ và bước $\epsilon>0$,

$$
\frac{\partial J}{\partial\theta_k}(\theta)\approx\frac{J(\theta+\epsilon e_k)-J(\theta)}{\epsilon},\qquad k=1,\dots,d.
$$

Trên xe đua, tại $\theta=0$ với $\epsilon=0{,}1$, tăng $\theta_{\mathrm{ch}}$ cho $\Delta=-0{,}1$ và tăng $\theta_{\mathrm{nh}}$ cho $\Delta=0{,}1$; tính $J$ tại hai điểm này bằng hệ Bellman cho thương sai phân một phía $(1{,}4023;-1{,}4523)$, một ước lượng của $\nabla J(0)$. Không có mô hình, mỗi giá trị $J$ phải ước lượng bằng trung bình lợi tức của nhiều lượt, và cần $d+1$ giá trị cho một ước lượng gradient. Nếu mỗi giá trị là trung bình của $n$ lượt độc lập với độ lệch chuẩn lợi tức $s_G$, hiệu của hai giá trị có độ lệch chuẩn $\sqrt2\,s_G/\sqrt n$, và phép chia cho $\epsilon$ nhân sai số này lên $\tfrac1\epsilon$ lần.

<!-- note-topic-id: lec-09-topic-08 -->
### 3.3 Hàm điểm

Sai phân hữu hạn cần $d+1$ giá trị $J$, mỗi giá trị là trung bình của nhiều lượt, và chỉ cho một xấp xỉ của gradient. Cần một biểu thức của $\nabla J$ ước lượng được từ mẫu của từng lượt. Trong $J$, tác tử chỉ biết công thức của $\pi_\theta$, nên đạo hàm của $\log\pi_\theta(a\mid s)$ theo $\theta$ là phần tính được.

::: definition Định nghĩa 09.14 (Hàm điểm)
Cho chính sách tham số hóa $\pi_\theta$ và cặp $(s,a)$ với $\pi_\theta(a\mid s)>0$. **Hàm điểm** (score function; còn gọi là vector vết, eligibility vector, hay characteristic eligibility) tại $(s,a)$ là

$$
\psi_\theta(s,a)=\nabla_\theta\log\pi_\theta(a\mid s)\in\mathbb R^d,
$$

nên $\nabla_\theta\pi_\theta(a\mid s)=\pi_\theta(a\mid s)\,\psi_\theta(s,a)$.
:::

Tọa độ thứ $k$ của $\psi_\theta(s,a)$ cho biết log xác suất của $a$ tăng bao nhiêu khi tăng $\theta_k$, tức thay đổi tương đối của xác suất. Khi $\psi_\theta(s,a)\ne0$, một bước nhỏ theo $\psi_\theta(s,a)$ làm tăng $\pi_\theta(a\mid s)$.

::: proposition Mệnh đề 09.15 (Hàm điểm của chính sách softmax và chính sách Gaussian)
**Giả thiết.** (a) Chính sách softmax với sở thích tuyến tính $h(s,a,\theta)=\theta^\top x(s,a)$. (b) Chính sách Gaussian với $\mu_\theta(s)=\theta^\top x(s)$ và $\sigma$ cố định.

**Kết luận.**

$$
\text{(a)}\ \ \psi_\theta(s,a)=x(s,a)-\sum_{b\in\mathcal A}\pi_\theta(b\mid s)\,x(s,b);\qquad \text{(b)}\ \ \psi_\theta(s,a)=\frac{a-\mu_\theta(s)}{\sigma^2}\,x(s).
$$
:::

::: proof Chứng minh
**Trường hợp softmax.** Lấy logarit: $\log\pi_\theta(a\mid s)=\theta^\top x(s,a)-\log\sum_be^{\theta^\top x(s,b)}$. Gradient của hạng đầu là $x(s,a)$. Theo quy tắc chuỗi, gradient của hạng sau là

$$
\frac{\sum_be^{\theta^\top x(s,b)}\,x(s,b)}{\sum_ce^{\theta^\top x(s,c)}}=\sum_b\pi_\theta(b\mid s)\,x(s,b).
$$

**Trường hợp Gaussian.** $\log\pi_\theta(a\mid s)=-\dfrac{(a-\mu_\theta(s))^2}{2\sigma^2}-\log\bigl(\sqrt{2\pi}\,\sigma\bigr)$; hạng sau không phụ thuộc $\theta$ vì $\sigma$ cố định. Với $\nabla_\theta\mu_\theta(s)=x(s)$, gradient là $\dfrac{a-\mu_\theta(s)}{\sigma^2}\,x(s)$. $\square$
:::

Hàm điểm softmax là đặc trưng của $a$ trừ đặc trưng trung bình theo chính sách hiện tại. Hàm điểm Gaussian là đặc trưng trạng thái nhân với phần dư $a-\mu_\theta(s)$ chia cho $\sigma^2$: bước theo nó dời trung bình về phía hành động đã lấy mẫu, và $\sigma$ nhỏ cho hàm điểm lớn.

Trên xe đua, hàm điểm softmax tính như sau.

- Tại $\theta=(0;0)$, ở Mát: $x(\mathrm M,\mathrm{ch})=(1;0)$, $x(\mathrm M,\mathrm{nh})=(0;1)$, đặc trưng trung bình $(\tfrac12;\tfrac12)$, nên $\psi(\mathrm M,\mathrm{ch})=(\tfrac12;-\tfrac12)$ và $\psi(\mathrm M,\mathrm{nh})=(-\tfrac12;\tfrac12)$.
- Tại $\theta=(0;0)$, ở Nóng: $x(\mathrm N,\mathrm{ch})=(2;0)$, $x(\mathrm N,\mathrm{nh})=(0;2)$, đặc trưng trung bình $(1;1)$, nên $\psi(\mathrm N,\mathrm{ch})=(1;-1)$ và $\psi(\mathrm N,\mathrm{nh})=(-1;1)$.
- Tại $\theta=(0;-\ln3)$, ở Mát: $\pi(\cdot\mid\mathrm M)=(\tfrac34;\tfrac14)$ và đặc trưng trung bình $(\tfrac34;\tfrac14)$, nên $\psi(\mathrm M,\mathrm{nh})=(-\tfrac34;\tfrac34)$ và $\psi(\mathrm M,\mathrm{ch})=(\tfrac14;-\tfrac14)$; hành động ít được chọn có hàm điểm dài hơn.
- Chính sách Gaussian với $x(s)=(1;2)$, $\theta=(0;0)$, $\sigma^2=1$ và $a=1{,}5$: $\mu_\theta(s)=0$ và $\psi=1{,}5\,(1;2)=(1{,}5;3)$.

Trên xe đua, hai tọa độ của mọi hàm điểm softmax đối nhau, vì cộng cùng một số vào $\theta_{\mathrm{ch}}$ và $\theta_{\mathrm{nh}}$ không đổi chính sách. Ở cả hai giá trị của $\theta$, trung bình của $\psi(\mathrm M,\cdot)$ theo chính sách bằng $0$: $\tfrac12(\tfrac12;-\tfrac12)+\tfrac12(-\tfrac12;\tfrac12)=0$ và $\tfrac34(\tfrac14;-\tfrac14)+\tfrac14(-\tfrac34;\tfrac34)=0$.

::: proposition Mệnh đề 09.16 (Kỳ vọng của hàm điểm)
**Giả thiết.** Trạng thái $s$ cố định; $\pi_\theta(a\mid s)$ khả vi theo $\theta$ tại mọi $a$ của miền hỗ trợ (support) $\{a:\pi_\theta(a\mid s)>0\}$, và miền hỗ trợ không phụ thuộc $\theta$; khi $\mathcal A=\mathbb R$, có một hàm khả tích $k(a)$ với $\lVert\nabla_\theta\pi_{\theta'}(a\mid s)\rVert\le k(a)$ cho mọi $\theta'$ trong một lân cận của $\theta$. Số $c$ không phụ thuộc hành động.

**Kết luận.** $\mathbb E_{A\sim\pi_\theta(\cdot\mid s)}\bigl[c\,\psi_\theta(s,A)\bigr]=0$.
:::

::: proof Chứng minh
**Đổi hàm điểm thành gradient của xác suất.** Với $\mathcal A$ hữu hạn,

$$
\mathbb E_{A\sim\pi_\theta(\cdot\mid s)}\bigl[\psi_\theta(s,A)\bigr]=\sum_{a:\,\pi_\theta(a\mid s)>0}\pi_\theta(a\mid s)\,\psi_\theta(s,a)=\sum_{a:\,\pi_\theta(a\mid s)>0}\nabla_\theta\pi_\theta(a\mid s).
$$

**Đổi gradient với tổng.** Tập lấy tổng không đổi theo $\theta$, nên tổng các gradient là gradient của tổng: $\nabla_\theta\sum_a\pi_\theta(a\mid s)=\nabla_\theta1=0$. Khi $\mathcal A=\mathbb R$, tổng thành tích phân và hàm trội $k$ cho phép đổi $\nabla_\theta$ với tích phân theo định lý hội tụ bị trội.

**Hằng số $c$.** $c$ không phụ thuộc $A$, nên $\mathbb E[c\,\psi_\theta(s,A)]=c\,\mathbb E[\psi_\theta(s,A)]=0$. $\square$
:::

Giả thiết miền hỗ trợ không đổi là cần. Phân phối đều trên $[0,\theta]$, $\theta>0$, có mật độ $\tfrac1\theta$, nên $\psi_\theta(a)=\tfrac{d}{d\theta}\log\tfrac1\theta=-\tfrac1\theta$ với mọi $a$ trong miền hỗ trợ và $\mathbb E[\psi_\theta(A)]=-\tfrac1\theta\ne0$: miền hỗ trợ $[0,\theta]$ đổi theo $\theta$, và phần đạo hàm đến từ cận trên di động của tích phân không có trong hàm điểm. Chính sách tất định cũng không có hàm điểm: hành động không được chọn có xác suất $0$, và $\log0$ không xác định.

Softmax thỏa mọi giả thiết của mệnh đề; Gaussian với $\sigma$ cố định cũng thỏa, với miền hỗ trợ $\mathbb R$. Trong một cài đặt, hàm điểm không cần công thức đóng: thư viện tính $\log\pi_\theta(a\mid s)$ bằng `log_softmax` rồi lấy gradient bằng lan truyền ngược.

<!-- note-topic-id: lec-09-topic-10 -->
### 3.4 Định lý gradient chính sách

$J(\theta)$ phụ thuộc $\theta$ qua chính sách và qua phân bố trạng thái mà chính sách sinh ra; tác tử không biết phần sau vì không biết $p$. Viết $J$ theo quỹ đạo tách hai phần đó.

::: definition Định nghĩa 09.17 (Quỹ đạo và xác suất quỹ đạo)
Một **quỹ đạo** là dãy $\zeta=(S_0,A_0,R_1,S_1,\dots,A_{T-1},R_T,S_T)$ sinh bởi $S_0\sim\mu_0$, $A_t\sim\pi_\theta(\cdot\mid S_t)$ và $(S_{t+1},R_{t+1})\sim p(\cdot\mid S_t,A_t)$, dừng ở trạng thái kết thúc $S_T$. **Xác suất quỹ đạo** dưới $\pi_\theta$ là

$$
p_\theta(\zeta)=\mu_0(S_0)\prod_{t=0}^{T-1}\pi_\theta(A_t\mid S_t)\,p(S_{t+1},R_{t+1}\mid S_t,A_t).
$$
:::

Lợi tức $G_0(\zeta)=\sum_{t=0}^{T-1}\gamma^tR_{t+1}$ là một hàm của quỹ đạo, không phụ thuộc $\theta$ khi $\zeta$ cố định. Vì vậy $J(\theta)=\sum_\zeta G_0(\zeta)\,p_\theta(\zeta)$, với tổng thành tích phân khi các thành phần liên tục, và $\theta$ chỉ đi vào qua $p_\theta$. Khi đổi được gradient với tổng,

$$
\nabla J(\theta)=\sum_\zeta G_0(\zeta)\,\nabla p_\theta(\zeta)=\mathbb E_{\zeta\sim p_\theta}\bigl[G_0(\zeta)\,\nabla\log p_\theta(\zeta)\bigr],
$$

nhờ $\nabla p_\theta=p_\theta\,\nabla\log p_\theta$ trên tập $p_\theta>0$. Phép đổi này gọi là mẹo tỉ số khả năng (likelihood-ratio trick).

Trên lượt 1 tại $\theta=0$, tức quỹ đạo $\zeta$ gồm $\tau_0,\dots,\tau_3$, bốn thừa số chính sách đều bằng $\tfrac12$, các thừa số động lực là $\tfrac12$, $\tfrac12$, $\tfrac12$ và $1$, và $\mu_0(\mathrm M)=1$, nên $p_0(\zeta)=\tfrac1{16}\cdot\tfrac18=\tfrac1{128}$. Tổng hàm điểm là $\psi(\mathrm M,\mathrm{nh})+\psi(\mathrm N,\mathrm{ch})+\psi(\mathrm M,\mathrm{nh})+\psi(\mathrm N,\mathrm{nh})=(-\tfrac12;\tfrac12)+(1;-1)+(-\tfrac12;\tfrac12)+(-1;1)=(-1;1)$.

![Lượt 1 tại theta bằng 0, bốn bước từ trái sang phải. Mỗi bước có hai thừa số: thừa số chính sách 1/2 và thừa số động lực 1/2, 1/2, 1/2, 1. Tích của mọi thừa số là 1/128. Dưới mỗi bước ghi hàm điểm của hành động; tổng các hàm điểm là (âm 1; 1). Các thừa số động lực không có mặt trong tổng.](img/lec-09/trajectory-factors.svg)

Trong hình, các thừa số động lực có mặt trong $p_0(\zeta)$ nhưng không có mặt trong tổng hàm điểm. Bổ đề sau nói điều đó cho mọi quỹ đạo.

::: lemma Bổ đề 09.18 (Gradient của log xác suất quỹ đạo)
**Giả thiết.** $\mu_0$ và $p$ không phụ thuộc $\theta$; $\pi_\theta(A_t\mid S_t)>0$ và khả vi theo $\theta$ ở mọi bước của $\zeta$.

**Kết luận.** $\nabla\log p_\theta(\zeta)=\sum_{t=0}^{T-1}\psi_t$, với $\psi_t=\psi_\theta(S_t,A_t)$.
:::

::: proof Chứng minh
Lấy logarit của Định nghĩa 09.17: $\log p_\theta(\zeta)=\log\mu_0(S_0)+\sum_{t=0}^{T-1}\bigl[\log\pi_\theta(A_t\mid S_t)+\log p(S_{t+1},R_{t+1}\mid S_t,A_t)\bigr]$. Hạng đầu và các hạng chứa $p$ không phụ thuộc $\theta$, nên có gradient $0$; mỗi hạng còn lại có gradient $\psi_t$. $\square$
:::

Ghép với mẹo tỉ số khả năng, $\nabla J=\mathbb E\bigl[G_0\sum_t\psi_t\bigr]$: mỗi hàm điểm nhân với lợi tức của cả lượt, kể cả các phần thưởng đã nhận trước khi chọn hành động tương ứng. Hành động $A_t$ chọn sau khi $R_1,\dots,R_t$ đã xảy ra, nên $A_t$ không làm đổi các phần thưởng đó. Gọi $H_t=(S_0,A_0,R_1,\dots,A_{t-1},R_t,S_t)$ là lịch sử tới bước $t$, và tách lợi tức tại $t$:

$$
G_0=G_{<t}+\gamma^tG_t,\qquad G_{<t}=\sum_{k=0}^{t-1}\gamma^kR_{k+1}.
$$

![Dòng thời gian một lượt: S 0, A 0, R 1, …, R t, S t, rồi hành động A t trong hình thoi viền đậm, rồi R t cộng 1, …, R T, S T. Ngoặc phía trên bao S 0 đến S t, ghi lịch sử H t, đã biết khi chọn A t. Ngoặc nét đứt bao R 1 đến R t, ghi phần thưởng trước t, không phụ thuộc A t. Ngoặc nét đậm bao R t cộng 1 đến R T, ghi gamma mũ t nhân G t, phụ thuộc A t.](img/lec-09/past-reward-timeline.svg)

Trong hình, $G_{<t}$ là một hàm của $H_t$. Nó có thể tương quan với $S_t$, và qua $S_t$ với $A_t$; bổ đề sau cho thấy hạng $G_{<t}\psi_t$ vẫn có kỳ vọng $0$.

::: lemma Bổ đề 09.19 (Phần thưởng quá khứ và hàm điểm)
**Giả thiết.** Khi biết $H_t$, hành động $A_t$ có phân phối $\pi_\theta(\cdot\mid S_t)$; với mọi $s$, $\pi_\theta(\cdot\mid s)$ khả vi theo $\theta$ và có miền hỗ trợ không đổi theo $\theta$, với hàm trội như Mệnh đề 09.16 khi $\mathcal A=\mathbb R$; $\lvert R_{t+1}\rvert\le R_{\max}$ và $T\le T_{\max}$ hầu chắc chắn; mỗi $\psi_t$ khả tích, với quy ước $\psi_t=0$ khi $t\ge T$.

**Kết luận.** Với mọi $t<T_{\max}$, $\mathbb E[G_{<t}\,\psi_t]=0$, và do đó

$$
\mathbb E\Bigl[G_0\sum_{t=0}^{T-1}\psi_t\Bigr]=\mathbb E\Bigl[\sum_{t=0}^{T-1}\gamma^tG_t\,\psi_t\Bigr].
$$
:::

::: proof Chứng minh
**Hàm điểm có trung bình $0$ khi biết lịch sử.** Sự kiện $\{t<T\}$ xác định khi biết $H_t$, và ngoài sự kiện đó $\psi_t=0$. Trên $\{t<T\}$, khi biết $H_t$, trạng thái $S_t$ cố định và $A_t\sim\pi_\theta(\cdot\mid S_t)$, nên Mệnh đề 09.16 với $s=S_t$ cho $\mathbb E[\psi_t\mid H_t]=0$.

**Phần thưởng quá khứ ra ngoài kỳ vọng.** $G_{<t}$ là hàm của $H_t$, và $\lvert G_{<t}\rvert\le T_{\max}R_{\max}$, nên $G_{<t}\psi_t$ khả tích và theo tính chất tháp

$$
\mathbb E[G_{<t}\,\psi_t]=\mathbb E\bigl[G_{<t}\,\mathbb E[\psi_t\mid H_t]\bigr]=0.
$$

**Cộng theo $t$.** Theo quy ước, $\sum_{t=0}^{T-1}\psi_t=\sum_{t=0}^{T_{\max}-1}\psi_t$, một tổng có đúng $T_{\max}$ số hạng, mỗi số hạng nhân với $G_0$ đều khả tích. Với $G_0=G_{<t}+\gamma^tG_t$ và tính tuyến tính,

$$
\mathbb E\Bigl[G_0\sum_{t=0}^{T_{\max}-1}\psi_t\Bigr]=\sum_{t=0}^{T_{\max}-1}\Bigl(\mathbb E[G_{<t}\psi_t]+\gamma^t\,\mathbb E[G_t\psi_t]\Bigr)=\sum_{t=0}^{T_{\max}-1}\gamma^t\,\mathbb E[G_t\psi_t].
$$

Đưa tổng trở lại trong kỳ vọng và bỏ các hạng bằng $0$ với $t\ge T$ được kết luận. $\square$
:::

<!-- note-topic-id: lec-09-topic-11 -->
Định lý dưới đây dùng bốn giả thiết, đủ cho hai họ chính sách của Định nghĩa 09.12:

- **(G1)** $\mu_0$ và $p$ không phụ thuộc $\theta$; trạng thái $S_t$ có tính Markov.
- **(G2)** Với mọi $s$, $\pi_\theta(\cdot\mid s)$ khả vi theo $\theta$ và có miền hỗ trợ không đổi theo $\theta$.
- **(G3)** $\lvert R_{t+1}\rvert\le R_{\max}$ và $T\le T_{\max}$ hầu chắc chắn.
- **(G4)** $\pi_\theta$ là chính sách softmax với sở thích tuyến tính, hoặc chính sách Gaussian với $\sigma$ cố định, và đặc trưng bị chặn, $\lVert x\rVert\le K_x$.

::: theorem Định lý 09.20 (Định lý gradient chính sách, dạng quỹ đạo)
**Giả thiết.** (G1)–(G4).

**Kết luận.**

$$
\nabla J(\theta)=\mathbb E_{\pi_\theta}\Bigl[\sum_{t=0}^{T-1}\gamma^tG_t\,\psi_\theta(S_t,A_t)\Bigr].
$$
:::

::: proof Chứng minh
**$J$ theo quỹ đạo.** Theo Định nghĩa 09.17, $J(\theta)=\sum_\zeta G_0(\zeta)\,p_\theta(\zeta)$, và $\lvert G_0\rvert\le T_{\max}R_{\max}$ theo (G3).

**Đổi gradient với tổng.** Với softmax, khi trạng thái và phần thưởng chỉ nhận hữu hạn giá trị, (G3) làm $J$ thành một tổng hữu hạn các hàm khả vi. Trường hợp tổng quát dùng định lý hội tụ bị trội: trong một lân cận của $\theta$, $\lVert\nabla p_{\theta'}(\zeta)\rVert=p_{\theta'}(\zeta)\,\bigl\lVert\sum_t\psi_{\theta'}(S_t,A_t)\bigr\rVert$ bị chặn bởi một hàm khả tích của $\zeta$; với softmax vì $\lVert\psi\rVert\le K_\psi=2K_x$, với Gaussian vì mật độ có đuôi Gaussian còn $\lvert a-\mu\rvert$ chỉ tăng tuyến tính.

**Mẹo tỉ số khả năng và Bổ đề 09.18.** $\nabla J=\mathbb E\bigl[G_0\,\nabla\log p_\theta(\zeta)\bigr]=\mathbb E\bigl[G_0\sum_t\psi_t\bigr]$, theo (G1), (G2).

**Bỏ phần thưởng quá khứ.** Định nghĩa 09.17 cho $A_t\sim\pi_\theta(\cdot\mid S_t)$, (G1) cho trạng thái Markov, (G2) cho miền hỗ trợ cố định, (G3) cho các cận, (G4) cho $\psi_t$ khả tích. Bổ đề 09.19 cho kết luận. $\square$
:::

Trọng số $\gamma^t$ đến từ chính định nghĩa $J=\mathbb E[G_0]$: phần thưởng ở bước $k\ge t$ được chiết khấu $\gamma^k=\gamma^t\gamma^{k-t}$. Lượt một bước ($T=1$) là trường hợp riêng của định lý: $\nabla J=\mathbb E\bigl[R_1\,\psi_\theta(S_0,A_0)\bigr]$.

Xe đua không thỏa $T\le T_{\max}$: lượt có thể dài tùy ý. Với MDP hữu hạn và $\gamma<1$, kết luận vẫn đúng không cần cận $T_{\max}$ (Sutton và cộng sự 2000, tr. 1059, Định lý 1, chứng minh bằng khai triển hàm giá trị). Với softmax, có thể thấy điều này trực tiếp: viết $J=\sum_{t\ge0}\gamma^t\,\mathbb E\bigl[R_{t+1}\mathbf 1\{t<T\}\bigr]$; gradient của số hạng thứ $t$ có chuẩn không quá $(t+1)K_\psi R_{\max}$, và $\sum_t\gamma^t(t+1)K_\psi R_{\max}<\infty$, nên chuỗi gradient hội tụ đều và lấy đạo hàm được từng số hạng.

Thay $G_t$ bằng kỳ vọng có điều kiện của nó khi biết $(S_t,A_t)$ cho dạng thứ hai, theo phân bố chiếm dụng chiết khấu. Quy ước rằng sau bước $T$, quỹ đạo ở lại trạng thái hấp thụ. **Phân bố chiếm dụng chiết khấu** (discounted state-occupancy distribution) của $\pi$ là

$$
\nu^\pi_\gamma(s)=(1-\gamma)\sum_{t\ge0}\gamma^t\Pr_\pi(S_t=s),\qquad s\in\mathcal S^+.
$$

Ở mỗi bước, $S_t$ nằm ở đúng một trạng thái của $\mathcal S^+$, và các trọng số $(1-\gamma)\gamma^t$ cộng lại bằng $1$, nên $\nu^\pi_\gamma$ là một phân phối trên $\mathcal S^+$; phần xác suất $1-\nu^\pi_\gamma(\mathcal S)$ thuộc trạng thái hấp thụ. Lần ghé $s$ ở bước $t$ có trọng số $\gamma^t$, nên lần ghé muộn có trọng số nhỏ hơn. Trên xe đua tại $\theta=0$, $\nu^\pi_\gamma=(\tfrac{14}{17};\tfrac2{17};\tfrac1{17})$ ở Mát, Nóng, Quá nhiệt.

::: corollary Hệ quả 09.21 (Định lý gradient chính sách, dạng phân bố chiếm dụng)
**Giả thiết.** (G1)–(G4); $\mathcal S$, $\mathcal A$ hữu hạn; lượt kết thúc khi MDP vào trạng thái hấp thụ, nơi $q_\pi=0$; $\pi=\pi_\theta$.

**Kết luận.**

$$
\nabla J(\theta)=\frac1{1-\gamma}\,\mathbb E_{S\sim\nu^\pi_\gamma,\ A\sim\pi_\theta(\cdot\mid S)}\bigl[q_\pi(S,A)\,\psi_\theta(S,A)\bigr].
$$
:::

Thừa số $\tfrac1{1-\gamma}$ bù cho phép chuẩn hóa $(1-\gamma)$ trong $\nu^\pi_\gamma$; ở trạng thái hấp thụ $q_\pi=0$, nên phần xác suất ở đó không đóng góp. Chứng minh ở phần Đọc thêm.

::: example Ví dụ 09.10 (Kiểm định lý gradient chính sách trên xe đua tại $\theta=0$)
**Gradient đúng.** $J$ chỉ phụ thuộc $\theta$ qua $\Delta$, nên $\tfrac{\partial J}{\partial\theta_{\mathrm{nh}}}=\tfrac{dJ}{d\Delta}=-\tfrac{\partial J}{\partial\theta_{\mathrm{ch}}}$. Lấy đạo hàm hai vế của hệ Bellman ở Ví dụ 09.9 tại $p_{\mathrm M}=p_{\mathrm N}=\tfrac12$, $v=(\tfrac{24}{17};-\tfrac{84}{17})$, và viết $v'$ cho đạo hàm của $v$:

- theo $p_{\mathrm M}$: $\tfrac58v_{\mathrm M}'-\tfrac18v_{\mathrm N}'=1+\tfrac14(v_{\mathrm N}-v_{\mathrm M})=-\tfrac{10}{17}$ và $v_{\mathrm N}'=\tfrac17v_{\mathrm M}'$, nên $\tfrac{\partial J}{\partial p_{\mathrm M}}=v_{\mathrm M}'=-\tfrac{280}{289}$;
- theo $p_{\mathrm N}$: $v_{\mathrm N}'=5v_{\mathrm M}'$ và $\tfrac78v_{\mathrm N}'-\tfrac18v_{\mathrm M}'=-11-\tfrac14(v_{\mathrm M}+v_{\mathrm N})=-\tfrac{172}{17}$, nên $\tfrac{\partial J}{\partial p_{\mathrm N}}=v_{\mathrm M}'=-\tfrac{688}{289}$. Với $\tfrac{dp_{\mathrm M}}{d\Delta}=\Lambda'(0)=\tfrac14$ và $\tfrac{dp_{\mathrm N}}{d\Delta}=2\Lambda'(0)=\tfrac12$,

$$
\frac{dJ}{d\Delta}=-\tfrac{280}{289}\cdot\tfrac14-\tfrac{688}{289}\cdot\tfrac12=-\tfrac{70}{289}-\tfrac{344}{289}=-\tfrac{414}{289},\qquad \nabla J(0)=(\tfrac{414}{289};-\tfrac{414}{289})\approx(1{,}4325;-1{,}4325).
$$

**Dạng phân bố chiếm dụng.** Tại $\theta=0$, $v=(\tfrac{24}{17};-\tfrac{84}{17})$ cho $q_\pi=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$, và $w(s)=\sum_t\gamma^t\Pr(S_t=s)=\tfrac{\nu^\pi_\gamma(s)}{1-\gamma}$ thỏa $w_{\mathrm M}=1+\tfrac12\bigl(\tfrac34w_{\mathrm M}+\tfrac14w_{\mathrm N}\bigr)$, $w_{\mathrm N}=\tfrac12\bigl(\tfrac14w_{\mathrm M}+\tfrac14w_{\mathrm N}\bigr)$, nên $w=(\tfrac{28}{17};\tfrac4{17})$. Với các hàm điểm tại $\theta=0$ tính sau Mệnh đề 09.15:

$$
\begin{aligned}
\text{Mát: }&\tfrac{28}{17}\Bigl[\tfrac12\cdot\tfrac{29}{17}(\tfrac12;-\tfrac12)+\tfrac12\cdot\tfrac{19}{17}(-\tfrac12;\tfrac12)\Bigr]=\tfrac{28}{17}\cdot\tfrac{10}{68}(1;-1)=\tfrac{70}{289}(1;-1),\\
\text{Nóng: }&\tfrac4{17}\Bigl[\tfrac12\cdot\tfrac2{17}(1;-1)+\tfrac12\cdot(-10)(-1;1)\Bigr]=\tfrac4{17}\cdot\tfrac{86}{17}(1;-1)=\tfrac{344}{289}(1;-1).
\end{aligned}
$$

Tổng là $\tfrac{414}{289}(1;-1)$, đúng gradient trên.

**Sai phân hữu hạn.** Thương sai phân một phía $(1{,}4023;-1{,}4523)$ với $\epsilon=0{,}1$ lệch gradient đúng $0{,}030$ và $0{,}020$.
:::

Ở Nóng, đóng góp $\tfrac{344}{289}$ lớn gấp gần năm lần đóng góp ở Mát dù trọng số ghé của Nóng chỉ bằng một phần bảy của Mát: hai giá trị hành động ở Nóng cách nhau $\tfrac{172}{17}$, ở Mát chỉ $\tfrac{10}{17}$, và hàm điểm ở Nóng dài gấp đôi ở Mát, vì $o(\mathrm N)=2$.

**Câu hỏi tự kiểm tra.**

1. Tính $\psi(\mathrm N,\mathrm{nh})$ tại $\theta=(0;-\ln2)$.
2. Theo Mệnh đề 09.16, $\mathbb E[\psi_\theta(s,A)]=0$ ở mọi trạng thái. Vì sao kết luận này không làm vế phải của Định lý 09.20 bằng $0$?
3. Chính sách chọn nhanh ở Mát với xác suất $\min\bigl(1;\max(0;\tfrac12+\Delta)\bigr)$ có là chính sách tham số hóa theo Định nghĩa 09.11 không? Giải thích.

::: solution Lời giải câu hỏi tự kiểm tra
1. $p_{\mathrm N}=\Lambda(-2\ln2)=\tfrac15$, đặc trưng trung bình ở Nóng là $\tfrac45(2;0)+\tfrac15(0;2)=(\tfrac85;\tfrac25)$, nên $\psi(\mathrm N,\mathrm{nh})=(0;2)-(\tfrac85;\tfrac25)=(-\tfrac85;\tfrac85)$.
2. Mệnh đề 09.16 cần hệ số $c$ không phụ thuộc hành động. Trong Định lý 09.20, $G_t$ nhân với $\psi_t$ phụ thuộc $A_t$, nên $\mathbb E[G_t\psi_t]$ nói chung khác $0$.
3. Không. Khi $\Delta\le-\tfrac12$, xác suất chọn nhanh bằng $0$, trái điều kiện $\pi_\theta(a\mid s)>0$; tại $\Delta=\pm\tfrac12$, xác suất không khả vi theo $\theta$.
:::

Kỳ vọng trong Định lý 09.20 lấy trên mọi quỹ đạo của $\pi_\theta$. Không biết $p$, kỳ vọng này không tính đúng được, nhưng mỗi số hạng chỉ cần dữ liệu của một lượt và công thức của chính sách.

## 4. Học trực tiếp chính sách: REINFORCE

<!-- note-topic-id: lec-09-topic-20 -->
### 4.1 Ý tưởng và một cập nhật

Một lượt do $\pi_\theta$ sinh ra là một mẫu của kỳ vọng trong Định lý 09.20, nên $\widehat g=\sum_{t=0}^{T-1}\gamma^tG_t\,\psi_\theta(S_t,A_t)$ là một ước lượng của $\nabla J(\theta)$. REINFORCE đi một bước tăng gradient theo $\widehat g$ sau mỗi lượt. Thuật toán tương tự Monte Carlo gradient (Thuật toán 07.10) ở chỗ chờ hết lượt và dùng lợi tức $G_t$ thực tế, không bootstrap. Nó khác ở hai chỗ: hướng cập nhật là hàm điểm $\psi_\theta(S_t,A_t)$ thay cho gradient của giá trị xấp xỉ, và mục đích là tăng $J$ thay cho giảm sai số bình phương. Cả mục tiêu lẫn bước chọn hành động đều không có phép cực đại.

Tên REINFORCE là chữ viết tắt mà Williams (1992) đặt cho họ thuật toán của ông: "REward Increment = Nonnegative Factor × Offset Reinforcement × Characteristic Eligibility". Dạng theo bước với $G_t$ và $\gamma^t$ dùng ở đây là dạng của Sutton và Barto (2018, §13.3).

::: example Ví dụ 09.11 (Một cập nhật REINFORCE trên lượt 2)
**Dữ kiện.** Xe đua, chính sách softmax của Ví dụ 09.8 tại $\theta=(0;0)$, $\gamma=\tfrac12$, $\alpha=\tfrac14$; lượt 2: $(\mathrm M,\mathrm{ch},1)$, $(\mathrm M,\mathrm{nh},2)$, $(\mathrm N,\mathrm{nh},-10)$.

**Lợi tức, tính ngược.** $G_2=-10$; $G_1=2+\tfrac12(-10)=-3$; $G_0=1+\tfrac12(-3)=-\tfrac12$. Nhân $\gamma^t$: $(-\tfrac12;-\tfrac32;-\tfrac52)$.

**Đóng góp của từng bước.** Với các hàm điểm tại $\theta=0$:

$$
\begin{aligned}
t=0:&\quad -\tfrac12\,(\tfrac12;-\tfrac12)=(-\tfrac14;\tfrac14),\\
t=1:&\quad -\tfrac32\,(-\tfrac12;\tfrac12)=(\tfrac34;-\tfrac34),\\
t=2:&\quad -\tfrac52\,(-1;1)=(\tfrac52;-\tfrac52).
\end{aligned}
$$

**Ước lượng và bước.** $\widehat g=(-\tfrac14+\tfrac34+\tfrac52;\,\tfrac14-\tfrac34-\tfrac52)=(3;-3)$, nên $\theta\leftarrow(0;0)+\tfrac14(3;-3)=(\tfrac34;-\tfrac34)$.

**Hiệu quả.** $\Delta=-\tfrac32$ cho $p_{\mathrm M}=\Lambda(-\tfrac32)\approx0{,}182$, $p_{\mathrm N}=\Lambda(-3)\approx0{,}047$, và $J$ tăng từ $\tfrac{24}{17}\approx1{,}412$ lên $\approx2{,}279$.
:::

Mọi lợi tức của lượt 2 đều âm vì lượt kết thúc ở Quá nhiệt, nên đóng góp của mỗi bước làm giảm xác suất của hành động đã chọn ở bước đó, mạnh nhất ở bước cuối, nơi hành động nhanh ở Nóng nhận $-10$. Ở $t=0$, hành động là chậm ở Mát, nên đóng góp $(-\tfrac14;\tfrac14)$ vào $\widehat g$ đẩy $\Delta$ theo hướng tăng, với độ lớn $\tfrac12$ tính theo $\Delta$; hai bước sau là nhanh, với đóng góp theo hướng giảm, độ lớn $\tfrac32$ và $5$. Tổng các đóng góp theo $\Delta$ là $-6$; nhân với $\alpha=\tfrac14$, $\Delta$ tới $-\tfrac32$.

<!-- note-topic-id: lec-09-topic-12 -->
### 4.2 Thuật toán REINFORCE

::: algorithm Thuật toán 09.22 (REINFORCE)
**Đầu vào.** Chính sách tham số hóa $\pi_\theta$ với $\theta_0$; hệ số chiết khấu $\gamma$; bước học $\alpha$; số lượt $M$.

**Đầu ra.** Tham số $\theta$.

`REINFORCE`$(M)$, với $\gamma$ và $\alpha$ ở Đầu vào
1. $\theta\leftarrow\theta_0$.
2. Với $k=1,\dots,M$:
   1. **Sinh lượt:** $(S_0,A_0,R_1,\dots,R_T,S_T)\leftarrow$ `SINH-LƯỢT`$(\pi_\theta)$.
   2. **Tính lợi tức:** $(G_0,\dots,G_{T-1})\leftarrow$ `TÍNH-LỢI-TỨC`$(R_1,\dots,R_T,\gamma)$.
   3. **Ước lượng gradient:** $\widehat g\leftarrow\sum_{t=0}^{T-1}\gamma^tG_t$ `HÀM-ĐIỂM`$(\theta,S_t,A_t)$, mọi hàm điểm tính tại cùng $\theta$.
   4. **Cập nhật:** $\theta\leftarrow$ `CẬP-NHẬT-CHÍNH-SÁCH`$(\theta,\widehat g,\alpha)$.
3. Trả $\theta$.

`SINH-LƯỢT`$(\pi_\theta)$ và `TÍNH-LỢI-TỨC`$(R_1,\dots,R_T,\gamma)$ như Thuật toán 05.9; ở đây `SINH-LƯỢT` ghi cả các hành động $A_t\sim\pi_\theta(\cdot\mid S_t)$, và $\theta$ không đổi trong cả lượt.

`HÀM-ĐIỂM`$(\theta,s,a)$: $\psi_\theta(s,a)=\nabla_\theta\log\pi_\theta(a\mid s)$; với softmax tuyến tính, $x(s,a)-\sum_b\pi_\theta(b\mid s)\,x(s,b)$ (Mệnh đề 09.15).

`CẬP-NHẬT-CHÍNH-SÁCH`$(\theta,\widehat g,\alpha)$: trả $\theta+\alpha\,\widehat g$.
:::

::: example Ví dụ 09.12 (Chạy tay REINFORCE trên lượt 1)
**Dữ kiện.** Như Ví dụ 09.11, với lượt 1: $(\mathrm M,\mathrm{nh},2)$, $(\mathrm N,\mathrm{ch},1)$, $(\mathrm M,\mathrm{nh},2)$, $(\mathrm N,\mathrm{nh},-10)$; $\theta=(0;0)$.

| $t$ | $(S_t,A_t,R_{t+1})$ | $G_t$ (`TÍNH-LỢI-TỨC`) | $\gamma^tG_t$ | $\psi_t$ (`HÀM-ĐIỂM`) | $\gamma^tG_t\psi_t$ |
|---:|---|---:|---:|---|---|
| 0 | $(\mathrm M,\mathrm{nh},2)$ | $\tfrac74$ | $\tfrac74$ | $(-\tfrac12;\tfrac12)$ | $(-\tfrac78;\tfrac78)$ |
| 1 | $(\mathrm N,\mathrm{ch},1)$ | $-\tfrac12$ | $-\tfrac14$ | $(1;-1)$ | $(-\tfrac14;\tfrac14)$ |
| 2 | $(\mathrm M,\mathrm{nh},2)$ | $-3$ | $-\tfrac34$ | $(-\tfrac12;\tfrac12)$ | $(\tfrac38;-\tfrac38)$ |
| 3 | $(\mathrm N,\mathrm{nh},-10)$ | $-10$ | $-\tfrac54$ | $(-1;1)$ | $(\tfrac54;-\tfrac54)$ |

**Tổng.** Tọa độ đầu: $-\tfrac78-\tfrac28+\tfrac38+\tfrac{10}8=\tfrac48$, nên $\widehat g=(\tfrac12;-\tfrac12)$.

**Bước.** $\theta\leftarrow\tfrac14(\tfrac12;-\tfrac12)=(\tfrac18;-\tfrac18)$, $\Delta=-\tfrac14$, $p_{\mathrm M}=\Lambda(-\tfrac14)\approx0{,}438$, $p_{\mathrm N}=\Lambda(-\tfrac12)\approx0{,}378$; $J$ tăng từ $\approx1{,}412$ lên $\approx1{,}746$.
:::

Ở bước $t=0$, hành động nhanh ở Mát có lợi tức dương $\tfrac74$, nên đóng góp của nó tăng xác suất chọn nhanh. Ba bước sau có lợi tức âm; bước $t=1$ (chậm ở Nóng, lợi tức $-\tfrac12$) giảm xác suất chọn chậm ở Nóng, dù chậm là hành động tối ưu ở đó. Tổng vẫn kéo $\Delta$ xuống, nhưng chỉ $\tfrac14$ so với $\tfrac32$ của lượt 2.

Các hàm dưới đây cài đặt Thuật toán 09.22 cho chính sách softmax trên đặc trưng $x(s,a)=o(s)\,e_a$; `compute_returns` là hàm của Bài 05, `generate_episode` là hàm của Bài 06.

```python fold
def softmax_policy(theta, o, n_actions):
    # chính sách softmax (Định nghĩa 09.12(a)): π_θ(a | s) = e^{h(s,a,θ)} / Σ_b e^{h(s,b,θ)}
    # sở thích tuyến tính h(s, a, θ) = θᵀ x(s, a) với x(s, a) = o(s) e_a: khối a của θ nhân quan sát o
    d = len(o)
    h = [sum(theta[a * d + j] * o[j] for j in range(d)) for a in range(n_actions)]
    w = [exp(ha - max(h)) for ha in h]                   # trừ max(h) để e^h không tràn số; π không đổi
    return [wa / sum(w) for wa in w]
```

```python fold
def score_softmax(theta, o, a, n_actions):
    # HÀM-ĐIỂM(θ, S, A) của softmax tuyến tính (Định nghĩa 09.14, Mệnh đề 09.15): ψ_θ(s, a) = ∇_θ log π_θ(a | s)
    #   = x(s, a) − Σ_b π_θ(b | s) x(s, b), với x(s, b) = o(s) e_b (khối b bằng o, các khối khác 0)
    # khối b của ψ: (1[b = a] − π_θ(b | s)) o
    pi = softmax_policy(theta, o, n_actions)
    return [((b == a) - pi[b]) * oj for b in range(n_actions) for oj in o]
```

```python fold
def compute_returns(rewards, gamma):
    # TÍNH-LỢI-TỨC(R_{1:T}, γ) (cùng hàm của Bài 05): G_t = R_{t+1} + γ G_{t+1}, tính ngược từ G_T = 0
    # rewards[t] là R_{t+1}; trả danh sách [G_0, G_1, ..., G_{T−1}]
    G, acc = [0] * len(rewards), 0
    for t in range(len(rewards) - 1, -1, -1):
        acc = rewards[t] + gamma * acc
        G[t] = acc
    return G
```

```python fold
def reinforce_grad(theta, obs, actions, rewards, gamma, n_actions, discount_t=True):
    # ước lượng gradient của REINFORCE trên một lượt (Thuật toán 09.22): ĝ = Σ_t γ^t G_t ψ_θ(S_t, A_t)
    # mọi ψ_t tính tại cùng θ (θ cũ, cố định trong lượt); discount_t=False bỏ trọng số γ^t (Ví dụ 09.14)
    G = compute_returns(rewards, gamma)                          # TÍNH-LỢI-TỨC
    g_hat = [0] * len(theta)
    for t, (o, a) in enumerate(zip(obs, actions)):
        w = gamma ** t * G[t] if discount_t else G[t]
        psi = score_softmax(theta, o, a, n_actions)      # HÀM-ĐIỂM(θ, S_t, A_t)
        g_hat = [gk + w * pk for gk, pk in zip(g_hat, psi)]
    return g_hat
```

```python fold
def sample_action(probs, rng):
    # lấy mẫu A ~ π_θ(· | s) bằng phép nghịch đảo hàm phân phối: một số đều u ∈ [0, 1),
    # chọn a nhỏ nhất có π(0) + ... + π(a) > u; không lấy cực đại
    u, acc = rng.random(), 0
    for a, p in enumerate(probs):
        acc += p
        if u < acc:
            return a
    return len(probs) - 1                                # chặn sai số làm tròn khi tổng < 1
```

```python fold
def generate_episode(env, policy):
    # SINH-LƯỢT(π) (cùng hàm của Bài 06): chạy policy từ S_0 tới trạng thái kết thúc hoặc tới khi môi trường cắt lượt
    # policy(s) trả một hành động; với REINFORCE, policy lấy mẫu A_t ~ π_θ(· | S_t) với θ cố định trong cả lượt
    s, _ = env.reset()
    ep = {"states": [s], "actions": [], "rewards": []}
    while True:
        a = policy(s)
        s, r, terminated, truncated, _ = env.step(a)
        ep["states"].append(s); ep["actions"].append(a); ep["rewards"].append(r)
        if terminated or truncated:
            ep["terminated"] = terminated        # False: lượt bị cắt, G_t không đúng (Nhận xét 09.24)
            return ep
```

```python fold
def policy_update(theta, g_hat, alpha):
    # CẬP-NHẬT-CHÍNH-SÁCH(θ, ĝ, α): bước đi lên θ ← θ + α ĝ (cực đại hóa J, dấu cộng)
    return [tk + alpha * gk for tk, gk in zip(theta, g_hat)]
```

```python fold
def train_reinforce(env, d, n_actions, n_episodes, gamma, alpha, rng, theta=None):
    # REINFORCE (Thuật toán 09.22): mỗi lượt thu bằng π_θ hiện tại, rồi một bước đi lên theo ĝ
    # θ: |A|·d số (softmax trên x(s, a) = o(s) e_a), mặc định θ_0 = 0
    theta = [0] * (d * n_actions) if theta is None else list(theta)
    for _ in range(n_episodes):
        policy = lambda o: sample_action(softmax_policy(theta, o, n_actions), rng)     # A ~ π_θ(· | o), θ cố định
        ep = generate_episode(env, policy)                                              # SINH-LƯỢT
        g_hat = reinforce_grad(theta, ep["states"][:-1], ep["actions"], ep["rewards"],
                               gamma, n_actions)                # TÍNH-LỢI-TỨC, HÀM-ĐIỂM, ĝ tại θ cũ
        theta = policy_update(theta, g_hat, alpha)                                      # CẬP-NHẬT-CHÍNH-SÁCH
    return theta
```

::: corollary Hệ quả 09.23 (REINFORCE cho ước lượng không chệch của gradient)
**Giả thiết.** (G1)–(G4); lượt do $\pi_\theta$ sinh ra, với $\theta$ cố định trong cả lượt.

**Kết luận.** $\mathbb E[\widehat g]=\nabla J(\theta)$, với $\widehat g=\sum_{t=0}^{T-1}\gamma^tG_t\,\psi_\theta(S_t,A_t)$.
:::

::: proof Chứng minh
$\widehat g$ là đại lượng ngẫu nhiên trong kỳ vọng của Định lý 09.20, tính trên một lượt có phân phối $p_\theta$. Lấy kỳ vọng được vế phải của định lý, tức $\nabla J(\theta)$. $\square$
:::

<!-- note-topic-id: lec-09-topic-21 -->
### 4.3 Cài đặt

::: remark Nhận xét 09.24 (Cài đặt REINFORCE)
- **Lấy mẫu, không lấy cực đại.** Hành động được rút từ $\pi_\theta(\cdot\mid S_t)$, như `sample_action`; chọn $\arg\max$ làm lượt không còn do $\pi_\theta$ sinh, và Hệ quả 09.23 không áp dụng.
- **Lợi tức sau khi lượt kết thúc.** `TÍNH-LỢI-TỨC` chạy ngược một lần, $O(T)$ phép tính; trước khi lượt kết thúc, chưa có $G_t$ nào.
- **$\theta$ cố định trong lượt.** Mọi $\psi_t$ tính tại $\theta$ đã sinh lượt. Hộp REINFORCE của Sutton và Barto (2018, tr. 328) cập nhật $\theta\leftarrow\theta+\alpha\gamma^tG_t\psi_\theta(S_t,A_t)$ sau từng bước $t$, với $\theta$ đang đổi. Hai cách trùng nhau khi $\alpha\to0$, nhưng chỉ cách cộng dồn cho một mẫu của $\nabla J$ tại $\theta$ đã sinh lượt.
- **Hàm mất mát thay thế.** Thư viện học sâu hạ gradient, nên cài đặt dùng hàm mất mát thay thế (surrogate loss) $L(\theta)=-\sum_t\gamma^tG_t\log\pi_\theta(A_t\mid S_t)$, với $G_t$ là hằng số; khi đó $-\nabla L=\widehat g$. Giá trị của $L$ không đo chất lượng chính sách, chỉ gradient của nó có nghĩa. Notebook của chương có hàm `reinforce_loss(pol, O, A, rs, gamma, discount_t=True)` theo đúng công thức này.
- **Lượt bị cắt.** Khi lượt dừng vì giới hạn số bước ($U=1$), $G_t$ thiếu phần thưởng sau điểm cắt, nên $\widehat g$ không còn là mẫu của $\nabla J$. Trên xe đua, `generate_episode` dừng ở $Z=1$ hay $U=1$; với giới hạn $200$ bước và $\gamma=\tfrac12$, phần thiếu của $G_0$ có trọng số không quá $2^{-200}$.
- **Không dùng lại lượt cũ.** Sau một bước, $\theta$ đã đổi, và lượt cũ không còn là mẫu của $p_\theta$ mới.
:::

<!-- note-topic-id: lec-09-topic-22 -->
### 4.4 Độ chệch, phương sai, hội tụ và chi phí

Hệ quả 09.23 nói về kỳ vọng của $\widehat g$. Ví dụ sau cho thấy từng lượt cho bước khác xa kỳ vọng đó.

::: example Ví dụ 09.13 (Ba lượt, ba bước)
**Dữ kiện.** $\theta=(0;0)$, $\gamma=\tfrac12$, $\alpha=\tfrac14$. Lượt ngắn: $(\mathrm M,\mathrm{nh},2)$, $(\mathrm N,\mathrm{nh},-10)$, với $G=(-3;-10)$ và $\gamma^tG_t=(-3;-5)$, nên $\widehat g=-3(-\tfrac12;\tfrac12)-5(-1;1)=(\tfrac{13}2;-\tfrac{13}2)$.

| Lượt | Xác suất dưới $\pi_0$ | $\widehat g$ | $\theta$ sau bước | $J$ sau bước |
|---|---:|---|---|---:|
| lượt 1 | $\tfrac1{128}$ | $(\tfrac12;-\tfrac12)$ | $(\tfrac18;-\tfrac18)$ | $\approx1{,}746$ |
| lượt 2 | $\tfrac1{16}$ | $(3;-3)$ | $(\tfrac34;-\tfrac34)$ | $\approx2{,}279$ |
| lượt ngắn | $\tfrac18$ | $(\tfrac{13}2;-\tfrac{13}2)$ | $(\tfrac{13}8;-\tfrac{13}8)$ | $\approx2{,}073$ |
| bước kỳ vọng $\alpha\nabla J(0)$ | | $(\tfrac{414}{289};-\tfrac{414}{289})$ | $(\tfrac{207}{578};-\tfrac{207}{578})$ | $\approx2{,}161$ |

**Độ dài lượt kỳ vọng.** Với $L_{\mathrm M}$, $L_{\mathrm N}$ là số bước kỳ vọng từ Mát, từ Nóng, $L_{\mathrm M}=1+\tfrac34L_{\mathrm M}+\tfrac14L_{\mathrm N}$ và $L_{\mathrm N}=1+\tfrac14L_{\mathrm M}+\tfrac14L_{\mathrm N}$, tức $L_{\mathrm M}=4+L_{\mathrm N}$ và $L_{\mathrm N}=\tfrac{4+L_{\mathrm M}}3$, nên $L_{\mathrm M}=8$.
:::

Trên mọi lượt của $\pi_0$, $\widehat g$ có kỳ vọng $\tfrac{414}{289}\approx1{,}43$ ở tọa độ đầu và độ lệch chuẩn $\approx2{,}355$ ở mỗi tọa độ; $\Pr(\widehat g_{\mathrm{nh}}>0)\approx0{,}268$, tức khoảng $27\%$ số lượt đẩy $\theta_{\mathrm{nh}}$ lên, ngược hướng của gradient. Hai số này tính bằng máy trên toàn bộ phân phối của lượt, không bằng mô phỏng.

![Đường J theo Delta trên xe đua. Từ Delta bằng 0, J bằng 24/17, ba mũi tên của ba bước REINFORCE: lượt 1 tới Delta âm 1/4, J khoảng 1,75; lượt 2 tới âm 3/2, J khoảng 2,28; lượt ngắn tới âm 13/4, J khoảng 2,07, vượt qua đỉnh. Mũi tên nét đứt của bước kỳ vọng tới khoảng âm 0,72, J khoảng 2,16.](img/lec-09/reinforce-three-steps.svg)

Lượt ngắn có xác suất lớn nhất trong mọi lượt, $\tfrac18$, và cho bước dài nhất, nhưng bước đó đưa $\Delta$ tới $-\tfrac{13}4$, vượt đỉnh $\Delta\approx-1{,}27$ của đường $J$, nên $J$ sau bước thấp hơn sau lượt 2. Phương sai của $\widehat g$ có ba nguồn trên ví dụ này:

- lợi tức $G_t$ của một lượt ngẫu nhiên;
- độ dài lượt ngẫu nhiên, với kỳ vọng $8$ số hạng trong tổng;
- hàm điểm $\psi_t$, đổi dấu theo hành động được lấy mẫu.

::: example Ví dụ 09.14 (Bỏ trọng số $\gamma^t$)
**Lượt 1.** $\sum_tG_t\psi_t=\tfrac74(-\tfrac12;\tfrac12)-\tfrac12(1;-1)-3(-\tfrac12;\tfrac12)-10(-1;1)$; tọa độ đầu bằng $-\tfrac78-\tfrac48+\tfrac{12}8+\tfrac{80}8=\tfrac{81}8$, nên ước lượng là $(\tfrac{81}8;-\tfrac{81}8)$ thay cho $(\tfrac12;-\tfrac12)$.

**Kỳ vọng.** Trên mọi lượt của $\pi_0$, kỳ vọng của $\sum_tG_t\psi_t$ là $(11;-11)$, so với $\nabla J(0)\approx(1{,}43;-1{,}43)$.
:::

Bỏ $\gamma^t$ cho một ước lượng chệch của $\nabla J$. Tại $\theta=0$, kỳ vọng của nó cùng chiều $\nabla J$ nhưng dài gấp gần tám lần; tại $\theta=(\tfrac34;-\tfrac34)$, kỳ vọng đó là $\approx(8{,}86;-8{,}86)$, ngược chiều $\nabla J\approx(-0{,}094;0{,}094)$.

::: remark Nhận xét 09.25 (Hội tụ và chi phí của REINFORCE)
**Hội tụ.** Với $\alpha$ đủ nhỏ, mỗi bước làm $J$ tăng theo kỳ vọng. Với bước học $\alpha_k$ thỏa điều kiện Robbins–Monro $\sum_k\alpha_k=\infty$, $\sum_k\alpha_k^2<\infty$, REINFORCE hội tụ tới một điểm dừng của $J$, thường là cực đại địa phương (Sutton và Barto 2018, tr. 329).

**Chi phí.** Mỗi lượt cần $O(Td)$ phép tính cho $T$ hàm điểm và bộ nhớ cho một lượt; không có mạng giá trị, không có bộ nhớ phát lại. Mỗi lượt chỉ dùng một lần, và phương sai lớn của $\widehat g$ buộc bước học nhỏ: trên xe đua, chạy `train_reinforce` ở trên với $\alpha=\tfrac1{32}$ trong $1\,000$ lượt, hạt giống $0$ đến $5$, đưa $J$ từ $1{,}41$ lên trung bình $2{,}24$, dưới cực đại $2{,}29$ của lớp.
:::

**Câu hỏi tự kiểm tra.**

1. Tính $\sum_tG_t\psi_t$ (bỏ $\gamma^t$) trên lượt 2 tại $\theta=0$.
2. Vì sao REINFORCE không rút lượt từ một bộ nhớ phát lại như DQN?

::: solution Lời giải câu hỏi tự kiểm tra
1. $-\tfrac12(\tfrac12;-\tfrac12)-3(-\tfrac12;\tfrac12)-10(-1;1)$; tọa độ đầu bằng $-\tfrac14+\tfrac32+10=\tfrac{45}4$, nên kết quả là $(\tfrac{45}4;-\tfrac{45}4)$, so với $(3;-3)$ khi có $\gamma^t$.
2. Hệ quả 09.23 cần lượt do $\pi_\theta$ hiện tại sinh. Lượt trong bộ nhớ do các $\theta$ cũ sinh, nên kỳ vọng của $\widehat g$ trên chúng nói chung khác $\nabla J(\theta)$.
:::

Dưới $\pi_0$, độ lệch chuẩn $2{,}355$ của mỗi tọa độ của $\widehat g$ lớn gấp khoảng $1{,}6$ lần độ lớn $1{,}43$ của gradient, nên REINFORCE cần bước học nhỏ hay trung bình trên nhiều lượt.

## Tình huống áp dụng và ứng dụng

::: application Tình huống 09.1 (DQN kép trên CartPole, Lunar Lander và Flappy Bird trong notebook)
**Bối cảnh.** Notebook `thuc-hanh-double-dqn-reinforce-cartpole-lunarlander-flappybird.ipynb` giữ cấu hình DQN của chương trước và chỉ đổi mục tiêu (Định nghĩa 09.5) bằng tùy chọn `double` của `dqn_loss`. Phép đo: so $Q_0=\max_aQ_\theta(O_0,a)$ với lợi tức thực tế $G_0$ trên các lượt đánh giá, trên tám hạt giống.

**Giả thiết.** $\theta^-$ là một bản cũ của $\theta$, không độc lập với nó, nên Mệnh đề 09.4 không áp dụng. Sai số của mạng không có gì bảo đảm là không chệch, nên Mệnh đề 09.2 không cho dấu của độ chệch.

**Kết quả.** Trung bình $Q_0-G_0$ giảm từ $47{,}5$ xuống $34{,}5$ trên Lunar Lander ($t=-1{,}97$) và từ $15{,}8$ xuống $11{,}2$ trên CartPole ($t=-1{,}44$). Trên CartPole, $Q_0$ trung bình là $114{,}2$ với DQN và $109{,}5$ với DQN kép, cả hai trên cận $100$ của mọi lợi tức. Trên Breakout, notebook thứ hai cho $Q_0-G_0$ của DQN là $0{,}91$; $1{,}76$; $1{,}42$ và của DQN kép là $0{,}47$; $0{,}10$; $0{,}30$ trên ba hạt giống. Chính sách cuối của DQN kép đạt trung bình $137{,}4$ trên Lunar Lander, so với $187{,}3$ của DQN, $t=-1{,}36$; trên Flappy Bird đạt $29{,}0$ ống, so với $26{,}3$, $t=0{,}49$. Với tám hạt giống, ngưỡng hai phía $5\%$ của thống kê $t$ ghép cặp là $2{,}36$, nên không hiệu nào có $t$ ở trên có ý nghĩa thống kê.

**Giới hạn.** Tám hạt giống không đủ để phân biệt các hiệu cỡ vài phần trăm, và mức giảm của độ chệch thay đổi theo hạt giống và môi trường; kết luận rằng DQN kép giảm độ chệch lên dựa trên các phép đo của van Hasselt, Guez và Silver (2016) trên Atari. Ví dụ 09.2 là một lần chạy của notebook Bài 08, nên không so được với các trung bình ở đây.
:::

::: application Tình huống 09.2 (REINFORCE trên lượt cũ của bộ nhớ phát lại)
**Bối cảnh.** Một cài đặt REINFORCE (Thuật toán 09.22) muốn tiết kiệm lượt chạy: nó lưu các lượt cũ và tính $\widehat g$ trên chúng tại tham số hiện tại, như DQN dùng lại mẫu chuyển. Trên xe đua với $\gamma=\tfrac12$, bộ nhớ chứa các lượt của $\pi_0$ ($\theta=0$), và tham số hiện tại là $\theta=(\tfrac34;-\tfrac34)$, sau Ví dụ 09.11.

**Giả thiết bị vi phạm.** Hệ quả 09.23 cần lượt do chính $\pi_\theta$ sinh ra. Lượt của $\pi_0$ có phân phối $p_0$, không phải $p_\theta$.

**Áp dụng.** Trên các lượt của $\pi_0$, kỳ vọng của $G_t$ khi biết $(S_t,A_t)$ là $q_{\pi_0}$, nên kỳ vọng của $\widehat g$ tính bằng hàm điểm tại $\theta$ là

$$
\sum_s\Bigl(\sum_t\gamma^t\Pr_{\pi_0}(S_t=s)\Bigr)\sum_a\pi_0(a\mid s)\,q_{\pi_0}(s,a)\,\psi_\theta(s,a).
$$

Tọa độ đầu gồm $\approx-0{,}496$ từ Mát và $\approx2{,}243$ từ Nóng, tổng $\approx1{,}7464$. Gradient đúng tại $\theta$ là $\nabla J\approx(-0{,}094;0{,}094)$: $\theta$ đã vượt cực đại của lớp, và gradient đúng chỉ hướng ngược lại.

**Hậu quả.** Dùng lượt cũ, bước tiếp theo kéo $\Delta$ xa thêm khỏi đỉnh, và $J$ giảm.
:::

<!-- note-topic-id: lec-09-topic-13 -->
## Tóm tắt chương

- **Độ chệch của phép cực đại.** Với các ước lượng không chệch, $\beta=\mathbb E[\max_a\widehat Q_a]-\max_aq_a\ge0$, bằng $0$ khi một hành động tốt nhất luôn thắng (Mệnh đề 09.2); ở Mát với nhiễu $\pm1$, $\beta=\tfrac5{16}$, ở Nóng $\beta=0$.
- **Ước lượng kép.** Chọn bằng bản $A$, đánh giá bằng bản $B$ độc lập và không chệch cho $\mathbb E[\widehat Q^B_{a^*}]\le\max_aq_a$ (Mệnh đề 09.4); ở Mát, $\tfrac{53}{16}$, chệch $-\tfrac3{16}$.
- **DQN kép.** Mục tiêu $R_i+\gamma(1-Z_i)Q_{\theta^-}(O'_i,\arg\max_{a'}Q_\theta(O'_i,a'))$ không lớn hơn mục tiêu DQN và trùng nó khi $\theta^-=\theta$ (Hệ quả 09.7); trên $\tau_0$ cuối lượt 1, $\tfrac{19}8$ thay cho $\tfrac{79}{32}$. Q-learning kép dùng cùng nguyên tắc với hai bảng.
- **Chính sách softmax.** $\pi_\theta(\mathrm{nh}\mid s)=\Lambda(o(s)\Delta)$ trên đặc trưng mức nóng; $\theta=(0;-\ln3)$ cho $J=\tfrac{308}{135}\approx2{,}28$, cao hơn $2$ của mọi chính sách tham lam.
- **Hàm điểm.** $\psi=x(s,a)-\sum_b\pi_\theta(b\mid s)x(s,b)$ cho softmax, $\tfrac{a-\mu}{\sigma^2}x(s)$ cho Gaussian, và $\mathbb E_A[c\,\psi]=0$ khi miền hỗ trợ không đổi (Mệnh đề 09.15, 09.16).
- **Định lý gradient chính sách.** Dưới (G1)–(G4), $\nabla J=\mathbb E\bigl[\sum_t\gamma^tG_t\psi_t\bigr]$ (Định lý 09.20); trên xe đua tại $\theta=0$, $\nabla J=(\tfrac{414}{289};-\tfrac{414}{289})$, khớp dạng phân bố chiếm dụng.
- **REINFORCE.** Một lượt cho ước lượng không chệch $\widehat g$ (Hệ quả 09.23); lượt 1 cho $\widehat g=(\tfrac12;-\tfrac12)$ và đưa $J$ từ $1{,}41$ lên $1{,}75$, nhưng độ lệch chuẩn mỗi tọa độ của $\widehat g$ là $\approx2{,}355$, so với kỳ vọng $1{,}43$.

**Câu hỏi ôn cuối chương.**

1. Phép cực đại ở hai chỗ nào của DQN, và mỗi phương pháp của chương sửa chỗ nào?
2. Vì sao DQN kép không bảo đảm hết chệch lên, dù ước lượng kép của Mệnh đề 09.4 không chệch lên?
3. Vì sao định lý gradient chính sách không cần biết động lực $p$?
4. Trên xe đua tại $\theta=0$, ba lượt cho $\widehat g$ là $(\tfrac12;-\tfrac12)$, $(3;-3)$ và $(\tfrac{13}2;-\tfrac{13}2)$. Điều này có mâu thuẫn với Hệ quả 09.23 không? Giải thích.
5. So số lần tính xuôi của mạng ở mỗi bước tối ưu của DQN và DQN kép, và nêu bộ nhớ REINFORCE cần cho mỗi lượt.

::: solution Lời giải câu hỏi ôn cuối chương
1. Trong mục tiêu, $\max_{a'}Q_{\theta^-}(O'_i,a')$, và khi chọn hành động tham lam. DQN kép và Q-learning kép sửa chỗ thứ nhất bằng cách tách chọn khỏi đánh giá; chính sách tham số hóa và REINFORCE bỏ phép cực đại ở chỗ thứ hai, và REINFORCE dùng lợi tức thực tế nên mục tiêu cũng không có phép cực đại.
2. Mệnh đề 09.4 cần hai bản độc lập. $\theta^-$ là bản chép của $\theta$ từ lần đồng bộ trước, học trên cùng bộ nhớ, nên hai bản phụ thuộc nhau; trên CartPole, $Q_0$ trung bình của DQN kép vẫn là $109{,}5>100$.
3. Trong $\log p_\theta(\zeta)$, các hạng chứa $p$ không phụ thuộc $\theta$, nên biến mất khi lấy gradient (Bổ đề 09.18); mỗi số hạng $\gamma^tG_t\psi_t$ chỉ cần dữ liệu của lượt và công thức của chính sách.
4. Không. Hệ quả 09.23 nói về kỳ vọng theo mọi lượt, $\tfrac{414}{289}\approx1{,}43$ ở tọa độ đầu; từng lượt cho các giá trị khác nhau, và chính sự phân tán đó là phương sai của $\widehat g$.
5. DQN tính xuôi hai lần: mạng $\theta$ trên $O_i$ và mạng $\theta^-$ trên $O'_i$; DQN kép thêm một lần, mạng $\theta$ trên $O'_i$ để chọn $a^*_i$. REINFORCE giữ cả lượt, $O(T)$ bộ trạng thái, hành động và phần thưởng, vì `TÍNH-LỢI-TỨC` cần mọi phần thưởng.
:::

Bài 10 giữ ước lượng gradient của REINFORCE và giảm phương sai của nó: trừ khỏi lợi tức một đường cơ sở không phụ thuộc hành động, rồi thay lợi tức Monte Carlo bằng một hàm giá trị học được trong phương pháp actor–critic.

## Bài tập củng cố

Trừ Bài tập 09.7 và 09.11, các bài dùng xe đua với $\gamma=\tfrac12$: trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$, kết thúc); chậm ở Mát cho $1$ và ở lại Mát; nhanh ở Mát cho $2$, sang Mát hay Nóng với xác suất $\tfrac12$; chậm ở Nóng cho $1$, sang Mát hay Nóng với xác suất $\tfrac12$; nhanh ở Nóng cho $-10$ và vào Quá nhiệt; $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$. Quan sát $o(\mathrm M)=1$, $o(\mathrm N)=2$, đặc trưng $x(s,a)=o(s)\,e_a$, $\theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$, $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$, $\alpha=\tfrac14$; hòa chọn chậm. Lượt 1: $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$; lượt 2: $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$.

### Mức nhận biết

::: exercise Bài tập 09.1 (Phép cực đại trên ước lượng không chệch)
Như Ví dụ 09.4, nhưng nhiễu bằng $-3$ hay $3$ với xác suất $\tfrac12$, độc lập giữa hai hành động. (a) Liệt kê bốn cặp ước lượng và cực đại của chúng ở Mát, rồi tính $\beta$. (b) Tính $\beta$ ở Nóng. (c) Giải thích vì sao $\beta$ ở Mát tăng so với $\tfrac5{16}$ của nhiễu $\pm1$.
:::

::: hint
Ở Nóng, so giá trị nhỏ nhất của $\widehat Q_{\mathrm{ch}}$ với giá trị lớn nhất của $\widehat Q_{\mathrm{nh}}$.
:::

::: solution
**Câu (a).** $\widehat Q_{\mathrm{ch}}\in\{-\tfrac14;\tfrac{23}4\}$, $\widehat Q_{\mathrm{nh}}\in\{\tfrac12;\tfrac{13}2\}$. Bốn cặp $(-\tfrac14;\tfrac12)$, $(-\tfrac14;\tfrac{13}2)$, $(\tfrac{23}4;\tfrac12)$, $(\tfrac{23}4;\tfrac{13}2)$ cho cực đại $\tfrac12$, $\tfrac{13}2$, $\tfrac{23}4$, $\tfrac{13}2$. $\mathbb E[\max]=\tfrac14\cdot\tfrac{2+26+23+26}4=\tfrac{77}{16}$, nên $\beta=\tfrac{77}{16}-\tfrac{56}{16}=\tfrac{21}{16}$.

**Câu (b).** $\widehat Q_{\mathrm{ch}}\ge-\tfrac12>-7\ge\widehat Q_{\mathrm{nh}}$: chậm luôn thắng, $\beta=0$.

**Câu (c).** Khoảng cách $d=\tfrac34$ giữa hai giá trị đúng ở Mát không đổi, còn nhiễu tăng từ $\pm1$ lên $\pm3$. Ở cặp $(\tfrac{23}4;\tfrac12)$, chậm thắng với phần vượt $\tfrac{23}4-\tfrac72=\tfrac94$ so với giá trị lớn nhất đúng, thay cho $\tfrac14$ ở cặp tương ứng với nhiễu $\pm1$. Kết quả khớp công thức $\tfrac{2c-d}4=\tfrac{6-3/4}4=\tfrac{21}{16}$ của Bài tập 09.2.
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 09.2 (Độ chệch khi một hành động tốt hơn)
Hai hành động có $q_1=q_2+d$ với $d\ge0$; $\widehat Q_a=q_a+\xi_a$ với $\xi_1$, $\xi_2$ độc lập, mỗi nhiễu bằng $-c$ hay $c$ với xác suất $\tfrac12$, $c>0$. Chứng minh $\beta=\max\bigl(0;\tfrac{2c-d}4\bigr)$, rồi kiểm với Mát.
:::

::: hint
Ba trong bốn cặp nhiễu có cực đại xác định ngay; chỉ cặp $(\xi_1;\xi_2)=(-c;c)$ cần so $q_1-c$ với $q_2+c$.
:::

::: solution
**Ba cặp xác định.** Với $\xi_1=c$, cực đại là $q_1+c$ ở cả hai giá trị của $\xi_2$, vì $q_1+c\ge q_2+c$. Với $(\xi_1;\xi_2)=(-c;-c)$, cực đại là $q_1-c$.

**Cặp còn lại.** Với $(-c;c)$, cực đại là $\max(q_1-c;q_1-d+c)=q_1-c+\max(0;2c-d)$.

**Kỳ vọng.** $\mathbb E[\max]=\tfrac14\bigl[2(q_1+c)+(q_1-c)+q_1-c+\max(0;2c-d)\bigr]=q_1+\tfrac14\max(0;2c-d)$, và $\max_aq_a=q_1$, nên $\beta=\max\bigl(0;\tfrac{2c-d}4\bigr)$.

**Ở Mát.** $d=\tfrac72-\tfrac{11}4=\tfrac34$, $c=1$: $\beta=\tfrac{2-3/4}4=\tfrac5{16}$, đúng Ví dụ 09.4.
:::

::: exercise Bài tập 09.3 (Mục tiêu DQN và DQN kép với cờ kết thúc và cờ cắt ngắn)
Dùng $\theta=(\tfrac38;-\tfrac{129}{64})$ và $\theta^-=(\tfrac38;\tfrac{15}{32})$ cuối Ví dụ 08.11, lô $\{\tau_1,\tau_3\}$, $\gamma=\tfrac12$, $\alpha=\tfrac14$. (a) Tính mục tiêu DQN và mục tiêu DQN kép của hai mẫu. (b) Giả sử $\tau_1$ được ghi với $U=1$, $Z=0$ vì lượt bị cắt ở bước đó. Hai mục tiêu của $\tau_1$ có đổi không? (c) Tính $\theta$ sau một bước `BƯỚC-GRADIENT` của DQN kép và của DQN.
:::

::: hint
$\tau_1$ có $O'=\mathrm M$, nên cần $\mathbf q_\theta(1)$ và $\mathbf q_{\theta^-}(1)$; cả hai mẫu có $o=2$, nên gradient của dự đoán là $2e_a$.
:::

::: solution
**Câu (a).** $\mathbf q_\theta(1)=(\tfrac38;-\tfrac{129}{64})$ chọn chậm; $\mathbf q_{\theta^-}(1)=(\tfrac38;\tfrac{15}{32})$. DQN: $y_1=1+\tfrac12\cdot\tfrac{15}{32}=\tfrac{79}{64}$; DQN kép: $y_1=1+\tfrac12\cdot\tfrac38=\tfrac{19}{16}$. $\tau_3$ có $Z=1$: $y_3=-10$ ở cả hai.

**Câu (b).** Không. Mục tiêu chỉ nhân với $1-Z$; cờ $U$ chỉ đặt lại lượt, và mục tiêu vẫn bootstrap tại $O'$.

**Câu (c).** Dự đoán: $q_1=2\cdot\tfrac38=\tfrac34$, $q_3=2\cdot(-\tfrac{129}{64})=-\tfrac{129}{32}$. DQN kép: $\delta_1=\tfrac{19}{16}-\tfrac{12}{16}=\tfrac7{16}$, $\delta_3=-10+\tfrac{129}{32}=-\tfrac{191}{32}$; với $\tfrac{\alpha}{\lvert B\rvert}=\tfrac18$, $\theta_{\mathrm{ch}}=\tfrac38+\tfrac18\cdot\tfrac7{16}\cdot2=\tfrac{31}{64}$ và $\theta_{\mathrm{nh}}=-\tfrac{129}{64}+\tfrac18\cdot(-\tfrac{191}{32})\cdot2=-\tfrac{449}{128}$. DQN: $\delta_1=\tfrac{79}{64}-\tfrac{48}{64}=\tfrac{31}{64}$, nên $\theta_{\mathrm{ch}}=\tfrac38+\tfrac{31}{256}=\tfrac{127}{256}$, còn $\theta_{\mathrm{nh}}=-\tfrac{449}{128}$ như DQN kép vì $\tau_3$ không bootstrap.
:::

::: exercise Bài tập 09.4 (Nhánh còn lại của Q-learning kép)
Chạy Thuật toán 09.10 trên lượt 1 với $Q_1=Q_2=0$, $\alpha=\tfrac14$, đồng xu lần lượt chọn $Q_1$, $Q_1$, $Q_2$, $Q_2$. Với mỗi bước, ghi bảng được cập nhật, $a^*$, $y$ và giá trị mới. So mục tiêu ở bước 1 với mục tiêu của Q-learning một bảng.
:::

::: hint
Ở bước 1, bảng $Q_1$ chọn hành động ở Mát theo $Q_1(\mathrm M,\cdot)$, đã đổi ở bước 0; bảng $Q_2$ đánh giá.
:::

::: solution
**Tại $t=0$.** $Q_1$; $a^*=\mathrm{ch}$ theo $Q_1(\mathrm N,\cdot)=(0;0)$; $y=2+\tfrac12Q_2(\mathrm N,\mathrm{ch})=2$; $Q_1(\mathrm M,\mathrm{nh})=\tfrac12$.

**Tại $t=1$.** $Q_1$; $a^*=\mathrm{nh}$ theo $Q_1(\mathrm M,\cdot)=(0;\tfrac12)$; $y=1+\tfrac12Q_2(\mathrm M,\mathrm{nh})=1$; $Q_1(\mathrm N,\mathrm{ch})=\tfrac14$. Q-learning một bảng dùng $\max_{a'}Q(\mathrm M,a')=\tfrac12$ và cho $y=\tfrac54$: bảng chọn nhanh nhờ giá trị nó vừa ghi, còn bảng đánh giá chưa thấy mẫu nào ở Mát.

**Tại $t=2$.** $Q_2$; $a^*=\mathrm{ch}$ theo $Q_2(\mathrm N,\cdot)=(0;0)$; $y=2+\tfrac12Q_1(\mathrm N,\mathrm{ch})=\tfrac{17}8$; $Q_2(\mathrm M,\mathrm{nh})=\tfrac14\cdot\tfrac{17}8=\tfrac{17}{32}$.

**Tại $t=3$.** $Q_2$; $\mathrm Q$ kết thúc, $y=-10$; $Q_2(\mathrm N,\mathrm{nh})=-\tfrac52$.
:::

::: exercise Bài tập 09.5 (Hàm điểm softmax và Gaussian)
(a) Tại $\theta=(0;-\ln3)$, tính $\psi(\mathrm N,\mathrm{ch})$ và $\psi(\mathrm N,\mathrm{nh})$, và kiểm $\sum_a\pi_\theta(a\mid\mathrm N)\psi(\mathrm N,a)=0$. (b) Với chính sách Gaussian, $x(s)=(1;2)$, $\theta=(0;0)$, $\sigma^2=1$, tính $\psi$ tại $a=-\tfrac12$ và so hướng với $\psi$ tại $a=1{,}5$.
:::

::: hint
Ở Nóng, $\pi_\theta(\cdot\mid\mathrm N)=(\tfrac9{10};\tfrac1{10})$ và đặc trưng là $(2;0)$, $(0;2)$.
:::

::: solution
**Câu (a).** Ở Nóng, $p_{\mathrm N}=\Lambda(-2\ln3)=\tfrac1{10}$, đặc trưng trung bình $\tfrac9{10}(2;0)+\tfrac1{10}(0;2)=(\tfrac95;\tfrac15)$, nên $\psi(\mathrm N,\mathrm{ch})=(\tfrac15;-\tfrac15)$ và $\psi(\mathrm N,\mathrm{nh})=(-\tfrac95;\tfrac95)$. Kiểm: $\tfrac9{10}\cdot\tfrac15-\tfrac1{10}\cdot\tfrac95=\tfrac9{50}-\tfrac9{50}=0$.

**Câu (b).** $\mu=0$, $\psi=-\tfrac12(1;2)=(-\tfrac12;-1)$, ngược hướng với $(1{,}5;3)$: bước theo $\psi$ dời trung bình về phía hành động đã lấy mẫu, ở đây về phía âm.
:::

::: exercise Bài tập 09.6 (Sai phân trung tâm)
Tại $\theta=0$ trên xe đua, với $\epsilon=0{,}1$, tính sai phân trung tâm $\dfrac{J(\theta+\epsilon e_k)-J(\theta-\epsilon e_k)}{2\epsilon}$ cho $k=\mathrm{ch}$ và $k=\mathrm{nh}$, dùng hệ Bellman của Ví dụ 09.9 cho mỗi giá trị $J$. So với sai phân một phía $(1{,}4023;-1{,}4523)$ và gradient đúng $\tfrac{414}{289}\approx1{,}4325$.
:::

::: hint
$J$ chỉ phụ thuộc $\Delta$; hai sai phân cần $J$ tại $\Delta=\pm0{,}1$, với $p_{\mathrm M}=\Lambda(\Delta)$, $p_{\mathrm N}=\Lambda(2\Delta)$.
:::

::: solution
$J(\Delta=-0{,}1)\approx1{,}5520$ và $J(\Delta=0{,}1)\approx1{,}2665$. Sai phân trung tâm cho $\tfrac{1{,}5520-1{,}2665}{0{,}2}\approx1{,}4273$ theo $\theta_{\mathrm{ch}}$ và $-1{,}4273$ theo $\theta_{\mathrm{nh}}$. Sai số so với gradient đúng là $0{,}005$, so với $0{,}030$ và $0{,}020$ của sai phân một phía: sai phân trung tâm triệt tiêu hạng bậc hai của khai triển Taylor, nên sai số của nó là bậc $\epsilon^2$ thay cho bậc $\epsilon$. Nó cần $2d$ giá trị $J$ thay cho $d+1$.
:::

::: exercise Bài tập 09.7 (Học độ lệch chuẩn Gaussian)
Chính sách Gaussian với trung bình $\mu_\theta(s)=\theta^\top x(s)$ và độ lệch chuẩn $\sigma=e^\omega$, $\omega$ là một tham số học được. (a) Chứng minh $\dfrac{\partial\log\pi}{\partial\omega}=\dfrac{(a-\mu_\theta(s))^2}{\sigma^2}-1$. (b) Chứng minh kỳ vọng của đại lượng này theo $A\sim\pi_\theta(\cdot\mid s)$ bằng $0$, và nêu một bước theo nó làm $\sigma$ tăng khi nào.
:::

::: hint
$\log\pi=-\tfrac12(a-\mu)^2e^{-2\omega}-\omega-\tfrac12\log(2\pi)$.
:::

::: solution
**Câu (a).** Đạo hàm theo $\omega$: $-\tfrac12(a-\mu)^2\cdot(-2)e^{-2\omega}-1=\dfrac{(a-\mu)^2}{\sigma^2}-1$.

**Câu (b).** $\mathbb E[(A-\mu)^2]=\sigma^2$, nên kỳ vọng bằng $\tfrac{\sigma^2}{\sigma^2}-1=0$, đúng Mệnh đề 09.16. Một bước theo đại lượng này tăng $\omega$, tức tăng $\sigma$, khi $\lvert a-\mu\rvert>\sigma$, và thu hẹp phân phối khi $\lvert a-\mu\rvert<\sigma$.
:::

::: exercise Bài tập 09.8 (Kiểm định lý gradient chính sách tại một tham số khác)
Tại $\theta=(0;-\ln3)$, với $p_{\mathrm M}=\tfrac14$, $p_{\mathrm N}=\tfrac1{10}$: (a) tính $\nabla J$ bằng đạo hàm nghiệm của hệ Bellman, biết $\tfrac{\partial J}{\partial p_{\mathrm M}}=\tfrac{18848}{18225}$ và $\tfrac{\partial J}{\partial p_{\mathrm N}}=-\tfrac{1264}{729}$; (b) kiểm lại bằng dạng phân bố chiếm dụng, với $\sum_t\gamma^t\Pr(S_t=s)$ bằng $\tfrac{248}{135}$ ở Mát, $\tfrac4{27}$ ở Nóng và $q_\pi=(\tfrac{289}{135};\tfrac{73}{27};\tfrac{46}{27};-10)$; (c) so độ lớn với $\nabla J(0)$ và giải thích.
:::

::: hint
$\tfrac{dp_{\mathrm M}}{d\Delta}=p_{\mathrm M}(1-p_{\mathrm M})$ và $\tfrac{dp_{\mathrm N}}{d\Delta}=2p_{\mathrm N}(1-p_{\mathrm N})$. Ở (b), dùng các hàm điểm ở Mát của mục 3.3 và ở Nóng của Bài tập 09.5.
:::

::: solution
**Câu (a).** $\tfrac{dp_{\mathrm M}}{d\Delta}=\tfrac3{16}$, $\tfrac{dp_{\mathrm N}}{d\Delta}=\tfrac9{50}$; $\tfrac{dJ}{d\Delta}=\tfrac{18848}{18225}\cdot\tfrac3{16}-\tfrac{1264}{729}\cdot\tfrac9{50}\approx0{,}19391-0{,}31210=-\tfrac{718}{6075}\approx-0{,}1182$, nên $\nabla J=(\tfrac{718}{6075};-\tfrac{718}{6075})\approx(0{,}118;-0{,}118)$.

**Câu (b).** Mát: $\tfrac{248}{135}\bigl[\tfrac34\cdot\tfrac{289}{135}(\tfrac14;-\tfrac14)+\tfrac14\cdot\tfrac{73}{27}(-\tfrac34;\tfrac34)\bigr]=\tfrac{248}{135}\cdot\tfrac3{16}\cdot\bigl(\tfrac{289}{135}-\tfrac{365}{135}\bigr)(1;-1)\approx-0{,}19391\,(1;-1)$. Nóng: $\tfrac4{27}\bigl[\tfrac9{10}\cdot\tfrac{46}{27}(\tfrac15;-\tfrac15)+\tfrac1{10}(-10)(-\tfrac95;\tfrac95)\bigr]=\tfrac4{27}\cdot\tfrac9{50}\cdot\bigl(\tfrac{46}{27}+10\bigr)(1;-1)\approx0{,}31210\,(1;-1)$. Tổng $\approx0{,}1182\,(1;-1)$, khớp (a).

**Câu (c).** $0{,}118$ nhỏ hơn $1{,}43$ khoảng mười hai lần: $\Delta=-\ln3\approx-1{,}10$ gần đỉnh $\Delta\approx-1{,}27$ của đường $J$, nơi gradient bằng $0$. Ở Mát, đóng góp đã âm, vì nhanh có $q_\pi$ lớn hơn chậm; ở Nóng, đóng góp vẫn dương.
:::

::: exercise Bài tập 09.9 (REINFORCE trên lượt ngắn)
Lượt ngắn $(\mathrm M,\mathrm{nh},2)$, $(\mathrm N,\mathrm{nh},-10)$ tại $\theta=0$. (a) Tính $G_t$, $\gamma^tG_t$, $\widehat g$ và $\theta$ sau một bước. (b) Tính ước lượng khi bỏ $\gamma^t$. (c) Cập nhật theo từng bước như hộp của Sutton và Barto: $\theta\leftarrow\theta+\alpha\gamma^tG_t\psi_\theta(S_t,A_t)$ sau mỗi bước $t$, với $\psi$ tính tại $\theta$ hiện hành. So $\theta$ cuối với (a).
:::

::: hint
Ở (c), sau bước $t=0$, $\Delta=-\tfrac34$, nên $p_{\mathrm N}=\Lambda(-\tfrac32)\approx0{,}182$ và $\psi(\mathrm N,\mathrm{nh})=2(1-p_{\mathrm N})(-1;1)$.
:::

::: solution
**Câu (a).** $G_1=-10$, $G_0=2+\tfrac12(-10)=-3$; $\gamma^tG_t=(-3;-5)$. $\widehat g=-3(-\tfrac12;\tfrac12)-5(-1;1)=(\tfrac32+5;-\tfrac32-5)=(\tfrac{13}2;-\tfrac{13}2)$, và $\theta=(\tfrac{13}8;-\tfrac{13}8)$.

**Câu (b).** $-3(-\tfrac12;\tfrac12)-10(-1;1)=(\tfrac{23}2;-\tfrac{23}2)$.

**Câu (c).** Sau $t=0$: $\theta=\tfrac14\cdot(-3)(-\tfrac12;\tfrac12)=(\tfrac38;-\tfrac38)$. Ở $t=1$: $\psi(\mathrm N,\mathrm{nh})\approx1{,}635\,(-1;1)$, bước $\tfrac14\cdot(-5)\cdot1{,}635\,(-1;1)\approx(2{,}044;-2{,}044)$, nên $\theta\approx(2{,}419;-2{,}419)$, so với $(1{,}625;-1{,}625)$ ở (a). Hàm điểm ở $t=1$ tính tại $\theta$ đã đổi, nên tổng hai bước không là mẫu của $\nabla J(0)$.
:::

### Mức vận dụng

::: exercise Bài tập 09.10 (Tổng hợp trên xe đua)
Sau Ví dụ 09.11, $\theta=(\tfrac34;-\tfrac34)$. Giả sử lượt kế tiếp lại là lượt 2. (a) Tính $p_{\mathrm M}$, $p_{\mathrm N}$ và ba hàm điểm cần dùng. (b) Tính $\widehat g$. (c) Tính $\theta$ sau bước $\alpha=\tfrac14$, và so $J$ trước và sau bước. (d) So cách REINFORCE dùng phần thưởng của chuyển $(\mathrm M,\mathrm{nh},2,\mathrm N)$ với cách mục tiêu DQN kép dùng nó.
:::

::: hint
(a) Với softmax trên đặc trưng này, $\psi(s,\mathrm{ch})=o(s)\,p_s\,(1;-1)$ và $\psi(s,\mathrm{nh})=o(s)(1-p_s)(-1;1)$. (c) Đỉnh của đường $J$ ở $\Delta\approx-1{,}27$.
:::

::: solution
**Câu (a).** $\Delta=-\tfrac32$: $p_{\mathrm M}=\Lambda(-1{,}5)\approx0{,}1824$, $p_{\mathrm N}=\Lambda(-3)\approx0{,}0474$. $\psi(\mathrm M,\mathrm{ch})\approx(0{,}1824;-0{,}1824)$, $\psi(\mathrm M,\mathrm{nh})\approx(-0{,}8176;0{,}8176)$, $\psi(\mathrm N,\mathrm{nh})\approx(-1{,}9051;1{,}9051)$.

**Câu (b).** $\gamma^tG_t=(-\tfrac12;-\tfrac32;-\tfrac52)$ như Ví dụ 09.11. Tọa độ đầu: $-\tfrac12\cdot0{,}1824+\tfrac32\cdot0{,}8176+\tfrac52\cdot1{,}9051\approx-0{,}0912+1{,}2264+4{,}7628=5{,}8980$, nên $\widehat g\approx(5{,}898;-5{,}898)$.

**Câu (c).** $\theta\approx(0{,}75+1{,}4745;-0{,}75-1{,}4745)=(2{,}2245;-2{,}2245)$, $\Delta\approx-4{,}449$. $J$ giảm từ $\approx2{,}2792$ xuống $\approx2{,}0230$: $\theta$ trước bước đã qua đỉnh $\Delta\approx-1{,}27$, và lượt này đẩy tiếp theo cùng chiều. $\widehat g$ không chệch, nhưng một lượt có thể làm $J$ giảm.

**Câu (d).** REINFORCE nhân hàm điểm của $(\mathrm M,\mathrm{nh})$ với $\gamma G_1=-\tfrac32$, gồm phần thưởng $2$ và mọi phần thưởng sau đó của lượt thực tế, không bootstrap, không phép cực đại. Mục tiêu DQN kép của chuyển này là $2+\gamma Q_{\theta^-}(\mathrm N,a^*)$: phần thưởng một bước cộng giá trị ước lượng ở Nóng, với $a^*$ do mạng trực tuyến chọn bằng phép cực đại.
:::

::: exercise Bài tập 09.11 (Cộng một hằng vào phần thưởng)
Bài toán một bước: một trạng thái $s$, hai hành động, $x(s,1)=(1;0)$, $x(s,2)=(0;1)$, chính sách softmax với $\theta=(\ln2;0)$, nên $\pi_\theta(\cdot\mid s)=(\tfrac23;\tfrac13)$; phần thưởng $r(1)=3$, $r(2)=0$; lượt dừng sau một bước, nên $\widehat g=r(A)\,\psi_\theta(s,A)$. (a) Tính $\mathbb E[\widehat g]$. (b) Cộng hằng $c$ vào mọi phần thưởng. Chứng minh $\mathbb E[\widehat g]$ không đổi, và tính tổng phương sai hai tọa độ của $\widehat g$ với $c=0$, $c=1$, $c=-1$. (c) Trên xe đua, cộng một hằng vào mọi phần thưởng có giữ $\nabla J$ không?
:::

::: hint
$\psi_\theta(s,1)=(\tfrac13;-\tfrac13)$, $\psi_\theta(s,2)=(-\tfrac23;\tfrac23)$. Ở (c), xét $J$ của "luôn chậm" và của "luôn nhanh" khi mọi phần thưởng tăng $1$.
:::

::: solution
**Câu (a).** $\mathbb E[\widehat g]=\tfrac23\cdot3\,(\tfrac13;-\tfrac13)+\tfrac13\cdot0=(\tfrac23;-\tfrac23)$.

**Câu (b).** $\mathbb E[(r(A)+c)\psi]=\mathbb E[r(A)\psi]+c\,\mathbb E[\psi]$, và $\mathbb E[\psi]=0$ theo Mệnh đề 09.16. Tọa độ đầu của $\widehat g$ bằng $\tfrac{3+c}3$ với xác suất $\tfrac23$ và $-\tfrac{2c}3$ với xác suất $\tfrac13$; phương sai là $\tfrac{2(3+c)^2+4c^2}{27}-\tfrac49$, và tọa độ sau có cùng phương sai. Tổng phương sai: $\tfrac49$ với $c=0$, $\tfrac{16}9$ với $c=1$, $0$ với $c=-1$; tổng quát $\tfrac{4(c+1)^2}9$.

**Câu (c).** Không. Mỗi bước của lượt nhận thêm $c$, nên $J$ tăng thêm $c\,\mathbb E\bigl[\sum_{t<T}\gamma^t\bigr]$, một lượng phụ thuộc độ dài lượt, tức phụ thuộc $\theta$: với $c=1$, "luôn chậm" không bao giờ kết thúc và $J$ tăng $\sum_t\gamma^t=2$, còn với "luôn nhanh", $\mathbb E[\sum_{t<T}\gamma^t]$ từ Mát là $u$ thỏa $u=1+\tfrac12\bigl(\tfrac12u+\tfrac12\cdot1\bigr)$, nên $J$ chỉ tăng $u=\tfrac53$. Mệnh đề 09.16 cần lượng nhân với $\psi_t$ không phụ thuộc hành động. Trong lượt nhiều bước, phần cộng vào $G_t$ là $c\sum_{k\ge t}\gamma^{k-t}\mathbf 1\{k<T\}$, phụ thuộc độ dài phần còn lại của lượt, tức phụ thuộc $A_t$; ở bài toán một bước, phần cộng vào là hằng $c$.
:::

<!-- note-collapsed -->
## Đọc thêm: Chứng minh, phản ví dụ và ví dụ của giáo trình

### Chứng minh dạng phân bố chiếm dụng

Chứng minh Hệ quả 09.21 đi từ dạng quỹ đạo của Định lý 09.20. Quy ước rằng sau bước $T$, quỹ đạo ở lại trạng thái hấp thụ, nơi $q_\pi=0$; khi đó mọi số hạng với $t\ge T$ bằng $0$, và tổng theo $t$ viết được tới vô hạn.

**Thay lợi tức bằng giá trị hành động.** Với mỗi $t$, $\psi_t$ là hàm của $(S_t,A_t)$. Theo tính chất tháp và Bổ đề 03.2(d), với trạng thái Markov,

$$
\mathbb E[G_t\,\psi_t]=\mathbb E\bigl[\mathbb E[G_t\mid S_t,A_t]\,\psi_t\bigr]=\mathbb E\bigl[q_\pi(S_t,A_t)\,\psi_t\bigr].
$$

**Gom theo trạng thái.** Khai triển kỳ vọng theo phân phối của $(S_t,A_t)$:

$$
\sum_{t\ge0}\gamma^t\,\mathbb E\bigl[q_\pi(S_t,A_t)\,\psi_t\bigr]=\sum_{t\ge0}\gamma^t\sum_s\Pr_\pi(S_t=s)\sum_a\pi_\theta(a\mid s)\,q_\pi(s,a)\,\psi_\theta(s,a).
$$

Với $\mathcal S$, $\mathcal A$ hữu hạn, $\lvert q_\pi\rvert\le\tfrac{R_{\max}}{1-\gamma}$ và $\lVert\psi\rVert\le K_\psi$, chuỗi theo $t$ hội tụ tuyệt đối, nên đổi được thứ tự hai tổng:

$$
\sum_s\Bigl(\sum_{t\ge0}\gamma^t\Pr_\pi(S_t=s)\Bigr)\sum_a\pi_\theta(a\mid s)\,q_\pi(s,a)\,\psi_\theta(s,a)=\frac1{1-\gamma}\sum_s\nu^\pi_\gamma(s)\sum_a\pi_\theta(a\mid s)\,q_\pi(s,a)\,\psi_\theta(s,a).
$$

**Phân bố chiếm dụng là phân phối.** $\sum_s\nu^\pi_\gamma(s)=(1-\gamma)\sum_t\gamma^t\sum_s\Pr(S_t=s)=(1-\gamma)\sum_t\gamma^t=1$, vì ở mỗi bước $t$, $S_t$ nằm ở đúng một trạng thái, kể cả trạng thái hấp thụ. Vế phải là $\tfrac1{1-\gamma}\mathbb E_{S\sim\nu^\pi_\gamma,A\sim\pi_\theta}\bigl[q_\pi(S,A)\psi_\theta(S,A)\bigr]$. $\square$

Sutton và Barto (2018, §13.2) phát biểu dạng $\gamma=1$ với dấu tỉ lệ, trên phân bố đã chuẩn hóa của các lần ghé; dạng chiết khấu ở đây có dấu bằng.

### Khả tích và độ chệch của phép cực đại

Định nghĩa 09.1 cần mỗi $\widehat Q_a$ khả tích. Nếu $\widehat Q_1$ có phân phối Cauchy chuẩn, $\mathbb E[\widehat Q_1]$ không tồn tại, nên cả "không chệch" lẫn $\beta$ đều không xác định. Khi mọi $\widehat Q_a$ khả tích, $\max_a\widehat Q_a$ cũng khả tích, vì $\lvert\max_a\widehat Q_a\rvert\le\sum_a\lvert\widehat Q_a\rvert$; không cần thêm giả thiết nào cho vế trái của $\beta$.

### Nhiều hành động và nhiều bản ước lượng

Với $m$ hành động cùng giá trị đúng $0$ và nhiễu độc lập đều trên $[-1,1]$, $\Pr(\max_a\widehat Q_a\le z)=\bigl(\tfrac{z+1}2\bigr)^m$ trên $[-1,1]$, nên

$$
\mathbb E\bigl[\max_a\widehat Q_a\bigr]=\int_{-1}^1z\,\frac m2\Bigl(\frac{z+1}2\Bigr)^{m-1}dz=\frac{m-1}{m+1}
$$

(van Hasselt và cộng sự 2016, phụ lục): $\tfrac13$ với $m=2$, $\tfrac{17}{19}$ với $m=18$, số hành động của Atari. Như với nhiễu $\pm1$ ở mục 2.1, độ chệch tăng theo số hành động và bị chặn bởi biên độ nhiễu.

Có thể dùng bốn hay tám bản ước lượng thay cho hai. Mệnh đề 09.4 không phụ thuộc số bản: nếu hành động được chọn bằng một nhóm bản và được đánh giá bằng một bản không chệch, độc lập với nhóm chọn, giá trị báo về không chệch lên. Khi lượng mẫu cố định được chia cho nhiều bản, mỗi bản nhận ít mẫu hơn, và nhiễu của mỗi bản lớn hơn.

### Cận dưới cho phép cực đại khi mọi giá trị đúng bằng nhau

::: proposition Mệnh đề 09.26 (Cận dưới của phép cực đại; van Hasselt, Guez và Silver 2016, Định lý 1)
**Giả thiết.** Một trạng thái $s$ có $m\ge2$ hành động, mọi giá trị đúng bằng $V_*$; các ước lượng $Q_t$ đúng trên tổng, $\sum_a(Q_t(s,a)-V_*)=0$, và $\tfrac1m\sum_a(Q_t(s,a)-V_*)^2=\kappa>0$.

**Kết luận.**

$$
\max_aQ_t(s,a)\ge V_*+\sqrt{\frac{\kappa}{m-1}},
$$

và cận này chặt.
:::

Với cùng điều kiện, sai số của ước lượng kép có cận dưới bằng $0$. Mệnh đề là một phát biểu tất định về một cấu hình sai số cho trước. Với $m=2$ và sai số $(e;-e)$, $\kappa=e^2$ và cận là $V_*+e$, đúng cực đại. Cận giảm theo $m$ chỉ vì đây là cận dưới, đạt được ở một cấu hình sai số rất riêng; với nhiễu đều, độ chệch tăng theo $m$ như trên.

::: proof Chứng minh
Đặt $u_a=Q_t(s,a)-V_*$ và $b=\sqrt{\kappa/(m-1)}$; giả sử phản chứng $\max_au_a<b$. Gọi $n$ là số sai số không âm. Nếu $n=m$, các sai số không âm có tổng $0$ nên đều bằng $0$, trái với $\kappa>0$; nếu $n=0$, mọi sai số âm và tổng của chúng âm, trái với $\sum_au_a=0$. Vậy $1\le n\le m-1$.

- Tổng các sai số không âm nhỏ hơn $nb$; vì $\sum_au_a=0$, tổng trị tuyệt đối các sai số âm cũng nhỏ hơn $nb$, nên mỗi sai số âm có trị tuyệt đối nhỏ hơn $nb$.
- Tổng bình phương các sai số không âm nhỏ hơn $nb^2$.
- Tổng bình phương các sai số âm không quá (tổng trị tuyệt đối) nhân (trị tuyệt đối lớn nhất), tức nhỏ hơn $nb\cdot nb=n^2b^2$.

Cộng lại, $m\kappa=\sum_au_a^2<n(n+1)b^2=\dfrac{n(n+1)}{m-1}\kappa\le m\kappa$, vì $n\le m-1$: mâu thuẫn. Cận đạt được khi $m-1$ sai số bằng $b$ và sai số còn lại bằng $-(m-1)b$: tổng bằng $0$, trung bình bình phương bằng $\tfrac{(m-1)b^2+(m-1)^2b^2}m=\kappa$, cực đại bằng $b$. $\square$
:::

### Ví dụ 6.7 của Sutton và Barto

Sutton và Barto (2018, Ví dụ 6.7, tr. 134–135) dựng một MDP hai trạng thái không kết thúc $\mathrm A$, $\mathrm B$. Từ $\mathrm A$, hành động phải kết thúc ngay với phần thưởng $0$; hành động trái sang $\mathrm B$ với phần thưởng $0$. Từ $\mathrm B$ có nhiều hành động, hành động nào cũng kết thúc với phần thưởng theo phân phối chuẩn trung bình $-0{,}1$, phương sai $1$. Lợi tức kỳ vọng của trái là $-0{,}1$, nhỏ hơn lợi tức $0$ của phải. Với $\varepsilon$-tham lam, $\varepsilon=0{,}1$, $\alpha=0{,}1$, $\gamma=1$, Q-learning lúc đầu chọn trái nhiều hơn hẳn phải, và cả về sau vẫn chọn trái nhiều hơn mức tối thiểu $5\%$ do khám phá; Q-learning kép gần như không bị ảnh hưởng (Hình 6.5, trung bình trên $10\,000$ lần chạy). Ở $\mathrm B$, mỗi giá trị hành động ước lượng từ vài mẫu, và cực đại của nhiều ước lượng có nhiễu dương, đúng tình huống $m$ hành động cùng giá trị đúng ở trên.

### Hội tụ của Q-learning kép

Phác thảo chứng minh của van Hasselt (2010, Định lý 1) dựa trên một bổ đề xấp xỉ ngẫu nhiên. Khi $Q_1$ được cập nhật, mục tiêu $R+\gamma Q_2(s',a^*)$ bằng mục tiêu Q-learning $R+\gamma Q_1(s',a^*)$ cộng $\gamma(Q_2-Q_1)(s',a^*)$. Bài báo chứng minh rằng hiệu $Q_2-Q_1$ tiến về $0$ với xác suất $1$, nên $Q_1-q_*$ đi theo phép lặp của Q-learning cộng một số hạng tiến về $0$, và $Q_1\to q_*$; với $Q_2$ cũng vậy.

### Lưới có hai ô gộp đặc trưng

Bài giảng gốc (trang 23–25) dùng một lưới nhỏ. Hàng trên có năm ô, đánh số $1$ đến $5$ từ trái sang phải; hàng dưới có ô kẹt dưới ô $1$ và ô $5$, ô đích dưới ô $3$. Tác tử ở hàng trên chọn Đông, Tây hay Nam; gặp tường thì đứng yên. Đặc trưng phân biệt ô $1$, $3$, $5$, còn hai ô xám $2$ và $4$ có cùng đặc trưng. Từ ô $2$, hướng tốt là Đông; từ ô $4$, hướng tốt là Tây.

Mọi chính sách tất định theo đặc trưng chọn cùng một hướng ở hai ô xám. Chọn Đông thì từ ô $4$ tác tử sang ô $5$ và không bao giờ tới đích; chọn Tây thì đối xứng ở ô $2$; chọn Nam thì đứng yên. Chính sách đi Đông với xác suất $p$ ở hai ô xám cho số bước kỳ vọng tới đích $h_2=\tfrac2p$ từ ô $2$, vì $h_2=2p+(1-p)(2+h_2)$, và $h_4=\tfrac2{1-p}$ từ ô $4$. Trung bình hai ô là $\tfrac1{p(1-p)}$, nhỏ nhất tại $p=\tfrac12$, với $h_2=h_4=4$.

Định lý 04.18(c) và 04.29 cho một chính sách tất định tối ưu trên mọi chính sách được phép phụ thuộc ô; ở đây, "Đông ở ô $2$, Tây ở ô $4$" cho $h_2=h_4=2$. Trên lớp chính sách chỉ phụ thuộc đặc trưng, cực đại có thể là một chính sách ngẫu nhiên, như $p=\tfrac12$ ở đây. Xe đua với đặc trưng mức nóng là cùng hiện tượng: $2{,}29$ của softmax so với $2$ của mọi chính sách tham lam.

Theo lợi tức chiết khấu, gán phần thưởng $-1$ cho mỗi bước tới khi vào đích, kể cả bước vào đích, và $-1$ mỗi bước mãi mãi ở ô kẹt. Với $V_i$ là giá trị của ô $i$, $V_3=-1$, $V_1=-1+\gamma V_2$ và $V_2=-1+\gamma\bigl[pV_3+(1-p)V_1\bigr]$, nên

$$
V_2=-\frac{1+\gamma}{1-(1-p)\gamma^2},\qquad V_4=-\frac{1+\gamma}{1-p\gamma^2}.
$$

$V_2=-(1+\gamma)\big/(1-\gamma^2+p\gamma^2)$ là $-(1+\gamma)$ nhân một hàm lồi dương của $p$, nên lõm theo $p$; $V_4(p)=V_2(1-p)$, nên $V_2+V_4$ lõm và đối xứng qua $p=\tfrac12$, và lớn nhất tại $p=\tfrac12$. Với $\gamma=0{,}9$, $V_2=V_4=-\tfrac{1{,}9}{0{,}595}\approx-3{,}19$, còn chính sách tất định Đông cho $V_4=-\tfrac1{1-\gamma}=-10$.

### Hành lang ngắn đảo hành động

Sutton và Barto (2018, Ví dụ 13.1, tr. 323) dùng một hành lang ba ô trước ô đích, phần thưởng $-1$ mỗi bước, $\gamma=1$, hai hành động phải và trái. Ở ô $1$ và ô $3$, hai hành động có tác dụng thường (trái ở ô $1$ đứng yên); ở ô $2$, chúng bị đảo: phải sang trái, trái sang phải. Đặc trưng $x(s,\text{phải})=(1;0)$, $x(s,\text{trái})=(0;1)$ ở mọi ô, nên mọi chính sách của lớp chọn phải với cùng xác suất $p$ ở cả ba ô.

**Giá trị.** Với $v_i$ là giá trị của ô $i$:

$$
v_1=-1+pv_2+(1-p)v_1,\qquad v_2=-1+pv_1+(1-p)v_3,\qquad v_3=-1+(1-p)v_2 .
$$

Phương trình đầu cho $v_1=v_2-\tfrac1p$; thay $v_1$ và $v_3$ vào phương trình giữa được $p(1-p)v_2=-(3-p)$. Do đó

$$
J(p)=v_1=-\frac{4-2p}{p(1-p)} .
$$

**Cực đại.** $J'(p)=0$ cho $p^2-4p+2=0$, nghiệm trong $(0,1)$ là $p=2-\sqrt2\approx0{,}586$, với $J=-(6+4\sqrt2)\approx-11{,}66$. Hai chính sách ε-tham lam với $\varepsilon=0{,}1$ chọn phải với xác suất $0{,}95$ hay $0{,}05$, cho $J\approx-44{,}2$ và $J\approx-82{,}1$; hai chính sách tất định không bao giờ tới đích.

### Chính sách Gaussian với độ lệch chuẩn học được

Sutton và Barto (2018, tr. 335–336) tham số hóa cả trung bình lẫn độ lệch chuẩn: $\mu_\theta(s)=\theta_\mu^\top x_\mu(s)$ và $\sigma_\theta(s)=\exp\bigl(\theta_\sigma^\top x_\sigma(s)\bigr)$, với hàm mũ giữ $\sigma$ dương. Lấy đạo hàm $\log\pi=-\tfrac{(a-\mu)^2}{2\sigma^2}-\log\sigma-\tfrac12\log(2\pi)$ theo $\theta_\sigma$, với $\nabla_{\theta_\sigma}\log\sigma=x_\sigma(s)$:

$$
\nabla_{\theta_\sigma}\log\pi_\theta(a\mid s)=\Bigl(\frac{(a-\mu_\theta(s))^2}{\sigma_\theta(s)^2}-1\Bigr)x_\sigma(s),
$$

dạng nhiều chiều của Bài tập 09.7. Thành phần theo $\theta_\mu$ giữ dạng của Mệnh đề 09.15(b). Trung bình của thừa số trong ngoặc theo $A\sim\pi_\theta(\cdot\mid s)$ bằng $0$, vì $\mathbb E[(A-\mu)^2]=\sigma^2$. Một bước theo hàm điểm nới rộng phân phối khi hành động lấy mẫu nằm xa trung bình hơn $\sigma$ và thu hẹp khi gần hơn. Dấu của $G_t$ quyết định bước nào được giữ: lợi tức dương giữ chiều của hàm điểm, lợi tức âm đảo chiều. Khi $x_\sigma(s)$ có một tọa độ hằng $1$ và chỉ tọa độ đó khác $0$ trong $\theta_\sigma$, $\sigma$ không phụ thuộc trạng thái; giữ tọa độ đó cố định cho chính sách Gaussian của Định nghĩa 09.12(b).

### Vì sao bỏ $\gamma^t$ cho một hướng khác

Theo chứng minh của Hệ quả 09.21, $\nabla J=\sum_s\bigl(\sum_t\gamma^t\Pr(S_t=s)\bigr)\sum_a\pi\,q_\pi\,\psi$. Bỏ $\gamma^t$ trong $\widehat g$ thay trọng số $\sum_t\gamma^t\Pr(S_t=s)$ bằng số lần ghé kỳ vọng $\sum_t\Pr(S_t=s)$, trong khi $q_\pi$ vẫn chiết khấu. Trên xe đua tại $\theta=0$, số lần ghé kỳ vọng là $6$ ở Mát và $2$ ở Nóng, tổng bằng độ dài lượt trung bình $8$. Hai tổng trong ngoặc của chứng minh, theo hành động, bằng $\tfrac5{34}(1;-1)$ ở Mát và $\tfrac{86}{17}(1;-1)$ ở Nóng, nên trung bình của ước lượng bỏ $\gamma^t$ là

$$
6\cdot\tfrac5{34}+2\cdot\tfrac{86}{17}=\tfrac{15}{17}+\tfrac{172}{17}=11,
$$

đúng $(11;-11)$ của Ví dụ 09.14. Đổi trọng số theo trạng thái có thể đổi cả chiều: tại $\theta=(\tfrac34;-\tfrac34)$, kỳ vọng của ước lượng bỏ $\gamma^t$ là $\approx(8{,}86;-8{,}86)$, ngược chiều $\nabla J\approx(-0{,}094;0{,}094)$. Trên xe đua, trường vector này bằng $0$ tại $\Delta\approx-1{,}71$, nơi $J\approx2{,}254$, thấp hơn cực đại $\approx2{,}291$ tại $\Delta\approx-1{,}27$. Nota và Thomas (2020) chứng minh rằng trường vector này nói chung không nhất thiết là gradient của hàm nào.

### Độ dài lượt và giả thiết (G3)

Trên xe đua, $T$ không bị chặn: dưới $\pi_0$, mỗi lần ở Nóng, lượt kết thúc với xác suất $\tfrac12$, nên $\Pr(T>n)$ giảm theo cấp số nhân nhưng dương với mọi $n$, và độ dài trung bình là $8$. Với chính sách softmax, $p_{\mathrm N}>0$ và Nóng đạt được từ Mát, nên mọi lượt kết thúc với xác suất $1$. Chính sách "luôn chậm" không bao giờ kết thúc, nhưng $J=2$ vẫn hữu hạn vì $\gamma<1$. Các số của Ví dụ 09.10 khớp nhau dù xe đua không thỏa (G3).

## Hướng dẫn đọc thêm và tài liệu tham khảo

**Hướng dẫn đọc thêm.**

- Sutton và Barto (2018) §6.7 trình bày độ chệch của phép cực đại, Ví dụ 6.7 và Q-learning kép; §13.1–13.4 trình bày chính sách tham số hóa, định lý gradient chính sách và REINFORCE; §13.7 trình bày chính sách cho hành động liên tục; §16.5–16.6 tóm tắt DQN và AlphaGo.
- van Hasselt (2010) đưa ra ước lượng kép, Q-learning kép và định lý hội tụ; van Hasselt, Guez và Silver (2016) chuyển ý đó sang DQN, với Định lý 1, các phép đo trên Atari ở Hình 3 và Bảng 1–2.
- Williams (1992) là bài báo gốc của REINFORCE; Sutton và cộng sự (2000, Định lý 1) phát biểu và chứng minh định lý gradient chính sách với xấp xỉ hàm, ở dạng chiết khấu từ trạng thái đầu; Nota và Thomas (2020) phân tích ước lượng bỏ $\gamma^t$.
- Hessel và cộng sự (2018) gộp DQN kép với năm mở rộng khác và đo đóng góp của từng mở rộng bằng phép thử loại bỏ.

**Tài liệu tham khảo.**

- M. Hessel, J. Modayil, H. van Hasselt và cộng sự, "Rainbow: Combining Improvements in Deep Reinforcement Learning", *AAAI*, 2018, tr. 3215–3222.
- V. Mnih, K. Kavukcuoglu, D. Silver và cộng sự, "Human-level control through deep reinforcement learning", *Nature* 518 (2015), tr. 529–533.
- C. Nota, P. S. Thomas, "Is the Policy Gradient a Gradient?", *AAMAS*, 2020.
- R. S. Sutton, A. G. Barto, *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press, 2018: §6.7, §13.1–13.4, §13.7, §16.5–16.6.
- R. S. Sutton, D. McAllester, S. Singh, Y. Mansour, "Policy Gradient Methods for Reinforcement Learning with Function Approximation", *NIPS* 12, 2000, tr. 1057–1063.
- H. van Hasselt, "Double Q-learning", *NIPS* 23, 2010, tr. 2613–2621.
- H. van Hasselt, A. Guez, D. Silver, "Deep Reinforcement Learning with Double Q-learning", *AAAI*, 2016, tr. 2094–2100.
- R. J. Williams, "Simple statistical gradient-following algorithms for connectionist reinforcement learning", *Machine Learning* 8 (1992), tr. 229–256.
- Tạ Việt Cường (2026). *Bài giảng 10: Policy Gradient*, bài giảng gốc, trang 1–40: phạm vi và thứ tự các mục; lưới gộp trạng thái ở trang 23–25.
- Notebook của chương: `thuc-hanh-double-dqn-reinforce-cartpole-lunarlander-flappybird.ipynb` và `thuc-hanh-double-dqn-reinforce-breakout.ipynb`.

**Nguồn theo mục.** Mục 1.4: Sutton và Barto (2018, tr. 444–446). Mục 2.1–2.2: Sutton và Barto (2018, §6.7); van Hasselt (2010). Mục 2.3–2.4 và Tình huống 09.1: van Hasselt, Guez và Silver (2016); Hessel và cộng sự (2018). Mục 2.5: van Hasselt (2010, Định lý 1). Mục 3.1–3.4: Sutton và Barto (2018, §13.1–13.2, §13.7); Sutton và cộng sự (2000, Định lý 1). Mục 4: Williams (1992); Sutton và Barto (2018, §13.3); Nota và Thomas (2020).
