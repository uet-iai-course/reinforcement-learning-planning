# Bài 05 — Dự đoán phi mô hình

Ở Bài 04, giá trị của một chính sách được tính bằng các lượt quét, và mỗi lượt quét đọc hàm động lực $p$ ở mọi trạng thái. Câu hỏi trung tâm: khi không biết hàm động lực mà chỉ có các lượt sinh theo một chính sách, ước lượng giá trị của chính sách đó thế nào? Đây là bài toán dự đoán (prediction) phi mô hình (model-free). Câu trả lời dùng bốn đối tượng:

- lần ghé một trạng thái trong một lượt và lợi tức sau lần ghé, một biến ngẫu nhiên có kỳ vọng $v_\pi(s)$;
- quy tắc cập nhật $V(s)\leftarrow V(s)+\alpha\,[Y-V(s)]$, với mục tiêu cập nhật $Y$ lấy từ dữ liệu và bước học $\alpha$; trung bình mẫu là trường hợp bước học $\alpha_n=1/n$;
- hai mục tiêu: Monte Carlo lần ghé đầu tiên dùng lợi tức $G_t$ của cả phần lượt còn lại; sai phân thời gian (temporal difference, TD) một bước, TD(0), dùng phần thưởng một bước cộng giá trị ước lượng của trạng thái kế tiếp, $R_{t+1}+\gamma V(S_{t+1})$; kèm độ chệch, phương sai và điều kiện hội tụ của mỗi mục tiêu;
- cập nhật theo lô (batch updating) trên một tập lượt cố định và hai nghiệm của nó.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Liệt kê các lần ghé một trạng thái trong một lượt, tính lợi tức sau lần ghé đầu tiên và sau mọi lần ghé bằng truy hồi ngược, và giải thích vì sao mỗi lợi tức đó có kỳ vọng $v_\pi(s)$.
2. Chạy Monte Carlo lần ghé đầu tiên dạng tăng dần trên một vài lượt, viết trung bình mẫu thành quy tắc cập nhật với bước học $\alpha_n=1/n$, và so với bước học hằng.
3. Chạy TD(0) trên một lượt có tự chuyển và chuyển vào trạng thái kết thúc, tính mục tiêu TD và sai số TD ở từng chuyển.
4. Tính độ chệch của mục tiêu TD qua $(T_\pi V)(s)$, so phương sai của lợi tức với phương sai của mục tiêu một bước lý tưởng, và phát biểu đủ giả thiết của định lý hội tụ cho Monte Carlo và cho TD(0) dạng bảng, kèm chi phí mỗi cập nhật.
5. Chạy cập nhật theo lô trên một tập lượt cố định, tính nghiệm Monte Carlo theo lô và nghiệm TD theo lô, và nêu điều kiện để mỗi nghiệm gần $v_\pi$.

<!-- note-topic-id: lec-05-topic-20 -->
## Kiến thức tiên quyết

- **Lượt, lợi tức, có mô hình và phi mô hình** (Định nghĩa 01.7, 01.8, 01.15). Một lượt là dãy tương tác dừng ở một trạng thái kết thúc tại thời điểm $T$. Phương pháp phi mô hình học trực tiếp từ dữ liệu tương tác, không dùng mô tả của môi trường.
- **Mẫu chuyển và cắt lượt** (Định nghĩa 02.1, 02.3). Mẫu chuyển là bộ $(S_t,A_t,R_{t+1},S_{t+1})$. Cắt lượt (truncation) là dừng ở một bước $L$ đặt trước khi $S_L$ chưa kết thúc.
- **Lợi tức chiết khấu** (Định nghĩa 02.9, Mệnh đề 02.10). Lợi tức từ bước $t$ là $G_t=\sum_{k=t+1}^{T}\gamma^{k-t-1}R_k$, với $G_T=0$. Nó thỏa $G_t=R_{t+1}+\gamma G_{t+1}$; khi $\lvert R_{t+1}\rvert\le R_{\max}$ và $\gamma<1$, $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$.
- **Giá trị và tính Markov của phần tương lai** (Định nghĩa 02.14, Bổ đề 03.2). Giá trị của chính sách $\pi$ là $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, bằng $0$ ở trạng thái kết thúc. Với mọi lịch sử $h_t$ có xác suất dương và kết thúc ở $s$, $\mathbb E_\pi[G_t\mid H_t=h_t]=v_\pi(s)$, trong đó $H_t=(S_0,A_0,R_1,\dots,S_t)$ (Bổ đề 03.2(b)).
- **Phương trình Bellman kỳ vọng và toán tử đánh giá** (Định lý 03.5, Định nghĩa 04.1). $v_\pi(s)=\mathbb E_\pi[R_{t+1}+\gamma v_\pi(S_{t+1})\mid S_t=s]$. Toán tử Bellman đánh giá lấy cùng kỳ vọng đó với một bảng $V$ bất kỳ, $(T_\pi V)(s)=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\,[r+\gamma V(s')]$, tức $T_\pi V=r_\pi+\gamma P_\pi V$.
- **Đánh giá chính sách lặp** (Mệnh đề 04.3, Thuật toán 04.8, Định lý 04.27). Với $\gamma<1$, $T_\pi$ co với hệ số $\gamma$ theo chuẩn cực đại, nên phép lặp $V\leftarrow T_\pi V$ hội tụ về $v_\pi$ từ mọi bảng đầu, kể cả khi cập nhật từng trạng thái một, miễn mọi trạng thái được cập nhật vô hạn lần.
- **Công cụ xác suất** (học phần Xác suất thống kê). Luật kỳ vọng lặp (law of iterated expectations): $\mathbb E\bigl[\mathbb E[X\mid Z]\bigr]=\mathbb E[X]$. Luật phương sai toàn phần (law of total variance): $\operatorname{Var}(X)=\operatorname{Var}(\mathbb E[X\mid Z])+\mathbb E[\operatorname{Var}(X\mid Z)]$ khi $\mathbb E[X^2]<\infty$. Luật mạnh số lớn (strong law of large numbers): trung bình của $n$ biến độc lập cùng phân phối có kỳ vọng hữu hạn hội tụ về kỳ vọng đó với xác suất $1$ khi $n\to\infty$.

**Câu hỏi ôn nhanh.**

1. Trên xe đua với $\gamma=\tfrac12$, chính sách chọn đều $\pi_{\mathrm{deu}}$ có $v=(\tfrac{24}{17};-\tfrac{84}{17})$, $r_\pi(\mathrm M)=\tfrac32$, và từ Mát xe ở lại Mát với xác suất $\tfrac34$, sang Nóng với xác suất $\tfrac14$. Kiểm phương trình Bellman kỳ vọng tại Mát.
2. Một lượt của xe đua dưới $\pi_{\mathrm{deu}}$ đi Mát, Nóng, Mát ở các bước $0,1,2$. Theo Bổ đề 03.2(b), kỳ vọng của $G_2$ khi biết lịch sử này bằng bao nhiêu? Kết quả có đổi nếu xe đi Mát, Mát, Mát không?
3. Khi $Z=0$, biến $X$ bằng $1$ hoặc $3$ với xác suất bằng nhau; khi $Z=1$, $X=2$; $\Pr(Z=0)=\Pr(Z=1)=\tfrac12$. Tính $\operatorname{Var}(X)$ trực tiếp và bằng luật phương sai toàn phần.

::: solution Lời giải câu hỏi ôn nhanh
1. Vế phải là $\tfrac32+\tfrac12\bigl(\tfrac34\cdot\tfrac{24}{17}+\tfrac14\cdot(-\tfrac{84}{17})\bigr)=\tfrac32+\tfrac12\cdot(-\tfrac3{17})=\tfrac{51}{34}-\tfrac3{34}=\tfrac{24}{17}$, bằng $v(\mathrm M)$.
2. Lịch sử kết thúc ở Mát, nên $\mathbb E[G_2\mid H_2]=v_{\pi_{\mathrm{deu}}}(\mathrm M)=\tfrac{24}{17}$. Kết quả không đổi: Bổ đề 03.2(b) chỉ dùng trạng thái cuối của lịch sử.
3. $X$ nhận $1$, $3$ với xác suất $\tfrac14$ mỗi giá trị và $2$ với xác suất $\tfrac12$, nên $\mathbb E[X]=2$ và $\operatorname{Var}(X)=\tfrac14+\tfrac14=\tfrac12$. Theo luật phương sai toàn phần, $\mathbb E[X\mid Z]=2$ ở cả hai nhánh nên $\operatorname{Var}(\mathbb E[X\mid Z])=0$; $\operatorname{Var}(X\mid Z=0)=1$, $\operatorname{Var}(X\mid Z=1)=0$, nên $\mathbb E[\operatorname{Var}(X\mid Z)]=\tfrac12$. Tổng là $\tfrac12$.
:::

## Bảng ký hiệu

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $\mathcal S$; $\mathcal S^+$ | tập trạng thái không kết thúc; $\mathcal S$ cùng các trạng thái kết thúc | tập hữu hạn |
| $\pi(a\mid s)$ | chính sách cố định cần đánh giá | phân phối trên $\mathcal A(s)$ |
| $p(s',r\mid s,a)$ | hàm động lực; không thuật toán nào của chương đọc nó | xác suất |
| $S_t$, $A_t$, $R_{t+1}$; $T$ | trạng thái, hành động ở bước $t$, phần thưởng của chuyển $t\to t+1$; thời điểm kết thúc | $\mathcal S^+$, $\mathcal A(S_t)$, $\mathbb R$; số nguyên dương |
| $\gamma$; $R_{\max}$ | hệ số chiết khấu; chặn của $\lvert R_{t+1}\rvert$ | $[0,1)$ trong phần chính; số dương |
| $G_t$ | lợi tức từ bước $t$ | số thực; $G_T=0$ |
| $v_\pi$; $V$ | giá trị thật của $\pi$; bảng ước lượng đang học | hàm trên $\mathcal S^+$, bằng $0$ ở trạng thái kết thúc |
| $T_\pi$; $P_\pi$, $r_\pi$ | toán tử Bellman đánh giá; ma trận chuyển, vector phần thưởng kỳ vọng một bước của $\pi$ | ánh xạ $\mathbb R^{\mathcal S}\to\mathbb R^{\mathcal S}$; ma trận, vector |
| $t_k$; $N_e(s)$; $\rho_s$ | thời điểm ghé $s$ lần thứ $k$ trong một lượt; số lần ghé $s$ trong lượt đó; xác suất một lượt có ghé $s$ | số nguyên không âm; $[0,1]$ |
| $N(s)$ | số lần bảng đã cập nhật $V(s)$ | số nguyên không âm |
| $Y$; $\alpha$, $\alpha_n(s)$ | mục tiêu cập nhật; bước học hằng, bước học ở lần cập nhật thứ $n$ của $s$ | $\mathbb R$; $(0,1]$ |
| $Y_t$, $\delta_t$; $Y^*_t$ | mục tiêu TD, sai số TD ở chuyển $t\to t+1$; mục tiêu một bước lý tưởng | $\mathbb R$ |
| $\mathcal D$; $n(s)$ | tập lượt cố định; số mẫu tại $s$ trong $\mathcal D$ | tập hữu hạn; số nguyên dương |
| $\hat p$, $\hat r$ | mô hình đếm từ $\mathcal D$: tần suất chuyển, phần thưởng trung bình | $[0,1]$; $\mathbb R$ |
| $\eta$; $K$ | ngưỡng dừng; ngân sách lượt quét | số dương; số nguyên dương |

Một bảng $V$ viết thành vector theo thứ tự cố định của $\mathcal S$, ở xe đua là $(\mathrm M;\mathrm N)$. Kỳ vọng $\mathbb E_\pi[\cdot\mid S_t=s]$ lấy theo chính sách $\pi$ và hàm động lực, với trạng thái ở bước $t$ bằng $s$. Tên trạng thái và hành động viết chữ đứng ($\mathrm M$, $\mathrm{nh}$), chữ nghiêng dành cho biến. Giáo trình *Học máy thống kê* ghi $V^\pi$ cho $v_\pi$; notebook thực hành ghi $Y_t$, $\delta_t$ như chương này.

<!-- note-topic-id: lec-05-topic-01 -->
## 1. Dự đoán khi không có mô hình

Trên xe đua, chính sách chọn đều có giá trị $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$ (Ví dụ 04.1), và ĐÁNH-GIÁ-LẶP (Thuật toán 04.8) tiến tới giá trị đó qua các lượt quét (Bài tập 04.1). Khi tác tử không biết các xác suất $p(s',r\mid s,a)$ mà chỉ có các lượt tương tác đã ghi lại, kỳ vọng trong $(T_\pi V)(s)$ không tính được. Chúng ta xây dựng các phương pháp ước lượng $v_\pi$ chỉ từ các lượt: chúng giữ phép sửa bảng từng bước của Bài 04, nhưng thay kỳ vọng theo $p$ bằng con số lấy từ dữ liệu.

![Năm khối nối bằng mũi tên: dự đoán phi mô hình; Monte Carlo lần ghé đầu; TD(0); cập nhật theo lô; tổng kết. Dưới ba mũi tên đầu ghi giới hạn của khối trước: mô hình đếm lệch; chờ hết lượt; phụ thuộc thứ tự lượt.](img/lec-05/anchor-chain-deck.svg)

Hình xếp các phương pháp theo thứ tự của chương; dưới mỗi mũi tên là điều khối đứng trước chưa làm được.

### 1.1 Xe đua khi hàm động lực bị che

::: example Ví dụ 05.1 (Xe đua với hai lượt quan sát được; Klein và Abbeel, CS188)
**Môi trường.** Nhắc lại Ví dụ 03.1 và 04.1: trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$); $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ là trạng thái kết thúc; ở Mát và Nóng người lái chọn chậm ($\mathrm{ch}$) hay nhanh ($\mathrm{nh}$); $\gamma=\tfrac12$. Tác tử thấy trạng thái, hành động và phần thưởng của từng bước, nhưng không biết các xác suất ở cột cuối:

| $(s,a)$ | Trạng thái kế | $r$ | $p$ (tác tử không biết) |
|---|---|---:|---:|
| (Mát, chậm) | Mát | $1$ | $1$ |
| (Mát, nhanh) | Mát hoặc Nóng | $2$ | $\tfrac12$ mỗi khả năng |
| (Nóng, chậm) | Mát hoặc Nóng | $1$ | $\tfrac12$ mỗi khả năng |
| (Nóng, nhanh) | Quá nhiệt | $-10$ | $1$ |

**Chính sách.** $\pi_{\mathrm{deu}}$ chọn chậm hay nhanh với xác suất $\tfrac12$ ở cả Mát và Nóng. Giá trị đúng $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$ chỉ dùng để so sánh.

**Hai lượt quan sát được.** Mỗi mũi tên ghi hành động và phần thưởng; cả hai lượt bắt đầu ở Mát.

| Lượt | Dãy trạng thái, hành động, phần thưởng | $T$ | Xác suất dưới $\pi_{\mathrm{deu}}$ |
|---|---|---:|---:|
| lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $4$ | $\tfrac1{128}$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $3$ | $\tfrac1{16}$ |

Lượt 1 là quỹ đạo của Ví dụ 02.2. Xác suất của lượt 2 là tích các thừa số chính sách và môi trường: $\tfrac12\cdot1\cdot\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac1{16}$.

Hai lượt cho bảy mẫu chuyển. Chuyển Mát, nhanh xuất hiện ba lần và lần nào cũng sang Nóng, nên dữ liệu không cho thấy khả năng ở lại Mát của hành động này.
:::

![Đồ thị chuyển của xe đua với ba nút Mát (M), Nóng (N) và Quá nhiệt (Q, kết thúc). Mỗi cạnh ghi hành động, một dấu hỏi thay cho xác suất, và phần thưởng.](img/lec-05/racing-hidden-deck.svg)

Các dấu hỏi trên hình là phần của Ví dụ 03.1 mà tác tử không có.

::: definition Định nghĩa 05.1 (Bài toán dự đoán phi mô hình)
**Giả thiết.** Quá trình quyết định Markov (MDP) hữu hạn với hàm động lực $p$ không đổi theo thời gian; tác tử quan sát đủ trạng thái; chính sách $\pi(a\mid s)$ trên trạng thái được giữ cố định.

**Dữ liệu theo chính sách** (on-policy data) là một dãy lượt, mỗi lượt là dãy mẫu chuyển nối tiếp $(S_t,A_t,R_{t+1},S_{t+1})$ với $A_t\sim\pi(\cdot\mid S_t)$ và $(S_{t+1},R_{t+1})\sim p(\cdot,\cdot\mid S_t,A_t)$.

**Bài toán dự đoán phi mô hình** cho chính sách $\pi$ và dữ liệu theo chính sách, không cho $p$, và đòi một bảng $V$ trên $\mathcal S^+$, bằng $0$ ở trạng thái kết thúc, sao cho $V(s)$ xấp xỉ $v_\pi(s)$ với mọi $s\in\mathcal S$.
:::

Hai lượt của Ví dụ 05.1 là dữ liệu theo chính sách cho $\pi_{\mathrm{deu}}$. Bài toán khác bài toán điều khiển (Nhận xét 02.17) ở chỗ chính sách không đổi trong khi học, và khác đánh giá chính sách của Bài 04 ở đầu vào: dữ liệu thay cho $p$. Bài thực hành Lunar Lander không thỏa đủ giả thiết: quan sát liên tục được gộp thành ô, và các quan sát cùng ô có phân phối phần tương lai khác nhau, nên ô không có tính Markov.

<!-- note-topic-id: lec-05-topic-05 -->
### 1.2 Mốc so sánh: đếm tần suất rồi giải hệ

Công cụ của Bài 03 đã cho một cách giải: đếm tần suất trong dữ liệu để dựng một mô hình, rồi giải phương trình Bellman của mô hình đó. Cách này là có mô hình theo Định nghĩa 01.15, vì tác tử tự dựng mô hình trước khi tính giá trị.

::: definition Định nghĩa 05.2 (Mô hình đếm, ước lượng tương đương chắc chắn)
Cho một tập lượt $\mathcal D$. Với mỗi $s\in\mathcal S$ có $n(s)\ge1$ chuyển rời $s$ trong $\mathcal D$:

- $\hat p(s'\mid s)$ là tỉ lệ các chuyển rời $s$ đi tới $s'$;
- $\hat r(s)$ là trung bình phần thưởng của các chuyển rời $s$.

Cặp $(\hat p,\hat r)$ là **mô hình đếm** (count-based model) của $\mathcal D$, như Ví dụ 01.11 nhưng theo trạng thái dưới chính sách $\pi$. Khi mọi $s\in\mathcal S$ có $n(s)\ge1$, nghiệm $\hat V$ của $\hat V=\hat r+\gamma\hat p\hat V$, phương trình Bellman với $(\hat p,\hat r)$ thay cho $(P_\pi,r_\pi)$, là **ước lượng tương đương chắc chắn** (certainty-equivalence estimate) của $v_\pi$: nó coi mô hình đếm là chắc chắn đúng.
:::

::: example Ví dụ 05.2 (Mô hình đếm từ hai lượt)
**Dữ kiện.** Lượt 1: $\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{1}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{-10}\mathrm Q$; lượt 2: $\mathrm M\xrightarrow{1}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{-10}\mathrm Q$; $\gamma=\tfrac12$; $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$.

**Đếm từ Mát.** Bốn chuyển: một ở lại Mát với phần thưởng $1$, ba sang Nóng với phần thưởng $2$. Do đó $\hat p(\mathrm M\mid\mathrm M)=\tfrac14$, $\hat p(\mathrm N\mid\mathrm M)=\tfrac34$, $\hat r(\mathrm M)=\tfrac{1+2+2+2}{4}=\tfrac74$.

**Đếm từ Nóng.** Ba chuyển: một về Mát với phần thưởng $1$, hai vào Quá nhiệt với phần thưởng $-10$. Do đó $\hat p(\mathrm M\mid\mathrm N)=\tfrac13$, $\hat p(\mathrm N\mid\mathrm N)=0$, $\hat r(\mathrm N)=\tfrac{1-10-10}{3}=-\tfrac{19}3$.

**Giải hệ.**

$$
\begin{aligned}
\hat V(\mathrm M)&=\tfrac74+\tfrac12\bigl(\tfrac14\hat V(\mathrm M)+\tfrac34\hat V(\mathrm N)\bigr),\\
\hat V(\mathrm N)&=-\tfrac{19}3+\tfrac12\cdot\tfrac13\hat V(\mathrm M).
\end{aligned}
$$

Phương trình đầu cho $\tfrac78\hat V(\mathrm M)=\tfrac74+\tfrac38\hat V(\mathrm N)$, tức $\hat V(\mathrm M)=2+\tfrac37\hat V(\mathrm N)$. Thế vào phương trình sau: $\hat V(\mathrm N)=-\tfrac{19}3+\tfrac13+\tfrac1{14}\hat V(\mathrm N)$, nên $\tfrac{13}{14}\hat V(\mathrm N)=-6$ và $\hat V(\mathrm N)=-\tfrac{84}{13}$. Khi đó $\hat V(\mathrm M)=2-\tfrac{36}{13}=-\tfrac{10}{13}$.

**So sánh.** $\hat V=(-\tfrac{10}{13};-\tfrac{84}{13})\approx(-0{,}769;-6{,}462)$, cách $v_{\pi_{\mathrm{deu}}}$ khoảng $2{,}18$ ở Mát và $1{,}52$ ở Nóng.

Dưới $\pi_{\mathrm{deu}}$, xác suất thật để xe đi từ Mát sang Nóng là $\tfrac12\cdot\tfrac12=\tfrac14$, còn tần suất đếm được là $\tfrac34$. Mô hình đếm tin tần suất này và đánh giá Mát thấp hơn giá trị đúng.
:::

![Đếm chuyển từ hai lượt. Từ Mát: ba chuyển sang Nóng, một ở lại Mát; tần suất sang Nóng ba phần tư, xác suất thật một phần tư. Từ Nóng: một về Mát, hai vào Quá nhiệt; tần suất hai phần ba, xác suất thật một nửa. Bên phải, nghiệm của mô hình đếm đặt cạnh giá trị đúng.](img/lec-05/count-model-deck.svg)

Trên hình, tần suất Nóng vào Quá nhiệt cũng lệch, $\tfrac23$ so với $\tfrac12$, cùng hướng với tần suất Mát sang Nóng, nên cả hai giá trị của mô hình đếm thấp hơn giá trị đúng. Mô hình còn dựa vào tính Markov để ghép các chuyển của những lượt khác nhau.

<!-- note-topic-id: lec-05-topic-24 -->
### 1.3 Ứng dụng

Ba hệ thống dưới đây học một hàm giá trị từ các ván tự chơi bằng mục tiêu lấy từ dữ liệu. Chỉ mạng giá trị của AlphaGo đánh giá một chính sách cố định; ở TD-Gammon và AlphaGo Zero, chính sách đổi trong khi học, và phần học giá trị dùng phép cập nhật của chương này.

- **Mạng giá trị của AlphaGo.** Mạng được huấn luyện bằng đánh giá chính sách Monte Carlo trên các ván tự chơi của mạng chính sách học tăng cường, với $30$ triệu thế cờ, mỗi thế cờ lấy ngẫu nhiên từ một ván tự chơi riêng để các mẫu không tương quan (Sutton và Barto 2018, §16.6, tr. 445–446). Mục tiêu của mỗi thế cờ là kết quả cuối ván.
- **Đầu giá trị của AlphaGo Zero.** Đầu ra $v$ của mạng được huấn luyện để cực tiểu $(z-v)^2$, với $z=+1$ nếu bên đi ở thế cờ đó thắng ván tự chơi và $-1$ nếu thua (Silver và cộng sự 2017, phương trình 1). Kết quả cuối ván là lợi tức của mọi thế cờ trong ván khi phần thưởng chỉ đến ở cuối và $\gamma=1$.
- **TD-Gammon.** Nhắc lại Tình huống 01.1: giá trị của một thế cờ backgammon là xác suất thắng. Mạng nơ-ron của TD-Gammon học giá trị đó từ các ván tự chơi bằng TD($\lambda$), một phương pháp có mục tiêu đọc giá trị ước lượng của thế cờ kế tiếp thay vì chờ kết quả cuối ván, và chọn nước đi dẫn tới thế cờ có giá trị ước lượng cao nhất (Sutton và Barto 2018, §16.1, tr. 421–424).

![Bảng ba hàng AlphaGo, TD-Gammon, Lunar Lander của bài thực hành, với các cột dữ liệu, giá trị cần học và mục tiêu. AlphaGo dùng kết quả cuối ván làm mục tiêu Monte Carlo; TD-Gammon dùng mục tiêu TD; Lunar Lander dùng bảng 9 216 ô với cả Monte Carlo và TD(0).](img/lec-05/applications-pred-deck.svg)

Cột mục tiêu của hình tách hai cách học; hàng cuối là notebook thực hành của chương, làm cùng việc ở quy mô bảng cho một bộ điều khiển cố định.

**Câu hỏi tự kiểm tra.**

1. Thêm vào dữ liệu của Ví dụ 05.2 lượt $\mathrm M\xrightarrow{\mathrm{ch},1}\mathrm M\xrightarrow{\mathrm{ch},1}\mathrm M\xrightarrow{\mathrm{nh},2}\mathrm N\xrightarrow{\mathrm{nh},-10}\mathrm Q$. Tính lại $\hat p(\mathrm N\mid\mathrm M)$. Tần suất mới gần xác suất thật $\tfrac14$ hơn hay xa hơn?
2. AlphaGo chỉ lấy một thế cờ từ mỗi ván. Nếu lấy mọi thế cờ của mỗi ván, các mục tiêu trong cùng một ván có độc lập với nhau không, và vì sao?

::: solution Lời giải câu hỏi tự kiểm tra
1. Từ Mát có thêm ba chuyển: hai ở lại Mát, một sang Nóng. Tổng là bảy chuyển, bốn sang Nóng, nên $\hat p(\mathrm N\mid\mathrm M)=\tfrac47\approx0{,}57$. Tần suất gần $\tfrac14$ hơn $\tfrac34$ nhưng vẫn xa.
2. Không. Mọi thế cờ của một ván có cùng kết quả cuối ván, nên các mục tiêu trong một ván bằng nhau hoặc gần nhau, tức tương quan mạnh. Lấy một thế cờ mỗi ván cho các mẫu từ những ván độc lập.
:::

Đếm tần suất sai $2{,}18$ ở Mát và vẫn phải dựng rồi giải một mô hình; chúng ta cần một ước lượng dùng thẳng các lợi tức quan sát được.

<!-- note-topic-id: lec-05-topic-02 -->
## 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên

Theo Định nghĩa 02.14, $v_\pi(\mathrm M)$ là kỳ vọng của lợi tức từ một bước xe ở Mát. Mỗi lượt của Ví dụ 05.1 cho một số lợi tức đã xảy ra, nên chúng ta lấy trung bình của chúng thay cho kỳ vọng.

### 2.1 Lợi tức sau lần ghé

::: example Ví dụ 05.3 (Lợi tức của lượt 1 tính ngược)
**Dữ kiện.** Lượt 1 của Ví dụ 05.1: $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$, nên $(R_1,R_2,R_3,R_4)=(2,1,2,-10)$, $T=4$; $\gamma=\tfrac12$.

**Tính ngược.** Theo Mệnh đề 02.10(a), bắt đầu từ $G_4=0$:

| $t$ | $S_t$ | $R_{t+1}$ | $G_t=R_{t+1}+\tfrac12G_{t+1}$ |
|---:|---|---:|---:|
| $3$ | $\mathrm N$ | $-10$ | $-10+\tfrac12\cdot0=-10$ |
| $2$ | $\mathrm M$ | $2$ | $2+\tfrac12\cdot(-10)=-3$ |
| $1$ | $\mathrm N$ | $1$ | $1+\tfrac12\cdot(-3)=-\tfrac12$ |
| $0$ | $\mathrm M$ | $2$ | $2+\tfrac12\cdot(-\tfrac12)=\tfrac74$ |

Mát có hai lợi tức đã xảy ra, $\tfrac74$ và $-3$; Nóng có $-\tfrac12$ và $-10$.
:::

![Lượt 1 trên trục thời gian từ t bằng 0 đến 4, trạng thái Mát, Nóng, Mát, Nóng, Quá nhiệt, phần thưởng 2, 1, 2, âm 10 trên các mũi tên. Mũi tên cong chạy ngược từ phải sang trái ghi G3 bằng âm 10, G2 bằng âm 3, G1 bằng âm một nửa, G0 bằng bảy phần tư.](img/lec-05/returns-backward-deck.svg)

Hình đọc từ phải sang trái, đúng thứ tự tính của bảng: mỗi $G_t$ lấy phần thưởng ngay sau bước $t$ cộng một nửa $G_{t+1}$ vừa tính. Hai lợi tức của Mát khác nhau xa, $\tfrac74$ và $-3$, vì phần thưởng $-10$ cách $t=0$ bốn bước nhưng cách $t=2$ chỉ hai bước.

Một lượt có thể đi qua một trạng thái nhiều lần, nên phải chọn lợi tức nào làm mẫu. Một cách trực quan, khi xe quay lại Mát ở $t=2$, phần lượt từ đó có cùng phân phối với một lượt mới bắt đầu ở Mát, vì phân phối của phần tương lai chỉ phụ thuộc trạng thái hiện tại.

::: definition Định nghĩa 05.3 (Lần ghé, lần ghé đầu tiên, mọi lần ghé)
Cho một lượt với thời điểm kết thúc $T$ và một trạng thái $s\in\mathcal S$. Một **lần ghé** (visit) $s$ là một chỉ số bước $t$ có hai tính chất:

- **đứng trước kết thúc:** $t<T$, nên sau $t$ còn ít nhất một phần thưởng;
- **ở đúng trạng thái:** $S_t=s$.

Gọi $t_1<t_2<\dots<t_{N_e(s)}$ là các lần ghé $s$ trong lượt, với $N_e(s)$ là số lần ghé. **Lần ghé đầu tiên** (first visit) là $t_1$. Quy tắc **lần ghé đầu tiên** lấy một mẫu $G_{t_1}$ từ mỗi lượt có $N_e(s)\ge1$; quy tắc **mọi lần ghé** (every visit) lấy $N_e(s)$ mẫu $G_{t_1},\dots,G_{t_{N_e(s)}}$.
:::

![Trục thời gian của lượt 1, các bước 0 đến 4. Mát ở bước 0 và 2, Nóng ở bước 1 và 3, Quá nhiệt ở bước 4. Bước 0 của Mát và bước 1 của Nóng được tô là lần ghé đầu; bước 2 và 3 là các lần ghé sau.](img/lec-05/visits-timeline-deck.svg)

Trên lượt 1 của hình, Mát có $N_e(\mathrm M)=2$ lần ghé, $t_1=0$ và $t_2=2$; Nóng có $t_1=1$, $t_2=3$. Quy tắc lần ghé đầu tiên lấy $G_0=\tfrac74$ cho Mát và $G_1=-\tfrac12$ cho Nóng; quy tắc mọi lần ghé lấy thêm $G_2=-3$ và $G_3=-10$.

::: example Ví dụ 05.4 (Lần ghé đầu tiên trên lượt 2; hai thời điểm không là lần ghé đầu tiên)
**Dữ kiện.** Lượt 2: $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$, $T=3$; $\gamma=\tfrac12$. Tính ngược: $G_2=-10$, $G_1=2+\tfrac12\cdot(-10)=-3$, $G_0=1+\tfrac12\cdot(-3)=-\tfrac12$.

**Lần ghé.** Mát ở $t=0$ và $t=1$, liền nhau qua chuyển chậm giữ xe ở Mát; Nóng ở $t=2$. Lần ghé đầu tiên của Mát là $t=0$, với mẫu $G_0=-\tfrac12$; của Nóng là $t=2$, với mẫu $G_2=-10$.

**Không là lần ghé đầu tiên.** Bước $t=2$ của lượt 1 là một lần ghé Mát nhưng không là lần ghé đầu tiên, vì Mát đã được ghé ở $t=0$. Bước $t=4$ của lượt 1 không là lần ghé nào, vì $t=T$: sau bước đó không còn phần thưởng, và $S_4=\mathrm Q$ là trạng thái kết thúc.
:::

![Hai khung. Trái, lượt 2: Mát ở t bằng 0 và 1, nối bằng một chuyển giữ xe ở Mát; Mát ở t bằng 0 tô vàng là lần ghé đầu, Mát ở t bằng 1 là lần ghé thứ hai. Phải, lượt 1: Mát ở t bằng 2 viền đứt không là lần ghé đầu; mũi tên từ đó chỉ về lần ghé Mát trước, ở t bằng 0.](img/lec-05/first-visit-pair-deck.svg)

Hai lần ghé Mát liền nhau ở khung trái và cách nhau hai bước ở khung phải; khoảng cách đó không thuộc Định nghĩa 05.3. Thuộc tính khung phải vi phạm là "sớm nhất".

Hai quy tắc của Định nghĩa 05.3 khác nhau ở số mẫu và quan hệ giữa các mẫu. Lần ghé đầu tiên là trường hợp riêng $k=1$ của lần ghé thứ $k$; với một lượt chỉ ghé $s$ một lần, hai quy tắc lấy cùng một mẫu. Mẫu lần ghé đầu tiên của các lượt độc lập thì độc lập; các mẫu mọi lần ghé trong một lượt dùng chung phần đuôi của lượt, như $G_0=\tfrac74$ và $G_2=-3$ của lượt 1 cùng chứa phần thưởng $-10$.

Mệnh đề sau cho thấy mọi mẫu của cả hai quy tắc có kỳ vọng $v_\pi(s)$, dù thời điểm ghé là ngẫu nhiên.

::: proposition Mệnh đề 05.4 (Kỳ vọng của lợi tức sau lần ghé thứ $k$)
**Giả thiết.** MDP hữu hạn; chính sách $\pi$ cố định trên trạng thái; $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma<1$; $s\in\mathcal S$, $k\ge1$ với $\Pr_\pi(N_e(s)\ge k)>0$.

**Kết luận.**

$$
\mathbb E_\pi\bigl[G_{t_k}\mid N_e(s)\ge k\bigr]=v_\pi(s).
$$
:::

::: proof Chứng minh Mệnh đề 05.4
**Lộ trình.** Tách biến cố "lần ghé thứ $k$ xảy ra" theo thời điểm $t$ của nó; tại mỗi $t$ cố định, biến cố được xác định bởi lịch sử $H_t$, nên Bổ đề 03.2(b) áp dụng.

**Tại một thời điểm cố định.** Biến cố $\{t_k=t\}$ nghĩa là trong $S_0,\dots,S_t$ có đúng $k$ phần tử bằng $s$ và $S_t=s$; nó được xác định bởi $H_t$. Hàm chỉ báo $\mathbf 1\{t_k=t\}$, bằng $1$ khi biến cố xảy ra và $0$ khi không, là một hàm của $H_t$. Theo luật kỳ vọng lặp rồi Bổ đề 03.2(b),

$$
\begin{aligned}
\mathbb E_\pi\bigl[G_t\,\mathbf 1\{t_k=t\}\bigr]&=\mathbb E_\pi\bigl[\mathbb E_\pi[G_t\mid H_t]\,\mathbf 1\{t_k=t\}\bigr]\\
&=\mathbb E_\pi\bigl[v_\pi(S_t)\,\mathbf 1\{t_k=t\}\bigr]\\
&=v_\pi(s)\Pr_\pi(t_k=t),
\end{aligned}
$$

trong đó đẳng thức cuối dùng $S_t=s$ trên biến cố $\{t_k=t\}$.

**Cộng theo thời điểm.** Các biến cố $\{t_k=t\}$, $t=0,1,\dots$, rời nhau, và hợp của chúng là $\{N_e(s)\ge k\}$. Tổng $\sum_t\lvert G_t\rvert\mathbf 1\{t_k=t\}$ có nhiều nhất một số hạng khác $0$, không vượt quá $R_{\max}/(1-\gamma)$ theo Mệnh đề 02.10(b), nên được đổi thứ tự tổng và kỳ vọng:

$$
\mathbb E_\pi\bigl[G_{t_k}\mathbf 1\{N_e(s)\ge k\}\bigr]=\sum_{t\ge0}\mathbb E_\pi\bigl[G_t\mathbf 1\{t_k=t\}\bigr]=v_\pi(s)\Pr_\pi\bigl(N_e(s)\ge k\bigr).
$$

Chia hai vế cho $\Pr_\pi(N_e(s)\ge k)>0$ được kết luận. $\square$
:::

Bổ đề 03.2(c) cho $\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s)$ tại một thời điểm $t$ cố định. Mệnh đề 05.4 mở rộng đẳng thức đó sang thời điểm ghé ngẫu nhiên $t_k$, nhờ biến cố $\{t_k=t\}$ xác định được từ $H_t$. Khi trạng thái không có tính Markov, lợi tức sau lần ghé đầu và sau các lần ghé sau có thể có kỳ vọng khác nhau.

<!-- note-topic-id: lec-05-topic-04 -->
### 2.2 Trung bình mẫu, mục tiêu cập nhật và bước học

Quy tắc lần ghé đầu tiên cho mỗi trạng thái một mẫu mỗi lượt. Thay kỳ vọng bằng trung bình các mẫu trên hai lượt: sau lượt 1, $V(\mathrm M)=\tfrac74$; sau lượt 2, $V(\mathrm M)=\tfrac12\bigl(\tfrac74-\tfrac12\bigr)=\tfrac58$. Phép tính này giống ĐÁNH-GIÁ-LẶP (Thuật toán 04.8) ở chỗ sửa từng ô của bảng, và khác ở chỗ trung bình trên các lượt thay cho kỳ vọng theo $p$.

![Trục số giá trị của Mát. Sau lượt 1, điểm V bằng bảy phần tư; sau lượt 2, điểm V bằng năm phần tám, trung bình của bảy phần tư và âm một nửa. Vạch đứng đánh dấu giá trị đúng 24 phần 17.](img/lec-05/mc-average-deck.svg)

Trên hình, ước lượng tại Mát đi từ $\tfrac74$ xuống $\tfrac58$, ở hai phía của giá trị đúng $\tfrac{24}{17}\approx1{,}41$.

::: definition Định nghĩa 05.5 (Ước lượng Monte Carlo)
Cố định một quy tắc lần ghé (Định nghĩa 05.3). Với $s\in\mathcal S$, gọi $g_1(s),g_2(s),\dots$ là các mẫu lợi tức quy tắc đó chọn tại $s$, theo thứ tự lượt và trong mỗi lượt theo thứ tự thời gian. Sau $n\ge1$ mẫu, **ước lượng Monte Carlo** của $v_\pi(s)$ là trung bình mẫu (sample average)

$$
V_n(s)=\frac1n\sum_{i=1}^{n}g_i(s).
$$

Khi $n=0$, bảng giữ giá trị khởi tạo $V_0(s)$.
:::

Chỉ số $n$ đếm mẫu của riêng trạng thái $s$, không đếm bước hay lượt: sau hai lượt, Mát có $n=2$ mẫu theo lần ghé đầu tiên và $n=4$ mẫu theo mọi lần ghé. Ước lượng ở mỗi trạng thái không dùng ước lượng ở trạng thái khác: $V_n(\mathrm M)$ không đọc $V_n(\mathrm N)$.

Định nghĩa 05.5 cần tổng của mọi mẫu đã chọn. Mệnh đề sau cho cùng trung bình chỉ từ trung bình cũ, số mẫu và mẫu mới.

::: proposition Mệnh đề 05.6 (Trung bình gia tăng)
**Giả thiết.** $V_n(s)$ là ước lượng Monte Carlo của Định nghĩa 05.5, $n\ge1$; $V_0(s)$ tùy ý.

**Kết luận.**

$$
V_n(s)=V_{n-1}(s)+\frac1n\bigl[g_n(s)-V_{n-1}(s)\bigr].
$$
:::

::: proof Chứng minh Mệnh đề 05.6
Với $n=1$, vế phải là $V_0(s)+g_1(s)-V_0(s)=g_1(s)=V_1(s)$, bất kể $V_0(s)$. Với $n\ge2$, tổng của $n-1$ mẫu đầu bằng $(n-1)V_{n-1}(s)$, nên $V_n(s)=\tfrac1n\bigl[(n-1)V_{n-1}(s)+g_n(s)\bigr]=V_{n-1}(s)+\tfrac1n\bigl[g_n(s)-V_{n-1}(s)\bigr]$. $\square$
:::

Đẳng thức có dạng "ước lượng cũ cộng một hệ số nhân sai lệch giữa mẫu mới và ước lượng cũ". Mọi phương pháp của chương dùng dạng này, chỉ khác ở con số đứng chỗ mẫu mới và ở hệ số.

<!-- note-topic-id: lec-05-topic-17 -->
::: definition Định nghĩa 05.7 (Mục tiêu cập nhật, bước học, quy tắc cập nhật)
Một **quy tắc cập nhật** (update rule) cho ô $V(s)$ của bảng có dạng

$$
V(s)\leftarrow\underbrace{V(s)}_{\text{(1)}}+\underbrace{\alpha}_{\text{(2)}}\bigl[\underbrace{\underbrace{Y}_{\text{(3)}}-V(s)}_{\text{(4)}}\bigr],
\tag{2.1}
$$

với bốn thành phần:

- (1) **ước lượng cũ** của $v_\pi(s)$;
- (2) **bước học** (step size, learning rate) $\alpha\in(0,1]$, có thể đổi theo lần cập nhật, viết $\alpha_n(s)$ ở lần cập nhật thứ $n$ của $s$;
- (3) **mục tiêu cập nhật** (update target) $Y$, một số tính từ dữ liệu;
- (4) **sai lệch** $Y-V(s)$ giữa mục tiêu và ước lượng cũ.

Mọi ô khác của bảng giữ nguyên. Một **mục tiêu Monte Carlo** tại $s$ là lợi tức $G_t$ sau một lần ghé $s$: nó gom mọi phần thưởng từ $t$ đến hết lượt và không đọc bảng $V$.
:::

Vì $\alpha\in(0,1]$, giá trị mới $(1-\alpha)V(s)+\alpha Y$ nằm giữa ước lượng cũ và mục tiêu. Mệnh đề 05.6 là trường hợp riêng $Y=g_n(s)$, $\alpha_n(s)=\tfrac1n$: trung bình mẫu là quy tắc cập nhật với bước học $\tfrac1n$. Thế số ở lượt 2: $\tfrac58=\tfrac74+\tfrac12\bigl(-\tfrac12-\tfrac74\bigr)$, với ước lượng cũ $\tfrac74$, bước học $\tfrac12$, mục tiêu $-\tfrac12$, sai lệch $-\tfrac94$.

Mục tiêu cập nhật quyết định quy tắc ước lượng cái gì: mục tiêu Monte Carlo có kỳ vọng $v_\pi(s)$ theo Mệnh đề 05.4.

::: example Ví dụ 05.5 (Mục tiêu Monte Carlo, phi ví dụ $R_1$ và hai bước học trên hai lượt)
**Dữ kiện.** Lượt 1 với $G_0=\tfrac74$, $G_1=-\tfrac12$, $G_2=-3$, $G_3=-10$; lượt 2 với $G_0=-\tfrac12$, $G_1=-3$, $G_2=-10$; $\gamma=\tfrac12$; bảng khởi tạo $V=(0;0)$; dưới $\pi_{\mathrm{deu}}$, $r_\pi(\mathrm M)=\tfrac32$ và $v_\pi(\mathrm M)=\tfrac{24}{17}$.

**Hai mục tiêu Monte Carlo tại Mát.** Ở lượt 1, quy tắc lần ghé đầu tiên dùng mục tiêu $G_0=\tfrac74$; quy tắc mọi lần ghé dùng thêm $G_2=-3$. Hai mục tiêu khác nhau ở lần ghé được chọn, nhưng cả hai là lợi tức sau một lần ghé Mát.

**Không là mục tiêu Monte Carlo.** Phần thưởng $R_1=2$ ở lượt 1 không là mục tiêu Monte Carlo tại Mát: nó bỏ mọi phần thưởng sau bước đầu, trái với "gom mọi phần thưởng đến hết lượt", nên kỳ vọng của nó là $r_\pi(\mathrm M)=\tfrac32$, khác $v_\pi(\mathrm M)=\tfrac{24}{17}$.

**Hai bước học, lần ghé đầu tiên.** Cột $\alpha_n=\tfrac1n$ dùng Mệnh đề 05.6; cột $\alpha=\tfrac12$ dùng (2.1) với bước hằng.

| Sau lượt | Mục tiêu tại Mát, Nóng | $V$ với $\alpha_n=\tfrac1n$ | $V$ với $\alpha=\tfrac12$ |
|---|---|---|---|
| $1$ | $\tfrac74$; $-\tfrac12$ | $(\tfrac74;-\tfrac12)$ | $(\tfrac78;-\tfrac14)$ |
| $2$ | $-\tfrac12$; $-10$ | $(\tfrac58;-\tfrac{21}4)$ | $(\tfrac3{16};-\tfrac{41}8)$ |

Hàng thứ hai, tại Mát: $\tfrac74+\tfrac12\bigl(-\tfrac12-\tfrac74\bigr)=\tfrac58$ và $\tfrac78+\tfrac12\bigl(-\tfrac12-\tfrac78\bigr)=\tfrac3{16}$. Tại Nóng: $-\tfrac12+\tfrac12\bigl(-10+\tfrac12\bigr)=-\tfrac{21}4$ và $-\tfrac14+\tfrac12\bigl(-10+\tfrac14\bigr)=-\tfrac{41}8$.

Với bước $\tfrac1n$, mẫu đầu tiên xóa hẳn giá trị khởi tạo $0$; với bước $\tfrac12$, giá trị khởi tạo còn trọng số $\tfrac14$ sau hai mẫu: $\tfrac3{16}=\tfrac14\cdot0+\tfrac14\cdot\tfrac74+\tfrac12\cdot(-\tfrac12)$.
:::

![Hai khung cạnh nhau trên lượt 1, các bước 0 đến 4 với phần thưởng 2, 1, 2, âm 10. Khung trái: lợi tức từ bước 0 gom cả bốn phần thưởng đến hết lượt. Khung phải: chỉ giữ phần thưởng đầu R1, ba phần thưởng sau bị bỏ.](img/lec-05/mc-target-pair-deck.svg)

Khung trái của hình gom cả bốn phần thưởng của lượt 1 vào $G_0=\tfrac74$, khung phải giữ một, $R_1=2$; thuộc tính bị vi phạm ở khung phải là "gom mọi phần thưởng đến hết lượt". Bước học cũng có phi ví dụ: $\alpha=2$ không thuộc $(0,1]$, và từ $V(\mathrm M)=0$ với mục tiêu $\tfrac74$ nó cho $\tfrac72$, vượt qua mục tiêu.

Hệ số $\tfrac14$ của giá trị khởi tạo trong Ví dụ 05.5 là trường hợp $n=2$ của mệnh đề sau.

::: proposition Mệnh đề 05.8 (Trọng số của bước học hằng)
**Giả thiết.** $V_n=V_{n-1}+\alpha\,[g_n-V_{n-1}]$ với $n\ge1$, hằng số $\alpha\in(0,1]$, giá trị khởi tạo $V_0$.

**Kết luận.** Với mọi $n\ge1$,

$$
V_n=(1-\alpha)^nV_0+\sum_{i=1}^{n}\alpha(1-\alpha)^{n-i}g_i,
$$

và tổng các trọng số $(1-\alpha)^n+\sum_{i=1}^n\alpha(1-\alpha)^{n-i}$ bằng $1$.
:::

::: proof Chứng minh Mệnh đề 05.8
Quy nạp theo $n$. Với $n=1$, $V_1=(1-\alpha)V_0+\alpha g_1$. Nếu công thức đúng với $n-1$, viết quy tắc thành $V_n=(1-\alpha)V_{n-1}+\alpha g_n$ và thế giả thiết quy nạp: thừa số $1-\alpha$ nhân vào mọi trọng số cũ, nên $V_0$ có trọng số $(1-\alpha)^n$, $g_i$ có trọng số $\alpha(1-\alpha)^{n-i}$ với $i<n$, và $g_n$ có trọng số $\alpha$. Áp dụng công thức cho $V_0=1$, $g_i=1$ với mọi $i$: quy tắc giữ $V_n=1$, nên tổng các trọng số bằng $1$. $\square$
:::

Với bước hằng, mẫu cách lần cập nhật hiện tại $j$ lần có trọng số $\alpha(1-\alpha)^j$; với $\alpha=\tfrac12$ là $\tfrac12,\tfrac14,\tfrac18,\dots$ Trung bình mẫu cho mọi mẫu cùng trọng số $\tfrac1n$; bước hằng cho mẫu mới trọng số lớn hơn và giữ một phần giá trị khởi tạo. Đầu giá trị của AlphaGo Zero (mục 1.3) dùng mục tiêu Monte Carlo $z$ và giảm $(z-v)^2$ bằng bước giảm gradient (gradient descent); quy tắc (2.1) là một bước giảm gradient của $\tfrac12(Y-V(s))^2$ theo $V(s)$ với bước $\alpha$.

<!-- note-topic-id: lec-05-topic-03 -->
### 2.3 Thuật toán, chạy tay và cài đặt

Thuật toán dưới đây ghép Định nghĩa 05.3, Mệnh đề 05.6 và Định nghĩa 05.7. Sau khi sinh một lượt theo chính sách, nó tính mọi lợi tức bằng một lần duyệt ngược, rồi duyệt xuôi để nhận ra lần ghé đầu tiên của từng trạng thái và cập nhật trung bình.

::: algorithm Thuật toán 05.9 (Dự đoán Monte Carlo, MC-LẦN-GHÉ-ĐẦU)
**Đầu vào.** Chính sách $\pi$ cần đánh giá, chạy được trên môi trường; $0\le\gamma<1$; số lượt $M$; cờ chọn quy tắc lần ghé (mặc định: lần ghé đầu tiên); bước học $\alpha$ hằng, hoặc không cho để dùng $\alpha_n=1/n$.

**Đầu ra.** Bảng ước lượng $V$ và bảng đếm $N$.

`MC-LẦN-GHÉ-ĐẦU`$(\pi,\gamma,M)$, với cờ quy tắc lần ghé và $\alpha$ là tham số tùy chọn ở Đầu vào
1. $V(s)\leftarrow0$, $N(s)\leftarrow0$ với mọi $s\in\mathcal S$.
2. Lặp $M$ lần:
   1. **Sinh lượt:** $(S_0,R_1,S_1,\dots,R_T,S_T)\leftarrow$ `SINH-LƯỢT`$(\pi)$; nếu lượt bị cắt trước khi kết thúc, bỏ lượt.
   2. **Tính lợi tức:** $(G_0,\dots,G_{T-1})\leftarrow$ `TÍNH-LỢI-TỨC`$(R_1,\dots,R_T,\gamma)$.
   3. **Duyệt xuôi:** $\mathcal V\leftarrow\varnothing$, tập trạng thái đã ghé trong lượt. Với $t=0,1,\dots,T-1$: nếu $S_t\notin\mathcal V$, thêm $S_t$ vào $\mathcal V$ và gọi `CẬP-NHẬT-TRUNG-BÌNH`$(S_t,G_t)$.
3. Trả $(V,N)$.

`TÍNH-LỢI-TỨC`$(R_1,\dots,R_T,\gamma)$
1. $g\leftarrow0$.
2. Với $t=T-1,T-2,\dots,0$: $g\leftarrow R_{t+1}+\gamma g$; $G_t\leftarrow g$.
3. Trả $(G_0,\dots,G_{T-1})$.

`CẬP-NHẬT-TRUNG-BÌNH`$(s,g)$
1. $N(s)\leftarrow N(s)+1$.
2. $V(s)\leftarrow V(s)+\alpha\,[g-V(s)]$, với $\alpha=1/N(s)$ khi không cho bước hằng.

**Chi phí mỗi lượt.** $O(T)$ phép tính cho hai pha; bộ nhớ $O(\lvert\mathcal S\rvert)$ cho $V$, $N$ và $O(T)$ cho lượt đang giữ.
:::

`SINH-LƯỢT`$(\pi)$ chạy chính sách trên môi trường và ghi lại trạng thái, phần thưởng; thuật toán không đọc $p$ ở dòng nào. Với quy tắc mọi lần ghé, dòng 2.3 bỏ phép thử $S_t\notin\mathcal V$ và gọi `CẬP-NHẬT-TRUNG-BÌNH` ở mọi $t$.

::: example Ví dụ 05.6 (Chạy tay MC-LẦN-GHÉ-ĐẦU trên hai lượt)
**Dữ kiện.** Lượt 1: $\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{1}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{-10}\mathrm Q$, lợi tức $(G_0,G_1,G_2,G_3)=(\tfrac74,-\tfrac12,-3,-10)$; lượt 2: $\mathrm M\xrightarrow{1}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{-10}\mathrm Q$, lợi tức $(G_0,G_1,G_2)=(-\tfrac12,-3,-10)$; $\gamma=\tfrac12$; $\alpha_n=1/n$; $V=(0;0)$, $N=(0;0)$.

**Duyệt xuôi.** Mỗi hàng là một bước của dòng 2.3; hàng có lần ghé đầu gọi `CẬP-NHẬT-TRUNG-BÌNH`.

| Lượt | $t$ | $S_t$ | Lần ghé đầu? | $G_t$ | $N(S_t)$ | $V(S_t)$ mới |
|---|---:|---|---|---:|---:|---|
| 1 | 0 | $\mathrm M$ | có | $\tfrac74$ | $1$ | $0+1\cdot(\tfrac74-0)=\tfrac74$ |
| 1 | 1 | $\mathrm N$ | có | $-\tfrac12$ | $1$ | $0+1\cdot(-\tfrac12-0)=-\tfrac12$ |
| 1 | 2 | $\mathrm M$ | không | $-3$ | $1$ | giữ $\tfrac74$ |
| 1 | 3 | $\mathrm N$ | không | $-10$ | $1$ | giữ $-\tfrac12$ |
| 2 | 0 | $\mathrm M$ | có | $-\tfrac12$ | $2$ | $\tfrac74+\tfrac12(-\tfrac12-\tfrac74)=\tfrac58$ |
| 2 | 1 | $\mathrm M$ | không | $-3$ | $2$ | giữ $\tfrac58$ |
| 2 | 2 | $\mathrm N$ | có | $-10$ | $2$ | $-\tfrac12+\tfrac12(-10+\tfrac12)=-\tfrac{21}4$ |

**Kết quả.** $V=(\tfrac58;-\tfrac{21}4)$, cách $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$ là $\tfrac{107}{136}\approx0{,}79$ ở Mát và $\tfrac{21}{68}\approx0{,}31$ ở Nóng, so với $2{,}18$ và $1{,}52$ của mô hình đếm.

Ở lượt 2, tập $\mathcal V$ chứa Mát sau bước $t=0$, nên tự chuyển ở $t=1$ không cho mẫu thứ hai. Với quy tắc mọi lần ghé, Mát nhận bốn mẫu $\tfrac74,-3,-\tfrac12,-3$ và Nóng ba mẫu $-\tfrac12,-10,-10$, cho $V=(-\tfrac{19}{16};-\tfrac{41}6)$.
:::

Hai hàm dưới đây cài đặt Thuật toán 05.9, trùng tên hàm trong notebook thực hành. Một lượt là từ điển `{"states": [S_0, …, S_T], "rewards": [R_1, …, R_T], "terminated": bool}`, với `rewards[t]` là $R_{t+1}$; tập trạng thái là danh sách `states`. Khác notebook, `mc_prediction` mặc định `first_visit=True`.

```python fold
def compute_returns(rewards, gamma):
    # TÍNH-LỢI-TỨC: duyệt ngược, G_T = 0 và G_t = R_{t+1} + γ G_{t+1}
    # rewards[t] là R_{t+1}; trả danh sách [G_0, G_1, ..., G_{T-1}]
    G = [0] * len(rewards)
    g = 0
    for t in range(len(rewards) - 1, -1, -1):
        g = rewards[t] + gamma * g
        G[t] = g
    return G
```

```python fold
def mc_prediction(episodes, states, gamma, first_visit=True, alpha=None):
    # MC-LẦN-GHÉ-ĐẦU (first_visit=True) hay mọi lần ghé (first_visit=False)
    # alpha=None: trung bình mẫu, bước học α_n = 1/N(s); alpha là số: bước học hằng
    V = {s: 0 for s in states}               # V(s) = 0, N(s) = 0
    N = {s: 0 for s in states}
    skipped = 0
    for ep in episodes:
        if not ep["terminated"]:              # lượt bị cắt ngắn: không có G_t đầy đủ, bỏ
            skipped += 1
            continue
        G = compute_returns(ep["rewards"], gamma)   # pha 1: G_t tính ngược
        visited = set()                       # pha 2: duyệt xuôi, 𝒱 = tập trạng thái đã ghé
        for t, g in enumerate(G):
            s = ep["states"][t]
            if first_visit and s in visited:
                continue                      # không phải lần ghé đầu tiên của s
            visited.add(s)
            N[s] += 1                         # CẬP-NHẬT-TRUNG-BÌNH(s, G_t)
            step = (g - V[s]) / N[s] if alpha is None else alpha * (g - V[s])
            V[s] += step                      # V(s) ← V(s) + α (G_t − V(s))
    return V, N, skipped
```

Gọi `mc_prediction` trên hai lượt của Ví dụ 05.6, với phần thưởng và $\gamma$ là `Fraction` của mô-đun `fractions`, trả $V=(\tfrac58;-\tfrac{21}4)$ và $N=(2;2)$, như bảng tay. Hàm trả thêm số lượt bị bỏ.

::: remark Nhận xét 05.10 (Trạng thái kết thúc và lượt bị cắt trong Monte Carlo)
- **Trạng thái kết thúc.** $V$ giữ giá trị $0$ ở trạng thái kết thúc; vòng duyệt xuôi dừng ở $t=T-1$.
- **Lượt bị cắt.** Một lượt dừng ở bước $L$ khi $S_L$ chưa kết thúc không cho $G_t$ nào: tổng $\sum_{k>t}\gamma^{k-t-1}R_k$ thiếu mọi phần thưởng sau $L$. Thuật toán bỏ cả lượt.
- **Chính sách không kết thúc.** Chính sách $\pi_1$ chọn nhanh ở Mát và chậm ở Nóng không bao giờ đưa xe vào Quá nhiệt, vì chỉ hành động nhanh ở Nóng dẫn tới đó. Mọi lượt dưới $\pi_1$ phải bị cắt, nên Monte Carlo không có mẫu nào, dù Ví dụ 02.9 cho $v_{\pi_1}=(\tfrac72;\tfrac52)$.
:::

<!-- note-topic-id: lec-05-topic-19 -->
### 2.4 Hội tụ, phương sai và chi phí

Ví dụ 05.6 cho sai số $0{,}79$ ở Mát sau hai lượt. Chúng ta cần biết sai số giảm thế nào khi số lượt tăng.

::: definition Định nghĩa 05.11 (Ước lượng không chệch, hội tụ hầu chắc chắn)
Cho một dãy ước lượng ngẫu nhiên $\hat\theta_n$ của một số $\theta$.

- $\hat\theta_n$ **không chệch** (unbiased) nếu $\mathbb E[\hat\theta_n]=\theta$; hiệu $\mathbb E[\hat\theta_n]-\theta$ là **độ chệch** (bias).
- $\hat\theta_n$ **hội tụ hầu chắc chắn** (almost surely) về $\theta$ nếu $\Pr\bigl(\lim_{n\to\infty}\hat\theta_n=\theta\bigr)=1$.
:::

Không tính chất nào kéo theo tính chất kia. Ước lượng $\hat\theta_n=g_1$, chỉ dùng mẫu đầu tiên, không chệch nhưng không hội tụ; ước lượng $\tfrac1n\sum_{i\le n}g_i+\tfrac1n$ chệch ở mọi $n$ hữu hạn nhưng hội tụ.

::: theorem Định lý 05.12 (Hội tụ của Monte Carlo lần ghé đầu tiên)
**Giả thiết.**

- MDP hữu hạn, chính sách $\pi$ cố định trên trạng thái, $\lvert R_{t+1}\rvert\le R_{\max}$, $0\le\gamma<1$.
- Mỗi lượt kết thúc với xác suất $1$; các lượt độc lập, cùng phân phối trạng thái đầu.
- Trạng thái $s$ được ghé trong một lượt với xác suất $\rho_s>0$.

**Kết luận.** Gọi $g_1(s),g_2(s),\dots$ là các mẫu lần ghé đầu tiên tại $s$ và $V_n(s)$ là trung bình $n$ mẫu đầu.

- (a) Các mẫu độc lập, cùng phân phối, có kỳ vọng $v_\pi(s)$ và phương sai hữu hạn $\sigma^2(s)$.
- (b) Với mỗi $n\ge1$, $V_n(s)$ không chệch và $\operatorname{Var}\bigl(V_n(s)\bigr)=\sigma^2(s)/n$.
- (c) Khi số lượt $M\to\infty$, $V(s)$ sau $M$ lượt hội tụ hầu chắc chắn về $v_\pi(s)$.
:::

::: proof Chứng minh Định lý 05.12
**Lộ trình.** Mỗi lượt có ghé $s$ góp đúng một mẫu, nên các mẫu kế thừa tính độc lập của các lượt; Mệnh đề 05.4 cho kỳ vọng; luật mạnh số lớn cho phần hội tụ, áp dụng hai lần: cho số mẫu và cho trung bình mẫu.

**Độc lập và cùng phân phối.** Mẫu $g_i(s)$ là lợi tức sau lần ghé đầu tiên trong lượt thứ $i$ có ghé $s$. Các lượt độc lập và cùng phân phối, và việc một lượt có ghé $s$ hay không chỉ phụ thuộc chính lượt đó. Do đó các mẫu độc lập, mỗi mẫu có phân phối của $G_{t_1}$ khi biết $N_e(s)\ge1$.

**Kỳ vọng và phương sai.** Theo Mệnh đề 05.4 với $k=1$, $\mathbb E[g_i(s)]=v_\pi(s)$. Theo Mệnh đề 02.10(b), $\lvert g_i(s)\rvert\le R_{\max}/(1-\gamma)$, nên $\sigma^2(s)\le R_{\max}^2/(1-\gamma)^2$ hữu hạn. Tính tuyến tính của kỳ vọng cho $\mathbb E[V_n(s)]=v_\pi(s)$; tính độc lập cho

$$
\operatorname{Var}\bigl(V_n(s)\bigr)=\frac1{n^2}\sum_{i=1}^n\operatorname{Var}\bigl(g_i(s)\bigr)=\frac{\sigma^2(s)}n.
$$

**Hội tụ.** Gọi $n_M$ là số lượt có ghé $s$ trong $M$ lượt đầu. Các chỉ báo "lượt $j$ có ghé $s$" độc lập, cùng phân phối, có kỳ vọng $\rho_s$; theo luật mạnh số lớn, $n_M/M\to\rho_s>0$ hầu chắc chắn, nên $n_M\to\infty$. Cũng theo luật mạnh số lớn, $V_n(s)\to v_\pi(s)$ hầu chắc chắn khi $n\to\infty$. Ghép hai biến cố có xác suất $1$, $V_{n_M}(s)\to v_\pi(s)$ hầu chắc chắn. $\square$
:::

Ở xe đua mọi lượt bắt đầu ở Mát, nên mẫu lần ghé đầu tiên tại Mát là $G_0$ và $\sigma^2(\mathrm M)=\operatorname{Var}(G_0\mid S_0=\mathrm M)$. Độ lệch chuẩn của $V_n(s)$ là $\sigma(s)/\sqrt n$: muốn giảm độ lệch chuẩn đi một nửa, cần gấp bốn số lượt.

::: example Ví dụ 05.7 (Số lượt cần cho độ lệch chuẩn $0{,}1$ và độ dài lượt)
**Dữ kiện.** Xe đua dưới $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, $v=(\tfrac{24}{17};-\tfrac{84}{17})$, $P_\pi=\bigl(\begin{smallmatrix}3/4&1/4\\1/4&1/4\end{smallmatrix}\bigr)$.

**Mômen bậc hai.** Lấy kỳ vọng của $G_t^2=R_{t+1}^2+2\gamma R_{t+1}G_{t+1}+\gamma^2G_{t+1}^2$ khi biết $S_t=s$, với $\mathbb E[G_{t+1}\mid S_{t+1}]=v(S_{t+1})$, được hệ cho $m(s)=\mathbb E[G_t^2\mid S_t=s]$, với $\mathbb E[\,\cdot\mid s]$ viết tắt cho $\mathbb E[\,\cdot\mid S_t=s]$:

$$
\begin{aligned}
m&=c+\gamma^2P_\pi m,\\
c(s)&=\mathbb E\bigl[R_{t+1}^2\mid s\bigr]\\
&\quad+2\gamma\,\mathbb E\bigl[R_{t+1}v(S_{t+1})\mid s\bigr],\\
c&=\bigl(\tfrac{49}{34};\tfrac{1687}{34}\bigr).
\end{aligned}
$$

Nhân hai vế với $16$, hệ thành $13m(\mathrm M)-m(\mathrm N)=\tfrac{392}{17}$ và $-m(\mathrm M)+15m(\mathrm N)=\tfrac{13496}{17}$, nên $m=(\tfrac{9688}{1649};\tfrac{87920}{1649})$, $m(\mathrm M)\approx5{,}875$.

**Phương sai.** $\sigma^2(\mathrm M)=m(\mathrm M)-v(\mathrm M)^2=\tfrac{9688}{1649}-\tfrac{576}{289}=\tfrac{108824}{28033}\approx3{,}882$, nên $\sigma(\mathrm M)\approx1{,}970$.

**Số lượt.** Độ lệch chuẩn $\sigma(\mathrm M)/\sqrt n\le0{,}1$ khi $n\ge\sigma^2(\mathrm M)/0{,}01\approx388{,}2$, tức $n\ge389$ lượt.

**Độ dài lượt.** Gọi $\ell(s)$ là số bước trung bình tới Quá nhiệt. Từ Mát, xe sang Nóng với xác suất $\tfrac14$ mỗi bước; từ Nóng, xe vào Quá nhiệt với xác suất $\tfrac12$ và về Mát với xác suất $\tfrac14$:

$$
\begin{aligned}
\ell(\mathrm M)&=1+\tfrac34\ell(\mathrm M)+\tfrac14\ell(\mathrm N),\\
\ell(\mathrm N)&=1+\tfrac14\ell(\mathrm M)+\tfrac14\ell(\mathrm N).
\end{aligned}
$$

Phương trình đầu cho $\ell(\mathrm M)=4+\ell(\mathrm N)$; phương trình sau cho $\tfrac34\ell(\mathrm N)=1+\tfrac14\ell(\mathrm M)$. Thế vào được $\ell(\mathrm N)=4$, $\ell(\mathrm M)=8$.

Tổng cộng, $389$ lượt dài trung bình $8$ bước là khoảng $3\,100$ bước tương tác, và mỗi cập nhật phải chờ tới cuối lượt chứa nó.
:::

![Biểu đồ cột xác suất độ dài lượt T xuất phát từ Mát, T từ 1 đến 20. T bằng 1 có xác suất 0; T bằng 2 và 3 cao nhất, mỗi giá trị một phần tám; các cột giảm dần. Vạch đứng ở trung bình 8; phần đuôi T lớn hơn 20 được tô, xác suất khoảng 0,051.](img/lec-05/episode-length-deck.svg)

Phân phối trên hình lệch phải: hai cột cao nhất ở $T=2$ và $T=3$, nhưng khoảng $5\,\%$ số lượt dài hơn $20$ bước và kéo trung bình lên $8$.

Định lý 05.12 dựa vào tính độc lập của các mẫu, và tính độc lập mất đi khi lấy mọi lần ghé.

::: theorem Định lý 05.13 (Hội tụ của Monte Carlo mọi lần ghé)
**Giả thiết.** Như Định lý 05.12, thêm: số lần ghé $N_e(s)$ trong một lượt có kỳ vọng hữu hạn.

**Kết luận.** Ước lượng mọi lần ghé, tổng mọi mẫu chia số mẫu, hội tụ hầu chắc chắn về $v_\pi(s)$ khi số lượt $M\to\infty$.
:::

Chứng minh viết ước lượng thành tỉ số của hai tổng theo lượt và áp dụng luật mạnh số lớn cho từng tổng; nó ở mục Đọc thêm.

::: remark Nhận xét 05.14 (Hai trục lựa chọn, độ chệch của mọi lần ghé, bước học hằng)
- **Hai trục.** Quy tắc lần ghé và bước học chọn độc lập, cho bốn cấu hình. Định lý 05.12 và 05.13 nói về bước $\alpha_n=1/n$.
- **Mọi lần ghé chệch ở số lượt hữu hạn.** Xét một trạng thái không kết thúc duy nhất, mỗi bước ở lại với xác suất $q$, kết thúc với xác suất $1-q$, phần thưởng $+1$ mỗi bước, $\gamma=1$ (Sutton và Barto 2018, Bài tập 5.5, tr. 105). Một lượt dài $T$ bước cho các lợi tức $T,T-1,\dots,1$; ước lượng lần ghé đầu tiên là $T$, ước lượng mọi lần ghé sau một lượt là $\tfrac{T+1}2$. Với $v=\mathbb E[T]=\tfrac1{1-q}$, ước lượng mọi lần ghé có kỳ vọng $\tfrac12\bigl(\tfrac1{1-q}+1\bigr)$, nhỏ hơn $v$ khi $q>0$.
- **Bước hằng không hội tụ.** Với $\alpha$ hằng và các mẫu độc lập có phương sai $\sigma^2$, quy tắc $V_n=(1-\alpha)V_{n-1}+\alpha g_n$ cho $\operatorname{Var}(V_n)=(1-\alpha)^2\operatorname{Var}(V_{n-1})+\alpha^2\sigma^2$, có giới hạn $\tfrac{\alpha\sigma^2}{2-\alpha}>0$. Kỳ vọng của $V_n$ tiến về $v_\pi(s)$, nhưng $V_n$ dao động quanh nó mãi. Ở Mát với $\alpha=\tfrac12$, phương sai giới hạn là $\tfrac{0{,}5\cdot3{,}882}{1{,}5}\approx1{,}29$.
:::

::: remark Nhận xét 05.15 (Chi phí của Monte Carlo)
- **Thời gian và bộ nhớ.** $O(1)$ phép tính mỗi bước; bộ nhớ $O(\lvert\mathcal S\rvert)$ cho $V$, $N$ và $O(T)$ cho lượt đang giữ, vì `TÍNH-LỢI-TỨC` cần mọi phần thưởng của lượt.
- **Thời điểm cập nhật.** Mọi cập nhật của một lượt xảy ra sau bước $T$; lượt không kết thúc không cho cập nhật nào.
:::

**Trong thực hành.** Một lượt được lưu thành danh sách trạng thái và phần thưởng, như đầu vào của `mc_prediction`, còn $V$ và $N$ là hai mảng theo chỉ số trạng thái. Khi trạng thái là ô gộp của một quan sát liên tục, tính Markov không còn: Mệnh đề 05.4 không áp dụng, và hai quy tắc lần ghé có thể hội tụ về hai bảng khác nhau (Tình huống 05.1).

**Câu hỏi tự kiểm tra.**

1. Theo quy tắc lần ghé đầu tiên, lượt 1 cho mẫu nào tại Mát? Vì sao lợi tức $-3$ và phần thưởng $R_1=2$ của cùng lượt không là mẫu đó?
2. Với quy tắc mọi lần ghé và $\alpha_n=1/n$, tính $V(\mathrm M)$ sau lượt 1, từ $V(\mathrm M)=0$.
3. Với $\sigma^2(\mathrm M)\approx3{,}882$, cần bao nhiêu lượt để độ lệch chuẩn của $V_n(\mathrm M)$ không quá $0{,}2$?
4. Trong chứng minh Mệnh đề 05.4, thay lần ghé thứ $k$ bằng lần ghé cuối cùng của $s$ trong lượt. Bước nào của chứng minh hỏng, và vì sao? Lần ghé Mát cuối cùng của lượt 1 cho lợi tức nào?

::: solution Lời giải câu hỏi tự kiểm tra
1. Mẫu là $G_0=\tfrac74$, lợi tức sau lần ghé đầu tiên $t=0$. Lợi tức $-3=G_2$ đến sau lần ghé thứ hai, không là lần ghé sớm nhất. Phần thưởng $R_1=2$ bỏ mọi phần thưởng sau bước đầu, nên không là mục tiêu Monte Carlo.
2. Mát có hai lần ghé, $t=0$ và $t=2$, với $G_0=\tfrac74$ và $G_2=-3$. Hai cập nhật cho $V(\mathrm M)=0+1\cdot\tfrac74=\tfrac74$, rồi $\tfrac74+\tfrac12\bigl(-3-\tfrac74\bigr)=-\tfrac58$.
3. $n\ge3{,}882/0{,}04\approx97{,}05$, tức $98$ lượt, khoảng một phần tư của $389$.
4. Bước "Tại một thời điểm cố định" hỏng: biến cố "$t$ là lần ghé cuối cùng" đòi $S_{t+1},\dots,S_T$ khác $s$, nên không là hàm của $H_t$, và chỉ báo của nó không đưa ra ngoài $\mathbb E_\pi[\,\cdot\mid H_t]$ được. Ở lượt 1, lần ghé Mát cuối cùng là $t=2$, với $G_2=-3$.
:::

Monte Carlo cho ước lượng không chệch, nhưng mọi cập nhật chờ tới cuối lượt, trung bình $8$ bước từ Mát, và dưới $\pi_1$ không có cập nhật nào.

<!-- note-topic-id: lec-05-topic-07 -->
## 3. Sai phân thời gian TD(0)

Hệ thức $G_t=R_{t+1}+\gamma G_{t+1}$ gợi một cách không phải chờ hết lượt: sau một bước, thay phần $G_{t+1}$ chưa biết bằng giá trị ước lượng $V(S_{t+1})$, rồi cập nhật ngay.

![Hai phần, trên và dưới. Trên, lượt 1: hàng Monte Carlo chờ hết lượt rồi cập nhật ở cuối; hàng TD(0) cập nhật sau mỗi chuyển. Dưới, một lượt dưới pi 1 không kết thúc: hàng Monte Carlo không có lợi tức nào, hàng TD(0) vẫn cập nhật sau mỗi chuyển.](img/lec-05/update-times-deck.svg)

Ở phần trên của hình, Monte Carlo chỉ đổi bảng sau bước thứ tư, còn TD(0) đổi bảng sau mỗi chuyển. Ở phần dưới, lượt dưới $\pi_1$ không kết thúc, nên Monte Carlo không cập nhật lần nào, còn TD(0) vẫn cập nhật.

### 3.1 Mục tiêu một bước và bootstrap

::: example Ví dụ 05.8 (Một bước TD(0) trên chuyển đầu của lượt 1)
**Dữ kiện.** Chuyển đầu của lượt 1: $S_0=\mathrm M$, $R_1=2$, $S_1=\mathrm N$; bảng $V=(0;0)$; $\alpha=\tfrac12$; $\gamma=\tfrac12$.

**Mục tiêu.** $Y_0=R_1+\gamma V(S_1)=2+\tfrac12\cdot0=2$.

**Sai lệch.** $\delta_0=Y_0-V(\mathrm M)=2-0=2$.

**Giá trị mới.** $V(\mathrm M)\leftarrow0+\tfrac12\cdot2=1$.

Bảng đổi sau một bước, khi lượt chưa kết thúc. Bước học $\tfrac12$ chỉ kéo $V(\mathrm M)$ đi nửa đường tới mục tiêu.
:::

![Hai sơ đồ cạnh nhau. Trái, cập nhật kỳ vọng của Bài 04: từ Mát tỏa ra mọi nhánh hành động và trạng thái kế, mỗi nhánh ghi xác suất. Phải, cập nhật mẫu TD: chỉ một nhánh quan sát được, Mát sang Nóng với phần thưởng 2, đọc V của Nóng bằng 0; mục tiêu Y bằng 2, V của Mát mới bằng 1.](img/lec-05/td-backup-deck.svg)

Sơ đồ trái là phép cập nhật của ĐÁNH-GIÁ-TẠI-CHỖ (Thuật toán 04.10) và cần mọi xác suất của Ví dụ 03.1; sơ đồ phải chỉ cần một chuyển đã xảy ra. Cả hai đọc giá trị ước lượng của trạng thái kế tiếp, tức dùng một ước lượng để sửa một ước lượng khác.

::: definition Định nghĩa 05.16 (Mục tiêu TD, sai số TD, TD(0), mục tiêu bootstrap)
Cho một mẫu chuyển $(S_t,R_{t+1},S_{t+1})$ và bảng hiện tại $V$, với $V(s)=0$ ở mọi trạng thái kết thúc.

- **Mục tiêu TD** (TD target) là $Y_t=R_{t+1}+\gamma V(S_{t+1})$.
- **Sai số TD** (TD error) là
$$
\delta_t=\underbrace{R_{t+1}}_{\text{(1)}}+\underbrace{\gamma V(S_{t+1})}_{\text{(2)}}-\underbrace{V(S_t)}_{\text{(3)}}.
$$
- **Cập nhật TD(0)** là quy tắc (2.1) với mục tiêu $Y_t$: $V(S_t)\leftarrow V(S_t)+\alpha\,\delta_t$.
- Một mục tiêu cập nhật là **mục tiêu bootstrap** (bootstrap target) nếu nó đọc ô $V(s')$ của bảng đang học tại một trạng thái không kết thúc $s'$.
:::

Trong sai số TD, số hạng (1) là phần thưởng một bước đã quan sát, (2) là giá trị ước lượng chiết khấu của trạng thái kế tiếp, đứng chỗ $\gamma G_{t+1}$ chưa biết, và (3) là ước lượng hiện tại ở trạng thái được cập nhật.

Khi $\gamma>0$, mục tiêu TD là mục tiêu bootstrap ở mọi chuyển tới trạng thái không kết thúc; mục tiêu Monte Carlo $G_t$ không đọc $V$ nên không bootstrap. Trực quan, sai số TD so phần thưởng vừa nhận cộng giá trị chiết khấu của nơi vừa tới với dự báo $V(S_t)$; khi $V=v_\pi$, hai đại lượng có cùng kỳ vọng theo phương trình Bellman kỳ vọng.

::: example Ví dụ 05.9 (Mục tiêu bootstrap trên lượt 1, và một mục tiêu TD không bootstrap)
**Dữ kiện.** Lượt 1: $\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{1}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{-10}\mathrm Q$; $\gamma=\tfrac12$; TD(0) với $\alpha=\tfrac12$ từ $V=(0;0)$, nên sau chuyển đầu $V(\mathrm M)=1$.

**Mục tiêu bootstrap.** Ở $t=1$, chuyển Nóng sang Mát đọc $V(\mathrm M)=1$ vừa học: $Y_1=1+\tfrac12\cdot1=\tfrac32$.

**Không là mục tiêu bootstrap.** Ở $t=3$, Nóng sang Quá nhiệt. Quá nhiệt là trạng thái kết thúc, giá trị cố định bằng $0$, nên mục tiêu $Y_3=-10+\tfrac12\cdot0=-10$ không đọc ô nào tại trạng thái không kết thúc và trùng $G_3=-10$.

**Trường hợp riêng $\gamma=0$.** Mục tiêu TD và mục tiêu Monte Carlo đều bằng $R_{t+1}$, nên không mục tiêu nào bootstrap.
:::

![Hai khung trên lượt 1. Trái, ở t bằng 1: Nóng sang Mát, phần thưởng 1; mục tiêu đọc V của Mát bằng 1 vừa học ở t bằng 0, nên Y bằng ba phần hai. Phải, ở t bằng 3: Nóng sang Quá nhiệt, phần thưởng âm 10; Quá nhiệt là trạng thái kết thúc với V cố định bằng 0, mục tiêu không đọc ước lượng nào, nên Y bằng âm 10, bằng G3.](img/lec-05/bootstrap-pair-deck.svg)

Hai khung của hình dùng cùng công thức $Y_t=R_{t+1}+\tfrac12V(S_{t+1})$ và chỉ khác ở trạng thái kế: thuộc tính khung phải vi phạm là "trạng thái kế không kết thúc".
Hai mục tiêu được nối bằng một đẳng thức: sai lệch Monte Carlo là tổng chiết khấu của các sai số TD dọc phần lượt còn lại.

::: proposition Mệnh đề 05.17 (Sai số Monte Carlo là tổng chiết khấu của các sai số TD)
**Giả thiết.** Một lượt kết thúc ở $T$; bảng $V$ giữ cố định trong lượt, $V(S_T)=0$; $\delta_k=R_{k+1}+\gamma V(S_{k+1})-V(S_k)$.

**Kết luận.** Với mọi $t<T$,

$$
G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k.
$$
:::

::: proof Chứng minh Mệnh đề 05.17
Theo Mệnh đề 02.10(a), $G_t-V(S_t)=R_{t+1}+\gamma G_{t+1}-V(S_t)=\delta_t+\gamma\bigl[G_{t+1}-V(S_{t+1})\bigr]$. Áp dụng lặp lại tới $t=T-1$ và dùng $G_T-V(S_T)=0-0=0$ được tổng cần chứng minh. $\square$
:::

Thế số trên lượt 1 với bảng cố định $V=(1;-5)$: $\delta_0=2-\tfrac52-1=-\tfrac32$, $\delta_1=1+\tfrac12+5=\tfrac{13}2$, $\delta_2=-\tfrac32$, $\delta_3=-10+5=-5$. Tổng chiết khấu là $-\tfrac32+\tfrac{13}4-\tfrac38-\tfrac58=\tfrac34$, bằng $G_0-V(\mathrm M)=\tfrac74-1$. Sai lệch $\tfrac34$ này dùng cả phần lượt còn lại, nên không là sai số TD: sai số TD ở $t=0$ là $\delta_0=-\tfrac32$, chỉ dùng một bước. Khi bảng đổi trong lượt, như ở TD(0), đẳng thức chỉ còn gần đúng (Sutton và Barto 2018, Bài tập 6.1, tr. 121).

<!-- note-topic-id: lec-05-topic-08 -->
### 3.2 Thuật toán TD(0), chạy tay và cài đặt

So với Thuật toán 05.9, thuật toán sau bỏ `TÍNH-LỢI-TỨC` và không giữ lượt: nó gọi `CẬP-NHẬT-TD` ngay sau mỗi chuyển.

::: algorithm Thuật toán 05.18 (Dự đoán TD(0))
**Đầu vào.** Chính sách $\pi$ cần đánh giá, chạy được trên môi trường; $0\le\gamma<1$; số lượt $M$; bước học $\alpha$ hằng, hoặc không cho để dùng $\alpha_n=1/n$; số bước tối đa $L$ mỗi lượt.

**Đầu ra.** Bảng ước lượng $V$ và bảng đếm $N$, như Thuật toán 05.9.

`TD(0)`$(\pi,\gamma,M,L)$, với $\alpha$ là tham số tùy chọn ở Đầu vào
1. $V(s)\leftarrow0$, $N(s)\leftarrow0$ với mọi $s\in\mathcal S$.
2. Lặp $M$ lần:
   1. **Bắt đầu lượt:** quan sát $S_0$; $t\leftarrow0$.
   2. **Tương tác:** chọn $A_t\sim\pi(\cdot\mid S_t)$, quan sát $R_{t+1}$, $S_{t+1}$.
   3. **Cập nhật:** `CẬP-NHẬT-TD`$(S_t,R_{t+1},S_{t+1})$.
   4. **Kiểm dừng lượt:** nếu $S_{t+1}$ kết thúc hoặc $t+1=L$, sang lượt mới; ngược lại $t\leftarrow t+1$, quay lại dòng 2.2.
3. Trả $(V,N)$.

`CẬP-NHẬT-TD`$(s,r,s')$
1. **Mục tiêu:** $Y\leftarrow r+\gamma V(s')$, với $V(s')=0$ khi $s'$ kết thúc.
2. **Sai số:** $\delta\leftarrow Y-V(s)$.
3. **Ghi:** $N(s)\leftarrow N(s)+1$; $V(s)\leftarrow V(s)+\alpha\,\delta$, với $\alpha=1/N(s)$ khi không cho bước hằng.

**Chi phí mỗi chuyển.** $O(1)$ phép tính; bộ nhớ $O(\lvert\mathcal S\rvert)$ cho $V$ và $N$, không giữ lượt.
:::

::: example Ví dụ 05.10 (Chạy tay TD(0) trên hai lượt)
**Dữ kiện.** Lượt 1: $\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{1}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{-10}\mathrm Q$; lượt 2: $\mathrm M\xrightarrow{1}\mathrm M\xrightarrow{2}\mathrm N\xrightarrow{-10}\mathrm Q$; $V=(0;0)$; $\alpha=\tfrac12$; $\gamma=\tfrac12$.

Mỗi hàng là một lời gọi `CẬP-NHẬT-TD`.

| Lượt, $t$ | Chuyển | $R_{t+1}$ | $Y_t=R_{t+1}+\tfrac12V(S_{t+1})$ | $\delta_t=Y_t-V(S_t)$ | Giá trị mới |
|---|---|---:|---|---|---|
| 1, $0$ | $\mathrm M\to\mathrm N$ | $2$ | $2+\tfrac12\cdot0=2$ | $2-0=2$ | $V(\mathrm M)=0+\tfrac12\cdot2=1$ |
| 1, $1$ | $\mathrm N\to\mathrm M$ | $1$ | $1+\tfrac12\cdot1=\tfrac32$ | $\tfrac32-0=\tfrac32$ | $V(\mathrm N)=0+\tfrac12\cdot\tfrac32=\tfrac34$ |
| 1, $2$ | $\mathrm M\to\mathrm N$ | $2$ | $2+\tfrac12\cdot\tfrac34=\tfrac{19}8$ | $\tfrac{19}8-1=\tfrac{11}8$ | $V(\mathrm M)=1+\tfrac12\cdot\tfrac{11}8=\tfrac{27}{16}$ |
| 1, $3$ | $\mathrm N\to\mathrm Q$ | $-10$ | $-10+\tfrac12\cdot0=-10$ | $-10-\tfrac34=-\tfrac{43}4$ | $V(\mathrm N)=\tfrac34+\tfrac12\cdot(-\tfrac{43}4)=-\tfrac{37}8$ |
| 2, $0$ | $\mathrm M\to\mathrm M$ | $1$ | $1+\tfrac12\cdot\tfrac{27}{16}=\tfrac{59}{32}$ | $\tfrac{59}{32}-\tfrac{27}{16}=\tfrac5{32}$ | $V(\mathrm M)=\tfrac{27}{16}+\tfrac12\cdot\tfrac5{32}=\tfrac{113}{64}$ |
| 2, $1$ | $\mathrm M\to\mathrm N$ | $2$ | $2+\tfrac12\cdot(-\tfrac{37}8)=-\tfrac5{16}$ | $-\tfrac5{16}-\tfrac{113}{64}=-\tfrac{133}{64}$ | $V(\mathrm M)=\tfrac{113}{64}+\tfrac12\cdot(-\tfrac{133}{64})=\tfrac{93}{128}$ |
| 2, $2$ | $\mathrm N\to\mathrm Q$ | $-10$ | $-10+\tfrac12\cdot0=-10$ | $-10+\tfrac{37}8=-\tfrac{43}8$ | $V(\mathrm N)=-\tfrac{37}8+\tfrac12\cdot(-\tfrac{43}8)=-\tfrac{117}{16}$ |

**Kết quả.** Sau lượt 1, $V=(\tfrac{27}{16};-\tfrac{37}8)$; sau lượt 2, $V=(\tfrac{93}{128};-\tfrac{117}{16})\approx(0{,}727;-7{,}313)$, cách $v_{\pi_{\mathrm{deu}}}$ là $0{,}69$ ở Mát và $2{,}37$ ở Nóng.

Ở lượt 1, $t=2$, mục tiêu đọc $V(\mathrm N)=\tfrac34$ vừa ghi ở $t=1$, nên thông tin đi ngược từ Nóng về Mát trong cùng lượt. Phần thưởng $-10$ tới $V(\mathrm M)$ ở lượt 2, $t=1$, qua mục tiêu đọc $V(\mathrm N)$. Sau hai lượt, Monte Carlo cho $(\tfrac58;-\tfrac{21}4)$ với sai số $0{,}79$ và $0{,}31$: trên hai lượt này, bảng TD(0) gần hơn ở Mát và xa hơn ở Nóng.
:::

Thuật toán 05.18 ứng với hai hàm cùng tên trong notebook. `td0_update` là `CẬP-NHẬT-TD`, trả mục tiêu, sai số và giá trị mới; `td0_prediction` chạy nó trên một danh sách lượt đã ghi.

```python fold
def td0_update(V, s, r, s_next, terminal, alpha, gamma):
    # CẬP-NHẬT-TD(s, r, s′): một cập nhật TD(0); trả Y_t, δ_t và giá trị mới tại s
    v_next = 0 if terminal else V[s_next]   # V của trạng thái kết thúc cố định bằng 0
    Y = r + gamma * v_next                   # mục tiêu TD: Y_t = R_{t+1} + γ V(S_{t+1})
    delta = Y - V[s]                         # sai số TD: δ_t = Y_t − V(S_t), đọc bảng trước khi ghi
    return Y, delta, V[s] + alpha * delta    # V(S_t) ← V(S_t) + α δ_t
```

```python fold
def td0_prediction(episodes, states, gamma, alpha=None):
    # TD(0): cập nhật sau mỗi chuyển, không chờ hết lượt
    # alpha=None: bước học α = 1/N(s); alpha là số: bước học hằng
    V = {s: 0 for s in states}               # V(s) = 0, N(s) = 0
    N = {s: 0 for s in states}
    for ep in episodes:                       # bảng giữ nguyên sang lượt mới
        S, R = ep["states"], ep["rewards"]
        T = len(R)
        for t in range(T):                    # theo thứ tự thời gian
            end = ep["terminated"] and t == T - 1   # 0 chỉ khi S_{t+1} kết thúc thật;
            N[S[t]] += 1                            # lượt bị cắt vẫn bootstrap ở điểm cắt
            a = 1 / N[S[t]] if alpha is None else alpha
            _, _, V[S[t]] = td0_update(V, S[t], R[t], S[t + 1], end, a, gamma)
    return V, N
```

Với phần thưởng và $\gamma$ là `Fraction`, `td0_prediction` trên lượt 1 với `alpha=Fraction(1, 2)` trả $(\tfrac{27}{16};-\tfrac{37}8)$, và trên lượt 1 rồi lượt 2 trả $(\tfrac{93}{128};-\tfrac{117}{16})$, như Ví dụ 05.10.

<!-- note-topic-id: lec-05-topic-22 -->
::: remark Nhận xét 05.19 (Trạng thái kết thúc, tự chuyển và lượt bị cắt trong TD(0))
- **Chuyển vào trạng thái kết thúc.** Mục tiêu dùng $V(S_{t+1})=0$, như ở $t=3$ của Ví dụ 05.10.
- **Tự chuyển.** Khi $S_{t+1}=S_t=s$, mục tiêu đọc $V(s)$ trước khi ghi, và quy tắc thành $V(s)\leftarrow V(s)+\alpha\,[R_{t+1}-(1-\gamma)V(s)]$, như hàng lượt 2, $t=0$ của Ví dụ 05.10. Trên một chuỗi tự chuyển, mỗi bước thu hẹp khoảng cách tới điểm bất động $R_{t+1}/(1-\gamma)$ theo hệ số $1-\alpha(1-\gamma)$.
- **Lượt bị cắt.** Ở điểm cắt $L$, $S_L$ không kết thúc, nên mục tiêu vẫn đọc $V(S_L)$, không đặt bằng $0$. Dưới $\pi_1$, TD(0) cập nhật ở mọi chuyển dù không lượt nào kết thúc: trong một lần mô phỏng, $50$ lượt bị cắt ở bước $200$ và $\alpha=0{,}05$ cho bảng cách $(\tfrac72;\tfrac52)$ không quá $0{,}3$.
:::

<!-- note-topic-id: lec-05-topic-10 -->
### 3.3 Độ chệch và phương sai của mục tiêu TD

Mục tiêu Monte Carlo có kỳ vọng $v_\pi(s)$ theo Mệnh đề 05.4. Mục tiêu TD đọc $V$, nên kỳ vọng của nó phụ thuộc bảng.

::: proposition Mệnh đề 05.20 (Kỳ vọng và độ chệch của mục tiêu TD)
**Giả thiết.** Như Mệnh đề 05.4; bảng $V$ không đổi và triệt tiêu ở các trạng thái kết thúc; $Y_t=R_{t+1}+\gamma V(S_{t+1})$.

**Kết luận.** Với mọi $s\in\mathcal S$:

- (a) $\mathbb E_\pi[Y_t\mid S_t=s]=(T_\pi V)(s)$;
- (b) độ chệch của $Y_t$ so với $v_\pi(s)$ là $\gamma\sum_{s'}P_\pi(s'\mid s)\,[V(s')-v_\pi(s')]$, có trị tuyệt đối không quá $\gamma\lVert V-v_\pi\rVert_\infty$;
- (c) $\mathbb E_\pi[\delta_t\mid S_t=s]=(T_\pi V)(s)-V(s)$;
- (d) khi $V=v_\pi$, mục tiêu TD không chệch.
:::

::: proof Chứng minh Mệnh đề 05.20
**Lộ trình.** Lấy kỳ vọng một bước theo $\pi$ và $p$, rồi so với phương trình Bellman kỳ vọng.

**Kỳ vọng.** $V$ cố định nên $\gamma V(S_{t+1})$ chỉ phụ thuộc $S_{t+1}$. Lấy kỳ vọng theo $A_t\sim\pi(\cdot\mid s)$ và $(S_{t+1},R_{t+1})\sim p(\cdot,\cdot\mid s,A_t)$:

$$
\mathbb E_\pi[Y_t\mid S_t=s]=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\,[r+\gamma V(s')]=(T_\pi V)(s).
$$

**Độ chệch.** Theo Định lý 03.5, $v_\pi(s)=(T_\pi v_\pi)(s)$. Trừ hai vế, phần thưởng triệt tiêu: $(T_\pi V)(s)-(T_\pi v_\pi)(s)=\gamma\sum_{s'}P_\pi(s'\mid s)[V(s')-v_\pi(s')]$, với $V(s')-v_\pi(s')=0$ ở trạng thái kết thúc. Các trọng số $P_\pi(s'\mid s)$ không âm, tổng không quá $1$, nên trị tuyệt đối không quá $\gamma\lVert V-v_\pi\rVert_\infty$.

**Sai số TD và trường hợp $V=v_\pi$.** $\delta_t=Y_t-V(s)$ với $V(s)$ cố định, nên (c) suy từ (a). Khi $V=v_\pi$, tổng ở (b) bằng $0$, nên có (d). $\square$
:::

Theo (c), với bảng cố định, kỳ vọng của một cập nhật TD(0) tại $s$ là $\alpha\,[(T_\pi V)(s)-V(s)]$: TD(0) là phiên bản lấy mẫu của ĐÁNH-GIÁ-TẠI-CHỖ, mỗi lần dùng một chuyển thay cho kỳ vọng theo $p$ ở Định nghĩa 04.1. Độ chệch ở (b) là của từng mục tiêu, khi $V$ còn khác $v_\pi$.

::: example Ví dụ 05.11 (Độ chệch của mục tiêu TD với bảng $V=0$)
**Dữ kiện.** Xe đua dưới $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$; $r_\pi=(\tfrac32;-\tfrac92)$; $P_\pi(\cdot\mid\mathrm M)$: Mát $\tfrac34$, Nóng $\tfrac14$; $P_\pi(\cdot\mid\mathrm N)$: Mát $\tfrac14$, Nóng $\tfrac14$; $V=(0;0)$; $v_\pi=(\tfrac{24}{17};-\tfrac{84}{17})$.

**Kỳ vọng.** $(T_\pi0)(s)=r_\pi(s)$, nên $\mathbb E[Y\mid\mathrm M]=\tfrac32$, $\mathbb E[Y\mid\mathrm N]=-\tfrac92$.

**Độ chệch tại Mát.** $\tfrac32-\tfrac{24}{17}=\tfrac3{34}$; theo Mệnh đề 05.20(b): $\tfrac12\bigl[\tfrac34(0-\tfrac{24}{17})+\tfrac14(0+\tfrac{84}{17})\bigr]=\tfrac12\cdot\tfrac3{17}=\tfrac3{34}$.

**Độ chệch tại Nóng.** $-\tfrac92+\tfrac{84}{17}=\tfrac{15}{34}$; theo Mệnh đề 05.20(b): $\tfrac12\bigl[\tfrac14(-\tfrac{24}{17})+\tfrac14\cdot\tfrac{84}{17}\bigr]=\tfrac{15}{34}$.

Hai số hạng của tổng ở Mát có dấu ngược nhau, $-\tfrac{18}{17}$ và $\tfrac{21}{17}$, nên độ chệch nhỏ hơn nhiều so với $\lVert V-v_\pi\rVert_\infty=\tfrac{84}{17}$; chặn $\gamma\lVert V-v_\pi\rVert_\infty=\tfrac{42}{17}$ chỉ là chặn trên.
:::

Đổi lại độ chệch, mục tiêu TD chỉ chứa độ ngẫu nhiên của một bước. Định lý sau dùng **mục tiêu một bước lý tưởng** $Y^*_t=R_{t+1}+\gamma v_\pi(S_{t+1})$, mục tiêu TD khi bảng đã đúng.

<!-- note-topic-id: lec-05-topic-13 -->
::: theorem Định lý 05.21 (Phương sai của mục tiêu một bước lý tưởng)
**Giả thiết.** Như Mệnh đề 05.20; $s\in\mathcal S$.

**Kết luận.**

$$
\operatorname{Var}_\pi(Y^*_t\mid S_t=s)=\operatorname{Var}_\pi(G_t\mid S_t=s)-\gamma^2\,\mathbb E_\pi\bigl[\operatorname{Var}_\pi(G_{t+1}\mid S_{t+1})\bigm|S_t=s\bigr]\le\operatorname{Var}_\pi(G_t\mid S_t=s).
$$
:::

::: proof Chứng minh Định lý 05.21
**Lộ trình.** $Y^*_t$ là kỳ vọng có điều kiện của $G_t$ khi biết bước đầu; luật phương sai toàn phần tách phương sai của $G_t$ thành phần của bước đầu và phần của tương lai.

**Kỳ vọng có điều kiện theo bước đầu.** Đặt $Z=(A_t,R_{t+1},S_{t+1})$. Theo Mệnh đề 02.10(a), $G_t=R_{t+1}+\gamma G_{t+1}$, và theo Bổ đề 03.2(b) tại bước $t+1$, $\mathbb E_\pi[G_{t+1}\mid S_t=s,Z]=v_\pi(S_{t+1})$. Do đó $\mathbb E_\pi[G_t\mid S_t=s,Z]=Y^*_t$.

**Luật phương sai toàn phần.** Với điều kiện $S_t=s$ và biến $Z$, $\operatorname{Var}(G_t\mid s)=\operatorname{Var}(Y^*_t\mid s)+\mathbb E\bigl[\operatorname{Var}(G_t\mid s,Z)\bigm|s\bigr]$. Khi biết $Z$, $R_{t+1}$ là hằng, nên $\operatorname{Var}(G_t\mid s,Z)=\gamma^2\operatorname{Var}(G_{t+1}\mid S_{t+1})$ theo tính Markov. Số hạng này không âm, nên được bất đẳng thức. $\square$
:::

::: example Ví dụ 05.12 (Phương sai của lợi tức và của mục tiêu một bước lý tưởng)
**Dữ kiện.** Xe đua dưới $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, $v_\pi=(\tfrac{24}{17};-\tfrac{84}{17})$; từ Ví dụ 05.7, $\operatorname{Var}(G\mid\mathrm M)\approx3{,}882$ và $\operatorname{Var}(G\mid\mathrm N)=m(\mathrm N)-v(\mathrm N)^2=\tfrac{87920}{1649}-\tfrac{7056}{289}=\tfrac{810208}{28033}\approx28{,}902$.

**Mục tiêu lý tưởng tại Mát.** $Y^*$ bằng $1+\tfrac12\cdot\tfrac{24}{17}=\tfrac{29}{17}$ với xác suất $\tfrac12$ (chậm), $\tfrac{46}{17}$ với xác suất $\tfrac14$ (nhanh, ở lại Mát), $2-\tfrac{42}{17}=-\tfrac8{17}$ với xác suất $\tfrac14$ (nhanh, sang Nóng). Kỳ vọng là $\tfrac{24}{17}$, phương sai $\tfrac{779}{578}\approx1{,}348$.

**Mục tiêu lý tưởng tại Nóng.** $Y^*$ bằng $\tfrac{29}{17}$ với xác suất $\tfrac14$, $1-\tfrac{42}{17}=-\tfrac{25}{17}$ với xác suất $\tfrac14$, $-10$ với xác suất $\tfrac12$. Phương sai là $\tfrac{913}{34}\approx26{,}853$.

| Trạng thái | $\operatorname{Var}(Y^*\mid s)$ | $\operatorname{Var}(G\mid s)$ | Hiệu |
|---|---:|---:|---:|
| Mát | $1{,}348$ | $3{,}882$ | $2{,}534$ |
| Nóng | $26{,}853$ | $28{,}902$ | $2{,}049$ |

**Kiểm định lý.** Tại Mát, $\gamma^2\mathbb E[\operatorname{Var}(G\mid S_{t+1})]=\tfrac14\bigl(\tfrac34\cdot3{,}882+\tfrac14\cdot28{,}902\bigr)\approx2{,}534$, đúng cột hiệu.

Ở Mát, mục tiêu lý tưởng giảm phương sai gần ba lần. Ở Nóng, phần lớn phương sai đến từ bước đầu: phần thưởng $-10$ hay $1$ với xác suất bằng nhau, và mục tiêu một bước giữ nguyên phần đó.
:::

![Hai cặp thanh ngang trên cùng thang từ 0 đến 30. Mát: mục tiêu một bước lý tưởng Y sao 1,35, lợi tức G 3,88. Nóng: Y sao 26,85, lợi tức 28,90.](img/lec-05/variance-bars-deck.svg)

Khoảng chênh giữa hai thanh của mỗi cặp trên hình là $\gamma^2\mathbb E[\operatorname{Var}(G_{t+1}\mid S_{t+1})]$, phương sai của phần tương lai mà mục tiêu một bước bỏ đi. Hai khoảng chênh gần bằng nhau, nhưng so với độ dài thanh, khoảng chênh lớn ở Mát và nhỏ ở Nóng.

::: remark Nhận xét 05.22 (Mục tiêu TD thật và phương sai)
Định lý 05.21 nói về $Y^*_t$, dùng $v_\pi$. Mục tiêu TD thật dùng bảng $V$ đang học, nên phương sai của nó không có thứ tự chung với phương sai của $G_t$. Ở Mát, $V=(0;0)$ cho $\operatorname{Var}(Y\mid\mathrm M)=\operatorname{Var}(R_{t+1}\mid\mathrm M)=\tfrac52-\tfrac94=\tfrac14$, nhỏ hơn $3{,}882$; $V=(0;-20)$ cho các giá trị $1$, $2$, $-8$ với xác suất $\tfrac12,\tfrac14,\tfrac14$ và phương sai $16{,}5$, lớn hơn $3{,}882$.
:::

<!-- note-topic-id: lec-05-topic-11 -->
### 3.4 Hội tụ và chi phí

Mục tiêu TD chệch khi $V\ne v_\pi$, và độ chệch đó thay đổi theo chính bảng đang học; TD(0) dạng bảng vẫn hội tụ về $v_\pi$ dưới các giả thiết sau.

::: theorem Định lý 05.23 (Hội tụ của TD(0) dạng bảng; Dayan 1992; Jaakkola, Jordan và Singh 1994; Tsitsiklis 1994)
**Giả thiết.**

- $\mathcal S$ hữu hạn; dữ liệu theo chính sách $\pi$ (Định nghĩa 05.1); $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma<1$.
- Mọi $s\in\mathcal S$ được cập nhật vô hạn lần với xác suất $1$.
- Bước học ở lần cập nhật thứ $n$ của $s$ thỏa điều kiện Robbins–Monro:
$$
\sum_{n\ge1}\alpha_n(s)=\infty,\qquad\sum_{n\ge1}\alpha_n(s)^2<\infty.
$$

**Kết luận.** Bảng $V$ của Thuật toán 05.18 hội tụ hầu chắc chắn về $v_\pi$.
:::

Chứng minh nằm ngoài phạm vi học phần. **Ý tưởng chứng minh.** Theo Mệnh đề 05.20(c), mỗi cập nhật bằng $\alpha\,[(T_\pi V)(s)-V(s)]$ cộng một nhiễu có kỳ vọng $0$ và phương sai bị chặn. Phần trung bình là một bước ngắn về phía $(T_\pi V)(s)$, như phép lặp tại chỗ với toán tử co $T_\pi$ của Định lý 04.27. Điều kiện $\sum\alpha_n=\infty$ cho các bước đủ dài để đi tới $v_\pi$ từ mọi bảng đầu; điều kiện $\sum\alpha_n^2<\infty$ làm tổng phương sai của nhiễu hữu hạn, nên nhiễu bị trung bình hóa.

Lịch $\alpha_n=1/n$ thỏa cả hai điều kiện, vì $\sum1/n=\infty$ và $\sum1/n^2=\tfrac{\pi^2}6$. Lịch $\alpha_n=1/\sqrt n$ không thỏa điều kiện thứ hai, vì $\sum(1/\sqrt n)^2=\sum1/n=\infty$; bước hằng $\alpha$ cũng vậy. Lịch $\alpha_n=1/n^2$ không thỏa điều kiện thứ nhất: tổng các bước hữu hạn, nên bảng có thể dừng trước khi tới $v_\pi$.

::: remark Nhận xét 05.24 (Vai trò của giả thiết và chi phí)
- **Tính Markov và bảng.** Chứng minh dùng $T_\pi$ của một MDP trên $\mathcal S$. Trên ô gộp không Markov, giới hạn của TD(0) nếu có không nhất thiết là trung bình lợi tức tại ô.
- **Cập nhật vô hạn lần.** Một trạng thái chỉ được cập nhật hữu hạn lần giữ một giá trị cố định khác $v_\pi$ nói chung, và giá trị đó đi vào mục tiêu của các trạng thái đứng trước nó.
- **Bước hằng.** Khi số gia được cộng dồn tới cuối lượt rồi mới ghi và $\alpha$ đủ nhỏ, kỳ vọng của bảng hội tụ về $v_\pi$. Với cập nhật trực tuyến của Thuật toán 05.18, trạng thái được cập nhật và bảng đang học tương quan với nhau trong cùng lượt, nên kỳ vọng dừng ở một bảng lệch khỏi $v_\pi$, mức lệch giảm khi $\alpha$ giảm. Ở cả hai cách, bảng dao động với phương sai tỉ lệ $\alpha$ (Sutton và Barto 2018, §6.2, tr. 124; Szepesvári 2010, §3.1.1, tr. 20).
:::

Bảng sau so sánh hai phương pháp.

| Tiêu chí | Monte Carlo lần ghé đầu tiên | TD(0) |
|---|---|---|
| Mục tiêu tại $S_t$ | $G_t$, không bootstrap | $R_{t+1}+\gamma V(S_{t+1})$, bootstrap |
| Độ chệch của mục tiêu | $0$ (Mệnh đề 05.4) | $\gamma\sum_{s'}P_\pi(s'\mid s)[V(s')-v_\pi(s')]$ (Mệnh đề 05.20) |
| Phương sai của mục tiêu | $\operatorname{Var}(G_t\mid s)$, của cả phần lượt còn lại | của một bước; không lớn hơn $\operatorname{Var}(G_t\mid s)$ khi $V=v_\pi$ (Định lý 05.21) |
| Cập nhật lúc nào | sau bước $T$ | sau mỗi chuyển |
| Cần lượt kết thúc | có | không |
| Chi phí | $O(1)$ mỗi bước, bộ nhớ $O(\lvert\mathcal S\rvert)$ và $O(T)$ cho lượt | $O(1)$ mỗi chuyển, bộ nhớ $O(\lvert\mathcal S\rvert)$ |
| Tính Markov | cần cho đẳng thức với $v_\pi$ (Mệnh đề 05.4); thiếu nó, trung bình vẫn hội tụ về kỳ vọng lợi tức tại ô | cần cho Định lý 05.23; thiếu nó, giới hạn có thể khác kỳ vọng lợi tức tại ô |

Không phương pháp nào luôn hội tụ nhanh hơn: có chuỗi Markov trên đó TD(0) nhanh hơn và chuỗi trên đó Monte Carlo nhanh hơn (Szepesvári 2010, §3.1.2, tr. 22–23).

**Trong thực hành.** Cài đặt TD(0) gọi `td0_update` sau mỗi chuyển và không giữ lượt. Khi ô gộp hiếm khi đổi sau một bước mô phỏng, phần lớn chuyển là tự chuyển; với $\alpha_n=1/n$, bước thứ $n$ trên chuỗi tự chuyển thu hẹp khoảng cách tới điểm bất động theo hệ số $1-(1-\gamma)/n$, gần $1$ khi $\gamma=0{,}99$, nên bảng tiến rất chậm dù lịch thỏa Định lý 05.23 (Tình huống 05.1).

**Câu hỏi tự kiểm tra.**

1. Ở chuyển Nóng sang Mát của lượt 1, bảng ngay trước là $V=(1;0)$, $\alpha=\tfrac12$, $\gamma=\tfrac12$. Tính $V(\mathrm N)$ mới. Nếu dùng $G_1=-\tfrac12$ làm mục tiêu thì được bao nhiêu, và đó là phương pháp nào?
2. Với $V=v_\pi$, tính sai số TD $\delta_0$ trên lượt 1. Vì sao nó khác $0$ dù bảng đúng?
3. Lịch $\alpha_n=2/(n+1)$ có thỏa điều kiện Robbins–Monro không?
4. Một lượt dưới $\pi_1$ bị cắt ở bước $L$ với $S_L=\mathrm N$. Mục tiêu TD ở chuyển cuối $S_{L-1}\to S_L$ có là mục tiêu bootstrap không? Chuyển Nóng sang Quá nhiệt của lượt 1 thì sao?

::: solution Lời giải câu hỏi tự kiểm tra
1. $Y=1+\tfrac12\cdot1=\tfrac32$, $\delta=\tfrac32-0$, $V(\mathrm N)=0+\tfrac12\cdot\tfrac32=\tfrac34$. Với mục tiêu $G_1=-\tfrac12$, $V(\mathrm N)=0+\tfrac12\cdot(-\tfrac12)=-\tfrac14$; đó là Monte Carlo với bước hằng $\tfrac12$.
2. $\delta_0=2+\tfrac12\cdot(-\tfrac{84}{17})-\tfrac{24}{17}=2-\tfrac{66}{17}=-\tfrac{32}{17}$. Theo Mệnh đề 05.20(c), $\mathbb E[\delta_t\mid S_t=\mathrm M]=(T_\pi v_\pi)(\mathrm M)-v_\pi(\mathrm M)=0$; một mẫu chuyển riêng lẻ vẫn lệch khỏi kỳ vọng đó.
3. Có. $\sum2/(n+1)=\infty$ như chuỗi điều hòa, và $\sum4/(n+1)^2<\infty$. Lịch bắt đầu với $\alpha_1=1$, nên mẫu đầu tiên xóa giá trị khởi tạo.
4. Có: $S_L$ không kết thúc, nên mục tiêu $R_L+\gamma V(S_L)$ đọc ô $V(\mathrm N)$ của bảng (Nhận xét 05.19). Chuyển Nóng sang Quá nhiệt không: trạng thái kế kết thúc, $V(\mathrm Q)=0$ cố định, và mục tiêu là $-10=G_3$.
:::

TD(0) cập nhật sau mỗi chuyển và chạy được dưới $\pi_1$, nhưng mỗi chuyển chỉ được dùng một lần: sau hai lượt, bảng còn cách $v_\pi$ $2{,}37$ ở Nóng.

<!-- note-topic-id: lec-05-topic-16 -->
## 4. Cập nhật theo lô

Khi dữ liệu chỉ có vài lượt, như hai lượt của Ví dụ 05.1, chúng ta muốn dùng lại mỗi lượt nhiều lần thay vì một lần.

### 4.1 Quét lại một tập lượt cố định

::: example Ví dụ 05.13 (Thứ tự lượt thay đổi bảng TD(0))
**Dữ kiện.** Hai lượt của Ví dụ 05.1; TD(0) với $\alpha=\tfrac12$, $\gamma=\tfrac12$, từ $V=(0;0)$.

**Lượt 1 rồi lượt 2.** Theo Ví dụ 05.10, $V=(\tfrac{93}{128};-\tfrac{117}{16})\approx(0{,}727;-7{,}313)$.

**Lượt 2 rồi lượt 1.** Bảy cập nhật theo cùng quy tắc, theo thứ tự này, cho $V=(\tfrac{91}{128};-\tfrac{381}{64})\approx(0{,}711;-5{,}953)$.

Cùng bảy mẫu chuyển cho hai bảng khác nhau ở Nóng tới $1{,}36$. Mỗi cập nhật đọc bảng đã bị các cập nhật trước sửa, nên thứ tự đi vào kết quả.
:::

Để bỏ sự phụ thuộc thứ tự, chúng ta giữ bảng cố định trong cả một lượt quét qua mọi mẫu, cộng dồn các sai lệch vào một bảng gia số, rồi ghi một lần ở cuối lượt quét. Với mục tiêu TD từ $V=(0;0)$, bốn chuyển rời Mát có mục tiêu $2,2,1,2$, nên gia số tại Mát là $7$; với $\alpha=\tfrac18$, đủ nhỏ để $\alpha n(\mathrm M)=\tfrac12\le1$, $V(\mathrm M)=0+\tfrac18\cdot7=\tfrac78$. Cách quét lại này là cập nhật theo lô.

![Ba hàng. Một: TD(0) với lượt 1 rồi lượt 2 cho 93 phần 128 và âm 117 phần 16. Hai: lượt 2 rồi lượt 1 cho 91 phần 128 và âm 381 phần 64. Ba, theo lô: gia số tại Mát bằng 7, bước một phần tám cho V của Mát bằng bảy phần tám.](img/lec-05/order-two-tables-deck.svg)

Hai hàng đầu của hình dùng cùng bảy mẫu và khác nhau ở thứ tự; hàng ba không có thứ tự, vì mọi mục tiêu trong một lượt quét đọc cùng một bảng.

::: algorithm Thuật toán 05.25 (Cập nhật theo lô, CẬP-NHẬT-THEO-LÔ)
**Đầu vào.** Tập mẫu cố định $\mathcal D$ lấy từ các lượt đã ghi: mỗi mẫu là $(S_t,R_{t+1},S_{t+1})$, kèm $G_t$ khi dùng mục tiêu Monte Carlo; $0\le\gamma<1$; bước học $\alpha>0$; ngưỡng $\eta>0$; ngân sách $K$ lượt quét; loại mục tiêu: TD hoặc Monte Carlo.

**Đầu ra.** Bảng $V$ và số lượt quét $k$.

`CẬP-NHẬT-THEO-LÔ`$(\mathcal D,\gamma,\alpha,\eta,K)$, với loại mục tiêu là tham số tùy chọn ở Đầu vào
1. $V(s)\leftarrow0$ với mọi $s\in\mathcal S^+$; $k\leftarrow0$.
2. **Quét:** $\Delta(s)\leftarrow0$ với mọi $s$; với mỗi mẫu $(s,r,s',g)$ của $\mathcal D$, gọi `CỘNG-GIA-SỐ`$(\Delta,(s,r,s',g))$.
3. **Ghi đồng thời:** $V(s)\leftarrow V(s)+\alpha\Delta(s)$ với mọi $s\in\mathcal S$; $k\leftarrow k+1$.
4. **Kiểm dừng:** nếu $\max_s\alpha\lvert\Delta(s)\rvert\le\eta$ hoặc $k=K$, trả $(V,k)$; ngược lại quay lại dòng 2.

`CỘNG-GIA-SỐ`$(\Delta,(s,r,s',g))$
1. **Mục tiêu:** $Y\leftarrow r+\gamma V(s')$ với mục tiêu TD, $V(s')=0$ khi $s'$ kết thúc; $Y\leftarrow g$ với mục tiêu Monte Carlo.
2. **Cộng dồn:** $\Delta(s)\leftarrow\Delta(s)+[Y-V(s)]$, với $V$ là bảng của đầu lượt quét.

**Chi phí mỗi lượt quét.** $O(\lvert\mathcal D\rvert)$ phép tính; bộ nhớ $O(\lvert\mathcal D\rvert)$ cho tập mẫu và $O(\lvert\mathcal S\rvert)$ cho $V$, $\Delta$.
:::

::: example Ví dụ 05.14 (Hai lượt quét theo lô trên hai lượt)
**Dữ kiện.** Bảy mẫu chuyển của hai lượt: rời Mát có $\mathrm M\xrightarrow{2}\mathrm N$ ba lần và $\mathrm M\xrightarrow{1}\mathrm M$ một lần; rời Nóng có $\mathrm N\xrightarrow{1}\mathrm M$ một lần và $\mathrm N\xrightarrow{-10}\mathrm Q$ hai lần. Mẫu Monte Carlo lần ghé đầu tiên: Mát $\tfrac74$, $-\tfrac12$; Nóng $-\tfrac12$, $-10$. $\alpha=\tfrac18$; $\gamma=\tfrac12$; $V_0=(0;0)$.

**Mục tiêu TD, lượt quét 1.** Mỗi gia số cộng các sai lệch do `CỘNG-GIA-SỐ` trả: $\Delta(\mathrm M)=3\cdot2+1=7$, $\Delta(\mathrm N)=1-20=-19$; $V_1=(\tfrac78;-\tfrac{19}8)$.

**Mục tiêu TD, lượt quét 2.** Từ $V_1$: chuyển $\mathrm M\to\mathrm N$ có $Y=2-\tfrac{19}{16}=\tfrac{13}{16}$, sai lệch $-\tfrac1{16}$; tự chuyển có $Y=1+\tfrac7{16}=\tfrac{23}{16}$, sai lệch $\tfrac9{16}$. Do đó $\Delta(\mathrm M)=-\tfrac3{16}+\tfrac9{16}=\tfrac38$ và $V_2(\mathrm M)=\tfrac78+\tfrac3{64}=\tfrac{59}{64}$. Chuyển $\mathrm N\to\mathrm M$ có sai lệch $\tfrac{23}{16}+\tfrac{19}8=\tfrac{61}{16}$; mỗi chuyển vào Quá nhiệt có sai lệch $-10+\tfrac{19}8=-\tfrac{61}8$. Do đó $\Delta(\mathrm N)=\tfrac{61}{16}-\tfrac{61}4=-\tfrac{183}{16}$ và $V_2(\mathrm N)=-\tfrac{19}8-\tfrac{183}{128}=-\tfrac{487}{128}$.

**Mục tiêu Monte Carlo.** Lượt quét 1: $\Delta=(\tfrac54;-\tfrac{21}2)$, $V_1=(\tfrac5{32};-\tfrac{21}{16})$. Lượt quét 2: $\Delta(\mathrm M)=\tfrac54-2\cdot\tfrac5{32}=\tfrac{15}{16}$, $\Delta(\mathrm N)=-\tfrac{21}2+2\cdot\tfrac{21}{16}=-\tfrac{63}8$, $V_2=(\tfrac{35}{128};-\tfrac{147}{64})$.

Sau hai lượt quét, hai bảng đã tách nhau: TD đưa Mát lên $\tfrac{59}{64}\approx0{,}92$, Monte Carlo mới tới $\tfrac{35}{128}\approx0{,}27$. Lặp tiếp, bảng TD tiến tới $(-\tfrac{10}{13};-\tfrac{84}{13})$ và bảng Monte Carlo tới $(\tfrac58;-\tfrac{21}4)$.
:::

Ba hàm sau ứng với Thuật toán 05.25 và mang tên như trong notebook. `transitions` ghép các lượt thành tập mẫu $(S_t,R_{t+1},S_{t+1},G_t)$, với `None` ở chỗ $S_{t+1}$ kết thúc hoặc mẫu không dùng cho Monte Carlo; `batch_sweep` là một lượt quét; `batch_td` lặp lượt quét tới điều kiện dừng.

```python fold
def transitions(episodes, gamma, first_visit=True):
    # Ghép mọi chuyển của tập lượt cố định D thành mẫu (S_t, R_{t+1}, S_{t+1}, G_t)
    # S_{t+1} = None khi là trạng thái kết thúc thật; G_t = None khi mẫu không dùng cho Monte Carlo
    # (không phải lần ghé đầu tiên, hoặc lượt bị cắt ngắn)
    samples = []
    for ep in episodes:
        S, R, T = ep["states"], ep["rewards"], len(ep["rewards"])
        G = compute_returns(R, gamma) if ep["terminated"] else [None] * T
        visited = set()
        for t in range(T):
            s_next = None if (ep["terminated"] and t == T - 1) else S[t + 1]
            g = None if (first_visit and S[t] in visited) else G[t]
            visited.add(S[t])
            samples.append((S[t], R[t], s_next, g))
    return samples
```

```python fold
def batch_sweep(samples, V, alpha, gamma, mc=False):
    # Một lượt quét của CẬP-NHẬT-THEO-LÔ: mục tiêu đọc từ bảng V_k giữ cố định
    # mc=False: mục tiêu TD R_{t+1} + γ V_k(S_{t+1}); mc=True: mục tiêu Monte Carlo G_t
    Delta = {s: 0 for s in V}                     # Δ(s) = 0
    for s, r, s_next, g in samples:               # CỘNG-GIA-SỐ(Δ, mẫu)
        if mc:
            if g is None:                         # mẫu không dùng cho Monte Carlo
                continue
            y = g
        else:
            y = r + gamma * (0 if s_next is None else V[s_next])
        Delta[s] += y - V[s]
    V_new = {s: V[s] + alpha * Delta[s] for s in V}   # ghi đồng thời sau lượt quét
    return V_new, Delta
```

```python fold
def batch_td(samples, V, alpha, gamma, eta, max_sweeps=10_000, mc=False):
    # CẬP-NHẬT-THEO-LÔ: quét lại tập mẫu cố định tới khi max_s α|Δ(s)| ≤ η hoặc hết K lượt quét
    # mc=False: TD theo lô; mc=True: Monte Carlo theo lô
    for k in range(1, max_sweeps + 1):
        V, Delta = batch_sweep(samples, V, alpha, gamma, mc)
        if max(alpha * abs(d) for d in Delta.values()) <= eta:
            break
    return V, k
```

Với `alpha=Fraction(1, 8)`, hai lời gọi `batch_sweep` từ $V=(0;0)$ trả $(\tfrac78;-\tfrac{19}8)$ rồi $(\tfrac{59}{64};-\tfrac{487}{128})$, như Ví dụ 05.14. Hàm `batch_td` khác notebook ở bước học: notebook dùng $1/N(s)$, hàm ở đây dùng bước hằng $\alpha$ như Thuật toán 05.25.

<!-- note-topic-id: lec-05-topic-25 -->
### 4.2 Hai nghiệm theo lô

Gọi $n(s)$ là số mẫu rời $s$ trong $\mathcal D$ đối với mục tiêu đang dùng.

::: proposition Mệnh đề 05.26 (Nghiệm Monte Carlo theo lô)
**Giả thiết.** Mục tiêu Monte Carlo với các mẫu $g_1(s),\dots,g_{n(s)}(s)$ tại $s$; $\bar g(s)$ là trung bình của chúng; $0<\alpha n(s)<2$ với mọi $s$.

**Kết luận.** $V_k(s)-\bar g(s)=(1-\alpha n(s))^k\,(V_0(s)-\bar g(s))$, nên $V_k(s)\to\bar g(s)$. Giới hạn $\bar g(s)$ là số $c$ làm nhỏ nhất tổng bình phương $\sum_i(g_i(s)-c)^2$.
:::

::: proof Chứng minh Mệnh đề 05.26
Mục tiêu không đọc $V$, nên $\Delta(s)=\sum_i[g_i(s)-V_k(s)]=n(s)[\bar g(s)-V_k(s)]$ và $V_{k+1}(s)-\bar g(s)=(1-\alpha n(s))(V_k(s)-\bar g(s))$. Lặp $k$ lần được công thức; $\lvert1-\alpha n(s)\rvert<1$ cho giới hạn. Đạo hàm của $\sum_i(g_i(s)-c)^2$ theo $c$ là $-2n(s)[\bar g(s)-c]$, bằng $0$ tại $c=\bar g(s)$, và hàm lồi. $\square$
:::

Nghiệm Monte Carlo theo lô vì vậy là trung bình mẫu của Định nghĩa 05.5 trên toàn bộ dữ liệu: trên hai lượt, $(\tfrac58;-\tfrac{21}4)$, như Ví dụ 05.6.

Với mục tiêu TD, gia số đọc bảng, và điểm dừng là nghiệm của một hệ phương trình. Mô hình đếm là mô hình hợp lý cực đại (maximum likelihood) của quá trình Markov từ dữ liệu (Sutton và Barto 2018, §6.3, tr. 128). Nghiệm $(-\tfrac{10}{13};-\tfrac{84}{13})$ của Ví dụ 05.2 là ước lượng tương đương chắc chắn từ hai lượt; nghiệm Monte Carlo theo lô $(\tfrac58;-\tfrac{21}4)$ không là ước lượng đó, vì thế vào phương trình Bellman của mô hình đếm tại Mát cho $\tfrac74+\tfrac12\bigl(\tfrac14\cdot\tfrac58-\tfrac34\cdot\tfrac{21}4\bigr)=-\tfrac9{64}\ne\tfrac58$.

::: proposition Mệnh đề 05.27 (Nghiệm TD theo lô là ước lượng tương đương chắc chắn)
**Giả thiết.** Mục tiêu TD; mọi $s\in\mathcal S$ có $n(s)\ge1$; $(\hat p,\hat r)$ là mô hình đếm của $\mathcal D$ (Định nghĩa 05.2) và $\hat T V=\hat r+\gamma\hat pV$; $\beta_s=\alpha n(s)\in(0,1]$ với mọi $s$.

**Kết luận.**

- (a) $\Delta(s)=n(s)\,[(\hat TV)(s)-V(s)]$, nên $\Delta=0$ khi và chỉ khi $V=\hat TV$.
- (b) Lượt quét $\Phi(V)(s)=(1-\beta_s)V(s)+\beta_s(\hat TV)(s)$ là ánh xạ co theo chuẩn cực đại với hệ số $c=\max_s[1-\beta_s(1-\gamma)]<1$, nên $V_k$ hội tụ về ước lượng tương đương chắc chắn $\hat V$ từ mọi $V_0$.
:::

::: proof Chứng minh Mệnh đề 05.27
**Lộ trình.** Gom các sai lệch tại $s$ thành tần suất đếm, rồi áp dụng Định lý 04.4 cho $\Phi$.

**Gia số.** Cộng các sai lệch của $n(s)$ mẫu rời $s$: $\Delta(s)=\sum[r+\gamma V(s')]-n(s)V(s)$. Tổng phần thưởng là $n(s)\hat r(s)$, và $\sum\gamma V(s')=n(s)\gamma\sum_{s'}\hat p(s'\mid s)V(s')$, nên $\Delta(s)=n(s)[(\hat TV)(s)-V(s)]$.

**Tính co.** Với hai bảng $V$, $W$: $\lvert\Phi(V)(s)-\Phi(W)(s)\rvert\le(1-\beta_s)\lVert V-W\rVert_\infty+\beta_s\gamma\lVert V-W\rVert_\infty$, vì $\hat p(\cdot\mid s)$ không âm và có tổng không quá $1$. Hệ số $1-\beta_s(1-\gamma)<1$ khi $\beta_s>0$. Theo Định lý 04.4, $\Phi$ có đúng một điểm bất động và $V_k$ hội tụ về nó; điểm bất động thỏa $\beta_s[(\hat TV)(s)-V(s)]=0$, tức $V=\hat TV$. $\square$
:::

Ví dụ 05.14 dùng $\alpha=\tfrac18$, nên $\beta_{\mathrm M}=\tfrac48$, $\beta_{\mathrm N}=\tfrac38$, và $c=\max\bigl(1-\tfrac12\cdot\tfrac12,\,1-\tfrac38\cdot\tfrac12\bigr)=\tfrac{13}{16}$.

```python fold
from fractions import Fraction


def count_model(samples):
    # Mô hình đếm từ dữ liệu: p̂(s′ | s) = n(s, s′) / n(s), r̂(s) = trung bình R_{t+1} tại s
    # S_{t+1} = None (kết thúc) được đếm dưới tên "kết thúc"
    n, n_next, r_sum = {}, {}, {}
    for s, r, s_next, _ in samples:
        key = (s, "kết thúc" if s_next is None else s_next)
        n[s] = n.get(s, 0) + 1
        n_next[key] = n_next.get(key, 0) + 1
        r_sum[s] = r_sum.get(s, 0) + r
    p_hat = {key: Fraction(c, n[key[0]]) for key, c in n_next.items()}
    r_hat = {s: Fraction(r_sum[s], n[s]) for s in n}
    return p_hat, r_hat
```

Hàm `count_model` dựng mô hình đếm của Định nghĩa 05.2 từ tập mẫu của `transitions`; trên hai lượt, nó trả $\hat p(\cdot\mid\mathrm M)=(\tfrac14;\tfrac34)$, $\hat r(\mathrm M)=\tfrac74$, $\hat p(\mathrm M\mid\mathrm N)=\tfrac13$, tần suất kết thúc từ Nóng $\tfrac23$, $\hat r(\mathrm N)=-\tfrac{19}3$.

::: example Ví dụ 05.15 (Ba nghiệm theo lô trên hai lượt và sai số)
**Dữ kiện.** Hai lượt của Ví dụ 05.1, $\gamma=\tfrac12$, $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$.

| Nghiệm theo lô | $V(\mathrm M)$ | $V(\mathrm N)$ | Sai số Mát | Sai số Nóng |
|---|---:|---:|---:|---:|
| Monte Carlo lần ghé đầu | $\tfrac58=0{,}625$ | $-\tfrac{21}4=-5{,}250$ | $0{,}787$ | $0{,}309$ |
| Monte Carlo mọi lần ghé | $-\tfrac{19}{16}\approx-1{,}188$ | $-\tfrac{41}6\approx-6{,}833$ | $2{,}599$ | $1{,}892$ |
| TD, tương đương chắc chắn | $-\tfrac{10}{13}\approx-0{,}769$ | $-\tfrac{84}{13}\approx-6{,}462$ | $2{,}181$ | $1{,}520$ |

Trên hai lượt này, nghiệm Monte Carlo lần ghé đầu gần $v_\pi$ nhất ở cả hai trạng thái. Nghiệm TD tin mô hình đếm, với tần suất Mát sang Nóng $\tfrac34$ thay cho $\tfrac14$. Nghiệm nào gần $v_\pi$ hơn phụ thuộc dữ liệu.
:::

::: example Ví dụ 05.16 (Hai trạng thái A, B; Sutton và Barto 2018, Ví dụ 6.4, tr. 127–128)
**Dữ kiện.** Tám lượt, $\gamma=1$, mỗi lượt dài nhiều nhất hai bước: một lượt $\mathrm A\xrightarrow{0}\mathrm B\xrightarrow{0}$ kết thúc; sáu lượt $\mathrm B\xrightarrow{1}$ kết thúc; một lượt $\mathrm B\xrightarrow{0}$ kết thúc.

**Hai nghiệm.** Tại B, tám mẫu cho trung bình $\tfrac68=\tfrac34$ với cả hai mục tiêu, vì mọi lượt kết thúc ngay sau B. Tại A, Monte Carlo theo lô lấy lợi tức duy nhất $0$, nên $V(\mathrm A)=0$. Mô hình đếm có A luôn sang B với phần thưởng $0$, nên TD theo lô cho $V(\mathrm A)=0+V(\mathrm B)=\tfrac34$.

Nếu quá trình sinh dữ liệu là Markov, $v(\mathrm A)=v(\mathrm B)$; nghiệm TD ước lượng $V(\mathrm A)$ từ cả tám lượt, nghiệm Monte Carlo chỉ từ một lượt, nên nghiệm TD được kỳ vọng có sai số nhỏ hơn trên dữ liệu mới. Với $\gamma=1$, hệ số co $c$ của Mệnh đề 05.27(b) bằng $1$; nhưng mô hình đếm có $\hat p^2=0$, vì từ A hay B lượt kết thúc sau nhiều nhất hai bước, nên $\hat T^2$ là ánh xạ hằng và nghiệm TD theo lô vẫn duy nhất.
:::

![Hai sơ đồ cho ví dụ A–B. Trái, tám lượt: một lượt A sang B rồi kết thúc, phần thưởng đều 0; bảy lượt chỉ có B, sáu lượt với phần thưởng 1. Phải: Monte Carlo theo lô cho V của A bằng 0; TD theo lô cho V của A bằng ba phần tư, bằng V của B.](img/lec-05/ab-batch-deck.svg)

Hình đặt dữ liệu và hai nghiệm cạnh nhau: nghiệm Monte Carlo dùng một mẫu tại A, nghiệm TD dùng mẫu tại B qua cạnh A sang B của mô hình đếm.

### 4.3 Điều kiện bước học và chi phí

::: remark Nhận xét 05.28 (Điều kiện bước học và chi phí)
- **Bước học.** Điều kiện $\alpha n(s)\le1$ của Mệnh đề 05.27 là điều kiện đủ. Đặt $\Lambda=\operatorname{diag}(n(s))$; theo Mệnh đề 05.27(a), lượt quét TD là $V\mapsto V+\alpha(u-CV)$ với $u=\Lambda\hat r$ và $C=\Lambda(I-\gamma\hat p)$. Trên hai lượt, $u=(7;-19)$ và $C=\begin{pmatrix}3{,}5&-1{,}5\\-0{,}5&3\end{pmatrix}$; hàng Mát là $\Delta(\mathrm M)=7+\tfrac12\bigl(V(\mathrm M)+3V(\mathrm N)\bigr)-4V(\mathrm M)$. Khi $\alpha=\tfrac12$, $\beta_{\mathrm M}=2$: các lượt quét cho $(3{,}5;-9{,}5)$, $(-6{,}25;-3{,}875)$, và sau $50$ lượt quét khoảng $(-188{,}4;75{,}0)$, dao động đổi dấu với biên độ tăng.
- **Chi phí.** Mỗi lượt quét tốn $O(\lvert\mathcal D\rvert)$ phép tính và không lưu mô hình. Tính thẳng ước lượng tương đương chắc chắn cần bộ nhớ $O(\lvert\mathcal S\rvert^2)$ cho $\hat p$ và khoảng $O(\lvert\mathcal S\rvert^3)$ phép tính để giải hệ (Sutton và Barto 2018, §6.3, tr. 128).
:::

**Câu hỏi tự kiểm tra.**

1. Trên hai lượt của Ví dụ 05.14, Mệnh đề 05.26 bảo đảm Monte Carlo lần ghé đầu theo lô hội tụ với những bước hằng $\alpha$ nào? Mệnh đề 05.27 cho TD theo lô với điều kiện gì trên $\alpha$?
2. Trong Ví dụ 05.16, thêm một lượt $\mathrm A\xrightarrow{0}\mathrm B\xrightarrow{1}$ kết thúc. Tính hai nghiệm theo lô tại A.

::: solution Lời giải câu hỏi tự kiểm tra
1. Với mục tiêu Monte Carlo lần ghé đầu, $n(\mathrm M)=n(\mathrm N)=2$, nên cần $0<2\alpha<2$, tức $\alpha<1$. Với mục tiêu TD, $n(\mathrm M)=4$, $n(\mathrm N)=3$; điều kiện $\alpha n(s)\le1$ cho $\alpha\le\tfrac14$.
2. Tại A có hai lợi tức $0$ và $1$, nên Monte Carlo theo lô cho $V(\mathrm A)=\tfrac12$. Tại B có chín mẫu với bảy phần thưởng $1$, nên $V(\mathrm B)=\tfrac79$; A luôn sang B với phần thưởng $0$, nên TD theo lô cho $V(\mathrm A)=\tfrac79$.
:::

Hai nghiệm theo lô dùng cùng dữ liệu nhưng theo hai tiêu chuẩn, trung bình lợi tức và giá trị của mô hình đếm; trên hai lượt của xe đua chúng khác nhau $\tfrac{145}{104}\approx1{,}39$ ở Mát. Cả hai mới đánh giá một chính sách cố định, chưa cho cách chọn hành động.

<!-- note-topic-id: lec-05-topic-14 -->
## Tình huống áp dụng và ứng dụng

::: application Tình huống 05.1 (Giá trị của một bộ điều khiển cố định trên Lunar Lander)
**Bài toán.** Môi trường `LunarLander-v3` của Gymnasium, bốn hành động rời rạc, không gió. Chính sách cần đánh giá là bộ điều khiển heuristic của Gymnasium, thay bằng một hành động ngẫu nhiên đều với xác suất $\varepsilon=0{,}1$; $\gamma=0{,}99$. Dữ liệu gồm $2\,000$ lượt huấn luyện với $546\,869$ chuyển, trong đó $42$ lượt bị cắt ở bước $1\,000$; $500$ lượt kiểm tra dùng để đo sai số. Sáu biến liên tục của quan sát được chia thành $3,4,4,4,4,4$ khoảng và ghép với số chân chạm đất, cho $3\cdot4^5\cdot3=9\,216$ ô; ô là "trạng thái" của bảng $V$.

**Giả thiết bị vi phạm.** Chính sách cố định và dữ liệu theo chính sách thỏa Định nghĩa 05.1. Tính Markov không thỏa: các quan sát cùng ô có phân phối phần tương lai khác nhau, nên Mệnh đề 05.4, Định lý 05.21 và Định lý 05.23 không áp dụng nguyên văn. $42$ lượt bị cắt không cho mẫu Monte Carlo (Nhận xét 05.10), còn TD(0) dùng các chuyển của chúng (Nhận xét 05.19).

**Kết quả.** Sai số $J(V)$ là trung bình của $(G_t-V(S_t))^2$ trên các mẫu của $493$ lượt kiểm tra kết thúc thật. Một lần chạy đã nhúng trong notebook, với một thứ tự lượt, cho:

| Bảng | $J$ | Trung bình $V(S_0)$ |
|---|---:|---:|
| Monte Carlo mọi lần ghé, $1/N(s)$, trùng Monte Carlo theo lô | $1\,626{,}8$ | $55{,}43$ |
| Monte Carlo lần ghé đầu tiên, $1/N(s)$ | $1\,673{,}4$ | $54{,}36$ |
| TD theo lô, toàn bộ tập huấn luyện, dừng sau $598$ lượt quét | $1\,835{,}8$ | $57{,}43$ |
| TD(0), $\alpha=0{,}5$ | $2\,100{,}8$ | $52{,}33$ |
| TD(0), $\alpha_n=1/n$ | $5\,157{,}9$ | $1{,}04$ |

Trung bình $G_0$ trên $500$ lượt kiểm tra là $56{,}04\pm2{,}70$ (khoảng tin cậy xấp xỉ $95\,\%$). Hai mốc để đọc $J$: bảng hằng bằng trung bình lợi tức cho $J\approx3\,021$, bảng toàn số $0$ cho $J\approx5\,797$. Monte Carlo mọi lần ghé với $\alpha=0{,}02$ cho $J\approx1\,802$ (trung bình nhiều thứ tự lượt), phù hợp với phương sai giới hạn dương của Nhận xét 05.14.

**Giới hạn.** Kỳ vọng của $J$ nhỏ nhất tại bảng trung bình lợi tức theo ô, đúng giới hạn của Monte Carlo mọi lần ghé, nên thước đo này nghiêng về Monte Carlo. TD theo lô là giá trị đúng của mô hình đếm trên ô (Mệnh đề 05.27); vì ô không Markov, nó khác trung bình lợi tức kể cả khi số lượt tăng, và trung vị của $\lvert V_{\mathrm{MC}}-V_{\mathrm{TD}}\rvert$ là $15{,}2$ trên cùng các lượt kết thúc thật. TD(0) với $1/n$ còn gần bảng $0$ sau $2\,000$ lượt: một bước mô phỏng dài $0{,}02$ giây, nên $70\,\%$ số chuyển là tự chuyển (Nhận xét 05.19).
:::

::: application Tình huống 05.2 (Coi điểm cắt là trạng thái kết thúc)
**Bài toán.** Một cách xử lý lượt bị cắt là coi trạng thái ở điểm cắt như trạng thái kết thúc: đặt giá trị tiếp nối bằng $0$ và tính "lợi tức" từ các phần thưởng đã quan sát. Trên xe đua dưới $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, mọi lượt bắt đầu ở Mát và bị cắt sau $L=2$ bước nếu chưa vào Quá nhiệt.

**Giả thiết bị vi phạm.** Mệnh đề 05.4 cần lợi tức của cả phần lượt còn lại. Khi lượt bị cắt ở $S_2\in\{\mathrm M,\mathrm N\}$, phần đuôi sau bước $2$ có kỳ vọng $\gamma^2v_\pi(S_2)\ne0$, nhưng bị đặt bằng $0$.

**Kết quả với Monte Carlo.** "Lợi tức" bị cắt tại $t=0$ là $R_1+\tfrac12R_2$. Ta có $\mathbb E[R_1\mid\mathrm M]=r_\pi(\mathrm M)=\tfrac32$ và $\mathbb E[R_2\mid S_0=\mathrm M]=\tfrac34\cdot\tfrac32+\tfrac14\cdot(-\tfrac92)=0$, nên kỳ vọng là $\tfrac32$ thay cho $v_\pi(\mathrm M)=\tfrac{24}{17}$. Phần bị bỏ là $\tfrac14\,\mathbb E[v_\pi(S_2)\mid S_0=\mathrm M]$; với $\Pr(S_2=\mathrm M)=\tfrac58$, $\Pr(S_2=\mathrm N)=\tfrac14$, $\Pr(S_2=\mathrm Q)=\tfrac18$, nó bằng $\tfrac14\bigl(\tfrac58\cdot\tfrac{24}{17}-\tfrac14\cdot\tfrac{84}{17}\bigr)=-\tfrac3{34}$, nên độ chệch là $+\tfrac3{34}\approx0{,}088$.

**Kết quả với TD(0).** Ở chuyển cuối trước điểm cắt, chẳng hạn sang $S_2=\mathrm M$, mục tiêu $R_2+0$ lệch $-\tfrac12v_\pi(\mathrm M)=-\tfrac{12}{17}$ so với mục tiêu lý tưởng $R_2+\tfrac12v_\pi(\mathrm M)$.

**Giới hạn.** Hai cách xử lý còn lại cũng có giá. Bỏ lượt bị cắt ở Monte Carlo làm ước lượng nghiêng về các lượt kết thúc trước bước $L$; giữ $V(S_L)$ trong mục tiêu TD mang độ chệch của bảng $V$ vào mục tiêu. Notebook của Tình huống 05.1 có $42$ lượt bị cắt ở bước $1\,000$: Monte Carlo bỏ chúng, TD(0) giữ $V(S_L)$.
:::

<!-- note-topic-id: lec-05-topic-15 -->
## Tóm tắt chương

- Lợi tức sau lần ghé thứ $k$ có kỳ vọng $\mathbb E_\pi[G_{t_k}\mid N_e(s)\ge k]=v_\pi(s)$ nhờ tính Markov và chính sách cố định; trên lượt 1, lần ghé đầu tiên lấy mẫu $\tfrac74$ cho Mát (Định nghĩa 05.3, Mệnh đề 05.4).
- Mọi phương pháp của chương có dạng $V(s)\leftarrow V(s)+\alpha[Y-V(s)]$, và trung bình mẫu là trường hợp $\alpha_n=1/n$; sau hai lượt, $V(\mathrm M)=\tfrac58$ (Định nghĩa 05.7, Mệnh đề 05.6).
- Trung bình $n$ mẫu lần ghé đầu tiên không chệch, có phương sai $\sigma^2(s)/n$ và hội tụ hầu chắc chắn; ở Mát cần $389$ lượt cho độ lệch chuẩn $0{,}1$ (Định lý 05.12, Ví dụ 05.7).
- TD(0) dùng mục tiêu bootstrap $R_{t+1}+\gamma V(S_{t+1})$ và cập nhật sau mỗi chuyển, kể cả khi lượt bị cắt; trên lượt 1 với $\alpha=\tfrac12$, $V=(\tfrac{27}{16};-\tfrac{37}8)$ (Định nghĩa 05.16, Thuật toán 05.18).
- Mục tiêu TD có kỳ vọng $(T_\pi V)(s)$, nên chệch khi $V\ne v_\pi$; mục tiêu một bước lý tưởng có phương sai $1{,}35$ so với $3{,}88$ của lợi tức ở Mát (Mệnh đề 05.20, Định lý 05.21).
- TD(0) dạng bảng hội tụ hầu chắc chắn về $v_\pi$ khi mọi trạng thái được cập nhật vô hạn lần và $\sum\alpha_n=\infty$, $\sum\alpha_n^2<\infty$; với bước hằng đủ nhỏ, kỳ vọng hội tụ về $v_\pi$ khi số gia được cộng dồn tới cuối lượt, còn cập nhật trực tuyến để lại một độ lệch giảm theo $\alpha$ (Định lý 05.23, Nhận xét 05.24).
- Trên một tập lượt cố định, cập nhật theo lô hội tụ về trung bình lợi tức với mục tiêu Monte Carlo và về nghiệm của $\hat V=\hat r+\gamma\hat p\hat V$ với mục tiêu TD; trên hai lượt, sai số ở Mát là $0{,}79$ và $2{,}18$ (Mệnh đề 05.26, 05.27).

Bài 06 cải thiện chính sách từ dữ liệu; để chọn hành động khi không có $p$, nó cần giá trị hành động $q_\pi(s,a)$ thay cho $v_\pi(s)$.

**Câu hỏi ôn cuối chương.**

1. Dữ liệu chỉ gồm các lượt bị cắt ở bước $1\,000$ của một chính sách hiếm khi kết thúc. Chọn Monte Carlo hay TD(0), và giả thiết nào của định lý hội tụ tương ứng cần kiểm?
2. Đánh giá khẳng định "TD theo lô luôn gần $v_\pi$ hơn Monte Carlo theo lô vì dùng tính Markov" bằng Ví dụ 05.15 và 05.16.
3. Với $\gamma=0$, mục tiêu TD và mục tiêu Monte Carlo khác nhau thế nào?

::: solution Lời giải câu hỏi ôn cuối chương
1. TD(0): Monte Carlo bỏ mọi lượt bị cắt (Nhận xét 05.10) nên gần như không có mẫu. Định lý 05.23 cần tính Markov của trạng thái, mọi trạng thái được cập nhật vô hạn lần và điều kiện Robbins–Monro trên bước học; ở điểm cắt, mục tiêu phải giữ $V(S_L)$.
2. Khẳng định sai. Ở A–B, nếu quá trình là Markov, nghiệm TD dùng cả tám lượt cho $v(\mathrm B)$ và được kỳ vọng tốt hơn. Ở xe đua với hai lượt, nghiệm Monte Carlo lần ghé đầu có sai số $0{,}79$ và $0{,}31$, nhỏ hơn $2{,}18$ và $1{,}52$ của nghiệm TD, vì tần suất đếm Mát sang Nóng là $\tfrac34$ thay cho $\tfrac14$. Nghiệm nào gần hơn phụ thuộc dữ liệu.
3. Không khác: cả hai bằng $R_{t+1}$, vì $\gamma V(S_{t+1})$ và $\gamma G_{t+1}$ đều bằng $0$. Khi đó TD(0) và Monte Carlo mọi lần ghé cho cùng cập nhật.
:::

## Bài tập củng cố

Các bài dùng xe đua của Ví dụ 05.1: $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ kết thúc; chính sách $\pi_{\mathrm{deu}}$ chọn chậm hay nhanh với xác suất $\tfrac12$; $\gamma=\tfrac12$; $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$; $r_\pi=(\tfrac32;-\tfrac92)$; $P_\pi(\cdot\mid\mathrm M)$: Mát $\tfrac34$, Nóng $\tfrac14$; $P_\pi(\cdot\mid\mathrm N)$: Mát $\tfrac14$, Nóng $\tfrac14$, Quá nhiệt $\tfrac12$. Ba lượt, mỗi mũi tên ghi hành động và phần thưởng:

| Lượt | Dãy | Lợi tức $(G_0,G_1,\dots)$ |
|---|---|---|
| lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(\tfrac74,-\tfrac12,-3,-10)$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $(-\tfrac12,-3,-10)$ |
| lượt 3 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | tính ở Bài tập 05.1 |

Vector viết theo thứ tự $(\mathrm M;\mathrm N)$.

### Mức nhận biết

::: exercise Bài tập 05.1 (Lần ghé và lợi tức trên lượt 3)
- (a) Tính các lợi tức $G_0,\dots,G_3$ của lượt 3 bằng truy hồi ngược.
- (b) Liệt kê các lần ghé Mát và Nóng; ghi lần ghé đầu tiên của mỗi trạng thái.
- (c) Ghi các mẫu lợi tức mà quy tắc lần ghé đầu tiên và quy tắc mọi lần ghé lấy tại Mát và tại Nóng.
:::

::: hint
Bắt đầu từ $G_4=0$ và dùng $G_t=R_{t+1}+\tfrac12G_{t+1}$. Một lần ghé là một thời điểm $t<T$ với $S_t$ bằng trạng thái đó.
:::

::: solution
**Câu (a).** $G_3=-10$; $G_2=1+\tfrac12(-10)=-4$; $G_1=2+\tfrac12(-4)=0$; $G_0=2+\tfrac12\cdot0=2$.

**Câu (b).** Mát ở $t=0$ và $t=1$, lần ghé đầu tiên $t=0$; Nóng ở $t=2$ và $t=3$, lần ghé đầu tiên $t=2$. Thời điểm $t=4$ không là lần ghé, vì $S_4=\mathrm Q$ kết thúc.

**Câu (c).** Lần ghé đầu tiên: Mát $2$, Nóng $-4$. Mọi lần ghé: Mát $2$ và $0$, Nóng $-4$ và $-10$.
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 05.2 (Monte Carlo lần ghé đầu trên ba lượt, hai bước học)
Từ $V=(0;0)$, chạy MC-LẦN-GHÉ-ĐẦU trên lượt 1, 2, 3 theo thứ tự đó.

- (a) Với $\alpha_n=1/n$, ghi $V$ sau mỗi lượt.
- (b) Với $\alpha=\tfrac12$, ghi $V$ sau mỗi lượt.
- (c) So sai số $\lVert V-v_{\pi_{\mathrm{deu}}}\rVert_\infty$ của hai bảng sau ba lượt.
:::

::: hint
Kết quả sau hai lượt có ở Ví dụ 05.5. Lượt 3 cho mẫu lần ghé đầu $2$ tại Mát và $-4$ tại Nóng (Bài tập 05.1).
:::

::: solution
**Câu (a).** Sau lượt 1: $(\tfrac74;-\tfrac12)$; sau lượt 2: $(\tfrac58;-\tfrac{21}4)$; sau lượt 3, với $N=(3;3)$: $V(\mathrm M)=\tfrac58+\tfrac13(2-\tfrac58)=\tfrac{13}{12}$, $V(\mathrm N)=-\tfrac{21}4+\tfrac13(-4+\tfrac{21}4)=-\tfrac{29}6$.

**Câu (b).** Sau lượt 1: $(\tfrac78;-\tfrac14)$; sau lượt 2: $(\tfrac3{16};-\tfrac{41}8)$; sau lượt 3: $V(\mathrm M)=\tfrac3{16}+\tfrac12(2-\tfrac3{16})=\tfrac{35}{32}$, $V(\mathrm N)=-\tfrac{41}8+\tfrac12(-4+\tfrac{41}8)=-\tfrac{73}{16}$.

**Câu (c).** Với $1/n$: $\lvert\tfrac{24}{17}-\tfrac{13}{12}\rvert=\tfrac{67}{204}\approx0{,}328$ ở Mát và $\tfrac{11}{102}\approx0{,}108$ ở Nóng, nên sai số là $0{,}328$. Với $\alpha=\tfrac12$: $\tfrac{173}{544}\approx0{,}318$ ở Mát và $\tfrac{103}{272}\approx0{,}379$ ở Nóng, nên sai số là $0{,}379$. Bước hằng cho mẫu cuối trọng số $\tfrac12$, nên bảng phụ thuộc nhiều vào lượt 3.
:::

::: exercise Bài tập 05.3 (TD(0) với thứ tự lượt đảo ngược)
Từ $V=(0;0)$, với $\alpha=\tfrac12$:

- (a) Chạy TD(0) trên lượt 2 rồi lượt 1, ghi $Y_t$, $\delta_t$ và giá trị mới ở mỗi chuyển.
- (b) So với bảng $(\tfrac{93}{128};-\tfrac{117}{16})$ của thứ tự lượt 1 rồi lượt 2.
- (c) Với bảng cố định $V=v_{\pi_{\mathrm{deu}}}$, tính các sai số TD trên lượt 2 và kiểm Mệnh đề 05.17 tại $t=0$.
:::

::: hint
Ở tự chuyển Mát sang Mát, đọc $V(\mathrm M)$ trước khi ghi. Ở (c), so tổng chiết khấu với $G_0-v_\pi(\mathrm M)$.
:::

::: solution
**Câu (a).**

| Chuyển | $Y_t$ | $\delta_t$ | Giá trị mới |
|---|---|---|---|
| lượt 2, $\mathrm M\to\mathrm M$ | $1+\tfrac12\cdot0=1$ | $1$ | $V(\mathrm M)=\tfrac12$ |
| lượt 2, $\mathrm M\to\mathrm N$ | $2+\tfrac12\cdot0=2$ | $\tfrac32$ | $V(\mathrm M)=\tfrac54$ |
| lượt 2, $\mathrm N\to\mathrm Q$ | $-10$ | $-10$ | $V(\mathrm N)=-5$ |
| lượt 1, $\mathrm M\to\mathrm N$ | $2-\tfrac52=-\tfrac12$ | $-\tfrac74$ | $V(\mathrm M)=\tfrac38$ |
| lượt 1, $\mathrm N\to\mathrm M$ | $1+\tfrac3{16}=\tfrac{19}{16}$ | $\tfrac{99}{16}$ | $V(\mathrm N)=-\tfrac{61}{32}$ |
| lượt 1, $\mathrm M\to\mathrm N$ | $2-\tfrac{61}{64}=\tfrac{67}{64}$ | $\tfrac{43}{64}$ | $V(\mathrm M)=\tfrac{91}{128}$ |
| lượt 1, $\mathrm N\to\mathrm Q$ | $-10$ | $-\tfrac{259}{32}$ | $V(\mathrm N)=-\tfrac{381}{64}$ |

**Câu (b).** $(\tfrac{91}{128};-\tfrac{381}{64})\approx(0{,}711;-5{,}953)$ so với $(0{,}727;-7{,}313)$: Mát gần như không đổi, Nóng khác $1{,}36$. Sai số ở Nóng là $1{,}01$ với thứ tự đảo ngược và $2{,}37$ với thứ tự ban đầu. Với bước hằng, lượt chạy sau có trọng số lớn hơn (Mệnh đề 05.8); lượt 1 có chuyển Nóng sang Mát với phần thưởng $1$, kéo $V(\mathrm N)$ lên, nên khi lượt 1 chạy sau, $V(\mathrm N)$ ít âm hơn.

**Câu (c).** $\delta_0=1+\tfrac{12}{17}-\tfrac{24}{17}=\tfrac5{17}$; $\delta_1=2-\tfrac{42}{17}-\tfrac{24}{17}=-\tfrac{32}{17}$; $\delta_2=-10+\tfrac{84}{17}=-\tfrac{86}{17}$. Tổng chiết khấu là $\tfrac5{17}-\tfrac{16}{17}-\tfrac{43}{34}=-\tfrac{65}{34}$, bằng $G_0-v_\pi(\mathrm M)=-\tfrac12-\tfrac{24}{17}=-\tfrac{65}{34}$.
:::

::: exercise Bài tập 05.4 (Bước học, độ chệch và phương sai của mục tiêu TD)
- (a) Lịch nào trong $\alpha_n=1/n$, $1/\sqrt n$, $0{,}1$, $1/n^2$, $n^{-0{,}6}$ thỏa điều kiện Robbins–Monro của Định lý 05.23?
- (b) Với bảng cố định $V=(1;-5)$, tính $\mathbb E[Y_t\mid S_t=s]$ và độ chệch của mục tiêu TD tại Mát và tại Nóng, bằng hai cách: trực tiếp và theo Mệnh đề 05.20(b).
- (c) Với cùng bảng, tính $\operatorname{Var}(Y_t\mid S_t=\mathrm M)$ và so với $\operatorname{Var}(G_t\mid S_t=\mathrm M)\approx3{,}882$.
:::

::: hint
Ở (a), $\sum n^{-p}$ hữu hạn khi và chỉ khi $p>1$. Ở (b), $\mathbb E[Y_t\mid s]=r_\pi(s)+\gamma\sum_{s'}P_\pi(s'\mid s)V(s')$. Ở (c), từ Mát có ba khả năng: chậm (Mát, phần thưởng $1$) với xác suất $\tfrac12$; nhanh, ở lại Mát hoặc sang Nóng (phần thưởng $2$), mỗi khả năng $\tfrac14$.
:::

::: solution
**Câu (a).** $1/n$: $\sum1/n=\infty$, $\sum1/n^2<\infty$, thỏa. $1/\sqrt n$: $\sum1/n=\infty$ ở điều kiện thứ hai, không thỏa. $0{,}1$: $\sum0{,}01=\infty$, không thỏa. $1/n^2$: $\sum1/n^2<\infty$ ở điều kiện thứ nhất, không thỏa. $n^{-0{,}6}$: $0{,}6\le1$ và $1{,}2>1$, thỏa.

**Câu (b).** Tại Mát: $\tfrac32+\tfrac12\bigl(\tfrac34\cdot1+\tfrac14\cdot(-5)\bigr)=\tfrac32-\tfrac14=\tfrac54$, độ chệch $\tfrac54-\tfrac{24}{17}=-\tfrac{11}{68}$; theo công thức, $\tfrac12\bigl[\tfrac34(1-\tfrac{24}{17})+\tfrac14(-5+\tfrac{84}{17})\bigr]=\tfrac12\bigl(-\tfrac{21}{68}-\tfrac1{68}\bigr)=-\tfrac{11}{68}$. Tại Nóng: $-\tfrac92+\tfrac12\bigl(\tfrac14\cdot1+\tfrac14\cdot(-5)\bigr)=-5$, độ chệch $-5+\tfrac{84}{17}=-\tfrac1{17}$; theo công thức, $\tfrac12\bigl[\tfrac14(-\tfrac7{17})+\tfrac14(-\tfrac1{17})\bigr]=-\tfrac1{17}$.

**Câu (c).** $Y_t$ bằng $1+\tfrac12=\tfrac32$ với xác suất $\tfrac12$, $2+\tfrac12=\tfrac52$ với xác suất $\tfrac14$, $2-\tfrac52=-\tfrac12$ với xác suất $\tfrac14$. Kỳ vọng $\tfrac54$; $\mathbb E[Y_t^2]=\tfrac98+\tfrac{25}{16}+\tfrac1{16}=\tfrac{11}4$; phương sai $\tfrac{11}4-\tfrac{25}{16}=\tfrac{19}{16}\approx1{,}19$, nhỏ hơn $3{,}882$. Mục tiêu này vừa chệch $-\tfrac{11}{68}$ vừa có phương sai nhỏ hơn lợi tức.
:::

::: exercise Bài tập 05.5 (Monte Carlo mọi lần ghé theo lô và bước học của TD theo lô)
Dữ liệu là lượt 1 và lượt 2.

- (a) Với mục tiêu Monte Carlo mọi lần ghé và $\alpha=\tfrac18$, tính hai lượt quét của CẬP-NHẬT-THEO-LÔ từ $V_0=(0;0)$.
- (b) Tìm giới hạn ở (a) và điều kiện trên $\alpha$ của Mệnh đề 05.26 cho mục tiêu này.
- (c) Với mục tiêu TD và $\alpha=\tfrac14$, tính lượt quét đầu tiên và cho biết Mệnh đề 05.27 có bảo đảm hội tụ không.
:::

::: hint
Mọi lần ghé cho Mát bốn mẫu $\tfrac74,-3,-\tfrac12,-3$ và Nóng ba mẫu $-\tfrac12,-10,-10$. Ở (c), $n(\mathrm M)=4$, $n(\mathrm N)=3$ chuyển rời mỗi trạng thái.
:::

::: solution
**Câu (a).** Lượt quét 1: $\Delta(\mathrm M)=\tfrac74-3-\tfrac12-3=-\tfrac{19}4$, $\Delta(\mathrm N)=-\tfrac{41}2$; $V_1=(-\tfrac{19}{32};-\tfrac{41}{16})$. Lượt quét 2: $\Delta(\mathrm M)=-\tfrac{19}4-4\cdot(-\tfrac{19}{32})=-\tfrac{19}8$, $\Delta(\mathrm N)=-\tfrac{41}2-3\cdot(-\tfrac{41}{16})=-\tfrac{205}{16}$; $V_2=(-\tfrac{57}{64};-\tfrac{533}{128})$.

**Câu (b).** Giới hạn là trung bình mẫu $(-\tfrac{19}{16};-\tfrac{41}6)$. Mệnh đề 05.26 cần $0<\alpha n(s)<2$: $\alpha<\tfrac12$ ở Mát, $\alpha<\tfrac23$ ở Nóng, nên $\alpha<\tfrac12$. Với $\alpha=\tfrac18$, các thừa số $1-\alpha n(s)$ là $\tfrac12$ và $\tfrac58$.

**Câu (c).** Từ $V_0=0$, $\Delta=(7;-19)$ và $V_1=(\tfrac74;-\tfrac{19}4)$. $\beta_{\mathrm M}=\tfrac14\cdot4=1$, $\beta_{\mathrm N}=\tfrac34$, cả hai thuộc $(0,1]$, nên Mệnh đề 05.27 bảo đảm hội tụ về $(-\tfrac{10}{13};-\tfrac{84}{13})$, với hệ số co $\max\bigl(1-\tfrac12,1-\tfrac38\bigr)=\tfrac58$.
:::

### Mức vận dụng

::: exercise Bài tập 05.6 (Thêm lượt thứ ba vào dữ liệu theo lô)
Dữ liệu gồm lượt 1, 2, 3.

- (a) Tính nghiệm Monte Carlo lần ghé đầu theo lô.
- (b) Dựng mô hình đếm $(\hat p,\hat r)$ và giải nghiệm TD theo lô.
- (c) So hai nghiệm với $v_{\pi_{\mathrm{deu}}}$ và giải thích độ lệch của mô hình đếm.
:::

::: hint
Nghiệm Monte Carlo theo lô là trung bình mẫu (Mệnh đề 05.26). Đếm mọi chuyển rời Mát và rời Nóng trong ba lượt, kể cả tự chuyển; nghiệm TD theo lô thỏa $\hat V=\hat r+\tfrac12\hat p\hat V$ (Mệnh đề 05.27).
:::

::: solution
**Câu (a).** Mẫu lần ghé đầu: Mát $\tfrac74,-\tfrac12,2$; Nóng $-\tfrac12,-10,-4$. Nghiệm $(\tfrac{13}{12};-\tfrac{29}6)\approx(1{,}083;-4{,}833)$.

**Câu (b).** Rời Mát có $6$ chuyển: $2$ ở lại Mát, $4$ sang Nóng; $\hat p(\cdot\mid\mathrm M)=(\tfrac13;\tfrac23)$, $\hat r(\mathrm M)=\tfrac{2+2+1+2+2+2}6=\tfrac{11}6$. Rời Nóng có $5$ chuyển: $1$ về Mát, $1$ ở lại Nóng, $3$ vào Quá nhiệt; $\hat p(\cdot\mid\mathrm N)=(\tfrac15;\tfrac15)$, $\hat r(\mathrm N)=\tfrac{1-10-10+1-10}5=-\tfrac{28}5$. Hệ:

$$
\begin{aligned}
\hat V(\mathrm M)&=\tfrac{11}6+\tfrac16\hat V(\mathrm M)+\tfrac13\hat V(\mathrm N),\\
\hat V(\mathrm N)&=-\tfrac{28}5+\tfrac1{10}\hat V(\mathrm M)+\tfrac1{10}\hat V(\mathrm N).
\end{aligned}
$$

Phương trình đầu cho $\hat V(\mathrm M)=\tfrac{11}5+\tfrac25\hat V(\mathrm N)$; phương trình sau cho $9\hat V(\mathrm N)=-56+\hat V(\mathrm M)$. Thế vào: $\tfrac{43}5\hat V(\mathrm N)=-\tfrac{269}5$, nên $\hat V(\mathrm N)=-\tfrac{269}{43}$ và $\hat V(\mathrm M)=-\tfrac{13}{43}$, tức $\approx(-0{,}302;-6{,}256)$.

**Câu (c).** Sai số của nghiệm Monte Carlo là $0{,}328$ ở Mát và $0{,}108$ ở Nóng; của nghiệm TD là $1{,}714$ và $1{,}315$. Tần suất đếm Mát sang Nóng là $\tfrac23$, còn xa xác suất thật $\tfrac14$, và tần suất Nóng vào Quá nhiệt là $\tfrac35$ so với $\tfrac12$; mô hình đếm vì vậy đánh giá cả hai trạng thái thấp hơn giá trị đúng.
:::

<!-- note-topic-id: lec-05-topic-23 -->
<!-- note-collapsed -->
## Đọc thêm: Hội tụ, trường hợp không chiết khấu và TD nhiều bước

### Monte Carlo mọi lần ghé

Nhắc lại: các lượt độc lập, cùng phân phối; lượt kết thúc với xác suất $1$; $\lvert R_{t+1}\rvert\le R_{\max}$, $\gamma<1$; $\mathbb E[N_e(s)]<\infty$ và $\Pr(N_e(s)\ge1)>0$. Ước lượng mọi lần ghé sau $M$ lượt là tổng mọi mẫu chia số mẫu. Trong một lượt, các mẫu tương quan với nhau, nên chứng minh gom chúng theo lượt.

::: proof Chứng minh Định lý 05.13
**Lộ trình.** Viết ước lượng thành tỉ số của hai trung bình theo lượt; mỗi trung bình là trung bình của các biến độc lập cùng phân phối, nên luật mạnh số lớn áp dụng cho từng tử số và mẫu số.

**Tổng theo lượt.** Với lượt $j$, đặt $\nu_j=N_e(s)$ là số lần ghé $s$ và $U_j=\sum_{k=1}^{\nu_j}G_{t_k}$ là tổng các lợi tức sau những lần ghé đó, với $U_j=0$ khi $\nu_j=0$. Các cặp $(U_j,\nu_j)$, $j=1,2,\dots$, độc lập, cùng phân phối, và ước lượng sau $M$ lượt là

$$
\hat V_M(s)=\frac{\tfrac1M\sum_{j=1}^MU_j}{\tfrac1M\sum_{j=1}^M\nu_j},
$$

xác định khi mẫu số dương.

**Kỳ vọng của tổng theo lượt.** $\mathbb E[\nu_j]=\sum_{k\ge1}\Pr(N_e(s)\ge k)=\mathbb E[N_e(s)]$, dương và hữu hạn. Mỗi lợi tức có trị tuyệt đối không quá $R_{\max}/(1-\gamma)$, nên $\lvert U_j\rvert\le\nu_jR_{\max}/(1-\gamma)$ khả tích, và được đổi thứ tự tổng với kỳ vọng. Theo Mệnh đề 05.4,

$$
\begin{aligned}
\mathbb E[U_j]&=\sum_{k\ge1}\mathbb E\bigl[G_{t_k}\mathbf 1\{N_e(s)\ge k\}\bigr]\\
&=\sum_{k\ge1}v_\pi(s)\Pr(N_e(s)\ge k)\\
&=v_\pi(s)\,\mathbb E[N_e(s)].
\end{aligned}
$$

**Luật mạnh số lớn.** Hầu chắc chắn, tử số tiến về $v_\pi(s)\mathbb E[N_e(s)]$ và mẫu số tiến về $\mathbb E[N_e(s)]>0$. Mẫu số dương với mọi $M$ đủ lớn, và tỉ số tiến về $v_\pi(s)$. $\square$
:::

Chứng minh cho thấy nguồn gốc độ chệch ở số lượt hữu hạn của Nhận xét 05.14: kỳ vọng của một tỉ số khác tỉ số của hai kỳ vọng khi mẫu số ngẫu nhiên. Với một lượt, $\mathbb E[U_1/\nu_1]$ nói chung khác $\mathbb E[U_1]/\mathbb E[\nu_1]=v_\pi(s)$. Trong ví dụ một trạng thái của Nhận xét 05.14, $U_1/\nu_1=\tfrac{T+1}2$, có kỳ vọng nhỏ hơn $v$.

### Trường hợp không chiết khấu

Phần chính giả thiết $\gamma<1$, nên $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$. Với $\gamma=1$, lợi tức là tổng phần thưởng tới cuối lượt và bị chặn bởi $R_{\max}T$, nên cần chặn độ dài lượt.

::: lemma Bổ đề 05.29 (Đuôi hình học của độ dài lượt)
**Giả thiết.** MDP hữu hạn, chính sách $\pi$ cố định; có số nguyên $m\ge1$ và $\varrho>0$ sao cho từ mọi $s\in\mathcal S$, lượt kết thúc trong không quá $m$ bước với xác suất ít nhất $\varrho$.

**Kết luận.** Với mọi $j\ge0$, $\Pr_\pi(T>jm)\le(1-\varrho)^j$. Do đó $\mathbb E_\pi[T^k]<\infty$ với mọi $k\ge1$, và $\mathbb E_\pi[T]\le m/\varrho$.
:::

::: proof Chứng minh Bổ đề 05.29
**Quy nạp theo khối $m$ bước.** Với $j=0$, bất đẳng thức là $\Pr(T>0)\le1$. Khi $T>jm$, trạng thái $S_{jm}$ không kết thúc; theo tính Markov, xác suất để lượt kết thúc trong $m$ bước kế tiếp, khi biết lịch sử tới bước $jm$, ít nhất $\varrho$. Do đó $\Pr(T>(j+1)m)\le(1-\varrho)\Pr(T>jm)$.

**Mômen.** $\Pr(T>n)\le(1-\varrho)^{\lfloor n/m\rfloor}$ giảm theo cấp số nhân, nên $\mathbb E[T^k]=\sum_{n\ge0}\bigl[(n+1)^k-n^k\bigr]\Pr(T>n)$ hữu hạn. Với $k=1$, $\mathbb E[T]=\sum_{n\ge0}\Pr(T>n)\le m\sum_{j\ge0}(1-\varrho)^j=m/\varrho$. $\square$
:::

Trên xe đua dưới $\pi_{\mathrm{deu}}$, từ Mát lượt kết thúc trong hai bước với xác suất $\tfrac14\cdot\tfrac12=\tfrac18$, từ Nóng với xác suất ít nhất $\tfrac12$; chọn $m=2$, $\varrho=\tfrac18$ được $\Pr(T>2j)\le(\tfrac78)^j$ và $\mathbb E[T]\le16$, so với giá trị đúng $8$ của Ví dụ 05.7. Dưới $\pi_1$, không trạng thái nào dẫn tới Quá nhiệt, nên $\varrho=0$ và bổ đề không áp dụng; với $\gamma=1$, lợi tức dưới $\pi_1$ phân kỳ vì mỗi bước cho phần thưởng ít nhất $1$.

Khi bổ đề áp dụng, $\lvert G_t\rvert\le R_{\max}(T-t)$ có mọi mômen hữu hạn. Chứng minh Mệnh đề 05.4 dùng chặn của $\lvert G_t\rvert$ để đổi thứ tự tổng và kỳ vọng; thay chặn đó bằng $\mathbb E[R_{\max}T]<\infty$, kết luận giữ nguyên, với Bổ đề 03.2(b) được thay bằng phiên bản cho lượt kết thúc chắc chắn (Bertsekas và Tsitsiklis 1996, chương 2). Định lý 05.12 và 05.13 cũng giữ nguyên, vì phương sai $\sigma^2(s)\le R_{\max}^2\mathbb E[T^2]$ hữu hạn.

Với $\gamma=1$, $T_\pi$ không còn co với hệ số $\gamma$, và lập luận hội tụ của TD(0) cần một thay thế. Dưới giả thiết của Bổ đề 05.29, $m$ lần áp dụng $T_\pi$ co: $(T_\pi^mV-T_\pi^mW)(s)=\sum_{s'\in\mathcal S}P_\pi^m(s'\mid s)\,[V(s')-W(s')]$, và tổng các trọng số $P_\pi^m(s'\mid s)$ trên trạng thái không kết thúc là xác suất lượt chưa kết thúc sau $m$ bước, không quá $1-\varrho$. Do đó $\lVert T_\pi^mV-T_\pi^mW\rVert_\infty\le(1-\varrho)\lVert V-W\rVert_\infty$, và theo Định lý 04.4 áp dụng cho $T_\pi^m$, $v_\pi$ là điểm bất động duy nhất của $T_\pi$. Trên xe đua với $\gamma=1$, hai hàng của $P_\pi^2$ có tổng $\tfrac78$ và $\tfrac38$, và phương trình $v=r_\pi+P_\pi v$ cho $v_{\pi_{\mathrm{deu}}}=(0;-6)$.

### Điều kiện bước học: trực tuyến và theo lô

**Xấp xỉ ngẫu nhiên cho một trạng thái.** Xét một trạng thái nhận các mẫu độc lập $Y_1,Y_2,\dots$ có kỳ vọng $\theta$ và phương sai $\sigma^2$, với quy tắc $V_n=V_{n-1}+\alpha_n(Y_n-V_{n-1})$, $\alpha_n\in(0,1]$. Đặt $e_n=V_n-\theta$ và $\xi_n=Y_n-\theta$:

$$
e_n=(1-\alpha_n)e_{n-1}+\alpha_n\xi_n .
$$

$\xi_n$ có kỳ vọng $0$ và độc lập với $e_{n-1}$, nên $u_n=\mathbb E[e_n^2]$ thỏa $u_n=(1-\alpha_n)^2u_{n-1}+\alpha_n^2\sigma^2\le(1-\alpha_n)u_{n-1}+\alpha_n\cdot\alpha_n\sigma^2$.

- **Bước học tiến về $0$ và tổng vô hạn cho hội tụ bình phương trung bình.** Cho $\varepsilon>0$; khi $n$ đủ lớn, $\alpha_n\sigma^2\le\varepsilon$, và $u_n-\varepsilon\le(1-\alpha_n)(u_{n-1}-\varepsilon)$. Lặp lại, $u_n-\varepsilon$ không vượt quá tích $\prod(1-\alpha_i)$ nhân một hằng số, và tích đó tiến về $0$ vì $\sum\alpha_i=\infty$. Vậy $\limsup u_n\le\varepsilon$ với mọi $\varepsilon$, tức $u_n\to0$.
- **Tổng bình phương hữu hạn cho hội tụ hầu chắc chắn.** Phần nhiễu $\sum_i\alpha_i\xi_i$ là tổng các biến độc lập có tổng phương sai $\sigma^2\sum\alpha_i^2<\infty$, nên hội tụ hầu chắc chắn; điều kiện này cùng $\sum\alpha_n=\infty$ là điều kiện Robbins–Monro. Bước từ chuỗi nhiễu hội tụ tới $e_n\to0$ hầu chắc chắn là định lý Robbins–Monro, được dẫn ở đây mà không chứng minh (Sutton và Barto 2018, §2.5, tr. 33). Lịch $\alpha_n=c\,n^{-\kappa}$ với $\tfrac12<\kappa\le1$ thỏa cả hai điều kiện (Szepesvári 2010, §3.1.1, tr. 20).
- **Bước hằng.** $u_n\to\tfrac{\alpha\sigma^2}{2-\alpha}$, nghiệm của $u=(1-\alpha)^2u+\alpha^2\sigma^2$: sai số bình phương trung bình không tiến về $0$ mà dừng ở mức tỉ lệ $\alpha$.

Ở TD(0), mẫu $Y_n$ đọc bảng đang học, nên kỳ vọng của nó dịch chuyển theo $V$. Theo Mệnh đề 05.20, phần trung bình của mỗi bước là $\alpha_n[(T_\pi V)(s)-V(s)]$, và tính co của $T_\pi$ đẩy bảng về điểm bất động $v_\pi$; phần nhiễu được xử lý như trên. Chứng minh đầy đủ cho nhiều trạng thái cập nhật không đồng bộ có ở Bertsekas và Tsitsiklis (1996, chương 4).

**Bước học theo lô.** Mệnh đề 05.27 cần $\alpha n(s)\le1$ ở mọi $s$; điều kiện đó đủ nhưng không cần. Với $\Lambda$, $u$, $C$ của Nhận xét 05.28, một lượt quét TD là $V\mapsto V+\alpha(u-CV)$. Lượt quét hội tụ từ mọi $V_0$ khi và chỉ khi mọi trị riêng $\mu$ của $I-\alpha C$ có $\lvert\mu\rvert<1$. Theo định lý Gershgorin, mọi trị riêng $\lambda$ của $C$ có phần thực ít nhất $\min_sn(s)(1-\gamma)>0$, nên điều kiện đúng với mọi $\alpha$ đủ nhỏ. Trên hai lượt của xe đua, $C$ có hai trị riêng thực $\approx4{,}151$ và $2{,}349$, nên lượt quét hội tụ khi và chỉ khi $0<\alpha<2/4{,}151\approx0{,}482$. Ma trận $I-\alpha C$ có các trị riêng $0{,}481$ và $0{,}706$ khi $\alpha=\tfrac18$, $-0{,}038$ và $0{,}413$ khi $\alpha=\tfrac14$, nên $\alpha=\tfrac14$ hội tụ dù $\alpha n(\mathrm M)=1$ ở biên của Mệnh đề 05.27; khi $\alpha=\tfrac12$, trị riêng $-1{,}076$ có trị tuyệt đối lớn hơn $1$ và lượt quét phân kỳ.

### TD $n$ bước

Mệnh đề 05.17 viết sai lệch Monte Carlo thành tổng mọi sai số TD của phần lượt còn lại; TD(0) dùng sai số đầu tiên. Giữa hai đầu là **lợi tức $n$ bước** (n-step return)

$$
G_{t:t+n}=R_{t+1}+\gamma R_{t+2}+\dots+\gamma^{n-1}R_{t+n}+\gamma^nV(S_{t+n}),
$$

với $G_{t:t+n}=G_t$ khi $t+n\ge T$. Với $n=1$ đây là mục tiêu TD; với $n\ge T-t$ là mục tiêu Monte Carlo. TD $n$ bước dùng $G_{t:t+n}$ làm mục tiêu trong (2.1) và cập nhật $V(S_t)$ ở bước $t+n$.

Lặp lại chứng minh Mệnh đề 05.20 qua $n$ bước, với bảng $V$ cố định: $\mathbb E_\pi[G_{t:t+n}\mid S_t=s]=(T_\pi^nV)(s)$, nên độ chệch có trị tuyệt đối không quá $\gamma^n\lVert V-v_\pi\rVert_\infty$. Đây là tính chất giảm sai số (error reduction property; Sutton và Barto 2018, §7.1, tr. 144). Chặn của độ chệch giảm theo $n$, còn phương sai của mục tiêu chứa thêm $n-1$ phần thưởng ngẫu nhiên. Chính độ chệch không nhất thiết giảm đều: trên xe đua với $V=(0;0)$, độ chệch tại Mát là $-\gamma^n\,\mathbb E[v_\pi(S_n)\mid S_0=\mathrm M]$, bằng $\tfrac3{34}$ khi $n=1$, $\tfrac3{34}$ khi $n=2$ và $\tfrac{45}{1088}\approx0{,}041$ khi $n=3$, trong khi chặn $\gamma^n\cdot\tfrac{84}{17}$ là $2{,}47$, $1{,}24$ và $0{,}62$.

Trên lượt 1 với $V=(0;0)$ và $n=2$: $G_{0:2}=2+\tfrac12\cdot1+\tfrac14V(\mathrm M)=\tfrac52$, $G_{1:3}=1+\tfrac12\cdot2+\tfrac14V(\mathrm N)=2$, $G_{2:4}=G_2=-3$, $G_{3:5}=G_3=-10$. Notebook thực hành có hàm `n_step_td_prediction` ở mục gợi mở để so sánh nhiều giá trị $n$ trên Lunar Lander.

## Hướng dẫn đọc thêm và tài liệu tham khảo

- Sutton, R. S., và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press: §2.4–2.5 (tr. 30–33) cho trung bình gia tăng, bước học hằng và điều kiện (2.7) của Robbins–Monro; §5.1 (tr. 92–95) cho Monte Carlo lần ghé đầu tiên và mọi lần ghé; Bài tập 5.5 (tr. 105) cho ví dụ một trạng thái của Nhận xét 05.14; §6.1 (tr. 119–121) cho mục tiêu TD, sai số TD và Bài tập 6.1; §6.2 (tr. 124–126) cho hội tụ của TD(0) và so sánh với Monte Carlo; §6.3 (tr. 126–128) cho cập nhật theo lô, Ví dụ 6.4 và ước lượng tương đương chắc chắn; §7.1 (tr. 142–145) cho TD $n$ bước; §16.1 (tr. 421–424) cho TD-Gammon; §16.6 (tr. 445–446) cho mạng giá trị của AlphaGo.
- Szepesvári, C. (2010), *Algorithms for Reinforcement Learning*, Morgan & Claypool: §3.1.1 (tr. 18–21) cho TD(0) dạng bảng, điều kiện bước học và bước hằng; §3.1.2 (tr. 21–23) cho Monte Carlo mọi lần ghé và so sánh với TD(0).
- Bertsekas, D. P., và Tsitsiklis, J. N. (1996), *Neuro-Dynamic Programming*, Athena Scientific, chương 2 và 4–5: chính sách kết thúc chắc chắn, xấp xỉ ngẫu nhiên, chứng minh hội tụ của Monte Carlo và TD trên bảng.
- Dayan, P. (1992), The convergence of TD($\lambda$) for general $\lambda$, *Machine Learning* 8(3–4), 341–362; Jaakkola, T., Jordan, M. I., và Singh, S. P. (1994), On the convergence of stochastic iterative dynamic programming algorithms, *Neural Computation* 6(6), 1185–1201; Tsitsiklis, J. N. (1994), Asynchronous stochastic approximation and Q-learning, *Machine Learning* 16(3), 185–202: hội tụ với xác suất $1$ của TD dạng bảng (Định lý 05.23).
- Singh, S. P., và Sutton, R. S. (1996), Reinforcement learning with replacing eligibility traces, *Machine Learning* 22(1–3), 123–158: so sánh Monte Carlo lần ghé đầu tiên và mọi lần ghé.
- Silver, D., và cộng sự (2017), Mastering the game of Go without human knowledge, *Nature* 550, 354–359: hàm mất mát của đầu giá trị, phương trình 1.
- Tesauro, G. (1995), Temporal difference learning and TD-Gammon, *Communications of the ACM* 38(3), 58–68.
- Klein, D. và Abbeel, P. (bài giảng trực tuyến), *CS188: Introduction to Artificial Intelligence*, University of California, Berkeley: xe đua ở Ví dụ 05.1.
- Bài giảng gốc của học phần (2025–2026), *Dự đoán phi mô hình: Monte Carlo và Temporal Difference*, Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội: bài toán dự đoán, Monte Carlo, TD(0), độ chệch và phương sai, cập nhật theo lô.
- Notebook thực hành Bài 05, `thuc-hanh-lunarlander-du-doan-phi-mo-hinh.ipynb`, một lần chạy đã nhúng: Tình huống 05.1 và 05.2.
- Giáo trình *Học máy thống kê*, chương Học tăng cường: thuật ngữ tiếng Việt và ký hiệu $V^\pi$.
