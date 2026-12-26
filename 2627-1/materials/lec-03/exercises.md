# Bài tập Bài 03 — Phương trình Bellman

Tệp gồm tám bài, Bài tập 03.7–03.14, đánh số tiếp theo sáu bài tập củng cố của [ghi chú bài giảng](material-viewer.html?doc=materials/lec-03/lecture-note.md&deck=lecture-03-qua-trinh-quyet-dinh-markov.html) (Bài tập 03.1–03.6) và không lặp đề bài nào của ghi chú. Mọi bài lấy từ bài tập chương 3 của Sutton và Barto (2018); mỗi bài ghi số bài, mục và trang của sách. Dữ kiện của mọi bài được chép lại trong khối đề. Các bài chia theo ba mức:

- nhận biết: 03.7, 03.8;
- tính toán hoặc chứng minh: 03.9–03.13;
- vận dụng vào bài toán Học tăng cường: 03.14.

Bảng dưới xếp mỗi bài vào mạch trang chiếu cung cấp kiến thức cuối cùng mà bài cần. Đề của Bài tập 03.8, 03.11 và 03.14 có trên trang chiếu; Bài tập 03.14 là bài tập tổng hợp, có lời giải trên trang chiếu ở cuối mạch 6. Bài của ghi chú đứng sau chữ "ghi chú".

| Mạch | Mở phần | Bài tập |
| --- | --- | --- |
| 1. Mở đầu | [Mở phần](lecture-03-qua-trinh-quyet-dinh-markov.html#/1/1) | — |
| 2. Phương trình Bellman kỳ vọng | [Mở phần](lecture-03-qua-trinh-quyet-dinh-markov.html#/2/1) | 03.7, 03.9, 03.10; ghi chú: 03.1 |
| 3. Dạng ma trận và nghiệm duy nhất | [Mở phần](lecture-03-qua-trinh-quyet-dinh-markov.html#/3/1) | ghi chú: 03.2 |
| 4. Đánh giá chính sách bằng giải hệ | [Mở phần](lecture-03-qua-trinh-quyet-dinh-markov.html#/4/1) | 03.11; ghi chú: 03.3 |
| 5. Thứ tự giữa các chính sách và giá trị tối ưu | [Mở phần](lecture-03-qua-trinh-quyet-dinh-markov.html#/5/1) | ghi chú: 03.4 |
| 6. Phương trình Bellman tối ưu | [Mở phần](lecture-03-qua-trinh-quyet-dinh-markov.html#/6/1) | 03.8, 03.12, 03.13, 03.14; ghi chú: 03.5, 03.6 |
| 7. Tổng kết | [Mở phần](lecture-03-qua-trinh-quyet-dinh-markov.html#/7/1) | — |

## Hướng dẫn và ký hiệu

Ký hiệu, giả thiết và số hiệu theo ghi chú bài giảng Bài 03; số hiệu `02.k` chỉ ghi chú Bài 02. Công thức của ghi chú được dẫn bằng số trong ngoặc, chẳng hạn (2.3); công thức của sách được ghi rõ "của sách". Số thập phân viết bằng dấu phẩy, chẳng hạn $0{,}9$.

**Quá trình quyết định Markov hữu hạn** (Định nghĩa 02.7, 02.8). MDP hữu hạn là bộ $(\mathcal S,\mathcal A,p)$ gồm:

- tập trạng thái không kết thúc $\mathcal S=\{s_1,\dots,s_n\}$; $\mathcal S^+$ là $\mathcal S$ thêm các trạng thái kết thúc;
- tập hành động hợp lệ $\mathcal A(s)$ ở mỗi $s\in\mathcal S$ và tập giá trị phần thưởng $\mathcal R$, đều hữu hạn;
- hàm động lực $p(s',r\mid s,a)=\Pr(S_{t+1}=s',R_{t+1}=r\mid S_t=s,A_t=a)$, như nhau ở mọi bước $t$ và không đổi khi lấy điều kiện thêm theo các bước trước $t$ (tính Markov).

Hệ số chiết khấu $\gamma$ đứng ngoài bộ. Từ $p$ suy ra xác suất chuyển trạng thái và phần thưởng kỳ vọng một bước:
$$
p(s'\mid s,a)=\sum_{r\in\mathcal R}p(s',r\mid s,a),\qquad r(s,a)=\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}r\,p(s',r\mid s,a).
$$

**Quy ước lợi tức** (Định nghĩa 02.9, Mệnh đề 02.10). $R_{t+1}$ là phần thưởng của chuyển từ bước $t$ sang bước $t+1$. Trạng thái kết thúc là trạng thái hấp thụ: sau khi vào đó, mọi phần thưởng bằng $0$. Lợi tức từ bước $t$ là $G_t=\sum_{k\ge0}\gamma^kR_{t+k+1}$, và trên mọi quỹ đạo $G_t=R_{t+1}+\gamma G_{t+1}$. Khi $\lvert R_{t+1}\rvert\le R_{\max}$ và $0\le\gamma<1$, $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$. Mọi bài dùng $0\le\gamma<1$.

**Chính sách và giá trị** (Nhận xét 02.12, Định nghĩa 02.14, 02.15). Chính sách $\pi$ trên trạng thái gán cho mỗi $s\in\mathcal S$ một phân phối $\pi(\cdot\mid s)$ trên $\mathcal A(s)$, không phụ thuộc bước $t$; chính sách tất định viết $\pi(s)$. $\mathbb E_\pi$ là kỳ vọng khi hành động theo $\pi$ và phản hồi theo $p$. Giá trị trạng thái và giá trị hành động là
$$
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s],\qquad q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a],
$$
không phụ thuộc $t$; với $q_\pi$, hành động đầu $A_t=a$ được ấn định, mọi hành động sau theo $\pi$. Giá trị ở trạng thái kết thúc bằng $0$. Một hàm trên $\mathcal S$ viết thành vector cột theo thứ tự $s_1,\dots,s_n$; bất đẳng thức giữa hai vector hiểu theo từng thành phần.

**Hai tầng kỳ vọng và tính Markov của phần tương lai** (Bổ đề 03.1, 03.2). Gọi $H_t=(S_0,A_0,R_1,S_1,\dots,R_t,S_t)$ là lịch sử tới bước $t$, và $h_t$ là một lịch sử có xác suất dương kết thúc ở $s\in\mathcal S$. Với $X$ là một biến ngẫu nhiên bị chặn xác định trên quỹ đạo:

- tầng hành động (Bổ đề 03.1(a)): nếu ở bước $t$ tác tử chọn $A_t$ theo $\pi$, thì $\mathbb E[X\mid H_t=h_t]=\sum_a\pi(a\mid s)\,\mathbb E[X\mid H_t=h_t,A_t=a]$;
- tầng phản hồi (Bổ đề 03.1(b)): với mọi cách chọn $A_t$, $\mathbb E[X\mid H_t=h_t,A_t=a]=\sum_{s',r}p(s',r\mid s,a)\,\mathbb E[X\mid H_t=h_t,A_t=a,S_{t+1}=s',R_{t+1}=r]$;
- phần tương lai (Bổ đề 03.2(b), (d)): nếu tác tử theo $\pi$ từ bước $t$, thì $\mathbb E[G_t\mid H_t=h_t]=v_\pi(s)$; nếu tác tử theo $\pi$ từ bước $t+1$, thì $\mathbb E[G_t\mid H_t=h_t,A_t=a]=q_\pi(s,a)$.

**Phương trình Bellman kỳ vọng cho $v_\pi$** (Định lý 03.5). Với mọi $s\in\mathcal S$,
$$
v_\pi(s)=\sum_{a\in\mathcal A(s)}\pi(a\mid s)\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr].
\tag{2.3}
$$

**Dạng ma trận** (Định nghĩa 03.8, Mệnh đề 03.9, Định lý 03.10). Ma trận chuyển $P_\pi\in\mathbb R^{n\times n}$ và vector phần thưởng $r_\pi\in\mathbb R^n$ của $\pi$ là
$$
(P_\pi)_{ij}=\sum_{a}\pi(a\mid s_i)\,p(s_j\mid s_i,a),\qquad(r_\pi)_i=\sum_a\pi(a\mid s_i)\,r(s_i,a);
$$
$P_\pi$ không có cột cho trạng thái kết thúc. Phương trình (2.3) viết thành $(I-\gamma P_\pi)v_\pi=r_\pi$ (3.1). Với $0\le\gamma<1$, ma trận $I-\gamma P_\pi$ khả nghịch và $v_\pi=(I-\gamma P_\pi)^{-1}r_\pi$ là nghiệm duy nhất. Phần dư của một vector $v$ là $\lVert v-r_\pi-\gamma P_\pi v\rVert_\infty$, với $\lVert x\rVert_\infty=\max_i\lvert x_i\rvert$.

**Thứ tự, giá trị tối ưu và chính sách tham lam** (Định nghĩa 03.13, 03.14, 03.16).

- $\pi\ge\pi'$ nếu $v_\pi(s)\ge v_{\pi'}(s)$ với mọi $s\in\mathcal S$.
- Với $\Pi$ là tập mọi chính sách trên trạng thái, $v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$ và $q_*(s,a)=\sup_{\pi\in\Pi}q_\pi(s,a)$, với $v_*=0$ ở trạng thái kết thúc. Chính sách $\pi_*$ là tối ưu nếu $v_{\pi_*}(s)=v_*(s)$ với mọi $s\in\mathcal S$.
- $\pi$ tham lam theo một hàm $v$ (với $v=0$ ở trạng thái kết thúc) nếu ở mọi $s$, $\pi(a\mid s)>0$ chỉ khi $a$ đạt cực đại của $\sum_{s',r}p(s',r\mid s,a)[r+\gamma v(s')]$ trên $\mathcal A(s)$; $\pi$ tham lam theo một hàm $q$ nếu $\pi(a\mid s)>0$ chỉ khi $a$ đạt cực đại của $q(s,\cdot)$.

**Phương trình Bellman tối ưu và chứng nhận tối ưu** (Định lý 03.17). Phương trình Bellman tối ưu là
$$
v(s)=\max_{a\in\mathcal A(s)}\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v(s')\bigr],\qquad s\in\mathcal S,
\tag{6.1}
$$
với $v(s')=0$ khi $s'$ kết thúc. Nếu $v$ thỏa (6.1) và $0\le\gamma<1$, thì mọi chính sách tham lam theo $v$ có giá trị bằng $v$, mọi $\pi'\in\Pi$ có $v_{\pi'}\le v$, nên $v=v_*$ và mọi chính sách tham lam theo $v$ là tối ưu. Với MDP hữu hạn và $0\le\gamma<1$, (6.1) có đúng một nghiệm, đó là $v_*$ (Szepesvári, 2010, §2.3).

**Xe đua** (Ví dụ 03.1). Trạng thái Mát ($\mathrm M$), Nóng ($\mathrm N$), Quá nhiệt ($\mathrm Q$); $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ là trạng thái kết thúc và $v(\mathrm Q)=0$. Ở $\mathrm M$ và $\mathrm N$, người lái chọn chậm ($\mathrm{ch}$) hoặc nhanh ($\mathrm{nh}$). Hàm động lực:

| $s$ | $a$ | $s'$ | $r$ | $p(s',r\mid s,a)$ |
|---|---|---|---:|---:|
| $\mathrm M$ | $\mathrm{ch}$ | $\mathrm M$ | $1$ | $1$ |
| $\mathrm M$ | $\mathrm{nh}$ | $\mathrm M$ | $2$ | $\tfrac12$ |
| $\mathrm M$ | $\mathrm{nh}$ | $\mathrm N$ | $2$ | $\tfrac12$ |
| $\mathrm N$ | $\mathrm{ch}$ | $\mathrm M$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | $\mathrm{ch}$ | $\mathrm N$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | $\mathrm{nh}$ | $\mathrm Q$ | $-10$ | $1$ |

Do đó $r(\mathrm M,\mathrm{ch})=1$, $r(\mathrm M,\mathrm{nh})=2$, $r(\mathrm N,\mathrm{ch})=1$, $r(\mathrm N,\mathrm{nh})=-10$. Khi đề không nói khác, $\gamma=\tfrac12$. Vector viết theo thứ tự $(\mathrm M;\mathrm N)$. Năm chính sách và giá trị của chúng với $\gamma=\tfrac12$ (Ví dụ 03.8, Bài tập 03.3):

| Chính sách | Ở $\mathrm M$ | Ở $\mathrm N$ | $v_\pi(\mathrm M)$ | $v_\pi(\mathrm N)$ |
|---|---|---|---:|---:|
| $\pi_1$ | nhanh | chậm | $3{,}5$ | $2{,}5$ |
| $\pi_{\mathrm{ch}}$ (luôn chậm) | chậm | chậm | $2$ | $2$ |
| $\pi_2$ | chậm | nhanh | $2$ | $-10$ |
| $\pi_{\mathrm{nh}}$ (luôn nhanh) | nhanh | nhanh | $-\tfrac23$ | $-10$ |
| $\pi_{\mathrm{deu}}$ (chọn đều) | mỗi hành động $\tfrac12$ | mỗi hành động $\tfrac12$ | $\tfrac{24}{17}$ | $-\tfrac{84}{17}$ |

Với $\gamma=\tfrac12$, $\pi_1$ là chính sách tối ưu và $v_*=(3{,}5;2{,}5)$ (Ví dụ 03.10).

**Tương ứng với sách.** Hàm $p(s',r\mid s,a)$ là (3.2) của sách; $p(s'\mid s,a)$ và $r(s,a)$ là (3.4), (3.5) của sách; (2.3) là (3.14) của sách; (6.1) là (3.19) của sách. Sách viết $\max_\pi$ cho $\sup_{\pi\in\Pi}$ ở (3.15), (3.16) của sách.

## Mức nhận biết

### Bài tập 03.7. Hai sơ đồ cập nhật một tầng

**Mức độ:** nhận biết; mục tiêu học tập 1 và 2; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.18 và 3.19, §3.5, trang 62; đẳng thức thứ hai của câu (b) cũng là lời giải Bài tập 3.13, trang 58; câu (c), (d) do học phần thêm.

::: exercise Bài tập 03.7 (Hai sơ đồ cập nhật một tầng)
Cho MDP hữu hạn với hàm động lực $p(s',r\mid s,a)$, chính sách $\pi$ trên trạng thái, phần thưởng bị chặn và $0\le\gamma<1$. Xét một bước $t$.

- (a) Giá trị của một trạng thái phụ thuộc giá trị của các hành động chọn được ở đó và xác suất chính sách chọn từng hành động. Sơ đồ tương ứng có gốc là trạng thái $s$, mỗi nhánh là một hành động $a\in\mathcal A(s)$ mang xác suất $\pi(a\mid s)$, và lá của nhánh $a$ mang giá trị $q_\pi(s,a)$. Xét một quá trình trong đó tác tử theo $\pi$ ở mọi bước, và $s\in\mathcal S$ có $\Pr_\pi(S_t=s)>0$. Viết $v_\pi(s)$ thành kỳ vọng của $q_\pi(S_t,A_t)$ khi biết $S_t=s$, lấy khi tác tử theo $\pi$. Sau đó viết đẳng thức thứ hai, trong đó kỳ vọng được khai triển theo $\pi(a\mid s)$ và không còn ký hiệu kỳ vọng.
- (b) Giá trị của một hành động phụ thuộc phần thưởng kỳ vọng ở bước kế và tổng kỳ vọng của các phần thưởng còn lại. Sơ đồ tương ứng có gốc là cặp $(s,a)$, mỗi nhánh là một phản hồi $(s',r)$, và lá của nhánh $(s',r)$ mang giá trị $v_\pi(s')$. Xét một quá trình trong đó tác tử chọn hành động theo một quy tắc bất kỳ dựa trên lịch sử, và $s\in\mathcal S$, $a\in\mathcal A(s)$ có $\Pr(S_t=s,A_t=a)>0$. Viết $q_\pi(s,a)$ thành kỳ vọng của $R_{t+1}+\gamma\,v_\pi(S_{t+1})$ khi biết $S_t=s$, $A_t=a$; kỳ vọng này không lấy theo chính sách $\pi$. Sau đó viết đẳng thức thứ hai theo $p(s',r\mid s,a)$, không còn ký hiệu kỳ vọng.
- (c) Nêu kết quả cho phép kỳ vọng ở câu (b) không mang chỉ số $\pi$, và chỉ ra chỗ chính sách $\pi$ còn có mặt trong đẳng thức của câu (b).
- (d) Chỉ ra bước nào trong chứng minh phương trình Bellman (Định lý 03.5) dùng việc $\pi$ không phụ thuộc bước $t$. Nêu điều gì hỏng khi người lái xe đua, với $\gamma=\tfrac12$, theo $\pi_1$ ở hai bước đầu rồi theo luôn nhanh $\pi_{\mathrm{nh}}$.
:::

::: hint Gợi ý Bài tập 03.7
Ở mỗi câu, biến trong kỳ vọng là hàm của một biến nhận hữu hạn giá trị: $A_t$ ở câu (a), cặp $(S_{t+1},R_{t+1})$ ở câu (b). Tìm phân phối có điều kiện của biến đó khi biết lịch sử tới bước $t$.
:::

::: solution Lời giải Bài tập 03.7
**Câu (a).**
$$
v_\pi(s)=\mathbb E_\pi\bigl[q_\pi(S_t,A_t)\mid S_t=s\bigr]=\sum_{a\in\mathcal A(s)}\pi(a\mid s)\,q_\pi(s,a).
$$
Khi biết $S_t=s$, biến $q_\pi(S_t,A_t)$ bằng $q_\pi(s,A_t)$, nên kỳ vọng của nó là $\sum_a\Pr_\pi(A_t=a\mid S_t=s)\,q_\pi(s,a)$. Theo Nhận xét 02.12, $\Pr_\pi(A_t=a\mid H_t=h_t)=\pi(a\mid s)$ với mọi lịch sử $h_t$ có xác suất dương kết thúc ở $s$. Lấy trung bình theo các lịch sử đó, với trọng số $\Pr_\pi(H_t=h_t\mid S_t=s)$ có tổng $1$, ta được $\Pr_\pi(A_t=a\mid S_t=s)=\pi(a\mid s)$. Vế phải bằng $v_\pi(s)$ theo (2.2) của Mệnh đề 03.4.

**Câu (b).**
$$
q_\pi(s,a)=\mathbb E\bigl[R_{t+1}+\gamma\,v_\pi(S_{t+1})\mid S_t=s,A_t=a\bigr]=\sum_{s'\in\mathcal S^+}\sum_{r\in\mathcal R}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr].
$$
Biến $R_{t+1}+\gamma\,v_\pi(S_{t+1})$ là hàm của $(S_{t+1},R_{t+1})$. Với mỗi lịch sử $h_t$ có xác suất dương kết thúc ở $s$ và có $\Pr(H_t=h_t,A_t=a)>0$, tầng phản hồi (Bổ đề 03.1(b)) cho cặp này phân phối $p(\cdot,\cdot\mid s,a)$. Lấy trung bình theo các lịch sử đó, phân phối có điều kiện khi biết $S_t=s$, $A_t=a$ vẫn là $p(\cdot,\cdot\mid s,a)$, nên kỳ vọng ở giữa bằng vế phải. Vế phải bằng $q_\pi(s,a)$ theo (2.1) của Mệnh đề 03.3, với $v_\pi(s')=0$ khi $s'$ kết thúc.

**Câu (c).** Kết quả đó là tầng phản hồi, Bổ đề 03.1(b): khi biết trạng thái và hành động ở bước $t$, cặp $(S_{t+1},R_{t+1})$ có phân phối $p(\cdot,\cdot\mid s,a)$ dù hành động được chọn theo quy tắc nào. Đó là chỗ dùng tính Markov của trạng thái, qua quy tắc sinh phản hồi theo $p$ của Định nghĩa 02.8. Câu (a) thì cần tác tử theo $\pi$ ở bước $t$, vì trọng số $\pi(a\mid s)$ là phân phối của $A_t$. Ở câu (b), chính sách có mặt qua hàm $v_\pi$ của trạng thái kế, tức qua các hành động từ bước $t+1$ trở đi; đẳng thức đúng cả khi $\pi(a\mid s)=0$.

**Câu (d).** Đó là bước ở dòng cuối của chứng minh: kỳ vọng của lợi tức từ bước $t+1$, khi biết lịch sử tới $S_{t+1}=s'$, được thay bằng $v_\pi(s')$, theo Bổ đề 03.2(b). Bổ đề này cần cùng hàm $\pi$ ở mọi bước, nên con số thay vào không phụ thuộc $t$. Khi người lái theo $\pi_1$ ở bước $0$, $1$ rồi theo $\pi_{\mathrm{nh}}$, với $\gamma=\tfrac12$, lợi tức kỳ vọng từ Nóng ở bước $2$ là $-10$, vì xe lái nhanh vào $\mathrm Q$. Ở bước $1$, xe lái chậm một bước rồi theo $\pi_{\mathrm{nh}}$, nên lợi tức kỳ vọng là $1+\tfrac12\bigl(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10)\bigr)=-\tfrac53$. Hai số khác nhau, nên không có một số $v(\mathrm N)$ chung để đặt vào vế phải của câu (b).

**Kiểm tra lại.** Thế đẳng thức thứ hai của câu (b) vào câu (a) ta được (2.3). Trên xe đua với chính sách chọn đều $\pi_{\mathrm{deu}}$ và $\gamma=\tfrac12$, Bài tập 03.3 cho $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$. Câu (b) cho
$$
q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot\tfrac{24}{17}=\tfrac{29}{17},\qquad q(\mathrm M,\mathrm{nh})=2+\tfrac12\bigl(\tfrac12\cdot\tfrac{24}{17}-\tfrac12\cdot\tfrac{84}{17}\bigr)=\tfrac{19}{17},
$$
và câu (a) cho $\tfrac12\cdot\tfrac{29}{17}+\tfrac12\cdot\tfrac{19}{17}=\tfrac{24}{17}=v_{\pi_{\mathrm{deu}}}(\mathrm M)$. Hai lỗi thường gặp:

- thay trung bình ở câu (a) bằng $\max_aq_\pi(s,a)$: được $\tfrac{29}{17}$, khác $\tfrac{24}{17}$;
- thêm thừa số $\pi(a\mid s)$ trước tổng ở câu (b): được $q(\mathrm M,\mathrm{ch})=\tfrac12\cdot\tfrac{29}{17}=\tfrac{29}{34}$, và câu (a) cho $\tfrac{12}{17}$ thay cho $\tfrac{24}{17}$.
:::

### Bài tập 03.8. Giá trị tối ưu và chính sách tối ưu viết qua nhau

**Mức độ:** nhận biết; mục tiêu học tập 5 và 6; mạch 6. Trùng trang chiếu [Bài tập 03.8: giá trị tối ưu và chính sách tối ưu viết qua nhau](lecture-03-qua-trinh-quyet-dinh-markov.html#/6/12).

**Nguồn:** Sutton và Barto (2018), Bài tập 3.25, 3.26, 3.27 và 3.28, §3.6, trang 67.

::: exercise Bài tập 03.8 (Giá trị tối ưu và chính sách tối ưu viết qua nhau)
Cho MDP hữu hạn với hàm động lực bốn biến $p(s',r\mid s,a)$ và $0\le\gamma<1$. Giá trị tối ưu $v_*$, giá trị hành động tối ưu $q_*$ và chính sách tối ưu như ở Định nghĩa 03.14; $v_*$ là nghiệm của phương trình Bellman tối ưu (6.1).

- (a) Viết $v_*$ theo $q_*$.
- (b) Viết $q_*$ theo $v_*$ và $p(s',r\mid s,a)$.
- (c) Viết một chính sách tối ưu $\pi_*$ theo $q_*$.
- (d) Viết một chính sách tối ưu $\pi_*$ theo $v_*$ và $p(s',r\mid s,a)$.
- (e) Nêu những gì tác tử cần biết ở trạng thái hiện tại $s$ để chọn hành động theo câu (c), và theo câu (d).
:::

::: hint Gợi ý Bài tập 03.8
Bắt đầu từ câu (b). Theo định nghĩa, $q_*(s,a)=\sup_\pi q_\pi(s,a)$; dùng (2.1) để chặn mọi $q_{\pi'}(s,a)$, rồi dùng một chính sách tham lam theo $v_*$ để đạt cận trên. Câu (c), (d) dùng chính sách tham lam và Định lý 03.17.
:::

::: solution Lời giải Bài tập 03.8
**Câu (b).**
$$
q_*(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_*(s')\bigr],\qquad s\in\mathcal S,\ a\in\mathcal A(s).
$$
Đây là dòng đầu của (6.2), Hệ quả 03.18. Với mọi $\pi'\in\Pi$, (2.1) và $v_{\pi'}\le v_*$ cho $q_{\pi'}(s,a)\le\sum_{s',r}p(s',r\mid s,a)[r+\gamma v_*(s')]$; một chính sách $\pi$ tham lam theo $v_*$ có $v_\pi=v_*$ (Định lý 03.17), nên đạt dấu bằng. Do đó cận trên đúng $q_*(s,a)$ bằng vế phải.

**Câu (a).** Vế phải của (6.1) là cực đại theo $a$ của vế phải câu (b), nên
$$
v_*(s)=\max_{a\in\mathcal A(s)}q_*(s,a).
$$

**Câu (c).** Chọn ở mỗi $s$ một hành động đạt cực đại của $q_*(s,\cdot)$, với một quy tắc phá hòa cố định khi có nhiều hành động cùng đạt:
$$
\pi_*(s)\in\operatorname*{arg\,max}_{a\in\mathcal A(s)}q_*(s,a).
$$
Tổng quát hơn, mọi chính sách có $\pi_*(a\mid s)>0$ chỉ khi $a\in\operatorname{arg\,max}_{a'}q_*(s,a')$ đều tối ưu. Theo câu (b), các $a$ đạt cực đại của $q_*(s,\cdot)$ đúng là các $a$ đạt cực đại trong (6.1), nên chính sách đó tham lam theo $v_*$, và Định lý 03.17 cho nó tối ưu.

**Câu (d).** Thay $q_*$ bằng vế phải của câu (b):
$$
\pi_*(s)\in\operatorname*{arg\,max}_{a\in\mathcal A(s)}\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_*(s')\bigr].
$$
Đây là chính sách tham lam theo $v_*$; theo Định lý 03.17, nó tối ưu.

**Câu (e).** Theo câu (c), tác tử chỉ cần các số $q_*(s,a)$, $a\in\mathcal A(s)$, ở trạng thái hiện tại. Theo câu (d), tác tử cần $p(\cdot,\cdot\mid s,a)$ cho mọi $a\in\mathcal A(s)$ và $v_*$ ở mọi trạng thái kế có xác suất dương, để nhìn trước một bước.

**Kiểm tra lại.** Trên xe đua với $\gamma=\tfrac12$, Ví dụ 03.10 cho $q_*=(2{,}75;\,3{,}5;\,2{,}5;\,-10)$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$. Câu (a) cho $v_*(\mathrm M)=\max\{2{,}75;3{,}5\}=3{,}5$ và $v_*(\mathrm N)=\max\{2{,}5;-10\}=2{,}5$, đúng $v_{\pi_1}$; câu (c) chọn nhanh ở Mát, chậm ở Nóng, tức $\pi_1$. Hai lỗi thường gặp:

- viết $\pi_*(s)=\max_aq_*(s,a)$: ở Mát được con số $3{,}5$, không phải một hành động;
- lấy trung bình thay cho cực đại ở câu (a): $\tfrac12(2{,}75+3{,}5)=3{,}125$, nhỏ hơn $v_*(\mathrm M)=3{,}5$.
:::

## Mức tính toán hoặc chứng minh

### Bài tập 03.9. Giá trị hành động từ giá trị trạng thái

**Mức độ:** tính toán; mục tiêu học tập 1; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.13, §3.5, trang 58, tính trên xe đua của ghi chú; đẳng thức mà bài của sách yêu cầu là (2.1).

::: exercise Bài tập 03.9 (Giá trị hành động từ giá trị trạng thái)
Theo (2.1), $q_\pi(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr]$, với $v_\pi(s')=0$ khi $s'$ kết thúc. Xe đua với $\gamma=\tfrac12$: $p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$; $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$; $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$; $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$; $\mathrm Q$ kết thúc. Luôn chậm $\pi_{\mathrm{ch}}$ có $v_{\pi_{\mathrm{ch}}}=(2;2)$; chính sách $\pi_2$, chậm ở Mát và nhanh ở Nóng, có $v_{\pi_2}=(2;-10)$.

- (a) Tính $q_{\pi_{\mathrm{ch}}}(s,a)$ và $q_{\pi_2}(s,a)$ cho bốn cặp $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$.
- (b) Với mỗi chính sách ở câu (a), chỉ ra các cặp có $q_\pi(s,a)>v_\pi(s)$ và diễn giải con số đó bằng hành vi của người lái.
:::

::: hint Gợi ý Bài tập 03.9
Mỗi cặp $(s,a)$ có một hoặc hai phản hồi; nhân giá trị của trạng thái kế với $\gamma=\tfrac12$ và nhớ $v(\mathrm Q)=0$.
:::

::: solution Lời giải Bài tập 03.9
**Câu (a).** Với $\pi_{\mathrm{ch}}$, trung bình giá trị của trạng thái kế dưới nhanh ở Mát và dưới chậm ở Nóng là $\tfrac12\cdot2+\tfrac12\cdot2=2$:
$$
\begin{aligned}
q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})&=1+\tfrac12\cdot2=2,\\
q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{nh})&=2+\tfrac12\cdot2=3,\\
q_{\pi_{\mathrm{ch}}}(\mathrm N,\mathrm{ch})&=1+\tfrac12\cdot2=2,\\
q_{\pi_{\mathrm{ch}}}(\mathrm N,\mathrm{nh})&=-10+\tfrac12\cdot0=-10.
\end{aligned}
$$
Với $\pi_2$, trung bình đó là $\tfrac12\cdot2+\tfrac12\cdot(-10)=-4$:
$$
\begin{aligned}
q_{\pi_2}(\mathrm M,\mathrm{ch})&=1+\tfrac12\cdot2=2,\\
q_{\pi_2}(\mathrm M,\mathrm{nh})&=2+\tfrac12\cdot(-4)=0,\\
q_{\pi_2}(\mathrm N,\mathrm{ch})&=1+\tfrac12\cdot(-4)=-1,\\
q_{\pi_2}(\mathrm N,\mathrm{nh})&=-10+\tfrac12\cdot0=-10.
\end{aligned}
$$

**Câu (b).** Với $\pi_{\mathrm{ch}}$, chỉ cặp $(\mathrm M,\mathrm{nh})$ có $q>v$: $3>2$. Lái nhanh một bước ở Mát rồi luôn chậm cho lợi tức kỳ vọng lớn hơn luôn chậm $1$, vì phần thưởng đầu tăng từ $1$ lên $2$ còn hai trạng thái kế có cùng giá trị $2$.

Với $\pi_2$, chỉ cặp $(\mathrm N,\mathrm{ch})$ có $q>v$: $-1>-10$. Ở Nóng, $\pi_2$ lái nhanh và quá nhiệt ngay. Lái chậm một bước nhận $1$, rồi với xác suất $\tfrac12$ xe về Mát và lái chậm mãi (giá trị $2$), với xác suất $\tfrac12$ xe ở lại Nóng rồi quá nhiệt (giá trị $-10$).

**Kiểm tra lại.** Với chính sách tất định, (2.2) cho $q_\pi(s,\pi(s))=v_\pi(s)$: $q_{\pi_{\mathrm{ch}}}(\mathrm M,\mathrm{ch})=q_{\pi_{\mathrm{ch}}}(\mathrm N,\mathrm{ch})=2$, $q_{\pi_2}(\mathrm M,\mathrm{ch})=2$ và $q_{\pi_2}(\mathrm N,\mathrm{nh})=-10$, đúng các thành phần của $v_{\pi_{\mathrm{ch}}}$, $v_{\pi_2}$. Hai lỗi thường gặp: dùng $v_\pi(s)$ của trạng thái hiện tại thay cho $v_\pi(s')$, chẳng hạn $q_{\pi_2}(\mathrm N,\mathrm{ch})=1+\tfrac12\cdot(-10)=-4$; thêm thừa số $\pi(a\mid s)$, làm mọi cặp không được chọn có $q=0$.
:::

### Bài tập 03.10. Phương trình Bellman cho giá trị hành động

**Mức độ:** chứng minh và tính toán; mục tiêu học tập 1; mạch 2.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.17, §3.5, trang 61; đẳng thức (3.14) của sách, trang 59; câu (b) tính trên xe đua của ghi chú.

::: exercise Bài tập 03.10 (Phương trình Bellman cho giá trị hành động)
Cho MDP hữu hạn với hàm động lực bốn biến $p(s',r\mid s,a)$, chính sách $\pi$ trên trạng thái, phần thưởng bị chặn và $0\le\gamma<1$. Với giá trị trạng thái, (3.14) của sách là chuỗi đẳng thức
$$
\begin{aligned}
v_\pi(s)&=\mathbb E_\pi[G_t\mid S_t=s]=\mathbb E_\pi[R_{t+1}+\gamma G_{t+1}\mid S_t=s]\\
&=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\,\mathbb E_\pi[G_{t+1}\mid S_{t+1}=s']\Bigr]\\
&=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr].
\end{aligned}
$$
Sơ đồ cập nhật của $q_\pi$ có gốc là cặp $(s,a)$; tầng cạnh trên mang $p(s',r\mid s,a)$ và dẫn tới các trạng thái kế $s'$; tầng cạnh dưới mang $\pi(a'\mid s')$ và dẫn tới các cặp $(s',a')$. Khi $s'$ kết thúc, mọi giá trị và mọi tổng theo $a'$ bằng $0$.

- (a) Viết phương trình Bellman cho giá trị hành động: biểu diễn $q_\pi(s,a)$, với $s\in\mathcal S$, $a\in\mathcal A(s)$, qua các giá trị $q_\pi(s',a')$ của các cặp kế. Trình bày thành một chuỗi đẳng thức tương tự (3.14) của sách, xuất phát từ định nghĩa của $q_\pi(s,a)$, và nêu căn cứ của từng đẳng thức.
- (b) Trên xe đua với $\gamma=\tfrac12$ ($p(\mathrm M,1\mid\mathrm M,\mathrm{ch})=1$; $p(\mathrm M,2\mid\mathrm M,\mathrm{nh})=p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$; $p(\mathrm M,1\mid\mathrm N,\mathrm{ch})=p(\mathrm N,1\mid\mathrm N,\mathrm{ch})=\tfrac12$; $p(\mathrm Q,-10\mid\mathrm N,\mathrm{nh})=1$; $\mathrm Q$ kết thúc), Bài tập 03.3 cho chính sách chọn đều $\pi_{\mathrm{deu}}$, với $\pi_{\mathrm{deu}}(\mathrm{ch}\mid s)=\pi_{\mathrm{deu}}(\mathrm{nh}\mid s)=\tfrac12$ ở cả hai trạng thái, các giá trị
$$
q_{\pi_{\mathrm{deu}}}(\mathrm M,\mathrm{ch})=\tfrac{29}{17},\quad q_{\pi_{\mathrm{deu}}}(\mathrm M,\mathrm{nh})=\tfrac{19}{17},\quad q_{\pi_{\mathrm{deu}}}(\mathrm N,\mathrm{ch})=\tfrac2{17},\quad q_{\pi_{\mathrm{deu}}}(\mathrm N,\mathrm{nh})=-10.
$$
Kiểm phương trình của câu (a) tại cả bốn cặp.
:::

::: hint Gợi ý Bài tập 03.10
So với (3.14) của sách, hai tầng kỳ vọng đổi thứ tự: tầng phản hồi đi trước, vì hành động đầu đã ấn định; tầng hành động đi sau, ở trạng thái kế $s'$. Ở câu (b), tính trước $\sum_{a'}\pi_{\mathrm{deu}}(a'\mid s')\,q_{\pi_{\mathrm{deu}}}(s',a')$ cho $s'=\mathrm M$ và $s'=\mathrm N$.
:::

::: solution Lời giải Bài tập 03.10
**Câu (a).** Xét quá trình xuất phát ở $s$ với $A_0=a$ ấn định, phản hồi theo $p$, mọi hành động từ bước $1$ theo $\pi$; khi đó $H_0=(s)$ và $q_\pi(s,a)=\mathbb E[G_0\mid H_0=(s),A_0=a]$. Mọi lợi tức bị chặn bởi $R_{\max}/(1-\gamma)$, nên mọi kỳ vọng dưới đây tồn tại. Viết $h_1=(s,a,r,s')$.
$$
\begin{aligned}
q_\pi(s,a)&=\mathbb E\bigl[R_1+\gamma G_1\mid H_0=(s),A_0=a\bigr]\\
&=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\,\mathbb E\bigl[G_1\mid H_1=h_1\bigr]\Bigr]\\
&=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\sum_{a'}\pi(a'\mid s')\,\mathbb E\bigl[G_1\mid H_1=h_1,A_1=a'\bigr]\Bigr]\\
&=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\sum_{a'}\pi(a'\mid s')\,q_\pi(s',a')\Bigr].
\end{aligned}
$$

**Tách lợi tức.** Dòng đầu dùng $G_0=R_1+\gamma G_1$ trên mọi quỹ đạo (Mệnh đề 02.10).

**Tầng phản hồi.** Dòng thứ hai là Bổ đề 03.1(b) với $X=R_1+\gamma G_1$; trong nhóm $\{S_1=s',R_1=r\}$, $R_1=r$ đi ra ngoài kỳ vọng.

**Tầng hành động.** Với $s'\in\mathcal S$ và $p(s',r\mid s,a)>0$, tác tử theo $\pi$ ở bước $1$ và $h_1$ kết thúc ở $s'$, nên Bổ đề 03.1(a) với $X=G_1$ cho dòng thứ ba, tổng trên các $a'$ có $\pi(a'\mid s')>0$.

**Phần tương lai.** Với mỗi $a'$ như vậy, tác tử theo $\pi$ từ bước $2$, nên Bổ đề 03.2(d) tại $t=1$ cho $\mathbb E[G_1\mid H_1=h_1,A_1=a']=q_\pi(s',a')$: đó là dòng cuối.

Khi $s'$ kết thúc, $G_1=0$ và tổng trong ngoặc được quy ước bằng $0$. Các số hạng có $p(s',r\mid s,a)=0$ hay $\pi(a'\mid s')=0$ bằng $0$, nên các tổng lấy được trên toàn bộ $\mathcal S^+$, $\mathcal R$, $\mathcal A(s')$. Kết quả là (2.4) của Hệ quả 03.6; ghi chú được (2.4) bằng cách thế (2.2) vào (2.1), còn chuỗi trên đi thẳng từ định nghĩa.

**Câu (b).** Trung bình theo $\pi_{\mathrm{deu}}$ ở hai trạng thái kế:
$$
\begin{aligned}
\tfrac12q(\mathrm M,\mathrm{ch})+\tfrac12q(\mathrm M,\mathrm{nh})&=\tfrac12\cdot\tfrac{29}{17}+\tfrac12\cdot\tfrac{19}{17}=\tfrac{24}{17},\\
\tfrac12q(\mathrm N,\mathrm{ch})+\tfrac12q(\mathrm N,\mathrm{nh})&=\tfrac12\cdot\tfrac2{17}+\tfrac12\cdot(-10)=-\tfrac{84}{17}.
\end{aligned}
$$
Nhanh ở Mát và chậm ở Nóng cùng dẫn tới Mát và Nóng, mỗi trạng thái với xác suất $\tfrac12$, nên ở hai cặp đó, trung bình theo $s'$ của hai số trên bằng $\tfrac12\cdot\tfrac{24}{17}+\tfrac12\cdot\bigl(-\tfrac{84}{17}\bigr)=-\tfrac{30}{17}$. Vế phải của câu (a) ở bốn cặp:
$$
\begin{aligned}
(\mathrm M,\mathrm{ch}):&\quad1+\tfrac12\cdot\tfrac{24}{17}=1+\tfrac{12}{17}=\tfrac{29}{17},\\
(\mathrm M,\mathrm{nh}):&\quad2+\tfrac12\cdot\bigl(-\tfrac{30}{17}\bigr)=2-\tfrac{15}{17}=\tfrac{19}{17},\\
(\mathrm N,\mathrm{ch}):&\quad1+\tfrac12\cdot\bigl(-\tfrac{30}{17}\bigr)=1-\tfrac{15}{17}=\tfrac2{17},\\
(\mathrm N,\mathrm{nh}):&\quad-10+\tfrac12\cdot0=-10.
\end{aligned}
$$
Cả bốn số bằng giá trị đã cho, nên $q_{\pi_{\mathrm{deu}}}$ thỏa phương trình.

**Kiểm tra lại.** Hai trung bình ở câu (b) là $\tfrac{24}{17}$ và $-\tfrac{84}{17}$, đúng $v_{\pi_{\mathrm{deu}}}(\mathrm M)$, $v_{\pi_{\mathrm{deu}}}(\mathrm N)$ của Bài tập 03.3, như (2.2) đòi hỏi. Hai lỗi thường gặp, cả hai đều lộ ra ở câu (b):

- thay trung bình theo $\pi(a'\mid s')$ bằng $\max_{a'}q_\pi(s',a')$: ở $(\mathrm M,\mathrm{ch})$ được $1+\tfrac12\cdot\tfrac{29}{17}=\tfrac{63}{34}$, khác $\tfrac{29}{17}$;
- giữ hành động $a$ ở trạng thái kế, tức dùng $q_\pi(s',a)$ thay cho tổng theo $a'$: ở $(\mathrm M,\mathrm{nh})$ được $2+\tfrac12\bigl(\tfrac12\cdot\tfrac{19}{17}+\tfrac12\cdot(-10)\bigr)=-\tfrac{15}{68}$, khác $\tfrac{19}{17}$.
:::

### Bài tập 03.11. Kiểm phương trình Bellman trên lưới 5×5

**Mức độ:** tính toán; mục tiêu học tập 1 và 3; mạch 4. Trùng trang chiếu [Bài tập 03.11: phương trình Bellman trên lưới 5×5](lecture-03-qua-trinh-quyet-dinh-markov.html#/4/11).

**Nguồn:** Sutton và Barto (2018), Bài tập 3.14, §3.5, trang 60; dữ kiện của Ví dụ 3.5 và Hình 3.2, trang 60; câu (b), (c) do học phần thêm.

::: exercise Bài tập 03.11 (Kiểm phương trình Bellman trên lưới 5×5)
Lưới $5\times5$; mỗi ô là một trạng thái và không có trạng thái kết thúc. Ở mỗi ô có bốn hành động bắc, nam, đông, tây, đưa tác tử sang ô kề theo hướng đó một cách tất định. Phần thưởng và các bước nhảy:

- hành động đi ra ngoài lưới giữ nguyên ô và cho phần thưởng $-1$;
- ở ô $\mathrm A$ (hàng 1, cột 2), mọi hành động đưa tới ô $\mathrm A'$ (hàng 5, cột 2) với phần thưởng $+10$;
- ở ô $\mathrm B$ (hàng 1, cột 4), mọi hành động đưa tới ô $\mathrm B'$ (hàng 3, cột 4) với phần thưởng $+5$;
- mọi bước khác cho phần thưởng $0$.

Chính sách chọn đều chọn mỗi hành động với xác suất $\tfrac14$ ở mọi ô, và $\gamma=0{,}9$. Hình 3.2 của sách cho giá trị $v_\pi$ của chính sách này, làm tròn tới một chữ số thập phân (hàng 1 ở trên cùng, cột 1 ở bên trái):

| | cột 1 | cột 2 | cột 3 | cột 4 | cột 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| hàng 1 | $3{,}3$ | $8{,}8$ | $4{,}4$ | $5{,}3$ | $1{,}5$ |
| hàng 2 | $1{,}5$ | $3{,}0$ | $2{,}3$ | $1{,}9$ | $0{,}5$ |
| hàng 3 | $0{,}1$ | $0{,}7$ | $0{,}7$ | $0{,}4$ | $-0{,}4$ |
| hàng 4 | $-1{,}0$ | $-0{,}4$ | $-0{,}4$ | $-0{,}6$ | $-1{,}2$ |
| hàng 5 | $-1{,}9$ | $-1{,}3$ | $-1{,}2$ | $-1{,}4$ | $-2{,}0$ |

- (a) Phương trình Bellman (2.3) phải đúng ở mọi ô. Kiểm bằng số rằng phương trình đúng ở ô giữa (hàng 3, cột 3), có giá trị $+0{,}7$, với bốn ô kề có giá trị $+2{,}3$, $+0{,}4$, $-0{,}4$ và $+0{,}7$.
- (b) Kiểm tương tự ở ô góc dưới bên trái (hàng 5, cột 1).
- (c) Giả sử mỗi số trong bảng lệch giá trị đúng không quá $0{,}05$. Tìm một cận cho hiệu giữa vế trái và vế phải của (2.3) khi thế các số trong bảng vào, rồi kết luận về sai lệch tìm được ở câu (a) và câu (b).
:::

::: hint Gợi ý Bài tập 03.11
Mỗi hành động có xác suất $\tfrac14$ và phản hồi tất định, nên vế phải của (2.3) là trung bình của bốn số $r+0{,}9\,v_\pi(s')$. Hành động đi ra ngoài lưới có $s'$ là chính ô đang xét.
:::

::: solution Lời giải Bài tập 03.11
**Câu (a).** Từ ô giữa, bốn hành động đưa tới bốn ô kề với phần thưởng $0$. Vế phải của (2.3) là
$$
\tfrac14\cdot0{,}9\cdot(2{,}3+0{,}4-0{,}4+0{,}7)=0{,}225\cdot3{,}0=0{,}675,
$$
và $0{,}675$ làm tròn tới một chữ số thập phân là $0{,}7$, bằng giá trị trong bảng. Giá trị đúng của ô giữa là $\approx0{,}673$, và vế phải tính từ bốn giá trị kề đúng cũng là $\approx0{,}673$. Phần chênh $0{,}025$ gồm $\approx0{,}027$ do bảng làm tròn chính ô giữa từ $0{,}673$ lên $0{,}7$, trừ đi $\approx0{,}002$ do bốn giá trị kề đã làm tròn.

**Câu (b).** Từ ô hàng 5, cột 1, hành động nam và tây đi ra ngoài lưới: mỗi hành động cho phần thưởng $-1$ và giữ nguyên ô, có giá trị $-1{,}9$. Hành động bắc tới ô hàng 4, cột 1, giá trị $-1{,}0$; hành động đông tới ô hàng 5, cột 2, giá trị $-1{,}3$; cả hai cho phần thưởng $0$. Vế phải của (2.3) là
$$
\begin{aligned}
&\tfrac14\bigl[2\,\bigl(-1+0{,}9\cdot(-1{,}9)\bigr)+0{,}9\cdot(-1{,}0)+0{,}9\cdot(-1{,}3)\bigr]\\
&\quad=\tfrac14\bigl[-5{,}42-0{,}9-1{,}17\bigr]=-1{,}8725,
\end{aligned}
$$
làm tròn là $-1{,}9$, bằng giá trị trong bảng.

**Câu (c).** Gọi $\tilde v=v_\pi+e$ là bảng làm tròn, với $\lvert e(s)\rvert\le0{,}05$ ở mọi ô. Giá trị đúng thỏa (2.3), nên hiệu giữa vế trái và vế phải khi thế $\tilde v$ ở ô $s$ là
$$
e(s)-0{,}9\sum_a\tfrac14\,e(s'_a),
$$
với $s'_a$ là ô tới khi chọn $a$. Bốn trọng số $\tfrac14$ có tổng $1$, nên trị tuyệt đối của hiệu không quá
$$
0{,}05+0{,}9\cdot0{,}05=0{,}095.
$$
Sai lệch ở câu (a) là $\lvert0{,}7-0{,}675\rvert=0{,}025$ và ở câu (b) là $\lvert-1{,}9-(-1{,}8725)\rvert=0{,}0275$, đều nhỏ hơn $0{,}095$. Vậy bảng làm tròn thỏa (2.3) trong phạm vi sai số làm tròn. Hiệu ở ô $s$ là thành phần thứ $s$ của vector $\tilde v-r_\pi-0{,}9P_\pi\tilde v$, mà `KIỂM-PHẦN-DƯ` của Thuật toán 03.11 (ĐÁNH-GIÁ-GIẢI-HỆ) lấy chuẩn cực đại.

**Kiểm tra lại.** Giải hệ $25$ ẩn $(I-0{,}9P_\pi)v=r_\pi$ bằng máy cho giá trị đúng $v_\pi\approx0{,}673$ ở ô giữa và $v_\pi\approx-1{,}858$ ở ô góc dưới bên trái; thế giá trị đúng vào (2.3), phần dư bằng $0$ tới sai số làm tròn của máy. Thế cả bảng làm tròn vào hệ, phần dư lớn nhất trên $25$ ô là $0{,}065$, dưới cận $0{,}095$. Ba lỗi thường gặp:

- quên hệ số $0{,}9$ ở câu (a): được $\tfrac14\cdot3{,}0=0{,}75$, làm tròn $0{,}8$, khác $0{,}7$;
- bỏ phần $0{,}9\,v_\pi(s)$ của chính ô đó khi đi ra ngoài lưới ở câu (b): được $\tfrac14[-2-0{,}9-1{,}17]=-1{,}0175$, làm tròn $-1{,}0$;
- nhân $0{,}9$ cả vào phần thưởng ở câu (b): được $\tfrac14[-5{,}22-2{,}07]=-1{,}8225$, làm tròn $-1{,}8$, khác $-1{,}9$.
:::

### Bài tập 03.12. Bốn phương trình Bellman theo xác suất chuyển và phần thưởng kỳ vọng

**Mức độ:** chứng minh; mục tiêu học tập 1, 3 và 6; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.29, §3.6, trang 67; câu (b), (c) do học phần thêm.

::: exercise Bài tập 03.12 (Bốn phương trình Bellman theo xác suất chuyển và phần thưởng kỳ vọng)
Cho MDP hữu hạn với hàm động lực bốn biến $p(s',r\mid s,a)$, chính sách $\pi$ trên trạng thái và $0\le\gamma<1$. Bốn hàm giá trị $v_\pi$, $v_*$, $q_\pi$, $q_*$ thỏa bốn phương trình Bellman: với $s\in\mathcal S$, $a\in\mathcal A(s)$,
$$
\begin{aligned}
v_\pi(s)&=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr],\\
v_*(s)&=\max_a\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_*(s')\bigr],\\
q_\pi(s,a)&=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\sum_{a'}\pi(a'\mid s')\,q_\pi(s',a')\Bigr],\\
q_*(s,a)&=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\max_{a'}q_*(s',a')\Bigr],
\end{aligned}
$$
với mọi giá trị và mọi tổng, cực đại theo $a'$ bằng $0$ khi $s'$ kết thúc.

- (a) Viết lại bốn phương trình theo xác suất chuyển $p(s'\mid s,a)$ và phần thưởng kỳ vọng $r(s,a)$, không còn $p(s',r\mid s,a)$.
- (b) Với $\mathcal S=\{s_1,\dots,s_n\}$, chứng minh phương trình thứ nhất của câu (a) là hàng $i$ của $v_\pi=r_\pi+\gamma P_\pi v_\pi$.
- (c) Gọi $\pi_*$ là một chính sách tất định tham lam theo $v_*$. Chứng minh $v_*=r_{\pi_*}+\gamma P_{\pi_*}v_*$, rồi giải thích vì sao đẳng thức này chưa cho cách tính $v_*$ bằng một lần giải hệ tuyến tính.
:::

::: hint Gợi ý Bài tập 03.12
Trong cả bốn phương trình, biểu thức trong ngoặc có dạng $r+\gamma\,u(s')$, với $u$ là một hàm chỉ của $s'$. Tách tổng theo $(s',r)$ thành phần chứa $r$ và phần chứa $u(s')$.
:::

::: solution Lời giải Bài tập 03.12
**Câu (a).** Với một hàm $u$ trên $\mathcal S^+$, $u=0$ ở trạng thái kết thúc,
$$
\begin{aligned}
\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,u(s')\bigr]
&=\sum_{s',r}r\,p(s',r\mid s,a)+\gamma\sum_{s'}u(s')\sum_rp(s',r\mid s,a)\\
&=r(s,a)+\gamma\sum_{s'\in\mathcal S}p(s'\mid s,a)\,u(s').
\end{aligned}
$$
Dòng đầu tách tổng hữu hạn và gom theo $s'$, vì $u(s')$ không phụ thuộc $r$. Dòng cuối dùng định nghĩa của $r(s,a)$ và $p(s'\mid s,a)$, rồi bỏ các trạng thái kết thúc, nơi $u=0$. Áp dụng với $u=v_\pi$, $u=v_*$, $u(s')=\sum_{a'}\pi(a'\mid s')q_\pi(s',a')$ và $u(s')=\max_{a'}q_*(s',a')$:
$$
\begin{aligned}
v_\pi(s)&=\sum_a\pi(a\mid s)\Bigl[r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\,v_\pi(s')\Bigr],\\
v_*(s)&=\max_a\Bigl[r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\,v_*(s')\Bigr],\\
q_\pi(s,a)&=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\sum_{a'}\pi(a'\mid s')\,q_\pi(s',a'),\\
q_*(s,a)&=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\max_{a'}q_*(s',a'),
\end{aligned}
$$
mọi tổng theo $s'$ lấy trên $\mathcal S$.

**Câu (b).** Tại $s_i$, đổi thứ tự hai tổng hữu hạn:
$$
\begin{aligned}
v_\pi(s_i)&=\sum_a\pi(a\mid s_i)\,r(s_i,a)+\gamma\sum_{j=1}^n\Bigl[\sum_a\pi(a\mid s_i)\,p(s_j\mid s_i,a)\Bigr]v_\pi(s_j)\\
&=(r_\pi)_i+\gamma\sum_{j=1}^n(P_\pi)_{ij}\,v_\pi(s_j),
\end{aligned}
$$
theo Định nghĩa 03.8. Đó là hàng $i$ của $v_\pi=r_\pi+\gamma P_\pi v_\pi$.

**Câu (c).** Đặt $g(s,a)=r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)\,v_*(s')$. Phương trình thứ hai của câu (a) là $v_*(s)=\max_ag(s,a)$, và $\pi_*(s)$ là một hành động đạt cực đại đó, nên $v_*(s)=g(s,\pi_*(s))$. Với chính sách tất định, Định nghĩa 03.8 cho $(r_{\pi_*})_i=r(s_i,\pi_*(s_i))$ và $(P_{\pi_*})_{ij}=p(s_j\mid s_i,\pi_*(s_i))$, nên $g(s_i,\pi_*(s_i))$ là hàng $i$ của $r_{\pi_*}+\gamma P_{\pi_*}v_*$. Vậy $v_*=r_{\pi_*}+\gamma P_{\pi_*}v_*$.

Hệ này tuyến tính khi đã biết $\pi_*$, nhưng $\pi_*$ được chọn từ cực đại của $g$, mà $g$ chứa $v_*$ chưa biết. Muốn dùng hệ tuyến tính mà không biết $\pi_*$, phải giải một hệ cho mỗi chính sách tất định, tức $\prod_s\lvert\mathcal A(s)\rvert$ hệ, rồi kiểm nghiệm nào thỏa phương trình thứ hai bằng Định lý 03.17.

**Kiểm tra lại.** Trên xe đua với $\gamma=\tfrac12$ và $v_*=(3{,}5;2{,}5)$, tại $(\mathrm N,\mathrm{ch})$: dạng bốn biến cho $\tfrac12\bigl[1+\tfrac12\cdot3{,}5\bigr]+\tfrac12\bigl[1+\tfrac12\cdot2{,}5\bigr]=\tfrac12\cdot2{,}75+\tfrac12\cdot2{,}25=2{,}5$; dạng của câu (a) cho $1+\tfrac12\bigl(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5\bigr)=2{,}5$. Tại $(\mathrm N,\mathrm{nh})$, $r(\mathrm N,\mathrm{nh})=-10$ vẫn tính phần thưởng của chuyển vào $\mathrm Q$, dù $\mathrm Q$ không có mặt trong tổng theo $s'\in\mathcal S$. Hai lỗi thường gặp:

- bỏ luôn phần thưởng của các chuyển vào trạng thái kết thúc khi bỏ các trạng thái đó khỏi tổng: được $q_*(\mathrm N,\mathrm{nh})=0$ thay cho $-10$;
- đưa $\max_{a'}$ ra ngoài tổng theo $s'$ trong phương trình của $q_*$: tại $(\mathrm N,\mathrm{ch})$ được $1+\tfrac12\max\{2{,}625;\,-3{,}25\}=2{,}3125$, khác $2{,}5$.
:::

### Bài tập 03.13. Phương trình Bellman tối ưu cho giá trị hành động của robot thu gom lon

**Mức độ:** tính toán; mục tiêu học tập 6; mạch 6.

**Nguồn:** Sutton và Barto (2018), Bài tập 3.23, §3.6, trang 67; dữ kiện của Ví dụ 3.3, trang 52–53, và Ví dụ 3.9, trang 65–66; câu (b), (c) do học phần thêm.

::: exercise Bài tập 03.13 (Phương trình Bellman tối ưu cho giá trị hành động của robot thu gom lon)
Một robot thu gom lon rỗng trong văn phòng. Trạng thái là mức pin, cao ($\mathrm H$) hoặc thấp ($\mathrm L$), nên $\mathcal S=\{\mathrm H,\mathrm L\}$; không có trạng thái kết thúc. Tập hành động là $\mathcal A(\mathrm H)=\{\mathrm{tim},\mathrm{cho}\}$ và $\mathcal A(\mathrm L)=\{\mathrm{tim},\mathrm{cho},\mathrm{sac}\}$: tìm lon ($\mathrm{tim}$), đứng yên chờ người mang lon tới ($\mathrm{cho}$), về trạm sạc pin ($\mathrm{sac}$). Mỗi dòng của bảng là một phản hồi có xác suất dương; $r_{\mathrm{tim}}>r_{\mathrm{cho}}$ là số lon kỳ vọng thu được khi tìm và khi chờ, và $0\le\alpha\le1$, $0\le\beta\le1$.

| $s$ | $a$ | $s'$ | $r$ | $p(s',r\mid s,a)$ |
| --- | --- | --- | --- | --- |
| $\mathrm H$ | $\mathrm{tim}$ | $\mathrm H$ | $r_{\mathrm{tim}}$ | $\alpha$ |
| $\mathrm H$ | $\mathrm{tim}$ | $\mathrm L$ | $r_{\mathrm{tim}}$ | $1-\alpha$ |
| $\mathrm L$ | $\mathrm{tim}$ | $\mathrm H$ | $-3$ | $1-\beta$ |
| $\mathrm L$ | $\mathrm{tim}$ | $\mathrm L$ | $r_{\mathrm{tim}}$ | $\beta$ |
| $\mathrm H$ | $\mathrm{cho}$ | $\mathrm H$ | $r_{\mathrm{cho}}$ | $1$ |
| $\mathrm L$ | $\mathrm{cho}$ | $\mathrm L$ | $r_{\mathrm{cho}}$ | $1$ |
| $\mathrm L$ | $\mathrm{sac}$ | $\mathrm H$ | $0$ | $1$ |

Dòng $(\mathrm L,\mathrm{tim},\mathrm H)$ là trường hợp pin cạn: robot phải được cứu, pin được sạc lại lên mức cao, và phần thưởng là $-3$. Hệ số chiết khấu $0\le\gamma<1$.

- (a) Viết phương trình Bellman tối ưu cho $q_*$ của robot: năm phương trình, một cho mỗi cặp $(s,a)$, theo $r_{\mathrm{tim}}$, $r_{\mathrm{cho}}$, $\alpha$, $\beta$, $\gamma$.
- (b) Dùng $v_*(s)=\max_aq_*(s,a)$ để suy ra từ năm phương trình của câu (a) hệ hai phương trình cho $v_*(\mathrm H)$, $v_*(\mathrm L)$. Đối chiếu với hệ ở mục Đọc thêm "Phương trình tối ưu cho robot thu gom lon" của ghi chú, và chỉ ra nhánh nào của mỗi cực đại ứng với phương trình nào của câu (a).
- (c) Với $\gamma=0$, tính $q_*$ ở năm cặp, xác định hành động tối ưu ở mức pin cao, và nêu điều kiện trên $\beta$, $r_{\mathrm{tim}}$, $r_{\mathrm{cho}}$ để tìm lon là tối ưu ở mức pin thấp.
:::

::: hint Gợi ý Bài tập 03.13
Dùng phương trình thứ tư của Bài tập 03.12 ở dạng bốn biến, $q_*(s,a)=\sum_{s',r}p(s',r\mid s,a)[r+\gamma\max_{a'}q_*(s',a')]$. Đặt $m_{\mathrm H}=\max_{a'}q_*(\mathrm H,a')$ và $m_{\mathrm L}=\max_{a'}q_*(\mathrm L,a')$ để viết gọn. Đẳng thức $v_*(s)=\max_aq_*(s,a)$ là Bài tập 03.8(a).
:::

::: solution Lời giải Bài tập 03.13
**Câu (a).** Với
$$
m_{\mathrm H}=\max\{q_*(\mathrm H,\mathrm{tim}),\,q_*(\mathrm H,\mathrm{cho})\},\qquad m_{\mathrm L}=\max\{q_*(\mathrm L,\mathrm{tim}),\,q_*(\mathrm L,\mathrm{cho}),\,q_*(\mathrm L,\mathrm{sac})\},
$$
mỗi dòng của bảng góp $p(s',r\mid s,a)\,[r+\gamma m_{s'}]$ vào phương trình của cặp $(s,a)$:
$$
\begin{aligned}
q_*(\mathrm H,\mathrm{tim})&=\alpha\bigl[r_{\mathrm{tim}}+\gamma m_{\mathrm H}\bigr]+(1-\alpha)\bigl[r_{\mathrm{tim}}+\gamma m_{\mathrm L}\bigr]\\
&=r_{\mathrm{tim}}+\gamma\bigl[\alpha m_{\mathrm H}+(1-\alpha)m_{\mathrm L}\bigr],\\
q_*(\mathrm H,\mathrm{cho})&=r_{\mathrm{cho}}+\gamma m_{\mathrm H},\\
q_*(\mathrm L,\mathrm{tim})&=(1-\beta)\bigl[-3+\gamma m_{\mathrm H}\bigr]+\beta\bigl[r_{\mathrm{tim}}+\gamma m_{\mathrm L}\bigr]\\
&=\beta r_{\mathrm{tim}}-3(1-\beta)+\gamma\bigl[(1-\beta)m_{\mathrm H}+\beta m_{\mathrm L}\bigr],\\
q_*(\mathrm L,\mathrm{cho})&=r_{\mathrm{cho}}+\gamma m_{\mathrm L},\\
q_*(\mathrm L,\mathrm{sac})&=0+\gamma m_{\mathrm H}.
\end{aligned}
$$
Đây là năm phương trình cho năm ẩn; vì $m_{\mathrm H}$, $m_{\mathrm L}$ là cực đại, hệ không tuyến tính.

**Câu (b).** Theo Bài tập 03.8(a), $v_*(\mathrm H)=m_{\mathrm H}$ và $v_*(\mathrm L)=m_{\mathrm L}$. Lấy cực đại hai vế của câu (a) theo hành động ở mỗi mức pin, rồi thay $m_{\mathrm H}$, $m_{\mathrm L}$ bằng $v_*(\mathrm H)$, $v_*(\mathrm L)$:
$$
\begin{aligned}
v_*(\mathrm H)&=\max\bigl\{r_{\mathrm{tim}}+\gamma[\alpha v_*(\mathrm H)+(1-\alpha)v_*(\mathrm L)],\ r_{\mathrm{cho}}+\gamma v_*(\mathrm H)\bigr\},\\
v_*(\mathrm L)&=\max\bigl\{\beta r_{\mathrm{tim}}-3(1-\beta)+\gamma[(1-\beta)v_*(\mathrm H)+\beta v_*(\mathrm L)],\ r_{\mathrm{cho}}+\gamma v_*(\mathrm L),\ \gamma v_*(\mathrm H)\bigr\}.
\end{aligned}
$$
Hệ này trùng hệ ở mục Đọc thêm của ghi chú, tức (6.1) của robot. Ở $v_*(\mathrm H)$, hai nhánh theo thứ tự là vế phải của $q_*(\mathrm H,\mathrm{tim})$, $q_*(\mathrm H,\mathrm{cho})$; ở $v_*(\mathrm L)$, ba nhánh là vế phải của $q_*(\mathrm L,\mathrm{tim})$, $q_*(\mathrm L,\mathrm{cho})$, $q_*(\mathrm L,\mathrm{sac})$.

**Câu (c).** Với $\gamma=0$, mọi số hạng chứa $m_{\mathrm H}$, $m_{\mathrm L}$ biến mất và $q_*(s,a)=r(s,a)$:
$$
\begin{aligned}
q_*(\mathrm H,\mathrm{tim})&=r_{\mathrm{tim}},\qquad q_*(\mathrm H,\mathrm{cho})=r_{\mathrm{cho}},\\
q_*(\mathrm L,\mathrm{tim})&=\beta r_{\mathrm{tim}}-3(1-\beta),\qquad q_*(\mathrm L,\mathrm{cho})=r_{\mathrm{cho}},\qquad q_*(\mathrm L,\mathrm{sac})=0.
\end{aligned}
$$
Ở mức pin cao, $r_{\mathrm{tim}}>r_{\mathrm{cho}}$, nên tìm lon là hành động tối ưu duy nhất. Ở mức pin thấp, theo Bài tập 03.8(c), tìm lon là tối ưu khi và chỉ khi nó đạt cực đại của $q_*(\mathrm L,\cdot)$:
$$
\beta r_{\mathrm{tim}}-3(1-\beta)\ge\max\{r_{\mathrm{cho}},\,0\}.
$$
Vế trái là phần thưởng kỳ vọng của một lần tìm khi pin thấp: được $r_{\mathrm{tim}}$ với xác suất $\beta$, bị phạt $3$ với xác suất $1-\beta$. Với $\gamma=0$, lợi ích của việc sạc để về mức pin cao không được tính, nên sạc chỉ đạt cực đại khi hai số kia không vượt $0$.

**Kiểm tra lại.** Với $\gamma=0$, hệ của câu (b) cho $v_*(\mathrm H)=\max\{r_{\mathrm{tim}},r_{\mathrm{cho}}\}=r_{\mathrm{tim}}$ và $v_*(\mathrm L)=\max\{\beta r_{\mathrm{tim}}-3(1-\beta),r_{\mathrm{cho}},0\}$, đúng cực đại của các $q_*$ ở câu (c). Hai lỗi thường gặp:

- ghi phần thưởng $r_{\mathrm{tim}}$ cho dòng pin cạn thay cho $-3$: với $\gamma=0$ được $q_*(\mathrm L,\mathrm{tim})=r_{\mathrm{tim}}$, nên tìm lon luôn tối ưu ở mức pin thấp khi $r_{\mathrm{tim}}\ge0$, bất kể $\beta$;
- dùng $m_{\mathrm L}$ cho trạng thái kế của dòng pin cạn, quên rằng pin được sạc lại lên mức cao: số hạng cuối của $q_*(\mathrm L,\mathrm{tim})$ thành $\gamma m_{\mathrm L}$ thay cho $\gamma[(1-\beta)m_{\mathrm H}+\beta m_{\mathrm L}]$.
:::

## Mức vận dụng vào bài toán Học tăng cường

### Bài tập 03.14. Chính sách tối ưu đổi theo hệ số chiết khấu

**Mức độ:** vận dụng; mục tiêu học tập 3, 5 và 6; mạch 6. Trùng trang chiếu [Bài tập 03.14: chính sách tối ưu đổi theo hệ số chiết khấu](lecture-03-qua-trinh-quyet-dinh-markov.html#/6/13), [lời giải](lecture-03-qua-trinh-quyet-dinh-markov.html#/6/14).

**Nguồn:** Sutton và Barto (2018), Bài tập 3.22, §3.6, trang 66.

::: exercise Bài tập 03.14 (Chính sách tối ưu đổi theo hệ số chiết khấu)
Một MDP tiếp diễn có ba trạng thái: trạng thái gốc $\mathrm G$ và hai trạng thái $\mathrm{Tr}$, $\mathrm{Ph}$; không có trạng thái kết thúc. Chỉ ở $\mathrm G$ mới có lựa chọn: $\mathcal A(\mathrm G)=\{\mathrm{trai},\mathrm{phai}\}$; ở $\mathrm{Tr}$ và $\mathrm{Ph}$ có một hành động duy nhất $\mathrm{ve}$. Mọi chuyển và phần thưởng là tất định:

| $s$ | $a$ | $s'$ | $r$ |
|---|---|---|---:|
| $\mathrm G$ | $\mathrm{trai}$ | $\mathrm{Tr}$ | $1$ |
| $\mathrm G$ | $\mathrm{phai}$ | $\mathrm{Ph}$ | $0$ |
| $\mathrm{Tr}$ | $\mathrm{ve}$ | $\mathrm G$ | $0$ |
| $\mathrm{Ph}$ | $\mathrm{ve}$ | $\mathrm G$ | $2$ |

Có đúng hai chính sách tất định: $\pi_{\mathrm{trai}}$ chọn trái ở $\mathrm G$, $\pi_{\mathrm{phai}}$ chọn phải ở $\mathrm G$. Vector viết theo thứ tự $(\mathrm G;\mathrm{Tr};\mathrm{Ph})$; $0\le\gamma<1$.

- (a) Tính giá trị của $\pi_{\mathrm{trai}}$ và của $\pi_{\mathrm{phai}}$ ở cả ba trạng thái, theo $\gamma$.
- (b) Với $\gamma=0$, $\gamma=0{,}9$ và $\gamma=0{,}5$, ghi hai vector giá trị và so sánh hai chính sách.
- (c) Với mỗi giá trị của $\gamma$ ở câu (b), xác định chính sách tối ưu trong mọi chính sách trên trạng thái, kể cả chính sách ngẫu nhiên, và nêu căn cứ.
- (d) Tìm mọi $\gamma\in[0,1)$ mà $\pi_{\mathrm{trai}}$ tối ưu, mọi $\gamma$ mà $\pi_{\mathrm{phai}}$ tối ưu, và giải thích ngưỡng bằng hai phần thưởng $1$, $2$.
:::

::: hint Gợi ý Bài tập 03.14
Ở câu (a), viết phương trình Bellman tại ba trạng thái cho mỗi chính sách; thế phương trình tại $\mathrm{Tr}$ hoặc $\mathrm{Ph}$ vào phương trình tại $\mathrm G$. Ở câu (c), chỉ cần kiểm phương trình Bellman tối ưu tại $\mathrm G$, vì $\mathrm{Tr}$ và $\mathrm{Ph}$ chỉ có một hành động.
:::

::: solution Lời giải Bài tập 03.14
**Câu (a).** Với $\pi_{\mathrm{trai}}$, ma trận chuyển và vector phần thưởng là
$$
P_{\pi_{\mathrm{trai}}}=\begin{pmatrix}0&1&0\\1&0&0\\1&0&0\end{pmatrix},\qquad r_{\pi_{\mathrm{trai}}}=\begin{pmatrix}1\\0\\2\end{pmatrix},
$$
nên hệ $v=r_{\pi_{\mathrm{trai}}}+\gamma P_{\pi_{\mathrm{trai}}}v$ là
$$
v(\mathrm G)=1+\gamma v(\mathrm{Tr}),\qquad v(\mathrm{Tr})=\gamma v(\mathrm G),\qquad v(\mathrm{Ph})=2+\gamma v(\mathrm G).
$$
Thế phương trình thứ hai vào phương trình thứ nhất: $v(\mathrm G)=1+\gamma^2v(\mathrm G)$. Do đó
$$
v_{\pi_{\mathrm{trai}}}(\mathrm G)=\frac1{1-\gamma^2},\qquad v_{\pi_{\mathrm{trai}}}(\mathrm{Tr})=\frac{\gamma}{1-\gamma^2},\qquad v_{\pi_{\mathrm{trai}}}(\mathrm{Ph})=2+\frac{\gamma}{1-\gamma^2}.
$$
Với $\pi_{\mathrm{phai}}$, hàng $\mathrm G$ của $P_{\pi_{\mathrm{phai}}}$ là $(0,0,1)$ và $r_{\pi_{\mathrm{phai}}}=(0;0;2)$:
$$
v(\mathrm G)=\gamma v(\mathrm{Ph}),\qquad v(\mathrm{Tr})=\gamma v(\mathrm G),\qquad v(\mathrm{Ph})=2+\gamma v(\mathrm G).
$$
Thế phương trình thứ ba vào phương trình thứ nhất: $v(\mathrm G)=2\gamma+\gamma^2v(\mathrm G)$. Do đó
$$
v_{\pi_{\mathrm{phai}}}(\mathrm G)=\frac{2\gamma}{1-\gamma^2},\qquad v_{\pi_{\mathrm{phai}}}(\mathrm{Tr})=\frac{2\gamma^2}{1-\gamma^2},\qquad v_{\pi_{\mathrm{phai}}}(\mathrm{Ph})=\frac2{1-\gamma^2}.
$$
Với $\gamma<1$, $1-\gamma^2>0$, và theo Định lý 03.10 mỗi hệ có nghiệm duy nhất. Trừ hai nghiệm theo từng thành phần:
$$
v_{\pi_{\mathrm{trai}}}-v_{\pi_{\mathrm{phai}}}=\frac{1-2\gamma}{1-\gamma^2}\begin{pmatrix}1\\\gamma\\\gamma\end{pmatrix}.
$$

**Câu (b).** Thế ba giá trị của $\gamma$ vào câu (a):

| $\gamma$ | $v_{\pi_{\mathrm{trai}}}$ | $v_{\pi_{\mathrm{phai}}}$ | So sánh |
|---|---|---|---|
| $0$ | $(1;\,0;\,2)$ | $(0;\,0;\,2)$ | $\pi_{\mathrm{trai}}\ge\pi_{\mathrm{phai}}$, hơn hẳn ở $\mathrm G$ |
| $0{,}9$ | $(\tfrac{100}{19};\,\tfrac{90}{19};\,\tfrac{128}{19})\approx(5{,}263;\,4{,}737;\,6{,}737)$ | $(\tfrac{180}{19};\,\tfrac{162}{19};\,\tfrac{200}{19})\approx(9{,}474;\,8{,}526;\,10{,}526)$ | $\pi_{\mathrm{phai}}\ge\pi_{\mathrm{trai}}$, hơn hẳn ở cả ba trạng thái |
| $0{,}5$ | $(\tfrac43;\,\tfrac23;\,\tfrac83)$ | $(\tfrac43;\,\tfrac23;\,\tfrac83)$ | bằng nhau |

Với $\gamma=0{,}9$, $1-\gamma^2=0{,}19$; với $\gamma=0{,}5$, $1-\gamma^2=0{,}75$. Theo Định nghĩa 03.13, hai chính sách so sánh được ở cả ba giá trị của $\gamma$, vì hiệu ở câu (a) bằng $\tfrac{1-2\gamma}{1-\gamma^2}$ nhân một vector có mọi thành phần không âm, nên không thành phần nào trái dấu với $1-2\gamma$.

**Câu (c).** Tại $\mathrm{Tr}$ và $\mathrm{Ph}$ chỉ có một hành động, nên phương trình Bellman tối ưu (6.1) ở đó trùng phương trình của chính sách. Tại $\mathrm G$, với một vector $v$, hai hành động cho
$$
q(\mathrm G,\mathrm{trai})=1+\gamma v(\mathrm{Tr}),\qquad q(\mathrm G,\mathrm{phai})=0+\gamma v(\mathrm{Ph}).
$$

- $\gamma=0$, $v=v_{\pi_{\mathrm{trai}}}=(1;0;2)$: $q(\mathrm G,\mathrm{trai})=1$, $q(\mathrm G,\mathrm{phai})=0$; cực đại $1=v(\mathrm G)$ đạt tại trái.
- $\gamma=0{,}9$, $v=v_{\pi_{\mathrm{phai}}}$: $q(\mathrm G,\mathrm{trai})=1+0{,}9\cdot\tfrac{162}{19}=\tfrac{824}{95}\approx8{,}674$, $q(\mathrm G,\mathrm{phai})=0{,}9\cdot\tfrac{200}{19}=\tfrac{180}{19}\approx9{,}474$; cực đại bằng $v(\mathrm G)$, đạt tại phải.
- $\gamma=0{,}5$, $v=(\tfrac43;\tfrac23;\tfrac83)$: $q(\mathrm G,\mathrm{trai})=1+\tfrac12\cdot\tfrac23=\tfrac43$, $q(\mathrm G,\mathrm{phai})=\tfrac12\cdot\tfrac83=\tfrac43$; cả hai hành động đạt cực đại $\tfrac43=v(\mathrm G)$.

Trong mỗi trường hợp, $v$ thỏa (6.1). Theo Định lý 03.17, $v=v_*$ và mọi chính sách tham lam theo $v$ là tối ưu trên mọi chính sách trên trạng thái. Vậy với $\gamma=0$, $\pi_{\mathrm{trai}}$ tối ưu; với $\gamma=0{,}9$, $\pi_{\mathrm{phai}}$ tối ưu; với $\gamma=0{,}5$, mọi chính sách chọn trái với một xác suất bất kỳ ở $\mathrm G$ đều tham lam theo $v$, nên đều tối ưu, kể cả $\pi_{\mathrm{trai}}$ và $\pi_{\mathrm{phai}}$.

**Câu (d).** Thế nghiệm của câu (a) vào hai giá trị hành động tại $\mathrm G$. Với $v=v_{\pi_{\mathrm{trai}}}$, $v(\mathrm{Tr})=\gamma v(\mathrm G)$ và $v(\mathrm{Ph})=2+\gamma v(\mathrm G)$, nên
$$
q(\mathrm G,\mathrm{trai})-q(\mathrm G,\mathrm{phai})=\bigl(1+\gamma^2v(\mathrm G)\bigr)-\bigl(2\gamma+\gamma^2v(\mathrm G)\bigr)=1-2\gamma .
$$
Với $v=v_{\pi_{\mathrm{phai}}}$, hai giá trị $v(\mathrm{Tr})$, $v(\mathrm{Ph})$ có cùng dạng theo $v(\mathrm G)$, nên hiệu cũng bằng $1-2\gamma$. Do đó $v_{\pi_{\mathrm{trai}}}$ thỏa (6.1) khi và chỉ khi $\gamma\le\tfrac12$, và $v_{\pi_{\mathrm{phai}}}$ thỏa (6.1) khi và chỉ khi $\gamma\ge\tfrac12$. Theo Định lý 03.17, $\pi_{\mathrm{trai}}$ tối ưu khi $0\le\gamma\le\tfrac12$ và $\pi_{\mathrm{phai}}$ tối ưu khi $\tfrac12\le\gamma<1$. Ngược lại, với $\gamma>\tfrac12$, câu (a) cho $v_{\pi_{\mathrm{trai}}}(\mathrm G)<v_{\pi_{\mathrm{phai}}}(\mathrm G)\le v_*(\mathrm G)$, nên $\pi_{\mathrm{trai}}$ không tối ưu; tương tự $\pi_{\mathrm{phai}}$ không tối ưu khi $\gamma<\tfrac12$.

Rẽ trái nhận $1$ ngay; rẽ phải nhận $2$ sau một bước, có giá trị chiết khấu $2\gamma$ tính từ $\mathrm G$. Sau hai bước tác tử quay về $\mathrm G$ và cùng phép so sánh lặp lại, nên chính sách tối ưu đổi đúng tại $2\gamma=1$.

**Kiểm tra lại.** Với $\gamma=0{,}9$, thế $v_{\pi_{\mathrm{trai}}}(\mathrm G)=\tfrac{100}{19}$ vào $v(\mathrm G)=1+\gamma^2v(\mathrm G)$: $1+0{,}81\cdot\tfrac{100}{19}=\tfrac{19+81}{19}=\tfrac{100}{19}$. Hiệu ở $\mathrm G$ của câu (b) là $\tfrac{100-180}{19}=-\tfrac{80}{19}$, đúng $\tfrac{1-1{,}8}{0{,}19}$ theo công thức của câu (a). Hai lỗi thường gặp: chỉ so phần thưởng một bước, $1>0$, rồi chọn trái với mọi $\gamma$; quên rằng tác tử về $\mathrm G$ sau $\mathrm{Ph}$, viết $v_{\pi_{\mathrm{phai}}}(\mathrm G)=2\gamma$ thay cho $\tfrac{2\gamma}{1-\gamma^2}$: với $\gamma=0{,}9$ được $1{,}8<\tfrac{100}{19}$, và kết luận sai rằng rẽ trái tốt hơn.
:::

## Tài liệu tham khảo

- Sutton, R. S. và Barto, A. G. (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, MIT Press:
  - Bài tập 3.13, §3.5, trang 58 (Bài tập 03.7 và 03.9);
  - Bài tập 3.14, Ví dụ 3.5 và Hình 3.2, §3.5, trang 60 (Bài tập 03.11);
  - Bài tập 3.17, §3.5, trang 61, cùng đẳng thức (3.14), trang 59 (Bài tập 03.10);
  - Bài tập 3.18 và 3.19, §3.5, trang 62 (Bài tập 03.7);
  - Bài tập 3.22, §3.6, trang 66 (Bài tập 03.14);
  - Bài tập 3.23, §3.6, trang 67, với dữ kiện của Ví dụ 3.3, trang 52–53, và Ví dụ 3.9, trang 65–66 (Bài tập 03.13);
  - Bài tập 3.25–3.28, §3.6, trang 67 (Bài tập 03.8);
  - Bài tập 3.29, §3.6, trang 67 (Bài tập 03.12).
- Szepesvári, C. (2010), *Algorithms for Reinforcement Learning*, Morgan & Claypool, §2.3: sự tồn tại và tính duy nhất của nghiệm (6.1) ở mục "Hướng dẫn và ký hiệu".
- Klein, D. và Abbeel, P. (bài giảng trực tuyến), *CS188: Introduction to Artificial Intelligence*, University of California, Berkeley, bài giảng về quá trình quyết định Markov: xe đua của Ví dụ 03.1 trong ghi chú.
