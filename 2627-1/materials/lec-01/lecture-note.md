# Bài 01 — Giới thiệu Học tăng cường

Ở một thế cờ Tic-tac-toe, người chơi X có bốn nước hợp lệ, còn thắng thua chỉ biết khi ván kết thúc. Câu hỏi trung tâm của chương: bài toán của Học tăng cường được mô tả bằng những thành phần nào? Chúng ta trả lời bằng năm nhóm đối tượng, dựng trên Tic-tac-toe và một robot dọn dãy bốn ô:

- tác tử, môi trường và vòng tương tác giữa chúng;
- phần thưởng và lợi tức;
- chính sách, hàm giá trị và mô hình;
- giả thuyết phần thưởng;
- các phần của học phần, mỗi phần ứng với một hệ quả của giả thuyết đó.

## Mục tiêu học tập

Sau chương này, sinh viên có thể:

1. Mô tả một bài toán ra quyết định bằng tác tử, môi trường, trạng thái, quan sát, hành động; chỉ ra ranh giới tác tử–môi trường.
2. Phân biệt phần thưởng với nhãn của học có giám sát và với dữ liệu không nhãn.
3. Viết phần thưởng của từng bước; tính lợi tức của một phiên hữu hạn bằng hệ thức truy hồi.
4. Kiểm một quy tắc chọn hành động có phải chính sách không; viết chính sách tất định dưới dạng phân phối.
5. Tính giá trị của một trạng thái dưới một chính sách bằng liệt kê; phân biệt giá trị với phần thưởng.
6. Phân biệt mô hình với hàm giá trị và chính sách; giải thích vì sao mô hình sai dẫn tới lựa chọn sai.
7. Chỉ ra tác tử, môi trường, hành động và phần thưởng của một hệ thống Học tăng cường thực tế.
8. Phát biểu giả thuyết phần thưởng; phân biệt phần thưởng đặt sai với mục tiêu giả thuyết không biểu diễn được.
9. Nối mỗi hệ quả của giả thuyết với một phần của học phần.

## Kiến thức tiên quyết

- **Biến ngẫu nhiên rời rạc và kỳ vọng.** Biến ngẫu nhiên $X$ nhận hữu hạn giá trị có kỳ vọng $\mathbb E[X]=\sum_x x\,\Pr(X=x)$. Kỳ vọng tuyến tính: $\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$ và $\mathbb E[\beta X]=\beta\,\mathbb E[X]$ với mọi hằng số $\beta$.
- **Kỳ vọng có điều kiện** (conditional expectation). Với sự kiện $\{Y=y\}$ có xác suất dương, $\mathbb E[X\mid Y=y]=\sum_x x\,\Pr(X=x\mid Y=y)$.
- **Học có giám sát** (supervised learning). Dữ liệu là $n$ cặp $(x_i,y_i)$, trong đó nhãn (label) $y_i$ là đầu ra đúng cho đầu vào $x_i$. Hàm dự đoán $f$ được chọn để làm nhỏ mất mát trung bình $\frac1n\sum_{i=1}^n\ell(f(x_i),y_i)$, trong đó $\ell$ là hàm mất mát. Các cặp được giả thiết độc lập và cùng phân phối (independent and identically distributed, i.i.d.).

**Câu hỏi ôn nhanh.**

1. Một đồng xu cân đối được tung; mặt ngửa cho $X=1$, mặt sấp cho $X=0$. Tính $\mathbb E[3X+1]$.
2. Tung đồng xu trên hai lần. Gọi $Y$ là kết quả lần đầu, $X$ là số mặt ngửa của hai lần. Tính $\mathbb E[X\mid Y=1]$.
3. Đổi thứ tự $n$ cặp $(x_i,y_i)$ thì mất mát trung bình của một hàm dự đoán $f$ có đổi không? Vì sao?

::: solution Lời giải câu hỏi ôn nhanh
1. $\mathbb E[X]=\frac12\cdot1+\frac12\cdot0=\frac12$, nên theo tính tuyến tính $\mathbb E[3X+1]=3\cdot\frac12+1=\frac52$.
2. Khi $Y=1$, $X=1+Z$ với $Z$ là kết quả lần hai, nên $\mathbb E[X\mid Y=1]=1+\frac12=\frac32$.
3. Không đổi. Mất mát trung bình là một tổng chia cho $n$, và phép cộng giao hoán.
:::

## Bảng ký hiệu

| Ký hiệu | Ý nghĩa | Miền hoặc kiểu |
|---|---|---|
| $t$ | bước quyết định; trong Tic-tac-toe, số nước X đã đi từ đầu ván | $\{0,1,2,\dots\}$ |
| $T$, $L$ | thời điểm kết thúc phiên; số hành động tối đa của một phiên | số nguyên dương, $T\le L$ |
| $S_t$, $O_t$, $A_t$ | trạng thái, quan sát, hành động ở bước $t$ | biến ngẫu nhiên |
| $\mathcal O$ | tập quan sát | tập hữu hạn |
| $\mathcal S$, $\mathcal A(s)$ | tập trạng thái; tập hành động hợp lệ ở trạng thái $s$ | tập hữu hạn; tập hữu hạn khác rỗng |
| $H_t$ | lịch sử đến bước $t$ | dãy hữu hạn |
| $R_{t+1}$, $R_{\max}$ | phần thưởng của bước $t$, tức lần chuyển từ bước $t$ sang bước $t+1$; cận của phần thưởng | số thực, $\lvert R_{t+1}\rvert\le R_{\max}$ |
| $G_t$ | lợi tức từ bước $t$ | biến ngẫu nhiên thực, $G_T=0$ |
| $\pi(a\mid s)$; $\pi(s)$ | chính sách; chính sách tất định | phân phối trên $\mathcal A(s)$; phần tử của $\mathcal A(s)$ |
| $\pi_r$ | chính sách của robot đi thẳng tới rác rồi hút | chính sách của robot |
| $\pi_u$, $\pi_w$, $\pi_d$ | ba chính sách của X: chọn đều; thắng ngay nếu được; thắng, chặn, ô nhỏ nhất | chính sách trên thế cờ |
| $\sigma$, $\hat\sigma$ | cách chơi thật của O (chọn đều); một giả thiết sai về O (ô trống nhỏ nhất) | phân phối trên các ô trống |
| $v_\pi(s)$ | giá trị của trạng thái $s$ dưới chính sách $\pi$ | $\mathbb R$ |
| $\pi\succ\pi'$ | $\pi$ tốt hơn $\pi'$ theo mục tiêu | quan hệ giữa hai chính sách |
| $p$, $q$, $p'$, $p''$ | bốn thế cờ cố định của chương | thế cờ đến lượt X đi |
| $\tilde s$ | thế cờ sau nước đi của X, đến lượt O đi | thế cờ |
| $P_w$, $P_d$, $P_l$; $(r_w,r_d,r_l)$ | xác suất thắng, hòa, thua; phần thưởng ở bước cuối khi thắng, hòa, thua | $[0,1]$; $\mathbb R^3$ |
| $\hat p$ | xác suất chuyển do mô hình của tác tử dự báo | $[0,1]$ |
| $c$ | chi phí một lần di chuyển của robot | số thực không âm |

Tên hành động và tên quan sát viết chữ đứng ($\text{phải}$, $\text{sạch}$); chữ O đứng chỉ người chơi O, còn $O_t$ nghiêng chỉ quan sát. Ký hiệu $\mathbb E_\pi$ là kỳ vọng khi tác tử theo chính sách $\pi$ và môi trường theo luật của nó. Giá trị $v_\pi$ ứng với $V^\pi$ của giáo trình *Học máy thống kê*.

## 1. Bài toán quyết định tuần tự

Trong một ván Tic-tac-toe, người chơi X đứng trước bốn ô trống và phải chọn một ô. Kết quả của nước đó phụ thuộc cả các nước sau của X lẫn cách chơi của người chơi O, mà X không biết. Bài toán của X có ba đặc điểm:

- người ra quyết định chọn liên tiếp nhiều hành động;
- mỗi hành động thay đổi tình huống của các lựa chọn sau;
- đánh giá chỉ đến sau cả chuỗi hành động.

Bài toán có ba đặc điểm đó gọi là **bài toán quyết định tuần tự** (sequential decision problem). Học tăng cường (reinforcement learning) giải bài toán quyết định tuần tự từ dữ liệu do các quyết định sinh ra.

Phân loại ảnh không có ba đặc điểm đó: mỗi ảnh được gán nhãn một lần, nhãn đúng có sẵn, và nhãn đã gán không đổi ảnh tiếp theo.

![Vòng tương tác: hành động đi từ tác tử sang môi trường; quan sát và phần thưởng đi về tác tử; trạng thái nằm trong môi trường. Trong tác tử có chính sách, giá trị, mô hình; bên dưới là dòng thời gian các phần thưởng.](img/lec-01/vong-tuong-tac-deck.svg)

Tác tử gửi hành động $A_t$; môi trường giữ trạng thái $S_t$, trả quan sát $O_t$ và phần thưởng; dòng thời gian bên dưới cộng các phần thưởng của một phiên thành lợi tức. Bên trong tác tử có chính sách để chọn hành động, giá trị để đánh giá tình huống, và mô hình là bản sao nhỏ của môi trường.

<!-- note-topic-id: lec-01-topic-01 -->
### 1.1 Ví dụ: Tic-tac-toe

Tic-tac-toe chơi theo các luật sau:

- bàn cờ $3\times3$, các ô đánh số 1 đến 9 theo hàng, từ trái sang phải và từ trên xuống dưới;
- hai người luân phiên đặt quân X và quân O vào một ô trống, mỗi lần một quân; mỗi lần đặt quân là một nước đi (move);
- ai có ba quân thẳng hàng theo hàng, cột hoặc đường chéo trước thì thắng, và ván kết thúc;
- bàn đầy mà không ai có ba quân thẳng hàng thì hòa.

Một bàn cờ có tám đường thẳng hàng: ba hàng 1–2–3, 4–5–6, 7–8–9; ba cột 1–4–7, 2–5–8, 3–6–9; hai đường chéo 1–5–9, 3–5–7.

![Bàn cờ của thế cờ p: X ở ô 3, 5; O ở ô 2, 7, 8; bốn ô trống mang số 1, 4, 6, 9.](img/lec-01/ban-co-p.svg)

Hình trên là thế cờ $p$: các ô đã có quân không mang số, bốn ô trống mang số 1, 4, 6, 9 là bốn nước X có thể đi. Trong chương, nước $a$ là nước đánh ô $a$, và ván "X 4, O 1, X 6" là ván trong đó X đánh ô 4, O đánh ô 1, rồi X đánh ô 6.

::: example Ví dụ 01.1 (Thế cờ $p$ và bốn nước)
**Dữ kiện.** Thế cờ $p$: X ở ô 3 và 5; O ở ô 2, 7 và 8; các ô 1, 4, 6, 9 trống; đến lượt X đi. Bàn có ba quân O và hai quân X, nên ván này do O đi trước. Luật chơi như trên.

**Đe dọa có sẵn.** X không có nước thắng ngay. O đe dọa đường 7–8–9: nếu đến lượt O đi mà ô 9 còn trống, O đánh ô 9 thì thắng.

**Hệ quả của từng nước.**

- X đánh ô 1: X đe dọa đường 1–5–9 ở ô 9, nhưng ô 9 vẫn trống khi đến lượt O đi.
- X đánh ô 4: X đe dọa đường 4–5–6 ở ô 6; ô 9 vẫn trống khi đến lượt O đi.
- X đánh ô 6: X đe dọa đường 3–6–9 và 4–5–6; ô 9 vẫn trống khi đến lượt O đi.
- X đánh ô 9: X chặn đường 7–8–9 và đe dọa hai đường 1–5–9 và 3–6–9, ở ô 1 và ô 6. O chỉ chặn được một ô, nên X thắng ở nước sau.

**Diễn giải.** Sau nước 9, X thắng chắc, dù không nước nào kết thúc ván ngay; sau ba nước còn lại, kết quả tùy nước của O.
:::

Để so sánh bốn nước bằng con số, ta cần biết O trả lời mỗi nước thế nào.

<!-- note-topic-id: lec-01-topic-02 -->
### 1.2 Cây trò chơi cần biết cách chơi của đối thủ

Cách làm trực tiếp là liệt kê mọi diễn biến từ $p$. **Cây trò chơi** (game tree) từ một thế cờ là cây có gốc là thế cờ đó, mỗi nút là một thế cờ, mỗi cạnh là một nước hợp lệ của người đến lượt đi, và mỗi lá là một thế cờ kết thúc ván.

![Cây trò chơi hai mức từ p: bốn nước của X, mỗi nước ba nước trả lời của O, kèm xác suất X thắng.](img/lec-01/cay-tro-choi-p.svg)

Hình trên vẽ hai mức đầu của cây từ $p$. Giả sử O chọn đều trong các ô trống, còn X đánh nước thắng ngay mỗi khi có. Sau nước 1, 4 hoặc 6, O đánh ô 9 thì thắng, và X thắng sau hai, một và hai trong ba nước trả lời (sau X 4, O 6, X hết đường thắng). Sau nước 9, mọi nước của O để lại một đường thắng cho X. Xác suất X thắng là $\tfrac23,\tfrac13,\tfrac23,1$.

Bốn con số xếp nước 9 đứng đầu như Ví dụ 01.1, nhưng cần một giả thiết về cách chơi của O.

::: remark Nhận xét 01.1 (Giới hạn của cây trò chơi khi chưa biết đối thủ)
- **Cần biết đối thủ.** Bốn xác suất trên đúng khi O chọn đều. Nếu O luôn đánh nước thắng ngay khi có, sau nước 1, 4 hoặc 6 O đánh ô 9 và thắng, nên ba xác suất đầu bằng $0$.
- **Không gian lớn.** Từ bàn trống với X đi trước, cây trò chơi có $255\,168$ ván và $5\,478$ thế cờ khác nhau. Backgammon có khoảng $10^{20}$ thế cờ (Sutton và Barto 2018, §1.5).
:::

**Câu hỏi tự kiểm tra.**

1. Ở thế cờ $p$, vì sao nước 6 tạo hai đe dọa mà xác suất thắng chỉ là $\tfrac23$ khi O chọn đều?
2. Giả sử O luôn đánh nước thắng ngay khi có, nếu không thì chọn đều, còn X đánh nước thắng ngay khi có. Xác suất X thắng sau nước 9 là bao nhiêu, và vì sao không đổi so với khi O chọn đều?

::: solution Lời giải câu hỏi tự kiểm tra
1. Sau nước 6, với xác suất $\tfrac13$ O đánh ô 9 và thắng trước khi X dùng được đe dọa nào; với xác suất $\tfrac23$ O đánh ô 1 hoặc ô 4, và X thắng ở nước sau.
2. Vẫn bằng $1$. Sau nước 9, O không có nước thắng ngay, nên O chọn đều như trước; mọi nước của O chỉ chặn được một trong hai đường 1–5–9 và 3–6–9.
:::

Cây trò chơi cho xác suất thắng của từng nước khi đã biết cách chơi của O. Để mô tả bài toán khi chưa biết cách chơi đó, chúng ta cần tách phần X điều khiển khỏi phần X chỉ nhận kết quả.

## 2. Tác tử, môi trường và tín hiệu học

Ở thế cờ $p$, X chọn một ô, O chọn một ô, và bàn cờ cho biết ván đã kết thúc hay chưa. Ngoài việc tách hai phần đó, chúng ta cần biết X nhận loại tín hiệu nào về cách mình chơi.

<!-- note-topic-id: lec-01-topic-03 -->
### 2.1 Tác tử

Ở $p$, X chọn nước trong $\{1,4,6,9\}$ và nước đó do X quyết định hoàn toàn. Nước trả lời của O thì không: X chỉ nhìn thấy nó sau khi đã đi.

::: definition Định nghĩa 01.2 (Tác tử, môi trường, vòng tương tác)
Thời gian được chia thành các bước rời rạc $t=0,1,2,\dots$.

**Tác tử** (agent) là bộ phận ra quyết định. Ở mỗi bước $t$, tác tử nhận quan sát $O_t$, thuộc một tập hữu hạn $\mathcal O$, rồi chọn một hành động (action) $A_t$ trong tập hành động hợp lệ ở bước đó.

**Môi trường** (environment) gồm mọi thứ tác tử không thay đổi tùy ý được. Sau khi nhận $A_t$, môi trường trả về một số thực $R_{t+1}$, gọi là phần thưởng (reward), và quan sát kế tiếp $O_{t+1}$.

**Vòng tương tác** (agent–environment interaction loop) là dãy luân phiên

$$
O_0,\ A_0,\ R_1,\ O_1,\ A_1,\ R_2,\ O_2,\ \dots
$$

sinh ra khi hai thao tác trên lặp lại. Dãy có thể dừng ở một bước $T$.
:::

Định nghĩa đòi ở tác tử hai điều:

- **ra quyết định:** ở mỗi bước, tác tử chọn một hành động;
- **chỉ gồm phần điều khiển được:** thứ gì tác tử không đổi tùy ý được thì thuộc môi trường.

Trong Tic-tac-toe, tác tử là người chơi X: X chọn $A_0\in\{1,4,6,9\}$ ở $p$, và không ai khác quyết định thay. Chương trình của một robot hút bụi trên dãy bốn ô cũng là tác tử, dù hành động của nó là một trong ba lệnh động cơ $\text{trái}$, $\text{phải}$, $\text{hút}$ chứ không phải nước cờ.

Người chơi O cũng chọn nước, nhưng X không điều khiển được nước của O, nên O vi phạm điều thứ hai và nằm trong môi trường. Bánh xe và cảm biến của robot cũng thuộc môi trường, vì chương trình chỉ gửi lệnh, còn bánh xe quay thế nào và cảm biến báo gì do vật lý quyết định; ranh giới tác tử–môi trường thường nằm bên trong thân robot.

Bàn cờ cũng thuộc môi trường: X đổi bàn cờ chỉ qua nước đi và theo luật, không đổi được nó theo ý mình.

Ba ô trong khối tác tử của sơ đồ ở mục 1 (chính sách, giá trị, mô hình) thuộc tác tử vì tác tử thay đổi được chúng. Trong InstructGPT, tác tử là một mô hình ngôn ngữ (language model) chọn câu trả lời cho mỗi câu lệnh.

<!-- note-topic-id: lec-01-topic-04 -->
### 2.2 Môi trường, trạng thái và quan sát

Định nghĩa 01.2 xác định môi trường bằng phần bù của tác tử; còn phải biết phản hồi của môi trường phụ thuộc vào những gì, và tác tử nhìn thấy bao nhiêu trong số đó. Người chơi X thấy cả bàn cờ; một robot có cảm biến hạn chế thì không.

![Dãy bốn ô 1 đến 4; robot ở ô 1, rác ở ô 4; dưới dãy ghi luật hành động, phần thưởng và cảm biến.](img/lec-01/robot-four-cells.svg)

::: example Ví dụ 01.2 (Robot dọn dãy bốn ô)
**Dữ kiện.**

- Dãy bốn ô đánh số 1 đến 4; robot bắt đầu ở ô 1; chỉ ô 4 có rác.
- Hành động $\text{trái}$ và $\text{phải}$ dịch robot một ô, robot đứng yên nếu đi ra ngoài dãy; $\text{hút}$ giữ nguyên vị trí và làm sạch ô đang đứng.
- Hút ở ô 4 khi còn rác cho phần thưởng $+1$ và kết thúc phiên; mọi bước khác cho $0$; phiên bị cắt sau $L=4$ hành động.
- Cảm biến chỉ báo $\text{sạch}$ hoặc $\text{bẩn}$ cho ô đang đứng, không báo vị trí.
- Robot lần lượt chọn $\text{phải}$, $\text{phải}$, $\text{phải}$, $\text{hút}$.

**Ghi từng bước.**

| $t$ | Vị trí | $O_t$ | $A_t$ | $R_{t+1}$ |
|---:|---|---|---|---:|
| $0$ | ô 1 | $\text{sạch}$ | $\text{phải}$ | $0$ |
| $1$ | ô 2 | $\text{sạch}$ | $\text{phải}$ | $0$ |
| $2$ | ô 3 | $\text{sạch}$ | $\text{phải}$ | $0$ |
| $3$ | ô 4 | $\text{bẩn}$ | $\text{hút}$ | $1$ |

Phiên kết thúc ở $T=4$. Ở ô 1, ô 2 và ô 3 robot nhận cùng quan sát $\text{sạch}$, dù số lần $\text{phải}$ còn cần để tới rác lần lượt là ba, hai và một.
:::

Robot chỉ phân biệt được ba vị trí đó qua những gì nó đã làm và đã thấy từ đầu phiên, nên cần tách cấu hình của môi trường khỏi phần tác tử nhìn thấy.

::: definition Định nghĩa 01.3 (Trạng thái, quan sát, lịch sử)
**Luật của môi trường** (environment dynamics), gọi tắt là **động lực**, là quy tắc, có thể ngẫu nhiên, cho biết phần thưởng và cấu hình kế tiếp của môi trường khi biết cấu hình hiện tại và hành động.

**Trạng thái** (state) của môi trường tại bước $t$ là biến ngẫu nhiên $S_t$ nhận giá trị trong một tập hữu hạn $\mathcal S$. Giá trị của $S_t$ mô tả cấu hình của môi trường mà luật của môi trường dùng tới: biết $S_t$ và $A_t$ thì xác định được phân phối của phần thưởng $R_{t+1}$ và trạng thái $S_{t+1}$, không cần phần còn lại của lịch sử.

**Quan sát** (observation) $O_t\in\mathcal O$ là phần thông tin về môi trường mà tác tử nhận ở bước $t$; $O_t$ là một hàm, có thể ngẫu nhiên, của $S_t$. Khi $O_t=S_t$ ở mọi bước, ta nói tác tử quan sát đầy đủ (fully observable).

**Lịch sử** (history) đến bước $t$ là dãy

$$
H_t=(O_0,A_0,R_1,O_1,\dots,A_{t-1},R_t,O_t),\qquad H_0=(O_0),
$$

gồm mọi quan sát, hành động và phần thưởng từ đầu phiên tới bước $t$.

**Tập hành động hợp lệ** $\mathcal A(s)$ là tập hữu hạn khác rỗng các hành động được phép ở trạng thái $s$, và $A_t\in\mathcal A(S_t)$. Trong các ví dụ của chương, hoặc $\mathcal A(s)$ không phụ thuộc $s$, hoặc tác tử quan sát đầy đủ, nên tác tử luôn biết tập này.
:::

Một thành phần thuộc môi trường khi thỏa cả hai điều sau:

- **nằm ngoài tác tử:** tác tử không đổi tùy ý được nó;
- **trả phản hồi theo luật:** từ trạng thái và hành động, luật của môi trường cho phần thưởng và trạng thái kế tiếp.

Trong Tic-tac-toe, khi O chọn nước chỉ theo thế cờ hiện tại, trạng thái là thế cờ khi đến lượt X đi, tác tử quan sát đầy đủ, và $\mathcal A(p)=\{1,4,6,9\}$ là tập các ô trống. Luật này ngẫu nhiên, vì nước trả lời của O ngẫu nhiên.

Phiên của robot bị cắt sau $L$ hành động, nên luật của môi trường dùng cả số bước $t$. Trạng thái là bộ ba (vị trí, tình trạng ô 4, $t$) trong $\{1,2,3,4\}\times\{\text{còn rác},\text{hết rác}\}\times\{0,\dots,L\}$, chẳng hạn $S_0=(1,\text{còn rác},0)$; biết $t$ thì biết số hành động còn lại $L-t$. Quan sát $O_t=\text{bẩn}$ khi và chỉ khi robot ở ô 4 và ô 4 còn rác. Luật này tất định và robot chỉ quan sát một phần, trái với Tic-tac-toe ở cả hai điểm, mà môi trường vẫn thỏa hai điều trên.

Luật là tất định khi $(S_{t+1},R_{t+1})$ là một hàm của $(S_t,A_t)$, và ngẫu nhiên khi $(S_t,A_t)$ chỉ xác định phân phối của cặp đó. Bảng sau ghép tính chất này với mức quan sát.

| | Luật tất định | Luật ngẫu nhiên |
|---|---|---|
| **Quan sát đầy đủ** | robot thấy vị trí, tình trạng ô 4 và số bước $t$ | Tic-tac-toe khi O chọn đều |
| **Quan sát một phần** | robot chỉ thấy ô đang đứng | robot chỉ thấy ô đang đứng, và bánh xe đôi khi trượt |

Cuốn sổ trong đó X ghi xác suất thắng ước lượng cho từng thế cờ không thuộc môi trường: X tự viết và tự sửa nó, nên nó không nằm ngoài tác tử.

::: example Ví dụ 01.3 (Dãy tương tác của ván X 4, O 1, X 6)
**Dữ kiện.** Thế cờ $p$: X ở ô 3, 5; O ở ô 2, 7, 8; đến lượt X đi. Phần thưởng của X là $1$ ở bước X thắng và $0$ ở mọi bước khác. X đánh ô 4; O trả lời ô 1, cho thế cờ $q$ (X ở ô 3, 4, 5; O ở ô 1, 2, 7, 8; trống ô 6, 9); X đánh ô 6 và thắng bằng hàng 4–5–6.

**Ghi từng bước.**

| $t$ | $O_t$ | $A_t$ | Phản hồi của môi trường | $R_{t+1}$ |
|---:|---|---:|---|---:|
| $0$ | $p$ | $4$ | O đánh ô 1, ván chưa kết thúc, $O_1=q$ | $0$ |
| $1$ | $q$ | $6$ | X có hàng 4–5–6, ván kết thúc | $1$ |

Ván kết thúc ở $T=2$, và dãy tương tác là $O_0=p$, $A_0=4$, $R_1=0$, $O_1=q$, $A_1=6$, $R_2=1$. Lịch sử sau bước đầu là $H_1=(p,4,0,q)$.

**Diễn giải.** Nước O đánh ô 1 không có chỉ số riêng: nó nằm bên trong phản hồi của môi trường, giữa bước $0$ và bước $1$.
:::

::: remark Nhận xét 01.4 (Trạng thái khác quan sát)
Robot không thực hiện được quy tắc "ở ô 3 thì sang phải", vì ba trạng thái ở ô 1, 2, 3 cho cùng quan sát $\text{sạch}$; quy tắc "thấy $\text{sạch}$ thì sang phải, thấy $\text{bẩn}$ thì hút" thì thực hiện được.
:::

Môi trường không phải phần tác tử chưa biết. X biết luật chơi mà luật vẫn thuộc môi trường, vì X không đổi được luật. Ranh giới là giới hạn của quyền điều khiển, không phải của hiểu biết.

Trong TD-Gammon, môi trường gồm bàn cờ, xúc xắc và đối thủ; xúc xắc và đối thủ làm luật của môi trường ngẫu nhiên.

::: exercise Bài tập 01.1 (Trạng thái và quan sát của robot dọn dãy bốn ô)
Robot dọn dãy bốn ô theo luật của Ví dụ 01.2, nhưng bắt đầu ở ô 3.

- (a) Viết $S_0$, $O_0$ và tập hành động hợp lệ.
- (b) Robot chọn $A_0=\text{phải}$. Viết $R_1$, $S_1$, $O_1$ và lịch sử $H_1$.
- (c) Liệt kê mọi trạng thái ở bước $0$ cho cùng quan sát với $S_0$, và nêu số lần $\text{phải}$ mỗi trạng thái cần để tới rác.
:::

::: hint
Trạng thái là bộ ba (vị trí, tình trạng ô 4, $t$). Quan sát chỉ phụ thuộc ô robot đang đứng.
:::

::: solution
**Câu (a).** $S_0=(3,\text{còn rác},0)$, $O_0=\text{sạch}$ vì ô 3 sạch, và tập hành động hợp lệ là $\{\text{trái},\text{phải},\text{hút}\}$.

**Câu (b).** Sang phải từ ô 3 đưa robot tới ô 4, chưa hút nên $R_1=0$ và phiên chưa kết thúc. Do đó $S_1=(4,\text{còn rác},1)$, $O_1=\text{bẩn}$, và $H_1=(\text{sạch},\text{phải},0,\text{bẩn})$.

**Câu (c).** Ở bước $0$, quan sát $\text{sạch}$ xuất hiện khi robot đứng ở ô 1, 2 hoặc 3 lúc ô 4 còn rác: các trạng thái $(1,\text{còn rác},0)$, $(2,\text{còn rác},0)$, $(3,\text{còn rác},0)$, cần lần lượt ba, hai và một lần $\text{phải}$. Vì $H_0=(\text{sạch})$, robot không biết mình cần bao nhiêu lần $\text{phải}$.
:::

<!-- note-topic-id: lec-01-topic-05 -->
### 2.3 Tín hiệu học

Từ thế cờ $p$, nước 1 nhận $R_1=0$ trong ván thua X 1, O 9; nước 4 cũng nhận $R_1=0$ trong ván thắng X 4, O 1, X 6. Một nhãn của học có giám sát sẽ nói "nước đúng ở $p$ là ô 9"; phần thưởng $0$ không phân biệt hai nước và không chỉ ra nước đúng.

![Ba dạng tín hiệu học: cặp đầu vào và nhãn đúng; dữ liệu không nhãn; hành động và phần thưởng có thể đến trễ.](img/lec-01/learning-signals.svg)

Dạng thứ nhất của hình cho đầu ra đúng, dạng thứ hai không cho đầu ra nào, dạng thứ ba chỉ cho một con số về hành động đã chọn.

::: definition Định nghĩa 01.5 (Ba dạng tín hiệu học)
**Tín hiệu học** là thông tin người học nhận về đầu ra hay hành động của mình. Ba dạng học sau khác nhau ở tín hiệu đó.

**Học có giám sát** là bài toán học từ tập dữ liệu $\{(x_i,y_i)\}_{i=1}^n$ cho trước, trong đó nhãn $y_i$ là đầu ra đúng cho đầu vào $x_i$; hàm dự đoán được chọn để làm nhỏ mất mát so với nhãn.

**Học không giám sát** (unsupervised learning) là bài toán học từ tập dữ liệu $\{x_i\}_{i=1}^n$ cho trước, không có nhãn. Mục tiêu là tìm cấu trúc trong dữ liệu, chẳng hạn chia các $x_i$ thành cụm theo độ tương tự.

**Học tăng cường** là bài toán học từ dãy tương tác $O_0,A_0,R_1,O_1,A_1,R_2,\dots$ (Định nghĩa 01.2), trong đó các hành động do tác tử chọn và tín hiệu là phần thưởng $R_{t+1}\in\mathbb R$. Mục tiêu là chọn hành động để làm lớn kỳ vọng của tổng phần thưởng từ thời điểm chọn trở đi.
:::

Tín hiệu học của Học tăng cường, phần thưởng, khác hai dạng kia ở hai điểm:

- **đánh giá hành động đã chọn:** con số đến sau hành động tác tử thật sự thực hiện;
- **không chỉ ra hành động đúng:** con số không nói hành động khác tốt hơn hay kém hơn.

Câu "nước đúng ở $p$ là ô 9" là một nhãn: nó cho đầu ra đúng ứng với $p$, bất kể X vừa đánh ô nào. Hai con số $R_1=0$ của nước 1 và nước 4 là phần thưởng, gắn với nước X đã đánh, dù một nước thuộc ván thua và một nước thuộc ván thắng. Một tập ván của kiện tướng ghi các cặp (thế cờ, nước đi) là một tập nhãn, vì nước trong mỗi cặp không phải nước tác tử đã chọn.

Phần thưởng là phản hồi đánh giá (evaluative feedback), phụ thuộc hoàn toàn vào hành động đã chọn; nhãn là phản hồi chỉ dẫn (instructive feedback), không phụ thuộc. Vì vậy tác tử chỉ biết một hành động khác có tốt hơn không sau khi thử nó; cách học này gọi là thử và sai (trial-and-error).

::: remark Nhận xét 01.6 (Bốn khác biệt của Học tăng cường)
Trên các ván từ thế cờ $p$, Học tăng cường khác hai dạng học còn lại ở bốn điểm:

- **Chỉ có phần thưởng**, không có nhãn.
- **Phản hồi bị trễ** (delayed reward). Trong ván X 4, O 1, X 6, phần thưởng $1$ đến ở bước thứ hai.
- **Dữ liệu không độc lập, thứ tự có vai trò.** X đánh ô 4 ở $p$ thì $O_1$ chắc chắn có quân X ở ô 4; dãy đảo thứ tự $(q,6)$, $(p,4)$ không thể xảy ra.
- **Hành động quyết định dữ liệu về sau.** X luôn đánh ô 1 ở $p$ thì không bao giờ thấy $q$.

Vì vậy các cặp (quan sát, hành động) không phải mẫu i.i.d., và phân phối của dữ liệu đổi khi cách chọn hành động đổi.
:::

Thiếu nhãn chưa làm một bài toán thành học không giám sát. Học tăng cường cũng không cần ví dụ về hành vi đúng, nhưng có phần thưởng: học không giám sát tìm cấu trúc ẩn trong dữ liệu có sẵn, còn Học tăng cường làm lớn tổng phần thưởng trên dữ liệu do hành động của nó sinh ra.

Hai dạng tín hiệu có thể dùng nối tiếp: AlphaGo, chương trình chơi cờ vây, trước hết học có giám sát để bắt chước nước đi của người, rồi học tăng cường qua tự chơi (self-play) với phần thưởng $\pm1$ ở cuối ván (Silver và cộng sự 2016).

::: exercise Bài tập 01.2 (Nhận dạng tín hiệu học)
Xếp mỗi tình huống sau vào một trong ba dạng của Định nghĩa 01.5, và nêu tín hiệu học trong tình huống đó.

- (a) $1\,000$ ảnh ô sàn, mỗi ảnh được người gán nhãn $\text{sạch}$ hoặc $\text{bẩn}$; cần dự đoán nhãn của ảnh mới.
- (b) $1\,000$ ảnh ô sàn không có nhãn; cần chia ảnh thành các nhóm giống nhau.
- (c) Người chơi X chơi Tic-tac-toe với một đối thủ chưa biết; sau mỗi nước, X nhận thế cờ mới và phần thưởng $1$ nếu vừa thắng, $0$ nếu không.
- (d) Một sinh viên chỉ biết điểm tổng kết ở cuối học kỳ, sau khi đã chọn cách học trong suốt học kỳ.
:::

::: hint
Dữ liệu có sẵn trước hay do người học sinh ra? Tín hiệu có cho biết đầu ra đúng không?
:::

::: solution
**Câu (a).** Học có giám sát. Tín hiệu là nhãn $\text{sạch}$ hoặc $\text{bẩn}$ của từng ảnh, cho biết đầu ra đúng.

**Câu (b).** Học không giám sát. Không có nhãn; tiêu chí là độ giống nhau giữa các ảnh trong cùng nhóm.

**Câu (c).** Học tăng cường. Tín hiệu là dãy phần thưởng của ván; các thế cờ X gặp do các nước của X sinh ra.

**Câu (d).** Học tăng cường. Tín hiệu là điểm tổng kết, một số đánh giá đến sau cả chuỗi lựa chọn.
:::

**Câu hỏi tự kiểm tra.**

1. Trong Tic-tac-toe, người chơi O là một phần của tác tử hay của môi trường? Nếu O thắng ngay sau nước $A_t$ của X, kết quả đó được ghi ở đại lượng nào?
2. Cảm biến $\text{sạch}$/$\text{bẩn}$ của robot dọn dãy bốn ô thuộc tác tử hay môi trường? Nêu thuộc tính quyết định.
3. Một bảng ghi nước của kiện tướng ở mỗi thế cờ, kèm kết quả ván kiện tướng đã chơi, là nhãn hay phần thưởng đối với X? Vì sao?

::: solution Lời giải câu hỏi tự kiểm tra
1. Của môi trường, vì X không chọn nước của O. Nếu O thắng ngay sau $A_t$, kết quả được ghi bằng phần thưởng $R_{t+1}$ của bước $t$ cùng việc ván kết thúc.
2. Môi trường. Chương trình của robot không đổi tùy ý được điều cảm biến báo, nên cảm biến trái điều "chỉ gồm phần điều khiển được" của tác tử; cái tác tử nhận là quan sát $O_t$ do cảm biến tạo ra.
3. Nhãn. Nước trong bảng là nước của kiện tướng, không phải nước X đã chọn; kết quả ván đánh giá cách chơi của kiện tướng, không đánh giá hành động của X.
:::

Nước 4 của ván thắng nhận phần thưởng $0$: phần thưởng một bước chưa đo được kết quả của cả phần ván sau một nước.

## 3. Phần thưởng và lợi tức

Định nghĩa 01.2 đã đặt tên phần thưởng $R_{t+1}$; còn phải nêu nó là số thế nào, và cần thêm một con số cho cả phần ván sau mỗi nước. Từ thế cờ $p$, xét hai ván: ván thua X 1, O 9 và ván thắng X 4, O 1, X 6.

<!-- note-topic-id: lec-01-topic-06 -->
### 3.1 Phần thưởng

Sau mỗi nước của X và nước trả lời của O, môi trường chấm bước vừa xảy ra bằng một số. Trong chương, X nhận $1$ khi thắng, $0$ khi hòa, $0$ khi thua ở bước cuối, viết gọn là mã hóa $(1,0,0)$, và mọi bước khác nhận $0$.

![Hai ván từ p: ván thắng X 4, O 1, X 6 với R 1 bằng 0, R 2 bằng 1; ván thua X 1, O 9 với R 1 bằng 0.](img/lec-01/delayed-reward.svg)

Mỗi mũi tên của hình là một bước. Ở ván thắng, chỉ bước cuối có phần thưởng khác $0$, dù nước 4 đã mở hàng 4–5–6; ở ván thua, bước duy nhất có phần thưởng $0$.

::: definition Định nghĩa 01.7 (Phần thưởng, phiên, thời điểm kết thúc)
**Phần thưởng** $R_{t+1}\in\mathbb R$ là số thực môi trường trả sau hành động $A_t$; nó đánh giá bước $t$, tức lần chuyển (transition) từ bước $t$ sang bước $t+1$. Phần thưởng bị chặn: $\lvert R_{t+1}\rvert\le R_{\max}$ với một hằng số $R_{\max}$.

**Phiên** (episode) là một dãy tương tác từ bước $0$ tới một bước kết thúc. Phiên kết thúc khi xảy ra một sự kiện kết thúc do luật của môi trường quy định, như ván cờ có kết quả hay robot hút được rác, hoặc khi đã thực hiện $L$ hành động, gọi là cắt phiên (truncation). Trong Tic-tac-toe, một ván là một phiên.

**Thời điểm kết thúc** (terminal time) $T$ là số hành động đã thực hiện khi phiên dừng. $T$ là biến ngẫu nhiên nhận giá trị nguyên dương với $T\le L$; sau bước $T$ không còn hành động hay phần thưởng nào. Khi phiên dừng do sự kiện kết thúc, $S_T$ gọi là trạng thái kết thúc (terminal state).
:::

Định nghĩa đòi ở phần thưởng ba điều:

- **một số thực;**
- **mỗi bước một số:** $R_{t+1}$ gắn với đúng một bước, lần chuyển từ bước $t$ sang bước $t+1$;
- **do bài toán quy định:** luật của môi trường tính nó, tác tử không đổi được.

Ván X 4, O 1, X 6 cho $(R_1,R_2)=(0,1)$ và $T=2$; ván X 1, O 9 cho $R_1=0$ và $T=1$. Robot dọn dãy bốn ô có thể nhận $-0{,}1$ cho mỗi lần di chuyển và $+1$ khi hút được rác; cách đặt có phần thưởng âm này vẫn thỏa Định nghĩa 01.7.

Tác tử không đổi được phần thưởng, nhưng người đặt bài toán có thể đổi cách tính nó. Để tác tử học nhanh hơn, người đặt bài toán có thể thưởng thêm cho những bước tiến gần đích, và việc thêm phần thưởng như vậy được gọi là định hình phần thưởng (reward shaping). Với cách đặt của robot ở trên, thưởng thêm $+0{,}1$ mỗi lần robot sang phải về phía rác làm mỗi bước tiến về ô 4 nhận $-0{,}1+0{,}1=0$ thay vì $-0{,}1$. Khoản thưởng thêm cũng có thể khiến hành vi tốt nhất thay đổi, nên phải được chọn cẩn thận (Sutton và Barto 2018, §17.4).

Câu "nước đúng là ô 9" không phải một số, nên không phải phần thưởng. Điểm tổng kết của cả ván, ghi một lần mà không gắn với bước nào, vi phạm điều "mỗi bước một số"; muốn dùng nó, ta phải gán nó vào một bước, như mã hóa $(1,0,0)$ gán kết quả vào bước cuối.

Như Định nghĩa 01.5, phần thưởng đánh giá bước vừa xảy ra, không chỉ ra hành động nào tốt hơn. Trong Tic-tac-toe, mọi bước trước bước cuối có phần thưởng $0$: hậu quả của một nước chỉ hiện ra muộn, nên ta nói phần thưởng bị trễ.

Lần ngược từ phần thưởng cuối ván về các nước trước nó, như nước 4 của ván thắng X 4, O 1, X 6, để biết nước nào góp phần là bài toán gán công (credit assignment).

Trong DQN, hệ thống học chơi trò chơi Atari, phần thưởng là thay đổi điểm số giữa hai bước.

<!-- note-topic-id: lec-01-topic-07 -->
### 3.2 Lợi tức và hệ thức truy hồi

Cộng các phần thưởng về sau thì phân biệt được nước 1 với nước 4.

::: example Ví dụ 01.4 (Phần thưởng và lợi tức của hai ván từ $p$)
**Dữ kiện.** Thế cờ $p$; phần thưởng của X theo mã hóa $(1,0,0)$. Ván thua: X 1, O 9 (O thắng đường 7–8–9), $R_1=0$, $T=1$. Ván thắng: X 4, O 1, X 6 (X thắng hàng 4–5–6), $(R_1,R_2)=(0,1)$, $T=2$.

**Tổng các phần thưởng từ sau bước $t$.**

| Ván | $t=0$ | $t=1$ | $t=2$ |
|---|---|---|---|
| thua | $R_1=0$ | tổng rỗng, $0$ | — |
| thắng | $R_1+R_2=0+1=1$ | $R_2=1$ | tổng rỗng, $0$ |
:::

::: definition Định nghĩa 01.8 (Lợi tức)
Với một phiên kết thúc tại $T$, lợi tức (return) từ bước $t$, với $t=0,1,\dots,T$, là tổng các phần thưởng đến sau bước $t$:

$$
G_t=\sum_{k=t+1}^{T}R_k=R_{t+1}+R_{t+2}+\dots+R_T .\tag{3.1}
$$

Tại $t=T$, tổng không có số hạng nào, nên $G_T=0$.
:::

Lợi tức được xác định bởi hai điều:

- **gồm mọi phần thưởng sau bước $t$**, tới hết phiên, mỗi phần thưởng trọng số $1$;
- **tính trên một phiên cụ thể:** mỗi phiên cho một dãy $G_0,\dots,G_T$.

Ở ván thắng của Ví dụ 01.4, $G_0=G_1=1$ và $G_2=0$; ở ván thua, $G_0=G_1=0$. Phần thưởng $R_{t+1}$ đứng riêng không phải lợi tức khi phiên chưa kết thúc ở bước $t+1$: ở ván thắng, $R_1=0$ còn $G_0=1$. Tổng $R_1+\dots+R_t$ cũng không phải lợi tức: nó đo các phần thưởng trước bước $t$, không đo hậu quả của $A_t$.

Trong Ví dụ 01.4, mỗi tổng bằng phần thưởng kế tiếp cộng tổng ở bước sau: ở ván thắng, $1=0+1$ và $1=1+0$. Hệ thức này đúng cho mọi phiên hữu hạn.

::: proposition Mệnh đề 01.9 (Hệ thức truy hồi của lợi tức)
**Giả thiết.** Một phiên kết thúc tại $T$ hữu hạn, với các phần thưởng $R_1,\dots,R_T$ và lợi tức $G_t$ cho bởi (3.1).

**Kết luận.** Với mọi $t=0,1,\dots,T-1$,

$$
G_t=R_{t+1}+G_{t+1},\qquad G_T=0 .\tag{3.2}
$$

Hệ thức đúng trên từng phiên cụ thể, với mọi giá trị của phần thưởng, mọi cách chọn hành động và mọi luật của môi trường.
:::

::: proof Chứng minh Mệnh đề 01.9
Với $t\le T-1$, tổng (3.1) có ít nhất số hạng $R_{t+1}$; tách số hạng này ra khỏi tổng:

$$
\begin{aligned}
G_t&=\sum_{k=t+1}^{T}R_k &&\text{(3.1)}\\
&=R_{t+1}+\sum_{k=t+2}^{T}R_k &&k=t+1\\
&=R_{t+1}+G_{t+1} &&\text{(3.1)},\ t\to t+1.
\end{aligned}
$$

Khi $t=T-1$, tổng ở dòng thứ hai là tổng rỗng, bằng $0=G_T$, nên đẳng thức vẫn đúng. $\square$
:::

Hệ thức (3.2) tính mọi $G_t$ của một phiên đã ghi bằng cách đi ngược từ $G_T=0$. Trong ví dụ sau, phần thưởng khác $0$ ở nhiều bước.

::: example Ví dụ 01.5 (Tính lợi tức ngược khi di chuyển có chi phí)
**Dữ kiện.** Robot dọn dãy bốn ô bắt đầu ở ô 1, chỉ ô 4 có rác, phiên bị cắt sau $L=4$ hành động. Với chi phí di chuyển $c=0{,}1$, phần thưởng là $-c$ cho mỗi lần $\text{trái}$ hoặc $\text{phải}$, $0$ cho lần hút ở ô sạch, $+1$ cho lần hút rác ở ô 4; hút được rác thì phiên kết thúc. Robot chọn $\text{phải},\text{phải},\text{phải},\text{hút}$.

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

Ví dụ 01.5 có phần thưởng khác $0$ ở cả bốn bước, Ví dụ 01.4 chỉ ở bước cuối, và (3.1) tính cả hai như nhau. Vì $\lvert R_{t+1}\rvert\le R_{\max}$ và phiên có nhiều nhất $L$ bước, mọi lợi tức thỏa $\lvert G_t\rvert\le LR_{\max}$; với robot, $\lvert G_0\rvert\le4\cdot1=4$, và $G_0=0{,}7$ nằm trong cận đó. Cùng nước 4 ở $p$, ván có thể cho $G_0=1$ hoặc $G_0=0$, vì nước của O ngẫu nhiên. Trong TD-Gammon, lợi tức từ đầu ván bằng $1$ ở ván thắng và $0$ ở ván còn lại.

Cận trên cần $L$ hữu hạn. Nếu robot dọn dãy bốn ô có chi phí $c=0{,}1$ không bị cắt phiên và ở ô 1 luôn chọn $\text{trái}$, robot đứng yên ở mép trái, phiên không kết thúc, và tổng $n$ phần thưởng đầu bằng $-0{,}1\,n$, giảm không chặn khi $n$ tăng.

::: exercise Bài tập 01.3 (Lợi tức trên dãy bốn ô có ghế)
Robot dọn dãy bốn ô bắt đầu ở ô 1, chỉ ô 4 có rác. Cách đặt phần thưởng có thêm $-1$ cho bước robot va vào một chiếc ghế; va ghế không cản robot sang ô kế tiếp. Trong một phiên, robot nhận dãy phần thưởng $(R_1,R_2,R_3,R_4)=(0,-1,0,1)$ và phiên kết thúc ở $T=4$.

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

::: exercise Bài tập 01.4 (Lợi tức tích lũy)
Một phiên kết thúc tại $T$ hữu hạn với các phần thưởng $R_1,\dots,R_T$; lợi tức $G_t$ cho bởi (3.1).

Chứng minh $G_0=\sum_{k=1}^{t}R_k+G_t$ với mọi $t=0,1,\dots,T$, trong đó tổng rỗng bằng $0$.
:::

::: hint
Tách tổng $\sum_{k=1}^{T}$ tại chỉ số $t$.
:::

::: solution
Theo (3.1), $G_0=\sum_{k=1}^{T}R_k$. Với $0\le t\le T$, tách tổng tại $t$:

$$
\begin{aligned}
G_0&=\sum_{k=1}^{T}R_k\\
&=\sum_{k=1}^{t}R_k+\sum_{k=t+1}^{T}R_k\\
&=\sum_{k=1}^{t}R_k+G_t.
\end{aligned}
$$

Đẳng thức cuối là (3.1) tại bước $t$. Khi $t=0$, tổng thứ nhất rỗng; khi $t=T$, tổng thứ hai rỗng và $G_T=0$. $\square$
:::

<!-- note-topic-id: lec-01-topic-08 -->
### 3.3 Bài toán Tic-tac-toe

Các định nghĩa từ đầu chương ghép lại thành một phát biểu đầy đủ của bài toán chọn nước.

::: definition Định nghĩa 01.10 (Bài toán Tic-tac-toe)
**Tác tử** là người chơi X. **Môi trường** gồm bàn cờ, luật chơi và người chơi O. Thế cờ ngay sau nước của X, đến lượt O đi, gọi là **thế cờ sau nước đi** (afterstate), ký hiệu $\tilde s$. Người chơi O chọn nước theo một quy tắc ngẫu nhiên cố định $\sigma(\cdot\mid\tilde s)$, một phân phối trên các ô trống của $\tilde s$; trong các ví dụ của chương, $\sigma$ chọn đều trong các ô trống.

**Bước** $t=0,1,2,\dots$ đếm số nước X đã đi từ đầu ván. Nước của O nằm giữa bước $t$ và bước $t+1$.

**Trạng thái** $S_t$ là thế cờ khi đến lượt X đi, hoặc thế cờ kết thúc ván (X thắng, O thắng, hòa), một phần tử của $\{\mathrm X,\mathrm O,\text{trống}\}^9$. Các thế cờ kết thúc là trạng thái kết thúc (Định nghĩa 01.7). Tác tử quan sát đầy đủ: $O_t=S_t$.

**Hành động.** $\mathcal A(s)$, với $s$ chưa kết thúc, là tập các ô trống của $s$, và $A_t\in\mathcal A(S_t)$.

**Luật một bước.** Từ $S_t$ và $A_t$:

1. đặt quân X vào ô $A_t$;
2. nếu X có ba quân thẳng hàng: $R_{t+1}=1$ và ván kết thúc;
3. nếu không và bàn đầy: $R_{t+1}=0$ và ván kết thúc với kết quả hòa;
4. nếu không, O chọn một ô trống của thế cờ sau nước đi theo $\sigma$; nếu O có ba quân thẳng hàng hoặc bàn đầy: $R_{t+1}=0$ và ván kết thúc; còn lại: $R_{t+1}=0$ và $S_{t+1}$ là thế cờ mới, đến lượt X đi.

X đi nhiều nhất $5$ nước trong một ván, nên $L=5$.
:::

Định nghĩa 01.10 là trường hợp riêng của Định nghĩa 01.2, 01.3 và 01.7, với người chơi O nằm trong môi trường và quan sát đầy đủ.

**Câu hỏi tự kiểm tra.**

1. Người thiết kế thưởng $+0{,}5$ cho mỗi nước của X tạo hai đe dọa. Con số đó có là phần thưởng theo Định nghĩa 01.7 không? Vì sao?
2. Trong Ví dụ 01.5, chi phí di chuyển tăng lên $c=0{,}2$. Tính $G_2$ và $G_0$. Với chi phí $c$ nào thì $G_0=0$?
3. Trên ván thắng X 4, O 1, X 6, đại lượng $R_1+R_2$ tính ở bước $t=2$ có phải lợi tức $G_2$ không? Nêu thuộc tính quyết định.

::: solution Lời giải câu hỏi tự kiểm tra
1. Có: đó là một số thực, gắn với đúng một bước, do bài toán quy định. Nó có dẫn X tới mục tiêu thắng ván hay không là một câu hỏi khác.
2. Theo (3.2) từ $G_4=0$: $G_3=1$, $G_2=-0{,}2+1=0{,}8$, $G_1=0{,}6$, $G_0=-0{,}2+0{,}6=0{,}4$; cộng trực tiếp cũng cho $G_0=3\cdot(-0{,}2)+1=0{,}4$. Tổng quát $G_0=1-3c$, nên $G_0=0$ khi $c=\tfrac13$.
3. Không. $R_1+R_2=1$ là tổng các phần thưởng trước bước $2$, trái điều "gồm mọi phần thưởng sau bước $t$"; lợi tức đúng là $G_2=0$, vì ván đã kết thúc ở $T=2$.
:::

Lợi tức là con số của một ván cụ thể, còn X phải chọn nước trước khi ván diễn ra và trước khi biết O trả lời ra sao.

## 4. Chính sách, hàm giá trị và mô hình

Ở thế cờ $q$, X phải chọn một trong hai ô trống, và muốn biết $q$ tốt đến đâu trước khi chọn. Ba đối tượng sau đáp ứng hai nhu cầu đó và nối chúng với lợi tức:

- quy tắc chọn nước ở mọi thế cờ;
- con số đánh giá một thế cờ khi quy tắc chọn nước đã cố định;
- bản dự báo môi trường mà phép đánh giá cần dùng trước khi ván diễn ra.

<!-- note-topic-id: lec-01-topic-09 -->
### 4.1 Chính sách

Ở $q$, ô 6 hoàn thành hàng 4–5–6, còn ô 9 chặn đường 7–8–9 của O nhưng không thắng ngay. Một cách chơi của X phải cho biết X đánh ô nào ở $q$ và ở mọi thế cờ khác X có thể gặp: nhận thế cờ, trả về một nước, có thể kèm một lần tung đồng xu.

::: example Ví dụ 01.6 (Ba quy tắc chọn nước ở $q$)
**Dữ kiện.** Thế cờ $q$: X ở ô 3, 4, 5; O ở ô 1, 2, 7, 8; các ô 6, 9 trống; đến lượt X đi. Ba quy tắc chọn nước, xác định ở mọi thế cờ đến lượt X đi:

- $\pi_u$: chọn đều trong các ô trống;
- $\pi_w$: nếu có nước làm X thắng ngay thì chọn đều giữa các nước như vậy; nếu không có thì chọn đều trong các ô trống;
- $\pi_d$: nếu có nước làm X thắng ngay thì đánh nước đó; nếu không, mà O có một ô để thắng ở nước sau, thì đánh ô đó để chặn; nếu không nữa thì đánh ô trống số nhỏ nhất; khi nhiều ô cùng thỏa một quy tắc, chọn ô số nhỏ nhất.

**Ở $q$.** Ô 6 là nước thắng duy nhất. Quy tắc $\pi_u$ chọn ô 6 và ô 9, mỗi ô với xác suất $\tfrac12$; $\pi_w$ và $\pi_d$ chọn ô 6 với xác suất $1$.

**Ở $p$.** Không có nước thắng ngay, và O đe dọa ô 9. Quy tắc $\pi_u$ và $\pi_w$ chọn mỗi ô trong $\{1,4,6,9\}$ với xác suất $\tfrac14$; $\pi_d$ chặn ô 9.
:::

::: definition Định nghĩa 01.11 (Chính sách)
**Chính sách** (policy) là một quy tắc $\pi$ gán cho mỗi trạng thái chưa kết thúc $s\in\mathcal S$ một phân phối xác suất $\pi(\cdot\mid s)$ trên tập hành động hợp lệ $\mathcal A(s)$:

$$
\pi(a\mid s)\ge0\ \ \forall a\in\mathcal A(s),\qquad \sum_{a\in\mathcal A(s)}\pi(a\mid s)=1 .
$$

Tác tử theo chính sách $\pi$ nếu ở mỗi bước $t$, khi $S_t=s$, nó chọn $A_t=a$ với xác suất $\pi(a\mid s)$, độc lập với mọi lựa chọn khác khi đã biết $s$. Dạng tổng quát này còn gọi là chính sách ngẫu nhiên (stochastic policy).
:::

Định nghĩa đòi ở chính sách ba điều:

- **xác định từ trạng thái, ở mọi trạng thái chưa kết thúc;**
- **chỉ đặt xác suất lên hành động hợp lệ;**
- **không âm và tổng bằng $1$** ở mỗi trạng thái.

Cả ba quy tắc của Ví dụ 01.6 là chính sách. Ở $q$, $\pi_u(6\mid q)=\pi_u(9\mid q)=\tfrac12$ và $\pi_w(6\mid q)=1$, $\pi_w(9\mid q)=0$; cả hai bảng chỉ dùng ô 6 và ô 9, không âm, tổng bằng $1$. $\pi_w$ dồn hết xác suất ở $q$ vào một nước mà vẫn là chính sách.

Bốn quy tắc sau không phải chính sách:

- "ở $q$ đánh ô 5": ô 5 đã có quân X, nên nước đó không hợp lệ;
- "ở $q$, ô 6 xác suất $\tfrac12$, ô 9 xác suất $\tfrac13$": tổng $\tfrac56$, vi phạm "tổng bằng $1$";
- "ở $q$, ô 6 xác suất $0{,}6$, ô 9 xác suất $0{,}6$": tổng $1{,}2$, cùng vi phạm đó;
- "đánh ô O định đánh ở nước sau": nước đó không suy ra được từ thế cờ.

Quan sát của robot là hàm của trạng thái, nên quy tắc "thấy $\text{sạch}$ thì $\text{phải}$, thấy $\text{bẩn}$ thì $\text{hút}$" của Nhận xét 01.4 cho một chính sách theo Định nghĩa 01.11: nó gán cùng một phân phối cho mọi trạng thái có cùng quan sát. Quy tắc "ở ô 3 thì hút, ở ô khác thì sang phải" cũng là chính sách, vì nó cho hành động ở mọi trạng thái, nhưng robot không thực hiện được: ô 1, 2, 3 cho cùng quan sát.

Ở $q$, $\pi_d$ không cần đồng xu: nó luôn trả về một nước. Các chính sách như vậy là một lớp con.

::: definition Định nghĩa 01.12 (Chính sách tất định)
**Chính sách tất định** (deterministic policy) là một quy tắc gán cho mỗi trạng thái chưa kết thúc $s$ một hành động $\pi(s)\in\mathcal A(s)$. Nó ứng với chính sách theo Định nghĩa 01.11

$$
\pi(a\mid s)=\begin{cases}1, & a=\pi(s),\\ 0, & a\ne\pi(s).\end{cases}
$$
:::

Theo công thức trên, mọi chính sách tất định là chính sách ngẫu nhiên; một chính sách ngẫu nhiên là tất định khi và chỉ khi ở mỗi trạng thái nó có một xác suất bằng $1$, và $\pi_u$ không thỏa vì có hai xác suất $\tfrac12$ ở $q$.

![Tập chính sách tất định nằm trong tập chính sách ngẫu nhiên; pi d ở tập nhỏ, pi u ở ngoài. Hai bảng pi(a | s) ở q: pi d có một ô bằng 1, pi u có hai ô một nửa.](img/lec-01/chinh-sach-long-nhau-deck.svg)

Mỗi hàng của bảng chính sách tất định trên hình có đúng một ô bằng $1$; hàng của $\pi_u$ có hai ô $\tfrac12$. Ví dụ của lớp con là $\pi_d$, với $\pi_d(q)=6$ và $\pi_d(p)=9$. $\pi_w$ tất định ở $q$, vì $q$ có một nước thắng duy nhất, nhưng ngẫu nhiên ở mọi thế cờ không có nước thắng mà còn từ hai ô trống trở lên, như $p$; vì vậy $\pi_w$ không phải chính sách tất định.

Dạng ngẫu nhiên cần có vì hai lý do.

- **Thăm dò** (exploration). Muốn biết một nước tốt đến đâu, tác tử phải có lúc chọn nước đó: chính sách luôn đánh ô 1 ở $p$ không bao giờ thấy $q$ (Nhận xét 01.6).
- **Mô tả hành vi không chắc chắn.** Cách chơi $\sigma$ của O là một chính sách ngẫu nhiên của người chơi O.

Trong Tic-tac-toe, ngẫu nhiên hóa không làm X chơi tốt hơn: với $\sigma$ cố định, cũng như khi O là đối thủ xấu nhất, luôn có một chính sách tất định tốt nhất. Chính sách đó không phải $\pi_d$. Ở oẳn tù tì thì khác, vì hai bên ra nước cùng lúc. Với thắng $+1$, hòa $0$, thua $-1$, đối thủ biết trước một chính sách tất định thì ra nước khắc chế, và X nhận $-1$; chọn đều búa, kéo, bao cho kỳ vọng $\tfrac13(1+0-1)=0$ với mọi nước của đối thủ.

Chính sách cùng luật của môi trường xác định xác suất của mọi diễn biến trong phiên. Trong AlphaGo, mạng chính sách trả về một phân phối xác suất trên các nước hợp lệ của một thế cờ vây, tức một chính sách ngẫu nhiên (Silver và cộng sự 2016).

::: exercise Bài tập 01.5 (Chính sách tất định và ngẫu nhiên ở $q$)
Thế cờ $q$ như Ví dụ 01.6, với $\mathcal A(q)=\{6,9\}$. Ba bảng sau gán xác suất cho hai nước ở $q$:

| Bảng | $\pi(6\mid q)$ | $\pi(9\mid q)$ |
|---|---:|---:|
| (i) | $1$ | $0$ |
| (ii) | $0{,}7$ | $0{,}3$ |
| (iii) | $0{,}6$ | $0{,}6$ |

- (a) Với mỗi bảng, cho biết bảng đó có thể là phần ở $q$ của một chính sách không; nếu có, chính sách đó tất định hay ngẫu nhiên ở $q$.
- (b) Viết $\pi_d$ ở $p$ và ở $q$ dưới dạng phân phối theo Định nghĩa 01.12.
:::

::: hint
Kiểm ba thuộc tính của Định nghĩa 01.11, rồi đếm số ô bằng $1$ trong hàng.
:::

::: solution
**Câu (a).** Bảng (i) là phân phối có một ô bằng $1$: tất định ở $q$, đồng thời là chính sách ngẫu nhiên theo Định nghĩa 01.11. Bảng (ii) không âm, tổng $0{,}7+0{,}3=1$: ngẫu nhiên, không tất định ở $q$. Bảng (iii) có tổng $1{,}2\ne1$: không phải phân phối.

**Câu (b).** $\pi_d(p)=9$, nên $\pi_d(9\mid p)=1$ và $\pi_d(1\mid p)=\pi_d(4\mid p)=\pi_d(6\mid p)=0$. $\pi_d(q)=6$, nên $\pi_d(6\mid q)=1$ và $\pi_d(9\mid q)=0$. Mỗi hàng có đúng một ô bằng $1$.
:::

<!-- note-topic-id: lec-01-topic-10 -->
### 4.2 Hàm giá trị

Trước khi X chọn nước ở $q$, ta muốn một con số cho biết $q$ tốt đến đâu cho X, khi ván chưa diễn ra. Khi chính sách của X đã cố định, mọi diễn biến từ $q$ liệt kê được cùng xác suất của chúng, và kỳ vọng của lợi tức là con số cần tìm.

![Cây một mức từ q: nhánh X 6 thắng, lợi tức 1; nhánh X 9 hòa, lợi tức 0; mỗi nhánh xác suất một nửa dưới pi u.](img/lec-01/cay-mot-muc-q-deck.svg)

Cây trên có hai nhánh, mỗi nhánh một diễn biến trọn vẹn: từ $q$, ván kết thúc ngay sau nước của X hoặc sau nước trả lời của O.

::: example Ví dụ 01.7 (Giá trị của $q$ dưới ba chính sách)
**Dữ kiện.** Thế cờ $q$ và ba chính sách $\pi_u$, $\pi_w$, $\pi_d$ như Ví dụ 01.6; phần thưởng theo mã hóa $(1,0,0)$.

**Liệt kê diễn biến.**

- X đánh ô 6: X thắng bằng hàng 4–5–6, $R_{t+1}=1$, ván kết thúc, lợi tức $G_t=1$.
- X đánh ô 9: O đánh ô trống cuối là ô 6, bàn đầy và không ai có ba quân thẳng hàng, nên hòa, $G_t=0$.

**Kỳ vọng của lợi tức.**

$$
\begin{aligned}
\pi_u:&\quad \tfrac12\cdot1+\tfrac12\cdot0=\tfrac12,\\
\pi_w:&\quad 1\cdot1+0\cdot0=1,\\
\pi_d:&\quad 1\cdot1+0\cdot0=1.
\end{aligned}
$$

**Diễn giải.** Cùng thế cờ $q$ cho ba con số, và hai con số khác nhau, vì $\pi_u$ bỏ lỡ nước thắng với xác suất $\tfrac12$.
:::

::: definition Định nghĩa 01.13 (Hàm giá trị)
Giả sử luật của môi trường cố định và $\pi$ là một chính sách theo Định nghĩa 01.11. Với trạng thái $s$, **giá trị** (value) của $s$ dưới $\pi$ là kỳ vọng của lợi tức từ bước $t$ khi $S_t=s$, các hành động từ bước $t$ trở đi theo $\pi$ và các phản hồi theo luật của môi trường:

$$
v_\pi(s)=\mathbb E_\pi\big[G_t\mid S_t=s\big].\tag{4.1}
$$

Theo Định nghĩa 01.3, khi đã biết $S_t$, phân phối của diễn biến từ bước $t$ dưới $\pi$ không phụ thuộc $t$ hay phần lịch sử trước $t$, nên vế phải chỉ phụ thuộc $s$. Nếu $s$ là trạng thái kết thúc, như các thế cờ kết thúc của Định nghĩa 01.10, thì $v_\pi(s)=0$. Ký hiệu $\mathbb E_\pi[\,\cdot\mid S_t=s,A_t=a]$ được hiểu tương tự, với hành động ở bước $t$ cố định là $a$ và các hành động sau đó theo $\pi$.

**Hàm giá trị** (value function) của $\pi$ là ánh xạ $s\mapsto v_\pi(s)$.
:::

Định nghĩa đòi ở hàm giá trị hai điều:

- **gắn với một chính sách:** chỉ số $\pi$ cố định cách chọn hành động về sau;
- **đo lợi tức, không đo phần thưởng một bước:** kỳ vọng lấy trên tổng mọi phần thưởng tới hết phiên.

Trên phiên hữu hạn, $v_\pi(s)$ tính được bằng cách liệt kê: với mỗi diễn biến từ $s$ tới cuối phiên, nhân xác suất của diễn biến với lợi tức của nó, rồi cộng lại; vì $\lvert G_t\rvert\le LR_{\max}$, kỳ vọng luôn tồn tại. Khi X theo $\pi$ chơi nhiều ván độc lập từ $s$, trung bình lợi tức của các ván gần $v_\pi(s)$.

::: example Ví dụ 01.8 (Giá trị của robot khi di chuyển có chi phí)
**Dữ kiện.** Robot dọn dãy bốn ô như Ví dụ 01.5: chi phí $c=0{,}1$ mỗi lần di chuyển, $+1$ khi hút được rác ở ô 4, phiên bị cắt sau $L=4$ hành động. Chính sách $\pi_r$: thấy $\text{sạch}$ thì $\text{phải}$, thấy $\text{bẩn}$ thì $\text{hút}$. Trạng thái đầu là $(k,\text{còn rác},0)$, $k=1,2,3,4$.

**Diễn biến.** Từ ô $k$, robot sang phải $4-k$ lần rồi hút, tổng $5-k\le4$ hành động, nên phiên kết thúc trước khi bị cắt.

**Giá trị.** Mỗi trạng thái có đúng một diễn biến, nên giá trị bằng lợi tức của diễn biến đó: $v_{\pi_r}\big((k,\text{còn rác},0)\big)=1-0{,}1\,(4-k)$.

| $k$ | $1$ | $2$ | $3$ | $4$ |
|---|---:|---:|---:|---:|
| $v_{\pi_r}$ | $0{,}7$ | $0{,}8$ | $0{,}9$ | $1$ |

**Kiểm tra lại.** Từ ô 1, giá trị $0{,}7$ trùng $G_0$ của Ví dụ 01.5.
:::

Môi trường của Ví dụ 01.8 tất định và cho phần thưởng khác $0$ ở nhiều bước, khác Ví dụ 01.7 ở cả hai điểm, và (4.1) vẫn tính giá trị như nhau.

Câu "giá trị của $q$ là $\tfrac12$" không phải một giá trị theo Định nghĩa 01.13, vì nó không gắn với chính sách nào: dưới $\pi_u$ con số đúng, dưới $\pi_w$ con số là $1$. Phần thưởng $R_1=0$ của nước 4 ở $p$ cũng không phải kỳ vọng của lợi tức sau nước đó: nó chỉ là phần thưởng một bước.

::: remark Nhận xét 01.14 (Giá trị khác phần thưởng và khác lợi tức của một phiên)
- **Giá trị khác phần thưởng.** Phần thưởng đánh giá một bước; giá trị đánh giá mọi phần thưởng về sau theo kỳ vọng. Một trạng thái có thể luôn cho phần thưởng tức thời thấp mà vẫn có giá trị cao, vì các trạng thái theo sau nó cho phần thưởng cao, như $p$ dưới $\pi_d$.
- **Giá trị khác lợi tức của một phiên.** Dưới $\pi_u$, mỗi ván từ $q$ cho lợi tức $1$ hoặc $0$, còn giá trị là $\tfrac12$.
:::

Với mã hóa $(1,0,0)$, lợi tức của một ván bằng $1$ khi X thắng và $0$ khi không, nên $v_\pi(s)$ là xác suất X thắng từ $s$ khi chơi theo $\pi$. Ở $p$, liệt kê cây trò chơi cho xác suất thắng sau nước 1, 4, 6, 9 khi X theo $\pi_u$ là $\tfrac13,\tfrac16,\tfrac12,\tfrac23$, nên $v_{\pi_u}(p)=\tfrac14\big(\tfrac13+\tfrac16+\tfrac12+\tfrac23\big)=\tfrac5{12}$; tương tự $v_{\pi_w}(p)=\tfrac23$ và $v_{\pi_d}(p)=1$. Với $\pi_d$, X chặn ô 9 và mọi nước trả lời của O để lại cho X một nước thắng. Giá trị đổi khi chính sách đổi, nên so sánh được hai chính sách ở cùng một trạng thái.

Trong AlphaGo, mạng giá trị nhận một thế cờ và ước lượng kết quả của ván khi các nước sau được chọn theo một chính sách cố định (Silver và cộng sự 2016).

::: exercise Bài tập 01.6 (Giá trị của robot dưới một chính sách ngẫu nhiên)
Robot dọn dãy bốn ô theo luật của Ví dụ 01.2, không có chi phí di chuyển. Chính sách $\pi$ chọn $\text{phải}$ hoặc $\text{hút}$, mỗi hành động với xác suất $\frac12$, ở mọi trạng thái. Gọi $s_0=(1,\text{còn rác},0)$ là trạng thái đầu.

- (a) Lợi tức $G_0$ nhận những giá trị nào.
- (b) Tính $v_\pi(s_0)$.
- (c) Tính $v_{\pi_r}(s_0)$ với $\pi_r$ của Ví dụ 01.8. Giải thích vì sao hai giá trị khác nhau.
:::

::: hint
Phần thưởng khác $0$ chỉ có thể đến ở một bước. Đếm các dãy bốn hành động đưa robot tới ô 4 rồi hút.
:::

::: solution
**Câu (a).** Phần thưởng khác $0$ duy nhất là $+1$ ở bước hút được rác, sau đó phiên kết thúc; nên $G_0\in\{0,1\}$.

**Câu (b).** Với $L=4$, dãy duy nhất cho $G_0=1$ là $\text{phải},\text{phải},\text{phải},\text{hút}$; mỗi hành động được chọn độc lập với xác suất $\frac12$, nên

$$
\begin{aligned}
\Pr(G_0=1)&=\Big(\frac12\Big)^4=\frac1{16},\\
v_\pi(s_0)&=1\cdot\frac1{16}+0\cdot\frac{15}{16}=\frac1{16}.
\end{aligned}
$$

**Câu (c).** Dưới $\pi_r$, robot sang phải ba lần rồi hút ở ô 4, nên $v_{\pi_r}(s_0)=1$. Hai giá trị khác nhau vì chính sách khác nhau, và giá trị gắn với chính sách (Định nghĩa 01.13).
:::

<!-- note-topic-id: lec-01-topic-11 -->
### 4.3 Mô hình

Bốn con số $\tfrac23,\tfrac13,\tfrac23,1$ của mục 1.2 là kỳ vọng của lợi tức sau mỗi nước ở $p$. X tính được chúng trước khi đánh chỉ khi X mang theo một bản dự báo của môi trường, gồm luật chơi, để biết nước nào thắng hay kết thúc ván, và cách chơi $\sigma$ của O, để biết xác suất của từng nước trả lời.

::: example Ví dụ 01.9 (Kỳ vọng sau bốn nước ở $p$ khi biết luật và $\sigma$)
**Dữ kiện.** Thế cờ $p$; luật một bước theo Định nghĩa 01.10; O theo $\sigma$ (chọn đều); sau nước đầu tiên, X theo $\pi_w$. Mỗi nước trả lời của O có xác suất $\tfrac13$; mọi bước chưa kết thúc ván có phần thưởng $0$.

**Liệt kê.**

| Nước $a$ | Sau O đánh ô | Diễn biến dưới $\pi_w$ | Lợi tức |
|---|---|---|---|
| $1$ | $4$; $6$; $9$ | X 9 thắng; X 9 thắng; O thắng | $1$; $1$; $0$ |
| $4$ | $1$; $6$; $9$ | X 6 thắng; X 1 rồi O thắng, hoặc X 9 rồi hòa; O thắng | $1$; $0$; $0$ |
| $6$ | $1$; $4$; $9$ | X 4 hoặc X 9, đều thắng; X 9 thắng; O thắng | $1$; $1$; $0$ |
| $9$ | $1$; $4$; $6$ | X 6 thắng; X 1 hoặc X 6, đều thắng; X 1 thắng | $1$; $1$; $1$ |

**Kỳ vọng.** $\mathbb E_{\pi_w}[G_t\mid S_t=p,A_t=a]$ bằng $\tfrac13(1+1+0)=\tfrac23$ với $a=1$, $\tfrac13(1+0+0)=\tfrac13$ với $a=4$, $\tfrac23$ với $a=6$, $\tfrac13(1+1+1)=1$ với $a=9$.

**Kiểm tra lại.** Ở $p$, $\pi_w$ chọn đều bốn nước, nên $v_{\pi_w}(p)=\tfrac14\big(\tfrac23+\tfrac13+\tfrac23+1\big)=\tfrac23$, trùng con số của mục 4.2.

**Đổi luật của O.** Gọi cách chọn $\sigma$ của O ở trên là luật A. Giữ $p$, luật chơi và $\pi_w$, và xét luật B: O đánh nước thắng ngay nếu có; nếu không, O chặn một ô mà X đánh vào thì thắng ngay, chọn đều khi có hai ô như vậy.

- Sau nước 1, 4 hay 6, O thắng đường 7–8–9 bằng ô 9. Lợi tức bằng $0$.
- Sau nước 9, O không có nước thắng ngay, còn X đe dọa ô 1 (đường 1–5–9) và ô 6 (đường 3–6–9). O chặn một ô, X đánh ô còn lại và thắng. Lợi tức bằng $1$.

**Kỳ vọng dưới hai luật.** Bốn cột giữa của bảng là $\mathbb E_{\pi_w}[G_t\mid S_t=p,A_t=a]$.

| Luật | $a=1$ | $a=4$ | $a=6$ | $a=9$ | $v_{\pi_w}(p)$ |
|---|---:|---:|---:|---:|---:|
| A | $\tfrac23$ | $\tfrac13$ | $\tfrac23$ | $1$ | $\tfrac23$ |
| B | $0$ | $0$ | $0$ | $1$ | $\tfrac14$ |

Dưới luật B, $v_{\pi_w}(p)=\tfrac14(0+0+0+1)=\tfrac14$. Chính sách $\pi_d$ đánh ô 9 ở $p$, sau đó X thắng dưới cả hai luật, nên $v_{\pi_d}(p)=1$.

**Diễn giải.** Chỉ cách chơi của O đổi, mà $v_{\pi_w}(p)$ giảm từ $\tfrac23$ xuống $\tfrac14$: giá trị phụ thuộc cả chính sách lẫn luật của môi trường.
:::

Vì vậy Định nghĩa 01.13 cố định luật của môi trường, và muốn tính trước giá trị, X cần biết luật đó hoặc một bản dự báo của nó.

::: definition Định nghĩa 01.15 (Mô hình, lập kế hoạch, có mô hình và phi mô hình)
**Mô hình** (model) của môi trường là một mô tả, do người thiết kế cung cấp hoặc do tác tử học từ dữ liệu, cho phép dự báo phản hồi của môi trường: với một trạng thái $S_t$ và một hành động $A_t$, mô hình cho một dự báo hoặc một phân phối xác suất của trạng thái kế tiếp $S_{t+1}$ và phần thưởng kế tiếp $R_{t+1}$.

**Lập kế hoạch** (planning) là việc dùng mô hình để chọn hành động bằng cách xét các diễn biến tương lai trước khi chúng thật sự xảy ra.

**Phương pháp có mô hình** (model-based) dùng một mô hình để lập kế hoạch. **Phương pháp phi mô hình** (model-free) học chính sách hoặc hàm giá trị trực tiếp từ dữ liệu tương tác, không dùng mô hình.
:::

Định nghĩa đòi ở mô hình hai điều:

- **dự báo phản hồi một bước:** đầu vào là trạng thái và hành động, đầu ra là trạng thái và phần thưởng kế tiếp;
- **thuộc tác tử:** nó là bản sao do tác tử giữ, có thể khác môi trường thật.

Mô hình cho cả phân phối gọi là mô hình phân phối (distribution model); mô hình chỉ cho một kết quả rút ngẫu nhiên theo phân phối đó gọi là mô hình mẫu (sample model). Luật chơi cùng $\sigma$ của Ví dụ 01.9 là một mô hình phân phối do người thiết kế cho sẵn, và phép tính bốn kỳ vọng trước khi đánh là lập kế hoạch; chương trình rút nước trả lời của O theo $\sigma$ rồi trả về thế cờ kết quả là một mô hình mẫu. Một mô hình cũng có thể sai.

![Kỳ vọng sau nước 1, 4, 6, 9 ở p: theo giả thiết sai đều bằng 1, chọn ô 1; theo O thật là hai phần ba, một phần ba, hai phần ba, 1, tốt nhất là ô 9.](img/lec-01/mo-hinh-sai-deck.svg)

::: example Ví dụ 01.10 (Mô hình sai của đối thủ)
**Dữ kiện.** Thế cờ $p$ như Ví dụ 01.9; O thật theo $\sigma$ (chọn đều). X tính bằng một giả thiết sai $\hat\sigma$: "O luôn đánh ô trống có số nhỏ nhất". Sau nước đầu tiên, X theo $\pi_w$; khi nhiều nước có cùng kỳ vọng, X chọn ô số nhỏ nhất.

**Tính theo $\hat\sigma$.** Mỗi nước của X có đúng một nước trả lời theo $\hat\sigma$:

- X đánh ô 1, O đánh ô 4; X đánh ô 9 thắng; kỳ vọng $1$;
- X đánh ô 4, O đánh ô 1; X đánh ô 6 thắng; kỳ vọng $1$;
- X đánh ô 6, O đánh ô 1; X đánh ô 4 hoặc ô 9, đều thắng; kỳ vọng $1$;
- X đánh ô 9, O đánh ô 1; X đánh ô 6 thắng; kỳ vọng $1$.

**Nước được chọn.** Bốn kỳ vọng bằng nhau, nên X chọn ô 1.

**So với O thật.** Theo Ví dụ 01.9, kỳ vọng thật sau nước 1 là $\tfrac23$, sau nước 9 là $1$. Theo $\hat\sigma$, O không đánh ô 9 khi còn ô nhỏ hơn, nên đe dọa 7–8–9 biến mất khỏi phép tính.
:::

Cột theo $\hat\sigma$ trên hình không phân biệt bốn nước, cột theo $\sigma$ xếp ô 9 đứng đầu.

::: example Ví dụ 01.11 (Mô hình học được của robot trượt)
**Dữ kiện.** Robot dọn dãy bốn ô có bánh xe đôi khi trượt: lệnh $\text{phải}$ có lúc để robot đứng yên. Robot ghi lại: ở ô 2, trong $10$ lần $\text{phải}$, có $9$ lần tới ô 3 và $1$ lần ở lại ô 2.

**Mô hình đếm.** Ước lượng xác suất của vị trí kế tiếp bằng tần suất; tình trạng ô 4 và bước $t$ đổi theo luật đã biết: $\hat p(\text{ô }3\mid\text{ô }2,\text{phải})=\tfrac9{10}=0{,}9$ và $\hat p(\text{ô }2\mid\text{ô }2,\text{phải})=0{,}1$.

**Diễn giải.** Bảng tần suất này dự báo trạng thái kế tiếp từ trạng thái và hành động, nên là một mô hình do tác tử học.
:::

Hàm giá trị $v_\pi$ không phải mô hình: nó dự báo lợi tức của cả phần phiên còn lại, không dự báo trạng thái kế tiếp. Chính sách cũng không: nó trả về hành động của X, không trả về phản hồi của môi trường.

::: remark Nhận xét 01.16 (Vai trò của mô hình)
- **Dự báo có thể sai.** Nước tốt nhất theo mô hình chỉ tốt trên môi trường khi dự báo khớp môi trường, như Ví dụ 01.10 với $\hat\sigma$.
- **Mô hình là tùy chọn.** Một tác tử phi mô hình vẫn có chính sách, và thường có hàm giá trị, nhưng để trống ô "mô hình" của sơ đồ ở mục 1.
:::

Trước mỗi nước, AlphaGo mô phỏng nhiều diễn biến bằng tìm kiếm cây Monte Carlo (Monte Carlo tree search). Mô hình của nó gồm luật cờ vây, cho thế cờ sau mỗi nước và kết quả khi hết ván, và phép đoán nước của đối thủ bằng chính mạng chính sách của AlphaGo, nên AlphaGo là phương pháp có mô hình (Silver và cộng sự 2016; Sutton và Barto 2018, §16.6). DQN ước lượng lợi tức kỳ vọng của từng lệnh rồi chọn lệnh có ước lượng cao nhất, không mô phỏng trước, nên là phương pháp phi mô hình.

::: exercise Bài tập 01.7 (Có mô hình hay không)
- (a) Người chơi X biết luật Tic-tac-toe nhưng không biết O chọn nước thế nào. X có mô hình theo Định nghĩa 01.15 không? Nếu thiếu, X thiếu phần nào để tính được bốn kỳ vọng của Ví dụ 01.9?
- (b) Robot trượt của Ví dụ 01.11 chưa từng chọn $\text{trái}$ ở ô 2. Mô hình đếm dự báo gì cho cặp (ô 2, $\text{trái}$)?
:::

::: hint
Một mô hình phải cho phân phối của $(S_{t+1},R_{t+1})$ khi biết $(S_t,A_t)$. Câu (b): tần suất cần ít nhất một lần thử.
:::

::: solution
**Câu (a).** Chưa đủ. Luật cho biết nước của X có thắng ngay hay làm bàn đầy không, nhưng $S_{t+1}$ còn phụ thuộc nước trả lời của O; X cần thêm một giả thiết hay một ước lượng về $\sigma$.

**Câu (b).** Không dự báo được: tần suất là số lần xảy ra chia cho số lần thử, và số lần thử bằng $0$. Muốn có dự báo cho cặp này, robot phải thử chọn $\text{trái}$ ở ô 2.
:::

::: exercise Bài tập 01.8 (Quy tắc phá hòa trong mô hình sai)
Giữ dữ kiện của Ví dụ 01.10, nhưng khi nhiều nước có cùng kỳ vọng, X chọn ô số lớn nhất.

Theo $\hat\sigma$, X chọn nước nào ở $p$? Kỳ vọng thật của nước đó là bao nhiêu? Kết luận "mô hình sai làm X chọn ô 1" của Ví dụ 01.10 dựa vào những giả thiết nào?
:::

::: hint
Bốn kỳ vọng theo $\hat\sigma$ không đổi khi đổi quy tắc chọn giữa các nước bằng nhau.
:::

::: solution
Theo $\hat\sigma$, bốn kỳ vọng vẫn bằng $1$, nên X chọn ô 9, có kỳ vọng thật $1$ (Ví dụ 01.9). Kết luận của Ví dụ 01.10 dựa vào cả mô hình sai, làm bốn nước bằng nhau, lẫn quy tắc chọn ô nhỏ nhất; với quy tắc khác, X tình cờ chọn đúng dù mô hình vẫn sai.
:::

**Câu hỏi tự kiểm tra.**

1. Chính sách chọn ô 6 ở $q$ và theo $\pi_u$ ở mọi thế cờ khác có tất định không? Vì sao?
2. Dưới $\pi_u$, mỗi ván từ $q$ cho lợi tức $0$ hoặc $1$, còn $v_{\pi_u}(q)=\tfrac12$. Vì sao hai điều này không mâu thuẫn?
3. Một bảng ghi xác suất X thắng từ mỗi thế cờ có phải một mô hình không? Nêu thuộc tính quyết định.

::: solution Lời giải câu hỏi tự kiểm tra
1. Không. Nó tất định ở $q$, nhưng ở $p$ nó đặt xác suất $\tfrac14$ lên mỗi ô trống, nên không có một xác suất bằng $1$ ở mọi trạng thái (Định nghĩa 01.12). Nó vẫn là chính sách ngẫu nhiên.
2. Lợi tức là con số của một ván; giá trị là kỳ vọng của lợi tức trên mọi ván theo $\pi_u$. Hai ván có xác suất $\tfrac12$ mỗi ván, nên kỳ vọng là $\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12$.
3. Không. Bảng đó ước lượng kỳ vọng của lợi tức, tức gần với giá trị, và không dự báo trạng thái và phần thưởng kế tiếp sau một hành động.
:::

Ba khái niệm trên chỉ được kiểm trên hai môi trường do chương dựng, nơi mọi diễn biến liệt kê được; backgammon có khoảng $10^{20}$ thế cờ.

## 5. Giả thuyết phần thưởng và ứng dụng của Học tăng cường

Định nghĩa 01.5 và mọi phép tính của mục 4 lấy mục tiêu là kỳ vọng của tổng phần thưởng, còn mục tiêu của người thiết kế thường viết bằng lời: chơi giỏi, lái an toàn, trả lời hữu ích. Chúng ta cần biết khi nào mục tiêu bằng lời quy được về con số đó, và các hệ thống thật đã đặt con số đó thế nào.

<!-- note-topic-id: lec-01-topic-13 -->
### 5.1 Phát biểu

::: remark Nhận xét 01.17 (Giả thuyết phần thưởng)
Sutton và Barto (2018, §3.2, tr. 53) phát biểu giả thuyết phần thưởng (reward hypothesis) như sau:

> "That all of what we mean by goals and purposes can be well thought of as the maximization of the expected value of the cumulative sum of a received scalar signal (called reward)."

Dịch: mọi điều chúng ta muốn nói khi nói tới mục tiêu và mục đích đều có thể được hiểu thỏa đáng là việc làm lớn nhất kỳ vọng của tổng tích lũy của một tín hiệu vô hướng (scalar signal) nhận được, gọi là phần thưởng.
:::

Phát biểu gồm ba thành phần:

- **một tín hiệu vô hướng:** mỗi bước nhận một số thực, do môi trường gửi (Định nghĩa 01.7);
- **tổng tích lũy:** mục tiêu tính trên tổng các số đó, tức lợi tức (Định nghĩa 01.8);
- **kỳ vọng:** các diễn biến ngẫu nhiên được gộp bằng kỳ vọng, tức giá trị (Định nghĩa 01.13).

Với phiên kết thúc ở $T$, mục tiêu là

$$
\max_\pi\ \mathbb E_\pi\big[R_1+R_2+\dots+R_T\big]=\max_\pi\ \mathbb E_\pi\big[G_0\big].
$$

Giả thuyết là một khẳng định về mô hình hóa, không suy ra được từ các định nghĩa; mỗi mục tiêu được kiểm riêng bằng cách tìm một phần thưởng làm kỳ vọng của lợi tức xếp các chính sách đúng thứ tự mà mục tiêu xếp chúng: với mọi cặp chính sách $\pi,\pi'$,

$$
\pi\succ\pi'\iff\mathbb E_\pi[G_0]>\mathbb E_{\pi'}[G_0],
$$

trong đó $\pi\succ\pi'$ nghĩa là $\pi$ tốt hơn $\pi'$ theo mục tiêu.

### 5.2 Khi giả thuyết hợp lý

Sutton và Barto (2018, §3.2) nêu bốn mục tiêu viết được thành phần thưởng:

| Mục tiêu | Phần thưởng | Lợi tức |
|---|---|---|
| robot học đi | mỗi bước, tỉ lệ với quãng tiến về phía trước | tỉ lệ với quãng đường |
| robot thoát mê cung | $-1$ mỗi bước trước khi thoát | $G_0=-T$: thoát càng nhanh càng lớn |
| robot nhặt lon rỗng | $0$ hầu hết thời gian, $+1$ mỗi lon; có thể thêm phần thưởng âm khi va vào vật | số lon, khi không phạt va chạm |
| cờ đam hoặc cờ vua | $+1$ thắng, $-1$ thua, $0$ khi hòa và ở mọi thế cờ chưa kết thúc | $1$, $-1$ hoặc $0$ theo kết quả ván |

Ở cả bốn mục tiêu, lợi tức lớn hơn nghĩa là mục tiêu đạt tốt hơn.

Muốn tác tử làm điều gì cho mình, người thiết kế phải đặt phần thưởng sao cho khi làm lớn chúng, tác tử cũng đạt mục tiêu của mình. Trong Tic-tac-toe, mã hóa $(1,0,0)$ làm kỳ vọng của lợi tức bằng xác suất thắng, nên mục tiêu "thắng nhiều nhất" viết được thành phần thưởng.

Một mục tiêu bằng lời có thể ứng với nhiều cách đặt số. "Chơi tốt" có thể là "thắng nhiều nhất", mã hóa $(1,0,0)$, hay "thắng nhiều và thua ít", mã hóa $(1,0,-1)$. Hai mã hóa là hai bài toán khác nhau. Ở $p$, nước 9 không bao giờ thua và có xác suất thắng lớn nhất, nên đứng đầu dưới cả hai; ở thế cờ $p'$, nước an toàn nhất và nước dễ thắng nhất khác nhau.

![Thế cờ p phẩy: X ở ô 3, 5; O ở ô 1, 2, 7; ô trống 4, 6, 8, 9; ô 4 tô vì O đe dọa đường 1–4–7.](img/lec-01/ban-co-p-phay.svg)

::: example Ví dụ 01.12 (Đổi mã hóa kết quả ở thế cờ $p'$)
**Dữ kiện.** Thế cờ $p'$: X ở ô 3, 5; O ở ô 1, 2, 7; các ô 4, 6, 8, 9 trống; đến lượt X đi. O đe dọa đường 1–4–7 ở ô 4 và chơi theo $\sigma$ (chọn đều). Sau nước đầu tiên, X theo $\pi_u$.

**Một hàng làm mẫu.** Sau X 6, X đe dọa ô 4 và ô 9. O 4 thắng đường 1–4–7; O 8 để X thắng ở ô 4 hoặc ô 9; O 9 để X thắng nếu X đánh ô 4, thua nếu X đánh ô 8, mỗi khả năng $\tfrac12$. Xác suất thắng là $\tfrac13+\tfrac13\cdot\tfrac12=\tfrac12$, thua là $\tfrac13+\tfrac16=\tfrac12$. Các hàng khác liệt kê cây trò chơi như vậy.

**Kỳ vọng của lợi tức.** Với mã hóa $(1,0,r_l)$, kỳ vọng sau một nước là $P_w+r_l\,P_l$, với $P_w$ là xác suất thắng và $P_l$ là xác suất thua.

| Nước | $(P_w,P_d,P_l)$ | $r_l=0$ | $r_l=-1$ |
|---|---|---:|---:|
| $4$ | $(\tfrac13,\tfrac23,0)$ | $\tfrac13$ | $\tfrac13$ |
| $6$ | $(\tfrac12,0,\tfrac12)$ | $\tfrac12$ | $0$ |
| $8$ | $(0,\tfrac13,\tfrac23)$ | $0$ | $-\tfrac23$ |
| $9$ | $(\tfrac16,\tfrac13,\tfrac12)$ | $\tfrac16$ | $-\tfrac13$ |

**Nước có kỳ vọng lớn nhất.** Với $(1,0,0)$ là ô 6 ($\tfrac12$); với $(1,0,-1)$ là ô 4 ($\tfrac13$).

**Diễn giải.** Ô 6 tạo hai đe dọa ở ô 4 và ô 9 nhưng để O thắng ở ô 4 với xác suất $\tfrac12$; ô 4 chặn đường của O và hòa với xác suất $\tfrac23$. Mã hóa $(1,0,0)$ coi hòa như thua nên ưu tiên nước liều; mã hóa $(1,0,-1)$ phạt thua nên ưu tiên nước chặn.
:::

::: exercise Bài tập 01.9 (Hai mã hóa khác ở thế cờ $p$)
Ở thế cờ $p$, O theo $\sigma$ (chọn đều), và sau nước đầu tiên X theo $\pi_u$. Xác suất (thắng, hòa, thua) sau nước 1, 4, 6, 9 lần lượt là $(\tfrac13,0,\tfrac23)$, $(\tfrac16,\tfrac13,\tfrac12)$, $(\tfrac12,0,\tfrac12)$, $(\tfrac23,\tfrac13,0)$.

- (a) Tính kỳ vọng của lợi tức sau mỗi nước với mã hóa $(1,0,-2)$ và với mã hóa $(1,\tfrac12,0)$.
- (b) Nêu nước có kỳ vọng lớn nhất dưới mỗi mã hóa, và so với Ví dụ 01.12.
:::

::: hint
Với mã hóa $(r_w,r_d,r_l)$ và xác suất (thắng, hòa, thua) là $(P_w,P_d,P_l)$, kỳ vọng là $r_wP_w+r_dP_d+r_lP_l$.
:::

::: solution
**Câu (a).** Với $(1,0,-2)$: nước 1 cho $\tfrac13-\tfrac43=-1$; nước 4 cho $\tfrac16-1=-\tfrac56$; nước 6 cho $\tfrac12-1=-\tfrac12$; nước 9 cho $\tfrac23$. Với $(1,\tfrac12,0)$: nước 1 cho $\tfrac13$; nước 4 cho $\tfrac16+\tfrac16=\tfrac13$; nước 6 cho $\tfrac12$; nước 9 cho $\tfrac23+\tfrac16=\tfrac56$.

**Câu (b).** Ô 9 đứng đầu dưới cả hai mã hóa, vì nước 9 không bao giờ thua và có xác suất thắng lớn nhất. Ở $p$, đổi mã hóa chỉ đổi thứ tự giữa các nước kém hơn (nước 4 vượt nước 1 với $(1,0,-2)$); ở $p'$, nó đổi cả nước đứng đầu.
:::

<!-- note-topic-id: lec-01-topic-12 -->
### 5.3 Các ứng dụng của Học tăng cường

Các hệ thống sau đều viết mục tiêu thành phần thưởng, dù ở DQN và InstructGPT con số được tối ưu chỉ thay cho mục tiêu thật. Mỗi hệ thống được mô tả bằng cùng bốn thành phần: tác tử, môi trường, hành động và phần thưởng.

::: application Tình huống 01.1 (TD-Gammon)
**Tác tử.** Chương trình chơi backgammon.

**Môi trường.** Bàn cờ, xúc xắc và đối thủ; khi tự chơi, đối thủ là chính chương trình.

**Hành động.** Một nước đi hợp lệ ứng với lần gieo xúc xắc.

**Phần thưởng.** $1$ ở bước thắng ván, $0$ ở mọi bước khác (Sutton và Barto 2018, §16.1; Tesauro 1995).

Như mã hóa $(1,0,0)$, giá trị của một thế cờ là xác suất thắng; với khoảng $10^{20}$ thế cờ, giá trị đó phải ước lượng thay vì ghi thành bảng.
:::

::: application Tình huống 01.2 (AlphaGo)
**Tác tử.** Chương trình chơi cờ vây.

**Môi trường.** Bàn cờ và đối thủ; khi tự chơi, đối thủ là các bản cũ của chính chương trình.

**Hành động.** Một nước đặt quân.

**Phần thưởng.** $+1$ khi thắng, $-1$ khi thua ở cuối ván, $0$ ở mọi bước khác (Silver và cộng sự 2016).
:::

::: application Tình huống 01.3 (DQN trên trò chơi Atari)
**Tác tử.** Chương trình dùng một mạng nơ-ron (neural network) ước lượng, cho mỗi lệnh, các phần thưởng sẽ nhận về sau khi chọn lệnh đó.

**Môi trường.** Trò chơi Atari; quan sát là khung hình màu $210\times160$, tác tử thu nhỏ và xếp chồng bốn khung gần nhất.

**Hành động.** Một lệnh tay cầm, từ $4$ đến $18$ lệnh tùy trò.

**Phần thưởng.** Thay đổi điểm số giữa hai bước; khi huấn luyện, giá trị dương cắt về $+1$, giá trị âm về $-1$, nên tác tử không phân biệt được phần thưởng lớn với nhỏ; khi đánh giá, điểm số không sửa (Mnih và cộng sự 2015, Methods).

Khi đánh giá, lợi tức từ đầu phiên là tổng các thay đổi điểm số, tức điểm cuối trừ điểm đầu.
:::

::: application Tình huống 01.4 (Quảng cáo cá nhân hóa)
**Tác tử.** Hệ thống chọn quảng cáo cho một trang web.

**Môi trường.** Khách hàng qua nhiều lần ghé trang.

**Hành động.** Quảng cáo được hiển thị ở mỗi lần ghé.

**Phần thưởng.** $1$ nếu khách bấm vào quảng cáo, $0$ nếu không (Sutton và Barto 2018, §16.7; Theocharous, Thomas và Ghavamzadeh 2015).

Mục tiêu là tổng số lần bấm qua nhiều lần ghé, tức lợi tức, không phải tỉ lệ bấm ở từng lần ghé.
:::

::: application Tình huống 01.5 (Robot bốn chân ANYmal)
**Tác tử.** Bộ điều khiển của robot bốn chân ANYmal.

**Môi trường.** Thân robot và mặt đất, khi học thay bằng một trình mô phỏng; chính sách học xong chạy trên robot thật.

**Hành động.** Vị trí đích của các khớp.

**Phần thưởng.** Lớn khi thân robot đi đúng vận tốc được lệnh, trừ phạt khi mô-men của khớp lớn (Hwangbo và cộng sự 2019).
:::

::: application Tình huống 01.6 (Xe tự hành học bám làn)
**Tác tử.** Bộ điều khiển xe, nhận ảnh của một camera.

**Môi trường.** Xe thật, mặt đường và người lái giám sát trên xe.

**Hành động.** Góc lái và tốc độ.

**Phần thưởng.** Tỉ lệ với quãng đường đi được ở mỗi bước; phiên dừng khi người lái giám sát can thiệp, nên lợi tức là quãng đường xe tự lái (Kendall và cộng sự 2019).
:::

::: application Tình huống 01.7 (InstructGPT)
**Tác tử.** Một mô hình ngôn ngữ.

**Môi trường.** Đưa ra một câu lệnh ngẫu nhiên, nhận câu trả lời, trả về điểm rồi kết thúc phiên.

**Hành động.** Câu trả lời cho câu lệnh.

**Phần thưởng.** Điểm của một mô hình phần thưởng (reward model), mạng học từ so sánh câu trả lời của người gán nhãn; nó chấm điểm thay môi trường, không phải mô hình theo Định nghĩa 01.15. Mục tiêu trừ thêm một phạt phụ thuộc chính sách khi câu trả lời lệch xa mô hình xuất phát của bước học tăng cường (Ouyang và cộng sự 2022, §3.5).

Mỗi phiên chỉ có một hành động, và phần thưởng được học từ sở thích của con người.
:::

::: application Tình huống 01.8 (DeepSeek-R1-Zero)
**Tác tử.** Một mô hình ngôn ngữ lớn.

**Môi trường.** Đưa ra một bài toán hay bài lập trình có kết quả kiểm được, nhận lời giải, trả về điểm rồi kết thúc phiên.

**Hành động.** Lời giải, gồm các bước suy luận và kết quả cuối.

**Phần thưởng.** Ở bước học suy luận, thưởng khi kết quả cuối đúng, kiểm bằng quy tắc như so đáp số hay chạy bộ kiểm thử, cộng thưởng khi viết đúng định dạng. Bước này không dùng mô hình phần thưởng học được, vì mô hình đó có thể bị khai thác kẽ hở (DeepSeek-AI 2025, §2.2).
:::

### 5.4 Khi phần thưởng đặt sai hoặc giả thuyết không hợp lý

Có hai loại thất bại. Ở loại thứ nhất, phần thưởng đặt sai: có một phần thưởng đúng cho mục tiêu, nhưng người thiết kế chọn con số khác, và giả thuyết vẫn có thể đúng. Ở loại thứ hai, giả thuyết không đúng cho mục tiêu trên các trạng thái đã chọn: không phần thưởng nào chỉ phụ thuộc bước vừa xảy ra làm kỳ vọng của tổng xếp các chính sách như mục tiêu.

::: example Ví dụ 01.13 (Cờ vua thưởng việc ăn quân)
Một tác tử chơi cờ vua được thưởng khi ăn quân đối phương, thay vì chỉ khi thắng ván, có thể tìm cách ăn quân ngay cả khi phải thua ván (Sutton và Barto 2018, §3.2, tr. 54). Mục tiêu "thắng ván" viết được bằng phần thưởng $+1$ thắng, $-1$ thua của mục 5.2; phần thưởng ăn quân đặt sai, giả thuyết không bị bác bỏ. Phần thưởng nói cho tác tử điều cần đạt, không nói cách đạt.
:::

Trong trò chơi đua thuyền CoastRunners, tác tử được thưởng theo điểm của trò chơi. Nó tìm ra một vũng nước tách biệt và chạy vòng tròn đâm vào các mục tiêu xuất hiện lại, thay vì đi hết đường đua (Clark và Amodei 2016). Hiện tượng này gọi là khai thác kẽ hở của phần thưởng (reward hacking): làm lớn một phần thưởng thay thế chưa hoàn chỉnh dẫn tới kết quả kém theo phần thưởng thật (Skalse và cộng sự 2022). Khi mục tiêu khó viết thành số bằng tay, phần thưởng có thể học từ so sánh của con người; phần thưởng học được vẫn là một số vô hướng, vẫn chỉ thay cho mục tiêu thật và vẫn có thể bị khai thác.

Bowling và cộng sự (2023) chỉ ra rằng, dưới các giả thiết của bài báo, giả thuyết với phần thưởng chỉ phụ thuộc bước vừa xảy ra đúng cho một mục tiêu khi và chỉ khi thứ tự ưu tiên của mục tiêu giữa các phân phối của diễn biến thỏa bốn tiên đề von Neumann–Morgenstern (đầy đủ, bắc cầu, độc lập, liên tục) cùng một tiên đề về thời gian. Tiên đề độc lập đòi: nếu $\mu$ hơn $\nu$, trộn cả hai với cùng một $\rho$ theo cùng tỉ lệ không đổi thứ tự. Tiên đề liên tục đòi: nếu $\mu$ hơn $\nu$ và $\nu$ hơn $\rho$, có một hỗn hợp của $\mu$ và $\rho$ ngang $\nu$. Các trường hợp sau thuộc loại thứ hai.

| Trường hợp | Vì sao không phần thưởng nào trên từng bước đủ | Nguồn |
|---|---|---|
| nhiều mục tiêu xếp theo thứ tự từ điển (lexicographic ordering), như an toàn trước, thời gian sau | phạt va chạm lớn đến đâu, tổng vẫn đổi một xác suất va chạm đủ nhỏ lấy thời gian, còn thứ tự "an toàn trước" thì không; Bowling và cộng sự gắn trường hợp này với việc bỏ tiên đề liên tục | Vamplew và cộng sự (2022); Bowling và cộng sự (2023, §7.2) |
| mục tiêu nhạy rủi ro, như làm lớn lợi tức kỳ vọng trừ một phạt theo phương sai | chính sách tốt nhất có thể phải chọn theo phần thưởng đã nhận ở các bước trước, nên mục tiêu vi phạm tiên đề về thời gian; ghi thêm phần thưởng đã nhận vào trạng thái thì vượt được | Bowling và cộng sự (2023, §7.2) |
| ràng buộc an toàn, như "xác suất va chạm không quá một ngưỡng" | trộn hai chính sách với cùng một chính sách thứ ba làm đảo thứ tự ưu tiên giữa chúng, trái tiên đề độc lập; chính sách tốt nhất có thể phải ngẫu nhiên hóa | Bowling và cộng sự (2023, §7.2); Altman (1999) |
| nhiệm vụ cho bằng tập hành vi chấp nhận được, như "luôn đi cùng một hướng" trên lưới | khi trạng thái chỉ là vị trí, không phần thưởng nào trên từng bước làm các chính sách đi một hướng có giá trị cao hơn mọi chính sách khác; khi trạng thái ghi thêm hướng vừa đi, phần thưởng $1$ cho mỗi bước đi cùng hướng bước trước làm được điều đó | Abel và cộng sự (2021, Định lý 4.1) |

Ràng buộc an toàn có một trường hợp ngay ở thế cờ $p'$ của Ví dụ 01.12. Với mục tiêu "thắng nhiều nhất mà xác suất thua không quá $\tfrac14$", trong bốn nước chỉ ô 4 thỏa ngưỡng, với $P_w=\tfrac13$. Chính sách trộn $\pi_{\text{trộn}}$ chọn ô 4 hoặc ô 6 với xác suất $\tfrac12$ mỗi ô, rồi theo $\pi_u$; nó cho

$$
P_l=\tfrac12\cdot0+\tfrac12\cdot\tfrac12=\tfrac14,\qquad P_w=\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}>\tfrac13,
$$

nên theo mục tiêu nó tốt hơn cả hai nước. Với mọi phần thưởng, kỳ vọng của lợi tức dưới chính sách trộn là trung bình của hai kỳ vọng sau ô 4 và sau ô 6:

$$
\mathbb E_{\pi_{\text{trộn}}}[G_0]=\tfrac12\,\mathbb E_{\pi_u}[G_0\mid 4]+\tfrac12\,\mathbb E_{\pi_u}[G_0\mid 6],
$$

trong đó $\mathbb E_{\pi_u}[G_0\mid a]$ là lợi tức kỳ vọng khi X đi ô $a$ rồi hai bên chọn đều. Trung bình của hai số không lớn hơn cả hai số, nên không phần thưởng nào xếp ba chính sách như mục tiêu. Bảng sau kiểm với hai cách mã hóa của Ví dụ 01.12.

| Phần thưởng (thắng, hòa, thua) | X đi ô 4 | X đi ô 6 | Chính sách trộn |
|---|---|---|---|
| $(1,0,0)$ | $\tfrac13$ | $\tfrac12$ | $\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}$ |
| $(1,0,-1)$ | $\tfrac13$ | $0$ | $\tfrac12\cdot\tfrac13+\tfrac12\cdot 0=\tfrac16$ |

Với mục tiêu nhạy rủi ro và nhiệm vụ "luôn đi cùng một hướng", mở rộng trạng thái là đủ. Với thứ tự từ điển và ràng buộc an toàn, chúng ta phải hoặc đổi mục tiêu, hoặc dùng một khung khác: phần thưởng nhiều chiều, hay ràng buộc tường minh.

**Câu hỏi tự kiểm tra.**

1. Với mỗi mục tiêu sau, giả thuyết hợp lý, phần thưởng đặt sai, hay giả thuyết không hợp lý (mục 5.4)? Vì sao?
   - (a) Một tác tử chơi cờ vua được thưởng $+1$ mỗi khi chiếu tướng và thua phần lớn các ván.
   - (b) Đến đích nhanh nhất mà xác suất va chạm không vượt một ngưỡng cho trước.
   - (c) Một robot giao hàng cần giao nhiều đơn nhất trong một ca, và được thưởng $1$ mỗi đơn giao xong.
2. Trong Tình huống 01.7, mô hình phần thưởng thuộc tác tử hay môi trường? Nêu thuộc tính quyết định.

::: solution Lời giải câu hỏi tự kiểm tra
1. (a) Phần thưởng đặt sai, như Ví dụ 01.13: mục tiêu "thắng ván" viết được bằng phần thưởng $+1$ thắng, $-1$ thua, nhưng phần thưởng chiếu tướng thưởng một cách đạt chứ không thưởng điều cần đạt. (b) Giả thuyết không hợp lý. Đây là một ràng buộc an toàn: thứ tự ưu tiên của mục tiêu đảo chiều khi trộn hai chính sách với cùng một chính sách thứ ba, nên vi phạm tiên đề độc lập (Bowling và cộng sự 2023, §7.2). (c) Giả thuyết hợp lý: lợi tức là số đơn đã giao trong ca, nên chính sách có lợi tức kỳ vọng lớn hơn giao được nhiều đơn hơn theo kỳ vọng.
2. Môi trường. Mô hình ngôn ngữ không đổi được cách mô hình phần thưởng chấm điểm trong lúc học, nên mô hình phần thưởng nằm ngoài phần tác tử điều khiển được (Định nghĩa 01.2).
:::

Mỗi hệ thống trên tìm một chính sách có lợi tức kỳ vọng lớn nhất, còn các phép tính của chương chỉ cho giá trị của một chính sách cho sẵn trên các trạng thái liệt kê được.

<!-- note-topic-id: lec-01-topic-15 -->
## Tình huống áp dụng và ứng dụng

::: application Tình huống 01.9 (Bay lượn theo cột khí nóng)
**Bài toán.** Một tàu lượn mô phỏng trong luồng khí nóng hỗn loạn cần học cách lượn lên cao, như chim bay theo cột khí nóng (Reddy và cộng sự 2016).

**Mô hình hóa và giả thiết.** Tác tử là bộ điều khiển góc nghiêng và góc tấn của tàu lượn; môi trường là luồng khí và chuyển động của tàu. Phần thưởng đơn giản nhất ghi đúng mục tiêu: cuối mỗi phiên thưởng theo độ cao thu được, phạt lớn nếu chạm đất, mọi bước khác $0$.

**Kết quả.** Với phiên có độ dài thực tế, việc học không thành công với phần thưởng đó. Phần thưởng học tốt nhất là, ở mỗi bước, một tổ hợp tuyến tính của vận tốc và gia tốc gió thẳng đứng ở bước trước (Sutton và Barto 2018, §16.8, tr. 455).

**Giới hạn.** Trường hợp này không thuộc hai loại của mục 5.4: phần thưởng đơn giản đúng mục tiêu và giả thuyết vẫn đúng, nhưng phần thưởng đến quá trễ trên phiên dài, đúng bài toán gán công của mục 3.1.
:::

<!-- note-topic-id: lec-01-topic-14 -->
## Các hệ quả của giả thuyết và các phần của học phần

Khi chấp nhận giả thuyết, mục tiêu là kỳ vọng của lợi tức, và mỗi hệ quả dưới đây đặt ra một câu hỏi.

::: remark Nhận xét 01.18 (Các hệ quả của giả thuyết phần thưởng)
- **H1.** Vì cận $\lvert G_t\rvert\le LR_{\max}$ của mục 3.2 cần $L$ hữu hạn, nên khi phiên không giới hạn độ dài, lợi tức và chính sách tốt nhất phải được định nghĩa lại.
- **H2.** Vì giá trị là kỳ vọng dưới luật của môi trường, nên biết mô hình thì giá trị tính được bằng phép tính, không cần thử, như Ví dụ 01.9.
- **H3.** Vì phần thưởng đến trễ và chỉ đánh giá hành động đã chọn (Nhận xét 01.6), nên khi không có mô hình, tác tử phải học từ kinh nghiệm: gán công (credit assignment) cho các nước trước một phần thưởng, như nước 4 của ván thắng, và cân bằng thăm dò với khai thác (exploitation), tức chọn hành động đang tốt nhất.
- **H4.** Vì mục tiêu đo qua giá trị của từng trạng thái, nên khi số trạng thái lớn, như $10^{20}$ thế cờ của backgammon (Nhận xét 01.1), giá trị phải tổng quát hóa sang trạng thái chưa gặp.
- **H5.** Vì mục tiêu là một số phụ thuộc chính sách, nên có thể chỉnh chính sách trực tiếp để số đó tăng, như mạng chính sách của AlphaGo (mục 4.1).
- **H6.** Vì giá trị là kỳ vọng dưới luật của môi trường, nên một ước lượng của luật đó, học từ dữ liệu như Ví dụ 01.11, đủ để tính giá trị bằng lập kế hoạch.
- **H7.** Vì giả thuyết xét một tác tử với một phần thưởng cho sẵn, nên phải học được khi nới hai điều đó: khi có nhiều tác tử, mỗi tác tử một phần thưởng, các tác tử khác làm môi trường đổi theo thời gian, như khi O cũng học và $\sigma$ đổi dần (Sutton và Barto 2018, Bài tập 1.1); khi mục tiêu khó viết thành số, phần thưởng phải học từ sở thích của con người, như Tình huống 01.7.
:::

Hệ quả H3 có một dạng đơn giản nhất.

::: definition Định nghĩa 01.19 (Bài toán chọn lặp lại một bước)
**Bài toán chọn lặp lại một bước** (multi-armed bandit) là trường hợp mỗi phiên chỉ gồm một hành động, chọn trong một tập hữu hạn cố định; mọi phiên bắt đầu từ cùng một tình huống; phần thưởng của mỗi hành động có một phân phối cố định chưa biết, độc lập giữa các phiên. Lợi tức của một phiên bằng phần thưởng của hành động đó, và giá trị của một hành động là kỳ vọng của phần thưởng ấy.
:::

Một hệ thống chọn một trong ba mẫu quảng cáo cho mỗi người dùng mới, không dùng thông tin về người dùng, xác suất nhấp của mỗi mẫu không đổi theo thời gian, nhận $1$ nếu người dùng nhấp và $0$ nếu không: mỗi phiên là một lần chọn từ cùng một tình huống. Khác Tình huống 01.4, mỗi người dùng chỉ được chọn một lần. Không có phần thưởng trễ, không cần gán công; chỉ còn cân bằng thăm dò với khai thác của hệ quả H3. Tình huống 01.7 không thuộc dạng này: mỗi phiên bắt đầu từ một câu lệnh mới.

![Sơ đồ ba cột nối bằng mũi tên: cột hệ quả H1 đến H7, cột bảy phần I đến VII, cột các bài 02 đến 13 thuộc mỗi phần.](img/lec-01/he-qua-cac-phan-deck.svg)

Sơ đồ trên nối mỗi hệ quả với một phần của học phần.

| Hệ quả | Phần | Câu hỏi trung tâm của phần | Bài |
|---|---|---|---|
| H1 | I. Mô hình hóa bài toán | Bài toán và lời giải tối ưu được định nghĩa thế nào? | 02 Giao diện tác tử–môi trường; 03 Phương trình Bellman |
| H2 | II. Lập kế hoạch khi biết mô hình | Biết mô hình thì tính chính sách tối ưu thế nào? | 04 Giải MDP (quá trình quyết định Markov) bằng quy hoạch động |
| H3 | III. Học phi mô hình dạng bảng | Không biết mô hình thì học giá trị và chính sách từ kinh nghiệm thế nào? | 05 Dự đoán phi mô hình; 06 Điều khiển phi mô hình |
| H4 | IV. Xấp xỉ hàm | Tổng quát hóa giá trị sang trạng thái chưa gặp thế nào? | 07 Xấp xỉ hàm; 08 Deep Q-Learning; phần Double DQN của 09 |
| H5 | V. Gradient chính sách | Đi theo gradient của lợi tức kỳ vọng thế nào cho ổn định? | phần gradient chính sách của 09; 10 TRPO và PPO |
| H6 | VI. Lập kế hoạch dựa trên mô hình | Học mô hình và lập kế hoạch cùng lúc thế nào? | 11 Lập kế hoạch dựa trên mô hình |
| H7 | VII. Vượt khung một tác tử và một phần thưởng cho sẵn | Học thế nào khi có nhiều tác tử, hoặc khi phần thưởng phải học từ sở thích của con người? | 12 Nhập môn học tăng cường đa tác tử; 13 Học từ phản hồi con người |

Các phần nới dần giả thiết: phần II biết mô hình, phần III bỏ mô hình nhưng giữ bảng giá trị, phần IV bỏ bảng, phần V tối ưu chính sách trực tiếp, phần VI học lại mô hình, phần VII bỏ khung một tác tử, một phần thưởng cho sẵn.

Các định nghĩa của chương chỉ dùng cho phiên có nhiều nhất $L$ bước và chưa nói thế nào là chính sách tốt nhất, hai câu hỏi của hệ quả H1.

## Tóm tắt chương

- Tác tử chọn $A_t\in\mathcal A(S_t)$, môi trường trả $R_{t+1}$ và $O_{t+1}$; ranh giới là giới hạn của quyền điều khiển; quan sát có thể khác trạng thái (Định nghĩa 01.2, 01.3).
- Phần thưởng đánh giá hành động đã chọn, không chỉ ra hành động đúng như nhãn: ở $p$, nước 1 và nước 4 cùng nhận $R_1=0$ (Định nghĩa 01.5, 01.7).
- Lợi tức $G_t=\sum_{k=t+1}^TR_k$ thỏa $G_t=R_{t+1}+G_{t+1}$, $G_T=0$; robot có chi phí $c=0{,}1$ cho $G_0=0{,}7$ (Định nghĩa 01.8, Mệnh đề 01.9).
- Chính sách $\pi(a\mid s)$ là phân phối trên $\mathcal A(s)$; chính sách tất định $s\mapsto\pi(s)\in\mathcal A(s)$ ứng với $\pi(a\mid s)=1$ khi $a=\pi(s)$; ở $q$, $\pi_u(6\mid q)=\tfrac12$, $\pi_d(q)=6$ (Định nghĩa 01.11, 01.12).
- Giá trị $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ gắn với chính sách: $v_{\pi_u}(q)=\tfrac12$, $v_{\pi_w}(q)=v_{\pi_d}(q)=1$; với mã hóa $(1,0,0)$, giá trị là xác suất thắng (Định nghĩa 01.13).
- Mô hình dự báo $(S_{t+1},R_{t+1})$ từ $(S_t,A_t)$; với luật và $\sigma$, kỳ vọng sau nước 1, 4, 6, 9 ở $p$ là $\tfrac23,\tfrac13,\tfrac23,1$; với $\hat\sigma$ sai, cả bốn bằng $1$ (Định nghĩa 01.15).
- Giả thuyết phần thưởng quy mục tiêu về kỳ vọng của tổng một tín hiệu vô hướng; ở $p'$, đổi $(1,0,0)$ sang $(1,0,-1)$ đổi nước đứng đầu từ ô 6 sang ô 4. Thưởng ăn quân là phần thưởng đặt sai; ràng buộc an toàn là mục tiêu giả thuyết không biểu diễn được. Bảy hệ quả H1–H7 ứng với bảy phần của học phần (Nhận xét 01.17, 01.18).
- Tám hệ thống, từ TD-Gammon, AlphaGo, DQN và quảng cáo tới robot bốn chân, xe tự hành, InstructGPT và DeepSeek-R1-Zero, đều mô tả được bằng tác tử, môi trường, hành động và phần thưởng (mục 5.3).

**Câu hỏi ôn cuối chương.**

1. Người chơi O đổi cách chơi: từ nay O luôn đánh nước thắng ngay khi có. Kỳ vọng của lợi tức sau bốn nước ở $p$, khi X tiếp theo $\pi_w$, đổi thế nào? Đại lượng nào của X phải đổi theo: chính sách, giá trị hay mô hình?
2. Khẳng định sau sai ở đâu: giá trị của thế cờ sau nước thắng bằng $1$ vì X vừa nhận phần thưởng $1$.
3. DQN (Tình huống 01.3) thay bảng giá trị bằng một mạng nơ-ron. Hệ quả nào dẫn tới việc này, và phần nào của học phần xử lý nó?

::: solution Lời giải câu hỏi ôn cuối chương
1. Sau nước 1, 4 hoặc 6, O đánh ô 9 và thắng, nên ba kỳ vọng thành $0$; nước 9 vẫn cho $1$ (Nhận xét 01.1). Môi trường đổi, nên mô hình của X phải đổi, và giá trị dưới $\pi_w$ đổi theo. $\pi_w$ không dùng $\sigma$ nên không đổi; nước có kỳ vọng lớn nhất vẫn là ô 9.
2. Phần thưởng $1$ là $R_{t+1}$ của bước cuối, nằm trong $G_t$ của thế cờ trước nước thắng. Thế cờ sau nước thắng là trạng thái kết thúc, có $G_T=0$ và giá trị $0$ (Định nghĩa 01.10, 01.13).
3. Hệ quả H4: số trạng thái quá lớn để lưu một giá trị cho mỗi trạng thái. Phần IV, Xấp xỉ hàm.
:::

## Bài tập củng cố

### Mức nhận biết

::: exercise Bài tập 01.10 (Thế cờ $p''$)
Thế cờ $p''$: X ở ô 3, 4 và 9; O ở ô 1, 5 và 7; các ô 2, 6, 8 trống. Ván này X đi trước. Phần thưởng của X theo Định nghĩa 01.10.

- (a) Xác định tác tử, môi trường, đến lượt ai đi, và tập hành động hợp lệ $\mathcal A(p'')$.
- (b) Một chương trình cho X chọn ô 5. Chương trình đó sai ở đâu?
- (c) X đánh ô 6. Xác định $R_{t+1}$, ván có kết thúc không, và giá trị của trạng thái ngay sau nước đó dưới mọi chính sách $\pi$ của X.
:::

::: hint
Kiểm tra cột 3–6–9 sau khi X đánh ô 6.
:::

::: solution
**Câu (a).** Tác tử là X; môi trường gồm bàn cờ, luật chơi và O. X đi trước và hai bên cùng có ba quân, nên bây giờ đến lượt X đi. Chưa ai thắng: mỗi đường đã đầy (1–5–9, 3–5–7, 1–4–7) có cả X lẫn O. Tập hành động hợp lệ là $\mathcal A(p'')=\{2,6,8\}$.

**Câu (b).** Ô 5 đã có quân O, nên $5\notin\mathcal A(p'')$; quy tắc đặt xác suất lên một hành động không hợp lệ, nên không phải chính sách (Định nghĩa 01.11).

**Câu (c).** Sau khi X đánh ô 6, X có ô 3, 6, 9 trên cột 3–6–9, nên X thắng: $R_{t+1}=1$ và ván kết thúc. Thế cờ đó là trạng thái kết thúc (Định nghĩa 01.10), nên giá trị của nó bằng $0$ dưới mọi $\pi$ (Định nghĩa 01.13).
:::

### Mức tính toán hoặc chứng minh

::: exercise Bài tập 01.11 (Lợi tức theo hai góc nhìn trong Tic-tac-toe)
Trong bài toán Tic-tac-toe theo Định nghĩa 01.10, phần thưởng của X là $1$ khi X thắng, $0$ khi hòa hoặc thua. Một ván kết thúc ở $T=4$, và O thắng ngay sau nước thứ tư của X.

- (a) Viết $(R_1,R_2,R_3,R_4)$ và tính $G_0,G_1,G_2,G_3,G_4$ của X.
- (b) Mô hình hóa cùng ván từ góc nhìn của O, với phần thưởng của O là $1$ khi O thắng, $0$ khi hòa hoặc thua. Tính lợi tức của O từ đầu ván.
:::

::: hint
Dùng $G_T=0$ và $G_t=R_{t+1}+G_{t+1}$, tính từ cuối về đầu.
:::

::: solution
**Câu (a).** X không thắng ở bước nào, nên $(R_1,R_2,R_3,R_4)=(0,0,0,0)$, và $G_4=G_3=G_2=G_1=G_0=0$.

**Câu (b).** Từ góc nhìn của O, O là tác tử và X thuộc môi trường. Phần thưởng của O bằng $1$ ở bước O thắng và $0$ ở các bước khác, nên lợi tức của O từ đầu ván là $1$.
:::

### Mức vận dụng

::: exercise Bài tập 01.12 (Học chơi trò chơi Atari từ ảnh màn hình)
Hệ thống DQN học chơi trò chơi Atari. Ở mỗi bước, trình giả lập trả về một khung hình màu $210\times160$; chương trình của tác tử thu nhỏ khung thành ảnh độ sáng $84\times84$, xếp chồng bốn khung gần nhất, rồi chọn một trong $4$ đến $18$ lệnh tay cầm; trình giả lập thực hiện lệnh và trả về khung kế tiếp cùng thay đổi điểm số, cắt về $+1$, $-1$ hoặc $0$ khi huấn luyện (Mnih và cộng sự 2015, Methods).

- (a) Xác định tác tử, môi trường, quan sát, hành động và phần thưởng.
- (b) Trạng thái của trò chơi gồm cả những thông tin không có trên màn hình. Nêu một lý do quan sát khác trạng thái, và vì sao xếp chồng bốn khung hình giúp ích.
- (c) DQN là phương pháp có mô hình hay phi mô hình? Vì sao tác tử phải thử các lệnh khác nhau?
:::

::: hint
So trình giả lập với Định nghĩa 01.15: tác tử có dùng nó để xét trước các diễn biến tương lai không?
:::

::: solution
**Câu (a).** Tác tử là chương trình chọn lệnh của DQN; môi trường là trình giả lập cùng trò chơi; quan sát là khung hình thô, còn chồng bốn khung do tác tử dựng từ lịch sử nên thuộc tác tử; hành động là một lệnh tay cầm; phần thưởng là thay đổi điểm số, cắt về $+1$, $-1$ hoặc $0$ khi huấn luyện.

**Câu (b).** Một khung hình cho vị trí của các vật, không cho hướng và tốc độ di chuyển; bốn khung liên tiếp cho thấy vật đã dịch chuyển thế nào.

**Câu (c).** Phi mô hình: tác tử không dùng trình giả lập để xét trước các diễn biến. Phần thưởng là phản hồi đánh giá (Định nghĩa 01.5): tác tử chỉ biết một lệnh tốt đến đâu sau khi chọn nó, nên phải có lúc chọn những lệnh chưa được ước lượng tốt nhất.
:::

::: exercise Bài tập 01.13 (Ba thành phần trong AlphaGo)
Chương trình AlphaGo chơi cờ vây trên bàn $19\times19$ bằng ba bộ phận:

- một mạng nơ-ron cho phân phối xác suất trên các nước hợp lệ từ một thế cờ;
- một mạng nơ-ron cho một số ước lượng kết quả ván từ một thế cờ khi các nước sau theo một chính sách cố định;
- một phép tìm kiếm cây mô phỏng các nước tương lai bằng luật cờ vây.

- (a) Mỗi bộ phận ứng với thành phần nào trong ba thành phần chính sách, hàm giá trị, mô hình?
- (b) AlphaGo có lập kế hoạch theo Định nghĩa 01.15 không?
:::

::: hint
Chính sách cho phân phối trên hành động; hàm giá trị cho một số; mô hình cho dự báo về điều xảy ra sau một hành động.
:::

::: solution
**Câu (a).** Mạng cho phân phối trên các nước đi là một chính sách ngẫu nhiên (Định nghĩa 01.11). Mạng thứ hai ước lượng hàm giá trị (Định nghĩa 01.13). Luật cờ vây dùng trong tìm kiếm là một mô hình (Định nghĩa 01.15).

**Câu (b).** Có. Phép tìm kiếm cây dùng luật cờ để xét các nước đi tương lai trước khi đánh, đúng định nghĩa lập kế hoạch; AlphaGo là phương pháp có mô hình.
:::

<!-- note-topic-id: lec-01-topic-16 -->
<!-- note-collapsed -->
## Đọc thêm: Khi nào giả thuyết phần thưởng đúng

### Định lý phần thưởng Markov

Phát biểu tường minh của giả thuyết phần thưởng do Michael Littman gợi ý (Sutton và Barto 2018, ghi chú thư mục của §3.2, tr. 70). Bowling, Martin, Abel và Dabney (2023) biến giả thuyết thành một phát biểu chứng minh được. Đối tượng của họ là một quan hệ sở thích trên các phân phối xác suất của lịch sử: với hai phân phối $\mu$, $\nu$ của diễn biến, người thiết kế thích $\mu$ hơn $\nu$, thích $\nu$ hơn $\mu$, hay coi hai bên như nhau. Bài nêu bốn giả thiết về cách đọc phát biểu của Sutton và Barto: mục tiêu là một quan hệ sở thích trên các phân phối của lịch sử hữu hạn; một chính sách hơn chính sách khác khi phân phối lịch sử nó tạo ra được ưu tiên từ một độ dài nào đó trở đi; "kỳ vọng của tổng tích lũy" là kỳ vọng của tổng phần thưởng nhân với hệ số chiết khấu phụ thuộc bước, có thể bằng $1$; và "hiểu thỏa đáng" nghĩa là với mỗi mục tiêu có một phần thưởng xếp các chính sách đúng như mục tiêu.

Năm tiên đề trên quan hệ sở thích gồm:

- **đầy đủ** (completeness): hai phân phối bất kỳ so sánh được;
- **bắc cầu** (transitivity): thích $\mu$ hơn $\nu$ và thích $\nu$ hơn $\rho$ thì thích $\mu$ hơn $\rho$;
- **độc lập** (independence) và **liên tục** (continuity), như ở mục 5.4;
- **bàng quan theo thời gian γ** (temporal γ-indifference), tiên đề ràng buộc sở thích giữa các lịch sử bắt đầu bằng cùng một bước.

Bốn tiên đề đầu là các tiên đề của von Neumann và Morgenstern; chúng đúng khi và chỉ khi sở thích là so sánh kỳ vọng của một hàm số $u$ trên lịch sử, gọi là hàm lợi ích (utility).

**Phát biểu** (Bowling và cộng sự 2023, Định lý 4.1). Dưới bốn giả thiết của bài, một quan hệ sở thích trên các phân phối của lịch sử thỏa năm tiên đề khi và chỉ khi tồn tại một hàm lợi ích $u$ trên lịch sử, bằng $0$ trên lịch sử rỗng, một hàm phần thưởng $r$ trên các bước và một hệ số chiết khấu phụ thuộc bước $\gamma(\tau)\in[0,1]$ sao cho sở thích là so sánh kỳ vọng của $u$, và với mọi bước $\tau$ ghép trước một lịch sử $h$,

$$
u(\tau\cdot h)=r(\tau)+\gamma(\tau)\,u(h).
$$

Hàm $r$ chỉ phụ thuộc bước vừa xảy ra, như phần thưởng của Định nghĩa 01.7. Hệ số $\gamma(\tau)$ nhân giá trị của phần lịch sử sau bước $\tau$, nên phần thưởng càng về sau càng có thể bị giảm trọng số; khai triển hệ thức dọc một phiên cho tổng các phần thưởng, mỗi phần thưởng nhân với tích các hệ số của những bước trước nó. Khi mọi $\gamma(\tau)=1$ và phiên hữu hạn, $u$ là lợi tức $G_0$ của Định nghĩa 01.8, đúng cách đo của chương này.

Định lý cho một cách kiểm các trường hợp của mục 5.4. Mục tiêu phạt theo phương sai vi phạm tiên đề thứ năm. Bài báo dựng một bài toán có ràng buộc với hai hành động $\text{trái}$, $\text{phải}$ chọn hai lần: chính sách $\pi_1$ chọn $\text{phải}$ rồi tung đồng xu giữa $\text{trái}$ và $\text{phải}$, chính sách $\pi_2$ luôn chọn $\text{trái}$, và $\pi_1$ được ưu tiên hơn $\pi_2$; trộn cả hai với cùng chính sách $\pi_3$ luôn chọn $\text{phải}$ thì thứ tự đảo, trái tiên đề độc lập. Một ví dụ tương tự vi phạm tiên đề liên tục. Với nhiều mục tiêu, bỏ tiên đề liên tục cho phép một lợi ích nhiều chiều; phần thưởng nhiều chiều biểu diễn được nhiều sở thích hơn, nhưng phải trả giá bằng việc vi phạm ít nhất một tiên đề.

### Một giả thuyết khác: "phần thưởng là đủ"

Silver, Singh, Precup và Sutton (2021) phát biểu một giả thuyết rộng hơn, rằng trí tuệ và các năng lực đi kèm có thể hiểu là phục vụ việc làm lớn phần thưởng. Giả thuyết của Sutton và Barto nói về cách viết mục tiêu của một bài toán; giả thuyết của Silver và cộng sự nói về nguồn gốc của trí tuệ. Vamplew và cộng sự (2022) phản bác giả định rằng phần thưởng đó là vô hướng và đề nghị mô hình nhiều mục tiêu tường minh.

### Chính sách tất định tốt nhất trong Tic-tac-toe

Khi $\sigma$ cố định, bài toán quan sát đầy đủ và ván dài nhiều nhất $L=5$ nước. Đi ngược từ các thế cờ kết thúc, ở mỗi thế cờ chọn một nước có kỳ vọng của lợi tức sau nước lớn nhất; các lựa chọn đó ghép thành một chính sách tất định tốt nhất đồng thời ở mọi thế cờ. Khi O là đối thủ xấu nhất cho X, Tic-tac-toe là trò chơi hữu hạn có thông tin đầy đủ: O thấy nước của X rồi mới đi, nên tung đồng xu không làm X được nhiều hơn trong trường hợp xấu nhất, và cũng có một chính sách tất định tốt nhất. Dưới $\sigma$, từ bàn trống với X đi trước, $v_{\pi_d}=\tfrac{59}{64}$, còn chính sách tốt nhất cho $\tfrac{191}{192}$. Khi O là đối thủ xấu nhất, $\pi_d$ cũng không tốt nhất: từ bàn trống, một đối thủ biết quy tắc của $\pi_d$ thắng X qua ván X 1, O 2, X 3, O 7, X 4, O 8, X 5, O 9, vì nước O 8 tạo hai đe dọa ở ô 5 và ô 9 mà $\pi_d$ chỉ chặn ô 5.

### Chính sách trên lịch sử khi quan sát một phần

Định nghĩa 01.11 gán phân phối cho từng trạng thái. Khi robot của Ví dụ 01.2 biết mình bắt đầu ở ô 1, lịch sử phân biệt được ô 1 và ô 3 dù quan sát như nhau: ở ô 1 đầu phiên, $H_0=(\text{sạch})$; ở ô 3 sau hai lần $\text{phải}$ từ ô 1, lịch sử chứa hai hành động $\text{phải}$. Khi tác tử không quan sát được trạng thái, một quy tắc tác tử thực hiện được chỉ dùng được dữ liệu nó có, tức lịch sử $H_t$ của Định nghĩa 01.3. Chính sách trên lịch sử gán cho mỗi lịch sử $h$ một phân phối $\pi(\cdot\mid h)$ trên tập hành động hợp lệ, và giá trị của $h$ dưới $\pi$ là $v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$.

Với robot bắt đầu ở ô 1, quy tắc "ba lần đầu chọn $\text{phải}$, lần thứ tư chọn $\text{hút}$" là một chính sách trên lịch sử: nó đếm số hành động trong $H_t$. Nó cho lợi tức $1$ như quy tắc "thấy $\text{sạch}$ thì $\text{phải}$, thấy $\text{bẩn}$ thì $\text{hút}$". Nếu robot bắt đầu ở ô 2 mà vẫn dùng quy tắc đếm, lần $\text{phải}$ thứ ba bị chặn ở cuối dãy, rồi robot hút ở ô 4: vẫn được rác nhưng tốn thêm một lần di chuyển. Với chi phí $c=0{,}1$ cho mỗi lần chọn $\text{phải}$, kể cả lần bị chặn, và $L=4$, lợi tức từ ô 2 dưới quy tắc đếm là $1-0{,}3=0{,}7$, còn dưới quy tắc dựa vào quan sát là $1-0{,}2=0{,}8$. Khi tác tử quan sát đầy đủ, như X trong Tic-tac-toe, lịch sử không thêm thông tin về trạng thái hiện tại.

## Hướng dẫn đọc thêm và tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press: §1.1–1.5 (tr. 1–13) cho mục 1–2 và Tic-tac-toe; Chương 2 (tr. 25) cho phản hồi đánh giá; §3.1–3.2 (tr. 47–54) và ghi chú tr. 70 cho ranh giới tác tử–môi trường và giả thuyết phần thưởng; §8.1 (tr. 159–161) cho mô hình phân phối và mô hình mẫu; §16.1, §16.5–16.8 cho mục 5.4 và Tình huống 01.9; §17.4 cho định hình phần thưởng; Bài tập 1.1 về tự chơi.
- Bài giảng gốc (2025–2026), *Reinforcement Learning and Planning*, bài 1, Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội.
- Tesauro, G. (1995), "Temporal difference learning and TD-Gammon", *Communications of the ACM* 38(3), tr. 58–68.
- Mnih, V. và cộng sự (2015), "Human-level control through deep reinforcement learning", *Nature* 518(7540), tr. 529–533.
- Silver, D. và cộng sự (2016), "Mastering the game of Go with deep neural networks and tree search", *Nature* 529(7587), tr. 484–489.
- Theocharous, G., Thomas, P. S. và Ghavamzadeh, M. (2015), "Personalized ad recommendation systems for life-time value optimization with guarantees", *Proceedings of IJCAI 2015*, tr. 1806–1811.
- Ouyang, L. và cộng sự (2022), "Training language models to follow instructions with human feedback", *Advances in Neural Information Processing Systems* 35, arXiv:2203.02155, §3.5.
- Hwangbo, J. và cộng sự (2019), "Learning agile and dynamic motor skills for legged robots", *Science Robotics* 4(26), eaau5872.
- Kendall, A. và cộng sự (2019), "Learning to drive in a day", *Proceedings of the IEEE International Conference on Robotics and Automation (ICRA) 2019*, arXiv:1807.00412.
- DeepSeek-AI (2025), "DeepSeek-R1: Incentivizing reasoning capability in LLMs via reinforcement learning", arXiv:2501.12948, §2.2.
- Reddy, G., Celani, A., Sejnowski, T. J. và Vergassola, M. (2016), "Learning to soar in turbulent environments", *Proceedings of the National Academy of Sciences* 113(33), tr. E4877–E4884.
- Clark, J. và Amodei, D. (2016), "Faulty reward functions in the wild", blog OpenAI, 21/12/2016, https://openai.com/index/faulty-reward-functions/.
- Skalse, J., Howe, N. H. R., Krasheninnikov, D. và Krueger, D. (2022), "Defining and characterizing reward hacking", *Advances in Neural Information Processing Systems* 35, arXiv:2209.13085.
- Vamplew, P. và cộng sự (2022), "Scalar reward is not enough: a response to Silver, Singh, Precup and Sutton (2021)", *Autonomous Agents and Multi-Agent Systems* 36, bài 41, arXiv:2112.15422.
- Bowling, M., Martin, J. D., Abel, D. và Dabney, W. (2023), "Settling the reward hypothesis", *Proceedings of the 40th International Conference on Machine Learning*, PMLR 202, tr. 3003–3020, arXiv:2212.10420.
- Abel, D. và cộng sự (2021), "On the expressivity of Markov reward", *Advances in Neural Information Processing Systems* 34, arXiv:2111.00876.
- Altman, E. (1999), *Constrained Markov Decision Processes*, Chapman & Hall/CRC.
- Silver, D., Singh, S., Precup, D. và Sutton, R. S. (2021), "Reward is enough", *Artificial Intelligence* 299, 103535.
- Giáo trình *Học máy thống kê*, chương Học tăng cường: thuật ngữ tiếng Việt và giọng kể.
