# Bài tập Bài 01 — Giới thiệu Học tăng cường

Tệp gồm bốn bài, Bài tập 01.14–01.17, đánh số tiếp theo mười ba bài tập của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-01/lecture-note.md&deck=lecture-01-gioi-thieu-hoc-tang-cuong.html) (Bài tập 01.1–01.13) và không lặp đề bài nào của ghi chú. Cả bốn bài lấy từ bài tập cuối §1.5 của Sutton và Barto (2018) và nói về người chơi Tic-tac-toe có học của mục đó. Mỗi bài ghi số bài, mục và trang in của sách, và dữ kiện được chép lại trong khối đề. Lời giải dùng các định nghĩa, ví dụ và nhận xét của ghi chú, dẫn bằng số hiệu. Cả bốn bài ở mức vận dụng vào bài toán Học tăng cường (reinforcement learning). Bảng dưới ghi, cho mỗi bài, mạch của bộ trang chiếu dạy phần kiến thức cuối cùng bài đó cần; bài của ghi chú đứng sau chữ "ghi chú".

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 2. Tác tử, môi trường và tín hiệu học | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/2/1) | ghi chú: 01.1, 01.2 |
| 3. Phần thưởng và lợi tức | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/3/1) | ghi chú: 01.3, 01.4, 01.11 |
| 4. Chính sách, hàm giá trị và mô hình | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/4/1) | 01.14, 01.15, 01.16; ghi chú: 01.5, 01.6, 01.7, 01.8, 01.10 |
| 5. Ứng dụng của Học tăng cường | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/5/1) | ghi chú: 01.12, 01.13 |
| 6. Giả thuyết phần thưởng và các phần của học phần | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/6/1) | 01.17; ghi chú: 01.9 |

## Hướng dẫn và ký hiệu

Ký hiệu, quy ước và số hiệu theo ghi chú bài giảng Bài 01. Số thập phân viết bằng dấu phẩy, chẳng hạn $0{,}5$.

**Bàn cờ và các thế cờ dùng chung.**

- Bàn $3\times3$, ô đánh số 1 đến 9 theo hàng, từ trái sang phải và từ trên xuống dưới; nước $a$ là nước đánh ô $a$.
- Tám đường thẳng hàng: ba hàng 1–2–3, 4–5–6, 7–8–9; ba cột 1–4–7, 2–5–8, 3–6–9; hai đường chéo 1–5–9, 3–5–7.
- Thế cờ $p$ (Ví dụ 01.1): X ở ô 3, 5; O ở ô 2, 7, 8; các ô 1, 4, 6, 9 trống; đến phiên X. O đe dọa đường 7–8–9 ở ô 9.
- Thế cờ sau nước đi (afterstate) $\tilde s$ là thế cờ ngay sau nước của X, đến phiên O (Định nghĩa 01.10). $\tilde s_a$ là thế cờ sau nước đi khi X đánh ô $a$ từ $p$; chẳng hạn $\tilde s_1$ có X ở ô 1, 3, 5, O ở ô 2, 7, 8 và các ô 4, 6, 9 trống.

**Bài toán Tic-tac-toe** (Định nghĩa 01.10).

- Tác tử là người chơi X; môi trường gồm bàn cờ, luật chơi và người chơi O.
- O chọn nước theo một quy tắc ngẫu nhiên cố định $\sigma(\cdot\mid\tilde s)$ trên các ô trống của $\tilde s$; khi đề không nói khác, $\sigma$ chọn đều. Ký hiệu $\hat\sigma$ giữ nghĩa của ghi chú: giả thiết sai "O luôn đánh ô trống có số nhỏ nhất" (Ví dụ 01.10).
- Phần thưởng của X là $1$ ở chuyển X thắng và $0$ ở mọi chuyển khác, nên lợi tức của một ván bằng $1$ khi X thắng và $0$ khi hòa hoặc thua. Với một chính sách $\pi$ của X, giá trị $v_\pi(s)$ của một thế cờ $s$ đến phiên X là kỳ vọng của lợi tức, tức xác suất X thắng từ $s$ khi X theo $\pi$ (Định nghĩa 01.13, mục 4.2).

**Xác suất thắng khi X chơi tốt nhất.** Khi cách chơi của O đã biết, đây là xác suất thắng lớn nhất X đạt được từ một thế cờ, đến phiên X hay đến phiên O. Nó tính bằng phép liệt kê cây trò chơi của mục 1.2, thêm một bước lấy lớn nhất ở nút của X, đi từ lá lên:

- lá nhận số $1$ nếu X thắng, $0$ nếu không;
- nút đến phiên O nhận trung bình các số của nút con, theo xác suất O đánh mỗi ô;
- nút đến phiên X nhận số lớn nhất trong các số của nút con.

Phép tính dùng luật chơi và cách chơi của O làm mô hình của môi trường, nên là lập kế hoạch (Định nghĩa 01.15). Sau nước 1, 4, 6, 9 ở $p$:

- khi O chọn đều, xác suất thắng khi X chơi tốt nhất là $\tfrac23,\tfrac13,\tfrac23,1$, trùng bốn kỳ vọng của Ví dụ 01.9;
- khi O luôn đánh nước thắng ngay nếu có, bốn xác suất là $0,0,0,1$ (Nhận xét 01.1).

**Người chơi Học tăng cường của §1.5** (Sutton và Barto 2018, tr. 8–10). Cả bốn bài nói về người chơi X sau.

- **Bảng ước lượng.** X giữ một bảng, mỗi thế cờ sau nước đi một số: ước lượng hiện tại của xác suất X thắng từ thế cờ đó. Bảng thuộc tác tử, vì X tự ghi và tự sửa nó (mục 2.2).
- **Khởi tạo.** Ước lượng bằng $1$ ở thế cờ X có ba quân thẳng hàng, $0$ ở thế cờ bàn đầy mà X không thắng, $0{,}5$ ở mọi thế cờ khác.
- **Chọn nước.** Ở mỗi phiên, X tra bảng ở thế cờ sau mỗi nước hợp lệ. Phần lớn các phiên, X đánh nước có ước lượng lớn nhất, gọi là nước tham lam (greedy move). Thỉnh thoảng X chọn ngẫu nhiên một trong các nước còn lại, gọi là nước thăm dò (exploratory move), để đi tới những thế cờ có thể không bao giờ gặp nếu chỉ đánh nước tham lam.
- **Sửa bảng.** Sau mỗi nước tham lam, ước lượng của thế cờ sau nước trước đó của X được kéo một phần về phía ước lượng của thế cờ vừa tới. Thế cờ X thắng giữ ước lượng $1$, nên nước thắng kéo thế cờ trước nó về phía $1$. Khi O thắng hoặc ván hòa sau nước của O, thế cờ sau nước cuối của X được kéo một phần về phía $0$. Nước thăm dò không kéo theo lần sửa nào: thế cờ trước nước thăm dò giữ nguyên ước lượng. Luật kéo về phía $0$ vẫn áp dụng khi nước cuối của X là nước thăm dò. Kết quả của một ván đi vào bảng qua thế cờ cuối của ván, rồi lan dần về các thế cờ đầu ván qua nhiều ván.
- **Bài toán như đã phát biểu** (tr. 8). O là một người chơi không hoàn hảo, đôi khi đi sai và để X thắng; với X, hòa và thua xấu như nhau. X cần tìm ra chỗ sai trong cách chơi của O và làm lớn xác suất thắng.

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 01.14. Chơi luôn tham lam

**Mức độ:** vận dụng; mục tiêu học tập 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 1.3, §1.5, trang 12–13.

::: exercise Bài tập 01.14 (Chơi luôn tham lam)
Người chơi Học tăng cường X của Tic-tac-toe giữ một bảng ước lượng xác suất thắng cho mỗi thế cờ ngay sau nước của mình, khởi tạo bằng $1$ ở thế cờ X đã có ba quân thẳng hàng, $0$ ở thế cờ bàn đầy mà X không thắng và $0{,}5$ ở mọi thế cờ khác. Người chơi không tham lam phần lớn các phiên đánh nước có ước lượng lớn nhất và thỉnh thoảng đánh một nước thăm dò, chọn ngẫu nhiên trong các nước còn lại. Sau mỗi nước không thăm dò, ước lượng của thế cờ sau nước trước đó của X được kéo một phần về phía ước lượng của thế cờ vừa tới. Thế cờ X thắng giữ ước lượng $1$, nên nước thắng kéo thế cờ trước nó về phía $1$; khi O thắng hoặc ván hòa sau nước của O, thế cờ sau nước cuối của X được kéo một phần về phía $0$, kể cả khi nước cuối đó là nước thăm dò. Đối thủ O chơi theo một quy tắc cố định.

Giả sử người chơi Học tăng cường tham lam (greedy), tức luôn đánh nước dẫn tới thế cờ mà nó đánh giá tốt nhất.

- (a) Xác định xem người chơi tham lam có thể học chơi tốt hơn, hoặc kém hơn, người chơi không tham lam hay không.
- (b) Nêu những vấn đề có thể xảy ra.
:::

::: hint Gợi ý Bài tập 01.14
Ước lượng của một thế cờ chỉ được sửa khi ván đi qua thế cờ đó. Ở thế cờ $p$ (X ở ô 3, 5; O ở ô 2, 7, 8; đến phiên X), so ước lượng của $\tilde s_1$ với ước lượng $0{,}5$ của $\tilde s_9$ sau mỗi ván thắng và mỗi ván thua bắt đầu bằng nước 1.
:::

::: solution Lời giải Bài tập 01.14
Lời giải dùng thế cờ $p$: X ở ô 3, 5; O ở ô 2, 7, 8; các ô 1, 4, 6, 9 trống; đến phiên X. Mọi ván bắt đầu từ $p$, O chọn đều, và khi nhiều nước cùng ước lượng, X chọn ô số nhỏ nhất (quy tắc phá hòa). Xác suất thắng khi X chơi tốt nhất sau nước 1, 4, 6, 9 là $\tfrac23,\tfrac13,\tfrac23,1$.

**Câu (a).** Có thể cả hai.

**Kém hơn.** Người chơi tham lam chỉ sửa ước lượng của những thế cờ nó đi qua, nên nước nó chưa từng đánh giữ ước lượng ban đầu.

- **Ván đầu.** Bốn thế cờ $\tilde s_1,\tilde s_4,\tilde s_6,\tilde s_9$ cùng bắt đầu ở $0{,}5$, nên X đánh ô 1.
- **Các ván bắt đầu bằng ô 1.** Sau ô 1, O đánh ô 4 hoặc ô 6 thì X đánh ô 9 (thế cờ thắng có ước lượng $1$, lớn nhất) và thắng bằng đường 1–5–9; ước lượng của $\tilde s_1$ bị kéo về phía $1$. O đánh ô 9 thì O thắng; ước lượng của $\tilde s_1$ bị kéo về phía $0$.
- **Chừng nào ước lượng của $\tilde s_1$ còn trên $0{,}5$,** X đánh ô 1, ván không đi qua $\tilde s_9$, và ước lượng $0{,}5$ của $\tilde s_9$ không được sửa.

Một chuỗi ván cụ thể dẫn tới kẹt: mỗi lần kéo đi một phần mười khoảng cách, nên một ván thắng đổi ước lượng $u$ thành $u+\tfrac{1-u}{10}$, một ván thua đổi $u$ thành $0{,}9\,u$. Giả sử các ván lặp mẫu thắng, thắng, thua, đúng tần suất thắng $\tfrac23$ sau nước 1:

| Ván | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
|---|---|---|---|---|---|---|
| Kết quả | thắng | thắng | thua | thắng | thắng | thua |
| Ước lượng của $\tilde s_1$ sau ván | $0{,}55$ | $0{,}595$ | $0{,}5355$ | $0{,}582$ | $0{,}6238$ | $0{,}5614$ |

Qua một vòng thắng, thắng, thua, ước lượng sau ván thua đổi từ $u$ thành

$$
\begin{aligned}
0{,}9\big(1-0{,}81\,(1-u)\big)&=0{,}9-0{,}729+0{,}729\,u\\
&=0{,}171+0{,}729\,u .
\end{aligned}
$$

Với $u\ge0{,}5$, số mới không nhỏ hơn $0{,}171+0{,}729\cdot0{,}5\approx0{,}536$, và các ước lượng sau ván thắng còn lớn hơn. Vậy theo chuỗi ván này, ước lượng của $\tilde s_1$ luôn trên $0{,}5$, X đánh ô 1 ở mọi ván và thắng từ $p$ với xác suất $\tfrac23$, trong khi nước 9 cho xác suất $1$.

Kẹt không chắc chắn xảy ra. Ba hoặc bốn ván thua liền kéo ước lượng của $\tilde s_1$ xuống dưới $0{,}5$, chẳng hạn $0{,}6238\cdot0{,}9^3\approx0{,}455$; khi đó X chuyển sang ô 4, rồi có thể sang ô 6 và ô 9. Với phần kéo cố định, một chuỗi thua liền như vậy sớm muộn sẽ đến, nên kẹt lâu dài cần phần kéo giảm dần. Khi phần kéo giảm dần qua các ván, một chuỗi thua về sau kéo ước lượng xuống ít hơn, nên X có thể không bao giờ thử ô 9.

Người chơi không tham lam có lúc đánh ô 9 bằng một nước thăm dò. Sau ô 9, mọi nước trả lời của O để lại cho X một nước thắng, nên ở nước tham lam kế tiếp, ước lượng của $\tilde s_9$ bị kéo về phía $1$ và ô 9 có thể trở thành nước tham lam.

**Tốt hơn.** Khi bảng đã xếp đúng thứ tự các nước, người chơi tham lam đánh nước tốt nhất ở mọi phiên, còn người chơi không tham lam vẫn có lúc đánh nước thăm dò. Ở $p$, khi ô 9 đã đứng đầu bảng, mỗi nước thăm dò là ô 1, 4 hoặc 6, với xác suất thắng khi X chơi tốt nhất về sau là $\tfrac23$, $\tfrac13$, $\tfrac23$, đều nhỏ hơn $1$. Ở những ván đó, người chơi tham lam thắng nhiều hơn.

**Câu (b).** Các vấn đề có thể xảy ra:

- **Kẹt ở một nước kém.** Như ở câu (a), một nước có ước lượng đủ cao có thể giữ vị trí đầu, và nước tốt hơn có thể không bao giờ được thử. Phần thưởng chỉ đánh giá nước đã chọn (Nhận xét 01.6), nên X chỉ biết ô 9 tốt hơn sau khi đánh ô 9.
- **Không có dữ liệu ở những thế cờ không đi tới.** Hành động quyết định dữ liệu về sau (Nhận xét 01.6): chừng nào X còn đánh ô 1 ở $p$, X không gặp các thế cờ sau ô 9, và bảng không có thông tin nào về chúng.
- **Kết quả phụ thuộc giá trị khởi tạo và quy tắc phá hòa.** Ô 1 được thử đầu tiên ở $p$ chỉ vì quy tắc phá hòa chọn ô nhỏ nhất. Với quy tắc chọn ô lớn nhất, X đánh ô 9 ngay ván đầu, thắng, ước lượng của $\tilde s_9$ tăng lên trên $0{,}5$, và X giữ ô 9 ở các ván sau.

Với một bảng cố định, người chơi tham lam theo một chính sách tất định (Định nghĩa 01.12): mỗi thế cờ ứng với đúng một nước. Người chơi không tham lam theo một chính sách ngẫu nhiên (Định nghĩa 01.11), và phần ngẫu nhiên của nó phục vụ thăm dò, lý do thứ nhất ở mục 4.1 cho dạng ngẫu nhiên: muốn biết một nước tốt đến đâu, tác tử phải có lúc chọn nước đó.

**Kiểm tra lại.** Ở ván đầu, bốn ước lượng ở $p$ đều bằng $0{,}5$: không thế cờ nào trong $\tilde s_1,\tilde s_4,\tilde s_6,\tilde s_9$ có ba quân X thẳng hàng hay bàn đầy; chẳng hạn ba quân X của $\tilde s_9$ ở ô 3, 5, 9 không nằm trên một đường. Ba lỗi thường gặp:

- kết luận người chơi tham lam chắc chắn kẹt ở ô 1: một chuỗi thua liền đủ dài đẩy nó sang nước khác;
- kết luận người chơi tham lam luôn kém hơn: khi bảng đã đúng thứ tự, nó thắng nhiều hơn;
- kết luận người chơi tham lam không học được gì: nó vẫn sửa ước lượng của các thế cờ nó đi qua, như $\tilde s_1$.
:::

### Bài tập 01.15. Tự chơi

**Mức độ:** vận dụng; mục tiêu học tập 1 và 5.

**Nguồn:** Sutton và Barto (2018), Bài tập 1.1, §1.5, trang 12.

::: exercise Bài tập 01.15 (Tự chơi)
Người chơi Học tăng cường của Tic-tac-toe giữ một bảng ước lượng xác suất thắng cho mỗi thế cờ ngay sau nước của mình, khởi tạo bằng $1$ ở thế cờ nó có ba quân thẳng hàng, $0$ ở thế cờ bàn đầy mà nó không thắng và $0{,}5$ ở mọi thế cờ khác. Phần lớn các phiên, nó đánh nước có ước lượng lớn nhất; thỉnh thoảng nó đánh một nước thăm dò, chọn ngẫu nhiên trong các nước còn lại. Sau mỗi nước không thăm dò, ước lượng của thế cờ sau nước trước đó của nó được kéo một phần về phía ước lượng của thế cờ vừa tới. Thế cờ nó thắng giữ ước lượng $1$; khi đối thủ thắng hoặc ván hòa sau nước của đối thủ, thế cờ sau nước cuối của nó được kéo một phần về phía $0$, kể cả khi nước cuối đó là nước thăm dò.

Giả sử, thay vì chơi với một đối thủ cố định chọn nước theo một quy tắc ngẫu nhiên không đổi (random opponent), thuật toán Học tăng cường trên chơi với chính nó, cả hai bên cùng học. Cách học này gọi là tự chơi (self-play).

- (a) Dự đoán điều xảy ra trong trường hợp này.
- (b) Xác định xem thuật toán có học được một chính sách chọn nước khác không.
:::

::: hint Gợi ý Bài tập 01.15
Với mỗi bên, xác định tác tử và môi trường, rồi xét môi trường có đổi theo thời gian không. Ở câu (b), so một đối thủ chọn đều với một đối thủ luôn đánh nước thắng ngay khi có, ở một thế cờ mà O đe dọa thắng ở nước sau.
:::

::: solution Lời giải Bài tập 01.15
Ta xét trường hợp bên X và bên O mỗi bên giữ một bảng riêng.

**Câu (a).**

- **Tác tử và môi trường.** Theo Định nghĩa 01.2, tác tử chỉ gồm phần nó điều khiển được. Với bên X, tác tử là X cùng bảng của X; môi trường gồm bàn cờ, luật chơi và bên O, kể cả bảng của O. Với bên O, hai vai đổi ngược. Hai bên dùng cùng một thuật toán nhưng không điều khiển nước của nhau, nên mỗi bên thuộc môi trường của bên kia.
- **Môi trường đổi theo thời gian.** O chọn nước theo bảng của O, và bảng đó được sửa sau mỗi ván. Quy tắc $\sigma$ của Định nghĩa 01.10 vì thế không còn cố định: luật của môi trường mà X gặp đổi từ ván này sang ván khác. Định nghĩa 01.13 xác định giá trị khi luật của môi trường cố định, nên con số mà bảng của X cần ước lượng, xác suất X thắng trước O, đổi theo bảng của O, và ngược lại. Mỗi bên học một mục tiêu di động.
- **Ví dụ ở $p$.** Bảng của O khởi tạo bằng $1$ ở thế cờ O có ba quân thẳng hàng, nên ngay từ ván đầu, nước tham lam của O là nước thắng ngay khi có. Sau nước 1, 4 hoặc 6 của X ở $p$, ô 9 còn trống, và O đánh ô 9 thì thắng bằng đường 7–8–9. Khi X chơi tốt nhất về sau, xác suất X thắng sau ba nước đó là $\tfrac23,\tfrac13,\tfrac23$ trước O chọn đều, và cả ba bằng $0$ trước O luôn đánh nước thắng ngay khi có (Nhận xét 01.1). Ước lượng mà X học được ở $\tilde s_1$, $\tilde s_4$, $\tilde s_6$ khi tự chơi vì thế khác hẳn khi gặp O chọn đều.

Bảng của mỗi bên ước lượng xác suất thắng trước bên kia đúng như bên kia đang chơi, nên nước tham lam của mỗi bên là nước tốt trước cách chơi hiện tại của bên kia; khi bên kia sửa bảng, nước đó có thể hết tốt. Nếu đến một lúc cả hai bảng thôi đổi, từ đó mỗi bên gặp một đối thủ cố định như ở §1.5. Một người chơi giỏi có thể chơi để không bao giờ thua (Sutton và Barto 2018, §1.5, tr. 8); nếu cả hai bên học được cách chơi như vậy, mọi ván không có nước thăm dò kết thúc hòa.

Tự chơi là trường hợp của hệ quả H7 (Nhận xét 01.18): các tác tử khác làm môi trường đổi theo thời gian, và phần VII của học phần xét trường hợp này. TD-Gammon (Tình huống 01.1) và AlphaGo (Tình huống 01.2) đều học qua tự chơi.

**Câu (b).** Có thể khác. Chính sách học được là chính sách tốt trước một đối thủ cụ thể. Trước một đối thủ không hoàn hảo, nước tốt có thể dựa vào chính các nước sai của đối thủ đó: người chơi của §1.5 học được cách giăng bẫy nhiều nước trước một đối thủ thiển cận (Sutton và Barto 2018, tr. 11). Khi tự chơi, đối thủ cũng học để thắng, nên những nước chỉ tốt nhờ nước sai của đối thủ không còn tốt.

Xét thế cờ $r$: O ở ô 4, 5; X ở ô 8; các ô 1, 2, 3, 6, 7, 9 trống; đến phiên X. O đe dọa đường 4–5–6 ở ô 6, còn X chưa có nước thắng ngay. Ta so nước 9 với nước chặn ô 6 trước hai đối thủ, tính xác suất thắng khi X chơi tốt nhất về sau, từ lá lên như ở mục "Hướng dẫn và ký hiệu". Ở mỗi nút đến phiên O, xác suất của các ô trống theo cách chơi của đối thủ đang xét.

**O chọn đều, nước 9.** Sau nước 9, X đe dọa đường 7–8–9 ở ô 7, và còn năm ô trống 1, 2, 3, 6, 7, mỗi ô với xác suất $\tfrac15$:

- O đánh ô 1, 2 hoặc 3: X đánh ô 7 và thắng; xác suất thắng $1$;
- O đánh ô 6: O thắng bằng đường 4–5–6; xác suất thắng $0$;
- O đánh ô 7: O đe dọa ba đường 1–4–7, 3–5–7, 4–5–6 ở ô 1, 3, 6, X chỉ chặn được một ô. Chặn ô 3 thì X có đường 3–6–9 chờ ô 6; O chọn đều ô 1, 2, 6 và chỉ ô 2 để X thắng; xác suất thắng $\tfrac13$, và chặn ô 6 cũng cho $\tfrac13$.

Xác suất thắng sau nước 9 là $\tfrac15\big(1+1+1+0+\tfrac13\big)=\tfrac23$.

**O chọn đều, nước 6.** Sau nước 6, X chưa có đường đe dọa nào, O cũng không, và còn năm ô trống 1, 2, 3, 7, 9, mỗi ô với xác suất $\tfrac15$:

- O đánh ô 1: O đe dọa 1–4–7 ở ô 7 và 1–5–9 ở ô 9. X chặn ô 7, có đường 7–8–9 chờ ô 9; O chọn đều ô 2, 3, 9 và chỉ ô 9 làm O thắng; xác suất thắng $\tfrac23$;
- O đánh ô 2: O không đe dọa. X đánh ô 9, có hai đường 3–6–9 và 7–8–9 chờ ô 3 và ô 7; O chặn được một; xác suất thắng $1$;
- O đánh ô 3: O đe dọa 3–5–7 ở ô 7. X chặn ô 7, có đường 7–8–9 chờ ô 9; O chọn đều ô 1, 2, 9; O đánh ô 9 thì X không còn đường thắng; xác suất thắng $\tfrac23$;
- O đánh ô 7: O đe dọa 1–4–7 ở ô 1 và 3–5–7 ở ô 3. X chặn ô 3, có đường 3–6–9 chờ ô 9; O chọn đều ô 1, 2, 9, ô 1 làm O thắng, ô 9 làm X hết đường thắng; xác suất thắng $\tfrac13$. Chặn ô 1 cho $0$: X chỉ còn đặt được một quân, và không đường nào của X đã có hai quân với ô thứ ba trống;
- O đánh ô 9: O đe dọa 1–5–9 ở ô 1. X phải chặn ô 1; ba ô trống còn lại 2, 3, 7 lần lượt cho O, X, O, nên X chỉ đặt thêm một quân và không hoàn thành đường nào; xác suất thắng $0$.

Xác suất thắng sau nước 6 là $\tfrac15\big(\tfrac23+1+\tfrac23+\tfrac13+0\big)=\tfrac8{15}$, nhỏ hơn $\tfrac23$ của nước 9.

**O luôn đánh nước thắng ngay khi có, nếu không thì chọn đều.** Bên O tự chơi có tính chất này ngay từ ván đầu, trừ ở nước thăm dò.

- Sau mọi nước khác ô 6, X mới có hai quân nên chưa thắng, ô 6 còn trống, và O đánh ô 6 thì thắng; xác suất thắng $0$.
- Sau nước chặn ô 6, O không có nước thắng ngay nên chọn đều năm ô 1, 2, 3, 7, 9. Năm nút con như ở trên, trừ hai chỗ: sau O đánh ô 1 hoặc ô 7, O có hai đường đe dọa, X chặn một và O đánh ô còn lại để thắng. Xác suất thắng là $\tfrac15\big(0+1+\tfrac23+0+0\big)=\tfrac13$.

Trước O chọn đều, nước 9 tốt hơn nước chặn ô 6, nên người chơi học trước O chọn đều không chọn ô 6 ở $r$. Trước một O biết thắng ngay mà vẫn còn đi sai, như bên O đang học, chỉ nước chặn ô 6 cho xác suất thắng dương, nên X phải học chặn ô 6. Hai chính sách khác nhau ở $r$. Ở $p$ thì hai chính sách giống nhau: trước cả hai đối thủ, nước 9 cho xác suất thắng $1$.

**Kiểm tra lại.** Sau khi X đánh ô 9 ở $r$, các ô trống là 1, 2, 3, 6, 7, nên xác suất O chọn đều đánh trúng ô 6 bằng $\tfrac15$. Ba lỗi thường gặp:

- coi bên kia là một phần của tác tử vì hai bên dùng cùng một thuật toán: mỗi bên chỉ điều khiển nước của mình;
- dùng lại bốn xác suất $\tfrac23,\tfrac13,\tfrac23,1$ của O chọn đều cho trường hợp tự chơi: trước một O biết thắng ngay, ba số đầu bằng $0$;
- trả lời "không khác" chỉ vì ở $p$ hai chính sách cùng chọn ô 9: chính sách là quy tắc chọn nước ở mọi thế cờ (Định nghĩa 01.11), và ở $r$ hai chính sách khác nhau.
:::

### Bài tập 01.16. Đối xứng

**Mức độ:** vận dụng; mục tiêu học tập 5.

**Nguồn:** Sutton và Barto (2018), Bài tập 1.2, §1.5, trang 12.

::: exercise Bài tập 01.16 (Đối xứng)
Bàn Tic-tac-toe $3\times3$ có ô đánh số 1 đến 9 theo hàng, từ trái sang phải và từ trên xuống dưới. Người chơi Học tăng cường X giữ một bảng ước lượng xác suất thắng cho mỗi thế cờ ngay sau nước của mình, khởi tạo bằng $1$ ở thế cờ X đã thắng, $0$ ở thế cờ bàn đầy mà X không thắng và $0{,}5$ ở mọi thế cờ khác. Phần lớn các phiên, X đánh nước có ước lượng lớn nhất, thỉnh thoảng đánh một nước thăm dò. Sau mỗi nước không thăm dò, ước lượng của thế cờ sau nước trước đó của X được kéo một phần về phía ước lượng của thế cờ vừa tới; thế cờ X thắng giữ ước lượng $1$; khi O thắng hoặc ván hòa sau nước của O, thế cờ sau nước cuối của X được kéo một phần về phía $0$, kể cả khi nước cuối đó là nước thăm dò.

Bàn cờ có tám phép đối xứng (symmetry): bốn phép quay quanh tâm, $0^\circ$, $90^\circ$, $180^\circ$, $270^\circ$, và bốn phép lật qua hàng giữa, cột giữa và hai đường chéo. Phép quay $180^\circ$ đưa ô $i$ tới ô $10-i$.

Nhiều thế cờ Tic-tac-toe trông khác nhau nhưng thực chất là một, do đối xứng.

- (a) Nêu cách sửa quá trình học trên để tận dụng điều này.
- (b) Nêu những điểm mà thay đổi đó cải thiện quá trình học.
- (c) Giả sử đối thủ không tận dụng đối xứng. Xác định xem khi đó X có nên tận dụng đối xứng không.
- (d) Xác định xem các thế cờ tương đương qua đối xứng có nhất thiết cùng giá trị không.
:::

::: hint Gợi ý Bài tập 01.16
Ở câu (c) và (d), so xác suất thắng khi X chơi tốt nhất ở hai thế cờ đối xứng, trước một đối thủ cụ thể. Xét một đối thủ chọn nước theo số hiệu của ô, vì số hiệu đổi qua phép đối xứng.
:::

::: solution Lời giải Bài tập 01.16
**Câu (a).** Gộp mỗi lớp thế cờ là ảnh của nhau qua tám phép đối xứng thành một mục của bảng. Mỗi lớp có một đại diện cố định, chẳng hạn thế cờ đứng đầu theo thứ tự từ điển khi viết bàn cờ thành chuỗi chín ký tự. Khi tra hay sửa ước lượng của một thế cờ, X dùng mục của đại diện. Hai nước dẫn tới hai thế cờ cùng lớp vì thế luôn có cùng ước lượng.

**Câu (b).** Thay đổi cải thiện hai điểm.

- **Bảng nhỏ hơn.** Giả sử X luôn đi trước. Chín thế cờ sau nước đầu của X gộp thành ba lớp: X ở góc, X ở cạnh, X ở tâm. Để đếm cả bảng, duyệt mọi ván từ bàn trống, dừng khi có người thắng hoặc bàn đầy, ghi mọi thế cờ ngay sau nước của X, kể cả thế cờ kết thúc, rồi xếp hai thế cờ vào cùng lớp khi một thế cờ là ảnh của thế cờ kia qua một trong tám phép đối xứng. Phép duyệt này làm bằng máy cho $2\,739$ thế cờ, gộp thành $383$ lớp. Theo số quân X trên bàn:

  | Số quân X | $1$ | $2$ | $3$ | $4$ | $5$ |
  |---|---:|---:|---:|---:|---:|
  | Số thế cờ | $9$ | $252$ | $1\,260$ | $1\,140$ | $78$ |
  | Số lớp | $3$ | $38$ | $174$ | $153$ | $15$ |

  Hai cột đầu của hàng "Số thế cờ" kiểm được bằng tay: một quân X có $9$ vị trí; hai quân X và một quân O chưa ai thắng có $\binom92\cdot7=252$ cách đặt.
- **Mỗi mục nhận nhiều lần sửa hơn.** Mục của một lớp được sửa mỗi khi ván đi qua bất kỳ thế cờ nào của lớp, nên kinh nghiệm ở một thế cờ dùng được ngay cho các thế cờ đối xứng mà X chưa gặp.

**Câu (c).** Giá trị theo Định nghĩa 01.13 là kỳ vọng của lợi tức dưới một chính sách của X và dưới luật của môi trường, và luật đó chứa cách chơi $\sigma$ của O. Ở câu (c) và (d), "giá trị" của một thế cờ được hiểu là xác suất thắng khi X chơi tốt nhất; con số này phụ thuộc cách chơi của O. Hai thế cờ đối xứng chắc chắn cùng xác suất thắng khi X chơi tốt nhất nếu cách chơi của O không đổi qua phép đối xứng, tức O trả lời thế cờ ảnh bằng ảnh của nước nó trả lời thế cờ gốc. O chọn đều thỏa điều này. Một đối thủ không tận dụng đối xứng có thể không thỏa, và khi đó hai thế cờ đối xứng có thể có xác suất thắng khác nhau, như ở câu (d). Gộp hai thế cờ như vậy buộc X dùng một ước lượng cho hai con số khác nhau, và X không còn khai thác được chỗ khác nhau đó. Vậy X chỉ nên gộp khi cách chơi của O không đổi qua phép đối xứng. Khi chưa biết điều đó, gộp là đổi độ chính xác của bảng lấy tốc độ học.

**Câu (d).** Không nhất thiết. Xét đối thủ $\sigma_{\min}$: O luôn đánh ô trống có số nhỏ nhất, ở đây là cách chơi thật của O.

- Thế cờ $\tilde s_1$: X ở ô 1, 3, 5; O ở ô 2, 7, 8; các ô 4, 6, 9 trống; đến phiên O. O đánh ô 4, X đánh ô 9 và thắng bằng đường 1–5–9. Xác suất thắng khi X chơi tốt nhất bằng $1$.
- Ảnh $w$ của $\tilde s_1$ qua phép quay $180^\circ$: X ở ô 9, 7, 5; O ở ô 8, 3, 2; các ô 6, 4, 1 trống. O đánh ô 1 và thắng bằng đường 1–2–3. Xác suất thắng khi X chơi tốt nhất bằng $0$.

Trước $\sigma_{\min}$, hai thế cờ đối xứng $\tilde s_1$ và $w$ có xác suất thắng $1$ và $0$.

**Kiểm tra lại.** Với O chọn đều, tính trực tiếp ở $w$: O đánh ô 1 thì O thắng; O đánh ô 4 hoặc ô 6 thì X đánh ô 1 và thắng bằng đường 1–5–9. Xác suất thắng là $\tfrac13(0+1+1)=\tfrac23$, bằng xác suất thắng $\tfrac23$ sau nước 1 ở $p$, tức ở $\tilde s_1$, đúng như câu (c) dự báo. Hai lỗi thường gặp:

- coi đối xứng của bàn cờ là đủ để hai thế cờ cùng xác suất thắng: con số này còn phụ thuộc cách chơi của đối thủ, như $1$ và $0$ ở câu (d);
- kết luận "đối thủ không tận dụng đối xứng thì X cũng không nên" mà không xét cách chơi của đối thủ: O chọn đều không tận dụng đối xứng, nhưng cách chơi của nó không đổi qua phép đối xứng, nên gộp vẫn đúng.
:::

### Bài tập 01.17. Các cải tiến khác

**Mức độ:** vận dụng; mục tiêu học tập 9.

**Nguồn:** Sutton và Barto (2018), Bài tập 1.5, §1.5, trang 13.

::: exercise Bài tập 01.17 (Các cải tiến khác)
Người chơi Học tăng cường X của Tic-tac-toe giữ một bảng ước lượng xác suất thắng cho mỗi thế cờ ngay sau nước của mình, khởi tạo bằng $1$ ở thế cờ X đã thắng, $0$ ở thế cờ bàn đầy mà X không thắng và $0{,}5$ ở mọi thế cờ khác. Phần lớn các phiên, X đánh nước có ước lượng lớn nhất; thỉnh thoảng X đánh một nước thăm dò, chọn ngẫu nhiên trong các nước còn lại. Sau mỗi nước không thăm dò, ước lượng của thế cờ sau nước trước đó của X được kéo một phần về phía ước lượng của thế cờ vừa tới; thế cờ X thắng giữ ước lượng $1$; khi O thắng hoặc ván hòa sau nước của O, thế cờ sau nước cuối của X được kéo một phần về phía $0$, kể cả khi nước cuối đó là nước thăm dò.

Bài toán như đã phát biểu: X chơi với một đối thủ O không hoàn hảo, chơi theo một quy tắc cố định mà X không biết và đôi khi đi sai để X thắng; với X, hòa và thua xấu như nhau; X cần làm lớn xác suất thắng.

- (a) Đề xuất những cách khác để cải tiến người chơi Học tăng cường. Với mỗi cách, nêu thay đổi, điểm được cải thiện, và hệ quả của giả thuyết phần thưởng cùng phần của học phần ứng với cách đó (Nhận xét 01.18).
- (b) Đề xuất một cách tốt hơn để giải bài toán Tic-tac-toe như đã phát biểu, nếu có.
:::

::: hint Gợi ý Bài tập 01.17
Xét số mục của bảng, cách kết quả của một ván đi vào bảng, cách chọn nước thăm dò, và những gì X quan sát được về O ở mỗi ván mà bảng chưa dùng.
:::

::: solution Lời giải Bài tập 01.17
**Câu (a).** Năm cách, mỗi cách ứng với một hệ quả trong Nhận xét 01.18:

- **Gộp thế cờ đối xứng** (Bài tập 01.16). Mỗi lớp thế cờ đối xứng dùng một mục: khi X luôn đi trước, $2\,739$ thế cờ ngay sau nước của X còn $383$ mục, và mỗi mục nhận lần sửa từ mọi thế cờ của lớp. Giả thiết: cách chơi của O không đổi qua phép đối xứng. Đây là một cách tổng quát hóa sang thế cờ chưa gặp, hệ quả H4, phần IV.
- **Tổng quát hóa bằng đặc trưng của bàn cờ.** Thay bảng bằng một hàm của vài đặc trưng, chẳng hạn số đường có hai quân X và ô thứ ba còn trống, để thế cờ chưa gặp nhận ước lượng từ các thế cờ giống nó. Tic-tac-toe đủ nhỏ để dùng bảng; backgammon có khoảng $10^{20}$ thế cờ, và chương trình của Tesauro dùng một mạng nơ-ron để tổng quát hóa từ kinh nghiệm sang thế cờ mới (Sutton và Barto 2018, §1.5, tr. 11). Giới hạn: hai thế cờ cùng đặc trưng nhận cùng ước lượng dù xác suất thắng thật có thể khác nhau. Hệ quả H4, phần IV.
- **Đưa kết quả về các thế cờ đầu ván ngay trong ván.** Ở người chơi trên, một ván chỉ đưa kết quả của nó vào thế cờ cuối, và các thế cờ đầu ván nhận kết quả đó qua nhiều ván. Có thể lưu các thế cờ của ván, rồi khi ván kết thúc sửa ước lượng của các thế cờ đó theo kết quả của ván. Cải thiện: gán công cho các nước trước một phần thưởng trễ, chẳng hạn, với bảng mới khởi tạo và các nước của X đều không phải nước thăm dò, ván X 5, O 2, X 1, O 9, X 7, O 3, X 4 (X thắng bằng đường 1–4–7) đi qua ba thế cờ sau nước của X trước nước thắng, cả ba có ước lượng $0{,}5$. Theo luật sửa trên, chỉ thế cờ sau X 7 bị kéo về phía $1$; thế cờ sau X 5 và sau X 1 bị kéo về phía ước lượng $0{,}5$ của thế cờ kế tiếp nên giữ $0{,}5$. Sửa theo kết quả cuối ván thì cả ba được kéo về phía $1$. Giới hạn: kết quả của một ván có nước thăm dò phản ánh cả nước thăm dò đó. Hệ quả H3, phần III.
- **Thăm dò có chủ đích.** Thay vì chọn nước thăm dò hoàn toàn ngẫu nhiên, ưu tiên những nước ít được thử, có ước lượng chưa đáng tin, và thăm dò ít dần khi các ước lượng đã đáng tin. Cải thiện: ít ván bị mất vì thử lại nước đã biết là kém, như ô 4 ở $p$ với xác suất thắng $\tfrac13$, trong khi nước chưa thử vẫn được thử. Đây là cân bằng thăm dò với khai thác của hệ quả H3, phần III; dạng đơn giản nhất của nó là bài toán chọn lặp lại một bước (Định nghĩa 01.19).
- **Chỉnh chính sách trực tiếp.** Biểu diễn chính sách bằng một phân phối trên các nước hợp lệ, phụ thuộc một số tham số, rồi chỉnh tham số để xác suất thắng tăng, như mạng chính sách của AlphaGo (mục 4.1). Hệ quả H5, phần V.

**Câu (b).** Có. Sutton và Barto (2018, §1.5, tr. 8–9) nêu cách gần như tốt nhất cho bài toán này: học một mô hình về cách chơi của đối thủ, rồi tính lời giải tối ưu trên mô hình đó. Cụ thể:

- ở mỗi thế cờ sau nước đi $\tilde s$, đếm số lần O đánh mỗi ô và lấy tần suất làm ước lượng $\tilde\sigma(\cdot\mid\tilde s)$, như mô hình đếm của Ví dụ 01.11; ở thế cờ chưa gặp, dùng một quy tắc mặc định, chẳng hạn chọn đều;
- tính xác suất thắng khi X chơi tốt nhất trên cây trò chơi, đi từ lá lên như ở mục "Hướng dẫn và ký hiệu", với $\tilde\sigma$ thay cho cách chơi thật của O;
- đánh nước có xác suất thắng lớn nhất.

Mỗi nút được tính từ các nút con đã tính xong, nên khi $\tilde\sigma$ đúng bằng cách chơi của O, các con số là xác suất thắng thật khi X chơi tốt nhất, và nước được chọn là nước tốt nhất trước O. Ở $p$ với O chọn đều, phép tính cho $\tfrac23,\tfrac13,\tfrac23,1$ và chọn ô 9 mà không cần ván nào để thử các nước của X. Đây là lập kế hoạch với một mô hình học được, hệ quả H6, phần VI; khi cách chơi của O cho sẵn, đó là hệ quả H2, phần II.

Cách này có ba giới hạn:

- **Kết quả chỉ đúng như $\tilde\sigma$.** Với giả thiết sai $\hat\sigma$ "O luôn đánh ô trống có số nhỏ nhất", bốn nước ở $p$ cùng có kỳ vọng $1$, và X chọn ô 1, có xác suất thắng thật $\tfrac23$ (Ví dụ 01.10).
- **Vẫn cần thăm dò.** X phải đi tới những thế cờ ít gặp để thu được nước trả lời của O ở đó.
- **Cần liệt kê được mọi thế cờ.** Tic-tac-toe có $5\,478$ thế cờ (Nhận xét 01.1); với khoảng $10^{20}$ thế cờ của backgammon, không lập được bảng hay cây như vậy.

Lời giải minimax của lý thuyết trò chơi, giả sử O luôn đi nước tốt nhất cho O, không giải bài toán này: người chơi minimax không bao giờ đi tới một thế cờ mà từ đó nó có thể thua, kể cả khi từ thế cờ đó nó luôn thắng nhờ các nước sai của đối thủ (Sutton và Barto 2018, §1.5, tr. 8).

**Kiểm tra lại.** Tính từ lá lên cho nước 4 ở $p$, với O chọn đều:

- O đánh ô 1, được thế cờ X ở ô 3, 4, 5, O ở ô 1, 2, 7, 8: X đánh ô 6 thì thắng, nút nhận $1$; X đánh ô 9 thì O đánh ô 6 và hòa, nút nhận $0$; nút của X nhận $\max(1,0)=1$;
- O đánh ô 6: X đánh ô 1 thì O đánh ô 9 và thắng; X đánh ô 9 thì O đánh ô 1 và hòa; nút của X nhận $\max(0,0)=0$;
- O đánh ô 9: O thắng bằng đường 7–8–9, nút nhận $0$.

Nút của O nhận $\tfrac13(1+0+0)=\tfrac13$, bằng số thứ hai trong bốn xác suất ở $p$. Ba lỗi thường gặp:

- gộp thế cờ đối xứng trước một đối thủ có cách chơi đổi qua phép đối xứng: ở Bài tập 01.16, hai thế cờ đối xứng có xác suất thắng $1$ và $0$;
- tin một mô hình sai của O: theo giả thiết sai $\hat\sigma$ của Ví dụ 01.10, X chọn ô 1 thay cho ô 9;
- coi minimax là lời giải tốt nhất: nó bỏ qua các nước sai của đối thủ không hoàn hảo mà bài toán đòi khai thác.
:::

## Tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press: §1.5 (tr. 8–13) cho bài toán Tic-tac-toe như đã phát biểu và lời giải minimax (tr. 8), cách học mô hình đối thủ rồi tính lời giải tối ưu (tr. 8–9), người chơi Học tăng cường (tr. 9–10), việc giăng bẫy đối thủ thiển cận và mạng nơ-ron của TD-Gammon (tr. 11); Bài tập 1.3 (tr. 12–13), 1.1, 1.2 (tr. 12) và 1.5 (tr. 13), dùng ở Bài tập 01.14, 01.15, 01.16 và 01.17.
- Ghi chú bài giảng Bài 01 cho các kết quả dùng trong lời giải: Định nghĩa 01.2, 01.5, 01.10, 01.11, 01.12, 01.13, 01.15, 01.19; Nhận xét 01.1, 01.6, 01.18; Ví dụ 01.1, 01.9, 01.10, 01.11; Tình huống 01.1, 01.2.
