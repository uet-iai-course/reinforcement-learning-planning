# Bài tập Bài 07 — Xấp xỉ hàm

Tệp gồm chín bài, Bài tập 07.7–07.15, lấy từ bài tập các chương 9, 10 và 11 của Sutton và Barto (2018), *Reinforcement Learning: An Introduction*, ấn bản 2; số trang là trang in của sách. Số hiệu nối tiếp Bài tập 07.1–07.6 ở mục "Bài tập củng cố" của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-07/lecture-note.md&deck=lecture-07-xap-xi-ham.html); sáu bài đó dựng trên xe đua và mảnh hai trạng thái, giữ số hiệu và lời giải trong ghi chú, và không chép lại ở đây. Các bài xếp theo ba mức: nhận biết (07.7, 07.8); tính toán hoặc chứng minh (07.9–07.14); vận dụng vào bài toán Học tăng cường (07.15). Bài tập 07.10 dùng kết quả đếm của Bài tập 07.9; Bài tập 07.15 là bài lập trình trên phản ví dụ Baird. Bảng dưới xếp bài của tệp này và bài của ghi chú theo mạch của bộ trang chiếu; bài của ghi chú đứng sau chữ "ghi chú".

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 1. Mở đầu | [Mở phần](lecture-07-xap-xi-ham.html#/1/1) | — |
| 2. Dự đoán: sai số giá trị và Monte Carlo gradient | [Mở phần](lecture-07-xap-xi-ham.html#/2/1) | 07.7, 07.9, 07.10, 07.11, 07.12; ghi chú: 07.1, 07.2, 07.3 |
| 3. TD(0) bán gradient và điểm cố định chiếu | [Mở phần](lecture-07-xap-xi-ham.html#/3/1) | 07.13; ghi chú: 07.4 |
| 4. Điều khiển: Sarsa bán gradient | [Mở phần](lecture-07-xap-xi-ham.html#/4/1) | 07.8; ghi chú: 07.5 |
| 5. Q-learning bán gradient và bộ ba bất ổn | [Mở phần](lecture-07-xap-xi-ham.html#/5/1) | 07.14, 07.15; ghi chú: 07.6 |
| 6. Tổng kết | [Mở phần](lecture-07-xap-xi-ham.html#/6/1) | — |

## Hướng dẫn và ký hiệu

Ký hiệu, giả thiết và số hiệu theo ghi chú bài giảng Bài 07. Môi trường là một quá trình quyết định Markov (Markov decision process, MDP) mà tác tử không biết hàm động lực $p$; tác tử chỉ quan sát các bước $(S_t,A_t,R_{t+1},S_{t+1})$. Một lượt kết thúc tại thời điểm $T$; lợi tức là $G_t=R_{t+1}+\gamma G_{t+1}$ với $G_T=0$, và giá trị ở trạng thái kết thúc bằng $0$. Số thập phân viết với dấu phẩy; mã Python giữ dấu chấm.

Các định nghĩa dùng trong tệp:

- **Hàm giá trị tuyến tính** (Định nghĩa 07.3): $\hat v(s,w)=w^\top x(s)$, với vector đặc trưng $x(s)\in\mathbb R^d$ chọn trước, $x=0$ ở trạng thái kết thúc, và vector tham số $w\in\mathbb R^d$; $\nabla_w\hat v(s,w)=x(s)$. Một cập nhật $w'=w+\alpha\,e\,x(s)$ đổi giá trị ước lượng ở mọi trạng thái $s'$ một lượng $\alpha\,e\,x(s)^\top x(s')$ (Mệnh đề 07.5).
- **Giá trị hành động tuyến tính** (Định nghĩa 07.21): với $m$ hành động, đặc trưng cặp $x(s,a)=e_a\otimes x(s)\in\mathbb R^{dm}$ có khối thứ $a$ bằng $x(s)$, các khối khác bằng $0$; $\hat q(s,a,w)=w^\top x(s,a)$.
- **Sai số giá trị** (Định nghĩa 07.6, 07.7): $\overline{\mathrm{VE}}(w)=\sum_s\mu(s)\,[v_\pi(s)-\hat v(s,w)]^2$, với $\mu(s)$ là tỉ lệ số bước ở $s$ trong các lượt của $\pi$; cực tiểu của nó với hàm tuyến tính là $w_{\mathrm{MC}}$ (Mệnh đề 07.8).
- **Khung cập nhật chung:** $w\leftarrow w+\alpha\,[Y_t-\hat v(S_t,w)]\,\nabla_w\hat v(S_t,w)$, hay với $\hat q(S_t,A_t,w)$ thay cho $\hat v(S_t,w)$, với mục tiêu cập nhật $Y_t$ và bước học $\alpha>0$; Sutton và Barto viết $U_t$ cho $Y_t$, và gọi khung này là (9.7). Bốn thuật toán của chương khác nhau ở mục tiêu:
  - Monte Carlo gradient (Thuật toán 07.10): $Y_t=G_t$, cập nhật ở mọi lần ghé sau khi lượt kết thúc; $G_t$ không chứa $w$, nên mỗi cập nhật là một bước gradient ngẫu nhiên của $\overline{\mathrm{VE}}$ (Mệnh đề 07.9);
  - TD(0) bán gradient (Thuật toán 07.15): $Y_t=R_{t+1}+\gamma\,\hat v(S_{t+1},w)$;
  - Sarsa bán gradient (Thuật toán 07.23): $Y_t=R_{t+1}+\gamma\,\hat q(S_{t+1},A_{t+1},w)$, với $A_{t+1}$ do chính sách ε-tham lam theo $\hat q$ chọn trước khi cập nhật;
  - Q-learning bán gradient (Định nghĩa 07.26, Thuật toán 07.27): $Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$;
  - ba mục tiêu cuối chứa $w$ và được giữ như hằng số khi lấy đạo hàm: đó là **cập nhật bán gradient** (Định nghĩa 07.14); cả ba bằng $R_{t+1}$ khi $S_{t+1}$ kết thúc, và $\delta_t=Y_t-\hat v(S_t,w)$ hay $Y_t-\hat q(S_t,A_t,w)$ là sai số TD.
- **Chính sách ε-tham lam** theo $\hat q$ (Định nghĩa 06.5): ở trạng thái $s$, mỗi hành động có xác suất $\varepsilon/m$, phần $1-\varepsilon$ còn lại chia đều cho các hành động đạt $\max_a\hat q(s,a,w)$.
- **Chính sách hành vi** $b$ chọn các hành động sinh dữ liệu; **chính sách đích** $\pi$ là chính sách mà mục tiêu cập nhật ước lượng giá trị; **học khác chính sách** cho phép $b\ne\pi$, học theo chính sách là trường hợp riêng $b=\pi$ (Định nghĩa 06.20).

**Xe đua** (Ví dụ 07.2), dùng ở Bài tập 07.7, 07.12, 07.13 và 07.14. Trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$) và Quá nhiệt ($\mathrm Q$, trạng thái kết thúc); ở Mát và Nóng, người lái chọn chậm ($\mathrm{ch}$) hay nhanh ($\mathrm{nh}$); $\gamma=\tfrac12$.

- Lái chậm ở Mát: phần thưởng $1$, ở lại Mát.
- Lái nhanh ở Mát: phần thưởng $2$, sang Mát hay Nóng, mỗi trạng thái với xác suất $\tfrac12$.
- Lái chậm ở Nóng: phần thưởng $1$, sang Mát hay Nóng, mỗi trạng thái với xác suất $\tfrac12$.
- Lái nhanh ở Nóng: phần thưởng $-10$, vào Quá nhiệt.

Chính sách chọn đều $\pi_{\mathrm{deu}}$ chọn mỗi hành động với xác suất $\tfrac12$; mọi lượt bắt đầu ở Mát. Dưới $\pi_{\mathrm{deu}}$: $v_\pi=(\tfrac{24}{17};-\tfrac{84}{17})$ và $\mu=(\tfrac34;\tfrac14)$, viết theo thứ tự (Mát; Nóng). Mức nóng là đặc trưng một chiều $x(\mathrm M)=1$, $x(\mathrm N)=2$, $x(\mathrm Q)=0$; với nó, $w_{\mathrm{MC}}=-\tfrac{96}{119}$, $\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{13068}{2023}$ (Ví dụ 07.5, Mệnh đề 07.8), điểm cố định TD là $w_{\mathrm{TD}}=-\tfrac{36}{35}$ và $\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\tfrac{331056}{50575}$ (Ví dụ 07.11, 07.12). Đặc trưng chỉ thị là $x(\mathrm M)=(1;0)$, $x(\mathrm N)=(0;1)$. Hai lượt:

| Lượt | Dãy | Lợi tức $(G_0,G_1,\dots)$ |
|---|---|---|
| lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(\tfrac74,-\tfrac12,-3,-10)$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(-\tfrac12,-3,-10)$ |

Mỗi mũi tên ghi hành động và phần thưởng của bước.

**Đặc trưng đa thức** (Sutton và Barto 2018, (9.17), tr. 211), dùng ở Bài tập 07.9 và 07.10. Mỗi trạng thái $s$ ứng với $k$ số thực $s_1,\dots,s_k$; với số nguyên $n\ge0$, đặc trưng thứ $i$ của cơ sở đa thức bậc $n$ (order-$n$ polynomial basis) là $x_i(s)=\prod_{j=1}^ks_j^{c_{i,j}}$, với mỗi $c_{i,j}\in\{0,1,\dots,n\}$.

**Mã hóa ô xếp** (tile coding; Sutton và Barto 2018, §9.5.4, tr. 217), dùng ở Bài tập 07.11. Mã hóa dùng nhiều lưới (tiling); mỗi lưới chia không gian trạng thái thành các ô (tile) rời nhau, nên mỗi trạng thái nằm trong đúng một ô của mỗi lưới. Vector đặc trưng có một thành phần nhị phân cho mỗi ô của mỗi lưới, bằng $1$ khi $s$ nằm trong ô đó và bằng $0$ ở chỗ khác.

**Quy tắc chọn bước học** (Sutton và Barto 2018, (9.19), tr. 223), dùng ở Bài tập 07.11 và 07.12. Khi muốn học trong khoảng $\tau$ lần gặp các vector đặc trưng gần như nhau, bước học của các phương pháp gradient ngẫu nhiên tuyến tính được chọn là $\alpha=\bigl(\tau\,\mathbb E[x^\top x]\bigr)^{-1}$, với $x$ là vector đặc trưng ngẫu nhiên lấy theo cùng phân phối với các vector đặc trưng của cập nhật.

**Phản ví dụ Baird** (Sutton và Barto 2018, Hình 11.1, tr. 261–262), dùng ở Bài tập 07.15; dữ kiện nêu lại trong đề bài.

## Mức nhận biết

### Bài tập 07.7. Phương pháp dạng bảng là trường hợp riêng của xấp xỉ tuyến tính

**Mức độ:** nhận biết. Mục tiêu học tập 1 và 3 của ghi chú bài giảng; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 9.1, §9.4, tr. 209; câu (b) thêm phần tính trên xe đua.

::: exercise Bài tập 07.7 (Phương pháp dạng bảng là trường hợp riêng của xấp xỉ tuyến tính)
Cho tập trạng thái không kết thúc hữu hạn $\mathcal S=\{s_1,\dots,s_n\}$. Phương pháp dạng bảng của Bài 05 lưu một số $V(s)$ cho mỗi trạng thái và, với một mục tiêu $Y_t$, cập nhật $V(S_t)\leftarrow V(S_t)+\alpha\,[Y_t-V(S_t)]$, các ô khác giữ nguyên. Xấp xỉ tuyến tính dùng $\hat v(s,w)=w^\top x(s)$ và cập nhật $w\leftarrow w+\alpha\,[Y_t-\hat v(S_t,w)]\,x(S_t)$.

- (a) Chỉ ra vector đặc trưng $x(s)$ và số chiều $d$ để mọi bảng $V$ trên $\mathcal S$ viết được thành $\hat v(\cdot,w)$ với một $w$, và để cập nhật tuyến tính trùng cập nhật dạng bảng.
- (b) Xe đua có hai trạng thái không kết thúc, Mát ($\mathrm M$) và Nóng ($\mathrm N$), và $\gamma=\tfrac12$. Với đặc trưng chỉ thị $x(\mathrm M)=(1;0)$, $x(\mathrm N)=(0;1)$ và $\alpha=\tfrac13$, chạy Monte Carlo gradient lần ghé đầu tiên từ $w=(0;0)$ trên hai lượt dưới đây, lượt 1 trước: trong mỗi lượt, mỗi trạng thái được cập nhật một lần, ở lần ghé đầu tiên, với lợi tức tính từ lần ghé đó. Ghi $w$ sau mỗi lượt, rồi so với Monte Carlo lần ghé đầu tiên dạng bảng, bước học hằng $\tfrac13$, trên cùng hai lượt.

| Lượt | Trạng thái $S_0,S_1,\dots$ | Lợi tức $G_0,G_1,\dots$ |
|---|---|---|
| lượt 1 | $\mathrm M,\mathrm N,\mathrm M,\mathrm N$ | $\tfrac74,-\tfrac12,-3,-10$ |
| lượt 2 | $\mathrm M,\mathrm M,\mathrm N$ | $-\tfrac12,-3,-10$ |
:::

::: hint Gợi ý Bài tập 07.7
Mỗi thành phần của $w$ đóng vai một ô của bảng. Với (b), tìm thời điểm $t$ của lần ghé đầu tiên ở Mát và ở Nóng trong mỗi lượt.
:::

::: solution Lời giải Bài tập 07.7
**Câu (a).** Chọn $d=n$ và $x(s_j)=e_j$, vector đơn vị thứ $j$ của $\mathbb R^n$ (đặc trưng chỉ thị). Khi đó $\hat v(s_j,w)=w_j$, và với một bảng $V$, vector $w=(V(s_1);\dots;V(s_n))$ cho $\hat v(\cdot,w)=V$. Khi $S_t=s_j$, cập nhật tuyến tính là $w\leftarrow w+\alpha\,[Y_t-w_j]\,e_j$: chỉ thành phần $j$ đổi, đúng như cập nhật dạng bảng của ô $V(s_j)$, với mọi mục tiêu $Y_t$. Đó là Hệ quả 07.4 của ghi chú.

**Câu (b).** Lần ghé đầu tiên ở lượt 1 là Mát tại $t=0$ và Nóng tại $t=1$; ở lượt 2 là Mát tại $t=0$ và Nóng tại $t=2$. Với đặc trưng chỉ thị, bước ở Mát chỉ đổi $w_1$ và bước ở Nóng chỉ đổi $w_2$, theo $w_i\leftarrow w_i+\tfrac13\,[G_t-w_i]$:

- lượt 1, $t=0$, Mát, $G_0=\tfrac74$: $w_1=0+\tfrac13\bigl(\tfrac74-0\bigr)=\tfrac7{12}$;
- lượt 1, $t=1$, Nóng, $G_1=-\tfrac12$: $w_2=0+\tfrac13\bigl(-\tfrac12-0\bigr)=-\tfrac16$;
- sau lượt 1: $w=(\tfrac7{12};-\tfrac16)$;
- lượt 2, $t=0$, Mát, $G_0=-\tfrac12$: $w_1=\tfrac7{12}+\tfrac13\bigl(-\tfrac12-\tfrac7{12}\bigr)=\tfrac29$;
- lượt 2, $t=2$, Nóng, $G_2=-10$: $w_2=-\tfrac16+\tfrac13\bigl(-10+\tfrac16\bigr)=-\tfrac{31}9$;
- sau lượt 2: $w=(\tfrac29;-\tfrac{31}9)$.

Monte Carlo lần ghé đầu tiên dạng bảng với bước hằng $\tfrac13$ làm đúng bốn phép tính trên, với $V(\mathrm M)$ thay $w_1$ và $V(\mathrm N)$ thay $w_2$, nên cho cùng $(V(\mathrm M);V(\mathrm N))=(\tfrac7{12};-\tfrac16)$ sau lượt 1 và $(\tfrac29;-\tfrac{31}9)$ sau lượt 2.

**Kiểm tra lại.** Mỗi cập nhật viết được thành $w_i\leftarrow\tfrac23\,w_i+\tfrac13\,G_t$. Ở bước cuối: $\tfrac23\cdot\bigl(-\tfrac16\bigr)+\tfrac13\cdot(-10)=-\tfrac19-\tfrac{30}9=-\tfrac{31}9$, khớp. Lỗi thường gặp:

- cập nhật ở mọi lần ghé: đó là Monte Carlo mọi lần ghé, và sau lượt 1 được $w=(-\tfrac{11}{18};-\tfrac{31}9)$ thay cho $(\tfrac7{12};-\tfrac16)$;
- dùng lợi tức của lần ghé cuối thay cho lần ghé đầu tiên: sau lượt 1 được $w=(-1;-\tfrac{10}3)$;
- dùng mức nóng $x(\mathrm M)=1$, $x(\mathrm N)=2$ thay cho đặc trưng chỉ thị: chỉ còn một tham số, bước đầu ở Mát đã đổi giá trị ước lượng ở Nóng, và sau lượt 1, $w=\tfrac7{12}+\tfrac13\bigl(-\tfrac12-\tfrac76\bigr)\cdot2=-\tfrac{19}{36}$, không cho lại bảng.
:::

### Bài tập 07.8. Monte Carlo cho điều khiển với xấp xỉ hàm trên xe leo núi

**Mức độ:** nhận biết. Mở rộng Mục tiêu học tập 3 của ghi chú bài giảng sang bài toán điều khiển; mạch 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 10.1, §10.2, tr. 248; dữ kiện của Ví dụ 10.1 (Mountain Car), §10.1, tr. 244–246.

::: exercise Bài tập 07.8 (Monte Carlo cho điều khiển với xấp xỉ hàm trên xe leo núi)
Sarsa bán gradient (Thuật toán 07.23) chọn hành động ε-tham lam theo $\hat q(\cdot,\cdot,w)$ và cập nhật sau mỗi bước
$$
\begin{aligned}
w\leftarrow w&+\alpha\,\bigl[Y_t-\hat q(S_t,A_t,w)\bigr]\\
&\cdot\nabla_w\hat q(S_t,A_t,w),
\end{aligned}
$$
với $Y_t=R_{t+1}+\gamma\,\hat q(S_{t+1},A_{t+1},w)$, và $Y_t=R_{t+1}$ khi $S_{t+1}$ kết thúc. Chương 10 của Sutton và Barto không cho mã giả của phương pháp Monte Carlo nào.

Bài toán xe leo núi (Mountain Car): một chiếc xe động cơ yếu phải lên đỉnh một con dốc cao. Trọng lực mạnh hơn động cơ, nên kể cả khi ga tối đa, xe không tăng tốc lên được đoạn dốc đứng; cách duy nhất là trước hết đi xa khỏi đích, lên sườn dốc đối diện bên trái, rồi ga tối đa để lấy đà lên đích. Phần thưởng bằng $-1$ ở mọi bước cho tới khi xe vượt vị trí đích trên đỉnh, và việc đó kết thúc lượt; lấy $\gamma=0{,}99$. Có ba hành động $A_t\in\{+1,-1,0\}$: ga tối đa về phía trước, ga tối đa lùi, không ga. Vị trí $z_t$ và vận tốc $\dot z_t$ cập nhật theo
$$
\begin{aligned}
\dot z_{t+1}&=\mathrm{bound}\bigl[\dot z_t+0{,}001A_t\\
&\qquad-0{,}0025\cos(3z_t)\bigr],\\
z_{t+1}&=\mathrm{bound}\bigl[z_t+\dot z_{t+1}\bigr],
\end{aligned}
$$
trong đó phép $\mathrm{bound}$ giữ $-1{,}2\le z_{t+1}\le0{,}5$ và $-0{,}07\le\dot z_{t+1}\le0{,}07$; khi $z_{t+1}$ chạm biên trái, $\dot z_{t+1}$ được đặt lại bằng $0$; khi $z_{t+1}$ chạm biên phải, xe tới đích. Mỗi lượt bắt đầu ở một vị trí ngẫu nhiên $z_0\in[-0{,}6,-0{,}4)$ với vận tốc $0$. Giá trị hành động là $\hat q(s,a,w)=w^\top x(s,a)$ với đặc trưng mã hóa ô xếp; mọi giá trị hành động khởi tạo bằng $0$, cao hơn mọi giá trị thật vì các giá trị thật đều âm, và $\varepsilon=0$. Khi nhiều hành động cùng đạt cực đại, chính sách tham lam chọn ngẫu nhiên đều trong các hành động đó. Trong lần chạy Sarsa bán gradient của Sutton và Barto (Hình 10.1), sau $428$ bước chưa lượt nào kết thúc; trong thời gian đó, các trạng thái đã ghé nhiều có giá trị ước lượng thấp hơn các trạng thái chưa ghé, nên tác tử liên tục bị đẩy tới trạng thái mới cho tới khi tìm được đích.

- (a) Mô tả phương pháp Monte Carlo cho điều khiển với xấp xỉ hàm.
- (b) Giải thích vì sao không cần mã giả riêng cho phương pháp đó.
- (c) Mô tả hoạt động của phương pháp đó trên bài toán xe leo núi, so với Sarsa bán gradient.
:::

::: hint Gợi ý Bài tập 07.8
Thay mục tiêu của Sarsa bằng lợi tức $G_t$, rồi xét cập nhật được thực hiện vào lúc nào. Với (c), xét chính sách mà tác tử dùng trong suốt lượt đầu khi $w$ chưa đổi.
:::

::: solution Lời giải Bài tập 07.8
**Câu (a).** Phương pháp dùng mục tiêu $Y_t=G_t$ trong cập nhật
$$
\begin{aligned}
w\leftarrow w&+\alpha\,\bigl[G_t-\hat q(S_t,A_t,w)\bigr]\\
&\cdot\nabla_w\hat q(S_t,A_t,w).
\end{aligned}
$$
Mỗi lượt được sinh trọn vẹn bằng chính sách ε-tham lam theo $\hat q(\cdot,\cdot,w)$ với $w$ giữ cố định. Khi lượt kết thúc, tác tử tính ngược $G_t=R_{t+1}+\gamma G_{t+1}$ từ $G_T=0$, rồi cập nhật lần lượt tại $t=0,\dots,T-1$. Lượt sau dùng $w$ mới, nên chính sách được cải thiện giữa các lượt. Mục tiêu $G_t$ không chứa $w$, nên đây không phải cập nhật bán gradient. Với chính sách đã sinh lượt, $G_t$ có kỳ vọng $q_\pi(S_t,A_t)$, nên mỗi cập nhật là một bước gradient ngẫu nhiên của sai số giá trị hành động của chính sách đó, như Mệnh đề 07.9 với cặp thay cho trạng thái; chính sách đổi giữa các lượt, nên mệnh đề không áp dụng nguyên văn cho cả quá trình học.

**Câu (b).** Phương pháp này là Thuật toán 07.10 (Monte Carlo gradient, mọi lần ghé) với $x(S_t)$ thay bằng $x(S_t,A_t)$, ghép với bước chọn hành động ε-tham lam của Thuật toán 07.23. Không có bước nào mới so với hai thuật toán đó, nên mã giả riêng không thêm thông tin.

**Câu (c).** Trong lượt đầu, $w$ không đổi cho tới khi lượt kết thúc. Vì $\hat q\equiv0$ và $\varepsilon=0$, mọi hành động đồng hạng ở mọi trạng thái, nên trong suốt lượt đầu tác tử chọn ngẫu nhiên đều trong ba hành động. Lượt đầu chỉ kết thúc khi dãy hành động ngẫu nhiên đó tình cờ đưa xe tới đích, và Monte Carlo không học gì trước thời điểm đó.

Sarsa cập nhật sau mỗi bước: khi $\hat q\approx0$, mục tiêu $-1+\gamma\,\hat q(S_{t+1},A_{t+1},w)\approx-1$ thấp hơn giá trị hiện tại của cặp vừa thử, nên giá trị của cặp đó giảm ngay, và tác tử bị đẩy sang cặp chưa thử ngay trong lượt đầu. Monte Carlo không có cơ chế này trong lượt đầu. Nếu lượt bị cắt ở một giới hạn số bước, Thuật toán 07.10 bỏ lượt đó vì không có lợi tức đúng (Nhận xét 07.11), nên Monte Carlo không học được gì từ các lượt chưa tới đích. Trên bài toán xe leo núi, Monte Carlo vì vậy không học được gì cho tới lượt đầu tiên tới đích, còn Sarsa học từ bước đầu tiên.

**Kiểm tra lại.** Lặp hai phương trình chuyển động của đề với chính sách chọn đều ba hành động, hạt giống $7$: $200$ lượt mô phỏng tới đích sau trung vị khoảng $32\,000$ bước, ít nhất $1\,561$ và nhiều nhất $294\,384$ bước. Đó là độ dài lượt đầu của Monte Carlo, và $w$ không đổi trong suốt các bước đó. Lỗi thường gặp:

- cho rằng Monte Carlo, như Sarsa, hạ giá trị cặp vừa thử ngay sau bước đầu. Với $8$ lưới và $\alpha=\tfrac{0{,}1}8$, một cập nhật Sarsa đổi giá trị của cặp đó một lượng $\alpha\,\delta_0\,\lVert x\rVert^2=\tfrac{0{,}1}8\cdot(-1)\cdot8=-0{,}1$, còn Monte Carlo giữ $\hat q=0$ ở mọi cặp cho tới hết lượt đầu;
- cho rằng ga tối đa về phía trước đủ đưa xe lên đích, nên một quy tắc phá hòa cố định vẫn kết thúc lượt đầu. Lặp hai phương trình trong $10^5$ bước từ $201$ vị trí đầu cách đều trong $[-0{,}6,-0{,}4)$: với $A_t\equiv+1$, vị trí lớn nhất là $z\approx-0{,}15$, còn $A_t\equiv-1$ và $A_t\equiv0$ không vượt $-0{,}40$; không hành động hằng nào tới $z=0{,}5$, nên với quy tắc đó lượt đầu không kết thúc và $w$ không bao giờ đổi;
- coi phần đã chạy của một lượt bị cắt ở $L=1\,000$ bước là một lượt hoàn chỉnh. Mục tiêu tại bước cuối của phần đó là $-1$, trong khi tại $t=0$ là $-\tfrac{1-0{,}99^{1000}}{0{,}01}\approx-100$, dù hai trạng thái đều chưa gần đích: các cặp gần chỗ cắt nhận giá trị quá cao.
:::

## Mức tính toán hoặc chứng minh

### Bài tập 07.9. Số đặc trưng của cơ sở đa thức

**Mức độ:** tính toán. Mở rộng mục Đọc thêm "Đặc trưng thường dùng" của ghi chú bài giảng, dựng vector đặc trưng theo Định nghĩa 07.3; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 9.2, §9.5.1, tr. 211; công thức (9.17), cùng trang.

::: exercise Bài tập 07.9 (Số đặc trưng của cơ sở đa thức)
Mỗi trạng thái $s$ ứng với $k$ số thực $s_1,\dots,s_k$. Với số nguyên $n\ge0$, đặc trưng thứ $i$ của cơ sở đa thức bậc $n$ là

$$
x_i(s)=\prod_{j=1}^ks_j^{c_{i,j}},
$$

với mỗi $c_{i,j}$ là một số nguyên thuộc $\{0,1,\dots,n\}$ (công thức (9.17) của Sutton và Barto).

- (a) Giải thích vì sao (9.17) xác định $(n+1)^k$ đặc trưng phân biệt khi số chiều là $k$.
- (b) Liệt kê các đặc trưng khi $k=2$, $n=1$.
:::

::: hint Gợi ý Bài tập 07.9
Mỗi đặc trưng được xác định bởi bộ số mũ $(c_{i,1},\dots,c_{i,k})$. Đếm số bộ như vậy bằng quy tắc nhân.
:::

::: solution Lời giải Bài tập 07.9
**Câu (a).** Mỗi đặc trưng $x_i$ ứng với một bộ số mũ $c_i=(c_{i,1},\dots,c_{i,k})\in\{0,1,\dots,n\}^k$, và mỗi bộ cho một đặc trưng. Mỗi trong $k$ tọa độ có $n+1$ lựa chọn, nên theo quy tắc nhân có $(n+1)^k$ bộ. Hai bộ khác nhau cho hai đơn thức khác nhau, tức hai hàm khác nhau trên $\mathbb R^k$, vì một đa thức bằng $0$ tại mọi điểm của $\mathbb R^k$ thì mọi hệ số của nó bằng $0$. Do đó có đúng $(n+1)^k$ đặc trưng phân biệt.

**Câu (b).** Với $k=2$, $n=1$, bốn bộ số mũ $(0,0)$, $(1,0)$, $(0,1)$, $(1,1)$ cho

$$
x(s)=(1;\ s_1;\ s_2;\ s_1s_2),
$$

gồm $(1+1)^2=4$ đặc trưng; đặc trưng $s_1s_2$ biểu diễn tương tác của hai biến.

**Kiểm tra lại.** Với $k=1$, (9.17) cho $1,s_1,s_1^2,\dots,s_1^n$, tức $n+1$ đặc trưng, khớp $(n+1)^1$. Lỗi thường gặp:

- chặn tổng số mũ thay cho số mũ của từng biến: số bộ có tổng không quá $n$ là $\binom{n+k}k$, nên với $k=2$, $n=1$ chỉ được $3$ đặc trưng $1,s_1,s_2$, thiếu $s_1s_2$, và với $k=3$, $n=2$ được $10$ thay cho $27$;
- cộng số lựa chọn của các tọa độ thay cho nhân: $(n+1)k$ cho $9$ thay cho $27$ khi $k=3$, $n=2$;
- bỏ số mũ $0$: $n^k$ cho $1$ thay cho $4$ khi $k=2$, $n=1$, và bỏ mất đặc trưng hằng $1$.
:::

### Bài tập 07.10. Bộ số mũ của một vector đặc trưng đa thức

**Mức độ:** tính toán. Mở rộng mục Đọc thêm "Đặc trưng thường dùng" của ghi chú bài giảng, dựng vector đặc trưng theo Định nghĩa 07.3; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 9.3, §9.5.1, tr. 211; công thức (9.17), cùng trang.

::: exercise Bài tập 07.10 (Bộ số mũ của một vector đặc trưng đa thức)
Mỗi trạng thái $s$ ứng với $k$ số thực $s_1,\dots,s_k$, và đặc trưng thứ $i$ của cơ sở đa thức bậc $n$ là $x_i(s)=\prod_{j=1}^ks_j^{c_{i,j}}$, với $c_{i,j}\in\{0,1,\dots,n\}$ (công thức (9.17) của Sutton và Barto). Xác định $n$ và các $c_{i,j}$ cho vector đặc trưng

$$
\begin{aligned}
x(s)=\bigl(&1;\ s_1;\ s_2;\ s_1s_2;\ s_1^2;\\
&s_2^2;\ s_1s_2^2;\ s_1^2s_2;\ s_1^2s_2^2\bigr).
\end{aligned}
$$
:::

::: hint Gợi ý Bài tập 07.10
Đọc số biến $k$ và số mũ lớn nhất của từng biến trong vector; so số thành phần với số $(n+1)^k$ của Bài tập 07.9.
:::

::: solution Lời giải Bài tập 07.10
Vector chỉ chứa $s_1$ và $s_2$, nên $k=2$. Số mũ lớn nhất của mỗi biến là $2$, nên $n=2$; trong (9.17), $n$ chặn số mũ của từng biến, không chặn tổng số mũ, nên thành phần $s_1^2s_2^2$ có tổng $4$ vẫn thuộc cơ sở bậc $2$. Bộ số mũ $c_i=(c_{i,1},c_{i,2})$ của chín thành phần, theo thứ tự trong vector, là

$$
\begin{aligned}
&(0,0),\ (1,0),\ (0,1),\\
&(1,1),\ (2,0),\ (0,2),\\
&(1,2),\ (2,1),\ (2,2).
\end{aligned}
$$

Chẳng hạn, thành phần thứ bảy $s_1s_2^2$ có $c_{7,1}=1$, $c_{7,2}=2$.

**Kiểm tra lại.** Vector có $9=(2+1)^2$ thành phần, và chín bộ trên khác nhau từng đôi, nên theo Bài tập 07.9 đây là toàn bộ cơ sở đa thức bậc $2$ với $k=2$. Lỗi thường gặp:

- đọc $n$ là tổng số mũ lớn nhất, ở đây $4$ từ $s_1^2s_2^2$: cơ sở bậc $4$ có $(4+1)^2=25$ thành phần, không khớp $9$;
- coi cơ sở bậc $2$ là các đơn thức có tổng số mũ không quá $2$: chỉ được $6$ đơn thức $1,s_1,s_2,s_1s_2,s_1^2,s_2^2$, và ba thành phần $s_1s_2^2$, $s_1^2s_2$, $s_1^2s_2^2$ của vector không có chỗ.
:::

### Bài tập 07.11. Bước học cho mã hóa ô xếp bảy chiều

**Mức độ:** tính toán. Mục tiêu học tập 1 của ghi chú bài giảng; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 9.5, §9.6, tr. 223; quy tắc (9.19), cùng trang; mã hóa ô xếp, §9.5.4, tr. 217.

::: exercise Bài tập 07.11 (Bước học cho mã hóa ô xếp bảy chiều)
Mã hóa ô xếp (tile coding) dùng nhiều lưới (tiling); mỗi lưới chia không gian trạng thái thành các ô (tile) rời nhau, nên mỗi trạng thái nằm trong đúng một ô của mỗi lưới. Vector đặc trưng $x(s)$ có một thành phần nhị phân cho mỗi ô của mỗi lưới, bằng $1$ khi $s$ nằm trong ô đó và bằng $0$ ở chỗ khác. Khi muốn học trong khoảng $\tau$ lần gặp các vector đặc trưng gần như nhau, Sutton và Barto đề nghị bước học của các phương pháp gradient ngẫu nhiên tuyến tính

$$
\alpha=\bigl(\tau\,\mathbb E[x^\top x]\bigr)^{-1},
\tag{9.19}
$$

với $x$ là vector đặc trưng ngẫu nhiên lấy theo cùng phân phối với các vector đặc trưng của cập nhật.

Một không gian trạng thái liên tục bảy chiều được mã hóa bằng ô xếp để ước lượng $\hat v(s,w)\approx v_\pi(s)$. Các chiều được cho là ít tương tác, nên mỗi chiều được chia riêng bằng tám lưới sọc (stripe tiling), mỗi lưới chia trục của một chiều thành các khoảng và bỏ qua sáu chiều còn lại, tổng cộng $7\cdot8=56$ lưới. Để tính tới tương tác từng cặp, mỗi cặp trong $\binom72=21$ cặp chiều được chia đồng thời bằng ô chữ nhật, hai lưới cho mỗi cặp. Tổng số lưới là $21\cdot2+56=98$. Vì còn nhiễu cần lấy trung bình, việc học cần diễn ra dần dần, khoảng $10$ lần gặp cùng một vector đặc trưng trước khi gần tới tiệm cận. Xác định bước học $\alpha$ và giải thích.
:::

::: hint Gợi ý Bài tập 07.11
Đếm số thành phần bằng $1$ của $x(s)$; với vector nhị phân, $x(s)^\top x(s)$ bằng số đó. Sau đó dùng Mệnh đề 07.5 để đọc ý nghĩa của $\alpha\,x(s)^\top x(s)$.
:::

::: solution Lời giải Bài tập 07.11
**Tính $x^\top x$.** Mỗi trạng thái nằm trong đúng một ô của mỗi lưới, và ô của các lưới khác nhau là các thành phần khác nhau của $x(s)$. Do đó $x(s)$ có đúng $98$ thành phần bằng $1$; vì các thành phần là $0$ hay $1$, $x(s)^\top x(s)=98$ ở mọi $s$, nên $\mathbb E[x^\top x]=98$.

**Bước học.** Với $\tau=10$, (9.19) cho

$$
\alpha=\frac1{10\cdot98}=\frac1{980}\approx0{,}00102 .
$$

**Lý do.** Theo Mệnh đề 07.5, một cập nhật tại $s$ với sai số $e=Y_t-\hat v(s,w)$ đổi giá trị ước lượng tại $s$ một lượng $\alpha\,e\,x(s)^\top x(s)=\tfrac{e}{10}$. Nếu cùng vector đặc trưng gặp lại với cùng mục tiêu $Y$, sai số sau mỗi lần nhân với $1-\tfrac1{10}=0{,}9$; sau $10$ lần, sai số còn $0{,}9^{10}\approx0{,}349$ lần ban đầu. Khi các mục tiêu có nhiễu, mỗi mục tiêu chỉ kéo giá trị ước lượng đi một phần mười sai số của nó, nên sau $k$ lần gặp, với giá trị ban đầu $\hat v_0$ và mục tiêu $Y_{k-j}$ gặp cách đây $j$ lần,

$$
\begin{aligned}
\hat v_k={}&0{,}9^k\,\hat v_0\\
&+\sum_{j=0}^{k-1}0{,}1\cdot0{,}9^{j}\,Y_{k-j}:
\end{aligned}
$$

giá trị ước lượng là trung bình có trọng số giảm dần của các mục tiêu gần nhất.

**Kiểm tra lại.** Mười mục tiêu gần nhất có tổng trọng số $\sum_{j=0}^{9}0{,}1\cdot0{,}9^{j}=1-0{,}9^{10}\approx0{,}651$, nên chúng quyết định khoảng hai phần ba giá trị ước lượng, đúng nghĩa "học trong khoảng $10$ lần gặp". Lỗi thường gặp:

- quên chia cho $x^\top x$, lấy $\alpha=\tfrac1{10}$: mỗi cập nhật dời giá trị ước lượng $\tfrac{98}{10}=9{,}8$ lần sai số, và sai số mới bằng $1-9{,}8=-8{,}8$ lần sai số cũ;
- đếm một lưới cho mỗi cặp chiều, được $21+56=77$ lưới và $\alpha=\tfrac1{770}$: khi đó $\alpha\,x^\top x=\tfrac{98}{770}=\tfrac7{55}\approx0{,}127$ thay cho $0{,}1$;
- nhân với $\tau$ thay cho chia, lấy $\alpha=\tfrac{10}{98}$: $\alpha\,x^\top x=10$, và sai số mới bằng $-9$ lần sai số cũ.
:::

### Bài tập 07.12. Bước học đưa sai số về không sau một cập nhật

**Mức độ:** chứng minh và tính toán. Mục tiêu học tập 1 của ghi chú bài giảng; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 9.6, §9.6, tr. 223; khung cập nhật (9.7), §9.3, tr. 202; quy tắc (9.19), tr. 223.

::: exercise Bài tập 07.12 (Bước học đưa sai số về không sau một cập nhật)
Cho hàm giá trị tuyến tính $\hat v(s,w)=w^\top x(s)$ và cập nhật $w_{t+1}=w_t+\alpha\,[Y_t-\hat v(S_t,w_t)]\,\nabla_w\hat v(S_t,w_t)$, với mục tiêu $Y_t$ tính trước cập nhật và giữ như hằng số trong cập nhật. Bước học được chọn theo (9.19), $\alpha=\bigl(\tau\,\mathbb E[x^\top x]\bigr)^{-1}$.

- (a) Chứng minh rằng nếu $\tau=1$ và $x(S_t)^\top x(S_t)=\mathbb E[x^\top x]$, thì sau một cập nhật, sai số tại $S_t$ bằng $0$, tức $\hat v(S_t,w_{t+1})=Y_t$.
- (b) Trên xe đua dưới $\pi_{\mathrm{deu}}$, $\mu=(\tfrac34;\tfrac14)$ và mức nóng $x(\mathrm M)=1$, $x(\mathrm N)=2$. Tính $\mathbb E_\mu[x^\top x]$ và $\alpha$ theo (9.19) với $\tau=1$. Với $\alpha$ đó, sai số tại $S_t$ sau một cập nhật bằng sai số trước cập nhật nhân với một hệ số; tính hệ số này khi $S_t=\mathrm M$ và khi $S_t=\mathrm N$.
- (c) Tìm $\alpha$ để một cập nhật ở Nóng đưa sai số tại Nóng về $0$, và tính hệ số của (b) ở Mát với $\alpha$ đó.
:::

::: hint Gợi ý Bài tập 07.12
Với hàm tuyến tính, $\nabla_w\hat v(S_t,w)=x(S_t)$. Tính $x(S_t)^\top w_{t+1}$, hoặc dùng Mệnh đề 07.5 với $s'=S_t$.
:::

::: solution Lời giải Bài tập 07.12
**Câu (a).** Đặt $x=x(S_t)$ và $e=Y_t-x^\top w_t$. Giả thiết $x^\top x=\mathbb E[x^\top x]$, cùng việc $\alpha$ xác định được theo (9.19), cho $\mathbb E[x^\top x]>0$, nên $x\ne0$ và $\alpha=\dfrac1{x^\top x}$. Với hàm tuyến tính, cập nhật là $w_{t+1}=w_t+\alpha\,e\,x$. Nhân trái với $x^\top$:

$$
\begin{aligned}
\hat v(S_t,w_{t+1})&=x^\top w_t+\alpha\,e\,x^\top x\\
&=x^\top w_t+e\\
&=Y_t .
\end{aligned}
$$

Dòng thứ nhất là Mệnh đề 07.5 với $s'=S_t$, dòng thứ hai thay $\alpha\,x^\top x=1$, dòng thứ ba dùng định nghĩa của $e$. Vậy sai số tại $S_t$ sau cập nhật là $Y_t-\hat v(S_t,w_{t+1})=0$.

**Câu (b).** $\mathbb E_\mu[x^\top x]=\tfrac34\cdot1^2+\tfrac14\cdot2^2=\tfrac74$, nên $\alpha=\tfrac47$. Theo Mệnh đề 07.5, cập nhật tại $s$ với sai số $e$ đổi $\hat v(s)$ một lượng $\alpha\,e\,x(s)^2$, nên sai số mới tại $s$ là $\bigl(1-\alpha\,x(s)^2\bigr)e$:

- ở Mát: $1-\tfrac47\cdot1=\tfrac37$, giá trị ước lượng dừng trước mục tiêu;
- ở Nóng: $1-\tfrac47\cdot4=-\tfrac97$, giá trị ước lượng vượt qua mục tiêu và sai số tăng về độ lớn.

Chẳng hạn, từ $w=0$, chuyển $\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ có mục tiêu $-10$ và $e=-10$; cập nhật cho $w=\tfrac47\cdot(-10)\cdot2=-\tfrac{80}7$, $\hat v(\mathrm N)=-\tfrac{160}7$ và sai số mới $-10+\tfrac{160}7=\tfrac{90}7=-\tfrac97\cdot(-10)$. Giả thiết $x(S_t)^\top x(S_t)=\mathbb E[x^\top x]$ của (a) sai ở cả hai trạng thái, vì $1\ne\tfrac74$ và $4\ne\tfrac74$, nên kết luận của (a) không áp dụng.

**Câu (c).** Sai số tại Nóng về $0$ khi $1-\alpha\cdot4=0$, tức $\alpha=\tfrac14$: đó là (a) với $x(\mathrm N)^\top x(\mathrm N)=4$ thay cho $\mathbb E[x^\top x]$. Với $\alpha=\tfrac14$, hệ số ở Mát là $1-\tfrac14\cdot1=\tfrac34$. Đây là bước học của các lượt chạy tay trong Ví dụ 07.7 và 07.10: mỗi cập nhật ở Nóng đặt $\hat v(\mathrm N)$ đúng bằng mục tiêu, nên sau chuyển cuối $\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ của mỗi lượt, $\hat v(\mathrm N)=-10$ và $w=-5$ (Bài tập 07.3 của ghi chú).

**Kiểm tra lại.** Với hai đặc trưng, $x(S_t)=(2;1)$, $w_t=(1;-1)$, $Y_t=5$ và $\alpha=\tfrac1{x^\top x}=\tfrac15$: $e=5-(2-1)=4$, $w_{t+1}=(1;-1)+\tfrac15\cdot4\cdot(2;1)=(\tfrac{13}5;-\tfrac15)$, và $\hat v(S_t,w_{t+1})=\tfrac{26}5-\tfrac15=5=Y_t$. Lỗi thường gặp ở (b):

- dùng $x(s)$ thay cho $x(s)^2$ trong lượng thay đổi: hệ số ở Nóng thành $1-\tfrac47\cdot2=-\tfrac17$ thay cho $-\tfrac97$;
- tính $(\mathbb E_\mu[x])^2=\bigl(\tfrac34+\tfrac12\bigr)^2=\tfrac{25}{16}$ thay cho $\mathbb E_\mu[x^\top x]$: $\alpha=\tfrac{16}{25}$, và hai hệ số thành $\tfrac9{25}$ ở Mát, $-\tfrac{39}{25}$ ở Nóng;
- lấy trung bình không cân theo $\mu$, $\tfrac{1+4}2=\tfrac52$: $\alpha=\tfrac25$, và hai hệ số thành $\tfrac35$, $-\tfrac35$.
:::

### Bài tập 07.13. Sai số lợi tức tại điểm cố định TD

**Mức độ:** tính toán. Mục tiêu học tập 2 và 5 của ghi chú bài giảng, mở rộng mục Đọc thêm "Sai số lợi tức"; mạch 3.

**Nguồn:** phát triển từ Sutton và Barto (2018), Bài tập 11.4, §11.6, tr. 275; đẳng thức (11.24) của bài đó là Bổ đề 07.32 của ghi chú.

::: exercise Bài tập 07.13 (Sai số lợi tức tại điểm cố định TD)
**Sai số lợi tức** (mean square return error) là trung bình của bình phương sai lệch giữa lợi tức và giá trị ước lượng trên mọi bước của rất nhiều lượt theo $\pi$:

$$
\begin{aligned}
&\overline{\mathrm{RE}}(w)=\frac1{\sum_s\eta(s)}\\
&\cdot\mathbb E_\pi\Bigl[\textstyle\sum_{t=0}^{T-1}\bigl(G_t-\hat v(S_t,w)\bigr)^2\Bigr].
\end{aligned}
$$

Bổ đề 07.32 của ghi chú cho $\overline{\mathrm{RE}}(w)=\overline{\mathrm{VE}}(w)+\sum_s\mu(s)\,\sigma^2(s)$, với $\sigma^2(s)=\operatorname{Var}_\pi(G_t\mid S_t=s)$; đó là đẳng thức (11.24) của Sutton và Barto.

- (a) Chứng minh rằng $\overline{\mathrm{RE}}(w)-\overline{\mathrm{RE}}(w')=\overline{\mathrm{VE}}(w)-\overline{\mathrm{VE}}(w')$ với mọi $w$, $w'$. Trên xe đua với mức nóng, tính $\overline{\mathrm{RE}}(w_{\mathrm{TD}})-\overline{\mathrm{RE}}(w_{\mathrm{MC}})$, và cho biết tham số nào trong hai tham số có sai số lợi tức nhỏ hơn.
- (b) Trên xe đua dưới $\pi_{\mathrm{deu}}$, đặt $\kappa(s)=\mathbb E_\pi[G_t^2\mid S_t=s]$, với $\kappa(\mathrm Q)=0$. Viết hai phương trình tuyến tính cho $\kappa(\mathrm M)$, $\kappa(\mathrm N)$, giải chúng, rồi kiểm rằng $\kappa(s)-v_\pi(s)^2$ cho lại $\sigma^2(\mathrm M)=\tfrac{108824}{28033}$ và $\sigma^2(\mathrm N)=\tfrac{810208}{28033}$ của mục Đọc thêm.
- (c) Tính đúng dạng phân số $\sum_s\mu(s)\,\sigma^2(s)$ và $\overline{\mathrm{RE}}(w_{\mathrm{TD}})$.

Dữ kiện xe đua: $\gamma=\tfrac12$, $v_\pi=(\tfrac{24}{17};-\tfrac{84}{17})$, $\mu=(\tfrac34;\tfrac14)$, $x(\mathrm M)=1$, $x(\mathrm N)=2$, $w_{\mathrm{MC}}=-\tfrac{96}{119}$ với $\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{13068}{2023}$, $w_{\mathrm{TD}}=-\tfrac{36}{35}$ với $\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\tfrac{331056}{50575}$; các chuyển như ở mục "Hướng dẫn và ký hiệu".
:::

::: hint Gợi ý Bài tập 07.13
Với (a), xem số hạng nào của Bổ đề 07.32 chứa $w$. Với (b), bình phương hai vế của $G_t=R_{t+1}+\gamma G_{t+1}$ rồi lấy kỳ vọng khi biết $S_t=s$. Khi biết $S_{t+1}=s'$, $G_{t+1}$ có kỳ vọng $v_\pi(s')$ và moment bậc hai $\kappa(s')$, và phần thưởng của mỗi chuyển trên xe đua là một số cố định; ở Quá nhiệt, $v_\pi=\kappa=0$.
:::

::: solution Lời giải Bài tập 07.13
**Câu (a).** Trong Bổ đề 07.32, số hạng $\sum_s\mu(s)\,\sigma^2(s)$ không chứa $w$, nên trừ hai đẳng thức tại $w$ và $w'$ được $\overline{\mathrm{RE}}(w)-\overline{\mathrm{RE}}(w')=\overline{\mathrm{VE}}(w)-\overline{\mathrm{VE}}(w')$. Trên xe đua, $\tfrac{13068}{2023}=\tfrac{326700}{50575}$, nên

$$
\begin{aligned}
&\overline{\mathrm{RE}}(w_{\mathrm{TD}})-\overline{\mathrm{RE}}(w_{\mathrm{MC}})\\
&\quad=\tfrac{331056}{50575}-\tfrac{326700}{50575}\\
&\quad=\tfrac{4356}{50575}\approx0{,}086 .
\end{aligned}
$$

Hiệu dương, nên $w_{\mathrm{MC}}$ có sai số lợi tức nhỏ hơn: $w_{\mathrm{MC}}$ cực tiểu hóa $\overline{\mathrm{VE}}$ (Mệnh đề 07.8), nên theo đẳng thức trên nó cũng cực tiểu hóa $\overline{\mathrm{RE}}$, còn điểm cố định TD thì không.

**Câu (b).** Bình phương $G_t=R_{t+1}+\gamma G_{t+1}$ được $G_t^2=R_{t+1}^2+2\gamma R_{t+1}G_{t+1}+\gamma^2G_{t+1}^2$. Một chuyển có phần thưởng $r$ tới $s'$ góp vào $\kappa(s)$ số hạng $r^2+2\gamma r\,v_\pi(s')+\gamma^2\kappa(s')$, nhân với xác suất của chuyển. Với $\gamma=\tfrac12$, số hạng đó là $r^2+r\,v_\pi(s')+\tfrac14\kappa(s')$:

- từ Mát, chậm, xác suất $\tfrac12$, tới Mát: $1+v_\pi(\mathrm M)+\tfrac14\kappa(\mathrm M)$;
- từ Mát, nhanh, xác suất $\tfrac14$, tới Mát: $4+2v_\pi(\mathrm M)+\tfrac14\kappa(\mathrm M)$;
- từ Mát, nhanh, xác suất $\tfrac14$, tới Nóng: $4+2v_\pi(\mathrm N)+\tfrac14\kappa(\mathrm N)$;
- từ Nóng, chậm, xác suất $\tfrac14$, tới Mát: $1+v_\pi(\mathrm M)+\tfrac14\kappa(\mathrm M)$;
- từ Nóng, chậm, xác suất $\tfrac14$, tới Nóng: $1+v_\pi(\mathrm N)+\tfrac14\kappa(\mathrm N)$;
- từ Nóng, nhanh, xác suất $\tfrac12$, tới Quá nhiệt: $(-10)^2=100$.

Cộng theo xác suất, chuyển các số hạng chứa $\kappa$ sang vế trái và thay $v_\pi(\mathrm M)=\tfrac{24}{17}$, $v_\pi(\mathrm N)=-\tfrac{84}{17}$. Vế phải của phương trình ở Mát là $\tfrac52+v_\pi(\mathrm M)+\tfrac12v_\pi(\mathrm N)=\tfrac{49}{34}$, của phương trình ở Nóng là $\tfrac{101}2+\tfrac14\bigl(v_\pi(\mathrm M)+v_\pi(\mathrm N)\bigr)=\tfrac{1687}{34}$:

$$
\begin{aligned}
\tfrac{13}{16}\,\kappa(\mathrm M)-\tfrac1{16}\,\kappa(\mathrm N)&=\tfrac{49}{34},\\
-\tfrac1{16}\,\kappa(\mathrm M)+\tfrac{15}{16}\,\kappa(\mathrm N)&=\tfrac{1687}{34}.
\end{aligned}
$$

Nhân hai phương trình với $16$: $13\,\kappa(\mathrm M)-\kappa(\mathrm N)=\tfrac{392}{17}$ và $-\kappa(\mathrm M)+15\,\kappa(\mathrm N)=\tfrac{13496}{17}$. Phương trình đầu cho $\kappa(\mathrm N)=13\,\kappa(\mathrm M)-\tfrac{392}{17}$; thế vào phương trình sau được $194\,\kappa(\mathrm M)=\tfrac{19376}{17}$, nên

$$
\begin{aligned}
\kappa(\mathrm M)&=\tfrac{9688}{1649}\approx5{,}875,\\
\kappa(\mathrm N)&=\tfrac{87920}{1649}\approx53{,}317.
\end{aligned}
$$

Với $28033=17^2\cdot97$ và $1649=17\cdot97$:

$$
\begin{aligned}
\sigma^2(\mathrm M)&=\tfrac{164696}{28033}-\tfrac{55872}{28033}\\
&=\tfrac{108824}{28033},\\
\sigma^2(\mathrm N)&=\tfrac{1494640}{28033}-\tfrac{684432}{28033}\\
&=\tfrac{810208}{28033},
\end{aligned}
$$

khớp mục Đọc thêm.

**Câu (c).**

$$
\begin{aligned}
&\sum_s\mu(s)\,\sigma^2(s)\\
&\quad=\tfrac34\cdot\tfrac{108824}{28033}+\tfrac14\cdot\tfrac{810208}{28033}\\
&\quad=\tfrac{284170}{28033}\approx10{,}137,\\
&\overline{\mathrm{RE}}(w_{\mathrm{TD}})\\
&\quad=\tfrac{331056}{50575}+\tfrac{284170}{28033}\\
&\quad=\tfrac{4814246}{288575}\approx16{,}683.
\end{aligned}
$$

Phần $10{,}137$ là phương sai của lợi tức, không đổi theo $w$; đổi từ $w_{\mathrm{TD}}$ sang $w_{\mathrm{MC}}$ chỉ giảm sai số lợi tức $0{,}086$, như (a).

**Kiểm tra lại.** Hàm $\overline{\mathrm{VE}}$ trên xe đua là hàm bậc hai với hệ số $\Sigma_\mu=\tfrac74$ và cực tiểu tại $w_{\mathrm{MC}}$, nên hiệu ở (a) cũng bằng $\tfrac74\,(w_{\mathrm{TD}}-w_{\mathrm{MC}})^2=\tfrac74\bigl(-\tfrac{132}{595}\bigr)^2=\tfrac{4356}{50575}$. Mô phỏng $200\,000$ lượt dưới $\pi_{\mathrm{deu}}$ bắt đầu ở Mát cho trung bình của $(G_t-w\,x(S_t))^2$ trên mọi bước bằng $16{,}678$ tại $w_{\mathrm{TD}}$ và $16{,}588$ tại $w_{\mathrm{MC}}$, với sai số chuẩn tính từ các lượt độc lập là $0{,}006$ và $0{,}008$; hiệu trên cùng các lượt là $0{,}090$ với sai số chuẩn $0{,}003$. Cả ba số lệch giá trị đúng $16{,}683$, $16{,}597$ và $0{,}086$ không quá $1{,}3$ sai số chuẩn. Lỗi thường gặp ở (b) và (c):

- bỏ số hạng chéo $2\gamma r\,v_\pi(s')$: hệ cho $\kappa=(\tfrac{704}{97};\tfrac{5272}{97})\approx(7{,}258;54{,}351)$ và $\overline{\mathrm{RE}}(w_{\mathrm{TD}})\approx17{,}978$;
- nhân $\kappa(s')$ với $\gamma$ thay cho $\gamma^2$: $\kappa\approx(14{,}048;58{,}713)$ và $\overline{\mathrm{RE}}(w_{\mathrm{TD}})\approx24{,}162$;
- cân phương sai đều $(\tfrac12;\tfrac12)$ thay cho $\mu$: $\overline{\mathrm{RE}}(w_{\mathrm{TD}})\approx22{,}938$.
:::

### Bài tập 07.14. Sarsa kỳ vọng bán gradient

**Mức độ:** tính toán. Mục tiêu học tập 6 của ghi chú bài giảng; mạch 5.

**Nguồn:** Sutton và Barto (2018), Bài tập 10.2, §10.2, tr. 248; quy tắc Sarsa kỳ vọng (6.9), §6.6, tr. 133.

::: exercise Bài tập 07.14 (Sarsa kỳ vọng bán gradient)
Sarsa kỳ vọng (Expected Sarsa) dạng bảng giống Q-learning, nhưng thay giá trị lớn nhất ở trạng thái kế bằng giá trị kỳ vọng theo xác suất chọn hành động của chính sách hiện tại $\pi$: ô $Q(S_t,A_t)$ được cộng thêm $\alpha\,\delta_t$, với

$$
\begin{aligned}
\delta_t={}&R_{t+1}-Q(S_t,A_t)\\
&+\gamma\sum_a\pi(a\mid S_{t+1})\\
&\quad\cdot Q(S_{t+1},a)
\end{aligned}
$$

(công thức (6.9) của Sutton và Barto), và $\delta_t=R_{t+1}-Q(S_t,A_t)$ khi $S_{t+1}$ kết thúc. Với $\hat q(s,a,w)=w^\top x(s,a)$ và $m$ hành động, chính sách $\pi_w$ là chính sách ε-tham lam theo $\hat q(\cdot,\cdot,w)$: mỗi hành động có xác suất $\varepsilon/m$, phần $1-\varepsilon$ chia đều cho các hành động đạt $\max_a\hat q(s,a,w)$.

- (a) Viết mã giả cho Sarsa kỳ vọng bán gradient một bước cho bài toán điều khiển, với $\pi=\pi_w$, theo cách viết của Thuật toán 07.23 và 07.27.
- (b) Viết mục tiêu của (a) theo $\varepsilon$, $m$, $\beta=\sum_a\hat q(S_{t+1},a,w)$ và $q_{\max}=\max_a\hat q(S_{t+1},a,w)$; suy ra mục tiêu khi $\varepsilon=0$.
- (c) Trên xe đua với $\gamma=\tfrac12$, hai hành động chậm, nhanh, đặc trưng cặp $x(s,a)=e_a\otimes x(s)$ theo mức nóng $x(\mathrm M)=1$, $x(\mathrm N)=2$, nên $\hat q(\mathrm M,a,w)=w_a$ và $\hat q(\mathrm N,a,w)=2w_a$ với $w=(w_{\mathrm{ch}};w_{\mathrm{nh}})$. Cho $w=(\tfrac58;\tfrac12)$, $\varepsilon=\tfrac12$, $\alpha=\tfrac14$ và chuyển $(S_t,A_t,R_{t+1},S_{t+1})=(\mathrm M,\mathrm{nh},2,\mathrm N)$. Tính mục tiêu Sarsa kỳ vọng, sai số TD và $w$ mới; so mục tiêu với mục tiêu Sarsa khi $A_{t+1}=\mathrm{nh}$ và với mục tiêu Q-learning trên cùng chuyển.
:::

::: hint Gợi ý Bài tập 07.14
Thay $Q$ trong (6.9) bằng $\hat q(\cdot,\cdot,w)$ và cập nhật theo $\nabla_w\hat q(S_t,A_t,w)$, như Định nghĩa 07.14. Với (b), mọi hành động đạt cực đại có cùng giá trị $q_{\max}$.
:::

::: solution Lời giải Bài tập 07.14
**Câu (a).** Mục tiêu trên chuyển $(S_t,A_t,R_{t+1},S_{t+1})$ là $Y_t=R_{t+1}$ khi $S_{t+1}$ kết thúc, và $Y_t=R_{t+1}+\gamma\,\bar q(S_{t+1},w)$ khi $S_{t+1}$ chưa kết thúc, với $\bar q(s',w)=\sum_a\pi_w(a\mid s')\,\hat q(s',a,w)$. Mã giả, với $x$, $\varepsilon$ hay lịch $\varepsilon_k$, và bước học $\alpha_k$ ở đầu vào như Thuật toán 07.23:

`SARSA-KỲ-VỌNG-BÁN-GRADIENT`$(\gamma,K,L)$
1. $w\leftarrow0$.
2. Với $k=1,\dots,K$:
   1. **Bắt đầu lượt:** quan sát $S_0$; $t\leftarrow0$.
   2. **Chọn và tương tác:** $A_t\leftarrow$ `CHỌN-ε-THAM-LAM`$(\hat q(S_t,\cdot,w),\varepsilon_k)$; thực hiện $A_t$, quan sát $R_{t+1}$, $S_{t+1}$.
   3. **Mục tiêu:** $Y_t\leftarrow$ `MỤC-TIÊU-KỲ-VỌNG`$(R_{t+1},S_{t+1},w,\gamma,\varepsilon_k)$.
   4. **Cập nhật:** $w\leftarrow$ `CẬP-NHẬT-GRADIENT`$(w,x(S_t,A_t),Y_t,\alpha_k)$.
   5. **Kiểm dừng lượt:** nếu $S_{t+1}$ kết thúc hoặc $t+1=L$, sang lượt mới; ngược lại $t\leftarrow t+1$, quay lại dòng 2.2.
3. Trả $w$.

`MỤC-TIÊU-KỲ-VỌNG`$(r,s',w,\gamma,\varepsilon)$
1. Nếu $s'$ kết thúc, trả $r$.
2. Tính $q_a\leftarrow\hat q(s',a,w)$ với mọi $a$; $q_{\max}\leftarrow\max_aq_a$; $\mathcal G\leftarrow\{a:q_a=q_{\max}\}$.
3. Với mỗi $a$: $\pi(a)\leftarrow\varepsilon/m+(1-\varepsilon)\,\mathbb 1\{a\in\mathcal G\}/\lvert\mathcal G\rvert$.
4. Trả $r+\gamma\sum_a\pi(a)\,q_a$.

`CẬP-NHẬT-GRADIENT`$(w,x,Y,\alpha)$ trả $w+\alpha\,[Y-w^\top x]\,x$ như Thuật toán 07.10, với $Y$ giữ như hằng số. Mục tiêu chứa $w$ qua $\hat q(S_{t+1},a,w)$, nên đây là cập nhật bán gradient (Định nghĩa 07.14). Mục tiêu không dùng hành động kế tiếp, nên, như Thuật toán 07.27 và khác Thuật toán 07.23, hành động ở $S_{t+1}$ được chọn ở dòng 2.2 của bước sau bằng $w$ đã cập nhật. Dòng 2 của `MỤC-TIÊU-KỲ-VỌNG` cần $m$ tích vô hướng, nên chi phí mỗi chuyển là $O(dm)$, như Thuật toán 07.23.

**Câu (b).** Gọi $\mathcal G$ là tập hành động đạt $q_{\max}$. Mỗi hành động có xác suất $\varepsilon/m$, và các hành động trong $\mathcal G$ chia thêm $1-\varepsilon$; mọi hành động trong $\mathcal G$ có giá trị $q_{\max}$, nên

$$
\begin{aligned}
\bar q(S_{t+1},w)&=\frac\varepsilon m\,\beta\\
&\quad+(1-\varepsilon)\,q_{\max},\\
Y_t&=R_{t+1}\\
&\quad+\gamma\,\bar q(S_{t+1},w)
\end{aligned}
$$

khi $S_{t+1}$ chưa kết thúc. Với $\varepsilon=0$, $Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$, đúng mục tiêu Q-learning của Định nghĩa 07.26. Với $\varepsilon>0$, mục tiêu là trung bình có trọng số của giá trị tham lam và giá trị trung bình của mọi hành động, và không phụ thuộc hành động kế tiếp được chọn.

**Câu (c).**

- Giá trị ở Nóng: $\hat q(\mathrm N,\mathrm{ch},w)=2\cdot\tfrac58=\tfrac54$, $\hat q(\mathrm N,\mathrm{nh},w)=2\cdot\tfrac12=1$; hành động tham lam là chậm.
- Xác suất theo $\pi_w$: $\pi_w(\mathrm{ch}\mid\mathrm N)=\tfrac14+\tfrac12=\tfrac34$, $\pi_w(\mathrm{nh}\mid\mathrm N)=\tfrac14$.
- Giá trị kỳ vọng: $\bar q(\mathrm N,w)=\tfrac34\cdot\tfrac54+\tfrac14\cdot1=\tfrac{19}{16}$.
- Mục tiêu: $Y_t=2+\tfrac12\cdot\tfrac{19}{16}=\tfrac{83}{32}$.
- Sai số TD: $\delta_t=\tfrac{83}{32}-\hat q(\mathrm M,\mathrm{nh},w)=\tfrac{83}{32}-\tfrac12=\tfrac{67}{32}$.
- Tham số mới: $x(\mathrm M,\mathrm{nh})=(0;1)$, nên chỉ $w_{\mathrm{nh}}$ đổi, $w_{\mathrm{nh}}=\tfrac12+\tfrac14\cdot\tfrac{67}{32}=\tfrac{131}{128}$, và $w=(\tfrac58;\tfrac{131}{128})$.

Trên cùng chuyển, Bài tập 07.5(a) của ghi chú cho mục tiêu Sarsa với $A_{t+1}=\mathrm{nh}$ là $\tfrac52=\tfrac{80}{32}$ và mục tiêu Q-learning là $\tfrac{21}8=\tfrac{84}{32}$. Mục tiêu Sarsa kỳ vọng $\tfrac{83}{32}$ nằm giữa hai số đó.

**Kiểm tra lại.** Công thức (b) với $m=2$, $\beta=\tfrac54+1=\tfrac94$, $q_{\max}=\tfrac54$ cho $\bar q=\tfrac14\cdot\tfrac94+\tfrac12\cdot\tfrac54=\tfrac{19}{16}$, khớp (c). Mục tiêu Sarsa kỳ vọng cũng là kỳ vọng của mục tiêu Sarsa khi $A_{t+1}\sim\pi_w(\cdot\mid\mathrm N)$: $\tfrac34\cdot\bigl(2+\tfrac12\cdot\tfrac54\bigr)+\tfrac14\cdot\bigl(2+\tfrac12\cdot1\bigr)=\tfrac34\cdot\tfrac{21}8+\tfrac14\cdot\tfrac52=\tfrac{83}{32}$. Lỗi thường gặp ở (c):

- dồn cả xác suất vào hành động tham lam: $\bar q=\tfrac54$ và $Y_t=\tfrac{21}8$, tức mục tiêu Q-learning, không phải Sarsa kỳ vọng;
- cho mỗi hành động xác suất $\varepsilon/m$ mà quên cộng $1-\varepsilon$ cho hành động tham lam: tổng xác suất chỉ là $\tfrac12$, $\bar q=\tfrac9{16}$ và $Y_t=\tfrac{73}{32}$;
- cho hành động tham lam xác suất $1-\varepsilon$ mà quên phần $\varepsilon/m$ của nó: $\pi_w(\mathrm{ch}\mid\mathrm N)=\tfrac12$, $\bar q=\tfrac78$ và $Y_t=\tfrac{39}{16}$.
:::

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 07.15. Q-learning bán gradient trên phản ví dụ Baird [Lập trình]

**Mức độ:** vận dụng. Mục tiêu học tập 7 của ghi chú bài giảng; mạch 5.

**Nguồn:** Sutton và Barto (2018), Bài tập 11.3, §11.2, tr. 264; phản ví dụ Baird, Hình 11.1 và 11.2, tr. 261–262.

::: exercise Bài tập 07.15 (Q-learning bán gradient trên phản ví dụ Baird)
Phản ví dụ Baird (Baird's counterexample) là một MDP có bảy trạng thái $s_1,\dots,s_7$ và hai hành động ở mọi trạng thái:

- hành động đứt nét ($\mathrm d$; tên theo nét vẽ của Hình 11.1 của Sutton và Barto) đưa tới một trong sáu trạng thái $s_1,\dots,s_6$, mỗi trạng thái với xác suất $\tfrac16$;
- hành động liền nét ($\mathrm l$) đưa tới $s_7$.

Mọi phần thưởng bằng $0$ và $\gamma=0{,}99$; MDP không có trạng thái kết thúc, và tác tử chạy một dãy bước liên tục từ một trạng thái đầu chọn đều trong bảy trạng thái. Chính sách hành vi $b$ chọn đứt nét với xác suất $\tfrac67$ và liền nét với xác suất $\tfrac17$ ở mọi trạng thái. Đặc trưng trạng thái $x(s)\in\mathbb R^8$ cho giá trị tuyến tính

$$
\begin{aligned}
w^\top x(s_i)&=2w_i+w_8\quad(i\le6),\\
w^\top x(s_7)&=w_7+2w_8,
\end{aligned}
$$

tức $x(s_1)=(2;0;0;0;0;0;0;1)$, …, $x(s_7)=(0;0;0;0;0;0;1;2)$. Giá trị hành động dùng đặc trưng cặp $x(s,a)=e_a\otimes x(s)\in\mathbb R^{16}$ của Định nghĩa 07.21: $w$ gồm hai khối $w_{\mathrm d}$, $w_{\mathrm l}\in\mathbb R^8$ và $\hat q(s,a,w)=w_a^\top x(s)$. Q-learning bán gradient một bước (Định nghĩa 07.26) cập nhật sau mỗi bước, với hành động do $b$ chọn,

$$
\begin{aligned}
w&\leftarrow w+\alpha\,\delta_t\,x(S_t,A_t),\\
\delta_t&=R_{t+1}\\
&\quad+\gamma\max_a\hat q(S_{t+1},a,w)\\
&\quad-\hat q(S_t,A_t,w),
\end{aligned}
$$

và chính sách đích là chính sách tham lam theo $\hat q(\cdot,\cdot,w)$. Khởi tạo cả hai khối bằng $(1;1;1;1;1;1;10;1)$, như Hình 11.2 của Sutton và Barto; $\alpha=0{,}01$.

- (a) Chứng minh rằng $q_*\equiv0$, rằng $w=0$ cho $\hat q(\cdot,\cdot,0)=q_*$, và rằng nếu $w=0$ thì mọi cập nhật giữ $w=0$.
- (b) Viết chương trình chạy Q-learning bán gradient $10\,000$ bước với hạt giống $0$, $1$, $2$, và in $\max_i\lvert w_i\rvert$, giá trị tuyệt đối lớn nhất của $16$ thành phần của $w$, sau $1\,000$, $2\,000$, $5\,000$ và $10\,000$ bước. Chỉ ra rằng các tham số phân kỳ.
- (c) Nêu ba yếu tố của bộ ba bất ổn có mặt trong thiết lập này.
:::

::: hint Gợi ý Bài tập 07.15
Với (b), mỗi bước chỉ đổi khối của hành động $A_t$ đã chọn; giữ $w$ thành một mảng hai hàng, mỗi hàng là một khối $8$ số. Với (c), so phân bố các cặp được cập nhật với chính sách mà mục tiêu ước lượng.
:::

::: solution Lời giải Bài tập 07.15
**Câu (a).** Mọi phần thưởng bằng $0$, nên mọi lợi tức bằng $0$ và $q_\pi\equiv0$ với mọi chính sách $\pi$; do đó $q_*\equiv0$. Với $w=0$, $\hat q(s,a,0)=0$ ở mọi cặp, nên $\hat q(\cdot,\cdot,0)=q_*$. Khi $w=0$, mục tiêu là $0+\gamma\max_a\hat q(S_{t+1},a,0)=0$ và $\hat q(S_t,A_t,0)=0$, nên sai số TD bằng $0$ và cập nhật giữ $w=0$. Lớp hàm tuyến tính chứa đúng nghiệm, và nghiệm đó là một điểm dừng của thuật toán.

**Câu (b).** Chương trình:

```python
import numpy as np

def baird_features():
    # x(s) của 7 trạng thái, mỗi hàng 8 số
    # v̂(s_i) = 2 w_i + w_8 (i = 1..6), v̂(s_7) = w_7 + 2 w_8
    X = np.zeros((7, 8))
    for i in range(6):
        X[i, i], X[i, 7] = 2, 1
    X[6, 6], X[6, 7] = 1, 2
    return X

def q_learning_baird(n_steps, alpha=0.01, gamma=0.99, seed=0):
    # Q-learning bán gradient, đặc trưng cặp e_a ⊗ x(s)
    # w[a]: khối 8 số của hành động a
    # a = 0: đứt nét (tới s_1..s_6), a = 1: liền nét (tới s_7)
    rng = np.random.default_rng(seed)
    X = baird_features()
    w = np.tile([1, 1, 1, 1, 1, 1, 10, 1.0], (2, 1))
    s = rng.integers(7)                      # trạng thái đầu chọn đều
    max_abs = []
    for _ in range(n_steps):
        a = 0 if rng.random() < 6 / 7 else 1  # hành vi b: 6/7 và 1/7
        s_next = rng.integers(6) if a == 0 else 6
        y = 0 + gamma * (w @ X[s_next]).max()  # phần thưởng 0
        w[a] += alpha * (y - w[a] @ X[s]) * X[s]  # chỉ khối a đổi
        s = s_next
        max_abs.append(float(np.abs(w).max()))
    return w, max_abs

for seed in range(3):
    w, max_abs = q_learning_baird(10000, seed=seed)
    print(seed, [round(max_abs[n - 1], 1) for n in (1000, 2000, 5000, 10000)])
```

Kết quả của $\max_i\lvert w_i\rvert$, với $\max_i\lvert w_i\rvert=10$ lúc đầu:

| Hạt giống | $1\,000$ bước | $2\,000$ bước | $5\,000$ bước | $10\,000$ bước |
|---|---:|---:|---:|---:|
| $0$ | $13{,}7$ | $31{,}3$ | $140{,}0$ | $907{,}3$ |
| $1$ | $12{,}8$ | $30{,}7$ | $153{,}9$ | $913{,}8$ |
| $2$ | $15{,}3$ | $34{,}8$ | $171{,}1$ | $1\,069{,}2$ |

Ở cả ba hạt giống, $\max_i\lvert w_i\rvert$ tăng qua cả bốn mốc và gấp khoảng sáu lần từ bước $5\,000$ tới bước $10\,000$; chạy tiếp với hạt giống $0$ cho $26\,412{,}1$ sau $20\,000$ bước và $769\,881{,}6$ sau $30\,000$ bước. Sau $10\,000$ bước với hạt giống $0$, $\hat q(s_7,\mathrm d,w)\approx1\,520{,}1$ và $\hat q(s_7,\mathrm l,w)\approx1\,816{,}1$, trong khi $q_*(s_7,\cdot)=0$: tham số phân kỳ, dù $w=0$ biểu diễn đúng $q_*$ theo (a). Thành phần $w_8$ của mỗi khối có mặt trong giá trị của cả bảy trạng thái, nên một cập nhật làm tăng giá trị ở $s_1,\dots,s_6$ cũng làm tăng giá trị ở $s_7$, tức tăng mục tiêu $\gamma\max_a\hat q(s_7,a,w)$ của các cập nhật sau.

**Câu (c).**

- **Xấp xỉ hàm:** $16$ tham số dùng chung cho $14$ cặp, và $w_8$ của mỗi khối có mặt ở mọi trạng thái; đặc trưng không phải đặc trưng chỉ thị của Hệ quả 07.22.
- **Bootstrap:** mục tiêu $\gamma\max_a\hat q(S_{t+1},a,w)$ chứa giá trị ước lượng hiện tại.
- **Học khác chính sách:** các cặp được cập nhật theo tần suất của $b$, với hành động đứt nét ở $\tfrac67$ số bước, còn mục tiêu ước lượng giá trị của chính sách tham lam theo $\hat q$; phân bố cập nhật khác phân bố do chính sách đích sinh ra (Định nghĩa 07.29).

Theo Nhận xét 07.30, bỏ một trong ba yếu tố thì tránh được bất ổn này.

**Kiểm tra lại.** Dưới $b$, mỗi bước tới $s_i$, $i\le6$, với xác suất $\tfrac67\cdot\tfrac16=\tfrac17$ và tới $s_7$ với xác suất $\tfrac17$, bất kể trạng thái hiện tại, nên phân bố trạng thái là đều, $\tfrac17$ mỗi trạng thái. Thay mỗi bước ngẫu nhiên bằng cập nhật kỳ vọng, cộng các hướng cập nhật của mọi cặp $(s,a)$ với trọng số $\tfrac17\,b(a\mid s)$ và mục tiêu kỳ vọng theo trạng thái kế, rồi lặp $10\,000$ lần với cùng $\alpha$ và cùng $w$ ban đầu: không còn yếu tố ngẫu nhiên, và $\max_i\lvert w_i\rvert$ bằng $14{,}1$; $32{,}8$; $151{,}6$; $1\,005{,}8$ sau $1\,000$, $2\,000$, $5\,000$, $10\,000$ lần, cùng tốc độ tăng với bảng trên. Thay dòng khởi tạo `w = np.tile(...)` bằng `w = np.zeros((2, 8))` thì chương trình giữ $w=0$ ở mọi bước, đúng (a). Lỗi thường gặp:

- trong mục tiêu, dùng hành động kế tiếp $A_{t+1}$ do $b$ chọn thay cho $\max_a$: đó là Sarsa bán gradient theo chính sách $b$, học theo chính sách, và với hạt giống $0$, $\max_i\lvert w_i\rvert$ giảm từ $10$ xuống $8{,}61$; $8{,}06$; $7{,}00$; $6{,}72$ sau $1\,000$, $2\,000$, $5\,000$, $10\,000$ bước, không phân kỳ;
- dùng một khối $w\in\mathbb R^8$ chung cho hai hành động, tức $\hat q(s,a,w)=w^\top x(s)$: mục tiêu thành $\gamma\,w^\top x(S_{t+1})$, đó là TD(0) bán gradient đánh giá $b$ theo chính sách, và với hạt giống $0$, $\max_i\lvert w_i\rvert$ còn $6{,}77$; $6{,}67$; $6{,}70$; $6{,}74$ ở bốn mốc.
:::

## Tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018). *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press:
  - Bài tập 9.1, §9.4, tr. 209 (Bài tập 07.7);
  - Bài tập 9.2 và 9.3, §9.5.1, tr. 211, công thức (9.17) (Bài tập 07.9, 07.10);
  - Bài tập 9.5 và 9.6, §9.6, tr. 223, quy tắc (9.19), cùng §9.5.4, tr. 217 (Bài tập 07.11, 07.12);
  - Bài tập 11.4, §11.6, tr. 275, đẳng thức (11.24) (phát triển ở Bài tập 07.13);
  - Bài tập 10.1 và 10.2, §10.2, tr. 248, cùng Ví dụ 10.1, tr. 244–246, và (6.9), §6.6, tr. 133 (Bài tập 07.8, 07.14);
  - Bài tập 11.3, §11.2, tr. 264, cùng phản ví dụ Baird, Hình 11.1 và 11.2, tr. 261–262 (Bài tập 07.15).
- [Ghi chú bài giảng Bài 07](material-viewer.html?doc=materials/lec-07/lecture-note.md&deck=lecture-07-xap-xi-ham.html): ký hiệu và các số hiệu được dẫn trong đề và lời giải.
