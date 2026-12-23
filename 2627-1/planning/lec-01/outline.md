# Dàn ý Bài 01: Giới thiệu Học tăng cường (dựng lại theo NT-RL-14, GC-RL-20)

Bản kế hoạch G1 của lượt dựng lại 2026-12-23 (`planning/quy-trinh-dung-bai.md` mục 3). Thay bản dàn ý ngày 2026-10-12/2026-11-13 (deck 70 trang, 7 mạch theo quy định cũ); bản cũ còn trong lịch sử git. Căn cứ: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL-1–21, NT-RL-13–17, TB1–TB33, VP-RL-3, VP-RL-5, VP-RL-11), `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 3–4, báo cáo phân tích nguồn `scratchpad/lec01/phan-tich-nguon.md`, deck nguồn `RL-hk2-2025-2026/lecture1-introduction-to-RL.pptx` (45 trang), Sutton và Barto (2018) Chương 1 (tr. in 1–22) và §2.2, §3.1, §6.8, §16.1, §16.5, §16.6; mục lục *Giáo trình Học tăng cường và lập kế hoạch*, Chương 1 (1.1 tổng quan; 1.2 tác tử và môi trường, lịch sử, trạng thái ẩn; 1.3 lập kế hoạch và điều khiển, biết mô hình so với học mô hình; 1.4 ứng dụng: trò chơi, robot, mô hình ngôn ngữ và học từ phản hồi con người).

Mọi con số dưới đây là số dự kiến; vai số liệu tính lại bằng `scratchpad/lec01/so-lieu.py`, vai độ chính xác tính lại độc lập (NT-RL-16 giai đoạn 1). Số đánh dấu "(đã thử)" được người lập kế hoạch tính bằng script nháp `scratchpad/lec01/explore/` và cần được kiểm lại.

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.1 Câu hỏi trung tâm (một ý)

**Người chơi học chọn nước đi tốt thế nào khi thắng thua chỉ biết ở cuối ván?**

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" đúng một câu trên (TB20, nhật ký yêu cầu hàng 3); câu trả lời có điều kiện của từng mạch chỉ ở ghi chú diễn giả.
- Đoạn dẫn của ghi chú (GC16, GC-RL-1): câu hỏi trên, cùng năm đối tượng chính: vòng tương tác tác tử–môi trường; lợi tức; chính sách và hàm giá trị; mô hình; cập nhật giá trị bằng sai phân thời gian với nước ε-tham lam.
- Luận điểm trang bìa (NT11, NT-RL-8, ≤ 22 âm tiết, chỉ từ sinh viên đã có): "Học chọn nước đi tốt từ kết quả của các ván đã chơi." (12 âm tiết).

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Ở thế cờ Tic-tac-toe $p$ (X ở ô 3, 5; O ở ô 2, 7, 8; đến phiên X), X có bốn nước, còn thắng thua chỉ biết khi ván kết thúc.
2. Gọi X là tác tử, bàn cờ cùng người chơi O là môi trường; kết quả ván được ghi thành phần thưởng $1$ khi X thắng, $0$ khi hòa hay thua, và lợi tức là tổng các phần thưởng đến sau một nước.
3. Nếu O chọn đều trên ô trống và X không bỏ lỡ nước thắng, xác suất thắng sau nước 9 là $1$, sau nước 4 chỉ $\tfrac13$; hàm giá trị đo đúng các con số này, nhưng tính chúng phải biết cách chơi của O.
4. Không biết O, X giữ một bảng giá trị khởi tạo $0{,}5$ và sau mỗi nước dời giá trị của thế cờ trước về giá trị của thế cờ sau; sau hai ván với bước học $0{,}5$, nước 1 còn $0{,}25$, nước 4 lên $0{,}75$.
5. Luôn chọn theo bảng thì X bám nước 4 và không thử nước 9; chọn ngẫu nhiên với xác suất $\varepsilon=0{,}2$ cho nước 9 xác suất $0{,}05$ ở mỗi lần chọn, đủ để bảng tìm ra nước tốt hơn.

### 1.3 Mục tiêu học tập

**Deck** (NT-RL-13: mở bằng "Sau bài này, sinh viên có thể:", định tính, mỗi dòng ≤ 12 âm tiết, trần 60 âm tiết; TB19: mỗi mạch nội dung một dòng):

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| 1 | Nhận diện một bài toán quyết định tuần tự. | 10 | 1, 2 | 01.1, 01.2, 01.12; 01.15 (a) |
| 2 | Giải thích lợi tức của một lượt. | 8 | 3 | 01.3, 01.4, 01.11 |
| 3 | Phân biệt chính sách, giá trị và mô hình. | 10 | 4 | 01.5, 01.6, 01.7, 01.10 |
| 4 | Thực hiện cập nhật giá trị thế cờ. | 8 | 5 | 01.8; 01.15, 01.16 |
| 5 | Giải thích vì sao cần thăm dò. | 7 | 6 | 01.9; 01.13, 01.14, 01.17, 01.18, 01.19 |

Tổng 43 âm tiết, cộng dòng mở 8 âm tiết: 51 ≤ 60.

**Ghi chú** (danh sách đầy đủ, mỗi dòng động từ + đối tượng, kèm bài tập như ghi chú hiện có):

1. Mô tả một bài toán ra quyết định bằng tác tử, môi trường, trạng thái, quan sát, hành động và phần thưởng; chỉ ra một trường hợp trạng thái khác quan sát.
2. Phân biệt phần thưởng với nhãn của học có giám sát và nhận diện các dấu hiệu của một bài toán Học tăng cường.
3. Giải thích lợi tức của một lượt hữu hạn và dùng hệ thức $G_t=R_{t+1}+G_{t+1}$ để tính ngược.
4. Phân biệt chính sách, hàm giá trị và mô hình; giải thích vì sao giá trị phụ thuộc chính sách và vì sao lập kế hoạch cần mô hình.
5. Thực hiện phép cập nhật giá trị thế cờ bằng sai phân thời gian trên một ván Tic-tac-toe.
6. Giải thích xung đột giữa thăm dò và khai thác và vai trò của nước ε-tham lam.

## 2. Bố cục mạch (GC-RL-20, NT-RL-14 cho bài khái niệm)

Bài 01 là bài khái niệm: mạch 1 theo bước 1–3 (bài toán, ví dụ, ứng dụng có nguồn) trong khung mở đầu NT11 và TB19; mạch 2–4 theo chu trình khái niệm TB27 (bài toán → trực quan trên ví dụ chung → định nghĩa → kết quả → ví dụ); mạch 5 là thuật toán chính đi vòng rút gọn (ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, lượt chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá một dòng); mạch 6 là cải tiến ε-tham lam, vòng rút gọn (ý tưởng, listing chỉ ghi các dòng đổi, một bước chạy tay, đánh giá một dòng), mở bằng giới hạn có số của mạch 5 (bước 9); mạch 7 "Tổng kết" (TB32, NT-RL-9, GC-RL-15). Bảy mạch, ≤ 8 (NT-RL-15(a)).

**Sơ đồ neo** (TB2, NT-RL-14): bốn khối "Bài toán: chọn nước, kết quả ở cuối ván" → "Khái niệm: tương tác, lợi tức, chính sách–giá trị–mô hình" → "Cập nhật giá trị thế cờ" → "Nước ε-tham lam". Vẽ ở trang "Nội dung", thu nhỏ trên trang tiêu đề mỗi mạch với khối của mạch được tô, dùng lại ở "Tổng kết" chỉ ghi tên khối (TB32).

**Khung chung** (CLAUDE.md của học phần): bài toán trung tâm như 1.1; đối tượng chung: bước $t$, lượt kết thúc tại $T\le L$, $S_t,O_t,A_t,R_{t+1}$, lịch sử $H_t$, lợi tức $G_t$, chính sách $\pi$, giá trị $v_\pi$, mô hình đối thủ $\sigma$, bảng ước lượng $V$; giả thiết: lượt hữu hạn, không chiết khấu, luật của môi trường cố định, đối thủ cố định; chuỗi định nghĩa → kết quả → phương pháp: vòng tương tác → lợi tức và hệ thức đệ quy → chính sách, giá trị, phân tích một bước → cập nhật giá trị → ε-tham lam; giới hạn: bảng trên thế cờ, đối thủ cố định, chưa có tính Markov và hệ số chiết khấu (Bài 02).

### Mạch 1. Mở đầu (khung NT11; ghi chú `## 1. Bài toán quyết định tuần tự`)

- **Dòng dẫn:** không có trang tiêu đề mạch (mạch mở đầu).
- **Câu chuyện:** Trên thế cờ $p$, X chọn một trong bốn nước nhưng kết quả chỉ đến cuối ván. Tìm kiếm trên cây trò chơi từ $p$ cho ngay xác suất thắng của từng nước nếu biết O chọn đều; không biết cách chơi của O thì không tính được, còn từ bàn trống cây có $255\,168$ ván. Câu hỏi là người chơi học chọn nước thế nào từ chính các ván đã chơi. Cùng bài toán đó đã được giải ở cờ backgammon, trò chơi Atari, cờ vây và ở việc tinh chỉnh mô hình ngôn ngữ.
- **Trang (9):** bìa · Tiên quyết và quy ước · Mục tiêu học tập · Nội dung (bảy mạch, sơ đồ neo) · Vấn đề trung tâm · Ví dụ: Tic-tac-toe (thế cờ $p$, liệt kê ngay bốn nước và hệ quả của từng nước, không câu "Nhu cầu:", nhật ký yêu cầu hàng 5) · Cây trò chơi từ $p$ (cách làm thô của bước 2: cần mô hình đối thủ; minimax giả định một cách chơi của đối thủ, Sutton và Barto §1.5 tr. in 8; là mốc so sánh của mạch 5) · Ứng dụng: trò chơi (TD-Gammon, DQN trên Atari, AlphaGo) · Ứng dụng: mô hình ngôn ngữ (InstructGPT). Thứ tự khung mở đầu như deck Bài 13 đã dựng lại của ds-foundation-algorithms (bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm, rồi bài toán, ví dụ, ứng dụng). Ba trang chữ trước ví dụ đầu (tiên quyết, mục tiêu, vấn đề trung tâm; trang nội dung là hình), đúng TB19. Hiện dần được dùng (NT-RL-15(c)).
- **Bước 1 (bài toán):** điều khiển; X có luật chơi và các ván đã chơi, không có $\sigma$; cần ra cách chọn nước (chính sách) có xác suất thắng cao; giới hạn: $\sigma$ chưa biết, $5\,478$ thế cờ đạt được từ bàn trống (đã thử, đếm bằng liệt kê).
- **Bước 3 (ứng dụng có nguồn):** chỉ bốn hệ thống đã kiểm trong báo cáo phân tích nguồn mục 3. Mỗi hệ thống một dòng "Học tăng cường học gì": TD-Gammon (giá trị = xác suất thắng, cùng phép cập nhật của mạch 5 với mạng nơ-ron; Tesauro 1995; Sutton và Barto §1.5 tr. in 11, §16.1 tr. in 421–426); DQN (giá trị hành động từ điểm ảnh, chọn ε-tham lam; Mnih và cộng sự 2015; §16.5 tr. in 436–441); AlphaGo (mạng chính sách, mạng giá trị, tìm kiếm cây với luật cờ là mô hình; Silver và cộng sự 2016; §16.6 tr. in 441–450); InstructGPT (phần thưởng do mô hình học từ so sánh của người, tối ưu bằng PPO, mỗi lượt một bước; Ouyang và cộng sự 2022, §3.1, §3.5). Số liệu hiệu năng chỉ chép đúng câu nguồn, đặt ở ghi chú diễn giả và ghi chú (GC25); không dùng làm mát trung tâm dữ liệu, tay robot Rubik, Dota 2 (chưa kiểm).
- **Ghi chú `## 1.`** (≈ 1 500 từ): đoạn mở chương (GC-RL-2, không có bài trước: mở bằng bài toán có số), `### 1.1 Ví dụ: Tic-tac-toe` (GC-RL-14), `### 1.2 Cây trò chơi và giới hạn của mô hình cố định` (định nghĩa cây trò chơi (game tree), theo đề nghị chờ của tác giả 2026-11-13, G01), `### 1.3 Ứng dụng`, hình cấu trúc chương có đoạn đọc hình (vẽ lại `chapter-map.svg` theo sơ đồ neo), câu hỏi tự kiểm tra.
- **Khối giữ/bỏ/chuyển:** Nhận xét 01.4 cũ (giới hạn của điều khiển với mô hình cố định, nguồn tr. 6–8) giữ, viết lại trên Tic-tac-toe, một dòng về robot dọn nhà; hình `control-learning.svg` bỏ (sơ đồ neo thay); Đọc thêm cũ "tác tử nhiều nhiệm vụ và mô hình thế giới" chuyển vào vùng Đọc thêm mới (nguồn tr. 14–15, 43–44).

### Mạch 2. Tác tử, môi trường và tín hiệu học (ghi chú `## 2.` cùng tiêu đề)

- **Dòng dẫn (≤ 25 âm tiết):** "Ván cờ được mô tả bằng hai bên: bên chọn nước và bên phản hồi." (15 âm tiết; theo phương án tác giả gợi ý, nhật ký yêu cầu hàng 4.)
- **Câu chuyện:** Một ván từ $p$ là một dãy luân phiên: X đặt quân, rồi bàn cờ và O trả lại thế cờ mới và kết quả. Tách bên chọn khỏi bên phản hồi cho định nghĩa tác tử, môi trường và vòng tương tác; ở Tic-tac-toe X thấy cả bàn cờ, còn robot dọn dãy bốn ô chỉ thấy ô đang đứng, nên quan sát có thể khác trạng thái và dữ liệu của tác tử là lịch sử. Sau nước 4 ở $p$, X nhận phần thưởng $0$, con số không cho biết nước 4 đúng hay sai như một nhãn. Dữ liệu tương tác vì vậy khác dữ liệu có nhãn ở bốn điểm, nhưng chưa có đại lượng đo kết quả của cả ván.
- **Trang (8):** tiêu đề mạch · Ví dụ: một ván từ $p$ (X 4, O 1, X 6, hình vòng tương tác) · Định nghĩa. tác tử, môi trường, vòng tương tác · Trạng thái, quan sát và lịch sử (Tic-tac-toe $O_t=S_t$; một dòng kết quả của robot: ba vị trí cùng quan sát "sạch") · Phần thưởng và nhãn · Ba dạng tín hiệu học (hình) · Bốn khác biệt của Học tăng cường (bảng trên ván ví dụ) · Câu hỏi: đối thủ O thuộc tác tử hay môi trường (trắc nghiệm, nhầm lẫn thật: coi nước của O là bước của tác tử, ghi chú cũ dòng 861).
- **Ghi chú `## 2.`** (≈ 1 600 từ): `### 2.1 Vòng tương tác` (Định nghĩa 01.2), `### 2.2 Trạng thái, quan sát và lịch sử` (Định nghĩa 01.3, Ví dụ 01.2 robot rút gọn, Nhận xét 01.4), `### 2.3 Ba dạng tín hiệu học` (Định nghĩa 01.5, Nhận xét 01.6), Bài tập 01.1, 01.2, câu hỏi tự kiểm tra.
- **Khối:** giữ Định nghĩa 01.1, 01.2, 01.5, Nhận xét 01.3, 01.6 cũ (Bài 02 dẫn cả năm, mục 6); Ví dụ 01.1 cũ (robot) giữ, rút còn bảng và một đoạn; Ví dụ 01.2 cũ (đổi thứ tự mẫu) bỏ, một câu kết quả vào Nhận xét 01.6; Mục 1.4 cũ chuyển lên mạch 1; hình `robot-four-cells.svg`, `agent-environment.svg` (vẽ lại với X, bàn cờ và O), `learning-signals.svg` giữ.

### Mạch 3. Phần thưởng và lợi tức (ghi chú `## 3.`)

- **Dòng dẫn:** "Kết quả của cả ván được đo bằng tổng các phần thưởng đến sau một nước." (17 âm tiết.)
- **Câu chuyện:** Trên ván X 4, O 1, X 6, nước đầu nhận $0$ và chỉ nước sau nhận $1$, nên phần thưởng một bước không đánh giá được nước 4. Cộng mọi phần thưởng đến sau một nước cho lợi tức, với $G_0=G_1=1$, $G_2=0$, và hệ thức $G_t=R_{t+1}+G_{t+1}$ tính được ngược từ cuối lượt. Lợi tức chỉ đo điều phần thưởng ghi nhận: mã hóa thắng, hòa, thua bằng $1,0,0$ hay $1,0,-1$ cho hai bảng giá trị khác nhau ở $p$, và giả thuyết phần thưởng là một giả thiết mô hình hóa. Tổng của một ván chưa cho cách đánh giá một thế cờ trước khi ván diễn ra.
- **Trang (8):** tiêu đề mạch · Phần thưởng trễ trên một ván (bảng hai ván: ván thua X 1, O 9 và ván thắng X 4, O 1, X 6) · Định nghĩa. lượt, thời điểm kết thúc, lợi tức · Mệnh đề. hệ thức đệ quy (một dòng "Chứng minh.") · Ví dụ: tính ngược lợi tức (ván thắng; một dòng kết quả robot có chi phí $G_0=0{,}7$) · Bài toán Tic-tac-toe (Định nghĩa., luật một bước, phần thưởng $1/0/0$) · Giả thuyết phần thưởng và hai cách mã hóa (bảng $v_{\pi_u}$ của bốn nước dưới hai cách mã hóa) · Câu hỏi: lợi tức của X sau nước thắng bằng bao nhiêu ($G_T=0$, nhầm lẫn thật: Nhận xét 01.13 cũ).
- **Ghi chú `## 3.`** (≈ 1 500 từ): `### 3.1 Phần thưởng trễ và lợi tức` (Ví dụ 01.3, Định nghĩa 01.7, 01.8), `### 3.2 Hệ thức đệ quy của lợi tức` (Mệnh đề 01.9 với chứng minh ba dòng, Ví dụ 01.4 robot có chi phí), `### 3.3 Giả thuyết phần thưởng` (Nhận xét 01.10, Ví dụ 01.5), `### 3.4 Bài toán Tic-tac-toe` (Định nghĩa 01.11), Bài tập 01.3, 01.4, câu hỏi tự kiểm tra.
- **Khối:** Định nghĩa 01.7, 01.8, Mệnh đề 01.9, Nhận xét 01.10 giữ số; bỏ nhãn "Điều kiện áp dụng." trong Mệnh đề 01.9 cũ (GC-RL-7); Ví dụ 01.3 cũ (robot) thay bằng ván cờ; Ví dụ 01.4 cũ giữ; Ví dụ 01.5 cũ (bình hoa) bỏ, một câu kết quả trong Nhận xét 01.10; Định nghĩa 01.18 cũ chuyển lên đây thành Định nghĩa 01.11 (Bài toán Tic-tac-toe) (GC-RL-14), đổi phần thưởng thua từ $-1$ thành $0$ (quyết định D2, mục 8); hình `delayed-reward.svg` vẽ lại trên ván cờ.

### Mạch 4. Chính sách, hàm giá trị và mô hình (ghi chú `## 4.`)

- **Dòng dẫn:** "Một quy tắc chọn nước và một con số đánh giá thế cờ theo quy tắc đó." (16 âm tiết.)
- **Câu chuyện:** Ở thế cờ $q$ (X ở 3, 4, 5; O ở 1, 2, 7, 8; còn ô 6, 9), quy tắc "thắng ngay nếu được" chọn ô 6 chắc chắn, quy tắc chọn đều chọn ô 6 với xác suất $\tfrac12$, nên việc chọn nước là một phân phối và việc đánh giá ($1$ và $\tfrac12$) phụ thuộc quy tắc. Hai việc đó thành chính sách và hàm giá trị; phân tích một bước tách giá trị của một nước thành phần thưởng kế tiếp cộng giá trị của thế cờ kế tiếp, cho ở $p$ bốn số $\tfrac23,\tfrac13,\tfrac23,1$ và nước tham lam theo giá trị là ô 9. Phép tính đó cần mô hình của O: với mô hình sai "O đánh ô trống số nhỏ nhất", cả bốn nước đều có giá trị $1$ và quy tắc phá hòa chọn ô 1, nước có xác suất thắng thật $\tfrac23$. Khi không có mô hình của O, các giá trị phải ước lượng từ các ván đã chơi.
- **Trang (12):** tiêu đề mạch · Hai việc trên thế cờ $q$ · Định nghĩa. chính sách · Ví dụ: giá trị của thế cờ $q$ ($\tfrac12$ và $1$) · Định nghĩa. hàm giá trị (trên lịch sử; trên thế cờ khi quan sát đầy đủ, dòng "Ý nghĩa:") · Ví dụ: phân tích một bước ở $p$ (bảng bốn nước × ba nước trả lời, chuỗi dựng dần tính một trang) · Mệnh đề. phân tích một bước · Ý tưởng chứng minh: phân tích một bước (3 bước: tách lợi tức, kỳ vọng toàn phần, lấy trung bình theo $\pi$) · Định nghĩa. nước tham lam theo một hàm giá trị ($a^*=9$) · Ví dụ: mô hình sai của đối thủ · Định nghĩa. mô hình, lập kế hoạch, có mô hình và phi mô hình (một dòng AlphaGo: ba thành phần) · Câu hỏi: đổi chính sách thì giá trị của $q$ có đổi không.
- **Ghi chú `## 4.`** (≈ 2 100 từ): `### 4.1 Chính sách`, `### 4.2 Hàm giá trị` (Định nghĩa 01.13 trên lịch sử, giữ cho Bài 02; Nhận xét 01.14 giá trị trên thế cờ với ba điều kiện, chứng minh chuyển Đọc thêm; Nhận xét 01.15), `### 4.3 Phân tích một bước` (Mệnh đề 01.16 dạng thế cờ, chứng minh ngắn theo kỳ vọng toàn phần; Ví dụ 01.8; Định nghĩa 01.17), `### 4.4 Mô hình của môi trường` (Ví dụ 01.9, Định nghĩa 01.18, Nhận xét 01.19; Sutton và Barto §1.3 tr. in 6 nêu bốn thành phần, kể cả tín hiệu phần thưởng; deck nguồn tr. 26 nêu ba), Bài tập 01.5, 01.6, 01.7, câu hỏi tự kiểm tra.
- **Khối:** Định nghĩa 01.11, 01.12, 01.14 cũ giữ nội dung, đổi số; Nhận xét 01.19 cũ giữ phát biểu (Bài 02 dẫn), chứng minh và ví dụ bỏ điều kiện 2 chuyển Đọc thêm; đoạn Bayes về trạng thái ẩn (ghi chú cũ dòng 651–664) chuyển Đọc thêm; Mệnh đề 01.20 cũ giữ phần (b), (c) dạng thế cờ, phần (a) dạng lịch sử và chứng minh bốn bước chuyển Đọc thêm; Định nghĩa 01.21 cũ đổi tên "Nước tham lam theo một hàm giá trị" (khai thác định nghĩa ở mạch 6); Nhận xét 01.22 cũ: ý "phụ thuộc $\pi$" và "cần mô hình" vào Nhận xét 01.19 và câu kết mục, ý "không bảo đảm tối ưu" chuyển Đọc thêm kèm sửa "với $0\le\gamma<1$ hoặc khi mọi lượt kết thúc" (đề nghị chờ 2026-11-13); Ví dụ 01.8 cũ (mô hình M1, M2 của robot) thay bằng mô hình sai của đối thủ; hình `rl-components.svg` giữ, thêm khối phần thưởng hoặc ghi chú theo S&B; `tictactoe-board.svg`, `tictactoe-four-moves.svg` vẽ lại cho $p$.

### Mạch 5. Học giá trị thế cờ bằng sai phân thời gian (ghi chú `## 5.`; thuật toán chính, vòng rút gọn)

- **Dòng dẫn:** "Bảng giá trị thế cờ được ước lượng từ các ván đã chơi, không cần biết đối thủ." (19 âm tiết.)
- **Câu chuyện:** Không có mô hình của O, X lưu một bảng $V$ trên các thế cờ ngay sau nước của mình, khởi tạo $1$ ở thế cờ X thắng, $0$ ở thế cờ X không thể thắng, $0{,}5$ ở mọi thế cờ khác. Sau mỗi nước, giá trị của thế cờ trước được dời một phần $\alpha$ về giá trị của thế cờ sau: ở ván thứ nhất từ $p$, X đánh ô 1, O đánh ô 9 và thắng, nên $V$ của thế cờ sau nước 1 giảm từ $0{,}5$ về $0{,}25$. Thuật toán gồm vòng chơi một ván và hai hàm con chọn nước tham lam và cập nhật giá trị; ván thứ hai (X 4, O 1, X 6) đưa $V$ của thế cờ sau nước 4 lên $0{,}75$. Mỗi cập nhật tốn một phép tính và mỗi nước xét tối đa chín thế cờ, nhưng chọn luôn tham lam thì X bám nước 4.
- **Trang (10):** tiêu đề mạch · Bài toán: ước lượng giá trị khi không biết đối thủ (hình $p$ và bốn thế cờ sau nước đi, $V=0{,}5$; câu "tương tự giá trị của mạch 4 nhưng khác ở chỗ dùng ước lượng của thế cờ kế tiếp thay cho kỳ vọng") · Ý tưởng: dời giá trị về thế cờ sau (hình theo Hình 1.1 Sutton và Barto tr. in 10, vẽ lại SVG) · Ví dụ: cập nhật sau ván thua (mục tiêu $0$, sai số $-0{,}5$, giá trị mới $0{,}25$) · Thuật toán. học giá trị thế cờ (listing hai cột: CHƠI-MỘT-VÁN; CHỌN-NƯỚC-THAM-LAM, CẬP-NHẬT-GIÁ-TRỊ, GIÁ-TRỊ-BAN-ĐẦU; mỗi thủ tục ≤ 20 dòng, mỗi cột ≤ 14 dòng) · Chạy tay: ván thứ hai (hiện dần, mỗi lượt bấm một hàm con, phần đổi tô màu, 1–2 trang tính một chuỗi) · Cài đặt: điểm cần lưu ý · Đánh giá: hội tụ và chi phí (một dòng mỗi ý) · Câu hỏi: sau ván thứ hai, ô nào được chọn ở ván thứ ba · Bài tập: tự chơi (Sutton và Barto Bài tập 1.1, `exercises.md` 01.15).
- **Listing (NT-RL-14 bước 6, TB31):** câu bài toán; "Đầu vào:" tập thế cờ đầu, bước học $\alpha\in(0,1]$, số ván $N$; "Đầu ra:" bảng $V$; mọi đại lượng có công thức trong bước (mục tiêu, sai số $\delta=V(\tilde s')-V(\tilde s)$). Thân chính CHƠI-MỘT-VÁN: đặt thế cờ đầu, $\tilde s_{\text{trước}}\leftarrow$ không có; lặp: $\tilde s\leftarrow$ CHỌN-NƯỚC-THAM-LAM$(s,V)$; nếu có $\tilde s_{\text{trước}}$ thì CẬP-NHẬT-GIÁ-TRỊ$(\tilde s_{\text{trước}},V(\tilde s))$; nếu $\tilde s$ kết thúc thì dừng; O đánh, được $s$; nếu $s$ kết thúc thì CẬP-NHẬT-GIÁ-TRỊ$(\tilde s,0)$ và dừng; $\tilde s_{\text{trước}}\leftarrow\tilde s$. CHỌN-NƯỚC-THAM-LAM: trả về thế cờ sau nước có $V$ lớn nhất, phá hòa bằng ô số nhỏ nhất. CẬP-NHẬT-GIÁ-TRỊ$(\tilde s,m)$: $V(\tilde s)\leftarrow V(\tilde s)+\alpha\,[m-V(\tilde s)]$. GIÁ-TRỊ-BAN-ĐẦU: $1$, $0$, $0{,}5$ như trên. Quy ước cặp được cập nhật theo Hình 1.1 (hai thế cờ liên tiếp ngay sau nước của X) và quy ước cập nhật về $0$ khi ván kết thúc sau nước của O là quy ước của học phần, không gán cho Sutton và Barto (báo cáo nguồn mục 5).
- **Cài đặt (trang: điểm lưu ý, không mã):** khóa của bảng là chuỗi chín ký tự của thế cờ sau nước đi; giá trị khởi tạo khi gặp lần đầu; thế cờ kết thúc không được cập nhật; phá hòa cố định để lượt chạy tay trùng mã; hạt giống cố định cho nước của O. **Ghi chú:** các hàm ```` ```python fold ```` `gia_tri_ban_dau`, `chon_nuoc_tham_lam`, `cap_nhat_gia_tri`, `choi_mot_van`, mỗi hàm 10–30 dòng, trùng tên hàm con (GC29); người viết mã kiểm bằng `assert` hai cập nhật $0{,}25$ và $0{,}75$.
- **Đánh giá (một dòng mỗi ý):** chi phí mỗi cập nhật $O(1)$, mỗi nước xét $\lvert\mathcal A(s)\rvert\le9$ thế cờ, bảng có tối đa $3^9=19\,683$ ô và thực tế không quá $5\,478$ thế cờ đạt được; với nước luôn tham lam không có bảo đảm hội tụ tới xác suất thắng thật (mở mạch 6); giá trị lan ngược mỗi ván một nước (Bài tập 01.8).
- **Ghi chú `## 5.`** (≈ 1 700 từ, mã không tính): `### 5.1 Bài toán và ý tưởng` (Ví dụ 01.10), `### 5.2 Thuật toán` (Thuật toán 01.20, khối `algorithm` theo GC-RL-7), `### 5.3 Chạy tay một ván` (Ví dụ 01.11), `### 5.4 Cài đặt và đánh giá` (khối mã thu gọn, đoạn chi phí), Bài tập 01.8, câu hỏi tự kiểm tra. "Trong thực hành" cũ dòng 1036 thay bằng mục này.

### Mạch 6. Thăm dò bằng nước ε-tham lam (ghi chú `## 6.`; cải tiến, vòng rút gọn)

- **Dòng dẫn:** "Luôn chọn nước có giá trị lớn nhất có thể bỏ qua một nước tốt hơn." (16 âm tiết.)
- **Câu chuyện:** Sau hai ván, bảng ghi $0{,}25;\,0{,}75;\,0{,}5;\,0{,}5$ cho các nước 1, 4, 6, 9, trong khi xác suất thắng thật là $\tfrac23,\tfrac13,\tfrac23,1$; người chơi luôn tham lam đánh nước 4 và không bao giờ biết nước 9 thắng chắc. Chọn theo ước lượng là khai thác, chọn nước khác để thu thêm dữ liệu là thăm dò, và xung đột giữa hai việc chỉ có khi ước lượng còn dựa trên ít ván. Nước ε-tham lam với $\varepsilon=0{,}2$ chọn nước 4 với xác suất $0{,}85$ và mỗi nước khác $0{,}05$, nên nước 9 được thử trung bình một lần sau 20 lần chọn; một ván thăm dò X 9, O 1, X 6 đưa $V$ của thế cờ sau nước 9 lên $0{,}75$. Với đối thủ cố định và bước học giảm dần hợp lý, cách chơi này hội tụ tới xác suất thắng khi X chơi tối ưu (Sutton và Barto §1.5, tr. in 10), và nước thăm dò không tạo cập nhật cho thế cờ trước nó.
- **Trang (11):** tiêu đề mạch · Giới hạn của nước luôn tham lam (bảng: nước, $V$ sau hai ván, xác suất thắng thật) · Định nghĩa. khai thác và thăm dò (trên bảng $V$) · Nhận xét. về thăm dò và khai thác (ước lượng từ một ván so với nhiều ván) · Ý tưởng và Thuật toán. nước ε-tham lam (listing chỉ ghi dòng đổi: CHỌN-NƯỚC-ε-THAM-LAM thay CHỌN-NƯỚC-THAM-LAM, dòng "chỉ cập nhật khi nước vừa đi không phải nước thăm dò", phần đổi tô màu) · Chạy tay: một nước ε-tham lam ở $p$ (xác suất bốn nước; ván thăm dò X 9, O 1, X 6) · Đánh giá: hội tụ (giả thiết quyết định trên mặt trang: đối thủ cố định, bước học giảm dần, nước thăm dò không cập nhật) · Câu hỏi: nước thăm dò có làm đổi giá trị của thế cờ trước nó không · Bài tập tổng hợp có "Lời giải:" (TB32: ván thứ ba từ $p$ với một nước thăm dò; dùng lợi tức, giá trị, cập nhật, thăm dò; 2 trang) · Bài tập: người chơi luôn tham lam (Sutton và Barto Bài tập 1.3, `exercises.md` 01.17).
- **Ghi chú `## 6.`** (≈ 1 300 từ): `### 6.1 Giới hạn của nước luôn tham lam` (Ví dụ 01.12), `### 6.2 Khai thác và thăm dò` (Định nghĩa 01.21, Nhận xét 01.22), `### 6.3 Nước ε-tham lam` (Thuật toán 01.23, Ví dụ 01.13, đoạn hội tụ dẫn Sutton và Barto §1.5 và §2.2 tr. in 28 theo GC25), Bài tập 01.9, câu hỏi tự kiểm tra.
- **Khối:** Định nghĩa 01.16 cũ (hành động tham lam, khai thác, thăm dò trên trung bình mẫu $\bar r(a)$) viết lại trên bảng $V$, giữ một mệnh đề cho bài toán chọn lặp lại một bước (multi-armed bandit) với trung bình mẫu $\bar r(a)$, vì Bài 11 dẫn Định nghĩa 01.16 cũ theo nghĩa này (mục 6) và `exercises.md` 01.13, 01.14 cần nó; Nhận xét 01.17 cũ giữ ý, đổi số; Ví dụ 01.9 cũ (hai chế độ hút) và Bài tập 01.6 cũ chuyển Đọc thêm dưới tên "Bài toán chọn lặp lại một bước" (cần cho `exercises.md` 01.13, 01.14, được nhắc lại trong "Hướng dẫn và ký hiệu" của tệp đó); đoạn "Trong thực hành" về ε-tham lam (dòng 796) thành Thuật toán 01.23; hình `explore-exploit.svg` giữ hoặc thay bằng bảng.

### Mạch 7. Tổng kết (ghi chú `## Tóm tắt chương`; GC-RL-15, TB32, NT-RL-9)

- **Dòng dẫn:** "Bốn khái niệm và một phép cập nhật trả lời câu hỏi của bài." (14 âm tiết.)
- **Câu chuyện:** Sơ đồ neo cuối chỉ ghi tên khối. Câu trả lời định tính: người chơi học được khi kết quả của mỗi ván được truyền ngược thành giá trị của từng thế cờ, với điều kiện đối thủ cố định, mọi nước còn được thử và bước học giảm dần. Bảng phương pháp đặt tìm kiếm với mô hình đối thủ, cập nhật giá trị luôn tham lam và cập nhật giá trị với nước ε-tham lam trên cùng các cột, có cột "Giới hạn". Câu hỏi tự kiểm tra hỏi khái niệm và một câu vận dụng sang tình huống mới (đối thủ đổi cách chơi).
- **Trang (7):** tiêu đề mạch · Sơ đồ neo cuối · Vấn đề trung tâm: kết luận · Bảng phương pháp (`Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn`) · Câu hỏi tự kiểm tra ("Câu hỏi: trả lời và nêu kết quả đã dùng.") · Bài tập về nhà (bảng `Mục | Bài tập`, liên kết trình xem) · Tài liệu tham khảo (một dòng sang Bài 02). Hiện dần được dùng. Không số của ví dụ (TB32).

**Tổng số trang dự kiến:** 9 + 8 + 8 + 12 + 10 + 11 + 7 = **65** (≤ 72; không thêm trang để đạt trần; lượt chạy tay của mạch 5 có thể cần thêm một trang, tối đa 66). Không có mạch "Phụ lục".

### Phân loại chủ đề và `note-topic-id` (GC-RL-12)

| `note-topic-id` | Chủ đề | Nhóm | Mục ghi chú | Mạch |
|---|---|---|---|---|
| `lec-01-topic-01` | Bài toán quyết định tuần tự, cây trò chơi, ứng dụng | `cốt lõi` | §1 | 1 |
| `lec-01-topic-08` | Giới hạn của mô hình cố định | `bổ sung` | §1.2 | 1 |
| `lec-01-topic-02` | Tác tử, môi trường, tín hiệu học | `cốt lõi` | §2 | 2 |
| `lec-01-topic-03` | Phần thưởng và lợi tức | `cốt lõi` | §3.1–3.2 | 3 |
| `lec-01-topic-10` | Giả thuyết phần thưởng | `bổ sung` | §3.3 | 3 |
| `lec-01-topic-06` | Bài toán Tic-tac-toe | `cầu nối` | §3.4 | 3 |
| `lec-01-topic-04` | Chính sách, hàm giá trị, phân tích một bước, mô hình | `cốt lõi` | §4 | 4 |
| `lec-01-topic-07` | Giá trị trên thế cờ (rút gọn lịch sử) | `cầu nối` | §4.2 (chứng minh ở Đọc thêm) | 4 |
| `lec-01-topic-12` | Cập nhật giá trị bằng sai phân thời gian | `cốt lõi` | §5 | 5 |
| `lec-01-topic-05` | Thăm dò, khai thác, nước ε-tham lam | `cốt lõi` | §6 | 6 |
| `lec-01-topic-11` | Đọc thêm: giá trị trên lịch sử, đánh giá chính sách, bài toán chọn lặp lại một bước, tác tử nhiều nhiệm vụ | `đọc thêm` | `## Đọc thêm: …` | — |

### Hình SVG (người vẽ hình, NT25, NT30, TB10, NT-RL-15(f))

Vẽ mới: sơ đồ neo bốn khối (dùng ở "Nội dung", trang tiêu đề mạch, "Tổng kết"); bàn cờ $p$ có số ô trống; cây trò chơi từ $p$ (bốn nhánh của X, ba nhánh của O, lá ghi kết quả); bốn thế cờ sau nước đi kèm $V$; sơ đồ cập nhật theo Hình 1.1 (mũi tên ngược từ thế cờ sau về thế cờ trước, nước thăm dò đứt nét, không mũi tên); bảng $V$ sau từng ván (có thể là bảng HTML). Vẽ lại: `chapter-map.svg`, `agent-environment.svg` (X ↔ bàn cờ và O), `delayed-reward.svg` (ván cờ), `tictactoe-board.svg`, `tictactoe-four-moves.svg` (cho $p$). Giữ: `robot-four-cells.svg` (ghi chú), `learning-signals.svg`, `rl-components.svg`, `explore-exploit.svg` (tùy). Bỏ: `control-learning.svg`. Không ảnh raster; ảnh của deck nguồn (tr. 10–14) không dùng.

## 3. Ví dụ chung của bài (TB25, TB14, TB24, TB29)

**Lựa chọn:** một đối tượng là ván Tic-tac-toe từ thế cờ $p$, với một cách tham số hóa: O chọn đều trên ô trống ($\sigma$ đều), phần thưởng của X là $1$ khi X thắng và $0$ khi hòa hoặc thua (Sutton và Barto §1.5 tr. in 8–9: "draws and losses to be equally bad"), không chiết khấu, giá trị là xác suất thắng; bảng ước lượng khởi tạo $0{,}5$, bước học $\alpha=0{,}5$, $\varepsilon=0{,}2$, phá hòa bằng ô số nhỏ nhất.

**Lý do chọn Tic-tac-toe thay robot dọn dãy bốn ô làm ví dụ chung:**

- là ví dụ của deck nguồn (tr. 28–30) và của Sutton và Barto §1.5, nơi có đúng thuật toán chính của bài và Bài tập 1.1–1.4;
- có đối thủ ngẫu nhiên chưa biết, nên cho thấy vì sao phải học thay vì tính trước (bước 2), điều robot với luật tất định không cho thấy (báo cáo nguồn, phương án C);
- ván từ $p$ đủ ngắn để liệt kê mọi diễn biến (tối đa hai nước của X), nên mọi giá trị thật tính được bằng tay và so được với bảng học được;
- cùng một thế cờ phục vụ mọi mạch: tương tác (mạch 2), lợi tức (mạch 3), chính sách, giá trị, phân tích một bước, mô hình (mạch 4), cập nhật (mạch 5), bẫy tham lam và ε-tham lam (mạch 6).

Robot dọn dãy bốn ô giữ trong ghi chú cho hai ý Tic-tac-toe không có: quan sát khác trạng thái (Ví dụ 01.2, Nhận xét 01.4, Bài tập 01.1, Tình huống 01.2, Bài 02 dẫn tới) và lợi tức thay đổi theo bước khi có chi phí di chuyển (Ví dụ 01.4, Bài tập 01.3). Trên deck, robot chỉ còn một dòng kết quả ở hai trang (TB25). Không dùng phương án bốc que của báo cáo nguồn (ví dụ tự dựng thứ ba, không có trong nguồn).

**Bàn cờ** (ô đánh số 1–9 theo hàng, từ trái sang phải, từ trên xuống):

```
p:  . O X        q:  O O X
    . X .            X X .
    O O .            O O .
```

$p$: X ở 3, 5; O ở 2, 7, 8; trống 1, 4, 6, 9; đến phiên X; O đi trước. $q$ là thế cờ sau X 4, O 1. Ký hiệu thế cờ sau nước đi: $\tilde s_a$ là thế cờ ngay sau khi X đánh ô $a$ từ $p$ (đến phiên O).

**Các con số vai số liệu phải tính** (script `scratchpad/lec01/so-lieu.py`, phân số đúng bằng `fractions.Fraction`, số thập phân in kèm dấu phẩy cho bản chữ; mỗi mục một hàm và một `assert`):

1. Thế cờ $p$: kiểm hợp lệ (O đi trước, chưa ai thắng), tập nước hợp lệ $\{1,4,6,9\}$, X không có nước thắng ngay, O dọa đường 7–8–9 ở ô 9. Với mỗi nước $a$: các đường X dọa sau nước đó (ô 1: 1–5–9; ô 4: 4–5–6; ô 6: 3–6–9 và 4–5–6; ô 9: 1–5–9 và 3–6–9).
2. Cây trò chơi từ $p$: số dãy nước tới kết thúc và số lá theo kết quả (X thắng, hòa, O thắng); ý cho trang "Cây trò chơi".
3. Từ bàn trống, X đi trước: số ván $255\,168$ và số thế cờ đạt được $5\,478$ (đã thử); $3^9=19\,683$; nếu O đi trước, tính lại hai số tương ứng và ghi rõ quy ước đếm.
4. Xác suất thắng của bốn thế cờ sau nước đi $\tilde s_1,\tilde s_4,\tilde s_6,\tilde s_9$ dưới ba chính sách tiếp tục của X: chọn đều $\pi_u$ ($\tfrac13,\tfrac16,\tfrac12,\tfrac23$), thắng ngay nếu được $\pi_w$ ($\tfrac23,\tfrac13,\tfrac23,1$), tối ưu (trùng $\pi_w$ ở đây; đã thử). $v_{\pi_u}(p)=\tfrac5{12}$, $v_{\pi_w}(p)=\tfrac23$, giá trị tối ưu của $p$ là $1$ (đã thử). Bảng đầy đủ bốn nước × ba nước trả lời của O × kết quả (cho Ví dụ 01.8, như bảng chín dòng của Ví dụ 01.10 cũ), kèm xác suất X thắng, hòa, O thắng.
5. Thế cờ $q$: dưới $\pi_u$ giá trị $\tfrac12$ (X 6 thắng; X 9 rồi O 6, bàn đầy, hòa), dưới $\pi_w$ giá trị $1$; xác suất chọn ô 6 là $\tfrac12$ và $1$ (Ví dụ 01.6, 01.7).
6. Hai ván của mạch 3: ván thua X 1, O 9 ($T=1$, $R_1=0$, $G_0=0$, $G_1=0$); ván thắng X 4, O 1, X 6 ($T=2$, $(R_1,R_2)=(0,1)$, $G_0=1$, $G_1=1$, $G_2=0$); lịch sử $H_1=(p,4,0,q)$ của ván thắng. Kiểm $G_t=R_{t+1}+G_{t+1}$ trên cả hai.
7. Hai cách mã hóa (Ví dụ 01.5): giá trị bốn nước dưới $\pi_u$ và $\pi_w$ với phần thưởng $(1,0,0)$ và $(1,0,-1)$ cho (thắng, hòa, thua). Đã thử: $(1,0,-1)$, $\pi_u$: $-\tfrac13,-\tfrac13,0,\tfrac23$; $\pi_w$: $\tfrac13,-\tfrac16,\tfrac13,1$. Ý của ví dụ: dưới $\pi_u$, nước 1 hơn nước 4 với $(1,0,0)$ ($\tfrac13>\tfrac16$) nhưng bằng nhau với $(1,0,-1)$; thứ tự theo $\pi_w$ không đổi. Ghi chính xác cặp nào đổi thứ tự.
8. Phân tích một bước ở $p$ (Mệnh đề 01.16 dạng thế cờ): với mỗi $a$, $\mathbb E[R_{t+1}+v_{\pi_w}(S_{t+1})\mid S_t=p,A_t=a]$ bằng trung bình ba dòng của bảng mục 4; nước tham lam theo $v_{\pi_w}$ là ô 9; kiểm (5.2 cũ, nay (4.2)): $v_{\pi_w}(p)$ bằng trung bình theo $\pi_w(\cdot\mid p)$ (chọn đều vì không có nước thắng ngay).
9. Mô hình sai $\hat\sigma$ "O đánh ô trống số nhỏ nhất" (Ví dụ 01.9): giá trị bốn nước dưới $\pi_w$ theo $\hat\sigma$ (đã thử: cả bốn bằng $1$), nước được chọn sau phá hòa là ô 1, xác suất thắng thật của ô 1 là $\tfrac23$ so với $1$ của ô 9. Ghi nước trả lời của O theo $\hat\sigma$ cho từng nhánh.
10. Thuật toán 01.20 trên các ván bắt đầu từ $p$, $\alpha=0{,}5$, $V$ khởi tạo: $1$ ở thế cờ X có ba quân thẳng hàng, $0$ ở thế cờ O có ba quân thẳng hàng hoặc bàn đầy, $0{,}5$ ở thế cờ khác; ván bắt đầu ở $p$ nên nước đầu không có thế cờ trước.
    - Ván 1: CHỌN-NƯỚC-THAM-LAM ở $p$ (bốn giá trị $0{,}5$, phá hòa → ô 1); O đánh ô 9, thắng; CẬP-NHẬT-GIÁ-TRỊ$(\tilde s_1,0)$: mục tiêu $0$, sai số $-0{,}5$, $V(\tilde s_1)=0{,}25$.
    - Ván 2: chọn ở $p$ ($0{,}25;0{,}5;0{,}5;0{,}5$ → ô 4); O đánh ô 1, được $q$; chọn ở $q$ (thế cờ sau ô 6 là X thắng, $V=1$; sau ô 9 là $0{,}5$ → ô 6); CẬP-NHẬT-GIÁ-TRỊ$(\tilde s_4,1)$: sai số $0{,}5$, $V(\tilde s_4)=0{,}75$; ván dừng.
    - Bảng $V$ sau mỗi ván cho bốn thế cờ $\tilde s_a$ và mọi thế cờ khác đã gặp.
11. Bài tập 01.8 (ván thứ ba, luôn tham lam, bảng $V$ sau hai ván): X chọn ô 4 ($0{,}75$); với từng nước trả lời của O (ô 1, 6, 9) tính dãy nước tham lam tiếp theo, cặp được cập nhật và giá trị mới; đã thử nhánh O 9: $V(\tilde s_4)=0{,}75+0{,}5(0-0{,}75)=0{,}375$, ván thứ tư chọn ô 6 (hòa $0{,}5$ giữa ô 6 và ô 9, phá hòa). Câu lan ngược: các ván bắt đầu từ $\tilde s_0$ (X ở 3, 5; O ở 2, 7; đến phiên O), O cố định đánh ô 8 để được $p$; tính $V(\tilde s_0)$ sau ván thứ hai và thứ ba (bản nháp người lập kế hoạch: giữ $0{,}5$ ở ván thứ nhất vì $V(\tilde s_1)$ mới được cập nhật sau khi $V(\tilde s_0)$ đã dời về $0{,}5$; vai số liệu chốt thứ tự cập nhật và con số, dự kiến $0{,}625$ ở một ván sau).
12. Mạch 6, ε-tham lam với $\varepsilon=0{,}2$ chọn đều trên mọi nước hợp lệ (Sutton và Barto §2.2): ở $p$ sau hai ván, xác suất chọn ô 4 là $1-\varepsilon+\varepsilon/4=0{,}85$, mỗi ô 1, 6, 9 là $\varepsilon/4=0{,}05$; số lần chọn trung bình tới lần đầu thử ô 9 là $1/0{,}05=20$ (phân phối hình học, giả thiết nước tham lam vẫn là ô 4). Ván thăm dò X 9, O 1, X 6: nước 9 là thăm dò, không có thế cờ trước để bỏ qua; nước 6 tham lam (thắng), CẬP-NHẬT-GIÁ-TRỊ$(\tilde s_9,1)$: $V(\tilde s_9)=0{,}75$, bằng $V(\tilde s_4)$, phá hòa vẫn chọn ô 4; một ván thăm dò thắng nữa cho $0{,}875$ và nước tham lam đổi sang ô 9. Nếu dùng biến thể của §1.5 (nước thăm dò chọn đều trong các nước còn lại), ghi thêm xác suất $0{,}8$ và $0{,}2/3$ cho phần so sánh ở ghi chú.
13. Bài tập 01.9 và bài tập tổng hợp của mạch 6: một ván từ $\tilde s_0$ có nước thăm dò ở giữa ván (vai số liệu chọn dãy O cố định); liệt kê cặp nào được cập nhật, cặp nào bị bỏ qua vì nước thăm dò, giá trị mới.
14. Chi phí (mạch 5): số thế cờ xét ở mỗi nước của hai ván ($4$, rồi $2$), số cập nhật mỗi ván.

Mọi số dùng dấu phẩy thập phân trong chữ (VP-RL-6); trong mã giữ dấu chấm. Ghi chú được dùng thêm hai ví dụ robot (mục trên); trang chiếu chỉ một câu kết quả của chúng.

## 4. Kế hoạch cắt chữ (GC-RL-4, GC30, GC-RL-21)

Số đo hiện có bằng `count_note_words.py` (cột `prose`, theo mục `##`/`###`): tổng **17 435**. Đích: phần chính **≈ 12 900** (nhắm 9 500–13 000, trần 16 000); vùng `## Đọc thêm: …` có `<!-- note-collapsed -->` **≈ 3 300** (≤ 4 000); mã `python fold` không tính. Số đo ghi ba phần trong `review-log.md`.

Bảng theo mục mới (số đích gồm cả bài tập trong mục và khối câu hỏi tự kiểm tra ≈ 100 từ mỗi mục; khối mã không tính):

| Mục mới | Lấy từ mục cũ (từ `prose` hiện có) | Từ đích | Giữ, viết lại, bỏ, chuyển Đọc thêm |
|---|---|---:|---|
| Đoạn dẫn, Mục tiêu, Kiến thức tiên quyết, Bảng ký hiệu | 111 + 227 + 187 + 450 = 975 | 870 | đoạn dẫn viết lại theo câu hỏi trung tâm; sáu mục tiêu mới; tiên quyết giữ ba mục, thêm "**Câu hỏi ôn nhanh.**" có lời giải gập (GC-RL-1), câu quy ước số hiệu rút một dòng; bảng ký hiệu ≤ 15 dòng (GC-RL-6): bỏ $N(a)$, $\pi_1$ (sang Đọc thêm), giữ $\bar r(a)$, thêm $\tilde s$, $V$, $\alpha$, $\varepsilon$ |
| §1 Bài toán quyết định tuần tự | mở §1 và §1.4 cũ: 470 + 716 = 1 186 | 1 300 | ví dụ $p$ (≈ 400) và ứng dụng (≈ 350) viết mới; Nhận xét 01.4 cũ viết lại trên cây trò chơi (≈ 450); danh sách bốn điều kiện của học có giám sát chuyển §2.3; hình `control-learning.svg` và đoạn đọc hình bỏ |
| §2 Tác tử, môi trường và tín hiệu học | §1.1–1.3 cũ 1 317; §2 cũ 1 233 | 1 700 | Ví dụ 01.1 cũ (robot) rút còn bảng và một đoạn; Định nghĩa 01.1, 01.2, 01.5, Nhận xét 01.3, 01.6 giữ, ví dụ minh họa đổi sang ván cờ; Ví dụ 01.2 cũ (đổi thứ tự mẫu) bỏ, một câu; câu "Một cách trực quan" lặp bỏ (VP19); Bài tập 01.1, 01.2 giữ |
| §3 Phần thưởng và lợi tức | §3 cũ 1 962; §5.1 cũ 596 | 1 600 | Ví dụ 01.3 cũ thay bằng hai ván cờ; bỏ nhãn "Điều kiện áp dụng."; Ví dụ 01.4 giữ; Ví dụ 01.5 cũ (bình hoa) bỏ, một câu; Ví dụ 01.5 mới ngắn; Định nghĩa Tic-tac-toe bỏ đoạn bốn điều đọc từ hình (đã ở §1.1); Bài tập 01.3, 01.4 giữ |
| §4 Chính sách, hàm giá trị và mô hình | §4.1–4.3 cũ 2 649; §5.2–5.4 cũ 3 123 | 2 000 | đoạn Bayes và ví dụ lịch sử có hành động $\pi$ không chọn (≈ 420), chứng minh Nhận xét 01.19 cũ và ba trường hợp vi phạm (≈ 480), chứng minh bốn bước của Mệnh đề 01.20 cũ (≈ 550) sang Đọc thêm; bảng chín dòng thành bảng mười hai dòng của $p$; "mỗi giả thiết có vai trò riêng" rút một câu; ví dụ mô hình đổi sang đối thủ; "Trong thực hành" cũ dòng 1036 bỏ (thay bằng §5); Bài tập 01.5, 01.6 giữ, 01.7 làm lại trên $p$ |
| §5 Học giá trị thế cờ bằng sai phân thời gian | — | 1 500 | viết mới; Bài tập 01.8 mới |
| §6 Thăm dò bằng nước ε-tham lam | §4.4 cũ 1 057 | 1 200 | Định nghĩa 01.16, Nhận xét 01.17 cũ viết lại trên bảng $V$ (≈ 400); Ví dụ 01.9, Bài tập 01.6 cũ (hai chế độ hút) sang Đọc thêm (≈ 650); §6.1, §6.3 viết mới; Bài tập 01.9 mới |
| Tình huống áp dụng và ứng dụng | 1 076 | 800 | Tình huống 01.1 cũ (robot $w(k,m)$) sang Đọc thêm; Tình huống 01.1 mới (TD-Gammon) ≈ 350; Tình huống 01.2 giữ, rút ≈ 450; "Liên hệ với các bài sau" bỏ (không danh sách chỉ đường), một câu sang Bài 02 trong Tóm tắt |
| Tóm tắt chương | 768 | 500 | 5–8 gạch đầu dòng có công thức và số hiệu (GC-RL-3); bỏ "Giả thiết hay bị bỏ quên" (ý chuyển vào câu hỏi ôn cuối chương); câu hỏi ôn cuối chương có lời giải gập |
| Bài tập củng cố | 902 | 700 | 01.10 (AlphaGo), 01.11 (hai góc nhìn, mã hóa lại), 01.12 (sửa mô tả tay robot) |
| Hướng dẫn đọc thêm và tài liệu tham khảo | 280 | 300 | thêm nguồn ứng dụng; Đọc thêm cũ (94) vào vùng thu gọn |
| **Tổng phần chính** | **17 435** | **≈ 12 470** | trong khoảng nhắm 9 500–13 000 |

**Vùng `<!-- note-collapsed -->` `## Đọc thêm: Giá trị trên lịch sử, đánh giá chính sách khi biết mô hình và bài toán chọn lặp lại một bước`** (đặt sau `## 6.`, trước `## Tình huống áp dụng và ứng dụng`, như ds-foundation): chứng minh Nhận xét 01.14 và ba trường hợp vi phạm (≈ 600); Nhận xét 01.24 về trạng thái ẩn và công thức Bayes (≈ 350); phân tích một bước dạng lịch sử và chứng minh bốn bước (≈ 700); Ví dụ 01.14 đánh giá chính sách chọn đều của robot $w(k,m)$, nối sang Bài 04 (≈ 650); Nhận xét 01.25 nước tham lam không bảo đảm tối ưu, sửa "với $0\le\gamma<1$ hoặc khi mọi lượt kết thúc" (≈ 120); bài toán chọn lặp lại một bước với Ví dụ 01.15 hai chế độ hút (≈ 650); tác tử nhiều nhiệm vụ và mô hình thế giới (≈ 100). Tổng ≈ 3 200. Không đặt vào vùng này điều mạch chính cần (GC-RL-21): phát biểu Nhận xét 01.14 và Định nghĩa 01.13 trên lịch sử ở phần chính.

Nếu phần chính vượt 13 000 sau bản nháp, cắt theo thứ tự: Ví dụ 01.4 (robot có chi phí) rút còn bảng; Bài tập 01.4 chuyển Đọc thêm; Tình huống 01.2 rút còn hai lịch sử và kết luận.

## 5. Bảng thuật ngữ Việt–Anh (VP-RL-3, VP-RL-11, VP2)

Quy tắc: tên tiếng Việt trước, tiếng Anh trong ngoặc một lần ở lần dùng đầu trong ghi chú và một lần trên deck (trang đầu dùng, hoặc ghi chú diễn giả nếu trang quá trần); sau đó chỉ tiếng Việt. Tên riêng của hệ thống (TD-Gammon, DQN, AlphaGo, AlphaGo Zero, InstructGPT, PPO) giữ nguyên.

| Tiếng Việt | Tiếng Anh | Ghi chú |
|---|---|---|
| Học tăng cường | reinforcement learning | không viết tắt RL trong văn bản sinh viên |
| bài toán quyết định tuần tự | sequential decision problem | câu hỏi trung tâm |
| tác tử | agent | VP-RL-3 |
| môi trường | environment | |
| vòng tương tác tác tử–môi trường | agent–environment interaction loop | |
| trạng thái; quan sát; lịch sử | state; observation; history | |
| trạng thái ẩn; quan sát đầy đủ | hidden state; fully observable | trạng thái ẩn chỉ ở §2.2 và Đọc thêm |
| hành động; nước đi | action; move | "nước đi" là hành động trong trò chơi |
| phần thưởng; tín hiệu phần thưởng | reward; reward signal | VP-RL-3 |
| phần thưởng trễ | delayed reward | |
| lượt; thời điểm kết thúc; trạng thái kết thúc | episode; terminal time; terminal state | VP-RL-3 |
| lợi tức | return | VP-RL-3 |
| giả thuyết phần thưởng | reward hypothesis | |
| học có giám sát; học không giám sát; nhãn | supervised learning; unsupervised learning; label | |
| chính sách (tất định, ngẫu nhiên) | policy (deterministic, stochastic) | |
| hàm giá trị; giá trị của trạng thái | value function; state value | $v_\pi$ là giá trị thật, $V$ là bảng ước lượng (VP-RL-5) |
| phân tích một bước | one-step analysis | tên của học phần cho Mệnh đề 01.16 |
| kỳ vọng toàn phần | law of total expectation | trong chứng minh |
| mô hình (của môi trường, của đối thủ) | model | |
| lập kế hoạch | planning | |
| có mô hình; phi mô hình | model-based; model-free | |
| cây trò chơi | game tree | đề nghị chờ G01 của tác giả |
| minimax | minimax | giữ tiếng Anh: tên phương pháp, không có tên tiếng Việt thông dụng; chỉ một câu ở §1.2 (Sutton và Barto §1.5 tr. in 8) |
| trạng thái sau nước đi; thế cờ sau nước đi | afterstate | "trạng thái sau nước đi (afterstate)" như Bài 06 (§6.8 của Sutton và Barto); trong Tic-tac-toe viết "thế cờ sau nước đi" |
| sai phân thời gian | temporal difference, TD | VP-RL-10, VP-RL-11; lần đầu "sai phân thời gian (temporal difference, TD)"; sau đó được viết "TD" trong tên phương pháp |
| sai số sai phân thời gian | TD error | $\delta$; chỉ trong listing và chạy tay |
| bước học | step size | $\alpha$, như Bài 05–06 |
| tham lam; nước tham lam | greedy; greedy move | |
| quy tắc phá hòa | tie-breaking rule | VP-RL-3 |
| khai thác; thăm dò; nước thăm dò | exploitation; exploration; exploratory move | |
| ε-tham lam | ε-greedy | như Bài 06 |
| bài toán chọn lặp lại một bước | multi-armed bandit | như `exercises.md` hiện có và Bài 11 |
| tự chơi | self-play | Bài tập 01.15 |
| đối xứng | symmetry | Bài tập 01.16 |
| mạng nơ-ron; mạng chính sách; mạng giá trị | neural network; policy network; value network | chỉ ở ứng dụng |
| tìm kiếm cây Monte Carlo | Monte Carlo tree search, MCTS | giữ "Monte Carlo", "MCTS" (VP-RL-11); chỉ một dòng về AlphaGo |
| mô hình phần thưởng | reward model | InstructGPT |
| Học tăng cường từ phản hồi của con người | reinforcement learning from human feedback, RLHF | chỉ ở ứng dụng; không dùng chữ viết tắt sau lần đầu |
| tinh chỉnh có giám sát | supervised fine-tuning | InstructGPT |
| quá trình quyết định Markov | Markov decision process, MDP | chỉ ở câu kết chương sang Bài 02 |

Từ giữ tiếng Anh trong bài và lý do: TD, MCTS, Monte Carlo, DQN, PPO, MDP (danh sách VP-RL-11); minimax (tên phương pháp, chưa có tên Việt thông dụng; đề nghị bổ sung VP-RL-11, mục 8); TD-Gammon, AlphaGo, AlphaGo Zero, AlphaZero, InstructGPT, Atari (tên riêng). Không dùng: "reward shaping", "bandit" đứng một mình, "afterstate" không có tên Việt, "agent" trên mặt trang.

## 6. Bảng đổi số hiệu và các chỗ phải sửa ở bài khác (G6)

### 6.1 Một bộ đếm chung (Định nghĩa, Mệnh đề, Nhận xét, Thuật toán)

| Số mới | Khối (mục mới) | Số cũ | Ghi chú |
|---|---|---|---|
| Nhận xét 01.1 | Giới hạn của tìm kiếm với mô hình cố định (§1.2) | Nhận xét 01.4 | viết lại trên cây trò chơi; "cây trò chơi" định nghĩa in đậm trong đoạn, không đánh số |
| Định nghĩa 01.2 | Tác tử, môi trường, vòng tương tác (§2.1) | Định nghĩa 01.1 | |
| Định nghĩa 01.3 | Trạng thái, quan sát, lịch sử (§2.2) | Định nghĩa 01.2 | |
| Nhận xét 01.4 | Trạng thái khác quan sát (§2.2) | Nhận xét 01.3 | |
| Định nghĩa 01.5 | Ba dạng tín hiệu học (§2.3) | Định nghĩa 01.5 | giữ số |
| Nhận xét 01.6 | Bốn khác biệt (§2.3) | Nhận xét 01.6 | giữ số |
| Định nghĩa 01.7 | Phần thưởng, lượt, kết thúc (§3.1) | Định nghĩa 01.7 | giữ số |
| Định nghĩa 01.8 | Lợi tức (§3.1) | Định nghĩa 01.8 | giữ số |
| Mệnh đề 01.9 | Hệ thức đệ quy của lợi tức (§3.2) | Mệnh đề 01.9 | giữ số, bỏ "Điều kiện áp dụng." |
| Nhận xét 01.10 | Giả thuyết phần thưởng (§3.3) | Nhận xét 01.10 | giữ số |
| Định nghĩa 01.11 | Bài toán Tic-tac-toe (§3.4) | Định nghĩa 01.18 | GC-RL-14; phần thưởng thua $0$ |
| Định nghĩa 01.12 | Chính sách (§4.1) | Định nghĩa 01.11 | |
| Định nghĩa 01.13 | Hàm giá trị trên lịch sử (§4.2) | Định nghĩa 01.12 | |
| Nhận xét 01.14 | Giá trị trên thế cờ khi quan sát đầy đủ (§4.2) | Nhận xét 01.19 | chứng minh ở Đọc thêm |
| Nhận xét 01.15 | Hai nhầm lẫn về giá trị (§4.2) | Nhận xét 01.13 | |
| Mệnh đề 01.16 | Phân tích một bước (§4.3) | Mệnh đề 01.20 | dạng thế cờ; dạng lịch sử ở Đọc thêm |
| Định nghĩa 01.17 | Nước tham lam theo một hàm giá trị (§4.3) | Định nghĩa 01.21 | |
| Định nghĩa 01.18 | Mô hình, lập kế hoạch, có mô hình, phi mô hình (§4.4) | Định nghĩa 01.14 | |
| Nhận xét 01.19 | Mô hình khác môi trường; giá trị phụ thuộc chính sách và cần mô hình (§4.4) | Nhận xét 01.15 + một phần Nhận xét 01.22 | |
| Thuật toán 01.20 | Học giá trị thế cờ bằng sai phân thời gian (§5.2) | mới | |
| Định nghĩa 01.21 | Khai thác và thăm dò; bài toán chọn lặp lại một bước (§6.2) | Định nghĩa 01.16 | Bài 11 dẫn |
| Nhận xét 01.22 | Về thăm dò và khai thác (§6.2) | Nhận xét 01.17 | |
| Thuật toán 01.23 | Học giá trị thế cờ với nước ε-tham lam (§6.3) | mới | |
| Nhận xét 01.24 | Trạng thái ẩn và công thức Bayes (Đọc thêm) | đoạn trong §4.2 cũ | |
| Nhận xét 01.25 | Nước tham lam một bước không bảo đảm tối ưu (Đọc thêm) | phần còn lại của Nhận xét 01.22 | sửa "hoặc khi mọi lượt kết thúc" |

Chứng minh của Nhận xét 01.14 và của Mệnh đề 01.16 dạng lịch sử là khối `proof` trong Đọc thêm, không có số riêng.

**Công thức đánh số:** (3.1) $G_t=\sum_{k=t+1}^{T}R_k$; (3.2) $G_t=R_{t+1}+G_{t+1}$ (giữ như cũ); (4.1) phân tích một bước cho một nước, (4.2) giá trị bằng trung bình theo chính sách (thay (5.1), (5.2) cũ); (5.1) phép cập nhật $V(\tilde s)\leftarrow V(\tilde s)+\alpha[V(\tilde s')-V(\tilde s)]$ (mới; (5.3) cũ bỏ).

### 6.2 Ví dụ (bộ đếm riêng)

| Số mới | Nội dung | Số cũ |
|---|---|---|
| Ví dụ 01.1 | Thế cờ $p$ và bốn nước | mới |
| Ví dụ 01.2 | Robot dọn dãy bốn ô: quan sát khác trạng thái | Ví dụ 01.1 (rút gọn) |
| Ví dụ 01.3 | Phần thưởng và lợi tức của hai ván từ $p$ | mới (thay Ví dụ 01.3 cũ) |
| Ví dụ 01.4 | Lợi tức khi có chi phí di chuyển | Ví dụ 01.4 |
| Ví dụ 01.5 | Hai cách mã hóa kết quả ván | mới (Ví dụ 01.5 cũ bỏ) |
| Ví dụ 01.6 | Hai việc trên thế cờ $q$ | Ví dụ 01.6 (đổi thế cờ) |
| Ví dụ 01.7 | Giá trị của $q$ dưới hai chính sách | Ví dụ 01.7 (đổi thế cờ, phần thưởng) |
| Ví dụ 01.8 | Phân tích một bước ở $p$ | Ví dụ 01.10 |
| Ví dụ 01.9 | Mô hình sai của đối thủ | mới (thay Ví dụ 01.8 cũ) |
| Ví dụ 01.10 | Cập nhật sau ván thua | mới |
| Ví dụ 01.11 | Chạy tay ván thứ hai | mới |
| Ví dụ 01.12 | Bảng $V$ sau hai ván và giới hạn của nước luôn tham lam | mới |
| Ví dụ 01.13 | Một nước ε-tham lam ở $p$ và ván thăm dò | mới |
| Ví dụ 01.14 | Đánh giá chính sách chọn đều của robot (Đọc thêm) | Tình huống 01.1 |
| Ví dụ 01.15 | Hai chế độ hút (Đọc thêm) | Ví dụ 01.9 |

Ví dụ 01.2 cũ (đổi thứ tự mẫu) và Ví dụ 01.8 cũ (mô hình M1, M2) bỏ; Ví dụ 01.5 cũ (bình hoa) còn một câu trong Nhận xét 01.10.

### 6.3 Tình huống và Bài tập

| Số mới | Nội dung | Số cũ |
|---|---|---|
| Tình huống 01.1 | TD-Gammon: bảng thay bằng mạng nơ-ron | mới |
| Tình huống 01.2 | Giá trị theo quan sát khi quan sát không đủ (giả thiết bị vi phạm thật) | Tình huống 01.2 (giữ số, Bài 02 dẫn) |
| Bài tập 01.1 | Trạng thái và quan sát của robot | 01.1 |
| Bài tập 01.2 | Nhận diện tín hiệu học | 01.2 |
| Bài tập 01.3 | Lợi tức khi có ghế | 01.3 |
| Bài tập 01.4 | Lợi tức tích lũy và chi phí | 01.4 |
| Bài tập 01.5 | Giá trị dưới chính sách ngẫu nhiên | 01.5 |
| Bài tập 01.6 | Thế cờ $u$ với ô 2, 6, 8 trống (đổi phần thưởng thua thành $0$) | 01.7 |
| Bài tập 01.7 | Nước tham lam theo một chính sách khác, trên $p$ | 01.8 (làm lại) |
| Bài tập 01.8 | Ván thứ ba và lan ngược giá trị | mới |
| Bài tập 01.9 | Nước thăm dò và các cặp được cập nhật | mới |
| Bài tập 01.10 | Ba thành phần của AlphaGo (củng cố) | 01.9 |
| Bài tập 01.11 | Lợi tức từ hai góc nhìn (củng cố; mã hóa $1,0,0$) | 01.10 |
| Bài tập 01.12 | Tay robot xoay khối Rubik (củng cố; sửa mô tả theo trang nguồn 13) | 01.11 |
| `exercises.md` 01.13–01.19 | mục 7 | 01.12–01.16 |

Bài tập 01.6 cũ (chọn chế độ hút) bỏ; dữ liệu của nó còn trong Ví dụ 01.15 (Đọc thêm).

### 6.4 Các chỗ ở bài khác dẫn số hiệu Bài 01 (sửa ở G6)

Tìm bằng `grep -rnE "(Định nghĩa|Mệnh đề|Nhận xét|Ví dụ|Bài tập|Tình huống)s? 01\.[0-9]+"` trên `materials/`, `lecture-*.html` (kể cả `.ipynb`; không có kết quả trong sổ thực hành) ngày 2026-12-23. Tổng 50 chỗ ở 5 tệp; Bài 03–10, 12, 13 không dẫn số hiệu Bài 01.

| Tệp | Dòng | Số cũ → số mới |
|---|---|---|
| `materials/lec-02/lecture-note.md` | 22 | Đ 01.1 → Đ 01.2 |
| | 23 | Đ 01.2 → Đ 01.3; NX 01.3 → NX 01.4 |
| | 24 | Đ 01.5, NX 01.6 giữ |
| | 25 | Đ 01.7, 01.8, MĐ 01.9, NX 01.10 giữ |
| | 26 | Đ 01.11 → 01.12; Đ 01.12 → 01.13; NX 01.19 → 01.14 (hai chỗ) |
| | 27 | Đ 01.14 → 01.18; NX 01.15 → 01.19 |
| | 73 | Đ 01.11 → 01.12; Đ 01.12 → 01.13 |
| | 106, 125, 1130, 1258 | Đ 01.1 → Đ 01.2 |
| | 133 | Đ 01.7 giữ |
| | 139 | Đ 01.5 giữ |
| | 153, 757 | NX 01.10 giữ |
| | 187, 221, 272, 320 | Đ 01.2 → Đ 01.3 |
| | 268 | Đ 01.2 → 01.3; Đ 01.7 giữ |
| | 460 | Đ 01.2 → 01.3; Đ 01.11 → 01.12 |
| | 682 | Đ 01.8 giữ |
| | 736 | MĐ 01.9 giữ |
| | 792 | Đ 01.12 → 01.13 |
| | 794 | NX 01.19 → 01.14 |
| | 852 | Đ 01.14 → 01.18 |
| | 1174 | Tình huống 01.2 giữ |
| `materials/lec-02/exercises.md` | 64, 75 | Đ 01.1 → Đ 01.2 |
| `lecture-02-giao-dien-tac-tu-moi-truong.html` | 30, 86 | Đ 01.1 → Đ 01.2 |
| | 129 | Đ 01.5 giữ |
| | 138, 145 | NX 01.10 giữ |
| | 168 | Đ 01.2 → Đ 01.3 |
| `materials/lec-11/lecture-note.md` | 20 | Đ 01.14 → 01.18; Đ 01.16 → 01.21 |
| | 489 | Đ 01.14 → 01.18 |
| | 771 | Đ 01.16 → 01.21 (nghĩa "bài toán chọn lặp lại một bước" được giữ trong Định nghĩa 01.21) |
| `lecture-11-lap-ke-hoach-dua-tren-mo-hinh.html` | 77 | Đ 01.14 → 01.18 |
| | 454 | Đ 01.16 → 01.21 |

Ngoài số hiệu, G6 kiểm thêm: Bài 02 dùng ví dụ robot dọn dãy bốn ô và Tình huống 01.2 của Bài 01 (còn trong ghi chú mới); deck Bài 02 nhắc "(Bài 01)" 22 lần, ghi chú Bài 02 bảy lần, theo nội dung không theo số, nên chỉ cần đọc lại; Tic-tac-toe chỉ được nhắc ở ghi chú Bài 02 dòng 26 và 794 (ba điều kiện của Nhận xét 01.19 cũ, không dùng phần thưởng $-1$), các bài khác không nhắc; `exercises.md` Bài 01 (bảng mạch, liên kết `#/N/1`, số bài tập, dẫn Định nghĩa 01.16, 01.18, Nhận xét 01.17, 01.19, 01.22, Ví dụ 01.9, 01.10, "Mục 4.4") được làm lại ở G5, không phải G6. Số dòng trên là của ngày 2026-12-23; người sửa ở G6 tìm lại bằng lệnh trên vì dòng có thể đã dịch.

## 7. Bài tập từ giáo trình chuẩn cho `exercises.md` và trang "Bài tập: …" (BT-RL-1)

Nguồn: Sutton và Barto (2018), số trang in (trang PDF trừ 22). Các bài 3.1, 3.2 (tr. in 51) chưa bài nào dùng nhưng cần khái niệm quá trình quyết định Markov, nên để cho Bài 02 (mục 8). Bài 2.4, 2.7–2.9 của Chương 2 đã thuộc Bài 06–07; không dùng lại.

| Số mới | Bài giáo trình | Trang in | Mạch | Giữ hay đổi so với `exercises.md` hiện có | Trang "Bài tập: …" |
|---|---|---:|---|---|---|
| 01.13 | Bài tập 2.1 (xác suất chọn hành động tham lam khi $\varepsilon=0{,}5$, hai hành động) | 28 | 6 | giữ (01.12 cũ) | không |
| 01.14 | Bài tập 2.2 (nhận ra bước thăm dò trong một dãy lựa chọn, bốn hành động) | 30 | 6 | giữ (01.13 cũ) | không |
| 01.15 | Bài tập 1.1 (tự chơi) | 12 | 5 | giữ (01.14 cũ); câu (a) về tác tử và môi trường của mỗi bên phục vụ mục tiêu 1 | cuối mạch 5 |
| 01.16 | Bài tập 1.2 (đối xứng) | 12 | 5 | giữ (01.15 cũ); áp đề nghị chờ của tác giả: bỏ câu "$w$ xảy ra được với xác suất dương" | không |
| 01.17 | Bài tập 1.3 (người chơi luôn tham lam) | 12–13 | 6 | giữ (01.16 cũ); lời giải dẫn về Ví dụ 01.12 (bảng sau hai ván) | cuối mạch 6 |
| 01.18 | Bài tập 1.4 (học cả từ nước thăm dò: hai bộ xác suất) | 13 | 6 | thêm (báo cáo nguồn mục 5); lời giải: không cập nhật sau nước thăm dò cho xác suất thắng khi X chơi tối ưu từ đó; cập nhật cả sau nước thăm dò cho xác suất thắng khi X tiếp tục chơi ε-tham lam; trên thế cờ $p$ minh họa bằng $V(\tilde s_4)$ | không |
| 01.19 | Bài tập 1.5 (các cách cải tiến khác) | 13 | 7 | thêm, mức vận dụng, lời giải mở có ít nhất ba hướng đã có trong bài (đối xứng, mô hình đối thủ, bước học giảm dần) | không |

Sửa chung ở G5: viết lại "Hướng dẫn và ký hiệu" theo quy ước Hình 1.1 (cặp hai thế cờ liên tiếp ngay sau nước của X; nước thăm dò không tạo cập nhật cho thế cờ trước nó), thay câu "sau mỗi nước tham lam từ $s$ tới $s'$" (lệch Hình 1.1, báo cáo nguồn mục 5); giữ định nghĩa bài toán chọn lặp lại một bước và nước ε-tham lam chọn đều trên mọi hành động (khớp Định nghĩa 01.21, Thuật toán 01.23); đổi bảng `Mạch | Mở phần | Bài tập` theo bảy mạch mới với tên mạch 1 "Mở đầu" và mạch 7 "Tổng kết" (GC-RL-14, GC-RL-15), liên kết `#/N/1` theo deck mới; câu mở đổi "mười một bài tập" thành "mười hai bài tập" và "năm bài" thành "bảy bài".

Trang "Bài tập: …" (NT-RL-14 bước 10, chỉ cho mạch thuật toán): mạch 5 nêu đề `exercises.md` 01.15, mạch 6 nêu đề `exercises.md` 01.17, lời giải ở `exercises.md`, không trên mặt trang; bài tập tổng hợp của mạch 6 có "Lời giải:" trên mặt trang (TB32). Mạch khái niệm 2–4 chỉ có trang "Câu hỏi:" (TB22), không có trang "Bài tập: …". Trang "Bài tập về nhà" ở mạch 7 xếp mỗi bài vào mạch cung cấp kiến thức cuối cùng nó cần: mạch 5: 01.15, 01.16; mạch 6: 01.13, 01.14, 01.17, 01.18; mạch 7: 01.19.

## 8. Rủi ro và quyết định cần điều phối viên chốt

Mỗi mục một khuyến nghị (KN).

1. **Hai đối tượng ví dụ (TB25).** Deck và mạch chính dùng một đối tượng là ván Tic-tac-toe từ $p$. Ghi chú giữ robot dọn dãy bốn ô cho hai ý Tic-tac-toe không cho: quan sát khác trạng thái (Bài 02 và Tình huống 01.2 dựa vào) và lợi tức có chi phí theo bước. Cách nối: robot xuất hiện ngay trong mục của khái niệm tương ứng (§2.2, §3.2) với một câu "ở Tic-tac-toe X thấy cả bàn cờ; robot chỉ thấy ô đang đứng", và trên deck chỉ là một dòng kết quả ở hai trang. Báo cáo nguồn đề xuất robot mở bài; phương án đó làm đối tượng của mạch 1 khác đối tượng của thuật toán. **KN:** Tic-tac-toe là ví dụ chung duy nhất của deck; robot chỉ ở ghi chú như trên; không dùng phương án bốc que.
2. **Quy ước phần thưởng.** Ghi chú cũ dùng $+1/-1$ (deck nguồn tr. 29), `exercises.md` và Sutton và Barto dùng xác suất thắng ($1$ thắng, $0$ hòa hoặc thua). Thuật toán chính khởi tạo $0{,}5$ và cập nhật về $0$ hay $1$, chỉ có nghĩa xác suất với quy ước $1,0,0$. **KN:** dùng $1,0,0$ trong toàn bài; $+1/0/-1$ chỉ xuất hiện ở Ví dụ 01.5 để minh họa giả thuyết phần thưởng.
3. **Cặp được cập nhật và cập nhật khi ván kết thúc sau nước của O.** Sutton và Barto (Hình 1.1, tr. in 10) cập nhật giữa hai trạng thái sau nước đi liên tiếp, nhưng câu chữ trên tr. in 9 nói "state before the greedy move" và không nói gì về ván kết thúc sau nước của O. **KN:** theo Hình 1.1 (thế cờ ngay sau nước của X); khi O kết thúc ván, mục tiêu là giá trị của trạng thái kết thúc ($0$); ghi rõ là quy ước của học phần, không gán cho nguồn.
4. **Biến thể ε-tham lam.** §1.5 chọn nước thăm dò ngẫu nhiên trong các nước còn lại; §2.2 và Bài 06 chọn đều trên mọi hành động. **KN:** chọn đều trên mọi hành động (khớp Bài 06 và `exercises.md` 01.13); một câu trong ghi chú nêu biến thể của §1.5 với các xác suất tương ứng.
5. **Thuật ngữ trạng thái sau nước đi.** Bài 06 đã dùng "trạng thái sau nước đi (afterstate)". **KN:** dùng đúng tên đó lần đầu ở §5.1, sau đó "thế cờ sau nước đi" trong Tic-tac-toe; ký hiệu $\tilde s$.
6. **GC-RL-14 khi đổi bố cục.** Quy định viết cho bố cục cũ (mục "Ví dụ: Tic-tac-toe", "Định nghĩa 01.18 (Bài toán Tic-tac-toe)"). Bố cục mới đặt ví dụ lên §1.1 và định nghĩa thành Định nghĩa 01.11 ở §3.4. **KN:** giữ đúng tên "Ví dụ: Tic-tac-toe" cho §1.1 và tên khối "Bài toán Tic-tac-toe", ghi ở `review-log.md` rằng số đổi theo bố cục mới; ghi chú bổ sung vào GC-RL-14 ở `NGUYEN-TAC-HOC-PHAN.md` mục 6 nếu điều phối viên thấy cần.
7. **Định nghĩa trên lịch sử ở phần chính.** Bài 02 dẫn Định nghĩa 01.12, 01.13 (cũ 01.11, 01.12) và tổng quát hóa Nhận xét 01.19 cũ; chuyển chúng vào Đọc thêm sẽ vi phạm GC-RL-21 cho Bài 02. **KN:** giữ phát biểu trên lịch sử ở phần chính (ngắn), chỉ chuyển chứng minh và ví dụ bỏ điều kiện vào Đọc thêm.
8. **Định nghĩa 01.16 cũ được Bài 11 dẫn theo nghĩa bài toán chọn lặp lại một bước.** **KN:** giữ mệnh đề đó trong Định nghĩa 01.21 ở phần chính (khoảng 100 từ), ví dụ hai chế độ hút sang Đọc thêm.
9. **Lỗi mô tả tay robot (Bài tập 01.11 cũ).** Ghi chú cũ nói "ba ngón"; trang nguồn 13 là bàn tay năm ngón xoay khối Rubik, và hệ thống này không kiểm được nguồn ngoài (báo cáo nguồn mục 3). **KN:** viết lại bài tập theo đúng hình trang nguồn 13, không nêu số liệu hiệu năng hay tên hệ thống; nếu người viết không mô tả được mà không cần nguồn ngoài, thay bằng bài tập về DQN trên Atari (đã kiểm, §16.5).
10. **Ba đề nghị chờ của tác giả** (2026-11-13: định nghĩa cây trò chơi; Nhận xét 01.22 cũ "hoặc khi mọi lượt kết thúc"; bỏ câu "$w$ xảy ra được với xác suất dương" ở `exercises.md` 01.15 cũ). Lượt dựng lại tự động hoàn toàn (quyết định của tác giả 2026-12-23). **KN:** áp cả ba, ghi ở `review-log.md` là đã áp theo quyết định tự động.
11. **Bốn hay ba thành phần.** Deck nguồn tr. 26 nêu ba (chính sách, giá trị, mô hình); Sutton và Barto §1.3 tr. in 6 nêu bốn (thêm tín hiệu phần thưởng). **KN:** ghi chú nêu bốn theo Sutton và Barto, deck giữ hình ba thành phần cộng phần thưởng ở vòng tương tác, ghi lệch trong `review-log.md`.
12. **AlphaGo không chỉ là Học tăng cường.** AlphaGo dùng cả học có giám sát từ ván của người và mô phỏng (rollout). **KN:** dòng ứng dụng nói "kết hợp học có giám sát, Học tăng cường và tìm kiếm cây"; AlphaGo Zero một dòng cho tự chơi.
13. **Số đếm $255\,168$ và $5\,478$.** Đếm từ bàn trống với X đi trước; thế cờ $p$ lại có O đi trước. **KN:** vai số liệu đếm cả hai trường hợp; trang và ghi chú nêu số theo đúng quy ước được dùng, kèm câu "tính bằng liệt kê"; không nêu nếu hai con số không ổn định qua hai cách đếm độc lập.
14. **Từ khóa "minimax" chưa có trong VP-RL-11.** **KN:** dùng một lần ở §1.2 với giải thích một câu; đề nghị thêm "minimax" vào danh sách giữ tiếng Anh của VP-RL-11 (ghi vào `NGUYEN-TAC-HOC-PHAN.md` mục 7 nếu điều phối viên đồng ý).
15. **Bài tập 3.1, 3.2 của Sutton và Barto.** Hai bài chưa ai dùng nhưng cần quá trình quyết định Markov. **KN:** để cho Bài 02, không đưa vào Bài 01.
16. **Ngân sách trang và từ.** Deck 65 trang (≤ 72), ghi chú phần chính ≈ 12 470 từ, Đọc thêm ≈ 3 200. Rủi ro: phần mới §5–§6 vượt dự kiến khi viết đủ listing, chạy tay và lời giải. **KN:** nếu bản nháp vượt 13 000, cắt theo thứ tự ở cuối mục 4; không thêm trang deck vượt 66 nếu không có lý do sư phạm ghi trong storyboard.
17. **Cắt sửa ở bài khác.** 50 chỗ dẫn số hiệu ở Bài 02 và Bài 11 (mục 6.4). Rủi ro: G6 sửa nhầm số giữ nguyên (01.5–01.10) hoặc dùng số dòng đã dịch. **KN:** G6 dùng bảng 6.1 như ánh xạ duy nhất và tìm lại bằng lệnh grep; sửa Bài 02 và Bài 11 trong hai commit riêng, sau khi Bài 01 đã được đẩy lên.
