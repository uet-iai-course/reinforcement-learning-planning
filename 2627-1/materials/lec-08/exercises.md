# Bài tập Bài 08 — Mạng Q sâu (DQN)

Tệp gồm bốn bài, Bài tập 08.7–08.10, lấy từ bài tập các chương 2, 9 và 11 của Sutton và Barto (2018), *Reinforcement Learning: An Introduction*, ấn bản 2; số trang là trang in của sách. Số hiệu nối tiếp Bài tập 08.1–08.6 ở mục "Bài tập củng cố" của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-08/lecture-note.md&deck=lecture-08-deep-q-learning.html); sáu bài đó dựng trên xe đua và mảnh hai trạng thái, giữ số hiệu và lời giải trong ghi chú, và không chép lại ở đây. Tệp không có bài mức nhận biết; bài mức này là Bài tập 08.1 của ghi chú. Các bài của tệp xếp theo hai mức: tính toán hoặc chứng minh (08.7–08.9); vận dụng vào bài toán Học tăng cường (08.10). Bài tập 08.8 dùng đạo hàm của hàm logistic tính ở Bài tập 08.7. Bảng dưới xếp bài của tệp này và bài của ghi chú theo mạch của bộ trang chiếu; bài của ghi chú đứng sau chữ "ghi chú".

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 1. Mở đầu | [Mở phần](lecture-08-deep-q-learning.html#/1/1) | — |
| 2. Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến | [Mở phần](lecture-08-deep-q-learning.html#/2/1) | 08.7, 08.8; ghi chú: 08.1, 08.2, 08.3 |
| 3. DQN: bộ nhớ phát lại và mạng mục tiêu | [Mở phần](lecture-08-deep-q-learning.html#/3/1) | 08.10; ghi chú: 08.4 |
| 4. Bộ tối ưu thích nghi | [Mở phần](lecture-08-deep-q-learning.html#/4/1) | 08.9; ghi chú: 08.5 |
| 5. Tiền xử lý quan sát Atari | [Mở phần](lecture-08-deep-q-learning.html#/5/1) | ghi chú: 08.6 |
| 6. Tổng kết | [Mở phần](lecture-08-deep-q-learning.html#/6/1) | — |

## Hướng dẫn và ký hiệu

Ký hiệu, giả thiết và số hiệu theo ghi chú bài giảng Bài 08. Một lượt kết thúc tại thời điểm $T$; lợi tức là $G_t=R_{t+1}+\gamma G_{t+1}$ với $G_T=0$, và giá trị ở trạng thái kết thúc bằng $0$. Số thập phân viết với dấu phẩy.

Các định nghĩa dùng trong tệp:

- **Mạng Q** (Định nghĩa 08.2): hàm có tham số $\theta\in\mathbb R^d$ cho mỗi quan sát $o$ và hành động $a$ một giá trị $Q_\theta(o,a)$, khả vi theo $\theta$; vector giá trị hành động là $\mathbf q_\theta(o)=(Q_\theta(o,a))_{a\in\mathcal A}$. Mạng không tầng ẩn $Q_\theta(o,a)=\theta_a^\top x(o)$, với $x(o)$ cố định, là hàm tuyến tính $\hat q(s,a,w)$ của Bài 07 với $w=\theta$ (Hệ quả 08.3).
- **Hàm mất mát TD** (Định nghĩa 08.4, Mệnh đề 08.5): trên một lô $B$ gồm $\lvert B\rvert$ mẫu chuyển $(O_i,A_i,R_i,O'_i,Z_i)$,
  $$
  L_B(\theta)=\frac1{2\lvert B\rvert}\sum_{i\in B}\bigl(\operatorname{sg}(y_i)-q_i\bigr)^2,
  $$
  với mục tiêu $y_i=R_i+\gamma(1-Z_i)\max_{a'}Q_\theta(O'_i,a')$, dự đoán $q_i=Q_\theta(O_i,A_i)$ và sai số TD $\delta_i=y_i-q_i$. Phép dừng gradient $\operatorname{sg}$ giữ nguyên giá trị và có đạo hàm bằng $0$, nên mục tiêu được giữ như hằng khi lấy gradient, và bước gradient với bước học $\alpha>0$ là $\theta\leftarrow\theta+\tfrac{\alpha}{\lvert B\rvert}\sum_i\delta_i\,\nabla_\theta q_i$.
- **Quy tắc gradient (9.7)** của Sutton và Barto (§9.3, tr. 202): với hàm giá trị $\hat v(s,w)$ khả vi theo $w\in\mathbb R^d$ và mục tiêu cập nhật $Y_t$,
  $$
  \begin{aligned}w_{t+1}&=w_t+\alpha\bigl[Y_t-\hat v(S_t,w_t)\bigr]\\&\quad\times\nabla\hat v(S_t,w_t).\end{aligned}
  $$
  Sutton và Barto viết $U_t$ cho $Y_t$. Khi $Y_t$ chứa $w_t$, như mục tiêu TD, $Y_t$ được giữ như hằng: đó là cập nhật bán gradient (Định nghĩa 07.14). Ở mạng Q, $\theta$ đóng vai $w$ và $Q_\theta(O_i,A_i)$ đóng vai $\hat v(S_t,w)$; với $\lvert B\rvert=1$, bước gradient trên $L_B$ là quy tắc (9.7) với $Y_t=y_i$.
- **Chính sách hành vi** $b$ chọn các hành động sinh dữ liệu; **chính sách đích** $\pi$ là chính sách mà mục tiêu cập nhật ước lượng giá trị (Định nghĩa 06.20). **Tỉ số lấy mẫu quan trọng** (importance sampling ratio) một bước là $\rho_t=\pi(A_t\mid S_t)/b(A_t\mid S_t)$ (Định nghĩa 06.27); tích của nó trên các bước $t,\dots,h$ là $\rho_{t:h}$ (Sutton và Barto, (7.10)). Chữ $\rho$ ở đây khác hệ số suy giảm $\rho$ của RMSProp.
- **Adam** (Định nghĩa 08.18): ở bước tối ưu thứ $k_{\mathrm{opt}}$, với gradient $g$ và $m=\nu=0$ trước bước đầu, $m\leftarrow\beta_1m+(1-\beta_1)g$, $\nu\leftarrow\beta_2\nu+(1-\beta_2)g^2$, $\hat m=m/(1-\beta_1^{k_{\mathrm{opt}}})$, $\hat\nu=\nu/(1-\beta_2^{k_{\mathrm{opt}}})$ và $\theta\leftarrow\theta-\alpha\,\hat m/(\sqrt{\hat\nu}+\epsilon_{\mathrm{opt}})$, với bình phương, căn và phép chia lấy theo từng tọa độ; phép chia cho $1-\beta_1^{k_{\mathrm{opt}}}$ là hiệu chỉnh độ chệch (bias correction). Trung bình trượt của $g^2$ viết là $\nu$ để khỏi trùng hàm giá trị $\hat v(s,w)$.
- **Tiêu chí phần thưởng trung bình** (average reward; Sutton và Barto, §10.3, tr. 249–250), dùng ở Bài tập 08.10. Trong bài toán liên tục, tương tác không có bước cuối và không chiết khấu. Phần thưởng trung bình $r(\pi)$ là giới hạn của $\tfrac1h\sum_{t=1}^h\mathbb E_\pi[R_t]$ khi $h\to\infty$. Lợi tức vi phân (differential return) trừ $r(\pi)$ khỏi mọi phần thưởng, $G_t=\sum_{k\ge1}\bigl(R_{t+k}-r(\pi)\bigr)$, và giá trị vi phân là $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$. Vì $r(\pi)$ chưa biết, thuật toán dùng ước lượng $\bar R_t$ có tại thời điểm $t$, cập nhật bằng một quy tắc riêng mà bài tập không cần đến.

Hai bài giữ ký hiệu của Sutton và Barto ở các chỗ sau.

- Bài tập 08.9 xét bài toán máy đánh bạc nhiều tay (multi-armed bandit) của Sutton và Barto, Chương 2: $R_n$ là phần thưởng thứ $n$ nhận được khi chọn một hành động cố định, $Q_n$ là ước lượng giá trị của hành động đó trước khi xử lý $R_n$, $\alpha$ là bước học hằng. $Q_n$ là một số, không phải mạng Q. Trong bài này, $\beta_n$ với $n=1,2,\dots$ chỉ bước học (2.8) ở lần cập nhật thứ $n$; hệ số suy giảm thứ nhất của Adam được gọi bằng lời, không viết $\beta_1$.
- Bài tập 08.10 xét bài toán dự đoán: $S_t$, $A_t$, $R_{t+1}$ là trạng thái, hành động, phần thưởng; hàm giá trị xấp xỉ $\hat v(s,w)$ khả vi theo $w\in\mathbb R^d$, với $\hat v(s,w)=0$ khi $s$ là trạng thái kết thúc; $w$ đóng vai của $\theta$ trong ghi chú.

## Mức tính toán hoặc chứng minh

### Bài tập 08.7. Quy tắc học của một nơ-ron logistic

**Mức độ:** tính toán. Mục tiêu học tập 1 của ghi chú; mạch 2: thừa số $\nabla_\theta q_i$ trong bước gradient của hàm mất mát TD (Mệnh đề 08.5) khi đầu ra của mạng Q đi qua một nơ-ron logistic.

**Nguồn:** Sutton và Barto (2018), Bài tập 9.7, §9.12, tr. 237; quy tắc (9.7) ở §9.3, tr. 202; đơn vị bán tuyến tính và hàm logistic ở §9.7, tr. 224.

::: exercise Bài tập 08.7 (Quy tắc học của một nơ-ron logistic)
Một trong những mạng nơ-ron đơn giản nhất gồm một đơn vị bán tuyến tính (semi-linear unit) với hàm logistic. Đơn vị nhận vector đặc trưng $x(s)\in\mathbb R^d$ của trạng thái $s$, tính tổng có trọng số $z=w^\top x(s)$ và trả
$$
\begin{aligned}\hat v(s,w)&=\sigma\bigl(w^\top x(s)\bigr),\\ \sigma(z)&=\frac1{1+e^{-z}}.\end{aligned}
$$
Hàm giá trị dạng này hay gặp ở trò chơi kết thúc bằng thắng hoặc thua: phần thưởng bằng $1$ khi thắng và $0$ ở mọi bước khác, $\gamma=1$, nên giá trị của một trạng thái là xác suất thắng từ trạng thái đó. Quy tắc gradient (9.7) là
$$
\begin{aligned}w_{t+1}&=w_t+\alpha\bigl[Y_t-\hat v(S_t,w_t)\bigr]\\&\quad\times\nabla\hat v(S_t,w_t),\end{aligned}
$$
với mục tiêu $Y_t$ giữ như hằng khi lấy gradient.

- (a) Chứng minh $\sigma'(z)=\sigma(z)\bigl(1-\sigma(z)\bigr)$ và tính $\nabla\hat v(s,w)$.
- (b) Từ (9.7), viết quy tắc học cho đơn vị này sao cho không còn ký hiệu gradient, ở dạng vector và theo từng tọa độ $w_j$.
:::

::: hint Gợi ý Bài tập 08.7
Với (a), viết $1-\sigma(z)=e^{-z}/(1+e^{-z})$ và dùng quy tắc dây chuyền qua $z=w^\top x(s)$, với $\partial z/\partial w_j=x_j(s)$.
:::

::: solution Lời giải Bài tập 08.7
**Câu (a).** Đạo hàm $\sigma(z)=(1+e^{-z})^{-1}$ theo $z$:
$$
\begin{aligned}
\sigma'(z)&=\frac{e^{-z}}{(1+e^{-z})^2}\\
&=\frac1{1+e^{-z}}\cdot\frac{e^{-z}}{1+e^{-z}}\\
&=\sigma(z)\bigl(1-\sigma(z)\bigr).
\end{aligned}
$$
Với $z=w^\top x(s)$, $\partial z/\partial w_j=x_j(s)$, nên theo quy tắc dây chuyền, với $\hat v=\hat v(s,w)$,
$$
\nabla\hat v(s,w)=\hat v\,(1-\hat v)\,x(s).
$$
Hệ số $\hat v(1-\hat v)$ đạt cực đại $\tfrac14$ tại $\hat v=\tfrac12$ và tiến về $0$ khi $\hat v$ tiến về $0$ hay $1$.

**Câu (b).** Thế $\nabla\hat v(S_t,w_t)$ của (a) vào (9.7), với $\hat v_t=\hat v(S_t,w_t)=1/\bigl(1+e^{-w_t^\top x(S_t)}\bigr)$:
$$
\begin{aligned}w_{t+1}&=w_t+\alpha\bigl[Y_t-\hat v_t\bigr]\\&\quad\times\hat v_t\bigl(1-\hat v_t\bigr)\,x(S_t).\end{aligned}
$$
Theo từng tọa độ, với $j=1,\dots,d$,
$$
\begin{aligned}w_{t+1,j}&=w_{t,j}+\alpha\bigl[Y_t-\hat v_t\bigr]\\&\quad\times\hat v_t\bigl(1-\hat v_t\bigr)\,x_j(S_t).\end{aligned}
$$
Thuật toán dùng quy tắc này với mục tiêu Monte Carlo $Y_t=G_t\in\{0;1\}$, hay với mục tiêu TD $Y_t=R_{t+1}+\hat v(S_{t+1},w_t)$, giữ như hằng. So với hàm tuyến tính của Bài 07, bước có thêm thừa số $\hat v_t(1-\hat v_t)$: khi đơn vị bão hòa ($\hat v_t$ gần $0$ hay $1$), bước gần $0$ dù sai số $Y_t-\hat v_t$ lớn.

*Liên hệ với mạng Q.* Nếu đầu ra của mạng Q là $Q_\theta(o,a)=\sigma(\theta_a^\top x(o))$, thì theo (a), $\nabla_\theta q_i$ có khối $A_i$ bằng $q_i(1-q_i)\,x(O_i)$ và các khối khác bằng $0$; bước của Mệnh đề 08.5 là
$$
\begin{aligned}\theta_a\leftarrow\theta_a&+\frac{\alpha}{\lvert B\rvert}\sum_{i:\,A_i=a}\delta_i\\&\times q_i(1-q_i)\,x(O_i).\end{aligned}
$$

**Kiểm tra lại.** Tính đạo hàm theo cách thứ hai, bằng sai phân hai phía tại $z=0$ với bước $0{,}01$: $\sigma(0{,}01)\approx0{,}502500$, $\sigma(-0{,}01)\approx0{,}497500$, nên
$$
\frac{\sigma(0{,}01)-\sigma(-0{,}01)}{0{,}02}\approx0{,}2500,
$$
khớp $\sigma(0)(1-\sigma(0))=\tfrac12\cdot\tfrac12=\tfrac14$ của (a). Hai lỗi thường gặp:

- bỏ thừa số $\hat v_t(1-\hat v_t)$: với $x(S_t)=(1;2)$, $w_t=(0;0)$, $Y_t=1$, ta có $\hat v_t=\tfrac12$, bước đúng là $\alpha\cdot\tfrac12\cdot\tfrac14\,(1;2)=\tfrac\alpha8\,(1;2)$, còn bước sai là $\tfrac\alpha2(1;2)$, gấp bốn lần;
- với mục tiêu TD, lấy gradient qua $\hat v(S_{t+1},w_t)$ biến hướng $\hat v_t(1-\hat v_t)\,x(S_t)$ thành $\hat v_t(1-\hat v_t)\,x(S_t)-\hat v_{t+1}(1-\hat v_{t+1})\,x(S_{t+1})$, với $\hat v_{t+1}=\hat v(S_{t+1},w_t)$; cập nhật khi đó không còn là bán gradient.
:::

### Bài tập 08.8. Hàm mất mát entropy chéo cho nơ-ron logistic

**Mức độ:** tính toán. Mục tiêu học tập 1 của ghi chú; mạch 2: hàm mất mát TD (Định nghĩa 08.4) là một lựa chọn hàm mất mát. Đổi hàm mất mát thì đổi hệ số nhân với sai số trong bước gradient, như bài này so với Bài tập 08.7.

**Nguồn:** Sutton và Barto (2018), Bài tập 9.8, §9.12, tr. 237; (9.4), (9.5) ở §9.3, tr. 201; (9.7) ở §9.3, tr. 202.

::: exercise Bài tập 08.8 (Hàm mất mát entropy chéo cho nơ-ron logistic)
Xét đơn vị logistic của Bài tập 08.7: $\hat v(s,w)=\sigma(w^\top x(s))$, $\sigma(z)=1/(1+e^{-z})$, với giá trị thật $v_\pi(s)\in[0,1]$ là xác suất thắng. Ở §9.3, Sutton và Barto dẫn (9.7) qua hai bước. Bước thứ nhất là bước gradient ngẫu nhiên trên sai số bình phương của một mẫu, (9.4)–(9.5):
$$
\begin{aligned}
w_{t+1}&=w_t-\tfrac12\alpha\nabla\bigl[v_\pi(S_t)\\
&\qquad\qquad-\hat v(S_t,w_t)\bigr]^2\\
&=w_t+\alpha\bigl[v_\pi(S_t)\\
&\qquad\qquad-\hat v(S_t,w_t)\bigr]\\
&\quad\times\nabla\hat v(S_t,w_t).
\end{aligned}
$$
Bước thứ hai thay $v_\pi(S_t)$, chưa biết, bằng mục tiêu $Y_t$, được (9.7). Với đơn vị logistic, sai số bình phương có thể không phải thước đo phù hợp; thước đo phù hợp hơn là hàm mất mát entropy chéo (cross-entropy loss) của mục tiêu $u\in[0,1]$ và dự đoán $p\in(0,1)$:
$$
\begin{aligned}\ell(u,p)&=-u\ln p\\&\quad-(1-u)\ln(1-p).\end{aligned}
$$

- (a) Làm lại phép dẫn của §9.3 với $\ell\bigl(v_\pi(S_t),\hat v(S_t,w_t)\bigr)$ thay cho sai số bình phương $\bigl[v_\pi(S_t)-\hat v(S_t,w_t)\bigr]^2$ trong (9.4), giữ hệ số $-\tfrac12\alpha$, tới một dạng tường minh không còn ký hiệu gradient hay logarit.
- (b) So sánh độ phức tạp của dạng cuối ở (a) với dạng ở Bài tập 08.7.
:::

::: hint Gợi ý Bài tập 08.8
Lấy đạo hàm theo $z=w^\top x(S_t)$ trước. Dùng $\tfrac{d}{dz}\ln\sigma(z)=1-\sigma(z)$ và $\tfrac{d}{dz}\ln\bigl(1-\sigma(z)\bigr)=-\sigma(z)$, suy từ $\sigma'=\sigma(1-\sigma)$ của Bài tập 08.7.
:::

::: solution Lời giải Bài tập 08.8
**Câu (a).** *Đạo hàm theo $z$.* Viết $p=\sigma(z)$ với $z=w^\top x(S_t)$ và $u=v_\pi(S_t)$. Theo Bài tập 08.7, $\sigma'=\sigma(1-\sigma)$; chia $\sigma'$ cho $\sigma$ và cho $1-\sigma$ được
$$
\begin{aligned}
\frac{d}{dz}\ln\sigma(z)&=1-\sigma(z),\\
\frac{d}{dz}\ln\bigl(1-\sigma(z)\bigr)&=-\sigma(z).
\end{aligned}
$$
Do đó
$$
\begin{aligned}
\frac{d\ell}{dz}&=-\bigl[u\,(1-\sigma(z))\\
&\qquad-(1-u)\,\sigma(z)\bigr]\\
&=\sigma(z)-u.
\end{aligned}
$$

*Gradient theo $w$.* Viết $\ell_t(w)=\ell\bigl(u,\hat v(S_t,w)\bigr)$. Vì $\partial z/\partial w_j=x_j(S_t)$,
$$
\begin{aligned}\nabla_w\,\ell_t(w)&=\bigl[\hat v(S_t,w)-u\bigr]\\&\quad\times x(S_t).\end{aligned}
$$

*Bước gradient ngẫu nhiên.* Thay sai số bình phương trong (9.4) bằng $\ell$ và giữ hệ số $-\tfrac12\alpha$, bước là $w_{t+1}=w_t-\tfrac12\alpha\nabla_w\ell_t(w_t)$. Hệ số $\tfrac12$ của (9.4) được giữ theo đề; nó chỉ đổi độ dài bước như thay $\alpha$ bằng $\tfrac\alpha2$. Bỏ hệ số này thì bước entropy chéo gấp đôi, và tỉ số ở câu (b) là $1/\bigl(\hat v_t(1-\hat v_t)\bigr)\approx56{,}6$. Mục tiêu $u=v_\pi(S_t)$ không phụ thuộc $w$, nên
$$
\begin{aligned}w_{t+1}&=w_t+\tfrac\alpha2\bigl[v_\pi(S_t)\\&\qquad-\hat v(S_t,w_t)\bigr]\,x(S_t).\end{aligned}
$$

*Thay giá trị thật bằng mục tiêu.* Như bước từ (9.5) sang (9.7), thay $v_\pi(S_t)$ bằng $Y_t\in[0,1]$, giữ như hằng. Với $\hat v_t=1/\bigl(1+e^{-w_t^\top x(S_t)}\bigr)$, dạng tường minh là
$$
w_{t+1}=w_t+\tfrac\alpha2\bigl[Y_t-\hat v_t\bigr]\,x(S_t),
$$
tức $w_{t+1,j}=w_{t,j}+\tfrac\alpha2\,[Y_t-\hat v_t]\,x_j(S_t)$ với $j=1,\dots,d$. Trong trò chơi thắng–thua, mục tiêu Monte Carlo $G_t$ thuộc $\{0;1\}$. Mục tiêu TD $R_{t+1}+\hat v(S_{t+1},w_t)$ bằng $\hat v(S_{t+1},w_t)\in(0,1)$ trước bước cuối và bằng $R_T\in\{0;1\}$ ở bước cuối. Cả hai mục tiêu nằm trong $[0,1]$, nên $\ell$ xác định.

**Câu (b).** Dạng cuối đơn giản hơn: nó không có thừa số $\hat v_t(1-\hat v_t)$ của Bài tập 08.7 và có cùng hình thức với quy tắc của hàm tuyến tính ở Bài 07, chỉ khác ở chỗ dự đoán là $\sigma(w_t^\top x(S_t))$. Hai bước cùng hướng $x(S_t)$ và cùng dấu với sai số; bước entropy chéo dài gấp $1/\bigl(2\hat v_t(1-\hat v_t)\bigr)\ge2$ lần. Với $x(S_t)=(1;2)$, $w_t=(0;2)$ và $Y_t=0$: $z=4$, $\hat v_t\approx0{,}982$, $\hat v_t(1-\hat v_t)\approx0{,}0177$. Hệ số của $x(S_t)$ là $\alpha\cdot(-0{,}982)\cdot0{,}0177\approx-0{,}0173\,\alpha$ ở Bài tập 08.7 và $\tfrac\alpha2\cdot(-0{,}982)\approx-0{,}491\,\alpha$ ở đây, gấp khoảng $28{,}3$ lần. Với sai số bình phương, đơn vị gần như không học khi nó dự đoán thắng chắc chắn mà ván lại thua; với entropy chéo, bước tỉ lệ với sai số.

**Kiểm tra lại.** Tính $d\ell/dz$ theo cách thứ hai tại $z=0$, $u=1$: khi đó $\ell=-\ln\sigma(z)=\ln(1+e^{-z})$, đạo hàm trực tiếp là $-e^{-z}/(1+e^{-z})=-\tfrac12$, khớp $\sigma(0)-u=\tfrac12-1=-\tfrac12$. Ba lỗi thường gặp, xét ở ví dụ $z=4$, $Y_t=0$ của câu (b):

- lấy đạo hàm theo $p$ mà quên thừa số $\sigma'(z)=\hat v_t(1-\hat v_t)$ của quy tắc dây chuyền cho bước $\tfrac\alpha2\,\dfrac{Y_t-\hat v_t}{\hat v_t(1-\hat v_t)}\,x(S_t)$, hệ số khoảng $-27{,}8\,\alpha$ thay cho $-0{,}491\,\alpha$;
- bỏ dấu trừ trước $\ell$ cho bước ngược chiều, hệ số $+0{,}491\,\alpha$, đẩy $\hat v_t$ xa mục tiêu;
- bỏ số hạng $(1-u)\ln(1-p)$ cho bước $\tfrac\alpha2\,Y_t(1-\hat v_t)\,x(S_t)$, bằng $0$ khi $Y_t=0$, nên một ván thua không kéo $\hat v_t$ xuống.
:::

### Bài tập 08.9. Bước học hằng không có độ chệch khởi tạo

**Mức độ:** chứng minh. Mục tiêu học tập 6 của ghi chú; mạch 4: phép hiệu chỉnh độ chệch của Adam (Định nghĩa 08.18) là cùng phép chia dùng trong bài này.

**Nguồn:** Sutton và Barto (2018), Bài tập 2.7, §2.6, tr. 35; công thức (2.5), (2.6) ở §2.5, tr. 32.

::: exercise Bài tập 08.9 (Bước học hằng không có độ chệch khởi tạo)
Trong bài toán máy đánh bạc nhiều tay, ở mỗi lượt chơi tác tử chọn một trong nhiều hành động và nhận một phần thưởng ngẫu nhiên có phân phối phụ thuộc hành động đã chọn; ước lượng giá trị của một hành động là ước lượng kỳ vọng của phần thưởng đó. Bài toán gọi là không dừng (nonstationary) khi phân phối phần thưởng của các hành động thay đổi theo thời gian. Xét một hành động cố định. Gọi $R_1,R_2,\dots$ là các phần thưởng lần lượt nhận được khi chọn hành động này, $Q_1$ là ước lượng ban đầu và $Q_{n+1}$ là ước lượng sau khi xử lý $R_n$. Với bước học hằng $\alpha\in(0,1]$, cập nhật (2.5)
$$
Q_{n+1}=Q_n+\alpha\bigl[R_n-Q_n\bigr]
$$
cho công thức (2.6), tức Mệnh đề 05.8 với $V_0=Q_1$, $g_i=R_i$ và $V_n=Q_{n+1}$:
$$
\begin{aligned}
Q_{n+1}&=(1-\alpha)^nQ_1\\
&\quad+\sum_{i=1}^n\alpha(1-\alpha)^{n-i}R_i,
\end{aligned}
$$
nên khi $\alpha<1$, $Q_{n+1}$ phụ thuộc giá trị khởi tạo $Q_1$: bước học hằng có độ chệch khởi tạo (initial bias). Trung bình mẫu không có độ chệch này nhưng có thể cho kết quả kém trên bài toán không dừng. Để tránh độ chệch của bước học hằng mà vẫn giữ ưu điểm của nó trên bài toán không dừng, ta xử lý phần thưởng thứ $n$ bằng cập nhật $Q_{n+1}=Q_n+\beta_n\bigl[R_n-Q_n\bigr]$ với bước học (2.8)
$$
\beta_n=\frac{\alpha}{\bar o_n},
$$
trong đó $\bar o_n$ là một vết của số $1$ (trace of one) xuất phát từ $\bar o_0=0$ và thỏa (2.9) với mọi $n>0$:
$$
\bar o_n=\bar o_{n-1}+\alpha\bigl(1-\bar o_{n-1}\bigr).
$$

- (a) Tìm dạng đóng của $\bar o_n$ và chứng tỏ $\beta_n$ xác định với mọi $n\ge1$.
- (b) Làm phép phân tích như phép dẫn tới (2.6) để chứng minh $Q_{n+1}$ là một trung bình có trọng số giảm theo hàm mũ của độ cũ (exponential recency-weighted average) của $R_1,\dots,R_n$, không có độ chệch khởi tạo.
:::

::: hint Gợi ý Bài tập 08.9
Với (a), viết phương trình (2.9) cho đại lượng $1-\bar o_n$. Với (b), tính $\beta_1$ trước, rồi biểu diễn $1-\beta_k$ qua $\bar o_{k-1}$ và $\bar o_k$; tích các thừa số $1-\beta_k$ sẽ rút gọn liên tiếp.
:::

::: solution Lời giải Bài tập 08.9
**Câu (a).** Lấy $1$ trừ hai vế của (2.9) rồi đặt thừa số chung $1-\bar o_{n-1}$:
$$
1-\bar o_n=(1-\alpha)\bigl(1-\bar o_{n-1}\bigr).
$$
Vì $1-\bar o_0=1$, quy nạp cho $1-\bar o_n=(1-\alpha)^n$, tức
$$
\bar o_n=1-(1-\alpha)^n .
$$
Với $\alpha\in(0,1]$, $0\le1-\alpha<1$, nên $\alpha\le\bar o_n\le1$ với mọi $n\ge1$; mẫu số của (2.8) dương và $\beta_n$ xác định. Khi $n\to\infty$, $\bar o_n\to1$ nếu $\alpha<1$, và $\bar o_n=1$ với mọi $n$ nếu $\alpha=1$; trong cả hai trường hợp, $\beta_n\to\alpha$. Đề giữ $\alpha\in(0,1]$, như Mệnh đề 05.8, dù Sutton và Barto chỉ đòi $\alpha>0$: với $\alpha=2$, $\bar o_2=1-(-1)^2=0$ nên $\beta_2$ không xác định; với $\alpha=\tfrac32$, trọng số tính ở câu (b) với $n=2$ là $-1$ cho $R_1$ và $2$ cho $R_2$, nên $Q_3$ không còn là trung bình có trọng số không âm.

**Câu (b).** *Bước học đầu tiên.* $\bar o_1=\alpha$, nên $\beta_1=\alpha/\alpha=1$ và $Q_2=Q_1+1\cdot(R_1-Q_1)=R_1$: giá trị $Q_1$ bị xóa ngay ở lần cập nhật đầu.

*Thừa số $1-\beta_k$.* Theo (2.9), $\bar o_k-\alpha=\bar o_{k-1}+\alpha(1-\bar o_{k-1})-\alpha=(1-\alpha)\,\bar o_{k-1}$, nên
$$
\begin{aligned}
1-\beta_k&=\frac{\bar o_k-\alpha}{\bar o_k}\\
&=(1-\alpha)\,\frac{\bar o_{k-1}}{\bar o_k}.
\end{aligned}
$$

*Khai triển.* Viết cập nhật thành $Q_{k+1}=(1-\beta_k)Q_k+\beta_kR_k$ và đặt $P_i=\prod_{k=i+1}^n(1-\beta_k)$ với $0\le i\le n$, quy ước $P_n=1$. Thế liên tiếp như phép dẫn tới (2.6) cho
$$
Q_{n+1}=P_0Q_1+\sum_{i=1}^n\beta_iP_iR_i .
$$
Theo thừa số vừa tính, tích rút gọn liên tiếp, nên với $0\le i\le n$,
$$
P_i=(1-\alpha)^{n-i}\,\frac{\bar o_i}{\bar o_n}.
$$
Với $i=0$, $P_0=(1-\alpha)^n\bar o_0/\bar o_n=0$, nên hệ số của $Q_1$ bằng $0$. Với $1\le i\le n$, trọng số của $R_i$ là
$$
\begin{aligned}
\beta_iP_i&=\frac{\alpha}{\bar o_i}(1-\alpha)^{n-i}\,\frac{\bar o_i}{\bar o_n}\\
&=\frac{\alpha(1-\alpha)^{n-i}}{1-(1-\alpha)^n}.
\end{aligned}
$$

*Kết luận.* Các trọng số không âm (dương khi $\alpha<1$), trọng số của $R_i$ bằng $1-\alpha$ nhân trọng số của $R_{i+1}$, tức giảm theo hàm mũ của độ cũ $n-i$ như trong (2.6), và vì $\alpha\sum_{j=0}^{n-1}(1-\alpha)^j=1-(1-\alpha)^n$, tổng của chúng là
$$
\begin{aligned}
\sum_{i=1}^n\beta_iP_i&=\frac{\alpha\sum_{j=0}^{n-1}(1-\alpha)^j}{1-(1-\alpha)^n}\\
&=1 .
\end{aligned}
$$
Vậy
$$
Q_{n+1}=\sum_{i=1}^n\frac{\alpha(1-\alpha)^{n-i}}{1-(1-\alpha)^n}\,R_i
$$
là một trung bình có trọng số mũ của $R_1,\dots,R_n$ và không phụ thuộc $Q_1$. Trong (2.6), các trọng số của $R_i$ có tổng $1-(1-\alpha)^n$, phần còn lại $(1-\alpha)^n$ thuộc về $Q_1$; phép chia cho $\bar o_n$ đưa tổng đó về $1$. Khi $n$ lớn, $\bar o_n\to1$ và các trọng số tiến tới các trọng số của (2.6), nên cách cập nhật này giữ khả năng bám theo bài toán không dừng của bước học hằng.

*Liên hệ với Adam.* Chọn hệ số suy giảm thứ nhất của Adam (Định nghĩa 08.18) bằng $1-\alpha$ và thay $R_\ell$ bằng một tọa độ $g_\ell$ của gradient ở bước tối ưu thứ $\ell$. Với $Q_1=0$, (2.6) cho $Q_{n+1}=\alpha\sum_{\ell=1}^n(1-\alpha)^{n-\ell}g_\ell$, đúng là $m$ của Adam sau $k_{\mathrm{opt}}=n$ bước, và $\bar o_n=1-(1-\alpha)^n$ là mẫu số của $\hat m$ ở bước đó. Cách cập nhật của bài cho $Q_{n+1}=\hat m$: phép hiệu chỉnh độ chệch của Adam là phép chia cho vết $\bar o_n$.

**Kiểm tra lại.** Với $\alpha=\tfrac12$: $\bar o_1=\tfrac12$, $\beta_1=1$, $Q_2=R_1$; $\bar o_2=\tfrac34$, $\beta_2=\tfrac23$, nên $Q_3=R_1+\tfrac23(R_2-R_1)=\tfrac13R_1+\tfrac23R_2$. Công thức trọng số $\alpha(1-\alpha)^{n-i}/(1-(1-\alpha)^n)$ với $n=2$ cho $\tfrac{1/4}{3/4}=\tfrac13$ và $\tfrac{1/2}{3/4}=\tfrac23$, khớp. Ba lỗi thường gặp: viết $\bar o_n=n\alpha$, bỏ thừa số $1-\bar o_{n-1}$ trong (2.9), khi đó $\bar o_3=\tfrac32$ thay cho $\tfrac78$ với $\alpha=\tfrac12$; quên rằng $\beta_1=1$ và giữ lại một hệ số khác $0$ của $Q_1$; kết luận các trọng số bằng nhau như trung bình mẫu, trong khi tỉ số hai trọng số liền nhau là $1-\alpha$.
:::

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 08.10. TD $n$ bước khác chính sách ở dạng bán gradient

**Mức độ:** vận dụng. Mục tiêu học tập 4 của ghi chú; mạch 3: mục tiêu bootstrap tính trên dữ liệu khác chính sách. Ở DQN, mục tiêu một bước viết cho giá trị hành động, nên không cần tỉ số lấy mẫu quan trọng (Mệnh đề 08.9).

**Nguồn:** Sutton và Barto (2018), Bài tập 11.1, §11.1, tr. 259; công thức (7.1) ở §7.1, tr. 143; (7.9), (7.10) ở §7.3, tr. 148; (9.15), (9.16) ở §9.4, tr. 209; (10.9) ở §10.3, tr. 250; (10.14) ở §10.5, tr. 255; (11.1)–(11.4) ở §11.1, tr. 258.

::: exercise Bài tập 08.10 (TD $n$ bước khác chính sách ở dạng bán gradient)
Xét bài toán dự đoán: dữ liệu do chính sách hành vi $b$ sinh ra, cần ước lượng $v_\pi$ của chính sách đích $\pi$; $n\ge1$ là số bước. Trong bài toán theo lượt, $T$ là bước cuối của lượt. Dạng bảng của TD $n$ bước khác chính sách (off-policy $n$-step TD) là cập nhật (7.9), với $0\le t<T$:
$$
\begin{aligned}
V_{t+n}(S_t)&=V_{t+n-1}(S_t)\\
&\quad+\alpha\,\rho_{t:t+n-1}\\
&\qquad\times\bigl[G_{t:t+n}\\
&\qquad\quad-V_{t+n-1}(S_t)\bigr].
\end{aligned}
$$
Trong đó $\rho_{t:h}$ là tỉ số lấy mẫu quan trọng (7.10)
$$
\rho_{t:h}=\prod_{k=t}^{\min(h,T-1)}\frac{\pi(A_k\mid S_k)}{b(A_k\mid S_k)},
$$
và $G_{t:t+n}$ là lợi tức $n$ bước (7.1): khi $t+n<T$,
$$
\begin{aligned}
G_{t:t+n}&=R_{t+1}+\gamma R_{t+2}+\dots\\
&\quad+\gamma^{n-1}R_{t+n}\\
&\quad+\gamma^nV_{t+n-1}(S_{t+n}),
\end{aligned}
$$
còn $G_{t:t+n}=G_t$ khi $t+n\ge T$. Với hàm giá trị xấp xỉ $\hat v(s,w)$, dạng bán gradient theo chính sách của TD $n$ bước là cập nhật (9.15), với $0\le t<T$:
$$
\begin{aligned}
w_{t+n}&=w_{t+n-1}\\
&\quad+\alpha\bigl[G_{t:t+n}\\
&\qquad\quad-\hat v(S_t,w_{t+n-1})\bigr]\\
&\qquad\times\nabla\hat v(S_t,w_{t+n-1}),
\end{aligned}
$$
trong đó $V_{t+n-1}(S_{t+n})$ ở (7.1) được thay bằng $\hat v(S_{t+n},w_{t+n-1})$ (9.16). Dạng bán gradient khác chính sách của TD một bước là cập nhật (11.2)
$$
w_{t+1}=w_t+\alpha\,\rho_t\,\delta_t\,\nabla\hat v(S_t,w_t),
$$
với $\rho_t=\rho_{t:t}=\pi(A_t\mid S_t)/b(A_t\mid S_t)$ (11.1) và sai số TD (11.3) của bài toán theo lượt
$$
\begin{aligned}
\delta_t&=R_{t+1}+\gamma\hat v(S_{t+1},w_t)\\
&\quad-\hat v(S_t,w_t).
\end{aligned}
$$
Trong bài toán liên tục với tiêu chí phần thưởng trung bình (average reward), không có bước cuối và không chiết khấu; $r(\pi)$ là phần thưởng trung bình mỗi bước của $\pi$, $\bar R_t$ là ước lượng của $r(\pi)$ có tại thời điểm $t$, được cập nhật bằng một quy tắc riêng không cần trong bài; lợi tức là lợi tức vi phân (differential return) $G_t=\sum_{k\ge1}\bigl(R_{t+k}-r(\pi)\bigr)$ (10.9), giá trị cần ước lượng là $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ với $G_t$ vi phân, và sai số TD dạng vi phân (11.4) là
$$
\begin{aligned}
\delta_t&=R_{t+1}-\bar R_t+\hat v(S_{t+1},w_t)\\
&\quad-\hat v(S_t,w_t).
\end{aligned}
$$

- (a) Đưa (7.9) về dạng bán gradient cho bài toán theo lượt, kèm định nghĩa lợi tức $n$ bước dùng trong cập nhật.
- (b) Làm như (a) cho bài toán liên tục với tiêu chí phần thưởng trung bình, kèm định nghĩa lợi tức $n$ bước dạng vi phân.
- (c) Chứng tỏ với $n=1$, cập nhật ở (a) và ở (b) trùng (11.2) với sai số TD (11.3) và (11.4) tương ứng, kể cả ở bước cuối $t=T-1$ của bài toán theo lượt.
:::

::: hint Gợi ý Bài tập 08.10
Làm như phép chuyển từ TD $n$ bước dạng bảng sang (9.15): thay cập nhật một ô của mảng $V$ bằng cập nhật vector $w$ theo hướng $\nabla\hat v(S_t,\cdot)$, thay mọi giá trị $V_{t+n-1}(\cdot)$ bằng $\hat v(\cdot,w_{t+n-1})$, và giữ nguyên hệ số $\rho_{t:t+n-1}$ của (7.9). Với (b), bỏ $\gamma$, không cắt tích tỉ số, và trừ khỏi mỗi phần thưởng $R_{t+1},\dots,R_{t+n}$ ước lượng mới nhất có tại thời điểm cập nhật, $\bar R_{t+n-1}$, như trong (10.9) với $\bar R_{t+n-1}$ thay cho $r(\pi)$.
:::

::: solution Lời giải Bài tập 08.10
**Câu (a).** Cập nhật bán gradient của TD $n$ bước khác chính sách là, với $0\le t<T$,
$$
\begin{aligned}
w_{t+n}&=w_{t+n-1}\\
&\quad+\alpha\,\rho_{t:t+n-1}\bigl[G_{t:t+n}\\
&\qquad\quad-\hat v(S_t,w_{t+n-1})\bigr]\\
&\qquad\times\nabla\hat v(S_t,w_{t+n-1}),
\end{aligned}
$$
với $\rho_{t:t+n-1}=\prod_{k=t}^{\min(t+n-1,T-1)}\pi(A_k\mid S_k)/b(A_k\mid S_k)$ theo (7.10). Lợi tức $n$ bước là
$$
\begin{aligned}
G_{t:t+n}&=\sum_{k=1}^{n}\gamma^{k-1}R_{t+k}\\
&\quad+\gamma^n\hat v(S_{t+n},w_{t+n-1})
\end{aligned}
$$
khi $t+n<T$, và $G_{t:t+n}=G_t=\sum_{k=t+1}^{T}\gamma^{k-t-1}R_k$ khi $t+n\ge T$.
Căn cứ của từng thay đổi:

- Cập nhật của (7.9) chỉ đổi ô $V(S_t)$; ở dạng xấp xỉ, ô đó là $\hat v(S_t,w)$, và cập nhật đi theo hướng $\nabla\hat v(S_t,w_{t+n-1})$ như (9.15).
- Giá trị bootstrap $V_{t+n-1}(S_{t+n})$ trở thành $\hat v(S_{t+n},w_{t+n-1})$, như (9.16). $G_{t:t+n}$ phụ thuộc $w_{t+n-1}$ qua số hạng này, nhưng được giữ là hằng khi lấy gradient; đó là nghĩa của chữ "bán gradient", cùng quy ước với phép dừng gradient của Định nghĩa 08.4.
- Hệ số $\rho_{t:t+n-1}$ giữ nguyên. Nó gồm các thừa số của $A_t,\dots,A_{t+n-1}$, vì giá trị trạng thái $v_\pi(S_t)$ lấy kỳ vọng theo cả hành động $A_t$, và mọi hành động đó do $b$ chọn. Khi $t+n>T$, tích dừng ở $k=T-1$.

**Câu (b).** Bài toán liên tục không có $T$, nên cập nhật áp cho mọi $t\ge0$ và tích tỉ số không bị cắt:
$$
\begin{aligned}
w_{t+n}&=w_{t+n-1}\\
&\quad+\alpha\,\rho_{t:t+n-1}\bigl[G_{t:t+n}\\
&\qquad\quad-\hat v(S_t,w_{t+n-1})\bigr]\\
&\qquad\times\nabla\hat v(S_t,w_{t+n-1}),
\end{aligned}
$$
với $\rho_{t:t+n-1}=\prod_{k=t}^{t+n-1}\pi(A_k\mid S_k)/b(A_k\mid S_k)$. Lợi tức $n$ bước dạng vi phân thay $r(\pi)$ trong (10.9) bằng ước lượng mới nhất có tại thời điểm cập nhật, bỏ $\gamma$, và bootstrap sau $n$ bước:
$$
\begin{aligned}
G_{t:t+n}&=\sum_{k=1}^{n}\bigl(R_{t+k}-\bar R_{t+n-1}\bigr)\\
&\quad+\hat v(S_{t+n},w_{t+n-1}).
\end{aligned}
$$
Đây là (10.14) của Sutton và Barto với $\hat v(S_{t+n},w_{t+n-1})$ thay cho $\hat q(S_{t+n},A_{t+n},w_{t+n-1})$. Dạng trừ $\bar R_{t+k-1}$ khỏi $R_{t+k}$, tức ước lượng có tại bước của từng phần thưởng, như (11.6) của họ, cũng là một lời giải đúng: hai dạng cho cùng kết quả khi $\bar R$ không đổi trong $n$ bước, và trùng nhau khi $n=1$. Hệ số $\rho_{t:t+n-1}$ và phép dừng gradient qua $\hat v(S_{t+n},w_{t+n-1})$ có cùng căn cứ như ở (a).

**Câu (c).** Với $n=1$, $\rho_{t:t}=\pi(A_t\mid S_t)/b(A_t\mid S_t)=\rho_t$ theo (11.1).

- Theo lượt, khi $t+1<T$: $G_{t:t+1}=R_{t+1}+\gamma\hat v(S_{t+1},w_t)$. Khi $t=T-1$: $G_{t:t+1}=G_{T-1}=R_T$; vì $S_T$ là trạng thái kết thúc và $\hat v(S_T,\cdot)=0$, ta cũng có $R_T=R_T+\gamma\hat v(S_T,w_{T-1})$. Trong cả hai trường hợp, $G_{t:t+1}-\hat v(S_t,w_t)$ là $\delta_t$ của (11.3).
- Liên tục: $G_{t:t+1}=R_{t+1}-\bar R_t+\hat v(S_{t+1},w_t)$, nên $G_{t:t+1}-\hat v(S_t,w_t)$ là $\delta_t$ của (11.4).

Thế vào (a) và (b) với $n=1$:
$$
w_{t+1}=w_t+\alpha\,\rho_t\,\delta_t\,\nabla\hat v(S_t,w_t),
$$
đúng là (11.2).

*Liên hệ với DQN.* Mục tiêu một bước của DQN viết cho giá trị hành động. Khi đó $A_t$ là đối số của $Q(S_t,A_t)$, nên mục tiêu một bước không cần tỉ số nào (Mệnh đề 08.9), và ở dạng $n$ bước, tích tỉ số của Sutton và Barto, (11.6), tr. 259, bắt đầu từ $t+1$ thay cho $t$.

**Kiểm tra lại.** Hai trường hợp đầu mút cho lại các công thức đã biết.

- Đặc trưng chỉ thị: với $\hat v(s,w)=w_s$, $\nabla\hat v(S_t,w)=e_{S_t}$, nên cập nhật ở (a) chỉ đổi tọa độ $S_t$ của $w$, và $w_s$ đóng vai $V(s)$; công thức trở về đúng (7.9).
- Theo chính sách: khi $\pi=b$, mọi tỉ số bằng $1$, và cập nhật ở (a) trở về (9.15)–(9.16).

Ba lỗi thường gặp:

- bắt đầu tích tỉ số từ $k=t+1$, là chỉ số của dạng giá trị hành động; với $n=1$, tích rỗng bằng $1$ thay cho $\rho_t$, nên mất thừa số của $A_t$;
- lấy gradient qua cả $\hat v(S_{t+n},w_{t+n-1})$ trong $G_{t:t+n}$: khi $t+n<T$, hướng cập nhật thành $\nabla\hat v(S_t,\cdot)-\gamma^n\nabla\hat v(S_{t+n},\cdot)$, không còn là bán gradient;
- giữ $\gamma$ trong bài toán liên tục: với $n=1$, $G_{t:t+1}=R_{t+1}-\bar R_t+\gamma\hat v(S_{t+1},w_t)$, khác $\delta_t+\hat v(S_t,w_t)$ của (11.4).
:::

## Tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018). *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press: Bài tập 9.7, 9.8, §9.12, tr. 237, cùng (9.4), (9.5), tr. 201, (9.7), tr. 202, §9.7, tr. 224 (Bài tập 08.7, 08.8); Bài tập 2.7, §2.6, tr. 35, cùng (2.5), (2.6), §2.5, tr. 32 (Bài tập 08.9); Bài tập 11.1, §11.1, tr. 259, cùng (7.1), tr. 143, (7.9), (7.10), tr. 148, (9.15), (9.16), tr. 209, §10.3, tr. 249–250, (10.9), tr. 250, (10.14), tr. 255, (11.1)–(11.4), tr. 258, (11.6), tr. 259 (Bài tập 08.10).
- Kingma, D. P. và Ba, J. (2015). Adam: A Method for Stochastic Optimization. *ICLR*: phép hiệu chỉnh độ chệch dùng trong lời giải Bài tập 08.9.
- Ghi chú bài giảng Bài 08: Bài tập 08.1–08.6, Định nghĩa 08.2, 08.4, 08.18, Hệ quả 08.3, Mệnh đề 08.5, 08.9; ghi chú Bài 05, 06, 07: Mệnh đề 05.8, Định nghĩa 06.20, 06.27, 07.14.
