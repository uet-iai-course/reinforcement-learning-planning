# Bài 01 — Giới thiệu Học tăng cường

Người chơi Tic-tac-toe chỉ biết thắng thua ở cuối ván nhưng phải chọn từng nước trước đó. Trên một thế cờ Tic-tac-toe, chúng ta dựng các đối tượng sau:

- vòng tương tác giữa tác tử và môi trường;
- lợi tức, tổng các phần thưởng đến sau một nước;
- chính sách và hàm giá trị;
- mô hình của môi trường;
- phép cập nhật giá trị bằng sai phân thời gian (temporal difference, TD), cùng cách thỉnh thoảng chọn nước ngẫu nhiên để thăm dò.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Mô tả một bài toán ra quyết định bằng tác tử, môi trường, trạng thái, quan sát, hành động và phần thưởng; chỉ ra một trường hợp trạng thái khác quan sát.
2. Phân biệt phần thưởng với nhãn của học có giám sát.
3. Tính lợi tức của một lượt hữu hạn bằng hệ thức đệ quy, đi ngược từ cuối lượt.
4. Phân biệt chính sách, hàm giá trị và mô hình; giải thích vì sao giá trị phụ thuộc chính sách và vì sao phân tích một bước cần mô hình.
5. Thực hiện phép cập nhật giá trị thế cờ bằng sai phân thời gian trên một ván Tic-tac-toe.
6. Giải thích xung đột giữa thăm dò và khai thác, và vai trò của việc thỉnh thoảng chọn nước ngẫu nhiên.

## Kiến thức tiên quyết

- **Biến ngẫu nhiên rời rạc và kỳ vọng.** Biến ngẫu nhiên $X$ nhận hữu hạn giá trị có kỳ vọng $\mathbb E[X]=\sum_x x\,\Pr(X=x)$. Kỳ vọng tuyến tính: $\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$ và $\mathbb E[\beta X]=\beta\,\mathbb E[X]$ với mọi hằng số $\beta$.
- **Kỳ vọng có điều kiện** (conditional expectation). Với sự kiện $\{Y=y\}$ có xác suất dương, $\mathbb E[X\mid Y=y]=\sum_x x\,\Pr(X=x\mid Y=y)$. Công thức kỳ vọng toàn phần (law of total expectation) là

  $$
  \mathbb E[X\mid Y=y]=\sum_{z}\Pr(Z=z\mid Y=y)\,\mathbb E[X\mid Y=y,Z=z],
  $$

  trong đó tổng lấy trên các $z$ có $\Pr(Z=z,Y=y)>0$.
- **Học có giám sát** (supervised learning). Dữ liệu là $n$ cặp $(x_i,y_i)$, trong đó nhãn (label) $y_i$ là đầu ra đúng cho đầu vào $x_i$. Hàm dự đoán $f$ được chọn để làm nhỏ mất mát trung bình $\frac1n\sum_{i=1}^n\ell(f(x_i),y_i)$, trong đó $\ell$ là hàm mất mát. Các cặp được giả thiết độc lập và cùng phân phối (independent and identically distributed, i.i.d.).

**Câu hỏi ôn nhanh.**

1. Một đồng xu cân đối được tung; mặt ngửa cho $X=1$, mặt sấp cho $X=0$. Tính $\mathbb E[3X+1]$.
2. Chọn đều một trong ba hộp; hộp thứ $z$ chứa một quả bóng đỏ với xác suất $\frac z3$. Gọi $X=1$ nếu quả bóng lấy ra màu đỏ, $X=0$ nếu không. Tính $\mathbb E[X]$ bằng công thức kỳ vọng toàn phần.
3. Đổi thứ tự $n$ cặp $(x_i,y_i)$ thì mất mát trung bình của một hàm dự đoán $f$ có đổi không? Vì sao?

::: solution Lời giải câu hỏi ôn nhanh
1. $\mathbb E[X]=\frac12\cdot1+\frac12\cdot0=\frac12$, nên theo tính tuyến tính $\mathbb E[3X+1]=3\cdot\frac12+1=\frac52$.
2. Với $Z$ là số hộp, $\mathbb E[X\mid Z=z]=\frac z3$ và $\Pr(Z=z)=\frac13$, nên $\mathbb E[X]=\frac13\big(\frac13+\frac23+1\big)=\frac23$.
3. Không đổi. Mất mát trung bình là một tổng chia cho $n$, và phép cộng giao hoán.
:::

## Bảng ký hiệu

Mỗi chữ giữ một nghĩa trong cả chương.

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $t$ | bước quyết định; trong Tic-tac-toe, số nước X đã đi | $\{0,1,2,\dots\}$ |
| $T$, $L$ | thời điểm kết thúc lượt; số bước tối đa của một lượt | số nguyên dương, $T\le L$ |
| $S_t$, $O_t$, $A_t$ | trạng thái, quan sát, hành động ở bước $t$ | biến ngẫu nhiên |
| $\mathcal A(s)$ | tập hành động hợp lệ ở trạng thái $s$ | tập hữu hạn khác rỗng |
| $R_{t+1}$ | phần thưởng của chuyển từ bước $t$ sang bước $t+1$ | số thực |
| $H_t$, $h$ | lịch sử đến bước $t$; một giá trị cụ thể của nó | dãy hữu hạn |
| $G_t$ | lợi tức từ bước $t$ | biến ngẫu nhiên thực, $G_T=0$ |
| $\pi(a\mid h)$, $\pi(a\mid s)$ | chính sách của tác tử | phân phối trên $\mathcal A(s)$ |
| $\pi_u$, $\pi_w$ | chọn đều; thắng ngay nếu được, nếu không thì chọn đều | chính sách của X |
| $\sigma(\cdot\mid\tilde s)$ | chính sách của người chơi O | phân phối trên các ô trống |
| $v_\pi(h)$, $v_\pi(s)$ | giá trị thật dưới chính sách $\pi$ | $\mathbb R$ |
| $p$, $q$ | hai thế cờ cố định của chương | thế cờ đến phiên X |
| $\tilde s$, $\tilde s_a$ | thế cờ sau nước đi (afterstate); thế cờ ngay sau khi X đánh ô $a$ từ $p$ | thế cờ đến phiên O |
| $V$ | bảng ước lượng giá trị đang học | $V(\tilde s)\in[0,1]$ |
| $c$; $r_{\text{thua}}$ | chi phí một lần di chuyển của robot; phần thưởng của X ở ván thua | số thực |
| $\alpha$, $\varepsilon$ | bước học; xác suất chọn ngẫu nhiên | $\alpha\in(0,1]$, $\varepsilon\in[0,1]$ |

Tên hành động và tên quan sát viết chữ đứng ($\text{phải}$, $\text{sạch}$); chữ O đứng chỉ người chơi O, còn $O_t$ nghiêng chỉ quan sát. Giá trị $v_\pi$ ứng với $V^\pi$ của giáo trình *Học máy thống kê*.

<!-- note-topic-id: lec-01-topic-01 -->
## 1. Bài toán quyết định tuần tự

Trong một ván Tic-tac-toe, người chơi X đứng trước bốn ô trống và phải chọn một ô. Kết quả của nước đó phụ thuộc cả các nước sau của X lẫn cách chơi của người chơi O. X biết luật chơi và nhớ được các ván đã chơi, nhưng không biết O chọn nước thế nào. Bài toán của X là tìm một cách chọn nước ở mọi thế cờ cho xác suất thắng cao. Bài toán này có ba đặc điểm:

- người ra quyết định chọn liên tiếp nhiều hành động;
- mỗi hành động thay đổi tình huống của các lựa chọn sau;
- đánh giá chỉ đến sau cả chuỗi hành động.

Bài toán có ba đặc điểm đó gọi là **bài toán quyết định tuần tự** (sequential decision problem). Học tăng cường (reinforcement learning) giải bài toán quyết định tuần tự từ dữ liệu do chính các quyết định sinh ra. Chúng ta dựng các khái niệm của nó trên Tic-tac-toe, theo sơ đồ sau.

![Sáu khối nối bằng mũi tên: quyết định tuần tự; tác tử và môi trường; phần thưởng và lợi tức; chính sách và giá trị; cập nhật giá trị; nước ε-tham lam.](img/lec-01/so-do-neo.svg)

Sáu khối ứng với sáu mục: bài toán, ba nhóm khái niệm phát biểu bài toán, phép học bảng giá trị từ các ván đã chơi, và cách sửa một giới hạn của phép học đó.

### 1.1 Ví dụ: Tic-tac-toe

Tic-tac-toe chơi theo các luật sau:

- bàn cờ $3\times3$, các ô đánh số 1 đến 9 theo hàng, từ trái sang phải và từ trên xuống dưới;
- hai người luân phiên đặt quân X và quân O vào một ô trống, mỗi lần một quân; mỗi lần đặt quân là một nước đi (move);
- ai có ba quân thẳng hàng theo hàng, cột hoặc đường chéo trước thì thắng, và ván kết thúc;
- bàn đầy mà không ai có ba quân thẳng hàng thì hòa.

Một bàn cờ có tám đường thẳng hàng: ba hàng 1–2–3, 4–5–6, 7–8–9; ba cột 1–4–7, 2–5–8, 3–6–9; hai đường chéo 1–5–9, 3–5–7.

![Bàn cờ của thế cờ p: X ở ô 3, 5; O ở ô 2, 7, 8; bốn ô trống mang số 1, 4, 6, 9.](img/lec-01/ban-co-p.svg)

Hình trên là thế cờ dùng xuyên suốt chương: các ô đã có quân không mang số, bốn ô trống mang số 1, 4, 6, 9 là bốn nước X có thể đi. Trong chương, nước $a$ là nước đánh ô $a$; thứ tự các nước được viết bằng chữ: nước đầu tiên, nước thứ hai.

::: example Ví dụ 01.1 (Thế cờ $p$ và bốn nước)
**Dữ kiện.** Thế cờ $p$: X ở ô 3 và 5; O ở ô 2, 7 và 8; các ô 1, 4, 6, 9 trống; đến phiên X. Luật chơi như trên.

**Thế cờ hợp lệ.** O có ba quân, X có hai, nên O đi trước; chưa ai có ba quân thẳng hàng.

**Đe dọa có sẵn.** X không có nước thắng ngay. O đe dọa đường 7–8–9: nếu ô 9 còn trống ở phiên O, O đánh ô 9 thì thắng.

**Hệ quả của từng nước.**

- X đánh ô 1: X đe dọa đường 1–5–9 ở ô 9, nhưng ô 9 vẫn trống ở phiên O.
- X đánh ô 4: X đe dọa đường 4–5–6 ở ô 6; ô 9 vẫn trống ở phiên O.
- X đánh ô 6: X đe dọa đường 3–6–9 và 4–5–6; ô 9 vẫn trống ở phiên O.
- X đánh ô 9: X chặn đường 7–8–9 và đe dọa hai đường 1–5–9 và 3–6–9, ở ô 1 và ô 6. O chỉ chặn được một ô, nên X thắng ở nước sau.

**Diễn giải.** Sau nước 9, X thắng chắc, dù không nước nào kết thúc ván ngay; sau ba nước còn lại, kết quả tùy nước của O.
:::

Lập luận của Ví dụ 01.1 chỉ dùng được cho thế cờ này. Để so sánh bốn nước bằng con số, ta cần biết O trả lời mỗi nước thế nào.

<!-- note-topic-id: lec-01-topic-08 -->
### 1.2 Cây trò chơi và giới hạn của mô hình cố định

Cách làm trực tiếp là liệt kê mọi diễn biến từ $p$. **Cây trò chơi** (game tree) từ một thế cờ là cây có gốc là thế cờ đó, mỗi nút là một thế cờ, mỗi cạnh là một nước hợp lệ của người đến phiên, và mỗi lá là một thế cờ kết thúc ván.

![Cây trò chơi hai mức từ p: bốn nước của X, mỗi nước ba nước trả lời của O; mỗi nút ở mức hai ghi X đi tiếp hoặc O thắng, hết ván, kèm xác suất X thắng khi X thắng ngay nếu được.](img/lec-01/cay-tro-choi-p.svg)

Hình trên vẽ hai mức đầu của cây từ $p$. Mỗi nút ở mức hai là thế cờ sau nước trả lời của O; nút đó hoặc là lá "O thắng, hết ván", hoặc ghi "X đi tiếp", và mang xác suất X thắng khi X đánh nước thắng ngay nếu có. Giả sử O chọn đều trên các ô trống. Với mỗi nước của X, ta đếm trong ba nước trả lời của O số nước dẫn tới X thắng:

- nước 1: X thắng sau O 4 hoặc O 6, thua sau O 9; xác suất $\tfrac23$;
- nước 4: X thắng sau O 1; sau O 6 X hết đường thắng; thua sau O 9; xác suất $\tfrac13$;
- nước 6: X thắng sau O 1 hoặc O 4, thua sau O 9; xác suất $\tfrac23$;
- nước 9: mọi nước của O để lại một đường thắng cho X; xác suất $1$.

Bốn con số $\tfrac23,\tfrac13,\tfrac23,1$ xếp nước 9 đứng đầu như Ví dụ 01.1, nhưng cần một giả thiết về cách chơi của O.

::: remark Nhận xét 01.1 (Giới hạn của tìm kiếm với mô hình cố định)
- **Cần biết đối thủ.** Bốn xác suất trên đúng khi O chọn đều. Nếu O luôn đánh nước thắng ngay khi có, sau nước 1, 4 hoặc 6 O đánh ô 9 và thắng, nên ba xác suất đầu bằng $0$.
- **Không gian tìm kiếm lớn.** Từ bàn trống với X đi trước, cây trò chơi có $255\,168$ ván và $5\,478$ thế cờ khác nhau; backgammon có khoảng $10^{20}$ thế cờ (Sutton và Barto 2018, §1.5).
- **Đối thủ thay đổi.** Nếu O đổi cách chơi, các xác suất tính sẵn sai, và chương trình chỉ tra các con số đó không tự sửa.

Học tăng cường xử lý giới hạn thứ nhất và thứ ba: nó dùng kết quả của các ván đã chơi để sửa cách chọn nước, không cần biết trước cách chơi của đối thủ.
:::

### 1.3 Ứng dụng

Các hệ thống sau dùng Học tăng cường cho bài toán chọn hành động khi đánh giá đến muộn:

- **TD-Gammon** (Tesauro 1995) chơi backgammon bằng cách học xác suất thắng từ mỗi thế cờ qua các ván tự chơi; bản 3.0 chơi gần bằng, có thể hơn, những người chơi giỏi nhất (Sutton và Barto 2018, §16.1).
- **DQN** (Mnih và cộng sự 2015) học chơi 49 trò Atari từ ảnh màn hình bằng một mạng nơ-ron (neural network) ước lượng giá trị của từng hành động; nó đạt ít nhất $75\%$ điểm của một người thử nghiệm chuyên nghiệp ở $29$ trong $46$ trò có điểm của người để so (Sutton và Barto 2018, §16.5).
- **AlphaGo** (Silver và cộng sự 2016) chơi cờ vây bằng học có giám sát từ ván của người, Học tăng cường qua tự chơi và tìm kiếm cây; nó thắng Lee Sedol $4$–$1$ (Sutton và Barto 2018, §16.6).
- **InstructGPT** (Ouyang và cộng sự 2022) tinh chỉnh một mô hình ngôn ngữ (language model) theo phần thưởng của một mô hình phần thưởng (reward model), học từ thứ hạng do người gán cho các câu trả lời của cùng một câu lệnh. Câu trả lời gồm nhiều từ sinh lần lượt; phần thưởng đến sau khi sinh xong cả câu.

**Câu hỏi tự kiểm tra.**

1. Ở thế cờ $p$, vì sao nước 6 tạo hai đe dọa mà xác suất thắng chỉ là $\tfrac23$ khi O chọn đều?
2. Giả sử O luôn đánh nước thắng ngay khi có, nếu không thì chọn đều, còn X đánh nước thắng ngay khi có. Xác suất X thắng sau nước 9 là bao nhiêu, và vì sao không đổi so với khi O chọn đều?

::: solution Lời giải câu hỏi tự kiểm tra
1. Sau nước 6, ô 9 vẫn trống ở phiên O; với xác suất $\tfrac13$ O đánh ô 9 và thắng trước khi X dùng được đe dọa nào. Với xác suất $\tfrac23$ O đánh ô 1 hoặc ô 4, và X thắng ở nước sau.
2. Vẫn bằng $1$. Sau nước 9, O không có nước thắng ngay, nên O chọn đều như trước; mọi nước của O chỉ chặn được một trong hai đường 1–5–9 và 3–6–9.
:::

Cây trò chơi cho xác suất thắng của từng nước khi biết cách chơi của O. Không biết cách chơi đó, X chỉ còn dữ liệu của các ván đã chơi.

<!-- note-topic-id: lec-01-topic-02 -->
## 2. Tác tử, môi trường và tín hiệu học

Xét một ván từ thế cờ $p$. X đánh ô 4; O trả lời ô 1, cho thế cờ $q$ gồm X ở ô 3, 4, 5, O ở ô 1, 2, 7, 8, còn trống ô 6 và ô 9; X đánh ô 6, có hàng 4–5–6 và thắng. Ván là một dãy luân phiên: X chọn một ô, rồi bàn cờ và người chơi O trả lại thế cờ mới cùng kết quả nếu ván đã kết thúc.

### 2.1 Vòng tương tác

![Tác tử, người chơi X, gửi nước đi A t sang môi trường, gồm bàn cờ và người chơi O; môi trường trả về thế cờ S t+1 và phần thưởng R t+1.](img/lec-01/agent-environment.svg)

Trên hình, mũi tên dưới mang thế cờ sau nước trả lời của O cùng phần thưởng; hai đại lượng này có chỉ số $t+1$ vì chúng đến sau $A_t$.

::: definition Định nghĩa 01.2 (Tác tử, môi trường, vòng tương tác)
Thời gian được chia thành các bước rời rạc $t=0,1,2,\dots$.

**Tác tử** (agent) là bộ phận ra quyết định. Ở mỗi bước $t$, tác tử nhận quan sát $O_t$, thuộc một tập hữu hạn $\mathcal O$, rồi chọn một hành động (action) $A_t$ trong tập hành động hợp lệ ở bước đó.

**Môi trường** (environment) gồm mọi thứ nằm ngoài tác tử. Sau khi nhận $A_t$, môi trường trả về một số thực $R_{t+1}$, gọi là phần thưởng (reward), và quan sát kế tiếp $O_{t+1}$.

**Vòng tương tác** (agent–environment interaction loop) là dãy luân phiên

$$
O_0,\ A_0,\ R_1,\ O_1,\ A_1,\ R_2,\ O_2,\ \dots
$$

sinh ra khi hai thao tác trên lặp lại. Dãy dừng khi lượt kết thúc, tại thời điểm $T$.
:::

Trong Tic-tac-toe, tác tử là người chơi X; bàn cờ, luật chơi và người chơi O thuộc môi trường, vì X không điều khiển được nước của O. Với phần thưởng $1$ khi X thắng và $0$ trong mọi trường hợp khác, ván X 4, O 1, X 6 là dãy

$$
O_0=p,\quad A_0=4,\quad R_1=0,\quad O_1=q,\quad A_1=6,\quad R_2=1,
$$

với $T=2$. Bước $t$ đếm số nước X đã đi; nước O đánh ô 1 nằm giữa bước $0$ và bước $1$, bên trong phản hồi của môi trường.

### 2.2 Trạng thái, quan sát và lịch sử

Người chơi X nhìn thấy cả bàn cờ, nên X biết toàn bộ tình huống của ván. Một robot hút bụi có cảm biến hạn chế thì không.

![Dãy bốn ô 1 đến 4; robot ở ô 1, rác ở ô 4; dưới dãy ghi luật hành động, phần thưởng và cảm biến.](img/lec-01/robot-four-cells.svg)

::: example Ví dụ 01.2 (Robot dọn dãy bốn ô)
**Dữ kiện.**

- Dãy bốn ô đánh số 1 đến 4; robot bắt đầu ở ô 1; chỉ ô 4 có rác.
- Hành động $\text{trái}$ và $\text{phải}$ dịch robot một ô, robot đứng yên nếu đi ra ngoài dãy; $\text{hút}$ giữ nguyên vị trí và làm sạch ô đang đứng.
- Hút ở ô 4 khi còn rác cho phần thưởng $+1$ và kết thúc lượt; mọi bước khác cho $0$; lượt bị cắt sau $L=5$ hành động.
- Cảm biến chỉ báo $\text{sạch}$ hoặc $\text{bẩn}$ cho ô đang đứng, không báo vị trí.
- Robot lần lượt chọn $\text{phải}$, $\text{phải}$, $\text{phải}$, $\text{hút}$.

**Ghi từng bước.**

| $t$ | Vị trí | $O_t$ | $A_t$ | $R_{t+1}$ |
|---:|---|---|---|---:|
| $0$ | ô 1 | $\text{sạch}$ | $\text{phải}$ | $0$ |
| $1$ | ô 2 | $\text{sạch}$ | $\text{phải}$ | $0$ |
| $2$ | ô 3 | $\text{sạch}$ | $\text{phải}$ | $0$ |
| $3$ | ô 4 | $\text{bẩn}$ | $\text{hút}$ | $1$ |

Lượt kết thúc ở $T=4$. Ở ô 1, ô 2 và ô 3 robot nhận cùng quan sát $\text{sạch}$, dù số lần $\text{phải}$ còn cần để tới rác lần lượt là ba, hai và một.
:::

Robot chỉ phân biệt được ba vị trí đó qua những gì nó đã làm và đã thấy từ đầu lượt.

::: definition Định nghĩa 01.3 (Trạng thái, quan sát, lịch sử)
**Luật của môi trường** (environment dynamics) là quy tắc, có thể ngẫu nhiên, cho biết phần thưởng và cấu hình kế tiếp của môi trường khi biết cấu hình hiện tại và hành động.

**Trạng thái** (state) của môi trường tại bước $t$ là biến ngẫu nhiên $S_t$ nhận giá trị trong một tập hữu hạn $\mathcal S$. Giá trị của $S_t$ mô tả cấu hình của môi trường mà luật của môi trường dùng tới: biết $S_t$ và $A_t$ thì xác định được phân phối của phần thưởng $R_{t+1}$ và trạng thái $S_{t+1}$, không cần phần còn lại của lịch sử.

**Quan sát** (observation) $O_t\in\mathcal O$ là phần thông tin về môi trường mà tác tử nhận ở bước $t$; $O_t$ là một hàm, có thể ngẫu nhiên, của $S_t$. Khi $O_t=S_t$ ở mọi bước, ta nói tác tử quan sát đầy đủ (fully observable).

**Lịch sử** (history) đến bước $t$ là dãy

$$
H_t=(O_0,A_0,R_1,O_1,\dots,A_{t-1},R_t,O_t),\qquad H_0=(O_0),
$$

gồm mọi quan sát, hành động và phần thưởng từ đầu lượt tới bước $t$. Một giá trị cụ thể của $H_t$ được ký hiệu là $h$.

**Tập hành động hợp lệ** $\mathcal A(s)$ là tập hữu hạn khác rỗng các hành động được phép khi môi trường ở trạng thái $s$, và $A_t\in\mathcal A(S_t)$. Trong các ví dụ của chương, hoặc $\mathcal A(s)$ không phụ thuộc $s$, hoặc tác tử quan sát đầy đủ, nên tác tử luôn biết tập hành động hợp lệ từ lịch sử của nó.
:::

Trong Tic-tac-toe, khi O chọn nước chỉ theo thế cờ hiện tại, trạng thái là thế cờ khi đến phiên X, tác tử quan sát đầy đủ, và tập hành động hợp lệ là tập các ô trống: $\mathcal A(p)=\{1,4,6,9\}$. Lịch sử của ván ở mục 2.1 sau bước đầu là $H_1=(p,4,0,q)$.

Với robot của Ví dụ 01.2, cấu hình là cặp (vị trí, tình trạng ô 4), thuộc tập tám phần tử $\{1,2,3,4\}\times\{\text{còn rác},\text{hết rác}\}$. Vì lượt bị cắt sau $L$ hành động, luật của môi trường còn dùng bước $t$, nên trạng thái là cặp đó kèm $t$; robot luôn biết $t$, nên ta chỉ ghi cặp, chẳng hạn $S_0=(1,\text{còn rác})$. Tập quan sát là $\mathcal O=\{\text{sạch},\text{bẩn}\}$, với $O_t=\text{bẩn}$ khi và chỉ khi $S_t=(4,\text{còn rác})$. Sau ba bước, lịch sử là

$$
H_3=(\text{sạch},\text{phải},0,\text{sạch},\text{phải},0,\text{sạch},\text{phải},0,\text{bẩn}).
$$

::: remark Nhận xét 01.4 (Trạng thái khác quan sát)
Robot không thực hiện được quy tắc "ở ô 3 thì sang phải", vì ba trạng thái ở ô 1, 2, 3 cho cùng quan sát $\text{sạch}$; quy tắc "thấy $\text{sạch}$ thì sang phải, thấy $\text{bẩn}$ thì hút" thì thực hiện được.

Khi robot biết mình bắt đầu ở ô 1, lịch sử phân biệt được ô 1 và ô 3: ở ô 1 đầu lượt, $H_0=(\text{sạch})$; ở ô 3 sau hai lần $\text{phải}$ từ ô 1, lịch sử chứa hai hành động $\text{phải}$.
:::

### 2.3 Ba dạng tín hiệu học

Từ thế cờ $p$, nước 1 nhận $R_1=0$ khi O đánh ô 9 và thắng; nước 4 trong ván ở mục 2.1 cũng nhận $R_1=0$, dù ván đó X thắng. Một nhãn của học có giám sát sẽ nói "nước đúng ở $p$ là ô 9"; phần thưởng $0$ không phân biệt nước 1 với nước 4 và không chỉ ra nước đúng.

![Ba khối: có giám sát, nhãn trực tiếp; không giám sát, cấu trúc dữ liệu; tăng cường, tương tác và thưởng trễ.](img/lec-01/learning-signals.svg)

::: definition Định nghĩa 01.5 (Ba dạng tín hiệu học)
**Học có giám sát** là bài toán học từ tập dữ liệu $\{(x_i,y_i)\}_{i=1}^n$ cho trước, trong đó nhãn $y_i$ là đầu ra đúng cho đầu vào $x_i$; hàm dự đoán được chọn để làm nhỏ mất mát so với nhãn.

**Học không giám sát** (unsupervised learning) là bài toán học từ tập dữ liệu $\{x_i\}_{i=1}^n$ cho trước, không có nhãn. Mục tiêu là tìm cấu trúc trong dữ liệu, chẳng hạn chia các $x_i$ thành cụm theo độ tương tự.

**Học tăng cường** là bài toán học từ dãy tương tác $O_0,A_0,R_1,O_1,A_1,R_2,\dots$ (Định nghĩa 01.2), trong đó các hành động do chính tác tử chọn và tín hiệu là phần thưởng $R_{t+1}\in\mathbb R$. Phần thưởng là một số đánh giá chuyển vừa xảy ra, không cho biết hành động đúng. Mục tiêu là chọn hành động để làm lớn kỳ vọng của tổng phần thưởng từ thời điểm chọn trở đi.
:::

Vì phần thưởng chỉ đánh giá hành động đã chọn, tác tử chỉ biết một hành động khác có tốt hơn hay không sau khi thử hành động đó; cách học này gọi là thử và sai (trial-and-error).

::: remark Nhận xét 01.6 (Bốn khác biệt của Học tăng cường)
Trên các ván từ thế cờ $p$, Học tăng cường khác hai dạng học còn lại ở bốn điểm:

- **Chỉ có phần thưởng.** X không nhận "nước đúng là ô 9" mà nhận các số $0$ và $1$ của từng chuyển.
- **Phản hồi bị trễ** (delayed reward). Trong ván X 4, O 1, X 6, phần thưởng $1$ đến ở chuyển thứ hai.
- **Dữ liệu không độc lập, thứ tự có vai trò.** X đánh ô 4 ở $p$ thì $O_1$ chắc chắn có quân X ở ô 4; đổi thứ tự hai cặp (quan sát, hành động) cho dãy $(q,6)$, $(p,4)$, một dãy không thể xảy ra.
- **Hành động quyết định dữ liệu về sau.** X luôn đánh ô 1 ở $p$ thì không bao giờ thấy $q$.

Vì vậy các cặp (quan sát, hành động) của một ván không phải mẫu i.i.d., và phân phối của dữ liệu đổi khi cách chọn hành động đổi.
:::

::: exercise Bài tập 01.1 (Trạng thái và quan sát của robot dọn dãy bốn ô)
Robot dọn dãy bốn ô theo luật của Ví dụ 01.2, nhưng bắt đầu ở ô 3.

- (a) Viết $S_0$, $O_0$ và tập hành động hợp lệ.
- (b) Robot chọn $A_0=\text{phải}$. Viết $R_1$, $S_1$, $O_1$ và lịch sử $H_1$.
- (c) Liệt kê mọi trạng thái chưa kết thúc lượt cho cùng quan sát với $S_0$, và nêu số lần $\text{phải}$ mỗi trạng thái cần để tới rác.
:::

::: hint
Trạng thái là cặp (vị trí, tình trạng ô 4). Quan sát chỉ phụ thuộc ô robot đang đứng.
:::

::: solution
**Câu (a).** $S_0=(3,\text{còn rác})$, $O_0=\text{sạch}$ vì ô 3 sạch, và tập hành động hợp lệ là $\{\text{trái},\text{phải},\text{hút}\}$.

**Câu (b).** Sang phải từ ô 3 đưa robot tới ô 4, chưa hút nên $R_1=0$ và lượt chưa kết thúc. Do đó $S_1=(4,\text{còn rác})$, $O_1=\text{bẩn}$, và $H_1=(\text{sạch},\text{phải},0,\text{bẩn})$.

**Câu (c).** Quan sát $\text{sạch}$ xuất hiện khi robot đứng ở ô 1, 2 hoặc 3 lúc ô 4 còn rác: các trạng thái $(1,\text{còn rác})$, $(2,\text{còn rác})$, $(3,\text{còn rác})$, cần lần lượt ba, hai và một lần $\text{phải}$. Lịch sử ở bước $0$ chỉ gồm $O_0=\text{sạch}$, nên robot không biết mình cần bao nhiêu lần $\text{phải}$.
:::

::: exercise Bài tập 01.2 (Nhận dạng tín hiệu học)
Xếp mỗi tình huống sau vào một trong ba dạng của Định nghĩa 01.5, và nêu tín hiệu học trong tình huống đó.

- (a) $1\,000$ ảnh ô sàn, mỗi ảnh được người gán nhãn $\text{sạch}$ hoặc $\text{bẩn}$; cần dự đoán nhãn của ảnh mới.
- (b) $1\,000$ ảnh ô sàn không có nhãn; cần chia ảnh thành các nhóm giống nhau.
- (c) Người chơi X chơi Tic-tac-toe với một đối thủ chưa biết; sau mỗi nước, X nhận thế cờ mới và phần thưởng $1$ nếu vừa thắng, $0$ nếu không.
- (d) Một sinh viên chỉ biết điểm tổng kết ở cuối học kỳ, sau khi đã chọn cách học trong suốt học kỳ.
:::

::: hint
Hỏi hai câu cho mỗi tình huống: dữ liệu có sẵn trước hay do người học sinh ra, và tín hiệu có cho biết đầu ra đúng hay không.
:::

::: solution
**Câu (a).** Học có giám sát. Tín hiệu là nhãn $\text{sạch}$ hoặc $\text{bẩn}$ của từng ảnh, cho biết đầu ra đúng.

**Câu (b).** Học không giám sát. Không có nhãn; tiêu chí là độ giống nhau giữa các ảnh trong cùng nhóm.

**Câu (c).** Học tăng cường. Tín hiệu là dãy phần thưởng của ván; các thế cờ X gặp do chính các nước của X sinh ra.

**Câu (d).** Học tăng cường. Tín hiệu là điểm tổng kết, một số đánh giá đến sau cả chuỗi lựa chọn.
:::

**Câu hỏi tự kiểm tra.**

1. Trong Tic-tac-toe, người chơi O là một phần của tác tử hay của môi trường? Nếu O thắng ngay sau nước $A_t$ của X, kết quả đó được ghi ở đại lượng nào?
2. Ở $p$, nước 1 và nước 4 cùng nhận $R_1=0$. Một nhãn của học có giám sát cho thông tin gì mà phần thưởng này không cho?

::: solution Lời giải câu hỏi tự kiểm tra
1. Của môi trường, vì X không chọn nước của O. Nếu O thắng ngay sau $A_t$, kết quả được ghi trong phần thưởng $R_{t+1}$ của chuyển đó.
2. Nhãn cho biết nước đúng ở $p$ là ô 9, nên cho biết cả nước 1 lẫn nước 4 đều sai. Phần thưởng $R_1=0$ bằng nhau ở nước dẫn tới ván thua lẫn nước dẫn tới ván thắng, và không chỉ ra nước nào đúng.
:::

Nước 4 của ván thắng nhận phần thưởng $0$: phần thưởng một bước chưa đo được kết quả của cả phần ván sau một nước.

<!-- note-topic-id: lec-01-topic-03 -->
## 3. Phần thưởng và lợi tức

Từ thế cờ $p$, xét hai ván: ván thua X 1, O 9 và ván thắng X 4, O 1, X 6.

### 3.1 Phần thưởng trễ và lợi tức

Hậu quả của hành động $A_t$ gồm phần thưởng $R_{t+1}$ và mọi phần thưởng về sau, vì $A_t$ quyết định tình huống của các hành động sau.

![Ván thắng qua ba bàn cờ: S 0 bằng p; X 4, O 1 cho S 1 bằng q, R 1 bằng 0; X 6 thắng, R 2 bằng 1.](img/lec-01/delayed-reward.svg)

Trên hình, mỗi mũi tên là một chuyển; chỉ chuyển cuối có phần thưởng khác $0$, dù nước 4 ở chuyển đầu đã mở hàng 4–5–6.

::: example Ví dụ 01.3 (Phần thưởng và lợi tức của hai ván từ $p$)
**Dữ kiện.** Thế cờ $p$: X ở ô 3, 5; O ở ô 2, 7, 8; đến phiên X. Phần thưởng của X là $1$ ở chuyển X thắng, $0$ ở mọi chuyển khác. Bước $t$ đếm số nước X đã đi.

**Ván thua.** X đánh ô 1, O đánh ô 9 và thắng bằng đường 7–8–9. Ván có một chuyển: $R_1=0$, kết thúc ở $T=1$.

**Ván thắng.** X đánh ô 4, O đánh ô 1, cho thế cờ $q$; X đánh ô 6 và thắng bằng hàng 4–5–6. Ván có hai chuyển: $(R_1,R_2)=(0,1)$, kết thúc ở $T=2$.

**Tổng các phần thưởng từ sau bước $t$.**

- ván thua, từ bước $0$: $R_1=0$;
- ván thua, từ bước $1$: không còn phần thưởng nào, tổng rỗng bằng $0$;
- ván thắng, từ bước $0$: $R_1+R_2=0+1=1$;
- ván thắng, từ bước $1$: $R_2=1$;
- ván thắng, từ bước $2$: tổng rỗng bằng $0$.

**Diễn giải.** Tổng từ bước $0$ bằng $0$ ở ván thua và $1$ ở ván thắng, nên phân biệt được nước 1 với nước 4, còn $R_1$ thì không.
:::

Phép tính của Ví dụ 01.3 cần quy ước lượt dừng lúc nào, phần thưởng nào thuộc bước nào và tổng lấy tới đâu.

::: definition Định nghĩa 01.7 (Phần thưởng, lượt, thời điểm kết thúc)
**Phần thưởng** $R_{t+1}\in\mathbb R$ là số thực môi trường trả sau hành động $A_t$; nó đánh giá chuyển (transition) từ bước $t$ sang bước $t+1$. Phần thưởng bị chặn: $\lvert R_{t+1}\rvert\le R_{\max}$ với một hằng số $R_{\max}$.

**Lượt** (episode) là một dãy tương tác từ bước $0$ tới một bước kết thúc. Lượt kết thúc khi xảy ra một sự kiện kết thúc do luật của môi trường quy định, như ván cờ có kết quả hay robot hút được rác, hoặc khi đã thực hiện $L$ hành động, gọi là cắt lượt (truncation).

**Thời điểm kết thúc** (terminal time) $T$ là số hành động đã thực hiện khi lượt dừng. $T$ là biến ngẫu nhiên nhận giá trị nguyên dương với $T\le L$; sau bước $T$ không còn hành động hay phần thưởng nào. Khi lượt dừng do sự kiện kết thúc, $S_T$ gọi là trạng thái kết thúc (terminal state).
:::

Từ $p$, ván X 1, O 9 có $T=1$, còn ván X 4, O 1, X 6 có $T=2$. Cận $T\le L$ bảo đảm mọi tổng dưới đây chỉ có hữu hạn số hạng.

::: definition Định nghĩa 01.8 (Lợi tức)
Với một lượt kết thúc tại $T$, lợi tức (return) từ bước $t$, với $t=0,1,\dots,T$, là tổng các phần thưởng đến sau bước $t$:

$$
G_t=\sum_{k=t+1}^{T}R_k=R_{t+1}+R_{t+2}+\dots+R_T .\tag{3.1}
$$

Tại $t=T$, tổng không có số hạng nào, nên $G_T=0$.
:::

$G_t$ là biến ngẫu nhiên vì các phần thưởng và $T$ phụ thuộc diễn biến của lượt. Trên ván thắng của Ví dụ 01.3, $G_0=G_1=1$ và $G_2=0$; trên ván thua, $G_0=G_1=0$. Mọi phần thưởng có trọng số $1$, dù đến sớm hay muộn.

### 3.2 Hệ thức đệ quy của lợi tức

Trong Ví dụ 01.3, mỗi tổng bằng phần thưởng kế tiếp cộng tổng ở bước sau: ở ván thắng, $1=0+1$ và $1=1+0$. Hệ thức này đúng cho mọi lượt hữu hạn.

::: proposition Mệnh đề 01.9 (Hệ thức đệ quy của lợi tức)
**Giả thiết.** Một lượt kết thúc tại $T$ hữu hạn, với các phần thưởng $R_1,\dots,R_T$ và lợi tức $G_t$ cho bởi (3.1).

**Kết luận.** Với mọi $t=0,1,\dots,T-1$,

$$
G_t=R_{t+1}+G_{t+1},\qquad G_T=0 .\tag{3.2}
$$

Hệ thức đúng trên từng lượt cụ thể, với mọi giá trị của phần thưởng, mọi cách chọn hành động và mọi luật của môi trường.
:::

::: proof Chứng minh Mệnh đề 01.9
Với $t\le T-1$, tổng (3.1) có ít nhất số hạng $R_{t+1}$; tách số hạng này ra khỏi tổng:

$$
\begin{aligned}
G_t&=\sum_{k=t+1}^{T}R_k &&\text{định nghĩa (3.1)}\\
&=R_{t+1}+\sum_{k=t+2}^{T}R_k &&\text{tách số hạng }k=t+1\\
&=R_{t+1}+G_{t+1} &&\text{định nghĩa (3.1) tại bước }t+1.
\end{aligned}
$$

Khi $t=T-1$, tổng ở dòng thứ hai là tổng rỗng, bằng $0=G_T$, nên đẳng thức vẫn đúng. $\square$
:::

Hệ thức (3.2) tính mọi $G_t$ của một lượt đã ghi bằng cách đi ngược từ $G_T=0$. Trong Tic-tac-toe mọi phần thưởng trước chuyển cuối bằng $0$, nên mọi $G_t$ với $t<T$ bằng nhau; trong ví dụ sau, phần thưởng khác $0$ ở nhiều bước.

::: example Ví dụ 01.4 (Tính lợi tức ngược khi di chuyển có chi phí)
**Dữ kiện.** Robot dọn dãy bốn ô bắt đầu ở ô 1, chỉ ô 4 có rác, lượt bị cắt sau $L=4$ hành động. Với chi phí di chuyển $c=0{,}1$, phần thưởng được đặt lại là

$$
R_{t+1}=\begin{cases}
-c, & \text{trái hoặc phải},\\
0, & \text{hút ở ô sạch},\\
+1, & \text{hút rác ở ô 4},
\end{cases}
$$

và hút được rác thì lượt kết thúc. Robot chọn $\text{phải},\text{phải},\text{phải},\text{hút}$.

**Dãy phần thưởng.** Ba lần di chuyển rồi một lần hút được rác, nên $T=4$ và $(R_1,R_2,R_3,R_4)=(-0{,}1;\,-0{,}1;\,-0{,}1;\,1)$.

**Tính ngược theo (3.2).**

| $t$ | $R_{t+1}$ | $G_t=R_{t+1}+G_{t+1}$ |
|---:|---:|---:|
| $4$ | — | $0$ |
| $3$ | $1$ | $1+0=1$ |
| $2$ | $-0{,}1$ | $-0{,}1+1=0{,}9$ |
| $1$ | $-0{,}1$ | $-0{,}1+0{,}9=0{,}8$ |
| $0$ | $-0{,}1$ | $-0{,}1+0{,}8=0{,}7$ |

**Diễn giải.** $G_t$ giảm $0{,}1$ cho mỗi lần di chuyển còn phải làm.

**Kiểm tra lại.** Cộng trực tiếp theo (3.1): $G_0=3\cdot(-0{,}1)+1=0{,}7$.
:::

<!-- note-topic-id: lec-01-topic-10 -->
### 3.3 Giả thuyết phần thưởng

Lợi tức chỉ đo những gì phần thưởng ghi nhận: Ví dụ 01.4 đổi cách đặt phần thưởng và các $G_t$ đổi theo.

::: remark Nhận xét 01.10 (Giả thuyết phần thưởng)
Giả thuyết phần thưởng (reward hypothesis) phát biểu rằng mọi mục tiêu đều mô tả được bằng việc làm lớn nhất kỳ vọng của tổng các phần thưởng nhận được (Sutton và Barto 2018, §3.2).

Đây là một giả thiết mô hình hóa: người thiết kế chọn các con số, và mỗi lựa chọn định nghĩa một bài toán khác. Nếu robot dọn dãy bốn ô làm đổ một bình hoa ở ô 2 mà phần thưởng chỉ ghi $+1$ khi hút được rác, lượt làm đổ bình hoa có cùng lợi tức $1$ với lượt không làm đổ.
:::

Trong chương, kết quả (thắng, hòa, thua) của X được mã hóa thành phần thưởng $(1,0,0)$ ở chuyển cuối. Khi đó lợi tức của một ván bằng $1$ nếu X thắng và $0$ nếu không, nên kỳ vọng của lợi tức là xác suất thắng.

<!-- note-topic-id: lec-01-topic-06 -->
### 3.4 Bài toán Tic-tac-toe

Các định nghĩa từ đầu chương ghép lại thành một phát biểu đầy đủ của bài toán chọn nước.

::: definition Định nghĩa 01.11 (Bài toán Tic-tac-toe)
**Tác tử** là người chơi X. **Môi trường** gồm bàn cờ, luật chơi và người chơi O. Thế cờ ngay sau nước của X, đến phiên O, gọi là **thế cờ sau nước đi** (afterstate), ký hiệu $\tilde s$. Người chơi O chọn nước theo một quy tắc ngẫu nhiên cố định $\sigma(\cdot\mid\tilde s)$, một phân phối trên các ô trống của $\tilde s$; trong các ví dụ của chương, $\sigma$ chọn đều trên các ô trống.

**Bước** $t=0,1,2,\dots$ đếm số nước X đã đi. Nước của O nằm giữa bước $t$ và bước $t+1$.

**Trạng thái** $S_t$ là thế cờ khi đến phiên X, một phần tử của $\{\mathrm X,\mathrm O,\text{trống}\}^9$. Tác tử quan sát đầy đủ: $O_t=S_t$.

**Hành động.** $\mathcal A(s)$ là tập các ô trống của $s$, và $A_t\in\mathcal A(S_t)$.

**Luật một bước.** Từ $S_t$ và $A_t$:

1. đặt quân X vào ô $A_t$;
2. nếu X có ba quân thẳng hàng: $R_{t+1}=1$ và lượt kết thúc;
3. nếu không và bàn đầy: $R_{t+1}=0$ và lượt kết thúc với kết quả hòa;
4. nếu không, O chọn một ô trống của thế cờ sau nước đi theo $\sigma$; nếu O có ba quân thẳng hàng hoặc bàn đầy: $R_{t+1}=0$ và lượt kết thúc; còn lại: $R_{t+1}=0$ và $S_{t+1}$ là thế cờ mới, đến phiên X.

X đi nhiều nhất $5$ nước trong một ván, nên $L=5$.
:::

Định nghĩa 01.11 là trường hợp riêng của Định nghĩa 01.2, 01.3 và 01.7, với người chơi O nằm trong môi trường và quan sát đầy đủ.

::: exercise Bài tập 01.3 (Lợi tức trên dãy bốn ô có ghế)
Robot dọn dãy bốn ô bắt đầu ở ô 1, chỉ ô 4 có rác. Cách đặt phần thưởng có thêm $-1$ cho bước robot va vào một chiếc ghế; va ghế không cản robot sang ô kế tiếp. Trong một lượt, robot nhận dãy phần thưởng $(R_1,R_2,R_3,R_4)=(0,-1,0,1)$ và lượt kết thúc ở $T=4$.

- (a) Tính $G_4,G_3,G_2,G_1,G_0$ theo chiều ngược bằng (3.2), rồi kiểm tra $G_0$ bằng (3.1).
- (b) Trong các bước $t=0,1,2,3$, bước nào có lợi tức nhỏ hơn phần thưởng cuối $R_4$, và vì sao.
:::

::: hint
$G_t$ cộng các phần thưởng có chỉ số từ $t+1$ đến $T$; $G_T=0$.
:::

::: solution
**Câu (a).** $G_4=0$; $G_3=R_4+G_4=1$; $G_2=R_3+G_3=0+1=1$; $G_1=R_2+G_2=-1+1=0$; $G_0=R_1+G_1=0+0=0$. Theo (3.1), $G_0=0+(-1)+0+1=0$.

**Câu (b).** $G_0=G_1=0<1=R_4$, vì hai lợi tức này còn chứa phần thưởng $R_2=-1$ của bước va ghế. Từ bước $2$, phần thưởng $-1$ đã ở quá khứ nên $G_2=G_3=1$.
:::

::: exercise Bài tập 01.4 (Lợi tức tích lũy và chi phí tính toán)
Một lượt kết thúc tại $T$ hữu hạn với các phần thưởng $R_1,\dots,R_T$; lợi tức $G_t$ cho bởi (3.1).

- (a) Chứng minh $G_0=\sum_{k=1}^{t}R_k+G_t$ với mọi $t=0,1,\dots,T$, trong đó tổng rỗng bằng $0$.
- (b) Đếm số phép cộng cần để tính $G_0,\dots,G_{T-1}$ nếu tính mỗi $G_t$ trực tiếp bằng (3.1), và nếu tính ngược bằng (3.2); áp dụng với $T=4$.
:::

::: hint
Câu (a): tách tổng $\sum_{k=1}^{T}$ tại chỉ số $t$. Câu (b): một tổng $m$ số hạng cần $m-1$ phép cộng.
:::

::: solution
**Câu (a).** Theo (3.1), $G_0=\sum_{k=1}^{T}R_k$. Với $0\le t\le T$, tách tổng tại $t$:

$$
\begin{aligned}
G_0&=\sum_{k=1}^{T}R_k\\
&=\sum_{k=1}^{t}R_k+\sum_{k=t+1}^{T}R_k\\
&=\sum_{k=1}^{t}R_k+G_t.
\end{aligned}
$$

Đẳng thức cuối là (3.1) tại bước $t$. Khi $t=0$, tổng thứ nhất rỗng; khi $t=T$, tổng thứ hai rỗng và $G_T=0$. $\square$

**Câu (b).** Tính trực tiếp, $G_t$ là tổng của $T-t$ số hạng nên cần $T-t-1$ phép cộng; tổng số là $\sum_{t=0}^{T-1}(T-t-1)=\frac{T(T-1)}{2}$. Tính ngược, $G_{T-1}=R_T$ không cần phép cộng nào, và mỗi $G_t=R_{t+1}+G_{t+1}$ với $t=T-2,\dots,0$ cần một phép cộng, tổng cộng $T-1$ phép cộng. Với $T=4$: tính trực tiếp cần $\frac{4\cdot3}{2}=6$ phép cộng, tính ngược cần $3$.
:::

**Câu hỏi tự kiểm tra.**

1. X đánh nước thắng ở bước $t$ và nhận $R_{t+1}=1$. Lợi tức $G_{t+1}$ bằng bao nhiêu, và vì sao không bằng $1$?
2. Trong Ví dụ 01.4, chi phí di chuyển tăng lên $c=0{,}2$. Tính $G_2$ và $G_0$.

::: solution Lời giải câu hỏi tự kiểm tra
1. $G_{t+1}=0$. Nước thắng kết thúc ván, nên $T=t+1$ và $G_T=0$; phần thưởng $1$ là $R_{t+1}$, nằm trong $G_t$, không nằm trong $G_{t+1}$.
2. Theo (3.2) từ $G_4=0$: $G_3=1$, $G_2=-0{,}2+1=0{,}8$, $G_1=0{,}6$, $G_0=-0{,}2+0{,}6=0{,}4$. Cộng trực tiếp theo (3.1) cũng cho $G_0=3\cdot(-0{,}2)+1=0{,}4$.
:::

Lợi tức là con số của một ván cụ thể, còn X phải chọn nước trước khi ván diễn ra.

<!-- note-topic-id: lec-01-topic-04 -->
## 4. Chính sách, hàm giá trị và mô hình

Ở thế cờ $q$, X phải làm hai việc: chọn một trong hai ô trống, và đánh giá $q$ tốt đến đâu khi nước của mình còn chưa chọn. Ba đối tượng sau tách hai việc đó và nối chúng với lợi tức:

- quy tắc chọn nước;
- con số đánh giá một thế cờ theo quy tắc đó;
- phần dự báo môi trường mà phép đánh giá cần dùng.

### 4.1 Chính sách

Việc chọn nước là một quy tắc: nhận những gì X đã biết về ván và trả về một nước, có thể kèm yếu tố ngẫu nhiên.

::: example Ví dụ 01.5 (Hai việc trên thế cờ $q$)
**Dữ kiện.** Thế cờ $q$: X ở ô 3, 4, 5; O ở ô 1, 2, 7, 8; các ô 6, 9 trống; đến phiên X. Hai quy tắc chọn nước:

- $\pi_w$: nếu có nước làm X thắng ngay thì đánh nước đó, nếu có nhiều nước như vậy thì chọn đều trong số đó, nếu không có thì chọn đều trên các ô trống;
- $\pi_u$: luôn chọn đều trên các ô trống.

**Chọn nước.** Ô 6 hoàn thành hàng 4–5–6; ô 9 không thắng. Quy tắc $\pi_w$ chọn ô 6 với xác suất $1$; quy tắc $\pi_u$ chọn ô 6 và ô 9, mỗi ô với xác suất $\tfrac12$.
:::

Quy tắc chọn nước được phép dùng mọi dữ liệu tác tử có, tức lịch sử $H_t$ của Định nghĩa 01.3.

::: definition Định nghĩa 01.12 (Chính sách)
**Chính sách** (policy) của tác tử là một quy tắc $\pi$ gán cho mỗi lịch sử $h$ một phân phối xác suất $\pi(\cdot\mid h)$ trên tập hành động hợp lệ ở bước đó:

$$
\pi(a\mid h)\ge0,\qquad \sum_{a}\pi(a\mid h)=1 .
$$

Tác tử theo chính sách $\pi$ nếu ở mỗi bước $t$, khi $H_t=h$, nó chọn $A_t=a$ với xác suất $\pi(a\mid h)$. **Chính sách tất định** (deterministic policy) là trường hợp mỗi $\pi(\cdot\mid h)$ dồn toàn bộ xác suất vào một hành động; trường hợp còn lại là chính sách ngẫu nhiên (stochastic policy).
:::

Chính sách $\pi_w$ và $\pi_u$ chỉ dùng thế cờ cuối của lịch sử; ta viết $\pi(a\mid s)$ cho các chính sách như vậy. Với robot của Ví dụ 01.2, quy tắc "thấy $\text{sạch}$ thì $\text{phải}$, thấy $\text{bẩn}$ thì $\text{hút}$" là một chính sách tất định chỉ dùng quan sát cuối. Chính sách cùng luật của môi trường xác định xác suất của mọi diễn biến trong lượt.

### 4.2 Hàm giá trị

Đánh giá một thế cờ là kỳ vọng của lợi tức khi chính sách đã cố định; trên thế cờ $q$, mọi diễn biến liệt kê được.

::: example Ví dụ 01.6 (Giá trị của thế cờ $q$ dưới hai chính sách)
**Dữ kiện.** Thế cờ $q$ và hai chính sách $\pi_w$, $\pi_u$ như Ví dụ 01.5; phần thưởng theo mã hóa $(1,0,0)$.

**Liệt kê diễn biến.**

- X đánh ô 6: X thắng bằng hàng 4–5–6, lợi tức $1$.
- X đánh ô 9: O đánh ô trống cuối là ô 6, bàn đầy và không ai có ba quân thẳng hàng, nên hòa, lợi tức $0$.

**Kỳ vọng dưới $\pi_w$.** X đánh ô 6 với xác suất $1$, nên kỳ vọng của lợi tức là $1$.

**Kỳ vọng dưới $\pi_u$.** Mỗi ô có xác suất $\tfrac12$: $\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12$.
:::

::: definition Định nghĩa 01.13 (Hàm giá trị)
Giả sử luật của môi trường cố định: với mỗi lịch sử và hành động, phân phối của phần thưởng kế tiếp, quan sát kế tiếp và việc lượt có kết thúc hay không là cố định, không phụ thuộc chính sách. Cho chính sách $\pi$ và một lịch sử $h$ đến bước $t$.

**Giá trị** (value) của $h$ dưới $\pi$ là

$$
v_\pi(h)=\mathbb E_\pi\big[G_t\mid H_t=h\big],
$$

kỳ vọng của lợi tức từ bước $t$ khi diễn biến bắt đầu từ $h$, các hành động từ bước $t$ trở đi theo $\pi$ và các phản hồi theo luật của môi trường. Ký hiệu $\mathbb E_\pi[\,\cdot\mid H_t=h,A_t=a]$ được hiểu tương tự, với hành động ở bước $t$ cố định là $a$ và các hành động sau đó theo $\pi$. Nếu $h$ là lịch sử của một lượt đã kết thúc, tức $t=T$, thì $v_\pi(h)=0$.

**Hàm giá trị** (value function) của $\pi$ là ánh xạ $h\mapsto v_\pi(h)$.
:::

Điều kiện $H_t=h$ cố định những gì đã xảy ra, còn chỉ số $\pi$ cố định cách chọn hành động về sau. Vì $\lvert R_{t+1}\rvert\le R_{\max}$ và $T\le L$, ta có $\lvert G_t\rvert\le LR_{\max}$ và kỳ vọng luôn tồn tại. Theo giả thuyết phần thưởng (Nhận xét 01.10), mục tiêu của Học tăng cường là tìm chính sách làm lớn nhất $v_\pi(h_0)$, với $h_0=(O_0)$ là lịch sử đầu lượt.

Trong Ví dụ 01.6, ta ghi giá trị theo thế cờ $q$ thay vì theo lịch sử dẫn tới $q$. Mệnh đề sau nêu khi nào cách ghi đó đúng.

<!-- note-topic-id: lec-01-topic-07 -->
::: proposition Mệnh đề 01.14 (Giá trị trên thế cờ khi quan sát đầy đủ)
**Giả thiết.** Tác tử là người chơi X; môi trường gồm bàn cờ, luật Tic-tac-toe và người chơi O; phần thưởng theo luật một bước của Định nghĩa 01.11. Ba điều kiện sau thỏa:

1. quan sát của X ở mỗi bước là thế cờ hiện tại;
2. O chọn nước theo một phân phối $\sigma(\cdot\mid\tilde s)$ chỉ phụ thuộc thế cờ sau nước đi $\tilde s$;
3. chính sách của X chỉ phụ thuộc thế cờ cuối của lịch sử: $\pi(a\mid h)=\pi(a\mid s)$ khi $h$ kết thúc bằng thế cờ $s$.

**Kết luận.** Hai lịch sử cùng kết thúc bằng thế cờ $s$ có cùng giá trị; ta viết giá trị chung là $v_\pi(s)$. Nếu $s$ là thế cờ kết thúc thì $v_\pi(s)=0$.
:::

Bài toán Tic-tac-toe của Định nghĩa 01.11 thỏa điều kiện 1 và 2; cả $\pi_u$ và $\pi_w$ thỏa điều kiện 3. Ý tưởng chứng minh: dưới ba điều kiện, nước của X, nước của O và kết quả của mỗi bước chỉ dựa vào thế cờ hiện tại, nên phân phối của mọi diễn biến từ bước $t$ chỉ phụ thuộc $s$. Chứng minh đầy đủ ở mục Đọc thêm cuối chương.

::: remark Nhận xét 01.15 (Hai nhầm lẫn về giá trị)
- **Giá trị khác phần thưởng.** Phần thưởng đánh giá một chuyển; giá trị đánh giá mọi phần thưởng về sau theo kỳ vọng. Dưới $\pi_u$, mỗi ván từ $q$ cho lợi tức $1$ hoặc $0$, còn giá trị là $\tfrac12$.
- **Giá trị sau khi lượt kết thúc bằng $0$.** Khi X đánh ô 6 ở $q$, phần thưởng $1$ là $R_{t+1}$ của chuyển cuối; giá trị $v_\pi$ của thế cờ kết thúc sau nước thắng bằng $0$, không bằng $1$. Số $1$ là kỳ vọng của lợi tức khi đánh nước thắng từ $q$, gồm cả phần thưởng của chuyển đó.
:::

::: exercise Bài tập 01.5 (Giá trị của robot dưới một chính sách ngẫu nhiên)
Robot dọn dãy bốn ô theo luật của Ví dụ 01.2, nhưng lượt bị cắt sau $L=4$ hành động. Chính sách $\pi$ chọn $\text{phải}$ hoặc $\text{hút}$, mỗi hành động với xác suất $\frac12$, không phụ thuộc lịch sử. Gọi $h_0$ là lịch sử ban đầu.

- (a) Lợi tức $G_0$ nhận những giá trị nào.
- (b) Tính $v_\pi(h_0)$.
- (c) Tính $v_{\pi_1}(h_0)$ với $\pi_1$: thấy $\text{sạch}$ thì $\text{phải}$, thấy $\text{bẩn}$ thì $\text{hút}$. Giải thích vì sao hai giá trị khác nhau.
:::

::: hint
Phần thưởng khác $0$ chỉ có thể đến ở một bước. Đếm các dãy bốn hành động đưa robot tới ô 4 rồi hút.
:::

::: solution
**Câu (a).** Phần thưởng khác $0$ duy nhất là $+1$ ở bước hút được rác, sau đó lượt kết thúc; nên $G_0\in\{0,1\}$.

**Câu (b).** Với $L=4$, dãy duy nhất cho $G_0=1$ là $\text{phải},\text{phải},\text{phải},\text{hút}$; mỗi hành động được chọn độc lập với xác suất $\frac12$, nên

$$
\begin{aligned}
\Pr(G_0=1)&=\Big(\frac12\Big)^4=\frac1{16},\\
v_\pi(h_0)&=1\cdot\frac1{16}+0\cdot\frac{15}{16}=\frac1{16}.
\end{aligned}
$$

**Câu (c).** Dưới $\pi_1$, robot sang phải ba lần rồi hút ở ô 4, nên $v_{\pi_1}(h_0)=1$. Hai giá trị khác nhau vì chính sách khác nhau (Định nghĩa 01.13).
:::

### 4.3 Phân tích một bước

Trên thế cờ $p$, mỗi nước của X được đánh giá dưới chính sách tiếp tục $\pi_w$ mà không liệt kê lại cả cây: sau nước của X và nước trả lời của O, ván hoặc kết thúc hoặc tới một thế cờ có ít ô trống, nơi giá trị tính được như Ví dụ 01.6.

::: example Ví dụ 01.7 (Phân tích một bước ở $p$)
**Dữ kiện.** Thế cờ $p$: X ở ô 3, 5; O ở ô 2, 7, 8; đến phiên X. Luật một bước theo Định nghĩa 01.11, O chọn đều trên các ô trống. Sau nước đầu tiên, X theo $\pi_w$.

**Phần thưởng của chuyển đầu.** Không nước nào của X ở $p$ thắng ngay, và O thắng cũng cho X phần thưởng $0$, nên $R_{t+1}=0$ ở mọi dòng.

**Giá trị của thế cờ kế tiếp.** Mỗi dòng ứng với một nước $a$ của X và một nước trả lời của O, mỗi nước trả lời có xác suất $\tfrac13$:

| $a$ | O đánh | Diễn biến từ $S_{t+1}$ dưới $\pi_w$ | $v_{\pi_w}(S_{t+1})$ |
|---|---|---|---:|
| $1$ | $4$ | X đánh ô 9 thắng (1–5–9) | $1$ |
| $1$ | $6$ | X đánh ô 9 thắng (1–5–9) | $1$ |
| $1$ | $9$ | O thắng (7–8–9), kết thúc | $0$ |
| $4$ | $1$ | X đánh ô 6 thắng (4–5–6) | $1$ |
| $4$ | $6$ | X không có nước thắng; X đánh ô 1 thì O thắng, ô 9 thì hòa | $0$ |
| $4$ | $9$ | O thắng (7–8–9), kết thúc | $0$ |
| $6$ | $1$ | X đánh ô 4 hoặc ô 9, đều thắng | $1$ |
| $6$ | $4$ | X đánh ô 9 thắng (3–6–9) | $1$ |
| $6$ | $9$ | O thắng (7–8–9), kết thúc | $0$ |
| $9$ | $1$ | X đánh ô 6 thắng (3–6–9) | $1$ |
| $9$ | $4$ | X đánh ô 1 hoặc ô 6, đều thắng | $1$ |
| $9$ | $6$ | X đánh ô 1 thắng (1–5–9) | $1$ |

**Tổng hợp.** Với mỗi nước, lấy trung bình của $R_{t+1}+v_{\pi_w}(S_{t+1})$ trên ba dòng:

$$
\begin{aligned}
a=1:&\quad 0+\tfrac13(1+1+0)=\tfrac23,\\
a=4:&\quad 0+\tfrac13(1+0+0)=\tfrac13,\\
a=6:&\quad 0+\tfrac13(1+1+0)=\tfrac23,\\
a=9:&\quad 0+\tfrac13(1+1+1)=1 .
\end{aligned}
$$

**Giá trị của $p$.** Ở $p$ không có nước thắng ngay, nên $\pi_w$ chọn đều bốn nước: $v_{\pi_w}(p)=\tfrac14\big(\tfrac23+\tfrac13+\tfrac23+1\big)=\tfrac23$.

**Kiểm tra lại.** Bốn con số $\tfrac23,\tfrac13,\tfrac23,1$ trùng các xác suất thắng đếm trên cây trò chơi ở mục 1.2.
:::

Ví dụ 01.7 tách kỳ vọng của lợi tức sau một nước thành phần thưởng kế tiếp cộng giá trị của thế cờ kế tiếp; mệnh đề sau phát biểu cách tách đó tổng quát.

::: proposition Mệnh đề 01.16 (Phân tích một bước)
**Giả thiết.** Bài toán Tic-tac-toe theo Định nghĩa 01.11 với $\sigma$ cố định; chính sách $\pi$ của X chỉ phụ thuộc thế cờ cuối của lịch sử (điều kiện 3 của Mệnh đề 01.14). Cho thế cờ $s$ chưa kết thúc, đến phiên X ở bước $t$, và một nước $a\in\mathcal A(s)$. Quy ước $v_\pi(S_{t+1})=0$ khi lượt kết thúc ở bước $t+1$.

**Kết luận.** (a) Kỳ vọng của lợi tức khi X đánh $a$ rồi theo $\pi$ bằng kỳ vọng của phần thưởng kế tiếp cộng giá trị kế tiếp:

$$
\mathbb E_\pi\big[G_t\mid S_t=s,A_t=a\big]=\mathbb E\big[R_{t+1}+v_\pi(S_{t+1})\mid S_t=s,A_t=a\big].\tag{4.1}
$$

(b) Giá trị của $s$ là trung bình của các đại lượng ở (4.1) theo $\pi$:

$$
v_\pi(s)=\sum_{a\in\mathcal A(s)}\pi(a\mid s)\,\mathbb E\big[R_{t+1}+v_\pi(S_{t+1})\mid S_t=s,A_t=a\big].\tag{4.2}
$$
:::

Lập luận cho Mệnh đề 01.16 gồm hai bước. Tách $G_t=R_{t+1}+G_{t+1}$ (Mệnh đề 01.9), lấy kỳ vọng và dùng công thức kỳ vọng toàn phần với $Z=S_{t+1}$; theo Mệnh đề 01.14, khi biết $S_{t+1}=s'$, kỳ vọng của $G_{t+1}$ là $v_\pi(s')$, nên được (4.1). Lấy trung bình (4.1) theo $\pi(a\mid s)$ được (4.2). Chứng minh đầy đủ nằm trong mục Đọc thêm.

Ví dụ 01.7 là phần (a) với $\pi=\pi_w$, còn phép tính $v_{\pi_w}(p)=\tfrac23$ là phần (b).

::: definition Định nghĩa 01.17 (Nước tham lam theo một hàm giá trị)
Cho một hàm $v$ gán một số cho mỗi thế cờ đến phiên X, với $v=0$ trên thế cờ kết thúc. Tại thế cờ $s$ chưa kết thúc, một **nước tham lam** (greedy move) theo $v$ là một nước

$$
a^*\in\arg\max_{a\in\mathcal A(s)}\mathbb E\big[R_{t+1}+v(S_{t+1})\mid S_t=s,A_t=a\big].
$$

Khi tập $\arg\max$ có nhiều phần tử, một **quy tắc phá hòa** (tie-breaking rule) cố định, trong chương là chọn ô có số nhỏ nhất, xác định nước được chọn.
:::

Hàm $v$ có thể là $v_\pi$ hoặc một ước lượng của nó. Theo $v_{\pi_w}$ ở $p$, bốn đại lượng là $\tfrac23,\tfrac13,\tfrac23,1$, nên nước tham lam là $a^*=9$.

::: exercise Bài tập 01.6 (Nước tham lam theo chính sách chọn đều)
Thế cờ $p$ và luật như Ví dụ 01.7, nhưng sau nước đầu tiên X theo $\pi_u$. Bảng sau cho giá trị $v_{\pi_u}$ của thế cờ sau nước trả lời của O, trừ một ô cần tính:

| Nước $a$ | O đánh ô | $v_{\pi_u}$ của thế cờ kế tiếp |
|---|---|---:|
| $1$ | $4$; $6$; $9$ | $\tfrac12$; $\tfrac12$; $0$ |
| $4$ | $1$; $6$; $9$ | $\tfrac12$; $0$; $0$ |
| $6$ | $1$; $4$; $9$ | $1$; chưa biết; $0$ |
| $9$ | $1$; $4$; $6$ | $\tfrac12$; $1$; $\tfrac12$ |

- (a) Tính $v_{\pi_u}$ của thế cờ sau nước 6 của X và nước 4 của O.
- (b) Tính $\mathbb E[R_{t+1}+v_{\pi_u}(S_{t+1})\mid S_t=p,A_t=a]$ cho bốn nước và nước tham lam theo $v_{\pi_u}$.
- (c) So thứ tự của nước 1 và nước 6 với Ví dụ 01.7, và giải thích vì sao thứ tự khác.
:::

::: hint
Thế cờ ở câu (a) còn hai ô trống, 1 và 9. Kiểm tra từng ô: X thắng ngay, hay O đánh ô còn lại và thắng.
:::

::: solution
**Câu (a).** Thế cờ: X ở ô 3, 5, 6; O ở ô 2, 4, 7, 8; ô 1 và 9 trống. X đánh ô 9 thì thắng bằng cột 3–6–9. X đánh ô 1 thì chưa thắng, vì 1–5–9 còn thiếu ô 9; O đánh ô 9 và thắng bằng 7–8–9. Dưới $\pi_u$, mỗi ô có xác suất $\tfrac12$, nên giá trị là $\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12$.

**Câu (b).** Mọi dòng có $R_{t+1}=0$. Theo (4.1):

$$
\begin{aligned}
a=1:&\quad 0+\tfrac13\big(\tfrac12+\tfrac12+0\big)=\tfrac13,\\
a=4:&\quad 0+\tfrac13\big(\tfrac12+0+0\big)=\tfrac16,\\
a=6:&\quad 0+\tfrac13\big(1+\tfrac12+0\big)=\tfrac12,\\
a=9:&\quad 0+\tfrac13\big(\tfrac12+1+\tfrac12\big)=\tfrac23 .
\end{aligned}
$$

Nước tham lam theo $v_{\pi_u}$ là ô 9.

**Câu (c).** Theo $v_{\pi_u}$, nước 6 ($\tfrac12$) hơn nước 1 ($\tfrac13$); theo $v_{\pi_w}$, hai nước bằng nhau ($\tfrac23$). Sau nước 1, O đánh ô 4 hoặc 6 thì X có một nước thắng trong hai ô trống, và $\pi_u$ chỉ đánh nước đó với xác suất $\tfrac12$. Sau nước 6, O đánh ô 1 thì cả hai ô còn lại đều thắng, nên $\pi_u$ cũng thắng chắc.
:::

::: example Ví dụ 01.8 (Đổi mã hóa kết quả ván)
**Dữ kiện.** Thế cờ $p$; O chọn đều trên các ô trống; sau nước đầu tiên, X theo $\pi_u$, như Bài tập 01.6. Hai cách mã hóa kết quả ván thành phần thưởng của X ở chuyển cuối, theo thứ tự (thắng, hòa, thua): $(1,0,0)$ và $(1,0,r_{\text{thua}})$ với $r_{\text{thua}}=-1$.

**Xác suất (thắng, hòa, thua).** Đếm trên cây trò chơi từ $p$. Chẳng hạn với nước 4: O đánh ô 1 (xác suất $\tfrac13$) cho thế cờ $q$, nơi X thắng hoặc hòa, mỗi khả năng $\tfrac12$; O đánh ô 6 thì X đánh ô 1 thua, ô 9 hòa; O đánh ô 9 thì X thua. Do đó nước 4 cho $(\tfrac16,\tfrac13,\tfrac12)$.

**Kỳ vọng của lợi tức.** Với mã hóa $(1,0,r_{\text{thua}})$, kỳ vọng sau một nước là $\Pr(\text{thắng})+r_{\text{thua}}\Pr(\text{thua})$:

| Nước | (thắng, hòa, thua) | $(1,0,0)$ | $(1,0,-1)$ |
|---|---|---:|---:|
| $1$ | $(\tfrac13,0,\tfrac23)$ | $\tfrac13$ | $-\tfrac13$ |
| $4$ | $(\tfrac16,\tfrac13,\tfrac12)$ | $\tfrac16$ | $-\tfrac13$ |
| $6$ | $(\tfrac12,0,\tfrac12)$ | $\tfrac12$ | $0$ |
| $9$ | $(\tfrac23,\tfrac13,0)$ | $\tfrac23$ | $\tfrac23$ |

Cột $(1,0,0)$ trùng kết quả câu (b) của Bài tập 01.6.

**Diễn giải.** Mã hóa $(1,0,0)$ xếp nước 1 trên nước 4 ($\tfrac13>\tfrac16$), còn mã hóa $(1,0,-1)$ cho hai nước bằng nhau, vì nước 4 hòa với xác suất $\tfrac13$ và thua ít hơn; nước tham lam vẫn là ô 9. Theo giả thuyết phần thưởng (Nhận xét 01.10), mỗi mã hóa định nghĩa một bài toán: $(1,0,0)$ coi hòa xấu như thua.
:::

### 4.4 Mô hình của môi trường

Mọi phép tính của Ví dụ 01.7 dùng hai điều: luật chơi và cách chơi của O. Nếu giả thiết về O sai, các con số sai theo, và nước tham lam có thể đổi.

::: example Ví dụ 01.9 (Mô hình sai của đối thủ)
**Dữ kiện.** Thế cờ $p$ như Ví dụ 01.7; O thật chọn đều trên các ô trống. X tính giá trị bằng một giả thiết sai $\hat\sigma$: "O luôn đánh ô trống có số nhỏ nhất". Sau nước đầu tiên, X theo $\pi_w$; phá hòa bằng ô số nhỏ nhất.

**Tính theo $\hat\sigma$.** Mỗi nước của X có đúng một nước trả lời theo $\hat\sigma$:

- X đánh ô 1, O đánh ô 4; X đánh ô 9 thắng; giá trị $1$;
- X đánh ô 4, O đánh ô 1; X đánh ô 6 thắng; giá trị $1$;
- X đánh ô 6, O đánh ô 1; X đánh ô 4 hoặc ô 9, đều thắng; giá trị $1$;
- X đánh ô 9, O đánh ô 1; X đánh ô 6 thắng; giá trị $1$.

**Nước được chọn.** Bốn giá trị bằng nhau, nên quy tắc phá hòa chọn ô 1.

**So với O thật.** Theo Ví dụ 01.7, với O chọn đều, xác suất thắng sau nước 1 là $\tfrac23$, còn sau nước 9 là $1$.

**Diễn giải.** Theo $\hat\sigma$, O không đánh ô 9 khi còn ô nhỏ hơn, nên đe dọa 7–8–9 biến mất khỏi phép tính.
:::

::: definition Định nghĩa 01.18 (Mô hình, lập kế hoạch, có mô hình và phi mô hình)
**Mô hình** (model) của môi trường là một mô tả, do người thiết kế cung cấp hoặc do tác tử học từ dữ liệu, cho phép dự báo phản hồi của môi trường: với một trạng thái và một hành động, mô hình cho một dự báo hoặc một phân phối xác suất của trạng thái kế tiếp và phần thưởng kế tiếp.

**Lập kế hoạch** (planning) là việc dùng mô hình để chọn hành động bằng cách xét các diễn biến tương lai trước khi chúng thật sự xảy ra.

**Phương pháp có mô hình** (model-based) dùng một mô hình để lập kế hoạch. **Phương pháp phi mô hình** (model-free) học chính sách hoặc hàm giá trị trực tiếp từ dữ liệu tương tác, không dùng mô hình.
:::

Luật chơi cùng $\sigma$ chọn đều là một mô hình đúng (Ví dụ 01.7); luật chơi cùng $\hat\sigma$ là một mô hình sai (Ví dụ 01.9). Phép tính bốn đại lượng trước khi đánh là lập kế hoạch.

![Ba khối: chính sách, chọn hành động; hàm giá trị, đánh giá tương lai; mô hình, tùy chọn.](img/lec-01/rl-components.svg)

Nhãn "tùy chọn" trên hình nghĩa là một tác tử Học tăng cường có thể không có mô hình.

::: remark Nhận xét 01.19 (Vai trò của mô hình)
- **Dự báo có thể sai.** Nước tốt nhất theo mô hình chỉ tốt trên môi trường khi dự báo khớp môi trường, như Ví dụ 01.9 với $\hat\sigma$.
- **Phân tích một bước cần mô hình.** Mệnh đề 01.16 cần phân phối của $(R_{t+1},S_{t+1})$, tức cần luật chơi và $\sigma$. Người chơi X có luật chơi nhưng không có $\sigma$ thì không tính được (4.1).
:::

::: exercise Bài tập 01.7 (Một thế cờ có ô 2, 6, 8 trống)
Thế cờ $u$: X ở ô 3, 4 và 9; O ở ô 1, 5 và 7; các ô 2, 6, 8 trống. Phần thưởng của X theo Định nghĩa 01.11.

- (a) Xác định ai đi trước, đến phiên ai, và tập hành động hợp lệ $\mathcal A(u)$.
- (b) Một chương trình cho X chọn ô 5. Chương trình đó sai ở đâu.
- (c) X đánh ô 6. Xác định $R_{t+1}$, lượt có kết thúc không, và giá trị $v_\pi$ của thế cờ ngay sau nước đó, với mọi chính sách $\pi$ của X.
:::

::: hint
Kiểm tra cột 3–6–9 sau khi X đánh ô 6.
:::

::: solution
**Câu (a).** X và O cùng có ba quân, nên X đi trước và bây giờ đến phiên X. Chưa ai thắng: mỗi đường đã đầy (1–5–9, 3–5–7, 1–4–7) có cả X lẫn O. Tập hành động hợp lệ là $\mathcal A(u)=\{2,6,8\}$.

**Câu (b).** Ô 5 đã có quân O, nên $5\notin\mathcal A(u)$; nước này không hợp lệ.

**Câu (c).** Sau khi X đánh ô 6, X có ô 3, 6, 9 trên cột 3–6–9, nên X thắng: $R_{t+1}=1$ và lượt kết thúc. Thế cờ đó là thế cờ kết thúc, nên $v_\pi$ của nó bằng $0$ với mọi $\pi$ (Mệnh đề 01.14).
:::


**Câu hỏi tự kiểm tra.**

1. Trong lập luận cho Mệnh đề 01.16, vì sao $\mathbb E_\pi[G_{t+1}\mid S_t=s,A_t=a,S_{t+1}=s']$ bằng $v_\pi(s')$? Kết quả nào của chương được dùng ở bước đó?
2. Ví dụ 01.9 chọn ô 1. Muốn phép tính chọn đúng ô 9, X cần biết thêm điều gì về O?

::: solution Lời giải câu hỏi tự kiểm tra
1. Mệnh đề 01.14: từ bước $t+1$, X theo $\pi$ và phân phối của mọi diễn biến chỉ phụ thuộc thế cờ $s'$, nên biết thêm $s$ và $a$ không đổi kỳ vọng của $G_{t+1}$, và kỳ vọng đó là $v_\pi(s')$. Nếu $s'$ là thế cờ kết thúc thì $G_{t+1}=0=v_\pi(s')$.
2. Cần biết xác suất O đánh ô 9 sau mỗi nước của X. Với $\sigma$ đều, xác suất đó là $\tfrac13$ sau nước 1, 4, 6, và ba nước đó mất giá trị.
:::

Phân tích một bước chọn được nước 9 ở $p$ khi biết $\sigma$; không có mô hình của O, các giá trị phải ước lượng từ các ván đã chơi.

<!-- note-topic-id: lec-01-topic-12 -->
## 5. Học giá trị thế cờ bằng sai phân thời gian

Người chơi X cần một bảng số, mỗi số ước lượng xác suất thắng sau một nước, được sửa sau mỗi ván chỉ từ những gì đã xảy ra trong ván.

### 5.1 Bài toán và ý tưởng

Đại lượng $\mathbb E[R_{t+1}+v(S_{t+1})\mid S_t=s,A_t=a]$ của Định nghĩa 01.17 chỉ phụ thuộc thế cờ sau nước đi $\tilde s_a$, vì nước của O và kết quả của chuyển chỉ dựa vào thế cờ đó. Người chơi X giữ một bảng $V$: $V(\tilde s_a)\in[0,1]$ ước lượng đại lượng này khi các nước sau của X theo bảng, tức ước lượng xác suất X thắng từ $\tilde s_a$ với mã hóa $(1,0,0)$. X chọn nước bằng cách so các $V(\tilde s_a)$. Đại lượng được ước lượng đã gồm phần thưởng của chuyển dẫn tới $\tilde s_a$, nên bảng được khởi tạo theo quy tắc:

- $V(\tilde s)=1+0=1$ nếu X có ba quân thẳng hàng trong $\tilde s$: phần thưởng $1$ cộng giá trị $0$ của thế cờ kết thúc;
- $V(\tilde s)=0+0=0$ nếu bàn đầy mà X không có ba quân thẳng hàng;
- $V(\tilde s)=0{,}5$ ở mọi thế cờ khác.

Vì vậy thế cờ X vừa thắng có $V=1$, còn $v_\pi$ của chính thế cờ kết thúc đó bằng $0$ (Nhận xét 01.15).

![Bốn thế cờ sau nước đi từ p, s ngã 1, 4, 6, 9; dưới mỗi bàn ghi V bằng 0,5.](img/lec-01/bon-the-co-sau-nuoc-di.svg)

Hình trên là bốn thế cờ sau nước đi từ $p$ khi bảng vừa khởi tạo: bốn ô $V$ đều ghi $0{,}5$, nên bảng chưa phân biệt được bốn nước.

Sau mỗi nước của X, thế cờ sau nước đi trước đó, $\tilde s$, và thế cờ sau nước đi mới, $\tilde s'$, là hai thế cờ liên tiếp của cùng một ván, và $V(\tilde s')$ là ước lượng mới hơn của kết quả mà $V(\tilde s)$ cần dự báo. Giá trị của thế cờ trước được dời một phần $\alpha$ về phía giá trị của thế cờ sau:

$$
V(\tilde s)\leftarrow V(\tilde s)+\alpha\big[V(\tilde s')-V(\tilde s)\big],\tag{5.1}
$$

trong đó $\alpha\in(0,1]$ là **bước học** (step size). Viết lại, giá trị mới $(1-\alpha)V(\tilde s)+\alpha V(\tilde s')$ là trung bình có trọng số của giá trị cũ và mục tiêu $V(\tilde s')$.

Phép cập nhật dựa trên hiệu hai ước lượng ở hai thời điểm liên tiếp nên gọi là **sai phân thời gian** (TD), và hiệu $\delta=V(\tilde s')-V(\tilde s)$ là **sai số TD** (TD error). So với (4.1), phép cập nhật thay kỳ vọng theo mô hình bằng giá trị của thế cờ thật sự xảy ra tiếp theo trong ván. Khi O kết thúc ván ngay sau nước của X, chuyển đó cho phần thưởng $0$ và thế cờ kết thúc có giá trị $0$, nên mục tiêu là $R_{t+1}+v(S_{t+1})=0+0=0$. Thế cờ kết thúc không được cập nhật.

::: example Ví dụ 01.10 (Cập nhật sau ván thua)
**Dữ kiện.** Bảng $V$ vừa khởi tạo: $V(\tilde s_1)=V(\tilde s_4)=V(\tilde s_6)=V(\tilde s_9)=0{,}5$; $\alpha=0{,}5$. Ván bắt đầu ở $p$; X chọn thế cờ sau nước đi có $V$ lớn nhất, phá hòa bằng ô số nhỏ nhất.

**Chọn nước ở $p$.** Bốn giá trị bằng nhau, nên X đánh ô 1, được $\tilde s_1$. Ván bắt đầu ở $p$, nên chưa có thế cờ trước để cập nhật.

**Nước của O.** O đánh ô 9 và thắng bằng đường 7–8–9; ván kết thúc sau nước của O.

**Cập nhật $V(\tilde s_1)$.**

- mục tiêu: $0+0=0$, vì O kết thúc ván;
- sai số: $\delta=0-0{,}5=-0{,}5$;
- giá trị mới: $V(\tilde s_1)=0{,}5+0{,}5\cdot(-0{,}5)=0{,}25$.

**Diễn giải.** Ba nước còn lại giữ $0{,}5$, nên ở ván sau X không đánh ô 1.
:::

![Bốn thế cờ sau nước đi từ p sau ván thứ nhất: V của s ngã 1 bằng 0,25, được tô; ba bàn còn lại 0,5.](img/lec-01/bon-the-co-sau-nuoc-di-van-1.svg)

Hình trên là bảng sau ván thứ nhất: chỉ ô của $\tilde s_1$ đổi.

### 5.2 Thuật toán

::: algorithm Thuật toán 01.20 (Học giá trị thế cờ bằng sai phân thời gian)
**Bài toán.** Ước lượng xác suất thắng của X từ mỗi thế cờ sau nước đi, khi O chơi theo một chính sách cố định chưa biết.

**Đầu vào.** Thế cờ đầu $s_0$, đến phiên X; bước học $\alpha\in(0,1]$; số ván $N$.

**Đầu ra.** Bảng $V$ trên các thế cờ sau nước đi đã gặp.

**Giả thiết.** Luật Tic-tac-toe; O chọn nước theo một chính sách cố định $\sigma$.

**Khởi tạo.** $V$ rỗng; một thế cờ sau nước đi gặp lần đầu nhận giá trị GIÁ-TRỊ-BAN-ĐẦU.

**Thân chính.** Lặp $N$ lần: CHƠI-MỘT-VÁN$(s_0)$.

**CHƠI-MỘT-VÁN$(s,\tilde s_{\text{trước}})$.** Tham số $\tilde s_{\text{trước}}$ là thế cờ sau nước đi ngay trước $s$, nếu có.

1. Nếu không cho $\tilde s_{\text{trước}}$, đặt $\tilde s_{\text{trước}}\leftarrow$ không có.
2. Lặp:
   1. $\tilde s\leftarrow$ CHỌN-NƯỚC-THAM-LAM$(s)$.
   2. Nếu có $\tilde s_{\text{trước}}$: CẬP-NHẬT-GIÁ-TRỊ$\big(\tilde s_{\text{trước}},V(\tilde s)\big)$.
   3. Nếu $\tilde s$ là thế cờ kết thúc (X thắng hoặc bàn đầy): dừng ván.
   4. O đánh một ô trống của $\tilde s$, được thế cờ $s$.
   5. Nếu $s$ là thế cờ kết thúc (O thắng hoặc bàn đầy): CẬP-NHẬT-GIÁ-TRỊ$(\tilde s,0)$ và dừng ván.
   6. $\tilde s_{\text{trước}}\leftarrow\tilde s$.

**CHỌN-NƯỚC-THAM-LAM$(s)$.** Với mỗi ô trống $a$ của $s$ theo thứ tự tăng dần, lập thế cờ sau nước đi $\tilde s_a$; nếu $\tilde s_a$ chưa có trong $V$, gán $V(\tilde s_a)\leftarrow$ GIÁ-TRỊ-BAN-ĐẦU$(\tilde s_a)$. Trả về $\tilde s_a$ có $V$ lớn nhất; khi bằng nhau, trả về thế cờ của ô số nhỏ nhất.

**CẬP-NHẬT-GIÁ-TRỊ$(\tilde s,m)$.** Mục tiêu $m$; sai số $\delta\leftarrow m-V(\tilde s)$; giá trị mới $V(\tilde s)\leftarrow V(\tilde s)+\alpha\,\delta$.

**GIÁ-TRỊ-BAN-ĐẦU$(\tilde s)$.** Trả về $1$ nếu X có ba quân thẳng hàng; $0$ nếu bàn đầy mà X không có ba quân thẳng hàng; $0{,}5$ trong mọi trường hợp khác.

**Điều kiện dừng.** Sau $N$ ván.

**Chi phí mỗi bước.** Mỗi nước của X xét tối đa $9$ thế cờ sau nước đi; mỗi lần CẬP-NHẬT-GIÁ-TRỊ tốn một phép trừ, một phép nhân và một phép cộng.
:::

Dòng 2.2 là phép cập nhật (5.1), với thế cờ vừa chọn đóng vai $\tilde s'$; dòng 2.5 là trường hợp O kết thúc ván, với mục tiêu $0$. Thuật toán dùng luật chơi để lập các $\tilde s_a$ nhưng không dùng mô hình nào của O: nó phi mô hình đối với đối thủ.

### 5.3 Chạy tay một ván

Ván thứ hai đi qua mọi dòng của CHƠI-MỘT-VÁN.

::: example Ví dụ 01.11 (Chạy tay ván thứ hai)
**Dữ kiện.** Sau ván thứ nhất: $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=V(\tilde s_6)=V(\tilde s_9)=0{,}5$, không có thế cờ nào khác; $\alpha=0{,}5$. Ván bắt đầu ở $p$; O trả lời nước đầu tiên của X bằng ô 1.

**Lượt chạy.** Mỗi hàng là một dòng của Thuật toán 01.20.

| Dòng | Hàm con hoặc thao tác | Kết quả |
|---|---|---|
| 1 | không cho $\tilde s_{\text{trước}}$: $\tilde s_{\text{trước}}\leftarrow$ không có | — |
| 2.1 | CHỌN-NƯỚC-THAM-LAM$(p)$: $V(\tilde s_1)=0{,}25$; $V(\tilde s_4)=V(\tilde s_6)=V(\tilde s_9)=0{,}5$ | $\tilde s=\tilde s_4$ (phá hòa: ô 4) |
| 2.2 | chưa có $\tilde s_{\text{trước}}$ | không cập nhật |
| 2.3 | $\tilde s_4$ chưa kết thúc | ván tiếp tục |
| 2.4 | O đánh ô 1 | $s=q$ |
| 2.5 | $q$ chưa kết thúc | ván tiếp tục |
| 2.6 | $\tilde s_{\text{trước}}\leftarrow\tilde s_4$ | — |
| 2.1 | CHỌN-NƯỚC-THAM-LAM$(q)$: sau ô 6, X thắng, GIÁ-TRỊ-BAN-ĐẦU $=1$; sau ô 9, GIÁ-TRỊ-BAN-ĐẦU $=0{,}5$ | $\tilde s$ = thế cờ sau ô 6 |
| 2.2 | CẬP-NHẬT-GIÁ-TRỊ$(\tilde s_4,1)$: $m=1$; $\delta=1-0{,}5=0{,}5$; $0{,}5+0{,}5\cdot0{,}5$ | $V(\tilde s_4)=0{,}75$ |
| 2.3 | thế cờ sau ô 6 là X thắng | dừng ván |

**Bảng sau ván thứ hai.** $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$, $V(\tilde s_6)=V(\tilde s_9)=0{,}5$; ở $q$, thế cờ X thắng giữ $1$ và thế cờ sau ô 9 giữ $0{,}5$.

**Diễn giải.** Ván thắng truyền kết quả về nước đầu tiên qua giá trị $1$ của thế cờ thắng.
:::

![Bốn thế cờ sau nước đi từ p sau ván thứ hai: 0,25; 0,75, được tô; 0,5; 0,5.](img/lec-01/bon-the-co-sau-nuoc-di-van-2.svg)

Hình trên là bảng sau ván thứ hai; ô của $\tilde s_4$ ghi $0{,}75$, kết quả của dòng 2.2.

### 5.4 Cài đặt và đánh giá

Các hàm dưới đây cài Thuật toán 01.20, mỗi hàm mang tên hàm con tương ứng; thế cờ là chuỗi chín ký tự `X`, `O`, `.` của các ô 1 đến 9; bảng $V$ là từ điển có khóa là chuỗi đó.

```python fold
CAC_DUONG = [(1, 2, 3), (4, 5, 6), (7, 8, 9), (1, 4, 7),
             (2, 5, 8), (3, 6, 9), (1, 5, 9), (3, 5, 7)]


def thang(s, quan):
    return any(all(s[o - 1] == quan for o in d) for d in CAC_DUONG)


def ket_thuc(s):
    return thang(s, "X") or thang(s, "O") or "." not in s


def o_trong(s):
    return [o for o in range(1, 10) if s[o - 1] == "."]


def dat_quan(s, o, quan):
    return s[:o - 1] + quan + s[o:]


def gia_tri_ban_dau(s_tilde):
    """GIÁ-TRỊ-BAN-ĐẦU: 1 nếu X đã thắng, 0 nếu bàn đầy mà X không thắng, 0,5 nếu không."""
    if thang(s_tilde, "X"):
        return 1.0
    if "." not in s_tilde:
        return 0.0
    return 0.5


def gia_tri(V, s_tilde):
    """Đọc V(s_tilde); thế cờ gặp lần đầu được ghi giá trị khởi tạo."""
    if s_tilde not in V:
        V[s_tilde] = gia_tri_ban_dau(s_tilde)
    return V[s_tilde]


def chon_nuoc_tham_lam(s, V):
    """CHỌN-NƯỚC-THAM-LAM: thế cờ sau nước có V lớn nhất; xét ô tăng dần,
    chỉ thay khi lớn hơn hẳn, nên khi bằng nhau ô số nhỏ nhất được chọn."""
    s_tilde_tot, v_tot = None, -1.0
    for a in o_trong(s):
        s_tilde = dat_quan(s, a, "X")      # thế cờ sau nước a
        v = gia_tri(V, s_tilde)
        if v > v_tot:
            s_tilde_tot, v_tot = s_tilde, v
    return s_tilde_tot


def cap_nhat_gia_tri(V, s_tilde, m, alpha):
    """CẬP-NHẬT-GIÁ-TRỊ: delta = m - V(s_tilde); V(s_tilde) += alpha * delta."""
    delta = m - gia_tri(V, s_tilde)
    V[s_tilde] = V[s_tilde] + alpha * delta
    return delta


def choi_mot_van(s, V, alpha, nuoc_cua_O, s_tilde_truoc=None):
    """CHƠI-MỘT-VÁN từ thế cờ s (đến phiên X); nuoc_cua_O(s_tilde) trả về ô O đánh."""
    while True:
        s_tilde = chon_nuoc_tham_lam(s, V)                      # dòng 2.1
        if s_tilde_truoc is not None:                           # dòng 2.2
            cap_nhat_gia_tri(V, s_tilde_truoc, gia_tri(V, s_tilde), alpha)
        if ket_thuc(s_tilde):                                   # dòng 2.3
            return "X" if thang(s_tilde, "X") else "hòa"
        s = dat_quan(s_tilde, nuoc_cua_O(s_tilde), "O")          # dòng 2.4
        if ket_thuc(s):                                         # dòng 2.5
            cap_nhat_gia_tri(V, s_tilde, 0.0, alpha)
            return "O" if thang(s, "O") else "hòa"
        s_tilde_truoc = s_tilde                                 # dòng 2.6
```

Đoạn kiểm sau chạy lại hai ván của Ví dụ 01.10 và 01.11, với O đánh theo một dãy ô cho trước:

```python
def theo_day(cac_o):
    day = iter(cac_o)
    return lambda s_tilde: next(day)

p = ".OX.X.OO."                                   # X ở 3, 5; O ở 2, 7, 8
s_tilde = {a: dat_quan(p, a, "X") for a in (1, 4, 6, 9)}
V = {}
assert choi_mot_van(p, V, 0.5, theo_day([9])) == "O"    # X 1, O 9
assert V[s_tilde[1]] == 0.25
assert choi_mot_van(p, V, 0.5, theo_day([1])) == "X"    # X 4, O 1, X 6
assert V[s_tilde[4]] == 0.75
```

Chi phí và hội tụ của Thuật toán 01.20 như sau.

- **Chi phí.** Mỗi cập nhật tốn $O(1)$ phép tính, mỗi nước của X xét $\lvert\mathcal A(s)\rvert\le9$ thế cờ. Bảng có tối đa $3^9=19\,683$ ô; khi O đi trước, như ở $p$, số thế cờ sau nước của X đạt được từ bàn trống là $2\,738$.
- **Hội tụ.** Với nước luôn tham lam, bảng chỉ được sửa ở các thế cờ X chọn, nên không có bảo đảm các giá trị tiến tới xác suất thắng thật.

Phép cập nhật (5.1) đứng yên theo trung bình khi mục tiêu trung bình bằng chính $V(\tilde s)$: các lần dời lên và xuống triệt tiêu nhau. Mục tiêu $V(\tilde s')$ là một ước lượng; nếu $\tilde s'$ chưa được sửa, nó vẫn mang $0{,}5$ khởi tạo, nên mục tiêu có thể lệch khỏi xác suất thắng thật: đó là độ chệch (bias). Một ván có thể kéo giá trị xa giá trị thật: đó là phương sai (variance); sau ván thua của Ví dụ 01.10, $V(\tilde s_1)=0{,}25$, trong khi xác suất thắng sau nước 1 là $\tfrac23$.

::: exercise Bài tập 01.8 (Ván thứ ba và lan ngược giá trị)
Thuật toán 01.20 với $\alpha=0{,}5$, phá hòa bằng ô số nhỏ nhất. Bảng sau hai ván từ $p$: $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$, $V(\tilde s_6)=V(\tilde s_9)=0{,}5$; ở $q$ (sau X 4, O 1), thế cờ sau X 6 có giá trị $1$, sau X 9 có giá trị $0{,}5$.

- (a) Ván thứ ba bắt đầu ở $p$. Nêu nước đầu tiên của X. Với mỗi nước trả lời của O (ô 1, 6, 9), viết các nước tham lam tiếp theo của X, các cặp được cập nhật và giá trị mới.
- (b) Bây giờ mọi ván bắt đầu ở thế cờ sau nước đi $\tilde s_{\text{đầu}}$: X ở ô 3, 5; O ở ô 2, 7; đến phiên O; O luôn đánh ô 8 để được $p$, rồi thuật toán chạy CHƠI-MỘT-VÁN$(p,\tilde s_{\text{đầu}})$. Bảng bắt đầu rỗng. Ở nước sau của O, ván thứ nhất O đánh ô 9, các ván sau O đánh ô 1. Tính $V(\tilde s_{\text{đầu}})$ sau ván thứ nhất, thứ hai và thứ ba, và giải thích vì sao $V(\tilde s_{\text{đầu}})$ chưa đổi sau hai ván đầu.
:::

::: hint
Ở câu (b), cặp $(\tilde s_{\text{đầu}},\tilde s_a)$ được cập nhật ngay khi X chọn $\tilde s_a$ ở $p$, dùng $V(\tilde s_a)$ trước khi $\tilde s_a$ được cập nhật ở cuối ván.
:::

::: solution
**Câu (a).** Ở $p$, $V(\tilde s_4)=0{,}75$ lớn nhất, nên X đánh ô 4; ván bắt đầu ở $p$ nên chưa có cặp nào được cập nhật.

- **O đánh ô 1.** Thế cờ là $q$; X so thế cờ thắng sau ô 6 ($1$) với thế cờ sau ô 9 ($0{,}5$) và đánh ô 6. Cập nhật $\tilde s_4$: $m=1$, $\delta=1-0{,}75=0{,}25$, $V(\tilde s_4)=0{,}75+0{,}5\cdot0{,}25=0{,}875$. X thắng, ván dừng.
- **O đánh ô 6.** Còn ô 1 và ô 9; hai thế cờ sau nước đi đều mới gặp và nhận $0{,}5$, nên X đánh ô 1. Cập nhật $\tilde s_4$: $m=0{,}5$, $\delta=0{,}5-0{,}75=-0{,}25$, $V(\tilde s_4)=0{,}625$. O đánh ô 9 và thắng; cập nhật thế cờ sau X 1 (X ở ô 1, 3, 4, 5; O ở ô 2, 6, 7, 8): $m=0$, $\delta=-0{,}5$, giá trị mới $0{,}25$.
- **O đánh ô 9.** O thắng; cập nhật $\tilde s_4$: $m=0$, $\delta=-0{,}75$, $V(\tilde s_4)=0{,}75-0{,}375=0{,}375$.

**Câu (b).** Mỗi ván, X chọn ở $p$ rồi cập nhật $\tilde s_{\text{đầu}}$ về giá trị của thế cờ vừa chọn.

- Ván 1: X chọn $\tilde s_1$ với $V(\tilde s_1)=0{,}5$; $V(\tilde s_{\text{đầu}})=0{,}5+0{,}5(0{,}5-0{,}5)=0{,}5$. O đánh ô 9 và thắng, $V(\tilde s_1)=0{,}25$.
- Ván 2: X chọn $\tilde s_4$ với $V(\tilde s_4)=0{,}5$; $V(\tilde s_{\text{đầu}})=0{,}5$. O đánh ô 1, X đánh ô 6 và thắng, $V(\tilde s_4)=0{,}75$.
- Ván 3: X chọn $\tilde s_4$ với $V(\tilde s_4)=0{,}75$; $V(\tilde s_{\text{đầu}})=0{,}5+0{,}5(0{,}75-0{,}5)=0{,}625$. O đánh ô 1, X thắng, $V(\tilde s_4)=0{,}875$.

$V(\tilde s_{\text{đầu}})$ chưa đổi ở hai ván đầu vì mục tiêu của nó vẫn là $0{,}5$: kết quả của ván chỉ tới $\tilde s_a$ ở cuối ván, sau lúc $\tilde s_{\text{đầu}}$ đã được cập nhật. Mỗi ván dời giá trị về trước đúng một nước: ván thứ tư cho $V(\tilde s_{\text{đầu}})=0{,}625+0{,}5(0{,}875-0{,}625)=0{,}75$, chậm một ván so với $V(\tilde s_4)$.
:::

**Câu hỏi tự kiểm tra.**

1. Với $\alpha=1$, Ví dụ 01.10 cho $V(\tilde s_1)$ bằng bao nhiêu? Vì sao bước học nhỏ hơn $1$ có ích khi O chọn ngẫu nhiên?
2. Trong Ví dụ 01.11, vì sao $V(\tilde s_4)$ được cập nhật về $1$ chứ không về phần thưởng của chuyển đầu, vốn bằng $0$?

::: solution Lời giải câu hỏi tự kiểm tra
1. $V(\tilde s_1)=0{,}5+1\cdot(0-0{,}5)=0$: một ván thua xóa hết ước lượng cũ, dù nước 1 thắng với xác suất $\tfrac23$. Với $\alpha<1$, giá trị mới là trung bình có trọng số của giá trị cũ và mục tiêu, nên một ván thua do O chọn ngẫu nhiên chỉ kéo giá trị đi một phần.
2. Mục tiêu của (5.1) là $V$ của thế cờ sau nước đi kế tiếp, ở đây là thế cờ X thắng, có $V=1$ vì đã gồm phần thưởng $1$ của chuyển thắng; phần thưởng $0$ của chuyển đầu không thêm gì.
:::

Người chơi luôn tham lam chỉ sửa giá trị của các nước nó chọn, nên nước 9 thắng chắc ở $p$ có thể không bao giờ được thử.

<!-- note-topic-id: lec-01-topic-05 -->
## 6. Thăm dò bằng nước ε-tham lam

Sau hai ván của mục 5, bảng ước lượng và xác suất thắng thật khi X chơi tốt nhất, ở đây trùng giá trị dưới $\pi_w$ của Ví dụ 01.7, như sau:

| Nước | $V$ sau hai ván | Xác suất thắng thật |
|---|---:|---:|
| 1 | $0{,}25$ | $\tfrac23$ |
| 4 | $0{,}75$ | $\tfrac13$ |
| 6 | $0{,}5$ | $\tfrac23$ |
| 9 | $0{,}5$ | $1$ |

Bảng xếp đầu nước 4, nước có xác suất thắng thật thấp nhất.

### 6.1 Giới hạn của nước luôn tham lam

::: example Ví dụ 01.12 (Bảng $V$ sau hai ván và giới hạn của nước luôn tham lam)
**Dữ kiện.** Bảng sau hai ván từ $p$: $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$, $V(\tilde s_6)=V(\tilde s_9)=0{,}5$; bước học $\alpha=0{,}5$; O chọn đều; X luôn chọn nước tham lam theo $V$, phá hòa bằng ô số nhỏ nhất.

**Dữ liệu của bốn ước lượng.** $V(\tilde s_4)$ dựa trên một ván thắng, $V(\tilde s_1)$ trên một ván thua, còn $V(\tilde s_6)$ và $V(\tilde s_9)$ chưa dựa trên ván nào.

**Khi nào ô 9 được chọn.** $V(\tilde s_9)$ chỉ đổi khi X đánh ô 9 ở $p$. Ô 9 có số lớn nhất, nên phá hòa luôn chọn ô khác: X đánh ô 9 chỉ khi $0{,}5$ lớn hơn hẳn $V(\tilde s_1)$, $V(\tilde s_4)$ và $V(\tilde s_6)$. Với $V(\tilde s_4)=0{,}75$ và $V(\tilde s_6)=0{,}5$, điều đó chỉ xảy ra sau khi các ván X không thắng kéo cả hai giá trị xuống dưới $0{,}5$.
:::

### 6.2 Khai thác và thăm dò

Chọn nước theo ước lượng hiện có dùng hiểu biết đã thu; chọn nước khác thu thêm hiểu biết cho các lần chọn sau.

::: definition Định nghĩa 01.21 (Khai thác, thăm dò và nước ε-tham lam)
Cho bảng ước lượng $V$ trên các thế cờ sau nước đi. Theo Định nghĩa 01.17 với $V(\tilde s_a)$ thay cho kỳ vọng, nước $a$ ở thế cờ $s$ là **nước tham lam theo $V$** nếu $V(\tilde s_a)=\max_{b\in\mathcal A(s)}V(\tilde s_b)$; ở đây mọi nước đạt cực đại đều là nước tham lam.

**Khai thác** (exploitation) là chọn một nước tham lam theo $V$. **Thăm dò** (exploration) là chọn một nước không tham lam, gọi là **nước thăm dò** (exploratory move): nước có $V$ nhỏ hơn giá trị lớn nhất. Một chính sách có thăm dò nếu nó gán xác suất dương cho ít nhất một nước không tham lam.

Với một số $\varepsilon\in[0,1]$, **nước ε-tham lam** ($\varepsilon$-greedy move) là nước được chọn như sau: với xác suất $1-\varepsilon$ chọn nước tham lam theo $V$; với xác suất $\varepsilon$ chọn đều trên mọi nước hợp lệ, kể cả nước tham lam.
:::

Ở $p$ sau hai ván, nước 4 là nước tham lam, còn nước 1, 6, 9 là nước thăm dò. Với $\varepsilon=0{,}2$ và bốn nước hợp lệ:

- nước tham lam 4 được chọn với xác suất $1-\varepsilon+\tfrac{\varepsilon}4=0{,}8+0{,}05=0{,}85$;
- mỗi nước 1, 6, 9 được chọn với xác suất $\tfrac{\varepsilon}4=0{,}05$.

Khi nước tham lam vẫn là ô 4, số lần chọn ở $p$ cho tới lần đầu chọn ô 9 có phân phối hình học với tham số $0{,}05$, trung bình $20$ lần.

::: remark Nhận xét 01.22 (Khi nào cần thăm dò)
- **Thăm dò thu thông tin cho các quyết định sau.** Một ván với nước 9 cho $V(\tilde s_9)$ dữ liệu đầu tiên; một ván nữa với nước 4 chỉ sửa một ước lượng đã có dữ liệu.
- **Xung đột chỉ có khi ước lượng còn bất định.** Khi biết chính xác xác suất thắng sau mỗi nước, như ở Ví dụ 01.7, chọn nước có xác suất lớn nhất là đủ.
:::

### 6.3 Học với nước ε-tham lam

Một nước thăm dò không phản ánh cách X chọn khi chơi tốt nhất, nên nó không được dùng làm mục tiêu cho thế cờ trước nó.

![Dãy thế cờ a đến g của một ván; nước tới e, nét đứt, là nước thăm dò thay cho e sao; hai mũi tên cập nhật từ c về a và từ g về e; giữa c và e ghi không cập nhật V(c).](img/lec-01/cap-nhat-hinh-1-1.svg)

Trên hình, vẽ lại theo Hình 1.1 của Sutton và Barto (2018), a là thế cờ ban đầu, đến phiên O; c, e, g là các thế cờ sau nước của X; b, d, f là các thế cờ sau nước của O. Nước tới c là nước tham lam, nên $V(a)$ được dời về $V(c)$. Nước tới e là nước thăm dò, nên $V(c)$ không được dời về $V(e)$. Nước tới g lại là nước tham lam, nên $V(e)$ được dời về $V(g)$: thế cờ thăm dò vẫn học từ nước sau nó.

::: algorithm Thuật toán 01.23 (Học giá trị thế cờ với nước ε-tham lam)
Giống Thuật toán 01.20, trừ các dòng sau.

**Tham số thêm.** Xác suất chọn ngẫu nhiên $\varepsilon\in[0,1]$.

**CHƠI-MỘT-VÁN$(s,\tilde s_{\text{trước}})$, dòng 2.1.** $(\tilde s,\text{thăm dò})\leftarrow$ CHỌN-NƯỚC-ε-THAM-LAM$(s)$.

**CHƠI-MỘT-VÁN$(s,\tilde s_{\text{trước}})$, dòng 2.2.** Nếu có $\tilde s_{\text{trước}}$ **và nước vừa chọn không phải nước thăm dò**: CẬP-NHẬT-GIÁ-TRỊ$\big(\tilde s_{\text{trước}},V(\tilde s)\big)$.

**CHỌN-NƯỚC-ε-THAM-LAM$(s)$.** Gọi $\tilde s^*\leftarrow$ CHỌN-NƯỚC-THAM-LAM$(s)$. Với xác suất $1-\varepsilon$, đặt $\tilde s\leftarrow\tilde s^*$; với xác suất $\varepsilon$, chọn đều một ô trống $a$ của $s$ và đặt $\tilde s\leftarrow\tilde s_a$. Đặt thăm dò là đúng khi $V(\tilde s)<V(\tilde s^*)$, sai trong trường hợp còn lại. Trả về $(\tilde s,\text{thăm dò})$.

**Chi phí mỗi bước.** Như Thuật toán 01.20, thêm một số ngẫu nhiên và nhiều nhất một lần chọn đều mỗi nước.
:::

Dòng 2.6 của Thuật toán 01.20 giữ nguyên.

::: example Ví dụ 01.13 (Một nước ε-tham lam ở $p$ và ván thăm dò)
**Dữ kiện.** Bảng sau hai ván: $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$, $V(\tilde s_6)=V(\tilde s_9)=0{,}5$. $\alpha=0{,}5$, $\varepsilon=0{,}2$. Ván bắt đầu ở $p$; X theo Thuật toán 01.23.

**Nước đầu tiên.** CHỌN-NƯỚC-ε-THAM-LAM$(p)$ cho $\tilde s^*=\tilde s_4$. Giả sử nhánh $\varepsilon$ chọn ô 9, xác suất $0{,}05$. Vì $V(\tilde s_9)=0{,}5<0{,}75$, đây là nước thăm dò; ván bắt đầu ở $p$ nên không có cặp nào bị bỏ qua.

**Nước của O.** O đánh ô 1. Thế cờ: X ở ô 3, 5, 9; O ở ô 1, 2, 7, 8; còn ô 4 và ô 6.

**Nước thứ hai.** Thế cờ sau X 6 là X thắng bằng 3–6–9, giá trị khởi tạo $1$; thế cờ sau X 4 nhận $0{,}5$. Giả sử nhánh $1-\varepsilon$ được chọn: X đánh ô 6, nước tham lam.

**Cập nhật $V(\tilde s_9)$.**

- mục tiêu: $1$;
- sai số: $\delta=1-0{,}5=0{,}5$;
- giá trị mới: $V(\tilde s_9)=0{,}5+0{,}5\cdot0{,}5=0{,}75$.

**Diễn giải.** $V(\tilde s_9)=0{,}75$ bằng $V(\tilde s_4)$, và phá hòa vẫn chọn ô 4. Ở ván sau, nếu nhánh ngẫu nhiên lại chọn ô 9, đó là nước tham lam vì hai giá trị bằng nhau; O đánh ô 1 thì $V(\tilde s_9)=0{,}75+0{,}5\cdot0{,}25=0{,}875$, và nước tham lam ở $p$ đổi sang ô 9.
:::

Hai hàm sau thay đổi phần cài đặt ở mục 5.4 theo Thuật toán 01.23; hàm `choi_mot_van` mới thay hàm cùng tên và cho lại Thuật toán 01.20 khi `epsilon=0`.

```python fold
def chon_nuoc_epsilon_tham_lam(s, V, epsilon, rng):
    """CHỌN-NƯỚC-ε-THAM-LAM: với xác suất epsilon chọn đều trên mọi nước hợp lệ,
    còn lại chọn nước tham lam. Trả về (s_tilde, tham_do); tham_do đúng khi
    V của thế cờ được chọn nhỏ hơn giá trị lớn nhất."""
    s_tilde_tham_lam = chon_nuoc_tham_lam(s, V)
    if rng.random() < epsilon:
        a = rng.choice(o_trong(s))       # chọn đều, kể cả nước tham lam
        s_tilde = dat_quan(s, a, "X")
    else:
        s_tilde = s_tilde_tham_lam
    tham_do = gia_tri(V, s_tilde) < gia_tri(V, s_tilde_tham_lam)
    return s_tilde, tham_do


def choi_mot_van(s, V, alpha, nuoc_cua_O, epsilon=0.0, rng=None,
                 s_tilde_truoc=None):
    """CHƠI-MỘT-VÁN của Thuật toán 01.23; epsilon = 0 cho Thuật toán 01.20."""
    while True:
        if epsilon > 0:                                         # dòng 2.1
            s_tilde, tham_do = chon_nuoc_epsilon_tham_lam(s, V, epsilon, rng)
        else:
            s_tilde, tham_do = chon_nuoc_tham_lam(s, V), False
        if s_tilde_truoc is not None and not tham_do:           # dòng 2.2
            cap_nhat_gia_tri(V, s_tilde_truoc, gia_tri(V, s_tilde), alpha)
        if ket_thuc(s_tilde):                                   # dòng 2.3
            return "X" if thang(s_tilde, "X") else "hòa"
        s = dat_quan(s_tilde, nuoc_cua_O(s_tilde), "O")          # dòng 2.4
        if ket_thuc(s):                                         # dòng 2.5
            cap_nhat_gia_tri(V, s_tilde, 0.0, alpha)
            return "O" if thang(s, "O") else "hòa"
        s_tilde_truoc = s_tilde                                 # dòng 2.6
```

Khi O chọn đều, `rng` là một `random.Random` có hạt giống cố định, và `nuoc_cua_O` chọn đều trên `o_trong(s_tilde)` bằng cùng bộ sinh số.

Về hội tụ và chi phí:

- **Hội tụ.** Giả sử đối thủ cố định, $\varepsilon>0$ được giữ nguyên để mọi nước còn được thử, bước học của mỗi thế cờ giảm dần thích hợp theo số lần thế cờ đó được cập nhật, và nước thăm dò không tạo cập nhật cho thế cờ trước nó. Khi đó các giá trị hội tụ tới xác suất thắng từ mỗi thế cờ khi X chơi tốt nhất, và các nước tham lam trở thành nước tối ưu trước đối thủ đó (Sutton và Barto 2018, §1.5, tr. 10–11 và Bài tập 1.4). Chứng minh nằm ngoài phạm vi chương.
- **Bước học cố định.** Với $\alpha=0{,}5$, giá trị dao động theo kết quả từng ván, nhưng bảng theo kịp một đối thủ thay đổi cách chơi từ từ.
- **Chi phí.** Mỗi nước không tham lam được thử với xác suất $\varepsilon/\lvert\mathcal A(s)\rvert$, nên $\varepsilon$ càng nhỏ thì càng cần nhiều ván để thử đủ các nước.

::: exercise Bài tập 01.9 (Nước thăm dò và các cặp được cập nhật)
Thuật toán 01.23 với $\alpha=0{,}5$, phá hòa bằng ô số nhỏ nhất. Ván bắt đầu ở thế cờ sau nước đi $\tilde s_{\text{đầu}}$: X ở ô 3, 5; O ở ô 2, 7; đến phiên O. Bảng: $V(\tilde s_{\text{đầu}})=0{,}5$, $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$, $V(\tilde s_6)=V(\tilde s_9)=0{,}5$. Diễn biến: O đánh ô 8, được $p$, và thuật toán chạy CHƠI-MỘT-VÁN$(p,\tilde s_{\text{đầu}})$; X đánh ô 4, nước tham lam; O đánh ô 1, được $q$; X đánh ô 9 dù ô 6 thắng ngay; O đánh ô 6, bàn đầy.

- (a) Ở $q$, giá trị khởi tạo của thế cờ sau X 6 và sau X 9 là bao nhiêu? Nước X 9 là nước tham lam hay nước thăm dò?
- (b) Liệt kê các cặp được cập nhật, các cặp bị bỏ qua và giá trị mới.
- (c) Nếu cập nhật cả sau nước thăm dò, $V(\tilde s_4)$ bằng bao nhiêu sau ván? Vì sao giá trị đó đánh giá sai nước 4?
:::

::: hint
Một cặp $(\tilde s_{\text{trước}},\tilde s)$ được cập nhật khi nước tạo ra $\tilde s$ là nước tham lam. Khi O kết thúc ván, mục tiêu là $0$.
:::

::: solution
**Câu (a).** Sau X 6, X có hàng 4–5–6, nên giá trị khởi tạo là $1$. Sau X 9, bàn còn ô 6, chưa ai thắng, nên giá trị khởi tạo là $0{,}5$. Vì $0{,}5<1$, nước X 9 là nước thăm dò.

**Câu (b).**

- X đánh ô 4, nước tham lam: cập nhật $\tilde s_{\text{đầu}}$ về $V(\tilde s_4)=0{,}75$; $\delta=0{,}75-0{,}5=0{,}25$; $V(\tilde s_{\text{đầu}})=0{,}5+0{,}5\cdot0{,}25=0{,}625$.
- X đánh ô 9, nước thăm dò: cặp $(\tilde s_4,\text{thế cờ sau X 9})$ bị bỏ qua; $V(\tilde s_4)=0{,}75$ không đổi.
- O đánh ô 6, bàn đầy, hòa: cập nhật thế cờ sau X 9 về $0$; $\delta=-0{,}5$; giá trị mới $0{,}25$.

**Câu (c).** Cập nhật cả sau nước thăm dò cho $V(\tilde s_4)=0{,}75+0{,}5(0{,}5-0{,}75)=0{,}625$. Giá trị giảm vì X bỏ một nước thắng ngay ở $q$, không vì nước 4: từ $q$, X chơi tốt nhất thì thắng.
:::

**Câu hỏi tự kiểm tra.**

1. Một nước thăm dò có làm đổi giá trị của thế cờ trước nó không? Thế cờ thăm dò có được cập nhật không?
2. Với $\varepsilon=0{,}2$, vì sao xác suất chọn ô 4 ở $p$ là $0{,}85$ chứ không phải $0{,}8$?

::: solution Lời giải câu hỏi tự kiểm tra
1. Không: theo dòng 2.2 của Thuật toán 01.23, cặp (thế cờ trước, thế cờ thăm dò) bị bỏ qua. Thế cờ thăm dò vẫn được cập nhật ở nước tham lam kế tiếp, hoặc về $0$ nếu O kết thúc ván.
2. Nhánh ngẫu nhiên chọn đều trên cả bốn nước, kể cả ô 4, nên ô 4 nhận thêm $\tfrac{0{,}2}4=0{,}05$ ngoài xác suất $0{,}8$ của nhánh tham lam.
:::

Bảng của Thuật toán 01.23 có một ô cho mỗi thế cờ sau nước đi; với khoảng $10^{20}$ thế cờ của backgammon, bảng như vậy không lưu được.

## Tình huống áp dụng và ứng dụng

::: application Tình huống 01.1 (TD-Gammon: bảng giá trị thay bằng mạng nơ-ron)
**Bài toán.** Một chương trình chơi cờ backgammon, trò chơi hai người có xúc xắc với khoảng $10^{20}$ thế cờ, cần chọn nước có xác suất thắng cao mà không có người chỉ nước đúng.

**Mô hình hóa và giả thiết.** Tác tử là người chơi; môi trường gồm bàn cờ, xúc xắc và đối thủ; phần thưởng theo mã hóa $(1,0,0)$. TD-Gammon thay bảng $V$ bằng một mạng nơ-ron nhận thế cờ và trả về ước lượng giá trị. Đối thủ là chính chương trình qua tự chơi, nên giả thiết đối thủ cố định ở mục 6.3 không thỏa.

**Áp dụng.** Sau mỗi nước, tham số của mạng được chỉnh để ước lượng của thế cờ trước dời về ước lượng của thế cờ sau, mở rộng ý tưởng của (5.1); nước được chọn là nước có ước lượng lớn nhất, như CHỌN-NƯỚC-THAM-LAM. Bản 0.0 học từ khoảng $300\,000$ ván tự chơi (Sutton và Barto 2018, §16.1).

**Giới hạn.** Kết quả của TD-Gammon là kết quả thực nghiệm: không có bảng và không có đối thủ cố định, nên bảo đảm hội tụ không áp dụng.
:::

## Tóm tắt chương

- Tác tử chọn $A_t$, môi trường trả $R_{t+1}$ và $O_{t+1}$; dữ liệu của tác tử là lịch sử $H_t$; quan sát có thể khác trạng thái; phần thưởng không cho biết hành động đúng như nhãn (Định nghĩa 01.2, 01.3, 01.5).
- Lợi tức $G_t=\sum_{k=t+1}^TR_k$ thỏa $G_t=R_{t+1}+G_{t+1}$, $G_T=0$; ván X 4, O 1, X 6 từ $p$ có $G_0=G_1=1$, $G_2=0$ (Định nghĩa 01.8, Mệnh đề 01.9).
- Giá trị $v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$ phụ thuộc chính sách: $v_{\pi_u}(q)=\tfrac12$, $v_{\pi_w}(q)=1$; khi quan sát đầy đủ, giá trị viết được trên thế cờ (Định nghĩa 01.13, Mệnh đề 01.14).
- Phân tích một bước: $v_\pi(s)=\sum_a\pi(a\mid s)\,\mathbb E[R_{t+1}+v_\pi(S_{t+1})\mid S_t=s,A_t=a]$; ở $p$ dưới $\pi_w$, nước tham lam là ô 9. Phân tích một bước cần mô hình của O; với mô hình sai, nó chọn ô 1 (Mệnh đề 01.16, Định nghĩa 01.18).
- Không có mô hình của O, cập nhật $V(\tilde s)\leftarrow V(\tilde s)+\alpha[V(\tilde s')-V(\tilde s)]$ học bảng giá trị của thế cờ sau nước đi từ các ván; với $\alpha=0{,}5$, hai ván từ $p$ cho $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$ (Thuật toán 01.20).
- Nước ε-tham lam thử mọi nước với xác suất dương; với đối thủ cố định, $\varepsilon$ giữ dương, bước học giảm dần và nước thăm dò không tạo cập nhật, giá trị hội tụ tới xác suất thắng khi X chơi tốt nhất (Thuật toán 01.23).

Bài 02 phát biểu các khái niệm này cho mọi môi trường, không riêng Tic-tac-toe.

**Câu hỏi ôn cuối chương.**

1. Người chơi O đổi cách chơi: từ nay O luôn đánh nước thắng ngay khi có. Xác suất thắng thật của bốn nước ở $p$ đổi thế nào, và một bảng $V$ đã học lâu với O chọn đều cần gì để theo kịp?
2. Khẳng định sau sai ở đâu: giá trị của thế cờ sau nước thắng bằng $1$ vì X vừa nhận phần thưởng $1$.

::: solution Lời giải câu hỏi ôn cuối chương
1. Sau nước 1, 4 hoặc 6, O đánh ô 9 và thắng, nên ba xác suất thành $0$; nước 9 vẫn thắng chắc. Để theo kịp, bảng cần các ván mới với O mới và một bước học không quá nhỏ.
2. Phần thưởng $1$ là $R_{t+1}$ của chuyển cuối, nằm trong $G_t$ của thế cờ trước nước thắng. Thế cờ sau nước thắng là thế cờ kết thúc, có $G_T=0$ và $v_\pi=0$ (Nhận xét 01.15). Số $1$ mà bảng $V$ ghi ở đó là phần thưởng cộng giá trị kế tiếp, $1+0$ (mục 5.1).
:::

## Bài tập củng cố

### Mức nhận biết

::: exercise Bài tập 01.10 (Ba thành phần trong AlphaGo)
Chương trình AlphaGo chơi cờ vây, trò chơi hai người trên bàn $19\times19$, bằng ba bộ phận:

- một mạng nơ-ron cho phân phối xác suất trên các nước đi hợp lệ từ một thế cờ, huấn luyện trước bằng học có giám sát trên các ván của người rồi bằng Học tăng cường qua tự chơi;
- một mạng nơ-ron cho một số ước lượng kết quả ván cờ từ một thế cờ khi các nước sau được chọn theo một cách chơi cố định;
- một phép tìm kiếm cây mô phỏng các nước đi tương lai bằng luật cờ vây.

- (a) Mỗi bộ phận ứng với thành phần nào trong ba thành phần chính sách, hàm giá trị, mô hình.
- (b) AlphaGo có lập kế hoạch theo Định nghĩa 01.18 không.
:::

::: hint
Chính sách cho phân phối trên hành động; hàm giá trị cho một số; mô hình cho dự báo về điều xảy ra sau một hành động.
:::

::: solution
**Câu (a).** Mạng cho phân phối trên các nước đi là một chính sách (Định nghĩa 01.12). Mạng thứ hai ước lượng hàm giá trị (Định nghĩa 01.13). Luật cờ vây dùng trong tìm kiếm là một mô hình (Định nghĩa 01.18).

**Câu (b).** Có. Phép tìm kiếm cây dùng luật cờ để xét các nước đi tương lai trước khi đánh, đúng định nghĩa lập kế hoạch; AlphaGo là phương pháp có mô hình.
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 01.11 (Lợi tức theo hai góc nhìn trong Tic-tac-toe)
Trong bài toán Tic-tac-toe theo Định nghĩa 01.11, phần thưởng của X là $1$ khi X thắng, $0$ khi hòa hoặc thua. Một ván kết thúc ở $T=4$, và O thắng ngay sau nước thứ tư của X.

- (a) Viết $(R_1,R_2,R_3,R_4)$ và tính $G_0,G_1,G_2,G_3,G_4$ của X.
- (b) Mô hình hóa cùng ván từ góc nhìn của O, với phần thưởng của O là $1$ khi O thắng, $0$ khi hòa hoặc thua. Tính lợi tức của O từ đầu ván.
- (c) Với mã hóa này, tổng lợi tức từ đầu ván của X và của O bằng bao nhiêu ở một ván có người thắng, và ở một ván hòa?
:::

::: hint
Dùng $G_T=0$ và $G_t=R_{t+1}+G_{t+1}$, tính từ cuối về đầu.
:::

::: solution
**Câu (a).** X không thắng ở chuyển nào, nên $(R_1,R_2,R_3,R_4)=(0,0,0,0)$, và $G_4=G_3=G_2=G_1=G_0=0$.

**Câu (b).** Phần thưởng của O bằng $1$ ở chuyển O thắng và $0$ ở các chuyển khác, nên lợi tức của O từ đầu ván là $1$.

**Câu (c).** Ván có người thắng: tổng bằng $1+0=1$. Ván hòa: tổng bằng $0+0=0$. Với mã hóa $(1,0,0)$, lợi tức của hai người không đối nhau; với mã hóa $(1,0,-1)$ cho cả hai người, tổng luôn bằng $0$.
:::

### Mức vận dụng

::: exercise Bài tập 01.12 (Học chơi trò chơi Atari từ ảnh màn hình)
Hệ thống DQN học chơi các trò chơi Atari. Ở mỗi bước, đầu vào của tác tử là bốn khung hình gần nhất, mỗi khung là một mảng $84\times84$ độ sáng; tác tử chọn một trong tối đa $18$ hành động của tay cầm; phần thưởng là $+1$ khi điểm số tăng, $-1$ khi điểm giảm, $0$ nếu không đổi. Trình giả lập trò chơi thực hiện hành động và trả về khung hình kế tiếp cùng phần thưởng. Tác tử chọn hành động bằng nước ε-tham lam theo một ước lượng, cho mỗi hành động, kỳ vọng của lợi tức khi chọn hành động đó (Sutton và Barto 2018, §16.5).

- (a) Xác định tác tử, môi trường, quan sát, hành động và phần thưởng.
- (b) Trạng thái của trò chơi gồm cả những thông tin không có trên màn hình. Nêu một lý do quan sát khác trạng thái, và vì sao xếp chồng bốn khung hình giúp ích.
- (c) DQN là phương pháp có mô hình hay phi mô hình? Vì sao nó cần thăm dò?
:::

::: hint
So trình giả lập với Định nghĩa 01.18: tác tử có dùng nó để xét trước các diễn biến tương lai không?
:::

::: solution
**Câu (a).** Tác tử là bộ chọn hành động của DQN; môi trường là trình giả lập cùng trò chơi; quan sát là chồng bốn khung hình $84\times84$; hành động là một trong tối đa $18$ lệnh tay cầm; phần thưởng là $+1$, $-1$ hoặc $0$ theo thay đổi điểm số.

**Câu (b).** Một khung hình cho vị trí của các vật nhưng không cho hướng và tốc độ di chuyển. Bốn khung liên tiếp cho thấy vật đã dịch chuyển thế nào; với một số trò, quan sát vẫn khác trạng thái.

**Câu (c).** Phi mô hình: trình giả lập chỉ thực hiện hành động đã chọn, như môi trường thật, và tác tử không dùng nó để xét trước các diễn biến. Tác tử cần thăm dò vì ước lượng giá trị của một hành động chỉ được sửa khi hành động đó được chọn, như ô 9 ở Ví dụ 01.12.
:::

<!-- note-topic-id: lec-01-topic-11 -->
<!-- note-collapsed -->
## Đọc thêm: Giá trị trên lịch sử, đánh giá chính sách khi biết mô hình và bài toán chọn lặp lại một bước

### Giá trị trên thế cờ: chứng minh và các trường hợp vi phạm

Hai lịch sử khác nhau có thể dẫn tới cùng một thế cờ, chẳng hạn khi các quân O ở ô 2, 4, 8 được đặt theo hai thứ tự khác nhau. Mệnh đề 01.14 nêu ba điều kiện để hai lịch sử như vậy có cùng giá trị.

::: proof Chứng minh Mệnh đề 01.14
**Một bước.** Với $H_t=h$ kết thúc bằng thế cờ $s$, theo điều kiện 3, $A_t$ có phân phối $\pi(\cdot\mid s)$. Biết $s$ và $A_t$, luật một bước của Định nghĩa 01.11 cùng điều kiện 2 xác định phân phối của $(R_{t+1},S_{t+1})$ mà không cần phần còn lại của $h$; theo điều kiện 1, thế cờ đó cũng là quan sát kế tiếp.

**Quy nạp theo bước.** Giả sử phân phối đồng thời của $(A_t,R_{t+1},S_{t+1},\dots,A_j,R_{j+1},S_{j+1})$ khi $H_t=h$ chỉ phụ thuộc $s$. Áp dụng lập luận một bước cho lịch sử đến bước $j+1$, vốn kết thúc bằng $S_{j+1}$: phân phối có điều kiện của $(A_{j+1},R_{j+2},S_{j+2})$ chỉ phụ thuộc $S_{j+1}$, nên phân phối đồng thời đến bước $j+2$ cũng chỉ phụ thuộc $s$. Lượt kết thúc sau nhiều nhất $L$ bước, nên quy nạp dừng sau hữu hạn bước.

**Kỳ vọng.** $G_t$ là tổng các phần thưởng từ bước $t+1$ đến $T$, nên phân phối của $G_t$ và kỳ vọng của nó giống nhau dưới mọi lịch sử kết thúc bằng $s$. $\square$
:::

Mỗi điều kiện có một trường hợp vi phạm cụ thể.

- **Bỏ điều kiện 1.** Nếu X chỉ thấy một phần bàn cờ, một quan sát ứng với nhiều thế cờ, như robot thấy $\text{sạch}$ ở ba ô khác nhau (Tình huống 01.2 dưới đây).
- **Bỏ điều kiện 2.** Giả sử O chọn đều trên các ô trống, trừ khi nước trước của O là ô 4 thì O đánh ô trống có số nhỏ nhất. Viết O4 cho "O đánh ô 4" và tương tự. Khi X chọn đều, hai lịch sử O4, X1, O2, X5, O8 và O2, X1, O8, X5, O4 cùng dẫn tới thế cờ $s$: X ở ô 1, 5; O ở ô 2, 4, 8; trống ô 3, 6, 7, 9. Dưới $\pi_u$:
  - ở lịch sử thứ nhất, O chọn đều ở mọi nước sau; sau X 3, X 6, X 7, X 9, giá trị lần lượt là $\tfrac23,\tfrac13,\tfrac23,1$, trung bình $\tfrac23$;
  - ở lịch sử thứ hai, nước kế tiếp của O là ô trống nhỏ nhất: sau X 3, O đánh ô 6 và cả hai ô còn lại đều thắng; sau X 6 hoặc X 7, O đánh ô 3 và giá trị là $\tfrac12$; X 9 thắng ngay; giá trị là $\tfrac14\big(1+\tfrac12+\tfrac12+1\big)=\tfrac34$.

  Hai giá trị khác nhau, nên giá trị phụ thuộc lịch sử dù X thấy toàn bộ bàn cờ. Khi đó thế cờ không còn là trạng thái theo Định nghĩa 01.3: trạng thái phải kèm nước trước của O.
- **Bỏ điều kiện 3.** Nếu X chọn nước theo một quy tắc nhớ nước trước của chính mình, hai lịch sử cùng thế cờ có thể dẫn tới hai nước khác nhau của X.

::: application Tình huống 01.2 (Giá trị theo quan sát khi quan sát không đủ thông tin)
**Bài toán.** Robot dọn dãy bốn ô của Ví dụ 01.2: bắt đầu ở ô 1, chỉ ô 4 có rác, hút được rác cho $+1$ và kết thúc lượt, mọi bước khác cho $0$, $L=5$, cảm biến chỉ báo $\text{sạch}$ hay $\text{bẩn}$. Robot dùng $\pi_1$: thấy $\text{sạch}$ thì $\text{phải}$, thấy $\text{bẩn}$ thì $\text{hút}$. Người thiết kế muốn lưu hai số $u(\text{sạch})$ và $u(\text{bẩn})$ thay cho giá trị trên lịch sử.

**Giả thiết bị vi phạm.** Quan sát đầy đủ, điều kiện 1 của Mệnh đề 01.14 áp cho robot: quan sát $\text{sạch}$ ứng với ba vị trí 1, 2, 3.

**Tính giá trị.** Xét hai lịch sử đến bước $t=2$, cùng kết thúc bằng $O_2=\text{sạch}$:

- $h_a=(\text{sạch},\text{phải},0,\text{sạch},\text{phải},0,\text{sạch})$: robot đi từ ô 1 tới ô 3; từ $h_a$, $\pi_1$ chọn $\text{phải}$ tới ô 4, rồi $\text{hút}$; $R_4=1$, $T=4$, nên $v_{\pi_1}(h_a)=1$;
- $h_b=(\text{sạch},\text{trái},0,\text{sạch},\text{hút},0,\text{sạch})$: hai hành động đầu do một quy tắc khác chọn, và $v_{\pi_1}(h_b)$ chỉ đòi các hành động từ bước $2$ theo $\pi_1$ (Định nghĩa 01.13); robot vẫn ở ô 1; từ $h_b$, $\pi_1$ chọn $\text{phải}$ ba lần, robot tới ô 4 đúng lúc lượt bị cắt ở $T=5$, nên $v_{\pi_1}(h_b)=0$.

**Hậu quả.** Số $u(\text{sạch})$ không thể bằng cả $1$ lẫn $0$, nên nó đánh giá sai ít nhất một trong hai lịch sử. Một biểu diễn ngắn hơn nhưng đủ thông tin phải tính được từ lịch sử, chẳng hạn cặp (vị trí suy ra theo luật dịch chuyển, số hành động còn lại).
:::

Khi tác tử không quan sát đầy đủ, giá trị trên lịch sử vẫn xác định, và phân phối của trạng thái mà tác tử không quan sát được (trạng thái ẩn) khi biết lịch sử không phụ thuộc chính sách.

::: remark Nhận xét 01.24 (Trạng thái ẩn và công thức Bayes)
Giả sử luật của môi trường cố định, phân phối của trạng thái đầu cố định, và $h$ là một lịch sử đến bước $t$ chứa các hành động $a_0,\dots,a_{t-1}$. Gọi $h_k$ là phần đầu của $h$ đến bước $k$. Theo công thức Bayes,

$$
\begin{aligned}
\Pr(S_t=s\mid H_t=h)&=\frac{\Pr(S_t=s,\,H_t=h)}{\sum_{z}\Pr(S_t=z,\,H_t=h)},\\
\Pr(S_t=s,\,H_t=h)&=\Big[\prod_{k<t}\pi(a_k\mid h_k)\Big]\cdot \rho(s,h),
\end{aligned}
$$

trong đó $\rho(s,h)$ chỉ gồm phân phối của trạng thái đầu và các xác suất của luật môi trường. Khi tích các xác suất chọn hành động dương, tích đó có ở cả tử lẫn mẫu nên triệt tiêu; khi tích bằng $0$, phân phối được định nghĩa trực tiếp bằng $\rho(s,h)/\sum_z \rho(z,h)$. Do đó $\Pr(S_t=s\mid H_t=h)$ không phụ thuộc $\pi$.
:::

Với định nghĩa trực tiếp đó, $h$ có thể chứa hành động mà $\pi$ không bao giờ chọn. Với robot dọn dãy bốn ô, $L=5$ và $\pi_1$ (thấy $\text{sạch}$ thì $\text{phải}$, thấy $\text{bẩn}$ thì $\text{hút}$), xét $h=(\text{sạch},\text{trái},0,\text{sạch})$: robot sang trái ở bước $0$, điều $\pi_1$ không làm, và vẫn ở ô 1. Từ $h$, $\pi_1$ chọn $\text{phải}$ ba lần rồi $\text{hút}$ ở hành động thứ năm, nhận $R_5=1$, nên $v_{\pi_1}(h)=1$.

### Phân tích một bước trên lịch sử và đánh giá chính sách khi biết mô hình

Mệnh đề 01.16 có một dạng trên lịch sử, không cần quan sát đầy đủ: với luật của môi trường cố định, mọi lượt kết thúc sau nhiều nhất $L$ bước, một chính sách $\pi$, một lịch sử $h$ đến bước $t$ của lượt chưa kết thúc và một hành động hợp lệ $a$,

$$
\begin{aligned}
\mathbb E_\pi\big[G_t\mid H_t=h,A_t=a\big]&=\mathbb E\big[R_{t+1}+v_\pi(H_{t+1})\mid H_t=h,A_t=a\big],\\
v_\pi(h)&=\sum_a\pi(a\mid h)\,\mathbb E_\pi\big[G_t\mid H_t=h,A_t=a\big],
\end{aligned}
$$

với quy ước $v_\pi(H_{t+1})=0$ khi lượt kết thúc ở bước $t+1$.

::: proof Chứng minh dạng lịch sử của phân tích một bước và Mệnh đề 01.16
**Tách lợi tức.** Lượt chưa kết thúc ở bước $t$, nên $G_t=R_{t+1}+G_{t+1}$ (Mệnh đề 01.9). Lấy kỳ vọng có điều kiện hai vế:

$$
\mathbb E_\pi\big[G_t\mid H_t=h,A_t=a\big]=\mathbb E\big[R_{t+1}\mid H_t=h,A_t=a\big]+\mathbb E_\pi\big[G_{t+1}\mid H_t=h,A_t=a\big].
$$

**Điều kiện hóa theo lịch sử kế tiếp.** Lịch sử kế tiếp $H_{t+1}=(h,a,R_{t+1},O_{t+1})$ chứa cả $h$ lẫn $a$. Với mỗi giá trị $h^+$ của $H_{t+1}$, từ bước $t+1$ tác tử theo $\pi$ và môi trường theo luật cố định, nên kỳ vọng của $G_{t+1}$ khi $H_{t+1}=h^+$ là $v_\pi(h^+)$ (Định nghĩa 01.13). Theo công thức kỳ vọng toàn phần,

$$
\begin{aligned}
\mathbb E_\pi\big[G_{t+1}\mid H_t=h,A_t=a\big]
&=\sum_{h^+}\Pr\big(H_{t+1}=h^+\mid H_t=h,A_t=a\big)\,v_\pi(h^+)\\
&=\mathbb E\big[v_\pi(H_{t+1})\mid H_t=h,A_t=a\big].
\end{aligned}
$$

Thay vào đẳng thức trên được đẳng thức thứ nhất.

**Lấy trung bình theo hành động.** Khi $H_t=h$, tác tử chọn $A_t=a$ với xác suất $\pi(a\mid h)$; công thức kỳ vọng toàn phần với $Z=A_t$ cho đẳng thức thứ hai, và số hạng có $\pi(a\mid h)=0$ đóng góp $0$.

**Rút gọn về thế cờ.** Dưới các giả thiết của Mệnh đề 01.16, ba điều kiện của Mệnh đề 01.14 thỏa; do đó $v_\pi(H_{t+1})=v_\pi(S_{t+1})$, phân phối của $(R_{t+1},S_{t+1})$ chỉ phụ thuộc $s$ và $a$, và hai đẳng thức thành (4.1) và (4.2). $\square$
:::

Khi luật của môi trường đã biết, hai đẳng thức trên tính được giá trị của một chính sách bằng cách đi ngược từ cuối lượt, như trên dãy bốn ô của robot.

::: example Ví dụ 01.14 (Giá trị của chính sách chọn đều trên dãy bốn ô)
**Dữ kiện.** Robot dọn dãy bốn ô bắt đầu ở ô 1; chỉ ô 4 có rác; $\text{trái}$, $\text{phải}$ dịch một ô, đứng yên nếu đi ra ngoài dãy; hút ở ô 4 khi còn rác cho $+1$ và kết thúc lượt, mọi bước khác cho $0$; lượt bị cắt sau $L=4$ hành động. Chính sách $\pi_u$ chọn mỗi hành động $\text{trái}$, $\text{phải}$, $\text{hút}$ với xác suất $\frac13$.

**Rút gọn lịch sử.** Vị trí ban đầu đã biết và luật dịch chuyển tất định, nên vị trí $k$ là một hàm của lịch sử; $\pi_u$ không dùng lịch sử; luật của môi trường chỉ phụ thuộc vị trí và số hành động còn lại $m$. Do đó giá trị chỉ phụ thuộc $(k,m)$; ta viết nó là $w(k,m)$, với $w(k,0)=0$.

**Các giá trị bằng $0$.** Từ ô $k$, robot cần $4-k$ lần $\text{phải}$ và một lần $\text{hút}$, nên $w(k,m)=0$ khi $k+m<5$.

**Tính ngược.** Mỗi giá trị là trung bình với trọng số $\frac13$ của phần thưởng cộng giá trị kế tiếp cho $\text{trái}$, $\text{phải}$, $\text{hút}$; từ ô 1, $\text{trái}$ và $\text{hút}$ giữ robot ở ô 1:

$$
\begin{aligned}
w(4,1)&=\tfrac13\big(w(3,0)+w(4,0)+1\big)=\tfrac13,\\
w(3,2)&=\tfrac13\big(w(2,1)+w(4,1)+w(3,1)\big)=\tfrac19,\\
w(2,3)&=\tfrac13\big(w(1,2)+w(3,2)+w(2,2)\big)=\tfrac1{27},\\
w(1,4)&=\tfrac13\big(w(1,3)+w(2,3)+w(1,3)\big)=\tfrac1{81}.
\end{aligned}
$$

**Nước tham lam ở bước đầu.** Theo dạng lịch sử của (4.1): $\text{trái}$ cho $0+w(1,3)=0$, $\text{phải}$ cho $0+w(2,3)=\frac1{27}$, $\text{hút}$ cho $0+w(1,3)=0$. Nước tham lam là $\text{phải}$.

**Kiểm tra lại.** Dãy duy nhất thành công là $\text{phải},\text{phải},\text{phải},\text{hút}$, xác suất $\big(\frac13\big)^4=\frac1{81}$.
:::

Giá trị $\frac1{81}$ của $\pi_u$ nhỏ hơn nhiều giá trị $1$ của $\pi_1$, nhưng nước tham lam theo $v_{\pi_u}$ ở bước đầu vẫn trùng hành động đầu của $\pi_1$.

::: remark Nhận xét 01.25 (Nước tham lam không bảo đảm tối ưu)
Chọn nước tham lam ở một bước theo $v_\pi$ của một chính sách $\pi$ kém không bảo đảm cho chính sách tốt nhất: đại lượng được so là kỳ vọng của lợi tức khi tiếp tục theo $\pi$. Với số trạng thái hữu hạn và mọi lượt kết thúc, chính sách chọn nước tham lam theo $v_\pi$ ở mọi trạng thái tốt ít nhất bằng $\pi$. Lặp xen kẽ đánh giá với chọn tham lam dẫn tới một chính sách tối ưu (Sutton và Barto 2018, §4.2–4.3).
:::

### Bài toán chọn lặp lại một bước

::: definition Định nghĩa 01.26 (Bài toán chọn lặp lại một bước)
**Bài toán chọn lặp lại một bước** (multi-armed bandit) là trường hợp mỗi lượt chỉ gồm một hành động, chọn trong một tập hữu hạn cố định; mọi lượt bắt đầu từ cùng một tình huống, và phần thưởng của mỗi hành động có một phân phối cố định chưa biết, độc lập giữa các lượt. Lợi tức của một lượt bằng phần thưởng của hành động đó. Với mỗi hành động $a$ đã được chọn $N(a)\ge1$ lần và nhận các phần thưởng $r_1(a),\dots,r_{N(a)}(a)$, ước lượng giá trị của $a$ là trung bình mẫu

$$
\bar r(a)=\frac1{N(a)}\sum_{i=1}^{N(a)}r_i(a),
$$

hành động tham lam là hành động thuộc $\arg\max_a\bar r(a)$, và khai thác, thăm dò được định nghĩa như Định nghĩa 01.21 với $\bar r$ thay cho $V$. Hành động chưa thử lần nào không có trung bình mẫu, nên phải được thử ít nhất một lần.
:::

Mỗi lượt chỉ có một hành động, nên xung đột giữa khai thác và thăm dò hiện ra mà không có phần thưởng trễ. Ước lượng từ hai mẫu đổi nhiều khi có thêm một mẫu, còn ước lượng từ hai mươi mẫu đổi ít.

::: example Ví dụ 01.15 (Hai chế độ hút)
**Dữ kiện.** Robot có hai chế độ hút A và B; phần thưởng của mỗi lần hút là tỉ lệ bụi được hút sạch, trong $[0,1]$.

| Chế độ $a$ | Số lần thử $N(a)$ | Tổng phần thưởng | Trung bình mẫu $\bar r(a)$ |
|---|---:|---:|---:|
| A | $20$ | $12{,}00$ | $0{,}60$ |
| B | $2$ | $1{,}10$ | $0{,}55$ |

Hai lần dùng chế độ B cho phần thưởng $0{,}50$ và $0{,}60$.

**Lựa chọn tham lam.** $\bar r(\mathrm A)=0{,}60>0{,}55=\bar r(\mathrm B)$, nên khai thác là chọn A.

**Mức thay đổi sau một lần thử nữa.**

- Thử B với phần thưởng $r\in[0,1]$: trung bình mới $\frac{1{,}1+r}{3}\in\big[\frac{11}{30},\frac7{10}\big]\approx[0{,}367;\,0{,}700]$, một khoảng chứa $0{,}60$ của A.
- Thử A với phần thưởng $r\in[0,1]$: trung bình mới $\frac{12+r}{21}\in\big[\frac{12}{21},\frac{13}{21}\big]\approx[0{,}571;\,0{,}619]$, nằm hoàn toàn trên $0{,}55$ của B.

**Diễn giải.** Một lần thử B có thể đảo thứ tự hai chế độ, một lần thử A thì không. Chọn A dùng hiểu biết hiện có; chọn B thu thông tin về chế độ còn ít dữ liệu. Lựa chọn tốt hơn phụ thuộc số lần hút còn lại và độ biến động của phần thưởng mỗi chế độ.

**Kiểm tra lại.** $\frac{12}{20}=0{,}60$ và $\frac{0{,}50+0{,}60}{2}=0{,}55$, khớp bảng.
:::

**Câu hỏi tự kiểm tra.**

1. Trong ví dụ vi phạm điều kiện 2, vì sao X thấy toàn bộ bàn cờ mà giá trị vẫn phụ thuộc lịch sử?
2. Trong Ví dụ 01.15, sau một lần thử B với phần thưởng $0{,}9$, chế độ nào là lựa chọn tham lam?

::: solution Lời giải câu hỏi tự kiểm tra
1. Nước kế tiếp của O phụ thuộc nước trước của O, một thông tin không có trên bàn cờ; hai lịch sử cùng thế cờ cho hai phân phối nước của O và hai giá trị $\tfrac23$, $\tfrac34$.
2. Trung bình mới của B là $\frac{1{,}1+0{,}9}{3}=\frac23\approx0{,}667>0{,}60$, nên lựa chọn tham lam đổi sang B.
:::

## Hướng dẫn đọc thêm và tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press: §1.1–1.4 (tr. 1–8) cho mục 1–4; §1.5 (tr. 8–13) cho mục 5–6 và Hình 1.1 vẽ lại ở mục 6.3; §2.1–2.2 (tr. 25–28) cho mục 6.2; §3.1–3.5 (tr. 47–61) cho mục 3 và Định nghĩa 01.13; §4.2–4.3 cho Nhận xét 01.25; §6.8 (tr. 136–137) cho trạng thái sau nước đi; §8.1 (tr. 159–161) cho Định nghĩa 01.18; §16.1, §16.5, §16.6 cho mục 1.3, Tình huống 01.1, Bài tập 01.10 và 01.12; §17.3 (tr. 464) cho Tình huống 01.2.
- Bài giảng gốc (2025–2026), *Reinforcement Learning and Planning*, bài 1, Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội, trang 4–30.
- Tesauro, G. (1995), "Temporal difference learning and TD-Gammon", *Communications of the ACM* 38(3), tr. 58–68: mục 1.3 và Tình huống 01.1.
- Mnih, V. và cộng sự (2015), "Human-level control through deep reinforcement learning", *Nature* 518, tr. 529–533: mục 1.3 và Bài tập 01.12.
- Silver, D. và cộng sự (2016), "Mastering the game of Go with deep neural networks and tree search", *Nature* 529, tr. 484–489: mục 1.3 và Bài tập 01.10.
- Ouyang, L. và cộng sự (2022), "Training language models to follow instructions with human feedback", arXiv:2203.02155, §3.1 và §3.5: mục 1.3.
- Giáo trình *Học máy thống kê*, chương Học tăng cường: thuật ngữ tiếng Việt của mục 1–4.
