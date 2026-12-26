# Bài tập Bài 02 — Giao diện tác tử–môi trường

Tệp gồm mười lăm bài, Bài tập 02.9–02.23, đánh số tiếp theo tám bài tập củng cố của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-02/lecture-note.md&deck=lecture-02-giao-dien-tac-tu-moi-truong.html) (Bài tập 02.1–02.8) và không lặp đề bài nào của ghi chú. Bài tập 02.9–02.22 lấy từ bài tập chương 3 của Sutton và Barto (2018); mỗi bài ghi số bài, mục và trang của sách. Bài tập 02.23 dùng xe đua của ghi chú cho định hình theo thế năng, phần chương 3 của sách không có bài tập. Dữ kiện của mọi bài được chép lại trong khối đề. Các bài chia theo ba mức: nhận biết (02.9); tính toán hoặc chứng minh (02.10–02.17); vận dụng vào bài toán Học tăng cường (reinforcement learning) (02.18–02.23). Bảng dưới xếp mỗi bài vào mạch của bộ trang chiếu cung cấp kiến thức cuối cùng bài đó cần; bài của ghi chú đứng sau chữ "ghi chú".

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 1. Mở đầu | [Mở phần](lecture-02-giao-dien-tac-tu-moi-truong.html#/1/1) | — |
| 2. Mẫu chuyển và ranh giới tác tử–môi trường | [Mở phần](lecture-02-giao-dien-tac-tu-moi-truong.html#/2/1) | 02.18; ghi chú: 02.1 |
| 3. Tính Markov và quá trình quyết định Markov hữu hạn | [Mở phần](lecture-02-giao-dien-tac-tu-moi-truong.html#/3/1) | 02.9, 02.10, 02.19; ghi chú: 02.2, 02.3, 02.4 |
| 4. Lợi tức chiết khấu | [Mở phần](lecture-02-giao-dien-tac-tu-moi-truong.html#/4/1) | 02.11, 02.12, 02.13, 02.14; ghi chú: 02.5 |
| 5. Chính sách, giá trị trạng thái và giá trị hành động | [Mở phần](lecture-02-giao-dien-tac-tu-moi-truong.html#/5/1) | 02.15, 02.16; ghi chú: 02.6, 02.7 |
| 6. Thiết kế phần thưởng | [Mở phần](lecture-02-giao-dien-tac-tu-moi-truong.html#/6/1) | 02.17, 02.20, 02.21, 02.22, 02.23; ghi chú: 02.8 |
| 7. Tổng kết | [Mở phần](lecture-02-giao-dien-tac-tu-moi-truong.html#/7/1) | — |

## Hướng dẫn và ký hiệu

Ký hiệu, giả thiết và số hiệu theo ghi chú bài giảng Bài 02. Công thức của ghi chú được dẫn bằng số trong ngoặc, chẳng hạn (4.2); công thức của sách được ghi rõ "của sách". Số thập phân viết bằng dấu phẩy, chẳng hạn $0{,}5$.

**Mẫu chuyển, quỹ đạo và ranh giới** (Định nghĩa 02.1, 02.3, Nhận xét 02.2).

- $\mathcal S$ là tập trạng thái không kết thúc, $\mathcal S^+$ là $\mathcal S$ thêm các trạng thái kết thúc, $\mathcal A(s)$ là tập hành động hợp lệ ở $s$, $\mathcal R$ là tập giá trị phần thưởng.
- Ở bước $t$, môi trường ở trạng thái $S_t$, tác tử chọn $A_t\in\mathcal A(S_t)$, rồi môi trường trả phần thưởng $R_{t+1}$ và trạng thái kế $S_{t+1}$. Bộ bốn $(S_t,A_t,R_{t+1},S_{t+1})$ là một mẫu chuyển; phần thưởng của chuyển từ bước $t$ sang bước $t+1$ mang chỉ số $t+1$.
- Quỹ đạo $S_0,A_0,R_1,S_1,A_1,R_2,\dots$ kết thúc ở bước đầu tiên $T$ mà $S_T$ là trạng thái kết thúc; nếu không có bước như vậy, $T=\infty$. Cắt lượt là việc chương trình dừng ở bước $L$ đặt trước, khi $S_L$ còn là trạng thái không kết thúc.
- Nhiệm vụ là theo lượt nếu với mọi chính sách, quỹ đạo kết thúc với xác suất $1$; nếu không, nhiệm vụ là tiếp diễn.
- Mọi thứ tác tử không thay đổi tùy ý được thuộc môi trường; luật tính phần thưởng luôn thuộc môi trường.

**Tính Markov** (Định nghĩa 02.4, Mệnh đề 02.5). Lịch sử là $H_t=(O_0,A_0,R_1,O_1,\dots,A_{t-1},R_t,O_t)$, với $O_t$ là quan sát của tác tử. Một lịch sử là khả hữu nếu nó có xác suất dương khi tác tử chọn đều mọi hành động hợp lệ. Biểu diễn $X_t=f(H_t)$ có tính Markov nếu với mọi $t$ và mọi hành động $a$, hai lịch sử khả hữu $h$, $h'$ ở bước $t$ với $f(h)=f(h')$ luôn cho cùng phân phối của $(R_{t+1},X_{t+1})$ khi biết $A_t=a$. Lịch sử $X_t=H_t$ có tính Markov; khi $O_t=S_t$ ở mọi bước (quan sát đầy đủ), $X_t=O_t$ cũng có.

**Hàm động lực và quá trình quyết định Markov hữu hạn** (Định nghĩa 02.7, 02.8). Khi $\mathcal S^+$, các $\mathcal A(s)$ và $\mathcal R$ hữu hạn và luật của môi trường không đổi theo thời gian, hàm động lực của môi trường là
$$
p(s',r\mid s,a)=\Pr\bigl(S_{t+1}=s',\ R_{t+1}=r\mid S_t=s,\ A_t=a\bigr),
\tag{3.2}
$$
với $s\in\mathcal S$, $a\in\mathcal A(s)$, $s'\in\mathcal S^+$, $r\in\mathcal R$; vế phải như nhau ở mọi bước $t$ và không đổi khi lấy điều kiện thêm theo các bước trước $t$. Từ $p$ suy ra xác suất chuyển trạng thái và phần thưởng kỳ vọng
$$
\begin{aligned}
p(s'\mid s,a)&=\sum_{r\in\mathcal R}p(s',r\mid s,a),\\
r(s,a)&=\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}r\,p(s',r\mid s,a).
\end{aligned}
$$
Một quá trình quyết định Markov hữu hạn (MDP hữu hạn) là bộ $(\mathcal S,\mathcal A,p)$ gồm các tập hữu hạn trên và hàm động lực $p$.

**Lợi tức** (Định nghĩa 02.9, Mệnh đề 02.10). Cho hệ số chiết khấu $\gamma\in[0,1]$ và một quỹ đạo với thời điểm kết thúc $T\le\infty$, có $\lvert R_{t+1}\rvert\le R_{\max}$ với mọi $t$. Lợi tức chiết khấu từ bước $t\le T$ là
$$
G_t=\sum_{k=t+1}^{T}\gamma^{\,k-t-1}R_k=R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\cdots,
\tag{4.1}
$$
với $G_T=0$ khi $T<\infty$; định nghĩa loại trường hợp $T=\infty$ cùng $\gamma=1$. Coi mỗi trạng thái kết thúc là trạng thái hấp thụ, chỉ chuyển về chính nó với phần thưởng $0$, thì (4.1) viết chung là $G_t=\sum_{k=0}^{\infty}\gamma^kR_{t+k+1}$. Với mọi $t<T$,
$$
G_t=R_{t+1}+\gamma G_{t+1},
\tag{4.2}
$$
và nếu $\gamma<1$ thì $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$. Với $0\le\gamma<1$, $\sum_{k=0}^{\infty}\gamma^k=\frac1{1-\gamma}$ và $\sum_{k=1}^{\infty}\gamma^k=\frac{\gamma}{1-\gamma}$.

**Quy ước lợi tức khi $\gamma=1$.** Khi một đề cho $\gamma=1$ và xét một quỹ đạo không kết thúc, lợi tức của quỹ đạo đó là giới hạn của tổng riêng $R_1+\dots+R_n$ khi $n\to\infty$, có thể bằng $+\infty$ hoặc $-\infty$.

**Chính sách và giá trị** (Nhận xét 02.12; Định nghĩa 02.14, 02.15). Chính sách trên trạng thái $\pi$ gán cho mỗi $s\in\mathcal S$ một phân phối $\pi(\cdot\mid s)$ trên $\mathcal A(s)$; tác tử theo $\pi$ chọn $A_t=a$ với xác suất $\pi(a\mid s)$ khi $S_t=s$, bất kể các bước trước. Chính sách tất định viết $\pi(s)$ cho hành động được chọn ở $s$.

Giả thiết: $\gamma<1$, hoặc $\gamma=1$ và dưới $\pi$, từ mọi trạng thái, lượt kết thúc với xác suất $1$ và $\mathbb E_\pi\lvert G_0\rvert<\infty$. Khi đó
$$
v_\pi(s)=\mathbb E_\pi\bigl[G_t\mid S_t=s\bigr],
\tag{5.1}
$$
$$
q_\pi(s,a)=\mathbb E_\pi\bigl[G_t\mid S_t=s,\ A_t=a\bigr],
\tag{5.2}
$$
với $v_\pi(s)=0$ khi $s$ là trạng thái kết thúc. $\mathbb E_\pi$ là kỳ vọng khi mọi hành động từ bước $t$ (trừ hành động ấn định $A_t=a$ của $q_\pi$) được chọn theo $\pi$ và mọi cặp $(S_{k+1},R_{k+1})$ được sinh theo $p$. Hai vế không phụ thuộc $t$. Khi $\pi$ tất định, $q_\pi(s,\pi(s))=v_\pi(s)$. Chính sách $\pi$ tốt hơn $\pi'$ nếu $v_\pi(s)\ge v_{\pi'}(s)$ với mọi $s\in\mathcal S$ và lớn hơn hẳn ở ít nhất một trạng thái.

**Xe đua ba trạng thái** (Ví dụ 02.1, 02.5, 02.9–02.11). Xe ở một trong ba mức nhiệt: Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$). Lượt bắt đầu ở $\mathrm M$; $\mathrm Q$ là trạng thái kết thúc, nên lượt dừng khi xe vào $\mathrm Q$ và $v_\pi(\mathrm Q)=0$. Ở $\mathrm M$ và $\mathrm N$, người lái chọn chậm ($\mathrm{ch}$) hoặc nhanh ($\mathrm{nh}$). Luật của môi trường:

| Trạng thái | Hành động | Trạng thái kế | Phần thưởng | Xác suất |
|---|---|---|---:|---:|
| $\mathrm M$ | chậm | $\mathrm M$ | $1$ | $1$ |
| $\mathrm M$ | nhanh | $\mathrm M$ | $2$ | $\tfrac12$ |
| $\mathrm M$ | nhanh | $\mathrm N$ | $2$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm M$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm N$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | nhanh | $\mathrm Q$ | $-10$ | $1$ |

Như vậy $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathcal S^+=\{\mathrm M,\mathrm N,\mathrm Q\}$, $\mathcal R=\{1,2,-10\}$, $R_{\max}=10$, và $r(\mathrm M,\mathrm{ch})=1$, $r(\mathrm M,\mathrm{nh})=2$, $r(\mathrm N,\mathrm{ch})=1$, $r(\mathrm N,\mathrm{nh})=-10$. Khi đề không nói khác, $\gamma=\tfrac12$. Ba chính sách tất định và giá trị của chúng:

| Chính sách | Ở $\mathrm M$ | Ở $\mathrm N$ | $v_\pi(\mathrm M)$ | $v_\pi(\mathrm N)$ |
|---|---|---|---:|---:|
| $\pi_1$ | nhanh | chậm | $3{,}5$ | $2{,}5$ |
| $\pi_{\mathrm{ch}}$ (luôn chậm) | chậm | chậm | $2$ | $2$ |
| $\pi_{\mathrm{nh}}$ (luôn nhanh) | nhanh | nhanh | $-\tfrac23$ | $-10$ |

Giá trị hành động của $\pi_1$: $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$, $q_{\pi_1}(\mathrm M,\mathrm{nh})=3{,}5$, $q_{\pi_1}(\mathrm N,\mathrm{ch})=2{,}5$, $q_{\pi_1}(\mathrm N,\mathrm{nh})=-10$. Dưới $\pi_1$ và $\pi_{\mathrm{ch}}$, xe không bao giờ vào Quá nhiệt. Khi người lái chỉ thấy đèn báo, quan sát là $O_t=0$ ở Mát và Nóng, $O_t=1$ ở Quá nhiệt.

**Robot thu gom lon** (Bài tập 02.10, 02.15). Mức pin cao là $\mathrm H$, mức pin thấp là $\mathrm L$; các hành động tìm, chờ, sạc là $\mathrm{tim}$, $\mathrm{cho}$, $\mathrm{sac}$; $r_{\mathrm{tim}}$ và $r_{\mathrm{cho}}$ là số lon kỳ vọng thu được khi tìm và khi chờ.

**Hằng số cộng và chi phí.** $b$ là hằng số cộng vào mọi phần thưởng; $c\ge0$ là chi phí mỗi bước, tức $b=-c$ (Mệnh đề 02.18, Ví dụ 02.12).

## Mức nhận biết

### Bài tập 02.9. Điều kiện tổng của hàm động lực trong nhiệm vụ theo lượt

**Mức độ:** nhận biết; mục tiêu học tập 3; mạch 3.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.5, §3.3, trang 55; đẳng thức (3.3), §3.1, trang 49.

::: exercise Bài tập 02.9 (Điều kiện tổng của hàm động lực trong nhiệm vụ theo lượt)
Hàm động lực $p(s',r\mid s,a)$ của một nhiệm vụ tiếp diễn thỏa
$$
\sum_{s'\in\mathcal S}\sum_{r\in\mathcal R}p(s',r\mid s,a)=1
$$
với mọi $s\in\mathcal S$ và $a\in\mathcal A(s)$. Trong nhiệm vụ theo lượt, $\mathcal S$ là tập trạng thái không kết thúc và $\mathcal S^+$ là $\mathcal S$ thêm các trạng thái kết thúc.

- (a) Viết lại đẳng thức trên cho nhiệm vụ theo lượt.
- (b) Giải thích vì sao miền lấy tổng của $s'$ đổi, còn miền của $s$ giữ nguyên.
:::

::: hint Gợi ý Bài tập 02.9
Từ một trạng thái không kết thúc, bước kế tiếp có thể đưa môi trường vào trạng thái kết thúc; ở trạng thái kết thúc, quỹ đạo dừng và không còn hành động nào.
:::

::: solution Lời giải Bài tập 02.9
**Câu (a).** Với mọi $s\in\mathcal S$ và $a\in\mathcal A(s)$,
$$
\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}p(s',r\mid s,a)=1 .
$$

**Câu (b).** Với $s\in\mathcal S$ và $a\in\mathcal A(s)$, trạng thái kế $S_{t+1}$ có thể là trạng thái kết thúc, nên phân phối của cặp $(S_{t+1},R_{t+1})$ nằm trên $\mathcal S^+\times\mathcal R$. Tổng chỉ theo $s'\in\mathcal S$ bỏ sót xác suất vào trạng thái kết thúc, và nhỏ hơn $1$ khi xác suất đó dương. Miền của $s$ vẫn là $\mathcal S$: theo Định nghĩa 02.3, quỹ đạo dừng ở trạng thái kết thúc đầu tiên, nên không có hành động nào được chọn ở đó và $p(\cdot,\cdot\mid s,a)$ không cần xác định khi $s$ là trạng thái kết thúc. Đẳng thức ở câu (a) là điều kiện tổng của Định nghĩa 02.7.

**Kiểm tra lại.** Ở xe đua, cặp (Nóng, nhanh) chỉ cho kết quả $(\mathrm Q,-10)$, với xác suất $1$, và $\mathrm Q\notin\mathcal S$. Tổng theo $s'\in\mathcal S$ bằng $0$, tổng theo $s'\in\mathcal S^+$ bằng $1$. Hai lỗi thường gặp: đổi cả miền của $s$ thành $\mathcal S^+$, dù ở $\mathrm Q$ không có hành động nào; và kiểm tổng theo $s'$ với một giá trị $r$ cố định, thay cho tổng theo mọi cặp $(s',r)$.
:::

## Mức tính toán hoặc chứng minh

### Bài tập 02.10. Hàm động lực của robot thu gom lon

**Mức độ:** tính toán; mục tiêu học tập 3; mạch 3.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.4, §3.1, trang 53; dữ kiện của Ví dụ 3.3, trang 52.

::: exercise Bài tập 02.10 (Hàm động lực của robot thu gom lon)
Một robot thu gom lon rỗng trong văn phòng. Trạng thái là mức pin, cao ($\mathrm H$) hoặc thấp ($\mathrm L$), nên $\mathcal S=\{\mathrm H,\mathrm L\}$. Tập hành động là $\mathcal A(\mathrm H)=\{\mathrm{tim},\mathrm{cho}\}$ và $\mathcal A(\mathrm L)=\{\mathrm{tim},\mathrm{cho},\mathrm{sac}\}$: tìm ($\mathrm{tim}$) là chủ động tìm lon trong một khoảng thời gian, chờ ($\mathrm{cho}$) là đứng yên chờ người mang lon tới, sạc ($\mathrm{sac}$) là về trạm sạc pin. Bảng sau cho xác suất chuyển $p(s'\mid s,a)$ và phần thưởng kỳ vọng của chuyển $r(s,a,s')$; $r_{\mathrm{tim}}>r_{\mathrm{cho}}$ là số lon kỳ vọng thu được khi tìm và khi chờ.

| $s$ | $a$ | $s'$ | $p(s'\mid s,a)$ | $r(s,a,s')$ |
| --- | --- | --- | --- | --- |
| $\mathrm H$ | $\mathrm{tim}$ | $\mathrm H$ | $\alpha$ | $r_{\mathrm{tim}}$ |
| $\mathrm H$ | $\mathrm{tim}$ | $\mathrm L$ | $1-\alpha$ | $r_{\mathrm{tim}}$ |
| $\mathrm L$ | $\mathrm{tim}$ | $\mathrm H$ | $1-\beta$ | $-3$ |
| $\mathrm L$ | $\mathrm{tim}$ | $\mathrm L$ | $\beta$ | $r_{\mathrm{tim}}$ |
| $\mathrm H$ | $\mathrm{cho}$ | $\mathrm H$ | $1$ | $r_{\mathrm{cho}}$ |
| $\mathrm H$ | $\mathrm{cho}$ | $\mathrm L$ | $0$ | – |
| $\mathrm L$ | $\mathrm{cho}$ | $\mathrm H$ | $0$ | – |
| $\mathrm L$ | $\mathrm{cho}$ | $\mathrm L$ | $1$ | $r_{\mathrm{cho}}$ |
| $\mathrm L$ | $\mathrm{sac}$ | $\mathrm H$ | $1$ | $0$ |
| $\mathrm L$ | $\mathrm{sac}$ | $\mathrm L$ | $0$ | – |

Hàng $(\mathrm L,\mathrm{tim},\mathrm H)$ là trường hợp pin cạn: robot phải được cứu, pin được sạc lại lên mức cao, và phần thưởng là $-3$. Giả sử thêm $0<\alpha<1$, $0<\beta<1$ và phần thưởng của mỗi chuyển bằng đúng giá trị $r(s,a,s')$ trong bảng.

- (a) Lập bảng với các cột $s$, $a$, $s'$, $r$, $p(s',r\mid s,a)$, mỗi hàng ứng với một bộ bốn có $p(s',r\mid s,a)>0$.
- (b) Từ bảng ở câu (a), tính $p(\mathrm H\mid\mathrm L,\mathrm{tim})$, $r(\mathrm L,\mathrm{tim})$ và $r(\mathrm H,\mathrm{tim})$, rồi kiểm tra rằng với mỗi cặp $(s,a)$, tổng của $p(s',r\mid s,a)$ theo mọi cặp $(s',r)$ bằng $1$.
:::

::: hint Gợi ý Bài tập 02.10
Mỗi hàng có xác suất dương của bảng sách cho đúng một giá trị phần thưởng, nên cho đúng một hàng của bảng mới với $p(s',r\mid s,a)=p(s'\mid s,a)$.
:::

::: solution Lời giải Bài tập 02.10
**Câu (a).** Bỏ ba hàng có xác suất $0$; mỗi hàng còn lại có một giá trị phần thưởng duy nhất:

| $s$ | $a$ | $s'$ | $r$ | $p(s',r\mid s,a)$ |
| --- | --- | --- | --- | --- |
| $\mathrm H$ | $\mathrm{tim}$ | $\mathrm H$ | $r_{\mathrm{tim}}$ | $\alpha$ |
| $\mathrm H$ | $\mathrm{tim}$ | $\mathrm L$ | $r_{\mathrm{tim}}$ | $1-\alpha$ |
| $\mathrm L$ | $\mathrm{tim}$ | $\mathrm H$ | $-3$ | $1-\beta$ |
| $\mathrm L$ | $\mathrm{tim}$ | $\mathrm L$ | $r_{\mathrm{tim}}$ | $\beta$ |
| $\mathrm H$ | $\mathrm{cho}$ | $\mathrm H$ | $r_{\mathrm{cho}}$ | $1$ |
| $\mathrm L$ | $\mathrm{cho}$ | $\mathrm L$ | $r_{\mathrm{cho}}$ | $1$ |
| $\mathrm L$ | $\mathrm{sac}$ | $\mathrm H$ | $0$ | $1$ |

**Câu (b).** Theo Định nghĩa 02.7, $p(s'\mid s,a)$ cộng xác suất của mọi cặp có cùng $s'$, còn $r(s,a)$ lấy kỳ vọng của phần thưởng theo xác suất của từng cặp $(s',r)$. Từ $(\mathrm L,\mathrm{tim})$, chỉ có $r=-3$ đi với $s'=\mathrm H$, nên $p(\mathrm H\mid\mathrm L,\mathrm{tim})=1-\beta$, và
$$
\begin{aligned}
r(\mathrm L,\mathrm{tim})&=\beta\,r_{\mathrm{tim}}+(1-\beta)\cdot(-3)\\
&=\beta\,r_{\mathrm{tim}}-3(1-\beta).
\end{aligned}
$$
Từ $(\mathrm H,\mathrm{tim})$, cả hai kết quả cùng có phần thưởng $r_{\mathrm{tim}}$, nên $r(\mathrm H,\mathrm{tim})=\alpha\,r_{\mathrm{tim}}+(1-\alpha)\,r_{\mathrm{tim}}=r_{\mathrm{tim}}$. Tổng xác suất theo từng cặp $(s,a)$: $\alpha+(1-\alpha)=1$ cho $(\mathrm H,\mathrm{tim})$; $(1-\beta)+\beta=1$ cho $(\mathrm L,\mathrm{tim})$; $1$ cho mỗi cặp $(\mathrm H,\mathrm{cho})$, $(\mathrm L,\mathrm{cho})$, $(\mathrm L,\mathrm{sac})$.

**Kiểm tra lại.** $r(\mathrm L,\mathrm{tim})$ là trung bình có trọng số của $r_{\mathrm{tim}}$ và $-3$, nên nằm giữa hai số đó: khi $\beta\to1$, pin không bao giờ cạn và $r(\mathrm L,\mathrm{tim})\to r_{\mathrm{tim}}$; khi $\beta\to0$, pin luôn cạn và $r(\mathrm L,\mathrm{tim})\to-3$. Ba lỗi thường gặp: giữ các hàng xác suất $0$; ghi $r_{\mathrm{tim}}$ cho hàng pin cạn thay cho $-3$; và ghi trạng thái kế của hàng pin cạn là thấp, quên rằng pin được sạc lại lên mức cao.
:::

### Bài tập 02.11. Lợi tức tính ngược

**Mức độ:** tính toán; mục tiêu học tập 4; mạch 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.8, §3.3, trang 56.

::: exercise Bài tập 02.11 (Lợi tức tính ngược)
Một lượt kết thúc tại $T=5$, với $\gamma=0{,}5$ và dãy phần thưởng
$$
R_1=-1,\quad R_2=2,\quad R_3=6,\quad R_4=3,\quad R_5=2 .
$$
Tính $G_0,G_1,\dots,G_5$.
:::

::: hint Gợi ý Bài tập 02.11
Tính ngược từ $G_5=0$ bằng hệ thức (4.2).
:::

::: solution Lời giải Bài tập 02.11
Lượt kết thúc tại $T=5$, nên $G_5=0$. Theo (4.2), $G_t=R_{t+1}+0{,}5\,G_{t+1}$:
$$
\begin{aligned}
G_4&=2+0{,}5\cdot0=2,\\
G_3&=3+0{,}5\cdot2=4,\\
G_2&=6+0{,}5\cdot4=8,\\
G_1&=2+0{,}5\cdot8=6,\\
G_0&=-1+0{,}5\cdot6=2.
\end{aligned}
$$

**Kiểm tra lại.** Cộng trực tiếp theo (4.1) với $t=0$:
$$
\begin{aligned}
G_0&=-1+0{,}5\cdot2+0{,}25\cdot6\\
&\quad+0{,}125\cdot3+0{,}0625\cdot2\\
&=-1+1+1{,}5+0{,}375+0{,}125=2 .
\end{aligned}
$$
Hai lỗi thường gặp: bắt đầu từ $G_5=R_5=2$ thay cho $G_5=0$, khi đó $R_5$ bị đếm hai lần và mọi giá trị sai, chẳng hạn $G_4=3$; và viết $G_t=R_t+\gamma G_{t+1}$, làm lệch mọi giá trị một bước và đòi một $R_0$ không tồn tại.
:::

### Bài tập 02.12. Lợi tức của một chuỗi vô hạn

**Mức độ:** tính toán; mục tiêu học tập 4; mạch 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.9, §3.3, trang 56.

::: exercise Bài tập 02.12 (Lợi tức của một chuỗi vô hạn)
Với $\gamma=0{,}9$, dãy phần thưởng là $R_1=2$ rồi vô hạn số $7$, tức $R_k=7$ với mọi $k\ge2$.

- (a) Tính $G_1$ và $G_0$.
- (b) So sánh $G_1$ và $G_0$ với chặn $R_{\max}/(1-\gamma)$ của Mệnh đề 02.10(b), lấy $R_{\max}=7$.
:::

::: hint Gợi ý Bài tập 02.12
$G_1=\sum_{k\ge0}\gamma^kR_{k+2}$ chỉ gồm các số $7$. Sau khi có $G_1$, dùng (4.2) để tính $G_0$.
:::

::: solution Lời giải Bài tập 02.12
**Câu (a).** Các phần thưởng $R_2,R_3,\dots$ đều bằng $7$, nên theo tổng của chuỗi hình học,
$$
\begin{aligned}
G_1&=\sum_{k=0}^{\infty}0{,}9^k\cdot7\\
&=\frac{7}{1-0{,}9}=70 .
\end{aligned}
$$
Theo (4.2), $G_0=R_1+\gamma G_1=2+0{,}9\cdot70=65$.

**Câu (b).** Chặn của Mệnh đề 02.10(b) là $7/0{,}1=70$. $G_1=70$ đạt đúng chặn, vì mọi phần thưởng từ $R_2$ trở đi bằng $R_{\max}$. $G_0=65<70$, vì $R_1=2<7$.

**Kiểm tra lại.** Cộng trực tiếp: $G_0=2+7\sum_{k\ge1}0{,}9^k=2+7\cdot\dfrac{0{,}9}{0{,}1}=2+63=65$. Hai lỗi thường gặp: tính $G_1$ có cả $R_1$, trong khi $G_1$ bắt đầu từ $R_2$; và viết $G_0=R_1+G_1=72$, quên nhân $\gamma$ vào $G_1$.
:::

### Bài tập 02.13. Lợi tức của phần thưởng hằng

**Mức độ:** chứng minh; mục tiêu học tập 4; mạch 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.10, §3.3, trang 56; đẳng thức (3.10), trang 55.

::: exercise Bài tập 02.13 (Lợi tức của phần thưởng hằng)
Trong một nhiệm vụ tiếp diễn, phần thưởng ở mọi bước bằng $+1$ và $0\le\gamma<1$. Khi đó
$$
G_t=\sum_{k=0}^{\infty}\gamma^k=\frac{1}{1-\gamma}.
$$

- (a) Chứng minh đẳng thức thứ hai qua tổng riêng của chuỗi.
- (b) Chứng minh lại $G_t=1/(1-\gamma)$ bằng hệ thức (4.2), và nêu điều kiện mà cách này cần.
:::

::: hint Gợi ý Bài tập 02.13
Ở câu (a), đặt $Z_n=\sum_{k=0}^{n-1}\gamma^k$ và tính $Z_n-\gamma Z_n$. Ở câu (b), so sánh dãy phần thưởng tạo nên $G_{t+1}$ với dãy tạo nên $G_t$.
:::

::: solution Lời giải Bài tập 02.13
**Câu (a).** Với $n\ge1$,
$$
\begin{aligned}
Z_n-\gamma Z_n&=\sum_{k=0}^{n-1}\gamma^k-\sum_{k=1}^{n}\gamma^k\\
&=1-\gamma^n,
\end{aligned}
$$
vì mọi số hạng từ $\gamma^1$ tới $\gamma^{n-1}$ triệt tiêu. Do $\gamma\ne1$, $Z_n=(1-\gamma^n)/(1-\gamma)$. Với $0\le\gamma<1$, $\gamma^n\to0$ khi $n\to\infty$, nên $Z_n\to1/(1-\gamma)$. Tổng của chuỗi là giới hạn của tổng riêng, nên $\sum_{k=0}^{\infty}\gamma^k=1/(1-\gamma)$.

**Câu (b).** Phần thưởng bị chặn bởi $R_{\max}=1$ và $\gamma<1$, nên theo Mệnh đề 02.10(b), $G_t$ là một số hữu hạn. Dãy phần thưởng từ bước $t+2$ trở đi cũng là $1,1,\dots$, nên $G_{t+1}=G_t$. Thế vào (4.2):
$$
\begin{aligned}
&G_t=1+\gamma G_t\\
\iff{}&(1-\gamma)G_t=1\\
\iff{}&G_t=\frac{1}{1-\gamma}.
\end{aligned}
$$
Cách này cần biết trước $G_t$ hữu hạn, để trừ $\gamma G_t$ ở hai vế. Với $\gamma=1$, phương trình $G=1+G$ không có nghiệm thực, và tổng riêng thứ $n$ bằng $n$, tiến về $+\infty$.

**Kiểm tra lại.** Với $\gamma=\tfrac12$, câu (a) cho $Z_n=2\bigl(1-2^{-n}\bigr)$, tức $1$; $1{,}5$; $1{,}75$; $1{,}875$ với $n=1,2,3,4$, và giới hạn $2$, khớp bảng tổng có trọng số của Ví dụ 02.6 (lái chậm mãi). Hai lỗi thường gặp: dùng $\gamma^n\to0$ khi $\gamma=1$; và giải phương trình ở câu (b) mà không kiểm trước rằng $G_t$ hữu hạn.
:::

### Bài tập 02.14. Bài toán giữ cột: lượt có chiết khấu và dạng tiếp diễn

**Mức độ:** tính toán; mục tiêu học tập 4; mạch 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.6, §3.3, trang 56; dữ kiện của Ví dụ 3.4, trang 56.

::: exercise Bài tập 02.14 (Bài toán giữ cột: lượt có chiết khấu và dạng tiếp diễn)
Trong bài toán giữ cột (pole-balancing), tác tử tác dụng lực lên một xe chạy trên đường ray để giữ cây cột gắn bản lề trên xe không đổ. Thất bại xảy ra khi cột nghiêng quá một góc cho trước so với phương thẳng đứng hoặc khi xe chạy ra khỏi đường ray; sau mỗi lần thất bại, cột được dựng lại thẳng đứng. Một cách mô hình hóa bài toán là nhiệm vụ tiếp diễn có chiết khấu $0<\gamma<1$: phần thưởng $-1$ ở mỗi bước thất bại và $0$ ở mọi bước khác.

Coi bài toán là nhiệm vụ theo lượt, mỗi lượt kết thúc ở bước thất bại $T$, và dùng chiết khấu với $0<\gamma\le1$: mọi phần thưởng bằng $0$, trừ $R_T=-1$.

- (a) Tính lợi tức $G_t$ với $0\le t<T$.
- (b) Ở dạng tiếp diễn, gọi $K_1<K_2<\cdots$ là các bước thất bại. Viết $G_t$ và nêu khác biệt với lợi tức ở câu (a).
- (c) Chứng minh rằng với $t$ cố định và $\gamma<1$, lợi tức ở câu (a) tăng ngặt theo $T$. Cho biết lợi tức ở câu (a) bằng bao nhiêu khi $\gamma=1$, và hệ quả đối với việc học giữ cột.
:::

::: hint Gợi ý Bài tập 02.14
Trong (4.1), phần thưởng $R_k$ có trọng số $\gamma^{k-t-1}$ trong $G_t$, nên phần thưởng của bước $T$ có trọng số $\gamma^{T-t-1}$.
:::

::: solution Lời giải Bài tập 02.14
**Câu (a).** Trong tổng (4.1), chỉ số hạng $k=T$ khác $0$:
$$
G_t=\gamma^{T-t-1}R_T=-\gamma^{T-t-1}.
$$

**Câu (b).** Theo (4.1) với $T=\infty$, $R_j=-1$ khi $j$ là một bước thất bại và $R_j=0$ ở các bước khác, nên
$$
G_t=-\sum_{i:\,K_i>t}\gamma^{K_i-t-1}.
$$
Chuỗi hội tụ vì $\lvert R_j\rvert\le1$ và $\gamma<1$ (Mệnh đề 02.10(b)). Gọi $K$ là bước thất bại đầu tiên sau $t$. Lợi tức theo lượt, với $T=K$, chỉ có số hạng $-\gamma^{K-t-1}$ của lần thất bại đó; lợi tức tiếp diễn có cùng số hạng đầu, cộng thêm các số hạng âm của mọi lần thất bại về sau.

**Câu (c).** Với $0<\gamma<1$, $\gamma^{T-t-1}$ giảm ngặt khi $T$ tăng, nên $-\gamma^{T-t-1}$ tăng ngặt: lượt giữ cột lâu hơn có lợi tức lớn hơn. Khi $\gamma=1$, $G_t=-1$ với mọi $T$, nên mọi lượt có cùng lợi tức và tiêu chí không phân biệt việc giữ cột lâu với việc đổ ngay. Cách đặt phần thưởng này ở dạng theo lượt cần $\gamma<1$.

**Kiểm tra lại.** Tính ngược bằng (4.2) từ $G_T=0$: $G_{T-1}=R_T+\gamma\cdot0=-1$ và $G_{T-2}=R_{T-1}+\gamma G_{T-1}=0+\gamma\cdot(-1)=-\gamma$, khớp $-\gamma^{T-t-1}$ với $t=T-1$ và $t=T-2$. Hai lỗi thường gặp: dùng trọng số $\gamma^{T-t}$ cho bước thất bại, cho $G_{T-1}=-\gamma$ thay cho $-1$; và ở dạng tiếp diễn chỉ tính lần thất bại đầu tiên.
:::

### Bài tập 02.15. Kỳ vọng của phần thưởng kế tiếp theo chính sách và hàm động lực

**Mức độ:** tính toán; mục tiêu học tập 3 và 5; mạch 5.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.11, §3.5, trang 58; câu (b) dùng dữ kiện của Ví dụ 3.3, trang 52.

::: exercise Bài tập 02.15 (Kỳ vọng của phần thưởng kế tiếp theo chính sách và hàm động lực)
Trạng thái hiện tại là $S_t=s$, tác tử chọn hành động theo một chính sách ngẫu nhiên $\pi(a\mid s)$ (Nhận xét 02.12), và môi trường có hàm động lực $p(s',r\mid s,a)$ (Định nghĩa 02.7).

- (a) Viết $\mathbb E_\pi[R_{t+1}\mid S_t=s]$ theo $\pi$ và $p$.
- (b) Áp dụng cho robot thu gom lon. Trạng thái là mức pin, cao ($\mathrm H$) hoặc thấp ($\mathrm L$); hành động là tìm ($\mathrm{tim}$), chờ ($\mathrm{cho}$), sạc ($\mathrm{sac}$), với $\mathcal A(\mathrm H)=\{\mathrm{tim},\mathrm{cho}\}$, $\mathcal A(\mathrm L)=\{\mathrm{tim},\mathrm{cho},\mathrm{sac}\}$; $r_{\mathrm{tim}}>r_{\mathrm{cho}}$ là số lon kỳ vọng thu được khi tìm và khi chờ. Luật của môi trường:
  - tìm từ $\mathrm H$: pin giữ mức $\mathrm H$ với xác suất $\alpha$, xuống $\mathrm L$ với xác suất $1-\alpha$; phần thưởng $r_{\mathrm{tim}}$;
  - tìm từ $\mathrm L$: pin giữ mức $\mathrm L$ với xác suất $\beta$, phần thưởng $r_{\mathrm{tim}}$; pin cạn với xác suất $1-\beta$, robot được cứu, pin được sạc lại lên $\mathrm H$, phần thưởng $-3$;
  - chờ: mức pin giữ nguyên, phần thưởng $r_{\mathrm{cho}}$;
  - sạc từ $\mathrm L$: pin lên $\mathrm H$, phần thưởng $0$.

  Viết $\mathbb E_\pi[R_{t+1}\mid S_t=\mathrm H]$ và $\mathbb E_\pi[R_{t+1}\mid S_t=\mathrm L]$ theo $\pi$, $\alpha$, $\beta$, $r_{\mathrm{tim}}$, $r_{\mathrm{cho}}$.
- (c) Áp dụng cho xe đua: ở Mát, lái chậm cho phần thưởng $1$; lái nhanh cho phần thưởng $2$, xe ở lại Mát hoặc sang Nóng, mỗi khả năng có xác suất $\tfrac12$. Một chính sách chọn $\pi(\mathrm{nh}\mid\mathrm M)=0{,}3$, $\pi(\mathrm{ch}\mid\mathrm M)=0{,}7$. Tính $\mathbb E_\pi[R_{t+1}\mid S_t=\mathrm M]$.
:::

::: hint Gợi ý Bài tập 02.15
Theo quy tắc nhân, $\Pr(A_t=a,S_{t+1}=s',R_{t+1}=r\mid S_t=s)=\pi(a\mid s)\,p(s',r\mid s,a)$.
:::

::: solution Lời giải Bài tập 02.15
**Câu (a).** Tác tử chọn $A_t=a$ với xác suất $\pi(a\mid s)$; khi đã biết $S_t=s$ và $A_t=a$, cặp $(S_{t+1},R_{t+1})$ có phân phối $p(\cdot,\cdot\mid s,a)$ theo (3.2). Vì vậy xác suất đồng thời trong gợi ý đúng, và theo định nghĩa kỳ vọng của biến rời rạc,
$$
\begin{aligned}
&\mathbb E_\pi[R_{t+1}\mid S_t=s]\\
&\quad=\sum_{a\in\mathcal A(s)}\pi(a\mid s)\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}r\,p(s',r\mid s,a).
\end{aligned}
$$
Tổng hai lớp bên trong là $r(s,a)$, nên $\mathbb E_\pi[R_{t+1}\mid S_t=s]=\sum_a\pi(a\mid s)\,r(s,a)$.

**Câu (b).** Bảng $p(s',r\mid s,a)$ của robot ở Bài tập 02.10 cho phần thưởng kỳ vọng của từng cặp:

- $r(\mathrm H,\mathrm{tim})=r_{\mathrm{tim}}$, vì cả hai kết quả của $(\mathrm H,\mathrm{tim})$ cùng có phần thưởng $r_{\mathrm{tim}}$;
- $r(\mathrm L,\mathrm{tim})=\beta\,r_{\mathrm{tim}}-3(1-\beta)$;
- $r(\mathrm H,\mathrm{cho})=r(\mathrm L,\mathrm{cho})=r_{\mathrm{cho}}$;
- $r(\mathrm L,\mathrm{sac})=0$.

Thế vào câu (a):
$$
\begin{aligned}
&\mathbb E_\pi[R_{t+1}\mid S_t=\mathrm H]\\
&\quad=\pi(\mathrm{tim}\mid\mathrm H)\,r_{\mathrm{tim}}+\pi(\mathrm{cho}\mid\mathrm H)\,r_{\mathrm{cho}},\\
&\mathbb E_\pi[R_{t+1}\mid S_t=\mathrm L]\\
&\quad=\pi(\mathrm{tim}\mid\mathrm L)\bigl(\beta\,r_{\mathrm{tim}}-3(1-\beta)\bigr)\\
&\qquad+\pi(\mathrm{cho}\mid\mathrm L)\,r_{\mathrm{cho}}.
\end{aligned}
$$
Hành động sạc và xác suất $\alpha$ không có mặt trong kết quả, vì $r(\mathrm L,\mathrm{sac})=0$ và $r(\mathrm H,\mathrm{tim})=r_{\mathrm{tim}}$.

**Câu (c).** $r(\mathrm M,\mathrm{ch})=1$ và $r(\mathrm M,\mathrm{nh})=2\cdot\tfrac12+2\cdot\tfrac12=2$, nên
$$
\mathbb E_\pi[R_{t+1}\mid S_t=\mathrm M]=0{,}3\cdot2+0{,}7\cdot1=1{,}3 .
$$

**Kiểm tra lại.** Với chính sách luôn chờ của robot, hai kỳ vọng ở câu (b) đều bằng $r_{\mathrm{cho}}$, đúng phần thưởng của hành động chờ. Với $\pi(\mathrm{nh}\mid\mathrm M)=1$, công thức ở câu (c) cho $2$, đúng phần thưởng của mọi bước từ Mát dưới $\pi_1$ (Ví dụ 02.9). Hai lỗi thường gặp: lấy trung bình cộng các $r(s,a)$ thay cho trung bình có trọng số $\pi(a\mid s)$, ở câu (c) cho $1{,}5$ thay cho $1{,}3$; và bỏ kết quả pin cạn ở $(\mathrm L,\mathrm{tim})$, cho $\beta\,r_{\mathrm{tim}}$ thay cho $\beta\,r_{\mathrm{tim}}-3(1-\beta)$.
:::

### Bài tập 02.16. Giá trị trạng thái theo giá trị hành động

**Mức độ:** chứng minh và tính toán; mục tiêu học tập 5; mạch 5.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.12, §3.5, trang 58.

::: exercise Bài tập 02.16 (Giá trị trạng thái theo giá trị hành động)
Cho MDP hữu hạn $(\mathcal S,\mathcal A,p)$, một chính sách $\pi$ trên trạng thái và hệ số chiết khấu $\gamma<1$, với $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ và $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$.

- (a) Viết $v_\pi(s)$ theo $q_\pi$ và $\pi$, và chứng minh đẳng thức đó.
- (b) Kiểm tra đẳng thức ở câu (a) trên xe đua với $\gamma=\tfrac12$ và chính sách $\pi_1$ (nhanh ở Mát, chậm ở Nóng), biết $v_{\pi_1}(\mathrm M)=3{,}5$, $v_{\pi_1}(\mathrm N)=2{,}5$, $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$, $q_{\pi_1}(\mathrm M,\mathrm{nh})=3{,}5$, $q_{\pi_1}(\mathrm N,\mathrm{ch})=2{,}5$, $q_{\pi_1}(\mathrm N,\mathrm{nh})=-10$.
- (c) Một người lái xuất phát ở Mát, ở bước đầu chọn chậm với xác suất $0{,}4$ và nhanh với xác suất $0{,}6$, từ bước $1$ lái theo $\pi_1$. Tính kỳ vọng của $G_0$ theo các giá trị ở câu (b).
:::

::: hint Gợi ý Bài tập 02.16
Lấy kỳ vọng của $G_t$ theo từng giá trị của $A_t$, rồi cộng với trọng số là xác suất của giá trị đó khi $S_t=s$.
:::

::: solution Lời giải Bài tập 02.16
**Câu (a).**
$$
v_\pi(s)=\sum_{a\in\mathcal A(s)}\pi(a\mid s)\,q_\pi(s,a).
$$
Khi $S_t=s$, tác tử chọn $A_t=a$ với xác suất $\pi(a\mid s)$. Các biến cố $\{A_t=a\}$, $a\in\mathcal A(s)$, rời nhau và hợp lại thành mọi kết quả, nên theo công thức kỳ vọng toàn phần,
$$
\begin{aligned}
\mathbb E_\pi[G_t\mid S_t=s]
&=\sum_{a}\Pr_\pi(A_t=a\mid S_t=s)\,\mathbb E_\pi[G_t\mid S_t=s,A_t=a]\\
&=\sum_{a}\pi(a\mid s)\,q_\pi(s,a),
\end{aligned}
$$
với tổng lấy theo các $a$ có $\pi(a\mid s)>0$; các hành động có $\pi(a\mid s)=0$ góp số hạng $0$, nên tổng có thể lấy trên cả $\mathcal A(s)$. Các kỳ vọng đều hữu hạn vì $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$ (Mệnh đề 02.10(b)).

**Câu (b).** $\pi_1$ tất định. Ở Mát, $\pi_1(\mathrm{nh}\mid\mathrm M)=1$, $\pi_1(\mathrm{ch}\mid\mathrm M)=0$, nên vế phải bằng $0\cdot2{,}75+1\cdot3{,}5=3{,}5=v_{\pi_1}(\mathrm M)$. Ở Nóng, $\pi_1(\mathrm{ch}\mid\mathrm N)=1$, nên vế phải bằng $1\cdot2{,}5+0\cdot(-10)=2{,}5=v_{\pi_1}(\mathrm N)$.

**Câu (c).** Khi biết $A_0=a$ và các hành động từ bước $1$ theo $\pi_1$, kỳ vọng của $G_0$ là $q_{\pi_1}(\mathrm M,a)$. Lập luận của câu (a), với xác suất $0{,}4$ và $0{,}6$ thay cho $\pi(\cdot\mid\mathrm M)$, cho
$$
\begin{aligned}
\mathbb E[G_0]&=0{,}4\cdot q_{\pi_1}(\mathrm M,\mathrm{ch})+0{,}6\cdot q_{\pi_1}(\mathrm M,\mathrm{nh})\\
&=0{,}4\cdot2{,}75+0{,}6\cdot3{,}5=1{,}1+2{,}1=3{,}2 .
\end{aligned}
$$
Cách lái này không phải một chính sách trên trạng thái, vì ở Mát nó chọn khác nhau ở bước $0$ và ở các bước sau.

**Kiểm tra lại.** Tính câu (c) theo phần thưởng kỳ vọng của từng bước. Bước $0$: $0{,}4\cdot1+0{,}6\cdot2=1{,}6$. Bước $1$: sau chậm, xe ở Mát và $\pi_1$ lái nhanh, phần thưởng $2$; sau nhanh, xe ở Mát hay Nóng với xác suất $\tfrac12$, phần thưởng kỳ vọng $1{,}5$; vậy $0{,}4\cdot2+0{,}6\cdot1{,}5=1{,}7$. Từ bước $2$, phân phối của trạng thái là $\tfrac12$, $\tfrac12$ và phần thưởng kỳ vọng là $1{,}5$ (Ví dụ 02.9). Do đó $\mathbb E[G_0]=1{,}6+\tfrac12\cdot1{,}7+1{,}5\sum_{k\ge2}2^{-k}=1{,}6+0{,}85+0{,}75=3{,}2$. Hai lỗi thường gặp: lấy trung bình cộng $\tfrac12(2{,}75+3{,}5)=3{,}125$ thay cho trung bình có trọng số; và viết $v_\pi(s)=\max_aq_\pi(s,a)$, đúng cho $\pi_1$ ở câu (b) nhưng sai cho một chính sách ngẫu nhiên như ở câu (c), nơi $\max$ cho $3{,}5$.
:::

### Bài tập 02.17. Cộng một hằng số vào mọi phần thưởng của nhiệm vụ tiếp diễn

**Mức độ:** tính toán; mục tiêu học tập 6; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.15, §3.5, trang 61.

::: exercise Bài tập 02.17 (Cộng một hằng số vào mọi phần thưởng của nhiệm vụ tiếp diễn)
Xét một MDP hữu hạn không có trạng thái kết thúc, với $0\le\gamma<1$ và phần thưởng bị chặn, $\lvert R_{t+1}\rvert\le R_{\max}$. Chẳng hạn, phần thưởng dương khi tác tử đạt một mục tiêu, âm khi nó va vào biên của vùng hoạt động, và bằng $0$ ở các bước khác. Cộng một hằng số $b$ vào mọi phần thưởng; ký hiệu $G'_t$, $v'_\pi$ là lợi tức và giá trị sau khi cộng.

- (a) Dùng (4.1) với $T=\infty$, chứng minh rằng với mọi chính sách $\pi$ và mọi trạng thái $s$, $v'_\pi(s)=v_\pi(s)+v_b$, với $v_b$ là một hằng số không phụ thuộc $\pi$ và $s$. Tính $v_b$ theo $b$ và $\gamma$.
- (b) Suy ra rằng phép cộng này giữ nguyên hiệu giá trị giữa hai trạng thái dưới cùng một chính sách, và giữ nguyên quan hệ tốt hơn giữa hai chính sách. Cho biết dấu của các phần thưởng có quan trọng không, hay chỉ khoảng cách giữa chúng.
- (c) Xe đua có trạng thái kết thúc $\mathrm Q$, nên không thỏa giả thiết trên; với $\gamma=\tfrac12$ và $b=-3$, xét từng chính sách. Dưới $\pi_1$ (nhanh ở Mát, chậm ở Nóng) và $\pi_{\mathrm{ch}}$ (luôn chậm), xe không bao giờ vào $\mathrm Q$, và $v_{\pi_1}=(3{,}5;\ 2{,}5)$, $v_{\pi_{\mathrm{ch}}}=(2;\ 2)$ ở Mát và Nóng. Tính $v'_{\pi_1}$, $v'_{\pi_{\mathrm{ch}}}$ và so hiệu giữa hai chính sách trước và sau khi cộng. Dưới $\pi_{\mathrm{nh}}$ (luôn nhanh), lượt có kết thúc: từ Mát, xe ở lại Mát $K$ bước với $\Pr(K=k)=2^{-(k+1)}$, rồi sang Nóng và vào $\mathrm Q$. Tính lượng cộng thêm vào $v_{\pi_{\mathrm{nh}}}$ ở Mát và ở Nóng, và chỉ ra rằng kết luận của câu (a) không còn đúng.
:::

::: hint Gợi ý Bài tập 02.17
Tách $\sum_k\gamma^k(R_{k+1}+b)$ thành hai chuỗi hội tụ tuyệt đối và dùng Bài tập 02.13; sau đó lấy kỳ vọng. Ở câu (c), với lượt kết thúc tại $T$, lượng cộng thêm trên quỹ đạo là $b\sum_{k=0}^{T-1}\gamma^k$.
:::

::: solution Lời giải Bài tập 02.17
**Câu (a).** Phần thưởng mới bị chặn bởi $R_{\max}+\lvert b\rvert$, nên theo Mệnh đề 02.10(b), cả $G_0$ lẫn $G'_0$ là chuỗi hội tụ tuyệt đối. Trên mọi quỹ đạo,
$$
\begin{aligned}
G'_0&=\sum_{k=0}^{\infty}\gamma^k\bigl(R_{k+1}+b\bigr)\\
&=\sum_{k=0}^{\infty}\gamma^kR_{k+1}+b\sum_{k=0}^{\infty}\gamma^k\\
&=G_0+\frac{b}{1-\gamma}.
\end{aligned}
$$
Dòng thứ hai tách hai chuỗi hội tụ tuyệt đối; dòng thứ ba dùng (4.1) và Bài tập 02.13. Phép cộng không đổi luật chuyển trạng thái và chính sách, nên khi $S_0=s$, dãy trạng thái và hành động có cùng phân phối như trước. Lấy kỳ vọng hai vế khi $S_0=s$:
$$
v'_\pi(s)=v_\pi(s)+\frac{b}{1-\gamma}.
$$
Vậy $v_b=b/(1-\gamma)$; đây là Mệnh đề 02.18(a).

**Câu (b).** Với hai trạng thái $s$, $\tilde s$ và cùng chính sách $\pi$: $v'_\pi(s)-v'_\pi(\tilde s)=v_\pi(s)-v_\pi(\tilde s)$. Với hai chính sách $\pi$, $\pi'$ ở cùng $s$: $v'_\pi(s)-v'_{\pi'}(s)=v_\pi(s)-v_{\pi'}(s)$, nên dấu của mọi hiệu, do đó quan hệ tốt hơn, giữ nguyên. Trong nhiệm vụ không có trạng thái kết thúc, dấu của các phần thưởng không quan trọng; chỉ khoảng cách giữa chúng quyết định so sánh. Chẳng hạn, với $b=1$, các phần thưởng $-1$, $0$, $+10$ thành $0$, $1$, $11$, và mọi so sánh giữa các chính sách giữ nguyên.

**Câu (c).** Quỹ đạo của $\pi_1$ và $\pi_{\mathrm{ch}}$ không bao giờ kết thúc, nên lập luận của câu (a) áp dụng được, với $v_b=-3/(1-\tfrac12)=-6$:

| Chính sách | $v'_\pi(\mathrm M)$ | $v'_\pi(\mathrm N)$ |
|---|---:|---:|
| $\pi_1$ | $3{,}5-6=-2{,}5$ | $2{,}5-6=-3{,}5$ |
| $\pi_{\mathrm{ch}}$ | $2-6=-4$ | $2-6=-4$ |

Hiệu $v_{\pi_1}-v_{\pi_{\mathrm{ch}}}$ là $1{,}5$ ở Mát và $0{,}5$ ở Nóng, trước cũng như sau khi cộng; $\pi_1$ vẫn tốt hơn $\pi_{\mathrm{ch}}$, dù mọi giá trị đã âm.

Dưới $\pi_{\mathrm{nh}}$, lượng cộng thêm trên một quỹ đạo kết thúc tại $T$ là $b\sum_{k=0}^{T-1}2^{-k}=2b\bigl(1-2^{-T}\bigr)$.

- Từ Nóng, $T=1$: lượng cộng thêm là $b=-3$.
- Từ Mát, $T=K+2$ và $\mathbb E\bigl[2^{-K}\bigr]=\sum_{k\ge0}2^{-k}\cdot2^{-(k+1)}=\tfrac23$, nên $\mathbb E\bigl[2^{-T}\bigr]=\tfrac14\cdot\tfrac23=\tfrac16$ và lượng cộng thêm là $2\cdot(-3)\bigl(1-\tfrac16\bigr)=-5$.

Hai lượng $-5$ và $-3$ khác nhau và khác $b/(1-\gamma)=-6$, nên kết luận của câu (a) không còn đúng khi lượt có kết thúc (Mệnh đề 02.18(b)).

**Kiểm tra lại.** Dưới $\pi_{\mathrm{ch}}$, mọi phần thưởng mới bằng $1-3=-2$, nên trực tiếp $v'_{\pi_{\mathrm{ch}}}(\mathrm M)=-2\sum_k2^{-k}=-4$, khớp bảng. Với $\pi_{\mathrm{nh}}$ từ Mát, tính $\tfrac53$ theo cách khác: $\mathbb E\bigl[\sum_{k<T}2^{-k}\bigr]=\sum_{k\ge0}2^{-k}\Pr(T>k)$, với $\Pr(T>0)=1$ và $\Pr(T>k)=\Pr(K\ge k-1)=2^{-(k-1)}$ khi $k\ge1$, nên tổng là $1+2\sum_{k\ge1}4^{-k}=1+\tfrac23=\tfrac53$, và $-3\cdot\tfrac53=-5$. Ba lỗi thường gặp: chỉ cộng $b$ vào các phần thưởng khác $0$; quên chiết khấu, cho $v_b=b$ và $v'_{\pi_1}(\mathrm M)=0{,}5$; và cộng $-6$ cho cả $\pi_{\mathrm{nh}}$, cho $v'_{\pi_{\mathrm{nh}}}(\mathrm M)=-\tfrac{20}3$ thay cho $-\tfrac{17}3$.
:::

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 02.18. Ranh giới tác tử–môi trường khi lái xe

**Mức độ:** vận dụng; mục tiêu học tập 1; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.3, §3.1, trang 51.

::: exercise Bài tập 02.18 (Ranh giới tác tử–môi trường khi lái xe)
Xét bài toán lái xe. Hành động của người lái có thể được đặt ở bốn mức:

1. bàn đạp ga, vô lăng và phanh, nơi cơ thể người lái tiếp xúc với xe;
2. xa hơn, mô-men xoắn (torque) tác dụng lên bánh xe, nơi lốp tiếp xúc với mặt đường;
3. gần hơn, các lần co cơ điều khiển tay chân, nơi não tiếp xúc với cơ thể;
4. ở mức rất cao, lựa chọn nơi lái xe đến.

- (a) Với mỗi mức, nêu hành động $A_t$ và các thành phần thuộc môi trường.
- (b) Nêu căn cứ để đặt ranh giới tác tử–môi trường ở một mức thay vì mức khác.
- (c) Cho biết vị trí của ranh giới do một lý do nền tảng quyết định hay do người mô hình hóa chọn, và giải thích.
:::

::: hint Gợi ý Bài tập 02.18
Dùng tiêu chí của Nhận xét 02.2: mọi thứ tác tử không thay đổi tùy ý được thuộc môi trường, kể cả luật tính phần thưởng.
:::

::: solution Lời giải Bài tập 02.18
**Câu (a).**

- Mức 1: $A_t$ gồm độ nhấn ga, góc vô lăng và lực phanh. Động cơ, hệ lái, lốp, mặt đường và các xe khác thuộc môi trường.
- Mức 2: $A_t$ là mô-men xoắn ở các bánh. Lốp, mặt đường và các xe khác thuộc môi trường.
- Mức 3: $A_t$ là tín hiệu co cơ. Cơ, xương và tay chân của người lái, bàn đạp, vô lăng và toàn bộ xe thuộc môi trường.
- Mức 4: $A_t$ là điểm đến. Mọi thao tác lái để tới điểm đó thuộc môi trường.

**Câu (b).** Hành động phải là đại lượng tác tử đặt được tùy ý ở mỗi bước; mọi thứ nó không thay đổi tùy ý được, như nhiệt độ động cơ hay vị trí các xe khác, thuộc môi trường (Nhận xét 02.2). Trong giới hạn đó, mức được chọn theo quyết định cần học. Một tác tử chọn lộ trình đặt hành động ở mức 4 và để mọi thao tác lái cho môi trường. Một tác tử học điều khiển xe đặt hành động ở mức 1. Đặt ở mức 3 thì mỗi giây gồm rất nhiều lần co cơ, nên một quỹ đạo lái xe có rất nhiều bước.

**Câu (c).** Không có mức đúng duy nhất. Ranh giới được chốt khi người mô hình hóa chọn trạng thái, hành động và phần thưởng của bài toán. Một hệ phức tạp có thể có nhiều tác tử cùng hoạt động, mỗi tác tử một ranh giới: tác tử ở mức 4 chọn điểm đến, còn tác tử ở mức 1 nhận điểm đến đó như một phần trạng thái và điều khiển bàn đạp, vô lăng. Xe đua của ghi chú cũng vậy: khi hành động là lệnh chậm hay nhanh, bàn đạp ga thuộc môi trường. Mọi lựa chọn vẫn chịu ràng buộc của câu (b), và cơ chế tính phần thưởng luôn ở phía môi trường.

**Kiểm tra lại.** Áp tiêu chí của câu (b) cho xe đua của ghi chú, nơi hành động là lệnh chậm hay nhanh: người lái đặt tùy ý được lệnh này, còn nhiệt độ động cơ, cơ chế biến lệnh thành tốc độ và luật tính phần thưởng thì không. Vậy đồng hồ nhiệt, bàn đạp ga và luật tính phần thưởng thuộc môi trường, khớp lời giải Bài tập 02.1(b) của ghi chú. Hai lỗi thường gặp: đặt ranh giới tại thân xe hay da của người lái theo ranh giới vật lý, trong khi động cơ, cơ và giác quan thuộc môi trường; và xếp cơ chế tính phần thưởng vào tác tử vì tác tử biết công thức tính.
:::

### Bài tập 02.19. Ba bài toán theo khung quá trình quyết định Markov

**Mức độ:** vận dụng; mục tiêu học tập 1 và 2; mạch 3.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.1, §3.1, trang 51.

::: exercise Bài tập 02.19 (Ba bài toán theo khung quá trình quyết định Markov)
Một MDP hữu hạn (Định nghĩa 02.8) gồm tập trạng thái hữu hạn, tập hành động hợp lệ hữu hạn ở mỗi trạng thái và hàm động lực $p(s',r\mid s,a)$ với tập phần thưởng hữu hạn; luật của môi trường không đổi theo thời gian, và phân phối của $(S_{t+1},R_{t+1})$ chỉ phụ thuộc $(S_t,A_t)$.

- (a) Nêu ba bài toán ra quyết định khác nhau nhiều nhất có thể, đặt được vào khung này. Với mỗi bài toán, xác định trạng thái, hành động, phần thưởng, và cho biết nhiệm vụ theo lượt hay tiếp diễn.
- (b) Với mỗi bài toán, giải thích vì sao trạng thái đã chọn đủ để dự báo phân phối của phần thưởng và trạng thái kế, và nêu giả thiết cần cho điều đó.
- (c) Ít nhất một trong ba bài toán đẩy khung tới giới hạn của nó; chỉ ra giới hạn đó.
:::

::: hint Gợi ý Bài tập 02.19
Bắt đầu từ quyết định cần học, rồi hỏi luật của môi trường dùng những thông tin nào để sinh bước sau; mọi thông tin đó phải nằm trong trạng thái. Ranh giới tác tử–môi trường không nhất thiết là một ranh giới vật lý.
:::

::: solution Lời giải Bài tập 02.19
Bài có nhiều lời giải đúng. Một bài toán đạt yêu cầu khi trạng thái chứa mọi thông tin mà luật của môi trường dùng để sinh bước sau, hành động là thứ tác tử đặt tùy ý được ở mỗi bước, và phần thưởng là một số do môi trường tính, đo điều cần đạt. Một bộ ba bài toán:

**Câu (a).**

| Bài toán | Trạng thái | Hành động | Phần thưởng | Loại nhiệm vụ |
|---|---|---|---|---|
| Thang máy của tòa nhà năm tầng | tầng hiện tại, hướng chạy, tập các tầng đang có lời gọi | lên một tầng, xuống một tầng, dừng và mở cửa | trừ số tầng đang có lời gọi, ở mỗi bước | tiếp diễn |
| Định giá vé trong $30$ ngày trước một chuyến bay | số ngày còn lại, số ghế còn trống | một trong ba mức giá cho ngày hôm đó | doanh thu của ngày | theo lượt |
| Chương trình tìm kiếm quyết định khi nào dừng | số bước tính đã dùng (tối đa $100$), điểm của phương án tốt nhất hiện có, chia thành vài mức | tính thêm một bước, hoặc dừng và trả phương án | trừ một chi phí cho mỗi bước tính; khi dừng, cộng điểm của phương án | theo lượt |

Thang máy có $5\cdot3\cdot2^5$ trạng thái nếu hướng chạy là lên, xuống hoặc đứng. Bài toán định giá vé kết thúc khi hết ngày hoặc hết ghế, nên mọi chính sách đều kết thúc trong tối đa $30$ bước. Bài toán tìm kiếm kết thúc khi dừng hoặc khi đã dùng $100$ bước.

**Câu (b).**

- Thang máy: giả thiết số lời gọi mới ở mỗi tầng trong mỗi bước là ngẫu nhiên, độc lập với quá khứ, với phân phối cố định. Khi đó tầng, hướng và tập lời gọi hiện tại cùng hành động xác định phân phối của trạng thái kế và của phần thưởng.
- Định giá vé: giả thiết số khách mua trong một ngày chỉ phụ thuộc giá và số ngày còn lại. Số ngày còn lại phải nằm trong trạng thái, vì nhu cầu và thời điểm kết thúc phụ thuộc nó.
- Tìm kiếm: giả thiết điểm của phương án tốt nhất sau một bước tính chỉ phụ thuộc điểm hiện có. Số bước đã dùng nằm trong trạng thái để lượt kết thúc ở bước $100$ theo luật của môi trường, không phải do cắt lượt.

**Câu (c).** Bài toán tìm kiếm đẩy khung tới giới hạn. Hành động là một quyết định tính toán, không tác động lên vật thể nào; môi trường gồm chính quá trình tính của chương trình, nên ranh giới tác tử–môi trường nằm bên trong máy tính. Giả thiết Markov ở câu (b) cũng là giới hạn: nếu điểm sau một bước tính còn phụ thuộc các phương án đã xét, thì điểm hiện có không đủ làm trạng thái.

**Kiểm tra lại.** Đối chiếu cột cuối của bảng với Định nghĩa 02.3. Thang máy: chính sách luôn dừng và mở cửa không bao giờ đưa môi trường vào trạng thái kết thúc, nên nhiệm vụ là tiếp diễn. Định giá vé: mỗi bước là một ngày, nên mọi quỹ đạo kết thúc sau tối đa $30$ bước, và nhiệm vụ là theo lượt. Kiểm tính Markov bằng cách bỏ một thành phần: nếu bỏ số ngày còn lại khỏi trạng thái của bài toán định giá vé, hai lịch sử có cùng số ghế trống nhưng ở ngày $1$ và ngày $30$ cho hai xác suất kết thúc lượt ở bước sau khác nhau, nên biểu diễn mất tính Markov. Hai lỗi thường gặp: chọn hành động là thứ tác tử không đặt tùy ý được, như số khách mua vé; và gọi một nhiệm vụ có trạng thái kết thúc là theo lượt khi có chính sách không bao giờ tới trạng thái đó.
:::

### Bài tập 02.20. Giới hạn của khung quá trình quyết định Markov

**Mức độ:** vận dụng; mục tiêu học tập 2, 3 và 6; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.2, §3.1, trang 51.

::: exercise Bài tập 02.20 (Giới hạn của khung quá trình quyết định Markov)
Khung MDP hữu hạn dựa trên các giả thiết sau:

1. tác tử dùng trạng thái $S_t$, có tính Markov, làm đầu vào của chính sách;
2. các tập trạng thái, hành động và phần thưởng hữu hạn;
3. luật của môi trường, tức hàm động lực $p(s',r\mid s,a)$, không đổi theo thời gian;
4. mục tiêu được mô tả bằng việc làm lớn nhất kỳ vọng của tổng một tín hiệu phần thưởng là số thực (giả thuyết phần thưởng, Nhận xét 01.17).

Cho biết khung này có đủ để biểu diễn một cách hữu ích mọi bài toán học hướng tới mục tiêu hay không. Nêu ít nhất ba ngoại lệ rõ ràng; với mỗi ngoại lệ, chỉ ra giả thiết bị vi phạm và cho biết có cách nào đưa bài toán về khung hay không.
:::

::: hint Gợi ý Bài tập 02.20
Xét lại xe đua khi người lái chỉ thấy đèn báo, và Ví dụ 02.12 về chi phí mỗi bước khi phạt quá nhiệt là $-10$.
:::

::: solution Lời giải Bài tập 02.20
Khung không đủ cho mọi bài toán. Mỗi giả thiết cho một loại ngoại lệ.

- **Quan sát một phần (giả thiết 1).** Ở xe đua với đèn báo, môi trường vẫn là MDP hữu hạn, nhưng tác tử không thấy $S_t$. Hai lịch sử cùng đèn tắt ở cuối, cùng hành động nhanh, cho xác suất đèn sáng ở bước sau là $0$ và $\tfrac12$ (Ví dụ 02.3), nên quan sát không có tính Markov. Lịch sử $H_t$ có tính Markov nhưng có $3t+1$ thành phần và dài thêm sau mỗi bước; cửa sổ quan sát có kích thước cố định nhưng không bảo đảm tính Markov (Nhận xét 02.6). Bài toán vẫn giải được khi tác tử dùng một biểu diễn tính từ lịch sử có tính Markov, như chính lịch sử, với cái giá là một biểu diễn lớn hơn quan sát và lớn dần theo thời gian.
- **Tập vô hạn (giả thiết 2).** Môi trường CartPole-v1 có quan sát là bốn số thực. Chia mỗi số thành các khoảng cho một tập hữu hạn, nhưng gộp nhiều trạng thái khác nhau vào một ô, nên có thể làm mất tính Markov.
- **Luật thay đổi (giả thiết 3).** Đối thủ trong một trò chơi cũng đang học, nên xác suất các nước đáp của nó đổi qua các ván. Nếu không đưa được phần thay đổi vào trạng thái, không có một hàm $p$ cố định.
- **Mục tiêu nhiều tiêu chí hoặc ràng buộc cứng (giả thiết 4).** Một xe tự lái cần nhanh, an toàn và êm; gộp thành một số nghĩa là chọn trước tỉ lệ đổi giữa các tiêu chí. Một mức phạt hữu hạn biến ràng buộc thành một phép đánh đổi: ở xe đua với $\gamma=\tfrac12$, phần thưởng $-10$ khi quá nhiệt không ngăn được việc cố ý làm xe quá nhiệt khi chi phí mỗi bước lớn hơn $12{,}5$ (Ví dụ 02.12).
- **Phần thưởng không Markov theo biểu diễn đã chọn (giả thiết 1).** Robot nhận $1$ ở lần đầu tiên vào một ô đích $g$ cho trước và $0$ ở các lần sau. Với trạng thái là vị trí, phần thưởng khi vào $g$ phụ thuộc việc robot đã từng tới $g$ hay chưa, nên $p(s',r\mid s,a)$ không xác định theo vị trí. Thêm vào trạng thái một bit cho biết robot đã tới $g$ hay chưa sửa được ngoại lệ này, như bit chìa khóa ở Bài tập 02.3, nên ngoại lệ này nằm ở biểu diễn đã chọn.

Khung hữu ích khi tìm được một biểu diễn có tính Markov với kích thước chấp nhận được và một phần thưởng số đo đúng mục tiêu; mỗi ngoại lệ trên làm hỏng một trong hai điều kiện đó.

**Kiểm tra lại.** Kiểm cách sửa ngoại lệ cuối trên một quỹ đạo cụ thể. Robot đứng ở ô $x$ kề $g$ và chọn cùng hướng đi vào $g$ ở bước $3$ và ở bước $7$. Với trạng thái là vị trí, hai bước có cùng cặp $(x,a)$ và cùng trạng thái kế $g$ nhưng phần thưởng là $1$ và $0$, nên phần thưởng không xác định theo $(s,a,s')$. Với trạng thái gồm vị trí và bit, trạng thái trước hai bước là $(x,0)$ và $(x,1)$, khác nhau, và phần thưởng bằng $1$ đúng khi bit trước chuyển bằng $0$. Hai lỗi thường gặp: kết luận rằng xe đua với đèn báo không phải MDP, trong khi MDP mô tả môi trường còn đèn báo là quan sát của tác tử; và coi mọi ngoại lệ là không sửa được, trong khi ngoại lệ phần thưởng không Markov sửa được bằng cách mở rộng trạng thái.
:::

### Bài tập 02.21. Robot chạy mê cung không tiến bộ

**Mức độ:** vận dụng; mục tiêu học tập 4 và 6; mạch 6. Trùng trang chiếu [Bài tập 02.21: robot chạy mê cung không tiến bộ](lecture-02-giao-dien-tac-tu-moi-truong.html#/6/13), [lời giải](lecture-02-giao-dien-tac-tu-moi-truong.html#/6/14).

**Nguồn:** Sutton và Barto (2018), Bài tập 3.7, §3.3, trang 56.

::: exercise Bài tập 02.21 (Robot chạy mê cung không tiến bộ)
Một robot được thiết kế để chạy qua mê cung. Mê cung có hữu hạn ô và từ mọi ô có đường tới lối ra. Ở mỗi bước robot chọn một trong bốn hướng; chuyển là tất định: robot sang ô kề theo hướng đã chọn, đi vào tường thì đứng yên. Lúc đầu robot chọn đều bốn hướng. Robot nhận phần thưởng $+1$ ở bước thoát khỏi mê cung và $0$ ở mọi bước khác. Mỗi lần chạy qua mê cung là một lượt, kết thúc khi robot thoát, và mục tiêu là làm lớn nhất kỳ vọng của tổng phần thưởng $G_0=R_1+R_2+\cdots+R_T$, tức (4.1) với $\gamma=1$. Sau một thời gian học, robot vẫn không thoát khỏi mê cung nhanh hơn.

- (a) Tính lợi tức $G_0$ của một lượt thoát sau $k$ bước, $k\ge1$, và lợi tức của một quỹ đạo không bao giờ thoát.
- (b) Giải thích nguyên nhân, và cho biết phần thưởng đã truyền đạt đúng điều người thiết kế muốn hay chưa.
- (c) Đề xuất hai cách sửa phần thưởng hoặc hệ số chiết khấu để đường thoát ngắn hơn có lợi tức lớn hơn. Với mỗi cách, tính $G_0$ của một lượt thoát sau $k$ bước và lợi tức của một quỹ đạo không bao giờ thoát.
:::

::: hint Gợi ý Bài tập 02.21
Viết dãy phần thưởng của một đường thoát dài $k$ bước, rồi tìm kỳ vọng của lợi tức dưới chính sách chọn đều ban đầu.
:::

::: solution Lời giải Bài tập 02.21
**Câu (a).** Đường thoát dài $k$ bước có $k-1$ phần thưởng $0$ rồi phần thưởng $1$, nên $G_0=1$ với mọi $k\ge1$. Quỹ đạo không bao giờ thoát có mọi tổng riêng bằng $0$, nên theo quy ước lợi tức khi $\gamma=1$, lợi tức bằng $0$.

**Câu (b).** Theo câu (a), lợi tức chỉ nhận hai giá trị $1$ và $0$, nên kỳ vọng của lợi tức dưới một chính sách bằng xác suất thoát của chính sách đó. Gọi $n$ là số ô. Từ mọi ô có một đường tới lối ra dài không quá $n$ bước, và chính sách chọn đều đi đúng đường đó với xác suất ít nhất $4^{-n}$. Vì vậy sau mỗi $n$ bước, xác suất chưa thoát nhân thêm một thừa số không quá $1-4^{-n}$, và tiến về $0$: chính sách ban đầu đã thoát với xác suất $1$ và có kỳ vọng lợi tức $1$, giá trị lớn nhất có thể. Mọi chính sách thoát với xác suất $1$, đường ngắn hay dài, có cùng giá trị $1$, nên việc học không có lý do đổi chính sách ban đầu. Phần thưởng chỉ truyền đạt "thoát khỏi mê cung", không truyền đạt "thoát nhanh".

**Câu (c).**

- Phần thưởng $-1$ ở mỗi bước, kể cả bước thoát, $\gamma=1$, như mê cung $8\times8$ của Ví dụ 02.10: đường thoát dài $k$ bước có $G_0=-k$; quỹ đạo không bao giờ thoát có tổng riêng $-n\to-\infty$.
- Giữ phần thưởng $+1$ khi thoát và dùng $0<\gamma<1$: theo (4.1), $G_0=\gamma^{k-1}$; quỹ đạo không bao giờ thoát có lợi tức $0$.

Ở cả hai cách, $G_0$ giảm ngặt theo $k$ và lớn hơn lợi tức của quỹ đạo không thoát, nên chính sách thoát nhanh hơn có giá trị lớn hơn.

**Kiểm tra lại.** Với $k=1$, câu (a) cho $G_0=R_1=1$. Với $\gamma=0{,}9$, tính ngược bằng (4.2) cho đường $3$ bước: $G_2=1$, $G_1=0{,}9$, $G_0=0{,}81=0{,}9^{2}$; đường $5$ bước cho $0{,}9^4=0{,}6561<0{,}81$. Hai lỗi thường gặp: cho rằng phần thưởng đến muộn là nguyên nhân, trong khi với $\gamma<1$ cùng phần thưởng đến muộn đó đã phân biệt được độ dài đường; và dùng trọng số $\gamma^k$ cho phần thưởng ở bước thứ $k$, thay cho $\gamma^{k-1}$.
:::

### Bài tập 02.22. Cộng một hằng số vào mọi phần thưởng của nhiệm vụ theo lượt

**Mức độ:** vận dụng; mục tiêu học tập 6; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.16, §3.5, trang 61.

::: exercise Bài tập 02.22 (Cộng một hằng số vào mọi phần thưởng của nhiệm vụ theo lượt)
Xét một nhiệm vụ có trạng thái kết thúc, với hệ số chiết khấu $\gamma\in[0,1]$, và một quỹ đạo kết thúc tại $T<\infty$. Cộng một hằng số $b$ vào mọi phần thưởng, kể cả phần thưởng của bước cuối; ký hiệu $G'_t$ là lợi tức sau khi cộng.

- (a) Chứng minh $G'_0=G_0+b\sum_{k=0}^{T-1}\gamma^k$, tức $G'_0=G_0+bT$ khi $\gamma=1$ và $G'_0=G_0+b\,\dfrac{1-\gamma^T}{1-\gamma}$ khi $\gamma<1$.
- (b) Cho biết phép cộng này có làm thay đổi nhiệm vụ không, hay giữ nguyên nhiệm vụ như ở nhiệm vụ không có trạng thái kết thúc (Bài tập 02.17), và giải thích.
- (c) Mê cung $8\times8$: phần thưởng $-1$ ở mỗi bước, kể cả bước vào đích, chuyển tất định, $\gamma=1$; từ ô xuất phát, một chính sách tới đích sau $16$ bước. Tính lợi tức của đường $16$ bước và của một đường tới đích dài $k>16$ bước sau khi cộng $b=1$ và $b=2$. Xét thêm quỹ đạo đi qua lại mãi giữa hai ô kề nhau.
- (d) Xe đua với $\gamma=\tfrac12$: ở Nóng, lái nhanh vào Quá nhiệt với phần thưởng $-10$ và kết thúc lượt; lái chậm rồi theo $\pi_1$ (nhanh ở Mát, chậm ở Nóng) có giá trị $2{,}5$ và không bao giờ kết thúc. Với $b=-13$, so sánh hai hành động ở Nóng.
:::

::: hint Gợi ý Bài tập 02.22
Tổng (4.1) với $t=0$ có đúng $T$ số hạng, và $T$ khác nhau giữa các quỹ đạo. Ở câu (d), một nhánh có quỹ đạo không bao giờ kết thúc, nên dùng Mệnh đề 02.18(a) cho nhánh đó.
:::

::: solution Lời giải Bài tập 02.22
**Câu (a).** Theo (4.1) với $t=0$,
$$
\begin{aligned}
G'_0&=\sum_{k=0}^{T-1}\gamma^k\bigl(R_{k+1}+b\bigr)\\
&=G_0+b\sum_{k=0}^{T-1}\gamma^k .
\end{aligned}
$$
Tổng $\sum_{k=0}^{T-1}\gamma^k$ bằng $T$ khi $\gamma=1$, và bằng $(1-\gamma^T)/(1-\gamma)$ khi $\gamma<1$ theo câu (a) của Bài tập 02.13 với $n=T$.

**Câu (b).** Phép cộng làm thay đổi nhiệm vụ khi độ dài lượt khác nhau giữa các quỹ đạo. Lượng cộng thêm $b\sum_{k=0}^{T-1}\gamma^k$ tăng theo $T$ khi $b>0$, nên hai quỹ đạo dài khác nhau được dịch những lượng khác nhau, và thứ tự lợi tức giữa chúng, do đó so sánh giữa các chính sách, có thể đổi. Với $b>0$, quỹ đạo dài được lợi; với $b<0$, quỹ đạo ngắn được lợi. Ở nhiệm vụ không có trạng thái kết thúc, lượng cộng thêm là hằng số $b/(1-\gamma)$ trên mọi quỹ đạo (Mệnh đề 02.18(a), Bài tập 02.17), nên so sánh giữ nguyên.

**Câu (c).** Trước khi cộng, đường $16$ bước có $G_0=-16$, đường $k$ bước có $G_0=-k$, và tác tử chọn đường ngắn.

- $b=1$: mọi phần thưởng bằng $0$. Theo câu (a), $G'_0=-16+16=0$ và $-k+k=0$. Quỹ đạo đi qua lại mãi có mọi tổng riêng bằng $0$, lợi tức $0$. Tiêu chí không còn ưu tiên việc tới đích.
- $b=2$: mọi phần thưởng bằng $+1$. Đường $16$ bước có $G'_0=-16+2\cdot16=16$, đường $k$ bước có $-k+2k=k>16$, và quỹ đạo đi qua lại mãi có tổng riêng $n\to+\infty$. Thứ tự giữa các đường đảo ngược, và tác tử làm lớn nhất lợi tức không bao giờ tới đích.

**Câu (d).** Lái nhanh ở Nóng: một chuyển rồi kết thúc, nên theo câu (a) với $T=1$, giá trị là $-10+(-13)=-23$. Lái chậm rồi theo $\pi_1$: quỹ đạo không kết thúc, nên theo Mệnh đề 02.18(a), giá trị là $2{,}5+\dfrac{-13}{1-\tfrac12}=2{,}5-26=-23{,}5$. Trước khi cộng, chậm hơn nhanh ($2{,}5>-10$); sau khi cộng, nhanh hơn chậm ($-23>-23{,}5$), tức cố ý làm xe quá nhiệt có giá trị lớn hơn. Đây là ngưỡng chi phí $12{,}5$ của Ví dụ 02.12 với $b=-c$, $c=13$.

**Kiểm tra lại.** Với $b=2$ ở câu (c), đường $16$ bước gồm $16$ phần thưởng $+1$, cộng trực tiếp được $16$, khớp câu (a). Ở câu (d), cộng theo từng bước cho nhánh chậm: bước $0$ cho $1-13=-12$; từ bước $1$, xe ở Mát hay Nóng với xác suất $\tfrac12$ mỗi bên, phần thưởng kỳ vọng mỗi bước là $1{,}5-13=-11{,}5$; tổng là $-12+(-11{,}5)\sum_{k\ge1}2^{-k}=-23{,}5$, khớp lời giải. Hai lỗi thường gặp: áp kết luận của Bài tập 02.17 cho nhiệm vụ có trạng thái kết thúc, bỏ qua việc $T$ khác nhau giữa các quỹ đạo; và chỉ cộng $b$ vào các bước trước bước cuối, khi đó đường $16$ bước với $b=2$ cho $14$ thay cho $16$.
:::

### Bài tập 02.23. Định hình theo thế năng trên xe đua

**Mức độ:** vận dụng; mục tiêu học tập 6; mạch 6.

**Nguồn:** bài của học phần trên xe đua của ghi chú; kết quả dùng là Mệnh đề 02.20 (Ng, Harada và Russell 1999).

::: exercise Bài tập 02.23 (Định hình theo thế năng trên xe đua)
Xe đua có luật sau; $\mathrm Q$ là trạng thái kết thúc và $\gamma=\tfrac12$.

| Trạng thái, hành động | Trạng thái kế | Phần thưởng |
|---|---|---:|
| Mát, chậm | Mát | $1$ |
| Mát, nhanh | Mát hay Nóng, xác suất $\tfrac12$ mỗi bên | $2$ |
| Nóng, chậm | Mát hay Nóng, xác suất $\tfrac12$ mỗi bên | $1$ |
| Nóng, nhanh | Quá nhiệt | $-10$ |

Giá trị của ba chính sách ở Mát và Nóng: $v_{\pi_1}=(3{,}5;\ 2{,}5)$ với $\pi_1$ nhanh ở Mát, chậm ở Nóng; $v_{\pi_{\mathrm{ch}}}=(2;\ 2)$ với $\pi_{\mathrm{ch}}$ luôn chậm; $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;\ -10)$ với $\pi_{\mathrm{nh}}$ luôn nhanh. Lấy hàm thế năng $\Phi(\mathrm M)=1$, $\Phi(\mathrm N)=\Phi(\mathrm Q)=0$, và cộng vào phần thưởng của mỗi chuyển $(s,a,s')$ phần thưởng định hình
$$
F(s,a,s')=\gamma\,\Phi(s')-\Phi(s).
$$

- (a) Tính $F$ trên mọi chuyển có xác suất dương.
- (b) Tính giá trị mới $v'_\pi=v_\pi-\Phi$ của $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$ ở Mát và ở Nóng.
- (c) Chứng minh rằng ở mỗi trạng thái, thứ tự giữa ba chính sách theo giá trị không đổi sau khi định hình.
:::

::: hint Gợi ý Bài tập 02.23
$F$ chỉ phụ thuộc trạng thái đầu và trạng thái kế, nên chuyển Mát→Mát có cùng $F$ dù hành động là chậm hay nhanh. Ở câu (c), viết hiệu $v'_\pi(s)-v'_{\pi'}(s)$.
:::

::: solution Lời giải Bài tập 02.23
**Câu (a).** Với $\gamma=\tfrac12$:
$$
\begin{aligned}
F(\mathrm M,\cdot,\mathrm M)&=\tfrac12\cdot1-1=-\tfrac12,\\
F(\mathrm M,\mathrm{nh},\mathrm N)&=\tfrac12\cdot0-1=-1,\\
F(\mathrm N,\mathrm{ch},\mathrm M)&=\tfrac12\cdot1-0=\tfrac12,\\
F(\mathrm N,\mathrm{ch},\mathrm N)&=\tfrac12\cdot0-0=0,\\
F(\mathrm N,\mathrm{nh},\mathrm Q)&=\tfrac12\cdot0-0=0.
\end{aligned}
$$

**Câu (b).** Trừ $\Phi(\mathrm M)=1$ ở Mát và $\Phi(\mathrm N)=0$ ở Nóng:

| Chính sách | $v'_\pi(\mathrm M)$ | $v'_\pi(\mathrm N)$ |
|---|---:|---:|
| $\pi_1$ | $3{,}5-1=2{,}5$ | $2{,}5$ |
| $\pi_{\mathrm{ch}}$ | $2-1=1$ | $2$ |
| $\pi_{\mathrm{nh}}$ | $-\tfrac23-1=-\tfrac53$ | $-10$ |

**Câu (c).** Với hai chính sách $\pi$, $\pi'$ và cùng trạng thái $s$,
$$
v'_\pi(s)-v'_{\pi'}(s)=\bigl(v_\pi(s)-\Phi(s)\bigr)-\bigl(v_{\pi'}(s)-\Phi(s)\bigr)=v_\pi(s)-v_{\pi'}(s),
$$
vì lượng trừ $\Phi(s)$ chỉ phụ thuộc $s$. Mọi hiệu giữ nguyên, nên thứ tự giữ nguyên: ở Mát, $2{,}5>1>-\tfrac53$ như $3{,}5>2>-\tfrac23$; ở Nóng, $2{,}5>2>-10$ như trước.

**Kiểm tra lại.** Cộng $F$ có chiết khấu trên quỹ đạo $\mathrm M\to\mathrm N\to\mathrm M\to\mathrm N\to\mathrm Q$ (nhanh, chậm, nhanh, nhanh). Câu (a) cho dãy $F$ là $-1$, $\tfrac12$, $-1$, $0$, nên
$$
-1+\tfrac12\cdot\tfrac12+\tfrac14\cdot(-1)+\tfrac18\cdot0=-1=-\Phi(\mathrm M).
$$
Tổng co lại còn $\gamma^4\Phi(\mathrm Q)-\Phi(\mathrm M)=-1$, nên lợi tức mới của quỹ đạo bằng lợi tức cũ trừ $1$, khớp lượng trừ ở câu (b). Hai lỗi thường gặp: viết $F=\Phi(s')-\Phi(s)$, quên $\gamma$, khi đó $F(\mathrm M,\cdot,\mathrm M)=0$ và dưới $\pi_{\mathrm{ch}}$ giá trị ở Mát không đổi; và cộng $\Phi$ thay cho trừ, cho $v'_{\pi_1}(\mathrm M)=4{,}5$.
:::

## Tài liệu tham khảo

- **Sutton, R. S. và Barto, A. G. (2018).** *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press. Bài tập 3.1–3.3, §3.1, trang 51 (Bài tập 02.19, 02.20, 02.18); Bài tập 3.4, §3.1, trang 53, và Ví dụ 3.3, trang 52 (Bài tập 02.10, 02.15); Bài tập 3.5, §3.3, trang 55, và đẳng thức (3.3), trang 49 (Bài tập 02.9); Bài tập 3.6–3.10, §3.3, trang 56, và Ví dụ 3.4, trang 56 (Bài tập 02.14, 02.21, 02.11, 02.12, 02.13); Bài tập 3.11 và 3.12, §3.5, trang 58 (Bài tập 02.15, 02.16); Bài tập 3.15 và 3.16, §3.5, trang 61 (Bài tập 02.17, 02.22).
- **Ng, A. Y., Harada, D. và Russell, S. (1999).** "Policy invariance under reward transformations: Theory and application to reward shaping", *Proceedings of ICML*, tr. 278–287: Mệnh đề 02.20, dùng ở Bài tập 02.23.
