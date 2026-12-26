# Dàn ý Bài 01: Giới thiệu Học tăng cường (dựng lại theo GC-RL-22, GC-RL-23, NT-RL-19)

Bản kế hoạch G1 của lượt dựng lại 2026-12-26 (`planning/quy-trinh-dung-bai.md` mục 3). Bản này thay dàn ý ngày 2026-12-23 (deck 72 trang, 7 mạch, có mạch sai phân thời gian và mạch ε-tham lam); bản cũ còn trong lịch sử git (commit 51a6056).

**Căn cứ.**
- Quy định của tác giả ngày 2026-12-26 (nhật ký yêu cầu thay đổi hàng 81–89):
  - GC-RL-22: Bài 01 chỉ làm rõ bối cảnh, ứng dụng và các phần của học phần; có phần giả thuyết phần thưởng; chính sách tất định là trường hợp con của chính sách ngẫu nhiên;
  - GC-RL-23, NT-RL-19: khung trình bày khái niệm, cả tám khái niệm của Bài 01 ở tầng đầy đủ;
  - NT-RL-8: bìa không có dòng luận điểm;
  - NT-RL-18: cụm khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch.
- Quy định có sẵn: GC-RL-1, GC-RL-4, GC-RL-20 (Bài 01–03), GC-RL-21, NT-RL-13, NT-RL-15, VP-RL-11, BT-RL-1; `tools/courses/rl-plan/luat-co-dinh.md`.
- Quyết định G1 của điều phối viên: `scratchpad/lec01/quyet-dinh-g1.md`. Mọi quyết định ở đó thắng kế hoạch `scratchpad/lec01/ke-hoach-bai01.md`.
- Khung khái niệm, tám bảng: `scratchpad/lec01/khung-khai-niem.md` mục 3. Bảng ở mục 3 dưới đây đã sửa theo quyết định G1: không có chiết khấu, giá trị viết bằng kỳ vọng, bỏ nhầm lẫn không có nguồn.
- Kiểm nguồn: `scratchpad/lec01/phan-tich-nguon.md` (2026-12-26). Chỉ dùng nhận định đã kiểm; mọi trang ghi theo bản in.
- Số liệu: `scratchpad/lec01/so-lieu.py`, `so-lieu.md` (mọi `assert` đạt). Mọi số ở mục 4 lấy từ đó.
- Giáo trình: Sutton và Barto (2018), Chương 1 (§1.1–1.4 cho bối cảnh, ví dụ, thành phần; §1.5 cho Tic-tac-toe và bài tập 1.1–1.5); §3.1–3.2 ở mức trực quan; Chương 16 cho ứng dụng.

**Ranh giới Bài 01 / Bài 02 (đã chốt).**
- Bài 01 không có thuật toán học: không có cập nhật sai phân thời gian, không có nước ε-tham lam, không có định lý hội tụ, không có phân tích một bước.
- Bài 01 không có chiết khấu. Lợi tức là tổng trên lượt hữu hạn, $T\le L$.
- Bài 01 chỉ có chính sách trên trạng thái, trên Tic-tac-toe quan sát đầy đủ. Một câu nói rằng khi quan sát không đủ, chính sách dùng lịch sử.
- Bài 02 nhắc lại Định nghĩa 01.2, 01.3, 01.7–01.13, 01.15, 01.17 bằng "Nhắc lại:" và mở rộng sang quỹ đạo vô hạn, tính Markov, hàm động lực, lợi tức chiết khấu, $q_\pi$.
- Định nghĩa 02.12 đổi thành "Nhận xét 02.12 (Chính sách trên MDP)", giữ số, nhắc Định nghĩa 01.11–01.12 (mục 7).

**Không dùng trong phần sinh viên đọc:** câu chỉ tới bài sau kiểu "sẽ học ở…" (VP20). Bảng "các phần của học phần" là nội dung của mạch 6, nên được phép.

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.1 Câu hỏi trung tâm (một ý)

**Bài toán của Học tăng cường được mô tả bằng những thành phần nào?**

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" chỉ có câu trên (TB20, NT11).
- Câu trả lời của từng mạch đặt ở ghi chú diễn giả. Câu trả lời cả bài đặt ở trang "Tổng kết".
- Đoạn dẫn của ghi chú (GC16, GC-RL-1) nêu câu hỏi trên cùng năm đối tượng chính:
  - tác tử, môi trường và vòng tương tác;
  - phần thưởng và lợi tức;
  - chính sách, hàm giá trị và mô hình;
  - giả thuyết phần thưởng;
  - các phần của học phần.
- Bìa (NT-RL-8 bản 2026-12-26) gồm: "Học tăng cường và lập kế hoạch", "Bài 01", "Giới thiệu Học tăng cường", "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội", "Năm học 2026–2027, học kỳ 1". Không có dòng luận điểm.

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Ở thế cờ Tic-tac-toe $p$ (X ở ô 3, 5; O ở ô 2, 7, 8; đến phiên X), X có bốn nước hợp lệ, và thắng thua chỉ biết khi ván kết thúc.
2. Người chơi X là tác tử. Bàn cờ, luật chơi và người chơi O là môi trường. Ván X 4, O 1, X 6 là dãy $O_0=p$, $A_0=4$, $R_1=0$, $O_1=q$, $A_1=6$, $R_2=1$.
3. Phần thưởng chỉ khác $0$ ở chuyển cuối, nên $R_1$ không phân biệt nước 1 (thua) với nước 4 (thắng). Lợi tức $G_0$ bằng $0$ ở ván thua và $1$ ở ván thắng, nên phân biệt được.
4. Một chính sách chọn nước ở mọi thế cờ. Ở $q$, chọn đều cho giá trị $\tfrac12$; chính sách tất định "thắng ngay, nếu không thì chặn, nếu không thì ô nhỏ nhất" cho giá trị $1$. Muốn tính trước các giá trị đó, X cần một mô hình của O.
5. Mọi ví dụ trên đều giả thiết mục tiêu là kỳ vọng của tổng phần thưởng. Giả thuyết đó đúng cho nhiều ứng dụng và gặp khó khi có nhiều mục tiêu, ràng buộc an toàn hoặc phần thưởng đặt sai. Mỗi hệ quả của nó mở một phần của học phần.

### 1.3 Mục tiêu học tập

**Deck**: hai trang (NT-RL-13, quyết định G1). Mỗi trang mở bằng "Sau bài này, sinh viên có thể:" (8 âm tiết); mỗi mục tiêu định tính, một dòng ≤ 12 âm tiết; mỗi trang ≤ 60 âm tiết.

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| M1 | Nhận diện tác tử, môi trường của một bài toán. | 11 | 2 | 01.1, 01.10, 01.12; 01.15 |
| M2 | Phân biệt phần thưởng với nhãn. | 7 | 2, 3 | 01.2 |
| M3 | Giải thích lợi tức của một lượt. | 8 | 3 | 01.3, 01.4, 01.11 |
| M4 | Phân biệt chính sách ngẫu nhiên và tất định. | 10 | 4 | 01.5; 01.14 |
| M5 | Phân biệt hàm giá trị với mô hình. | 8 | 4 | 01.6, 01.7, 01.8, 01.13; 01.16 |
| M6 | Mô tả một ứng dụng bằng bốn thành phần. | 9 | 5 | 01.12, 01.13 |
| M7 | Đánh giá khi nào giả thuyết phần thưởng đứng vững. | 11 | 6 | 01.9 |
| M8 | Giải thích vì sao học phần chia thành các phần. | 11 | 6 | 01.17 |

Trang 1 (M1–M4): 8 + 36 = 44 âm tiết. Trang 2 (M5–M8): 8 + 39 = 47 âm tiết.

**Ghi chú** (danh sách đầy đủ; mỗi dòng động từ + đối tượng):

1. Mô tả một bài toán ra quyết định bằng tác tử, môi trường, trạng thái, quan sát, hành động và vòng tương tác; chỉ ra ranh giới giữa tác tử và môi trường và một trường hợp trạng thái khác quan sát.
2. Phân biệt phần thưởng với nhãn của học có giám sát và với dữ liệu không nhãn của học không giám sát.
3. Viết phần thưởng của từng chuyển trong một lượt; tính lợi tức của một lượt hữu hạn bằng hệ thức truy hồi, đi ngược từ cuối lượt.
4. Kiểm một quy tắc chọn hành động có phải chính sách hay không; phân biệt chính sách ngẫu nhiên với chính sách tất định và viết chính sách tất định dưới dạng phân phối.
5. Tính giá trị của một trạng thái dưới một chính sách bằng liệt kê các diễn biến; giải thích vì sao giá trị phụ thuộc chính sách và khác phần thưởng.
6. Phân biệt mô hình với hàm giá trị và chính sách; giải thích lập kế hoạch dùng mô hình thế nào và vì sao mô hình sai dẫn tới lựa chọn sai.
7. Chỉ ra tác tử, môi trường, hành động, phần thưởng của một hệ thống Học tăng cường thực tế.
8. Phát biểu giả thuyết phần thưởng; đánh giá một mục tiêu có quy được về kỳ vọng của tổng phần thưởng hay không; nối mỗi hệ quả của giả thuyết với một phần của học phần.

### 1.4 Khung lý thuyết chung

- **Bài toán trung tâm:** như 1.1.
- **Đối tượng chung:**
  - tác tử, môi trường;
  - bước $t=0,1,\dots$, thời điểm kết thúc $T\le L$;
  - trạng thái $S_t\in\mathcal S$ hữu hạn, quan sát $O_t$, lịch sử $H_t$;
  - hành động $A_t\in\mathcal A(S_t)$;
  - phần thưởng $R_{t+1}$ với $\lvert R_{t+1}\rvert\le R_{\max}$;
  - lợi tức $G_t=R_{t+1}+\dots+R_T$;
  - chính sách $\pi(a\mid s)$, chính sách tất định $\pi:\mathcal S\to\mathcal A$;
  - giá trị $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$;
  - mô hình $\hat p$ dự báo $(S_{t+1},R_{t+1})$ từ $(S_t,A_t)$.
- **Giả thiết:**
  - các tập hữu hạn;
  - lượt hữu hạn, $T\le L$, không chiết khấu;
  - luật của môi trường không đổi trong một bài toán;
  - quan sát đầy đủ trên Tic-tac-toe; quan sát một phần chỉ trên robot dãy bốn ô.
- **Chuỗi khái niệm:** tác tử, môi trường → vòng tương tác, trạng thái, quan sát → tín hiệu học → phần thưởng → lợi tức → chính sách → hàm giá trị (kỳ vọng của lợi tức dưới chính sách) → mô hình (dự báo môi trường, dùng để lập kế hoạch) → giả thuyết phần thưởng → hệ quả H1–H7 → bảy phần của học phần.
- **Sơ đồ neo** (TB2, NT-RL-19): vòng tương tác gồm hai khối "tác tử", "môi trường", mũi tên "hành động" và mũi tên "trạng thái, phần thưởng". Bên trong khối tác tử có ba ô "chính sách", "giá trị", "mô hình"; ô mô hình vẽ như bản sao nhỏ của môi trường. Mỗi cụm khái niệm tô phần của mình (NT25, NT32). Lợi tức vẽ thành dòng thời gian các phần thưởng dưới vòng.

## 2. Bố cục mạch (GC-RL-22, GC-RL-23, NT-RL-19; bài không có thuật toán)

Bài 01 không có bài toán–thuật toán theo mười bước của NT-RL-14. Mạch 1 làm bước 1–2 (bài toán, ví dụ). Các mạch 2–4 trình bày tám khái niệm theo khung GC-RL-23, NT-RL-19, ở tầng đầy đủ. Mạch 5 làm bước 3 (ứng dụng có nguồn). Mạch 6 trình bày giả thuyết phần thưởng, các hệ quả và các phần của học phần. Mạch 7 là "Tổng kết". Không có mạch "Phụ lục". `order_check.py` miễn cho Bài 01, lý do ghi trong `review-log.md` (quyết định G1).

| Mạch | Mã | Tên mạch (h2) | `p.strand-keys` (NT-RL-18: kiến thức thu được sau mạch) | Ghi chú | Trang |
|---|---|---|---|---|---:|
| 1 | `L01-A` | Mở đầu (không có trang tiêu đề mạch) | — | `## 1. Bài toán quyết định tuần tự` | 7 |
| 2 | `L01-B` | Tác tử, môi trường và tín hiệu học | ranh giới tác tử–môi trường · vòng tương tác · trạng thái và quan sát · ba dạng tín hiệu học | `## 2.` cùng tên | 14 |
| 3 | `L01-C` | Phần thưởng và lợi tức | phần thưởng của một chuyển · phần thưởng trễ · lợi tức của một lượt · hệ thức truy hồi của lợi tức | `## 3.` | 11 |
| 4 | `L01-D` | Chính sách, hàm giá trị và mô hình | chính sách ngẫu nhiên · chính sách tất định · giá trị dưới một chính sách · mô hình của môi trường · lập kế hoạch | `## 4.` | 15 |
| 5 | `L01-E` | Ứng dụng của Học tăng cường | bốn thành phần của một hệ thống thực · phần thưởng của trò chơi · phần thưởng từ hành vi người dùng · phần thưởng từ mô hình phần thưởng | `## 5.` | 5 |
| 6 | `L01-F` | Giả thuyết phần thưởng và các phần của học phần | giả thuyết phần thưởng · giới hạn của phần thưởng vô hướng · khai thác kẽ hở của phần thưởng · bảy phần của học phần | `## 6.` | 11 |
| 7 | `L01-G` | Tổng kết | tác tử và môi trường · phần thưởng và lợi tức · chính sách, giá trị, mô hình · giả thuyết phần thưởng | `## Tóm tắt chương` | 7 |
| | | | | **Tổng** | **70** |

70 ≤ 72 (NT-RL-15(a)); bảy mạch ≤ 8. Dự phòng 2 trang cho tách trang vượt mật độ ở G5; trang nào thêm phải bớt một trang trong cùng mạch.

Cụm khóa không có số, không có đối tượng của ví dụ, không có mệnh đề (NT-RL-18 bản 2026-12-26: "cần thể hiện bằng các kiến thức thu được sau khi học mạch"). Ghi chú diễn giả của mỗi trang tiêu đề mạch (40–100 âm tiết) nêu kết quả kế thừa, việc của mạch, kết quả trao đi.

**Mỗi cụm khái niệm ở tầng đầy đủ** (NT-RL-19: 3–4 trang; không có trang tiêu đề hay trang tổng kết riêng cho từng khái niệm):

| Trang của cụm | Thành phần GC-RL-23 | Hình |
|---|---|---|
| mở cụm | nhu cầu + trực quan, trên ví dụ xuyên suốt | sơ đồ neo, phần của khái niệm được tô |
| định nghĩa | khối định nghĩa; thuộc tính thiết yếu có nhãn đậm; bảng `Thành phần \| Vai trò` khi có công thức | — |
| ví dụ và phi ví dụ | hai ví dụ (ví dụ thứ hai khác ở một đặc điểm không thiết yếu) bên trái; phi ví dụ bên phải, thuộc tính bị vi phạm được tô | hai hình nhỏ cùng khung hoặc bảng |
| tính chất, quan hệ, liên hệ thực tế | tính chất có phép kiểm số; quan hệ với khái niệm đã có; một hệ thống thật có nguồn (nguồn ở ghi chú diễn giả) | bảng ba hàng hoặc hình nhỏ |

Tín hiệu học dùng 3 trang (quyết định G1): trang mở cụm gộp với định nghĩa, vì định nghĩa là phép so sánh ba dạng trên một hình.

### Mạch 1. Mở đầu (khung NT11; mã `L01-A`, 7 trang)

Không có trang tiêu đề mạch. Câu chuyện: X đứng trước bốn nước ở $p$, kết quả chỉ biết khi hết ván; bài toán là mô tả tình huống đó bằng các thành phần chung cho mọi bài toán cùng loại.

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | A01 | (bìa) | NT-RL-8 bản 2026-12-26, không có luận điểm | — |
| 2 | A02 | Tiên quyết và quy ước | "Nhắc lại:" kỳ vọng, kỳ vọng có điều kiện, học có giám sát (nhãn, mất mát); "Ký hiệu:" bước $t$, chỉ số $t+1$ cho phản hồi, $\mathbb E_\pi$ | — |
| 3 | A03 | Mục tiêu học tập | M1–M4 | — |
| 4 | A04 | Mục tiêu học tập | M5–M8 (cùng tiêu đề, trang tiếp) | — |
| 5 | A05 | Nội dung | sáu khối đánh số 2–7, khớp `#/N` | `noi-dung-deck.svg` |
| 6 | A06 | Bài toán quyết định tuần tự: thế cờ $p$ | ba đặc điểm của bài toán (chọn liên tiếp; mỗi hành động đổi tình huống sau; đánh giá đến sau cả chuỗi); bàn cờ $p$, bốn ô trống 1, 4, 6, 9; một dòng: sau nước 9 X thắng chắc, sau ba nước kia kết quả tùy O | `ban-co-p.svg` |
| 7 | A07 | Vấn đề trung tâm | hộp "Câu hỏi:" mục 1.1 | — |

- **Ghi chú diễn giả A06** chứa cây trò chơi hai mức. Bốn xác suất $\tfrac23,\tfrac13,\tfrac23,1$ đúng khi O chọn đều và X thắng ngay nếu được; khi O thắng ngay nếu được, ba số đầu thành $0$. Quyết định G1: trang "cây trò chơi" và trang "ứng dụng" của mạch 1 bỏ.
- **Câu hỏi của mạch** (NT33): không có; khung NT11 được miễn.
- **Ghi chú:** `## 1. Bài toán quyết định tuần tự` (≈ 900 từ).
  - Đoạn mở (≈ 150): bài toán và ba đặc điểm; hình sơ đồ neo.
  - `### 1.1 Ví dụ: Tic-tac-toe` (≈ 450): luật, tám đường thẳng hàng, Ví dụ 01.1 (thế cờ $p$ và bốn nước).
  - `### 1.2 Cây trò chơi cần biết cách chơi của đối thủ` (≈ 200): hình cây hai mức, bốn xác suất, Nhận xét 01.1 rút gọn. Hai gạch giữ: cần biết đối thủ, không gian lớn ($255\,168$ ván, $5\,478$ thế cờ; backgammon khoảng $10^{20}$ thế cờ, Sutton và Barto §1.5). Bỏ câu "Học tăng cường xử lý giới hạn thứ nhất và thứ ba…", vì câu đó nói về phép học không còn trong bài.
  - "Câu hỏi tự kiểm tra" (≈ 100).

### Mạch 2. Tác tử, môi trường và tín hiệu học (mã `L01-B`, 14 trang)

Trang tiêu đề `L01-B00`, `id="mach-2"`. Ví dụ tính tay của mạch (NT23): dãy tương tác của ván X 4, O 1, X 6, thuộc cụm môi trường.

| # | Mã | Tiêu đề | Thành phần | Nội dung chính | Hình |
|---|---|---|---|---|---|
| 1 | B00 | Tác tử, môi trường và tín hiệu học | tiêu đề mạch | cụm khóa mục 2 | — |
| 2 | B01 | Ai chọn nước ở thế cờ $p$ | tác tử: nhu cầu + trực quan | X chọn trong $\mathcal A(p)=\{1,4,6,9\}$; O cũng chọn nước, nhưng X không điều khiển O | `vong-tuong-tac-deck.svg`, tô khối tác tử |
| 3 | B02 | Tác tử | định nghĩa | Định nghĩa 01.2 (phần tác tử): bộ phận ra quyết định; ở mỗi bước nhận quan sát, chọn $A_t\in\mathcal A(S_t)$. Thuộc tính: **ra quyết định**; **chỉ gồm những gì tác tử điều khiển được** | — |
| 4 | B03 | Tác tử: ví dụ và phi ví dụ | ví dụ, phi ví dụ | ví dụ: người chơi X; chương trình chọn trái, phải, hút của robot (khác ở loại hành động). Phi ví dụ: người chơi O (vi phạm "điều khiển được"); bánh xe, cảm biến của robot (Sutton và Barto §3.1, tr. 50) | hai hình nhỏ cùng khung |
| 5 | B04 | Tác tử: ranh giới và liên hệ thực tế | tính chất, quan hệ, liên hệ | ranh giới do người mô hình hóa chọn, theo quyền điều khiển, không theo hiểu biết (Sutton và Barto §3.1); chính sách, giá trị, mô hình nằm trong tác tử; InstructGPT: tác tử là mô hình ngôn ngữ (Ouyang và cộng sự 2022) | bảng ba hàng |
| 6 | B05 | Điều gì quyết định thế cờ kế tiếp | môi trường: nhu cầu + trực quan | sau nước của X, bàn cờ, luật và O cho thế cờ mới và kết quả | sơ đồ neo, tô khối môi trường |
| 7 | B06 | Môi trường, trạng thái và quan sát | định nghĩa | Định nghĩa 01.2 (phần môi trường), 01.3 rút gọn: môi trường là mọi thứ ngoài tác tử; trạng thái $S_t$ là cấu hình mà luật của môi trường dùng tới; quan sát $O_t$ là phần tác tử nhận; quan sát đầy đủ khi $O_t=S_t$ | bảng `Thành phần \| Vai trò` |
| 8 | B07 | Môi trường: ví dụ và phi ví dụ | ví dụ, phi ví dụ | ví dụ: bàn cờ, luật và O (ngẫu nhiên); dãy bốn ô (tất định, quan sát một phần: ba ô cho cùng "sạch"). Đặc điểm được phép đổi: tất định hay ngẫu nhiên, quan sát đầy đủ hay một phần. Phi ví dụ: bảng giá trị X tự ghi (vi phạm "ngoài tác tử") | `robot-four-cells.svg` (giữ) |
| 9 | B08 | Ví dụ: dãy tương tác của ván X 4, O 1, X 6 | ví dụ tính tay của mạch | bảng một hàng mỗi bước: $t$, $O_t$, $A_t$, $R_{t+1}$; $T=2$; nước O1 nằm trong phản hồi của chuyển đầu | bàn cờ $p\to q\to$ kết thúc |
| 10 | B09 | Môi trường: tính chất và liên hệ thực tế | tính chất, quan hệ, liên hệ | luật có thể ngẫu nhiên; trạng thái có thể khác quan sát (robot); mô hình là bản dự báo của môi trường trong tác tử; TD-Gammon: môi trường gồm bàn cờ, xúc xắc, đối thủ (Sutton và Barto §16.1) | bảng ba hàng |
| 11 | B10 | Tín hiệu học: ba dạng | nhu cầu + định nghĩa | Định nghĩa 01.5: nhãn đúng; dữ liệu không nhãn; phần thưởng đánh giá hành động đã chọn. Thuộc tính của phần thưởng: **đánh giá hành động đã chọn**; **không chỉ ra hành động đúng** | `learning-signals.svg` (sửa nhãn) |
| 12 | B11 | Tín hiệu học: ví dụ và phi ví dụ | ví dụ, phi ví dụ | ví dụ: nhãn "nước đúng ở $p$ là ô 9"; phần thưởng: nước 1 và nước 4 cùng nhận $R_1=0$. Phi ví dụ: tập ván của kiện tướng ghi (thế cờ, nước đi) là nhãn chỉ dẫn, vi phạm "đánh giá hành động đã chọn" | bảng hai cột |
| 13 | B12 | Tín hiệu học: tính chất và liên hệ thực tế | tính chất, quan hệ, liên hệ | phản hồi đánh giá phụ thuộc hành động đã chọn, phản hồi chỉ dẫn thì không (Sutton và Barto Ch. 2, tr. 25), nên phải thử một hành động mới biết nó tốt đến đâu; Nhận xét 01.6 (bốn khác biệt) thành bảng; AlphaGo: học có giám sát từ ván của người rồi Học tăng cường bằng tự chơi (Silver và cộng sự 2016) | bảng |
| 14 | B13 | Câu hỏi: ai thuộc môi trường | câu hỏi của mạch (NT33) | "Câu hỏi:" người chơi O thuộc tác tử hay môi trường; nếu O thắng ngay sau $A_t$, kết quả ghi ở đại lượng nào? Lời giải trên mặt trang: môi trường; $R_{t+1}$ | — |

- **Nhầm lẫn có nguồn** (GC11, chỉ ở ghi chú):
  - "tác tử là cả robot" (Sutton và Barto §3.1, ranh giới gần tác tử hơn ranh giới thân);
  - "môi trường là phần tác tử chưa biết" (§3.1: giới hạn của quyền điều khiển, không phải của hiểu biết);
  - "không có nhãn thì là học không giám sát" (§1.1, tr. 2).
- **Ghi chú:** `## 2. Tác tử, môi trường và tín hiệu học` (≈ 2 700 từ).
  - `### 2.1 Tác tử` (≈ 800).
  - `### 2.2 Môi trường, trạng thái và quan sát` (≈ 1 050), gồm Ví dụ 01.2 (robot), Ví dụ 01.3 (dãy tương tác), Nhận xét 01.4.
  - `### 2.3 Tín hiệu học` (≈ 700), gồm Định nghĩa 01.5, Nhận xét 01.6.
  - Bài tập 01.1, 01.2 (giữ), "Câu hỏi tự kiểm tra" (≈ 150).

### Mạch 3. Phần thưởng và lợi tức (mã `L01-C`, 11 trang)

Trang tiêu đề `L01-C00`, `id="mach-3"`. Ví dụ tính tay của mạch: lợi tức ngược của robot có chi phí, thuộc cụm lợi tức.

| # | Mã | Tiêu đề | Thành phần | Nội dung chính | Hình |
|---|---|---|---|---|---|
| 1 | C00 | Phần thưởng và lợi tức | tiêu đề mạch | cụm khóa mục 2 | — |
| 2 | C01 | Kết quả của ván ghi bằng con số nào | phần thưởng: nhu cầu + trực quan | sau mỗi nước, môi trường chấm chuyển vừa xảy ra bằng một số; mã hóa $(1,0,0)$ | `delayed-reward.svg` (giữ) |
| 3 | C02 | Phần thưởng | định nghĩa | Định nghĩa 01.7: $R_{t+1}\in\mathbb R$, $\lvert R_{t+1}\rvert\le R_{\max}$; lượt, thời điểm kết thúc $T\le L$, cắt lượt. Thuộc tính: **một số thực**; **mỗi chuyển một số**; **do bài toán quy định, ngoài tác tử** | bảng `Thành phần \| Vai trò` |
| 4 | C03 | Phần thưởng: ví dụ và phi ví dụ | ví dụ, phi ví dụ | ví dụ: ván X 4, O 1, X 6 cho $(R_1,R_2)=(0,1)$; robot có chi phí $-0{,}1$ mỗi lần di chuyển, $+1$ khi hút được rác (khác ở dấu). Phi ví dụ: "nước đúng là ô 9" (vi phạm "một số thực"); "tổng điểm cả ván" (vi phạm "mỗi chuyển một số") | bảng hai cột |
| 5 | C04 | Phần thưởng: tính chất và liên hệ thực tế | tính chất, quan hệ, liên hệ | phần thưởng đánh giá chuyển, không chỉ ra hành động tốt hơn; nhiều chuyển có phần thưởng $0$ (phần thưởng trễ); phần thưởng nói điều cần đạt, không nói cách đạt (Sutton và Barto §3.2, tr. 54); DQN: thay đổi điểm số của trò chơi, cắt về $\pm1$ khi huấn luyện (Mnih và cộng sự 2015); quảng cáo: $1$ nếu bấm, $0$ nếu không (Sutton và Barto §16.7, tr. 452) | bảng |
| 6 | C05 | $R_1$ không phân biệt nước 1 với nước 4 | lợi tức: nhu cầu + trực quan | hai ván từ $p$: thua (X1, O9) và thắng (X4, O1, X6); cùng $R_1=0$ | dòng thời gian hai ván |
| 7 | C06 | Lợi tức | định nghĩa | Định nghĩa 01.8: $G_t=R_{t+1}+\dots+R_T$, $G_T=0$; ghi chú bằng `\underbrace` và dòng chú giải (NT31) | — |
| 8 | C07 | Lợi tức: ví dụ và phi ví dụ | ví dụ, phi ví dụ | ví dụ: ván thua $G_0=0$; ván thắng $G_0=G_1=1$, $G_2=0$. Phi ví dụ: $R_{t+1}$ đứng riêng; tổng các phần thưởng trước bước $t$ (vi phạm "các phần thưởng sau bước $t$") | bảng |
| 9 | C08 | Ví dụ: tính lợi tức ngược | ví dụ tính tay của mạch + tính chất | Mệnh đề 01.9: $G_t=R_{t+1}+G_{t+1}$; robot $c=0{,}1$: bảng $t=4,3,2,1,0$ cho $0;\ 1;\ 0{,}9;\ 0{,}8;\ 0{,}7$; kiểm $3\cdot(-0{,}1)+1=0{,}7$ | bảng mỗi hàng một bước |
| 10 | C09 | Lợi tức: tính chất và liên hệ thực tế | tính chất, quan hệ, liên hệ | $\lvert G_t\rvert\le L R_{\max}$; lợi tức của một ván là số ngẫu nhiên; giá trị là kỳ vọng của lợi tức; TD-Gammon: phần thưởng chỉ khác $0$ ở bước thắng, nên lợi tức của một ván là $1$ khi thắng, $0$ khi không (Sutton và Barto §16.1, tr. 422) | — |
| 11 | C10 | Câu hỏi: lợi tức sau nước thắng | câu hỏi của mạch | "Câu hỏi:" X đánh nước thắng ở bước $t$. $G_{t+1}$ bằng bao nhiêu? Lời giải: $0$, vì $T=t+1$ | — |

- **Định nghĩa 01.10 (Bài toán Tic-tac-toe)** đặt cuối §3 của ghi chú: ghép các định nghĩa đã có thành bài toán đầy đủ, gồm luật một bước, $\sigma$, $L=5$. Trên deck chỉ có một dòng ở C04.
- **Ghi chú:** `## 3. Phần thưởng và lợi tức` (≈ 2 100 từ).
  - `### 3.1 Phần thưởng` (≈ 800).
  - `### 3.2 Lợi tức và hệ thức truy hồi` (≈ 900): Định nghĩa 01.8, Mệnh đề 01.9 có chứng minh, Ví dụ 01.4, 01.5.
  - `### 3.3 Bài toán Tic-tac-toe` (≈ 250): Định nghĩa 01.10.
  - Bài tập 01.3, 01.4, "Câu hỏi tự kiểm tra" (≈ 150).
  - Giả thuyết phần thưởng chuyển sang §6.

### Mạch 4. Chính sách, hàm giá trị và mô hình (mã `L01-D`, 15 trang)

Trang tiêu đề `L01-D00`, `id="mach-4"`. Ví dụ tính tay của mạch: giá trị của $q$ dưới $\pi_u$, $\pi_w$, $\pi_d$, thuộc cụm hàm giá trị.

| # | Mã | Tiêu đề | Thành phần | Nội dung chính | Hình |
|---|---|---|---|---|---|
| 1 | D00 | Chính sách, hàm giá trị và mô hình | tiêu đề mạch | cụm khóa mục 2 | — |
| 2 | D01 | Quy tắc chọn nước ở mọi thế cờ | chính sách: nhu cầu + trực quan | ở $q$, X chọn ô 6 hay ô 9; quy tắc nhận thế cờ, trả một nước, có thể kèm tung đồng xu | sơ đồ neo, tô ô chính sách |
| 3 | D02 | Chính sách | định nghĩa | Định nghĩa 01.11: $\pi(\cdot\mid s)$ là phân phối trên $\mathcal A(s)$ với mọi $s$. Thuộc tính: **xác định ở mọi trạng thái**; **chỉ đặt xác suất lên hành động hợp lệ**; **không âm, tổng bằng 1** | công thức có chú giải (NT31) |
| 4 | D03 | Chính sách: ví dụ và phi ví dụ | ví dụ, phi ví dụ | ví dụ: $\pi_u(6\mid q)=\pi_u(9\mid q)=\tfrac12$; $\pi_w(6\mid q)=1$. Phi ví dụ: "đánh ô 5" ở $q$ (vi phạm "hợp lệ"); $\tfrac12$ và $\tfrac13$ (vi phạm "tổng bằng 1"); $0{,}6$ và $0{,}6$ (tổng $1{,}2$); "đánh ô O định đánh" (dùng điều X không biết) | bảng hai cột |
| 5 | D04 | Chính sách tất định là trường hợp con | phân loại, tính chất, liên hệ | Định nghĩa 01.12: $\pi:\mathcal S\to\mathcal A$, ứng với $\pi(a\mid s)=1$ khi $a=\pi(s)$; ví dụ $\pi_d$: $\pi_d(q)=6$, $\pi_d(p)=9$. Tính tất định xét theo từng trạng thái: $\pi_w$ tất định ở $q$, ngẫu nhiên ở thế cờ không có nước thắng. Vì sao cần dạng ngẫu nhiên (mục 3): thăm dò; mô tả cách chơi không chắc chắn của người khác, như $\sigma$ của O. Liên hệ: mạng chính sách của AlphaGo cho một phân phối trên các nước (Silver và cộng sự 2016) | hai tập lồng nhau; mỗi hàng của bảng tất định có một ô $1$ |
| 6 | D05 | Thế cờ $q$ tốt đến đâu cho X | hàm giá trị: nhu cầu + trực quan | trước khi X chọn nước, đánh giá $q$ bằng lợi tức kỳ vọng khi đi theo một chính sách cố định | sơ đồ neo, tô ô giá trị; cây một mức từ $q$ |
| 7 | D06 | Hàm giá trị | định nghĩa | Định nghĩa 01.13: $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ trên lượt hữu hạn. Thuộc tính: **gắn với một chính sách**; **đo lợi tức, không đo phần thưởng một bước** | công thức có chú giải; dòng "Trực quan." |
| 8 | D07 | Ví dụ: giá trị của $q$ dưới ba chính sách | ví dụ tính tay của mạch | X6 thắng, lợi tức $1$; X9, O6 hòa, lợi tức $0$; $v_{\pi_u}(q)=\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12$; $v_{\pi_w}(q)=1$; $v_{\pi_d}(q)=1$. Ví dụ thứ hai, một dòng: robot $c=0{,}1$, chính sách "phải tới ô 4 rồi hút", giá trị các ô 1–4 lần lượt $0{,}7;\ 0{,}8;\ 0{,}9;\ 1$ | bảng mỗi hàng một bước |
| 9 | D08 | Hàm giá trị: phi ví dụ, tính chất, liên hệ thực tế | phi ví dụ, tính chất, liên hệ | phi ví dụ: "giá trị của $q$ là $\tfrac12$" khi không nêu chính sách; $R_1=0$ của nước 4 ở $p$. Tính chất: giá trị đổi khi chính sách đổi; bằng $0$ ở trạng thái kết thúc; với $(1,0,0)$ là xác suất thắng. Quan hệ: chọn nước có giá trị sau nước lớn nhất (một câu). Liên hệ: mạng giá trị của AlphaGo (Silver và cộng sự 2016); TD-Gammon ước lượng xác suất thắng (Sutton và Barto §16.1) | bảng |
| 10 | D09 | Tính trước xác suất thắng cần biết gì về O | mô hình: nhu cầu + trực quan | bốn số $\tfrac23,\tfrac13,\tfrac23,1$ sau nước 1, 4, 6, 9 cần luật và $\sigma$; mô hình là bản dự báo môi trường mà tác tử mang theo | sơ đồ neo, tô ô mô hình (bản sao nhỏ của môi trường) |
| 11 | D10 | Mô hình và lập kế hoạch | định nghĩa | Định nghĩa 01.15: mô hình dự báo $(S_{t+1},R_{t+1})$ từ $(S_t,A_t)$, bằng một kết quả hay một phân phối; do người thiết kế cho hoặc tác tử học. Lập kế hoạch là dùng mô hình để chọn hành động trước khi diễn biến xảy ra. Có mô hình, phi mô hình | bảng `Thành phần \| Vai trò` |
| 12 | D11 | Mô hình: ví dụ và phi ví dụ | ví dụ, phi ví dụ | ví dụ: luật + $\sigma$ (cho sẵn); robot trượt, sau 10 lần "phải" ở ô 2 thì 9 lần tới ô 3, $\hat p=0{,}9$ (học được; khác ở nguồn gốc). Phi ví dụ: hàm giá trị (dự báo lợi tức, không dự báo trạng thái kế tiếp); chính sách (trả hành động của X) | hai hình nhỏ |
| 13 | D12 | Mô hình sai dẫn tới nước sai | tính chất, liên hệ | Ví dụ 01.10: theo $\hat\sigma$ "O đánh ô nhỏ nhất", bốn nước cùng giá trị $1$, phá hòa chọn ô 1; theo $\sigma$ thật, ô 1 chỉ $\tfrac23$, ô 9 là $1$. Liên hệ: AlphaGo dùng luật cờ vây cho tìm kiếm cây Monte Carlo (Sutton và Barto §16.6); DQN là phi mô hình (Mnih và cộng sự 2015) | bảng hai cột |
| 14 | D13 | Ba thành phần trong một tác tử | quan hệ | sơ đồ neo đủ: chính sách chọn hành động; giá trị đánh giá trạng thái dưới chính sách; mô hình dự báo môi trường; mô hình là tùy chọn | `rl-components.svg` (vẽ lại theo sơ đồ neo) |
| 15 | D14 | Câu hỏi: tất định hay ngẫu nhiên | câu hỏi của mạch | "Câu hỏi:" bảng $\pi(6\mid q)=1$, $\pi(9\mid q)=0$ là chính sách ngẫu nhiên, tất định hay cả hai? Lời giải: cả hai, vì chính sách tất định là chính sách ngẫu nhiên có một xác suất bằng $1$ | — |

- **Chính sách ngẫu nhiên tốt hơn mọi chính sách tất định:** oẳn tù tì, một dòng ở ghi chú và ghi chú diễn giả D04, không gán cho Tic-tac-toe. Nguồn kiểm ở G2 (mục 11, rủi ro 4).
- **Không có trong Bài 01:** Mệnh đề 01.14 cũ (giá trị trên thế cờ), Mệnh đề 01.16 cũ (phân tích một bước), Định nghĩa 01.17 cũ (nước tham lam). Bảng 12 dòng của Ví dụ 01.7 cũ chỉ còn bốn số kỳ vọng ở D09.
- **Nhầm lẫn có nguồn** (chỉ ở ghi chú):
  - "giá trị là phần thưởng" (Sutton và Barto §1.3, tr. 6);
  - "phi mô hình nghĩa là tác tử không biết gì về môi trường" (§3.1).
  - Hai nhầm lẫn "tất định không phải ngẫu nhiên", "ngẫu nhiên là chọn bừa" không có nguồn, nên chỉ đi qua phi ví dụ và câu D14 (quyết định G1).
- **Ghi chú:** `## 4. Chính sách, hàm giá trị và mô hình` (≈ 3 300 từ).
  - Đoạn mở (≈ 100).
  - `### 4.1 Chính sách` (≈ 1 100): Ví dụ 01.6; Định nghĩa 01.11, 01.12; Bài tập 01.5.
  - `### 4.2 Hàm giá trị` (≈ 1 000): Ví dụ 01.7, 01.8; Định nghĩa 01.13; Nhận xét 01.14; Bài tập 01.6.
  - `### 4.3 Mô hình` (≈ 1 000): Ví dụ 01.9, 01.10, 01.11; Định nghĩa 01.15; Nhận xét 01.16; Bài tập 01.7, 01.8.
  - "Câu hỏi tự kiểm tra" (≈ 100).

### Mạch 5. Ứng dụng của Học tăng cường (mã `L01-E`, 5 trang)

Trang tiêu đề `L01-E00`, `id="mach-5"`. Mỗi trang nội dung có một bảng cùng bố cục `Tác tử | Môi trường | Hành động | Phần thưởng`, một hàng mỗi hệ thống, và một dòng nêu điều hệ thống cho thấy. Nguồn ở ghi chú diễn giả và trang "Tài liệu tham khảo" (NT-RL-14 bước 3). Không có số liệu hiệu năng.

| # | Mã | Tiêu đề | Nội dung (đã kiểm ở `phan-tich-nguon.md`) |
|---|---|---|---|
| 1 | E00 | Ứng dụng của Học tăng cường | tiêu đề mạch |
| 2 | E01 | Trò chơi bàn cờ: TD-Gammon và AlphaGo | TD-Gammon: chương trình backgammon; bàn cờ, xúc xắc, đối thủ; nước đi hợp lệ; phần thưởng $0$ ở mọi bước trừ bước thắng ván (Sutton và Barto §16.1, tr. 422; Tesauro 1995). AlphaGo: chương trình cờ vây; bàn cờ và đối thủ (các bản cũ của chính nó khi tự chơi); nước đặt quân; $+1$ thắng, $-1$ thua ở cuối ván, $0$ ở mọi bước khác (Silver và cộng sự 2016, tr. 485) |
| 3 | E02 | Trò chơi Atari: DQN | tác tử là mạng giá trị hành động; môi trường là trò chơi, quan sát là ảnh màn hình; hành động là lệnh tay cầm; phần thưởng gốc là thay đổi điểm số giữa hai bước, khi huấn luyện cắt về $+1$, $-1$, giữ $0$; đánh giá trên trò chơi không sửa (Mnih và cộng sự 2015, Methods). Câu hỏi của mạch: cắt phần thưởng đổi bài toán thế nào? Lời giải: tác tử không còn phân biệt phần thưởng lớn nhỏ ("cannot differentiate between rewards of different magnitude") |
| 4 | E03 | Quảng cáo cá nhân hóa | tác tử là hệ thống chọn quảng cáo; môi trường là khách hàng qua nhiều lần ghé trang; hành động là quảng cáo hiển thị; phần thưởng $1$ nếu bấm, $0$ nếu không; mục tiêu là tổng lượt bấm qua nhiều lần ghé, khác chính sách tham lam theo tỉ lệ bấm (Sutton và Barto §16.7, tr. 450–453; Theocharous, Thomas và Ghavamzadeh 2015) |
| 5 | E04 | Mô hình ngôn ngữ: InstructGPT | tác tử là mô hình ngôn ngữ; môi trường đưa một câu lệnh ngẫu nhiên, nhận câu trả lời, trả điểm của mô hình phần thưởng rồi kết thúc lượt; hành động là câu trả lời; phần thưởng là điểm của mô hình phần thưởng trừ phạt KL theo từng từ với mô hình tinh chỉnh có giám sát (Ouyang và cộng sự 2022, §3.5) |

- **Ghi chú:** `## 5. Ứng dụng của Học tăng cường` (≈ 900 từ): năm khối `application` (Tình huống 01.1–01.5: TD-Gammon, AlphaGo, DQN, quảng cáo, InstructGPT), mỗi khối nêu bốn thành phần và điều hệ thống cho thấy; "Câu hỏi tự kiểm tra" (≈ 100).
- **Mục cố định `## Tình huống áp dụng và ứng dụng`** (GC-RL-1, ≈ 300 từ): Tình huống 01.6, bay lượn theo cột khí nóng. Phần thưởng đơn giản (cuối lượt thưởng theo độ cao thu được, phạt lớn nếu chạm đất) không học được với lượt có độ dài thực tế. Phần thưởng học tốt nhất là tổ hợp tuyến tính của vận tốc và gia tốc gió thẳng đứng ở bước trước (Sutton và Barto §16.8, tr. 455; Reddy và cộng sự 2016, *PNAS* 113(33)). Tình huống này nối sang §6: giả thuyết đúng, nhưng chọn phần thưởng là một phần của bài toán.

### Mạch 6. Giả thuyết phần thưởng và các phần của học phần (mã `L01-F`, 11 trang)

Trang tiêu đề `L01-F00`, `id="mach-6"`. Ví dụ tính tay của mạch: đổi mã hóa kết quả ván ở thế cờ $p'$. Nội dung chi tiết và nguồn ở mục 5.

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | F00 | Giả thuyết phần thưởng và các phần của học phần | tiêu đề mạch | — |
| 2 | F01 | Giả thuyết phần thưởng | phát biểu nguyên văn và bản dịch (Nhận xét 01.17); thuộc tính: **một tín hiệu vô hướng**; **tổng tích lũy**; **kỳ vọng** | — |
| 3 | F02 | Giả thuyết áp dụng được | bảng bốn ví dụ của Sutton và Barto §3.2 (robot học đi, thoát mê cung, nhặt lon, cờ đam hoặc cờ vua); Tic-tac-toe $(1,0,0)$: kỳ vọng của lợi tức là xác suất thắng; bốn ứng dụng của mạch 5 | bảng |
| 4 | F03 | Ví dụ: đổi mã hóa kết quả ở thế cờ $p'$ | thế cờ $p'$ (X ở 3, 5; O ở 1, 2, 7); bảng (thắng, hòa, thua) sau nước 4, 6, 8, 9 khi X tiếp theo $\pi_u$ | `ban-co-p-phay.svg`; bảng |
| 5 | F04 | Ví dụ: đổi mã hóa kết quả ở thế cờ $p'$, hai cột kỳ vọng | cột $(1,0,0)$: $\tfrac13,\tfrac12,0,\tfrac16$; cột $(1,0,-1)$: $\tfrac13,0,-\tfrac23,-\tfrac13$; "Câu hỏi:" nước nào được ưu tiên dưới mỗi mã hóa? Lời giải hiện dần: ô 6 thành ô 4. Diễn giải: mỗi cách chọn con số định nghĩa một bài toán khác | bảng, phần đổi được tô |
| 6 | F05 | Gặp khó: nhiều mục tiêu và rủi ro | thứ tự từ điển (an toàn trước, thời gian sau) không biểu diễn được bằng một giá trị vô hướng (Vamplew và cộng sự 2022); phạt phương sai vi phạm tiên đề thứ năm của Bowling và cộng sự (2023, §7.2) | bảng hai cột |
| 7 | F06 | Gặp khó: ràng buộc và nhiệm vụ không có phần thưởng | ràng buộc "xác suất va chạm ≤ δ": chính sách tối ưu có thể cần ngẫu nhiên hóa, nhiều nhất $K$ lần với $K$ ràng buộc (Altman 1999, Định lý 3.8); có nhiệm vụ (tập hành vi chấp nhận được, như "luôn đi cùng một hướng") không phần thưởng Markov nào thực hiện được (Abel và cộng sự 2021) | — |
| 8 | F07 | Phần thưởng đặt sai | cờ vua thưởng việc ăn quân thì tác tử ăn quân mà thua ván (Sutton và Barto §3.2, tr. 54); thuyền đua chạy vòng tròn nhặt điểm thay vì về đích (Clark và Amodei 2016); khai thác kẽ hở của phần thưởng (reward hacking; Skalse và cộng sự 2022). Lưu ý: giả thuyết có thể vẫn đúng, phần thưởng mới sai | — |
| 9 | F08 | Từ giả thuyết đến các phần của học phần | sơ đồ ba cột "hệ quả → phần → bài", H1–H7 (mục 5) | `he-qua-cac-phan-deck.svg` |
| 10 | F09 | Các phần I–IV | bảng `Hệ quả \| Phần \| Câu hỏi trung tâm \| Bài`, H1–H4; H3 có một dòng về bài toán chọn lặp lại một bước (Định nghĩa 01.19) | bảng |
| 11 | F10 | Các phần V–VII | bảng cùng bố cục, H5–H7 | bảng |

- **Ghi chú:** `## 6. Giả thuyết phần thưởng và các phần của học phần` (≈ 2 400 từ).
  - `### 6.1 Phát biểu` (≈ 300): Nhận xét 01.17.
  - `### 6.2 Khi giả thuyết áp dụng được` (≈ 500): Ví dụ 01.12.
  - `### 6.3 Khi giả thuyết gặp khó` (≈ 700): Ví dụ 01.13 (cờ vua ăn quân).
  - `### 6.4 Các hệ quả và các phần của học phần` (≈ 750): Nhận xét 01.18; Định nghĩa 01.19 ở H3; bảng bảy phần.
  - Bài tập 01.9; "Câu hỏi tự kiểm tra" (≈ 150).

### Mạch 7. Tổng kết (mã `L01-G`, 7 trang)

Trang tiêu đề `L01-G00`, `id="mach-7"`. Không có khái niệm mới (TB32, NT15). Mạch được dùng hiện dần (NT-RL-15(c)). Tiêu chí riêng của "Tổng kết" theo NT-RL-16.

| # | Mã | Tiêu đề | Nội dung chính |
|---|---|---|---|
| 1 | G00 | Tổng kết | tiêu đề mạch; sơ đồ neo đủ |
| 2 | G01 | Vấn đề trung tâm | câu trả lời cả bài: tác tử, môi trường, trạng thái, hành động, phần thưởng; mục tiêu là kỳ vọng của lợi tức dưới chính sách; mô hình là tùy chọn; điều kiện là giả thuyết phần thưởng |
| 3 | G02 | Tám khái niệm | bảng `Khái niệm \| Định nghĩa một dòng \| Ví dụ trên Tic-tac-toe \| Phần dùng tiếp` (thay bảng kết quả, vì bài không có định lý chính) |
| 4 | G03 | Bài tập tổng hợp: thế cờ $p''$ | Bài tập 01.10, đề trên mặt trang: thế cờ $p''$ (X 3, 4, 9; O 1, 5, 7); viết tác tử, môi trường, $\mathcal A(p'')=\{2,6,8\}$, phần thưởng sau X6; giá trị của thế cờ sau X6. Lời giải hiện dần: $R_{t+1}=1$, lượt kết thúc, giá trị $0$ với mọi chính sách |
| 5 | G04 | Câu hỏi tự kiểm tra | "Câu hỏi: trả lời và nêu kết quả đã dùng." + 3 câu |
| 6 | G05 | Bài tập về nhà | bảng `Mục \| Bài tập` (mục 9); dòng "Ghi chú bài giảng · Bài tập" |
| 7 | G06 | Tài liệu tham khảo | Sutton và Barto (2018) Ch. 1, §3.1–3.2, §16.1, §16.5–16.8; các bài báo của mục 5 và mạch 5; một dòng nối Bài 02 |

- **Ghi chú:** `## Tóm tắt chương` (≈ 450 từ, GC-RL-3: năm đến tám gạch có công thức và số, câu hỏi ôn cuối chương); `## Bài tập củng cố` (≈ 750); `## Hướng dẫn đọc thêm và tài liệu tham khảo` (≈ 250).

### Tổng số trang và thời gian

| Mạch | Trang | Phút (dự kiến) |
|---|---:|---:|
| 1. Mở đầu | 7 | 8 |
| 2. Tác tử, môi trường và tín hiệu học | 14 | 24 |
| 3. Phần thưởng và lợi tức | 11 | 19 |
| 4. Chính sách, hàm giá trị và mô hình | 15 | 27 |
| 5. Ứng dụng của Học tăng cường | 5 | 9 |
| 6. Giả thuyết phần thưởng và các phần của học phần | 11 | 21 |
| 7. Tổng kết | 7 | 12 |
| **Tổng** | **70** | **120** |

### Danh sách SVG (`img/lec-01/`)

Mọi hình có `role="img"`, `<title>`, `<desc>`, nhãn ≤ 5 âm tiết đặt trên phần tử, phần thay đổi được tô (NT25, NT30). Hình vẽ trước khi viết deck. Hình nhiều lớp dùng tệp `-base`/`-l1`/… Cỡ chữ đo theo NT-RL-15(f).

| Tệp | Trang | Nội dung | Việc |
|---|---|---|---|
| `vong-tuong-tac-deck.svg` (+ lớp tô: tác tử, môi trường, phần thưởng, chính sách, giá trị, mô hình) | B01, B05, C01, D01, D05, D09, D13, G00 | sơ đồ neo mục 1.4 | vẽ mới, thay `agent-environment.svg` và `rl-components.svg` |
| `noi-dung-deck.svg` | A05 | sáu khối đánh số 2–7 | vẽ mới |
| `ban-co-p.svg`, `ban-co-q.svg` | A06, B08, D07 | bàn cờ $p$, $q$ | giữ |
| `ban-co-p-phay.svg` | F03 | bàn cờ $p'$, ô 4 được tô | vẽ mới |
| `robot-four-cells.svg` | B07, C08 | dãy bốn ô | giữ |
| `learning-signals.svg` | B10 | ba khối tín hiệu học | sửa nhãn |
| `delayed-reward.svg` | C01, C05 | dòng thời gian phần thưởng của hai ván | giữ, thêm ván thua |
| `chinh-sach-long-nhau-deck.svg` | D04 | tập tất định nằm trong tập ngẫu nhiên; hai bảng $\pi(a\mid s)$ | vẽ mới |
| `cay-mot-muc-q-deck.svg` | D05, D07 | cây một mức từ $q$: X6 → $1$, X9, O6 → $0$ | vẽ mới |
| `mo-hinh-sai-deck.svg` | D12 | hai cột bốn giá trị: theo $\hat\sigma$ và theo $\sigma$ | vẽ mới |
| `he-qua-cac-phan-deck.svg` | F08 | ba cột hệ quả → phần → bài | vẽ mới |
| `cay-tro-choi-p.svg` | ghi chú §1.2 | cây hai mức | giữ |

Các hình cũ của §5–§6 (bảng $V$, đường học, ε-tham lam) không dùng nữa. Chúng vẫn ở `img/lec-01/` cho tới G6, rồi bỏ nếu không trang nào dẫn.

## 3. Bảng khái niệm (GC-RL-23; cả tám ở tầng đầy đủ, ngoại lệ của Bài 01)

Chi tiết từng thành phần lấy từ `scratchpad/lec01/khung-khai-niem.md` mục 3, với ba sửa theo quyết định G1:
- không có chiết khấu: mọi ví dụ $\gamma=0{,}9$ của robot thay bằng robot có chi phí $c=0{,}1$;
- giá trị viết $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, dùng chữ "kỳ vọng", không dùng "trung bình";
- nhầm lẫn không có nguồn không đưa vào.

Trang ghi theo mã ở mục 2.

| Khái niệm | Tầng | Trang | Ví dụ (ví dụ thứ hai khác ở) | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Nguồn liên hệ thực tế |
|---|---|---|---|---|---|---|
| Tác tử | đầy đủ | B01–B04 | người chơi X, $\mathcal A(p)=\{1,4,6,9\}$; chương trình của robot (loại hành động) | người chơi O ("tác tử điều khiển được"); bánh xe, cảm biến của robot (như trên) | cùng môi trường tạo vòng tương tác; chứa chính sách, giá trị, mô hình | InstructGPT, tác tử là mô hình ngôn ngữ (Ouyang và cộng sự 2022, §3.5); ranh giới: Sutton và Barto §3.1, tr. 50 |
| Môi trường (kèm trạng thái, quan sát) | đầy đủ | B05–B09 | bàn cờ, luật, O, quan sát đầy đủ; dãy bốn ô (tất định, quan sát một phần) | bảng giá trị X tự ghi ("ngoài tác tử") | trả $R_{t+1}$, $S_{t+1}$; mô hình là bản dự báo của nó | TD-Gammon: bàn cờ, xúc xắc, đối thủ (Sutton và Barto §16.1) |
| Tín hiệu học | đầy đủ (3 trang) | B10–B12 | nhãn "ô 9"; $R_1=0$ cho cả nước 1 và nước 4 (dạng tín hiệu) | tập ván kiện tướng (thế cờ, nước đi) ("đánh giá hành động đã chọn") | phần thưởng là tín hiệu của Học tăng cường | AlphaGo: học có giám sát rồi tự chơi (Silver và cộng sự 2016); phản hồi đánh giá và chỉ dẫn: Sutton và Barto Ch. 2, tr. 25 |
| Phần thưởng | đầy đủ | C01–C04 | $(R_1,R_2)=(0,1)$ của ván X 4, O 1, X 6; robot $-0{,}1$ / $+1$ (dấu) | "nước đúng là ô 9" ("một số thực"); tổng điểm cả ván ("mỗi chuyển một số") | đầu vào của lợi tức; giả thuyết phần thưởng phát biểu trên tổng của nó | DQN, thay đổi điểm số (Mnih và cộng sự 2015); quảng cáo, $1$ nếu bấm (Sutton và Barto §16.7, tr. 452) |
| Lợi tức | đầy đủ | C05–C09 | ván thua $G_0=0$, ván thắng $G_0=1$; robot $c=0{,}1$, $G_0=0{,}7$ (phần thưởng khác $0$ ở nhiều bước) | $R_{t+1}$ đứng riêng; tổng phần thưởng trước $t$ ("các phần thưởng sau bước $t$") | tổng của phần thưởng; giá trị là kỳ vọng của nó | TD-Gammon: lợi tức của một ván là $1$ khi thắng (Sutton và Barto §16.1, tr. 422) |
| Chính sách (ngẫu nhiên, tất định) | đầy đủ | D01–D04 | $\pi_u$, $\pi_w$ ở $q$; $\pi_d$ tất định (cách biểu diễn); bảng bốn hàng của robot | "đánh ô 5" ("hợp lệ"); $\tfrac12+\tfrac13$, $0{,}6+0{,}6$ ("tổng bằng 1"); "ô O định đánh" ("xác định từ trạng thái") | sinh dữ liệu cùng môi trường; giá trị định nghĩa cho từng chính sách | mạng chính sách của AlphaGo cho phân phối trên các nước (Silver và cộng sự 2016) |
| Hàm giá trị | đầy đủ | D05–D08 | $v_{\pi_u}(q)=\tfrac12$, $v_{\pi_w}(q)=v_{\pi_d}(q)=1$; robot $0{,}7;\,0{,}8;\,0{,}9;\,1$ (môi trường) | "giá trị của $q$ là $\tfrac12$" không nêu chính sách ("gắn với một chính sách"); $R_1=0$ của nước 4 ("đo lợi tức") | kỳ vọng của lợi tức dưới chính sách; so sánh nước, so sánh chính sách | mạng giá trị của AlphaGo (Silver và cộng sự 2016); TD-Gammon ước lượng xác suất thắng (Sutton và Barto §16.1) |
| Mô hình | đầy đủ | D09–D12 | luật + $\sigma$ (cho sẵn); robot trượt, $\hat p=0{,}9$ (học được) | hàm giá trị, chính sách ("dự báo phản hồi một bước") | bản xấp xỉ của môi trường trong tác tử; lập kế hoạch dùng nó để tính giá trị | AlphaGo dùng luật cờ vây cho tìm kiếm cây (Sutton và Barto §16.6); DQN phi mô hình (Mnih và cộng sự 2015) |

**Tính chất cần có phép kiểm số** (vai số liệu đã kiểm, `so-lieu.md`):
- lợi tức: hệ thức truy hồi trên robot $c=0{,}1$ và $c=0{,}2$;
- chính sách: $0{,}6+0{,}6=1{,}2\ne1$; $\pi_d(a\mid s)=1$ đúng tại $a=\pi_d(s)$;
- giá trị: với $(1,0,0)$, $v_\pi(s)=P(\text{X thắng})$ cho $\pi_u,\pi_w,\pi_d$ tại $p$, $q$;
- mô hình: $\hat\sigma$ cho bốn giá trị $1$ và chọn ô 1, còn $\sigma$ cho $\tfrac23$ và $1$.

**Vì sao cần cả hai dạng chính sách** (thay lý do "đối thủ khai thác được chính sách đoán trước", sai với Tic-tac-toe theo `so-lieu.md`, lưu ý 3):
- thăm dò: muốn biết giá trị của một nước thì phải có lúc chọn nước đó;
- mô tả hành vi không chắc chắn của người chơi khác: $\sigma$ của O là một chính sách ngẫu nhiên;
- Tic-tac-toe luôn có một chính sách tất định tốt nhất: với $\sigma$ cố định, và cả khi O là đối thủ xấu nhất. Ví dụ chính sách ngẫu nhiên thật sự tốt hơn chỉ là oẳn tù tì, một dòng, không gán cho Tic-tac-toe.

## 4. Ví dụ chung: Tic-tac-toe, ví dụ thứ hai: robot dãy bốn ô

Quy ước (Định nghĩa 01.10):
- ô 1–9 theo hàng;
- X là tác tử, O thuộc môi trường;
- bước $t$ đếm số nước X đã đi;
- phần thưởng chỉ khác $0$ ở chuyển cuối, mã hóa (thắng, hòa, thua) $=(1,0,0)$;
- $\sigma$: O chọn đều trên ô trống; $\hat\sigma$: O đánh ô trống số nhỏ nhất;
- $L=5$.

Thế cờ:
- $p$: X ở 3, 5; O ở 2, 7, 8.
- $q$: X ở 3, 4, 5; O ở 1, 2, 7, 8. Đây là $p$ sau X4, O1.
- $p'$: X ở 3, 5; O ở 1, 2, 7. Thế cờ này chỉ dùng ở mạch 6.

Chính sách của X:
- $\pi_u$: chọn đều.
- $\pi_w$: thắng ngay nếu được; nếu không, chọn đều.
- $\pi_d$: thắng ngay; nếu không, chặn ô O sắp thắng; nếu không, ô trống số nhỏ nhất; phá hòa bằng ô nhỏ nhất. Đây là chính sách tất định.

**Bảng số** (phân số đúng; `so-lieu.py`, mọi `assert` đạt):

| Đối tượng | Số | Dùng ở |
|---|---|---|
| $\mathcal A(p)$, $\mathcal A(q)$ | $\{1,4,6,9\}$, $\{6,9\}$; ô 5 có quân X | A06, B01, D03 |
| nước thắng ngay; ô O dọa | ở $p$: không có, O dọa ô 9; ở $q$: ô 6, O dọa ô 9; X9, O6 ở $q$ cho bàn đầy, hòa | A06, D07 |
| dãy tương tác ván X 4, O 1, X 6 | $O_0=p$, $A_0=4$, $R_1=0$, $O_1=q$, $A_1=6$, $R_2=1$, $T=2$ | B08 |
| ván thua X1, O9 | $T=1$, $R_1=0$, $G_0=G_1=0$; với $(1,0,-1)$: $R_1=-1$, $G_0=-1$ | C05, C07 |
| ván thắng X4, O1, X6 | $(R_1,R_2)=(0,1)$; $G_0=G_1=1$, $G_2=0$ | C03, C07 |
| robot $c=0$ (Ví dụ 01.2) | $O_0..O_3$: sạch, sạch, sạch, bẩn; $R=(0,0,0,1)$; ô 1, 2, 3 cùng "sạch", còn 3, 2, 1 lần "phải" | B07 |
| robot $c=0{,}1$ (ô 1, rác ô 4, $L=4$) | $R=(-0{,}1;-0{,}1;-0{,}1;1)$; $G_4..G_0=0;\ 1;\ 0{,}9;\ 0{,}8;\ 0{,}7$; kiểm $3\cdot(-0{,}1)+1=0{,}7$ | C03, C08 |
| robot $c=0{,}2$; $c$ làm $G_0=0$ | $G_3..G_0=1;\ 0{,}8;\ 0{,}6;\ 0{,}4$; $c=\tfrac13$ | câu hỏi tự kiểm tra §3 |
| robot có ghế, $R=(0,-1,0,1)$ | $G_0..G_4=0;\ 0;\ 1;\ 1;\ 0$ | Bài tập 01.3 |
| robot chọn đều phải/hút, $L=4$ | giá trị của trạng thái đầu $\tfrac1{16}$ | Bài tập 01.6 |
| giá trị robot $c=0{,}1$, chính sách "phải tới ô 4 rồi hút" | ô 1–4: $0{,}7;\ 0{,}8;\ 0{,}9;\ 1$ (bằng $G_0..G_3$ của lượt tất định) | D07 |
| chính sách ở $q$ | $\pi_u$: $\tfrac12,\tfrac12$; $\pi_w$: $1,0$; $\pi_d(q)=6$; $\pi_d(p)=9$ | D03, D04 |
| giá trị ở $q$ | $v_{\pi_u}(q)=\tfrac12$; $v_{\pi_w}(q)=1$; $v_{\pi_d}(q)=1$ | D07 |
| giá trị ở $p$ | $v_{\pi_u}(p)=\tfrac5{12}$; $v_{\pi_w}(p)=\tfrac23$; $v_{\pi_d}(p)=1$ (cây: X9 rồi mọi nước của O để lại một nước thắng; ba lượt, mỗi lượt xác suất $\tfrac13$, $G_0=1$) | ghi chú §4.2 |
| kỳ vọng sau nước 1, 4, 6, 9 ở $p$ | tiếp theo $\pi_w$ hoặc $\pi_d$: $\tfrac23,\tfrac13,\tfrac23,1$; tiếp theo $\pi_u$: $\tfrac13,\tfrac16,\tfrac12,\tfrac23$; khi O thắng ngay nếu được: $0,0,0,1$ | A06 (diễn giả), D09 |
| $\pi_d$ và $\pi_w$ khác nhau ở $p$ | chỉ ở nhánh X4, O6: (thắng, hòa, thua) $(\tfrac13,\tfrac13,\tfrac13)$ so với $(\tfrac13,\tfrac16,\tfrac12)$ | ghi chú §4.1 |
| mô hình sai $\hat\sigma$ | nước trả lời O4, O1, O1, O1; bốn giá trị $1$; phá hòa chọn ô 1; thật: ô 1 $\tfrac23$, ô 9 $1$; $v_{\pi_w}(p)$ theo $\hat\sigma$ là $1$, thật $\tfrac23$; phá hòa bằng ô lớn nhất thì chọn ô 9 | D12, Bài tập 01.8 |
| robot trượt (mô hình học được) | 9 trên 10 lần "phải" ở ô 2 tới ô 3: $\hat p=0{,}9$ | D11 |
| đổi mã hóa ở $p'$, X tiếp theo $\pi_u$ | (thắng, hòa, thua) sau nước 4: $(\tfrac13,\tfrac23,0)$; 6: $(\tfrac12,0,\tfrac12)$; 8: $(0,\tfrac13,\tfrac23)$; 9: $(\tfrac16,\tfrac13,\tfrac12)$. $(1,0,0)$: $\tfrac13,\tfrac12,0,\tfrac16$, ưu tiên ô 6. $(1,0,-1)$: $\tfrac13,0,-\tfrac23,-\tfrac13$, ưu tiên ô 4 | F03, F04 |
| đổi mã hóa ở $p'$, X tiếp theo $\pi_w$ | $(1,0,0)$: $\tfrac23,\tfrac23,0,\tfrac13$ (ô 4 bằng ô 6); $(1,0,-1)$: $\tfrac23,\tfrac13,-\tfrac23,-\tfrac16$ (ô 4 hơn ô 6) | ghi chú §6.2 |
| đổi mã hóa ở $p$ (đối chứng) | dưới $\pi_u$: $(1,0,0)$ cho $\tfrac13,\tfrac16,\tfrac12,\tfrac23$; $(1,0,-1)$ cho $-\tfrac13,-\tfrac13,0,\tfrac23$; $(1,0,-2)$ cho $-1,-\tfrac56,-\tfrac12,\tfrac23$; $(1,\tfrac12,0)$ cho $\tfrac13,\tfrac13,\tfrac12,\tfrac56$; ô 9 luôn đứng đầu | Bài tập 01.9 |
| cây trò chơi | cây đầy đủ từ $p$: 21 lá (10 thắng, 4 hòa, 7 thua); bàn trống: $255\,168$ ván, $5\,478$ thế cờ | ghi chú §1.2 |
| thế cờ $p''$ (X 3, 4, 9; O 1, 5, 7) | $\mathcal A(p'')=\{2,6,8\}$; X6 thắng cột 3–6–9, $R_{t+1}=1$, lượt kết thúc | G03, Bài tập 01.10 |

**Lưu ý của vai số liệu** (giữ khi viết):
- Bốn xác suất $\tfrac23,\tfrac13,\tfrac23,1$ tính với X thắng ngay nếu được, không phải với $\pi_u$.
- Ở $q$, O cũng dọa ô 9: X9 vừa chặn vừa dẫn tới hòa. Không viết "ô 9 không có tác dụng".
- $\pi_d$ thua từ bàn trống khi O biết quy tắc (X1, O2, X3, O7, X4, O8, X5, O9). Cách sửa là một quy tắc tất định tốt hơn, không phải ngẫu nhiên hóa. Không đưa con số này lên trang.

**Ký hiệu và màu** (NT32: một đại lượng một màu trong cả deck, không chỉ dựa vào màu):
- `\tA`: phần thưởng $R$;
- `\tB`: lợi tức $G$;
- `\tC`: chính sách $\pi$;
- `\tD`: giá trị $v_\pi$.

Mô hình $\hat p$, $\sigma$ không có màu riêng.

## 5. Giả thuyết phần thưởng, các hệ quả và bảy phần của học phần (mạch 6, ghi chú §6)

Nguồn đã kiểm ở `scratchpad/lec01/phan-tich-nguon.md` mục 1, 3 và 4. Trang theo bản in.

**Phát biểu** (Nhận xét 01.17; Sutton và Barto 2018, §3.2, tr. 53). Trích nguyên văn, giữ chữ "the" trước "maximization":

> "That all of what we mean by goals and purposes can be well thought of as the maximization of the expected value of the cumulative sum of a received scalar signal (called reward)."

Bản dịch đặt trên trang F01. Ba thuộc tính:
- **một tín hiệu vô hướng** do môi trường gửi;
- **tổng tích lũy** của tín hiệu đó;
- **kỳ vọng** của tổng.

Ghi chú thư mục của §3.2 (tr. 70) nêu phát biểu do Michael Littman gợi ý; dòng này chỉ ở ghi chú diễn giả và phần đọc thêm.

**Áp dụng được:**
- Bốn ví dụ của Sutton và Barto §3.2, tr. 53:
  - robot học đi: mỗi bước, phần thưởng tỉ lệ quãng tiến về phía trước;
  - thoát mê cung: $-1$ mỗi bước trước khi thoát;
  - nhặt lon: $0$ hầu hết thời gian, $+1$ mỗi lon; có thể thêm phần thưởng âm khi va chạm;
  - cờ đam hoặc cờ vua: $+1$ thắng, $-1$ thua, $0$ khi hòa và ở mọi thế chưa kết thúc.
- Câu nối của sách: "If we want it to do something for us, we must provide rewards to it in such a way that in maximizing them the agent will also achieve our goals."
- Tic-tac-toe $(1,0,0)$: kỳ vọng của lợi tức là xác suất thắng (`so-lieu.md`).
- Ví dụ 01.12, ví dụ tính tay của mạch, do học phần dựng, không ghi nguồn §3.2: ở $p'$, đổi $(1,0,0)$ sang $(1,0,-1)$ thì nước ưu tiên đổi từ ô 6 sang ô 4 (mục 4).
- Bốn ứng dụng của mạch 5.

**Gặp khó hoặc không đúng** (F05–F07, ghi chú §6.3):

| Trường hợp | Nội dung | Nguồn |
|---|---|---|
| nhiều mục tiêu | thứ tự từ điển không biểu diễn được bằng một giá trị vô hướng ("some forms of utility such as lexicographic ordering cannot be represented as a scalar value"); mở rộng vNM sang nhiều chiều phải bỏ tiên đề liên tục (Hausner 1953, theo Bowling và cộng sự) | Vamplew và cộng sự (2022), *Autonomous Agents and Multi-Agent Systems* 36, bài 41, arXiv tr. 4; Bowling và cộng sự (2023) §7.2, tr. 7 |
| sở thích nhạy rủi ro | mục tiêu phạt phương sai vi phạm tiên đề thứ năm (bàng quan theo thời gian γ) | Bowling và cộng sự (2023) §7.2, tr. 8 |
| ràng buộc an toàn | MDP có ràng buộc: chính sách tối ưu có thể cần ngẫu nhiên hóa, nhiều nhất $K$ lần với $K$ ràng buộc; ví dụ hai hành động vi phạm tiên đề độc lập và liên tục | Altman (1999), Định lý 3.8 (trang theo bản PDF của tác giả); Bowling và cộng sự (2023) Hình 2, tr. 8 |
| nhiệm vụ không có phần thưởng Markov | với mỗi loại nhiệm vụ (tập hành vi chấp nhận được, thứ tự bộ phận trên hành vi, thứ tự bộ phận trên quỹ đạo), có cặp môi trường–nhiệm vụ không phần thưởng Markov nào thực hiện được; ví dụ "luôn đi cùng một hướng" | Abel và cộng sự (2021), NeurIPS, Định lý 4.1, tr. 6 |
| phần thưởng đặt sai | cờ vua thưởng việc ăn quân thì tác tử có thể ăn quân mà thua ván; phần thưởng nói điều cần đạt, không nói cách đạt | Sutton và Barto §3.2, tr. 54 (Ví dụ 01.13) |
| khai thác kẽ hở của phần thưởng | thuyền đua tìm một vũng nước, chạy vòng tròn đâm các mục tiêu xuất hiện lại thay vì đi hết đường đua; định nghĩa hình thức của "reward hacking" | Clark và Amodei (2016), blog OpenAI, câu trích chép lại từ trang gốc trước khi dùng; Skalse và cộng sự (2022), NeurIPS |

Không gán nghịch lý Allais cho Bowling và cộng sự (bài báo không nhắc Allais). Hai dòng cuối là phần thưởng đặt sai; giả thuyết có thể vẫn đúng. Trang F07 nói rõ điều này.

**Khi nào giả thuyết đúng** (phần đọc thêm, mức phát biểu). Bowling và cộng sự (2023), Định lý 4.1 (Markov Reward Theorem), tr. 5, và kết luận §8, tr. 8, dưới Giả thiết 1–4 của bài:
- quan hệ sở thích trên phân phối của lịch sử thỏa năm tiên đề khi và chỉ khi tồn tại hàm phần thưởng Markov $r$ trên chuyển và hệ số chiết khấu phụ thuộc chuyển $\gamma(t)\in[0,1]$ biểu diễn được nó;
- năm tiên đề gồm bốn tiên đề von Neumann–Morgenstern (đầy đủ, bắc cầu, độc lập, liên tục) và tiên đề "bàng quan theo thời gian γ" (Temporal γ-Indifference).

Silver, Singh, Precup và Sutton (2021), "Reward is enough", *Artificial Intelligence* 299:103535, phát biểu một giả thuyết khác: trí tuệ và các năng lực của nó phục vụ việc làm lớn phần thưởng. Bài này chỉ có một dòng ở phần đọc thêm, phân biệt với giả thuyết của Sutton và Barto. Toàn văn chưa mở được, nên chỉ dùng câu được Bowling và cộng sự (tr. 1) trích.

**Hệ quả và bảy phần** (Nhận xét 01.18; F08–F10, ghi chú §6.4). Mỗi hệ quả là một câu suy ra từ giả thuyết cùng các khái niệm của §2–§4. Bảng là nội dung của bài, không phải câu chỉ tới bài sau.

| Hệ quả | Phần | Câu hỏi trung tâm của phần | Bài (tiêu đề theo `index.html`) |
|---|---|---|---|
| H1. Mục tiêu là kỳ vọng của tổng phần thưởng, nên tương tác, lợi tức trên lượt dài hay vô hạn và chính sách tốt nhất phải được định nghĩa chính xác | I. Mô hình hóa bài toán | Bài toán và lời giải tối ưu được định nghĩa thế nào? | 02 Giao diện tác tử–môi trường; 03 Phương trình Bellman |
| H2. Biết mô hình thì tính được giá trị bằng phép tính, không cần thử | II. Lập kế hoạch khi biết mô hình | Biết mô hình thì tính chính sách tối ưu thế nào? | 04 Giải MDP bằng quy hoạch động |
| H3. Phần thưởng đến trễ và chỉ đánh giá hành động đã chọn, nên phải học từ kinh nghiệm, gán công cho các hành động trước, và cân bằng thăm dò với khai thác (Định nghĩa 01.19: bài toán chọn lặp lại một bước là dạng đơn giản nhất của cân bằng này) | III. Học phi mô hình dạng bảng | Không biết mô hình thì học giá trị và chính sách từ kinh nghiệm thế nào? | 05 Dự đoán phi mô hình; 06 Điều khiển phi mô hình |
| H4. Khi số trạng thái lớn, không lưu được một giá trị cho mỗi trạng thái | IV. Xấp xỉ hàm | Tổng quát hóa giá trị sang trạng thái chưa gặp thế nào? | 07 Xấp xỉ hàm; 08 Deep Q-Learning; phần DQN kép của 09 |
| H5. Mục tiêu là một số, nên có thể tối ưu trực tiếp theo tham số của chính sách | V. Gradient chính sách | Đi theo gradient của lợi tức kỳ vọng thế nào cho ổn định? | phần gradient chính sách của 09; 10 TRPO và PPO |
| H6. Mô hình có thể học từ dữ liệu rồi dùng để lập kế hoạch | VI. Lập kế hoạch dựa trên mô hình | Học mô hình và lập kế hoạch cùng lúc thế nào? | 11 Lập kế hoạch dựa trên mô hình |
| H7. Các trường hợp gặp khó: nhiều tác tử, mỗi tác tử một phần thưởng; mục tiêu khó viết thành số | VII. Vượt khung một tác tử và một phần thưởng cho sẵn | Học thế nào khi có nhiều tác tử, hoặc khi phần thưởng phải học từ sở thích của con người? | 12 Nhập môn học tăng cường đa tác tử; 13 Học từ phản hồi con người |

- `index.html` hiện liệt kê Bài 1–11. Deck 12 có tệp nhưng chưa có trên index; Bài 13 chưa có (`nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 4). Bảng ghi tên bài, không hứa nội dung chi tiết của Bài 12–13.
- Tiêu đề Bài 08, 09 theo VP-RL-11 ("DQN kép") đổi khi dựng lại các bài đó. Deck 01 dùng tiêu đề trên index tại thời điểm viết.
- Dòng H3 không có nước ε-tham lam. Bài toán chọn lặp lại một bước chỉ có định nghĩa (bối cảnh), không có thuật toán (GC-RL-22).

## 6. Kế hoạch độ dài ghi chú (GC-RL-4, GC30, GC-RL-21)

Số đo bản hiện tại (`count_note_words.py`): raw 19 394, **prose 16 052**, gồm chính 14 110, đọc thêm 1 942, mã 577.

Đích:
- **phần chính ≈ 14 000 prose.** Vượt dải nhắm 9 500–13 000 nhưng trong trần 16 000. Lý do: tám khái niệm ở tầng đầy đủ (ngoại lệ GC-RL-23), cùng phần giả thuyết phần thưởng do tác giả thêm (GC-RL-22). Ghi lý do vào `review-log.md`.
- **Đọc thêm ≈ 1 200** (≤ 4 000).
- **Mã 0**, vì bài không có thuật toán.

Mỗi tiểu mục giữ trong ngân sách + 10%.

| Mục mới | Lấy từ mục cũ (prose cũ) | Từ đích | Việc |
|---|---|---:|---|
| Đoạn dẫn, Mục tiêu, Tiên quyết, Bảng ký hiệu | 87 + 145 + 226 + 235 | 750 | viết lại đoạn dẫn theo 1.1; tám mục tiêu; tiên quyết giữ (kỳ vọng, kỳ vọng có điều kiện, học có giám sát); bảng ký hiệu bỏ $\alpha$, $\varepsilon$, $V$, $\tilde s_a$; thêm $\pi_d$, $p'$, $\hat p$ |
| §1 Bài toán quyết định tuần tự | §1 (1 499) | 900 | bỏ §1.3 Ứng dụng (sang §5); rút Nhận xét 01.1 |
| §2 Tác tử, môi trường và tín hiệu học | §2 (1 994) | 2 700 | tách thành ba cụm đủ thành phần; thêm phi ví dụ, liên hệ thực tế, nhầm lẫn có nguồn; Ví dụ 01.3 mới (dãy tương tác) |
| §3 Phần thưởng và lợi tức | §3.1, §3.2, §3.4 (≈ 1 450) | 2 100 | tách hai cụm; "hệ thức đệ quy" thành "hệ thức truy hồi"; §3.3 giả thuyết sang §6 |
| §4 Chính sách, hàm giá trị và mô hình | §4 (3 118) | 3 300 | thêm chính sách tất định và $\pi_d$; giá trị định nghĩa trên trạng thái; bỏ Mệnh đề 01.14, 01.16, Định nghĩa 01.17, Ví dụ 01.7, 01.8 cũ; thêm ví dụ robot (giá trị, mô hình học được) |
| §5 Ứng dụng của Học tăng cường | §1.3 cũ (≈ 250), Tình huống 01.1 cũ | 900 | năm khối `application` có nguồn đã kiểm |
| §6 Giả thuyết phần thưởng và các phần của học phần | §3.3 cũ (≈ 150) | 2 400 | viết mới theo mục 5 |
| Tình huống áp dụng và ứng dụng | 204 | 300 | Tình huống 01.6 (bay lượn) |
| Tóm tắt chương | 371 | 450 | sáu gạch có công thức và số; câu hỏi ôn cuối chương |
| Bài tập củng cố | 801 | 750 | 01.10–01.13 (mục 9) |
| Hướng dẫn đọc thêm và tài liệu tham khảo | 229 | 300 | thêm các bài báo của mục 5 và mạch 5 |
| **Phần chính** | **14 110** | **≈ 14 850** | trần 16 000 |
| `## Đọc thêm: Khi nào giả thuyết phần thưởng đúng` | 1 942 (bỏ toàn bộ nội dung cũ) | 1 200 | định lý của Bowling và cộng sự ở mức phát biểu; "Reward is enough" một dòng; chính sách trên lịch sử khi quan sát một phần (≈ 200) |

Ngân sách phần chính ≈ 14 850, trong trần 16 000 với dư 7%. Nếu bản viết vượt 15 500, cắt theo thứ tự: §5 (rút còn 700), §1.2 (bỏ hình cây, giữ bốn số), liên hệ thực tế của tác tử.

**Cắt hẳn** (không chuyển sang Đọc thêm):
- §5 cũ: Thuật toán 01.20, Ví dụ 01.10–01.11 cũ, mã `python fold`;
- §6 cũ: Định nghĩa 01.21, Nhận xét 01.22, Thuật toán 01.23, Ví dụ 01.12–01.13 cũ;
- trang hội tụ và bốn giả thiết;
- Mệnh đề 01.14 và chứng minh; Mệnh đề 01.16, chứng minh dạng lịch sử;
- Định nghĩa 01.17, Nhận xét 01.24, 01.25, Tình huống 01.2 cũ;
- mục đọc thêm cũ. Nội dung các mục này đã có ở Bài 05 §3–§4 (TD(0), hội tụ), Bài 06 §1.2, §5 (ε-tham lam, GLIE, Robbins–Monro), Bài 03 (phương trình Bellman), Bài 02 §3 (trạng thái niềm tin).

## 7. Bảng số hiệu cũ → mới

### 7.1 Khối có số (một bộ đếm cho Định nghĩa, Mệnh đề, Nhận xét, Thuật toán)

| Mới | Khối | Mục | Cũ | Ghi chú |
|---|---|---|---|---|
| Nhận xét 01.1 | Giới hạn của cây trò chơi khi chưa biết đối thủ | §1.2 | Nhận xét 01.1 | rút gọn |
| Định nghĩa 01.2 | Tác tử, môi trường, vòng tương tác | §2.1–2.2 | Định nghĩa 01.2 | giữ số; một khối cho cả hai khái niệm, vì mỗi khái niệm định nghĩa qua khái niệm kia |
| Định nghĩa 01.3 | Trạng thái, quan sát, lịch sử | §2.2 | Định nghĩa 01.3 | giữ số và câu "biết $S_t$, $A_t$ thì xác định được phân phối của $R_{t+1}$, $S_{t+1}$…" (Bài 02 dòng 267–293 dùng) |
| Nhận xét 01.4 | Trạng thái khác quan sát | §2.2 | Nhận xét 01.4 | giữ |
| Định nghĩa 01.5 | Ba dạng tín hiệu học | §2.3 | Định nghĩa 01.5 | giữ |
| Nhận xét 01.6 | Bốn khác biệt của Học tăng cường | §2.3 | Nhận xét 01.6 | giữ |
| Định nghĩa 01.7 | Phần thưởng, lượt, thời điểm kết thúc | §3.1 | Định nghĩa 01.7 | giữ |
| Định nghĩa 01.8 | Lợi tức | §3.2 | Định nghĩa 01.8 | giữ |
| Mệnh đề 01.9 | Hệ thức truy hồi của lợi tức | §3.2 | Mệnh đề 01.9 | giữ số, đổi tên |
| Định nghĩa 01.10 | Bài toán Tic-tac-toe | §3.3 | Định nghĩa 01.11 | đổi số |
| Định nghĩa 01.11 | Chính sách | §4.1 | Định nghĩa 01.12 | đổi số; trên trạng thái |
| Định nghĩa 01.12 | Chính sách tất định | §4.1 | một câu của Định nghĩa 01.12 cũ | mới |
| Định nghĩa 01.13 | Hàm giá trị | §4.2 | Định nghĩa 01.13 | giữ số; trên trạng thái, $\mathbb E_\pi[G_t\mid S_t=s]$ |
| Nhận xét 01.14 | Giá trị khác phần thưởng và khác lợi tức của một lượt | §4.2 | Nhận xét 01.15 | đổi số |
| Định nghĩa 01.15 | Mô hình, lập kế hoạch, có mô hình và phi mô hình | §4.3 | Định nghĩa 01.18 | đổi số |
| Nhận xét 01.16 | Vai trò của mô hình | §4.3 | Nhận xét 01.19 | đổi số; bỏ gạch "phân tích một bước cần mô hình" |
| Nhận xét 01.17 | Giả thuyết phần thưởng | §6.1 | Nhận xét 01.10 | đổi số, viết lại |
| Nhận xét 01.18 | Các hệ quả của giả thuyết phần thưởng | §6.4 | — | mới |
| Định nghĩa 01.19 | Bài toán chọn lặp lại một bước | §6.4 | Định nghĩa 01.26 | đổi số; không có thuật toán |
| — | Mệnh đề 01.14, 01.16; Định nghĩa 01.17, 01.21; Nhận xét 01.22, 01.24, 01.25; Thuật toán 01.20, 01.23 | — | cũ | bỏ |

**Ví dụ** (bộ đếm riêng): 01.1 thế cờ $p$ và bốn nước (cũ 01.1); 01.2 robot dọn dãy bốn ô (cũ 01.2, giữ số vì Bài 02 dẫn hai lần); 01.3 dãy tương tác của ván X 4, O 1, X 6 (mới); 01.4 phần thưởng và lợi tức của hai ván từ $p$ (cũ 01.3); 01.5 lợi tức ngược khi có chi phí (cũ 01.4); 01.6 ba chính sách ở $q$ (cũ 01.5, thêm $\pi_d$); 01.7 giá trị của $q$ dưới ba chính sách (cũ 01.6); 01.8 giá trị của robot có chi phí (mới); 01.9 mô hình đúng: kỳ vọng sau bốn nước ở $p$ (cũ 01.7, rút còn bốn số); 01.10 mô hình sai của đối thủ (cũ 01.9); 01.11 mô hình học được của robot trượt (mới); 01.12 đổi mã hóa kết quả ở $p'$ (thay cũ 01.8); 01.13 cờ vua thưởng việc ăn quân (mới, Sutton và Barto §3.2). Ví dụ 01.10–01.15 cũ bỏ.

**Tình huống:** 01.1 TD-Gammon (cũ 01.1, viết lại); 01.2 AlphaGo; 01.3 DQN trên Atari; 01.4 quảng cáo cá nhân hóa; 01.5 InstructGPT; 01.6 bay lượn theo cột khí nóng (mục cố định). Tình huống 01.2 cũ bỏ.

**Bài tập:** mục 9.

**Công thức đánh số:** (3.1) $G_t=\sum_{k=t+1}^{T}R_k$; (3.2) $G_t=R_{t+1}+G_{t+1}$, $G_T=0$; (4.1) $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$. Bỏ (4.1)–(5.x) cũ.

### 7.2 Dẫn chiếu 01.k ở Bài 02–13 (44 dẫn chiếu; sửa ở G6)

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
- liên kết `#/N/1` và dòng "Trùng trang chiếu" của `exercises.md` sửa theo deck mới (NT-RL-15(g));
- bỏ toàn bộ `data-slide-id` cũ;
- mã `note-topic-id` cũ không trang nào ngoài Bài 01 dẫn, nên đánh lại (mục 10).

## 8. Bảng thuật ngữ Việt–Anh (VP-RL-11: tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu)

| Tiếng Việt | Tiếng Anh | Lần đầu | Ghi chú |
|---|---|---|---|
| Học tăng cường | reinforcement learning | đoạn dẫn | |
| bài toán quyết định tuần tự | sequential decision problem | §1 | |
| nước đi; cây trò chơi | move; game tree | §1.1, §1.2 | |
| tác tử | agent | Định nghĩa 01.2 | |
| môi trường | environment | Định nghĩa 01.2 | |
| vòng tương tác | agent–environment interaction loop | Định nghĩa 01.2 | |
| hành động; tập hành động hợp lệ | action; set of admissible actions | Định nghĩa 01.2, 01.3 | |
| luật của môi trường | environment dynamics | Định nghĩa 01.3 | Bài 02 gọi là hàm động lực |
| trạng thái; quan sát; lịch sử | state; observation; history | Định nghĩa 01.3 | |
| quan sát đầy đủ | fully observable | Định nghĩa 01.3 | |
| tín hiệu học | learning signal | §2.3 | |
| học có giám sát; nhãn | supervised learning; label | Định nghĩa 01.5 | |
| học không giám sát | unsupervised learning | Định nghĩa 01.5 | |
| phản hồi đánh giá; phản hồi chỉ dẫn | evaluative feedback; instructive feedback | §2.3 | Sutton và Barto Ch. 2 |
| thử và sai | trial-and-error | §2.3 | |
| phần thưởng; phần thưởng trễ | reward; delayed reward | Định nghĩa 01.7, §3.1 | |
| chuyển | transition | Định nghĩa 01.7 | |
| lượt; thời điểm kết thúc; trạng thái kết thúc | episode; terminal time; terminal state | Định nghĩa 01.7 | |
| cắt lượt | truncation | Định nghĩa 01.7 | |
| lợi tức | return | Định nghĩa 01.8 | |
| hệ thức truy hồi | recursive relation | Mệnh đề 01.9 | như Bài 02; không dùng "hệ thức đệ quy" |
| thế cờ sau nước đi | afterstate | Định nghĩa 01.10 | chỉ trong luật một bước |
| chính sách | policy | Định nghĩa 01.11 | |
| chính sách ngẫu nhiên; chính sách tất định | stochastic policy; deterministic policy | Định nghĩa 01.11, 01.12 | |
| giá trị; hàm giá trị | value; value function | Định nghĩa 01.13 | |
| mô hình (của môi trường) | model | Định nghĩa 01.15 | |
| lập kế hoạch | planning | Định nghĩa 01.15 | |
| phương pháp có mô hình; phi mô hình | model-based; model-free | Định nghĩa 01.15 | |
| mô hình phân phối; mô hình mẫu | distribution model; sample model | §4.3, một dòng | Sutton và Barto §8.1 |
| giả thuyết phần thưởng | reward hypothesis | Nhận xét 01.17 | |
| tín hiệu vô hướng | scalar signal | Nhận xét 01.17 | |
| nhiều mục tiêu; thứ tự từ điển | multi-objective; lexicographic ordering | §6.3 | |
| MDP có ràng buộc | constrained MDP | §6.3 | "MDP" giữ (VP-RL-11); viết đủ "quá trình quyết định Markov (Markov decision process, MDP)" ở lần đầu |
| khai thác kẽ hở của phần thưởng | reward hacking | §6.3 | |
| thăm dò; khai thác | exploration; exploitation | §6.4 | |
| gán công | credit assignment | §6.4 | |
| bài toán chọn lặp lại một bước | multi-armed bandit | Định nghĩa 01.19 | khớp Bài 11 |
| xấp xỉ hàm | function approximation | §6.4 | |
| gradient chính sách | policy gradient | §6.4 | |
| tự chơi | self-play | §5 | |
| mạng nơ-ron | neural network | §5 | |
| mô hình ngôn ngữ; mô hình phần thưởng | language model; reward model | §5 | |
| tìm kiếm cây Monte Carlo | Monte Carlo tree search, MCTS | §4.3 | giữ "Monte Carlo", "MCTS" (VP-RL-11) |
| tinh chỉnh có giám sát | supervised fine-tuning | §5 | |

Tên riêng giữ nguyên: TD-Gammon, AlphaGo, DQN, InstructGPT, Atari, KL (phạt Kullback–Leibler, viết đủ ở lần đầu).

## 9. Bài tập

Một bộ đếm Bài tập chung cho ghi chú và `exercises.md` (CLAUDE.md của học phần). Bài tự soạn chỉ ở ghi chú (BT-RL-1). `exercises.md` chỉ lấy bài của giáo trình. Sutton và Barto 3.1–3.3 để ở Bài 02 (Bài tập 02.18–02.20; quyết định G1).

**Ghi chú, bài tập cuối mục** (có gợi ý, lời giải):

| Số | Bài | Mục | Mục tiêu | Nguồn số |
|---|---|---|---|---|
| 01.1 | Trạng thái và quan sát của robot bắt đầu ở ô 3 | §2.2 | M1 | cũ 01.1, giữ |
| 01.2 | Nhận dạng tín hiệu học | §2.3 | M2 | cũ 01.2, giữ |
| 01.3 | Lợi tức trên dãy bốn ô có ghế | §3.2 | M3 | cũ 01.3; $G_0..G_4=0;\,0;\,1;\,1;\,0$ |
| 01.4 | Lợi tức tích lũy | §3.2 | M3 | cũ 01.4, một đề: chứng minh $G_0=\sum_{k=1}^{t}R_k+G_t$; câu (b) cũ về số phép cộng đã bỏ |
| 01.5 | Chính sách tất định và ngẫu nhiên ở $q$: kiểm ba bảng (tất định, ngẫu nhiên hợp lệ, không phải phân phối); viết $\pi_d$ ở $p$ và $q$ dưới dạng phân phối | §4.1 | M4 | mới; `so-lieu.md` nhóm 2 |
| 01.6 | Giá trị của robot dưới chính sách chọn đều phải/hút | §4.2 | M5 | cũ 01.5; $\tfrac1{16}$ |
| 01.7 | X biết luật nhưng không biết $\sigma$: X có mô hình không; ước lượng $\hat p$ của robot trượt từ số lần đếm | §4.3 | M5 | mới |
| 01.8 | Đổi quy tắc phá hòa của Ví dụ 01.10 sang ô lớn nhất: nước được chọn, kỳ vọng thật của nó, các giả thiết của kết luận "chọn ô 1"; câu (b) cũ gộp vào đề, không chia câu | §4.3 | M5 | mới; `so-lieu.md` nhóm 6 |
| 01.9 | Mã hóa $(1,0,-2)$ và $(1,\tfrac12,0)$ ở $p$ dưới $\pi_u$: kỳ vọng của bốn nước, nước ưu tiên | §6.2 | M7 | mới; `so-lieu.md` nhóm 4 |

**Ghi chú, Bài tập củng cố** (ba mức):

| Số | Mức | Bài | Mục tiêu | Ghi chú |
|---|---|---|---|---|
| 01.10 | nhận biết | Thế cờ $p''$: tác tử, môi trường, $\mathcal A(p'')$, nước ô 5 không hợp lệ, phần thưởng và giá trị sau X6 | M1, M3, M5 | cũ 01.7, viết lại theo Định nghĩa 01.13 mới; bài tổng hợp có lời giải trên trang G03 |
| 01.11 | tính toán | Lợi tức theo hai góc nhìn trong Tic-tac-toe | M3 | cũ 01.11; giữ câu (a), (b), câu (c) đã bỏ |
| 01.12 | vận dụng | Học chơi trò chơi Atari từ ảnh màn hình | M1, M6 | cũ 01.12. Câu (a) đổi phần thưởng theo `phan-tich-nguon.md`: cắt khi huấn luyện. Câu (c) bỏ vế "vì sao cần thăm dò" hoặc trả lời ở mức trực quan, không có ε-tham lam. Số "bốn khung $84\times84$, tối đa 18 hành động" kiểm ở Mnih và cộng sự (2015), Methods, ở G2 |
| 01.13 | vận dụng | Ba thành phần trong AlphaGo | M5, M6 | cũ 01.10; dẫn số mới (01.11, 01.13, 01.15) |

**`exercises.md`** (Sutton và Barto 2018, §1.5; đề nguyên văn ở `phan-tich-nguon.md` mục 2):

| Số | Bài giáo trình | Trang in | Mức | Mục tiêu | Cách dùng ở mức bối cảnh |
|---|---|---|---|---|---|
| 01.14 | 1.3 Chơi luôn tham lam | 12–13 | nhận biết | M4 | trả lời bằng nhu cầu thăm dò ở mức trực quan; không có ε-tham lam |
| 01.15 | 1.1 Tự chơi | 12 | vận dụng | M1 | đối thủ cũng học thì môi trường của X đổi theo thời gian; giữ chữ "random opponent" của đề |
| 01.16 | 1.2 Đối xứng | 12 | vận dụng | M5 | trạng thái tương đương do đối xứng; câu "giá trị có nhất thiết bằng nhau" trả lời bằng giá trị phụ thuộc chính sách của đối thủ |
| 01.17 | 1.5 Các cải tiến khác | 13 | vận dụng | M8 | nối với các phần của học phần |

- Đề các bài 1.1–1.5 nói về "the reinforcement learning player" của §1.5, tức người chơi lưu một bảng ước lượng xác suất thắng và sửa bảng từ các ván đã chơi. Phần "Hướng dẫn và ký hiệu" của `exercises.md` tả người chơi này bằng một đoạn lời, không có công thức cập nhật (GC-RL-22). Lời giải chỉ dùng khái niệm của Bài 01.
- Bài 1.4 (học từ nước thăm dò), 2.1 và 2.2 (ε-tham lam) không dùng ở Bài 01. Đề xuất đưa vào `exercises.md` Bài 06 khi dựng lại bài đó; Bài 06 chưa dùng ba bài này (đã `grep`).
- Trang "Bài tập về nhà" (G05): bảng `Mục | Bài tập`, mỗi bài đặt ở mạch cấp kiến thức cuối cùng nó cần: mạch 4: 01.14, 01.15, 01.16; mạch 6: 01.17. `exercises.md` đánh số theo thứ tự xuất hiện (điều phối viên 2026-12-26).

## 10. Phân loại chủ đề (`note-topic-id`, bốn nhóm; chỉ ở đây, không thành mục của ghi chú)

Tám khái niệm ở tầng đầy đủ là `cốt lõi` (ngoại lệ GC-RL-23 cho Bài 01, vượt giới hạn hai đến bốn khái niệm của GC18). Mã cũ `lec-01-topic-01` … `-12` không trang nào ngoài Bài 01 dẫn (`grep -rln "lec-01-topic" 2627-1`), nên đánh lại theo thứ tự mới.

| `note-topic-id` | Chủ đề | Nhóm | Mục ghi chú | Mạch |
|---|---|---|---|---|
| `lec-01-topic-01` | Bài toán quyết định tuần tự, thế cờ $p$ | cầu nối | §1.1 | 1 |
| `lec-01-topic-02` | Cây trò chơi cần biết cách chơi của đối thủ | bổ sung | §1.2 | 1 |
| `lec-01-topic-03` | Tác tử và ranh giới tác tử–môi trường | cốt lõi | §2.1 | 2 |
| `lec-01-topic-04` | Môi trường, trạng thái, quan sát, vòng tương tác | cốt lõi | §2.2 | 2 |
| `lec-01-topic-05` | Tín hiệu học: nhãn, dữ liệu không nhãn, phần thưởng | cốt lõi | §2.3 | 2 |
| `lec-01-topic-06` | Phần thưởng, lượt, phần thưởng trễ | cốt lõi | §3.1 | 3 |
| `lec-01-topic-07` | Lợi tức và hệ thức truy hồi | cốt lõi | §3.2 | 3 |
| `lec-01-topic-08` | Bài toán Tic-tac-toe | cầu nối | §3.3 | 3 |
| `lec-01-topic-09` | Chính sách ngẫu nhiên và chính sách tất định | cốt lõi | §4.1 | 4 |
| `lec-01-topic-10` | Hàm giá trị | cốt lõi | §4.2 | 4 |
| `lec-01-topic-11` | Mô hình và lập kế hoạch | cốt lõi | §4.3 | 4 |
| `lec-01-topic-12` | Ứng dụng: TD-Gammon, AlphaGo, DQN, quảng cáo, InstructGPT | bổ sung | §5 | 5 |
| `lec-01-topic-13` | Giả thuyết phần thưởng: áp dụng được và gặp khó | cốt lõi | §6.1–6.3 | 6 |
| `lec-01-topic-14` | Các hệ quả và bảy phần của học phần | cầu nối | §6.4 | 6 |
| `lec-01-topic-15` | Bay lượn theo cột khí nóng: chọn phần thưởng | bổ sung | Tình huống | 6 |
| `lec-01-topic-16` | Khi nào giả thuyết phần thưởng đúng; chính sách trên lịch sử | đọc thêm | `## Đọc thêm: …` | — |

## 11. Rủi ro và quyết định (điều phối viên chốt từng dòng "KN:")

1. **Trần trang.** 70/72 trang cho tám cụm. Mỗi trang thêm ở G5 phải bớt một trang trong cùng mạch. KN: dự phòng 2 trang; thứ tự bớt là E03 gộp vào E02 (hai hệ thống phi trò chơi trên một trang), rồi B13 gộp vào B12.
2. **Mật độ trang cụm** (NT17, NT-RL-19). Trang định nghĩa và trang ví dụ–phi ví dụ dễ vượt 40. KN: phi ví dụ vẽ thành hình nhỏ cùng khung với ví dụ, thuộc tính bị vi phạm được tô; chữ giải thích sang ghi chú diễn giả.
3. **Một khối định nghĩa cho tác tử và môi trường.** Định nghĩa 01.2 giữ một khối, vì Bài 02 dẫn số này cho cả hai khái niệm. GC-RL-23 đòi mỗi khái niệm đầy đủ có khối `definition`. KN: giữ một khối có hai đoạn đậm **Tác tử**, **Môi trường**; trang B02 và B06 mỗi trang trích đoạn của mình. Ghi trong `review-log.md`.
4. **Nguồn của oẳn tù tì.** Ví dụ chính sách ngẫu nhiên tốt hơn mọi chính sách tất định chưa có trong `phan-tich-nguon.md`. KN: người phân tích nguồn kiểm ở G2 một nguồn có trang (lý thuyết trò chơi, cân bằng hỗn hợp). Không kiểm được thì bỏ dòng đó.
5. **Nguồn chưa mở toàn văn.** Gồm: câu chữ blog OpenAI 2016 (bản tóm tắt của công cụ); "Reward is enough" (chỉ qua trích dẫn); số trang kỷ yếu của Ouyang và cộng sự; tập, số bài của Vamplew và cộng sự. KN: câu trích chỉ đặt trong ngoặc kép sau khi chép từ trang gốc; các số thư mục chưa mở ghi như `phan-tich-nguon.md`.
6. **Liên hệ thực tế ngoài danh sách đã kiểm.** Khung khái niệm gợi ý AlphaZero, MuZero, mê cung của Silver (2015). Các nguồn này không có trong `phan-tich-nguon.md`. KN: không dùng; liên hệ thực tế lấy từ năm ứng dụng đã kiểm và Sutton và Barto.
7. **Bài tập 1.1–1.5 nói về người chơi có học.** KN: tả người chơi bằng lời trong `exercises.md`, không có công thức; lời giải không cần sai phân thời gian. Người rà bài tập kiểm lời giải không lấn sang Bài 05–06.
8. **Sửa Bài 02 đã công bố** (mục 7.2). KN: làm ở G6 như một lượt sửa nhỏ có ghi nhật ký, kiểm viewer Bài 02, chạy lại `count_note_words.py` cho Bài 02.
9. **Thang chấm của người chấm độc lập.** KN: với mạch 2–6, `--ask` theo quyết định G1. Hai tiêu chí "hiểu trực quan thuật toán" và "từ lý thuyết đến thuật toán" chấm theo "hiểu trực quan khái niệm" và "từ khái niệm đến bài toán con". Mạch 1 giữ miễn trừ của khung mở đầu.
10. **Trùng nội dung giữa cụm phần thưởng và mạch 6.** Ví dụ "phần thưởng nói điều cần đạt, không nói cách đạt" có ở cả C04 và F07. KN: C04 chỉ một dòng tính chất; ví dụ cờ vua ăn quân chỉ ở F07 và Ví dụ 01.13.
11. **Độ dài ghi chú** 14 850 trên trần 16 000. KN: vượt dải nhắm, có lý do (mục 6); nếu bản viết vượt 15 500 thì cắt theo thứ tự ở mục 6.
12. **Câu chỉ tới bài sau** (VP20). Bảng bảy phần là nội dung của mạch 6. KN: ngoài bảng đó, ghi chú và deck không có câu "sẽ học ở…". Trang "Tài liệu tham khảo" giữ một dòng nối Bài 02 theo CLAUDE.md của học phần.
