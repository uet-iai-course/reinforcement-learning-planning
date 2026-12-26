# Bài 04 — Giải MDP bằng quy hoạch động

Ở Bài 03, giá trị của một chính sách là nghiệm của một hệ phương trình tuyến tính, và một chính sách được chứng nhận tối ưu khi giá trị của nó thỏa phương trình Bellman tối ưu. Câu hỏi trung tâm: khi biết hàm động lực, phép lặp nào tính được giá trị của một chính sách và tìm được chính sách tối ưu? Câu trả lời dùng bốn đối tượng của quy hoạch động (dynamic programming):

- toán tử Bellman đánh giá và tính co của nó;
- đánh giá chính sách lặp, với cập nhật đồng bộ và cập nhật tại chỗ;
- định lý cải thiện chính sách và thuật toán lặp chính sách;
- toán tử Bellman tối ưu, thuật toán lặp giá trị và lịch cập nhật bất đồng bộ.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Viết phương trình Bellman kỳ vọng dưới dạng điểm bất động của toán tử Bellman đánh giá và chứng minh toán tử đó co theo chuẩn cực đại.
2. Chạy đánh giá chính sách lặp, đồng bộ và tại chỗ, trên một MDP nhỏ và chọn ngưỡng dừng theo sai số cho phép.
3. Chứng minh định lý cải thiện chính sách và lập chính sách tham lam có quy tắc phá hòa.
4. Chạy lặp chính sách tới chính sách ổn định và chứng minh chính sách đó tối ưu.
5. Chạy lặp giá trị, trích chính sách tham lam và chặn sai số theo phần dư.
6. So sánh lặp chính sách, lặp giá trị và lịch bất đồng bộ theo chi phí và điều kiện hội tụ.

## Kiến thức tiên quyết

Số hiệu `02.k`, `03.k` chỉ ghi chú Bài 02, Bài 03; `04.k` chỉ ghi chú này. Số phương trình như (2.3) của Bài 03 được ghi kèm tên bài.

- **MDP hữu hạn và chính sách trên trạng thái** (Định nghĩa 02.8, Nhận xét 02.12). MDP hữu hạn là bộ $(\mathcal S,\mathcal A,p)$ với tập trạng thái không kết thúc $\mathcal S$, tập hành động hợp lệ $\mathcal A(s)$ và hàm động lực $p(s',r\mid s,a)=\Pr(S_{t+1}=s',R_{t+1}=r\mid S_t=s,A_t=a)$. Chính sách trên trạng thái $\pi$ gán cho mỗi $s$ một phân phối $\pi(\cdot\mid s)$ trên $\mathcal A(s)$, không phụ thuộc thời điểm; chính sách tất định viết $\pi(s)$.
- **Giá trị và phương trình Bellman kỳ vọng** (Định nghĩa 02.14, Mệnh đề 03.3, 03.4, Định lý 03.5). $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, bằng $0$ ở trạng thái kết thúc. Giá trị hành động là $q_\pi(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma v_\pi(s')\bigr]$, phương trình (2.1) của Bài 03, và $v_\pi(s)=\sum_a\pi(a\mid s)\,q_\pi(s,a)$; ghép hai đẳng thức được phương trình Bellman kỳ vọng (2.3) của Bài 03.
- **Dạng ma trận và nghiệm duy nhất** (Định nghĩa 03.8, Mệnh đề 03.9, Định lý 03.10). Với ma trận chuyển $P_\pi$ và vector phần thưởng $r_\pi$ của $\pi$, $v_\pi=r_\pi+\gamma P_\pi v_\pi$. Khi $0\le\gamma<1$, ma trận $I-\gamma P_\pi$ khả nghịch và $(I-\gamma P_\pi)^{-1}=\sum_{k\ge0}\gamma^kP_\pi^k$, một ma trận có mọi phần tử không âm. Mọi phần tử của $P_\pi$ không âm và mọi tổng hàng không vượt quá $1$, nên $\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty$ với mọi $x\in\mathbb R^n$.
- **Giải hệ và chi phí** (Thuật toán 03.11, Nhận xét 03.12). Thuật toán ĐÁNH-GIÁ-GIẢI-HỆ lập $P_\pi$, $r_\pi$ rồi giải hệ bằng khử Gauss, khoảng $\tfrac23n^3$ phép tính cho mỗi chính sách.
- **Giá trị tối ưu, chính sách tham lam, chứng nhận tối ưu** (Định nghĩa 03.14, 03.16, Định lý 03.17). $v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$, với $\Pi$ là tập mọi chính sách trên trạng thái. Chính sách $\pi$ tham lam theo $v$ khi nó chỉ chọn hành động đạt $\max_a\sum_{s',r}p(s',r\mid s,a)[r+\gamma v(s')]$; khi có nhiều hành động đạt cực đại, một chính sách tham lam tất định chọn theo một quy tắc phá hòa cố định. Nếu $v$ thỏa phương trình Bellman tối ưu (6.1) của Bài 03, thì $v=v_*$ và mọi chính sách tham lam theo $v$ tối ưu.

**Câu hỏi ôn nhanh.**

1. Trên xe đua với $\gamma=\tfrac12$, chính sách luôn nhanh có $v=(-\tfrac23;-10)$. Lái chậm ở Mát cho phần thưởng $1$ và giữ xe ở Mát. Tính $q_{\pi_{\mathrm{nh}}}(\mathrm M,\mathrm{ch})$.
2. Cho $x=(3;-5)$ và $P=\begin{pmatrix}1/2&1/2\\0&0\end{pmatrix}$. Tính $\lVert x\rVert_\infty$ và $\lVert Px\rVert_\infty$.
3. Bảng $v=(\tfrac72;\tfrac52)$ của $\pi_1$ có thỏa phương trình Bellman tối ưu ở Nóng không? Từ Nóng, lái chậm cho phần thưởng $1$ và sang Mát hay ở lại Nóng với xác suất $\tfrac12$; lái nhanh cho $-10$ và kết thúc.

::: solution Lời giải câu hỏi ôn nhanh
1. Theo (2.1) của Bài 03, $q_{\pi_{\mathrm{nh}}}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot\bigl(-\tfrac23\bigr)=\tfrac23$.
2. $\lVert x\rVert_\infty=\max\{3;5\}=5$. $Px=(\tfrac12\cdot3+\tfrac12\cdot(-5);\,0)=(-1;0)$, nên $\lVert Px\rVert_\infty=1\le5$.
3. Có. Lái chậm cho $1+\tfrac12\bigl(\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52\bigr)=1+\tfrac12\cdot3=\tfrac52$, lái nhanh cho $-10$; cực đại là $\tfrac52=v(\mathrm N)$.
:::

## Bảng ký hiệu

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $\mathcal S$, $n$ | tập trạng thái không kết thúc; số phần tử của nó | tập hữu hạn; số nguyên dương |
| $\mathcal A(s)$, $m$ | tập hành động hợp lệ ở $s$; $m=\max_s\lvert\mathcal A(s)\rvert$ | tập hữu hạn; số nguyên dương |
| $p(s',r\mid s,a)$; $p(s'\mid s,a)$, $r(s,a)$ | hàm động lực; xác suất chuyển, phần thưởng kỳ vọng một bước | xác suất; $[0,1]$, $\mathbb R$ |
| $\gamma$, $R_{\max}$ | hệ số chiết khấu; chặn của $\lvert R_{t+1}\rvert$ | $[0,1)$; $\mathbb R_{\ge0}$ |
| $\pi(a\mid s)$, $\pi(s)$; $\Pi$ | chính sách trên trạng thái; hành động của chính sách tất định; tập các chính sách trên trạng thái | phân phối trên $\mathcal A(s)$; tập |
| $v_\pi$, $q_\pi$; $v_*$, $q_*$ | giá trị của $\pi$; giá trị tối ưu | $\mathbb R^n$; hàm trên các cặp $(s,a)$ |
| $P_\pi$, $r_\pi$ | ma trận chuyển, vector phần thưởng của $\pi$ | $\mathbb R^{n\times n}$, $\mathbb R^n$ |
| $V$, $U$; $V_k$ | bảng giá trị bất kỳ; bảng sau $k$ lượt quét | $\mathbb R^n$ |
| $\nu$ | trên xe đua: $\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N)$, kỳ vọng của $V$ ở trạng thái kế dưới các nhánh chia đôi | $\mathbb R$ |
| $\kappa$, $\kappa_k$ | hằng dịch bảng, như trong $V=v_*-\kappa_k(1;1)$ | $\mathbb R$ |
| $\lVert x\rVert_\infty$ | chuẩn cực đại $\max_s\lvert x(s)\rvert$ | số thực không âm |
| $T_\pi$, $T_*$ | toán tử Bellman đánh giá, toán tử Bellman tối ưu | ánh xạ $\mathbb R^n\to\mathbb R^n$ |
| $Q_V(s,a)$ | giá trị nhìn trước một bước tính từ bảng $V$ | $\mathbb R$ |
| $\Delta_\pi(V)$, $\Delta_*(V)$ | phần dư Bellman của $V$ đối với $T_\pi$, $T_*$ | số thực không âm |
| $\eta$, $\varepsilon$ | ngưỡng dừng trên phần dư; sai số cho phép | số dương |
| $K$, $I_{\max}$ | ngân sách lượt quét; ngân sách vòng của lặp chính sách | số nguyên dương |
| $\pi^{(0)},\pi^{(1)},\dots$ | dãy chính sách qua các vòng của lặp chính sách | chính sách tất định |
| $\ell$ | số lượt đánh giá mỗi vòng của lặp chính sách cải biên | số nguyên dương |
| $\sigma_0,\sigma_1,\dots$; $L$ | lịch cập nhật: trạng thái được cập nhật ở mỗi bước; số bước của lịch | dãy phần tử của $\mathcal S$; số nguyên dương |

Một bảng $V\in\mathbb R^n$ được mở rộng bằng $V=0$ ở trạng thái kết thúc và viết thành vector cột theo thứ tự cố định của $\mathcal S$, ở xe đua là $(\mathrm M;\mathrm N)$; bất đẳng thức giữa hai bảng hiểu theo từng trạng thái. Giáo trình *Học máy thống kê* ghi $V^\pi$, $V^*$ cho $v_\pi$, $v_*$; Sutton và Barto (2018) ghi $\theta$ cho ngưỡng dừng; phần chữ của notebook thực hành ghi $\phi$ cho góc cột, ở đây là $\theta$ như Bài 03.

<!-- note-topic-id: lec-04-topic-01 -->
## 1. Hai bài toán khi biết mô hình

Định lý 03.10 cho giá trị của chính sách $\pi$ dưới dạng nghiệm của hệ $(I-\gamma P_\pi)v=r_\pi$, và Thuật toán 03.11 giải hệ đó bằng khử Gauss. Định lý 03.17 chứng nhận một bảng $v$ là $v_*$ khi $v$ thỏa phương trình Bellman tối ưu (6.1) của Bài 03. Nhận xét 03.19 nêu bốn giới hạn của phép giải trực tiếp:

- phép lấy cực đại làm (6.1) không còn tuyến tính;
- có $\prod_s\lvert\mathcal A(s)\rvert$ chính sách tất định để giải và so sánh;
- mỗi lần đánh giá tốn khoảng $\tfrac23n^3$ phép tính;
- số trạng thái có thể quá lớn để lưu một vector giá trị.

Định lý 03.17 kiểm được một nghiệm đề xuất của (6.1) nhưng không cho cách tìm nghiệm đó, và Bài 03 chỉ dẫn, không chứng minh, rằng (6.1) có nghiệm.

Nhắc lại Bài 01: lập kế hoạch là dùng hàm động lực để tìm cách hành động tốt nhất mà không tương tác với môi trường. Chúng ta giải hai bài toán lập kế hoạch bằng quy hoạch động: tính $v_\pi$ của một chính sách cho trước mà không giải hệ, và tìm một chính sách tối ưu mà không liệt kê các chính sách. Cả hai dùng cùng một phép tính: lấy vế phải của một phương trình Bellman, thế vào đó một bảng giá trị đang có, và nhận một bảng mới.

![Năm khối nối bằng mũi tên từ trái sang phải. Khối 1: hai bài toán khi biết mô hình. Khối 2: đánh giá chính sách lặp. Khối 3: cập nhật tại chỗ và thứ tự quét. Khối 4: lặp chính sách. Khối 5: lặp giá trị và quy hoạch động bất đồng bộ. Khối 2 và 3 thuộc bài toán đánh giá, khối 4 và 5 thuộc bài toán tìm chính sách tối ưu.](img/lec-04/anchor-chain.svg)

Mỗi mũi tên của hình nối một thuật toán với một giới hạn của thuật toán đứng trước nó.

### 1.1 Xe đua và giới hạn của giải hệ

::: example Ví dụ 04.1 (Xe đua và năm chính sách; Klein và Abbeel, CS188)
Nhắc lại: Ví dụ 03.1, 03.7, 03.8 và 03.10.

**Môi trường.** Trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$); $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ là trạng thái kết thúc. Ở $\mathrm M$ và $\mathrm N$, người lái chọn chậm ($\mathrm{ch}$) hoặc nhanh ($\mathrm{nh}$); $\gamma=\tfrac12$. Hàm động lực:

| $s$ | $a$ | $s'$ | $r$ | $p(s',r\mid s,a)$ |
|---|---|---|---:|---:|
| $\mathrm M$ | chậm | $\mathrm M$ | $1$ | $1$ |
| $\mathrm M$ | nhanh | $\mathrm M$ | $2$ | $\tfrac12$ |
| $\mathrm M$ | nhanh | $\mathrm N$ | $2$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm M$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm N$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | nhanh | $\mathrm Q$ | $-10$ | $1$ |

**Năm chính sách và giá trị đã biết.**

| Chính sách | Ở $\mathrm M$ | Ở $\mathrm N$ | $v_\pi(\mathrm M)$ | $v_\pi(\mathrm N)$ |
|---|---|---|---:|---:|
| $\pi_1$ | nhanh | chậm | $\tfrac72$ | $\tfrac52$ |
| $\pi_{\mathrm{ch}}$ (luôn chậm) | chậm | chậm | $2$ | $2$ |
| $\pi_{\mathrm{nh}}$ (luôn nhanh) | nhanh | nhanh | $-\tfrac23$ | $-10$ |
| $\pi_2$ | chậm | nhanh | $2$ | $-10$ |
| $\pi_{\mathrm{deu}}$ (chọn đều) | mỗi hành động $\tfrac12$ | mỗi hành động $\tfrac12$ | $\tfrac{24}{17}$ | $-\tfrac{84}{17}$ |

Năm cặp giá trị là năm nghiệm của hệ $(I-\tfrac12P_\pi)v=r_\pi$. Theo Ví dụ 03.10, $v_{\pi_1}$ thỏa phương trình Bellman tối ưu, nên $\pi_1$ tối ưu và $v_*=(\tfrac72;\tfrac52)$.
:::

![Đồ thị chuyển của xe đua. Ba nút Mát, Nóng, Quá nhiệt. Từ Mát: cạnh chậm quay về Mát, xác suất 1, phần thưởng 1; cạnh nhanh về Mát hoặc sang Nóng, mỗi khả năng xác suất một nửa, phần thưởng 2. Từ Nóng: cạnh chậm về Mát hoặc ở lại Nóng, mỗi khả năng xác suất một nửa, phần thưởng 1; cạnh nhanh sang Quá nhiệt, xác suất 1, phần thưởng âm 10. Cạnh chậm từ Nóng về Mát được tô màu.](img/lec-04/racing-mdp-deck.svg)

Mỗi cạnh của đồ thị là một dòng của bảng hàm động lực. Một chính sách tất định giữ lại đúng một loại cạnh ở mỗi nút Mát và Nóng; xe đua có $2\cdot2=4$ chính sách tất định.

Nhắc lại Nhận xét 02.17: dự đoán là tính giá trị của một chính sách cho trước, điều khiển là tìm một chính sách có giá trị lớn nhất ở mọi trạng thái. Trên xe đua, hai bài toán của chương là:

- đánh giá chính sách (policy evaluation), tức bài toán dự đoán: cho $\pi_1$, tính $v_{\pi_1}=(\tfrac72;\tfrac52)$;
- điều khiển: tìm một chính sách $\pi_*$ có $v_{\pi_*}=v_*$.

Bài 03 giải bài toán thứ nhất bằng một hệ $2\times2$ và bài toán thứ hai bằng cách giải bốn hệ cho bốn chính sách tất định rồi chứng nhận chính sách tốt nhất (Ví dụ 03.8, 03.10). Cách đó không mở rộng được. Bài thực hành của chương rời rạc hóa (discretization) trạng thái liên tục của CartPole thành $324$ ô, mỗi ô có hai hành động. Một hệ $324$ ẩn tốn khoảng $\tfrac23\cdot324^3\approx2{,}3\cdot10^7$ phép tính, và liệt kê $2^{324}$ chính sách tất định của mô hình đó cần giải $2^{324}$ hệ như vậy.

<!-- note-topic-id: lec-04-topic-02 -->
### 1.2 Ứng dụng

Ba công trình dưới đây dùng một MDP hữu hạn có mô hình lập từ dữ liệu, mỗi công trình cho một mục đích khác.

- **Bảo trì mặt đường của bang Arizona** (Golabi, Kulkarni và Way, 1982). Trạng thái là tình trạng xuống cấp của một đoạn đường, hành động là một phương án bảo trì, và xác suất chuyển giữa các tình trạng được ước lượng thành một mô hình Markov cho mạng đường khoảng 7 400 dặm. Chính sách bảo trì được lập bằng quy hoạch tuyến tính (linear programming).
- **Thay động cơ xe buýt** (Rust, 1987). Ở mỗi thời điểm quyết định, người quản lý đội xe buýt chọn thay động cơ hoặc tiếp tục chạy; trạng thái là số dặm động cơ đã chạy. Mô hình dùng để ước lượng các tham số chi phí từ những quyết định thay động cơ đã ghi lại, bằng thuật toán điểm bất động lồng (nested fixed point).
- **Điều phối tài xế xe tải ở Schneider National** (Simão và cộng sự, 2009). Mô hình có hơn 6 000 tài xế; số trạng thái quá lớn để lưu một bảng giá trị, nên hàm giá trị được xấp xỉ bằng quy hoạch động xấp xỉ (approximate dynamic programming).

![Bảng ba cột ứng dụng, bốn hàng trạng thái, hành động, quy mô, cách giải. Mặt đường Arizona: độ xuống cấp; cách bảo trì; 7 400 dặm; quy hoạch tuyến tính. Động cơ xe buýt: số dặm đã chạy; thay hay giữ; từng động cơ; điểm bất động Bellman. Tài xế Schneider: vị trí tài xế; gán tải hàng; hơn 6 000 tài xế; xấp xỉ hàm giá trị, ô được tô màu.](img/lec-04/applications-dp-deck.svg)

Hai hàng đầu của ba cột là trạng thái và hành động của một MDP; hai hàng cuối khác nhau. Ở cột Schneider, ô "cách giải" được tô màu vì số trạng thái vượt khả năng lưu một bảng, nên các thuật toán của chương không chạy được nguyên dạng.

**Câu hỏi tự kiểm tra.**

1. Một MDP có $n=10$ trạng thái, mỗi trạng thái $3$ hành động. Có bao nhiêu chính sách tất định? Liệt kê và giải hệ cho từng chính sách tốn khoảng bao nhiêu phép tính?
2. Trong bài toán thay động cơ xe buýt, vì sao số dặm đã chạy phải nằm trong trạng thái?

::: solution Lời giải câu hỏi tự kiểm tra
1. $3^{10}=59\,049$ chính sách. Mỗi hệ tốn khoảng $\tfrac23\cdot10^3\approx667$ phép tính, tổng cộng khoảng $59\,049\cdot667\approx3{,}9\cdot10^7$ phép tính, gấp khoảng $59\,000$ lần một lần đánh giá.
2. Khả năng hỏng và chi phí bảo dưỡng của động cơ phụ thuộc số dặm đã chạy. Nếu bỏ số dặm khỏi trạng thái, xác suất chuyển không còn là hàm của trạng thái và hành động hiện tại, trái với tính Markov của Định nghĩa 02.4.
:::

Số hệ phải giải khi liệt kê tăng theo hàm mũ của $n$. Bài toán đánh giá cần một cách tính $v_\pi$ chỉ bằng phép thế một bảng vào vế phải của phương trình Bellman.

<!-- note-topic-id: lec-04-topic-03 -->
## 2. Đánh giá chính sách lặp

Trên xe đua, phương trình Bellman kỳ vọng của $\pi_1$ tại Mát là $v(\mathrm M)=2+\tfrac12\bigl(\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)\bigr)$. Bài 03 coi đẳng thức này là một phương trình để giải; ở đây vế phải được dùng như một phép gán, nhận một bảng $V$ đang có và cho một số mới ở Mát. Khi lặp phép gán đó ở mọi trạng thái, chúng ta cần biết:

- dãy bảng có tiến tới $v_{\pi_1}=(\tfrac72;\tfrac52)$ không;
- dãy tiến nhanh đến mức nào;
- dừng lúc nào thì sai số dưới một mức cho trước.

### 2.1 Toán tử đánh giá và tính co

Vế phải của phương trình Bellman kỳ vọng nhận một bảng giá trị và trả một bảng giá trị.

::: definition Định nghĩa 04.1 (Toán tử Bellman đánh giá, lượt quét đồng bộ)
**Giả thiết.** MDP hữu hạn với $\mathcal S=\{s_1,\dots,s_n\}$; chính sách $\pi$ trên trạng thái; $0\le\gamma<1$. Mỗi bảng $V\in\mathbb R^n$ được mở rộng bằng $V(s')=0$ khi $s'$ kết thúc.

**Định nghĩa.** **Toán tử Bellman đánh giá** (Bellman expectation operator) của $\pi$ là ánh xạ $T_\pi:\mathbb R^n\to\mathbb R^n$,
$$
(T_\pi V)(s)=\sum_{a\in\mathcal A(s)}\underbrace{\pi(a\mid s)}_{\text{(1)}}\sum_{s',r}p(s',r\mid s,a)\bigl[\underbrace{r}_{\text{(2)}}+\underbrace{\gamma V(s')}_{\text{(3)}}\bigr],\qquad s\in\mathcal S .
\tag{2.1}
$$
Từ bảng khởi tạo $V_0$, **lượt quét** (sweep) **đồng bộ** (synchronous update) thứ $k+1$ tạo bảng $V_{k+1}=T_\pi V_k$: mọi thành phần của $V_{k+1}$ được tính từ cùng bảng $V_k$, giữ cố định trong cả lượt.
:::

Trong (2.1):

- (1) là xác suất chính sách chọn $a$;
- (2) là phần thưởng của bước đầu;
- (3) là giá trị của trạng thái kế đọc từ bảng $V$, chiết khấu một lần.

Tổng trong cùng là kỳ vọng theo phản hồi $(s',r)\sim p(\cdot,\cdot\mid s,a)$. Theo Mệnh đề 03.9, (2.1) viết gọn thành $T_\pi V=r_\pi+\gamma P_\pi V$.

Định lý 03.5 nói rằng vế phải của (2.3) Bài 03 tại $V=v_\pi$ bằng $v_\pi$, tức
$$
v_\pi=T_\pi v_\pi .
\tag{2.2}
$$
Nghiệm của (2.2) là một **điểm bất động** (fixed point) của $T_\pi$: một bảng không đổi khi áp dụng toán tử. Một bảng khác $v_\pi$ thì đổi sau một lượt quét.

::: example Ví dụ 04.2 (Một lượt quét của $\pi_1$ từ bảng $0$)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$; $\pi_1$ lái nhanh ở Mát, chậm ở Nóng. Từ Mát, nhanh cho phần thưởng $2$ và sang Mát hay Nóng, mỗi khả năng xác suất $\tfrac12$; từ Nóng, chậm cho $1$ và sang Mát hay Nóng, mỗi khả năng $\tfrac12$. Bảng đầu $V_0=(0;0)$; $v_{\pi_1}=(\tfrac72;\tfrac52)$.

**Lượt quét thứ nhất.** Theo (2.1), chỉ còn hành động của $\pi_1$:
$$
\begin{aligned}
V_1(\mathrm M)&=2+\tfrac12\bigl(\tfrac12\cdot0+\tfrac12\cdot0\bigr)=2,\\
V_1(\mathrm N)&=1+\tfrac12\bigl(\tfrac12\cdot0+\tfrac12\cdot0\bigr)=1.
\end{aligned}
$$

**Lượt quét thứ hai.** Dưới hành động của $\pi_1$ ở cả hai trạng thái, kỳ vọng của $V_1$ ở trạng thái kế là $\nu=\tfrac12\cdot2+\tfrac12\cdot1=\tfrac32$:
$$
\begin{aligned}
V_2(\mathrm M)&=2+\tfrac12\cdot\tfrac32=\tfrac{11}4,\\
V_2(\mathrm N)&=1+\tfrac12\cdot\tfrac32=\tfrac74.
\end{aligned}
$$

**Sai số.** $\lVert V_0-v_{\pi_1}\rVert_\infty=\tfrac72$, $\lVert V_1-v_{\pi_1}\rVert_\infty=\max\{\tfrac32;\tfrac32\}=\tfrac32$, $\lVert V_2-v_{\pi_1}\rVert_\infty=\max\{\tfrac34;\tfrac34\}=\tfrac34$.

**Diễn giải.** $V_1\ne V_0$ và $V_2\ne V_1$, nên hai bảng đầu không là điểm bất động.
:::

![Hai cây một bước của pi 1 với bảng đầu bằng 0. Từ Mát, cạnh nhanh tới hai lá Mát và Nóng, mỗi cạnh xác suất một nửa và phần thưởng 2; kết quả V1 của Mát bằng 2. Từ Nóng, cạnh chậm tới hai lá, mỗi cạnh xác suất một nửa và phần thưởng 1; kết quả V1 của Nóng bằng 1.](img/lec-04/one-step-backup-deck.svg)

Mỗi cây của hình là một dòng của lượt quét thứ nhất: cạnh gốc mang thành phần (2) của (2.1), các lá mang giá trị $V_0(s')$ của thành phần (3). Toán tử phụ thuộc chính sách. Với cùng $V_0=0$, luôn chậm cho $T_{\pi_{\mathrm{ch}}}V_0=(1;1)$, vì lái chậm ở Mát cho phần thưởng $1$ thay cho $2$.

Để chứng minh dãy bảng tiến tới $v_\pi$ với mọi MDP hữu hạn, chúng ta đo khoảng cách giữa hai bảng và xem một lần áp dụng $T_\pi$ làm khoảng cách đó thay đổi thế nào. Một bảng giá trị chỉ tốt khi nó tốt ở mọi trạng thái, nên khoảng cách lấy độ chênh lớn nhất trên các trạng thái.

::: definition Định nghĩa 04.2 (Khoảng cách theo chuẩn cực đại, ánh xạ co)
**Định nghĩa.** Khoảng cách giữa hai bảng $U,V\in\mathbb R^n$ là $\lVert U-V\rVert_\infty=\max_{s\in\mathcal S}\lvert U(s)-V(s)\rvert$, với chuẩn cực đại của Bài 03. Ánh xạ $F:\mathbb R^n\to\mathbb R^n$ là **ánh xạ co** (contraction mapping) với **hệ số co** (modulus) $\beta\in[0,1)$ nếu
$$
\lVert FU-FV\rVert_\infty\le\beta\,\lVert U-V\rVert_\infty
$$
với mọi $U,V\in\mathbb R^n$.
:::

$\lVert V-v_\pi\rVert_\infty\le0{,}1$ nghĩa là $V$ lệch giá trị thật không quá $0{,}1$ ở mọi trạng thái.

::: example Ví dụ 04.3 (Hai bảng dưới $T_{\pi_1}$)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$. Dưới $\pi_1$, cả hai trạng thái dùng $\nu=\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N)$, kỳ vọng của $V$ ở trạng thái kế, nên $(T_{\pi_1}V)(\mathrm M)=2+\tfrac12\nu$ và $(T_{\pi_1}V)(\mathrm N)=1+\tfrac12\nu$. Hai bảng $U=(4;0)$, $V=(0;0)$.

**Trước khi áp dụng.** $\lVert U-V\rVert_\infty=\max\{4;0\}=4$.

**Sau khi áp dụng.** Với bảng $U$, $\nu=\tfrac12\cdot4+\tfrac12\cdot0=2$:
$$
\begin{aligned}
T_{\pi_1}U&=\bigl(2+\tfrac12\cdot2;\ 1+\tfrac12\cdot2\bigr)=(3;2),\\
T_{\pi_1}V&=(2;1).
\end{aligned}
$$
Do đó $\lVert T_{\pi_1}U-T_{\pi_1}V\rVert_\infty=\max\{1;1\}=1\le\tfrac12\cdot4=2$.

**Dấu bằng.** Với $U=(2;2)$, tức $V$ cộng hằng số $2$ ở mọi trạng thái, $T_{\pi_1}U=(3;2)$ và khoảng cách sau là $1=\tfrac12\cdot2$.

**Diễn giải.** Phần thưởng triệt tiêu khi lấy hiệu; chỉ còn $\gamma$ nhân kỳ vọng của chênh lệch cũ ở trạng thái kế. Kỳ vọng đó nhỏ hơn chênh lệch lớn nhất khi chênh lệch dồn vào một trạng thái, và bằng nó khi chênh lệch là hằng số.
:::

![Hai nhóm cột. Chênh lệch giữa U và V: 4 ở Mát, 0 ở Nóng. Chênh lệch sau khi áp dụng T của pi 1: 1 ở Mát, 1 ở Nóng, cả hai nằm dưới vạch đứt ở mức gamma nhân khoảng cách cũ, bằng 2.](img/lec-04/contraction-pair-deck.svg)

Hai cột của nhóm sau đều thấp hơn vạch ở mức $\gamma\lVert U-V\rVert_\infty=2$, đúng bất đẳng thức của Định nghĩa 04.2 với $\beta=\tfrac12$. Bất đẳng thức này đúng cho mọi MDP hữu hạn và mọi chính sách:

::: proposition Mệnh đề 04.3 (Tính đơn điệu và tính co của $T_\pi$)
**Giả thiết.** MDP hữu hạn; chính sách $\pi$ trên trạng thái; $U,V\in\mathbb R^n$.

**Kết luận.** (a) **Tính đơn điệu** (monotonicity): với $\gamma\ge0$, nếu $U\le V$ thì $T_\pi U\le T_\pi V$.

(b) **Tính co**: với $0\le\gamma<1$, $\lVert T_\pi U-T_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$, tức $T_\pi$ là ánh xạ co với hệ số $\gamma$.
:::

::: proof Chứng minh Mệnh đề 04.3
**Lộ trình.** Viết hiệu $T_\pi U-T_\pi V$ thành ma trận $\gamma P_\pi$ nhân hiệu $U-V$, rồi dùng hai tính chất của $P_\pi$ đã có ở Bài 03. Theo dạng $T_\pi V=r_\pi+\gamma P_\pi V$, vector $r_\pi$ triệt tiêu khi lấy hiệu:
$$
T_\pi U-T_\pi V=\gamma P_\pi(U-V).
$$
**Đơn điệu.** Mọi phần tử của $P_\pi$ không âm (Định nghĩa 03.8). Nếu $U-V\le0$ thì mọi thành phần của $P_\pi(U-V)$ không dương; nhân với $\gamma\ge0$ cho $T_\pi U-T_\pi V\le0$, tức là (a).

**Co.** Mọi tổng hàng của $P_\pi$ không vượt quá $1$, nên $\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty$ (chứng minh Định lý 03.10). Với $x=U-V$,
$$
\lVert T_\pi U-T_\pi V\rVert_\infty=\gamma\lVert P_\pi(U-V)\rVert_\infty\le\gamma\lVert U-V\rVert_\infty ,
$$
và $\gamma<1$ cho (b). $\square$
:::

Hệ số $\gamma$ xuất hiện vì một lần áp dụng toán tử đẩy chênh lệch giữa hai bảng lùi một bước và chiết khấu nó một lần.

Giả thiết $\gamma<1$ không bỏ được. Với $\gamma=1$ và luôn chậm, (2.1) cho $(T_{\pi_{\mathrm{ch}}}V)(\mathrm M)=1+V(\mathrm M)$, nên không bảng nào thỏa $T_{\pi_{\mathrm{ch}}}V=V$: toán tử không có điểm bất động. Với bảng hằng $V=\kappa(1;1)$, $T_{\pi_{\mathrm{ch}}}V=V+(1;1)$, và dãy lặp tăng mãi; đây là hệ suy biến của Ví dụ 03.5.

Kết quả sau là **định lý điểm bất động Banach** (Banach fixed-point theorem) trên $\mathbb R^n$.

::: theorem Định lý 04.4 (Điểm bất động của ánh xạ co trên $\mathbb R^n$)
**Giả thiết.** $F:\mathbb R^n\to\mathbb R^n$ là ánh xạ co với hệ số $\beta\in[0,1)$ theo chuẩn cực đại.

**Kết luận.** (a) $F$ có đúng một điểm bất động $\bar V$.

(b) Với mọi $V_0\in\mathbb R^n$, dãy $V_{k+1}=FV_k$ thỏa $\lVert V_k-\bar V\rVert_\infty\le\beta^k\lVert V_0-\bar V\rVert_\infty$, nên hội tụ về $\bar V$.
:::

::: proof Ý tưởng chứng minh Định lý 04.4
Tính co cho $\lVert V_{j+1}-V_j\rVert_\infty\le\beta^j\lVert V_1-V_0\rVert_\infty$, nên tổng các bước nhảy từ $V_k$ trở đi không vượt quá $\beta^k\lVert V_1-V_0\rVert_\infty/(1-\beta)$. Do đó mỗi dãy số $V_k(s)$ là dãy Cauchy và có giới hạn $\bar V(s)$; giới hạn đó là điểm bất động vì $F$ co nên liên tục. Hai điểm bất động $X$, $Y$ thỏa $\lVert X-Y\rVert_\infty\le\beta\lVert X-Y\rVert_\infty$, nên trùng nhau. $\square$
:::

::: corollary Hệ quả 04.5 (Đánh giá chính sách lặp hội tụ)
**Giả thiết.** MDP hữu hạn; chính sách $\pi$ trên trạng thái; $0\le\gamma<1$; $V_0\in\mathbb R^n$ bất kỳ và $V_{k+1}=T_\pi V_k$.

**Kết luận.** $v_\pi$ là nghiệm duy nhất của $V=T_\pi V$, và với mọi $k\ge0$,
$$
\lVert V_k-v_\pi\rVert_\infty\le\gamma^k\lVert V_0-v_\pi\rVert_\infty .
\tag{2.3}
$$
:::

::: proof Chứng minh Hệ quả 04.5
Theo Mệnh đề 04.3(b), $T_\pi$ là ánh xạ co với hệ số $\gamma$. Định lý 04.4 với $F=T_\pi$, $\beta=\gamma$ cho đúng một điểm bất động và (2.3); theo (2.2), điểm bất động đó là $v_\pi$. $\square$
:::

![Cột sai số thật khi đánh giá pi 1 từ bảng 0, k từ 0 đến 4: 7/2, 3/2, 3/4, 3/8, 3/16; đường đứt là chặn gamma mũ k nhân 7/2, nằm trên mọi cột.](img/lec-04/error-halving-deck.svg)

Mỗi cột của hình là một sai số thật của Ví dụ 04.2 và các lượt tiếp theo, mỗi điểm của đường là vế phải của (2.3) với $\lVert V_0-v_{\pi_1}\rVert_\infty=\tfrac72$. Mọi cột nằm dưới đường.

<!-- note-topic-id: lec-04-topic-04 -->
### 2.2 Phần dư và ngưỡng dừng

Chặn (2.3) chứa $v_\pi$, chính đại lượng cần tính, nên không dùng được để quyết định khi nào dừng. Đại lượng tính được từ bảng đang có là mức thay đổi của bảng sau một lần áp dụng toán tử: ở Ví dụ 04.2, bảng thay đổi $2$ ở lượt thứ nhất và $\tfrac34$ ở lượt thứ hai.

::: definition Định nghĩa 04.6 (Phần dư Bellman)
**Giả thiết.** Như Định nghĩa 04.1.

**Định nghĩa.** **Phần dư Bellman** (Bellman residual) của bảng $V\in\mathbb R^n$ đối với $T_\pi$ là
$$
\Delta_\pi(V)=\lVert T_\pi V-V\rVert_\infty .
$$
:::

Phần dư bằng $0$ khi và chỉ khi $V=v_\pi$ (Hệ quả 04.5). Với lượt quét đồng bộ, $\Delta_\pi(V_k)=\lVert V_{k+1}-V_k\rVert_\infty$, mức thay đổi của lượt kế tiếp.

::: corollary Hệ quả 04.7 (Chặn sai số theo phần dư)
**Giả thiết.** Như Hệ quả 04.5; $V\in\mathbb R^n$ bất kỳ; sai số cho phép $\varepsilon>0$.

**Kết luận.** (a) $\lVert V-v_\pi\rVert_\infty\le\dfrac{\Delta_\pi(V)}{1-\gamma}$.

(b) $\lVert T_\pi V-v_\pi\rVert_\infty\le\dfrac{\gamma\,\Delta_\pi(V)}{1-\gamma}$.

(c) Với **ngưỡng dừng** (threshold) $\eta=(1-\gamma)\varepsilon$, nếu $\Delta_\pi(V)\le\eta$ thì $\lVert V-v_\pi\rVert_\infty\le\varepsilon$.
:::

::: proof Chứng minh Hệ quả 04.7
Theo bất đẳng thức tam giác, $v_\pi=T_\pi v_\pi$ và Mệnh đề 04.3(b),
$$
\lVert V-v_\pi\rVert_\infty\le\lVert V-T_\pi V\rVert_\infty+\lVert T_\pi V-T_\pi v_\pi\rVert_\infty\le\Delta_\pi(V)+\gamma\lVert V-v_\pi\rVert_\infty .
$$
Chuyển $\gamma\lVert V-v_\pi\rVert_\infty$ sang vế trái rồi chia cho $1-\gamma>0$ cho (a). Phần (b) là $\lVert T_\pi V-T_\pi v_\pi\rVert_\infty\le\gamma\lVert V-v_\pi\rVert_\infty$ kết hợp với (a). Phần (c) thế $\Delta_\pi(V)\le(1-\gamma)\varepsilon$ vào (a). $\square$
:::

Trên xe đua với $\pi_1$, $\Delta_{\pi_1}(V_0)=\lVert(2;1)-(0;0)\rVert_\infty=2$, nên (a) cho $\lVert V_0-v_{\pi_1}\rVert_\infty\le\tfrac2{1/2}=4$, và sai số thật là $\tfrac72\le4$. Ở $V_1$, $\Delta_{\pi_1}(V_1)=\tfrac34$ cho chặn $\tfrac32$, đúng bằng sai số thật. Với mọi $\gamma$, khi $V-v_\pi$ là hằng và $\pi$ không bao giờ kết thúc, (a) đạt dấu bằng, nên thừa số $\tfrac1{1-\gamma}$ không giảm được.

**Câu hỏi.** Một lượt quét làm bảng thay đổi không quá $0{,}03$, với $\gamma=0{,}9$. Sai số của bảng có nhỏ hơn $0{,}03$ không?

Hệ quả 04.7(a) chỉ bảo đảm sai số không vượt quá $0{,}03/(1-0{,}9)=0{,}3$, gấp mười lần phần dư. Trên xe đua với $\pi_1$, $\gamma=0{,}9$ và $V_0=0$, phần dư lần đầu không vượt quá $10^{-3}$ ở $k=70$, nhưng sai số thật của $V_{70}$ là khoảng $0{,}0094$, gấp $9{,}4$ lần mức $10^{-3}$. Ngưỡng $\eta=(1-\gamma)\varepsilon$ của (c) bảo đảm sai số không vượt quá $\varepsilon$; với $\gamma=0{,}9$, ngưỡng đó nhỏ hơn $\varepsilon$ mười lần.


### 2.3 Thuật toán, chạy tay và cài đặt

Đánh giá chính sách lặp (iterative policy evaluation) ghép phép quét của Định nghĩa 04.1, bảo đảm hội tụ của Hệ quả 04.5 và phép kiểm dừng của Hệ quả 04.7(c). Khác Thuật toán 03.11, nó không giải hệ: mỗi lượt tốn $O(n^2m)$ phép tính thay cho $\tfrac23n^3$, nhưng cần nhiều lượt.

::: algorithm Thuật toán 04.8 (Đánh giá chính sách lặp, ĐÁNH-GIÁ-LẶP)
**Đầu vào.** MDP hữu hạn với hàm động lực $p$; chính sách $\pi$ trên trạng thái; $0\le\gamma<1$; ngưỡng $\eta>0$, chọn $\eta=(1-\gamma)\varepsilon$ cho sai số cho phép $\varepsilon$; ngân sách (budget) $K$ lượt quét.

**Đầu ra.** Bảng $V$, phần dư $\Delta=\Delta_\pi(V)$ đo trên chính bảng đó, số lượt $k$ và một nhãn dừng.

`ĐÁNH-GIÁ-LẶP`$(p,\pi,\gamma,\eta,K)$
1. $V\leftarrow0\in\mathbb R^n$; $k\leftarrow0$.
2. **Quét:** $W\leftarrow$ `QUÉT-ĐỒNG-BỘ`$(p,\pi,\gamma,V)$.
3. **Đo phần dư:** $\Delta\leftarrow\lVert W-V\rVert_\infty$.
4. **Kiểm dừng:** nếu $\Delta\le\eta$, trả $(V,\Delta,k)$ với nhãn "đạt ngưỡng"; nếu $k=K$, trả $(V,\Delta,k)$ với nhãn "hết ngân sách, chưa đạt ngưỡng".
5. **Nhận bảng:** $V\leftarrow W$; $k\leftarrow k+1$; quay lại dòng 2.

`QUÉT-ĐỒNG-BỘ`$(p,\pi,\gamma,V)$
1. Với mỗi $s\in\mathcal S$, giữ $V$ cố định: $W(s)\leftarrow\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma V(s')\bigr]$, với $V(s')=0$ khi $s'$ kết thúc.
2. Trả $W$.

**Chi phí mỗi lượt.** $O(n^2m)$ phép tính với mô hình đặc; bộ nhớ cho hai bảng $V$, $W$.
:::

Bảng trả về là $V$, bảng đã được đo phần dư, nên Hệ quả 04.7(a) áp dụng cho nó. Với nhãn "đạt ngưỡng", Hệ quả 04.7(c) cho $\lVert V-v_\pi\rVert_\infty\le\varepsilon$. Với nhãn "hết ngân sách, chưa đạt ngưỡng", bảng trả về vẫn có chặn $\Delta/(1-\gamma)$, nhưng chặn đó lớn hơn $\varepsilon$.

::: example Ví dụ 04.4 (ĐÁNH-GIÁ-LẶP cho $\pi_1$)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$; $\pi_1$ lái nhanh ở Mát, chậm ở Nóng, nên $T_{\pi_1}V=(2+\tfrac12\nu;\,1+\tfrac12\nu)$ với $\nu=\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N)$; $v_{\pi_1}=(\tfrac72;\tfrac52)$. Sai số cho phép $\varepsilon=0{,}01$, nên $\eta=(1-\tfrac12)\cdot0{,}01=0{,}005$; ngân sách $K=100$.

**Vết chạy.** Mỗi hàng là một lần qua dòng 2–4; cột $W$ là kết quả của **quét**, cột $\Delta$ của **đo phần dư**, cột "chặn" là $\Delta/(1-\gamma)=2\Delta$ của Hệ quả 04.7(a).

| $k$ | $V$ | $W$ | $\Delta$ | chặn $2\Delta$ | sai số thật $\lVert V-v_{\pi_1}\rVert_\infty$ |
|---:|---|---|---:|---:|---:|
| $0$ | $(0;0)$ | $(2;1)$ | $2$ | $4$ | $\tfrac72$ |
| $1$ | $(2;1)$ | $(\tfrac{11}4;\tfrac74)$ | $\tfrac34$ | $\tfrac32$ | $\tfrac32$ |
| $2$ | $(\tfrac{11}4;\tfrac74)$ | $(\tfrac{25}8;\tfrac{17}8)$ | $\tfrac38$ | $\tfrac34$ | $\tfrac34$ |
| $3$ | $(\tfrac{25}8;\tfrac{17}8)$ | $(\tfrac{53}{16};\tfrac{37}{16})$ | $\tfrac3{16}$ | $\tfrac38$ | $\tfrac38$ |

**Từ hàng thứ hai.** Hai hàng của $P_{\pi_1}$ đều là $(\tfrac12,\tfrac12)$, nên $W-V$ bằng $\tfrac12$ nhân trung bình hai thành phần của hiệu ở hàng trước, ở cả hai trạng thái. Từ $k=1$, $W-V$ có hai thành phần bằng nhau và $\Delta$ giảm một nửa mỗi hàng: $\Delta=\tfrac3{2^{k+1}}$.

**Kiểm dừng.** $\Delta\le0{,}005$ khi $2^{k+1}\ge600$, lần đầu tại $k=9$ với $\Delta=\tfrac3{1024}\approx0{,}00293$. Thuật toán trả $V_9$ với nhãn "đạt ngưỡng"; sai số thật là $\tfrac3{512}\approx0{,}00586\le0{,}01$.

**Diễn giải.** Sai số thật của $V_8$ là $\tfrac3{256}\approx0{,}0117>0{,}01$, nên ngưỡng $\eta$ không làm thuật toán chạy thừa lượt nào trên ví dụ này.
:::

Ba hàm dưới đây cài đặt Thuật toán 04.8 với `numpy`, theo quy ước mảng của notebook thực hành; `bellman_pi` và `policy_evaluation` trùng tên hàm trong notebook. Hàm động lực lưu thành hai mảng: `P[a, s, s2]` là $p(s_2\mid s,a)$, cỡ $(\lvert\mathcal A\rvert,n,n+1)$, với cột cuối cho trạng thái kết thúc; `R[a, s]` là $r(s,a)$, cỡ $(\lvert\mathcal A\rvert,n)$. Chính sách tất định là mảng `pi[s]` chứa chỉ số hành động; chính sách ngẫu nhiên là ma trận `pi[s, a]` chứa $\pi(a\mid s)$.

```python fold
import numpy as np


def bellman_pi(V, pi, P, R, gamma):
    """Một lượt quét đồng bộ: trả T_pi V theo (2.1), dạng r_pi + gamma P_pi V."""
    n = P.shape[1]
    V_plus = np.r_[V, 0.0]                      # V(s_term) = 0, cỡ (n+1,)
    if pi.ndim == 1:                            # chính sách tất định: pi[s] là hành động
        states = np.arange(n)
        P_pi, r_pi = P[pi, states], R[pi, states]          # (n, n+1), (n,)
    else:                                       # chính sách ngẫu nhiên: pi[s, a]
        P_pi = np.einsum("sa,ast->st", pi, P)
        r_pi = np.einsum("sa,as->s", pi, R)
    return r_pi + gamma * P_pi @ V_plus
```

```python fold
def residual(V, pi, P, R, gamma):
    """Phần dư Bellman Delta_pi(V) = ||T_pi V - V||_inf (Định nghĩa 04.6)."""
    return np.abs(bellman_pi(V, pi, P, R, gamma) - V).max()
```

```python fold
def policy_evaluation(pi, P, R, gamma, eta, K):
    """ĐÁNH-GIÁ-LẶP (Thuật toán 04.8): trả (V, Delta, k, nhãn dừng)."""
    V, k = np.zeros(P.shape[1]), 0
    while True:
        W = bellman_pi(V, pi, P, R, gamma)      # quét
        delta = np.abs(W - V).max()             # đo phần dư: Delta_pi(V)
        if delta <= eta:                        # kiểm dừng
            return V, delta, k, "đạt ngưỡng"
        if k == K:
            return V, delta, k, "hết ngân sách, chưa đạt ngưỡng"
        V, k = W, k + 1                         # nhận bảng
```

Xe đua với thứ tự trạng thái $(\mathrm M,\mathrm N)$, hành động $0$ là chậm, $1$ là nhanh:

```python
P = np.zeros((2, 2, 3))                 # cột 2 là Quá nhiệt
P[0, 0, 0] = 1.0                        # (M, chậm) -> M
P[1, 0, 0] = P[1, 0, 1] = 0.5           # (M, nhanh) -> M hoặc N
P[0, 1, 0] = P[0, 1, 1] = 0.5           # (N, chậm) -> M hoặc N
P[1, 1, 2] = 1.0                        # (N, nhanh) -> Quá nhiệt
R = np.array([[1.0, 1.0], [2.0, -10.0]])
pi1 = np.array([1, 0])                  # nhanh ở M, chậm ở N
V, delta, k, nhan = policy_evaluation(pi1, P, R, 0.5, eta=0.005, K=100)
```

Lời gọi cuối trả `k = 9`, `V = [3.4941, 2.4941]`, `delta = 0.00293` và nhãn `"đạt ngưỡng"`, như Ví dụ 04.4. Phép so `delta <= eta` dùng số thực dấu phẩy động. Trên xe đua, ngay cả $\eta=10^{-15}$ vẫn đạt ngưỡng ở $k=51$; khi ngưỡng ở cỡ sai số làm tròn của các giá trị trong bảng, phần dư có thể không xuống dưới ngưỡng, và ngân sách $K$ bảo đảm thuật toán dừng.

### 2.4 Chi phí và số lượt quét

::: remark Nhận xét 04.9 (Chi phí một lượt và số lượt quét)
- **Một lượt.** Dòng 1 của `QUÉT-ĐỒNG-BỘ` duyệt mọi bộ $(s,a,s')$: $O(n^2m)$ phép tính với mô hình đặc, $O(nmd)$ khi mỗi cặp $(s,a)$ có tối đa $d$ trạng thái kế với xác suất dương. Phép giải hệ của Thuật toán 03.11 tốn khoảng $\tfrac23n^3$.
- **Số lượt.** Theo Mệnh đề 04.3(b), $\Delta_\pi(V_k)=\lVert T_\pi V_k-T_\pi V_{k-1}\rVert_\infty\le\gamma\Delta_\pi(V_{k-1})$, nên $\Delta_\pi(V_k)\le\gamma^k\Delta_\pi(V_0)$. Phép kiểm dừng $\Delta_\pi(V_k)\le(1-\gamma)\varepsilon$ chắc chắn thỏa khi
$$
k\ge\frac{\log\bigl(\Delta_\pi(V_0)/((1-\gamma)\varepsilon)\bigr)}{\log(1/\gamma)} .
$$
Khi $\gamma$ gần $1$, $\log(1/\gamma)\approx1-\gamma$, nên số lượt tăng như $\tfrac1{1-\gamma}$.
:::

::: example Ví dụ 04.5 (Số lượt quét theo hệ số chiết khấu)
**Dữ kiện.** Xe đua, $\pi_1$, $V_0=0$, $\Delta_{\pi_1}(V_0)=2$, sai số cho phép $\varepsilon=0{,}01$.

**$\gamma=\tfrac12$.** Chặn của Nhận xét 04.9 là $\log(2/0{,}005)/\log2\approx8{,}64$, nên đủ $9$ lượt; Ví dụ 04.4 dừng đúng ở $k=9$.

**$\gamma=0{,}9$.** $v_{\pi_1}=(15{,}5;14{,}5)$ (Ví dụ 03.10). Chặn là $\log(2/0{,}001)/\log(1/0{,}9)\approx72{,}1$, tức $73$ lượt; thuật toán dừng ở $k=70$ với sai số thật $0{,}0094$.

**Diễn giải.** Khi $\gamma$ tăng từ $\tfrac12$ lên $0{,}9$, số lượt tăng gần tám lần, còn chi phí mỗi lượt giữ nguyên.
:::

![Cột số lượt quét đồng bộ để đánh giá pi 1 tới sai số không vượt 0,01, theo gamma từ 0,5 đến 0,95; cột tăng nhanh khi gamma gần 1, hai cột 9 lượt ở gamma 0,5 và 70 lượt ở gamma 0,9 được tô màu.](img/lec-04/sweeps-vs-gamma-deck.svg)

Hai cột tô màu của hình là hai kết quả của Ví dụ 04.5. Chiều cao tăng nhanh khi $\gamma$ gần $1$, theo thừa số $\tfrac1{\log(1/\gamma)}$ của Nhận xét 04.9, khoảng $1{,}4$ với $\gamma=\tfrac12$ và $9{,}5$ với $\gamma=0{,}9$.

**Trong thực hành.** Trong notebook thực hành, bảng $V$ là một mảng $324$ phần tử cho các ô của CartPole rời rạc hóa, và mô hình $P$ cỡ $(2,324,325)$ được ước lượng từ mẫu. Với $\gamma=0{,}99$, $\varepsilon=0{,}01$ và $\eta=10^{-4}$, `policy_evaluation` đánh giá chính sách theo dấu góc (đẩy phải khi $\theta\ge0$, đẩy trái khi $\theta<0$) và dừng sau $218$ lượt với chặn $9{,}605\cdot10^{-3}$ và sai số thật $2{,}197\cdot10^{-3}$ so với nghiệm của hệ (một lần chạy đã nhúng trong notebook, mục 6.3). Với $K=100$, thuật toán trả nhãn "hết ngân sách, chưa đạt ngưỡng", chặn $1{,}845$ và sai số thật $0{,}4248$.


**Câu hỏi tự kiểm tra.**

1. Trong chứng minh Mệnh đề 04.3(b), bước nào dùng việc mọi tổng hàng của $P_\pi$ không vượt quá $1$? Với ma trận $P=\begin{pmatrix}1&1\\0&0\end{pmatrix}$, bất đẳng thức của bước đó còn đúng không?
2. Chạy hai lượt quét đồng bộ của luôn chậm trên xe đua, $\gamma=\tfrac12$, từ $V_0=(0;0)$. Dùng Hệ quả 04.7(a) để chặn sai số của $V_1$, rồi so với sai số thật, biết $v_{\pi_{\mathrm{ch}}}=(2;2)$.
3. Thuật toán 04.8 trả $V$ thay cho $W$. Nếu trả $W$, chặn nào của Hệ quả 04.7 áp dụng, và với $\gamma=\tfrac12$ chặn đó lớn hay nhỏ hơn chặn của $V$?

::: solution Lời giải câu hỏi tự kiểm tra
1. Bước $\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty$: thành phần $i$ của $P_\pi x$ không vượt quá $\lVert x\rVert_\infty\sum_j(P_\pi)_{ij}\le\lVert x\rVert_\infty$. Với $P$ đã cho và $x=(1;1)$, $Px=(2;0)$, $\lVert Px\rVert_\infty=2>1$: bất đẳng thức hỏng vì tổng hàng đầu bằng $2$.
2. Dưới luôn chậm, $(TV)(\mathrm M)=1+\tfrac12V(\mathrm M)$ và $(TV)(\mathrm N)=1+\tfrac12\bigl(\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N)\bigr)$. Ta được $V_1=(1;1)$, $V_2=(\tfrac32;\tfrac32)$. $\Delta(V_1)=\tfrac12$, nên chặn là $\tfrac{1/2}{1/2}=1$; sai số thật $\lVert(1;1)-(2;2)\rVert_\infty=1$, bằng chặn.
3. Hệ quả 04.7(b): $\lVert W-v_\pi\rVert_\infty\le\gamma\Delta/(1-\gamma)$. Với $\gamma=\tfrac12$, chặn là $\Delta$, nhỏ hơn chặn $2\Delta$ của $V$ một nửa; muốn dùng chặn (b), thuật toán phải ghi rõ bảng trả về là $W$.
:::

Mỗi lượt quét đồng bộ giữ hai bảng và tính bảng mới hoàn toàn từ bảng cũ: ở lượt thứ nhất của Ví dụ 04.2, phép tính ở Nóng vẫn đọc $V_0(\mathrm M)=0$ dù $V_1(\mathrm M)=2$ đã có.

<!-- note-topic-id: lec-04-topic-05 -->
## 3. Cập nhật tại chỗ và thứ tự quét

Nếu chỉ giữ một bảng và ghi đè ngay, chúng ta cần biết phép lặp còn hội tụ về $v_\pi$ không. Chúng ta cũng cần biết thứ tự đi qua các trạng thái ảnh hưởng tốc độ đến mức nào.

### 3.1 Dùng ngay giá trị vừa tính

Nếu ở lượt thứ nhất của Ví dụ 04.2, Nóng đọc giá trị mới $V_1(\mathrm M)=2$ thay cho $V_0(\mathrm M)=0$, ta được

$$
V(\mathrm N)\leftarrow1+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12\cdot0\bigr)=\tfrac32
$$
thay cho $1$, gần $v_{\pi_1}(\mathrm N)=\tfrac52$ hơn. **Cập nhật tại chỗ** (in-place update) ghi đè từng thành phần vào một bảng duy nhất theo một **thứ tự quét** (sweep order) cố định; mỗi trạng thái đọc giá trị mới của các trạng thái đứng trước nó trong lượt và giá trị cũ của các trạng thái đứng sau.

![Hai khung cho lượt quét đầu của pi 1 từ bảng 0. Đồng bộ: hai mảng, ô Nóng của mảng mới đọc giá trị cũ của Mát, cho 1. Tại chỗ: một mảng, ô Mát được ghi 2 trước, rồi ô Nóng đọc giá trị mới đó theo mũi tên tô màu, cho 3/2.](img/lec-04/two-arrays-vs-one-deck.svg)

Mũi tên tô màu của hình là chỗ khác duy nhất giữa hai cách quét: phép tính ở Nóng đọc ô Mát vừa ghi. Thuật toán sau chỉ thay hàm quét của Thuật toán 04.8; dòng kiểm dừng giữ nguyên.

::: algorithm Thuật toán 04.10 (Đánh giá chính sách tại chỗ, ĐÁNH-GIÁ-TẠI-CHỖ)
**Đầu vào.** Như Thuật toán 04.8, thêm một thứ tự quét $s_{(1)},\dots,s_{(n)}$ của mọi trạng thái không kết thúc.

**Đầu ra.** Bảng $V$, mức thay đổi lớn nhất $\Delta$ của lượt cuối, số lượt $k$ và một nhãn dừng.

`ĐÁNH-GIÁ-TẠI-CHỖ`$(p,\pi,\gamma,\eta,K)$
1. $V\leftarrow0\in\mathbb R^n$; $k\leftarrow0$.
2. **Quét:** $(V,\Delta)\leftarrow$ `QUÉT-TẠI-CHỖ`$(p,\pi,\gamma,V)$; $k\leftarrow k+1$.
3. **Kiểm dừng:** nếu $\Delta\le\eta$, trả $(V,\Delta,k)$ với nhãn "đạt ngưỡng"; nếu $k=K$, trả $(V,\Delta,k)$ với nhãn "hết ngân sách, chưa đạt ngưỡng"; nếu không, quay lại dòng 2.

`QUÉT-TẠI-CHỖ`$(p,\pi,\gamma,V)$
1. $\Delta\leftarrow0$.
2. Với $i=1,\dots,n$, $s=s_{(i)}$: $x\leftarrow\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma V(s')\bigr]$, đọc $V$ hiện thời; $\Delta\leftarrow\max\{\Delta,\lvert x-V(s)\rvert\}$; $V(s)\leftarrow x$.
3. Trả $(V,\Delta)$.

**Chi phí mỗi lượt.** Như Thuật toán 04.8; bộ nhớ cho một bảng.
:::

Ở dòng 3, $\Delta$ so bảng cuối lượt với bảng đầu lượt, và bảng trả về là bảng cuối lượt.

::: example Ví dụ 04.6 (Đánh giá tại chỗ $\pi_1$ theo hai thứ tự)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $\pi_1$, $V_0=(0;0)$, $v_{\pi_1}=(\tfrac72;\tfrac52)$. Cả hai trạng thái dùng $\nu=\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N)$ của bảng hiện thời: $V(\mathrm M)\leftarrow2+\tfrac12\nu$, $V(\mathrm N)\leftarrow1+\tfrac12\nu$.

**Mát trước Nóng, lượt 1.**
$$
\begin{aligned}
V(\mathrm M)&\leftarrow2+\tfrac12\bigl(\tfrac12\cdot0+\tfrac12\cdot0\bigr)=2,\\
V(\mathrm N)&\leftarrow1+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12\cdot0\bigr)=\tfrac32.
\end{aligned}
$$

**Mát trước Nóng, lượt 2.**
$$
\begin{aligned}
V(\mathrm M)&\leftarrow2+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12\cdot\tfrac32\bigr)=\tfrac{23}8,\\
V(\mathrm N)&\leftarrow1+\tfrac12\bigl(\tfrac12\cdot\tfrac{23}8+\tfrac12\cdot\tfrac32\bigr)=\tfrac{67}{32}.
\end{aligned}
$$

**Nóng trước Mát.** Lượt 1 cho $V(\mathrm N)\leftarrow1$, rồi $V(\mathrm M)\leftarrow2+\tfrac12(\tfrac12\cdot0+\tfrac12\cdot1)=\tfrac94$. Lượt 2 cho $V(\mathrm N)\leftarrow\tfrac{29}{16}$, $V(\mathrm M)\leftarrow\tfrac{193}{64}$.

**So sánh sai số** $\lVert V-v_{\pi_1}\rVert_\infty$:

| Lượt | Đồng bộ | Mát trước Nóng | Nóng trước Mát |
|---:|---:|---:|---:|
| $1$ | $\tfrac32$ | $\tfrac32$ | $\tfrac32$ |
| $2$ | $\tfrac34$ | $\tfrac58$ | $\tfrac{11}{16}$ |
| $3$ | $\tfrac38$ | $\tfrac{33}{128}$ | $\tfrac{75}{256}$ |

**Diễn giải.** Cả hai thứ tự tại chỗ cần $7$ lượt để sai số dưới $0{,}01$, đồng bộ cần $9$. Ở lượt 3, sai số là $\tfrac{33}{128}\approx0{,}26$ với Mát trước Nóng, $\tfrac{75}{256}\approx0{,}29$ với Nóng trước Mát và $0{,}375$ với lượt đồng bộ.
:::

Hàm sau cài đặt Thuật toán 04.10; notebook thực hành không có hàm này.

```python fold
def policy_evaluation_in_place(pi, P, R, gamma, eta, K, order=None):
    """ĐÁNH-GIÁ-TẠI-CHỖ (Thuật toán 04.10), chính sách tất định pi[s]."""
    n = P.shape[1]
    order = range(n) if order is None else order
    V_plus, k = np.zeros(n + 1), 0              # một bảng; V_plus[n] = 0 cho trạng thái kết thúc
    while True:
        delta = 0.0
        for s in order:                         # quét tại chỗ: đọc V_plus hiện thời
            x = R[pi[s], s] + gamma * P[pi[s], s] @ V_plus
            delta = max(delta, abs(x - V_plus[s]))
            V_plus[s] = x
        k += 1
        if delta <= eta:                        # kiểm dừng
            return V_plus[:n], delta, k, "đạt ngưỡng"
        if k == K:
            return V_plus[:n], delta, k, "hết ngân sách, chưa đạt ngưỡng"
```

### 3.2 Hội tụ và thứ tự quét

Một lượt quét tại chỗ là một ánh xạ $G_\pi:\mathbb R^n\to\mathbb R^n$, từ bảng đầu lượt đến bảng cuối lượt, phụ thuộc thứ tự quét. Ánh xạ này không bằng $T_\pi$, nhưng giữ hai tính chất mà Hệ quả 04.5 và 04.7 cần.

::: proposition Mệnh đề 04.11 (Lượt quét tại chỗ co và có cùng điểm bất động)
**Giả thiết.** MDP hữu hạn; chính sách $\pi$ trên trạng thái; $0\le\gamma<1$; $G_\pi$ là một lượt `QUÉT-TẠI-CHỖ` với một thứ tự quét cố định của mọi trạng thái không kết thúc.

**Kết luận.** (a) $\lVert G_\pi U-G_\pi V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$ với mọi $U,V\in\mathbb R^n$.

(b) $v_\pi$ là điểm bất động duy nhất của $G_\pi$. Do đó $\lVert G_\pi^kV_0-v_\pi\rVert_\infty\le\gamma^k\lVert V_0-v_\pi\rVert_\infty$ và $\lVert V-v_\pi\rVert_\infty\le\lVert G_\pi V-V\rVert_\infty/(1-\gamma)$ với mọi $V$.
:::

::: proof Chứng minh Mệnh đề 04.11
(a) **Lộ trình.** Mỗi phép gán trong lượt là một thành phần của $T_\pi$ áp dụng cho bảng hiện thời, và bảng hiện thời của hai lần chạy không bao giờ lệch nhau quá $\lVert U-V\rVert_\infty$. Gọi $X_i$, $Y_i$ là bảng hiện thời sau $i$ phép gán khi xuất phát từ $U$, $V$; $X_0=U$, $Y_0=V$, $d=\lVert U-V\rVert_\infty$. Ta chứng minh quy nạp rằng $\lVert X_i-Y_i\rVert_\infty\le d$ và thành phần vừa ghi lệch không quá $\gamma d$. Phép gán thứ $i+1$ ghi vào $s=s_{(i+1)}$ giá trị $(T_\pi X_i)(s)$ và $(T_\pi Y_i)(s)$; theo Mệnh đề 04.3(b),
$$
\lvert(T_\pi X_i)(s)-(T_\pi Y_i)(s)\rvert\le\gamma\lVert X_i-Y_i\rVert_\infty\le\gamma d\le d .
$$
Các thành phần khác giữ nguyên, nên $\lVert X_{i+1}-Y_{i+1}\rVert_\infty\le d$. Cuối lượt, mọi thành phần đã được ghi đúng một lần, mỗi thành phần lệch không quá $\gamma d$, tức là (a).

(b) Với bảng đầu $v_\pi$, phép gán thứ nhất ghi $(T_\pi v_\pi)(s_{(1)})=v_\pi(s_{(1)})$ theo (2.2), nên bảng hiện thời không đổi; lặp lại cho mọi phép gán, $G_\pi v_\pi=v_\pi$. Hai điểm bất động $X$, $Y$ thỏa $\lVert X-Y\rVert_\infty\le\gamma\lVert X-Y\rVert_\infty$ theo (a), nên trùng nhau. Hai chặn còn lại lặp lại chứng minh của Hệ quả 04.5 và 04.7(a) với $G_\pi$ thay cho $T_\pi$; hai chứng minh đó chỉ dùng tính co và điểm bất động. $\square$
:::

Chặn của Mệnh đề 04.11 có cùng hệ số $\gamma$ như lượt đồng bộ. Trên xe đua, tỉ số sai số giữa hai lượt tại chỗ liên tiếp tiến về khoảng $0{,}41$, nhỏ hơn $\gamma=0{,}5$ của lượt đồng bộ. Ngưỡng $\eta=(1-\gamma)\varepsilon$ ở dòng 3 của Thuật toán 04.10 vẫn bảo đảm sai số không vượt quá $\varepsilon$: chặn cuối của (b) cho bảng đầu lượt cuối sai số không quá $\varepsilon$, rồi (a) với $U=v_\pi$ cho bảng trả về sai số không quá $\gamma\varepsilon$.

::: remark Nhận xét 04.12 (Thứ tự quét)
- Thứ tự quét đổi tốc độ, không đổi giới hạn: mọi thứ tự cho cùng điểm bất động $v_\pi$.
- Khi chuyển trạng thái chủ yếu đi theo một hướng, quét ngược hướng đó cho giá trị mới lan xa nhất trong một lượt: mỗi trạng thái đọc giá trị vừa ghi của các trạng thái kế của nó.
- Bản tại chỗ thường hội tụ nhanh hơn bản hai mảng (Sutton và Barto, 2018, §4.1); Ví dụ 04.6 cho hai thứ tự chênh nhau ít.
- Cập nhật tại chỗ vẫn cập nhật mọi trạng thái đúng một lần mỗi lượt; một lịch bỏ qua hay lặp lại trạng thái không còn là lượt quét.
:::

::: example Ví dụ 04.7 (Dãy năm ô, kết quả theo thứ tự quét)
**Dữ kiện.** Các ô $\mathrm c_1,\dots,\mathrm c_5$; $\mathrm c_5$ kết thúc. Chính sách luôn sang phải; chuyển tất định sang ô kế; phần thưởng $10$ cho chuyển $\mathrm c_4\to\mathrm c_5$, $-1$ cho mọi chuyển khác; $\gamma=0{,}9$; $V_0=0$. Giá trị đúng là $v=(4{,}58;6{,}2;8;10;0)$, với $v(\mathrm c_1)=-1-0{,}9-0{,}81+0{,}729\cdot10=4{,}58$.

**Kết quả.**

| Cách quét | Số lượt tới $v$ | Số lượt tới mức thay đổi $0$ |
|---|---:|---:|
| tại chỗ, ngược: $\mathrm c_4,\mathrm c_3,\mathrm c_2,\mathrm c_1$ | $1$ | $2$ |
| tại chỗ, xuôi: $\mathrm c_1,\mathrm c_2,\mathrm c_3,\mathrm c_4$ | $4$ | $5$ |
| đồng bộ | $4$ | $5$ |

**Diễn giải.** Quét ngược, $\mathrm c_4$ nhận $10$ trước, rồi $\mathrm c_3$ đọc ngay $10$, và cứ thế đến $\mathrm c_1$. Quét xuôi, mỗi ô đọc ô bên phải trước khi ô đó được ghi, nên mọi bảng trùng với bảng đồng bộ.
:::

![Dãy năm ô c1 đến c5, c5 là đích. Một hàng quét ngược: sau một lượt cả bốn ô đã bằng giá trị đúng 4,58; 6,2; 8; 10. Bốn hàng quét xuôi: vùng ô đã bằng giá trị đúng, được tô màu, lùi thêm một ô mỗi lượt từ c4 về c1.](img/lec-04/chain-five-order-deck.svg)

Ở bốn hàng quét xuôi của hình, vùng ô nền lục lùi thêm một ô mỗi lượt từ $\mathrm c_4$ về $\mathrm c_1$.

**Câu hỏi tự kiểm tra.**

1. Chạy một lượt tại chỗ, Mát trước Nóng, cho luôn chậm trên xe đua, $\gamma=\tfrac12$, từ $V_0=(0;0)$. So với lượt đồng bộ, biết $T_{\pi_{\mathrm{ch}}}V_0=(1;1)$ và $v_{\pi_{\mathrm{ch}}}=(2;2)$.
2. Một bảng $X$ không đổi sau một lượt `QUÉT-TẠI-CHỖ`. Vì sao $X=T_\pi X$?
3. Trên dãy năm ô với chính sách luôn sang phải, thứ tự $\mathrm c_2,\mathrm c_1,\mathrm c_4,\mathrm c_3$ cho bảng nào sau lượt đầu?

::: solution Lời giải câu hỏi tự kiểm tra
1. Dưới luôn chậm, Mát chuyển về Mát với phần thưởng $1$; Nóng sang Mát hay Nóng, mỗi khả năng $\tfrac12$, phần thưởng $1$. Ta có $V(\mathrm M)\leftarrow1+\tfrac12\cdot0=1$, rồi $V(\mathrm N)\leftarrow1+\tfrac12(\tfrac12\cdot1+\tfrac12\cdot0)=\tfrac54$. Bảng tại chỗ $(1;\tfrac54)$ có sai số $\max\{1;\tfrac34\}=1$, bằng sai số của $(1;1)$, nhưng thành phần Nóng gần $2$ hơn.
2. Trong lượt đó mỗi phép gán ghi $(T_\pi X)(s)$ vào $s$ khi bảng hiện thời vẫn là $X$, vì không thành phần nào đổi. Bảng không đổi nghĩa là $(T_\pi X)(s)=X(s)$ với mọi $s$; theo Hệ quả 04.5, $X=v_\pi$.
3. $\mathrm c_2$ đọc $\mathrm c_3=0$: $-1$; $\mathrm c_1$ đọc $\mathrm c_2=-1$: $-1+0{,}9\cdot(-1)=-1{,}9$; $\mathrm c_4$: $10$; $\mathrm c_3$ đọc $\mathrm c_4=10$: $8$. Bảng là $(-1{,}9;-1;8;10;0)$.
:::

Bảng $v_{\pi_1}=(\tfrac72;\tfrac52)$ cho biết $\pi_1$ tốt đến mức nào, nhưng không cho biết có chính sách nào tốt hơn hay không.

<!-- note-topic-id: lec-04-topic-06 -->
## 4. Lặp chính sách

Bài toán thứ hai là điều khiển: tìm $\pi_*$ với $v_{\pi_*}=v_*$ ở mọi trạng thái (Định nghĩa 03.14). Định lý 03.17 chứng nhận rằng một bảng $v$ thỏa phương trình Bellman tối ưu là $v_*$ và mọi chính sách tham lam theo $v$ (Định nghĩa 03.16) đều tối ưu. Chúng ta cần một quy trình đi từ một chính sách bất kỳ đến một chính sách qua được phép kiểm đó, dùng một phép đánh giá chính xác (Thuật toán 03.11).

### 4.1 Giá trị nhìn trước và cải thiện một trạng thái

Luôn nhanh có $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$: lái nhanh ở Nóng làm xe quá nhiệt ngay. Giả sử ở Mát, xe lái chậm trong một bước rồi theo luôn nhanh từ bước sau. Bước chậm cho phần thưởng $1$ và giữ xe ở Mát, nên lợi tức kỳ vọng là $q_{\pi_{\mathrm{nh}}}(\mathrm M,\mathrm{ch})=\tfrac23$ (câu ôn nhanh 1), lớn hơn $v_{\pi_{\mathrm{nh}}}(\mathrm M)=-\tfrac23$. Đổi hành động trong một bước ở Mát làm lợi tức tăng.

::: definition Định nghĩa 04.13 (Giá trị nhìn trước một bước)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $V\in\mathbb R^n$, mở rộng bằng $V(s')=0$ khi $s'$ kết thúc.

**Định nghĩa.** **Giá trị nhìn trước một bước** (one-step lookahead) của $V$ tại $(s,a)$ là
$$
Q_V(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[\underbrace{r}_{\text{(1)}}+\underbrace{\gamma V(s')}_{\text{(2)}}\bigr],\qquad s\in\mathcal S,\ a\in\mathcal A(s).
\tag{4.1}
$$
:::

Trong (4.1), số hạng (1) là phần thưởng của hành động $a$ ở bước đầu, số hạng (2) là giá trị chiết khấu của trạng thái kế, đọc từ bảng $V$. $Q_V(s,a)$ là lợi tức kỳ vọng khi làm $a$ một bước rồi nhận $V(s')$ như giá trị của phần còn lại. Theo Mệnh đề 03.3, $Q_{v_\pi}=q_\pi$; theo (2.1), $(T_\pi V)(s)=\sum_a\pi(a\mid s)Q_V(s,a)$, và với chính sách tất định, $(T_\pi V)(s)=Q_V(s,\pi(s))$.

::: example Ví dụ 04.8 (Giá trị nhìn trước từ luôn nhanh)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $V=v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$. Lái nhanh từ Mát hay lái chậm từ Nóng, xe sang Mát hay Nóng mỗi khả năng $\tfrac12$, nên $\nu=\tfrac12(-\tfrac23)+\tfrac12(-10)=-\tfrac{16}3$.

**Tính $Q_V$.**
$$
\begin{aligned}
Q_V(\mathrm M,\mathrm{ch})&=1+\tfrac12\cdot\bigl(-\tfrac23\bigr)=\tfrac23,\\
Q_V(\mathrm M,\mathrm{nh})&=2+\tfrac12\cdot\bigl(-\tfrac{16}3\bigr)=-\tfrac23,\\
Q_V(\mathrm N,\mathrm{ch})&=1+\tfrac12\cdot\bigl(-\tfrac{16}3\bigr)=-\tfrac53,\\
Q_V(\mathrm N,\mathrm{nh})&=-10+\tfrac12\cdot0=-10.
\end{aligned}
$$

**Kiểm tra.** Ở hành động mà luôn nhanh chọn, $Q_V$ bằng $V$: $Q_V(\mathrm M,\mathrm{nh})=-\tfrac23=V(\mathrm M)$ và $Q_V(\mathrm N,\mathrm{nh})=-10=V(\mathrm N)$, vì $V=T_{\pi_{\mathrm{nh}}}V$.

**Diễn giải.** Ở cả hai trạng thái, chậm có giá trị nhìn trước lớn hơn $V(s)$, nên chính sách tham lam theo $V$ là luôn chậm, như Bài 03 đã tìm sau Định nghĩa 03.16.
:::

![Cây nhìn trước từ Mát theo giá trị của luôn nhanh. Nhánh chậm, được tô màu, về Mát với phần thưởng 1 và cho Q bằng 2/3. Nhánh nhanh tới Mát hoặc Nóng, mỗi khả năng một nửa, phần thưởng 2, và cho Q bằng âm 2/3, đúng bằng v của Mát.](img/lec-04/lookahead-switch-deck.svg)

Hình là phép tính hai dòng đầu của Ví dụ 04.8 dưới dạng cây: nhánh nhanh, hành động của luôn nhanh, cho đúng $v_{\pi_{\mathrm{nh}}}(\mathrm M)=-\tfrac23$, còn nhánh chậm được tô màu cho giá trị lớn hơn. Đổi sang nhánh chậm chỉ dựa trên một bước, nên phép tính này chưa cho biết giá trị của chính sách mới khi đổi ở mọi bước.

### 4.2 Định lý cải thiện chính sách

Trên xe đua, luôn chậm có $v_{\pi_{\mathrm{ch}}}=(2;2)$, lớn hơn $(-\tfrac23;-10)$ ở cả hai trạng thái. Định lý cải thiện chính sách (policy improvement theorem) nói rằng điều đó đúng cho mọi MDP hữu hạn: nếu đổi một bước không làm giảm lợi tức ở trạng thái nào, thì đổi ở mọi bước cũng không làm giảm.

::: theorem Định lý 04.14 (Định lý cải thiện chính sách)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $\pi$, $\pi'$ là hai chính sách trên trạng thái thỏa
$$
\sum_{a\in\mathcal A(s)}\pi'(a\mid s)\,Q_{v_\pi}(s,a)\ \ge\ v_\pi(s)
\tag{4.2}
$$
với mọi $s\in\mathcal S$.

**Kết luận.** $v_{\pi'}(s)\ge v_\pi(s)$ với mọi $s$; hơn nữa, $v_{\pi'}-v_\pi\ge T_{\pi'}v_\pi-v_\pi$. Nếu (4.2) chặt ở một trạng thái $s$, thì $v_{\pi'}(s)>v_\pi(s)$.
:::

Vế trái của (4.2) là $(T_{\pi'}v_\pi)(s)$: lợi tức kỳ vọng khi theo $\pi'$ một bước rồi theo $\pi$. Phần thưởng của nhiều bước theo $\pi'$ được cộng lại bằng chuỗi Neumann của Định lý 03.10; ý chính là mọi số hạng của chuỗi đều không âm.

::: proof Chứng minh Định lý 04.14
Theo Định lý 03.10, $v_{\pi'}=(I-\gamma P_{\pi'})^{-1}r_{\pi'}$. Viết $v_\pi=(I-\gamma P_{\pi'})^{-1}(I-\gamma P_{\pi'})v_\pi$ rồi lấy hiệu:
$$
\begin{aligned}
v_{\pi'}-v_\pi&=(I-\gamma P_{\pi'})^{-1}\bigl(r_{\pi'}-(I-\gamma P_{\pi'})v_\pi\bigr)\\
&=(I-\gamma P_{\pi'})^{-1}\bigl(r_{\pi'}+\gamma P_{\pi'}v_\pi-v_\pi\bigr)\\
&=(I-\gamma P_{\pi'})^{-1}\bigl(T_{\pi'}v_\pi-v_\pi\bigr).
\end{aligned}
$$
Đặt $d=T_{\pi'}v_\pi-v_\pi$. Giả thiết (4.2) nói rằng $d\ge0$ ở mọi thành phần. Theo Định lý 03.10(c),
$$
(I-\gamma P_{\pi'})^{-1}=\sum_{k\ge0}\gamma^kP_{\pi'}^k=I+\gamma P_{\pi'}+\gamma^2P_{\pi'}^2+\cdots,
$$
và mọi $P_{\pi'}^k$ có phần tử không âm. Do đó $v_{\pi'}-v_\pi=d+\sum_{k\ge1}\gamma^kP_{\pi'}^kd\ge d\ge0$. Nếu $d(s)>0$, thành phần $s$ của hiệu ít nhất bằng $d(s)>0$. $\square$
:::

Thế số với $\pi=\pi_{\mathrm{nh}}$, $\pi'=\pi_{\mathrm{ch}}$: Ví dụ 04.8 cho $d=(\tfrac23-(-\tfrac23);\ -\tfrac53-(-10))=(\tfrac43;\tfrac{25}3)$, và định lý cho $v_{\pi_{\mathrm{ch}}}-v_{\pi_{\mathrm{nh}}}\ge(\tfrac43;\tfrac{25}3)$. Hiệu thật là $(2+\tfrac23;\ 2+10)=(\tfrac83;12)$.

Bỏ (4.2) thì kết luận có thể sai. Từ $\pi_1$, với $Q_{v_{\pi_1}}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot\tfrac72=\tfrac{11}4<\tfrac72=v_{\pi_1}(\mathrm M)$, đổi sang chậm ở Mát cho luôn chậm, với $v_{\pi_{\mathrm{ch}}}=(2;2)$: giá trị giảm ở Mát, và giảm cả ở Nóng, nơi chính sách không đổi, vì xe từ Nóng có thể sang Mát.

Định lý 04.14 cho phép cải thiện ở mọi trạng thái cùng lúc: chọn ở mỗi $s$ một hành động đạt $\max_aQ_{v_\pi}(s,a)$, vì $\max_aQ_{v_\pi}(s,a)\ge\sum_a\pi(a\mid s)Q_{v_\pi}(s,a)=v_\pi(s)$. Chính sách nhận được là chính sách tham lam theo $v_\pi$, và (4.2) thỏa.

### 4.3 Thuật toán, chạy tay và cài đặt

**Lặp chính sách** (policy iteration) xen kẽ hai việc: đánh giá chính sách hiện có, rồi **cải thiện chính sách** (policy improvement) bằng cách chọn hành động tham lam theo giá trị vừa đánh giá. Khi nhiều hành động cùng đạt cực đại, thuật toán dùng quy tắc phá hòa (Bài 03, sau Định nghĩa 03.16) giữ hành động cũ nếu nó thuộc tập đạt cực đại, nên chính sách chỉ đổi ở trạng thái có một hành động với $Q_V$ lớn hơn chặt $Q_V(s,\pi(s))$. Khác phép liệt kê của Nhận xét 03.19, thuật toán chỉ đánh giá các chính sách trên một dãy có giá trị tăng.

::: algorithm Thuật toán 04.15 (Lặp chính sách, LẶP-CHÍNH-SÁCH)
**Đầu vào.** MDP hữu hạn với hàm động lực $p$; $0\le\gamma<1$; chính sách tất định ban đầu $\pi^{(0)}$; ngân sách $I_{\max}$ vòng.

**Đầu ra.** Chính sách tất định $\pi$, bảng $V=v_\pi$ của chính sách đó và một nhãn: "ổn định" hoặc "chưa chứng nhận".

`LẶP-CHÍNH-SÁCH`$(p,\gamma,\pi^{(0)},I_{\max})$
1. $\pi\leftarrow\pi^{(0)}$.
2. Với $i=1,\dots,I_{\max}$:
   - **Đánh giá:** $V\leftarrow$ `ĐÁNH-GIÁ`$(\pi)$, bằng Thuật toán 03.11 (giải hệ) cho $V=v_\pi$.
   - **Cải thiện:** $\pi'\leftarrow$ `CẢI-THIỆN-THAM-LAM`$(V,\pi)$.
   - **Kiểm dừng:** nếu $\pi'=\pi$, trả $(\pi,V)$ với nhãn "ổn định".
   - $\pi\leftarrow\pi'$, trừ khi $i=I_{\max}$.
3. Trả $(\pi,V)$ với nhãn "chưa chứng nhận", với $\pi$ là chính sách vừa được đánh giá.

`CẢI-THIỆN-THAM-LAM`$(V,\pi)$
1. Với mỗi $s\in\mathcal S$: tính $Q_V(s,a)$ theo (4.1) cho mọi $a\in\mathcal A(s)$.
2. Nếu $Q_V(s,\pi(s))=\max_aQ_V(s,a)$, đặt $\pi'(s)\leftarrow\pi(s)$; nếu không, $\pi'(s)\leftarrow$ một hành động đạt $\max_aQ_V(s,a)$.
3. Trả $\pi'$.

**Chi phí mỗi vòng.** Một lần đánh giá, khoảng $\tfrac23n^3$ phép tính khi giải hệ, cộng một lần cải thiện $O(n^2m)$.
:::

Với nhãn "chưa chứng nhận", thuật toán trả chính sách vừa được đánh giá cùng giá trị của nó, vì $\pi'$ chưa được đánh giá.

::: example Ví dụ 04.9 (LẶP-CHÍNH-SÁCH từ luôn nhanh)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $\pi^{(0)}=\pi_{\mathrm{nh}}$, $I_{\max}=10$. Thứ tự các cặp trong cột $Q_V$: $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$.

**Vết chạy.**

| Vòng | $\pi$ | $V=v_\pi$ | $Q_V$ | $\pi'$ |
|---:|---|---|---|---|
| $1$ | luôn nhanh | $(-\tfrac23;-10)$ | $(\tfrac23;-\tfrac23;-\tfrac53;-10)$ | luôn chậm |
| $2$ | luôn chậm | $(2;2)$ | $(2;3;2;-10)$ | $\pi_1$ |
| $3$ | $\pi_1$ | $(\tfrac72;\tfrac52)$ | $(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ | $\pi_1$ |

**Vòng 2.** $Q_V(\mathrm M,\mathrm{nh})=2+\tfrac12\cdot2=3>2=Q_V(\mathrm M,\mathrm{ch})$, nên Mát đổi sang nhanh; ở Nóng, chậm giữ nguyên vì $2>-10$.

**Vòng 3.** $\pi_1$ đã chọn hành động đạt cực đại ở cả hai trạng thái, $\tfrac72$ ở Mát và $\tfrac52$ ở Nóng, nên $\pi'=\pi_1$ và thuật toán trả $(\pi_1,(\tfrac72;\tfrac52))$ với nhãn "ổn định".

**Diễn giải.** Ba lần đánh giá, hai lần đổi chính sách. Giá trị tăng ở mọi trạng thái qua mỗi vòng: $(-\tfrac23;-10)\to(2;2)\to(\tfrac72;\tfrac52)$.
:::

Không có hòa nào trên xe đua với $\gamma=\tfrac12$: ở mỗi bảng $Q_V$ của ví dụ, hai hành động có giá trị khác nhau ở cả hai trạng thái.

Hàm `lookahead` tính cả bảng $Q_V$ cỡ $(n,\lvert\mathcal A\rvert)$ bằng một phép nhân mảng. Phép so sánh `==` giữa hai số thực bằng nhau về lý thuyết có thể sai do làm tròn, và khi đó vòng lặp có thể đổi qua lại giữa hai hành động đồng hạng; `greedy_keep_ties` coi hành động cũ thuộc tập đạt cực đại khi nó kém cực đại không quá dung sai $\tau=10^{-9}$.

```python fold
TIE_TOL = 1e-9


def lookahead(V, P, R, gamma):
    """Bảng Q_V[s, a] theo (4.1), cỡ (n, |A|)."""
    V_plus = np.r_[V, 0.0]
    return (R + gamma * P @ V_plus).T           # (|A|, n, n+1) @ (n+1,) -> (|A|, n) -> (n, |A|)


def greedy_keep_ties(Q, pi_old, tol=TIE_TOL):
    """CẢI-THIỆN-THAM-LAM: giữ hành động cũ khi nó thuộc argmax (trong dung sai tol)."""
    states = np.arange(Q.shape[0])
    keep = Q[states, pi_old] >= Q.max(axis=1) - tol
    return np.where(keep, pi_old, Q.argmax(axis=1))
```

```python fold
def evaluate_policy_exact(pi, P, R, gamma):
    """Giải (I - gamma P_pi) v = r_pi (Thuật toán 03.11), chính sách tất định pi[s]."""
    n = P.shape[1]
    states = np.arange(n)
    P_pi, r_pi = P[pi, states, :n], R[pi, states]   # bỏ cột trạng thái kết thúc
    return np.linalg.solve(np.eye(n) - gamma * P_pi, r_pi)


def policy_iteration(pi_init, P, R, gamma, I_max=50):
    """LẶP-CHÍNH-SÁCH (Thuật toán 04.15): trả (pi, V, nhãn, lịch sử số ô đổi)."""
    pi, history = pi_init.copy(), []
    for i in range(1, I_max + 1):
        V = evaluate_policy_exact(pi, P, R, gamma)                  # đánh giá
        pi_new = greedy_keep_ties(lookahead(V, P, R, gamma), pi)    # cải thiện
        changed = int((pi_new != pi).sum())
        history.append(changed)
        if changed == 0:                                            # kiểm dừng
            return pi, V, "ổn định", history
        if i == I_max:
            return pi, V, "chưa chứng nhận", history
        pi = pi_new
```

Với mảng `P`, `R` của xe đua ở mục 2.3, `policy_iteration(np.array([1, 1]), P, R, 0.5)` trả `pi = [1, 0]` (nhanh ở Mát, chậm ở Nóng), `V = [3.5, 2.5]`, nhãn `"ổn định"` và lịch sử số trạng thái đổi hành động `[2, 1, 0]`, như Ví dụ 04.9.

### 4.4 Dừng hữu hạn và tính tối ưu

Ví dụ 04.9 dừng sau ba vòng ở $\pi_1$, và $\pi_1$ là chính sách tối ưu đã được chứng nhận ở Ví dụ 03.10. Với mọi MDP hữu hạn và mọi chính sách ban đầu, chúng ta cần biết:

- thuật toán có dừng không;
- chính sách trả về có luôn tối ưu không.

::: definition Định nghĩa 04.16 (Chính sách ổn định)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $\pi$ là chính sách tất định.

**Định nghĩa.** $\pi$ là **chính sách ổn định** (stable policy) nếu $Q_{v_\pi}(s,\pi(s))=\max_{a\in\mathcal A(s)}Q_{v_\pi}(s,a)$ với mọi $s\in\mathcal S$.
:::

Với quy tắc phá hòa của `CẢI-THIỆN-THAM-LAM`, $\pi$ ổn định khi và chỉ khi `CẢI-THIỆN-THAM-LAM`$(v_\pi,\pi)=\pi$, tức khi Thuật toán 04.15 trả nhãn "ổn định". Trên xe đua, $\pi_1$ ổn định; luôn chậm không ổn định, vì $Q_{v_{\pi_{\mathrm{ch}}}}(\mathrm M,\mathrm{nh})=3>2$.

::: proposition Mệnh đề 04.17 (Lặp chính sách dừng sau hữu hạn vòng)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; Thuật toán 04.15 với đánh giá chính xác, quy tắc phá hòa giữ hành động cũ và $I_{\max}\ge\prod_{s\in\mathcal S}\lvert\mathcal A(s)\rvert$.

**Kết luận.** Từ mọi chính sách tất định $\pi^{(0)}$, thuật toán trả nhãn "ổn định" sau không quá $\prod_{s}\lvert\mathcal A(s)\rvert$ vòng. Các chính sách $\pi^{(0)},\pi^{(1)},\dots$ của các vòng đôi một khác nhau, và $v_{\pi^{(0)}}\le v_{\pi^{(1)}}\le\cdots$.
:::

::: proof Chứng minh Mệnh đề 04.17
**Lộ trình.** Mỗi vòng chưa dừng làm giá trị tăng chặt ở ít nhất một trạng thái, nên không chính sách nào xuất hiện hai lần, và chỉ có hữu hạn chính sách tất định.

Xét một vòng chưa dừng, với chính sách $\pi$ và $\pi'=$ `CẢI-THIỆN-THAM-LAM`$(v_\pi,\pi)\ne\pi$. Với chính sách tất định, $Q_{v_\pi}(s,\pi(s))=(T_\pi v_\pi)(s)=v_\pi(s)$. Ở mọi trạng thái, $\pi'(s)$ đạt cực đại, nên $Q_{v_\pi}(s,\pi'(s))\ge v_\pi(s)$, tức là (4.2). Ở trạng thái $s$ mà $\pi'(s)\ne\pi(s)$, quy tắc phá hòa chỉ đổi khi $\pi(s)$ không đạt cực đại, nên $Q_{v_\pi}(s,\pi'(s))>v_\pi(s)$. Định lý 04.14 cho $v_{\pi'}\ge v_\pi$ và $v_{\pi'}(s)>v_\pi(s)$, tức $v_{\pi'}\ne v_\pi$.

Giả sử $\pi^{(j)}=\pi^{(i)}$ với $i<j$. Dãy giá trị không giảm, nên $v_{\pi^{(i)}}\le v_{\pi^{(i+1)}}\le v_{\pi^{(j)}}=v_{\pi^{(i)}}$, suy ra $v_{\pi^{(i+1)}}=v_{\pi^{(i)}}$, mâu thuẫn với đoạn trên. Vậy các chính sách đôi một khác nhau. Có đúng $\prod_s\lvert\mathcal A(s)\rvert$ chính sách tất định, nên thuật toán dừng ở nhãn "ổn định" sau không quá chừng ấy vòng. $\square$
:::

Chứng minh dùng quy tắc phá hòa ở câu "chỉ đổi khi $\pi(s)$ không đạt cực đại". Trừ chi phí $c=\tfrac{25}2$ vào mọi phần thưởng của xe đua. Với $\pi_1$, $v(\mathrm M)=-\tfrac{21}2+\tfrac12\nu$ và $v(\mathrm N)=-\tfrac{23}2+\tfrac12\nu$, nên $\nu=\tfrac12(-22+\nu)$, tức $\nu=-22$ và $v_{\pi_1}=(-\tfrac{43}2;-\tfrac{45}2)$; luôn nhanh có cùng giá trị. Ở Nóng, $Q(\mathrm N,\mathrm{ch})=-\tfrac{23}2+\tfrac12(-22)=-\tfrac{45}2=Q(\mathrm N,\mathrm{nh})$; ở Mát, $Q(\mathrm M,\mathrm{ch})=-\tfrac{89}4<-\tfrac{43}2=Q(\mathrm M,\mathrm{nh})$. Cả hai chính sách ổn định. Một quy tắc đổi sang hành động khác khi hòa cho dãy $\pi_1\to$ luôn nhanh $\to\pi_1\to\cdots$, không bao giờ dừng.

![Mặt phẳng với trục ngang v của Mát, trục dọc v của Nóng, bốn chấm cho bốn chính sách tất định. Mũi tên vòng 1 đi từ luôn nhanh tới luôn chậm, vòng 2 từ luôn chậm tới pi 1, cả hai đi lên và sang phải; pi 1 có thẻ ổn định.](img/lec-04/policy-lattice-path-deck.svg)

Mỗi chấm của hình là giá trị $(v_\pi(\mathrm M);v_\pi(\mathrm N))$ của một chính sách tất định; hai mũi tên là vết chạy của Ví dụ 04.9. Mỗi mũi tên đi lên và sang phải, tức giá trị tăng ở cả hai trạng thái; Mệnh đề 04.17 chỉ bảo đảm giá trị không giảm và tăng chặt ở ít nhất một trạng thái.

::: theorem Định lý 04.18 (Chính sách ổn định là tối ưu)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$.

**Kết luận.** (a) Nếu $\pi$ tất định và ổn định, thì $v_\pi$ thỏa phương trình Bellman tối ưu
$$
v_\pi(s)=\max_{a\in\mathcal A(s)}Q_{v_\pi}(s,a),\qquad s\in\mathcal S .
\tag{4.3}
$$

(b) Mọi chính sách ổn định là tối ưu, và $v_\pi=v_*$.

(c) Phương trình Bellman tối ưu có nghiệm, nghiệm đó là $v_*$, và có một chính sách tất định tối ưu.
:::

::: proof Chứng minh Định lý 04.18
(a) Ổn định cho $\max_aQ_{v_\pi}(s,a)=Q_{v_\pi}(s,\pi(s))$, và $Q_{v_\pi}(s,\pi(s))=(T_\pi v_\pi)(s)=v_\pi(s)$ theo (2.2). Ghép hai đẳng thức được (4.3).

(b) Theo (4.1), vế phải của (4.3) là vế phải của phương trình Bellman tối ưu ở Định lý 03.17 với $v=v_\pi$. Ổn định cũng nói rằng $\pi$ chọn hành động đạt cực đại, nên $\pi$ tham lam theo $v_\pi$. Định lý 03.17(c) cho $v_\pi=v_*$ và $\pi$ tối ưu.

(c) Mọi $\mathcal A(s)$ khác rỗng, nên có ít nhất một chính sách tất định $\pi^{(0)}$. Mệnh đề 04.17 cho một chính sách tất định ổn định $\pi$ từ $\pi^{(0)}$; (a) và (b) cho $v_\pi=v_*$ là nghiệm của (4.3), và $\pi$ tất định tối ưu. Theo Định lý 03.17(c), phương trình có nhiều nhất một nghiệm. $\square$
:::

Định nghĩa 03.14 lấy $v_*$ là cận trên đúng, có thể không đạt được; Mệnh đề 04.17 dựng một chính sách cụ thể, và Định lý 03.17 chứng minh chính sách đó đạt cận trên ở mọi trạng thái. Tập $\Pi$ chứa cả chính sách ngẫu nhiên, nhưng phần (c) cho thấy một chính sách tất định là đủ. Đọc thêm của Bài 03 dẫn sự tồn tại nghiệm của (6.1) từ tính co của toán tử tối ưu; phần (c) chứng minh điều đó bằng Định lý 03.10, 03.17, 04.14 và số hữu hạn các chính sách tất định.

::: remark Nhận xét 04.19 (Chi phí mỗi vòng và đánh giá gần đúng)
- **Chi phí.** Đánh giá bằng Thuật toán 04.8 thay phép giải hệ bằng $k$ lượt quét $O(n^2m)$. Chặn
 $\prod_s\lvert\mathcal A(s)\rvert$ của Mệnh đề 04.17 tăng theo hàm mũ của $n$, nhưng trên các ví dụ của chương số vòng nhỏ hơn rất nhiều: ba vòng trên xe đua; sáu vòng trên CartPole rời rạc hóa (Tình huống 04.1), một mô hình có $2^{324}$ chính sách tất định.
- **Đánh giá gần đúng.** Mệnh đề 04.17 và Định lý 04.18 phát biểu cho đánh giá chính xác. Nếu `ĐÁNH-GIÁ` là Thuật toán 04.8 với ngưỡng $\eta>0$, bảng $V$ chỉ gần $v_\pi$; khi đó nhãn "ổn định" mất tính chứng nhận tối ưu, và Mệnh đề 04.17 không còn bảo đảm thuật toán dừng.
:::

**Câu hỏi tự kiểm tra.**

1. Tính $Q_{v_{\pi_2}}$ trên xe đua, $\gamma=\tfrac12$, với $\pi_2$ chậm ở Mát, nhanh ở Nóng và $v_{\pi_2}=(2;-10)$. Chính sách tham lam là chính sách nào, và Định lý 04.14 cho chặn dưới nào cho giá trị của nó?
2. Với $\gamma=0{,}9$, $v_{\pi_1}=(15{,}5;14{,}5)$. $\pi_1$ có ổn định không?
3. Chứng minh Định lý 04.18(c) dùng Mệnh đề 04.17. Nếu bỏ quy tắc phá hòa, phần nào của chứng minh hỏng?

::: solution Lời giải câu hỏi tự kiểm tra
1. $\nu=\tfrac12\cdot2+\tfrac12\cdot(-10)=-4$. $Q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot2=2$, $Q(\mathrm M,\mathrm{nh})=2+\tfrac12(-4)=0$, $Q(\mathrm N,\mathrm{ch})=1+\tfrac12(-4)=-1$, $Q(\mathrm N,\mathrm{nh})=-10$. Tham lam là luôn chậm; $d=(2-2;\ -1-(-10))=(0;9)$, nên $v_{\pi_{\mathrm{ch}}}\ge(2;-1)$. Thật vậy, $v_{\pi_{\mathrm{ch}}}=(2;2)$.
2. $\nu=\tfrac12\cdot15{,}5+\tfrac12\cdot14{,}5=15$.
 $Q(\mathrm M,\mathrm{ch})=1+0{,}9\cdot15{,}5=14{,}95$, $Q(\mathrm M,\mathrm{nh})=2+0{,}9\cdot15=15{,}5$, $Q(\mathrm N,\mathrm{ch})=1+0{,}9\cdot15=14{,}5$, $Q(\mathrm N,\mathrm{nh})=-10$. $\pi_1$ đạt cực đại ở cả hai trạng thái, nên ổn định và tối ưu với $\gamma=0{,}9$.
3. Bước "mỗi vòng chưa dừng tăng chặt giá trị ở một trạng thái". Không có quy tắc phá hòa, thuật toán có thể đổi giữa hai hành động đồng hạng; khi đó $v_{\pi'}=v_\pi$, một chính sách có thể lặp lại, và vòng lặp có thể không dừng, như ví dụ chi phí $c=\tfrac{25}2$.
:::

Mỗi vòng của lặp chính sách đánh giá chính sách hiện có đến hội tụ rồi mới cải thiện, kể cả khi bảng đang lặp đã đủ để chọn chính sách tiếp theo.

<!-- note-topic-id: lec-04-topic-07 -->
## 5. Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ

Chúng ta tìm cách cải thiện sau mỗi lượt quét và chứng minh cách đó vẫn hội tụ về $v_*$.

### 5.1 Gộp cải thiện vào lượt quét: toán tử Bellman tối ưu

Ở vòng 2 của Ví dụ 04.9, lặp $V\leftarrow T_{\pi_{\mathrm{ch}}}V$ từ $V_0=v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$ cần $9$ lượt để sai số tới $v_{\pi_{\mathrm{ch}}}=(2;2)$ dưới $0{,}01$. Chính sách tham lam theo bảng $V_k$ đã là $\pi_1$ từ $k=1$, và không đổi ở tám lượt còn lại.

![Sai số theo thang log khi đánh giá luôn chậm từ giá trị của luôn nhanh, lượt 0 đến 9, cắt vạch 0,01 ở lượt 9. Hàng dưới ghi chính sách tham lam theo bảng: luôn chậm ở lượt 0, pi 1 từ lượt 1, trong một ô tô màu.](img/lec-04/pi-vs-vi-sweeps-deck.svg)

Hình đặt đường sai số và hàng chính sách tham lam trên cùng trục lượt. Ý tưởng là cải thiện ngay trong lượt quét, thay kỳ vọng theo $\pi$ ở (2.1) bằng cực đại theo hành động.
 Lượt thứ nhất từ $v_{\pi_{\mathrm{nh}}}$ ở Mát khi đó là
$$
V(\mathrm M)\leftarrow\max\bigl\{Q_V(\mathrm M,\mathrm{ch}),\,Q_V(\mathrm M,\mathrm{nh})\bigr\}=\max\bigl\{\tfrac23,\,-\tfrac23\bigr\}=\tfrac23,
$$
với hai giá trị nhìn trước của Ví dụ 04.8.

::: definition Định nghĩa 04.20 (Toán tử Bellman tối ưu, phần dư tối ưu)
**Giả thiết.** Như Định nghĩa 04.13.

**Định nghĩa.** **Toán tử Bellman tối ưu** (Bellman optimality operator) là ánh xạ $T_*:\mathbb R^n\to\mathbb R^n$,
$$
(T_*V)(s)=\underbrace{\max_{a\in\mathcal A(s)}}_{\text{(1)}}\ \underbrace{Q_V(s,a)}_{\text{(2)}},\qquad s\in\mathcal S ,
\tag{5.1}
$$
và **phần dư Bellman tối ưu** của $V$ là $\Delta_*(V)=\lVert T_*V-V\rVert_\infty$.
:::

Thành phần (1) chọn hành động tốt nhất ở bước đầu; thành phần (2) là giá trị nhìn trước (4.1) của hành động đó theo bảng $V$. Phương trình (4.3) viết gọn thành $V=T_*V$, và theo Định lý 04.18(c), $v_*$ là một điểm bất động của $T_*$.

Phép cực đại không tuyến tính, nên chứng minh tính co của $T_\pi$ qua ma trận $P_\pi$ không dùng lại được; bước đó được thay bằng một bất đẳng thức về hai cực đại.

![Hai hàm f và g trên bốn hành động, mỗi hành động một đoạn nối hai giá trị; đoạn dài nhất được tô màu. Hai vạch ngang ở mức max f và max g; ngoặc bên phải ghi khoảng cách giữa hai vạch không vượt đoạn dài nhất.](img/lec-04/max-gap-deck.svg)

Hình cho hai hàm đạt cực đại ở hai hành động khác nhau. Khoảng cách giữa hai vạch cực đại vẫn không vượt đoạn dài nhất, vì từ vạch $\max f$ đi xuống theo đoạn ở $a_2$ ta gặp $g(a_2)\le\max g$.

::: proposition Mệnh đề 04.21 (Tính co của $T_*$)
**Giả thiết.** (a) $f,g$ là hai hàm trên một tập hữu hạn $\mathcal A$. (b), (c): MDP hữu hạn; $U,V\in\mathbb R^n$.

**Kết luận.** (a) $\lvert\max_af(a)-\max_ag(a)\rvert\le\max_a\lvert f(a)-g(a)\rvert$.

(b) Với $\gamma\ge0$, nếu $U\le V$ thì $T_*U\le T_*V$.

(c) Với $0\le\gamma<1$, $\lVert T_*U-T_*V\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$.
:::

::: proof Chứng minh Mệnh đề 04.21
(a) Gọi $a^\star$ là một hành động đạt $\max f$. Khi đó
$$
\max_af(a)-\max_ag(a)\le f(a^\star)-g(a^\star)\le\max_a\lvert f(a)-g(a)\rvert .
$$
Đổi vai $f$ và $g$ cho bất đẳng thức theo chiều ngược lại.

(b) Nếu $U\le V$, mọi số hạng $p(s',r\mid s,a)\gamma U(s')$ của (4.1) không vượt số hạng tương ứng với $V$, nên $Q_U(s,a)\le Q_V(s,a)$ với mọi $(s,a)$; lấy cực đại hai vế.

(c) Áp dụng (a) với $f=Q_U(s,\cdot)$, $g=Q_V(s,\cdot)$. Phần thưởng triệt tiêu trong hiệu:
$$
\begin{aligned}
\lvert(T_*U)(s)-(T_*V)(s)\rvert&\le\max_a\bigl\lvert Q_U(s,a)-Q_V(s,a)\bigr\rvert\\
&=\gamma\max_a\Bigl\lvert\sum_{s',r}p(s',r\mid s,a)\bigl(U(s')-V(s')\bigr)\Bigr\rvert\\
&\le\gamma\lVert U-V\rVert_\infty ,
\end{aligned}
$$
vì tổng xác suất trên các trạng thái không kết thúc không vượt quá $1$ và hiệu bằng $0$ ở trạng thái kết thúc. Lấy cực đại theo $s$. $\square$
:::

### 5.2 Thuật toán lặp giá trị

**Lặp giá trị** (value iteration) lặp $V\leftarrow T_*V$ và trích chính sách tham lam theo bảng cuối. So với Thuật toán 04.8, chỉ dòng quét đổi: phép cực đại thay kỳ vọng theo $\pi$.

::: algorithm Thuật toán 04.22 (Lặp giá trị, LẶP-GIÁ-TRỊ)
**Đầu vào.** MDP hữu hạn với hàm động lực $p$; $0\le\gamma<1$; bảng khởi tạo $V_0$, mặc định $0$; ngưỡng $\eta=(1-\gamma)\varepsilon$; ngân sách $K$.

**Đầu ra.** Bảng $V$, chính sách tham lam $\pi_V$ theo $V$, phần dư $\Delta=\Delta_*(V)$, số lượt $k$ và một nhãn dừng.

`LẶP-GIÁ-TRỊ`$(p,\gamma,V_0,\eta,K)$
1. $V\leftarrow V_0$; $k\leftarrow0$.
2. **Nhìn trước:** $Q(s,a)\leftarrow Q_V(s,a)$ theo (4.1) cho mọi cặp, từ cùng bảng $V$.
3. **Cực đại:** $W(s)\leftarrow\max_aQ(s,a)$; $\pi_V(s)\leftarrow$ một hành động đạt cực đại, hành động có chỉ số nhỏ nhất khi hòa.
4. **Kiểm dừng:** $\Delta\leftarrow\lVert W-V\rVert_\infty$; nếu $\Delta\le\eta$, trả $(V,\pi_V,\Delta,k)$ với nhãn "đạt ngưỡng"; nếu $k=K$, trả $(V,\pi_V,\Delta,k)$ với nhãn "hết ngân sách, chưa đạt ngưỡng".
5. $V\leftarrow W$; $k\leftarrow k+1$; quay lại dòng 2.

**Chi phí mỗi lượt.** $O(n^2m)$, như một lượt của Thuật toán 04.8 cộng phép cực đại.
:::

Bảng trả về, chính sách trích và phần dư cùng tính từ một bảng $V$.

::: example Ví dụ 04.10 (LẶP-GIÁ-TRỊ từ giá trị của luôn nhanh)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $V_0=v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$; $v_*=v_{\pi_1}=(\tfrac72;\tfrac52)$. Với $\nu=\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N)$ của bảng hiện tại, $Q_V=(1+\tfrac12V(\mathrm M);\ 2+\tfrac12\nu;\ 1+\tfrac12\nu;\ -10)$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$.

**Lượt 1.** $\nu=-\tfrac{16}3$:
$$
\begin{aligned}
V_1(\mathrm M)&=\max\bigl\{1+\tfrac12\cdot(-\tfrac23),\ 2+\tfrac12\cdot(-\tfrac{16}3)\bigr\}=\max\{\tfrac23,-\tfrac23\}=\tfrac23,\\
V_1(\mathrm N)&=\max\bigl\{1+\tfrac12\cdot(-\tfrac{16}3),\ -10\bigr\}=\max\{-\tfrac53,-10\}=-\tfrac53.
\end{aligned}
$$

**Lượt 2.** $\nu=\tfrac12\cdot\tfrac23+\tfrac12\cdot(-\tfrac53)=-\tfrac12$:
$$
\begin{aligned}
V_2(\mathrm M)&=\max\bigl\{1+\tfrac12\cdot\tfrac23,\ 2+\tfrac12\cdot(-\tfrac12)\bigr\}=\max\{\tfrac43,\tfrac74\}=\tfrac74,\\
V_2(\mathrm N)&=\max\bigl\{1+\tfrac12\cdot(-\tfrac12),\ -10\bigr\}=\tfrac34.
\end{aligned}
$$

**Vết chạy.** Cột "tham lam" là $\pi_{V_k}$, gồm các hành động đạt cực đại khi tính $V_{k+1}$.

| $k$ | $V_k$ | tham lam | $\Delta_*(V_k)$ | chặn $2\Delta_*(V_k)$ | sai số $\lVert V_k-v_*\rVert_\infty$ |
|---:|---|---|---:|---:|---:|
| $0$ | $(-\tfrac23;-10)$ | luôn chậm | $\tfrac{25}3$ | $\tfrac{50}3$ | $\tfrac{25}2$ |
| $1$ | $(\tfrac23;-\tfrac53)$ | $\pi_1$ | $\tfrac{29}{12}$ | $\tfrac{29}6$ | $\tfrac{25}6$ |
| $2$ | $(\tfrac74;\tfrac34)$ | $\pi_1$ | $\tfrac78$ | $\tfrac74$ | $\tfrac74$ |
| $3$ | $(\tfrac{21}8;\tfrac{13}8)$ | $\pi_1$ | $\tfrac7{16}$ | $\tfrac78$ | $\tfrac78$ |

**Diễn giải.** Ở lượt 1, phép cực đại chọn chậm ở cả hai trạng thái, nên $V_1$ trùng bảng sau một lượt đánh giá luôn chậm. Từ lượt 2, phép cực đại chọn hành động của $\pi_1$, và từ $k=2$, sai số giảm một nửa mỗi lượt.
 Sai số dưới $10^{-3}$ sau $13$ lượt.
:::

```python fold
def value_iteration(P, R, gamma, eta, K, V0=None):
    """LẶP-GIÁ-TRỊ (Thuật toán 04.22): trả (V, pi_V, Delta, k, nhãn, các phần dư)."""
    V, k, deltas = (np.zeros(P.shape[1]) if V0 is None else V0.copy()), 0, []
    while True:
        Q = lookahead(V, P, R, gamma)           # nhìn trước: Q_V, cỡ (n, |A|)
        W, pi_V = Q.max(axis=1), Q.argmax(axis=1)   # cực đại; argmax chọn chỉ số nhỏ nhất khi hòa
        delta = np.abs(W - V).max()             # Delta_*(V)
        deltas.append(delta)
        if delta <= eta:
            return V, pi_V, delta, k, "đạt ngưỡng", np.array(deltas)
        if k == K:
            return V, pi_V, delta, k, "hết ngân sách, chưa đạt ngưỡng", np.array(deltas)
        V, k = W, k + 1
```

Trên xe đua, `value_iteration(P, R, 0.5, eta=0.005, K=100, V0=np.array([-2/3, -10.0]))` trả nhãn `"đạt ngưỡng"` và `pi_V = [1, 0]`, tức $\pi_1$.

::: corollary Hệ quả 04.23 (Hội tụ của lặp giá trị)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $V_0\in\mathbb R^n$ bất kỳ và $V_{k+1}=T_*V_k$.

**Kết luận.** (a) $v_*$ là điểm bất động duy nhất của $T_*$.

(b) $\lVert V_k-v_*\rVert_\infty\le\gamma^k\lVert V_0-v_*\rVert_\infty$ với mọi $k\ge0$.

(c) Với mọi $V\in\mathbb R^n$, $\lVert V-v_*\rVert_\infty\le\Delta_*(V)/(1-\gamma)$; do đó nhãn "đạt ngưỡng" của Thuật toán 04.22 với $\eta=(1-\gamma)\varepsilon$ bảo đảm $\lVert V-v_*\rVert_\infty\le\varepsilon$.
:::

::: proof Chứng minh Hệ quả 04.23
(a) Theo Định lý 04.18(c), $v_*=T_*v_*$. Hai điểm bất động $X$, $Y$ thỏa $\lVert X-Y\rVert_\infty\le\gamma\lVert X-Y\rVert_\infty$ theo Mệnh đề 04.21(c), nên trùng nhau. Cách thứ hai: Định lý 04.4 cho $T_*$ đúng một điểm bất động, và Định lý 03.17(c) cho điểm bất động đó bằng $v_*$.

(b), (c) Lặp lại chứng minh của Hệ quả 04.5 và Hệ quả 04.7(a), (c), với $T_*$, $v_*$ và Mệnh đề 04.21(c) thay cho $T_\pi$, $v_\pi$ và Mệnh đề 04.3(b). $\square$
:::

Thế số ở $V_1$ của Ví dụ 04.10: $\Delta_*(V_1)=\tfrac{29}{12}$, nên (c) cho $\lVert V_1-v_*\rVert_\infty\le\tfrac{29}6\approx4{,}83$, và sai số thật là $\tfrac{25}6\approx4{,}17$.

<!-- note-topic-id: lec-04-topic-08 -->
### 5.3 Lặp chính sách tổng quát

Lặp chính sách và lặp giá trị tìm cùng một chính sách tối ưu, với hai cách chia công việc khác nhau.

::: remark Nhận xét 04.24 (So sánh lặp chính sách và lặp giá trị)
| Tiêu chí | Lặp chính sách (Thuật toán 04.15) | Lặp giá trị (Thuật toán 04.22) |
|---|---|---|
| Một vòng | một lần đánh giá chính xác, khoảng $\tfrac23n^3$, cộng một lần cải thiện $O(n^2m)$ | một lượt quét $O(n^2m)$ |
| Dừng | sau hữu hạn vòng, nhãn "ổn định" (Mệnh đề 04.17) | khi $\Delta_*(V)\le\eta$, nhãn "đạt ngưỡng" |
| Bảo đảm khi dừng | chính sách trả về tối ưu (Định lý 04.18) | $\lVert V-v_*\rVert_\infty\le\varepsilon$ (Hệ quả 04.23(c)) |
| Xe đua, $\gamma=\tfrac12$ | ba lần đánh giá từ luôn nhanh | $13$ lượt tới sai số dưới $10^{-3}$ từ $v_{\pi_{\mathrm{nh}}}$ |
| CartPole rời rạc hóa, $\gamma=0{,}99$ | $6$ vòng | $736$ lượt; công thức số lượt của Nhận xét 04.9, với $\Delta_*$ và $\Delta_*(V_0)=1$, cho $917$ |

Số liệu CartPole lấy từ một lần chạy đã nhúng trong notebook thực hành (mục 6.6, 7.2 và 7.4). Phương pháp nào ít phép tính hơn phụ thuộc $n$, $\gamma$ và cách đánh giá; một vòng của lặp chính sách đắt hơn một lượt của lặp giá trị.
:::

Trong khung chung của hai thuật toán, chỗ khác là lượng đánh giá trước mỗi lần cải thiện: đánh giá đến hội tụ, hoặc đúng một lượt quét. Mọi mức ở giữa đều cho một thuật toán.

::: definition Định nghĩa 04.25 (Lặp chính sách tổng quát)
**Định nghĩa.** **Lặp chính sách tổng quát** (generalized policy iteration, GPI) là mọi quy trình duy trì một cặp $(\pi,V)$ và xen kẽ hai loại bước:
- **đánh giá:** đưa $V$ lại gần $v_\pi$, bằng một hay nhiều lượt cập nhật $T_\pi$ ở một số trạng thái;
- **cải thiện:** đặt $\pi$ thành chính sách tham lam theo $V$ ở một số trạng thái.
:::

![Vòng hai mũi tên giữa pi và V: đánh giá đưa V về v pi, cải thiện đặt pi tham lam theo V. Bên phải, trục lượng đánh giá mỗi vòng với ba điểm: một lượt, lặp giá trị; l lượt, lặp chính sách cải biên; đến hội tụ, lặp chính sách.](img/lec-04/gpi-loop-deck.svg)

Trục bên phải của hình đặt ba thuật toán theo lượng đánh giá mỗi vòng. Lặp chính sách ở đầu phải. Lặp giá trị ở đầu trái, vì một lượt $T_*$ bằng một lần cải thiện tham lam theo $V$ rồi một lượt $T_\pi$ với chính sách vừa chọn. Ở giữa là **lặp chính sách cải biên** (modified policy iteration): mỗi vòng chọn $\pi$ tham lam theo $V$ rồi chạy $\ell$ lượt $V\leftarrow T_\pi V$.

<!-- note-topic-id: lec-04-topic-09 -->
### 5.4 Quy hoạch động bất đồng bộ

Mỗi lượt quét của các thuật toán trên cập nhật mọi trạng thái đúng một lần; trên CartPole rời rạc hóa, lặp giá trị cần $736$ lượt như vậy, mỗi lượt cập nhật cả $324$ ô. **Quy hoạch động bất đồng bộ** (asynchronous dynamic programming) bỏ yêu cầu đó: mỗi bước chỉ cập nhật một trạng thái do một **lịch cập nhật** (update schedule) chọn.

::: algorithm Thuật toán 04.26 (Quy hoạch động bất đồng bộ)
**Đầu vào.** MDP hữu hạn; $0\le\gamma<1$; toán tử $T$ là $T_*$ hoặc $T_\pi$; bảng $V_0$; lịch $\sigma_0,\sigma_1,\dots$ với mỗi $\sigma_t\in\mathcal S$; số bước $L$.

**Đầu ra.** Bảng $V_L$.

1. Với $t=0,1,\dots,L-1$: $V_{t+1}(\sigma_t)\leftarrow(TV_t)(\sigma_t)$, và $V_{t+1}(s)\leftarrow V_t(s)$ với mọi $s\ne\sigma_t$.
2. Trả $V_L$.

**Chi phí mỗi bước.** $O(nm)$ với mô hình đặc: một giá trị nhìn trước cho mỗi hành động của $\sigma_t$.
:::

Lịch $s_{(1)},\dots,s_{(n)}$ lặp lại vô hạn lần cho đúng cập nhật tại chỗ (Thuật toán 04.10); lịch có thể bỏ qua hay lặp lại trạng thái theo bất kỳ quy luật nào.

::: theorem Định lý 04.27 (Hội tụ của quy hoạch động bất đồng bộ)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $T=T_*$ với $\bar v=v_*$, hoặc $T=T_\pi$ với $\bar v=v_\pi$; mỗi trạng thái $s\in\mathcal S$ xuất hiện vô hạn lần trong lịch $(\sigma_t)$.

**Kết luận.** Từ mọi $V_0$, $V_t\to\bar v$ khi $t\to\infty$.
:::

::: proof Chứng minh Định lý 04.27
**Lộ trình.** Chia lịch thành các khối, mỗi khối cập nhật mọi trạng thái ít nhất một lần; sai số lớn nhất không tăng ở từng bước và giảm ít nhất $\gamma$ lần sau mỗi khối.

(a) Một bước không làm tăng sai số. Đặt $e_t=\lVert V_t-\bar v\rVert_\infty$. Vì $\bar v=T\bar v$ và $T$ co với hệ số $\gamma$ (Mệnh đề 04.3(b), 04.21(c)),
$$
\lvert V_{t+1}(\sigma_t)-\bar v(\sigma_t)\rvert=\lvert(TV_t)(\sigma_t)-(T\bar v)(\sigma_t)\rvert\le\gamma e_t .
$$
Các thành phần khác không đổi, nên $e_{t+1}\le e_t$.

(b) Một khối giảm sai số $\gamma$ lần. Đặt $t_0=0$ và $t_{j+1}$ là thời điểm nhỏ nhất sau $t_j$ mà mọi trạng thái đã xuất hiện ít nhất một lần trong $\sigma_{t_j},\dots,\sigma_{t_{j+1}-1}$; $t_{j+1}$ hữu hạn vì mỗi trạng thái xuất hiện vô hạn lần. Lần cập nhật cuối của trạng thái $s$ trong khối, tại bước $t$, cho $\lvert V_{t+1}(s)-\bar v(s)\rvert\le\gamma e_t\le\gamma e_{t_j}$ theo (a), và thành phần đó không đổi đến hết khối. Do đó $e_{t_{j+1}}\le\gamma e_{t_j}$.

(c) Kết hợp. Theo (b), $e_{t_j}\le\gamma^je_0\to0$; theo (a), $e_t\le e_{t_j}$ với mọi $t\ge t_j$. Vậy $e_t\to0$. $\square$
:::

Chứng minh chỉ dùng hai tính chất của $T$: co với hệ số $\gamma$ và có điểm bất động $\bar v$. Bỏ giả thiết "vô hạn lần" thì giới hạn có thể sai.

::: example Ví dụ 04.11 (Lịch bỏ sót Nóng)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $T=T_*$, $V_0=(0;0)$; lịch chỉ chọn Mát ở mọi bước, nên $V(\mathrm N)=0$ suốt quá trình; $v_*(\mathrm M)=\tfrac72$.

**Cập nhật ở Mát.** Với $V(\mathrm N)=0$,
$$
V(\mathrm M)\leftarrow\max\bigl\{1+\tfrac12V(\mathrm M),\ 2+\tfrac12\bigl(\tfrac12V(\mathrm M)+\tfrac12\cdot0\bigr)\bigr\}=\max\bigl\{1+\tfrac12V(\mathrm M),\ 2+\tfrac14V(\mathrm M)\bigr\}.
$$

**Dãy giá trị.** $0,\ 2,\ \tfrac52,\ \tfrac{21}8,\ \tfrac{85}{32},\ \tfrac{341}{128},\dots$; nhánh nhanh đạt cực đại ở mọi bước.

**Giới hạn.** Dãy tiến tới nghiệm của $V=2+\tfrac14V$, tức $\tfrac83$. Tại $\tfrac83$, nhánh chậm cho $1+\tfrac12\cdot\tfrac83=\tfrac73<\tfrac83$.

**Diễn giải.** $V(\mathrm M)\to\tfrac83\ne\tfrac72$: giá trị ở Mát hội tụ, nhưng về một số sai, vì nó dùng mãi giá trị sai $V(\mathrm N)=0$.
:::

![V của Mát theo bước khi lịch chỉ cập nhật Mát và V của Nóng giữ bằng 0: đường tăng tới vạch 8/3; vạch đứt ở trên là v sao của Mát bằng 7/2, khoảng thiếu 5/6 được tô màu.](img/lec-04/async-skip-deck.svg)

Khoảng tô màu của hình, $\tfrac72-\tfrac83=\tfrac56$, là phần giá trị ở Mát còn thiếu vì Nóng không bao giờ được cập nhật.

::: remark Nhận xét 04.28 (Chọn lịch cập nhật)
- Định lý 04.27 cho phép chọn lịch theo bài toán: cập nhật trước các trạng thái có phần dư lớn, hoặc chỉ các trạng thái mà tác tử gặp khi tương tác, miễn mọi trạng thái vẫn được cập nhật vô hạn lần.
- Lịch không làm giảm số trạng thái phải lưu. Số trạng thái của một lưới rời rạc hóa tăng theo hàm mũ của số biến trạng thái: CartPole có bốn biến, chia thành $3\cdot3\cdot6\cdot6=324$ ô; chia mỗi biến thành $10$ khoảng cho $10^4$ ô. Hiện tượng này gọi là **lời nguyền số chiều** (curse of dimensionality).
:::

**Câu hỏi tự kiểm tra.**

1. Từ $V_2=(\tfrac74;\tfrac34)$ của Ví dụ 04.10, tính $V_3=T_*V_2$ và hành động đạt cực đại ở mỗi trạng thái.
2. Trên xe đua với $T=T_*$ và $V_0=(0;0)$, một lịch chọn Mát ở $100$ bước đầu, sau đó chỉ chọn Nóng. Giả thiết nào của Định lý 04.27 hỏng? $V(\mathrm M)$ và $V(\mathrm N)$ tiến tới đâu?
3. Vì sao lặp giá trị từ $V_0=(0;0)$ trên xe đua cho đúng dãy bảng của đánh giá $\pi_1$?

::: solution Lời giải câu hỏi tự kiểm tra
1. $\nu=\tfrac12\cdot\tfrac74+\tfrac12\cdot\tfrac34=\tfrac54$. $V_3(\mathrm M)=\max\{1+\tfrac12\cdot\tfrac74,\ 2+\tfrac12\cdot\tfrac54\}=\max\{\tfrac{15}8,\tfrac{21}8\}=\tfrac{21}8$, đạt ở nhanh; $V_3(\mathrm N)=\max\{1+\tfrac58,\ -10\}=\tfrac{13}8$, đạt ở chậm. Đó là hàng $k=3$ của Ví dụ 04.10.
2. Mát chỉ xuất hiện hữu hạn lần, nên giả thiết "mỗi trạng thái xuất hiện vô hạn lần" hỏng. Trong $100$ bước đầu, $V(\mathrm N)=0$, và dãy của Ví dụ 04.11 cho $V(\mathrm M)=\tfrac83\bigl(1-4^{-100}\bigr)\approx\tfrac83$; sau đó $V(\mathrm M)$ giữ nguyên. Ở Nóng, $V(\mathrm N)\leftarrow\max\{1+\tfrac14V(\mathrm M)+\tfrac14V(\mathrm N),\ -10\}\approx\tfrac53+\tfrac14V(\mathrm N)$, nên $V(\mathrm N)$ tiến tới khoảng $\tfrac{20}9$. Cả hai giới hạn khác $v_*=(\tfrac72;\tfrac52)$.
3. Lượt đầu cho $\max\{1,2\}=2$ ở Mát và $\max\{1,-10\}=1$ ở Nóng, đạt ở hành động của $\pi_1$. Từ $k=1$, $V_k=v_*-\kappa_k(1;1)$ với $\kappa_k=\tfrac3{2^k}$, nên ba giá trị nhìn trước của các cặp không dẫn tới Quá nhiệt bằng giá trị tương ứng của $Q_{v_*}=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ trừ cùng một số $\tfrac12\kappa_k$, còn $Q(\mathrm N,\mathrm{nh})=-10$. Thứ tự hai hành động ở Mát giữ nguyên, và ở Nóng $\tfrac52-\tfrac12\kappa_k>-10$. Cực đại luôn đạt ở $\pi_1(s)$, nên $(T_*V_k)(s)=(T_{\pi_1}V_k)(s)$ ở mọi lượt.
:::

Với CartPole, $p$ là một mô hình $324$ ô ước lượng từ mẫu, không phải hệ vật lý liên tục, nên các bảo đảm của chương thuộc về mô hình đó.

<!-- note-topic-id: lec-04-topic-10 -->
## Tình huống áp dụng và ứng dụng

::: application Tình huống 04.1 (Lặp chính sách và lặp giá trị trên CartPole rời rạc hóa)
**Bài toán và mô hình.** Môi trường `CartPole-v1` của notebook thực hành: trạng thái vật lý $(x,\dot x,\theta,\dot\theta)$ gồm vị trí, vận tốc của xe, góc và vận tốc góc của cột; hai hành động đẩy trái, đẩy phải; phần thưởng $+1$ mỗi bước; lượt kết thúc khi $\lvert\theta\rvert>12^\circ$ hoặc $\lvert x\rvert>2{,}4$, và bị cắt ở $500$ bước. Notebook chia $x$, $\dot x$ thành $3$ khoảng và $\theta$, $\dot\theta$ thành $6$ khoảng, được $324$ ô; $\hat p(s'\mid s,a)$ được ước lượng từ $200$ mẫu đều trong ô cho mỗi cặp ô–hành động, mỗi mẫu mô phỏng một bước, $\hat r=1$, $\gamma=0{,}99$. Mọi thuật toán của chương chạy trên MDP hữu hạn $(\hat p,\hat r)$ này.

**Áp dụng.** Lặp chính sách xuất phát từ chính sách $\pi_{\mathrm{goc}}$ theo dấu góc, đẩy phải khi $\theta\ge0$ và đẩy trái khi $\theta<0$. Thuật toán 04.15 dừng với nhãn "ổn định" sau $6$ vòng; Thuật toán 04.22 với $\eta=10^{-4}$ dừng với nhãn "đạt ngưỡng" sau $736$ lượt, và chính sách trích trùng chính sách của lặp chính sách ở cả $324$ ô. Theo Định lý 04.18, chính sách đó tối ưu cho MDP $(\hat p,\hat r)$.

**Kết quả trong môi trường liên tục.** Trên cùng $100$ lượt đánh giá, chính sách tìm được giữ cột trung bình $343{,}4$ bước, sai số chuẩn (standard error, SE) $9{,}2$, so với $43{,}6$ bước của $\pi_{\mathrm{goc}}$ và $22{,}5$ của chính sách ngẫu nhiên đều. Ghép hai chính sách theo cùng hạt giống của từng lượt, hiệu trung bình so với $\pi_{\mathrm{goc}}$ là $299{,}8\pm18{,}0$, với $18{,}0=1{,}96$ SE (một lần chạy đã nhúng trong notebook, mục 8).

**Diễn giải.** Trên lát cắt $36$ ô với $x$, $\dot x$ ở khoảng giữa, chính sách tìm được khác $\pi_{\mathrm{goc}}$ ở $14$ ô; hành động ở đó đổi theo $\dot\theta$, biến mà $\pi_{\mathrm{goc}}$ không đọc (notebook, mục 7.6).
:::

![Cột số ô đổi hành động ở sáu vòng lặp chính sách trên CartPole rời rạc hóa: 173, 87, 23, 10, 1, 0; vòng cuối có thẻ ổn định.](img/lec-04/pi-changes-cartpole-deck.svg)

Hình cho số ô đổi hành động qua sáu vòng của Tình huống 04.1. Vòng đầu đổi hơn một nửa số ô; vòng 6 không đổi ô nào, và đó là phép kiểm "ổn định" của Thuật toán 04.15.

::: application Tình huống 04.2 (Mô hình gộp $324$ ô và CartPole liên tục)
**Dữ kiện.** MDP $324$ ô và chính sách tối ưu của nó ở Tình huống 04.1; $100$ lượt trong `CartPole-v1`.

**Giả thiết bị vi phạm.** Các thuật toán của chương cần mô hình đúng của một MDP. Với quá trình thật trên các ô, ba giả thiết sau bị vi phạm:
- tính Markov của biểu diễn ô (Định nghĩa 02.4): ô kế phụ thuộc vị trí bên trong ô hiện tại, và dãy ô đã đi qua mang thông tin về vị trí đó, nên xác suất sang ô kế còn phụ thuộc lịch sử (Tình huống 03.2);
- mô hình đúng: $\hat p$ ước lượng từ mẫu đều trong ô, còn trạng thái thật trong ô không phân bố đều;
- mục tiêu: môi trường cắt lượt ở $500$ bước, mô hình thì không.

**Hậu quả quan sát được.** Các số sau lấy từ notebook, mục 8.1–8.3.

- Giá trị dự đoán $v_*$ tại ô của trạng thái đầu, trung bình trên $100$ lượt, là $84{,}47$. Lợi tức chiết khấu đo được, $G_0=(1-0{,}99^T)/(1-0{,}99)$ với $T$ là độ dài lượt, trung bình $95{,}38$ (SE $0{,}37$). Chênh lệch khoảng $10{,}9$ lớn hơn nhiều
 chặn sai số lặp $0{,}01$ và mức giảm tối đa do cắt ở $500$ bước, $0{,}99^{500}/(1-0{,}99)\approx0{,}657$.
- Ước lượng lại $\hat p$ với năm hạt giống cho số bước trung bình $343{,}4$; $221{,}3$; $219{,}2$; $500{,}0$; $220{,}2$. Độ lệch chuẩn giữa các hạt giống là $123{,}5$, trong khi SE của mỗi lần đánh giá không vượt quá $9{,}2$.
- $98$ trong $100$ lượt kết thúc vì $\lvert x\rvert>2{,}4$, không vì góc cột.

**Diễn giải.** Hệ quả 04.23(c) và Định lý 04.18 chứng nhận sai số lặp và tính tối ưu trên MDP $(\hat p,\hat r)$. Sai số do gộp trạng thái và do ước lượng mô hình nằm ngoài các chặn đó, và ở đây lớn hơn sai số lặp ba bậc độ lớn. Giảm $\eta$ không thu hẹp khoảng cách này; muốn thu hẹp, phải đổi cách rời rạc hóa hoặc cách ước lượng mô hình.
:::

## Tóm tắt chương

- Giá trị $v_\pi$ là điểm bất động của toán tử Bellman đánh giá $T_\pi V=r_\pi+\gamma P_\pi V$; $T_\pi$ đơn điệu và co với hệ số $\gamma$ theo chuẩn cực đại, nên $\lVert V_k-v_\pi\rVert_\infty\le\gamma^k\lVert V_0-v_\pi\rVert_\infty$ từ mọi $V_0$; trên xe đua với $\pi_1$, sai số là $\tfrac72,\tfrac32,\tfrac34,\tfrac38$ (Mệnh đề 04.3, Hệ quả 04.5).
- Phần dư chặn sai số: $\lVert V-v_\pi\rVert_\infty\le\Delta_\pi(V)/(1-\gamma)$, nên ngưỡng $\eta=(1-\gamma)\varepsilon$ bảo đảm sai số không vượt quá $\varepsilon$; `ĐÁNH-GIÁ-LẶP` cho $\pi_1$ với $\varepsilon=0{,}01$ dừng sau $9$ lượt khi $\gamma=\tfrac12$ và $70$ lượt khi $\gamma=0{,}9$ (Hệ quả 04.7, Thuật toán 04.8).
- Cập nhật tại chỗ giữ một bảng, có cùng điểm bất động và cùng hệ số co $\gamma$; trên xe đua, sai số sau hai lượt là $\tfrac58$ thay cho $\tfrac34$; trên dãy năm ô, quét ngược đạt giá trị đúng sau $1$ lượt, quét xuôi sau $4$ (Thuật toán 04.10, Mệnh đề 04.11).
- Nếu $\sum_a\pi'(a\mid s)Q_{v_\pi}(s,a)\ge v_\pi(s)$ ở mọi $s$, thì $v_{\pi'}-v_\pi=(I-\gamma P_{\pi'})^{-1}(T_{\pi'}v_\pi-v_\pi)\ge0$; từ luôn nhanh, tham lam cho luôn chậm với $(2;2)\ge(-\tfrac23;-10)$ (Định nghĩa 04.13, Định lý 04.14).
- Lặp chính sách với quy tắc phá hòa giữ hành động cũ dừng sau không quá $\prod_s\lvert\mathcal A(s)\rvert$ vòng ở một chính sách ổn định; chính sách đó thỏa $v_\pi=\max_aQ_{v_\pi}(\cdot,a)$, nên tối ưu, và phương trình Bellman tối ưu có nghiệm duy nhất $v_*$; xe đua: luôn nhanh $\to$ luôn chậm $\to\pi_1$; CartPole rời rạc hóa: $6$ vòng (Thuật toán 04.15, Định lý 04.18).
- $\lvert\max f-\max g\rvert\le\max\lvert f-g\rvert$ cho $T_*$ co với hệ số $\gamma$; lặp giá trị $V\leftarrow T_*V$ thỏa $\lVert V-v_*\rVert_\infty\le\Delta_*(V)/(1-\gamma)$; từ $v_{\pi_{\mathrm{nh}}}$, sai số là $\tfrac{25}2,\tfrac{25}6,\tfrac74,\tfrac78$ (Mệnh đề 04.21, Hệ quả 04.23).
- Lặp chính sách tổng quát xen kẽ đánh giá một phần với cải thiện; quy hoạch động bất đồng bộ hội tụ về $v_*$ hoặc $v_\pi$ khi mọi trạng thái được cập nhật vô hạn lần, còn lịch chỉ cập nhật Mát cho $V(\mathrm M)\to\tfrac83\ne\tfrac72$ (Định nghĩa 04.25, Định lý 04.27).

Mọi thuật toán của chương đọc hàm động lực $p$ ở mỗi phép cập nhật. Bài 05 ước lượng $v_\pi$ từ các lượt quan sát được khi không có $p$.

**Câu hỏi ôn cuối chương.**

1. Lặp chính sách trả nhãn "ổn định", lặp giá trị trả nhãn "đạt ngưỡng". Mỗi nhãn bảo đảm điều gì, và cần giả thiết nào?
2. Với $\gamma=0{,}99$ và sai số cho phép $\varepsilon=0{,}01$, ngưỡng $\eta$ của Thuật toán 04.8 là bao nhiêu? Nếu dùng $\eta=0{,}01$, Hệ quả 04.7 cho chặn sai số nào?
3. Một lịch bất đồng bộ trên xe đua chọn luân phiên Mát và Nóng trong $1\,000$ bước, rồi chỉ chọn Mát. Định lý 04.27 có bảo đảm $V_t\to v_*$ không?

::: solution Lời giải câu hỏi ôn cuối chương
1. "Ổn định": chính sách trả về tối ưu và $V=v_*$ (Định lý 04.18), khi mỗi vòng đánh giá chính xác và mô hình $p$ đúng. "Đạt ngưỡng" với $\eta=(1-\gamma)\varepsilon$: $\lVert V-v_*\rVert_\infty\le\varepsilon$ (Hệ quả 04.23(c)), khi $\gamma<1$; nhãn này không chứng nhận chính sách trích $\pi_V$ tối ưu. Cả hai bảo đảm thuộc về MDP mà $p$ mô tả.
2. $\eta=(1-0{,}99)\cdot0{,}01=10^{-4}$. Với $\eta=0{,}01$, chặn là $0{,}01/(1-0{,}99)=1$, gấp trăm lần $\varepsilon$.
3. Không. Nóng chỉ được cập nhật hữu hạn lần, nên giả thiết của Định lý 04.27 không thỏa. Sau bước $1\,000$, $V(\mathrm N)$ giữ một giá trị cố định, và $V(\mathrm M)$ hội tụ về giá trị ứng với giá trị cố định đó, như Ví dụ 04.11; kết quả khác $v_*(\mathrm M)$ trừ khi $V(\mathrm N)$ đúng bằng $v_*(\mathrm N)$.
:::

## Bài tập củng cố

Các bài dùng xe đua của Ví dụ 04.1: $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ kết thúc; $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$; $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$; $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$; $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$. Năm chính sách $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_2$, $\pi_{\mathrm{deu}}$ và giá trị của chúng với $\gamma=\tfrac12$ như ở Ví dụ 04.1; $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$. Vector viết theo thứ tự $(\mathrm M;\mathrm N)$; $Q$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$.

### Mức nhận biết

::: exercise Bài tập 04.1 (Ba lượt đánh giá lặp cho chính sách chọn đều)
Với $\gamma=\tfrac12$ và $V_0=(0;0)$:

- (a) Viết mỗi thành phần của $T_{\pi_{\mathrm{deu}}}V$ thành một hàm bậc nhất của $V(\mathrm M)$ và $V(\mathrm N)$.
- (b) Tính $V_1$, $V_2$, $V_3$ của lượt quét đồng bộ, các phần dư $\Delta(V_0)$, $\Delta(V_1)$, $\Delta(V_2)$ và các chặn $\Delta(V_k)/(1-\gamma)$.
- (c) So các chặn ở (b) với sai số thật $\lVert V_k-v_{\pi_{\mathrm{deu}}}\rVert_\infty$. Chặn có bằng sai số như ở Ví dụ 04.4 không?
:::

::: hint
Ở (a), lấy trung bình hai hành động với trọng số $\tfrac12$ ở mỗi trạng thái; hành động nhanh ở Nóng cho $-10$ và trạng thái kết thúc. Ở (c), so các thành phần của sai số ở Mát và ở Nóng.
:::

::: solution
**Câu (a).** Tại Mát, chậm cho $1+\tfrac12V(\mathrm M)$, nhanh cho $2+\tfrac14V(\mathrm M)+\tfrac14V(\mathrm N)$; tại Nóng, chậm cho $1+\tfrac14V(\mathrm M)+\tfrac14V(\mathrm N)$, nhanh cho $-10$. Lấy trung bình:
$$
T_{\pi_{\mathrm{deu}}}V=\bigl(\tfrac32+\tfrac38V(\mathrm M)+\tfrac18V(\mathrm N);\ -\tfrac92+\tfrac18V(\mathrm M)+\tfrac18V(\mathrm N)\bigr).
$$

**Câu (b).**
$$
\begin{aligned}
V_1&=(\tfrac32;-\tfrac92),\\
V_2&=\bigl(\tfrac32+\tfrac9{16}-\tfrac9{16};\ -\tfrac92+\tfrac3{16}-\tfrac9{16}\bigr)=(\tfrac32;-\tfrac{39}8),\\
V_3&=\bigl(\tfrac32+\tfrac9{16}-\tfrac{39}{64};\ -\tfrac92+\tfrac3{16}-\tfrac{39}{64}\bigr)=(\tfrac{93}{64};-\tfrac{315}{64}).
\end{aligned}
$$
Phần dư $\Delta(V_0)=\tfrac92$, $\Delta(V_1)=\max\{0;\tfrac38\}=\tfrac38$, $\Delta(V_2)=\max\{\tfrac3{64};\tfrac3{64}\}=\tfrac3{64}$; chặn $9$, $\tfrac34$, $\tfrac3{32}$.

**Câu (c).** Sai số thật là $\tfrac{84}{17}\approx4{,}94$, $\tfrac{15}{34}\approx0{,}441$, $\tfrac3{34}\approx0{,}088$, $\tfrac{45}{1088}\approx0{,}041$ cho $V_0,\dots,V_3$. Ba sai số đầu nhỏ hơn chặn tương ứng $9$, $0{,}75$, $0{,}094$, nhưng không bằng: sai số ở Mát và ở Nóng khác nhau, còn ở Ví dụ 04.4 hai thành phần bằng nhau từ $k=1$.

**Kiểm tra lại.** Lỗi thường gặp là quên trọng số $\tfrac12$ của chính sách trước số hạng $-10$, hoặc lấy chặn của $V_{k+1}$ cho $V_k$.
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 04.2 (Dấu bằng của tính co và số lượt quét)
- (a) Cho $U-V=\kappa(1;\dots;1)$ với $\kappa\ne0$. Chứng minh $\lVert T_\pi U-T_\pi V\rVert_\infty=\gamma\lvert\kappa\rvert$ khi và chỉ khi có một trạng thái $s$ mà tổng hàng $s$ của $P_\pi$ bằng $1$.
- (b) Kiểm (a) trên xe đua, $\gamma=\tfrac12$, với $U=(2;2)$, $V=(0;0)$, cho $\pi_1$ và luôn nhanh.
- (c) Với $\pi_1$, $V_0=0$, $\Delta(V_0)=2$ và $\varepsilon=0{,}01$, tính chặn số lượt của Nhận xét 04.9 cho $\gamma=\tfrac12$ và $\gamma=0{,}9$. Thuật toán 04.8 dừng ở $k=9$ và $k=70$. Chặn có chặt không?
:::

::: hint
Ở (a), $T_\pi U-T_\pi V=\gamma P_\pi(U-V)$, và $P_\pi(1;\dots;1)$ là vector các tổng hàng. Tổng hàng $s$ bằng $1$ khi $\pi$ không dẫn tới trạng thái kết thúc trong một bước từ $s$.
:::

::: solution
**Câu (a).** $T_\pi U-T_\pi V=\gamma\kappa P_\pi(1;\dots;1)$, có thành phần $s$ bằng $\gamma\kappa\sum_{s'}(P_\pi)_{ss'}$. Mọi tổng hàng thuộc $[0,1]$, nên chuẩn cực đại bằng $\gamma\lvert\kappa\rvert\max_s\sum_{s'}(P_\pi)_{ss'}$, và bằng $\gamma\lvert\kappa\rvert$ khi và chỉ khi một tổng hàng bằng $1$.

**Câu (b).** Với $\pi_1$, cả hai tổng hàng bằng $1$: $T_{\pi_1}U=(3;2)$, $T_{\pi_1}V=(2;1)$, khoảng cách $1=\tfrac12\cdot2$. Với luôn nhanh, hàng Mát có tổng $1$, hàng Nóng có tổng $0$: $T_{\pi_{\mathrm{nh}}}U-T_{\pi_{\mathrm{nh}}}V=\tfrac12\cdot2\cdot(1;0)=(1;0)$, khoảng cách vẫn là $1$.

**Câu (c).** $\gamma=\tfrac12$: $\log(2/0{,}005)/\log2\approx8{,}64$, tức $9$ lượt, đúng bằng số đo. $\gamma=0{,}9$: $\log(2/0{,}001)/\log(1/0{,}9)\approx72{,}1$, tức $73$ lượt, lớn hơn số đo $70$. Chặn dùng $\Delta(V_k)\le\gamma^k\Delta(V_0)$, và trên xe đua phần dư giảm nhanh hơn $\gamma^k$ ở lượt đầu: $\Delta(V_1)=1{,}35<0{,}9\cdot2$.

**Kiểm tra lại.** Dấu bằng chỉ cần một trạng thái mà từ đó, dưới $\pi$, xác suất kết thúc sau một bước bằng $0$: luôn nhanh kết thúc sau một bước từ Nóng, nhưng hàng Mát đã đủ.
:::

::: exercise Bài tập 04.3 (Đánh giá tại chỗ theo thứ tự Nóng trước Mát)
Với $\pi_1$, $\gamma=\tfrac12$, $V_0=(0;0)$ và thứ tự Nóng trước Mát:

- (a) Viết đủ các phép gán của lượt 2 và lượt 3, xuất phát từ bảng $(\tfrac94;1)$ sau lượt 1.
- (b) Tính sai số sau mỗi lượt và so với lượt đồng bộ và thứ tự Mát trước Nóng của Ví dụ 04.6.
- (c) Mệnh đề 04.11 cho cùng hệ số $\gamma$ cho mọi thứ tự. Kết quả (b) có mâu thuẫn với mệnh đề không?
:::

::: hint
Mỗi phép gán dùng $\nu=\tfrac12V(\mathrm M)+\tfrac12V(\mathrm N)$ của bảng hiện thời, gồm giá trị vừa ghi trong cùng lượt.
:::

::: solution
**Câu (a).** Lượt 2: $V(\mathrm N)\leftarrow1+\tfrac12\bigl(\tfrac12\cdot\tfrac94+\tfrac12\cdot1\bigr)=1+\tfrac{13}{16}=\tfrac{29}{16}$; rồi $V(\mathrm M)\leftarrow2+\tfrac12\bigl(\tfrac12\cdot\tfrac94+\tfrac12\cdot\tfrac{29}{16}\bigr)=2+\tfrac{65}{64}=\tfrac{193}{64}$. Lượt 3: $V(\mathrm N)\leftarrow1+\tfrac12\bigl(\tfrac12\cdot\tfrac{193}{64}+\tfrac12\cdot\tfrac{29}{16}\bigr)=\tfrac{565}{256}$; rồi $V(\mathrm M)\leftarrow2+\tfrac12\bigl(\tfrac12\cdot\tfrac{193}{64}+\tfrac12\cdot\tfrac{565}{256}\bigr)=\tfrac{3385}{1024}$.

**Câu (b).** Sai số $\tfrac32$, $\max\{\tfrac{31}{64};\tfrac{11}{16}\}=\tfrac{11}{16}$, $\tfrac{75}{256}$. Đồng bộ: $\tfrac32,\tfrac34,\tfrac38$; Mát trước Nóng: $\tfrac32,\tfrac58,\tfrac{33}{128}$. Thứ tự Nóng trước Mát chậm hơn Mát trước Nóng, nhanh hơn đồng bộ.

**Câu (c).** Không. Mệnh đề 04.11 cho một chặn trên $\gamma$ của tỉ số sai số, đúng cho mọi thứ tự; tỉ số thật của hai thứ tự đều nhỏ hơn $\gamma$; chúng khác nhau ở các lượt đầu và cùng tiến về khoảng $0{,}41$.

**Kiểm tra lại.** Nếu tính Mát bằng $V(\mathrm N)$ cũ của cùng lượt, phép tính quay về lượt đồng bộ.
:::

::: exercise Bài tập 04.4 (Lặp chính sách từ chính sách chọn đều)
Với $\gamma=\tfrac12$:

- (a) Từ $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$, tính $Q_{v_{\pi_{\mathrm{deu}}}}$ và chính sách tham lam $\pi'$.
- (b) Kiểm giả thiết (4.2) cho cặp $(\pi_{\mathrm{deu}},\pi')$ và so chặn dưới $v_{\pi'}-v_{\pi_{\mathrm{deu}}}\ge T_{\pi'}v_{\pi_{\mathrm{deu}}}-v_{\pi_{\mathrm{deu}}}$ với hiệu thật.
- (c) Tiếp tục Thuật toán 04.15 từ $\pi'$ đến khi dừng. Tính cả lần đánh giá $\pi_{\mathrm{deu}}$, có bao nhiêu lần đánh giá?
:::

::: hint
Ở các cặp sang Mát hay Nóng mỗi khả năng $\tfrac12$, $\nu=\tfrac12\cdot\tfrac{24}{17}+\tfrac12\cdot(-\tfrac{84}{17})=-\tfrac{30}{17}$. Phần (c) dùng lại bảng của Ví dụ 04.9.
:::

::: solution
**Câu (a).** $Q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot\tfrac{24}{17}=\tfrac{29}{17}$, $Q(\mathrm M,\mathrm{nh})=2+\tfrac12\cdot(-\tfrac{30}{17})=\tfrac{19}{17}$, $Q(\mathrm N,\mathrm{ch})=1-\tfrac{15}{17}=\tfrac2{17}$, $Q(\mathrm N,\mathrm{nh})=-10$. Tham lam chọn chậm ở cả hai trạng thái: $\pi'=\pi_{\mathrm{ch}}$.

**Câu (b).** $T_{\pi_{\mathrm{ch}}}v_{\pi_{\mathrm{deu}}}-v_{\pi_{\mathrm{deu}}}=(\tfrac{29}{17}-\tfrac{24}{17};\ \tfrac2{17}+\tfrac{84}{17})=(\tfrac5{17};\tfrac{86}{17})\ge0$, nên (4.2) thỏa, chặt ở cả hai trạng thái. Hiệu thật $(2;2)-(\tfrac{24}{17};-\tfrac{84}{17})=(\tfrac{10}{17};\tfrac{118}{17})$ lớn hơn chặn dưới ở cả hai thành phần.

**Câu (c).** Từ luôn chậm, vòng 2 và vòng 3 của Ví dụ 04.9 cho $\pi_1$ rồi dừng với nhãn "ổn định". Tổng cộng ba lần đánh giá: $\pi_{\mathrm{deu}}$, luôn chậm, $\pi_1$.

**Kiểm tra lại.** Tham lam theo phần thưởng tức thời chọn nhanh ở Mát ($r=2>1$); theo $Q$, chậm ở Mát tốt hơn vì $v_{\pi_{\mathrm{deu}}}(\mathrm N)$ âm.
:::

### Mức vận dụng

::: exercise Bài tập 04.5 (Lặp giá trị với $\gamma=0{,}9$ và ngưỡng dừng)
Trên xe đua với $\gamma=0{,}9$, $v_*=v_{\pi_1}=(15{,}5;14{,}5)$. Cần một bảng có sai số không vượt quá $0{,}1$.

- (a) Chọn ngưỡng $\eta$ cho Thuật toán 04.22 từ $V_0=(0;0)$.
- (b) Dùng hàm `value_iteration` ở mục 5.2 với mảng `P`, `R` của mục 2.3 để tìm số lượt $k$ khi thuật toán dừng, và sai số thật của bảng trả về. So với chặn số lượt của Nhận xét 04.9.
- (c) Giải thích vì sao các bảng $V_k$ trùng với các bảng của đánh giá $\pi_1$, và vì sao chặn $\Delta_*(V_k)/(1-\gamma)$ bằng đúng sai số thật.
:::

::: hint
Ở (c), chứng minh quy nạp rằng $V_k=v_*-\kappa_k(1;1)$ với một số $\kappa_k>0$ khi $k\ge1$, rồi xét giá trị nhìn trước của từng hành động.
:::

::: solution
**Câu (a).** $\eta=(1-0{,}9)\cdot0{,}1=0{,}01$.

**Câu (b).** Thuật toán dừng ở $k=48$ với nhãn "đạt ngưỡng"; sai số thật của $V_{48}$ là khoảng $0{,}0954\le0{,}1$. Chặn của Nhận xét 04.9 với $\Delta_*(V_0)=2$ là $\log(2/0{,}01)/\log(1/0{,}9)\approx50{,}3$, tức $51$ lượt.

**Câu (c).** Lượt đầu cho $V_1=(\max\{1,2\};\max\{1,-10\})=(2;1)=T_{\pi_1}V_0$, và $V_1=v_*-13{,}5(1;1)$. Nếu $V=v_*-\kappa(1;1)$, giá trị nhìn trước của ba cặp không dẫn tới Quá nhiệt bằng giá trị tương ứng theo $v_*$ trừ $0{,}9\kappa$, còn $Q_V(\mathrm N,\mathrm{nh})=-10$. Theo $v_*$, $Q(\mathrm M,\mathrm{nh})=15{,}5>14{,}95=Q(\mathrm M,\mathrm{ch})$ và $Q(\mathrm N,\mathrm{ch})=14{,}5$, nên với $\kappa\le13{,}5$ cực đại vẫn ở hành động của $\pi_1$ và $T_*V=v_*-0{,}9\kappa(1;1)$. Do đó $V_k=v_*-\kappa_k(1;1)$ với $\kappa_k=0{,}9^{k-1}\cdot13{,}5$, đúng dãy của $T_{\pi_1}$. Khi đó $\Delta_*(V_k)=\kappa_k-\kappa_{k+1}=0{,}1\kappa_k$ và $\Delta_*(V_k)/(1-\gamma)=\kappa_k=\lVert V_k-v_*\rVert_\infty$.

**Kiểm tra lại.** Ngưỡng $\eta=0{,}1$ cho chặn $1$, gấp mười lần yêu cầu.
:::

::: exercise Bài tập 04.6 (Chi phí mỗi bước đổi chính sách tối ưu)
Mỗi phần thưởng của xe đua bị trừ một chi phí $c=13$, kể cả chuyển vào Quá nhiệt; $\gamma=\tfrac12$.

- (a) Tính $v_{\pi_1}$ và $Q_{v_{\pi_1}}$, rồi một bước cải thiện từ $\pi_1$.
- (b) Chạy Thuật toán 04.15 đến khi dừng. Chính sách tối ưu là chính sách nào, và giá trị tối ưu là bao nhiêu?
- (c) Giải thích kết quả bằng độ dài của lượt.
:::

::: hint
Phần thưởng mới: $(\mathrm M,\mathrm{ch})$: $-12$; $(\mathrm M,\mathrm{nh})$: $-11$; $(\mathrm N,\mathrm{ch})$: $-12$; $(\mathrm N,\mathrm{nh})$: $-23$. Với $\pi_1$, hai phương trình là $v(\mathrm M)=-11+\tfrac12\nu$, $v(\mathrm N)=-12+\tfrac12\nu$ với $\nu=\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)$.
:::

::: solution
**Câu (a).** Cộng hai phương trình: $\nu=\tfrac12(-23+\nu)$, nên $\nu=-23$ và
 $v_{\pi_1}=(-11-\tfrac{23}2;\ -12-\tfrac{23}2)=(-\tfrac{45}2;-\tfrac{47}2)$. Khi đó $Q(\mathrm M,\mathrm{ch})=-12+\tfrac12\cdot(-\tfrac{45}2)=-\tfrac{93}4$, $Q(\mathrm M,\mathrm{nh})=-11+\tfrac12\cdot(-23)=-\tfrac{45}2$, $Q(\mathrm N,\mathrm{ch})=-12-\tfrac{23}2=-\tfrac{47}2$, $Q(\mathrm N,\mathrm{nh})=-23$. Ở Mát giữ nhanh; ở Nóng, $-23>-\tfrac{47}2$, đổi sang nhanh. Chính sách mới là luôn nhanh.

**Câu (b).** Với luôn nhanh, $v(\mathrm N)=-23$ và $v(\mathrm M)=-11+\tfrac12\bigl(\tfrac12v(\mathrm M)-\tfrac{23}2\bigr)$, nên $v=(-\tfrac{67}3;-23)$. $Q=(-12-\tfrac{67}6;\ -11-\tfrac{34}3;\ -12-\tfrac{34}3;\ -23)=(-\tfrac{139}6;-\tfrac{67}3;-\tfrac{70}3;-23)$. Ở Mát, $-\tfrac{67}3>-\tfrac{139}6$; ở Nóng, $-23>-\tfrac{70}3$: luôn nhanh ổn định. Theo Định lý 04.18, luôn nhanh tối ưu với $v_*=(-\tfrac{67}3;-23)$, khớp Ví dụ 03.10.

**Câu (c).** Mỗi bước tốn ít nhất $11$, nên kéo dài lượt làm lợi tức giảm. Lái nhanh ở Nóng kết thúc lượt ngay với $-23$, ít tốn hơn $-\tfrac{47}2$ của việc tiếp tục theo $\pi_1$.

**Kiểm tra lại.** Bỏ sót chi phí ở chuyển vào Quá nhiệt cho $Q(\mathrm N,\mathrm{nh})=-10$ và kết luận sai.
:::

<!-- note-topic-id: lec-04-topic-11 -->
<!-- note-collapsed -->
## Đọc thêm: Điểm bất động, chính sách phụ thuộc lịch sử và các biến thể

### Chứng minh Định lý 04.4

Nhắc lại giả thiết: $F:\mathbb R^n\to\mathbb R^n$ thỏa $\lVert FU-FV\rVert_\infty\le\beta\lVert U-V\rVert_\infty$ với $\beta\in[0,1)$. Chứng minh dựng điểm bất động làm giới hạn của dãy lặp, nhờ tính đầy đủ của $\mathbb R$.

::: proof Chứng minh Định lý 04.4
**Các bước nhảy giảm hình học.** Với $V_{k+1}=FV_k$ và $j\ge1$, $\lVert V_{j+1}-V_j\rVert_\infty=\lVert FV_j-FV_{j-1}\rVert_\infty\le\beta\lVert V_j-V_{j-1}\rVert_\infty$, nên quy nạp cho $\lVert V_{j+1}-V_j\rVert_\infty\le\beta^j\lVert V_1-V_0\rVert_\infty$.

**Dãy Cauchy.** Với $k<l$, theo bất đẳng thức tam giác,
$$
\lVert V_l-V_k\rVert_\infty\le\sum_{j=k}^{l-1}\beta^j\lVert V_1-V_0\rVert_\infty\le\frac{\beta^k}{1-\beta}\lVert V_1-V_0\rVert_\infty .
$$
Vế phải tiến tới $0$ khi $k\to\infty$, nên với mỗi $s$, dãy số thực $V_k(s)$ là dãy Cauchy và có giới hạn $\bar V(s)$. Do đó $\lVert V_k-\bar V\rVert_\infty\to0$; cho $l\to\infty$ trong bất đẳng thức trên được $\lVert\bar V-V_k\rVert_\infty\le\beta^k\lVert V_1-V_0\rVert_\infty/(1-\beta)$.

**Giới hạn là điểm bất động.** $\lVert F\bar V-V_{k+1}\rVert_\infty=\lVert F\bar V-FV_k\rVert_\infty\le\beta\lVert\bar V-V_k\rVert_\infty\to0$, nên $V_{k+1}$ tiến tới cả $F\bar V$ lẫn $\bar V$, và $F\bar V=\bar V$.

**Duy nhất và tốc độ.** Nếu $FX=X$ và $FY=Y$ thì $\lVert X-Y\rVert_\infty\le\beta\lVert X-Y\rVert_\infty$, nên $X=Y$; dãy từ mọi $V_0$ hội tụ về cùng $\bar V$. Cuối cùng $\lVert V_k-\bar V\rVert_\infty=\lVert FV_{k-1}-F\bar V\rVert_\infty\le\beta\lVert V_{k-1}-\bar V\rVert_\infty$, và quy nạp cho (b). $\square$
:::

Với $F=T_\pi$ hoặc $F=T_*$, $\beta=\gamma$, chặn $\lVert\bar V-V_k\rVert_\infty\le\gamma^k\Delta(V_0)/(1-\gamma)$ của bước Cauchy là một chặn tính được trước khi chạy, cùng loại với chặn số lượt của Nhận xét 04.9.

### Tối ưu trên chính sách phụ thuộc lịch sử

Định nghĩa 03.14 lấy $v_*$ trên tập $\Pi$ các chính sách trên trạng thái. Một **quy tắc hành động phụ thuộc lịch sử** (history-dependent policy) $\mu$ chọn $A_t$ theo phân phối $\mu(\cdot\mid h_t)$, với $h_t$ là toàn bộ lịch sử đến bước $t$; quy tắc đó có thể nhớ, đếm bước hay đổi cách chọn theo thời gian. Nhận xét 03.20 nêu, không chứng minh, rằng các quy tắc như vậy không làm tốt hơn $v_*$.


::: theorem Định lý 04.29 (Tối ưu trên chính sách phụ thuộc lịch sử)
**Giả thiết.** MDP hữu hạn; $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma<1$; $\mu$ là một quy tắc hành động phụ thuộc lịch sử; $s\in\mathcal S$.

**Kết luận.** $\mathbb E_\mu[G_0\mid S_0=s]\le v_*(s)$, và chính sách tất định tối ưu của Định lý 04.18 đạt dấu bằng ở mọi $s$.
:::

::: proof Chứng minh Định lý 04.29
**Lộ trình.** $v_*$ thỏa $v_*=T_*v_*$, nên ở mỗi bước, dù hành động chọn theo cách nào, lợi tức một bước cộng giá trị chiết khấu của trạng thái kế không vượt quá $v_*$ của trạng thái hiện tại.

**Một bước.** Với mọi lịch sử $h_t$ có xác suất dương, kết thúc ở $s_t$, phân phối của $(S_{t+1},R_{t+1})$ khi biết $h_t$ và $A_t=a$ là $p(\cdot,\cdot\mid s_t,a)$, theo Định nghĩa 02.8 của MDP hữu hạn, bất kể $\mu$. Do đó
$$
\mathbb E_\mu\bigl[R_{t+1}+\gamma v_*(S_{t+1})\mid H_t=h_t\bigr]=\sum_a\mu(a\mid h_t)\,Q_{v_*}(s_t,a)\le\max_aQ_{v_*}(s_t,a)=v_*(s_t).
$$

**$K$ bước.** Đặt $G_0^{[K]}=\sum_{j=0}^{K-1}\gamma^jR_{j+1}$. Quy nạp theo $K$, dùng bước trên tại bước $K$ và kỳ vọng toàn phần theo $H_K$, cho
$$
\mathbb E_\mu\bigl[G_0^{[K]}+\gamma^Kv_*(S_K)\mid S_0=s\bigr]\le v_*(s).
$$

**Qua giới hạn.** $\lvert G_0-G_0^{[K]}\rvert\le\gamma^KR_{\max}/(1-\gamma)$ trên mọi quỹ đạo, và $\lvert v_*\rvert\le R_{\max}/(1-\gamma)$ (Nhận xét 02.16), nên
$$
\mathbb E_\mu[G_0\mid S_0=s]\le v_*(s)+\frac{2\gamma^KR_{\max}}{1-\gamma}
$$
với mọi $K$. Cho $K\to\infty$. Dấu bằng: chính sách của Định lý 04.18 là một quy tắc phụ thuộc lịch sử chỉ đọc $s_t$, và có giá trị $v_*$. $\square$
:::

Chứng minh chỉ dùng một nghiệm của $V=T_*V$, đã có từ Định lý 04.18, và tính Markov của môi trường; quy tắc hành động không cần Markov.

### Lặp chính sách cải biên

Lặp chính sách cải biên với tham số $\ell\ge1$ duy trì một bảng $V_k$ và lặp hai bước: chọn $\pi^{(k+1)}$ tham lam theo $V_k$, giữ hành động cũ khi hòa; rồi đặt $V_{k+1}=T_{\pi^{(k+1)}}^\ell V_k$, tức chạy $\ell$ lượt đánh giá đồng bộ. Với $\ell=1$, thuật toán là lặp giá trị ($V_{k+1}=T_*V_k$); khi $\ell\to\infty$, $V_{k+1}\to v_{\pi^{(k+1)}}$ và thuật toán thành lặp chính sách.

::: proposition Mệnh đề 04.30 (Hội tụ đơn điệu của lặp chính sách cải biên)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $\ell\ge1$; $V_0$ thỏa $T_*V_0\ge V_0$, chẳng hạn $V_0=v_{\pi^{(0)}}$ của một chính sách $\pi^{(0)}$.

**Kết luận.** $T_*^kV_0\le V_k\le V_{k+1}\le v_*$ với mọi $k$, nên $V_k\to v_*$.
:::

::: proof Chứng minh Mệnh đề 04.30
(a) Bất biến $T_*V_k\ge V_k$. Với $k=0$, đây là giả thiết. Giả sử nó đúng ở $k$, và đặt $\pi=\pi^{(k+1)}$. Vì $\pi$ tham lam theo $V_k$, $T_\pi V_k=T_*V_k\ge V_k$; tính đơn điệu của $T_\pi$ (Mệnh đề 04.3(a)) cho dãy $T_\pi^jV_k$ không giảm theo $j$. Do đó $V_{k+1}=T_\pi^\ell V_k\ge T_\pi V_k=T_*V_k\ge V_k$, và $T_*V_{k+1}\ge T_\pi V_{k+1}=T_\pi^{\ell+1}V_k\ge V_{k+1}$.

(b) Chặn dưới. Từ (a), $V_{k+1}\ge T_*V_k$. Quy nạp, dùng tính đơn điệu của $T_*$ (Mệnh đề 04.21(b)): $V_{k+1}\ge T_*V_k\ge T_*T_*^kV_0$.

(c) Chặn trên. Nếu $V\le T_*V$, tính đơn điệu cho $V\le T_*V\le T_*^2V\le\cdots$, và Hệ quả 04.23(b) cho $T_*^jV\to v_*$, nên $V\le v_*$. Áp dụng cho $V=V_k$.

Theo (b), (c) và Hệ quả 04.23(b), $V_k$ bị kẹp giữa $T_*^kV_0\to v_*$ và $v_*$. $\square$
:::

Trên xe đua, từ $v_{\pi_{\mathrm{nh}}}$, các tham số $\ell=1,2,3$ cần $13$, $7$, $5$ vòng để sai số dưới $10^{-3}$, tức $13$, $14$, $15$ lượt quét đánh giá; số vòng giảm khi $\ell$ tăng, còn tổng số lượt gần như không đổi.

### Chất lượng của chính sách tham lam theo một bảng gần đúng

Lặp giá trị dừng với $\lVert V-v_*\rVert_\infty\le\varepsilon$ và trả chính sách $\pi_V$ tham lam theo $V$.

::: proposition Mệnh đề 04.31 (Chặn của Singh và Yee)
**Giả thiết.** MDP hữu hạn; $0\le\gamma<1$; $\lVert V-v_*\rVert_\infty\le\varepsilon$; $\pi_V$ tham lam theo $V$.

**Kết luận.** $v_*-\dfrac{2\gamma\varepsilon}{1-\gamma}\le v_{\pi_V}\le v_*$ ở mọi trạng thái.
:::

::: proof Chứng minh Mệnh đề 04.31
Vế phải là định nghĩa của $v_*$. Với vế trái, đặt $\pi=\pi_V$; tham lam cho $T_\pi V=T_*V$. Dùng $v_*=T_*v_*$, $v_\pi=T_\pi v_\pi$ và chèn $T_*V=T_\pi V$:
$$
\begin{aligned}
\lVert v_*-v_\pi\rVert_\infty&\le\lVert T_*v_*-T_*V\rVert_\infty+\lVert T_\pi V-T_\pi v_\pi\rVert_\infty\\
&\le\gamma\varepsilon+\gamma\lVert V-v_\pi\rVert_\infty\le\gamma\varepsilon+\gamma\bigl(\varepsilon+\lVert v_*-v_\pi\rVert_\infty\bigr).
\end{aligned}
$$
Chuyển vế: $(1-\gamma)\lVert v_*-v_\pi\rVert_\infty\le2\gamma\varepsilon$. $\square$
:::

Dạng theo giá trị hành động là $v_{\pi}\ge v_*-\tfrac{2}{1-\gamma}\lVert Q-q_*\rVert_\infty$ cho $\pi$ tham lam theo $Q$ (Szepesvári, 2010, §2.4). Chặn có thể rất rộng. Trên CartPole rời rạc hóa, lặp giá trị dừng với $\lVert V-v_*\rVert_\infty\approx7{,}84\cdot10^{-3}$ và chặn cho $1{,}55$, nhưng $v_{\pi_V}=v_*$ ở mọi ô (một lần chạy đã nhúng trong notebook, mục 7.5).

### Đánh giá lặp không chiết khấu khi lượt kết thúc chắc chắn

Với $\gamma=1$, $T_\pi$ không co theo chuẩn cực đại, và Ví dụ 03.5 cho một chính sách không có điểm bất động. Đọc thêm của Bài 03 chứng minh rằng khi dưới $\pi$ lượt kết thúc với xác suất $1$ từ mọi trạng thái, có $J\ge1$ và $\rho<1$ với $\lVert P_\pi^Jx\rVert_\infty\le\rho\lVert x\rVert_\infty$ (Bài 03 viết $m$ cho $J$), và $v_\pi$ là nghiệm duy nhất của $V=T_\pi V$.

Khi đó phép lặp $V_{k+1}=T_\pi V_k$ vẫn hội tụ về $v_\pi$. Với $\gamma=1$, $T_\pi^JU-T_\pi^JV=P_\pi^J(U-V)$, nên $\lVert V_{k+J}-v_\pi\rVert_\infty\le\rho\lVert V_k-v_\pi\rVert_\infty$; và $\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty$ cho sai số không tăng ở các lượt giữa. Sai số giảm ít nhất $\rho$ lần sau mỗi $J$ lượt. Chọn đều trên xe đua có $J=2$, $\rho=\tfrac78$ và $v_{\pi_{\mathrm{deu}}}=(0;-6)$.

Hệ quả 04.7 không dùng được vì thừa số $\tfrac1{1-\gamma}$ không xác định; phần dư nhỏ không còn chặn sai số theo một công thức của chương.

## Hướng dẫn đọc thêm và tài liệu tham khảo

- Sutton, R. S., và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press, chương 4: §4.1 (tr. 74–76) cho đánh giá chính sách lặp, ngưỡng dừng và cập nhật tại chỗ; §4.2 (tr. 76–80) cho định lý cải thiện chính sách; §4.3 (tr. 80–82) cho lặp chính sách và quy tắc phá hòa; §4.4 (tr. 82–84) cho lặp giá trị; §4.5 (tr. 85) cho quy hoạch động bất đồng bộ và Nhận xét 04.28; §4.6 (tr. 86) cho lặp chính sách tổng quát; §4.7 (tr. 87–88) cho lời nguyền số chiều và cách giải bằng quy hoạch tuyến tính; §4.8 và ghi chú thư mục cuối chương (tr. 88–90), trong đó tr. 89 cho lịch sử lặp chính sách cải biên; Ví dụ 4.1 cho lưới $4\times4$ với $\gamma=1$.
- Szepesvári, C. (2010), *Algorithms for Reinforcement Learning*, Morgan & Claypool: §2.3 (tr. 12–16) cho $T^\pi$, $T^*$ và dạng $r^\pi+\gamma P^\pi V$; §2.4 (tr. 16–17) cho lặp giá trị, lặp chính sách và chặn của chính sách tham lam; Phụ lục A.1 (tr. 74–77) cho định lý điểm bất động Banach; Phụ lục A.2 (tr. 78–81) cho tính co của $T^\pi$, $T^*$, định lý cải thiện và dừng hữu hạn.
- Bertsekas, D. P. (2020), *Rollout, Policy Iteration, and Distributed Reinforcement Learning*, Athena Scientific: §5.1.4, Mệnh đề 5.1.10 (tr. 348) cho tính co; §5.2.1, Mệnh đề 5.2.1 (tr. 351–352) cho lặp chính sách; §5.7 (tr. 417–421) cho lặp giá trị bất đồng bộ.
- Singh, S. P., và Yee, R. C. (1994), An upper bound on the loss from approximate optimal-value functions, *Machine Learning* 16, 227–233: Mệnh đề 04.31.
- Golabi, K., Kulkarni, R. B., và Way, G. B. (1982), A statewide pavement management system, *Interfaces* 12(6), 5–21: ứng dụng bảo trì mặt đường ở mục 1.2.
- Rust, J. (1987), Optimal replacement of GMC bus engines: An empirical model of Harold Zurcher, *Econometrica* 55(5), 999–1033: ứng dụng thay động cơ xe buýt ở mục 1.2.
- Simão, H. P., Day, J., George, A. P., Gifford, T., Nienow, J., và Powell, W. B. (2009), An approximate dynamic programming algorithm for large-scale fleet management: A case application, *Transportation Science* 43(2), 178–197: ứng dụng điều phối tài xế ở mục 1.2.
- Klein, D. và Abbeel, P. (bài giảng trực tuyến), *CS188: Introduction to Artificial Intelligence*, University of California, Berkeley, bài giảng về quá trình quyết định Markov: xe đua ở Ví dụ 04.1.
- Bài giảng gốc của học phần (2025–2026), *Solving MDPs*, Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội: tr. 10, 12–15 cho toán tử Bellman và đánh giá chính sách lặp; tr. 20–21 cho lặp chính sách và định lý cải thiện; tr. 23–24 cho lặp giá trị; tr. 25–28 cho dãy năm ô; tr. 29–34 cho so sánh và hội tụ; tr. 35–37 cho CartPole rời rạc hóa.
- Notebook thực hành Bài 04, `thuc-hanh-cartpole-quy-hoach-dong.ipynb`, một lần chạy đã nhúng: mục 6.3 cho đoạn "Trong thực hành" ở mục 2.4; mục 6.6, 7.2, 7.5, 7.6 và phần 8 cho Tình huống 04.1 và hình số ô đổi hành động; mục 8.1–8.3 cho Tình huống 04.2; mục 7.2–7.5 cho Nhận xét 04.24 và Mệnh đề 04.31.


- Giáo trình *Học máy thống kê*, chương Học tăng cường, mục thuật toán quy hoạch động: thuật ngữ tiếng Việt và ký hiệu $V^\pi$, $V^*$.
