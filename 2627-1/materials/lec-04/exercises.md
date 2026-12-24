# Bài tập Bài 04 — Giải MDP bằng quy hoạch động

Tệp gồm chín bài, Bài tập 04.7–04.15, đánh số tiếp theo sáu bài tập củng cố của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-04/lecture-note.md&deck=lecture-04-giai-mdp-bang-quy-hoach-dong.html) (Bài tập 04.1–04.6) và không lặp đề bài nào của ghi chú. Mọi bài lấy từ bài tập chương 4 của Sutton và Barto (2018); mỗi bài ghi số bài, mục và trang của sách. Dữ kiện của mọi bài được chép lại trong khối đề. Các bài chia theo ba mức:

- nhận biết: 04.7, 04.8, 04.9; câu (b) và (c) của 04.8, 04.9 là chứng minh và tính toán;
- tính toán hoặc chứng minh: 04.10, 04.11;
- vận dụng vào bài toán Học tăng cường: 04.12–04.15.

Bảng dưới xếp mỗi bài vào mạch trang chiếu cung cấp kiến thức cuối cùng mà bài cần. Bài của ghi chú đứng sau chữ "ghi chú".

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 1. Mở đầu | [Mở phần](lecture-04-giai-mdp-bang-quy-hoach-dong.html#/1/1) | — |
| 2. Đánh giá chính sách lặp | [Mở phần](lecture-04-giai-mdp-bang-quy-hoach-dong.html#/2/1) | 04.7, 04.8, 04.10; ghi chú: 04.1, 04.2 |
| 3. Cập nhật tại chỗ và thứ tự quét | [Mở phần](lecture-04-giai-mdp-bang-quy-hoach-dong.html#/3/1) | ghi chú: 04.3 |
| 4. Lặp chính sách | [Mở phần](lecture-04-giai-mdp-bang-quy-hoach-dong.html#/4/1) | 04.11, 04.12, 04.13; ghi chú: 04.4 |
| 5. Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ | [Mở phần](lecture-04-giai-mdp-bang-quy-hoach-dong.html#/5/1) | 04.9, 04.14, 04.15; ghi chú: 04.5, 04.6 |
| 6. Tổng kết | [Mở phần](lecture-04-giai-mdp-bang-quy-hoach-dong.html#/6/1) | — |

## Hướng dẫn và ký hiệu

Ký hiệu, giả thiết và số hiệu theo ghi chú bài giảng Bài 04; số hiệu `02.k`, `03.k` chỉ ghi chú Bài 02, Bài 03. Công thức của ghi chú được dẫn bằng số trong ngoặc, chẳng hạn (2.1); công thức của Bài 03 ghi kèm tên bài, còn công thức của sách được ghi rõ "của sách". Số thập phân viết bằng dấu phẩy, chẳng hạn $0{,}4$.

**MDP hữu hạn và bảng giá trị** (Định nghĩa 02.8, 02.12, 02.14, 02.15). MDP hữu hạn là bộ $(\mathcal S,\mathcal A,p)$:

- $\mathcal S=\{s_1,\dots,s_n\}$ là tập trạng thái không kết thúc; trạng thái kết thúc là trạng thái hấp thụ, sau khi vào đó mọi phần thưởng bằng $0$;
- $\mathcal A(s)$ là tập hành động hợp lệ ở $s$, $m=\max_s\lvert\mathcal A(s)\rvert$;
- $p(s',r\mid s,a)=\Pr(S_{t+1}=s',R_{t+1}=r\mid S_t=s,A_t=a)$ là hàm động lực, như nhau ở mọi bước $t$.

Hệ số chiết khấu $\gamma$ đứng ngoài bộ. Chính sách $\pi$ trên trạng thái gán cho mỗi $s$ một phân phối $\pi(\cdot\mid s)$ trên $\mathcal A(s)$; chính sách tất định viết $\pi(s)$. $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ và $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$, với $G_t=\sum_{k\ge0}\gamma^kR_{t+k+1}$; mọi giá trị ở trạng thái kết thúc bằng $0$. Một bảng $V\in\mathbb R^n$ được mở rộng bằng $V(s')=0$ khi $s'$ kết thúc và viết thành vector cột theo thứ tự cố định của $\mathcal S$; bất đẳng thức giữa hai bảng hiểu theo từng trạng thái, và $\lVert x\rVert_\infty=\max_s\lvert x(s)\rvert$.

**Đánh giá chính sách** (Định nghĩa 04.1, 04.2, 04.6, Mệnh đề 04.3, Hệ quả 04.5, 04.7). Toán tử Bellman đánh giá của $\pi$ là
$$
(T_\pi V)(s)=\sum_{a\in\mathcal A(s)}\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma V(s')\bigr],\qquad s\in\mathcal S,
\tag{2.1}
$$
và $v_\pi=T_\pi v_\pi$ (2.2). Lượt quét đồng bộ cho $V_{k+1}=T_\pi V_k$, mọi thành phần tính từ cùng bảng $V_k$.

- Với $\gamma\ge0$, $U\le V$ kéo theo $T_\pi U\le T_\pi V$; với $0\le\gamma<1$, $\lVert T_\pi U-T_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$ (Mệnh đề 04.3).
- Với $0\le\gamma<1$, $v_\pi$ là nghiệm duy nhất của $V=T_\pi V$ và $\lVert V_k-v_\pi\rVert_\infty\le\gamma^k\lVert V_0-v_\pi\rVert_\infty$ (Hệ quả 04.5).
- Phần dư Bellman là $\Delta_\pi(V)=\lVert T_\pi V-V\rVert_\infty$, và $\lVert V-v_\pi\rVert_\infty\le\Delta_\pi(V)/(1-\gamma)$; với ngưỡng $\eta=(1-\gamma)\varepsilon$, $\Delta_\pi(V)\le\eta$ kéo theo $\lVert V-v_\pi\rVert_\infty\le\varepsilon$ (Hệ quả 04.7).

**Nhìn trước một bước và cải thiện** (Định nghĩa 04.13, Định lý 04.14). Giá trị nhìn trước một bước của bảng $V$ là
$$
Q_V(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma V(s')\bigr],\qquad s\in\mathcal S,\ a\in\mathcal A(s).
\tag{4.1}
$$
Theo Mệnh đề 03.3, $Q_{v_\pi}=q_\pi$; theo (2.1), $(T_\pi V)(s)=\sum_a\pi(a\mid s)Q_V(s,a)$. Định lý cải thiện chính sách: nếu hai chính sách trên trạng thái $\pi$, $\pi'$ thỏa
$$
\sum_{a\in\mathcal A(s)}\pi'(a\mid s)\,Q_{v_\pi}(s,a)\ \ge\ v_\pi(s),\qquad s\in\mathcal S,
\tag{4.2}
$$
thì $v_{\pi'}\ge v_\pi$, và $v_{\pi'}(s)>v_\pi(s)$ ở mọi trạng thái mà (4.2) chặt.

**Lặp chính sách** (Thuật toán 04.15, Định nghĩa 04.16, Mệnh đề 04.17, Định lý 04.18). `LẶP-CHÍNH-SÁCH` xuất phát từ một chính sách tất định $\pi^{(0)}$ và lặp ba việc:

- đánh giá chính xác $V=v_\pi$;
- cải thiện bằng `CẢI-THIỆN-THAM-LAM`$(V,\pi)$: ở mỗi $s$, giữ $\pi(s)$ nếu $Q_V(s,\pi(s))=\max_aQ_V(s,a)$, nếu không thì chọn một hành động đạt $\max_aQ_V(s,a)$;
- dừng với nhãn "ổn định" khi chính sách mới trùng chính sách cũ.

Chính sách tất định $\pi$ là ổn định nếu $Q_{v_\pi}(s,\pi(s))=\max_aQ_{v_\pi}(s,a)$ ở mọi $s$. Với đánh giá chính xác và quy tắc phá hòa giữ hành động cũ, thuật toán dừng sau không quá $\prod_s\lvert\mathcal A(s)\rvert$ vòng (Mệnh đề 04.17); mọi chính sách ổn định là tối ưu, và phương trình Bellman tối ưu $v=\max_aQ_v(\cdot,a)$ (4.3) có nghiệm $v_*$ (Định lý 04.18).

**Lặp giá trị** (Định nghĩa 04.20, Mệnh đề 04.21, Thuật toán 04.22, Hệ quả 04.23). Toán tử Bellman tối ưu là
$$
(T_*V)(s)=\max_{a\in\mathcal A(s)}Q_V(s,a),\qquad s\in\mathcal S,
\tag{5.1}
$$
và phần dư tối ưu là $\Delta_*(V)=\lVert T_*V-V\rVert_\infty$. Với $0\le\gamma<1$, $T_*$ đơn điệu và co với hệ số $\gamma$; $v_*$ là điểm bất động duy nhất của nó; dãy $V_{k+1}=T_*V_k$ thỏa $\lVert V_k-v_*\rVert_\infty\le\gamma^k\lVert V_0-v_*\rVert_\infty$, và $\lVert V-v_*\rVert_\infty\le\Delta_*(V)/(1-\gamma)$. `LẶP-GIÁ-TRỊ` lặp $V\leftarrow T_*V$, dừng khi $\Delta_*(V)\le\eta$ và trả chính sách tham lam theo bảng cuối. Theo Hệ quả 03.18, $q_*=Q_{v_*}$ và $v_*(s)=\max_aq_*(s,a)$.

**Xe đua** (Ví dụ 04.1). Trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$); $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ là trạng thái kết thúc. Ở $\mathrm M$ và $\mathrm N$, người lái chọn chậm ($\mathrm{ch}$) hoặc nhanh ($\mathrm{nh}$). Hàm động lực:

| $s$ | $a$ | $s'$ | $r$ | $p(s',r\mid s,a)$ |
|---|---|---|---:|---:|
| $\mathrm M$ | chậm | $\mathrm M$ | $1$ | $1$ |
| $\mathrm M$ | nhanh | $\mathrm M$ | $2$ | $\tfrac12$ |
| $\mathrm M$ | nhanh | $\mathrm N$ | $2$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm M$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm N$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | nhanh | $\mathrm Q$ | $-10$ | $1$ |

Khi đề không nói khác, $\gamma=\tfrac12$. Bảng trên trạng thái viết theo thứ tự $(\mathrm M;\mathrm N)$; bảng trên các cặp viết theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$. Năm chính sách và giá trị của chúng với $\gamma=\tfrac12$ (Ví dụ 04.1):

| Chính sách | Ở $\mathrm M$ | Ở $\mathrm N$ | $v_\pi(\mathrm M)$ | $v_\pi(\mathrm N)$ |
|---|---|---|---:|---:|
| $\pi_1$ | nhanh | chậm | $\tfrac72$ | $\tfrac52$ |
| $\pi_{\mathrm{ch}}$ (luôn chậm) | chậm | chậm | $2$ | $2$ |
| $\pi_{\mathrm{nh}}$ (luôn nhanh) | nhanh | nhanh | $-\tfrac23$ | $-10$ |
| $\pi_2$ | chậm | nhanh | $2$ | $-10$ |
| $\pi_{\mathrm{deu}}$ (chọn đều) | mỗi hành động $\tfrac12$ | mỗi hành động $\tfrac12$ | $\tfrac{24}{17}$ | $-\tfrac{84}{17}$ |

Với $\gamma=\tfrac12$, $\pi_1$ là chính sách tối ưu, $v_*=(\tfrac72;\tfrac52)$ và $q_*=q_{\pi_1}=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ (Ví dụ 03.10, 04.9).

**Nhiệm vụ không chiết khấu** (Đọc thêm "Đánh giá lặp không chiết khấu khi lượt kết thúc chắc chắn" của ghi chú). Lưới $4\times4$ và bài toán người đánh bạc dưới đây dùng $\gamma=1$. Khi dưới chính sách $\pi$ lượt kết thúc với xác suất $1$ từ mọi trạng thái, $v_\pi$ là nghiệm duy nhất của $V=T_\pi V$, và dãy $V_{k+1}=T_\pi V_k$ hội tụ về $v_\pi$ (Sutton và Barto, 2018, §4.1, trang 74). Các công thức (2.1), (4.1), (5.1) dùng được với $\gamma=1$. Mọi phát biểu cần $0\le\gamma<1$ thì không áp dụng: tính co của Mệnh đề 04.3, 04.21, chặn $\Delta/(1-\gamma)$ của Hệ quả 04.7, 04.23 và Định lý 03.17.

**Lưới $4\times4$** (Sutton và Barto, 2018, Ví dụ 4.1, trang 76, và Hình 4.1, trang 77). Các trạng thái không kết thúc $1,\dots,14$ và một trạng thái kết thúc $\mathrm T$ chiếm hai ô góc, xếp theo hàng:

| | cột 1 | cột 2 | cột 3 | cột 4 |
|---|---|---|---|---|
| hàng 1 | $\mathrm T$ | $1$ | $2$ | $3$ |
| hàng 2 | $4$ | $5$ | $6$ | $7$ |
| hàng 3 | $8$ | $9$ | $10$ | $11$ |
| hàng 4 | $12$ | $13$ | $14$ | $\mathrm T$ |

- Ở mỗi trạng thái có bốn hành động lên ($\uparrow$), xuống ($\downarrow$), phải ($\rightarrow$), trái ($\leftarrow$), chuyển tất định sang ô kề theo hướng đó; hành động đưa ra ngoài lưới giữ nguyên trạng thái.
- Mọi chuyển có phần thưởng $-1$, kể cả chuyển vào $\mathrm T$; $\gamma=1$.
- Chính sách chọn đều $\pi$ chọn mỗi hành động với xác suất $\tfrac14$. Giá trị $v_\pi$ của nó, xếp theo cùng vị trí, là

| | cột 1 | cột 2 | cột 3 | cột 4 |
|---|---:|---:|---:|---:|
| hàng 1 | $0$ | $-14$ | $-20$ | $-22$ |
| hàng 2 | $-14$ | $-18$ | $-20$ | $-20$ |
| hàng 3 | $-20$ | $-20$ | $-18$ | $-14$ |
| hàng 4 | $-22$ | $-20$ | $-14$ | $0$ |

**Người đánh bạc** (Sutton và Barto, 2018, Ví dụ 4.3, trang 84).

- Trạng thái là vốn $s\in\{1,\dots,99\}$; vốn $0$ và vốn $100$ là hai trạng thái kết thúc.
- Hành động là tiền cược nguyên $a\in\{0,1,\dots,\min(s,100-s)\}$.
- Đồng xu ra mặt ngửa với xác suất $p_h$: vốn thành $s+a$; ra mặt sấp với xác suất $1-p_h$: vốn thành $s-a$.
- Phần thưởng bằng $1$ ở chuyển đưa vốn tới $100$, bằng $0$ ở mọi chuyển khác; $\gamma=1$.

Khi đó $v_\pi(s)$ là xác suất đạt vốn $100$ từ vốn $s$ dưới $\pi$. Đặt $V(0)=0$ và $V(100)=1$ cho hai trạng thái kết thúc, phần thưởng $1$ được gộp vào $V(100)$, và (4.1) thành
$$
Q_V(s,a)=p_h\,V(s+a)+(1-p_h)\,V(s-a).
$$

**Tương ứng với sách.** (4.4) của sách là (2.2); (4.5) của sách là lượt quét $V_{k+1}=T_\pi V_k$; (4.10) của sách là lượt quét $V_{k+1}=T_*V_k$. Sách viết $v_k$ cho $V_k$, $\theta$ cho ngưỡng $\eta$, và đánh số các phần của giả mã lặp chính sách ở trang 80 là 1 (khởi tạo), 2 (đánh giá chính sách), 3 (cải thiện chính sách).

## Mức nhận biết

### Bài tập 04.7. Giá trị hành động trên lưới 4×4

**Mức độ:** nhận biết; mục tiêu học tập 3; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 4.1, §4.1, trang 76; dữ kiện của Ví dụ 4.1, trang 76, và Hình 4.1, trang 77.

::: exercise Bài tập 04.7 (Giá trị hành động trên lưới 4×4)
Lưới $4\times4$ có các trạng thái không kết thúc $1,\dots,14$ và trạng thái kết thúc $\mathrm T$ ở hai ô góc:

| | cột 1 | cột 2 | cột 3 | cột 4 |
|---|---|---|---|---|
| hàng 1 | $\mathrm T$ | $1$ | $2$ | $3$ |
| hàng 2 | $4$ | $5$ | $6$ | $7$ |
| hàng 3 | $8$ | $9$ | $10$ | $11$ |
| hàng 4 | $12$ | $13$ | $14$ | $\mathrm T$ |

Bốn hành động lên ($\uparrow$), xuống ($\downarrow$), phải ($\rightarrow$), trái ($\leftarrow$) chuyển tất định sang ô kề; hành động đưa ra ngoài lưới giữ nguyên trạng thái. Mọi chuyển có phần thưởng $-1$, và $\gamma=1$. Chính sách chọn đều $\pi$ có giá trị

| | cột 1 | cột 2 | cột 3 | cột 4 |
|---|---:|---:|---:|---:|
| hàng 1 | $0$ | $-14$ | $-20$ | $-22$ |
| hàng 2 | $-14$ | $-18$ | $-20$ | $-20$ |
| hàng 3 | $-20$ | $-20$ | $-18$ | $-14$ |
| hàng 4 | $-22$ | $-20$ | $-14$ | $0$ |

- (a) Tính $q_\pi(11,\downarrow)$.
- (b) Tính $q_\pi(7,\downarrow)$.
:::

::: hint Gợi ý Bài tập 04.7
Theo Mệnh đề 03.3, $q_\pi=Q_{v_\pi}$ với $Q_V$ của (4.1). Mỗi chuyển ở đây tất định, nên tổng trong (4.1) chỉ còn một số hạng.
:::

::: solution Lời giải Bài tập 04.7
Chuyển tất định với phần thưởng $-1$ và $\gamma=1$, nên (4.1) với $V=v_\pi$ cho
$$
q_\pi(s,a)=-1+v_\pi(s'),
$$
với $s'$ là ô mà $a$ đưa tới từ $s$, và $v_\pi(\mathrm T)=0$.

**Câu (a).** Ô $11$ ở hàng 3, cột 4; đi xuống tới ô $\mathrm T$ ở hàng 4, cột 4. Do đó
$$
q_\pi(11,\downarrow)=-1+v_\pi(\mathrm T)=-1+0=-1 .
$$

**Câu (b).** Ô $7$ ở hàng 2, cột 4; đi xuống tới ô $11$. Do đó
$$
q_\pi(7,\downarrow)=-1+v_\pi(11)=-1+(-14)=-15 .
$$

**Kiểm tra lại.** Theo Mệnh đề 03.4, $v_\pi(s)=\sum_a\pi(a\mid s)\,q_\pi(s,a)$. Từ $11$, bốn hành động lên, xuống, phải, trái dẫn tới $7$, $\mathrm T$, $11$, $10$, nên
$$
\tfrac14\bigl[(-1-20)+(-1+0)+(-1-14)+(-1-18)\bigr]=\tfrac14\cdot(-56)=-14=v_\pi(11).
$$
Từ $7$, bốn hành động dẫn tới $3$, $11$, $7$, $6$, nên $\tfrac14\bigl[-23-15-21-21\bigr]=-20=v_\pi(7)$. Hai lỗi thường gặp:

- quên phần thưởng $-1$ của chuyển vào $\mathrm T$, vì giá trị của ô góc trong bảng là $0$: được $q_\pi(11,\downarrow)=0$;
- lấy $v_\pi(7)$ làm giá trị nhìn trước của hành động xuống từ $7$: được $-20$ thay cho $-15$.
:::

### Bài tập 04.8. Phương trình Bellman và đánh giá lặp cho giá trị hành động

**Mức độ:** câu (a) nhận biết, câu (b) chứng minh, câu (c) tính toán; mục tiêu học tập 1 và 2; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 4.3, §4.1, trang 76; đẳng thức (4.3)–(4.5) của sách, trang 74; câu (b), (c) do học phần thêm.

::: exercise Bài tập 04.8 (Phương trình Bellman và đánh giá lặp cho giá trị hành động)
Cho MDP hữu hạn với hàm động lực $p(s',r\mid s,a)$, chính sách $\pi$ trên trạng thái, phần thưởng bị chặn và $0\le\gamma<1$. Với giá trị trạng thái và mọi $s\in\mathcal S$, ba đẳng thức dưới đây là (4.3), (4.4) và (4.5) của sách:
$$
\begin{aligned}
v_\pi(s)&=\mathbb E_\pi\bigl[R_{t+1}+\gamma\,v_\pi(S_{t+1})\mid S_t=s\bigr],\\
v_\pi(s)&=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr],\\
V_{k+1}(s)&=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,V_k(s')\bigr].
\end{aligned}
$$

- (a) Viết ba đẳng thức tương ứng cho $q_\pi(s,a)$, $s\in\mathcal S$, $a\in\mathcal A(s)$, và cho dãy bảng $Q_k$ trên các cặp $(s,a)$.
- (b) Gọi $T^q_\pi$ là ánh xạ biến $Q_k$ thành $Q_{k+1}$ ở đẳng thức thứ ba của câu (a). Chứng minh $\max_{s,a}\lvert(T^q_\pi Q)(s,a)-(T^q_\pi Q')(s,a)\rvert\le\gamma\max_{s,a}\lvert Q(s,a)-Q'(s,a)\rvert$, và suy ra $Q_k\to q_\pi$ từ mọi bảng $Q_0$.
- (c) Trên xe đua với $\gamma=\tfrac12$, chính sách $\pi_1$ lái nhanh ở Mát và chậm ở Nóng, và $q_{\pi_1}=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$. Hàm động lực: $(\mathrm M,\mathrm{ch})$ về $\mathrm M$ với phần thưởng $1$; $(\mathrm M,\mathrm{nh})$ về $\mathrm M$ hoặc $\mathrm N$, mỗi khả năng $\tfrac12$, phần thưởng $2$; $(\mathrm N,\mathrm{ch})$ về $\mathrm M$ hoặc $\mathrm N$, mỗi khả năng $\tfrac12$, phần thưởng $1$; $(\mathrm N,\mathrm{nh})$ vào trạng thái kết thúc $\mathrm Q$ với phần thưởng $-10$. Từ $Q_0=0$, tính $Q_1$, $Q_2$, $Q_3$ và sai số $\max_{s,a}\lvert Q_k(s,a)-q_{\pi_1}(s,a)\rvert$ với $k=0,1,2,3$. So tỉ số của hai sai số liên tiếp với $\gamma$.
:::

::: hint Gợi ý Bài tập 04.8
Ở câu (a), bắt đầu từ $G_t=R_{t+1}+\gamma G_{t+1}$ với điều kiện $S_t=s$, $A_t=a$; hành động $A_{t+1}$ được chọn theo $\pi(\cdot\mid S_{t+1})$. Ở câu (b), làm như chứng minh Mệnh đề 04.3(b): phần thưởng triệt tiêu trong hiệu, và các trọng số $p(s',r\mid s,a)\,\pi(a'\mid s')$ không âm, tổng không vượt quá $1$.
:::

::: solution Lời giải Bài tập 04.8
Quy ước $q_\pi(s',a')=0$ và $Q_k(s',a')=0$ khi $s'$ kết thúc, vì mọi phần thưởng sau khi vào trạng thái kết thúc bằng $0$.

**Câu (a).** Ba đẳng thức là
$$
\begin{aligned}
q_\pi(s,a)&=\mathbb E_\pi\bigl[R_{t+1}+\gamma\,q_\pi(S_{t+1},A_{t+1})\mid S_t=s,A_t=a\bigr],\\
q_\pi(s,a)&=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\sum_{a'}\pi(a'\mid s')\,q_\pi(s',a')\Bigr],\\
Q_{k+1}(s,a)&=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\sum_{a'}\pi(a'\mid s')\,Q_k(s',a')\Bigr].
\end{aligned}
$$
Đẳng thức đầu: $G_t=R_{t+1}+\gamma G_{t+1}$, và khi tác tử theo $\pi$ từ bước $t+1$, kỳ vọng của $G_{t+1}$ khi biết $S_{t+1}=s'$, $A_{t+1}=a'$ là $q_\pi(s',a')$ (Bổ đề 03.2(d)). Đẳng thức thứ hai là (2.4) của Bài 03 (Hệ quả 03.6): cặp $(S_{t+1},R_{t+1})$ có phân phối $p(\cdot,\cdot\mid s,a)$, rồi $A_{t+1}$ có phân phối $\pi(\cdot\mid s')$. Đẳng thức thứ ba dùng vế phải của đẳng thức thứ hai làm phép gán, như (4.5) của sách dùng (4.4) của sách.

Thứ tự hai tổng ngược với (4.4) của sách: hành động $a$ ở bước $t$ đã ấn định, nên tổng theo $p$ đứng ngoài và trọng số $\pi$ chỉ xuất hiện ở bước $t+1$.

**Câu (b).** Với hai bảng $Q$, $Q'$, đặt $e=\max_{s,a}\lvert Q(s,a)-Q'(s,a)\rvert$. Phần thưởng triệt tiêu trong hiệu:
$$
\begin{aligned}
\bigl\lvert(T^q_\pi Q)(s,a)-(T^q_\pi Q')(s,a)\bigr\rvert
&=\gamma\,\Bigl\lvert\sum_{s',r}p(s',r\mid s,a)\sum_{a'}\pi(a'\mid s')\bigl(Q(s',a')-Q'(s',a')\bigr)\Bigr\rvert\\
&\le\gamma\,e\sum_{s'\in\mathcal S}\sum_rp(s',r\mid s,a)\\
&\le\gamma\,e .
\end{aligned}
$$
Dòng thứ hai dùng $\sum_{a'}\pi(a'\mid s')=1$ và hiệu bằng $0$ ở trạng thái kết thúc; dòng thứ ba dùng việc tổng xác suất trên các trạng thái không kết thúc không vượt quá $1$. Lấy cực đại theo $(s,a)$ được bất đẳng thức cần chứng minh.

Đẳng thức thứ hai của câu (a) nói $q_\pi=T^q_\pi q_\pi$. Áp bất đẳng thức với $Q=Q_k$, $Q'=q_\pi$:
$$
\max_{s,a}\lvert Q_k(s,a)-q_\pi(s,a)\rvert\le\gamma^k\max_{s,a}\lvert Q_0(s,a)-q_\pi(s,a)\rvert\to0 ,
$$
như Hệ quả 04.5. Hai điểm bất động $X$, $Y$ của $T^q_\pi$ có khoảng cách $e\le\gamma e$, nên $e=0$: $q_\pi$ là điểm bất động duy nhất.

**Câu (c).** Với $\pi_1$, hành động ở trạng thái kế là nhanh ở Mát và chậm ở Nóng. Đặt $\mu_k=\tfrac12Q_k(\mathrm M,\mathrm{nh})+\tfrac12Q_k(\mathrm N,\mathrm{ch})$. Đẳng thức thứ ba của câu (a) cho
$$
\begin{aligned}
Q_{k+1}(\mathrm M,\mathrm{ch})&=1+\tfrac12\,Q_k(\mathrm M,\mathrm{nh}),\\
Q_{k+1}(\mathrm M,\mathrm{nh})&=2+\tfrac12\,\mu_k,\\
Q_{k+1}(\mathrm N,\mathrm{ch})&=1+\tfrac12\,\mu_k,\\
Q_{k+1}(\mathrm N,\mathrm{nh})&=-10 .
\end{aligned}
$$

- $k=0$: $Q_0=0$, $\mu_0=0$, nên $Q_1=(1;2;1;-10)$.
- $k=1$: $Q_1(\mathrm M,\mathrm{nh})=2$, $\mu_1=\tfrac12\cdot2+\tfrac12\cdot1=\tfrac32$, nên $Q_2=(1+1;\ 2+\tfrac34;\ 1+\tfrac34;\ -10)=(2;\tfrac{11}4;\tfrac74;-10)$.
- $k=2$: $Q_2(\mathrm M,\mathrm{nh})=\tfrac{11}4$, $\mu_2=\tfrac12\cdot\tfrac{11}4+\tfrac12\cdot\tfrac74=\tfrac94$, nên $Q_3=(1+\tfrac{11}8;\ 2+\tfrac98;\ 1+\tfrac98;\ -10)=(\tfrac{19}8;\tfrac{25}8;\tfrac{17}8;-10)$.

Sai số so với $q_{\pi_1}=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$:

| $k$ | $Q_k$ | sai số | tỉ số với sai số trước |
|---:|---|---:|---:|
| $0$ | $(0;0;0;0)$ | $10$ | |
| $1$ | $(1;2;1;-10)$ | $\tfrac74$ | $\tfrac7{40}$ |
| $2$ | $(2;\tfrac{11}4;\tfrac74;-10)$ | $\tfrac34$ | $\tfrac37$ |
| $3$ | $(\tfrac{19}8;\tfrac{25}8;\tfrac{17}8;-10)$ | $\tfrac38$ | $\tfrac12$ |

Sai số ở $k=0$ đạt tại $(\mathrm N,\mathrm{nh})$; từ $k=1$, cặp đó đã đúng $-10$. Mọi tỉ số không vượt quá $\gamma=\tfrac12$, như câu (b); từ $k=2$, ba thành phần còn lại có cùng sai số $\tfrac34$, rồi $\tfrac38$, và tỉ số bằng đúng $\tfrac12$.

**Kiểm tra lại.** Đặt $W_k(s)=\sum_a\pi_1(a\mid s)Q_k(s,a)$, tức $(Q_k(\mathrm M,\mathrm{nh});Q_k(\mathrm N,\mathrm{ch}))$. Đẳng thức thứ ba của câu (a) là $Q_{k+1}=Q_{W_k}$ theo (4.1), nên $W_{k+1}=T_{\pi_1}W_k$ và $W_0=0$; vậy $W_k$ phải là dãy $V_k$ của đánh giá lặp $\pi_1$ từ $(0;0)$ ở Ví dụ 04.4. Bảng trên cho $W_1=(2;1)$, $W_2=(\tfrac{11}4;\tfrac74)$, $W_3=(\tfrac{25}8;\tfrac{17}8)$, đúng ba hàng của Ví dụ 04.4. Hai lỗi thường gặp:

- dùng lại hành động $a$ ở trạng thái kế, $Q_k(s',a)$, thay cho hành động $\pi_1(s')$: được $Q_2(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot Q_1(\mathrm M,\mathrm{ch})=\tfrac32$ thay cho $2$;
- thay trung bình theo $\pi(\cdot\mid s')$ bằng $\max_{a'}Q_k(s',a')$, quy tắc lặp cho $q_*$: từ $Q_0=0$, hai quy tắc cho cùng các bảng, vì $\pi_1$ chọn hành động đạt cực đại của mọi $Q_k$; từ $Q_0=(\tfrac23;-\tfrac23;-\tfrac53;-10)$, quy tắc sai cho $Q_1(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot\tfrac23=\tfrac43$ thay cho $1+\tfrac12\cdot(-\tfrac23)=\tfrac23$.
:::

### Bài tập 04.9. Lặp giá trị cho giá trị hành động

**Mức độ:** câu (a) nhận biết, câu (b) chứng minh, câu (c) tính toán; mục tiêu học tập 5; mạch 5.

**Nguồn:** Sutton và Barto (2018), Bài tập 4.10, §4.4, trang 84; đẳng thức (4.10) của sách, trang 83; câu (b), (c) do học phần thêm.

::: exercise Bài tập 04.9 (Lặp giá trị cho giá trị hành động)
Cho MDP hữu hạn với hàm động lực $p(s',r\mid s,a)$ và $0\le\gamma<1$. Lặp giá trị trên bảng trạng thái dùng quy tắc (4.10) của sách, tức $V_{k+1}=T_*V_k$ với $T_*$ của (5.1):
$$
V_{k+1}(s)=\max_{a\in\mathcal A(s)}\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma V_k(s')\bigr],\qquad s\in\mathcal S .
$$

- (a) Viết quy tắc tương ứng cho $Q_{k+1}(s,a)$, $s\in\mathcal S$, $a\in\mathcal A(s)$.
- (b) Đặt $V_k(s)=\max_aQ_k(s,a)$. Chứng minh $Q_{k+1}=Q_{V_k}$ theo (4.1) và $V_{k+1}=T_*V_k$. Suy ra $Q_k\to q_*$, biết $q_*=Q_{v_*}$ (Hệ quả 03.18).
- (c) Trên xe đua với $\gamma=\tfrac12$ và hàm động lực như Bài tập 04.8, xuất phát từ $Q_0=q_{\pi_{\mathrm{nh}}}=(\tfrac23;-\tfrac23;-\tfrac53;-10)$ của chính sách luôn nhanh, theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$. Tính $Q_1$, $Q_2$, hành động đạt cực đại của $Q_0$, $Q_1$, $Q_2$ ở mỗi trạng thái, và sai số so với $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$.
:::

::: hint Gợi ý Bài tập 04.9
Trong (4.10) của sách, phép cực đại chọn hành động ở bước đầu. Với bảng giá trị hành động, hành động ở bước đầu đã ấn định; phép cực đại chuyển sang hành động ở trạng thái kế, đặt bên trong tổng theo $(s',r)$.
:::

::: solution Lời giải Bài tập 04.9
**Câu (a).** Với quy ước $\max_{a'}Q_k(s',a')=0$ khi $s'$ kết thúc,
$$
Q_{k+1}(s,a)=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\max_{a'\in\mathcal A(s')}Q_k(s',a')\Bigr].
$$
Điểm bất động của quy tắc này là phương trình Bellman tối ưu cho giá trị hành động, (6.3) của Bài 03.

**Câu (b).** Với $V_k(s')=\max_{a'}Q_k(s',a')$, vế phải của câu (a) là (4.1) với $V=V_k$, nên $Q_{k+1}=Q_{V_k}$. Lấy cực đại theo $a$:
$$
V_{k+1}(s)=\max_aQ_{k+1}(s,a)=\max_aQ_{V_k}(s,a)=(T_*V_k)(s).
$$
Hệ quả 04.23(b) cho $\lVert V_k-v_*\rVert_\infty\le\gamma^k\lVert V_0-v_*\rVert_\infty\to0$. Lấy hiệu của $Q_{k+1}=Q_{V_k}$ và $q_*=Q_{v_*}$, phần thưởng triệt tiêu:
$$
\lvert Q_{k+1}(s,a)-q_*(s,a)\rvert=\gamma\Bigl\lvert\sum_{s',r}p(s',r\mid s,a)\bigl(V_k(s')-v_*(s')\bigr)\Bigr\rvert\le\gamma\lVert V_k-v_*\rVert_\infty\to0 .
$$

**Câu (c).** Đặt $m_k(s)=\max_aQ_k(s,a)$ và $\mu_k=\tfrac12m_k(\mathrm M)+\tfrac12m_k(\mathrm N)$. Câu (a) cho
$$
Q_{k+1}=\bigl(1+\tfrac12m_k(\mathrm M);\ 2+\tfrac12\mu_k;\ 1+\tfrac12\mu_k;\ -10\bigr).
$$

- $k=0$: $m_0(\mathrm M)=\max\{\tfrac23,-\tfrac23\}=\tfrac23$ tại chậm; $m_0(\mathrm N)=\max\{-\tfrac53,-10\}=-\tfrac53$ tại chậm. $\mu_0=\tfrac12\cdot\tfrac23+\tfrac12\cdot(-\tfrac53)=-\tfrac12$, nên $Q_1=(1+\tfrac13;\ 2-\tfrac14;\ 1-\tfrac14;\ -10)=(\tfrac43;\tfrac74;\tfrac34;-10)$.
- $k=1$: $m_1(\mathrm M)=\max\{\tfrac43,\tfrac74\}=\tfrac74$ tại nhanh; $m_1(\mathrm N)=\max\{\tfrac34,-10\}=\tfrac34$ tại chậm. $\mu_1=\tfrac12\cdot\tfrac74+\tfrac12\cdot\tfrac34=\tfrac54$, nên $Q_2=(1+\tfrac78;\ 2+\tfrac58;\ 1+\tfrac58;\ -10)=(\tfrac{15}8;\tfrac{21}8;\tfrac{13}8;-10)$.
- $k=2$: $m_2(\mathrm M)=\tfrac{21}8$ tại nhanh; $m_2(\mathrm N)=\tfrac{13}8$ tại chậm.

| $k$ | $Q_k$ | đạt cực đại ở $\mathrm M$, $\mathrm N$ | sai số so với $q_*$ |
|---:|---|---|---:|
| $0$ | $(\tfrac23;-\tfrac23;-\tfrac53;-10)$ | chậm, chậm | $\tfrac{25}6$ |
| $1$ | $(\tfrac43;\tfrac74;\tfrac34;-10)$ | nhanh, chậm | $\tfrac74$ |
| $2$ | $(\tfrac{15}8;\tfrac{21}8;\tfrac{13}8;-10)$ | nhanh, chậm | $\tfrac78$ |

Chính sách tham lam theo $Q_0$ là luôn chậm; từ $Q_1$, nó là $\pi_1$, chính sách tối ưu. Từ $k=1$, sai số giảm đúng một nửa mỗi lượt; từ $k=2$, ba thành phần đầu của $Q_k-q_*$ bằng nhau.

**Kiểm tra lại.** $Q_0=q_{\pi_{\mathrm{nh}}}=Q_{V_0}$ với $V_0=v_{\pi_{\mathrm{nh}}}$, nên câu (b) cho $m_k=T_*^{k+1}v_{\pi_{\mathrm{nh}}}$: dãy $m_0,m_1,m_2$ phải là $V_1,V_2,V_3$, theo chỉ số của Ví dụ 04.10, của lặp giá trị từ $v_{\pi_{\mathrm{nh}}}$. Bảng trên cho $m_0=(\tfrac23;-\tfrac53)$, $m_1=(\tfrac74;\tfrac34)$, $m_2=(\tfrac{21}8;\tfrac{13}8)$, đúng ba hàng $k=1,2,3$ của Ví dụ 04.10. Hai lỗi thường gặp:

- đặt phép cực đại ngoài tổng, chọn một hành động chung cho mọi trạng thái kế: ở $k=1$, $\max\{\tfrac12\cdot\tfrac43+\tfrac12\cdot\tfrac34,\ \tfrac12\cdot\tfrac74+\tfrac12\cdot(-10)\}=\tfrac{25}{24}$ thay cho $\mu_1=\tfrac54$, nên $Q_2(\mathrm M,\mathrm{nh})=\tfrac{121}{48}$ thay cho $\tfrac{21}8=\tfrac{126}{48}$;
- lấy cực đại ở trạng thái hiện tại thay cho trạng thái kế: được $Q_1(\mathrm M,\mathrm{nh})=2+\tfrac12\cdot\tfrac23=\tfrac73$ thay cho $\tfrac74$.
:::

## Mức tính toán hoặc chứng minh

### Bài tập 04.10. Thêm một trạng thái vào lưới 4×4

**Mức độ:** tính toán; mục tiêu học tập 2; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 4.2, §4.1, trang 76; dữ kiện của Ví dụ 4.1, trang 76, và Hình 4.1, trang 77; câu (c) do học phần thêm.

::: exercise Bài tập 04.10 (Thêm một trạng thái vào lưới 4×4)
Lưới $4\times4$ có các trạng thái không kết thúc $1,\dots,14$ và trạng thái kết thúc $\mathrm T$ ở hai ô góc:

| | cột 1 | cột 2 | cột 3 | cột 4 |
|---|---|---|---|---|
| hàng 1 | $\mathrm T$ | $1$ | $2$ | $3$ |
| hàng 2 | $4$ | $5$ | $6$ | $7$ |
| hàng 3 | $8$ | $9$ | $10$ | $11$ |
| hàng 4 | $12$ | $13$ | $14$ | $\mathrm T$ |

Bốn hành động lên ($\uparrow$), xuống ($\downarrow$), phải ($\rightarrow$), trái ($\leftarrow$) chuyển tất định sang ô kề, đi ra ngoài lưới thì đứng yên; mọi chuyển có phần thưởng $-1$; $\gamma=1$. Chính sách chọn đều $\pi$ có giá trị

| | cột 1 | cột 2 | cột 3 | cột 4 |
|---|---:|---:|---:|---:|
| hàng 1 | $0$ | $-14$ | $-20$ | $-22$ |
| hàng 2 | $-14$ | $-18$ | $-20$ | $-20$ |
| hàng 3 | $-20$ | $-20$ | $-18$ | $-14$ |
| hàng 4 | $-22$ | $-20$ | $-14$ | $0$ |

Thêm trạng thái $15$ ngay dưới $13$. Ở $15$, các hành động trái, lên, phải, xuống đưa tác tử tới $12$, $13$, $14$, $15$.

- (a) Các chuyển từ những trạng thái cũ giữ nguyên. Tính $v_\pi(15)$.
- (b) Đổi thêm động lực ở $13$: hành động xuống từ $13$ đưa tác tử tới $15$. Tính $v_\pi(15)$ trong trường hợp này.
- (c) Trong bối cảnh câu (a), chạy đánh giá lặp đồng bộ $V_{k+1}=T_\pi V_k$ từ bảng cũ, với $V_0(15)=0$. Tính $V_1(15)$, $V_2(15)$ và công thức của sai số $\lvert V_k(15)-v_\pi(15)\rvert$. Cần bao nhiêu lượt quét để sai số không quá $10^{-3}$?
:::

::: hint Gợi ý Bài tập 04.10
Ở (a), không trạng thái cũ nào đi tới $15$, nên phương trình $V=T_\pi V$ của chúng không đổi. Ở (b), phương trình của $13$ chứa $v_\pi(15)$; thử giữ bảng cũ, đoán $v_\pi(15)$ từ câu (a), rồi kiểm mọi phương trình. Ở (c), các trạng thái cũ không đổi qua các lượt; viết lượt quét ở $15$ cho hiệu $V_k(15)-v_\pi(15)$.
:::

::: solution Lời giải Bài tập 04.10
Dưới $\pi$, từ mọi trạng thái có một đường tới $\mathrm T$ dài không quá $3$ bước, mỗi bước có xác suất $\tfrac14$. Do đó trong mỗi khối $3$ bước, lượt kết thúc với xác suất ít nhất $4^{-3}$, và lượt kết thúc với xác suất $1$ từ mọi trạng thái, với cả hai động lực. Khi đó $v_\pi$ là nghiệm duy nhất của $V=T_\pi V$ (Sutton và Barto, 2018, §4.1, trang 74), nên một bảng thỏa mọi phương trình chính là $v_\pi$.

**Câu (a).** Phương trình của các trạng thái cũ không chứa $15$, nên bảng cũ vẫn thỏa chúng. Phương trình ở $15$ là
$$
\begin{aligned}
v_\pi(15)&=-1+\tfrac14\bigl[v_\pi(12)+v_\pi(13)+v_\pi(14)+v_\pi(15)\bigr]\\
&=-1+\tfrac14\bigl[-22-20-14+v_\pi(15)\bigr]\\
&=-1-14+\tfrac14\,v_\pi(15).
\end{aligned}
$$
Chuyển vế: $\tfrac34\,v_\pi(15)=-15$, nên $v_\pi(15)=-20$.

**Câu (b).** Chỉ phương trình của $13$ thay đổi: hành động xuống từ $13$ trước đây giữ nguyên $13$, nay đưa tới $15$. Các hành động lên, trái, phải từ $13$ dẫn tới $9$, $12$, $14$. Phương trình mới là
$$
v_\pi(13)=-1+\tfrac14\bigl[v_\pi(9)+v_\pi(12)+v_\pi(14)+v_\pi(15)\bigr].
$$
Thế bảng cũ và $v_\pi(15)=-20$: vế phải bằng $-1+\tfrac14(-20-22-14-20)=-1-19=-20=v_\pi(13)$. Phương trình ở $15$ như câu (a) và vẫn đúng với $v_\pi(13)=-20$, $v_\pi(15)=-20$. Mọi phương trình khác không chứa $15$ và không đổi. Vậy bảng cũ cùng $v_\pi(15)=-20$ thỏa toàn bộ hệ, và $v_\pi(15)=-20$.

**Câu (c).** Phương trình của các trạng thái cũ không chứa $15$ và bảng cũ thỏa chúng, nên mọi lượt quét giữ nguyên các trạng thái cũ. Ở $15$, như câu (a),
$$
V_{k+1}(15)=-1+\tfrac14\bigl[-22-20-14+V_k(15)\bigr]=-15+\tfrac14\,V_k(15).
$$
Từ $V_0(15)=0$: $V_1(15)=-15$ và $V_2(15)=-15+\tfrac14\cdot(-15)=-\tfrac{75}4$. Trừ phương trình $v_\pi(15)=-15+\tfrac14\,v_\pi(15)$ của câu (a):
$$
V_{k+1}(15)-v_\pi(15)=\tfrac14\bigl(V_k(15)-v_\pi(15)\bigr),\qquad\lvert V_k(15)-v_\pi(15)\rvert=20\cdot4^{-k}.
$$
Sai số là $20$, $5$, $\tfrac54$ ở $k=0,1,2$. Điều kiện $20\cdot4^{-k}\le10^{-3}$ là $4^k\ge20\,000$; vì $4^7=16\,384$ và $4^8=65\,536$, cần $8$ lượt. Với $\gamma=1$, Hệ quả 04.5 không áp dụng; ở đây sai số giảm theo hệ số $\tfrac14$, xác suất hành động xuống giữ nguyên $15$.

**Kiểm tra lại.** Ở (b), giá trị nhìn trước của hành động xuống từ $13$ trước đây là $-1+v_\pi(13)=-21$, nay là $-1+v_\pi(15)=-21$: hai số bằng nhau, nên trung bình ở $13$ không đổi, và không giá trị nào của bảng cũ đổi. Hai lỗi thường gặp:

- bỏ hành động xuống giữ nguyên $15$ và chia cho $3$: $v_\pi(15)=-1+\tfrac13(-56)=-\tfrac{59}3$;
- quên phần thưởng $-1$: được $v_\pi(15)=\tfrac14(-56+v_\pi(15))$, tức $-\tfrac{56}3$.
:::

### Bài tập 04.11. Sửa giả mã lặp chính sách để bảo đảm dừng

**Mức độ:** chứng minh và tính toán; mục tiêu học tập 3 và 4; mạch 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 4.4, §4.3, trang 82; giả mã lặp chính sách, trang 80; câu (a), (b) và vế đầu của câu (d) tính trên xe đua của ghi chú, với chi phí mỗi bước.

::: exercise Bài tập 04.11 (Sửa giả mã lặp chính sách để bảo đảm dừng)
Sách trình bày lặp chính sách như sau, với ngưỡng nhỏ $\eta>0$.

1. Khởi tạo: chọn tùy ý $V(s)\in\mathbb R$ và $\pi(s)\in\mathcal A(s)$ với mọi $s\in\mathcal S$; $V=0$ ở trạng thái kết thúc.
2. Đánh giá chính sách: lặp các lượt quét tại chỗ $V(s)\leftarrow\sum_{s',r}p(s',r\mid s,\pi(s))\bigl[r+\gamma V(s')\bigr]$ cho mọi $s\in\mathcal S$, tới khi thay đổi lớn nhất trong lượt nhỏ hơn $\eta$.
3. Cải thiện chính sách: đặt cờ ổn định là đúng. Với mỗi $s\in\mathcal S$: ghi $a_{\mathrm{cu}}\leftarrow\pi(s)$; gán $\pi(s)\leftarrow\operatorname{arg\,max}_aQ_V(s,a)$; nếu $a_{\mathrm{cu}}\ne\pi(s)$ thì đặt cờ ổn định là sai. Nếu cờ ổn định đúng, dừng và trả $V$, $\pi$; nếu không, quay lại phần 2.

Giả mã có thể không bao giờ dừng nếu chính sách cứ đổi qua lại giữa hai hay nhiều chính sách tốt như nhau. Ở câu (a), (b), (c) và vế đầu của câu (d), phần 2 được thay bằng đánh giá chính xác, $V=v_\pi$.

Xét xe đua với $\gamma=\tfrac12$, mỗi phần thưởng bị trừ chi phí $c=\tfrac{25}2$, kể cả chuyển vào $\mathrm Q$:

| $(s,a)$ | trạng thái kế | phần thưởng | xác suất |
|---|---|---:|---:|
| $(\mathrm M,\mathrm{ch})$ | $\mathrm M$ | $-\tfrac{23}2$ | $1$ |
| $(\mathrm M,\mathrm{nh})$ | $\mathrm M$ / $\mathrm N$ | $-\tfrac{21}2$ | $\tfrac12$ / $\tfrac12$ |
| $(\mathrm N,\mathrm{ch})$ | $\mathrm M$ / $\mathrm N$ | $-\tfrac{23}2$ | $\tfrac12$ / $\tfrac12$ |
| $(\mathrm N,\mathrm{nh})$ | $\mathrm Q$ (kết thúc) | $-\tfrac{45}2$ | $1$ |

- (a) Tính $v_{\pi_1}$ và $v_{\pi_{\mathrm{nh}}}$, với $\pi_1$ lái nhanh ở Mát, chậm ở Nóng, và $\pi_{\mathrm{nh}}$ luôn nhanh. Tính $Q_V$ với $V=v_{\pi_1}$, và chỉ ra rằng cả hai chính sách đều tối ưu.
- (b) Chạy giả mã từ $\pi^{(0)}=\pi_{\mathrm{ch}}$ (luôn chậm), với quy tắc: khi nhiều hành động cùng đạt cực đại, phép $\operatorname{arg\,max}$ chọn một hành động khác $a_{\mathrm{cu}}$. Chứng tỏ giả mã không dừng.
- (c) Sửa phần 3 để thuật toán dừng với mọi MDP hữu hạn và mọi chính sách ban đầu, khi phần 2 là đánh giá chính xác. Chứng minh điều đó.
- (d) Với quy tắc chọn hành động đầu tiên theo thứ tự (chậm, nhanh) khi hòa, giả mã gốc có dừng trên ví dụ này không? Khi phần 2 dừng theo ngưỡng $\eta$, chứng minh ở câu (c) hỏng ở bước nào, và cần sửa thêm gì?
:::

::: hint Gợi ý Bài tập 04.11
Cờ ổn định bị đặt là sai mỗi khi $\operatorname{arg\,max}$ trả một hành động khác $a_{\mathrm{cu}}$, kể cả khi $a_{\mathrm{cu}}$ cũng đạt cực đại. So phần 3 với `CẢI-THIỆN-THAM-LAM` của Thuật toán 04.15, và lập luận như chứng minh Mệnh đề 04.17. Ở vế sau của câu (d), đặt $\delta=\max_{s,a}\lvert Q_V(s,a)-Q_{v_\pi}(s,a)\rvert$ và tìm bước của chứng minh câu (c) dùng $V=v_\pi$.
:::

::: solution Lời giải Bài tập 04.11
**Câu (a).** Với $\pi_1$, đặt $\nu=\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)$. Phương trình $v=T_{\pi_1}v$ là
$$
v(\mathrm M)=-\tfrac{21}2+\tfrac12\nu,\qquad v(\mathrm N)=-\tfrac{23}2+\tfrac12\nu .
$$
Lấy trung bình hai phương trình: $\nu=-11+\tfrac12\nu$, nên $\nu=-22$ và $v_{\pi_1}=(-\tfrac{43}2;-\tfrac{45}2)$.

Với $\pi_{\mathrm{nh}}$, $v(\mathrm N)=-\tfrac{45}2$, và
$$
v(\mathrm M)=-\tfrac{21}2+\tfrac12\bigl(\tfrac12v(\mathrm M)-\tfrac{45}4\bigr)=-\tfrac{129}8+\tfrac14v(\mathrm M),
$$
nên $\tfrac34v(\mathrm M)=-\tfrac{129}8$ và $v_{\pi_{\mathrm{nh}}}=(-\tfrac{43}2;-\tfrac{45}2)=v_{\pi_1}$.

Với $V=(-\tfrac{43}2;-\tfrac{45}2)$, $\nu=-22$, và (4.1) cho
$$
\begin{aligned}
Q_V(\mathrm M,\mathrm{ch})&=-\tfrac{23}2+\tfrac12\cdot\bigl(-\tfrac{43}2\bigr)=-\tfrac{89}4,\\
Q_V(\mathrm M,\mathrm{nh})&=-\tfrac{21}2+\tfrac12\cdot(-22)=-\tfrac{43}2,\\
Q_V(\mathrm N,\mathrm{ch})&=-\tfrac{23}2+\tfrac12\cdot(-22)=-\tfrac{45}2,\\
Q_V(\mathrm N,\mathrm{nh})&=-\tfrac{45}2+\tfrac12\cdot0=-\tfrac{45}2 .
\end{aligned}
$$
Ở Mát, nhanh đạt cực đại chặt; ở Nóng, hai hành động hòa ở $-\tfrac{45}2$. Cả $\pi_1$ và $\pi_{\mathrm{nh}}$ đều chọn hành động đạt cực đại ở mọi trạng thái, nên cả hai ổn định (Định nghĩa 04.16) và tối ưu (Định lý 04.18), với $v_*=(-\tfrac{43}2;-\tfrac{45}2)$.

**Câu (b).** *Vòng 1.* Với $\pi_{\mathrm{ch}}$, $v(\mathrm M)=-\tfrac{23}2+\tfrac12v(\mathrm M)$ cho $v(\mathrm M)=-23$; $v(\mathrm N)=-\tfrac{23}2+\tfrac14(-23)+\tfrac14v(\mathrm N)$ cho $v(\mathrm N)=-23$. Khi đó
$$
Q_V=\bigl(-23;\ -22;\ -23;\ -\tfrac{45}2\bigr),
$$
theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$. Nhanh đạt cực đại chặt ở cả hai trạng thái, chính sách thành $\pi_{\mathrm{nh}}$ và cờ là sai.

*Vòng 2.* $V=v_{\pi_{\mathrm{nh}}}$ và $Q_V$ như câu (a). Ở Nóng, $a_{\mathrm{cu}}=\mathrm{nh}$ và hai hành động hòa; quy tắc chọn chậm. Chính sách thành $\pi_1$ và cờ là sai.

*Vòng 3.* $V=v_{\pi_1}=v_{\pi_{\mathrm{nh}}}$, nên $Q_V$ không đổi. Ở Nóng, $a_{\mathrm{cu}}=\mathrm{ch}$; quy tắc chọn nhanh. Chính sách trở về $\pi_{\mathrm{nh}}$ và cờ là sai.

Từ vòng 2, dãy chính sách là $\pi_{\mathrm{nh}},\pi_1,\pi_{\mathrm{nh}},\pi_1,\dots$, cờ ổn định luôn sai, và giả mã không dừng, dù mọi chính sách của dãy từ vòng 2 đều tối ưu.

**Câu (c).** Thay phần 3 bằng: đặt cờ ổn định là đúng; với mỗi $s\in\mathcal S$, tính $Q_V(s,a)$ cho mọi $a\in\mathcal A(s)$; **nếu $Q_V(s,\pi(s))<\max_aQ_V(s,a)$**, gán $\pi(s)$ là một hành động đạt $\max_aQ_V(s,a)$ và đặt cờ là sai; nếu không, giữ $\pi(s)$. Đây là `CẢI-THIỆN-THAM-LAM` của Thuật toán 04.15, quy tắc phá hòa giữ hành động cũ.

Chứng minh dừng, với đánh giá chính xác. Xét một vòng có cờ sai, với chính sách $\pi$ và chính sách mới $\pi'\ne\pi$.

- Ở mọi $s$, $\pi'(s)$ đạt cực đại, nên $Q_{v_\pi}(s,\pi'(s))\ge Q_{v_\pi}(s,\pi(s))=v_\pi(s)$: đó là (4.2).
- Ở trạng thái $s$ mà $\pi'(s)\ne\pi(s)$, phép gán chỉ xảy ra khi $Q_{v_\pi}(s,\pi(s))<\max_aQ_{v_\pi}(s,a)$, nên (4.2) chặt ở $s$.
- Định lý 04.14 cho $v_{\pi'}\ge v_\pi$ và $v_{\pi'}(s)>v_\pi(s)$, nên $v_{\pi'}\ne v_\pi$.

Dãy giá trị không giảm và đổi sau mỗi vòng có cờ sai, nên như chứng minh Mệnh đề 04.17, không chính sách nào xuất hiện hai lần. Có $\prod_s\lvert\mathcal A(s)\rvert$ chính sách tất định, nên thuật toán dừng sau không quá chừng ấy vòng. Khi dừng, $\pi$ ổn định và tối ưu (Định lý 04.18). Trên ví dụ này, từ $\pi_{\mathrm{ch}}$, vòng 1 cho $\pi_{\mathrm{nh}}$; ở vòng 2, ở Nóng $Q_V(\mathrm N,\mathrm{nh})=-\tfrac{45}2$ đã đạt cực đại, nên giữ nhanh, và thuật toán dừng ở $\pi_{\mathrm{nh}}$ sau hai lần đánh giá.

**Câu (d).** Vòng 1 cho $\pi_{\mathrm{nh}}$ như câu (b). Ở vòng 2, ở Nóng, chậm đứng trước trong thứ tự, nên chính sách thành $\pi_1$ và cờ là sai. Ở vòng 3, $V=v_{\pi_1}=v_{\pi_{\mathrm{nh}}}$, quy tắc lại chọn chậm, bằng $a_{\mathrm{cu}}$, nên giả mã dừng ở $\pi_1$ sau ba lần đánh giá.

Với đánh giá chính xác, quy tắc theo thứ tự cố định cũng bảo đảm dừng. Chính sách mới là một hàm của $V$. Nếu một vòng đổi chính sách mà giá trị không đổi, $v_{\pi'}=v_\pi$, thì vòng sau tính lại đúng bảng $Q_V$ ấy và chọn lại $\pi'$, nên giả mã dừng. Ở mọi vòng, chính sách mới chọn hành động đạt cực đại, nên (4.2) thỏa và giá trị không giảm. Nếu không có vòng nào như trên, giá trị đổi sau mỗi vòng có cờ sai, và lập luận của câu (c) cho thấy không chính sách nào lặp lại.

Khi phần 2 dừng theo ngưỡng $\eta$, bảng $V$ chỉ gần $v_\pi$; đặt $\delta=\max_{s,a}\lvert Q_V(s,a)-Q_{v_\pi}(s,a)\rvert$. Chứng minh câu (c) hỏng ở hai bước đầu: cả (4.2) lẫn tính chặt của nó đều suy từ $Q_V$ với $V=v_\pi$, còn hành động mới chỉ đạt cực đại của $Q_V$. Với $\delta>0$ và hành động mới $a'$, từ $Q_V(s,a')>Q_V(s,\pi(s))$ chỉ suy ra $Q_{v_\pi}(s,a')>Q_{v_\pi}(s,\pi(s))-2\delta$. Khi đó (4.2) không còn được bảo đảm, Định lý 04.14 không cho $v_{\pi'}\ne v_\pi$, và lập luận "không chính sách nào xuất hiện hai lần" mất, với cả quy tắc giữ hành động cũ lẫn quy tắc thứ tự cố định.

Cách sửa thêm: giữ $\pi(s)$ khi $Q_V(s,\pi(s))\ge\max_aQ_V(s,a)-\tau$, với dung sai $\tau>2\delta$; nếu không, chọn một hành động $a'$ đạt $\max_aQ_V(s,a)$. Khi đổi ở $s$, $Q_V(s,a')-Q_V(s,\pi(s))>\tau$, nên
$$
Q_{v_\pi}(s,a')-Q_{v_\pi}(s,\pi(s))\ge\bigl[Q_V(s,a')-\delta\bigr]-\bigl[Q_V(s,\pi(s))+\delta\bigr]>\tau-2\delta>0 .
$$
Ở trạng thái giữ hành động cũ, (4.2) thỏa với dấu bằng. Vậy (4.2) thỏa ở mọi trạng thái và chặt ở mọi trạng thái đổi hành động, Định lý 04.14 cho $v_{\pi'}\ne v_\pi$, và lập luận của Mệnh đề 04.17 dùng lại được. Khi dừng, ở mọi $s$ chỉ có $Q_{v_\pi}(s,\pi(s))\ge\max_aQ_{v_\pi}(s,a)-\tau-2\delta$, nên Định lý 04.18 không cho chính sách đó tối ưu. Khi phần 2 cho $\lVert V-v_\pi\rVert_\infty\le\varepsilon$, (4.1) cho $\delta\le\gamma\varepsilon$, nên chọn $\tau>2\gamma\varepsilon$.

Biến thể thứ tự cố định với dung sai, chọn hành động đầu tiên có $Q_V(s,a)\ge\max_{a'}Q_V(s,a')-\tau$, chỉ bảo đảm $Q_{v_\pi}(s,a)\ge Q_{v_\pi}(s,\pi(s))-\tau-2\delta$: hành động được chọn có thể kém hành động hiện tại, và (4.2) có thể hỏng. Chẳng hạn với $\delta=0$, $\pi(s)=\mathrm{nh}$ đạt cực đại và $Q_{v_\pi}(s,\mathrm{ch})=Q_{v_\pi}(s,\mathrm{nh})-\tfrac\tau2$: quy tắc chọn chậm, và (4.2) hỏng ở $s$. Vì vậy cách sửa giữ hành động cũ. Notebook thực hành dùng $\tau=10^{-9}$.

**Kiểm tra lại.** Liệt kê bốn chính sách tất định với chi phí $c=\tfrac{25}2$: $v_{\pi_{\mathrm{ch}}}=(-23;-23)$ theo câu (b); với $\pi_2$ (chậm ở Mát, nhanh ở Nóng), $v(\mathrm M)=-23$ vì xe ở lại Mát, và $v(\mathrm N)=-\tfrac{45}2$. Cực đại theo từng trạng thái của bốn bảng là $(-\tfrac{43}2;-\tfrac{45}2)$, đạt đúng bởi $\pi_1$ và $\pi_{\mathrm{nh}}$, khớp với câu (a). Hai lỗi thường gặp:

- quên trừ chi phí ở chuyển vào $\mathrm Q$: khi đó $v_{\pi_{\mathrm{nh}}}=(-\tfrac{52}3;-10)$, $Q(\mathrm N,\mathrm{ch})=-\tfrac{55}3<-10$, không còn hòa, và ví dụ không cho thấy lỗi của giả mã;
- cho rằng việc đổi qua lại đến từ sai số của đánh giá: ở câu (b), giá trị của $\pi_1$ và $\pi_{\mathrm{nh}}$ bằng nhau đúng, nên giả mã gốc không dừng cả khi đánh giá chính xác.
:::

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 04.12. Lặp chính sách trên giá trị hành động

**Mức độ:** vận dụng; mục tiêu học tập 4 và 6; mạch 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 4.5, §4.3, trang 82; giả mã lặp chính sách, trang 80; câu (c) tính trên xe đua của ghi chú.

::: exercise Bài tập 04.12 (Lặp chính sách trên giá trị hành động)
Thuật toán 04.15 tìm một chính sách tối ưu và $v_*$ bằng cách xen kẽ đánh giá $v_\pi$ và cải thiện tham lam theo $v_\pi$, trên MDP hữu hạn với hàm động lực $p(s',r\mid s,a)$ và $0\le\gamma<1$.

- (a) Viết một thuật toán đầy đủ tính $q_*$ theo cùng cách, trong đó bước đánh giá tính $q_\pi$ và bước cải thiện chỉ đọc bảng giá trị hành động. Nêu đầu vào, đầu ra, quy tắc phá hòa và điều kiện dừng.
- (b) Với đánh giá bằng giải hệ và $I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$, chứng minh thuật toán dừng với nhãn "ổn định" và bảng trả về là $q_*$. Khi bước đánh giá là các lượt quét dừng theo ngưỡng, kết luận nào còn đúng?
- (c) Chạy thuật toán trên xe đua với $\gamma=\tfrac12$, từ $\pi^{(0)}=\pi_2$ (chậm ở Mát, nhanh ở Nóng). Hàm động lực: $(\mathrm M,\mathrm{ch})$ về $\mathrm M$ với phần thưởng $1$; $(\mathrm M,\mathrm{nh})$ về $\mathrm M$ hoặc $\mathrm N$, mỗi khả năng $\tfrac12$, phần thưởng $2$; $(\mathrm N,\mathrm{ch})$ về $\mathrm M$ hoặc $\mathrm N$, mỗi khả năng $\tfrac12$, phần thưởng $1$; $(\mathrm N,\mathrm{nh})$ vào trạng thái kết thúc $\mathrm Q$ với phần thưởng $-10$. Đánh giá bằng cách giải hệ. Ghi bảng giá trị hành động và chính sách mới ở mỗi vòng.
- (d) So chi phí một vòng của thuật toán với Thuật toán 04.15, ở bước đánh giá và ở bước cải thiện.
:::

::: hint Gợi ý Bài tập 04.12
Với chính sách tất định $\pi$, đẳng thức thứ hai của Bài tập 04.8(a) thành $q_\pi(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,q_\pi(s',\pi(s'))\bigr]$. Vì $q_\pi=Q_{v_\pi}$, bước cải thiện theo $q_\pi$ chọn đúng các hành động mà `CẢI-THIỆN-THAM-LAM`$(v_\pi,\pi)$ chọn; dùng quy tắc phá hòa của Bài tập 04.11(c).
:::

::: solution Lời giải Bài tập 04.12
**Câu (a).** Quy ước $Q(s',\cdot)=0$ khi $s'$ kết thúc.

**Đầu vào.** Hàm động lực $p$; $0\le\gamma<1$; chính sách tất định $\pi^{(0)}$; ngân sách $I_{\max}$ vòng.

**Đầu ra.** Chính sách tất định $\pi$, bảng $Q$ trên mọi cặp $(s,a)$ và một nhãn: "ổn định" hoặc "chưa chứng nhận".

1. $\pi\leftarrow\pi^{(0)}$.
2. Với $i=1,\dots,I_{\max}$:
   - **Đánh giá:** $Q\leftarrow$ nghiệm của hệ $\sum_s\lvert\mathcal A(s)\rvert$ phương trình
   $$
   Q(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,Q(s',\pi(s'))\bigr],\qquad s\in\mathcal S,\ a\in\mathcal A(s),
   $$
   bằng giải hệ, hoặc bằng các lượt quét của Bài tập 04.8(a) với $\pi$ tất định, xuất phát từ bảng của vòng trước.
   - **Cải thiện:** với mỗi $s$, nếu $Q(s,\pi(s))=\max_aQ(s,a)$ thì $\pi'(s)\leftarrow\pi(s)$; nếu không, $\pi'(s)\leftarrow$ một hành động đạt $\max_aQ(s,a)$.
   - **Kiểm dừng:** nếu $\pi'=\pi$, trả $(\pi,Q)$ với nhãn "ổn định"; nếu không, $\pi\leftarrow\pi'$, trừ khi $i=I_{\max}$.
3. Trả $(\pi,Q)$ với nhãn "chưa chứng nhận".

**Câu (b).** Xét đánh giá bằng giải hệ và $I_{\max}\ge\prod_s\lvert\mathcal A(s)\rvert$. Theo Bài tập 04.8(b), với $\pi$ tất định, ánh xạ ở vế phải của hệ co với hệ số $\gamma$ trên các cặp, nên hệ có nghiệm duy nhất; theo Bài tập 04.8(a), $q_\pi$ là một nghiệm. Vậy bước đánh giá cho $Q=q_\pi$. Theo Mệnh đề 03.3, $q_\pi=Q_{v_\pi}$, nên bước cải thiện so đúng các số mà `CẢI-THIỆN-THAM-LAM`$(v_\pi,\pi)$ so, với cùng quy tắc phá hòa. Dãy chính sách trùng dãy của Thuật toán 04.15 từ cùng $\pi^{(0)}$, và Mệnh đề 04.17 cho thuật toán dừng sau không quá $\prod_s\lvert\mathcal A(s)\rvert$ vòng, trong ngân sách $I_{\max}$, ở một chính sách ổn định $\pi$. Theo Định lý 04.18, $\pi$ tối ưu và $v_\pi=v_*$, nên $Q=q_\pi=Q_{v_\pi}=Q_{v_*}=q_*$ theo Hệ quả 03.18.

Khi bước đánh giá là các lượt quét dừng theo ngưỡng, $Q$ chỉ gần $q_\pi$; đặt $\delta=\lVert Q-q_\pi\rVert_\infty$. Bước "$Q=q_\pi$" của chứng minh trên mất, nên Mệnh đề 04.17 không còn áp dụng. Nếu bước cải thiện giữ $\pi(s)$ khi $Q(s,\pi(s))\ge\max_aQ(s,a)-\tau$ và $\delta<\tfrac\tau2$ ở mọi vòng, lập luận của Bài tập 04.11(d), với $Q$ thay cho $Q_V$, cho mỗi lần đổi là một cải thiện chặt theo $q_\pi$, nên thuật toán vẫn dừng sau không quá $\prod_s\lvert\mathcal A(s)\rvert$ vòng. Khi dừng, ở mọi $s$,
$$
q_\pi(s,\pi(s))\ge Q(s,\pi(s))-\delta\ge\max_aQ(s,a)-\tau-\delta\ge\max_aq_\pi(s,a)-\tau-2\delta .
$$
Bất đẳng thức này yếu hơn điều kiện ổn định, nên Định lý 04.18 không cho $\pi$ tối ưu, và $Q$ chỉ gần $q_\pi$.

**Câu (c).** Thứ tự các cặp: $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$. Ở mọi vòng, $Q(\mathrm N,\mathrm{nh})=-10$, vì cặp đó vào $\mathrm Q$.

*Vòng 1, $\pi=\pi_2$.* Hành động ở trạng thái kế là chậm ở Mát, nhanh ở Nóng:
$$
\begin{aligned}
Q(\mathrm M,\mathrm{ch})&=1+\tfrac12Q(\mathrm M,\mathrm{ch}) &&\Rightarrow\ Q(\mathrm M,\mathrm{ch})=2,\\
Q(\mathrm M,\mathrm{nh})&=2+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12\cdot(-10)\bigr)&&=0,\\
Q(\mathrm N,\mathrm{ch})&=1+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12\cdot(-10)\bigr)&&=-1 .
\end{aligned}
$$
$Q=(2;0;-1;-10)$. Ở Mát, chậm đạt cực đại, giữ chậm; ở Nóng, $-1>-10$, đổi sang chậm. Chính sách mới là $\pi_{\mathrm{ch}}$.

*Vòng 2, $\pi=\pi_{\mathrm{ch}}$.* Hành động ở trạng thái kế là chậm ở cả hai:
$$
\begin{aligned}
Q(\mathrm M,\mathrm{ch})&=1+\tfrac12Q(\mathrm M,\mathrm{ch}) &&\Rightarrow\ Q(\mathrm M,\mathrm{ch})=2,\\
Q(\mathrm N,\mathrm{ch})&=1+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12Q(\mathrm N,\mathrm{ch})\bigr)&&\Rightarrow\ Q(\mathrm N,\mathrm{ch})=2,\\
Q(\mathrm M,\mathrm{nh})&=2+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12\cdot2\bigr)&&=3 .
\end{aligned}
$$
$Q=(2;3;2;-10)$. Ở Mát, $3>2$, đổi sang nhanh; ở Nóng giữ chậm. Chính sách mới là $\pi_1$.

*Vòng 3, $\pi=\pi_1$.* Đặt $\mu=\tfrac12Q(\mathrm M,\mathrm{nh})+\tfrac12Q(\mathrm N,\mathrm{ch})$. Hệ cho $Q(\mathrm M,\mathrm{nh})=2+\tfrac12\mu$ và $Q(\mathrm N,\mathrm{ch})=1+\tfrac12\mu$; lấy trung bình, $\mu=\tfrac32+\tfrac12\mu$, nên $\mu=3$. Do đó $Q(\mathrm M,\mathrm{nh})=\tfrac72$, $Q(\mathrm N,\mathrm{ch})=\tfrac52$ và $Q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot\tfrac72=\tfrac{11}4$.
$Q=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$. Nhanh đạt cực đại ở Mát, chậm ở Nóng: chính sách không đổi, thuật toán trả $\pi_1$ với nhãn "ổn định" sau ba lần đánh giá, và $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$.

**Câu (d).** Bảng có $\sum_s\lvert\mathcal A(s)\rvert\le nm$ ô thay cho $n$ ô.

- Đánh giá. Giải trực tiếp hệ $nm$ ẩn tốn khoảng $\tfrac23(nm)^3$ phép tính, gấp $m^3$ lần phép giải hệ $n$ ẩn của Thuật toán 04.15. Một lượt quét có $nm$ ô, mỗi ô một tổng trên tối đa $n$ trạng thái kế với hành động $\pi(s')$ đã biết, nên tốn $O(n^2m)$, bằng một lượt của Thuật toán 04.8.
- Cải thiện. Chỉ so các số $Q(s,a)$ đã có, $O(nm)$ phép tính, và không dùng $p$; Thuật toán 04.15 phải tính lại mọi $Q_V(s,a)$ theo (4.1), $O(n^2m)$ phép tính, và cần $p$.

**Kiểm tra lại.** Với $v_{\pi_2}=(2;-10)$, (4.1) cho $Q_{v_{\pi_2}}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot2=2$, $Q_{v_{\pi_2}}(\mathrm M,\mathrm{nh})=2+\tfrac12\cdot\tfrac12(2-10)=0$ và $Q_{v_{\pi_2}}(\mathrm N,\mathrm{ch})=1+\tfrac12\cdot(-4)=-1$, đúng bảng của vòng 1. Bảng của vòng 3 bằng $q_*$ cho ở mục "Hướng dẫn và ký hiệu". Hai lỗi thường gặp:

- dùng $\max_{a'}Q(s',a')$ thay cho $Q(s',\pi(s'))$ ở bước đánh giá: hệ khi đó là (6.3) của Bài 03, nghiệm là $q_*$ ngay ở vòng 1, với $Q(\mathrm M,\mathrm{ch})=\tfrac{11}4\ne2=v_{\pi_2}(\mathrm M)$; bước đánh giá không còn đánh giá $\pi$;
- dùng lại hành động $a$ ở trạng thái kế: ở vòng 1 được $Q(\mathrm N,\mathrm{ch})=1+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12Q(\mathrm N,\mathrm{ch})\bigr)$, tức $2$ thay cho $-1$.
:::

### Bài tập 04.13. Lặp chính sách trên lớp chính sách ε-mềm

**Mức độ:** vận dụng; mục tiêu học tập 3 và 4; mạch 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 4.6, §4.3, trang 82; giả mã lặp chính sách, trang 80; câu (b) tính trên xe đua của ghi chú.

::: exercise Bài tập 04.13 (Lặp chính sách trên lớp chính sách ε-mềm)
Cho MDP hữu hạn với hàm động lực $p(s',r\mid s,a)$, $0\le\gamma<1$ và một số $0<\varepsilon\le1$. Một chính sách $\pi$ trên trạng thái là **$\varepsilon$-mềm** ($\varepsilon$-soft) nếu $\pi(a\mid s)\ge\varepsilon/\lvert\mathcal A(s)\rvert$ với mọi $s\in\mathcal S$, $a\in\mathcal A(s)$. Chỉ được xét các chính sách $\varepsilon$-mềm. Trong bài này $\varepsilon$ là độ mềm của chính sách, không phải sai số cho phép của Hệ quả 04.7. Giả mã lặp chính sách của sách gồm ba phần: 1 (khởi tạo $V$ và $\pi$ tất định tùy ý), 2 (đánh giá $\pi$ bằng các lượt quét $V(s)\leftarrow\sum_{s',r}p(s',r\mid s,\pi(s))[r+\gamma V(s')]$), 3 (cải thiện: $\pi(s)\leftarrow\operatorname{arg\,max}_aQ_V(s,a)$, dừng khi không trạng thái nào đổi hành động).

- (a) Mô tả định tính các thay đổi cần làm ở phần 3, rồi phần 2, rồi phần 1, và giải thích vì sao thuật toán sau khi sửa vẫn dừng.
- (b) Trên xe đua với $\gamma=\tfrac12$ và $\varepsilon=\tfrac12$: mỗi trạng thái có hai hành động, nên mỗi hành động có xác suất ít nhất $\tfrac14$. Hàm động lực: $(\mathrm M,\mathrm{ch})$ về $\mathrm M$ với phần thưởng $1$; $(\mathrm M,\mathrm{nh})$ về $\mathrm M$ hoặc $\mathrm N$, mỗi khả năng $\tfrac12$, phần thưởng $2$; $(\mathrm N,\mathrm{ch})$ về $\mathrm M$ hoặc $\mathrm N$, mỗi khả năng $\tfrac12$, phần thưởng $1$; $(\mathrm N,\mathrm{nh})$ vào trạng thái kết thúc $\mathrm Q$ với phần thưởng $-10$. Chạy thuật toán đã sửa, đánh giá chính xác, từ chính sách chọn đều, với $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$. So giá trị của chính sách khi dừng với $v_*=(\tfrac72;\tfrac52)$.
:::

::: hint Gợi ý Bài tập 04.13
Trong các chính sách $\varepsilon$-mềm, chính sách dồn hết phần xác suất còn tự do, $1-\varepsilon$, vào một hành động tham lam là chính sách **$\varepsilon$-tham lam** ($\varepsilon$-greedy). Với một chính sách $\varepsilon$-mềm $\pi$, viết $\sum_a\pi(a\mid s)Q(s,a)$ thành $\tfrac{\varepsilon}{\lvert\mathcal A(s)\rvert}\sum_aQ(s,a)$ cộng $1-\varepsilon$ nhân một trung bình có trọng số của $Q(s,\cdot)$, rồi dùng Định lý 04.14.
:::

::: solution Lời giải Bài tập 04.13
**Câu (a).** Ở mỗi trạng thái $s$, một chính sách $\varepsilon$-tham lam được xác định bởi một hành động tham lam $a^\star(s)$:
$$
\pi(a\mid s)=\frac{\varepsilon}{\lvert\mathcal A(s)\rvert}+(1-\varepsilon)\,\mathbb 1\bigl[a=a^\star(s)\bigr].
$$

*Phần 3, cải thiện.* Với $V=v_\pi$, tính $Q_V(s,a)$ cho mọi $a$; đặt $a^\star(s)$ là một hành động đạt $\max_aQ_V(s,a)$, giữ $a^\star(s)$ cũ khi nó vẫn đạt cực đại; chính sách mới là chính sách $\varepsilon$-tham lam theo $a^\star$. Phép gán $\pi(s)\leftarrow\operatorname{arg\,max}$ của sách cho một chính sách tất định, không $\varepsilon$-mềm, nên phải thay. Cờ ổn định là sai khi $a^\star$ đổi ở một trạng thái nào đó.

Chính sách mới thỏa (4.2). Với một chính sách $\varepsilon$-mềm $\pi$, các trọng số $w(a)=\bigl(\pi(a\mid s)-\varepsilon/\lvert\mathcal A(s)\rvert\bigr)/(1-\varepsilon)$ không âm và có tổng $1$ khi $\varepsilon<1$, nên
$$
\begin{aligned}
\sum_a\pi(a\mid s)Q_V(s,a)&=\frac{\varepsilon}{\lvert\mathcal A(s)\rvert}\sum_aQ_V(s,a)+(1-\varepsilon)\sum_aw(a)Q_V(s,a)\\
&\le\frac{\varepsilon}{\lvert\mathcal A(s)\rvert}\sum_aQ_V(s,a)+(1-\varepsilon)\,Q_V\bigl(s,a^\star(s)\bigr)\\
&=\sum_a\pi'(a\mid s)Q_V(s,a),
\end{aligned}
$$
với $\pi'$ là chính sách $\varepsilon$-tham lam theo $a^\star$, vì $\sum_aw(a)Q_V(s,a)\le\max_aQ_V(s,a)=Q_V(s,a^\star(s))$. Với $V=v_\pi$, vế trái bằng $v_\pi(s)$, nên (4.2) thỏa, và Định lý 04.14 cho $v_{\pi'}\ge v_\pi$. Khi $\varepsilon=1$, lớp chỉ còn chính sách chọn đều, và thuật toán dừng ngay.

*Phần 2, đánh giá.* Chính sách không còn tất định, nên lượt quét dùng đủ (2.1): $V(s)\leftarrow\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)[r+\gamma V(s')]$, thay cho một hành động $\pi(s)$. Mỗi trạng thái cần $\lvert\mathcal A(s)\rvert$ giá trị nhìn trước thay cho một.

*Phần 1, khởi tạo.* Khởi tạo $\pi$ bằng một chính sách $\varepsilon$-mềm, chẳng hạn chính sách $\varepsilon$-tham lam theo một $a^\star(s)$ tùy ý, hoặc chính sách chọn đều; lưu $a^\star(s)$ thay cho $\pi(s)$.

*Vì sao dừng.* Từ vòng 1, mọi chính sách là $\varepsilon$-tham lam, nên chỉ có $\prod_s\lvert\mathcal A(s)\rvert$ chính sách có thể xuất hiện. Khi $a^\star$ đổi ở $s$, $a^\star(s)$ cũ không đạt cực đại, nên vế phải của bất đẳng thức trên lớn hơn vế trái chặt khi $\varepsilon<1$, và Định lý 04.14 cho giá trị tăng chặt ở $s$. Như chứng minh Mệnh đề 04.17, không chính sách nào lặp lại, nên thuật toán dừng. Chính sách khi dừng là tốt nhất trong lớp chính sách $\varepsilon$-mềm, nhưng nói chung không tối ưu (Sutton và Barto, 2018, §5.4, trang 101–103).

**Câu (b).** Chính sách $\varepsilon$-tham lam ở đây chọn $a^\star(s)$ với xác suất $\tfrac34$, hành động kia với xác suất $\tfrac14$. Đặt $\nu=\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)$; theo (4.1), $Q_v=(1+\tfrac12v(\mathrm M);\ 2+\tfrac12\nu;\ 1+\tfrac12\nu;\ -10)$.

*Vòng 1.* Với $v_{\pi_{\mathrm{deu}}}$, $\nu=-\tfrac{30}{17}$ và $Q=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$. Hành động tham lam là chậm ở cả hai trạng thái; chính sách mới $\pi_A$ chọn chậm với xác suất $\tfrac34$ ở Mát và ở Nóng.

*Vòng 2.* Phương trình $v=T_{\pi_A}v$:
$$
\begin{aligned}
v(\mathrm M)&=\tfrac34\bigl(1+\tfrac12v(\mathrm M)\bigr)+\tfrac14\bigl(2+\tfrac12\nu\bigr),\\
v(\mathrm N)&=\tfrac34\bigl(1+\tfrac12\nu\bigr)+\tfrac14\cdot(-10).
\end{aligned}
$$
Khai triển $\nu$, hai phương trình thành $9v(\mathrm M)=20+v(\mathrm N)$ và $13v(\mathrm N)=-28+3v(\mathrm M)$, nên $v_{\pi_A}=(\tfrac{116}{57};-\tfrac{32}{19})\approx(2{,}035;-1{,}684)$. Khi đó $\nu=\tfrac{10}{57}$ và $Q=(\tfrac{115}{57};\tfrac{119}{57};\tfrac{62}{57};-10)$: tham lam là nhanh ở Mát, chậm ở Nóng. Chính sách mới $\pi_B$ chọn nhanh với xác suất $\tfrac34$ ở Mát, chậm với xác suất $\tfrac34$ ở Nóng.

*Vòng 3.* Phương trình ở Mát thành $v(\mathrm M)=\tfrac14\bigl(1+\tfrac12v(\mathrm M)\bigr)+\tfrac34\bigl(2+\tfrac12\nu\bigr)$, tức $11v(\mathrm M)=28+3v(\mathrm N)$; phương trình ở Nóng như vòng 2. Do đó $v_{\pi_B}=(\tfrac{140}{67};-\tfrac{112}{67})\approx(2{,}090;-1{,}672)$. Khi đó $\nu=\tfrac{14}{67}$ và $Q=(\tfrac{137}{67};\tfrac{141}{67};\tfrac{74}{67};-10)$: tham lam vẫn là nhanh ở Mát, chậm ở Nóng, nên thuật toán dừng ở $\pi_B$ sau ba lần đánh giá.

$\pi_B$ là chính sách $\varepsilon$-tham lam quanh $\pi_1$. Giá trị của nó, $(2{,}090;-1{,}672)$, thấp hơn $v_*=(3{,}5;2{,}5)$ ở cả hai trạng thái: với xác suất $\tfrac14$, xe lái nhanh ở Nóng và nhận $-10$.

**Kiểm tra lại.** Kiểm (4.2) ở vòng 1: ở Mát, $\tfrac34\cdot\tfrac{29}{17}+\tfrac14\cdot\tfrac{19}{17}=\tfrac{53}{34}\ge\tfrac{48}{34}=v_{\pi_{\mathrm{deu}}}(\mathrm M)$; ở Nóng, $\tfrac34\cdot\tfrac2{17}+\tfrac14\cdot(-10)=-\tfrac{41}{17}\ge-\tfrac{84}{17}$. Giải hệ cho bốn chính sách $\varepsilon$-tham lam: quanh $\pi_{\mathrm{ch}}$, $(\tfrac{116}{57};-\tfrac{32}{19})$; quanh $\pi_1$, $(\tfrac{140}{67};-\tfrac{112}{67})$; quanh $\pi_2$, $(\tfrac{92}{67};-\tfrac{512}{67})$; quanh $\pi_{\mathrm{nh}}$, $(\tfrac49;-\tfrac{208}{27})$. Bảng quanh $\pi_1$ lớn nhất ở cả hai trạng thái, khớp với chính sách khi dừng. Hai lỗi thường gặp:

- giữ phép $\operatorname{arg\,max}$ tất định ở phần 3: chính sách sau vòng 1 không còn $\varepsilon$-mềm, và thuật toán trả $\pi_1$ với $v_*=(3{,}5;2{,}5)$, một chính sách ngoài lớp được phép;
- đổi phần 3 mà giữ phần 2 với một hành động $\pi(s)$: bước đánh giá cho giá trị của chính sách tất định theo $a^\star$, chẳng hạn $(2;2)$ cho $\pi_A$ thay cho $(\tfrac{116}{57};-\tfrac{32}{19})$.
:::

### Bài tập 04.14. Hình dạng chính sách tối ưu của bài toán người đánh bạc

**Mức độ:** vận dụng; mục tiêu học tập 5; mạch 5.

**Nguồn:** Sutton và Barto (2018), Bài tập 4.8, §4.4, trang 84; dữ kiện của Ví dụ 4.3 và Hình 4.3, trang 84; câu (c) do học phần thêm.

::: exercise Bài tập 04.14 (Hình dạng chính sách tối ưu của bài toán người đánh bạc)
Một người đánh bạc có vốn $s\in\{1,\dots,99\}$ và đặt cược một số nguyên $a\in\{0,1,\dots,\min(s,100-s)\}$ vào một lần tung đồng xu. Mặt ngửa ra với xác suất $p_h=0{,}4$, và vốn thành $s+a$; mặt sấp ra với xác suất $0{,}6$, và vốn thành $s-a$. Ván kết thúc khi vốn đạt $100$ hoặc về $0$. Phần thưởng bằng $1$ ở chuyển đưa vốn tới $100$, bằng $0$ ở mọi chuyển khác; $\gamma=1$. Với $V(0)=0$, $V(100)=1$, giá trị nhìn trước là $Q_V(s,a)=0{,}4\,V(s+a)+0{,}6\,V(s-a)$. Giá trị tối ưu $v_*(s)$ là xác suất đạt $100$ từ vốn $s$ dưới chính sách tối ưu; một số giá trị, làm tròn tới sáu chữ số thập phân:

| $s$ | $v_*(s)$ |
|---:|---:|
| $1$ | $0{,}002066$ |
| $2$ | $0{,}005164$ |
| $25$ | $0{,}16$ |
| $49$ | $0{,}376222$ |
| $50$ | $0{,}4$ |
| $51$ | $0{,}403098$ |
| $52$ | $0{,}407746$ |
| $75$ | $0{,}64$ |
| $99$ | $0{,}964333$ |

Hình 4.3 của sách vẽ một chính sách tối ưu: ở vốn $50$, người đánh bạc cược hết $50$; ở vốn $51$, chỉ cược $1$.

- (a) Tính $Q_{v_*}(50,a)$ với $a=50$, $25$, $1$, $49$. Biết rằng trong các mức cược $1\le a\le49$, $Q_{v_*}(50,\cdot)$ đạt cực đại tại $a=1$ và $a=49$. Giải thích vì sao ở vốn $50$ người đánh bạc cược hết trong một lần tung.
- (b) Tính $Q_{v_*}(51,1)$ và $Q_{v_*}(51,49)$ rồi so với $v_*(51)$. Giải thích vì sao cược $1$ ở vốn $51$ là một lựa chọn tốt, và vì sao chính sách tối ưu không duy nhất.
- (c) Chứng tỏ cược $a=0$ đạt cực đại của $Q_{v_*}(s,\cdot)$ ở mọi vốn $s$, nhưng chính sách luôn cược $0$ không tối ưu. Chỉ ra giả thiết của Định lý 03.17 không thỏa ở đây.
:::

::: hint Gợi ý Bài tập 04.14
Với $p_h<0{,}5$, mỗi lần cược $a$ làm kỳ vọng của vốn giảm $(1-2p_h)a=0{,}2a$. Ở câu (c), tính lợi tức của chính sách luôn cược $0$, và nhớ rằng Định lý 03.17 cần $0\le\gamma<1$.
:::

::: solution Lời giải Bài tập 04.14
**Câu (a).** Với $Q_{v_*}(50,a)=0{,}4\,v_*(50+a)+0{,}6\,v_*(50-a)$:
$$
\begin{aligned}
Q_{v_*}(50,50)&=0{,}4\cdot1+0{,}6\cdot0=0{,}4,\\
Q_{v_*}(50,25)&=0{,}4\cdot0{,}64+0{,}6\cdot0{,}16=0{,}256+0{,}096=0{,}352,\\
Q_{v_*}(50,1)&=0{,}4\cdot0{,}403098+0{,}6\cdot0{,}376222\approx0{,}161239+0{,}225733\approx0{,}38697,\\
Q_{v_*}(50,49)&=0{,}4\cdot0{,}964333+0{,}6\cdot0{,}002066\approx0{,}385733+0{,}001240\approx0{,}38697 .
\end{aligned}
$$
Cực đại trên $1\le a\le49$ là khoảng $0{,}38697<0{,}4$, nên trong các mức cược dương, cược $50$ là hành động duy nhất đạt cực đại, và $Q_{v_*}(50,50)=v_*(50)$.

Đồng xu bất lợi cho người đánh bạc: mỗi lần cược $a$, vốn kỳ vọng giảm $0{,}2a$. Ở vốn $50$, cược hết tới đích sau một lần tung với xác suất $0{,}4$. Mọi cược $a<50$ cần ít nhất hai lần tung để tới $100$, và các số vừa tính cùng dữ kiện của đề, cực đại trên $1\le a\le49$ đạt tại $a=1$ và $a=49$, cho mọi cược $1\le a\le49$ xác suất thắng không quá $0{,}38697<0{,}4$.

**Câu (b).** Với $Q_{v_*}(51,a)=0{,}4\,v_*(51+a)+0{,}6\,v_*(51-a)$:
$$
\begin{aligned}
Q_{v_*}(51,1)&=0{,}4\cdot0{,}407746+0{,}6\cdot0{,}4\approx0{,}163098+0{,}24=0{,}403098,\\
Q_{v_*}(51,49)&=0{,}4\cdot1+0{,}6\cdot0{,}005164\approx0{,}4+0{,}003098=0{,}403098 .
\end{aligned}
$$
Cả hai bằng $v_*(51)$, nên cả hai mức cược đạt cực đại ở vốn $51$.

Cược $1$ giữ mốc $50$: thua thì vốn về đúng $50$, nơi còn nguyên xác suất thắng $0{,}4$ bằng một lần cược hết; thắng thì vốn lên $52$. Phần vốn vượt mốc, $1$, được dùng để thử tiến lên mà không mất cơ hội ở mốc đó. Cược $49$ cho cùng xác suất thắng theo đường khác: thắng ngay với xác suất $0{,}4$, hoặc về vốn $2$. Vậy chính sách táo bạo là một chính sách tối ưu nhưng không phải chính sách tối ưu duy nhất. Ở vốn $51$, với chính sách táo bạo từ lần tung thứ hai, số lần tung trung bình là khoảng $2{,}40$ khi cược $1$ và khoảng $2{,}00$ khi cược $49$, và hai cược cho cùng xác suất thắng.

Một chính sách chỉ dùng cược dương kết thúc với xác suất $1$ từ mọi vốn: mỗi lần mặt ngửa tăng vốn ít nhất $1$, nên trong mỗi khối $99$ lần tung, $99$ lần mặt ngửa liên tiếp kết thúc ván, với xác suất ít nhất $0{,}4^{99}>0$. Khi đó $v_\pi$ là nghiệm duy nhất của $V=T_\pi V$ (Sutton và Barto, 2018, §4.1, trang 74). Nếu ở mỗi vốn $\pi$ chọn một cược dương đạt cực đại của $Q_{v_*}(s,\cdot)$, thì $T_\pi v_*=v_*$, nên $v_\pi=v_*$ và $\pi$ tối ưu. Ở vốn $51$ có hai lựa chọn như vậy, nên chính sách tối ưu không duy nhất; Hình 4.3 là một lựa chọn trong họ đó.

**Câu (c).** Với $a=0$, vốn không đổi ở cả hai mặt, nên $Q_{v_*}(s,0)=0{,}4\,v_*(s)+0{,}6\,v_*(s)=v_*(s)=\max_aQ_{v_*}(s,a)$ ở mọi vốn $s$. Chính sách luôn cược $0$ tham lam theo $v_*$. Dưới chính sách đó vốn không bao giờ đổi, ván không kết thúc, mọi phần thưởng bằng $0$, nên giá trị của nó bằng $0$ ở mọi vốn, nhỏ hơn $v_*(s)>0$.

Định lý 03.17 kết luận mọi chính sách tham lam theo một nghiệm của phương trình Bellman tối ưu là tối ưu, với giả thiết $0\le\gamma<1$. Ở đây $\gamma=1$, và $v_*$ không còn là nghiệm duy nhất của $V=T_\pi V$ cho chính sách luôn cược $0$: mọi bảng đều thỏa phương trình đó. Phép trích chính sách từ $v_*$ phải bỏ cược $0$, hoặc chỉ chọn trong các chính sách kết thúc với xác suất $1$.

**Kiểm tra lại.** Tính hai giá trị của bảng bằng cách khác, theo chính sách cược $\min(s,100-s)$. Từ $25$: cược $25$, thắng lên $50$, rồi cược $50$; cần hai lần mặt ngửa liên tiếp, xác suất $0{,}4^2=0{,}16=v_*(25)$. Từ $75$: cược $25$; thắng thì tới $100$, thua thì về $50$; xác suất $0{,}4+0{,}6\cdot0{,}4=0{,}64=v_*(75)$. Hai lỗi thường gặp:

- đọc Hình 4.3 thành "ở vốn $51$ phải cược $1$": câu (b) cho thấy cược $49$ cũng tối ưu;
- coi cược $0$ là một hành động tối ưu vì nó đạt cực đại: chính sách luôn cược $0$ có giá trị $0$, không phải $v_*$.
:::

### Bài tập 04.15. Lặp giá trị cho bài toán người đánh bạc [Lập trình]

**Mức độ:** vận dụng; mục tiêu học tập 5 và 6; mạch 5.

**Nguồn:** Sutton và Barto (2018), Bài tập 4.9, §4.4, trang 84; dữ kiện của Ví dụ 4.3 và Hình 4.3, trang 84; câu (d) do học phần thêm.

::: exercise Bài tập 04.15 (Lặp giá trị cho bài toán người đánh bạc)
Người đánh bạc có vốn $s\in\{1,\dots,99\}$ và cược một số nguyên $a\in\{0,1,\dots,\min(s,100-s)\}$. Mặt ngửa ra với xác suất $p_h$, vốn thành $s+a$; mặt sấp ra với xác suất $1-p_h$, vốn thành $s-a$. Ván kết thúc khi vốn đạt $100$ hoặc về $0$; phần thưởng bằng $1$ ở chuyển đưa vốn tới $100$, bằng $0$ ở mọi chuyển khác; $\gamma=1$. Khi lập trình, có thể thêm hai trạng thái giả cho vốn $0$ và vốn $100$, với giá trị $0$ và $1$; khi đó $Q_V(s,a)=p_h\,V(s+a)+(1-p_h)\,V(s-a)$.

- (a) Cài đặt lặp giá trị (Thuật toán 04.22) cho bài toán này. Nêu ngưỡng dừng và quy tắc trích chính sách, kể cả quy tắc phá hòa.
- (b) Giải bài toán với $p_h=0{,}25$ và $p_h=0{,}55$. Như Hình 4.3 của sách, vẽ hai đồ thị cho mỗi $p_h$, với vốn $s$ trên trục hoành: giá trị $V(s)$ trên trục tung ở đồ thị thứ nhất, và mức cược $\pi_V(s)$ của chính sách cuối cùng trên trục tung ở đồ thị thứ hai.
- (c) Kết quả có ổn định khi ngưỡng $\eta\to0$ không? Xét riêng bảng giá trị và chính sách trích ra.
- (d) Với $\eta=10^{-10}$ và $\tau=10^{-9}$, so chi phí của ba cách giải ở $p_h=0{,}25$ và $p_h=0{,}55$:
  - lặp giá trị đồng bộ của câu (a);
  - lặp giá trị tại chỗ: mỗi lượt cập nhật lần lượt vốn $1,2,\dots,99$ ngay vào bảng $V$, tức lịch vòng của quy hoạch động bất đồng bộ (Thuật toán 04.26), và dừng khi thay đổi lớn nhất trong lượt không quá $\eta$;
  - `LẶP-CHÍNH-SÁCH` từ chính sách cược $1$ ở mọi vốn: bước đánh giá lặp $V\leftarrow T_\pi V$ đồng bộ từ bảng của vòng trước tới khi phần dư không quá $\eta$; bước cải thiện giữ cược cũ khi nó kém cực đại không quá $\tau$.

  Đếm số lượt quét, số vòng của lặp chính sách và số giá trị nhìn trước $Q_V(s,a)$ với $a\ge1$ đã tính.
:::

::: hint Gợi ý Bài tập 04.15
Giữ $V(0)=0$ và $V(100)=1$ cố định trong mọi lượt quét. Khi trích chính sách, chỉ xét cược $a\ge1$ (Bài tập 04.14(c)). So chính sách trích ra ở nhiều ngưỡng $\eta$, với và không với một dung sai khi so các giá trị nhìn trước. Ở câu (d), một lượt đánh giá của lặp chính sách chỉ tính một giá trị nhìn trước ở mỗi vốn.
:::

::: solution Lời giải Bài tập 04.15
**Câu (a).** Mảng $V$ có $101$ phần tử $V(0),\dots,V(100)$, với $V(0)=0$ và $V(100)=1$ giữ cố định, và $V_0(s)=0$ ở $s=1,\dots,99$. Mỗi lượt quét đồng bộ, như Thuật toán 04.22:

1. **Nhìn trước:** $Q_V(s,a)=p_h\,V(s+a)+(1-p_h)\,V(s-a)$ với $s=1,\dots,99$ và $0\le a\le\min(s,100-s)$, từ cùng bảng $V$.
2. **Cực đại:** $W(s)=\max_aQ_V(s,a)$; vì $Q_V(s,0)=V(s)$, đây là $\max\{V(s),\max_{a\ge1}Q_V(s,a)\}$.
3. **Trích chính sách:** $\pi_V(s)$ là cược dương nhỏ nhất thỏa $Q_V(s,a)\ge\max_{a'\ge1}Q_V(s,a')-\tau$, với dung sai $\tau=10^{-9}$.
4. **Kiểm dừng:** $\Delta=\max_s\lvert W(s)-V(s)\rvert$; nếu $\Delta\le\eta$, trả $V$ và $\pi_V$ cùng tính từ $V$; nếu không, $V\leftarrow W$.

Cược $0$ bị loại khỏi phép trích chính sách vì chính sách luôn cược $0$ không kết thúc (Bài tập 04.14(c)). Dung sai $\tau$ và thứ tự "cược nhỏ nhất trước" là quy tắc phá hòa; câu (c) cho thấy vì sao cần $\tau$. Một cài đặt ngắn:

```python fold
import numpy as np


def gambler_value_iteration(p_h, eta, K=100_000, tau=1e-9):
    """LẶP-GIÁ-TRỊ cho người đánh bạc: trả (V, pi, k)."""
    V = np.zeros(101)
    V[100] = 1.0                            # V(0) = 0, V(100) = 1 cố định
    for k in range(K + 1):
        W, pi = V.copy(), np.zeros(101, dtype=int)
        for s in range(1, 100):
            a = np.arange(1, min(s, 100 - s) + 1)  # các cược dương
            q = p_h * V[s + a] + (1 - p_h) * V[s - a]
            W[s] = max(q.max(), V[s])      # cược 0: Q_V(s, 0) = V(s)
            pi[s] = a[np.argmax(q >= q.max() - tau)]  # cược nhỏ nhất
        if np.abs(W - V).max() <= eta:
            return V, pi, k
        V = W
    return V, pi, K
```

**Câu (b).** Với $\eta=10^{-10}$, hàm trả $k=30$ khi $p_h=0{,}25$ và $k=3\,501$ khi $p_h=0{,}55$, tức $31$ và $3\,502$ lượt quét, kể cả lượt kiểm dừng. Giá trị tại một số mức vốn, làm tròn tới sáu chữ số:

| $s$ | $V(s)$, $p_h=0{,}25$ | $V(s)$, $p_h=0{,}55$ |
|---:|---:|---:|
| $1$ | $0{,}000073$ | $0{,}181818$ |
| $2$ | $0{,}000291$ | $0{,}330579$ |
| $10$ | $0{,}007085$ | $0{,}865569$ |
| $25$ | $0{,}0625$ | $0{,}993374$ |
| $49$ | $0{,}195991$ | $0{,}999946$ |
| $50$ | $0{,}25$ | $0{,}999956$ |
| $51$ | $0{,}250219$ | $0{,}999964$ |
| $75$ | $0{,}4375$ | $1{,}000000$ |
| $99$ | $0{,}837972$ | $1{,}000000$ |

*Với $p_h=0{,}25$.* Ở các mốc, $v_*(25)=p_h^2$, $v_*(50)=p_h$, $v_*(75)=p_h+(1-p_h)p_h$, như cược hết hay cược tới đích ở Bài tập 04.14. Đồ thị giá trị tăng dần theo vốn, dốc ngay trước các mốc $25$, $50$, $75$ và gần như phẳng ngay sau mỗi mốc ($v_*(49)\approx0{,}196$, $v_*(50)=0{,}25$, $v_*(51)\approx0{,}250$). Chính sách cược $\min(s,100-s)$ thỏa phương trình Bellman tối ưu ở mọi vốn. Đồ thị mức cược có hình răng cưa như Hình 4.3. Chính sách trích ra, theo từng đoạn vốn:

| đoạn vốn | cược $\pi_V(s)$ | cược ở hai đầu đoạn |
|---|---|---|
| $1\le s\le12$ | $s$ | $1$; $12$ |
| $13\le s\le24$ | $25-s$ | $12$; $1$ |
| $s=25$ | $25$ | |
| $26\le s\le37$ | $s-25$ | $1$; $12$ |
| $38\le s\le49$ | $50-s$ | $12$; $1$ |
| $s=50$ | $50$ | |
| $51\le s\le62$ | $s-50$ | $1$; $12$ |
| $63\le s\le74$ | $75-s$ | $12$; $1$ |
| $s=75$ | $25$ | |
| $76\le s\le87$ | $s-75$ | $1$; $12$ |
| $88\le s\le99$ | $100-s$ | $12$; $1$ |

Chính sách này và chính sách táo bạo khác nhau ở $72$ mức vốn có hòa, và cả hai đều tối ưu.

*Với $p_h=0{,}55$.* Bảng giá trị khớp với
$$
v_*(s)=\frac{1-(9/11)^s}{1-(9/11)^{100}},\qquad\frac9{11}=\frac{1-p_h}{p_h},
$$
một đường lõm tăng nhanh rồi tiến sát $1$. Đồ thị mức cược là đường nằm ngang: chính sách trích ra cược $1$ ở mọi vốn. Với $p_h>0{,}5$, mỗi lần cược $a$ làm vốn kỳ vọng tăng $(2p_h-1)a=0{,}1a$; trên nghiệm đúng, cược $1$ là cược dương duy nhất đạt cực đại ở mọi vốn.

**Câu (c).** Chạy lại với $\eta=10^{-4},10^{-6},\dots,10^{-12}$ và so với nghiệm đúng tính bằng số hữu tỉ:

| $\eta$ | $10^{-4}$ | $10^{-6}$ | $10^{-8}$ | $10^{-10}$ | $10^{-12}$ |
|---|---:|---:|---:|---:|---:|
| $k$, $p_h=0{,}25$ | $13$ | $18$ | $22$ | $30$ | $34$ |
| sai số, $p_h=0{,}25$ | $7{,}4\cdot10^{-5}$ | $6{,}7\cdot10^{-7}$ | $2{,}2\cdot10^{-8}$ | $1{,}5\cdot10^{-10}$ | $1{,}7\cdot10^{-12}$ |
| $k$, $p_h=0{,}55$ | $832$ | $1\,794$ | $2\,659$ | $3\,501$ | $4\,337$ |
| sai số, $p_h=0{,}55$ | $2{,}2\cdot10^{-2}$ | $1{,}9\cdot10^{-4}$ | $1{,}8\cdot10^{-6}$ | $1{,}8\cdot10^{-8}$ | $1{,}8\cdot10^{-10}$ |

- **Bảng giá trị ổn định.** Sai số giảm cùng $\eta$ với cả hai $p_h$. Vì $\gamma=1$, Hệ quả 04.23(c) không cho chặn $\Delta/(1-\gamma)$: với $p_h=0{,}55$, sai số lớn hơn ngưỡng khoảng $200$ lần, và với $\eta=10^{-4}$, $V(1)\approx0{,}1765$ thay cho $0{,}1818$.
- **Chính sách với $p_h=0{,}55$ ổn định.** Ở mọi ngưỡng, chính sách trích ra cược $1$ ở mọi vốn, và trên nghiệm đúng, cược $1$ là cược dương duy nhất đạt cực đại ở mọi vốn.
- **Chính sách với $p_h=0{,}25$ ổn định khi có dung sai.** Trên nghiệm đúng, tập các cược dương đạt cực đại có ít nhất hai phần tử ở $72$ trên $99$ mức vốn; chỉ các vốn $1$ đến $12$, $25$, $50$, $75$ và $88$ đến $99$ có một cược tối ưu duy nhất. Với $p_h=0{,}4$ của Hình 4.3, tập các vốn có hòa trùng tập này. Không có dung sai ($\tau=0$), phép $\operatorname{arg\,max}$ chọn trong tập hòa cược có giá trị nhìn trước lớn nhất sau khi cộng sai số lặp và sai số làm tròn, và cược đó đổi theo $\eta$: chính sách giữ nguyên khi $\eta$ đi từ $10^{-4}$ tới $10^{-8}$, rồi khác chính sách của ngưỡng liền trước ở $3$ mức vốn khi $\eta=10^{-10}$ và ở $10$ mức vốn khi $\eta=10^{-12}$. Với $\tau=10^{-9}$, chính sách trích ra giống nhau ở mọi ngưỡng đã thử.

Mọi cược được chọn, với hay không với dung sai, đều thuộc tập cược tối ưu chính xác, và chỉ dùng cược dương; theo lập luận của Bài tập 04.14(b), với $p_h^{99}$ thay cho $0{,}4^{99}$, mọi chính sách trích ra đều tối ưu. Khi $\eta\to0$, chỉ phần tử được chọn trong tập hòa thay đổi. Dung sai phải nhỏ hơn khoảng cách giữa các giá trị nhìn trước thật sự khác nhau: với $p_h=0{,}55$, ở $11$ mức vốn gần $99$, cược $1$ hơn mọi cược khác chưa tới $10^{-9}$, nên tập trong dung sai có cả cược không tối ưu, và chỉ thứ tự "cược nhỏ nhất trước" giữ được cược $1$.

**Câu (d).** Mỗi lượt quét của lặp giá trị, đồng bộ hay tại chỗ, tính $\sum_{s=1}^{99}\min(s,100-s)=2\,500$ giá trị nhìn trước với cược dương. Mỗi lượt đánh giá của lặp chính sách tính $99$ giá trị, một cho cược $\pi(s)$ ở mỗi vốn; mỗi bước cải thiện tính $2\,500$ giá trị. Lặp giá trị tại chỗ là hàm của câu (a) với $W(s)$ ghi ngay vào $V(s)$ và $\Delta$ là thay đổi lớn nhất trong lượt. Một cài đặt lặp chính sách:

```python fold
import numpy as np


def gambler_policy_iteration(p_h, eta, I_max=100, tau=1e-9):
    """LẶP-CHÍNH-SÁCH, đánh giá bằng lượt quét: trả (V, pi, i, số lượt)."""
    S = np.arange(1, 100)
    V, pi = np.zeros(101), np.zeros(101, dtype=int)
    V[100], pi[S] = 1.0, 1                      # bắt đầu từ cược 1
    sweeps = 0
    for i in range(1, I_max + 1):
        while True:                             # đánh giá: V <- T_pi V
            W = V.copy()
            W[S] = p_h * V[S + pi[S]] + (1 - p_h) * V[S - pi[S]]
            sweeps += 1
            done = np.abs(W - V).max() <= eta
            V = W
            if done:
                break
        new = pi.copy()
        for s in S:                             # cải thiện, giữ cược cũ
            a = np.arange(1, min(s, 100 - s) + 1)
            q = p_h * V[s + a] + (1 - p_h) * V[s - a]
            if q[pi[s] - 1] < q.max() - tau:
                new[s] = a[np.argmax(q >= q.max() - tau)]
        if (new == pi).all():
            return V, pi, i, sweeps
        pi = new
    return V, pi, I_max, sweeps
```

Kết quả, đếm cả lượt kiểm dừng:

| cách giải | $p_h=0{,}25$ | $p_h=0{,}55$ |
|---|---:|---:|
| lặp giá trị đồng bộ: số lượt | $31$ | $3\,502$ |
| lặp giá trị đồng bộ: giá trị nhìn trước | $77\,500$ | $8\,755\,000$ |
| lặp giá trị tại chỗ: số lượt | $16$ | $1\,838$ |
| lặp giá trị tại chỗ: giá trị nhìn trước | $40\,000$ | $4\,595\,000$ |
| lặp chính sách: số vòng | $6$ | $1$ |
| lặp chính sách: số lượt đánh giá | $328$ | $4\,259$ |
| lặp chính sách: giá trị nhìn trước | $47\,472$ | $424\,141$ |

- Với $p_h=0{,}25$, lặp chính sách cần $328$ lượt đánh giá, gấp khoảng $10$ lần số lượt của lặp giá trị đồng bộ, nhưng mỗi lượt chỉ tính $99$ giá trị thay cho $2\,500$: tổng $328\cdot99+6\cdot2\,500=47\,472$ giá trị, ít hơn $77\,500$.
- Với $p_h=0{,}55$, chính sách cược $1$ ban đầu đã tối ưu, nên lặp chính sách dừng sau một vòng. Bước đánh giá cần $4\,259$ lượt, nhiều hơn $3\,502$ lượt của lặp giá trị đồng bộ; tổng $4\,259\cdot99+2\,500=424\,141$ giá trị, khoảng $\tfrac1{20}$ của $8\,755\,000$.
- Cập nhật tại chỗ theo vốn tăng dần giảm số lượt của lặp giá trị gần một nửa ở cả hai $p_h$: $16$ so với $31$, $1\,838$ so với $3\,502$.

Về điều kiện hội tụ, các bảo đảm của ghi chú đều cần $0\le\gamma<1$: Hệ quả 04.5 cho bước đánh giá, Hệ quả 04.23 cho lặp giá trị đồng bộ, Định lý 04.27 cho lịch vòng. Với $\gamma=1$, các số trên là kết quả chạy. Với $p_h=0{,}55$, sai số của bảng trả về là khoảng $9\cdot10^{-9}$, lớn hơn $\tfrac\tau2$, nên điều kiện $\tau>2\delta$ của Bài tập 04.11(d) không được bảo đảm. So với nghiệm đúng tính bằng số hữu tỉ, chính sách lặp chính sách trả về thuộc tập cược tối ưu chính xác ở mọi vốn, với cả hai $p_h$; với $p_h=0{,}25$, nó khác chính sách của câu (b) ở $34$ mức vốn có hòa.

**Kiểm tra lại.** Với $p_h=0{,}55$, công thức đóng thỏa $v(s)=0{,}55\,v(s+1)+0{,}45\,v(s-1)$, vì $x=\tfrac9{11}$ là nghiệm của $0{,}55x^2-x+0{,}45=0$: $0{,}55\cdot\tfrac{81}{121}-\tfrac9{11}+0{,}45=\tfrac{44{,}55-99+54{,}45}{121}=0$; hai đầu cho $v(0)=0$, $v(100)=1$. Hai lỗi thường gặp:

- để cược $0$ trong phép trích chính sách: vì $Q_V(s,0)=V(s)$ và ở điểm bất động $V(s)$ bằng cực đại, phép $\operatorname{arg\,max}$ có thể trả $a=0$, cho một chính sách không kết thúc;
- dừng ở $\eta=10^{-4}$ rồi dùng chặn $\Delta/(1-\gamma)$ như khi $\gamma<1$: với $\gamma=1$ chặn không xác định, và sai số thật với $p_h=0{,}55$ là $0{,}022$.
:::

## Tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press:
  - §4.1, trang 74, đẳng thức (4.3)–(4.5): sự tồn tại và tính duy nhất của $v_\pi$ khi lượt chắc chắn kết thúc, ở mục "Hướng dẫn và ký hiệu" (Bài tập 04.8, 04.10, 04.14);
  - Bài tập 4.1–4.3, §4.1, trang 76, với Ví dụ 4.1, trang 76, và Hình 4.1, trang 77 (Bài tập 04.7, 04.10, 04.8);
  - Bài tập 4.4–4.6, §4.3, trang 82, với giả mã lặp chính sách, trang 80 (Bài tập 04.11, 04.12, 04.13);
  - Bài tập 4.8–4.10, §4.4, trang 84, với Ví dụ 4.3 và Hình 4.3, trang 84, và đẳng thức (4.10), trang 83 (Bài tập 04.14, 04.15, 04.9);
  - §5.4, trang 101–103: chính sách $\varepsilon$-tham lam là tốt nhất trong lớp $\varepsilon$-mềm khi lặp chính sách dừng (Bài tập 04.13).
- Klein, D. và Abbeel, P. (bài giảng trực tuyến), *CS188: Introduction to Artificial Intelligence*, University of California, Berkeley, bài giảng về quá trình quyết định Markov: xe đua của Ví dụ 04.1 trong ghi chú.
- Notebook thực hành Bài 04, `thuc-hanh-cartpole-quy-hoach-dong.ipynb`: dung sai $10^{-9}$ khi so các giá trị nhìn trước (Bài tập 04.11).
