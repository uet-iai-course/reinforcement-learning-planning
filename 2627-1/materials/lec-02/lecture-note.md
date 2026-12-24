# Bài 02 — Giao diện tác tử–môi trường

Một chiếc xe đua có thể chạy mãi, và người lái có thể chỉ thấy một đèn báo quá nhiệt. Câu hỏi trung tâm: một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định? Câu trả lời dùng năm đối tượng:

- mẫu chuyển và quỹ đạo, ghi từng bước của tương tác;
- tính Markov và hàm động lực, cho biết khi nào thông tin hiện tại đủ để dự báo bước sau;
- lợi tức chiết khấu, một con số hữu hạn cho mỗi quỹ đạo;
- chính sách cùng hai hàm giá trị $v_\pi$, $q_\pi$;
- phần thưởng như đặc tả của mục tiêu.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Đặc tả một bài toán ra quyết định bằng mẫu chuyển, quỹ đạo và ranh giới tác tử–môi trường; phân biệt trạng thái kết thúc với việc cắt lượt.
2. Kiểm tra một biểu diễn tính từ lịch sử có tính Markov hay không; giải thích vì sao lịch sử luôn có tính chất này còn quan sát một phần có thể không.
3. Viết hàm động lực $p(s',r\mid s,a)$ của một quá trình quyết định Markov hữu hạn và suy ra $p(s'\mid s,a)$, $r(s,a)$.
4. Tính lợi tức chiết khấu bằng hệ thức truy hồi; giải thích vai trò của hệ số chiết khấu trong nhiệm vụ theo lượt và nhiệm vụ tiếp diễn.
5. Định nghĩa chính sách trên trạng thái, $v_\pi$ và $q_\pi$; tính chúng trên một môi trường nhỏ bằng tính tuyến tính của kỳ vọng; phân biệt dự đoán với điều khiển.
6. Phân tích một cách đặt phần thưởng có làm lệch mục tiêu hay không: cộng hằng số, thưởng mục tiêu phụ, định hình theo thế năng.

## Kiến thức tiên quyết

Số hiệu `01.k` chỉ ghi chú Bài 01, `02.k` chỉ ghi chú này.

- **Kỳ vọng và chuỗi hình học.** Kỳ vọng tuyến tính: $\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$, $\mathbb E[\beta X]=\beta\,\mathbb E[X]$. Với $0\le\gamma<1$, $\sum_{k=0}^{\infty}\gamma^k=\frac1{1-\gamma}$ và $\sum_{k=1}^{\infty}\gamma^k=\frac{\gamma}{1-\gamma}$. Nếu $\lvert Y_k\rvert\le M$ với mọi $k$ thì $\mathbb E\bigl[\sum_{k\ge0}\gamma^kY_k\bigr]=\sum_{k\ge0}\gamma^k\,\mathbb E[Y_k]$, vì chuỗi bị chặn bởi $\sum_k\gamma^kM$.
- **Tác tử, môi trường, vòng tương tác** (Định nghĩa 01.2). Ở mỗi bước $t$, tác tử nhận quan sát $O_t$ và chọn hành động $A_t$; môi trường, gồm mọi thứ ngoài tác tử, trả phần thưởng $R_{t+1}$ và quan sát $O_{t+1}$.
- **Trạng thái, quan sát, lịch sử** (Định nghĩa 01.3). Trạng thái $S_t$ mô tả cấu hình của môi trường mà luật của môi trường dùng tới: biết $S_t$ và $A_t$ thì xác định được phân phối của $R_{t+1}$ và $S_{t+1}$, không cần phần còn lại của lịch sử. Quan sát $O_t$ là một hàm, có thể ngẫu nhiên, của $S_t$; khi $O_t=S_t$ ở mọi bước, tác tử quan sát đầy đủ. Lịch sử là $H_t=(O_0,A_0,R_1,O_1,\dots,A_{t-1},R_t,O_t)$. Tập hành động hợp lệ ở $s$ là $\mathcal A(s)$.
- **Lượt và lợi tức** (Định nghĩa 01.7, 01.8, Mệnh đề 01.9). Một lượt kết thúc ở thời điểm $T\le L$, khi môi trường vào trạng thái kết thúc hoặc khi đã thực hiện $L$ hành động, gọi là cắt lượt; lợi tức $G_t=R_{t+1}+\dots+R_T$ thỏa $G_t=R_{t+1}+G_{t+1}$, $G_T=0$.
- **Giả thuyết phần thưởng và bài toán Tic-tac-toe** (Nhận xét 01.10, Định nghĩa 01.11). Mọi mục tiêu được giả thiết là mô tả được bằng việc làm lớn nhất kỳ vọng của tổng phần thưởng; mỗi cách chọn các con số định nghĩa một bài toán khác. Trong Tic-tac-toe, X nhận $1$ ở chuyển thắng và $0$ ở mọi chuyển khác, và đi nhiều nhất năm nước.
- **Chính sách, giá trị, phân tích một bước** (Định nghĩa 01.12, 01.13, Mệnh đề 01.14, 01.16). Chính sách $\pi(a\mid h)$ là một phân phối trên các hành động hợp lệ cho mỗi lịch sử $h$; chính sách tất định dồn toàn bộ xác suất vào một hành động. Giá trị là $v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$. Khi X quan sát đầy đủ và cả O lẫn chính sách của X chỉ dựa vào thế cờ, giá trị ghi được theo thế cờ $s$ (Mệnh đề 01.14); kỳ vọng của lợi tức khi đánh $a$ ở $s$ rồi theo $\pi$ là $\mathbb E[R_{t+1}+v_\pi(S_{t+1})\mid S_t=s,A_t=a]$ (Mệnh đề 01.16).
- **Mô hình** (Định nghĩa 01.18). Mô hình của môi trường là một mô tả, do người thiết kế cho hoặc tác tử học, dự báo trạng thái kế tiếp và phần thưởng kế tiếp khi biết trạng thái và hành động.

**Câu hỏi ôn nhanh.**

1. Tính $\sum_{k=1}^{\infty}\bigl(\tfrac12\bigr)^k$ và $1{,}5\sum_{k=2}^{\infty}\bigl(\tfrac12\bigr)^k$.
2. Biến ngẫu nhiên $Y$ bằng $2$ hoặc $1$, mỗi giá trị với xác suất $\tfrac12$. Tính $\mathbb E[3+\tfrac12Y]$.
3. Một lượt có $T=3$ và $(R_1,R_2,R_3)=(1,2,-10)$. Tính $G_2$, $G_1$, $G_0$ theo Mệnh đề 01.9.

::: solution Lời giải câu hỏi ôn nhanh
1. $\sum_{k\ge1}2^{-k}=\frac{1/2}{1-1/2}=1$. Tổng từ $k=2$ bằng $1-\tfrac12=\tfrac12$, nên biểu thức thứ hai bằng $0{,}75$.
2. $\mathbb E[Y]=1{,}5$, nên theo tính tuyến tính $\mathbb E[3+\tfrac12Y]=3+0{,}75=3{,}75$.
3. $G_3=0$; $G_2=-10$; $G_1=2+(-10)=-8$; $G_0=1+(-8)=-7$.
:::

## Bảng ký hiệu

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $t$, $T$ | bước; thời điểm kết thúc lượt | $t\in\{0,1,2,\dots\}$; $T$ nguyên dương hoặc $T=\infty$ |
| $\mathcal S$, $\mathcal S^+$ | tập trạng thái không kết thúc; thêm các trạng thái kết thúc | tập hữu hạn |
| $\mathcal A(s)$, $\mathcal R$ | tập hành động hợp lệ ở $s$; tập giá trị phần thưởng | tập hữu hạn |
| $S_t$, $A_t$, $R_{t+1}$ | trạng thái, hành động ở bước $t$; phần thưởng của chuyển từ $t$ sang $t+1$ | biến ngẫu nhiên |
| $O_t$, $H_t$ | quan sát; lịch sử đến bước $t$ | biến ngẫu nhiên; dãy hữu hạn |
| $X_t=f(H_t)$ | biểu diễn do tác tử tính từ lịch sử | phần tử của tập $\mathcal X$ |
| $p(s',r\mid s,a)$ | hàm động lực của môi trường | xác suất |
| $p(s'\mid s,a)$, $r(s,a)$ | xác suất chuyển trạng thái; phần thưởng kỳ vọng một bước | $[0,1]$; $\mathbb R$ |
| $\gamma$, $G_t$ | hệ số chiết khấu; lợi tức từ bước $t$ | $[0,1]$; biến ngẫu nhiên thực |
| $R_{\max}$ | chặn của $\lvert R_{t+1}\rvert$ | số thực không âm |
| $\pi(a\mid s)$ | chính sách trên trạng thái | phân phối trên $\mathcal A(s)$ |
| $v_\pi(s)$, $q_\pi(s,a)$ | giá trị trạng thái, giá trị hành động dưới $\pi$ | $\mathbb R$ |
| $b$, $c$ | hằng số cộng vào mọi phần thưởng; chi phí mỗi bước | $\mathbb R$; $c\ge0$ |
| $\Phi$, $F$ | hàm thế năng; phần thưởng định hình | $\Phi:\mathcal S^+\to\mathbb R$ |

$\mathbb E_\pi$ là kỳ vọng khi hành động theo $\pi$ và phản hồi theo hàm động lực. Tên trạng thái và hành động viết chữ đứng: $\mathrm M$ (Mát), $\mathrm N$ (Nóng), $\mathrm Q$ (Quá nhiệt), $\mathrm{ch}$ (chậm), $\mathrm{nh}$ (nhanh). Giáo trình *Học máy thống kê* ghi quá trình quyết định Markov là $\langle S,A,T,R,\gamma\rangle$, có cả hệ số chiết khấu; ở đó $T(s,a,s')$ là $p(s'\mid s,a)$, không phải thời điểm kết thúc, và $V^\pi$ là $v_\pi$.

<!-- note-topic-id: lec-02-topic-01 -->
## 1. Bài toán đặc tả tương tác

Ở Bài 01, giá trị của một thế cờ Tic-tac-toe là kỳ vọng của lợi tức $G_t=R_{t+1}+\dots+R_T$ (Định nghĩa 01.8, 01.13), và Mệnh đề 01.14 cho phép ghi giá trị đó theo thế cờ hiện tại. Phép tính dựa vào hai điều kiện của ván cờ: X thấy cả bàn cờ, và ván dừng sau tối đa năm nước của X, nên tổng chỉ có hữu hạn số hạng. Một chiếc xe đua phá cả hai điều kiện. Người lái có thể chỉ thấy một đèn báo, và nếu xe không quá nhiệt thì nó chạy mãi: lái chậm ở mọi bước, xe nhận phần thưởng $1$ mỗi bước, nên sau $n$ bước tổng phần thưởng là $n$, không dừng ở một con số nào.

Để mỗi cách lái xe có một giá trị, chúng ta cần bốn việc:

- ghi một bước của tương tác với chỉ số thời gian thống nhất, và ghi nơi tương tác dừng;
- biết khi nào thông tin hiện tại đủ để dự báo bước sau, rồi viết luật của môi trường thành một bảng;
- gộp một dãy phần thưởng có thể vô hạn thành một số hữu hạn;
- lấy kỳ vọng của số đó dưới một cách lái cố định, và kiểm tra rằng phần thưởng đo đúng điều người thiết kế muốn.

![Bốn khối nối bằng mũi tên từ trái sang phải. Khối 1, bài toán mô tả một tương tác, ghi xe đua và ứng dụng. Khối 2, mẫu chuyển và tính Markov, ghi quỹ đạo, ranh giới, hàm động lực. Khối 3, lợi tức và giá trị, ghi hệ số chiết khấu, giá trị trạng thái, giá trị hành động. Khối 4, phần thưởng đúng ý, ghi cộng hằng số, định hình theo thế năng.](img/lec-02/chapter-structure.svg)

Khối đầu là bài toán; ba khối sau chứa bốn việc trên. Mũi tên chỉ thứ tự phụ thuộc: lợi tức cần các phần thưởng được ghi đúng chỉ số, giá trị cần một mô tả môi trường đủ để tính xác suất của mỗi quỹ đạo, và câu hỏi về phần thưởng chỉ đặt được khi đã có giá trị để so sánh.

### 1.1 Từ ván cờ đến xe đua

| Tiêu chí | Tic-tac-toe (Định nghĩa 01.11) | Xe đua |
|---|---|---|
| Tác tử thấy gì | cả bàn cờ | mức nhiệt, hoặc chỉ một đèn báo |
| Lượt dừng khi nào | sau tối đa năm nước của X | khi xe quá nhiệt; có thể không bao giờ |
| Phần thưởng | $1$ ở chuyển thắng, $0$ ở mọi chuyển khác | $1$, $2$ hoặc $-10$ ở mọi bước |

::: example Ví dụ 02.1 (Xe đua ba trạng thái; Klein và Abbeel, CS188)
**Trạng thái.** Xe ở một trong ba mức nhiệt: Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$). Lượt bắt đầu ở $\mathrm M$. Khi xe vào $\mathrm Q$, lượt kết thúc.

**Hành động.** Ở $\mathrm M$ và $\mathrm N$, người lái chọn chậm ($\mathrm{ch}$) hoặc nhanh ($\mathrm{nh}$).

**Luật của môi trường.**

| Trạng thái | Hành động | Trạng thái kế | Phần thưởng | Xác suất |
|---|---|---|---:|---:|
| $\mathrm M$ | chậm | $\mathrm M$ | $1$ | $1$ |
| $\mathrm M$ | nhanh | $\mathrm M$ | $2$ | $\tfrac12$ |
| $\mathrm M$ | nhanh | $\mathrm N$ | $2$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm M$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm N$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | nhanh | $\mathrm Q$ | $-10$ | $1$ |

**Đọc bảng.** Lái nhanh cho phần thưởng $2$ thay vì $1$, nhưng có thể đưa xe tới Nóng, nơi lái nhanh làm xe quá nhiệt.
:::

![Đồ thị chuyển của xe đua. Ba nút Mát, Nóng, Quá nhiệt. Từ Mát: cạnh chậm quay về Mát, xác suất 1, phần thưởng 1; cạnh nhanh về Mát xác suất một nửa và sang Nóng xác suất một nửa, phần thưởng 2. Từ Nóng: cạnh chậm về Mát xác suất một nửa và ở lại Nóng xác suất một nửa, phần thưởng 1; cạnh nhanh sang Quá nhiệt, xác suất 1, phần thưởng âm 10. Quá nhiệt là trạng thái kết thúc.](img/lec-02/racing-mdp.svg)

Mỗi cạnh của đồ thị là một dòng của bảng trong Ví dụ 02.1, ghi hành động, xác suất và phần thưởng. Đồ thị không có cạnh nào ra khỏi Quá nhiệt, vì lượt kết thúc ở đó.

### 1.2 Ứng dụng

Cùng việc đặc tả xuất hiện trong các bài toán và công cụ sau.

- **Quản lý tồn kho** (Szepesvári 2010, §2.2, Ví dụ 1). Mỗi tối, người quản lý đặt hàng cho ngày mai; hàng về buổi sáng; nhu cầu trong ngày là ngẫu nhiên, độc lập giữa các ngày và cùng phân phối. Trạng thái là lượng hàng tồn buổi tối, từ $0$ tới sức chứa của kho. Hành động là lượng hàng đặt. Phần thưởng của một ngày là doanh thu bán hàng trừ chi phí đặt hàng và chi phí giữ hàng tồn. Lượng hàng tối mai chỉ phụ thuộc lượng hàng tối nay, lượng đặt và nhu cầu của ngày mai, và bài toán không có ngày cuối.
- **Môi trường mô phỏng.** Trong thư viện Gymnasium, hàm `step` nhận hành động và trả quan sát kế tiếp, phần thưởng và hai cờ dừng, `terminated` (vào trạng thái kết thúc) và `truncated` (bị cắt, thường do giới hạn số bước). Môi trường CartPole-v1 là bài toán giữ thăng bằng một cây sào trên xe đẩy: quan sát gồm vị trí, vận tốc của xe và góc, vận tốc góc của sào; hành động là đẩy trái hoặc phải; phần thưởng là $1$ mỗi bước; lượt bị cắt sau $500$ bước.
- **Trò chơi Atari.** Với DQN (deep Q-network) của Bài 01, quan sát là ảnh màn hình, hành động là một lệnh tay cầm, phần thưởng theo thay đổi điểm số. Một khung hình cho vị trí của các vật nhưng không cho hướng chuyển động, nên không đủ để dự báo khung kế tiếp.

**Câu hỏi tự kiểm tra.**

1. Người lái xe đua luôn nhanh. Mỗi lượt có kết thúc không, và lợi tức theo Định nghĩa 01.8 của một lượt có phải một số hữu hạn không?
2. Trong bài toán tồn kho, giả thiết nào cho phép dự báo lượng hàng tối mai chỉ từ lượng hàng tối nay và lượng đặt, không cần lượng hàng của những ngày trước?

::: solution Lời giải câu hỏi tự kiểm tra
1. Có. Ở Mát, mỗi bước xe ở lại với xác suất $\tfrac12$, nên xác suất ở lại Mát $k$ bước liền là $2^{-k}\to0$; từ Nóng, lái nhanh vào Quá nhiệt. Lượt dừng chắc chắn, nên lợi tức là tổng của hữu hạn số; số số hạng ngẫu nhiên, nên lợi tức là một biến ngẫu nhiên.
2. Nhu cầu của các ngày độc lập và cùng phân phối. Nếu nhu cầu ngày mai phụ thuộc nhu cầu hôm qua, chẳng hạn khi có mùa cao điểm, thì lượng hàng các ngày trước mang thêm thông tin cho dự báo.
:::

Bảng của Ví dụ 02.1 mô tả môi trường bằng lời và số, nhưng chưa ghi thứ tự các đại lượng trong một bước: hành động, phần thưởng và trạng thái kế đến lúc nào, và mang chỉ số nào.

<!-- note-topic-id: lec-02-topic-02 -->
## 2. Mẫu chuyển và ranh giới tác tử–môi trường

Ở bước đầu của một lượt, xe ở Mát và người lái chọn nhanh. Môi trường trả phần thưởng $2$ và, với xác suất $\tfrac12$, đưa xe sang Nóng.

### 2.1 Mẫu chuyển

![Vòng tương tác giữa người lái và xe. Tác tử, người lái, ở trạng thái S t bằng Mát, gửi hành động A t bằng nhanh sang môi trường. Môi trường, gồm xe và đường đua, trả về phần thưởng R t+1 bằng 2 và trạng thái S t+1 bằng Nóng.](img/lec-02/agent-environment-loop.svg)

Trên hình, phần thưởng và trạng thái mới đi cùng một mũi tên từ môi trường về tác tử, sau khi hành động đã được gửi đi. Vì vậy chúng mang chỉ số $t+1$: khi chọn $A_t$, tác tử chưa biết $R_{t+1}$.

::: definition Định nghĩa 02.1 (Mẫu chuyển)
Cho tập trạng thái không kết thúc $\mathcal S$, tập trạng thái $\mathcal S^+\supseteq\mathcal S$ gồm thêm các trạng thái kết thúc, tập hành động hợp lệ $\mathcal A(s)$ với mỗi $s\in\mathcal S$ và tập giá trị phần thưởng $\mathcal R\subset\mathbb R$. Ở bước $t$, môi trường ở trạng thái $S_t\in\mathcal S$, tác tử chọn hành động $A_t\in\mathcal A(S_t)$, rồi môi trường trả phần thưởng $R_{t+1}\in\mathcal R$ và trạng thái kế $S_{t+1}\in\mathcal S^+$. Bộ bốn
$$
(S_t,\ A_t,\ R_{t+1},\ S_{t+1})
$$
là một **mẫu chuyển** (transition) từ bước $t$ sang bước $t+1$.
:::

Bước đầu của xe cho mẫu chuyển $(S_0,A_0,R_1,S_1)=(\mathrm M,\mathrm{nh},2,\mathrm N)$. Mẫu chuyển ghi chuyển từ bước $t$ sang bước $t+1$ của Định nghĩa 01.7 cùng trạng thái ở hai đầu. Khi tác tử không quan sát trạng thái, dữ liệu nó ghi được là $(O_t,A_t,R_{t+1},O_{t+1})$; mẫu chuyển của Định nghĩa 02.1 vẫn là cách môi trường vận hành, kể cả khi tác tử không thấy $S_t$.

Khi nối các mẫu chuyển của những bước liên tiếp, trạng thái kế của bước này là trạng thái đầu của bước sau.

::: example Ví dụ 02.2 (Một chuỗi bốn bước của xe đua)
**Dữ kiện.** Luật của xe đua theo Ví dụ 02.1, viết theo cặp (trạng thái, hành động):

- Mát, chậm: xe ở lại Mát, phần thưởng $1$;
- Mát, nhanh: xe ở lại Mát hoặc sang Nóng, mỗi khả năng có xác suất $\tfrac12$, phần thưởng $2$;
- Nóng, chậm: xe về Mát hoặc ở lại Nóng, mỗi khả năng có xác suất $\tfrac12$, phần thưởng $1$;
- Nóng, nhanh: xe vào Quá nhiệt, phần thưởng $-10$.

Người lái chọn nhanh, chậm, nhanh, nhanh.

**Ghi từng bước.**

| $t$ | $S_t$ | $A_t$ | $R_{t+1}$ | $S_{t+1}$ | xác suất của chuyển |
|---:|---|---|---:|---|---:|
| $0$ | $\mathrm M$ | $\mathrm{nh}$ | $2$ | $\mathrm N$ | $\tfrac12$ |
| $1$ | $\mathrm N$ | $\mathrm{ch}$ | $1$ | $\mathrm M$ | $\tfrac12$ |
| $2$ | $\mathrm M$ | $\mathrm{nh}$ | $2$ | $\mathrm N$ | $\tfrac12$ |
| $3$ | $\mathrm N$ | $\mathrm{nh}$ | $-10$ | $\mathrm Q$ | $1$ |

**Kết quả.** Xe vào Quá nhiệt sau bốn hành động. Với dãy hành động đã cho, môi trường sinh đúng dãy trạng thái này với xác suất $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$.
:::

### 2.2 Ranh giới tác tử–môi trường

Trong xe đua có ba đối tượng vật lý: người lái, chiếc xe và đường đua. Động cơ nóng lên theo cách lái, nhưng người lái không đặt được nhiệt độ của động cơ.

![Ba vòng lồng nhau. Vòng trong cùng là người lái, chọn chậm hoặc nhanh. Vòng giữa là chiếc xe, gồm động cơ và đồng hồ nhiệt. Vòng ngoài là đường đua. Đường ranh giới tác tử–môi trường bao quanh vòng người lái; luật tính phần thưởng đặt ở phía môi trường.](img/lec-02/agent-boundary.svg)

Đường ranh giới bao sát vòng người lái: xe, đồng hồ nhiệt, đường đua và luật tính phần thưởng đều nằm phía môi trường.

::: remark Nhận xét 02.2 (Ranh giới tác tử–môi trường)
Mọi thứ tác tử không thay đổi tùy ý được thuộc môi trường. Luật tính phần thưởng luôn thuộc môi trường, vì nó định nghĩa nhiệm vụ của tác tử; tác tử có thể biết toàn bộ luật này mà không sửa được nó. Ranh giới thường nằm gần tác tử hơn ranh giới thân thể: động cơ, khớp nối và cảm biến của một robot thuộc môi trường.
:::

Trong xe đua, tác tử là phần ra quyết định chậm hay nhanh. Cùng một chiếc xe có thể được mô tả với ranh giới ở chỗ khác: nếu hành động là lực đạp lên bàn đạp ga, cơ chế biến lực đạp thành tốc độ thuộc môi trường; nếu hành động là lệnh "chậm" hay "nhanh", bàn đạp cũng thuộc môi trường. Ranh giới được chốt khi đã chọn trạng thái, hành động và phần thưởng của bài toán.

<!-- note-topic-id: lec-02-topic-03 -->
### 2.3 Quỹ đạo, kết thúc và cắt lượt

Chuỗi của Ví dụ 02.2 dừng vì xe vào Quá nhiệt. Một chương trình mô phỏng xe đua còn có thể dừng lượt sau $100$ bước, khi xe vẫn ở Mát hay Nóng. Hai cách dừng này khác nhau: ở cách thứ nhất, môi trường không còn bước nào; ở cách thứ hai, xe vẫn đua được nhưng chương trình không chạy tiếp.

Nhắc lại: Định nghĩa 01.7 gọi việc dừng sau $L$ hành động là cắt lượt và tính nó là một cách lượt kết thúc, với $T\le L$.

::: definition Định nghĩa 02.3 (Quỹ đạo, kết thúc, cắt lượt, nhiệm vụ theo lượt và tiếp diễn)
**Quỹ đạo** (trajectory) là dãy các mẫu chuyển nối tiếp nhau, viết gọn là
$$
S_0,\ A_0,\ R_1,\ S_1,\ A_1,\ R_2,\ S_2,\ \dots
$$
**Kết thúc.** Nếu có bước đầu tiên $T$ mà $S_T$ là trạng thái kết thúc, quỹ đạo dừng ở $S_T$ và hữu hạn; $T$ gọi là thời điểm kết thúc. Nếu không có bước như vậy, quỹ đạo vô hạn và ta viết $T=\infty$.

**Cắt lượt** (truncation). Chương trình chạy tương tác dừng ở bước $L$ đặt trước, khi $S_L$ còn là trạng thái không kết thúc. Phần quỹ đạo sau bước $L$ vẫn được luật của môi trường xác định nhưng không được quan sát.

**Hai loại nhiệm vụ.** Nhiệm vụ là **theo lượt** (episodic task) nếu với mọi chính sách, quỹ đạo kết thúc với xác suất $1$; nếu không, nhiệm vụ là **tiếp diễn** (continuing task).
:::

Dãy của Ví dụ 02.2 là một quỹ đạo hữu hạn với $T=4$. Tic-tac-toe là nhiệm vụ theo lượt, vì X đi nhiều nhất năm nước. Xe đua là nhiệm vụ tiếp diễn: người lái luôn chậm không bao giờ đưa xe vào Quá nhiệt, dù môi trường có trạng thái kết thúc. Ở bài toán tồn kho, quỹ đạo nào cũng vô hạn.

![Hai dòng thời gian. Dòng trên: các bước 0, 1, 2, 3 rồi xe vào Quá nhiệt ở bước 4, ghi kết thúc, không còn bước nào. Dòng dưới: các bước 0 tới 100, xe ở Mát hoặc Nóng tại bước 100, chương trình dừng, ghi cắt lượt; phần sau bước 100 vẽ nét đứt, chưa quan sát.](img/lec-02/termination-truncation.svg)

Hình đặt hai cách dừng cạnh nhau. Ở dòng trên, sau bước $4$ không còn phần thưởng nào. Ở dòng dưới, nét đứt sau bước $100$ là các phần thưởng mà xe vẫn nhận nếu đua tiếp; coi bước $100$ là kết thúc tức là đặt các phần thưởng đó bằng $0$.

Robot dọn dãy bốn ô của Ví dụ 01.2, với rác ở ô 4, dừng sau $L=5$ hành động; Bài 01 gọi việc dừng này là cắt lượt, vì giới hạn do người thiết kế đặt. Khi số hành động còn lại được đưa vào trạng thái, luật của môi trường kết thúc lượt ở mọi trạng thái có số hành động còn lại bằng $0$, và cắt lượt trở thành kết thúc theo Định nghĩa 02.3.

**Câu hỏi tự kiểm tra.**

1. Chương trình mô phỏng dừng xe ở bước $100$ khi xe đang ở Nóng. Bước $100$ là kết thúc hay cắt lượt, và vì sao?
2. Một nhóm lập trình muốn tác tử nhận thêm phần thưởng khi lái êm, nên cho tác tử tự chỉnh hệ số của phần thưởng này trong lúc học. Cách làm này trái với điều gì trong Nhận xét 02.2, và tác tử có thể làm gì với quyền đó?
3. Nếu chương trình cắt lượt ở $L=3$, quỹ đạo của Ví dụ 02.2 dừng ở trạng thái nào? Quỹ đạo đó có thời điểm kết thúc $T\le3$ không?

::: solution Lời giải câu hỏi tự kiểm tra
1. Cắt lượt. Nóng là trạng thái không kết thúc; luật của môi trường vẫn cho các bước sau, chỉ chương trình không chạy tiếp.
2. Luật tính phần thưởng phải nằm ngoài tác tử vì nó định nghĩa nhiệm vụ. Có quyền chỉnh hệ số, tác tử có thể tăng hệ số đó để nhận nhiều phần thưởng hơn mà không lái tốt hơn.
3. Quỹ đạo dừng ở $S_3=\mathrm N$. Nóng không phải trạng thái kết thúc, nên không có $T\le3$: lượt bị cắt, còn xe chỉ vào Quá nhiệt ở bước $4$.
:::

Quỹ đạo ghi lại mọi thứ đã xảy ra. Nó chưa cho biết tác tử cần giữ phần nào của quá khứ để dự báo bước sau, khi tác tử chỉ thấy một phần của trạng thái.

<!-- note-topic-id: lec-02-topic-04 -->
## 3. Tính Markov và quá trình quyết định Markov hữu hạn

Giả sử người lái không có đồng hồ nhiệt mà chỉ có một đèn báo: đèn tắt khi xe ở Mát hay Nóng, sáng khi xe quá nhiệt. Người lái vẫn nhận phần thưởng của mỗi bước.

### 3.1 Khi quan sát không đủ để dự báo

Ta viết quan sát là $O_t=0$ khi đèn tắt và $O_t=1$ khi đèn sáng.

::: example Ví dụ 02.3 (Đèn báo không đủ để dự báo)
**Dữ kiện.** Luật của chiếc xe: từ Mát, chậm giữ Mát với phần thưởng $1$, nhanh cho $2$ và sang Mát hoặc Nóng, mỗi trạng thái với xác suất $\tfrac12$; từ Nóng, chậm cho $1$ và sang Mát hoặc Nóng, mỗi trạng thái với xác suất $\tfrac12$, nhanh cho $-10$ và vào Quá nhiệt. Lượt bắt đầu ở Mát. Quan sát $O_t=0$ ở Mát và Nóng, $O_t=1$ ở Quá nhiệt.

**Đầu lượt.** Lịch sử là $H_0=(0)$. Người lái biết $S_0=\mathrm M$ vì mọi lượt bắt đầu ở Mát; đèn tắt không cho biết điều này, vì đèn cũng tắt ở Nóng. Từ Mát, lái nhanh không làm xe quá nhiệt, nên
$$
\Pr(O_1=1\mid H_0=(0),\ A_0=\mathrm{nh})=0 .
$$

**Sau một bước chậm.** Lịch sử $H_1=(0,\mathrm{ch},1,0)$: từ Mát, lái chậm giữ Mát, nên $S_1=\mathrm M$ chắc chắn và $\Pr(O_2=1\mid H_1,A_1=\mathrm{nh})=0$.

**Sau một bước nhanh.** Lịch sử $H_1=(0,\mathrm{nh},2,0)$: từ Mát, lái nhanh giữ xe ở Mát hoặc đưa sang Nóng, hai khả năng ngang nhau. Cả hai trường hợp cho cùng phần thưởng $2$ và cùng đèn tắt, nên lịch sử không phân biệt được chúng: $\Pr(S_1=\mathrm N\mid H_1)=\tfrac12$. Lái nhanh lần nữa làm xe quá nhiệt khi và chỉ khi $S_1=\mathrm N$, nên
$$
\Pr(O_2=1\mid H_1=(0,\mathrm{nh},2,0),\ A_1=\mathrm{nh})=\tfrac12 .
$$

**Kết luận.** Hai lịch sử ở bước $1$ cùng kết thúc bằng quan sát $0$, cùng hành động nhanh, nhưng cho hai xác suất đèn sáng ở bước sau là $0$ và $\tfrac12$. Đèn báo hiện tại không đủ để dự báo. Nếu người lái thấy mức nhiệt, xác suất đó là $0$ ở Mát và $1$ ở Nóng, bất kể lịch sử.
:::

![Chiếc xe với đèn báo tắt và hai lịch sử ở bước 1. Lịch sử thứ nhất gồm 0, chậm, 1, 0; xe chắc chắn ở Mát; sau hành động nhanh, xác suất đèn sáng là 0. Lịch sử thứ hai gồm 0, nhanh, 2, 0; sau hành động nhanh, xác suất đèn sáng là một nửa.](img/lec-02/indicator-histories.svg)

Hình đặt hai lịch sử ở bước $1$ của Ví dụ 02.3 cạnh nhau: cùng đèn tắt ở cuối, cùng hành động nhanh, hai xác suất khác nhau. Robot dọn dãy bốn ô của Ví dụ 01.2, với rác ở ô 4 và cảm biến chỉ báo sạch hay bẩn, gặp cùng hiện tượng: ở ô 2 và ô 3 robot cùng thấy sạch, nhưng sau hành động phải, quan sát kế là sạch ở trường hợp đầu và bẩn ở trường hợp sau.

### 3.2 Tính Markov

Nhắc lại: theo Định nghĩa 01.3, trạng thái $S_t$ của môi trường có tính chất "biết $S_t$ và $A_t$ thì đủ": phân phối của $R_{t+1}$ và $S_{t+1}$ không đổi khi biết thêm các bước trước đó. Tác tử không nhất thiết thấy $S_t$; nó chỉ tính được các hàm của lịch sử $H_t$. Câu hỏi là một hàm như vậy có cùng tính chất hay không.

::: definition Định nghĩa 02.4 (Tính Markov của một biểu diễn)
Cho môi trường theo Định nghĩa 01.3 với tập quan sát $\mathcal O$ và tập phần thưởng $\mathcal R$ hữu hạn, và lịch sử $H_t=(O_0,A_0,R_1,\dots,O_t)$. Một **biểu diễn** (representation) là biến $X_t=f(H_t)$, với $f$ là một hàm tất định từ các lịch sử vào một tập đếm được $\mathcal X$. Một lịch sử $h$ ở bước $t$ là khả hữu nếu nó có xác suất dương khi tác tử chọn đều mọi hành động hợp lệ.

Biểu diễn $X_t$ có **tính Markov** (Markov property) nếu với mọi $t$, mọi hành động $a$, mọi $r\in\mathcal R$, mọi $x'\in\mathcal X$ và mọi hai lịch sử khả hữu $h$, $h'$ ở bước $t$ với $f(h)=f(h')$,
$$
\Pr\bigl(R_{t+1}=r,\ X_{t+1}=x'\mid H_t=h,\ A_t=a\bigr)=\Pr\bigl(R_{t+1}=r,\ X_{t+1}=x'\mid H_t=h',\ A_t=a\bigr).
\tag{3.1}
$$
Khi đó giá trị chung của hai vế bằng $\Pr(R_{t+1}=r,X_{t+1}=x'\mid X_t=x,A_t=a)$, với $x=f(h)$.
:::

Vế trái của (3.1) dự báo phần thưởng và biểu diễn kế tiếp khi biết toàn bộ lịch sử; tính Markov đòi rằng mọi lịch sử có cùng biểu diễn cho cùng dự báo. Xác suất có điều kiện theo $H_t=h$ và $A_t=a$ không phụ thuộc chính sách đã sinh ra $h$: các hành động đã nằm trong $h$ nên được cố định, các thừa số chọn hành động giản ước giữa tử và mẫu, phần còn lại do môi trường và trạng thái đầu quyết định. Vì vậy định nghĩa không cần nêu chính sách; chính sách chọn đều chỉ dùng để mọi lịch sử có thể xảy ra đều có xác suất dương.

Quan sát đèn báo $X_t=O_t$ không có tính Markov: trong Ví dụ 02.3, $h=(0,\mathrm{ch},1,0)$ và $h'=(0,\mathrm{nh},2,0)$ cùng có $O_1=0$, nhưng với $a=\mathrm{nh}$, $r=-10$, $x'=1$, vế trái của (3.1) bằng $0$ với $h$ và $\tfrac12$ với $h'$.

::: proposition Mệnh đề 02.5 (Lịch sử và quan sát đầy đủ có tính Markov)
**Giả thiết.** Môi trường theo Định nghĩa 01.3 với tập quan sát và tập phần thưởng hữu hạn.

**Kết luận.** (a) Biểu diễn $X_t=H_t$ có tính Markov. (b) Nếu tác tử quan sát đầy đủ, tức $O_t=S_t$ ở mọi bước, thì biểu diễn $X_t=O_t$ có tính Markov.
:::

::: proof Chứng minh Mệnh đề 02.5
**Phần (a).** Với $f$ là hàm đồng nhất, $f(h)=f(h')$ kéo theo $h=h'$, nên hai vế của (3.1) là cùng một xác suất có điều kiện.

**Phần (b).** Với $f(h)$ là quan sát cuối của $h$, hai lịch sử $h$, $h'$ có $f(h)=f(h')$ cùng kết thúc ở một trạng thái $s$, vì $O_t=S_t$. Theo Định nghĩa 01.3, khi biết $S_t=s$ và $A_t=a$, phân phối của $(R_{t+1},S_{t+1})$ không phụ thuộc phần còn lại của lịch sử, nên như nhau dưới $H_t=h$ và dưới $H_t=h'$. Vì $X_{t+1}=O_{t+1}=S_{t+1}$, đó cũng là phân phối của $(R_{t+1},X_{t+1})$, và (3.1) đúng. $\square$
:::

Lịch sử $H_t$ có $3t+1$ thành phần và dài thêm sau mỗi bước; quan sát đầy đủ cho một biểu diễn có tính Markov với kích thước cố định. Tính Markov là tính chất của biểu diễn được chọn: cùng chiếc xe, mức nhiệt có tính chất này còn đèn báo thì không.

::: example Ví dụ 02.4 (Quan sát đầy đủ hay một phần)
**Dữ kiện.** Năm tình huống; mỗi dòng ghi quan sát của tác tử và giả thiết cần để có một câu trả lời.

| Tình huống | Quan sát | Giả thiết | Kết luận |
|---|---|---|---|
| Mê cung $8\times8$, bản đồ cố định | tọa độ ô | luật di chuyển chỉ dùng ô hiện tại | đầy đủ |
| Cùng mê cung | ảnh toàn bản đồ có vị trí tác tử | ảnh phân biệt được mọi ô | đầy đủ |
| Cờ vua | bàn cờ | kèm lượt đi, quyền nhập thành, quyền bắt tốt qua đường; bỏ qua luật hòa do lặp lại và luật 50 nước | đầy đủ |
| Trò chơi trực tuyến nhiều người (Dota 2, CS:GO) | màn hình của một người chơi | vùng ngoài tầm nhìn bị sương mù che | một phần |
| Robot hút bụi | cảm biến tầm gần | không có cảm biến vị trí | một phần |

**Đọc bảng.** Ở ba dòng đầu, quan sát xác định được trạng thái, nên theo Mệnh đề 02.5(b) quan sát có tính Markov. Với cờ vua, bàn cờ không kèm quyền nhập thành thì không đủ: hai ván có cùng bàn cờ, một ván vua đã di chuyển rồi quay về, cho hai tập nước hợp lệ khác nhau.
:::

![Hai nhóm thẻ. Nhóm quan sát đầy đủ gồm ba thẻ: mê cung thấy tọa độ, mê cung thấy ảnh cả bản đồ, cờ vua thấy cả bàn cờ. Nhóm quan sát một phần gồm hai thẻ: Dota 2 và CS:GO với sương mù che địch; robot hút bụi với cảm biến tầm gần, ghi hai trạng thái có thể cho cùng quan sát.](img/lec-02/full-partial-observation.svg)

Ở nhóm quan sát một phần, hai trạng thái khác nhau có thể cho cùng một quan sát, như Mát và Nóng cho cùng đèn tắt.

::: remark Nhận xét 02.6 (Cửa sổ quan sát)
Thay cho cả lịch sử, tác tử có thể giữ $m$ quan sát gần nhất cùng các hành động và phần thưởng xen giữa, gọi là cửa sổ quan sát (observation window). Cửa sổ có kích thước cố định, nhưng không bảo đảm tính Markov. Với đèn báo, xác suất xe đang ở Nóng bằng $2^{-(1+j)}$, với $j$ là số bước chậm kể từ lần nhanh cuối; khi số bước này lớn hơn độ dài cửa sổ, lần nhanh cuối đã ra khỏi cửa sổ, và hai lịch sử có cùng cửa sổ cho hai dự báo khác nhau.
:::

![Dải quan sát theo thời gian; một khung bao bốn quan sát gần nhất và trượt sang phải một ô sau mỗi bước.](img/lec-02/observation-window.svg)

**Trong thực hành.** Chương trình cài cửa sổ quan sát bằng một hàng đợi độ dài $m$: sau mỗi bước, quan sát mới vào cuối hàng, quan sát cũ nhất bị bỏ, và chính sách nhận cả hàng đợi làm đầu vào.

<!-- note-topic-id: lec-02-topic-05 -->
### 3.3 Hàm động lực và quá trình quyết định Markov hữu hạn

Bảng sáu dòng của Ví dụ 02.1 cho xác suất của mọi bước theo mức nhiệt, dù người lái thấy mức nhiệt hay chỉ thấy đèn báo. Bảng đó là một hàm của bốn biến: trạng thái, hành động, trạng thái kế, phần thưởng.

::: definition Định nghĩa 02.7 (Hàm động lực)
**Giả thiết.** $\mathcal S^+$, các tập $\mathcal A(s)$ và $\mathcal R$ hữu hạn; luật của môi trường không đổi theo thời gian.

**Định nghĩa.** **Hàm động lực** (dynamics function) của môi trường là
$$
p(s',r\mid s,a)=\Pr\bigl(S_{t+1}=s',\ R_{t+1}=r\mid S_t=s,\ A_t=a\bigr),
\tag{3.2}
$$
với $s\in\mathcal S$, $a\in\mathcal A(s)$, $s'\in\mathcal S^+$, $r\in\mathcal R$; vế phải như nhau ở mọi bước $t$ và không đổi khi lấy điều kiện thêm theo các bước trước $t$. Hàm này thỏa
$$
\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}p(s',r\mid s,a)=1
$$
với mọi $s\in\mathcal S$ và $a\in\mathcal A(s)$.
Từ $p$ suy ra xác suất chuyển trạng thái (state-transition probability) và phần thưởng kỳ vọng (expected reward):
$$
\begin{aligned}
p(s'\mid s,a)&=\sum_{r\in\mathcal R}p(s',r\mid s,a),\\
r(s,a)&=\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}r\,p(s',r\mid s,a).
\end{aligned}
$$
:::

Công thức thứ nhất cộng xác suất của mọi phần thưởng đi cùng trạng thái kế $s'$. Công thức thứ hai lấy kỳ vọng của phần thưởng theo xác suất của từng cặp $(s',r)$. Tổng bằng $1$ lấy trên cặp $(s',r)$ và trên cả trạng thái kết thúc, vì từ Nóng xe có thể vào Quá nhiệt.

::: example Ví dụ 02.5 (Bảng động lực của xe đua)
**Dữ kiện.** Bảng của Ví dụ 02.1, viết theo (3.2):
$$
\begin{aligned}
p(\mathrm M,1\mid\mathrm M,\mathrm{ch})&=1,\\
p(\mathrm M,2\mid\mathrm M,\mathrm{nh})&=\tfrac12,\qquad p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12,\\
p(\mathrm M,1\mid\mathrm N,\mathrm{ch})&=\tfrac12,\qquad p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12,\\
p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})&=1,
\end{aligned}
$$
và $p(s',r\mid s,a)=0$ với mọi bộ khác, chẳng hạn $p(\mathrm Q,-10\mid\mathrm M,\mathrm{nh})=0$.

**Xác suất chuyển.** $p(\mathrm N\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$, vì phần thưởng $2$ là phần thưởng duy nhất đi cùng chuyển này.

**Phần thưởng kỳ vọng.**
$$
\begin{aligned}
r(\mathrm M,\mathrm{ch})&=1\cdot1=1,\\
r(\mathrm M,\mathrm{nh})&=2\cdot\tfrac12+2\cdot\tfrac12=2,\\
r(\mathrm N,\mathrm{ch})&=1\cdot\tfrac12+1\cdot\tfrac12=1,\\
r(\mathrm N,\mathrm{nh})&=-10\cdot1=-10.
\end{aligned}
$$

Mọi phần thưởng thuộc $\mathcal R=\{1,2,-10\}$, nên $\lvert R_{t+1}\rvert\le R_{\max}=10$.
:::

::: definition Định nghĩa 02.8 (Quá trình quyết định Markov hữu hạn)
Một **quá trình quyết định Markov hữu hạn** (finite Markov decision process, finite MDP) là bộ $(\mathcal S,\mathcal A,p)$ gồm tập trạng thái hữu hạn $\mathcal S\subseteq\mathcal S^+$, các tập hành động hợp lệ hữu hạn $\mathcal A(s)$ với $s\in\mathcal S$, gọi chung là $\mathcal A$, và một hàm động lực $p$ theo Định nghĩa 02.7 với tập phần thưởng hữu hạn $\mathcal R$. Ở mỗi bước, môi trường ở $S_t$, tác tử chọn $A_t\in\mathcal A(S_t)$, và $(S_{t+1},R_{t+1})$ được sinh theo $p(\cdot,\cdot\mid S_t,A_t)$.
:::

Xe đua là một MDP hữu hạn với $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathcal S^+=\{\mathrm M,\mathrm N,\mathrm Q\}$, $\mathcal A(\mathrm M)=\mathcal A(\mathrm N)=\{\mathrm{ch},\mathrm{nh}\}$, $\mathcal R=\{1,2,-10\}$ và hàm động lực của Ví dụ 02.5, kể cả khi người lái chỉ thấy đèn báo, vì MDP mô tả môi trường. Quan sát đầy đủ là điều kiện để tác tử dùng $S_t$ làm đầu vào của chính sách. Với đèn báo, tác tử đứng trước bài toán quan sát một phần trên MDP này, gọi là quá trình quyết định Markov quan sát một phần (partially observable Markov decision process, POMDP). Hệ số chiết khấu không nằm trong bộ $(\mathcal S,\mathcal A,p)$, vì nó thuộc cách đánh giá chuỗi phần thưởng, không thuộc môi trường.

Hàm động lực là của môi trường. Mô hình theo Định nghĩa 01.18 là một xấp xỉ của $p$ mà tác tử dùng để dự báo; xấp xỉ đó có thể sai, và trùng $p$ khi người thiết kế cung cấp đúng bảng của môi trường.

**Câu hỏi tự kiểm tra.**

1. Trong Ví dụ 02.3, xác suất $0$ ở đầu lượt dựa vào thông tin nào? Nếu lượt có thể bắt đầu ở Nóng với xác suất $\tfrac12$, xác suất đó bằng bao nhiêu?
2. Chứng minh phần (b) của Mệnh đề 02.5 dùng giả thiết $O_t=S_t$ ở bước nào? Chỉ ra bước hỏng khi quan sát là đèn báo.
3. Giả sử chuyển Mát–nhanh cho phần thưởng $3$ khi xe sang Nóng và $2$ khi xe ở lại Mát, các xác suất giữ nguyên. Tính $p(\mathrm N\mid\mathrm M,\mathrm{nh})$ và $r(\mathrm M,\mathrm{nh})$.

::: solution Lời giải câu hỏi tự kiểm tra
1. Dựa vào việc mọi lượt bắt đầu ở Mát, không dựa vào đèn. Nếu $\Pr(S_0=\mathrm N)=\tfrac12$, thì $\Pr(O_1=1\mid H_0=(0),A_0=\mathrm{nh})=\Pr(S_0=\mathrm N)=\tfrac12$.
2. Ở bước suy từ $f(h)=f(h')$ ra hai lịch sử cùng kết thúc ở một trạng thái. Với đèn báo, $f(h)=f(h')=0$ không cho biết xe ở Mát hay Nóng, nên không dùng được Định nghĩa 01.3.
3. $p(\mathrm N\mid\mathrm M,\mathrm{nh})=p(\mathrm N,3\mid\mathrm M,\mathrm{nh})=\tfrac12$ và $r(\mathrm M,\mathrm{nh})=2\cdot\tfrac12+3\cdot\tfrac12=2{,}5$.
:::

Hàm động lực cho xác suất của từng bước. Dãy phần thưởng của cả một quỹ đạo, có thể dài vô hạn, chưa được gộp thành một con số để so sánh hai cách lái.

<!-- note-topic-id: lec-02-topic-06 -->
## 4. Lợi tức chiết khấu

Lợi tức của Bài 01 là tổng các phần thưởng đến cuối lượt.

### 4.1 Khi tổng phần thưởng không hữu hạn

::: example Ví dụ 02.6 (Lái chậm mãi)
**Dữ kiện.** Xe đua của Ví dụ 02.1, xuất phát ở Mát; người lái luôn chậm. Từ Mát, chậm giữ Mát với phần thưởng $1$, nên $R_k=1$ với mọi $k\ge1$ và lượt không kết thúc.

**Tổng riêng.** Sau $n$ bước, tổng không chiết khấu là $1+1+\cdots+1=n$. Nhân phần thưởng thứ $k+1$ với $\bigl(\tfrac12\bigr)^k$, tổng sau $n$ bước là $\sum_{k=0}^{n-1}\bigl(\tfrac12\bigr)^k=2\bigl(1-2^{-n}\bigr)$.

| $n$ | $1$ | $2$ | $3$ | $4$ | $n\to\infty$ |
|---|---:|---:|---:|---:|---:|
| không chiết khấu | $1$ | $2$ | $3$ | $4$ | $\infty$ |
| trọng số $\bigl(\tfrac12\bigr)^k$ | $1$ | $1{,}5$ | $1{,}75$ | $1{,}875$ | $2$ |

**Kết quả.** Tổng có trọng số hội tụ về $\frac1{1-1/2}=2$.
:::

Chiết khấu tính phần thưởng càng đến muộn càng nhẹ, theo một tỉ lệ cố định cho mỗi bước chờ. Với phần thưởng bị chặn, cách tính này cho một số hữu hạn kể cả khi tương tác không dừng.

### 4.2 Lợi tức chiết khấu

::: definition Định nghĩa 02.9 (Lợi tức chiết khấu)
Cho hệ số chiết khấu (discount factor) $\gamma\in[0,1]$ và một quỹ đạo với thời điểm kết thúc $T\le\infty$ (Định nghĩa 02.3), có phần thưởng thỏa $\lvert R_{t+1}\rvert\le R_{\max}$ với mọi $t$. **Lợi tức chiết khấu** (discounted return) từ bước $t\le T$ là
$$
G_t=\sum_{k=t+1}^{T}\gamma^{\,k-t-1}R_k=R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\cdots,
\tag{4.1}
$$
với $G_T=0$ khi $T<\infty$. Định nghĩa loại trường hợp $T=\infty$ cùng $\gamma=1$.

**Trạng thái hấp thụ.** Coi mỗi trạng thái kết thúc là một **trạng thái hấp thụ** (absorbing state), chỉ chuyển về chính nó với phần thưởng $0$. Khi đó mọi quỹ đạo đều vô hạn, $R_k=0$ với mọi $k>T$, và (4.1) viết chung cho hai loại nhiệm vụ là $G_t=\sum_{k=0}^{\infty}\gamma^kR_{t+k+1}$.
:::

Trọng số của phần thưởng $R_{t+k+1}$, đến sau $k$ bước chờ, là $\gamma^k$. Với $\gamma=1$ và lượt hữu hạn, (4.1) là lợi tức của Định nghĩa 01.8. Ví dụ 02.6 là (4.1) với $t=0$, $T=\infty$, $\gamma=\tfrac12$.

![Ba nút Mát, Nóng, Quá nhiệt nối bằng hai mũi tên ghi phần thưởng 2 và âm 10; Quá nhiệt có vòng tự về ghi phần thưởng 0, lặp mãi.](img/lec-02/absorbing-state.svg)

Sau khi vào Quá nhiệt, quỹ đạo đi vòng tự về mãi và mỗi vòng cộng $\gamma^k\cdot0=0$ vào lợi tức. Quy ước này chỉ để viết chung (4.1); lượt vẫn dừng ở Quá nhiệt và lợi tức của quỹ đạo hữu hạn không đổi.

::: proposition Mệnh đề 02.10 (Hệ thức truy hồi và chặn của lợi tức)
**Giả thiết.** Lợi tức $G_t$ theo Định nghĩa 02.9.

**Kết luận.** (a) Với mọi $t<T$,
$$
G_t=R_{t+1}+\gamma G_{t+1},
\tag{4.2}
$$
và $G_T=0$ khi $T<\infty$. (b) Nếu $\gamma<1$ thì $\lvert G_t\rvert\le\dfrac{R_{\max}}{1-\gamma}$ với mọi $t$.
:::

::: proof Chứng minh Mệnh đề 02.10
**Phần (a).** Viết lợi tức theo quy ước trạng thái hấp thụ, tách số hạng $k=0$ rồi đổi chỉ số $j=k-1$:
$$
\begin{aligned}
G_t&=R_{t+1}+\sum_{k=1}^{\infty}\gamma^kR_{t+k+1}\\
&=R_{t+1}+\gamma\sum_{j=0}^{\infty}\gamma^{j}R_{(t+1)+j+1}\\
&=R_{t+1}+\gamma G_{t+1}.
\end{aligned}
$$
Khi $\gamma=1$, lượt hữu hạn nên mỗi tổng có hữu hạn số hạng khác $0$; khi $\gamma<1$, chuỗi hội tụ tuyệt đối theo phần (b), nên được tách và đổi chỉ số.

**Phần (b).** Theo bất đẳng thức tam giác và $\lvert R_{t+k+1}\rvert\le R_{\max}$,
$$
\lvert G_t\rvert\le\sum_{k=0}^{\infty}\gamma^k\lvert R_{t+k+1}\rvert\le R_{\max}\sum_{k=0}^{\infty}\gamma^k=\frac{R_{\max}}{1-\gamma}.\qquad\square
$$
:::

Phần (a) mở rộng Mệnh đề 01.9 sang $\gamma<1$, và cho phép tính mọi $G_t$ của một quỹ đạo hữu hạn bằng cách đi ngược từ $G_T=0$. Phần (b) là lý do Định nghĩa 02.9 đòi $\gamma<1$ khi quỹ đạo có thể vô hạn.

::: example Ví dụ 02.7 (Tính ngược lợi tức của một quỹ đạo)
**Dữ kiện.** Quỹ đạo của Ví dụ 02.2: $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$, nên $(R_1,R_2,R_3,R_4)=(2,1,2,-10)$ và $T=4$. Hệ số chiết khấu $\gamma=\tfrac12$.

**Tính ngược theo (4.2).**

| $t$ | $R_{t+1}$ | $G_t=R_{t+1}+\tfrac12G_{t+1}$ |
|---:|---:|---:|
| $4$ | — | $0$ |
| $3$ | $-10$ | $-10+\tfrac12\cdot0=-10$ |
| $2$ | $2$ | $2+\tfrac12\cdot(-10)=-3$ |
| $1$ | $1$ | $1+\tfrac12\cdot(-3)=-0{,}5$ |
| $0$ | $2$ | $2+\tfrac12\cdot(-0{,}5)=1{,}75$ |

**Diễn giải.** Phần thưởng $-10$ đến ở bước cuối, nên từ bước $0$ nó chỉ mang trọng số $\tfrac18$, và $G_0$ dương dù quỹ đạo kết thúc bằng quá nhiệt.

**Kiểm tra lại.** Cộng trực tiếp theo (4.1): $G_0=2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=2+0{,}5+0{,}5-1{,}25=1{,}75$. Mọi $G_t$ nằm trong $[-20,20]$, đúng chặn $R_{\max}/(1-\gamma)=10/\tfrac12$ của Mệnh đề 02.10(b).
:::

<!-- note-topic-id: lec-02-topic-07 -->
### 4.3 Vai trò của hệ số chiết khấu

![Ba biểu đồ cột của trọng số gamma mũ k với k từ 0 đến 7. Với gamma bằng 0, chỉ cột k bằng 0 cao 1, ghi cận thị. Với gamma bằng 0,5, các cột giảm một nửa sau mỗi bước. Với gamma bằng 0,9, các cột giảm chậm, ghi nhìn xa.](img/lec-02/discount-weights.svg)

Hình vẽ dãy trọng số $1,\gamma,\gamma^2,\dots$ cho ba giá trị của $\gamma$. Tổng chiều cao các cột, khi kéo dài vô hạn, là $\frac1{1-\gamma}$: bằng $1$, $2$ và $10$.

::: remark Nhận xét 02.11 (Vai trò của hệ số chiết khấu)
- **Cận thị và nhìn xa.** Với $\gamma=0$, $G_t=R_{t+1}$: tác tử chỉ tính phần thưởng kế tiếp và được gọi là cận thị (myopic). Khi $\gamma$ gần $1$, phần thưởng xa vẫn có trọng số lớn, chẳng hạn $0{,}9^{10}\approx0{,}35$, và tác tử được gọi là nhìn xa (farsighted).
- **Tổng hữu hạn.** Với $\gamma<1$ và phần thưởng bị chặn, mọi lợi tức hữu hạn (Mệnh đề 02.10(b)).
- **Xác suất dừng.** Nếu sau mỗi bước tương tác dừng với xác suất $1-\gamma$, độc lập với mọi thứ khác, thì phần thưởng $R_{t+k+1}$ còn được nhận với xác suất $\gamma^k$; theo tính tuyến tính, kỳ vọng của tổng không chiết khấu đến lúc dừng bằng kỳ vọng của lợi tức chiết khấu.
- **Lãi suất.** Phần thưởng nhận sau một bước có giá trị bằng $\gamma$ lần phần thưởng nhận ngay, tương ứng lãi suất $\frac1\gamma-1$ mỗi bước; $\gamma=0{,}9$ ứng với khoảng $11{,}1\%$.
:::

**Câu hỏi tự kiểm tra.**

1. Với $\gamma=0$, lợi tức $G_0$ của quỹ đạo trong Ví dụ 02.7 bằng bao nhiêu? Vì sao không bằng $0$?
2. Vì sao Định nghĩa 02.9 không cho phép đồng thời $T=\infty$ và $\gamma=1$? Dùng Ví dụ 02.6 để trả lời.
3. Người lái luôn chậm, $\gamma=0{,}9$. Dùng (4.2) để tìm $G_0$ mà không cộng chuỗi, và giải thích vì sao phép tính hợp lệ.

::: solution Lời giải câu hỏi tự kiểm tra
1. $G_0=R_1=2$. Trọng số của $R_1$ là $\gamma^0=1$ với mọi $\gamma$; $\gamma=0$ chỉ xóa các phần thưởng sau $R_1$.
2. Lái chậm mãi cho tổng riêng $n$ khi $\gamma=1$, không hội tụ; với $\gamma<1$ tổng hội tụ, và với $T<\infty$ tổng có hữu hạn số hạng.
3. Mọi bước giống nhau, nên $G_t=G_{t+1}=G$, và (4.2) cho $G=1+0{,}9\,G$, tức $G=10$. Phép tính hợp lệ vì $G$ hữu hạn theo Mệnh đề 02.10(b), nên được trừ $0{,}9\,G$ ở hai vế.
:::

Mỗi quỹ đạo nay có một lợi tức hữu hạn, nhưng lợi tức vẫn ngẫu nhiên: quỹ đạo của Ví dụ 02.7 cho $1{,}75$, còn với cùng dãy hành động, nếu ở bước đầu xe ở lại Mát thì lợi tức khác. Để so sánh hai cách lái, mỗi cặp cách lái và trạng thái xuất phát cần một con số không ngẫu nhiên.

<!-- note-topic-id: lec-02-topic-08 -->
## 5. Chính sách, giá trị trạng thái và giá trị hành động

Với $\gamma=\tfrac12$, xét hai cách lái xuất phát ở Mát: luôn chậm, và nhanh khi Mát, chậm khi Nóng. Luôn chậm cho lợi tức $2$ ở mọi lượt (Ví dụ 02.6). Với cách thứ hai, khi xe ở lại Mát nhiều bước liền, các phần thưởng là $2,2,2,\dots$ và lợi tức gần $4$; khi xe sang Nóng ở bước đầu rồi ở lại Nóng nhiều bước, các phần thưởng là $2,1,1,\dots$ và lợi tức gần $2+\tfrac12\cdot2=3$.

### 5.1 Chính sách trên trạng thái

Nhắc lại: Định nghĩa 01.12 cho chính sách là một phân phối $\pi(\cdot\mid h)$ trên các hành động hợp lệ với mỗi lịch sử $h$. Khi tác tử thấy trạng thái $S_t$ của một MDP hữu hạn, chính sách có thể chỉ dùng trạng thái hiện tại, như hai cách lái trên. Với MDP, chúng ta chỉ xét các chính sách như vậy.

::: definition Định nghĩa 02.12 (Chính sách trên trạng thái)
Cho MDP hữu hạn $(\mathcal S,\mathcal A,p)$. Một **chính sách trên trạng thái** là một quy tắc $\pi$ gán cho mỗi $s\in\mathcal S$ một phân phối $\pi(\cdot\mid s)$ trên $\mathcal A(s)$:
$$
\pi(a\mid s)\ge0,\qquad\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1 .
$$
Tác tử theo $\pi$ nếu ở mỗi bước $t$, khi $S_t=s$, nó chọn $A_t=a$ với xác suất $\pi(a\mid s)$, bất kể các bước trước.
:::

Định nghĩa 02.12 là trường hợp riêng của Định nghĩa 01.12 với $\pi(a\mid h)=\pi(a\mid s)$ khi $h$ kết thúc ở $s$. Ba chính sách tất định trên xe đua:

| Chính sách | Ở $\mathrm M$ | Ở $\mathrm N$ |
|---|---|---|
| $\pi_1$ | nhanh | chậm |
| $\pi_{\mathrm{ch}}$ (luôn chậm) | chậm | chậm |
| $\pi_{\mathrm{nh}}$ (luôn nhanh) | nhanh | nhanh |

Viết theo Định nghĩa 02.12, $\pi_1(\mathrm{nh}\mid\mathrm M)=1$, $\pi_1(\mathrm{ch}\mid\mathrm M)=0$, $\pi_1(\mathrm{ch}\mid\mathrm N)=1$. Một chính sách ngẫu nhiên, chẳng hạn $\pi(\mathrm{nh}\mid\mathrm M)=0{,}3$, $\pi(\mathrm{ch}\mid\mathrm M)=0{,}7$, cũng thỏa định nghĩa. Gán $\pi(\mathrm{nh}\mid\mathrm M)=0{,}6$ và $\pi(\mathrm{ch}\mid\mathrm M)=0{,}6$ thì không, vì tổng bằng $1{,}2$.

::: example Ví dụ 02.8 (Xác suất của một đoạn quỹ đạo)
**Dữ kiện.** Xe đua với hàm động lực của Ví dụ 02.5: $p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$, $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=\tfrac12$. Chính sách $\pi_1$: $\pi_1(\mathrm{nh}\mid\mathrm M)=1$, $\pi_1(\mathrm{ch}\mid\mathrm N)=1$. Xuất phát $S_0=\mathrm M$.

**Tính.** Đoạn quỹ đạo $A_0=\mathrm{nh}$, $R_1=2$, $S_1=\mathrm N$, $A_1=\mathrm{ch}$, $R_2=1$, $S_2=\mathrm M$ có xác suất là tích các thừa số chọn hành động và các thừa số của môi trường, xen kẽ nhau:
$$
\begin{aligned}
&\Pr_{\pi_1}\bigl(A_0=\mathrm{nh},R_1=2,S_1=\mathrm N,A_1=\mathrm{ch},R_2=1,S_2=\mathrm M\mid S_0=\mathrm M\bigr)\\
&\quad=\pi_1(\mathrm{nh}\mid\mathrm M)\cdot p(\mathrm N,2\mid\mathrm M,\mathrm{nh})\cdot\pi_1(\mathrm{ch}\mid\mathrm N)\cdot p(\mathrm M,1\mid\mathrm N,\mathrm{ch})\\
&\quad=1\cdot\tfrac12\cdot1\cdot\tfrac12=\tfrac14 .
\end{aligned}
$$
:::

Mỗi thừa số $\pi$ là quyết định của tác tử, mỗi thừa số $p$ là phản hồi của môi trường. Vì vậy chính sách cùng hàm động lực xác định phân phối của cả quỹ đạo, và do đó phân phối của lợi tức.

::: remark Nhận xét 02.13 (Chính sách tất định và chính sách đang học)
Một chính sách tất định là một hàm $\pi:\mathcal S\to\mathcal A$ với $\pi(s)\in\mathcal A(s)$, ứng với $\pi(a\mid s)=1$ khi $a=\pi(s)$ và $0$ khi khác; ta viết $\pi_1(\mathrm M)=\mathrm{nh}$. Chính sách là quy tắc cố định trong suốt một phép đánh giá. Một thuật toán học thay chính sách theo dữ liệu; mỗi lần thay là một chính sách khác, với giá trị khác.
:::

### 5.2 Giá trị trạng thái

Một cách trực quan, giá trị của trạng thái $s$ dưới $\pi$ là trung bình của lợi tức trên mọi quỹ đạo xuất phát ở $s$, mỗi quỹ đạo tính theo xác suất của nó. Phải lấy kỳ vọng vì môi trường phản hồi ngẫu nhiên.

::: definition Định nghĩa 02.14 (Hàm giá trị trạng thái)
**Giả thiết.** MDP hữu hạn $(\mathcal S,\mathcal A,p)$; chính sách $\pi$ trên trạng thái (Định nghĩa 02.12); hệ số chiết khấu $\gamma<1$, hoặc $\gamma=1$ và dưới $\pi$, từ mọi trạng thái, lượt kết thúc với xác suất $1$ và $\mathbb E_\pi\lvert G_0\rvert<\infty$.

**Định nghĩa.** **Hàm giá trị trạng thái** (state-value function) của $\pi$ là hàm trên $\mathcal S^+$ cho bởi
$$
v_\pi(s)=\mathbb E_\pi\bigl[G_t\mid S_t=s\bigr],
\tag{5.1}
$$
với mọi $t$ và mọi phân phối trạng thái đầu cho $\Pr(S_t=s)>0$, và $v_\pi(s)=0$ khi $s$ là trạng thái kết thúc. $\mathbb E_\pi$ là kỳ vọng khi mọi hành động từ bước $t$ được chọn theo $\pi$ và mọi cặp $(S_{k+1},R_{k+1})$ được sinh theo $p$.
:::

Vế phải của (5.1) không phụ thuộc $t$ hay phần lịch sử trước $t$: khi biết $S_t=s$, xác suất của mọi đoạn quỹ đạo về sau là tích các thừa số $\pi$ và $p$ như ở Ví dụ 02.8, bắt đầu từ $s$, và các thừa số đó không chứa $t$. Vì vậy $v_\pi(s)$ cũng bằng $\mathbb E_\pi[G_0\mid S_0=s]$, kỳ vọng của lợi tức trên lượt xuất phát ở $s$. Mệnh đề 01.14 là trường hợp riêng của nhận xét này cho Tic-tac-toe.

::: example Ví dụ 02.9 (Giá trị của chính sách $\pi_1$)
**Dữ kiện.** Hệ số chiết khấu $\gamma=\tfrac12$; chính sách $\pi_1$ chọn nhanh ở Mát và chậm ở Nóng. Dưới $\pi_1$, mỗi bước từ Mát cho phần thưởng $2$, mỗi bước từ Nóng cho phần thưởng $1$, và ở cả hai trạng thái, bước sau xe ở Mát hay Nóng với xác suất bằng nhau.

**Phân phối của trạng thái.** Vì xác suất sang Mát bằng $\tfrac12$ từ cả hai trạng thái, phân phối của $S_{k+1}$ không phụ thuộc $S_k$ hay quá khứ. Do đó $\Pr(S_k=\mathrm M)=\Pr(S_k=\mathrm N)=\tfrac12$ với mọi $k\ge1$, và xe không bao giờ vào Quá nhiệt.

**Phần thưởng kỳ vọng mỗi bước.** $R_{k+1}=2$ khi $S_k=\mathrm M$ và $R_{k+1}=1$ khi $S_k=\mathrm N$. Với $k\ge1$,
$$
\mathbb E_{\pi_1}[R_{k+1}]=\tfrac12\cdot2+\tfrac12\cdot1=1{,}5 .
$$

**Giá trị ở Mát.** $S_0=\mathrm M$ nên $R_1=2$. Phần thưởng bị chặn, nên kỳ vọng đi qua tổng:
$$
\begin{aligned}
v_{\pi_1}(\mathrm M)&=\sum_{k=0}^{\infty}\bigl(\tfrac12\bigr)^k\,\mathbb E_{\pi_1}[R_{k+1}\mid S_0=\mathrm M]\\
&=2+1{,}5\sum_{k=1}^{\infty}\bigl(\tfrac12\bigr)^k\\
&=2+1{,}5\cdot1=3{,}5 .
\end{aligned}
$$

**Giá trị ở Nóng.** $S_0=\mathrm N$ nên $R_1=1$, các bước sau như trên: $v_{\pi_1}(\mathrm N)=1+1{,}5\cdot1=2{,}5$.

**Diễn giải.** Hai lượt xuất phát ở Mát và ở Nóng chỉ khác nhau ở phần thưởng đầu, $2$ so với $1$, vì từ bước $1$ phân phối của trạng thái như nhau; do đó hai giá trị chênh nhau $3{,}5-2{,}5=1$.
:::

![Đồ thị xe đua dưới chính sách pi 1. Nút Mát ghi giá trị 3,5, cạnh nhanh đi về Mát và sang Nóng. Nút Nóng ghi giá trị 2,5, cạnh chậm đi về Mát và ở lại Nóng. Nút Quá nhiệt ghi giá trị 0; cạnh nhanh từ Nóng tới Quá nhiệt vẽ nét đứt, không được chọn dưới pi 1.](img/lec-02/racing-values.svg)

Mỗi nút mang giá trị của nó dưới $\pi_1$. Cạnh nhanh từ Nóng tới Quá nhiệt vẽ nét đứt, vì $\pi_1$ không chọn nó.

::: example Ví dụ 02.10 (Giá trị của ba chính sách; mê cung $8\times8$)
**Dữ kiện.** Ba chính sách $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$ trên xe đua, $\gamma=\tfrac12$.

**Luôn chậm.** Dưới $\pi_{\mathrm{ch}}$, mọi bước cho phần thưởng $1$, từ Mát cũng như từ Nóng, nên $v_{\pi_{\mathrm{ch}}}(\mathrm M)=v_{\pi_{\mathrm{ch}}}(\mathrm N)=\sum_k2^{-k}=2$.

**Luôn nhanh.** Ở Nóng, lái nhanh vào Quá nhiệt ngay, nên $v_{\pi_{\mathrm{nh}}}(\mathrm N)=-10$. Từ Mát, gọi $K$ là số bước xe ở lại Mát trước khi sang Nóng; $\Pr(K=k)=2^{-(k+1)}$. Lượt gồm $K+1$ bước từ Mát, mỗi bước cho $2$, rồi một bước từ Nóng cho $-10$:
$$
\begin{aligned}
G_0&=\sum_{j=0}^{K}2\cdot2^{-j}-10\cdot2^{-(K+1)}=4-7\cdot2^{-K},\\
\mathbb E\bigl[2^{-K}\bigr]&=\sum_{k=0}^{\infty}2^{-k}\cdot2^{-(k+1)}=\tfrac23,\\
v_{\pi_{\mathrm{nh}}}(\mathrm M)&=4-7\cdot\tfrac23=-\tfrac23 .
\end{aligned}
$$
Với $\gamma=1$, $G_0=2(K+1)-10$ và $\mathbb E[K]=1$, nên giá trị ở Mát là $-6$.

**Bảng giá trị.**

| Chính sách | $v_\pi(\mathrm M)$ | $v_\pi(\mathrm N)$ |
|---|---:|---:|
| $\pi_1$ | $3{,}5$ | $2{,}5$ |
| $\pi_{\mathrm{ch}}$ | $2$ | $2$ |
| $\pi_{\mathrm{nh}}$ | $-\tfrac23$ | $-10$ |

**So sánh.** $\pi_1$ có giá trị lớn hơn $\pi_{\mathrm{ch}}$ ở cả hai trạng thái, và $\pi_{\mathrm{nh}}$ nhỏ nhất ở cả hai.

**Mê cung $8\times8$.** Trong mê cung $8\times8$ với $27$ ô đi được, phần thưởng $-1$ mỗi bước, chuyển tất định, $\gamma=1$ và một chính sách tất định đi tới đích, mỗi ô xuất phát có đúng một quỹ đạo, nên giá trị của một ô bằng trừ số bước từ ô đó tới đích theo chính sách. Theo chính sách trên hình, ô xuất phát cách đích $16$ bước nên có giá trị $-16$; ô cạnh đích có giá trị $-1$.
:::

![Mê cung tám hàng tám cột thu nhỏ; mỗi ô đi được ghi giá trị của chính sách, bằng trừ số bước tới đích; ô xuất phát ghi âm 16, ô cạnh đích ghi âm 1.](img/lec-02/source-maze-values.svg)

### 5.3 Giá trị hành động

Ở Mát, $\pi_1$ chọn nhanh. Muốn biết lái chậm ở Mát một lần rồi tiếp tục theo $\pi_1$ thì tốt hơn hay kém hơn, giá trị $v_{\pi_1}(\mathrm M)$ không đủ, vì nó đã ấn định hành động đầu là nhanh.

::: definition Định nghĩa 02.15 (Hàm giá trị hành động)
Dưới các giả thiết của Định nghĩa 02.14, **hàm giá trị hành động** (action-value function) của $\pi$ là
$$
q_\pi(s,a)=\mathbb E_\pi\bigl[G_t\mid S_t=s,\ A_t=a\bigr],\qquad s\in\mathcal S,\ a\in\mathcal A(s):
\tag{5.2}
$$
kỳ vọng của lợi tức khi hành động ở bước $t$ là $a$, mọi hành động sau đó theo $\pi$.
:::

Ở Bài 01, vế trái của Mệnh đề 01.16(a) là đại lượng này trên Tic-tac-toe. Khi $\pi$ tất định và $a=\pi(s)$, hành động ấn định trùng hành động của chính sách, nên $q_\pi(s,\pi(s))=v_\pi(s)$.

::: example Ví dụ 02.11 (Giá trị hành động ở trạng thái Mát)
**Dữ kiện.** Hệ số $\gamma=\tfrac12$ và chính sách $\pi_1$ như ở Ví dụ 02.9. Dưới $\pi_1$, $p(\mathrm M\mid s,\pi_1(s))=p(\mathrm N\mid s,\pi_1(s))=\tfrac12$ với $s\in\{\mathrm M,\mathrm N\}$, và phần thưởng là $2$ ở Mát, $1$ ở Nóng.

**Chậm rồi theo $\pi_1$.** Lái chậm ở Mát cho $R_1=1$ và $S_1=\mathrm M$ chắc chắn. Ở bước $1$, $\pi_1$ chọn nhanh: $R_2=2$, và $\Pr(S_2=\mathrm M)=\Pr(S_2=\mathrm N)=\tfrac12$. Từ bước $2$, $\mathbb E[R_{k+1}]=1{,}5$. Do đó
$$
\begin{aligned}
q_{\pi_1}(\mathrm M,\mathrm{ch})&=1+\tfrac12\cdot2+1{,}5\sum_{k=2}^{\infty}\bigl(\tfrac12\bigr)^k\\
&=1+1+1{,}5\cdot\tfrac12=2{,}75 .
\end{aligned}
$$

**Nhanh rồi theo $\pi_1$.** Hành động ấn định trùng $\pi_1$, nên $q_{\pi_1}(\mathrm M,\mathrm{nh})=v_{\pi_1}(\mathrm M)=3{,}5$.

**Diễn giải.** Ở Mát, nếu sau đó theo $\pi_1$, lái nhanh hơn lái chậm $3{,}5-2{,}75=0{,}75$.

**Kiểm tra lại.** Dãy phần thưởng kỳ vọng theo bước là $1,\ 2,\ 1{,}5,\ 1{,}5,\dots$ khi chậm trước và $2,\ 1{,}5,\ 1{,}5,\dots$ khi nhanh trước (Ví dụ 02.9). Hai dãy chỉ khác ở bước $0$ và bước $1$, nên hiệu hai giá trị là $(1-2)+\tfrac12\,(2-1{,}5)=-0{,}75$, khớp $2{,}75-3{,}5$.
:::

Hai giá trị còn lại ở Nóng là $q_{\pi_1}(\mathrm N,\mathrm{ch})=v_{\pi_1}(\mathrm N)=2{,}5$ và $q_{\pi_1}(\mathrm N,\mathrm{nh})=-10$, vì lái nhanh ở Nóng kết thúc lượt với phần thưởng $-10$ và không còn bước nào theo $\pi_1$.

::: remark Nhận xét 02.16 (Kỳ vọng hữu hạn)
- Với $\gamma<1$, Mệnh đề 02.10(b) cho $\lvert v_\pi(s)\rvert\le R_{\max}/(1-\gamma)$ và cùng chặn cho $q_\pi$; trên xe đua, chặn đó là $20$.
- Với $\gamma=1$, giá trị cần lượt kết thúc. Dưới $\pi_{\mathrm{nh}}$, từ Mát lượt có $\mathbb E[T]=\mathbb E[K]+2=3$ và $v_{\pi_{\mathrm{nh}}}(\mathrm M)=-6$ (Ví dụ 02.10). Dưới $\pi_1$ xe không bao giờ dừng và mỗi bước cho ít nhất $1$, nên với $\gamma=1$ tổng không hữu hạn và $v_{\pi_1}$ không xác định.
- Nếu bài toán có một hạn chót cố định, kỳ vọng của lợi tức phụ thuộc thời gian còn lại, nên (5.1) chỉ dùng được khi thời gian còn lại nằm trong trạng thái.
:::

<!-- note-topic-id: lec-02-topic-09 -->
### 5.4 Dự đoán và điều khiển

Các ví dụ trên tính giá trị của những chính sách cho trước. Câu hỏi "ở Mát nên lái nhanh hay chậm" đòi so sánh các chính sách.

::: remark Nhận xét 02.17 (Dự đoán và điều khiển)
**Dự đoán** (prediction) là tính hoặc ước lượng $v_\pi$, $q_\pi$ của một chính sách $\pi$ cho trước, như các Ví dụ 02.9–02.11. **Điều khiển** (control) là tìm một chính sách có giá trị lớn nhất ở mọi trạng thái. So sánh $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$ với $q_{\pi_1}(\mathrm M,\mathrm{nh})=3{,}5$ rồi giữ nhanh ở Mát là một bước điều khiển; so $\pi_1$ với $\pi_{\mathrm{ch}}$ trên bảng của Ví dụ 02.10 cũng vậy. Biết hàm động lực $p$ chưa cho ngay chính sách tốt nhất: vẫn phải giải bài toán chọn hành động trên $p$.
:::

**Câu hỏi tự kiểm tra.**

1. Tính $q_{\pi_1}(\mathrm N,\mathrm{nh})$. Vì sao không lấy bằng $v_{\pi_1}(\mathrm N)=2{,}5$? Phép tính này là dự đoán hay điều khiển?
2. Ví dụ 02.9 đổi chỗ kỳ vọng với tổng vô hạn. Giả thiết nào cho phép làm vậy?
3. Vì sao cách tính của Ví dụ 02.9 không dùng được nguyên vẹn cho $\pi_{\mathrm{nh}}$?

::: solution Lời giải câu hỏi tự kiểm tra
1. $q_{\pi_1}(\mathrm N,\mathrm{nh})=-10$: lái nhanh ở Nóng cho $-10$ rồi kết thúc lượt. $v_{\pi_1}(\mathrm N)$ tính với hành động đầu do $\pi_1$ chọn, tức chậm; $q$ ấn định hành động đầu là nhanh. Đây là dự đoán: tính giá trị của một cặp trạng thái–hành động dưới $\pi_1$ cho trước.
2. Phần thưởng bị chặn, $\lvert R_{k+1}\rvert\le10$, và $\gamma=\tfrac12<1$, nên chuỗi bị chặn bởi $\sum_k10\cdot2^{-k}=20$ (Kiến thức tiên quyết).
3. Dưới $\pi_{\mathrm{nh}}$, phân phối của trạng thái kế phụ thuộc trạng thái hiện tại: từ Mát xe sang Nóng với xác suất $\tfrac12$, từ Nóng xe vào Quá nhiệt. Do đó $\Pr(S_k=\mathrm M)=2^{-k}$ đổi theo $k$, và không có phần thưởng kỳ vọng cố định ở mọi bước để nhân với một chuỗi hình học.
:::

Phép tính của Ví dụ 02.9 dựa vào một cấu trúc riêng của $\pi_1$: phân phối của trạng thái kế không phụ thuộc trạng thái hiện tại, điều mà một chính sách bất kỳ không có. Mọi giá trị của mục cũng đo theo phần thưởng đã cho, nên chúng chỉ phản ánh điều người thiết kế muốn khi phần thưởng được đặt đúng ý.

<!-- note-topic-id: lec-02-topic-10 -->
## 6. Thiết kế phần thưởng

Trong trò chơi đua thuyền CoastRunners, tác tử được thưởng theo điểm số của trò chơi, và điểm được cộng khi thuyền chạm các mục tiêu dọc đường đua. Tác tử học được cách quay vòng mãi trong một vũng nước nhỏ, chạm đi chạm lại ba mục tiêu mọc lại liên tục, và không bao giờ về đích; điểm số nó đạt cao hơn điểm của một lượt hoàn thành đường đua theo cách thông thường (Clark và Amodei 2016). Tác tử làm lớn nhất đúng đại lượng được thưởng; đại lượng đó lệch khỏi điều người thiết kế muốn.

![Sơ đồ đường đua của thuyền. Đường chính dẫn tới vạch đích. Bên cạnh là một vũng nhỏ có ba mục tiêu cho điểm; mũi tên vòng tròn chỉ thuyền quay vòng trong vũng, chạm lần lượt ba mục tiêu; vạch đích không được chạm tới.](img/lec-02/coastrunners-loop.svg)

Vòng quay trong vũng cho điểm đều đặn, còn đường về đích không cho thêm điểm nào sau khi qua các mục tiêu; theo phần thưởng là điểm số, vòng quay có lợi tức lớn hơn.

### 6.1 Phần thưởng là đặc tả của mục tiêu

Nhắc lại: theo giả thuyết phần thưởng (Nhận xét 01.10), mục tiêu được mô tả bằng việc làm lớn nhất kỳ vọng của tổng phần thưởng, và mỗi cách chọn các con số định nghĩa một bài toán khác. Vì vậy người thiết kế đặt phần thưởng cho điều cần đạt, không cho cách đạt. Tác tử chơi cờ nên được thưởng khi thắng ván, không được thưởng khi ăn quân; nếu ăn quân được thưởng, tác tử có thể ăn quân mà thua ván.

Phần thưởng chỉ khác $0$ khi đạt mục tiêu cuối thì đúng ý nhưng thưa: tác tử có thể đi rất lâu mà không nhận được phần thưởng khác $0$ nào, và học rất chậm. Người thiết kế khi đó muốn sửa phần thưởng. Một cách sửa giữ nguyên bài toán khi nó giữ nguyên quan hệ sau giữa mọi cặp chính sách: $\pi$ **tốt hơn** $\pi'$ nếu $v_\pi(s)\ge v_{\pi'}(s)$ với mọi $s\in\mathcal S$ và lớn hơn hẳn ở ít nhất một trạng thái.

### 6.2 Cộng hằng số vào phần thưởng

Một cách sửa đơn giản là cộng cùng một hằng số $b$ vào mọi phần thưởng, chẳng hạn $b=-c$ để phạt mỗi bước một chi phí $c\ge0$, như phần thưởng $-1$ mỗi bước của mê cung trong Ví dụ 02.10.

::: proposition Mệnh đề 02.18 (Cộng hằng số vào mọi phần thưởng)
**Giả thiết.** MDP hữu hạn, chính sách $\pi$, $\gamma<1$. Phần thưởng mới là $R'_{k}=R_{k}+b$ ở mọi chuyển từ một trạng thái không kết thúc, với $b\in\mathbb R$ cố định; $v'_\pi$ là giá trị theo phần thưởng mới.

**Kết luận.** (a) Nếu dưới $\pi$, từ $s$, quỹ đạo không bao giờ kết thúc, thì $v'_\pi(s)=v_\pi(s)+\dfrac{b}{1-\gamma}$. (b) Tổng quát,
$$
v'_\pi(s)=v_\pi(s)+b\,\mathbb E_\pi\Bigl[\sum_{k=0}^{T-1}\gamma^k\,\Bigm|\,S_0=s\Bigr],
$$
nên khi các chính sách có thời điểm kết thúc khác nhau, lượng cộng thêm khác nhau và thứ tự giữa các chính sách có thể đổi.
:::

::: proof Chứng minh Mệnh đề 02.18
**Lợi tức mới.** Trên mỗi quỹ đạo, phần thưởng của $T$ chuyển trước khi kết thúc đều tăng $b$, nên
$$
G'_0=\sum_{k=0}^{T-1}\gamma^k(R_{k+1}+b)=G_0+b\sum_{k=0}^{T-1}\gamma^k .
$$
**Lấy kỳ vọng.** Hai tổng đều bị chặn vì $\gamma<1$, nên kỳ vọng tách được và cho (b). Khi $T=\infty$ trên mọi quỹ đạo, $\sum_{k\ge0}\gamma^k=\frac1{1-\gamma}$, cho (a). $\square$
:::

Khi môi trường không có trạng thái kết thúc, mọi chính sách được cộng cùng $\frac{b}{1-\gamma}$ ở mọi trạng thái, nên quan hệ tốt hơn giữ nguyên. Khi có trạng thái kết thúc và $b=-c<0$, kết thúc sớm cắt bớt các chi phí $c$ phải trả, và chính sách kết thúc sớm được lợi.

::: example Ví dụ 02.12 (Chi phí mỗi bước ở xe đua)
**Dữ kiện.** Hệ số $\gamma=\tfrac12$. Mỗi chuyển từ Mát hay Nóng, kể cả chuyển Nóng–nhanh vào Quá nhiệt, nhận thêm $-c$ với $c\ge0$. Chính sách $\pi_1$ chọn nhanh ở Mát, chậm ở Nóng; theo Ví dụ 02.9, $v_{\pi_1}(\mathrm N)=2{,}5$, và dưới $\pi_1$ xe chỉ đi giữa Mát và Nóng.

**Chậm ở Nóng.** Hành động trùng $\pi_1$, và quỹ đạo không kết thúc, nên theo Mệnh đề 02.18(a):
$$
q'_{\pi_1}(\mathrm N,\mathrm{ch})=v'_{\pi_1}(\mathrm N)=2{,}5+\frac{-c}{1-\tfrac12}=2{,}5-2c .
$$

**Nhanh ở Nóng.** Một chuyển vào Quá nhiệt rồi kết thúc:
$$
q'_{\pi_1}(\mathrm N,\mathrm{nh})=-10-c .
$$

**So sánh.** $-10-c>2{,}5-2c$ khi và chỉ khi $c>12{,}5$. Với $c=13$: $q'_{\pi_1}(\mathrm N,\mathrm{nh})=-23$ và $q'_{\pi_1}(\mathrm N,\mathrm{ch})=2{,}5-26=-23{,}5$, nên cố ý làm xe quá nhiệt có giá trị lớn hơn.

**Kiểm tra lại.** Tại $c=12{,}5$, hai giá trị bằng nhau: $-22{,}5$ và $2{,}5-25=-22{,}5$.
:::

![Hai đường thẳng theo chi phí c trên trục hoành. Đường giá trị của chậm ở Nóng, 2,5 trừ 2c, dốc hơn; đường giá trị của nhanh ở Nóng, âm 10 trừ c, thoải hơn. Hai đường cắt nhau tại c bằng 12,5, giá trị âm 22,5; bên phải điểm cắt, nhanh nằm trên.](img/lec-02/step-penalty-threshold.svg)

Đường của chậm dốc gấp đôi vì chậm giữ xe trong lượt và phải trả chi phí ở mọi bước sau, với tổng trọng số $\frac1{1-\gamma}=2$; nhanh chỉ trả một lần.

### 6.3 Thưởng mục tiêu phụ và định hình theo thế năng

::: remark Nhận xét 02.19 (Thưởng mục tiêu phụ, khuyến khích và chế tài)
- **Vòng thưởng dương.** Một phần thưởng dương mỗi khi tác tử tiến tới mục tiêu phụ có thể tạo một vòng lặp cho lợi tức lớn hơn lợi tức của việc đạt mục tiêu. Một xe đạp mô phỏng được thưởng khi đi về phía đích và không bị phạt khi đi ra xa đã học cách đạp vòng tròn quanh điểm xuất phát; một robot đá bóng được thưởng khi chạm bóng học cách rung tại chỗ cạnh quả bóng, chạm bóng liên tục (Ng và cộng sự 1999; Russell và Norvig 2020, §22.4.4).
- **Khuyến khích và chế tài.** Ở xe đua, phần thưởng $2$ của lái nhanh đóng vai trò khuyến khích, phần thưởng $-10$ khi quá nhiệt đóng vai trò chế tài. Ví dụ 02.12 cho thấy tác dụng của chế tài phụ thuộc tương quan với các chi phí khác: với chi phí mỗi bước trên $12{,}5$, hành vi không mong muốn có giá trị lớn hơn. Chính sách xã hội và pháp luật cũng dùng lợi ích để làm hành vi phù hợp hấp dẫn hơn và chế tài để làm hành vi vi phạm kém hấp dẫn hơn.
- **Giới hạn của phép so sánh.** Mô hình giả định tác tử làm lớn nhất một con số duy nhất, còn con người hành động vì cả nghĩa vụ, niềm tin và quan hệ xã hội, và pháp luật còn xét quyền, nghĩa vụ, công bằng.
:::

Vòng thưởng dương xuất hiện vì phần thưởng thêm cho một bước tới gần mục tiêu không bị trừ lại ở bước đi ra xa. Nếu phần thưởng thêm là hiệu của một hàm trạng thái, phần cộng ở bước tới gần bị trừ lại ở bước đi ra, và tổng chiết khấu của phần thêm trên cả quỹ đạo chỉ phụ thuộc trạng thái xuất phát, nên không vòng lặp nào được lợi.

::: proposition Mệnh đề 02.20 (Định hình theo thế năng)
**Giả thiết.** MDP hữu hạn, $\gamma<1$. Hàm thế năng (potential function) $\Phi:\mathcal S^+\to\mathbb R$ bất kỳ với $\Phi(s)=0$ ở mọi trạng thái kết thúc. Phần thưởng định hình (shaping reward) của chuyển $(s,a,s')$ là
$$
F(s,a,s')=\underbrace{\gamma\,\Phi(s')}_{(1)}-\underbrace{\Phi(s)}_{(2)},
$$
và phần thưởng mới là $R'_{k+1}=R_{k+1}+F(S_k,A_k,S_{k+1})$; (1) là thế năng của trạng thái kế, chiết khấu một bước; (2) là thế năng của trạng thái hiện tại.

**Kết luận.** Với mọi chính sách $\pi$, mọi $s\in\mathcal S$ và $a\in\mathcal A(s)$,
$$
v'_\pi(s)=v_\pi(s)-\Phi(s),\qquad q'_\pi(s,a)=q_\pi(s,a)-\Phi(s).
$$
Do đó ở mỗi trạng thái, thứ tự giữa các chính sách theo giá trị và thứ tự giữa các hành động theo $q_\pi$ không đổi.
:::

::: proof Chứng minh Mệnh đề 02.20
**Bước tổng co lại.** Xét một quỹ đạo xuất phát ở $S_0$, theo quy ước trạng thái hấp thụ của Định nghĩa 02.9, trong đó $F=\gamma\cdot0-0=0$ trên vòng tự về. Tổng chiết khấu của $F$ trên $n$ bước đầu là
$$
\begin{aligned}
\sum_{k=0}^{n-1}\gamma^k\bigl(\gamma\Phi(S_{k+1})-\Phi(S_k)\bigr)
&=\sum_{k=1}^{n}\gamma^{k}\Phi(S_{k})-\sum_{k=0}^{n-1}\gamma^k\Phi(S_k)\\
&=\gamma^n\Phi(S_n)-\Phi(S_0).
\end{aligned}
$$
**Qua giới hạn.** $\mathcal S^+$ hữu hạn nên $\Phi$ bị chặn, và $\gamma^n\Phi(S_n)\to0$. Vậy trên mọi quỹ đạo, $G'_0=G_0-\Phi(S_0)$.

**Lấy kỳ vọng.** Với $S_0=s$, $\Phi(S_0)=\Phi(s)$ là hằng số, nên $v'_\pi(s)=v_\pi(s)-\Phi(s)$; cùng lập luận với $A_0=a$ cho $q'_\pi(s,a)=q_\pi(s,a)-\Phi(s)$. Lượng trừ chỉ phụ thuộc $s$, không phụ thuộc $\pi$ hay $a$, nên mọi so sánh ở cùng trạng thái giữ nguyên. $\square$
:::

Ng và cộng sự (1999) còn chứng minh rằng dạng thế năng là cần: nếu một phần thưởng thêm chỉ phụ thuộc $(s,a,s')$ và với mọi hàm động lực giữ nguyên chính sách có giá trị lớn nhất ở mọi trạng thái, thì nó có dạng $\gamma\Phi(s')-\Phi(s)$.

::: example Ví dụ 02.13 (Thế năng trên xe đua)
**Dữ kiện.** Xe đua với $\gamma=\tfrac12$ và thế năng $\Phi(\mathrm M)=1$, $\Phi(\mathrm N)=0$, $\Phi(\mathrm Q)=0$; thế năng cao ở Mát thưởng cho việc giữ xe mát. Giá trị gốc theo Ví dụ 02.10: $\pi_1$ cho $3{,}5$ và $2{,}5$; $\pi_{\mathrm{ch}}$ cho $2$ và $2$; $\pi_{\mathrm{nh}}$ cho $-\tfrac23$ và $-10$ ở Mát và Nóng.

**Phần thưởng định hình.** $F(\mathrm M,\cdot,\mathrm M)=\tfrac12\cdot1-1=-\tfrac12$; $F(\mathrm M,\cdot,\mathrm N)=0-1=-1$; $F(\mathrm N,\cdot,\mathrm M)=\tfrac12\cdot1-0=\tfrac12$; $F(\mathrm N,\cdot,\mathrm N)=0$; $F(\mathrm N,\cdot,\mathrm Q)=0$.

**Giá trị mới theo Mệnh đề 02.20.** Trừ $\Phi(\mathrm M)=1$ ở Mát và $\Phi(\mathrm N)=0$ ở Nóng:

| Chính sách | $v'_\pi(\mathrm M)$ | $v'_\pi(\mathrm N)$ |
|---|---:|---:|
| $\pi_1$ | $3{,}5-1=2{,}5$ | $2{,}5$ |
| $\pi_{\mathrm{ch}}$ | $2-1=1$ | $2$ |
| $\pi_{\mathrm{nh}}$ | $-\tfrac23-1=-\tfrac53$ | $-10$ |

**Kiểm tra lại.** Dưới $\pi_{\mathrm{ch}}$, từ Mát xe ở lại Mát mãi, mỗi bước nhận $1+F(\mathrm M,\mathrm{ch},\mathrm M)=\tfrac12$, nên trực tiếp $v'_{\pi_{\mathrm{ch}}}(\mathrm M)=\tfrac12\cdot2=1$. Ở cả hai trạng thái, thứ tự $\pi_1>\pi_{\mathrm{ch}}>\pi_{\mathrm{nh}}$ giữ nguyên.
:::

**Trong thực hành.** Khi mục tiêu khó viết thành con số, phần thưởng có thể được học từ so sánh của người: Christiano và cộng sự (2017) dạy một robot mô phỏng nhào lộn ngược từ khoảng $900$ lần người chọn đoạn video tốt hơn trong hai đoạn, tốn chưa tới một giờ của người đánh giá. Các trường hợp tác tử đạt đúng đặc tả mà sai ý người thiết kế, như ở CoastRunners, được gọi chung là lợi dụng đặc tả (specification gaming; Krakovna và cộng sự 2020).

**Câu hỏi tự kiểm tra.**

1. Ở một nhiệm vụ không có trạng thái kết thúc, với $\gamma=0{,}9$, cộng $b=1$ vào mọi phần thưởng làm mọi giá trị tăng bao nhiêu? Quan hệ tốt hơn giữa hai chính sách có đổi không?
2. Trong Ví dụ 02.12, vì sao chi phí mỗi bước làm lái nhanh ở Nóng hấp dẫn hơn, trong khi nó cộng cùng $-c$ vào mọi chuyển?
3. Sau khi định hình theo Ví dụ 02.13, luôn chậm có tốt hơn $\pi_1$ ở Mát không? Vì sao không cần tính lại từ đầu?

::: solution Lời giải câu hỏi tự kiểm tra
1. Mọi quỹ đạo vô hạn, nên mọi giá trị tăng $\frac{1}{1-0{,}9}=10$ (Mệnh đề 02.18(a)); mọi chính sách tăng như nhau ở mọi trạng thái, nên quan hệ tốt hơn không đổi.
2. Lái nhanh ở Nóng kết thúc lượt sau một bước và trả chi phí một lần; lái chậm giữ xe trong lượt và trả chi phí ở mọi bước sau, tổng trọng số $2$. Lượng cộng thêm của Mệnh đề 02.18(b) khác nhau giữa hai hành động.
3. Không: $1<2{,}5$. Theo Mệnh đề 02.20, cả hai giá trị ở Mát giảm đúng $\Phi(\mathrm M)=1$, nên hiệu giữa chúng giữ nguyên.
:::

Định hình theo thế năng chỉ giữ thứ tự của phần thưởng đã có; nó không sửa được một phần thưởng gốc sai ý như điểm số của CoastRunners.

## Tình huống áp dụng và ứng dụng

::: application Tình huống 02.1 (Một khung hình Atari không có tính Markov)
**Bài toán.** DQN học chơi các trò chơi Atari từ ảnh màn hình. Mỗi khung hình gốc có $210\times160$ điểm ảnh; DQN thu nhỏ khung hình còn $84\times84$ và lấy chồng bốn khung gần nhất, tức một mảng $84\times84\times4$, làm đầu vào ở mỗi bước (Sutton và Barto 2018, §16.5).

**Giả thiết bị vi phạm.** Trong một trò chơi có quả bóng, một khung hình cho vị trí của bóng nhưng không cho hướng bay. Hai lịch sử có cùng khung hình cuối, một với bóng đang bay lên, một với bóng đang bay xuống, cho hai dự báo khác nhau về khung hình kế tiếp. Theo Định nghĩa 02.4, biểu diễn $X_t=O_t$ không có tính Markov, như đèn báo của xe đua.

**Cách xử lý.** Biểu diễn $X_t$ gồm bốn quan sát gần nhất là một cửa sổ quan sát (Nhận xét 02.6). Hai khung liên tiếp đã cho độ dời của bóng, tức hướng và tốc độ, nên chồng bốn khung mang thông tin về chuyển động mà một khung không có.

**Giới hạn.** Cách xếp chồng không loại bỏ quan sát một phần ở mọi trò chơi. Một trò chơi có thông tin xuất hiện rồi biến mất khỏi màn hình lâu hơn bốn khung thì cửa sổ không giữ được thông tin đó, như lần lái nhanh cuối cùng đã ra khỏi cửa sổ ở xe đua với đèn báo.
:::

::: application Tình huống 02.2 (Giới hạn thời gian của môi trường mô phỏng)
**Bài toán.** Người lái xe đua dùng chính sách luôn chậm $\pi_{\mathrm{ch}}$, $\gamma=\tfrac12$: mọi bước cho phần thưởng $1$ và xe không bao giờ quá nhiệt, nên $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$ (Ví dụ 02.10). Chương trình mô phỏng dừng mỗi lượt sau $L=100$ bước. Trong thư viện Gym trước phiên bản 0.26, tiền thân của Gymnasium, hàm `step` chỉ trả một cờ `done` cho cả hai cách dừng; từ phiên bản 0.26, cờ này được tách thành `terminated` và `truncated`, vì các thuật toán dùng ước lượng giá trị của trạng thái kế cần phân biệt hai trường hợp.

**Giả thiết bị vi phạm.** Coi bước $100$ là kết thúc tức là đặt mọi phần thưởng sau đó bằng $0$, trái với Định nghĩa 02.3: Mát không phải trạng thái kết thúc. Khi đó lợi tức tính được từ bước $t$ là
$$
G_t=\sum_{k=0}^{L-t-1}\bigl(\tfrac12\bigr)^k=2\bigl(1-2^{-(L-t)}\bigr).
$$
Với $t=99$: $G_{99}=2\bigl(1-\tfrac12\bigr)=1$, trong khi giá trị thật của Mát là $2$. Cùng trạng thái Mát nhận lợi tức gần $2$ ở đầu lượt và $1$ ở bước cuối; một tác tử chỉ thấy $S_t=\mathrm M$ không giải thích được sự khác biệt này.

**Cách xử lý.** Nếu giới hạn $L$ là một phần của bài toán, thời gian còn lại $L-t$ được đưa vào trạng thái, như robot dọn dãy bốn ô với $L=5$. Nếu giới hạn chỉ là của chương trình, bước $L$ là cắt lượt, và phần lợi tức sau bước $L$ được thay bằng một ước lượng giá trị của $S_L$ chứ không bằng $0$.

**Giới hạn.** Với $\gamma=\tfrac12$, sai lệch $2\cdot2^{-(L-t)}$ chỉ đáng kể ở vài bước cuối. Với $\gamma=0{,}99$, $L=500$ như CartPole-v1, phần thưởng $1$ mỗi bước và một chính sách giữ được cột mãi, giá trị thật là $100$ và sai lệch ở bước $t$ là $100\cdot0{,}99^{\,500-t}$, khoảng $37$ ở bước $400$.
:::

## Tóm tắt chương

- Một bước của tương tác là mẫu chuyển $(S_t,A_t,R_{t+1},S_{t+1})$; luật tính phần thưởng thuộc môi trường; lượt kết thúc khi vào trạng thái kết thúc, còn cắt lượt dừng chương trình ở trạng thái không kết thúc (Định nghĩa 02.1, 02.3, Nhận xét 02.2).
- Biểu diễn $X_t=f(H_t)$ có tính Markov khi mọi lịch sử cùng biểu diễn cho cùng phân phối của $(R_{t+1},X_{t+1})$. Lịch sử và quan sát đầy đủ có tính chất này; đèn báo của xe đua thì không: hai lịch sử cho xác suất quá nhiệt $0$ và $\tfrac12$ (Định nghĩa 02.4, Mệnh đề 02.5).
- MDP hữu hạn là $(\mathcal S,\mathcal A,p)$ với $p(s',r\mid s,a)$; $p(s'\mid s,a)=\sum_rp(s',r\mid s,a)$, $r(s,a)=\sum_{s',r}r\,p(s',r\mid s,a)$; trên xe đua $p(\mathrm N\mid\mathrm M,\mathrm{nh})=\tfrac12$, $r(\mathrm M,\mathrm{nh})=2$ (Định nghĩa 02.7, 02.8).
- Lợi tức chiết khấu $G_t=\sum_{k\ge0}\gamma^kR_{t+k+1}$ thỏa $G_t=R_{t+1}+\gamma G_{t+1}$ và $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$; quỹ đạo $\mathrm M\to\mathrm N\to\mathrm M\to\mathrm N\to\mathrm Q$ có $G_0=1{,}75$ với $\gamma=\tfrac12$ (Định nghĩa 02.9, Mệnh đề 02.10).
- $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ và $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$; trên xe đua, $v_{\pi_1}=(3{,}5;\,2{,}5)$, $v_{\pi_{\mathrm{ch}}}=(2;\,2)$, $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;\,-10)$, $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$ (Định nghĩa 02.14, 02.15).
- Cộng hằng $b$ vào mọi phần thưởng dịch giá trị thêm $b/(1-\gamma)$ khi quỹ đạo không kết thúc; khi có kết thúc, chi phí mỗi bước $c>12{,}5$ làm cố ý quá nhiệt tốt hơn ở xe đua với $\gamma=\tfrac12$ (Mệnh đề 02.18, Ví dụ 02.12).
- Định hình $F=\gamma\Phi(s')-\Phi(s)$ cho $v'_\pi=v_\pi-\Phi$ với mọi $\pi$, nên so sánh giữa các chính sách ở mỗi trạng thái giữ nguyên (Mệnh đề 02.20).

Các giá trị của chương được tính nhờ cấu trúc riêng của từng chính sách trên xe đua. Bài 03 viết $v_\pi$ của một chính sách bất kỳ thành nghiệm của một hệ phương trình tuyến tính, phương trình Bellman, dựa trên hệ thức truy hồi (4.2) và hàm động lực, rồi đặc trưng chính sách tốt nhất bằng phương trình Bellman tối ưu; Bài 04 tính chính sách đó bằng phép lặp.

**Câu hỏi ôn cuối chương.**

1. Một người cho rằng xe đua với đèn báo không phải MDP vì đèn báo không có tính Markov. Nhận định này sai ở đâu?
2. Với $\gamma=\tfrac12$, chính sách $\pi_1$ có giá trị $3{,}5$ ở Mát. Nếu cộng $b=-1$ vào mọi phần thưởng, giá trị đó bằng bao nhiêu, và vì sao Mệnh đề 02.18(a) áp dụng được?
3. Một nhóm thêm phần thưởng $+1$ mỗi khi xe chuyển từ Nóng về Mát, không trừ gì khi xe chuyển từ Mát sang Nóng. Kết quả so sánh hai chính sách có chắc được giữ không? Giải thích bằng Mệnh đề 02.20.

::: solution Lời giải câu hỏi ôn cuối chương
1. MDP mô tả môi trường: với trạng thái là mức nhiệt, xe đua là một MDP hữu hạn với các xác suất của Ví dụ 02.5, dù người lái thấy gì. Quan sát đầy đủ là điều kiện để tác tử dùng $S_t$ làm đầu vào của chính sách. Biểu diễn bằng đèn báo mất tính Markov, nên tác tử chỉ thấy đèn báo đứng trước một POMDP trên MDP đó.
2. Dưới $\pi_1$ xe không bao giờ kết thúc, nên Mệnh đề 02.18(a) cho $3{,}5+\frac{-1}{1-1/2}=1{,}5$.
3. Không chắc. Phần thưởng thêm không có dạng $\gamma\Phi(s')-\Phi(s)$: vòng $\mathrm M\to\mathrm N\to\mathrm M$ nhận thêm $+1$ mỗi lần, nên tổng thêm phụ thuộc số vòng mà chính sách tạo ra, như vòng thưởng dương của Nhận xét 02.19. Một chính sách cố ý đi vòng giữa hai trạng thái được lợi.
:::

## Bài tập củng cố

### Mức nhận biết

::: exercise Bài tập 02.1 (Mẫu chuyển và ranh giới trên xe đua)
Xe đua của Ví dụ 02.1 có luật sau; lượt dừng khi xe vào Quá nhiệt.

| Trạng thái, hành động | Trạng thái kế | Phần thưởng |
|---|---|---:|
| Mát, chậm | Mát | $1$ |
| Mát, nhanh | Mát hay Nóng, xác suất $\tfrac12$ mỗi bên | $2$ |
| Nóng, chậm | Mát hay Nóng, xác suất $\tfrac12$ mỗi bên | $1$ |
| Nóng, nhanh | Quá nhiệt | $-10$ |

Một lượt có dãy $\mathrm M\xrightarrow{\mathrm{ch}}\mathrm M\xrightarrow{\mathrm{nh}}\mathrm N\xrightarrow{\mathrm{nh}}\mathrm Q$.

- (a) Viết các mẫu chuyển $(S_t,A_t,R_{t+1},S_{t+1})$ và thời điểm kết thúc $T$. Lượt này kết thúc hay bị cắt?
- (b) Hành động là lệnh chậm hay nhanh. Xếp đồng hồ nhiệt, bàn đạp ga và luật tính phần thưởng vào tác tử hay môi trường.
:::

::: hint
Phần thưởng của chuyển thứ $t$ mang chỉ số $t+1$. Với (b), dùng tiêu chí của Nhận xét 02.2: tác tử có thay đổi tùy ý được đối tượng đó không.
:::

::: solution
**Câu (a).** $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$; $T=3$. Lượt kết thúc vì $S_3=\mathrm Q$ là trạng thái kết thúc.

**Câu (b).** Cả ba thuộc môi trường. Đồng hồ nhiệt đo mức nhiệt mà tác tử không đặt được; bàn đạp ga nằm giữa lệnh của tác tử và tốc độ của xe; luật tính phần thưởng định nghĩa nhiệm vụ và tác tử không sửa được.

**Lưu ý.** Lỗi thường gặp là xếp bàn đạp ga vào tác tử vì người lái chạm vào nó; ranh giới đặt ở nơi tác tử ra quyết định.
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 02.2 (Xác suất trạng thái khi chỉ thấy đèn báo)
Xe đua có hàm động lực $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$, $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$, $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$, $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$, với Quá nhiệt là trạng thái kết thúc; lượt bắt đầu ở Mát; người lái chỉ thấy đèn báo $O_t$: $0$ ở Mát và Nóng, $1$ ở Quá nhiệt; người lái vẫn nhận phần thưởng.

- (a) Tính $\Pr(S_1=\mathrm N\mid H_1)$ với $H_1=(0,\mathrm{ch},1,0)$ và với $H_1=(0,\mathrm{nh},2,0)$.
- (b) Tính $\Pr(S_2=\mathrm N\mid H_2)$ với $H_2=(0,\mathrm{nh},2,0,\mathrm{ch},1,0)$.
- (c) Chứng minh rằng nếu sau lần nhanh cuối (khi xe không quá nhiệt) người lái đã chọn chậm $j$ lần, thì $\Pr(S_t=\mathrm N\mid H_t)=2^{-(1+j)}$; nếu chưa chọn nhanh lần nào thì xác suất bằng $0$.
- (d) Suy ra rằng không cửa sổ quan sát độ dài $m$ cố định nào, gồm $m$ quan sát gần nhất cùng hành động và phần thưởng xen giữa, có tính Markov.
:::

::: hint
Với (c), quy nạp theo $j$: từ Mát lái chậm luôn về Mát; từ Nóng lái chậm cho hai khả năng ngang nhau, Mát và Nóng, và cả hai trường hợp cho cùng phần thưởng $1$, cùng đèn tắt.
:::

::: solution
**Câu (a).** Sau chậm từ Mát, xe ở Mát chắc chắn: xác suất bằng $0$. Sau nhanh từ Mát, xe sang Mát hoặc Nóng với xác suất $\tfrac12$, phần thưởng và đèn như nhau: xác suất bằng $\tfrac12$.

**Câu (b).** Gọi $b=\Pr(S_1=\mathrm N\mid H_1)=\tfrac12$. Sau chậm, xe ở Nóng chỉ khi nó đã ở Nóng và ở lại, với xác suất $b\cdot\tfrac12$; phần thưởng $1$ và đèn tắt không loại trường hợp nào. Vậy $\Pr(S_2=\mathrm N\mid H_2)=\tfrac14$.

**Câu (c).** Sau một lần nhanh không quá nhiệt, xe vừa rời Mát (nếu xe ở Nóng, lái nhanh đã làm nó quá nhiệt), nên xác suất bằng $\tfrac12=2^{-1}$. Mỗi lần chậm nhân xác suất với $\tfrac12$ như ở (b), nên sau $j$ lần chậm xác suất bằng $2^{-(1+j)}$. Khi chưa có lần nhanh nào, xe chỉ đi Mát–chậm–Mát, nên xác suất bằng $0$.

**Câu (d).** Xét hai lịch sử cùng độ dài $t>m$ mà mọi bước trong cửa sổ đều là chậm, phần thưởng $1$, đèn tắt: một lịch sử chưa có lần nhanh nào, một lịch sử có một lần nhanh nằm ngay trước cửa sổ. Cửa sổ chứa $m-1$ hành động, nên ở lịch sử thứ hai $j=m-1$. Cửa sổ của chúng trùng nhau, nhưng xác suất đèn sáng sau một lần nhanh là $\Pr(S_t=\mathrm N\mid H_t)$, bằng $0$ ở lịch sử thứ nhất và $2^{-m}>0$ ở lịch sử thứ hai. Phương trình (3.1) không thỏa.

**Kiểm tra lại.** Với $j=0$, công thức cho $\tfrac12$, khớp (a); với $j=1$, cho $\tfrac14$, khớp (b).
:::

::: exercise Bài tập 02.3 (Hành lang có chìa khóa)
Hành lang có ba ô 1, 2, 3. Robot bắt đầu ở ô 2, chưa có chìa khóa; hành động là trái hoặc phải. Đi vào ô 1 thì robot tự nhặt chìa khóa; đi trái ở ô 1 thì đứng yên. Ô 3 có cửa: đi phải từ ô 2 khi có chìa thì vào ô 3, nhận phần thưởng $1$ và lượt kết thúc; khi không có chìa thì đứng yên ở ô 2. Mọi chuyển khác cho phần thưởng $0$. Quan sát $O_t$ là số của ô.

- (a) Dùng hai lịch sử ở cùng bước, cùng kết thúc ở ô 2, để chứng minh biểu diễn $X_t=O_t$ không có tính Markov.
- (b) Đặt $K_t=1$ nếu lịch sử $H_t$ có quan sát $1$, $K_t=0$ nếu không. Chứng minh biểu diễn $X_t=(O_t,K_t)$ có tính Markov.
:::

::: hint
Với (b), chỉ ra rằng $(O_t,K_t)$ bằng đúng trạng thái của môi trường, gồm vị trí và việc có chìa hay không, rồi lập luận như phần (b) của chứng minh Mệnh đề 02.5.
:::

::: solution
**Câu (a).** Với $\mathrm{tr}$, $\mathrm{ph}$ là trái, phải, lấy $h=(2,\mathrm{ph},0,2,\mathrm{ph},0,2)$ và $h'=(2,\mathrm{tr},0,1,\mathrm{ph},0,2)$: cả hai ở bước $2$, cùng quan sát cuối là ô 2. Trong $h$ robot chưa có chìa nên hai lần đi phải đều đứng yên; trong $h'$ robot đã qua ô 1 và có chìa. Với $a=\mathrm{ph}$, $r=1$, $x'=3$, vế trái của (3.1) bằng $0$ với $h$ và $1$ với $h'$.

**Câu (b).** Trạng thái của môi trường là cặp (vị trí, có chìa hay không), và luật của môi trường chỉ dùng cặp này. Vị trí là $O_t$. Robot có chìa khi và chỉ khi nó đã từng ở ô 1, tức $K_t=1$. Vậy $(O_t,K_t)$ bằng trạng thái, và lập luận của Mệnh đề 02.5(b) cho tính Markov.
:::

::: exercise Bài tập 02.4 (Một biến thể của xe đua)
Xe đua của Ví dụ 02.1 có hàm động lực $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$, $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$, $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$, $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$. Biến thể chỉ khác một điểm: từ Nóng, lái chậm cho phần thưởng $1$ và đưa xe về Mát với xác suất $\tfrac34$, ở lại Nóng với xác suất $\tfrac14$.

- (a) Viết mọi giá trị dương của $p(s',r\mid s,a)$ và kiểm tra điều kiện tổng bằng $1$.
- (b) Tính $r(\mathrm N,\mathrm{ch})$, $p(\mathrm N\mid\mathrm N,\mathrm{ch})$ và $p(\mathrm M\mid\mathrm M,\mathrm{nh})$.
- (c) Với chính sách $\pi_1$ (chậm ở Nóng, nhanh ở Mát), bước nào trong cách tính của Ví dụ 02.9 không còn đúng?
:::

::: hint
Chỉ hai dòng của bảng trong Ví dụ 02.1 đổi. Với (c), xét xác suất sang Nóng từ mỗi trạng thái dưới $\pi_1$.
:::

::: solution
**Câu (a).** $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$; $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$; $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=\tfrac34$, $p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac14$; $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$. Các tổng theo từng cặp (trạng thái, hành động): $1$; $\tfrac12+\tfrac12=1$; $\tfrac34+\tfrac14=1$; $1$.

**Câu (b).** $r(\mathrm N,\mathrm{ch})=1\cdot\tfrac34+1\cdot\tfrac14=1$; $p(\mathrm N\mid\mathrm N,\mathrm{ch})=\tfrac14$; $p(\mathrm M\mid\mathrm M,\mathrm{nh})=\tfrac12$.

**Câu (c).** Dưới $\pi_1$, xác suất sang Nóng là $\tfrac12$ từ Mát nhưng $\tfrac14$ từ Nóng, nên phân phối của $S_k$ phụ thuộc trạng thái trước. Bước "$\Pr(S_k=\mathrm M)=\tfrac12$ với mọi $k\ge1$" sai, và $\mathbb E[R_{k+1}]$ không còn bằng $1{,}5$ ở mọi bước.

**Lưu ý.** Phần thưởng kỳ vọng $r(\mathrm N,\mathrm{ch})$ không đổi so với Ví dụ 02.5 vì mọi kết quả của chậm ở Nóng đều cho phần thưởng $1$; chỉ xác suất chuyển đổi.
:::

::: exercise Bài tập 02.5 (Hệ số chiết khấu đổi dấu lợi tức)
Quỹ đạo của Ví dụ 02.7 có $(R_1,R_2,R_3,R_4)=(2,1,2,-10)$ và $T=4$.

- (a) Tính $G_0$ với $\gamma=0{,}9$ và với $\gamma=1$, bằng hệ thức (4.2).
- (b) So với $G_0=1{,}75$ khi $\gamma=\tfrac12$, giải thích vì sao dấu của $G_0$ đổi.
:::

::: hint
Tính ngược từ $G_4=0$.
:::

::: solution
**Câu (a).** Với $\gamma=0{,}9$: $G_3=-10$; $G_2=2+0{,}9\cdot(-10)=-7$; $G_1=1+0{,}9\cdot(-7)=-5{,}3$; $G_0=2+0{,}9\cdot(-5{,}3)=-2{,}77$. Với $\gamma=1$: $G_3=-10$, $G_2=-8$, $G_1=-7$, $G_0=-5$.

**Câu (b).** Trọng số của phần thưởng $-10$ ở bước thứ tư là $\gamma^3$: $\tfrac18$ khi $\gamma=\tfrac12$, $0{,}729$ khi $\gamma=0{,}9$, $1$ khi $\gamma=1$. Với $\gamma$ lớn, phần thưởng âm muộn lấn át ba phần thưởng dương đầu.

**Kiểm tra lại.** Cộng trực tiếp với $\gamma=0{,}9$: $2+0{,}9+1{,}62-7{,}29=-2{,}77$.
:::

::: exercise Bài tập 02.6 (Giá trị của chính sách luôn nhanh)
Hàm động lực của xe đua là $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$, $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$, $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$, $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$; $\gamma=\tfrac12$, chính sách $\pi_{\mathrm{nh}}$ luôn nhanh, xuất phát ở Mát.

- (a) Gọi $K$ là số lần xe ở lại Mát trước khi sang Nóng. Chứng minh $\Pr(K=k)=2^{-(k+1)}$ với $k\ge0$ và $G_0=4-7\cdot2^{-K}$.
- (b) Suy ra $v_{\pi_{\mathrm{nh}}}(\mathrm M)=-\tfrac23$.
- (c) Tính $v_{\pi_{\mathrm{nh}}}(\mathrm M)$ khi $\gamma=1$, và giải thích vì sao giá trị này xác định dù $\gamma=1$.
:::

::: hint
Với $K=k$, quỹ đạo có $k+1$ bước ở Mát, mỗi bước phần thưởng $2$, rồi một bước từ Nóng với phần thưởng $-10$.
:::

::: solution
**Câu (a).** Mỗi lần lái nhanh ở Mát, xe ở lại với xác suất $\tfrac12$, độc lập, nên $\Pr(K=k)=2^{-k}\cdot\tfrac12$. Với $K=k$, $G_0=4\bigl(1-2^{-(k+1)}\bigr)-5\cdot2^{-k}=4-7\cdot2^{-k}$.

**Câu (b).** $\mathbb E[2^{-K}]=\tfrac12\sum_{k\ge0}4^{-k}=\tfrac23$, nên $v_{\pi_{\mathrm{nh}}}(\mathrm M)=4-\tfrac{14}3=-\tfrac23$.

**Câu (c).** Với $\gamma=1$, $G_0=2(K+1)-10$ và $\mathbb E[K]=\sum_kk\,2^{-(k+1)}=1$, nên giá trị bằng $-6$. Giá trị xác định vì lượt chắc chắn kết thúc và $\mathbb E\lvert G_0\rvert\le2\,\mathbb E[K+1]+10<\infty$, đúng giả thiết của Định nghĩa 02.14.
:::

::: exercise Bài tập 02.7 (Chậm khi mát, nhanh khi nóng)
Cho xe đua với $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$, $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$, $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$, $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$; $\gamma=\tfrac12$. Chính sách $\pi'$: chậm ở Mát, nhanh ở Nóng.

- (a) Tính $v_{\pi'}(\mathrm M)$ và $v_{\pi'}(\mathrm N)$.
- (b) Tính $q_{\pi'}(\mathrm M,\mathrm{nh})$ và $q_{\pi'}(\mathrm N,\mathrm{ch})$.
- (c) Dùng (b) để so sánh hai hành động ở Nóng khi sau đó theo $\pi'$, rồi so $v_{\pi'}$ với $v_{\pi_{\mathrm{ch}}}=(2;\,2)$.
:::

::: hint
Dưới $\pi'$, từ Mát xe không bao giờ rời Mát. Sau một bước nhanh ở Mát, tách hai nhánh Mát và Nóng.
:::

::: solution
**Câu (a).** Từ Mát, $\pi'$ lái chậm mãi: $v_{\pi'}(\mathrm M)=\sum_k2^{-k}=2$. Từ Nóng, $\pi'$ lái nhanh: $v_{\pi'}(\mathrm N)=-10$.

**Câu (b).** Nhanh ở Mát cho $2$; với xác suất $\tfrac12$ xe ở lại Mát rồi lái chậm mãi, lợi tức $2+\tfrac12\cdot2=3$; với xác suất $\tfrac12$ xe sang Nóng rồi quá nhiệt, lợi tức $2+\tfrac12\cdot(-10)=-3$. Vậy $q_{\pi'}(\mathrm M,\mathrm{nh})=\tfrac12\cdot3+\tfrac12\cdot(-3)=0$. Chậm ở Nóng cho $1$ rồi sang Mát (lợi tức sau đó $2$) hoặc ở lại Nóng (lợi tức sau đó $-10$), mỗi nhánh $\tfrac12$: $q_{\pi'}(\mathrm N,\mathrm{ch})=1+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12\cdot(-10)\bigr)=-1$.

**Câu (c).** Ở Nóng, $q_{\pi'}(\mathrm N,\mathrm{ch})=-1>-10=q_{\pi'}(\mathrm N,\mathrm{nh})$: chậm tốt hơn. Đổi $\pi'$ thành chậm ở Nóng cho đúng $\pi_{\mathrm{ch}}$, có giá trị $2$ ở cả hai trạng thái, không nhỏ hơn $v_{\pi'}$ ở trạng thái nào và lớn hơn ở Nóng.
:::

### Mức vận dụng

::: exercise Bài tập 02.8 (Ngưỡng chi phí mỗi bước theo hệ số chiết khấu)
Xe đua có hàm động lực $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$, $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$, $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$, $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$, với hệ số chiết khấu $\gamma\in(0,1)$. Mỗi chuyển từ Mát hay Nóng, kể cả chuyển vào Quá nhiệt, nhận thêm chi phí $-c$ với $c\ge0$. Chính sách $\pi_1$: nhanh ở Mát, chậm ở Nóng.

- (a) Chứng minh $v_{\pi_1}(\mathrm N)=1+\dfrac{1{,}5\,\gamma}{1-\gamma}$ khi chưa có chi phí.
- (b) Chứng minh rằng ở Nóng, khi sau đó theo $\pi_1$, lái nhanh có giá trị lớn hơn lái chậm khi và chỉ khi $c>\dfrac{(1-\gamma)\bigl(v_{\pi_1}(\mathrm N)+10\bigr)}{\gamma}$. Kiểm tra với $\gamma=\tfrac12$.
- (c) Tính ngưỡng với $\gamma=0{,}9$. Một người thiết kế muốn tác tử với $\gamma=0{,}9$ không bao giờ cố ý làm xe quá nhiệt; chi phí mỗi bước phải thỏa điều kiện gì?
- (d) Ngưỡng tiến tới đâu khi $\gamma\to1$? Giải thích con số đó theo phần thưởng trung bình mỗi bước dưới $\pi_1$.
:::

::: hint
Dùng cách tính của Ví dụ 02.9 cho (a) và Mệnh đề 02.18(a) cho (b). Với (d), rút gọn ngưỡng thành $\frac{11}{\gamma}-9{,}5$.
:::

::: solution
**Câu (a).** $R_1=1$ ở Nóng; từ bước $1$, $\mathbb E[R_{k+1}]=1{,}5$ như ở Ví dụ 02.9. Vậy $v_{\pi_1}(\mathrm N)=1+1{,}5\sum_{k\ge1}\gamma^k=1+\frac{1{,}5\gamma}{1-\gamma}$.

**Câu (b).** Dưới $\pi_1$ xe không kết thúc, nên $q'_{\pi_1}(\mathrm N,\mathrm{ch})=v_{\pi_1}(\mathrm N)-\frac{c}{1-\gamma}$; $q'_{\pi_1}(\mathrm N,\mathrm{nh})=-10-c$. Bất đẳng thức $-10-c>v_{\pi_1}(\mathrm N)-\frac{c}{1-\gamma}$ tương đương $c\bigl(\frac1{1-\gamma}-1\bigr)>v_{\pi_1}(\mathrm N)+10$, tức $c\,\frac{\gamma}{1-\gamma}>v_{\pi_1}(\mathrm N)+10$. Với $\gamma=\tfrac12$: $v_{\pi_1}(\mathrm N)=2{,}5$ và ngưỡng bằng $\frac{0{,}5\cdot12{,}5}{0{,}5}=12{,}5$, khớp Ví dụ 02.12.

**Câu (c).** $v_{\pi_1}(\mathrm N)=1+\frac{1{,}35}{0{,}1}=14{,}5$; ngưỡng $\frac{0{,}1\cdot24{,}5}{0{,}9}=\frac{49}{18}\approx2{,}72$. Cần $c\le\frac{49}{18}$; với $c=\frac{49}{18}$ hai hành động ngang nhau, nên muốn chậm tốt hơn hẳn thì $c<\frac{49}{18}$.

**Câu (d).** Thay (a) vào: $\frac{(1-\gamma)\cdot11+1{,}5\gamma}{\gamma}=\frac{11}{\gamma}-9{,}5\to1{,}5$. Dưới $\pi_1$, phần thưởng trung bình mỗi bước là $1{,}5$; khi tác tử gần như không chiết khấu, ở lại trong lượt có lợi khi và chỉ khi chi phí mỗi bước nhỏ hơn phần thưởng trung bình đó.

**Kiểm tra lại.** Công thức $\frac{11}{\gamma}-9{,}5$ cho $12{,}5$ khi $\gamma=\tfrac12$ và $\frac{110}{9}-9{,}5=\frac{49}{18}$ khi $\gamma=0{,}9$.
:::

<!-- note-topic-id: lec-02-topic-11 -->
<!-- note-collapsed -->
## Đọc thêm: Trọng số hình học, trạng thái niềm tin và hành lang đích–hố

### Ưu tiên dừng và trọng số hình học

Lợi tức chiết khấu cho phần thưởng sau $k$ bước chờ trọng số $\gamma^k$. Trọng số có dạng lũy thừa vì một đòi hỏi về cách so sánh: nếu tác tử thích chuỗi phần thưởng này hơn chuỗi kia, thì nó vẫn thích như vậy khi cả hai cùng bắt đầu bằng một phần thưởng chung. Xét hai chuỗi $\sigma=(2,0)$ và $\sigma'=(1,1)$, so bằng tổng có trọng số. Với trọng số $(1;\ 0{,}5;\ 0{,}25;\dots)$, $\sigma$ được $2$, $\sigma'$ được $1{,}5$; thêm phần thưởng $r$ vào đầu, hai chuỗi được $r+1$ và $r+0{,}75$, nên $\sigma$ vẫn hơn. Với trọng số $(1;\ 0{,}5;\ 0{,}5;\dots)$, dương và không tăng, $\sigma$ vẫn hơn trước khi thêm $r$, nhưng sau khi thêm, cả hai được $r+1$: ưu tiên chặt biến thành ngang nhau, vì tỉ số giữa hai trọng số liên tiếp đổi từ $0{,}5$ sang $1$.

::: theorem Định lý 02.21 (Ưu tiên dừng buộc trọng số hình học)
**Giả thiết.** Mỗi chuỗi phần thưởng hữu hạn $\sigma=(\sigma_1,\dots,\sigma_n)\in\mathbb R^n$, $n\ge1$, được đo bằng **lợi ích cộng** (additive utility)
$$
U(\sigma)=\sum_{i=1}^{n}w_i\sigma_i ,
\tag{Đ.1}
$$
với một dãy trọng số $(w_i)_{i\ge1}$ dùng chung cho mọi độ dài, thỏa $w_1=1$, $w_i>0$ và $w_{i+1}\le w_i$. Viết $\sigma\succ\sigma'$ khi $U(\sigma)>U(\sigma')$, và $[r,\sigma]=(r,\sigma_1,\dots,\sigma_n)$. Quan hệ $\succ$ là **ưu tiên dừng** (stationary preference) nếu với mọi chuỗi hữu hạn $\sigma$, $\sigma'$, có thể khác độ dài, và mọi $r\in\mathbb R$,
$$
\sigma\succ\sigma'\iff[r,\sigma]\succ[r,\sigma'].
\tag{Đ.2}
$$

**Kết luận.** $\succ$ là ưu tiên dừng khi và chỉ khi có $\gamma\in(0,1]$ với $w_i=\gamma^{i-1}$ với mọi $i\ge1$. Khi đó $U([r,\sigma])=r+\gamma U(\sigma)$.
:::

Định lý áp cho chuỗi hữu hạn, tất định; mọi $\gamma\in(0,1]$ đều cho một ưu tiên dừng.

::: proof Chứng minh Định lý 02.21
**Tính dừng bảo toàn sự ngang nhau.** Giả sử $\succ$ dừng và $U(\sigma)=U(\sigma')$. Nếu $U([r,\sigma])>U([r,\sigma'])$ thì theo chiều "$\Leftarrow$" của (Đ.2), $U(\sigma)>U(\sigma')$, mâu thuẫn; trường hợp ngược lại tương tự. Vậy $U([r,\sigma])=U([r,\sigma'])$. Với hai chuỗi cùng độ dài $n$ và $d_i=\sigma_i-\sigma'_i$, phần tử $\sigma_i$ đứng ở vị trí $i+1$ trong $[r,\sigma]$, và hai số hạng $w_1r$ triệt tiêu, nên
$$
\begin{aligned}
U([r,\sigma])-U([r,\sigma'])&=\sum_{i=1}^{n}w_{i+1}d_i,\\
U(\sigma)-U(\sigma')&=\sum_{i=1}^{n}w_id_i .
\end{aligned}
$$
Mọi $d\in\mathbb R^n$ là hiệu của hai chuỗi, chẳng hạn $\sigma=d$, $\sigma'=(0,\dots,0)$. Vậy với mọi $n$ và mọi $d\in\mathbb R^n$,
$$
\sum_{i=1}^{n}w_id_i=0\ \Longrightarrow\ \sum_{i=1}^{n}w_{i+1}d_i=0 .
\tag{Đ.3}
$$

**Truy hồi của trọng số.** Cố định $j\ge2$, lấy $n=j$, $d_1=w_j$, $d_j=-w_1$, các $d_i$ khác bằng $0$. Khi đó $\sum_iw_id_i=w_1w_j-w_jw_1=0$, nên theo (Đ.3), chỉ giữ hai số hạng $i=1$ và $i=j$ rồi dùng $w_1=1$:
$$
0=w_2w_j-w_{j+1}w_1=w_2w_j-w_{j+1}.
$$
Đặt $\gamma=w_2$; ta có $w_{j+1}=\gamma w_j$ với mọi $j\ge2$, và với $j=1$ vì $w_2=\gamma\cdot1$. Quy nạp từ $w_1=1$ cho $w_i=\gamma^{i-1}$. Giả thiết $w_2>0$ cho $\gamma>0$, và $w_2\le w_1=1$ cho $\gamma\le1$.

**Chiều ngược lại.** Giả sử $w_i=\gamma^{i-1}$, $\gamma\in(0,1]$. Với chuỗi $\sigma$ độ dài $n$,
$$
\begin{aligned}
U([r,\sigma])&=r+\sum_{i=1}^{n}\gamma^{i}\sigma_i\\
&=r+\gamma\sum_{i=1}^{n}\gamma^{i-1}\sigma_i=r+\gamma U(\sigma).
\end{aligned}
$$
Do đó $U([r,\sigma])-U([r,\sigma'])=\gamma\bigl(U(\sigma)-U(\sigma')\bigr)$ với mọi $\sigma$, $\sigma'$, kể cả khác độ dài; vì $\gamma>0$, hai hiệu cùng dấu, nên (Đ.2) đúng. $\square$
:::

Bộ trọng số $(1;\ 0{,}5;\ 0{,}5;\dots)$ ở trên vi phạm hệ thức truy hồi $w_{j+1}=w_2w_j$ với $j=2$, vì $w_3=0{,}5\ne w_2^2=0{,}25$.

- **Dạng cộng là cần.** Đặt $W(\varnothing)=0$ và $W([r,\sigma])=r+W(\sigma)^3$. Hàm lập phương tăng ngặt, nên thứ tự theo $W$ là ưu tiên dừng. Với mọi $y$, $W((0,y))=y^3=W((y^3,0))$; một lợi ích cộng cho hai chuỗi này cùng giá trị khi và chỉ khi $w_2y=w_1y^3$, sai với một số $y$. Vậy thứ tự theo $W$ không biểu diễn được bằng (Đ.1).
- **Không tăng chỉ dùng để có $\gamma\le1$.** Trọng số $w_i=2^{i-1}$ thỏa (Đ.2) theo đúng lập luận của chiều ngược lại.
- **Trường hợp $\gamma=0$ bị loại.** Trọng số $(1,0,0,\dots)$ cho $(2,0)\succ(1,1)$, nhưng sau khi thêm $r$ cả hai có lợi ích $r$.

### Xác suất theo lịch sử không phụ thuộc chính sách

Định nghĩa 02.4 dùng xác suất có điều kiện của $(R_{t+1},X_{t+1})$ khi biết $H_t=h$, $A_t=a$, mà không nêu chính sách. Vì $X_{t+1}=f(h,a,R_{t+1},O_{t+1})$, chỉ cần xét $\Pr(R_{t+1}=r,O_{t+1}=o\mid H_t=h,A_t=a)$. Giả sử quan sát là một hàm tất định $o(\cdot)$ của trạng thái (với quan sát ngẫu nhiên, mỗi chỉ báo $\mathbb 1\{o(s_k)=o_k\}$ được thay bằng xác suất nhận $o_k$ ở $s_k$), trạng thái đầu có phân phối $\mu$, và môi trường có hàm động lực $p$ trên trạng thái. Với $h=(o_0,a_0,r_1,o_1,\dots,o_t)$, cộng trên mọi dãy trạng thái ẩn $s_0,\dots,s_t$:
$$
\Pr_\pi(H_t=h)=\underbrace{\prod_{k=0}^{t-1}\pi(a_k\mid h_k)}_{(1)}\cdot\underbrace{\sum_{s_0,\dots,s_t}\mu(s_0)\prod_{k=0}^{t-1}p(s_{k+1},r_{k+1}\mid s_k,a_k)\prod_{k=0}^{t}\mathbb 1\{o(s_k)=o_k\}}_{E(h)},
$$
với $h_k$ là phần đầu của $h$ đến bước $k$; thừa số (1) gồm các xác suất chọn hành động của tác tử, thừa số $E(h)$ chỉ chứa luật của môi trường. Thêm $A_t=a$, $R_{t+1}=r$, $O_{t+1}=o$ nhân thừa số tác tử với $\pi(a\mid h)$ và thay $E(h)$ bằng $E(h,a,r,o)$, tổng tương tự kéo dài thêm một bước. Khi $\Pr_\pi(H_t=h)>0$ và $\pi(a\mid h)>0$, mọi thừa số của tác tử triệt tiêu trong thương:
$$
\Pr_\pi(R_{t+1}=r,O_{t+1}=o\mid H_t=h,A_t=a)=\frac{E(h,a,r,o)}{E(h)} ,
$$
một biểu thức không chứa $\pi$. Lịch sử khả hữu theo Định nghĩa 02.4 là lịch sử có $E(h)>0$, và thương trên dùng được cho mọi chính sách sinh ra $h$ với xác suất dương.

Định nghĩa 02.4 chỉ đòi dự báo một bước của $(R_{t+1},X_{t+1})$, nên yếu hơn trạng thái Markov theo (17.6) của Sutton và Barto (2018, §17.3), vốn đòi dự báo mọi dãy quan sát về sau: khi mọi phần thưởng bằng $0$, biểu diễn hằng $X_t=x_0$ thỏa (3.1) dù không dự báo được quan sát nào. Dạng một bước đủ cho lợi tức và giá trị, vì chúng chỉ dùng phần thưởng.

### Trạng thái niềm tin của đèn báo

Với đèn báo, quan sát hiện tại không có tính Markov, còn lịch sử thì có nhưng dài dần. Một biểu diễn ở giữa là **trạng thái niềm tin** (belief state): phân phối của trạng thái ẩn khi biết lịch sử (Sutton và Barto 2018, §17.3). Ở xe đua, phân phối này xác định bởi một số
$$
\beta_t=\Pr(S_t=\mathrm N\mid H_t),
$$
vì khi đèn tắt, xe ở Mát hoặc Nóng. Ban đầu $\beta_0=0$. Sau mỗi bước mà đèn vẫn tắt:

- lái chậm: xe ở Nóng sau bước đó chỉ khi nó đã ở Nóng và ở lại, với xác suất $\tfrac12$, nên $\beta_{t+1}=\tfrac12\beta_t$;
- lái nhanh với phần thưởng $2$: xe đã ở Mát, vì từ Nóng lái nhanh làm xe quá nhiệt, nên $\beta_{t+1}=\tfrac12$.

Hai quy tắc này cho $\beta_t=2^{-(1+j)}$, với $j$ là số lần chậm kể từ lần nhanh cuối, và $\beta_t=0$ khi chưa có lần nhanh nào. Biểu diễn $X_t=\beta_t$ có tính Markov. Thật vậy, nếu $f(h)=f(h')=\beta$, thì dưới cả hai lịch sử xe ở Nóng với xác suất $\beta$; phân phối của $(R_{t+1},O_{t+1})$ khi biết hành động chỉ phụ thuộc phân phối đó, chẳng hạn xác suất đèn sáng sau một lần nhanh là $\beta$; và $\beta_{t+1}$ được tính từ $\beta_t$, $A_t$, $R_{t+1}$, $O_{t+1}$ bằng hai quy tắc trên. Tập giá trị $\{0\}\cup\{2^{-(1+j)}:j\ge0\}$ đếm được, đúng yêu cầu của Định nghĩa 02.4.

Cái giá của biểu diễn này là phải biết hàm động lực để cập nhật $\beta_t$. Với $n$ trạng thái ẩn, trạng thái niềm tin là một vector xác suất $n$ chiều, cập nhật bằng công thức Bayes ở mỗi bước, và tập giá trị của nó nói chung không hữu hạn.

### Kỳ vọng hữu hạn khi không chiết khấu

Với $\gamma=1$, Định nghĩa 02.14 đòi lượt chắc chắn kết thúc và $\mathbb E_\pi\lvert G_0\rvert<\infty$. Với phần thưởng bị chặn, $\mathbb E_\pi[T]<\infty$ là đủ, vì $\lvert G_0\rvert\le R_{\max}T$. Kết thúc với xác suất $1$ thì chưa đủ. Xét môi trường có trạng thái $n=1,2,\dots$ bằng số bước đã đi cộng $1$, xuất phát ở $n=1$; từ $n$, lượt dừng ngay với xác suất $\frac1{n+1}$, và mỗi bước nhận $-1$. Khi đó
$$
\Pr(T>k)=\prod_{n=1}^{k}\frac{n}{n+1}=\frac1{k+1}\to0,\qquad\mathbb E[T]=\sum_{k\ge0}\Pr(T>k)=\sum_{k\ge0}\frac1{k+1}=\infty ,
$$
nên lượt kết thúc chắc chắn nhưng $\mathbb E[G_0]=-\mathbb E[T]=-\infty$.

Phản ví dụ cần vô hạn trạng thái. Với hữu hạn trạng thái, chính sách trên trạng thái, và lượt kết thúc với xác suất $1$ từ mọi trạng thái, mỗi trạng thái $s$ có một số $N_s$ để lượt kết thúc trong $N_s$ bước với xác suất dương. Lấy $N=\max_sN_s$ và $\varepsilon>0$ là nhỏ nhất của các xác suất đó; từ mọi trạng thái, lượt kết thúc trong $N$ bước với xác suất ít nhất $\varepsilon$, nên $\Pr(T>kN)\le(1-\varepsilon)^k$ và $\mathbb E[T]\le N\sum_{k\ge0}(1-\varepsilon)^k=N/\varepsilon<\infty$. Dưới $\pi_{\mathrm{nh}}$ trên xe đua, $\mathbb E[T]=3$ từ Mát.

### Hành lang đích–hố

Ví dụ 02.12 cho thấy chi phí mỗi bước đủ lớn làm kết thúc sớm có lợi. Trên một hành lang có hai điểm kết thúc, đích và hố, cùng hiện tượng cho một ngưỡng tính được bằng tay với $\gamma=1$.

::: example Ví dụ 02.14 (Hành lang đích–hố)
**Dữ kiện.** Một hành lang khép kín gồm mười nút. Hàng trên có năm nút từ trái sang phải: xuất phát $\mathrm S$, một nút trống, hố $\mathrm H$, một nút trống, đích $\mathrm G$. Hàng dưới có năm nút trống; nút đầu trái nối với $\mathrm S$, nút đầu phải nối với $\mathrm G$. Mỗi đoạn nối hai nút kề nhau là một bước. Tại mỗi nút chưa kết thúc, tác tử đi sang một nút kề, có thể quay lại; chuyển là tất định. $\mathrm H$ và $\mathrm G$ là trạng thái kết thúc. Mỗi bước nhận $-c$ với $c\ge0$, kể cả bước cuối; bước vào $\mathrm G$ nhận thêm $+10$; $\gamma=1$.

**Hai đường ngắn nhất.** Từ $\mathrm S$ đi hàng trên, sau $2$ bước tác tử rơi vào $\mathrm H$. Từ $\mathrm S$ xuống hàng dưới, qua năm nút rồi lên $\mathrm G$: $1+4+1=6$ bước.

**Hai lợi tức.** Gọi $G_{\mathrm G}$, $G_{\mathrm H}$ là lợi tức từ $\mathrm S$ theo đường ngắn nhất tới $\mathrm G$ và tới $\mathrm H$:
$$
\begin{aligned}
G_{\mathrm G}&=5\cdot(-c)+(10-c)=10-6c,\\
G_{\mathrm H}&=-2c .
\end{aligned}
$$
Với $c=1$: $4$ so với $-2$, đường tới đích hơn. Với $c=3$: $-8$ so với $-6$, đường vào hố hơn: đường tới đích vẫn nhận thêm $10$ nhưng chịu tổng chi phí $18$, còn đường vào hố chỉ chịu $6$.

**Kiểm tra lại.** Nút trống giữa $\mathrm H$ và $\mathrm G$ chỉ nối với hai trạng thái kết thúc, nên từ $\mathrm S$ không bao giờ tới được; mọi đường tới $\mathrm G$ đều đi hàng dưới.
:::

![Hành lang khép kín hình chữ nhật. Hàng trên từ trái sang phải: S, một nút trống, hố H đánh dấu chéo, một nút trống, đích G ghi Đích +10. Hàng dưới có năm nút trống, nối với S ở đầu trái và với G ở đầu phải. Đoạn từ S tới H được tô nét đứt, ghi 2 bước tới H; vòng dưới ghi 6 bước tới G.](img/lec-02/incentive-maze.svg)

Đoạn nét đứt là đường $2$ bước từ $\mathrm S$ vào $\mathrm H$, vòng dưới là đường $6$ bước tới $\mathrm G$; số bước đếm theo đoạn nối, không theo độ dài nét vẽ.

::: proposition Mệnh đề 02.22 (Ngưỡng đổi hành vi ở hành lang đích–hố)
**Giả thiết.** Hành lang của Ví dụ 02.14, với bước vào $\mathrm H$ nhận thêm $-c_{\mathrm H}$, $c_{\mathrm H}\ge0$; chi phí mỗi bước $c\ge0$; $\gamma=1$; chuyển tất định. Tác tử tối ưu chọn chính sách làm lớn nhất lợi tức kỳ vọng từ $\mathrm S$; lợi tức của quỹ đạo không kết thúc là giới hạn của tổng riêng.

**Kết luận.** Lợi tức kỳ vọng lớn nhất từ $\mathrm S$ là $M=\max\{10-6c,\ -2c-c_{\mathrm H}\}$. Với
$$
c^*=\frac{10+c_{\mathrm H}}{4},
$$
khi $c<c^*$ mọi chính sách tối ưu kết thúc tại $\mathrm G$ với xác suất $1$; khi $c>c^*$ mọi chính sách tối ưu kết thúc tại $\mathrm H$ với xác suất $1$; khi $c=c^*$ hai đường ngắn nhất cho cùng lợi tức.
:::

::: proof Chứng minh Mệnh đề 02.22
**Quỹ đạo kết thúc.** Quỹ đạo vào $\mathrm G$ sau $n\ge6$ bước có lợi tức $10-cn\le10-6c$, dấu bằng tại đường $6$ bước. Quỹ đạo vào $\mathrm H$ sau $n\ge2$ bước có lợi tức $-cn-c_{\mathrm H}\le-2c-c_{\mathrm H}$, dấu bằng tại đường $2$ bước.

**Quỹ đạo không kết thúc.** Tổng riêng sau $n$ bước là $-cn$. Khi $c>0$, giới hạn là $-\infty$; khi $c=0$, giới hạn là $0<10=M$. Trong cả hai trường hợp, lợi tức nhỏ hơn $M$.

**Chính sách bất kỳ.** Theo hai đoạn trên, mọi quỹ đạo có $G_0\le M$, nên với mọi chính sách, kể cả ngẫu nhiên, $\mathbb E[G_0]\le M$. Chính sách đi thẳng tới $\mathrm G$ cho $10-6c$, chính sách đi thẳng tới $\mathrm H$ cho $-2c-c_{\mathrm H}$; vậy giá trị lớn nhất là $M$.

**So sánh hai đường.**
$$
10-6c>-2c-c_{\mathrm H}\iff10+c_{\mathrm H}>4c\iff c<c^* .
$$

**Điểm kết thúc của chính sách tối ưu.** Giả sử $c<c^*$, nên $M=10-6c$. Mọi quỹ đạo vào $\mathrm H$ có $G_0\le-2c-c_{\mathrm H}<M$, và mọi quỹ đạo không kết thúc có $G_0<M$. Nếu một chính sách đặt xác suất dương vào tập các quỹ đạo như vậy, thì $G_0<M$ trên một biến cố xác suất dương và $G_0\le M$ ở mọi nơi, nên $\mathbb E[G_0]<M$. Vậy mọi chính sách tối ưu chắc chắn dừng tại $\mathrm G$. Trường hợp $c>c^*$ đối xứng, với $\mathrm H$ thay cho $\mathrm G$. $\square$
:::

![Đồ thị lợi tức G0 với gamma bằng 1 theo chi phí mỗi bước c từ 0 đến 4. Đường liền 10 trừ 6c ứng với đích, đi từ 10 xuống âm 14. Đường đứt âm 2c ứng với hố, đi từ 0 xuống âm 8. Hai đường cắt nhau tại c bằng 2,5, lợi tức âm 5.](img/lec-02/goal-hole-threshold.svg)

Đồ thị vẽ hai vế của phép so sánh hai đường khi $c_{\mathrm H}=0$. Đường của đích dốc $-6$ vì đường tới đích dài $6$ bước, đường của hố dốc $-2$; hai đường cắt nhau tại $c^*=2{,}5$, lợi tức $-5$. Phần thưởng thêm ở đích phải bù chi phí của bốn bước chênh lệch giữa hai đường, tức $10+c_{\mathrm H}>4c$; ngưỡng tăng theo phần thưởng ở đích và theo mức phạt hố. Kết quả nói về tác tử tối ưu: một tác tử đang học, còn chọn ngẫu nhiên một phần thời gian, có thể rơi vào hố khi $c<c^*$.

**Câu hỏi tự kiểm tra.**

1. Với trọng số $(1;\ 0{,}9;\ 0{,}81;\ 0{,}5;\dots)$, chỉ ra hai chuỗi và một phần thưởng $r$ làm (Đ.2) sai.
2. Trên xe đua với đèn báo, lịch sử $(0,\mathrm{nh},2,0,\mathrm{ch},1,0,\mathrm{ch},1,0)$ cho $\beta_3$ bằng bao nhiêu? Xác suất đèn sáng nếu người lái chọn nhanh ở bước $3$ là bao nhiêu?
3. Ở hành lang đích–hố với $c_{\mathrm H}=2$, tác tử tối ưu tới đích khi nào?

::: solution Lời giải câu hỏi tự kiểm tra
1. Hệ thức truy hồi với $j=3$ đòi $w_4=w_2w_3=0{,}729$, nhưng $w_4=0{,}5$. Lấy $d=(w_3,0,-w_1)=(0{,}81;\ 0;\ -1)$, tức $\sigma=(0{,}81;\ 0;\ 0)$ và $\sigma'=(0;\ 0;\ 1)$: $U(\sigma)=U(\sigma')=0{,}81$. Sau khi thêm $r$: $U([r,\sigma])=r+0{,}729$, $U([r,\sigma'])=r+0{,}5$. Hai chuỗi ngang nhau trở thành $[r,\sigma]\succ[r,\sigma']$, nên chiều "$\Leftarrow$" của (Đ.2) sai.
2. Sau lần nhanh, $\beta_1=\tfrac12$; sau hai lần chậm, $\beta_3=\tfrac18$. Nếu người lái chọn nhanh, đèn sáng với xác suất $\beta_3=\tfrac18$.
3. $c^*=\frac{10+2}{4}=3$; tác tử tối ưu tới đích khi $0\le c<3$.
:::

## Hướng dẫn đọc thêm và tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press: §3.1 (tr. 47–52) cho mục 2 và Nhận xét 02.2; §3.2 (tr. 53–54) cho mục 6.1; §3.3–3.4 (tr. 54–57) cho mục 2.3 và mục 4; §3.5 (tr. 58–61) cho mục 5; §16.5 (tr. 436–441) cho Tình huống 02.1 và mục 3.2; §17.3 (tr. 464–468) cho trạng thái niềm tin; §17.4 (tr. 469–472) cho phần thưởng thưa và thưởng mục tiêu phụ.
- Russell, S. và Norvig, P. (2020), *Artificial Intelligence: A Modern Approach*, ấn bản 4, Pearson: §17.1.1 (tr. 565–567) cho Định lý 02.21; §22.4.4 cho robot đá bóng ở Nhận xét 02.19.
- Klein, D. và Abbeel, P. (bài giảng trực tuyến), *CS188: Introduction to Artificial Intelligence*, University of California, Berkeley, bài giảng về quá trình quyết định Markov: xe đua ở Ví dụ 02.1.
- Szepesvári, C. (2010), *Algorithms for Reinforcement Learning*, Morgan & Claypool: §2.2, Ví dụ 1 (quản lý tồn kho) cho mục 1.2.
- Ng, A. Y., Harada, D. và Russell, S. (1999), "Policy invariance under reward transformations: Theory and application to reward shaping", *Proceedings of ICML*, tr. 278–287: Mệnh đề 02.20, điều kiện cần của định hình theo thế năng, xe đạp đạp vòng tròn.
- Clark, J. và Amodei, D. (2016), "Faulty reward functions in the wild", bài viết của OpenAI: thuyền đua CoastRunners ở mục 6.
- Christiano, P. F. và cộng sự (2017), "Deep reinforcement learning from human preferences", *Advances in Neural Information Processing Systems* 30: mục 6.3.
- Krakovna, V. và cộng sự (2020), "Specification gaming: the flip side of AI ingenuity", bài viết của DeepMind: mục 6.3.
- Mnih, V. và cộng sự (2015), "Human-level control through deep reinforcement learning", *Nature* 518, tr. 529–533: Tình huống 02.1.
- Tài liệu của thư viện Gymnasium, phiên bản 1.4.0, hàm `Env.step` và môi trường CartPole-v1: mục 1.2 và Tình huống 02.2.
- Bài giảng gốc của học phần (2025–2026), *Reinforcement Learning and Planning*, bài 2, Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội: tr. 51 cho xe đua (học phần bổ sung: Nóng–nhanh nhận $-10$, Quá nhiệt kết thúc); tr. 26–27 cho mê cung ở Ví dụ 02.10 và bảng năm tình huống ở Ví dụ 02.4.
- Giáo trình *Học máy thống kê*, chương Học tăng cường: thuật ngữ tiếng Việt và ký hiệu $\langle S,A,T,R,\gamma\rangle$.
