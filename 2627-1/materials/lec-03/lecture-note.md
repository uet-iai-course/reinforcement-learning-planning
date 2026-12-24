# Bài 03 — Phương trình Bellman

Ở Bài 02, giá trị của bốn chính sách tất định trên xe đua được tính, mỗi giá trị bằng một cách riêng; giá trị của chính sách chọn đều hai hành động thì chưa tính được. Câu hỏi trung tâm: khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách? Câu trả lời dùng bốn đối tượng:

- phương trình Bellman kỳ vọng, nối giá trị của một trạng thái với giá trị của các trạng thái kế;
- dạng ma trận của các phương trình đó và phép giải hệ tuyến tính;
- thứ tự giữa các chính sách và giá trị tối ưu;
- phương trình Bellman tối ưu và chính sách tham lam.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Viết phương trình Bellman kỳ vọng cho $v_\pi$, $q_\pi$ và hai hệ thức giữa $v_\pi$, $q_\pi$; kiểm một phương trình tại một trạng thái của xe đua.
2. Chỉ ra bước dùng tính Markov và bước dùng tính dừng của chính sách trong chứng minh phương trình Bellman.
3. Giải hệ phương trình Bellman của một chính sách bằng tay và bằng mã; ước lượng chi phí của phép giải.
4. Giải thích vì sao hệ có nghiệm duy nhất khi $\gamma<1$, và chỉ ra một chính sách làm hệ suy biến khi $\gamma=1$.
5. So sánh hai chính sách theo giá trị ở từng trạng thái; định nghĩa giá trị tối ưu và chính sách tối ưu.
6. Chứng nhận một chính sách là tối ưu bằng phương trình Bellman tối ưu và đọc chính sách tối ưu từ giá trị hành động tối ưu; nêu vì sao phương trình tối ưu không giải được bằng một hệ tuyến tính.

## Kiến thức tiên quyết

Số hiệu `02.k` chỉ ghi chú Bài 02, `03.k` chỉ ghi chú này.

- **Kỳ vọng toàn phần, chuỗi hình học, ma trận khả nghịch.** Nếu $Y$ nhận hữu hạn giá trị và $X$ bị chặn thì $\mathbb E[X\mid B]=\sum_y\Pr(Y=y\mid B)\,\mathbb E[X\mid Y=y,B]$, tổng trên các $y$ có $\Pr(Y=y\mid B)>0$. Với $0\le\gamma<1$, $\sum_{k\ge0}\gamma^k=\frac1{1-\gamma}$. Ma trận vuông $A$ khả nghịch khi và chỉ khi $Ax=0$ chỉ có nghiệm $x=0$; với $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ và $ad-bc\ne0$, $A^{-1}=\frac1{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$.
- **Tính Markov, MDP hữu hạn và hàm động lực** (Định nghĩa 02.3, 02.4, 02.7, 02.8). MDP hữu hạn là bộ $(\mathcal S,\mathcal A,p)$ với tập trạng thái không kết thúc $\mathcal S$, tập hành động hợp lệ $\mathcal A(s)$ và hàm động lực $p(s',r\mid s,a)=\Pr(S_{t+1}=s',R_{t+1}=r\mid S_t=s,A_t=a)$, như nhau ở mọi bước (tính dừng của $p$) và không đổi khi lấy điều kiện thêm theo các bước trước $t$; điều kiện sau là tính Markov của trạng thái. Từ $p$ suy ra $p(s'\mid s,a)=\sum_rp(s',r\mid s,a)$ và $r(s,a)=\sum_{s',r}r\,p(s',r\mid s,a)$. Lượt kết thúc khi trạng thái thuộc $\mathcal S^+\setminus\mathcal S$.
- **Lợi tức chiết khấu** (Định nghĩa 02.9, Mệnh đề 02.10). $G_t=\sum_{k\ge0}\gamma^kR_{t+k+1}$, với quy ước trạng thái kết thúc hấp thụ, phần thưởng $0$ sau khi kết thúc. Lợi tức thỏa $G_t=R_{t+1}+\gamma G_{t+1}$, và $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$ khi $\gamma<1$, $\lvert R_{t+1}\rvert\le R_{\max}$.
- **Chính sách trên trạng thái** (Định nghĩa 02.12, Nhận xét 02.13). Chính sách $\pi$ gán cho mỗi $s\in\mathcal S$ một phân phối $\pi(\cdot\mid s)$ trên $\mathcal A(s)$, không phụ thuộc thời điểm $t$ (**tính dừng** của chính sách); chính sách tất định viết $\pi(s)$.
- **Giá trị trạng thái và giá trị hành động** (Định nghĩa 02.14, 02.15, Nhận xét 02.16, 02.17). $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ và $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$, không phụ thuộc $t$; giá trị ở trạng thái kết thúc bằng $0$; với $\gamma<1$, $\lvert v_\pi\rvert,\lvert q_\pi\rvert\le R_{\max}/(1-\gamma)$. Dự đoán là tính $v_\pi$, $q_\pi$ của một $\pi$ cho trước; điều khiển là tìm chính sách có giá trị lớn nhất ở mọi trạng thái.

**Câu hỏi ôn nhanh.**

1. Với $\gamma=\tfrac12$, một quỹ đạo có $R_1=2$ và $G_1=3$. Tính $G_0$.
2. Một biến ngẫu nhiên $Y$ bằng $\mathrm M$ hoặc $\mathrm N$, mỗi giá trị với xác suất $\tfrac12$; $\mathbb E[X\mid Y=\mathrm M]=3{,}5$ và $\mathbb E[X\mid Y=\mathrm N]=2{,}5$. Tính $\mathbb E[X]$.
3. Tính nghịch đảo của $\begin{pmatrix}2&1\\0&1\end{pmatrix}$.

::: solution Lời giải câu hỏi ôn nhanh
1. Theo Mệnh đề 02.10(a), $G_0=R_1+\tfrac12G_1=2+1{,}5=3{,}5$.
2. Theo kỳ vọng toàn phần, $\mathbb E[X]=\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5=3$.
3. Định thức bằng $2\cdot1-1\cdot0=2$, nên nghịch đảo là $\tfrac12\begin{pmatrix}1&-1\\0&2\end{pmatrix}=\begin{pmatrix}1/2&-1/2\\0&1\end{pmatrix}$.
:::

## Bảng ký hiệu

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $\mathcal S$, $\mathcal S^+$ | tập trạng thái không kết thúc; thêm các trạng thái kết thúc | tập hữu hạn |
| $n$, $s_1,\dots,s_n$ | số trạng thái không kết thúc; một thứ tự cố định của chúng | số nguyên dương |
| $\mathcal A(s)$, $\mathcal R$ | tập hành động hợp lệ ở $s$; tập giá trị phần thưởng | tập hữu hạn |
| $S_t$, $A_t$, $R_{t+1}$ | trạng thái, hành động ở bước $t$; phần thưởng của chuyển từ $t$ sang $t+1$ | biến ngẫu nhiên |
| $p(s',r\mid s,a)$ | hàm động lực | xác suất |
| $p(s'\mid s,a)$, $r(s,a)$ | xác suất chuyển trạng thái; phần thưởng kỳ vọng một bước | $[0,1]$; $\mathbb R$ |
| $\gamma$, $G_t$, $R_{\max}$ | hệ số chiết khấu; lợi tức từ bước $t$; chặn của $\lvert R_{t+1}\rvert$ | $[0,1]$; biến ngẫu nhiên thực; $\mathbb R_{\ge0}$ |
| $\pi(a\mid s)$, $\pi(s)$ | chính sách trên trạng thái; hành động của chính sách tất định | phân phối trên $\mathcal A(s)$; phần tử của $\mathcal A(s)$ |
| $v_\pi$, $q_\pi$ | giá trị trạng thái, giá trị hành động của $\pi$ | hàm trên $\mathcal S^+$, trên cặp $(s,a)$ |
| $P_\pi$, $r_\pi$ | ma trận chuyển, vector phần thưởng của $\pi$ | $\mathbb R^{n\times n}$, $\mathbb R^n$ |
| $I$, $\mathbf 1$ | ma trận đơn vị; vector toàn số $1$ | $\mathbb R^{n\times n}$, $\mathbb R^n$ |
| $\lVert x\rVert_\infty$ | chuẩn cực đại $\max_i\lvert x_i\rvert$ | số thực không âm |
| $v_*$, $q_*$ | giá trị trạng thái tối ưu, giá trị hành động tối ưu | như $v_\pi$, $q_\pi$ |

$\mathbb E_\pi$ là kỳ vọng khi hành động theo $\pi$ và phản hồi theo $p$. Một hàm trên $\mathcal S$ được viết thành vector cột theo thứ tự $s_1,\dots,s_n$, ở xe đua theo thứ tự $(\mathrm M;\mathrm N)$; bất đẳng thức giữa hai vector hiểu theo từng thành phần. Giáo trình *Học máy thống kê* ghi $V^\pi$ cho $v_\pi$, $V^*$ cho $v_*$ và $T(s,a,s')$ cho $p(s'\mid s,a)$.

<!-- note-topic-id: lec-03-topic-01 -->
## 1. Bài toán đánh giá chính sách khi biết mô hình

Định nghĩa 02.14 cho giá trị của chính sách $\pi$ tại trạng thái $s$ là $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, kỳ vọng của lợi tức khi xuất phát ở $s$ và hành động theo $\pi$. Trên xe đua với $\gamma=\tfrac12$, mỗi giá trị như vậy ở Bài 02 được tính bằng một cách riêng. Ví dụ 02.9 cho $v_{\pi_1}(\mathrm M)=3{,}5$ bằng một chuỗi hình học, vì dưới $\pi_1$ xe sang Mát hay Nóng với xác suất $\tfrac12$ dù đang ở đâu. Ví dụ 02.10 cho $v_{\pi_{\mathrm{nh}}}(\mathrm M)=-\tfrac23$ bằng cách liệt kê số bước xe ở lại Mát trước khi sang Nóng.

Chính sách chọn đều, ở mỗi trạng thái lái chậm hay nhanh với xác suất $\tfrac12$, không có cấu trúc nào như vậy. Từ Mát, xe sang Nóng với xác suất $\tfrac14$; từ Nóng, xe quá nhiệt với xác suất $\tfrac12$. Phân phối của trạng thái đổi sau mỗi bước, và số bước trước khi kết thúc cũng ngẫu nhiên.

Bài toán của chương là **đánh giá chính sách** (policy evaluation): cho MDP hữu hạn với hàm động lực $p$, chính sách $\pi$ và hệ số chiết khấu $\gamma$, tính $v_\pi(s)$ ở mọi trạng thái $s$. Đây là bài toán dự đoán của Nhận xét 02.17 khi biết đúng $p$. Để giải nó rồi chọn được chính sách tốt nhất, chúng ta cần bốn việc:

- viết giá trị của một trạng thái theo giá trị của các trạng thái kế, bằng một phương trình đúng với mọi chính sách;
- gom các phương trình của mọi trạng thái thành một hệ tuyến tính và chứng minh hệ có đúng một nghiệm;
- giải hệ bằng một thuật toán cho MDP hữu hạn bất kỳ, kèm chi phí;
- so sánh các chính sách bằng giá trị và đặc trưng chính sách tốt nhất bằng một phương trình.

![Bốn khối nối bằng mũi tên từ trái sang phải. Khối 1: bài toán giá trị khi biết mô hình. Khối 2: phương trình Bellman kỳ vọng. Khối 3: giải hệ tuyến tính. Khối 4: phương trình Bellman tối ưu.](img/lec-03/chapter-structure.svg)

Mũi tên chỉ thứ tự phụ thuộc: hệ tuyến tính gom các phương trình của khối 2, và phương trình tối ưu ở khối 4 so sánh mọi chính sách bằng giá trị tính ở khối 3.

### 1.1 Từ xe đua của Bài 02

::: example Ví dụ 03.1 (Xe đua và năm chính sách; Klein và Abbeel, CS188)
Nhắc lại: Ví dụ 02.1 và 02.5.

**Môi trường.** Trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$); $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ là trạng thái kết thúc và $v(\mathrm Q)=0$. Ở $\mathrm M$ và $\mathrm N$, người lái chọn chậm ($\mathrm{ch}$) hoặc nhanh ($\mathrm{nh}$). Hàm động lực:

| $s$ | $a$ | $s'$ | $r$ | $p(s',r\mid s,a)$ |
|---|---|---|---:|---:|
| $\mathrm M$ | chậm | $\mathrm M$ | $1$ | $1$ |
| $\mathrm M$ | nhanh | $\mathrm M$ | $2$ | $\tfrac12$ |
| $\mathrm M$ | nhanh | $\mathrm N$ | $2$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm M$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm N$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | nhanh | $\mathrm Q$ | $-10$ | $1$ |

Do đó $r(\mathrm M,\mathrm{ch})=1$, $r(\mathrm M,\mathrm{nh})=2$, $r(\mathrm N,\mathrm{ch})=1$, $r(\mathrm N,\mathrm{nh})=-10$.

**Năm chính sách.**

| Chính sách | Ở $\mathrm M$ | Ở $\mathrm N$ |
|---|---|---|
| $\pi_1$ | nhanh | chậm |
| $\pi_{\mathrm{ch}}$ (luôn chậm) | chậm | chậm |
| $\pi_{\mathrm{nh}}$ (luôn nhanh) | nhanh | nhanh |
| $\pi_2$ | chậm | nhanh |
| $\pi_{\mathrm{deu}}$ (chọn đều) | mỗi hành động $\tfrac12$ | mỗi hành động $\tfrac12$ |

Chính sách $\pi_2$ là chính sách $\pi'$ của Bài tập 02.7.

**Giá trị đã biết**, với $\gamma=\tfrac12$:

| Chính sách | $v_\pi(\mathrm M)$ | $v_\pi(\mathrm N)$ | Cách tính ở Bài 02 |
|---|---:|---:|---|
| $\pi_1$ | $3{,}5$ | $2{,}5$ | chuỗi hình học (Ví dụ 02.9) |
| $\pi_{\mathrm{ch}}$ | $2$ | $2$ | phần thưởng $1$ ở mọi bước (Ví dụ 02.10) |
| $\pi_{\mathrm{nh}}$ | $-\tfrac23$ | $-10$ | liệt kê số bước ở lại Mát (Ví dụ 02.10) |
| $\pi_2$ | $2$ | $-10$ | từ Mát lái chậm mãi; từ Nóng quá nhiệt ngay (Bài tập 02.7) |
| $\pi_{\mathrm{deu}}$ | ? | ? | — |

**Đọc bảng.** Chính sách chọn đều không có tính chất riêng nào mà cột cuối dùng cho bốn dòng trên.
:::

![Đồ thị chuyển của xe đua. Ba nút Mát, Nóng, Quá nhiệt. Từ Mát: cạnh chậm quay về Mát, xác suất 1, phần thưởng 1; cạnh nhanh về Mát xác suất một nửa và sang Nóng xác suất một nửa, phần thưởng 2. Từ Nóng: cạnh chậm về Mát xác suất một nửa và ở lại Nóng xác suất một nửa, phần thưởng 1; cạnh nhanh sang Quá nhiệt, xác suất 1, phần thưởng âm 10. Quá nhiệt là trạng thái kết thúc.](img/lec-03/racing-mdp.svg)

Mỗi cạnh của đồ thị là một dòng của bảng hàm động lực, ghi hành động, xác suất và phần thưởng. Một chính sách chọn, ở mỗi nút Mát hay Nóng, xác suất đi theo cạnh chậm và cạnh nhanh; $\pi_{\mathrm{deu}}$ đi theo mỗi cạnh với xác suất $\tfrac12$.

### 1.2 Ứng dụng

Bài toán tính giá trị của một chính sách khi biết hàm động lực $p$ xuất hiện trong các ứng dụng sau.

- **Quản lý tồn kho** (Szepesvári 2010, §2.2, Ví dụ 1). Trạng thái là lượng hàng trong kho mỗi tối, từ $0$ tới sức chứa; hành động là lượng hàng đặt thêm; phần thưởng của một ngày là doanh thu bán hàng trừ chi phí đặt hàng và chi phí giữ hàng. Nhu cầu các ngày độc lập và cùng phân phối, nên lượng hàng ngày mai chỉ phụ thuộc lượng hàng hôm nay, lượng đặt và nhu cầu. Với một quy tắc đặt hàng cố định, giá trị của một mức tồn hôm nay bằng kỳ vọng của phần thưởng hôm nay cộng giá trị chiết khấu của mức tồn ngày mai.
- **Chọn nước đi bằng nhìn trước một bước** (Bertsekas 2020, §1.1). Chương trình chơi backgammon của Tesauro dùng một mạng nơ-ron cho giá trị của mỗi thế cờ và chọn nước bằng cách nhìn trước một hoặc hai nước, đánh giá thế cờ kế bằng mạng đó. Trạng thái là thế cờ, hành động là nước đi, phần thưởng là kết quả ván. Đại lượng được so giữa các nước là phần thưởng một bước cộng giá trị của thế cờ kế. AlphaZero cũng chọn nước bằng tìm kiếm nhìn trước, dùng một mạng giá trị đã huấn luyện để đánh giá các thế cờ ở cuối phép tìm kiếm.

**Câu hỏi tự kiểm tra.**

1. Dưới chính sách chọn đều, xuất phát ở Mát, tính phần thưởng kỳ vọng của bước đầu và của bước thứ hai. Vì sao hai số khác nhau?
2. Trong bài toán tồn kho, nếu nhu cầu ngày mai phụ thuộc nhu cầu hôm nay, cần thêm gì vào trạng thái để giá trị của một trạng thái được xác định?

::: solution Lời giải câu hỏi tự kiểm tra
1. Bước đầu: $\mathbb E[R_1]=\tfrac12\cdot1+\tfrac12\cdot2=1{,}5$. Sau một bước, xe ở Mát với xác suất $\tfrac12+\tfrac14=\tfrac34$ và ở Nóng với xác suất $\tfrac14$. Ở Nóng, phần thưởng kỳ vọng một bước là $\tfrac12\cdot1+\tfrac12\cdot(-10)=-4{,}5$, nên $\mathbb E[R_2]=\tfrac34\cdot1{,}5+\tfrac14\cdot(-4{,}5)=0$. Hai số khác nhau vì phân phối của trạng thái đổi sau mỗi bước.
2. Nhu cầu hôm nay: hai ngày cùng mức tồn nhưng khác nhu cầu hôm nay cho hai phân phối khác nhau của lượng hàng ngày mai. Thêm nhu cầu hôm nay vào trạng thái, để trạng thái có tính Markov theo Định nghĩa 02.4.
:::

Cách của Ví dụ 02.9 cần phân phối của trạng thái như nhau từ bước $1$; cách của Ví dụ 02.10 cần mọi quỹ đạo chỉ khác nhau ở một số nguyên ngẫu nhiên. Chính sách chọn đều không thỏa điều kiện nào trong hai điều kiện đó.

<!-- note-topic-id: lec-03-topic-02 -->
## 2. Phương trình Bellman kỳ vọng

Dưới $\pi_1$, xuất phát ở Mát, xe lái nhanh, nhận phần thưởng $2$ rồi ở lại Mát hoặc sang Nóng, mỗi khả năng với xác suất $\tfrac12$. Theo Mệnh đề 02.10(a), lợi tức tách thành $G_0=R_1+\tfrac12G_1$ trên mọi quỹ đạo. Nếu kỳ vọng của $G_1$ sau khi xe tới Mát bằng $v_{\pi_1}(\mathrm M)$ và sau khi xe tới Nóng bằng $v_{\pi_1}(\mathrm N)$, thì giá trị ở Mát được kiểm bằng một dòng, không cần chuỗi của Ví dụ 02.9.

### 2.1 Một bước trên xe đua

![Đồ thị xe đua dưới chính sách pi 1. Nút Mát ghi giá trị 3,5, cạnh nhanh đi về Mát và sang Nóng. Nút Nóng ghi giá trị 2,5, cạnh chậm đi về Mát và ở lại Nóng. Nút Quá nhiệt ghi giá trị 0; cạnh nhanh từ Nóng tới Quá nhiệt vẽ nét đứt, không được chọn dưới pi 1.](img/lec-03/racing-values.svg)

Hình ghi giá trị của $\pi_1$ ở mỗi nút, lấy từ Ví dụ 02.9. Mỗi nút Mát, Nóng có đúng một hành động được $\pi_1$ chọn, và mỗi hành động đó có hai cạnh phản hồi, mỗi cạnh xác suất $\tfrac12$.

::: example Ví dụ 03.2 (Một bước từ Mát dưới $\pi_1$)
**Dữ kiện.** Xe đua với $\gamma=\tfrac12$. Chính sách $\pi_1$ chọn nhanh ở Mát và chậm ở Nóng. Hàm động lực: $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$ và $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$. Theo Ví dụ 02.9, $v_{\pi_1}(\mathrm M)=3{,}5$ và $v_{\pi_1}(\mathrm N)=2{,}5$.

**Tầng hành động.** Ở Mát, $\pi_1(\mathrm{nh}\mid\mathrm M)=1$, nên chỉ có nhánh nhanh.

**Tầng phản hồi.** Nhánh nhanh có hai phản hồi $(\mathrm M,2)$ và $(\mathrm N,2)$, mỗi phản hồi xác suất $\tfrac12$. Mỗi phản hồi góp phần thưởng của nó cộng $\gamma$ lần giá trị của trạng thái kế:
$$
\begin{aligned}
&\tfrac12\bigl[2+\tfrac12\cdot3{,}5\bigr]+\tfrac12\bigl[2+\tfrac12\cdot2{,}5\bigr]\\
&\quad=2+\tfrac12\bigl(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5\bigr)\\
&\quad=2+\tfrac12\cdot3=3{,}5 .
\end{aligned}
$$

**Kết quả.** Vế phải bằng $v_{\pi_1}(\mathrm M)=3{,}5$. Tại Nóng, $\pi_1$ chọn chậm, hai phản hồi $(\mathrm M,1)$, $(\mathrm N,1)$ cho $1+\tfrac12\bigl(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5\bigr)=1+\tfrac12\cdot3=2{,}5=v_{\pi_1}(\mathrm N)$.

:::

![Cây một bước từ Mát dưới pi 1. Gốc là trạng thái Mát. Tầng thứ nhất có nhánh nhanh, do pi 1 chọn với xác suất 1; nhánh chậm vẽ mờ. Từ nhánh nhanh, tầng thứ hai có hai nhánh phản hồi, mỗi nhánh xác suất một nửa và phần thưởng 2: một nhánh tới Mát có giá trị 3,5, một nhánh tới Nóng có giá trị 2,5.](img/lec-03/one-step-tree.svg)

Cây có hai tầng. Tầng trên là lựa chọn của tác tử, mang trọng số $\pi_1(a\mid\mathrm M)$; tầng dưới là phản hồi của môi trường, mang trọng số $p(s',r\mid\mathrm M,\mathrm{nh})$. Mỗi lá góp $r+\gamma v_{\pi_1}(s')$, và giá trị ở gốc là trung bình có trọng số của các lá: đó là dòng thay số của Ví dụ 03.2.

### 2.2 Giá trị hành động và giá trị trạng thái

Phép tính của Ví dụ 03.2 gồm ba việc: tách lợi tức thành phần thưởng đầu và phần còn lại, lấy kỳ vọng theo hai tầng của cây, và thay kỳ vọng của phần còn lại bằng giá trị của trạng thái kế. Việc thứ nhất là Mệnh đề 02.10(a), một đẳng thức trên từng quỹ đạo.

![Dòng thời gian các phần thưởng R t+1, R t+2, R t+3 và tiếp theo. Một ngoặc ôm mọi phần thưởng, ghi G t. Một ngoặc ngắn hơn ôm từ R t+2 trở đi, ghi G t+1, nhân với gamma. Dòng dưới ghi G t bằng R t+1 cộng gamma G t+1.](img/lec-03/return-split.svg)

Ngoặc dưới ôm đúng các số hạng của $G_{t+1}$, mỗi số hạng mang thêm một thừa số $\gamma$.

Việc thứ hai dùng kỳ vọng toàn phần hai lần. Gọi $H_t=(S_0,A_0,R_1,S_1,\dots,R_t,S_t)$ là lịch sử tới bước $t$, gồm mọi trạng thái, hành động và phần thưởng đã xảy ra.

::: lemma Bổ đề 03.1 (Hai tầng kỳ vọng)
**Giả thiết.** MDP hữu hạn $(\mathcal S,\mathcal A,p)$; $X$ là một biến ngẫu nhiên bị chặn, xác định trên quỹ đạo; $h_t$ là một lịch sử kết thúc ở $s\in\mathcal S$ với $\Pr(H_t=h_t)>0$.

**Kết luận.** (a) Nếu ở bước $t$ tác tử chọn $A_t$ theo chính sách $\pi$ trên trạng thái, thì
$$
\mathbb E[X\mid H_t=h_t]=\sum_{a\in\mathcal A(s)}\pi(a\mid s)\,\mathbb E[X\mid H_t=h_t,A_t=a],
$$
tổng lấy trên các $a$ có $\pi(a\mid s)>0$.

(b) Với mọi cách chọn $A_t$ và mọi $a$ có $\Pr(H_t=h_t,A_t=a)>0$,
$$
\mathbb E[X\mid H_t=h_t,A_t=a]=\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}p(s',r\mid s,a)\,\mathbb E[X\mid H_t=h_t,A_t=a,S_{t+1}=s',R_{t+1}=r],
$$
tổng lấy trên các $(s',r)$ có $p(s',r\mid s,a)>0$.
:::

::: proof Chứng minh Bổ đề 03.1
**Tầng hành động.** $A_t$ nhận hữu hạn giá trị. Kỳ vọng toàn phần với điều kiện nền $\{H_t=h_t\}$ cho tổng có trọng số $\Pr(A_t=a\mid H_t=h_t)$; theo Định nghĩa 02.12, trọng số này bằng $\pi(a\mid s)$, vì $h_t$ kết thúc ở $s$.

**Tầng phản hồi.** Cặp $(S_{t+1},R_{t+1})$ nhận hữu hạn giá trị. Kỳ vọng toàn phần với điều kiện nền $\{H_t=h_t,A_t=a\}$ cho tổng có trọng số $\Pr(S_{t+1}=s',R_{t+1}=r\mid H_t=h_t,A_t=a)$; theo Định nghĩa 02.7 và 02.8, trọng số này bằng $p(s',r\mid s,a)$. $\square$
:::

Ghép hai tầng, bộ $(a,s',r)$ mang trọng số $\pi(a\mid s)\,p(s',r\mid s,a)$, đúng tích trọng số trên một đường đi từ gốc tới lá của cây một bước. Các kỳ vọng ở vế phải còn lấy điều kiện theo cả lịch sử $h_t$.

Việc thứ ba là bỏ lịch sử. Khi xe tới Mát ở bước $1$, xe ở cùng trạng thái và người lái theo cùng chính sách như ở bước $0$; hàm động lực $p$ cũng không đổi. Một cách trực quan, từ trạng thái kế quá trình bắt đầu lại, nên kỳ vọng của phần lợi tức còn lại chỉ phụ thuộc trạng thái đó.

::: lemma Bổ đề 03.2 (Tính Markov của phần tương lai)
**Giả thiết.** MDP hữu hạn $(\mathcal S,\mathcal A,p)$ với trạng thái kết thúc hấp thụ (Định nghĩa 02.9); chính sách $\pi$ trên trạng thái; phân phối đầu bất kỳ; $\lvert R_{t+1}\rvert\le R_{\max}$ và $0\le\gamma<1$. Lịch sử $h_t$ kết thúc ở $s\in\mathcal S$ và có xác suất dương.

**Kết luận.** (a) Nếu tác tử theo $\pi$ ở mọi bước từ $t$ trở đi, thì với mọi $K\ge1$, phân phối có điều kiện của $K$ bộ $(A_{t+i},R_{t+i+1},S_{t+i+1})$, $0\le i<K$, khi biết $H_t=h_t$, trùng với phân phối của $K$ bộ $(A_i,R_{i+1},S_{i+1})$ đầu tiên của quá trình xuất phát ở $s$ và theo $\pi$.

(b) Với cùng giả thiết như (a), $\mathbb E_\pi[G_t\mid H_t=h_t]=v_\pi(s)$.

(c) Nếu tác tử theo $\pi$ ở mọi bước, thì $\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s)$ với mọi $t$ có $\Pr_\pi(S_t=s)>0$.

(d) Nếu tác tử theo $\pi$ từ bước $t+1$ trở đi và $a\in\mathcal A(s)$ thỏa $\Pr(H_t=h_t,A_t=a)>0$, thì $\mathbb E[G_t\mid H_t=h_t,A_t=a]=q_\pi(s,a)$; nếu tác tử theo $\pi$ ở mọi bước và $\Pr_\pi(S_t=s,A_t=a)>0$, thì $\mathbb E_\pi[G_t\mid S_t=s,A_t=a]=q_\pi(s,a)$.
:::

::: proof Ý tưởng chứng minh Bổ đề 03.2
Phần (a) là chỗ dùng giả thiết. Xác suất có điều kiện của $K$ bộ đã cho, khi biết $H_t=h_t$, là tích xen kẽ các thừa số $\pi(a_{t+i}\mid s_{t+i})$ và $p(s_{t+i+1},r_{t+i+1}\mid s_{t+i},a_{t+i})$, như ở Ví dụ 02.8. Tích đó chỉ chứa trạng thái hiện tại của từng bước, nhờ tính Markov, và chứa cùng hàm $\pi$, cùng hàm $p$ ở mọi bước, nhờ tính dừng; vì vậy nó bằng tích của quá trình xuất phát ở $s$. Phần (b) áp dụng (a) cho lợi tức cắt sau $K$ bước, rồi cho $K\to\infty$: phần bị cắt không vượt quá $\gamma^KR_{\max}/(1-\gamma)$ trên mọi quỹ đạo. Phần (c) lấy trung bình (b) theo các lịch sử kết thúc ở $s$; phần (d) lặp lại (a), (b) với hành động đầu ấn định. $\square$
:::

Ở xe đua, phần (b) với $t=1$ và $h_1=(\mathrm M,\mathrm{nh},2,\mathrm M)$ cho $\mathbb E_{\pi_1}[G_1\mid H_1=h_1]=v_{\pi_1}(\mathrm M)=3{,}5$, đúng giả định mà Ví dụ 03.2 đã dùng.

Ba việc trên cho hệ thức đầu tiên, giữa giá trị hành động và giá trị trạng thái. Theo Định nghĩa 02.15, $q_\pi(s,a)$ là kỳ vọng của lợi tức trong quá trình xuất phát ở $s$, hành động đầu là $a$, mọi hành động sau theo $\pi$.

::: proposition Mệnh đề 03.3 ($q_\pi$ theo $v_\pi$)
**Giả thiết.** Như Bổ đề 03.2; $s\in\mathcal S$, $a\in\mathcal A(s)$, kể cả khi $\pi(a\mid s)=0$.

**Kết luận.**
$$
q_\pi(s,a)=\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr]=r(s,a)+\gamma\sum_{s'\in\mathcal S}p(s'\mid s,a)\,v_\pi(s').
\tag{2.1}
$$
:::

::: proof Chứng minh Mệnh đề 03.3
Xét quá trình xuất phát ở $s$ với $A_0=a$, mọi hành động sau theo $\pi$; khi đó $H_0=(s)$ và $q_\pi(s,a)=\mathbb E[G_0\mid H_0=(s),A_0=a]$.
$$
\begin{aligned}
q_\pi(s,a)&=\mathbb E\bigl[R_1+\gamma G_1\mid H_0=(s),A_0=a\bigr]\\
&=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\,\mathbb E\bigl[G_1\mid H_1=(s,a,r,s')\bigr]\Bigr]\\
&=\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr].
\end{aligned}
$$
Dòng đầu dùng Mệnh đề 02.10(a). Dòng thứ hai dùng Bổ đề 03.1(b) với $X=R_1+\gamma G_1$; trong nhóm $\{S_1=s',R_1=r\}$, $R_1=r$ đi ra ngoài kỳ vọng. Dòng cuối dùng Bổ đề 03.2(b) tại $t=1$, vì từ bước $1$ tác tử theo $\pi$; khi $s'$ là trạng thái kết thúc, $G_1=0=v_\pi(s')$. Dạng thứ hai của (2.1) tách tổng thành $\sum_{s',r}r\,p(s',r\mid s,a)=r(s,a)$ và $\gamma\sum_{s'}v_\pi(s')\sum_rp(s',r\mid s,a)=\gamma\sum_{s'}p(s'\mid s,a)\,v_\pi(s')$, rồi bỏ các trạng thái kết thúc, nơi $v_\pi=0$. $\square$
:::

Giá trị của hành động $a$ ở $s$ bằng $r(s,a)$ cộng $\gamma$ lần giá trị kỳ vọng của trạng thái kế. Chính sách chỉ có mặt qua $v_\pi(s')$, vì hành động đầu đã ấn định.

::: example Ví dụ 03.3 (Giá trị hành động từ giá trị trạng thái)
**Dữ kiện.** Xe đua với $\gamma=\tfrac12$; $v_{\pi_1}(\mathrm M)=3{,}5$, $v_{\pi_1}(\mathrm N)=2{,}5$; $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$ và $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$.

**Chậm ở Mát.** Một phản hồi $(\mathrm M,1)$ với xác suất $1$. Theo (2.1),
$$
q_{\pi_1}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot3{,}5=2{,}75 .
$$

**Nhanh ở Nóng.** Một phản hồi $(\mathrm Q,-10)$, và $v_{\pi_1}(\mathrm Q)=0$:
$$
q_{\pi_1}(\mathrm N,\mathrm{nh})=-10+\tfrac12\cdot0=-10 .
$$

**Kiểm tra lại.** Ví dụ 02.11 cho $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$ bằng cách cộng chuỗi phần thưởng kỳ vọng $1,\ 2,\ 1{,}5,\ 1{,}5,\dots$; (2.1) cho cùng số trong một dòng, vì phần chuỗi từ bước $1$ đã được gói trong $v_{\pi_1}(\mathrm M)$.
:::

![Cây một bước từ Mát với hành động đầu là chậm. Gốc là Mát; tầng thứ nhất chỉ có nhánh chậm, được ấn định. Từ nhánh chậm có một nhánh phản hồi, xác suất 1, phần thưởng 1, về Mát có giá trị 3,5. Dưới cây ghi q của Mát, chậm bằng 2,75.](img/lec-03/one-step-tree-slow.svg)

So với cây của Ví dụ 03.2, tầng hành động chỉ còn nhánh chậm, được ấn định chứ không do $\pi_1$ chọn, nên không có trọng số $\pi_1$. Lá duy nhất góp $1+\tfrac12\cdot3{,}5$, đúng dòng tính $q_{\pi_1}(\mathrm M,\mathrm{ch})$.

Chiều ngược lại gom các giá trị hành động thành giá trị trạng thái bằng tầng hành động.

::: proposition Mệnh đề 03.4 ($v_\pi$ theo $q_\pi$)
**Giả thiết.** Như Bổ đề 03.2; $s\in\mathcal S$.

**Kết luận.**
$$
v_\pi(s)=\sum_{a\in\mathcal A(s)}\pi(a\mid s)\,q_\pi(s,a).
\tag{2.2}
$$
:::

::: proof Chứng minh Mệnh đề 03.4
Trong quá trình xuất phát ở $s$ và theo $\pi$, Bổ đề 03.1(a) với $X=G_0$, $h_0=(s)$ cho $v_\pi(s)=\sum_a\pi(a\mid s)\,\mathbb E_\pi[G_0\mid H_0=(s),A_0=a]$, tổng trên các $a$ có $\pi(a\mid s)>0$. Theo Bổ đề 03.2(d) tại $t=0$, mỗi kỳ vọng có điều kiện bằng $q_\pi(s,a)$. Các $a$ có $\pi(a\mid s)=0$ góp $0\cdot q_\pi(s,a)=0$, nên tổng lấy được trên toàn bộ $\mathcal A(s)$. $\square$
:::

Với $\pi_1$ ở Mát, (2.2) cho $v_{\pi_1}(\mathrm M)=0\cdot2{,}75+1\cdot q_{\pi_1}(\mathrm M,\mathrm{nh})$, và $q_{\pi_1}(\mathrm M,\mathrm{nh})=3{,}5$ là phép tính của Ví dụ 03.2: chính sách tất định chọn đúng một giá trị hành động.

<!-- note-topic-id: lec-03-topic-03 -->
### 2.3 Phương trình Bellman cho $v_\pi$ và $q_\pi$

Thế (2.1) vào (2.2), giá trị của một trạng thái được viết chỉ bằng giá trị của các trạng thái kế, như ở Ví dụ 03.2.

::: theorem Định lý 03.5 (Phương trình Bellman kỳ vọng cho $v_\pi$)
**Giả thiết.** MDP hữu hạn $(\mathcal S,\mathcal A,p)$, tức trạng thái có tính Markov và hàm động lực không đổi theo thời gian; chính sách $\pi$ trên trạng thái; $\lvert R_{t+1}\rvert\le R_{\max}$ và $0\le\gamma<1$.

**Kết luận.** Với mọi $s\in\mathcal S$,
$$
v_\pi(s)=\sum_{a\in\mathcal A(s)}\underbrace{\pi(a\mid s)}_{\text{(1)}}\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}\underbrace{p(s',r\mid s,a)}_{\text{(2)}}\bigl[\underbrace{r}_{\text{(3)}}+\underbrace{\gamma\,v_\pi(s')}_{\text{(4)}}\bigr],
\tag{2.3}
$$
với $v_\pi(s')=0$ khi $s'$ là trạng thái kết thúc.
:::

Bốn thành phần của (2.3) là: (1) xác suất tác tử chọn $a$, tầng hành động; (2) xác suất môi trường trả $(s',r)$, tầng phản hồi; (3) phần thưởng của bước đầu; (4) giá trị của trạng thái kế, chiết khấu một lần. Phương trình (2.3) gọi là **phương trình Bellman kỳ vọng** (Bellman expectation equation).

::: proof Chứng minh Định lý 03.5
Lộ trình: tách lợi tức ở bước đầu, lấy kỳ vọng theo hai tầng của Bổ đề 03.1, rồi thay kỳ vọng của phần còn lại bằng $v_\pi(s')$ theo Bổ đề 03.2(b). Cố định $s\in\mathcal S$ và xét quá trình xuất phát ở $s$, theo $\pi$; khi đó $H_0=(s)$ và $v_\pi(s)=\mathbb E_\pi[G_0\mid S_0=s]$. Mọi lợi tức bị chặn bởi $R_{\max}/(1-\gamma)$ (Mệnh đề 02.10(b)), nên mọi kỳ vọng dưới đây tồn tại.
$$
\begin{aligned}
v_\pi(s)&=\mathbb E_\pi[R_1+\gamma G_1\mid S_0=s]\\
&=\sum_a\pi(a\mid s)\,\mathbb E_\pi[R_1+\gamma G_1\mid S_0=s,A_0=a]\\
&=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\,\mathbb E_\pi\bigl[G_1\mid H_1=(s,a,r,s')\bigr]\Bigr]\\
&=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr].
\end{aligned}
$$

**Tách lợi tức.** Dòng đầu là Mệnh đề 02.10(a), $G_0=R_1+\gamma G_1$ trên mọi quỹ đạo.

**Tầng hành động.** Dòng thứ hai là Bổ đề 03.1(a) với $X=R_1+\gamma G_1$.

**Tầng phản hồi.** Dòng thứ ba là Bổ đề 03.1(b); trong nhóm $\{S_1=s',R_1=r\}$, phần thưởng $R_1=r$ đi ra ngoài kỳ vọng.

**Phần tương lai.** Lịch sử $H_1=(s,a,r,s')$ kết thúc ở $s'$, và từ bước $1$ tác tử theo $\pi$. Với $s'\in\mathcal S$, Bổ đề 03.2(b) tại $t=1$ cho $\mathbb E_\pi[G_1\mid H_1=(s,a,r,s')]=v_\pi(s')$; với $s'$ kết thúc, $G_1=0=v_\pi(s')$. Đó là dòng cuối.

Các số hạng có $\pi(a\mid s)=0$ hay $p(s',r\mid s,a)=0$ bằng $0$, nên tổng lấy được trên toàn bộ $\mathcal A(s)$, $\mathcal S^+$, $\mathcal R$. $\square$
:::

Vế phải của (2.3) chỉ chứa $n$ số $v_\pi(s_1),\dots,v_\pi(s_n)$, nên với $n$ trạng thái không kết thúc, (2.3) là $n$ phương trình cho $n$ ẩn. Tại Mát dưới $\pi_1$, tổng theo $a$ chỉ còn $a=\mathrm{nh}$ và tổng theo $(s',r)$ có hai số hạng, đúng phép tính của Ví dụ 03.2.

Thế (2.2) tại trạng thái kế vào (2.1), ta được một phương trình chỉ chứa $q_\pi$.

::: corollary Hệ quả 03.6 (Phương trình Bellman kỳ vọng cho $q_\pi$)
**Giả thiết.** Như Định lý 03.5.

**Kết luận.** Với mọi $s\in\mathcal S$ và $a\in\mathcal A(s)$,
$$
q_\pi(s,a)=\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}p(s',r\mid s,a)\Bigl[r+\gamma\sum_{a'\in\mathcal A(s')}\pi(a'\mid s')\,q_\pi(s',a')\Bigr],
\tag{2.4}
$$
với tổng trong ngoặc bằng $0$ khi $s'$ là trạng thái kết thúc.
:::

::: proof Chứng minh Hệ quả 03.6
Với $s'\in\mathcal S$, Mệnh đề 03.4 cho $v_\pi(s')=\sum_{a'}\pi(a'\mid s')\,q_\pi(s',a')$; với $s'$ kết thúc, $v_\pi(s')=0$, bằng tổng rỗng. Thay vào dạng thứ nhất của (2.1) ta được (2.4). $\square$
:::

Trong (2.4), $a$ là hành động ở bước $t$, đã ấn định, còn $a'$ là hành động chính sách chọn ở bước $t+1$, nên trọng số là $\pi(a'\mid s')$. Tổng ngoài mang xác suất của môi trường, tổng trong mang xác suất của chính sách, theo thứ tự ngược với (2.3). Xe đua có hai phương trình (2.3) và bốn phương trình (2.4), một cho mỗi cặp $(s,a)$.

![Hai sơ đồ cập nhật. Vòng tròn rỗng là trạng thái, chấm tròn đặc là cặp trạng thái–hành động. Bên trái, sơ đồ của v pi: gốc s, các cạnh có nhãn pi của a cho s xuống các chấm đặc a, từ mỗi chấm đặc các cạnh có nhãn p, r xuống các vòng tròn s phẩy. Bên phải, sơ đồ của q pi: gốc là chấm đặc s, a; các cạnh có nhãn p, r xuống các vòng tròn s phẩy; từ mỗi s phẩy các cạnh có nhãn pi của a phẩy cho s phẩy xuống các chấm đặc a phẩy.](img/lec-03/backup-diagrams.svg)

Hình vẽ **sơ đồ cập nhật** (backup diagram) theo cách vẽ của Sutton và Barto (2018, tr. 59, 61). Ở sơ đồ bên trái, tầng cạnh trên mang trọng số (1) của (2.3), tầng cạnh dưới mang trọng số (2), và mỗi lá góp $r+\gamma v_\pi(s')$, tức (3) cộng (4). Sơ đồ bên phải đảo thứ tự hai tầng, như (2.4). Sơ đồ không phải đồ thị chuyển: ở xe đua, lá $\mathrm M$ dưới gốc $\mathrm M$ là cùng một trạng thái, vẽ thành hai nút.

::: remark Nhận xét 03.7 (Chỗ dùng tính Markov; trung bình khác cực đại)
- **Tách lợi tức** (Mệnh đề 02.10(a)) là đẳng thức trên từng quỹ đạo, không dùng tính Markov hay tính dừng.
- **Hai tầng kỳ vọng** (Bổ đề 03.1) dùng tính Markov của một bước, qua quy tắc sinh phản hồi theo $p(\cdot,\cdot\mid S_t,A_t)$ của Định nghĩa 02.8.
- **Phần tương lai** (Bổ đề 03.2) dùng tính Markov cho mọi bước về sau và tính dừng của $\pi$ và của $p$. Nếu người lái chậm ở bước chẵn và nhanh ở bước lẻ khi ở Mát, lợi tức kỳ vọng từ Mát phụ thuộc bước hiện tại chẵn hay lẻ, và không có một số $v(\mathrm M)$ chung để thay vào dòng cuối của chứng minh Định lý 03.5.
- **Trung bình theo chính sách.** Mọi phương trình của mục lấy trung bình theo $\pi$: ở chính sách chọn đều, $v(\mathrm M)=\tfrac12q(\mathrm M,\mathrm{ch})+\tfrac12q(\mathrm M,\mathrm{nh})$.
:::

**Câu hỏi tự kiểm tra.**

1. Trong chứng minh Định lý 03.5, dòng nào hỏng nếu người lái đổi quy tắc theo bước chẵn, lẻ?
2. Với $\gamma=0$, phương trình (2.3) tại Mát dưới $\pi_1$ cho $v_{\pi_1}(\mathrm M)$ bằng bao nhiêu? Giải thích bằng Định nghĩa 02.9.
3. Viết phương trình nối $v_{\pi_{\mathrm{deu}}}(\mathrm M)$ với hai giá trị hành động ở Mát. Mệnh đề nào cho phương trình đó?

::: solution Lời giải câu hỏi tự kiểm tra
1. Dòng cuối, nơi Bổ đề 03.2(b) thay $\mathbb E[G_1\mid H_1]$ bằng $v_\pi(s')$: lợi tức từ bước $1$ theo quy tắc của bước lẻ khác lợi tức từ bước $0$ theo quy tắc của bước chẵn. Dòng đầu là đẳng thức trên từng quỹ đạo; hai dòng giữa chỉ dùng xác suất chọn và xác suất phản hồi ở bước $0$.
2. $v_{\pi_1}(\mathrm M)=\tfrac12\cdot2+\tfrac12\cdot2=2=r(\mathrm M,\mathrm{nh})$. Với $\gamma=0$, $G_0=R_1$, nên giá trị là phần thưởng kỳ vọng của bước đầu.
3. Theo Mệnh đề 03.4, $v(\mathrm M)=\tfrac12q(\mathrm M,\mathrm{ch})+\tfrac12q(\mathrm M,\mathrm{nh})$, trung bình theo xác suất chọn của chính sách.
:::

Với chính sách chọn đều, cả $v(\mathrm M)$ lẫn $v(\mathrm N)$ đều chưa biết và xuất hiện ở vế phải của cả hai phương trình (2.3), nên phương trình Bellman chưa cho ngay một con số.

<!-- note-topic-id: lec-03-topic-04 -->
## 3. Dạng ma trận và nghiệm duy nhất

Dưới $\pi_1$, (2.3) tại Mát và tại Nóng là hai phương trình tuyến tính với hai ẩn:
$$
v(\mathrm M)=2+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N),\qquad v(\mathrm N)=1+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N).
$$
Chúng ta cần viết hệ như vậy dưới dạng ma trận, rồi biết khi nào hệ có đúng một nghiệm và nghiệm đó có phải là $v_\pi$ không.

### 3.1 Ma trận chuyển và vector phần thưởng của một chính sách

Khi chính sách đã cố định, tầng hành động trong (2.3) có thể lấy trung bình trước. Với $\pi_1$ ở Mát, lấy trung bình theo $\pi_1(\cdot\mid\mathrm M)$ cho phần thưởng kỳ vọng $2$ và xác suất sang mỗi trạng thái kế bằng $\tfrac12$; quá trình còn lại là một chuỗi trạng thái kèm phần thưởng, không còn lựa chọn.

::: definition Định nghĩa 03.8 (Ma trận chuyển và vector phần thưởng của chính sách)
**Giả thiết.** MDP hữu hạn với $\mathcal S=\{s_1,\dots,s_n\}$; chính sách $\pi$ trên trạng thái.

**Định nghĩa.** **Ma trận chuyển** (transition matrix) $P_\pi\in\mathbb R^{n\times n}$ và **vector phần thưởng** (reward vector) $r_\pi\in\mathbb R^n$ của $\pi$ là
$$
(P_\pi)_{ij}=\sum_{a\in\mathcal A(s_i)}\pi(a\mid s_i)\,p(s_j\mid s_i,a),\qquad
(r_\pi)_i=\sum_{a\in\mathcal A(s_i)}\pi(a\mid s_i)\,r(s_i,a).
$$
Phần tử $(P_\pi)_{ij}$ là xác suất chuyển từ $s_i$ sang $s_j$ trong một bước khi theo $\pi$; $(r_\pi)_i$ là phần thưởng kỳ vọng một bước từ $s_i$. Dãy $S_0,S_1,\dots$ khi theo $\pi$ là **chuỗi Markov cảm sinh** (induced Markov chain) của $\pi$; chuỗi này kèm phần thưởng là một **quá trình phần thưởng Markov** (Markov reward process, MRP).
:::

Ma trận $P_\pi$ chỉ có hàng và cột cho trạng thái không kết thúc. Tổng hàng $i$ bằng $1$ trừ xác suất kết thúc trong một bước từ $s_i$, nên mọi phần tử không âm và mọi tổng hàng không vượt quá $1$.

::: example Ví dụ 03.4 (Ma trận của $\pi_1$ và của chính sách luôn nhanh)
**Dữ kiện.** Xe đua, thứ tự $(\mathrm M;\mathrm N)$. Chính sách $\pi_1$ chọn nhanh ở Mát và chậm ở Nóng; $\pi_{\mathrm{nh}}$ chọn nhanh ở cả hai. Theo Ví dụ 03.1: $p(\mathrm M\mid\mathrm M,\mathrm{nh})=p(\mathrm N\mid\mathrm M,\mathrm{nh})=\tfrac12$, $p(\mathrm M\mid\mathrm N,\mathrm{ch})=p(\mathrm N\mid\mathrm N,\mathrm{ch})=\tfrac12$, $p(\mathrm Q\mid\mathrm N,\mathrm{nh})=1$; $r(\mathrm M,\mathrm{nh})=2$, $r(\mathrm N,\mathrm{ch})=1$, $r(\mathrm N,\mathrm{nh})=-10$.

**Chính sách $\pi_1$.** Mỗi trạng thái có một hành động với xác suất $1$, nên hàng $i$ của $P_{\pi_1}$ là phân phối của trạng thái kế dưới hành động đó:
$$
P_{\pi_1}=\begin{pmatrix}\tfrac12&\tfrac12\\[2pt]\tfrac12&\tfrac12\end{pmatrix},\qquad
r_{\pi_1}=\begin{pmatrix}2\\1\end{pmatrix}.
$$
Hai tổng hàng bằng $1$: dưới $\pi_1$ xe không bao giờ quá nhiệt.

**Chính sách luôn nhanh.** Hàng Mát như trên; ở Nóng, mọi xác suất dồn vào $\mathrm Q$, không có cột:
$$
P_{\pi_{\mathrm{nh}}}=\begin{pmatrix}\tfrac12&\tfrac12\\[2pt]0&0\end{pmatrix},\qquad
r_{\pi_{\mathrm{nh}}}=\begin{pmatrix}2\\-10\end{pmatrix}.
$$
Tổng hàng Nóng bằng $0$, đúng xác suất $1$ kết thúc từ Nóng.
:::

![Bên trái, đồ thị chuyển của xe đua dưới pi 1: Mát và Nóng, mỗi nút có hai cạnh, một về chính nó và một sang nút kia, mỗi cạnh xác suất một nửa. Bên phải, lưới hai hàng hai cột của ma trận P pi 1, mọi ô ghi một nửa, và cột r pi 1 ghi 2 và 1.](img/lec-03/matrix-graph-pi1.svg)

Mỗi cạnh của đồ thị bên trái là một ô của lưới bên phải: cạnh từ $s_i$ tới $s_j$ ghi số $(P_{\pi_1})_{ij}$. Cột bên cạnh ghi $(r_{\pi_1})_i$ của mỗi nút.

<!-- note-topic-id: lec-03-topic-05 -->
### 3.2 Phương trình ma trận và tính khả nghịch

Lấy trung bình theo tầng hành động trước trong (2.3), tổng theo $(a,s',r)$ tách thành phần thưởng kỳ vọng và tổ hợp các giá trị kế, với đúng các hệ số của Định nghĩa 03.8.

::: proposition Mệnh đề 03.9 (Dạng ma trận của phương trình Bellman kỳ vọng)
**Giả thiết.** Như Định lý 03.5; $\mathcal S=\{s_1,\dots,s_n\}$; $v_\pi$ viết thành vector cột $(v_\pi(s_1);\dots;v_\pi(s_n))$.

**Kết luận.**
$$
v_\pi=r_\pi+\gamma P_\pi v_\pi,
$$
hay tương đương,
$$
(I-\gamma P_\pi)\,v_\pi=r_\pi .
\tag{3.1}
$$
:::

::: proof Chứng minh Mệnh đề 03.9
Viết lại (2.3) tại $s_i$, tách tổng trong ngoặc như ở chứng minh Mệnh đề 03.3:
$$
\begin{aligned}
v_\pi(s_i)&=\sum_a\pi(a\mid s_i)\Bigl[r(s_i,a)+\gamma\sum_{j=1}^np(s_j\mid s_i,a)\,v_\pi(s_j)\Bigr]\\
&=\sum_a\pi(a\mid s_i)\,r(s_i,a)+\gamma\sum_{j=1}^n\Bigl[\sum_a\pi(a\mid s_i)\,p(s_j\mid s_i,a)\Bigr]v_\pi(s_j)\\
&=(r_\pi)_i+\gamma\sum_{j=1}^n(P_\pi)_{ij}\,v_\pi(s_j).
\end{aligned}
$$
Dòng thứ hai đổi thứ tự hai tổng hữu hạn; các trạng thái kết thúc không có mặt vì giá trị của chúng bằng $0$. Dòng cuối là hàng $i$ của $v_\pi=r_\pi+\gamma P_\pi v_\pi$. $\square$
:::

Hệ (3.1) có $n$ phương trình và $n$ ẩn. Nó có đúng một nghiệm khi và chỉ khi $I-\gamma P_\pi$ khả nghịch. Với $x\in\mathbb R^n$, **chuẩn cực đại** (max norm) là $\lVert x\rVert_\infty=\max_i\lvert x_i\rvert$.

::: theorem Định lý 03.10 (Nghiệm duy nhất của phương trình Bellman kỳ vọng)
**Giả thiết.** MDP hữu hạn; chính sách $\pi$ trên trạng thái; $0\le\gamma<1$.

**Kết luận.** (a) Ma trận $I-\gamma P_\pi$ khả nghịch.

(b) $v_\pi$ là nghiệm duy nhất của (3.1):
$$
v_\pi=(I-\gamma P_\pi)^{-1}\,r_\pi .
\tag{3.2}
$$

(c) Nghịch đảo khai triển thành **chuỗi Neumann** (Neumann series), nên $v_\pi$ là tổng của một chuỗi:
$$
(I-\gamma P_\pi)^{-1}=\sum_{k=0}^{\infty}\gamma^kP_\pi^k,\qquad v_\pi=\sum_{k=0}^{\infty}\gamma^kP_\pi^kr_\pi .
\tag{3.3}
$$

**Phạm vi.** Kết luận (a), (b) còn đúng với $\gamma=1$ khi dưới $\pi$, từ mọi trạng thái, lượt kết thúc với xác suất $1$ (Sutton và Barto, 2018, §4.1).
:::

::: proof Chứng minh Định lý 03.10
Lộ trình: chặn $\lVert P_\pi x\rVert_\infty$, suy ra $(I-\gamma P_\pi)x=0$ chỉ có nghiệm $0$, rồi kiểm chuỗi Neumann bằng một tổng lồng.

**Nhân với $P_\pi$ không làm tăng chuẩn cực đại.** Với mọi $x$ và mọi $i$, vì $(P_\pi)_{ij}\ge0$ và $\sum_j(P_\pi)_{ij}\le1$,
$$
\bigl\lvert(P_\pi x)_i\bigr\rvert\le\sum_j(P_\pi)_{ij}\lvert x_j\rvert\le\lVert x\rVert_\infty\sum_j(P_\pi)_{ij}\le\lVert x\rVert_\infty .
$$
Do đó $\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty$, và quy nạp cho $\lVert P_\pi^kx\rVert_\infty\le\lVert x\rVert_\infty$.

**Khả nghịch.** Nếu $(I-\gamma P_\pi)x=0$ thì $x=\gamma P_\pi x$, nên $\lVert x\rVert_\infty\le\gamma\lVert x\rVert_\infty$. Vì $\gamma<1$, $\lVert x\rVert_\infty=0$. Ma trận vuông chỉ có nghiệm tầm thường thì khả nghịch: đó là (a).

**Nghiệm là $v_\pi$.** Theo Mệnh đề 03.9, $v_\pi$ là một nghiệm của (3.1); theo (a), nghiệm đó duy nhất và bằng $(I-\gamma P_\pi)^{-1}r_\pi$: đó là (b).

**Chuỗi Neumann.** Đặt $S_K=\sum_{k=0}^{K-1}\gamma^kP_\pi^k$. Tổng lồng cho $(I-\gamma P_\pi)S_K=I-\gamma^KP_\pi^K$. Mỗi cột của $P_\pi^K$ là $P_\pi^K$ nhân một vector đơn vị, nên mọi phần tử của $P_\pi^K$ có trị tuyệt đối không quá $1$, và $\gamma^KP_\pi^K\to0$. Nhân bên trái với $(I-\gamma P_\pi)^{-1}$ rồi cho $K\to\infty$ ta được (c). $\square$
:::

Số hạng $\gamma^kP_\pi^kr_\pi$ của (3.3) là kỳ vọng của $R_{k+1}$, phần thưởng của bước $k$, chiết khấu $k$ lần, vì hàng $i$ của $P_\pi^k$ là phân phối của $S_k$ khi $S_0=s_i$, với khối lượng thiếu là xác suất đã kết thúc.

::: example Ví dụ 03.5 (Hệ suy biến khi $\gamma=1$: chính sách luôn chậm)
**Dữ kiện.** Xe đua, $\gamma=1$, chính sách $\pi_{\mathrm{ch}}$. Lái chậm ở Mát: $p(\mathrm M\mid\mathrm M,\mathrm{ch})=1$; ở Nóng: $p(\mathrm M\mid\mathrm N,\mathrm{ch})=p(\mathrm N\mid\mathrm N,\mathrm{ch})=\tfrac12$; phần thưởng $1$ ở cả hai.

**Ma trận.** $P_{\pi_{\mathrm{ch}}}=\begin{pmatrix}1&0\\\tfrac12&\tfrac12\end{pmatrix}$ và $r_{\pi_{\mathrm{ch}}}=\begin{pmatrix}1\\1\end{pmatrix}$, nên
$$
I-P_{\pi_{\mathrm{ch}}}=\begin{pmatrix}0&0\\-\tfrac12&\tfrac12\end{pmatrix},\qquad(I-P_{\pi_{\mathrm{ch}}})\mathbf 1=\begin{pmatrix}0\\0\end{pmatrix}.
$$
Ma trận có một vector khác $0$ bị đưa về $0$, nên không khả nghịch.

**Hệ vô nghiệm.** Hàng Mát của (3.1) là $v(\mathrm M)=1+v(\mathrm M)$, tức $0=1$. Lượt không bao giờ kết thúc và lợi tức là $1+1+\cdots$, không hữu hạn; Định nghĩa 02.14 không cho giá trị trong trường hợp này.

**Đối chiếu với chính sách luôn nhanh.** Với $\gamma=1$, $I-P_{\pi_{\mathrm{nh}}}=\begin{pmatrix}\tfrac12&-\tfrac12\\0&1\end{pmatrix}$ có định thức $\tfrac12$, và hệ cho $v_{\pi_{\mathrm{nh}}}=(-6;-10)$, khớp giá trị $-6$ của Ví dụ 02.10. Dưới $\pi_{\mathrm{nh}}$, xe chắc chắn quá nhiệt, dù xuất phát ở Mát hay ở Nóng.
:::

::: example Ví dụ 03.6 (Nghịch đảo và chuỗi Neumann cho $\pi_1$)
**Dữ kiện.** $\gamma=\tfrac12$; $P_{\pi_1}$ có mọi phần tử bằng $\tfrac12$, $r_{\pi_1}=(2;1)$ (Ví dụ 03.4).

**Ma trận của hệ.**
$$
I-\tfrac12P_{\pi_1}=\begin{pmatrix}\tfrac34&-\tfrac14\\[2pt]-\tfrac14&\tfrac34\end{pmatrix},\qquad
\det=\tfrac34\cdot\tfrac34-\tfrac14\cdot\tfrac14=\tfrac12 .
$$

**Nghịch đảo và nghiệm.**
$$
\begin{aligned}
(I-\tfrac12P_{\pi_1})^{-1}&=2\begin{pmatrix}\tfrac34&\tfrac14\\[2pt]\tfrac14&\tfrac34\end{pmatrix}=\begin{pmatrix}\tfrac32&\tfrac12\\[2pt]\tfrac12&\tfrac32\end{pmatrix},\\
v_{\pi_1}&=\begin{pmatrix}\tfrac32\cdot2+\tfrac12\cdot1\\[2pt]\tfrac12\cdot2+\tfrac32\cdot1\end{pmatrix}=\begin{pmatrix}3{,}5\\2{,}5\end{pmatrix}.
\end{aligned}
$$

**Chuỗi Neumann.** $P_{\pi_1}^2=P_{\pi_1}$, nên $P_{\pi_1}^k=P_{\pi_1}$ với $k\ge1$ và $P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$: từ bước $1$ trở đi, phần thưởng kỳ vọng là $1{,}5$ dù xuất phát ở đâu. Do đó
$$
v_{\pi_1}=r_{\pi_1}+\sum_{k\ge1}\bigl(\tfrac12\bigr)^k\begin{pmatrix}1{,}5\\1{,}5\end{pmatrix}=\begin{pmatrix}2\\1\end{pmatrix}+\begin{pmatrix}1{,}5\\1{,}5\end{pmatrix}=\begin{pmatrix}3{,}5\\2{,}5\end{pmatrix}.
$$

**Kiểm tra lại.** Dòng Neumann là chuỗi hình học của Ví dụ 02.9 viết bằng ma trận.
:::

Định lý 03.10 dùng tập trạng thái hữu hạn. Với tập vô hạn, phần thưởng bị chặn và $\gamma<1$, nghiệm chỉ duy nhất trong lớp hàm bị chặn: với $\mathcal S=\{0,1,2,\dots\}$, chuyển tất định $s\to s+1$, phần thưởng $0$ và $\gamma=\tfrac12$, hệ $v(s)=\tfrac12v(s+1)$ có mọi nghiệm $v(s)=c\,2^s$, $c\in\mathbb R$, trong khi $v_\pi=0$; với $c\ne0$, nghiệm $c\,2^s$ không bị chặn.

**Câu hỏi tự kiểm tra.**

1. Bước nào trong chứng minh Định lý 03.10 hỏng khi $\gamma=1$?
2. Vì sao hàng Nóng của $P_{\pi_{\mathrm{nh}}}$ toàn số $0$ mà phương trình tại Nóng vẫn đúng?
3. Từ (3.3), giải thích vì sao $v_\pi\ge0$ khi $r_\pi\ge0$ và $\gamma<1$.

::: solution Lời giải câu hỏi tự kiểm tra
1. Bước khả nghịch: từ $\lVert x\rVert_\infty\le\gamma\lVert x\rVert_\infty$ chỉ suy ra $x=0$ khi $\gamma<1$. Với $\gamma=1$ và $\pi_{\mathrm{ch}}$, $x=\mathbf 1$ thỏa $x=P_{\pi_{\mathrm{ch}}}x$, và hàng Mát của hệ là $0=1$.
2. Xác suất từ Nóng dồn hết vào $\mathrm Q$, trạng thái kết thúc, không có cột trong $P_\pi$ vì $v_\pi(\mathrm Q)=0$. Hàng Nóng của (3.1) là $v(\mathrm N)=-10$, đúng giá trị khi xe quá nhiệt ngay.
3. Mỗi $P_\pi^k$ có phần tử không âm và $\gamma^k\ge0$, nên mọi số hạng $\gamma^kP_\pi^kr_\pi$ không âm; tổng của chuỗi cũng không âm.
:::

Ví dụ 03.6 giải tay một hệ $2\times2$. Với MDP hữu hạn bất kỳ, chúng ta chưa có một thủ tục lập và giải hệ, và chưa biết phép giải tốn bao nhiêu phép tính.

<!-- note-topic-id: lec-03-topic-06 -->
## 4. Đánh giá chính sách bằng giải hệ

Ví dụ 03.4 và 03.6 làm bằng tay ba việc trên chính sách $\pi_1$: lập $P_{\pi_1}$, $r_{\pi_1}$ từ bảng động lực, giải hệ $(I-\tfrac12P_{\pi_1})v=r_{\pi_1}$, rồi kiểm nghiệm bằng một cách tính thứ hai. Thuật toán 03.11 viết ba việc đó cho MDP hữu hạn bất kỳ, thêm một việc thứ tư: lấy $q_\pi$ từ $v_\pi$ theo Mệnh đề 03.3.

### 4.1 Thuật toán

Thuật toán gồm bốn hàm con: `LẬP-HỆ` tính $P_\pi$, $r_\pi$ theo Định nghĩa 03.8; `GIẢI-TUYẾN-TÍNH` giải (3.1); `KIỂM-PHẦN-DƯ` đo xem nghiệm số có thỏa (3.1) tới sai số làm tròn hay không; `TÍNH-Q` dùng (2.1).

::: algorithm Thuật toán 03.11 (Đánh giá chính sách bằng giải hệ, ĐÁNH-GIÁ-GIẢI-HỆ)
**Đầu vào.** MDP hữu hạn với các trạng thái không kết thúc $s_1,\dots,s_n$ theo một thứ tự cố định; hàm động lực $p$, cho dưới dạng danh sách các bộ $(s',r)$ có xác suất dương với mỗi cặp $(s,a)$; chính sách $\pi$ trên trạng thái; $0\le\gamma<1$; dung sai $\eta>0$, chẳng hạn $\eta=10^{-9}$.

**Đầu ra.** Vector $v\in\mathbb R^n$ với $v_i=v_\pi(s_i)$, và $q(s,a)=q_\pi(s,a)$ cho mọi cặp hợp lệ.

**Giả thiết.** Như Định lý 03.10.

`ĐÁNH-GIÁ-GIẢI-HỆ`$(p,\pi,\gamma,\eta)$
1. $(P,r)\leftarrow$ `LẬP-HỆ`$(p,\pi,\eta)$.
2. $v\leftarrow$ `GIẢI-TUYẾN-TÍNH`$(P,r,\gamma)$.
3. `KIỂM-PHẦN-DƯ`$(P,r,\gamma,v,\eta)$.
4. $q\leftarrow$ `TÍNH-Q`$(p,\gamma,v)$; trả $(v,q)$.

`LẬP-HỆ`$(p,\pi,\eta)$
1. $P\leftarrow0\in\mathbb R^{n\times n}$, $r\leftarrow0\in\mathbb R^n$.
2. Với mỗi $i$, mỗi $a$ có $\pi(a\mid s_i)>0$, mỗi $(s',\rho)$ có $p(s',\rho\mid s_i,a)>0$: cộng $\pi(a\mid s_i)\,p(s',\rho\mid s_i,a)\,\rho$ vào $r_i$; nếu $s'=s_j\in\mathcal S$, cộng $\pi(a\mid s_i)\,p(s',\rho\mid s_i,a)$ vào $P_{ij}$.
3. Nếu một tổng hàng của $P$ vượt $1+\eta$, báo lỗi dữ liệu. Trả $(P,r)$.

`GIẢI-TUYẾN-TÍNH`$(P,r,\gamma)$
1. $A\leftarrow I-\gamma P$.
2. Giải $Av=r$ bằng **khử Gauss** (Gaussian elimination), không tính $A^{-1}$; trả $v$.

`KIỂM-PHẦN-DƯ`$(P,r,\gamma,v,\eta)$
1. **Phần dư** (residual) $e\leftarrow\lVert v-r-\gamma Pv\rVert_\infty$.
2. Nếu $e>\eta\max(1,\lVert r\rVert_\infty)$, báo sai số làm tròn lớn.

`TÍNH-Q`$(p,\gamma,v)$
1. Với mỗi cặp $(s,a)$: $q(s,a)\leftarrow\sum_{(s',\rho)}p(s',\rho\mid s,a)\bigl[\rho+\gamma v(s')\bigr]$, với $v(s')=0$ khi $s'$ kết thúc. Trả $q$.

**Điều kiện dừng.** Không có vòng lặp theo sai số: thuật toán dừng sau một số hữu hạn phép tính.
:::

Trong `LẬP-HỆ`, ký hiệu $\rho$ chỉ một giá trị phần thưởng, để không trùng với vector $r$. Phép cộng dồn ở dòng 2 là Định nghĩa 03.8 sau khi thay $r(s,a)=\sum_{s',\rho}\rho\,p(s',\rho\mid s,a)$ và $p(s'\mid s,a)=\sum_\rho p(s',\rho\mid s,a)$. Theo Định lý 03.10, $A$ khả nghịch, nên dòng 2 của `GIẢI-TUYẾN-TÍNH` luôn cho nghiệm duy nhất, và nghiệm đó là $v_\pi$.

### 4.2 Chạy tay trên chính sách luôn nhanh

::: example Ví dụ 03.7 (ĐÁNH-GIÁ-GIẢI-HỆ cho chính sách luôn nhanh)
**Dữ kiện.** Xe đua, thứ tự $(\mathrm M;\mathrm N)$, $\gamma=\tfrac12$, chính sách $\pi_{\mathrm{nh}}$ chọn nhanh ở cả hai trạng thái. Hàm động lực: $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$; $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$; $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$; $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$.

**`LẬP-HỆ`.** Một dòng cho mỗi trạng thái:

| $s$ | phản hồi dưới $\pi_{\mathrm{nh}}$ | $r_i$ | hàng $i$ của $P$ | tổng hàng |
|---|---|---:|---|---:|
| $\mathrm M$ | $(\mathrm M,2)$ với $\tfrac12$; $(\mathrm N,2)$ với $\tfrac12$ | $\tfrac12\cdot2+\tfrac12\cdot2=2$ | $(\tfrac12,\ \tfrac12)$ | $1$ |
| $\mathrm N$ | $(\mathrm Q,-10)$ với $1$ | $-10$ | $(0,\ 0)$ | $0$ |

**`GIẢI-TUYẾN-TÍNH`.** Ma trận của hệ và định thức:
$$
\begin{aligned}
A&=I-\tfrac12P=\begin{pmatrix}\tfrac34&-\tfrac14\\[2pt]0&1\end{pmatrix},\qquad\det A=\tfrac34\cdot1-\bigl(-\tfrac14\bigr)\cdot0=\tfrac34 .
\end{aligned}
$$
Hàng Nóng cho $v(\mathrm N)=-10$. Thế vào hàng Mát:
$$
\begin{aligned}
\tfrac34v(\mathrm M)-\tfrac14\cdot(-10)&=2,\\
\tfrac34v(\mathrm M)&=2-\tfrac52=-\tfrac12,\\
v(\mathrm M)&=-\tfrac23 .
\end{aligned}
$$

**`KIỂM-PHẦN-DƯ`.** Hàng Mát: $-\tfrac23-2-\tfrac12\bigl(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10)\bigr)=-\tfrac23-2+\tfrac83=0$. Hàng Nóng: $-10-(-10)-0=0$. Phần dư bằng $0$ khi tính bằng phân số.

**`TÍNH-Q`.** Một phép tính cho mỗi cặp:
$$
\begin{aligned}
q(\mathrm M,\mathrm{ch})&=1+\tfrac12\cdot\bigl(-\tfrac23\bigr)=\tfrac23,\\
q(\mathrm M,\mathrm{nh})&=2+\tfrac12\bigl(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10)\bigr)=2-\tfrac83=-\tfrac23,\\
q(\mathrm N,\mathrm{ch})&=1+\tfrac12\bigl(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10)\bigr)=1-\tfrac83=-\tfrac53,\\
q(\mathrm N,\mathrm{nh})&=-10 .
\end{aligned}
$$
Trong dòng thứ ba, tổng trong ngoặc bằng $-\tfrac13-5=-\tfrac{16}3$.

**Kiểm tra lại.** $v=(-\tfrac23;-10)$ trùng giá trị Ví dụ 02.10 tính bằng liệt kê số bước ở lại Mát. Hai cặp do $\pi_{\mathrm{nh}}$ chọn có $q=v$, đúng Mệnh đề 03.4 cho chính sách tất định.

**Diễn giải.** Hai cặp còn lại có $q>v$: $q(\mathrm M,\mathrm{ch})-v(\mathrm M)=\tfrac23+\tfrac23=\tfrac43$ và $q(\mathrm N,\mathrm{ch})-v(\mathrm N)=-\tfrac53+10=\tfrac{25}3$. Lái chậm một bước rồi quay lại luôn nhanh cho lợi tức kỳ vọng lớn hơn luôn nhanh, ở cả hai trạng thái.
:::

### 4.3 Cài đặt

Bốn hàm dưới đây cài đặt Thuật toán 03.11 với `numpy`. Hàm động lực là một từ điển: khóa là cặp `(s, a)`, giá trị là danh sách các bộ `(xác suất, s_ke, r)` có xác suất dương; chính sách `pi[s]` là từ điển `{a: pi(a|s)}`. Trạng thái kết thúc không có trong danh sách `trang_thai`, nên không có cột trong `P` và có giá trị $0$ trong `tinh_q`.

```python fold
import numpy as np


def lap_he(trang_thai, p, pi, eta=1e-9):
    """Lập ma trận chuyển P_pi và vector phần thưởng r_pi (Định nghĩa 03.8).

    trang_thai: danh sách n trạng thái không kết thúc, theo thứ tự cố định.
    p[(s, a)]: danh sách bộ (xác suất, s_ke, r) có xác suất dương.
    pi[s]: từ điển {a: pi(a|s)}.
    """
    n = len(trang_thai)
    chi_so = {s: i for i, s in enumerate(trang_thai)}
    P = np.zeros((n, n))
    r = np.zeros(n)
    for i, s in enumerate(trang_thai):
        for a, pi_a in pi[s].items():
            for xs, s_ke, phan_thuong in p[(s, a)]:
                r[i] += pi_a * xs * phan_thuong
                if s_ke in chi_so:          # trạng thái kết thúc: không có cột
                    P[i, chi_so[s_ke]] += pi_a * xs
    if np.any(P.sum(axis=1) > 1 + eta):
        raise ValueError("tổng một hàng của P_pi vượt quá 1")
    return P, r
```

```python fold
def giai_tuyen_tinh(P, r, gamma):
    """Giải (I - gamma P) v = r bằng khử Gauss, không tính nghịch đảo."""
    if not 0 <= gamma < 1:
        raise ValueError("cần 0 <= gamma < 1")
    n = len(r)
    A = np.eye(n) - gamma * P
    return np.linalg.solve(A, r)
```

```python fold
def kiem_phan_du(P, r, gamma, v, eta=1e-9):
    """Trả phần dư ||v - r - gamma P v||_inf; báo lỗi nếu vượt dung sai."""
    e = np.max(np.abs(v - r - gamma * P @ v))
    if e > eta * max(1.0, np.max(np.abs(r))):
        raise ArithmeticError(f"phần dư lớn: {e:.3e}")
    return e
```

```python fold
def tinh_q(trang_thai, p, gamma, v):
    """Tính q_pi(s, a) = sum p(s', r | s, a) [r + gamma v(s')] theo (2.1)."""
    chi_so = {s: i for i, s in enumerate(trang_thai)}
    q = {}
    for (s, a), phan_hoi in p.items():
        tong = 0.0
        for xs, s_ke, phan_thuong in phan_hoi:
            v_ke = v[chi_so[s_ke]] if s_ke in chi_so else 0.0
            tong += xs * (phan_thuong + gamma * v_ke)
        q[(s, a)] = tong
    return q
```

Hàm động lực của xe đua và hai chính sách:

```python
trang_thai = ["M", "N"]
p = {
    ("M", "ch"): [(1.0, "M", 1.0)],
    ("M", "nh"): [(0.5, "M", 2.0), (0.5, "N", 2.0)],
    ("N", "ch"): [(0.5, "M", 1.0), (0.5, "N", 1.0)],
    ("N", "nh"): [(1.0, "Q", -10.0)],
}
pi_nh = {"M": {"nh": 1.0}, "N": {"nh": 1.0}}
pi_deu = {"M": {"ch": 0.5, "nh": 0.5}, "N": {"ch": 0.5, "nh": 0.5}}
```

Với $\gamma=\tfrac12$ và `pi_nh`, bốn hàm cho `v = [-0.6667, -10.0]` và `q[("N", "ch")] = -1.6667`, như Ví dụ 03.7. Với `pi_deu`, chúng cho `v = [1.4118, -4.9412]`, tức $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$: hai ô còn trống ở bảng của Ví dụ 03.1. Hàm `np.linalg.solve` dùng khử Gauss; tính `np.linalg.inv(A) @ r` cũng cho $v$ nhưng tốn khoảng $2n^3$ phép tính, gấp ba lần khử Gauss (Nhận xét 03.12).

### 4.4 Chi phí và giới hạn

::: remark Nhận xét 03.12 (Chi phí của phép giải hệ)
- **Thời gian.** `LẬP-HỆ` tỉ lệ với số bộ $(s,a,s',r)$ có xác suất dương; `KIỂM-PHẦN-DƯ` tốn $n^2$ phép nhân. Khử Gauss trên ma trận $n\times n$ đầy tốn khoảng $\tfrac23n^3$ phép tính: với $n=324$, như ở Tình huống 03.2, khoảng $2{,}3\cdot10^7$; với $n=1000$, khoảng $6{,}7\cdot10^8$; với $n=10^6$, khoảng $6{,}7\cdot10^{17}$.
- **Bộ nhớ.** Ma trận $A$ có $n^2$ phần tử: với $n=10^6$, đó là $10^{12}$ số.
- **Mô hình.** `LẬP-HỆ` và `TÍNH-Q` đọc $p$. Khi chỉ có mẫu chuyển, phải ước lượng $\hat p$ trước; nghiệm khi đó là giá trị của $\pi$ trên MDP ước lượng.
- **Một chính sách mỗi lần.** Thuật toán cho $v_\pi$ của chính sách đầu vào; muốn so sánh $k$ chính sách, phải giải $k$ hệ.
:::

**Câu hỏi tự kiểm tra.**

1. Với $\pi_{\mathrm{ch}}$, `LẬP-HỆ` cho hàng Nóng nào của $P$ và phần tử $r_{\mathrm N}$ nào?
2. Vì sao `TÍNH-Q` không nhận $\pi$ làm đầu vào?
3. Với $n=2000$, thời gian khử Gauss gấp bao nhiêu lần so với $n=1000$? Bộ nhớ cho $A$ gấp bao nhiêu lần?

::: solution Lời giải câu hỏi tự kiểm tra
1. Từ Nóng, lái chậm cho hai phản hồi $(\mathrm M,1)$ và $(\mathrm N,1)$, mỗi phản hồi xác suất $\tfrac12$. Dòng 2 cộng $\tfrac12$ vào $P_{\mathrm{NM}}$, $\tfrac12$ vào $P_{\mathrm{NN}}$ và $\tfrac12\cdot1+\tfrac12\cdot1$ vào $r_{\mathrm N}$: hàng Nóng là $(\tfrac12,\ \tfrac12)$, tổng hàng $1$, và $r_{\mathrm N}=1$.
2. Theo (2.1), $q_\pi(s,a)$ ấn định hành động đầu, nên chỉ cần $p$, $\gamma$ và $v_\pi$ ở trạng thái kế. Chính sách có mặt qua $v$, đã tính ở bước 2 của `ĐÁNH-GIÁ-GIẢI-HỆ`.
3. Thời gian tỉ lệ $n^3$: gấp $2^3=8$ lần. Bộ nhớ tỉ lệ $n^2$: gấp $4$ lần.
:::

Thuật toán 03.11 cho $v_\pi$ của một chính sách cho trước. Ở Ví dụ 03.7, lái chậm một bước rồi theo luôn nhanh cho $q>v$ ở cả hai trạng thái, nên còn phải biết khi nào một chính sách tốt hơn chính sách khác.

<!-- note-topic-id: lec-03-topic-07 -->
## 5. Thứ tự giữa các chính sách và giá trị tối ưu

Bài toán điều khiển của Nhận xét 02.17 hỏi chính sách nào tốt nhất, khi giá trị của mỗi chính sách là một vector, mỗi trạng thái một số.

### 5.1 So sánh bốn chính sách tất định

::: example Ví dụ 03.8 (Bốn chính sách tất định của xe đua, $\gamma=\tfrac12$)
**Dữ kiện.** Xe đua của Ví dụ 03.1 với $\gamma=\tfrac12$. Mỗi trạng thái có hai hành động, nên có $2^2=4$ chính sách tất định: $\pi_1$ (nhanh ở Mát, chậm ở Nóng), $\pi_{\mathrm{ch}}$, $\pi_2$ (chậm ở Mát, nhanh ở Nóng), $\pi_{\mathrm{nh}}$.

**Chính sách $\pi_2$.** Ở Nóng, lái nhanh vào Quá nhiệt ngay: $v(\mathrm N)=-10$. Ở Mát, lái chậm cho phần thưởng $1$ và giữ xe ở Mát, nên hàng Mát của (3.1) là
$$
v(\mathrm M)=1+\tfrac12v(\mathrm M),\qquad v(\mathrm M)=2 .
$$

**Bảng giá trị.** Ba dòng còn lại lấy từ Ví dụ 03.6, Ví dụ 03.1 và Ví dụ 03.7:

| Chính sách | Ở Mát | Ở Nóng | $v_\pi(\mathrm M)$ | $v_\pi(\mathrm N)$ |
|---|---|---|---:|---:|
| $\pi_1$ | nhanh | chậm | $3{,}5$ | $2{,}5$ |
| $\pi_{\mathrm{ch}}$ | chậm | chậm | $2$ | $2$ |
| $\pi_2$ | chậm | nhanh | $2$ | $-10$ |
| $\pi_{\mathrm{nh}}$ | nhanh | nhanh | $-\tfrac23$ | $-10$ |

**Diễn giải.** $\pi_1$ có giá trị lớn nhất ở Mát và lớn nhất ở Nóng. Ở Mát, hai chính sách lái nhanh xếp ở đầu và cuối bảng: hành động tốt ở một trạng thái phụ thuộc hành động ở trạng thái kia.
:::

Với $\gamma=\tfrac12$, một chính sách lớn hơn hoặc bằng ba chính sách còn lại ở cả hai trạng thái. Với $\gamma=0$, luôn chậm và luôn nhanh không so sánh được, nên thứ tự giữa các chính sách chỉ là thứ tự bộ phận.

### 5.2 Thứ tự bộ phận

::: example Ví dụ 03.9 (Hai chính sách không so sánh được, $\gamma=0$)
**Dữ kiện.** Xe đua với $\gamma=0$. Khi đó $G_t=R_{t+1}$, nên $v_\pi(s)=r(s,\pi(s))$ với chính sách tất định. Phần thưởng kỳ vọng: $r(\mathrm M,\mathrm{ch})=1$, $r(\mathrm M,\mathrm{nh})=2$, $r(\mathrm N,\mathrm{ch})=1$, $r(\mathrm N,\mathrm{nh})=-10$.

**Tính.**
$$
\begin{aligned}
v_{\pi_{\mathrm{ch}}}&=\bigl(r(\mathrm M,\mathrm{ch});\,r(\mathrm N,\mathrm{ch})\bigr)=(1;1),\\
v_{\pi_{\mathrm{nh}}}&=\bigl(r(\mathrm M,\mathrm{nh});\,r(\mathrm N,\mathrm{nh})\bigr)=(2;-10),\\
v_{\pi_1}&=\bigl(r(\mathrm M,\mathrm{nh});\,r(\mathrm N,\mathrm{ch})\bigr)=(2;1),\\
v_{\pi_2}&=\bigl(r(\mathrm M,\mathrm{ch});\,r(\mathrm N,\mathrm{nh})\bigr)=(1;-10).
\end{aligned}
$$

**So sánh.** Luôn nhanh hơn luôn chậm ở Mát ($2>1$) nhưng kém ở Nóng ($-10<1$). Trong sáu cặp chính sách, chỉ cặp này có mỗi chính sách hơn ở một trạng thái. $\pi_1$ lớn hơn hoặc bằng ba chính sách còn lại ở cả hai trạng thái.
:::

![Biểu đồ cột với gamma bằng 0, hai nhóm cột theo trạng thái Mát và Nóng. Mỗi nhóm có ba cột: luôn chậm, luôn nhanh, pi 1. Ở Mát: luôn chậm 1, luôn nhanh 2, pi 1 bằng 2. Ở Nóng: luôn chậm 1, luôn nhanh âm 10, pi 1 bằng 1.](img/lec-03/gamma0-values.svg)

Ở nhóm Mát, cột luôn nhanh cao hơn cột luôn chậm; ở nhóm Nóng, thứ tự đảo lại. Cột $\pi_1$ cao bằng cột cao nhất ở cả hai nhóm.

::: definition Định nghĩa 03.13 (Thứ tự giữa các chính sách)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$, hoặc $\gamma=1$ khi dưới mọi chính sách đang xét lượt kết thúc với xác suất $1$ (Định nghĩa 02.14).

**Định nghĩa.** Chính sách $\pi$ **tốt hơn hoặc bằng** chính sách $\pi'$, viết $\pi\ge\pi'$, nếu $v_\pi(s)\ge v_{\pi'}(s)$ với mọi $s\in\mathcal S$, tức $v_\pi\ge v_{\pi'}$ theo từng thành phần.
:::

Trên các vector giá trị, $\ge$ theo từng thành phần là một **thứ tự bộ phận** (partial order): phản xạ, phản đối xứng, bắc cầu, và hai vector có thể không so sánh được, như của luôn chậm và luôn nhanh ở Ví dụ 03.9. Trên các chính sách, quan hệ $\pi\ge\pi'$ phản xạ và bắc cầu; hai chính sách khác nhau có thể có cùng $v_\pi$. So sánh bằng giá trị ở một trạng thái xuất phát, hay bằng tổng $v(\mathrm M)+v(\mathrm N)$, cho một thứ tự toàn phần nhưng phụ thuộc trạng thái hay trọng số được chọn: ở Ví dụ 03.9, luôn nhanh lớn hơn nếu chỉ xét Mát, luôn chậm lớn hơn nếu xét tổng.

### 5.3 Giá trị tối ưu và chính sách tối ưu

Ở Ví dụ 03.9, $\pi_1$ có giá trị lớn nhất trong bốn chính sách tất định ở Mát và ở Nóng cùng lúc.

::: definition Định nghĩa 03.14 (Giá trị tối ưu và chính sách tối ưu)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $\Pi$ là tập mọi chính sách trên trạng thái (Định nghĩa 02.12), kể cả chính sách ngẫu nhiên.

**Định nghĩa.** **Hàm giá trị tối ưu** (optimal value function) và hàm giá trị hành động tối ưu là
$$
v_*(s)=\sup_{\pi\in\Pi}v_\pi(s),\qquad q_*(s,a)=\sup_{\pi\in\Pi}q_\pi(s,a),\qquad s\in\mathcal S,\ a\in\mathcal A(s),
$$
với $v_*=0$ ở trạng thái kết thúc. Chính sách $\pi_*$ là **chính sách tối ưu** (optimal policy) nếu $v_{\pi_*}(s)=v_*(s)$ với mọi $s\in\mathcal S$, tức $\pi_*\ge\pi$ với mọi $\pi\in\Pi$.
:::

Cận trên đúng $\sup$ hữu hạn vì $\lvert v_\pi(s)\rvert\le R_{\max}/(1-\gamma)$ với mọi $\pi$ (Nhận xét 02.16). Với $\gamma=0$, không chính sách nào nhận được hơn $\max_ar(s,a)$ ở bước đầu, và $\pi_1$ chọn đúng hành động đạt cực đại đó ở mỗi trạng thái, nên $v_*=(2;1)$ (Bài tập 03.4(c)).

::: remark Nhận xét 03.15 (Cực đại lấy riêng ở từng trạng thái)
- **Từng trạng thái.** Định nghĩa 03.14 lấy $\sup$ riêng ở mỗi $s$. Chính sách đạt $\sup$ ở Mát và chính sách đạt $\sup$ ở Nóng, nếu có, có thể là hai chính sách khác nhau; một chính sách tối ưu phải đạt cả hai cùng lúc.
- **Lớp chính sách.** $\Pi$ chứa vô số chính sách ngẫu nhiên, nên không lấy được $\sup$ bằng cách liệt kê và giải hệ cho từng chính sách như Ví dụ 03.8.
:::

**Câu hỏi tự kiểm tra.**

1. Với $\gamma=0$, luôn nhanh được $2$ ở Mát, trạng thái xuất phát của Ví dụ 02.1, còn luôn chậm được $1$. Theo Định nghĩa 03.13, hai chính sách quan hệ thế nào?
2. Với $\gamma=\tfrac12$, ở Ví dụ 03.8, có cặp chính sách tất định nào không so sánh được không?
3. Vì sao từ $v_\pi\le v_*$ với mọi $\pi\in\Pi$ chưa suy ra được có một $\pi$ đạt $v_*$?

::: solution Lời giải câu hỏi tự kiểm tra
1. Không so sánh được: $v_{\pi_{\mathrm{nh}}}(\mathrm M)=2>1=v_{\pi_{\mathrm{ch}}}(\mathrm M)$ nhưng $v_{\pi_{\mathrm{nh}}}(\mathrm N)=-10<1=v_{\pi_{\mathrm{ch}}}(\mathrm N)$. Định nghĩa 03.13 đòi bất đẳng thức ở mọi trạng thái, không chỉ ở trạng thái xuất phát.
2. Không. $\pi_1\ge\pi_{\mathrm{ch}}\ge\pi_2\ge\pi_{\mathrm{nh}}$: ở Mát $3{,}5\ge2\ge2\ge-\tfrac23$, ở Nóng $2{,}5\ge2\ge-10\ge-10$.
3. Với mỗi $s$, $v_\pi(s)\le v_*(s)$ vì $v_*(s)$ là cận trên đúng của mọi $v_\pi(s)$. Cận trên đúng có thể không đạt, và nếu đạt ở mỗi trạng thái thì có thể đạt bởi những chính sách khác nhau ở những trạng thái khác nhau.
:::

Xe đua chỉ có bốn chính sách tất định, nhưng một MDP có $\lvert\mathcal A\rvert$ hành động ở mỗi trạng thái có $\lvert\mathcal A\rvert^n$ chính sách tất định, và $\Pi$ còn chứa vô số chính sách ngẫu nhiên.

<!-- note-topic-id: lec-03-topic-08 -->
## 6. Phương trình Bellman tối ưu

Trên xe đua, một chính sách ngẫu nhiên được xác định bởi hai số $x=\pi(\mathrm{nh}\mid\mathrm M)$ và $y=\pi(\mathrm{nh}\mid\mathrm N)$, nên tập chính sách là hình vuông $[0,1]^2$, một miền liên tục. Chúng ta cần một cách chứng minh $\pi_1$ tốt hơn hoặc bằng mọi điểm của miền đó mà không giải vô số hệ.

![Hình vuông đơn vị với trục ngang là xác suất lái nhanh ở Mát và trục đứng là xác suất lái nhanh ở Nóng. Bốn góc ghi bốn chính sách tất định và giá trị với gamma bằng một nửa: góc (0, 0) luôn chậm, giá trị (2; 2); góc (1, 0) pi 1, giá trị (3,5; 2,5); góc (0, 1) pi 2, giá trị (2; âm 10); góc (1, 1) luôn nhanh, giá trị (âm 2 phần 3; âm 10). Tâm hình vuông là chính sách chọn đều.](img/lec-03/policy-square.svg)

Mỗi điểm của hình vuông là một chính sách trên trạng thái của xe đua; bốn góc là bốn chính sách tất định của Ví dụ 03.8, tâm là chính sách chọn đều. Phép liệt kê chỉ chạm tới bốn góc.

### 6.1 Cực đại thay trung bình

Giả sử từ bước $1$ trở đi tác tử đã hành động tốt nhất có thể, nên kỳ vọng của lợi tức từ trạng thái kế $s'$ là $v_*(s')$. Ở bước đầu, hành động $a$ khi đó cho $r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\,v_*(s')$, và tác tử chọn hành động cho số lớn nhất. Trong phương trình Bellman kỳ vọng (2.3), tầng hành động lấy trung bình theo $\pi(a\mid s)$; ở đây tầng đó lấy cực đại theo $a$:
$$
v_*(s)=\max_{a\in\mathcal A(s)}\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}p(s',r\mid s,a)\bigl[r+\gamma\,v_*(s')\bigr],\qquad s\in\mathcal S .
\tag{6.1}
$$
Phương trình (6.1) là **phương trình Bellman tối ưu** (Bellman optimality equation). Lập luận trên giả định có một chính sách đạt $v_*$ ở mọi trạng thái kế; Định lý 03.17 bỏ giả định đó.

![Hai sơ đồ cập nhật cạnh nhau. Bên trái, sơ đồ của v pi: từ gốc s, các cạnh hành động mang trọng số pi của a cho s, rồi các cạnh phản hồi mang p, r tới s phẩy; nhãn ở gốc ghi trung bình theo pi. Bên phải, sơ đồ của v sao: cùng hình dạng, nhưng một cung nối các cạnh hành động ghi max; nhãn ở gốc ghi cực đại theo a.](img/lec-03/backup-mean-max.svg)

Hai sơ đồ chỉ khác nhau ở tầng hành động. Tầng phản hồi vẫn là trung bình theo $p$ ở cả hai, vì tác tử không chọn được phản hồi của môi trường.

::: definition Định nghĩa 03.16 (Chính sách tham lam)
**Giả thiết.** MDP hữu hạn; $v$ là một hàm trên $\mathcal S^+$ với $v=0$ ở trạng thái kết thúc; $q$ là một hàm trên các cặp $(s,a)$.

**Định nghĩa.** Chính sách $\pi$ là **chính sách tham lam** (greedy policy) theo $v$ nếu với mọi $s\in\mathcal S$, $\pi(a\mid s)>0$ chỉ khi
$$
a\in\operatorname*{arg\,max}_{a'\in\mathcal A(s)}\sum_{s',r}p(s',r\mid s,a')\bigl[r+\gamma\,v(s')\bigr].
$$
Chính sách $\pi$ là tham lam theo $q$ nếu $\pi(a\mid s)>0$ chỉ khi $a\in\operatorname{arg\,max}_{a'}q(s,a')$.
:::

Tham lam theo $v$ cần $p$ để nhìn trước một bước; tham lam theo $q$ chỉ cần so các số $q(s,\cdot)$. Khi tập $\operatorname{arg\,max}$ có nhiều phần tử, một chính sách tham lam tất định chọn một phần tử theo một **quy tắc phá hòa** (tie-breaking) cố định, chẳng hạn hành động đứng đầu trong một thứ tự cho trước. Với $v=v_{\pi_{\mathrm{nh}}}$ ở Ví dụ 03.7, các số trong $\operatorname{arg\,max}$ là $q_{\pi_{\mathrm{nh}}}$ theo (2.1), nên chính sách tham lam chọn chậm ở cả hai trạng thái, tức $\pi_{\mathrm{ch}}$.

### 6.2 Phương trình Bellman tối ưu và chứng nhận tối ưu

Chứng minh dưới đây chỉ dùng Định lý 03.10. Viết theo ma trận, (6.1) tại $v$ nói rằng $v(s)$ bằng giá trị lớn nhất của $(r_\pi+\gamma P_\pi v)(s)$ trên mọi chính sách $\pi$.

::: theorem Định lý 03.17 (Chứng nhận tối ưu)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $v\in\mathbb R^n$ thỏa phương trình Bellman tối ưu
$$
v(s)=\max_{a\in\mathcal A(s)}\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v(s')\bigr],\qquad s\in\mathcal S,
$$
với $v(s')=0$ khi $s'$ kết thúc.

**Kết luận.** (a) Mọi chính sách $\pi$ tham lam theo $v$ có $v_\pi=v$.

(b) Với mọi $\pi'\in\Pi$, $v_{\pi'}\le v$.

(c) $v=v_*$, mọi chính sách tham lam theo $v$ là tối ưu, và phương trình Bellman tối ưu có nhiều nhất một nghiệm.
:::

::: proof Chứng minh Định lý 03.17
Lộ trình: so $v$ với $r_\pi+\gamma P_\pi v$ ở từng trạng thái, rồi chuyển bất đẳng thức một bước thành bất đẳng thức giữa các giá trị nhờ nghịch đảo không âm của chuỗi Neumann. Viết $g(s,a)=\sum_{s',r}p(s',r\mid s,a)[r+\gamma v(s')]$; với mọi chính sách $\pi$, theo cách tách của Mệnh đề 03.9, $(r_\pi+\gamma P_\pi v)(s)=\sum_a\pi(a\mid s)\,g(s,a)$.

**Tham lam đạt cực đại.** Nếu $\pi$ tham lam theo $v$, mọi $a$ có $\pi(a\mid s)>0$ thỏa $g(s,a)=\max_{a'}g(s,a')=v(s)$, nên
$$
(r_\pi+\gamma P_\pi v)(s)=\sum_a\pi(a\mid s)\,v(s)=v(s).
$$
Vậy $v$ là nghiệm của $(I-\gamma P_\pi)x=r_\pi$. Theo Định lý 03.10, nghiệm đó duy nhất và bằng $v_\pi$: đó là (a).

**Chính sách bất kỳ không vượt một bước.** Với $\pi'\in\Pi$, trung bình không vượt cực đại:
$$
(r_{\pi'}+\gamma P_{\pi'}v)(s)=\sum_a\pi'(a\mid s)\,g(s,a)\le\max_ag(s,a)=v(s).
$$
Đặt $d=v-v_{\pi'}$. Vì $v_{\pi'}=r_{\pi'}+\gamma P_{\pi'}v_{\pi'}$ (Mệnh đề 03.9),
$$
\begin{aligned}
u&:=(I-\gamma P_{\pi'})\,d\\
&=v-\gamma P_{\pi'}v-r_{\pi'}\\
&\ge0 .
\end{aligned}
$$

**Nghịch đảo không âm.** Theo Định lý 03.10(c), $d=(I-\gamma P_{\pi'})^{-1}u=\sum_{k\ge0}\gamma^kP_{\pi'}^ku$. Mỗi $P_{\pi'}^k$ có phần tử không âm và $u\ge0$, nên mọi số hạng không âm, và $d\ge0$: đó là (b).

**Kết luận về tối ưu.** Theo (a) và (b), $v=v_\pi\ge v_{\pi'}$ với mọi $\pi'$, nên $v(s)=\max_{\pi'\in\Pi}v_{\pi'}(s)=v_*(s)$ ở mọi $s$, và $\pi$ đạt $v_*$, tức $\pi$ tối ưu. Nếu $w$ là một nghiệm khác, cùng lập luận cho $w=v_*=v$. $\square$
:::

Định lý 03.17 giả thiết (6.1) có nghiệm. Với MDP hữu hạn và $0\le\gamma<1$, (6.1) có đúng một nghiệm, đó là $v_*$, và có một chính sách tất định tối ưu (Szepesvári, 2010, §2.3 và Phụ lục A.2).

::: corollary Hệ quả 03.18 (Phương trình Bellman tối ưu cho $q_*$)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $v_*$ là nghiệm của (6.1).

**Kết luận.** Với mọi $s\in\mathcal S$, $a\in\mathcal A(s)$,
$$
q_*(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_*(s')\bigr],\qquad v_*(s)=\max_{a}q_*(s,a),
\tag{6.2}
$$
$$
q_*(s,a)=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\max_{a'\in\mathcal A(s')}q_*(s',a')\Bigr],
\tag{6.3}
$$
với cực đại trong ngoặc bằng $0$ khi $s'$ kết thúc. Chọn tham lam theo $q_*$ cho một chính sách tối ưu.
:::

::: proof Chứng minh Hệ quả 03.18
Gọi $\pi$ là một chính sách tham lam theo $v_*$; theo Định lý 03.17, $v_\pi=v_*$. Với $\pi'\in\Pi$ bất kỳ, Mệnh đề 03.3 cho
$$
q_{\pi'}(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_{\pi'}(s')\bigr]\le\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_*(s')\bigr]=q_\pi(s,a),
$$
vì $v_{\pi'}\le v_*$; đẳng thức xảy ra khi $\pi'=\pi$. Vậy $q_*=q_\pi$ là vế phải của dòng đầu (6.2). Thế vào (6.1) ta được $v_*(s)=\max_aq_*(s,a)$, rồi thế biểu thức đó tại $s'$ vào dòng đầu ta được (6.3). Một chính sách tham lam theo $q_*$ chỉ chọn $a$ đạt $\max_aq_*(s,a)$, đúng các $a$ đạt cực đại trong (6.1), nên nó tham lam theo $v_*$ và tối ưu. $\square$
:::

Chọn hành động theo $q_*$ chỉ cần so các số $q_*(s,\cdot)$ ở trạng thái hiện tại, không cần biết $p$. Mỗi số $q_*(s,a)$ đã gói kết quả của phép nhìn trước một bước mà chính sách tham lam theo $v_*$ phải làm với $p$.

![Hai sơ đồ cập nhật tối ưu. Bên trái, sơ đồ của v sao: gốc s, cung max nối các cạnh hành động tới các chấm đặc a, rồi các cạnh phản hồi p, r tới s phẩy. Bên phải, sơ đồ của q sao: gốc là chấm đặc s, a, các cạnh phản hồi p, r tới s phẩy, rồi cung max nối các cạnh hành động a phẩy.](img/lec-03/backup-optimal.svg)

Sơ đồ vẽ lại Hình 3.4 của Sutton và Barto. Sơ đồ bên trái là (6.1), sơ đồ bên phải là (6.3); cung "max" nằm ở tầng hành động, tầng mà phương trình Bellman kỳ vọng lấy trung bình theo $\pi$.

::: example Ví dụ 03.10 (Chứng nhận $\pi_1$ tối ưu trên xe đua)
**Dữ kiện.** Xe đua với $\gamma=\tfrac12$; $v=v_{\pi_1}=(3{,}5;2{,}5)$ (Ví dụ 03.6). Hàm động lực như Ví dụ 03.1.

**Tính vế phải của (6.1) cho mỗi cặp.**

| $(s,a)$ | công thức | giá trị |
|---|---|---:|
| $(\mathrm M,\mathrm{ch})$ | $1+\tfrac12\cdot3{,}5$ | $2{,}75$ |
| $(\mathrm M,\mathrm{nh})$ | $2+\tfrac12\bigl(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5\bigr)$ | $3{,}5$ |
| $(\mathrm N,\mathrm{ch})$ | $1+\tfrac12\bigl(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5\bigr)$ | $2{,}5$ |
| $(\mathrm N,\mathrm{nh})$ | $-10+\tfrac12\cdot0$ | $-10$ |

**Cực đại ở mỗi trạng thái.** Ở Mát, $\max\{2{,}75;\,3{,}5\}=3{,}5=v(\mathrm M)$, đạt tại nhanh. Ở Nóng, $\max\{2{,}5;\,-10\}=2{,}5=v(\mathrm N)$, đạt tại chậm.

**Kết luận.** $v$ thỏa (6.1), và $\pi_1$ tham lam theo $v$. Theo Định lý 03.17, $\pi_1$ tối ưu trên mọi chính sách trên trạng thái, kể cả mọi điểm của hình vuông $[0,1]^2$; $v_*=(3{,}5;2{,}5)$ và, theo Hệ quả 03.18, $q_*$ là cột giá trị của bảng, trùng $q_{\pi_1}$ (Ví dụ 03.2, 03.3).

**Hai tham số khác.** Với $\gamma=0{,}9$ và $v=(15{,}5;14{,}5)$, trung bình trạng thái kế dưới nhanh ở Mát hay chậm ở Nóng là $15$, nên bốn dòng của bảng là $1+0{,}9\cdot15{,}5=14{,}95$, $2+0{,}9\cdot15=15{,}5$, $1+0{,}9\cdot15=14{,}5$ và $-10$; $v$ thỏa (6.1) và $\pi_1$ vẫn tối ưu. Với chi phí $13$ trừ vào mọi phần thưởng như ở Ví dụ 02.12, phần thưởng của bốn cặp theo thứ tự bảng là $-12$, $-11$, $-12$, $-23$; khi đó $v=(-\tfrac{67}3;-23)$ thỏa (6.1), cực đại đạt tại nhanh ở cả hai trạng thái, và chính sách tối ưu là luôn nhanh (Bài tập 03.5).
:::

Hiệu $q_*(\mathrm M,\mathrm{nh})-q_*(\mathrm M,\mathrm{ch})=3{,}5-2{,}75=0{,}75$ cho biết lái nhanh ở Mát hơn lái chậm một bước rồi theo $\pi_1$ bao nhiêu; hiệu ở Nóng là $2{,}5-(-10)=12{,}5$.

<!-- note-topic-id: lec-03-topic-09 -->
### 6.3 Giới hạn của phép giải trực tiếp

::: remark Nhận xét 03.19 (Phi tuyến, số chính sách và quy mô)
- **Phi tuyến.** Phép lấy cực đại trong (6.1) làm hệ không còn tuyến tính, nên `GIẢI-TUYẾN-TÍNH` không giải được nó.
- **Số chính sách.** Một cách khác là giải hệ cho mọi chính sách tất định rồi so sánh: có $\prod_s\lvert\mathcal A(s)\rvert$ chính sách, tức $\lvert\mathcal A\rvert^n$ khi mọi trạng thái có $\lvert\mathcal A\rvert$ hành động; xe đua có $4$.
- **Chi phí mỗi lần giải.** Mỗi lần đánh giá tốn khoảng $\tfrac23n^3$ phép tính và cần $p$ (Nhận xét 03.12).
- **Quy mô.** Backgammon có khoảng $10^{20}$ trạng thái (Sutton và Barto, 2018, §3.6), quá nhiều để lưu một vector giá trị, chưa nói tới giải hệ.
:::

Chương trình backgammon của Tesauro và AlphaZero chọn nước tham lam theo một hàm giá trị xấp xỉ học từ các ván tự chơi, coi đối thủ là một phần của môi trường. Một hàm xấp xỉ nói chung không thỏa đúng (6.1), nên Định lý 03.17 không áp dụng.

**Câu hỏi tự kiểm tra.**

1. Trong chứng minh Định lý 03.17, vì sao từ $(I-\gamma P_{\pi'})d\ge0$ suy ra được $d\ge0$?
2. Hàm $v$ thỏa $v(s)\ge\max_a\sum_{s',r}p(s',r\mid s,a)[r+\gamma v(s')]$ ở mọi $s$. Phần nào của Định lý 03.17 vẫn đúng cho $v$?
3. Chính sách chọn đều là tâm của hình vuông $[0,1]^2$. Không giải hệ của nó, giải thích vì sao $v_{\pi_{\mathrm{deu}}}\le(3{,}5;2{,}5)$.

::: solution Lời giải câu hỏi tự kiểm tra
1. Theo chuỗi Neumann (Định lý 03.10(c)), $(I-\gamma P_{\pi'})^{-1}=\sum_k\gamma^kP_{\pi'}^k$ có mọi phần tử không âm, nên nhân nó với $u\ge0$ cho $d\ge0$. Với một ma trận bất kỳ, $Ad\ge0$ không kéo theo $d\ge0$: chẳng hạn $A=\begin{pmatrix}1&2\\0&1\end{pmatrix}$, $d=(-1;1)$ cho $Ad=(1;1)$.
2. Phần (b). Với mọi $\pi'$, $(r_{\pi'}+\gamma P_{\pi'}v)(s)\le\max_ag(s,a)\le v(s)$, nên $u\ge0$ và bước "nghịch đảo không âm" cho $v_{\pi'}\le v$. Phần (a) cần đẳng thức $g(s,a)=v(s)$ tại hành động tham lam.
3. Theo Ví dụ 03.10, $\pi_1$ tối ưu trên mọi chính sách trên trạng thái, nên $v_{\pi_{\mathrm{deu}}}\le v_*=(3{,}5;2{,}5)$ theo Định nghĩa 03.14.
:::

Định lý 03.17 kiểm được một nghiệm đề xuất của (6.1), nhưng không cho cách tìm nghiệm đó khi tập chính sách tất định quá lớn để liệt kê.

<!-- note-topic-id: lec-03-topic-10 -->
## Tình huống áp dụng và ứng dụng

::: application Tình huống 03.1 (Lưới $5\times5$: chính sách chọn đều và giá trị tối ưu; Sutton và Barto, Ví dụ 3.5)
**Bài toán.** Lưới $5\times5$; mỗi ô là một trạng thái và không có trạng thái kết thúc. Ở mỗi ô có bốn hành động bắc, nam, đông, tây, đưa tác tử sang ô kề theo hướng đó một cách tất định, với các luật sau:

- hành động đi ra ngoài lưới giữ nguyên ô và cho phần thưởng $-1$;
- ở ô $\mathrm A$ (hàng 1, cột 2), mọi hành động đưa tới ô $\mathrm A'$ (hàng 5, cột 2) với phần thưởng $+10$;
- ở ô $\mathrm B$ (hàng 1, cột 4), mọi hành động đưa tới ô $\mathrm B'$ (hàng 3, cột 4) với phần thưởng $+5$;
- mọi bước khác cho phần thưởng $0$.

Chính sách chọn đều chọn mỗi hành động với xác suất $\tfrac14$ ở mọi ô; $\gamma=0{,}9$. Cần $v_\pi$ ở mọi ô, rồi $v_*$.

**Mô hình.** MDP hữu hạn với $n=25$; mỗi cặp $(s,a)$ có đúng một phản hồi $(s',r)$. Ô hiện tại và hành động xác định ô kế và phần thưởng, nên trạng thái có tính Markov; $\lvert r\rvert\le10$ và $\gamma<1$, nên Định lý 03.10 áp dụng. `LẬP-HỆ` cho $r_\pi$ bằng $0$ ở ô bên trong, $-\tfrac14$ ở ô cạnh không phải góc, $-\tfrac12$ ở ô góc, $10$ ở $\mathrm A$, $5$ ở $\mathrm B$; hàng $\mathrm A$ của $P_\pi$ có số $1$ ở cột $\mathrm A'$.

**Áp dụng.** `GIẢI-TUYẾN-TÍNH` cho hệ $25$ ẩn có $v_\pi(\mathrm A)\approx8{,}789$, $v_\pi(\mathrm A')\approx-1{,}345$, $v_\pi(\mathrm B)\approx5{,}322$, $v_\pi(\mathrm B')\approx0{,}358$. Phương trình Bellman tại $\mathrm A$ chỉ có một phản hồi: $10+0{,}9\cdot(-1{,}345)\approx8{,}789$. Giá trị ở $\mathrm A$ nhỏ hơn $10$ vì $\mathrm A'$ nằm ở cạnh dưới, nơi chính sách chọn đều đi ra ngoài lưới với xác suất $\tfrac14$ mỗi bước. Với giá trị tối ưu, từ $\mathrm A$ tác tử nhảy tới $\mathrm A'$ rồi đi bắc bốn bước về $\mathrm A$, nên phần thưởng $10$ lặp lại mỗi $5$ bước và $v_*(\mathrm A)=10/(1-0{,}9^5)\approx24{,}419$. Ở nhiều ô, hai hành động cùng đạt cực đại trong (6.1), chẳng hạn ô góc dưới trái đi bắc hay đông đều theo một đường ngắn nhất về $\mathrm A$.

**Giới hạn.** $v_*$ không lấy được bằng `GIẢI-TUYẾN-TÍNH`: ta kiểm được nó bằng Định lý 03.17 khi đã có một ứng viên, nhưng $4^{25}$ chính sách tất định không liệt kê được.
:::

![Hai lưới 5 hàng 5 cột. Lưới trái, (a) động lực đặc biệt: ô A ở hàng 1 cột 2, ô A' ở hàng 5 cột 2, ô B ở hàng 1 cột 4, ô B' ở hàng 3 cột 4; mũi tên từ A xuống A' ghi +10, mũi tên từ B xuống B' ghi +5. Lưới phải, (b) giá trị v_π của chính sách chọn đều, γ = 0,9, theo hàng từ trên xuống: 3,3 8,8 4,4 5,3 1,5; 1,5 3,0 2,3 1,9 0,5; 0,1 0,7 0,7 0,4 −0,4; −1,0 −0,4 −0,4 −0,6 −1,2; −1,9 −1,3 −1,2 −1,4 −2,0.](img/lec-03/gridworld-5x5.svg)

Phần (a) vẽ hai bước nhảy có phần thưởng dương; phần (b) xếp nghiệm của hệ $25$ ẩn theo vị trí ô, làm tròn một chữ số. Mọi ô của hai hàng dưới có giá trị âm: chúng xa $\mathrm A$ và $\mathrm B$, và ở cạnh dưới, chính sách chọn đều đi ra ngoài lưới với xác suất $\tfrac14$ mỗi bước.

::: application Tình huống 03.2 (CartPole rời rạc hóa: ô không còn bảo đảm tính Markov)
**Bài toán.** Môi trường `CartPole-v1` trong notebook thực hành CartPole: trạng thái vật lý $(x,\dot x,\theta,\dot\theta)$ gồm vị trí, vận tốc của xe, góc và vận tốc góc của cột; hành động đẩy trái hoặc đẩy phải; phần thưởng $+1$ mỗi bước; lượt kết thúc khi cột nghiêng quá $12^\circ$ hoặc xe ra khỏi đoạn $\lvert x\rvert\le2{,}4$. Notebook chia $x$, $\dot x$ thành $3$ khoảng và $\theta$, $\dot\theta$ thành $6$ khoảng, được $324$ ô, rồi đánh giá chính sách $\pi_0$ đẩy phải khi góc không âm, đẩy trái khi góc âm, với $\gamma=0{,}99$.

**Giả thiết bị vi phạm.** Các trạng thái vật lý trong cùng một ô có thể sang các ô khác nhau, và ô kế phụ thuộc vị trí bên trong ô hiện tại. Nếu dãy ô đã đi qua mang thông tin về vị trí đó, xác suất sang ô kế còn phụ thuộc lịch sử, trái với Định nghĩa 02.4. Bước hỏng đầu tiên là Bổ đề 03.1(b): trọng số của tầng phản hồi không còn là một hàm cố định của (ô, hành động). Kéo theo, Bổ đề 03.2(b) hỏng: kỳ vọng của lợi tức sau một lịch sử kết thúc ở ô $s$ không còn bằng một số chung $v(s)$.

**Cách xử lý.** Notebook lấy $200$ trạng thái vật lý đều trong mỗi ô, chạy một bước với mỗi hành động và đếm ô kế, được một bảng $\hat p(s'\mid s,a)$. Bảng đó là hàm động lực của một MDP hữu hạn thay thế, có tính Markov theo cách dựng. Một lần chạy đã nhúng trong notebook giải hệ $324$ ẩn của $\pi_0$ trên MDP thay thế, với phần dư $2{,}1\cdot10^{-14}$ và các giá trị từ $6{,}335$ tới $31{,}080$.

**Giới hạn.** Định lý 03.10 bảo đảm nghiệm đúng cho MDP thay thế. Khoảng cách giữa nghiệm và lợi tức kỳ vọng thật của $\pi_0$ trên CartPole liên tục phụ thuộc cách chia ô.
:::

**Câu hỏi tự kiểm tra.**

1. Ở lưới $5\times5$, kiểm phương trình Bellman tại $\mathrm B$ dưới chính sách chọn đều, biết $v_\pi(\mathrm B')\approx0{,}358$.
2. Ở CartPole, giả thiết nào của Định lý 03.5 vẫn thỏa cho MDP thay thế nhưng không thỏa cho dãy ô quan sát trên môi trường thật?

::: solution Lời giải câu hỏi tự kiểm tra
1. Tại $\mathrm B$ mọi hành động cho phản hồi $(\mathrm B',5)$, nên $v_\pi(\mathrm B)=5+0{,}9\cdot0{,}358\approx5{,}322$.
2. Tính Markov của trạng thái. MDP thay thế có tính Markov vì nó được định nghĩa bằng bảng $\hat p$; dãy ô trên môi trường thật thì không, vì ô kế còn phụ thuộc vị trí bên trong ô.
:::


## Tóm tắt chương

- Tách lợi tức ở bước đầu và dùng tính Markov của phần tương lai, giá trị của chính sách $\pi$ thỏa phương trình Bellman kỳ vọng $v_\pi(s)=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)[r+\gamma v_\pi(s')]$; trên xe đua với $\gamma=\tfrac12$, $3{,}5=2+\tfrac12(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5)$ (Bổ đề 03.2, Định lý 03.5).
- Giá trị hành động là $q_\pi(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)v_\pi(s')$ và $v_\pi(s)=\sum_a\pi(a\mid s)q_\pi(s,a)$; $q_{\pi_1}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot3{,}5=2{,}75$ (Mệnh đề 03.3, 03.4).
- Với ma trận chuyển $P_\pi$ và vector phần thưởng $r_\pi$, phương trình là $(I-\gamma P_\pi)v_\pi=r_\pi$; khi $\gamma<1$ ma trận khả nghịch và $v_\pi=\sum_k\gamma^kP_\pi^kr_\pi$; khi $\gamma=1$, luôn chậm làm hệ suy biến vì lượt không kết thúc (Định lý 03.10, Ví dụ 03.5).
- Thuật toán `ĐÁNH-GIÁ-GIẢI-HỆ` gồm `LẬP-HỆ`, `GIẢI-TUYẾN-TÍNH`, `KIỂM-PHẦN-DƯ`, `TÍNH-Q`; trên luôn nhanh nó cho $v=(-\tfrac23;-10)$ và $q(\mathrm M,\mathrm{ch})=\tfrac23>v(\mathrm M)$; khử Gauss tốn khoảng $\tfrac23n^3$ phép tính (Thuật toán 03.11, Nhận xét 03.12).
- $\pi\ge\pi'$ khi $v_\pi\ge v_{\pi'}$ ở mọi trạng thái, một thứ tự bộ phận: với $\gamma=0$, luôn chậm $(1;1)$ và luôn nhanh $(2;-10)$ không so sánh được; $v_*=\sup_\pi v_\pi$, chính sách tối ưu đạt $v_*$ ở mọi trạng thái (Định nghĩa 03.13, 03.14).
- Phương trình Bellman tối ưu thay trung bình theo $\pi$ bằng cực đại theo $a$; nếu $v$ thỏa nó và $\pi$ tham lam theo $v$ thì $v=v_\pi=v_*$; trên xe đua, $\pi_1$ tối ưu với $v_*=(3{,}5;2{,}5)$ (Định lý 03.17, Ví dụ 03.10).
- $q_*(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)v_*(s')$ và $v_*(s)=\max_aq_*(s,a)$; chính sách tham lam theo $q_*$ là tối ưu và chọn hành động không cần $p$ (Hệ quả 03.18).
- Phép giải trực tiếp không dùng được cho (6.1): phương trình không tuyến tính, số chính sách tất định là $\lvert\mathcal A\rvert^n$, mỗi lần giải cần $p$ và khoảng $\tfrac23n^3$ phép tính (Nhận xét 03.19).

Định lý 03.17 chứng nhận một ứng viên cho trước. Khi không liệt kê được các chính sách, chúng ta cần một cách tìm ứng viên đó.

**Câu hỏi ôn cuối chương.**

1. Vì sao giải hệ cho bốn chính sách tất định của xe đua rồi so sánh chưa chứng minh được $\pi_1$ tối ưu trên $\Pi$?
2. Vì sao một nghiệm của phương trình Bellman tối ưu cho ngay chính sách tối ưu, còn một nghiệm của phương trình Bellman kỳ vọng của $\pi$ thì không?
3. Ở một trạng thái, $q_*(s,\cdot)=(4;4;1)$. Có bao nhiêu chính sách tất định tham lam theo $q_*$ tại trạng thái này, và chúng có cùng giá trị không?

::: solution Lời giải câu hỏi ôn cuối chương
1. $\Pi$ chứa mọi chính sách ngẫu nhiên, tức mọi điểm của hình vuông $[0,1]^2$; bảng của Ví dụ 03.8 chỉ chạm bốn góc. Định lý 03.17 phủ cả hình vuông: $v_{\pi_1}$ thỏa (6.1) (Ví dụ 03.10), nên $v_{\pi'}\le v_{\pi_1}$ với mọi $\pi'\in\Pi$.
2. Theo Định lý 03.17, một nghiệm $v$ của phương trình tối ưu bằng $v_*$, và chọn tham lam theo $v$ cho một chính sách đạt $v_*$. Nghiệm của phương trình kỳ vọng chỉ là $v_\pi$; chính sách tham lam theo $v_\pi$ có thể khác $\pi$, như ở §6.1, nơi tham lam theo $v_{\pi_{\mathrm{nh}}}$ cho luôn chậm.
3. Hai: chọn hành động thứ nhất hoặc thứ hai, theo quy tắc phá hòa. Theo Hệ quả 03.18 cả hai đều tối ưu, nên có cùng giá trị $v_*$.
:::

## Bài tập củng cố

Các bài dùng xe đua của Ví dụ 03.1: $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ kết thúc; $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$; $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$; $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$; $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$. Năm chính sách $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_2$, $\pi_{\mathrm{deu}}$ như ở bảng của Ví dụ 03.1. Vector viết theo thứ tự $(\mathrm M;\mathrm N)$.

### Mức nhận biết

::: exercise Bài tập 03.1 (Phương trình Bellman của chính sách chọn đều)
Với $\gamma=\tfrac12$:

- (a) Viết phương trình Bellman kỳ vọng (2.3) của $\pi_{\mathrm{deu}}$ tại Mát và tại Nóng, rút gọn về dạng $v(\mathrm M)=\alpha+\beta v(\mathrm M)+\delta v(\mathrm N)$; không cần giải.
- (b) Từ $v_{\pi_1}=(3{,}5;2{,}5)$, tính $q_{\pi_1}(\mathrm N,\mathrm{ch})$ và $q_{\pi_1}(\mathrm N,\mathrm{nh})$.
- (c) Trong phép thế dẫn tới (a), chỗ nào dùng tính Markov của phần tương lai?
:::

::: hint
Ở (a), mỗi trạng thái có hai hành động với trọng số $\tfrac12$; viết vế phải của mỗi hành động theo (2.1) rồi lấy trung bình. Ở (b), dùng (2.1) với $v_{\pi_1}(\mathrm Q)=0$.
:::

::: solution
**Câu (a).** Tại Mát, chậm cho $1+\tfrac12v(\mathrm M)$, nhanh cho $2+\tfrac12\bigl(\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)\bigr)$; trung bình:
$$
\begin{aligned}
v(\mathrm M)&=\tfrac12\bigl[1+\tfrac12v(\mathrm M)\bigr]+\tfrac12\bigl[2+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N)\bigr]\\
&=\tfrac32+\tfrac38v(\mathrm M)+\tfrac18v(\mathrm N).
\end{aligned}
$$
Tại Nóng, chậm cho $1+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N)$, nhanh cho $-10$:
$$
v(\mathrm N)=-\tfrac92+\tfrac18v(\mathrm M)+\tfrac18v(\mathrm N).
$$

**Câu (b).** $q_{\pi_1}(\mathrm N,\mathrm{ch})=1+\tfrac12\bigl(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5\bigr)=1+\tfrac12\cdot3=2{,}5$, và $q_{\pi_1}(\mathrm N,\mathrm{nh})=-10+\tfrac12\cdot0=-10$.

**Câu (c).** Chỗ thay kỳ vọng của lợi tức từ bước $1$, khi xe đã tới $s'$ sau một lịch sử cụ thể, bằng $v(s')$: đó là Bổ đề 03.2(b), dùng tính Markov và tính dừng của $\pi_{\mathrm{deu}}$.

**Kiểm tra lại.** Lỗi thường gặp là quên trọng số $\tfrac12$ của chính sách trước số hạng $-10$.
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 03.2 (Hệ không chiết khấu của năm chính sách)
Với $\gamma=1$:

- (a) Với mỗi chính sách trong năm chính sách, lập $I-P_\pi$ và cho biết nó có khả nghịch không.
- (b) Với các chính sách cho ma trận khả nghịch, giải hệ $(I-P_\pi)v=r_\pi$.
- (c) Với các chính sách cho ma trận suy biến, chỉ ra một phương trình hay một tổ hợp phương trình mâu thuẫn, và nối kết quả với việc lượt có chắc kết thúc không.
:::

::: hint
Viết hàng của $P_\pi$ là trung bình theo $\pi$ của các hàng $p(\cdot\mid s,a)$; cột $\mathrm Q$ bị bỏ. Ma trận $2\times2$ khả nghịch khi định thức khác $0$.
:::

::: solution
**Câu (a).** Bảng ma trận và định thức:

| Chính sách | $P_\pi$ | $r_\pi$ | $\det(I-P_\pi)$ |
|---|---|---|---:|
| $\pi_1$ | $\begin{pmatrix}1/2&1/2\\1/2&1/2\end{pmatrix}$ | $(2;1)$ | $0$ |
| $\pi_{\mathrm{ch}}$ | $\begin{pmatrix}1&0\\1/2&1/2\end{pmatrix}$ | $(1;1)$ | $0$ |
| $\pi_2$ | $\begin{pmatrix}1&0\\0&0\end{pmatrix}$ | $(1;-10)$ | $0$ |
| $\pi_{\mathrm{nh}}$ | $\begin{pmatrix}1/2&1/2\\0&0\end{pmatrix}$ | $(2;-10)$ | $\tfrac12$ |
| $\pi_{\mathrm{deu}}$ | $\begin{pmatrix}3/4&1/4\\1/4&1/4\end{pmatrix}$ | $(\tfrac32;-\tfrac92)$ | $\tfrac18$ |

Ba chính sách $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_2$ cho ma trận suy biến; $\pi_{\mathrm{nh}}$ và $\pi_{\mathrm{deu}}$ cho ma trận khả nghịch.

**Câu (b).** Với $\pi_{\mathrm{nh}}$, $I-P=\begin{pmatrix}1/2&-1/2\\0&1\end{pmatrix}$ có nghịch đảo $\begin{pmatrix}2&1\\0&1\end{pmatrix}$, nên $v=(2\cdot2+1\cdot(-10);\,-10)=(-6;-10)$, khớp Ví dụ 02.10. Với $\pi_{\mathrm{deu}}$, $I-P=\begin{pmatrix}1/4&-1/4\\-1/4&3/4\end{pmatrix}$; nhân hai phương trình với $4$:
$$
\begin{aligned}
v(\mathrm M)-v(\mathrm N)&=6,\\
-v(\mathrm M)+3v(\mathrm N)&=-18 .
\end{aligned}
$$
Cộng hai phương trình: $2v(\mathrm N)=-12$, nên $v(\mathrm N)=-6$ và $v(\mathrm M)=0$. Cách khác: $(I-P)^{-1}=8\begin{pmatrix}3/4&1/4\\1/4&1/4\end{pmatrix}=\begin{pmatrix}6&2\\2&2\end{pmatrix}$, cho $v=(9-9;\,3-9)=(0;-6)$.

**Câu (c).** Với $\pi_1$, hai phương trình là $\tfrac12v(\mathrm M)-\tfrac12v(\mathrm N)=2$ và $-\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)=1$; cộng lại được $0=3$. Với $\pi_{\mathrm{ch}}$ và $\pi_2$, hàng Mát là $0\cdot v(\mathrm M)=1$. Dưới ba chính sách này, từ Mát (và dưới $\pi_1$ và $\pi_{\mathrm{ch}}$, cả từ Nóng) xe không bao giờ vào $\mathrm Q$, nên lợi tức không chiết khấu là tổng vô hạn các số dương. Dưới $\pi_{\mathrm{nh}}$ và $\pi_{\mathrm{deu}}$, từ mọi trạng thái lượt kết thúc với xác suất $1$, đúng điều kiện ở dòng "Phạm vi" của Định lý 03.10.

**Kiểm tra lại.** Với $\pi_{\mathrm{deu}}$: $\tfrac14\cdot0-\tfrac14\cdot(-6)=\tfrac32$ và $-\tfrac14\cdot0+\tfrac34\cdot(-6)=-\tfrac92$. Lỗi thường gặp là thêm cột $\mathrm Q$ vào $P_\pi$, làm mọi tổng hàng bằng $1$ và mọi ma trận suy biến.
:::

::: exercise Bài tập 03.3 (Chạy ĐÁNH-GIÁ-GIẢI-HỆ cho chính sách chọn đều)
Với $\gamma=\tfrac12$, chạy Thuật toán 03.11 cho $\pi_{\mathrm{deu}}$:

- (a) `LẬP-HỆ`: tính $P_{\pi_{\mathrm{deu}}}$, $r_{\pi_{\mathrm{deu}}}$ và tổng mỗi hàng.
- (b) `GIẢI-TUYẾN-TÍNH`: tính $I-\tfrac12P$, định thức, rồi $v$.
- (c) `KIỂM-PHẦN-DƯ` bằng phân số, và `TÍNH-Q`.
- (d) So $v_{\pi_{\mathrm{deu}}}$ với $v_{\pi_1}=(3{,}5;2{,}5)$.
:::

::: hint
Nhân hai phương trình của hệ với $8$ để khử mẫu số. Kiểm $v$ bằng (2.2): $v(s)$ là trung bình của hai giá trị hành động.
:::

::: solution
**Câu (a).** Hàng Mát: $\tfrac12(1,0)+\tfrac12(\tfrac12,\tfrac12)=(\tfrac34,\tfrac14)$, $r(\mathrm M)=\tfrac12\cdot1+\tfrac12\cdot2=\tfrac32$, tổng hàng $1$. Hàng Nóng: $\tfrac12(\tfrac12,\tfrac12)+\tfrac12(0,0)=(\tfrac14,\tfrac14)$, $r(\mathrm N)=\tfrac12\cdot1+\tfrac12\cdot(-10)=-\tfrac92$, tổng hàng $\tfrac12$.

**Câu (b).**
$$
I-\tfrac12P=\begin{pmatrix}5/8&-1/8\\-1/8&7/8\end{pmatrix},\qquad\det=\tfrac{35}{64}-\tfrac1{64}=\tfrac{17}{32}.
$$
Nhân với $8$: $5v(\mathrm M)-v(\mathrm N)=12$ và $-v(\mathrm M)+7v(\mathrm N)=-36$. Từ phương trình đầu, $v(\mathrm N)=5v(\mathrm M)-12$; thế vào phương trình sau:
$$
\begin{aligned}
-v(\mathrm M)+35v(\mathrm M)-84&=-36,\\
34v(\mathrm M)&=48,\\
v(\mathrm M)&=\tfrac{24}{17}\approx1{,}412,\qquad v(\mathrm N)=\tfrac{120}{17}-12=-\tfrac{84}{17}\approx-4{,}941 .
\end{aligned}
$$

**Câu (c).** Hàng Mát: $\tfrac58\cdot\tfrac{24}{17}-\tfrac18\cdot(-\tfrac{84}{17})=\tfrac{120+84}{136}=\tfrac32$; hàng Nóng: $-\tfrac18\cdot\tfrac{24}{17}+\tfrac78\cdot(-\tfrac{84}{17})=\tfrac{-24-588}{136}=-\tfrac92$; phần dư $0$. Với $\tfrac12\bigl(\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)\bigr)=\tfrac14\cdot(-\tfrac{60}{17})=-\tfrac{15}{17}$:
$$
q(\mathrm M,\mathrm{ch})=1+\tfrac{12}{17}=\tfrac{29}{17},\quad q(\mathrm M,\mathrm{nh})=2-\tfrac{15}{17}=\tfrac{19}{17},\quad q(\mathrm N,\mathrm{ch})=1-\tfrac{15}{17}=\tfrac2{17},\quad q(\mathrm N,\mathrm{nh})=-10 .
$$

**Câu (d).** $v_{\pi_1}-v_{\pi_{\mathrm{deu}}}=(\tfrac{71}{34};\tfrac{253}{34})\approx(2{,}088;7{,}441)$: $\pi_1$ hơn chọn đều ở cả hai trạng thái, nhiều nhất ở Nóng, nơi chọn đều quá nhiệt với xác suất $\tfrac12$.

**Kiểm tra lại.** Theo (2.2), $\tfrac12\bigl(\tfrac{29}{17}+\tfrac{19}{17}\bigr)=\tfrac{24}{17}$ và $\tfrac12\bigl(\tfrac2{17}-10\bigr)=-\tfrac{84}{17}$. Lỗi thường gặp là để hàng Nóng có tổng $1$ bằng cách chia lại xác suất.
:::

::: exercise Bài tập 03.4 (Thứ tự khi $\gamma=0$)
Với $\gamma=0$:

- (a) Tính giá trị của bốn chính sách tất định $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_2$, $\pi_{\mathrm{nh}}$.
- (b) Trong sáu cặp chính sách, cặp nào so sánh được theo Định nghĩa 03.13, cặp nào không?
- (c) Chứng minh $v_*=(2;1)$.
:::

::: hint
Khi $\gamma=0$, lợi tức chỉ còn phần thưởng đầu. Ở (c), chặn $v_\pi(s)$ của một chính sách ngẫu nhiên bằng $\max_ar(s,a)$.
:::

::: solution
**Câu (a).** $v_\pi(s)=r(s,\pi(s))$: $v_{\pi_1}=(2;1)$, $v_{\pi_{\mathrm{ch}}}=(1;1)$, $v_{\pi_2}=(1;-10)$, $v_{\pi_{\mathrm{nh}}}=(2;-10)$.

**Câu (b).** So sánh được năm cặp: $\pi_1\ge\pi_{\mathrm{ch}}$, $\pi_1\ge\pi_2$, $\pi_1\ge\pi_{\mathrm{nh}}$, $\pi_{\mathrm{ch}}\ge\pi_2$, $\pi_{\mathrm{nh}}\ge\pi_2$. Cặp $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$ không so sánh được: $1<2$ ở Mát nhưng $1>-10$ ở Nóng.

**Câu (c).** Với mọi $\pi\in\Pi$, $v_\pi(s)=\sum_a\pi(a\mid s)r(s,a)\le\max_ar(s,a)$, tức $v_\pi\le(2;1)$. Chính sách $\pi_1$ đạt $(2;1)$, nên $\sup$ đạt được và $v_*=(2;1)$.

**Kiểm tra lại.** Lỗi thường gặp là kết luận luôn nhanh tốt hơn luôn chậm vì lớn hơn ở Mát; Định nghĩa 03.13 đòi bất đẳng thức ở mọi trạng thái.
:::

### Mức vận dụng

::: exercise Bài tập 03.5 (Chi phí mỗi bước đổi chính sách tối ưu)
Như Ví dụ 02.12, trừ chi phí $c=13$ vào phần thưởng của mọi chuyển từ Mát và Nóng, kể cả chuyển vào $\mathrm Q$; $\gamma=\tfrac12$.

- (a) Tính $v_\pi$ cho $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_2$, $\pi_{\mathrm{nh}}$.
- (b) Kiểm $v=(-\tfrac{67}3;-23)$ thỏa phương trình Bellman tối ưu.
- (c) Kết luận chính sách tối ưu và giải thích bằng lời vì sao nó lái nhanh ở Nóng.
:::

::: hint
Phần thưởng mới: chậm ở Mát $-12$, nhanh ở Mát $-11$, chậm ở Nóng $-12$, nhanh ở Nóng $-23$. Dưới $\pi_1$, hai giá trị chênh nhau đúng hiệu phần thưởng đầu.
:::

::: solution
**Câu (a).** Luôn nhanh: $v(\mathrm N)=-23$; $v(\mathrm M)=-11+\tfrac14v(\mathrm M)-\tfrac{23}4$, nên $\tfrac34v(\mathrm M)=-\tfrac{67}4$ và $v(\mathrm M)=-\tfrac{67}3$. $\pi_2$: $v(\mathrm M)=-12+\tfrac12v(\mathrm M)$, nên $(-24;-23)$. Luôn chậm: $v(\mathrm M)=-24$, $v(\mathrm N)=-12-6+\tfrac14v(\mathrm N)$, nên $(-24;-24)$. $\pi_1$: $v(\mathrm M)-v(\mathrm N)=1$ và $v(\mathrm N)=-12+\tfrac12\bigl(v(\mathrm N)+\tfrac12\bigr)$, nên $(-\tfrac{45}2;-\tfrac{47}2)$.

**Câu (b).** Với $v=(-\tfrac{67}3;-23)$, trung bình trạng thái kế dưới nhanh ở Mát và chậm ở Nóng là $\tfrac12\bigl(-\tfrac{67}3-23\bigr)=-\tfrac{68}3$.
Tại Mát, hai hành động chậm và nhanh cho
$$
\max\bigl\{-12+\tfrac12\cdot(-\tfrac{67}3),\ -11+\tfrac12\cdot(-\tfrac{68}3)\bigr\}=\max\bigl\{-\tfrac{139}6,\ -\tfrac{67}3\bigr\}=-\tfrac{67}3 .
$$
Tại Nóng, hai hành động chậm và nhanh cho
$$
\max\bigl\{-12+\tfrac12\cdot(-\tfrac{68}3),\ -23\bigr\}=\max\bigl\{-\tfrac{70}3,\ -23\bigr\}=-23 .
$$
Cả hai cực đại bằng thành phần tương ứng của $v$, nên $v$ thỏa phương trình.

**Câu (c).** Luôn nhanh tham lam theo $v$, nên theo Định lý 03.17 nó tối ưu và $v_*=(-\tfrac{67}3;-23)$. Ở Nóng, lái chậm tốn $12$ mỗi bước và giữ xe trong lượt với xác suất $1$; quá nhiệt ngay tốn $23$ một lần, ít hơn chi phí kỳ vọng của việc ở lại.

**Kiểm tra lại.** Giá trị của bốn chính sách đều nhỏ hơn hoặc bằng $v_*$ ở từng trạng thái: $-24,-\tfrac{45}2\le-\tfrac{67}3$ ở Mát và $-24,-\tfrac{47}2\le-23$ ở Nóng. Lỗi thường gặp là quên trừ $c$ ở chuyển vào $\mathrm Q$.
:::

::: exercise Bài tập 03.6 ($\pi_1$ tối ưu với mọi hệ số chiết khấu)
Với $\gamma\in[0,1)$ bất kỳ:

- (a) Chứng minh $v_{\pi_1}(\mathrm M)-v_{\pi_1}(\mathrm N)=1$ và tính $v_{\pi_1}$ theo $\gamma$.
- (b) Tính $q_{\pi_1}(\mathrm M,\mathrm{nh})-q_{\pi_1}(\mathrm M,\mathrm{ch})$ và $q_{\pi_1}(\mathrm N,\mathrm{ch})-q_{\pi_1}(\mathrm N,\mathrm{nh})$.
- (c) Kết luận $\pi_1$ tối ưu với mọi $\gamma<1$; ghi các số ở $\gamma=0{,}9$.
:::

::: hint
Dưới $\pi_1$, Mát và Nóng có cùng phân phối trạng thái kế. Đặt $\bar v=\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)$.
:::

::: solution
**Câu (a).** Phương trình Bellman cho $v(\mathrm M)=2+\gamma\bar v$ và $v(\mathrm N)=1+\gamma\bar v$, nên hiệu bằng $1$ và $\bar v=v(\mathrm N)+\tfrac12$. Thế vào phương trình Nóng:
$$
\begin{aligned}
v(\mathrm N)&=1+\gamma v(\mathrm N)+\tfrac\gamma2,\\
v_{\pi_1}(\mathrm N)&=\frac{1+\gamma/2}{1-\gamma},\qquad v_{\pi_1}(\mathrm M)=\frac{2-\gamma/2}{1-\gamma}.
\end{aligned}
$$

**Câu (b).** $q(\mathrm M,\mathrm{nh})=v(\mathrm M)$ và $q(\mathrm M,\mathrm{ch})=1+\gamma v(\mathrm M)$, nên hiệu là $(1-\gamma)v(\mathrm M)-1=2-\tfrac\gamma2-1=1-\tfrac\gamma2$. $q(\mathrm N,\mathrm{ch})=v(\mathrm N)$ và $q(\mathrm N,\mathrm{nh})=-10$, nên hiệu là $v(\mathrm N)+10$.

**Câu (c).** Với $\gamma<1$, $1-\tfrac\gamma2>0$ và $v(\mathrm N)+10>0$, nên ở mỗi trạng thái hành động của $\pi_1$ đạt cực đại: $v_{\pi_1}$ thỏa phương trình Bellman tối ưu và $\pi_1$ tham lam theo nó. Theo Định lý 03.17, $\pi_1$ tối ưu. Với $\gamma=0{,}9$: $v_*=(15{,}5;14{,}5)$, hai hiệu là $0{,}55$ và $24{,}5$.

**Kiểm tra lại.** Với $\gamma=\tfrac12$, (a) cho $(\tfrac{1{,}75}{0{,}5};\tfrac{1{,}25}{0{,}5})=(3{,}5;2{,}5)$, khớp Ví dụ 03.6. Lỗi thường gặp là chỉ so phần thưởng một bước ở Mát, $2>1$, mà bỏ qua việc lái nhanh có thể đưa xe sang Nóng.
:::

<!-- note-topic-id: lec-03-topic-11 -->
<!-- note-collapsed -->
## Đọc thêm: Tính Markov của phần tương lai, trường hợp không chiết khấu và sự tồn tại của chính sách tối ưu

### Chứng minh Bổ đề 03.2

Nhắc lại giả thiết: MDP hữu hạn với trạng thái kết thúc hấp thụ; chính sách $\pi$ trên trạng thái; $\lvert R_{t+1}\rvert\le R_{\max}$ và $0\le\gamma<1$; lịch sử $h_t$ kết thúc ở $s$ và có xác suất dương. Chứng minh đi qua một công thức cho xác suất của một đoạn quỹ đạo, rồi qua lợi tức cắt sau $K$ bước.

::: proof Chứng minh Bổ đề 03.2
Với $K\ge1$ và các giá trị $a_{t+i}$, $r_{t+i+1}$, $s_{t+i+1}$, $0\le i<K$, gọi $E_i$ là sự kiện $\{A_{t+i}=a_{t+i},R_{t+i+1}=r_{t+i+1},S_{t+i+1}=s_{t+i+1}\}$ và đặt $s_t=s$.

**Xác suất của một đoạn.** Ta chứng minh bằng quy nạp theo $K$ rằng
$$
\Pr\bigl(E_0\cap\dots\cap E_{K-1}\mid H_t=h_t\bigr)=\prod_{i=0}^{K-1}\pi(a_{t+i}\mid s_{t+i})\,p(s_{t+i+1},r_{t+i+1}\mid s_{t+i},a_{t+i}).
\tag{Đ.1}
$$
Theo quy ước hấp thụ, sau khi vào trạng thái kết thúc, mọi hành động cho trạng thái kế là chính trạng thái đó, phần thưởng $0$, với xác suất $1$; vì hành động ở đó không đổi kết quả, mỗi bộ sau bước kết thúc góp thừa số $1$. Với $K=1$, quy tắc nhân tách vế trái thành $\Pr(A_t=a_t\mid H_t=h_t)$ nhân $\Pr(S_{t+1}=s_{t+1},R_{t+1}=r_{t+1}\mid H_t=h_t,A_t=a_t)$; thừa số đầu là $\pi(a_t\mid s)$ (Định nghĩa 02.12), thừa số sau là $p(s_{t+1},r_{t+1}\mid s,a_t)$ (Định nghĩa 02.8). Từ $K$ sang $K+1$: nếu vế phải với $K$ bằng $0$ thì cả hai vế với $K+1$ bằng $0$; nếu dương, sự kiện $\{H_t=h_t\}\cap E_0\cap\dots\cap E_{K-1}$ là một lịch sử $h_{t+K}$ có xác suất dương, kết thúc ở $s_{t+K}$, và trường hợp $K=1$ áp dụng tại bước $t+K$ cho thừa số thứ $K+1$.

**Đoạn hữu hạn, phần (a).** Áp dụng (Đ.1) cho quá trình xuất phát ở $s$, với $t=0$ và $h_0=(s)$, ta được cùng tích. Hai tích bằng nhau vì $\pi$ và $p$ là cùng một hàm ở bước $t+i$ và ở bước $i$: đó là chỗ dùng tính dừng. Việc mỗi thừa số chỉ chứa trạng thái hiện tại, không chứa phần lịch sử trước $s$, là chỗ dùng tính Markov.

**Lợi tức cắt, phần (b).** Đặt $G_t^{[K]}=\sum_{j=0}^{K-1}\gamma^jR_{t+j+1}$. Đây là một hàm của $K$ bộ tiếp theo, nên theo (a),
$$
\mathbb E\bigl[G_t^{[K]}\mid H_t=h_t\bigr]=\mathbb E_\pi\bigl[G_0^{[K]}\mid S_0=s\bigr].
$$
Trên mọi quỹ đạo, $\lvert G_t-G_t^{[K]}\rvert\le\sum_{j\ge K}\gamma^jR_{\max}=\gamma^KR_{\max}/(1-\gamma)$, và tương tự cho $G_0$. Cộng và trừ hai kỳ vọng bằng nhau ở trên:
$$
\begin{aligned}
\bigl\lvert\mathbb E[G_t\mid H_t=h_t]-v_\pi(s)\bigr\rvert
&\le\bigl\lvert\mathbb E[G_t-G_t^{[K]}\mid H_t=h_t]\bigr\rvert+\bigl\lvert\mathbb E_\pi[G_0^{[K]}-G_0\mid S_0=s]\bigr\rvert\\
&\le\frac{2\gamma^KR_{\max}}{1-\gamma}.
\end{aligned}
$$
Vế trái không phụ thuộc $K$ và vế phải tiến tới $0$, nên vế trái bằng $0$.

**Phần (c).** Theo kỳ vọng toàn phần, $\mathbb E_\pi[G_t\mid S_t=s]$ là trung bình có trọng số của các $\mathbb E_\pi[G_t\mid H_t=h_t]$ trên các lịch sử $h_t$ kết thúc ở $s$, có xác suất dương. Mỗi số hạng bằng $v_\pi(s)$ theo (b), và các trọng số cộng lại bằng $1$.

**Phần (d).** Khi biết $H_t=h_t$ và $A_t=a$, phép quy nạp của (Đ.1) với thừa số đầu $\pi(a_t\mid s)$ thay bằng $1$ cho xác suất của phần quỹ đạo sau đó, và tích nhận được trùng tích của quá trình xuất phát ở $s$ với hành động đầu $a$, sau đó theo $\pi$. Phép cắt và qua giới hạn của (b) cho $\mathbb E[G_t\mid H_t=h_t,A_t=a]=q_\pi(s,a)$; lấy trung bình theo lịch sử như ở (c) cho phát biểu thứ hai. $\square$
:::

Bổ đề không cần chính sách được theo trước bước $t$: lịch sử $h_t$ có thể sinh ra bởi một cách hành động bất kỳ. Điều này cho phép dùng Bổ đề 03.2(b) trong chứng minh Mệnh đề 03.3, nơi hành động đầu được ấn định chứ không do $\pi$ chọn.

### Trường hợp không chiết khấu khi lượt kết thúc chắc chắn

Với $\gamma=1$, bước "khả nghịch" trong chứng minh Định lý 03.10 không dùng được, và Ví dụ 03.5 cho thấy hệ có thể vô nghiệm. Khi dưới $\pi$ lượt chắc chắn kết thúc từ mọi trạng thái, $v_\pi$ tồn tại, duy nhất và thỏa hệ (Sutton và Barto, 2018, §4.1).

Giả sử dưới $\pi$, từ mọi trạng thái, lượt kết thúc với xác suất $1$. Với mỗi $s_i$ có một $m_i$ sao cho xác suất kết thúc trong $m_i$ bước từ $s_i$ là dương. Đặt $m=\max_im_i$. Tổng hàng $i$ của $P_\pi^m$ là xác suất chưa kết thúc sau $m$ bước khi xuất phát ở $s_i$, nên mọi tổng hàng của $P_\pi^m$ không vượt quá một số $\rho<1$, vì tập trạng thái hữu hạn. Lập luận chuẩn cực đại của Định lý 03.10 cho $\lVert P_\pi^mx\rVert_\infty\le\rho\lVert x\rVert_\infty$. Nếu $(I-P_\pi)x=0$ thì $x=P_\pi x=\dots=P_\pi^mx$, nên $\lVert x\rVert_\infty\le\rho\lVert x\rVert_\infty$ và $x=0$: $I-P_\pi$ khả nghịch.

Hai chính sách của xe đua thỏa điều kiện này.

- **Luôn nhanh.** Từ Nóng xe quá nhiệt ngay; từ Mát, mỗi bước xe sang Nóng với xác suất $\tfrac12$. Lũy thừa $P_{\pi_{\mathrm{nh}}}^k=\begin{pmatrix}2^{-k}&2^{-k}\\0&0\end{pmatrix}$ với $k\ge1$ tiến tới $0$, và $\sum_{k\ge0}P_{\pi_{\mathrm{nh}}}^k=\begin{pmatrix}2&1\\0&1\end{pmatrix}$, đúng nghịch đảo của Bài tập 03.2.
- **Chọn đều.** Từ Nóng, mỗi bước xe quá nhiệt với xác suất $\tfrac12$; từ Mát, mỗi bước xe sang Nóng với xác suất $\tfrac14$. Với $m=2$, tổng hàng của $P_{\pi_{\mathrm{deu}}}^2=\begin{pmatrix}5/8&1/4\\1/4&1/8\end{pmatrix}$ là $\tfrac78$ và $\tfrac38$, nên $\rho=\tfrac78$, và hệ cho $v_{\pi_{\mathrm{deu}}}=(0;-6)$.

Với $\gamma=1$, giá trị $(0;-6)$ của chọn đều cho thấy phần thưởng dương ở Mát và chi phí quá nhiệt cân bằng nhau khi xuất phát ở Mát. Dưới $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_2$, điều kiện không thỏa ở Mát, và Bài tập 03.2 cho thấy hệ của ba chính sách đó vô nghiệm.

### Sự tồn tại của chính sách tối ưu

::: remark Nhận xét 03.20 (Chính sách phụ thuộc lịch sử)
Một cách hành động được phép chọn $A_t$ theo toàn bộ $H_t$, không chỉ theo $S_t$, không cho giá trị lớn hơn $v_*$ ở trạng thái nào: cận trên của lợi tức kỳ vọng trên mọi cách hành động như vậy đạt được bằng một chính sách trên trạng thái (Szepesvári, 2010, §2.3).
:::

Chứng minh sự tồn tại nghiệm của (6.1) dùng tính co của phép lặp $v\mapsto\max_a\sum_{s',r}p(s',r\mid s,a)[r+\gamma v(s')]$ theo chuẩn cực đại, với hệ số $\gamma$ (Bertsekas, 2020, §5.1.2, Mệnh đề 5.1.5 và 5.1.8). Định lý 03.17 kiểm một nghiệm cụ thể, như ở Ví dụ 03.10 và Bài tập 03.5, 03.6.

### Phương trình tối ưu cho robot thu gom lon

Robot thu gom lon của Sutton và Barto (2018, Ví dụ 3.9) có hai mức pin, cao ($\mathrm H$) và thấp ($\mathrm L$). Ở mức cao, robot tìm lon ($\mathrm{tim}$) hoặc chờ ($\mathrm{cho}$); ở mức thấp còn có thể sạc ($\mathrm{sac}$). Tìm lon cho phần thưởng $r_{\mathrm{tim}}$; ở mức cao, pin giữ mức cao với xác suất $\alpha$; ở mức thấp, pin giữ mức thấp với xác suất $\beta$, còn với xác suất $1-\beta$ robot cạn pin, được đưa về sạc, nhận $-3$ và về mức cao. Chờ cho $r_{\mathrm{cho}}$ và giữ nguyên mức pin; sạc cho $0$ và đưa pin về mức cao. Phương trình (6.1) cho hai phương trình phi tuyến:
$$
\begin{aligned}
v_*(\mathrm H)&=\max\bigl\{r_{\mathrm{tim}}+\gamma[\alpha v_*(\mathrm H)+(1-\alpha)v_*(\mathrm L)],\ r_{\mathrm{cho}}+\gamma v_*(\mathrm H)\bigr\},\\
v_*(\mathrm L)&=\max\bigl\{\beta r_{\mathrm{tim}}-3(1-\beta)+\gamma[(1-\beta)v_*(\mathrm H)+\beta v_*(\mathrm L)],\ r_{\mathrm{cho}}+\gamma v_*(\mathrm L),\ \gamma v_*(\mathrm H)\bigr\}.
\end{aligned}
$$
Mỗi nhánh của cực đại là vế phải của (2.1) cho một hành động. Với mọi $r_{\mathrm{tim}}$, $r_{\mathrm{cho}}$, mọi $\alpha,\beta\in[0,1]$ và $0\le\gamma<1$, hệ có đúng một nghiệm, theo kết quả tồn tại ở §6.2. Bài tập 03.13 viết hệ tương ứng cho $q_*$.

**Câu hỏi tự kiểm tra.**

1. Trong chứng minh Bổ đề 03.2, bước nào cần $\gamma<1$, và vì sao phần (a) vẫn đúng khi $\gamma=1$?
2. Với $\gamma=1$ và $\pi_2$, xe xuất phát ở Nóng kết thúc ngay. Vì sao điều kiện của mục "Trường hợp không chiết khấu" vẫn không thỏa?

::: solution Lời giải câu hỏi tự kiểm tra
1. Bước qua giới hạn của phần (b), dùng chặn $2\gamma^KR_{\max}/(1-\gamma)$. Phần (a) chỉ nói về $K$ bước đầu, một tích hữu hạn các thừa số $\pi$ và $p$, không chứa $\gamma$.
2. Điều kiện đòi lượt kết thúc chắc chắn từ mọi trạng thái. Dưới $\pi_2$, từ Mát xe lái chậm và ở lại Mát mãi, nên hàng Mát của $P_{\pi_2}^m$ có tổng $1$ với mọi $m$.
:::

## Hướng dẫn đọc thêm và tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press: §3.5 (tr. 58–62) cho mục 2 và Tình huống 03.1 (Ví dụ 3.5, tr. 60); §3.6 (tr. 62–67) cho mục 5 và mục 6, Hình 3.4 (tr. 64), Ví dụ 3.9 (tr. 65–66); §3.6 (tr. 66) và §3.7 (tr. 67–68) cho giới hạn của phép giải trực tiếp và backgammon; §4.1 (tr. 74) cho dòng "Phạm vi" của Định lý 03.10.
- Szepesvári, C. (2010), *Algorithms for Reinforcement Learning*, Morgan & Claypool: §2.2, Ví dụ 1 (tr. 9–10) cho bài toán tồn kho ở mục 1.2; §2.3 (tr. 12–15) cho Định nghĩa 03.14, sự tồn tại chính sách tối ưu và Nhận xét 03.20; Phụ lục A.2, Định lý 2 và Hệ quả 5, cho Định lý 03.17.
- Bertsekas, D. P. (2020), *Rollout, Policy Iteration, and Distributed Reinforcement Learning*, Athena Scientific: §1.1 (tr. 2–4) cho chương trình backgammon của Tesauro và AlphaZero; §5.1.2, Mệnh đề 5.1.5 và 5.1.8, cho sự tồn tại nghiệm của (6.1).
- Klein, D. và Abbeel, P. (bài giảng trực tuyến), *CS188: Introduction to Artificial Intelligence*, University of California, Berkeley, bài giảng về quá trình quyết định Markov: xe đua ở Ví dụ 03.1.
- Bài giảng gốc của học phần (2025–2026), *Markov Decision Processes with Key Concepts*, tr. 28–58, và *Solving MDPs*, tr. 4–9, Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội: phương trình Bellman kỳ vọng, dạng ma trận, giá trị tối ưu và phương trình Bellman tối ưu; tr. 55 dùng xe đua với chính sách chọn đều và $\gamma=1$, không ghi số.
- Notebook thực hành Bài 04, `thuc-hanh-cartpole-quy-hoach-dong.ipynb`: số liệu của Tình huống 03.2.
- Giáo trình *Học máy thống kê*, chương Học tăng cường: thuật ngữ tiếng Việt, ký hiệu $V^\pi$, $V^*$, $T(s,a,s')$ và phương trình Bellman cho $V^\pi$.
