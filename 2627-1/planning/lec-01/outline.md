# Dàn ý Bài 01: Giới thiệu Học tăng cường (đồng bộ với deck tác giả duyệt, 2027-01-03)

Bản kế hoạch G1 của lượt dựng lại 2026-12-26 (`planning/quy-trinh-dung-bai.md` mục 3), đồng bộ ngày 2027-01-03 với deck tác giả đã duyệt (71 trang, sáu mạch) và với ghi chú sau lượt GC-RL-24. Bản ngay trước lượt đồng bộ lưu ở `scratchpad/outline.before-duyet01.md` của phiên; các bản cũ hơn còn trong lịch sử git. Kế hoạch từng trang ở `storyboard.md`; danh sách thay đổi của lượt đồng bộ ở `dong-bo-storyboard-2027-01-03.md`.

**Căn cứ.**
- Quy định của tác giả ngày 2026-12-26 (nhật ký yêu cầu thay đổi hàng 81–89):
  - GC-RL-22: Bài 01 chỉ làm rõ bối cảnh, ứng dụng và các phần của học phần; có phần giả thuyết phần thưởng; chính sách tất định là trường hợp con của chính sách ngẫu nhiên;
  - GC-RL-23, NT-RL-19: khung trình bày khái niệm, cả tám khái niệm của Bài 01 ở tầng đầy đủ;
  - NT-RL-8: bìa không có dòng luận điểm;
  - NT-RL-18: cụm khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch.
- Quy định của tác giả ngày 2027-01-02 và 2027-01-03, áp khi duyệt Bài 01: NT-RL-21 (không có trang tiên quyết), NT-RL-22 (mục tiêu là danh sách khái niệm), NT-RL-25 (trần diện tích), NT-RL-26 (trang tự đủ), NT-RL-27 (trang và cụm khái niệm), NT-RL-28 (trang công thức và ví dụ), GC-RL-24 (điểm mới trên deck vào ghi chú cùng lượt), VP-RL-12 (phiên, bước); gộp mạch 5 và mạch 6 cũ thành mạch "Giả thuyết phần thưởng và ứng dụng của Học tăng cường".
- Quy định có sẵn: GC-RL-1, GC-RL-4, GC-RL-20 (Bài 01–03), GC-RL-21, NT-RL-13, NT-RL-15, VP-RL-11, BT-RL-1; `tools/courses/rl-plan/luat-co-dinh.md`.
- Quyết định G1 của điều phối viên: `scratchpad/lec01/quyet-dinh-g1.md`. Mọi quyết định ở đó thắng kế hoạch `scratchpad/lec01/ke-hoach-bai01.md`.
- Khung khái niệm, tám bảng: `scratchpad/lec01/khung-khai-niem.md` mục 3. Bảng ở mục 3 dưới đây đã sửa theo quyết định G1: không có chiết khấu, giá trị viết bằng kỳ vọng, bỏ nhầm lẫn không có nguồn.
- Kiểm nguồn: `scratchpad/lec01/phan-tich-nguon.md` (2026-12-26). Chỉ dùng nhận định đã kiểm; mọi trang ghi theo bản in.
- Số liệu: `scratchpad/lec01/so-lieu.py`, `so-lieu.md` (mọi `assert` đạt). Mọi số ở mục 4 lấy từ đó; các số thêm ngày 2027-01-03 (luật B, chính sách trộn) tính lại trong lượt đồng bộ.
- Giáo trình: Sutton và Barto (2018), Chương 1 (§1.1–1.4 cho bối cảnh, ví dụ, thành phần; §1.5 cho Tic-tac-toe và bài tập 1.1–1.5); §3.1–3.2 ở mức trực quan; Chương 16 cho ứng dụng.

**Ranh giới Bài 01 / Bài 02 (đã chốt).**
- Bài 01 không có thuật toán học: không có cập nhật sai phân thời gian, không có nước ε-tham lam, không có định lý hội tụ, không có phân tích một bước.
- Bài 01 không có chiết khấu. Lợi tức là tổng trên phiên hữu hạn, $T\le L$.
- Bài 01 chỉ có chính sách trên trạng thái, trên Tic-tac-toe quan sát đầy đủ. Một câu nói rằng khi quan sát không đủ, chính sách dùng lịch sử.
- Bài 02 nhắc lại Định nghĩa 01.2, 01.3, 01.7–01.13, 01.15, 01.17 bằng "Nhắc lại:" và mở rộng sang quỹ đạo vô hạn, tính Markov, hàm động lực, lợi tức chiết khấu, $q_\pi$.
- Định nghĩa 02.12 đổi thành "Nhận xét 02.12 (Chính sách trên MDP)", giữ số, nhắc Định nghĩa 01.11–01.12 (mục 7).

**Không dùng trong phần sinh viên đọc:** câu chỉ tới bài sau kiểu "sẽ học ở…" (VP20). Trang "Bảy phần của học phần" và mục "Các hệ quả của giả thuyết và các phần của học phần" của ghi chú là nội dung của bài, nên được phép.

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.1 Câu hỏi trung tâm (một ý)

**Bài toán ra quyết định tuần tự được mô tả bằng những thành phần nào?** (deck, trang "Vấn đề trung tâm", tác giả 2027-01-02/03; đoạn dẫn của ghi chú còn câu "bài toán của Học tăng cường được mô tả bằng những thành phần nào?", mục 11, điểm 13)

- Trang "Vấn đề trung tâm" của deck: dòng "Bài toán: đưa ra chuỗi quyết định tuần tự nhưng chỉ biết kết quả qua kinh nghiệm." và hộp "Câu hỏi:" chỉ có câu trên (TB20, NT11).
- Câu trả lời của từng mạch đặt ở ghi chú diễn giả. Câu trả lời cả bài đặt ở trang "Các thành phần mô tả bài toán" của mạch Tổng kết.
- Đoạn dẫn của ghi chú (GC16, GC-RL-1) nêu câu hỏi cùng năm nhóm đối tượng chính:
  - tác tử, môi trường và vòng tương tác;
  - phần thưởng và lợi tức;
  - chính sách, hàm giá trị và mô hình;
  - giả thuyết phần thưởng;
  - các phần của học phần.
- Bìa (NT-RL-8 bản 2026-12-26) gồm: "Học tăng cường và lập kế hoạch · Bài 01", "Giới thiệu Học tăng cường", "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội", "Năm học 2026–2027, học kỳ 1". Không có dòng luận điểm.

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Một ván Tic-tac-toe là chuỗi quyết định–phản ứng: X chọn nước, O phản ứng, mỗi nước đổi lựa chọn về sau, và thắng thua chỉ biết khi hết ván; X không biết cách O chơi, chỉ thu thập được các ván cũ.
2. Người chơi X là tác tử; bàn cờ, luật chơi và người chơi O là môi trường. Môi trường chuyển trạng thái và sinh phần thưởng theo động lực của nó; tác tử chỉ nhận quan sát và phần thưởng. Ván X 4, O 1, X 6 cho hai hàng $(p,4,0)$, $(q,6,1)$ của dãy $O_t, A_t, R_{t+1}$.
3. Hai ván cùng $R_1=0$, nên phần thưởng của bước đầu không phân biệt nước 1 (thua) với nước 4 (thắng). Lợi tức $G_0$ bằng $0$ ở ván thua và $1$ ở ván thắng, nên phân biệt được.
4. Một chính sách chọn nước ở mọi thế cờ. Ở thế cờ hai ô trống, chọn đều cho giá trị $\tfrac12$, chính sách "thắng ngay nếu được" cho giá trị $1$. Ở thế cờ bốn ô trống, giá trị của cùng chính sách là $\tfrac23$ khi O chọn đều và $\tfrac14$ khi O thắng ngay hay chặn, nên muốn tính trước giá trị thì X cần mô hình; mô hình sai làm X chọn ô 1 thay ô 9.
5. Mọi ví dụ trên đều lấy mục tiêu là kỳ vọng của tổng phần thưởng. Giả thuyết phần thưởng hợp lý với nhiều mục tiêu và tám ứng dụng thật, và hỏng theo hai cách: phần thưởng đặt sai, hoặc mục tiêu có ngưỡng mà không phần thưởng nào biểu diễn được. Các tình huống giả thuyết để lại chia học phần thành bảy phần.

### 1.3 Mục tiêu học tập

**Deck**: một trang (NT-RL-22; tác giả 2027-01-02, bổ sung 2027-01-03). Trang mở bằng "Sau bài này, sinh viên nắm được các khái niệm sau:" và sáu mục là tên khái niệm. Bảng mục tiêu → trang → bài tập ở `storyboard.md` mục 1.3.

| # | Mục trên trang | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---|---|
| M1 | Bài toán ra quyết định tuần tự | 1 (và Tổng kết) | 01.2 (d); 01.17 |
| M2 | Tác tử và môi trường | 2 | 01.1, 01.10; 01.15 |
| M3 | Phần thưởng, lợi tức tích lũy | 2, 3 | 01.2, 01.3, 01.4, 01.11 |
| M4 | Luật của môi trường (động lực) và mô hình của tác tử | 2, 4 | 01.1, 01.7, 01.8, 01.12, 01.13; 01.15 |
| M5 | Chính sách và giá trị của chính sách | 4 | 01.5, 01.6, 01.10; 01.14, 01.16 |
| M6 | Giả thuyết phần thưởng và ứng dụng của Học tăng cường | 5 | 01.9, 01.12, 01.13; 01.17 |

**Ghi chú** (chín mục tiêu, mỗi dòng động từ + đối tượng; nguyên văn ở ghi chú):

1. Mô tả một bài toán ra quyết định bằng tác tử, môi trường, trạng thái, quan sát, hành động; chỉ ra ranh giới tác tử–môi trường. (M2, M4)
2. Phân biệt phần thưởng với nhãn của học có giám sát và với dữ liệu không nhãn. (M3)
3. Viết phần thưởng của từng bước; tính lợi tức của một phiên hữu hạn bằng hệ thức truy hồi. (M3)
4. Kiểm một quy tắc chọn hành động có phải chính sách không; viết chính sách tất định dưới dạng phân phối. (M5)
5. Tính giá trị của một trạng thái dưới một chính sách bằng liệt kê; phân biệt giá trị với phần thưởng. (M5)
6. Phân biệt mô hình với hàm giá trị và chính sách; giải thích vì sao mô hình sai dẫn tới lựa chọn sai. (M4)
7. Chỉ ra tác tử, môi trường, hành động và phần thưởng của một hệ thống Học tăng cường thực tế. (M6)
8. Phát biểu giả thuyết phần thưởng; phân biệt phần thưởng đặt sai với mục tiêu giả thuyết không biểu diễn được. (M6)
9. Nối mỗi hệ quả của giả thuyết với một phần của học phần. (trang "Bảy phần của học phần"; không có mục riêng trên trang mục tiêu)

### 1.4 Khung lý thuyết chung

- **Bài toán trung tâm:** như 1.1.
- **Đối tượng chung:**
  - tác tử, môi trường;
  - bước $t=0,1,\dots$, thời điểm kết thúc $T\le L$;
  - trạng thái $S_t\in\mathcal S$ hữu hạn, quan sát $O_t$, lịch sử $H_t$;
  - hành động $A_t\in\mathcal A(S_t)$;
  - động lực (dynamics): $(S_{t+1},R_{t+1})=f(S_t,A_t)$ khi luật tất định, $(S_{t+1},R_{t+1})\sim P(\cdot\mid S_t,A_t)$ khi luật ngẫu nhiên; quan sát $O_t=S_t$, $O_t=h(S_t)$ hay $O_t\sim Q(\cdot\mid S_t)$;
  - phần thưởng $R_{t+1}$ với $\lvert R_t\rvert\le R_{\max}$;
  - lợi tức $G_t=R_{t+1}+\dots+R_T$, $G_T=0$;
  - chính sách $\pi(a\mid s)$, chính sách tất định $\pi(s)\in\mathcal A(s)$;
  - giá trị $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$;
  - mô hình của tác tử: hàm $\hat f(S_t,A_t)$ hay phân phối $\hat P(\cdot\mid S_t,A_t)$, dự báo $(S_{t+1},R_{t+1})$ từ $(S_t,A_t)$; dấu mũ phân biệt mô hình với động lực thật;
  - trên mạch 5: $\pi\succ\pi'$ (xếp theo mục tiêu), mã hóa kết quả $(1,0,r_l)$, $P_w(a)$, $P_l(a)$, chính sách trộn $\pi_{\text{trộn}}$.
- **Giả thiết:**
  - các tập hữu hạn;
  - phiên hữu hạn, $T\le L$, không chiết khấu;
  - luật của môi trường không đổi trong một bài toán;
  - quan sát đầy đủ trên Tic-tac-toe; quan sát một phần chỉ trên robot dọn dãy bốn ô.
- **Chuỗi khái niệm:** bài toán ra quyết định tuần tự → tác tử, môi trường, vòng tương tác → trạng thái, quan sát, động lực → tín hiệu học (phần thưởng và nhãn) → phần thưởng của một bước → phiên, phần thưởng trễ → lợi tức, hệ thức truy hồi, cận trên → chính sách ngẫu nhiên, tất định → hàm giá trị (phụ thuộc chính sách và luật) → mô hình, lập kế hoạch, mô hình sai → giả thuyết phần thưởng → khi hợp lý, ứng dụng, khi đặt sai, khi không hợp lý → bảy phần của học phần.
- **Sơ đồ vòng tương tác** (TB2, NT-RL-19): bản rút gọn `vong-tuong-tac-don-deck-*` (hai khối "tác tử", "môi trường", mũi tên hành động, quan sát và phần thưởng; mỗi cụm tô phần của mình) ở các trang mở cụm; bản đủ `vong-tuong-tac-tong-ket-v3-deck-*` (ba ô chính sách, giá trị, mô hình trong khối tác tử; dòng lợi tức dưới vòng) chỉ ở trang "Các thành phần mô tả bài toán". Mũi tên và nhãn quan sát $O_{t+1}$ cùng màu với phần thưởng $R_{t+1}$ (NT25, NT32; tác giả 2027-01-02/03).

## 2. Bố cục mạch (GC-RL-22, GC-RL-23, NT-RL-19; bài không có thuật toán)

Bài 01 không có bài toán–thuật toán theo mười bước của NT-RL-14. Mạch 1 làm bước 1–2 (bài toán, ví dụ). Các mạch 2–4 trình bày tám khái niệm theo khung GC-RL-23, NT-RL-19, NT-RL-27. Mạch 5 phát biểu giả thuyết phần thưởng, xét khi nào nó hợp lý, mô tả ứng dụng có nguồn và hai trường hợp giả thuyết hỏng. Mạch 6 là "Tổng kết", có trang "Bảy phần của học phần". Không có mạch "Phụ lục". `order_check.py` miễn cho Bài 01, lý do ghi trong `review-log.md` (quyết định G1).

| Mạch | Trang tiêu đề | Tên mạch (h2) | `p.strand-keys` (NT-RL-18) | Ghi chú | Trang |
|---|---|---|---|---|---:|
| 1 | — (bìa `L01-1-01`) | Mở đầu | — | `## 1. Bài toán quyết định tuần tự` | 5 |
| 2 | `L01-2-00` (`#/2/1`) | Tác tử và Môi trường | quan hệ tác tử – môi trường · trạng thái và quan sát · phần thưởng và nhãn | `## 2. Tác tử, môi trường và tín hiệu học` | 15 |
| 3 | `L01-3-00` (`#/3/1`) | Phần thưởng và lợi tức | phần thưởng của một bước · phiên và phần thưởng trễ · lợi tức và hệ thức truy hồi · cận trên của lợi tức | `## 3.` | 13 |
| 4 | `L01-4-00` (`#/4/1`) | Chính sách, hàm giá trị và mô hình | chính sách ngẫu nhiên và tất định · giá trị của chính sách · mô hình và lập kế hoạch | `## 4.` | 16 |
| 5 | `L01-5-00` (`#/5/1`) | Giả thuyết phần thưởng và ứng dụng của Học tăng cường | giả thuyết phần thưởng · mục tiêu viết được bằng phần thưởng · các ứng dụng của Học tăng cường · phần thưởng đặt sai và mục tiêu khó biểu diễn | `## 5.` cùng tên; `## Tình huống áp dụng và ứng dụng` | 15 |
| 6 | `L01-7-00` (`#/6/1`) | Tổng kết | Bài toán ra quyết định tuần tự · Kết quả chính · Tổng quan học phần | `## Các hệ quả của giả thuyết và các phần của học phần`, `## Tóm tắt chương`, `## Bài tập củng cố` | 7 |
| | | | | **Tổng** | **71** |

71 ≤ 72 (NT-RL-15(a)); sáu mạch. Mã trang giữ theo lịch sử: mạch 5 dùng cả `L01-5-…` và `L01-6-…`, mạch 6 dùng `L01-7-…` và `L01-6-09`; hash theo vị trí.

Cụm khóa không có số, không có đối tượng của ví dụ, không có mệnh đề (NT-RL-18). Ghi chú diễn giả của mỗi trang tiêu đề mạch nêu kết quả kế thừa, việc của mạch, kết quả trao đi.

**Mỗi cụm khái niệm** (NT-RL-19, NT-RL-27; không có trang tiêu đề hay trang tổng kết riêng cho từng khái niệm):

| Trang của cụm | Thành phần GC-RL-23 | Hình |
|---|---|---|
| mở cụm (tình huống) | nhu cầu trên ví dụ xuyên suốt; thường là "Nhận xét." với hai mục | sơ đồ vòng tương tác, phần của khái niệm được tô, hoặc bàn cờ |
| định nghĩa | "Định nghĩa." chỉ cho định nghĩa hình thức; mô tả không có nhãn; bảng `Ký hiệu \| Nghĩa \| Ở Tic-tac-toe` khi có ký hiệu | — |
| nhận dạng | bảng `… \| Thuộc …? \| Lý do`, mỗi hàng phi ví dụ vi phạm một điều của định nghĩa | bàn cờ khi cần |
| tính chất, phân loại, "Khi …" | tính chất có phép kiểm số; trường hợp hỏng có trang riêng "Khi …" | bảng hoặc hình nhỏ |
| liên hệ thực tế | một bảng hệ thống thật mỗi mạch, dòng nguồn trên trang | — |

### Mạch 1. Mở đầu (khung NT11, 5 trang)

| Trang | Tiêu đề | Bước | Ghi chú |
|---|---|---|---|
| `L01-1-01` | Giới thiệu Học tăng cường | bìa | — |
| `L01-1-03` | Mục tiêu học tập | mục tiêu (sáu khái niệm) | Mục tiêu học tập |
| `L01-1-05` | Nội dung | nội dung (hình năm khối 2–6) | — |
| `L01-1-06` | Một ván Tic-tac-toe | bài toán, đối chứng phân loại ảnh | §1.1, Ví dụ 01.1, Nhận xét 01.1 |
| `L01-1-07` | Vấn đề trung tâm | vấn đề, "Câu hỏi:" | đoạn dẫn |

Trang `L01-1-02` "Tiên quyết và quy ước" và `L01-1-04` (trang mục tiêu thứ hai) bị bỏ (tác giả 2027-01-02).

### Mạch 2. Tác tử và Môi trường (15 trang)

| Trang | Tiêu đề | Cụm, bước | Ghi chú |
|---|---|---|---|
| `L01-2-00` | Tác tử và Môi trường | tiêu đề mạch | — |
| `L01-2-01` | Quyền quyết định | tác tử: tình huống | §2.1 |
| `L01-2-02` | Tác tử | tác tử: định nghĩa, bảng ký hiệu | Định nghĩa 01.2 |
| `L01-2-03` | Ranh giới giữa tác tử và môi trường | tác tử: nhận dạng | §2.1 |
| `L01-2-04` | Môi trường và vòng tương tác | môi trường: mô tả | Định nghĩa 01.2 |
| `L01-2-05` | Ví dụ: dãy tương tác của một ván | môi trường: ví dụ tính tay của mạch | Ví dụ 01.3 |
| `L01-2-06` | Trạng thái và quan sát | trạng thái, quan sát, động lực | Định nghĩa 01.3 |
| `L01-2-06b` | Quan sát đầy đủ và quan sát một phần | phân loại theo quan sát | Ví dụ 01.2, Nhận xét 01.4 |
| `L01-2-07` | Phân loại môi trường | phân loại hai trục ($f$/$P$, $h$/$Q$) | §2.2 |
| `L01-2-08` | Phần thưởng và nhãn | tín hiệu học: tình huống | §2.3 |
| `L01-2-09` | Tín hiệu học | tín hiệu học: mô tả ba dạng | Định nghĩa 01.5 |
| `L01-2-10` | So sánh: Học tăng cường và học có giám sát | tín hiệu học: tính chất | Nhận xét 01.6 |
| `L01-2-11` | Ba hệ thống Học tăng cường | liên hệ thực tế | Tình huống 01.1, 01.2, 01.7 |
| `L01-2-12` | Câu hỏi: ranh giới giữa tác tử và môi trường | "Câu hỏi:" của mạch | câu tự kiểm tra §2 |
| `L01-2-13` | Bài tập: nhận dạng tín hiệu học | bài tập | Bài tập 01.2 |

### Mạch 3. Phần thưởng và lợi tức (13 trang)

| Trang | Tiêu đề | Cụm, bước | Ghi chú |
|---|---|---|---|
| `L01-3-00` | Phần thưởng và lợi tức | tiêu đề mạch | — |
| `L01-3-01` | Phần thưởng của một bước | phần thưởng: tình huống, bảng mã hóa | §3.1 |
| `L01-3-02` | Tính chất của phần thưởng | phần thưởng: tính chất, định hình phần thưởng, $R_{\max}$ | Định nghĩa 01.7 |
| `L01-3-03` | Nhận dạng phần thưởng | phần thưởng: nhận dạng | §3.1 |
| `L01-3-04` | Phiên và phần thưởng trễ | phiên: định nghĩa; phần thưởng trễ | Định nghĩa 01.7, Ví dụ 01.4 |
| `L01-3-05` | Lợi tức | lợi tức: định nghĩa | Định nghĩa 01.8 |
| `L01-3-06` | Câu hỏi: lợi tức ở cuối phiên | "Câu hỏi:" của mạch | §3.2 |
| `L01-3-07` | Hệ thức truy hồi của lợi tức | mệnh đề, chứng minh | Mệnh đề 01.9 |
| `L01-3-07b` | Ví dụ: tính lùi lợi tức của robot | ví dụ tính tay của mạch | Ví dụ 01.5 |
| `L01-3-08` | Cận trên của lợi tức | tính chất, chứng minh | §3.2, Định nghĩa 01.10 ($L=5$) |
| `L01-3-08b` | Phiên không giới hạn độ dài | giới hạn của cận | §3.2 |
| `L01-3-09` | So sánh: phần thưởng và lợi tức | liên hệ thực tế | Tình huống 01.3, 01.4 |
| `L01-3-10` | Bài tập: lợi tức trên dãy bốn ô có ghế | bài tập | Bài tập 01.3 |

### Mạch 4. Chính sách, hàm giá trị và mô hình (16 trang)

| Trang | Tiêu đề | Cụm, bước | Ghi chú |
|---|---|---|---|
| `L01-4-00` | Chính sách, hàm giá trị và mô hình | tiêu đề mạch | — |
| `L01-4-01` | Quy tắc chọn nước | chính sách: tình huống | Ví dụ 01.6 |
| `L01-4-02` | Chính sách | chính sách: định nghĩa | Định nghĩa 01.11 |
| `L01-4-03` | Nhận dạng chính sách | chính sách: nhận dạng | §4.1 |
| `L01-4-04` | Chính sách tất định | chính sách: phân loại | Định nghĩa 01.12 |
| `L01-4-05` | Thế cờ tốt đến đâu cho X | giá trị: tình huống | §4.2 |
| `L01-4-06` | Hàm giá trị | giá trị: định nghĩa | Định nghĩa 01.13, Nhận xét 01.14 |
| `L01-4-07` | Ví dụ: giá trị của thế cờ dưới ba chính sách | ví dụ tính tay của mạch | Ví dụ 01.7, 01.8 |
| `L01-4-09` | Hàm giá trị phụ thuộc luật của môi trường | giá trị: tính chất; mở cụm mô hình | Ví dụ 01.9 (đổi luật của O) |
| `L01-4-10` | Mô hình | mô hình: định nghĩa | Định nghĩa 01.15 |
| `L01-4-11` | Chính sách, giá trị và mô hình | ranh giới ba thành phần | Ví dụ 01.11, Nhận xét 01.16 |
| `L01-4-12` | Lập kế hoạch | lập kế hoạch | Định nghĩa 01.15, Ví dụ 01.9 |
| `L01-4-12b` | Khi mô hình sai | trường hợp hỏng | Ví dụ 01.10 |
| `L01-4-13` | Có mô hình và phi mô hình | liên hệ thực tế, phân loại | Định nghĩa 01.15, Tình huống 01.2, 01.3 |
| `L01-4-14` | Câu hỏi: bảng tỉ lệ thắng | "Câu hỏi:" của mạch | câu tự kiểm tra §4 |
| `L01-4-15` | Bài tập: tham lam và thăm dò | bài tập | `exercises.md` 01.14 |

Trang `L01-4-08` "Hàm giá trị: ví dụ và phi ví dụ" bị bỏ (lượt tự động mạch 4, 2027-01-03).

### Mạch 5. Giả thuyết phần thưởng và ứng dụng của Học tăng cường (15 trang)

| Trang | Tiêu đề | Bước | Ghi chú |
|---|---|---|---|
| `L01-5-00` | Giả thuyết phần thưởng và ứng dụng của Học tăng cường | tiêu đề mạch | — |
| `L01-6-01` | Giả thuyết phần thưởng | phát biểu | §5.1, Nhận xét 01.17 |
| `L01-6-02` | Khi giả thuyết hợp lý | tiêu chí $\pi\succ\pi'$, ba mục tiêu | §5.2 |
| `L01-6-03` | Ví dụ: đổi cách mã hóa kết quả ván cờ | ví dụ tính tay của mạch, phần đầu | Ví dụ 01.12 |
| `L01-6-04` | Ví dụ: đổi cách mã hóa kết quả ván cờ, bốn nước | ví dụ tính tay, phần kết | Ví dụ 01.12 |
| `L01-5-02` | Ứng dụng: trò chơi và quảng cáo | ứng dụng | Tình huống 01.1–01.4 |
| `L01-5-04` | Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ | ứng dụng | Tình huống 01.5–01.8 |
| `L01-5-01` | Ví dụ: mô tả InstructGPT bằng bốn thành phần | ứng dụng làm từng bước | Tình huống 01.7 |
| `L01-6-05` | Khi phần thưởng đặt sai | trường hợp hỏng thứ nhất | §5.4, Ví dụ 01.13 |
| `L01-6-06` | Khi giả thuyết không hợp lý | trường hợp hỏng thứ hai | §5.4 |
| `L01-6-06b` | Khi giả thuyết không hợp lý, lợi tức kỳ vọng | lập luận "không phần thưởng nào" | §5.4 |
| `L01-6-10` | Câu hỏi: phần thưởng và mục tiêu | "Câu hỏi:" của mạch | câu tự kiểm tra §5 |
| `L01-5-03` | Bài tập: học chơi trò chơi Atari từ ảnh màn hình | bài tập | Bài tập 01.12 |
| `L01-6-12` | Bài tập tổng hợp: thế cờ cuối ván | bài tổng hợp, đề | Bài tập 01.10 |
| `L01-6-13` | Bài tập tổng hợp: thế cờ cuối ván, lời giải | bài tổng hợp, lời giải | Bài tập 01.10 |

Bỏ khi gộp mạch 5–6 (2027-01-03): `L01-6-00` (tiêu đề mạch 6 cũ), `L01-6-07` "Hệ quả của giả thuyết", `L01-6-08` bài toán chọn lặp lại một bước; `L01-6-11` bỏ theo tác giả.

### Mạch 6. Tổng kết (7 trang)

| Trang | Tiêu đề | Bước | Ghi chú |
|---|---|---|---|
| `L01-7-00` | Tổng kết | tiêu đề mạch | — |
| `L01-7-01` | Các thành phần mô tả bài toán | câu trả lời có điều kiện | Tóm tắt chương |
| `L01-7-02` | Các kết quả chính | bảng `Kết quả \| Giả thiết \| Công thức` | Tóm tắt chương |
| `L01-7-03` | Câu hỏi tự kiểm tra | ba câu, lời giải hiện dần | câu hỏi ôn cuối chương |
| `L01-6-09` | Bảy phần của học phần | tổng quan học phần | Nhận xét 01.18 |
| `L01-7-04` | Bài tập về nhà | bảng `Mục \| Tệp bài tập \| Ghi chú bài giảng` | Bài tập củng cố; `exercises.md` |
| `L01-7-05` | Tài liệu tham khảo | tài liệu, dòng nối Bài 02 | Hướng dẫn đọc thêm và tài liệu tham khảo |

### Tổng số trang và thời gian

| Mạch | Trang | Phút (dự kiến) |
|---|---:|---:|
| 1. Mở đầu | 5 | 8 |
| 2. Tác tử và Môi trường | 15 | 24 |
| 3. Phần thưởng và lợi tức | 13 | 21 |
| 4. Chính sách, hàm giá trị và mô hình | 16 | 27 |
| 5. Giả thuyết phần thưởng và ứng dụng của Học tăng cường | 15 | 28 |
| 6. Tổng kết | 7 | 12 |
| **Tổng** | **71** | **120** |

### Danh sách SVG (`img/lec-01/`)

Mọi hình có `role="img"`, `<title>`, `<desc>`, nhãn đặt trên phần tử (NT-RL-23: ≤ 10 âm tiết), phần thay đổi được tô (NT25, NT30). Hình nhiều lớp dùng tệp `-base` và các lớp `-l1`, `-l2`, … Danh sách đầy đủ theo trang ở `storyboard.md` mục 5; bảng dưới chỉ ghi họ tệp.

| Họ tệp | Trang |
|---|---|
| `noi-dung-deck.svg` | `L01-1-05` |
| `the-co-p-tuan-tu-deck-base.svg` + `-l1` … `-l3`, `phan-loai-anh-so-sanh-deck.svg` | `L01-1-06` |
| `kinh-nghiem-p-deck.svg` | `L01-1-07` |
| `vong-tuong-tac-don-deck-base.svg` (+ `-base-dai`, `-l1`, `-l1-phan-hoi`, `-l2`, `-l3`, `-t1` … `-t3`, `-l6`, `-l6-b1` … `-l6-b4`) | `L01-2-01`, `L01-2-04`, `L01-3-01`, `L01-4-05` |
| `robot-than-deck.svg`, `robot-cau-hoi-deck.svg` | `L01-2-03`, `L01-2-12` |
| `day-tuong-tac-p-q-deck-base.svg` + `-l1`, `-l2` | `L01-2-05` |
| `trang-thai-quan-sat-deck-base.svg` + `-l1`, `-l2` | `L01-2-06` |
| `robot-four-cells-deck-ban-co.svg`, `robot-four-cells-deck-robot.svg` | `L01-2-06b` |
| `nhan-thuong-p-deck-nhan.svg`, `nhan-thuong-p-deck-thuong.svg` | `L01-2-08` |
| `learning-signals-deck-nhom.svg` | `L01-2-09` |
| `cay-khong-gap-q-deck.svg` | `L01-2-10` |
| `delayed-reward-deck-base.svg` + `-l1`, `-l2`, `-l2b`, `-l3` | `L01-3-04`, `L01-3-05` |
| `truc-loi-tuc-deck-base.svg` + `-l2` | `L01-3-06` |
| `robot-tinh-lui-deck-base.svg` + `-l1` … `-l4` | `L01-3-07b` |
| `can-loi-tuc-deck.svg`, `robot-di-mai-deck.svg` | `L01-3-08`, `L01-3-08b` |
| `cung-nuoc-4-deck.svg` | `L01-3-09` |
| `ban-co-q-deck.svg` | `L01-4-01`, `L01-4-03` |
| `chinh-sach-hai-the-co-deck-base.svg` + `-l1`, `-l2` | `L01-4-04` |
| `cay-mot-muc-q-deck-base.svg` + `-l1` … `-l3` | `L01-4-07` |
| `ban-co-luat-b-deck-base.svg` + `-l1`, `-l2` | `L01-4-09`, `L01-4-12`, `L01-4-12b`, `L01-7-03` |
| `mo-hinh-mot-buoc-deck.svg` | `L01-4-10` |
| `ba-vai-tro-q-p-deck-base.svg` + `-l1`, `-l2` | `L01-4-11` |
| `lap-ke-hoach-deck-base.svg` + `-l1` … `-l3` | `L01-4-12` |
| `khi-mo-hinh-sai-deck-base.svg` + `-l1` … `-l3` | `L01-4-12b` |
| `ban-co-p-deck.svg` | `L01-4-15` |
| `cay-p-phay-x6-deck.svg` + `-l1`, `-l2`; `ban-co-p-phay-deck.svg` | `L01-6-03`, `L01-6-04` |
| `instructgpt-vong-tuong-tac-deck-base.svg` + `-l1` … `-l4` | `L01-5-01` |
| `dat-sai-deck-base.svg` + `-l1` | `L01-6-05` |
| `mat-phang-thua-thang-deck-base.svg` + `-l1` … `-l3` | `L01-6-06` |
| `bon-khung-atari-deck.svg` + `-l1`, `-l2` | `L01-5-03` |
| `ban-co-p-hai-phay.svg`; `p-hai-phay-loi-giai-deck-base.svg` + `-l1` … `-l4` | `L01-6-12`, `L01-6-13` |
| `vong-tuong-tac-tong-ket-v3-deck-base.svg` + `-l1` … `-l4` | `L01-7-01` |
| `he-qua-cac-phan-deck-cum-base.svg` + `-l1` | `L01-6-09` |

Hình chỉ ghi chú dùng: `ban-co-p.svg`, `ban-co-p-phay.svg`, `cay-tro-choi-p.svg`, `cay-mot-muc-q-deck.svg`, `chinh-sach-long-nhau-deck.svg`, `delayed-reward.svg`, `he-qua-cac-phan-deck.svg`, `learning-signals.svg`, `mo-hinh-sai-deck.svg`, `robot-four-cells.svg`, `vong-tuong-tac-deck.svg`.

## 3. Bảng khái niệm (GC-RL-23; cả tám ở tầng đầy đủ, ngoại lệ của Bài 01)

Chi tiết từng thành phần lấy từ `scratchpad/lec01/khung-khai-niem.md` mục 3, với ba sửa theo quyết định G1:
- không có chiết khấu: mọi ví dụ $\gamma=0{,}9$ của robot thay bằng robot có chi phí $c=0{,}1$;
- giá trị viết $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, dùng chữ "kỳ vọng", không dùng "trung bình";
- nhầm lẫn không có nguồn không đưa vào.

Cột "Trang" ghi mã trang của deck đã duyệt; cột ví dụ và phi ví dụ ghi nội dung của ghi chú, phần nào có trên deck thì ghi trang.

| Khái niệm | Tầng | Trang | Ví dụ (ví dụ thứ hai khác ở) | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Nguồn liên hệ thực tế |
|---|---|---|---|---|---|---|
| Tác tử | đầy đủ | `L01-2-01` … `L01-2-03` | người chơi X, $\mathcal A(p)=\{1,4,6,9\}$; chương trình của robot (loại hành động) | người chơi O, bàn cờ ("tác tử điều khiển được"); bánh xe, cảm biến của robot (như trên) | cùng môi trường tạo vòng tương tác; chứa chính sách, giá trị, mô hình | InstructGPT, tác tử là mô hình ngôn ngữ (Ouyang và cộng sự 2022, §3.5); ranh giới: Sutton và Barto §3.1, tr. 50 |
| Môi trường (kèm trạng thái, quan sát, động lực) | đầy đủ | `L01-2-04` … `L01-2-07` | bàn cờ, luật, O, quan sát đầy đủ; dãy bốn ô (quan sát một phần) | cuốn sổ X tự ghi ("ngoài tác tử"; ghi chú diễn giả `L01-2-05`) | trả $R_{t+1}$, $O_{t+1}$ theo động lực; mô hình là bản dự báo của động lực | TD-Gammon: bàn cờ, xúc xắc, đối thủ (Sutton và Barto §16.1) |
| Tín hiệu học | đầy đủ (3 trang) | `L01-2-08` … `L01-2-10` | nhãn "ô 9"; $R_1=0$ cho cả nước 1 và nước 4 (dạng tín hiệu) | tập ván kiện tướng ("đánh giá hành động đã chọn") | phần thưởng là tín hiệu của Học tăng cường | AlphaGo: học có giám sát rồi tự chơi (Silver và cộng sự 2016); phản hồi đánh giá và chỉ dẫn: Sutton và Barto Ch. 2, tr. 25 |
| Phần thưởng | đầy đủ | `L01-3-01` … `L01-3-03` | $(R_1,R_2)=(0,1)$ của ván X 4, O 1, X 6; robot $-0{,}1$ / $+1$ (dấu) | "nước đúng là ô 9" ("một số thực"); điểm cả ván ("gắn với một bước"); X tự cộng điểm ("do bài toán quy định") | đầu vào của lợi tức; giả thuyết phần thưởng phát biểu trên tổng của nó | DQN, mức đổi điểm số (Mnih và cộng sự 2015); quảng cáo, $1$ nếu bấm (Sutton và Barto §16.7, tr. 452) |
| Lợi tức | đầy đủ | `L01-3-04` … `L01-3-08b` | ván thua $G_0=0$, ván thắng $G_0=1$; robot $c=0{,}1$, $G_0=0{,}7$ (phần thưởng khác $0$ ở nhiều bước) | $R_1+R_2$ gọi là $G_2$ ("các phần thưởng sau bước $t$"; `L01-3-06`) | tổng của phần thưởng; giá trị là kỳ vọng của nó | TD-Gammon: lợi tức của một ván là $1$ khi thắng (Sutton và Barto §16.1, tr. 422) |
| Chính sách (ngẫu nhiên, tất định) | đầy đủ | `L01-4-01` … `L01-4-04` | $\pi_u$, $\pi_w$ ở $q$; $\pi_d$ tất định (cách biểu diễn); quy tắc "sạch thì sang phải, bẩn thì hút" của robot | "đánh ô 5" ("hợp lệ"); $0{,}6+0{,}6$ ("tổng bằng 1"); "ô O định đánh" ("xác định từ trạng thái") | sinh dữ liệu cùng môi trường; giá trị định nghĩa cho từng chính sách | mạng chính sách của AlphaGo cho phân phối trên các nước (Silver và cộng sự 2016) |
| Hàm giá trị | đầy đủ | `L01-4-05` … `L01-4-07`, `L01-4-09` | $v_{\pi_u}(q)=\tfrac12$, $v_{\pi_w}(q)=v_{\pi_d}(q)=1$; robot $0{,}7;\,0{,}8;\,0{,}9;\,1$ (môi trường) | "giá trị của $q$ là $\tfrac12$" không nêu chính sách; $R_1=0$ của nước 4 ("đo lợi tức") | kỳ vọng của lợi tức dưới chính sách; đổi theo luật của môi trường ($\tfrac23$, $\tfrac14$) | mạng giá trị của AlphaGo (Silver và cộng sự 2016); TD-Gammon ước lượng xác suất thắng (Sutton và Barto §16.1) |
| Mô hình | đầy đủ | `L01-4-10` … `L01-4-13` | luật + $\sigma$ (cho sẵn); robot trượt, ước lượng $0{,}9$ (học được) | hàm giá trị, chính sách ("dự báo phản hồi một bước"; `L01-4-11`) | bản dự báo động lực trong tác tử; lập kế hoạch dùng nó để chọn hành động | AlphaGo dùng luật cờ vây và đoán nước đối thủ cho tìm kiếm cây (Sutton và Barto §16.6); DQN phi mô hình (Mnih và cộng sự 2015) |

**Tính chất cần có phép kiểm số** (vai số liệu đã kiểm, `so-lieu.md`):
- lợi tức: hệ thức truy hồi trên robot $c=0{,}1$ và $c=0{,}2$; cận $\lvert G_0\rvert\le 2\cdot1\le5\cdot1$ của ván cờ;
- chính sách: $0{,}6+0{,}6=1{,}2\ne1$; $\pi_d(a\mid s)=1$ đúng tại $a=\pi_d(s)$;
- giá trị: với $(1,0,0)$, $v_\pi(s)=P(\text{X thắng})$ cho $\pi_u,\pi_w,\pi_d$ tại $p$, $q$;
- mô hình: $\hat\sigma$ cho bốn giá trị $1$ và chọn ô 1, còn $\sigma$ cho $\tfrac23$ và $1$.

**Vì sao cần cả hai dạng chính sách** (thay lý do "đối thủ khai thác được chính sách đoán trước", sai với Tic-tac-toe theo `so-lieu.md`, lưu ý 3):
- thăm dò: muốn biết giá trị của một nước thì phải có lúc chọn nước đó;
- mô tả hành vi không chắc chắn của người chơi khác: $\sigma$ của O là một chính sách ngẫu nhiên;
- Tic-tac-toe luôn có một chính sách tất định tốt nhất: với $\sigma$ cố định, và cả khi O là đối thủ xấu nhất (ghi chú, phần đọc thêm). Chính sách trộn của mạch 5 tốt hơn hai nước thuần chỉ theo một mục tiêu có ngưỡng, không theo kỳ vọng của tổng phần thưởng.

## 4. Ví dụ chung: Tic-tac-toe, ví dụ thứ hai: robot dọn dãy bốn ô

Quy ước (Định nghĩa 01.10):
- ô 1–9 theo hàng;
- X là tác tử, O thuộc môi trường;
- bước $t$ đếm số nước X đã đi;
- phần thưởng chỉ khác $0$ ở bước cuối, mã hóa (thắng, hòa, thua) $=(1,0,0)$;
- $\sigma$: O chọn đều trên ô trống (luật A); luật B: O thắng ngay nếu được, nếu không thì chặn một nước thắng của X; $\hat\sigma$: O đánh ô trống số nhỏ nhất (mô hình sai);
- $L=5$.

Thế cờ (tên chỉ dùng ở ghi chú, ghi chú diễn giả và tệp kế hoạch; mặt trang vẽ bàn cờ hoặc gọi $s$, $s'$, NT-RL-26):
- $p$: X ở 3, 5; O ở 2, 7, 8 (trên deck: $s'$ ở mạch 4).
- $q$: X ở 3, 4, 5; O ở 1, 2, 7, 8. Đây là $p$ sau X 4, O 1 (trên deck: $s$ ở `L01-4-07`).
- $p'$: X ở 3, 5; O ở 1, 2, 7. Thế cờ này chỉ dùng ở mạch 5.
- $p''$: X ở 3, 4, 9; O ở 1, 5, 7. Bài tổng hợp.

Chính sách của X:
- $\pi_u$: chọn đều trong các ô trống.
- $\pi_w$: thắng ngay nếu được; nếu không, chọn đều trong các ô trống.
- $\pi_d$: thắng ngay; nếu không, chặn ô O sắp thắng; nếu không, ô trống số nhỏ nhất; phá hòa bằng ô nhỏ nhất. Đây là chính sách tất định.
- $\pi_{\text{trộn}}$ (mạch 5, ở $p'$): tung đồng xu chọn ô 4 hay ô 6, sau đó hai bên chọn đều.

**Bảng số** (phân số đúng; `so-lieu.py`, mọi `assert` đạt; hai dòng đánh dấu * tính lại ngày 2027-01-03):

| Đối tượng | Số | Dùng ở |
|---|---|---|
| $\mathcal A(p)$, $\mathcal A(q)$ | $\{1,4,6,9\}$, $\{6,9\}$; ô 5 có quân X | `L01-1-06` (diễn giả), `L01-4-01`, `L01-4-03` |
| nước thắng ngay; ô O dọa | ở $p$: không có, O dọa ô 9; ở $q$: ô 6, O dọa ô 9; X 9, O 6 ở $q$ cho bàn đầy, hòa | `L01-4-01`, `L01-4-07` |
| dãy tương tác ván X 4, O 1, X 6 | $O_0=p$, $A_0=4$, $R_1=0$, $O_1=q$, $A_1=6$, $R_2=1$, $T=2$ | `L01-2-05` |
| ván thua X 1, O 9 | $T=1$, $R_1=0$, $G_0=G_1=0$; với $(1,0,-1)$: $R_1=-1$, $G_0=-1$ | `L01-3-04`, `L01-3-05` |
| ván thắng X 4, O 1, X 6 | $(R_1,R_2)=(0,1)$; $G_0=G_1=1$, $G_2=0$ | `L01-3-05`, `L01-3-06`, `L01-3-07` |
| cận của ván từ $p$ | $\lvert G_0\rvert\le 2\cdot1\le5\cdot1$ | `L01-3-08` |
| robot $c=0$ (Ví dụ 01.2) | $O_0..O_3$: sạch, sạch, sạch, bẩn; $R=(0,0,0,1)$; ô 1, 2, 3 cùng "sạch" | `L01-2-06b` |
| robot $c=0{,}1$ (ô 1, rác ô 4, $L=4$) | $R=(-0{,}1;-0{,}1;-0{,}1;1)$; $G_4..G_0=0;\ 1;\ 0{,}9;\ 0{,}8;\ 0{,}7$; kiểm $3\cdot(-0{,}1)+1=0{,}7$; $\lvert G_0\rvert\le4$ | `L01-3-03`, `L01-3-07b`, `L01-3-08` (diễn giả), `L01-3-09` |
| robot bị kẹt ở mép trái, không giới hạn số lệnh | mỗi bước $R_{t+1}=-0{,}1$; lợi tức có thể không hữu hạn | `L01-3-08b` |
| robot $c=0{,}2$; $c$ làm $G_0=0$ | $G_3..G_0=1;\ 0{,}8;\ 0{,}6;\ 0{,}4$; $c=\tfrac13$ | câu hỏi tự kiểm tra §3 |
| robot có ghế, $R=(0,-1,0,1)$ | $G_0..G_4=0;\ 0;\ 1;\ 1;\ 0$ | `L01-3-10`, Bài tập 01.3 |
| robot chọn đều phải/hút, $L=4$ | giá trị của trạng thái đầu $\tfrac1{16}$ | Bài tập 01.6 |
| giá trị robot $c=0{,}1$, chính sách "sạch thì sang phải, bẩn thì hút" | ô 1–4: $0{,}7;\ 0{,}8;\ 0{,}9;\ 1$ | `L01-4-07` (diễn giả), Ví dụ 01.8 |
| chính sách ở $q$ | $\pi_u$: $\tfrac12,\tfrac12$; $\pi_w$: $1,0$; $\pi_d(q)=6$; $\pi_d(p)=9$ | `L01-4-01`, `L01-4-04` |
| giá trị ở $q$ | $v_{\pi_u}(q)=\tfrac12$; $v_{\pi_w}(q)=1$; $v_{\pi_d}(q)=1$ | `L01-4-07` |
| giá trị ở $p$ | $v_{\pi_u}(p)=\tfrac5{12}$; $v_{\pi_w}(p)=\tfrac23$; $v_{\pi_d}(p)=1$ | ghi chú §4.2 |
| kỳ vọng sau nước 1, 4, 6, 9 ở $p$ | luật A, tiếp theo $\pi_w$ hoặc $\pi_d$: $\tfrac23,\tfrac13,\tfrac23,1$; tiếp theo $\pi_u$: $\tfrac13,\tfrac16,\tfrac12,\tfrac23$ | `L01-1-06` (diễn giả), `L01-4-09`, `L01-4-12` |
| * luật B ở $p$, X theo $\pi_w$ | kỳ vọng sau nước 1, 4, 6, 9: $0,0,0,1$; $v_{\pi_w}(p)=\tfrac14$ (luật A: $\tfrac23$); $\pi_d$ có giá trị $1$ dưới cả hai luật | `L01-4-09`, `L01-7-03` câu 1, Ví dụ 01.9 |
| $\pi_d$ và $\pi_w$ khác nhau ở $p$ | chỉ ở nhánh X 4, O 6: (thắng, hòa, thua) $(\tfrac13,\tfrac13,\tfrac13)$ so với $(\tfrac13,\tfrac16,\tfrac12)$ | ghi chú §4.1 |
| mô hình sai $\hat\sigma$ | nước trả lời O 4, O 1, O 1, O 1; bốn kỳ vọng $1$; phá hòa chọn ô 1; thật: ô 1 $\tfrac23$, ô 9 $1$; phá hòa bằng ô lớn nhất thì chọn ô 9 | `L01-4-12b`, Bài tập 01.8 |
| robot trượt (mô hình học được) | 9 trên 10 lần "phải" ở ô 2 tới ô 3: ước lượng $0{,}9$ | `L01-4-11` (diễn giả), Ví dụ 01.11 |
| đổi mã hóa ở $p'$, X tiếp theo $\pi_u$ | (thắng, hòa, thua) sau nước 4: $(\tfrac13,\tfrac23,0)$; 6: $(\tfrac12,0,\tfrac12)$; 8: $(0,\tfrac13,\tfrac23)$; 9: $(\tfrac16,\tfrac13,\tfrac12)$. $(1,0,0)$: $\tfrac13,\tfrac12,0,\tfrac16$, chọn ô 6. $(1,0,-1)$: $\tfrac13,0,-\tfrac23,-\tfrac13$, chọn ô 4 | `L01-6-03`, `L01-6-04` |
| * chính sách trộn ở $p'$ | $P_w=\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}$, $P_l=\tfrac12\cdot0+\tfrac12\cdot\tfrac12=\tfrac14$; $(1,0,0)$: $\tfrac13,\tfrac12,\tfrac5{12}$; $(1,0,-1)$: $\tfrac13,0,\tfrac16$ (ô 4, ô 6, trộn) | `L01-6-06`, `L01-6-06b`, ghi chú §5.4 |
| đổi mã hóa ở $p'$, X tiếp theo $\pi_w$ | $(1,0,0)$: $\tfrac23,\tfrac23,0,\tfrac13$ (ô 4 bằng ô 6); $(1,0,-1)$: $\tfrac23,\tfrac13,-\tfrac23,-\tfrac16$ (ô 4 hơn ô 6) | ghi chú §5.2 |
| đổi mã hóa ở $p$ (đối chứng) | dưới $\pi_u$: $(1,0,0)$ cho $\tfrac13,\tfrac16,\tfrac12,\tfrac23$; $(1,0,-1)$ cho $-\tfrac13,-\tfrac13,0,\tfrac23$; $(1,0,-2)$ cho $-1,-\tfrac56,-\tfrac12,\tfrac23$; $(1,\tfrac12,0)$ cho $\tfrac13,\tfrac13,\tfrac12,\tfrac56$; ô 9 luôn đứng đầu | Bài tập 01.9 |
| cây trò chơi | cây đầy đủ từ $p$: 21 lá (10 thắng, 4 hòa, 7 thua); bàn trống: $255\,168$ ván, $5\,478$ thế cờ | ghi chú §1.2 |
| thế cờ $p''$ (X 3, 4, 9; O 1, 5, 7) | $\mathcal A(p'')=\{2,6,8\}$; X 6 thắng cột 3–6–9, $R_{t+1}=1$, phiên kết thúc; kết luận không đổi dưới $(1,0,-1)$ | `L01-6-12`, `L01-6-13`, Bài tập 01.10 |

**Lưu ý của vai số liệu** (giữ khi viết):
- Bốn xác suất $\tfrac23,\tfrac13,\tfrac23,1$ tính với X thắng ngay nếu được, không phải với $\pi_u$.
- Ở $q$, O cũng dọa ô 9: X 9 vừa chặn vừa dẫn tới hòa. Không viết "ô 9 không có tác dụng".
- $\pi_d$ thua từ bàn trống khi O biết quy tắc (X 1, O 2, X 3, O 7, X 4, O 8, X 5, O 9). Cách sửa là một quy tắc tất định tốt hơn, không phải ngẫu nhiên hóa. Không đưa con số này lên trang.

**Ký hiệu và màu** (NT32: một đại lượng một màu trong cả deck, không chỉ dựa vào màu):
- `\tA`: phần thưởng $R$;
- `\tB`: lợi tức $G$;
- `\tC`: chính sách $\pi$;
- `\tD`: giá trị $v_\pi$.

Động lực $f$, $P$, mô hình $\hat f$, $\hat P$ và $\sigma$ không có màu riêng.

## 5. Giả thuyết phần thưởng và ứng dụng của Học tăng cường (mạch 5, ghi chú §5; hệ quả và bảy phần ở mạch 6)

Nguồn đã kiểm ở `scratchpad/lec01/phan-tich-nguon.md` mục 1, 3 và 4. Trang theo bản in. Ghi chú §5 gồm: 5.1 Phát biểu (Nhận xét 01.17); 5.2 Khi giả thuyết áp dụng được (Ví dụ 01.12, Bài tập 01.9); 5.3 Các ứng dụng của Học tăng cường (Tình huống 01.1–01.8); 5.4 Khi phần thưởng đặt sai hoặc giả thuyết không hợp lý (Ví dụ 01.13, bảng bốn trường hợp, chính sách trộn). Tình huống 01.9 (bay lượn) ở mục `## Tình huống áp dụng và ứng dụng`; Nhận xét 01.18 và Định nghĩa 01.19 ở mục `## Các hệ quả của giả thuyết và các phần của học phần`.

**Phát biểu** (Nhận xét 01.17, `L01-6-01`; Sutton và Barto 2018, §3.2, tr. 53). Trích nguyên văn, giữ chữ "the" trước "maximization":

> "That all of what we mean by goals and purposes can be well thought of as the maximization of the expected value of the cumulative sum of a received scalar signal (called reward)."

Mặt trang đặt câu tiếng Việt do tác giả viết trong hộp có nhãn "Giả thuyết phần thưởng (reward hypothesis)." và công thức $\max_\pi\mathbb E_\pi[R_1+\dots+R_T]=\max_\pi\mathbb E_\pi[G_0]$ với bốn nhãn: phần thưởng, lợi tức, kỳ vọng, chọn chính sách. Ba thuộc tính của phát biểu:
- **một tín hiệu vô hướng** do môi trường gửi;
- **tổng tích lũy** của tín hiệu đó;
- **kỳ vọng** của tổng.

Ghi chú thư mục của §3.2 (tr. 70) nêu phát biểu do Michael Littman gợi ý; dòng này chỉ ở ghi chú diễn giả và phần đọc thêm.

**Khi giả thuyết hợp lý** (`L01-6-02` … `L01-6-04`, ghi chú §5.2). Tiêu chí trên trang: có phần thưởng làm lợi tức kỳ vọng xếp các chính sách như mục tiêu, $\pi\succ\pi'\iff\mathbb E_\pi[G_0]>\mathbb E_{\pi'}[G_0]$.
- Các mục tiêu của Sutton và Barto §3.2, tr. 53–54 (trang chiếu lấy ba, ghi chú bốn):
  - robot học đi: mỗi bước, phần thưởng tỉ lệ quãng tiến về phía trước;
  - thoát mê cung: $-1$ mỗi bước trước khi thoát;
  - nhặt lon: $0$ hầu hết thời gian, $+1$ mỗi lon; có thể thêm phần thưởng âm khi va chạm;
  - cờ đam hoặc cờ vua: $+1$ thắng, $-1$ thua, $0$ khi hòa và ở mọi thế chưa kết thúc (ghi chú, ghi chú diễn giả `L01-6-02`).
- Câu nối của sách: "If we want it to do something for us, we must provide rewards to it in such a way that in maximizing them the agent will also achieve our goals."
- Tic-tac-toe $(1,0,0)$: kỳ vọng của lợi tức là xác suất thắng (`so-lieu.md`).
- Ví dụ 01.12, ví dụ tính tay của mạch: ở $p'$, đổi $(1,0,0)$ sang $(1,0,-1)$ thì nước được chọn đổi từ ô 6 sang ô 4 (mục 4); hai mã hóa hợp lý vì biểu diễn hai mục tiêu khác nhau.

**Các ứng dụng** (`L01-5-02`, `L01-5-04`, `L01-5-01`; ghi chú §5.3). Khung bảng cố định `Tác tử | Môi trường | Hành động | Phần thưởng`.

| Tình huống | Hệ thống | Phần thưởng | Nguồn |
|---|---|---|---|
| 01.1 | TD-Gammon | kết quả ván | Tesauro (1995); Sutton và Barto §16.1 |
| 01.2 | AlphaGo | kết quả ván | Silver và cộng sự (2016); Sutton và Barto §16.6 |
| 01.3 | DQN trên trò chơi Atari | mức đổi điểm, cắt về $\pm1$ khi học | Mnih và cộng sự (2015) |
| 01.4 | Quảng cáo cá nhân hóa | $1$ nếu người dùng bấm | Theocharous và cộng sự (2015); Sutton và Barto §16.7 |
| 01.5 | Robot bốn chân ANYmal | bám vận tốc được lệnh | Hwangbo và cộng sự (2019) |
| 01.6 | Xe tự hành học bám làn | quãng đường tự lái | Kendall và cộng sự (2019) |
| 01.7 | InstructGPT | điểm của bộ chấm (mô hình phần thưởng) | Ouyang và cộng sự (2022) |
| 01.8 | DeepSeek-R1-Zero | thưởng khi kết quả đúng | DeepSeek-AI (2025) |

**Phần thưởng đặt sai hoặc giả thuyết không hợp lý** (`L01-6-05` … `L01-6-06b`, ghi chú §5.4):

| Trường hợp | Nội dung | Nguồn |
|---|---|---|
| nhiều mục tiêu | thứ tự từ điển không biểu diễn được bằng một giá trị vô hướng ("some forms of utility such as lexicographic ordering cannot be represented as a scalar value"); mở rộng vNM sang nhiều chiều phải bỏ tiên đề liên tục (Hausner 1953, theo Bowling và cộng sự) | Vamplew và cộng sự (2022), *Autonomous Agents and Multi-Agent Systems* 36, bài 41, arXiv tr. 4; Bowling và cộng sự (2023) §7.2, tr. 7 |
| sở thích nhạy rủi ro | mục tiêu phạt phương sai vi phạm tiên đề thứ năm (bàng quan theo thời gian γ) | Bowling và cộng sự (2023) §7.2, tr. 8 |
| ràng buộc an toàn | MDP có ràng buộc: chính sách tối ưu có thể cần ngẫu nhiên hóa, nhiều nhất $K$ lần với $K$ ràng buộc; ví dụ hai hành động vi phạm tiên đề độc lập và liên tục. Trên deck: mục tiêu "xác suất thua không quá $\tfrac14$, trong giới hạn đó thắng nhiều nhất" ở $p'$, chính sách trộn ô 4 và ô 6 (mục 4) | Altman (1999), Định lý 3.8 (trang theo bản PDF của tác giả); Bowling và cộng sự (2023) Hình 2, tr. 8 |
| nhiệm vụ không có phần thưởng Markov | với mỗi loại nhiệm vụ (tập hành vi chấp nhận được, thứ tự bộ phận trên hành vi, thứ tự bộ phận trên quỹ đạo), có cặp môi trường–nhiệm vụ không phần thưởng Markov nào thực hiện được; ví dụ "luôn đi cùng một hướng" | Abel và cộng sự (2021), NeurIPS, Định lý 4.1, tr. 6 |
| phần thưởng đặt sai | cờ vua thưởng việc ăn quân thì tác tử có thể ăn quân mà thua ván; phần thưởng nói điều cần đạt, không nói cách đạt | Sutton và Barto §3.2, tr. 54 (Ví dụ 01.13) |
| khai thác kẽ hở (reward hacking) | thuyền CoastRunners tìm một vũng nước, chạy vòng tròn đâm các mục tiêu xuất hiện lại thay vì đi hết đường đua; định nghĩa hình thức của "reward hacking" | Clark và Amodei (2016), blog OpenAI; Skalse và cộng sự (2022), NeurIPS |

Không gán nghịch lý Allais cho Bowling và cộng sự (bài báo không nhắc Allais). Hai dòng cuối là phần thưởng đặt sai; giả thuyết có thể vẫn đúng. Trang `L01-6-05` nói rõ điều này ("dù có phần thưởng đúng cho mục tiêu").

**Khi nào giả thuyết đúng** (phần đọc thêm của ghi chú, mức phát biểu). Bowling và cộng sự (2023), Định lý 4.1 (Markov Reward Theorem), tr. 5, và kết luận §8, tr. 8, dưới Giả thiết 1–4 của bài:
- quan hệ sở thích trên phân phối của lịch sử thỏa năm tiên đề khi và chỉ khi tồn tại hàm phần thưởng Markov $r$ trên bước và hệ số chiết khấu phụ thuộc bước $\gamma(t)\in[0,1]$ biểu diễn được nó;
- năm tiên đề gồm bốn tiên đề von Neumann–Morgenstern (đầy đủ, bắc cầu, độc lập, liên tục) và tiên đề "bàng quan theo thời gian γ" (Temporal γ-Indifference).

Silver, Singh, Precup và Sutton (2021), "Reward is enough", *Artificial Intelligence* 299:103535, phát biểu một giả thuyết khác: trí tuệ và các năng lực của nó phục vụ việc làm lớn phần thưởng. Bài này chỉ có một dòng ở phần đọc thêm, phân biệt với giả thuyết của Sutton và Barto. Toàn văn chưa mở được, nên chỉ dùng câu được Bowling và cộng sự (tr. 1) trích.

**Hệ quả và bảy phần** (Nhận xét 01.18; trang `L01-6-09` "Bảy phần của học phần" của mạch Tổng kết; ghi chú, mục `## Các hệ quả của giả thuyết và các phần của học phần`). Mỗi hệ quả là một câu suy ra từ giả thuyết cùng các khái niệm của §2–§4. Bảng là nội dung của bài, không phải câu chỉ tới bài sau. Trang chiếu gom bảy hệ quả thành bốn nhóm tình huống → việc cần làm → phần I–VII; số bài ở ghi chú diễn giả.

| Hệ quả | Phần | Câu hỏi trung tâm của phần | Bài (tiêu đề theo `index.html`) |
|---|---|---|---|
| H1. Cận $\lvert G_t\rvert\le LR_{\max}$ cần $L$ hữu hạn, nên khi phiên không giới hạn độ dài, lợi tức và chính sách tốt nhất phải được định nghĩa lại | I. Mô hình hóa bài toán | Bài toán và lời giải tối ưu được định nghĩa thế nào? | 02 Giao diện tác tử–môi trường; 03 Phương trình Bellman |
| H2. Biết mô hình thì tính được giá trị bằng phép tính, không cần thử | II. Lập kế hoạch khi biết mô hình | Biết mô hình thì tính chính sách tối ưu thế nào? | 04 Giải MDP bằng quy hoạch động |
| H3. Phần thưởng đến trễ và chỉ đánh giá hành động đã chọn, nên phải học từ kinh nghiệm, gán công cho các hành động trước, và cân bằng thăm dò với khai thác (Định nghĩa 01.19: bài toán chọn lặp lại một bước là dạng đơn giản nhất của cân bằng này; chỉ ở ghi chú) | III. Học phi mô hình dạng bảng | Không biết mô hình thì học giá trị và chính sách từ kinh nghiệm thế nào? | 05 Dự đoán phi mô hình; 06 Điều khiển phi mô hình |
| H4. Khi số trạng thái lớn, giá trị phải tổng quát hóa sang trạng thái chưa gặp | IV. Xấp xỉ hàm | Tổng quát hóa giá trị sang trạng thái chưa gặp thế nào? | 07 Xấp xỉ hàm; 08 Deep Q-Learning; phần Double DQN của 09 |
| H5. Mục tiêu là một số phụ thuộc chính sách, nên có thể chỉnh trực tiếp chính sách | V. Gradient chính sách | Đi theo gradient của lợi tức kỳ vọng thế nào cho ổn định? | phần gradient chính sách của 09; 10 TRPO và PPO |
| H6. Mô hình có thể học từ dữ liệu rồi dùng để lập kế hoạch | VI. Lập kế hoạch dựa trên mô hình | Học mô hình và lập kế hoạch cùng lúc thế nào? | 11 Lập kế hoạch dựa trên mô hình |
| H7. Nhiều tác tử, mỗi tác tử một phần thưởng; mục tiêu khó viết thành số | VII. Vượt khung một tác tử và một phần thưởng cho sẵn | Học thế nào khi có nhiều tác tử, hoặc khi phần thưởng phải học từ sở thích của con người? | 12 Nhập môn học tăng cường đa tác tử; 13 Học từ phản hồi con người |

- `index.html` hiện liệt kê Bài 01–11 (kiểm ngày 2027-01-03). Bảng ghi tên bài, không hứa nội dung chi tiết của Bài 12–13.
- Dòng H3 không có nước ε-tham lam. Bài toán chọn lặp lại một bước chỉ có định nghĩa ở ghi chú, không có trang chiếu (NT15) và không có thuật toán (GC-RL-22).

## 6. Độ dài ghi chú (GC-RL-4, GC30, GC-RL-21)

Số đo bản hiện tại (`count_note_words.py`, 2027-01-03, sau lượt GC-RL-24): raw 19 992, **prose 17 646**, gồm chính **16 534**, đọc thêm 1 112, mã 0.

- Phần chính vượt trần 16 000 của GC-RL-4 (`main>16000`). Lý do: tám khái niệm ở tầng đầy đủ (ngoại lệ GC-RL-23), phần giả thuyết phần thưởng và tám ứng dụng do tác giả thêm (GC-RL-22), các điểm mới của deck đưa vào ghi chú theo GC-RL-24 (luật B, chính sách trộn, định hình phần thưởng, quan sát một phần). Tác giả duyệt mức vượt này ngày 2027-01-03 ("duyệt cho ghi chú Bài 01 vượt trần"); ghi ở `review-log.md`.
- Đọc thêm 1 112 (≤ 4 000). Mã 0, vì bài không có thuật toán.

Kế hoạch ngân sách theo mục của lượt dựng lại 2026-12-26 (đích phần chính ≈ 14 850) còn trong lịch sử git; ghi chú hiện hành là số đo ở trên.

**Cắt hẳn ở lượt dựng lại 2026-12-26** (không chuyển sang Đọc thêm):
- §5 cũ: Thuật toán 01.20, Ví dụ 01.10–01.11 cũ, mã `python fold`;
- §6 cũ: Định nghĩa 01.21, Nhận xét 01.22, Thuật toán 01.23, Ví dụ 01.12–01.13 cũ;
- trang hội tụ và bốn giả thiết;
- Mệnh đề 01.14 và chứng minh; Mệnh đề 01.16, chứng minh dạng lịch sử;
- Định nghĩa 01.17, Nhận xét 01.24, 01.25, Tình huống 01.2 cũ;
- mục đọc thêm cũ. Nội dung các mục này đã có ở Bài 05 §3–§4 (TD(0), hội tụ), Bài 06 §1.2, §5 (ε-tham lam, GLIE, Robbins–Monro), Bài 03 (phương trình Bellman), Bài 02 §3 (trạng thái niềm tin).

## 7. Bảng số hiệu cũ → mới

Số hiệu khối của ghi chú không đổi trong lượt 2027-01-03; chỉ tên mục đổi: §6 "Giả thuyết phần thưởng và các phần của học phần" và §5 "Ứng dụng của Học tăng cường" của bản 2026-12-26 gộp thành §5 "Giả thuyết phần thưởng và ứng dụng của Học tăng cường" (5.1–5.4); phần hệ quả và bảy phần thành mục không số "Các hệ quả của giả thuyết và các phần của học phần". Tình huống đánh lại (dưới đây).

### 7.1 Khối có số (một bộ đếm cho Định nghĩa, Mệnh đề, Nhận xét, Thuật toán)

| Mới | Khối | Mục | Cũ | Ghi chú |
|---|---|---|---|---|
| Nhận xét 01.1 | Giới hạn của cây trò chơi khi chưa biết đối thủ | §1.2 | Nhận xét 01.1 | rút gọn |
| Định nghĩa 01.2 | Tác tử, môi trường, vòng tương tác | §2.1–2.2 | Định nghĩa 01.2 | giữ số; một khối cho cả hai khái niệm, vì mỗi khái niệm định nghĩa qua khái niệm kia |
| Định nghĩa 01.3 | Trạng thái, quan sát, lịch sử | §2.2 | Định nghĩa 01.3 | giữ số và câu "biết $S_t$, $A_t$ thì xác định được phân phối của $R_{t+1}$, $S_{t+1}$…" (Bài 02 dòng 267–293 dùng) |
| Nhận xét 01.4 | Trạng thái khác quan sát | §2.2 | Nhận xét 01.4 | giữ |
| Định nghĩa 01.5 | Ba dạng tín hiệu học | §2.3 | Định nghĩa 01.5 | giữ |
| Nhận xét 01.6 | Bốn khác biệt của Học tăng cường | §2.3 | Nhận xét 01.6 | giữ |
| Định nghĩa 01.7 | Phần thưởng, phiên, thời điểm kết thúc | §3.1 | Định nghĩa 01.7 | giữ |
| Định nghĩa 01.8 | Lợi tức | §3.2 | Định nghĩa 01.8 | giữ |
| Mệnh đề 01.9 | Hệ thức truy hồi của lợi tức | §3.2 | Mệnh đề 01.9 | giữ số, đổi tên |
| Định nghĩa 01.10 | Bài toán Tic-tac-toe | §3.3 | Định nghĩa 01.11 | đổi số |
| Định nghĩa 01.11 | Chính sách | §4.1 | Định nghĩa 01.12 | đổi số; trên trạng thái |
| Định nghĩa 01.12 | Chính sách tất định | §4.1 | một câu của Định nghĩa 01.12 cũ | mới |
| Định nghĩa 01.13 | Hàm giá trị | §4.2 | Định nghĩa 01.13 | giữ số; trên trạng thái, $\mathbb E_\pi[G_t\mid S_t=s]$ |
| Nhận xét 01.14 | Giá trị khác phần thưởng và khác lợi tức của một phiên | §4.2 | Nhận xét 01.15 | đổi số |
| Định nghĩa 01.15 | Mô hình, lập kế hoạch, có mô hình và phi mô hình | §4.3 | Định nghĩa 01.18 | đổi số |
| Nhận xét 01.16 | Vai trò của mô hình | §4.3 | Nhận xét 01.19 | đổi số; bỏ gạch "phân tích một bước cần mô hình" |
| Nhận xét 01.17 | Giả thuyết phần thưởng | §5.1 | Nhận xét 01.10 | đổi số, viết lại |
| Nhận xét 01.18 | Các hệ quả của giả thuyết phần thưởng | mục "Các hệ quả của giả thuyết và các phần của học phần" | — | mới |
| Định nghĩa 01.19 | Bài toán chọn lặp lại một bước | như trên | Định nghĩa 01.26 | đổi số; không có thuật toán |
| — | Mệnh đề 01.14, 01.16; Định nghĩa 01.17, 01.21; Nhận xét 01.22, 01.24, 01.25; Thuật toán 01.20, 01.23 | — | cũ | bỏ |

**Ví dụ** (bộ đếm riêng): 01.1 thế cờ $p$ và bốn nước (cũ 01.1); 01.2 robot dọn dãy bốn ô (cũ 01.2, giữ số vì Bài 02 dẫn hai lần); 01.3 dãy tương tác của ván X 4, O 1, X 6 (mới); 01.4 phần thưởng và lợi tức của hai ván từ $p$ (cũ 01.3); 01.5 lợi tức ngược khi có chi phí (cũ 01.4); 01.6 ba chính sách ở $q$ (cũ 01.5, thêm $\pi_d$); 01.7 giá trị của $q$ dưới ba chính sách (cũ 01.6); 01.8 giá trị của robot có chi phí (mới); 01.9 mô hình đúng: kỳ vọng sau bốn nước ở $p$ (cũ 01.7, rút còn bốn số; thêm phần "đổi luật của O", luật B, 2027-01-03); 01.10 mô hình sai của đối thủ (cũ 01.9); 01.11 mô hình học được của robot trượt (mới); 01.12 đổi mã hóa kết quả ở $p'$ (thay cũ 01.8); 01.13 cờ vua thưởng việc ăn quân (mới, Sutton và Barto §3.2). Chính sách trộn ở $p'$ (2027-01-03) là đoạn văn của §5.4, không thành ví dụ có số. Ví dụ 01.10–01.15 cũ bỏ.

**Tình huống** (đánh lại 2027-01-03, khi §5 và §6 cũ gộp thành §5 và thêm ba ứng dụng): 01.1 TD-Gammon; 01.2 AlphaGo; 01.3 DQN trên trò chơi Atari; 01.4 quảng cáo cá nhân hóa; 01.5 robot bốn chân ANYmal (mới); 01.6 xe tự hành học bám làn (mới); 01.7 InstructGPT (trước là 01.5); 01.8 DeepSeek-R1-Zero (mới); 01.9 bay lượn theo cột khí nóng (trước là 01.6, mục cố định `## Tình huống áp dụng và ứng dụng`). Tình huống 01.2 của bản 2026-12-23 bỏ.

**Bài tập:** mục 9.

**Công thức đánh số:** (3.1) $G_t=\sum_{k=t+1}^{T}R_k$; (3.2) $G_t=R_{t+1}+G_{t+1}$, $G_T=0$; (4.1) $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$. Bỏ (4.1)–(5.x) cũ.

### 7.2 Dẫn chiếu 01.k ở Bài 02–13 (44 dẫn chiếu; đã sửa ở G6 của lượt 2026-12-27)

Quét lại: `grep` mọi `01.k` trong `materials/lec-02..12/*.md` và `lecture-02..12-*.html`. Mười sáu số `01.xxxxxx` trong notebook Bài 09 là số thực, không phải dẫn chiếu. Kết quả: 37 dẫn chiếu ở ghi chú 02, 1 ở `exercises.md` 02, 4 ở ghi chú 11, 2 ở deck 11; deck 02 không có. Ngoài ra có 6 câu "Bài 01" không số ở ghi chú 02 và 8 câu ở ghi chú diễn giả deck 02; ghi chú 04 dòng 81 "Nhắc lại Bài 01: lập kế hoạch…" vẫn đúng.

| Số cũ | Tệp: dòng | Lần | Số mới | Việc ở G6 |
|---|---|---:|---|---|
| Định nghĩa 01.2 | ghi chú 02: 27 | 1 | 01.2 | giữ |
| Định nghĩa 01.3 | ghi chú 02: 28, 267, 270, 285, 293, 396 | 6 | 01.3 | giữ |
| Ví dụ 01.2 | ghi chú 02: 218, 263 | 2 | Ví dụ 01.2 | giữ |
| Định nghĩa 01.7 | ghi chú 02: 29, 153, 198 | 3 | 01.7 | giữ |
| Định nghĩa 01.8 | ghi chú 02: 29, 70, 124, 437 | 4 | 01.8 | giữ |
| Mệnh đề 01.9 | ghi chú 02: 29, 38, 471 | 3 | 01.9 | giữ số; dòng 29 đổi "hệ thức" theo tên mới nếu có chép tên |
| Định nghĩa 01.13 | ghi chú 02: 31, 70 | 2 | 01.13 | giữ số; dòng 31 viết lại: giá trị định nghĩa trên trạng thái, không trên lịch sử |
| Nhận xét 01.10 | ghi chú 02: 30, 715; `exercises.md` 02: 597 | 3 | 01.17 | đổi số |
| Định nghĩa 01.11 | ghi chú 02: 30, 85 | 2 | 01.10 | đổi số |
| Định nghĩa 01.12 | ghi chú 02: 31, 526, 536 | 3 | 01.11, 01.12 | đổi số; dòng 526, 536 viết lại theo quyết định G1 (dưới đây) |
| Định nghĩa 01.18 | ghi chú 02: 32, 386; ghi chú 11: 20, 489; deck 11: 77 | 5 | 01.15 | đổi số |
| Định nghĩa 01.26 | ghi chú 11: 20, 771; deck 11: 454 | 3 | 01.19 | đổi số |
| Mệnh đề 01.14 | ghi chú 02: 31 (hai lần), 70, 580 | 4 | — | **mất**; viết lại theo Định nghĩa 01.13 mới |
| Mệnh đề 01.16 | ghi chú 02: 31 (hai lần), 653 | 3 | — | **mất**; dòng 31 bỏ vế phân tích một bước; dòng 653 bỏ câu so sánh với Bài 01 |
| **Tổng** | | **44** | | 21 giữ, 16 đổi số, 7 mất |

**Bài 02 nhắc lại định nghĩa chính sách của Bài 01, không định nghĩa lại** (bổ sung của tác giả 2026-12-26; quyết định G1):
- Định nghĩa 02.12 hiện trùng Định nghĩa 01.11–01.12 mới, cùng $\pi(a\mid s)$ và cùng ràng buộc phân phối. Định nghĩa 02.12 đổi thành "Nhận xét 02.12 (Chính sách trên MDP)", giữ số để không đổi dây chuyền 02.k. Khối mới mở bằng "Nhắc lại: Định nghĩa 01.11, 01.12" và giữ bảng ba chính sách tất định của xe đua làm ví dụ trên MDP.
- Nhận xét 02.13 trùng chính sách tất định $\pi:\mathcal S\to\mathcal A$. Khối này rút còn ý "chính sách cố định trong suốt một phép đánh giá; một thuật toán học thay chính sách theo dữ liệu".
- Phần tiên quyết của Bài 02 (dòng 27–32) viết lại theo số mới. Dòng 31 không còn "phân tích một bước" và "giá trị theo lịch sử".
- Dòng 70 ("Mệnh đề 01.14 cho phép ghi giá trị theo thế cờ"), 580 ("Mệnh đề 01.14 là trường hợp riêng…") và 653 ("Mệnh đề 01.16(a)") viết lại.
- Đây là sửa nội dung một ghi chú đã công bố. Ghi thành một lượt sửa nhỏ trong `planning/lec-02/review-log.md`, kèm kiểm trên viewer.

**Trong Bài 01:**
- liên kết `#/N/1` và dòng "Trùng trang chiếu" của `exercises.md` sửa theo deck mới (NT-RL-15(g)); bảng mạch của `exercises.md` có sáu hàng, hàng 5 "Giả thuyết phần thưởng và ứng dụng của Học tăng cường";
- bỏ toàn bộ `data-slide-id` cũ;
- mã `note-topic-id` cũ không trang nào ngoài Bài 01 dẫn, nên đánh lại (mục 10).

## 8. Bảng thuật ngữ Việt–Anh (VP-RL-11: tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu)

| Tiếng Việt | Tiếng Anh | Lần đầu | Ghi chú |
|---|---|---|---|
| Học tăng cường | reinforcement learning | đoạn dẫn | |
| bài toán (ra) quyết định tuần tự | sequential decision problem | §1 | deck: "Bài toán ra quyết định tuần tự" |
| nước đi; cây trò chơi | move; game tree | §1.1, §1.2 | |
| tác tử | agent | Định nghĩa 01.2 | |
| môi trường | environment | Định nghĩa 01.2 | |
| vòng tương tác | agent–environment interaction loop | Định nghĩa 01.2 | |
| hành động; tập hành động hợp lệ | action; set of admissible actions | Định nghĩa 01.2, 01.3 | |
| luật của môi trường; động lực | environment dynamics; dynamics | Định nghĩa 01.3 | trang "Trạng thái và quan sát"; Bài 02 gọi là hàm động lực |
| trạng thái; quan sát; lịch sử | state; observation; history | Định nghĩa 01.3 | |
| quan sát đầy đủ; quan sát một phần | fully observable; partially observable | Định nghĩa 01.3, Nhận xét 01.4 | trang "Quan sát đầy đủ và quan sát một phần" |
| tín hiệu học | learning signal | §2.3 | |
| học có giám sát; nhãn | supervised learning; label | Định nghĩa 01.5 | |
| học không giám sát | unsupervised learning | Định nghĩa 01.5 | |
| phản hồi đánh giá; phản hồi chỉ dẫn | evaluative feedback; instructive feedback | §2.3 | Sutton và Barto Ch. 2 |
| thử và sai | trial-and-error | §2.3 | |
| phần thưởng; phần thưởng trễ | reward; delayed reward | Định nghĩa 01.7, §3.1 | |
| định hình phần thưởng | reward shaping | §3.1 | trang "Tính chất của phần thưởng" |
| bước (danh từ cho một lần chuyển từ $t$ sang $t+1$) | step; transition | Định nghĩa 01.7 | VP-RL-12: "chuyển" chỉ là động từ |
| phiên; thời điểm kết thúc; trạng thái kết thúc | episode; terminal time; terminal state | Định nghĩa 01.7 | VP-RL-12: một ván là một phiên; không dùng "lượt" |
| cắt phiên | truncation | Định nghĩa 01.7 | |
| lợi tức | return | Định nghĩa 01.8 | |
| hệ thức truy hồi | recursive relation | Mệnh đề 01.9 | như Bài 02; không dùng "hệ thức đệ quy" |
| cận trên của lợi tức | upper bound on the return | §3.2 | trang "Cận trên của lợi tức"; bảng "Các kết quả chính" ghi "cận trên lợi tức" |
| thế cờ sau nước đi | afterstate | Định nghĩa 01.10 | chỉ trong luật một bước |
| chính sách | policy | Định nghĩa 01.11 | |
| chính sách ngẫu nhiên; chính sách tất định | stochastic policy; deterministic policy | Định nghĩa 01.11, 01.12 | |
| giá trị; hàm giá trị | value; value function | Định nghĩa 01.13 | |
| mô hình (của tác tử, dự báo động lực) | model | Định nghĩa 01.15 | $\hat f$, $\hat P$ trên trang "Mô hình" |
| mô hình sai | incorrect model | Ví dụ 01.10 | trang "Khi mô hình sai"; Sutton và Barto §8.3 "When the Model Is Wrong" |
| lập kế hoạch | planning | Định nghĩa 01.15 | |
| phương pháp có mô hình; phi mô hình | model-based; model-free | Định nghĩa 01.15 | |
| mô hình phân phối; mô hình mẫu | distribution model; sample model | §4.3, một dòng | Sutton và Barto §8.1; ghi chú diễn giả trang "Mô hình" |
| giả thuyết phần thưởng | reward hypothesis | Nhận xét 01.17 | |
| giả thuyết hợp lý; giả thuyết không hợp lý | — | §5.2, §5.4 | thuật ngữ của học phần, không dịch; thay "áp dụng được", "gặp khó" trên trang |
| phần thưởng đặt sai | misspecified reward | §5.4 | |
| tín hiệu vô hướng | scalar signal | Nhận xét 01.17 | |
| nhiều mục tiêu; thứ tự từ điển | multi-objective; lexicographic ordering | §5.4 | |
| chính sách trộn | mixed policy | §5.4 | $\pi_{\text{trộn}}$; trang "Khi giả thuyết không hợp lý" |
| MDP có ràng buộc | constrained MDP | §5.4 | "MDP" giữ (VP-RL-11); viết đủ "quá trình quyết định Markov (Markov decision process, MDP)" ở lần đầu |
| khai thác kẽ hở (của phần thưởng) | reward hacking | §5.4 | trang "Khi phần thưởng đặt sai" |
| thăm dò; khai thác | exploration; exploitation | Nhận xét 01.18 | |
| gán công | credit assignment | Nhận xét 01.18 | |
| bài toán chọn lặp lại một bước | multi-armed bandit | Định nghĩa 01.19 | khớp Bài 11 |
| xấp xỉ hàm | function approximation | mục hệ quả | |
| gradient chính sách | policy gradient | mục hệ quả | |
| tự chơi | self-play | §5.3 | `exercises.md` 01.15 |
| mạng nơ-ron | neural network | §5.3 | |
| mô hình ngôn ngữ; mô hình phần thưởng | language model; reward model | §5.3 | |
| tìm kiếm cây Monte Carlo | Monte Carlo tree search, MCTS | §4.3 | giữ "Monte Carlo", "MCTS" (VP-RL-11) |
| tinh chỉnh có giám sát | supervised fine-tuning | §5.3 | |

Tên riêng giữ nguyên: TD-Gammon, AlphaGo, DQN (Deep Q-Network), InstructGPT, DeepSeek-R1-Zero, ANYmal, CoastRunners, Atari, KL (phạt Kullback–Leibler, viết đủ ở lần đầu).

## 9. Bài tập

Một bộ đếm Bài tập chung cho ghi chú và `exercises.md` (CLAUDE.md của học phần). Bài tự soạn chỉ ở ghi chú (BT-RL-1). `exercises.md` chỉ lấy bài của giáo trình. Sutton và Barto 3.1–3.3 để ở Bài 02 (Bài tập 02.18–02.20; quyết định G1). Cột "Mục tiêu" ghi mục trên trang mục tiêu (M1–M6, mục 1.3); "GC9" là mục tiêu 9 của ghi chú.

**Ghi chú, bài tập cuối mục** (có gợi ý, lời giải):

| Số | Bài | Mục | Mục tiêu | Trang chiếu | Nguồn số |
|---|---|---|---|---|---|
| 01.1 | Trạng thái và quan sát của robot dọn dãy bốn ô | §2.2 | M2, M4 | — | giữ |
| 01.2 | Nhận dạng tín hiệu học | §2.3 | M1, M3 | `L01-2-13` | giữ |
| 01.3 | Lợi tức trên dãy bốn ô có ghế | §3.2 | M3 | `L01-3-10` | $G_0..G_4=0;\,0;\,1;\,1;\,0$ |
| 01.4 | Lợi tức tích lũy: chứng minh $G_0=\sum_{k=1}^{t}R_k+G_t$ | §3.2 | M3 | — | câu (b) cũ về số phép cộng đã bỏ |
| 01.5 | Chính sách tất định và ngẫu nhiên ở $q$ | §4.1 | M5 | — | `so-lieu.md` nhóm 2 |
| 01.6 | Giá trị của robot dưới một chính sách ngẫu nhiên | §4.2 | M5 | — | $\tfrac1{16}$ |
| 01.7 | Có mô hình hay không | §4.3 | M4 | — | ước lượng robot trượt từ số lần đếm |
| 01.8 | Quy tắc phá hòa trong mô hình sai | §4.3 | M4 | — | `so-lieu.md` nhóm 6 |
| 01.9 | Hai mã hóa khác ở thế cờ $p$ | §5.2 | M6 | — | `so-lieu.md` nhóm 4 |

**Ghi chú, Bài tập củng cố** (ba mức):

| Số | Mức | Bài | Mục tiêu | Trang chiếu |
|---|---|---|---|---|
| 01.10 | nhận biết | Thế cờ $p''$: tác tử, môi trường, $\mathcal A(p'')$, nước ô 5 không hợp lệ, phần thưởng và giá trị sau X 6 | M2, M5 | bài tổng hợp `L01-6-12`, `L01-6-13` (thêm câu (d) đổi mã hóa, chỉ trên trang) |
| 01.11 | tính toán | Lợi tức theo hai góc nhìn trong Tic-tac-toe | M3 | — |
| 01.12 | vận dụng | Học chơi trò chơi Atari từ ảnh màn hình | M4, M6 | `L01-5-03` |
| 01.13 | vận dụng | Ba thành phần trong AlphaGo | M4, M5, M6 | — |

**`exercises.md`** (Sutton và Barto 2018, §1.5; đề nguyên văn ở `phan-tich-nguon.md` mục 2):

| Số | Bài giáo trình | Trang in | Mức | Mục tiêu | Mục của bảng mạch | Cách dùng ở mức bối cảnh |
|---|---|---|---|---|---|---|
| 01.14 | 1.3 Chơi luôn tham lam | 12–13 | nhận biết | M5 | 4 | trả lời bằng nhu cầu thăm dò ở mức trực quan; không có ε-tham lam; trang `L01-4-15` "Bài tập: tham lam và thăm dò" |
| 01.15 | 1.1 Tự chơi | 12 | vận dụng | M2, M4 | 4 | đối thủ cũng học thì môi trường của X đổi theo thời gian; giữ chữ "random opponent" của đề |
| 01.16 | 1.2 Đối xứng | 12 | vận dụng | M5 | 4 | trạng thái tương đương do đối xứng; câu "giá trị có nhất thiết bằng nhau" trả lời bằng giá trị phụ thuộc chính sách của đối thủ |
| 01.17 | 1.5 Các cải tiến khác | 13 | vận dụng | M1, M6, GC9 | 6 | nối với các phần của học phần; không có trang chiếu (trang `L01-6-11` bỏ theo tác giả 2027-01-03) |

- Đề các bài 1.1–1.5 nói về "the reinforcement learning player" của §1.5, tức người chơi lưu một bảng ước lượng xác suất thắng và sửa bảng từ các ván đã chơi. Phần "Hướng dẫn và ký hiệu" của `exercises.md` tả người chơi này bằng một đoạn lời, không có công thức cập nhật (GC-RL-22). Lời giải chỉ dùng khái niệm của Bài 01.
- Bài 1.4 (học từ nước thăm dò), 2.1 và 2.2 (ε-tham lam) không dùng ở Bài 01; đề xuất đưa vào `exercises.md` Bài 06 khi dựng lại bài đó.
- Trang "Bài tập về nhà" (`L01-7-04`): bảng `Mục | Tệp bài tập | Ghi chú bài giảng`, mỗi bài đặt ở mạch cấp kiến thức cuối cùng nó cần: mạch 2: ghi chú 01.1, 01.2; mạch 3: 01.3, 01.4, 01.11; mạch 4: `exercises.md` 01.14, 01.15, 01.16, ghi chú 01.5–01.8, 01.10; mạch 5: ghi chú 01.9, 01.12, 01.13; mạch 6: `exercises.md` 01.17. Bảng mạch của `exercises.md` cùng cách xếp.

## 10. Phân loại chủ đề (`note-topic-id`, bốn nhóm; chỉ ở đây, không thành mục của ghi chú)

Tám khái niệm ở tầng đầy đủ là `cốt lõi` (ngoại lệ GC-RL-23 cho Bài 01, vượt giới hạn hai đến bốn khái niệm của GC18). Mã `lec-01-topic-*` không trang nào ngoài Bài 01 dẫn. Thứ tự trong ghi chú sau lượt 2027-01-03: topic-13 (§5.1) đứng trước topic-12 (§5.3), topic-15 (Tình huống 01.9) trước topic-14 (mục hệ quả); mã giữ nguyên.

| `note-topic-id` | Chủ đề | Nhóm | Mục ghi chú | Mạch |
|---|---|---|---|---|
| `lec-01-topic-01` | Bài toán quyết định tuần tự, thế cờ $p$ | cầu nối | §1.1 | 1 |
| `lec-01-topic-02` | Cây trò chơi cần biết cách chơi của đối thủ | bổ sung | §1.2 | 1 |
| `lec-01-topic-03` | Tác tử và ranh giới tác tử–môi trường | cốt lõi | §2.1 | 2 |
| `lec-01-topic-04` | Môi trường, trạng thái, quan sát, động lực, vòng tương tác | cốt lõi | §2.2 | 2 |
| `lec-01-topic-05` | Tín hiệu học: nhãn, dữ liệu không nhãn, phần thưởng | cốt lõi | §2.3 | 2 |
| `lec-01-topic-06` | Phần thưởng, phiên, phần thưởng trễ | cốt lõi | §3.1 | 3 |
| `lec-01-topic-07` | Lợi tức, hệ thức truy hồi, cận trên | cốt lõi | §3.2 | 3 |
| `lec-01-topic-08` | Bài toán Tic-tac-toe | cầu nối | §3.3 | 3 |
| `lec-01-topic-09` | Chính sách ngẫu nhiên và chính sách tất định | cốt lõi | §4.1 | 4 |
| `lec-01-topic-10` | Hàm giá trị | cốt lõi | §4.2 | 4 |
| `lec-01-topic-11` | Mô hình, lập kế hoạch, mô hình sai | cốt lõi | §4.3 | 4 |
| `lec-01-topic-13` | Giả thuyết phần thưởng: phát biểu, khi hợp lý, khi đặt sai, khi không hợp lý | cốt lõi | §5.1, §5.2, §5.4 | 5 |
| `lec-01-topic-12` | Ứng dụng: TD-Gammon, AlphaGo, DQN, quảng cáo, ANYmal, xe tự hành, InstructGPT, DeepSeek-R1-Zero | bổ sung | §5.3 | 5 |
| `lec-01-topic-15` | Bay lượn theo cột khí nóng: chọn phần thưởng | bổ sung | `## Tình huống áp dụng và ứng dụng` | — (chỉ ghi chú) |
| `lec-01-topic-14` | Các hệ quả và bảy phần của học phần | cầu nối | `## Các hệ quả của giả thuyết và các phần của học phần` | 6 |
| `lec-01-topic-16` | Khi nào giả thuyết phần thưởng đúng; chính sách trên lịch sử | đọc thêm | `## Đọc thêm: Khi nào giả thuyết phần thưởng đúng` | — |

## 11. Rủi ro và quyết định (trạng thái ngày 2027-01-03)

1. **Trần trang.** 71/72 trang. Đã xử lý: tác giả gộp mạch 5 và mạch 6 cũ, bỏ bảy trang, thêm sáu trang (`storyboard.md` mục 7).
2. **Mật độ trang cụm.** Thay trần số đếm bằng trần diện tích (NT-RL-25): 0 trang vượt trần, 15 trang trên mục tiêu 55 %, tác giả duyệt (`storyboard.md` mục 4). Chữ thừa chuyển sang ghi chú diễn giả hoặc tách trang, không thu chữ.
3. **Một khối định nghĩa cho tác tử và môi trường.** Giữ: Định nghĩa 01.2 một khối có hai đoạn đậm **Tác tử**, **Môi trường**, vì Bài 02 dẫn số này cho cả hai; trang `L01-2-02` trích phần tác tử, trang `L01-2-04` mô tả môi trường không có nhãn "Định nghĩa." (NT-RL-27 c).
4. **Nguồn của oẳn tù tì.** Đã bỏ: ví dụ chính sách ngẫu nhiên tốt hơn mọi chính sách tất định không có nguồn có trang; chính sách trộn của mạch 5 chỉ tốt hơn theo mục tiêu có ngưỡng (mục 3).
5. **Nguồn chưa mở toàn văn.** Giữ như `phan-tich-nguon.md`: câu chữ blog OpenAI 2016; "Reward is enough" (chỉ qua trích dẫn); số trang kỷ yếu của Ouyang và cộng sự; tập, số bài của Vamplew và cộng sự. Câu trích chỉ đặt trong ngoặc kép sau khi chép từ trang gốc.
6. **Liên hệ thực tế ngoài danh sách đã kiểm.** AlphaZero, MuZero và mê cung của Silver (2015) không dùng. Ba ứng dụng thêm ngày 2027-01-03 (ANYmal, xe tự hành, DeepSeek-R1-Zero) có nguồn trong thư mục của ghi chú.
7. **Bài tập 1.1–1.5 nói về người chơi có học.** Giữ: người chơi tả bằng lời trong `exercises.md`, không có công thức; lời giải không cần sai phân thời gian.
8. **Sửa Bài 02 đã công bố** (mục 7.2). Đã làm ở G6 của lượt 2026-12-27. Tình huống đánh lại ngày 2027-01-03 không ảnh hưởng: ghi chú Bài 05 dẫn Tình huống 01.1 (TD-Gammon), ghi chú Bài 06 dẫn 01.3 (DQN) và 01.9 (bay lượn), đều đúng số mới.
9. **Thang chấm của người chấm độc lập.** Với mạch 2–5, hai tiêu chí "hiểu trực quan thuật toán" và "từ lý thuyết đến thuật toán" chấm theo "hiểu trực quan khái niệm" và "từ khái niệm đến bài toán con" (quyết định G1). Mạch 1 giữ miễn trừ của khung mở đầu.
10. **Trùng nội dung giữa cụm phần thưởng và mạch 5.** "Phần thưởng nói điều cần đạt, không nói cách đạt" chỉ ở ghi chú diễn giả `L01-3-02` (cờ vua thưởng ăn quân) và ở `L01-6-05`, Ví dụ 01.13.
11. **Độ dài ghi chú** 16 534 trên trần 16 000 (mục 6). Tác giả duyệt mức vượt ngày 2027-01-03.
12. **Câu chỉ tới bài sau** (VP20). Trang "Bảy phần của học phần" và mục hệ quả của ghi chú là nội dung của bài. Ngoài chúng, ghi chú và deck không có câu "sẽ học ở…". Trang "Tài liệu tham khảo" giữ một dòng nối Bài 02 theo CLAUDE.md của học phần.
13. **Lệch tên giữa deck và ghi chú, `exercises.md`** (báo tác giả; không sửa trong lượt đồng bộ): câu hỏi trung tâm ở đoạn dẫn của ghi chú; tên §2 của ghi chú "Tác tử, môi trường và tín hiệu học" so với mạch 2 "Tác tử và Môi trường"; §5.2 "Khi giả thuyết áp dụng được" so với trang "Khi giả thuyết hợp lý"; Bài tập 01.14 "Chơi luôn tham lam" so với trang "Bài tập: tham lam và thăm dò".
