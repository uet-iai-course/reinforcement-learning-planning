# Bài tập Bài 05 — Dự đoán phi mô hình

Tệp gồm chín bài, Bài tập 05.7–05.15, lấy từ bài tập của Sutton và Barto (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, chương 2, 5 và 6; số trang là trang in của sách. Số hiệu nối tiếp Bài tập 05.1–05.6 ở mục "Bài tập củng cố" của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-05/lecture-note.md&deck=lecture-05-du-doan-phi-mo-hinh.html); sáu bài đó dựng trên xe đua, giữ số hiệu và lời giải trong ghi chú, và không chép lại ở đây. Các bài xếp theo ba mức: nhận biết; tính toán hoặc chứng minh; vận dụng vào bài toán Học tăng cường. Cập nhật theo lô không có bài phù hợp trong sách; mục tiêu học tập 5 của ghi chú (cập nhật theo lô) dựa vào Bài tập 05.5 và 05.6 của ghi chú.

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 1. Mở đầu | [Mở phần](lecture-05-du-doan-phi-mo-hinh.html#/1/1) | — |
| 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên | [Mở phần](lecture-05-du-doan-phi-mo-hinh.html#/2/1) | 05.7, 05.8, 05.9, 05.10; ghi chú: 05.1, 05.2 |
| 3. Sai phân thời gian TD(0) | [Mở phần](lecture-05-du-doan-phi-mo-hinh.html#/3/1) | 05.11, 05.12, 05.13, 05.14, 05.15; ghi chú: 05.3, 05.4 |
| 4. Cập nhật theo lô | [Mở phần](lecture-05-du-doan-phi-mo-hinh.html#/4/1) | ghi chú: 05.5, 05.6 |
| 5. Tổng kết | [Mở phần](lecture-05-du-doan-phi-mo-hinh.html#/5/1) | — |

## Hướng dẫn và ký hiệu

Ký hiệu, giả thiết và số hiệu theo ghi chú bài giảng Bài 05. Chính sách $\pi$ trên trạng thái được giữ cố định; môi trường là một quá trình quyết định Markov (Markov decision process, MDP) hữu hạn mà tác tử không biết hàm động lực $p$. $R_{t+1}$ là phần thưởng của chuyển từ bước $t$ sang bước $t+1$; $T$ là thời điểm kết thúc của lượt, $G_T=0$, và lợi tức là $G_t=R_{t+1}+\gamma G_{t+1}$. Giá trị của mọi trạng thái kết thúc bằng $0$, cả với $v_\pi$ lẫn với bảng ước lượng $V$. Số thập phân viết với dấu phẩy.

Các định nghĩa dùng trong tệp:

- **Lần ghé** $s$ (Định nghĩa 05.3) là một bước $t<T$ với $S_t=s$; quy tắc lần ghé đầu tiên lấy một mẫu $G_{t_1}$ từ mỗi lượt có ghé $s$, quy tắc mọi lần ghé lấy lợi tức sau mọi lần ghé.
- **Quy tắc cập nhật** (2.1) của ghi chú: $V(s)\leftarrow V(s)+\alpha\,[Y-V(s)]$, với mục tiêu cập nhật $Y$ và bước học $\alpha\in(0,1]$; trung bình mẫu là trường hợp riêng $\alpha_n=1/n$ (Mệnh đề 05.6).
- **Mục tiêu TD** của sai phân thời gian (temporal difference, TD) là $Y_t=R_{t+1}+\gamma V(S_{t+1})$, **sai số TD** là $\delta_t=Y_t-V(S_t)$, và **mục tiêu một bước lý tưởng** là $Y^*_t=R_{t+1}+\gamma v_\pi(S_{t+1})$ (Định nghĩa 05.16, Định lý 05.21).
- **Độ chệch** của mục tiêu $Y$ tại $s$, với bảng $V$ giữ cố định, là $\mathbb E_\pi[Y\mid S_t=s]-v_\pi(s)$; với mục tiêu TD, nó bằng $\gamma\sum_{s'}P_\pi(s'\mid s)\,[V(s')-v_\pi(s')]$ (Mệnh đề 05.20(b)).

**Xe đua dưới chính sách chọn đều** (Ví dụ 05.1). Trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$, trạng thái kết thúc); ở Mát và Nóng người lái chọn chậm ($\mathrm{ch}$) hay nhanh ($\mathrm{nh}$); $\gamma=\tfrac12$.

| $(s,a)$ | Trạng thái kế | $r$ | $p$ (tác tử không biết) |
| --- | --- | ---: | ---: |
| (Mát, chậm) | Mát | $1$ | $1$ |
| (Mát, nhanh) | Mát hoặc Nóng | $2$ | $\tfrac12$ mỗi khả năng |
| (Nóng, chậm) | Mát hoặc Nóng | $1$ | $\tfrac12$ mỗi khả năng |
| (Nóng, nhanh) | Quá nhiệt | $-10$ | $1$ |

Chính sách $\pi_{\mathrm{deu}}$ chọn chậm hay nhanh với xác suất $\tfrac12$ ở cả Mát và Nóng; giá trị đúng là $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$, vector viết theo thứ tự $(\mathrm M;\mathrm N)$. Ba lượt quan sát được, mọi lượt bắt đầu ở Mát, mỗi mũi tên ghi hành động và phần thưởng:

| Lượt | Dãy | Lợi tức $(G_0,G_1,\dots)$ |
| --- | --- | --- |
| lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(\tfrac74,-\tfrac12,-3,-10)$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(-\tfrac12,-3,-10)$ |
| lượt 3 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(2,0,-4,-10)$ |

**Dãy ô ngẫu nhiên** (random walk; Sutton và Barto 2018, Ví dụ 6.2, tr. 125). Dữ kiện dùng ở Bài tập 05.11, 05.13 và 05.15, được nêu lại trong từng bài:

- năm trạng thái không kết thúc $\mathrm A,\mathrm B,\mathrm C,\mathrm D,\mathrm E$ xếp từ trái sang phải, một trạng thái kết thúc bên trái $\mathrm A$ và một trạng thái kết thúc bên phải $\mathrm E$;
- mọi lượt bắt đầu ở $\mathrm C$; mỗi bước sang trái hoặc sang phải một ô với xác suất $\tfrac12$;
- phần thưởng $+1$ khi lượt kết thúc bên phải, $0$ cho mọi chuyển khác; $\gamma=1$;
- giá trị thật $v_\pi(\mathrm A),\dots,v_\pi(\mathrm E)=\tfrac16,\tfrac26,\tfrac36,\tfrac46,\tfrac56$.

Sáu bài dùng $\gamma=1$ như sách, ngoài phần chính của ghi chú: Bài tập 05.7, 05.8, 05.11, 05.13, 05.14 và 05.15. Bổ đề 05.29 của mục Đọc thêm cần một số bước $m$ và một xác suất $\varrho>0$ sao cho từ mọi trạng thái, lượt kết thúc trong không quá $m$ bước với xác suất ít nhất $\varrho$. Ba bối cảnh có mô hình chuyển thỏa giả thiết đó:

- blackjack (05.7): trong một ván không trạng thái nào lặp lại (Bài tập 05.7(a)), và với một lá ngửa của nhà cái có $20$ trạng thái, nên ván kết thúc sau không quá $20$ lần rút: $m=20$, $\varrho=1$;
- trạng thái tự chuyển (05.8): $m=1$, $\varrho=1-q$;
- dãy ô ngẫu nhiên (05.11, 05.13, 05.15): từ mọi ô, đường ngắn nhất tới một đầu dãy có không quá $3$ bước, với xác suất ít nhất $\bigl(\tfrac12\bigr)^3=\tfrac18$, nên $m=3$, $\varrho=\tfrac18$.

Với ba bối cảnh này, $v_\pi$ là nghiệm duy nhất của phương trình Bellman kỳ vọng, lợi tức có phương sai hữu hạn, và kết luận của Mệnh đề 05.4, Định lý 05.12, 05.13 giữ nguyên (mục Đọc thêm, "Trường hợp không chiết khấu"). Mệnh đề 05.20(a)–(b) và Định lý 05.21 cũng giữ nguyên, vì chứng minh của chúng chỉ dùng kỳ vọng một bước, phương trình Bellman kỳ vọng và mômen bậc hai hữu hạn của lợi tức. Bài lái xe về nhà (05.14) không cho mô hình chuyển; chuyến đi kết thúc sau năm chặng, và bài chỉ dùng Mệnh đề 05.17 trên một lượt cùng lập luận về độ chệch và phương sai.

## Mức nhận biết

### Bài tập 05.7. Hai quy tắc lần ghé trong trò blackjack

**Mức độ:** nhận biết. Mục tiêu học tập 1 của ghi chú bài giảng; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 5.2, §5.1, tr. 94; dữ kiện của Ví dụ 5.1, tr. 93.

::: exercise Bài tập 05.7 (Hai quy tắc lần ghé trong trò blackjack)
Trò blackjack của Sutton và Barto (2018, Ví dụ 5.1) là một MDP hữu hạn có lượt, mỗi ván là một lượt:

- lá hình tính $10$; át tính $1$ hoặc $11$; bộ bài coi như vô hạn, tức rút có hoàn lại;
- ván bắt đầu khi người chơi nhận hai lá; người chơi rút thêm từng lá (hit) hoặc dừng (stick); tổng vượt $21$ thì thua ngay;
- khi tổng dưới $12$, người chơi luôn rút thêm, vì không lá nào làm tổng vượt $21$; các tổng đó không là trạng thái;
- trạng thái gồm tổng điểm của người chơi ($12$–$21$), lá ngửa của nhà cái (át–$10$) và việc người chơi có giữ một át dùng được (usable ace) hay không, tổng cộng $200$ trạng thái; át dùng được là át tính $11$ mà tổng không vượt $21$, và khi có át như vậy thì nó luôn được tính $11$;
- phần thưởng $+1$, $-1$, $0$ khi thắng, thua, hòa, nhận ở cuối ván; mọi phần thưởng giữa ván bằng $0$; $\gamma=1$;
- chính sách cần đánh giá dừng khi tổng bằng $20$ hoặc $21$, ngược lại rút thêm.

Sách ước lượng $v_\pi$ bằng Monte Carlo lần ghé đầu tiên trên nhiều ván mô phỏng.

- (a) Giải thích vì sao trong một ván, không trạng thái nào xuất hiện hai lần.
- (b) So bảng ước lượng của Monte Carlo mọi lần ghé với bảng của Monte Carlo lần ghé đầu tiên trên cùng các ván, và giải thích bằng Định nghĩa 05.3.
:::

::: hint Gợi ý Bài tập 05.7
Theo dõi cặp (có át dùng được hay không, tổng điểm) qua mỗi lần rút. Xét riêng trường hợp lá mới làm tổng vượt $21$ khi đang có át dùng được.
:::

::: solution Lời giải Bài tập 05.7
**Câu (a).** Lá ngửa của nhà cái không đổi trong ván, nên chỉ cần theo dõi tổng $s$ và biến $u$, bằng $1$ khi có át dùng được và $0$ khi không. Giữa hai trạng thái liên tiếp, người chơi rút một lá có giá trị $c\in\{1,\dots,10\}$, với át tính $c=1$. Có ba trường hợp:

- $u=1$ và $s+c\le21$: trạng thái mới là $(s+c,u=1)$, tổng tăng thực sự;
- $u=1$ và $s+c>21$: át chuyển sang tính $1$, trạng thái mới là $(s+c-10,u=0)$, với $12\le s+c-10\le21$ vì $22\le s+c\le31$;
- $u=0$: một át mới không thể tính $11$, vì $s+11\ge23$; nếu không thua, trạng thái mới là $(s+c,u=0)$, tổng tăng thực sự.

Như vậy $u$ không bao giờ tăng, và khi $u$ giữ nguyên thì tổng tăng thực sự. Mỗi lần rút hoặc làm $u$ giảm, hoặc giữ $u$ và làm $s$ tăng, nên không cặp $(s,u)$ nào lặp lại trong một ván.

**Câu (b).** Theo câu (a), số lần ghé $N_e(s)$ của mỗi trạng thái trong một ván bằng $0$ hoặc $1$. Theo Định nghĩa 05.3, khi $N_e(s)\le1$, quy tắc lần ghé đầu tiên và quy tắc mọi lần ghé lấy cùng một mẫu từ ván đó, hoặc cùng không lấy mẫu nào. Trên cùng các ván, hai quy tắc cho cùng tập mẫu tại mọi trạng thái, nên với cùng bước học, hai bảng ước lượng trùng nhau hoàn toàn.

**Kiểm tra lại.** Từ $(13,u=1)$, rút lá $10$ cho $(13,u=0)$: tổng trở về $13$, nhưng trạng thái đã khác vì $u$ đổi, đúng trường hợp thứ hai của câu (a). Lỗi thường gặp:

- chỉ nhìn tổng điểm, coi tổng là trạng thái, thấy tổng $13$ lặp lại rồi kết luận ở (b) rằng mọi lần ghé cho thêm mẫu và hai bảng khác nhau;
- quên rằng át dùng được chuyển sang tính $1$ khi tổng vượt $21$: từ $(13,u=1)$ rút lá $10$ thành tổng $23$, và ván bị coi là thua thay cho chuyển sang $(13,u=0)$.
:::

## Mức tính toán hoặc chứng minh

### Bài tập 05.8. Một trạng thái tự chuyển: hai ước lượng từ một lượt

**Mức độ:** tính toán. Mục tiêu học tập 1 của ghi chú bài giảng; mạch 2. Câu (c) và (d) mở rộng mục thứ hai của Nhận xét 05.14.

**Nguồn:** Sutton và Barto (2018), Bài tập 5.5, §5.5, tr. 105.

::: exercise Bài tập 05.8 (Một trạng thái tự chuyển: hai ước lượng từ một lượt)
Một MDP có một trạng thái không kết thúc $s$ và một hành động. Từ $s$, với xác suất $q$ tác tử quay về $s$, với xác suất $1-q$ chuyển sang trạng thái kết thúc, trong đó $0\le q<1$. Mọi chuyển có phần thưởng $+1$; $\gamma=1$. Tác tử quan sát một lượt dài $10$ bước, với lợi tức $10$.

- (a) Tính ước lượng lần ghé đầu tiên và ước lượng mọi lần ghé của $v_\pi(s)$ từ riêng lượt này.
- (b) Tính $v_\pi(s)$ theo $q$ bằng phương trình Bellman kỳ vọng.
- (c) Gọi $T$ là số bước của một lượt và $U$ là tổng các mẫu mọi lần ghé trong lượt đó. Tính $\mathbb E[T]$ và $\mathbb E[U]$ theo $q$, rồi chứng minh $\mathbb E[U]/\mathbb E[T]=v_\pi(s)$.
- (d) Với $q=\tfrac12$, tính kỳ vọng của ước lượng mọi lần ghé từ một lượt, $U/T$, bằng cách cộng chuỗi theo phân phối của $T$. So kết quả với $v_\pi(s)$ và với tỉ số ở (c).
:::

::: hint Gợi ý Bài tập 05.8
Lượt dài $T$ bước ghé $s$ tại $t=0,\dots,T-1$, và $G_t=T-t$. Số bước $T$ có $\Pr(T=m)=q^{m-1}(1-q)$ với $m\ge1$, nên $\mathbb E[T]=\tfrac1{1-q}$ và $\operatorname{Var}(T)=\tfrac q{(1-q)^2}$. Ở (d), dùng $\sum_{m\ge1}mx^m=\tfrac x{(1-x)^2}$ với $\lvert x\rvert<1$.
:::

::: solution Lời giải Bài tập 05.8
**Câu (a).** Lượt ghé $s$ tại $t=0,1,\dots,9$ và kết thúc tại $T=10$; mỗi bước có phần thưởng $1$, nên $G_t=10-t$. Lần ghé đầu tiên cho một mẫu $G_0=10$, nên ước lượng là $10$. Mọi lần ghé cho mười mẫu $10,9,\dots,1$, với trung bình

$$
\frac{10+9+\dots+1}{10}=\frac{55}{10}=5{,}5 .
$$

**Câu (b).** Phương trình Bellman kỳ vọng tại $s$ là $v_\pi(s)=q\bigl(1+v_\pi(s)\bigr)+(1-q)(1+0)=1+q\,v_\pi(s)$, nên

$$
v_\pi(s)=\frac1{1-q}.
$$

**Câu (c).** Mẫu lần ghé đầu tiên của một lượt là $G_0=T$, nên $\mathbb E[T]=\tfrac1{1-q}=v_\pi(s)$, đúng Mệnh đề 05.4 với $k=1$. Tổng các mẫu mọi lần ghé là

$$
U=\sum_{t=0}^{T-1}(T-t)=\frac{T(T+1)}2 .
$$

Với $\mathbb E[T^2]=\operatorname{Var}(T)+(\mathbb E[T])^2=\tfrac{1+q}{(1-q)^2}$,

$$
\begin{aligned}
\mathbb E[U]&=\tfrac12\bigl(\mathbb E[T^2]+\mathbb E[T]\bigr)\\
&=\tfrac12\Bigl(\tfrac{1+q}{(1-q)^2}+\tfrac{1-q}{(1-q)^2}\Bigr)\\
&=\frac1{(1-q)^2}.
\end{aligned}
$$

Do đó $\mathbb E[U]/\mathbb E[T]=\tfrac1{1-q}=v_\pi(s)$. Tỉ số này là giới hạn của ước lượng mọi lần ghé qua nhiều lượt, tổng mọi mẫu chia số mẫu, như trong chứng minh Định lý 05.13 ở mục Đọc thêm.

**Câu (d).** Với $q=\tfrac12$, $\Pr(T=m)=\bigl(\tfrac12\bigr)^m$ và $v_\pi(s)=2$. Ước lượng mọi lần ghé từ một lượt là $U/T=\tfrac{T+1}2$, nên

$$
\begin{aligned}
&\mathbb E\Bigl[\frac{T+1}2\Bigr]\\
&\quad=\tfrac12\sum_{m\ge1}m\bigl(\tfrac12\bigr)^m\\
&\qquad+\tfrac12\sum_{m\ge1}\bigl(\tfrac12\bigr)^m\\
&\quad=\tfrac12\cdot2+\tfrac12\cdot1=\tfrac32 .
\end{aligned}
$$

Kỳ vọng $\tfrac32$ nhỏ hơn $v_\pi(s)=2$, trong khi tỉ số ở (c) bằng đúng $2$. Ước lượng từ một lượt chệch xuống, vì kỳ vọng của tỉ số $U/T$ khác tỉ số $\mathbb E[U]/\mathbb E[T]$ của hai kỳ vọng khi mẫu số $T$ ngẫu nhiên; qua nhiều lượt, ước lượng mọi lần ghé vẫn hội tụ về $v_\pi(s)$ (Định lý 05.13).

**Kiểm tra lại.** Công thức của Nhận xét 05.14 cho $\tfrac12\bigl(\tfrac1{1-q}+1\bigr)=\tfrac12(2+1)=\tfrac32$ tại $q=\tfrac12$, khớp chuỗi ở (d). Cộng chuỗi trực tiếp với $\sum_{m\ge1}m^2\bigl(\tfrac12\bigr)^m=6$ cho $\mathbb E[U]=\tfrac12(6+2)=4=\tfrac1{(1-q)^2}$, khớp (c). Lỗi thường gặp:

- lấy $G_t=10-t-1$ vì quên phần thưởng của chuyển vào trạng thái kết thúc, cho các mẫu $9,\dots,0$ và ước lượng mọi lần ghé $4{,}5$ thay cho $5{,}5$;
- lấy tỉ số $\mathbb E[U]/\mathbb E[T]$ làm kỳ vọng của ước lượng từ một lượt, cho $2$ thay cho $\tfrac32$ tại $q=\tfrac12$, và kết luận sai rằng ước lượng đó không chệch.
:::

### Bài tập 05.9. Monte Carlo lần ghé đầu tiên với trung bình gia tăng

**Mức độ:** tính toán. Mục tiêu học tập 2 của ghi chú bài giảng; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 5.9, §5.6, tr. 109; thủ tục của §5.1, tr. 92.

::: exercise Bài tập 05.9 (Monte Carlo lần ghé đầu tiên với trung bình gia tăng)
Sutton và Barto (2018, §5.1) viết dự đoán Monte Carlo lần ghé đầu tiên với một danh sách lợi tức cho mỗi trạng thái và một vòng duyệt ngược:

1. Khởi tạo $V(s)$ tùy ý và danh sách lợi tức $L(s)\leftarrow$ rỗng, với mọi $s\in\mathcal S$.
2. Với mỗi lượt:
   1. sinh lượt theo $\pi$: $S_0,A_0,R_1,\dots,R_T$; đặt $G\leftarrow0$;
   2. với $t=T-1,T-2,\dots,0$: $G\leftarrow\gamma G+R_{t+1}$; nếu $S_t$ không có trong $S_0,\dots,S_{t-1}$, thêm $G$ vào $L(S_t)$ và đặt $V(S_t)\leftarrow$ trung bình của $L(S_t)$.

- (a) Sửa thủ tục để không giữ danh sách: dùng bộ đếm $N(s)$ và trung bình gia tăng của Mệnh đề 05.6, và cập nhật ngay trong vòng duyệt ngược đang tính $G$. Thuật toán 05.9 của ghi chú dùng hai pha, duyệt ngược để tính mọi lợi tức rồi duyệt xuôi để cập nhật; thủ tục cần viết chỉ có một vòng duyệt ngược.
- (b) So bộ nhớ và số phép tính của hai thủ tục sau $M$ lượt.
- (c) Phép thử "$S_t$ không có trong $S_0,\dots,S_{t-1}$" làm bằng cách dò lại dãy tốn $O(t)$ phép so sánh ở bước $t$. Nêu cách đưa chi phí của phép thử trên cả lượt về $O(T)$.
- (d) Chạy thủ tục ở (a) trên xe đua dưới $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, từ $V=(0;0)$, $N=(0;0)$, với lượt 3 $\mathrm M\xrightarrow{2}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{1}\mathrm N\xrightarrow{-10}\mathrm Q$ rồi lượt 1 $\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{1}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{-10}\mathrm Q$. Ghi từng cập nhật theo thứ tự thực hiện.
:::

::: hint Gợi ý Bài tập 05.9
Theo Mệnh đề 05.6, $V_n(s)=V_{n-1}(s)+\tfrac1n\bigl[g_n(s)-V_{n-1}(s)\bigr]$ chỉ cần trung bình cũ, số mẫu và mẫu mới. Ở (c), một lần duyệt xuôi ghi được thời điểm ghé đầu tiên của mỗi trạng thái trong lượt.
:::

::: solution Lời giải Bài tập 05.9
**Câu (a).** Thay danh sách bằng bộ đếm và cập nhật tại chỗ:

1. Khởi tạo $V(s)\leftarrow0$ và $N(s)\leftarrow0$, với mọi $s\in\mathcal S$.
2. Với mỗi lượt:
   1. sinh lượt theo $\pi$: $S_0,A_0,R_1,\dots,R_T$; đặt $G\leftarrow0$;
   2. với $t=T-1,T-2,\dots,0$: $G\leftarrow\gamma G+R_{t+1}$; nếu $S_t$ không có trong $S_0,\dots,S_{t-1}$: $N(S_t)\leftarrow N(S_t)+1$ rồi $V(S_t)\leftarrow V(S_t)+\tfrac1{N(S_t)}\bigl[G-V(S_t)\bigr]$.

Mỗi lượt đóng góp nhiều nhất một mẫu cho mỗi trạng thái, đúng mẫu mà thủ tục của sách thêm vào $L(S_t)$. Theo Mệnh đề 05.6, sau mẫu thứ $n$ của $s$, giá trị $V(s)$ bằng trung bình của $n$ mẫu đó, tức trung bình của $L(s)$. Hai thủ tục cho cùng bảng sau mọi lượt. Mẫu đầu tiên có $N(s)=1$ và xóa giá trị khởi tạo, nên khởi tạo $V(s)=0$ không ảnh hưởng kết quả.

**Câu (b).** Sau $M$ lượt, mỗi trạng thái có nhiều nhất $M$ mẫu. Thủ tục của sách giữ mọi mẫu: bộ nhớ $O(M\lvert\mathcal S\rvert)$, tăng theo số lượt; tính lại trung bình của danh sách dài $n$ tốn $O(n)$ phép tính, nên cập nhật thứ $n$ của một trạng thái đắt dần. Thủ tục ở (a) giữ hai số cho mỗi trạng thái: bộ nhớ $O(\lvert\mathcal S\rvert)$, cộng $O(T)$ cho lượt đang xử lý; mỗi cập nhật tốn $O(1)$, nên mỗi lượt tốn $O(T)$ cho lợi tức và cập nhật, chưa kể phép thử ở (c).

**Câu (c).** Trước vòng duyệt ngược, duyệt xuôi một lần với $t=0,\dots,T-1$ và ghi thời điểm ghé đầu tiên $\tau(S_t)\leftarrow t$ nếu $S_t$ chưa có trong bảng $\tau$. Trong vòng duyệt ngược, phép thử thành "$\tau(S_t)=t$", một phép so sánh. Với bảng $\tau$ lưu bằng mảng theo chỉ số trạng thái hay bảng băm, mỗi lần ghi và đọc tốn $O(1)$, nên cả lượt tốn $O(T)$. Thuật toán 05.9 của ghi chú làm việc tương đương theo thứ tự khác: tính mọi lợi tức bằng một lần duyệt ngược, rồi duyệt xuôi với tập $\mathcal V$ các trạng thái đã ghé.

**Câu (d).** Lượt 3 có lợi tức $(G_0,G_1,G_2,G_3)=(2,0,-4,-10)$ và thời điểm ghé đầu tiên $\tau(\mathrm M)=0$, $\tau(\mathrm N)=2$. Lượt 1 có lợi tức $(\tfrac74,-\tfrac12,-3,-10)$ và $\tau(\mathrm M)=0$, $\tau(\mathrm N)=1$. Vòng duyệt ngược chỉ cập nhật ở các bước đó:

| Lượt | $t$ | $S_t$ | $G$ | $N(S_t)$ | $V(S_t)$ mới |
| --- | ---: | --- | ---: | ---: | --- |
| 3 | $2$ | $\mathrm N$ | $-4$ | $1$ | $0+1\cdot(-4-0)=-4$ |
| 3 | $0$ | $\mathrm M$ | $2$ | $1$ | $0+1\cdot(2-0)=2$ |
| 1 | $1$ | $\mathrm N$ | $-\tfrac12$ | $2$ | $-4+\tfrac12(-\tfrac12+4)=-\tfrac94$ |
| 1 | $0$ | $\mathrm M$ | $\tfrac74$ | $2$ | $2+\tfrac12(\tfrac74-2)=\tfrac{15}8$ |

Các bước $t=1,3$ của lượt 3 và $t=2,3$ của lượt 1 tính $G$ nhưng không cập nhật. Bảng cuối là $V=(\tfrac{15}8;-\tfrac94)$, $N=(2;2)$.

**Kiểm tra lại.** Thủ tục của sách cho $L(\mathrm M)=(2,\tfrac74)$ và $L(\mathrm N)=(-4,-\tfrac12)$, với trung bình $\tfrac{15}8$ và $-\tfrac94$, khớp (d). Thứ tự cập nhật trong lượt khác thứ tự của Thuật toán 05.9 nhưng không đổi kết quả, vì mỗi trạng thái được cập nhật nhiều nhất một lần mỗi lượt. Lỗi thường gặp:

- thử "$S_t$ không có trong $S_{t+1},\dots,S_{T-1}$", tức lấy lần ghé cuối thay cho lần ghé đầu tiên: mẫu Mát là $0$ và $-3$, mẫu Nóng là $-10$ và $-10$, bảng thành $(-\tfrac32;-10)$;
- chia cho $N(S_t)+1$ sau khi đã tăng bộ đếm: sau lượt 3, $V(\mathrm M)=\tfrac22=1$ thay cho $2$.
:::

### Bài tập 05.10. Trọng số của các mẫu khi bước học thay đổi

**Mức độ:** chứng minh. Mục tiêu học tập 2 của ghi chú bài giảng; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 2.4, §2.5, tr. 33.

::: exercise Bài tập 05.10 (Trọng số của các mẫu khi bước học thay đổi)
Với $n\ge1$, một ước lượng được cập nhật theo quy tắc

$$
V_n=V_{n-1}+\alpha_n\bigl[g_n-V_{n-1}\bigr],
$$

với giá trị khởi tạo $V_0$, các mẫu $g_1,g_2,\dots$ và bước học $\alpha_n\in(0,1]$. Khi $\alpha_n=\alpha$ là hằng số, Mệnh đề 05.8 của ghi chú cho

$$
\begin{aligned}
V_n&=(1-\alpha)^nV_0\\
&\quad+\sum_{i=1}^n\alpha(1-\alpha)^{n-i}g_i .
\end{aligned}
$$

- (a) Với dãy $\alpha_n$ tùy ý, viết $V_n$ thành tổng có trọng số của $V_0,g_1,\dots,g_n$, và chứng minh công thức.
- (b) Kiểm tra rằng công thức ở (a) cho lại Mệnh đề 05.8 khi $\alpha_n=\alpha$, và cho trung bình mẫu $\tfrac1n\sum_{i=1}^ng_i$ của Định nghĩa 05.5 khi $\alpha_n=1/n$.
- (c) Chứng minh tổng các trọng số ở (a) bằng $1$ và mọi trọng số không âm.
- (d) Với lịch $\alpha_n=\tfrac2{n+1}$, tính các trọng số theo $n$ và $i$. Áp dụng cho ba mẫu lần ghé đầu tiên tại Mát của xe đua, $g_1=\tfrac74$, $g_2=-\tfrac12$, $g_3=2$ (lượt 1, 2, 3), từ $V_0=0$.
:::

::: hint Gợi ý Bài tập 05.10
Viết quy tắc thành $V_n=(1-\alpha_n)V_{n-1}+\alpha_ng_n$ rồi quy nạp theo $n$. Quy ước tích rỗng bằng $1$. Ở (d), $1-\alpha_k=\tfrac{k-1}{k+1}$, và tích các thừa số này rút gọn được.
:::

::: solution Lời giải Bài tập 05.10
**Câu (a).** Ta chứng minh với mọi $n\ge1$,

$$
V_n=w_0^{(n)}V_0+\sum_{i=1}^nw_i^{(n)}g_i ,
$$

với các trọng số

$$
\begin{aligned}
w_0^{(n)}&=\prod_{k=1}^n(1-\alpha_k),\\
w_i^{(n)}&=\alpha_i\prod_{k=i+1}^n(1-\alpha_k),
\end{aligned}
$$

trong đó tích rỗng (khi $i=n$) bằng $1$.

*Cơ sở $n=1$.* $V_1=(1-\alpha_1)V_0+\alpha_1g_1$, tức $w_0^{(1)}=1-\alpha_1$ và $w_1^{(1)}=\alpha_1$.

*Bước quy nạp.* Giả sử công thức đúng với $n$. Thế vào $V_{n+1}=(1-\alpha_{n+1})V_n+\alpha_{n+1}g_{n+1}$: mỗi trọng số $w_0^{(n)},\dots,w_n^{(n)}$ nhân thêm thừa số $1-\alpha_{n+1}$, nên tích trong đó kéo dài tới $k=n+1$ và cho đúng $w_0^{(n+1)},\dots,w_n^{(n+1)}$; mẫu mới $g_{n+1}$ nhận trọng số $\alpha_{n+1}=w_{n+1}^{(n+1)}$. Vậy công thức đúng với $n+1$.

**Câu (b).** Khi $\alpha_k=\alpha$, $\prod_{k=1}^n(1-\alpha)=(1-\alpha)^n$ và $\alpha\prod_{k=i+1}^n(1-\alpha)=\alpha(1-\alpha)^{n-i}$, đúng Mệnh đề 05.8. Khi $\alpha_k=1/k$, thừa số $k=1$ bằng $1-1=0$, nên $V_0$ có trọng số $0$; với mẫu $g_i$,

$$
\frac1i\prod_{k=i+1}^n\frac{k-1}k=\frac1i\cdot\frac in=\frac1n ,
$$

nên $V_n=\tfrac1n\sum_{i=1}^ng_i$, đúng trung bình mẫu của Định nghĩa 05.5.

**Câu (c).** Lấy $V_0=1$ và $g_i=1$ với mọi $i$: quy tắc cho $V_n=V_{n-1}+\alpha_n(1-V_{n-1})$, nên từ $V_0=1$ ta có $V_n=1$ với mọi $n$. Thế vào công thức ở (a), vế phải là tổng các trọng số, nên tổng này bằng $1$. Vì $\alpha_k\in(0,1]$, mọi thừa số $\alpha_i$ và $1-\alpha_k$ không âm, nên mọi trọng số không âm, và $V_n$ là một trung bình có trọng số của $V_0,g_1,\dots,g_n$.

**Câu (d).** Với $\alpha_k=\tfrac2{k+1}$, $1-\alpha_1=0$, nên $w_0^{(n)}=0$. Với $1\le i\le n$, tích các thừa số $\tfrac{k-1}{k+1}$ có tử số $i,i+1,\dots,n-1$ và mẫu số $i+2,\dots,n+1$, nên

$$
\begin{aligned}
w_i^{(n)}&=\frac2{i+1}\cdot\frac{i(i+1)}{n(n+1)}\\
&=\frac{2i}{n(n+1)} .
\end{aligned}
$$

Trọng số tăng tuyến tính theo thứ tự mẫu: lịch này cho mẫu mới trọng số lớn hơn mẫu cũ, nhưng không bỏ mẫu cũ nhanh như bước hằng. Với $n=3$, các trọng số là $\tfrac16,\tfrac13,\tfrac12$, có tổng $1$, và

$$
\begin{aligned}
V_3&=\tfrac16\cdot\tfrac74+\tfrac13\cdot\bigl(-\tfrac12\bigr)+\tfrac12\cdot2\\
&=\tfrac7{24}-\tfrac4{24}+\tfrac{24}{24}=\tfrac98 .
\end{aligned}
$$

**Kiểm tra lại.** Chạy trực tiếp quy tắc với $\alpha_1=1$, $\alpha_2=\tfrac23$, $\alpha_3=\tfrac12$: $V_1=0+1\cdot(\tfrac74-0)=\tfrac74$; $V_2=\tfrac74+\tfrac23(-\tfrac12-\tfrac74)=\tfrac74-\tfrac32=\tfrac14$; $V_3=\tfrac14+\tfrac12(2-\tfrac14)=\tfrac98$, khớp (d). Với $\alpha_n=1/n$, cùng ba mẫu cho $\tfrac{13}{12}$, như Bài tập 05.2. Lỗi thường gặp:

- bắt đầu tích tại $k=i$ thay cho $k=i+1$, làm trọng số của mẫu cuối thành $\alpha_n(1-\alpha_n)$ thay cho $\alpha_n$; với lịch ở (d), trọng số của $g_3$ thành $\tfrac14$ thay cho $\tfrac12$;
- dùng $\alpha_n$ thay cho $\alpha_i$ ở thừa số đầu của $w_i^{(n)}$: với lịch ở (d), các trọng số thành $\tfrac1{12},\tfrac14,\tfrac12$, có tổng $\tfrac56\ne1$.
:::

### Bài tập 05.11. Lượt đầu tiên của TD(0) trên dãy ô ngẫu nhiên

**Mức độ:** tính toán. Mục tiêu học tập 3 của ghi chú bài giảng; mạch 3.

**Nguồn:** Sutton và Barto (2018), Bài tập 6.3, §6.2, tr. 126; dữ kiện của Ví dụ 6.2, tr. 125.

::: exercise Bài tập 05.11 (Lượt đầu tiên của TD(0) trên dãy ô ngẫu nhiên)
Dãy ô ngẫu nhiên có năm trạng thái không kết thúc $\mathrm A,\mathrm B,\mathrm C,\mathrm D,\mathrm E$ từ trái sang phải, một trạng thái kết thúc bên trái $\mathrm A$ và một bên phải $\mathrm E$. Mọi lượt bắt đầu ở $\mathrm C$; mỗi bước sang trái hoặc sang phải một ô với xác suất $\tfrac12$. Phần thưởng $+1$ khi lượt kết thúc bên phải, $0$ cho mọi chuyển khác; $\gamma=1$. TD(0) dùng bước hằng $\alpha=0{,}1$, bảng khởi tạo $V(s)=0{,}5$ tại mọi trạng thái không kết thúc. Sau lượt đầu tiên, chỉ $V(\mathrm A)$ thay đổi.

- (a) Giải thích vì sao, từ bảng khởi tạo này, sau lượt đầu tiên có đúng một phần tử của bảng thay đổi.
- (b) Xác định lượt đầu tiên đã kết thúc ở phía nào, bằng chuyển nào.
- (c) Tính chính xác lượng thay đổi của $V(\mathrm A)$.
- (d) Chạy Monte Carlo lần ghé đầu tiên, bước hằng $\alpha=0{,}1$, từ cùng bảng khởi tạo trên cùng lượt. Xác định những phần tử chắc chắn thay đổi, những phần tử có thể thay đổi tùy đường đi của lượt, và lượng thay đổi.
:::

::: hint Gợi ý Bài tập 05.11
Tính sai số TD của một chuyển giữa hai trạng thái không kết thúc khi mọi giá trị đều bằng $0{,}5$, rồi của hai loại chuyển vào trạng thái kết thúc, với giá trị tiếp nối bằng $0$.
:::

::: solution Lời giải Bài tập 05.11
**Câu (a).** Khi mọi trạng thái không kết thúc có $V=0{,}5$, một chuyển giữa hai trạng thái không kết thúc có $\delta_t=0+1\cdot0{,}5-0{,}5=0$, nên cập nhật không đổi phần tử nào, và bảng vẫn bằng $0{,}5$ ở mọi trạng thái cho tới chuyển cuối của lượt. Chuyển cuối là chuyển vào trạng thái kết thúc, với giá trị tiếp nối $0$ (Nhận xét 05.19):

- từ $\mathrm E$ sang bên phải: $\delta_t=1+0-0{,}5=0{,}5$, chỉ $V(\mathrm E)$ đổi;
- từ $\mathrm A$ sang bên trái: $\delta_t=0+0-0{,}5=-0{,}5$, chỉ $V(\mathrm A)$ đổi.

Do đó đúng một phần tử đổi sau lượt đầu, phần tử của trạng thái đứng ngay trước trạng thái kết thúc.

**Câu (b).** Phần tử đổi là $V(\mathrm A)$, nên theo (a), lượt đầu tiên kết thúc bên trái, bằng chuyển từ $\mathrm A$ vào trạng thái kết thúc, với lợi tức $0$.

**Câu (c).** $V(\mathrm A)$ thay đổi $\alpha\,\delta_t=0{,}1\cdot(-0{,}5)=-0{,}05$, từ $0{,}5$ xuống $0{,}45$.

**Câu (d).** Lượt kết thúc bên trái nên mọi lợi tức của lượt bằng $0$. Monte Carlo lần ghé đầu tiên cập nhật mỗi trạng thái đã ghé đúng một lần: $V(s)\leftarrow0{,}5+0{,}1\cdot(0-0{,}5)=0{,}45$. Lượt đi từ $\mathrm C$ tới bên trái nên chắc chắn đã ghé $\mathrm C$, $\mathrm B$, $\mathrm A$, và ba phần tử này giảm $0{,}05$; $\mathrm D$ và $\mathrm E$ cũng giảm $0{,}05$ nếu lượt có ghé, và giữ $0{,}5$ nếu không. TD(0) đưa kết quả cuối lượt về trạng thái đứng ngay trước trạng thái kết thúc, còn Monte Carlo đưa nó tới mọi trạng thái đã ghé.

**Kiểm tra lại.** Lượt $\mathrm C,\mathrm D,\mathrm C,\mathrm B,\mathrm A,\mathrm B,\mathrm A$ rồi kết thúc bên trái có sáu chuyển giữa hai trạng thái không kết thúc, mỗi chuyển với $\delta_t=0$, và một chuyển cuối với $\delta_t=-0{,}5$; bảng sau lượt chỉ khác bảng đầu ở $V(\mathrm A)=0{,}45$. Lỗi thường gặp: lấy giá trị tiếp nối của trạng thái kết thúc bằng $0{,}5$, cho $\delta_t=0$ ở chuyển cuối và kết luận không phần tử nào đổi; hoặc cộng phần thưởng $+1$ cho lượt kết thúc bên trái, cho $V(\mathrm A)=0{,}55$.
:::

### Bài tập 05.12. Sai số Monte Carlo và sai số TD khi bảng thay đổi trong lượt

**Mức độ:** chứng minh. Mục tiêu học tập 3 của ghi chú bài giảng; mạch 3.

**Nguồn:** Sutton và Barto (2018), Bài tập 6.1, §6.1, tr. 121.

::: exercise Bài tập 05.12 (Sai số Monte Carlo và sai số TD khi bảng thay đổi trong lượt)
Xét một lượt kết thúc tại $T$. Gọi $V_t$ là bảng dùng tại bước $t$, cả trong sai số TD

$$
\delta_t=R_{t+1}+\gamma V_t(S_{t+1})-V_t(S_t)
$$

lẫn trong cập nhật TD(0) ở bước $t$, với $V_t=0$ tại trạng thái kết thúc. Khi bảng giữ cố định trong cả lượt, $V_t=V$ với mọi $t$, Mệnh đề 05.17 cho

$$
G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k .
$$

- (a) Khi bảng thay đổi trong lượt, làm lại phép biến đổi trên để tìm lượng phải cộng thêm vào tổng các sai số TD cho bằng sai số Monte Carlo $G_t-V_t(S_t)$.
- (b) Với TD(0) dạng bảng, cập nhật ở bước $k$ là $V_{k+1}(S_k)=V_k(S_k)+\alpha\,\delta_k$ và $V_{k+1}(s)=V_k(s)$ với $s\ne S_k$. Chứng minh rằng các số hạng của lượng thêm ở (a) chỉ có thể khác $0$ tại các tự chuyển $S_{k+1}=S_k$, và viết lượng đó theo $\alpha$, $\delta_k$.
- (c) Trên xe đua dưới $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, chạy TD(0) với $\alpha=\tfrac12$ từ $V_0=(0;0)$ trên lượt 3 $\mathrm M\xrightarrow{2}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{1}\mathrm N\xrightarrow{-10}\mathrm Q$, lượt có hai tự chuyển. Tính $G_0$ và $\delta_0,\dots,\delta_3$, rồi kiểm đẳng thức ở (b) tại $t=0$.
:::

::: hint Gợi ý Bài tập 05.12
Trong bước $G_t-V_t(S_t)=\delta_t+\gamma\bigl[G_{t+1}-V_t(S_{t+1})\bigr]$, cộng và trừ $\gamma V_{t+1}(S_{t+1})$ để có sai số Monte Carlo ở bước $t+1$.
:::

::: solution Lời giải Bài tập 05.12
**Câu (a).** Đặt $e_t=G_t-V_t(S_t)$ là sai số Monte Carlo và $c_k=V_{k+1}(S_{k+1})-V_k(S_{k+1})$ là thay đổi của giá trị tại $S_{k+1}$ do cập nhật ở bước $k$. Với $t<T$, theo $G_t=R_{t+1}+\gamma G_{t+1}$ và định nghĩa của $\delta_t$,

$$
\begin{aligned}
e_t&=R_{t+1}+\gamma G_{t+1}-V_t(S_t)\\
&=\delta_t+\gamma\bigl[G_{t+1}-V_t(S_{t+1})\bigr]\\
&=\delta_t+\gamma c_t+\gamma e_{t+1}.
\end{aligned}
$$

Đẳng thức thứ hai cộng và trừ $\gamma V_t(S_{t+1})$; đẳng thức thứ ba cộng và trừ $\gamma V_{t+1}(S_{t+1})$. Lặp truy hồi từ $t$ tới $T-1$, với $e_T=G_T-V_T(S_T)=0$:

$$
\begin{aligned}
G_t-V_t(S_t)&=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k\\
&\quad+\sum_{k=t}^{T-1}\gamma^{k-t+1}c_k .
\end{aligned}
$$

Lượng phải cộng thêm là tổng thứ hai. Số hạng $k=T-1$ của nó bằng $0$, vì $S_T$ là trạng thái kết thúc và mọi bảng bằng $0$ tại đó. Khi bảng không đổi, mọi $c_k=0$, và ta được lại Mệnh đề 05.17.

**Câu (b).** Cập nhật ở bước $k$ chỉ đổi phần tử $S_k$. Nếu $S_{k+1}\ne S_k$ thì $V_{k+1}(S_{k+1})=V_k(S_{k+1})$ và $c_k=0$. Nếu $S_{k+1}=S_k$ thì $c_k=V_{k+1}(S_k)-V_k(S_k)=\alpha\,\delta_k$. Gọi $K$ là tập các $k$ với $t\le k\le T-1$ và $S_{k+1}=S_k$. Do đó

$$
\begin{aligned}
&G_t-V_t(S_t)\\
&\quad=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k\\
&\qquad+\alpha\sum_{k\in K}\gamma^{k-t+1}\delta_k .
\end{aligned}
$$

Trên một lượt không có tự chuyển, tổng thứ hai bằng $0$, nên sai số Monte Carlo $G_t-V_t(S_t)$ bằng tổng chiết khấu của các sai số TD, mỗi sai số tính với bảng $V_k$ tại bước của nó. Khi lượt có tự chuyển, tổng thứ hai nói chung khác $0$, và đẳng thức của Mệnh đề 05.17 chỉ còn gần đúng, như ghi chú nêu sau Mệnh đề 05.17; phần sai lệch là $\alpha$ nhân một tổng chiết khấu các $\delta_k$, nên nhỏ khi $\alpha$ nhỏ.

**Câu (c).** Lượt 3 có $(R_1,R_2,R_3,R_4)=(2,2,1,-10)$ và $G_0=2+\tfrac12\bigl(2+\tfrac12(1+\tfrac12\cdot(-10))\bigr)=2$. Các sai số TD, mỗi sai số đọc bảng ngay trước cập nhật của nó:

| $t$ | Chuyển | $\delta_t$ | Giá trị mới |
| ---: | --- | --- | --- |
| $0$ | $\mathrm M\to\mathrm M$ | $2+\tfrac12\cdot0-0=2$ | $V(\mathrm M)=0+\tfrac12\cdot2=1$ |
| $1$ | $\mathrm M\to\mathrm N$ | $2+\tfrac12\cdot0-1=1$ | $V(\mathrm M)=1+\tfrac12\cdot1=\tfrac32$ |
| $2$ | $\mathrm N\to\mathrm N$ | $1+\tfrac12\cdot0-0=1$ | $V(\mathrm N)=0+\tfrac12\cdot1=\tfrac12$ |
| $3$ | $\mathrm N\to\mathrm Q$ | $-10+0-\tfrac12=-\tfrac{21}2$ | $V(\mathrm N)=\tfrac12+\tfrac12\cdot(-\tfrac{21}2)=-\tfrac{19}4$ |

Tổng chiết khấu các sai số TD là $2+\tfrac12\cdot1+\tfrac14\cdot1+\tfrac18\cdot(-\tfrac{21}2)=\tfrac{23}{16}$. Lượt có hai tự chuyển, ở $k=0$ và $k=2$, nên $K=\{0,2\}$ và lượng thêm là

$$
\begin{aligned}
&\alpha\gamma\,\delta_0+\alpha\gamma^3\delta_2\\
&\quad=\tfrac12\cdot\tfrac12\cdot2+\tfrac12\cdot\tfrac18\cdot1\\
&\quad=\tfrac12+\tfrac1{16}=\tfrac9{16}.
\end{aligned}
$$

Vế phải là $\tfrac{23}{16}+\tfrac9{16}=2$, bằng $G_0-V_0(\mathrm M)=2-0$.

**Kiểm tra lại.** Lượt 1 $\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{1}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{-10}\mathrm Q$ không có tự chuyển. Từ cùng bảng đầu, Ví dụ 05.10 của ghi chú cho $\delta=(2,\tfrac32,\tfrac{11}8,-\tfrac{43}4)$, với tổng chiết khấu $2+\tfrac34+\tfrac{11}{32}-\tfrac{43}{32}=\tfrac74=G_0$: lượng thêm bằng $0$, như (b) dự báo. Lỗi thường gặp:

- đồng nhất $V_t(S_{t+1})$ với $V_{t+1}(S_{t+1})$ khi rút gọn tổng, như khi bảng cố định: số hạng hiệu chỉnh ở tự chuyển mất, và ở (c) vế phải thành $\tfrac{23}{16}\ne2$;
- định nghĩa $c_k=V_k(S_{k+1})-V_{k+1}(S_{k+1})$, ngược dấu: lượng thêm thành $-\tfrac9{16}$, và ở (c) vế phải thành $\tfrac{14}{16}=\tfrac78\ne2$.
:::

### Bài tập 05.13. Giá trị thật, độ chệch và phương sai trên dãy ô ngẫu nhiên

**Mức độ:** tính toán. Mục tiêu học tập 4 của ghi chú bài giảng; mạch 3.

**Nguồn:** Sutton và Barto (2018), Bài tập 6.6, §6.2, tr. 126; dữ kiện của Ví dụ 6.2, tr. 125.

::: exercise Bài tập 05.13 (Giá trị thật, độ chệch và phương sai trên dãy ô ngẫu nhiên)
Dãy ô ngẫu nhiên có năm trạng thái không kết thúc $\mathrm A,\mathrm B,\mathrm C,\mathrm D,\mathrm E$ từ trái sang phải, một trạng thái kết thúc bên trái $\mathrm A$ và một bên phải $\mathrm E$. Mọi lượt bắt đầu ở $\mathrm C$; mỗi bước sang trái hoặc sang phải một ô với xác suất $\tfrac12$. Phần thưởng $+1$ khi lượt kết thúc bên phải, $0$ cho mọi chuyển khác; $\gamma=1$. Sutton và Barto nêu giá trị thật $v_\pi(\mathrm A),\dots,v_\pi(\mathrm E)=\tfrac16,\tfrac26,\tfrac36,\tfrac46,\tfrac56$.

- (a) Mô tả ít nhất hai cách tính các giá trị này.
- (b) Xác định cách nào cho đúng các phân số trên sau hữu hạn phép tính và cách nào chỉ cho giá trị xấp xỉ.
- (c) Giữ cố định bảng $V(s)=0{,}5$ tại mọi trạng thái không kết thúc. Tính độ chệch của mục tiêu TD tại $\mathrm A$ và tại $\mathrm C$ bằng Mệnh đề 05.20(b).
- (d) Tính $\operatorname{Var}(G_t\mid S_t=\mathrm C)$ và $\operatorname{Var}(Y^*_t\mid S_t=\mathrm C)$, rồi kiểm Định lý 05.21.
:::

::: hint Gợi ý Bài tập 05.13
Với $\gamma=1$ và phần thưởng khác $0$ duy nhất là $+1$ khi kết thúc bên phải, lợi tức bằng $1$ hoặc $0$. Ở (c), trạng thái kết thúc có $V=v_\pi=0$.
:::

::: solution Lời giải Bài tập 05.13
**Câu (a).** *Cách thứ nhất: giải hệ Bellman kỳ vọng* (Định lý 03.5). Với $v_\pi$ viết gọn là $v$,

$$
\begin{aligned}
v(\mathrm A)&=\tfrac12\cdot0+\tfrac12v(\mathrm B),\\
v(s)&=\tfrac12v(s^-)+\tfrac12v(s^+),\\
v(\mathrm E)&=\tfrac12v(\mathrm D)+\tfrac12(1+0),
\end{aligned}
$$

trong đó dòng giữa ứng với $s=\mathrm B,\mathrm C,\mathrm D$, và $s^-$, $s^+$ là ô bên trái và bên phải của $s$. Đánh số trạng thái kết thúc trái là $0$, $\mathrm A,\dots,\mathrm E$ là $1,\dots,5$, trạng thái kết thúc phải là $6$, và đặt hai số phụ $u_0=0$, $u_6=1$; $u_6$ gộp phần thưởng $+1$ của chuyển vào trạng thái kết thúc phải, còn giá trị của trạng thái kết thúc vẫn bằng $0$. Hệ trở thành $u_j=\tfrac12(u_{j-1}+u_{j+1})$ với $j=1,\dots,5$, nên $u_{j+1}-u_j$ không đổi theo $j$ và $u_j=j/6$.

*Cách thứ hai: xác suất kết thúc bên phải.* Vì $\gamma=1$ và phần thưởng khác $0$ duy nhất là $+1$ khi kết thúc bên phải, $G_t$ bằng $1$ khi lượt kết thúc bên phải và $0$ khi kết thúc bên trái, nên $v_\pi(s)$ là xác suất kết thúc bên phải khi xuất phát từ $s$. Tách theo bước đầu, xác suất này thỏa cùng hệ $u_j=\tfrac12(u_{j-1}+u_{j+1})$ với $u_0=0$, $u_6=1$.

*Cách thứ ba: đánh giá chính sách lặp* $V\leftarrow T_\pi V$ (Thuật toán 04.8) từ một bảng bất kỳ. *Cách thứ tư: Monte Carlo*, lấy trung bình lợi tức của nhiều lượt mô phỏng (Thuật toán 05.9).

**Câu (b).** Hai cách đầu giải đúng một hệ tuyến tính năm ẩn, nên cho chính xác $j/6$ sau hữu hạn phép tính. Đánh giá chính sách lặp cho giá trị xấp xỉ sau mỗi số lượt quét hữu hạn, và hội tụ về $j/6$: với $\gamma=1$, $T_\pi$ không co với hệ số $\gamma$, nhưng từ mọi trạng thái lượt kết thúc trong $3$ bước với xác suất ít nhất $\tfrac18$, nên $T_\pi^3$ co theo chuẩn cực đại (mục Đọc thêm, sau Bổ đề 05.29). Monte Carlo cho một trung bình mẫu, có độ lệch chuẩn $\sigma(s)/\sqrt n$ sau $n$ mẫu (Định lý 05.12). Các phân số đúng $\tfrac16,\dots,\tfrac56$ vì vậy đến từ hai cách đầu.

**Câu (c).** Theo Mệnh đề 05.20(b) với $\gamma=1$, độ chệch tại $s$ là $\mathbb E_\pi\bigl[V(S_{t+1})-v_\pi(S_{t+1})\mid S_t=s\bigr]$. Từ $\mathrm A$, trạng thái kế tiếp là trạng thái kết thúc trái, với hiệu $0-0=0$, hoặc $\mathrm B$, với hiệu $0{,}5-\tfrac26=\tfrac16$:

$$
\tfrac12\cdot0+\tfrac12\cdot\tfrac16=\tfrac1{12}.
$$

Từ $\mathrm C$, trạng thái kế tiếp là $\mathrm B$, với hiệu $\tfrac16$, hoặc $\mathrm D$, với hiệu $0{,}5-\tfrac46=-\tfrac16$:

$$
\tfrac12\cdot\tfrac16+\tfrac12\cdot\bigl(-\tfrac16\bigr)=0 .
$$

Tại $\mathrm C$, độ lệch của bảng ở hai trạng thái kế tiếp bù trừ nhau trong kỳ vọng, nên mục tiêu TD không chệch dù $V\ne v_\pi$ ở cả $\mathrm B$ và $\mathrm D$. Điều kiện $V=v_\pi$ của Mệnh đề 05.20(d) là điều kiện đủ, không cần.

**Câu (d).** Từ $\mathrm C$, $G_t\in\{0,1\}$ với $\Pr(G_t=1)=v_\pi(\mathrm C)=\tfrac12$, nên $\operatorname{Var}(G_t\mid S_t=\mathrm C)=\tfrac12\cdot\tfrac12=\tfrac14$. Mục tiêu lý tưởng là $Y^*_t=0+v_\pi(S_{t+1})$, bằng $\tfrac26$ hoặc $\tfrac46$ với xác suất $\tfrac12$ mỗi giá trị, có kỳ vọng $\tfrac12$, nên

$$
\begin{aligned}
&\operatorname{Var}(Y^*_t\mid S_t=\mathrm C)\\
&\quad=\tfrac12\bigl(\tfrac26-\tfrac12\bigr)^2+\tfrac12\bigl(\tfrac46-\tfrac12\bigr)^2\\
&\quad=\tfrac1{36}.
\end{aligned}
$$

Ta có $\tfrac1{36}\le\tfrac14$, khớp bất đẳng thức của Định lý 05.21.

**Kiểm tra lại.** Định lý 05.21 còn cho hiệu đúng: $\operatorname{Var}(G_t\mid\mathrm C)-\operatorname{Var}(Y^*_t\mid\mathrm C)=\gamma^2\,\mathbb E\bigl[\operatorname{Var}(G_{t+1}\mid S_{t+1})\bigm|S_t=\mathrm C\bigr]$. Lợi tức từ $\mathrm B$ là biến $0$–$1$ với xác suất $\tfrac13$, phương sai $\tfrac13\cdot\tfrac23=\tfrac29$; từ $\mathrm D$ cũng $\tfrac29$. Vế phải là $\tfrac29$, và vế trái là $\tfrac14-\tfrac1{36}=\tfrac29$. Lỗi thường gặp:

- quên trạng thái kết thúc trái khi tính độ chệch tại $\mathrm A$, chỉ lấy hiệu ở $\mathrm B$, cho $\tfrac16$ thay cho $\tfrac1{12}$;
- quên phần thưởng $+1$ trong phương trình của $\mathrm E$, cho $v(\mathrm E)=\tfrac12v(\mathrm D)$ và nghiệm $v\equiv0$.
:::

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 05.14. Lái xe về nhà từ tòa nhà mới

**Mức độ:** vận dụng. Mục tiêu học tập 4 của ghi chú bài giảng; mạch 3.

**Nguồn:** Sutton và Barto (2018), Bài tập 6.2, §6.1, tr. 123; dữ kiện của Ví dụ 6.1, tr. 122.

::: exercise Bài tập 05.14 (Lái xe về nhà từ tòa nhà mới)
Mỗi ngày một người lái xe từ nơi làm việc về nhà và dự đoán thời gian còn lại. Trạng thái là một mốc của chuyến đi; phần thưởng là số phút của chặng từ mốc này tới mốc kế tiếp; $\gamma=1$, nên lợi tức tại một trạng thái là thời gian thực tế còn lại, và giá trị là thời gian còn lại kỳ vọng. Một chuyến đi ghi lại như sau, với $V$ là dự đoán thời gian còn lại tại mỗi trạng thái:

| Trạng thái | Thời gian đã đi (phút) | $V$: dự đoán thời gian còn lại (phút) |
| --- | ---: | ---: |
| rời văn phòng | $0$ | $30$ |
| tới xe, trời mưa | $5$ | $35$ |
| ra khỏi đường cao tốc | $20$ | $15$ |
| đường phụ, sau xe tải | $30$ | $10$ |
| vào phố nhà | $40$ | $3$ |
| về tới nhà | $43$ | $0$ |

- (a) Giữ cố định các dự đoán trong bảng. Tính sai số Monte Carlo $G_t-V(S_t)$ và sai số TD $\delta_t$ tại năm trạng thái không kết thúc, rồi kiểm Mệnh đề 05.17 tại $t=0$.
- (b) Người này đã lái xe về nhà rất nhiều lần, rồi chuyển tới một tòa nhà mới với bãi đỗ xe mới, nhưng vẫn vào đường cao tốc ở chỗ cũ, và bắt đầu học dự đoán cho tòa nhà mới. Giải thích vì sao, ít nhất lúc đầu, cập nhật TD cho các trạng thái mới, xét trung bình, tốt hơn cập nhật Monte Carlo. Nêu giả thiết của lập luận.
- (c) Xét tình huống ban đầu, khi chưa chuyển chỗ làm. Lấy sai số bình phương trung bình của mục tiêu so với $v_\pi(s)$ làm tiêu chí, và nêu điều kiện để mục tiêu TD cũng tốt hơn mục tiêu Monte Carlo ở đó.
:::

::: hint Gợi ý Bài tập 05.14
Ở (a), các phần thưởng là độ dài các chặng, $5,15,10,10,3$. Ở (b), so độ chệch và phương sai của hai mục tiêu tại một trạng thái mới mà trạng thái kế tiếp đã có ước lượng tốt (Mệnh đề 05.20, Định lý 05.21). Ở (c), với một mục tiêu $Y$ và $v=v_\pi(s)$, $\mathbb E[(Y-v)^2]=(\mathbb E[Y]-v)^2+\operatorname{Var}(Y)$.
:::

::: solution Lời giải Bài tập 05.14
**Câu (a).** Phần thưởng của năm chuyển là $(R_1,\dots,R_5)=(5,15,10,10,3)$, nên lợi tức là $(G_0,\dots,G_4)=(43,38,23,13,3)$. Với $V=(30,35,15,10,3)$ và $V=0$ tại "về tới nhà":

| $t$ | Trạng thái | $G_t-V(S_t)$ | $\delta_t=R_{t+1}+V(S_{t+1})-V(S_t)$ |
| ---: | --- | --- | --- |
| $0$ | rời văn phòng | $43-30=13$ | $5+35-30=10$ |
| $1$ | tới xe, trời mưa | $38-35=3$ | $15+15-35=-5$ |
| $2$ | ra khỏi đường cao tốc | $23-15=8$ | $10+10-15=5$ |
| $3$ | đường phụ, sau xe tải | $13-10=3$ | $10+3-10=3$ |
| $4$ | vào phố nhà | $3-3=0$ | $3+0-3=0$ |

Tại $t=0$: $10-5+5+3+0=13=G_0-V(S_0)$, đúng Mệnh đề 05.17 với $\gamma=1$.

**Câu (b).** Giả thiết: trạng thái có tính Markov, tức thời gian còn lại kỳ vọng từ chỗ vào đường cao tốc không phụ thuộc người lái xuất phát từ tòa nhà nào. Khi đó các trạng thái từ chỗ vào đường cao tốc trở đi là trạng thái cũ, đã được học qua nhiều chuyến, nên $V$ tại đó gần $v_\pi$. Xét một trạng thái mới $s$ mà trạng thái kế tiếp $s'$ là trạng thái cũ:

- mục tiêu TD là $R_{t+1}+V(s')$; theo Mệnh đề 05.20(b), độ chệch của nó là $\mathbb E_\pi[V(S_{t+1})-v_\pi(S_{t+1})\mid S_t=s]$, gần $0$ vì $V$ gần $v_\pi$ ở trạng thái kế tiếp, và bằng $0$ khi $V=v_\pi$ ở mọi trạng thái kế tiếp; dao động của nó chỉ đến từ chặng đầu, như mục tiêu lý tưởng $Y^*_t$;
- mục tiêu Monte Carlo là thời gian thực tế còn lại $G_t$, không chệch nhưng chịu thêm dao động của mọi chặng sau (mưa, xe tải); theo Định lý 05.21, $\operatorname{Var}(Y^*_t\mid S_t=s)\le\operatorname{Var}(G_t\mid S_t=s)$.

Hai mục tiêu có kỳ vọng gần nhau, còn mục tiêu TD dao động ít hơn, nên với cùng bước học, cập nhật TD đưa $V(s)$ về gần $v_\pi(s)$ hơn cập nhật Monte Carlo, xét trung bình. Cập nhật TD còn có ngay sau chặng đầu, không phải chờ về tới nhà.

**Câu (c).** Điều tương tự xảy ra tại những trạng thái mà ước lượng ở trạng thái kế tiếp đã gần giá trị thật. Coi mỗi mục tiêu $Y$ là một ước lượng của $v=v_\pi(s)$; sai số bình phương trung bình của nó tách thành $\mathbb E[(Y-v)^2]=(\mathbb E[Y]-v)^2+\operatorname{Var}(Y)$, với mục tiêu Monte Carlo không chệch nên chỉ còn phương sai. Mục tiêu TD tốt hơn khi $\bigl(\mathbb E[Y_t\mid S_t=s]-v_\pi(s)\bigr)^2+\operatorname{Var}(Y_t\mid S_t=s)<\operatorname{Var}(G_t\mid S_t=s)$: độ chệch của mục tiêu TD là độ lệch trung bình của bảng ở trạng thái kế tiếp, còn phần dao động nó bỏ đi là dao động của các chặng sau. Khi bảng ở trạng thái kế tiếp còn sai nhiều, mục tiêu TD chệch theo độ lệch đó, và theo Nhận xét 05.22 phương sai của nó có thể lớn hơn phương sai của $G_t$, nên điều kiện trên có thể không thỏa.

**Kiểm tra lại.** Ở (a), Mệnh đề 05.17 cũng đúng tại $t=2$: tổng các sai số TD từ $t=2$ là $5+3+0=8=G_2-V(S_2)$. Sutton và Barto (2018, Ví dụ 6.1, tr. 122) cũng ghi rằng tại lúc ra khỏi đường cao tốc, dự đoán $15$ phút thấp hơn thời gian thực tế còn lại $23$ phút đúng $8$ phút. Lỗi thường gặp:

- lấy thời gian đã đi tại trạng thái kế tiếp làm phần thưởng thay cho độ dài từng chặng: các phần thưởng thành $5,20,30,40,43$ và $G_0=138$ thay cho $43$;
- kết luận TD luôn tốt hơn Monte Carlo mà không nêu điều kiện về ước lượng ở trạng thái kế tiếp và tính Markov.
:::

### Bài tập 05.15. Sai số của TD tăng lại với bước học lớn

**Mức độ:** vận dụng. Mục tiêu học tập 4 của ghi chú bài giảng; mạch 3. Bài dùng kết quả của Bài tập 05.11(a).

**Nguồn:** Sutton và Barto (2018), Bài tập 6.5, §6.2, tr. 126; dữ kiện của Ví dụ 6.2, tr. 125.

::: exercise Bài tập 05.15 (Sai số của TD tăng lại với bước học lớn)
Dãy ô ngẫu nhiên có năm trạng thái không kết thúc $\mathrm A,\mathrm B,\mathrm C,\mathrm D,\mathrm E$ từ trái sang phải, một trạng thái kết thúc bên trái $\mathrm A$ và một bên phải $\mathrm E$. Mọi lượt bắt đầu ở $\mathrm C$; mỗi bước sang trái hoặc sang phải một ô với xác suất $\tfrac12$. Phần thưởng $+1$ khi lượt kết thúc bên phải, $0$ cho mọi chuyển khác; $\gamma=1$; giá trị thật $v_\pi(\mathrm A),\dots,v_\pi(\mathrm E)=\tfrac16,\dots,\tfrac56$. TD(0) chạy với bước hằng $\alpha\in\{0{,}05;\ 0{,}1;\ 0{,}15\}$, bảng khởi tạo $V(s)=0{,}5$ tại mọi trạng thái không kết thúc. Sai số được đo bằng căn bậc hai của trung bình bình phương (root mean square, RMS) của $V-v_\pi$ trên năm trạng thái, rồi lấy trung bình qua $100$ lần chạy, sau mỗi lượt trong $100$ lượt. Sutton và Barto ghi nhận rằng đường sai số RMS của TD giảm rồi tăng lại, rõ nhất ở các bước học lớn.

- (a) Tính sai số RMS của bảng khởi tạo.
- (b) Giải thích nguyên nhân sai số giảm rồi tăng lại, và vì sao hiện tượng rõ hơn khi $\alpha$ lớn.
- (c) Xét bảng khởi tạo đúng bằng $v_\pi$, và so dạng đường sai số với trường hợp $V\equiv0{,}5$. Kết luận hiện tượng ở (b) có phụ thuộc cách khởi tạo bảng hay không.
:::

::: hint Gợi ý Bài tập 05.15
Tại mỗi trạng thái, tách sai số bình phương trung bình qua các lần chạy thành bình phương độ chệch cộng phương sai, rồi xét mỗi phần thay đổi thế nào theo số lượt. Bài tập 05.11(a) cho biết bảng còn phẳng thì chuyển nào làm bảng đổi.
:::

::: solution Lời giải Bài tập 05.15
**Câu (a).** Sai số của bảng khởi tạo tại $\mathrm A,\dots,\mathrm E$ là $0{,}5-j/6$, tức $(\tfrac13,\tfrac16,0,-\tfrac16,-\tfrac13)$. Trung bình bình phương là $\bigl(\tfrac19+\tfrac1{36}+0+\tfrac1{36}+\tfrac19\bigr)/5=\tfrac1{18}$, nên sai số RMS ban đầu là $1/\sqrt{18}\approx0{,}236$.

**Câu (b).** Gọi $V_n(s)$ là giá trị tại $s$ sau $n$ lượt; $V_n(s)$ ngẫu nhiên vì mỗi lần chạy sinh các lượt khác nhau. Tại mỗi trạng thái, sai số bình phương trung bình qua các lần chạy tách thành hai phần:

$$
\begin{aligned}
&\mathbb E\bigl[(V_n(s)-v_\pi(s))^2\bigr]\\
&\quad=\bigl(\mathbb E[V_n(s)]-v_\pi(s)\bigr)^2\\
&\qquad+\operatorname{Var}\bigl(V_n(s)\bigr).
\end{aligned}
$$

*Phương sai.* Mọi lần chạy bắt đầu từ cùng bảng $V\equiv0{,}5$, nên phương sai ban đầu bằng $0$. Theo Bài tập 05.11(a), khi bảng còn phẳng, sai số TD của mọi chuyển giữa hai trạng thái không kết thúc bằng $0$; bảng chỉ bắt đầu thay đổi từ $\mathrm A$ và $\mathrm E$, rồi lan dần vào trong, nên phương sai tích lũy dần qua các lượt. Với bước hằng, mỗi cập nhật gán trọng số $\alpha$ cho mục tiêu mới, nên bảng luôn mang dao động của các lượt gần đây và phương sai không tiến về $0$. Trong trường hợp mẫu độc lập cùng phân phối có phương sai $\sigma^2$ của Nhận xét 05.14, mức giới hạn là $\alpha\sigma^2/(2-\alpha)$, tăng theo $\alpha$.

*Độ chệch.* Độ chệch ban đầu $\lvert V_0(s)-v_\pi(s)\rvert$ bằng $0$ tại $\mathrm C$, $\tfrac16$ tại $\mathrm B$, $\mathrm D$ và $\tfrac13$ tại $\mathrm A$, $\mathrm E$. Kỳ vọng $\mathbb E[V_n(s)]$ tiến về đâu phụ thuộc thời điểm bảng được sửa:

- nếu bảng giữ cố định trong cả lượt và các số gia được cộng dồn tới cuối lượt, bảng dùng trong một lượt không phụ thuộc lượt đó; theo Mệnh đề 05.20(c), kỳ vọng số gia tại $s$ tỉ lệ với $(T_\pi V)(s)-V(s)$, một hàm tuyến tính của $V$, nên với $\alpha$ đủ nhỏ, $\mathbb E[V_n]$ tiến về điểm bất động $v_\pi$ và độ chệch tiến về $0$;
- nếu bảng được sửa ngay sau mỗi chuyển, tức cập nhật trực tuyến như TD(0) của bài, thì $\mathbb E[V_n]$ dừng ở một mức lệch khỏi $v_\pi$, và độ lệch tăng theo $\alpha$.

Với cập nhật trực tuyến, giá trị $V_k(S_{k+1})$ mà mục tiêu đọc đã được sửa bởi các chuyển trước trong cùng lượt, nên phụ thuộc đường đi đã đưa tác tử tới $S_k$. Ví dụ, trên đường $\mathrm B\to\mathrm C\to\mathrm B$, mục tiêu tại $\mathrm C$ đọc $V(\mathrm B)$ vừa được sửa ở bước trước. Đẳng thức của Mệnh đề 05.20(c) vẫn đúng tại từng bước với bảng $V_k$, nhưng khi lấy kỳ vọng qua các đường đi, kỳ vọng số gia không còn là hàm của riêng $\mathbb E[V_k]$. Mỗi chỉnh sửa trong lượt tỉ lệ với $\alpha$, nên độ lệch tăng theo $\alpha$.

Như vậy với TD(0) trực tuyến và bước hằng, sai số bình phương trung bình không tiến về $0$ mà tới một mức dương gồm hai phần: phương sai giới hạn và bình phương độ lệch của kỳ vọng. Lúc đầu, độ chệch ban đầu giảm nhanh hơn phần phương sai tăng, nên sai số giảm. Khi độ chệch ban đầu đã gần hết, phương sai và độ lệch của kỳ vọng còn tăng tới mức dừng, nên sai số tăng lại. Với $\alpha$ lớn, mỗi cập nhật dịch bảng nhiều hơn nên độ chệch ban đầu giảm nhanh hơn, còn phương sai giới hạn và độ lệch của kỳ vọng đều lớn hơn, nên đoạn tăng lại rõ hơn.

**Câu (c).** Nếu bảng khởi tạo đúng $v_\pi$ ở mọi trạng thái, sai số ban đầu bằng $0$ và không có độ chệch ban đầu để giảm, nên đường sai số không có đoạn giảm: phương sai và độ lệch của kỳ vọng cùng tăng từ $0$, và sai số tăng từ $0$ lên một mức dương. Với $V\equiv0{,}5$, độ chệch ban đầu khác $0$, và đường sai số giảm rồi tăng như ở (b). Đoạn giảm của hiện tượng ở (b) vì vậy phụ thuộc cách khởi tạo bảng; đoạn tăng tới một mức dương thì có ở cả hai cách khởi tạo.

**Kiểm tra lại.** Ở (b), phương sai ban đầu bằng $0$, nên công thức tách cho sai số bình phương ban đầu bằng bình phương độ chệch; trung bình trên năm trạng thái là $\tfrac1{18}$, khớp (a). Sau lượt đầu tiên, theo Bài tập 05.11(a), chỉ $V(\mathrm A)$ giảm $\tfrac\alpha2$ hoặc chỉ $V(\mathrm E)$ tăng $\tfrac\alpha2$, mỗi trường hợp với xác suất $\tfrac12$; hai trường hợp cho cùng sai số $\pm\bigl(\tfrac13-\tfrac\alpha2\bigr)$ ở trạng thái thay đổi, nên mọi lần chạy có cùng sai số RMS. Với $\alpha=0{,}1$:

$$
\begin{aligned}
&\bigl(\tfrac13-0{,}05\bigr)^2+\tfrac1{36}+0+\tfrac1{36}+\tfrac19\\
&\quad=\tfrac{889}{3600},\\
&\tfrac15\cdot\tfrac{889}{3600}=\tfrac{889}{18000}\approx0{,}0494,
\end{aligned}
$$

nên sai số RMS là $\sqrt{889/18000}\approx0{,}222<0{,}236$; với $\alpha=0{,}05$ và $0{,}15$, cùng cách tính cho $0{,}229$ và $0{,}216$: bước học lớn giảm sai số nhanh hơn ở các lượt đầu, đúng như (b). Lỗi thường gặp:

- quên chia cho $5$ ở (a): $\sqrt{5/18}\approx0{,}527$ thay cho $0{,}236$;
- giải thích phần tăng lại bằng việc TD phân kỳ: với bước hằng, sai số dừng ở một mức hữu hạn, dương;
- cho rằng với bước hằng bảng dao động quanh đúng $v_\pi$, tức độ chệch tiến về $0$: điều đó đúng khi cộng dồn số gia tới cuối lượt, không đúng với cập nhật trực tuyến.
:::

## Tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press. Bài tập 2.4 (§2.5, tr. 33), 5.2 (§5.1, tr. 94), 5.5 (§5.5, tr. 105), 5.9 (§5.6, tr. 109), 6.1 (§6.1, tr. 121), 6.2 (§6.1, tr. 123), 6.3, 6.5 và 6.6 (§6.2, tr. 126); thủ tục Monte Carlo lần ghé đầu tiên (§5.1, tr. 92); Ví dụ 5.1 (tr. 93), 6.1 (tr. 122), 6.2 (tr. 125).
