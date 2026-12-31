# Bài tập Bài 09 — DQN kép và gradient chính sách

Bộ bài tập gồm năm bài, Bài tập 09.12–09.16, lấy từ Bài tập 6.13, 13.1, 13.2, 13.3 và 13.5 của Sutton và Barto (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, xếp theo ba mức: nhận biết (09.12); tính toán hoặc chứng minh (09.13, 09.14); vận dụng vào bài toán Học tăng cường (09.15, 09.16). Mười một bài 09.1–09.11 thuộc mục "Bài tập củng cố" của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-09/lecture-note.md&deck=lecture-09-double-dqn-va-gradient-chinh-sach.html) Bài 09, có gợi ý và lời giải tại đó; bảng dưới ghi chúng ở dạng "ghi chú: 09.k". Năm bài của tệp này nối tiếp bộ đếm Bài tập của ghi chú và không lặp đề bài nào của ghi chú.

Đề bài được phát biểu lại theo ký hiệu của ghi chú Bài 09, với dữ kiện chép lại trong khối đề bài.

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 1. Mở đầu | [Mở phần](lecture-09-double-dqn-va-gradient-chinh-sach.html#/1/1) | — |
| 2. Chệch dương của phép cực đại và DQN kép | [Mở phần](lecture-09-double-dqn-va-gradient-chinh-sach.html#/2/1) | 09.12; [ghi chú: 09.1, 09.2, 09.3, 09.4](material-viewer.html?doc=materials/lec-09/lecture-note.md&deck=lecture-09-double-dqn-va-gradient-chinh-sach.html) |
| 3. Chính sách tham số hóa và định lý gradient chính sách | [Mở phần](lecture-09-double-dqn-va-gradient-chinh-sach.html#/3/1) | 09.13, 09.15; [ghi chú: 09.5, 09.6, 09.7, 09.8](material-viewer.html?doc=materials/lec-09/lecture-note.md&deck=lecture-09-double-dqn-va-gradient-chinh-sach.html) |
| 4. Học trực tiếp chính sách: REINFORCE | [Mở phần](lecture-09-double-dqn-va-gradient-chinh-sach.html#/4/1) | 09.14, 09.16; [ghi chú: 09.9, 09.10, 09.11](material-viewer.html?doc=materials/lec-09/lecture-note.md&deck=lecture-09-double-dqn-va-gradient-chinh-sach.html) |
| 5. Tổng kết | [Mở phần](lecture-09-double-dqn-va-gradient-chinh-sach.html#/5/1) | — |

## Hướng dẫn và ký hiệu

Ký hiệu, giả thiết và số hiệu theo ghi chú bài giảng Bài 09. Thời gian rời rạc $t=0,1,\dots$; phần thưởng $R_{t+1}$ nhận sau hành động $A_t$ tại trạng thái $S_t$; lượt kết thúc tại bước $T$; lợi tức từ bước $t$ là $G_t=\sum_{k=t}^{T-1}\gamma^{k-t}R_{k+1}$, với $G_T=0$. Trạng thái đầu $S_0$ có phân phối $\mu_0$; động lực là $p(s',r\mid s,a)$, xác suất chuyển là $p(s'\mid s,a)$. Giá trị hành động của chính sách $\pi$ là $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$, giá trị trạng thái là $v_\pi(s)=\sum_a\pi(a\mid s)\,q_\pi(s,a)$, và giá trị tại trạng thái kết thúc bằng $0$. Số thập phân viết với dấu phẩy; vector viết theo cột, $(x_1;\,x_2)$.

**Chính sách softmax, hàm điểm và hàm mục tiêu.** Chính sách tham số hóa $\pi_\theta$, $\theta\in\mathbb R^d$, cho mỗi trạng thái $s$ một phân phối $\pi_\theta(\cdot\mid s)$ trên tập hành động, khả vi theo $\theta$ và dương (Định nghĩa 09.11). Với tập hành động hữu hạn và **sở thích hành động** $h(s,a,\theta)\in\mathbb R$ khả vi theo $\theta$, chính sách softmax là
$$
\pi_\theta(a\mid s)=\frac{e^{h(s,a,\theta)}}{\sum_be^{h(s,b,\theta)}};
$$
sở thích tuyến tính là $h(s,a,\theta)=\theta^\top x(s,a)$, với vector đặc trưng $x(s,a)\in\mathbb R^d$ cố định (Định nghĩa 09.12(a)). Hàm logistic là $\Lambda(z)=1/(1+e^{-z})$, với $\Lambda'(z)=\Lambda(z)\bigl(1-\Lambda(z)\bigr)$; với hai hành động, softmax cho $\pi_\theta(a_1\mid s)=\Lambda\bigl(h(s,a_1,\theta)-h(s,a_2,\theta)\bigr)$. Hàm điểm (score function) là $\psi_\theta(s,a)=\nabla_\theta\log\pi_\theta(a\mid s)$ (Định nghĩa 09.14), viết tắt $\psi_t=\psi_\theta(S_t,A_t)$; Sutton và Barto gọi nó là vector vết (eligibility vector) và viết $\nabla\ln\pi(a\mid s,\boldsymbol\theta)$. Hàm mục tiêu là $J(\theta)=\mathbb E_{\pi_\theta}[G_0]=\sum_s\mu_0(s)\,v_{\pi_\theta}(s)$ (Định nghĩa 09.13).

**REINFORCE** (Thuật toán 09.22). Sinh một lượt bằng $\pi_\theta$, với $\theta$ cố định trong cả lượt; tính
$$
\widehat g=\sum_{t=0}^{T-1}\gamma^tG_t\,\psi_\theta(S_t,A_t),
$$
rồi cập nhật $\theta\leftarrow\theta+\alpha\,\widehat g$ với bước học $\alpha>0$. Theo Định lý 09.20 và Hệ quả 09.23, $\mathbb E[\widehat g]=\nabla J(\theta)$ dưới các giả thiết (G1)–(G4). Mã giả của Sutton và Barto (§13.3) cập nhật sau từng bước, $\theta\leftarrow\theta+\alpha\gamma^tG_t\psi_t$.

**Sarsa kỳ vọng và Q-learning kép.** Một mẫu chuyển là $(S,A,R,S',Z)$, với cờ kết thúc $Z=1$ khi $S'$ là trạng thái kết thúc và $Z=0$ trong trường hợp còn lại. Sarsa kỳ vọng (Expected Sarsa; Nhận xét 06.26) với chính sách mục tiêu $\pi$ dùng mục tiêu $y=R+\gamma(1-Z)\sum_a\pi(a\mid S')\,Q(S',a)$ và cập nhật $Q(S,A)\leftarrow Q(S,A)+\alpha\,[y-Q(S,A)]$. Q-learning kép (Double Q-learning; Thuật toán 09.10) giữ hai bảng $Q_1$, $Q_2$; ở mỗi bước, một đồng xu chọn bảng được cập nhật. Khi cập nhật $Q_1$, bảng $Q_1$ chọn hành động $a^*=\arg\max_aQ_1(S',a)$, bảng $Q_2$ đánh giá hành động đó, và mục tiêu là $y=R+\gamma(1-Z)\,Q_2(S',a^*)$; khi cập nhật $Q_2$, hai bảng đổi vai. Chính sách hành vi là chính sách $\varepsilon$-tham lam theo $Q_1+Q_2$. Chính sách $\varepsilon$-tham lam theo một bảng $Q$ chọn đều một hành động với xác suất $\varepsilon$, ngược lại chọn hành động có $Q$ lớn nhất; với $\lvert\mathcal A\rvert$ hành động và một hành động tham lam duy nhất, hành động tham lam có xác suất $1-\varepsilon+\varepsilon/\lvert\mathcal A\rvert$, mỗi hành động khác có xác suất $\varepsilon/\lvert\mathcal A\rvert$.

**Hành lang ngắn đảo hành động** (Sutton và Barto, 2018, Ví dụ 13.1, tr. 323), dùng ở Bài tập 09.13 và 09.15. Bốn ô trên một hàng: $s_1$ (ô xuất phát), $s_2$, $s_3$ và ô đích $s_4$, nơi lượt kết thúc. Mỗi bước nhận phần thưởng $-1$; $\gamma=1$. Hai hành động: hành động 1 là "sang phải", hành động 2 là "sang trái". Ở $s_1$ và $s_3$, hành động có tác dụng thông thường: sang trái tại $s_1$ thì đứng yên, sang phải tại $s_3$ thì tới $s_4$. Ở $s_2$, hai hành động bị đảo: hành động 1 đưa về $s_1$, hành động 2 đưa tới $s_3$. Mọi ô có cùng đặc trưng: $x(s,1)=(1;\,0)$ và $x(s,2)=(0;\,1)$ với mọi $s$.

![Hành lang ngắn đảo hành động: bốn ô s 1 (xuất phát), s 2, s 3, s 4 (đích). Ô s 1: hành động 1 tới s 2, hành động 2 đứng yên. Ô s 2, viền nét đứt đậm, ghi đảo hành động: hành động 1 về s 1, hành động 2 tới s 3. Ô s 3: hành động 1 tới s 4, hành động 2 về s 2. Ô s 4 tô xám: đích, kết thúc lượt. Mỗi bước phần thưởng âm 1; mọi ô cùng đặc trưng nên chọn hành động 1 với cùng xác suất p.](img/lec-09/short-corridor.svg)

Hình đọc từ trái sang phải; trong mỗi ô, dòng "1 →" và "2 →" ghi ô kế tiếp của hành động 1 và 2. Ô $s_2$ có viền nét đứt và nhãn "đảo hành động": ở đó hành động 1 đưa về bên trái.

**Chiết khấu trên hành lang ngắn.** Định nghĩa 09.13 dùng $0\le\gamma<1$; hành lang ngắn dùng $\gamma=1$, và Định nghĩa 02.14 cho phép điều đó khi từ mọi ô, lượt kết thúc với xác suất $1$ và $\mathbb E\lvert G_0\rvert<\infty$. Xét chính sách chọn hành động 1 với cùng xác suất $p\in(0,1)$ ở mọi ô. Từ mọi ô có một dãy tối đa ba bước tới đích với xác suất ít nhất $c=p^2(1-p)>0$; từ $s_1$, đó là dãy hành động 1, 2, 1. Do đó, từ mọi ô, $\Pr(T>3n)\le(1-c)^n$: lượt kết thúc với xác suất $1$ và $\mathbb E[T]<\infty$. Mỗi bước nhận $-1$, nên $\lvert G_0\rvert=T$, điều kiện $\mathbb E\lvert G_0\rvert<\infty$ thỏa, $J=v_\pi(s_1)=-\mathbb E[T]$, và các giá trị $v_\pi(s_i)$ thỏa phương trình Bellman một bước với $\gamma=1$.

## Mức nhận biết

### Bài tập 09.12. Sarsa kỳ vọng kép

**Mức độ:** nhận biết. Mục tiêu học tập 3. Bài thuộc mạch 2, mục 2.5 của ghi chú: bài viết lại Q-learning kép dạng bảng (Thuật toán 09.10) với mục tiêu kỳ vọng thay cho mục tiêu cực đại. Trùng trang chiếu [Bài tập: Sarsa kỳ vọng kép](lecture-09-double-dqn-va-gradient-chinh-sach.html#/2/22).

**Nguồn:** Sutton và Barto (2018), Bài tập 6.13, §6.7, tr. 136; câu (b) tách từ đề của sách.

::: exercise Bài tập 09.12 (Sarsa kỳ vọng kép)
Sarsa kỳ vọng (Expected Sarsa) với chính sách mục tiêu $\pi$ cập nhật
$$
\begin{aligned}
Q(S,A)&\leftarrow Q(S,A)\\
&\quad+\alpha\bigl[y-Q(S,A)\bigr],
\end{aligned}
$$
với
$$
\begin{aligned}
y&=R+\gamma(1-Z)\\
&\quad\cdot\sum_a\pi(a\mid S')\,Q(S',a)
\end{aligned}
$$
trên mẫu chuyển $(S,A,R,S',Z)$, trong đó $Z=1$ khi $S'$ là trạng thái kết thúc. Q-learning kép (Thuật toán 09.10) giữ hai bảng $Q_1$, $Q_2$; mỗi bước tung đồng xu để chọn bảng được cập nhật; khi cập nhật $Q_1$, bảng $Q_1$ chọn hành động $a^*=\arg\max_aQ_1(S',a)$ và bảng $Q_2$ đánh giá $Q_2(S',a^*)$.

- (a) Viết hai phương trình cập nhật của Sarsa kỳ vọng kép (Double Expected Sarsa) với chính sách mục tiêu $\varepsilon$-tham lam: một khi cập nhật $Q_1$, một khi cập nhật $Q_2$. Nêu chính sách mục tiêu được xây từ bảng nào và kỳ vọng lấy theo giá trị của bảng nào.
- (b) Chứng tỏ rằng khi $\varepsilon=0$ và hành động tham lam là duy nhất, hai phương trình ở (a) trở thành Q-learning kép.
:::

::: hint Gợi ý Bài tập 09.12
Trong Q-learning kép, $\arg\max_aQ_1(S',a)$ là bước chọn và $Q_2(S',\cdot)$ là bước đánh giá. Trong Sarsa kỳ vọng, chính sách mục tiêu đóng vai bước chọn. Câu (b) đòi mục tiêu trùng mục tiêu Q-learning kép khi $\varepsilon=0$; điều kiện đó cho biết mỗi bảng giữ bước nào.
:::

::: solution Lời giải Bài tập 09.12
**Câu (a).** Gọi $\pi_1$, $\pi_2$ là các chính sách $\varepsilon$-tham lam theo $Q_1$, $Q_2$. Khi đồng xu chọn $Q_1$:
$$
\begin{aligned}
e_1&=\sum_a\pi_1(a\mid S')\,Q_2(S',a),\\
y_1&=R+\gamma(1-Z)\,e_1,
\end{aligned}
$$
$$
\begin{aligned}
&Q_1(S,A)\leftarrow Q_1(S,A)\\
&\quad+\alpha\bigl[y_1-Q_1(S,A)\bigr].
\end{aligned}
$$
Khi đồng xu chọn $Q_2$, hai bảng đổi vai:
$$
\begin{aligned}
e_2&=\sum_a\pi_2(a\mid S')\,Q_1(S',a),\\
y_2&=R+\gamma(1-Z)\,e_2,
\end{aligned}
$$
$$
\begin{aligned}
&Q_2(S,A)\leftarrow Q_2(S,A)\\
&\quad+\alpha\bigl[y_2-Q_2(S,A)\bigr].
\end{aligned}
$$
Chính sách mục tiêu xây từ bảng được cập nhật (bước chọn); kỳ vọng lấy theo giá trị của bảng kia (bước đánh giá). Với $a^*_1=\arg\max_aQ_1(S',a)$ duy nhất, $e_1$ viết tường minh là
$$
\begin{aligned}
e_1&=(1-\varepsilon)\,Q_2(S',a^*_1)\\
&\quad+\frac{\varepsilon}{\lvert\mathcal A\rvert}\sum_aQ_2(S',a).
\end{aligned}
$$
Chính sách hành vi có thể là chính sách $\varepsilon$-tham lam theo $Q_1+Q_2$, như ở Q-learning kép; chính sách hành vi không đi vào mục tiêu.

**Câu (b).** Với $\varepsilon=0$, $\pi_1(a\mid S')=\mathbf 1\{a=a^*_1\}$, nên $\sum_a\pi_1(a\mid S')\,Q_2(S',a)=Q_2(S',a^*_1)$ và
$$
\begin{aligned}
y_1&=R+\gamma(1-Z)\\
&\quad\cdot Q_2\bigl(S',a^*_1\bigr),
\end{aligned}
$$
với $a^*_1=\arg\max_aQ_1(S',a)$, đúng mục tiêu của Q-learning kép khi cập nhật $Q_1$ (Thuật toán 09.10, dòng 1 của `CẬP-NHẬT-KÉP`, với $Q_u=Q_1$, $Q_e=Q_2$). Trường hợp cập nhật $Q_2$ có cùng lập luận khi đổi chỉ số $1$ và $2$.

**Kiểm tra lại.** Khi $Q_1=Q_2=Q$, hai phương trình ở (a) cùng thành cập nhật Sarsa kỳ vọng một bảng với chính sách mục tiêu $\varepsilon$-tham lam theo $Q$, mục tiêu của Nhận xét 06.26. Hai lỗi thường gặp. Thứ nhất, xây chính sách mục tiêu từ bảng đánh giá: khi cập nhật $Q_1$, mục tiêu thành $\sum_a\pi_2(a\mid S')\,Q_2(S',a)$, tức Sarsa kỳ vọng một bảng trên $Q_2$, trong đó một bảng vừa chọn vừa đánh giá. Thứ hai, dùng chính sách $\varepsilon$-tham lam $\pi_{12}$ theo $Q_1+Q_2$ trong mục tiêu: mục tiêu thành $R+\gamma(1-Z)\sum_a\pi_{12}(a\mid S')\,Q_2(S',a)$, bước chọn phụ thuộc cả bảng đánh giá, nên lập luận của Mệnh đề 09.4 không áp dụng.
:::

## Mức tính toán hoặc chứng minh

### Bài tập 09.13. Hàm điểm của chính sách softmax

**Mức độ:** chứng minh và tính toán. Mục tiêu học tập 4. Bài thuộc mạch 3, mục 3.3 của ghi chú: bài suy hàm điểm softmax của Mệnh đề 09.15(a) từ định nghĩa, cho sở thích khả vi bất kỳ; Bài tập 09.16 dùng kết quả câu (a). Trùng trang chiếu [Bài tập: hàm điểm của chính sách softmax](lecture-09-double-dqn-va-gradient-chinh-sach.html#/3/16).

**Nguồn:** Sutton và Barto (2018), Bài tập 13.3, §13.3, tr. 329; câu (b) là đề của sách, câu (a) phát biểu cho sở thích khả vi bất kỳ, đặc trưng ở câu (c) theo Ví dụ 13.1, tr. 323.

::: exercise Bài tập 09.13 (Hàm điểm của chính sách softmax)
Tập hành động $\mathcal A$ hữu hạn; sở thích $h(s,a,\theta)$ khả vi theo $\theta\in\mathbb R^d$; chính sách softmax theo sở thích:
$$
\pi_\theta(a\mid s)=\frac{e^{h(s,a,\theta)}}{\sum_{b\in\mathcal A}e^{h(s,b,\theta)}}.
$$

- (a) Chỉ dùng định nghĩa và phép tính vi phân sơ cấp, chứng minh
$$
\begin{aligned}
&\nabla_\theta\log\pi_\theta(a\mid s)\\
&=\nabla_\theta h(s,a,\theta)\\
&\quad-\sum_{b\in\mathcal A}\pi_\theta(b\mid s)\\
&\qquad\cdot\nabla_\theta h(s,b,\theta).
\end{aligned}
$$
- (b) Với sở thích tuyến tính $h(s,a,\theta)=\theta^\top x(s,a)$, trong đó $x(s,a)\in\mathbb R^d$ không phụ thuộc $\theta$, suy từ (a) công thức (13.9) của Sutton và Barto, tức Mệnh đề 09.15(a):
$$
\begin{aligned}
&\nabla_\theta\log\pi_\theta(a\mid s)\\
&=x(s,a)\\
&\quad-\sum_{b\in\mathcal A}\pi_\theta(b\mid s)\,x(s,b).
\end{aligned}
$$
- (c) Với đặc trưng của hành lang ngắn, $x(s,1)=(1;\,0)$, $x(s,2)=(0;\,1)$ ở mọi ô, và $p=\pi_\theta(1\mid s)$, tính $\psi_\theta(s,1)$, $\psi_\theta(s,2)$ theo $p$, kiểm trực tiếp rằng $\sum_a\pi_\theta(a\mid s)\,\psi_\theta(s,a)=0$, rồi tính $p$ và hai hàm điểm tại $\theta=(\tfrac12\ln2;\,0)$.
:::

::: hint Gợi ý Bài tập 09.13
Viết $h_b=h(s,b,\theta)$. Lấy logarit của định nghĩa: $\log\pi_\theta(a\mid s)=h_a-\log\sum_be^{h_b}$. Lấy đạo hàm riêng theo một tọa độ $\theta_k$ bằng quy tắc chuỗi, rồi xếp các tọa độ thành vector. Ở (b), $\nabla_\theta h(s,b,\theta)=x(s,b)$.
:::

::: solution Lời giải Bài tập 09.13
**Câu (a).** Viết $h_b=h(s,b,\theta)$. Theo định nghĩa, $\log\pi_\theta(a\mid s)=h_a-\log\sum_be^{h_b}$. Đạo hàm riêng theo $\theta_k$, với quy tắc chuỗi cho $\log$ và cho hàm mũ:
$$
\begin{aligned}
&\frac{\partial\log\pi_\theta(a\mid s)}{\partial\theta_k}\\
&\quad=\frac{\partial h_a}{\partial\theta_k}-\frac{\sum_be^{h_b}\,\partial h_b/\partial\theta_k}{\sum_ce^{h_c}}\\
&\quad=\frac{\partial h_a}{\partial\theta_k}\\
&\qquad-\sum_b\pi_\theta(b\mid s)\,\frac{\partial h_b}{\partial\theta_k}.
\end{aligned}
$$
Dòng ba dùng $e^{h_b}/\sum_ce^{h_c}=\pi_\theta(b\mid s)$. Xếp $d$ tọa độ thành vector được đẳng thức cần chứng minh: hàm điểm là gradient của sở thích hành động đã chọn trừ trung bình theo $\pi_\theta(\cdot\mid s)$ của gradient các sở thích. Khi sở thích do một mạng nơ-ron tính, $\nabla_\theta h(s,b,\theta)$ là gradient mà lan truyền ngược cho.

**Câu (b).** Với $h(s,b,\theta)=\sum_{k=1}^d\theta_k\,x_k(s,b)$, đạo hàm riêng là $\partial h(s,b,\theta)/\partial\theta_k=x_k(s,b)$, tức $\nabla_\theta h(s,b,\theta)=x(s,b)$. Thế vào (a):
$$
\begin{aligned}
&\nabla_\theta\log\pi_\theta(a\mid s)\\
&=x(s,a)\\
&\quad-\sum_b\pi_\theta(b\mid s)\,x(s,b),
\end{aligned}
$$
đúng (13.9) của Sutton và Barto và Mệnh đề 09.15(a) của ghi chú.

**Câu (c).** Đặc trưng trung bình là $p\,(1;\,0)+(1-p)\,(0;\,1)=(p;\,1-p)$. Theo (b),
$$
\begin{aligned}
\psi_\theta(s,1)&=(1-p;\,-(1-p))\\
&=(1-p)\,(1;\,-1),\\
\psi_\theta(s,2)&=(-p;\,p)\\
&=p\,(-1;\,1).
\end{aligned}
$$
Kiểm kỳ vọng: $p(1-p)\,(1;\,-1)+(1-p)\,p\,(-1;\,1)=(0;\,0)$. Tại $\theta=(\tfrac12\ln2;\,0)$,
$$
\begin{aligned}
p&=\Lambda\bigl(\tfrac12\ln2\bigr)=\frac{\sqrt2}{\sqrt2+1}\\
&=2-\sqrt2\approx0{,}586,
\end{aligned}
$$
nên $\psi_\theta(s,1)=(\sqrt2-1)\,(1;\,-1)\approx(0{,}414;\,-0{,}414)$ và $\psi_\theta(s,2)=(2-\sqrt2)\,(-1;\,1)\approx(-0{,}586;\,0{,}586)$. Giá trị $p=2-\sqrt2$ này là xác suất tối ưu của Bài tập 09.15.

Hai hàm điểm cùng phương $(1;\,-1)$, vì chính sách chỉ phụ thuộc $\theta_1-\theta_2$; độ dài tỉ lệ với $1-p$ và $p$, nên hành động ít được chọn có hàm điểm dài hơn.

**Kiểm tra lại.** Ở Mát của xe đua, $x(\mathrm M,\mathrm{ch})=(1;\,0)$ và $x(\mathrm M,\mathrm{nh})=(0;\,1)$, đúng đặc trưng của hành lang ngắn với "chậm" ở vai hành động 1. Tại $\theta=(0;-\ln3)$, $\pi_\theta(\mathrm{ch}\mid\mathrm M)=\Lambda(\ln3)=\tfrac34$, nên (c) với $p=\tfrac34$ cho $\psi(\mathrm M,\mathrm{ch})=(\tfrac14;\,-\tfrac14)$ và $\psi(\mathrm M,\mathrm{nh})=(-\tfrac34;\,\tfrac34)$, trùng hai giá trị tính sau Mệnh đề 09.15 trong ghi chú. Hai lỗi thường gặp. Thứ nhất, quên trừ đặc trưng trung bình: được $\psi_\theta(s,1)=(1;\,0)$, $\psi_\theta(s,2)=(0;\,1)$ và kỳ vọng $(p;\,1-p)\ne0$. Thứ hai, trừ trung bình đều $\tfrac1{\lvert\mathcal A\rvert}\sum_bx(s,b)=(\tfrac12;\,\tfrac12)$ thay cho trung bình theo $\pi_\theta$: kỳ vọng thành $\bigl(p-\tfrac12\bigr)(1;\,-1)$, khác $0$ khi $p\ne\tfrac12$.
:::

### Bài tập 09.14. Định lý gradient chính sách có chiết khấu

**Mức độ:** chứng minh. Mục tiêu học tập 5 và 6. Bài thuộc mạch 4 của ghi chú: bài chứng minh lại Định lý 09.20 bằng phương trình Bellman của $\nabla_\theta v_\pi$, không cần cận $T\le T_{\max}$, và chỉ ra thừa số $\gamma^t$ của ước lượng $\widehat g$ trong Thuật toán 09.22 đến từ đâu.

**Nguồn:** Sutton và Barto (2018), Bài tập 13.2, §13.3, tr. 328; hộp phân phối theo chính sách tr. 199, phương trình (9.2); chứng minh định lý gradient chính sách tr. 325; (13.5) tr. 326; (13.8) tr. 327. Đề của sách yêu cầu tổng quát hóa bốn phần đó sang trường hợp có chiết khấu; các câu (a)–(c) dưới đây là ba bước của việc tổng quát hóa.

::: exercise Bài tập 09.14 (Định lý gradient chính sách có chiết khấu)
Cho MDP có $\mathcal S$ (tập trạng thái không kết thúc) và $\mathcal A$ hữu hạn; trạng thái đầu $S_0\sim\mu_0$; động lực $p(s',r\mid s,a)$ không phụ thuộc $\theta$; phần thưởng bị chặn, $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma\le1$. Chính sách $\pi=\pi_\theta$ có $\pi_\theta(a\mid s)>0$ và khả vi theo $\theta$. Dưới mọi $\pi_\theta$, từ mọi trạng thái, lượt kết thúc với xác suất $1$. Giả thiết này thay cho cận $T\le T_{\max}$ trong (G3) của Định lý 09.20: độ dài lượt $T$ không cần bị chặn, như trên xe đua và trên hành lang ngắn.

Đặt $J(\theta)=\sum_s\mu_0(s)\,v_\pi(s)$, $P_\pi(s'\mid s)=\sum_a\pi(a\mid s)\,p(s'\mid s,a)$, và viết $\Pr(s\to u,k,\pi)$ cho xác suất ở trạng thái không kết thúc $u$ sau đúng $k$ bước, xuất phát từ $s$, dưới $\pi$. Với $\gamma=1$, Sutton và Barto (tr. 199) dùng số lần ghé kỳ vọng của mỗi trạng thái, nghiệm của hệ (9.2), và phát biểu (13.5): $\nabla J\propto\sum_s\mu(s)\sum_aq_\pi(s,a)\nabla\pi(a\mid s)$, với $\mu$ là số lần ghé kỳ vọng đã chuẩn hóa thành phân phối.

- (a) Đặt $g(s)=\sum_a\nabla_\theta\pi(a\mid s)\,q_\pi(s,a)$. Từ $v_\pi(s)=\sum_a\pi(a\mid s)\,q_\pi(s,a)$ và $q_\pi(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl(r+\gamma v_\pi(s')\bigr)$, chứng minh
$$
\begin{aligned}
&\nabla_\theta v_\pi(s)\\
&=g(s)\\
&\quad+\gamma\sum_{s'}P_\pi(s'\mid s)\\
&\qquad\cdot\nabla_\theta v_\pi(s').
\end{aligned}
$$
- (b) Lặp đẳng thức ở (a) để được $\nabla_\theta v_\pi(s)=\sum_u\sum_{k\ge0}\gamma^k\Pr(s\to u,k,\pi)\,g(u)$. Suy ra $\nabla_\theta J=\sum_uw(u)\,g(u)$, với
$$
\begin{aligned}
w(u)&=\sum_s\mu_0(s)\sum_{k\ge0}\gamma^k\\
&\quad\cdot\Pr(s\to u,k,\pi),
\end{aligned}
$$
và chứng minh $w$ thỏa dạng có chiết khấu của hệ (9.2): $w(u)=\mu_0(u)+\gamma\sum_{\bar u}w(\bar u)\,P_\pi(u\mid\bar u)$ với mọi $u\in\mathcal S$.
- (c) Suy ra $\nabla_\theta J=\mathbb E_\pi\bigl[\sum_{t=0}^{T-1}\gamma^tG_t\psi_t\bigr]$. Viết bước cập nhật khi dùng riêng hạng thứ $t$ của tổng, $\theta\leftarrow\theta+\alpha\gamma^tG_t\psi_t$, và giải thích thừa số $\gamma^t$ đến từ đâu.
:::

::: hint Gợi ý 1 Bài tập 09.14
Trước hết chứng minh độ dài lượt có đuôi hình học: có $n_0$ với $\Pr(T>n_0\mid S_0=s)\le\tfrac12$ cho mọi $s$, rồi dùng tính Markov tại các bước $n_0,2n_0,\dots$. Công thức $v_\pi=(I-\gamma P)^{-1}r_\pi$ trên $\mathcal S$, với $P$ là ma trận của $P_\pi$, cho tính khả vi của $v_\pi$.
:::

::: hint Gợi ý 2 Bài tập 09.14
(a) Quy tắc tích cho $\nabla(\pi q)$; $p$ và $r$ không phụ thuộc $\theta$. (b) Thay $\nabla v_\pi(s')$ ở vế phải bằng chính đẳng thức (a); phần dư sau $K$ lần thay nhỏ hơn một hằng nhân $\Pr(T>K)$. Với hệ của $w$, tách hạng $k=0$ và dùng $\Pr(s\to u,k+1,\pi)=\sum_{\bar u}\Pr(s\to\bar u,k,\pi)\,P_\pi(u\mid\bar u)$.
:::

::: hint Gợi ý 3 Bài tập 09.14
(c) Viết $\nabla\pi=\pi\psi$, đổi tổng theo $u$ thành kỳ vọng theo $S_k$, rồi dùng $\mathbb E[G_k\mid S_k,A_k]=q_\pi(S_k,A_k)$. Để đổi tổng theo $k$ với kỳ vọng, chặn $\sum_{k<T}\gamma^k\lvert G_k\rvert\,\lVert\psi_k\rVert$ bằng $R_{\max}K_\psi T^2$.
:::

::: solution Lời giải Bài tập 09.14
**Đuôi hình học của độ dài lượt.** Cố định $\theta$ và viết $\Pr_s$ cho xác suất khi $S_0=s$. Với mỗi $s$, $\Pr_s(T>n)$ giảm về $0$ khi $n\to\infty$ vì lượt kết thúc với xác suất $1$; $\mathcal S$ hữu hạn, nên có $n_0$ với $\Pr_s(T>n_0)\le\tfrac12$ cho mọi $s$. Theo tính Markov tại bước $kn_0$,
$$
\begin{aligned}
&\Pr_s\bigl(T>(k+1)n_0\bigr)\\
&=\sum_u\Pr_s\bigl(T>kn_0,\,S_{kn_0}=u\bigr)\\
&\quad\cdot\Pr_u(T>n_0)\\
&\le\tfrac12\Pr_s(T>kn_0),
\end{aligned}
$$
nên $\Pr_s(T>kn_0)\le2^{-k}$ và $\Pr_s(T>n)\le2\rho^n$ với $\rho=2^{-1/n_0}<1$. Do đó $\mathbb E[T^2]=\sum_{n\ge0}(2n+1)\Pr(T>n)<\infty$. Ở trạng thái không kết thúc sau đúng $k$ bước nghĩa là $T>k$, nên $\Pr(s\to u,k,\pi)\le2\rho^k$.

Hệ quả thứ hai là $v_\pi$ khả vi theo $\theta$. Gọi $P$ là ma trận $\bigl(P_\pi(u\mid s)\bigr)$ trên $\mathcal S$ và $r_\pi(s)=\sum_a\pi(a\mid s)\,r(s,a)$. Phần tử $(s,u)$ của $P^k$ là $\Pr(s\to u,k,\pi)\le2\rho^k$, nên chuỗi $\sum_k(\gamma P)^k$ hội tụ, $I-\gamma P$ khả nghịch và $v_\pi=(I-\gamma P)^{-1}r_\pi$ trên $\mathcal S$. Các phần tử của $P$ và $r_\pi$ khả vi theo $\theta$, định thức của $I-\gamma P$ khác $0$ tại mọi $\theta$, nên theo quy tắc Cramer $v_\pi$ khả vi; $q_\pi(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\,v_\pi(s')$ cũng vậy.

**Câu (a).** Theo quy tắc tích,
$$
\begin{aligned}
&\nabla_\theta v_\pi(s)\\
&=\sum_a\nabla_\theta\pi(a\mid s)\,q_\pi(s,a)\\
&\quad+\sum_a\pi(a\mid s)\,\nabla_\theta q_\pi(s,a)\\
&=g(s)+\gamma\sum_a\pi(a\mid s)\\
&\quad\cdot\sum_{s',r}p(s',r\mid s,a)\,\nabla_\theta v_\pi(s')\\
&=g(s)\\
&\quad+\gamma\sum_{s'}P_\pi(s'\mid s)\,\nabla_\theta v_\pi(s').
\end{aligned}
$$
Dòng hai dùng $\nabla_\theta q_\pi(s,a)=\gamma\sum_{s',r}p(s',r\mid s,a)\,\nabla_\theta v_\pi(s')$, vì $p$ và $r$ không phụ thuộc $\theta$; dòng ba gom tổng theo $a$ và $r$. Hạng ứng với $s'$ kết thúc bằng $0$, vì $v_\pi$ tại đó luôn bằng $0$.

**Câu (b).** Thế đẳng thức (a) cho $\nabla_\theta v_\pi(s')$ vào chính nó $K$ lần:
$$
\begin{aligned}
&\nabla_\theta v_\pi(s)\\
&=\sum_{k=0}^{K}\gamma^k\\
&\quad\cdot\sum_u\Pr(s\to u,k,\pi)\,g(u)\\
&\quad+\gamma^{K+1}\\
&\quad\cdot\sum_u\Pr(s\to u,K+1,\pi)\\
&\quad\cdot\nabla_\theta v_\pi(u),
\end{aligned}
$$
vì $\Pr(s\to u,k+1,\pi)=\sum_{\bar u}\Pr(s\to\bar u,k,\pi)\,P_\pi(u\mid\bar u)$ trên các trạng thái không kết thúc. Theo đuôi hình học, chuẩn của phần dư không quá $2\rho^{K+1}\lvert\mathcal S\rvert\max_u\lVert\nabla_\theta v_\pi(u)\rVert\to0$ khi $K\to\infty$, và số hạng thứ $k$ của tổng có chuẩn không quá $2\rho^k\lvert\mathcal S\rvert\max_u\lVert g(u)\rVert$, nên chuỗi hội tụ tuyệt đối:
$$
\begin{aligned}
&\nabla_\theta v_\pi(s)\\
&=\sum_u\sum_{k\ge0}\gamma^k\\
&\quad\cdot\Pr(s\to u,k,\pi)\,g(u).
\end{aligned}
$$
Nhân với $\mu_0(s)$, cộng theo $s$ và đổi thứ tự các tổng (hội tụ tuyệt đối): $\nabla_\theta J=\sum_s\mu_0(s)\,\nabla_\theta v_\pi(s)=\sum_uw(u)\,g(u)$.

Hệ của $w$: hạng $k=0$ là $\sum_s\mu_0(s)\Pr(s\to u,0,\pi)=\mu_0(u)$. Với các hạng $k\ge1$, dùng hệ thức truy hồi ở trên rồi đổi thứ tự tổng:
$$
\begin{aligned}
&w(u)\\
&=\mu_0(u)+\sum_s\mu_0(s)\sum_{k\ge0}\gamma^{k+1}\\
&\quad\cdot\sum_{\bar u}\Pr(s\to\bar u,k,\pi)\\
&\quad\cdot P_\pi(u\mid\bar u)\\
&=\mu_0(u)\\
&\quad+\gamma\sum_{\bar u}w(\bar u)\,P_\pi(u\mid\bar u).
\end{aligned}
$$
Với $\gamma=1$, $w(u)=\sum_k\Pr(S_k=u,\,k<T)$ là số lần ghé kỳ vọng và hệ trên là (9.2) của Sutton và Barto; thừa số $\gamma$ trong hạng thứ hai coi chiết khấu như việc lượt kết thúc với xác suất $1-\gamma$ ở mỗi bước. Khi đó $\sum_uw(u)=\sum_k\Pr(k<T)=\mathbb E[T]$, và $\nabla_\theta J=\mathbb E[T]\sum_u\mu(u)\,g(u)$ với $\mu=w/\mathbb E[T]$: đó là (13.5), hệ số tỉ lệ là $\mathbb E[T]$.

**Câu (c).** Dùng $\nabla_\theta\pi=\pi\,\psi_\theta$ (vì $\pi>0$) và $\sum_s\mu_0(s)\Pr(s\to u,k,\pi)=\Pr(S_k=u,\,k<T)$:
$$
\begin{aligned}
&\nabla_\theta J\\
&=\sum_{k\ge0}\gamma^k\\
&\quad\cdot\sum_u\Pr(S_k=u,\,k<T)\\
&\quad\cdot\sum_a\pi(a\mid u)\,q_\pi(u,a)\\
&\quad\cdot\psi_\theta(u,a)\\
&=\sum_{k\ge0}\gamma^k\,\mathbb E\bigl[\mathbf 1\{k<T\}\\
&\quad\cdot q_\pi(S_k,A_k)\,\psi_k\bigr]\\
&=\sum_{k\ge0}\gamma^k\\
&\quad\cdot\mathbb E\bigl[\mathbf 1\{k<T\}\,G_k\,\psi_k\bigr]\\
&=\mathbb E\Bigl[\sum_{t=0}^{T-1}\gamma^tG_t\psi_t\Bigr].
\end{aligned}
$$
Dòng hai viết tổng theo $u$, $a$ thành kỳ vọng theo $(S_k,A_k)$, với $A_k\sim\pi(\cdot\mid S_k)$. Dòng ba dùng tính chất tháp: $\mathbf 1\{k<T\}\,\psi_k$ là hàm của $(S_k,A_k)$, $\lvert G_k\rvert\mathbf 1\{k<T\}\le R_{\max}T$ khả tích, và $\mathbb E[G_k\mid S_k,A_k]=q_\pi(S_k,A_k)$ theo tính Markov. Dòng bốn đổi tổng theo $k$ với kỳ vọng. Phép đổi hợp lệ vì tổng các trị tuyệt đối khả tích: với $\gamma\le1$, $\lvert G_k\rvert\le R_{\max}(T-k)$; với $K_\psi=\max_{s,a}\lVert\psi_\theta(s,a)\rVert$, lấy trên hữu hạn cặp,
$$
\begin{aligned}
&\sum_{k<T}\gamma^k\lvert G_k\rvert\,\lVert\psi_k\rVert\\
&\quad\le R_{\max}K_\psi\sum_{k<T}(T-k)\\
&\quad\le R_{\max}K_\psi\,T^2,
\end{aligned}
$$
và $\mathbb E[T^2]<\infty$ theo đuôi hình học.

Mỗi lượt cho một mẫu $\widehat g=\sum_t\gamma^tG_t\psi_t$ của gradient; Thuật toán 09.22 cộng mọi hạng rồi cập nhật một lần. Lấy từng hạng một được bước $\theta\leftarrow\theta+\alpha\gamma^tG_t\psi_t$: dạng (13.8) có thêm $\gamma^t$, như trong mã giả của Sutton và Barto (§13.3, tr. 328).

Thừa số $\gamma^t$ đến từ $w$: trạng thái ghé ở bước $k$ được tính với trọng số $\gamma^k$, vì $J=\mathbb E[G_0]$ chiết khấu mọi phần thưởng tính từ bước $0$. Khi $\gamma<1$, $w(u)=\nu^\pi_\gamma(u)/(1-\gamma)$ tại mọi $u\in\mathcal S$, nên (b) cho kết luận của Hệ quả 09.21 mà không cần cận $T\le T_{\max}$.

**Kiểm tra lại.** Trên xe đua với $\gamma=\tfrac12$ và lượt bắt đầu ở Mát, với mọi $\theta$, $p_{\mathrm N}=\Lambda(2\Delta)>0$ và Nóng tới được từ Mát, nên từ mọi trạng thái lượt kết thúc với xác suất $1$: các giả thiết của bài thỏa dù (G3) không thỏa. Tại $\theta=0$, từ $v_\pi=(\tfrac{24}{17};\,-\tfrac{84}{17})$, $q_\pi=(\tfrac{29}{17};\,\tfrac{19}{17};\,\tfrac2{17};\,-10)$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$, và các hàm điểm tại $\theta=0$ của mục 3.3:
$$
\begin{aligned}
g(\mathrm M)&=\tfrac12\cdot\tfrac{29}{17}\bigl(\tfrac12;-\tfrac12\bigr)\\
&\quad+\tfrac12\cdot\tfrac{19}{17}\bigl(-\tfrac12;\tfrac12\bigr)\\
&=\tfrac5{34}\,(1;\,-1),\\
g(\mathrm N)&=\tfrac12\cdot\tfrac2{17}\,(1;\,-1)\\
&\quad+\tfrac12\cdot(-10)\,(-1;\,1)\\
&=\tfrac{86}{17}\,(1;\,-1).
\end{aligned}
$$
Với $P_\pi(\mathrm M\mid\mathrm M)=\tfrac34$, $P_\pi(\mathrm N\mid\mathrm M)=\tfrac14$, $P_\pi(\mathrm M\mid\mathrm N)=P_\pi(\mathrm N\mid\mathrm N)=\tfrac14$, hệ của $w$ cho $w=(\tfrac{28}{17};\,\tfrac4{17})$: $1+\tfrac12\bigl(\tfrac34\cdot\tfrac{28}{17}+\tfrac14\cdot\tfrac4{17}\bigr)=\tfrac{28}{17}$ và $\tfrac12\bigl(\tfrac14\cdot\tfrac{28}{17}+\tfrac14\cdot\tfrac4{17}\bigr)=\tfrac4{17}$. Do đó
$$
\begin{aligned}
&\tfrac{28}{17}\cdot\tfrac5{34}+\tfrac4{17}\cdot\tfrac{86}{17}\\
&\quad=\tfrac{70}{289}+\tfrac{344}{289}=\tfrac{414}{289},
\end{aligned}
$$
tức $\nabla J(0)=(\tfrac{414}{289};\,-\tfrac{414}{289})\approx(1{,}4325;\,-1{,}4325)$, trùng kết quả của Ví dụ 09.10, ở đó tính bằng cách lấy đạo hàm hệ Bellman theo $p_{\mathrm M}$, $p_{\mathrm N}$.

Với $\gamma=1$, xét hành lang ngắn tại $\theta=0$, tức $p=\tfrac12$. Hệ của $w$ là hệ (9.2) của số lần ghé, $w_1=1+\tfrac12w_1+\tfrac12w_2$, $w_2=\tfrac12w_1+\tfrac12w_3$, $w_3=\tfrac12w_2$, nên $w=(6;\,4;\,2)$ ở $s_1$, $s_2$, $s_3$, với tổng bằng $\mathbb E[T]=12$ của Bài tập 09.15. Từ $v=(-12;\,-10;\,-6)$, hiệu $q_\pi(s_i,1)-q_\pi(s_i,2)$ bằng $2$, $-6$, $10$; với hàm điểm $(\tfrac12;-\tfrac12)$, $(-\tfrac12;\tfrac12)$ của hai hành động, $g(s_i)=\tfrac14\bigl(q_\pi(s_i,1)-q_\pi(s_i,2)\bigr)(1;\,-1)$, nên
$$
\begin{aligned}
&\sum_iw_i\,g(s_i)\\
&=\bigl(6\cdot\tfrac12+4\cdot(-\tfrac32)\\
&\quad+2\cdot\tfrac52\bigr)(1;\,-1)\\
&=(2;\,-2).
\end{aligned}
$$
Đạo hàm của $J(p)$ ở Bài tập 09.15 cho $J'(\tfrac12)=8$; nhân $\tfrac{dp}{d\theta_1}=p(1-p)=\tfrac14$ được cùng số $2$.

Hai lỗi thường gặp. Thứ nhất, quên hạng $\sum_a\pi\,\nabla q_\pi$ ở (a), tức coi $q_\pi$ không phụ thuộc $\theta$: trên xe đua được $\nabla J=g(\mathrm M)=\tfrac5{34}(1;\,-1)\approx(0{,}147;\,-0{,}147)$. Thứ hai, bỏ $\gamma^k$ khi lặp: $w$ thành số lần ghé kỳ vọng $(6;\,2)$, và tổng thành $6\cdot\tfrac5{34}+2\cdot\tfrac{86}{17}=11$, tức $(11;\,-11)$ của Ví dụ 09.14, không là gradient của $J$.
:::

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 09.15. Hành lang ngắn và xác suất tối ưu

**Mức độ:** vận dụng. Mục tiêu học tập 4. Bài thuộc mạch 3, mục 3.1–3.2 của ghi chú: trên một MDP khác xe đua, bài cho thấy lại hiện tượng của Ví dụ 09.3 (chính sách tham lam theo đặc trưng bị giới hạn, một chính sách softmax tốt hơn) và tính $J$ bằng hệ Bellman như Ví dụ 09.9.

**Nguồn:** Sutton và Barto (2018), Bài tập 13.1, §13.1, tr. 324; dữ kiện và các giá trị đối chiếu ở Ví dụ 13.1, tr. 323. Câu (a), (b) dựng từ dữ kiện của Ví dụ 13.1; câu (c)–(e) là câu hỏi của Bài tập 13.1, tách thành ba bước.

::: exercise Bài tập 09.15 (Hành lang ngắn và xác suất tối ưu)
Hành lang ngắn đảo hành động: bốn ô $s_1$ (xuất phát), $s_2$, $s_3$, $s_4$ (đích, kết thúc); phần thưởng $-1$ mỗi bước; $\gamma=1$. Hành động 1 là "sang phải", hành động 2 là "sang trái". Ở $s_1$ và $s_3$, hành động có tác dụng thông thường (sang trái tại $s_1$ thì đứng yên, sang phải tại $s_3$ thì tới $s_4$); ở $s_2$, hai hành động bị đảo: hành động 1 đưa về $s_1$, hành động 2 đưa tới $s_3$. Đặc trưng $x(s,1)=(1;\,0)$, $x(s,2)=(0;\,1)$ với mọi $s$.

![Hành lang ngắn đảo hành động: bốn ô s 1 (xuất phát), s 2, s 3, s 4 (đích). Ô s 1: hành động 1 tới s 2, hành động 2 đứng yên. Ô s 2, viền nét đứt đậm, ghi đảo hành động: hành động 1 về s 1, hành động 2 tới s 3. Ô s 3: hành động 1 tới s 4, hành động 2 về s 2. Ô s 4 tô xám: đích, kết thúc lượt. Mỗi bước phần thưởng âm 1; mọi ô cùng đặc trưng nên chọn hành động 1 với cùng xác suất p.](img/lec-09/short-corridor.svg)

- (a) Chứng tỏ rằng mọi chính sách softmax với sở thích tuyến tính $h(s,a,\theta)=\theta^\top x(s,a)$ chọn hành động 1 với cùng một xác suất $p$ ở cả ba ô không kết thúc; viết $p$ theo $\theta$ và chỉ ra rằng lớp này đạt mọi $p\in(0,1)$. Một phương pháp giá trị hành động với $Q_w(s,a)=w^\top x(s,a)$, với trọng số hàm giá trị $w\in\mathbb R^2$, và chính sách $\varepsilon$-tham lam theo $Q_w$, $\varepsilon=0{,}1$, đạt những giá trị $p$ nào khi có một hành động tham lam duy nhất?
- (b) Mô tả lượt sinh bởi chính sách tất định $p=1$ và bởi $p=0$. Lượt có kết thúc không? Tổng phần thưởng của $n$ bước đầu bằng bao nhiêu?
- (c) Với $p\in(0,1)$, viết $v_i$ cho giá trị của ô $s_i$, $v_4=0$, và $J(p)=v_1$. Viết ba phương trình Bellman cho $v_1$, $v_2$, $v_3$, giải hệ để được $J(p)$ ở dạng đóng, và kiểm tại $p=\tfrac12$.
- (d) Tìm biểu thức chính xác của xác suất tối ưu $p^*$ chọn "sang phải" và giá trị $J(p^*)$, rồi làm tròn hai chữ số thập phân.
- (e) Tính $J(0{,}95)$ và $J(0{,}05)$, giá trị của hai chính sách $\varepsilon$-tham lam ở (a), và so với $J(p^*)$.
:::

::: hint Gợi ý Bài tập 09.15
(a) Viết $\pi_\theta(1\mid s)$ theo Định nghĩa 09.12(a): tử số và mẫu số không chứa $s$. (b) Lần theo ba bước đầu của lượt từ $s_1$. (c) Mỗi phương trình có dạng: giá trị bằng $-1$ cộng trung bình theo $p$ của giá trị ô kế tiếp. Từ phương trình của $v_1$, biểu diễn $v_1$ theo $v_2$; từ phương trình của $v_3$, biểu diễn $v_3$ theo $v_2$; thế cả hai vào phương trình của $v_2$. (d) Viết $J=-2f(p)$ với $f>0$ rồi lấy đạo hàm của $\log f$.
:::

::: solution Lời giải Bài tập 09.15
**Câu (a).** Theo Định nghĩa 09.12(a) với $h(s,1,\theta)=\theta_1$ và $h(s,2,\theta)=\theta_2$,
$$
\begin{aligned}
\pi_\theta(1\mid s)&=\frac{e^{\theta_1}}{e^{\theta_1}+e^{\theta_2}}\\
&=\Lambda(\theta_1-\theta_2).
\end{aligned}
$$
Biểu thức không chứa $s$ vì $x(s,a)$ không phụ thuộc $s$; do đó $p=\Lambda(\theta_1-\theta_2)$ như nhau ở $s_1$, $s_2$, $s_3$. Khi $\theta_1-\theta_2$ chạy trên $\mathbb R$, $\Lambda(\theta_1-\theta_2)$ chạy trên cả khoảng $(0,1)$.

Với $Q_w(s,a)=w^\top x(s,a)$, $Q_w(s,1)=w_1$ và $Q_w(s,2)=w_2$ ở mọi ô, nên hành động tham lam như nhau ở mọi ô. Khi $w_1>w_2$, $p=1-\varepsilon+\tfrac\varepsilon2=0{,}95$; khi $w_1<w_2$, $p=\tfrac\varepsilon2=0{,}05$. Phương pháp giá trị hành động chỉ đạt hai giá trị này.

**Câu (b).** Với $p=1$: từ $s_1$ sang phải tới $s_2$, tại $s_2$ hành động 1 đưa về $s_1$, rồi lại tới $s_2$; lượt lặp $s_1,s_2,s_1,\dots$ và không tới $s_4$. Với $p=0$: tại $s_1$ sang trái thì đứng yên, lượt ở $s_1$ mãi. Trong cả hai trường hợp lượt không kết thúc, và tổng phần thưởng của $n$ bước đầu là $-n\to-\infty$. Giả thiết lượt kết thúc với xác suất $1$ của Định nghĩa 02.14 không thỏa, nên với $\gamma=1$, $v_\pi$ không được định nghĩa; theo giới hạn trên, ta viết $J=-\infty$ cho cả hai chính sách tất định. Hai chính sách này là hai chính sách tham lam theo đặc trưng, như "luôn chậm" và "luôn nhanh" trên xe đua (Ví dụ 09.3).

**Câu (c).** Mỗi bước nhận $-1$; tại $s_1$, hành động 1 tới $s_2$, hành động 2 đứng yên; tại $s_2$, hành động 1 về $s_1$, hành động 2 tới $s_3$; tại $s_3$, hành động 1 tới $s_4$, hành động 2 về $s_2$:
$$
\begin{aligned}
v_1&=-1+p\,v_2+(1-p)\,v_1,\\
v_2&=-1+p\,v_1+(1-p)\,v_3,\\
v_3&=-1+p\cdot0+(1-p)\,v_2.
\end{aligned}
$$
Phương trình đầu cho $p\,v_1=-1+p\,v_2$, tức $v_1=v_2-\tfrac1p$. Thế $v_1$ và $v_3=-1+(1-p)v_2$ vào phương trình thứ hai:
$$
\begin{aligned}
v_2&=-1+p\Bigl(v_2-\frac1p\Bigr)\\
&\quad+(1-p)\\
&\quad\cdot\bigl(-1+(1-p)v_2\bigr)\\
&=-(3-p)\\
&\quad+\bigl[p+(1-p)^2\bigr]v_2,
\end{aligned}
$$
nên $v_2\bigl[1-p-(1-p)^2\bigr]=v_2\,p(1-p)=-(3-p)$ và $v_2=-\dfrac{3-p}{p(1-p)}$. Từ đó
$$
\begin{aligned}
J(p)=v_1&=-\frac{3-p}{p(1-p)}-\frac1p\\
&=-\frac{2(2-p)}{p(1-p)},
\end{aligned}
$$
và $v_3=-1+(1-p)v_2=-\dfrac3p$. Tại $p=\tfrac12$: $J=-\dfrac{2\cdot1{,}5}{0{,}25}=-12$, $v_2=-10$, $v_3=-6$. Vì $J=-\mathbb E[T]$, chính sách $p=\tfrac12$ cần trung bình $12$ bước để tới đích.

**Câu (d).** Cực đại $J$ tương đương cực tiểu $f(p)=\dfrac{2-p}{p(1-p)}>0$. Đạo hàm của $\log f$ bằng $0$:
$$
-\frac1{2-p}-\frac1p+\frac1{1-p}=0 .
$$
Nhân hai vế với $p(1-p)(2-p)>0$:
$$
\begin{aligned}
0&=-p(1-p)\\
&\quad-(2-p)(1-p)\\
&\quad+p(2-p)\\
&=-p^2+4p-2,
\end{aligned}
$$
tức $p^2-4p+2=0$. Nghiệm trong $(0,1)$ là $p^*=2-\sqrt2\approx0{,}59$; nghiệm kia $2+\sqrt2>1$. Vì $J\to-\infty$ khi $p\to0$ và khi $p\to1$, và $p^*$ là điểm dừng duy nhất trong $(0,1)$, $p^*$ là điểm cực đại. Với $p^*(1-p^*)=(2-\sqrt2)(\sqrt2-1)=3\sqrt2-4$ và $2-p^*=\sqrt2$:
$$
\begin{aligned}
J(p^*)&=-\frac{2\sqrt2}{3\sqrt2-4}\\
&=-\frac{2\sqrt2\,(3\sqrt2+4)}{18-16}\\
&=-(6+4\sqrt2)\\
&\approx-11{,}66 .
\end{aligned}
$$

**Câu (e).** Theo công thức ở (c),
$$
\begin{aligned}
J(0{,}95)&=-\frac{2\cdot1{,}05}{0{,}95\cdot0{,}05}\\
&\approx-44{,}21,\\
J(0{,}05)&=-\frac{2\cdot1{,}95}{0{,}05\cdot0{,}95}\\
&\approx-82{,}11.
\end{aligned}
$$
Hai chính sách $\varepsilon$-tham lam cần trung bình khoảng $44{,}2$ và $82{,}1$ bước để tới đích, so với khoảng $11{,}66$ bước của $p^*$. Chính sách đều $p=\tfrac12$ cần nhiều hơn $p^*$ khoảng $0{,}34$ bước.

**Kiểm tra lại.** Số lần ghé kỳ vọng $n_i$ của ô $s_i$ thỏa một hệ khác, theo chiều thuận của thời gian: lần ghé đầu ở $s_1$, rồi mỗi lần ghé một ô chuyển tới ô kế với xác suất của hành động. Tại $p=\tfrac12$:
$$
\begin{aligned}
n_1&=1+\tfrac12n_1+\tfrac12n_2,\\
n_2&=\tfrac12n_1+\tfrac12n_3,\\
n_3&=\tfrac12n_2,
\end{aligned}
$$
nên $n=(6;\,4;\,2)$ và $\mathbb E[T]=n_1+n_2+n_3=12=-J(\tfrac12)$. Các giá trị $p^*\approx0{,}59$, $J(p^*)\approx-11{,}6$, và $J(0{,}95)$, $J(0{,}05)$ nhỏ hơn $-44$ và $-82$, khớp Ví dụ 13.1 của Sutton và Barto. Ba lỗi thường gặp. Thứ nhất, quên rằng sang trái tại $s_1$ giữ tác tử ở $s_1$, viết $v_1=-1+p\,v_2$: tại $p=\tfrac12$ được $v=(-3;\,-4;\,-3)$, tức độ dài trung bình $3$, bằng độ dài của lượt ngắn nhất, điều không thể khi $p=\tfrac12$. Thứ hai, đảo hai hành động ở $s_1$ thay vì ở $s_2$: tại $p=\tfrac12$ vẫn được $J=-12$, nhưng cực đại thành $J\approx-8{,}82$ tại $p\approx0{,}72$, không khớp sách. Thứ ba, tối ưu riêng từng ô, quên rằng $p$ chung cho cả ba ô: lời giải thành chính sách tất định "phải, trái, phải" với $J=-3$, không thuộc lớp chính sách của bài. Định lý 04.18(c) và 04.29 cho một chính sách tất định tối ưu khi chính sách được phép phụ thuộc trạng thái và $\gamma<1$; ở đây đặc trưng gộp ba ô.
:::

### Bài tập 09.16. Đơn vị Bernoulli–logistic

**Mức độ:** vận dụng. Mục tiêu học tập 4 và 6. Bài thuộc mạch 4 của ghi chú: bài tính hàm điểm của một chính sách hai hành động và viết một cập nhật REINFORCE (Thuật toán 09.22); trên xe đua, xác suất chọn nhanh $\Lambda(o(s)\Delta)$ của Ví dụ 09.8 là một đơn vị như vậy. Trùng trang chiếu [Bài tập: đơn vị Bernoulli–logistic](lecture-09-double-dqn-va-gradient-chinh-sach.html#/4/12).

**Nguồn:** Sutton và Barto (2018), Bài tập 13.5, §13.7, tr. 336; câu (b) và (c) ở đây là câu (c) và (b) của sách.

::: exercise Bài tập 09.16 (Đơn vị Bernoulli–logistic)
Một đơn vị Bernoulli–logistic (Bernoulli-logistic unit) là một đơn vị ngẫu nhiên giống nơ-ron, dùng trong một số mạng nơ-ron nhân tạo. Tại bước $t$, đầu vào của nó là vector đặc trưng $x(S_t)\in\mathbb R^d$; đầu ra $A_t\in\{0,1\}$ có $\Pr(A_t=1)=P_t$ và $\Pr(A_t=0)=1-P_t$. Gọi $h(s,0,\theta)$, $h(s,1,\theta)$ là sở thích của hai hành động tại $s$, với hiệu $h(s,1,\theta)-h(s,0,\theta)=\theta^\top x(s)$, trong đó $\theta$ là vector trọng số của đơn vị; chính sách là softmax theo sở thích, $\pi_\theta(a\mid s)=e^{h(s,a,\theta)}/\bigl(e^{h(s,0,\theta)}+e^{h(s,1,\theta)}\bigr)$. Hàm logistic là $\Lambda(z)=1/(1+e^{-z})$.

- (a) Chứng minh $P_t=\pi_\theta(1\mid S_t)=\Lambda\bigl(\theta^\top x(S_t)\bigr)$.
- (b) Đặt $P=\pi_\theta(1\mid s)$. Tính $\nabla_\theta\log\pi_\theta(a\mid s)$ cho $a=1$ và $a=0$, rồi viết thành một biểu thức theo $a$, $P$ và $x(s)$. Kiểm kỳ vọng của biểu thức này theo $A\sim\pi_\theta(\cdot\mid s)$ bằng $0$.
- (c) Viết cập nhật REINFORCE sau từng bước của Sutton và Barto (§13.3), $\theta_{t+1}=\theta_t+\alpha\gamma^tG_t\psi_{\theta_t}(S_t,A_t)$, cho đơn vị này theo $A_t$, $P_t$ và $x(S_t)$; rồi viết hạng thứ $t$ của $\widehat g$ trong Thuật toán 09.22.
:::

::: hint Gợi ý Bài tập 09.16
(a) Chia tử và mẫu của softmax cho $e^{h(s,1,\theta)}$. (b) Tính đạo hàm của $\log P$ và $\log(1-P)$ theo $P$, gộp hai kết quả thành một biểu thức theo $a$ và $P$, rồi dùng quy tắc chuỗi qua $z=\theta^\top x(s)$, với $\Lambda'(z)=\Lambda(z)\bigl(1-\Lambda(z)\bigr)$.
:::

::: solution Lời giải Bài tập 09.16
**Câu (a).** Theo softmax,
$$
\begin{aligned}
\pi_\theta(1\mid s)&=\frac{e^{h(s,1,\theta)}}{e^{h(s,0,\theta)}+e^{h(s,1,\theta)}}\\
&=\frac{1}{1+e^{h(s,0,\theta)-h(s,1,\theta)}}\\
&=\frac1{1+e^{-\theta^\top x(s)}} .
\end{aligned}
$$
Với $s=S_t$ ta được $P_t=\Lambda\bigl(\theta^\top x(S_t)\bigr)$. Chỉ hiệu hai sở thích ảnh hưởng đến chính sách, vì cộng cùng một hằng vào mọi sở thích không đổi softmax.

**Câu (b).** Đặt $z=\theta^\top x(s)$, nên $P=\Lambda(z)$, $\partial P/\partial z=P(1-P)$ và $\nabla_\theta z=x(s)$. Với $a=1$, $\log\pi_\theta(1\mid s)=\log P$, nên
$$
\begin{aligned}
&\nabla_\theta\log\pi_\theta(1\mid s)\\
&\quad=\frac{P(1-P)}{P}\,x(s)\\
&\quad=(1-P)\,x(s).
\end{aligned}
$$
Với $a=0$, $\log\pi_\theta(0\mid s)=\log(1-P)$, nên
$$
\begin{aligned}
&\nabla_\theta\log\pi_\theta(0\mid s)\\
&\quad=-\frac{P(1-P)}{1-P}\,x(s)\\
&\quad=-P\,x(s).
\end{aligned}
$$
Hai trường hợp gộp thành
$$
\psi_\theta(s,a)=(a-P)\,x(s)
$$
với $a\in\{0,1\}$. Kỳ vọng theo $A\sim\pi_\theta(\cdot\mid s)$: $P(1-P)\,x(s)+(1-P)(-P)\,x(s)=0$, đúng Mệnh đề 09.16.

**Câu (c).** Theo Định lý 09.20, mẫu của gradient ứng với bước $t$ là $\gamma^tG_t\psi_t$. Thế (b) với $s=S_t$, $a=A_t$, $P=P_t$:
$$
\begin{aligned}
\theta_{t+1}&=\theta_t\\
&\quad+\alpha\,\gamma^t\,G_t\\
&\quad\cdot(A_t-P_t)\,x(S_t).
\end{aligned}
$$
Ở đây $P_t=\Lambda\bigl(\theta_t^\top x(S_t)\bigr)$ tính bằng $\theta_t$. Trong Thuật toán 09.22, hạng thứ $t$ của $\widehat g$ là $\gamma^tG_t(A_t-P_t)\,x(S_t)$, với $P_t$ tính tại $\theta$ cố định trong cả lượt; thuật toán cộng mọi hạng rồi cập nhật một lần.

**Kiểm tra lại.** Kết quả (b) cũng suy được từ Bài tập 09.13(a). Chỉ hiệu hai sở thích quan trọng, nên chọn $h(s,1,\theta)=\theta^\top x(s)$ và $h(s,0,\theta)=0$; khi đó $\nabla_\theta h(s,1,\theta)=x(s)$, $\nabla_\theta h(s,0,\theta)=0$, và Bài tập 09.13(a) cho $\psi_\theta(s,a)=\nabla_\theta h(s,a,\theta)-P\,x(s)$, tức $(1-P)\,x(s)$ khi $a=1$ và $-P\,x(s)$ khi $a=0$. Trên xe đua, "nhanh" đóng vai $a=1$, $P=\Lambda(o(s)\Delta)$ với đầu vào $o(s)$ và trọng số $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$; vì $\nabla_\theta\Delta=(-1;\,1)$, hàm điểm theo $\theta$ là $(a-P)\,o(s)\,(-1;\,1)$. Tại $\theta=0$, ở Nóng, chọn nhanh: $(1-\tfrac12)\cdot2\cdot(-1;\,1)=(-1;\,1)$, trùng $\psi(\mathrm N,\mathrm{nh})$ của mục 3.3. Ba lỗi thường gặp: dùng $a-P$ với nhãn $a\in\{1,2\}$ thay cho $\{0,1\}$: kỳ vọng của $(A-P)\,x(s)$ khác $0$, vì $\mathbb E[A]$ không còn bằng $P$; quên thừa số $x(s)$; quên $\gamma^t$ khi $\gamma<1$.
:::

## Tài liệu tham khảo

- Sutton, R. S., Barto, A. G. *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press, 2018. §6.7, Bài tập 6.13 (tr. 136); §9.2, phương trình (9.2) (tr. 199); §13.1, Ví dụ 13.1 (tr. 323) và Bài tập 13.1 (tr. 324); §13.2–13.3, (13.5), (13.8), Bài tập 13.2 (tr. 325–328) và Bài tập 13.3 (tr. 329); §13.7, Bài tập 13.5 (tr. 336).
- Ghi chú bài giảng Bài 09: Định nghĩa 09.11, 09.12, 09.13, 09.14; Mệnh đề 09.4, 09.15, 09.16; Định lý 09.20; Hệ quả 09.21, 09.23; Thuật toán 09.10, 09.22; Ví dụ 09.3, 09.8, 09.9, 09.10, 09.14.
