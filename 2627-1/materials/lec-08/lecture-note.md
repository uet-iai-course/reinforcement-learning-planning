# Bài 08 — Mạng Q sâu (DQN)

Ở Bài 07, giá trị hành động được học bằng một hàm tuyến tính trên các đặc trưng do người thiết kế chọn trước. Câu hỏi trung tâm: khi quan sát quá lớn để thiết kế đặc trưng, học giá trị hành động bằng mạng nơ-ron thế nào để quá trình học ổn định? Chương xây dựng bốn đối tượng:

- mạng Q (Q-network), một mạng nơ-ron nhận quan sát và trả một giá trị cho mỗi hành động, với tham số dùng chung cho mọi quan sát;
- hàm mất mát sai phân thời gian (temporal difference, TD) trên một lô mẫu chuyển, trong đó mục tiêu được giữ như hằng số khi lấy gradient;
- bộ nhớ phát lại (experience replay) và mạng mục tiêu (target network), hai cơ chế mà mạng Q sâu (Deep Q-Network, DQN) ghép vào Q-learning;
- hai cải tiến của DQN: bộ tối ưu thích nghi và tiền xử lý quan sát ảnh.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Tính hàm mất mát TD của mạng Q trên một lô.
2. Chạy tay Q-learning trực tuyến, đo hai nguồn bất ổn.
3. Chạy tay DQN với bộ nhớ và mạng mục tiêu.
4. Giải thích vì sao DQN dùng lại được mẫu cũ.
5. Chứng tỏ mạng mục tiêu không ngăn phân kỳ.
6. Tính bước Adam và tác động của cắt phần thưởng.

<!-- note-topic-id: lec-08-topic-13 -->
## Kiến thức tiên quyết

Số hiệu `0k.j` chỉ ghi chú Bài 0k; `08.j` chỉ ghi chú này.

- **Q-learning và học khác chính sách** (Định nghĩa 06.5, 06.20, 06.21, Thuật toán 06.22, Định lý 06.24). Sau chuyển $(S_t,A_t,R_{t+1},S_{t+1})$, Q-learning dùng mục tiêu $R_{t+1}+\gamma\max_aQ(S_{t+1},a)$, bằng $R_{t+1}$ khi $S_{t+1}$ kết thúc. Dữ liệu do chính sách hành vi $b$ sinh, còn giá trị được học là của chính sách đích tham lam, nên Q-learning học khác chính sách.
- **Giá trị hành động tuyến tính và Q-learning bán gradient** (Định nghĩa 07.14, 07.21, 07.26, Thuật toán 07.27, Ví dụ 07.13). Với vector đặc trưng $x(s)\in\mathbb R^d$ chọn trước và tham số $w$ chia thành khối $w_a\in\mathbb R^d$, $\hat q(s,a,w)=w_a^\top x(s)$. Q-learning bán gradient cập nhật $w\leftarrow w+\alpha\,[Y_t-\hat q(S_t,A_t,w)]\,\nabla_w\hat q(S_t,A_t,w)$ với $Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w)$; mục tiêu $Y_t$ được coi là hằng khi lấy đạo hàm, dù nó phụ thuộc $w$.
- **Bộ ba bất ổn** (Mệnh đề 07.28, Định nghĩa 07.29). Bộ ba bất ổn (deadly triad) là sự có mặt cùng lúc của xấp xỉ hàm, bootstrap và học khác chính sách. Trên mảnh hai trạng thái với $\hat v(s_1)=w$, $\hat v(s_2)=2w$, chỉ cập nhật chuyển $s_1\to s_2$ có phần thưởng $0$ nhân $w$ với $1+\alpha(2\gamma-1)$ ở mỗi bước, nên $\lvert w\rvert\to\infty$ khi $\gamma>\tfrac12$ và $w_0\ne0$.
- **Mạng nơ-ron và lan truyền ngược** (kiến thức học máy; Sutton và Barto 2018, §9.7). Mạng nhiều tầng (multilayer perceptron, MLP) là hợp của các ánh xạ affine và hàm kích hoạt như ReLU, $\max(0;z)$; mạng tích chập (convolutional neural network, CNN) dùng chung trọng số trên mọi vị trí của ảnh. Lan truyền ngược (backpropagation) tính gradient của một hàm mất mát vô hướng theo mọi tham số của mạng.

**Câu hỏi ôn nhanh.**

1. Trên xe đua với $\gamma=\tfrac12$, bảng $Q=0$ và $\alpha=\tfrac14$, Q-learning dạng bảng cập nhật trên chuyển $(\mathrm M,\mathrm{nh},2,\mathrm N)$, trong đó $\mathrm M$ là Mát, $\mathrm N$ là Nóng, $\mathrm{nh}$ là nhanh. Tính mục tiêu, sai số TD và giá trị mới của $Q(\mathrm M,\mathrm{nh})$.
2. Mỗi thuật toán sau có những yếu tố nào của bộ ba bất ổn: Q-learning dạng bảng; Sarsa bán gradient với hàm tuyến tính; Q-learning bán gradient với hàm tuyến tính?
3. Cho $f(w)=\tfrac12\,(y-w^\top x)^2$ với $y$ là hằng. Tính $-\nabla_wf$ tại $w=(\tfrac58;\tfrac{33}{32})$, với $x=(0;2)$ và $y=-10$.

::: solution Lời giải câu hỏi ôn nhanh
1. Mục tiêu $2+\tfrac12\max_aQ(\mathrm N,a)=2$; sai số $2-0=2$; $Q(\mathrm M,\mathrm{nh})\leftarrow0+\tfrac14\cdot2=\tfrac12$.
2. Q-learning dạng bảng: bootstrap và học khác chính sách, không xấp xỉ hàm. Sarsa bán gradient: xấp xỉ hàm và bootstrap, học theo chính sách. Q-learning bán gradient: cả ba.
3. $-\nabla_wf=(y-w^\top x)\,x$. Ở đây $w^\top x=\tfrac{33}{16}$, $y-w^\top x=-10-\tfrac{33}{16}=-\tfrac{193}{16}$, nên $-\nabla_wf=(0;-\tfrac{193}8)$.
:::

## Bảng ký hiệu

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $\mathcal O$; $O_t$ | tập quan sát; quan sát ở bước $t$ | ảnh hay vector số thực; phần tử của $\mathcal O$ |
| $\mathcal A$; $\lvert\mathcal A\rvert$ | tập hành động; số hành động | tập hữu hạn; số nguyên dương |
| $R_{t+1}$; $\gamma$ | phần thưởng của chuyển từ $t$ sang $t+1$; hệ số chiết khấu | $\lvert R_{t+1}\rvert\le R_{\max}$; $[0,1)$ |
| $Z_{t+1}$; $U_{t+1}$ | cờ kết thúc của MDP; cờ cắt ngắn do giới hạn bước | $\{0,1\}$ |
| $\theta$; $\theta^-$; $d$ | tham số của mạng trực tuyến; tham số của mạng mục tiêu; số tham số | $\mathbb R^d$; $\mathbb R^d$; số nguyên dương |
| $\mathbf q_\theta(o)$; $Q_\theta(o,a)$ | vector giá trị hành động tại $o$; thành phần ứng với $a$ | $\mathbb R^{\lvert\mathcal A\rvert}$; $\mathbb R$ |
| $(O_i,A_i,R_i,O'_i,Z_i)$; $U_i$ | mẫu chuyển thứ $i$ của một lô; cờ cắt ngắn của nó, từ Định nghĩa 08.11 | bộ năm thành phần; $\{0,1\}$ |
| $y_i$; $q_i$; $\delta_i$ | mục tiêu; dự đoán $Q_\theta(O_i,A_i)$; sai số TD $y_i-q_i$ | $\mathbb R$ |
| $B$; $\lvert B\rvert$; $L_B(\theta)$ | lô; cỡ lô; hàm mất mát TD trên lô | tập mẫu chuyển; số nguyên dương; $[0,\infty)$ |
| $\operatorname{sg}$ | phép dừng gradient: giữ giá trị, đạo hàm bằng $0$ | ánh xạ |
| $\mathcal D$; $N$ | bộ nhớ phát lại; dung lượng của nó, tính bằng số mẫu chuyển | tập mẫu chuyển; số nguyên dương |
| $t$; $k_{\mathrm{opt}}$ | bộ đếm bước môi trường; bộ đếm bước tối ưu | số nguyên không âm |
| $N_{\mathrm{start}}$; $F$; $C$ | số mẫu chuyển tối thiểu trước bước tối ưu đầu; số bước môi trường giữa hai bước tối ưu; số bước tối ưu giữa hai lần đồng bộ | số nguyên dương |
| $\alpha$; $\varepsilon$; $b$ | bước học; xác suất khám phá của chính sách ε-tham lam; chính sách hành vi | $(0,\infty)$; $[0,1]$; chính sách |
| $g$; $\rho,\beta_1,\beta_2$; $\epsilon_{\mathrm{opt}}$ | gradient của $L_B$; hệ số suy giảm của RMSProp, Adam; hằng ổn định số | $\mathbb R^d$; $[0,1)$; $(0,\infty)$ |
| $m$; $\nu$ | trung bình trượt của $g$; trung bình trượt của $g^2$ theo từng tọa độ (RMSProp, Adam) | $\mathbb R^d$ |
| $L$ | số khung ảnh chồng thành một quan sát | số nguyên dương |

Vector viết theo cột, $(a;b)$. Trên xe đua, tham số viết $\theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ và vector giá trị $\mathbf q_\theta(o)=(Q_\theta(o,\mathrm{ch});Q_\theta(o,\mathrm{nh}))$; tên trạng thái và hành động viết chữ đứng, chữ nghiêng dành cho biến. Mạng Q thay cho $\hat q(s,a,w)$ của Bài 07, với $\theta$ ở vai của $w$; giáo trình *Học máy thống kê* viết $Q^*$ cho $q_*$.

## 1. Điều khiển từ quan sát lớn

Thuật toán 07.27 học $\hat q(s,a,w)=w_a^\top x(s)$, trong đó vector đặc trưng $x(s)$ do người thiết kế chọn trước và giữ nguyên khi học. Đặc trưng quyết định những chính sách tham lam đạt được: trên xe đua với mức nóng, mọi $w$ chỉ cho "luôn chậm" hay "luôn nhanh", trong khi chính sách tối ưu lái nhanh ở Mát và chậm ở Nóng (Ví dụ 07.13). Với quan sát là ảnh màn hình hay nhiều biến liên tục, không có sẵn một bộ đặc trưng tốt. Q-learning bán gradient còn có đủ ba yếu tố của bộ ba bất ổn, và học bán gradient khác chính sách có thể phân kỳ ngay với hàm tuyến tính (Mệnh đề 07.28). Chúng ta thay hàm tuyến tính bằng một mạng nơ-ron tự học đặc trưng từ quan sát, rồi thêm các cơ chế để việc học mạng ổn định hơn.

![Chuỗi khối đọc từ trái sang phải dưới khối bài toán "Điều khiển từ quan sát lớn": Q-learning trực tuyến với mạng, DQN với bộ nhớ phát lại và mạng mục tiêu, bộ tối ưu thích nghi, tiền xử lý ảnh Atari, rồi Tổng kết. Dưới mỗi mũi tên ghi giới hạn của khối trước mở ra khối sau.](img/lec-08/anchor-chain-deck.svg)

Khối thứ $k$ của hình ứng với mục $k$ của chương, khối Tổng kết ứng với phần Tóm tắt chương. Q-learning trực tuyến với mạng là cách làm thô; DQN sửa hai nguồn bất ổn của nó; hai khối cuối đổi cách tính bước và đổi đầu vào của DQN mà không đổi mục tiêu Q-learning.

<!-- note-topic-id: lec-08-topic-01 -->
### 1.1 Quan sát lớn và giới hạn của đặc trưng chọn tay

::: example Ví dụ 08.1 (Quan sát của trò chơi Atari; Mnih và cộng sự 2015, Methods và Extended Data Table 2, 4)
**Dữ kiện.** Máy chơi trò chơi Atari 2600 trả mỗi khung ảnh $210\times160$ điểm ảnh, bảng $128$ màu, $60$ khung mỗi giây. Sau tiền xử lý, mỗi quan sát của DQN là bốn khung gần nhất, mỗi khung $84\times84$ điểm ảnh.

**Cỡ quan sát.** $84\cdot84\cdot4=28\,224$ số. Nếu mỗi số chỉ nhận hai giá trị, số quan sát khác nhau đã là $2^{28\,224}\approx10^{8\,496}$, nên một bảng giá trị hành động không lưu được, và phần lớn quan sát gặp trong huấn luyện chưa từng gặp trước đó.

**Đặc trưng thiết kế tay.** Trên $49$ trò chơi, DQN thắng các phương pháp học tăng cường có trước ở $43$ trò; các phương pháp đó học hàm tuyến tính trên đặc trưng thiết kế bằng hiểu biết về trò chơi.

**Cùng thuật toán, khác lớp hàm.** Với cùng hai cơ chế ổn định của DQN, mạng tích chập cho điểm cao hơn một tầng tuyến tính trên đầu vào thô ở cả năm trò được thử; ở Breakout, $316{,}8$ so với $3{,}0$. Mỗi số là điểm lượt trung bình cao nhất qua các lần kiểm định trong $10^7$ khung huấn luyện, mỗi cấu hình chạy với ba bước học.
:::

![Bên trái, bảng giá trị: mỗi ô một quan sát, lưu độc lập, nhiều ô chưa có mẫu. Bên phải, mạng Q: quan sát o vào mạng, một lần tính cho một giá trị mỗi hành động, tham số theta dùng chung cho mọi quan sát.](img/lec-08/table-vs-dqn.svg)

Ở bên trái hình, một mẫu chỉ đổi đúng một ô; ở bên phải, mọi quan sát đi qua cùng tham số $\theta$, nên một cập nhật đổi giá trị ở cả những quan sát chưa gặp. Trên xe đua, số quan sát nhỏ đến mức tính tay được, nhưng đặc trưng mức nóng chọn tay vẫn giới hạn các chính sách tham lam đạt được (Ví dụ 07.13).

::: example Ví dụ 08.2 (Xe đua với quan sát mức nóng)
**Môi trường.** Nhắc lại Ví dụ 03.1 và 07.2: trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$, kết thúc); hành động chậm ($\mathrm{ch}$), nhanh ($\mathrm{nh}$); $\gamma=\tfrac12$. Tác tử không biết cột xác suất:

| $(s,a)$ | Trạng thái kế | $r$ | $p$ |
|---|---|---:|---:|
| (Mát, chậm) | Mát | $1$ | $1$ |
| (Mát, nhanh) | Mát hoặc Nóng | $2$ | $\tfrac12$ mỗi khả năng |
| (Nóng, chậm) | Mát hoặc Nóng | $1$ | $\tfrac12$ mỗi khả năng |
| (Nóng, nhanh) | Quá nhiệt | $-10$ | $1$ |

**Quan sát.** Tác tử thấy mức nóng $o(\mathrm M)=1$, $o(\mathrm N)=2$; ở Quá nhiệt lượt kết thúc nên không cần quan sát.

**Giá trị tối ưu.** Theo Ví dụ 03.10, $v_*=(v_*(\mathrm M);v_*(\mathrm N))=(\tfrac72;\tfrac52)$. Từ $q_*(s,a)=r+\gamma\,\mathbb E[v_*(S')]$:

- $q_*(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot\tfrac72=\tfrac{11}4$;
- $q_*(\mathrm M,\mathrm{nh})=2+\tfrac12\bigl(\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52\bigr)=\tfrac72$;
- $q_*(\mathrm N,\mathrm{ch})=1+\tfrac12\cdot3=\tfrac52$;
- $q_*(\mathrm N,\mathrm{nh})=-10$.

Chính sách tối ưu $\pi_*$ lái nhanh ở Mát và chậm ở Nóng.

**Hai lượt.** Lượt 1 gồm bốn chuyển $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$; lượt 2 gồm $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ (Ví dụ 07.2).

**Mốc của Bài 07.** Với $\hat q(s,a,w)=o(s)\,w_a$ và $\alpha=\tfrac14$, Q-learning bán gradient cho $w=(\tfrac58;-5)$ sau lượt 1 và $(\tfrac{51}{64};-5)$ sau lượt 2 (Ví dụ 07.17). Hiệu $\hat q(s,\mathrm{nh},w)-\hat q(s,\mathrm{ch},w)=o(s)\,(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ cùng dấu ở Mát và Nóng, nên không $w$ nào cho $\pi_*$ là chính sách tham lam.
:::

![Đồ thị chuyển của xe đua: ba nút Mát, Nóng, Quá nhiệt (kết thúc); mỗi cạnh ghi hành động chậm hay nhanh và phần thưởng, xác suất bị che. Dưới nút Mát ghi quan sát o bằng 1, dưới nút Nóng ghi o bằng 2.](img/lec-08/racing-observation-deck.svg)

Hai số dưới hai nút của hình là toàn bộ điều mà một hàm của quan sát nhìn thấy. Bảng bốn ô vẫn lưu được $q_*$, nên giới hạn ở Ví dụ 08.2 nằm ở đặc trưng mức nóng, không ở số quan sát; ở Ví dụ 08.1 giới hạn nằm ở cả hai.

<!-- note-topic-id: lec-08-topic-17 -->
### 1.2 Phát biểu bài toán

Bài toán của chương giữ mọi giả thiết của bài toán điều khiển với xấp xỉ hàm (Định nghĩa 07.2), trừ hai điểm: tác tử thấy quan sát thay cho trạng thái, và không có hàm đặc trưng chọn sẵn.

::: definition Định nghĩa 08.1 (Bài toán điều khiển từ quan sát lớn)
**Giả thiết.**

- **Môi trường:** một MDP có trạng thái kết thúc, hàm động lực $p$ không đổi theo thời gian, tác tử không đọc $p$; $\lvert R_{t+1}\rvert\le R_{\max}$ và $0\le\gamma<1$.
- **Quan sát:** ở bước $t$ tác tử thấy $O_t\in\mathcal O$, một ảnh hay một vector số thực, thay cho trạng thái; $\mathcal O$ lớn đến mức phần lớn quan sát xuất hiện không quá một lần trong dữ liệu.
- **Tính Markov của quan sát:** phân phối của phần thưởng, quan sát kế và việc lượt kết thúc, khi biết toàn bộ lịch sử tới bước $t$, chỉ phụ thuộc $(O_t,A_t)$.
- **Hành động:** tập $\mathcal A$ hữu hạn.

**Bài toán điều khiển từ quan sát lớn** đòi một hàm có tham số $Q_\theta(o,a)$, $\theta\in\mathbb R^d$, học từ tương tác mà không có hàm đặc trưng chọn trước, sao cho chính sách tham lam theo $Q_\theta$ có lợi tức kỳ vọng cao.
:::

Với giả thiết Markov, $q_*(o,a)$ là nghiệm của phương trình Bellman tối ưu viết theo quan sát, và mục tiêu Q-learning tính theo $O_{t+1}$ có ý nghĩa như ở Bài 06. Xe đua của Ví dụ 08.2 thỏa mọi giả thiết trừ chữ "lớn": $\mathcal O=\{1;2\}$. Ví dụ 08.1 không được bảo đảm thỏa giả thiết Markov, vì ngay cả bốn khung ảnh cũng có thể thiếu thông tin về trạng thái của trò chơi.

<!-- note-topic-id: lec-08-topic-21 -->
### 1.3 Ứng dụng

Các hệ thống dưới đây học giá trị bằng một mạng nơ-ron thay cho đặc trưng chọn tay:

- **DQN trên Atari 2600.** Cùng một kiến trúc, một bộ siêu tham số và đầu vào là điểm ảnh, DQN học riêng từng trò trong $49$ trò, và ở $29$ trò đạt từ $75\,\%$ điểm của người chơi chuyên nghiệp trở lên (Mnih và cộng sự 2015, tr. 529–530).
- **TD-Gammon.** Chương trình chơi backgammon của Tesauro dùng một mạng có một tầng ẩn, học giá trị bằng TD; bản đầu vào thô chỉ ngang các chương trình trước đó, bản thêm đặc trưng chuyên biệt mạnh hơn hẳn (Sutton và Barto 2018, tr. 436–437).
- **Notebook của chương.** CartPole, Lunar Lander và Flappy Bird có quan sát là vector $4$, $8$ và $12$ số thực; mạng Q là mạng nhiều tầng có hai tầng ẩn ReLU.

**Câu hỏi tự kiểm tra.**

1. Xe đua với quan sát mức nóng có là một bài toán điều khiển từ quan sát lớn theo Định nghĩa 08.1 không? Thuộc tính nào thỏa, thuộc tính nào không?
2. Với $\hat q(s,a,w)=o(s)\,w_a$ và $w=(1;2)$, chính sách tham lam ở Mát và ở Nóng là gì? Đổi $w$ thành $(3;1)$ thì sao? Vì sao không $w$ nào cho $\pi_*$?

::: solution Lời giải câu hỏi tự kiểm tra
1. Không. Môi trường, tính Markov của quan sát và tập hành động hữu hạn đều thỏa: mức nóng xác định trạng thái. Thuộc tính "lớn" không thỏa: $\mathcal O$ có hai phần tử, mỗi quan sát lặp lại ở gần như mọi lượt, và bảng bốn ô lưu đủ $q_*$.
2. Với $w=(1;2)$: $\hat q(\mathrm M,\cdot)=(1;2)$, $\hat q(\mathrm N,\cdot)=(2;4)$, chính sách tham lam chọn nhanh ở cả hai. Với $w=(3;1)$: chọn chậm ở cả hai. Hiệu $o(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ cùng dấu ở hai trạng thái vì $o(s)>0$, còn $\pi_*$ cần hiệu dương ở Mát và âm ở Nóng.
:::

Một mạng tự học đặc trưng có thể vượt giới hạn của mức nóng, nhưng muốn học nó từ các mẫu chuyển, cần viết mục tiêu Q-learning thành một hàm mất mát của tham số mạng.

## 2. Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến

Trên xe đua, một hàm của mức nóng cho đúng $q_*$ phải trả $(\tfrac{11}4;\tfrac72)$ tại $o=1$ và $(\tfrac52;-10)$ tại $o=2$, nên thứ tự giữa hai hành động phải đảo khi $o$ đi từ $1$ sang $2$.

<!-- note-topic-id: lec-08-topic-02 -->
### 2.1 Mạng Q

Một mạng nơ-ron nhận quan sát, tự tính một biểu diễn ở các tầng ẩn, rồi đưa biểu diễn đó qua một tầng ra tuyến tính có một đầu ra cho mỗi hành động. Tầng ẩn đóng vai của vector đặc trưng $x(s)$ ở Bài 07, nhưng tham số của nó được học cùng tầng ra.

::: definition Định nghĩa 08.2 (Mạng Q)
**Giả thiết.** Tập quan sát $\mathcal O$, tập hành động hữu hạn $\mathcal A$, số nguyên dương $d$.

**Mạng Q** (Q-network) là một hàm có tham số $\theta\in\mathbb R^d$ cho mỗi cặp $(o,a)\in\mathcal O\times\mathcal A$ một giá trị hành động $Q_\theta(o,a)$, với ba thuộc tính:

- **đầu vào là quan sát:** $Q_\theta(o,a)$ chỉ phụ thuộc $o$, $a$ và $\theta$, không qua một hàm đặc trưng chọn tay;
- **giá trị cho mọi hành động:** vector giá trị hành động là $\mathbf q_\theta(o)=(Q_\theta(o,a))_{a\in\mathcal A}\in\mathbb R^{\lvert\mathcal A\rvert}$;
- **tham số dùng chung, khả vi:** cùng $\theta$ cho mọi quan sát, và $Q_\theta(o,a)$ khả vi theo $\theta$ hầu khắp nơi.

Tập hành động tham lam tại $o$ là $\arg\max_{a}Q_\theta(o,a)$.
:::

Dạng thường gặp là $\mathbf q_\theta(o)=W\,h_\phi(o)+c$, trong đó $h_\phi:\mathcal O\to\mathbb R^k$ là các tầng ẩn (hidden layers) với tham số $\phi$, còn ma trận $W\in\mathbb R^{\lvert\mathcal A\rvert\times k}$ và vector $c$ là tầng ra (output layer); $\theta=(\phi,W,c)$. Một lần tính xuôi cho cả vector $\mathbf q_\theta(o)$, nên phép cực đại trong mục tiêu Q-learning và hành động tham lam đều đọc trên một vector.

![Sơ đồ mạng Q: quan sát o đi vào các tầng ẩn, tầng ẩn cho đặc trưng học được, tầng ra tuyến tính cho hai giá trị Q theta của o với chậm và với nhanh; một lần tính, tham số theta dùng chung.](img/lec-08/q-network-deck.svg)

::: example Ví dụ 08.3 (Mạng Q trên xe đua)
**Dữ kiện.** Xe đua của Ví dụ 08.2: $o(\mathrm M)=1$, $o(\mathrm N)=2$, $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$.

**Mạng hai nơ-ron ẩn.** Tầng ẩn ReLU $h(o)=(\max(0;2-o);\max(0;o-1))$ có tham số trọng số $(-1;1)$ và độ lệch $(2;-1)$. Tầng ra không độ lệch có hai hàng $u_{\mathrm{ch}}=(\tfrac{11}4;\tfrac52)$, $u_{\mathrm{nh}}=(\tfrac72;-10)$, và $Q_\theta(o,a)=u_a^\top h(o)$.

- $h(1)=(1;0)$, nên $\mathbf q_\theta(1)=(\tfrac{11}4;\tfrac72)$.
- $h(2)=(0;1)$, nên $\mathbf q_\theta(2)=(\tfrac52;-10)$.

Mạng cho đúng $q_*$, và chính sách tham lam là $\pi_*$. Đầu vào chỉ là $o$; mỗi hành động một giá trị; tám tham số dùng chung cho hai quan sát.

**Mạng nhận cặp.** Một mạng nhận $(o,a)$, với $a$ mã hóa thành một số, và trả một số $Q_\theta(o,a)$ cũng thỏa ba thuộc tính của Định nghĩa 08.2. Nó khác mạng trên ở kiến trúc: muốn có $\mathbf q_\theta(o)$, nó cần $\lvert\mathcal A\rvert$ lần tính xuôi thay cho một lần, nên chi phí của phép cực đại tăng tuyến tính theo số hành động (Mnih và cộng sự 2015, Methods). Số đầu ra được phép thay đổi: định nghĩa chỉ đòi có giá trị cho mọi hành động, không đòi một lần tính.

**Mạng giá trị trạng thái.** Mạng $\hat v(o,\theta)$ có một đầu ra không là mạng Q. Nó vi phạm thuộc tính "giá trị cho mọi hành động": không có $Q_\theta(o,\mathrm{ch})$ và $Q_\theta(o,\mathrm{nh})$ để so, nên khi không có mô hình $p$, mạng này không chọn được hành động.
:::

![Mạng hai nơ-ron ẩn ReLU trên xe đua: o bằng 1 cho tầng ẩn (1; 0) và hai giá trị 11/4, 7/2; o bằng 2 cho tầng ẩn (0; 1) và hai giá trị 5/2, âm 10, đúng q sao.](img/lec-08/q-network-racing-deck.svg)

Trong hình, tầng ẩn biến mức nóng thành chỉ thị của trạng thái, nên tầng ra học riêng hai hàng giá trị.

![Hai sơ đồ nhỏ cùng khung. Trái: mạng nhận cặp quan sát và hành động, trả một số, cần một lần tính cho mỗi hành động. Phải: mạng giá trị trạng thái nhận quan sát, trả một số, không so được hai hành động.](img/lec-08/q-network-forms-deck.svg)

Hình trên đặt cạnh nhau hai dạng còn lại của Ví dụ 08.3: mạng nhận cặp cần một lần tính cho mỗi hành động, mạng giá trị trạng thái chỉ trả một số. Mạng tích chập của DQN là một mạng Q một lần tính: đầu vào là bốn khung ảnh, đầu ra có một thành phần cho mỗi hành động hợp lệ (Mnih và cộng sự 2015, Methods), và lan truyền ngược chỉ đi qua đầu ra của hành động đã thực hiện (Sutton và Barto 2018, tr. 439).

::: corollary Hệ quả 08.3 (Hàm tuyến tính và bảng $Q$ là mạng Q không có tầng ẩn)
**Giả thiết.** $x:\mathcal O\to\mathbb R^d$ là một hàm cố định, không có tham số học; mạng Q không có tầng ẩn: $Q_\theta(o,a)=\theta_a^\top x(o)$, với $\theta$ chia thành khối $\theta_a\in\mathbb R^d$.

**Kết luận.**

- (a) Khi quan sát là trạng thái, $Q_\theta(s,a)=\hat q(s,a,w)$ của Định nghĩa 07.21 với $w=\theta$, và $\nabla_\theta Q_\theta(s,a)=e_a\otimes x(s)$, tức đặc trưng cặp $x(s,a)$ của Định nghĩa 07.21, với $e_a$ là vector đơn vị ứng với $a$.
- (b) Khi $\mathcal O$ hữu hạn và $x(o)=e_o$, $Q_\theta(o,a)=\theta_{(o,a)}$: mạng là bảng $Q$.
:::

::: proof Chứng minh
(a) Hai công thức trùng nhau từng chữ: $\hat q(s,a,w)=w_a^\top x(s)$. Đạo hàm theo khối $\theta_a$ là $x(s)$, theo các khối khác là $0$. (b) Thế $x(o)=e_o$ vào (a) và dùng Hệ quả 07.22. $\square$
:::

![Ba tập lồng nhau: bảng Q nằm trong lớp hàm tuyến tính trên đặc trưng chọn trước của Bài 07, lớp này nằm trong lớp mạng Q. Bảng ứng với đặc trưng chỉ thị, hàm tuyến tính ứng với mạng không tầng ẩn.](img/lec-08/nested-classes-deck.svg)

Ba tập lồng nhau của hình là hai lần áp Hệ quả 08.3: bảng $Q$ là trường hợp riêng của hàm tuyến tính, hàm tuyến tính là trường hợp riêng của mạng Q.

Mọi lượt chạy tay của chương dùng mạng không tầng ẩn với $x(o)=o$ trên xe đua: $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$, $\theta_0=(0;0)$. Với $\theta=(\tfrac58;-5)$, mạng này cho $\mathbf q_\theta(1)=(\tfrac58;-5)$ và $\mathbf q_\theta(2)=(\tfrac54;-10)$, đúng $\hat q$ của Ví dụ 07.13 với $w=\theta$.

Với mạng có tầng ẩn, gradient chứa tích của tham số tầng ẩn và tham số tầng ra, nên phân số lớn rất nhanh. Ví dụ 08.16 ở phần Đọc thêm tính một bước như vậy cho mạng một nơ-ron ẩn.

<!-- note-topic-id: lec-08-topic-03 -->
### 2.2 Hàm mất mát TD và phép dừng gradient

Nhắc lại: cập nhật bán gradient (Định nghĩa 07.14) giữ mục tiêu như một hằng số và chỉ lấy đạo hàm qua ước lượng hiện tại. Với mạng Q, chúng ta viết cập nhật ấy thành một bước gradient của một hàm mất mát, để dùng được lan truyền ngược và để tính trên nhiều mẫu cùng lúc. Phần "giữ như hằng số" được ghi thành một phép toán riêng.

::: definition Định nghĩa 08.4 (Hàm mất mát TD với mục tiêu dừng gradient)
**Giả thiết.** $Q_\theta$ là một mạng Q; $\gamma\in[0,1)$; một **lô** (minibatch) $B$ là một tập $\lvert B\rvert$ mẫu chuyển $(O_i,A_i,R_i,O'_i,Z_i)$, trong đó $Z_i=1$ khi $O'_i$ là quan sát kết thúc và $Z_i=0$ trong trường hợp còn lại.

**Mục tiêu** và **dự đoán** của mẫu $i$ là

$$
y_i=R_i+\gamma\,(1-Z_i)\max_{a'}Q_\theta(O'_i,a'),\qquad q_i=Q_\theta(O_i,A_i)=[\mathbf q_\theta(O_i)]_{A_i},
$$

và **sai số TD** là $\delta_i=y_i-q_i$. Phép lấy thành phần $A_i$ của vector $\mathbf q_\theta(O_i)$ là **phép chọn theo hành động**. **Phép dừng gradient** $\operatorname{sg}$ (stop-gradient) giữ nguyên giá trị và có đạo hàm bằng $0$: $\operatorname{sg}(u)=u$, $\nabla_\theta\operatorname{sg}(u)=0$. **Hàm mất mát TD** trên lô $B$ là

$$
L_B(\theta)=\frac1{2\lvert B\rvert}\sum_{i\in B}\bigl(\underbrace{\operatorname{sg}(y_i)}_{\text{(1)}}-\underbrace{q_i}_{\text{(2)}}\bigr)^2 .
$$

Số hạng (1) là mục tiêu, tính bằng $\theta$ nhưng không nhận gradient; số hạng (2) là dự đoán, nhận gradient qua đầu ra thứ $A_i$ của mạng.
:::

Với một mẫu, $L_B$ là $\tfrac12\delta^2$ của một bài toán hồi quy có nhãn $y$. Khác với hồi quy, nhãn $y_i$ đổi mỗi khi $\theta$ đổi, nên một bước giảm $L_B$ với nhãn hiện tại có thể làm sai số tính theo nhãn mới không giảm. Khi mạng có tầng ẩn, $L_B$ còn không lồi theo $\theta$. Mnih và cộng sự (2015, Methods) và hàm `F.mse_loss` của PyTorch viết bình phương sai số không có hệ số $\tfrac12$; gradient của chúng gấp đôi, nên bước học $\alpha$ ở đây ứng với $\tfrac\alpha2$ ở đó khi dùng SGD.

::: proposition Mệnh đề 08.5 (Gradient của hàm mất mát TD; lô một mẫu cho cập nhật bán gradient)
**Giả thiết.** $Q_\theta$ khả vi tại $\theta$; $B$ là một lô; $L_B$, $y_i$, $q_i$, $\delta_i$ như Định nghĩa 08.4.

**Kết luận.**

- (a) $-\nabla_\theta L_B(\theta)=\dfrac1{\lvert B\rvert}\displaystyle\sum_{i\in B}\delta_i\,\nabla_\theta q_i$, nên bước gradient với bước học $\alpha$ là $\theta\leftarrow\theta+\dfrac{\alpha}{\lvert B\rvert}\displaystyle\sum_{i\in B}\delta_i\,\nabla_\theta q_i$.
- (b) Khi $\lvert B\rvert=1$ và $Q_\theta$ là mạng không tầng ẩn của Hệ quả 08.3, bước đó là cập nhật của Q-learning bán gradient (Định nghĩa 07.26) với $w=\theta$.
:::

::: proof Chứng minh
**Đạo hàm một số hạng.** Vì $\nabla_\theta\operatorname{sg}(y_i)=0$, quy tắc dây chuyền cho

$$
\nabla_\theta\tfrac12\bigl(\operatorname{sg}(y_i)-q_i\bigr)^2=\bigl(y_i-q_i\bigr)\bigl(0-\nabla_\theta q_i\bigr)=-\delta_i\,\nabla_\theta q_i .
$$

**Lấy tổng.** Nhân với $\tfrac1{\lvert B\rvert}$ và cộng theo $i$ được (a); bước $\theta-\alpha\nabla_\theta L_B$ là công thức của (a).

**Lô một mẫu.** Với $\lvert B\rvert=1$, bước là $\theta+\alpha\,\delta\,\nabla_\theta q$. Theo Hệ quả 08.3, $\nabla_\theta q=e_{A_t}\otimes x(S_t)$, tức $x(S_t,A_t)$ của Định nghĩa 07.21; mục tiêu $y$ với $Z=1$ bằng $R$, với $Z=0$ bằng $R+\gamma\max_{a'}\hat q(S_{t+1},a',w)$, đúng mục tiêu $Y_t$ của Định nghĩa 07.26. $\square$
:::

Theo Mệnh đề 08.5(b), Q-learning bán gradient của Bài 07 là trường hợp riêng lô một mẫu của bước gradient trên $L_B$. Trên lô nhiều mẫu, bước là trung bình của các hướng bán gradient của từng mẫu.

::: example Ví dụ 08.4 (Dừng gradient trên chuyển Mát–nhanh)
**Dữ kiện.** Mạng không tầng ẩn $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ với $\theta=(\tfrac58;\tfrac12)$, tham số sau hai chuyển đầu của lượt 1 (Ví dụ 07.17); chuyển $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $Z=0$; $\gamma=\tfrac12$.

**Mục tiêu.** $\mathbf q_\theta(2)=(\tfrac54;1)$, nên $y=2+\tfrac12\cdot\tfrac54=\tfrac{21}8$.

**Dự đoán và sai số.** $q=Q_\theta(1,\mathrm{nh})=\tfrac12$; $\delta=\tfrac{21}8-\tfrac12=\tfrac{17}8$.

**Phép chọn.** $\nabla_\theta q=(0;1)$: chỉ đầu ra "nhanh" tại $o=1$ nhận gradient.

**Hướng bán gradient.** $-\nabla_\theta L_B=\delta\,\nabla_\theta q=(0;\tfrac{17}8)$; bước chỉ đổi $\theta_{\mathrm{nh}}$.

**Gradient đầy đủ.** Nếu bỏ $\operatorname{sg}$, mục tiêu cũng là hàm của $\theta$: phép cực đại ở $o=2$ đạt tại "chậm", nên $\nabla_\theta y=\gamma\cdot2\cdot(1;0)=(1;0)$. Hướng giảm của $\tfrac12\delta^2$ khi đó là $\delta\,(\nabla_\theta q-\nabla_\theta y)=\tfrac{17}8\,(-1;1)=(-\tfrac{17}8;\tfrac{17}8)$. Hướng này không là cập nhật Q-learning: nó hạ $Q_\theta(2,\mathrm{ch})$, tức hạ mục tiêu xuống gần dự đoán, dù chuyển đang xét không có dữ liệu nào về hành động chậm ở Nóng.
:::

![Mặt phẳng tham số với trục theta chậm và theta nhanh, điểm xuất phát (5/8; 1/2). Mũi tên bán gradient (0; 17/8) đi thẳng lên; mũi tên gradient đầy đủ (âm 17/8; 17/8) đi chéo lên bên trái.](img/lec-08/stop-gradient-deck.svg)

Hai mũi tên trong hình có cùng thành phần theo $\theta_{\mathrm{nh}}$; mũi tên gradient đầy đủ có thêm thành phần $-\tfrac{17}8$ theo $\theta_{\mathrm{ch}}$, đến từ đạo hàm qua mục tiêu. Trong PyTorch, mục tiêu được tính trong khối `torch.no_grad()` và phép chọn theo hành động là `gather` trên chiều hành động.

<!-- note-topic-id: lec-08-topic-20 -->
### 2.3 Q-learning trực tuyến với mạng

Cách làm thô thay hàm tuyến tính của Thuật toán 07.27 bằng một mạng Q và làm một bước gradient của $L_B$ trên lô chỉ gồm chuyển vừa thu. Theo Mệnh đề 08.5, với mạng không tầng ẩn, cách làm này cho đúng các số của Bài 07.

**Một cập nhật tính tay.** Ở bước đầu của lượt 1, $\theta=(0;0)$ và chuyển là $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $Z=0$. Mục tiêu $y=2+\tfrac12\max(0;0)=2$, dự đoán $q=0$, $L_B=\tfrac12\cdot2^2=2$, $-\nabla_\theta L_B=2\cdot(0;1)=(0;2)$, và bước học $\alpha=\tfrac14$ cho $\theta=(0;\tfrac12)$.

::: algorithm Thuật toán 08.6 (Q-learning trực tuyến với mạng, Q-HỌC-TRỰC-TUYẾN)
**Đầu vào.** Mạng Q $Q_\theta$ với cách khởi tạo $\theta_0$; hệ số chiết khấu $\gamma$; lịch khám phá $\varepsilon_k$; bước học $\alpha$; số lượt $K$.

**Đầu ra.** Tham số $\theta$.

`Q-HỌC-TRỰC-TUYẾN`$(\gamma,K)$, với $\varepsilon$ và $\alpha$ ở Đầu vào
1. $\theta\leftarrow\theta_0$.
2. Với $k=1,\dots,K$:
   1. **Bắt đầu lượt:** quan sát $O_0$; $t\leftarrow0$.
   2. **Chọn và tương tác:** $A_t\leftarrow$ `CHỌN-ε-THAM-LAM`$(\mathbf q_\theta(O_t),\varepsilon_k)$; thực hiện $A_t$, quan sát $R_{t+1}$, $O_{t+1}$, $Z_{t+1}$, $U_{t+1}$.
   3. **Mục tiêu:** $y\leftarrow$ `MỤC-TIÊU-CỰC-ĐẠI`$(R_{t+1},\mathbf q_\theta(O_{t+1}),Z_{t+1},\gamma)$.
   4. **Cập nhật:** $B_t\leftarrow\{(O_t,A_t,R_{t+1},O_{t+1},Z_{t+1})\}$; $\theta\leftarrow$ `BƯỚC-GRADIENT`$(\theta,B_t,y,\alpha)$.
   5. **Kiểm dừng lượt:** nếu $Z_{t+1}=1$ hoặc $U_{t+1}=1$, sang lượt mới; ngược lại $t\leftarrow t+1$, quay lại dòng 2.2.
3. Trả $\theta$.

`MỤC-TIÊU-CỰC-ĐẠI`$(r,\mathbf q',z,\gamma)$
1. Nếu $z=1$, trả $r$.
2. Ngược lại, trả $r+\gamma\max_a\mathbf q'_a$.

`BƯỚC-GRADIENT`$(\theta,B,y,\alpha)$
1. Với mỗi mẫu $i$ của $B$: $\delta_i\leftarrow y_i-[\mathbf q_\theta(O_i)]_{A_i}$.
2. Trả $\theta+\dfrac{\alpha}{\lvert B\rvert}\sum_i\delta_i\,\nabla_\theta Q_\theta(O_i,A_i)$.

**Chi phí mỗi chuyển.** Hai lần tính xuôi, tại $O_t$ và $O_{t+1}$, và một lần lan truyền ngược; bộ nhớ là một bộ tham số $\theta$.
:::

So với Thuật toán 07.27, hai dòng đổi: mục tiêu đọc $\max$ trên vector $\mathbf q_\theta(O_{t+1})$ và dùng cờ $Z$ thay cho câu hỏi "$S_{t+1}$ có kết thúc không"; cập nhật là bước gradient của mạng, thay cho cập nhật theo vector đặc trưng. Cờ $U$ chỉ kết thúc lượt, không đổi mục tiêu.

::: example Ví dụ 08.5 (Chạy tay Q-HỌC-TRỰC-TUYẾN trên lượt 1)
**Dữ kiện.** Xe đua của Ví dụ 08.2; mạng không tầng ẩn $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$, $\theta_0=(0;0)$; $\gamma=\tfrac12$, $\alpha=\tfrac14$; lượt 1 với các hành động đã ghi: $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ với $Z=1$. Cột cuối là mục tiêu mà chuyển Mát–nhanh $(\mathrm M,\mathrm{nh},2,\mathrm N)$ có theo $\theta$ trước bước đó.

| $t$ | Chuyển | $\max_aQ_\theta(O_{t+1},a)$ | $y_t$ (`MỤC-TIÊU-CỰC-ĐẠI`) | $\delta_t$ | $\theta$ mới (`BƯỚC-GRADIENT`) | Mục tiêu của Mát–nhanh |
|---:|---|---|---|---:|---|---|
| 0 | $\tau_0$ | $\max(0;0)=0$ | $2$ | $2$ | $(0;\tfrac12)$ | $2$ |
| 1 | $\tau_1$ | $\max(0;\tfrac12)=\tfrac12$ | $\tfrac54$ | $\tfrac54$ | $(0+\tfrac14\cdot\tfrac54\cdot2;\tfrac12)=(\tfrac58;\tfrac12)$ | $\tfrac52$ |
| 2 | $\tau_2$ | $\max(\tfrac54;1)=\tfrac54$ | $\tfrac{21}8$ | $\tfrac{17}8$ | $(\tfrac58;\tfrac12+\tfrac14\cdot\tfrac{17}8)=(\tfrac58;\tfrac{33}{32})$ | $\tfrac{21}8$ |
| 3 | $\tau_3$ | (kết thúc, $Z=1$) | $-10$ | $-\tfrac{193}{16}$ | $(\tfrac58;\tfrac{33}{32}+\tfrac14\cdot(-\tfrac{193}{16})\cdot2)=(\tfrac58;-5)$ | $\tfrac{97}{32}$ |

**Kết quả.** $\theta=(\tfrac58;-5)$, trùng $w$ của Ví dụ 07.17 sau lượt 1, vì theo Mệnh đề 08.5(b) và Hệ quả 08.3, mỗi bước ở đây là một bước của Q-learning bán gradient. Chính sách tham lam chọn chậm ở cả hai trạng thái.

**Bước ở Nóng.** Ở $o=2$, $\alpha\,o^2=\tfrac14\cdot4=1$, nên một bước trên một mẫu ở Nóng đặt $Q_\theta(2,A)$ đúng bằng mục tiêu: sau $t=3$, $Q_\theta(2,\mathrm{nh})=2\cdot(-5)=-10$. Tính chất này đến từ hai số $\alpha=\tfrac14$ và $o=2$; với số khác, một bước chỉ kéo $Q_\theta(2,A)$ về phía mục tiêu.
:::

Cột cuối của bảng cho thấy mục tiêu của cùng một chuyển Mát–nhanh đổi sau mọi bước, kể cả các bước không dùng chuyển đó. Các hàm dưới đây cài đặt Thuật toán 08.6 với mạng không tầng ẩn. `max_target` và `epsilon_greedy_action` chép lại mã của Bài 07; khi mạng có tầng ẩn, `q_net` và `grad_q` được thay bằng mạng của notebook và đạo hàm tự động.

```python fold
def q_net(theta, o, n_actions):
    # mạng Q không tầng ẩn (Hệ quả 08.3): q_θ(o) = [θ_aᵀ o với a = 0..|A|−1], một đầu ra mỗi hành động
    # o: quan sát, danh sách d số; θ: danh sách |A|·d số, khối a là θ_a = (θ[a·d], ..., θ[a·d + d − 1])
    d = len(o)
    return [sum(theta[a * d + j] * o[j] for j in range(d)) for a in range(n_actions)]
```

```python fold
def grad_q(theta, o, a, n_actions):
    # ∇_θ Q_θ(o, a) của mạng không tầng ẩn: e_a ⊗ o, khối a bằng o, mọi khối khác bằng 0
    # chỉ đầu ra của hành động a nhận gradient (phép chọn theo hành động)
    d = len(o)
    return [o[j] if b == a else 0 for b in range(n_actions) for j in range(d)]
```

```python fold
def td_loss(theta, batch, y, n_actions):
    # hàm mất mát TD trên lô B (Định nghĩa 08.4): L_B(θ) = 1/(2|B|) Σ_i (sg(y_i) − Q_θ(O_i, A_i))²
    # batch: các mẫu (O, A, R, O', Z, U); y: mục tiêu đã tính, là hằng khi lấy đạo hàm (dừng gradient)
    # trả (L_B, ∇L_B), với ∇L_B = −1/|B| Σ_i δ_i ∇Q_θ(O_i, A_i) và δ_i = y_i − Q_θ(O_i, A_i)
    nB, L, g = len(batch), 0, [0] * len(theta)
    for (o, a, *_), yi in zip(batch, y):
        delta = yi - q_net(theta, o, n_actions)[a]       # phép chọn theo hành động: q_i = [q_θ(O_i)]_{A_i}
        L += delta ** 2 / (2 * nB)
        g = [gj - delta * xj / nB for gj, xj in zip(g, grad_q(theta, o, a, n_actions))]
    return L, g
```

```python fold
def gradient_step_batch(theta, batch, y, alpha, n_actions):
    # BƯỚC-GRADIENT(θ, B, y, α): một bước SGD trên L_B, θ ← θ − α ∇L_B(θ) = θ + α/|B| Σ_i δ_i ∇Q_θ(O_i, A_i)
    # với |B| = 1 là cập nhật bán gradient của Bài 07 (Mệnh đề 08.5)
    _, g = td_loss(theta, batch, y, n_actions)
    return [tj - alpha * gj for tj, gj in zip(theta, g)]
```

```python fold
def max_target(r, q_next_row, gamma, terminal):
    # MỤC-TIÊU-CỰC-ĐẠI (Thuật toán 08.6): y = R + γ max_a' Q(O', a')
    # khi Z = 1 (O' kết thúc), y = R; q_next_row = q_θ(O'), hay q_θ⁻(O') trong DQN
    return r if terminal else r + gamma * max(q_next_row)
```

```python fold
def epsilon_greedy_action(q_row, eps, rng):
    # CHỌN-ε-THAM-LAM (Thuật toán 06.22, dùng lại): lấy mẫu A ~ π_ε(· | o) theo q_row = q_θ(o)
    # với xác suất ε chọn đều trong |A| hành động; còn lại chọn đều trong tập cực đại
    m = len(q_row)
    if rng.random() < eps:
        return rng.randrange(m)
    best = max(q_row)
    greedy_set = [a for a in range(m) if q_row[a] == best]
    return rng.choice(greedy_set)
```

```python fold
def online_q_learning(env, d, n_actions, n_episodes, gamma, eps_fn, alpha, rng):
    # Q-HỌC-TRỰC-TUYẾN (Thuật toán 08.6): một bước gradient trên lô một mẫu sau mỗi chuyển
    # mục tiêu tính bằng chính θ đang học; không có bộ nhớ phát lại, không có mạng mục tiêu
    # d: số chiều quan sát; eps_fn(k): ε của lượt thứ k; hành vi b là ε-tham lam theo q_θ
    theta = [0] * (d * n_actions)                        # θ_0 = 0
    for k in range(1, n_episodes + 1):
        o, _ = env.reset()
        while True:
            a = epsilon_greedy_action(q_net(theta, o, n_actions), eps_fn(k), rng)
            o2, r, z, u, _ = env.step(a)                 # z: cờ kết thúc, u: cờ cắt ngắn
            y = max_target(r, q_net(theta, o2, n_actions), gamma, z)     # mục tiêu theo q_θ(O'), mặt nạ Z
            theta = gradient_step_batch(theta, [(o, a, r, o2, z, u)], [y], alpha, n_actions)
            if z or u:
                break
            o = o2
    return theta
```

<!-- note-topic-id: lec-08-topic-12 -->
### 2.4 Mục tiêu di động và mẫu liền nhau

Ví dụ 08.5 dùng mỗi chuyển một lần, theo đúng thứ tự thời gian. Cách làm đó có hai hệ quả, đo được trên xe đua với cùng mạng và cùng bước học: mục tiêu đổi theo dự đoán, và các mẫu liền nhau kéo tham số về một vùng của không gian quan sát.

::: example Ví dụ 08.6 (Mục tiêu đi theo dự đoán trên chuyển Mát–nhanh)
**Dữ kiện.** Mạng không tầng ẩn, $\theta=(0;0)$, $\gamma=\tfrac12$, $\alpha=\tfrac14$; chuyển $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$ được dùng nhiều lần liền, mục tiêu tính theo $\theta$ hiện hành.

**Một bước.** Trước bước: $q=0$, $y=2$, $\delta=2$. Bước cho $\theta=(0;\tfrac12)$. Sau bước: $q=Q_\theta(1,\mathrm{nh})=\tfrac12$ và $y=2+\tfrac12\max(0;2\cdot\tfrac12)=\tfrac52$, nên sai số của chính chuyển đó vẫn là $\tfrac52-\tfrac12=2$.

**Lặp lại.** Khi $\theta_{\mathrm{ch}}=0\le\theta_{\mathrm{nh}}$, $y=2+\tfrac12\cdot2\theta_{\mathrm{nh}}=2+\theta_{\mathrm{nh}}$ và $q=\theta_{\mathrm{nh}}$, nên $\delta=2$ ở mọi bước:

| Bước | $q$ trước bước | $y$ trước bước | $\delta$ | $\theta_{\mathrm{nh}}$ sau bước |
|---:|---:|---:|---:|---:|
| 1 | $0$ | $2$ | $2$ | $\tfrac12$ |
| 2 | $\tfrac12$ | $\tfrac52$ | $2$ | $1$ |
| 3 | $1$ | $3$ | $2$ | $\tfrac32$ |

$\theta_{\mathrm{nh}}$ tăng $\tfrac12$ mỗi bước, không chặn, dù $q_*(\mathrm M,\mathrm{nh})=\tfrac72$.

**Nguyên nhân.** $y$ chứa $\max_{a'}Q_\theta(2,a')$, tính bằng cùng $\theta$ với $q$. Hệ số của $\theta_{\mathrm{nh}}$ trong $y$ là $\gamma\,o(\mathrm N)=1$, bằng hệ số của nó trong $q$ là $o(\mathrm M)=1$, nên bước tăng $q$ bao nhiêu thì tăng $y$ bấy nhiêu.
:::

![Ba cột trên trục giá trị, trước bước 1, 2, 3: q bằng 0, 1/2, 1; y bằng 2, 5/2, 3; khoảng cách giữa q và y luôn bằng 2.](img/lec-08/moving-target-deck.svg)

Qua ba cột của hình, dự đoán và mục tiêu cùng tăng $\tfrac12$ mỗi bước, nên khoảng cách giữa chúng giữ $2$.

::: example Ví dụ 08.7 (Sáu chuyển liền nhau ở Mát)
**Dữ kiện.** Sau lượt 1 của Ví dụ 08.5, $\theta=(\tfrac58;-5)$: ở Nóng, $Q_\theta(2,\mathrm{ch})=\tfrac54>Q_\theta(2,\mathrm{nh})=-10$, hành động tham lam là chậm. Giả sử một lượt khác lượt 2 của Ví dụ 08.2 bắt đầu bằng sáu chuyển liền nhau $(\mathrm M,\mathrm{nh},2,\mathrm M)$: xe chạy nhanh mà vẫn Mát. Quỹ đạo này có xác suất dương: mỗi lần chọn nhanh ở Mát, xe ở lại Mát với xác suất $\tfrac12$, và chính sách ε-tham lam chọn nhanh với xác suất ít nhất $\tfrac\varepsilon2$.

**Mỗi bước.** Khi $\theta_{\mathrm{nh}}\le\tfrac58$, phép cực đại ở Mát lấy $\theta_{\mathrm{ch}}=\tfrac58$, nên $y=2+\tfrac12\cdot\tfrac58=\tfrac{37}{16}$, $q=\theta_{\mathrm{nh}}$, và

$$
\theta_{\mathrm{nh}}\leftarrow\theta_{\mathrm{nh}}+\tfrac14\bigl(\tfrac{37}{16}-\theta_{\mathrm{nh}}\bigr),\qquad \theta_{\mathrm{nh}}^{(n)}=\tfrac{37}{16}-\tfrac{117}{16}\bigl(\tfrac34\bigr)^n .
$$

Bước thứ $n$ dùng $\theta_{\mathrm{nh}}^{(n-1)}$, nên công thức đúng với $n\le6$, vì $\theta_{\mathrm{nh}}^{(5)}\approx0{,}577\le\tfrac58$.

**Thế số.** $\theta_{\mathrm{nh}}^{(n)}$ với $n=1,\dots,6$: $-\tfrac{203}{64}$, $-\tfrac{461}{256}$, $-\tfrac{791}{1024}$, $-\tfrac5{4096}$, $\tfrac{9457}{16384}\approx0{,}577$, $\tfrac{66259}{65536}\approx1{,}011$. $\theta_{\mathrm{ch}}$ giữ $\tfrac58$ vì không mẫu nào có hành động chậm.

**Ở Nóng.** Sau bước thứ sáu, $Q_\theta(2,\mathrm{nh})=2\cdot1{,}011\approx2{,}02>Q_\theta(2,\mathrm{ch})=\tfrac54$: ở Nóng, chính sách tham lam chọn nhanh, hành động dẫn tới Quá nhiệt với phần thưởng $-10$. Giá trị $Q_\theta(2,\mathrm{nh})=-10$ học từ $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ bị xóa, dù không mẫu nào ở Nóng được dùng.

**Sau bước thứ sáu.** Phép cực đại ở Mát chuyển sang $\theta_{\mathrm{nh}}$, bước thành $\theta_{\mathrm{nh}}\leftarrow\tfrac78\theta_{\mathrm{nh}}+\tfrac12$, và nếu chuỗi tiếp tục, $\theta_{\mathrm{nh}}\to4$.
:::

![Đường theta nhanh theo số chuyển n từ 0 đến 6, đi lên từ âm 5 về phía 37/16; vạch ngang ở 5/8. Đường cắt vạch giữa n bằng 5 và n bằng 6; từ đó ở Nóng mạng chọn nhanh.](img/lec-08/correlated-drift-deck.svg)

Một tham số $\theta_{\mathrm{nh}}$ chung cho Mát và Nóng làm các mẫu ở Mát đổi hành động ở Nóng. Bảng $Q$ không có hiện tượng này: sáu mẫu ở Mát chỉ đổi ô $(\mathrm M,\mathrm{nh})$.

::: remark Nhận xét 08.7 (Hai nguồn bất ổn của Q-learning trực tuyến với mạng)
Hai ví dụ trên cho hai nguồn bất ổn, mỗi nguồn gợi một cơ chế cần thêm:

| Nguồn | Trên xe đua | Điều cần thêm |
|---|---|---|
| (a) mục tiêu di động: $y$ và $q$ dùng chung $\theta$ | $\delta(\tau_0)$ giữ $2$ sau mọi bước (Ví dụ 08.6) | mục tiêu cố định trong một thời gian |
| (b) mẫu liền nhau: các mẫu gần đây cùng một vùng quan sát | sáu bước ở Mát đổi hành động tham lam ở Nóng (Ví dụ 08.7) | trộn mẫu cũ với mẫu mới trong mỗi bước |

Cả hai nguồn đã có trong Q-learning bán gradient tuyến tính của Bài 07; mạng sâu không tạo ra chúng. Nguồn (b) gồm tương quan trong chuỗi quan sát và sự đổi phân phối dữ liệu theo chính sách; nguồn (a) là tương quan giữa giá trị hành động và mục tiêu (Mnih và cộng sự 2015, tr. 529).
:::

**Câu hỏi tự kiểm tra.**

1. Với mạng không tầng ẩn, $\theta=(0;\tfrac12)$ và chuyển $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\gamma=\tfrac12$, tính $y$, $\delta$, hướng bán gradient và hướng giảm của gradient đầy đủ.
2. Ở Ví dụ 08.5, đổi bước học thành $\alpha=\tfrac18$ ở bước $t=3$, từ $\theta=(\tfrac58;\tfrac{33}{32})$. Tính $\theta$ mới và $Q_\theta(2,\mathrm{nh})$. Mục tiêu $-10$ có còn đạt đúng không?
3. Lặp lại một bước của Ví dụ 08.6 với $\alpha=\tfrac18$. Sai số TD của $\tau_0$ sau bước bằng bao nhiêu? Giảm bước học có loại bỏ được nguồn (a) không?

::: solution Lời giải câu hỏi tự kiểm tra
1. $\mathbf q_\theta(1)=(0;\tfrac12)$, nên $y=1+\tfrac12\cdot\tfrac12=\tfrac54$; $q=Q_\theta(2,\mathrm{ch})=0$, $\delta=\tfrac54$. Phép chọn cho $\nabla_\theta q=(2;0)$, hướng bán gradient $\tfrac54(2;0)=(\tfrac52;0)$. Phép cực đại ở $o=1$ đạt tại nhanh, nên $\nabla_\theta y=\tfrac12\cdot1\cdot(0;1)=(0;\tfrac12)$, và hướng giảm của gradient đầy đủ là $\tfrac54\bigl((2;0)-(0;\tfrac12)\bigr)=(\tfrac52;-\tfrac58)$.
2. $\theta_{\mathrm{nh}}=\tfrac{33}{32}+\tfrac18\cdot(-\tfrac{193}{16})\cdot2=-\tfrac{127}{64}$, $Q_\theta(2,\mathrm{nh})=-\tfrac{127}{32}\approx-3{,}97$. Không: với $\alpha\,o^2=\tfrac12$, bước chỉ đi nửa đường từ $\tfrac{33}{16}$ tới $-10$.
3. $\theta=(0;\tfrac14)$, $q=\tfrac14$, $y=2+\tfrac12\cdot2\cdot\tfrac14=\tfrac94$, $\delta=2$. Bước tăng $q$ và $y$ cùng một lượng $\alpha\delta$, nên $\delta$ giữ $2$ với mọi $\alpha$: giảm bước học không loại bỏ nguồn (a).
:::

Trên xe đua, sai số của $\tau_0$ giữ $2$ sau mọi bước (Ví dụ 08.6), và sáu mẫu ở Mát đủ đổi hành động tham lam ở Nóng (Ví dụ 08.7).

## 3. DQN: bộ nhớ phát lại và mạng mục tiêu

DQN (Mnih và cộng sự 2013, 2015) giữ mục tiêu Q-learning và mạng Q của mục 2, rồi thêm hai cơ chế.

<!-- note-topic-id: lec-08-topic-06 -->
### 3.1 Bộ nhớ phát lại

Ở Ví dụ 08.7, sáu bước liền nhau đều dùng mẫu ở Mát. Nếu mỗi bước tối ưu còn có mẫu của những lần xe ở Nóng, các mẫu đó kéo $\theta_{\mathrm{nh}}$ về phía giá trị thấp của hành động nhanh ở Nóng. Bộ nhớ phát lại giữ các chuyển đã thu, và mỗi bước tối ưu rút ngẫu nhiên một lô từ đó, nên một lô thường trộn mẫu của nhiều vùng và nhiều thời điểm.

::: definition Định nghĩa 08.8 (Bộ nhớ phát lại)
**Giả thiết.** Dung lượng $N\ge1$ và cỡ lô $\lvert B\rvert\le N$ là số nguyên dương; mỗi mẫu chuyển là một bộ $(O,A,R,O',Z)$: quan sát, hành động, phần thưởng, quan sát kế và cờ kết thúc ($Z=1$ khi $O'$ kết thúc).

**Bộ nhớ phát lại** (experience replay) là một bộ đệm vòng $\mathcal D$ chứa tối đa $N$ mẫu chuyển, với hai phép toán:

- `LƯU-MẪU`$(\mathcal D,\tau,N)$: thêm mẫu $\tau$; khi $\lvert\mathcal D\rvert=N$, $\tau$ ghi đè mẫu cũ nhất, nên $\mathcal D$ luôn là $N$ chuyển gần nhất;
- `RÚT-LÔ`$(\mathcal D,\lvert B\rvert)$: chọn đều một tập con $\lvert B\rvert$ mẫu của $\mathcal D$, mỗi tập con có xác suất $1/\binom{\lvert\mathcal D\rvert}{\lvert B\rvert}$.

Phép rút chỉ dùng vị trí của mẫu trong bộ đệm, không dùng nội dung của mẫu.
:::

::: example Ví dụ 08.8 (Bộ nhớ phát lại trên xe đua)
**Dữ kiện.** Lượt 1 của Ví dụ 08.5: $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$; lượt 2: $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$; mạng không tầng ẩn, $\gamma=\tfrac12$, $\alpha=\tfrac14$, $\lvert B\rvert=2$.

**Bộ nhớ bốn ô.** Với $N=4$, sau lượt 1, $\mathcal D=\{\tau_0,\tau_1,\tau_2,\tau_3\}$. Có $\binom42=6$ lô hai mẫu khác nhau, mỗi lô có xác suất $\tfrac16$. Chuyển đầu của lượt 2 ghi đè $\tau_0$.

**Bộ nhớ sáu ô.** Với $N=6$, hai lượt có $4+3=7$ chuyển: sáu chuyển đầu lấp đầy sáu ô, và chuyển cuối của lượt 2 ghi đè $\tau_0$. Dung lượng chỉ đổi thời gian một mẫu ở lại trong bộ nhớ.

**Bộ nhớ một ô.** Với $N=1$ và $\lvert B\rvert=1$, lô luôn là chuyển vừa thu: bộ nhớ không trộn gì, và bước tối ưu là bước của Thuật toán 08.6.

**Lô trộn.** Giả sử $\theta=(\tfrac58;\tfrac{33}{32})$, tham số sau bước $t=2$ của Ví dụ 08.5, và mục tiêu tính bằng chính $\theta$; khi đó ở Nóng $Q_\theta(2,\mathrm{nh})=\tfrac{33}{16}>Q_\theta(2,\mathrm{ch})=\tfrac54$, hành động tham lam là nhanh. Giả sử bộ nhớ bốn ô chứa, theo thứ tự lưu, một chuyển $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ có từ trước, rồi $\tau_0$, $\tau_1$, $\tau_2$ của lượt 1. Lô rút được là $\{(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{nh},-10,\mathrm Q)\}$:

- $y_1=2+\tfrac12\max(\tfrac54;\tfrac{33}{16})=\tfrac{97}{32}$, $q_1=\tfrac{33}{32}$, $\delta_1=2$;
- $y_2=-10$, $q_2=\tfrac{33}{16}$, $\delta_2=-\tfrac{193}{16}$;
- $\theta_{\mathrm{nh}}\leftarrow\tfrac{33}{32}+\tfrac14\cdot\tfrac12\bigl(2\cdot1-\tfrac{193}{16}\cdot2\bigr)=-\tfrac{111}{64}$, $\theta_{\mathrm{ch}}$ giữ $\tfrac58$.

Ở Nóng, $Q_\theta(2,\mathrm{nh})=-\tfrac{111}{32}<\tfrac54$: hành động tham lam trở về chậm.

**Lô của hai chuyển mới nhất.** Trên cùng bộ nhớ, lô $\{\tau_1,\tau_2\}=\{(\mathrm N,\mathrm{ch},1,\mathrm M),(\mathrm M,\mathrm{nh},2,\mathrm N)\}$ gồm hai chuyển gần nhất. Quy tắc luôn lấy hai chuyển mới nhất không là phép rút đều của Định nghĩa 08.8: lô nó cho luôn là một đoạn của chuỗi liền nhau. Trên cùng $\theta$, sai số của Nóng–chậm là $1+\tfrac12\cdot\tfrac{33}{32}-\tfrac54=\tfrac{17}{64}$, của Mát–nhanh là $2$; bước cho $\theta=(\tfrac{177}{256};\tfrac{41}{32})$, và $\theta_{\mathrm{nh}}$ tiếp tục tăng; ở Nóng, hành động tham lam vẫn là nhanh.

**Trên Atari.** DQN dùng bộ nhớ $10^6$ chuyển gần nhất và lô $\lvert B\rvert=32$ (Mnih và cộng sự 2015, Extended Data Table 1).
:::

![Bộ đệm vòng bốn ô chứa tau 0 đến tau 3 sau lượt 1, con trỏ ghi chỉ vào ô của tau 0, ô cũ nhất. Bên dưới, sáu lô hai mẫu, mỗi lô ghi xác suất 1/6.](img/lec-08/replay-ring-deck.svg)

![Hai bộ đệm bốn ô cạnh nhau, xếp theo thời gian lưu: Nóng–nhanh–quá nhiệt có từ trước, Mát–nhanh, Nóng–chậm, Mát–nhanh; các ô được rút tô màu. Bên trái: lô rút đều gồm Mát–nhanh và Nóng–nhanh–quá nhiệt cho theta nhanh âm 111/64, ở Nóng mạng lại chọn chậm. Bên phải: lô hai chuyển mới nhất cho theta nhanh 41/32, tiếp tục tăng.](img/lec-08/replay-batches-deck.svg)

Ở hình thứ nhất, con trỏ ghi chỉ vào ô của $\tau_0$, ô bị ghi đè đầu tiên. Hình thứ hai đặt hai lô trên cùng một bộ đệm: lô trộn có mẫu kết thúc ở Nóng và sửa hành động tham lam ở đó, còn lô liền nhau chỉ có mẫu của đoạn đường gần nhất. Bộ nhớ không tạo ra mẫu độc lập cùng phân phối: các mẫu trong $\mathcal D$ vẫn do chuỗi tương tác sinh ra, và phép rút đều chỉ làm các mẫu trong một lô ít liền nhau hơn.

Mỗi mẫu trong $\mathcal D$ do hành vi của một phiên bản $\theta$ cũ sinh ra, còn mục tiêu đánh giá chính sách tham lam theo tham số hiện hành. Ký hiệu $\theta^-$ là tham số tính phần bootstrap của mục tiêu, giữ cố định khi khớp lô; ở Thuật toán 08.6, $\theta^-=\theta$. Chúng ta cần biết mục tiêu tính trên mẫu cũ có cùng kỳ vọng có điều kiện như trên mẫu vừa thu không.

<!-- note-topic-id: lec-08-topic-19 -->
::: proposition Mệnh đề 08.9 (Mục tiêu một bước không phụ thuộc hành vi đã sinh mẫu)
**Giả thiết.**

- Quan sát Markov (Định nghĩa 08.1) và động lực không đổi: khi biết $(O_t,A_t)$, phân phối của $(R_{t+1},O_{t+1},Z_{t+1})$ là một $p(\cdot\mid O_t,A_t)$ không đổi theo thời gian.
- Hành vi chọn $A_t$ chỉ dựa trên lịch sử tới bước $t$, kể cả tham số $\theta_t$ học từ lịch sử đó, và một nguồn ngẫu nhiên độc lập với môi trường.
- Mẫu $(O_i,A_i,R_i,O'_i,Z_i)$ rút đều từ $\mathcal D$; tham số $\theta^-$ của mục tiêu không phụ thuộc phần tiếp nối $(R_i,O'_i,Z_i)$ của mẫu $i$, ví dụ là hằng cho trước.

**Kết luận.** Với mọi $(o,a)$ có xác suất dương,

$$
\mathbb E\bigl[y_i\mid O_i=o,A_i=a\bigr]=\mathbb E_{(R,O',Z)\sim p(\cdot\mid o,a)}\Bigl[R+\gamma(1-Z)\max_{a'}Q_{\theta^-}(O',a')\Bigr],
$$

trong đó $y_i=R_i+\gamma(1-Z_i)\max_{a'}Q_{\theta^-}(O'_i,a')$. Vế phải không phụ thuộc phiên bản hành vi đã ghi mẫu.
:::

::: proof Chứng minh
**Một mẫu khi được ghi.** Mẫu ghi tại bước $t$ có $A_t$ chọn từ lịch sử và nguồn ngẫu nhiên riêng, không dùng $(R_{t+1},O_{t+1},Z_{t+1})$ chưa xảy ra. Theo giả thiết thứ nhất, khi biết $O_t=o$, $A_t=a$ và lịch sử, phần tiếp nối có phân phối $p(\cdot\mid o,a)$, chung cho mọi $\theta_t$.

**Phép rút.** Phép rút đều chọn vị trí mà không nhìn nội dung mẫu, nên khi biết mẫu rút được có $(O_i,A_i)=(o,a)$, bộ $(R_i,O'_i,Z_i)$ vẫn có phân phối $p(\cdot\mid o,a)$.

**Kỳ vọng.** Vì $\theta^-$ không phụ thuộc $(R_i,O'_i,Z_i)$, khi biết $\theta^-$, $y_i$ là một hàm xác định của $(R_i,O'_i,Z_i)$; lấy kỳ vọng theo $p(\cdot\mid o,a)$ được vế phải. $\square$
:::

Trong DQN, $\theta^-$ là bản sao của $\theta$ đã học trên chính $\mathcal D$, có thể cả trên mẫu $i$. Giả thiết về $\theta^-$ thỏa cho mọi mẫu ghi sau lần đồng bộ gần nhất, vì phần tiếp nối của mẫu đó xảy ra khi $\theta^-$ đã cố định; với mẫu ghi trước đó, Mệnh đề 08.9 là một xấp xỉ.

Q-learning với bộ nhớ không cần tỉ số lấy mẫu quan trọng (Định nghĩa 06.27) vì hai lẽ. Hành động $A_i$ là đối số của $Q_\theta(O_i,A_i)$, nên xác suất hành vi chọn nó không vào mục tiêu. Phần tiếp nối ở $O'_i$ được tính trọn bằng phép cực đại, nên không hành động nào sau $A_i$ được lấy từ hành vi. Trên xe đua, $\tau_2$ do hành vi ε-tham lam theo $\theta=(\tfrac58;\tfrac12)$ sinh ra; khi được rút ở một bước tối ưu sau, mục tiêu của nó tính lại theo $\theta^-$ hiện hành.

Hành vi vẫn quyết định tần suất của từng cặp $(O_i,A_i)$ trong $\mathcal D$, tức trọng số của cặp đó khi khớp $Q_\theta$; với tham số dùng chung, trọng số này là thành phần học khác chính sách của bộ ba bất ổn. Bộ nhớ thêm một nguồn khác chính sách thứ hai bên cạnh hành vi ε-tham lam: dữ liệu của các phiên bản $\theta$ cũ.

Khi quan sát không Markov, như một khung ảnh Atari, cùng một $o$ ứng với nhiều trạng thái ẩn mà tỉ lệ của chúng phụ thuộc hành vi; giả thiết thứ nhất của Mệnh đề 08.9 khi đó không thỏa, và mệnh đề không áp.

<!-- note-topic-id: lec-08-topic-04 -->
### 3.2 Mạng mục tiêu

Ở Ví dụ 08.6, mục tiêu tăng cùng dự đoán vì cả hai dùng một $\theta$. Nếu phần bootstrap của mục tiêu dùng một bản sao của $\theta$ đứng yên trong một thời gian, mỗi bước tối ưu trong thời gian đó là một bước hồi quy về nhãn cố định.

::: definition Định nghĩa 08.10 (Mạng mục tiêu)
**Giả thiết.** Mạng Q $Q_\theta$; chu kỳ đồng bộ $C\ge1$ là số nguyên; $k_{\mathrm{opt}}$ đếm số bước tối ưu đã làm.

**Mạng mục tiêu** (target network) là mạng cùng kiến trúc $Q_{\theta^-}$, với tham số $\theta^-$ cập nhật theo ba quy tắc:

- khi khởi tạo, $\theta^-\leftarrow\theta$;
- $\theta^-$ không đổi khi $\theta$ được cập nhật;
- sau mỗi bước tối ưu làm $k_{\mathrm{opt}}$ chia hết cho $C$, gán $\theta^-\leftarrow\theta$ (đồng bộ).
:::

::: example Ví dụ 08.9 (Mục tiêu cố định trên chuyển Mát–nhanh)
**Dữ kiện.** Như Ví dụ 08.6: $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$ dùng nhiều lần liền từ $\theta=(0;0)$, $\gamma=\tfrac12$, $\alpha=\tfrac14$; nay mục tiêu tính bằng $\theta^-=(0;0)$, không đồng bộ trong ba bước.

**Ba bước.** $y=2+\tfrac12\max_aQ_{\theta^-}(2,a)=2$ ở mọi bước. Bước $\theta_{\mathrm{nh}}\leftarrow\theta_{\mathrm{nh}}+\tfrac14(2-\theta_{\mathrm{nh}})$ cho

| Bước | $y$ | $\delta$ | $\theta_{\mathrm{nh}}$ sau bước |
|---:|---:|---:|---:|
| 1 | $2$ | $2$ | $\tfrac12$ |
| 2 | $2$ | $\tfrac32$ | $\tfrac78$ |
| 3 | $2$ | $\tfrac98$ | $\tfrac{37}{32}$ |

**Kết quả.** $\theta_{\mathrm{nh}}-2$ nhân $\tfrac34$ sau mỗi bước, nên trong chu kỳ, $\theta_{\mathrm{nh}}$ tiến về nhãn $2$. Sau bước đầu, $\delta$ giảm từ $2$ xuống $\tfrac32$, trong khi ở Ví dụ 08.6 nó giữ $2$.

**Đồng bộ mỗi bước.** Với $C=1$, $\theta^-$ bằng $\theta$ trước mỗi bước, nên mục tiêu lại đổi sau mỗi bước và các số trùng Ví dụ 08.6: $C=1$ là trường hợp không có mạng mục tiêu.

**Mạng khác kiến trúc.** Một mạng nhỏ hơn dùng để tính mục tiêu không là mạng mục tiêu theo Định nghĩa 08.10: phép gán $\theta^-\leftarrow\theta$ không xác định khi hai mạng khác kiến trúc.
:::

![Hai đường theo bộ đếm bước tối ưu. Tham số theta đổi ở mọi bước; tham số theta trừ là đường bậc thang, chỉ nhảy lên bằng theta ở các mốc 0, C, 2C.](img/lec-08/target-network-timeline.svg)

Đường bậc thang trong hình là mục tiêu của DQN: nó đổi theo từng đợt, mỗi đợt $C$ bước tối ưu. Giữa hai mốc, mạng trực tuyến giải một bài toán hồi quy với nhãn cố định; tại mỗi mốc, nhãn của mọi mẫu đổi cùng lúc.

Để viết mục tiêu của DQN, mỗi mẫu cần đủ thông tin cho cả mục tiêu lẫn việc đặt lại môi trường. Một lượt có thể dừng vì MDP tới trạng thái kết thúc, hay vì giới hạn số bước của môi trường; chỉ trường hợp đầu làm giá trị phần tiếp nối bằng $0$.

<!-- note-topic-id: lec-08-topic-05 -->
::: definition Định nghĩa 08.11 (Mẫu chuyển sáu thành phần và mục tiêu DQN)
**Mẫu chuyển** của DQN là bộ $(O,A,R,O',Z,U)$: quan sát, hành động, phần thưởng, quan sát kế, **cờ kết thúc** $Z$ ($Z=1$ khi $O'$ là quan sát của trạng thái kết thúc của MDP) và **cờ cắt ngắn** $U$ ($U=1$ khi lượt dừng vì giới hạn số bước, $O'$ không kết thúc). Lượt mới bắt đầu khi $Z=1$ hoặc $U=1$.

**Mục tiêu DQN** của mẫu $i$ là

$$
y_i=R_i+\gamma\,(1-Z_i)\max_{a'}Q_{\theta^-}(O'_i,a').
$$

Cờ $U_i$ không vào mục tiêu: khi $U_i=1$ và $Z_i=0$, mục tiêu vẫn bootstrap tại $O'_i$.
:::

Với $\theta^-=\theta$, mục tiêu DQN là mục tiêu của Định nghĩa 08.4. Trên xe đua, chỉ $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ có $Z=1$, nên $y=-10$ với mọi $\theta^-$.

<!-- note-topic-id: lec-08-topic-10 -->
### 3.3 Thuật toán DQN và cài đặt

DQN tương tự Q-learning trực tuyến với mạng nhưng khác ở hai chỗ: lô của mỗi bước tối ưu rút từ bộ nhớ thay cho chuyển vừa thu, và mục tiêu tính bằng $\theta^-$ thay cho $\theta$. Vì thế DQN có hai bộ đếm: $t$ đếm bước môi trường, mỗi bước thêm một mẫu vào $\mathcal D$; $k_{\mathrm{opt}}$ đếm bước tối ưu, mỗi bước đổi $\theta$ và có thể đồng bộ $\theta^-$.

::: example Ví dụ 08.10 (Một bước DQN trên một lô)
**Dữ kiện.** Xe đua, mạng không tầng ẩn; bộ nhớ chứa $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$ và $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$; $\theta=\theta^-=(0;0)$, $\gamma=\tfrac12$, $\alpha=\tfrac14$; lô rút được $\{\tau_0,\tau_1\}$.

**Mục tiêu theo $\theta^-$.** $y=(2+\tfrac12\cdot0;\,1+\tfrac12\cdot0)=(2;1)$.

**Dự đoán và sai số.** $q=(0;0)$, $\delta=(2;1)$.

**Bước.** Gradient của dự đoán là $(0;1)$ cho $\tau_0$ (nhanh, $o=1$) và $(2;0)$ cho $\tau_1$ (chậm, $o=2$), nên

$$
\theta\leftarrow(0;0)+\tfrac14\cdot\tfrac12\bigl[2\,(0;1)+1\,(2;0)\bigr]=(\tfrac14;\tfrac14).
$$
:::

::: algorithm Thuật toán 08.12 (Mạng Q sâu, DQN)
**Đầu vào.** Mạng Q $Q_\theta$ với cách khởi tạo $\theta_0$; $\gamma$; lịch khám phá $\varepsilon_t$; bước học $\alpha$; dung lượng $N$; cỡ lô $\lvert B\rvert$; $N_{\mathrm{start}}\ge\lvert B\rvert$; $F$; $C$; ngân sách $T$ bước môi trường.

**Đầu ra.** Tham số $\theta$.

`DQN`$(T)$, với các tham số khác ở Đầu vào
1. $\theta\leftarrow\theta_0$; $\theta^-\leftarrow\theta$; $\mathcal D\leftarrow\varnothing$; $k_{\mathrm{opt}}\leftarrow0$; quan sát $O$.
2. Với $t=1,\dots,T$:
   1. **Chọn và tương tác:** $A\leftarrow$ `CHỌN-ε-THAM-LAM`$(\mathbf q_\theta(O),\varepsilon_t)$; thực hiện $A$, quan sát $R$, $O'$, $Z$, $U$.
   2. **Lưu:** `LƯU-MẪU`$(\mathcal D,(O,A,R,O',Z,U),N)$.
   3. **Đặt lại:** nếu $Z=1$ hoặc $U=1$, bắt đầu lượt mới và gán cho $O$ quan sát đầu của lượt đó; ngược lại $O\leftarrow O'$.
   4. **Tối ưu:** nếu $\lvert\mathcal D\rvert\ge N_{\mathrm{start}}$ và $t\bmod F=0$:
      1. $B\leftarrow$ `RÚT-LÔ`$(\mathcal D,\lvert B\rvert)$;
      2. $y_i\leftarrow$ `MỤC-TIÊU-DQN`$(R_i,O'_i,Z_i,\theta^-,\gamma)$ với mỗi mẫu $i$ của $B$;
      3. $\theta\leftarrow$ `BƯỚC-GRADIENT`$(\theta,B,y,\alpha)$; $k_{\mathrm{opt}}\leftarrow k_{\mathrm{opt}}+1$;
      4. `ĐỒNG-BỘ`$(\theta^-,\theta,k_{\mathrm{opt}},C)$.
3. Trả $\theta$.

`MỤC-TIÊU-DQN`$(r,o',z,\theta^-,\gamma)$: `MỤC-TIÊU-CỰC-ĐẠI`$(r,\mathbf q_{\theta^-}(o'),z,\gamma)$ của Thuật toán 08.6.

`ĐỒNG-BỘ`$(\theta^-,\theta,k_{\mathrm{opt}},C)$: nếu $k_{\mathrm{opt}}\bmod C=0$, gán $\theta^-\leftarrow\theta$.

`LƯU-MẪU`, `RÚT-LÔ` như Định nghĩa 08.8; `BƯỚC-GRADIENT` như Thuật toán 08.6.
:::

![Hai vòng của DQN. Vòng thu thập tăng t: môi trường, chọn hành động ε-tham lam theo mạng theta, lưu mẫu vào bộ nhớ D. Vòng tối ưu tăng k opt: rút đều một lô B từ D, tính mục tiêu bằng mạng mục tiêu theta trừ, bước gradient cho theta, đồng bộ theta trừ sau mỗi C bước tối ưu.](img/lec-08/dqn-training-loop.svg)

Trong hình, vòng thu thập chạy mỗi bước môi trường, còn vòng tối ưu chỉ chạy khi bộ nhớ đủ $N_{\mathrm{start}}$ mẫu và $t$ chia hết cho $F$. Trong một bước tối ưu, thứ tự là cập nhật $\theta$, tăng $k_{\mathrm{opt}}$, rồi kiểm đồng bộ.

::: example Ví dụ 08.11 (Chạy tay DQN trên lượt 1)
**Dữ kiện.** Xe đua, mạng không tầng ẩn, $\theta_0=(0;0)$, $\gamma=\tfrac12$, $\alpha=\tfrac14$; lượt 1 với các hành động đã ghi: $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ với $Z=1$; bộ nhớ rỗng lúc đầu; $N=4$, $\lvert B\rvert=2$, $N_{\mathrm{start}}=2$, $F=1$, $C=2$. Các lô rút được lần lượt là $\{\tau_0,\tau_1\}$, $\{\tau_1,\tau_2\}$, $\{\tau_0,\tau_3\}$. Ở bước môi trường $t$, `LƯU-MẪU` thêm $\tau_{t-1}$.

| $t$ | $\lvert\mathcal D\rvert$ | Lô (`RÚT-LÔ`) | $y$ (`MỤC-TIÊU-DQN`) | $q$ | $\delta$ | $\theta$ sau bước (`BƯỚC-GRADIENT`) | $k_{\mathrm{opt}}$, `ĐỒNG-BỘ` |
|---:|---:|---|---|---|---|---|---|
| 1 | 1 | (chưa tối ưu) | | | | $(0;0)$ | $0$ |
| 2 | 2 | $\{\tau_0,\tau_1\}$ | $(2;1)$ | $(0;0)$ | $(2;1)$ | $(\tfrac14;\tfrac14)$ | $1$ |
| 3 | 3 | $\{\tau_1,\tau_2\}$ | $(1;2)$ | $(\tfrac12;\tfrac14)$ | $(\tfrac12;\tfrac74)$ | $(\tfrac38;\tfrac{15}{32})$ | $2$, $\theta^-\leftarrow(\tfrac38;\tfrac{15}{32})$ |
| 4 | 4 | $\{\tau_0,\tau_3\}$ | $(\tfrac{79}{32};-10)$ | $(\tfrac{15}{32};\tfrac{15}{16})$ | $(2;-\tfrac{175}{16})$ | $(\tfrac38;-\tfrac{129}{64})$ | $3$ |

**Bước $t=3$.** Mục tiêu dùng $\theta^-=(0;0)$: $y=(1+0;\,2+0)=(1;2)$. Bước là $\theta+\tfrac18\bigl[\tfrac12\,(2;0)+\tfrac74\,(0;1)\bigr]=(\tfrac14+\tfrac18;\tfrac14+\tfrac7{32})=(\tfrac38;\tfrac{15}{32})$; `ĐỒNG-BỘ` gán $\theta^-\leftarrow\theta$ vì $k_{\mathrm{opt}}=2$ chia hết cho $C=2$.

**Bước $t=4$.** Với $\theta^-=(\tfrac38;\tfrac{15}{32})$, $\mathbf q_{\theta^-}(2)=(\tfrac34;\tfrac{15}{16})$, nên $y_0=2+\tfrac12\cdot\tfrac{15}{16}=\tfrac{79}{32}$; $\tau_3$ có $Z=1$, $y_3=-10$. Bước theo $\theta_{\mathrm{nh}}$ là $\tfrac18\bigl(2\cdot1-\tfrac{175}{16}\cdot2\bigr)=-\tfrac{159}{64}$, nên $\theta_{\mathrm{nh}}=\tfrac{30}{64}-\tfrac{159}{64}=-\tfrac{129}{64}$.

**Kết quả.** DQN cho $\theta=(\tfrac38;-\tfrac{129}{64})\approx(0{,}375;-2{,}02)$, Q-learning trực tuyến cho $(\tfrac58;-5)$. Ở DQN, mẫu kết thúc chiếm một nửa lô, nên mẫu này không còn đặt $\theta_{\mathrm{nh}}$ về $-5$, tức $Q_\theta(2,\mathrm{nh})$ về $-10$, trong một bước. Chính sách tham lam của cả hai chọn chậm ở cả hai trạng thái; theo Ví dụ 08.2, mạng không tầng ẩn không cho được $\pi_*$.
:::

Q-learning trực tuyến là trường hợp riêng của DQN: bộ nhớ một ô và đồng bộ sau mỗi bước.

::: corollary Hệ quả 08.13 (Q-learning trực tuyến là DQN với bộ nhớ một mẫu và đồng bộ mỗi bước)
**Giả thiết.** Thuật toán 08.12 với $N=1$, $\lvert B\rvert=1$, $N_{\mathrm{start}}=1$, $F=1$, $C=1$; cùng mạng, cùng $\theta_0$, cùng giá trị $\varepsilon$ ở mỗi bước môi trường (ví dụ $\varepsilon$ hằng) và cùng nguồn ngẫu nhiên với Thuật toán 08.6.

**Kết luận.** Hai thuật toán chọn cùng hành động và cho cùng $\theta$ sau mỗi bước môi trường.
:::

::: proof Chứng minh
Với $N=1$, sau khi lưu, $\mathcal D$ chỉ chứa chuyển vừa thu; $N_{\mathrm{start}}=1$ và $F=1$ làm mỗi bước môi trường có đúng một bước tối ưu, trên lô gồm chuyển đó. Với $C=1$, sau mỗi bước tối ưu $\theta^-\leftarrow\theta$, nên trước bước tối ưu kế, $\theta^-$ bằng $\theta$ hiện hành, và `MỤC-TIÊU-DQN` cho đúng mục tiêu của Thuật toán 08.6. Quy nạp theo $t$: cùng $\theta$ cho cùng hành động, cùng mục tiêu và cùng bước. $\square$
:::

Trên xe đua, DQN với cấu hình của Hệ quả 08.13 cho $(\tfrac58;-5)$ sau lượt 1 và $(\tfrac{51}{64};-5)$ sau lượt 2, đúng các số của Ví dụ 08.5 và Ví dụ 07.17. Các hàm dưới đây cài đặt Thuật toán 08.12; `train_dqn` dùng lại `epsilon_greedy_action`, `gradient_step_batch` và `max_target` của Thuật toán 08.6.

```python fold
class Replay:
    # bộ nhớ phát lại D (Định nghĩa 08.8): bộ đệm vòng dung lượng N; khi đầy, mẫu mới ghi đè mẫu cũ nhất
    def __init__(self, N):
        self.N, self.data, self.k = N, [], 0             # k: ô ghi tiếp theo khi bộ nhớ đã đầy

    def add(self, tau):                                  # LƯU-MẪU(D, τ, N); τ = (O, A, R, O', Z, U)
        if len(self.data) < self.N:
            self.data.append(tau)
        else:
            self.data[self.k] = tau
        self.k = (self.k + 1) % self.N

    def sample(self, size, rng):                         # RÚT-LÔ(D, |B|): rút đều |B| mẫu khác nhau
        return rng.sample(self.data, size)

    def __len__(self):
        return len(self.data)
```

```python fold
def dqn_target(r, o2, z, theta_tgt, gamma, n_actions):
    # MỤC-TIÊU-DQN(R, O', Z, θ⁻, γ): y = R + γ (1 − Z) max_a' Q_θ⁻(O', a')
    # là MỤC-TIÊU-CỰC-ĐẠI của Thuật toán 08.6 với mạng mục tiêu θ⁻; cờ cắt ngắn U không vào mục tiêu
    return max_target(r, q_net(theta_tgt, o2, n_actions), gamma, z)
```

```python fold
def train_dqn(env, d, n_actions, T, gamma, eps_fn, alpha, N, B, N_start, F, C, rng):
    # DQN (Thuật toán 08.12): bộ nhớ phát lại dung lượng N, lô |B| = B mẫu, mạng mục tiêu θ⁻
    # T: ngân sách bước môi trường; eps_fn(t): ε ở bước t; tối ưu khi |D| ≥ N_start và t mod F = 0
    theta = [0] * (d * n_actions)
    theta_tgt, D, k_opt = list(theta), Replay(N), 0     # θ⁻ ← θ; k_opt: bộ đếm bước tối ưu
    o, _ = env.reset()
    for t in range(1, T + 1):                            # t: bộ đếm bước môi trường
        a = epsilon_greedy_action(q_net(theta, o, n_actions), eps_fn(t), rng)
        o2, r, z, u, _ = env.step(a)
        D.add((o, a, r, o2, z, u))                       # LƯU-MẪU: O' lưu trước khi đặt lại
        o = env.reset()[0] if z or u else o2             # đặt lại khi Z ∨ U
        if len(D) >= N_start and t % F == 0:
            batch = D.sample(B, rng)                     # RÚT-LÔ
            y = [dqn_target(r_, o2_, z_, theta_tgt, gamma, n_actions) for _, _, r_, o2_, z_, _ in batch]
            theta = gradient_step_batch(theta, batch, y, alpha, n_actions)
            k_opt += 1
            if k_opt % C == 0:                           # ĐỒNG-BỘ: θ⁻ ← θ sau mỗi C bước tối ưu
                theta_tgt = list(theta)
    return theta
```

::: remark Nhận xét 08.14 (Cài đặt DQN)
- **Hai cờ.** Giao diện Gymnasium mà notebook dùng trả hai cờ `terminated` và `truncated`, tức $Z$ và $U$. Lượt mới bắt đầu khi $Z=1$ hoặc $U=1$; mục tiêu chỉ nhân với $1-Z$. Dùng $1-\max(Z,U)$ trong mục tiêu là đặt giá trị $0$ cho một quan sát chưa kết thúc.
- **Quan sát cuối.** Mẫu phải lưu $O'$ của bước vừa làm trước khi môi trường đặt lại, vì quan sát đầu của lượt mới không là quan sát kế của chuyển cuối.
- **Phép chọn và dừng gradient.** Dự đoán là `q_net(obs).gather(1, act)`, chỉ đầu ra của hành động đã làm nhận gradient; mục tiêu tính trong `torch.no_grad()` bằng mạng $\theta^-$.
- **Hai bộ đếm.** $\varepsilon_t$ giảm theo $t$; điều kiện $t\bmod F=0$ dùng $t$; đồng bộ dùng $k_{\mathrm{opt}}$. Với $F>1$, $C$ bước tối ưu ứng với $C\,F$ bước môi trường.
- **Chờ đủ mẫu.** Bước tối ưu đầu chỉ chạy khi $\lvert\mathcal D\rvert\ge N_{\mathrm{start}}$, để lô đầu không gồm toàn mẫu của vài bước đầu.
- **Đánh giá.** Chính sách được đánh giá trên các lượt riêng, không cập nhật, với $\varepsilon$ nhỏ như $0{,}05$, trên nhiều hạt giống (seed); lợi tức của các lượt huấn luyện còn chứa hành động khám phá.
- **Khác notebook.** Hàm `dqn_loss` của notebook lấy trung bình bình phương sai số, không có $\tfrac12$, nên gradient gấp đôi gradient của $L_B$; lớp `Replay` của notebook rút lô có hoàn lại, còn Định nghĩa 08.8 rút không hoàn lại.
:::

::: example Ví dụ 08.12 (Hai nhịp của DQN với cấu hình Atari; Mnih và cộng sự 2015, Methods và Extended Data Table 1)
**Dữ kiện.**

| Ký hiệu | Nghĩa | Giá trị |
|---|---|---|
| $\gamma$ | hệ số chiết khấu | $0{,}99$ |
| $T$ | ngân sách huấn luyện, tính bằng bước môi trường | $5\cdot10^7$ |
| $N$ | dung lượng bộ nhớ | $10^6$ chuyển gần nhất |
| $\lvert B\rvert$ | cỡ lô | $32$ |
| $N_{\mathrm{start}}$ | số chuyển trước bước tối ưu đầu, thu bằng chính sách đều ngẫu nhiên | $5\cdot10^4$ |
| $F$ | số hành động giữa hai bước tối ưu | $4$ |
| | số khung thô lặp lại mỗi hành động | $4$ |
| $C$ | số bước tối ưu giữa hai lần đồng bộ | $10^4$ |
| $\varepsilon_t$ | giảm tuyến tính trong $10^6$ bước đầu | $1\to0{,}1$ |

**Đơn vị.** Bài báo ghi $T$, $N$, $N_{\mathrm{start}}$ và lịch $\varepsilon$ theo "khung" (frames), nghĩa là khung tác tử thấy, mỗi khung một bước môi trường $t$ gồm $4$ khung thô. Kiểm tra: $5\cdot10^7\cdot4$ khung thô ở $60$ khung mỗi giây là $\tfrac{2\cdot10^8}{60\cdot86\,400}\approx38{,}6$ ngày, khớp "khoảng 38 ngày" của Methods.

**Hai bộ đếm.** Với $F=4$, $T=5\cdot10^7$ bước môi trường cho khoảng $\tfrac{5\cdot10^7}{4}=1{,}25\cdot10^7$ bước tối ưu, và khoảng $\tfrac{1{,}25\cdot10^7}{10^4}=1\,250$ lần đồng bộ. Giữa hai lần đồng bộ có $C\,F=4\cdot10^4$ bước môi trường.

**Số lần dùng một mẫu.** Mỗi bước môi trường thêm một mẫu và rút trung bình $\lvert B\rvert/F=8$ mẫu, nên khi bộ nhớ đầy, mỗi mẫu được rút trung bình $8$ lần trước khi bị ghi đè.
:::

<!-- note-topic-id: lec-08-topic-07 -->
### 3.4 Chi phí, kết quả thực nghiệm và phạm vi bảo đảm

::: remark Nhận xét 08.15 (Chi phí và kết quả thực nghiệm của DQN)
**Chi phí.** Mỗi bước môi trường cần một lần tính xuôi trên một quan sát. Mỗi bước tối ưu cần tính xuôi mạng $\theta$ và mạng $\theta^-$ trên $\lvert B\rvert$ quan sát, và một lần lan truyền ngược qua mạng $\theta$. Bộ nhớ gồm hai bộ tham số và $N$ mẫu chuyển.

**Kết quả trên 49 trò Atari.** Với cùng kiến trúc và siêu tham số, DQN đạt điểm cao hơn phương pháp học tăng cường tốt nhất trước đó ở $43$ trò; ở Montezuma's Revenge, nó được $0$ điểm (Mnih và cộng sự 2015, tr. 529–530 và Extended Data Table 2).

**Phép thử loại bỏ.** Mnih và cộng sự (2015, Extended Data Table 3) huấn luyện năm trò với $10^7$ khung, mỗi tổ hợp với ba bước học, và ghi điểm lượt trung bình cao nhất qua các lần kiểm định:

| Trò | Có bộ nhớ, có mạng mục tiêu | Có bộ nhớ, không mạng mục tiêu | Không bộ nhớ, có mạng mục tiêu | Không cả hai |
|---|---:|---:|---:|---:|
| Breakout | $316{,}8$ | $240{,}7$ | $10{,}2$ | $3{,}2$ |
| Enduro | $1\,006{,}3$ | $831{,}4$ | $141{,}9$ | $29{,}1$ |
| River Raid | $7\,446{,}6$ | $4\,102{,}8$ | $2\,867{,}7$ | $1\,453{,}0$ |
| Seaquest | $2\,894{,}4$ | $822{,}6$ | $1\,003{,}0$ | $275{,}8$ |
| Space Invaders | $1\,088{,}9$ | $826{,}3$ | $373{,}2$ | $302{,}0$ |

Bỏ bộ nhớ làm điểm giảm nhiều hơn bỏ mạng mục tiêu ở bốn trò; ở Seaquest thì ngược lại. Mỗi ô là điểm tốt nhất trong nhiều lần đo, không phải trung bình của nhiều lần chạy, nên bảng không cho độ phân tán.
:::

Ba yếu tố của bộ ba bất ổn (Định nghĩa 07.29) đều có trong DQN:

| Yếu tố | Trong DQN |
|---|---|
| xấp xỉ hàm | mạng Q, tham số dùng chung cho mọi quan sát |
| bootstrap | mục tiêu chứa $\max_{a'}Q_{\theta^-}(O',a')$ |
| học khác chính sách | hành vi ε-tham lam và dữ liệu của các phiên bản $\theta$ cũ, trong khi chính sách đích là tham lam |

Mạng mục tiêu tách mục tiêu khỏi $\theta$ trong mỗi chu kỳ, nên chúng ta cần biết nó có ngăn được sự phân kỳ của Mệnh đề 07.28 không. Mệnh đề dưới đây xét đúng mảnh hai trạng thái đó.

::: proposition Mệnh đề 08.16 (Mạng mục tiêu trên mảnh hai trạng thái)
**Giả thiết.** Mảnh hai trạng thái của Mệnh đề 07.28: $\hat v(s_1,w)=w$, $\hat v(s_2,w)=2w$, chỉ cập nhật chuyển $s_1\to s_2$ với phần thưởng $0$, bước học $0<\alpha<1$, $w_0\ne0$. Mục tiêu dùng tham số mục tiêu $w^-$: $\delta=\gamma\cdot2w^--w$, và $w^-\leftarrow w$ sau mỗi $C\ge1$ cập nhật, bắt đầu với $w^-=w_0$.

**Kết luận.** Sau mỗi chu kỳ $C$ cập nhật, $w$ nhân với

$$
\kappa_C=2\gamma-(2\gamma-1)(1-\alpha)^C .
$$

Khi $\gamma>\tfrac12$, $\kappa_C>1$ với mọi $C$, nên $\lvert w\rvert\to\infty$.
:::

::: proof Chứng minh
**Trong một chu kỳ.** Với $w^-$ cố định, $w_{n+1}=w_n+\alpha(2\gamma w^--w_n)$, nên $w_{n+1}-2\gamma w^-=(1-\alpha)(w_n-2\gamma w^-)$: mỗi bước là một bước hồi quy về nhãn đứng yên $2\gamma w^-$.

**Sau $C$ bước.** Chu kỳ bắt đầu với $w_0=w^-$, nên $w_C-2\gamma w^-=(1-\alpha)^C(1-2\gamma)\,w^-$, tức $w_C=\bigl[2\gamma-(2\gamma-1)(1-\alpha)^C\bigr]w^-=\kappa_C\,w^-$.

**Dấu của $\kappa_C-1$.** $\kappa_C-1=(2\gamma-1)\bigl[1-(1-\alpha)^C\bigr]$; với $\gamma>\tfrac12$ và $0<(1-\alpha)^C<1$, cả hai thừa số dương. Đồng bộ đặt $w^-\leftarrow w_C$, nên sau $j$ chu kỳ $w=\kappa_C^{\,j}w_0$. $\square$
:::

Với $C=1$, $\kappa_1=1+\alpha(2\gamma-1)$, đúng hệ số của Mệnh đề 07.28: không có mạng mục tiêu là trường hợp riêng $C=1$. Với $\gamma=\tfrac34$, $\alpha=\tfrac14$, $\kappa_C=\tfrac32-\tfrac12\bigl(\tfrac34\bigr)^C$:

| $C$ | $\kappa_C$ | Không mạng mục tiêu, cùng $C$ bước: $(\tfrac98)^C$ |
|---:|---:|---:|
| 1 | $\tfrac98$ | $\tfrac98$ |
| 2 | $\tfrac{39}{32}\approx1{,}219$ | $\tfrac{81}{64}\approx1{,}266$ |
| 3 | $\tfrac{165}{128}\approx1{,}289$ | $\approx1{,}424$ |
| 4 | $\tfrac{687}{512}\approx1{,}342$ | $\approx1{,}602$ |
| 10 | $\approx1{,}472$ | $\approx3{,}247$ |

Trên cùng số bước, mạng mục tiêu làm $w$ tăng chậm hơn, nhưng $\kappa_C>1$ ở mọi hàng, và $\kappa_C\to2\gamma=\tfrac32$ khi $C\to\infty$.

::: remark Nhận xét 08.17 (Phạm vi bảo đảm của DQN)
Các định lý hội tụ của Bài 06–07 không áp cho DQN, vì giả thiết của chúng không còn: hàm giá trị phi tuyến, dữ liệu khác chính sách và mục tiêu bootstrap cùng có mặt. Theo Mệnh đề 08.16, mạng mục tiêu chỉ làm chậm vòng phản hồi giữa $w$ và mục tiêu, và phân kỳ trên mảnh hai trạng thái vẫn còn với mọi $C$. Nguy cơ của bộ ba không do bài toán điều khiển gây ra (Sutton và Barto 2018, tr. 264–265): Mệnh đề 07.28 cho phân kỳ ở bài toán dự đoán với xấp xỉ tuyến tính. Bằng chứng cho sự ổn định của DQN là thực nghiệm: $49$ trò Atari và phép thử loại bỏ của Nhận xét 08.15.
:::

**Câu hỏi tự kiểm tra.**

1. Ở Ví dụ 08.11, đổi $C=2$ thành $C=4$. Mục tiêu của $\tau_0$ ở bước $t=4$ bằng bao nhiêu, và vì sao?
2. Bước "Kỳ vọng" trong chứng minh Mệnh đề 08.9 dùng giả thiết nào về $\theta^-$? Cho một cách chọn $\theta^-$ làm bước đó sai.
3. Trên mảnh hai trạng thái với $\gamma=\tfrac34$, $\alpha=\tfrac14$, $C=2$ và $w_0=1$, tính $w$ sau bốn cập nhật.

::: solution Lời giải câu hỏi tự kiểm tra
1. Với $C=4$, chưa có đồng bộ nào sau hai bước tối ưu đầu, nên ở $t=4$ vẫn có $\theta^-=(0;0)$ và $y_0=2+\tfrac12\cdot0=2$, thay cho $\tfrac{79}{32}$.
2. Bước đó cần $\theta^-$ không phụ thuộc $(R_i,O'_i,Z_i)$: khi biết $\theta^-$, $y_i$ chỉ là hàm của phần tiếp nối, nên lấy kỳ vọng theo $p(\cdot\mid o,a)$ được vế phải. Nếu $\theta^-$ là kết quả của một bước gradient trên chính mẫu $i$, thì $\max_{a'}Q_{\theta^-}(O'_i,a')$ phụ thuộc $(R_i,O'_i)$ cả qua $\theta^-$, và kỳ vọng không còn bằng vế phải với một $\theta^-$ cố định.
3. Hai chu kỳ, mỗi chu kỳ nhân $\kappa_2=\tfrac{39}{32}$: $w_4=\bigl(\tfrac{39}{32}\bigr)^2=\tfrac{1521}{1024}\approx1{,}485$.
:::

Trên lô $\{\tau_1,\tau_3\}$ từ $\theta=(0;0)$, hai tọa độ của gradient lệch nhau mười lần, nhưng mỗi bước tối ưu của DQN vẫn dùng một bước học $\alpha$ chung cho mọi tọa độ.

<!-- note-topic-id: lec-08-topic-14 -->
## 4. Bộ tối ưu thích nghi

Bước SGD của Thuật toán 08.12 là $\theta\leftarrow\theta-\alpha g$ với $g=\nabla_\theta L_B$. Trên lô $\{\tau_1,\tau_3\}$ với $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ và $\theta=\theta^-=(0;0)$, ta có $\delta=(1;-10)$ và

$$
g=-\tfrac12\bigl[1\cdot(2;0)+(-10)\cdot(0;2)\bigr]=(-1;10).
$$

Với $\alpha=\tfrac14$, bước SGD là $-\alpha g=(\tfrac14;-\tfrac52)$: $\theta_{\mathrm{nh}}$ đi xa gấp mười lần $\theta_{\mathrm{ch}}$. Muốn $\theta_{\mathrm{ch}}$ đi xa hơn thì phải tăng $\alpha$, và khi đó $\theta_{\mathrm{nh}}$ đi xa hơn gấp mười. Chúng ta cần một bước có độ dài chia theo độ lớn gradient của từng tọa độ.

### 4.1 SGD, RMSProp và Adam

Một bộ tối ưu thích nghi giữ, cho mỗi tọa độ, một trung bình trượt của bình phương gradient, rồi chia bước của tọa độ đó cho căn của trung bình này. Tọa độ có gradient lớn nhận bước ngắn hơn, tọa độ có gradient nhỏ nhận bước dài hơn.

::: definition Định nghĩa 08.18 (SGD, RMSProp, Adam)
**Giả thiết.** Ở bước tối ưu thứ $k_{\mathrm{opt}}\ge1$, $g=\nabla_\theta L_B(\theta)$; bước học $\alpha>0$; hằng ổn định số $\epsilon_{\mathrm{opt}}>0$; $m=\nu=0$ trước bước đầu. Bình phương, căn và phép chia lấy theo từng tọa độ.

| Bộ tối ưu | Đại lượng giữ | Bước |
|---|---|---|
| SGD | không | $\theta\leftarrow\theta-\alpha g$ |
| RMSProp, hệ số $\rho\in[0,1)$ | $\nu\leftarrow\rho \nu+(1-\rho)g^2$ | $\theta\leftarrow\theta-\alpha\,\dfrac{g}{\sqrt \nu+\epsilon_{\mathrm{opt}}}$ |
| Adam, hệ số $\beta_1,\beta_2\in[0,1)$ | $m\leftarrow\beta_1m+(1-\beta_1)g$, $\nu\leftarrow\beta_2\nu+(1-\beta_2)g^2$ | $\hat m=\dfrac{m}{1-\beta_1^{k_{\mathrm{opt}}}}$, $\hat\nu=\dfrac{\nu}{1-\beta_2^{k_{\mathrm{opt}}}}$, $\theta\leftarrow\theta-\alpha\,\dfrac{\hat m}{\sqrt{\hat\nu}+\epsilon_{\mathrm{opt}}}$ |

Trong Thuật toán 08.12, `BƯỚC-GRADIENT` tính $g$ rồi gọi bộ tối ưu thay cho dòng $\theta\leftarrow\theta-\alpha g$.
:::

Phép chia $m$ cho $1-\beta_1^{k_{\mathrm{opt}}}$ và $\nu$ cho $1-\beta_2^{k_{\mathrm{opt}}}$ là **hiệu chỉnh độ chệch** (bias correction): vì $m$ và $\nu$ bắt đầu từ $0$, ở các bước đầu chúng bị kéo về $0$ so với trung bình của $g$ và của $g^2$. RMSProp với $\rho=\beta_2$ là trường hợp riêng của Adam với $\beta_1=0$ và bỏ hiệu chỉnh độ chệch: khi đó $m=g$, $\hat\nu=\nu$, và hai công thức bước trùng nhau.

::: example Ví dụ 08.13 (Một bước của ba bộ tối ưu)
**Dữ kiện.** Lô $\{\tau_1,\tau_3\}$, $\theta=\theta^-=(0;0)$, $g=(-1;10)$, $\alpha=\tfrac14$; bỏ qua $\epsilon_{\mathrm{opt}}$.

**SGD.** Bước $-\tfrac14(-1;10)=(\tfrac14;-\tfrac52)$.

**RMSProp, $\rho=\tfrac34$.** $\nu=\tfrac14g^2=(\tfrac14;25)$, $\sqrt \nu=(\tfrac12;5)$, bước $-\tfrac14\bigl(\tfrac{-1}{1/2};\tfrac{10}5\bigr)=(\tfrac12;-\tfrac12)$.

**Adam, bước đầu.** $m=(1-\beta_1)g$, $\nu=(1-\beta_2)g^2$; hiệu chỉnh độ chệch với $k_{\mathrm{opt}}=1$ cho $\hat m=g$, $\hat\nu=g^2$, nên $\hat m/\sqrt{\hat\nu}=(-1;1)$, dấu của $g$ ở từng tọa độ. Bước $(\tfrac14;-\tfrac14)$.

**Kết quả.** Hai bộ tối ưu thích nghi cho hai tọa độ bước cùng độ dài, dù gradient lệch nhau mười lần; SGD cho hai bước lệch mười lần. Vì phép chia lấy theo từng tọa độ, bước thích nghi khác bước SGD cả về hướng lẫn độ dài.
:::

![Mặt phẳng tham số theta chậm, theta nhanh; ba mũi tên từ gốc: SGD (1/4; âm 5/2) dài theo trục theta nhanh; RMSProp (1/2; âm 1/2) và Adam (1/4; âm 1/4) cùng hướng chéo, vẽ lệch nhau để dễ đọc.](img/lec-08/optimizer-steps-deck.svg)

Ba mũi tên của hình cùng đi theo hướng giảm $L_B$ ở cả hai tọa độ. Mũi tên SGD gần như song song trục $\theta_{\mathrm{nh}}$; hai mũi tên thích nghi nằm trên đường chéo, tức khác hướng mũi tên SGD. Hai hàm dưới đây nhận $g$ từ `td_loss` và thay dòng $\theta-\alpha g$ của `gradient_step_batch`.

```python fold
def rmsprop_step(theta, g, nu, alpha, rho, eps_opt):
    # RMSProp (Định nghĩa 08.18), theo từng tọa độ j: ν_j ← ρ ν_j + (1 − ρ) g_j², θ_j ← θ_j − α g_j / (√ν_j + ε_opt)
    # g = ∇L_B(θ); nu: trung bình trượt của bình phương gradient, khởi tạo 0; trả (θ mới, ν mới)
    nu = [rho * nuj + (1 - rho) * gj ** 2 for nuj, gj in zip(nu, g)]
    theta = [tj - alpha * gj / (nuj ** 0.5 + eps_opt) for tj, gj, nuj in zip(theta, g, nu)]
    return theta, nu
```

```python fold
def adam_step(theta, g, m, nu, k_opt, alpha, beta1, beta2, eps_opt, bias_correction=True):
    # Adam (Định nghĩa 08.18) ở bước tối ưu thứ k_opt = 1, 2, ..., theo từng tọa độ:
    # m ← β1 m + (1 − β1) g, ν ← β2 ν + (1 − β2) g²; m̂ = m / (1 − β1^k_opt), ν̂ = ν / (1 − β2^k_opt)
    # θ ← θ − α m̂ / (√ν̂ + ε_opt); m, ν khởi tạo 0; trả (θ mới, m mới, ν mới)
    m = [beta1 * mj + (1 - beta1) * gj for mj, gj in zip(m, g)]
    nu = [beta2 * nuj + (1 - beta2) * gj ** 2 for nuj, gj in zip(nu, g)]
    c1, c2 = (1 - beta1 ** k_opt, 1 - beta2 ** k_opt) if bias_correction else (1, 1)
    theta = [tj - alpha * (mj / c1) / ((nuj / c2) ** 0.5 + eps_opt) for tj, mj, nuj in zip(theta, m, nu)]
    return theta, m, nu
```

**Trong thực hành.** Mnih và cộng sự (2015, Extended Data Table 1) dùng RMSProp với bước học $0{,}00025$, hệ số $0{,}95$ cho trung bình bình phương gradient (squared gradient momentum), hệ số $0{,}95$ cho trung bình gradient (gradient momentum) và hằng $0{,}01$ cộng vào bình phương gradient ở mẫu số. Bảng chỉ gọi tên các hệ số, không cho công thức; Định nghĩa 08.18 không dùng trung bình gradient. Notebook của chương dùng Adam với bước học $10^{-3}$ trên CartPole và hàm mất mát bình phương. Bước của Adam không đổi khi gradient nhân với một hằng dương, bỏ qua $\epsilon_{\mathrm{opt}}$, nên hệ số $2$ giữa `dqn_loss` của notebook và $L_B$ không đổi bước của Adam.

### 4.2 Bộ tối ưu và bộ ba bất ổn

::: remark Nhận xét 08.19 (Bộ tối ưu không đổi mục tiêu, dữ liệu và lớp hàm)
Bộ tối ưu nhận $g$ và trả một bước, có thể khác $g$ cả về hướng lẫn độ dài; nó không đổi mục tiêu $y_i$, dữ liệu trong $\mathcal D$, lớp hàm $Q_\theta$ hay chính sách hành vi. Ba yếu tố của bộ ba bất ổn vì thế còn nguyên trong DQN với RMSProp hay Adam. Trên mảnh hai trạng thái của Mệnh đề 07.28 với $\gamma=\tfrac34$, sai số là $\delta=2\cdot\tfrac34w-w=\tfrac12w$, dương khi $w>0$. Gradient theo $w$ của hàm mất mát với mục tiêu dừng gradient là $-\delta$. Với $w_0>0$, quy nạp theo bước cho $w>0$ và mọi gradient trước đó âm, nên bước của SGD, RMSProp và Adam đều dương, và $w$ tăng ở mọi bước.

Mnih và cộng sự (2015, Methods) còn cắt sai số TD vào $[-1,1]$ trong bước gradient; hàm mất mát Huber (`smooth_l1_loss` trong PyTorch, ô 27 của notebook) là một lựa chọn thực hành khác cho hàm mất mát bình phương.
:::

**Câu hỏi tự kiểm tra.**

1. Với hàm mất mát không có hệ số $\tfrac12$, như `dqn_loss` của notebook, gradient trên lô $\{\tau_1,\tau_3\}$ là $g=(-2;20)$. Bước đầu của Adam với $\alpha=\tfrac14$ là bao nhiêu? Bước SGD trên gradient này là bao nhiêu?
2. RMSProp với $\rho=\tfrac34$ nhận lại $g=(-1;10)$ ở bước thứ hai. Tính $\nu$ và bước.

::: solution Lời giải câu hỏi tự kiểm tra
1. $\hat m/\sqrt{\hat\nu}=g/\lvert g\rvert=(-1;1)$ ở bước đầu, nên bước Adam vẫn là $(\tfrac14;-\tfrac14)$. SGD cho $(\tfrac12;-5)$, gấp đôi bước cũ.
2. $\nu=\tfrac34(\tfrac14;25)+\tfrac14(1;100)=(\tfrac7{16};\tfrac{175}4)$, $\sqrt \nu=(\tfrac{\sqrt7}4;\tfrac{5\sqrt7}2)$, bước $(\tfrac1{\sqrt7};-\tfrac1{\sqrt7})\approx(0{,}378;-0{,}378)$.
:::

Bộ tối ưu đổi cách tính bước, nhưng đầu vào của mạng vẫn có thể thiếu thông tin cần cho mục tiêu theo $O_{t+1}$: một khung ảnh Atari không cho vận tốc của vật.

<!-- note-topic-id: lec-08-topic-16 -->
## 5. Tiền xử lý quan sát Atari

Mệnh đề 08.9 cần quan sát Markov. Trên Atari, quan sát thô là một khung ảnh, và Mnih và cộng sự (2015, Methods) biến dãy khung thành đầu vào của mạng qua một phép tiền xử lý $\varphi$.

### 5.1 Chồng khung hình

::: example Ví dụ 08.14 (Một khung không cho hướng bay của quả bóng)
**Dữ kiện.** Một trò có quả bóng. Ở trạng thái $s$, bóng ở ô $(5;3)$ và bay lên; ở trạng thái $s'$, bóng ở cùng ô và bay xuống. Mọi vật khác ở cùng vị trí.

**Một khung.** Hai trạng thái cho cùng một khung $x$, nên một mạng nhận một khung trả cùng $\mathbf q_\theta(x)$ cho cả hai.

**Giá trị.** Ở bước kế, bóng ở hai ô khác nhau. Khi hai trạng thái có giá trị hành động khác nhau, chẳng hạn vì vợt chỉ đỡ được bóng bay xuống, không một $\mathbf q_\theta(x)$ nào đúng cho cả hai.
:::

![Hai khung ảnh giống hệt nhau, quả bóng ở cùng ô; mũi tên ẩn cho thấy bên trái bóng bay lên, bên phải bay xuống. Bên dưới: cùng một khung nên cùng vector q theta.](img/lec-08/frame-ambiguity-deck.svg)

Khi quan sát là một khung, phân phối của khung kế phụ thuộc hướng bay, một thông tin không có trong khung; giả thiết Markov của Định nghĩa 08.1 bị vi phạm, và mục tiêu tính theo $O_{t+1}$ không là mục tiêu Q-learning của một MDP. Hai khung liền nhau cho cả vị trí lẫn hướng bay.

::: definition Định nghĩa 08.20 (Chồng khung hình)
**Giả thiết.** $x_t$ là khung đã tiền xử lý ở bước $t$; $L\ge1$ là số nguyên.

**Chồng khung hình** (frame stacking) cho quan sát $\varphi_t=(x_{t-L+1},\dots,x_t)$, gồm $L$ khung gần nhất xếp theo thứ tự thời gian. DQN dùng $L=4$.
:::

Với hai khung chồng, $\varphi$ của $s$ có bóng ở ô dưới rồi ô $(5;3)$, còn $\varphi$ của $s'$ có bóng ở ô trên rồi ô $(5;3)$: hai đầu vào khác nhau, nên mạng có thể trả hai vector khác nhau. Kết quả của DQN gần như không đổi với $L=3$ hay $L=5$ (Mnih và cộng sự 2015, Methods).

Ảnh trung bình của bốn khung không là chồng khung: phép trung bình bỏ thứ tự thời gian, nên bóng bay lên qua bốn ô và bay xuống qua đúng bốn ô ấy cho cùng một ảnh.

```python fold
def stack_frames(frames, L=4):
    # chồng khung hình (Định nghĩa 08.20): φ_t = (x_{t−L+1}, ..., x_t), L khung gần nhất theo thứ tự thời gian
    # frames: danh sách khung x_0, ..., x_t đã tiền xử lý, giả sử có ít nhất L khung
    return tuple(frames[-L:])
```

![Bốn khung x t trừ 3, x t trừ 2, x t trừ 1, x t xếp chồng theo thứ tự thời gian; quả bóng dịch dần qua bốn khung cho hướng bay; nhãn đầu vào 84 nhân 84 nhân 4.](img/lec-08/frame-stack-deck.svg)

Trong hình, vị trí của bóng qua bốn khung cho hướng bay mà một khung không cho.

::: remark Nhận xét 08.21 (Tiền xử lý của DQN và tính Markov theo quan sát)
Mnih và cộng sự (2015, Methods và Extended Data Table 1) dùng các bước sau:

| Bước | Việc | Lý do |
|---|---|---|
| cực đại hai khung | lấy cực đại theo từng điểm ảnh của khung hiện tại và khung trước | một số vật chỉ hiện ở khung chẵn hay khung lẻ |
| kênh độ sáng | giữ kênh độ sáng $Y$ của ảnh màu | giảm số đầu vào |
| thu nhỏ | đổi cỡ ảnh về $84\times84$ | giảm số đầu vào |
| chồng khung | $L=4$ khung gần nhất | thêm thông tin chuyển động |
| lặp hành động | mỗi hành động giữ $4$ khung | giảm số bước môi trường |
| khởi đầu ngẫu nhiên | tối đa $30$ hành động "không làm gì" ở đầu lượt | đổi trạng thái đầu (Methods nêu khi đánh giá) |

Một lô của DQN có cỡ $[32,4,84,84]$; mạng trả $[32,\lvert\mathcal A\rvert]$, và phép chọn theo hành động cho $[32]$. Chồng khung không bảo đảm quan sát Markov; nó làm nhiều trò gần Markov hơn (Sutton và Barto 2018, tr. 438). Khi huấn luyện, Mnih và cộng sự đặt $Z=1$ mỗi khi tác tử mất một lượt chơi. Như cắt phần thưởng ở mục 5.2, việc này đổi bài toán được học; khi đánh giá, điểm vẫn tính trên cả trò.
:::

<!-- note-topic-id: lec-08-topic-18 -->
### 5.2 Cắt phần thưởng

Điểm số giữa các trò Atari chênh nhau nhiều bậc, nên một bước học chung cho mọi trò khó chọn. Mnih và cộng sự (2015, Methods) cắt phần thưởng khi huấn luyện: phần thưởng dương về $1$, âm về $-1$, bằng $0$ giữ nguyên; trên Atari phần thưởng là số nguyên, nên phép cắt trùng với lấy dấu. Theo Mnih và cộng sự, việc cắt giới hạn độ lớn của đạo hàm sai số, nhưng có thể làm giảm hiệu năng vì tác tử không phân biệt được các phần thưởng khác độ lớn.

::: example Ví dụ 08.15 (Cắt phần thưởng trên xe đua)
**Dữ kiện.** Xe đua của Ví dụ 08.2, $\gamma=\tfrac12$; phần thưởng $1$, $2$, $-10$ cắt thành $1$, $1$, $-1$.

**Giá trị tối ưu sau cắt.** Thử $v=(v(\mathrm M);v(\mathrm N))=(2;2)$ trong phương trình Bellman tối ưu:

- ở Mát: chậm cho $1+\tfrac12\cdot2=2$; nhanh cho $1+\tfrac12\bigl(\tfrac12\cdot2+\tfrac12\cdot2\bigr)=2$;
- ở Nóng: chậm cho $1+\tfrac12\cdot2=2$; nhanh cho $-1$.

Cực đại ở mỗi trạng thái bằng $2$, nên $v=(2;2)$ là nghiệm, và $q_*=(2;2;2;-1)$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$.

**So với phần thưởng gốc.** $q_*$ gốc là $(\tfrac{11}4;\tfrac72;\tfrac52;-10)$: ở Mát, nhanh hơn chậm $\tfrac34$. Sau cắt, hai hành động ở Mát ngang giá trị, nên chính sách luôn chậm cũng tối ưu cho bài toán đã cắt; theo phần thưởng gốc, nó cho $v=(2;2)$, kém $v_*=(\tfrac72;\tfrac52)$.
:::

Cắt phần thưởng đổi bài toán: chính sách tối ưu của bài toán đã cắt có thể không tối ưu cho phần thưởng gốc. Mục tiêu của chuyển kết thúc ở Nóng đổi từ $-10$ thành $-1$, nên bước của mẫu đó cũng ngắn hơn.

```python fold
def clip_reward(r):
    # cắt phần thưởng theo dấu (Mnih và cộng sự 2015): +1 khi r > 0, −1 khi r < 0, 0 khi r = 0
    return (r > 0) - (r < 0)
```

**Câu hỏi tự kiểm tra.**

1. Khi bay xuống, bóng đi qua các ô $(2;3)$, $(3;3)$, $(4;3)$, $(5;3)$ theo thứ tự thời gian; khi bay lên, qua đúng bốn ô ấy theo thứ tự ngược lại. Viết $\varphi_t$ với $L=4$ và ảnh trung bình của bốn khung trong hai trường hợp. Đầu vào nào phân biệt được hai trường hợp?
2. Vì sao Nhận xét 08.21 không cho phép kết luận rằng bốn khung chồng là quan sát Markov?
3. Trên xe đua với phần thưởng đã cắt, tính $q_*(\mathrm M,\mathrm{nh})-q_*(\mathrm M,\mathrm{ch})$ và so với phần thưởng gốc.

::: solution Lời giải câu hỏi tự kiểm tra
1. Bay xuống: $\varphi_t$ có bóng ở $(2;3)$, $(3;3)$, $(4;3)$, $(5;3)$ trong bốn khung lần lượt; bay lên: ở $(5;3)$, $(4;3)$, $(3;3)$, $(2;3)$. Hai chồng khác nhau ở cả bốn khung. Ảnh trung bình ở cả hai trường hợp có mức $\tfrac14$ của bóng tại cả bốn ô, nên trùng nhau. Trong hai đầu vào, chỉ chồng khung phân biệt được.
2. Bốn khung chỉ cho vị trí của các vật trong bốn khung gần nhất; trạng thái của trò có thể phụ thuộc thông tin cũ hơn, nên Nhận xét 08.21 chỉ khẳng định bốn khung làm nhiều trò gần Markov hơn.
3. Sau cắt, $2-2=0$; với phần thưởng gốc, $\tfrac72-\tfrac{11}4=\tfrac34$.
:::

Trên xe đua, chính sách luôn chậm tối ưu cho bài toán đã cắt phần thưởng, nhưng theo phần thưởng gốc nó kém $\pi_*$ $\tfrac32$ ở Mát.

## Tình huống áp dụng và ứng dụng

::: application Tình huống 08.1 (DQN trên CartPole, Lunar Lander và Flappy Bird trong notebook)
**Bối cảnh.** Notebook `thuc-hanh-dqn-cartpole-lunarlander-flappybird.ipynb` cài đặt Thuật toán 08.12 bằng PyTorch với một hàm `train_dqn` cho ba môi trường. Quan sát là vector $4$, $8$ và $12$ số thực; mạng Q có hai tầng ẩn ReLU; bộ tối ưu là Adam, hàm mất mát là trung bình bình phương sai số. Ở CartPole, phần thưởng bằng $1$ ở mọi bước và $\gamma=0{,}99$, nên mọi lợi tức chiết khấu không vượt $1/(1-\gamma)=100$.

**Giả thiết.** Quan sát của CartPole gồm vị trí, vận tốc, góc và vận tốc góc, nên thỏa giả thiết Markov của Định nghĩa 08.1; giới hạn $500$ bước cho cờ cắt ngắn $U=1$, $Z=0$, và mục tiêu vẫn bootstrap ở bước đó (Định nghĩa 08.11).

**Kết quả.** Mỗi hạt giống được đánh giá trên $100$ lượt, với cùng bộ hạt giống môi trường cho mọi cấu hình. DQN giữ cột đủ $500$ bước ở năm trong sáu hạt giống trên CartPole, trung bình $457{,}9$, sai số chuẩn $42{,}1$. Trên Lunar Lander, DQN đạt $208{,}6\pm18{,}4$ (trung bình $\pm$ sai số chuẩn), dưới bộ điều khiển viết tay ($236{,}9$); trên Flappy Bird, $25{,}9\pm6{,}7$ ống, dưới luật tay của Bài 07 ($34{,}3$ ống). Cấu hình được chọn trên chính các hạt giống đánh giá, nên các số này lạc quan.

**Phép thử loại bỏ.** Trên CartPole với năm hạt giống, bỏ bộ nhớ phát lại làm lợi tức không chiết khấu (tổng phần thưởng của lượt) trung bình của các lượt đánh giá giảm $188{,}7$ (sai số chuẩn $59{,}9$, thống kê t ghép cặp bằng $3{,}15$). Bỏ mạng mục tiêu không làm lợi tức không chiết khấu khác đi một cách phân biệt được, nhưng giá trị lớn nhất của trung bình $q_i$ trên lô lên $421{,}6$ tới $2\,796{,}1$, vượt cận $100$: các giá trị này chắc chắn sai, dù chính sách tham lam theo chúng vẫn tốt.
:::

::: application Tình huống 08.2 (Atari với một khung: giả thiết Markov bị vi phạm)
**Bối cảnh.** Mnih và cộng sự (2013, tr. 2; 2015, Methods) coi một khung ảnh Atari là quan sát một phần của trò chơi: từ một khung, tác tử không biết hướng và tốc độ của các vật đang chuyển động.

**Giả thiết bị vi phạm.** Với quan sát là một khung, giả thiết Markov của Định nghĩa 08.1 sai: như Ví dụ 08.14, hai trạng thái có cùng khung nhưng khác phân phối của khung kế. Khi đó Mệnh đề 08.9 không áp: tỉ lệ các trạng thái ẩn sau cùng một khung phụ thuộc hành vi, nên kỳ vọng của mục tiêu một bước có thể phụ thuộc hành vi đã ghi mẫu.

**Cách xử lý.** DQN thay một khung bằng chồng bốn khung (Định nghĩa 08.20) cùng các bước của Nhận xét 08.21; chồng khung không bảo đảm quan sát Markov.
:::

## Tóm tắt chương

- **Mạng Q.** $\mathbf q_\theta(o)\in\mathbb R^{\lvert\mathcal A\rvert}$ cho mọi hành động từ một lần tính, với $\theta$ dùng chung; hàm tuyến tính của Bài 07 là mạng không tầng ẩn (Hệ quả 08.3). Trên xe đua, mạng hai nơ-ron ẩn ReLU cho đúng $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$.
- **Hàm mất mát TD.** $L_B(\theta)=\tfrac1{2\lvert B\rvert}\sum_i(\operatorname{sg}(y_i)-q_i)^2$ với $y_i=R_i+\gamma(1-Z_i)\max_{a'}Q(O'_i,a')$; với $\lvert B\rvert=1$, bước gradient là cập nhật bán gradient (Mệnh đề 08.5).
- **Hai nguồn bất ổn.** Lặp $(\mathrm M,\mathrm{nh},2,\mathrm N)$ giữ $\delta=2$ ở mọi bước; sáu mẫu liền nhau ở Mát đổi hành động tham lam ở Nóng thành nhanh (Nhận xét 08.7).
- **DQN.** Bộ nhớ phát lại rút đều một lô từ $N$ chuyển gần nhất; mạng mục tiêu $\theta^-$ đồng bộ sau mỗi $C$ bước tối ưu; với $N=\lvert B\rvert=N_{\mathrm{start}}=F=C=1$, DQN là Q-learning trực tuyến (Hệ quả 08.13).
- **Dữ liệu cũ.** Khi quan sát Markov và $\theta^-$ không phụ thuộc phần tiếp nối của mẫu, kỳ vọng của mục tiêu một bước không phụ thuộc hành vi đã sinh mẫu (Mệnh đề 08.9).
- **Phân kỳ.** Trên mảnh hai trạng thái, mỗi chu kỳ nhân $w$ với $\kappa_C=2\gamma-(2\gamma-1)(1-\alpha)^C>1$ khi $\gamma>\tfrac12$, chẳng hạn $\tfrac{39}{32}$ với $C=2$, $\gamma=\tfrac34$, $\alpha=\tfrac14$ (Mệnh đề 08.16).
- **Bộ tối ưu.** Với $g=(-1;10)$ và $\alpha=\tfrac14$, SGD cho bước $(\tfrac14;-\tfrac52)$, Adam ở bước đầu cho $(\tfrac14;-\tfrac14)$, khác cả hướng lẫn độ dài (Ví dụ 08.13).
- **Tiền xử lý.** DQN chồng $L=4$ khung $84\times84$ (Định nghĩa 08.20); cắt phần thưởng đổi $q_*$ của xe đua thành $(2;2;2;-1)$ (Ví dụ 08.15).

**Câu hỏi ôn cuối chương.**

1. DQN với $N=1$, $\lvert B\rvert=1$, $N_{\mathrm{start}}=1$, $F=1$, $C=1$ là thuật toán nào? Trên xe đua, nó cho $\theta$ nào sau lượt 1?
2. Vì sao DQN dùng lại được mẫu do các phiên bản $\theta$ cũ sinh ra mà không cần tỉ số lấy mẫu quan trọng? Nêu các giả thiết cần có.
3. Mạng mục tiêu có ngăn phân kỳ trên mảnh hai trạng thái không? Trả lời bằng hệ số chu kỳ với $\gamma=\tfrac34$, $\alpha=\tfrac14$, $C=10$.
4. Trong Ví dụ 08.11, vì sao mẫu kết thúc $\tau_3$ chỉ đưa $\theta_{\mathrm{nh}}$ về $-\tfrac{129}{64}$, trong khi ở Q-learning trực tuyến nó đưa về $-5$?

::: solution Lời giải câu hỏi ôn cuối chương
1. Q-learning trực tuyến với mạng, Thuật toán 08.6 (Hệ quả 08.13); $\theta=(\tfrac58;-5)$.
2. Mục tiêu một bước dùng $A_i$ làm đối số và tính trọn phép cực đại ở $O'_i$, nên kỳ vọng của nó khi biết $(O_i,A_i)$ không phụ thuộc hành vi (Mệnh đề 08.9). Cần quan sát Markov, động lực không đổi theo thời gian, và $\theta^-$ không phụ thuộc phần tiếp nối của mẫu.
3. Không. $\kappa_{10}=\tfrac32-\tfrac12(\tfrac34)^{10}\approx1{,}472>1$, nên $w$ vẫn tăng không chặn, chậm hơn $(\tfrac98)^{10}\approx3{,}247$ của trường hợp không có mạng mục tiêu (Mệnh đề 08.16).
4. Ở DQN, $\tau_3$ là một trong hai mẫu của lô, nên đóng góp của nó vào bước được chia cho $\lvert B\rvert=2$; mẫu kia, $\tau_0$, kéo $\theta_{\mathrm{nh}}$ lên. Ở Q-learning trực tuyến, lô chỉ có $\tau_3$ và $\alpha\,o^2=1$, nên bước đặt $Q_\theta(2,\mathrm{nh})$ đúng bằng $-10$.
:::

Bài 09 xét độ chệch dương do phép cực đại trong mục tiêu của DQN gây ra, cùng Double DQN, một biến thể làm giảm độ chệch đó.

## Bài tập củng cố

Các bài dùng xe đua của Ví dụ 08.2: trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$, kết thúc); hành động chậm ($\mathrm{ch}$), nhanh ($\mathrm{nh}$); chậm ở Mát cho $1$ và ở lại Mát; nhanh ở Mát cho $2$, sang Mát hay Nóng với xác suất $\tfrac12$; chậm ở Nóng cho $1$, sang Mát hay Nóng với xác suất $\tfrac12$; nhanh ở Nóng cho $-10$ và vào Quá nhiệt; $\gamma=\tfrac12$. Quan sát là mức nóng $o(\mathrm M)=1$, $o(\mathrm N)=2$. Trừ khi đề nói khác, mạng là mạng không tầng ẩn $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$, $\alpha=\tfrac14$, hàm mất mát $L_B=\tfrac1{2\lvert B\rvert}\sum_i(\operatorname{sg}(y_i)-q_i)^2$ và bước SGD. Hai lượt:

| Lượt | Các chuyển $(S_t,A_t,R_{t+1},S_{t+1})$ |
|---|---|
| lượt 1 | $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ |
| lượt 2 | $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ |

### Mức nhận biết

::: exercise Bài tập 08.1 (Đọc vector giá trị hành động của hai mạng Q)
- (a) Cho mạng không tầng ẩn, $\theta=(\tfrac58;-5)$. Tính $\mathbf q_\theta(1)$, $\mathbf q_\theta(2)$ và chính sách tham lam ở Mát và Nóng.
- (b) Với mạng hai nơ-ron ẩn $h(o)=(\max(0;2-o);\max(0;o-1))$, $Q_\theta(o,a)=u_a^\top h(o)$, $u_{\mathrm{ch}}=(\tfrac{11}4;\tfrac52)$, $u_{\mathrm{nh}}=(\tfrac72;-10)$, tính $\mathbf q_\theta(1)$, $\mathbf q_\theta(2)$ và chính sách tham lam.
- (c) Giải thích vì sao không $\theta$ nào của mạng thứ nhất cho chính sách tham lam lái nhanh ở Mát và chậm ở Nóng.
:::

::: hint
(c) Viết hiệu $Q_\theta(o,\mathrm{nh})-Q_\theta(o,\mathrm{ch})$ dưới dạng tích của $o$ với một số không phụ thuộc $o$.
:::

::: solution
**Câu (a).** $\mathbf q_\theta(1)=(\tfrac58;-5)$, $\mathbf q_\theta(2)=(\tfrac54;-10)$; ở Mát và ở Nóng, hành động tham lam đều là chậm.

**Câu (b).** $h(1)=(1;0)$ cho $\mathbf q_\theta(1)=(\tfrac{11}4;\tfrac72)$; $h(2)=(0;1)$ cho $\mathbf q_\theta(2)=(\tfrac52;-10)$. Tham lam chọn nhanh ở Mát, chậm ở Nóng: đó là $\pi_*$.

**Câu (c).** $Q_\theta(o,\mathrm{nh})-Q_\theta(o,\mathrm{ch})=o\,(\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}})$ cùng dấu với $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$ ở $o=1$ và $o=2$, trong khi chính sách cần hiệu dương ở $o=1$ và âm ở $o=2$.

**Kiểm tra lại.** Ở (b), ReLU chỉ đổi giá trị khi đối số âm; tại $o=1$ và $o=2$, cả hai đối số $2-o$ và $o-1$ đều không âm.
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 08.2 (Hàm mất mát TD trên lô và Q-learning trực tuyến trên lượt 2)
- (a) Tại $\theta=(0;0)$, tính mục tiêu, sai số, $L_B$ và $\nabla_\theta L_B$ trên lô $\{\tau_1,\tau_3\}$.
- (b) Từ $\theta=(\tfrac58;-5)$, chạy tay Q-learning trực tuyến với mạng (Thuật toán 08.6) trên lượt 2, mỗi chuyển một hàng: $\max_aQ_\theta(O',a)$, $y$, $\delta$, $\theta$ mới. So với Ví dụ 07.17.
:::

::: hint
(a) $\nabla_\theta q_i=o_i\,e_{A_i}$ và $\nabla_\theta L_B=-\tfrac1{\lvert B\rvert}\sum_i\delta_i\nabla_\theta q_i$. (b) Mục tiêu của chuyển kết thúc là phần thưởng.
:::

::: solution
**Câu (a).** $y=(1;-10)$, $q=(0;0)$, $\delta=(1;-10)$. $L_B=\tfrac1{2\cdot2}(1^2+10^2)=\tfrac{101}4$. $\nabla_\theta L_B=-\tfrac12\bigl[1\cdot(2;0)+(-10)\cdot(0;2)\bigr]=(-1;10)$.

**Câu (b).**

| Chuyển | $\max_aQ_\theta(O',a)$ | $y$ | $\delta$ | $\theta$ mới |
|---|---|---|---:|---|
| $(\mathrm M,\mathrm{ch},1,\mathrm M)$ | $\max(\tfrac58;-5)=\tfrac58$ | $\tfrac{21}{16}$ | $\tfrac{11}{16}$ | $(\tfrac58+\tfrac14\cdot\tfrac{11}{16};-5)=(\tfrac{51}{64};-5)$ |
| $(\mathrm M,\mathrm{nh},2,\mathrm N)$ | $\max(\tfrac{51}{32};-10)=\tfrac{51}{32}$ | $\tfrac{179}{64}$ | $\tfrac{499}{64}$ | $(\tfrac{51}{64};-\tfrac{781}{256})$ |
| $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ | (kết thúc) | $-10$ | $-\tfrac{499}{128}$ | $(\tfrac{51}{64};-5)$ |

Kết quả $(\tfrac{51}{64};-5)$ trùng $w$ của Ví dụ 07.17 sau lượt 2, theo Mệnh đề 08.5 và Hệ quả 08.3.

**Kiểm tra lại.** Ở chuyển cuối, $\alpha\,o^2=1$ nên $Q_\theta(2,\mathrm{nh})$ về đúng $-10$. Bỏ thừa số $2$ của $\nabla_\theta q=2\,e_{\mathrm{nh}}$ sẽ cho $\theta_{\mathrm{nh}}\approx-4{,}03$, một kết quả sai.
:::

::: exercise Bài tập 08.3 (Mục tiêu di động trên chuyển ở Nóng)
Chuyển $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$ được dùng nhiều lần liền, từ $\theta=(0;0)$.

- (a) Mục tiêu tính theo $\theta$ hiện hành. Tính $\theta_{\mathrm{ch}}$ sau ba bước và giới hạn của nó.
- (b) Mục tiêu tính theo $\theta^-=(0;0)$ cố định. Tính $\theta_{\mathrm{ch}}$ sau một và hai bước.
- (c) Ở Ví dụ 08.6, mục tiêu di động làm $\theta_{\mathrm{nh}}$ tăng không chặn. Giải thích vì sao ở (a) $\theta_{\mathrm{ch}}$ có giới hạn.
:::

::: hint
Viết $y$ và $q$ theo $\theta_{\mathrm{ch}}$ khi $\theta_{\mathrm{nh}}=0\le\theta_{\mathrm{ch}}$, rồi so hệ số của $\theta_{\mathrm{ch}}$ trong hai biểu thức.
:::

::: solution
**Câu (a).** Khi $\theta_{\mathrm{nh}}=0\le\theta_{\mathrm{ch}}$: $y=1+\tfrac12\theta_{\mathrm{ch}}$, $q=2\theta_{\mathrm{ch}}$, và $\theta_{\mathrm{ch}}\leftarrow\theta_{\mathrm{ch}}+\tfrac14\cdot2\,(1+\tfrac12\theta_{\mathrm{ch}}-2\theta_{\mathrm{ch}})=\tfrac14\theta_{\mathrm{ch}}+\tfrac12$. Ba bước cho $\tfrac12$, $\tfrac58$, $\tfrac{21}{32}$; điểm bất động $\theta=\tfrac14\theta+\tfrac12$ là $\tfrac23$.

**Câu (b).** $y=1$ ở mọi bước; $\theta_{\mathrm{ch}}\leftarrow\theta_{\mathrm{ch}}+\tfrac12(1-2\theta_{\mathrm{ch}})=\tfrac12$ sau một bước, và $\tfrac12$ là điểm bất động, nên sau hai bước vẫn $\tfrac12$.

**Câu (c).** Hệ số của $\theta_{\mathrm{ch}}$ trong $y$ là $\gamma\,o(\mathrm M)=\tfrac12$, trong $q$ là $o(\mathrm N)=2$: một bước tăng $q$ một lượng $\Delta$ chỉ tăng $y$ một lượng $\tfrac\Delta4$, nên $\delta$ giảm sau mỗi bước. Ở Ví dụ 08.6, hai hệ số cùng bằng $1$, nên $\delta$ giữ nguyên.

**Kiểm tra lại.** Ở (a), với $\theta_{\mathrm{nh}}=0$ và $\theta_{\mathrm{ch}}>0$, cực đại ở Mát là $\theta_{\mathrm{ch}}$, không là $\theta_{\mathrm{nh}}$.
:::

::: exercise Bài tập 08.4 (DQN với một chuỗi lô khác; cờ cắt ngắn)
DQN (Thuật toán 08.12) trên lượt 1 với $\theta_0=(0;0)$, bộ nhớ rỗng lúc đầu, $N=4$, $\lvert B\rvert=2$, $N_{\mathrm{start}}=2$, $F=1$, $C=2$; các lô rút được lần lượt là $\{\tau_0,\tau_1\}$, $\{\tau_0,\tau_2\}$, $\{\tau_0,\tau_3\}$.

- (a) Lập bảng $t$, lô, $y$, $q$, $\delta$, $\theta$ sau bước, $k_{\mathrm{opt}}$ và đồng bộ.
- (b) Giả sử lượt bị cắt ngắn ngay sau $\tau_2$, tức $\tau_2$ có $U=1$, $Z=0$. Với $\theta^-=(\tfrac14;\tfrac{11}{16})$, mục tiêu của $\tau_2$ bằng bao nhiêu? Nếu cài đặt dùng $1-\max(Z,U)$ trong mục tiêu, nó cho số nào?
:::

::: hint
Đồng bộ xảy ra sau bước tối ưu thứ hai. $\tau_0$ và $\tau_2$ là cùng một chuyển Mát–nhanh.
:::

::: solution
**Câu (a).**

| $t$ | Lô | $y$ | $q$ | $\delta$ | $\theta$ sau bước | $k_{\mathrm{opt}}$, đồng bộ |
|---:|---|---|---|---|---|---|
| 2 | $\{\tau_0,\tau_1\}$ | $(2;1)$ | $(0;0)$ | $(2;1)$ | $(\tfrac14;\tfrac14)$ | $1$ |
| 3 | $\{\tau_0,\tau_2\}$ | $(2;2)$ | $(\tfrac14;\tfrac14)$ | $(\tfrac74;\tfrac74)$ | $(\tfrac14;\tfrac14+\tfrac18\cdot\tfrac72)=(\tfrac14;\tfrac{11}{16})$ | $2$, $\theta^-\leftarrow(\tfrac14;\tfrac{11}{16})$ |
| 4 | $\{\tau_0,\tau_3\}$ | $(\tfrac{43}{16};-10)$ | $(\tfrac{11}{16};\tfrac{11}8)$ | $(2;-\tfrac{91}8)$ | $(\tfrac14;\tfrac{11}{16}+\tfrac18(2-\tfrac{91}4))=(\tfrac14;-\tfrac{61}{32})$ | $3$ |

Ở $t=4$, $\mathbf q_{\theta^-}(2)=(\tfrac12;\tfrac{11}8)$, nên $y_0=2+\tfrac12\cdot\tfrac{11}8=\tfrac{43}{16}$.

**Câu (b).** $Z=0$ nên mục tiêu vẫn bootstrap: $y=2+\tfrac12\max(\tfrac12;\tfrac{11}8)=\tfrac{43}{16}$. Với $1-\max(Z,U)=0$, cài đặt cho $y=2$, như thể Nóng là trạng thái kết thúc có giá trị $0$.

**Kiểm tra lại.** Ở $t=3$, mục tiêu dùng $\theta^-=(0;0)$, không dùng $\theta=(\tfrac14;\tfrac14)$: trước bước tối ưu thứ hai chưa có đồng bộ.
:::

::: exercise Bài tập 08.5 (Hiệu chỉnh độ chệch của Adam)
Lô $\{\tau_1,\tau_3\}$, $\theta=(0;0)$, $g=\nabla_\theta L_B=(-1;10)$, $\alpha=\tfrac14$, $\beta_1=0{,}9$, $\beta_2=0{,}999$; bỏ qua $\epsilon_{\mathrm{opt}}$.

- (a) Tính bước SGD.
- (b) Tính $m$, $\nu$, $\hat m$, $\hat\nu$ và bước đầu của Adam.
- (c) Bỏ hiệu chỉnh độ chệch, dùng $m/\sqrt \nu$ thay cho $\hat m/\sqrt{\hat\nu}$. Tính bước.
- (d) Gradient gấp đôi, $g=(-2;20)$. Bước đầu của Adam có hiệu chỉnh đổi thế nào?
:::

::: hint
$m=(1-\beta_1)g$ và $\nu=(1-\beta_2)g^2$ ở bước đầu; $1-\beta_1^1=0{,}1$, $1-\beta_2^1=0{,}001$.
:::

::: solution
**Câu (a).** $-\alpha g=(\tfrac14;-\tfrac52)$.

**Câu (b).** $m=0{,}1\,g=(-0{,}1;1)$, $\nu=0{,}001\,g^2=(0{,}001;0{,}1)$. $\hat m=m/0{,}1=g$, $\hat\nu=\nu/0{,}001=g^2$, nên $\hat m/\sqrt{\hat\nu}=(-1;1)$ và bước là $(\tfrac14;-\tfrac14)$.

**Câu (c).** $\lvert m_j\rvert/\sqrt{\nu_j}=0{,}1/\sqrt{0{,}001}=1/\sqrt{0{,}1}=\sqrt{10}\approx3{,}162$ ở cả hai tọa độ, nên bước là $\tfrac14\sqrt{10}\,(1;-1)\approx(0{,}791;-0{,}791)$, dài gấp $\sqrt{10}$ lần bước có hiệu chỉnh.

**Câu (d).** Không đổi: $\hat m/\sqrt{\hat\nu}=g/\lvert g\rvert=(-1;1)$, bước $(\tfrac14;-\tfrac14)$. Bước SGD gấp đôi, $(\tfrac12;-5)$.

**Kiểm tra lại.** Ở (c), $m$ nhỏ đi $10$ lần nhưng $\sqrt \nu$ nhỏ đi $\sqrt{1000}\approx31{,}6$ lần, nên bỏ hiệu chỉnh làm bước dài ra.
:::

### Mức vận dụng

::: exercise Bài tập 08.6 (Một bước DQN có cắt phần thưởng; mạng mục tiêu trên mảnh hai trạng thái)
Giả sử, như lô trộn của Ví dụ 08.8, bộ nhớ chứa theo thứ tự lưu $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ có từ trước, rồi $\tau_0$, $\tau_1$, $\tau_2$ của lượt 1. Lô rút được là $\{(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{nh},-10,\mathrm Q)\}$; $\theta=\theta^-=(\tfrac58;\tfrac{33}{32})$; phần thưởng được cắt như mục 5.2.

- (a) Tính mục tiêu của hai mẫu.
- (b) Tính dự đoán và sai số.
- (c) Tính $\theta$ sau một bước.
- (d) Hành động tham lam ở Nóng là gì? So với lô cùng mẫu không cắt phần thưởng của Ví dụ 08.8.
- (e) Trên mảnh hai trạng thái của Mệnh đề 08.16 với $\gamma=\tfrac34$, $\alpha=\tfrac14$, $C=2$, tính hệ số chu kỳ và so với $(\tfrac98)^2$. Mạng mục tiêu có ngăn được phân kỳ trên mảnh này không?
:::

::: hint
Phần thưởng $2$ cắt thành $1$, phần thưởng $-10$ thành $-1$. (e) Dùng $\kappa_C=2\gamma-(2\gamma-1)(1-\alpha)^C$.
:::

::: solution
**Câu (a).** $\mathbf q_{\theta^-}(2)=(\tfrac54;\tfrac{33}{16})$, nên $y_1=1+\tfrac12\cdot\tfrac{33}{16}=\tfrac{65}{32}$; mẫu thứ hai kết thúc, $y_2=-1$.

**Câu (b).** $q_1=Q_\theta(1,\mathrm{nh})=\tfrac{33}{32}$, $\delta_1=1$; $q_2=Q_\theta(2,\mathrm{nh})=\tfrac{33}{16}$, $\delta_2=-1-\tfrac{33}{16}=-\tfrac{49}{16}$.

**Câu (c).** Cả hai mẫu có hành động nhanh: $\theta_{\mathrm{nh}}\leftarrow\tfrac{33}{32}+\tfrac18\bigl(1\cdot1-\tfrac{49}{16}\cdot2\bigr)=\tfrac{33}{32}-\tfrac{41}{64}=\tfrac{25}{64}$; $\theta_{\mathrm{ch}}$ giữ $\tfrac58$.

**Câu (d).** $Q_\theta(2,\mathrm{nh})=\tfrac{25}{32}<Q_\theta(2,\mathrm{ch})=\tfrac54$: hành động tham lam ở Nóng về chậm. Không cắt phần thưởng, bước theo $\theta_{\mathrm{nh}}$ là $-\tfrac{177}{64}$ và $\theta_{\mathrm{nh}}=-\tfrac{111}{64}$; cắt phần thưởng làm bước kéo xuống ngắn hơn, $-\tfrac{41}{64}$, nhưng vẫn sửa được hành động ở Nóng.

**Câu (e).** $\kappa_2=\tfrac32-\tfrac12\cdot\tfrac9{16}=\tfrac{39}{32}\approx1{,}219$, nhỏ hơn $(\tfrac98)^2=\tfrac{81}{64}\approx1{,}266$ nhưng lớn hơn $1$: $w$ vẫn tăng không chặn, nên mạng mục tiêu không ngăn phân kỳ trên mảnh này (Mệnh đề 08.16).

**Kiểm tra lại.** Ở (a), chỉ phần thưởng bị cắt; phần bootstrap $\tfrac12\cdot\tfrac{33}{16}$ giữ nguyên.
:::

<!-- note-collapsed -->
## Đọc thêm: Mạng có tầng ẩn, bộ nhớ, bộ tối ưu và hàm mất mát Huber

### Một cập nhật của mạng có tầng ẩn

Mọi lượt chạy tay của chương dùng mạng không tầng ẩn, trong đó một bước trên mẫu có hành động $a$ chỉ đổi khối $\theta_a$. Với một tầng ẩn, tham số của tầng ẩn dùng chung cho mọi hành động, nên một bước trên một mẫu đổi giá trị của cả hai hành động.

::: example Ví dụ 08.16 (Ba bước của mạng một nơ-ron ẩn trên lượt 1)
**Dữ kiện.** Xe đua, $\gamma=\tfrac12$, $\alpha=\tfrac14$; mạng $Q_\theta(o,a)=u_a\,\mathrm{ReLU}(\omega\,o)$ với tham số $\theta=(\omega;u_{\mathrm{ch}};u_{\mathrm{nh}})$, khởi tạo $(1;0;0)$; Q-learning trực tuyến (Thuật toán 08.6) trên ba chuyển đầu của lượt 1. Khi $\omega\,o>0$, $\partial Q_\theta(o,a)/\partial u_a=\mathrm{ReLU}(\omega\,o)$ và $\partial Q_\theta(o,a)/\partial \omega=u_a\,o$.

**Bước trên $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$.** $y=2+\tfrac12\max(0;0)=2$, $q=0$, $\delta=2$. Vì $u_{\mathrm{nh}}=0$, đạo hàm theo $\omega$ bằng $0$; đạo hàm theo $u_{\mathrm{nh}}$ là $\mathrm{ReLU}(1)=1$. Do đó $u_{\mathrm{nh}}=\tfrac14\cdot2=\tfrac12$ và $\omega$ giữ $1$.

**Bước trên $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$.** $\mathbf q_\theta(1)=(0;\tfrac12)$, $y=1+\tfrac12\cdot\tfrac12=\tfrac54$, $q=0$, $\delta=\tfrac54$. Lần này chỉ $u_{\mathrm{ch}}$ đổi, với đạo hàm $\mathrm{ReLU}(2)=2$: $u_{\mathrm{ch}}=\tfrac14\cdot\tfrac54\cdot2=\tfrac58$; đạo hàm theo $\omega$ là $u_{\mathrm{ch}}\cdot2=0$.

**Bước trên $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$.** $\mathbf q_\theta(2)=(\tfrac54;1)$, $y=\tfrac{21}8$, $q=\tfrac12$, $\delta=\tfrac{17}8$. Gradient theo $u_{\mathrm{nh}}$ là $1$, theo $\omega$ là $u_{\mathrm{nh}}\cdot1=\tfrac12$, nên

$$
u_{\mathrm{nh}}=\tfrac12+\tfrac14\cdot\tfrac{17}8=\tfrac{33}{32},\qquad \omega=1+\tfrac14\cdot\tfrac{17}8\cdot\tfrac12=\tfrac{81}{64}.
$$

**Giá trị sau bước.** $\mathbf q_\theta(1)=\tfrac{81}{64}(\tfrac58;\tfrac{33}{32})=(\tfrac{405}{512};\tfrac{2673}{2048})$ và $\mathbf q_\theta(2)=(\tfrac{405}{256};\tfrac{2673}{1024})$. Mẫu có hành động nhanh ở Mát làm $Q_\theta(2,\mathrm{ch})$ tăng từ $\tfrac54$ lên $\tfrac{405}{256}\approx1{,}58$, vì $\omega$ là tham số chung của mọi giá trị.
:::

Hai bước đầu cho đúng số của mạng không tầng ẩn, vì gradient theo $\omega$ bằng $0$ khi $u_a=0$. Từ bước thứ ba, tích $u_a\,\omega$ xuất hiện, và phân số lớn nhanh.

### Bộ nhớ phát lại: tensor, dung lượng và giới hạn

**Kích thước tensor.** Với cấu hình Atari của Ví dụ 08.12, một lô gồm các tensor sau:

| Thành phần | Cỡ | Kiểu |
|---|---|---|
| quan sát $O$ | $[32,4,84,84]$ | số nguyên 8 bit |
| hành động $A$ | $[32]$ | số nguyên |
| phần thưởng $R$, cờ $Z$ | $[32]$, $[32]$ | số thực, $\{0,1\}$ |
| quan sát kế $O'$ | $[32,4,84,84]$ | số nguyên 8 bit |
| $\mathbf q_\theta(O)$ và $\mathbf q_{\theta^-}(O')$ | $[32,\lvert\mathcal A\rvert]$ | số thực |
| $q$ sau phép chọn, $\max_{a'}\mathbf q_{\theta^-}(O')$ | $[32]$ | số thực |

**Dung lượng.** Một khung $84\times84$ có $7\,056$ điểm ảnh, mỗi điểm một byte. Lưu riêng $O$ và $O'$ của mỗi mẫu, mỗi quan sát bốn khung, thì $10^6$ chuyển cần $2\cdot4\cdot7\,056\cdot10^6\approx56{,}4$ GB. Hai quan sát liền nhau dùng chung ba khung, và $O'$ của một chuyển là $O$ của chuyển kế trong cùng lượt; lưu mỗi khung một lần thì cần khoảng $7\,056\cdot10^6$ byte $\approx7{,}06$ GB, và mỗi lô ghép lại $\varphi$ từ các khung theo chỉ số.

**Cỡ mẫu hiệu dụng.** Giả sử một tọa độ $h_i$ của gradient mẫu có phương sai $\sigma^2$, và tương quan giữa hai mẫu cách nhau $\ell$ bước là $0{,}9^\ell$. Với trung bình $\bar h$ của bốn mẫu liền nhau,

$$
\operatorname{Var}\bar h=\frac{\sigma^2}{16}\bigl(4+2(3\cdot0{,}9+2\cdot0{,}81+0{,}729)\bigr)\approx0{,}881\,\sigma^2 .
$$

Bốn mẫu độc lập cho $0{,}25\,\sigma^2$. Cỡ mẫu hiệu dụng (effective sample size), số mẫu độc lập cho cùng phương sai, là $\sigma^2/\operatorname{Var}\bar h\approx1{,}13$: bốn mẫu liền nhau chỉ đáng khoảng một mẫu độc lập.

**Tỉ số lấy mẫu quan trọng trên xe đua.** Với $\theta=(\tfrac58;-5)$, chính sách tham lam ở Mát chọn chậm. Hành vi ε-tham lam với $\varepsilon=\tfrac12$ chọn nhanh ở Mát với xác suất $\tfrac14$, chính sách đích với xác suất $0$. Nhân sai số của mẫu $(\mathrm M,\mathrm{nh},\cdot,\cdot)$ với tỉ số $\pi(\mathrm{nh}\mid\mathrm M)/b(\mathrm{nh}\mid\mathrm M)=0$ thì mẫu đó không bao giờ đổi $Q_\theta(1,\mathrm{nh})$, dù kỳ vọng của mục tiêu khi biết $(\mathrm M,\mathrm{nh})$ không phụ thuộc hành vi (Mệnh đề 08.9). Tỉ số chỉ cần cho các hành động sau $A_i$, như ở mục tiêu $n$ bước, nơi $A_{t+1},\dots,A_{t+n-1}$ lấy từ hành vi đã ghi mẫu (Sutton và Barto 2018, §7.3).

**Giới hạn của phép rút đều.** Phép rút đều cho mọi mẫu trong $\mathcal D$ cùng xác suất, nên các chuyển hiếm mà có sai số lớn, như chuyển kết thúc ở Nóng, được rút ít như mọi chuyển khác; bộ nhớ hữu hạn còn ghi đè mẫu cũ bất kể mẫu đó có ích hay không (Mnih và cộng sự 2013, tr. 4–5). Với lô hai mẫu rút không hoàn lại từ $N$ mẫu, xác suất lô gồm hai chuyển kề nhau trong $\mathcal D$ là $(N-1)/\binom N2=2/N$; với $N=10^6$, xác suất này là $2\cdot10^{-6}$.

**Độ trễ của mạng mục tiêu.** Giữa hai lần đồng bộ, $\theta^-$ là tham số của tối đa $C$ bước tối ưu trước, tức $C\,F$ bước môi trường trước. Với cấu hình Atari, đó là $4\cdot10^4$ bước môi trường. Mục tiêu do đó có thể dùng giá trị của một chính sách đã cũ; tại mỗi lần đồng bộ, mục tiêu của mọi mẫu đổi cùng lúc, nên $L_B$ có thể nhảy lên ngay sau mốc đồng bộ.

### Hiệu chỉnh độ chệch của Adam và so sánh bộ tối ưu

**Vì sao cần hiệu chỉnh.** Với $m_0=0$, sau $k$ bước $m_k=(1-\beta_1)\sum_{j=1}^{k}\beta_1^{\,k-j}g_j$. Nếu mọi $g_j$ có cùng kỳ vọng $\bar g$, thì

$$
\mathbb E[m_k]=(1-\beta_1)\,\bar g\sum_{j=1}^{k}\beta_1^{\,k-j}=(1-\beta_1^{\,k})\,\bar g,
$$

nên $\hat m_k=m_k/(1-\beta_1^{\,k})$ có kỳ vọng $\bar g$; lập luận tương tự cho $\nu_k$ và $\mathbb E[g^2]$. Không hiệu chỉnh, $m_k$ và $\nu_k$ đều nhỏ ở các bước đầu, nhưng $\sqrt{\nu_k}$ nhỏ hơn theo tỉ lệ $\sqrt{1-\beta_2^{\,k}}$, còn $m_k$ theo tỉ lệ $1-\beta_1^{\,k}$. Với $\beta_1=0{,}9$, $\beta_2=0{,}999$ và $k=1$, tỉ số $m/\sqrt \nu$ bằng $0{,}1/\sqrt{0{,}001}=\sqrt{10}$ lần $\hat m/\sqrt{\hat\nu}$.

**Hai bước trên cùng gradient.** Với $g=(-1;10)$ ở hai bước liền, $\alpha=\tfrac14$: Adam có hiệu chỉnh cho bước $(\tfrac14;-\tfrac14)$ ở cả hai bước; bỏ hiệu chỉnh cho $\approx(0{,}791;-0{,}791)$ ở bước đầu và $\approx(1{,}062;-1{,}062)$ ở bước hai.

**So sánh.**

| Bộ tối ưu | Đại lượng giữ thêm | Nhân gradient với hằng $c>0$ | Bước đầu với $g=(-1;10)$, $\alpha=\tfrac14$ |
|---|---|---|---|
| SGD | không | bước nhân $c$ | $(\tfrac14;-\tfrac52)$ |
| RMSProp, $\rho=\tfrac34$ | $\nu$ | bước không đổi, bỏ qua $\epsilon_{\mathrm{opt}}$ | $(\tfrac12;-\tfrac12)$ |
| Adam, không hiệu chỉnh | $m$, $\nu$ | bước không đổi, bỏ qua $\epsilon_{\mathrm{opt}}$ | $\approx(0{,}791;-0{,}791)$ |
| Adam | $m$, $\nu$ | bước không đổi, bỏ qua $\epsilon_{\mathrm{opt}}$ | $(\tfrac14;-\tfrac14)$ |

Cột thứ ba giải thích vì sao hệ số $\tfrac12$ của $L_B$ không đổi bước của RMSProp và Adam, nhưng đổi bước của SGD.

### Cắt sai số và hàm mất mát Huber

**Hàm Huber.** Với ngưỡng $\eta>0$, hàm mất mát Huber của sai số $\delta$ là

$$
\ell_\eta(\delta)=\begin{cases}\tfrac12\delta^2,&\lvert\delta\rvert\le\eta,\\[2pt] \eta\bigl(\lvert\delta\rvert-\tfrac12\eta\bigr),&\lvert\delta\rvert>\eta,\end{cases}
\qquad \ell_\eta'(\delta)=\operatorname{clip}(\delta,-\eta,\eta),
$$

theo tài liệu của hàm `smooth_l1_loss` trong PyTorch với $\eta=1$. Thay $\tfrac12\delta_i^2$ trong $L_B$ bằng $\ell_1(\delta_i)$ cho bước $\theta+\tfrac{\alpha}{\lvert B\rvert}\sum_i\operatorname{clip}(\delta_i,-1,1)\,\nabla_\theta q_i$: đúng phép cắt sai số vào $[-1,1]$ của Mnih và cộng sự (2015, Methods). Hàm dưới đây có cùng chữ ký với `td_loss`.

```python fold
def huber_loss(theta, batch, y, n_actions):
    # hàm mất mát Huber trên lô: ℓ(δ) = δ²/2 khi |δ| ≤ 1, |δ| − 1/2 khi |δ| > 1; L_B = 1/|B| Σ_i ℓ(δ_i)
    # đạo hàm theo q_i là −clip(δ_i, −1, 1): cùng bước với cắt sai số TD vào [−1, 1] (Mnih và cộng sự 2015)
    nB, L, g = len(batch), 0, [0] * len(theta)
    for (o, a, *_), yi in zip(batch, y):
        delta = yi - q_net(theta, o, n_actions)[a]
        L += (delta ** 2 / 2 if abs(delta) <= 1 else (2 * abs(delta) - 1) / 2) / nB
        dc = delta / max(1, abs(delta))                  # sai số đã cắt vào [−1, 1]
        g = [gj - dc * xj / nB for gj, xj in zip(g, grad_q(theta, o, a, n_actions))]
    return L, g
```

**Trên lượt chạy tay của DQN.** Ở bước $t=4$ của Ví dụ 08.11, $\delta=(2;-\tfrac{175}{16})$. Với hàm bình phương, mẫu kết thúc góp $\tfrac18\cdot(-\tfrac{175}{16})\cdot2=-\tfrac{175}{64}$ vào bước của $\theta_{\mathrm{nh}}$, mẫu kia góp $\tfrac14$. Cắt chỉ ở bước này cho sai số $(1;-1)$ và $\theta_{\mathrm{nh}}=\tfrac{15}{32}+\tfrac18(1-2)=\tfrac{11}{32}$, thay cho $-\tfrac{129}{64}$. Cắt ở mọi bước của Ví dụ 08.11 cho $\theta$ lần lượt $(\tfrac14;\tfrac18)$, $(\tfrac38;\tfrac14)$, $(\tfrac38;\tfrac18)$. Giá trị hàm mất mát của mẫu kết thúc là $\ell_1(-\tfrac{175}{16})=\tfrac{175}{16}-\tfrac12=\tfrac{167}{16}$, so với $\tfrac12\delta^2\approx59{,}8$.

**Trên Q-learning trực tuyến.** Ở bước $t=3$ của Ví dụ 08.5, sai số $-\tfrac{193}{16}$ cắt thành $-1$ cho $\theta_{\mathrm{nh}}=\tfrac{33}{32}-\tfrac14\cdot2=\tfrac{17}{32}$, thay cho $-5$: sau một lần quá nhiệt, hành động nhanh ở Nóng vẫn có giá trị dương. Cắt ở mọi bước của lượt 1 cho $\theta=(\tfrac12;0)$.

**Cắt sai số khác cắt phần thưởng.** Cắt phần thưởng đổi mục tiêu, nên đổi bài toán (Ví dụ 08.15). Cắt sai số giữ mục tiêu và chỉ giới hạn độ dài đóng góp của mỗi mẫu vào bước, nên mẫu có sai số lớn cần nhiều bước hơn để kéo dự đoán về mục tiêu.

## Hướng dẫn đọc thêm và tài liệu tham khảo

**Hướng dẫn đọc thêm.**

- Mnih và cộng sự (2015) là bài báo chính của DQN; phần Methods và các bảng Extended Data 1–4 chứa tiền xử lý, kiến trúc, siêu tham số, kết quả trên 49 trò và phép thử loại bỏ.
- Mnih và cộng sự (2013) là phiên bản đầu, trên bảy trò, với lập luận về bộ nhớ phát lại ở tr. 4–5.
- Sutton và Barto (2018) §16.5 tóm tắt DQN như một ứng dụng của Q-learning bán gradient; §9.7 trình bày mạng nhiều tầng như một lớp hàm xấp xỉ; §11.3 trình bày bộ ba bất ổn.
- Tài liệu Gymnasium về `terminated` và `truncated`, và tài liệu PyTorch về `smooth_l1_loss`, `torch.optim.RMSprop`, `torch.optim.Adam`, cho các quy ước cài đặt dùng trong notebook.

**Tài liệu tham khảo.**

- V. Mnih, K. Kavukcuoglu, D. Silver, A. Graves, I. Antonoglou, D. Wierstra, M. Riedmiller, "Playing Atari with Deep Reinforcement Learning", *NIPS Deep Learning Workshop*, 2013, arXiv:1312.5602.
- V. Mnih, K. Kavukcuoglu, D. Silver và cộng sự, "Human-level control through deep reinforcement learning", *Nature* 518 (2015), tr. 529–533.
- R. S. Sutton, A. G. Barto, *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press, 2018: §7.3, §9.7, §11.2–11.3, §16.5.
- Notebook của chương: `thuc-hanh-dqn-cartpole-lunarlander-flappybird.ipynb`.

**Nguồn theo mục.** Mục 1.1, 3.3–3.4 và 5: Mnih và cộng sự (2015, Methods, Extended Data Table 1–4). Mục 2.4 và 3.1: Mnih và cộng sự (2013, tr. 4–5; 2015, tr. 529 và Methods). Mục 2.1, 3.4 và 5.1: Sutton và Barto (2018, §9.7, §11.3, §16.5).
