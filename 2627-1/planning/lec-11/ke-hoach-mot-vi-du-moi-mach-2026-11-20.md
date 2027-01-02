# Kế hoạch rút gọn ví dụ của deck Bài 11: mỗi mạch một ví dụ (2026-11-20)

Căn cứ: người dùng 2026-11-20, NT23 sửa cùng ngày ((a) mỗi mạch đúng một ví dụ tính tay; (b) ví dụ tự tính lại được theo từng bước), NT11, NT24, NT29, VP25; `NGUYEN-TAC-HOC-PHAN.md` mục 6 (NT-RL-2 bị NT23 thay ở phần deck); trần P6: 60 trang. Mẫu: `planning/lec-10/ke-hoach-mot-vi-du-moi-mach-2026-11-20.md` và quyết định của tác giả ở đó (ngoại lệ NT-RL-2 cho mọi môn; "bổ sung nội dung vào ví dụ được chọn" trước khi rút thành một dòng). Đầu vào: deck 60 trang dựng theo storyboard thiết kế lại, `storyboard.md` (mục 3, 4), `materials/lec-11/lecture-note.md`, `exercises.md`. Tác tử lập kế hoạch chỉ đọc (`general-purpose`, `opus`, `high`). Mọi số dưới đây tính lại bằng `scratchpad/lec11/nt23/tinh_lai.py` (kết quả ở `ket-qua-tinh-lai.txt`); âm tiết ước lượng bằng `dem_am_tiet.py` (token có chữ, bỏ KaTeX).

## 1. Kiểm kê trang có phép tính hay ví dụ

Cột "(b)": đạt hay chưa đạt yêu cầu tự tính lại từng bước (công thức rồi thay số, mọi đại lượng trung gian, mỗi dòng một phép tính). "Dòng kết quả": một câu nêu kết quả có số, không chuỗi tính (được phép giữ với ví dụ không được chọn).

| Mạch | Trang | Ví dụ của ghi chú | Hiện trạng trên mặt trang | (b) |
|---|---|---|---|---|
| 1 | `L11-1-06` | 11.1 (lượt thứ nhất, Q-learning) | ba dòng kết quả: chỉ $Q(\mathrm K,\rightarrow)$ đổi thành $0{,}5$; không có mục tiêu từng bước | chưa đạt |
| 2 | `L11-2-03` | 11.2 (bảng đếm) | một dòng kết quả đếm, hình bảng đếm | dòng kết quả |
| 2 | `L11-2-06` | 11.3 (một cập nhật Q-planning) | bảng một hàng; mục tiêu có công thức, giá trị mới $0{,}225$ không có công thức | chưa đạt |
| 2 | `L11-2-13` | (Tình huống 11.2) | "Diễn giải:" $0{,}9^3=0{,}729\ne0{,}6604$ | dòng kết quả |
| 2 | `L11-2-04` | 11.4 (hình), 11.5 (ghi chú diễn giả) | số chỉ trong hình | dòng kết quả |
| 2 | `L11-2-07` | 11.6 (lượt thứ nhất của Dyna-Q) | bảng ba hàng chỉ có số, không công thức; không có hàng ghi mô hình; bốn bước đầu chỉ ở hình | chưa đạt |
| 2 | `L11-2-12` | (Bài tập 11.4) | hàng 2–3 chỉ có số, công thức ở ghi chú diễn giả | chưa đạt (bài tập) |
| 2 | `L11-2-14` | 11.7 (mê cung đổi cửa) | bảng định tính hai hàng, không phép tính; trùng nhãn của hình | không tính tay |
| 2 | `L11-2-09` | 11.8 (một cập nhật Dyna-Q+) | bảng một hàng; mục tiêu có công thức, giá trị mới $0{,}64$ không có | chưa đạt |
| 2 | `L11-2-10` | 11.10 (cập nhật kỳ vọng và mẫu); 11.9 ở ghi chú diễn giả | bảng hai hàng; mục tiêu mẫu $0{,}54$, $0{,}36$ không công thức | chưa đạt |
| 2 | `L11-2-15` | 11.11 | một dòng: $b=100$, $k=10$ cho $0{,}3146$ | dòng kết quả |
| 3 | `L11-3-01` | 11.12 (rollout tại $\mathrm F$) | bảng $q_{\pi_0}(\mathrm F,a)$ (cần giải hệ bảy phương trình, không tính lại được trên trang) và $\bar G(a)$ (lợi tức chỉ trong hình) | chưa đạt |
| 3 | `L11-3-03` | 11.13 | một dòng: $0{,}8566$ và $0{,}2016$ | dòng kết quả |
| 3 | `L11-3-04` | (phản ví dụ) | "Lưu ý:" $0{,}1181\lt0{,}2016$ | dòng kết quả |
| 3 | `L11-3-05` | 11.14 | một dòng: $\Delta=0{,}2072$, $m=70$ cho $0{,}0496$ | dòng kết quả |
| 3 | `L11-3-06` | 11.15 | một dòng dữ kiện, chỉ số chỉ trong hình | dòng kết quả |
| 3 | `L11-3-07` | 11.16, pha chọn | bảng sáu cột, công thức chỉ số trên trang; thiếu $\ln8$ và nguồn của $W$ | gần đạt |
| 3 | `L11-3-08` | 11.16, ba pha còn lại | ba pha trong một đoạn; cập nhật ngược nối bốn kết quả trong một câu | chưa đạt |
| 3 | `L11-3-11` | (Bài tập 11.5) | câu (b) nối năm kết quả một dòng | chưa đạt (bài tập) |
| 4 | `L11-4-01` | 11.17 | bảng một hàng $x_1;x_2=2;2$, $J=8$, không công thức | chưa đạt |
| 4 | `L11-4-02` | 11.18 (khai triển) | $\nabla J=(8;4)$ không công thức; bảng một hàng kế hoạch mới | chưa đạt |
| 4 | `L11-4-03` | 11.18 (truy hồi ngược) | dòng kiểm $\lambda_2=4$, $\lambda_1=8$; hình chuỗi xuôi–ngược có số | dòng kiểm (tính là ví dụ) |
| 4 | `L11-4-04` | 11.19 | một dòng: $(-1{,}2;-0{,}4)$, $J^*=2{,}40$ | dòng kết quả |
| 4 | `L11-4-08` | (Bài tập 11.6) | (a) hai cách trong một dòng; (b), (c) bảng chỉ số | chưa đạt (bài tập) |
| 4 | `L11-4-06` | 11.21 | dãy năm số $e_k$, công thức truy hồi ở "Trực quan." | chuỗi kết quả |
| 4 | `L11-4-05` | 11.22, 11.23 | dòng kết quả $u=-0{,}6x$; $0{,}4x$; $0{,}6x$; $x_2=1{,}04$ | dòng kết quả |
| 5 | `L11-5-01` | 11.24; so sánh của 11.26 | dữ kiện hai tùy chọn; dòng $V_3(\mathrm A)=0$, $V_6(\mathrm A)=0{,}6103$ | dòng kết quả |
| 5 | `L11-5-03` | 11.25 | $\rho$ có công thức chuỗi; $\rho^2$, $\rho^3$, $r$ nối nhiều kết quả trong một câu | chưa đạt |
| 5 | `L11-5-04` | 11.25 | "Diễn giải:" $p(\mathrm K\mid\mathrm F,\omega_1)=0{,}8780$ | dòng kết quả |
| 5 | `L11-5-07` | 11.26 | một dòng: $V_2(\mathrm A)=0{,}6604$, $V_6(\mathrm A)=0{,}6103$; hình | dòng kết quả |
| 5 | `L11-5-08` | 11.27 | bảng một hàng; giá trị mới $0{,}32805$ không công thức | chưa đạt |
| 5 | `L11-5-09` | (Bài tập 11.7) | (b) bốn kết quả trong một dòng | chưa đạt (bài tập) |
| 6 | `L11-6-03` | tổng hợp 11.6, 11.13, 11.22, 11.23, 11.26 | dòng kết quả | không phải ví dụ |
| 6 | `L11-6-04`, `6-05` | (Bài tập 11.10) | lời giải là bảng kết quả, bước ở ghi chú diễn giả | chưa đạt (bài tập) |

Số ví dụ có chuỗi tính hay bảng tính trên mặt trang (kể cả dòng kiểm), không kể dòng kết quả: mạch 1: 1 (11.1); mạch 2: 5 (11.3, 11.6, 11.7, 11.8, 11.10); mạch 3: 2 (11.12, 11.16); mạch 4: 3 (11.17–11.18 khai triển, dòng kiểm truy hồi ngược, dãy của 11.21); mạch 5: 2 (11.25, 11.27).

## 2. Ví dụ giữ lại (một mỗi mạch)

| Mạch | Ví dụ giữ | Ghi chú | Trang sau sửa | Câu hỏi của mạch nó phục vụ |
|---|---|---|---|---|
| 1 | Mê cung hai phòng: lượt thứ nhất của Q-learning | Ví dụ 11.1 và đoạn sau | `L11-1-06` (một trang; nếu tràn: `L11-1-09` "Ví dụ: mê cung hai phòng, lượt thứ nhất") | câu hỏi trung tâm: Q-learning dùng mỗi bước thật đúng một lần; bốn mẫu bị bỏ là giới hạn mạch 2 nhận |
| 2 | Lượt thứ nhất của Dyna-Q, $n=2$ | Ví dụ 11.6 (cập nhật của Ví dụ 11.3 là hàng thứ ba) | `L11-2-07` (một trang; nếu tràn: `L11-2-16` "…, bước thứ năm") | mô hình cho phép cập nhật nhiều lần hơn số bước thật: một bước thật, ba cập nhật |
| 3 | Một vòng tìm kiếm theo cây tại $\mathrm F$ | Ví dụ 11.16 | `L11-3-07`, `L11-3-08` | dùng mô phỏng trước để chọn mô phỏng sau tại ô đang đứng |
| 4 | Xe trên đường ray: một vòng hạ gradient bằng truy hồi ngược | Ví dụ 11.17 + 11.18 (bản truy hồi ngược §4.2) | `L11-4-01` (lượt xuôi), `L11-4-11` "…, lượt ngược", `L11-4-12` "…, bước cập nhật" (cả hai mới, sau `L11-4-03`) | đạo hàm của chi phí theo từng hành động chỉ cách sửa cả chuỗi; bước tính tay trước Thuật toán 11.33 |
| 5 | Mô hình của hai tùy chọn | Ví dụ 11.24 + 11.25 | `L11-5-01` (dữ kiện), `L11-5-03` đổi tiêu đề "Ví dụ: hai tùy chọn trên mê cung hai phòng, mô hình" | một tùy chọn gộp nhiều bước: mô hình mang chiết khấu theo số bước, một phép nhân $\rho^3\cdot0{,}9756$ đưa giá trị qua cả phòng |
| 6 | (không có ví dụ; bài tập tổng hợp 11.10) | — | — | — |

Phương án mạch 5 đầy đủ hơn (điểm vướng 4): thêm Ví dụ 11.26 thành `L11-5-12` "Ví dụ: hai tùy chọn trên mê cung hai phòng, lặp giá trị", +1 trang.

### Mạch 1, `L11-1-06` (giữ mã, sửa)

Giữ hình và dòng dữ kiện Ví dụ 11.1. Thay ba dòng kết quả bằng dòng "Lượt thứ nhất, Q-learning: $Q\equiv0$, $\alpha=0{,}5$." và bảng theo khuôn chung của bài (NT-RL-5) `cặp | mục tiêu | sai lệch | giá trị mới`, ô tiêu đề ghi công thức: mục tiêu $R+\gamma\max_{a'}Q(S',a')$, giá trị mới $Q+\alpha\cdot$sai lệch.

| bước, mẫu | mục tiêu | sai lệch | giá trị mới |
|---|---|---|---|
| 1, $(\mathrm A,\rightarrow,0,\mathrm A)$ | $0+0{,}9\cdot0=0$ | $0-0=0$ | $0$ |
| 2, $(\mathrm A,\rightarrow,0,\mathrm B)$ | $0+0{,}9\cdot0=0$ | $0$ | $0$ |
| 3, $(\mathrm B,\downarrow,0,\mathrm F)$ | $0+0{,}9\cdot0=0$ | $0$ | $0$ |
| 4, $(\mathrm F,\rightarrow,0,\mathrm K)$ | $0+0{,}9\cdot0=0$ | $0$ | $0$ |
| 5, $(\mathrm K,\rightarrow,+1,\mathrm Z)$ | $1$ ($\mathrm Z$ kết thúc) | $1-0=1$ | $0+0{,}5\cdot1=0{,}5$ |

"Diễn giải:" bốn mẫu đầu không đổi ô nào. Ước lượng 35 âm tiết. Phút 2 → 2,5.

### Mạch 2, `L11-2-07` (giữ mã, sửa)

Giữ dòng mở (giới hạn của Q-planning) và hình dòng thời gian (bốn bước đầu, mục tiêu $0$). Dữ kiện: $n=2$, $Q\equiv0$, $\alpha=0{,}5$, $\gamma=0{,}9$; mô hình lưu kết cục gần nhất; bước chọn cặp lấy $(\mathrm F,\rightarrow)$ rồi $(\mathrm K,\rightarrow)$. Bảng cùng khuôn với `L11-1-06`:

| bước thứ năm | mục tiêu | sai lệch | giá trị mới |
|---|---|---|---|
| (d) $(\mathrm K,\rightarrow)$, trực tiếp | $1+0{,}9\cdot0=1$ | $1-0=1$ | $0+0{,}5\cdot1=0{,}5$ |
| (e) ghi mô hình | $\mathrm{Model}(\mathrm K,\rightarrow)\leftarrow(+1,\mathrm Z)$ | — | — |
| (f) $(\mathrm F,\rightarrow)$, mẫu $(0,\mathrm K)$ | $0+0{,}9\cdot0{,}5=0{,}45$ | $0{,}45-0=0{,}45$ | $0+0{,}5\cdot0{,}45=0{,}225$ |
| (f) $(\mathrm K,\rightarrow)$, mẫu $(+1,\mathrm Z)$ | $1+0{,}9\cdot0=1$ | $1-0{,}5=0{,}5$ | $0{,}5+0{,}5\cdot0{,}5=0{,}75$ |

"Diễn giải:" Q-learning ($n=0$) cho $Q(\mathrm F,\rightarrow)=0$. Ước lượng 44 âm tiết. Nếu bảng và hình không vừa khung 16:9: trang `L11-2-07` giữ dữ kiện, hình, bốn bước đầu và hàng (e); `L11-2-16` "Ví dụ: lượt thứ nhất của Dyna-Q, bước thứ năm" giữ ba hàng cập nhật (+1 trang, khi đó cần bỏ thêm một trang, xem mục 5). Ghi chú diễn giả giữ: đảo thứ tự cho $0{,}3375$; mô hình đếm cho cùng hai cập nhật. Phút 3 → 3,5.

### Mạch 3, `L11-3-07` và `L11-3-08` (giữ mã, sửa)

`L11-3-07`, pha chọn: thêm vào dòng dữ kiện "$N(\mathrm F)=8$, $\ln8=2{,}0794$, $c_{\mathrm{ucb}}=1$"; cột $W$ ghi tổng lợi tức đã nhận (đại lượng trung gian, hiện ở ghi chú diễn giả):

| cạnh | $N$ | $W$ | $\bar Q=W/N$ | $\sqrt{\ln8/N}$ | chỉ số |
|---|---|---|---|---|---|
| $\rightarrow$ | $4$ | $\gamma+\gamma^2+2\gamma^6=2{,}7729$ | $0{,}6932$ | $0{,}7210$ | $1{,}4142$ |
| $\downarrow$ | $2$ | $\gamma^4+\gamma^6=1{,}1875$ | $0{,}5938$ | $1{,}0197$ | $1{,}6134$ |
| $\uparrow$ | $1$ | $\gamma^{11}=0{,}3138$ | $0{,}3138$ | $1{,}4420$ | $1{,}7558$, chọn |
| $\leftarrow$ | $1$ | $\gamma^{15}=0{,}2059$ | $0{,}2059$ | $1{,}4420$ | $1{,}6479$ |

`L11-3-08`, ba pha còn lại, mỗi dòng một phép tính:

1. Mở rộng: mô hình mẫu trả $(\mathrm F,\uparrow)\to\mathrm B$; thêm nút $\mathrm B$.
2. Mô phỏng theo $\pi_0$: $\mathrm B\to\mathrm F\to\mathrm K\to\mathrm Z$; $G=\gamma^3\cdot1=0{,}729$ (phần thưởng ở bước thứ tư tính từ $\mathrm F$).
3. $N(\mathrm F,\uparrow)\leftarrow1+1=2$.
4. $W(\mathrm F,\uparrow)\leftarrow0{,}3138+0{,}729=1{,}0428$.
5. $\bar Q(\mathrm F,\uparrow)=1{,}0428/2=0{,}5214$; $N(\mathrm F)\leftarrow8+1=9$.

Định nghĩa 11.27 giữ trên trang (chuyển sang `L11-3-09` làm trang đó vượt 70 âm tiết). Ước lượng 46 và khoảng 45 âm tiết. Phút 2,5 → 3 và 2,5.

### Mạch 4, `L11-4-01`, `L11-4-11`, `L11-4-12`

`L11-4-01` (giữ mã, sửa): bảng lượt xuôi của kế hoạch $(0;\,0)$ thay bảng một hàng; cột theo thứ tự tính:

| bước | $x_{t+1}=x_t+u_t$ | $c=x_{t+1}^2+u_t^2$ |
|---|---|---|
| $t=0$ | $2+0=2$ | $4+0=4$ |
| $t=1$ | $2+0=2$ | $4+0=4$ |
| $J$ | | $4+4=8$ |

`L11-4-02`: bỏ dòng "Ví dụ 11.18" và bảng; khai triển $\partial J/\partial u_0=2x_1+2u_0+2x_2$ xuống ghi chú diễn giả của `L11-4-11` ("Cách khác:"). `L11-4-03`: bỏ dòng "Kiểm lại …"; hình chuỗi xuôi–ngược giữ (số của hình là số của ví dụ mạch).

`L11-4-11` "Ví dụ: xe trên đường ray, lượt ngược" (mới, ngay sau `L11-4-03`), ghi "Ví dụ 11.18" trên mặt trang. Dòng "Nhắc lại:" với $c=x^2+u^2$, $\hat f=x+u$: $\lambda_2=2x_2$; $\lambda_t=2x_t+\lambda_{t+1}$; $\partial J/\partial u_t=2u_t+\lambda_{t+1}$ (4.2). Bảng:

| đại lượng | công thức, thay số | giá trị |
|---|---|---|
| $\lambda_2$ | $2x_2=2\cdot2$ | $4$ |
| $\lambda_1$ | $2x_1+\lambda_2=4+4$ | $8$ |
| $\partial J/\partial u_1$ | $2u_1+\lambda_2=0+4$ | $4$ |
| $\partial J/\partial u_0$ | $2u_0+\lambda_1=0+8$ | $8$ |

"Diễn giải:" $\nabla J=(8;\,4)$: $u_0$ ảnh hưởng hai số hạng vị trí, $u_1$ một. Ước lượng 27 âm tiết.

`L11-4-12` "Ví dụ: xe trên đường ray, bước cập nhật" (mới), $\eta=0{,}1$:

| bước | công thức, thay số | giá trị |
|---|---|---|
| kế hoạch mới | $(0;\,0)-0{,}1\cdot(8;\,4)$ | $(-0{,}8;\,-0{,}4)$ |
| $t=0$ | $x_1=2-0{,}8$; $c=1{,}2^2+0{,}8^2$ | $1{,}2$; $2{,}08$ |
| $t=1$ | $x_2=1{,}2-0{,}4$; $c=0{,}8^2+0{,}4^2$ | $0{,}8$; $0{,}80$ |
| $J$ | $2{,}08+0{,}80$ | $2{,}88$ |

"Diễn giải:" một bước giảm $J$ từ $8$ xuống $2{,}88$. Hàng $t=0$, $t=1$ có hai phép tính trên hai cột, cùng khuôn với `L11-4-01`. `L11-4-04` giữ dòng kết quả Ví dụ 11.19 và hình ba kế hoạch (ghi chú diễn giả "bước của trang trước" vẫn đúng). Phút: 2 → 2,5; `4-02` 2,5 → 2; `4-03` 3 → 2,5; `4-11` 2; `4-12` 1,5.

### Mạch 5, `L11-5-03` (giữ mã, đổi tiêu đề, sửa)

Tiêu đề "Ví dụ: hai tùy chọn trên mê cung hai phòng, mô hình" (trang tiếp nối của `L11-5-01`). "Trực quan." viết công thức cần dùng: chạy hết tùy chọn, $p(\mathrm K\mid s,\omega_1)=\mathbb E[\gamma^\tau]$; phần thưởng $+1$ ở bước $\tau$ cho $r(s,\omega_2)=\mathbb E[\gamma^{\tau-1}]$. Bảng:

| đại lượng | công thức, thay số | giá trị |
|---|---|---|
| $\rho$ (một bước đi đúng) | $\sum_{j\ge1}\gamma^j0{,}2^{j-1}0{,}8=0{,}72/0{,}82$ | $0{,}8780$ |
| $p(\mathrm K\mid\mathrm F,\omega_1)$ | $\rho$ | $0{,}8780$ |
| $p(\mathrm K\mid\mathrm B,\omega_1)=p(\mathrm K\mid\mathrm E,\omega_1)$ | $\rho^2=0{,}8780^2$ | $0{,}7710$ |
| $p(\mathrm K\mid\mathrm A,\omega_1)$ | $\rho^3$ | $0{,}6769$ |
| $r(\mathrm K,\omega_2)=r(\mathrm D,\omega_2)$ | $\rho/\gamma=0{,}8/0{,}82$ | $0{,}9756$ |
| $r(\mathrm C,\omega_2)$ | $\rho\cdot0{,}9756$ | $0{,}8566$ |

$r(s,\omega_1)=0$ ghi ở đầu bảng hoặc ghi chú diễn giả. "Diễn giải:" $\rho^3\cdot0{,}9756=0{,}6604=v_*(\mathrm A)$. Hình `tuy-chon-hai-phong-slide.svg` giữ. Ước lượng 19 âm tiết ngoài bảng. Phút 2,5 → 3.

## 3. Ví dụ bỏ khỏi deck (nội dung còn trong ghi chú)

| Ví dụ | Trang | Thay bằng | Hình |
|---|---|---|---|
| 11.3 | `L11-2-06` | bỏ bảng; dòng "Ví dụ 11.3: mẫu $(0,\mathrm K)$ của $(\mathrm F,\rightarrow)$ đưa $Q(\mathrm F,\rightarrow)$ từ $0$ lên $0{,}225$." | `q-planning-mot-buoc-slide.svg` giữ |
| 11.7 | `L11-2-14` | **gộp vào `L11-2-09`** (thôi dùng mã `L11-2-14`): dòng "Ví dụ 11.7 (hình): sau $3\,000$ bước thật, cửa $\mathrm F$–$\mathrm K$ đóng, tường $\mathrm B$–$\mathrm C$ mở." và "Dyna-Q thử lại và sửa $(\mathrm F,\rightarrow)$, không thử lại $(\mathrm B,\rightarrow)$."; bảng định tính bỏ (trùng nhãn hình) | `me-cung-doi-cua-slide.svg` chuyển sang `L11-2-09` |
| 11.8 | `L11-2-09` | bỏ bảng; dòng "Ví dụ 11.8: thưởng $0{,}2$ đưa $Q(\mathrm B,\rightarrow)$ từ $0{,}54$ lên $0{,}64\gt0{,}6$."; Định nghĩa 11.11 rút còn một câu. Trang gộp ước lượng 45 âm tiết | (hình của 11.7) |
| 11.10 | `L11-2-10` | bỏ bảng; dòng "Ví dụ 11.10 (hình): mục tiêu kỳ vọng $0{,}45$ tốn $2$ lần đánh giá; mục tiêu mẫu $0{,}54$ hoặc $0{,}36$ tốn $1$." | `so-do-cap-nhat-slide.svg` giữ |
| 11.2, 11.4, 11.11, Tình huống 11.2 | `L11-2-03`, `2-04`, `2-15`, `2-13` | giữ dòng kết quả; `2-13` viết "cho $0{,}729$ thay vì $v_*(\mathrm A)=0{,}6604$" (bỏ $0{,}9^3=$) | giữ |
| 11.12 | `L11-3-01` | **gộp vào `L11-3-02`** (thôi dùng mã `L11-3-01`): bỏ bảng $q_{\pi_0}$, $\bar G$; dòng "Ví dụ 11.12 (hình): tại $\mathrm F$, $m=2$ cho $\bar G(\rightarrow)=0{,}5912$ lớn nhất."; "phá hòa theo quy tắc cố định" và $v_{\pi_0}(\mathrm F)=0{,}2016$ xuống ghi chú diễn giả. Trang gộp ước lượng 44–49 âm tiết | `rollout-tai-F-slide.svg` chuyển sang `L11-3-02` |
| 11.13, 11.14, 11.15 | `L11-3-03`, `3-05`, `3-06` | giữ dòng kết quả, "Lưu ý:" của `3-04` giữ | giữ |
| 11.18 (khai triển), dòng kiểm truy hồi ngược | `L11-4-02`, `4-03` | gộp vào ví dụ mạch 4 (`L11-4-11`, `4-12`); khai triển ở ghi chú diễn giả | `truy-hoi-nguoc-slide.svg` giữ ở `4-03` |
| 11.19, 11.22, 11.23 | `L11-4-04`, `4-05` | giữ dòng kết quả | giữ |
| 11.21 | `L11-4-06` | dãy năm số thành một câu: "Ví dụ 11.21 (hình): $u\equiv0$, $x_0=2$; sau năm bước $e_5=2{,}9766$, bằng chặn (4.4)."; dãy xuống ghi chú diễn giả | `sai-so-tich-luy-slide.svg` giữ |
| 11.26 | `L11-5-07` | giữ dòng kết quả (phương án chính) | `gia-tri-A-theo-vong-slide.svg` giữ |
| 11.27 | `L11-5-08` | bỏ bảng; dòng "Ví dụ 11.27 (hình): tại $\mathrm B$, $\omega_1$ tới $\mathrm K$ sau $k=3$ bước; với $\max Q(\mathrm K,\cdot)=0{,}9$, $\alpha=0{,}5$, một cập nhật (5.3) đưa $Q(\mathrm B,\omega_1)$ từ $0$ lên $0{,}32805$." | `q-learning-ban-mdp-slide.svg` giữ |

Không hình nào bị bỏ; hai hình đổi trang (`me-cung-doi-cua`, `rollout-tai-F`). Mã thôi dùng, không gán lại: `L11-2-14`, `L11-3-01`. Mã mới: `L11-4-11`, `L11-4-12` (không dùng `L11-4-09`, `4-10`, `5-10`: đã gán cho trang lời giải trong `outline.md`, `ke-hoach-trang-chieu.md`, `ke-hoach-bai-tap.md`).

## 4. Bài tập (không tính là ví dụ)

Mỗi mạch giữ một bài, như hiện tại: 11.4 (`L11-2-11` + `2-12`), 11.5 (`L11-3-11`), 11.6 (`L11-4-08`), 11.7 (`L11-5-09`), 11.10 tổng hợp (`L11-6-04` + `6-05`). Không bỏ bài nào.

- **Phương án B (giữ trần 60, phương án chính):** lời giải trên mặt trang, mở rộng tại chỗ khi khung cho phép. `2-12`: ô bảng ghi công thức rồi thay số, như `L11-2-07` ($0+0{,}9\cdot0{,}75=0{,}675$; $0{,}675-0{,}225=0{,}45$; $0{,}225+0{,}5\cdot0{,}45=0{,}45$; $0+0{,}9\cdot0{,}45=0{,}405$; $0+0{,}5\cdot0{,}405=0{,}2025$). `4-08`: (a) tách hai dòng (khai triển $4$, $2$; truy hồi $\lambda_2=2$, $\lambda_1=4$). `5-09`: (b) tách hai dòng ($\rho=0{,}45/0{,}55=0{,}8182$, $p=\rho^2=0{,}6694$; $r=\rho/\gamma=0{,}9091$, $v_\mu(\mathrm B)=0{,}6694\cdot0{,}9091=0{,}6086$). `3-11`, `6-05`: giữ, chuỗi tính ở ghi chú diễn giả.
- **Phương án A′ (+4 trang, 64, vượt trần P6):** trang lời giải tiếp nối cùng tiêu đề, mỗi dòng một bước: `L11-3-13` (11.5: $\sqrt{\ln9/N}$ bốn cạnh, chọn $\leftarrow$ với $1{,}6882$; $G=0{,}729$, $N=2$, $W=0{,}2059+0{,}729=0{,}9349$, $\bar Q=0{,}4674$, $N(\mathrm F)=10$); `L11-4-13` (11.6: (b) $(0;0)-0{,}1(4;2)=(-0{,}4;-0{,}2)$, $x=0{,}6;0{,}4$, $J=0{,}36+0{,}16+0{,}16+0{,}04=0{,}72$; (c) $2+3u_0+u_1=0$, $1+u_0+2u_1=0$, $(-0{,}6;-0{,}2)$, $J^*=0{,}6$); `L11-5-11` (11.7); `L11-6-09` (11.10: $\hat p$ $0{,}75$; $0{,}8$; $0{,}8$; $\sqrt{0{,}75\cdot0{,}25/4}=0{,}2165$; $0{,}675/0{,}775=0{,}8710$; $0{,}72/0{,}82=0{,}8780$; tích $0{,}7648$; $0{,}7648\cdot0{,}9756=0{,}7461$; $-0{,}0061$; $+0{,}0578$; $0{,}81\cdot0{,}9756=0{,}7902$; $0{,}3951$).

Số đã kiểm: mọi số của 11.4, 11.5 (chỉ số $\uparrow$ $1{,}5696$ khi tính với $W$ chưa làm tròn; $1{,}5695$ với $W=1{,}0428$), 11.6, 11.7, 11.10 khớp `ket-qua-tinh-lai.txt`.

## 5. Tổng số trang, thời lượng, liên kết

| Mạch | Hiện tại | Sau sửa (B) | Thay đổi | Phút hiện tại → sau |
|---|---:|---:|---|---|
| 1 | 7 | 7 | `1-06` thêm bảng | 9 → 9,5 |
| 2 | 13 | 12 | gộp `2-14` vào `2-09` | 30 → 28 |
| 3 | 13 | 12 | gộp `3-01` vào `3-02` | 30 → 29 |
| 4 | 8 | 10 | thêm `4-11`, `4-12` | 18 → 20,5 |
| 5 | 10 | 10 | `5-03` thành bảng | 21 → 21 |
| 6 | 9 | 9 | — | 12 → 12 |
| **Tổng** | **60** | **60** | | **120 → 120** |

Chi tiết phút: mạch 2: `2-06` 3 → 2,5; `2-07` 3 → 3,5; `2-09` gộp 4,5 → 3; `2-10` 2,5 → 2. Mạch 3: `3-02` gộp 4,5 → 3; `3-07` 2,5 → 3. Mạch 4: `4-01` 2 → 2,5; `4-02` 2,5 → 2; `4-03` 3 → 2,5; `4-11` 2; `4-12` 1,5; `4-06` 2,5 → 2. Mạch 5: `5-03` 2,5 → 3; `5-08` 1,5 → 1. A′: 64 trang, khoảng 126 phút (mỗi trang lời giải 1,5). Phương án mạch 5 đầy đủ (`L11-5-12`): +1 trang, +2 phút.

Thứ tự trong mạch sau sửa: mạch 2: `2-00`, `2-03`, `2-06`, `2-13`, `2-04`, `2-07`, `2-08`, `2-11`, `2-12`, `2-09`, `2-10`, `2-15`; mạch 3: `3-00`, `3-12`, `3-02`, `3-03`, `3-04`, `3-05`, `3-06`, `3-07`, `3-08`, `3-09`, `3-11`, `3-10`; mạch 4: `4-00`, `4-01`, `4-02`, `4-03`, `4-11`, `4-12`, `4-04`, `4-08`, `4-06`, `4-05`.

Liên kết sâu: không liên kết nào gãy. Bìa `#/1/1`; `exercises.md` chỉ trỏ `#/N/1` (trang tiêu đề mạch, vẫn đứng đầu mỗi mạch); "Nội dung" trỏ `#/N`; ghi chú bài giảng không trỏ trang chiếu. Tham chiếu chữ cần sửa: ghi chú diễn giả `L11-1-04` ("gradient $(8;4)$ tính hai cách": trên mặt trang còn một cách, cách thứ hai ở Bài tập 11.6); `L11-2-12` câu cuối dẫn sang trang mê cung đổi cửa, nay là `L11-2-09`; ghi chú diễn giả `L11-3-02` ("Ví dụ trước là một lần chạy với $m=2$" thành "Hình là một lần chạy …"); ghi chú diễn giả `L11-3-12` nếu nhắc trang ví dụ rollout. Tệp phải đồng bộ: `storyboard.md` (mục 3, 4: bỏ mục `2-14`, `3-01`, thêm `4-11`, `4-12`, phút), `outline.md` (bản đồ mã trang), `review-log.md`, `NGUYEN-TAC-HOC-PHAN.md` mục 6 nếu tác giả chọn ngoại lệ mới.

Mật độ (NT29, ước lượng): mọi trang sửa ≤ 46 âm tiết trừ `L11-3-02` gộp (49; 44 khi "phá hòa…" xuống ghi chú diễn giả). `L11-2-09` gộp 45.

## 6. Điểm vướng cần hỏi tác giả

1. **Trần 60 trang.** Ví dụ mạch 4 viết đủ bước cần hai trang mới. Phương án chính giữ 60 bằng hai phép gộp: `L11-2-14` vào `L11-2-09` (45 âm tiết) và `L11-3-01` vào `L11-3-02` (44–49 âm tiết; bước "Trực quan." của thuật toán rollout chỉ còn hình tám mô phỏng và hình bên phải của `L11-3-12`). Phương án không gộp: 62 trang, vượt trần P6.
2. **Lời giải bài tập:** B (60 trang; 11.5 và 11.10 giữ dạng kết quả trên mặt trang, chuỗi tính ở ghi chú diễn giả) hay A′ (64 trang, vượt trần; mọi lời giải từng bước).
3. **Mạch 3:** giữ Ví dụ 11.16 (một vòng tìm kiếm theo cây; đề xuất, vì trùng tên mạch, gồm cả chỉ số cận tin cậy trên và là dữ kiện của Bài tập 11.5) hay Ví dụ 11.12 (rollout; $q_{\pi_0}$ cần giải hệ bảy phương trình, chỉ $\bar G$ tính lại được).
4. **Mạch 5:** chỉ mô hình hai tùy chọn (11.25; lặp giá trị 11.26 còn một dòng kết quả, phép nhân $\rho^3\cdot0{,}9756$ ở "Diễn giải:") hay thêm `L11-5-12` lặp giá trị hai vòng (+1 trang, cần bỏ thêm một trang khác hoặc vượt trần).
5. **Mạch 4:** ví dụ tính gradient bằng truy hồi ngược, đặt sau Mệnh đề 11.32; trang dữ kiện `L11-4-01` cách hai trang tiếp nối bởi Định nghĩa 11.31 và Mệnh đề 11.32 (cùng khái niệm tối ưu kế hoạch). Ví dụ 11.18 của ghi chú tính bằng khai triển; bản trên deck là bản truy hồi ngược của ghi chú §4.2.
6. **Thuật toán mất bước tính tay (NT-RL-2, ngoại lệ đã chấp nhận cho mọi môn):** Thuật toán 11.3 (Q-planning; con số trùng hàng (f) của Ví dụ 11.6), 11.22 (rollout), 11.48 (Q-learning bán-MDP), 11.38 (điều khiển dự báo, như hiện tại); khái niệm chỉ còn dòng kết quả hoặc hình: mô hình đếm, hai loại bất định, thưởng thăm dò, cập nhật kỳ vọng và mẫu, tính chất cải thiện, số mô phỏng, cận tin cậy trên, sai số tích lũy, điều khiển dự báo, Q-learning bán-MDP.
7. **Mục tiêu học tập dùng động từ "tính" mà mặt trang chỉ còn dòng kết quả:** mục tiêu 1 (độ lệch chuẩn của $\hat p$), 4 (số mô phỏng), 6 (Q-learning với tùy chọn). Đề xuất giữ nguyên mục tiêu theo ghi chú (NT11); luyện qua Bài tập 11.2, 11.8, 11.10(e).
8. **Mạch mở đầu:** kế hoạch coi `L11-1-06` là ví dụ của mạch 1 và viết thành bảng năm hàng; mạch 2 dùng lại cùng lượt thật để trả lời câu hỏi mới (Dyna-Q).

## Quyết định của tác giả (2026-11-20)

- Điểm 1–2: "62 trang, không gộp": giữ riêng `L11-2-14` và `L11-3-01` (không gộp vào `2-09`, `3-02`); lời giải bài tập theo phương án B (11.5, 11.10 dạng kết quả trên mặt trang, chuỗi tính ở ghi chú diễn giả). Tổng 62 trang, vượt trần 60 của P6 theo quyết định của tác giả.
- Điểm 3: mạch 3 giữ Ví dụ 11.16 (một vòng tìm kiếm theo cây); Ví dụ 11.12 (rollout) còn dòng kết quả có số và hình.
- Điểm 4: không thêm trang Ví dụ 11.26 ở mạch 5.
- Điểm 6: chấp nhận Thuật toán 11.3, 11.22, 11.48 chỉ còn dòng kết quả có số (NT23 thắng NT-RL-2).
- Điểm 5, 7: theo đề xuất của kế hoạch.
