# Bài tập Bài 06 — Điều khiển phi mô hình

Tệp gồm bảy bài, Bài tập 06.7–06.13, lấy từ bài tập chương 5 và chương 6 của Sutton và Barto (2018), *Reinforcement Learning: An Introduction*, ấn bản 2; số trang là trang in của sách. Số hiệu nối tiếp Bài tập 06.1–06.6 ở mục "Bài tập củng cố" của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-06/lecture-note.md&deck=lecture-06-dieu-khien-phi-mo-hinh.html); sáu bài đó dựng trên xe đua, giữ số hiệu và lời giải trong ghi chú, và không chép lại ở đây. Các bài xếp theo ba mức: nhận biết; tính toán hoặc chứng minh; vận dụng vào bài toán Học tăng cường. Hai bài cuối là bài lập trình trên thế giới lưới có gió, bài sau dùng mã của bài trước. Sách không có bài phù hợp cho mục tiêu học tập 2 và 3 của ghi chú (phân phối ε-tham lam, cải thiện trong lớp ε-mềm); hai mục tiêu này dựa vào Bài tập 06.1 và 06.2 của ghi chú.

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 1. Mở đầu | [Mở phần](lecture-06-dieu-khien-phi-mo-hinh.html#/1/1) | — |
| 2. Điều khiển bằng Monte Carlo với chính sách ε-tham lam | [Mở phần](lecture-06-dieu-khien-phi-mo-hinh.html#/2/1) | 06.7, 06.9; ghi chú: 06.1, 06.2, 06.3 |
| 3. Sarsa: mục tiêu một bước theo chính sách | [Mở phần](lecture-06-dieu-khien-phi-mo-hinh.html#/3/1) | 06.10, 06.12, 06.13 |
| 4. Q-learning: học khác chính sách | [Mở phần](lecture-06-dieu-khien-phi-mo-hinh.html#/4/1) | 06.8, 06.11; ghi chú: 06.4, 06.5, 06.6 |
| 5. Tổng kết | [Mở phần](lecture-06-dieu-khien-phi-mo-hinh.html#/5/1) | — |

## Hướng dẫn và ký hiệu

Ký hiệu, giả thiết và số hiệu theo ghi chú bài giảng Bài 06. Môi trường là một quá trình quyết định Markov (Markov decision process, MDP) hữu hạn mà tác tử không biết hàm động lực $p$; tác tử chỉ quan sát các lượt. Tại bước $t$, tác tử ở trạng thái $S_t$, chọn hành động $A_t\in\mathcal A(S_t)$, rồi nhận phần thưởng $R_{t+1}$ và trạng thái $S_{t+1}$; $m(s)$ là số hành động ở $s$. Một lượt kết thúc tại thời điểm $T$; lợi tức là $G_t=R_{t+1}+\gamma G_{t+1}$ với $G_T=0$. Số thập phân viết với dấu phẩy; mã Python giữ dấu chấm.

Các định nghĩa dùng trong tệp:

- **Bảng giá trị hành động ước lượng** $Q$ (Định nghĩa 06.4): một số thực $Q(s,a)$ cho mỗi cặp, với $Q(s,\cdot)=0$ ở mọi trạng thái kết thúc; $\mathcal G_Q(s)=\arg\max_aQ(s,a)$ là tập hành động tham lam ở $s$.
- **Chính sách ε-tham lam** theo $Q$ (Định nghĩa 06.5): $\pi_\varepsilon(a\mid s)=\dfrac{\varepsilon}{m(s)}+(1-\varepsilon)\dfrac{\mathbf 1\{a\in\mathcal G_Q(s)\}}{\lvert\mathcal G_Q(s)\rvert}$; chính sách $\pi$ là **ε-mềm** khi $\pi(a\mid s)\ge\varepsilon/m(s)$ ở mọi cặp (Định nghĩa 06.6).
- **Quy tắc cập nhật chung** của ba thuật toán trong chương: $Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha\,[Y_t-Q(S_t,A_t)]$, với bước học $\alpha\in(0,1]$; trung bình mẫu là trường hợp riêng $\alpha_n=1/n$ (Mệnh đề 05.6).
- **Mục tiêu của từng thuật toán:**
  - điều khiển Monte Carlo lần ghé đầu tiên (Thuật toán 06.9): $Y_t=G_t$ ở lần ghé đầu tiên của cặp $(S_t,A_t)$ trong lượt, cập nhật sau khi lượt kết thúc;
  - Sarsa (Định nghĩa 06.13, Thuật toán 06.14): $Y_t=R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$, với $A_{t+1}$ do chính sách đang dùng chọn ở $S_{t+1}$ trước cập nhật;
  - Q-learning (Định nghĩa 06.21, Thuật toán 06.22): $Y_t=R_{t+1}+\gamma\max_{a'}Q(S_{t+1},a')$;
  - cả ba mục tiêu một bước bằng $R_{t+1}$ khi $S_{t+1}$ kết thúc; **sai số TD**, theo tên phương pháp sai phân thời gian (temporal difference, TD), là $\delta_t=Y_t-Q(S_t,A_t)$.
- **Chính sách hành vi** $b$ chọn các hành động sinh dữ liệu; **chính sách đích** $\pi$ là chính sách mà mục tiêu cập nhật ước lượng giá trị; phương pháp **học khác chính sách** (off-policy) cho phép $b\ne\pi$, **học theo chính sách** (on-policy) là trường hợp riêng $b=\pi$ (Định nghĩa 06.20).

**Xe đua** (Ví dụ 06.1), dùng ở Bài tập 06.7–06.11. Trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$) và Quá nhiệt ($\mathrm Q$, trạng thái kết thúc); ở Mát và Nóng, người lái chọn chậm ($\mathrm{ch}$) hay nhanh ($\mathrm{nh}$); $\gamma=\tfrac12$.

- Lái chậm ở Mát: phần thưởng $1$, ở lại Mát.
- Lái nhanh ở Mát: phần thưởng $2$, sang Mát hay Nóng, mỗi trạng thái với xác suất $\tfrac12$.
- Lái chậm ở Nóng: phần thưởng $1$, sang Mát hay Nóng, mỗi trạng thái với xác suất $\tfrac12$.
- Lái nhanh ở Nóng: phần thưởng $-10$, vào Quá nhiệt.

Bảng $Q$ viết theo thứ tự $(Q(\mathrm M,\mathrm{ch});Q(\mathrm M,\mathrm{nh});Q(\mathrm N,\mathrm{ch});Q(\mathrm N,\mathrm{nh}))$. Lượt 1 là $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$, với lợi tức $(G_0,G_1,G_2,G_3)=(\tfrac74,-\tfrac12,-3,-10)$.

**Thế giới lưới có gió** (windy gridworld; Sutton và Barto 2018, Ví dụ 6.5, tr. 130), dùng ở Bài tập 06.12 và 06.13. Lưới gồm $7$ hàng và $10$ cột, hàng đánh số $1$ đến $7$ từ trên xuống, cột $1$ đến $10$ từ trái sang; mỗi ô là một trạng thái. Ô xuất phát S ở hàng $4$, cột $1$; ô đích G ở hàng $4$, cột $8$, là trạng thái kết thúc. Bốn hành động thường là lên, xuống, phải, trái, mỗi hành động dời một ô. Ở mỗi bước, gió của cột chứa tác tử trước khi đi đẩy ô kế tiếp lên thêm một số ô:

- cột $1$ đến $3$: gió $0$;
- cột $4$ đến $6$: gió $1$;
- cột $7$ và $8$: gió $2$;
- cột $9$: gió $1$;
- cột $10$: gió $0$.

![Lưới 7 hàng, 10 cột. Ô đầu S ở hàng 4, cột 1; ô đích G ở hàng 4, cột 8. Dưới mỗi cột ghi sức gió: 0 ở cột 1 đến 3, 1 ở cột 4 đến 6, 2 ở cột 7 và 8, 1 ở cột 9, 0 ở cột 10; cột có gió được tô xanh.](./img/lec-06/windy-grid.svg)

Ví dụ của sách: tác tử ở ô ngay bên phải G (hàng $4$, cột $9$) chọn trái thì tới ô ngay trên G (hàng $3$, cột $8$). Vị trí sau mỗi bước được giữ trong lưới: hàng hoặc cột vượt biên được đưa về biên gần nhất. Mỗi bước nhận phần thưởng $-1$ cho tới khi vào G; nhiệm vụ có lượt và không chiết khấu, $\gamma=1$. Từ mọi ô, G tới được bằng bốn hành động thường, nên mọi chính sách ε-mềm với $\varepsilon>0$ tới G hầu chắc chắn và lợi tức hữu hạn. Ghi chú đặt $0\le\gamma<1$ trong các thuật toán và định lý; lưới gió dùng $\gamma=1$ như sách, và Bài tập 06.13(c) kiểm hệ quả của lựa chọn này.

## Mức nhận biết

### Bài tập 06.7. Sơ đồ cập nhật của Monte Carlo cho giá trị hành động

**Mức độ:** nhận biết. Mục tiêu học tập 1 và 4 của ghi chú bài giảng; mạch 2. Trùng trang chiếu [Bài tập: sơ đồ cập nhật của Monte Carlo cho giá trị hành động](lecture-06-dieu-khien-phi-mo-hinh.html#/2/22).

**Nguồn:** Sutton và Barto (2018), Bài tập 5.3, §5.2, tr. 97; quy ước sơ đồ cập nhật, §3.5, tr. 59, và §5.1, tr. 94–95.

::: exercise Bài tập 06.7 (Sơ đồ cập nhật của Monte Carlo cho giá trị hành động)
Sơ đồ cập nhật (backup diagram) vẽ ở trên cùng nút gốc, tức nút được cập nhật, và vẽ bên dưới mọi chuyển cùng các nút có phần thưởng và giá trị góp vào cập nhật. Vòng tròn rỗng là một trạng thái; chấm đặc là một cặp trạng thái–hành động. Với phép ước lượng Monte Carlo cho $v_\pi$, nút gốc là một nút trạng thái, và bên dưới là toàn bộ quỹ đạo của đúng một lượt đã lấy mẫu, tới trạng thái kết thúc.

- (a) Mô tả sơ đồ cập nhật của phép ước lượng Monte Carlo cho $q_\pi$: nút gốc, các nút bên dưới và nút cuối.
- (b) So với sơ đồ của Monte Carlo cho $v_\pi$, nêu phần nào của sơ đồ thay đổi và lý do.
:::

::: hint Gợi ý Bài tập 06.7
Đại lượng được cập nhật là $Q(s,a)$, nên nút gốc ứng với một cặp. Lợi tức dùng trong cập nhật là tổng có chiết khấu của mọi phần thưởng từ cặp đó tới hết lượt (Định nghĩa 02.9).
:::

::: solution Lời giải Bài tập 06.7
**Câu (a).** Nút gốc là một chấm đặc, ứng với cặp $(s,a)$ được cập nhật. Bên dưới là quỹ đạo của một lượt đã lấy mẫu, bắt đầu từ cặp đó:

- phần thưởng $R_{t+1}$ và trạng thái $S_{t+1}$, một vòng tròn rỗng;
- cặp $(S_{t+1},A_{t+1})$, với $A_{t+1}$ chọn theo $\pi$, một chấm đặc;
- cứ thế xen kẽ trạng thái và cặp, tới nút cuối là trạng thái kết thúc $S_T$.

Mỗi tầng chỉ có một nhánh, vì sơ đồ chỉ vẽ các chuyển đã xảy ra trong lượt. Mọi phần thưởng $R_{t+1},\dots,R_T$ trên đường góp vào lợi tức $G_t$ dùng để cập nhật $Q(s,a)$.

**Câu (b).** Chỉ nút gốc thay đổi: nút gốc là cặp $(s,a)$ thay cho trạng thái $s$, nên hành động đầu đã cố định là $a$ và không rút theo $\pi$. Phần bên dưới vẫn là một quỹ đạo duy nhất kéo tới hết lượt, vì mục tiêu của Monte Carlo vẫn là lợi tức đầy đủ. Sơ đồ khớp định nghĩa $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ (Định nghĩa 02.15): điều kiện $A_t=a$ cố định hành động đầu, còn $\pi$ chọn các hành động từ $A_{t+1}$ trở đi. Sơ đồ của Sarsa (sách, tr. 129) có cùng gốc là một chấm đặc nhưng dừng sau một chuyển, ở cặp $(S_{t+1},A_{t+1})$, vì mục tiêu Sarsa chỉ dùng $R_{t+1}$ và $Q(S_{t+1},A_{t+1})$.

**Kiểm tra lại.** Đếm trên lượt 1 của xe đua với gốc (Mát, nhanh) ở $t=0$. Bên dưới gốc có bốn phần thưởng $2,1,2,-10$, bốn nút trạng thái (Nóng, Mát, Nóng, Quá nhiệt) và ba nút cặp (Nóng, chậm), (Mát, nhanh), (Nóng, nhanh). Lợi tức $G_0=2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=\tfrac74$ dùng đủ bốn phần thưởng, khớp Ví dụ 06.7 của ghi chú. Trường hợp biên: với gốc (Nóng, nhanh) ở $t=3$, chuyển kế tiếp vào Quá nhiệt, nên sơ đồ chỉ có phần thưởng $-10$ và nút kết thúc; sơ đồ khi đó trùng sơ đồ của Sarsa, và $G_3=R_4=-10$. Lỗi thường gặp:

- vẽ mọi hành động và mọi trạng thái kế tiếp có thể, như sơ đồ của phương trình Bellman ở Bài 03: Monte Carlo chỉ dùng các chuyển đã lấy mẫu, nên mỗi tầng có một nhánh;
- dừng sơ đồ sau một bước: đó là sơ đồ của Sarsa, và trên lượt 1 nó chỉ dùng $R_1=2$ thay cho cả bốn phần thưởng của $G_0=\tfrac74$.
:::

### Bài tập 06.8. Lý do Q-learning là phương pháp khác chính sách

**Mức độ:** nhận biết. Mục tiêu học tập 6 của ghi chú bài giảng; mạch 4.

**Nguồn:** Sutton và Barto (2018), Bài tập 6.11, §6.5, tr. 132; công thức (6.8) và thuật toán Q-learning, tr. 131.

::: exercise Bài tập 06.8 (Lý do Q-learning là phương pháp khác chính sách)
Q-learning cập nhật sau mỗi chuyển $(S_t,A_t,R_{t+1},S_{t+1})$ theo

$$
\begin{aligned}
&Q(S_t,A_t)\\
&\leftarrow Q(S_t,A_t)+\alpha\Big[R_{t+1}\\
&\qquad+\gamma\max_aQ(S_{t+1},a)\\
&\qquad-Q(S_t,A_t)\Big],
\end{aligned}
$$

trong đó hành động $A_t$ được chọn theo một chính sách lập từ $Q$, chẳng hạn chính sách ε-tham lam. Chính sách hành vi $b$ là chính sách chọn các hành động được thực hiện; chính sách đích $\pi$ là chính sách mà mục tiêu cập nhật ước lượng giá trị; một phương pháp học khác chính sách khi $b$ được phép khác $\pi$ (Định nghĩa 06.20).

Giải thích vì sao Q-learning là một phương pháp điều khiển khác chính sách.
:::

::: hint Gợi ý Bài tập 06.8
Xác định chính sách nào chọn $A_t$, và chính sách nào chọn hành động ở $S_{t+1}$ mà phần $\max_aQ(S_{t+1},a)$ của mục tiêu đánh giá.
:::

::: solution Lời giải Bài tập 06.8
Hành động được thực hiện do chính sách hành vi $b$ chọn, chẳng hạn chính sách ε-tham lam theo $Q$; $b$ có thăm dò. Phần tiếp nối của mục tiêu là $\max_aQ(S_{t+1},a)$, tức giá trị của hành động mà chính sách tham lam theo $Q$ chọn ở $S_{t+1}$, bất kể $b$ chọn gì ở bước sau. Mục tiêu vì vậy đánh giá chính sách đích $\pi$ là chính sách tham lam theo $Q$, và bảng ước lượng $q_*$ trực tiếp (sách, tr. 131). Chính sách $b$ thăm dò còn $\pi$ thì không, nên $b\ne\pi$, và Q-learning học khác chính sách.

Trên xe đua, xét chuyển $(\mathrm M,\mathrm{nh},2,\mathrm N)$ với $Q(\mathrm M,\mathrm{nh})=1$, $Q(\mathrm N,\cdot)=(\tfrac34;0)$, $\gamma=\tfrac12$, và giả sử hành vi chọn bước thăm dò lái nhanh ở Nóng (Ví dụ 06.13).

- Q-learning: $Y=2+\tfrac12\max(\tfrac34;0)=\tfrac{19}8$; phần tiếp nối đọc $Q(\mathrm N,\mathrm{ch})=\tfrac34$, ô của lái chậm, hành động mà chính sách tham lam chọn ở Nóng.
- Sarsa: $Y=2+\tfrac12Q(\mathrm N,\mathrm{nh})=2$; phần tiếp nối đọc $Q(\mathrm N,\mathrm{nh})=0$, ô của bước thăm dò mà hành vi đã chọn.

Hành vi $b$ chỉ quyết định cặp $(S_t,A_t)$ nào được cập nhật và bao nhiêu lần. Phần tiếp nối tính bằng phép cực đại trên bảng, thay cho một hành động rút từ $b$, nên Q-learning một bước không cần trọng số sửa chỗ khác giữa $b$ và $\pi$ (Nhận xét 06.23).

**Kiểm tra lại.** Ví dụ 06.14 của ghi chú cho cùng kết luận ở chuyển $t=1$ của lượt 2, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, khi hành vi lại lái nhanh ở Nóng; mỗi thuật toán đọc bảng của chính nó. Q-learning đọc $\max(\tfrac34;-5)$ và cho $Y=\tfrac{19}8$, Sarsa đọc $Q(\mathrm N,\mathrm{nh})=-5$ và cho $Y=-\tfrac12$. Trường hợp biên: khi hành vi chọn một hành động đạt cực đại ở $S_{t+1}$, như ở $t=0$ và $t=1$ của lượt 1, hai mục tiêu trùng nhau, bằng $2$ và $\tfrac32$; mục tiêu Q-learning chỉ khác mục tiêu Sarsa ở các bước thăm dò. Lỗi thường gặp:

- coi Q-learning là học theo chính sách vì $b$ được lập từ chính bảng $Q$: mục tiêu vẫn đánh giá chính sách tham lam, khác $b$ khi $\varepsilon>0$;
- cho rằng hành vi không ảnh hưởng tới kết quả học: $b$ quyết định cặp nào được cập nhật, và cặp không bao giờ được chọn giữ nguyên giá trị khởi tạo, chẳng hạn $Q(\mathrm M,\mathrm{ch})=0$ sau lượt 1.
:::

## Mức tính toán hoặc chứng minh

### Bài tập 06.9. Monte Carlo khởi đầu thăm dò với trung bình gia tăng

**Mức độ:** tính toán. Mục tiêu học tập 4 và 7 của ghi chú bài giảng; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 5.4, §5.3, tr. 99; mã giả Monte Carlo ES, tr. 99; trung bình gia tăng, §2.4, tr. 31. Sách chỉ hỏi cách sửa mã giả, tức câu (a); câu (b) và (c) do học phần thêm.

::: exercise Bài tập 06.9 (Monte Carlo khởi đầu thăm dò với trung bình gia tăng)
Thuật toán Monte Carlo khởi đầu thăm dò (Monte Carlo with exploring starts, Monte Carlo ES) tìm chính sách tối ưu như sau.

**Khởi tạo.** Với mọi $s\in\mathcal S$ và $a\in\mathcal A(s)$: $\pi(s)\in\mathcal A(s)$ tùy ý; $Q(s,a)\in\mathbb R$ tùy ý; $\mathit{Returns}(s,a)$ là danh sách rỗng.

**Lặp mãi, mỗi vòng một lượt.**

1. Chọn ngẫu nhiên $S_0\in\mathcal S$ và $A_0\in\mathcal A(S_0)$ sao cho mọi cặp có xác suất dương.
2. Sinh một lượt từ $S_0,A_0$ theo $\pi$: $S_0,A_0,R_1,\dots,S_{T-1},A_{T-1},R_T$.
3. Đặt $G\leftarrow0$.
4. Với mỗi bước của lượt, $t=T-1,T-2,\dots,0$:
   - $G\leftarrow\gamma G+R_{t+1}$;
   - nếu cặp $(S_t,A_t)$ không xuất hiện trong $S_0,A_0,S_1,A_1,\dots,S_{t-1},A_{t-1}$: thêm $G$ vào $\mathit{Returns}(S_t,A_t)$; đặt $Q(S_t,A_t)\leftarrow\operatorname{average}(\mathit{Returns}(S_t,A_t))$, trung bình số học của danh sách; đặt $\pi(S_t)\leftarrow\operatorname*{arg\,max}_aQ(S_t,a)$.

Mã giả này giữ cho mỗi cặp danh sách mọi lợi tức đã nhận và tính lại trung bình của cả danh sách sau mỗi lợi tức mới.

- (a) Sửa mã giả để mỗi cặp chỉ giữ giá trị trung bình $Q(s,a)$ và một bộ đếm $N(s,a)$, cập nhật gia tăng theo dạng $Q_{n+1}=Q_n+\tfrac1n\,[g_n-Q_n]$ của §2.4, với $g_n$ là lợi tức thứ $n$ mà cặp nhận.
- (b) Chứng minh rằng sau khi cặp $(s,a)$ nhận $n\ge1$ lợi tức $g_1,\dots,g_n$, bản sửa cho $Q(s,a)=\tfrac1n\sum_{i=1}^ng_i$, đúng giá trị mà mã giả gốc tính, dù $Q(s,a)$ được khởi tạo tùy ý.
- (c) So sánh bộ nhớ và số phép tính của mỗi cập nhật giữa mã giả gốc và bản sửa, khi cặp đã nhận $n$ lợi tức.
:::

::: hint Gợi ý Bài tập 06.9
Thay danh sách $\mathit{Returns}(s,a)$ bằng một số nguyên $N(s,a)$ bắt đầu từ $0$. Ở (b), quy nạp theo $n$ và chú ý giá trị của bước học khi $n=1$.
:::

::: solution Lời giải Bài tập 06.9
**Câu (a).** Phần khởi tạo thay "$\mathit{Returns}(s,a)$ là danh sách rỗng" bằng "$N(s,a)\leftarrow0$". Trong vòng lặp theo $t$, khi $(S_t,A_t)$ chưa xuất hiện ở các bước trước, ba dòng cập nhật thành

$$
\begin{aligned}
N(S_t,A_t)&\leftarrow N(S_t,A_t)+1,\\
Q(S_t,A_t)&\leftarrow Q(S_t,A_t)\\
&\quad+\frac{G-Q(S_t,A_t)}{N(S_t,A_t)},\\
\pi(S_t)&\leftarrow\operatorname*{arg\,max}_aQ(S_t,a).
\end{aligned}
$$

Bộ đếm tăng trước khi chia. Điều kiện lần ghé đầu tiên và phép tính $G\leftarrow\gamma G+R_{t+1}$ giữ nguyên. Hai dòng đầu là thủ tục `CẬP-NHẬT-TRUNG-BÌNH` của MC-ĐIỀU-KHIỂN (Thuật toán 06.9 trong ghi chú) với $\alpha=1/N(s,a)$; khác MC-ĐIỀU-KHIỂN, phần thăm dò nằm ở cặp đầu lượt thay cho chính sách ε-tham lam.

**Câu (b).** Gọi $Q^{(n)}$ là giá trị của $Q(s,a)$ sau lợi tức thứ $n$ và $Q^{(0)}$ là giá trị khởi tạo.

- Với $n=1$: bộ đếm bằng $1$, nên $Q^{(1)}=Q^{(0)}+(g_1-Q^{(0)})/1=g_1$; giá trị khởi tạo bị thay hẳn.
- Giả sử $Q^{(n-1)}=\tfrac1{n-1}\sum_{i=1}^{n-1}g_i$ với $n\ge2$. Khi đó

$$
\begin{aligned}
Q^{(n)}&=Q^{(n-1)}+\frac{g_n-Q^{(n-1)}}{n}\\
&=\frac{(n-1)Q^{(n-1)}+g_n}{n}\\
&=\frac1n\sum_{i=1}^ng_i .
\end{aligned}
$$

Theo quy nạp, $Q^{(n)}$ bằng trung bình số học của $n$ lợi tức với mọi $n\ge1$, tức đúng $\operatorname{average}(\mathit{Returns}(s,a))$ của mã giả gốc (Mệnh đề 05.6).

**Câu (c).** Mã giả gốc giữ $n$ số cho cặp và tốn $n-1$ phép cộng cùng một phép chia để tính lại trung bình sau lợi tức thứ $n$; bộ nhớ tăng theo tổng số lợi tức đã nhận. Bản sửa giữ hai số cho mỗi cặp, $Q(s,a)$ và $N(s,a)$, và mỗi cập nhật tốn một số phép tính cố định, không phụ thuộc $n$.

**Kiểm tra lại.** Trên xe đua, cặp (Mát, nhanh) nhận hai lợi tức $\tfrac74$ ở lượt 1 và $-3$ ở lượt 2 (Ví dụ 06.8). Bản sửa cho $Q^{(1)}=\tfrac74$ và $Q^{(2)}=\tfrac74+\tfrac12\bigl(-3-\tfrac74\bigr)=-\tfrac58$; trung bình số học là $\tfrac12\bigl(\tfrac74-3\bigr)=-\tfrac58$. Trường hợp biên $n=1$ với khởi tạo tùy ý, chẳng hạn $Q^{(0)}=100$: $Q^{(1)}=100+(\tfrac74-100)/1=\tfrac74$, giá trị khởi tạo không còn trong kết quả. Lỗi thường gặp:

- chia cho $N(S_t,A_t)+1$ sau khi đã tăng bộ đếm: giá trị khởi tạo được tính như một quan sát, và với $Q^{(0)}=0$ cặp (Mát, nhanh) nhận $Q^{(1)}=\tfrac78$ thay cho $\tfrac74$;
- dùng số lượt toàn cục thay cho bộ đếm của từng cặp: cặp (Mát, chậm) nhận lợi tức đầu tiên $-\tfrac12$ ở lượt 2, bước học thành $\tfrac12$, và $Q(\mathrm M,\mathrm{ch})=-\tfrac14$ thay cho $-\tfrac12$;
- bỏ điều kiện lần ghé đầu tiên khi sửa: thuật toán thành Monte Carlo mọi lần ghé, và ngay sau lượt 1, cặp (Mát, nhanh) nhận cả $\tfrac74$ lẫn $-3$, cho $-\tfrac58$ thay cho $\tfrac74$.
:::

### Bài tập 06.10. Sai số Monte Carlo của giá trị hành động là tổng các sai số TD

**Mức độ:** chứng minh. Mục tiêu học tập 5 của ghi chú bài giảng; mạch 3. Trùng trang chiếu [Bài tập: sai số Monte Carlo là tổng các sai số TD](lecture-06-dieu-khien-phi-mo-hinh.html#/3/13).

**Nguồn:** Sutton và Barto (2018), Bài tập 6.8, §6.4, tr. 129; đẳng thức (6.6), §6.1, tr. 121. Câu (b) do học phần thêm, theo hướng Bài tập 6.1, tr. 121.

::: exercise Bài tập 06.10 (Sai số Monte Carlo của giá trị hành động là tổng các sai số TD)
Xét một lượt $S_0,A_0,R_1,S_1,A_1,\dots,R_T,S_T$ kết thúc tại $T<\infty$, với lợi tức $G_t=R_{t+1}+\gamma G_{t+1}$ và $G_T=0$. Với bảng giá trị trạng thái $V$ có $V(S_T)=0$ và giữ cố định trong lượt, sai số TD $\delta^V_t=R_{t+1}+\gamma V(S_{t+1})-V(S_t)$ thỏa đẳng thức (6.6) của sách, tức Mệnh đề 05.17:

$$
G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta^V_k .
$$

Với bảng giá trị hành động $Q$ có $Q(S_T,\cdot)=0$, sai số TD của Sarsa là $\delta_t=R_{t+1}+\gamma Q(S_{t+1},A_{t+1})-Q(S_t,A_t)$, với quy ước $Q(S_T,A_T)=0$ vì không có hành động sau trạng thái kết thúc.

- (a) Giả sử $Q$ giữ cố định trong lượt. Chứng minh $G_t-Q(S_t,A_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k$ với mọi $t=0,\dots,T-1$.
- (b) Chỉ ra bước nào của chứng minh dùng giả thiết $Q$ cố định, và đẳng thức thay đổi thế nào khi $Q$ được cập nhật sau mỗi chuyển như trong Thuật toán 06.14.
:::

::: hint Gợi ý Bài tập 06.10
Cộng và trừ $\gamma Q(S_{t+1},A_{t+1})$ vào $G_t-Q(S_t,A_t)$, rồi dùng hệ thức truy hồi của lợi tức để đưa về cùng biểu thức tại $t+1$. Ở (b), Sarsa chỉ đổi ô $(S_t,A_t)$ ở bước $t$.
:::

::: solution Lời giải Bài tập 06.10
**Câu (a).** Đặt $e_t=G_t-Q(S_t,A_t)$ với $t=0,\dots,T$. Với $t\le T-1$,

$$
\begin{aligned}
e_t&=R_{t+1}+\gamma G_{t+1}\\
&\quad-Q(S_t,A_t)\\
&=\delta_t+\gamma G_{t+1}\\
&\quad-\gamma Q(S_{t+1},A_{t+1})\\
&=\delta_t+\gamma e_{t+1}.
\end{aligned}
$$

Dấu bằng thứ nhất dùng $G_t=R_{t+1}+\gamma G_{t+1}$; dấu bằng thứ hai cộng và trừ $\gamma Q(S_{t+1},A_{t+1})$ rồi dùng định nghĩa của $\delta_t$; dấu bằng thứ ba là định nghĩa của $e_{t+1}$. Ngoài ra $e_T=G_T-Q(S_T,A_T)=0-0=0$.

Chứng minh $e_t=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k$ bằng quy nạp lùi theo $t$. Với $t=T-1$: $e_{T-1}=\delta_{T-1}+\gamma e_T=\delta_{T-1}$, khớp tổng một số hạng. Nếu đẳng thức đúng tại $t+1$, thì

$$
\begin{aligned}
e_t&=\delta_t+\gamma\sum_{k=t+1}^{T-1}\gamma^{k-t-1}\delta_k\\
&=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k .
\end{aligned}
$$

**Câu (b).** Giả thiết được dùng ở dấu bằng thứ hai: số hạng $\gamma Q(S_{t+1},A_{t+1})$ trong $\delta_t$ và trong $e_{t+1}$ phải đọc từ cùng một bảng. Khi bảng được cập nhật sau mỗi chuyển, gọi $Q_t$ là bảng ngay trước cập nhật ở bước $t$, đặt $e_t=G_t-Q_t(S_t,A_t)$ và $\delta_t=R_{t+1}+\gamma Q_t(S_{t+1},A_{t+1})-Q_t(S_t,A_t)$. Cùng phép biến đổi cho

$$
\begin{aligned}
e_t&=\delta_t+\gamma e_{t+1}\\
&\quad+\gamma\,Q_{t+1}(S_{t+1},A_{t+1})\\
&\quad-\gamma\,Q_t(S_{t+1},A_{t+1}).
\end{aligned}
$$

Sarsa chỉ đổi ô $(S_t,A_t)$ ở bước $t$, thêm $\alpha_t\delta_t$ vào ô đó, với $\alpha_t$ là bước học của cập nhật này. Số hạng thêm bằng $0$ khi $(S_{t+1},A_{t+1})\ne(S_t,A_t)$, và bằng $\gamma\alpha_t\delta_t$ khi cặp lặp lại ngay ở bước kế. Vậy đẳng thức của (a) vẫn đúng chính xác với bảng thay đổi, miễn không cặp nào lặp lại ở hai bước liền nhau; mỗi lần lặp liền như vậy góp thêm một số hạng $\gamma\alpha_k\delta_k$, nhân $\gamma^{k-t}$.

Trên xe đua, xét lượt $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$, có cặp (Mát, chậm) lặp liền ở $t=0,1$. Lợi tức là $G_0=\tfrac34$. Chạy Sarsa từ $Q=0$ với $\alpha=\tfrac12$:

- $t=0$: $\delta_0=1+\tfrac12\cdot0-0=1$, $Q(\mathrm M,\mathrm{ch})=\tfrac12$;
- $t=1$: $\delta_1=1+\tfrac12\cdot0-\tfrac12=\tfrac12$, $Q(\mathrm M,\mathrm{ch})=\tfrac34$;
- $t=2$: $\delta_2=2+\tfrac12\cdot0-0=2$, $Q(\mathrm M,\mathrm{nh})=1$;
- $t=3$: $\delta_3=-10$.

Tổng chiết khấu là $1+\tfrac14+\tfrac12-\tfrac{10}8=\tfrac12$, còn $e_0=G_0-Q_0(\mathrm M,\mathrm{ch})=\tfrac34$. Hiệu $\tfrac14$ bằng $\gamma\alpha\delta_0=\tfrac12\cdot\tfrac12\cdot1$.

**Kiểm tra lại.** Trên lượt 1 với bảng cố định $Q=(0;\tfrac32;\tfrac34;-5)$, các hành động kế tiếp là chậm, nhanh, nhanh:

$$
\begin{aligned}
\delta_0&=2+\tfrac12\cdot\tfrac34-\tfrac32=\tfrac78,\\
\delta_1&=1+\tfrac12\cdot\tfrac32-\tfrac34=1,\\
\delta_2&=2+\tfrac12\cdot(-5)-\tfrac32=-2,\\
\delta_3&=-10-(-5)=-5 .
\end{aligned}
$$

Tổng chiết khấu từ $t=0$ là $\tfrac78+\tfrac12-\tfrac12-\tfrac58=\tfrac14$, bằng $G_0-Q(\mathrm M,\mathrm{nh})=\tfrac74-\tfrac32$; từ $t=1$ là $1-1-\tfrac54=-\tfrac54$, bằng $G_1-Q(\mathrm N,\mathrm{ch})=-\tfrac12-\tfrac34$. Lượt 1 không có cặp lặp liền, nên theo (b) đẳng thức cũng đúng với bảng Sarsa thay đổi: từ $Q=0$, $\alpha=\tfrac12$, Ví dụ 06.11 cho $\delta=(2,\tfrac32,1,-10)$, với tổng chiết khấu $2+\tfrac34+\tfrac14-\tfrac54=\tfrac74=G_0-0$. Lỗi thường gặp:

- quên $Q(S_T,\cdot)=0$: tổng thừa số hạng $\gamma^{T-t}Q(S_T,A_T)$ ở cuối;
- dùng $\max_aQ(S_{t+1},a)$ thay cho $Q(S_{t+1},A_{t+1})$: các số hạng không triệt tiêu, trừ khi mọi $A_{t+1}$ đạt cực đại.
:::

### Bài tập 06.11. Q-learning và Sarsa khi chọn hành động tham lam

**Mức độ:** tính toán. Mục tiêu học tập 5 và 6 của ghi chú bài giảng; mạch 4. Trùng trang chiếu [Bài tập: Q-learning và Sarsa khi chọn hành động tham lam](lecture-06-dieu-khien-phi-mo-hinh.html#/4/15).

**Nguồn:** Sutton và Barto (2018), Bài tập 6.12, §6.5, tr. 132; thuật toán Sarsa, tr. 130, và Q-learning, tr. 131.

::: exercise Bài tập 06.11 (Q-learning và Sarsa khi chọn hành động tham lam)
Hai thuật toán dùng cùng bước học $\alpha\in(0,1]$, cùng bảng khởi tạo với $Q(s,\cdot)=0$ ở mọi trạng thái kết thúc, và cùng quy tắc chọn hành động: chọn hành động tham lam theo bảng hiện tại, phá hòa theo cùng một quy tắc tất định.

**Sarsa.** Mỗi lượt: quan sát $S$; chọn $A$ từ $S$ theo quy tắc trên. Với mỗi bước: thực hiện $A$, quan sát $R$, $S'$; chọn $A'$ từ $S'$ theo quy tắc trên; $Q(S,A)\leftarrow Q(S,A)+\alpha[R+\gamma Q(S',A')-Q(S,A)]$; $S\leftarrow S'$, $A\leftarrow A'$; dừng khi $S$ kết thúc.

**Q-learning.** Mỗi lượt: quan sát $S$. Với mỗi bước: chọn $A$ từ $S$ theo quy tắc trên; thực hiện $A$, quan sát $R$, $S'$; $Q(S,A)\leftarrow Q(S,A)+\alpha[R+\gamma\max_aQ(S',a)-Q(S,A)]$; $S\leftarrow S'$; dừng khi $S$ kết thúc.

- (a) Xác định Q-learning có là cùng một thuật toán với Sarsa không.
- (b) Xác định hai thuật toán có luôn chọn cùng các hành động và thực hiện cùng các cập nhật trên cùng một môi trường không.
:::

::: hint Gợi ý Bài tập 06.11
So sánh mục tiêu của hai thuật toán tại một bước khi hai bảng đang bằng nhau. Sau đó xét thời điểm mỗi thuật toán chọn hành động ở $S'$: trước hay sau cập nhật, và cập nhật có đổi hàng $S'$ của bảng không.
:::

::: solution Lời giải Bài tập 06.11
**Câu (a).** Không. Giả sử hai thuật toán đang ở cùng $S$, cùng $A$ và cùng bảng $Q$. Sarsa chọn $A'$ tham lam từ bảng chưa cập nhật, nên $Q(S',A')=\max_aQ(S',a)$, và hai mục tiêu bằng nhau; khi $S'$ kết thúc, cả hai mục tiêu bằng $R$. Hai thuật toán thực hiện cùng cập nhật ở bước này. Chúng khác nhau ở thời điểm chọn hành động ở $S'$: Sarsa chọn $A'$ trước cập nhật và cam kết thực hiện nó; Q-learning chọn hành động ở $S'$ sau cập nhật, theo bảng mới.

**Câu (b).** Cập nhật chỉ đổi ô $Q(S,A)$.

- Nếu $S'\ne S$, hàng $S'$ không đổi, nên hành động tham lam ở $S'$ trước và sau cập nhật là một; hai thuật toán chọn cùng hành động.
- Nếu $S'=S$, cập nhật có thể đổi hành động tham lam của chính hàng $S$, và hai thuật toán chọn hai hành động khác nhau.

Phản ví dụ trên xe đua, với $\gamma=\tfrac12$, $\alpha=\tfrac12$, bảng khởi tạo $Q=(4;\tfrac{15}4;0;0)$ và lượt bắt đầu ở Mát. Phá hòa không cần đến, vì không hàng nào có đồng hạng.

- Cả hai chọn chậm ở Mát, vì $4>\tfrac{15}4$, và quan sát chuyển $(\mathrm M,\mathrm{ch},1,\mathrm M)$.
- Sarsa chọn $A'$ từ hàng chưa cập nhật $(4;\tfrac{15}4)$, được $A'=\mathrm{ch}$. Mục tiêu Sarsa: $Y=1+\tfrac12\cdot4=3$.
- Mục tiêu Q-learning: $Y=1+\tfrac12\max(4;\tfrac{15}4)=3$.
- Cả hai đặt $Q(\mathrm M,\mathrm{ch})\leftarrow4+\tfrac12(3-4)=\tfrac72$.
- Sarsa thực hiện $A'=\mathrm{ch}$. Q-learning chọn theo hàng mới $(\tfrac72;\tfrac{15}4)$ và thực hiện lái nhanh, vì $\tfrac72<\tfrac{15}4$.

Từ bước đó, hai quỹ đạo và hai dãy cập nhật tách nhau: ở bước kế, Sarsa cập nhật ô (Mát, chậm), còn Q-learning cập nhật ô (Mát, nhanh). Vậy hai thuật toán chọn cùng hành động và thực hiện cùng cập nhật trên một lượt khi mọi chuyển có $S'\ne S$, hoặc có $S'=S$ nhưng cập nhật không đổi hành động tham lam của hàng $S$; ngoài hai trường hợp đó, chúng có thể tách nhau.

**Kiểm tra lại.** Tính giá trị mới theo đường khác. Ở tự chuyển $(\mathrm M,\mathrm{ch},1,\mathrm M)$ với lái chậm là hành động tham lam, cả hai mục tiêu bằng $1+\gamma Q(\mathrm M,\mathrm{ch})$, nên cập nhật là $Q\leftarrow\bigl(1-\alpha(1-\gamma)\bigr)Q+\alpha\cdot1=\tfrac34Q+\tfrac12$, với điểm bất động $\tfrac1{1-\gamma}=2$. Vì $Q=4>2$, giá trị mới $\tfrac34\cdot4+\tfrac12=\tfrac72$ nhỏ hơn giá trị cũ, khớp phép tính trên, và $\tfrac72<\tfrac{15}4$ nên hành động tham lam ở Mát đổi. Trường hợp $S'\ne S$, như chuyển đầu $(\mathrm M,\mathrm{nh},2,\mathrm N)$ của lượt 1 với $Q=0$: cập nhật chỉ đổi ô (Mát, nhanh), hàng Nóng giữ $(0;0)$, nên hành động chọn ở Nóng theo bảng trước hay sau cập nhật là một, và hai thuật toán đi tiếp như nhau. Lỗi thường gặp:

- kết luận "trùng hoàn toàn" chỉ từ việc hai mục tiêu bằng nhau: bỏ qua thời điểm chọn hành động, như ở phản ví dụ trên;
- cho rằng hai thuật toán khác nhau ở mọi bước: khi $S'\ne S$ chúng chọn cùng hành động và có cùng cập nhật;
- thử trên xe đua với bảng đầu $Q=0$ rồi kết luận hai thuật toán luôn trùng. Ở một tự chuyển $(s,a,r,s)$ với $a$ tham lam, ô $Q(s,a)$ tăng khi $Q(s,a)<\tfrac r{1-\gamma}$ và giảm khi $Q(s,a)>\tfrac r{1-\gamma}$. Từ $Q=0$, ô (Mát, chậm) không vượt $2$ và ô (Mát, nhanh) không vượt $4$, nên ô vừa chọn ở Mát chỉ tăng; ở Nóng, lái nhanh luôn có giá trị không dương nên không vượt lái chậm. Phản ví dụ cần bảng đầu có một ô vượt mức $\tfrac r{1-\gamma}$, như $Q(\mathrm M,\mathrm{ch})=4>2$.
:::

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 06.12. Lưới gió với nước đi của quân vua [Lập trình]

**Mức độ:** vận dụng. Mục tiêu học tập 5 của ghi chú bài giảng; mạch 3.

**Nguồn:** Sutton và Barto (2018), Bài tập 6.9, §6.4, tr. 131; dữ kiện của Ví dụ 6.5, tr. 130. Sách yêu cầu giải lại bài toán; câu (a) và cấu hình chạy ở câu (b) do học phần thêm để cụ thể hóa yêu cầu đó.

::: exercise Bài tập 06.12 (Lưới gió với nước đi của quân vua)
Thế giới lưới có gió gồm $7$ hàng và $10$ cột; hàng đánh số $1$ đến $7$ từ trên xuống, cột $1$ đến $10$ từ trái sang. Ô xuất phát S ở hàng $4$, cột $1$; ô đích G ở hàng $4$, cột $8$, là trạng thái kết thúc. Ở mỗi bước, gió của cột chứa tác tử trước khi đi đẩy ô kế tiếp lên thêm một số ô:

- cột $1$ đến $3$: gió $0$;
- cột $4$ đến $6$: gió $1$;
- cột $7$ và $8$: gió $2$;
- cột $9$: gió $1$;
- cột $10$: gió $0$.

Tác tử ở ô ngay bên phải G (hàng $4$, cột $9$) chọn trái thì tới ô ngay trên G (hàng $3$, cột $8$). Vị trí sau mỗi bước được giữ trong lưới: hàng hoặc cột vượt biên được đưa về biên gần nhất. Mỗi bước nhận phần thưởng $-1$ cho tới khi vào G; $\gamma=1$. Bốn hành động thường là lên, xuống, phải, trái, mỗi hành động dời một ô. Nước đi của quân vua (King's moves) thêm bốn hành động chéo, lên-phải, lên-trái, xuống-phải, xuống-trái, mỗi hành động dời một hàng và một cột trước khi gió tác động. Hành động thứ chín là đứng yên: tác tử chỉ bị gió dời. Trong Ví dụ 6.5 của sách, Sarsa dùng chính sách ε-tham lam với $\varepsilon=0{,}1$, bước học $\alpha=0{,}5$ và bảng đầu $Q=0$.

- (a) Tính số bước nhỏ nhất của một lượt từ S tới G với bốn hành động, với tám hành động của quân vua, và với chín hành động.
- (b) Cài đặt Sarsa (Thuật toán 06.14) cho lưới gió với $\varepsilon=0{,}1$, $\alpha=0{,}5$, $Q=0$, và chạy với mười hạt giống ngẫu nhiên $0,\dots,9$ cho mỗi tập hành động. Ghi số lượt hoàn thành trong $8\,000$ bước đầu, độ dài trung bình của $50$ lượt cuối khi chạy $50\,000$ bước, và số bước của chính sách tham lam theo bảng cuối.
- (c) Trả lời câu hỏi của sách: thêm bốn nước chéo cải thiện được bao nhiêu, và thêm hành động thứ chín có cải thiện thêm không.
:::

::: hint Gợi ý Bài tập 06.12
Ở (a), mỗi hành động đổi cột nhiều nhất một đơn vị, còn gió chỉ đổi hàng; G cách S bảy cột. Với bốn hành động, lần theo đường đi sang phải dọc hàng trên cùng. Ở (b), gió dùng cột của ô trước khi đi; chuyển vào G dùng mục tiêu $Y=R$; chính sách tham lam theo bảng cuối có thể không tới G, nên cần kiểm điều đó trước khi đếm bước.
:::

::: solution Lời giải Bài tập 06.12
**Câu (a).** Ghi vị trí theo (hàng, cột).

- Bốn hành động: $15$ bước, khớp giá trị nhỏ nhất mà sách nêu ở Ví dụ 6.5. Một đường đi ngắn nhất: sang phải chín lần, $(4,1)\to(4,2)\to(4,3)\to(4,4)\to(3,5)\to(2,6)\to(1,7)\to(1,8)\to(1,9)\to(1,10)$, với gió đẩy lên từ cột $4$ và tác tử giữ ở hàng $1$ khi chạm biên; xuống bốn lần tới $(5,10)$; sang trái hai lần, $(5,10)\to(5,9)\to(4,8)$.
- Tám hành động: $7$ bước. Cận dưới: mỗi hành động đổi cột nhiều nhất một đơn vị và gió không đổi cột, nên từ cột $1$ tới cột $8$ cần ít nhất $7$ bước. Cận này đạt được: phải, phải, rồi xuống-phải năm lần, $(4,1)\to(4,2)\to(4,3)\to(5,4)\to(5,5)\to(5,6)\to(5,7)\to(4,8)$. Ở cột $4$, $5$, $6$, nước xuống-phải và gió $1$ triệt tiêu nhau theo hàng; ở cột $7$, gió $2$ đẩy tác tử từ hàng $5+1$ lên hàng $4$.
- Chín hành động: vẫn $7$ bước. Hành động đứng yên không đổi cột, nên cận dưới $7$ vẫn đúng, và đường đi trên vẫn dùng được.

Trong mã ở câu (b), lời gọi `expected_steps(shortest(moves, False), moves, False)` chạy lặp giá trị trên số bước kỳ vọng còn lại, $T(s)=1+\min_a\operatorname{mean}_{s'}T(s')$ với $T(\mathrm G)=0$, và trả đúng $15$, $7$, $7$.

**Câu (b).** Mã dưới đây cài đặt Sarsa như Thuật toán 06.14: hành động kế tiếp $A'$ được chọn trước cập nhật, chuyển vào G dùng $Y=-1$, và $\gamma=1$. Hàm `terminates` kiểm chính sách tham lam có tới G hầu chắc chắn không: điều đó đúng khi và chỉ khi mọi ô tới được từ S cũng tới được G. Hàm `expected_steps` tính số bước kỳ vọng bằng các lượt quét $T(s)\leftarrow1+\operatorname{mean}_{s'}T(s')$. Tham số `stochastic` dùng ở Bài tập 06.13. Lưu mã dưới đây thành tệp `ma_0612.py`; mã của Bài tập 06.13 nhập các hàm từ tệp này.

```python fold
import random

WIND = [0, 0, 0, 1, 1, 1, 2, 2, 1, 0]       # gió của cột 1..10
ROWS, COLS = 7, 10
START, GOAL = (3, 0), (3, 7)                # ô (hàng, cột), đếm từ 0
CELLS = [(r, c) for r in range(ROWS) for c in range(COLS)]
MOVES4 = [(-1, 0), (1, 0), (0, 1), (0, -1)]  # lên, xuống, phải, trái
MOVES8 = MOVES4 + [(-1, 1), (-1, -1), (1, 1), (1, -1)]
MOVES9 = MOVES8 + [(0, 0)]                  # thêm đứng yên


def outcomes(s, a, moves, stochastic):
    # các ô kế tiếp, mỗi ô cùng xác suất; gió của cột hiện tại đẩy lên
    (r, c), (dr, dc) = s, moves[a]
    w = WIND[c]
    winds = [w - 1, w, w + 1] if stochastic and w > 0 else [w]
    c2 = min(max(c + dc, 0), COLS - 1)
    return [(min(max(r + dr - x, 0), ROWS - 1), c2) for x in winds]


def epsilon_greedy_action(q_row, eps, rng):
    # π_ε: chọn đều với xác suất ε,
    # còn lại chọn đều trong tập hành động đạt cực đại
    if rng.random() < eps:
        return rng.randrange(len(q_row))
    best = max(q_row)
    return rng.choice([a for a, v in enumerate(q_row) if v == best])


def sarsa_windy(moves, n_steps, eps=0.1, alpha=0.5,
                stochastic=False, seed=0):
    # SARSA với γ = 1, Q = 0, phần thưởng −1 mỗi bước;
    # dừng sau n_steps chuyển; trả Q và độ dài các lượt đã xong
    rng = random.Random(seed)
    Q = {s: [0.0] * len(moves) for s in CELLS}
    lengths, t = [], 0
    while t < n_steps:
        s, k = START, 0
        a = epsilon_greedy_action(Q[s], eps, rng)
        while t < n_steps:
            s2 = rng.choice(outcomes(s, a, moves, stochastic))
            t, k = t + 1, k + 1
            if s2 == GOAL:                  # trạng thái kết thúc: Y = R
                Q[s][a] += alpha * (-1 - Q[s][a])
                lengths.append(k)
                break
            a2 = epsilon_greedy_action(Q[s2], eps, rng)  # A' trước
            Q[s][a] += alpha * (-1 + Q[s2][a2] - Q[s][a])
            s, a = s2, a2
    return Q, lengths


def expected_steps(choose, moves, stochastic, sweeps=5000):
    # số bước kỳ vọng từ S tới G, tính bằng các lượt quét;
    # choose(s, T) trả hành động ở s theo bảng T
    T = {s: 0.0 for s in CELLS}
    for _ in range(sweeps):
        new = {GOAL: 0.0}
        for s in CELLS:
            if s != GOAL:
                nxt = outcomes(s, choose(s, T), moves, stochastic)
                new[s] = 1 + sum(T[x] for x in nxt) / len(nxt)
        T = new
    return T[START]


def terminates(act, moves, stochastic):
    # chính sách tất định act(s, None) tới G hầu chắc chắn từ S
    # khi và chỉ khi mọi ô tới được từ S cũng tới được G
    def nxt(s):
        return outcomes(s, act(s, None), moves, stochastic)
    reach, stack = {START}, [START]
    while stack:
        s = stack.pop()
        for x in ([] if s == GOAL else nxt(s)):
            if x not in reach:
                reach.add(x)
                stack.append(x)
    good = {GOAL}
    for _ in CELLS:
        good |= {s for s in reach - {GOAL} if set(nxt(s)) & good}
    return reach <= good


def shortest(moves, stochastic):
    # quy tắc chọn hành động có số bước kỳ vọng còn lại nhỏ nhất
    # theo bảng T; expected_steps với quy tắc này là lặp giá trị
    def act(s, T):
        def cost(a):
            nxt = outcomes(s, a, moves, stochastic)
            return sum(T[x] for x in nxt) / len(nxt)
        return min(range(len(moves)), key=cost)
    return act


def greedy(Q):
    # chính sách tham lam theo bảng Q; đồng hạng lấy chỉ số nhỏ nhất
    return lambda s, T: max(range(len(Q[s])), key=lambda a: Q[s][a])


def evaluate(Q, moves, stochastic):
    # số bước kỳ vọng của chính sách tham lam theo Q;
    # inf nếu chính sách đó không tới G hầu chắc chắn
    act = greedy(Q)
    if not terminates(act, moves, stochastic):
        return float("inf")
    return expected_steps(act, moves, stochastic)


if __name__ == "__main__":
    for moves in (MOVES4, MOVES8, MOVES9):
        n8, last, steps = [], [], []
        for seed in range(10):
            _, L = sarsa_windy(moves, 8_000, seed=seed)
            n8.append(len(L))
            Q, L = sarsa_windy(moves, 50_000, seed=seed)
            last.append(sum(L[-50:]) / 50)
            steps.append(evaluate(Q, moves, False))
        best = expected_steps(shortest(moves, False), moves, False)
        print(len(moves), best, sum(n8) / 10, sum(last) / 10, steps)
```

Các số dưới đây là của đúng mã trên. Chúng phụ thuộc hạt giống, thứ tự gọi bộ sinh số và quy tắc phá hòa, nên một bản cài đúng khác cho số khác. Hai mốc không phụ thuộc cách cài là số bước nhỏ nhất ở (a) và độ dài lượt kỳ vọng của chính sách ε-mềm tốt nhất ở phần kiểm tra lại.

Kết quả, trung bình trên mười hạt giống:

| Tập hành động | Số lượt xong trong $8\,000$ bước đầu | Độ dài trung bình $50$ lượt cuối, sau $50\,000$ bước |
|---|---:|---:|
| 4 | $162{,}1$ | $19{,}01$ |
| 8 | $258{,}6$ | $10{,}29$ |
| 9 | $180{,}7$ | $10{,}68$ |

Số bước của chính sách tham lam theo bảng sau $50\,000$ bước, trên mười hạt giống:

- bốn hành động: $15$ bước ở $3$ hạt giống, từ $16$ tới $19$ bước ở $5$, không tới G ở $2$;
- tám hành động: $7$ bước ở $8$ hạt giống, $8$ bước ở $2$;
- chín hành động: $7$ bước ở $2$ hạt giống, $8$ bước ở $3$, $9$ bước ở $4$, không tới G ở $1$.

Một chính sách tham lam "không tới G" đi vào một vòng lặp giữa các ô. Mỗi lượt huấn luyện vẫn kết thúc, vì hành vi ε-tham lam chọn mọi hành động với xác suất ít nhất $\varepsilon/m$ và thoát được vòng lặp. Với bước học hằng $\alpha=0{,}5$, bảng còn dao động theo các bước thăm dò, nên chính sách tham lam sau cùng không phải lúc nào cũng tối ưu.

**Câu (c).** Bốn nước chéo giảm số bước nhỏ nhất từ $15$ xuống $7$, ít hơn $8$ bước; Sarsa thấy cùng chiều hướng, với độ dài lượt cuối giảm từ khoảng $19$ xuống khoảng $10$ bước. Hành động đứng yên không giảm số bước nhỏ nhất dưới $7$, vì cận dưới theo số cột giữ nguyên. Nó thêm $69$ cặp vào bảng cần học, một cặp cho mỗi ô không kết thúc, từ $69\cdot8=552$ lên $69\cdot9=621$, và ở các cột không gió nó không dời tác tử. Ở mười hạt giống này, Sarsa với chín hành động xong ít lượt hơn trong $8\,000$ bước đầu ($180{,}7$ so với $258{,}6$), và chính sách tham lam sau $50\,000$ bước đạt $7$ bước ở $2$ hạt giống, so với $8$ khi có tám hành động.

**Kiểm tra lại.** Lần lại đường đi tám hành động từng bước. Từ $(4,3)$, gió cột $3$ bằng $0$, xuống-phải tới $(5,4)$. Ở cột $4$, gió $1$: hàng $5+1-1=5$, tới $(5,5)$; tương tự ở cột $5$ tới $(5,6)$ và ở cột $6$ tới $(5,7)$. Ở cột $7$, gió $2$: hàng $5+1-2=4$, tới $(4,8)=\mathrm G$.

Với $\varepsilon=0{,}1$ cố định, nếu bảng Sarsa ổn định thì nó là $q$ của chính sách ε-mềm tốt nhất (Nhận xét 06.19); với $\gamma=1$, kết luận này vẫn đúng ở đây, vì mọi chính sách ε-mềm tới G hầu chắc chắn (mục Hướng dẫn và ký hiệu). Lặp chính sách trong lớp ε-mềm, với mỗi vòng giải đúng hệ phương trình của chính sách ε-tham lam hiện tại, cho chính sách ε-mềm tốt nhất với độ dài lượt kỳ vọng $17{,}05$ bước khi có bốn hành động, khớp "khoảng $17$ bước, hơn mức nhỏ nhất $15$ hai bước" của sách (Ví dụ 6.5); chính sách tham lam theo nó đi $15$ bước. Với tám và chín hành động, độ dài lượt kỳ vọng là $8{,}19$ và $8{,}17$, và chính sách tham lam theo nó đi $7$ bước. Độ dài trung bình của $50$ lượt cuối ở bảng trên lớn hơn các giá trị này khoảng $2$ bước, vì bảng còn dao động. Lỗi thường gặp:

- dùng gió của cột đích thay cho cột hiện tại: trái với ví dụ trong đề, và số bước nhỏ nhất với bốn hành động thành $17$ thay cho $15$;
- đọc độ dài trung bình của các lượt ε-tham lam như số bước của chính sách học được: với bốn hành động, $19{,}01$ là độ dài khi còn thăm dò, còn chính sách tham lam tốt nhất đi $15$ bước;
- đánh giá chính sách tham lam bằng một lượt mô phỏng không đặt trần số bước: khi chính sách có vòng lặp, lượt đó không kết thúc.
:::

### Bài tập 06.13. Lưới gió với gió ngẫu nhiên [Lập trình]

**Mức độ:** vận dụng. Mục tiêu học tập 5, 6 và 7 của ghi chú bài giảng; mạch 3.

**Nguồn:** Sutton và Barto (2018), Bài tập 6.10, §6.4, tr. 131; dữ kiện của Ví dụ 6.5, tr. 130 và Bài tập 6.9, tr. 131. Sách chỉ xét tám hành động; câu (a) với bốn và chín hành động, cấu hình $\alpha=0{,}1$ ở câu (b) và câu (c) do học phần thêm.

::: exercise Bài tập 06.13 (Lưới gió với gió ngẫu nhiên)
Thế giới lưới có gió gồm $7$ hàng và $10$ cột; hàng đánh số $1$ đến $7$ từ trên xuống, cột $1$ đến $10$ từ trái sang. Ô xuất phát S ở hàng $4$, cột $1$; ô đích G ở hàng $4$, cột $8$, là trạng thái kết thúc. Ở mỗi bước, gió của cột chứa tác tử trước khi đi đẩy ô kế tiếp lên thêm một số ô:

- cột $1$ đến $3$: gió $0$;
- cột $4$ đến $6$: gió $1$;
- cột $7$ và $8$: gió $2$;
- cột $9$: gió $1$;
- cột $10$: gió $0$.

Vị trí sau mỗi bước được giữ trong lưới; mỗi bước nhận phần thưởng $-1$ cho tới khi vào G; $\gamma=1$. Tác tử dùng tám nước đi của quân vua (lên, xuống, phải, trái và bốn nước chéo, mỗi nước dời nhiều nhất một hàng và một cột trước khi gió tác động), hoặc chín hành động khi thêm đứng yên; câu (a) xét thêm bốn hành động thường lên, xuống, phải, trái. Gió giờ là ngẫu nhiên ở các cột có gió: với xác suất $\tfrac13$ mỗi trường hợp, tác tử bị đẩy lên đúng số ô ghi dưới cột, nhiều hơn một ô, hoặc ít hơn một ô; ở cột có gió $0$, không có gió. Ví dụ: tác tử ở ô ngay bên phải G chọn trái thì tới ô ngay trên G, ô cao hơn G hai hàng, hoặc G, mỗi trường hợp với xác suất $\tfrac13$.

- (a) Tính số bước kỳ vọng nhỏ nhất từ S tới G với bốn hành động thường, với tám và với chín hành động.
- (b) Chạy bản cài Sarsa của Bài tập 06.12 (mã tự viết, hoặc mã trong lời giải Bài tập 06.12 lưu thành tệp `ma_0612.py`) với gió ngẫu nhiên, $\varepsilon=0{,}1$, $Q=0$, mười hạt giống, cho tám và chín hành động, với hai cấu hình: $\alpha=0{,}5$ trong $50\,000$ bước; $\alpha=0{,}1$ trong $200\,000$ bước. Ghi độ dài trung bình của $50$ lượt cuối với cấu hình thứ nhất và của $200$ lượt cuối với cấu hình thứ hai, và số bước kỳ vọng của chính sách tham lam theo bảng cuối.
- (c) Kiểm các giả thiết của Định lý 06.18 cho hai cấu hình ở (b). Giải thích vì sao chính sách tham lam theo bảng cuối có thể không tới G, dù mọi lượt huấn luyện đều tới G.
:::

::: hint Gợi ý Bài tập 06.13
Ở cột có gió, mỗi hành động cho ba ô kế tiếp, mỗi ô với xác suất $\tfrac13$; ở cột không gió, một ô. Ở (a), lặp giá trị cho số bước kỳ vọng $T(s)=1+\min_a\operatorname{mean}_{s'}T(s')$ với $T(\mathrm G)=0$, trong đó trung bình lấy trên các ô kế tiếp. Ở (b), chính sách tham lam tất định có thể không tới G; kiểm điều đó trước khi tính số bước kỳ vọng. Ở (c), so cấu hình với Nhận xét 06.16, Định nghĩa 06.11 và Định nghĩa 06.17, như Bài tập 06.5(c) của ghi chú.
:::

::: solution Lời giải Bài tập 06.13
**Câu (a).** Mã dưới đây nhập các hàm từ tệp `ma_0612.py`, tức mã trong lời giải Bài tập 06.12; hàm `outcomes` của tệp đó trả ba ô kế tiếp khi `stochastic=True`.

```python fold
from ma_0612 import (MOVES4, MOVES8, MOVES9, evaluate,
                     expected_steps, sarsa_windy, shortest)

for moves in (MOVES4, MOVES8, MOVES9):
    best = expected_steps(shortest(moves, True), moves, True)
    print(len(moves), best)
for moves in (MOVES8, MOVES9):
    for alpha, n_steps, k in ((0.5, 50_000, 50), (0.1, 200_000, 200)):
        last, steps = [], []
        for seed in range(10):
            Q, L = sarsa_windy(moves, n_steps, alpha=alpha,
                               stochastic=True, seed=seed)
            last.append(sum(L[-k:]) / k)
            steps.append(round(evaluate(Q, moves, True), 2))
        print(len(moves), alpha, sum(last) / 10, steps)
```

Lặp giá trị cho số bước kỳ vọng nhỏ nhất:

| Tập hành động | Gió tất định (Bài tập 06.12) | Gió ngẫu nhiên |
|---|---:|---:|
| 4 | $15$ | $\tfrac{15038}{729}\approx20{,}63$ |
| 8 | $7$ | $\tfrac{13322}{1215}\approx10{,}96$ |
| 9 | $7$ | $\tfrac{13322}{1215}\approx10{,}96$ |

Gió ngẫu nhiên thêm gần $4$ bước kỳ vọng với tám hành động. Hành động đứng yên vẫn không giảm số bước kỳ vọng nhỏ nhất.

**Câu (b).** Độ dài trung bình lấy trên $50$ lượt cuối khi $\alpha=0{,}5$ và trên $200$ lượt cuối khi $\alpha=0{,}1$, rồi lấy trung bình trên mười hạt giống. Như ở Bài tập 06.12, các số là của đúng mã trên và phụ thuộc hạt giống cùng cách cài; mốc không phụ thuộc cách cài là các giá trị đúng ở (a) và ở phần kiểm tra lại.

Cấu hình $\alpha=0{,}5$, $50\,000$ bước:

| Số hành động | Độ dài trung bình $50$ lượt cuối | Số hạt giống có chính sách tham lam tới G |
|---:|---:|---:|
| 8 | $45{,}02$ | $3$ |
| 9 | $29{,}85$ | $4$ |

Cấu hình $\alpha=0{,}1$, $200\,000$ bước:

| Số hành động | Độ dài trung bình $200$ lượt cuối | Số hạt giống có chính sách tham lam tới G |
|---:|---:|---:|
| 8 | $15{,}93$ | $9$ |
| 9 | $14{,}71$ | $10$ |

Số bước kỳ vọng của các chính sách tham lam tới được G:

- tám hành động, $\alpha=0{,}5$: từ $15{,}07$ tới $16{,}44$;
- chín hành động, $\alpha=0{,}5$: từ $13{,}30$ tới $22{,}88$;
- tám hành động, $\alpha=0{,}1$: từ $12{,}11$ tới $15{,}66$, trung bình $13{,}30$;
- chín hành động, $\alpha=0{,}1$: từ $10{,}98$ tới $15{,}21$, trung bình $12{,}01$.

Ở mười hạt giống này, với $\alpha=0{,}5$, phần lớn chính sách tham lam không tới G, và các lượt cuối dài gấp $2{,}7$ tới $4{,}1$ lần mức tối ưu $10{,}96$ ở (a). Với $\alpha=0{,}1$ và nhiều bước hơn, $19$ trên $20$ chính sách tham lam tới G, mỗi chính sách dài hơn mức tối ưu từ $0{,}02$ tới $4{,}70$ bước.

**Câu (c).** Cả hai cấu hình vi phạm ba giả thiết của Định lý 06.18:

- $\gamma=1$, trong khi Nhận xét 06.16 đòi $0\le\gamma<1$;
- $\varepsilon=0{,}1$ cố định: khối xác suất trên hành động tham lam giữ ở $0{,}9+\tfrac{0{,}1}m<1$, nên thuộc tính tham lam trong giới hạn của GLIE (Định nghĩa 06.11) không thỏa;
- bước học hằng: $\sum_n\alpha^2=\infty$, nên điều kiện Robbins–Monro theo cặp (Định nghĩa 06.17) không thỏa.

Định lý 06.18 vì vậy không cho kết luận nào. Theo Nhận xét 06.19, với $\varepsilon$ cố định, nếu bảng ổn định thì nó là $q$ của chính sách ε-mềm tốt nhất; nhận xét đó đặt $\gamma<1$, nhưng kết luận vẫn đúng ở đây vì mọi chính sách ε-mềm tới G hầu chắc chắn; với bước học hằng, gió ngẫu nhiên và hành động kế tiếp ngẫu nhiên làm mục tiêu ngẫu nhiên, nên bảng dao động quanh điểm đó, với biên độ lớn hơn khi $\alpha$ lớn. Một dao động đủ lớn có thể làm hành động tham lam ở vài ô dẫn vào nhau thành một vòng lặp. Chính sách tham lam là tất định và không thăm dò, nên khi rơi vào vòng lặp đó, nó không bao giờ tới G. Hành vi ε-tham lam chọn mọi hành động với xác suất ít nhất $\tfrac{0{,}1}m$, nên thoát được vòng lặp hầu chắc chắn, và mọi lượt huấn luyện kết thúc hầu chắc chắn.

**Kiểm tra lại.** Giải hệ tuyến tính $T(s)=1+\operatorname{mean}_{s'}T(s')$ bằng số hữu tỉ cho chính sách mà lặp giá trị tìm được cho đúng $\tfrac{13322}{1215}$ với tám và chín hành động, $\tfrac{15038}{729}$ với bốn hành động. Với $T$ đúng đó, không hành động nào ở ô nào cho $1+\operatorname{mean}_{s'}T(s')<T(s)$; mọi chính sách khác vì vậy không đi ít bước kỳ vọng hơn, nên các giá trị ở (a) là tối ưu. Trường hợp biên: cùng mã với `stochastic=False` cho $15$ và $7$, đúng số bước nhỏ nhất của Bài tập 06.12(a); số bước kỳ vọng của mọi chính sách tham lam ở bảng (b) cũng khớp nghiệm của hệ tuyến tính tương ứng tới sai số dưới $10^{-6}$. Chính sách ε-mềm tốt nhất với $\varepsilon=0{,}1$ có độ dài lượt kỳ vọng $13{,}44$ với tám hành động và $13{,}40$ với chín hành động, và chính sách tham lam theo nó đi $10{,}96$ bước kỳ vọng; với $\alpha=0{,}1$, độ dài trung bình $15{,}93$ và $14{,}71$ ở (b) lớn hơn các giá trị đó $2{,}49$ và $1{,}31$ bước. Lỗi thường gặp:

- cho gió ngẫu nhiên cả ở cột có gió $0$: trái với đề, và số bước kỳ vọng nhỏ nhất với tám hành động thành $11{,}66$ thay cho $10{,}96$;
- kết luận Sarsa không học được trên gió ngẫu nhiên từ cấu hình $\alpha=0{,}5$: với $\alpha=0{,}1$, mọi hạt giống trừ một cho chính sách tham lam tới G;
- đánh giá chính sách tham lam bằng một lượt mô phỏng: với gió ngẫu nhiên, một lượt cho một độ dài ngẫu nhiên, không phải số bước kỳ vọng, và một vòng lặp chỉ gặp với xác suất nhỏ có thể không hiện ra.
:::

## Tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press:
  - Bài tập 5.3, §5.2, tr. 97, cùng quy ước sơ đồ cập nhật ở §3.5, tr. 59, và §5.1, tr. 94–95 (Bài tập 06.7);
  - Bài tập 5.4 và mã giả Monte Carlo ES, §5.3, tr. 99, cùng trung bình gia tăng, §2.4, tr. 31 (Bài tập 06.9);
  - Bài tập 6.8, §6.4, tr. 129, và đẳng thức (6.6), §6.1, tr. 121 (Bài tập 06.10);
  - Ví dụ 6.5, tr. 130, Bài tập 6.9 và 6.10, §6.4, tr. 131 (Bài tập 06.12, 06.13);
  - Bài tập 6.11 và 6.12, §6.5, tr. 132, cùng thuật toán Sarsa, tr. 130, và Q-learning, tr. 131 (Bài tập 06.8, 06.11).
- [Ghi chú bài giảng Bài 06](material-viewer.html?doc=materials/lec-06/lecture-note.md&deck=lecture-06-dieu-khien-phi-mo-hinh.html): ký hiệu và các số hiệu được dẫn trong đề và lời giải.
