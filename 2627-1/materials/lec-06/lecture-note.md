# Bài 06 — Điều khiển phi mô hình

Ở Bài 05, giá trị của một chính sách cố định được ước lượng chỉ từ các lượt, bằng Monte Carlo hay sai phân thời gian (temporal difference, TD), cụ thể là TD(0). Câu hỏi trung tâm: khi không biết hàm động lực, tìm một chính sách tốt từ các lượt tương tác thế nào? Đây là bài toán điều khiển (control) phi mô hình (model-free). Câu trả lời dùng bốn đối tượng:

- bảng giá trị hành động $Q(s,a)$, từ đó chọn được hành động mà không đọc hàm động lực $p$;
- chính sách ε-tham lam (ε-greedy) và lớp chính sách ε-mềm (ε-soft), cùng mệnh đề: trong lớp ε-mềm, bước cải thiện ε-tham lam không làm giảm giá trị;
- một khung cập nhật $Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha\,[Y_t-Q(S_t,A_t)]$ với ba mục tiêu: lợi tức $G_t$ (điều khiển Monte Carlo), $R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$ (Sarsa), $R_{t+1}+\gamma\max_aQ(S_{t+1},a)$ (Q-learning);
- chính sách hành vi và chính sách đích, học theo chính sách và học khác chính sách, cùng giả thiết hội tụ của từng thuật toán.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Giải thích vì sao bảng giá trị trạng thái không chọn được hành động khi không có mô hình, và chọn hành động tham lam từ một bảng giá trị hành động.
2. Tính phân phối của chính sách ε-tham lam, kể cả khi nhiều hành động đồng hạng; nhận ra chính sách tham lam ($\varepsilon=0$) và chính sách chọn đều ($\varepsilon=1$) là trường hợp riêng, và kiểm một chính sách có thuộc lớp ε-mềm không.
3. Kiểm điều kiện và kết luận của mệnh đề cải thiện chính sách trong lớp ε-mềm bằng số, và chỉ ra giá của thăm dò so với $v_*$.
4. Chạy điều khiển Monte Carlo lần ghé đầu tiên của cặp trên một vài lượt, cập nhật bảng và chính sách sau mỗi lượt.
5. Chạy Sarsa và Q-learning trên cùng các lượt, chỉ ra bước đầu tiên hai mục tiêu khác nhau, và xử lý đúng chuyển vào trạng thái kết thúc và lượt bị cắt ngắn.
6. Phân biệt chính sách hành vi với chính sách đích, học theo chính sách với học khác chính sách, và giải thích giới hạn của Sarsa khi $\varepsilon$ cố định so với giới hạn của Q-learning.
7. Phát biểu đủ giả thiết hội tụ của Sarsa và Q-learning dạng bảng, kiểm chúng trên một cấu hình cho trước, và nêu chi phí mỗi cập nhật.

<!-- note-topic-id: lec-06-topic-10 -->
## Kiến thức tiên quyết

- **Lượt, chính sách, phi mô hình** (Định nghĩa 01.7, 01.11, 01.12, 01.15). Một lượt dừng ở trạng thái kết thúc tại thời điểm $T$. Chính sách $\pi(a\mid s)$ là phân phối trên hành động ở mỗi trạng thái; chính sách tất định là trường hợp riêng có một hành động xác suất $1$. Phương pháp phi mô hình học từ dữ liệu tương tác, không dùng mô tả của môi trường.
- **Mẫu chuyển, cắt lượt, lợi tức** (Định nghĩa 02.1, 02.3, 02.9, Mệnh đề 02.10). Mẫu chuyển là bộ $(S_t,A_t,R_{t+1},S_{t+1})$; cắt lượt là dừng ở bước $L$ khi $S_L$ chưa kết thúc. Lợi tức $G_t=\sum_{k=t+1}^{T}\gamma^{k-t-1}R_k$ thỏa $G_t=R_{t+1}+\gamma G_{t+1}$, $G_T=0$, và $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$ khi $\lvert R_{t+1}\rvert\le R_{\max}$, $\gamma<1$.
- **Giá trị trạng thái và giá trị hành động** (Định nghĩa 02.14, 02.15, Mệnh đề 03.3, 03.4, Hệ quả 03.6). $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$, với $v_\pi(s)=\sum_a\pi(a\mid s)q_\pi(s,a)$ và $q_\pi(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)v_\pi(s')$; $q_\pi$ thỏa phương trình Bellman kỳ vọng $q_\pi(s,a)=\mathbb E_\pi[R_{t+1}+\gamma q_\pi(S_{t+1},A_{t+1})\mid S_t=s,A_t=a]$.
- **Tối ưu và tham lam** (Định nghĩa 03.14, 03.16, Hệ quả 03.18). $v_*(s)=\max_\pi v_\pi(s)$; chính sách tham lam theo một bảng chọn hành động đạt cực đại ở mỗi trạng thái; $q_*(s,a)=\mathbb E[R_{t+1}+\gamma\max_{a'}q_*(S_{t+1},a')\mid S_t=s,A_t=a]$.
- **Cải thiện chính sách và lặp chính sách tổng quát** (Định nghĩa 04.13, Định lý 04.14, Định nghĩa 04.25). Với $Q_V(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s')$, nếu $\sum_a\pi'(a\mid s)Q_{v_\pi}(s,a)\ge v_\pi(s)$ ở mọi $s$, với $\pi'$ tất định hay ngẫu nhiên, thì $v_{\pi'}\ge v_\pi$. Lặp chính sách tổng quát xen kẽ bước đánh giá (đưa $V$ lại gần $v_\pi$ bằng các lượt cập nhật $T_\pi$) và bước cải thiện (đặt $\pi$ tham lam theo $V$).
- **Monte Carlo và TD(0)** (Định nghĩa 05.3, 05.7, 05.16, Mệnh đề 05.6, Thuật toán 05.9, 05.18, Nhận xét 05.19). Quy tắc cập nhật $V(s)\leftarrow V(s)+\alpha\,[Y-V(s)]$ có mục tiêu $Y$ và bước học $\alpha$; trung bình mẫu là trường hợp $\alpha_n=1/n$. Monte Carlo lần ghé đầu tiên dùng $Y=G_t$ ở lần ghé có chỉ số nhỏ nhất của mỗi trạng thái; TD(0) dùng mục tiêu TD $R_{t+1}+\gamma V(S_{t+1})$, với $V=0$ ở trạng thái kết thúc, và mục tiêu vẫn đọc $V(S_L)$ ở điểm cắt.
- **Hội tụ của TD(0)** (Định lý 05.23). Với $\mathcal S$ hữu hạn, dữ liệu theo $\pi$, phần thưởng bị chặn, $0\le\gamma<1$, mọi trạng thái được cập nhật vô hạn lần và $\sum_n\alpha_n(s)=\infty$, $\sum_n\alpha_n(s)^2<\infty$, bảng TD(0) hội tụ hầu chắc chắn về $v_\pi$.
- **Chuỗi và tích.** $\sum_n n^{-p}$ hội tụ khi và chỉ khi $p>1$; $\sum_{n\ge1}n^{-2}=\tfrac{\pi^2}6$; với $0\le x_n\le1$, $\prod_n(1-x_n)\le\exp(-\sum_nx_n)$, vì $1-x\le e^{-x}$.

**Câu hỏi ôn nhanh.**

1. Trên xe đua với $\gamma=\tfrac12$, chính sách luôn chậm $\pi_{\mathrm{ch}}$ có $v_{\pi_{\mathrm{ch}}}=(2;2)$. Tính $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{nh})$ bằng Mệnh đề 03.3, biết lái nhanh ở Mát cho phần thưởng $2$ và sang Mát hay Nóng với xác suất $\tfrac12$. Chính sách tham lam theo $q_{\pi_{\mathrm{ch}}}$ chọn gì ở Mát?
2. Tính $G_0,G_1,G_2$ của lượt $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ với $\gamma=\tfrac12$.
3. Lịch bước học nào thỏa điều kiện Robbins–Monro của Định lý 05.23: $\alpha_n=1/n$; $\alpha_n=\tfrac12$; $\alpha_n=n^{-0{,}6}$; $\alpha_n=\max(0{,}05;\,n^{-0{,}6})$?

::: solution Lời giải câu hỏi ôn nhanh
1. $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{nh})=2+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12\cdot2\bigr)=3$, lớn hơn $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$, nên chính sách tham lam chọn nhanh ở Mát.
2. $G_2=-10$; $G_1=2+\tfrac12(-10)=-3$; $G_0=1+\tfrac12(-3)=-\tfrac12$.
3. $1/n$: thỏa. $\tfrac12$: không, vì $\sum_n\tfrac14=\infty$. $n^{-0{,}6}$: thỏa, vì $0{,}6\le1$ cho tổng thứ nhất vô hạn và $1{,}2>1$ cho tổng thứ hai hữu hạn. $\max(0{,}05;\,n^{-0{,}6})$: không, vì $\alpha_n=0{,}05$ với mọi $n$ đủ lớn nên $\sum_n\alpha_n^2=\infty$.
:::

## Bảng ký hiệu

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $\mathcal S$; $\mathcal S^+$ | tập trạng thái không kết thúc; $\mathcal S$ cùng các trạng thái kết thúc | tập hữu hạn |
| $\mathcal A(s)$; $m(s)$ | tập hành động ở $s$; số phần tử của nó | tập hữu hạn khác rỗng; số nguyên dương |
| $p(s',r\mid s,a)$; $p(s'\mid s,a)$, $r(s,a)$ | hàm động lực, không thuật toán nào của chương đọc nó; xác suất chuyển và phần thưởng kỳ vọng suy ra từ nó | xác suất; $\mathbb R$ |
| $S_t$, $A_t$, $R_{t+1}$; $T$ | trạng thái, hành động ở bước $t$, phần thưởng của chuyển $t\to t+1$; thời điểm kết thúc | $\mathcal S^+$, $\mathcal A(S_t)$, $\mathbb R$; số nguyên dương |
| $\gamma$; $G_t$ | hệ số chiết khấu; lợi tức từ bước $t$ | $[0,1)$; $\mathbb R$, $G_T=0$ |
| $v_\pi$, $q_\pi$; $v_*$, $q_*$ | giá trị thật của chính sách $\pi$; giá trị tối ưu | hàm trên $\mathcal S$; trên cặp $(s,a)$ |
| $Q$; $Q_t$ | bảng giá trị hành động ước lượng; bảng ngay trước cập nhật ở bước $t$ | $\mathbb R$ trên mỗi cặp, $0$ ở trạng thái kết thúc |
| $\mathcal G_Q(s)$ | tập hành động đạt cực đại của hàng $Q(s,\cdot)$ | tập con khác rỗng của $\mathcal A(s)$ |
| $\varepsilon$; $\pi_\varepsilon$ | tham số thăm dò; chính sách ε-tham lam theo bảng $Q$ hiện tại | $[0,1]$; chính sách |
| $b$; $\pi$ | chính sách hành vi, sinh dữ liệu; chính sách đích, được đánh giá | chính sách |
| $Y_t$; $\delta_t$ | mục tiêu cập nhật; sai số TD $Y_t-Q_t(S_t,A_t)$ | $\mathbb R$ |
| $\alpha$; $\alpha_n(s,a)$ | bước học hằng; bước học ở lần cập nhật thứ $n$ của cặp $(s,a)$ | $(0,1]$ |
| $N(s,a)$; $N(s)$ | số lần cặp $(s,a)$ đã được cập nhật; số lần trạng thái $s$ đã được ghé | số nguyên không âm |
| $K$ | số lượt huấn luyện | số nguyên dương |
| $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{deu}}$ | chính sách của xe đua: nhanh ở Mát và chậm ở Nóng; luôn chậm; chọn đều | chính sách trên $\{\mathrm M,\mathrm N\}$ |

Bảng $Q$ của xe đua viết thành vector $(Q(\mathrm M,\mathrm{ch});Q(\mathrm M,\mathrm{nh});Q(\mathrm N,\mathrm{ch});Q(\mathrm N,\mathrm{nh}))$, bảng $V$ thành $(V(\mathrm M);V(\mathrm N))$, và phân phối $\pi(\cdot\mid s)$ thành (xác suất chậm; xác suất nhanh). Tên trạng thái và hành động viết chữ đứng ($\mathrm M$, $\mathrm{nh}$), chữ nghiêng dành cho biến.

<!-- note-topic-id: lec-06-topic-01 -->
## 1. Điều khiển khi không có mô hình

Bài 05 cho bảng $V$ của một chính sách cố định từ các lượt, không đọc $p$ (Thuật toán 05.9, 05.18). Định lý 04.14 cải thiện một chính sách bằng cách chọn hành động có $Q_{v_\pi}(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)v_\pi(s')$ lớn nhất, và phép tính này đọc $p$. Khi tác tử chỉ có các lượt, hai công cụ chưa ghép được: bảng $V$ học được không cho biết hành động nào tốt hơn. Chúng ta học thẳng giá trị của từng cặp trạng thái–hành động, giữ cho mọi hành động còn được thử, rồi dựng ba thuật toán cập nhật bảng đó từ dữ liệu.

![Bốn khối nối bằng mũi tên rồi ô Tổng kết: điều khiển phi mô hình, chỉ có các lượt, tìm chính sách; Monte Carlo với giá trị hành động và ε-tham lam; Sarsa với mục tiêu một bước, sau mỗi chuyển; Q-learning với mục tiêu cực đại, khác chính sách. Dưới mỗi mũi tên, ô nét đứt ghi giới hạn mở khối sau: tham lam thuần bị kẹt; chờ hết lượt; học giá trị thăm dò.](img/lec-06/anchor-chain-deck.svg)

Ô nét đứt dưới mỗi mũi tên của hình là điều khối đứng trước chưa làm được: chọn tham lam thuần không thử hành động khác; Monte Carlo chờ hết lượt; Sarsa học giá trị của chính sách còn thăm dò.

### 1.1 Xe đua khi hàm động lực bị che

::: example Ví dụ 06.1 (Xe đua khi hàm động lực bị che; Klein và Abbeel, CS188)
**Môi trường.** Nhắc lại Ví dụ 03.1 và 05.1: trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$); $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ là trạng thái kết thúc; ở mỗi trạng thái người lái chọn chậm ($\mathrm{ch}$) hay nhanh ($\mathrm{nh}$), nên $m(s)=2$; $\gamma=\tfrac12$. Tác tử thấy trạng thái, hành động và phần thưởng của từng bước, không biết cột cuối:

| $(s,a)$ | Trạng thái kế | $r$ | $p$ (tác tử không biết) |
|---|---|---:|---:|
| (Mát, chậm) | Mát | $1$ | $1$ |
| (Mát, nhanh) | Mát hoặc Nóng | $2$ | $\tfrac12$ mỗi khả năng |
| (Nóng, chậm) | Mát hoặc Nóng | $1$ | $\tfrac12$ mỗi khả năng |
| (Nóng, nhanh) | Quá nhiệt | $-10$ | $1$ |

**Hai lượt quan sát được**, mỗi mũi tên ghi hành động và phần thưởng, cả hai bắt đầu ở Mát:

| Lượt | Dãy | Lợi tức $(G_0,G_1,\dots)$ |
|---|---|---|
| lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(\tfrac74,-\tfrac12,-3,-10)$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(-\tfrac12,-3,-10)$ |

**Đầu ra cần có** là một chính sách. Nghiệm đúng của Bài 04, $v_*=(\tfrac72;\tfrac52)$, $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$, chính sách tối ưu $\pi_1$ (nhanh ở Mát, chậm ở Nóng), chỉ dùng để so sánh; tác tử không biết chúng.
:::

![Đồ thị chuyển của xe đua với ba nút Mát (M), Nóng (N) và Quá nhiệt (Q, kết thúc). Mỗi cạnh ghi hành động, một dấu hỏi thay cho xác suất, và phần thưởng; không cạnh nào ghi xác suất chọn hành động.](img/lec-06/racing-hidden-deck.svg)

Các dấu hỏi trên hình là phần của Ví dụ 03.1 mà tác tử không có.

::: definition Định nghĩa 06.1 (Bài toán điều khiển phi mô hình)
**Giả thiết.** MDP hữu hạn với hàm động lực $p$ không đổi theo thời gian; tác tử quan sát đủ trạng thái; $0\le\gamma<1$.

**Dữ liệu.** Tác tử tương tác với môi trường theo các lượt. Ở bước $t$ nó chọn $A_t$ theo một chính sách do chính nó đặt, có thể đổi giữa các bước, rồi nhận $(R_{t+1},S_{t+1})\sim p(\cdot,\cdot\mid S_t,A_t)$. Mỗi chuyển chỉ cho kết quả của hành động đã chọn.

**Bài toán điều khiển phi mô hình** không cho $p$, và đòi một chính sách $\pi$ có $v_\pi$ gần $v_*$, hoặc một bảng $Q$ gần $q_*$ để từ đó lấy chính sách tham lam.
:::

Bài toán khác bài toán dự đoán phi mô hình của Bài 05 ở hai chỗ: đầu ra là chính sách thay cho bảng $V$, và chính sách sinh dữ liệu đổi trong khi học. Một cặp $(s,a)$ không bao giờ được chọn thì không có dữ liệu nào về nó.

::: example Ví dụ 06.2 (Bảng $V$ của Bài 05 không chọn được hành động)
**Dữ kiện.** TD(0) với $\alpha=\tfrac12$ trên hai lượt của Ví dụ 06.1 cho $V=(\tfrac{93}{128};-\tfrac{117}{16})$ (Ví dụ 05.10).

**Giá trị nhìn trước một bước ở Mát.** Theo Định nghĩa 04.13,

$$
Q_V(\mathrm M,\mathrm{nh})=2+\tfrac12\Bigl[p(\mathrm M\mid\mathrm M,\mathrm{nh})\cdot\tfrac{93}{128}+p(\mathrm N\mid\mathrm M,\mathrm{nh})\cdot\bigl(-\tfrac{117}{16}\bigr)\Bigr].
$$

Hai xác suất trong ngoặc là phần bị che. $Q_V(\mathrm M,\mathrm{ch})=1+\tfrac12\,p(\mathrm M\mid\mathrm M,\mathrm{ch})\cdot\tfrac{93}{128}$ cũng cần một xác suất bị che.

**Hai mô hình, hai lựa chọn.** Với xác suất thật, $Q_V(\mathrm M,\mathrm{ch})=\tfrac{349}{256}\approx1{,}36$ và $Q_V(\mathrm M,\mathrm{nh})=2+\tfrac14\bigl(\tfrac{93}{128}-\tfrac{936}{128}\bigr)=\tfrac{181}{512}\approx0{,}35$, nên chọn chậm. Nếu lái nhanh ở Mát luôn giữ xe ở Mát, cùng bảng $V$ cho $Q_V(\mathrm M,\mathrm{nh})=2+\tfrac12\cdot\tfrac{93}{128}=\tfrac{605}{256}\approx2{,}36$, nên chọn nhanh.
:::

![Cây một bước từ Mát với hành động nhanh và phần thưởng 2; hai nhánh mang dấu hỏi tới Mát, V bằng 93/128, và tới Nóng, V bằng âm 117/16. Dòng dưới: Q_V(Mát, nhanh) bằng 2 cộng một nửa của tổng hai tích có dấu hỏi.](img/lec-06/v-needs-p-deck.svg)

Cùng một bảng $V$, hành động được chọn đổi theo hai xác suất trên hai nhánh của hình. Bảng $V$ cho một số mỗi trạng thái, không cho số theo hành động; muốn so hai hành động ở Mát thì phải biết mỗi hành động dẫn tới trạng thái nào, tức phải đọc $p$.

<!-- note-topic-id: lec-06-topic-11 -->
### 1.2 Mốc so sánh: tham lam không thăm dò

Cách làm thô nhất là ghi một số $Q(s,a)$ cho mỗi cặp, lấy nó bằng trung bình các phần thưởng một bước cặp đó đã nhận, và luôn chọn hành động có số lớn nhất.

::: example Ví dụ 06.3 (Tham lam không thăm dò kẹt ở lái chậm)
**Dữ kiện.** Xe đua của Ví dụ 06.1; $Q=0$ ở mọi cặp; ở mỗi bước tác tử chọn hành động có $Q$ lớn nhất ở trạng thái hiện tại, đồng hạng thì chọn đều. Ở bước đầu, Mát có hai số bằng $0$; giả sử phép chọn đều cho chậm (xác suất $\tfrac12$).

**Ước lượng của (Mát, chậm).** Lái chậm ở Mát luôn cho phần thưởng $1$ và giữ xe ở Mát, nên sau lần chọn đầu $Q(\mathrm M,\mathrm{ch})=1$.

**Ước lượng của (Mát, nhanh).** Cặp này không được chọn, nên không có dữ liệu, và $Q(\mathrm M,\mathrm{nh})$ giữ $0$.

**Kết quả.** Từ bước thứ hai, $Q(\mathrm M,\mathrm{ch})=1>0=Q(\mathrm M,\mathrm{nh})$, nên tác tử lái chậm mãi, lượt không kết thúc, và Nóng không bao giờ được ghé. Chính sách được thực hiện là $\pi_{\mathrm{ch}}$ ở Mát, có giá trị $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$, so với $v_*(\mathrm M)=\tfrac72$.
:::

![Vòng tự chuyển chậm ở Mát, phần thưởng 1 mỗi bước, vẽ đậm; nhánh nhanh sang Nóng vẽ mờ, ghi không thử. Bên phải: Q(Mát, chậm) lớn hơn 0, Q(Mát, nhanh) bằng 0 mãi. Dưới: giá trị ở Mát của lái chậm mãi bằng 2, của chính sách tối ưu bằng 7/2.](img/lec-06/greedy-stuck-deck.svg)

::: remark Nhận xét 06.2 (Ước lượng không được sửa khi xác suất chọn bằng 0)
Khi chọn tham lam theo các ước lượng hiện tại, một cặp có ước lượng thấp hơn cực đại của hàng thì không được chọn, không nhận dữ liệu, và ước lượng sai của nó không bao giờ được sửa: ở Ví dụ 06.3, $q_*(\mathrm M,\mathrm{nh})=\tfrac72$ nhưng $Q(\mathrm M,\mathrm{nh})$ giữ $0$.
:::

Mốc này cho giá trị $2$ ở Mát; các phương pháp của chương được so với con số đó và với $v_*(\mathrm M)=\tfrac72$.

<!-- note-topic-id: lec-06-topic-12 -->
### 1.3 Ứng dụng

Các hệ thống dưới đây học chính sách điều khiển từ tương tác bằng các cập nhật của chương này; không hệ thống nào dùng mô hình của môi trường để chọn hành động.

- **Bay lượn theo cột khí nóng.** Nhắc lại Tình huống 01.9. Reddy và cộng sự (2016) học cách điều khiển góc nghiêng cánh và góc tấn của tàu lượn bằng Sarsa một bước, trên các ô thô, mỗi chiều ba khoảng (Sutton và Barto 2018, §16.8, tr. 453–457).
- **Bộ điều khiển bộ nhớ DRAM.** Ipek và cộng sự (2008) dùng Sarsa để chọn lệnh cho bộ điều khiển bộ nhớ trong mô phỏng, với giá trị hành động lưu bằng mã hóa ô xếp (tile coding), một dạng xấp xỉ tuyến tính (Sutton và Barto 2018, §16.4, tr. 432–436).
- **DQN trên trò chơi Atari.** Nhắc lại Tình huống 01.3. DQN học bằng mục tiêu của Q-learning với mạng nơ-ron thay cho bảng, và chọn hành động theo chính sách ε-tham lam (Mnih và cộng sự 2015; Sutton và Barto 2018, §16.5, tr. 436–441).
- **Lunar Lander rời rạc hóa.** Notebook thực hành chạy Sarsa và Q-learning trên bảng $2\,187$ ô, bốn hành động.

![Bảng bốn hàng: tàu lượn bay theo cột khí nóng, Sarsa một bước, bảng theo cặp; bộ điều khiển bộ nhớ DRAM, Sarsa, mã hóa ô xếp; DQN trên Atari, mục tiêu Q-learning, mạng nơ-ron, hành vi ε-tham lam; Lunar Lander của bài thực hành, Sarsa và Q-learning, bảng 2 187 ô, 4 hành động.](img/lec-06/applications-ctrl-deck.svg)

Cột cuối của hình là cách lưu giá trị hành động: hàng đầu và hàng cuối dùng bảng như các thuật toán ở đây, hai hàng giữa thay bảng bằng xấp xỉ hàm nhưng giữ nguyên mục tiêu cập nhật.

**Câu hỏi tự kiểm tra.**

1. Bài toán dự đoán phi mô hình của Bài 05 có là bài toán điều khiển phi mô hình theo Định nghĩa 06.1 không? Nêu thuộc tính khác biệt.
2. Bảng $V=(\tfrac{93}{128};-\tfrac{117}{16})$ có chọn được hành động ở Nóng không khi không biết $p$? Giải thích.
3. Một chính sách ở Mát chọn chậm với xác suất $0{,}9$ và nhanh với xác suất $0{,}1$ ở mọi lần ghé, độc lập giữa các lần. Chính sách đó có rơi vào chỗ kẹt của Ví dụ 06.3 không?

::: solution Lời giải câu hỏi tự kiểm tra
1. Không. Bài toán của Bài 05 cho trước chính sách $\pi$ và giữ nó cố định, đầu ra là bảng $V\approx v_\pi$; bài toán điều khiển đòi đầu ra là một chính sách gần tối ưu, và chính sách sinh dữ liệu đổi trong khi học.
2. Không. $Q_V(\mathrm N,\mathrm{ch})=1+\tfrac12[p(\mathrm M\mid\mathrm N,\mathrm{ch})V(\mathrm M)+p(\mathrm N\mid\mathrm N,\mathrm{ch})V(\mathrm N)]$ cần hai xác suất bị che, và $Q_V(\mathrm N,\mathrm{nh})$ cần biết lái nhanh ở Nóng dẫn tới đâu.
3. Không. Xác suất không chọn nhanh trong $n$ lần ghé Mát đầu tiên là $0{,}9^n\to0$, nên cặp (Mát, nhanh) được thử hầu chắc chắn, và được thử lại sau mỗi lần ghé tiếp theo với cùng lập luận. Chỗ kẹt của Ví dụ 06.3 đến từ xác suất $0$ của hành động có số thấp hơn.
:::

So sánh hai hành động mà không đọc $p$ đòi một bảng theo cặp; thoát khỏi chỗ kẹt của Ví dụ 06.3 đòi một quy tắc chọn hành động giữ xác suất dương cho mọi hành động.

<!-- note-topic-id: lec-06-topic-02 -->
## 2. Điều khiển bằng Monte Carlo với chính sách ε-tham lam

Trên xe đua, chính sách chọn đều $\pi_{\mathrm{deu}}$ có giá trị $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$ (Ví dụ 04.1). Bài toán là tìm hành động nào ở Mát, đổi vào, làm giá trị tăng.

<!-- note-topic-id: lec-06-topic-13 -->
### 2.1 Giá trị hành động và chính sách ε-tham lam

Định lý 04.14 so $\sum_a\pi'(a\mid s)Q_{v_\pi}(s,a)$ với $v_\pi(s)$. Theo Mệnh đề 03.3, $Q_{v_\pi}(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)v_\pi(s')=q_\pi(s,a)$, nên khi đã có bảng $q_\pi$, bước cải thiện không còn chỗ nào đọc $p$.

::: remark Nhận xét 06.3 (Cải thiện theo giá trị hành động không đọc hàm động lực)
Cho MDP hữu hạn, $0\le\gamma<1$ và chính sách $\pi$. Chính sách tham lam theo $q_\pi$, $\pi'(s)\in\arg\max_{a\in\mathcal A(s)}q_\pi(s,a)$, thỏa $q_\pi(s,\pi'(s))=\max_aq_\pi(s,a)\ge\sum_a\pi(a\mid s)q_\pi(s,a)=v_\pi(s)$ ở mọi $s$, nên $v_{\pi'}\ge v_\pi$ theo Định lý 04.14. Phép chọn $\pi'(s)$ chỉ đọc hàng $q_\pi(s,\cdot)$, gồm $m(s)$ số.
:::

::: example Ví dụ 06.4 (Cải thiện tham lam từ chính sách chọn đều)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$.

**Giá trị hành động** theo Mệnh đề 03.3:

$$
\begin{aligned}
q_{\pi_{\mathrm{deu}}}(\mathrm M,\mathrm{ch})&=1+\tfrac12\cdot\tfrac{24}{17}=\tfrac{29}{17},\\
q_{\pi_{\mathrm{deu}}}(\mathrm M,\mathrm{nh})&=2+\tfrac12\bigl(\tfrac12\cdot\tfrac{24}{17}-\tfrac12\cdot\tfrac{84}{17}\bigr)=\tfrac{19}{17},\\
q_{\pi_{\mathrm{deu}}}(\mathrm N,\mathrm{ch})&=1+\tfrac12\bigl(\tfrac12\cdot\tfrac{24}{17}-\tfrac12\cdot\tfrac{84}{17}\bigr)=1-\tfrac{15}{17}=\tfrac2{17},\qquad q_{\pi_{\mathrm{deu}}}(\mathrm N,\mathrm{nh})=-10.
\end{aligned}
$$

**Chính sách tham lam.** Ở Mát $\tfrac{29}{17}>\tfrac{19}{17}$, ở Nóng $\tfrac2{17}>-10$, nên $\pi'=\pi_{\mathrm{ch}}$, với $v_{\pi_{\mathrm{ch}}}=(2;2)$. Giá trị ở Mát tăng từ $\tfrac{24}{17}\approx1{,}41$ lên $2$, ở Nóng từ $-\tfrac{84}{17}$ lên $2$.
:::

Tác tử phi mô hình không có $q_\pi$ mà chỉ có một bảng số ước lượng nó từ dữ liệu.

::: definition Định nghĩa 06.4 (Bảng giá trị hành động ước lượng)
Nhắc lại Định nghĩa 02.15: $q_\pi(s,a)$ là lợi tức kỳ vọng khi bắt đầu ở $s$, chọn $a$ rồi theo $\pi$. **Bảng giá trị hành động ước lượng** (estimated action-value table) là một mảng $Q$ gồm một số thực $Q(s,a)$ cho mỗi $s\in\mathcal S$, $a\in\mathcal A(s)$, kích thước $\sum_{s}m(s)$, với quy ước $Q(s,\cdot)=0$ ở mọi trạng thái kết thúc. Bảng được dùng làm ước lượng của $q_\pi$ cho một chính sách $\pi$, hoặc của $q_*$.
:::

$q_\pi$ là hàm của chính sách; $Q$ là mảng tác tử lưu và sửa. Lấy mỗi ô đã ghé bằng lợi tức ở lần ghé đầu của cặp trong lượt 1 (Ví dụ 06.1), ô chưa ghé bằng $0$, ta được bảng $Q=(0;\tfrac74;-\tfrac12;-10)$; chính sách tham lam theo nó là $\pi_1$, vì $\tfrac74>0$ ở Mát và $-\tfrac12>-10$ ở Nóng. Bảng $V$ của Ví dụ 06.2 không là bảng giá trị hành động: mỗi trạng thái chỉ có một số.

Ví dụ 06.3 cho thấy một bảng $Q$ chỉ được sửa ở những cặp mà chính sách chọn. **Khai thác** (exploitation) là chọn hành động có $Q$ lớn nhất ở trạng thái hiện tại; **thăm dò** (exploration) là chọn một hành động khác để có dữ liệu sửa ước lượng của nó. Tham lam thuần chỉ khai thác, nên cặp (Mát, nhanh) của Ví dụ 06.3 không bao giờ được thử. Cách thăm dò của chương giữ phần lớn xác suất cho khai thác và dành một phần cố định để chọn đều mọi hành động.

::: definition Định nghĩa 06.5 (Chính sách ε-tham lam)
Cho bảng $Q$, trạng thái $s\in\mathcal S$ và $\varepsilon\in[0,1]$. Tập hành động tham lam là $\mathcal G_Q(s)=\arg\max_{a\in\mathcal A(s)}Q(s,a)$, khác rỗng. **Chính sách ε-tham lam** (ε-greedy policy) theo $Q$ là

$$
\pi_\varepsilon(a\mid s)=\underbrace{\frac{\varepsilon}{m(s)}}_{\text{(1)}}+\underbrace{(1-\varepsilon)\,\frac{\mathbf 1\{a\in\mathcal G_Q(s)\}}{\lvert\mathcal G_Q(s)\rvert}}_{\text{(2)}},\qquad a\in\mathcal A(s),
$$

với $\mathbf 1\{\cdot\}$ bằng $1$ khi điều kiện đúng, $0$ khi sai. Chính sách có hai thuộc tính:

- **xác suất tối thiểu:** mọi hành động có xác suất ít nhất $\varepsilon/m(s)$;
- **khai thác chia đều:** khối $1-\varepsilon$ còn lại chia đều cho các hành động trong $\mathcal G_Q(s)$.
:::

Số hạng (1) là phần chọn đều, cộng lại trên mọi hành động bằng $\varepsilon$; số hạng (2) là phần khai thác, cộng lại bằng $1-\varepsilon$. Với $\varepsilon=\tfrac12$, $m=2$ và một hành động tham lam duy nhất, hành động tham lam có xác suất $\tfrac14+\tfrac12=\tfrac34$, hành động kia $\tfrac14$. Xác suất chọn một hành động không tham lam vì vậy là $\varepsilon(m-\lvert\mathcal G_Q(s)\rvert)/m$, không phải $\varepsilon$: phần chọn đều cũng rơi vào hành động tham lam.

::: example Ví dụ 06.5 (Chính sách ε-tham lam ở Mát)
**Dữ kiện.** $\varepsilon=\tfrac12$, $m(\mathrm M)=2$, sàn $\varepsilon/m=\tfrac14$.

**Bảng có một hành động tham lam.** Hàng Mát của bảng trên, $Q(\mathrm M,\cdot)=(0;\tfrac74)$: $\mathcal G_Q(\mathrm M)=\{\mathrm{nh}\}$, nên $\pi_\varepsilon(\cdot\mid\mathrm M)=(\tfrac14;\tfrac14+\tfrac12)=(\tfrac14;\tfrac34)$. Cả hai thuộc tính thỏa: $\tfrac14\ge\tfrac14$, và khối $\tfrac12$ dồn vào nhanh.

**Bảng đồng hạng.** $Q(\mathrm M,\cdot)=(0;0)$: $\mathcal G_Q(\mathrm M)=\{\mathrm{ch},\mathrm{nh}\}$, khối $\tfrac12$ chia đôi, nên $\pi_\varepsilon(\cdot\mid\mathrm M)=(\tfrac12;\tfrac12)$. Hai bảng khác nhau ở số hành động đồng hạng, và cùng một công thức áp cho cả hai.

**Một chính sách không ε-tham lam.** Chính sách chọn nhanh ở Mát với xác suất $1$ không là ε-tham lam với $\varepsilon=\tfrac12$: lái chậm có xác suất $0$, nhỏ hơn sàn $\tfrac14$, nên vi phạm thuộc tính xác suất tối thiểu, và cặp (Mát, chậm) không được thử lại.
:::

![Ba khung xác suất ở Mát với ε bằng một nửa và vạch sàn một phần tư: bảng sau lượt 1 cho chậm một phần tư, nhanh ba phần tư; bảng toàn 0 cho một nửa và một nửa; chính sách chọn nhanh với xác suất 1 có thanh chậm bằng 0, dưới vạch sàn.](img/lec-06/eps-greedy-bars-deck.svg)

Vạch ngang trên hình là sàn $\varepsilon/m=\tfrac14$; khung thứ ba không là chính sách ε-tham lam vì thanh lái chậm nằm dưới vạch.

Hai giá trị biên của $\varepsilon$ cho hai chính sách đã biết, đều là trường hợp riêng của Định nghĩa 06.5:

- $\varepsilon=0$: số hạng (1) bằng $0$, và chính sách ε-tham lam là chính sách tham lam theo $Q$ (Định nghĩa 03.16), với đồng hạng chia đều thay cho một quy tắc phá hòa;
- $\varepsilon=1$: số hạng (2) bằng $0$, và chính sách ε-tham lam chọn đều mọi hành động; trên xe đua đó là $\pi_{\mathrm{deu}}$.

Một cách thăm dò khác là khởi đầu thăm dò (exploring starts): mỗi lượt bắt đầu ở một cặp trạng thái–hành động chọn ngẫu nhiên. Cách này không dùng được khi môi trường tự chọn trạng thái đầu, như xe đua luôn bắt đầu ở Mát.

Bước cải thiện so chính sách mới với chính sách đang dùng, và chính sách đang dùng không nhất thiết ε-tham lam; chúng ta cần lớp mọi chính sách giữ sàn $\varepsilon/m(s)$.

::: definition Định nghĩa 06.6 (Chính sách ε-mềm)
Cho $\varepsilon\in[0,1]$. Chính sách $\pi$ là **ε-mềm** (ε-soft) nếu $\pi(a\mid s)\ge\varepsilon/m(s)$ với mọi $s\in\mathcal S$, $a\in\mathcal A(s)$.
:::

Chính sách ε-tham lam là trường hợp riêng của chính sách ε-mềm: đó là chính sách ε-mềm dồn cả khối $1-\varepsilon$, chia đều, vào các hành động tham lam theo một bảng $Q$. Với $\varepsilon=\tfrac12$ trên xe đua, một trạng thái có ba phân phối ε-tham lam, $(\tfrac14;\tfrac34)$, $(\tfrac34;\tfrac14)$ và $(\tfrac12;\tfrac12)$. Phân phối $(0{,}4;0{,}6)$ ở cả hai trạng thái là ε-mềm, vì $0{,}4\ge\tfrac14$, nhưng không là ε-tham lam theo bảng nào. $\pi_{\mathrm{deu}}$ là ε-mềm với mọi $\varepsilon\le1$. Chính sách tất định $\pi_1$ không là ε-mềm với $\varepsilon>0$: ở Mát, lái chậm có xác suất $0$.

![Ba tập lồng nhau với ε bằng một nửa: mọi chính sách chứa các chính sách ε-mềm, chứa các chính sách ε-tham lam. Điểm một phần tư, ba phần tư và điểm một nửa, một nửa nằm trong tập ε-tham lam; điểm 0,4 và 0,6 chỉ nằm trong tập ε-mềm; chính sách tham lam 0 và 1 nằm ngoài tập ε-mềm.](img/lec-06/eps-soft-sets-deck.svg)

Hình đặt bốn phân phối ở Mát vào ba tập lồng nhau; chính sách tham lam $(0;1)$ là chính sách ε-tham lam với $\varepsilon=0$ nhưng nằm ngoài lớp ε-mềm với $\varepsilon=\tfrac12$.

DQN chọn hành động theo chính sách ε-tham lam theo mạng giá trị hành động, với $\varepsilon$ giảm tuyến tính trong một triệu khung hình đầu rồi giữ ở một giá trị nhỏ (Sutton và Barto 2018, §16.5, tr. 439). Notebook thực hành làm tương tự trên bảng: $\varepsilon$ giảm tuyến tính từ $1$ về $0{,}05$ trong $1\,500$ lượt đầu.

<!-- note-topic-id: lec-06-topic-14 -->
### 2.2 Cải thiện trong lớp ε-mềm

Bước cải thiện của Nhận xét 06.3 cho chính sách tham lam, và chính sách đó không thăm dò. Thay nó bằng chính sách ε-tham lam theo $q_\pi$. Một chính sách ε-mềm và chính sách ε-tham lam có chung sàn $\varepsilon/m(s)$ cho mỗi hành động, và chỉ khác ở chỗ đặt khối $1-\varepsilon$. Chính sách ε-tham lam đặt khối đó vào cực đại của $q_\pi(s,\cdot)$, mà cực đại không nhỏ hơn một trung bình có trọng số.

::: proposition Mệnh đề 06.7 (Cải thiện chính sách ε-tham lam)
**Giả thiết.** MDP hữu hạn, $0\le\gamma<1$, $0\le\varepsilon<1$. Chính sách $\pi$ là ε-mềm; $\pi'$ là chính sách ε-tham lam theo $q_\pi$ với cùng $\varepsilon$, tức Định nghĩa 06.5 với $Q=q_\pi$.

**Kết luận.** Với mọi $s\in\mathcal S$,

$$
\sum_{a}\pi'(a\mid s)\,q_\pi(s,a)\ge v_\pi(s),\qquad v_{\pi'}(s)\ge v_\pi(s).
$$
:::

::: proof Chứng minh Mệnh đề 06.7
Cố định $s$ và đặt $w(a)=\dfrac{\pi(a\mid s)-\varepsilon/m(s)}{1-\varepsilon}$ cho $a\in\mathcal A(s)$. Vì $\pi$ là ε-mềm, $w(a)\ge0$; vì $\sum_a\pi(a\mid s)=1$, $\sum_aw(a)=\dfrac{1-\varepsilon}{1-\varepsilon}=1$. Do đó

$$
\begin{aligned}
\sum_a\pi'(a\mid s)q_\pi(s,a)
&=\frac{\varepsilon}{m(s)}\sum_aq_\pi(s,a)+(1-\varepsilon)\max_aq_\pi(s,a)\\
&\ge\frac{\varepsilon}{m(s)}\sum_aq_\pi(s,a)+(1-\varepsilon)\sum_aw(a)\,q_\pi(s,a)\\
&=\sum_a\Bigl[\frac{\varepsilon}{m(s)}+(1-\varepsilon)w(a)\Bigr]q_\pi(s,a)\\
&=\sum_a\pi(a\mid s)q_\pi(s,a)=v_\pi(s).
\end{aligned}
$$

Dòng đầu dùng Định nghĩa 06.5: các hành động trong $\mathcal G_{q_\pi}(s)$ có cùng giá trị cực đại và chia nhau khối $1-\varepsilon$. Dòng thứ hai dùng $w\ge0$, $\sum_aw(a)=1$: một trung bình có trọng số không vượt cực đại. Dòng cuối dùng định nghĩa của $w$ và Mệnh đề 03.4. Vì $q_\pi=Q_{v_\pi}$ (Mệnh đề 03.3), bất đẳng thức vừa có là giả thiết (4.2) của Định lý 04.14, phát biểu cho mọi chính sách $\pi'$ trên trạng thái, kể cả ngẫu nhiên; định lý cho $v_{\pi'}\ge v_\pi$. $\square$
:::

Thế số từ $\pi_{\mathrm{deu}}$ với $\varepsilon=\tfrac12$: theo Ví dụ 06.4, $\pi'$ chọn chậm với xác suất $\tfrac34$ ở cả hai trạng thái, và

$$
\begin{aligned}
\text{Mát:}\quad&\tfrac34\cdot\tfrac{29}{17}+\tfrac14\cdot\tfrac{19}{17}=\tfrac{53}{34}\ \ge\ \tfrac{24}{17}=\tfrac{48}{34},\\
\text{Nóng:}\quad&\tfrac34\cdot\tfrac2{17}+\tfrac14\cdot(-10)=-\tfrac{41}{17}\ \ge\ -\tfrac{84}{17}.
\end{aligned}
$$

Trọng số $w$ của $\pi_{\mathrm{deu}}$ là $(\tfrac12;\tfrac12)$; với một chính sách không ε-mềm, chẳng hạn $\pi_1$ khi $\varepsilon=\tfrac12$, $w(\mathrm{ch})=(0-\tfrac14)/\tfrac12<0$, và bước "trung bình không vượt cực đại" không còn dùng được. Với $\varepsilon=0$, mệnh đề là Nhận xét 06.3 với đồng hạng chia đều.

Lặp lại bước cải thiện này, xen với đánh giá đúng, cho lặp chính sách trong lớp ε-mềm.

::: example Ví dụ 06.6 (Lặp chính sách ε-mềm trên xe đua)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $\varepsilon=\tfrac12$; mỗi vòng giải $v$, $q$ của chính sách hiện tại (Mệnh đề 03.3, Định lý 03.10), rồi lấy chính sách ε-tham lam theo $q$. "Tâm" của một chính sách ε-tham lam là chính sách tham lam nhận khối $1-\varepsilon$.

| Vòng | Chính sách | $v=(v(\mathrm M);v(\mathrm N))$ | $q$ | Tham lam theo $q$ |
|---:|---|---|---|---|
| 0 | $\pi_{\mathrm{deu}}$ | $(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$ | $(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$ | $\pi_{\mathrm{ch}}$ |
| 1 | ε-tham lam, tâm $\pi_{\mathrm{ch}}$ | $(\tfrac{116}{57};-\tfrac{32}{19})\approx(2{,}035;-1{,}684)$ | $(\tfrac{115}{57};\tfrac{119}{57};\tfrac{62}{57};-10)$ | $\pi_1$ |
| 2 | ε-tham lam, tâm $\pi_1$ | $(\tfrac{140}{67};-\tfrac{112}{67})\approx(2{,}090;-1{,}672)$ | $(\tfrac{137}{67};\tfrac{141}{67};\tfrac{74}{67};-10)$ | $\pi_1$, dừng |

**Kết quả.** Giá trị tăng ở mọi vòng, như Mệnh đề 06.7 nói, và dừng ở vòng 2, khi tâm không đổi. So với $v_*=(\tfrac72;\tfrac52)$, chính sách ở vòng 2 thiếu $\tfrac{189}{134}\approx1{,}41$ ở Mát và $\tfrac{559}{134}\approx4{,}17$ ở Nóng.
:::

::: remark Nhận xét 06.8 (Chính sách ε-mềm tốt nhất và giá của thăm dò)
Khi bước cải thiện cho lại chính sách cũ, $v_{\pi'}=v_\pi$ ở mọi trạng thái, và chính sách đó là chính sách tốt nhất trong lớp ε-mềm; chứng minh coi thăm dò bắt buộc là một phần của môi trường (Sutton và Barto 2018, §5.4, tr. 102–103). Trên xe đua, chính sách ε-mềm tốt nhất kém $\pi_*$: ở Ví dụ 06.6, xác suất $\tfrac14$ lái nhanh ở Nóng, với phần thưởng $-10$, kéo giá trị ở Nóng từ $\tfrac52$ xuống $-\tfrac{112}{67}$. Khoảng cách đó là giá của thăm dò khi $\varepsilon$ giữ cố định.
:::

Mệnh đề 06.7 và Ví dụ 06.6 dùng $q_\pi$ đúng, tính từ $p$; một tác tử phi mô hình phải thay $q_\pi$ bằng một ước lượng từ các lượt.

<!-- note-topic-id: lec-06-topic-03 -->
### 2.3 Thuật toán điều khiển Monte Carlo và cài đặt

Một lượt cho, ở lần ghé đầu tiên của mỗi cặp $(s,a)$, một lợi tức có kỳ vọng $q_\pi(s,a)$ khi chính sách $\pi$ giữ cố định trong lượt; đây là lập luận của Bài 05 áp cho cặp. Điều khiển Monte Carlo thay $q_\pi$ trong Mệnh đề 06.7 bằng trung bình các lợi tức đó và đặt lại chính sách ε-tham lam theo bảng sau mỗi lượt. Thuật toán theo khuôn của lặp chính sách tổng quát (Định nghĩa 04.25), với hai thay đổi: bước đánh giá đưa $Q$ lại gần $q_\pi$ từng phần bằng trung bình lợi tức mẫu, thay cho các lượt cập nhật $T_\pi$; bước cải thiện đặt chính sách thành ε-tham lam theo $Q$, thay cho tham lam theo $V$.

::: example Ví dụ 06.7 (Một cập nhật Monte Carlo trên lượt 1)
**Dữ kiện.** Lượt 1 của Ví dụ 06.1, $Q=0$, $N(s,a)=0$, $\varepsilon=\tfrac12$, $\gamma=\tfrac12$.

**Lợi tức.** $G_0=2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=\tfrac74$.

**Cập nhật.** $t=0$ là lần ghé đầu tiên của (Mát, nhanh), nên $N(\mathrm M,\mathrm{nh})=1$ và $Q(\mathrm M,\mathrm{nh})\leftarrow0+1\cdot(\tfrac74-0)=\tfrac74$.

**Chính sách mới ở Mát.** $Q(\mathrm M,\cdot)=(0;\tfrac74)$, nên $\pi_\varepsilon(\cdot\mid\mathrm M)=(\tfrac14;\tfrac34)$: trước lượt, hai hành động đồng hạng với xác suất $\tfrac12$; sau lượt, nhanh có $\tfrac34$.
:::

![Vòng hai mũi tên giữa bảng Q và chính sách: đánh giá bằng trung bình lợi tức đưa Q lại gần q_π, cải thiện đặt chính sách ε-tham lam theo Q. Số của lượt 1: Q(Mát, nhanh) bằng 7/4, ở Mát nhanh có xác suất 3/4.](img/lec-06/gpi-mc-deck.svg)

Thuật toán dưới đây là vòng trên hình. So với MC-LẦN-GHÉ-ĐẦU (Thuật toán 05.9), đơn vị cập nhật là cặp thay cho trạng thái, và chính sách đổi sau mỗi lượt.

::: algorithm Thuật toán 06.9 (Điều khiển Monte Carlo lần ghé đầu tiên, MC-ĐIỀU-KHIỂN)
**Đầu vào.** Môi trường chạy được, không đọc $p$; $0\le\gamma<1$; số lượt $K$; tham số thăm dò $\varepsilon$ cố định, hoặc lịch $\varepsilon_n(s)$ theo số lần ghé $N(s)$; bước học $\alpha$ hằng, hoặc không cho để dùng $\alpha_n=1/n$.

**Đầu ra.** Bảng $Q$, bảng đếm $N(s,a)$, và chính sách ε-tham lam theo $Q$.

`MC-ĐIỀU-KHIỂN`$(\gamma,K)$, với $\varepsilon$ và $\alpha$ ở Đầu vào
1. $Q(s,a)\leftarrow0$, $N(s,a)\leftarrow0$ với mọi cặp; $N(s)\leftarrow0$ với mọi $s$.
2. Lặp $K$ lần:
   1. **Sinh lượt:** $(S_0,A_0,R_1,\dots,S_T)\leftarrow$ `SINH-LƯỢT`$(\pi_\varepsilon)$, trong đó ở mỗi bước $A_t\leftarrow$ `CHỌN-ε-THAM-LAM`$(Q,S_t,\varepsilon)$ với bảng $Q$ giữ nguyên trong lượt; nếu lượt bị cắt trước khi kết thúc, bỏ lượt.
   2. **Tính lợi tức:** $(G_0,\dots,G_{T-1})\leftarrow$ `TÍNH-LỢI-TỨC`$(R_1,\dots,R_T,\gamma)$ (Thuật toán 05.9).
   3. **Duyệt xuôi:** $\mathcal V\leftarrow\varnothing$. Với $t=0,1,\dots,T-1$: nếu $(S_t,A_t)\notin\mathcal V$, thêm $(S_t,A_t)$ vào $\mathcal V$ và gọi `CẬP-NHẬT-TRUNG-BÌNH`$(S_t,A_t,G_t)$.
3. Trả $Q$, $N$.

`CHỌN-ε-THAM-LAM`$(Q,s,\varepsilon)$
1. $N(s)\leftarrow N(s)+1$; nếu dùng lịch, $\varepsilon\leftarrow\varepsilon_{N(s)}(s)$.
2. Lấy $\mathcal G_Q(s)=\arg\max_aQ(s,a)$.
3. Rút $a$ theo $\pi_\varepsilon(\cdot\mid s)$ của Định nghĩa 06.5; trả $a$.

`CẬP-NHẬT-TRUNG-BÌNH`$(s,a,g)$
1. $N(s,a)\leftarrow N(s,a)+1$.
2. $Q(s,a)\leftarrow Q(s,a)+\alpha\,[g-Q(s,a)]$, với $\alpha=1/N(s,a)$ khi không cho bước hằng.
:::

Dòng 2.3 là lần ghé đầu tiên của Định nghĩa 05.3 áp cho cặp: $t$ được dùng khi nó là thời điểm nhỏ nhất trong lượt có $(S_t,A_t)=(s,a)$. Với $\alpha_n=1/n$, $Q(s,a)$ là trung bình mẫu các lợi tức đã dùng (Mệnh đề 05.6). Bước cải thiện không có dòng riêng: nó nằm trong `CHỌN-ε-THAM-LAM`, đọc bảng mới ở lượt sau.

::: example Ví dụ 06.8 (Chạy tay MC-ĐIỀU-KHIỂN trên hai lượt)
**Dữ kiện.** Lượt 1 với lợi tức $(\tfrac74,-\tfrac12,-3,-10)$, lượt 2 với lợi tức $(-\tfrac12,-3,-10)$ (Ví dụ 06.1); $\gamma=\tfrac12$, $\varepsilon=\tfrac12$, $\alpha_n=1/n$, $Q=0$.

**Duyệt xuôi.** Mỗi hàng là một bước của dòng 2.3; hàng có lần ghé đầu gọi `CẬP-NHẬT-TRUNG-BÌNH`.

| Lượt | $t$ | $(S_t,A_t)$ | Lần ghé đầu? | $G_t$ | $N(S_t,A_t)$ | $Q(S_t,A_t)$ mới |
|---|---:|---|---|---:|---:|---|
| 1 | 0 | (Mát, nhanh) | có | $\tfrac74$ | $1$ | $0+1\cdot(\tfrac74-0)=\tfrac74$ |
| 1 | 1 | (Nóng, chậm) | có | $-\tfrac12$ | $1$ | $-\tfrac12$ |
| 1 | 2 | (Mát, nhanh) | không | $-3$ | $1$ | giữ $\tfrac74$ |
| 1 | 3 | (Nóng, nhanh) | có | $-10$ | $1$ | $-10$ |
| 2 | 0 | (Mát, chậm) | có | $-\tfrac12$ | $1$ | $-\tfrac12$ |
| 2 | 1 | (Mát, nhanh) | có | $-3$ | $2$ | $\tfrac74+\tfrac12(-3-\tfrac74)=-\tfrac58$ |
| 2 | 2 | (Nóng, nhanh) | có | $-10$ | $2$ | $-10+\tfrac12(-10+10)=-10$ |

**Sau lượt 1.** $Q=(0;\tfrac74;-\tfrac12;-10)$, tham lam là $\pi_1$; chính sách ε-tham lam chọn nhanh ở Mát và chậm ở Nóng với xác suất $\tfrac34$.

**Sau lượt 2.** $Q=(-\tfrac12;-\tfrac58;-\tfrac12;-10)$, tham lam là $\pi_{\mathrm{ch}}$, vì $-\tfrac12>-\tfrac58$ ở Mát.
:::

Lượt 2 có hai bước thăm dò, lái chậm ở Mát rồi lái nhanh ở Nóng, và bước sau nhận $-10$; trung bình của hai lợi tức $\tfrac74$ và $-3$ kéo $Q(\mathrm M,\mathrm{nh})$ xuống dưới $Q(\mathrm M,\mathrm{ch})$, dù $q_*(\mathrm M,\mathrm{nh})=\tfrac72>q_*(\mathrm M,\mathrm{ch})=\tfrac{11}4$. Hai lượt chưa đủ để trung bình ổn định.

::: remark Nhận xét 06.10 (Cài đặt điều khiển Monte Carlo)
- **Bảng.** $Q$ là mảng $\lvert\mathcal S\rvert\times\lvert\mathcal A\rvert$; hàng của trạng thái kết thúc bằng $0$ và không được ghi.
- **Đồng hạng.** Khối khai thác chia đều cho mọi hành động trong $\mathcal G_Q(s)$. Lấy chỉ số đầu tiên của phép `argmax` làm hành động tham lam đổi Định nghĩa 06.5 khi có đồng hạng: với bảng $0$, mọi lượt sẽ thiên về hành động có chỉ số nhỏ.
- **Lần ghé đầu của cặp.** Nhận theo thời điểm nhỏ nhất trong lượt; tập $\mathcal V$ chứa cặp, không chứa trạng thái.
- **Lượt bị cắt.** Lượt dài quá một ngân sách bước bị cắt và bị bỏ, vì không có lợi tức đầy đủ. Trên xe đua, lượt chỉ kết thúc khi xe lái nhanh ở Nóng; dưới chính sách ε-tham lam tâm $\pi_1$, độ dài kỳ vọng tính từ Nóng là $4/\varepsilon$, nên lượt dài ra khi $\varepsilon$ giảm, và một ngân sách bước mỗi lượt là cần thiết. Với lịch $\varepsilon_n(s)=1/N(s)$, lần ghé Nóng thứ $n$ kết thúc lượt với xác suất $\tfrac1{2n}$ khi lái chậm là tham lam ở Nóng, nên lượt kết thúc hầu chắc chắn nhưng có độ dài kỳ vọng vô hạn. Bỏ các lượt bị cắt khi đó chỉ giữ những lượt sớm nhận $-10$, và trung bình của chúng bị chệch xuống.
:::

Độ dài $4/\varepsilon$ đến từ hai phương trình cho số bước kỳ vọng $T_{\mathrm M}$, $T_{\mathrm N}$ tới khi kết thúc. Từ Mát, mỗi bước sang Nóng với xác suất $c=\tfrac12(1-\tfrac\varepsilon2)$, nên $T_{\mathrm M}=1/c+T_{\mathrm N}$. Từ Nóng, $T_{\mathrm N}=1+(1-\tfrac\varepsilon2)\bigl(\tfrac12T_{\mathrm M}+\tfrac12T_{\mathrm N}\bigr)=2+(1-\tfrac\varepsilon2)T_{\mathrm N}$, nên $T_{\mathrm N}=4/\varepsilon$.

Các hàm dưới đây cài đặt Thuật toán 06.9. Bảng là từ điển `Q = {s: [Q(s, a) với a = 0..m−1]}`; với xe đua, chỉ số `0` là chậm, `1` là nhanh. Một lượt là từ điển `{"states": [S_0, …, S_T], "actions": [A_0, …, A_{T−1}], "rewards": [R_1, …, R_T], "terminated": bool}`. Môi trường theo giao diện Gymnasium: `env.reset()` trả $S_0$, `env.step(a)` trả $S_{t+1}$, $R_{t+1}$ và hai cờ kết thúc, bị cắt. `epsilon_greedy_probs` trả phân phối của Định nghĩa 06.5, `epsilon_greedy_action` là `CHỌN-ε-THAM-LAM`, `generate_episode` là `SINH-LƯỢT`, `td_step` là dòng 2 của `CẬP-NHẬT-TRUNG-BÌNH`; `compute_returns` là hàm cùng tên của Bài 05. Trong mã, `n[s][a]` là $N(s,a)$ và `N[s]` là $N(s)$; lịch thăm dò `eps_fn` nhận $N(s)$, lịch bước học `alpha_fn` nhận số thứ tự cập nhật của cặp.

```python fold
def epsilon_greedy_probs(q_row, eps):
    # π_ε(· | s) theo bảng Q: ε/m cho mọi hành động, cộng (1 − ε)/|G_Q(s)| cho hành động trong G_Q(s)
    # q_row = [Q(s, a) với a = 0..m−1]; G_Q(s) = tập hành động đạt cực đại (đồng hạng chia đều)
    m = len(q_row)
    best = max(q_row)
    greedy_set = [a for a in range(m) if q_row[a] == best]
    p = [eps / m] * m
    for a in greedy_set:
        p[a] += (1 - eps) / len(greedy_set)
    return p
```

```python fold
def epsilon_greedy_action(q_row, eps, rng):
    # CHỌN-ε-THAM-LAM: lấy mẫu A ~ π_ε(· | s)
    # với xác suất ε chọn đều trong m hành động; còn lại chọn đều trong tập cực đại G_Q(s)
    m = len(q_row)
    if rng.random() < eps:
        return rng.randrange(m)
    best = max(q_row)
    greedy_set = [a for a in range(m) if q_row[a] == best]
    return rng.choice(greedy_set)
```

```python fold
def generate_episode(env, policy):
    # SINH-LƯỢT(π): chạy policy từ S_0 tới trạng thái kết thúc hoặc tới khi môi trường cắt lượt
    # policy(s) trả một hành động; tác tử chỉ đọc S_t, A_t, R_{t+1}, không đọc hàm động lực p
    s, _ = env.reset()
    ep = {"states": [s], "actions": [], "rewards": []}
    while True:
        a = policy(s)
        s, r, terminated, truncated, _ = env.step(a)
        ep["states"].append(s); ep["actions"].append(a); ep["rewards"].append(r)
        if terminated or truncated:
            ep["terminated"] = terminated        # False: lượt bị cắt ngắn
            return ep
```

```python fold
def td_step(q_old, y, alpha):
    # CẬP-NHẬT-Q: Q(S_t, A_t) ← Q(S_t, A_t) + α δ_t, với sai số TD δ_t = Y_t − Q(S_t, A_t)
    # cùng một khung cho Monte Carlo, Sarsa, Q-learning; chỉ mục tiêu Y khác nhau
    return q_old + alpha * (y - q_old)
```

```python fold
def mc_control(env, states, n_actions, n_episodes, gamma, eps_fn, alpha_fn, rng, first_visit=True):
    # MC-ĐIỀU-KHIỂN: đánh giá bằng trung bình lợi tức của từng cặp, cải thiện ε-tham lam sau mỗi lượt
    # eps_fn(N(s)): ε ở lần ghé thứ N(s) của s; alpha_fn(n) = 1/n cho trung bình mẫu, hằng số cho bước hằng
    Q = {s: [0] * n_actions for s in states}            # Q(s, a) = 0
    n = {s: [0] * n_actions for s in states}            # n(s, a): số lợi tức đã lấy trung bình
    N = {s: 0 for s in states}                          # N(s): số lần ghé s

    def policy(s):                                      # π_ε theo bảng Q, giữ nguyên trong cả lượt
        N[s] += 1
        return epsilon_greedy_action(Q[s], eps_fn(N[s]), rng)

    for k in range(n_episodes):
        ep = generate_episode(env, policy)              # SINH-LƯỢT(π_ε)
        if not ep["terminated"]:
            continue                                    # lượt bị cắt: không có lợi tức đầy đủ, bỏ
        G = compute_returns(ep["rewards"], gamma)       # TÍNH-LỢI-TỨC
        seen = set()
        for t, g in enumerate(G):
            s, a = ep["states"][t], ep["actions"][t]
            if first_visit and (s, a) in seen:
                continue                                # không phải lần ghé đầu của cặp (s, a)
            seen.add((s, a))
            n[s][a] += 1                                # CẬP-NHẬT-TRUNG-BÌNH(s, a, G_t)
            Q[s][a] = td_step(Q[s][a], g, alpha_fn(n[s][a]))   # mục tiêu Y = G_t
    return Q, n
```

Khi các hành động được phát lại từ lượt 1 rồi lượt 2, với phần thưởng và $\gamma$ là `Fraction` của mô-đun `fractions` và `alpha_fn = lambda n: Fraction(1, n)`, `mc_control` trả $(0;\tfrac74;-\tfrac12;-10)$ rồi $(-\tfrac12;-\tfrac58;-\tfrac12;-10)$, như Ví dụ 06.8; với `first_visit=False`, bảng sau hai lượt là $(-\tfrac12;-\tfrac{17}{12};-\tfrac12;-10)$.

<!-- note-topic-id: lec-06-topic-16 -->
### 2.4 Hội tụ và chi phí

Với $\varepsilon$ cố định, nếu bảng ổn định, điều tốt nhất thuật toán có thể đạt là chính sách ε-mềm tốt nhất của Nhận xét 06.8, có giá trị $(\tfrac{140}{67};-\tfrac{112}{67})$ trên xe đua. Muốn tiến tới $\pi_*$, phần thăm dò phải giảm về $0$, nhưng đủ chậm để mọi cặp vẫn được thử mãi.

::: definition Định nghĩa 06.11 (Tham lam trong giới hạn với thăm dò vô hạn, GLIE)
Một dãy chính sách $(\pi_t)$, dùng ở các bước $t=0,1,\dots$ và lập theo các bảng $Q_t$, là **tham lam trong giới hạn với thăm dò vô hạn** (greedy in the limit with infinite exploration, GLIE) nếu có hai thuộc tính, hầu chắc chắn:

- **thăm dò vô hạn:** mọi cặp $(s,a)$ được chọn vô hạn lần;
- **tham lam trong giới hạn:** ở mỗi trạng thái $s$, xác suất chọn hành động không tham lam tiến về $0$, tức $\pi_t(\mathcal G_{Q_t}(s)\mid s)\to1$ khi $t\to\infty$.
:::

::: example Ví dụ 06.9 (Hai lịch thăm dò theo số lần ghé)
**Dữ kiện.** Ở lần ghé thứ $n$ của trạng thái $s$, tức $n=N(s)$, dùng chính sách ε-tham lam với $\varepsilon_n(s)$; mỗi trạng thái được ghé vô hạn lần; $m=2$.

**Lịch $\varepsilon_n(s)=1/n$.** Ở lần ghé thứ $n$, mỗi hành động có xác suất ít nhất $\tfrac1{2n}$, nên xác suất một hành động cho trước không được chọn ở lần ghé nào từ lần $n_0$ trở đi không vượt
$$
\prod_{n\ge n_0}\Bigl(1-\frac1{2n}\Bigr)\le\exp\Bigl(-\sum_{n\ge n_0}\frac1{2n}\Bigr)=0 .
$$
Thăm dò vô hạn thỏa. Khối trên hành động tham lam là $1-\tfrac1{2n}\to1$ khi có một hành động tham lam, nên tham lam trong giới hạn cũng thỏa.

**Lịch $\varepsilon$ cố định bằng $\tfrac12$** không thỏa tham lam trong giới hạn: hành động không tham lam ở Mát luôn có xác suất $\tfrac14$.

**Lịch $\varepsilon_n(s)=1/n^2$** không thỏa thăm dò vô hạn trên xe đua. Ở lần ghé thứ $n$, hành động không tham lam được chọn với xác suất không vượt $\tfrac1{2n^2}$, và $\sum_n\tfrac1{2n^2}=\tfrac{\pi^2}{12}<\infty$, nên theo bổ đề Borel–Cantelli thứ nhất chỉ có hữu hạn lần chọn không tham lam, hầu chắc chắn. Lái nhanh ở Nóng nhận $-10$ ở mỗi lần thử, thấp hơn mọi ước lượng của lái chậm ở Nóng, nên nó không trở lại thành tham lam, và sau một thời điểm không được chọn nữa.
:::

Lịch $1/n$ đếm theo lần ghé trạng thái, không theo số thứ tự lượt: trên xe đua, một lượt có thể ghé Nóng nhiều lần, và mỗi lần ghé là một lần thử.

::: remark Nhận xét 06.12 (Điểm dừng với ε cố định, hội tụ với GLIE và chi phí của điều khiển Monte Carlo)
- **ε cố định.** Nếu bảng $Q$ ổn định thì bước cải thiện không đổi chính sách, và chính sách là chính sách ε-mềm tốt nhất (Nhận xét 06.8).
- **GLIE.** Với khởi đầu thăm dò, hội tụ của điều khiển Monte Carlo là một câu hỏi mở (Sutton và Barto 2018, tr. 99); với chính sách ε-mềm và GLIE, sách này cũng không nêu định lý. Chỗ khó là các lợi tức trong một ô của $Q$ đến từ nhiều chính sách khác nhau, nên chúng không có chung kỳ vọng $q_\pi$, và Mệnh đề 06.7, vốn cần $q_\pi$ đúng, không áp được cho bảng trung bình.
- **Chệch và phương sai.** Với chính sách cố định và lượt không bị bỏ, mỗi lợi tức là mẫu không chệch của $q_\pi(s,a)$, nhưng phương sai lớn: hai lượt của Ví dụ 06.1, cả hai khả dĩ dưới $\pi_{\mathrm{deu}}$, cho (Mát, nhanh) hai lợi tức $\tfrac74$ và $-3$.
- **Chi phí.** Mỗi lượt tốn $O(T\,m)$ phép tính, vì mỗi lần chọn đọc một hàng $Q(S_t,\cdot)$; bộ nhớ $O(\lvert\mathcal S\rvert m)$ cho $Q$ và $N$, cộng $O(T)$ cho lượt đang giữ; mọi cập nhật chờ lượt kết thúc.
:::

**Câu hỏi tự kiểm tra.**

1. Với $\varepsilon=\tfrac12$, phân phối $(0{,}1;0{,}9)$ ở Mát có là ε-mềm không? Có là ε-tham lam theo bảng nào không?
2. Với $\varepsilon=\tfrac12$, cải thiện ε-tham lam trên xe đua dừng ở giá trị $(\tfrac{140}{67};-\tfrac{112}{67})$ (Ví dụ 06.6). Ở Mát, giá trị này thấp hơn $v_*(\mathrm M)$ bao nhiêu? Tắt thăm dò thì chính sách thu được bao nhiêu?
3. Đổi lịch của Ví dụ 06.9 thành $\varepsilon_n(s)=1/\sqrt n$. Hai thuộc tính GLIE còn thỏa không? Giải thích.

::: solution Lời giải câu hỏi tự kiểm tra
1. Không là ε-mềm, vì $0{,}1<\tfrac\varepsilon2=\tfrac14$; do đó cũng không là ε-tham lam, vì mọi chính sách ε-tham lam đều ε-mềm.
2. $v_*(\mathrm M)-\tfrac{140}{67}=\tfrac72-\tfrac{140}{67}=\tfrac{469-280}{134}=\tfrac{189}{134}\approx1{,}41$: đó là giá của thăm dò ở Mát. Chính sách dừng có tâm $\pi_1=\pi_*$, nên tắt thăm dò cho $v_{\pi_1}(\mathrm M)=\tfrac72$.
3. Còn thỏa. Mỗi hành động có xác suất ít nhất $\tfrac1{2\sqrt n}$ ở lần ghé thứ $n$, và $\sum_n\tfrac1{2\sqrt n}=\infty$, nên tích như Ví dụ 06.9 bằng $0$; $\varepsilon_n\to0$ nên khối tham lam tiến về $1$.
:::

Mọi cập nhật của Thuật toán 06.9 chờ lượt kết thúc, và dưới chính sách ε-tham lam tâm $\pi_1$, lượt từ Nóng dài trung bình $4/\varepsilon$ bước.

<!-- note-topic-id: lec-06-topic-04 -->
## 3. Sarsa: mục tiêu một bước theo chính sách

Dưới $\pi_{\mathrm{ch}}$, và cả dưới $\pi_*=\pi_1$, lượt bắt đầu ở Mát không bao giờ vào Quá nhiệt, vì chỉ lái nhanh ở Nóng dẫn tới đó. Monte Carlo khi đó không có lợi tức nào để lấy trung bình, dù $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=2$ hoàn toàn xác định.

![Lượt 1 trên trục thời gian với bốn chuyển. Hàng Monte Carlo: ba ô được cập nhật cùng lúc sau bước thứ tư. Hàng Sarsa: mỗi chuyển cập nhật một ô ngay sau khi xảy ra. Dòng dưới: dưới chính sách luôn chậm, lượt từ Mát không kết thúc.](img/lec-06/update-times-ctrl-deck.svg)

Trên lượt 1, hai hàng của hình cập nhật cùng các ô, chỉ khác thời điểm.

### 3.1 Mục tiêu một bước cho giá trị hành động

Nhắc lại Định nghĩa 05.16 và Hệ quả 03.6: TD(0) thay $G_t$ bằng $R_{t+1}+\gamma V(S_{t+1})$, và $q_\pi$ thỏa $q_\pi(s,a)=\mathbb E_\pi[R_{t+1}+\gamma q_\pi(S_{t+1},A_{t+1})\mid S_t=s,A_t=a]$. Đặt phép thay đó lên cặp: sau một chuyển, cộng phần thưởng với giá trị ước lượng của cặp kế tiếp mà chính sách chọn.

::: example Ví dụ 06.10 (Một bước Sarsa trên chuyển đầu của lượt 1)
**Dữ kiện.** Chuyển đầu của lượt 1: $S_0=\mathrm M$, $A_0=\mathrm{nh}$, $R_1=2$, $S_1=\mathrm N$; hành động kế tiếp chọn ở Nóng là $A_1=\mathrm{ch}$; $Q=0$, $\alpha=\tfrac12$, $\gamma=\tfrac12$.

**Mục tiêu.** $Y_0=R_1+\gamma Q(S_1,A_1)=2+\tfrac12\cdot0=2$.

**Sai số.** $\delta_0=Y_0-Q(\mathrm M,\mathrm{nh})=2-0=2$.

**Giá trị mới.** $Q(\mathrm M,\mathrm{nh})\leftarrow0+\tfrac12\cdot2=1$.

Bảng đổi sau một chuyển, ba bước trước khi lượt kết thúc. Con số trùng $V(\mathrm M)=1$ của Ví dụ 05.8, vì bảng đầu và bước học như nhau.
:::

![Bộ năm của chuyển đầu lượt 1: Mát, nhanh, phần thưởng 2, Nóng, chậm. Mục tiêu Y bằng 2 cộng một nửa Q(Nóng, chậm), bằng 2; Q(Mát, nhanh) mới bằng 0 cộng một nửa của 2 trừ 0, bằng 1.](img/lec-06/sarsa-backup-deck.svg)

Mỗi cập nhật dùng năm đại lượng $(S_t,A_t,R_{t+1},S_{t+1},A_{t+1})$ trên hình; tên Sarsa ghép chữ đầu của trạng thái, hành động, phần thưởng, trạng thái, hành động (state–action–reward–state–action).

::: definition Định nghĩa 06.13 (Mục tiêu Sarsa và sai số TD)
Cho bộ năm $(S_t,A_t,R_{t+1},S_{t+1},A_{t+1})$, với $A_{t+1}$ do chính sách đang dùng chọn ở $S_{t+1}$, và bảng hiện tại $Q$. **Mục tiêu Sarsa** (Sarsa target) và **sai số TD** (TD error) của cặp là

$$
Y_t=\underbrace{R_{t+1}}_{\text{(1)}}+\underbrace{\gamma\,Q(S_{t+1},A_{t+1})}_{\text{(2)}},\qquad
\delta_t=Y_t-\underbrace{Q(S_t,A_t)}_{\text{(3)}},
$$

với $Y_t=R_{t+1}$ khi $S_{t+1}$ là trạng thái kết thúc.
:::

Số hạng (1) là phần thưởng một bước đã quan sát; (2) là giá trị ước lượng chiết khấu của cặp kế tiếp, đứng chỗ $\gamma G_{t+1}$ chưa biết; (3) là ước lượng hiện tại của cặp được cập nhật. Mục tiêu Sarsa là mục tiêu TD của Định nghĩa 05.16 đặt trên cặp: thay $V(S_{t+1})$ bằng $Q(S_{t+1},A_{t+1})$. Khi $Q=q_\pi$ và $A_{t+1}\sim\pi(\cdot\mid S_{t+1})$, Hệ quả 03.6 cho $\mathbb E[Y_t\mid S_t,A_t]=q_\pi(S_t,A_t)$. Trên lượt 1, ở $t=1$ với bảng sau Ví dụ 06.10, $Y_1=1+\tfrac12Q(\mathrm M,\mathrm{nh})=1+\tfrac12\cdot1=\tfrac32$; ở $t=3$, $S_4=\mathrm Q$ kết thúc, nên $Y_3=R_4=-10$.

<!-- note-topic-id: lec-06-topic-17 -->
### 3.2 Thuật toán Sarsa và cài đặt

::: algorithm Thuật toán 06.14 (Sarsa dạng bảng, SARSA)
**Đầu vào.** Môi trường chạy được, không đọc $p$; $0\le\gamma<1$; số lượt $K$; $\varepsilon$ cố định hoặc lịch $\varepsilon_n(s)$; bước học $\alpha$ hằng hoặc lịch $\alpha_n(s,a)$; số bước tối đa $L$ mỗi lượt.

**Đầu ra.** Bảng $Q$, bảng đếm $N(s,a)$.

`SARSA`$(\gamma,K,L)$, với $\varepsilon$ và $\alpha$ ở Đầu vào
1. $Q(s,a)\leftarrow0$, $N(s,a)\leftarrow0$ với mọi cặp; $N(s)\leftarrow0$ với mọi $s$.
2. Lặp $K$ lần:
   1. **Bắt đầu lượt:** quan sát $S_0$; $A_0\leftarrow$ `CHỌN-ε-THAM-LAM`$(Q,S_0,\varepsilon)$; $t\leftarrow0$.
   2. **Tương tác:** thực hiện $A_t$, quan sát $R_{t+1}$, $S_{t+1}$.
   3. **Chọn trước:** nếu $S_{t+1}$ không kết thúc, $A_{t+1}\leftarrow$ `CHỌN-ε-THAM-LAM`$(Q,S_{t+1},\varepsilon)$.
   4. **Cập nhật:** $y\leftarrow$ `MỤC-TIÊU-SARSA`$(R_{t+1},S_{t+1},A_{t+1})$; `CẬP-NHẬT-Q`$(S_t,A_t,y)$.
   5. **Kiểm dừng lượt:** nếu $S_{t+1}$ kết thúc hoặc $t+1=L$, sang lượt mới; ngược lại $t\leftarrow t+1$, quay lại dòng 2.2.
3. Trả $Q$, $N$.

`MỤC-TIÊU-SARSA`$(r,s',a')$
1. Nếu $s'$ kết thúc, trả $r$; ngược lại trả $r+\gamma Q(s',a')$.

`CẬP-NHẬT-Q`$(s,a,y)$
1. $N(s,a)\leftarrow N(s,a)+1$; $\alpha\leftarrow\alpha_{N(s,a)}(s,a)$ khi dùng lịch.
2. $Q(s,a)\leftarrow Q(s,a)+\alpha\,[y-Q(s,a)]$.
:::

So với TD(0) (Thuật toán 05.18), đơn vị cập nhật là cặp. So với Thuật toán 06.9, ba dòng đổi: `TÍNH-LỢI-TỨC` và duyệt xuôi bị bỏ; hành động kế tiếp được chọn ở dòng 2.3, trước cập nhật, để mục tiêu dùng đúng hành động sẽ thực hiện; `MỤC-TIÊU-SARSA` và `CẬP-NHẬT-Q` chạy sau mỗi chuyển. `CẬP-NHẬT-TRUNG-BÌNH` của Thuật toán 06.9 là `CẬP-NHẬT-Q` với $y=G_t$: cả hai thuật toán dùng khung $Q\leftarrow Q+\alpha[Y-Q]$, chỉ khác mục tiêu $Y$.

::: example Ví dụ 06.11 (Chạy tay Sarsa trên hai lượt)
**Dữ kiện.** Lượt 1 rồi lượt 2 của Ví dụ 06.1; $Q=0$, $\alpha=\tfrac12$, $\gamma=\tfrac12$, $\varepsilon=\tfrac12$.

**Lượt 1.** Mỗi hàng là một lần chạy dòng 2.2–2.4; bộ năm ghi $(S_t,A_t,R_{t+1},S_{t+1},A_{t+1})$.

| $t$ | Bộ năm | $Y_t$ | $\delta_t$ | Giá trị mới |
|---:|---|---|---:|---|
| 0 | $(\mathrm M,\mathrm{nh},2,\mathrm N,\mathrm{ch})$ | $2+\tfrac12\cdot0=2$ | $2$ | $Q(\mathrm M,\mathrm{nh})=0+\tfrac12\cdot2=1$ |
| 1 | $(\mathrm N,\mathrm{ch},1,\mathrm M,\mathrm{nh})$ | $1+\tfrac12\cdot1=\tfrac32$ | $\tfrac32$ | $Q(\mathrm N,\mathrm{ch})=\tfrac34$ |
| 2 | $(\mathrm M,\mathrm{nh},2,\mathrm N,\mathrm{nh})$ | $2+\tfrac12\cdot0=2$ | $1$ | $Q(\mathrm M,\mathrm{nh})=1+\tfrac12\cdot1=\tfrac32$ |
| 3 | $(\mathrm N,\mathrm{nh},-10,\mathrm Q,\text{–})$ | $-10$ | $-10$ | $Q(\mathrm N,\mathrm{nh})=-5$ |

Sau lượt 1, $Q=(0;\tfrac32;\tfrac34;-5)$, tham lam là $\pi_1$.

**Lượt 2.** Ba chuyển cho $Y_0=1+\tfrac12\cdot\tfrac32=\tfrac74$ và $Q(\mathrm M,\mathrm{ch})=\tfrac78$; $Y_1=2+\tfrac12\cdot(-5)=-\tfrac12$, $\delta_1=-2$ và $Q(\mathrm M,\mathrm{nh})=\tfrac12$; $Y_2=-10$ và $Q(\mathrm N,\mathrm{nh})=-\tfrac{15}2$. Sau lượt 2, $Q=(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$, tham lam là $\pi_{\mathrm{ch}}$.
:::

Ở $t=2$ của lượt 1, hành động kế tiếp là bước thăm dò lái nhanh ở Nóng, và mục tiêu đọc $Q(\mathrm N,\mathrm{nh})=0$; ở $t=1$ của lượt 2, mục tiêu đọc $Q(\mathrm N,\mathrm{nh})=-5$, kết quả của bước thăm dò ở lượt trước. Mục tiêu Sarsa chấm điểm cả những bước thăm dò mà chính sách sẽ thực hiện.

::: remark Nhận xét 06.15 (Kết thúc lượt, cắt ngắn và hết ngân sách)
- **Chuyển vào trạng thái kết thúc.** Mục tiêu là $R_{t+1}$, không chọn $A_{t+1}$, như $t=3$ của lượt 1.
- **Lượt bị cắt.** Ở điểm cắt $L$, $S_L$ không kết thúc, nên $A_L$ vẫn được chọn và mục tiêu vẫn đọc $Q(S_L,A_L)$, như TD(0) ở Nhận xét 05.19. Dưới chính sách luôn chậm, Sarsa cập nhật $Q(\mathrm M,\mathrm{ch})$ ở mọi chuyển dù lượt không kết thúc, với điểm bất động $1/(1-\gamma)=2=q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})$.
- **Hết ngân sách.** Khi ngân sách là số chuyển, thuật toán có thể dừng giữa lượt; các cập nhật đã làm vẫn đúng nghĩa, vì không cập nhật nào chờ phần còn lại của lượt.
:::

Hàm cài đặt chọn $A_{t+1}$ một lần, dùng nó trong mục tiêu, rồi thực hiện đúng hành động đó ở bước sau; nếu chọn lại $A_{t+1}$ sau cập nhật, hành động thực hiện không còn là hành động mục tiêu đã đọc. Bước học theo $N(s,a)$ cần một bộ đếm riêng cho mỗi cặp.

`sarsa_target` là `MỤC-TIÊU-SARSA`; `sarsa` là Thuật toán 06.14 và dùng lại `epsilon_greedy_action`, `td_step`. Trạng thái kết thúc không có hàng trong `Q`, nên `Q.get(s2)` trả `None` và `sarsa_target` khi đó trả $R_{t+1}$ mà không đọc hàng.

```python fold
def sarsa_target(r, q_next_row, a_next, gamma, terminal):
    # MỤC-TIÊU-SARSA: Y_t = R_{t+1} + γ Q(S_{t+1}, A_{t+1})
    # khi S_{t+1} là trạng thái kết thúc, Y_t = R_{t+1} (không có A_{t+1})
    return r if terminal else r + gamma * q_next_row[a_next]
```

```python fold
def sarsa(env, states, n_actions, n_episodes, gamma, eps_fn, alpha_fn, rng):
    # SARSA: cập nhật sau mỗi chuyển với mục tiêu R + γ Q(S', A'), A' do chính π_ε chọn
    # eps_fn(N(s)): ε ở lần ghé thứ N(s) của s; alpha_fn(n): bước học của cập nhật thứ n của cặp
    Q = {s: [0] * n_actions for s in states}            # Q(s, a) = 0
    n = {s: [0] * n_actions for s in states}            # n(s, a): số cập nhật đã làm
    N = {s: 0 for s in states}                          # N(s): số lần ghé s

    def choose(s):                                      # CHỌN-ε-THAM-LAM(Q, s, ε)
        N[s] += 1
        return epsilon_greedy_action(Q[s], eps_fn(N[s]), rng)

    for k in range(n_episodes):
        s, _ = env.reset()
        a = choose(s)                                   # A_0 ~ π_ε(· | S_0)
        while True:
            s2, r, terminated, truncated, _ = env.step(a)
            a2 = None if terminated else choose(s2)     # chọn A' trước khi cập nhật
            y = sarsa_target(r, Q.get(s2), a2, gamma, terminated)
            n[s][a] += 1
            Q[s][a] = td_step(Q[s][a], y, alpha_fn(n[s][a]))   # CẬP-NHẬT-Q(s, a, y, α)
            if terminated or truncated:                 # lượt bị cắt vẫn bootstrap ở điểm cắt
                break
            s, a = s2, a2                               # dùng đúng A' đã chọn ở bước sau
    return Q, n
```

Phát lại lượt 1 rồi lượt 2 với $\alpha=\tfrac12$, `sarsa` trả $(0;\tfrac32;\tfrac34;-5)$ sau lượt 1 và $(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$ sau lượt 2, như Ví dụ 06.11.

<!-- note-topic-id: lec-06-topic-06 -->
### 3.3 Hội tụ, ε cố định và chi phí

Các định lý hội tụ của chương có chung một nhóm giả thiết về môi trường và dữ liệu.

::: remark Nhận xét 06.16 (Giả thiết nền của các định lý hội tụ)
- MDP hữu hạn với hàm động lực không đổi theo thời gian, phần thưởng bị chặn, $0\le\gamma<1$.
- Biểu diễn bảng với $Q_0$ hữu hạn.
- Khi $(S_t,A_t)=(s,a)$, mẫu $(R_{t+1},S_{t+1})$ có phân phối $p(\cdot,\cdot\mid s,a)$, bất kể lịch sử trước đó: đây là tính Markov của trạng thái.
- Bước học của mỗi cập nhật được chọn từ thông tin có trước mẫu dùng cho cập nhật đó.

Xe đua với $\gamma=\tfrac12$ thỏa mọi giả thiết nền.
:::

Mỗi ô của bảng là một dãy ước lượng riêng, nhận một mẫu ở mỗi lần cặp của nó được cập nhật, nên điều kiện trên bước học phải đặt cho từng cặp.

::: definition Định nghĩa 06.17 (Điều kiện Robbins–Monro theo cặp)
Lịch bước học $\alpha_n(s,a)\in(0,1]$, dùng ở lần cập nhật thứ $n$ của cặp $(s,a)$, thỏa **điều kiện Robbins–Monro theo cặp** (per-pair Robbins–Monro conditions) nếu với mọi cặp,

$$
\sum_{n\ge1}\alpha_n(s,a)=\infty,\qquad\sum_{n\ge1}\alpha_n(s,a)^2<\infty .
$$
:::

Đây là điều kiện của Định lý 05.23 đặt cho từng cặp thay cho từng trạng thái. Lịch $\alpha_n(s,a)=1/N(s,a)$ thỏa cả hai tổng. Bước hằng $\alpha=\tfrac12$ của Ví dụ 06.11 không thỏa: $\sum_n\tfrac14=\infty$, nên ô dao động mãi quanh kỳ vọng của mục tiêu khi mục tiêu còn ngẫu nhiên. Một lịch đếm theo thời gian chung, $\alpha_t=1/(t+1)$, cũng có thể không thỏa: một cặp được cập nhật ở các bước $t=2^n$ nhận bước học $1/(2^n+1)$, có tổng hữu hạn.

::: theorem Định lý 06.18 (Hội tụ của Sarsa dạng bảng với GLIE; Singh, Jaakkola, Littman và Szepesvári 2000; Szepesvári 2010, tr. 67)
**Giả thiết.** Các giả thiết nền của Nhận xét 06.16. Thuật toán 06.14 chạy không giới hạn số chuyển, với $A_{t+1}$ rút theo $\pi_t(\cdot\mid S_{t+1})$, trong đó $\pi_t$ lập từ bảng $Q_t$. Dãy chính sách $(\pi_t)$ là GLIE (Định nghĩa 06.11). Bước học thỏa Định nghĩa 06.17.

**Kết luận.** $Q_t(s,a)\to q_*(s,a)$ hầu chắc chắn với mọi cặp, và chính sách tham lam theo $Q_t$ là tối ưu từ một thời điểm ngẫu nhiên trở đi.
:::

Vì tập hành động hữu hạn, khi $Q_t\to q_*$ thì sau một thời điểm ngẫu nhiên mọi hành động tham lam theo $Q_t$ đều tối ưu; thuộc tính tham lam trong giới hạn khi đó đưa khối xác suất của $\pi_t$ vào các hành động tối ưu. Thời điểm đó không biết trước.

Với $\varepsilon$ cố định, GLIE không thỏa, và Định lý 06.18 không áp dụng. Thay vào đó ta tìm điểm dừng: một bảng mà ở mọi cặp gia số kỳ vọng $\mathbb E[Y_t-Q(S_t,A_t)\mid S_t,A_t]$ bằng $0$.

::: remark Nhận xét 06.19 (Sarsa với ε cố định; chi phí)
Với $\varepsilon$ cố định, nếu bảng Sarsa ổn định ở $Q$ thì mục tiêu kỳ vọng ở mọi cặp bằng $Q$, nên $Q=q_{\tilde\pi}$ với $\tilde\pi$ là chính sách ε-tham lam theo chính $Q$. Chính sách $\tilde\pi$ khi đó là chính sách ε-mềm tốt nhất (Nhận xét 06.8; Sutton và Barto 2018, §5.4). Sarsa với $\varepsilon$ cố định vì vậy học giá trị của chính sách đang thăm dò, không phải $q_*$. Mỗi chuyển tốn $O(m)$ phép tính và bộ nhớ $O(\lvert\mathcal S\rvert m)$, không giữ lượt.
:::

::: example Ví dụ 06.12 (Điểm dừng của Sarsa với $\varepsilon=\tfrac12$ và $\varepsilon=\tfrac23$)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $\varepsilon$ cố định; điểm dừng là $q$ của chính sách ε-tham lam theo chính nó.

**$\varepsilon=\tfrac12$.** Chính sách tâm $\pi_1$ của Ví dụ 06.6 có $q=(\tfrac{137}{67};\tfrac{141}{67};\tfrac{74}{67};-10)$; tham lam theo bảng này vẫn là $\pi_1$, nên đây là điểm dừng, và chính sách tham lam theo nó là $\pi_*$.

**$\varepsilon=\tfrac23$, tâm $\pi_{\mathrm{ch}}$.** Chính sách chọn chậm với xác suất $\tfrac23$ ở cả hai trạng thái. Phương trình Bellman kỳ vọng:

$$
\begin{aligned}
v(\mathrm M)&=\tfrac23\bigl(1+\tfrac12v(\mathrm M)\bigr)+\tfrac13\bigl(2+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N)\bigr),\\
v(\mathrm N)&=\tfrac23\bigl(1+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N)\bigr)+\tfrac13\cdot(-10).
\end{aligned}
$$

Rút gọn, $7v(\mathrm M)=16+v(\mathrm N)$ và $5v(\mathrm N)=-16+v(\mathrm M)$, nên $v=(\tfrac{32}{17};-\tfrac{48}{17})$. Theo Mệnh đề 03.3, $q=(\tfrac{33}{17};\tfrac{30}{17};\tfrac{13}{17};-10)$. Tham lam theo bảng này chọn chậm ở cả hai trạng thái, đúng tâm đã giả sử, nên đây là điểm dừng; chính sách tham lam theo nó là $\pi_{\mathrm{ch}}$, khác $\pi_*$.

**Ngưỡng.** Với $\varepsilon=\tfrac6{11}$ và tâm $\pi_{\mathrm{ch}}$, $q=(2;2;1;-10)$: hai hành động ở Mát đồng hạng. Dưới ngưỡng, điểm dừng chọn nhanh ở Mát; trên ngưỡng, chọn chậm.
:::

![Đường hiệu q(Mát, nhanh) trừ q(Mát, chậm) tại điểm dừng của Sarsa theo ε: ba phần tư ở ε bằng 0, 4/67 ở ε một nửa, bằng 0 ở ε 6/11, âm 3/17 ở ε hai phần ba, âm 10/17 ở ε bằng 1.](img/lec-06/eps-threshold-deck.svg)

Hình nối năm điểm: ở $\varepsilon=0$ hiệu là $q_*(\mathrm M,\mathrm{nh})-q_*(\mathrm M,\mathrm{ch})=\tfrac34$; ở $\varepsilon=1$ là hiệu của $q_{\pi_{\mathrm{deu}}}$, $-\tfrac{10}{17}$. Với $\varepsilon$ lớn, lái nhanh ở Mát đưa xe sang Nóng, nơi chính sách thăm dò vẫn lái nhanh với xác suất $\tfrac\varepsilon2$ và nhận $-10$; Sarsa tính cả rủi ro đó vào giá trị của lái nhanh.

| Tiêu chí | Điều khiển Monte Carlo | Sarsa |
|---|---|---|
| Mục tiêu $Y_t$ | $G_t$ | $R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$ |
| Cập nhật lúc nào | sau khi lượt kết thúc | sau mỗi chuyển |
| Cần lượt kết thúc | có | không |
| Chệch so với $q_\pi$ | không, khi chính sách cố định và không bỏ lượt nào | có, khi $Q\ne q_\pi$ |
| Hội tụ về $q_*$ | câu hỏi mở (Sutton và Barto 2018, tr. 99) | Định lý 06.18 |
| Chi phí mỗi chuyển | $O(m)$, thêm $O(T)$ bộ nhớ cho lượt | $O(m)$ |

**Trong thực hành.** Notebook thực hành chạy Sarsa trên bảng $2\,187\times4$ của Lunar Lander với $\varepsilon$ giảm về $0{,}05$ rồi giữ nguyên và bước học $\max(0{,}05;\,n^{-0{,}6})$ (notebook, mục 10). Khối trên hành động tham lam dừng ở $1-0{,}05+\tfrac{0{,}05}4=0{,}9625$, nên GLIE không thỏa, và bước học có sàn nên $\sum_n\alpha_n^2=\infty$. Bảng của notebook vì vậy nằm ngoài Định lý 06.18; với $\varepsilon$ gần cố định, Nhận xét 06.19 cho biết nó nghiêng về giá trị của chính sách đang thăm dò.

**Câu hỏi tự kiểm tra.**

1. Bước học hằng $\alpha=0{,}1$ có thỏa Định nghĩa 06.17 không? Định lý 06.18 có áp dụng không?
2. Ở $t=3$ của lượt 1, vì sao Sarsa không cần $A_4$? Nếu lượt bị cắt ở $L=3$, mục tiêu ở $t=2$ đọc ô nào?
3. Với $\varepsilon=\tfrac23$ cố định, chính sách tham lam theo điểm dừng của Sarsa có là chính sách tối ưu không?

::: solution Lời giải câu hỏi tự kiểm tra
1. Không: $\sum_n0{,}01=\infty$ vi phạm tổng thứ hai, nên Định lý 06.18 không áp dụng. Với bước hằng, một ô có mục tiêu ngẫu nhiên dao động mãi quanh kỳ vọng của mục tiêu.
2. $S_4=\mathrm Q$ là trạng thái kết thúc, nên $Y_3=R_4=-10$ theo Định nghĩa 06.13, và lượt dừng. Nếu lượt bị cắt ở $L=3$, $S_3=\mathrm N$ không kết thúc, nên $A_3=\mathrm{nh}$ vẫn được chọn và $Y_2=2+\tfrac12Q(\mathrm N,\mathrm{nh})$, như Nhận xét 06.15.
3. Không. Theo Ví dụ 06.12, điểm dừng có $q(\mathrm M,\cdot)=(\tfrac{33}{17};\tfrac{30}{17})$, nên chính sách tham lam lái chậm ở Mát, trong khi $\pi_*$ lái nhanh ở Mát.
:::

Với $\varepsilon=\tfrac23$ cố định, điểm dừng của Sarsa có $q(\mathrm M,\cdot)=(\tfrac{33}{17};\tfrac{30}{17})$ và chọn chậm ở Mát, còn $q_*(\mathrm M,\cdot)=(\tfrac{11}4;\tfrac72)$ chọn nhanh: mục tiêu Sarsa đánh giá chính sách đang thăm dò, không đánh giá chính sách tham lam sẽ dùng sau khi học.

<!-- note-topic-id: lec-06-topic-05 -->
## 4. Q-learning: học khác chính sách

Khi học, tác tử phải thăm dò; sau khi học, chính sách được dùng là chính sách tham lam, không thăm dò. Hình dưới đặt điểm dừng của Sarsa với $\varepsilon=\tfrac23$ cạnh $q_*$ ở Mát. Chúng ta cần một mục tiêu đánh giá chính sách tham lam trong khi dữ liệu vẫn do chính sách thăm dò sinh ra.

![Hai cặp thanh giá trị hành động ở Mát. Trái, điểm dừng của Sarsa với ε hai phần ba cố định: chậm 33/17, nhanh 30/17, chọn chậm. Phải, giá trị tối ưu: chậm 11/4, nhanh 7/2, chọn nhanh.](img/lec-06/sarsa-vs-qstar-bars-deck.svg)

<!-- note-topic-id: lec-06-topic-19 -->
### 4.1 Chính sách hành vi và chính sách đích

Hai vai của chính sách trong Sarsa có thể tách ra: chính sách chọn hành động khi tương tác, và chính sách mà mục tiêu cập nhật đánh giá.

::: definition Định nghĩa 06.20 (Chính sách hành vi, chính sách đích; học theo và khác chính sách)
- **Chính sách hành vi** (behavior policy) $b$ là chính sách chọn các hành động sinh ra dữ liệu.
- **Chính sách đích** (target policy) $\pi$ là chính sách mà mục tiêu cập nhật ước lượng giá trị.
- Một phương pháp **học khác chính sách** (off-policy learning) khi nó ước lượng giá trị của $\pi$ từ dữ liệu do $b$ sinh, với $b$ được phép khác $\pi$.
- **Học theo chính sách** (on-policy learning) là trường hợp riêng $b=\pi$: chính sách được đánh giá cũng là chính sách sinh dữ liệu.
:::

Sarsa học theo chính sách: $A_{t+1}$ trong mục tiêu do chính $\pi_\varepsilon$ chọn, nên $\pi=b=\pi_\varepsilon$. Monte Carlo của Bài 05, đánh giá $\pi_{\mathrm{deu}}$ từ các lượt sinh bởi $\pi_{\mathrm{deu}}$, cũng học theo chính sách. Đánh giá $\pi_1$ bằng trung bình lợi tức của các lượt sinh bởi $\pi_{\mathrm{deu}}$ thì không: dữ liệu đến từ $b=\pi_{\mathrm{deu}}\ne\pi_1$, nên trung bình đó có kỳ vọng $v_{\pi_{\mathrm{deu}}}(\mathrm M)=\tfrac{24}{17}$, không phải $v_{\pi_1}(\mathrm M)=\tfrac72$. DQN có hành vi ε-tham lam và mục tiêu đánh giá chính sách tham lam theo mạng; vì học khác chính sách, nó cập nhật được từ các chuyển cũ đã lưu lại (Sutton và Barto 2018, §16.5, tr. 438).

![Chính sách hành vi b chọn hành động, môi trường trả mẫu chuyển; mẫu chuyển cùng bảng Q cho mục tiêu theo chính sách đích π, rồi cập nhật Q.](img/lec-06/behavior-target.svg)

Trên hình, $b$ chỉ đứng ở nhánh sinh dữ liệu; $\pi$ chỉ đứng ở nhánh tính mục tiêu.

<!-- note-topic-id: lec-06-topic-20 -->
### 4.2 Mục tiêu cực đại

Nhắc lại Hệ quả 03.18: $q_*(s,a)=\mathbb E[R_{t+1}+\gamma\max_{a'}q_*(S_{t+1},a')\mid S_t=s,A_t=a]$. Kỳ vọng này chỉ lấy theo môi trường, không theo chính sách nào. Thay $Q(S_{t+1},A_{t+1})$ của mục tiêu Sarsa bằng $\max_{a'}Q(S_{t+1},a')$ cho một mục tiêu có chính sách đích tham lam, bất kể $A_{t+1}$ do hành vi chọn là gì.

::: example Ví dụ 06.13 (Một bước Q-learning trên chuyển $t=2$ của lượt 1)
**Dữ kiện.** Chuyển $(\mathrm M,\mathrm{nh},2,\mathrm N)$; ngay trước cập nhật, $Q(\mathrm M,\mathrm{nh})=1$, $Q(\mathrm N,\cdot)=(\tfrac34;0)$; $\alpha=\tfrac12$, $\gamma=\tfrac12$.

**Mục tiêu.** $Y_2=2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$.

**Sai số.** $\delta_2=\tfrac{19}8-1=\tfrac{11}8$.

**Giá trị mới.** $Q(\mathrm M,\mathrm{nh})\leftarrow1+\tfrac12\cdot\tfrac{11}8=\tfrac{27}{16}$.

Trên cùng chuyển và cùng bảng, Sarsa dùng hành động kế tiếp lái nhanh và cho $Y_2=2$, giá trị mới $\tfrac32$.
:::

::: definition Định nghĩa 06.21 (Mục tiêu Q-learning)
Cho bộ bốn $(S_t,A_t,R_{t+1},S_{t+1})$ và bảng hiện tại $Q$. **Mục tiêu Q-learning** là

$$
Y_t=\underbrace{R_{t+1}}_{\text{(1)}}+\underbrace{\gamma\max_{a'\in\mathcal A(S_{t+1})}Q(S_{t+1},a')}_{\text{(2)}},
$$

với $Y_t=R_{t+1}$ khi $S_{t+1}$ kết thúc; sai số TD là $\delta_t=Y_t-Q(S_t,A_t)$.
:::

Số hạng (1) là phần thưởng đã quan sát; số hạng (2) là giá trị chiết khấu của trạng thái kế tiếp dưới chính sách tham lam theo $Q$. Mục tiêu chỉ cần bộ bốn, không cần $A_{t+1}$. Khi $Q=q_*$, Hệ quả 03.18 cho $\mathbb E[Y_t\mid S_t,A_t]=q_*(S_t,A_t)$ với mọi hành vi.

<!-- note-topic-id: lec-06-topic-21 -->
### 4.3 Thuật toán Q-learning và cài đặt

::: algorithm Thuật toán 06.22 (Q-learning dạng bảng, Q-LEARNING)
**Đầu vào.** Như Thuật toán 06.14; chính sách hành vi là chính sách ε-tham lam theo $Q$, hoặc bất kỳ chính sách nào chọn mọi cặp vô hạn lần.

**Đầu ra.** Bảng $Q$, bảng đếm $N(s,a)$; chính sách học được là chính sách tham lam theo $Q$.

`Q-LEARNING`$(\gamma,K,L)$, với $\varepsilon$ và $\alpha$ ở Đầu vào
1. $Q(s,a)\leftarrow0$, $N(s,a)\leftarrow0$ với mọi cặp; $N(s)\leftarrow0$ với mọi $s$.
2. Lặp $K$ lần:
   1. **Bắt đầu lượt:** quan sát $S_0$; $t\leftarrow0$.
   2. **Chọn và tương tác:** $A_t\leftarrow$ `CHỌN-ε-THAM-LAM`$(Q,S_t,\varepsilon)$; thực hiện $A_t$, quan sát $R_{t+1}$, $S_{t+1}$.
   3. **Cập nhật:** $y\leftarrow$ `MỤC-TIÊU-Q-LEARNING`$(R_{t+1},S_{t+1})$; `CẬP-NHẬT-Q`$(S_t,A_t,y)$.
   4. **Kiểm dừng lượt:** nếu $S_{t+1}$ kết thúc hoặc $t+1=L$, sang lượt mới; ngược lại $t\leftarrow t+1$, quay lại dòng 2.2.
3. Trả $Q$, $N$.

`MỤC-TIÊU-Q-LEARNING`$(r,s')$
1. Nếu $s'$ kết thúc, trả $r$; ngược lại trả $r+\gamma\max_{a'}Q(s',a')$.
:::

So với Thuật toán 06.14, `MỤC-TIÊU-Q-LEARNING` thay `MỤC-TIÊU-SARSA`, và hành động ở $S_{t+1}$ được chọn sau cập nhật, ở đầu bước kế tiếp; `CẬP-NHẬT-Q` giữ nguyên.

::: example Ví dụ 06.14 (Chạy tay Q-learning cạnh Sarsa trên hai lượt)
**Dữ kiện.** Như Ví dụ 06.11: lượt 1 rồi lượt 2, $Q=0$, $\alpha=\tfrac12$, $\gamma=\tfrac12$, $\varepsilon=\tfrac12$. Cột Sarsa ghi mục tiêu của Ví dụ 06.11, tính trên bảng Sarsa.

| Lượt, $t$ | Bộ bốn | $Y_t$ Sarsa | $Y_t$ Q-learning | Giá trị mới, Q-learning |
|---|---|---:|---|---|
| 1, 0 | $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $2$ | $2+\tfrac12\max(0;0)=2$ | $Q(\mathrm M,\mathrm{nh})=1$ |
| 1, 1 | $(\mathrm N,\mathrm{ch},1,\mathrm M)$ | $\tfrac32$ | $1+\tfrac12\max(0;1)=\tfrac32$ | $Q(\mathrm N,\mathrm{ch})=\tfrac34$ |
| 1, 2 | $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $2$ | $2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$ | $Q(\mathrm M,\mathrm{nh})=\tfrac{27}{16}$ |
| 1, 3 | $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ | $-10$ | $-10$ | $Q(\mathrm N,\mathrm{nh})=-5$ |
| 2, 0 | $(\mathrm M,\mathrm{ch},1,\mathrm M)$ | $\tfrac74$ | $1+\tfrac12\max(0;\tfrac{27}{16})=\tfrac{59}{32}$ | $Q(\mathrm M,\mathrm{ch})=\tfrac{59}{64}$ |
| 2, 1 | $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $-\tfrac12$ | $2+\tfrac12\max(\tfrac34;-5)=\tfrac{19}8$ | $Q(\mathrm M,\mathrm{nh})=\tfrac{27}{16}+\tfrac12\cdot\tfrac{11}{16}=\tfrac{65}{32}$ |
| 2, 2 | $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ | $-10$ | $-10$ | $Q(\mathrm N,\mathrm{nh})=-\tfrac{15}2$ |

**Kết quả.** Q-learning: $Q=(\tfrac{59}{64};\tfrac{65}{32};\tfrac34;-\tfrac{15}2)$, tham lam là $\pi_1$. Sarsa: $Q=(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$, tham lam là $\pi_{\mathrm{ch}}$.
:::

Hai mục tiêu khác nhau lần đầu ở $t=2$ của lượt 1: hành động kế tiếp ở Nóng là bước thăm dò lái nhanh, Sarsa đọc $Q(\mathrm N,\mathrm{nh})=0$, còn Q-learning đọc cực đại $Q(\mathrm N,\mathrm{ch})=\tfrac34$. Ở $t=1$ của lượt 2, khoảng cách lớn hơn: Sarsa đọc $Q(\mathrm N,\mathrm{nh})=-5$, Q-learning vẫn đọc $\tfrac34$.

::: remark Nhận xét 06.23 (Q-learning một bước và dữ liệu hành vi)
Mục tiêu Q-learning dùng $(S_t,A_t,R_{t+1},S_{t+1})$ và bảng; nó không dùng hành động nào do $b$ rút ở $S_{t+1}$. Phân phối của $(R_{t+1},S_{t+1})$ khi biết $(S_t,A_t)$ là $p$, không phụ thuộc $b$, nên mục tiêu không cần trọng số nào để sửa cho chỗ khác giữa $b$ và chính sách đích. Hành vi chỉ quyết định cặp nào được cập nhật và bao nhiêu lần.
:::

Phép cực đại chỉ lấy trên các hành động hợp lệ ở $S_{t+1}$; chuyển vào trạng thái kết thúc dùng $Y=R_{t+1}$, còn ở điểm cắt mục tiêu vẫn đọc $\max_{a'}Q(S_L,a')$. Chính sách học được được đánh giá bằng chính sách tham lam, tắt thăm dò, trên các hạt giống ngẫu nhiên (random seed) chưa dùng khi huấn luyện.

`q_learning_target` là `MỤC-TIÊU-Q-LEARNING`; `q_learning` là Thuật toán 06.22, chọn hành động ở đầu mỗi bước, sau cập nhật trước đó.

```python fold
def q_learning_target(r, q_next_row, gamma, terminal):
    # MỤC-TIÊU-Q-LEARNING: Y_t = R_{t+1} + γ max_a Q(S_{t+1}, a)
    # khi S_{t+1} là trạng thái kết thúc, Y_t = R_{t+1}; không cần A_{t+1}
    return r if terminal else r + gamma * max(q_next_row)
```

```python fold
def q_learning(env, states, n_actions, n_episodes, gamma, eps_fn, alpha_fn, rng):
    # Q-LEARNING: hành vi b = π_ε theo bảng hiện tại, mục tiêu R + γ max_a Q(S', a) của đích tham lam
    # eps_fn(N(s)): ε ở lần ghé thứ N(s) của s; alpha_fn(n): bước học của cập nhật thứ n của cặp
    Q = {s: [0] * n_actions for s in states}            # Q(s, a) = 0
    n = {s: [0] * n_actions for s in states}            # n(s, a): số cập nhật đã làm
    N = {s: 0 for s in states}                          # N(s): số lần ghé s
    for k in range(n_episodes):
        s, _ = env.reset()
        while True:
            N[s] += 1
            a = epsilon_greedy_action(Q[s], eps_fn(N[s]), rng)   # hành động do hành vi chọn
            s2, r, terminated, truncated, _ = env.step(a)
            y = q_learning_target(r, Q.get(s2), gamma, terminated)
            n[s][a] += 1
            Q[s][a] = td_step(Q[s][a], y, alpha_fn(n[s][a]))     # CẬP-NHẬT-Q(s, a, y, α)
            if terminated or truncated:
                break
            s = s2                                      # hành động kế tiếp chọn sau cập nhật
    return Q, n
```

Phát lại cùng hai lượt, `q_learning` trả $(\tfrac{59}{64};\tfrac{65}{32};\tfrac34;-\tfrac{15}2)$, như Ví dụ 06.14.

<!-- note-topic-id: lec-06-topic-23 -->
### 4.4 Hội tụ, thành tích khi thăm dò và một khung mục tiêu

::: theorem Định lý 06.24 (Hội tụ của Q-learning dạng bảng; Watkins và Dayan 1992; Jaakkola, Jordan và Singh 1994; Tsitsiklis 1994)
**Giả thiết.** Các giả thiết nền của Nhận xét 06.16. Thuật toán 06.22 chạy không giới hạn số chuyển, với hành vi tùy ý, kể cả đổi theo bảng, miễn mọi cặp được cập nhật vô hạn lần, hầu chắc chắn (gọi là điều kiện độ phủ). Bước học thỏa Định nghĩa 06.17.

**Kết luận.** $Q_t(s,a)\to q_*(s,a)$ hầu chắc chắn với mọi cặp, với mọi hành vi thỏa điều kiện độ phủ, kể cả hành vi giữ $\varepsilon$ cố định.
:::

Sutton và Barto (2018, §6.5, tr. 131) và Szepesvári (2010, §4.3.1, tr. 56–57) phát biểu kết quả này. Mỗi cập nhật là một bản lấy mẫu của toán tử Bellman tối ưu trên bảng $Q$, và toán tử đó co theo chuẩn cực đại trên cặp, với chứng minh như Mệnh đề 04.21.

Mỗi giả thiết có vai trò riêng; bỏ một giả thiết cho một hệ quả cụ thể:

- **bỏ độ phủ:** ở Ví dụ 06.3, hành vi tham lam không bao giờ chọn (Mát, nhanh), nên ô đó giữ $0$, trong khi $q_*(\mathrm M,\mathrm{nh})=\tfrac72$;
- **bỏ điều kiện Robbins–Monro:** với bước hằng $\alpha=\tfrac12$ và mục tiêu nhận $\pm1$ độc lập với xác suất bằng nhau, $Q_n=\tfrac12Q_{n-1}+\tfrac12Y_n$ có $\operatorname{Var}Q_n=\tfrac14\operatorname{Var}Q_{n-1}+\tfrac14$, tiến về $\alpha/(2-\alpha)=\tfrac13$, nên ô dao động mãi;
- **bỏ GLIE ở Sarsa:** Ví dụ 06.12, với $\varepsilon=\tfrac23$, cho điểm dừng chọn chậm ở Mát. Q-learning không cần giả thiết này.

Q-learning học $q_*$ khi còn thăm dò; câu hỏi còn lại là hành vi thu được bao nhiêu trong lúc học.

::: remark Nhận xét 06.25 (Thành tích khi học và sau khi học)
Điểm dừng của Q-learning không phụ thuộc hành vi, nhưng lợi tức thu được trong khi học là lợi tức của hành vi. Với cùng $\varepsilon$ cố định, tại hai điểm dừng, hành vi của Sarsa không thu ít hơn hành vi của Q-learning ở trạng thái nào, vì nó là chính sách ε-mềm tốt nhất (Nhận xét 06.19). Sau khi tắt thăm dò, chính sách của Q-learning là $\pi_*$, không kém chính sách của Sarsa. Hai bất đẳng thức có thể là đẳng thức: với $\varepsilon=\tfrac12$, hai tâm đều là $\pi_1$; với $\tfrac6{11}<\varepsilon<1$ hai bên khác nhau, như ở ví dụ sau.
:::

::: example Ví dụ 06.15 (Thành tích khi học và sau khi học trên xe đua, $\varepsilon=\tfrac23$ cố định)
**Dữ kiện.** Hai thuật toán chạy tới điểm dừng: Sarsa ở $q$ của Ví dụ 06.12, tâm $\pi_{\mathrm{ch}}$; Q-learning ở $q_*$, tâm $\pi_1$. Giá trị tính bằng phương trình Bellman kỳ vọng như Ví dụ 06.12.

| Giá trị ở Mát | Sarsa | Q-learning |
|---|---:|---:|
| hành vi khi học, ε-tham lam | $\tfrac{32}{17}\approx1{,}88$ | $\tfrac{34}{19}\approx1{,}79$ |
| chính sách tham lam, tắt thăm dò | $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$ | $v_{\pi_1}(\mathrm M)=\tfrac72$ |

**Diễn giải.** Hành vi của Q-learning lái nhanh ở Mát với xác suất $\tfrac23$, nên tới Nóng thường hơn, nơi bước thăm dò lái nhanh với xác suất $\tfrac13$ và nhận $-10$. Sau khi tắt thăm dò, chính sách của Sarsa chỉ bằng mốc tham lam không thăm dò của Ví dụ 06.3.
:::

Bài toán đi men vách đá của Sutton và Barto (2018, Ví dụ 6.6, tr. 132) cho cùng hiện tượng: với $\varepsilon=0{,}1$, Sarsa học đường an toàn xa vách và thu nhiều hơn trong khi học, còn Q-learning học đường ngắn nhất sát vách; nếu $\varepsilon$ giảm dần, cả hai tiệm cận chính sách tối ưu.

Ba mục tiêu của chương khác nhau ở cách đọc hàng $Q(S_{t+1},\cdot)$.

::: remark Nhận xét 06.26 (Một khung mục tiêu: Sarsa, Sarsa kỳ vọng, Q-learning; thiên lệch cực đại)
Với một chính sách $\pi$ trên trạng thái, đặt

$$
Y_t=R_{t+1}+\gamma\sum_{a'}\pi(a'\mid S_{t+1})\,Q(S_{t+1},a').
$$

Với $\pi=\pi_\varepsilon$, đây là mục tiêu của **Sarsa kỳ vọng** (Expected Sarsa). Q-learning là trường hợp $\pi$ tham lam theo $Q$. Sarsa là bản lấy mẫu một hành động $A_{t+1}\sim\pi_\varepsilon(\cdot\mid S_{t+1})$ của Sarsa kỳ vọng: hai mục tiêu có cùng kỳ vọng khi biết $S_{t+1}$. Phép cực đại trên các ước lượng có nhiễu cho giá trị chệch lên, gọi là thiên lệch cực đại (maximization bias; Sutton và Barto 2018, §6.7, tr. 134–136).
:::

::: example Ví dụ 06.16 (Ba mục tiêu trên cùng bảng)
**Dữ kiện.** Chuyển $t=2$ của lượt 1: $(\mathrm M,\mathrm{nh},2,\mathrm N)$, hành động kế tiếp lái nhanh; $Q(\mathrm M,\mathrm{nh})=1$, $Q(\mathrm N,\cdot)=(\tfrac34;0)$, $\varepsilon=\tfrac12$, nên $\pi_\varepsilon(\cdot\mid\mathrm N)=(\tfrac34;\tfrac14)$; $\alpha=\tfrac12$.

| Mục tiêu | $Y_2$ | $Q(\mathrm M,\mathrm{nh})$ mới |
|---|---|---|
| Sarsa | $2+\tfrac12\cdot0=2$ | $\tfrac32$ |
| Sarsa kỳ vọng | $2+\tfrac12\bigl(\tfrac34\cdot\tfrac34+\tfrac14\cdot0\bigr)=\tfrac{73}{32}$ | $\tfrac{105}{64}$ |
| Q-learning | $2+\tfrac12\cdot\tfrac34=\tfrac{19}8$ | $\tfrac{27}{16}$ |
:::

![Một trục số: Q(Mát, nhanh) cũ bằng 1; ba mục tiêu Sarsa 2, Sarsa kỳ vọng 73/32, Q-learning 19/8; ba giá trị mới 3/2, 105/64, 27/16.](img/lec-06/three-targets-axis-deck.svg)

Trên trục, Sarsa kỳ vọng đứng giữa: nó thay hành động lấy mẫu bằng trung bình theo $\pi_\varepsilon$, nên không mang nhiễu của việc rút $A_{t+1}$; Q-learning dồn trọng số vào hành động cực đại.

`expected_sarsa_target` cài đặt mục tiêu Sarsa kỳ vọng của Nhận xét 06.26; với `eps=0` nó trả mục tiêu Q-learning. Trên chuyển của Ví dụ 06.16, `sarsa_target`, `q_learning_target` và `expected_sarsa_target` trả $2$, $\tfrac{19}8$ và $\tfrac{73}{32}$.

```python fold
def expected_sarsa_target(r, q_next_row, eps, gamma, terminal):
    # Mục tiêu Sarsa kỳ vọng: Y = R + γ Σ_a π_ε(a | S') Q(S', a); khi S' kết thúc, Y = R
    # ε = 0 (π tham lam) cho mục tiêu Q-learning; Sarsa là bản lấy mẫu một hành động của nó
    if terminal:
        return r
    p = epsilon_greedy_probs(q_next_row, eps)
    return r + gamma * sum(pa * qa for pa, qa in zip(p, q_next_row))
```

| Tiêu chí | Điều khiển Monte Carlo | Sarsa | Q-learning |
|---|---|---|---|
| Mục tiêu $Y_t$ | $G_t$ | $R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$ | $R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a')$ |
| Dữ liệu cần trước cập nhật | cả lượt | bộ năm | bộ bốn |
| Chính sách được đánh giá | chính sách ε-tham lam đang dùng | chính sách ε-tham lam đang dùng | chính sách tham lam theo $Q$ |
| Theo hay khác chính sách | theo | theo | khác |
| Điều kiện hội tụ về $q_*$ | câu hỏi mở (Sutton và Barto 2018, tr. 99) | GLIE, Robbins–Monro theo cặp | độ phủ, Robbins–Monro theo cặp |
| Chi phí mỗi chuyển | $O(m)$, thêm $O(T)$ bộ nhớ | $O(m)$ | $O(m)$, cho phép chọn và phép cực đại |

**Trong thực hành.** Notebook đánh giá hai bảng học được bằng chính sách tham lam trên $100$ lượt với hạt giống kiểm tra, và cả bằng chính sách ε-tham lam với $\varepsilon=0{,}05$ (mục 8.2). Hai cách đo trả lời hai câu hỏi của Nhận xét 06.25: chính sách học được tốt đến đâu, và hành vi trong lúc học thu được bao nhiêu.

**Câu hỏi tự kiểm tra.**

1. Hành vi là chính sách ε-tham lam với $\varepsilon=\tfrac23$ cố định, và bước học thỏa Định nghĩa 06.17. Bảng Q-learning hội tụ về đâu? Bảng Sarsa dừng ở đâu?
2. Sarsa kỳ vọng với $\pi=\pi_\varepsilon$ và hành vi $b=\pi_\varepsilon$ là học theo hay khác chính sách? Còn khi $\pi$ là chính sách tham lam?
3. Ở $t=1$ của lượt 2, nếu hành vi chọn chậm thay vì nhanh ở Nóng sau chuyển này, mục tiêu Q-learning của chuyển có đổi không?

::: solution Lời giải câu hỏi tự kiểm tra
1. Bảng Q-learning hội tụ về $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ theo Định lý 06.24: $\varepsilon$ cố định giữ mọi cặp được chọn, và định lý không cần GLIE. Bảng Sarsa, nếu ổn định, dừng ở $q=(\tfrac{33}{17};\tfrac{30}{17};\tfrac{13}{17};-10)$ của Ví dụ 06.12.
2. Với $\pi=\pi_\varepsilon=b$: học theo chính sách. Với $\pi$ tham lam: khác chính sách, vì $\pi\ne b$; mục tiêu khi đó là mục tiêu Q-learning.
3. Không. Mục tiêu $2+\tfrac12\max(\tfrac34;-5)=\tfrac{19}8$ không dùng hành động kế tiếp; hành động đó chỉ quyết định chuyển sau.
:::

Cả ba thuật toán lưu một ô cho mỗi cặp, và một ô không học được gì từ dữ liệu của các ô lân cận: trên Lunar Lander rời rạc hóa, sau $3\,000$ lượt Sarsa mới cập nhật $4\,784$ trong $8\,748$ cặp.

<!-- note-topic-id: lec-06-topic-09 -->
## Tình huống áp dụng và ứng dụng

::: application Tình huống 06.1 (Sarsa và Q-learning trên Lunar Lander)
**Bài toán.** Môi trường `LunarLander-v3` của Gymnasium, bốn hành động rời rạc (không bật động cơ, động cơ trái, động cơ chính, động cơ phải), không gió; lượt kết thúc khi tàu rơi, ra khỏi khung hay nằm yên, và bị cắt ở bước $1\,000$. Sáu biến liên tục của quan sát được chia thành ba khoảng mỗi biến và ghép với số chân chạm đất, cho $3^6\cdot3=2\,187$ ô và $8\,748$ cặp. Sarsa (Thuật toán 06.14) và Q-learning (Thuật toán 06.22) chạy $K=3\,000$ lượt với $\gamma=0{,}99$, $Q_0=0$, hành vi ε-tham lam với $\varepsilon$ giảm tuyến tính từ $1$ về $0{,}05$ trong $1\,500$ lượt rồi giữ nguyên, bước học theo cặp $\alpha_n=\max(0{,}05;\,n^{-0{,}6})$. Mọi số dưới đây là của một lần chạy đã nhúng trong notebook thực hành.

**Giả thiết bị vi phạm.** Ô không có tính Markov: hai quan sát trong cùng ô có thể cho phân phối ô kế tiếp khác nhau, nên không có một $p(\cdot\mid s,a)$ chung cho ô, và giả thiết nền của Nhận xét 06.16 không thỏa. Lịch thăm dò và bước học vi phạm thêm hai giả thiết, xét ở Tình huống 06.2.

**Kết quả.** Chính sách tham lam theo mỗi bảng cuối chạy $100$ lượt trên các hạt giống kiểm tra, cạnh hai mốc: chính sách chọn đều và bộ điều khiển viết tay `heuristic` của Gymnasium (notebook, mục 8.2). Tổng phần thưởng của lượt, trung bình kèm sai số chuẩn:

| Chính sách | Tổng phần thưởng | Nằm yên | Rơi hoặc ra ngoài | Bị cắt |
|---|---:|---:|---:|---:|
| chọn đều | $-194{,}8\pm12{,}3$ | $0\,\%$ | $99\,\%$ | $1\,\%$ |
| heuristic | $236{,}9\pm10{,}1$ | $90\,\%$ | $6\,\%$ | $4\,\%$ |
| Sarsa, tham lam | $26{,}2\pm14{,}0$ | $38\,\%$ | $18\,\%$ | $44\,\%$ |
| Q-learning, tham lam | $-6{,}6\pm17{,}2$ | $37\,\%$ | $61\,\%$ | $2\,\%$ |

Cả hai bảng tốt hơn chọn đều và kém bộ điều khiển viết tay. Hiệu ghép cặp Sarsa trừ Q-learning trên cùng các hạt giống là $32{,}8\pm46{,}2$ (nửa độ rộng khoảng tin cậy $95\,\%$), khoảng chứa $0$, nên $100$ lượt chưa xếp hạng được hai thuật toán. Trên trạng thái đầu, trung bình của $\max_aQ(S_0,a)$ trừ lợi tức chiết khấu thật nhận được là $21{,}5\pm7{,}2$ với Q-learning và $-13{,}0\pm2{,}1$ với Sarsa (mục 9.2): bảng Q-learning đánh giá cao, phù hợp với thiên lệch cực đại của Nhận xét 06.26.

**Giới hạn.** Sau $3\,000$ lượt, Sarsa đã ghé $1\,334$ ô và cập nhật $4\,784$ cặp, trung vị $17$ lần mỗi cặp; Q-learning ghé $1\,347$ ô, cập nhật $4\,560$ cặp. Khoảng $10\,\%$ (Sarsa) và $15\,\%$ (Q-learning) số cặp trong các ô đã ghé chưa được cập nhật lần nào (mục 10). Mỗi thuật toán chỉ được huấn luyện một lần, và kết quả đổi nhiều theo hạt giống huấn luyện: năm lần chạy sơ bộ của Sarsa với hạt giống khác cho tổng phần thưởng trung bình từ $66{,}1$ đến $136{,}1$.
:::

::: application Tình huống 06.2 (Lịch thăm dò và bước học của notebook)
**Bài toán.** Kiểm giả thiết của Định lý 06.18 và 06.24 cho cấu hình của Tình huống 06.1: $\varepsilon$ giảm về $\varepsilon_{\min}=0{,}05$ rồi giữ nguyên, bước học $\alpha_n=\max(0{,}05;\,n^{-0{,}6})$ theo số lần cập nhật $n$ của cặp, bốn hành động mỗi ô.

**Giả thiết bị vi phạm.**

- Tham lam trong giới hạn (Định nghĩa 06.11), cần cho Sarsa: khối trên một hành động tham lam duy nhất dừng ở $1-0{,}05+\tfrac{0{,}05}4=0{,}9625$, không tiến về $1$.
- Robbins–Monro theo cặp (Định nghĩa 06.17), cần cho cả hai: $n^{-0{,}6}=0{,}05$ khi $n=20^{5/3}\approx147{,}4$, nên từ lần cập nhật thứ $148$ của một cặp, $\alpha_n=0{,}05$ và $\sum_n\alpha_n^2=\infty$.

**Kết quả.** Với bước học dừng ở $0{,}05$, một ô được cập nhật vô hạn lần với mục tiêu ngẫu nhiên có phương sai tiến về một số dương, như $\alpha/(2-\alpha)$ ở ví dụ mục tiêu $\pm1$ sau Định lý 06.24. Với khối tham lam $0{,}9625$, bảng Sarsa nghiêng về giá trị của chính sách còn thăm dò (Nhận xét 06.19). Một cấu hình thỏa cả hai điều kiện là $\varepsilon_n(s)=1/N(s)$ và $\alpha_n=n^{-0{,}6}$ không sàn, vì $\sum_nn^{-0{,}6}=\infty$ và $\sum_nn^{-1{,}2}<\infty$.

**Giới hạn.** Với trung vị $17$ lần cập nhật mỗi cặp, phần lớn các cặp chưa tới lần thứ $148$, nên sàn bước học chưa có hiệu lực ở chúng sau $3\,000$ lượt; vi phạm có thật nhưng chỉ tác động lên các ô được ghé nhiều. Tính Markov vẫn không thỏa, kể cả khi đổi hai lịch.
:::

<!-- note-topic-id: lec-06-topic-07 -->
## Tóm tắt chương

- Chính sách tham lam theo $q_\pi$ chỉ đọc bảng $q_\pi$, không đọc $p$; trên xe đua, tham lam theo $q_{\pi_{\mathrm{deu}}}=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$ cho $\pi_{\mathrm{ch}}$ và nâng giá trị ở Mát từ $\tfrac{24}{17}$ lên $2$ (Nhận xét 06.3, Ví dụ 06.4).
- Chính sách ε-tham lam $\pi_\varepsilon(a\mid s)=\tfrac{\varepsilon}{m(s)}+(1-\varepsilon)\tfrac{\mathbf 1\{a\in\mathcal G_Q(s)\}}{\lvert\mathcal G_Q(s)\rvert}$ giữ sàn $\tfrac\varepsilon{m(s)}$ cho mọi hành động; $\varepsilon=0$ cho chính sách tham lam, $\varepsilon=1$ cho chính sách chọn đều (Định nghĩa 06.5, 06.6).
- Trong lớp ε-mềm, cải thiện ε-tham lam theo $q_\pi$ cho $v_{\pi'}\ge v_\pi$; trên xe đua với $\varepsilon=\tfrac12$, giá trị đi từ $(\tfrac{24}{17};-\tfrac{84}{17})$ qua $(\tfrac{116}{57};-\tfrac{32}{19})$ tới $(\tfrac{140}{67};-\tfrac{112}{67})$ rồi dừng, thấp hơn $v_*=(\tfrac72;\tfrac52)$ (Mệnh đề 06.7, Ví dụ 06.6).
- Điều khiển Monte Carlo cập nhật $Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\tfrac1{N}[G_t-Q(S_t,A_t)]$ ở lần ghé đầu của mỗi cặp sau khi lượt kết thúc, rồi đặt lại chính sách ε-tham lam; sau hai lượt, $Q=(-\tfrac12;-\tfrac58;-\tfrac12;-10)$ (Thuật toán 06.9, Ví dụ 06.8).
- Sarsa dùng $Y_t=R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$ sau mỗi chuyển và hội tụ về $q_*$ với GLIE và bước học Robbins–Monro theo cặp; với $\varepsilon=\tfrac23$ cố định, điểm dừng $q=(\tfrac{33}{17};\tfrac{30}{17};\tfrac{13}{17};-10)$ chọn chậm ở Mát (Định lý 06.18, Ví dụ 06.12).
- Q-learning dùng $Y_t=R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a')$, học khác chính sách, và hội tụ về $q_*$ với mọi hành vi giữ độ phủ; trên lượt 1 nó khác Sarsa từ $t=2$, $\tfrac{19}8$ so với $2$ (Định lý 06.24, Ví dụ 06.14).
- Với $\varepsilon=\tfrac23$ cố định, hành vi của Sarsa thu $\tfrac{32}{17}$ ở Mát, của Q-learning thu $\tfrac{34}{19}$; sau khi tắt thăm dò, $2$ và $\tfrac72$ (Nhận xét 06.25, Ví dụ 06.15).

Bài 07 thay bảng bằng một hàm có tham số dùng chung giữa các trạng thái, để giá trị học được ở một ô dùng được cho các ô gần nó, và giữ nguyên ba mục tiêu của chương.

**Câu hỏi ôn cuối chương.**

1. Một tác tử học bằng Sarsa với $\varepsilon=0{,}1$ cố định và bước học $1/N(s,a)$ trên một MDP hữu hạn có $\gamma=0{,}9$. Định lý nào áp dụng, và bảng dừng ở đâu nếu nó ổn định?
2. Vì sao Mệnh đề 06.7 không bảo đảm rằng mỗi lượt của Thuật toán 06.9 làm giá trị của chính sách tăng?
3. Cùng dữ liệu gồm các chuyển cũ do một chính sách khác sinh ra. Trong Monte Carlo của Thuật toán 06.9, Sarsa và Q-learning, phương pháp nào dùng được mà không cần sửa mục tiêu?

::: solution Lời giải câu hỏi ôn cuối chương
1. Định lý 06.18 không áp dụng, vì $\varepsilon$ cố định vi phạm tham lam trong giới hạn. Nếu bảng ổn định, nó là $q$ của chính sách ε-tham lam theo chính nó, tức chính sách ε-mềm tốt nhất với $\varepsilon=0{,}1$ (Nhận xét 06.19).
2. Mệnh đề cần $q_\pi$ đúng của chính sách hiện tại. Thuật toán 06.9 chỉ có trung bình của một số hữu hạn lợi tức, đến từ nhiều chính sách; ở Ví dụ 06.8, sau lượt 2, chính sách tham lam đổi từ $\pi_1$ sang $\pi_{\mathrm{ch}}$, có giá trị nhỏ hơn.
3. Q-learning. Mục tiêu của nó không dùng hành động do hành vi chọn ở $S_{t+1}$ (Nhận xét 06.23). Monte Carlo và Sarsa đánh giá chính sách sinh dữ liệu, nên với dữ liệu của chính sách khác chúng đánh giá sai chính sách.
:::

## Bài tập củng cố

Các bài dùng xe đua của Ví dụ 06.1: $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ kết thúc, $\gamma=\tfrac12$; lái chậm ở Mát cho $1$ và ở lại Mát; lái nhanh ở Mát cho $2$, sang Mát hay Nóng với xác suất $\tfrac12$; lái chậm ở Nóng cho $1$, sang Mát hay Nóng với xác suất $\tfrac12$; lái nhanh ở Nóng cho $-10$ và vào Quá nhiệt. $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$, $v_*=(\tfrac72;\tfrac52)$, $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$. Hai lượt:

| Lượt | Dãy | Lợi tức $(G_0,G_1,\dots)$ |
|---|---|---|
| lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(\tfrac74,-\tfrac12,-3,-10)$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(-\tfrac12,-3,-10)$ |

Bảng $Q$ viết theo thứ tự $(Q(\mathrm M,\mathrm{ch});Q(\mathrm M,\mathrm{nh});Q(\mathrm N,\mathrm{ch});Q(\mathrm N,\mathrm{nh}))$; phân phối ở một trạng thái viết (chậm; nhanh).

### Mức nhận biết

::: exercise Bài tập 06.1 (Phân phối ε-tham lam và lớp ε-mềm)
- (a) Với $\varepsilon=\tfrac12$, tính $\pi_\varepsilon(\cdot\mid\mathrm M)$ cho ba hàng $Q(\mathrm M,\cdot)=(0;\tfrac74)$, $(0;0)$, $(\tfrac78;\tfrac12)$.
- (b) Với hàng $(0;\tfrac74)$, tính $\pi_\varepsilon(\cdot\mid\mathrm M)$ khi $\varepsilon=0$ và khi $\varepsilon=1$, và gọi tên hai chính sách nhận được.
- (c) Với $\varepsilon=\tfrac12$, xếp bốn chính sách, mỗi chính sách dùng cùng phân phối ở cả hai trạng thái, vào lớp ε-mềm hay không, có lý do: $\pi_1$; $\pi_{\mathrm{deu}}$; $(0{,}4;0{,}6)$; $(0{,}1;0{,}9)$.
:::

::: hint
Sàn là $\varepsilon/m=\tfrac14$ khi $\varepsilon=\tfrac12$, $m=2$; khối $1-\varepsilon$ chia đều cho các hành động đạt cực đại.
:::

::: solution
**Câu (a).** $(0;\tfrac74)$: nhanh tham lam, $(\tfrac14;\tfrac34)$. $(0;0)$: đồng hạng, $(\tfrac12;\tfrac12)$. $(\tfrac78;\tfrac12)$: chậm tham lam, $(\tfrac34;\tfrac14)$.

**Câu (b).** $\varepsilon=0$: $(0;1)$, chính sách tham lam. $\varepsilon=1$: $(\tfrac12;\tfrac12)$, chính sách chọn đều $\pi_{\mathrm{deu}}$.

**Câu (c).** ε-mềm: $\pi_{\mathrm{deu}}$, vì $\tfrac12\ge\tfrac14$; $(0{,}4;0{,}6)$, vì $0{,}4\ge\tfrac14$. Không ε-mềm: $\pi_1$, vì hành động không được chọn có xác suất $0<\tfrac14$; $(0{,}1;0{,}9)$, vì $0{,}1<\tfrac14$.
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 06.2 (Cải thiện ε-tham lam từ chính sách chọn đều)
- (a) Từ $v_{\pi_{\mathrm{deu}}}$, tính $q_{\pi_{\mathrm{deu}}}$ bằng Mệnh đề 03.3.
- (b) Lập chính sách $\pi'$ ε-tham lam theo $q_{\pi_{\mathrm{deu}}}$ với $\varepsilon=\tfrac12$, và kiểm bất đẳng thức thứ nhất của Mệnh đề 06.7 ở hai trạng thái.
- (c) Giải $v_{\pi'}$ và so với $v_{\pi_{\mathrm{deu}}}$.
:::

::: hint
Ở (c), $\pi'$ chọn chậm với xác suất $\tfrac34$ ở cả hai trạng thái; viết phương trình Bellman kỳ vọng cho $v(\mathrm M)$, $v(\mathrm N)$ như Ví dụ 06.12.
:::

::: solution
**Câu (a).** $q_{\pi_{\mathrm{deu}}}=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$, như Ví dụ 06.4.

**Câu (b).** Chậm là hành động tham lam ở cả hai trạng thái, nên $\pi'(\cdot\mid s)=(\tfrac34;\tfrac14)$. Mát: $\tfrac34\cdot\tfrac{29}{17}+\tfrac14\cdot\tfrac{19}{17}=\tfrac{53}{34}\ge\tfrac{48}{34}$. Nóng: $\tfrac34\cdot\tfrac2{17}-\tfrac{10}4=-\tfrac{41}{17}\ge-\tfrac{84}{17}$.

**Câu (c).** $v(\mathrm M)=\tfrac34(1+\tfrac12v(\mathrm M))+\tfrac14(2+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N))$ và $v(\mathrm N)=\tfrac34(1+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N))-\tfrac{10}4$. Rút gọn: $9v(\mathrm M)=20+v(\mathrm N)$ và $13v(\mathrm N)=-28+3v(\mathrm M)$. Thế $v(\mathrm N)=9v(\mathrm M)-20$ vào phương trình sau: $117v(\mathrm M)-260=-28+3v(\mathrm M)$, nên $v(\mathrm M)=\tfrac{232}{114}=\tfrac{116}{57}$ và $v(\mathrm N)=\tfrac{1044}{57}-\tfrac{1140}{57}=-\tfrac{32}{19}$. Cả hai thành phần lớn hơn của $v_{\pi_{\mathrm{deu}}}$: $\tfrac{116}{57}\approx2{,}035>1{,}412$ và $-\tfrac{32}{19}\approx-1{,}684>-4{,}941$.
:::

::: exercise Bài tập 06.3 (Điều khiển Monte Carlo với bước học hằng)
- (a) Chạy Thuật toán 06.9 trên lượt 1 rồi lượt 2 với bước hằng $\alpha=\tfrac12$, lần ghé đầu, từ $Q=0$. Ghi bảng sau mỗi lượt.
- (b) So với bảng của Ví dụ 06.8, dùng $\alpha_n=1/n$. Chính sách tham lam sau lượt 2 có khác không?
- (c) Với $\varepsilon=\tfrac12$, tính phân phối ε-tham lam ở Mát sau mỗi lượt của (a).
- (d) Với quy tắc mọi lần ghé và $\alpha_n=1/n$, tính $Q(\mathrm M,\mathrm{nh})$ sau hai lượt.
:::

::: hint
Lần ghé đầu ở lượt 1 là $t=0,1,3$; ở lượt 2 là $t=0,1,2$. Với mọi lần ghé, (Mát, nhanh) nhận ba lợi tức.
:::

::: solution
**Câu (a).** Lượt 1: $Q(\mathrm M,\mathrm{nh})=\tfrac12\cdot\tfrac74=\tfrac78$, $Q(\mathrm N,\mathrm{ch})=-\tfrac14$, $Q(\mathrm N,\mathrm{nh})=-5$, tức $(0;\tfrac78;-\tfrac14;-5)$. Lượt 2: $Q(\mathrm M,\mathrm{ch})=-\tfrac14$; $Q(\mathrm M,\mathrm{nh})=\tfrac78+\tfrac12(-3-\tfrac78)=-\tfrac{17}{16}$; $Q(\mathrm N,\mathrm{nh})=-5+\tfrac12(-10+5)=-\tfrac{15}2$; tức $(-\tfrac14;-\tfrac{17}{16};-\tfrac14;-\tfrac{15}2)$.

**Câu (b).** Ví dụ 06.8 cho $(-\tfrac12;-\tfrac58;-\tfrac12;-10)$. Hai bảng khác nhau ở mọi ô đã cập nhật, nhưng có chung chính sách tham lam $\pi_{\mathrm{ch}}$: $-\tfrac14>-\tfrac{17}{16}$ và $-\tfrac12>-\tfrac58$ ở Mát; $-\tfrac14>-\tfrac{15}2$ và $-\tfrac12>-10$ ở Nóng.

**Câu (c).** Sau lượt 1, nhanh tham lam ở Mát: $(\tfrac14;\tfrac34)$. Sau lượt 2, chậm tham lam: $(\tfrac34;\tfrac14)$.

**Câu (d).** Ba lợi tức $\tfrac74,-3,-3$ cho $Q(\mathrm M,\mathrm{nh})=\tfrac13(\tfrac74-6)=-\tfrac{17}{12}$.
:::

::: exercise Bài tập 06.4 (Sarsa và Q-learning với thứ tự lượt đảo ngược)
- (a) Chạy Sarsa (Thuật toán 06.14) với $\alpha=\tfrac12$ từ $Q=0$ trên lượt 2 rồi lượt 1, dùng các hành động đã ghi trong lượt làm hành động kế tiếp.
- (b) Chạy Q-learning (Thuật toán 06.22) trên cùng thứ tự.
- (c) So với thứ tự lượt 1 rồi lượt 2 (Ví dụ 06.14), và tính phân phối ε-tham lam ở Mát với $\varepsilon=\tfrac12$ sau cùng.
:::

::: hint
Ở chuyển $(\mathrm M,\mathrm{ch},1,\mathrm M)$ đầu tiên, Sarsa đọc $Q(\mathrm M,\mathrm{nh})$ của hành động kế tiếp, còn Q-learning đọc $\max_aQ(\mathrm M,a)$; cả hai bằng $0$ ở bảng đầu.
:::

::: solution
**Câu (a).** Lượt 2: $Y=1+0=1$, $Q(\mathrm M,\mathrm{ch})=\tfrac12$; $Y=2+0=2$, $Q(\mathrm M,\mathrm{nh})=1$; $Y=-10$, $Q(\mathrm N,\mathrm{nh})=-5$. Lượt 1: $Y=2+\tfrac12Q(\mathrm N,\mathrm{ch})=2$, $Q(\mathrm M,\mathrm{nh})=\tfrac32$; $Y=1+\tfrac12\cdot\tfrac32=\tfrac74$, $Q(\mathrm N,\mathrm{ch})=\tfrac78$; $Y=2+\tfrac12Q(\mathrm N,\mathrm{nh})=-\tfrac12$, $Q(\mathrm M,\mathrm{nh})=\tfrac12$; $Y=-10$, $Q(\mathrm N,\mathrm{nh})=-\tfrac{15}2$. Bảng $(\tfrac12;\tfrac12;\tfrac78;-\tfrac{15}2)$.

**Câu (b).** Lượt 2 cho cùng ba giá trị, vì mọi cực đại cần đọc bằng ô vừa dùng hoặc bằng $0$. Lượt 1: $Q(\mathrm M,\mathrm{nh})=\tfrac32$; $Q(\mathrm N,\mathrm{ch})=\tfrac78$; ở $t=2$, $Y=2+\tfrac12\max(\tfrac78;-5)=\tfrac{39}{16}$, $\delta=\tfrac{15}{16}$, $Q(\mathrm M,\mathrm{nh})=\tfrac32+\tfrac{15}{32}=\tfrac{63}{32}$; $Q(\mathrm N,\mathrm{nh})=-\tfrac{15}2$. Bảng $(\tfrac12;\tfrac{63}{32};\tfrac78;-\tfrac{15}2)$.

**Câu (c).** Thứ tự thuận cho Sarsa $(\tfrac78;\tfrac12;\tfrac34;-\tfrac{15}2)$ và Q-learning $(\tfrac{59}{64};\tfrac{65}{32};\tfrac34;-\tfrac{15}2)$: bảng phụ thuộc thứ tự lượt. Ở Mát sau thứ tự đảo, Sarsa đồng hạng, $(\tfrac12;\tfrac12)$; Q-learning chọn nhanh, $(\tfrac14;\tfrac34)$.
:::

::: exercise Bài tập 06.5 (Kiểm GLIE và Robbins–Monro)
- (a) Với lịch $\varepsilon_n(s)=1/n$ ở lần ghé thứ $n$ của $s$ và hai hành động, chứng minh xác suất một hành động cho trước không được chọn ở lần ghé nào từ lần $n_0$ trở đi bằng $0$. Với lịch $1/n^2$, chứng minh số lần chọn hành động không tham lam có kỳ vọng hữu hạn.
- (b) $\varepsilon=\tfrac12$ cố định vi phạm thuộc tính nào của Định nghĩa 06.11?
- (c) Cấu hình của notebook ($\varepsilon$ giảm tuyến tính về $0{,}05$ rồi giữ nguyên, $\alpha_n=\max(0{,}05;\,n^{-0{,}6})$, bốn hành động) vi phạm giả thiết nào của Định lý 06.18 và của Định lý 06.24?
:::

::: hint
Dùng $1-x\le e^{-x}$ và $\sum_n1/n=\infty$; với $1/n^2$, cộng các xác suất. Ở (c), tính khối trên hành động tham lam và tổng bình phương bước học khi $n$ lớn.
:::

::: solution
**Câu (a).** Ở lần ghé thứ $n$, mỗi hành động có xác suất ít nhất $\tfrac{\varepsilon_n}2=\tfrac1{2n}$, khi biết lịch sử. Xác suất không chọn hành động đó ở các lần ghé $n_0,\dots,n_1$ không vượt $\prod_{n=n_0}^{n_1}(1-\tfrac1{2n})\le\exp(-\sum_{n=n_0}^{n_1}\tfrac1{2n})$, tiến về $0$ khi $n_1\to\infty$ vì chuỗi điều hòa phân kỳ. Với $1/n^2$, hành động không tham lam được chọn ở lần ghé thứ $n$ với xác suất không vượt $\tfrac1{2n^2}$, nên số lần chọn có kỳ vọng không vượt $\sum_n\tfrac1{2n^2}=\tfrac{\pi^2}{12}<\infty$.

**Câu (b).** Tham lam trong giới hạn: khối trên hành động tham lam giữ ở $\tfrac34$, không tiến về $1$.

**Câu (c).** Định lý 06.18: GLIE không thỏa, vì khối tham lam dừng ở $0{,}9625$; Robbins–Monro theo cặp không thỏa, vì $\alpha_n=0{,}05$ khi $n\ge148$ nên $\sum_n\alpha_n^2=\infty$. Định lý 06.24 không cần GLIE, nhưng điều kiện Robbins–Monro vẫn bị vi phạm. Cả hai còn vi phạm tính Markov của Nhận xét 06.16, vì ô gộp các quan sát liên tục.
:::

### Mức vận dụng

::: exercise Bài tập 06.6 (Sarsa và Q-learning khi ε cố định)
Xét xe đua với $\varepsilon=\tfrac23$ cố định và bước học thỏa Định nghĩa 06.17.

- (a) Chứng tỏ $q=(\tfrac{33}{17};\tfrac{30}{17};\tfrac{13}{17};-10)$ của chính sách ε-tham lam tâm $\pi_{\mathrm{ch}}$, như ở Ví dụ 06.12, là một điểm dừng của Sarsa.
- (b) Tính $q$ của chính sách ε-tham lam tâm $\pi_1$, và chứng tỏ đó không là điểm dừng của Sarsa.
- (c) Q-learning ở đây thỏa những giả thiết nào của Định lý 06.24? Từ đó bảng Q-learning hội tụ về đâu, và chính sách tham lam theo bảng đó là gì?
- (d) So thành tích ở Mát của hành vi khi học và của chính sách tham lam sau khi tắt thăm dò, cho hai thuật toán.
:::

::: hint
Một điểm dừng của Sarsa là $q$ của chính sách ε-tham lam theo chính nó: ở (a) và (b), kiểm tham lam theo $q$ có cho lại tâm đã giả sử không; ở (b), tính $q$ trước. Ở (c), đối chiếu từng giả thiết của Định lý 06.24 với hành vi và bước học đã cho. Với $\varepsilon=\tfrac23$, hành động tham lam có xác suất $\tfrac23$, hành động kia $\tfrac13$.
:::

::: solution
**Câu (a).** Theo Ví dụ 06.12, $q$ là giá trị hành động của chính sách ε-tham lam tâm $\pi_{\mathrm{ch}}$, với $v=(\tfrac{32}{17};-\tfrac{48}{17})$. Tham lam theo $q$ chọn chậm ở Mát ($\tfrac{33}{17}>\tfrac{30}{17}$) và ở Nóng ($\tfrac{13}{17}>-10$), đúng tâm $\pi_{\mathrm{ch}}$. Vậy chính sách ε-tham lam theo $q$ chính là chính sách có giá trị $q$, nên mục tiêu Sarsa kỳ vọng ở mọi cặp bằng $q$: đây là điểm dừng.

**Câu (b).** Chính sách chọn nhanh ở Mát với xác suất $\tfrac23$, chậm ở Nóng với xác suất $\tfrac23$. Phương trình Bellman kỳ vọng cho $v=(\tfrac{34}{19};-\tfrac{54}{19})$ và $q=(\tfrac{36}{19};\tfrac{33}{19};\tfrac{14}{19};-10)$. Tham lam theo $q$ chọn chậm ở Mát, vì $\tfrac{36}{19}>\tfrac{33}{19}$, khác tâm $\pi_1$, nên bảng này không là điểm dừng.

**Câu (c).** Từng giả thiết của Định lý 06.24:

- **giả thiết nền** (Nhận xét 06.16): xe đua là MDP hữu hạn, phần thưởng bị chặn, $\gamma=\tfrac12<1$;
- **độ phủ:** với $\varepsilon=\tfrac23$ cố định, mỗi hành động có xác suất ít nhất $\tfrac\varepsilon2=\tfrac13$ ở mọi lần ghé. Mát được ghé ở đầu mỗi lượt, và mỗi lượt sang Nóng với xác suất ít nhất $\tfrac13\cdot\tfrac12=\tfrac16$, nên cả hai trạng thái được ghé vô hạn lần và mọi cặp được cập nhật vô hạn lần, hầu chắc chắn;
- **bước học:** thỏa Định nghĩa 06.17 theo đề.

Định lý không cần GLIE, nên $\varepsilon$ cố định không vi phạm giả thiết nào. Bảng hội tụ hầu chắc chắn về $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$. Tham lam theo $q_*$ chọn nhanh ở Mát ($\tfrac72>\tfrac{11}4$) và chậm ở Nóng ($\tfrac52>-10$), tức $\pi_1$.

**Câu (d).** Hành vi của Sarsa là chính sách của (a), thu $v(\mathrm M)=\tfrac{32}{17}\approx1{,}88$; hành vi của Q-learning là chính sách của (b), thu $\tfrac{34}{19}\approx1{,}79$. Sau khi tắt thăm dò, Sarsa dùng $\pi_{\mathrm{ch}}$, thu $2$; Q-learning dùng $\pi_1$, thu $\tfrac72$. Sarsa thu nhiều hơn khi học, Q-learning thu nhiều hơn sau khi học.
:::

<!-- note-topic-id: lec-06-topic-08 -->
<!-- note-collapsed -->
## Đọc thêm: Khởi đầu thăm dò, ý chứng minh hội tụ và học khác chính sách có trọng số

### Monte Carlo với khởi đầu thăm dò

Chính sách ε-mềm giữ mọi hành động được thử bằng cách chọn ngẫu nhiên ở mọi bước. Một cách khác đặt toàn bộ phần ngẫu nhiên vào đầu lượt: mỗi lượt bắt đầu ở một cặp $(S_0,A_0)$ rút theo một phân phối gán xác suất dương cho mọi cặp, rồi đi theo chính sách tham lam theo $Q$. Cách này gọi là khởi đầu thăm dò (exploring starts), và điều khiển Monte Carlo với nó là thuật toán MC ES của Sutton và Barto (2018, §5.3, tr. 99). Mọi cặp khi đó là cặp đầu của vô hạn lượt, nên mọi ô của $Q$ nhận vô hạn lợi tức, và chính sách sau mỗi lượt có thể là tất định.

Phương pháp cần hai điều mà xe đua không có. Thứ nhất, môi trường phải cho chọn trạng thái đầu; xe đua luôn bắt đầu ở Mát, Lunar Lander bắt đầu ở một trạng thái do môi trường rút. Thứ hai, mọi lượt phải kết thúc. Giả sử ta được chọn cặp đầu và lượt bắt đầu ở (Mát, chậm) khi bảng tham lam là $\pi_1$. Lái chậm ở bước đầu giữ xe ở Mát; sau đó xe lái nhanh ở Mát, lái chậm ở Nóng, và không bao giờ vào Quá nhiệt; lượt không kết thúc, nên không có lợi tức nào để lấy trung bình. Với $\gamma<1$, có thể cắt lượt ở một độ dài $L$ và chịu sai số không quá $\gamma^L\cdot\tfrac{R_{\max}}{1-\gamma}$ trên lợi tức, với $R_{\max}$ là chặn của $\lvert R\rvert$; khi đó $G_t$ không còn là mẫu không chệch của $q_\pi$.

Sutton và Barto (2018, tr. 99) lập luận rằng MC ES chỉ ổn định khi cả bảng và chính sách đều tối ưu, vì nếu bảng hội tụ về giá trị của một chính sách không tối ưu thì bước cải thiện sẽ đổi chính sách, nhưng ghi rằng hội tụ về điểm đó là một câu hỏi lý thuyết mở, với lời giải một phần của Tsitsiklis (2002). Trên bài toán xì dách (blackjack) ở Ví dụ 5.3 (tr. 99–100), khởi đầu thăm dò thực hiện được vì có thể rút ngẫu nhiên tổng điểm của người chơi, lá bài lật của nhà cái và việc có quân Át dùng được; chính sách tìm được trùng với chiến lược cơ bản của Thorp, trừ một chỗ.

### Dự đoán TD(0) khác chính sách

Q-learning học $q_*$ từ dữ liệu của hành vi mà không cần trọng số, vì mục tiêu của nó không dùng hành động do hành vi rút (Nhận xét 06.23). Bài toán dự đoán khác chính sách thì cần: ước lượng $v_\pi$ của một chính sách đích $\pi$ khi hành động được rút từ $b\ne\pi$. Trên xe đua, đánh giá $\pi_1$ ở Mát bằng các lượt của $\pi_{\mathrm{deu}}$: một nửa số chuyển từ Mát là lái chậm, mà $\pi_1$ không bao giờ chọn, và trung bình thô của các mục tiêu có kỳ vọng theo $\pi_{\mathrm{deu}}$, không theo $\pi_1$.

::: definition Định nghĩa 06.27 (Tỉ số lấy mẫu quan trọng, điều kiện hỗ trợ)
Cho chính sách đích $\pi$ và chính sách hành vi $b$ trên trạng thái. Cặp $(\pi,b)$ thỏa **điều kiện hỗ trợ** nếu với mọi $s$ và $a\in\mathcal A(s)$, $\pi(a\mid s)>0$ kéo theo $b(a\mid s)>0$. Với $A_t\sim b(\cdot\mid S_t)$, **tỉ số lấy mẫu quan trọng** (importance sampling ratio) một bước là

$$
\rho_t=\frac{\pi(A_t\mid S_t)}{b(A_t\mid S_t)}\in[0,\infty).
$$
:::

Mẫu số dương vì $A_t$ được rút từ $b$. Điều kiện hỗ trợ khác độ phủ của Định lý 06.24: nó chỉ đòi $b$ có thể chọn những hành động mà $\pi$ chọn, không đòi mọi cặp được thử vô hạn lần. Với $\pi=\pi_1$ và $b=\pi_{\mathrm{deu}}$ ở Mát, lái nhanh có $\rho=1/\tfrac12=2$, lái chậm có $\rho=0/\tfrac12=0$, và $\mathbb E_b[\rho_t\mid S_t=\mathrm M]=\tfrac12\cdot2+\tfrac12\cdot0=1$. Nhân tỉ số vào mục tiêu TD(0) cho cập nhật

$$
V(S_t)\leftarrow V(S_t)+\alpha\Bigl(\rho_t\bigl[R_{t+1}+\gamma V(S_{t+1})\bigr]-V(S_t)\Bigr).
$$

Trên chuyển đầu của lượt 1, $(\mathrm M,\mathrm{nh},2,\mathrm N)$ với $V=0$ và $\alpha=\tfrac12$: $\rho_0=2$, mục tiêu có trọng số $2\cdot(2+\tfrac12\cdot0)=4$, nên $V(\mathrm M)\leftarrow0+\tfrac12\cdot4=2$. Chuyển đầu của lượt 2 lái chậm ở Mát, có $\rho_0=0$, và kéo $V(\mathrm M)$ về $0$ với trọng số $\alpha$.

Nhắc lại Định nghĩa 04.1: $(T_\pi V)(s)=\sum_a\pi(a\mid s)\bigl[r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s')\bigr]$, với $V=0$ ở trạng thái kết thúc.

::: proposition Mệnh đề 06.28 (Kỳ vọng có điều kiện của gia số TD(0) khác chính sách)
**Giả thiết.** MDP hữu hạn, phần thưởng bị chặn, $0\le\gamma<1$; $\pi$ và $b$ cố định, thỏa điều kiện hỗ trợ; $V_t$ là bảng ở bước $t$. Đặt $Y_t=R_{t+1}+\gamma V_t(S_{t+1})$, và gọi $\mathcal F_t$ là thông tin có trước khi rút $A_t$, gồm $S_t$ và $V_t$.

**Kết luận.** Với $S_t=s$, $\mathbb E_b\bigl[\rho_tY_t-V_t(s)\mid\mathcal F_t\bigr]=(T_\pi V_t)(s)-V_t(s)$.
:::

::: proof Chứng minh Mệnh đề 06.28
**Kỳ vọng của $\rho_tY_t$.** Điều kiện hóa theo $A_t=a$ rồi lấy trung bình theo $b$:

$$
\begin{aligned}
\mathbb E_b[\rho_tY_t\mid\mathcal F_t]
&=\sum_{a:\,b(a\mid s)>0}b(a\mid s)\,\frac{\pi(a\mid s)}{b(a\mid s)}\,\mathbb E[Y_t\mid\mathcal F_t,A_t=a]\\
&=\sum_{a}\pi(a\mid s)\Bigl[r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V_t(s')\Bigr]\\
&=(T_\pi V_t)(s).
\end{aligned}
$$

Dòng thứ nhất là luật kỳ vọng lặp theo $A_t$. Dòng thứ hai dùng điều kiện hỗ trợ: các hành động bị bỏ khỏi tổng vì $b(a\mid s)=0$ cũng có $\pi(a\mid s)=0$; khi biết $(S_t,A_t)=(s,a)$, $(R_{t+1},S_{t+1})$ có phân phối $p(\cdot,\cdot\mid s,a)$. Dòng thứ ba là Định nghĩa 04.1.

**Trừ giá trị cũ.** $V_t(s)$ đã biết khi điều kiện hóa theo $\mathcal F_t$, nên trừ nó khỏi hai vế cho kết luận. $\square$
:::

Trên xe đua với $V=0$, $\pi=\pi_1$ và $b=\pi_{\mathrm{deu}}$, mệnh đề cho $\mathbb E_b[\rho_0Y_0\mid S_0=\mathrm M]=\tfrac12\cdot2\cdot2+\tfrac12\cdot0\cdot1=2=r(\mathrm M,\mathrm{nh})=(T_{\pi_1}0)(\mathrm M)$. Mệnh đề cho kỳ vọng của một gia số; phương sai tăng khi $\rho_t$ lớn: ở đây $\rho_0Y_0$ nhận $4$ hoặc $0$, với phương sai $4$.

### Sai số khi đánh giá một chính sách cố định

Notebook đánh giá mỗi chính sách học được bằng trung bình tổng phần thưởng của lượt trên $100$ lượt. Cố định chính sách $\pi$ và phân phối trạng thái đầu $d_0$; đại lượng cần đánh giá là $J_{d_0}(\pi)=\mathbb E_{S_0\sim d_0,\pi}[G_0]$. Với $n$ lượt độc lập cho các lợi tức $G^{(1)},\dots,G^{(n)}$, ước lượng Monte Carlo là $\widehat J_n=\tfrac1n\sum_{i=1}^nG^{(i)}$.

::: proposition Mệnh đề 06.29 (Chặn Hoeffding cho đánh giá một chính sách cố định)
**Giả thiết.** Số lượt $n\ge1$ cố định trước khi lấy dữ liệu. Các lượt độc lập, cùng bắt đầu theo $d_0$, cùng thực hiện $\pi$, và được quan sát tới khi kết thúc. Có các số hữu hạn $L<U$ với $L\le G^{(i)}\le U$ hầu chắc chắn; đặt $B=U-L$.

**Kết luận.** Với mọi $\eta>0$,

$$
\Pr\Bigl\{\bigl\lvert\widehat J_n-J_{d_0}(\pi)\bigr\rvert>\eta\Bigr\}\le2\exp\Bigl(-\frac{2n\eta^2}{B^2}\Bigr),
$$

và với mọi $\beta\in(0,1)$, $\bigl\lvert\widehat J_n-J_{d_0}(\pi)\bigr\rvert\le B\sqrt{\ln(2/\beta)/(2n)}$ với xác suất ít nhất $1-\beta$.
:::

Bất đẳng thức Hoeffding (1963, Định lý 2) cho tổng $n$ biến độc lập, mỗi biến nằm trong một đoạn độ rộng $B$, chặn xác suất trung bình lệch khỏi kỳ vọng quá $\eta$ ở mỗi phía bởi $\exp(-2n\eta^2/B^2)$; cộng hai phía cho kết luận thứ nhất, và giải $2\exp(-2n\eta^2/B^2)=\beta$ theo $\eta$ cho kết luận thứ hai. Chặn đòi chính sách và $n$ cố định trước khi lấy dữ liệu; chính sách tham lam theo một bảng đang học, hay số lượt chọn theo dữ liệu, cần một lập luận khác.

::: remark Nhận xét 06.30 (Độ rộng của lợi tức và trường hợp $\gamma=1$)
Với $0\le\gamma<1$ và $\lvert R\rvert\le R_{\max}$, chuỗi hình học cho $\lvert G\rvert\le R_{\max}/(1-\gamma)$, nên $B=2R_{\max}/(1-\gamma)$ dùng được; nếu $0\le R\le R_{\max}$ thì $B=R_{\max}/(1-\gamma)$. Trên xe đua với $\gamma=\tfrac12$, dưới một chính sách có lượt kết thúc hầu chắc chắn, như $\pi_{\mathrm{deu}}$ hay một chính sách ε-mềm, $R_{\max}=10$ cho $B=40$, nhưng cấu trúc phần thưởng cho đoạn hẹp hơn: phần thưởng $-10$ chỉ đến ở bước cuối và các phần thưởng khác dương, nên $G\ge-10$; các phần thưởng không vượt $2$, nên $G\le4$; do đó $B=14$. Muốn bán kính không vượt $\eta=1$ với $\beta=0{,}05$, cần $n\ge\tfrac{B^2}{2\eta^2}\ln\tfrac2\beta=98\ln40\approx361{,}5$, tức $362$ lượt.

Với $\gamma=1$, phép chia cho $1-\gamma$ không dùng được. Nếu mọi lượt dài không quá $H_0$ bước, $G\in[-H_0R_{\max},H_0R_{\max}]$; nếu chỉ biết lượt kết thúc với xác suất $1$, không có độ rộng hữu hạn nào được bảo đảm.
:::

Thay cho chặn này, notebook báo trung bình kèm sai số chuẩn $\mathrm{sd}/\sqrt n$ và khoảng $\pm1{,}96$ sai số chuẩn cho hiệu ghép cặp, tức một xấp xỉ chuẩn (notebook, mục 3). Chặn Hoeffding đúng với mọi $n$ nhưng cần biết trước $B$; Lunar Lander không cho một khoảng biết trước của tổng phần thưởng mỗi lượt. Xấp xỉ chuẩn không cần $B$ nhưng chỉ gần đúng.

### Ý chứng minh hội tụ của Q-learning

Định lý 06.24 dựa trên một toán tử trên bảng $Q$, tương tự $T_*$ của Định nghĩa 04.20 trên bảng $V$. Với một bảng $Q$ có $Q(s,\cdot)=0$ ở trạng thái kết thúc, đặt

$$
(T_*^{Q}Q)(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\max_{a'}Q(s',a').
$$

::: proposition Mệnh đề 06.31 (Tính co của $T_*^{Q}$)
**Giả thiết.** MDP hữu hạn, $0\le\gamma<1$; $Q,Q'$ là hai bảng trên các cặp, bằng $0$ ở trạng thái kết thúc; $\lVert Q\rVert_\infty=\max_{(s,a)}\lvert Q(s,a)\rvert$.

**Kết luận.** $\lVert T_*^{Q}Q-T_*^{Q}Q'\rVert_\infty\le\gamma\lVert Q-Q'\rVert_\infty$, và $q_*$ là điểm bất động duy nhất của $T_*^{Q}$.
:::

::: proof Chứng minh Mệnh đề 06.31
Với mỗi cặp $(s,a)$,

$$
\begin{aligned}
\bigl\lvert(T_*^{Q}Q)(s,a)-(T_*^{Q}Q')(s,a)\bigr\rvert
&\le\gamma\sum_{s'}p(s'\mid s,a)\Bigl\lvert\max_{a'}Q(s',a')-\max_{a'}Q'(s',a')\Bigr\rvert\\
&\le\gamma\sum_{s'}p(s'\mid s,a)\max_{a'}\bigl\lvert Q(s',a')-Q'(s',a')\bigr\rvert\\
&\le\gamma\lVert Q-Q'\rVert_\infty .
\end{aligned}
$$

Dòng thứ nhất là bất đẳng thức tam giác sau khi $r(s,a)$ triệt tiêu; dòng thứ hai là Mệnh đề 04.21(a) ở từng $s'$; dòng thứ ba dùng $\sum_{s'}p(s'\mid s,a)\le1$. Lấy cực đại theo $(s,a)$ cho tính co. Hệ quả 03.18 cho $q_*=T_*^{Q}q_*$, và Định lý 04.4, áp cho không gian các bảng trên cặp, cho tính duy nhất. $\square$
:::

Viết mục tiêu Q-learning thành phần trung bình cộng nhiễu: $Y_t=(T_*^{Q}Q_t)(S_t,A_t)+w_t$, với $w_t=Y_t-(T_*^{Q}Q_t)(S_t,A_t)$. Khi biết $(S_t,A_t)$ và $Q_t$, mẫu $(R_{t+1},S_{t+1})$ có phân phối $p$ không phụ thuộc hành vi, nên $\mathbb E[w_t\mid S_t,A_t,Q_t]=0$. Cập nhật trở thành

$$
Q_{t+1}(S_t,A_t)=Q_t(S_t,A_t)+\alpha_t\Bigl[(T_*^{Q}Q_t)(S_t,A_t)-Q_t(S_t,A_t)+w_t\Bigr].
$$

Trên chuyển $t=2$ của lượt 1, bảng trước cập nhật là $(0;1;\tfrac34;0)$, nên $(T_*^{Q}Q)(\mathrm M,\mathrm{nh})=2+\tfrac12\bigl(\tfrac12\cdot1+\tfrac12\cdot\tfrac34\bigr)=\tfrac{39}{16}$; mẫu là $Y_2=\tfrac{19}8=\tfrac{38}{16}$, nên $w_2=-\tfrac1{16}$. Phần trung bình là một bước của phép lặp co, đẩy ô về $q_*$; phần nhiễu bị tắt dần bởi điều kiện Robbins–Monro theo cặp, như lập luận cho một trạng thái trong Đọc thêm của Bài 05. Hai chỗ khác lập luận đó: mỗi bước chỉ cập nhật một ô, nên mọi cặp phải được cập nhật vô hạn lần; và phương sai của $w_t$ phụ thuộc $Q_t$, nên chứng minh cần chặn bảng trước. Định lý xấp xỉ ngẫu nhiên không đồng bộ của Tsitsiklis (1994) và Jaakkola, Jordan và Singh (1994) xử lý cả hai (Szepesvári 2010, tr. 56–57).

Với Sarsa, kỳ vọng của mục tiêu khi biết $(S_t,A_t)$ và $Q_t$ là $r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\sum_{a'}\pi_t(a'\mid s')Q_t(s',a')$: phần trung bình dùng toán tử đánh giá của $\pi_t$ trên bảng $Q$, có điểm bất động $q_{\pi_t}$. Ở mỗi $s'$, khoảng cách tới số hạng của $T_*^{Q}$ là

$$
0\le\max_{a'}Q_t(s',a')-\sum_{a'}\pi_t(a'\mid s')Q_t(s',a')\le\bigl(1-\pi_t(\mathcal G_{Q_t}(s')\mid s')\bigr)\Bigl(\max_{a'}Q_t(s',a')-\min_{a'}Q_t(s',a')\Bigr).
$$

Thuộc tính tham lam trong giới hạn của GLIE đưa vế phải về $0$, nên phần trung bình của Sarsa tiến về $T_*^{Q}$ và lập luận của Q-learning áp được với một số hạng nhiễu thêm tiến về $0$; Singh và cộng sự (2000) chứng minh Định lý 06.18 theo cấu trúc này (Szepesvári 2010, tr. 67). Với $\varepsilon$ cố định, vế phải không tiến về $0$, và điểm bất động là $q$ của chính sách ε-tham lam theo chính nó (Ví dụ 06.12).

### Khi các giả thiết không thỏa

**Không chiết khấu.** Với $\gamma=1$, lập luận co của Mệnh đề 06.31 không dùng được, vì hệ số co bằng $1$. Szepesvári (2010, chú thích 15, tr. 57) ghi rằng chứng minh của Watkins và Dayan (1992) dành cho trường hợp mọi chính sách cuối cùng dẫn tới một trạng thái hấp thụ. Xe đua với $\gamma=1$ không thỏa: dưới $\pi_{\mathrm{ch}}$ hay $\pi_1$ lượt từ Mát không kết thúc, và lợi tức là tổng vô hạn các phần thưởng $1$ và $2$, nên $q_{\pi_1}(\mathrm M,\cdot)$ không hữu hạn. Bổ đề 05.29 cho điều kiện đủ để độ dài lượt có mọi mômen hữu hạn dưới một chính sách cố định, nhưng trong điều khiển, giả thiết phải đúng với mọi chính sách mà thuật toán có thể đi qua.

**Mất tính Markov.** Khi ô gộp nhiều quan sát, như ở Tình huống 06.1, xác suất sang một ô kế tiếp khi biết ô hiện tại và hành động phụ thuộc vào việc tàu đang ở phần nào của ô, tức vào lịch sử và vào hành vi. Giả thiết thứ ba của Nhận xét 06.16 không thỏa, phương trình $q_*=T_*^{Q}q_*$ trên ô không có một $p$ để xác định, và Định lý 06.18, 06.24 không áp dụng. Đổi hành vi có thể đổi giới hạn, nếu giới hạn tồn tại, vì nó đổi tần suất của các phần trong mỗi ô.

### Thiên lệch cực đại

Mục tiêu Q-learning dùng $\max_{a'}Q(S_{t+1},a')$ làm ước lượng của $\max_{a'}q_*(S_{t+1},a')$. Hàm cực đại lồi, nên với các ước lượng ngẫu nhiên $Q(s',a')$ có kỳ vọng $\mu(a')$, bất đẳng thức Jensen cho $\mathbb E[\max_{a'}Q(s',a')]\ge\max_{a'}\mu(a')$. Với hai hành động cùng giá trị đúng $0$ và hai ước lượng độc lập, mỗi ước lượng bằng $+1$ hay $-1$ với xác suất $\tfrac12$, cực đại bằng $+1$ với xác suất $\tfrac34$ và $-1$ với xác suất $\tfrac14$, nên có kỳ vọng $\tfrac12$, trong khi cực đại của các giá trị đúng là $0$. Sutton và Barto (2018, §6.7, Ví dụ 6.7, tr. 134–135) dựng một MDP nhỏ trong đó thiên lệch này làm Q-learning, ở giai đoạn đầu, chọn hành động xấu thường hơn nhiều so với chính sách ε-tham lam tối ưu, và đề xuất Q-learning kép (double Q-learning), dùng hai bảng độc lập: một bảng chọn hành động cực đại, bảng kia cho giá trị của hành động đó. Trên Lunar Lander, độ lệch $21{,}5\pm7{,}2$ giữa $\max_aQ(S_0,a)$ và lợi tức thật của bảng Q-learning (Tình huống 06.1) phù hợp với thiên lệch này.

## Hướng dẫn đọc thêm và tài liệu tham khảo

- Sutton, R. S., và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press: §5.2 (tr. 96–97) cho nhu cầu ước lượng $q$ khi không có mô hình; §5.3 (tr. 97–100) cho Monte Carlo với khởi đầu thăm dò, câu hỏi mở về hội tụ và Ví dụ 5.3; §5.4 (tr. 100–103) cho chính sách ε-mềm, ε-tham lam và cải thiện trong lớp ε-mềm; §6.4 (tr. 129–130) cho Sarsa và điều kiện hội tụ; §6.5 (tr. 131–132) cho Q-learning và Ví dụ 6.6; §6.6 (tr. 133–134) cho Sarsa kỳ vọng; §6.7 (tr. 134–136) cho thiên lệch cực đại và Q-learning kép; §16.4 (tr. 432–436), §16.5 (tr. 436–441), §16.8 (tr. 453–457) cho ba ứng dụng ở mục 1.3.
- Szepesvári, C. (2010), *Algorithms for Reinforcement Learning*, Morgan & Claypool: §4.3.1 (tr. 56–57) cho Q-learning dạng bảng, điều kiện hội tụ và phạm vi chứng minh của Watkins và Dayan (chú thích 15); §4.4 (tr. 64, 67) cho Sarsa và hội tụ với GLIE.
- Watkins, C. J. C. H., và Dayan, P. (1992), Q-learning, *Machine Learning* 8(3–4), 279–292: hội tụ của Q-learning dạng bảng (Định lý 06.24), dẫn theo Sutton và Barto (2018, tr. 140) và Szepesvári (2010, tr. 57).
- Singh, S., Jaakkola, T., Littman, M. L., và Szepesvári, C. (2000), Convergence results for single-step on-policy reinforcement-learning algorithms, *Machine Learning* 38(3), 287–308: GLIE và hội tụ của Sarsa (Định nghĩa 06.11, Định lý 06.18), dẫn theo Sutton và Barto (2018, tr. 129 cho điều kiện, tr. 139 cho tài liệu gốc) và Szepesvári (2010, tr. 67).
- Jaakkola, T., Jordan, M. I., và Singh, S. P. (1994), On the convergence of stochastic iterative dynamic programming algorithms, *Neural Computation* 6(6), 1185–1201; Tsitsiklis, J. N. (1994), Asynchronous stochastic approximation and Q-learning, *Machine Learning* 16(3), 185–202: xấp xỉ ngẫu nhiên không đồng bộ.
- Tsitsiklis, J. N. (2002), On the convergence of optimistic policy iteration, *Journal of Machine Learning Research* 3, 59–72: lời giải một phần cho hội tụ của Monte Carlo với khởi đầu thăm dò, dẫn theo Sutton và Barto (2018, tr. 99).
- Hoeffding, W. (1963), Probability inequalities for sums of bounded random variables, *Journal of the American Statistical Association* 58(301), 13–30, Định lý 2: Mệnh đề 06.29.
- Mnih, V., và cộng sự (2015), Human-level control through deep reinforcement learning, *Nature* 518, 529–533; Reddy, G., Celani, A., Sejnowski, T. J., và Vergassola, M. (2016), Learning to soar in turbulent environments, *Proceedings of the National Academy of Sciences* 113(33), E4877–E4884; Ipek, E., Mutlu, O., Martínez, J. F., và Caruana, R. (2008), Self-optimizing memory controllers: a reinforcement learning approach, *Proceedings of the 35th Annual International Symposium on Computer Architecture*, 39–50: ba ứng dụng ở mục 1.3, dẫn theo Sutton và Barto (2018, chương 16).
- Klein, D. và Abbeel, P. (bài giảng trực tuyến), *CS188: Introduction to Artificial Intelligence*, University of California, Berkeley: xe đua.
- Bài giảng gốc của học phần (2025–2026), *Điều khiển phi mô hình: Monte Carlo Control, SARSA, Q-Learning và tính chất hội tụ*, Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội.
- Notebook thực hành Bài 06, `thuc-hanh-lunarlander-dieu-khien-phi-mo-hinh.ipynb`, một lần chạy đã nhúng: Tình huống 06.1, 06.2 và các đoạn "Trong thực hành."; Gymnasium, môi trường `LunarLander-v3`.
- Giáo trình *Học máy thống kê*, chương Học tăng cường: thuật ngữ tiếng Việt.
