# Bài 07 — Xấp xỉ hàm

Ở Bài 05 và Bài 06, giá trị của một chính sách và giá trị của từng cặp trạng thái–hành động được học từ các lượt và lưu trong một bảng, mỗi trạng thái hay mỗi cặp một ô. Câu hỏi trung tâm: khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào? Câu trả lời dùng xấp xỉ hàm (function approximation) và gồm bốn đối tượng:

- hàm giá trị tuyến tính theo vector đặc trưng (feature vector), với một vector tham số dùng chung cho mọi trạng thái;
- sai số giá trị, đo độ lệch giữa giá trị ước lượng và giá trị thật, cân theo tần suất ghé từng trạng thái trong một lượt;
- một khung cập nhật tham số theo mục tiêu, với bốn mục tiêu: lợi tức (Monte Carlo gradient), mục tiêu sai phân thời gian (temporal difference, TD) (TD(0) bán gradient), mục tiêu Sarsa và mục tiêu Q-learning trên cặp trạng thái–hành động;
- điểm cố định mà TD(0) bán gradient hướng tới, và bộ ba bất ổn (deadly triad): xấp xỉ hàm, bootstrap và học khác chính sách, khi có mặt cùng lúc, có thể làm tham số phân kỳ.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Tính độ thay đổi của hàm giá trị tuyến tính ở mọi trạng thái sau một cập nhật.
2. Tính phân bố ghé $\mu$, sai số giá trị $\overline{\mathrm{VE}}$ và tham số cực tiểu của nó.
3. Chạy tay Monte Carlo gradient và nêu giả thiết hội tụ của nó.
4. Chạy tay TD(0) bán gradient và tính điểm cố định TD từ $\mathbf A$, $\mathbf c$.
5. So sánh nghiệm Monte Carlo và điểm cố định TD theo $\overline{\mathrm{VE}}$ và cận (9.14).
6. Chạy tay Sarsa và Q-learning bán gradient với đặc trưng của cặp.
7. Nhận ra ba yếu tố của bộ ba bất ổn trong một thuật toán cho trước.

<!-- note-topic-id: lec-07-topic-13 -->
## Kiến thức tiên quyết

Số hiệu `0k.j` chỉ ghi chú Bài 0k; `07.j` chỉ ghi chú này.

- **Lượt và lợi tức** (Định nghĩa 01.7, 02.9, Mệnh đề 02.10(a)). Một lượt dừng ở trạng thái kết thúc tại thời điểm $T$. Lợi tức $G_t=\sum_{k=t+1}^{T}\gamma^{k-t-1}R_k$ thỏa $G_t=R_{t+1}+\gamma G_{t+1}$ và $G_T=0$.
- **Giá trị và phương trình Bellman** (Định nghĩa 02.14, 02.15, 03.8, Định lý 03.10, Định nghĩa 04.1). $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ và $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$. Với $\mathcal S$ hữu hạn, ma trận chuyển $P_\pi(s,s')=\sum_a\pi(a\mid s)p(s'\mid s,a)$ giữa các trạng thái không kết thúc và vector phần thưởng kỳ vọng một bước $r_\pi$, $v_\pi$ là nghiệm duy nhất của $v_\pi=r_\pi+\gamma P_\pi v_\pi$ khi $0\le\gamma<1$; vế phải là toán tử Bellman $T_\pi v=r_\pi+\gamma P_\pi v$.
- **Chính sách tối ưu và chính sách tham lam** (Định nghĩa 03.14, 03.16). $v_*(s)=\max_\pi v_\pi(s)$; chính sách tham lam theo một bảng giá trị hành động chọn ở mỗi trạng thái một hành động có giá trị lớn nhất.
- **Monte Carlo và TD(0) dạng bảng** (Định nghĩa 05.3, 05.7, 05.16, Thuật toán 05.9, 05.18, Nhận xét 05.14). Quy tắc cập nhật $V(s)\leftarrow V(s)+\alpha\,[Y-V(s)]$ có mục tiêu $Y$ và bước học $\alpha$. Monte Carlo dùng $Y=G_t$ ở lần ghé đầu tiên của mỗi trạng thái (Thuật toán 05.9) hay ở mọi lần ghé (biến thể ở dòng 2.3 của thuật toán đó), với $\alpha=1/N(s)$ hay bước học hằng. TD(0) dùng mục tiêu TD $R_{t+1}+\gamma V(S_{t+1})$, với $V=0$ ở trạng thái kết thúc; mục tiêu chứa ước lượng hiện tại gọi là mục tiêu bootstrap.
- **Điều kiện Robbins–Monro** (Định lý 05.23). Dãy bước học dương thỏa $\sum_k\alpha_k=\infty$ và $\sum_k\alpha_k^2<\infty$; với $\mathcal S$ hữu hạn, dữ liệu theo $\pi$ và mọi trạng thái được cập nhật vô hạn lần, bảng TD(0) với bước học như vậy hội tụ hầu chắc chắn về $v_\pi$.
- **Điều khiển dạng bảng** (Định nghĩa 06.5, 06.13, 06.20, 06.21, Thuật toán 06.14, 06.22, Định lý 06.18, 06.24). Chính sách ε-tham lam theo $Q$ chọn mỗi hành động với xác suất $\varepsilon/\lvert\mathcal A\rvert$, phần $1-\varepsilon$ còn lại chia đều cho các hành động đạt cực đại của $Q(s,\cdot)$. Sarsa dùng mục tiêu $R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$ và học theo chính sách; Q-learning dùng $R_{t+1}+\gamma\max_aQ(S_{t+1},a)$ và học khác chính sách: dữ liệu do chính sách hành vi $b$ sinh, giá trị được học là của chính sách đích tham lam. Bản dạng bảng của cả hai hội tụ về $q_*$ dưới giả thiết của hai định lý.
- **Đại số tuyến tính.** Với $\Sigma$ đối xứng xác định dương, hàm bậc hai $f(w)=w^\top\Sigma w-2z^\top w$ có gradient $2\Sigma w-2z$ và cực tiểu duy nhất $w=\Sigma^{-1}z$. Ma trận vuông $B$, đối xứng hay không, là xác định dương (positive definite) nếu $u^\top Bu>0$ với mọi $u\ne0$; khi đó $Bu=0$ kéo theo $u=0$, nên $B$ khả nghịch.

**Câu hỏi ôn nhanh.**

1. Với $\gamma=\tfrac12$, tính $G_0,G_1,G_2,G_3$ của lượt $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$, trong đó $\mathrm M$ là Mát, $\mathrm N$ là Nóng, $\mathrm Q$ là trạng thái kết thúc, $\mathrm{nh}$ là nhanh, $\mathrm{ch}$ là chậm, và mỗi mũi tên ghi hành động và phần thưởng.
2. Trên chuyển đầu của lượt đó, tính một bước TD(0) dạng bảng với $V=0$ và $\alpha=\tfrac12$: mục tiêu, sai số TD, giá trị mới của $V(\mathrm M)$.
3. Ma trận $B=\bigl(\begin{smallmatrix}1&-1\\0&1\end{smallmatrix}\bigr)$ không đối xứng. Nó có xác định dương không?

::: solution Lời giải câu hỏi ôn nhanh
1. Tính ngược từ $G_4=0$: $G_3=-10$; $G_2=2+\tfrac12(-10)=-3$; $G_1=1+\tfrac12(-3)=-\tfrac12$; $G_0=2+\tfrac12\bigl(-\tfrac12\bigr)=\tfrac74$.
2. $Y=2+\tfrac12V(\mathrm N)=2$; $\delta=2-V(\mathrm M)=2$; $V(\mathrm M)\leftarrow0+\tfrac12\cdot2=1$.
3. Có. $u^\top Bu=u_1^2-u_1u_2+u_2^2=\bigl(u_1-\tfrac12u_2\bigr)^2+\tfrac34u_2^2$, dương khi $u\ne0$.
:::

## Bảng ký hiệu

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $\mathcal S$; $\mathcal A$ | tập trạng thái không kết thúc; tập hành động | tập hữu hạn trong các kết quả dạng ma trận |
| $S_t$, $A_t$, $R_{t+1}$; $T$ | trạng thái, hành động ở bước $t$, phần thưởng của chuyển $t\to t+1$; thời điểm kết thúc | $\mathcal S$ hay trạng thái kết thúc, $\mathcal A$, $\mathbb R$; số nguyên dương |
| $\gamma$; $G_t$ | hệ số chiết khấu; lợi tức từ bước $t$ | $[0,1)$; $\mathbb R$, $G_T=0$ |
| $\pi$; $b$ | chính sách được đánh giá, hay chính sách đích; chính sách hành vi | chính sách |
| $v_\pi$, $q_\pi$; $v_*$, $q_*$ | giá trị thật của $\pi$; giá trị tối ưu | hàm trên $\mathcal S$; trên cặp $(s,a)$ |
| $x(s)$; $x(s,a)$; $d$ | vector đặc trưng của trạng thái, của cặp; số thành phần | $\mathbb R^d$, bằng $0$ ở trạng thái kết thúc; số nguyên dương |
| $w$; $\hat v(s,w)$, $\hat q(s,a,w)$ | vector tham số; giá trị ước lượng | $\mathbb R^d$; $\mathbb R$ |
| $Y_t$; $\delta_t$ | mục tiêu cập nhật; sai số TD | $\mathbb R$ |
| $\alpha$; $\alpha_k$ | bước học hằng; bước học dùng trong lượt thứ $k$ | số dương |
| $h$; $\eta$; $\mu$ | phân bố trạng thái đầu; số bước trung bình ở mỗi trạng thái trong một lượt; phân bố ghé theo lượt | vector trên $\mathcal S$ |
| $\overline{\mathrm{VE}}(w)$ | sai số giá trị của $\hat v(\cdot,w)$ | $[0,\infty)$ |
| $\Phi$; $D$ | ma trận đặc trưng, hàng thứ $s$ là $x(s)^\top$; $\operatorname{diag}(\mu)$ | $\mathbb R^{\lvert\mathcal S\rvert\times d}$; $\mathbb R^{\lvert\mathcal S\rvert\times\lvert\mathcal S\rvert}$ |
| $P_\pi$; $r_\pi$; $T_\pi$ | ma trận chuyển giữa các trạng thái không kết thúc; phần thưởng kỳ vọng một bước; toán tử Bellman | ma trận; vector; ánh xạ trên $\mathbb R^{\lvert\mathcal S\rvert}$ |
| $\Sigma_\mu$, $z_\mu$; $w_{\mathrm{MC}}$ | $\sum_s\mu(s)x(s)x(s)^\top$, $\sum_s\mu(s)v_\pi(s)x(s)$; tham số cực tiểu sai số giá trị | $\mathbb R^{d\times d}$, $\mathbb R^d$; $\mathbb R^d$ |
| $\mathbf A$, $\mathbf c$; $w_{\mathrm{TD}}$ | ma trận và vector của hệ điểm cố định TD; điểm cố định TD, nghiệm của $\mathbf Aw=\mathbf c$ | $\mathbb R^{d\times d}$, $\mathbb R^d$; $\mathbb R^d$ |
| $\Pi$ | phép chiếu lên $\{\Phi w:w\in\mathbb R^d\}$ theo chuẩn có trọng số $\mu$ | ma trận $\lvert\mathcal S\rvert\times\lvert\mathcal S\rvert$ |

Vector viết theo cột, $(a;b)$; trên xe đua, giá trị viết $(v(\mathrm M);v(\mathrm N))$, tham số điều khiển $w=(w_{\mathrm{ch}};w_{\mathrm{nh}})$, giá trị hành động theo thứ tự $(\hat q(\mathrm M,\mathrm{ch});\hat q(\mathrm M,\mathrm{nh});\hat q(\mathrm N,\mathrm{ch});\hat q(\mathrm N,\mathrm{nh}))$. Tên trạng thái và hành động viết chữ đứng, chữ nghiêng dành cho biến. Sutton và Barto (2018) viết $U_t$, $\mathbf X$, $\mathbf b$ cho $Y_t$, $\Phi$, $\mathbf c$ của chương này.

## 1. Từ bảng tra đến hàm có tham số

Thuật toán 05.18 và 06.22 giữ một ô cho mỗi trạng thái hay mỗi cặp, và Định lý 06.24 đòi mọi cặp được cập nhật vô hạn lần. Mỗi ô chỉ học từ lần ghé của chính nó: một trạng thái chưa ghé lần nào giữ giá trị khởi tạo, dù trạng thái bên cạnh đã được ghé hàng trăm lần. Chúng ta thay bảng bằng một hàm có ít tham số, dùng chung cho mọi trạng thái, để một cập nhật ở trạng thái này đổi cả giá trị ở các trạng thái có mô tả gần nó.

![Sơ đồ hai hàng. Hàng Dự đoán: hàm tuyến tính và sai số giá trị (tính chất), Monte Carlo gradient (thuật toán, mục tiêu lợi tức), TD(0) bán gradient (cải tiến, mục tiêu TD). Hàng Điều khiển: Sarsa bán gradient (thuật toán, theo chính sách), Q-learning bán gradient (cải tiến, khác chính sách). Mũi tên dọc từ TD(0) bán gradient xuống Sarsa bán gradient ghi: mục tiêu trên cặp. Cuối sơ đồ là khối Tổng kết, ứng với Tóm tắt chương.](./img/lec-07/anchor-two-rows-deck.svg)

Hàng trên của hình là bài toán dự đoán, hàng dưới là bài toán điều khiển. Mũi tên từ thuật toán sang cải tiến đổi mục tiêu cập nhật mà giữ nguyên hàm có tham số; mũi tên dọc chuyển mục tiêu TD từ trạng thái sang cặp trạng thái–hành động.

<!-- note-topic-id: lec-07-topic-01 -->
### 1.1 Giới hạn của bảng tra

::: example Ví dụ 07.1 (Lunar Lander rời rạc hóa thành bảng)
**Dữ kiện.** Notebook Lunar Lander của Bài 07 đánh giá chính sách của Tình huống 05.1. Nó chia sáu biến liên tục của tàu thành $3,4,4,4,4,4$ khoảng, được $3\cdot4^5=3\,072$ ô, rồi ghép với số chân đang chạm đất ($0$, $1$ hoặc $2$), được $9\,216$ ô; giá trị ở mỗi ô là trung bình lợi tức trong ô đó. Trong $2\,000$ lượt huấn luyện, $42$ lượt bị cắt ở $1\,000$ bước; $1\,958$ lượt kết thúc thật ghé $1\,896$ ô ít nhất một lần (một lần chạy đã nhúng trong notebook, mục 5).

**Ô có ước lượng.** $1\,896/9\,216\approx20{,}6\,\%$; $7\,320$ ô còn lại chỉ có giá trị khởi tạo.

**Điều khiển.** Với lưới $3^6\cdot3=2\,187$ ô và bốn hành động, tức $8\,748$ cặp, Sarsa sau $3\,000$ lượt cập nhật $4\,784$ cặp, trung vị $17$ lần mỗi cặp (Tình huống 06.1).
:::

Ví dụ 07.1 cho thấy ba giới hạn của bảng tra (lookup table):

- **bộ nhớ:** $k$ khoảng cho mỗi biến cho $k^n$ ô với $n$ biến, tăng theo hàm mũ của $n$;
- **số lần ghé:** với cùng số lượt, ô càng nhiều thì mỗi ô càng ít mẫu;
- **không khái quát hóa:** cập nhật một ô không đổi giá trị của ô bên cạnh, dù hai trạng thái chỉ khác nhau chút ít về độ cao.

Khái quát hóa (generalization) là việc một mẫu ở trạng thái này đổi ước lượng ở trạng thái khác.

![Hai cách lưu giá trị. Bên trái, bảng tra: mỗi trạng thái một ô, cập nhật một ô không chạm ô khác. Bên phải, hàm có tham số: trạng thái s cho vector đặc trưng x(s), kết hợp với vector tham số w cho giá trị ước lượng; mọi trạng thái dùng chung w.](img/lec-07/tabular-vs-parametric.svg)

Ở bên phải hình, mọi giá trị ước lượng đi qua cùng một vector $w$, nên một cập nhật của $w$ có thể đổi giá trị ở mọi trạng thái, và số tham số có thể nhỏ hơn nhiều số trạng thái.

<!-- note-topic-id: lec-07-topic-02 -->
### 1.2 Xe đua với một tham số và hai bài toán

Ví dụ xuyên suốt của chương là xe đua của Bài 03–06, với một tham số thay cho bảng hai ô.

::: example Ví dụ 07.2 (Xe đua với một tham số; Klein và Abbeel, CS188)
**Môi trường.** Nhắc lại Ví dụ 03.1 và 05.1: trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$, kết thúc); ở mỗi trạng thái người lái chọn chậm ($\mathrm{ch}$) hay nhanh ($\mathrm{nh}$); $\gamma=\tfrac12$. Tác tử thấy trạng thái, hành động và phần thưởng của từng bước, không biết cột cuối:

| $(s,a)$ | Trạng thái kế | $r$ | $p$ (tác tử không biết) |
|---|---|---:|---:|
| (Mát, chậm) | Mát | $1$ | $1$ |
| (Mát, nhanh) | Mát hoặc Nóng | $2$ | $\tfrac12$ mỗi khả năng |
| (Nóng, chậm) | Mát hoặc Nóng | $1$ | $\tfrac12$ mỗi khả năng |
| (Nóng, nhanh) | Quá nhiệt | $-10$ | $1$ |

**Chính sách và hai lượt.** Chính sách chọn đều $\pi_{\mathrm{deu}}$ chọn mỗi hành động với xác suất $\tfrac12$; giá trị của nó là $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$ (Ví dụ 04.1). Hai lượt của Ví dụ 05.1, cả hai bắt đầu ở Mát:

| Lượt | Dãy | Lợi tức $(G_0,G_1,\dots)$ |
|---|---|---|
| lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(\tfrac74,-\tfrac12,-3,-10)$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(-\tfrac12,-3,-10)$ |

**Một tham số.** Mỗi trạng thái được mô tả bằng một số, mức nóng: $x(\mathrm M)=1$, $x(\mathrm N)=2$, $x(\mathrm Q)=0$. Giá trị ước lượng là $\hat v(s,w)=w\,x(s)$ với một số thực $w$, nên $\hat v(\mathrm N,w)=2\,\hat v(\mathrm M,w)$ với mọi $w$.

**Không tham số nào khớp đúng.** $v_{\pi_{\mathrm{deu}}}(\mathrm N)/v_{\pi_{\mathrm{deu}}}(\mathrm M)=-\tfrac{84}{24}=-\tfrac72\ne2$, nên không có $w$ nào cho $\hat v(\cdot,w)=v_{\pi_{\mathrm{deu}}}$. Bảng hai ô của Bài 05 lưu được đúng $v_{\pi_{\mathrm{deu}}}$; giá trị hằng $\hat v\equiv0$, ứng với $w=0$, sai ở cả hai trạng thái.
:::

![Đồ thị chuyển của xe đua với ba nút Mát, Nóng và Quá nhiệt (kết thúc); mỗi cạnh ghi hành động và phần thưởng, xác suất bị che vì tác tử không biết. Dưới nút Mát ghi mức nóng x bằng 1, dưới nút Nóng ghi x bằng 2.](img/lec-07/racing-feature-deck.svg)

Hai số dưới hai nút của hình là toàn bộ mô tả mà hàm $\hat v(s,w)=w\,x(s)$ nhìn thấy. Hai bài toán dưới đây đặt hàm có tham số vào chỗ bảng $V$ của Định nghĩa 05.1 và bảng $Q$ của Định nghĩa 06.1.

::: definition Định nghĩa 07.1 (Bài toán dự đoán với xấp xỉ hàm)
**Giả thiết.** MDP với hàm động lực $p$ không đổi theo thời gian, tác tử không đọc $p$; chính sách $\pi$ cố định; từ mọi trạng thái, lượt kết thúc với xác suất $1$ dưới $\pi$; $0\le\gamma<1$.

**Dữ liệu.** Các lượt sinh bởi $\pi$, và một hàm đặc trưng $x:\mathcal S\to\mathbb R^d$ chọn trước, không đổi khi học, với $x=0$ ở trạng thái kết thúc.

**Bài toán dự đoán với xấp xỉ hàm** đòi một vector tham số $w\in\mathbb R^d$ sao cho hàm giá trị có tham số (parameterized value function) $\hat v(\cdot,w):\mathcal S\to\mathbb R$ gần $v_\pi$ ở những trạng thái mà $\pi$ hay ghé.
:::

::: definition Định nghĩa 07.2 (Bài toán điều khiển với xấp xỉ hàm)
**Giả thiết.** Như Định nghĩa 07.1, trừ chính sách: ở bước $t$, tác tử chọn $A_t$ theo một chính sách do chính nó đặt, có thể đổi giữa các bước.

**Dữ liệu.** Các lượt tương tác, và một hàm đặc trưng của cặp $x:\mathcal S\times\mathcal A\to\mathbb R^d$ chọn trước, với $x(s,a)=0$ khi $s$ kết thúc.

**Bài toán điều khiển với xấp xỉ hàm** đòi một vector $w\in\mathbb R^d$ sao cho chính sách tham lam hay ε-tham lam theo giá trị hành động có tham số $\hat q(\cdot,\cdot,w)$ có giá trị cao; mỗi thuật toán đưa $\hat q$ về gần giá trị hành động của một chính sách cụ thể.
:::

Hai định nghĩa tổng quát hóa Định nghĩa 05.1 và 06.1: bảng $V$ là trường hợp riêng $d=\lvert\mathcal S\rvert$, $\hat v(s,w)=w_s$. Khi $d$ nhỏ hơn nhiều $\lvert\mathcal S\rvert$, có $w$ cho đúng $v_\pi$ chỉ khi $v_\pi$ thuộc tập các hàm $\hat v(\cdot,w)$; trên xe đua điều đó không xảy ra.

<!-- note-topic-id: lec-07-topic-19 -->
### 1.3 Ứng dụng

Các hệ thống dưới đây học hay dùng một tổ hợp tuyến tính của các đặc trưng do người thiết kế chọn:

- **Cờ đam của Samuel.** Chương trình của Samuel (1959) chấm điểm vị trí cờ bằng một tổ hợp tuyến tính của các đặc trưng vị trí, và sau mỗi nước của hai bên chỉnh hệ số về phía giá trị minimax của một lượt tìm kiếm từ vị trí mà chương trình đi tiếp (Sutton và Barto 2018, §16.2, tr. 426–427).
- **Bộ điều khiển bộ nhớ DRAM.** İpek và cộng sự (2008) dùng Sarsa để chọn lệnh cho bộ điều khiển bộ nhớ, với giá trị hành động là hàm tuyến tính trên mã hóa ô xếp (tile coding) gồm $32$ lưới (Sutton và Barto 2018, §16.4, tr. 434).
- **Trò chơi Atari trước mạng Q sâu (Deep Q-Network, DQN).** Hệ thống tốt nhất trên các trò chơi Atari 2600 trước DQN dùng hàm tuyến tính trên các đặc trưng thiết kế bằng hiểu biết về trò chơi (Bellemare và cộng sự 2013; Sutton và Barto 2018, §16.5, tr. 438).

![Bảng năm hàng, ba cột: hệ thống, hàm giá trị, đặc trưng. Cờ đam của Samuel: giá trị tuyến tính học từ thế cờ kế, đặc điểm thế cờ. Bộ điều khiển bộ nhớ DRAM: giá trị hành động tuyến tính học bằng Sarsa, mã hóa ô xếp 32 lưới. Trò chơi Atari trước DQN: giá trị hành động tuyến tính, đặc trưng thiết kế tay. Lunar Lander của bài thực hành: giá trị tuyến tính để dự đoán, Fourier bậc 3 với 156 chiều. Flappy Bird của bài thực hành: giá trị hành động tuyến tính để điều khiển, mã hóa bốn khối với 771 chiều.](img/lec-07/applications-linear-deck.svg)

Hai hàng cuối là hai notebook của bài. Ở mọi hàng, đặc trưng được chọn trước và thuật toán chỉ học hệ số.

**Câu hỏi tự kiểm tra.**

1. Với $\hat v(s,w)=w\,x(s)$, $x(\mathrm M)=1$, $x(\mathrm N)=2$ và một chính sách $\pi$ có $v_\pi=(2;2)$, có $w$ nào cho $\hat v(\cdot,w)=v_\pi$ ở cả hai trạng thái không?
2. Một cập nhật ở Mát tăng $w$ thêm $\tfrac7{16}$. Giá trị ước lượng ở Nóng đổi bao nhiêu? Với bảng hai ô của Bài 05, cùng cập nhật ở Mát đổi giá trị ở Nóng bao nhiêu?
3. Viết bảng hai ô của Bài 05 trên xe đua dưới dạng $\hat v(s,w)=w^\top x(s)$ với $d=2$: $x(\mathrm M)$ và $x(\mathrm N)$ là gì?

::: solution Lời giải câu hỏi tự kiểm tra
1. Không. Mọi $w$ cho $\hat v(\mathrm N,w)=2\,\hat v(\mathrm M,w)$, còn $v_\pi(\mathrm N)=v_\pi(\mathrm M)=2$, nên cần đồng thời $w=2$ và $2w=2$, vô nghiệm. Hàm này khớp đúng $v_\pi$ chỉ khi $v_\pi(\mathrm N)=2\,v_\pi(\mathrm M)$.
2. $\hat v(\mathrm N)$ tăng $2\cdot\tfrac7{16}=\tfrac78$, vì $\hat v(\mathrm N,w)=2w$. Với bảng hai ô, giá trị ở Nóng không đổi: cập nhật chỉ ghi vào ô Mát.
3. $\hat v(s,w)=w_s$ đòi $w^\top x(\mathrm M)=w_1$ và $w^\top x(\mathrm N)=w_2$ với mọi $w$, nên $x(\mathrm M)=(1;0)$ và $x(\mathrm N)=(0;1)$. Số tham số bằng số trạng thái.
:::

Một tham số dùng chung lan mỗi cập nhật sang mọi trạng thái, nhưng không khớp được $v_{\pi_{\mathrm{deu}}}$ ở cả Mát và Nóng; muốn chọn $w$, cần nói sai ở trạng thái nào được trả giá bao nhiêu.

<!-- note-topic-id: lec-07-topic-05 -->
## 2. Dự đoán: sai số giá trị và Monte Carlo gradient

Bài toán dự đoán của Định nghĩa 07.1 cần ba thứ: một dạng hàm cụ thể cho $\hat v$, một thước đo cho chữ "gần" ở định nghĩa đó, và một quy tắc chỉnh $w$ từ các lượt.

<!-- note-topic-id: lec-07-topic-04 -->
### 2.1 Hàm giá trị tuyến tính theo đặc trưng

Trên xe đua, $\hat v(s,w)=w\,x(s)$ nhân một tham số với một số mô tả trạng thái. Khi trạng thái được mô tả bằng $d$ số và có $d$ tham số, phép nhân thành tích vô hướng.

::: definition Định nghĩa 07.3 (Hàm giá trị tuyến tính, vector đặc trưng)
Cho tập trạng thái $\mathcal S$ và số nguyên dương $d$. Một **vector đặc trưng** là giá trị của một hàm $x:\mathcal S\to\mathbb R^d$ chọn trước, $x(s)=(x_1(s);\dots;x_d(s))$, với $x(s)=0$ khi $s$ là trạng thái kết thúc; mỗi thành phần $x_i$ là một đặc trưng. **Hàm giá trị tuyến tính** theo $x$ với vector tham số $w\in\mathbb R^d$ là

$$
\hat v(s,w)=w^\top x(s)=\sum_{i=1}^{d}\underbrace{w_i}_{\text{(1)}}\,\underbrace{x_i(s)}_{\text{(2)}}.
$$

Số hạng (1) là tham số, dùng chung cho mọi trạng thái và được học; số hạng (2) là đặc trưng của $s$, cố định khi học. Hàm tuyến tính theo $w$, không nhất thiết tuyến tính theo trạng thái, và gradient theo $w$ là

$$
\nabla_w\hat v(s,w)=x(s),
$$

không phụ thuộc $w$. Ma trận đặc trưng $\Phi$ có hàng thứ $s$ là $x(s)^\top$, nên vector giá trị ước lượng trên mọi trạng thái là $\Phi w$.
:::

Thế số trên xe đua: $d=1$, $x(\mathrm M)=1$, $x(\mathrm N)=2$, $w=-1$ cho $\hat v(\mathrm M,w)=-1$, $\hat v(\mathrm N,w)=-2$, tức $\Phi w=(1;2)\cdot(-1)=(-1;-2)$.

::: example Ví dụ 07.3 (Ba cách chọn đặc trưng trên xe đua)
**Mức nóng.** $x(\mathrm M)=1$, $x(\mathrm N)=2$, $d=1$: hai trạng thái có giá trị ước lượng tỉ lệ $1:2$.

**Đặc trưng chỉ thị.** $x(\mathrm M)=(1;0)$, $x(\mathrm N)=(0;1)$, $d=2$: $\hat v(\mathrm M,w)=w_1$, $\hat v(\mathrm N,w)=w_2$. Mỗi trạng thái có tham số riêng: bảng $V$ của Bài 05 là trường hợp riêng này.

**Gộp trạng thái.** $x(\mathrm M)=x(\mathrm N)=1$, $d=1$: hai trạng thái luôn có cùng giá trị ước lượng $w$. Gộp trạng thái (state aggregation) là trường hợp riêng của hàm tuyến tính: chia $\mathcal S$ thành nhóm và cho mỗi nhóm một đặc trưng chỉ thị.

Ba cách chọn khác nhau ở $d$ và ở các trạng thái buộc phải có giá trị liên hệ với nhau; cả ba cho $\hat v$ tuyến tính theo $w$.

**Hàm không tuyến tính theo $w$.** $\hat v(s,w)=\max(0;\,w\,x(s))$ với $x$ mức nóng không là hàm giá trị tuyến tính: với $w<0$, $\hat v(s,w)=0$ ở mọi trạng thái và gradient theo $w$ bằng $0$, khác $x(s)$. Muốn viết nó thành $w^\top x'(s)$, $x'$ phải đổi theo $w$, nên $x'$ không là vector đặc trưng chọn trước.

**Trên Lunar Lander.** Notebook Lunar Lander của Bài 07 dùng đặc trưng Fourier bậc $3$ của sáu biến liên tục, giữ các hàm $\cos(\pi\,c^\top s)$ có vector chỉ số $c\in\{0,1,2,3\}^6$ với tối đa hai thành phần khác $0$: $1+6\cdot3+15\cdot9=154$ hàm, cộng hai cờ chân chạm đất, được $d=156$ thay cho $9\,216$ ô.
:::

![Ba cột đặc trưng cạnh nhau trên hai trạng thái Mát và Nóng: mức nóng (1; 2), một tham số; chỉ thị ((1;0); (0;1)), hai tham số; gộp (1; 1), một tham số. Dưới mỗi cột ghi giá trị ước lượng tương ứng.](img/lec-07/feature-columns-deck.svg)

Cột giữa của hình là bảng tra viết dưới dạng hàm tuyến tính; hệ quả sau nói điều đó cho mọi tập trạng thái hữu hạn.

::: corollary Hệ quả 07.4 (Bảng tra là trường hợp riêng của hàm tuyến tính)
**Giả thiết.** $\mathcal S=\{s_1,\dots,s_n\}$ hữu hạn; $x(s_j)=e_j$, vector đơn vị thứ $j$ của $\mathbb R^n$; $d=n$.

**Kết luận.** $\hat v(s_j,w)=w_j$, nên mọi bảng $V$ trên $\mathcal S$ là $\hat v(\cdot,w)$ với $w_j=V(s_j)$: bảng tra là trường hợp riêng $x(s_j)=e_j$ của hàm giá trị tuyến tính. Cập nhật $w\leftarrow w+\alpha\,[Y-\hat v(s_j,w)]\,x(s_j)$ chỉ đổi thành phần $j$, thành $w_j\leftarrow w_j+\alpha\,[Y-w_j]$, đúng quy tắc cập nhật dạng bảng $V(s_j)\leftarrow V(s_j)+\alpha\,[Y-V(s_j)]$ của Định nghĩa 05.7.
:::

::: proof Chứng minh
$w^\top e_j=w_j$. Vector $\alpha\,[Y-w_j]\,e_j$ bằng $0$ ở mọi thành phần trừ thành phần $j$, nơi nó bằng $\alpha\,[Y-w_j]$. $\square$
:::

Với đặc trưng chỉ thị trên xe đua, mọi thuật toán của chương thành thuật toán dạng bảng cùng tên, và các số trùng với Bài 05–06 khi dùng cùng bước học $\alpha=\tfrac12$.

Một cập nhật của $w$ có thể đổi giá trị ước lượng ở mọi trạng thái; mệnh đề sau cho biết đổi bao nhiêu.

::: proposition Mệnh đề 07.5 (Một cập nhật lan theo tích vô hướng đặc trưng)
**Giả thiết.** $\hat v$ tuyến tính theo $x$; $w'=w+\alpha\,e\,x(s)$ với $\alpha>0$, $e\in\mathbb R$ và một trạng thái $s$.

**Kết luận.** Với mọi $s'\in\mathcal S$,

$$
\hat v(s',w')-\hat v(s',w)=\alpha\,e\,x(s)^\top x(s').
$$
:::

::: proof Chứng minh
$\hat v(s',w')-\hat v(s',w)=(w'-w)^\top x(s')=\alpha\,e\,x(s)^\top x(s')$. $\square$
:::

Giá trị ở $s'$ đổi cùng chiều với giá trị ở $s$ khi $x(s)^\top x(s')>0$, ngược chiều khi tích âm, và không đổi khi hai vector đặc trưng trực giao. Đó là khái quát hóa của Mục 1.1, viết bằng công thức.

::: example Ví dụ 07.4 (Mức lan trên xe đua)
**Dữ kiện.** Cập nhật ở Mát với $\alpha\,e=\tfrac7{16}$.

**Mức nóng.** $x(\mathrm M)^\top x(\mathrm M)=1$, $x(\mathrm M)^\top x(\mathrm N)=2$: $\hat v(\mathrm M)$ tăng $\tfrac7{16}$, $\hat v(\mathrm N)$ tăng $\tfrac7{16}\cdot2=\tfrac78$.

**Chỉ thị.** $x(\mathrm M)^\top x(\mathrm N)=(1;0)^\top(0;1)=0$: $\hat v(\mathrm N)$ không đổi, như bảng.

**Gộp.** $x(\mathrm M)^\top x(\mathrm N)=1$: $\hat v(\mathrm N)$ tăng đúng bằng $\hat v(\mathrm M)$, $\tfrac7{16}$.
:::

![Hai khung. Trái, mức nóng: cập nhật ở Mát làm w tăng 7/16; giá trị ước lượng ở Mát tăng 7/16, ở Nóng tăng 7/8. Phải, đặc trưng chỉ thị: giá trị ước lượng ở Nóng không đổi.](img/lec-07/shared-parameter-effect.svg)

Lượng tăng ở Nóng trong hình gấp đôi lượng tăng ở Mát vì $x(\mathrm N)=2x(\mathrm M)$. Mức lan này có ích khi trạng thái có đặc trưng gần nhau có giá trị gần nhau, và có hại khi không: trên xe đua, $v_{\pi_{\mathrm{deu}}}(\mathrm M)>0>v_{\pi_{\mathrm{deu}}}(\mathrm N)$, còn mức nóng buộc hai giá trị ước lượng cùng dấu.

<!-- note-topic-id: lec-07-topic-03 -->
### 2.2 Sai số giá trị

Vì không có $w$ nào cho $\hat v(\cdot,w)=v_\pi$, mọi $w$ sai ở ít nhất một trạng thái. Trạng thái được ghé nhiều bước hơn thì sai số của nó xuất hiện ở nhiều bước hơn, nên sai số được cân theo số lần ghé.

::: definition Định nghĩa 07.6 (Phân bố ghé theo lượt)
**Giả thiết.** Như Định nghĩa 07.1; $\mathcal S$ hữu hạn; $S_0$ có phân bố $h$ trên $\mathcal S$.

Gọi $\eta(s)$ là số bước trung bình mà một lượt ở trạng thái $s$, $\eta(s)=\mathbb E_\pi\bigl[\sum_{t=0}^{T-1}\mathbb 1\{S_t=s\}\bigr]$. Một bước ở $s$ hoặc là bước đầu, hoặc đến từ một bước ở $\bar s$ trước đó, nên

$$
\eta(s)=h(s)+\sum_{\bar s\in\mathcal S}\eta(\bar s)\,P_\pi(\bar s,s),\qquad\text{tức}\quad \eta=h+P_\pi^\top\eta .
$$

**Phân bố ghé theo lượt** (on-policy distribution) là $\mu(s)=\eta(s)/\sum_{s'}\eta(s')$, tỉ lệ dài hạn số bước ở $s$ khi chạy rất nhiều lượt nối tiếp.
:::

Vì từ mọi trạng thái lượt kết thúc với xác suất $1$, độ dài lượt có đuôi hình học (Bổ đề 05.29), nên $I-P_\pi^\top$ khả nghịch và $\eta=(I-P_\pi^\top)^{-1}h$; tổng $\sum_s\eta(s)$ là độ dài trung bình của một lượt (Sutton và Barto 2018, (9.2)–(9.3), tr. 199). Sutton và Barto nhân $\gamma$ vào số hạng thứ hai khi coi chiết khấu là một dạng kết thúc; chương này giữ $\eta$ không chiết khấu vì Monte Carlo gradient và TD(0) bán gradient cập nhật ở mọi bước của lượt với cùng trọng số.

::: example Ví dụ 07.5 (Phân bố ghé trên xe đua)
**Dữ kiện.** $\pi=\pi_{\mathrm{deu}}$; mọi lượt bắt đầu ở Mát, $h=(1;0)$. Từ bảng của Ví dụ 07.2:

- ở Mát, chậm về Mát với xác suất $\tfrac12$, nhanh về Mát hay sang Nóng mỗi khả năng $\tfrac14$: $P_\pi(\mathrm M,\mathrm M)=\tfrac34$, $P_\pi(\mathrm M,\mathrm N)=\tfrac14$;
- ở Nóng, chậm về Mát hay ở Nóng mỗi khả năng $\tfrac14$, nhanh sang Quá nhiệt với xác suất $\tfrac12$: $P_\pi(\mathrm N,\mathrm M)=P_\pi(\mathrm N,\mathrm N)=\tfrac14$.

**Phương trình cho $\eta$.**

$$
\begin{aligned}
\eta(\mathrm M)&=1+\tfrac34\,\eta(\mathrm M)+\tfrac14\,\eta(\mathrm N),\\
\eta(\mathrm N)&=\tfrac14\,\eta(\mathrm M)+\tfrac14\,\eta(\mathrm N).
\end{aligned}
$$

Phương trình thứ hai cho $\eta(\mathrm N)=\tfrac13\eta(\mathrm M)$; thế vào phương trình đầu được $\tfrac16\,\eta(\mathrm M)=1$.

**Kết quả.** $\eta=(6;2)$; một lượt dài trung bình $8$ bước; $\mu=(\tfrac68;\tfrac28)=(\tfrac34;\tfrac14)$.
:::

![Đồ thị xe đua dưới chính sách chọn đều: cạnh Mát về Mát ghi 3/4, Mát sang Nóng 1/4, Nóng về Mát 1/4, Nóng ở Nóng 1/4, Nóng sang Quá nhiệt 1/2. Nút Mát ghi eta bằng 6, mu bằng 3/4; nút Nóng ghi eta bằng 2, mu bằng 1/4.](img/lec-07/visit-distribution-deck.svg)

Các số trên nút của hình là trọng số của sai số giá trị: trong một lượt, số bước ở Mát trung bình gấp ba số bước ở Nóng.

::: definition Định nghĩa 07.7 (Sai số giá trị)
**Giả thiết.** Như Định nghĩa 07.6; $\hat v(\cdot,w)$ là một hàm giá trị có tham số.

**Sai số giá trị** (mean squared value error) của $w$ là

$$
\overline{\mathrm{VE}}(w)=\sum_{s\in\mathcal S}\underbrace{\mu(s)}_{\text{(1)}}\,\underbrace{\bigl[v_\pi(s)-\hat v(s,w)\bigr]^2}_{\text{(2)}} .
$$

Số hạng (1) là tỉ lệ số bước ở $s$; số hạng (2) là bình phương sai số tại $s$. Với $\lVert u\rVert_\mu^2=\sum_s\mu(s)u(s)^2$, $\overline{\mathrm{VE}}(w)=\lVert v_\pi-\Phi w\rVert_\mu^2$ khi $\hat v$ tuyến tính.
:::

Trực quan, $\overline{\mathrm{VE}}$ là bình phương sai số trung bình tại trạng thái của một bước chọn đều trong tất cả các bước của rất nhiều lượt.

Thế số với $w=0$ trên xe đua: $\overline{\mathrm{VE}}(0)=\tfrac34\bigl(\tfrac{24}{17}\bigr)^2+\tfrac14\bigl(\tfrac{84}{17}\bigr)^2=\tfrac{432}{289}+\tfrac{1764}{289}=\tfrac{2196}{289}\approx7{,}60$. Bảng hai ô của Bài 05, khi đúng bằng $v_{\pi_{\mathrm{deu}}}$, có $\overline{\mathrm{VE}}=0$.

::: proposition Mệnh đề 07.8 (Nghiệm cực tiểu của sai số giá trị tuyến tính)
**Giả thiết.** $\hat v(s,w)=w^\top x(s)$; $\Sigma_\mu=\sum_s\mu(s)\,x(s)x(s)^\top$ khả nghịch; $z_\mu=\sum_s\mu(s)\,v_\pi(s)\,x(s)$.

**Kết luận.**

$$
\nabla\overline{\mathrm{VE}}(w)=-2\sum_s\mu(s)\,\bigl[v_\pi(s)-w^\top x(s)\bigr]\,x(s)=2\,(\Sigma_\mu w-z_\mu),
$$

và $\overline{\mathrm{VE}}$ có cực tiểu duy nhất $w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu$, nghiệm của hệ chuẩn $\Sigma_\mu w=z_\mu$.
:::

::: proof Chứng minh
Khai triển bình phương:

$$
\begin{aligned}
\overline{\mathrm{VE}}(w)&=\sum_s\mu(s)\,v_\pi(s)^2-2\sum_s\mu(s)\,v_\pi(s)\,x(s)^\top w+\sum_s\mu(s)\,w^\top x(s)x(s)^\top w\\
&=\sum_s\mu(s)\,v_\pi(s)^2-2\,z_\mu^\top w+w^\top\Sigma_\mu w .
\end{aligned}
$$

$\Sigma_\mu$ đối xứng và $u^\top\Sigma_\mu u=\sum_s\mu(s)\,(x(s)^\top u)^2\ge0$. Nếu $u^\top\Sigma_\mu u=0$ thì $x(s)^\top u=0$ ở mọi $s$ có $\mu(s)>0$, nên $\Sigma_\mu u=0$, và $u=0$ vì $\Sigma_\mu$ khả nghịch; vậy $\Sigma_\mu$ xác định dương. Theo kết quả đại số tuyến tính ở phần tiên quyết, hàm bậc hai trên có gradient $2\Sigma_\mu w-2z_\mu$ và cực tiểu duy nhất $\Sigma_\mu^{-1}z_\mu$; thay $\Sigma_\mu w-z_\mu=-\sum_s\mu(s)[v_\pi(s)-w^\top x(s)]x(s)$ được dạng đầu của gradient. $\square$
:::

Thế số trên xe đua với mức nóng:

$$
\begin{aligned}
\Sigma_\mu&=\tfrac34\cdot1^2+\tfrac14\cdot2^2=\tfrac74,\\
z_\mu&=\tfrac34\cdot\tfrac{24}{17}\cdot1+\tfrac14\cdot\bigl(-\tfrac{84}{17}\bigr)\cdot2=\tfrac{18}{17}-\tfrac{42}{17}=-\tfrac{24}{17},\\
w_{\mathrm{MC}}&=-\tfrac{24}{17}\cdot\tfrac47=-\tfrac{96}{119}\approx-0{,}807 .
\end{aligned}
$$

Giá trị ước lượng là $\Phi w_{\mathrm{MC}}=(-\tfrac{96}{119};-\tfrac{192}{119})\approx(-0{,}807;-1{,}613)$, và $\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{13068}{2023}\approx6{,}46$, nhỏ hơn $\overline{\mathrm{VE}}(0)$; $\nabla\overline{\mathrm{VE}}(w)=\tfrac72w+\tfrac{48}{17}$. Điều kiện $\Sigma_\mu$ khả nghịch nghĩa là các cột của $\Phi$ độc lập tuyến tính trên các trạng thái có $\mu(s)>0$; với $d=1$, đó là $x(s)\ne0$ ở ít nhất một trạng thái được ghé.

**Cực tiểu và trọng số.** Trọng số đều $(\tfrac12;\tfrac12)$ không là phân bố ghé: Mát chiếm $6$ trong $8$ bước trung bình của một lượt. Với trọng số đó, cực tiểu dời sang $w=-\tfrac{144}{85}\approx-1{,}694$, và tại đó $\overline{\mathrm{VE}}=\tfrac{56628}{7225}\approx7{,}84$ theo $\mu$. Sai số lớn nhất $\max_s\lvert v_\pi(s)-\hat v(s,w)\rvert$ không là sai số giá trị: nó không dùng trọng số ghé, nên một trạng thái hiếm gặp có vai trò như một trạng thái gặp nhiều; tại $w_{\mathrm{MC}}$, nó bằng $\tfrac{396}{119}\approx3{,}33$, đạt ở Nóng, nơi $\mu$ nhỏ nhất.

![Đường cong sai số giá trị theo w với mức nóng: một parabol, cắt trục tung tại 7,60 ứng với w bằng 0, đáy tại w bằng âm 96/119 với giá trị 6,46.](img/lec-07/ve-curve-deck.svg)

Đáy parabol trong hình không chạm $0$: $6{,}46$ là sai số nhỏ nhất mà đặc trưng mức nóng cho phép, dù thuật toán nào được dùng để chọn $w$.

<!-- note-topic-id: lec-07-topic-06 -->
### 2.3 Thuật toán Monte Carlo gradient

Mệnh đề 07.8 cho $w_{\mathrm{MC}}$ khi biết $v_\pi$ và $\mu$; tác tử phi mô hình không biết cả hai. Gradient của mệnh đề là tổng theo $\mu$ của $-2\,[v_\pi(s)-w^\top x(s)]\,x(s)$. Một bước của lượt rơi vào $s$ với tần suất $\mu(s)$, nên lấy từng bước $S_t$ của lượt thay cho tổng theo $\mu$; còn $v_\pi(S_t)$ chưa biết được thay bằng lợi tức $G_t$, mà Bài 05 đã dùng làm mục tiêu Monte Carlo.

::: example Ví dụ 07.6 (Một cập nhật Monte Carlo gradient)
**Dữ kiện.** Lượt 1 của Ví dụ 07.2, bước $t=0$: $S_0=\mathrm M$, $x(\mathrm M)=1$, $G_0=\tfrac74$; $w=0$; $\alpha=\tfrac14$.

**Giá trị ước lượng.** $\hat v(\mathrm M,0)=0\cdot1=0$.

**Sai số.** $e=G_0-\hat v(\mathrm M,0)=\tfrac74-0=\tfrac74$.

**Tham số mới.** $w\leftarrow0+\tfrac14\cdot\tfrac74\cdot1=\tfrac7{16}$, nên $\hat v(\mathrm N)$ thành $\tfrac78$ dù bước này ở Mát.
:::

Với đặc trưng chỉ thị, cùng bước chỉ đổi $w_1$ thành $\tfrac14\cdot\tfrac74=\tfrac7{16}$, đúng một cập nhật Monte Carlo bước hằng của Bài 05. Mệnh đề sau nói vì sao thay $v_\pi(S_t)$ bằng $G_t$ là hợp lệ.

::: proposition Mệnh đề 07.9 (Lợi tức là mục tiêu không chệch; cập nhật Monte Carlo là bước gradient ngẫu nhiên)
**Giả thiết.** Như Định nghĩa 07.6; phần thưởng bị chặn, $\lvert R_{t+1}\rvert\le R_{\max}$; $\hat v$ tuyến tính; $w$ cố định, không phụ thuộc lượt đang xét.

**Kết luận.**

(a) Với mọi $t$ và $s$ có $\Pr_\pi(S_t=s,\,t<T)>0$: $\mathbb E_\pi[G_t\mid S_t=s,\,t<T]=v_\pi(s)$.

(b) Tổng các hướng cập nhật của một lượt có kỳ vọng

$$
\mathbb E_\pi\Bigl[\sum_{t=0}^{T-1}\bigl[G_t-w^\top x(S_t)\bigr]\,x(S_t)\Bigr]=\sum_s\eta(s)\,\bigl[v_\pi(s)-w^\top x(s)\bigr]\,x(s)=-\tfrac12\Bigl(\sum_s\eta(s)\Bigr)\,\nabla\overline{\mathrm{VE}}(w).
$$
:::

::: proof Chứng minh
(a) Theo tính Markov, phân phối của phần lượt từ bước $t$ khi biết $S_t=s$ là phân phối của một lượt bắt đầu ở $s$ dưới $\pi$; theo Định nghĩa 02.14 và Mệnh đề 02.10(a), kỳ vọng của $G_t$ là $v_\pi(s)$.

(b) Viết tổng thành $\sum_{t\ge0}\mathbb 1\{t<T\}\,[G_t-w^\top x(S_t)]\,x(S_t)$. Với $R_{\max}$ và $\mathbb E_\pi[T]<\infty$, kỳ vọng đổi chỗ được với tổng. Điều kiện hóa theo $S_t$ và dùng (a):

$$
\begin{aligned}
\mathbb E_\pi\Bigl[\sum_{t\ge0}\mathbb 1\{t<T\}\bigl[G_t-w^\top x(S_t)\bigr]x(S_t)\Bigr]
&=\sum_{t\ge0}\sum_s\Pr_\pi(S_t=s,\,t<T)\,\bigl[v_\pi(s)-w^\top x(s)\bigr]\,x(s)\\
&=\sum_s\eta(s)\,\bigl[v_\pi(s)-w^\top x(s)\bigr]\,x(s),
\end{aligned}
$$

vì $\sum_t\Pr_\pi(S_t=s,\,t<T)=\eta(s)$. Thay $\eta(s)=\mu(s)\sum_{s'}\eta(s')$ và dùng gradient của Mệnh đề 07.8 được đẳng thức cuối. $\square$
:::

Mục tiêu $G_t$ không chứa $w$, nên mỗi số hạng $[G_t-w^\top x(S_t)]\,x(S_t)=-\tfrac12\nabla_w[G_t-\hat v(S_t,w)]^2$ là gradient đầy đủ của một bình phương sai số, và theo (b), trung bình của chúng chỉ theo hướng $-\nabla\overline{\mathrm{VE}}$. Mỗi cập nhật vì vậy là một bước gradient ngẫu nhiên (stochastic gradient descent, SGD) của $\overline{\mathrm{VE}}$. Trên xe đua, $\sum_s\eta(s)=8$, nên kỳ vọng của tổng một lượt là $-4\,\nabla\overline{\mathrm{VE}}(w)$, bằng $-4\cdot\tfrac{48}{17}=-\tfrac{192}{17}$ tại $w=0$: trung bình, lượt đầu kéo $w$ về phía âm, phía của $w_{\mathrm{MC}}$. Phần (b) dùng mọi lần ghé: số lần ghé trung bình của $s$ trong một lượt là $\eta(s)$, tỉ lệ với $\mu(s)$.

::: algorithm Thuật toán 07.10 (Monte Carlo gradient, MC-GRADIENT)
**Đầu vào.** Chính sách $\pi$ cần đánh giá, chạy được trên môi trường; hàm đặc trưng $x$; $0\le\gamma<1$; số lượt $K$; bước học $\alpha_k$ của lượt thứ $k$, hằng hay giảm dần.

**Đầu ra.** Vector tham số $w\in\mathbb R^d$.

`MC-GRADIENT`$(\pi,x,\gamma,K,(\alpha_k))$
1. $w\leftarrow0$.
2. Với $k=1,\dots,K$:
   1. **Sinh lượt:** $(S_0,R_1,S_1,\dots,R_T,S_T)\leftarrow$ `SINH-LƯỢT`$(\pi)$; nếu lượt bị cắt trước khi kết thúc, bỏ lượt.
   2. **Tính lợi tức:** $(G_0,\dots,G_{T-1})\leftarrow$ `TÍNH-LỢI-TỨC`$(R_1,\dots,R_T,\gamma)$.
   3. **Duyệt xuôi:** với $t=0,1,\dots,T-1$: $w\leftarrow$ `CẬP-NHẬT-GRADIENT`$(w,x(S_t),G_t,\alpha_k)$.
3. Trả $w$.

`CẬP-NHẬT-GRADIENT`$(w,x,Y,\alpha)$
1. **Sai số:** $e\leftarrow Y-w^\top x$.
2. **Ghi:** trả $w+\alpha\,e\,x$.

**Chi phí mỗi lượt.** $O(dT)$ phép tính; bộ nhớ $O(d)$ cho $w$ và $O(T)$ cho lượt đang giữ.
:::

`SINH-LƯỢT` và `TÍNH-LỢI-TỨC` là hai hàm con của Thuật toán 05.9. So với biến thể mọi lần ghé của thuật toán đó, chỉ dòng 2.3 đổi: thay vì ghi vào ô $V(S_t)$, `CẬP-NHẬT-GRADIENT` ghi vào vector $w$ dùng chung. Biến thể đó với bước học hằng là trường hợp riêng $x(s)=e_s$ của Thuật toán 07.10 (Hệ quả 07.4).

::: example Ví dụ 07.7 (Chạy tay MC-GRADIENT trên hai lượt)
**Dữ kiện.** Lợi tức $(\tfrac74,-\tfrac12,-3,-10)$ của lượt 1 và $(-\tfrac12,-3,-10)$ của lượt 2; mức nóng $x(\mathrm M)=1$, $x(\mathrm N)=2$; $\alpha=\tfrac14$ hằng; $w=0$.

**Duyệt xuôi.** Mỗi hàng là một lời gọi `CẬP-NHẬT-GRADIENT`; cột $\hat v$ là $w\,x(S_t)$ trước cập nhật, $e=G_t-\hat v$.

| Lượt | $t$ | $S_t$ | $G_t$ | $\hat v(S_t,w)$ | $e$ | $w$ mới $=w+\tfrac14\,e\,x(S_t)$ |
|---|---:|---|---:|---:|---:|---|
| 1 | 0 | $\mathrm M$ | $\tfrac74$ | $0$ | $\tfrac74$ | $0+\tfrac14\cdot\tfrac74\cdot1=\tfrac7{16}$ |
| 1 | 1 | $\mathrm N$ | $-\tfrac12$ | $\tfrac78$ | $-\tfrac{11}8$ | $\tfrac7{16}+\tfrac14\cdot(-\tfrac{11}8)\cdot2=-\tfrac14$ |
| 1 | 2 | $\mathrm M$ | $-3$ | $-\tfrac14$ | $-\tfrac{11}4$ | $-\tfrac14+\tfrac14\cdot(-\tfrac{11}4)\cdot1=-\tfrac{15}{16}$ |
| 1 | 3 | $\mathrm N$ | $-10$ | $-\tfrac{15}8$ | $-\tfrac{65}8$ | $-\tfrac{15}{16}+\tfrac14\cdot(-\tfrac{65}8)\cdot2=-5$ |
| 2 | 0 | $\mathrm M$ | $-\tfrac12$ | $-5$ | $\tfrac92$ | $-5+\tfrac14\cdot\tfrac92\cdot1=-\tfrac{31}8$ |
| 2 | 1 | $\mathrm M$ | $-3$ | $-\tfrac{31}8$ | $\tfrac78$ | $-\tfrac{31}8+\tfrac14\cdot\tfrac78\cdot1=-\tfrac{117}{32}$ |
| 2 | 2 | $\mathrm N$ | $-10$ | $-\tfrac{117}{16}$ | $-\tfrac{43}{16}$ | $-\tfrac{117}{32}+\tfrac14\cdot(-\tfrac{43}{16})\cdot2=-5$ |

**Kết quả.** $w=-5$ sau mỗi lượt, $\hat v=(-5;-10)$, xa $w_{\mathrm{MC}}\approx-0{,}807$.

**Vì sao cả hai lượt kết thúc ở $-5$.** Ở Nóng, $\alpha\,x(\mathrm N)^2=\tfrac14\cdot4=1$, nên theo Mệnh đề 07.5 cập nhật đổi $\hat v(\mathrm N)$ đúng một lượng $e$ và đặt $\hat v(\mathrm N,w)$ bằng mục tiêu $G_t$. Cả hai lượt kết thúc bằng chuyển $\mathrm N\to\mathrm Q$ với $G_t=-10$, nên $w=-10/2=-5$ ở cuối mỗi lượt, bất kể $w$ trước đó. Đây là trùng hợp của $\alpha=\tfrac14$; với $\alpha=\tfrac18$, bước cuối cho $w\leftarrow\tfrac w2-\tfrac52$.
:::

Với bước học hằng $\alpha=\tfrac14$, mỗi cập nhật ở Nóng đặt $\hat v(\mathrm N)$ bằng mục tiêu, nên $w$ đi theo lợi tức của mẫu cuối và không ổn định gần $w_{\mathrm{MC}}$; hội tụ cần bước học giảm dần.

<!-- note-topic-id: lec-07-topic-15 -->
### 2.4 Cài đặt, hội tụ và chi phí

::: remark Nhận xét 07.11 (Cài đặt Monte Carlo gradient)
- **Trạng thái kết thúc:** $x=0$ ở trạng thái kết thúc; Monte Carlo gradient không cập nhật ở đó vì vòng duyệt dừng ở $t=T-1$.
- **Lượt bị cắt ngắn:** lượt dừng ở giới hạn bước trước khi kết thúc không cho $G_t$ đúng; thuật toán bỏ lượt đó, như notebook Lunar Lander bỏ $42$ lượt trong Ví dụ 07.1.
- **Thứ tự tính:** $G_t$ tính ngược từ cuối lượt bằng `TÍNH-LỢI-TỨC`, rồi cập nhật theo thứ tự xuôi; $w$ đổi sau mỗi cập nhật trong lượt.
- **Bước học:** Sutton và Barto (2018, (9.19), tr. 222–223) đề nghị $\alpha=c/\mathbb E\lVert x(S)\rVert^2$ với $c$ nhỏ, để mỗi cập nhật dời giá trị ước lượng ở một trạng thái điển hình khoảng một phần $c$ của sai số $e$, vì theo Mệnh đề 07.5 lượng dời là $\alpha\lVert x(S_t)\rVert^2e$. Trên xe đua, $\mathbb E_\mu\lVert x(S)\rVert^2=\tfrac34\cdot1+\tfrac14\cdot4=\tfrac74$, nên $\alpha=\tfrac14$ ứng với $c=\tfrac7{16}$, lớn so với $c=0{,}01$ của Monte Carlo trong notebook Lunar Lander.
:::

Trong thực hành, các đối tượng của Thuật toán 07.10 là ba hàm Python dưới đây. Một lượt là từ điển `{"states": [S_0, …, S_T], "rewards": [R_1, …, R_T], "terminated": bool}` như Bài 05, với `rewards[t]` là $R_{t+1}$; `x(s)` trả danh sách $d$ số và `x` của trạng thái kết thúc bằng $0$; `alpha` là một số hay một hàm `alpha(k)` của lượt thứ $k$. Notebook Lunar Lander đặt tên khác: `returns` cho `compute_returns`, `mc_linear` cho `mc_gradient`.

```python fold
def compute_returns(rewards, gamma):
    # TÍNH-LỢI-TỨC (Thuật toán 05.9): duyệt ngược, G_T = 0 và G_t = R_{t+1} + γ G_{t+1}
    # rewards[t] là R_{t+1}; trả danh sách [G_0, G_1, ..., G_{T-1}]
    G = [0] * len(rewards)
    g = 0
    for t in range(len(rewards) - 1, -1, -1):
        g = rewards[t] + gamma * g
        G[t] = g
    return G
```

```python fold
def gradient_step(w, x, y, alpha):
    # CẬP-NHẬT-GRADIENT(w, x, Y, α): w ← w + α [Y − wᵀx] x
    # w, x: danh sách d số (x = ∇v̂ = x(s) hay x(s, a)); y: mục tiêu Y_t; trả w mới
    e = y - sum(wi * xi for wi, xi in zip(w, x))        # sai số Y − v̂(s, w)
    return [wi + alpha * e * xi for wi, xi in zip(w, x)]
```

```python fold
def mc_gradient(x, d, episodes, alpha, gamma, first_visit=False):
    # MC-GRADIENT: sau mỗi lượt, một bước gradient ngẫu nhiên cho mỗi lần ghé, mục tiêu Y = G_t
    # x(s): vector đặc trưng (danh sách d số); alpha: số (bước hằng) hay hàm alpha(k) của lượt thứ k
    # first_visit=False: mọi lần ghé (Thuật toán 07.10); True: chỉ lần ghé đầu của mỗi trạng thái
    w = [0] * d                                         # w_0 = 0
    for k, ep in enumerate(episodes, 1):
        if not ep["terminated"]:                        # lượt bị cắt ngắn: không có G_t đúng, bỏ
            continue
        a = alpha(k) if callable(alpha) else alpha
        G = compute_returns(ep["rewards"], gamma)       # TÍNH-LỢI-TỨC, duyệt ngược
        seen = set()
        for t, g in enumerate(G):                       # duyệt xuôi, w đổi sau mỗi cập nhật
            s = ep["states"][t]
            if first_visit and s in seen:
                continue
            seen.add(s)
            w = gradient_step(w, x(s), g, a)            # w ← w + α [G_t − wᵀx(S_t)] x(S_t)
    return w
```

Gọi `mc_gradient` trên hai lượt của Ví dụ 07.7, với mức nóng, $\alpha=\tfrac14$ và các số là `Fraction` của mô-đun `fractions`, trả `[-5]`, và các bước trung gian trùng bảng tay. Với $x(s)=e_s$ và $\alpha=\tfrac12$, hàm trả $(-\tfrac{17}{16};-\tfrac{41}8)$ sau lượt 1 và $(-\tfrac{121}{64};-\tfrac{121}{16})$ sau lượt 2, đúng Monte Carlo mọi lần ghé dạng bảng với bước hằng $\tfrac12$.

Với bước học giảm dần theo lượt, trung bình của các cập nhật theo hướng $-\nabla\overline{\mathrm{VE}}$ (Mệnh đề 07.9), và $\overline{\mathrm{VE}}$ là hàm bậc hai có một cực tiểu.

::: theorem Định lý 07.12 (Hội tụ của Monte Carlo gradient tuyến tính; Sutton và Barto 2018, tr. 202, 205)
**Giả thiết.**
- $\mathcal S$ hữu hạn; $\pi$ cố định; các lượt độc lập, cùng phân bố trạng thái đầu $h$, kết thúc với xác suất $1$;
- phần thưởng và đặc trưng bị chặn;
- $\Sigma_\mu$ khả nghịch;
- bước học $\alpha_k$ hằng trong lượt thứ $k$ và thỏa điều kiện Robbins–Monro $\sum_k\alpha_k=\infty$, $\sum_k\alpha_k^2<\infty$.

**Kết luận.** Dãy tham số $w_k$ sau lượt thứ $k$ của Thuật toán 07.10 hội tụ về $w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu$, cực tiểu toàn cục của $\overline{\mathrm{VE}}$ (Mệnh đề 07.8), với xác suất $1$.
:::

::: proof Ý tưởng chứng minh
Trước hết giữ $w$ cố định trong lượt thứ $k$. Theo Mệnh đề 07.9(b), tổng cập nhật của lượt là $\alpha_k\bigl[(\textstyle\sum_s\eta(s))(z_\mu-\Sigma_\mu w)+\xi_k\bigr]$, với $\xi_k$ có kỳ vọng $0$ khi biết quá khứ và phương sai bị chặn theo $\lVert w\rVert^2$. Phần trung bình $(\sum_s\eta(s))(z_\mu-\Sigma_\mu w)$ bằng $0$ chỉ tại $w_{\mathrm{MC}}$, và vì $\Sigma_\mu$ xác định dương, $\overline{\mathrm{VE}}(w)-\overline{\mathrm{VE}}(w_{\mathrm{MC}})=(w-w_{\mathrm{MC}})^\top\Sigma_\mu(w-w_{\mathrm{MC}})$ giảm theo hướng đó. Điều kiện $\sum_k\alpha_k=\infty$ cho tổng các bước trung bình đủ dài để tới $w_{\mathrm{MC}}$; điều kiện $\sum_k\alpha_k^2<\infty$ cho tổng nhiễu $\sum_k\alpha_k\xi_k$ hội tụ, như ở Định lý 05.23. Trên xe đua, phần trung bình là $8\bigl(-\tfrac{24}{17}-\tfrac74w\bigr)$, bằng $0$ tại $w=-\tfrac{96}{119}$. $\square$
:::

::: remark Nhận xét 07.13 (Thời điểm cập nhật, phương sai và vai trò của mọi lần ghé)
- **Chờ hết lượt:** cập nhật chỉ bắt đầu khi lượt kết thúc; một lượt Lunar Lander của notebook dài trung bình khoảng $270$ bước.
- **Phương sai:** $G_t$ cộng mọi phần thưởng ngẫu nhiên tới cuối lượt, nên nhiễu $\xi_k$ của ý chứng minh lớn khi lượt dài; bước học phải nhỏ, và cần nhiều lượt.
- **Hai loại sai số:** $\overline{\mathrm{VE}}(w_k)=\overline{\mathrm{VE}}(w_{\mathrm{MC}})+(w_k-w_{\mathrm{MC}})^\top\Sigma_\mu(w_k-w_{\mathrm{MC}})$. Số hạng đầu do đặc trưng quyết định, $6{,}46$ trên xe đua với mức nóng, và không giảm khi chạy thêm lượt; số hạng sau là sai số ước lượng, về $0$ theo Định lý 07.12.
- **Lần ghé đầu tiên:** mỗi trạng thái được cập nhật tối đa một lần mỗi lượt, nên trọng số tiệm cận là xác suất ghé $s$ trong một lượt thay cho $\mu$. Trên xe đua, mọi lượt ghé cả Mát lẫn Nóng, trọng số là $(\tfrac12;\tfrac12)$, và $w_k$ tới $-\tfrac{144}{85}$ của Mục 2.2, với $\overline{\mathrm{VE}}\approx7{,}84$.
:::

**Câu hỏi tự kiểm tra.**

1. Mục tiêu $G_t$ không chệch cho $v_\pi(S_t)$. Vì sao, với mức nóng và bước học Robbins–Monro, $\hat v(\mathrm M,w_k)$ của Monte Carlo gradient không tiến về $v_{\pi_{\mathrm{deu}}}(\mathrm M)=\tfrac{24}{17}$, và nó tiến về đâu?
2. Tính $\overline{\mathrm{VE}}(-1)$ với mức nóng, và kiểm bằng đẳng thức hai loại sai số của Nhận xét 07.13.
3. Với $x(\mathrm M)=1$, $x(\mathrm N)=-1$, một cập nhật ở Mát với $\alpha\,e=\tfrac12$ đổi $\hat v(\mathrm N)$ bao nhiêu?

::: solution Lời giải câu hỏi tự kiểm tra
1. Mục tiêu không chệch không làm $\hat v$ không chệch: $\hat v(\cdot,w)$ chỉ đi được trên đường $\hat v(\mathrm N)=2\hat v(\mathrm M)$, không qua $v_{\pi_{\mathrm{deu}}}$, và Định lý 07.12 cho $w_k\to w_{\mathrm{MC}}=-\tfrac{96}{119}$, nên $\hat v(\mathrm M,w_k)=w_k\to-\tfrac{96}{119}$.
2. $\hat v=(-1;-2)$; sai số $\tfrac{24}{17}+1=\tfrac{41}{17}$ ở Mát, $-\tfrac{84}{17}+2=-\tfrac{50}{17}$ ở Nóng; $\overline{\mathrm{VE}}(-1)=\tfrac34\cdot\tfrac{1681}{289}+\tfrac14\cdot\tfrac{2500}{289}=\tfrac{7543}{1156}\approx6{,}525$. Kiểm: $-1-w_{\mathrm{MC}}=-\tfrac{23}{119}$ và $\tfrac{13068}{2023}+\tfrac74\cdot\tfrac{529}{14161}=\tfrac{7543}{1156}$.
3. Theo Mệnh đề 07.5, $\hat v(\mathrm N)$ đổi $\tfrac12\cdot x(\mathrm M)\,x(\mathrm N)=-\tfrac12$: giảm $\tfrac12$ trong khi $\hat v(\mathrm M)$ tăng $\tfrac12$.
:::

Monte Carlo gradient có mục tiêu không chệch và hội tụ về cực tiểu của $\overline{\mathrm{VE}}$, nhưng mỗi lượt chỉ cho cập nhật đầu tiên khi lượt đã kết thúc.

## 3. TD(0) bán gradient và điểm cố định chiếu

Bài 05 thay lợi tức bằng mục tiêu TD để cập nhật ngay sau mỗi chuyển. Với $\hat v(\cdot,w)$, mục tiêu TD chứa $w$, nên cập nhật mới không còn là bước gradient của $\overline{\mathrm{VE}}$, và điểm nó hướng tới phải tìm lại.

<!-- note-topic-id: lec-07-topic-07 -->
### 3.1 Mục tiêu TD và cập nhật bán gradient

::: example Ví dụ 07.8 (Một cập nhật với mục tiêu TD)
**Dữ kiện.** Chuyển đầu $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N$ của lượt 1; mức nóng; $w=0$; $\alpha=\tfrac14$; $\gamma=\tfrac12$.

**Mục tiêu.** $Y_0=R_1+\gamma\,\hat v(\mathrm N,w)=2+\tfrac12\cdot0\cdot2=2$.

**Sai số TD.** $\delta_0=Y_0-\hat v(\mathrm M,w)=2-0=2$.

**Tham số mới.** $w\leftarrow0+\tfrac14\cdot2\cdot1=\tfrac12$.
:::

![Dải lượt 1 gồm bốn chuyển. Dưới mỗi chuyển, một dấu ghi thời điểm TD(0) có mục tiêu: ngay sau chuyển đó. Monte Carlo có mục tiêu cho cả bốn bước chỉ ở cuối dải, khi lượt kết thúc.](img/lec-07/target-times-deck.svg)

Trên dải của hình, TD(0) cập nhật bốn lần trong lượt 1, mỗi lần ngay sau một chuyển; Monte Carlo gradient cập nhật bốn lần dồn ở cuối. Mục tiêu $Y_0$ chứa $\hat v(\mathrm N,w)$, nên đổi khi $w$ đổi; đạo hàm của bình phương sai số theo $w$ vì vậy có thêm một số hạng đến từ mục tiêu.

::: definition Định nghĩa 07.14 (Cập nhật bán gradient)
**Giả thiết.** $\hat v(\cdot,w)$ khả vi theo $w$, $\hat v=0$ ở trạng thái kết thúc; chuyển $(S_t,R_{t+1},S_{t+1})$ quan sát được.

Nhắc lại: mục tiêu TD và sai số TD dạng bảng (Định nghĩa 05.16) là $R_{t+1}+\gamma V(S_{t+1})$ và $Y_t-V(S_t)$. Với $\hat v(\cdot,w)$ thay cho $V$, chúng là

$$
Y_t=R_{t+1}+\gamma\,\hat v(S_{t+1},w),\qquad \delta_t=Y_t-\hat v(S_t,w).
$$

**Cập nhật bán gradient** (semi-gradient update) là

$$
w\leftarrow w+\alpha\,\delta_t\,\nabla_w\hat v(S_t,w)
=w+\alpha\,\bigl[\underbrace{R_{t+1}+\gamma\,\hat v(S_{t+1},w)}_{\text{(1)}}-\hat v(S_t,w)\bigr]\,\underbrace{\nabla_w\hat v(S_t,w)}_{\text{(2)}} .
$$

Số hạng (1) là mục tiêu, giữ như một hằng số khi lấy đạo hàm; số hạng (2) là đạo hàm chỉ qua ước lượng hiện tại $\hat v(S_t,w)$. Với hàm tuyến tính, (2) bằng $x(S_t)$.
:::

Định nghĩa 07.14 tổng quát hóa Định nghĩa 05.16 ở chỗ thay ô $V(S_t)$ bằng $\hat v(S_t,w)$ và cập nhật cả vector $w$ theo $\nabla_w\hat v(S_t,w)$.

Gradient đầy đủ của $\tfrac12\delta_t^2$ theo $w$, khi coi cả mục tiêu là hàm của $w$, là $\delta_t\,[\gamma x(S_{t+1})-x(S_t)]$ với hàm tuyến tính; hướng giảm của nó là $\delta_t\,[x(S_t)-\gamma x(S_{t+1})]$. Cập nhật bán gradient chỉ giữ phần $\delta_t\,x(S_t)$ và bỏ số hạng $-\gamma\,\delta_t\,x(S_{t+1})$ đến từ mục tiêu. Hướng $\delta_t\,x(S_t)$ không là bước gradient của $\overline{\mathrm{VE}}$ hay của $\tfrac12\delta_t^2$ (Sutton và Barto 2018, tr. 202), nên Mệnh đề 07.9 và Định lý 07.12 không áp dụng cho nó.

::: example Ví dụ 07.9 (Hướng bán gradient, hướng gradient đầy đủ)
**Dữ kiện.** Lượt 1, chuyển thứ hai $\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M$, sau $w=\tfrac12$ của Ví dụ 07.8; mức nóng; $\gamma=\tfrac12$.

**Sai số TD.** $\delta_1=1+\tfrac12\cdot\tfrac12\cdot1-\tfrac12\cdot2=\tfrac54-1=\tfrac14$.

**Hướng bán gradient.** $\delta_1\,x(\mathrm N)=\tfrac14\cdot2=\tfrac12$.

**Khác ở đặc trưng.** Với đặc trưng chỉ thị, cùng $\alpha=\tfrac14$ và $w=(\tfrac12;0)$ sau chuyển đầu, $\delta_1=1+\tfrac12\cdot\tfrac12-0=\tfrac54$ và hướng là $\tfrac54\,(0;1)=(0;\tfrac54)$: chỉ thành phần của Nóng đổi, như TD(0) dạng bảng.

**Gradient đầy đủ.** Hướng $\delta_1\,[x(\mathrm N)-\gamma x(\mathrm M)]=\tfrac14\bigl(2-\tfrac12\bigr)=\tfrac38$ không là hướng bán gradient: nó lấy cả đạo hàm qua mục tiêu $Y_1$, nên là $-\nabla_w\tfrac12\delta_1^2$, hướng giảm của bình phương sai số TD, với $\nabla_w\tfrac12\delta_1^2=-\tfrac38$.
:::

![Trục w với điểm xuất phát w bằng 1/2. Mũi tên bán gradient dài 1/2; mũi tên gradient đầy đủ, theo hướng giảm của bình phương sai số TD, dài 3/8.](./img/lec-07/semi-full-gradient-deck.svg)

Hai mũi tên trong hình cùng chiều nhưng khác độ dài: bỏ số hạng $-\gamma\,\delta_1x(\mathrm M)=-\tfrac18$ làm bước bán gradient dài hơn bước gradient đầy đủ.

### 3.2 Thuật toán TD(0) bán gradient và cài đặt

::: algorithm Thuật toán 07.15 (TD(0) bán gradient, TD0-BÁN-GRADIENT)
**Đầu vào.** Như Thuật toán 07.10, thêm số bước tối đa $L$ mỗi lượt.

**Đầu ra.** Vector tham số $w\in\mathbb R^d$.

`TD0-BÁN-GRADIENT`$(\pi,x,\gamma,K,L,(\alpha_k))$
1. $w\leftarrow0$.
2. Với $k=1,\dots,K$:
   1. **Bắt đầu lượt:** quan sát $S_0$; $t\leftarrow0$.
   2. **Tương tác:** chọn $A_t\sim\pi(\cdot\mid S_t)$, quan sát $R_{t+1}$, $S_{t+1}$.
   3. **Mục tiêu:** $Y_t\leftarrow$ `MỤC-TIÊU-TD`$(R_{t+1},S_{t+1},w,\gamma)$.
   4. **Cập nhật:** $w\leftarrow$ `CẬP-NHẬT-GRADIENT`$(w,x(S_t),Y_t,\alpha_k)$.
   5. **Kiểm dừng lượt:** nếu $S_{t+1}$ kết thúc hoặc $t+1=L$, sang lượt mới; ngược lại $t\leftarrow t+1$, quay lại dòng 2.2.
3. Trả $w$.

`MỤC-TIÊU-TD`$(r,s',w,\gamma)$
1. Nếu $s'$ kết thúc, trả $r$.
2. Ngược lại, trả $r+\gamma\,w^\top x(s')$.

**Chi phí mỗi chuyển.** $O(d)$ phép tính; bộ nhớ $O(d)$, không giữ lượt.
:::

So với Thuật toán 07.10, hai chỗ đổi: cập nhật nằm trong vòng lặp bước thay vì sau khi lượt kết thúc, và mục tiêu là `MỤC-TIÊU-TD` thay vì $G_t$; `CẬP-NHẬT-GRADIENT` giữ nguyên. Lượt bị cắt ở $t+1=L$ vẫn dùng được: chuyển cuối có mục tiêu $R_{t+1}+\gamma\,w^\top x(S_{t+1})$, vì $S_{t+1}$ không là trạng thái kết thúc.

::: example Ví dụ 07.10 (Chạy tay TD0-BÁN-GRADIENT trên hai lượt)
**Dữ kiện.** Hai lượt của Ví dụ 07.2; mức nóng; $\alpha=\tfrac14$; $\gamma=\tfrac12$; $w=0$. Cột cuối là $w$ của Monte Carlo gradient sau cùng bước, lấy từ Ví dụ 07.7.

| Lượt | $t$ | Chuyển | $Y_t$ | $\delta_t$ | $w$ mới $=w+\tfrac14\,\delta_t\,x(S_t)$ | $w$ Monte Carlo |
|---|---:|---|---|---:|---|---:|
| 1 | 0 | $\mathrm M\xrightarrow{2}\mathrm N$ | $2+\tfrac12\cdot0=2$ | $2$ | $0+\tfrac14\cdot2\cdot1=\tfrac12$ | $\tfrac7{16}$ |
| 1 | 1 | $\mathrm N\xrightarrow{1}\mathrm M$ | $1+\tfrac12\cdot\tfrac12=\tfrac54$ | $\tfrac14$ | $\tfrac12+\tfrac14\cdot\tfrac14\cdot2=\tfrac58$ | $-\tfrac14$ |
| 1 | 2 | $\mathrm M\xrightarrow{2}\mathrm N$ | $2+\tfrac12\cdot\tfrac54=\tfrac{21}8$ | $2$ | $\tfrac58+\tfrac14\cdot2\cdot1=\tfrac98$ | $-\tfrac{15}{16}$ |
| 1 | 3 | $\mathrm N\xrightarrow{-10}\mathrm Q$ | $-10$ | $-\tfrac{49}4$ | $\tfrac98+\tfrac14\cdot(-\tfrac{49}4)\cdot2=-5$ | $-5$ |
| 2 | 0 | $\mathrm M\xrightarrow{1}\mathrm M$ | $1+\tfrac12\cdot(-5)=-\tfrac32$ | $\tfrac72$ | $-5+\tfrac14\cdot\tfrac72\cdot1=-\tfrac{33}8$ | $-\tfrac{31}8$ |
| 2 | 1 | $\mathrm M\xrightarrow{2}\mathrm N$ | $2+\tfrac12\cdot(-\tfrac{33}4)=-\tfrac{17}8$ | $2$ | $-\tfrac{33}8+\tfrac14\cdot2\cdot1=-\tfrac{29}8$ | $-\tfrac{117}{32}$ |
| 2 | 2 | $\mathrm N\xrightarrow{-10}\mathrm Q$ | $-10$ | $-\tfrac{11}4$ | $-\tfrac{29}8+\tfrac14\cdot(-\tfrac{11}4)\cdot2=-5$ | $-5$ |

Trong cột $Y_t$, số sau $\tfrac12\cdot$ là $\hat v(S_{t+1},w)=w\,x(S_{t+1})$ với $w$ trước cập nhật.

**Kết quả.** Trong lượt 1, TD(0) bán gradient đưa $w$ lên dương ($\tfrac12$, $\tfrac58$, $\tfrac98$), còn Monte Carlo gradient xuống âm từ bước thứ hai. Hai phương pháp đi đường khác nhau trong lượt và cùng kết thúc ở $w=-5$, vì chuyển cuối của mỗi lượt có cùng mục tiêu $-10$ và $\alpha\,x(\mathrm N)^2=1$, như ở Ví dụ 07.7.
:::

::: corollary Hệ quả 07.16 (TD(0) dạng bảng là trường hợp riêng của TD(0) bán gradient)
**Giả thiết.** $\mathcal S$ hữu hạn, $x(s)=e_s$; cùng lượt, cùng bước học.

**Kết luận.** Thuật toán 07.15 cho cùng dãy giá trị như TD(0) của Thuật toán 05.18 với bước học hằng: TD(0) dạng bảng là trường hợp riêng $x(s)=e_s$ của TD(0) bán gradient.
:::

::: proof Chứng minh
Theo Hệ quả 07.4, $w_s=V(s)$, nên $Y_t=R_{t+1}+\gamma\,V(S_{t+1})$ là mục tiêu TD dạng bảng, và cập nhật $w\leftarrow w+\alpha\,\delta_t\,e_{S_t}$ chỉ đổi $V(S_t)$ thành $V(S_t)+\alpha\,\delta_t$. $\square$
:::

Thuật toán 07.15 dùng lại `gradient_step` của Mục 2.4 và thêm hàm mục tiêu. Các hàm dưới đây đọc lượt đã ghi, cùng định dạng như `mc_gradient`; notebook Lunar Lander gọi hàm thứ hai là `td0_linear`. Với lượt bị cắt ngắn, chuyển cuối vẫn bootstrap vì `terminated` là `False`.

```python fold
def td_target(r, x_next, w, gamma, terminal):
    # MỤC-TIÊU-TD(r, s', w, γ): Y_t = R_{t+1} + γ v̂(S_{t+1}, w) = R_{t+1} + γ wᵀx(S_{t+1})
    # khi S_{t+1} là trạng thái kết thúc, Y_t = R_{t+1}; lượt bị cắt ngắn vẫn bootstrap
    if terminal:
        return r
    return r + gamma * sum(wi * xi for wi, xi in zip(w, x_next))
```

```python fold
def td0_semi_gradient(x, d, episodes, alpha, gamma):
    # TD0-BÁN-GRADIENT: cập nhật ngay sau mỗi chuyển, mục tiêu TD giữ như hằng số
    # x(s): vector đặc trưng, x(kết thúc) = 0; alpha: số hay hàm alpha(k) của lượt thứ k
    w = [0] * d                                         # w_0 = 0
    for k, ep in enumerate(episodes, 1):
        a = alpha(k) if callable(alpha) else alpha
        S, R, T = ep["states"], ep["rewards"], len(ep["rewards"])
        for t in range(T):                              # chuyển S_t, R_{t+1}, S_{t+1}
            end = t == T - 1 and ep["terminated"]       # S_{t+1} là trạng thái kết thúc thật
            y = td_target(R[t], x(S[t + 1]), w, gamma, end)   # Y_t đọc w hiện tại
            w = gradient_step(w, x(S[t]), y, a)         # w ← w + α δ_t x(S_t), δ_t = Y_t − wᵀx(S_t)
    return w
```

Trên hai lượt của Ví dụ 07.10 với `Fraction`, `td0_semi_gradient` trả `[-5]` qua đúng các bước của bảng; với $x(s)=e_s$ và $\alpha=\tfrac12$, nó trả $(\tfrac{27}{16};-\tfrac{37}8)$ rồi $(\tfrac{93}{128};-\tfrac{117}{16})$, đúng bảng $V$ của Ví dụ 05.10.

<!-- note-topic-id: lec-07-topic-08 -->
### 3.3 Điểm cố định TD và toán tử Bellman chiếu

Muốn biết $w$ đi về đâu khi chạy nhiều lượt với bước học giảm dần, ta lấy kỳ vọng của hướng cập nhật khi $w$ giữ cố định, như ở Mệnh đề 07.9; kỳ vọng đó là một hàm tuyến tính của $w$, và điểm làm nó bằng $0$ là ứng viên.

::: definition Định nghĩa 07.17 (Phép chiếu có trọng số, ma trận $\mathbf A$, vector $\mathbf c$, điểm cố định TD)
**Giả thiết.** $\mathcal S$ hữu hạn; $\mu$ là phân bố ghé theo lượt của $\pi$, $D=\operatorname{diag}(\mu)$; $\Phi$ có các cột độc lập tuyến tính trên $\{s:\mu(s)>0\}$; $P_\pi$, $r_\pi$ như ở phần tiên quyết.

**Phép chiếu có trọng số** lên $\{\Phi w:w\in\mathbb R^d\}$ là $\Pi v=\Phi\,\arg\min_w\lVert v-\Phi w\rVert_\mu^2=\Phi(\Phi^\top D\Phi)^{-1}\Phi^\top Dv$.

**Ma trận và vector của TD** là

$$
\mathbf A=\Phi^\top D\,(I-\gamma P_\pi)\,\Phi,\qquad \mathbf c=\Phi^\top D\,r_\pi .
$$

**Điểm cố định TD** là nghiệm $w_{\mathrm{TD}}$ của $\mathbf Aw=\mathbf c$, khi $\mathbf A$ khả nghịch.
:::

Phép chiếu dùng đúng nghiệm của Mệnh đề 07.8 với $v$ thay cho $v_\pi$: $\Phi^\top D\Phi=\Sigma_\mu$, nên $\Pi v_\pi=\Phi w_{\mathrm{MC}}$.

::: proposition Mệnh đề 07.18 (Hướng cập nhật trung bình; điểm cố định TD là điểm cố định của $\Pi T_\pi$)
**Giả thiết.** Như Định nghĩa 07.17; $w$ cố định.

**Kết luận.**

(a) Nếu $S_t\sim\mu$, $A_t\sim\pi(\cdot\mid S_t)$ và $(R_{t+1},S_{t+1})$ theo $p$, thì $\mathbb E\bigl[\delta_t\,x(S_t)\bigr]=\mathbf c-\mathbf Aw$.

(b) $\mathbf Aw=\mathbf c$ khi và chỉ khi $\Phi w=\Pi\,T_\pi(\Phi w)$.
:::

::: proof Chứng minh
(a) Khi biết $S_t=s$, kỳ vọng của $\delta_t$ là $r_\pi(s)+\gamma\sum_{s'}P_\pi(s,s')\,w^\top x(s')-w^\top x(s)$, tức thành phần $s$ của $r_\pi+\gamma P_\pi\Phi w-\Phi w$; $\hat v=0$ ở trạng thái kết thúc nên tổng chỉ chạy trên $\mathcal S$. Lấy kỳ vọng theo $\mu$:

$$
\begin{aligned}
\mathbb E\bigl[\delta_t\,x(S_t)\bigr]&=\sum_s\mu(s)\,x(s)\,\bigl[r_\pi+\gamma P_\pi\Phi w-\Phi w\bigr](s)\\
&=\Phi^\top D\,r_\pi-\Phi^\top D\,(I-\gamma P_\pi)\,\Phi w=\mathbf c-\mathbf Aw .
\end{aligned}
$$

(b) $\Phi w=\Pi u$ với $u=T_\pi(\Phi w)$ khi và chỉ khi $w$ là nghiệm của bài toán bình phương tối thiểu có trọng số, tức $\Phi^\top D\,(u-\Phi w)=0$. Thế $u=r_\pi+\gamma P_\pi\Phi w$:

$$
\Phi^\top D\,\bigl(r_\pi+\gamma P_\pi\Phi w-\Phi w\bigr)=\mathbf c-\mathbf Aw=0 .\qquad\square
$$
:::

Theo (a), điểm cố định TD là điểm mà cập nhật bán gradient trung bình bằng $0$; theo (b), đó là $w$ mà một lần áp toán tử Bellman lên $\Phi w$ rồi chiếu về tập các hàm tuyến tính cho lại đúng $\Phi w$. Toán tử $\Pi T_\pi$ gọi là toán tử Bellman chiếu (projected Bellman operator). Monte Carlo gradient hướng tới $\Pi v_\pi$, chiếu của nghiệm đúng; TD(0) bán gradient hướng tới điểm cố định của $\Pi T_\pi$. Hai điểm trùng nhau chỉ khi áp $T_\pi$ lên $\Pi v_\pi$ rồi chiếu cho lại $\Pi v_\pi$; trên xe đua điều đó không xảy ra (Ví dụ 07.11).

::: example Ví dụ 07.11 (Điểm cố định TD trên xe đua)
**Dữ kiện.** Mức nóng, $\Phi=(1;2)$; $\mu=(\tfrac34;\tfrac14)$; $P_\pi=\bigl(\begin{smallmatrix}3/4&1/4\\1/4&1/4\end{smallmatrix}\bigr)$; $r_\pi=(\tfrac32;-\tfrac92)$, với $r_\pi(\mathrm M)=\tfrac12\cdot1+\tfrac12\cdot2$ và $r_\pi(\mathrm N)=\tfrac12\cdot1+\tfrac12\cdot(-10)$; $\gamma=\tfrac12$.

**Ma trận $\mathbf A$.**

$$
\begin{aligned}
(I-\gamma P_\pi)\Phi&=\begin{pmatrix}5/8&-1/8\\-1/8&7/8\end{pmatrix}\begin{pmatrix}1\\2\end{pmatrix}=\begin{pmatrix}3/8\\13/8\end{pmatrix},\\
\mathbf A&=\tfrac34\cdot1\cdot\tfrac38+\tfrac14\cdot2\cdot\tfrac{13}8=\tfrac9{32}+\tfrac{26}{32}=\tfrac{35}{32}.
\end{aligned}
$$

**Vector $\mathbf c$ và điểm cố định.**

$$
\mathbf c=\tfrac34\cdot1\cdot\tfrac32+\tfrac14\cdot2\cdot\bigl(-\tfrac92\bigr)=-\tfrac98,\qquad w_{\mathrm{TD}}=-\tfrac98\cdot\tfrac{32}{35}=-\tfrac{36}{35}\approx-1{,}029 .
$$

**Kiểm phép chiếu.** $\Phi w_{\mathrm{TD}}=(-\tfrac{36}{35};-\tfrac{72}{35})$. Áp $T_\pi$:

$$
T_\pi(\Phi w_{\mathrm{TD}})=r_\pi+\tfrac12P_\pi\Phi w_{\mathrm{TD}}=\begin{pmatrix}3/2\\-9/2\end{pmatrix}+\tfrac12\begin{pmatrix}-9/7\\-27/35\end{pmatrix}=\begin{pmatrix}6/7\\-171/35\end{pmatrix}.
$$

Chiếu lên đường $w\,x$: hệ số $\dfrac{\tfrac34\cdot\tfrac67\cdot1+\tfrac14\cdot\bigl(-\tfrac{171}{35}\bigr)\cdot2}{7/4}=\dfrac{-\tfrac95}{7/4}=-\tfrac{36}{35}$, đúng $w_{\mathrm{TD}}$.

**Gộp trạng thái.** Với $x=(1;1)$, $\mathbf A=\tfrac9{16}$, $\mathbf c=0$, nên $w_{\mathrm{TD}}=0$, trong khi $w_{\mathrm{MC}}=-\tfrac3{17}$.

**Chiếu của nghiệm đúng.** $\Phi w_{\mathrm{MC}}=\Pi v_\pi$ là chiếu của nghiệm đúng nhưng không là điểm cố định của $\Pi T_\pi$: $\mathbf Aw_{\mathrm{MC}}=\tfrac{35}{32}\cdot\bigl(-\tfrac{96}{119}\bigr)=-\tfrac{15}{17}\ne-\tfrac98$.
:::

![Mặt phẳng tọa độ v(M), v(N). Đường thẳng qua gốc theo hướng (1; 2) là tập các hàm w nhân x. Điểm v pi nằm ngoài đường; chiếu của nó lên đường là Pi v pi. Điểm Phi w TD nằm trên đường; T pi Phi w TD nằm ngoài đường, và chiếu của nó rơi lại đúng Phi w TD.](./img/lec-07/projected-bellman.svg)

Trong hình, hai điểm trên đường thẳng gần nhau nhưng không trùng: $\Pi v_\pi$ ứng với $w=-0{,}807$, $\Phi w_{\mathrm{TD}}$ ứng với $w=-1{,}029$.

Hướng trung bình $\mathbf c-\mathbf Aw$ có ma trận Jacobi $-\mathbf A$, nên nó là gradient của một hàm khi và chỉ khi $\mathbf A$ đối xứng. Với $d=1$ như mức nóng, $\mathbf c-\mathbf Aw=-\tfrac98-\tfrac{35}{32}w=-\tfrac{d}{dw}\bigl(\tfrac{35}{64}w^2+\tfrac98w\bigr)$, hàm có cực tiểu tại $w_{\mathrm{TD}}$ chứ không tại $w_{\mathrm{MC}}$. Với đặc trưng chỉ thị, $\mathbf A=D(I-\gamma P_\pi)=\bigl(\begin{smallmatrix}15/32&-3/32\\-1/32&7/32\end{smallmatrix}\bigr)$ không đối xứng, nên hướng trung bình không là gradient của hàm nào.

<!-- note-topic-id: lec-07-topic-09 -->
### 3.4 Hội tụ và cận sai số

Theo Mệnh đề 07.18(a), khi $w$ đổi chậm, TD(0) bán gradient đi theo hướng trung bình $\mathbf c-\mathbf Aw$. Hướng đó kéo $w$ về $w_{\mathrm{TD}}$ khi $(w-w_{\mathrm{TD}})^\top(\mathbf c-\mathbf Aw)=-(w-w_{\mathrm{TD}})^\top\mathbf A\,(w-w_{\mathrm{TD}})<0$ với mọi $w\ne w_{\mathrm{TD}}$, tức khi $\mathbf A$ xác định dương. Dữ liệu theo chính sách bảo đảm điều đó.

::: theorem Định lý 07.19 (Hội tụ của TD(0) bán gradient tuyến tính)
**Giả thiết.**
- $\mathcal S$ hữu hạn; $0\le\gamma<1$; dữ liệu theo chính sách: các lượt độc lập sinh bởi chính $\pi$ được đánh giá, cùng phân bố đầu $h$, kết thúc với xác suất $1$;
- $\hat v(s,w)=w^\top x(s)$, các cột của $\Phi$ độc lập tuyến tính trên $\{s:\mu(s)>0\}$;
- phần thưởng và đặc trưng bị chặn;
- bước học $\alpha_k$ thỏa điều kiện Robbins–Monro.

**Kết luận.**

(a) $\mathbf A=\Phi^\top D(I-\gamma P_\pi)\Phi$ xác định dương, nên $w_{\mathrm{TD}}=\mathbf A^{-1}\mathbf c$ tồn tại duy nhất.

(b) $w_k$ của Thuật toán 07.15 hội tụ về $w_{\mathrm{TD}}$ với xác suất $1$.
:::

Phần (a) được chứng minh ở Mệnh đề 07.31 của phần Đọc thêm. Phần (b) là kết quả trích dẫn: Sutton và Barto (2018, tr. 206–208) và Tsitsiklis và Van Roy (1997) phát biểu nó cho nhiệm vụ tiếp diễn với $\mu$ là phân bố dừng; bài toán theo lượt đưa về đó bằng cách lấy mẫu liên tục, bắt đầu lượt mới từ $h$ mỗi khi lượt kết thúc (Szepesvári 2010, tr. 21, 30–31).

::: proof Ý tưởng chứng minh của (a)
Viết $\mathbf A=\Phi^\top B\Phi$ với $B=D(I-\gamma P_\pi)$. Trên các trạng thái có $\mu(s)>0$, $B$ có đường chéo dương, phần ngoài đường chéo $-\gamma\,\mu(s)P_\pi(s,s')$ không dương, tổng hàng $\mu(s)\bigl(1-\gamma\sum_{s'}P_\pi(s,s')\bigr)\ge(1-\gamma)\mu(s)>0$, và tổng cột $\mathbf 1^\top B=(1-\gamma)\mu^\top+\gamma\,h^\top/\sum_s\eta(s)\ge0$, vì $\eta^\top-\eta^\top P_\pi=h^\top$ theo Định nghĩa 07.6. Vì vậy $B+B^\top$ chéo trội chặt, nên xác định dương, và $u^\top\mathbf Au=\tfrac12(\Phi u)^\top(B+B^\top)(\Phi u)>0$ khi $\Phi u\ne0$ trên $\{\mu>0\}$. Trên xe đua, $B=\bigl(\begin{smallmatrix}15/32&-3/32\\-1/32&7/32\end{smallmatrix}\bigr)$, tổng hàng $(\tfrac38;\tfrac3{16})$, tổng cột $(\tfrac7{16};\tfrac18)$, và $\mathbf A=\tfrac{35}{32}>0$. $\square$
:::

::: example Ví dụ 07.12 (Sai số giá trị của hai nghiệm trên xe đua)
**Monte Carlo.** $\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{13068}{2023}\approx6{,}460$.

**TD.** $\hat v=(-\tfrac{36}{35};-\tfrac{72}{35})$; sai số $\tfrac{24}{17}+\tfrac{36}{35}=\tfrac{1452}{595}$ ở Mát, $-\tfrac{84}{17}+\tfrac{72}{35}=-\tfrac{1716}{595}$ ở Nóng;

$$
\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\tfrac34\Bigl(\tfrac{1452}{595}\Bigr)^2+\tfrac14\Bigl(\tfrac{1716}{595}\Bigr)^2=\tfrac{331056}{50575}\approx6{,}546 .
$$

**Tỉ số.** $\overline{\mathrm{VE}}(w_{\mathrm{TD}})/\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{76}{75}\approx1{,}013$.

**Không là cực tiểu.** $\nabla\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\tfrac72\cdot\bigl(-\tfrac{36}{35}\bigr)+\tfrac{48}{17}=-\tfrac{66}{85}\ne0$.
:::

Trên xe đua, sai số giá trị tại điểm cố định TD lớn hơn cực tiểu khoảng $1{,}3\,\%$, đổi lại cập nhật ngay sau mỗi chuyển và mục tiêu có phương sai nhỏ hơn.

::: remark Nhận xét 07.20 (So sánh Monte Carlo gradient và TD(0) bán gradient; cận sai số (9.14))
| Tiêu chí | Monte Carlo gradient | TD(0) bán gradient |
|---|---|---|
| mục tiêu $Y_t$ | $G_t$ | $R_{t+1}+\gamma\,\hat v(S_{t+1},w)$ |
| độ chệch của mục tiêu | không chệch cho $v_\pi(S_t)$ | chệch khi $\hat v(S_{t+1},w)\ne v_\pi(S_{t+1})$ |
| phương sai của mục tiêu | của cả phần lượt còn lại | của một phần thưởng và một trạng thái kế |
| lúc cập nhật | sau khi lượt kết thúc | ngay sau mỗi chuyển |
| điểm hội tụ trên xe đua | $w_{\mathrm{MC}}=-\tfrac{96}{119}\approx-0{,}807$ | $w_{\mathrm{TD}}=-\tfrac{36}{35}\approx-1{,}029$ |
| $\overline{\mathrm{VE}}$ tại điểm đó | $\approx6{,}460$ | $\approx6{,}546$ |
| bảo đảm | gradient thật, cực tiểu toàn cục của $\overline{\mathrm{VE}}$ | điểm cố định của $\Pi T_\pi$, chỉ với dữ liệu theo chính sách |
| chi phí mỗi bước | $O(d)$, giữ cả lượt | $O(d)$, không giữ lượt |

**Cận sai số.** Ở nhiệm vụ tiếp diễn (Bài 02), không có trạng thái kết thúc, với $\mu$ là phân bố dừng của $\pi$ ($\mu^\top P_\pi=\mu^\top$, tỉ lệ thời gian dài hạn ở mỗi trạng thái), Sutton và Barto (2018, (9.14), tr. 207) phát biểu

$$
\overline{\mathrm{VE}}(w_{\mathrm{TD}})\le\frac1{1-\gamma}\,\min_w\overline{\mathrm{VE}}(w).
$$

Bài toán theo lượt có một cận cùng loại (Bertsekas và Tsitsiklis 1996, theo Sutton và Barto 2018, tr. 208); trên xe đua, một bài toán theo lượt, ta chỉ đo tỉ số $\tfrac{76}{75}$ (Ví dụ 07.12). Với $\gamma$ gần $1$, hệ số $\tfrac1{1-\gamma}$ lớn: $\gamma=0{,}99$ cho $100$.

**Nghiệm theo lô.** Khi đã có một tập chuyển, thuật toán TD bình phương tối thiểu (least-squares TD, LSTD) ước lượng $\mathbf A$ và $\mathbf c$ bằng trung bình mẫu của $x(S_t)[x(S_t)-\gamma x(S_{t+1})]^\top$ và $R_{t+1}x(S_t)$, rồi giải thẳng $\mathbf Aw=\mathbf c$; notebook Lunar Lander có hàm `lstd`.
:::

**Câu hỏi tự kiểm tra.**

1. Trong ý chứng minh Định lý 07.19(a), bước nào dùng giả thiết dữ liệu theo chính sách, và vì sao bước đó cần giả thiết ấy?
2. Với $x(\mathrm M)=1$, $x(\mathrm N)=-1$, tính $\mathbf A$, $\mathbf c$ và $w_{\mathrm{TD}}$.
3. Ở bước $t=1$ của lượt 1 trong Ví dụ 07.10, nếu dùng hướng gradient đầy đủ thay cho hướng bán gradient, $w$ mới là bao nhiêu?

::: solution Lời giải câu hỏi tự kiểm tra
1. Bước tổng cột. Nó dùng $\eta^\top-\eta^\top P_\pi=h^\top$, tức $\mu$ phải là phân bố ghé sinh ra bởi chính $P_\pi$ mà $\mathbf A$ chứa. Nếu các trạng thái được cập nhật theo tần suất của một chính sách khác, tổng cột có thể âm, chéo trội mất, và $\mathbf A$ có thể không xác định dương.
2. $(I-\gamma P_\pi)\Phi=(\tfrac58+\tfrac18;-\tfrac18-\tfrac78)=(\tfrac34;-1)$; $\mathbf A=\tfrac34\cdot1\cdot\tfrac34+\tfrac14\cdot(-1)\cdot(-1)=\tfrac{13}{16}$; $\mathbf c=\tfrac34\cdot\tfrac32+\tfrac14\cdot(-1)\cdot(-\tfrac92)=\tfrac94$; $w_{\mathrm{TD}}=\tfrac94\cdot\tfrac{16}{13}=\tfrac{36}{13}\approx2{,}769$, trong khi $w_{\mathrm{MC}}=\tfrac{39}{17}$; tỉ số hai sai số giá trị là $\tfrac{556}{507}\approx1{,}097$.
3. Hướng gradient đầy đủ là $\tfrac38$ (Ví dụ 07.9), nên $w\leftarrow\tfrac12+\tfrac14\cdot\tfrac38=\tfrac{19}{32}$, thay cho $\tfrac12+\tfrac14\cdot\tfrac12=\tfrac58=\tfrac{20}{32}$ của bán gradient.
:::

TD(0) bán gradient học ngay trong lượt và hội tụ khi dữ liệu theo chính sách, nhưng chỉ dự đoán giá trị của một chính sách cho trước.

## 4. Điều khiển: Sarsa bán gradient

Bài 06 chọn hành động bằng chính sách ε-tham lam theo bảng $Q$, vì chọn theo $V$ cần hàm động lực $p$ để tính giá trị của từng hành động (Ví dụ 06.2). Lý do đó còn nguyên với $\hat v(\cdot,w)$, nên điều khiển cần giá trị hành động có tham số $\hat q(s,a,w)$.

<!-- note-topic-id: lec-07-topic-10 -->
### 4.1 Giá trị hành động có tham số và đặc trưng cặp

::: definition Định nghĩa 07.21 (Đặc trưng cặp, giá trị hành động tuyến tính)
**Giả thiết.** $\mathcal A=\{a_1,\dots,a_m\}$ hữu hạn; $x:\mathcal S\to\mathbb R^d$ là một hàm đặc trưng trạng thái, $x=0$ ở trạng thái kết thúc.

**Đặc trưng cặp** xếp theo khối hành động là $x(s,a)=e_a\otimes x(s)\in\mathbb R^{dm}$, với $e_a$ là vector đơn vị của $\mathbb R^m$ ứng với $a$: khối thứ $a$, gồm $d$ thành phần liền nhau, bằng $x(s)$, các khối khác bằng $0$. **Giá trị hành động tuyến tính** là $\hat q(s,a,w)=w^\top x(s,a)$, với $\nabla_w\hat q(s,a,w)=x(s,a)$; khi $w$ chia thành $m$ khối $w_a\in\mathbb R^d$, $\hat q(s,a,w)=w_a^\top x(s)$.
:::

Định nghĩa 07.21 tổng quát hóa bảng $Q$ của Định nghĩa 06.1 như Định nghĩa 07.3 tổng quát hóa bảng $V$. Chính sách ε-tham lam theo $\hat q$ là chính sách của Định nghĩa 06.5 với $\hat q(s,\cdot,w)$ thay cho $Q(s,\cdot)$.

::: example Ví dụ 07.13 (Đặc trưng cặp trên xe đua và các chính sách tham lam đạt được)
**Dữ kiện.** Mức nóng $x(\mathrm M)=1$, $x(\mathrm N)=2$; hai hành động; $w=(w_{\mathrm{ch}};w_{\mathrm{nh}})$, $d\,m=2$.

**Đặc trưng.** $x(\mathrm M,\mathrm{ch})=(1;0)$, $x(\mathrm M,\mathrm{nh})=(0;1)$, $x(\mathrm N,\mathrm{ch})=(2;0)$, $x(\mathrm N,\mathrm{nh})=(0;2)$. Vậy $\hat q(\mathrm M,a,w)=w_a$ và $\hat q(\mathrm N,a,w)=2w_a$.

**Thế số.** $w=(\tfrac58;-5)$ cho $\hat q=(\tfrac58;-5;\tfrac54;-10)$.

**Lớp chính sách tham lam.** $\hat q(s,\mathrm{nh},w)-\hat q(s,\mathrm{ch},w)=x(s)\,(w_{\mathrm{nh}}-w_{\mathrm{ch}})$, cùng dấu ở Mát và Nóng vì $x(s)>0$. Khi $w_{\mathrm{nh}}\ne w_{\mathrm{ch}}$, chính sách tham lam là $\pi_{\mathrm{ch}}$ (lái chậm ở cả hai trạng thái) hay $\pi_{\mathrm{nh}}$ (lái nhanh ở cả hai); khi $w_{\mathrm{nh}}=w_{\mathrm{ch}}$, hai hành động đồng hạng ở cả hai trạng thái.

**Chính sách tối ưu ngoài lớp tham lam.** Chính sách $\pi_1$, lái nhanh ở Mát và chậm ở Nóng, không là chính sách tham lam theo $\hat q(\cdot,\cdot,w)$ nào: nó cần $w_{\mathrm{nh}}>w_{\mathrm{ch}}$ ở Mát và $w_{\mathrm{nh}}<w_{\mathrm{ch}}$ ở Nóng, mâu thuẫn. Theo Ví dụ 03.10, $\pi_1$ là chính sách tối ưu, $v_{\pi_1}=v_*=(\tfrac72;\tfrac52)$, còn $\pi_{\mathrm{ch}}$ cho $v_{\pi_{\mathrm{ch}}}=(2;2)$.
:::

![Bảng hai nhân hai của giá trị hành động: hàng Mát, Nóng; cột chậm, nhanh. Cột chậm chứa w ch và 2 w ch, cột nhanh chứa w nhanh và 2 w nhanh, mỗi cột tô một màu theo tham số của nó. Ví dụ với w bằng (5/8; âm 5): 5/8, âm 5, 5/4, âm 10.](img/lec-07/pair-features-deck.svg)

Mỗi cột của bảng trong hình chỉ có một tham số, nên thứ tự giữa hai cột ở hàng Nóng luôn giống ở hàng Mát. Giới hạn này thuộc về đặc trưng: với mọi thuật toán học $w$ trên đặc trưng đó, chính sách tham lam chỉ có thể là $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$ hay, khi đồng hạng, chọn đều.

::: corollary Hệ quả 07.22 (Sarsa và Q-learning dạng bảng là trường hợp riêng của bản bán gradient)
**Giả thiết.** $\mathcal S$, $\mathcal A$ hữu hạn; $x(s,a)=e_a\otimes e_s$ với $x(s)=e_s$, tức vector đơn vị của $\mathbb R^{\lvert\mathcal S\rvert\,\lvert\mathcal A\rvert}$ ứng với cặp $(s,a)$.

**Kết luận.** $\hat q(s,a,w)=w_{(s,a)}$; cập nhật bán gradient với mục tiêu Sarsa hay mục tiêu cực đại chỉ đổi thành phần $(S_t,A_t)$, đúng `CẬP-NHẬT-Q` của Thuật toán 06.14 và 06.22 với bước học hằng: bản dạng bảng là trường hợp riêng $x(s)=e_s$.
:::

::: proof Chứng minh
Như Hệ quả 07.4, với cặp $(s,a)$ thay cho trạng thái $s$. $\square$
:::

<!-- note-topic-id: lec-07-topic-16 -->
### 4.2 Thuật toán Sarsa bán gradient

Mục tiêu Sarsa của Định nghĩa 06.13, với $\hat q$ thay cho $Q$, là $Y_t=R_{t+1}+\gamma\,\hat q(S_{t+1},A_{t+1},w)$, trong đó $A_{t+1}$ là hành động chính sách ε-tham lam chọn ở $S_{t+1}$. Cập nhật bán gradient giữ $Y_t$ như hằng số và đi theo $\delta_t\,x(S_t,A_t)$.

::: example Ví dụ 07.14 (Một cập nhật Sarsa bán gradient)
**Dữ kiện.** Lượt 1 của Ví dụ 07.2, bộ năm $(S_0,A_0,R_1,S_1,A_1)=(\mathrm M,\mathrm{nh},2,\mathrm N,\mathrm{ch})$; đặc trưng của Ví dụ 07.13; $w=(0;0)$; $\alpha=\tfrac14$; $\gamma=\tfrac12$.

**Mục tiêu.** $Y_0=2+\tfrac12\,\hat q(\mathrm N,\mathrm{ch},w)=2+\tfrac12\cdot0=2$.

**Sai số TD.** $\delta_0=2-\hat q(\mathrm M,\mathrm{nh},w)=2$.

**Tham số mới.** $w\leftarrow(0;0)+\tfrac14\cdot2\cdot(0;1)=(0;\tfrac12)$: chỉ $w_{\mathrm{nh}}$ đổi, nên $\hat q(\mathrm M,\mathrm{nh})$ thành $\tfrac12$ và $\hat q(\mathrm N,\mathrm{nh})$ thành $1$.
:::

::: algorithm Thuật toán 07.23 (Sarsa bán gradient, SARSA-BÁN-GRADIENT)
**Đầu vào.** Môi trường chạy được, không đọc $p$; hàm đặc trưng cặp $x(\cdot,\cdot)$, bằng $0$ khi trạng thái kết thúc; $0\le\gamma<1$; số lượt $K$; $\varepsilon$ cố định hoặc lịch $\varepsilon_k$ theo lượt; bước học $\alpha_k$; số bước tối đa $L$ mỗi lượt.

**Đầu ra.** Vector tham số $w$.

`SARSA-BÁN-GRADIENT`$(\gamma,K,L)$, với $x$, $\varepsilon$ và $\alpha$ ở Đầu vào
1. $w\leftarrow0$.
2. Với $k=1,\dots,K$:
   1. **Bắt đầu lượt:** quan sát $S_0$; $A_0\leftarrow$ `CHỌN-ε-THAM-LAM`$(\hat q(S_0,\cdot,w),\varepsilon_k)$; $t\leftarrow0$.
   2. **Tương tác:** thực hiện $A_t$, quan sát $R_{t+1}$, $S_{t+1}$.
   3. **Chọn trước:** nếu $S_{t+1}$ không kết thúc, $A_{t+1}\leftarrow$ `CHỌN-ε-THAM-LAM`$(\hat q(S_{t+1},\cdot,w),\varepsilon_k)$.
   4. **Mục tiêu:** $Y_t\leftarrow$ `MỤC-TIÊU-SARSA`$(R_{t+1},S_{t+1},A_{t+1},w,\gamma)$.
   5. **Cập nhật:** $w\leftarrow$ `CẬP-NHẬT-GRADIENT`$(w,x(S_t,A_t),Y_t,\alpha_k)$.
   6. **Kiểm dừng lượt:** nếu $S_{t+1}$ kết thúc hoặc $t+1=L$, sang lượt mới; ngược lại $t\leftarrow t+1$, quay lại dòng 2.2.
3. Trả $w$.

`MỤC-TIÊU-SARSA`$(r,s',a',w,\gamma)$
1. Nếu $s'$ kết thúc, trả $r$.
2. Ngược lại, trả $r+\gamma\,\hat q(s',a',w)$.

**Chi phí mỗi chuyển.** $O(d\,m)$ phép tính, vì `CHỌN-ε-THAM-LAM` cần $m$ giá trị $\hat q(S_{t+1},\cdot,w)$; bộ nhớ $O(d\,m)$.
:::

`CHỌN-ε-THAM-LAM` là hàm con của Thuật toán 06.9, đọc hàng $\hat q(s,\cdot,w)$ thay cho $Q(s,\cdot)$ và dùng $\varepsilon_k$ của lượt. So với Thuật toán 06.14, dòng 2.4 tách thành dòng 2.4–2.5: `MỤC-TIÊU-SARSA` đọc $\hat q$ thay cho $Q$, và `CẬP-NHẬT-Q` của một ô thành `CẬP-NHẬT-GRADIENT` trên vector $w$; thứ tự chọn $A_{t+1}$ trước khi cập nhật và dùng đúng $A_{t+1}$ ở bước sau giữ nguyên.

::: example Ví dụ 07.15 (Chạy tay SARSA-BÁN-GRADIENT trên hai lượt)
**Dữ kiện.** Các hành động đã ghi trong hai lượt của Ví dụ 07.2; đặc trưng của Ví dụ 07.13; $\alpha=\tfrac14$; $\gamma=\tfrac12$; $\varepsilon=\tfrac12$; $w=(0;0)$. Với $\varepsilon=\tfrac12$ và hai hành động, mỗi hành động có xác suất ít nhất $\tfrac14$ dưới chính sách ε-tham lam, nên chính sách đó sinh được cả hai lượt.

| Lượt | $t$ | $(S_t,A_t,R_{t+1},S_{t+1},A_{t+1})$ | $Y_t$ | $\delta_t$ | $w$ mới |
|---|---:|---|---|---:|---|
| 1 | 0 | $(\mathrm M,\mathrm{nh},2,\mathrm N,\mathrm{ch})$ | $2+\tfrac12\cdot0=2$ | $2$ | $(0;\tfrac12)$ |
| 1 | 1 | $(\mathrm N,\mathrm{ch},1,\mathrm M,\mathrm{nh})$ | $1+\tfrac12\cdot\tfrac12=\tfrac54$ | $\tfrac54$ | $(0+\tfrac14\cdot\tfrac54\cdot2;\tfrac12)=(\tfrac58;\tfrac12)$ |
| 1 | 2 | $(\mathrm M,\mathrm{nh},2,\mathrm N,\mathrm{nh})$ | $2+\tfrac12\cdot1=\tfrac52$ | $2$ | $(\tfrac58;\tfrac12+\tfrac14\cdot2)=(\tfrac58;1)$ |
| 1 | 3 | $(\mathrm N,\mathrm{nh},-10,\mathrm Q,\cdot)$ | $-10$ | $-12$ | $(\tfrac58;1+\tfrac14\cdot(-12)\cdot2)=(\tfrac58;-5)$ |
| 2 | 0 | $(\mathrm M,\mathrm{ch},1,\mathrm M,\mathrm{nh})$ | $1+\tfrac12\cdot(-5)=-\tfrac32$ | $-\tfrac{17}8$ | $(\tfrac58+\tfrac14\cdot(-\tfrac{17}8);-5)=(\tfrac3{32};-5)$ |
| 2 | 1 | $(\mathrm M,\mathrm{nh},2,\mathrm N,\mathrm{nh})$ | $2+\tfrac12\cdot(-10)=-3$ | $2$ | $(\tfrac3{32};-5+\tfrac14\cdot2)=(\tfrac3{32};-\tfrac92)$ |
| 2 | 2 | $(\mathrm N,\mathrm{nh},-10,\mathrm Q,\cdot)$ | $-10$ | $-1$ | $(\tfrac3{32};-\tfrac92+\tfrac14\cdot(-1)\cdot2)=(\tfrac3{32};-5)$ |

Trong cột $Y_t$, số sau $\tfrac12\cdot$ là $\hat q(S_{t+1},A_{t+1},w)$ với $w$ trước cập nhật; trong cột $\delta_t$, $\hat q(S_t,A_t,w)$ được trừ khỏi $Y_t$, chẳng hạn $\hat q(\mathrm N,\mathrm{nh},(\tfrac58;1))=2$ ở hàng thứ tư.

**Kết quả.** $w=(\tfrac3{32};-5)$, $\hat q=(\tfrac3{32};-5;\tfrac3{16};-10)$; chính sách tham lam là $\pi_{\mathrm{ch}}$. Cập nhật ở Nóng có $\alpha\,\lVert x(\mathrm N,\mathrm{nh})\rVert^2=1$, nên $w_{\mathrm{nh}}=-5$ ở cuối mỗi lượt, như ở Ví dụ 07.7.
:::

Với đặc trưng chỉ thị cặp và $\alpha=\tfrac12$, Hệ quả 07.22 cho bảng $(0;\tfrac32;\tfrac34;-5)$ sau lượt 1 và $(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$ sau lượt 2, đúng Sarsa dạng bảng của Ví dụ 06.11.

### 4.3 Cài đặt, điểm dừng và chi phí

::: remark Nhận xét 07.24 (Cài đặt điều khiển với đặc trưng cặp)
- **Giá trị của mọi hành động:** chọn hành động cần $\hat q(S_{t+1},a,w)$ với mọi $a$, tức $m$ tích vô hướng độ dài $d$; với $e_a\otimes x(s)$, đó là $m$ tích $w_a^\top x(s)$.
- **Bước học:** như Nhận xét 07.11, theo $\mathbb E\lVert x(S,A)\rVert^2$; với $e_a\otimes x(s)$, $\lVert x(s,a)\rVert^2=\lVert x(s)\rVert^2$.
:::

Các hàm dưới đây cài đặt Thuật toán 07.23 trên một môi trường theo giao diện Gymnasium như Bài 06. Hành động đánh số `0`, …, `m − 1`; với xe đua, `0` là chậm, `1` là nhanh. `x(s)` là đặc trưng trạng thái; `x_sa` dựng $e_a\otimes x(s)$, `q_values` trả $\hat q(s,\cdot,w)$, `epsilon_greedy_action` là `CHỌN-ε-THAM-LAM` của Bài 06; `eps_fn(k)` là $\varepsilon$ của lượt thứ $k$.

```python fold
def x_sa(x_s, a, n_actions):
    # ĐẶC-TRƯNG-CẶP: x(s, a) = e_a ⊗ x(s), d·|A| thành phần, xếp theo khối hành động
    # khối thứ b (thành phần b·d, ..., b·d + d − 1) bằng x(s) khi b = a, bằng 0 khi b ≠ a
    return [xi if b == a else 0 for b in range(n_actions) for xi in x_s]
```

```python fold
def q_values(w, x_s, n_actions):
    # q̂(s, ·, w) = [wᵀx(s, a) với a = 0..|A|−1]: |A| tích vô hướng, mỗi cái O(d)
    return [sum(wi * xi for wi, xi in zip(w, x_sa(x_s, a, n_actions))) for a in range(n_actions)]
```

```python fold
def epsilon_greedy_action(q_row, eps, rng):
    # CHỌN-ε-THAM-LAM: lấy mẫu A ~ π_ε(· | s) theo q_row = q̂(s, ·, w)
    # với xác suất ε chọn đều trong m hành động; còn lại chọn đều trong tập cực đại
    m = len(q_row)
    if rng.random() < eps:
        return rng.randrange(m)
    best = max(q_row)
    greedy_set = [a for a in range(m) if q_row[a] == best]
    return rng.choice(greedy_set)
```

```python fold
def sarsa_target(r, q_next_row, a_next, gamma, terminal):
    # MỤC-TIÊU-SARSA (Bài 06, dùng lại): Y_t = R_{t+1} + γ q̂(S_{t+1}, A_{t+1}, w)
    # khi S_{t+1} là trạng thái kết thúc, Y_t = R_{t+1} (không có A_{t+1})
    return r if terminal else r + gamma * q_next_row[a_next]
```

```python fold
def sarsa_semi_gradient(env, x, d, n_actions, n_episodes, gamma, eps_fn, alpha, rng):
    # SARSA-BÁN-GRADIENT: q̂(s, a, w) = wᵀ[e_a ⊗ x(s)]; mục tiêu R + γ q̂(S', A', w), A' do π_ε chọn
    # x(s): đặc trưng trạng thái (d số), x(kết thúc) = 0; eps_fn(k): ε của lượt thứ k; alpha: số hay hàm alpha(k)
    m = n_actions
    w = [0] * (d * m)                                   # w_0 = 0
    for k in range(1, n_episodes + 1):                  # lượt thứ k = 1..K
        eps, a_k = eps_fn(k), (alpha(k) if callable(alpha) else alpha)
        s, _ = env.reset()
        a = epsilon_greedy_action(q_values(w, x(s), m), eps, rng)       # A_0 ~ π_ε(· | S_0)
        while True:
            s2, r, terminated, truncated, _ = env.step(a)
            q2 = q_values(w, x(s2), m)                  # q̂(S', ·, w) với w trước cập nhật
            a2 = None if terminated else epsilon_greedy_action(q2, eps, rng)   # chọn A' trước cập nhật
            y = sarsa_target(r, q2, a2, gamma, terminated)
            w = gradient_step(w, x_sa(x(s), a, m), y, a_k)   # w ← w + α δ_t x(S_t, A_t)
            if terminated or truncated:                 # lượt bị cắt vẫn bootstrap ở điểm cắt
                break
            s, a = s2, a2                               # dùng đúng A' đã chọn ở bước sau
    return w
```

Khi môi trường phát lại hai lượt của Ví dụ 07.15, `sarsa_semi_gradient` đi qua đúng các hàng của bảng và trả $(\tfrac3{32};-5)$.

Với một chính sách hành vi $b$ cố định, Sarsa bán gradient là TD(0) bán gradient trên chuỗi các cặp. Gọi $\mu(s,a)=\eta(s)\,b(a\mid s)/\sum_{s'}\eta(s')$ là phân bố ghé cặp, với $\eta$ của Định nghĩa 07.6 tính theo $b$. Như Mệnh đề 07.18(a), hướng cập nhật trung bình là $\mathbf c-\mathbf Aw$ với

$$
\mathbf A=\sum_{(s,a)}\mu(s,a)\,x(s,a)\bigl[x(s,a)-\gamma\,\mathbb E\bigl[x(S',A')\mid s,a\bigr]\bigr]^\top,\qquad \mathbf c=\sum_{(s,a)}\mu(s,a)\,r(s,a)\,x(s,a),
$$

trong đó $S'$ theo $p(\cdot\mid s,a)$, $A'\sim b(\cdot\mid S')$, $x=0$ ở trạng thái kết thúc và $r(s,a)$ là phần thưởng kỳ vọng; **điểm cố định TD trên cặp** là nghiệm của $\mathbf Aw=\mathbf c$. Với $\varepsilon$ cố định, khi $w$ không còn đổi, $b$ là chính sách ε-tham lam quanh một chính sách tham lam $\pi$, và $w$ phải là điểm cố định TD trên cặp với $b$ đó. Điểm ấy là **điểm dừng nhất quán** khi tham lam theo $\hat q(\cdot,\cdot,w)$ cho lại đúng $\pi$.

::: example Ví dụ 07.16 (Điểm dừng của Sarsa bán gradient trên xe đua, $\varepsilon=\tfrac12$)
**Quanh $\pi_{\mathrm{ch}}$: phân bố ghé.** Chính sách ε-tham lam quanh $\pi_{\mathrm{ch}}$ chọn chậm với xác suất $\tfrac34$ ở cả hai trạng thái, nên $P_b(\mathrm M,\cdot)=(\tfrac78;\tfrac18)$ và $P_b(\mathrm N,\cdot)=(\tfrac38;\tfrac38)$. Từ $\eta(\mathrm M)=1+\tfrac78\eta(\mathrm M)+\tfrac38\eta(\mathrm N)$ và $\eta(\mathrm N)=\tfrac18\eta(\mathrm M)+\tfrac38\eta(\mathrm N)$ được $\eta=(20;4)$, nên $\mu(s,a)$ theo thứ tự (M,ch), (M,nh), (N,ch), (N,nh) là $(\tfrac58;\tfrac5{24};\tfrac18;\tfrac1{24})$.

**Hàng $w_{\mathrm{ch}}$ của $\mathbf A$.** Ở (M,ch), $\mathbb E[x(S',A')]=(\tfrac34;\tfrac14)$, nên phần góp là $\tfrac58\cdot1\cdot(1-\tfrac38;-\tfrac18)=\tfrac58(\tfrac58;-\tfrac18)$. Ở (N,ch), $\mathbb E[x(S',A')]=\tfrac12(\tfrac34;\tfrac14)+\tfrac12(\tfrac32;\tfrac12)=(\tfrac98;\tfrac38)$, nên phần góp là $\tfrac18\cdot2\cdot(\tfrac{23}{16};-\tfrac3{16})$. Tổng là $(\tfrac{25}{64}+\tfrac{23}{64};-\tfrac5{64}-\tfrac3{64})=(\tfrac34;-\tfrac18)$. Hàng $w_{\mathrm{nh}}$ tính như vậy từ (M,nh) và (N,nh); $\mathbf c=(\tfrac58\cdot1+\tfrac18\cdot1\cdot2;\ \tfrac5{24}\cdot2-\tfrac1{24}\cdot10\cdot2)$.

**Điểm cố định.**

$$
\begin{gathered}
\mathbf A=\begin{pmatrix}3/4&-1/8\\-15/128&43/128\end{pmatrix},\qquad \mathbf c=\begin{pmatrix}7/8\\-5/12\end{pmatrix},\\
w=\Bigl(\tfrac{743}{729};-\tfrac{215}{243}\Bigr)\approx(1{,}019;-0{,}885).
\end{gathered}
$$

Vì $w_{\mathrm{ch}}>w_{\mathrm{nh}}$, tham lam theo $\hat q(\cdot,\cdot,w)$ là $\pi_{\mathrm{ch}}$: điểm dừng nhất quán.

**Quanh $\pi_{\mathrm{nh}}$.** Điểm cố định $w\approx(-0{,}323;-3{,}082)$ có tham lam là $\pi_{\mathrm{ch}}$: không nhất quán.

**Đồng hạng.** Nếu $w_{\mathrm{ch}}=w_{\mathrm{nh}}$, chính sách ε-tham lam là chọn đều; điểm cố định dưới chọn đều là $w=(\tfrac{67}{245};-\tfrac{571}{245})$, có $w_{\mathrm{ch}}\ne w_{\mathrm{nh}}$: không nhất quán.

**Với đặc trưng chỉ thị cặp.** Giá trị $\hat q$ tại điểm cố định quanh $\pi_{\mathrm{ch}}$ là $(\tfrac{115}{57};\tfrac{119}{57};\tfrac{62}{57};-10)$ (vòng 1 của Ví dụ 06.6), tham lam là $\pi_1$: không nhất quán; điểm dừng dạng bảng là $(\tfrac{137}{67};\tfrac{141}{67};\tfrac{74}{67};-10)$, quanh $\pi_1$ (Ví dụ 06.12). Với mức nóng, chỉ $\pi_{\mathrm{ch}}$ cho điểm dừng nhất quán.
:::

::: remark Nhận xét 07.25 (Bảo đảm của Sarsa bán gradient)
- **Khi chính sách cố định:** Thuật toán 07.23 là TD(0) bán gradient trên chuỗi các cặp và hội tụ như Định lý 07.19, với cùng loại cận sai số (Sutton và Barto 2018, tr. 244).
- **Khi chính sách đổi theo $w$:** với chính sách ε-tham lam, Sarsa bán gradient tuyến tính không hội tụ theo nghĩa thông thường mà đi vào một vùng bị chặn quanh nghiệm tốt nhất, và chính sách có thể dao động giữa vài chính sách (Gordon 1996, 2001, theo Sutton và Barto 2018, tr. 254, 256). Với một dạng lặp chính sách xấp xỉ, mỗi vòng giải đúng điểm cố định TD của chính sách đang dùng, dãy chính sách hội tụ khi ánh xạ từ $\hat q$ sang chính sách là Lipschitz với hằng số đủ nhỏ và chỉ cho chính sách ε-mềm (Perkins và Precup 2003, theo Szepesvári 2010, tr. 67).
:::

**Câu hỏi tự kiểm tra.**

1. Vì sao Sarsa bán gradient với $x(s,a)=e_a\otimes x(s)$ và mức nóng không tới $\pi_*=\pi_1$, dù lịch thăm dò thỏa GLIE?
2. Với $w=(-1;\tfrac12)$, tính $\hat q(s,a,w)$ cho bốn cặp và chính sách tham lam.
3. Ở hàng $t=1$ của lượt 1 trong Ví dụ 07.15, vì sao chỉ $w_{\mathrm{ch}}$ đổi, và đổi bao nhiêu?

::: solution Lời giải câu hỏi tự kiểm tra
1. $\pi_1$ không là tham lam theo $\hat q(\cdot,\cdot,w)$ nào (Ví dụ 07.13), nên không $w$ nào cho ra nó. Định lý 06.18 cho bảng $Q$, không chuyển sang xấp xỉ hàm; giới hạn ở đây thuộc về đặc trưng, không phụ thuộc $\alpha$ hay lịch thăm dò (Nhận xét 07.25).
2. $\hat q(\mathrm M,\cdot)=(-1;\tfrac12)$, $\hat q(\mathrm N,\cdot)=(-2;1)$; tham lam là $\pi_{\mathrm{nh}}$.
3. $x(\mathrm N,\mathrm{ch})=(2;0)$ có thành phần nhanh bằng $0$. $w_{\mathrm{ch}}$ tăng $\tfrac14\cdot\tfrac54\cdot2=\tfrac58$.
:::

Mục tiêu Sarsa đo giá trị của chính sách ε-tham lam đang dùng, gồm cả các bước thăm dò; giá trị của chính sách tham lam cần một mục tiêu khác.

## 5. Q-learning bán gradient và bộ ba bất ổn

Bài 06 học giá trị của chính sách tham lam từ dữ liệu thăm dò bằng mục tiêu cực đại (Định nghĩa 06.21). Với xấp xỉ hàm, phân bố các chuyển được cập nhật khi đó không còn là phân bố của chính sách đích.

<!-- note-topic-id: lec-07-topic-11 -->
### 5.1 Q-learning bán gradient

::: definition Định nghĩa 07.26 (Q-learning bán gradient)
**Giả thiết.** $\hat q(\cdot,\cdot,w)$ như Định nghĩa 07.21; dữ liệu do chính sách hành vi $b$ sinh, ví dụ chính sách ε-tham lam theo $\hat q(\cdot,\cdot,w)$; chính sách đích là chính sách tham lam theo $\hat q(\cdot,\cdot,w)$.

Nhắc lại: mục tiêu Q-learning (Định nghĩa 06.21) là $R_{t+1}+\gamma\max_aQ(S_{t+1},a)$. **Mục tiêu Q-learning theo $\hat q$** trên chuyển $(S_t,A_t,R_{t+1},S_{t+1})$ là

$$
Y_t=R_{t+1}+\gamma\max_{a}\hat q(S_{t+1},a,w),
$$

với $Y_t=R_{t+1}$ khi $S_{t+1}$ kết thúc; **Q-learning bán gradient** cập nhật $w\leftarrow w+\alpha\,[Y_t-\hat q(S_t,A_t,w)]\,x(S_t,A_t)$.
:::

Với đặc trưng chỉ thị cặp, Định nghĩa 07.26 trở lại Q-learning dạng bảng (Hệ quả 07.22). Mục tiêu dùng hành động tốt nhất theo $\hat q$ ở $S_{t+1}$, không dùng hành động $b$ sẽ chọn, nên Q-learning bán gradient học khác chính sách theo Định nghĩa 06.20; học theo chính sách là trường hợp riêng $b=\pi$.

**Một cập nhật tính tay.** Ở $t=2$ của lượt 1 trong Ví dụ 07.15, $w=(\tfrac58;\tfrac12)$ và chuyển là $(\mathrm M,\mathrm{nh},2,\mathrm N)$. Sarsa dùng hành động đã chọn $A_3=\mathrm{nh}$: $Y_2=2+\tfrac12\cdot1=\tfrac52$. Mục tiêu cực đại dùng $\max(\tfrac54;1)=\tfrac54$ của hành động chậm: $Y_2=2+\tfrac12\cdot\tfrac54=\tfrac{21}8$, $\delta_2=\tfrac{21}8-\tfrac12=\tfrac{17}8$, và $w\leftarrow(\tfrac58;\tfrac12+\tfrac14\cdot\tfrac{17}8)=(\tfrac58;\tfrac{33}{32})$.

::: algorithm Thuật toán 07.27 (Q-learning bán gradient, Q-LEARNING-BÁN-GRADIENT)
**Đầu vào.** Như Thuật toán 07.23.

**Đầu ra.** Vector tham số $w$.

`Q-LEARNING-BÁN-GRADIENT`$(\gamma,K,L)$, với $x$, $\varepsilon$ và $\alpha$ ở Đầu vào
1. $w\leftarrow0$.
2. Với $k=1,\dots,K$:
   1. **Bắt đầu lượt:** quan sát $S_0$; $t\leftarrow0$.
   2. **Chọn và tương tác:** $A_t\leftarrow$ `CHỌN-ε-THAM-LAM`$(\hat q(S_t,\cdot,w),\varepsilon_k)$; thực hiện $A_t$, quan sát $R_{t+1}$, $S_{t+1}$.
   3. **Mục tiêu:** $Y_t\leftarrow$ `MỤC-TIÊU-CỰC-ĐẠI`$(R_{t+1},S_{t+1},w,\gamma)$.
   4. **Cập nhật:** $w\leftarrow$ `CẬP-NHẬT-GRADIENT`$(w,x(S_t,A_t),Y_t,\alpha_k)$.
   5. **Kiểm dừng lượt:** nếu $S_{t+1}$ kết thúc hoặc $t+1=L$, sang lượt mới; ngược lại $t\leftarrow t+1$, quay lại dòng 2.2.
3. Trả $w$.

`MỤC-TIÊU-CỰC-ĐẠI`$(r,s',w,\gamma)$
1. Nếu $s'$ kết thúc, trả $r$.
2. Ngược lại, trả $r+\gamma\max_a\hat q(s',a,w)$.

**Chi phí mỗi chuyển.** $O(d\,m)$ phép tính; bộ nhớ $O(d\,m)$.
:::

`MỤC-TIÊU-CỰC-ĐẠI` là `MỤC-TIÊU-Q-LEARNING` của Thuật toán 06.22 với $\hat q$ thay cho $Q$. So với Thuật toán 07.23, mục tiêu đổi thành `MỤC-TIÊU-CỰC-ĐẠI` và không cần chọn $A_{t+1}$ trước khi cập nhật; hành động ở bước sau được chọn theo $w$ đã cập nhật.

::: example Ví dụ 07.17 (Chạy tay Q-LEARNING-BÁN-GRADIENT trên hai lượt, cột Sarsa)
**Dữ kiện.** Như Ví dụ 07.15: hai lượt với các hành động đã ghi, đặc trưng cặp mức nóng, $\alpha=\tfrac14$, $\gamma=\tfrac12$, $w=(0;0)$. Cột cuối là $w$ của Sarsa sau cùng bước.

| Lượt | $t$ | $(S_t,A_t,R_{t+1},S_{t+1})$ | $\max_a\hat q(S_{t+1},a,w)$ | $Y_t$ | $\delta_t$ | $w$ mới | $w$ Sarsa |
|---|---:|---|---|---|---:|---|---|
| 1 | 0 | $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $\max(0;0)=0$ | $2$ | $2$ | $(0;\tfrac12)$ | $(0;\tfrac12)$ |
| 1 | 1 | $(\mathrm N,\mathrm{ch},1,\mathrm M)$ | $\max(0;\tfrac12)=\tfrac12$ | $\tfrac54$ | $\tfrac54$ | $(\tfrac58;\tfrac12)$ | $(\tfrac58;\tfrac12)$ |
| 1 | 2 | $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $\max(\tfrac54;1)=\tfrac54$ | $\tfrac{21}8$ | $\tfrac{17}8$ | $(\tfrac58;\tfrac12+\tfrac14\cdot\tfrac{17}8)=(\tfrac58;\tfrac{33}{32})$ | $(\tfrac58;1)$ |
| 1 | 3 | $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ | (kết thúc) | $-10$ | $-\tfrac{193}{16}$ | $(\tfrac58;\tfrac{33}{32}+\tfrac14\cdot(-\tfrac{193}{16})\cdot2)=(\tfrac58;-5)$ | $(\tfrac58;-5)$ |
| 2 | 0 | $(\mathrm M,\mathrm{ch},1,\mathrm M)$ | $\max(\tfrac58;-5)=\tfrac58$ | $\tfrac{21}{16}$ | $\tfrac{11}{16}$ | $(\tfrac58+\tfrac14\cdot\tfrac{11}{16};-5)=(\tfrac{51}{64};-5)$ | $(\tfrac3{32};-5)$ |
| 2 | 1 | $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $\max(\tfrac{51}{32};-10)=\tfrac{51}{32}$ | $\tfrac{179}{64}$ | $\tfrac{499}{64}$ | $(\tfrac{51}{64};-5+\tfrac14\cdot\tfrac{499}{64})=(\tfrac{51}{64};-\tfrac{781}{256})$ | $(\tfrac3{32};-\tfrac92)$ |
| 2 | 2 | $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ | (kết thúc) | $-10$ | $-\tfrac{499}{128}$ | $(\tfrac{51}{64};-\tfrac{781}{256}+\tfrac14\cdot(-\tfrac{499}{128})\cdot2)=(\tfrac{51}{64};-5)$ | $(\tfrac3{32};-5)$ |

**Khác nhau.** Hai cột tách nhau từ $t=2$ của lượt 1, ở cập nhật tính tay trước Thuật toán 07.27. Ở lượt 2, mục tiêu cực đại tại Mát dùng $\hat q(\mathrm M,\mathrm{ch})=\tfrac58$ thay cho $\hat q(\mathrm M,\mathrm{nh})=-5$ của hành động thăm dò, nên $w_{\mathrm{ch}}$ tăng thay vì giảm.

**Kết quả.** $w=(\tfrac{51}{64};-5)\approx(0{,}797;-5)$, tham lam chọn chậm ở cả hai trạng thái; Sarsa cho $(\tfrac3{32};-5)$ với cùng chính sách tham lam.
:::

Hai hàm dưới đây cài đặt Thuật toán 07.27, dùng lại `x_sa`, `q_values`, `epsilon_greedy_action` và `gradient_step`.

```python fold
def max_target(r, q_next_row, gamma, terminal):
    # MỤC-TIÊU-CỰC-ĐẠI(r, s', w, γ): Y_t = R_{t+1} + γ max_a q̂(S_{t+1}, a, w)
    # khi S_{t+1} là trạng thái kết thúc, Y_t = R_{t+1}; không cần A_{t+1}
    return r if terminal else r + gamma * max(q_next_row)
```

```python fold
def q_learning_semi_gradient(env, x, d, n_actions, n_episodes, gamma, eps_fn, alpha, rng):
    # Q-LEARNING-BÁN-GRADIENT: hành vi b = π_ε theo q̂ hiện tại, mục tiêu R + γ max_a q̂(S', a, w)
    # x(s): đặc trưng trạng thái (d số), x(kết thúc) = 0; eps_fn(k): ε của lượt thứ k; alpha: số hay hàm alpha(k)
    m = n_actions
    w = [0] * (d * m)                                   # w_0 = 0
    for k in range(1, n_episodes + 1):                  # lượt thứ k = 1..K
        eps, a_k = eps_fn(k), (alpha(k) if callable(alpha) else alpha)
        s, _ = env.reset()
        while True:
            a = epsilon_greedy_action(q_values(w, x(s), m), eps, rng)   # hành vi chọn, sau cập nhật trước
            s2, r, terminated, truncated, _ = env.step(a)
            y = max_target(r, q_values(w, x(s2), m), gamma, terminated)  # không cần A'
            w = gradient_step(w, x_sa(x(s), a, m), y, a_k)   # w ← w + α δ_t x(S_t, A_t)
            if terminated or truncated:
                break
            s = s2
    return w
```

Khi môi trường phát lại hai lượt, `q_learning_semi_gradient` trả $(\tfrac{51}{64};-5)$, đúng bảng tay.

::: example Ví dụ 07.18 (Điểm dừng của Q-learning bán gradient trên xe đua)
**Hành vi ε-tham lam quanh $\pi_{\mathrm{ch}}$, $\varepsilon=\tfrac12$.** Phân bố cặp $\mu$ và $\mathbf c$ như Ví dụ 07.16. Điểm dừng là điểm cố định TD trên cặp với $A'$ là hành động tham lam ở $S'$ thay cho $A'\sim b$. Giả sử chính sách tham lam là $\pi_{\mathrm{ch}}$; khi đó $x(S',A')=x(S')\,e_{\mathrm{ch}}$. Ở (M,ch), $\mathbb E[x(S')]=1$, phần góp vào hàng $w_{\mathrm{ch}}$ là $\tfrac58\cdot1\cdot(1-\tfrac12;0)=(\tfrac5{16};0)$; ở (N,ch), $\mathbb E[x(S')]=\tfrac32$, phần góp là $\tfrac18\cdot2\cdot(2-\tfrac34;0)=(\tfrac5{16};0)$. Hàng $w_{\mathrm{nh}}$ tính như vậy, và hệ điểm cố định là

$$
\mathbf A=\begin{pmatrix}5/8&0\\-5/32&3/8\end{pmatrix},\qquad \mathbf c=\begin{pmatrix}7/8\\-5/12\end{pmatrix},\qquad w=\Bigl(\tfrac75;-\tfrac{19}{36}\Bigr)\approx(1{,}4;-0{,}528).
$$

$\hat q=(\tfrac75;-\tfrac{19}{36};\tfrac{14}5;-\tfrac{19}{18})$ có $w_{\mathrm{ch}}>w_{\mathrm{nh}}$, nên giả sử ban đầu đúng: điểm dừng nhất quán.

**Hành vi chọn đều.** Với $b=\pi_{\mathrm{deu}}$, cùng cách tính cho $w=(\tfrac54;-\tfrac{179}{112})\approx(1{,}25;-1{,}598)$, cũng nhất quán.

**So với Sarsa.** Điểm dừng của Sarsa quanh $\pi_{\mathrm{ch}}$ là $(1{,}019;-0{,}885)$. Q-learning cho $w_{\mathrm{ch}}$ lớn hơn, vì ở trạng thái kế, Mát hay Nóng, mục tiêu cực đại dùng $\hat q(S',\mathrm{ch})$ thay cho $\hat q(S',\mathrm{nh})=x(S')\,w_{\mathrm{nh}}<0$ mà Sarsa lấy với xác suất $\tfrac14$.
:::

Bảo đảm của Định lý 06.24 đòi bảng $Q$. Kết quả hội tụ đã biết cho Q-learning tuyến tính đòi điều kiện chặt về phân bố mẫu (Melo, Meyn và Ribeiro 2008, theo Szepesvári 2010, §4.3.2), và có phản ví dụ trong đó Q-learning với xấp xỉ hàm phân kỳ (Sutton và Barto 2018, tr. 263).

<!-- note-topic-id: lec-07-topic-20 -->
### 5.2 Phân kỳ khi học khác chính sách

Trên xe đua, cả Sarsa lẫn Q-learning bán gradient có điểm dừng. Mệnh đề sau là một bài toán dự đoán, trong đó học khác chính sách làm phân bố các chuyển được cập nhật bỏ hẳn chuyển ra khỏi $s_2$, và chỉ vậy đủ làm TD(0) bán gradient phân kỳ.

::: proposition Mệnh đề 07.28 (Phân kỳ trên mảnh hai trạng thái; Sutton và Barto 2018, §11.2, tr. 260–261)
**Giả thiết.** Hai trạng thái $s_1$, $s_2$ với đặc trưng $x(s_1)=1$, $x(s_2)=2$, nên $\hat v(s_1,w)=w$, $\hat v(s_2,w)=2w$. Ở $s_1$ chỉ có một hành động, chuyển tất định sang $s_2$ với phần thưởng $0$. Dữ liệu chỉ cập nhật chuyển $s_1\to s_2$, bằng TD(0) bán gradient với bước học hằng $\alpha>0$; $w_0\ne0$.

**Kết luận.** Sau $n$ cập nhật, $w_n=[1+\alpha(2\gamma-1)]^n\,w_0$. Khi $\gamma>\tfrac12$, hệ số lớn hơn $1$ và $\lvert w_n\rvert\to\infty$, với mọi $\alpha>0$.
:::

::: proof Chứng minh
Trên chuyển $s_1\to s_2$, $\delta=0+\gamma\cdot2w-w=(2\gamma-1)w$, nên $w\leftarrow w+\alpha\,(2\gamma-1)\,w\cdot1=[1+\alpha(2\gamma-1)]\,w$. Lặp $n$ lần được công thức; với $\gamma>\tfrac12$, $\alpha(2\gamma-1)>0$. $\square$
:::

![Hai vòng tròn nối bằng một mũi tên: vòng trái ghi w, vòng phải ghi 2w, mũi tên ghi phần thưởng 0 và được cập nhật; chuyển ra khỏi vòng phải do chính sách đích không chọn nên không được cập nhật. Dưới hình: sai số TD bằng (2 gamma trừ 1) w, hệ số 1 cộng alpha nhân (2 gamma trừ 1), phân kỳ khi gamma lớn hơn 1/2.](./img/lec-07/two-state-offpolicy.svg)

::: example Ví dụ 07.19 (Mảnh hai trạng thái với $\alpha=\tfrac14$, $\gamma=\tfrac34$)
**Hệ số.** $1+\tfrac14\bigl(2\cdot\tfrac34-1\bigr)=1+\tfrac18=\tfrac98$.

**Dãy $w$ từ $w_0=1$.** $1$, $\tfrac98$, $\tfrac{81}{64}$, $\tfrac{729}{512}$, $\tfrac{6561}{4096}\approx1{,}60$.

**Số cập nhật để vượt $10$.** $(\tfrac98)^{19}\approx9{,}37$ và $(\tfrac98)^{20}\approx10{,}55$: $w$ vượt $10$ ở cập nhật thứ $20$; $w_{30}\approx34{,}2$.
:::

Mỗi cập nhật tăng $w$ để $\hat v(s_1)$ đuổi theo $\gamma\,\hat v(s_2)$, nhưng cùng lúc tăng $\hat v(s_2)$ gấp đôi, nên sai số TD lần sau lớn hơn. Khi học khác chính sách, TD(0) nhân $\delta_t$ với tỉ số lấy mẫu quan trọng $\rho_t$ (Định nghĩa 06.27). Nếu hành vi chọn ở $s_2$ những hành động mà chính sách đích không chọn, các chuyển ra khỏi $s_2$ có $\rho_t=0$ và không được cập nhật, còn chuyển $s_1\to s_2$ có $\rho_t=1$ vì $s_1$ chỉ có một hành động. Khi học theo chính sách, mỗi lần đi $s_1\to s_2$ có một chuyển ra khỏi $s_2$ được cập nhật; nếu chuyển đó tới trạng thái kết thúc với phần thưởng $0$, nó có $\delta=-2w$ và, với $\alpha$ nhỏ, kéo $w$ về $0$ một lượng $4\alpha w$, lớn hơn lượng $\alpha(2\gamma-1)w$ mà chuyển $s_1\to s_2$ đẩy ra.

**Xe đua không phân kỳ.** Với TD(0) bán gradient trên đặc trưng mức nóng và $\gamma=\tfrac12$, mỗi cặp trạng thái–hành động, cùng các chuyển thật của môi trường từ cặp đó, góp vào $\mathbf A$ một số dương: $x(s)\bigl[x(s)-\gamma\,\mathbb E[x(S')\mid s,a]\bigr]$ bằng $\tfrac12$ cho (M,ch), $\tfrac14$ cho (M,nh), $\tfrac52$ cho (N,ch) và $4$ cho (N,nh). Vì vậy mọi phân bố cập nhật trên các cặp cho $\mathbf A>0$. Riêng chuyển $\mathrm M\xrightarrow{\mathrm{nh}}\mathrm N$ góp $1\cdot(1-\tfrac12\cdot2)=0$: dữ liệu chỉ chứa chuyển đó cho $\delta=2$ ở mọi bước, và $w$ tăng không chặn.

<!-- note-topic-id: lec-07-topic-17 -->
### 5.3 Bộ ba bất ổn

Mảnh hai trạng thái có ba thứ cùng lúc: một tham số dùng chung cho hai trạng thái, một mục tiêu chứa $w$, và một phân bố cập nhật bỏ qua chuyển ra khỏi $s_2$ mà chính sách đích có.

::: definition Định nghĩa 07.29 (Bộ ba bất ổn)
**Bộ ba bất ổn** (deadly triad) là sự có mặt cùng lúc, trong một thuật toán, của ba yếu tố (Sutton và Barto 2018, §11.3, tr. 264):

- **xấp xỉ hàm:** một tham số dùng chung cho nhiều trạng thái, như hàm tuyến tính có hai trạng thái cùng dùng một thành phần của $w$, khác đặc trưng $x(s)=e_s$ của Hệ quả 07.4;
- **bootstrap:** mục tiêu cập nhật chứa ước lượng hiện tại $\hat v(\cdot,w)$ hay $\hat q(\cdot,\cdot,w)$;
- **học khác chính sách:** phân bố các chuyển được cập nhật khác phân bố do chính sách đích sinh ra.

Khi đủ ba yếu tố, ma trận $\mathbf A$ của hướng trung bình có thể không xác định dương, và $w$ có thể phân kỳ.
:::

Trực quan, mục tiêu bootstrap dùng $\hat v(S_{t+1},w)$ như giá trị đúng; khi học theo chính sách, $S_{t+1}$ cũng được cập nhật và sai số của nó được sửa, còn khi học khác chính sách, $S_{t+1}$ có thể không bao giờ được cập nhật.

::: example Ví dụ 07.20 (Bộ ba bất ổn: ví dụ và phi ví dụ)
| Thuật toán | Xấp xỉ hàm | Bootstrap | Khác chính sách | Kết quả |
|---|---|---|---|---|
| TD(0) bán gradient trên mảnh hai trạng thái, $\gamma>\tfrac12$ | có | có | có | phân kỳ (Mệnh đề 07.28) |
| Q-learning dạng bảng | không | có | có | hội tụ về $q_*$ (Định lý 06.24) |
| TD(0) bán gradient theo chính sách | có | có | không | hội tụ về $w_{\mathrm{TD}}$ (Định lý 07.19) |
| Monte Carlo gradient theo chính sách | có | không | không | hội tụ về $w_{\mathrm{MC}}$ (Định lý 07.12) |

Hàng đầu là ví dụ. Hàng 2 và 3 thiếu đúng một yếu tố, hàng 4 thiếu hai; mỗi hàng đó có một định lý bảo đảm hội tụ. Q-learning bán gradient (Thuật toán 07.27) và DQN (Mục 1.3) có đủ ba yếu tố.
:::

![Ba vòng tròn giao nhau, ghi: xấp xỉ hàm, bootstrap, khác chính sách. Vùng giao của cả ba được tô và ghi: có thể phân kỳ.](img/lec-07/deadly-triad.svg)

Vùng tô của hình chỉ chứa thuật toán có đủ ba yếu tố.

::: remark Nhận xét 07.30 (Đọc đúng khẳng định về bộ ba bất ổn)
- **Đủ ba yếu tố, vẫn có điểm dừng.** Q-learning bán gradient trên xe đua có đủ ba yếu tố nhưng có điểm dừng nhất quán (Ví dụ 07.18). Q-learning chưa được thấy phân kỳ khi chính sách hành vi gần chính sách đích, như chính sách ε-tham lam, nhưng chưa có phân tích lý thuyết cho trường hợp đó (Sutton và Barto 2018, tr. 263).
- **Bất ổn có cả ở bài toán dự đoán.** Mảnh hai trạng thái và phản ví dụ Baird (Nhận xét 07.34) đều là bài toán dự đoán với chính sách cố định.
- **Bỏ một yếu tố** thì tránh được bất ổn (Sutton và Barto 2018, tr. 264). Bỏ xấp xỉ hàm: bảng $Q$, mất khái quát hóa của Mục 2.1. Bỏ bootstrap: Monte Carlo gradient, chờ hết lượt và có phương sai lớn. Bỏ học khác chính sách: Sarsa hay TD(0) theo chính sách, chỉ học giá trị của chính sách đang dùng.
:::

**Câu hỏi tự kiểm tra.**

1. Q-learning dạng bảng học khác chính sách và bootstrap. Vì sao Định lý 06.24 bảo đảm nó hội tụ, trong khi Q-learning bán gradient không có bảo đảm đó?
2. Trên mảnh hai trạng thái với $\alpha=\tfrac14$, giá trị $\gamma$ nào cho hệ số $\tfrac{17}{16}$?
3. Ở $t=0$ của lượt 2 trong Ví dụ 07.17, nếu $A_1$ là chậm thay vì nhanh, mục tiêu Sarsa và mục tiêu Q-learning bằng bao nhiêu? Vì sao?

::: solution Lời giải câu hỏi tự kiểm tra
1. Q-learning dạng bảng không xấp xỉ hàm: mỗi cập nhật chỉ đổi ô $(S_t,A_t)$ (Hệ quả 07.22), không đổi giá trị của trạng thái khác, nên chỉ có hai trong ba yếu tố. Q-learning bán gradient dùng một tham số chung cho nhiều cặp, nên có đủ ba.
2. $1+\tfrac14(2\gamma-1)=\tfrac{17}{16}$ cho $2\gamma-1=\tfrac14$, tức $\gamma=\tfrac58$.
3. Trước bước đó, cả hai có $w=(\tfrac58;-5)$. Sarsa: $1+\tfrac12\hat q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot\tfrac58=\tfrac{21}{16}$. Q-learning: $1+\tfrac12\max(\tfrac58;-5)=\tfrac{21}{16}$. Hai mục tiêu bằng nhau vì $A_1$ là hành động tham lam ở $S_1$.
:::

Khi đủ ba yếu tố, không có bảo đảm hội tụ tổng quát cho Q-learning bán gradient, kể cả với hàm tuyến tính, ngoài kết quả có điều kiện của Melo, Meyn và Ribeiro (2008); các thuật toán gradient-TD (Sutton và Barto 2018, §11.7) và Greedy-GQ (Maei và cộng sự 2010, theo Szepesvári 2010, §4.3.2) đổi chính quy tắc cập nhật.

<!-- note-topic-id: lec-07-topic-12 -->
## Tình huống áp dụng và ứng dụng

::: application Tình huống 07.1 (Dự đoán giá trị trên Lunar Lander bằng hàm tuyến tính)
**Bài toán.** Notebook Lunar Lander dự đoán giá trị của một chính sách cố định $\pi$: với xác suất $0{,}1$ chọn hành động đều, còn lại theo bộ điều khiển viết tay của Gymnasium; $\gamma=0{,}99$; lượt bị cắt ở $1\,000$ bước. Dữ liệu gồm $2\,000$ lượt huấn luyện và $500$ lượt kiểm tra; $42$ lượt huấn luyện bị cắt ngắn, chiếm $7{,}7\,\%$ số chuyển. Đặc trưng là họ Fourier của Ví dụ 07.3, $d=156$. Monte Carlo gradient (Thuật toán 07.10) dùng $\alpha=0{,}01/\mathbb E\lVert x(S)\rVert^2$, TD(0) bán gradient (Thuật toán 07.15) dùng $\alpha=0{,}03/\mathbb E\lVert x(S)\rVert^2$, mỗi thuật toán một lần qua dữ liệu; hai nghiệm theo lô là bình phương tối thiểu trên lợi tức và LSTD (Nhận xét 07.20) trên các lượt kết thúc thật. Thước đo $J_{\mathrm{kt}}$ là trung bình của $(G_t-\hat v(S_t,w))^2$ trên các bước của các lượt kiểm tra kết thúc thật.

**Giả thiết bị vi phạm.**
- Định lý 07.12 và 07.19 giả thiết $\mathcal S$ hữu hạn; ở đây trạng thái là sáu số thực và hai cờ.
- Bước học hằng, không thỏa Robbins–Monro.
- Quan sát có thể không có tính Markov, vì nó không chứa địa hình.

Dữ liệu theo chính sách và các cột của $\Phi$ độc lập (hạng $156/156$ trên dữ liệu) thì thỏa.

**Kết quả** (notebook Lunar Lander). $J_{\mathrm{kt}}$ bằng $5\,797{,}1$ với $\hat v\equiv0$; $3\,021{,}2$ với hằng số tốt nhất; $1\,626{,}8$ với bảng $9\,216$ ô; $1\,481{,}0$ với nghiệm Monte Carlo theo lô và $1\,622{,}2$ với LSTD; $2\,190{,}1$ với Monte Carlo gradient và $1\,855{,}2$ với TD(0) bán gradient sau một lần qua dữ liệu. Nghiệm Monte Carlo theo lô của hàm $156$ tham số thấp hơn bảng $9\,216$ ô; LSTD gần bằng bảng. Nghiệm Monte Carlo theo lô thấp hơn LSTD vì $J_{\mathrm{kt}}$ đo khoảng cách tới lợi tức, mục tiêu của Monte Carlo, còn LSTD hướng tới điểm cố định TD. Với Monte Carlo, chênh lệch $2\,190{,}1-1\,481{,}0$ là sai số ước lượng quanh nghiệm theo lô (Nhận xét 07.13); với TD, $1\,855{,}2-1\,622{,}2$ là khoảng cách tới nghiệm LSTD.

**Giới hạn.** Ba giả thiết không thỏa, nên hai định lý không áp dụng nguyên văn. Các số trên là của một lần chạy đã nhúng trong notebook; muốn so các thuật toán cần nhiều hạt giống.
:::

::: application Tình huống 07.2 (Sarsa và Q-learning tuyến tính trên Flappy Bird)
**Bài toán.** Notebook Flappy Bird học điều khiển với $12$ biến liên tục, hai hành động, $\gamma=0{,}99$, lượt bị cắt khi chim qua $50$ ống. Giá trị hành động là hàm tuyến tính trên mã hóa bốn khối $x(s,a)=(\phi(s);e_a;\phi(s)\otimes e_a;1)$, với $\phi(s)\in\mathbb R^k$ là một họ đặc trưng trạng thái, nên $d=3k+3$. Lần chạy chính dùng Fourier đầy đủ bậc $3$ của bốn đại lượng dẫn xuất từ quan sát, $k=4^4=256$, $d=771$; $K=4\,000$ lượt; $\varepsilon$ giảm tuyến tính từ $1$ xuống $0{,}01$ trong $1\,200$ lượt đầu; $\alpha=0{,}5/\mathbb E\lVert x(S,A)\rVert^2$.

**Giả thiết bị vi phạm.**
- Q-learning học khác chính sách, và cả hai thuật toán bootstrap trên hàm có tham số dùng chung: đủ bộ ba bất ổn ở Q-learning.
- Các cột của mã hóa bốn khối không độc lập, nên điểm cố định TD không duy nhất (Nhận xét 07.33).
- Bước học hằng; với Sarsa, chính sách đổi theo $w$, nên Định lý 07.19 không áp dụng.

**Kết quả** (notebook Flappy Bird). Trong thử nghiệm sơ bộ với họ đa thức bậc tổng không quá $2$ của bốn đại lượng đó, $k=15$, $d=3\cdot15+3=48$, $\lVert w\rVert$ lớn nhất qua ba hạt giống là $1\,895{,}1$ với Q-learning và $15{,}1$ với Sarsa; cả hai qua $0$ ống. Lần chạy chính cho $\lVert w\rVert$ cuối $6{,}86$ với Q-learning và $5{,}08$ với Sarsa. Trên $100$ lượt kiểm tra, chính sách tham lam cuối qua trung bình $38{,}04$ ống với Sarsa và $28{,}86$ với Q-learning, so với $34{,}30$ của luật viết tay và $0{,}03$ của chính sách ngẫu nhiên.

**Giới hạn.** Muốn kết luận về ổn định, phải theo dõi $\lVert w\rVert$ theo lượt trên nhiều hạt giống; $6{,}86$ và $5{,}08$ là giá trị cuối của một lần chạy, và số ống cũng đến từ một lần huấn luyện.
:::

## Tóm tắt chương

- Hàm giá trị tuyến tính $\hat v(s,w)=w^\top x(s)$ có $\nabla_w\hat v=x(s)$; một cập nhật $w\leftarrow w+\alpha e\,x(s)$ đổi giá trị ở $s'$ một lượng $\alpha e\,x(s)^\top x(s')$; đặc trưng chỉ thị cho lại bảng tra (Định nghĩa 07.3, Mệnh đề 07.5, Hệ quả 07.4).
- Sai số giá trị $\overline{\mathrm{VE}}(w)=\sum_s\mu(s)[v_\pi(s)-\hat v(s,w)]^2$ dùng phân bố ghé theo lượt $\mu=\eta/\sum\eta$, $\eta=h+P_\pi^\top\eta$; cực tiểu là $w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu$; trên xe đua, $w_{\mathrm{MC}}=-\tfrac{96}{119}$ (Định nghĩa 07.6, 07.7, Mệnh đề 07.8).
- Monte Carlo gradient dùng mục tiêu $G_t$, không chệch và không chứa $w$, nên mỗi cập nhật là một bước gradient ngẫu nhiên của $\overline{\mathrm{VE}}$; với bước học Robbins–Monro, $w_k\to w_{\mathrm{MC}}$ (Mệnh đề 07.9, Định lý 07.12).
- TD(0) bán gradient dùng $Y_t=R_{t+1}+\gamma\hat v(S_{t+1},w)$ và bỏ đạo hàm qua mục tiêu; hướng trung bình là $\mathbf c-\mathbf Aw$, và điểm cố định $\mathbf Aw_{\mathrm{TD}}=\mathbf c$ là điểm cố định của $\Pi T_\pi$ (Định nghĩa 07.14, 07.17, Mệnh đề 07.18).
- Khi dữ liệu do chính $\pi$ sinh ra, $\mathbf A$ xác định dương và TD(0) bán gradient hội tụ về $w_{\mathrm{TD}}$; trên xe đua, $w_{\mathrm{TD}}=-\tfrac{36}{35}$ và $\overline{\mathrm{VE}}(w_{\mathrm{TD}})/\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{76}{75}$ (Định lý 07.19, Ví dụ 07.12).
- Sarsa và Q-learning bán gradient dùng $\hat q(s,a,w)=w^\top[e_a\otimes x(s)]$ với mục tiêu $R_{t+1}+\gamma\hat q(S_{t+1},A_{t+1},w)$ và $R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$; đặc trưng mức nóng chỉ cho $\pi_{\mathrm{ch}}$ hay $\pi_{\mathrm{nh}}$ làm chính sách tham lam, và điểm dừng nhất quán của Sarsa với $\varepsilon=\tfrac12$ là $w\approx(1{,}019;-0{,}885)$ (Ví dụ 07.13, 07.16).
- Trên mảnh hai trạng thái, chỉ cập nhật chuyển $s_1\to s_2$ nhân $w$ với $1+\alpha(2\gamma-1)$, phân kỳ khi $\gamma>\tfrac12$; xấp xỉ hàm, bootstrap và học khác chính sách cùng có mặt là bộ ba bất ổn (Mệnh đề 07.28, Định nghĩa 07.29).

Bài 08 thay hàm tuyến tính bằng mạng nơ-ron, giữ mục tiêu Q-learning nên vẫn chịu bộ ba bất ổn, và thêm bộ nhớ phát lại cùng mạng mục tiêu để cập nhật ổn định hơn.

**Câu hỏi ôn cuối chương.**

1. Bảng tra của Bài 05 là trường hợp riêng nào của hàm giá trị tuyến tính, và với bước học nào Monte Carlo gradient trùng Monte Carlo dạng bảng?
2. Vì sao Monte Carlo gradient là gradient ngẫu nhiên thật của $\overline{\mathrm{VE}}$, còn TD(0) bán gradient không là gradient của $\overline{\mathrm{VE}}$? TD(0) bán gradient tiến tới điểm nào?
3. Một tác tử học Q-learning với hàm tuyến tính trên các chuyển cũ do một chính sách khác sinh ra. Định lý nào của chương bảo đảm $w$ hội tụ?

::: solution Lời giải câu hỏi ôn cuối chương
1. Đặc trưng chỉ thị $x(s)=e_s$, $d=\lvert\mathcal S\rvert$ (Hệ quả 07.4). Với cùng bước học hằng, Monte Carlo gradient mọi lần ghé là biến thể mọi lần ghé của Thuật toán 05.9 với bước hằng.
2. Mục tiêu $G_t$ không chứa $w$, nên $[G_t-\hat v(S_t,w)]x(S_t)$ là $-\tfrac12$ gradient của $[G_t-\hat v(S_t,w)]^2$, và kỳ vọng của tổng một lượt là $-\tfrac12(\sum_s\eta(s))\nabla\overline{\mathrm{VE}}$ (Mệnh đề 07.9). Mục tiêu TD chứa $w$; cập nhật bỏ số hạng $-\gamma\delta_tx(S_{t+1})$, và hướng $\delta_tx(S_t)$ không là gradient của $\overline{\mathrm{VE}}$ (Định nghĩa 07.14). Với dữ liệu theo chính sách, nó tiến tới $w_{\mathrm{TD}}$, nghiệm của $\mathbf Aw=\mathbf c$ (Định lý 07.19).
3. Không định lý nào. Định lý 07.19 cần dữ liệu theo chính sách và chính sách cố định; ở đây có đủ ba yếu tố của Định nghĩa 07.29.
:::

## Bài tập củng cố

Các bài dùng xe đua của Ví dụ 07.2: $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ kết thúc, $\gamma=\tfrac12$; chậm ở Mát cho $1$ và ở lại Mát; nhanh ở Mát cho $2$, sang Mát hay Nóng với xác suất $\tfrac12$; chậm ở Nóng cho $1$, sang Mát hay Nóng với xác suất $\tfrac12$; nhanh ở Nóng cho $-10$ và vào Quá nhiệt. Dưới $\pi_{\mathrm{deu}}$: $v_\pi=(\tfrac{24}{17};-\tfrac{84}{17})$, $P_\pi=\bigl(\begin{smallmatrix}3/4&1/4\\1/4&1/4\end{smallmatrix}\bigr)$, $r_\pi=(\tfrac32;-\tfrac92)$, $h=(1;0)$. Mức nóng là $x(\mathrm M)=1$, $x(\mathrm N)=2$. Hai lượt:

| Lượt | Dãy | Lợi tức $(G_0,G_1,\dots)$ |
|---|---|---|
| lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(\tfrac74,-\tfrac12,-3,-10)$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(-\tfrac12,-3,-10)$ |

### Mức nhận biết

::: exercise Bài tập 07.1 (Ma trận đặc trưng và hàm tuyến tính theo tham số)
- (a) Viết ma trận đặc trưng $\Phi$, hàng Mát rồi hàng Nóng, cho ba đặc trưng: mức nóng; chỉ thị; gộp $x(\mathrm M)=x(\mathrm N)=1$.
- (b) Hàm nào là hàm giá trị tuyến tính theo một vector tham số, và với đặc trưng nào: $w\,x(s)$; $\max(0;w\,x(s))$; $w_1+w_2\,x(s)$; $w^2\,x(s)$?
- (c) Với đặc trưng chỉ thị và $\alpha=\tfrac12$, chạy TD(0) bán gradient trên lượt 1 từ $w=0$, và so với bảng TD(0) dạng bảng cùng bước học.
:::

::: hint
(b) Hàm tuyến tính phải viết được thành $w^\top x(s)$ với $x$ không phụ thuộc $w$; kiểm gradient theo $w$. (c) Dùng Hệ quả 07.16.
:::

::: solution
**Câu (a).** Mức nóng $\Phi=(1;2)$, cột đơn; chỉ thị $\Phi=\bigl(\begin{smallmatrix}1&0\\0&1\end{smallmatrix}\bigr)$; gộp $\Phi=(1;1)$.

**Câu (b).** $w\,x(s)$ tuyến tính với đặc trưng mức nóng. $w_1+w_2\,x(s)=(w_1;w_2)^\top(1;x(s))$ tuyến tính với đặc trưng $(1;x(s))$. $\max(0;w\,x(s))$ không tuyến tính: với $w<0$, hàm bằng $0$ và gradient bằng $0$, khác $x(s)$. $w^2x(s)$ không tuyến tính: gradient $2w\,x(s)$ phụ thuộc $w$.

**Câu (c).** Với $w=(w_{\mathrm M};w_{\mathrm N})$:

| $t$ | Chuyển | $Y_t$ | $\delta_t$ | $w$ mới |
|---:|---|---|---:|---|
| 0 | $\mathrm M\xrightarrow{2}\mathrm N$ | $2+\tfrac12\cdot0=2$ | $2$ | $(1;0)$ |
| 1 | $\mathrm N\xrightarrow{1}\mathrm M$ | $1+\tfrac12\cdot1=\tfrac32$ | $\tfrac32$ | $(1;\tfrac34)$ |
| 2 | $\mathrm M\xrightarrow{2}\mathrm N$ | $2+\tfrac12\cdot\tfrac34=\tfrac{19}8$ | $\tfrac{11}8$ | $(\tfrac{27}{16};\tfrac34)$ |
| 3 | $\mathrm N\xrightarrow{-10}\mathrm Q$ | $-10$ | $-\tfrac{43}4$ | $(\tfrac{27}{16};-\tfrac{37}8)$ |

Kết quả $(\tfrac{27}{16};-\tfrac{37}8)$ trùng bảng $V$ sau lượt 1 của Ví dụ 05.10.
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 07.2 (Phân bố ghé và sai số giá trị với hai cách cân)
- (a) Giải $\eta=h+P_\pi^\top\eta$; tính $\mu$ và độ dài lượt trung bình.
- (b) Với mức nóng, tính $\overline{\mathrm{VE}}(0)$, $w_{\mathrm{MC}}$ và $\overline{\mathrm{VE}}(w_{\mathrm{MC}})$.
- (c) Tìm $w$ cực tiểu $\tfrac12[v_\pi(\mathrm M)-w]^2+\tfrac12[v_\pi(\mathrm N)-2w]^2$, và tính $\overline{\mathrm{VE}}$ theo $\mu$ tại $w$ đó.
- (d) Giải thích vì sao Monte Carlo gradient lần ghé đầu tiên trên xe đua cân hai trạng thái theo $(\tfrac12;\tfrac12)$.
:::

::: hint
(c) Đạo hàm theo $w$ và cho bằng $0$. (d) Với lần ghé đầu tiên, mỗi lượt cho mỗi trạng thái tối đa một cập nhật; xét xác suất một lượt ghé Mát và ghé Nóng.
:::

::: solution
**Câu (a).** Từ $\eta(\mathrm N)=\tfrac14\eta(\mathrm M)+\tfrac14\eta(\mathrm N)$, $\eta(\mathrm N)=\tfrac13\eta(\mathrm M)$; thế vào $\eta(\mathrm M)=1+\tfrac34\eta(\mathrm M)+\tfrac14\eta(\mathrm N)$ được $\eta=(6;2)$. Độ dài trung bình $8$; $\mu=(\tfrac34;\tfrac14)$.

**Câu (b).** $\overline{\mathrm{VE}}(0)=\tfrac{2196}{289}\approx7{,}60$; $\Sigma_\mu=\tfrac74$, $z_\mu=-\tfrac{24}{17}$, $w_{\mathrm{MC}}=-\tfrac{96}{119}$; $\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{13068}{2023}\approx6{,}46$.

**Câu (c).** Đạo hàm: $-[v_\pi(\mathrm M)-w]-2[v_\pi(\mathrm N)-2w]=0$, nên $w=\tfrac{v_\pi(\mathrm M)+2v_\pi(\mathrm N)}5=\tfrac{24/17-168/17}5=-\tfrac{144}{85}\approx-1{,}694$. Tại đó $\overline{\mathrm{VE}}=\tfrac{56628}{7225}\approx7{,}84$, lớn hơn $6{,}46$.

**Câu (d).** Mọi lượt bắt đầu ở Mát, và chỉ kết thúc bằng lái nhanh ở Nóng, nên mọi lượt ghé cả hai trạng thái. Lần ghé đầu tiên cho mỗi lượt đúng một cập nhật ở mỗi trạng thái, nên trọng số tiệm cận bằng nhau, $(\tfrac12;\tfrac12)$, và điểm tới là nghiệm của (c), không phải $w_{\mathrm{MC}}$.
:::

::: exercise Bài tập 07.3 (Lần ghé đầu tiên và bước cuối ở Nóng)
- (a) Chạy Monte Carlo gradient lần ghé đầu tiên với mức nóng, $\alpha=\tfrac14$, trên lượt 1 và lượt 2 từ $w=0$; so với Ví dụ 07.7.
- (b) Chứng minh rằng ở chuyển $\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$, cả Monte Carlo gradient lẫn TD(0) bán gradient cập nhật $w\leftarrow(1-4\alpha)\,w-20\alpha$.
- (c) Suy ra rằng với $\alpha=\tfrac14$, Monte Carlo gradient mọi lần ghé và TD(0) bán gradient cho $w=-5$ sau mỗi lượt, và viết bước cuối khi $\alpha=\tfrac18$.
:::

::: hint
(b) Ở chuyển cuối, mục tiêu của cả hai phương pháp là $-10$, và $x(\mathrm N)=2$.
:::

::: solution
**Câu (a).**

| Lượt | $S_t$ | $G_t$ | $\hat v$ | $e$ | $w$ mới |
|---|---|---:|---:|---:|---|
| 1 | $\mathrm M$ | $\tfrac74$ | $0$ | $\tfrac74$ | $\tfrac7{16}$ |
| 1 | $\mathrm N$ | $-\tfrac12$ | $\tfrac78$ | $-\tfrac{11}8$ | $-\tfrac14$ |
| 2 | $\mathrm M$ | $-\tfrac12$ | $-\tfrac14$ | $-\tfrac14$ | $-\tfrac14+\tfrac14\cdot(-\tfrac14)=-\tfrac5{16}$ |
| 2 | $\mathrm N$ | $-10$ | $-\tfrac58$ | $-\tfrac{75}8$ | $-\tfrac5{16}+\tfrac14\cdot(-\tfrac{75}8)\cdot2=-5$ |

Lần ghé đầu tiên bỏ hai lần ghé ở lượt 1 và một lần ở lượt 2; lượt 1 kết thúc ở $-\tfrac14$ thay vì $-5$ vì lần ghé Nóng cuối bị bỏ, lượt 2 kết thúc ở $-5$ như Ví dụ 07.7.

**Câu (b).** $w\leftarrow w+\alpha\,(-10-2w)\cdot2=(1-4\alpha)\,w-20\alpha$.

**Câu (c).** Với $\alpha=\tfrac14$, $1-4\alpha=0$ và $w\leftarrow-5$, bất kể $w$ trước. Mọi lượt kết thúc bằng chuyển này, và cả hai thuật toán cập nhật ở đó; Monte Carlo lần ghé đầu tiên thì không, ở lượt 1 của câu (a). Với $\alpha=\tfrac18$, $w\leftarrow\tfrac w2-\tfrac52$.
:::

::: exercise Bài tập 07.4 (Điểm cố định với gộp trạng thái)
Với $x(\mathrm M)=x(\mathrm N)=1$:
- (a) tính $\mathbf A$, $\mathbf c$, $w_{\mathrm{TD}}$ và $w_{\mathrm{MC}}$;
- (b) tính $\overline{\mathrm{VE}}(w_{\mathrm{TD}})/\overline{\mathrm{VE}}(w_{\mathrm{MC}})$;
- (c) kiểm $\Pi\,T_\pi(\Phi w_{\mathrm{TD}})=\Phi w_{\mathrm{TD}}$.
:::

::: hint
Dùng Định nghĩa 07.17 và cách tính của Ví dụ 07.11; với $\Phi=(1;1)$, phép chiếu lấy trung bình theo $\mu$.
:::

::: solution
**Câu (a).** $(I-\gamma P_\pi)\Phi=(\tfrac58-\tfrac18;-\tfrac18+\tfrac78)=(\tfrac12;\tfrac34)$; $\mathbf A=\tfrac34\cdot\tfrac12+\tfrac14\cdot\tfrac34=\tfrac9{16}$; $\mathbf c=\tfrac34\cdot\tfrac32+\tfrac14\cdot(-\tfrac92)=0$; $w_{\mathrm{TD}}=0$. $\Sigma_\mu=1$, $z_\mu=\tfrac34\cdot\tfrac{24}{17}-\tfrac14\cdot\tfrac{84}{17}=-\tfrac3{17}$, $w_{\mathrm{MC}}=-\tfrac3{17}$.

**Câu (b).** $\overline{\mathrm{VE}}(0)=\tfrac{2196}{289}$, $\overline{\mathrm{VE}}(-\tfrac3{17})=\tfrac{2196}{289}-(\tfrac3{17})^2=\tfrac{2187}{289}$; tỉ số $\tfrac{2196}{2187}=\tfrac{244}{243}\approx1{,}004$.

**Câu (c).** $T_\pi(0)=r_\pi=(\tfrac32;-\tfrac92)$; chiếu: $\tfrac34\cdot\tfrac32+\tfrac14\cdot(-\tfrac92)=0$, đúng $w_{\mathrm{TD}}$.
:::

::: exercise Bài tập 07.5 (Sarsa và Q-learning trên cùng chuyển)
Đặc trưng $e_a\otimes x(s)$ với mức nóng; $\alpha=\tfrac14$.
- (a) Sau $t=1$ của lượt 1, $w=(\tfrac58;\tfrac12)$. Ở chuyển $t=2$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$ với $A_3=\mathrm{nh}$, tính mục tiêu và $w$ mới của Sarsa và của Q-learning.
- (b) Chứng minh rằng với đặc trưng này, khi $w_{\mathrm{ch}}\ne w_{\mathrm{nh}}$, chính sách tham lam là $\pi_{\mathrm{ch}}$ hay $\pi_{\mathrm{nh}}$.
- (c) Với đặc trưng chỉ thị cặp và $\alpha=\tfrac12$, chạy Q-learning bán gradient trên lượt 1 từ $w=0$, và so với Q-learning dạng bảng.
:::

::: hint
(a) $\hat q(\mathrm N,\cdot,w)=(2w_{\mathrm{ch}};2w_{\mathrm{nh}})$. (c) Dùng Hệ quả 07.22.
:::

::: solution
**Câu (a).** $\hat q(\mathrm N,\cdot)=(\tfrac54;1)$, $\hat q(\mathrm M,\mathrm{nh})=\tfrac12$. Sarsa: $Y_2=2+\tfrac12\cdot1=\tfrac52$, $\delta_2=2$, $w=(\tfrac58;1)$. Q-learning: $Y_2=2+\tfrac12\cdot\tfrac54=\tfrac{21}8$, $\delta_2=\tfrac{17}8$, $w=(\tfrac58;\tfrac{33}{32})$.

**Câu (b).** $\hat q(s,\mathrm{nh},w)-\hat q(s,\mathrm{ch},w)=x(s)\,(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ với $x(s)>0$, cùng dấu ở hai trạng thái.

**Câu (c).** Giá trị $\hat q$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$:

| $t$ | Cặp | $Y_t$ | Giá trị mới |
|---:|---|---|---|
| 0 | $(\mathrm M,\mathrm{nh})$ | $2+\tfrac12\max(0;0)=2$ | $0+\tfrac12\cdot2=1$ |
| 1 | $(\mathrm N,\mathrm{ch})$ | $1+\tfrac12\max(0;1)=\tfrac32$ | $0+\tfrac12\cdot\tfrac32=\tfrac34$ |
| 2 | $(\mathrm M,\mathrm{nh})$ | $2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$ | $1+\tfrac12(\tfrac{19}8-1)=\tfrac{27}{16}$ |
| 3 | $(\mathrm N,\mathrm{nh})$ | $-10$ | $0+\tfrac12\cdot(-10)=-5$ |

$\hat q=(0;\tfrac{27}{16};\tfrac34;-5)$, trùng bảng $Q$ sau lượt 1 của Ví dụ 06.14.
:::

### Mức vận dụng

::: exercise Bài tập 07.6 (Mảnh hai trạng thái theo và khác chính sách)
Mảnh hai trạng thái của Mệnh đề 07.28, $\alpha=\tfrac14$.
- (a) Viết hệ số nhân $w$ sau mỗi cập nhật theo $\gamma$.
- (b) Với $\gamma=\tfrac34$ và $w_0=1$, sau bao nhiêu cập nhật thì $w>10$?
- (c) Thêm chuyển $s_2\to$ kết thúc, phần thưởng $0$, cập nhật cùng tần suất với chuyển $s_1\to s_2$. Tính $\mathbf A$ của hướng trung bình và hệ số kỳ vọng mỗi cập nhật.
- (d) Nêu ba yếu tố của bộ ba bất ổn ở bản (b), và yếu tố nào mất ở bản (c).
:::

::: hint
(c) Mỗi chuyển góp $\tfrac12\,x(s)[x(s)-\gamma x(s')]$ vào $\mathbf A$, với $x=0$ ở trạng thái kết thúc; hướng trung bình là $-\mathbf Aw$ vì phần thưởng bằng $0$.
:::

::: solution
**Câu (a).** $1+\tfrac14(2\gamma-1)$; với $\gamma=\tfrac34$, $\tfrac98$.

**Câu (b).** $(\tfrac98)^{19}\approx9{,}37$, $(\tfrac98)^{20}\approx10{,}55$: cập nhật thứ $20$.

**Câu (c).** $\mathbf A=\tfrac12\cdot1\cdot(1-2\gamma)+\tfrac12\cdot2\cdot(2-0)=\tfrac12\bigl(1-\tfrac32\bigr)+2=\tfrac74>0$. Kỳ vọng mỗi cập nhật: $w\leftarrow(1-\alpha\mathbf A)\,w=(1-\tfrac7{16})\,w=\tfrac9{16}\,w$, nên $w\to0$.

**Câu (d).** Bản (b): xấp xỉ hàm (một $w$ cho hai trạng thái), bootstrap (mục tiêu $\gamma\cdot2w$), khác chính sách (chuyển ra khỏi $s_2$ không bao giờ được cập nhật). Bản (c) cập nhật đúng các chuyển mà chính sách sinh ra, nên mất yếu tố khác chính sách.

**Kiểm tra lại.** Với $\gamma=\tfrac12$, hệ số ở (a) bằng $1$: $w$ không đổi, đúng ngưỡng của Mệnh đề 07.28.
:::

<!-- note-topic-id: lec-07-topic-14 -->
<!-- note-collapsed -->
## Đọc thêm: Ma trận của TD theo lượt, sai số lợi tức và đặc trưng thường dùng

### Ma trận $\mathbf A$ với phân bố theo lượt

Mệnh đề sau xử lý cả các trạng thái có $\mu(s)=0$ và chứng minh Định lý 07.19(a); lập luận tổng cột giống lập luận cho nhiệm vụ tiếp diễn với phân bố dừng (Sutton và Barto 2018, tr. 206–207).

::: proposition Mệnh đề 07.31 ($\mathbf A$ xác định dương với phân bố theo lượt)
**Giả thiết.** Như Định nghĩa 07.6; các cột của $\Phi$ độc lập tuyến tính trên $\mathcal S_+=\{s:\mu(s)>0\}$.

**Kết luận.** $u^\top\mathbf Au>0$ với mọi $u\ne0$, trong đó $\mathbf A=\Phi^\top B\Phi$ và $B=D(I-\gamma P_\pi)$.
:::

::: proof Chứng minh
**Thu về $\mathcal S_+$.** Hàng $s$ của $B$ bằng $\mu(s)$ nhân hàng $s$ của $I-\gamma P_\pi$, nên bằng $0$ khi $s\notin\mathcal S_+$. Nếu $\bar s\in\mathcal S_+$ và $P_\pi(\bar s,s)>0$ thì $\eta(s)\ge\eta(\bar s)P_\pi(\bar s,s)>0$, nên $s\in\mathcal S_+$; vì vậy $B(\bar s,s)=-\gamma\mu(\bar s)P_\pi(\bar s,s)=0$ khi $\bar s\in\mathcal S_+$, $s\notin\mathcal S_+$. Với $y=\Phi u$ và $y_+$ là phần của $y$ trên $\mathcal S_+$, $u^\top\mathbf Au=y^\top By=y_+^\top B_{++}y_+$, với $B_{++}$ là khối của $B$ trên $\mathcal S_+$.

**Dấu và tổng hàng.** Với $s\in\mathcal S_+$, $B(s,s)=\mu(s)(1-\gamma P_\pi(s,s))>0$ và $B(s,s')=-\gamma\mu(s)P_\pi(s,s')\le0$ khi $s'\ne s$. Vì tổng mỗi hàng của $P_\pi$ không vượt $1$,

$$
\sum_{s'}B(s,s')=\mu(s)\Bigl(1-\gamma\sum_{s'}P_\pi(s,s')\Bigr)\ge(1-\gamma)\,\mu(s)>0 .
$$

**Tổng cột.** Từ $\eta=h+P_\pi^\top\eta$ và $\mu=\eta/\sum\eta$:

$$
\begin{aligned}
\sum_{\bar s}B(\bar s,s)&=\mu(s)-\gamma\sum_{\bar s}\mu(\bar s)P_\pi(\bar s,s)\\
&=\mu(s)-\gamma\,\frac{\eta(s)-h(s)}{\sum_{s'}\eta(s')}=(1-\gamma)\,\mu(s)+\gamma\,\frac{h(s)}{\sum_{s'}\eta(s')}\ge0 .
\end{aligned}
$$

Các tổng này chỉ chạy trên $\mathcal S_+$, vì $\mu(\bar s)=0$ ngoài $\mathcal S_+$.

**Chéo trội chặt.** $C=B_{++}+B_{++}^\top$ đối xứng, đường chéo dương, ngoài đường chéo không dương, và tổng hàng $s$ của $C$ là tổng hàng cộng tổng cột $s$ của $B_{++}$, dương. Do đó $C(s,s)>\sum_{s'\ne s}\lvert C(s,s')\rvert$. Với mọi $y_+$, dùng $\lvert y_sy_{s'}\rvert\le\tfrac12(y_s^2+y_{s'}^2)$:

$$
\begin{aligned}
y_+^\top Cy_+&\ge\sum_sC(s,s)\,y_s^2-\sum_{s\ne s'}\lvert C(s,s')\rvert\,\tfrac12\bigl(y_s^2+y_{s'}^2\bigr)\\
&=\sum_sy_s^2\Bigl(C(s,s)-\sum_{s'\ne s}\lvert C(s,s')\rvert\Bigr),
\end{aligned}
$$

dương khi $y_+\ne0$.

**Kết luận.** $u^\top\mathbf Au=\tfrac12\,y_+^\top Cy_+$. Với $u\ne0$, $y_+\ne0$ vì các cột của $\Phi$ độc lập trên $\mathcal S_+$, nên $u^\top\mathbf Au>0$. $\square$
:::

Trên xe đua, $B+B^\top=\bigl(\begin{smallmatrix}15/16&-1/8\\-1/8&7/16\end{smallmatrix}\bigr)$, tổng hàng $(\tfrac{13}{16};\tfrac5{16})$, bằng tổng hàng $(\tfrac38;\tfrac3{16})$ cộng tổng cột $(\tfrac7{16};\tfrac18)$ của $B$.

Bước tổng cột là chỗ dùng dữ liệu theo chính sách. Trên mảnh hai trạng thái của Mệnh đề 07.28, chỉ chuyển $s_1\to s_2$ được cập nhật: phân bố cập nhật dồn vào $s_1$, $B=\bigl(\begin{smallmatrix}1&-\gamma\\0&0\end{smallmatrix}\bigr)$, cột thứ hai có tổng $-\gamma<0$, và $\mathbf A=(1;2)^\top B(1;2)=1-2\gamma$, âm khi $\gamma>\tfrac12$.

### Giả thiết kỹ thuật của các định lý hội tụ

Định lý 07.12 và 07.19 được phát biểu cho $\mathcal S$ hữu hạn; chứng minh của chúng cần thêm các giả thiết kỹ thuật sau:

- **Nhiễu Markov.** Các chuyển trong một lượt phụ thuộc nhau, nên nhiễu của cập nhật không độc lập giữa các bước. Tsitsiklis và Van Roy (1997) xử lý điều đó bằng lý thuyết xấp xỉ ngẫu nhiên với nhiễu sinh bởi một chuỗi Markov.
- **Cập nhật trong lượt.** Ý chứng minh của Định lý 07.12 giữ $w$ cố định trong một lượt. Thuật toán 07.10 đổi $w$ sau mỗi lần ghé; với bước học $\alpha_k$ hằng trong lượt, sai khác giữa hai cách có bậc $\alpha_k^2$ nhân bình phương độ dài lượt, nên tổng theo $k$ hữu hạn khi $\sum_k\alpha_k^2<\infty$ và độ dài lượt có moment đủ cao.
- **Lượt bị cắt ngắn.** Thuật toán 07.10 bỏ lượt bị cắt. Nếu khả năng bị cắt phụ thuộc trạng thái, các lượt còn lại không cùng phân phối với lượt của $\pi$, và $\mu$ của dữ liệu khác $\mu$ của Định nghĩa 07.6. TD(0) bán gradient vẫn dùng mọi chuyển của lượt bị cắt, nhưng phân bố cập nhật cũng lệch khỏi $\mu$ khi giới hạn bước hay xảy ra.
- **Không gian liên tục.** Với trạng thái là vector thực, như Lunar Lander, $\mu$ là một độ đo và các tổng theo $s$ thành tích phân; $\Sigma_\mu$, $\mathbf A$ và $\mathbf c$ vẫn là các ma trận $d\times d$ và vector $d$ chiều, nhưng chứng minh tổng cột của Mệnh đề 07.31 không còn dùng được nguyên văn.

### Sai số lợi tức

Các lượt cho $G_t$, không cho $v_\pi(S_t)$, nên một thước đo tính được từ dữ liệu là trung bình của $[G_t-\hat v(S_t,w)]^2$ trên các bước, như $J_{\mathrm{kt}}$ của Tình huống 07.1. Bổ đề sau liên hệ thước đo đó với $\overline{\mathrm{VE}}$.

::: lemma Bổ đề 07.32 (Sai số lợi tức bằng sai số giá trị cộng phương sai)
**Giả thiết.** Như Mệnh đề 07.9; $\sigma^2(s)=\operatorname{Var}_\pi(G_t\mid S_t=s)$, không phụ thuộc $t$ theo tính Markov.

**Kết luận.**

$$
\frac{\mathbb E_\pi\bigl[\sum_{t=0}^{T-1}(G_t-\hat v(S_t,w))^2\bigr]}{\sum_s\eta(s)}=\overline{\mathrm{VE}}(w)+\sum_s\mu(s)\,\sigma^2(s).
$$
:::

::: proof Chứng minh
Với $S_t=s$, viết $G_t-\hat v(s,w)=[G_t-v_\pi(s)]+[v_\pi(s)-\hat v(s,w)]$. Lấy kỳ vọng có điều kiện của bình phương: số hạng chéo bằng $0$ vì $\mathbb E_\pi[G_t-v_\pi(s)\mid S_t=s]=0$ (Mệnh đề 07.9(a)), nên

$$
\mathbb E_\pi\bigl[(G_t-\hat v(s,w))^2\mid S_t=s\bigr]=\sigma^2(s)+\bigl[v_\pi(s)-\hat v(s,w)\bigr]^2 .
$$

Cộng theo $t$ như trong chứng minh Mệnh đề 07.9(b), số lần ghé trung bình của $s$ là $\eta(s)$; chia cho $\sum_s\eta(s)$ được kết luận. $\square$
:::

Số hạng phương sai không phụ thuộc $w$, nên cực tiểu sai số lợi tức và cực tiểu $\overline{\mathrm{VE}}$ là cùng một $w$; nghiệm Monte Carlo theo lô của Tình huống 07.1 là phiên bản mẫu của cực tiểu đó. Trên xe đua dưới $\pi_{\mathrm{deu}}$, giải phương trình cho moment bậc hai của lợi tức được $\sigma^2(\mathrm M)=\tfrac{108824}{28033}\approx3{,}88$ và $\sigma^2(\mathrm N)=\tfrac{810208}{28033}\approx28{,}90$, nên $\sum_s\mu(s)\sigma^2(s)\approx10{,}14$, và sai số lợi tức tại $w_{\mathrm{MC}}$ là $6{,}46+10{,}14\approx16{,}60$. Phần lớn sai số lợi tức là phương sai của $G_t$, không giảm được bằng cách đổi $w$; đó cũng là phương sai mà Monte Carlo gradient mang vào mỗi cập nhật.

### Đặc trưng thường dùng

Với trạng thái là vector $s=(s_1;\dots;s_k)$ đã chuẩn hóa về $[0,1]^k$, các họ đặc trưng thường dùng là (Sutton và Barto 2018, §9.5):

- **đa thức:** mỗi đặc trưng là một tích $\prod_js_j^{c_j}$ với các số mũ nguyên $0\le c_j\le n$, nên có $(n+1)^k$ đặc trưng, $3^k$ khi $n=2$; họ đa thức của notebook Flappy Bird giữ các tích có tổng số mũ $\sum_jc_j\le2$, với $k=4$ là $\binom62=15$ tích;
- **Fourier:** mỗi đặc trưng là $\cos(\pi\,c^\top s)$ với $c\in\{0,\dots,n\}^k$; notebook Lunar Lander giữ các $c$ có tối đa hai thành phần khác $0$ để số đặc trưng tăng theo bình phương của $k$ thay vì theo lũy thừa;
- **mã hóa ô xếp:** chia không gian bằng nhiều lưới lệch nhau, mỗi lưới góp một đặc trưng nhị phân bằng $1$ ở ô chứa $s$; với $n$ lưới, $\lVert x(s)\rVert^2=n$ ở mọi $s$, nên bước học $\alpha=c/n$ theo Nhận xét 07.11; bộ điều khiển bộ nhớ của Mục 1.3 dùng $32$ lưới;
- **gộp trạng thái:** mã hóa ô xếp với một lưới, như Ví dụ 07.3 và Ví dụ 9.1 của Sutton và Barto.

::: remark Nhận xét 07.33 (Mã hóa bốn khối không đủ hạng cột)
Với hai hành động, notebook Flappy Bird dùng $x(s,a)=(\phi(s);e_a;\phi(s)\otimes e_a;1)\in\mathbb R^{3k+3}$. Khối thứ ba xếp xen kẽ theo hành động; nó khác $e_a\otimes\phi(s)$ của Định nghĩa 07.21 chỉ ở thứ tự thành phần của $w$. Các cột của ma trận đặc trưng cặp không độc lập:

- khối $e_a$ có hai thành phần với tổng bằng $1$ ở mọi cặp, bằng khối hằng; vector $u$ có $+1$ ở hai thành phần $e_a$, $-1$ ở thành phần hằng, $0$ ở chỗ khác cho $x(s,a)^\top u=0$ với mọi $(s,a)$;
- với mỗi $i$, thành phần $\phi_i(s)$ bằng tổng hai thành phần ứng với $\phi_i(s)$ trong $\phi(s)\otimes e_a$, cho thêm $k$ vector như vậy.

Hạng không vượt $3k+3-(k+1)=2k+2$, nên $\mathbf A$ suy biến và điểm cố định TD không duy nhất. Mỗi cập nhật là một bội của $x(S_t,A_t)$, trực giao với các vector $u$ trên, nên thành phần của $w$ theo các hướng đó giữ giá trị ban đầu; với $w_0=0$, chúng bằng $0$ và không ảnh hưởng $\hat q$. Giả thiết về hạng của Định lý 07.19 vẫn không thỏa, nên định lý không áp dụng nguyên văn. Đặc trưng $e_a\otimes x(s)$ của Định nghĩa 07.21 đủ hạng khi các cột của $\Phi$ độc lập.
:::

### Hai phản ví dụ khác

::: remark Nhận xét 07.34 (Phản ví dụ Baird và phản ví dụ Tsitsiklis–Van Roy)
- **Baird** (Sutton và Barto 2018, tr. 261–262). Bảy trạng thái, tám tham số: sáu trạng thái có $\hat v=2w_i+w_8$, trạng thái thứ bảy có $\hat v=w_7+2w_8$; mọi phần thưởng bằng $0$, nên $w=0$ cho đúng $v_\pi=0$; $\gamma=0{,}99$. Hành vi $b$ chọn hành động đứt nét, tới một trong sáu trạng thái trên, với xác suất $\tfrac67$; chính sách đích $\pi$ luôn chọn hành động liền nét, tới trạng thái thứ bảy. TD(0) bán gradient khác chính sách, nhân $\delta_t$ với $\rho_t$ (Định nghĩa 06.27), làm $w$ phân kỳ với mọi $\alpha>0$, kể cả khi mọi trạng thái được cập nhật đồng thời bằng mục tiêu kỳ vọng, không có ngẫu nhiên.
- **Tsitsiklis và Van Roy** (Sutton và Barto 2018, Ví dụ 11.1, tr. 263). Mảnh $w\to2w$ thêm một trạng thái kết thúc: từ trạng thái $2w$, xác suất $\varepsilon$ tới kết thúc và $1-\varepsilon$ ở lại; mọi phần thưởng bằng $0$. Nếu mỗi bước chọn $w_{k+1}$ cực tiểu tổng bình phương, không cân theo $\mu$, giữa $\hat v(s,w)$ và mục tiêu kỳ vọng một bước tính bằng $w_k$, thì $w_{k+1}=\tfrac{6-4\varepsilon}5\,\gamma\,w_k$, phân kỳ khi $\gamma>\tfrac5{6-4\varepsilon}$ và $w_0\ne0$. Mỗi bước giải đúng một bài toán bình phương tối thiểu, nhưng phân bố cân không phải phân bố theo chính sách.

Các phương pháp xấp xỉ không ngoại suy từ các mục tiêu đã thấy, như láng giềng gần nhất và hồi quy có trọng số cục bộ, ổn định cả khi học khác chính sách; mã hóa ô xếp và mạng nơ-ron không thuộc nhóm đó (Sutton và Barto 2018, tr. 264).
:::

<!-- note-topic-id: lec-07-topic-18 -->
## Hướng dẫn đọc thêm và tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018). *Reinforcement Learning: An Introduction*, ấn bản 2. MIT Press: §9.1–9.4 cho Mục 1–3 (phân bố ghé (9.2)–(9.3), sai số giá trị (9.1), Monte Carlo gradient tr. 202, điểm cố định TD và cận (9.14) tr. 206–208); §9.5–9.6 cho đặc trưng và bước học (9.19); §9.8 cho LSTD; §10.1 cho Mục 4; §11.1–11.3 và §11.7 cho Mục 5; §16.2, 16.4, 16.5 cho các ứng dụng ở Mục 1.3.
- Tsitsiklis, J. N. và Van Roy, B. (1997). An analysis of temporal-difference learning with function approximation. *IEEE Transactions on Automatic Control* 42(5): 674–690. Hội tụ của TD tuyến tính theo chính sách (dẫn qua Sutton và Barto 2018, tr. 206–208).
- Szepesvári, C. (2010). *Algorithms for Reinforcement Learning*. Morgan & Claypool: §4.3.2 cho kết quả về Q-learning tuyến tính của Melo, F. S., Meyn, S. P. và Ribeiro, M. I. (2008), An analysis of reinforcement learning with function approximation, *ICML*.
- Bertsekas, D. P. và Tsitsiklis, J. N. (1996). *Neuro-Dynamic Programming*. Athena Scientific. Cận sai số cho bài toán theo lượt (dẫn qua Sutton và Barto 2018, tr. 208).
- Gordon, G. J. (1996), Chattering in SARSA(λ), và (2001), Reinforcement learning with function approximation converges to a region, *NIPS* 13 (qua Sutton và Barto 2018, tr. 254, 256); Perkins, T. J. và Precup, D. (2003), A convergent form of approximate policy iteration, *NIPS* 15 (qua Szepesvári 2010, tr. 67); Maei, H. R., Szepesvári, C., Bhatnagar, S. và Sutton, R. S. (2010), Toward off-policy learning control with function approximation, *ICML* (qua Szepesvári 2010, tr. 59).
- Samuel, A. L. (1959). Some studies in machine learning using the game of checkers. *IBM Journal of Research and Development* 3(3): 210–229.
- İpek, E., Mutlu, O., Martínez, J. F. và Caruana, R. (2008). Self-optimizing memory controllers: a reinforcement learning approach. *ISCA*.
- Bellemare, M. G., Naddaf, Y., Veness, J. và Bowling, M. (2013). The Arcade Learning Environment: an evaluation platform for general agents. *Journal of Artificial Intelligence Research* 47: 253–279.
- Klein, D. và Abbeel, P. (bài giảng trực tuyến), *CS188: Introduction to Artificial Intelligence*, University of California, Berkeley: xe đua.
- Tạ Việt Cường (2026). *Lecture 07: Hàm xấp xỉ trong Reinforcement Learning*, bài giảng gốc (2025–2026), trang 1–45: phạm vi và thứ tự các mục.
- Hai notebook thực hành: `thuc-hanh-lunarlander-xap-xi-tuyen-tinh.ipynb` (Lunar Lander, Ví dụ 07.1, Tình huống 07.1) và `thuc-hanh-flappybird-dieu-khien-tuyen-tinh.ipynb` (Flappy Bird, Tình huống 07.2); mọi số liệu thực hành lấy từ hai notebook này.
