# Bài tập Bài 01 — Giới thiệu Học tăng cường

Bảy bài, Bài tập 01.13–01.19, được đánh số tiếp theo mười hai bài tập của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-01/lecture-note.md&deck=lecture-01-gioi-thieu-hoc-tang-cuong.html) (Bài tập 01.1–01.12) và không lặp đề bài nào của ghi chú. Mọi bài lấy từ bài tập chương 1 và chương 2 của Sutton và Barto (2018); mỗi bài ghi số bài, mục và trang của sách, và dữ kiện được chép lại trong khối đề. Các bài chia theo ba mức: nhận biết (01.13); tính toán hoặc chứng minh (01.14); vận dụng vào bài toán Học tăng cường (reinforcement learning) (01.15–01.19). Mỗi bài được xếp vào mạch của bộ trang chiếu cung cấp kiến thức cuối cùng bài đó cần; bài của ghi chú đứng sau chữ "ghi chú". Bài tập 01.16 và 01.18 trùng trang đề trong bộ trang chiếu; trang chiếu không có lời giải của hai bài này.

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 1. Mở đầu | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/1/1) | — |
| 2. Tác tử, môi trường và tín hiệu học | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/2/1) | ghi chú: 01.1, 01.2 |
| 3. Phần thưởng và lợi tức | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/3/1) | ghi chú: 01.3, 01.4, 01.11 |
| 4. Chính sách, hàm giá trị và mô hình | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/4/1) | ghi chú: 01.5, 01.6, 01.7, 01.10 |
| 5. Học giá trị thế cờ bằng sai phân thời gian | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/5/1) | 01.16; ghi chú: 01.8 |
| 6. Thăm dò bằng nước ε-tham lam | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/6/1) | 01.13, 01.14, 01.15, 01.17, 01.18, 01.19; ghi chú: 01.9, 01.12 |
| 7. Tổng kết | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/7/1) | — |

## Hướng dẫn và ký hiệu

Ký hiệu, quy ước và số hiệu theo ghi chú bài giảng Bài 01. Số thập phân viết bằng dấu phẩy, chẳng hạn $0{,}5$.

**Bàn cờ và các thế cờ dùng chung.**

- Bàn $3\times3$, ô đánh số 1 đến 9 theo hàng, từ trái sang phải và từ trên xuống dưới; nước $a$ là nước đánh ô $a$.
- Tám đường thẳng hàng: ba hàng 1–2–3, 4–5–6, 7–8–9; ba cột 1–4–7, 2–5–8, 3–6–9; hai đường chéo 1–5–9, 3–5–7.
- Thế cờ $p$: X ở ô 3, 5; O ở ô 2, 7, 8; các ô 1, 4, 6, 9 trống; đến phiên X.
- Thế cờ $q$: X ở ô 3, 4, 5; O ở ô 1, 2, 7, 8; các ô 6, 9 trống; đến phiên X. Từ $p$, ván tới $q$ sau X 4, O 1.
- Thế cờ sau nước đi (afterstate) $\tilde s$ là thế cờ ngay sau nước của X, đến phiên O; $\tilde s_a$ là thế cờ ngay sau khi X đánh ô $a$ từ $p$.

**Bài toán Tic-tac-toe (Định nghĩa 01.11).** Tác tử là người chơi X; môi trường gồm bàn cờ, luật chơi và người chơi O. O chọn nước theo một quy tắc ngẫu nhiên cố định $\sigma(\cdot\mid\tilde s)$ trên các ô trống của $\tilde s$; khi đề không nói khác, $\sigma$ chọn đều. Phần thưởng của X ở chuyển cuối của ván là $1$ khi X thắng, $0$ khi hòa và $0$ khi thua; mọi chuyển khác có phần thưởng $0$, và lợi tức không chiết khấu. Do đó lợi tức của X bằng $1$ nếu X thắng và $0$ nếu không, và kỳ vọng của lợi tức là xác suất X thắng.

Với O chọn đều, xác suất X thắng sau nước 1, 4, 6, 9 ở $p$, khi từ đó X chơi tốt nhất, lần lượt là $\tfrac23$, $\tfrac13$, $\tfrac23$, $1$ (Ví dụ 01.7).

**Bảng $V$ và phép cập nhật (Thuật toán 01.20; Hình 1.1 của Sutton và Barto 2018).**

- $V(\tilde s)\in[0,1]$ ước lượng xác suất X thắng từ thế cờ sau nước đi $\tilde s$. Khởi tạo: $V(\tilde s)=1$ nếu X có ba quân thẳng hàng trong $\tilde s$; $V(\tilde s)=0$ nếu bàn đầy mà X không có ba quân thẳng hàng; $V(\tilde s)=0{,}5$ ở mọi thế cờ khác.
- Ở mỗi nước, X so các $V(\tilde s_a)$ của các nước hợp lệ; quy tắc phá hòa (tie-breaking rule) chọn ô có số nhỏ nhất.
- Sau mỗi nước của X tạo ra thế cờ sau nước đi mới $\tilde s'$, thế cờ sau nước đi ngay trước đó $\tilde s$ của cùng ván được cập nhật

  $$
  V(\tilde s)\leftarrow V(\tilde s)+\alpha\big[V(\tilde s')-V(\tilde s)\big],
  $$

  trong đó $\alpha\in(0,1]$ là bước học (step size).
- Khi O kết thúc ván (O thắng hoặc bàn đầy), thế cờ sau nước cuối của X được cập nhật về mục tiêu $0$. Thế cờ kết thúc không được cập nhật.
- Với $\alpha=0{,}5$, hai ván đầu từ $p$ (X 1, O 9; rồi X 4, O 1, X 6) cho bảng $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$, $V(\tilde s_6)=V(\tilde s_9)=0{,}5$ (Ví dụ 01.10, 01.11).

**Khai thác, thăm dò và nước ε-tham lam (Định nghĩa 01.21, Thuật toán 01.23).**

- Nước $a$ ở thế cờ $s$ là nước tham lam (greedy move) theo $V$ nếu $V(\tilde s_a)=\max_{b}V(\tilde s_b)$; khai thác (exploitation) là chọn một nước tham lam. Nước có $V$ nhỏ hơn giá trị lớn nhất là nước thăm dò (exploratory move); thăm dò (exploration) là chọn một nước như vậy.
- Nước ε-tham lam ($\varepsilon$-greedy): với xác suất $1-\varepsilon$, X chọn nước tham lam; với xác suất $\varepsilon$, X chọn đều trên mọi nước hợp lệ, kể cả nước tham lam. Khi nhánh ngẫu nhiên rơi vào một nước tham lam, nước đó không phải nước thăm dò.
- Nước thăm dò không tạo cập nhật cho thế cờ trước nó: cặp (thế cờ trước, thế cờ thăm dò) bị bỏ qua. Thế cờ thăm dò vẫn được cập nhật ở nước không thăm dò kế tiếp của X, hoặc về $0$ khi O kết thúc ván.
- Kết quả hội tụ (Sutton và Barto 2018, §1.5, tr. 10 và Bài tập 1.4). Giả sử đối thủ cố định, $\varepsilon>0$ được giữ nguyên, bước học của mỗi thế cờ giảm dần thích hợp theo số lần thế cờ đó được cập nhật, và nước thăm dò không tạo cập nhật. Khi đó $V$ hội tụ tới xác suất thắng từ mỗi thế cờ khi X chơi tốt nhất, và các nước tham lam là nước tối ưu trước đối thủ đó. Nếu bước học không giảm hết về $0$, người chơi vẫn chơi tốt trước một đối thủ đổi cách chơi chậm.

**Bài toán chọn lặp lại một bước** (multi-armed bandit, Định nghĩa 01.26). Mỗi lượt chỉ gồm một hành động, chọn trong một tập hữu hạn cố định; phần thưởng của mỗi hành động có một phân phối cố định chưa biết, độc lập giữa các lượt. Với hành động $a$ đã được chọn $N(a)\ge1$ lần, ước lượng của $a$ là trung bình mẫu $\bar r(a)$ của các phần thưởng đã nhận khi chọn $a$. Hành động tham lam (greedy action), khai thác và thăm dò được định nghĩa như trên với $\bar r$ thay cho $V$; chính sách ε-tham lam chọn hành động như nước ε-tham lam.

Lần chọn thứ $n$ có hành động $a_n$ và phần thưởng $r_n$; sách viết $A_t$, $R_t$ và $Q_t(a)$. Bài tập 01.14 cho mọi hành động chưa được chọn ước lượng ban đầu $0$, khác quy ước của Định nghĩa 01.26.

## Mức nhận biết

### Bài tập 01.13. Xác suất chọn hành động tham lam

**Mức độ:** nhận biết; mục tiêu học tập 6; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 2.1, §2.2, trang 28.

::: exercise Bài tập 01.13 (Xác suất chọn hành động tham lam)
Trong cách chọn hành động ε-tham lam, với xác suất $1-\varepsilon$ tác tử chọn hành động tham lam theo các ước lượng; với xác suất $\varepsilon$, tác tử chọn đều trên mọi hành động, kể cả hành động tham lam, không phụ thuộc các ước lượng. Có hai hành động, $\varepsilon=0{,}5$, và hành động tham lam là duy nhất. Tính xác suất hành động tham lam được chọn.
:::

::: hint Gợi ý Bài tập 01.13
Hành động tham lam được chọn theo hai cách loại trừ nhau: ở nhánh tham lam, hoặc ở nhánh ngẫu nhiên khi phép chọn đều rơi vào chính nó.
:::

::: solution Lời giải Bài tập 01.13
Gọi $g$ là hành động tham lam, $k$ là số hành động và $P_g$ là xác suất $g$ được chọn. Nhánh tham lam có xác suất $1-\varepsilon$ và luôn chọn $g$. Nhánh ngẫu nhiên có xác suất $\varepsilon$ và chọn $g$ với xác suất $\frac1k$. Hai nhánh loại trừ nhau, nên

$$
P_g=(1-\varepsilon)+\frac{\varepsilon}{k}.
$$

Với $k=2$ và $\varepsilon=0{,}5$:

$$
\begin{aligned}
P_g&=(1-0{,}5)+\frac{0{,}5}{2}\\
&=0{,}5+0{,}25\\
&=0{,}75 .
\end{aligned}
$$

**Kiểm tra lại.** Hành động còn lại chỉ được chọn ở nhánh ngẫu nhiên, với xác suất $\varepsilon\cdot\frac12=0{,}25$, và $0{,}75+0{,}25=1$. Trả lời $0{,}5=1-\varepsilon$ là quên rằng nhánh ngẫu nhiên cũng có thể chọn $g$; trả lời $0{,}5+0{,}5=1$ là coi nhánh ngẫu nhiên luôn chọn $g$.
:::

## Mức tính toán hoặc chứng minh

### Bài tập 01.14. Nhận ra nhánh ngẫu nhiên trong một dãy lựa chọn

**Mức độ:** tính toán; mục tiêu học tập 6; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 2.2, §2.3, trang 30.

::: exercise Bài tập 01.14 (Nhận ra nhánh ngẫu nhiên trong một dãy lựa chọn)
Xét bài toán chọn lặp lại một bước với bốn hành động $1$, $2$, $3$, $4$. Tác tử chọn ε-tham lam: với xác suất $1-\varepsilon$, nó chọn một hành động có ước lượng lớn nhất (khi nhiều hành động cùng đạt giá trị lớn nhất, chọn một hành động bất kỳ trong số đó); với xác suất $\varepsilon$, nó chọn đều trên cả bốn hành động. Ước lượng ban đầu của mọi hành động bằng $0$. Sau mỗi lần chọn, ước lượng của hành động vừa chọn là trung bình mẫu các phần thưởng đã nhận khi chọn hành động đó; hành động chưa được chọn giữ ước lượng $0$. Năm lần chọn đầu tiên cho dãy hành động và phần thưởng sau:

| Lần chọn $n$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---:|---:|---:|---:|---:|
| Hành động $a_n$ | $1$ | $2$ | $2$ | $2$ | $3$ |
| Phần thưởng $r_n$ | $-1$ | $1$ | $-2$ | $2$ | $0$ |

- (a) Lập bảng ước lượng của bốn hành động trước mỗi lần chọn và tập hành động tham lam tương ứng.
- (b) Xác định những lần chọn mà nhánh ngẫu nhiên chắc chắn đã xảy ra.
- (c) Xác định những lần chọn mà nhánh ngẫu nhiên có thể đã xảy ra.
:::

::: hint Gợi ý Bài tập 01.14
Trước lần chọn thứ $n$, chỉ dùng các phần thưởng $r_1,\dots,r_{n-1}$. Ở câu (c), xét xem phép chọn đều trên bốn hành động có thể cho ra đúng hành động đã thấy hay không.
:::

::: solution Lời giải Bài tập 01.14
**Câu (a).** Hành động $1$ chỉ được chọn ở lần 1, nên từ lần 2 ước lượng của nó là $-1$. Hành động $2$ được chọn ở lần 2, 3, 4, nên ước lượng của nó là:

- trước lần 3: $1$;
- trước lần 4: $\frac{1+(-2)}2=-\frac12$;
- trước lần 5: $\frac{1+(-2)+2}3=\frac13$.

Hành động $3$ và $4$ chưa được chọn trước lần 5, nên giữ ước lượng $0$.

| Lần chọn $n$ | Ước lượng của $1,2,3,4$ trước lần $n$ | Hành động tham lam | $a_n$ |
|---|---|---|---:|
| $1$ | $0;\ 0;\ 0;\ 0$ | $\{1,2,3,4\}$ | $1$ |
| $2$ | $-1;\ 0;\ 0;\ 0$ | $\{2,3,4\}$ | $2$ |
| $3$ | $-1;\ 1;\ 0;\ 0$ | $\{2\}$ | $2$ |
| $4$ | $-1;\ -\frac12;\ 0;\ 0$ | $\{3,4\}$ | $2$ |
| $5$ | $-1;\ \frac13;\ 0;\ 0$ | $\{2\}$ | $3$ |

**Câu (b).** Nhánh tham lam chỉ chọn trong tập hành động tham lam. Ở lần 4, hành động $2$ không thuộc $\{3,4\}$; ở lần 5, hành động $3$ không thuộc $\{2\}$. Vậy nhánh ngẫu nhiên chắc chắn đã xảy ra ở lần 4 và lần 5, và hai lần chọn đó là thăm dò.

**Câu (c).** Ở lần 1, 2, 3, hành động được chọn thuộc tập hành động tham lam, nên nhánh tham lam có thể đã cho ra nó. Nhánh ngẫu nhiên cho ra mỗi hành động với xác suất $\frac14>0$, nên cũng có thể đã xảy ra; nếu xảy ra, nó rơi vào một hành động tham lam, và lần chọn đó là khai thác. Cùng với câu (b), nhánh ngẫu nhiên có thể đã xảy ra ở cả năm lần chọn.

**Kiểm tra lại.** Tính ước lượng của hành động $2$ trước lần 5 bằng cách cộng dồn: trung bình mới bằng trung bình cũ cộng $\frac1N$ lần hiệu giữa phần thưởng mới và trung bình cũ, với $N=3$ lần chọn hành động $2$: $-\frac12+\frac13\big(2-(-\frac12)\big)=-\frac12+\frac56=\frac13$, khớp hàng cuối của bảng. Đề cho ước lượng ban đầu $0$, khác quy ước của Định nghĩa 01.26; bỏ qua ước lượng này làm hành động $1$ thành hành động tham lam duy nhất ở lần 2, và lần 2 bị xếp nhầm vào câu (b). Trả lời câu (c) chỉ bằng lần 4 và 5 là quên rằng nhánh ngẫu nhiên cũng có thể cho ra một hành động tham lam.
:::

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 01.15. Người chơi Tic-tac-toe tự chơi với chính nó

**Mức độ:** vận dụng; mục tiêu học tập 1 và 4; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 1.1, §1.5, trang 12.

::: exercise Bài tập 01.15 (Người chơi Tic-tac-toe tự chơi với chính nó)
Người chơi Học tăng cường giữ một bảng $V$ trên các thế cờ ngay sau nước của mình. Mỗi mục của bảng ước lượng xác suất người chơi thắng từ thế cờ đó: lúc đầu mục bằng $1$ ở thế cờ người chơi có ba quân thẳng hàng, $0$ ở thế cờ bàn đầy mà người chơi không thắng, $0{,}5$ ở mọi thế cờ khác. Phần lớn các nước, người chơi chọn nước dẫn tới thế cờ có ước lượng lớn nhất; thỉnh thoảng, nó đánh một nước thăm dò. Sau mỗi nước không thăm dò, thế cờ trước $\tilde s$ được cập nhật về thế cờ mới $\tilde s'$: $V(\tilde s)\leftarrow V(\tilde s)+\alpha[V(\tilde s')-V(\tilde s)]$, với bước học $\alpha>0$; khi đối thủ kết thúc ván, mục tiêu là $0$. Với một đối thủ cố định, nước thăm dò vẫn được đánh và bước học giảm dần thích hợp, $V$ tiến tới xác suất thắng khi người chơi chơi tốt nhất, và các nước không thăm dò khi đó là nước tối ưu trước đối thủ đó.

Thay cho đối thủ chọn đều trên các ô trống, phương pháp trên tự chơi (self-play) với chính nó: bên X và bên O mỗi bên dùng phương pháp trên với bảng $V$ riêng, và cả hai bên cùng học.

- (a) Xác định tác tử và môi trường của mỗi bên. Chỉ ra giả thiết của kết quả hội tụ không còn thỏa khi hai bên cùng học.
- (b) Xác định xem chính sách chọn nước học được khi tự chơi có thể khác chính sách học được trước đối thủ chọn đều hay không, và giải thích.
:::

::: hint Gợi ý Bài tập 01.15
Đối thủ của mỗi bên là bên kia, và bên kia chọn nước theo bảng $V$ của nó, bảng này đổi sau mỗi ván. Xét bảng của O lúc khởi tạo, ở thế cờ X ở ô 1, 3, 5; O ở ô 2, 7, 8; đến phiên O.
:::

::: solution Lời giải Bài tập 01.15
**Câu (a).** Theo Định nghĩa 01.2, tác tử chỉ quyết định hành động của chính nó. Với bên X, tác tử là X, còn môi trường gồm bàn cờ, luật chơi và bên O cùng bảng $V$ của O. Với bên O, vai đổi ngược lại. Hai bên dùng cùng một thuật toán nhưng không điều khiển nước của nhau, nên bên kia thuộc môi trường.

Kết quả hội tụ cần đối thủ cố định, tức $\sigma$ của Định nghĩa 01.11 là một quy tắc cố định. Khi bên O học, $\sigma$ là chính sách tham lam hay ε-tham lam theo bảng của O, và bảng đó đổi sau mỗi ván, nên giả thiết này không thỏa. Xác suất thắng mà $V(\tilde s)$ của X cần ước lượng là xác suất thắng trước đối thủ đang chơi, nên mục tiêu của phép cập nhật cũng đổi theo.

Chẳng hạn ở $\tilde s_1$ (X ở ô 1, 3, 5; O ở ô 2, 7, 8; các ô 4, 6, 9 trống), O đánh ô 9 thì có đường 7–8–9. Bảng của O ghi $1$ cho thế cờ đó ngay từ lúc khởi tạo, nên nước tham lam của O là ô 9. Trước O chọn đều, xác suất X thắng từ $\tilde s_1$ khi X chơi tốt nhất là $\tfrac23$; trước O học theo bảng, nó chỉ dương khi nhánh ngẫu nhiên của O tránh ô 9. Ở $\tilde s_4$ và $\tilde s_6$, ô 9 cũng còn trống ở phiên O, nên O tham lam đánh ô 9 và thắng.

Nếu từ một ván nào đó bảng của O thôi đổi, từ ván đó X gặp một đối thủ cố định và kết quả hội tụ áp dụng được cho X; điều tương tự đúng khi đổi vai hai bên.

**Câu (b).** Có thể khác. Chính sách học được là chính sách tốt trước một đối thủ cụ thể. Trước một đối thủ không hoàn hảo, nước tốt tận dụng nước sai của chính đối thủ đó; sách nêu (tr. 11) rằng người chơi học được cách giăng bẫy nhiều nước trước một đối thủ thiển cận. Khi tự chơi, đối thủ cũng học để thắng, như bên O đánh ô 9 ở câu (a), nên các nước chỉ tốt nhờ nước sai của đối thủ mất giá trị.

Ở $p$, hai chính sách vẫn chọn ô 9: sau nước 9, X có hai đường đe dọa 1–5–9 và 3–6–9, O chỉ chặn được một, nên X thắng trước mọi đối thủ. Ở thế cờ sau, nước tốt nhất đổi. Lấy đối thủ O thắng ngay khi có nước thắng, điều bên O học được ngay từ lúc khởi tạo; khi không có nước thắng, O chọn đều, một giả thiết đơn giản hóa của bài, không phải điều O học được. Xét thế cờ $r$: O ở ô 4, 5; X ở ô 8; các ô 1, 2, 3, 6, 7, 9 trống; đến phiên X. O đe dọa đường 4–5–6 ở ô 6.

- Trước O chọn đều, O chỉ đánh ô 6 với xác suất $\tfrac15$. Xác suất X thắng khi X chơi tốt nhất, đếm bằng một chương trình duyệt cây trò chơi, là $\tfrac23$ sau nước 9 và $\tfrac8{15}$ sau nước 6; nước tốt nhất là ô 9.
- Trước O thắng ngay khi được, mọi nước khác ô 6 để ô 6 trống, O đánh ô 6 và thắng, nên các nước đó có giá trị $0$. Nước chặn ô 6 có giá trị $\tfrac13$ (cùng chương trình), nên nước tốt nhất là ô 6.

Người chơi học trước O chọn đều bỏ qua đe dọa của O ở $r$; người chơi tự chơi phải học cách chặn. Tình huống 01.1 (TD-Gammon) là một người chơi học bằng tự chơi; kết quả của nó là kết quả thực nghiệm, vì bảo đảm hội tụ không áp dụng.

Coi bên kia là một phần của tác tử vì hai bên dùng cùng thuật toán là sai: mỗi bên chỉ điều khiển nước của mình. Áp nguyên kết quả hội tụ của §1.5 cho trường hợp tự chơi cũng sai, vì kết quả đó cần đối thủ cố định.
:::

### Bài tập 01.16. Đối xứng của bàn cờ Tic-tac-toe

**Mức độ:** vận dụng; mục tiêu học tập 4 và 5; mạch 5. Trùng trang chiếu [Bài tập: đối xứng của bàn cờ](lecture-01-gioi-thieu-hoc-tang-cuong.html#/5/12).

**Nguồn:** Sutton và Barto (2018), Bài tập 1.2, §1.5, trang 12.

::: exercise Bài tập 01.16 (Đối xứng của bàn cờ Tic-tac-toe)
Bàn $3\times3$ có ô đánh số 1 đến 9 theo hàng, từ trái sang phải và từ trên xuống dưới. Người chơi X học một bảng $V$: với mỗi thế cờ vừa hình thành sau một nước của X, $V$ ghi một ước lượng của xác suất X thắng từ đó. Bảng bắt đầu bằng $1$ ở các thế cờ X đã thắng, $0$ ở các thế cờ hết ô trống mà X chưa thắng, $0{,}5$ ở các thế cờ còn lại. X chọn nước có ước lượng cao nhất. Sau mỗi nước của X, với $\tilde s$ là thế cờ sau nước trước của X và $\tilde s'$ là thế cờ sau nước vừa đi, $V(\tilde s)\leftarrow V(\tilde s)+\alpha[V(\tilde s')-V(\tilde s)]$, bước học $\alpha>0$; nếu ván dừng ở nước của O, mục tiêu bằng $0$.

Bàn cờ có tám phép đối xứng (symmetry): bốn phép quay quanh tâm (kể cả phép quay $0^\circ$) và bốn phép lật qua hàng giữa, cột giữa và hai đường chéo. Nhiều thế cờ trông khác nhau nhưng là ảnh của nhau qua một phép đối xứng.

- (a) Nêu cách sửa quá trình học trên để tận dụng đối xứng.
- (b) Nêu những điểm mà thay đổi đó cải thiện quá trình học.
- (c) Giả sử đối thủ không tận dụng đối xứng. Xác định xem khi đó X có nên tận dụng đối xứng không.
- (d) Xác định xem các thế cờ đối xứng với nhau có nhất thiết cùng giá trị không.
:::

::: hint Gợi ý Bài tập 01.16
Ở câu (c) và (d), giá trị của một thế cờ là xác suất thắng trước một đối thủ cụ thể. Xét một đối thủ chọn nước theo số hiệu của ô, vì số hiệu đổi qua phép đối xứng.
:::

::: solution Lời giải Bài tập 01.16
**Câu (a).** Gộp mỗi lớp thế cờ là ảnh của nhau qua tám phép đối xứng thành một mục của bảng. Mỗi lớp có một đại diện cố định, chẳng hạn ảnh đứng đầu theo một thứ tự cố định trên các chuỗi chín ký tự. Khi tra hay cập nhật $V$ của một thế cờ, X dùng mục của đại diện. Khi so các nước, X tra $V$ của đại diện của thế cờ sau mỗi nước, nên hai nước dẫn tới hai thế cờ cùng lớp có cùng ước lượng.

**Câu (b).** Bảng nhỏ hơn, và mỗi mục nhận nhiều cập nhật hơn.

- Khi O đi trước, sau nước đầu của O và nước đầu của X có $9\cdot8=72$ thế cờ sau nước đi. Chúng gộp thành $12$ lớp: O ở góc, X ở một trong năm vị trí khác nhau so với góc đó; O ở cạnh, X ở một trong năm vị trí; O ở tâm, X ở góc hoặc ở cạnh.
- Một chương trình duyệt mọi ván từ bàn trống, O đi trước, đếm được $2\,738$ thế cờ sau nước của X, gộp thành $381$ lớp.
- Mỗi lớp được cập nhật mỗi khi X gặp bất kỳ thế cờ nào của lớp, nên kinh nghiệm ở một thế cờ được dùng cho các thế cờ đối xứng mà X chưa gặp.

**Câu (c).** Giá trị của một thế cờ là xác suất X thắng trước đối thủ đang chơi, nên nó phụ thuộc chính sách $\sigma$ của O. Hai thế cờ đối xứng chắc chắn cùng giá trị khi $\sigma$ không đổi qua phép đối xứng, tức O trả lời thế cờ ảnh bằng ảnh của nước nó trả lời thế cờ gốc. O chọn đều thỏa điều kiện này; một đối thủ không tận dụng đối xứng có thể không thỏa, và khi đó hai thế cờ đối xứng có thể có giá trị khác nhau, như ở câu (d). Gộp hai thế cờ như vậy vào một mục buộc X dùng một ước lượng cho hai giá trị khác nhau, và X không còn khai thác được chỗ khác nhau đó. Vậy X chỉ nên gộp các thế cờ đối xứng khi chính sách của đối thủ không đổi qua phép đối xứng, như đối thủ chọn đều.

**Câu (d).** Không nhất thiết. Xét $\hat\sigma$: "O luôn đánh ô trống có số nhỏ nhất", giả thiết của Ví dụ 01.9, và giả sử X chơi tốt nhất.

- Thế cờ $\tilde s_1$: X ở ô 1, 3, 5; O ở ô 2, 7, 8; các ô 4, 6, 9 trống. O đánh ô 4. X đánh ô 9 và thắng bằng đường 1–5–9. Giá trị của $\tilde s_1$ dưới $\hat\sigma$ bằng $1$.
- Ảnh $w'$ của $\tilde s_1$ qua phép quay $180^\circ$, phép đổi ô $i$ thành ô $10-i$: X ở ô 9, 7, 5; O ở ô 8, 3, 2; các ô 6, 4, 1 trống. O đánh ô 1 và có đường 1–2–3, nên O thắng ngay. Giá trị của $w'$ dưới $\hat\sigma$ bằng $0$.

Hai thế cờ đối xứng $\tilde s_1$ và $w'$ có giá trị $1$ và $0$.

**Kiểm tra lại.** Với O chọn đều, tính trực tiếp giá trị của $w'$: O đánh ô 1 thì O thắng bằng 1–2–3; O chọn ô 4 hoặc ô 6 thì X đánh ô 1 và thắng bằng 1–5–9. Giá trị là $\tfrac13(0+1+1)=\tfrac23$, bằng giá trị $\tfrac23$ của $\tilde s_1$ ở Ví dụ 01.7, đúng như điều kiện bất biến dự báo. Coi đối xứng của bàn cờ là đủ để hai thế cờ cùng giá trị là quên rằng giá trị còn phụ thuộc đối thủ.
:::

### Bài tập 01.17. Người chơi Tic-tac-toe luôn tham lam

**Mức độ:** vận dụng; mục tiêu học tập 5 và 6; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 1.3, §1.5, trang 12–13.

::: exercise Bài tập 01.17 (Người chơi Tic-tac-toe luôn tham lam)
Bảng $V$ của người chơi X gán cho mỗi thế cờ ngay sau một nước của X một ước lượng xác suất X thắng; giá trị ban đầu là $1$ nếu X đã có ba quân thẳng hàng, $0$ nếu bàn kín mà X chưa thắng, $0{,}5$ trong các trường hợp khác. Người chơi không tham lam đánh nước ε-tham lam: với xác suất $1-\varepsilon$ chọn nước có ước lượng cao nhất, với xác suất $\varepsilon$ chọn đều một ô trống. Khi nước vừa đi không phải nước thăm dò, $V$ của thế cờ sau nước trước, $\tilde s$, được dời về $V$ của thế cờ sau nước này, $\tilde s'$: $V(\tilde s)\leftarrow V(\tilde s)+\alpha[V(\tilde s')-V(\tilde s)]$; O làm ván kết thúc thì thế cờ cuối X tạo ra được dời về $0$. Bây giờ người chơi tham lam: luôn đánh nước tới thế cờ được đánh giá cao nhất, phá hòa bằng ô số nhỏ nhất, và vẫn cập nhật như trên.

Dữ kiện: thế cờ $p$ có X ở ô 3, 5; O ở ô 2, 7, 8; các ô 1, 4, 6, 9 trống; đến phiên X. O chọn đều trên các ô trống; $\tilde s_a$ là thế cờ ngay sau khi X đánh ô $a$ từ $p$. Với O này, xác suất X thắng sau nước 1, 4, 6, 9, khi từ đó X đi tốt nhất, lần lượt là $\tfrac23$, $\tfrac13$, $\tfrac23$, $1$. Sau hai ván với $\alpha=0{,}5$: $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$, $V(\tilde s_6)=V(\tilde s_9)=0{,}5$.

- (a) Xác định xem người chơi tham lam có thể học chơi tốt hơn, hoặc kém hơn, người chơi không tham lam hay không.
- (b) Nêu những vấn đề có thể xảy ra, và minh họa trên thế cờ $p$ với bảng sau hai ván.
:::

::: hint Gợi ý Bài tập 01.17
Một ước lượng chỉ đổi khi nước tương ứng được chọn. Xác định khi nào ô 9 được chọn ở $p$, và xác suất thắng của X sau nước 6 khi X chơi tham lam từ đó.
:::

::: solution Lời giải Bài tập 01.17
**Câu (a).** Cả hai khả năng đều có. Người chơi tham lam học chơi kém hơn khi bảng xếp sai thứ tự các nước và không được sửa, theo cơ chế ở câu (b). Ngược lại, khi bảng đã xếp đúng thứ tự các nước, người chơi tham lam đánh đúng ở mọi nước, còn người chơi ε-tham lam vẫn đánh nước thăm dò.

Ở $p$, giả sử bảng đã xếp nước 9 đứng đầu và từ nước thứ hai X chơi tốt nhất. Người chơi tham lam đánh ô 9 và thắng với xác suất $1$. Người chơi ε-tham lam với $\varepsilon=0{,}2$ đánh ô 9 với xác suất $1-\varepsilon+\frac{\varepsilon}4=0{,}85$ và mỗi ô 1, 4, 6 với xác suất $\frac{\varepsilon}4=0{,}05$ (lời giải Bài tập 01.13 với $k=4$), nên thắng với xác suất

$$
\begin{aligned}
&0{,}85\cdot1+0{,}05\cdot\big(\tfrac23+\tfrac13+\tfrac23\big)\\
&\quad=0{,}85+0{,}05\cdot\tfrac53\\
&\quad=\tfrac{14}{15}\approx0{,}933 .
\end{aligned}
$$

**Câu (b).** Người chơi tham lam chỉ cập nhật $V$ dọc các nước nó chọn, nên một ước lượng xếp sai thứ tự chỉ được sửa khi các nước đang đứng đầu thua đủ nhiều.

- **Nước được chọn.** Ở $p$, $V(\tilde s_4)=0{,}75$ lớn nhất, nên X đánh ô 4, nước có xác suất thắng thật thấp nhất, $\tfrac13$.
- **Khi nào ô 9 được chọn.** Theo Ví dụ 01.12, X đánh ô 9 ở $p$ chỉ khi $V(\tilde s_1)$, $V(\tilde s_4)$, $V(\tilde s_6)$ đều nhỏ hơn hẳn $0{,}5$.
- **Ván thua kéo nước 4 xuống.** Khi O đáp nước 4 bằng ô 9, $V(\tilde s_4)=0{,}75+0{,}5(0-0{,}75)=0{,}375$. Ván sau, $V(\tilde s_6)=0{,}5$ hòa với $V(\tilde s_9)=0{,}5$, và phá hòa chọn ô 6.
- **Ván thua kéo nước 6 xuống.** Mỗi ván bắt đầu bằng nước 6 thua với xác suất $\tfrac13$, khi O đánh ô 9. Với $V(\tilde s_6)=v<1$, một ván thua cho $v+0{,}5(0-v)=\tfrac v2<0{,}5$. Lúc đó $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}375$, $V(\tilde s_6)<0{,}5$, nên ván sau X đánh ô 9.
- **Sau khi thử ô 9.** Mọi nước trả lời của O để lại cho X một nước thắng, thế cờ thắng có $V=1$, nên X thắng và $V(\tilde s_9)$ tăng: $0{,}5+0{,}5(1-0{,}5)=0{,}75$. Từ đó nước 9 đứng đầu.

Với $\alpha=0{,}5$ cố định, người chơi tham lam không kẹt, nhưng nó chỉ tìm ra ô 9 nhờ các ván thua, và trong lúc đó đánh nước 4 và nước 6, có xác suất thắng thật $\tfrac13$ và $\tfrac23$. Chỉ khi bước học giảm dần, chẳng hạn $\frac1{N(\tilde s)}$, mới có xác suất dương $V(\tilde s_6)$ ổn định gần $\tfrac23$, xác suất thắng sau nước 6 khi X chơi tham lam (O đánh ô 1 hoặc ô 4 thì X thắng, ô 9 thì O thắng), không bao giờ xuống dưới $0{,}5$; khi đó ô 9 không bao giờ được chọn và X thắng từ $p$ với xác suất $\tfrac23$ thay vì $1$.

Kết quả hội tụ của sách cần $\varepsilon>0$ để mọi nước còn được thử; người chơi tham lam không có bảo đảm đó.

**Kiểm tra lại.** Tính xác suất thắng ở câu (a) theo cách thứ hai: người chơi ε-tham lam mất so với nước 9 một lượng $0{,}05\big[(1-\tfrac23)+(1-\tfrac13)+(1-\tfrac23)\big]=0{,}05\cdot\tfrac43=\tfrac1{15}$, và $1-\tfrac1{15}=\tfrac{14}{15}$. Kết luận "người chơi tham lam luôn kém hơn" là sai: nó kém hơn khi bảng xếp sai thứ tự và không được sửa. Kết luận "nước thăm dò vô ích vì không tạo cập nhật" cũng sai: thế cờ thăm dò vẫn được cập nhật ở nước không thăm dò kế tiếp, như $V(\tilde s_9)$ tăng từ $0{,}5$ lên $0{,}75$ sau ván X 9, O 1, X 6 ở Ví dụ 01.13.
:::

### Bài tập 01.18. Học cả từ nước thăm dò

**Mức độ:** vận dụng; mục tiêu học tập 5 và 6; mạch 6. Trùng trang chiếu [Bài tập: học cả từ nước thăm dò](lecture-01-gioi-thieu-hoc-tang-cuong.html#/6/10).

**Nguồn:** Sutton và Barto (2018), Bài tập 1.4, §1.5, trang 13.

::: exercise Bài tập 01.18 (Học cả từ nước thăm dò)
Người chơi X dùng một bảng $V$, ước lượng xác suất thắng của X từ mỗi thế cờ sau nước của X, khởi tạo bằng $1$ cho thế cờ X thắng, $0$ cho thế cờ hòa vì bàn đầy, $0{,}5$ cho mọi thế cờ còn lại. X đánh nước ε-tham lam theo $V$: với xác suất $\varepsilon$, nó chọn đều trên mọi ô trống, còn lại nó chọn nước tốt nhất theo $V$; một nước có ước lượng thấp hơn ước lượng cao nhất là nước thăm dò. Phép học dời $V(\tilde s)$ của thế cờ sau nước trước về $V(\tilde s')$ của thế cờ sau nước mới: $V(\tilde s)\leftarrow V(\tilde s)+\alpha[V(\tilde s')-V(\tilde s)]$; ván kết thúc ở nước của O cho mục tiêu $0$. Đối thủ O cố định.

Phương pháp chuẩn bỏ qua cập nhật sau nước thăm dò. Giả sử phép cập nhật diễn ra sau mọi nước, kể cả nước thăm dò. Nếu bước học giảm dần thích hợp và $\varepsilon$ được giữ nguyên, các giá trị hội tụ tới một bộ xác suất khác.

- (a) Mô tả hai bộ xác suất mà $V$ hội tụ tới khi không học và khi có học từ nước thăm dò.
- (b) Giả sử X vẫn tiếp tục đánh nước thăm dò. Xác định bộ xác suất nên học, và bộ cho nhiều ván thắng hơn.
:::

::: hint Gợi ý Bài tập 01.18
Mục tiêu $V(\tilde s')$ ước lượng xác suất thắng từ $\tilde s'$ theo cách X chơi sau $\tilde s'$. Khi cặp sau nước thăm dò bị bỏ qua, các mục tiêu chỉ đến từ nước tham lam; khi không bỏ qua, chúng đến từ mọi nước X thật sự đánh.
:::

::: solution Lời giải Bài tập 01.18
Lời giải dùng thế cờ $p$ (X: ô 3, 5; O: ô 2, 7, 8; đến phiên X), O chọn đều và $\varepsilon=0{,}2$.

**Câu (a).** Khi không học từ nước thăm dò, mọi mục tiêu là $V$ của thế cờ sau một nước tham lam, hoặc $0$ khi O kết thúc ván. Theo kết quả hội tụ, bộ thứ nhất gồm các xác suất thắng khi từ mỗi thế cờ X chơi tốt nhất. Khi học cả từ nước thăm dò, mục tiêu là $V$ của thế cờ sau nước X thật sự đánh, nên bộ thứ hai là xác suất thắng từ mỗi thế cờ khi từ đó X tiếp tục đánh nước ε-tham lam.

Theo Bài tập 01.9 câu (c), sau ván X 4, O 1, X 9 (nước thăm dò), O 6 với $\alpha=0{,}5$, $V(\tilde s_4)$ giữ $0{,}75$ khi không học từ nước thăm dò và giảm xuống $0{,}625$ khi có học, vì X bỏ nước thắng ngay ở $q$ (X: ô 3, 4, 5; O: ô 1, 2, 7, 8; còn ô 6 và 9).

Hai giới hạn của $V(\tilde s_4)$ tính được trên cây trò chơi. Từ $\tilde s_4$, O đánh ô 1, 6 hoặc 9, mỗi ô với xác suất $\tfrac13$:

- O đánh ô 1, được $q$: ô 6 thắng, ô 9 dẫn tới hòa. Chơi tốt nhất cho xác suất thắng $1$. Nước ε-tham lam đánh ô 6 với xác suất $1-\varepsilon+\frac{\varepsilon}2=0{,}9$ (lời giải Bài tập 01.13 với $k=2$), nên cho xác suất thắng $0{,}9$.
- O đánh ô 6: X đánh ô 1 thì O đánh ô 9 và thắng, X đánh ô 9 thì hòa; xác suất thắng $0$ theo cả hai cách chơi.
- O đánh ô 9: O thắng; xác suất thắng $0$.

Bộ thứ nhất cho $V(\tilde s_4)\to\tfrac13(1+0+0)=\tfrac13$; bộ thứ hai cho $V(\tilde s_4)\to\tfrac13(0{,}9+0+0)=0{,}3$.

**Câu (b).** Khi X vẫn thăm dò, bộ thứ hai đo đúng xác suất thắng của cách X thật sự chơi, nên so các nước theo bộ này tính cả rủi ro của các nước thăm dò về sau. Tính hai bộ cho $\tilde s_1$, $\tilde s_6$ và $\tilde s_9$ theo cách của câu (a):

| Thế cờ | O đánh | Chơi tốt nhất | Nước ε-tham lam |
|---|---|---:|---:|
| $\tilde s_1$ | ô 4: chỉ ô 9 thắng | $1$ | $0{,}9$ |
| $\tilde s_1$ | ô 6: chỉ ô 9 thắng | $1$ | $0{,}9$ |
| $\tilde s_1$ | ô 9: O thắng | $0$ | $0$ |
| $\tilde s_6$ | ô 1: ô 4 và ô 9 đều thắng | $1$ | $1$ |
| $\tilde s_6$ | ô 4: chỉ ô 9 thắng | $1$ | $0{,}9$ |
| $\tilde s_6$ | ô 9: O thắng | $0$ | $0$ |
| $\tilde s_9$ | ô 1: chỉ ô 6 thắng | $1$ | $0{,}9$ |
| $\tilde s_9$ | ô 4: ô 1 và ô 6 đều thắng | $1$ | $1$ |
| $\tilde s_9$ | ô 6: chỉ ô 1 thắng | $1$ | $0{,}9$ |

Lấy trung bình ba dòng của mỗi thế cờ:

- bộ thứ nhất: $\tilde s_1$ có $\tfrac13(1+1+0)=\tfrac23$, $\tilde s_6$ có $\tfrac13(1+1+0)=\tfrac23$, $\tilde s_9$ có $\tfrac13(1+1+1)=1$;
- bộ thứ hai: $\tilde s_1$ có $\tfrac13(0{,}9+0{,}9+0)=0{,}6$, $\tilde s_6$ có $\tfrac13(1+0{,}9+0)=\tfrac{19}{30}\approx0{,}633$, $\tilde s_9$ có $\tfrac13(0{,}9+1+0{,}9)=\tfrac{14}{15}$.

Ở $p$, cả hai bộ xếp nước 9 đầu. Khi so riêng nước 1 và nước 6, bộ thứ nhất xếp hai nước ngang nhau, còn bộ thứ hai xếp nước 6 trên nước 1, vì sau nước 1 mỗi nước trả lời không thắng của O để lại cho X một nước thắng trong hai ô trống, và nước thăm dò có thể bỏ lỡ nó. Khi X còn thăm dò, nước 6 thắng với xác suất $\tfrac{19}{30}$, nước 1 với xác suất $0{,}6$. Vậy khi X tiếp tục thăm dò, bộ thứ hai là bộ nên học: chọn nước theo nó cho nhiều ván thắng hơn, như nước 6 so với nước 1. Khi X sẽ thôi thăm dò, bộ thứ nhất là bộ cần có: nước tham lam theo bộ này là nước tối ưu.

**Kiểm tra lại.** Ở $\tilde s_4$, bộ thứ hai lấy được từ bộ thứ nhất: chỉ dòng O đánh ô 1 có nước thắng, và nước ε-tham lam bỏ lỡ nó với xác suất $\frac{\varepsilon}2=0{,}1$, nên $\tfrac13-\tfrac13\cdot0{,}1=0{,}3$. Cho rằng cập nhật sau mọi nước vẫn cho xác suất thắng khi chơi tốt nhất là quên rằng mục tiêu khi đó đến cả từ nước thăm dò. Coi bộ thứ hai luôn tốt hơn cũng sai: khi X thôi thăm dò, bộ này thấp hơn xác suất thắng thật, như $0{,}6$ so với $\tfrac23$ ở $\tilde s_1$.
:::

### Bài tập 01.19. Các cách cải tiến người chơi Tic-tac-toe

**Mức độ:** vận dụng; mục tiêu học tập 4, 5 và 6; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 1.5, §1.5, trang 13.

::: exercise Bài tập 01.19 (Các cách cải tiến người chơi Tic-tac-toe)
Người chơi X học Tic-tac-toe trước một đối thủ O cố định chưa biết. Nó lưu, cho mỗi thế cờ sau nước của mình, một ước lượng $V$ của xác suất thắng; giá trị đầu là $1$ khi X đã có ba quân thẳng hàng, $0$ khi bàn đã kín mà X không thắng, còn lại $0{,}5$. X chọn nước ε-tham lam theo $V$, phá hòa bằng ô số nhỏ nhất. Mỗi nước không thăm dò kéo theo một cập nhật $V(\tilde s)\leftarrow V(\tilde s)+\alpha[V(\tilde s')-V(\tilde s)]$ với bước học $\alpha$ cố định, trong đó $\tilde s$ và $\tilde s'$ là thế cờ sau nước trước và sau nước vừa đi của X; khi O kết thúc ván, thế cờ sau nước cuối của X nhận mục tiêu $0$.

- (a) Đề xuất ít nhất ba cách cải tiến người chơi này. Với mỗi cách, nêu thay đổi trên thuật toán, điểm được cải thiện và giả thiết cần có.
- (b) Đề xuất một cách khác, tốt hơn, để giải bài toán như đã phát biểu: thắng nhiều nhất trước một đối thủ cố định chưa biết. Nêu giả thiết và giới hạn của cách đó.
:::

::: hint Gợi ý Bài tập 01.19
Xét số mục của bảng $V$, và những thông tin về O mà X thu được ở mỗi ván nhưng chưa dùng.
:::

::: solution Lời giải Bài tập 01.19
**Câu (a).** Bốn cách dùng các công cụ của chương:

- **Gộp thế cờ đối xứng** (Bài tập 01.16). Mỗi lớp thế cờ đối xứng dùng một mục của bảng: $2\,738$ thế cờ sau nước của X, khi O đi trước, còn $381$ mục, và mỗi mục nhận cập nhật từ mọi thế cờ của lớp. Giả thiết: chính sách của O bất biến qua phép đối xứng.
- **Bước học giảm dần theo từng thế cờ.** Với $N(\tilde s)$ là số lần $\tilde s$ đã được cập nhật, dùng bước học $\frac1{N(\tilde s)}$ hoặc một dãy giảm dần khác. Giá trị không còn dao động theo kết quả từng ván, và kết quả hội tụ của Sutton và Barto (2018, §1.5) áp dụng được. Giả thiết: O cố định; khi O đổi cách chơi chậm, bước học không được giảm hết về $0$.
- **Cập nhật ngược từ cuối ván.** Lưu các thế cờ sau nước đi của ván; khi ván kết thúc, cập nhật các cặp từ cặp cuối về cặp đầu, mỗi cặp dùng giá trị vừa sửa của thế cờ sau, và vẫn bỏ qua cặp sau nước thăm dò. Xét diễn biến của câu (b) Bài tập 01.8: mọi ván bắt đầu ở $\tilde s_{\text{đầu}}$ (X ở ô 3, 5; O ở ô 2, 7; đến phiên O), O đánh ô 8 được $p$; bảng rỗng, $\alpha=0{,}5$; ván thứ nhất X 1, O 9; ván thứ hai X 4, O 1, X 6. Với cập nhật ngược:
  - ván thứ nhất: $V(\tilde s_1)=0{,}5+0{,}5(0-0{,}5)=0{,}25$, rồi $V(\tilde s_{\text{đầu}})=0{,}5+0{,}5(0{,}25-0{,}5)=0{,}375$;
  - ván thứ hai: $V(\tilde s_4)=0{,}5+0{,}5(1-0{,}5)=0{,}75$, rồi $V(\tilde s_{\text{đầu}})=0{,}375+0{,}5(0{,}75-0{,}375)=0{,}5625$.

  Với cập nhật sau từng nước, $V(\tilde s_{\text{đầu}})$ còn bằng $0{,}5$ sau cả hai ván: kết quả cuối ván tới thế cờ đầu ngay trong ván đó, thay vì chậm một ván cho mỗi nước. Giả thiết: X lưu được cả ván trước khi cập nhật.
- **Học mô hình của đối thủ.** Ở mỗi thế cờ sau nước đi, đếm số lần O đánh mỗi ô và lấy tỉ lệ làm ước lượng $\hat\sigma$; chọn nước bằng phân tích một bước (Mệnh đề 01.16) với $\hat\sigma$ thay cho $\sigma$. Với nước $a$: nếu X thắng ngay, giá trị là $1$; nếu không, lấy trung bình theo $\hat\sigma(\cdot\mid\tilde s_a)$ trên các nước trả lời của O: nước trả lời kết thúc ván cho $0$, nước trả lời dẫn tới thế cờ $s'$ đến phiên X cho $\max_b V$ của thế cờ sau nước $b$ từ $s'$. Cách này dùng nước của O ở mọi ván, kể cả ván X đánh nước thăm dò. Giả thiết: O cố định và mỗi thế cờ có đủ số lần quan sát; với $\hat\sigma$ sai, như "O luôn đánh ô trống có số nhỏ nhất" ở Ví dụ 01.9, phép tính chọn ô 1 thay cho ô 9 ở $p$.

**Câu (b).** Bài toán có ít thế cờ, $2\,738$ thế cờ sau nước của X khi O đi trước, nên X có thể lập kế hoạch đầy đủ thay cho học bảng giá trị từ từ:

- ước lượng $\hat\sigma$ từ các ván đã chơi như ở cách thứ tư; ở thế cờ chưa gặp, dùng một quy tắc mặc định, chẳng hạn chọn đều;
- tính xác suất thắng trên cây trò chơi từ lá lên: lá có giá trị $1$ nếu X thắng, $0$ nếu không; ở nút đến phiên O, lấy trung bình giá trị các nút con theo $\hat\sigma$; ở nút đến phiên X, lấy giá trị lớn nhất của các nút con;
- đánh nước có giá trị lớn nhất, như nước tham lam của Định nghĩa 01.17.

Mỗi nút được tính từ các nút con đã có giá trị đúng dưới $\hat\sigma$, nên khi $\hat\sigma=\sigma$, các giá trị là xác suất thắng khi X chơi tốt nhất. Ở $p$ với O chọn đều, phép tính cho lại $\tfrac23,\tfrac13,\tfrac23,1$ của Ví dụ 01.7 và chọn ô 9, không cần ván nào để thử các nước của X. Giới hạn: kết quả chỉ đúng như $\hat\sigma$, nên X vẫn cần thăm dò để thu nước trả lời của O ở các thế cờ ít gặp. Cách này cũng cần liệt kê được mọi thế cờ: với khoảng $10^{20}$ thế cờ của backgammon, không lập được cây hay bảng như vậy (Tình huống 01.1).

**Kiểm tra lại.** Tính từ lá lên cho nước 4 ở $p$, O chọn đều:

- O đánh ô 1, được $q$: sau X 6, X thắng, giá trị $1$; sau X 9, O đánh ô 6 và hòa, giá trị $0$; nút của X lấy $\max(1,0)=1$;
- O đánh ô 6: sau X 1, O đánh ô 9 và thắng; X đánh ô 9 thì O đánh ô 1, hòa; nút của X lấy $\max(0,0)=0$;
- O đánh ô 9: O thắng, giá trị $0$.

Nút của O cho $\tfrac13(1+0+0)=\tfrac13$, bằng số đếm trên cây trò chơi ở mục 1.2 của ghi chú. Gộp đối xứng trước một đối thủ không bất biến là sai: ở Bài tập 01.16, hai thế cờ đối xứng có giá trị $1$ và $0$. Tin một mô hình sai của O cũng sai: Ví dụ 01.9 chọn ô 1, xác suất thắng thật $\tfrac23$, thay cho ô 9.
:::

## Tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press: §1.5 (tr. 8–13) cho phương pháp học Tic-tac-toe, Hình 1.1 và Bài tập 1.1–1.5 (tr. 12–13), dùng ở Bài tập 01.15–01.19; §2.2 (tr. 27–28), Bài tập 2.1, dùng ở Bài tập 01.13; §2.3 (tr. 30), Bài tập 2.2, dùng ở Bài tập 01.14.
- Ghi chú bài giảng Bài 01 cho các kết quả được dùng trong lời giải: Định nghĩa 01.2, 01.11, 01.17, 01.21, 01.26; Mệnh đề 01.16; Thuật toán 01.20, 01.23; Ví dụ 01.7, 01.9, 01.12, 01.13; Bài tập 01.8; Tình huống 01.1.
