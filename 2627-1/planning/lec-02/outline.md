# Dàn ý Bài 02: Giao diện tác tử–môi trường (dựng lại theo NT-RL-14, GC-RL-20)

Bản kế hoạch G1 của lượt dựng lại 2026-12-23 (`planning/quy-trinh-dung-bai.md` mục 3). Thay bản dàn ý cũ (deck 64 trang, 7 mạch, ví dụ mê cung $8\times8$); bản cũ còn trong lịch sử git. Căn cứ: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL-1–21, NT-RL-8, NT-RL-13–18, TB1–TB33, VP-RL-3, VP-RL-6, VP-RL-11, BT-RL-1), `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 3–4, báo cáo phân tích nguồn `scratchpad/lec02/phan-tich-nguon.md` (G1b), deck nguồn `RL-hk2-2025-2026/lecture2-3-MDPswithKeyConcepts.pptx` (58 trang; Bài 02 dùng trang 1–27 và 29, 36–40, 49, 51–53), Sutton và Barto (2018) Chương 3 §3.1–3.5 (tr. in 47–59) và §17.3–17.4 (tr. in 464–472), Russell và Norvig (2020) §17.1.1, §17.1.3, Szepesvári (2010) §2.2; ghi chú Bài 01 mới (commit 51a6056) cho mọi số hiệu Bài 01.

**Ranh giới Bài 02 / Bài 03 (điều phối viên chốt 2026-12-23).** Bài 02 có: quá trình quyết định Markov hữu hạn với hàm động lực $p(s',r\mid s,a)$; tính Markov; lợi tức chiết khấu, nhiệm vụ theo lượt và tiếp diễn; chính sách; cả $v_\pi$ lẫn $q_\pi$; thiết kế phần thưởng. Bài 03 mở bằng "Nhắc lại:" các mục này rồi vào phương trình Bellman (mục 8, rủi ro 2).

Mọi con số dưới đây là số dự kiến; vai số liệu tính lại bằng `scratchpad/lec02/so-lieu.py`, vai độ chính xác tính lại độc lập (NT-RL-16 giai đoạn 1). Số đánh dấu "(đã thử)" được người lập kế hoạch tính bằng phân số đúng trong `scratchpad/lec02/g1a/xe_dua.py` (giải hệ hai ẩn chỉ để kiểm, không đưa vào bài) và cần được kiểm lại.

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.1 Câu hỏi trung tâm (một ý)

**Một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định?**

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" đúng một câu trên (TB20); câu trả lời có điều kiện của từng mạch chỉ ở ghi chú diễn giả.
- Đoạn dẫn của ghi chú (GC16, GC-RL-1): câu hỏi trên, cùng năm đối tượng chính: mẫu chuyển và quỹ đạo; tính Markov và hàm động lực; lợi tức chiết khấu; chính sách với $v_\pi$, $q_\pi$; phần thưởng như đặc tả của mục tiêu.
- Luận điểm trang bìa (NT11, NT-RL-8, ≤ 22 âm tiết, chỉ từ sinh viên đã có sau Bài 01): "Trạng thái đủ thông tin và lợi tức hữu hạn cho mỗi chính sách một giá trị." (17 âm tiết). Phương án khác: "Mô tả đúng một tương tác để đánh giá được mỗi cách hành động." (14 âm tiết; không có ý phần thưởng). Điều kiện "phần thưởng đúng ý người thiết kế" đặt ở ghi chú diễn giả của bìa (mục 8, rủi ro 9).

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Ở Tic-tac-toe của Bài 01, thế cờ đủ để biết phân phối của nước kế tiếp và ván dừng sau tối đa năm nước của X; một chiếc xe đua có hai mức nhiệt Mát, Nóng, hai cách lái Chậm, Nhanh, và chạy mãi nếu không bị quá nhiệt.
2. Mỗi bước của xe là một mẫu chuyển gồm trạng thái, hành động, phần thưởng và trạng thái kế; nếu tác tử chỉ thấy đèn báo quá nhiệt thì xác suất đèn sáng ở bước sau là $0$ hay $\tfrac12$ tùy lịch sử, còn mức nhiệt thì đủ, và sáu dòng của hàm động lực $p(s',r\mid s,a)$ mô tả trọn môi trường.
3. Lái Chậm mãi cho tổng phần thưởng $1+1+\cdots$ không hữu hạn; chiết khấu với $\gamma=\tfrac12$ cho lợi tức $2$, và mỗi quỹ đạo có một lợi tức hữu hạn.
4. Dưới chính sách "Nhanh khi Mát, Chậm khi Nóng", kỳ vọng của lợi tức là $v_\pi(\mathrm M)=3{,}5$, $v_\pi(\mathrm N)=2{,}5$, lớn hơn giá trị $2$ của chính sách luôn Chậm ở cả hai trạng thái; giá trị hành động $q_\pi(\mathrm M,\mathrm{ch})=2{,}75<3{,}5=q_\pi(\mathrm M,\mathrm{nh})$ so sánh hai hành động ở trạng thái Mát.
5. Các con số này đo đúng mục tiêu chỉ khi phần thưởng đúng ý người thiết kế: trừ một chi phí lớn hơn $12{,}5$ ở mọi bước thì cố ý làm quá nhiệt trở nên tốt hơn, còn cộng $\gamma\Phi(s')-\Phi(s)$ vào mỗi phần thưởng thì mọi giá trị giảm đúng $\Phi(s)$ và thứ tự giữa các chính sách giữ nguyên.

### 1.3 Mục tiêu học tập

**Deck** (NT-RL-13: mở bằng "Sau bài này, sinh viên có thể:", định tính, mỗi dòng ≤ 12 âm tiết, trần 60 âm tiết; TB19: mỗi mạch nội dung một dòng; "Markov" tính 2 âm tiết):

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| 1 | Đặc tả một bài toán bằng mẫu chuyển. | 8 | 1, 2 | 02.1; 02.9 |
| 2 | Kiểm tra một biểu diễn có tính Markov. | 9 | 3 | 02.2, 02.3; 02.11 |
| 3 | Lập bảng hàm động lực của môi trường. | 8 | 3 | 02.4; 02.10, 02.12, 02.13 |
| 4 | Tính lợi tức chiết khấu của một quỹ đạo. | 9 | 4 | 02.5; 02.14, 02.15, 02.16, 02.17 |
| 5 | Tính giá trị trạng thái và hành động. | 8 | 5 | 02.6, 02.7; 02.18, 02.19 |
| 6 | Phát hiện phần thưởng lệch mục tiêu. | 8 | 6 | 02.8; 02.20, 02.21, 02.22 |

Tổng 50 âm tiết, cộng dòng mở 8 âm tiết: 58 ≤ 60. Số bài tập theo mục 7.

**Ghi chú** (danh sách đầy đủ, mỗi dòng động từ + đối tượng):

1. Đặc tả một bài toán ra quyết định bằng mẫu chuyển, quỹ đạo và ranh giới tác tử–môi trường; phân biệt trạng thái kết thúc với việc cắt lượt.
2. Kiểm tra một biểu diễn tính từ lịch sử có tính Markov hay không; giải thích vì sao lịch sử luôn có tính chất này và vì sao quan sát một phần có thể không.
3. Viết hàm động lực $p(s',r\mid s,a)$ của một quá trình quyết định Markov hữu hạn, suy ra $p(s'\mid s,a)$ và $r(s,a)$.
4. Tính lợi tức chiết khấu bằng hệ thức truy hồi; giải thích vai trò của $\gamma$ trong nhiệm vụ theo lượt và nhiệm vụ tiếp diễn.
5. Định nghĩa chính sách trên trạng thái, $v_\pi$ và $q_\pi$; tính chúng trên một môi trường nhỏ bằng tính tuyến tính của kỳ vọng; phân biệt dự đoán với điều khiển.
6. Phân tích một phần thưởng có làm lệch mục tiêu hay không: cộng hằng số, thưởng mục tiêu phụ, định hình theo thế năng.

## 2. Bố cục mạch (GC-RL-20, NT-RL-14 cho bài khái niệm)

Bài 02 là bài khái niệm, không có thuật toán chính (GC-RL-20): tính Markov đóng vai tính chất, thiết kế phần thưởng đóng vai ứng dụng. Mạch 1 theo bước 1–3 (bài toán, ví dụ, ứng dụng có nguồn) trong khung mở đầu NT11 và TB19; mạch 2–6 theo chu trình khái niệm TB27 (bài toán → trực quan trên ví dụ chung → định nghĩa → kết quả → ví dụ), mỗi mạch kết bằng một "Câu hỏi:" đặt sau ý chính cuối (bài học Bài 01); mạch 7 "Tổng kết" (TB32, NT-RL-9, GC-RL-15). Bảy mạch, ≤ 8 (NT-RL-15(a)). Thứ tự theo nhật ký trình tự mục 4: bài toán đặc tả tương tác (mạch 1–2) → tính Markov, lợi tức, hàm giá trị (mạch 3–5) → thiết kế phần thưởng (mạch 6).

**Sơ đồ neo** (TB2, NT-RL-14): bốn khối "Bài toán: mô tả một tương tác" → "Mẫu chuyển và tính Markov" → "Lợi tức và giá trị" → "Phần thưởng đúng ý". Vẽ ở trang "Nội dung", thu nhỏ trên trang tiêu đề mỗi mạch với khối của mạch được tô (mạch 2–3 tô khối 2, mạch 4–5 tô khối 3, mạch 6 tô khối 4), dùng lại ở "Tổng kết" chỉ ghi tên khối (TB32).

**Khung chung** (CLAUDE.md của học phần): bài toán trung tâm như 1.1; đối tượng chung: bước $t$, mẫu chuyển $(S_t,A_t,R_{t+1},S_{t+1})$, quỹ đạo, trạng thái kết thúc hấp thụ, biểu diễn $X_t=f(H_t)$, hàm động lực $p$, hệ số chiết khấu $\gamma$, lợi tức $G_t$, chính sách $\pi(a\mid s)$, $v_\pi$, $q_\pi$, thế năng $\Phi$; giả thiết: $\mathcal S$, $\mathcal A$, tập phần thưởng hữu hạn, luật của môi trường không đổi theo thời gian, $\lvert R\rvert\le R_{\max}$, $\gamma<1$ hoặc mọi lượt kết thúc chắc chắn; chuỗi định nghĩa → kết quả → phương pháp: mẫu chuyển → tính Markov (lịch sử luôn Markov) → hàm động lực, quá trình quyết định Markov hữu hạn → lợi tức chiết khấu (truy hồi, chặn) → chính sách, $v_\pi$, $q_\pi$ (tính bằng tính tuyến tính của kỳ vọng) → cộng hằng số và định hình theo thế năng; giới hạn: tính $v_\pi$ tổng quát cần phương trình Bellman (Bài 03), chọn chính sách tốt nhất là Bài 04, quan sát một phần chỉ nêu.

**Liên kết trên mỗi trang** (bài học Bài 01): mỗi trang nội dung có một câu nối ≤ 12 từ nêu kết quả được thừa hưởng và nhu cầu mới; storyboard ghi câu này cho từng trang.

### Mạch 1. Mở đầu (khung NT11; ghi chú `## 1. Bài toán đặc tả tương tác`)

- **Dòng dẫn:** không có trang tiêu đề mạch (mạch mở đầu).
- **Câu chuyện:** Bài 01 đã đánh giá nước đi ở Tic-tac-toe, nơi thế cờ cho đủ thông tin và mỗi ván dừng sau tối đa năm nước. Xe đua ba trạng thái phá cả hai điều đó khi người lái chỉ thấy đèn báo và xe có thể chạy mãi. Câu hỏi là phải mô tả tương tác thế nào để mỗi cách lái có một giá trị. Cùng câu hỏi xuất hiện khi đặc tả bài toán quản lý tồn kho và khi dựng một môi trường mô phỏng.
- **Trang (10):** bìa · Tiên quyết và quy ước · Mục tiêu học tập · Nội dung (bảy mạch, sơ đồ neo) · Vấn đề trung tâm · Bài toán: từ ván cờ đến xe đua (bảng hai cột Tic-tac-toe | xe đua theo ba tiêu chí: thấy gì, dừng khi nào, phần thưởng; không câu "Nhu cầu:") · Ví dụ: xe đua ba trạng thái (đồ thị chuyển, nhãn trên cạnh là xác suất và phần thưởng) · Ứng dụng: quản lý tồn kho (Szepesvári 2010 §2.2 Ví dụ 1: trạng thái tồn kho, hành động lượng đặt, phần thưởng doanh thu trừ chi phí) · Ứng dụng: giao diện môi trường mô phỏng (hàm bước trả quan sát, phần thưởng, cờ kết thúc, cờ cắt lượt; chỉ khi kiểm được, mục 8 rủi ro 11; nếu không, thay bằng khung hình Atari) · Câu hỏi: xe đua khác Tic-tac-toe ở điểm nào làm lợi tức của Bài 01 không dùng được (trắc nghiệm: quan sát / lượt có thể không kết thúc / phần thưởng âm; đáp án: lượt có thể không kết thúc). Ba trang chữ trước ví dụ đầu (tiên quyết, mục tiêu, vấn đề trung tâm; trang nội dung là hình), đúng TB19. Hiện dần được dùng (NT-RL-15(c)).
- **Câu nối vào (trang "Bài toán: từ ván cờ đến xe đua", ≤ 12 từ):** "Bài 01 đánh giá nước đi khi thấy cả bàn cờ." **Câu nối ra (trang cuối):** "Cần ghi từng bước tương tác của xe đua." Mỗi trang nội dung khác cũng có một câu nối ≤ 12 từ nêu kết quả thừa hưởng và nhu cầu mới; storyboard ghi từng câu (bài học Bài 01: người chấm trừ điểm vì thiếu câu nối).
- **"Câu hỏi:" sau ý chính cuối của mạch (≥ 1):** trang "Câu hỏi:" cuối mạch (xe đua khác Tic-tac-toe ở điểm nào), sau hai trang ứng dụng; hộp "Câu hỏi:" của "Vấn đề trung tâm" không tính.
- **Bước 1 (bài toán):** cho môi trường xe đua, cần một mô tả đủ để mỗi chính sách có một con số; giới hạn của Bài 01: lợi tức không chiết khấu chỉ hữu hạn khi lượt dừng, giá trị trên thế cờ cần quan sát đầy đủ (Nhận xét 01.14).
- **Bước 3 (ứng dụng có nguồn):** chỉ hệ thống đã kiểm (báo cáo nguồn mục 3–4). Mỗi ứng dụng một dòng "trạng thái, hành động, phần thưởng là gì".
- **Ghi chú `## 1.`** (≈ 1 200 từ): đoạn mở chương (GC-RL-2: kết quả thừa hưởng từ Bài 01, bài toán cụ thể, chương dựng gì, hình cấu trúc chương có đoạn đọc hình), `### 1.1 Từ ván cờ đến xe đua` (Ví dụ 02.1), `### 1.2 Ứng dụng` (tồn kho; giao diện môi trường mô phỏng; khung hình Atari một câu, chi tiết ở Tình huống 02.1), câu hỏi tự kiểm tra.
- **Khối giữ/bỏ/chuyển:** mê cung $8\times8$ của nguồn (Ví dụ 02.1 cũ) thôi là ví dụ xuyên suốt, còn một ví dụ ngắn ở §3 (quan sát) và §5 (giá trị $-16$); các trang nguồn 4–13 (tác tử thông minh, niên biểu, tác tử nền tảng, ba thành phần) bỏ hoặc đã ở Bài 01 (báo cáo nguồn mục 1.1); hình `chapter-structure.svg` vẽ lại theo sơ đồ neo; `source-maze.svg` chuyển xuống §3.

### Mạch 2. Mẫu chuyển và ranh giới tác tử–môi trường (ghi chú `## 2.`)

- **Dòng dẫn:** không có (NT-RL-18: trang tiêu đề mạch chỉ có h2 và `p.strand-keys`). Khóa: "mẫu chuyển · quỹ đạo · ranh giới · kết thúc và cắt lượt".
- **Câu chuyện:** Một bước của xe từ Mát với hành động Nhanh cho phần thưởng $2$ rồi sang Nóng; bốn đại lượng đó là một mẫu chuyển, với phần thưởng mang chỉ số $t+1$ vì nó đến sau hành động (sửa lỗi $R_0$ của deck nguồn tr. 15). Nối các mẫu chuyển cho quỹ đạo, và quỹ đạo dừng khi vào trạng thái kết thúc Quá nhiệt; việc dừng do chương trình mô phỏng đặt giới hạn số bước là cắt lượt, không phải kết thúc. Luật cho phần thưởng thuộc môi trường, vì tác tử không thay đổi tùy ý được nó (Sutton và Barto §3.1, tr. in 50); ranh giới là giới hạn của điều khiển, không phải của hiểu biết. Mô tả tới đây chưa nói tác tử cần nhớ gì để dự báo bước sau.
- **Trang (8):** tiêu đề mạch · Ví dụ: một bước của xe đua (hình vòng tương tác với $S_t=\mathrm M$, $A_t=\mathrm{nh}$, $R_{t+1}=2$, $S_{t+1}=\mathrm N$) · Định nghĩa. mẫu chuyển, quỹ đạo · Ví dụ: một quỹ đạo của xe đua (bảng $t\mid S_t\mid A_t\mid R_{t+1}$, bốn dòng, dừng ở Quá nhiệt) · Ranh giới tác tử–môi trường (hình ba vòng: người lái, xe, đường đua; luật phần thưởng nằm ngoài tác tử) · Nhiệm vụ theo lượt và nhiệm vụ tiếp diễn (bảng hai cột: Tic-tac-toe, xe đua) · Kết thúc và cắt lượt (hình dòng thời gian hai trường hợp) · Câu hỏi: chương trình mô phỏng dừng xe sau 100 bước; bước 100 là kết thúc hay cắt lượt, và luật tính phần thưởng thuộc bên nào (hai ý ngắn: cắt lượt; môi trường; nhầm lẫn thật: ghi chú cũ dẫn sai ý thứ hai vào Định nghĩa 01.2, báo cáo nguồn mục 6.2).
- **Câu nối vào (trang đầu sau tiêu đề mạch, ≤ 12 từ):** "Mỗi bước của xe cho bốn đại lượng cần ghi thống nhất." **Câu nối ra (trang cuối):** "Quỹ đạo đã có; tác tử cần nhớ gì để dự báo?" Mỗi trang nội dung khác cũng có một câu nối ≤ 12 từ nêu kết quả thừa hưởng và nhu cầu mới; storyboard ghi từng câu (bài học Bài 01: người chấm trừ điểm vì thiếu câu nối).
- **"Câu hỏi:" sau ý chính cuối của mạch (≥ 1):** trang cuối, sau "Kết thúc và cắt lượt" (ý chính cuối); hỏi cả cắt lượt lẫn ranh giới.
- **Ghi chú `## 2.`** (≈ 1 300 từ): `### 2.1 Mẫu chuyển và quỹ đạo` (Định nghĩa 02.1, Ví dụ 02.2, Định nghĩa 02.3 phần quỹ đạo), `### 2.2 Ranh giới tác tử–môi trường` (Nhận xét 02.2, lái xe theo Sutton và Barto Bài tập 3.3 chỉ một câu, đề ở `exercises.md`), `### 2.3 Kết thúc, cắt lượt và hai loại nhiệm vụ` (Định nghĩa 02.3 phần nhiệm vụ; robot dãy bốn ô của Bài 01 một câu: cắt lượt sau $L=5$ hành động buộc trạng thái chứa $t$), Bài tập 02.1, câu hỏi tự kiểm tra.
- **Khối:** Định nghĩa 02.1 cũ giữ số; Định nghĩa 02.2 cũ (biểu diễn) chuyển sang mạch 3; Định nghĩa 02.3 cũ (lịch sử trạng thái, quỹ đạo) giữ số, bỏ phần lịch sử trạng thái (Bài 01 đã có $H_t$), thêm nhiệm vụ theo lượt/tiếp diễn; ba việc thừa kế từ Bài 01 làm ở đây (mục 8, rủi ro 5); hình `agent-environment-loop.svg` vẽ lại cho xe đua; `delayed-feedback.svg` bỏ (Bài 01 đã có phần thưởng trễ).

### Mạch 3. Tính Markov và quá trình quyết định Markov hữu hạn (ghi chú `## 3.`)

- **Dòng dẫn:** không có (NT-RL-18). Khóa: "đèn báo · tính Markov · lịch sử · hàm động lực · MDP hữu hạn".
- **Câu chuyện:** Nếu người lái chỉ thấy đèn báo (tắt ở Mát và Nóng, sáng ở Quá nhiệt), thì sau lịch sử $(0)$ ở bước đầu, xác suất đèn sáng khi lái Nhanh là $0$, còn sau lịch sử $(0,\mathrm{nh},2,0)$ là $\tfrac12$: đèn báo không đủ để dự báo. Theo Định nghĩa 01.3, trạng thái của môi trường đã có tính chất "biết $S_t$, $A_t$ thì đủ"; câu hỏi mới là một biểu diễn tác tử tính được từ lịch sử có tính chất đó không. Lịch sử luôn có, quan sát đầy đủ thì quan sát có, quan sát một phần thì có thể không; một cửa sổ vài quan sát gần nhất là cách thực hành để gần đủ. Khi tác tử thấy mức nhiệt, sáu dòng $p(s',r\mid s,a)$ mô tả trọn môi trường và cùng $\mathcal S$, $\mathcal A$, $\gamma$ tạo thành một quá trình quyết định Markov hữu hạn (MDP). Mô hình này cho xác suất của từng bước, chưa gộp chuỗi phần thưởng thành một con số.
- **Trang (11):** tiêu đề mạch · Ví dụ: đèn báo không đủ (hai lịch sử, hai xác suất $0$ và $\tfrac12$, hình xe với đèn) · Định nghĩa. tính Markov của một biểu diễn (dạng có $A_t$ và $R_{t+1}$, sửa deck nguồn tr. 17, 29; liên hệ Định nghĩa 01.3 một dòng "Nhắc lại:") · Mệnh đề. lịch sử và quan sát đầy đủ có tính Markov · Ý tưởng chứng minh: lịch sử có tính Markov (3 bước) · Ví dụ: quan sát đầy đủ hay một phần (bảng năm tình huống của deck nguồn tr. 27, có giả thiết cho tình huống 4–5) · Cửa sổ quan sát (một dòng DQN bốn khung hình; hình cửa sổ trượt) · Định nghĩa. hàm động lực (công thức có `\underbrace` cho bốn biến, điều kiện tổng bằng 1 dạng $\mathcal S^+$ của Sutton và Barto Bài tập 3.5) · Ví dụ: bảng động lực của xe đua (sáu dòng; $p(s'\mid s,a)$, $r(s,a)$ một dòng) · Định nghĩa. quá trình quyết định Markov hữu hạn (bộ $(\mathcal S,\mathcal A,p)$; quan sát đầy đủ là điều kiện để tác tử dùng $S_t$, không phải định nghĩa MDP, sửa deck nguồn tr. 18) · Câu hỏi: từ bảng động lực, $r(\mathrm N,\mathrm{ch})$ và $p(\mathrm N\mid\mathrm M,\mathrm{nh})$ bằng bao nhiêu (kết quả cụ thể: $1$ và $\tfrac12$).
- **Câu nối vào (trang đầu sau tiêu đề mạch, ≤ 12 từ):** "Quỹ đạo đã có; đèn báo có đủ để dự báo không?" **Câu nối ra (trang cuối):** "Hàm động lực cho từng bước; chuỗi phần thưởng chưa gộp." Mỗi trang nội dung khác cũng có một câu nối ≤ 12 từ nêu kết quả thừa hưởng và nhu cầu mới; storyboard ghi từng câu (bài học Bài 01: người chấm trừ điểm vì thiếu câu nối).
- **"Câu hỏi:" sau ý chính cuối của mạch (≥ 1):** trang cuối, sau Định nghĩa MDP hữu hạn; đọc bảng động lực.
- **Ghi chú `## 3.`** (≈ 2 000 từ): `### 3.1 Khi quan sát không đủ để dự báo` (Ví dụ 02.3; robot dãy bốn ô một câu), `### 3.2 Tính Markov` (Định nghĩa 02.4, Mệnh đề 02.5 với chứng minh ngắn, Nhận xét 02.6, Ví dụ 02.4 có mê cung nguồn), `### 3.3 Hàm động lực và quá trình quyết định Markov hữu hạn` (Định nghĩa 02.7, Ví dụ 02.5, Định nghĩa 02.8; phân biệt hàm động lực của môi trường với mô hình $\hat p$ của tác tử, Định nghĩa 01.18), Bài tập 02.2, 02.3, 02.4, câu hỏi tự kiểm tra; "Trong thực hành" một lần: khung hình xếp chồng (GC-RL-9).
- **Khối:** Định nghĩa 02.5 cũ (tính Markov) viết lại theo Định nghĩa 01.3, không trình bày "chọn biến trạng thái tùy ý" (điều phối viên chốt; báo cáo nguồn mục 6.2); Mệnh đề 02.6 cũ và Nhận xét 02.4 cũ gộp thành Mệnh đề 02.5, bỏ nhãn "Điều kiện áp dụng."; Nhận xét 02.7 cũ giữ ý; Định nghĩa 02.16 cũ (hàm động lực) chuyển lên đây; Định nghĩa 02.2 cũ (biểu diễn, hàm biểu diễn) gộp vào Định nghĩa 02.4; Ví dụ 02.4, 02.6 cũ (cảm biến bốn ô, chìa khóa) bỏ, ý chìa khóa sang bài tập; hình `state-observation-representation.svg`, `full-partial-observation.svg` vẽ lại cho xe đua và bảng năm tình huống.

### Mạch 4. Lợi tức chiết khấu (ghi chú `## 4.`)

- **Dòng dẫn:** không có (NT-RL-18). Khóa: "tổng không hữu hạn · hệ số chiết khấu · truy hồi · trạng thái hấp thụ".
- **Câu chuyện:** Lợi tức của Bài 01 là tổng các phần thưởng đến cuối lượt; xe lái Chậm mãi nhận $1$ ở mọi bước nên tổng đó không hữu hạn, còn Tic-tac-toe luôn dừng nên không gặp vấn đề này. Nhân phần thưởng thứ $k$ với $\gamma^k$ cho lợi tức chiết khấu, bằng $2$ khi lái Chậm mãi với $\gamma=\tfrac12$; $\gamma$ gần $0$ cho tác tử cận thị, $\gamma$ gần $1$ cho tác tử nhìn xa. Hệ thức $G_t=R_{t+1}+\gamma G_{t+1}$ tính ngược quỹ đạo của mạch 2 ra $G_3=-10$, $G_2=-3$, $G_1=-0{,}5$, $G_0=1{,}75$, và $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$. Coi Quá nhiệt là trạng thái hấp thụ với phần thưởng $0$ cho một công thức chung cho hai loại nhiệm vụ, với điều kiện không đồng thời $T=\infty$ và $\gamma=1$. Lợi tức vẫn là một biến ngẫu nhiên, chưa phải một con số cho mỗi trạng thái.
- **Trang (9):** tiêu đề mạch · Ví dụ: lái Chậm mãi (tổng riêng $1,2,3,\dots$ so với tổng chiết khấu $1;1{,}5;1{,}75;\dots\to2$, bảng hai hàng) · Định nghĩa. lợi tức chiết khấu (công thức Sutton và Barto (3.11) với `\underbrace` cho trọng số và phần thưởng; điều kiện không đồng thời $T=\infty$, $\gamma=1$, sửa deck nguồn tr. 34, 49) · Trọng số $1,\gamma,\gamma^2,\dots$ (hình cột cho $\gamma=0$; $0{,}5$; $0{,}9$; "cận thị", "nhìn xa", sửa "greedy actions" của deck nguồn tr. 36) · Mệnh đề. truy hồi và chặn · Ví dụ: tính ngược lợi tức của một quỹ đạo (bảng một dòng mỗi bước, công thức rồi số) · Trạng thái hấp thụ (hình $S_0\to S_1\to S_2\to\blacksquare$ theo Sutton và Barto §3.4 tr. in 57, vẽ lại cho xe đua) · Vì sao trọng số giảm theo cấp số nhân (ba lý do có nguồn một dòng mỗi lý do: tổng hữu hạn, xác suất dừng $1-\gamma$ mỗi bước, ưu tiên dừng; định lý ở Đọc thêm) · Câu hỏi: với $\gamma=0$, lợi tức $G_0$ của quỹ đạo trên bằng bao nhiêu ($R_1=2$; nhầm lẫn thật: nghĩ $\gamma=0$ cho $G_0=0$).
- **Câu nối vào (trang đầu sau tiêu đề mạch, ≤ 12 từ):** "Phần thưởng từng bước đã có; tổng của chúng có thể vô hạn." **Câu nối ra (trang cuối):** "Lợi tức còn ngẫu nhiên; cần một số cho mỗi trạng thái." Mỗi trang nội dung khác cũng có một câu nối ≤ 12 từ nêu kết quả thừa hưởng và nhu cầu mới; storyboard ghi từng câu (bài học Bài 01: người chấm trừ điểm vì thiếu câu nối).
- **"Câu hỏi:" sau ý chính cuối của mạch (≥ 1):** trang cuối, sau "Vì sao trọng số giảm"; $\gamma=0$ cho $G_0=R_1$.
- **Ghi chú `## 4.`** (≈ 1 500 từ): `### 4.1 Khi tổng phần thưởng không hữu hạn` (Ví dụ 02.6), `### 4.2 Lợi tức chiết khấu` (Định nghĩa 02.9 gồm trạng thái hấp thụ, Mệnh đề 02.10 với chứng minh ba dòng, Ví dụ 02.7), `### 4.3 Vai trò của hệ số chiết khấu` (Nhận xét 02.11: cận thị/nhìn xa, xác suất dừng, lãi suất một câu theo Russell và Norvig §17.1.1 tr. 566, chi tiết ưu tiên dừng ở Đọc thêm), Bài tập 02.5, câu hỏi tự kiểm tra.
- **Khối:** Định nghĩa 02.12 cũ (lợi tức) đổi thành Định nghĩa 02.9; Mệnh đề 02.13 cũ đổi thành Mệnh đề 02.10, bỏ "Điều kiện áp dụng."; Định nghĩa 02.10 và Định lý 02.11 cũ (ưu tiên dừng buộc trọng số hình học, chứng minh dài) chuyển Đọc thêm thành Định lý 02.21 (mục 6.1); Ví dụ 02.11 cũ (hai nhánh, $-4$) bỏ; hình mới `discount-weights.svg`, `absorbing-state.svg`.

### Mạch 5. Chính sách, giá trị trạng thái và giá trị hành động (ghi chú `## 5.`)

- **Dòng dẫn:** không có (NT-RL-18). Khóa: "chính sách trên trạng thái · $v_\pi$ · $q_\pi$ · dự đoán và điều khiển".
- **Câu chuyện:** Hai cách lái "luôn Chậm" và "Nhanh khi Mát, Chậm khi Nóng" cho các quỹ đạo khác nhau và lợi tức ngẫu nhiên; cần một con số cho mỗi cặp chính sách–trạng thái. Trong MDP, học phần quy ước chỉ xét chính sách trên trạng thái $\pi(a\mid s)$ (Bài 01 định nghĩa trên lịch sử), và xác suất của một đoạn quỹ đạo là tích các thừa số $\pi$ và $p$. Giá trị $v_\pi(s)$ là kỳ vọng của lợi tức khi bắt đầu ở $s$ (phải lấy kỳ vọng vì phần thưởng và trạng thái sau là ngẫu nhiên, câu hỏi của deck nguồn tr. 22); với chính sách thứ hai, mọi trạng thái từ bước $1$ là Mát hay Nóng với xác suất $\tfrac12$, nên phần thưởng kỳ vọng ở mỗi bước sau là $1{,}5$ và $v_\pi(\mathrm M)=2+1{,}5\cdot1=3{,}5$, $v_\pi(\mathrm N)=2{,}5$. Ấn định hành động đầu cho $q_\pi$: $q_\pi(\mathrm M,\mathrm{ch})=2{,}75$, $q_\pi(\mathrm M,\mathrm{nh})=3{,}5$, $q_\pi(\mathrm N,\mathrm{nh})=-10$; tính một giá trị cho chính sách cho trước là dự đoán, tìm chính sách có giá trị lớn là điều khiển. Phép tính này dựa vào cấu trúc đặc biệt của chính sách thứ hai; với chính sách bất kỳ, giới hạn này chỉ nêu ở câu kết mục, còn tên Bài 03, Bài 04 chỉ xuất hiện ở đoạn liên kết cuối chương (GC14).
- **Trang (12):** tiêu đề mạch · Bài toán: hai cách lái (hai quỹ đạo mẫu, hai lợi tức khác nhau) · Định nghĩa. chính sách trên trạng thái ("Nhắc lại:" Định nghĩa 01.12 trên lịch sử; quy ước của học phần cho MDP, sửa câu "MDP policies depend on the current state" của deck nguồn tr. 52; không câu nào chỉ tới bài sau) · Ví dụ: xác suất của một đoạn quỹ đạo (tích $\pi\cdot p\cdot\pi\cdot p=\tfrac14$) · Định nghĩa. hàm giá trị trạng thái (công thức `\underbrace` cho điều kiện đầu, chính sách, lợi tức; giá trị trạng thái kết thúc bằng $0$) · Ví dụ: giá trị của chính sách Nhanh khi Mát (bước: phân phối $S_k$, phần thưởng kỳ vọng $1{,}5$, tổng chuỗi, kết quả $3{,}5$) · Ví dụ: giá trị của chính sách Nhanh khi Mát, trạng thái Nóng và so với luôn Chậm (bảng ba chính sách × hai trạng thái: $3{,}5;2{,}5$ / $2;2$ / luôn Nhanh $-\tfrac23;-10$ là một dòng kết quả) · Định nghĩa. hàm giá trị hành động · Ví dụ: giá trị hành động ở trạng thái Mát ($2{,}75$ so với $3{,}5$, bước tính trực tiếp) · Mê cung của bài giảng gốc: giá trị bằng trừ số bước tới đích (một dòng, hình thu nhỏ, ô xuất phát $-16$; có thể bỏ nếu vượt trang) · Nhận xét. dự đoán và điều khiển (sửa "chơi tốt nhất" của deck nguồn tr. 24 thành điều khiển) · Câu hỏi: $q_{\pi_1}(\mathrm N,\mathrm{nh})$ bằng bao nhiêu, và tính nó là dự đoán hay điều khiển ($-10$, dự đoán; nhầm lẫn thật: lấy $v_{\pi_1}(\mathrm N)=2{,}5$ vì $\pi_1$ không chọn Nhanh ở Nóng).
- **Câu nối vào (trang đầu sau tiêu đề mạch, ≤ 12 từ):** "Lợi tức đã hữu hạn; lấy kỳ vọng theo chính sách." **Câu nối ra (trang cuối):** "Giá trị đo theo phần thưởng; phần thưởng có đúng ý không?" Mỗi trang nội dung khác cũng có một câu nối ≤ 12 từ nêu kết quả thừa hưởng và nhu cầu mới; storyboard ghi từng câu (bài học Bài 01: người chấm trừ điểm vì thiếu câu nối).
- **"Câu hỏi:" sau ý chính cuối của mạch (≥ 1):** trang cuối, sau Nhận xét dự đoán và điều khiển; hỏi $q_{\pi_1}(\mathrm N,\mathrm{nh})$ và loại bài toán.
- **Ghi chú `## 5.`** (≈ 1 900 từ): `### 5.1 Chính sách trên trạng thái` (Định nghĩa 02.12, Ví dụ 02.8, Nhận xét 02.13 về chính sách tất định là trường hợp riêng), `### 5.2 Giá trị trạng thái` (Định nghĩa 02.14, Ví dụ 02.9, Ví dụ 02.10 có mê cung nguồn một đoạn, Nhận xét 02.16 kỳ vọng hữu hạn), `### 5.3 Giá trị hành động` (Định nghĩa 02.15, Ví dụ 02.11; $v_\pi(s)=\sum_a\pi(a\mid s)q_\pi(s,a)$ chỉ ở Bài tập 02.19), `### 5.4 Dự đoán và điều khiển` (Nhận xét 02.17), Bài tập 02.6, 02.7, câu hỏi tự kiểm tra. Không viết $q_\pi$ theo $v_\pi$ và $p$ (Sutton và Barto Bài tập 3.13, để Bài 03).
- **Khối:** Định nghĩa 02.8 cũ (chính sách) đổi thành 02.12; Ví dụ 02.8 cũ (xác suất một dãy hai hành động) giữ số Ví dụ 02.8, đổi sang xe đua; Nhận xét 02.9 cũ rút thành Nhận xét 02.13; Định nghĩa 02.14 cũ giữ số; Định nghĩa 02.15 mới ($q_\pi$); Nhận xét 02.15 cũ thành 02.16; Nhận xét 02.17 cũ giữ số; Ví dụ 02.7, 02.12 cũ (hai quy tắc, chính sách mũi tên) rút vào Ví dụ 02.10; hình `source-policy.svg`, `source-values.svg` gộp thành một hình thu nhỏ; hình mới `racing-values.svg` (đồ thị xe đua có giá trị ghi trên nút).

### Mạch 6. Thiết kế phần thưởng (ghi chú `## 6.`)

- **Dòng dẫn:** không có (NT-RL-18). Khóa: "phần thưởng nói cái gì · cộng hằng số · thưởng mục tiêu phụ · định hình theo thế năng".
- **Câu chuyện:** Thuyền đua CoastRunners được thưởng theo điểm số và học quay vòng ăn điểm thay vì về đích (Clark và Amodei 2016): tác tử tối đa đúng thứ được thưởng, không phải thứ người thiết kế muốn. Phần thưởng nói cái gì cần đạt, không nói cách đạt (Sutton và Barto §3.2, tr. in 54); thưởng mục tiêu phụ như ăn quân trong cờ có thể làm tác tử ăn quân mà thua ván. Cộng hằng $b$ vào mọi phần thưởng của một nhiệm vụ tiếp diễn chỉ dịch mọi giá trị thêm $b/(1-\gamma)$, nhưng ở xe đua, nơi Quá nhiệt kết thúc lượt, chi phí mỗi bước $c>12{,}5$ (tức $b=-c$) làm hành động Nhanh ở Nóng (cố ý quá nhiệt) có $q$ lớn hơn Chậm: $-10-c>2{,}5-2c$. Thưởng dương mỗi khi tiến lại gần đích tạo vòng thưởng: xe đạp mô phỏng đạp vòng tròn quanh điểm xuất phát (Randløv và Alstrøm 1998, theo Ng và cộng sự 1999); thưởng thêm $F=\gamma\Phi(s')-\Phi(s)$ thì tổng chiết khấu của $F$ trên mọi quỹ đạo bằng $-\Phi(S_0)$, nên $v'_\pi=v_\pi-\Phi$ với mọi $\pi$ và thứ tự giữa các chính sách ở mỗi trạng thái giữ nguyên. Định hình đúng chỉ giữ thứ tự của phần thưởng đã có; nó không sửa được một phần thưởng gốc sai ý.
- **Trang (10):** tiêu đề mạch · Ứng dụng: thuyền đua CoastRunners (hình vòng quay vẽ lại sơ đồ, không ảnh chụp; nguồn ở ghi chú diễn giả) · Phần thưởng nói cái gì, không nói cách (bảng ba cách gán: cờ thắng/thua; ăn quân; mê cung $-1$ mỗi bước) · Cộng hằng số vào mọi phần thưởng (nhiệm vụ tiếp diễn: $v+b/(1-\gamma)$; Sutton và Barto Bài tập 3.15, 3.16 đặt ở `exercises.md`) · Ví dụ: chi phí mỗi bước ở xe đua (so $q'(\mathrm N,\mathrm{nh})=-10-c$ với $q'(\mathrm N,\mathrm{ch})=2{,}5-2c$; ngưỡng $c=12{,}5$; hình hai đường thẳng theo $c$) · Mệnh đề. cộng hằng số (tiếp diễn: dịch đều; có kết thúc: có thể đổi thứ tự) · Thưởng mục tiêu phụ và vòng thưởng dương (xe đạp vòng tròn; robot đá bóng rung cạnh bóng một dòng) · Mệnh đề. định hình theo thế năng (công thức `\underbrace` cho $\gamma\Phi(s')$ và $-\Phi(s)$; giả thiết $\Phi$ bị chặn, $\Phi=0$ ở trạng thái kết thúc) · Ví dụ: thế năng $\Phi(\mathrm M)=1$, $\Phi(\mathrm N)=0$ trên xe đua ($v'_\pi=2{,}5;2{,}5$; luôn Chậm $1;2$; luôn Nhanh $-\tfrac53;-10$) · Câu hỏi: sau khi định hình với $\Phi(\mathrm M)=1$, $\Phi(\mathrm N)=0$, luôn Chậm có tốt hơn $\pi_1$ ở Mát không (không: $1<2{,}5$, cả hai giảm đúng $1$). Bước kiểm $c=13$ ($-23>-23{,}5$) là dòng cuối của trang ví dụ chi phí, hiện dần.
- **Câu nối vào (trang đầu sau tiêu đề mạch, ≤ 12 từ):** "Giá trị đo theo phần thưởng; phần thưởng sai thì giá trị sai." **Câu nối ra (trang cuối):** "Định hình giữ thứ tự; phần thưởng gốc sai thì không sửa được." Mỗi trang nội dung khác cũng có một câu nối ≤ 12 từ nêu kết quả thừa hưởng và nhu cầu mới; storyboard ghi từng câu (bài học Bài 01: người chấm trừ điểm vì thiếu câu nối).
- **"Câu hỏi:" sau ý chính cuối của mạch (≥ 1):** trang cuối, sau Ví dụ thế năng; hỏi thứ tự hai chính sách sau định hình.
- **Ghi chú `## 6.`** (≈ 1 500 từ): `### 6.1 Phần thưởng là đặc tả của mục tiêu` (CoastRunners, giả thuyết phần thưởng "Nhắc lại:" Nhận xét 01.10, mục tiêu phụ trong cờ, phần thưởng thưa một câu theo §17.4), `### 6.2 Cộng hằng số vào phần thưởng` (Mệnh đề 02.18, Ví dụ 02.12), `### 6.3 Thưởng mục tiêu phụ và định hình theo thế năng` (Nhận xét 02.19, Mệnh đề 02.20 với chứng minh bằng tổng co lại, Ví dụ 02.13; điều kiện cần của Ng và cộng sự 1999 chỉ nêu, không chứng minh, GC25), Bài tập 02.8, câu hỏi tự kiểm tra; "Trong thực hành" một lần: học phần thưởng từ so sánh của người (Christiano và cộng sự 2017) một câu, không chỉ tới bài sau.
- **Khối:** Mệnh đề 02.18 cũ (ngưỡng $c^*=(10+c_{\mathrm H})/4$ của hành lang đích–hố) và Ví dụ 02.14, 02.15 cũ chuyển Đọc thêm (mục 8, rủi ro 8); Nhận xét 02.19 cũ (phạt mỗi bước) thành Mệnh đề 02.18 trên xe đua; Nhận xét 02.20 cũ (khuyến khích và chế tài) thành Nhận xét 02.19; định hình theo thế năng là khối mới; hình `incentive-maze.svg`, `goal-hole-threshold.svg` theo hành lang sang Đọc thêm; hình mới `coastrunners-loop.svg`, `step-penalty-threshold.svg`.

### Mạch 7. Tổng kết (ghi chú `## Tóm tắt chương`; GC-RL-15, TB32, NT-RL-9)

- **Dòng dẫn:** không có (NT-RL-18). Khóa: "mẫu chuyển · Markov · lợi tức · giá trị · phần thưởng".
- **Câu chuyện:** Sơ đồ neo cuối chỉ ghi tên khối. Câu trả lời định tính: mỗi cách hành động có một giá trị xác định khi biểu diễn có tính Markov, lợi tức hữu hạn (chiết khấu hoặc lượt chắc chắn kết thúc) và chính sách cố định; giá trị đo đúng mục tiêu chỉ khi phần thưởng đúng ý người thiết kế. Bảng tổng kết đặt các kết quả chính trên cùng các cột. Bài tập tổng hợp là mê cung không tiến bộ (Sutton và Barto Bài tập 3.7), dùng lợi tức, chiết khấu và thiết kế phần thưởng.
- **Trang (9):** tiêu đề mạch · Sơ đồ neo cuối · Vấn đề trung tâm: kết luận · Bảng tổng kết (`Kết quả | Giả thiết không được bỏ | Công thức`: tính Markov của lịch sử; lợi tức chiết khấu và chặn; $v_\pi$, $q_\pi$; cộng hằng số; định hình theo thế năng) · Bài tập tổng hợp: mê cung không tiến bộ (đề) · Bài tập tổng hợp: mê cung không tiến bộ, lời giải ("Lời giải:" trên mặt trang, một bước một dòng, kết luận ngắn) · Câu hỏi tự kiểm tra ("Câu hỏi: trả lời và nêu kết quả đã dùng.", 2–4 câu định tính, một câu vận dụng sang tình huống mới) · Bài tập về nhà (bảng `Mục | Bài tập`, liên kết trình xem) · Tài liệu tham khảo (một dòng sang Bài 03). Hiện dần được dùng. Không số của ví dụ xe đua (TB32).
- **Câu nối vào (trang đầu sau tiêu đề mạch, ≤ 12 từ):** "Năm khái niệm đã có; ghép thành câu trả lời của bài." **Câu nối ra (trang cuối):** "Một dòng sang Bài 03 ở trang tài liệu tham khảo (NT-RL-9)." Mỗi trang nội dung khác cũng có một câu nối ≤ 12 từ nêu kết quả thừa hưởng và nhu cầu mới; storyboard ghi từng câu (bài học Bài 01: người chấm trừ điểm vì thiếu câu nối).
- **"Câu hỏi:" sau ý chính cuối của mạch (≥ 1):** trang "Câu hỏi tự kiểm tra" sau bài tập tổng hợp.

**Tổng số trang dự kiến:** 10 + 8 + 11 + 9 + 12 + 10 + 9 = **69** (≤ 72). Trang mê cung nguồn ở mạch 5 là trang đầu tiên được bỏ nếu cần chỗ. Không có mạch "Phụ lục".

### Phân loại chủ đề và `note-topic-id` (GC-RL-12)

| `note-topic-id` | Chủ đề | Nhóm | Mục ghi chú | Mạch |
|---|---|---|---|---|
| `lec-02-topic-01` | Bài toán đặc tả tương tác, xe đua, ứng dụng | `cốt lõi` | §1 | 1 |
| `lec-02-topic-02` | Mẫu chuyển, quỹ đạo, ranh giới tác tử–môi trường | `cốt lõi` | §2.1–2.2 | 2 |
| `lec-02-topic-03` | Kết thúc, cắt lượt, nhiệm vụ theo lượt và tiếp diễn | `cầu nối` | §2.3 | 2 |
| `lec-02-topic-04` | Tính Markov, lịch sử, quan sát đầy đủ và một phần | `cốt lõi` | §3.1–3.2 | 3 |
| `lec-02-topic-05` | Hàm động lực, quá trình quyết định Markov hữu hạn | `cốt lõi` | §3.3 | 3 |
| `lec-02-topic-06` | Lợi tức chiết khấu, truy hồi, trạng thái hấp thụ | `cốt lõi` | §4.1–4.2 | 4 |
| `lec-02-topic-07` | Vai trò của hệ số chiết khấu | `bổ sung` | §4.3 | 4 |
| `lec-02-topic-08` | Chính sách trên trạng thái, $v_\pi$, $q_\pi$ | `cốt lõi` | §5.1–5.3 | 5 |
| `lec-02-topic-09` | Dự đoán và điều khiển | `cầu nối` | §5.4 | 5 |
| `lec-02-topic-10` | Thiết kế phần thưởng: cộng hằng số, mục tiêu phụ, định hình theo thế năng | `cốt lõi` | §6 | 6 |
| `lec-02-topic-11` | Đọc thêm: ưu tiên dừng và trọng số hình học, chứng minh tính Markov của lịch sử, trạng thái niềm tin, hành lang đích–hố | `đọc thêm` | `## Đọc thêm: …` | — |

Số `topic-NN` là số mới; storyboard ánh xạ `data-slide-id` về các số này. Bảng này không xuất hiện trong ghi chú (GC-RL-12).

### Hình SVG (người vẽ hình, NT25, NT30, TB10, NT-RL-15(f))

Vẽ mới: sơ đồ neo bốn khối (dùng ở "Nội dung", trang tiêu đề mạch, "Tổng kết"); đồ thị chuyển xe đua (ba nút Mát, Nóng, Quá nhiệt; mỗi cạnh ghi hành động, xác suất, phần thưởng; Quá nhiệt có vòng tự về với phần thưởng $0$); xe với đèn báo và hai lịch sử; ranh giới tác tử–môi trường ba vòng; dòng thời gian kết thúc so với cắt lượt; cột trọng số chiết khấu cho ba giá trị $\gamma$; trạng thái hấp thụ; đồ thị xe đua ghi giá trị; hai đường $q'(\mathrm N,\cdot)$ theo $c$ cắt nhau ở $-12{,}5$; vòng quay của thuyền đua (sơ đồ, không ảnh chụp). Vẽ lại: `chapter-structure.svg` (theo sơ đồ neo), `agent-environment-loop.svg` (xe đua), `full-partial-observation.svg` (bảng năm tình huống), `source-maze.svg` và `source-values.svg` gộp thành một hình thu nhỏ. Chuyển Đọc thêm: `incentive-maze.svg`, `goal-hole-threshold.svg`. Bỏ: `delayed-feedback.svg`, `state-observation-representation.svg`, `source-policy.svg`, `aliasing-pair.svg` (Tình huống 02.2 cũ bỏ). Không ảnh raster; ảnh của deck nguồn (tr. 4, 16, 19, 21, 37) không dùng (VP10).

## 3. Ví dụ chung của bài (TB25, TB14, TB24, TB29)

**Lựa chọn (điều phối viên ưu tiên, 2026-12-23):** xe đua ba trạng thái, hai hành động, theo deck nguồn tr. 51; ghi nguồn là "bài giảng gốc của học phần, 2025–2026, tr. 51 (học phần bổ sung: Nóng–Nhanh nhận −10, Quá nhiệt kết thúc)". Điều kiện "tính tay được $v_\pi$ cho một chính sách" được thỏa: với chính sách $\pi_1$ dưới đây, $v_{\pi_1}$ tính bằng tính tuyến tính của kỳ vọng và một chuỗi hình học, không cần giải hệ. Nối với Tic-tac-toe ở trang "Bài toán: từ ván cờ đến xe đua" (mạch 1).

**Dữ kiện (đặt đủ ở Ví dụ 02.1 và ở "Hướng dẫn và ký hiệu" của `exercises.md`).**

- Trạng thái không kết thúc $\mathcal S=\{\mathrm M,\mathrm N\}$ (Mát, Nóng); trạng thái kết thúc $\mathrm Q$ (Quá nhiệt), $\mathcal S^+=\{\mathrm M,\mathrm N,\mathrm Q\}$; xe bắt đầu ở $\mathrm M$.
- Hành động $\mathcal A=\{\mathrm{ch},\mathrm{nh}\}$ ở cả hai trạng thái không kết thúc.
- Hàm động lực, sáu dòng có xác suất dương (deck nguồn chỉ ghi "Slow $+1$, Fast $+2$, Overheated $-10$"; học phần chốt chuyển Nóng–Nhanh nhận $-10$, không nhận $+2$, và $\mathrm Q$ là trạng thái kết thúc; báo cáo nguồn mục 6.1):

| $s$ | $a$ | $s'$ | $r$ | $p(s',r\mid s,a)$ |
|---|---|---|---:|---:|
| $\mathrm M$ | chậm | $\mathrm M$ | $1$ | $1$ |
| $\mathrm M$ | nhanh | $\mathrm M$ | $2$ | $\tfrac12$ |
| $\mathrm M$ | nhanh | $\mathrm N$ | $2$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm M$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm N$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | nhanh | $\mathrm Q$ | $-10$ | $1$ |

- Suy ra: $r(\mathrm M,\mathrm{ch})=1$, $r(\mathrm M,\mathrm{nh})=2$, $r(\mathrm N,\mathrm{ch})=1$, $r(\mathrm N,\mathrm{nh})=-10$; $p(\mathrm N\mid\mathrm M,\mathrm{nh})=\tfrac12$; $R_{\max}=10$.
- Hệ số chiết khấu $\gamma=\tfrac12$ (ví dụ phụ trong bài tập dùng $\gamma=0{,}9$ và $\gamma=1$).
- Quan sát một phần (chỉ ở mạch 3): đèn báo $O_t\in\{0,1\}$ (tắt là $0$, sáng là $1$; trong câu chữ có thể chỉ nói bằng lời), tắt ở $\mathrm M$ và $\mathrm N$, sáng ở $\mathrm Q$.

**Ba chính sách** (tất định; mạch 5 viết dạng $\pi(a\mid s)$):

| Chính sách | Ở $\mathrm M$ | Ở $\mathrm N$ |
|---|---|---|
| $\pi_1$ | nhanh | chậm |
| $\pi_{\mathrm{ch}}$ (luôn Chậm) | chậm | chậm |
| $\pi_{\mathrm{nh}}$ (luôn Nhanh) | nhanh | nhanh |

**Các con số vai số liệu phải tính lại (đã thử, phân số đúng).**

| Mạch | Đại lượng | Giá trị | Cách tính trong bài |
|---|---|---|---|
| 2, 4 | Quỹ đạo mẫu $\mathrm M\xrightarrow{\mathrm{nh},2}\mathrm N\xrightarrow{\mathrm{ch},1}\mathrm M\xrightarrow{\mathrm{nh},2}\mathrm N\xrightarrow{\mathrm{nh},-10}\mathrm Q$, $T=4$ | $G_4=0$, $G_3=-10$, $G_2=-3$, $G_1=-0{,}5$, $G_0=1{,}75$ | truy hồi; kiểm trực tiếp $2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=1{,}75$; với $\gamma=0$: $G_0=2$ |
| 3 | $\Pr(O_1=1\mid H_0=(0),A_0=\mathrm{nh})$ | $0$ | $S_0=\mathrm M$ chắc chắn |
| 3 | $\Pr(O_2=1\mid H_1=(0,\mathrm{nh},2,0),A_1=\mathrm{nh})$ | $\tfrac12$ | $S_1\in\{\mathrm M,\mathrm N\}$ mỗi trạng thái $\tfrac12$; phần thưởng $2$ như nhau nên lịch sử không phân biệt được |
| 3 | Sau $H_1=(0,\mathrm{ch},1,0)$ | $\Pr(S_1=\mathrm M\mid H_1)=1$ | dùng ở Bài tập 02.2 (trạng thái niềm tin, Đọc thêm) |
| 4 | Lái Chậm mãi: tổng riêng không chiết khấu $n$; lợi tức chiết khấu | $2=1/(1-\gamma)$ | chuỗi hình học |
| 5 | Ví dụ 02.8: $\Pr_{\pi_1}(A_0=\mathrm{nh},R_1=2,S_1=\mathrm N,A_1=\mathrm{ch},R_2=1,S_2=\mathrm M\mid S_0=\mathrm M)$ | $\tfrac14$ | $1\cdot\tfrac12\cdot1\cdot\tfrac12$ |
| 5 | $v_{\pi_1}(\mathrm M)$, $v_{\pi_1}(\mathrm N)$ | $3{,}5$; $2{,}5$ | từ bước $1$, $S_k$ là $\mathrm M$ hay $\mathrm N$ với xác suất $\tfrac12$ độc lập với quá khứ, $\mathbb E[R_{k+1}]=\tfrac12\cdot2+\tfrac12\cdot1=1{,}5$ với $k\ge1$; $v(\mathrm M)=2+1{,}5\sum_{k\ge1}2^{-k}$, $v(\mathrm N)=1+1{,}5$ |
| 5 | $v_{\pi_{\mathrm{ch}}}$ | $2$; $2$ | phần thưởng $1$ ở mọi bước |
| 5 | $v_{\pi_{\mathrm{nh}}}(\mathrm M)$, $v_{\pi_{\mathrm{nh}}}(\mathrm N)$ | $-\tfrac23$; $-10$ | liệt kê: ở lại $\mathrm M$ đúng $k$ lần với xác suất $2^{-(k+1)}$, $G_0=4-7\cdot2^{-k}$, $\mathbb E=4-\tfrac{14}{3}$ (Bài tập 02.6); với $\gamma=1$: $v_{\pi_{\mathrm{nh}}}(\mathrm M)=-6$ |
| 5 | $q_{\pi_1}(\mathrm M,\mathrm{ch})$, $q_{\pi_1}(\mathrm M,\mathrm{nh})$, $q_{\pi_1}(\mathrm N,\mathrm{ch})$, $q_{\pi_1}(\mathrm N,\mathrm{nh})$ | $2{,}75$; $3{,}5$; $2{,}5$; $-10$ | trực tiếp: $1+\tfrac12\cdot2+1{,}5\sum_{k\ge2}2^{-k}=2{,}75$; hai giá trị giữa bằng $v_{\pi_1}$ vì hành động ấn định trùng $\pi_1$ |
| 5 | Chính sách $\pi'$ (chậm ở $\mathrm M$, nhanh ở $\mathrm N$): $v_{\pi'}$ và $q_{\pi'}(\mathrm M,\mathrm{nh})$ | $2$; $-10$; $q=0$ | Bài tập 02.7: $2+\tfrac12\cdot(\tfrac12\cdot2)+\tfrac12\cdot(\tfrac12\cdot(-10))=0$ |
| 6 | Chi phí $c$ mỗi bước, tức cộng $b=-c$ vào mọi phần thưởng (không cộng ở vòng tự về của $\mathrm Q$): $q'(\mathrm N,\mathrm{nh})$, $q'_{\pi_1}(\mathrm N,\mathrm{ch})=v'_{\pi_1}(\mathrm N)$ | $-10-c$; $2{,}5-2c$ | ngưỡng $c>12{,}5$; kiểm $c=13$: $-23>-23{,}5$; $c=12$: $\pi_1$ vẫn hơn $\pi_{\mathrm{nh}}$ ở trạng thái $\mathrm M$ ($-20{,}5$ so với $-\tfrac{62}{3}$); nhiệm vụ tiếp diễn không có trạng thái kết thúc thì mọi giá trị dịch đều $b/(1-\gamma)$ |
| 6 | Tổng quát theo $\gamma$ (Bài tập 02.8) | $v_{\pi_1}(\mathrm N)=1+\tfrac{1{,}5\gamma}{1-\gamma}$; ngưỡng $c>\tfrac{(1-\gamma)(v_{\pi_1}(\mathrm N)+10)}{\gamma}$ | $\gamma=0{,}9$: $v=14{,}5$, ngưỡng $\tfrac{49}{18}\approx2{,}72$ |
| 6 | Định hình $\Phi(\mathrm M)=1$, $\Phi(\mathrm N)=0$, $\Phi(\mathrm Q)=0$: $v'=v-\Phi$ | $\pi_1$: $2{,}5;2{,}5$; $\pi_{\mathrm{ch}}$: $1;2$; $\pi_{\mathrm{nh}}$: $-\tfrac53;-10$ | tổng co lại $\sum_k\gamma^kF_{k+1}=-\Phi(S_0)$ (vì $\Phi(\mathrm Q)=0$ hoặc $\gamma^n\Phi\to0$) |

**Lý do chọn và giới hạn.**

- Ba trạng thái, hai hành động, có xác suất, có trạng thái kết thúc mà lượt không chắc kết thúc: đủ cho mọi khái niệm của bài (mẫu chuyển, quan sát một phần, hàm động lực, chiết khấu, $v_\pi$, $q_\pi$, cộng hằng số, định hình).
- Ở $\gamma=\tfrac12$ mọi số là phân số đơn giản. Chỉ $\pi_1$ và $\pi_{\mathrm{ch}}$ được tính trên mặt trang; $\pi_{\mathrm{nh}}$ chỉ một dòng kết quả (bài tập), vì phép liệt kê dài hơn một trang.
- Robot dọn dãy bốn ô của Bài 01 chỉ được nhắc một câu ở §2.3 (cắt lượt buộc trạng thái chứa $t$) và §3.1 (ba ô cùng quan sát sạch); không có số mới. Mê cung $8\times8$ của deck nguồn tr. 25–27 còn một ví dụ ngắn ở §3.2 (câu đố quan sát) và §5.2 (giá trị bằng trừ số bước, ô xuất phát $-16$, 27 ô đi được, đã kiểm ở báo cáo nguồn).
- Ví dụ phụ của thiết kế phần thưởng: không có ví dụ tính tay thứ hai trong mạch chính; CoastRunners, xe đạp vòng tròn, robot đá bóng chỉ là ứng dụng có nguồn (một dòng mỗi ví dụ). Hành lang đích–hố (đã được tác giả duyệt hình) chuyển Đọc thêm (mục 8, rủi ro 8).
- Giới hạn: giá trị của chính sách tổng quát trên xe đua cần giải hệ hai ẩn, để Bài 03 (ví dụ chung của Bài 03 là robot thu gom lon; Bài 03 có thể dùng lại xe đua cho $\pi_{\mathrm{nh}}$, mục 8, rủi ro 2).

**Ký hiệu trong công thức** (VP-RL-3, NT26): trạng thái $\mathrm M,\mathrm N,\mathrm Q$; hành động $\mathrm{ch}$ (chậm), $\mathrm{nh}$ (nhanh), chữ đứng không dấu như $\mathrm{tim}$ (VP-RL-5); chính sách luôn Chậm, luôn Nhanh là $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$; đèn báo $O_t\in\{0,1\}$; không có `\text{}` chứa tiếng Việt (NT26; mục 8, rủi ro 10); trong câu chữ vẫn viết "chậm", "nhanh"; $c$ là chi phí mỗi bước (VP-RL-5), $b$ là hằng số cộng vào phần thưởng. Một màu cho mỗi đại lượng trong toàn deck: `\tA` phần thưởng $r$, `\tB` hệ số chiết khấu $\gamma$, `\tC` chính sách $\pi$, `\tD` giá trị $v_\pi$, $q_\pi$ (NT32).


**Chốt số liệu (điều phối viên, 2026-12-23, sau khi vai số liệu tính lại độc lập: mọi số khớp, `scratchpad/lec02/so-lieu/so-lieu.md`).**

1. $\mathrm Q$ là trạng thái kết thúc, $v(\mathrm Q)=0$. Chỉ ở §4 (cách viết thống nhất của Sutton và Barto §3.4) $\mathrm Q$ mới được vẽ thành trạng thái hấp thụ, có vòng tự về với phần thưởng $0$. Hình đồ thị chuyển của mạch 2 không vẽ vòng tự về.
2. Chi phí $c$ cộng vào mọi chuyển xuất phát từ $\mathrm M$ hoặc $\mathrm N$, kể cả chuyển $\mathrm N\to\mathrm Q$ (phần thưởng $-10-c$). Vòng tự về của $\mathrm Q$ không nhận chi phí.
3. Ngưỡng: $\pi_1$ tốt hơn hẳn ở $\mathrm N$ khi $c<12{,}5$; hai bên bằng nhau khi $c=12{,}5$; nhanh tốt hơn khi $c>12{,}5$. Ở $\mathrm M$ ngưỡng cũng là $12{,}5$. Khi $c=13$, $\pi_{\mathrm{nh}}$ hơn ở cả hai trạng thái.
4. Định hình: $F(s,a,s')=\gamma\Phi(s')-\Phi(s)$ (Ng và cộng sự, 1999).
5. $\gamma=1$ chỉ dùng cho $\pi_{\mathrm{nh}}$, vì với chính sách này lượt kết thúc với xác suất $1$.
6. Cộng hằng số $b$ vào phần thưởng chỉ dịch đều giá trị $b/(1-\gamma)$ ở nhiệm vụ không kết thúc. Với $\pi_{\mathrm{nh}}$, lượt có kết thúc nên không dịch đều; đây là ví dụ cho ý "cộng hằng số đổi hành vi".
7. Xác suất $0$ ở câu đèn báo đầu tiên dựa vào việc $S_0=\mathrm M$ đã biết, không suy ra từ quan sát. Câu chữ phải nói rõ điều này.

## 4. Kế hoạch cắt chữ (GC-RL-4, GC30, GC-RL-21)

Số đo hiện có bằng `count_note_words.py` (cột `prose`, theo mục `##`/`###`, script nháp `scratchpad/lec02/g1a/sec_count.py`): tổng **17 372** (raw 20 663; Đọc thêm 0), vượt trần 16 000. Đích: phần chính **≈ 12 450** (nhắm 9 500–13 000, trần 16 000); vùng `## Đọc thêm: …` có `<!-- note-collapsed -->` **≈ 3 200** (≤ 4 000). Số đo ghi ba phần trong `review-log.md`.

| Mục mới | Lấy từ mục cũ (từ `prose` hiện có) | Từ đích | Giữ, viết lại, bỏ, chuyển Đọc thêm |
|---|---|---:|---|
| Đoạn dẫn, Mục tiêu, Kiến thức tiên quyết, Bảng ký hiệu | 247 + 429 + 572 = 1 248 | 900 | sáu mục tiêu mới; tiên quyết dẫn số Bài 01 mới (Định nghĩa 01.2, 01.3, 01.7, 01.8, Mệnh đề 01.9, Nhận xét 01.10, Định nghĩa 01.12, 01.13, Nhận xét 01.14, Mệnh đề 01.16, Định nghĩa 01.18), có "**Câu hỏi ôn nhanh.**" với lời giải gập; bảng ký hiệu ≤ 15 dòng (GC-RL-6): bỏ $\phi$ hàm biểu diễn, $h$ phạt hố, $c^*$; thêm $X_t$, $q_\pi$, $\Phi$, $\mathcal S^+$ |
| §1 Bài toán đặc tả tương tác | mở §1 cũ 739, §1.1–1.3 cũ 97 + 494 + 545 | 1 200 | viết mới quanh xe đua (≈ 500) và ứng dụng (≈ 350); đoạn mê cung nguồn của §1.1, §1.3 cũ bỏ; hình cấu trúc chương có đoạn đọc hình (≈ 150) |
| §2 Mẫu chuyển và ranh giới tác tử–môi trường | §1.2 cũ (mẫu chuyển, phần đã tính ở trên), §2.3 cũ 304, §2 mở 60 | 1 300 | Định nghĩa 02.1 cũ giữ; ranh giới viết mới theo Sutton và Barto tr. in 50 (≈ 300); kết thúc và cắt lượt viết mới (≈ 350, thay đoạn "Trong thực hành" Gymnasium cũ); Bài tập 02.1 |
| §3 Tính Markov và MDP hữu hạn | §2.1, 2.2, 2.4 cũ 441 + 260 + 319; §2.5 cũ 1 845; §4.5 cũ 1 003 | 2 000 | Ví dụ 02.4–02.7, 02.9, 02.10 cũ (mê cung, chìa khóa, cửa sổ) bỏ hoặc thành bài tập (≈ 900 bớt); Định nghĩa 02.2 cũ gộp vào 02.4; chứng minh đầy đủ của Mệnh đề 02.5 sang Đọc thêm; hàm động lực rút từ 1 003 còn ≈ 600 trên bảng sáu dòng |
| §4 Lợi tức chiết khấu | §4.1 cũ 1 036 (sang Đọc thêm), §4.2 cũ 746, §4.3 cũ 216, mở §4 96 | 1 500 | Định lý 02.11 cũ và chứng minh sang Đọc thêm; trạng thái hấp thụ viết mới (≈ 250); Ví dụ 02.11 cũ bỏ |
| §5 Chính sách, giá trị trạng thái và giá trị hành động | §3 cũ 256 + 507 + 493; §4.4 cũ 1 182 | 1 900 | chính sách viết lại trên trạng thái của MDP (≈ 450); $v_\pi$ rút từ 1 182 còn ≈ 650 trên xe đua; $q_\pi$ viết mới (≈ 400); dự đoán và điều khiển (≈ 150); mê cung nguồn một đoạn (≈ 120) |
| §6 Thiết kế phần thưởng | §5 cũ 96 + 458 + 1 124 + 252 | 1 500 | hành lang đích–hố và ngưỡng $c^*$ (≈ 1 300) sang Đọc thêm, rút còn ≈ 800; cộng hằng số và định hình viết mới (≈ 800); ứng dụng có nguồn (≈ 300) |
| Tình huống áp dụng và ứng dụng | 1 521 | 700 | Tình huống 02.1 cũ (robot giao hàng, pin) và 02.2 cũ (bốn ô kề) bỏ; hai tình huống mới (mục 8, rủi ro 12): khung hình Atari và vận tốc (giả thiết Markov bị vi phạm, Mnih và cộng sự 2015); giới hạn thời gian của môi trường mô phỏng (kết thúc so với cắt lượt) |
| Tóm tắt chương | 723 | 450 | 5–8 gạch đầu dòng có công thức và số hiệu (GC-RL-3); bỏ "Liên hệ với các bài sau" và "Giả thiết hay bị bỏ quên"; câu hỏi ôn cuối chương có lời giải gập |
| Bài tập củng cố | 447 + 271 + 274 = 992 | 700 | tám bài 02.1–02.8 trên xe đua (mục 7) thay mười ba bài cũ; mỗi bài một đoạn đề, gợi ý và lời giải gập |
| Hướng dẫn đọc thêm và tài liệu tham khảo | 319 | 300 | thêm Ng và cộng sự (1999), Clark và Amodei (2016), Szepesvári (2010); bỏ Puterman (1994) vì không có tệp kiểm (báo cáo nguồn mục 3) |
| **Tổng phần chính** | **17 372** | **≈ 12 450** | trong khoảng nhắm 9 500–13 000 |

**Vùng `<!-- note-collapsed -->` `## Đọc thêm: Trọng số hình học, trạng thái niềm tin và hành lang đích–hố`** (đặt sau `## 6.`, trước `## Tình huống áp dụng và ứng dụng`, như Bài 01): Định nghĩa lợi ích cộng và ưu tiên dừng cùng Định lý 02.21 (ưu tiên dừng buộc trọng số hình học, Russell và Norvig §17.1.1 tr. 566 chỉ phát biểu; chứng minh của học phần, ≈ 1 000); chứng minh đầy đủ Mệnh đề 02.5 (≈ 300); trạng thái niềm tin cho đèn báo (Sutton và Barto §17.3, tr. in 464–468, ≈ 450); hành lang đích–hố, Ví dụ 02.14 và Mệnh đề 02.22 ngưỡng $c^*=(10+c_{\mathrm H})/4$ (≈ 900, một ký hiệu $c_{\mathrm H}$, báo cáo nguồn mục 6.2); điều kiện cần của định hình theo thế năng chỉ phát biểu (≈ 150); kỳ vọng hữu hạn khi $\gamma=1$ và mọi lượt kết thúc chắc chắn (≈ 300). Tổng ≈ 3 100. Không đặt vào vùng này điều mạch chính cần (GC-RL-21): phát biểu Mệnh đề 02.5, Mệnh đề 02.20 ở phần chính.

Nếu phần chính vượt 13 000 sau bản nháp, cắt theo thứ tự: mê cung nguồn ở §5.2 chuyển Đọc thêm; Ví dụ 02.4 rút còn bảng; Tình huống 02.2 rút còn một đoạn.

## 5. Bảng thuật ngữ Việt–Anh (VP-RL-3, VP-RL-11, VP2)

Quy tắc: tên tiếng Việt trước, tiếng Anh trong ngoặc một lần ở lần dùng đầu trong ghi chú và một lần trên deck (trang đầu dùng, hoặc ghi chú diễn giả nếu trang quá trần); sau đó chỉ tiếng Việt. Tên riêng (CoastRunners, CS188, Gymnasium nếu được kiểm, Atari) giữ nguyên.

| Tiếng Việt | Tiếng Anh | Ghi chú |
|---|---|---|
| tác tử, môi trường | agent, environment | VP-RL-3; nhắc lại từ Bài 01 |
| mẫu chuyển | transition | Định nghĩa 02.1 |
| quỹ đạo | trajectory | VP-RL-3; Bài 02 tự định nghĩa (Bài 01 không dùng từ này) |
| ranh giới tác tử–môi trường | agent–environment boundary | Sutton và Barto §3.1 |
| nhiệm vụ theo lượt, nhiệm vụ tiếp diễn | episodic task, continuing task | |
| trạng thái kết thúc, trạng thái hấp thụ | terminal state, absorbing state | |
| cắt lượt | truncation | phân biệt với kết thúc; không viết "cắt cụt" |
| tính Markov | Markov property | "Markov" giữ (tên riêng) |
| biểu diễn | representation | $X_t=f(H_t)$; không dùng "đặc trưng" ở bài này |
| quan sát đầy đủ, quan sát một phần | fully observable, partially observable | Định nghĩa 01.3 đã có "quan sát đầy đủ" |
| quá trình quyết định Markov quan sát một phần | partially observable MDP, POMDP | chỉ nêu tên; "POMDP" dùng một lần trong ngoặc sau tên tiếng Việt (VP2 cho phép, không đổi quy định; mục 8, rủi ro 16) |
| trạng thái niềm tin | belief state | chỉ ở Đọc thêm |
| cửa sổ quan sát | observation window (frame stacking) | DQN xếp bốn khung hình |
| hàm động lực | dynamics function | Sutton và Barto (3.2) |
| xác suất chuyển trạng thái | state-transition probability | $p(s'\mid s,a)$ |
| phần thưởng kỳ vọng | expected reward | $r(s,a)$ |
| quá trình quyết định Markov hữu hạn | finite Markov decision process, finite MDP | VP-RL-3; "MDP" trong danh sách giữ |
| hệ số chiết khấu | discount factor | $\gamma$ |
| lợi tức chiết khấu | discounted return | VP-RL-3 "lợi tức" |
| cận thị, nhìn xa | myopic, farsighted | thay "greedy actions" của deck nguồn tr. 36 |
| ưu tiên dừng | stationary preferences | chỉ ở Đọc thêm (Russell và Norvig §17.1.1) |
| chính sách tất định, chính sách ngẫu nhiên | deterministic policy, stochastic policy | theo Bài 01 ("tất định"); ghi chú cũ dùng "xác định" (mục 8, rủi ro 6) |
| hàm giá trị trạng thái | state-value function | $v_\pi$ |
| hàm giá trị hành động | action-value function | $q_\pi$ |
| dự đoán, điều khiển | prediction, control | |
| giả thuyết phần thưởng | reward hypothesis | nhắc lại Nhận xét 01.10 |
| thưởng mục tiêu phụ | subgoal reward | Sutton và Barto §3.2 |
| phần thưởng thưa | sparse reward | Sutton và Barto §17.4 |
| lợi dụng phần thưởng | reward hacking | không viết "hack phần thưởng" (VP-RL-11) |
| lợi dụng đặc tả | specification gaming | một lần, Krakovna và cộng sự 2020 |
| định hình phần thưởng | reward shaping | |
| định hình theo thế năng, hàm thế năng | potential-based shaping, potential function | Ng và cộng sự 1999; $\Phi$ |
| chi phí mỗi bước | per-step cost | $c$ (VP-RL-5) |

## 6. Bảng đổi số hiệu và các chỗ phải sửa ở bài khác (G6)

### 6.1 Một bộ đếm chung (Định nghĩa, Định lý, Mệnh đề, Nhận xét)

| Số mới | Khối (mục mới) | Số cũ | Ghi chú |
|---|---|---|---|
| Định nghĩa 02.1 | Mẫu chuyển (§2.1) | Định nghĩa 02.1 | giữ số; viết trên xe đua |
| Nhận xét 02.2 | Ranh giới tác tử–môi trường; luật phần thưởng thuộc môi trường (§2.2) | — | mới; dẫn Sutton và Barto §3.1 tr. in 50 |
| Định nghĩa 02.3 | Quỹ đạo; nhiệm vụ theo lượt và tiếp diễn; cắt lượt (§2.1, §2.3) | Định nghĩa 02.3 | giữ số; bỏ "lịch sử trạng thái" |
| Định nghĩa 02.4 | Tính Markov của một biểu diễn (§3.2) | Định nghĩa 02.5 (và 02.2) | viết theo Định nghĩa 01.3; dạng có $A_t$, $R_{t+1}$ |
| Mệnh đề 02.5 | Lịch sử và quan sát đầy đủ có tính Markov (§3.2) | Mệnh đề 02.6, Nhận xét 02.4 | bỏ "Điều kiện áp dụng."; chứng minh đầy đủ ở Đọc thêm |
| Nhận xét 02.6 | Cửa sổ quan sát (§3.2) | Nhận xét 02.7 | |
| Định nghĩa 02.7 | Hàm động lực; $p(s'\mid s,a)$, $r(s,a)$ (§3.3) | Định nghĩa 02.16 | |
| Định nghĩa 02.8 | Quá trình quyết định Markov hữu hạn (§3.3) | — | mới |
| Định nghĩa 02.9 | Lợi tức chiết khấu, trạng thái hấp thụ (§4.2) | Định nghĩa 02.12 | |
| Mệnh đề 02.10 | Truy hồi và chặn (§4.2) | Mệnh đề 02.13 | bỏ "Điều kiện áp dụng." |
| Nhận xét 02.11 | Vai trò của hệ số chiết khấu (§4.3) | phần đầu §4.1 cũ | |
| Định nghĩa 02.12 | Chính sách trên trạng thái (§5.1) | Định nghĩa 02.8 | "tất định" |
| Nhận xét 02.13 | Chính sách tất định là trường hợp riêng; nhầm lẫn về chính sách (§5.1) | Nhận xét 02.9 | rút gọn |
| Định nghĩa 02.14 | Hàm giá trị trạng thái (§5.2) | Định nghĩa 02.14 | giữ số |
| Định nghĩa 02.15 | Hàm giá trị hành động (§5.3) | — | mới (ranh giới Bài 02/03) |
| Nhận xét 02.16 | Kỳ vọng hữu hạn và hạn chót (§5.2) | Nhận xét 02.15 | |
| Nhận xét 02.17 | Dự đoán và điều khiển (§5.4) | Nhận xét 02.17 | giữ số |
| Mệnh đề 02.18 | Cộng hằng số vào phần thưởng (§6.2) | Nhận xét 02.19 | nâng thành mệnh đề, có chứng minh hai dòng |
| Nhận xét 02.19 | Thưởng mục tiêu phụ, khuyến khích và chế tài (§6.3) | Nhận xét 02.20 | |
| Mệnh đề 02.20 | Định hình theo thế năng giữ thứ tự các chính sách (§6.3) | — | mới; chứng minh bằng tổng co lại |
| Định lý 02.21 | Ưu tiên dừng buộc trọng số hình học (Đọc thêm) | Định nghĩa 02.10, Định lý 02.11 | định nghĩa lợi ích cộng và ưu tiên dừng viết trong đoạn, không đánh số riêng |
| Mệnh đề 02.22 | Ngưỡng đổi hành vi ở hành lang đích–hố (Đọc thêm) | Mệnh đề 02.18 | một ký hiệu $c_{\mathrm H}$ |

Khối cũ bỏ hẳn: không có khối định nghĩa nào bị bỏ mà không có chỗ mới; Định nghĩa 02.2 cũ gộp vào 02.4.

### 6.2 Ví dụ (bộ đếm riêng)

| Số mới | Ví dụ (mục mới) | Số cũ |
|---|---|---|
| Ví dụ 02.1 | Xe đua ba trạng thái (§1.1) | — (thay Ví dụ 02.1 cũ, mê cung $8\times8$) |
| Ví dụ 02.2 | Một quỹ đạo của xe đua (§2.1) | thay Ví dụ 02.2, 02.3, 02.5 cũ |
| Ví dụ 02.3 | Đèn báo không đủ để dự báo (§3.1) | thay Ví dụ 02.4, 02.9 cũ |
| Ví dụ 02.4 | Quan sát đầy đủ hay một phần (§3.2; năm tình huống của deck nguồn tr. 27) | ý của Ví dụ 02.6 cũ (chìa khóa) sang Bài tập 02.3 |
| Ví dụ 02.5 | Bảng động lực của xe đua (§3.3) | thay Ví dụ 02.13 cũ |
| Ví dụ 02.6 | Lái Chậm mãi: tổng không hữu hạn (§4.1) | thay Ví dụ 02.11 cũ |
| Ví dụ 02.7 | Tính ngược lợi tức của một quỹ đạo (§4.2) | thay Ví dụ 02.10 cũ |
| Ví dụ 02.8 | Xác suất của một đoạn quỹ đạo (§5.1) | Ví dụ 02.8 (giữ số, đổi sang xe đua; Bài 03 dẫn) |
| Ví dụ 02.9 | Giá trị của chính sách Nhanh khi Mát (§5.2) | — |
| Ví dụ 02.10 | Ba chính sách; mê cung của bài giảng gốc (§5.2) | gộp Ví dụ 02.7, 02.12 cũ |
| Ví dụ 02.11 | Giá trị hành động ở trạng thái Mát (§5.3) | — |
| Ví dụ 02.12 | Chi phí mỗi bước ở xe đua (§6.2) | — |
| Ví dụ 02.13 | Thế năng trên xe đua (§6.3) | — |
| Ví dụ 02.14 | Hành lang đích–hố (Đọc thêm) | Ví dụ 02.14, 02.15 cũ |

### 6.3 Tình huống và Bài tập

| Số mới | Khối | Số cũ |
|---|---|---|
| Tình huống 02.1 | Khung hình Atari và vận tốc: quan sát một khung hình không có tính Markov | thay Tình huống 02.1 cũ (robot giao hàng) |
| Tình huống 02.2 | Giới hạn thời gian của môi trường mô phỏng: kết thúc so với cắt lượt | thay Tình huống 02.2 cũ (biểu diễn bốn ô kề) |
| Bài tập 02.1–02.8 | Bài tập củng cố trên xe đua (mục 7) | thay 02.1–02.13 cũ |
| Bài tập 02.9–02.22 | `exercises.md`, Sutton và Barto (mục 7) | thay 02.14–02.24 cũ |

### 6.4 Các chỗ ở bài khác dẫn số hiệu Bài 02 (sửa ở G6)

Tìm bằng `grep -rn '02\.[0-9]'` trên `materials/`, `lecture-*.html`, `planning/` (trừ `review-log.md`) và `index.html` ngày 2026-12-23, rồi lọc tay. Chỗ khớp trong sổ thực hành Bài 04–06 là dấu thời gian, không phải số hiệu. Kết quả: **50 chỗ trên 29 dòng ở 4 tệp, đều của Bài 03**; Bài 04–13 không dẫn số hiệu Bài 02.

Ánh xạ dùng chung (chỉ các số được dẫn): Định nghĩa 02.1 → 02.1; Định nghĩa 02.3 → 02.3; Định nghĩa 02.5 → **02.4**; Định nghĩa 02.8 → **02.12**; Định nghĩa 02.12 → **02.9**; Mệnh đề 02.13 → **Mệnh đề 02.10**; Định nghĩa 02.14 → 02.14; Định nghĩa 02.16 → **02.7**; Nhận xét 02.17 → 02.17; Ví dụ 02.8 → Ví dụ 02.8.

| Tệp | Dòng | Số cũ → số mới |
|---|---|---|
| `materials/lec-03/lecture-note.md` | 20 | Đ 02.1, Đ 02.3 giữ |
| | 21 | Đ 02.5 → Đ 02.4 |
| | 22 | Đ 02.8 → Đ 02.12 |
| | 23 | Đ 02.12 → Đ 02.9; MĐ 02.13 → MĐ 02.10 |
| | 24 | Đ 02.14 giữ; Đ 02.16 → Đ 02.7; NX 02.17 giữ |
| | 74 | Đ 02.14 giữ |
| | 78 | MĐ 02.13(a) → MĐ 02.10(a) (kiểm thứ tự các phần (a), (b) của mệnh đề mới) |
| | 114 | Đ 02.1 giữ |
| | 151 | Đ 02.3 giữ (hai chỗ; câu "chỉ gọi dãy của một lượt kết thúc tại $T<\infty$ là quỹ đạo" phải khớp Định nghĩa 02.3 mới, nơi quỹ đạo có thể vô hạn ở nhiệm vụ tiếp diễn: sửa câu của Bài 03 hoặc giữ cách gọi cũ trong Định nghĩa 02.3, mục 8, rủi ro 13) |
| | 181 | Đ 02.5 → Đ 02.4 |
| | 268, 302, 356 | Đ 02.16 → Đ 02.7 |
| | 477 | Đ 02.12 → Đ 02.9 |
| | 639 | Đ 02.8 → Đ 02.12 |
| | 675 | Ví dụ 02.8 giữ (nội dung đổi từ mê cung sang xe đua: kiểm câu dẫn) |
| | 728 | Đ 02.14 giữ |
| | 1279 | NX 02.17 giữ |
| `lecture-03-qua-trinh-quyet-dinh-markov.html` | 28, 29 | Đ 02.5 → 02.4; Đ 02.8 → 02.12; Đ 02.12 → 02.9; MĐ 02.13 → 02.10; Đ 02.14 giữ; Đ 02.16 → 02.7 |
| | 310, 361, 570 | MĐ 02.13 → MĐ 02.10 |
| | 324 | Đ 02.12 → Đ 02.9; MĐ 02.13 → MĐ 02.10 |
| | 400 | Đ 02.14 giữ |
| `planning/lec-03/outline.md` | 7 | Đ 02.5, 02.8, 02.12, 02.16, MĐ 02.13 đổi như trên; Đ 02.14 giữ |
| `planning/lec-03/storyboard.md` | 12 | Đ 02.14 giữ |
| | 78, 108 | MĐ 02.13 → MĐ 02.10 |

Ngoài số hiệu, G6 kiểm thêm: ghi chú Bài 03 dẫn "Ví dụ 3.3 robot thu gom lon" và bài tập S&B 3.4 cũng có ở `exercises.md` Bài 02 mới (02.12): hai lời giải phải cho cùng bảng; deck Bài 03 dòng 28–29 nhắc "Các kết quả này là …" theo đúng sáu khối, nên sau khi đổi số đọc lại câu cho đúng thứ tự mới; thêm $q_\pi$ (Định nghĩa 02.15) vào danh sách "Nhắc lại:" của Bài 03 khi Bài 03 được dựng lại. Số dòng trên là của ngày 2026-12-23; người sửa ở G6 tìm lại bằng lệnh trên vì dòng có thể đã dịch.

## 7. Bài tập từ giáo trình chuẩn cho `exercises.md` và trang "Bài tập: …" (BT-RL-1)

Nguồn: Sutton và Barto (2018), số trang in (trang PDF trừ 22). Mức: NB nhận biết, TT tính toán hoặc chứng minh, VD vận dụng. Bài 3.13 ($q_\pi$ theo $v_\pi$ và $p$) để cho Bài 03 (điều phối viên chốt); 3.14, 3.17–3.19 thuộc Bài 03; 3.20–3.29 thuộc Bài 04. Lời giải gọn của từng bài có ở báo cáo nguồn mục 5 để vai số liệu đối chiếu.

| Số mới | Bài giáo trình | Trang in | Mức | Mạch | Giữ hay đổi so với `exercises.md` hiện có | Trang "Bài tập: …" |
|---|---|---:|---|---|---|---|
| 02.9 | 3.3 (lái xe: đặt ranh giới tác tử–môi trường ở đâu) | 51 | VD | 2 | giữ (02.14 cũ); lời giải dẫn Nhận xét 02.2 thay Định nghĩa 01.1 cũ | không |
| 02.10 | 3.1 (ba bài toán theo khung MDP) | 51 | VD | 3 | thêm | không |
| 02.11 | 3.2 (khung MDP có đủ không; ngoại lệ) | 51 | VD | 3 | thêm; lời giải nêu quan sát một phần, mục tiêu nhiều tiêu chí, phần thưởng không Markov theo biểu diễn đã chọn | không |
| 02.12 | 3.4 (bảng $p(s',r\mid s,a)$ của robot thu gom lon) | 53 | TT | 3 | giữ (02.16 cũ); đề chép đủ dữ kiện Ví dụ 3.3 (bảy dòng, phần thưởng tất định $r_{\mathrm{search}}$, $r_{\mathrm{wait}}$, cứu hộ $-3$) | không |
| 02.13 | 3.5 (sửa điều kiện tổng bằng 1 cho nhiệm vụ theo lượt) | 55 | NB | 3 | giữ (02.15 cũ) | không |
| 02.14 | 3.8 ($\gamma=0{,}5$; $R_1,\dots,R_5=-1,2,6,3,2$; $T=5$) | 56 | TT | 4 | giữ (02.17 cũ); đáp số $G_0=2$, $G_1=6$, $G_2=8$, $G_3=4$, $G_4=2$, $G_5=0$ | không |
| 02.15 | 3.9 ($\gamma=0{,}9$; $R_1=2$ rồi vô hạn số $7$) | 56 | TT | 4 | giữ (02.19 cũ); $G_1=70$, $G_0=65$ | không |
| 02.16 | 3.10 (tổng chuỗi hình học) | 56 | TT | 4 | giữ (02.18 cũ) | không |
| 02.17 | 3.6 (con lắc theo lượt có chiết khấu) | 56 | TT | 4 | giữ (02.22 cũ) | không |
| 02.18 | 3.11 ($\mathbb E[R_{t+1}\mid S_t=s]$ theo $\pi$ và $p$) | 58 | TT | 5 | giữ (02.20 cũ) | không |
| 02.19 | 3.12 ($v_\pi$ theo $q_\pi$ và $\pi$) | 58 | TT | 5 | thêm (Bài 02 có $q_\pi$); kiểm trên xe đua: $v_{\pi_1}(\mathrm M)=q_{\pi_1}(\mathrm M,\mathrm{nh})=3{,}5$ | không |
| 02.20 | 3.7 (mê cung $+1$ khi thoát, không chiết khấu, tác tử không tiến bộ) | 56 | VD | 6 | giữ (02.23 cũ); **bài nòng cốt**, trùng bài tập tổng hợp của mạch 7 | mạch 7: đề và "Lời giải:" trên mặt trang (2 trang); `exercises.md` có dòng "Trùng trang chiếu" trỏ tới hai trang |
| 02.21 | 3.15 (cộng hằng vào mọi phần thưởng, nhiệm vụ tiếp diễn; $v_c=c/(1-\gamma)$) | 61 | TT | 6 | giữ (02.21 cũ); đổi bối cảnh lưới ô (gridworld) thành nhiệm vụ tiếp diễn bất kỳ, ký hiệu hằng $b$; một câu kiểm trên xe đua bỏ trạng thái kết thúc | không |
| 02.22 | 3.16 (cộng hằng trong nhiệm vụ theo lượt, ví dụ mê cung) | 61 | VD | 6 | giữ (02.24 cũ); lời giải nối Ví dụ 02.12 (ngưỡng chi phí $12{,}5$) | không |

**Bài tập củng cố trong ghi chú** (02.1–02.8, trên xe đua, một bài mỗi `##` từ §2, theo khung của Bài 01; số liệu ở mục 3):

| Số | Mục | Mức | Nội dung |
|---|---|---|---|
| 02.1 | §2 | NB | ghi các mẫu chuyển và $T$ của quỹ đạo mẫu; xếp đồng hồ nhiệt, bàn đạp ga, luật tính phần thưởng vào tác tử hay môi trường |
| 02.2 | §3 | TT | đèn báo: tính $\Pr(S_t=\mathrm N\mid H_t)$ cho ba lịch sử; giải thích vì sao không cửa sổ hữu hạn nào làm biểu diễn có tính Markov (xác suất bằng $2^{-(1+j)}$ với $j$ số lần Chậm sau lần Nhanh cuối, bằng $0$ nếu chưa có Nhanh) |
| 02.3 | §3 | VD | mê cung có chìa khóa: tọa độ không có tính Markov, thêm một bit thì có (ý của Ví dụ 02.6 cũ) |
| 02.4 | §3 | TT | biến thể: Nóng–Chậm về Mát với xác suất $\tfrac34$; lập bảng động lực, kiểm tổng bằng 1, tính $r(s,a)$, $p(s'\mid s,a)$ |
| 02.5 | §4 | TT | lợi tức quỹ đạo mẫu với $\gamma=0{,}9$ ($-2{,}77$) và $\gamma=1$ ($-5$); dấu của $G_0$ đổi theo $\gamma$ |
| 02.6 | §5 | TT | $v_{\pi_{\mathrm{nh}}}(\mathrm M)=-\tfrac23$ bằng liệt kê; với $\gamma=1$ được $-6$ |
| 02.7 | §5 | TT | chính sách Chậm khi Mát, Nhanh khi Nóng: $v=2;-10$, $q(\mathrm M,\mathrm{nh})=0$ |
| 02.8 | §6 | VD | ngưỡng chi phí mỗi bước theo $\gamma$; tính với $\gamma=0{,}9$ ($\tfrac{49}{18}$) |

Sửa chung ở G5: viết lại "Hướng dẫn và ký hiệu" theo xe đua và ký hiệu mới (mục 3), dẫn Nhận xét 02.2 cho "luật phần thưởng thuộc môi trường" thay Định nghĩa 01.1 cũ (dòng 64, 75 của tệp hiện có); bảng `Mạch | Mở phần | Bài tập` theo bảy mạch mới, liên kết `#/N/1`; câu mở đổi số bài theo bảng trên (14 bài). Trang "Bài tập về nhà" ở mạch 7 xếp mỗi bài vào mạch cung cấp kiến thức cuối cùng nó cần: mạch 2: 02.9; mạch 3: 02.10–02.13; mạch 4: 02.14–02.17; mạch 5: 02.18, 02.19; mạch 6: 02.20–02.22. Bài 02 không có mạch thuật toán, nên không có trang "Bài tập: …" trong mạch 2–6 (TB22: mạch khái niệm chỉ có "Câu hỏi:"); chỉ bài tập tổng hợp ở mạch 7.


**Đánh số lại sau G3** (điều phối viên, 2026-12-23): `exercises.md` sắp các bài theo mức, số tăng liên tục. Trong mục 2, mục 7 và các mục khác của dàn ý, số bài tập `exercises.md` (02.9–02.22) đọc theo bảng sau. Số cũ trong dàn ý đổi sang số mới như sau: 13→9, 12→10, 14→11, 15→12, 16→13, 17→14, 18→15, 19→16, 21→17, 9→18, 10→19, 11→20, 20→21, 22→22. Bài tổng hợp, Sutton–Barto 3.7, giờ là **Bài tập 02.21**.

## 8. Rủi ro và quyết định cần điều phối viên chốt

Lượt dựng lại chạy tự động hoàn toàn; điều phối viên chốt từng mục, ghi lý do vào `review-log.md`. Mỗi mục một khuyến nghị (KN).

1. **Ví dụ chung đổi từ mê cung sang xe đua.** P1 yêu cầu theo nguồn; mê cung $8\times8$ là ví dụ của deck nguồn tr. 25–27 và của Bài 02 cũ, còn xe đua ở tr. 51 (phần MDP của cùng deck). Trang 51 mơ hồ về phần thưởng của chuyển Nóng–Nhanh và không nói Quá nhiệt là trạng thái kết thúc; nguồn gốc CS188 chưa kiểm. **KN:** dùng xe đua với dữ kiện của mục 3, ghi vào danh sách lệch (P1) hai điểm học phần tự chốt (Nóng–Nhanh nhận $-10$; $\mathrm Q$ kết thúc), ghi nguồn là bài giảng gốc tr. 51, không nhắc CS188; giữ mê cung nguồn ở hai ví dụ ngắn.
    - **Chốt (điều phối viên):** Chấp nhận. Nguồn ghi: "bài giảng gốc của học phần, 2025–2026, tr. 51 (học phần bổ sung: Nóng–Nhanh nhận −10, Quá nhiệt kết thúc)"; không nhắc CS188.
2. **Ranh giới Bài 02 / Bài 03 (điều phối viên đã chốt).** Bài 03 hiện có (đã công bố) dạy lại tính Markov, hàm động lực, MDP hữu hạn, lợi tức chiết khấu, chính sách, $v_\pi$, $q_\pi$ (§1.2–1.5, §2, §3; ghi chú Bài 03 dòng 153–830). Rủi ro: hai định nghĩa song song lệch nhau (ví dụ Định nghĩa 03.7 hàm động lực, Định nghĩa 03.15–03.16 $v_\pi$, $q_\pi$ của Bài 03 so với Định nghĩa 02.7, 02.14, 02.15). **KN:** ở G6 chỉ đổi số theo mục 6.4, không sửa nội dung Bài 03; khi dựng lại Bài 03, bỏ phần trùng, mở bằng "Nhắc lại:" Định nghĩa 02.4, 02.7, 02.8, 02.9, Mệnh đề 02.10, Định nghĩa 02.12, 02.14, 02.15, Nhận xét 02.17, Ví dụ 02.8, và có thể dùng xe đua để giải hệ cho $\pi_{\mathrm{nh}}$ (kết quả đã biết $-\tfrac23$, $-10$); ghi việc này vào `de-xuat-tac-gia-*.md` của Bài 02 và vào nhật ký trình tự cho Bài 03; lỗi $\mathcal P_{n1}$ của deck nguồn tr. 47 chuyển cho người dựng Bài 03.
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
3. **Tính Markov phải khớp Định nghĩa 01.3 (điều phối viên đã chốt).** Định nghĩa 01.3 đã đưa "biết $S_t$, $A_t$ thì đủ" vào khái niệm trạng thái của môi trường. **KN:** Định nghĩa 02.4 nói về một biểu diễn $X_t=f(H_t)$ mà tác tử tính được: $X_t$ có tính Markov khi phân phối của $(R_{t+1},X_{t+1})$ biết $H_t$, $A_t$ chỉ phụ thuộc $X_t$, $A_t$; câu "Nhắc lại:" nêu trạng thái của Định nghĩa 01.3 thỏa điều này theo định nghĩa, nên quan sát đầy đủ thì $O_t$ có tính Markov; không viết "trạng thái là biến do người mô hình chọn" (ghi chú cũ dòng 187, 320).
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
4. **Chính sách trên trạng thái.** Bài 01 định nghĩa chính sách trên lịch sử (Định nghĩa 01.12). Câu "trong MDP chỉ cần chính sách trên trạng thái" cần lý do ở bài sau. **KN:** viết là quy ước của học phần từ Bài 02 khi môi trường là MDP hữu hạn và tác tử quan sát $S_t$; câu dẫn tới Bài 04 chỉ giữ nếu người kiểm G6 xác nhận ghi chú Bài 04 có kết quả đó; nếu không, bỏ câu dẫn (không khẳng định không có chứng minh, VP5).
    - **Chốt (điều phối viên):** Chính sách trên trạng thái ghi là quy ước của học phần cho MDP. Câu nói về Bài 04 (và mọi tên bài sau) chỉ đặt ở đoạn liên kết cuối chương (GC14); ngoài đoạn đó không câu nào chỉ tới bài sau.
5. **Ba việc thừa kế từ Bài 01** (`planning/lec-01/de-xuat-tac-gia-2026-12-23.md` mục 4). (a) Ghi chú diễn giả deck cũ dòng 145 nói thua nhận $-1$; Bài 01 mã hóa $(1,0,0)$. **KN:** deck mới không nhắc lại mã hóa thua; khi nhắc Tic-tac-toe ghi đúng $1$ thắng, $0$ hòa hoặc thua (Định nghĩa 01.11), $(1,0,-1)$ chỉ như "một bài toán khác" (Ví dụ 01.5). (b) "Luật phần thưởng thuộc môi trường" không có trong Định nghĩa 01.2 mới. **KN:** Bài 02 tự phát biểu ở Nhận xét 02.2, dẫn Sutton và Barto §3.1 tr. in 50, và `exercises.md` 02.9 dẫn Nhận xét 02.2. (c) "Quỹ đạo" không có trong Bài 01. **KN:** Định nghĩa 02.3 định nghĩa quỹ đạo; không dẫn Định nghĩa 01.7 cho từ này.
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
6. **"Chính sách tất định" hay "xác định".** Bài 01 dùng "tất định"; ghi chú Bài 02 cũ dùng "xác định" 11 lần; Bài 03, 04, 09 trộn hai cách. **KN:** "tất định" trong Bài 02 (khớp Bài 01 và bảng thuật ngữ mục 5); đề nghị một dòng VP-RL cho cả học phần ở `NGUYEN-TAC-HOC-PHAN.md` mục 7; các bài khác đổi khi dựng lại.
    - **Chốt (điều phối viên):** Đồng ý "tất định"; việc thống nhất cho các bài khác ghi vào đề xuất cho tác giả.
7. **Tính $v_\pi$, $q_\pi$ mà chưa có phương trình Bellman.** Rủi ro: lời giải trượt sang $q_\pi(s,a)=\sum p\,[r+\gamma v_\pi(s')]$ (Bài tập 3.13, để Bài 03). **KN:** mọi phép tính của §5 dùng phân phối của $S_k$ dưới $\pi_1$ (độc lập với quá khứ từ bước $1$) và tính tuyến tính của kỳ vọng, hoặc liệt kê nhánh; không viết hệ thức một bước của giá trị; trang "Ví dụ: giá trị hành động" tính trực tiếp $1+\tfrac12\cdot2+1{,}5\cdot\tfrac12$.
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
8. **Hành lang đích–hố** (Mệnh đề 02.18 cũ, ngưỡng $c^*=(10+c_{\mathrm H})/4$, hình đã được tác giả duyệt). Trùng ý với ví dụ chi phí mỗi bước trên xe đua (TB25: một ví dụ chung). **KN:** chuyển vào Đọc thêm thành Ví dụ 02.14 và Mệnh đề 02.22, giữ hai hình, một ký hiệu $c_{\mathrm H}$; deck không có trang riêng.
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
9. **Luận điểm bìa.** Phương án 1 (17 âm tiết) nêu điều kiện của giá trị, không nêu phần thưởng; phương án 2 (14 âm tiết) nêu mục đích. **KN:** phương án 1; ý "phần thưởng đúng ý" ở ghi chú diễn giả của bìa và ở "Vấn đề trung tâm: kết luận".
    - **Chốt (điều phối viên):** Phương án 1 (17 âm tiết, một dòng, không `<br>`).
10. **Ký hiệu trạng thái và hành động.** VP-RL-5 viết chữ đứng ($\mathrm H$, $\mathrm{tim}$ ở Bài 03 không dấu); Bài 01 cũ viết hành động bằng `\text{}` có dấu; Bài 01 mới không còn `\text{}`. **KN:** $\mathrm M,\mathrm N,\mathrm Q$ cho trạng thái, $\mathrm{ch}$, $\mathrm{nh}$ cho hành động.
    - **Chốt (điều phối viên):** Hành động $\mathrm{ch}$ (chậm), $\mathrm{nh}$ (nhanh), chữ đứng không dấu theo VP-RL-5 như $\mathrm{tim}$; chính sách $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$; câu chữ vẫn viết "chậm", "nhanh"; đèn báo $O_t\in\{0,1\}$ (tắt $0$, sáng $1$) hoặc chỉ nói bằng lời; không `\text{}` chứa tiếng Việt (NT26). Mục 3, mục 5 đã sửa theo.
11. **Nguồn ứng dụng chưa kiểm.** Giao diện hàm bước của Gymnasium (cờ kết thúc và cờ cắt lượt) không có trong báo cáo nguồn; nguồn gốc CS188 của xe đua; lý do lật khối Lego trong Popov và cộng sự (2017). **KN:** vai phân tích nguồn kiểm tài liệu Gymnasium trước G2 (bài báo Towers và cộng sự 2024 hoặc trang tài liệu chính thức); chưa kiểm được thì trang ứng dụng thứ hai của mạch 1 đổi thành khung hình Atari (Mnih và cộng sự 2015, Sutton và Barto §16.5 đã kiểm ở Bài 01) và Tình huống 02.2 dựa trên Sutton và Barto §3.4 và ghi chú thư mục 3.3–4 (ba loại chân trời); không dùng ví dụ Lego.
    - **Chốt (điều phối viên):** Gymnasium chỉ được nêu nếu người viết kiểm được trong mã nguồn hoặc tài liệu của gói đã cài (cờ `terminated`, `truncated` của `Env.step`); kiểm không được thì bỏ câu đó và dùng phương án thay thế của KN. Không dùng ví dụ Lego; không nhắc CS188.
12. **Tình huống áp dụng (GC-RL-8).** Cần ≥ 2, một tình huống có giả thiết bị vi phạm thật; Bài 02 không có sổ thực hành nên vế "nối với sổ thực hành" không áp dụng. **KN:** Tình huống 02.1 khung hình Atari (một khung hình không có vận tốc, xếp bốn khung hình; giả thiết Markov bị vi phạm thật); Tình huống 02.2 giới hạn thời gian (cắt lượt coi như kết thúc làm sai lợi tức; nguồn theo rủi ro 11).
    - **Chốt (điều phối viên):** Chấp nhận KN; nguồn của Tình huống 02.2 theo chốt của rủi ro 11.
13. **Quỹ đạo vô hạn và câu của Bài 03.** Ghi chú Bài 03 dòng 151 chỉ gọi dãy của một lượt kết thúc là quỹ đạo; Sutton và Barto (3.1) gọi cả dãy vô hạn là quỹ đạo. **KN:** Định nghĩa 02.3 theo Sutton và Barto (quỹ đạo hữu hạn hoặc vô hạn); G6 sửa câu của Bài 03 dòng 151 cho khớp, ghi ở `review-log.md`.
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
14. **Lỗi của deck nguồn (điều phối viên đã chốt).** **KN:** sửa và ghi vào danh sách lệch (`review-log.md`, P1): $R_0$ → $R_{t+1}$ (tr. 15); định nghĩa Markov thiếu $A_t$, $R_{t+1}$ và bắt đầu từ chỉ số 1 (tr. 17, 29); $\mathcal P_{11}$ ở hàng cuối ma trận chuyển phải là $\mathcal P_{n1}$ (tr. 47, chuyển Bài 03); cùng các điểm khác của báo cáo nguồn mục 6.1 mà Bài 02 dùng: "quan sát đầy đủ là định nghĩa MDP" (tr. 18), "hầu hết ứng dụng" (tr. 19), "greedy actions" (tr. 36), "chơi tốt nhất" trong dự đoán (tr. 24), "MDP policies depend on the current state" (tr. 52), $\gamma\in[0,1]$ không điều kiện (tr. 34, 49), phần thưởng mơ hồ của xe đua (tr. 51).
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
15. **Định lý ưu tiên dừng.** Russell và Norvig (tr. 566) chỉ phát biểu; chứng minh trong ghi chú cũ do học phần dựng. **KN:** Đọc thêm, Định lý 02.21; phát biểu dẫn Russell và Norvig tr. 566 (GC25), chứng minh giữ nhưng không gán cho nguồn; phần chính chỉ một câu ở Nhận xét 02.11.
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
16. **"POMDP" chưa có trong danh sách giữ của VP-RL-11.** **KN:** dùng một lần trong ngoặc sau tên tiếng Việt; đề nghị thêm vào danh sách giữ (chữ viết tắt chuẩn, cùng lý do với MDP), ghi `NGUYEN-TAC-HOC-PHAN.md` mục 7.
    - **Chốt (điều phối viên):** Dùng "POMDP" một lần, trong ngoặc sau tên tiếng Việt; VP2 đã cho phép nên không đổi quy định; ghi vào đề xuất cho tác giả.
17. **Cắt lượt so với Định nghĩa 01.7.** Định nghĩa 01.7 gộp việc cắt sau $L$ hành động vào khái niệm lượt. **KN:** Định nghĩa 02.3 tách kết thúc (vào trạng thái kết thúc của môi trường) khỏi cắt lượt (giới hạn do người chạy đặt), mở bằng "Nhắc lại:" Định nghĩa 01.7; robot dãy bốn ô một câu: cắt lượt làm trạng thái phải chứa $t$ nếu muốn giữ tính Markov; không có câu nói về trạng thái của văn bản Bài 01 (VP).
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
18. **Khối phải bỏ theo quy định mới.** "Liên hệ với các bài sau", "Giả thiết hay bị bỏ quên" (GC-RL-3), nhãn "Điều kiện áp dụng." ở Mệnh đề 02.6, Định lý 02.11, Mệnh đề 02.13, Mệnh đề 02.18 cũ (GC-RL-7), nhiều đoạn "Trong thực hành" trong một mục (GC-RL-9). **KN:** bỏ hết; "Trong thực hành" đúng một lần ở §3 và một lần ở §6 như mục 2.
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
19. **Ngân sách trang và từ.** Deck 69 trang (≤ 72); ghi chú phần chính ≈ 12 450 từ, Đọc thêm ≈ 3 100. Rủi ro: mạch 5 (12 trang) và §5 vượt khi viết đủ $v_\pi$, $q_\pi$ trên ba chính sách. **KN:** nếu bản nháp vượt 13 000 từ, cắt theo thứ tự cuối mục 4; trang mê cung nguồn của mạch 5 bỏ trước tiên; không vượt 70 trang nếu không có lý do sư phạm ghi trong storyboard.
    - **Chốt (điều phối viên):** Chấp nhận KN; tổng dự kiến 69 trang sau khi thêm trang "Câu hỏi:" cuối mạch 1.
20. **Đổi số chéo ở G6.** Ánh xạ có hoán vị (02.8 → 02.12 trong khi 02.12 → 02.9; 02.16 → 02.7). Thay lần lượt bằng sed sẽ đổi nhầm. **KN:** G6 thay đồng thời qua bảng ánh xạ (script với mã giữ chỗ), rồi grep lại từng dòng ở mục 6.4; commit sửa Bài 03 riêng, sau khi Bài 02 đã đẩy lên.
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
21. **Phần MDP của deck nguồn (tr. 28–58).** Chuỗi "Student", MRP, giá trị theo $\gamma$, phương trình Bellman thuộc Bài 03 (báo cáo nguồn mục 1.2); lợi tức mẫu tr. 40 ($-2{,}25$; $-3{,}125$) tính tay được. **KN:** Bài 02 không dùng chuỗi "Student" (TB25); trang 49, 52–53 vào mạch 3, 5 với ký hiệu Sutton và Barto.
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
22. **Puterman (1994).** Outline cũ dẫn §2.1 nhưng không có tệp để kiểm. **KN:** bỏ khỏi tài liệu tham khảo của Bài 02; dùng Szepesvári (2010) §2.2 và Russell và Norvig (2020) §17.1 (có tệp).
    - **Chốt (điều phối viên):** Chấp nhận KN (điều phối viên duyệt outline, 2026-12-23).
