# Storyboard Bài 01: Giới thiệu Học tăng cường (đồng bộ với deck tác giả duyệt, 2027-01-03)

Tệp này ghi kế hoạch trang của deck đã được tác giả duyệt ngày 2027-01-03. Bản dựng ngày 2026-12-26 (72 trang, bảy mạch) và các vòng sửa sau đó còn trong lịch sử git; bản ngay trước lượt đồng bộ này lưu ở `scratchpad/storyboard.before-duyet01.md` của phiên. Mọi thay đổi trang của ngày 2027-01-02 và 2027-01-03 ghi ở `review-log.md` (mục "Sửa tay cùng tác giả") và các phiếu `sua-mach2-tu-dong-2027-01-03.md`, `sua-mach3-…`, `sua-mach4-…`, `sua-mach56-…`.

- **Deck:** `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html`, `<html lang="vi" data-lecture="01">`, 71 trang, sáu mạch, `hashOneBasedIndex: true` (trang đầu của mạch N là `#/N/1`).
- **Nguồn nội dung (P1):** ghi chú `materials/lec-01/lecture-note.md`; tên khối, số hiệu và số liệu theo ghi chú. Điểm mới trên deck được thêm vào ghi chú trong cùng lượt (GC-RL-24). Mặt trang không dùng tên thế cờ của ghi chú ($p$, $q$, $p'$, $p''$) khi trang đó vẽ bàn cờ (NT-RL-26); dòng "Nguồn:" của ghi chú diễn giả vẫn ghi tên trong ghi chú.
- **Quy tắc:** NT1–NT34, P1–P11, NT-RL-7 … NT-RL-28 (đặc biệt NT-RL-21, NT-RL-22, NT-RL-24 cho mạch mở đầu; NT-RL-23 nhãn hình ≤ 10 âm tiết; NT-RL-25 trần diện tích; NT-RL-26 trang tự đủ; NT-RL-27 trang và cụm khái niệm; NT-RL-28 trang công thức và ví dụ), GC-RL-22, GC-RL-23, GC-RL-24, VP1–VP25, VP-RL-11, VP-RL-12 (phiên, bước; "chuyển" chỉ là động từ), tệp mẫu `planning/mau-trang-chieu-tac-gia.md`.
- **Bài không có thuật toán** (GC-RL-22): không có sai phân thời gian, nước ε-tham lam, định lý hội tụ hay chiết khấu. `order_check.py` miễn cho Bài 01; `data-buoc` lấy trong danh sách hợp lệ.
- **Mật độ:** trần theo diện tích chiếm chỗ (NT-RL-25: mục tiêu 55 %, trần 70 %, 85 % cho trang bảng), đo bằng `tools/deck/area_check.py`; số đếm chữ của `deck_lint.py --counts` chỉ để tham khảo (mục 4).
- **Màu đại lượng** (NT32): `\tA` phần thưởng $R$; `\tB` lợi tức $G$; `\tC` chính sách $\pi$; `\tD` giá trị $v_\pi$. Động lực $f$, $P$ và mô hình $\hat f$, $\hat P$ không có màu riêng.
- **Bài tập:** ghi chú 01.1–01.13; `exercises.md` 01.14 Chơi luôn tham lam (Sutton và Barto 1.3), 01.15 Tự chơi (1.1), 01.16 Đối xứng (1.2), 01.17 Các cải tiến khác (1.5).

## 1. Phần đầu: câu hỏi, mục tiêu, khung, trình tự, khái niệm

### 1.1 Câu hỏi trung tâm

**Trang "Vấn đề trung tâm" (`L01-1-07`, `#/1/5`):** dòng "Bài toán: đưa ra chuỗi quyết định tuần tự nhưng chỉ biết kết quả qua kinh nghiệm." và hộp "Câu hỏi: Bài toán ra quyết định tuần tự được mô tả bằng những thành phần nào?" Đoạn dẫn của ghi chú còn câu "bài toán của Học tăng cường được mô tả bằng những thành phần nào?" (mục 8, điểm 1).

**Bìa (NT-RL-8):** không có dòng luận điểm: "Học tăng cường và lập kế hoạch · Bài 01", "Giới thiệu Học tăng cường", tên trường, năm học.

**Câu chuyện của bài.** Trong một ván Tic-tac-toe, X chọn nước, O đáp lại, và thắng thua chỉ biết khi hết ván. X là tác tử; bàn cờ, luật và O là môi trường; môi trường đổi trạng thái và sinh phần thưởng theo động lực của nó, tác tử chỉ nhận quan sát và phần thưởng. Phần thưởng một bước không phân biệt nước thắng với nước thua, lợi tức của cả phiên thì phân biệt được. Chính sách chọn nước ở mọi thế cờ, giá trị là kỳ vọng của lợi tức dưới chính sách và đổi theo luật của môi trường, nên muốn tính trước giá trị thì tác tử cần mô hình; mô hình sai dẫn tới nước sai. Giả thuyết phần thưởng nói mọi mục tiêu viết được thành việc làm lớn lợi tức kỳ vọng: hợp lý với nhiều mục tiêu và ứng dụng, hỏng khi phần thưởng đặt sai hoặc khi mục tiêu có ràng buộc mà không phần thưởng nào biểu diễn được.

### 1.2 Mục tiêu học tập (NT-RL-22)

Trang `L01-1-03` (`#/1/2`) mở bằng "Sau bài này, sinh viên nắm được các khái niệm sau:" và sáu mục do tác giả viết (2027-01-02, bổ sung 2027-01-03). Ghi chú giữ chín mục tiêu có động từ; cột cuối nối hai danh sách.

| # | Mục trên trang | Mạch | Mục tiêu của ghi chú |
|---|---|---|---|
| M1 | Bài toán ra quyết định tuần tự | 1 | 1 (phần bài toán) |
| M2 | Tác tử và môi trường | 2 | 1 |
| M3 | Phần thưởng, lợi tức tích lũy | 2, 3 | 2, 3 |
| M4 | Luật của môi trường (động lực) và mô hình của tác tử | 2, 4 | 1 (trạng thái, quan sát), 6 |
| M5 | Chính sách và giá trị của chính sách | 4 | 4, 5 |
| M6 | Giả thuyết phần thưởng và ứng dụng của Học tăng cường | 5 | 7, 8 |

Mục tiêu 9 của ghi chú (nối hệ quả của giả thuyết với một phần của học phần) không có mục trên trang; trang "Bảy phần của học phần" của mạch Tổng kết phục vụ nó (mục 8, điểm 2).

### 1.3 Mục tiêu → trang → bài tập (NT34)

| Mục tiêu | Trang chính | Câu hỏi hay bài tập trên deck | Bài tập (ghi chú; `exercises.md`) |
|---|---|---|---|
| M1 | "Một ván Tic-tac-toe" `L01-1-06`, "Vấn đề trung tâm" `L01-1-07`; "Các thành phần mô tả bài toán" `L01-7-01` | "Bài tập: nhận dạng tín hiệu học" `L01-2-13` câu (d) | 01.2 (d); 01.17 |
| M2 | `L01-2-01` … `L01-2-05`, "Ba hệ thống Học tăng cường" `L01-2-11` | "Câu hỏi: ranh giới giữa tác tử và môi trường" `L01-2-12`; "Bài tập tổng hợp: thế cờ cuối ván" `L01-6-12`, `L01-6-13` câu (a) | 01.1, 01.10; 01.15 |
| M3 | "Phần thưởng và nhãn" `L01-2-08` … `L01-2-10`; `L01-3-01` … `L01-3-09` | `L01-2-13`; "Câu hỏi: lợi tức ở cuối phiên" `L01-3-06`; "Bài tập: lợi tức trên dãy bốn ô có ghế" `L01-3-10`; "Câu hỏi tự kiểm tra" `L01-7-03` câu 2 | 01.2, 01.3, 01.4, 01.11 |
| M4 | mạch 2: "Môi trường và vòng tương tác" `L01-2-04`, "Trạng thái và quan sát" `L01-2-06`, "Quan sát đầy đủ và quan sát một phần" `L01-2-06b`, "Phân loại môi trường" `L01-2-07`; mạch 4: "Hàm giá trị phụ thuộc luật của môi trường" `L01-4-09`, "Mô hình" `L01-4-10`, "Chính sách, giá trị và mô hình" `L01-4-11`, "Lập kế hoạch" `L01-4-12`, "Khi mô hình sai" `L01-4-12b`, "Có mô hình và phi mô hình" `L01-4-13` | "Câu hỏi: bảng tỉ lệ thắng" `L01-4-14` (phương án a); "Bài tập: học chơi trò chơi Atari từ ảnh màn hình" `L01-5-03` câu (a), (b); `L01-7-03` câu 1 | 01.1, 01.7, 01.8, 01.12, 01.13; 01.15 |
| M5 | `L01-4-01` … `L01-4-07`, `L01-4-09` | `L01-4-14`; "Bài tập: tham lam và thăm dò" `L01-4-15`; `L01-6-13` câu (b), (c); `L01-7-03` câu 1 | 01.5, 01.6, 01.10; 01.14, 01.16 |
| M6 | `L01-6-01` … `L01-6-04`, "Ứng dụng: trò chơi và quảng cáo" `L01-5-02`, "Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ" `L01-5-04`, "Ví dụ: mô tả InstructGPT bằng bốn thành phần" `L01-5-01`, `L01-6-05`, `L01-6-06`, `L01-6-06b`; các bảng liên hệ `L01-2-11`, `L01-3-09`, `L01-4-13` | "Câu hỏi: phần thưởng và mục tiêu" `L01-6-10`; `L01-5-03` câu (c); `L01-6-13` câu (d); `L01-7-03` câu 3 | 01.9, 01.12, 01.13; 01.17 |

Trang khung không phục vụ mục tiêu nào: bìa, "Mục tiêu học tập", "Nội dung", năm trang tiêu đề mạch, "Bài tập về nhà", "Tài liệu tham khảo" (NT11, NT15). "Bảy phần của học phần" phục vụ mục tiêu 9 của ghi chú (mục 1.2).

### 1.4 Khung lý thuyết chung

- **Bài toán trung tâm:** câu hỏi mục 1.1.
- **Đối tượng và ký hiệu:** bước $t=0,1,2,\dots$ (đếm nước của X); bước kết thúc $T\le L$; trạng thái $S_t$, quan sát $O_t$, lịch sử $H_t$; hành động $A_t\in\mathcal A(S_t)$; phần thưởng $\tA{R_{t+1}}$ với $\lvert R_t\rvert\le R_{\max}$; lợi tức $\tB{G_t}=R_{t+1}+\dots+R_T$, $G_T=0$; động lực: $(S_{t+1},R_{t+1})=f(S_t,A_t)$ hay $\sim P(\cdot\mid S_t,A_t)$, quan sát $O_t=S_t$, $O_t=h(S_t)$ hay $O_t\sim Q(\cdot\mid S_t)$; chính sách $\tC{\pi}(a\mid s)$, chính sách tất định $\pi(s)$; giá trị $\tD{v_\pi}(s)=\mathbb E_\pi[G_t\mid S_t=s]$; mô hình $\hat f(S_t,A_t)$ hay $\hat P(\cdot\mid S_t,A_t)$; trên mạch 5, $\pi\succ\pi'$ (xếp theo mục tiêu), $P_w(a)$, $P_l(a)$, mã hóa $(1,0,r_l)$, $\pi_{\text{trộn}}$.
- **Giả thiết:** tập hữu hạn; phiên hữu hạn $T\le L$, không chiết khấu; luật của môi trường cố định trong một bài toán; X quan sát đầy đủ trong Tic-tac-toe, robot dọn dãy bốn ô quan sát một phần.
- **Hai môi trường chạy suốt bài:** Tic-tac-toe (thế cờ bốn ô trống, tên $p$ trong ghi chú, trên mạch 4 gọi là $s'$; thế cờ hai ô trống $q$, trên trang gọi là $s$ hoặc vẽ bàn cờ; thế cờ $p'$, $p''$ của mạch 5 chỉ vẽ) và robot dọn dãy bốn ô (ô 1 xuất phát, rác ở ô 4, $L=4$, chi phí di chuyển $0{,}1$).
- **Chuỗi khái niệm:** bài toán ra quyết định tuần tự → tác tử, môi trường, vòng tương tác → trạng thái, quan sát, động lực → phần thưởng và nhãn, tín hiệu học → phần thưởng của một bước → phiên, phần thưởng trễ → lợi tức, hệ thức truy hồi, cận trên → chính sách ngẫu nhiên, tất định → hàm giá trị (phụ thuộc chính sách và luật) → mô hình, lập kế hoạch, mô hình sai → giả thuyết phần thưởng → khi hợp lý, ứng dụng, khi đặt sai, khi không hợp lý → bảy phần của học phần.
- **Giới hạn của khung:** mọi diễn biến liệt kê được trên hai môi trường nhỏ; phiên có thể dài vô hạn thì cận trên mất ("Phiên không giới hạn độ dài"); chính sách tốt nhất chưa định nghĩa.
- **Sơ đồ vòng tương tác:** bản rút gọn `vong-tuong-tac-don-deck-*` ở các trang mở cụm (tác tử `-l1`, phản hồi `-l1-phan-hoi`, môi trường `-l2`, ba nhịp `-t1` … `-t3`, phần thưởng `-l3`, giá trị `-l6` với bốn cột `-l6-b1` … `-b4`); bản đủ `vong-tuong-tac-tong-ket-v3-deck-*` chỉ ở "Các thành phần mô tả bài toán". Mũi tên và nhãn quan sát $O_{t+1}$ cùng màu với phần thưởng $R_{t+1}$ (tác giả 2027-01-02 ở `L01-2-04`, 2027-01-03 ở `L01-7-01`).

### 1.5 Ánh xạ trình tự của bài khái niệm (GC-RL-20, GC-RL-22, GC-RL-23)

| Bước | Nội dung | Trang |
|---|---|---|
| bài toán, ví dụ | một ván Tic-tac-toe là chuỗi quyết định–phản ứng; so sánh với phân loại ảnh | `L01-1-06` |
| vấn đề trung tâm | dòng "Bài toán:" và hộp "Câu hỏi:" | `L01-1-07` |
| các khái niệm (GC-RL-23, NT-RL-27) | mỗi khái niệm: tình huống → định nghĩa hay mô tả → nhận dạng (ví dụ, phi ví dụ) → tính chất, phân loại | mạch 2–4 (bảng 1.6) |
| liên hệ thực tế của từng mạch | một bảng chung mỗi mạch | `L01-2-11`, `L01-3-09`, `L01-4-13` |
| giả thuyết phần thưởng | phát biểu, khi hợp lý, ví dụ đổi mã hóa | `L01-6-01` … `L01-6-04` |
| ứng dụng có nguồn | hai bảng tám hệ thống, InstructGPT làm từng bước | `L01-5-02`, `L01-5-04`, `L01-5-01` |
| trường hợp hỏng | phần thưởng đặt sai; giả thuyết không hợp lý (hai trang) | `L01-6-05`, `L01-6-06`, `L01-6-06b` |
| tổng kết | thành phần, kết quả chính, câu hỏi, bảy phần, bài tập, tài liệu | mạch 6 |

### 1.6 Bảng khái niệm (NT-RL-19, NT-RL-27)

| Khái niệm | Trang | Ví dụ | Phi ví dụ hay đối chứng | Liên hệ thực tế |
|---|---|---|---|---|
| Bài toán ra quyết định tuần tự | `L01-1-06` | một ván Tic-tac-toe: X chọn, O phản ứng, hết ván mới biết thắng thua | phân loại ảnh: chọn nhãn một lần, đáp án có ngay, nhãn không đổi ảnh sau | — |
| Tác tử | `L01-2-01` tình huống, `-02` định nghĩa kèm bảng ký hiệu, `-03` ranh giới | người chơi X; chương trình robot | người chơi O, bàn cờ; bánh xe, cảm biến | InstructGPT, TD-Gammon, AlphaGo (`L01-2-11`) |
| Môi trường, vòng tương tác | `L01-2-04` mô tả và hình ba nhịp, `-05` ví dụ tính tay của mạch | bàn cờ, luật, O; dãy $(p,4,0)$, $(q,6,1)$ | sổ ghi của X (ghi chú diễn giả) | `L01-2-11` |
| Trạng thái, quan sát, động lực | `L01-2-06`, `-06b`, `-07` | X thấy cả bàn (quan sát đầy đủ) | robot ở ô 1, 2, 3 cùng thấy "sạch" (quan sát một phần) | — |
| Tín hiệu học: phần thưởng và nhãn | `L01-2-08` tình huống, `-09` mô tả, `-10` so sánh | phần thưởng chấm nước X đã đi | nhãn chỉ nước đúng; ván của kiện tướng | `L01-2-11` |
| Phần thưởng | `L01-3-01` tình huống, `-02` tính chất, `-03` nhận dạng | robot bị trừ $0{,}1$ mỗi lần di chuyển | câu "nước đúng là ô 9", điểm cả ván, X tự cộng điểm | Atari, quảng cáo, robot (`L01-3-09`) |
| Phiên, phần thưởng trễ | `L01-3-04` | hai ván cùng $R_1=0$, nước 4 góp phần ở bước cuối | quảng cáo: phần thưởng không trễ (ghi chú diễn giả) | — |
| Lợi tức | `L01-3-05` định nghĩa, `-06` câu hỏi, `-07` hệ thức, `-07b` ví dụ tính tay của mạch, `-08` cận trên, `-08b` phiên không giới hạn | ván thắng $G_0=1$; robot $G_0=0{,}7$ | $R_1+R_2$ không phải $G_2$ | `L01-3-09` |
| Chính sách (ngẫu nhiên, tất định) | `L01-4-01` tình huống, `-02` định nghĩa kèm bảng ký hiệu, `-03` nhận dạng, `-04` chính sách tất định | $\pi_u$, $\pi_w$, $\pi_d$ | ô 5 đã có quân; tổng $1{,}2$; ô O định đánh | AlphaGo (`L01-4-13`) |
| Hàm giá trị | `L01-4-05` tình huống, `-06` định nghĩa, `-07` ví dụ tính tay của mạch, `-09` phụ thuộc luật | $v_{\pi_u}(s)=\tfrac12$, $v_{\pi_w}(s)=v_{\pi_d}(s)=1$; luật A $\tfrac23$, luật B $\tfrac14$ | "giá trị của thế cờ này là $\tfrac12$" khi không nêu chính sách (ghi chú diễn giả `-07`) | AlphaGo, DQN (`L01-4-13`) |
| Mô hình, lập kế hoạch | `L01-4-10` định nghĩa, `-11` ba vai trò, `-12` lập kế hoạch, `-12b` khi mô hình sai, `-13` có mô hình và phi mô hình | mô hình O chọn đều: chọn ô 9 | mô hình "O đánh ô nhỏ nhất": chọn ô 1, kỳ vọng thật $\tfrac23$ | AlphaGo có mô hình, DQN phi mô hình |
| Giả thuyết phần thưởng | `L01-6-01` phát biểu, `-02` khi hợp lý, `-03`, `-04` ví dụ tính tay của mạch, `-05` đặt sai, `-06`, `-06b` không hợp lý | ba mục tiêu của Sutton và Barto; mã hóa $r_l=0$ và $r_l=-1$ | mục tiêu có ngưỡng xác suất thua: cách trộn không xếp được | tám hệ thống ở `L01-5-02`, `L01-5-04`, `L01-5-01` |

Nhầm lẫn có nguồn làm phương án sai: "tác tử là cả thân robot" và "môi trường là phần tác tử chưa biết" (Sutton và Barto 2018, §3.1, tr. 50) ở `L01-2-12`; nhầm giá trị với mô hình và với chính sách (câu tự kiểm tra 3 của ghi chú §4) ở `L01-4-14`.

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề | Chức năng | Đầu vào | Đầu ra | Đóng góp vào câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---:|---:|
| 1. Mở đầu | `mo-dau` | bìa `L01-1-01` (`#/1/1`), không có trang tiêu đề mạch | khung NT11; bài toán ra quyết định tuần tự trên một ván Tic-tac-toe; vấn đề trung tâm | kỳ vọng, học có giám sát (tiên quyết, ở ghi chú diễn giả) | X chọn nhiều lần, O phản ứng, kết quả chỉ biết khi hết ván và qua kinh nghiệm | đặt câu hỏi | 5 | 8 |
| 2. Tác tử và Môi trường | `khai-niem` | `L01-2-00` (`#/2/1`) | tác tử, môi trường, vòng tương tác; trạng thái, quan sát, động lực, phân loại môi trường; phần thưởng và nhãn | một ván là chuỗi quyết định–phản ứng | dãy $O_t, A_t, R_{t+1}$ của một ván; phần thưởng đánh giá nước đã đi, nhãn chỉ nước đúng | tác tử, môi trường, động lực, tín hiệu học | 15 | 24 |
| 3. Phần thưởng và lợi tức | `khai-niem` | `L01-3-00` (`#/3/1`) | phần thưởng của một bước; phiên, phần thưởng trễ; lợi tức, hệ thức truy hồi; cận trên | $R_{t+1}$ trong vòng tương tác; hai ván cùng $R_1=0$ | $G_t=R_{t+1}+G_{t+1}$ tính lùi; $\lvert G_t\rvert\le LR_{\max}$ khi phiên bị chặn; lợi tức của nước 4 đổi theo từng ván | mục tiêu đo bằng lợi tức | 13 | 21 |
| 4. Chính sách, hàm giá trị và mô hình | `khai-niem` | `L01-4-00` (`#/4/1`) | chính sách ngẫu nhiên và tất định; hàm giá trị; mô hình, lập kế hoạch, mô hình sai | lợi tức của một ván là số ngẫu nhiên | $v_{\pi_u}(s)=\tfrac12$, $v_{\pi_w}(s)=1$; giá trị đổi theo luật ($\tfrac23$, $\tfrac14$); lập kế hoạch chọn ô 9, mô hình sai chọn ô 1 | chính sách, giá trị, mô hình | 16 | 27 |
| 5. Giả thuyết phần thưởng và ứng dụng của Học tăng cường | `khai-niem` | `L01-5-00` (`#/5/1`) | phát biểu giả thuyết; khi hợp lý; ví dụ đổi mã hóa; tám ứng dụng; đặt sai; không hợp lý; câu hỏi; bài tập; bài tổng hợp | mọi đại lượng tính dưới một phần thưởng đã chọn (mạch 3–4) | điều kiện để phần thưởng xếp chính sách như mục tiêu; ứng dụng mô tả bằng bốn thành phần; hai cách giả thuyết hỏng | điều kiện để cách mô tả đứng vững | 15 | 28 |
| 6. Tổng kết | `tong-ket` | `L01-7-00` (`#/6/1`) | câu trả lời, kết quả chính, câu hỏi tự kiểm tra, bảy phần của học phần, bài tập về nhà, tài liệu | mạch 1–5 | trả lời câu hỏi trung tâm kèm điều kiện; tình huống mở các phần của học phần | trả lời | 7 | 12 |
| **Cộng** | | | | | | | **71** | **120** |

71 trang ≤ trần 72 (NT-RL-15(a)); sáu mạch. Mã trang giữ theo lịch sử: mạch 5 dùng cả mã `L01-5-…` và `L01-6-…`, mạch 6 dùng `L01-7-…` và `L01-6-09` (NT-RL-15(g) không đòi đánh lại mã khi đổi mạch).

**Liên kết giữa các mạch (NT13).**

- **1 → 2.** Một ván là chuỗi quyết định–phản ứng; `L01-2-01` "Quyền quyết định" tách phần X quyết định khỏi phản hồi của O.
- **2 → 3.** `L01-2-05` cho dãy có $R_1=0$, $R_2=1$; `L01-2-08` cho thấy phần thưởng chỉ đánh giá nước đã đi. `L01-3-01` gắn phần thưởng với một bước và mã hóa thắng, hòa, thua.
- **3 → 4.** `L01-3-09` kết bằng "Lợi tức của nước 4 đổi theo từng ván, nên một ván chưa đủ để đánh giá nước này."; `L01-4-01` mở bằng việc chọn nước ở mọi thế cờ, `L01-4-05` lấy kỳ vọng của lợi tức.
- **4 → 5.** Mạch 4 đánh giá chính sách bằng $\mathbb E_\pi[G_0]$ dưới một phần thưởng đã cho; `L01-6-01` mở bằng "Mục tiêu thường nói bằng lời, còn tác tử chỉ nhận một số thực sau mỗi bước."
- **5 → 6.** Hai trường hợp hỏng và phiên không giới hạn để lại các tình huống mà "Bảy phần của học phần" gom thành bảy phần; `L01-7-01` gom câu trả lời có điều kiện.

## 3. Mục từng trang

Mỗi mục ghi: mã, tiêu đề và hash; dữ liệu markup và hình; mặt trang (tóm tắt, chữ nguyên văn ở deck); ý chính của ghi chú diễn giả; lý do tồn tại và nhu cầu; liên kết; mục tiêu; quyết định của lượt 2027-01-02/03 (`giữ | sửa | gộp | tách | thêm | bỏ`). Trang bỏ có mục riêng ghi "bỏ" và lý do.

### Mạch 1. Mở đầu

`#/1`, `data-mach="mo-dau"`, 5 trang, 8 phút. Không có trang tiêu đề mạch. Ghi chú `## 1.`

**Câu chuyện.** Một ván Tic-tac-toe là chuỗi quyết định–phản ứng: X chọn nước, O phản ứng, mỗi nước đổi lựa chọn về sau, hết ván mới biết thắng thua. Bài toán phân loại ảnh thì khác: chọn nhãn một lần, đáp án có ngay. X không biết cách O chơi, chỉ thu thập được các ván cũ, nên câu hỏi là bài toán như vậy được mô tả bằng những thành phần nào.

#### `L01-1-01` Giới thiệu Học tăng cường (bìa, `#/1/1`)
- **Dữ liệu:** `data-buoc="bia"`; không hình.
- **Mặt trang:** h3 "Học tăng cường và lập kế hoạch · Bài 01"; h1 "Giới thiệu Học tăng cường"; tên trường; "Năm học 2026–2027, học kỳ 1".
- **Ghi chú diễn giả:** bài không có thuật toán; câu trả lời dựng trên Tic-tac-toe và robot dọn dãy bốn ô; tác tử gửi hành động, môi trường trả quan sát và phần thưởng; mục tiêu là kỳ vọng của tổng phần thưởng dưới một chính sách; mô hình có hoặc không; câu trả lời đứng vững khi chấp nhận giả thuyết phần thưởng.
- **Lý do:** khung NT11, NT-RL-8 (bìa không luận điểm). **Liên kết:** → mục tiêu. **Mục tiêu:** khung.
- **Quyết định:** giữ.

#### `L01-1-02` Tiên quyết và quy ước (bỏ)
- **Quyết định:** bỏ (tác giả 2027-01-02: "quá đột ngột, không cần thiết"; NT-RL-21). Quy ước số ô sang ghi chú diễn giả `L01-1-06`, chỉ số thời gian sang ghi chú diễn giả `L01-2-04`, nhắc lại kỳ vọng sang ghi chú diễn giả `L01-4-06`.

#### `L01-1-03` Mục tiêu học tập (`#/1/2`)
- **Dữ liệu:** `data-buoc="muc-tieu"`; không hình.
- **Mặt trang:** "Sau bài này, sinh viên nắm được các khái niệm sau:" và sáu mục M1–M6 (mục 1.2).
- **Ghi chú diễn giả:** mạch 2 cho tác tử, môi trường và động lực; mạch 3 cho phần thưởng và lợi tức; mạch 4 cho chính sách, hàm giá trị và mô hình; mạch 5 phát biểu giả thuyết và mô tả ứng dụng; phép tính được luyện ở trang ví dụ và bài tập.
- **Lý do:** NT-RL-13, NT-RL-22. **Liên kết:** ← bìa; → nội dung. **Mục tiêu:** khung.
- **Quyết định:** sửa và gộp `L01-1-04` vào (tác giả 2027-01-02: một trang, "chỉ nói về việc nắm được các khái niệm sau"); thêm mục đầu "Bài toán ra quyết định tuần tự" (2027-01-03); "Luật của môi trường (động lực)" thêm "và mô hình của tác tử", "Giả thuyết phần thưởng" thêm "và ứng dụng của Học tăng cường" (tác giả 2027-01-03).

#### `L01-1-04` Mục tiêu học tập, trang 2 (bỏ)
- **Quyết định:** bỏ, gộp vào `L01-1-03` (tác giả 2027-01-02).

#### `L01-1-05` Nội dung (`#/1/3`)
- **Dữ liệu:** `data-buoc="noi-dung"`; hình `noi-dung-deck.svg` (năm khối 2–6, hàng trên ba khối, hàng dưới hai, tên khớp trang tiêu đề mạch và `#/N`, dòng việc của mạch dưới mỗi tên).
- **Mặt trang:** chỉ hình.
- **Ghi chú diễn giả:** mạch 2–4 giới thiệu tám khái niệm theo cùng thứ tự (tình huống, định nghĩa, ví dụ, trường hợp so sánh, tính chất); mạch 5 xét khi nào mục tiêu viết được thành phần thưởng rồi đặt khái niệm vào hệ thống thật; mạch 6 tổng kết và nối với các phần của học phần.
- **Lý do:** khung NT11; sơ đồ thay danh sách (NT30). **Liên kết:** ← mục tiêu; → một ván Tic-tac-toe. **Mục tiêu:** khung.
- **Quyết định:** sửa hình theo sáu mạch mới và tên mạch 5 "Giả thuyết phần thưởng và ứng dụng của Học tăng cường" (2027-01-03). `deck_lint` báo `STRUCT` ("Nội dung" có 0 mục) vì danh sách nằm trong hình; chấp nhận.

#### `L01-1-06` Một ván Tic-tac-toe (`#/1/4`)
- **Dữ liệu:** `data-buoc="bai-toan"`; hình `the-co-p-tuan-tu-deck-base.svg` + `-l1`, `-l2`, `-l3` (hiện dần cùng danh sách), `phan-loai-anh-so-sanh-deck.svg` (khung so sánh).
- **Mặt trang:** "Bài toán ra quyết định tuần tự" rồi bốn mục hiện dần: "Một ván là chuỗi quyết định–phản ứng.", "X chọn nước, O phản ứng.", "Mỗi nước đổi lựa chọn về sau.", "Hết ván mới biết thắng thua."; dòng "So sánh với bài toán phân loại ảnh" trên hình so sánh.
- **Ghi chú diễn giả:** Ví dụ 01.1: sau X 4, O 9 thì O thắng đường 7–8–9, O 1 thì X 6 thắng đường 4–5–6; tên gọi bài toán quyết định tuần tự (sequential decision problem); phân loại ảnh chọn nhãn một lần, đáp án có ngay, nhãn không đổi ảnh sau; xác suất thắng $\tfrac23,\tfrac13,\tfrac23,1$ sau nước 1, 4, 6, 9 (Nhận xét 01.1); ô đánh số 1–9 theo hàng.
- **Lý do:** bước bài toán và ví dụ (GC-RL-20); đối chứng phân loại ảnh thay phi ví dụ chữ (tác giả). **Liên kết:** ← nội dung; → vấn đề trung tâm. **Mục tiêu:** M1.
- **Quyết định:** sửa (tác giả 2027-01-02/03: tiêu đề "Một ván Tic-tac-toe", "Bài toán ra quyết định tuần tự" thành dòng dẫn trước danh sách, bốn mục theo lời tác giả, bỏ hộp phi ví dụ, hình so sánh với phân loại ảnh, nhãn "thế cờ" thay "thế cờ p").

#### `L01-1-07` Vấn đề trung tâm (`#/1/5`)
- **Dữ liệu:** `data-buoc="van-de"`; hình `kinh-nghiem-p-deck.svg` (thế cờ, "X không biết cách O chơi", "nhưng có thể thu thập các ván cũ với O", mũi tên "kinh nghiệm").
- **Mặt trang:** "Bài toán: đưa ra chuỗi quyết định tuần tự nhưng chỉ biết kết quả qua kinh nghiệm."; hộp "Câu hỏi: Bài toán ra quyết định tuần tự được mô tả bằng những thành phần nào?"
- **Ghi chú diễn giả (câu trả lời từng mạch, NT11):** mạch 2 tách tác tử khỏi môi trường, phần thưởng đánh giá còn nhãn chỉ dẫn; mạch 3 đo mục tiêu bằng lợi tức; mạch 4 thêm chính sách, giá trị và mô hình; mạch 5 cho điều kiện của giả thuyết phần thưởng và các hệ thống thật.
- **Lý do:** NT11, TB19–TB20. **Liên kết:** ← một ván Tic-tac-toe; → tiêu đề mạch 2. **Mục tiêu:** M1.
- **Quyết định:** sửa (tác giả 2027-01-02: hình ra giữa, nhãn hình, dòng "Bài toán:", câu hỏi; B8 ngày 2027-01-03 "… được mô tả bằng những thành phần nào?").

### Mạch 2. Tác tử và Môi trường

`#/2`, `data-mach="khai-niem"`, 15 trang, 24 phút. Ghi chú `## 2. Tác tử, môi trường và tín hiệu học`.

**Câu chuyện.** Kết quả của một ván phụ thuộc quyết định của X và phản hồi của O; X chỉ kiểm soát phần quyết định của mình, nên X là tác tử, còn O và bàn cờ thuộc môi trường. Môi trường trả quan sát mới và phần thưởng theo luật của nó; ván X 4, O 1, X 6 cho dãy $(p,4,0)$, $(q,6,1)$. Trạng thái là toàn bộ thông tin của môi trường; động lực chuyển trạng thái và sinh phần thưởng; robot dọn dãy bốn ô quan sát một phần. Phần thưởng chỉ đánh giá nước X đã đi, còn nhãn chỉ nước đúng; hai tín hiệu ấy tách Học tăng cường khỏi học có giám sát.

**Cụm khái niệm.** Tác tử: `L01-2-01` (tình huống) → `-02` (định nghĩa, bảng ký hiệu) → `-03` (ranh giới, nhận dạng). Môi trường: `-04` (mô tả, vòng tương tác) → `-05` (ví dụ tính tay của mạch, NT23). Trạng thái và động lực: `-06` → `-06b` (quan sát đầy đủ, một phần) → `-07` (phân loại). Tín hiệu học: `-08` (tình huống: phần thưởng và nhãn) → `-09` (mô tả ba dạng học) → `-10` (so sánh). Liên hệ thực tế `-11`, câu hỏi `-12`, bài tập `-13`. Từ ví dụ sang công thức: hai hàng bảng của `-05` là hai bộ ba của dãy $O_0, A_0, R_1, O_1, A_1, R_2$ ở `-04`.

#### `L01-2-00` Tác tử và Môi trường (điểm vào mạch 2, `#/2/1`)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-2"`.
- **Mặt trang:** `span.strand-number` "2."; h2 "Tác tử và Môi trường"; cụm khóa "quan hệ tác tử – môi trường" · "trạng thái và quan sát" · "phần thưởng và nhãn".
- **Ghi chú diễn giả:** thừa hưởng thế cờ có bốn nước, kết quả tùy O; việc của mạch là tách phần X điều khiển được, ghi một ván thành dãy tương tác, xét khi nào trạng thái khác quan sát và vì sao phần thưởng chỉ đánh giá nước đã chọn.
- **Lý do:** NT-RL-18. **Liên kết:** ← vấn đề trung tâm; → quyền quyết định. **Mục tiêu:** khung.
- **Quyết định:** sửa (tác giả 2027-01-02: tên mạch, ba khóa nguyên văn).

#### `L01-2-01` Quyền quyết định (`#/2/2`)
- **Dữ liệu:** `data-buoc="bai-toan"`; hình `vong-tuong-tac-don-deck-base.svg` + `-l1` (X đi ô 4) + `-l1-phan-hoi` (O đáp ô 1).
- **Mặt trang:** "Nhận xét." và hai mục: "Kết quả của một ván phụ thuộc vào quyết định của X và phản hồi của O.", "X chỉ kiểm soát phần quyết định của mình."
- **Ghi chú diễn giả:** X chọn một ô trong $\{1,4,6,9\}$, không ai quyết định thay; X chỉ thấy nước của O sau khi đã đi; khối tác tử được tô vì các mạch sau đặt vào đó chính sách, giá trị và mô hình.
- **Lý do:** tình huống mở cụm tác tử (NT-RL-27). **Liên kết:** ← tiêu đề mạch; → định nghĩa tác tử. **Mục tiêu:** M2.
- **Quyết định:** sửa (tác giả 2027-01-02: tiêu đề "Quyền quyết định", văn phong học thuật, câu mô tả chuyển vào hình thành lớp phản hồi của O).

#### `L01-2-02` Tác tử (`#/2/3`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; không hình.
- **Mặt trang:** "Định nghĩa. Tác tử (agent) là bên ra quyết định: tại mỗi bước $t=0,1,2,\dots$, tác tử nhận quan sát (observation) $O_t$ rồi chọn một hành động (action) hợp lệ $A_t$."; "Tác tử chỉ gồm phần điều khiển được."; bảng `Ký hiệu | Ở Tic-tac-toe` ($t$, $O_t$, $A_t$).
- **Ghi chú diễn giả:** quy tắc chọn ô là chính sách; O và bàn cờ thuộc môi trường vì X chỉ đổi bàn cờ qua nước đi; $\mathcal A(s)$ viết khi có trạng thái.
- **Lý do:** định nghĩa hình thức của tác tử (NT-RL-27 c). **Liên kết:** ← quyền quyết định; → ranh giới. **Mục tiêu:** M2.
- **Quyết định:** sửa (tác giả 2027-01-02 chọn phương án A: định nghĩa có ký hiệu và bảng Tic-tac-toe).

#### `L01-2-03` Ranh giới giữa tác tử và môi trường (`#/2/4`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `robot-than-deck.svg`.
- **Mặt trang:** bảng `Tác tử | Môi trường | Lý do`: "người chơi X | người chơi O, bàn cờ | X không chọn nước thay O"; "chương trình robot | bánh xe, cảm biến | chương trình chỉ ra lệnh".
- **Ghi chú diễn giả:** bánh xe và cảm biến thuộc môi trường dù nằm trong thân robot; ranh giới là giới hạn của quyền điều khiển (Sutton và Barto 2018, §3.1, tr. 50); O học thì là một tác tử khác, với X vẫn thuộc môi trường.
- **Lý do:** nhận dạng của cụm tác tử. **Liên kết:** ← tác tử; → môi trường. **Mục tiêu:** M2.
- **Quyết định:** sửa (tác giả 2027-01-02: tiêu đề, hàng đầu bảng gọi tên đối tượng như hàng robot).

#### `L01-2-04` Môi trường và vòng tương tác (`#/2/5`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `vong-tuong-tac-don-deck-base.svg` + `-l2` + ba nhịp `-t1`, `-t2`, `-t3` (mũi tên và nhãn $O_{t+1}$ cùng màu với $R_{t+1}$, khối tác tử thu nhỏ có chữ X).
- **Mặt trang:** "Môi trường (environment) là mọi thứ nằm ngoài tác tử."; (hiện cùng `-t3`) "Sau mỗi hành động $A_t$, môi trường trả về theo luật của nó quan sát mới $O_{t+1}$ và một số thực $\tA{R_{t+1}}$, gọi là phần thưởng (reward)."; (hiện sau) dãy $O_0, A_0, R_1, O_1, A_1, R_2, \dots$ và "Quá trình này gọi là vòng tương tác (interaction loop) giữa tác tử và môi trường."
- **Ghi chú diễn giả:** môi trường gồm bàn cờ, luật, O; $R_{t+1}=1$ khi X vừa thắng; dãy có thể dừng ở bước $T$; $S_t$ ở trong môi trường; quy ước chỉ số thời gian (chuyển từ trang tiên quyết đã bỏ).
- **Lý do:** mô tả môi trường và vòng tương tác; phần thưởng xuất hiện ở đây để vòng đủ thành phần (tác giả chọn phương án A). **Liên kết:** ← ranh giới; → dãy tương tác của một ván. **Mục tiêu:** M2, M4.
- **Quyết định:** sửa (tác giả 2027-01-02: thêm phần thưởng vào câu môi trường, tách hai câu, thứ tự hiện, màu $O_{t+1}$, hình lên cao; 2027-01-03 bỏ nhãn "Định nghĩa.", NT-RL-27 c).

#### `L01-2-05` Ví dụ: dãy tương tác của một ván (`#/2/6`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `day-tuong-tac-p-q-deck-base.svg` + `-l1`, `-l2`.
- **Mặt trang:** "Phần thưởng bằng $\tA{1}$ khi X vừa thắng và bằng $\tA{0}$ trong mọi trường hợp khác."; bảng `t | O_t | A_t | R_{t+1}` hai hàng $(0, p, 4, 0)$, $(1, q, 6, 1)$ hiện theo hai mũi tên; "Ván kết thúc sau $\tA{R_2}$, nên dãy tương tác dừng ở đó."
- **Ghi chú diễn giả:** thế cờ $q$ là $p$ sau X 4, O 1; nước O 1 nằm trong phản hồi giữa bước 0 và bước 1; $H_1=(p,4,0,q)$ (Định nghĩa 01.3); cuốn sổ X tự ghi không thuộc môi trường.
- **Lý do:** ví dụ tính tay của mạch (NT23). **Liên kết:** ← vòng tương tác; → trạng thái và quan sát. **Mục tiêu:** M2.
- **Quyết định:** sửa (tác giả 2027-01-02 chọn phương án A: tiêu đề, câu phần thưởng đầy đủ, bảng thay hai công thức ngoặc dưới).

#### `L01-2-06` Trạng thái và quan sát (`#/2/7`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `trang-thai-quan-sat-deck-base.svg` + `-l1`, `-l2` (tác tử trên, môi trường dưới, phần trạng thái tác tử nhận viền đứt; lớp 1 $A_t$, "động lực", $S_{t+1}$, $R_{t+1}$; lớp 2 $O_{t+1}$ và $R_{t+1}$ về tác tử).
- **Mặt trang:** "Trạng thái (state) $S_t$ là toàn bộ thông tin của môi trường tại bước $t$."; "Quan sát $O_t$ là phần thông tin về trạng thái mà tác tử nhận được."; (hiện dần) "Sau hành động $A_t$, môi trường chuyển trạng thái sang $S_{t+1}$ và tạo phần thưởng $\tA{R_{t+1}}$.", "Luật chuyển trạng thái và sinh phần thưởng được gọi là động lực (dynamics).", "Tác tử chỉ quan sát được $O_{t+1}$ và $\tA{R_{t+1}}$."
- **Ghi chú diễn giả:** biết $S_t$, $A_t$ thì xác định được phân phối của $R_{t+1}$, $S_{t+1}$; động lực có thể ngẫu nhiên như nước đáp của O; ở Tic-tac-toe trạng thái là thế cờ đến lượt X đi.
- **Lý do:** định nghĩa trạng thái, quan sát và tên "động lực" (tác giả). **Liên kết:** ← dãy tương tác; → quan sát đầy đủ và một phần. **Mục tiêu:** M2, M4.
- **Quyết định:** sửa và tách (tác giả 2027-01-03: ba câu không nhãn "Định nghĩa.", câu động lực; trang tràn nên điều phối viên tách phần quan sát đầy đủ, một phần sang `L01-2-06b`; hình trạng thái–quan sát theo B2).

#### `L01-2-06b` Quan sát đầy đủ và quan sát một phần (`#/2/8`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `robot-four-cells-deck-ban-co.svg`, `robot-four-cells-deck-robot.svg` (hiện dần).
- **Mặt trang:** "Khi $O_t=S_t$ ở mọi bước, tác tử quan sát đầy đủ (fully observable)."; (hiện dần) "Ô 1, 2, 3 cho cùng quan sát dù khác trạng thái, nên robot quan sát một phần (partially observable)."
- **Ghi chú diễn giả:** robot dọn dãy bốn ô (Ví dụ 01.2): ô 1 xuất phát, rác ở ô 4, cảm biến chỉ báo sạch hay bẩn; $L=4$ nên trạng thái là (vị trí, tình trạng ô 4, số lệnh đã dùng), $S_0=(1,\text{còn rác},0)$.
- **Lý do:** phân loại theo quan sát, với môi trường thứ hai (ví dụ chung không có quan sát một phần). **Liên kết:** ← trạng thái và quan sát; → phân loại môi trường. **Mục tiêu:** M2, M4.
- **Quyết định:** thêm (tách từ `L01-2-06`, 2027-01-03).

#### `L01-2-07` Phân loại môi trường (`#/2/9`)
- **Dữ liệu:** `data-buoc="vi-du"`; không hình (bảng HTML 2×2, bốn ô hiện lần lượt).
- **Mặt trang:** "Ký hiệu:" hai mục ("$f$, $h$ là các hàm, $P$, $Q$ là các phân phối xác suất.", "$h$ và $Q$ có thể cho cùng quan sát ở hai trạng thái khác nhau."); bảng hàng quan sát đầy đủ, một phần × cột luật tất định, ngẫu nhiên: $O_t=S_t$ hay $O_t=h(S_t)$, $O_t\sim Q(\cdot\mid S_t)$; $(S_{t+1},R_{t+1})=f(S_t,A_t)$ hay $\sim P(\cdot\mid S_t,A_t)$.
- **Ghi chú diễn giả:** một ví dụ cho mỗi ô (robot thấy cả dãy; Tic-tac-toe O chọn đều; robot thấy ô đang đứng; robot trượt); luật ngẫu nhiên thì một ván chưa đủ để đánh giá nước; hai trạng thái cùng quan sát thì tác tử phải dùng lịch sử.
- **Lý do:** phân loại hình thức của môi trường theo hai trục (tác giả). **Liên kết:** ← quan sát một phần; → phần thưởng và nhãn. **Mục tiêu:** M4.
- **Quyết định:** sửa (tác giả 2027-01-03: tiêu đề, bảng hình thức hóa thay hình lưới, ô hiện dần, ví dụ vào ghi chú diễn giả, thêm $O_t\sim Q(\cdot\mid S_t)$).

#### `L01-2-08` Phần thưởng và nhãn (`#/2/10`)
- **Dữ liệu:** `data-buoc="bai-toan"`; hình `nhan-thuong-p-deck-nhan.svg`, `nhan-thuong-p-deck-thuong.svg` (hiện dần; mũi tên "X đi ô 4").
- **Mặt trang:** "Nhận xét." và hai mục: "Nhãn chỉ ra nước đúng ở thế cờ, bất kể X đã đi nước nào."; (hiện dần) "Phần thưởng chỉ đánh giá nước X đã đi, không so sánh với các nước khác."
- **Ghi chú diễn giả:** $R_1=0$ sau nước 4 không nói ô 9 tốt hơn; nước 1 cũng nhận $R_1=0$ trong ván thua; phản hồi đánh giá và phản hồi chỉ dẫn (Sutton và Barto 2018, Ch. 2, tr. 25); thử và sai.
- **Lý do:** tình huống mở cụm tín hiệu học. **Liên kết:** ← phân loại môi trường; → tín hiệu học. **Mục tiêu:** M3.
- **Quyết định:** sửa (tác giả 2027-01-03: ví dụ bằng nước của X, bỏ tên "thế cờ p"; điều phối viên rút nhận xét 2 một dòng).

#### `L01-2-09` Tín hiệu học (`#/2/11`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `learning-signals-deck-nhom.svg` (hiện dần).
- **Mặt trang:** "Tín hiệu học là điều người học được cho biết về đầu ra hay hành động của mình."; (hiện dần) "Học có giám sát, học không giám sát và Học tăng cường khác nhau ở tín hiệu học."
- **Ghi chú diễn giả:** ba dạng học (Định nghĩa 01.5) với tên tiếng Anh; tập ván của kiện tướng là tập nhãn khi X bắt chước; kết quả ván của kiện tướng không là phần thưởng cho hành động của X.
- **Lý do:** mô tả ba dạng tín hiệu (không nhãn "Định nghĩa." vì là mô tả, NT-RL-27 c). **Liên kết:** ← phần thưởng và nhãn; → so sánh. **Mục tiêu:** M3.
- **Quyết định:** sửa (lượt tự động mạch 2, tác giả duyệt; câu viết lại để hết `NOTECOPY`).

#### `L01-2-10` So sánh: Học tăng cường và học có giám sát (`#/2/12`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `cay-khong-gap-q-deck.svg` (hiện cùng hàng "quan hệ giữa các mẫu").
- **Mặt trang:** bảng `| Học có giám sát | Học tăng cường` bốn hàng: tín hiệu học (nhãn, phần thưởng); thời điểm phản hồi (ngay với mỗi mẫu, có thể trễ tới cuối ván); quan hệ giữa các mẫu (cặp độc lập, cặp $(O_t,A_t)$ phụ thuộc vào cặp trước); dữ liệu về sau (cho trước, do hành động quyết định); dòng kết (hiện cuối) "Vì phần thưởng có thể đến trễ, đánh giá một nước phải xét mọi phần thưởng từ sau nước đó tới hết ván."
- **Ghi chú diễn giả:** $R_2=1$ chỉ đến ở bước thứ hai; X luôn đi ô 1 thì không bao giờ gặp $q$; các cặp không độc lập cùng phân phối; thiếu nhãn chưa làm bài toán thành học không giám sát.
- **Lý do:** tính chất của cụm tín hiệu học, bảng so sánh (NT30). **Liên kết:** ← tín hiệu học; → ba hệ thống. **Mục tiêu:** M3.
- **Quyết định:** sửa (tác giả 2027-01-03: hình cây hiện cùng hàng thứ 3, câu trễ giữ cuối trang như câu tổng kết, bỏ "sau" trong ô).

#### `L01-2-11` Ba hệ thống Học tăng cường (`#/2/13`)
- **Dữ liệu:** `data-buoc="ung-dung"`; không hình.
- **Mặt trang:** dòng nguồn "Ouyang và cộng sự (2022), Tesauro (1995), Silver và cộng sự (2016)."; bảng `Hệ thống | Tác tử | Môi trường | Tín hiệu học` cho InstructGPT, TD-Gammon, AlphaGo.
- **Ghi chú diễn giả:** bộ chấm cố định thuộc môi trường; xúc xắc và đối thủ làm luật ngẫu nhiên; InstructGPT và AlphaGo học có giám sát trước rồi mới học tăng cường.
- **Lý do:** bảng liên hệ thực tế của mạch (NT-RL-19). **Liên kết:** ← so sánh; → câu hỏi. **Mục tiêu:** M2, M3, M6.
- **Quyết định:** sửa (lượt tự động mạch 2: tiêu đề, cột tín hiệu học).

#### `L01-2-12` Câu hỏi: ranh giới giữa tác tử và môi trường (`#/2/14`)
- **Dữ liệu:** `data-buoc="cau-hoi"`; hình `robot-cau-hoi-deck.svg`.
- **Mặt trang:** "Với robot dọn dãy bốn ô, câu nào đúng?"; ba phương án a "Cảm biến thuộc tác tử.", b "Luật dịch chuyển thuộc tác tử.", c "Cảm biến và luật dịch chuyển thuộc môi trường."; "Lời giải: phương án c, vì tác tử chỉ gồm phần chương trình điều khiển được." và hai lý do.
- **Ghi chú diễn giả:** hai phương án sai là hai nhầm lẫn của Sutton và Barto (2018, §3.1, tr. 50); bản luật tác tử giữ để tính trước là một mô hình, luật thật vẫn ở môi trường.
- **Lý do:** "Câu hỏi:" của mạch (NT33) trên nhầm lẫn có nguồn. **Liên kết:** ← ba hệ thống; → bài tập. **Mục tiêu:** M2.
- **Quyết định:** sửa (tác giả 2027-01-03: bỏ nhãn "Câu hỏi" con vì tiêu đề đã có; hai phương án b, c theo lời tác giả).

#### `L01-2-13` Bài tập: nhận dạng tín hiệu học (`#/2/15`)
- **Dữ liệu:** `data-buoc="bai-tap"`; không hình.
- **Mặt trang:** "Xếp mỗi tình huống vào một trong ba dạng học và nêu tín hiệu học." và bốn câu (ảnh có nhãn; ảnh không nhãn; X chơi với đối thủ chưa biết, nhận 1 khi vừa thắng; sinh viên chỉ biết điểm tổng kết cuối kỳ).
- **Ghi chú diễn giả:** Bài tập 01.2 của ghi chú; gợi ý hỏi dữ liệu có sẵn hay do người học sinh ra; câu (d) là Học tăng cường.
- **Lý do:** trang bài tập của mạch (NT-RL-14 b10); `exercises.md` không có bài ở mạch này. **Liên kết:** ← câu hỏi; → tiêu đề mạch 3. **Mục tiêu:** M1, M3.
- **Quyết định:** sửa (lượt tự động mạch 2; giữ "vừa", "chơi với").

### Mạch 3. Phần thưởng và lợi tức

`#/3`, `data-mach="khai-niem"`, 13 trang, 21 phút. Ghi chú `## 3.`, mục 3.1–3.2 (mục 3.3, Định nghĩa 01.10, không có trang riêng).

**Câu chuyện.** Một bước đưa $S_t$ qua $A_t$ tới $S_{t+1}$, và phần thưởng $R_{t+1}$ đánh giá bước đó; ở Tic-tac-toe, mục tiêu thắng ván ghi thành phần thưởng của từng bước. Phần thưởng là số thực, gắn với một bước, do bài toán quy định; người đặt bài toán có thể định hình phần thưởng. Một ván là một phiên; hai ván cùng $R_1=0$ nhưng nước 4 góp phần vào thắng ở bước cuối, nên phần thưởng bị trễ. Lợi tức cộng mọi phần thưởng sau bước $t$ và phân biệt được hai ván; hệ thức truy hồi tính lùi lợi tức, cận trên cần phiên bị chặn, và phiên không giới hạn làm mất cận. Lợi tức của nước 4 đổi theo từng ván, nên một ván chưa đủ để đánh giá nước.

**Cụm khái niệm.** Phần thưởng: `L01-3-01` (tình huống, bảng mã hóa) → `-02` (tính chất) → `-03` (nhận dạng). Phiên và phần thưởng trễ: `-04`. Lợi tức: `-05` (định nghĩa, công thức có nhãn (1), (2)) → `-06` (câu hỏi của mạch) → `-07` (hệ thức truy hồi, chứng minh) → `-07b` (ví dụ tính tay của mạch, NT23) → `-08` (cận trên) → `-08b` (phiên không giới hạn). Liên hệ thực tế `-09`, bài tập `-10`. Từ ví dụ sang công thức: hai ván cùng $R_1=0$ ở `-04` thành dòng thế số $G_0=0+1=1$, $G_0=0$ ở `-05`; bảng của `-07b` là hệ thức của `-07` áp từng hàng.

#### `L01-3-00` Phần thưởng và lợi tức (điểm vào mạch 3, `#/3/1`)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-3"`.
- **Mặt trang:** "3."; h2 "Phần thưởng và lợi tức"; cụm khóa "phần thưởng của một bước" · "phiên và phần thưởng trễ" · "lợi tức và hệ thức truy hồi" · "cận trên của lợi tức".
- **Ghi chú diễn giả:** thừa hưởng vòng tương tác và $R_{t+1}$; việc của mạch là nói phần thưởng là số thế nào rồi dựng lợi tức cho phần còn lại của phiên; đầu ra: hệ thức truy hồi, cận trên, lợi tức của cùng một nước đổi theo ván.
- **Lý do:** NT-RL-18. **Liên kết:** ← bài tập mạch 2; → phần thưởng của một bước. **Mục tiêu:** khung.
- **Quyết định:** sửa (lượt tự động mạch 3; VP-RL-12 "phiên", "bước"; "cận trên" theo tác giả).

#### `L01-3-01` Phần thưởng của một bước (`#/3/2`)
- **Dữ liệu:** `data-buoc="bai-toan"`; hình `vong-tuong-tac-don-deck-base-dai.svg` + `-l3` (mũi tên phần thưởng tô).
- **Mặt trang:** "Bước từ $t$ sang $t+1$ đưa trạng thái $S_t$, qua hành động $A_t$, tới trạng thái $S_{t+1}$."; (hiện dần) "Phần thưởng $\tA{R_{t+1}}$ đánh giá bước đó, nên mang chỉ số $t+1$."; "Ở Tic-tac-toe, mục tiêu thắng ván được ghi thành phần thưởng của từng bước."; bảng `Sau bước | Phần thưởng` (X thắng 1; hòa 0; X thua 0; chưa hết ván 0).
- **Ghi chú diễn giả:** bước là một lần chuyển trạng thái; ở Tic-tac-toe một bước gồm nước của X và nước trả lời của O; mã hóa $(1,0,0)$.
- **Lý do:** tình huống mở cụm phần thưởng. **Liên kết:** ← tiêu đề mạch; → tính chất. **Mục tiêu:** M3.
- **Quyết định:** sửa (lượt tự động mạch 3; tác giả: không ghi "(transition)" trên trang; hình đổi "chuyển" thành "bước").

#### `L01-3-02` Tính chất của phần thưởng (`#/3/3`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; không hình.
- **Mặt trang:** "Phần thưởng $\tA{R_{t+1}}$ sau hành động $A_t$ có ba tính chất:" (là một số thực, có thể âm, dương hoặc bằng $0$; gắn với đúng một bước; do bài toán quy định, tác tử không đổi được); "Định hình phần thưởng (reward shaping):" hai mục ("Người đặt bài toán có thể thưởng/phạt thêm cho bước tiến gần/xa đích.", "Phần thưởng mới có thể thay đổi hành vi tốt nhất."); (hiện dần) "Giả thiết: có hằng số $R_{\max}$ với $\lvert \tA{R_t}\rvert\le R_{\max}$ ở mọi bước; ở Tic-tac-toe, $R_{\max}=1$."
- **Ghi chú diễn giả:** phần thưởng thuộc môi trường kể cả khi người thiết kế chọn cách tính; robot được thưởng thêm $+0{,}1$ khi tiến về rác; cờ vua thưởng ăn quân có thể làm tác tử thua ván.
- **Lý do:** tính chất của cụm phần thưởng; định hình phần thưởng theo yêu cầu tác giả. **Liên kết:** ← phần thưởng của một bước; → nhận dạng. **Mục tiêu:** M3.
- **Quyết định:** sửa (tác giả 2027-01-03: tính chất 1, đoạn định hình phần thưởng viết tay, $\lvert R_t\rvert$, bỏ "mà môi trường trả về").

#### `L01-3-03` Nhận dạng phần thưởng (`#/3/4`)
- **Dữ liệu:** `data-buoc="vi-du"`; không hình.
- **Mặt trang:** "Robot dọn dãy bốn ô được cộng $1$ khi hút được rác và bị trừ $0{,}1$ mỗi lần di chuyển."; bảng `Tín hiệu | Phần thưởng? | Lý do`: robot bị trừ 0,1 mỗi lần di chuyển (có, có thể âm); câu "nước đúng là ô 9" (không, không phải một số); điểm cả ván (không, không gắn với một bước); X tự cộng điểm cho mình (không, do tác tử tự đặt).
- **Ghi chú diễn giả:** phần thưởng của robot là $-c$, $0$ hoặc $+1$ với $c=0{,}1$; điểm cả ván phải gán vào một bước như mã hóa $(1,0,0)$; người thiết kế đặt con số thì lại là phần thưởng.
- **Lý do:** nhận dạng của cụm phần thưởng (ví dụ và ba phi ví dụ, mỗi hàng vi phạm một tính chất). **Liên kết:** ← tính chất; → phiên và phần thưởng trễ. **Mục tiêu:** M3.
- **Quyết định:** sửa (tác giả 2027-01-03: hàng robot viết lại để không đọc nhầm "$-0$"; giữ hàng "X tự cộng điểm cho mình"; "điểm cả ván").

#### `L01-3-04` Phiên và phần thưởng trễ (`#/3/5`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `delayed-reward-deck-base.svg` + `-l1`, `-l2`, `-l2b` (mũi tên "nước 4 góp phần").
- **Mặt trang:** (hiện dần) "Định nghĩa. Phiên (episode) là dãy tương tác từ bước $0$ tới bước kết thúc $T$."; "Phần thưởng bị trễ (delayed reward) khi hậu quả của một nước chỉ hiện ở các bước sau."
- **Ghi chú diễn giả:** một ván là một phiên; ván thắng $T=2$, ván thua $T=1$; cắt phiên (truncation); câu hỏi gán công; quảng cáo một lần thì phần thưởng không trễ.
- **Lý do:** định nghĩa phiên (VP-RL-12) và tính chất phần thưởng trễ; tạo nhu cầu cho lợi tức. **Liên kết:** ← nhận dạng; → lợi tức. **Mục tiêu:** M3.
- **Quyết định:** sửa (lượt tự động mạch 3; lớp `-l2b` mới cùng bước hiện câu phần thưởng trễ).

#### `L01-3-05` Lợi tức (`#/3/6`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `delayed-reward-deck-l3.svg` (hiện dần).
- **Mặt trang:** "Định nghĩa. Lợi tức (return) từ bước $t$ là tổng mọi phần thưởng đến sau bước $t$:"; hiển thị $G_t=\underbrace{R_{t+1}}_{(1)}+\underbrace{R_{t+2}+\dots+R_T}_{(2)}$, $G_T=0$; chú giải "(1) phần thưởng ngay sau bước $t$ · (2) các phần thưởng còn lại tới bước $T$"; (hiện dần) "Trực quan. Hai ván cùng nhận $\tA{R_1}=0$, nhưng lợi tức $\tB{G_0}$ phân biệt ván thắng với ván thua."
- **Ghi chú diễn giả:** Định nghĩa 01.8, Ví dụ 01.4: ván thắng $G_0=0+1=1$, ván thua $G_0=0$; ở Tic-tac-toe $G_0=R_T$.
- **Lý do:** định nghĩa hình thức có nhãn số hạng (NT31, NT-RL-28). **Liên kết:** ← phiên và phần thưởng trễ; → câu hỏi. **Mục tiêu:** M3.
- **Quyết định:** sửa (lượt tự động mạch 3, NT-RL-28 a: phát biểu trước, dòng thế số sau).

#### `L01-3-06` Câu hỏi: lợi tức ở cuối phiên (`#/3/7`)
- **Dữ liệu:** `data-buoc="cau-hoi"`; hình `truc-loi-tuc-deck-base.svg` + `-l2`.
- **Mặt trang:** "Một ván thắng có $\tA{R_1}=0$, $\tA{R_2}=1$ và kết thúc ở bước 2. Tổng $\tA{R_1}+\tA{R_2}$ có phải lợi tức $\tB{G_2}$ không?"; (hiện dần) "Lời giải: không, vì sau bước 2 không còn phần thưởng nào, nên $\tB{G_2}=0$."
- **Ghi chú diễn giả:** $G_0=1$, $G_1=R_2=1$, $G_2=0$; tổng cộng dồn từ đầu phiên là $G_0-G_t$ (Bài tập 01.4).
- **Lý do:** "Câu hỏi:" của mạch (NT33), đặt ngay sau định nghĩa (tác giả: "vị trí đó rất tốt"). **Liên kết:** ← lợi tức; → hệ thức truy hồi. **Mục tiêu:** M3.
- **Quyết định:** sửa (lượt tự động mạch 3; hình bỏ nhãn "Ví dụ/Phi ví dụ").

#### `L01-3-07` Hệ thức truy hồi của lợi tức (`#/3/8`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; không hình.
- **Mặt trang:** "Mệnh đề. Với một phiên kết thúc tại bước $T$:"; hiển thị $G_t=\underbrace{R_{t+1}}_{(1)}+\underbrace{G_{t+1}}_{(2)}$, $0\le t<T$, $G_T=0$; chú giải (1), (2); (hiện dần) "Chứng minh. Tách số hạng đầu khỏi tổng định nghĩa lợi tức:" và dòng $G_t=R_{t+1}+\underbrace{R_{t+2}+\dots+R_T}_{G_{t+1}}$; "Nhận xét. Khi phiên đã kết thúc, hệ thức tính lùi được mọi lợi tức từ $\tB{G_T}=0$."
- **Ghi chú diễn giả:** Mệnh đề 01.9; trên ván thắng $G_2=0$, $G_1=1$, $G_0=1$; chỉ dùng được khi phiên đã kết thúc.
- **Lý do:** kết quả chính của mạch (bảng "Các kết quả chính", hàng 1); chứng minh một dòng (NT6). **Liên kết:** ← câu hỏi; → ví dụ tính lùi. **Mục tiêu:** M3.
- **Quyết định:** sửa (lượt tự động mạch 3; ví dụ tính tay tách sang `L01-3-07b`).

#### `L01-3-07b` Ví dụ: tính lùi lợi tức của robot (`#/3/9`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `robot-tinh-lui-deck-base.svg` + `-l1` … `-l4` (lớp $k$ cùng bước hiện với hàng $t=4-k$).
- **Mặt trang:** dữ kiện (robot từ ô 1 sang phải ba lần rồi hút rác ở ô 4, $T=4$; di chuyển $-0{,}1$, hút được rác $1$); bảng `t | R_{t+1} | G_t=R_{t+1}+G_{t+1}` từ $t=4$ về $t=0$: $0;\ 1;\ 0{,}9;\ 0{,}8;\ 0{,}7$; "Cộng trực tiếp theo định nghĩa cho cùng kết quả:" $G_0=3\cdot(-0{,}1)+1=0{,}7$.
- **Ghi chú diễn giả:** Ví dụ 01.5: $L=4$, $c=0{,}1$, dãy phần thưởng $(-0{,}1;-0{,}1;-0{,}1;1)$; $G_t$ giảm $0{,}1$ cho mỗi lần di chuyển còn phải làm.
- **Lý do:** ví dụ tính tay của mạch (NT23), tính được từng hàng. **Liên kết:** ← hệ thức truy hồi; → cận trên. **Mục tiêu:** M3.
- **Quyết định:** thêm (lượt tự động mạch 3; tác giả 2027-01-03 yêu cầu hình nhỏ mở dần theo hàng bảng).

#### `L01-3-08` Cận trên của lợi tức (`#/3/10`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `can-loi-tuc-deck.svg` (hiện dần).
- **Mặt trang:** "Giả thiết: mỗi phiên có $T\le L$ hành động và $\lvert \tA{R_k}\rvert\le R_{\max}$ ở mọi bước."; (hiện dần, cùng chuỗi bất đẳng thức $\lvert G_t\rvert\le\sum\lvert R_k\rvert\le(T-t)R_{\max}\le LR_{\max}$) "Chứng minh. Áp dụng bất đẳng thức tam giác, rồi đếm $T-t$ số hạng."; dòng thế số $\lvert G_0\rvert\le 2\cdot1\le 5\cdot1$ của ván cờ cạnh hình.
- **Ghi chú diễn giả:** phần thưởng có thể âm nên chặn độ lớn; từ bàn trống X đi nhiều nhất năm nước, $L=5$; robot $\lvert G_0\rvert\le4$, $G_0=0{,}7$.
- **Lý do:** kết quả chính (hàng 2 của "Các kết quả chính"). **Liên kết:** ← ví dụ tính lùi; → phiên không giới hạn. **Mục tiêu:** M3.
- **Quyết định:** sửa (tác giả 2027-01-03: "cận trên", giả thiết và chứng minh lên trên, ví dụ xuống dưới, chuỗi bất đẳng thức hiện cùng lời chứng minh).

#### `L01-3-08b` Phiên không giới hạn độ dài (`#/3/11`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `robot-di-mai-deck.svg`.
- **Mặt trang:** "Robot dọn dãy bốn ô bị kẹt ở mép trái và không bị giới hạn số lệnh."; "Mỗi lần di chuyển, robot bị trừ 0,1: $\tA{R_{t+1}=-0{,}1}$."; (hiện dần) "Khi phiên có thể kéo dài vô hạn, lợi tức có thể không hữu hạn."
- **Ghi chú diễn giả:** cận cần $L$ hữu hạn; phiên luôn dừng nhưng độ dài không bị chặn thì mỗi $G_t$ vẫn hữu hạn; phiên vô hạn cần định nghĩa lại lợi tức (Nhận xét 01.18, H1).
- **Lý do:** giới hạn của cận trên, mở câu hỏi cho phần I. **Liên kết:** ← cận trên; → so sánh. **Mục tiêu:** M3.
- **Quyết định:** thêm (tác giả 2027-01-03, B5: "tách phần robot đi mãi sang trang khác").

#### `L01-3-09` So sánh: phần thưởng và lợi tức (`#/3/12`)
- **Dữ liệu:** `data-buoc="ung-dung"`; hình `cung-nuoc-4-deck.svg` (hiện dần; X 4, "O chọn", ba nhánh).
- **Mặt trang:** dòng nguồn "Mnih và cộng sự (2015); Sutton và Barto (2018), §16."; bảng `Hệ thống | Phần thưởng | Lợi tức` (trò Atari; quảng cáo; robot $1-3\cdot0{,}1=0{,}7$); (hiện dần) "Lợi tức của nước 4 đổi theo từng ván, nên một ván chưa đủ để đánh giá nước này."
- **Ghi chú diễn giả:** DQN cắt phần thưởng theo dấu khi học, dùng điểm gốc khi đánh giá; lợi tức quảng cáo là tổng số lần bấm qua nhiều lần ghé; cùng nước 4 có ván $G_0=1$, có ván $G_0=0$.
- **Lý do:** bảng liên hệ thực tế của mạch; câu cuối là đầu ra trao mạch 4. **Liên kết:** ← phiên không giới hạn; → bài tập. **Mục tiêu:** M3, M6.
- **Quyết định:** sửa (lượt tự động mạch 3; "bấm = 1, không bấm = 0" theo B6; mũi tên hình sửa theo tác giả).

#### `L01-3-10` Bài tập: lợi tức trên dãy bốn ô có ghế (`#/3/13`)
- **Dữ liệu:** `data-buoc="bai-tap"`; không hình.
- **Mặt trang:** "Robot dọn dãy bốn ô không bị trừ khi di chuyển."; "Robot chỉ bị trừ $1$ khi va ghế và được cộng $1$ khi hút rác ở ô 4."; "Một phiên cho $(R_1,R_2,R_3,R_4)=(0,-1,0,1)$ và $T=4$."; hai câu (tính lùi $G_4,\dots,G_0$ rồi kiểm $G_0$; bước nào có lợi tức nhỏ hơn $R_4$, vì sao).
- **Ghi chú diễn giả:** Bài tập 01.3 của ghi chú; va ghế không cản robot; kết quả $G_0=G_1=0$, $G_2=G_3=1$.
- **Lý do:** trang bài tập của mạch (NT-RL-14 b10). **Liên kết:** ← so sánh; → tiêu đề mạch 4. **Mục tiêu:** M3.
- **Quyết định:** sửa (kiểm chính xác mạch 3: hai câu dữ kiện về chi phí).

### Mạch 4. Chính sách, hàm giá trị và mô hình

`#/4`, `data-mach="khai-niem"`, 16 trang, 27 phút. Ghi chú `## 4.`

**Câu chuyện.** Ở một thế cờ còn hai ô trống, X chọn giữa ô 6 để thắng ngay và ô 9 để chặn O; một quy tắc phải cho nước đi ở mọi thế cờ và có thể chọn ngẫu nhiên, nên chính sách là một phân phối trên hành động hợp lệ, và chính sách tất định là trường hợp con. Một ván chỉ cho lợi tức 1 hoặc 0; khi chính sách cố định, mọi nhánh có xác suất xác định, nên giá trị là kỳ vọng của lợi tức: $\tfrac12$ dưới $\pi_u$, $1$ dưới $\pi_w$ và $\pi_d$. Ở thế cờ bốn ô trống, giá trị của $\pi_w$ là $\tfrac23$ khi O chọn đều và $\tfrac14$ khi O thắng ngay hay chặn, nên muốn tính trước giá trị thì X cần biết luật của môi trường. Mô hình là dự báo của tác tử về động lực; lập kế hoạch bằng mô hình chọn ô 9 mà chưa đánh thử nước nào, còn mô hình sai làm X chọn ô 1. AlphaGo có mô hình, DQN phi mô hình.

**Cụm khái niệm.** Chính sách: `L01-4-01` (tình huống, bảng ba quy tắc) → `-02` (định nghĩa, bảng ký hiệu) → `-03` (nhận dạng) → `-04` (chính sách tất định). Hàm giá trị: `-05` (tình huống, cây hai tầng) → `-06` (định nghĩa, nhãn (1)–(3)) → `-07` (ví dụ tính tay của mạch, NT23) → `-09` (phụ thuộc luật). Mô hình: `-10` (định nghĩa) → `-11` (ba vai trò trong tác tử) → `-12` (lập kế hoạch) → `-12b` (khi mô hình sai) → `-13` (có mô hình và phi mô hình, liên hệ thực tế). Câu hỏi `-14`, bài tập `-15`. Từ ví dụ sang công thức: hai nhánh của cây `-05` thành dòng $v_\pi(s)=\pi(6\mid s)\cdot1+\pi(9\mid s)\cdot0$ ở `-07`; hàng A của bảng `-09` là bốn kỳ vọng của hình `-12`.

#### `L01-4-00` Chính sách, hàm giá trị và mô hình (điểm vào mạch 4, `#/4/1`)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-4"`.
- **Mặt trang:** "4."; h2 "Chính sách, hàm giá trị và mô hình"; cụm khóa "chính sách ngẫu nhiên và tất định" · "giá trị của chính sách" · "mô hình và lập kế hoạch".
- **Ghi chú diễn giả:** thừa hưởng lợi tức của một ván, cùng nước 4 cho $1$ hoặc $0$; việc của mạch: gọi tên quy tắc chọn nước, đánh giá thế cờ bằng kỳ vọng của lợi tức, xét bản dự báo luật của môi trường mà X cần.
- **Lý do:** NT-RL-18. **Liên kết:** ← bài tập mạch 3; → quy tắc chọn nước. **Mục tiêu:** khung.
- **Quyết định:** sửa (lượt tự động mạch 4).

#### `L01-4-01` Quy tắc chọn nước (`#/4/2`)
- **Dữ liệu:** `data-buoc="bai-toan"`; hình `ban-co-q-deck.svg`.
- **Mặt trang:** "Ở thế cờ bên cạnh, X chọn giữa ô 6 để thắng ngay và ô 9 để chặn O."; bảng `Quy tắc | Cách chọn | chọn ô 6 | chọn ô 9` cho $\pi_u$ (chọn đều trong các ô trống; $\tfrac12$, $\tfrac12$), $\pi_w$ (ưu tiên nước thắng ngay; 1, 0), $\pi_d$ (thắng ngay, nếu không thì chặn; 1, 0); "Nhận xét." hai mục ("Một quy tắc phải cho X nước đi ở mọi thế cờ, không chỉ ở thế cờ này.", "Quy tắc có thể chọn ngẫu nhiên, như $\tC{\pi_u}$.").
- **Ghi chú diễn giả:** Ví dụ 01.6; ba quy tắc xác định ở mọi thế cờ đến lượt X; cách phá hòa của $\pi_d$ (ô số nhỏ nhất).
- **Lý do:** tình huống mở cụm chính sách. **Liên kết:** ← tiêu đề mạch; → định nghĩa chính sách. **Mục tiêu:** M5.
- **Quyết định:** sửa (lượt tự động mạch 4: tiêu đề ngắn; tác giả 2027-01-03: "chọn đều trong các ô trống").

#### `L01-4-02` Chính sách (`#/4/3`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; không hình.
- **Mặt trang:** "Định nghĩa. Chính sách (policy) $\tC{\pi}$ gán cho mỗi trạng thái chưa kết thúc $s$ một phân phối trên $\mathcal A(s)$:"; hiển thị $\pi(a\mid s)\ge0$ với mọi $a\in\mathcal A(s)$, $\sum_a\pi(a\mid s)=1$; bảng `Ký hiệu | Nghĩa | Ở Tic-tac-toe` ($s$, $\mathcal A(s)$, $\pi(a\mid s)$); (hiện dần) "Chính sách theo định nghĩa này còn gọi là chính sách ngẫu nhiên (stochastic policy)."
- **Ghi chú diễn giả:** Định nghĩa 01.11; ba điều định nghĩa đòi; khi $S_t=s$, tác tử chọn $A_t=a$ với xác suất $\pi(a\mid s)$.
- **Lý do:** định nghĩa hình thức (NT-RL-27 c, NT-RL-28). **Liên kết:** ← quy tắc chọn nước; → nhận dạng. **Mục tiêu:** M5.
- **Quyết định:** sửa (lượt tự động mạch 4 và sửa theo kiểm chính xác: câu "chính sách ngẫu nhiên" lên mặt trang, câu xác suất chọn sang ghi chú diễn giả).

#### `L01-4-03` Nhận dạng chính sách (`#/4/4`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `ban-co-q-deck.svg`.
- **Mặt trang:** bảng `Quy tắc ở thế cờ này | Thuộc chính sách? | Lý do`: chọn ô 6 với xác suất $1$ (có); luôn đánh ô 5 (không, ô 5 đã có quân); mỗi ô trống xác suất $0{,}6$ (không, tổng $1{,}2$); đánh ô O định đánh (không, không xác định từ thế cờ).
- **Ghi chú diễn giả:** $\tfrac12$ và $\tfrac13$ cũng vi phạm; quy tắc "sạch thì sang phải, bẩn thì hút" của robot là chính sách vì quan sát là hàm của trạng thái.
- **Lý do:** nhận dạng của cụm, mỗi phi ví dụ vi phạm một điều của định nghĩa. **Liên kết:** ← chính sách; → chính sách tất định. **Mục tiêu:** M5.
- **Quyết định:** sửa (lượt tự động mạch 4: tiêu đề, cột "Thuộc chính sách?", vẽ lại bàn cờ theo NT-RL-26).

#### `L01-4-04` Chính sách tất định (`#/4/5`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `chinh-sach-hai-the-co-deck-l2.svg`, rồi `-l1`, `-base` (hiện dần).
- **Mặt trang:** "Định nghĩa. Chính sách tất định (deterministic policy) chọn chắc chắn $\tC{\pi}(s)\in\mathcal A(s)$ ở mỗi trạng thái chưa kết thúc $s$:"; hiển thị $\pi(a\mid s)=1$ khi $a=\pi(s)$, $0$ khi khác; (hiện dần) "Chính sách là tất định khi và chỉ khi ở mọi trạng thái, nó có một xác suất bằng $1$."
- **Ghi chú diễn giả:** Định nghĩa 01.12; $\pi_w$ không tất định (chọn đều bốn ô ở thế cờ không có nước thắng), $\pi_d$ tất định, $\pi_u$ không; dạng ngẫu nhiên cần cho thăm dò và mô tả cách chơi của O.
- **Lý do:** phân loại của cụm chính sách (GC-RL-22: tất định là trường hợp con). **Liên kết:** ← nhận dạng; → thế cờ tốt đến đâu. **Mục tiêu:** M5.
- **Quyết định:** sửa (lượt tự động mạch 4: tiêu đề, câu "khi và chỉ khi").

#### `L01-4-05` Thế cờ tốt đến đâu cho X (`#/4/6`)
- **Dữ liệu:** `data-buoc="bai-toan"`; hình `vong-tuong-tac-don-deck-l6.svg` + `-l6-b1` … `-b4` (cây hai tầng mở dần trái sang phải: chính sách của X, phản ứng của môi trường, lợi tức một ván, lợi tức kỳ vọng).
- **Mặt trang:** "Nhận xét:" hai mục ("Mỗi nhánh có một lợi tức riêng.", "Chính sách của X và phản ứng của môi trường quyết định xác suất mỗi nhánh.").
- **Ghi chú diễn giả:** một ván chỉ cho 1 hoặc 0 nên chưa đủ đánh giá thế cờ; khi chính sách cố định, kỳ vọng của lợi tức là con số cần tìm; ô vàng trong khối tác tử là chỗ của nó.
- **Lý do:** tình huống mở cụm giá trị. **Liên kết:** ← chính sách tất định; → hàm giá trị. **Mục tiêu:** M5.
- **Quyết định:** sửa (tác giả 2027-01-03: hai nhận xét nguyên văn, hình vẽ lại thể hiện chính sách và phản ứng, mở dần, bàn cờ nhỏ ở nhánh ô 6). `deck_lint` báo `LABEL` ("Nhận xét:" có dấu hai chấm); giữ theo lời tác giả.

#### `L01-4-06` Hàm giá trị (`#/4/7`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; không hình.
- **Mặt trang:** "Định nghĩa. Khi luật của môi trường cố định, giá trị (value) của trạng thái $s$ dưới $\tC{\pi}$ là"; hiển thị $v_\pi(s)=\underbrace{\mathbb E_\pi}_{(1)}[\underbrace{G_t}_{(2)}\mid\underbrace{S_t=s}_{(3)}]$; chú giải (1)–(3); "Nhắc lại: lợi tức $G_t=R_{t+1}+\dots+R_T$."; "Hàm giá trị (value function) là ánh xạ $s\mapsto v_\pi(s)$."; (hiện dần) "Trực quan. Khi X theo $\tC{\pi}$ chơi nhiều ván từ $s$, lợi tức trung bình của các ván gần $\tD{v_\pi}(s)$."
- **Ghi chú diễn giả:** Định nghĩa 01.13, Nhận xét 01.14; vế phải không phụ thuộc $t$; trạng thái kết thúc có giá trị $0$; $R_1=0$ không phải giá trị; kỳ vọng tồn tại vì $\lvert G_t\rvert\le LR_{\max}$; nhắc lại $\mathbb E[Z]$.
- **Lý do:** định nghĩa hình thức có nhãn số hạng (NT31). **Liên kết:** ← thế cờ tốt đến đâu; → ví dụ ba chính sách. **Mục tiêu:** M5.
- **Quyết định:** sửa (lượt tự động mạch 4; "Nhắc lại:" lợi tức theo kiểm chính xác).

#### `L01-4-07` Ví dụ: giá trị của thế cờ dưới ba chính sách (`#/4/8`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `cay-mot-muc-q-deck-base.svg` + `-l1`, `-l2`, `-l3` (nhãn cạnh theo từng chính sách).
- **Mặt trang:** "Từ thế cờ $s$, O không còn lựa chọn, nên mọi ngẫu nhiên đến từ chính sách của X."; hiển thị $v_\pi(s)=\pi(6\mid s)\cdot1+\pi(9\mid s)\cdot0$; bảng ba dòng $v_{\pi_u}(s)=\tfrac12$, $v_{\pi_w}(s)=1$, $v_{\pi_d}(s)=1$; (hiện dần) "Lợi tức của ván chỉ là $\tB{1}$ hoặc $\tB{0}$, nên $\tD{v_\pi}(s)$ là xác suất X thắng từ $s$."
- **Ghi chú diễn giả:** Ví dụ 01.7: nhánh ô 6 thắng, nhánh ô 9 để O đi ô 6 rồi hòa; câu "giá trị là $\tfrac12$" chỉ đúng dưới $\pi_u$; robot theo "sạch thì sang phải, bẩn thì hút" có giá trị $1-0{,}1(4-k)$ ở ô $k$ (Ví dụ 01.8).
- **Lý do:** ví dụ tính tay của mạch (NT23). **Liên kết:** ← hàm giá trị; → giá trị phụ thuộc luật. **Mục tiêu:** M5.
- **Quyết định:** sửa (lượt tự động mạch 4: tên thế cờ $s$ trên trang, nội dung trang `L01-4-08` cũ vào câu cuối và ghi chú diễn giả).

#### `L01-4-08` Hàm giá trị: ví dụ và phi ví dụ (bỏ)
- **Quyết định:** bỏ (lượt tự động mạch 4, 2027-01-03; tác giả duyệt Bài 01). Phi ví dụ "giá trị là $\tfrac12$" lặp điều `L01-4-07` vừa cho thấy, ví dụ robot là ví dụ tính tay thứ hai trong mạch (NT23). "Giá trị là xác suất thắng" vào câu cuối `L01-4-07`; giá trị robot vào ghi chú diễn giả `L01-4-07`; "$R_1=0$ không phải giá trị" vào ghi chú diễn giả `L01-4-06`; ranh giới giá trị–mô hình–chính sách ở `L01-4-11` và `L01-4-14`.

#### `L01-4-09` Hàm giá trị phụ thuộc luật của môi trường (`#/4/9`)
- **Dữ liệu:** `data-buoc="bai-toan"`; hình `ban-co-luat-b-deck-base.svg` + `-l1`, `-l2` (hiện dần).
- **Mặt trang:** "Ở thế cờ $s'$, X theo $\tC{\pi_w}$: thắng ngay nếu được, nếu không thì chọn đều trong các ô trống."; "Hai luật của môi trường chỉ khác nhau ở cách O chọn nước:" (hiện dần) "Luật A: O chọn đều trong các ô trống.", "Luật B: O thắng ngay nếu được, nếu không thì chặn một nước thắng của X."; bảng kỳ vọng sau X đi ô 1, 4, 6, 9 và $v_{\pi_w}(s')$: luật A $\tfrac23,\tfrac13,\tfrac23,1$, $v=\tfrac23$; luật B $0,0,0,1$, $v=\tfrac14$; (hiện dần) "Giá trị đổi theo luật, nên muốn tính trước giá trị, X cần biết luật của môi trường."
- **Ghi chú diễn giả:** theo luật B, X đi ô 1, 4, 6 thì O đi ô 9 thắng; X đi ô 9 thì còn hai nước thắng; $\pi_w$ chọn đều bốn nước nên giá trị là trung bình; $\pi_d$ có giá trị $1$ dưới cả hai luật. Nguồn: Ví dụ 01.9, phần "Đổi luật của O".
- **Lý do:** tạo nhu cầu cho mô hình: giá trị phụ thuộc chính sách và luật (tác giả đặt tiêu đề). **Liên kết:** ← ví dụ ba chính sách; → mô hình. **Mục tiêu:** M4, M5.
- **Quyết định:** sửa (tác giả 2027-01-03: tiêu đề "Hàm giá trị phụ thuộc luật của môi trường" thay "Kỳ vọng sau từng nước đầu", nội dung hai luật A, B; ghi chú bài giảng thêm luật B theo GC-RL-24).

#### `L01-4-10` Mô hình (`#/4/10`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `mo-hinh-mot-buoc-deck.svg`.
- **Mặt trang:** "Nhắc lại: động lực là luật môi trường dùng để sinh $S_{t+1}$ và $\tA{R_{t+1}}$ từ $S_t$ và $A_t$."; "Định nghĩa. Mô hình (model) là dự báo của tác tử về động lực: cho $(S_t,A_t)$, mô hình đoán $(S_{t+1},\tA{R_{t+1}})$."; (hiện dần) "Mô hình có thể là hàm $\hat f(S_t,A_t)$ hay một phân phối $\hat P(\cdot\mid S_t,A_t)$.", "Mô hình nằm trong tác tử nên có thể khác động lực thật."
- **Ghi chú diễn giả:** Định nghĩa 01.15; mô hình cho sẵn hoặc học từ dữ liệu; mô hình phân phối (distribution model), mô hình mẫu (sample model); mô hình chỉ dự báo bước kế tiếp.
- **Lý do:** định nghĩa hình thức của mô hình, nối với động lực của mạch 2. **Liên kết:** ← giá trị phụ thuộc luật; → ba vai trò. **Mục tiêu:** M4.
- **Quyết định:** sửa (tác giả 2027-01-03: câu định nghĩa nguyên văn; "Mô hình có thể là hàm …" với dấu mũ $\hat f$, $\hat P$ để phân biệt với $f$, $P$ của động lực; mũi tên hình sửa).

#### `L01-4-11` Chính sách, giá trị và mô hình (`#/4/11`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `ba-vai-tro-q-p-deck-base.svg` + `-l1`, `-l2`.
- **Mặt trang:** hình ba hộp trong khối tác tử; (hiện dần) "Chỉ mô hình dự báo phản hồi của môi trường, gồm trạng thái và phần thưởng kế tiếp."
- **Ghi chú diễn giả:** đầu vào và đầu ra của ba hộp; mô hình học bằng đếm: robot trượt tới ô 3 chín trên mười lần, ước lượng $0{,}9$ (Ví dụ 01.11).
- **Lý do:** ranh giới giữa ba thành phần của tác tử (nhận dạng của cụm mô hình). **Liên kết:** ← mô hình; → lập kế hoạch. **Mục tiêu:** M4.
- **Quyết định:** sửa (lượt tự động mạch 4: thay trang "Mô hình: ví dụ và phi ví dụ"; tác giả 2027-01-03: mũi tên ba nhánh).

#### `L01-4-12` Lập kế hoạch (`#/4/12`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `ban-co-luat-b-deck-base.svg`, `lap-ke-hoach-deck-base.svg` + `-l1`, `-l2`, `-l3` (chỉ "mô hình của tác tử", O chọn đều; ba phản hồi và lợi tức mỗi hàng; cột kỳ vọng; ô 9 khoanh).
- **Mặt trang:** "Lập kế hoạch (planning) là dùng mô hình xét trước diễn biến rồi mới chọn hành động."; "Ở thế cờ $s'$, sau nước của O, X thắng ngay nếu được."; (hiện dần) "Nhờ mô hình, X chọn được ô 9 mà chưa phải đánh thử nước nào."
- **Ghi chú diễn giả:** mô hình O chọn đều, mỗi nước đáp xác suất một phần ba; sau ô 1 kỳ vọng $\tfrac23$; bốn kỳ vọng $\tfrac23,\tfrac13,\tfrac23,1$; X chọn ô 9.
- **Lý do:** khái niệm lập kế hoạch đứng riêng (tác giả: "slide này chỉ nên nói khái niệm Lập kế hoạch thôi"). **Liên kết:** ← ba vai trò; → khi mô hình sai. **Mục tiêu:** M4.
- **Quyết định:** sửa (tác giả 2027-01-03: tiêu đề "Lập kế hoạch" thay "Lập kế hoạch với mô hình sai", hình chỉ nói mô hình của tác tử, phần mô hình sai tách sang `L01-4-12b`).

#### `L01-4-12b` Khi mô hình sai (`#/4/13`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; hình `ban-co-luat-b-deck-base.svg`, `khi-mo-hinh-sai-deck-base.svg` + `-l1`, `-l2`, `-l3` (mô hình của X "O đánh ô trống nhỏ nhất": bốn kỳ vọng $1$, chọn ô 1; O thật chọn đều: $\tfrac23,\tfrac13,\tfrac23,1$).
- **Mặt trang:** "Ở thế cờ $s'$, X lập kế hoạch bằng một mô hình khác với cách O thật chơi."; "Sau nước của O, X thắng ngay nếu được."; (hiện dần) "Vì mô hình sai, X chọn ô 1 với kỳ vọng thật $\tfrac23$, trong khi ô 9 cho $1$."
- **Ghi chú diễn giả:** Ví dụ 01.10 ($\hat\sigma$ trong ghi chú); bốn nước bằng nhau nên X chọn ô nhỏ nhất; O thật đi ô 9 với xác suất một phần ba sau X 1; mô hình bỏ mất đe dọa 7–8–9.
- **Lý do:** hệ quả của lập kế hoạch khi mô hình sai, trang "Khi …" riêng (NT-RL-27 a). **Liên kết:** ← lập kế hoạch; → có mô hình và phi mô hình. **Mục tiêu:** M4.
- **Quyết định:** thêm (tác giả 2027-01-03: "thêm một trang 'Khi mô hình sai' thay cho nhận xét").

#### `L01-4-13` Có mô hình và phi mô hình (`#/4/14`)
- **Dữ liệu:** `data-buoc="ung-dung"`; không hình.
- **Mặt trang:** bảng `Hệ thống | Chính sách | Giá trị | Mô hình`: AlphaGo (mạng chính sách, mạng giá trị, "luật cờ vây và đoán nước của đối thủ*"); DQN (Deep Q-Network), trò Atari (lệnh có giá trị cao nhất, lợi tức kỳ vọng từng lệnh, không có); chú thích "*Nước của đối thủ được đoán bằng chính mạng chính sách của AlphaGo."; (hiện dần) hai mục "Phương pháp có mô hình (model-based), như AlphaGo, lập kế hoạch bằng mô hình.", "Phương pháp phi mô hình (model-free) học chính sách hay giá trị trực tiếp từ tương tác, như DQN."; dòng nguồn.
- **Ghi chú diễn giả:** mạng chính sách của AlphaGo là chính sách ngẫu nhiên; tìm kiếm cây Monte Carlo (Monte Carlo tree search); DQN không mô phỏng trước.
- **Lý do:** bảng liên hệ thực tế của mạch và phân loại có mô hình, phi mô hình. **Liên kết:** ← khi mô hình sai; → câu hỏi. **Mục tiêu:** M4, M6.
- **Quyết định:** sửa (lượt tự động mạch 4: tiêu đề, cột mô hình; tác giả 2027-01-03: ô mô hình của AlphaGo và chú thích "*", ghi chú bài giảng sửa theo).

#### `L01-4-14` Câu hỏi: bảng tỉ lệ thắng (`#/4/15`)
- **Dữ liệu:** `data-buoc="cau-hoi"`; không hình.
- **Mặt trang:** "X chơi theo một chính sách cố định và ghi tỉ lệ thắng từ mỗi thế cờ vào một bảng. Bảng đó là gì?"; phương án a "Mô hình.", b "Hàm giá trị.", c "Chính sách."; "Lời giải: phương án b, vì tỉ lệ thắng ước lượng kỳ vọng của lợi tức." và hai lý do loại a, c.
- **Ghi chú diễn giả:** kỳ vọng của lợi tức là xác suất thắng; a nhầm giá trị với mô hình, c nhầm giá trị với chính sách (câu tự kiểm tra 3 của ghi chú §4).
- **Lý do:** "Câu hỏi:" của mạch (NT33) trên nhầm lẫn có nguồn. **Liên kết:** ← có mô hình và phi mô hình; → bài tập. **Mục tiêu:** M4, M5.
- **Quyết định:** sửa (tác giả 2027-01-03: tiêu đề, phương án b "Hàm giá trị.").

#### `L01-4-15` Bài tập: tham lam và thăm dò (`#/4/16`)
- **Dữ liệu:** `data-buoc="bai-tap"`; hình `ban-co-p-deck.svg`.
- **Mặt trang:** "Từ thế cờ bên cạnh, X ước lượng tỉ lệ thắng sau từng nước đầu."; "X sửa ước lượng sau mỗi ván; O chơi theo một quy tắc cố định."; hai mục $\pi_{\text{tham lam}}$, $\pi_{\text{thăm dò}}$; hai câu (ô 9 bị ước lượng thấp từ đầu: X có thể bỏ qua ô 9 mãi không; $\pi_{\text{thăm dò}}$ giúp gì, làm mất gì).
- **Ghi chú diễn giả:** Bài tập 01.14 (Sutton và Barto 2018, Bài tập 1.3); ước lượng của một nước chỉ được sửa khi X đánh nước đó; 01.15, 01.16 cùng chủ đề.
- **Lý do:** trang bài tập của mạch, đề của `exercises.md` (NT-RL-14 b10). **Liên kết:** ← câu hỏi; → tiêu đề mạch 5. **Mục tiêu:** M5.
- **Quyết định:** sửa (tác giả 2027-01-03: tiêu đề "Bài tập: tham lam và thăm dò" thay "Bài tập: chơi luôn tham lam", hai cách hành xử viết thành $\pi_{\text{tham lam}}$, $\pi_{\text{thăm dò}}$).

### Mạch 5. Giả thuyết phần thưởng và ứng dụng của Học tăng cường

`#/5`, `data-mach="khai-niem"`, 15 trang, 28 phút. Ghi chú `## 5. Giả thuyết phần thưởng và ứng dụng của Học tăng cường` (5.1 Phát biểu, 5.2 Khi giả thuyết áp dụng được, 5.3 Các ứng dụng của Học tăng cường với Tình huống 01.1–01.8, 5.4 Khi phần thưởng đặt sai hoặc giả thuyết không hợp lý). Mạch gộp mạch 5 "Ứng dụng của Học tăng cường" và mạch 6 "Giả thuyết phần thưởng và các phần của học phần" cũ (tác giả 2027-01-03); thứ tự theo lời tác giả: nêu giả thuyết → tình huống giả thuyết hợp lý → các ứng dụng → trường hợp hỏng.

**Câu chuyện.** Mục tiêu nói bằng lời, tác tử chỉ nhận một số thực sau mỗi bước; giả thuyết phần thưởng nói mọi mục tiêu biểu diễn được qua việc cực đại hóa lợi tức kỳ vọng. Giả thuyết hợp lý với một mục tiêu khi có phần thưởng làm lợi tức kỳ vọng xếp các chính sách như mục tiêu: ba mục tiêu của Sutton và Barto, và hai mã hóa kết quả ván cờ chọn hai nước khác nhau vì biểu diễn hai mục tiêu khác nhau. Tám hệ thống thật mô tả được bằng tác tử, môi trường, hành động, phần thưởng; InstructGPT thay mục tiêu "trả lời hữu ích" bằng điểm của bộ chấm. Giả thuyết hỏng theo hai cách: phần thưởng đặt sai (sửa được bằng cách đổi con số) và mục tiêu có ngưỡng xác suất thua (không phần thưởng nào xếp được cách trộn đều trên cả hai nước).

**Cụm.** Giả thuyết: `L01-6-01` (phát biểu, công thức nhãn (1)–(4)) → `L01-6-02` (khi hợp lý, quan hệ $\pi\succ\pi'$) → `L01-6-03`, `L01-6-04` (ví dụ tính tay của mạch, NT23). Ứng dụng: `L01-5-02`, `L01-5-04` (một khung bảng cố định) → `L01-5-01` (InstructGPT từng bước). Trường hợp hỏng: `L01-6-05` → `L01-6-06` → `L01-6-06b`. Câu hỏi `L01-6-10`, bài tập `L01-5-03`, bài tổng hợp `L01-6-12`, `L01-6-13`. Từ ví dụ sang công thức: cây của `L01-6-03` cho $P_w(6)$, $P_l(6)$, công thức chung $\mathbb E_\pi[G_0\mid a]=P_w(a)+r_lP_l(a)$ cho bảng bốn nước ở `L01-6-04`; bảng trộn đều của `L01-6-06` thành công thức trung bình ở `L01-6-06b`.

#### `L01-5-00` Giả thuyết phần thưởng và ứng dụng của Học tăng cường (điểm vào mạch 5, `#/5/1`)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-5"`.
- **Mặt trang:** "5."; h2 "Giả thuyết phần thưởng và ứng dụng của Học tăng cường"; cụm khóa "giả thuyết phần thưởng" · "mục tiêu viết được bằng phần thưởng" · "các ứng dụng của Học tăng cường" · "phần thưởng đặt sai và mục tiêu khó biểu diễn".
- **Ghi chú diễn giả:** thừa hưởng giá trị là kỳ vọng của lợi tức dưới một chính sách; việc của mạch: phát biểu giả thuyết, xét mục tiêu giả thuyết hợp lý, mô tả ứng dụng bằng bốn thành phần, rồi hai trường hợp giả thuyết hỏng.
- **Lý do:** NT-RL-18. **Liên kết:** ← bài tập mạch 4; → giả thuyết phần thưởng. **Mục tiêu:** khung.
- **Quyết định:** sửa (gộp mạch 5–6, 2027-01-03; tác giả đổi tên mạch thành "Giả thuyết phần thưởng và ứng dụng của Học tăng cường").

#### `L01-6-01` Giả thuyết phần thưởng (`#/5/2`)
- **Dữ liệu:** `data-buoc="tinh-chat"`; không hình.
- **Mặt trang:** "Mục tiêu thường nói bằng lời, còn tác tử chỉ nhận một số thực sau mỗi bước."; hộp có nhãn "Giả thuyết phần thưởng (reward hypothesis)." với câu "Mọi mục tiêu có thể biểu diễn qua việc cực đại hoá lợi tức (tổng phần thưởng)."; hiển thị $\underbrace{\max_\pi}_{(4)}\underbrace{\mathbb E_\pi}_{(3)}[\underbrace{\underbrace{R_1}_{(1)}+R_2+\dots+R_T}_{(2)}]=\max_\pi\mathbb E_\pi[G_0]$; chú giải "(1) phần thưởng · (2) lợi tức · (3) kỳ vọng · (4) chọn chính sách"; (hiện dần) "Ví dụ. Ở Tic-tac-toe, khi phần thưởng bằng 1 lúc X thắng và bằng 0 lúc khác, $\mathbb E_{\tC{\pi}}[\tB{G_0}]$ là xác suất X thắng."
- **Ghi chú diễn giả:** câu gốc của Sutton và Barto (§3.2, tr. 53); ba thành phần của phát biểu; giả thuyết là khẳng định về cách mô hình hóa, phải kiểm cho từng mục tiêu.
- **Lý do:** phát biểu có nhãn số hạng (NT31); mở mạch bằng dòng tình huống. **Liên kết:** ← tiêu đề mạch; → khi giả thuyết hợp lý. **Mục tiêu:** M6.
- **Quyết định:** sửa (chuyển từ mạch 6 cũ; tác giả 2027-01-03: phát biểu đặt trong hộp có nhãn, câu "… biểu diễn qua việc cực đại hoá lợi tức (tổng phần thưởng)").

#### `L01-6-02` Khi giả thuyết hợp lý (`#/5/3`)
- **Dữ liệu:** `data-buoc="vi-du"`; không hình.
- **Mặt trang:** "Giả thuyết hợp lý với một mục tiêu khi có phần thưởng làm lợi tức kỳ vọng xếp các chính sách đúng như mục tiêu:"; hiển thị $\pi\succ\pi'\iff\mathbb E_\pi[G_0]>\mathbb E_{\pi'}[G_0]$; chú giải "$\pi\succ\pi'$: $\pi$ tốt hơn $\pi'$ theo mục tiêu"; bảng `Mục tiêu | Phần thưởng | Lợi tức` (robot đi xa nhất; thoát mê cung nhanh nhất, $G_0=-T$; nhặt nhiều lon nhất); (hiện dần) "Ở cả ba mục tiêu, lợi tức lớn hơn nghĩa là mục tiêu đạt tốt hơn."
- **Ghi chú diễn giả:** ba mục tiêu của Sutton và Barto (§3.2, tr. 53–54); cờ vua thưởng 1 khi thắng, trừ 1 khi thua; một mục tiêu có thể ứng với nhiều cách đặt số.
- **Lý do:** tiêu chí "hợp lý" ở dạng kiểm được. **Liên kết:** ← giả thuyết; → ví dụ đổi mã hóa. **Mục tiêu:** M6.
- **Quyết định:** sửa (gộp mạch 5–6: tiêu đề "Khi giả thuyết hợp lý" thay "Khi giả thuyết áp dụng được", quan hệ xếp chính sách lên mặt trang).

#### `L01-6-03` Ví dụ: đổi cách mã hóa kết quả ván cờ (`#/5/4`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `cay-p-phay-x6-deck.svg` + `-l1` (đường thắng), `-l2` (đường thua).
- **Mặt trang:** "Phần thưởng cuối ván $(1,0,r_l)$: thắng = 1, hòa = 0, thua = $r_l$."; "Giả thiết: sau nước đầu, X và O chọn đều các ô trống."; hiển thị $\mathbb E_\pi[G_0\mid a]=P_w(a)+r_lP_l(a)$; chú giải "$P_w(a),P_l(a)$: xác suất thắng, thua sau nước $a$ của X"; hai dòng tính $P_w(6)=\tfrac13+\tfrac13\cdot\tfrac12=\tfrac12$, $P_l(6)=\tfrac12$.
- **Ghi chú diễn giả:** Ví dụ 01.12 (thế cờ $p'$ của ghi chú): sau X 6, O 4 thì O thắng đường 1–4–7, O 8 thì X thắng, O 9 thì mỗi khả năng một nửa; hai mã hóa giữ cách chơi, chỉ đổi số của ván thua.
- **Lý do:** ví dụ tính tay của mạch (NT23), phần đầu. **Liên kết:** ← khi hợp lý; → bốn nước. **Mục tiêu:** M6.
- **Quyết định:** sửa (gộp mạch 5–6: tiêu đề, bỏ tên $p'$ trên mặt trang; tác giả 2027-01-03: ghi rõ $P_w(6)$, $P_l(6)$, công thức chung theo $a$).

#### `L01-6-04` Ví dụ: đổi cách mã hóa kết quả ván cờ, bốn nước (`#/5/5`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `ban-co-p-phay-deck.svg`.
- **Mặt trang:** hiển thị $P_w(4)=\tfrac13\cdot\tfrac12+\tfrac13\cdot\tfrac12=\tfrac13$, $P_l(4)=0$; bảng `Nước | (P_w,P_d,P_l) | r_l=0 | r_l=-1` cho ô 4, 6, 8, 9 (đậm $\tfrac12$ ở ô 6, $\tfrac13$ ở ô 4); (hiện dần) "Vì vậy mã hóa $r_l=0$ chọn ô 6, nước liều, còn mã hóa $r_l=-1$ chọn ô 4, nước chặn.", "Hai mã hóa đều hợp lý, vì chúng biểu diễn hai mục tiêu khác nhau: chỉ tính thắng, và thắng trừ thua."
- **Ghi chú diễn giả:** mỗi hàng tính như hàng ô 6; ô 4 chặn đường 1–4–7; mã hóa thua bằng 0 coi hòa như thua.
- **Lý do:** ví dụ tính tay của mạch, phần kết; đầu ra dùng ở "Khi phần thưởng đặt sai". **Liên kết:** ← ví dụ đổi mã hóa; → ứng dụng trò chơi và quảng cáo. **Mục tiêu:** M6.
- **Quyết định:** sửa (gộp mạch 5–6: tiêu đề; dòng tính $P_w(4)$).

#### `L01-5-02` Ứng dụng: trò chơi và quảng cáo (`#/5/6`)
- **Dữ liệu:** `data-buoc="ung-dung"`; không hình.
- **Mặt trang:** "Mỗi tác tử dưới đây là một chương trình tìm chính sách có lợi tức kỳ vọng lớn nhất."; bảng `Tác tử | Môi trường | Hành động | Phần thưởng` cho TD-Gammon, AlphaGo, DQN, hệ chọn quảng cáo; chú thích "*Khi học, mức đổi điểm dương được cắt về $+1$, mức đổi điểm âm được cắt về $-1$."; dòng nguồn.
- **Ghi chú diễn giả:** TD-Gammon và AlphaGo không có ván hòa nên hai mã hóa xếp chính sách như nhau; phép cắt của DQN có thể đổi thứ tự hai phiên (200 điểm một lần, 10 điểm ba lần); quảng cáo lấy tổng số lần bấm.
- **Lý do:** ứng dụng có nguồn, khung bảng cố định (NT-RL-28 j). **Liên kết:** ← bốn nước; → robot, xe tự hành, mô hình ngôn ngữ. **Mục tiêu:** M6.
- **Quyết định:** sửa (gộp mạch 5–6: thay trang "So sánh cách người thiết kế chọn phần thưởng"; hộp câu hỏi cắt thưởng DQN thành chú thích "*", hình cắt thưởng bỏ).

#### `L01-5-04` Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ (`#/5/7`)
- **Dữ liệu:** `data-buoc="ung-dung"`; không hình.
- **Mặt trang:** bảng cùng khung cho bộ điều khiển robot (bộ mô phỏng, vị trí đích các khớp, bám vận tốc được lệnh*), bộ điều khiển xe (xe, mặt đường; góc lái, tốc độ; quãng đường tự lái**), InstructGPT (câu lệnh, bộ chấm; câu trả lời; điểm của bộ chấm), DeepSeek-R1-Zero (bài toán, bộ kiểm; lời giải; thưởng khi kết quả đúng); hai chú thích "*", "**"; dòng nguồn.
- **Ghi chú diễn giả:** ANYmal (Hwangbo và cộng sự 2019), xe học bám làn (Kendall và cộng sự 2019), InstructGPT (Ouyang và cộng sự 2022), DeepSeek-R1-Zero (DeepSeek-AI 2025).
- **Lý do:** tác giả yêu cầu ứng dụng "phong phú" (robot, xe tự hành, huấn luyện mô hình ngôn ngữ). **Liên kết:** ← trò chơi và quảng cáo; → InstructGPT. **Mục tiêu:** M6.
- **Quyết định:** thêm (gộp mạch 5–6, 2027-01-03; hàng "DeepSeek-R1-Zero" theo kiểm chính xác). Ghi chú diễn giả 220 âm tiết (`NOTES150`).

#### `L01-5-01` Ví dụ: mô tả InstructGPT bằng bốn thành phần (`#/5/8`)
- **Dữ liệu:** `data-buoc="ung-dung"`; hình `instructgpt-vong-tuong-tac-deck-base.svg` + `-l1` … `-l4`.
- **Mặt trang:** hình vòng tương tác của InstructGPT; (hiện dần) "Bộ chấm được giữ cố định trong lúc tác tử học, nên thuộc môi trường.", "Mục tiêu “trả lời hữu ích” được thay bằng một số thực: điểm của bộ chấm."
- **Ghi chú diễn giả:** mô hình phần thưởng (reward model) học từ so sánh của người gán nhãn; phiên kết thúc sau khi chấm nên lợi tức bằng phần thưởng duy nhất; câu trả lời mẫu là nhãn; khoản phạt khi lệch xa mô hình xuất phát.
- **Lý do:** một ứng dụng làm từng bước, nối ranh giới tác tử–môi trường với giả thuyết. **Liên kết:** ← robot, xe tự hành, mô hình ngôn ngữ; → khi phần thưởng đặt sai. **Mục tiêu:** M6.
- **Quyết định:** sửa (chuyển từ đầu mạch 5 cũ về sau hai bảng ứng dụng; câu thứ hai nối với giả thuyết).

#### `L01-6-05` Khi phần thưởng đặt sai (`#/5/9`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `dat-sai-deck-base.svg` + `-l1`.
- **Mặt trang:** "Người thiết kế có thể đặt sai phần thưởng, dù có phần thưởng đúng cho mục tiêu."; (hiện dần) "Hiện tượng tổng phần thưởng tăng mà kết quả thật kém đi gọi là khai thác kẽ hở (reward hacking)."; dòng nguồn "Clark và Amodei (2016)."
- **Ghi chú diễn giả:** với mục tiêu thắng trừ thua, mã hóa $(1,0,0)$ chọn ô 6, đổi sang $(1,0,-1)$ chọn ô 4; giả thuyết không bị bác bỏ, chỉ con số sai; thuyền CoastRunners chạy vòng đâm vật ghi điểm.
- **Lý do:** trường hợp hỏng thứ nhất, trang "Khi …" (NT-RL-27 a). **Liên kết:** ← InstructGPT; → khi giả thuyết không hợp lý. **Mục tiêu:** M6.
- **Quyết định:** sửa (gộp mạch 5–6: tiêu đề "Khi phần thưởng đặt sai", dời ra sau cụm ứng dụng theo kiểm chính xác; hình nhãn "thắng trừ thua").

#### `L01-6-06` Khi giả thuyết không hợp lý (`#/5/10`)
- **Dữ liệu:** `data-buoc="vi-du"`; hình `mat-phang-thua-thang-deck-base.svg` + `-l1`, `-l2`, `-l3` (mặt phẳng xác suất thua–thắng, ngưỡng $\tfrac14$, trung điểm của cách trộn).
- **Mặt trang:** "Có mục tiêu mà không phần thưởng nào biểu diễn được."; "Ở thế cờ trên hình, X muốn xác suất thua không quá $\tfrac14$ và, trong giới hạn đó, thắng nhiều nhất."; "Sau nước đầu, X và O chọn đều các ô trống."; bảng `Cách chơi của X | P_w | P_l`: ô 4 ($\tfrac13$, $0$), ô 6 ($\tfrac12$, $\tfrac12$), trộn đều ($\tfrac5{12}$, $\tfrac14$); (hiện dần) "Cách trộn đều $\pi_{\text{trộn}}$ tung đồng xu để chọn ô 4 hay ô 6.", "Cách trộn không vượt ngưỡng và thắng nhiều hơn ô 4, nên mục tiêu xếp nó trên cả hai nước."
- **Ghi chú diễn giả:** ô 4 chặn đường 1–4–7, ô 6 để O thắng ở ô 4 với xác suất một nửa; cách trộn nằm đúng trên ngưỡng (Bowling và cộng sự 2023).
- **Lý do:** trường hợp hỏng thứ hai, viết lại một ý chính theo tác giả ("slide này khó hiểu, viết kiểu cho máy đọc"). **Liên kết:** ← đặt sai; → lợi tức kỳ vọng của cách trộn. **Mục tiêu:** M6.
- **Quyết định:** sửa (2027-01-03: thay trang "So sánh: bốn mục tiêu giả thuyết gặp khó"; tác giả: "Khi giả thuyết gặp khó" → "Khi giả thuyết không hợp lý"; hai mục tiêu phụ vào ghi chú diễn giả `L01-6-06b`).

#### `L01-6-06b` Khi giả thuyết không hợp lý, lợi tức kỳ vọng (`#/5/11`)
- **Dữ liệu:** `data-buoc="vi-du"`; không hình.
- **Mặt trang:** "Với mọi phần thưởng, lợi tức kỳ vọng của cách trộn đều là trung bình của hai nước:"; hiển thị $\mathbb E_{\pi_{\text{trộn}}}[G_0]=\tfrac12\mathbb E_\pi[G_0\mid4]+\tfrac12\mathbb E_\pi[G_0\mid6]$; chú giải "$\mathbb E_\pi[G_0\mid a]$: lợi tức kỳ vọng khi X đi ô $a$ rồi hai bên chọn đều"; "Trực quan. Đồng xu chia đôi số ván: một nửa bắt đầu bằng ô 4, một nửa bằng ô 6."; bảng `Phần thưởng | ô 4 | ô 6 | trộn đều` cho $(1,0,0)$: $\tfrac13,\tfrac12,\tfrac5{12}$ và $(1,0,-1)$: $\tfrac13,0,\tfrac16$; (hiện dần) "Vì vậy không phần thưởng nào xếp cách trộn trên cả hai nước như mục tiêu."
- **Ghi chú diễn giả:** trung bình của hai số không lớn hơn số lớn hơn; cách làm thường dùng là giữ ngưỡng thành ràng buộc riêng; hai mục tiêu khác (an toàn trước, thời gian sau; mục tiêu phụ thuộc lịch sử).
- **Lý do:** lập luận "không phần thưởng nào" cần công thức riêng, trang trước đã đầy (NT17: tách, không thu chữ). **Liên kết:** ← khi giả thuyết không hợp lý; → câu hỏi. **Mục tiêu:** M6.
- **Quyết định:** thêm (2027-01-03, tách từ `L01-6-06`; ghi chú §5.4 thêm $\pi_{\text{trộn}}$ và công thức theo GC-RL-24).

#### `L01-6-10` Câu hỏi: phần thưởng và mục tiêu (`#/5/12`)
- **Dữ liệu:** `data-buoc="cau-hoi"`; không hình.
- **Mặt trang:** "Với mỗi tình huống, giả thuyết hợp lý, phần thưởng đặt sai, hay giả thuyết không hợp lý?"; bảng `Tình huống | Loại | Vì sao`: (a) cờ vua thưởng khi chiếu tướng, đặt sai; (b) robot về nhanh với ngưỡng va chạm, không hợp lý; (c) giao hàng thưởng 1 mỗi đơn, hợp lý.
- **Ghi chú diễn giả:** thưởng chiếu tướng thưởng cách đạt, không thưởng điều cần đạt; ràng buộc trên xác suất va chạm không tổng phần thưởng nào xếp đúng; điều phân biệt (a) với (b).
- **Lý do:** "Câu hỏi:" của mạch (NT33), kiểm ba trường hợp của mạch. **Liên kết:** ← lợi tức kỳ vọng của cách trộn; → bài tập Atari. **Mục tiêu:** M6.
- **Quyết định:** sửa (gộp mạch 5–6: tiêu đề "Câu hỏi: phần thưởng và mục tiêu", bỏ câu về hệ quả; thuật ngữ "không hợp lý").

#### `L01-5-03` Bài tập: học chơi trò chơi Atari từ ảnh màn hình (`#/5/13`)
- **Dữ liệu:** `data-buoc="bai-tap"`; hình `bon-khung-atari-deck.svg` + `-l1`, `-l2`.
- **Mặt trang:** "Sau mỗi lệnh, trình giả lập trả ảnh và mức đổi điểm."; ba câu (quan sát thiếu gì so với trạng thái, ghép ảnh giúp gì; DQN có mô hình hay phi mô hình, vì sao cần thử lệnh khác; xác định tác tử, môi trường, hành động, phần thưởng khi học); dòng nguồn.
- **Ghi chú diễn giả:** Bài tập 01.12; khung $210\times160$ thu về $84\times84$; bốn ảnh thêm thông tin từ lịch sử; phần thưởng khi học là mức đổi điểm đã cắt; 01.13 cùng chủ đề.
- **Lý do:** trang bài tập của mạch, bài của ghi chú. **Liên kết:** ← câu hỏi; → bài tổng hợp. **Mục tiêu:** M4, M6.
- **Quyết định:** giữ nội dung, dời vị trí (gộp mạch 5–6).

#### `L01-6-12` Bài tập tổng hợp: thế cờ cuối ván (`#/5/14`)
- **Dữ liệu:** `data-buoc="bai-tap"`; hình `ban-co-p-hai-phay.svg`.
- **Mặt trang:** "Ván này X đi trước."; "Phần thưởng cuối ván là $(1,0,0)$: thắng = 1, hòa = 0, thua = 0."; bốn câu (a) tác tử, môi trường, người đến lượt, $\mathcal A(s)$; (b) vì sao X không chọn ô 5; (c) X đánh ô 6: phần thưởng, kết thúc, giá trị sau đó; (d) đổi sang $(1,0,-1)$.
- **Ghi chú diễn giả:** Bài tập 01.10 (thế cờ $p''$ của ghi chú); câu (d) chỉ có trên trang; gợi ý kiểm cột 3–6–9.
- **Lý do:** bài tổng hợp của bài (luật cố định), đặt cuối mạch 5 vì câu (d) cần đổi mã hóa. **Liên kết:** ← bài tập Atari; → lời giải. **Mục tiêu:** M2, M5, M6.
- **Quyết định:** sửa (gộp mạch 5–6: tiêu đề "… thế cờ cuối ván" thay tên $p''$).

#### `L01-6-13` Bài tập tổng hợp: thế cờ cuối ván, lời giải (`#/5/15`)
- **Dữ liệu:** `data-buoc="bai-tap"`; hình `p-hai-phay-loi-giai-deck-base.svg` + `-l1` … `-l4` (cùng bước hiện với bốn lời giải).
- **Mặt trang:** (hiện dần) (a) "Tác tử X đến lượt đi, với $\mathcal A(s)=\{2,6,8\}$. Môi trường gồm bàn cờ, luật và O."; (b) "Ô 5 đã có quân O, nên không là nước hợp lệ."; (c) "$R=1$ và ván kết thúc, nên giá trị của thế cờ sau đó bằng $0$."; (d) "Không đổi: X đi ô 6 thì thắng ngay."
- **Ghi chú diễn giả:** chưa ai thắng vì mỗi đường đầy có cả X lẫn O; giá trị của trạng thái kết thúc bằng $0$, phần thưởng 1 nằm trong lợi tức của bước trước; X đi ô 6 lớn nhất dưới mọi $(1,0,r_l)$.
- **Lý do:** lời giải trên mặt trang, một bước mỗi dòng. **Liên kết:** ← đề; → tiêu đề mạch 6. **Mục tiêu:** M2, M5, M6.
- **Quyết định:** sửa (gộp mạch 5–6: tiêu đề).

#### `L01-6-00` Giả thuyết phần thưởng và các phần của học phần (trang tiêu đề mạch 6 cũ, bỏ)
- **Quyết định:** bỏ (tác giả 2027-01-03: gộp mạch 5 và mạch 6 thành một mạch).

#### `L01-6-07` Hệ quả của giả thuyết (bỏ)
- **Quyết định:** bỏ (gộp mạch 5–6, 2027-01-03): cùng nội dung với lớp nền của hình "Bảy phần của học phần"; giữ cả hai là lặp. Các hệ quả H1–H7 còn ở Nhận xét 01.18 của ghi chú.

#### `L01-6-08` Bài toán chọn lặp lại một bước (multi-armed bandit) (bỏ)
- **Quyết định:** bỏ (gộp mạch 5–6, 2027-01-03): định nghĩa mới trong Tổng kết trái NT15 và không nằm trên đường giả thuyết → ứng dụng. Định nghĩa 01.19 vẫn ở ghi chú.

### Mạch 6. Tổng kết

`#/6`, `data-mach="tong-ket"`, 7 trang, 12 phút. Không có khái niệm mới (NT15). Ghi chú: `## Tóm tắt chương`, mục không số "Các hệ quả của giả thuyết và các phần của học phần", `## Bài tập củng cố`, `## Hướng dẫn đọc thêm và tài liệu tham khảo`.

**Câu chuyện.** Bài toán ra quyết định tuần tự được mô tả bằng tác tử, môi trường, phần thưởng, lợi tức, chính sách, giá trị và mô hình, với điều kiện phần thưởng làm lợi tức kỳ vọng xếp chính sách đúng mục tiêu và phiên bị chặn. Bảng kết quả ghi giả thiết của từng kết quả; câu hỏi tự kiểm tra dùng lại luật B, nhãn và mã hóa thua; các tình huống giả thuyết để lại chia học phần thành bảy phần.

#### `L01-7-00` Tổng kết (điểm vào mạch 6, `#/6/1`)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-6"`.
- **Mặt trang:** "6."; h2 "Tổng kết"; cụm khóa "Bài toán ra quyết định tuần tự" · "Kết quả chính" · "Tổng quan học phần".
- **Ghi chú diễn giả:** câu trả lời của bài kèm điều kiện; trang kết quả ghi giả thiết; các tình huống giả thuyết để lại chia học phần thành bảy phần, bắt đầu từ phiên dài của bài sau.
- **Lý do:** NT15, NT-RL-18. **Liên kết:** ← lời giải bài tổng hợp; → các thành phần. **Mục tiêu:** khung.
- **Quyết định:** sửa (tác giả 2027-01-03: ba khóa nguyên văn, sau một lượt năm ý bị thay).

#### `L01-7-01` Các thành phần mô tả bài toán (`#/6/2`)
- **Dữ liệu:** `data-buoc="tong-ket"`; hình `vong-tuong-tac-tong-ket-v3-deck-base.svg` + `-l1` … `-l4` (mũi tên và nhãn $O_{t+1}$ cùng màu $R_{t+1}$ ở `-l1`; "tìm nước góp phần"; "không hợp lý" ở `-l3`).
- **Mặt trang:** bốn mục hiện dần cùng bốn lớp: "Tác tử chọn hành động; môi trường trả quan sát, thưởng.", "Lợi tức cộng cả phiên, không chỉ thưởng đầu.", "Phần thưởng phải làm lợi tức kỳ vọng xếp chính sách đúng mục tiêu.", "Độ dài phiên và thưởng bị chặn thì lợi tức bị chặn."; (hiện cuối) "Kết luận: khi ấy, chọn chính sách tối đa hóa lợi tức kỳ vọng."
- **Ghi chú diễn giả:** câu trả lời cho câu hỏi trung tâm; ranh giới là quyền điều khiển; mô hình là tùy chọn; đặt sai sửa được bằng đổi thưởng, ràng buộc an toàn làm giả thuyết không hợp lý; phiên vô hạn là câu hỏi của phần I.
- **Lý do:** trả lời câu hỏi trung tâm kèm điều kiện (NT15). **Liên kết:** ← tiêu đề mạch; → kết quả chính. **Mục tiêu:** M1 (và tổng kết M2–M6).
- **Quyết định:** sửa (tác giả 2027-01-03: bỏ "Tổng kết:" khỏi tiêu đề, màu mũi tên $O_{t+1}$; thuật ngữ "không hợp lý" trên hình).

#### `L01-7-02` Các kết quả chính (`#/6/3`)
- **Dữ liệu:** `data-buoc="tong-ket"`; không hình.
- **Mặt trang:** bảng `Kết quả | Giả thiết | Công thức` bảy hàng: hệ thức truy hồi (phiên kết thúc, $G_T=0$; $G_t=R_{t+1}+G_{t+1}$); cận trên lợi tức (phiên, thưởng bị chặn; $\lvert G_t\rvert\le LR_{\max}$); chính sách (ngẫu nhiên) (mỗi trạng thái một phân phối; $\sum_a\pi(a\mid s)=1$); chính sách tất định (mỗi trạng thái một hành động; $\pi(a\mid s)\in\{0,1\}$); giá trị (chính sách, luật cố định; (1)); lập kế hoạch (mô hình đúng; $\mathbb E_\pi[G_0]$); lựa chọn chính sách (thưởng đúng mục tiêu; $\max_\pi\mathbb E_\pi[G_0]$); hiển thị (1) $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$.
- **Ghi chú diễn giả:** mỗi hàng một kết quả và điều xảy ra khi bỏ giả thiết (phiên không kết thúc, bỏ $L$, đổi chính sách hay luật, mô hình sai).
- **Lý do:** bảng kết quả của Tổng kết (CLAUDE.md học phần, NT15). **Liên kết:** ← các thành phần; → câu hỏi tự kiểm tra. **Mục tiêu:** M3, M4, M5, M6.
- **Quyết định:** sửa (tác giả 2027-01-03: tiêu đề "Các kết quả chính" thay "Tổng kết: bảng kết quả"; cột "Giả thiết" thay "Giả thiết không được bỏ"; "hệ thức truy hồi" thay "tính ngược"; "cận trên lợi tức" thay "cận lợi tức"; thêm hàng "chính sách (ngẫu nhiên)" trước "chính sách tất định"; "lựa chọn chính sách" thay "xếp chính sách"; ô lập kế hoạch $\mathbb E_\pi[G_0]$ thay "kỳ vọng lợi tức theo mô hình").

#### `L01-7-03` Câu hỏi tự kiểm tra (`#/6/4`)
- **Dữ liệu:** `data-buoc="cau-hoi"`; hình `ban-co-luat-b-deck-base.svg`.
- **Mặt trang:** "Câu hỏi: nêu lý do." và ba câu (X theo $\pi_w$, O đổi sang thắng ngay khi được: giá trị tăng hay giảm; robot nghe "nên sang phải": phần thưởng hay nhãn; muốn X thắng nhiều nhất mà đặt thua $=-1$: hợp lý hay đặt sai); ba lời giải hiện dần ((1) giảm, (2) nhãn, (3) đặt sai).
- **Ghi chú diễn giả:** câu 1: giá trị từ $\tfrac23$ xuống $\tfrac14$; câu 2: câu báo chỉ ra hành động cần chọn; câu 3: phạt thua có thể đổi nước được chọn sang nước chặn, còn với mục tiêu thắng trừ thua thì thua $=-1$ hợp lý.
- **Lý do:** câu hỏi tự kiểm tra của Tổng kết (CLAUDE.md học phần). **Liên kết:** ← kết quả chính; → bảy phần. **Mục tiêu:** M3, M4, M5, M6.
- **Quyết định:** sửa (tác giả 2027-01-03: bỏ "Tổng kết:" khỏi tiêu đề). `khainiem_lint` báo nhầm `KN-HOPCAUHOI` ở trang này (review-log).

#### `L01-6-09` Bảy phần của học phần (`#/6/5`)
- **Dữ liệu:** `data-buoc="tong-ket"`; hình `he-qua-cac-phan-deck-cum-base.svg` + `-l1` (bốn nhóm tình huống → việc cần làm → phần I–VII).
- **Mặt trang:** "Mỗi tình huống dưới đây đòi một cách giải riêng." và hình.
- **Ghi chú diễn giả:** giả thuyết đưa mọi mục tiêu về tìm chính sách có lợi tức kỳ vọng lớn nhất; phần I định nghĩa lại lợi tức khi phiên có thể vô hạn, II tính giá trị khi biết mô hình, III học không mô hình với gán công và thăm dò, IV hàm xấp xỉ, V chỉnh trực tiếp chính sách, VI học mô hình rồi lập kế hoạch, VII nhiều tác tử và phần thưởng không cho sẵn; Bài 02 mở phần I.
- **Lý do:** tổng quan học phần (tác giả: phần "các bài giảng của học phần" chuyển qua Tổng kết). **Liên kết:** ← câu hỏi tự kiểm tra; → bài tập về nhà. **Mục tiêu:** mục tiêu 9 của ghi chú (mục 1.2).
- **Quyết định:** sửa và chuyển từ mạch 6 cũ sang Tổng kết (2027-01-03: tiêu đề ngắn "Bảy phần của học phần" thay "Từ hệ quả đến bảy phần của học phần", dòng dẫn một dòng, hình nhóm). Ghi chú diễn giả 197 âm tiết (`NOTES150`).

#### `L01-6-11` Bài tập: cải tiến người chơi X học bảng (bỏ)
- **Quyết định:** bỏ (tác giả 2027-01-03: "bỏ slide này"). Bài tập 01.17 vẫn ở `exercises.md`, xếp ở mục "6. Tổng kết"; câu "Trùng trang chiếu" của bài bỏ; ô "01.17" ở "Bài tập về nhà" không còn tên ngắn.

#### `L01-7-04` Bài tập về nhà (`#/6/6`)
- **Dữ liệu:** `data-buoc="tong-ket"`; không hình.
- **Mặt trang:** liên kết "Bài tập · Ghi chú bài giảng"; bảng `Mục | Tệp bài tập | Ghi chú bài giảng`: 2. Tác tử, môi trường (—; 01.1; 01.2: nhận dạng tín hiệu); 3. Phần thưởng, lợi tức (—; 01.3: dãy có ghế; 01.4, 01.11); 4. Chính sách, giá trị, mô hình (01.14: tham lam; 01.15, 01.16; 01.5–01.8; 01.10: thế cờ cuối ván); 5. Giả thuyết, ứng dụng (—; 01.9; 01.12: Atari; 01.13); 6. Tổng kết (01.17; —).
- **Ghi chú diễn giả:** mỗi bài xếp vào mục cung cấp kiến thức cuối cùng nó cần; tên ngắn chỉ bài đã làm trên lớp; 01.14–01.17 là Sutton và Barto 1.3, 1.1, 1.2, 1.5; 01.10 ở mục 4 vì ba câu của ghi chú chỉ cần tác tử, chính sách, phần thưởng, giá trị.
- **Lý do:** trang bài tập về nhà của Tổng kết (CLAUDE.md học phần). **Liên kết:** ← bảy phần; → tài liệu. **Mục tiêu:** khung.
- **Quyết định:** sửa (gộp mạch 5–6: hàng theo mạch mới; kiểm chính xác: 01.10 về hàng 4 như `exercises.md`; tác giả bỏ trang 01.17: ô "01.17").

#### `L01-7-05` Tài liệu tham khảo (`#/6/7`)
- **Dữ liệu:** `data-buoc="tai-lieu"`; không hình.
- **Mặt trang:** năm dòng tài liệu (Sutton và Barto 2018; Tesauro, Silver, Mnih, Theocharous, Ouyang, Clark và Amodei; Hwangbo, Kendall, DeepSeek-AI; Bowling và cộng sự 2023; Skalse và cộng sự 2022, Abel và cộng sự 2021); "Bài 02: Giao diện tác tử–môi trường."
- **Ghi chú diễn giả:** thư mục đầy đủ từng nguồn và mục được dùng.
- **Lý do:** trang cuối (CLAUDE.md học phần). **Liên kết:** ← bài tập về nhà. **Mục tiêu:** khung.
- **Quyết định:** sửa (gộp mạch 5–6: thêm Hwangbo, Kendall, DeepSeek-AI).
## 4. Mật độ đo từng trang

Đo trên deck tác giả duyệt (2027-01-03). Cột "Diện tích" là phần khung chiếm chỗ theo `tools/deck/area_check.py --course rl-plan --all` ở 1280×720 (NT-RL-25: mục tiêu 55 %, trần 70 %, 85 % cho trang bảng); đây là trần áp dụng. Cột "Số" và "Nội dòng" lấy từ `deck_lint.py --course rl-plan --counts`, chỉ để tham khảo. Trang tiêu đề mạch và bìa không có số đếm.

Kết quả: 71 trang, trung vị diện tích 51 %, lớn nhất 74 % (`L01-7-02`, trang bảng, trần 85 %), 0 trang tràn, 0 trang vượt trần, 15 trang trên mục tiêu 55 %. Trung vị số đếm 56; 21 phát hiện của `deck_lint` (0 chặn bàn giao, 1 nghiêm trọng: `NOTECOPY` ở `L01-1-03`, mục 8).

| Trang | Tiêu đề | Diện tích | Trang bảng (trần 85 %) | Số | Nội dòng | Hình |
|---|---|---:|---|---:|---:|---|
| `L01-1-01` | Giới thiệu Học tăng cường | 19 % |  | — | — |  |
| `L01-1-03` | Mục tiêu học tập | 30 % | có | 60 | 0 |  |
| `L01-1-05` | Nội dung | 48 % | có | 0 | 0 | có |
| `L01-1-06` | Một ván Tic-tac-toe | 45 % |  | 41 | 0 | có |
| `L01-1-07` | Vấn đề trung tâm | 39 % |  | 34 | 0 | có |
| `L01-2-00` | Tác tử và Môi trường | 11 % |  | — | — |  |
| `L01-2-01` | Quyền quyết định | 36 % |  | 28 | 0 | có |
| `L01-2-02` | Tác tử | 44 % | có | 60 | 3 |  |
| `L01-2-03` | Ranh giới giữa tác tử và môi trường | 42 % | có | 32 | 0 | có |
| `L01-2-04` | Môi trường và vòng tương tác | 49 % |  | 53 | 3 | có |
| `L01-2-05` | Ví dụ: dãy tương tác của một ván | 42 % |  | 28 | 3 | có |
| `L01-2-06` | Trạng thái và quan sát | 47 % |  | 69 | 8 | có |
| `L01-2-06b` | Quan sát đầy đủ và quan sát một phần | 40 % |  | 33 | 1 | có |
| `L01-2-07` | Phân loại môi trường | 61 % | có | 46 | 6 |  |
| `L01-2-08` | Phần thưởng và nhãn | 34 % |  | 33 | 0 | có |
| `L01-2-09` | Tín hiệu học | 47 % |  | 36 | 0 | có |
| `L01-2-10` | So sánh: Học tăng cường và học có giám sát | 65 % | có | 78 | 0 | có |
| `L01-2-11` | Ba hệ thống Học tăng cường | 66 % | có | 71 | 0 |  |
| `L01-2-12` | Câu hỏi: ranh giới giữa tác tử và môi trường | 42 % |  | 67 | 0 | có |
| `L01-2-13` | Bài tập: nhận dạng tín hiệu học | 45 % |  | 91 | 0 |  |
| `L01-3-00` | Phần thưởng và lợi tức | 13 % |  | — | — |  |
| `L01-3-01` | Phần thưởng của một bước | 50 % |  | 55 | 7 | có |
| `L01-3-02` | Tính chất của phần thưởng | 39 % |  | 81 | 6 |  |
| `L01-3-03` | Nhận dạng phần thưởng | 61 % | có | 70 | 2 |  |
| `L01-3-04` | Phiên và phần thưởng trễ | 54 % |  | 34 | 2 | có |
| `L01-3-05` | Lợi tức | 60 % |  | 51 | 6 | có |
| `L01-3-06` | Câu hỏi: lợi tức ở cuối phiên | 39 % |  | 34 | 5 | có |
| `L01-3-07` | Hệ thức truy hồi của lợi tức | 62 % |  | 52 | 4 |  |
| `L01-3-07b` | Ví dụ: tính lùi lợi tức của robot | 65 % |  | 42 | 3 | có |
| `L01-3-08` | Cận trên của lợi tức | 52 % |  | 27 | 3 | có |
| `L01-3-08b` | Phiên không giới hạn độ dài | 39 % |  | 41 | 1 | có |
| `L01-3-09` | So sánh: phần thưởng và lợi tức | 65 % | có | 61 | 0 | có |
| `L01-3-10` | Bài tập: lợi tức trên dãy bốn ô có ghế | 38 % |  | 66 | 9 |  |
| `L01-4-00` | Chính sách, hàm giá trị và mô hình | 15 % |  | — | — |  |
| `L01-4-01` | Quy tắc chọn nước | 51 % | có | 73 | 1 | có |
| `L01-4-02` | Chính sách | 60 % |  | 70 | 3 |  |
| `L01-4-03` | Nhận dạng chính sách | 55 % | có | 49 | 0 | có |
| `L01-4-04` | Chính sách tất định | 62 % |  | 40 | 3 | có |
| `L01-4-05` | Thế cờ tốt đến đâu cho X | 60 % |  | 25 | 0 | có |
| `L01-4-06` | Hàm giá trị | 54 % |  | 73 | 10 |  |
| `L01-4-07` | Ví dụ: giá trị của thế cờ dưới ba chính sách | 53 % |  | 45 | 5 | có |
| `L01-4-09` | Hàm giá trị phụ thuộc luật của môi trường | 63 % |  | 89 | 2 | có |
| `L01-4-10` | Mô hình | 52 % |  | 63 | 8 | có |
| `L01-4-11` | Chính sách, giá trị và mô hình | 49 % |  | 18 | 0 | có |
| `L01-4-12` | Lập kế hoạch | 55 % |  | 45 | 1 | có |
| `L01-4-12b` | Khi mô hình sai | 51 % |  | 46 | 3 | có |
| `L01-4-13` | Có mô hình và phi mô hình | 62 % | có | 99 | 0 |  |
| `L01-4-14` | Câu hỏi: bảng tỉ lệ thắng | 27 % |  | 69 | 0 |  |
| `L01-4-15` | Bài tập: tham lam và thăm dò | 43 % |  | 85 | 5 | có |
| `L01-5-00` | Giả thuyết phần thưởng và ứng dụng của Học tăng cường | 24 % |  | — | — |  |
| `L01-6-01` | Giả thuyết phần thưởng | 57 % |  | 76 | 1 |  |
| `L01-6-02` | Khi giả thuyết hợp lý | 68 % | có | 100 | 3 |  |
| `L01-6-03` | Ví dụ: đổi cách mã hóa kết quả ván cờ | 59 % |  | 34 | 4 | có |
| `L01-6-04` | Ví dụ: đổi cách mã hóa kết quả ván cờ, bốn nước | 64 % |  | 42 | 2 | có |
| `L01-5-02` | Ứng dụng: trò chơi và quảng cáo | 64 % | có | 105 | 2 |  |
| `L01-5-04` | Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ | 60 % | có | 103 | 0 |  |
| `L01-5-01` | Ví dụ: mô tả InstructGPT bằng bốn thành phần | 52 % |  | 31 | 0 | có |
| `L01-6-05` | Khi phần thưởng đặt sai | 52 % |  | 41 | 0 | có |
| `L01-6-06` | Khi giả thuyết không hợp lý | 66 % |  | 93 | 2 | có |
| `L01-6-06b` | Khi giả thuyết không hợp lý, lợi tức kỳ vọng | 63 % |  | 82 | 2 |  |
| `L01-6-10` | Câu hỏi: phần thưởng và mục tiêu | 66 % | có | 77 | 0 |  |
| `L01-5-03` | Bài tập: học chơi trò chơi Atari từ ảnh màn hình | 48 % |  | 60 | 0 | có |
| `L01-6-12` | Bài tập tổng hợp: thế cờ cuối ván | 41 % |  | 72 | 4 | có |
| `L01-6-13` | Bài tập tổng hợp: thế cờ cuối ván, lời giải | 42 % |  | 56 | 3 | có |
| `L01-7-00` | Tổng kết | 7 % |  | — | — |  |
| `L01-7-01` | Các thành phần mô tả bài toán | 62 % |  | 60 | 0 | có |
| `L01-7-02` | Các kết quả chính | 74 % | có | 62 | 0 |  |
| `L01-7-03` | Câu hỏi tự kiểm tra | 43 % |  | 97 | 2 | có |
| `L01-6-09` | Bảy phần của học phần | 58 % |  | 10 | 0 | có |
| `L01-7-04` | Bài tập về nhà | 63 % | có | 48 | 0 |  |
| `L01-7-05` | Tài liệu tham khảo | 43 % | có | 72 | 0 |  |

Mười lăm trang trên mục tiêu 55 %, đều dưới trần 70 %: `L01-3-05` 60 %, `L01-3-07` 62 %, `L01-3-07b` 65 %, `L01-4-02` 60 %, `L01-4-04` 62 %, `L01-4-05` 60 %, `L01-4-09` 63 %, `L01-4-12` 55 %, `L01-6-01` 57 %, `L01-6-03` 59 %, `L01-6-04` 64 %, `L01-6-06` 66 %, `L01-6-06b` 63 %, `L01-7-01` 62 %, `L01-6-09` 58 %. Tác giả duyệt các trang này cùng deck; trang bảng `L01-2-07` 61 %, `L01-2-10` 65 %, `L01-2-11` 66 %, `L01-7-02` 74 % theo trần 85 %.

## 5. Hình dùng trên từng trang

Mọi tệp dưới đây có trong `2627-1/img/lec-01/` (105 tệp, kiểm ngày 2027-01-03). Các lớp `-l*`, `-b*`, `-t*` chồng lên tệp `-base` theo bước hiện.

| Trang | Tệp |
|---|---|
| `L01-1-05` Nội dung | `noi-dung-deck.svg` |
| `L01-1-06` Một ván Tic-tac-toe | `phan-loai-anh-so-sanh-deck.svg`, `the-co-p-tuan-tu-deck-base.svg`, `the-co-p-tuan-tu-deck-l1.svg`, `the-co-p-tuan-tu-deck-l2.svg`, `the-co-p-tuan-tu-deck-l3.svg` |
| `L01-1-07` Vấn đề trung tâm | `kinh-nghiem-p-deck.svg` |
| `L01-2-01` Quyền quyết định | `vong-tuong-tac-don-deck-base.svg`, `vong-tuong-tac-don-deck-l1-phan-hoi.svg`, `vong-tuong-tac-don-deck-l1.svg` |
| `L01-2-03` Ranh giới giữa tác tử và môi trường | `robot-than-deck.svg` |
| `L01-2-04` Môi trường và vòng tương tác | `vong-tuong-tac-don-deck-base.svg`, `vong-tuong-tac-don-deck-l2.svg`, `vong-tuong-tac-don-deck-t1.svg`, `vong-tuong-tac-don-deck-t2.svg`, `vong-tuong-tac-don-deck-t3.svg` |
| `L01-2-05` Ví dụ: dãy tương tác của một ván | `day-tuong-tac-p-q-deck-base.svg`, `day-tuong-tac-p-q-deck-l1.svg`, `day-tuong-tac-p-q-deck-l2.svg` |
| `L01-2-06` Trạng thái và quan sát | `trang-thai-quan-sat-deck-base.svg`, `trang-thai-quan-sat-deck-l1.svg`, `trang-thai-quan-sat-deck-l2.svg` |
| `L01-2-06b` Quan sát đầy đủ và quan sát một phần | `robot-four-cells-deck-ban-co.svg`, `robot-four-cells-deck-robot.svg` |
| `L01-2-08` Phần thưởng và nhãn | `nhan-thuong-p-deck-nhan.svg`, `nhan-thuong-p-deck-thuong.svg` |
| `L01-2-09` Tín hiệu học | `learning-signals-deck-nhom.svg` |
| `L01-2-10` So sánh: Học tăng cường và học có giám sát | `cay-khong-gap-q-deck.svg` |
| `L01-2-12` Câu hỏi: ranh giới giữa tác tử và môi trường | `robot-cau-hoi-deck.svg` |
| `L01-3-01` Phần thưởng của một bước | `vong-tuong-tac-don-deck-base-dai.svg`, `vong-tuong-tac-don-deck-l3.svg` |
| `L01-3-04` Phiên và phần thưởng trễ | `delayed-reward-deck-base.svg`, `delayed-reward-deck-l1.svg`, `delayed-reward-deck-l2.svg`, `delayed-reward-deck-l2b.svg` |
| `L01-3-05` Lợi tức | `delayed-reward-deck-l3.svg` |
| `L01-3-06` Câu hỏi: lợi tức ở cuối phiên | `truc-loi-tuc-deck-base.svg`, `truc-loi-tuc-deck-l2.svg` |
| `L01-3-07b` Ví dụ: tính lùi lợi tức của robot | `robot-tinh-lui-deck-base.svg`, `robot-tinh-lui-deck-l1.svg`, `robot-tinh-lui-deck-l2.svg`, `robot-tinh-lui-deck-l3.svg`, `robot-tinh-lui-deck-l4.svg` |
| `L01-3-08` Cận trên của lợi tức | `can-loi-tuc-deck.svg` |
| `L01-3-08b` Phiên không giới hạn độ dài | `robot-di-mai-deck.svg` |
| `L01-3-09` So sánh: phần thưởng và lợi tức | `cung-nuoc-4-deck.svg` |
| `L01-4-01` Quy tắc chọn nước | `ban-co-q-deck.svg` |
| `L01-4-03` Nhận dạng chính sách | `ban-co-q-deck.svg` |
| `L01-4-04` Chính sách tất định | `chinh-sach-hai-the-co-deck-base.svg`, `chinh-sach-hai-the-co-deck-l1.svg`, `chinh-sach-hai-the-co-deck-l2.svg` |
| `L01-4-05` Thế cờ tốt đến đâu cho X | `vong-tuong-tac-don-deck-l6-b1.svg`, `vong-tuong-tac-don-deck-l6-b2.svg`, `vong-tuong-tac-don-deck-l6-b3.svg`, `vong-tuong-tac-don-deck-l6-b4.svg`, `vong-tuong-tac-don-deck-l6.svg` |
| `L01-4-07` Ví dụ: giá trị của thế cờ dưới ba chính sách | `cay-mot-muc-q-deck-base.svg`, `cay-mot-muc-q-deck-l1.svg`, `cay-mot-muc-q-deck-l2.svg`, `cay-mot-muc-q-deck-l3.svg` |
| `L01-4-09` Hàm giá trị phụ thuộc luật của môi trường | `ban-co-luat-b-deck-base.svg`, `ban-co-luat-b-deck-l1.svg`, `ban-co-luat-b-deck-l2.svg` |
| `L01-4-10` Mô hình | `mo-hinh-mot-buoc-deck.svg` |
| `L01-4-11` Chính sách, giá trị và mô hình | `ba-vai-tro-q-p-deck-base.svg`, `ba-vai-tro-q-p-deck-l1.svg`, `ba-vai-tro-q-p-deck-l2.svg` |
| `L01-4-12` Lập kế hoạch | `ban-co-luat-b-deck-base.svg`, `lap-ke-hoach-deck-base.svg`, `lap-ke-hoach-deck-l1.svg`, `lap-ke-hoach-deck-l2.svg`, `lap-ke-hoach-deck-l3.svg` |
| `L01-4-12b` Khi mô hình sai | `ban-co-luat-b-deck-base.svg`, `khi-mo-hinh-sai-deck-base.svg`, `khi-mo-hinh-sai-deck-l1.svg`, `khi-mo-hinh-sai-deck-l2.svg`, `khi-mo-hinh-sai-deck-l3.svg` |
| `L01-4-15` Bài tập: tham lam và thăm dò | `ban-co-p-deck.svg` |
| `L01-6-03` Ví dụ: đổi cách mã hóa kết quả ván cờ | `cay-p-phay-x6-deck-l1.svg`, `cay-p-phay-x6-deck-l2.svg`, `cay-p-phay-x6-deck.svg` |
| `L01-6-04` Ví dụ: đổi cách mã hóa kết quả ván cờ, bốn nước | `ban-co-p-phay-deck.svg` |
| `L01-5-01` Ví dụ: mô tả InstructGPT bằng bốn thành phần | `instructgpt-vong-tuong-tac-deck-base.svg`, `instructgpt-vong-tuong-tac-deck-l1.svg`, `instructgpt-vong-tuong-tac-deck-l2.svg`, `instructgpt-vong-tuong-tac-deck-l3.svg`, `instructgpt-vong-tuong-tac-deck-l4.svg` |
| `L01-6-05` Khi phần thưởng đặt sai | `dat-sai-deck-base.svg`, `dat-sai-deck-l1.svg` |
| `L01-6-06` Khi giả thuyết không hợp lý | `mat-phang-thua-thang-deck-base.svg`, `mat-phang-thua-thang-deck-l1.svg`, `mat-phang-thua-thang-deck-l2.svg`, `mat-phang-thua-thang-deck-l3.svg` |
| `L01-5-03` Bài tập: học chơi trò chơi Atari từ ảnh màn hình | `bon-khung-atari-deck-l1.svg`, `bon-khung-atari-deck-l2.svg`, `bon-khung-atari-deck.svg` |
| `L01-6-12` Bài tập tổng hợp: thế cờ cuối ván | `ban-co-p-hai-phay.svg` |
| `L01-6-13` Bài tập tổng hợp: thế cờ cuối ván, lời giải | `p-hai-phay-loi-giai-deck-base.svg`, `p-hai-phay-loi-giai-deck-l1.svg`, `p-hai-phay-loi-giai-deck-l2.svg`, `p-hai-phay-loi-giai-deck-l3.svg`, `p-hai-phay-loi-giai-deck-l4.svg` |
| `L01-7-01` Các thành phần mô tả bài toán | `vong-tuong-tac-tong-ket-v3-deck-base.svg`, `vong-tuong-tac-tong-ket-v3-deck-l1.svg`, `vong-tuong-tac-tong-ket-v3-deck-l2.svg`, `vong-tuong-tac-tong-ket-v3-deck-l3.svg`, `vong-tuong-tac-tong-ket-v3-deck-l4.svg` |
| `L01-7-03` Câu hỏi tự kiểm tra | `ban-co-luat-b-deck-base.svg` |
| `L01-6-09` Bảy phần của học phần | `he-qua-cac-phan-deck-cum-base.svg`, `he-qua-cac-phan-deck-cum-l1.svg` |

## 6. Số trang và thời lượng

| Mạch | Trang tiêu đề | Trang nội dung | Cộng | Phút |
|---|---:|---:|---:|---:|
| 1. Mở đầu | 0 | 5 | 5 | 8 |
| 2. Tác tử và Môi trường | 1 | 14 | 15 | 24 |
| 3. Phần thưởng và lợi tức | 1 | 12 | 13 | 21 |
| 4. Chính sách, hàm giá trị và mô hình | 1 | 15 | 16 | 27 |
| 5. Giả thuyết phần thưởng và ứng dụng của Học tăng cường | 1 | 14 | 15 | 28 |
| 6. Tổng kết | 1 | 6 | 7 | 12 |
| **Cộng** | **5** | **66** | **71** | **120** |

Thời lượng trong mạch: trang tiêu đề 0,5 phút; trang định nghĩa, trang nhận dạng và trang bảng 1,5–2 phút; trang ví dụ tính tay (`L01-2-05`, `L01-3-07b`, `L01-4-07`, `L01-6-03`, `L01-6-04`) 2,5–3 phút; trang câu hỏi 1,5 phút; trang bài tập 1 phút (bài làm thêm thuộc 30 phút luyện tập ngoài deck); bài tổng hợp hai trang 4 phút. Mạch 5 dài nhất vì có ví dụ tính tay hai trang, ba trang ứng dụng và bài tổng hợp. Bìa tính vào mạch 1.

## 7. Lệch so với dàn ý, quy tắc và deck trước

1. **71 trang, sáu mạch** thay vì 72 trang, bảy mạch của storyboard trước: tác giả gộp mạch 5 "Ứng dụng của Học tăng cường" và mạch 6 "Giả thuyết phần thưởng và các phần của học phần" thành mạch 5 "Giả thuyết phần thưởng và ứng dụng của Học tăng cường" (2027-01-03). Bỏ bảy trang, thêm sáu trang (mục 3 và `dong-bo-storyboard-2027-01-03.md`).
2. **Mã trang giữ theo lịch sử:** mạch 5 dùng `L01-5-…` và `L01-6-…`, mạch 6 dùng `L01-7-…` và `L01-6-09`; hash theo vị trí (`#/h/v`, đếm từ 1). Mã có hậu tố `b` (`L01-2-06b`, `L01-3-07b`, `L01-3-08b`, `L01-4-12b`, `L01-6-06b`) là trang thêm hay tách trong lượt 2027-01-03.
3. **Không có trang "Tiên quyết và quy ước"** (tác giả 2027-01-02, NT-RL-21): quy ước nằm ở ghi chú diễn giả của trang dùng đến nó (mục `L01-1-02`).
4. **Sáu mục tiêu là khái niệm**, một trang (NT-RL-22; tác giả 2027-01-02/03), thay chín mục tiêu động từ trên hai trang; ghi chú giữ chín mục tiêu (mục 1.2).
5. **Trần mật độ theo diện tích** (NT-RL-25, `area_check.py`) thay trần số đếm; trung vị số đếm 56 vượt trần deck 35 của `deck_lint` và chỉ để tham khảo (mục 4).
6. **Không có tên bảng cờ $p$, $q$, $p'$, $p''$ trên mặt trang** (NT-RL-26: trang tự đủ): mỗi trang vẽ hay tả lại thế cờ; tên $s$, $s'$ chỉ dùng trong trang đã có hình. Ghi chú bài giảng và ghi chú diễn giả giữ tên $p$, $q$, $p'$, $p''$.
7. **Nhãn "Định nghĩa." chỉ cho định nghĩa hình thức** (NT-RL-27 c): `L01-2-04`, `L01-2-06`, `L01-2-09` là mô tả, không nhãn; các trường hợp hỏng dùng trang "Khi …" (`L01-4-12b`, `L01-6-05`, `L01-6-06`).
8. **Liên hệ thực tế là bảng chung mỗi mạch** (`L01-2-11`, `L01-3-09`, `L01-4-13`) và ba trang ứng dụng ở mạch 5 (`L01-5-02`, `L01-5-04`, `L01-5-01`), theo khung bảng cố định `Tác tử | Môi trường | Hành động | Phần thưởng`.
9. **Trang bài tập của mạch 2, 3, 5** dùng bài của ghi chú (01.2, 01.3, 01.12), vì `exercises.md` không có bài ở ba mạch đó (NT-RL-14 b10 lệch, như storyboard trước).
10. **Bài tổng hợp** (ghi chú 01.10) ở cuối mạch 5, vì câu (d) cần đổi mã hóa; ở "Bài tập về nhà", 01.10 xếp mục 4 như `exercises.md` vì ba câu của ghi chú chỉ cần kiến thức mạch 2–4.
11. **"Bảy phần của học phần"** chuyển vào Tổng kết (tác giả 2027-01-03); NT15 cấm khái niệm mới ở Tổng kết, nên trang bài toán chọn lặp lại một bước bị bỏ, định nghĩa ở lại ghi chú.
12. **Bảng "Các kết quả chính"** dùng cột "Giả thiết" (tác giả 2027-01-03), không "Giả thiết không được bỏ" như mẫu của `CLAUDE.md` học phần; bảy hàng gồm cả hai loại chính sách.
13. **Không có trang "Vấn đề trung tâm" trong Tổng kết:** câu trả lời có điều kiện nằm ở `L01-7-01` "Các thành phần mô tả bài toán".
14. **Thuật ngữ** theo VP-RL-12: "phiên" (episode), "bước" (một lần chuyển trạng thái); "chuyển" chỉ là động từ. "Giả thuyết không hợp lý" thay "giả thuyết gặp khó"; "Khi giả thuyết hợp lý" thay "Khi giả thuyết áp dụng được" trên trang (ghi chú §5.2 giữ tên cũ, mục 8).

## 8. Điểm cho điều phối viên và tác giả

1. **Câu hỏi trung tâm lệch ghi chú:** deck hỏi "Bài toán ra quyết định tuần tự được mô tả bằng những thành phần nào?", đoạn dẫn của ghi chú còn "bài toán của Học tăng cường được mô tả bằng những thành phần nào?".
2. **Mục tiêu 9 của ghi chú** (nối hệ quả của giả thuyết với các phần của học phần) không có mục trên trang mục tiêu; chỉ "Bảy phần của học phần" phục vụ nó.
3. **`deck_lint` báo `NOTECOPY` nghiêm trọng ở `L01-1-03`:** mục "Giả thuyết phần thưởng và ứng dụng của Học tăng cường" trùng tiêu đề §5 của ghi chú. Mục này là lời tác giả và là tên khái niệm, nên có thể là báo nhầm của quy tắc chép câu 8 từ.
4. **Tên lệch giữa deck và tài liệu:** tiêu đề trang `L01-4-15` "Bài tập: tham lam và thăm dò", tiêu đề Bài tập 01.14 ở `exercises.md` "Chơi luôn tham lam"; mạch 2 "Tác tử và Môi trường", ghi chú §2 "Tác tử, môi trường và tín hiệu học"; trang `L01-6-02` "Khi giả thuyết hợp lý", ghi chú §5.2 "Khi giả thuyết áp dụng được".
5. **`STRUCT` ở "Nội dung"** (0 mục, 6 mạch) là báo nhầm vì danh sách mạch nằm trong hình `noi-dung-deck.svg`.
6. **`LABEL` ở `L01-4-05`** ("Nhận xét:" có dấu hai chấm) giữ theo lời tác giả; báo nhầm `KN-HOPCAUHOI` ở `L01-7-03` đã sửa trong `khainiem_lint` (chỉ xét tiêu đề "Câu hỏi:").
7. **`LINE20`** ở chín trang và **`NOTES150`** ở chín trang là mức trung bình; tác giả duyệt deck với các trang này.
8. **Chín tệp SVG không còn nơi dùng** (`mo-hinh-sai-deck-{base,l1,l2}.svg`, `vong-tuong-tac-deck-{base,l1,…,l4}.svg`, `so-do-neo-slide.svg` của `lec-01`; deck Bài 11 dùng bản trong `img/lec-11/`) đã xóa ngày 2027-01-03 (bản lưu ngoài repo).

## 9. Bài học từ lượt duyệt Bài 01

- **Mỗi trang một ý chính, câu đọc được thành lời:** tác giả tách trang thay vì nén chữ (`L01-2-06` → `L01-2-06b`, `L01-3-08` → `L01-3-08b`, `L01-4-12` → `L01-4-12b`, `L01-6-06` → `L01-6-06b`).
- **Trang tự đủ:** nhắc lại đại lượng trên trang dùng nó ("Nhắc lại:" ở `L01-4-06`, `L01-4-10`), vẽ lại thế cờ thay vì gọi tên $p$, $q$.
- **Khái niệm trước ví dụ của nó:** lập kế hoạch đứng riêng rồi mới tới mô hình sai; giả thuyết phát biểu rồi mới tới ứng dụng và trường hợp hỏng.
- **Tiêu đề gọi tên đối tượng của trang:** "Quyền quyết định", "Phân loại môi trường", "Các kết quả chính"; bỏ tiền tố "Tổng kết:" khi trang đã nằm trong mạch Tổng kết.
- **Hình hiện theo lời giảng:** lớp hình cùng bước với dòng chữ hay hàng bảng nó minh họa (`L01-3-07b`, `L01-4-05`, `L01-6-13`).

## Hình

Mọi hình deck dùng đã vẽ xong; 105 tệp deck dùng đều có trong `2627-1/img/lec-01/` (117 tệp sau khi xóa các tệp không dùng, kiểm ngày 2027-01-03; danh sách từng trang ở mục 5). Tệp trong thư mục mà deck không dùng:

| Tệp | Nơi dùng |
|---|---|
| `ban-co-p.svg`, `ban-co-p-phay.svg`, `cay-tro-choi-p.svg`, `cay-mot-muc-q-deck.svg`, `chinh-sach-long-nhau-deck.svg`, `delayed-reward.svg`, `he-qua-cac-phan-deck.svg`, `learning-signals.svg`, `mo-hinh-sai-deck.svg`, `robot-four-cells.svg`, `vong-tuong-tac-deck.svg` | ghi chú bài giảng |
| `course-map.svg` | `2627-1/index.html` |
