# Dàn ý Bài 03: Phương trình Bellman (dựng lại theo NT-RL-14, GC-RL-20)

Bản kế hoạch G1 của lượt dựng lại 2026-12-24 (`planning/quy-trinh-dung-bai.md` mục 3). Bản này thay dàn ý cũ (deck 72 trang, 7 mạch, ví dụ robot thu gom lon); bản cũ còn trong lịch sử git. Hai tệp `storyboard-mdp-replanned.md`, `detailed-slide-plan.md` là kế hoạch của bản cũ, không dùng làm đặc tả.

**Căn cứ.**
- Quy định: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL-1–21, NT-RL-8, NT-RL-13–18, TB1–TB33, VP-RL-3, VP-RL-5, VP-RL-11, BT-RL-1) và `tools/courses/rl-plan/luat-co-dinh.md`.
- Trình tự: `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 3–4.
- Báo cáo phân tích nguồn `scratchpad/lec03/phan-tich-nguon.md` (G1b, 2026-12-24).
- Deck nguồn `RL-hk2-2025-2026/lecture2-3-MDPswithKeyConcepts.pptx`: phần Bài 03 là tr. 28, 30–35, 41–48, 50, 54–58.
- `RL-hk2-2025-2026/lecture04-solving-MDP.pdf` tr. 4–9: $v_*$, $q_*$, phương trình Bellman tối ưu. Deck pptx không có phần tối ưu.
- Sutton và Barto (2018) §3.5–3.8 (tr. in 58–69) và §4.1 (tr. in 74).
- Szepesvári (2010) §2.3 và Phụ lục A.2 (Định lý 2, Hệ quả 5); Bertsekas (2020) §1.1, Ví dụ 1.3.2, §5.1.2.
- Ghi chú, outline và deck Bài 02 mới (commit 7691efc … 328e0ea) cho mọi số hiệu Bài 02.

**Ranh giới Bài 02 / Bài 03 (đã chốt, không bàn lại).** Bài 02 đã định nghĩa MDP hữu hạn $(\mathcal S,\mathcal A,p)$, tính Markov, lợi tức chiết khấu với hệ thức truy hồi (Mệnh đề 02.10), chính sách trên trạng thái, $v_\pi$, $q_\pi$ và thiết kế phần thưởng. Bài 02 không có hệ thức một bước nào giữa các giá trị. Bài 03 nhắc lại các mục đó ("Nhắc lại:", Kiến thức tiên quyết), không định nghĩa lại, và mở từ đúng giới hạn Bài 02 để lại: giá trị của một chính sách tổng quát chưa tính tay được (deck Bài 02 `L02-7-02`, `L02-7-06`; ghi chú Bài 02 cuối §5.4).

**Ranh giới Bài 03 / Bài 04 (đề xuất, mục 8, rủi ro 1).** Bài 03 có phương trình Bellman kỳ vọng, phép giải hệ, thứ tự giữa các chính sách, $v_*$, $q_*$, phương trình Bellman tối ưu và định lý chứng nhận: nếu phương trình tối ưu có nghiệm thì chính sách tham lam theo nghiệm đó là tối ưu. Sự tồn tại nghiệm (tính co của $T_*$), lặp giá trị và lặp chính sách ở Bài 04.

Mọi con số dưới đây là số dự kiến. Vai số liệu tính lại bằng `scratchpad/lec03/so-lieu/`, vai độ chính xác tính lại độc lập. Số đánh dấu "(đã thử)" được người lập kế hoạch tính bằng phân số đúng trong `scratchpad/lec03/g1a/xe_dua3.py`; báo cáo nguồn mục 1.3 tính lại cùng các số và khớp.

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.1 Câu hỏi trung tâm (một ý)

**Khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách?**

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" chỉ có câu trên (TB20). Câu trả lời có điều kiện của từng mạch đặt ở ghi chú diễn giả.
- Đoạn dẫn của ghi chú (GC16, GC-RL-1) nêu câu hỏi trên cùng bốn đối tượng chính:
  - phương trình Bellman kỳ vọng cho $v_\pi$, $q_\pi$;
  - dạng ma trận $v_\pi=(I-\gamma P_\pi)^{-1}r_\pi$ và phép giải hệ;
  - thứ tự giữa các chính sách, $v_*$, $q_*$;
  - phương trình Bellman tối ưu và chính sách tham lam.
- Câu thứ hai của đoạn dẫn (không lên hộp "Câu hỏi:"): cùng cách viết cho biết chính sách nào tốt nhất.
- Luận điểm trang bìa (NT11, NT-RL-8, ≤ 22 âm tiết, chỉ dùng từ sinh viên đã có sau Bài 02): "Giá trị mỗi trạng thái là trung bình của phần thưởng một bước cộng giá trị chiết khấu của trạng thái kế." (22 âm tiết; "trung bình" giữ đúng mức của phương trình, vì giá trị là kỳ vọng). Phương án khác: "Giá trị của các trạng thái kề nhau ràng buộc nhau thành một hệ phương trình." (16 âm tiết; không nêu cấu trúc một bước). Điều kiện $\gamma<1$ và phần tối ưu đặt ở ghi chú diễn giả của bìa (mục 8, rủi ro 12).

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Ở Bài 02, giá trị $3{,}5$ của $\pi_1$ ở Mát cần một chuỗi hình học nhờ một cấu trúc riêng của $\pi_1$, còn giá trị $-\tfrac23$ của luôn nhanh cần liệt kê mọi số lần ở lại Mát; một chính sách bất kỳ không có cấu trúc nào như vậy.
2. Tách lợi tức thành phần thưởng đầu cộng $\gamma$ lần lợi tức từ bước sau, rồi lấy trung bình theo hành động và theo phản hồi: $v_{\pi_1}(\mathrm M)=2+\tfrac12\bigl(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5\bigr)=3{,}5$, và $q_{\pi_1}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot3{,}5=2{,}75$ ra trong một dòng thay cho chuỗi của Bài 02.
3. Hai phương trình như vậy, một cho mỗi trạng thái, là một hệ tuyến tính $(I-\gamma P_\pi)v=r_\pi$ có nghiệm duy nhất khi $\gamma<1$; với luôn nhanh, hệ cho $v(\mathrm N)=-10$ rồi $\tfrac34v(\mathrm M)=-\tfrac12$, tức $v(\mathrm M)=-\tfrac23$, khớp phép liệt kê của Bài 02.
4. Giải hệ cho cả bốn chính sách tất định của xe đua: $\pi_1$ lớn nhất ở cả hai trạng thái; với $\gamma=0$ thì luôn chậm $(1;1)$ và luôn nhanh $(2;-10)$ không so sánh được, nhưng $\pi_1$ $(2;1)$ vẫn trội cả hai, nên "chính sách tốt nhất" là một khái niệm có nghĩa.
5. Thay trung bình theo chính sách bằng cực đại theo hành động cho phương trình Bellman tối ưu; $v=(3{,}5;2{,}5)$ thỏa phương trình này, nên $\pi_1$ tối ưu cả trong các chính sách ngẫu nhiên. Phương trình có cực đại không còn là một hệ tuyến tính, và số chính sách tất định tăng theo $\lvert\mathcal A\rvert^{\lvert\mathcal S\rvert}$.

### 1.3 Mục tiêu học tập

**Deck** (NT-RL-13: mở bằng "Sau bài này, sinh viên có thể:", 8 âm tiết; định tính; mỗi dòng ≤ 12 âm tiết; trần 60 âm tiết; "Bellman", "Markov" tính 2 âm tiết, mỗi công thức nội dòng tính 1):

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| 1 | Viết phương trình Bellman cho $v_\pi$, $q_\pi$. | 8 | 2 | 03.1; 03.7, 03.9, 03.10, 03.11, 03.12 |
| 2 | Chỉ ra chỗ dùng tính Markov. | 7 | 2 | 03.1; 03.7 |
| 3 | Giải hệ Bellman của một chính sách. | 8 | 3, 4 | 03.2, 03.3; 03.11, 03.12, 03.14 |
| 4 | Giải thích vì sao hệ có nghiệm duy nhất. | 10 | 3 | 03.2; — (mục 7) |
| 5 | So sánh hai chính sách theo giá trị. | 8 | 5 | 03.4; 03.8, 03.14 |
| 6 | Nhận ra chính sách tối ưu từ $q_*$. | 8 | 6 | 03.5, 03.6; 03.8, 03.12, 03.13, 03.14 |

Tổng 49 âm tiết, cộng dòng mở 8: 57 ≤ 60. Số bài tập theo `exercises.md` sau G3 (mục 7).

**Ghi chú** (danh sách đầy đủ, mỗi dòng động từ + đối tượng):

1. Viết phương trình Bellman kỳ vọng cho $v_\pi$ và $q_\pi$, cùng hai hệ thức $q_\pi$ theo $v_\pi$ và $v_\pi$ theo $q_\pi$; kiểm một phương trình tại một trạng thái của ví dụ.
2. Chỉ ra bước dùng tính Markov và bước dùng tính dừng của chính sách trong chứng minh phương trình Bellman.
3. Lập ma trận chuyển $P_\pi$, vector phần thưởng $r_\pi$ và giải hệ $(I-\gamma P_\pi)v=r_\pi$ bằng tay và bằng mã; nêu chi phí của phép giải.
4. Giải thích vì sao hệ có nghiệm duy nhất khi $\gamma<1$, và chỉ ra một chính sách làm hệ suy biến khi $\gamma=1$.
5. So sánh các chính sách theo thứ tự bộ phận; định nghĩa $v_*$, $q_*$ và chính sách tối ưu.
6. Viết phương trình Bellman tối ưu; dùng nó để chứng nhận một chính sách là tối ưu và để đọc chính sách tối ưu từ $q_*$; nêu vì sao phép giải trực tiếp không còn là một hệ tuyến tính.

## 2. Bố cục mạch (GC-RL-20, NT-RL-14; bài khái niệm có thuật toán vòng rút gọn)

Bài 03 theo mười bước với thuật toán chính là phép giải hệ Bellman, đi vòng rút gọn (luật cố định: ý tưởng, listing, chạy tay, trang "Cài đặt", đánh giá gộp vào một trang "Hội tụ: …"). Ánh xạ mười bước:

| Bước | Mạch | Nội dung |
|---|---|---|
| 1–3 bài toán, ví dụ, ứng dụng | 1 | giá trị của chính sách tổng quát; xe đua; tồn kho và nhìn trước với hàm giá trị |
| 4 tính chất | 2, 3 | phương trình Bellman kỳ vọng; dạng ma trận và nghiệm duy nhất |
| 5 ý tưởng + một cập nhật tính tay | cuối 3 | giải một lần hệ $n$ ẩn; nghịch đảo $2\times2$ cho $\pi_1$ |
| 6 listing + chạy tay | 4 | `ĐÁNH-GIÁ-GIẢI-HỆ` với ba hàm con; chạy trên luôn nhanh |
| 7 cài đặt | 4 | trang "Cài đặt"; hàm `python fold` trong ghi chú |
| 8 đánh giá | 4 | trang "Hội tụ: …": nghiệm đúng sau hữu hạn phép tính, chi phí $n^3$, cần $p$ |
| 9 cải tiến (vòng mới từ bước 5) | 5, 6 | từ đánh giá một chính sách sang so sánh mọi chính sách: thứ tự, $v_*$, phương trình tối ưu, chứng nhận |
| 10 bài tập | 4, 6 | "Bài tập: …" cuối mạch 4 và mạch 6; bài tổng hợp ở cuối mạch 6 |

Bảy mạch, ≤ 8 (NT-RL-15(a)). Mỗi mạch kết bằng một "Câu hỏi:" đặt sau ý chính cuối (bài học Bài 01). Mạch 7 "Tổng kết" (TB32, NT-RL-9, GC-RL-15).

**Sơ đồ neo** (TB2, NT-RL-14): bốn khối "Bài toán: giá trị khi biết mô hình" → "Phương trình Bellman kỳ vọng" → "Giải hệ tuyến tính" → "Phương trình Bellman tối ưu". Vẽ ở trang "Nội dung". Trang tiêu đề mỗi mạch có bản thu nhỏ với khối của mạch được tô: mạch 2 tô khối 2, mạch 3–4 tô khối 3, mạch 5–6 tô khối 4. "Tổng kết" dùng lại sơ đồ, chỉ ghi tên khối (TB32).

**Khung chung** (CLAUDE.md của học phần):
- Bài toán trung tâm như 1.1.
- Đối tượng chung: MDP hữu hạn $(\mathcal S,\mathcal A,p)$, $\mathcal S^+$, $\gamma$ ngoài bộ; $p(s'\mid s,a)$, $r(s,a)$; chính sách trên trạng thái $\pi(a\mid s)$; $v_\pi$, $q_\pi$; $P_\pi$, $r_\pi$; $v_*$, $q_*$; chính sách tham lam.
- Giả thiết: các tập hữu hạn; luật của môi trường và chính sách không đổi theo thời gian; phần thưởng bị chặn; $0\le\gamma<1$. Trường hợp $\gamma=1$ chỉ khi lượt kết thúc chắc chắn dưới chính sách đang xét, và kiểm trực tiếp ma trận khả nghịch.
- Chuỗi định nghĩa → kết quả → phương pháp: truy hồi của lợi tức (Mệnh đề 02.10) → hai tầng kỳ vọng, tính Markov của phần tương lai → $q_\pi$ theo $v_\pi$, $v_\pi$ theo $q_\pi$ → phương trình Bellman cho $v_\pi$, $q_\pi$ → dạng ma trận, nghiệm duy nhất → thuật toán giải hệ → thứ tự bộ phận, $v_*$, $q_*$ → phương trình Bellman tối ưu, định lý chứng nhận → đọc chính sách tối ưu từ $q_*$.
- Giới hạn: cần biết $p$; chi phí cỡ $n^3$ cho mỗi chính sách; phương trình tối ưu phi tuyến; số chính sách tất định $\lvert\mathcal A\rvert^{\lvert\mathcal S\rvert}$; sự tồn tại nghiệm của phương trình tối ưu chỉ được dẫn.

**Liên kết trên mỗi trang** (bài học Bài 01): mỗi trang nội dung có một câu nối ≤ 12 từ nêu kết quả được thừa hưởng và nhu cầu mới, tính vào mật độ. Storyboard ghi câu này cho từng trang.

### Mạch 1. Mở đầu (khung NT11; ghi chú `## 1. Bài toán đánh giá chính sách khi biết mô hình`)

- **Trang tiêu đề mạch:** không có (mạch mở đầu).
- **Câu chuyện:** Bài 02 tính được giá trị của ba chính sách trên xe đua, mỗi lần bằng một mẹo riêng: chuỗi hình học cho $\pi_1$, liệt kê cho luôn nhanh. Chính sách chọn đều hai hành động ở mỗi trạng thái không có mẹo nào. Câu hỏi là khi đã biết hàm động lực thì phương trình nào xác định giá trị. Cùng câu hỏi xuất hiện khi tính giá trị của một mức tồn kho, và khi một chương trình cờ chọn nước bằng cách nhìn trước một bước với hàm giá trị.
- **Trang (10):**
  1. bìa;
  2. Tiên quyết và quy ước ("Nhắc lại:" Định nghĩa 02.8, 02.9, Mệnh đề 02.10, Định nghĩa 02.12, 02.14, 02.15; "Ký hiệu:" $\mathcal S$, $\mathcal S^+$, $v(\mathrm Q)=0$, $\mathbb E_\pi$, chính sách tất định viết $\pi(s)$);
  3. Mục tiêu học tập;
  4. Nội dung (bảy mạch, sơ đồ neo);
  5. Vấn đề trung tâm;
  6. Bài toán: giá trị của một chính sách bất kỳ (bảng ba chính sách của Bài 02 với cột "cách tính": chuỗi hình học, $1$ mỗi bước, liệt kê; dòng thứ tư chính sách chọn đều với dấu "?");
  7. Ví dụ: xe đua và bốn chính sách tất định (đồ thị chuyển `racing-mdp.svg` của Bài 02 dùng lại; bảng $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_2$; $\pi_{\mathrm{deu}}$ một dòng);
  8. Ứng dụng: quản lý tồn kho (trạng thái là mức tồn, giá trị một mức tồn bằng lãi hôm nay cộng giá trị chiết khấu của mức tồn ngày mai; Bertsekas 2020 Ví dụ 1.3.2, tr. 32–33; Szepesvári 2010 §2.2 Ví dụ 1);
  9. Ứng dụng: nhìn trước một bước với hàm giá trị (chương trình backgammon của Tesauro và AlphaZero chọn nước theo phần thưởng cộng giá trị của thế cờ kế; Bertsekas 2020 §1.1, tr. 2–4);
  10. Câu hỏi: vì sao cách tính $v_{\pi_1}$ của Bài 02 không dùng được cho luôn nhanh.
- Ba trang chữ trước ví dụ đầu (tiên quyết, mục tiêu, vấn đề trung tâm), trang nội dung là hình, đúng TB19. Hiện dần được dùng (NT-RL-15(c)).
- **Câu nối vào** (trang 6, ≤ 12 từ): "Bài 02 tính giá trị bằng mẹo riêng cho từng chính sách." **Câu nối ra** (trang 10): "Cần một hệ thức đúng cho mọi chính sách."
- **"Câu hỏi:" sau ý chính cuối:** trang 10, trắc nghiệm ba phương án: (A) $\gamma=\tfrac12$ quá nhỏ; (B) dưới luôn nhanh, phân phối của trạng thái kế phụ thuộc trạng thái hiện tại; (C) luôn nhanh là chính sách ngẫu nhiên. Đáp án B. Nhầm lẫn thật: câu tự kiểm tra 3 của Bài 02 §5.
- **Bước 1 (bài toán):** cho MDP hữu hạn, chính sách $\pi$ và $\gamma$, tính $v_\pi$ ở mọi trạng thái.
- **Bước 3 (ứng dụng có nguồn):** chỉ các mục "có" của báo cáo nguồn mục 4. Mỗi ứng dụng một dòng "trạng thái, hành động, phần thưởng là gì" và một dòng "phương trình Bellman nằm ở đâu". Khuyến nghị theo MDP (Shani và cộng sự 2005) chỉ đọc được tóm tắt: không nêu (mục 8, rủi ro 9).
- **Ghi chú `## 1.`** (≈ 900 từ): đoạn mở chương (GC-RL-2: kết quả thừa hưởng từ Bài 02, bài toán cụ thể, chương dựng gì, hình cấu trúc chương có đoạn đọc hình); `### 1.1 Từ xe đua của Bài 02` (Ví dụ 03.1); `### 1.2 Ứng dụng` (tồn kho; nhìn trước một bước; PageRank một câu ở §3, không ở đây); câu hỏi tự kiểm tra.
- **Khối giữ/bỏ/chuyển:** §1 cũ (robot, tính Markov, hàm động lực, MDP hữu hạn) bỏ, vì Bài 02 đã có (mục 4); Ví dụ 03.1–03.6 cũ bỏ; hình robot `lec-03` cũ không dùng.

### Mạch 2. Phương trình Bellman kỳ vọng (ghi chú `## 2.`)

- **Trang tiêu đề mạch:** chỉ số, h2 và `p.strand-keys` (NT-RL-18). Khóa: "nhìn trước một bước · $q_\pi$ theo $v_\pi$ · $v_\pi$ theo $q_\pi$ · phương trình Bellman · sơ đồ cập nhật".
- **Câu chuyện:**
  - Lợi tức từ Mát dưới $\pi_1$ là phần thưởng đầu cộng $\tfrac12$ lần lợi tức từ bước sau (Mệnh đề 02.10).
  - Lấy kỳ vọng theo hai tầng: tầng hành động do $\pi$ chọn, tầng phản hồi do $p$ sinh.
  - Phần tương lai sau khi biết trạng thái kế có kỳ vọng $v_\pi(s')$ nhờ tính Markov và tính dừng của $\pi$. Đây là bước deck nguồn tr. 44 bỏ qua (báo cáo nguồn mục 6.1).
  - Kết quả: $q_\pi(s,a)=\sum_{s',r}p(s',r\mid s,a)[r+\gamma v_\pi(s')]$ và $v_\pi(s)=\sum_a\pi(a\mid s)q_\pi(s,a)$. Ghép hai hệ thức cho phương trình Bellman.
  - Trên xe đua, phương trình tại Mát kiểm lại $3{,}5$ trong một dòng; $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$ ra trong một dòng thay cho chuỗi của Ví dụ 02.11.
  - Phương trình nối giá trị của các trạng thái kề nhau nhưng chưa cho cách tính khi mọi giá trị đều chưa biết.
- **Trang (11):**
  1. tiêu đề mạch;
  2. Ví dụ: một bước từ Mát dưới $\pi_1$ (cây hai tầng: một nhánh hành động nhanh, hai nhánh phản hồi $(\mathrm M,2)$, $(\mathrm N,2)$ xác suất $\tfrac12$; dòng thay số $2+\tfrac12(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5)=3{,}5$ hiện dần);
  3. Trực quan: lợi tức bằng phần thưởng đầu cộng lợi tức chiết khấu từ bước sau ("Nhắc lại:" Mệnh đề 02.10(a); hình dòng thời gian tách $G_t$);
  4. Bổ đề. tính Markov của phần tương lai (chỉ phát biểu (b), (d) trên mặt trang; một dòng "Trực quan.": từ $s'$ quá trình bắt đầu lại);
  5. Mệnh đề. $q_\pi$ theo $v_\pi$ (công thức `\underbrace` cho $p$, $r$, $\gamma v_\pi(s')$);
  6. Ví dụ: một bước từ Mát, hành động chậm ($q_{\pi_1}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot3{,}5=2{,}75$; so với ba dòng chuỗi của Bài 02, một dòng);
  7. Mệnh đề. $v_\pi$ theo $q_\pi$ (trung bình theo $\pi$; dòng "Lưu ý:" trung bình, không phải cực đại);
  8. Định lý. phương trình Bellman kỳ vọng cho $v_\pi$ (Sutton và Barto (3.14); `\underbrace` cho bốn thành phần: chọn hành động, phản hồi, phần thưởng, giá trị chiết khấu của trạng thái kế; giả thiết trên mặt trang);
  9. Ý tưởng chứng minh: phương trình Bellman (bốn bước: truy hồi; tầng hành động; tầng phản hồi; tính Markov của phần tương lai, chỉ rõ chỗ dùng tính Markov và tính dừng);
  10. Hệ quả. phương trình Bellman cho $q_\pi$, cùng hai sơ đồ cập nhật (backup diagram) cho $v_\pi$ và $q_\pi$ (Sutton và Barto tr. 59, 61, vẽ lại);
  11. Câu hỏi: chính sách chọn đều ở Mát có $q(\mathrm M,\mathrm{ch})=a$, $q(\mathrm M,\mathrm{nh})=b$; $v(\mathrm M)$ bằng (A) $\max(a,b)$, (B) $\tfrac12(a+b)$, (C) $a+b$. Đáp án B. Nhầm lẫn thật: Nhận xét 03.25 cũ và lời giải `exercises.md` 03.15 cũ ghi lỗi "thay trung bình bằng cực đại".
- **Câu nối vào** (trang 2, ≤ 12 từ): "Lợi tức đã tách được; cần tách giá trị theo cùng cách." **Câu nối ra** (trang 11): "Mỗi trạng thái một phương trình; mọi giá trị đều chưa biết."
- **"Câu hỏi:" sau ý chính cuối:** trang 11, sau Hệ quả.
- **Ví dụ của mạch (NT23, đúng một):** một bước từ Mát dưới $\pi_1$, trang 2 và trang 6 (tiếp, đổi hành động đầu). Kiểm tại Nóng ($1+\tfrac12\cdot3=2{,}5$) chỉ một dòng kết quả ở trang 8.
- **Ghi chú `## 2.`** (≈ 2 400 từ):
  - `### 2.1 Một bước trên xe đua` (Ví dụ 03.2: kiểm $v_{\pi_1}$ tại Mát và Nóng);
  - `### 2.2 Giá trị hành động và giá trị trạng thái` (Bổ đề 03.1 hai tầng kỳ vọng; Bổ đề 03.2 tính Markov của phần tương lai, giữ đủ bốn phần (a)–(d), chứng minh đầy đủ ở Đọc thêm; Mệnh đề 03.3, Ví dụ 03.3, Mệnh đề 03.4);
  - `### 2.3 Phương trình Bellman cho $v_\pi$ và $q_\pi$` (Định lý 03.5 với chứng minh bốn bước; Hệ quả 03.6; Nhận xét 03.7 chỗ dùng tính Markov, trung bình khác cực đại; hình sơ đồ cập nhật có đoạn đọc hình);
  - Bài tập 03.1; câu hỏi tự kiểm tra.
- **Khối:** Bổ đề 03.18 cũ (truy hồi) bỏ, dẫn Mệnh đề 02.10(a); Bổ đề 03.19, 03.20 cũ thành Bổ đề 03.1, 03.2; Định lý 03.21 cũ thành 03.5; Mệnh đề 03.22, 03.23 cũ thành 03.3, 03.4; Hệ quả 03.24 cũ thành 03.6; Nhận xét 03.25 cũ thành 03.7; nhãn "Điều kiện áp dụng." bỏ hết (GC-RL-7); Ví dụ 03.12, 03.13 cũ (pin thấp) thay bằng Ví dụ 03.2, 03.3.

### Mạch 3. Dạng ma trận và nghiệm duy nhất (ghi chú `## 3.`)

- **Trang tiêu đề mạch:** khóa "ma trận chuyển $P_\pi$ · vector $r_\pi$ · dạng ma trận · nghiệm duy nhất · $\gamma=1$".
- **Câu chuyện:**
  - Viết phương trình Bellman của $\pi_1$ tại Mát và Nóng được hai phương trình tuyến tính, hai ẩn.
  - Gộp trung bình theo $\pi$ vào từng hàng: ma trận chuyển $P_\pi$ của chuỗi Markov cảm sinh và vector phần thưởng kỳ vọng $r_\pi$ (deck nguồn tr. 30, 34, sửa sang ký hiệu Sutton và Barto). Hàng của một trạng thái có chuyển vào $\mathrm Q$ có tổng nhỏ hơn $1$, vì cột của trạng thái kết thúc bị bỏ.
  - Hệ trở thành $v=r_\pi+\gamma P_\pi v$ (deck nguồn tr. 47, sửa hàng cuối thành $\mathcal P_{n1}\dots\mathcal P_{nn}$).
  - Phép nhân với $P_\pi$ không làm tăng phần tử lớn nhất về trị tuyệt đối, nên với $\gamma<1$ hệ thuần nhất chỉ có nghiệm $0$: ma trận $I-\gamma P_\pi$ khả nghịch và $v_\pi$ là nghiệm duy nhất. Khai triển $\sum_k\gamma^kP_\pi^kr_\pi$ là kỳ vọng phần thưởng theo từng bước.
  - Với $\gamma=1$, luôn chậm cho $(I-P)\mathbf 1=0$ và hệ $v(\mathrm M)=1+v(\mathrm M)$ vô nghiệm; luôn nhanh vẫn khả nghịch vì lượt kết thúc chắc chắn, và cho $(-6;-10)$, khớp Ví dụ 02.10.
  - Ý tưởng thuật toán: giải một lần hệ $n$ ẩn. Một cập nhật tính tay: nghịch đảo $2\times2$ cho $\pi_1$ ra $(3{,}5;2{,}5)$.
- **Trang (10):**
  1. tiêu đề mạch;
  2. Bài toán: hai phương trình, hai ẩn (hệ của $\pi_1$ viết đủ; ẩn $v(\mathrm M)$, $v(\mathrm N)$);
  3. Định nghĩa. ma trận chuyển và vector phần thưởng của một chính sách (công thức `\underbrace` cho trung bình theo $\pi$; tên "chuỗi Markov cảm sinh", "quá trình phần thưởng Markov" (Markov reward process, MRP) một lần);
  4. Ví dụ: ma trận của $\pi_1$ (bảng hai hàng; $P_{\pi_1}$ mọi phần tử $\tfrac12$, $r_{\pi_1}=(2;1)$; hiện dần từng hàng);
  5. Mệnh đề. dạng ma trận $(I-\gamma P_\pi)v_\pi=r_\pi$;
  6. Định lý. nghiệm duy nhất khi $\gamma<1$ ((a) khả nghịch, (b) $v_\pi=(I-\gamma P_\pi)^{-1}r_\pi$, (c) chuỗi Neumann; giả thiết trên mặt trang; một dòng "Phạm vi" cho $\gamma=1$ có kết thúc chắc chắn, Sutton và Barto §4.1 tr. 74);
  7. Ý tưởng chứng minh: nghiệm duy nhất (ba bước: $\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty$; $x=\gamma P_\pi x\Rightarrow x=0$; $v_\pi$ là một nghiệm theo Định lý 03.5);
  8. Ví dụ: hệ suy biến khi $\gamma=1$ (luôn chậm: hai hàng tổng $1$, vector toàn $1$ trong hạt nhân, hệ vô nghiệm; một dòng kết quả: luôn nhanh vẫn khả nghịch, $(-6;-10)$);
  9. Ý tưởng: giải một lần, nghịch đảo cho $\pi_1$ ($I-\tfrac12P_{\pi_1}$, định thức $\tfrac12$, nghịch đảo có hàng $(\tfrac32,\tfrac12)$, $(\tfrac12,\tfrac32)$, $v=(3{,}5;2{,}5)$; một phép tính mỗi dòng, hiện dần);
  10. Câu hỏi: với $\gamma=1$, chính sách nào làm $I-P_\pi$ suy biến: (A) luôn chậm, (B) luôn nhanh, (C) cả hai. Đáp án A. Nhầm lẫn thật: PDF Bài 04 gốc tr. 4 và Bài tập tuần 3 bài 6 chỉ nêu $\gamma\in[0,1)$ và bỏ trường hợp kết thúc chắc chắn (báo cáo nguồn mục 6.1).
- **Câu nối vào** (trang 2): "Mỗi trạng thái một phương trình; gom lại thành một hệ." **Câu nối ra** (trang 10): "Hệ có nghiệm duy nhất; cần quy trình giải cho MDP bất kỳ."
- **"Câu hỏi:" sau ý chính cuối:** trang 10, sau trang ý tưởng.
- **Ví dụ của mạch (NT23):** ma trận của $\pi_1$, trang 4 rồi trang 9 (tiếp, nghịch đảo). Trang 8 là phản ví dụ trên chính ví dụ chung (luật cố định: tính là một lần dùng lại ví dụ chung).
- **Ghi chú `## 3.`** (≈ 1 700 từ):
  - `### 3.1 Ma trận chuyển và vector phần thưởng của một chính sách` (Định nghĩa 03.8, Ví dụ 03.4);
  - `### 3.2 Dạng ma trận và nghiệm duy nhất` (Mệnh đề 03.9, Định lý 03.10 với chứng minh, Ví dụ 03.5 phản ví dụ $\gamma=1$, Ví dụ 03.6 nghịch đảo cho $\pi_1$; nghĩa của chuỗi Neumann theo từng bước một đoạn);
  - một câu: cùng dạng hệ xuất hiện ở PageRank, $v=\beta Mv+(1-\beta)e/n$ (Leskovec, Rajaraman và Ullman, MMDS ấn bản 3, §5.1.5, tr. 186), là liên hệ cấu trúc, không phải MDP;
  - Bài tập 03.2; câu hỏi tự kiểm tra.
- **Khối:** Định nghĩa 03.26, Mệnh đề 03.27, Định lý 03.28 cũ thành 03.8, 03.9, 03.10; Ví dụ 03.14, 03.16, 03.17 cũ (robot) thay bằng Ví dụ 03.4, 03.6; phản ví dụ $\gamma=1$ của robot thay bằng luôn chậm; phản ví dụ tập trạng thái vô hạn giữ một câu.

### Mạch 4. Đánh giá chính sách bằng giải hệ (ghi chú `## 4.`; thuật toán chính, vòng rút gọn)

- **Trang tiêu đề mạch:** khóa "lập hệ · giải hệ · phần dư · giá trị hành động · chi phí $n^3$".
- **Câu chuyện:**
  - Thuật toán gói ba việc của mạch 3 thành ba hàm con: `LẬP-HỆ` (từ $p$, $\pi$ ra $P_\pi$, $r_\pi$), `GIẢI-TUYẾN-TÍNH` (khử Gauss), `KIỂM-PHẦN-DƯ`; hàm thứ tư `TÍNH-Q` lấy $v_\pi$ ra $q_\pi$ theo Mệnh đề 03.3.
  - Chạy trên luôn nhanh: hàng Nóng của $P_{\pi_{\mathrm{nh}}}$ bằng $0$ vì xe vào Quá nhiệt; $v(\mathrm N)=-10$, rồi $\tfrac34v(\mathrm M)=-\tfrac12$, $v(\mathrm M)=-\tfrac23$; phần dư $0$; khớp phép liệt kê của Ví dụ 02.10.
  - `TÍNH-Q` cho $q_{\pi_{\mathrm{nh}}}(\mathrm M,\mathrm{ch})=\tfrac23>-\tfrac23$ và $q_{\pi_{\mathrm{nh}}}(\mathrm N,\mathrm{ch})=-\tfrac53>-10$: đổi hành động đầu thì được nhiều hơn, câu hỏi mở mạch 5.
  - Cài đặt: thứ tự trạng thái cố định, bỏ cột trạng thái kết thúc, giải hệ thay vì tính nghịch đảo, kiểm tổng xác suất và phần dư.
  - Đánh giá: thuật toán trực tiếp, dừng sau hữu hạn phép tính; thời gian cỡ $n^3$, bộ nhớ $n^2$, cần biết $p$.
- **Trang (9):**
  1. tiêu đề mạch;
  2. Thuật toán. `ĐÁNH-GIÁ-GIẢI-HỆ`$(p,\pi,\gamma)$ (hai cột; mỗi thủ tục ≤ 20 dòng: `LẬP-HỆ`, `GIẢI-TUYẾN-TÍNH`, `KIỂM-PHẦN-DƯ`, `TÍNH-Q`; "Đầu vào:", "Đầu ra:" trên mặt trang);
  3. Chạy tay: luôn nhanh, `LẬP-HỆ` (bảng một dòng mỗi trạng thái: $r_\pi(s)$, hàng của $P_\pi$; hiện dần);
  4. Chạy tay: luôn nhanh, `GIẢI-TUYẾN-TÍNH` và `KIỂM-PHẦN-DƯ` (một phép tính mỗi dòng: phương trình Nóng, thế vào phương trình Mát, $-\tfrac23$; phần dư; "Diễn giải:" khớp Ví dụ 02.10);
  5. Chạy tay: luôn nhanh, `TÍNH-Q` (bảng bốn cặp, một phép tính mỗi dòng: $q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot(-\tfrac23)=\tfrac23$; $q(\mathrm M,\mathrm{nh})=v(\mathrm M)=-\tfrac23$; $q(\mathrm N,\mathrm{ch})=1+\tfrac12\bigl(\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10)\bigr)=-\tfrac53$; $q(\mathrm N,\mathrm{nh})=-10$; tô hai cặp có $q>v$);
  6. Cài đặt (điểm lưu ý, không mã: thứ tự trạng thái; cột trạng thái kết thúc; `solve` thay nghịch đảo; kiểm đầu vào; phần dư theo dung sai);
  7. Hội tụ: phép giải trực tiếp (dừng sau hữu hạn phép tính khi $\gamma<1$; chi phí thời gian, bộ nhớ; cần $p$; "Bảo đảm:" theo Định lý 03.10);
  8. Câu hỏi: với $n=1000$ trạng thái, khử Gauss cần cỡ bao nhiêu phép tính (kết quả cụ thể: cỡ $10^9$; với $n=10^6$: $10^{18}$);
  9. Bài tập: kiểm phương trình Bellman trên lưới $5\times5$ (Sutton và Barto Bài tập 3.14; đề trên mặt trang, không có lời giải; dữ kiện Ví dụ 3.5 viết đủ).
- **Câu nối vào** (trang 2): "Ba việc của mạch trước thành ba hàm con." **Câu nối ra** (trang 9): "Đánh giá được từng chính sách; cần so sánh để chọn."
- **"Câu hỏi:" sau ý chính cuối:** trang 8, sau trang "Hội tụ: …".
- **Ví dụ của mạch (NT23):** luôn nhanh, trang 3–5 (một lượt chạy chia ba trang tiếp nối).
- **Ghi chú `## 4.`** (≈ 1 500 từ, mã không tính):
  - `### 4.1 Thuật toán` (Thuật toán 03.11 với bốn hàm con; câu dẫn: cập nhật tính tay của Ví dụ 03.6 là bước 5);
  - `### 4.2 Chạy tay trên chính sách luôn nhanh` (Ví dụ 03.7, dùng tên hàm con);
  - `### 4.3 Cài đặt` (bốn hàm trong khối ```` ```python fold ````: `lap_he`, `giai_tuyen_tinh`, `kiem_phan_du`, `tinh_q`, mỗi hàm 10–30 dòng, dùng `numpy.linalg.solve`; dòng `assert` khớp Ví dụ 03.7 nằm ở scratchpad của người viết mã, không trong ghi chú);
  - `### 4.4 Chi phí và giới hạn` (Nhận xét 03.12; "Trong thực hành." một lần: notebook CartPole của Bài 04 giải hệ $324$ ẩn bằng `np.linalg.solve`, chỉ khi người viết kiểm lại được trong notebook);
  - Bài tập 03.3; câu hỏi tự kiểm tra.
- **Khối:** Thuật toán 03.29 cũ thành 03.11, rút bước kiểm đầu vào thành một dòng, tách hàm con; Nhận xét 03.30 cũ thành 03.12; Nhận xét 03.31 cũ bỏ (ý chuyển vào câu nối sang §5).

### Mạch 5. Thứ tự giữa các chính sách và giá trị tối ưu (ghi chú `## 5.`; mở vòng cải tiến)

- **Trang tiêu đề mạch:** khóa "so sánh hai chính sách · thứ tự bộ phận · $v_*$ · $q_*$ · chính sách tối ưu".
- **Câu chuyện:**
  - Giải hệ cho bốn chính sách tất định ở $\gamma=\tfrac12$: $\pi_1$ $(3{,}5;2{,}5)$, luôn chậm $(2;2)$, $\pi_2$ (chậm ở Mát, nhanh ở Nóng) $(2;-10)$, luôn nhanh $(-\tfrac23;-10)$. $\pi_1$ lớn nhất ở cả hai trạng thái.
  - Với $\gamma=0$, giá trị là phần thưởng một bước: luôn chậm $(1;1)$, luôn nhanh $(2;-10)$; mỗi chính sách hơn ở một trạng thái, nên hai chính sách không so sánh được. $\pi_1$ $(2;1)$ vẫn lớn hơn hoặc bằng cả hai ở mọi trạng thái.
  - So sánh theo từng trạng thái cho một thứ tự bộ phận (Sutton và Barto §3.6, tr. 62). $v_*(s)$ là cực đại của $v_\pi(s)$ trên mọi chính sách trên trạng thái (Định nghĩa 02.12; Szepesvári 2010 tr. 14), $q_*$ tương tự; chính sách tối ưu đạt $v_*$ ở mọi trạng thái.
  - Cực đại lấy riêng ở từng trạng thái; một chính sách đạt cực đại ở mọi trạng thái cùng lúc là điều phải chứng minh, và vô số chính sách ngẫu nhiên không liệt kê được.
- **Trang (7):**
  1. tiêu đề mạch;
  2. Bài toán: tìm chính sách tốt nhất (bảng bốn chính sách × hai trạng thái ở $\gamma=\tfrac12$, kết quả của `ĐÁNH-GIÁ-GIẢI-HỆ`; $\pi_2$ có một dòng tính $v(\mathrm M)=1+\tfrac12v(\mathrm M)=2$);
  3. Ví dụ: hai chính sách không so sánh được ($\gamma=0$; hình hai cột theo trạng thái; một phép tính mỗi dòng: $v_\pi(s)=r(s,\pi(s))$; $\pi_1$ trội cả hai);
  4. Định nghĩa. thứ tự giữa các chính sách ($\pi\ge\pi'$ khi $v_\pi(s)\ge v_{\pi'}(s)$ với mọi $s$; ví dụ và phản ví dụ chỉ dẫn hai trang trước);
  5. Định nghĩa. giá trị tối ưu và chính sách tối ưu ($v_*$, $q_*$ với `\underbrace` cho "cực đại trên chính sách"; lớp chính sách là chính sách trên trạng thái);
  6. Nhận xét. cực đại lấy riêng ở từng trạng thái (một dòng "Lưu ý:" sự tồn tại một chính sách đạt ở mọi trạng thái là kết quả, có ở mạch sau dưới dạng chứng nhận);
  7. Câu hỏi: với $\gamma=0$, luôn chậm $(1;1)$ và luôn nhanh $(2;-10)$: (A) luôn nhanh tốt hơn vì lớn hơn ở Mát, trạng thái xuất phát; (B) luôn chậm tốt hơn vì tổng lớn hơn; (C) không so sánh được. Đáp án C. Nhầm lẫn: so ở trạng thái xuất phát (lượt của Ví dụ 02.1 bắt đầu ở Mát) hoặc so bằng tổng.
- **Câu nối vào** (trang 2): "Đã đánh giá được từng chính sách; cần so sánh chúng." **Câu nối ra** (trang 7): "Liệt kê không phủ được chính sách ngẫu nhiên; cần một phương trình."
- **"Câu hỏi:" sau ý chính cuối:** trang 7, sau Nhận xét.
- **Ví dụ của mạch (NT23):** $\gamma=0$, trang 3. Bảng $\gamma=\tfrac12$ ở trang 2 là kết quả của thuật toán, một dòng mỗi chính sách; chỉ $\pi_2$ có một dòng tính.
- **Ghi chú `## 5.`** (≈ 1 200 từ):
  - `### 5.1 So sánh bốn chính sách tất định` (Ví dụ 03.8);
  - `### 5.2 Thứ tự bộ phận` (Định nghĩa 03.13, Ví dụ 03.9 với $\gamma=0$);
  - `### 5.3 Giá trị tối ưu và chính sách tối ưu` (Định nghĩa 03.14 gồm $v_*$, $q_*$, chính sách tối ưu; Nhận xét 03.15: cực đại theo từng trạng thái; lớp chính sách; chính sách phụ thuộc lịch sử chỉ nêu ở Đọc thêm);
  - Bài tập 03.4; câu hỏi tự kiểm tra.
- **Khối:** mới hoàn toàn (ghi chú cũ không có phần tối ưu).

### Mạch 6. Phương trình Bellman tối ưu (ghi chú `## 6.`; cải tiến, vòng rút gọn)

- **Trang tiêu đề mạch:** khóa "cực đại thay trung bình · chính sách tham lam · chứng nhận tối ưu · $q_*$ · giới hạn của giải trực tiếp".
- **Câu chuyện:**
  - Liệt kê chỉ so được bốn chính sách tất định; chưa loại được khả năng một chính sách ngẫu nhiên vượt $\pi_1$ ở một trạng thái.
  - Nếu sau bước đầu tác tử đã hành động tối ưu, bước đầu chỉ cần chọn hành động có $r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)v_*(s')$ lớn nhất: trung bình theo $\pi$ trong phương trình Bellman được thay bằng cực đại theo $a$ (Sutton và Barto (3.19), (3.20), tr. 63–64; PDF Bài 04 gốc tr. 8).
  - Định lý chứng nhận: nếu $v$ thỏa phương trình Bellman tối ưu và $\pi$ tham lam theo $v$, thì $v=v_\pi$ (Định lý 03.10) và $v\ge v_{\pi'}$ với mọi chính sách $\pi'$, vì $(I-\gamma P_{\pi'})^{-1}=\sum_k\gamma^kP_{\pi'}^k$ có mọi phần tử không âm. Vậy $v=v_*$, $\pi$ tối ưu và phương trình có nhiều nhất một nghiệm. Chứng minh chỉ cần công cụ của mạch 3 (báo cáo nguồn mục 3, kiểm theo Szepesvári 2010 Phụ lục A.2 Định lý 2, Hệ quả 5). Sự tồn tại nghiệm chỉ phát biểu và dẫn (Sutton và Barto tr. 64; Szepesvári tr. 14).
  - Trên xe đua: $v=(3{,}5;2{,}5)$ cho $q=(2{,}75;\ 3{,}5;\ 2{,}5;\ -10)$; ở Mát $\max\{2{,}75;3{,}5\}=3{,}5$, ở Nóng $\max\{2{,}5;-10\}=2{,}5$. $v$ thỏa phương trình tối ưu, $\pi_1$ tham lam theo $v$, nên $\pi_1$ tối ưu và $q_*=q_{\pi_1}$ (Ví dụ 02.11).
  - Với $\gamma=0{,}9$: $v_*=(15{,}5;14{,}5)$, chính sách tối ưu vẫn là $\pi_1$, vì $q_{\pi_1}(\mathrm M,\mathrm{nh})-q_{\pi_1}(\mathrm M,\mathrm{ch})=1-\tfrac\gamma2>0$ với mọi $\gamma<1$ (báo cáo nguồn mục 1.3). Với chi phí mỗi bước $c=13$ của Ví dụ 02.12, chính sách tối ưu đổi thành luôn nhanh: $v_*=(-\tfrac{67}3;-23)$.
  - Giới hạn: phương trình có cực đại không phải hệ tuyến tính; số chính sách tất định là $\lvert\mathcal A\rvert^{\lvert\mathcal S\rvert}$; mỗi lần đánh giá tốn cỡ $n^3$ và cần $p$; backgammon có khoảng $10^{20}$ trạng thái (Sutton và Barto §3.6, tr. 66). Có $q_*$ thì chọn hành động không cần $p$ (tr. 65).
  - Bài tập tổng hợp: Sutton và Barto Bài tập 3.22 (chính sách tối ưu đổi theo $\gamma$), dùng phương trình kỳ vọng để tính giá trị hai chính sách và thứ tự để chọn. Bài này bù chỗ xe đua không cho thấy chính sách tối ưu đổi theo $\gamma$ (mục 3).
- **Trang (14):**
  1. tiêu đề mạch;
  2. Bài toán: so $\pi_1$ với mọi chính sách ngẫu nhiên (bốn chính sách tất định đã so; chính sách ngẫu nhiên là một đoạn liên tục, hình hai trục $\pi(\mathrm{nh}\mid\mathrm M)$, $\pi(\mathrm{nh}\mid\mathrm N)$ với bốn góc là bốn chính sách tất định);
  3. Trực quan: thay trung bình bằng cực đại (hai sơ đồ cập nhật cạnh nhau, sơ đồ tối ưu có cung cực đại; Sutton và Barto Hình 3.4, tr. 64, vẽ lại; dòng phương trình Bellman tối ưu cho $v_*$);
  4. Định nghĩa. chính sách tham lam theo một hàm giá trị (theo $v$ qua $p$; theo $q$ trực tiếp; quy tắc phá hòa (tie-breaking) một dòng);
  5. Định lý. chứng nhận tối ưu (giả thiết: MDP hữu hạn, $\gamma<1$, $v$ thỏa phương trình Bellman tối ưu; kết luận (a) mọi $\pi$ tham lam theo $v$ có $v_\pi=v$, (b) $v\ge v_{\pi'}$ với mọi $\pi'$; vì vậy $v=v_*$ và nghiệm là duy nhất; một dòng "Lưu ý:" tồn tại nghiệm được dẫn, không chứng minh ở đây);
  6. Ý tưởng chứng minh: chứng nhận tối ưu (bốn bước: $v=r_\pi+\gamma P_\pi v$ nên $v=v_\pi$; với $\pi'$ bất kỳ $v\ge r_{\pi'}+\gamma P_{\pi'}v$; $(I-\gamma P_{\pi'})(v-v_{\pi'})\ge0$; nghịch đảo không âm theo chuỗi Neumann nên $v\ge v_{\pi'}$);
  7. Hệ quả. phương trình Bellman tối ưu cho $q_*$; $v_*(s)=\max_aq_*(s,a)$; chính sách tham lam theo $q_*$ là tối ưu, không cần $p$ để chọn hành động;
  8. Ví dụ: chứng nhận $\pi_1$ trên xe đua (bảng bốn cặp $(s,a)$: công thức rồi số; cực đại ở mỗi trạng thái; hiện dần);
  9. Ví dụ: chứng nhận $\pi_1$ trên xe đua, đọc chính sách từ $q_*$ (bảng $q_*$ tô hành động cực đại; kết luận $\pi_*=\pi_1$, $v_*=(3{,}5;2{,}5)$; một dòng kết quả $\gamma=0{,}9$);
  10. Giới hạn của phép giải trực tiếp (bảng ba dòng: cực đại làm hệ phi tuyến; $\lvert\mathcal A\rvert^{\lvert\mathcal S\rvert}$ chính sách, xe đua có $4$; cần $p$ và $n^3$ mỗi lần giải; backgammon $10^{20}$ trạng thái; không nêu tên bài sau);
  11. Câu hỏi: với chi phí mỗi bước $c=13$, $v_*=(-\tfrac{67}3;-23)$; ở Nóng hành động tham lam là gì? Kết quả: nhanh, vì $q_*(\mathrm N,\mathrm{nh})=-23>q_*(\mathrm N,\mathrm{ch})=1-13+\tfrac12\bigl(\tfrac12\cdot(-\tfrac{67}3)+\tfrac12\cdot(-23)\bigr)=-\tfrac{70}3$. Nhầm lẫn thật: cho rằng quá nhiệt luôn tệ hơn; Ví dụ 02.12 của Bài 02 cho thấy ngược lại khi $c>12{,}5$;
  12. Bài tập: $v_*$, $q_*$ và chính sách tối ưu (Sutton và Barto Bài tập 3.25–3.28 gộp; đề trên mặt trang, không có lời giải);
  13. Bài tập tổng hợp: chính sách tối ưu đổi theo hệ số chiết khấu (đề, hình MDP một quyết định vẽ lại);
  14. Bài tập tổng hợp: chính sách tối ưu đổi theo hệ số chiết khấu, lời giải ("Lời giải:" trên mặt trang, một bước một dòng: $v_{\mathrm{trái}}=\tfrac1{1-\gamma^2}$, $v_{\mathrm{phải}}=\tfrac{2\gamma}{1-\gamma^2}$; $\gamma=0$: trái; $\gamma=0{,}9$: phải; $\gamma=0{,}5$: bằng nhau, cả hai tối ưu);
- **Câu nối vào** (trang 2): "Bốn chính sách tất định đã so; còn vô số chính sách ngẫu nhiên." **Câu nối ra** (trang 14): "Phương trình tối ưu có cực đại; giải hệ tuyến tính không đủ."
- **"Câu hỏi:" sau ý chính cuối:** trang 11, sau trang giới hạn.
- **Ví dụ của mạch (NT23):** chứng nhận $\pi_1$, trang 8–9. $\gamma=0{,}9$ và $c=13$ là dòng kết quả (trang 9, trang 11); tính đủ ở Bài tập 03.5, 03.6.
- **Ghi chú `## 6.`** (≈ 1 900 từ):
  - `### 6.1 Cực đại thay trung bình` (dẫn dắt; Định nghĩa 03.16 chính sách tham lam);
  - `### 6.2 Phương trình Bellman tối ưu và chứng nhận tối ưu` (Định lý 03.17 với chứng minh đầy đủ; Hệ quả 03.18; Ví dụ 03.10 trên xe đua; phát biểu tồn tại nghiệm có dẫn nguồn, GC25);
  - `### 6.3 Giới hạn của phép giải trực tiếp` (Nhận xét 03.19; "Trong thực hành." một lần: chương trình backgammon và AlphaZero chọn nước tham lam theo một hàm giá trị học được (Bertsekas 2020 §1.1); tối ưu chỉ là lý tưởng khi tính toán và bộ nhớ có hạn, Sutton và Barto §3.7 một câu);
  - Bài tập 03.5, 03.6; câu hỏi tự kiểm tra.
- **Khối:** mới hoàn toàn.

### Mạch 7. Tổng kết (ghi chú `## Tóm tắt chương`; GC-RL-15, TB32, NT-RL-9)

- **Trang tiêu đề mạch:** khóa "Bellman kỳ vọng · giải hệ · thứ tự · Bellman tối ưu".
- **Câu chuyện:**
  - Sơ đồ neo cuối chỉ ghi tên khối.
  - Câu trả lời định tính: khi biết hàm động lực và $\gamma<1$, giá trị của một chính sách là nghiệm duy nhất của hệ tuyến tính Bellman; giá trị tối ưu là nghiệm duy nhất của phương trình Bellman tối ưu, và chính sách tham lam theo nghiệm đó là tối ưu.
  - Điều kiện: tính Markov của trạng thái, chính sách không đổi theo thời gian, tập hữu hạn. Giới hạn: cần $p$, chi phí lớn, phương trình tối ưu phi tuyến.
- **Trang (8):**
  1. tiêu đề mạch;
  2. Sơ đồ neo cuối;
  3. Vấn đề trung tâm: kết luận;
  4. Bảng tổng kết (`Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán`: phương trình Bellman kỳ vọng; nghiệm duy nhất; đánh giá bằng giải hệ; phương trình Bellman tối ưu và chứng nhận; chính sách tham lam theo $q_*$);
  5. Bảng phương pháp (`Phương pháp | Quy tắc | Dữ liệu dùng | Bảo đảm | Giới hạn`: giải hệ cho $v_\pi$; chứng nhận bằng phương trình tối ưu);
  6. Câu hỏi tự kiểm tra ("Câu hỏi: trả lời và nêu kết quả đã dùng.", 2–4 câu định tính, một câu vận dụng sang tình huống mới);
  7. Bài tập về nhà (bảng `Mục | Bài tập`, liên kết trình xem);
  8. Tài liệu tham khảo (một dòng sang Bài 04).
- Hiện dần được dùng. Không số của ví dụ xe đua (TB32).
- **Câu nối vào** (trang 2): "Hai phương trình đã có; ghép thành câu trả lời." **Câu nối ra** (trang 8): một dòng sang Bài 04 ở trang tài liệu tham khảo (NT-RL-9).
- **"Câu hỏi:" sau ý chính cuối:** trang 6.

**Tổng số trang dự kiến:** 10 + 11 + 10 + 9 + 7 + 14 + 8 = **69** (≤ 72). Không có mạch "Phụ lục". Nếu thiếu chỗ, bỏ trước: trang 3 mạch 2 (trực quan truy hồi, gộp vào trang 2), trang 6 mạch 5 (gộp vào Định nghĩa), trang 2 mạch 6 (gộp vào trang 3).

### Phân loại chủ đề và `note-topic-id` (GC-RL-12)

| `note-topic-id` | Chủ đề | Nhóm | Mục ghi chú | Mạch |
|---|---|---|---|---|
| `lec-03-topic-01` | Bài toán đánh giá chính sách khi biết mô hình; xe đua; ứng dụng | `cốt lõi` | §1 | 1 |
| `lec-03-topic-02` | Nhìn trước một bước; $q_\pi$ theo $v_\pi$, $v_\pi$ theo $q_\pi$; tính Markov của phần tương lai | `cốt lõi` | §2.1–2.2 | 2 |
| `lec-03-topic-03` | Phương trình Bellman kỳ vọng cho $v_\pi$, $q_\pi$; sơ đồ cập nhật | `cốt lõi` | §2.3 | 2 |
| `lec-03-topic-04` | Ma trận chuyển và vector phần thưởng của một chính sách | `cầu nối` | §3.1 | 3 |
| `lec-03-topic-05` | Dạng ma trận, nghiệm duy nhất, chuỗi Neumann, $\gamma=1$ | `cốt lõi` | §3.2 | 3 |
| `lec-03-topic-06` | Thuật toán đánh giá chính sách bằng giải hệ; cài đặt; chi phí | `cốt lõi` | §4 | 4 |
| `lec-03-topic-07` | Thứ tự bộ phận; $v_*$, $q_*$; chính sách tối ưu | `cốt lõi` | §5 | 5 |
| `lec-03-topic-08` | Phương trình Bellman tối ưu; chính sách tham lam; chứng nhận tối ưu | `cốt lõi` | §6.1–6.2 | 6 |
| `lec-03-topic-09` | Giới hạn của phép giải trực tiếp | `cầu nối` | §6.3 | 6 |
| `lec-03-topic-10` | Tình huống: lưới $5\times5$; CartPole rời rạc hóa | `bổ sung` | Tình huống | — |
| `lec-03-topic-11` | Đọc thêm: chứng minh tính Markov của phần tương lai; $\gamma=1$ với lượt kết thúc chắc chắn; tồn tại nghiệm và chính sách phụ thuộc lịch sử | `đọc thêm` | `## Đọc thêm: …` | — |

Số `topic-NN` là số mới. Storyboard ánh xạ `data-slide-id` (`L03-k-NN`, trang tiêu đề `L03-k-00`) về các số này. Bảng không xuất hiện trong ghi chú (GC-RL-12).

### Hình SVG (người vẽ hình, NT25, NT30, TB10, NT-RL-15(f))

- **Dùng lại của Bài 02** (chép sang `img/lec-03/`, vì mỗi bài giữ hình của mình): `racing-mdp.svg`, `racing-values.svg`.
- **Vẽ mới:**
  - sơ đồ neo bốn khối;
  - cây một bước hai tầng từ Mát dưới $\pi_1$ (nhánh hành động, nhánh phản hồi, giá trị ở lá);
  - dòng thời gian tách $G_t=R_{t+1}+\gamma G_{t+1}$;
  - hai sơ đồ cập nhật cho $v_\pi$, $q_\pi$; hai sơ đồ tối ưu có cung cực đại (theo cách vẽ Sutton và Barto tr. 59, 61, 64);
  - ma trận $P_{\pi_1}$ đặt cạnh đồ thị chuyển dưới $\pi_1$;
  - hai cột giá trị theo trạng thái cho $\gamma=0$ (luôn chậm, luôn nhanh, $\pi_1$);
  - hình vuông chính sách $[0,1]^2$ với bốn góc là bốn chính sách tất định;
  - bảng $q_*$ có tô hành động cực đại (bảng HTML, không SVG, nếu đủ);
  - MDP một quyết định trái/phải của Sutton và Barto Bài tập 3.22 (vẽ lại);
  - lưới $5\times5$ có $\mathrm A$, $\mathrm B$ và giá trị $v_\pi$ (dùng lại hình của ghi chú cũ nếu số khớp báo cáo nguồn mục 2).
- **Bỏ:** mọi hình robot của Bài 03 cũ; hình cấu trúc chương cũ vẽ lại theo sơ đồ neo.
- Không ảnh raster; ảnh của deck nguồn (Student, tr. 31–35, 41–46, 50, 54) không dùng (VP10).

## 3. Ví dụ chung của bài (TB25, TB14, TB24, TB29)

**Lựa chọn:** xe đua ba trạng thái của Bài 02 (Ví dụ 02.1), theo bài giảng về MDP của CS188 (Klein và Abbeel, UC Berkeley), với hai điểm học phần bổ sung (Nóng–nhanh nhận $-10$; Quá nhiệt kết thúc). Nguồn ghi đúng như Bài 02: tiêu đề Ví dụ 03.1 mở bằng "Nhắc lại:" Ví dụ 02.1, không thêm ghi chú nguồn mới (báo cáo nguồn mục 7). Deck nguồn tr. 55 dùng cùng xe đua với chính sách chọn đều và $\gamma=1$ nhưng không ghi số; học phần tính $(0;-6)$.

**Dữ kiện** (nhắc ở Ví dụ 03.1 và ở "Hướng dẫn và ký hiệu" của `exercises.md`; không chép lại bảng ở mọi khối mà dẫn Ví dụ 02.5 kèm sáu dòng gọn):

| $s$ | $a$ | $s'$ | $r$ | $p(s',r\mid s,a)$ |
|---|---|---|---:|---:|
| $\mathrm M$ | chậm | $\mathrm M$ | $1$ | $1$ |
| $\mathrm M$ | nhanh | $\mathrm M$ | $2$ | $\tfrac12$ |
| $\mathrm M$ | nhanh | $\mathrm N$ | $2$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm M$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | chậm | $\mathrm N$ | $1$ | $\tfrac12$ |
| $\mathrm N$ | nhanh | $\mathrm Q$ | $-10$ | $1$ |

$\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathrm Q$ kết thúc, $v(\mathrm Q)=0$; $r(\mathrm M,\mathrm{ch})=1$, $r(\mathrm M,\mathrm{nh})=2$, $r(\mathrm N,\mathrm{ch})=1$, $r(\mathrm N,\mathrm{nh})=-10$. Hệ số chiết khấu chính $\gamma=\tfrac12$; $\gamma=0$ ở mạch 5; $\gamma=0{,}9$ và $\gamma=1$ chỉ ở dòng kết quả và bài tập.

**Năm chính sách** (bốn tất định, một ngẫu nhiên):

| Chính sách | Ở $\mathrm M$ | Ở $\mathrm N$ | Ghi chú |
|---|---|---|---|
| $\pi_1$ | nhanh | chậm | Bài 02 |
| $\pi_{\mathrm{ch}}$ (luôn chậm) | chậm | chậm | Bài 02 |
| $\pi_{\mathrm{nh}}$ (luôn nhanh) | nhanh | nhanh | Bài 02 |
| $\pi_2$ | chậm | nhanh | Bài 02 gọi $\pi'$ (Bài tập 02.7); Bài 03 đổi tên để $\pi'$ là chính sách bất kỳ trong định lý (mục 8, rủi ro 11) |
| $\pi_{\mathrm{deu}}$ (chọn đều) | mỗi hành động $\tfrac12$ | mỗi hành động $\tfrac12$ | mới; deck nguồn tr. 55 |

**Các con số vai số liệu phải tính lại** (đã thử, phân số đúng; báo cáo nguồn mục 1.3 khớp; thứ tự vector $(\mathrm M;\mathrm N)$):

| Mạch | Đại lượng | Giá trị | Cách tính trong bài |
|---|---|---|---|
| 2 | Bellman của $\pi_1$ tại Mát, Nóng ($\gamma=\tfrac12$) | $3{,}5$; $2{,}5$ | $2+\tfrac12(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5)$; $1+\tfrac12\cdot3$ |
| 2 | $q_{\pi_1}(\mathrm M,\mathrm{ch})$, $q_{\pi_1}(\mathrm N,\mathrm{nh})$ | $2{,}75$; $-10$ | $1+\tfrac12\cdot3{,}5$; $-10+\tfrac12\cdot0$ |
| 3 | $P_{\pi_1}$, $r_{\pi_1}$ | mọi phần tử $\tfrac12$; $(2;1)$ | gộp theo $\pi_1$ |
| 3 | $I-\tfrac12P_{\pi_1}$, định thức, nghịch đảo, $v$ | $\begin{psmallmatrix}3/4&-1/4\\-1/4&3/4\end{psmallmatrix}$; $\tfrac12$; $\begin{psmallmatrix}3/2&1/2\\1/2&3/2\end{psmallmatrix}$; $(3{,}5;2{,}5)$ | $\tfrac32\cdot2+\tfrac12\cdot1$, $\tfrac12\cdot2+\tfrac32\cdot1$ |
| 3 | $\gamma=1$, $\pi_{\mathrm{ch}}$: $P$, $I-P$ | $\begin{psmallmatrix}1&0\\1/2&1/2\end{psmallmatrix}$; định thức $0$ | phương trình Mát $v(\mathrm M)=1+v(\mathrm M)$ vô nghiệm |
| 3 | $\gamma=1$, $\pi_{\mathrm{nh}}$ | định thức $\tfrac12$; $(-6;-10)$ | khớp Ví dụ 02.10 |
| 3 | $\gamma=1$, $\pi_{\mathrm{deu}}$ (deck nguồn tr. 55; Bài tập 03.2) | $P=\begin{psmallmatrix}3/4&1/4\\1/4&1/4\end{psmallmatrix}$, $r=(\tfrac32;-\tfrac92)$; định thức $\tfrac18$; $(0;-6)$ | hệ $\tfrac14v_{\mathrm M}-\tfrac14v_{\mathrm N}=\tfrac32$, $-\tfrac14v_{\mathrm M}+\tfrac34v_{\mathrm N}=-\tfrac92$ |
| 4 | $\pi_{\mathrm{nh}}$, $\gamma=\tfrac12$: $P$, $r$, định thức của $I-\gamma P$ | $\begin{psmallmatrix}1/2&1/2\\0&0\end{psmallmatrix}$; $(2;-10)$; $\tfrac34$ | hàng Nóng bằng $0$ vì vào $\mathrm Q$ |
| 4 | $v_{\pi_{\mathrm{nh}}}$ | $(-\tfrac23;-10)$ | $v(\mathrm N)=-10$; $\tfrac34v(\mathrm M)=2-\tfrac52=-\tfrac12$ |
| 4 | $q_{\pi_{\mathrm{nh}}}$: (M,ch), (M,nh), (N,ch), (N,nh) | $\tfrac23$; $-\tfrac23$; $-\tfrac53$; $-10$ | `TÍNH-Q`; Mệnh đề 03.3 |
| 4 | $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$ (Bài tập 03.3) | $(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$; định thức $\tfrac{17}{32}$ | giải hệ $2\times2$ |
| 5 | Bốn chính sách tất định, $\gamma=\tfrac12$ | $\pi_1$ $(3{,}5;2{,}5)$; $\pi_{\mathrm{ch}}$ $(2;2)$; $\pi_2$ $(2;-10)$; $\pi_{\mathrm{nh}}$ $(-\tfrac23;-10)$ | $\pi_2$: $v(\mathrm N)=-10$, $v(\mathrm M)=1+\tfrac12v(\mathrm M)$ |
| 5 | Bốn chính sách, $\gamma=0$ | $\pi_1$ $(2;1)$; $\pi_{\mathrm{ch}}$ $(1;1)$; $\pi_2$ $(1;-10)$; $\pi_{\mathrm{nh}}$ $(2;-10)$ | $v_\pi(s)=r(s,\pi(s))$; $\pi_{\mathrm{ch}}$ và $\pi_{\mathrm{nh}}$ không so sánh được; $v_*=(2;1)$ |
| 6 | $q$ tại $v=(3{,}5;2{,}5)$: (M,ch), (M,nh), (N,ch), (N,nh) | $2{,}75$; $3{,}5$; $2{,}5$; $-10$ | cực đại $3{,}5$ ở Mát, $2{,}5$ ở Nóng; $v_*=v_{\pi_1}$, $q_*=q_{\pi_1}$ |
| 6 | $\gamma=0{,}9$: bốn chính sách; $v_*$; $q_*$ | $\pi_1$ $(\tfrac{31}2;\tfrac{29}2)$; $\pi_{\mathrm{ch}}$ $(10;10)$; $\pi_2$ $(10;-10)$; $\pi_{\mathrm{nh}}$ $(-\tfrac{50}{11};-10)$; $v_*=(15{,}5;14{,}5)$; $q_*=14{,}95;\ 15{,}5;\ 14{,}5;\ -10$ | Bài tập 03.6 |
| 6 | Mọi $\gamma\in[0,1)$ | $v_{\pi_1}(\mathrm M)-v_{\pi_1}(\mathrm N)=1$; $q_{\pi_1}(\mathrm M,\mathrm{nh})-q_{\pi_1}(\mathrm M,\mathrm{ch})=1-\tfrac\gamma2$ | $v_{\pi_1}(\mathrm M)=\tfrac{2-\gamma/2}{1-\gamma}$; $\pi_1$ tối ưu với mọi $\gamma<1$ |
| 6 | Chi phí $c=13$ mỗi bước ($\gamma=\tfrac12$; quy ước Bài 02: trừ $c$ ở mọi chuyển từ $\mathrm M$, $\mathrm N$, kể cả vào $\mathrm Q$) | $\pi_{\mathrm{nh}}$ $(-\tfrac{67}3;-23)$; $\pi_2$ $(-24;-23)$; $\pi_1$ $(-\tfrac{45}2;-\tfrac{47}2)$; $\pi_{\mathrm{ch}}$ $(-24;-24)$; $v_*=(-\tfrac{67}3;-23)$; $q_*$: $-\tfrac{139}6$; $-\tfrac{67}3$; $-\tfrac{70}3$; $-23$ | Bài tập 03.5; chính sách tối ưu là $\pi_{\mathrm{nh}}$ |
| 7 | Sutton và Barto 3.22 | $v_{\mathrm{trái}}=\tfrac1{1-\gamma^2}$, $v_{\mathrm{phải}}=\tfrac{2\gamma}{1-\gamma^2}$; $\gamma=0$: $1$ và $0$; $\gamma=0{,}9$: $5{,}263$ và $9{,}474$; $\gamma=0{,}5$: $\tfrac43$ và $\tfrac43$ | giá trị tại trạng thái trên; báo cáo nguồn mục 5 |
| 4 | Sutton và Barto 3.14 (ô giữa lưới $5\times5$) | $0{,}675\approx0{,}7$ | $\tfrac14\cdot0{,}9\cdot(2{,}3+0{,}4-0{,}4+0{,}7)$ |
| Tình huống | Lưới $5\times5$, chọn đều, $\gamma=0{,}9$ | $v(\mathrm A)=8{,}789$, $v(\mathrm A')=-1{,}345$, $v(\mathrm B)=5{,}322$, $v(\mathrm B')=0{,}358$; $v_*(\mathrm A)=\tfrac{10}{1-0{,}9^5}=24{,}419$ | giải hệ $25$ ẩn; lặp giá trị chỉ để kiểm |

**Lý do chọn và giới hạn.**

- Ví dụ chung của Bài 02 đã có bảng động lực và các giá trị tính bằng mẹo riêng; Bài 03 kiểm lại cùng các số bằng phương trình Bellman, nên mỗi lần dùng lại trả lời một câu hỏi mới hoặc so hai cách tính trên cùng số (TB25).
- Với $\gamma=\tfrac12$ mọi số là phân số đơn giản. Chính sách chọn đều cho mẫu số $17$ ở $\gamma=\tfrac12$, nên chỉ ở bài tập; số đẹp $(0;-6)$ của nó ở $\gamma=1$ dùng cho Bài tập 03.2.
- Xe đua không cho hai chính sách không so sánh được ở $\gamma=\tfrac12$ (mọi cặp so được, báo cáo nguồn mục 1.3 ý 5): dùng $\gamma=0$ ở mạch 5, vẫn là ví dụ chung với một tham số khác.
- Xe đua không cho chính sách tối ưu đổi theo $\gamma$ ($\pi_1$ tối ưu với mọi $\gamma<1$): ý này nằm ở bài tập tổng hợp Sutton và Barto 3.22 và ở dòng kết quả $c=13$ (chính sách tối ưu đổi theo phần thưởng). Không thêm ví dụ tính tay thứ hai (luật cố định).
- Lưới $5\times5$ của Sutton và Barto Ví dụ 3.5 chỉ ở Tình huống 03.1 và Bài tập 03.11: cho thấy giải hệ $25$ ẩn bằng mã và $v_*$ có nhiều hành động tối ưu ở một ô (Hình 3.5, dẫn trong thân bài theo GC25).

**Ký hiệu trong công thức** (VP-RL-3, VP-RL-5, NT26):
- Trạng thái $\mathrm M,\mathrm N,\mathrm Q$; hành động $\mathrm{ch}$, $\mathrm{nh}$; chính sách $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_2$, $\pi_{\mathrm{deu}}$ (chữ đứng không dấu như $\mathrm{tim}$); $\pi'$ là chính sách bất kỳ trong định lý.
- $P_\pi$, $r_\pi$, $v$ là vector cột theo thứ tự $(\mathrm M;\mathrm N)$; $I$ ma trận đơn vị; $\lVert\cdot\rVert_\infty$ chuẩn cực đại; bất đẳng thức giữa hai vector hiểu theo từng thành phần.
- $v_*$, $q_*$ chữ thường (VP-RL-5); toán tử $T_\pi$, $T_*$ không dùng ở Bài 03 (Bài 04 định nghĩa), chỉ viết vế phải tường minh.
- Không có `\text{}` chứa tiếng Việt (NT26); trong câu chữ vẫn viết "chậm", "nhanh", "chọn đều".
- Màu trong toàn deck (NT32), giữ như Bài 02: `\tA` phần thưởng $r$, $r_\pi$; `\tB` hệ số chiết khấu $\gamma$; `\tC` chính sách $\pi$ và xác suất chọn hành động; `\tD` giá trị $v_\pi$, $q_\pi$, $v_*$, $q_*$. Xác suất chuyển $p$, $P_\pi$ không tô màu.

## 4. Kế hoạch cắt chữ (GC-RL-4, GC30, GC-RL-21)

Số đo hiện có bằng `count_note_words.py` (cột `prose`; theo mục bằng `scratchpad/lec03/g1a/sec_count.py`): tổng **18 549** (raw 22 900; Đọc thêm 0; mã 0), vượt trần 16 000. Đích: phần chính **≈ 12 600** (nhắm 9 500–13 000, trần 16 000); vùng `## Đọc thêm: …` có `<!-- note-collapsed -->` **≈ 2 000** (≤ 4 000). Số đo ghi ba phần (chính, Đọc thêm, mã) trong `review-log.md`.

| Mục mới | Lấy từ mục cũ (từ `prose` hiện có) | Từ đích | Giữ, viết lại, bỏ, chuyển Đọc thêm |
|---|---|---:|---|
| Đoạn dẫn, Mục tiêu, Kiến thức tiên quyết, Bảng ký hiệu | 244 + 335 + 373 = 952 | 900 | sáu mục tiêu mới; tiên quyết dẫn số Bài 02 mới (mục 6.5), có "**Câu hỏi ôn nhanh.**" với lời giải gập; bảng ký hiệu ≤ 15 dòng (GC-RL-6): bỏ $\mathrm H$, $\mathrm L$, $\mathrm{tim}$, $\mathrm{cho}$, $\mathrm{sac}$, $M$; thêm $P_\pi$, $r_\pi$, $v_*$, $q_*$, $\lVert\cdot\rVert_\infty$ |
| §1 Bài toán đánh giá chính sách khi biết mô hình | §1 cũ 447 + 613 + 1 118 + 655 + 418 + 451 = 3 702 | 900 | viết mới quanh xe đua (≈ 400) và hai ứng dụng (≈ 300), hình cấu trúc chương có đoạn đọc hình (≈ 150); toàn bộ §1 cũ (robot, tính Markov, hàm động lực, MDP hữu hạn) bỏ vì Bài 02 đã có |
| (không có mục mới) | §2 cũ (lợi tức) 77 + 213 + 517 + 882 = 1 689; §3 cũ (chính sách, giá trị) 71 + 908 + 543 + 805 = 2 327 | 0 | bỏ hết; chỉ còn "Nhắc lại:" ở Kiến thức tiên quyết |
| §2 Phương trình Bellman kỳ vọng | §4 cũ 63 + 217 + 229 + 251 + 1 498 + 1 494 = 3 752 | 2 400 | Ví dụ robot thay bằng xe đua; chứng minh đầy đủ Bổ đề 03.2 sang Đọc thêm (≈ 900 bớt); chứng minh Mệnh đề 03.3, 03.4 và Định lý 03.5 giữ, rút còn một chuỗi đẳng thức có căn cứ từng dòng |
| §3 Dạng ma trận và nghiệm duy nhất | §5.1–5.3 cũ 87 + 323 + 417 + 849 = 1 676 | 1 700 | Ví dụ 03.14, 03.16, 03.17 cũ thay bằng $\pi_1$; phản ví dụ $\gamma=1$ đổi sang luôn chậm; câu PageRank (≈ 60) |
| §4 Đánh giá chính sách bằng giải hệ | §5.4 cũ 947 | 1 500 | thuật toán tách hàm con; chạy tay mới trên luôn nhanh (≈ 400); hàm Python không tính; Bài tập 03.8, 03.9 cũ bỏ |
| §5 Thứ tự giữa các chính sách và giá trị tối ưu | — | 1 200 | mới |
| §6 Phương trình Bellman tối ưu | — | 1 900 | mới; chứng minh định lý chứng nhận ở phần chính (GC-RL-21: mạch chính cần nó) |
| Tình huống áp dụng và ứng dụng | 1 516 | 650 | Tình huống 03.1 (lưới $5\times5$) rút, thêm một đoạn $v_*$ theo Hình 3.5; Tình huống 03.2 (CartPole) rút, chỉ giữ phần đánh giá chính sách cố định của notebook (mục 8, rủi ro 8); "Liên hệ với các bài sau" bỏ (GC-RL-3) |
| Tóm tắt chương | 839 | 450 | 5–8 gạch đầu dòng có công thức, số và số hiệu (GC-RL-3); một đoạn liên kết sang Bài 04 (GC14); câu hỏi ôn cuối chương có lời giải gập |
| Bài tập củng cố | 197 + 124 + 416 = 737 | 700 | sáu bài 03.1–03.6 trên xe đua thay mười bốn bài cũ (mục 7) |
| Hướng dẫn đọc thêm và tài liệu tham khảo | 412 | 300 | bỏ Puterman (1994), Bertsekas (2019) và "Intro to Probability" (không có tệp); thêm Szepesvári (2010) §2.3 và A.2, Bertsekas (2020), MMDS |
| **Tổng phần chính** | **18 549** | **≈ 12 600** | trong khoảng nhắm 9 500–13 000 |

**Các mục của ghi chú cũ đã chuyển sang Bài 02** (bỏ ở Bài 03, chỉ nhắc lại): §1.1 mẫu chuyển, quỹ đạo, lịch sử (Định nghĩa 02.1, 02.3); §1.2 tính Markov (Định nghĩa 02.4, Mệnh đề 02.5); §1.3 hàm động lực và §1.4 $p(s'\mid s,a)$, $r(s,a)$ (Định nghĩa 02.7); §1.5 MDP hữu hạn (Định nghĩa 02.8); §2.1–2.3 lượt, nhiệm vụ, lợi tức, trạng thái hấp thụ, cận (Định nghĩa 02.3, 02.9, Mệnh đề 02.10, Nhận xét 02.11); §3.1 chính sách và xác suất của đoạn quỹ đạo (Định nghĩa 02.12, Ví dụ 02.8); §3.2 $v_\pi$ (Định nghĩa 02.14); §3.3 $q_\pi$ (Định nghĩa 02.15); Bổ đề 03.18 cũ (Mệnh đề 02.10(a)).

**Vùng `<!-- note-collapsed -->` `## Đọc thêm: Tính Markov của phần tương lai, trường hợp không chiết khấu và sự tồn tại của chính sách tối ưu`** (đặt sau `## 6.`, trước `## Tình huống áp dụng và ứng dụng`, như Bài 02):
- chứng minh đầy đủ Bổ đề 03.2 (≈ 900);
- $\gamma=1$ khi lượt kết thúc chắc chắn: ma trận $I-P_\pi$ khả nghịch, ví dụ $\pi_{\mathrm{nh}}$ và $\pi_{\mathrm{deu}}$, Sutton và Barto §4.1 tr. 74 (≈ 450);
- sự tồn tại nghiệm của phương trình tối ưu và chính sách phụ thuộc lịch sử không tốt hơn: chỉ phát biểu, dẫn Szepesvári (2010) §2.3 và Bertsekas (2020) §5.1.2 Mệnh đề 5.1.5, 5.1.8 (≈ 350);
- phương trình tối ưu cho robot thu gom lon (Sutton và Barto Ví dụ 3.9, tr. 65–66) một đoạn, nối Bài tập 03.13 (≈ 250).

Tổng ≈ 1 950. Không đặt vào vùng này điều mạch chính cần (GC-RL-21): phát biểu Bổ đề 03.2 và chứng minh Định lý 03.17 ở phần chính.

Nếu phần chính vượt 13 000 sau bản nháp, cắt theo thứ tự: Tình huống 03.2 rút còn một đoạn; Ví dụ 03.9 ($\gamma=0$) rút còn bảng; chứng minh Mệnh đề 03.4 rút còn một dòng.

## 5. Bảng thuật ngữ Việt–Anh (VP-RL-3, VP-RL-11, VP2)

Quy tắc: tên tiếng Việt trước, tiếng Anh trong ngoặc một lần ở lần dùng đầu trong ghi chú và một lần trên deck (lần đầu trên mặt trang, hoặc ghi chú diễn giả nếu trang quá trần); sau đó chỉ tiếng Việt. "Bellman", "Markov", "Neumann", "Gauss", "MDP", "MRP" là tên riêng hoặc chữ viết tắt chuẩn, giữ nguyên.

| Tiếng Việt | Tiếng Anh | Ghi chú |
|---|---|---|
| phương trình Bellman kỳ vọng | Bellman expectation equation | Sutton và Barto gọi "Bellman equation for $v_\pi$" (3.14) |
| phương trình Bellman tối ưu | Bellman optimality equation | (3.19), (3.20) |
| nhìn trước một bước | one-step lookahead | đã dùng ở ghi chú Bài 04 ("giá trị nhìn trước một bước") |
| sơ đồ cập nhật | backup diagram | như ghi chú Bài 03 cũ; không viết "sơ đồ sao lưu" |
| hai tầng kỳ vọng | (không có tên chuẩn) | tầng hành động, tầng phản hồi |
| tính Markov của phần tương lai | (không có tên chuẩn) | Bổ đề 03.2 |
| chuỗi Markov cảm sinh | induced Markov chain | ma trận $P_\pi$ |
| quá trình phần thưởng Markov | Markov reward process, MRP | một lần; deck nguồn tr. 34 |
| ma trận chuyển, vector phần thưởng | transition matrix, reward vector | $P_\pi$, $r_\pi$; viết "vector", không "vector" (VP-RL-8; ghi chú cũ viết sai 10 lần) |
| chuẩn cực đại | max norm | $\lVert\cdot\rVert_\infty$ |
| chuỗi Neumann | Neumann series | |
| khử Gauss | Gaussian elimination | |
| phần dư | residual | |
| đánh giá chính sách | policy evaluation | tên bài toán dự đoán khi biết mô hình |
| thứ tự bộ phận | partial order | Sutton và Barto tr. 62 |
| hàm giá trị tối ưu | optimal value function | $v_*$, $q_*$ |
| chính sách tối ưu | optimal policy | $\pi_*$ |
| chính sách tham lam | greedy policy | |
| quy tắc phá hòa | tie-breaking | VP-RL-3 |
| chứng nhận tối ưu | (không có tên chuẩn) | tên của Định lý 03.17 do học phần đặt; không gán cho nguồn |
| chính sách tất định, chính sách ngẫu nhiên | deterministic policy, stochastic policy | "tất định" theo Bài 01, 02 |
| chính sách chọn đều | equiprobable random policy | Sutton và Barto tr. 60 |
| trường hợp bảng | tabular case | Sutton và Barto §3.7, một câu |

## 6. Bảng đổi số hiệu và các chỗ phải sửa (G6)

### 6.1 Một bộ đếm chung (Định nghĩa, Định lý, Mệnh đề, Bổ đề, Hệ quả, Nhận xét, Thuật toán)

| Số mới | Khối (mục mới) | Số cũ | Ghi chú |
|---|---|---|---|
| Bổ đề 03.1 | Hai tầng kỳ vọng (§2.2) | Bổ đề 03.19 | bỏ "Điều kiện áp dụng." |
| Bổ đề 03.2 | Tính Markov của phần tương lai (§2.2) | Bổ đề 03.20 | **giữ đủ bốn phần (a)–(d), cùng chữ cái** (Bài 04–11 dẫn từng phần, mục 6.4); chứng minh đầy đủ ở Đọc thêm |
| Mệnh đề 03.3 | $q_\pi$ theo $v_\pi$ (§2.2) | Mệnh đề 03.22 | |
| Mệnh đề 03.4 | $v_\pi$ theo $q_\pi$ (§2.2) | Mệnh đề 03.23 | |
| Định lý 03.5 | Phương trình Bellman kỳ vọng cho $v_\pi$ (§2.3) | Định lý 03.21 | giữ dạng (3.14) của Sutton và Barto |
| Hệ quả 03.6 | Phương trình Bellman cho $q_\pi$ (§2.3) | Hệ quả 03.24 | |
| Nhận xét 03.7 | Chỗ dùng tính Markov; trung bình khác cực đại (§2.3) | Nhận xét 03.25 | |
| Định nghĩa 03.8 | Ma trận chuyển và vector phần thưởng của chính sách; chuỗi Markov và MRP cảm sinh (§3.1) | Định nghĩa 03.26 | |
| Mệnh đề 03.9 | Dạng ma trận (§3.2) | Mệnh đề 03.27 | |
| Định lý 03.10 | Nghiệm duy nhất, chuỗi Neumann (§3.2) | Định lý 03.28 | giữ ba phần (a)–(c) |
| Thuật toán 03.11 | Đánh giá chính sách bằng giải hệ (§4.1) | Thuật toán 03.29 | tách bốn hàm con |
| Nhận xét 03.12 | Chi phí và giới hạn của giải hệ (§4.4) | Nhận xét 03.30 | |
| Định nghĩa 03.13 | Thứ tự giữa các chính sách (§5.2) | — | mới |
| Định nghĩa 03.14 | $v_*$, $q_*$, chính sách tối ưu (§5.3) | — | mới |
| Nhận xét 03.15 | Cực đại lấy theo từng trạng thái; lớp chính sách (§5.3) | — | mới |
| Định nghĩa 03.16 | Chính sách tham lam theo một hàm giá trị (§6.1) | — | mới |
| Định lý 03.17 | Chứng nhận tối ưu bằng phương trình Bellman tối ưu (§6.2) | — | mới; chứng minh đầy đủ ở phần chính |
| Hệ quả 03.18 | Phương trình tối ưu cho $q_*$; chính sách tham lam theo $q_*$ là tối ưu (§6.2) | — | mới |
| Nhận xét 03.19 | Giới hạn của phép giải trực tiếp (§6.3) | — | mới |
| Nhận xét 03.20 | Sự tồn tại nghiệm và chính sách phụ thuộc lịch sử (Đọc thêm) | — | mới; chỉ phát biểu, có nguồn |

Khối cũ bỏ hẳn (đã có ở Bài 02, dẫn số Bài 02 ở mục 6.4): Định nghĩa 03.1, 03.2, 03.4, 03.7, 03.8, 03.9, 03.13, 03.15, 03.16; Nhận xét 03.3, 03.5, 03.10, 03.12, 03.17; Mệnh đề 03.6, 03.11, 03.14; Bổ đề 03.18. Nhận xét 03.31 cũ bỏ.

### 6.2 Ví dụ (bộ đếm riêng)

| Số mới | Ví dụ (mục mới) | Số cũ |
|---|---|---|
| Ví dụ 03.1 | Xe đua và năm chính sách (§1.1; "Nhắc lại:" Ví dụ 02.1) | thay Ví dụ 03.1 cũ (robot) |
| Ví dụ 03.2 | Một bước từ Mát dưới $\pi_1$ (§2.1) | thay Ví dụ 03.10, 03.12 cũ |
| Ví dụ 03.3 | Giá trị hành động từ giá trị trạng thái (§2.2) | thay Ví dụ 03.13 cũ |
| Ví dụ 03.4 | Ma trận chuyển và vector phần thưởng của $\pi_1$ (§3.1) | thay Ví dụ 03.16 cũ |
| Ví dụ 03.5 | Hệ suy biến khi $\gamma=1$: luôn chậm (§3.2) | thay phản ví dụ robot trong §5.3 cũ |
| Ví dụ 03.6 | Nghịch đảo cho $\pi_1$ (§3.2) | thay Ví dụ 03.14, 03.17 cũ |
| Ví dụ 03.7 | Chạy tay thuật toán trên luôn nhanh (§4.2) | thay Ví dụ 03.15 cũ |
| Ví dụ 03.8 | Bốn chính sách tất định ở $\gamma=\tfrac12$ (§5.1) | — |
| Ví dụ 03.9 | Hai chính sách không so sánh được ở $\gamma=0$ (§5.2) | — |
| Ví dụ 03.10 | Chứng nhận $\pi_1$ tối ưu trên xe đua (§6.2) | — |

Ví dụ 03.2–03.9 cũ khác (robot, lợi tức, chính sách) bỏ.

### 6.3 Tình huống và Bài tập

| Số mới | Khối | Số cũ |
|---|---|---|
| Tình huống 03.1 | Lưới $5\times5$: giải hệ $25$ ẩn cho chính sách chọn đều; $v_*$ và chính sách tối ưu theo Hình 3.5 | Tình huống 03.1 (giữ số) |
| Tình huống 03.2 | CartPole rời rạc hóa: ô không bảo đảm tính Markov | Tình huống 03.2 (giữ số; Bài 04 dòng 1673 dẫn) |
| Bài tập 03.1–03.6 | Bài tập củng cố trên xe đua (mục 7) | thay 03.1–03.14 cũ |
| Bài tập 03.7–03.14 | `exercises.md`, Sutton và Barto (mục 7) | thay 03.15–03.19 cũ |

Bài 04–13 không dẫn số Ví dụ hay Bài tập 03.k nào (grep 2026-12-24).

### 6.4 Các chỗ ở Bài 04–13 dẫn số hiệu Bài 03 (sửa ở G6)

Tìm bằng script `scratchpad/lec03/g1a/refs.py` (nhãn khối + `03.k`, cả danh sách "Định nghĩa 03.2, 03.7") trên `materials/lec-04…13/*.{md,ipynb}`, `lecture-04…13*.html`, `index.html` ngày 2026-12-24, rồi đối chiếu với `grep -nE '(^|[^0-9.,])03\.[0-9]{1,2}([^0-9]|$)'`: không còn chỗ nào ngoài danh sách. Các số `03.x` trong sổ thực hành là số đo hoặc dấu thời gian. Kết quả: **90 dòng ở 10 tệp**; không có chỗ nào ở Bài 08, 12, 13, `index.html` hay sổ thực hành.

Ba việc phải làm cùng lúc với đổi số:
- khi số mới là `02.k`, đổi chữ "Bài 03" đi kèm (nếu có) thành "Bài 02", và đọc lại câu: một số dòng "Kiến thức tiên quyết" của Bài 04–11 gom chung kết quả Bài 03 dưới một nhóm, phải tách thành hai nhóm Bài 02, Bài 03;
- "chính sách Markov dừng" (tên của Định nghĩa 03.13 cũ) đổi thành "chính sách trên trạng thái" (Định nghĩa 02.12) nơi câu dẫn tên;
- Bổ đề 03.20(a)–(d) → Bổ đề 03.2(a)–(d), giữ chữ cái (Bài 04 dòng 21, 1774; Bài 05 dòng 25, 395, 406, 421, 423, 1493; Bài 06 dòng 22; Bài 09 dòng 25, 1059; Bài 10 dòng 373, 411, 424, 463, 562, 813, 1024; deck Bài 09 dòng 52).

| Tệp | Dòng | Số cũ → số mới |
|---|---|---|
| `lecture-09-double-dqn-va-gradient-chinh-sach.html` | 35 | Đ 03.4 → Đ 02.7; Đ 03.8 → Đ 02.3; Đ 03.13 → Đ 02.12 |
|  | 52 | Đ 03.9 → Đ 02.9; Đ 03.13 → Đ 02.12; Đ 03.16 → Đ 02.15; BĐ 03.20 → BĐ 03.2 |
| `lecture-11-lap-ke-hoach-dua-tren-mo-hinh.html` | 413 | ĐL 03.28 → ĐL 03.10; MĐ 03.22 → MĐ 03.3 |
|  | 435 | MĐ 03.23 → MĐ 03.4 |
|  | 554 | Đ 03.13 → Đ 02.12 |
|  | 679, 684 | ĐL 03.21 → ĐL 03.5 |
|  | 695 | BĐ 03.20 → BĐ 03.2 |
| `materials/lec-04/exercises.md` | 63, 473 | MĐ 03.22 → MĐ 03.3 |
|  | 72 | MĐ 03.23 → MĐ 03.4 |
|  | 147 | MĐ 03.23 → MĐ 03.4; MĐ 03.22 → MĐ 03.3 |
| `materials/lec-04/lecture-note.md` | 19 | Đ 03.2 → Đ 02.4; Đ 03.7 → Đ 02.8 |
|  | 20 | Đ 03.9 → Đ 02.9; MĐ 03.11 → MĐ 02.10(b); BĐ 03.18 → MĐ 02.10(a) |
|  | 21 | Đ 03.13 → Đ 02.12; Đ 03.15 → Đ 02.14; Đ 03.16 → Đ 02.15; BĐ 03.20 → BĐ 03.2 |
|  | 22 | ĐL 03.21 → ĐL 03.5; MĐ 03.22 → MĐ 03.3; MĐ 03.23 → MĐ 03.4 |
|  | 24 | MĐ 03.27 → MĐ 03.9; ĐL 03.28 → ĐL 03.10 |
|  | 78 | ĐL 03.21 → ĐL 03.5; ĐL 03.28 → ĐL 03.10; TT 03.29 → TT 03.11 |
|  | 416 | MĐ 03.11 → MĐ 02.10(b); ĐL 03.21 → ĐL 03.5 |
|  | 428, 431 | ĐL 03.28 → ĐL 03.10 |
|  | 638, 1807 | MĐ 03.22 → MĐ 03.3 |
|  | 724 | MĐ 03.23 → MĐ 03.4 |
|  | 918 | Đ 03.15 → Đ 02.14 |
|  | 1673 | TH 03.2 → TH 03.2; ĐL 03.28 → ĐL 03.10 |
|  | 1774 | MĐ 03.23 → MĐ 03.4; BĐ 03.20 → BĐ 03.2; Đ 03.15 → Đ 02.14; Đ 03.16 → Đ 02.15 |
| `materials/lec-05/lecture-note.md` | 23 | Đ 03.2 → Đ 02.4; Đ 03.4 → Đ 02.7; Đ 03.7 → Đ 02.8; Đ 03.13 → Đ 02.12 |
|  | 24 | Đ 03.9 → Đ 02.9; MĐ 03.11 → MĐ 02.10(b); BĐ 03.18 → MĐ 02.10(a) |
|  | 25 | Đ 03.15 → Đ 02.14; BĐ 03.20 → BĐ 03.2 |
|  | 26 | ĐL 03.21 → ĐL 03.5; BĐ 03.20 → BĐ 03.2 |
|  | 27, 1849 | MĐ 03.27 → MĐ 03.9 |
|  | 260 | Đ 03.9 → Đ 02.9 |
|  | 264 | BĐ 03.18 → MĐ 02.10(a) |
|  | 296 | MĐ 03.11 → MĐ 02.10(b) |
|  | 395, 406, 421, 423, 1493 | BĐ 03.20 → BĐ 03.2 |
|  | 1284 | ĐL 03.21 → ĐL 03.5 |
| `materials/lec-06/lecture-note.md` | 21 | Đ 03.2 → Đ 02.4; Đ 03.4 → Đ 02.7; Đ 03.7 → Đ 02.8; Đ 03.9 → Đ 02.9; Đ 03.26 → Đ 03.8; NX 03.10 → Đ 02.9; MĐ 03.11 → MĐ 02.10(b) |
|  | 22 | Đ 03.15 → Đ 02.14; Đ 03.16 → Đ 02.15; BĐ 03.20 → BĐ 03.2; MĐ 03.6 → Đ 02.7; MĐ 03.22 → MĐ 03.3; MĐ 03.23 → MĐ 03.4 |
|  | 149 | Đ 03.16 → Đ 02.15 |
|  | 175, 386, 1519 | MĐ 03.22 → MĐ 03.3 |
|  | 384 | MĐ 03.23 → MĐ 03.4 |
|  | 699 | Đ 03.26 → Đ 03.8 |
| `materials/lec-07/lecture-note.md` | 23 | Đ 03.9 → Đ 02.9; Đ 03.15 → Đ 02.14; Đ 03.16 → Đ 02.15; BĐ 03.18 → MĐ 02.10(a); MĐ 03.22 → MĐ 03.3 |
|  | 24 | Đ 03.26 → Đ 03.8; MĐ 03.27 → MĐ 03.9; ĐL 03.28 → ĐL 03.10 |
|  | 25 | Đ 03.26 → Đ 03.8 |
|  | 526 | Đ 03.15 → Đ 02.14 |
|  | 788 | ĐL 03.21 → ĐL 03.5 |
| `materials/lec-09/lecture-note.md` | 25 | Đ 03.8 → Đ 02.3; Đ 03.9 → Đ 02.9; Đ 03.13 → Đ 02.12; Đ 03.16 → Đ 02.15; BĐ 03.20 → BĐ 03.2 |
|  | 512 | Đ 03.13 → Đ 02.12 |
|  | 1046, 1059 | BĐ 03.20 → BĐ 03.2 |
| `materials/lec-10/lecture-note.md` | 20 | BĐ 03.20 → BĐ 03.2; MĐ 03.22 → MĐ 03.3; MĐ 03.23 → MĐ 03.4 |
|  | 23 | Đ 03.26 → Đ 03.8; ĐL 03.28 → ĐL 03.10 |
|  | 125, 301, 489 | MĐ 03.22 → MĐ 03.3; MĐ 03.23 → MĐ 03.4 |
|  | 373, 411, 463, 562, 813, 1024 | BĐ 03.20 → BĐ 03.2 |
|  | 383, 388, 403 | MĐ 03.23 → MĐ 03.4 |
|  | 424 | MĐ 03.23 → MĐ 03.4; BĐ 03.20 → BĐ 03.2 |
|  | 577, 589, 1020 | MĐ 03.22 → MĐ 03.3 |
|  | 1001, 1042, 1349 | ĐL 03.28 → ĐL 03.10 |
| `materials/lec-11/lecture-note.md` | 21 | Đ 03.4 → Đ 02.7; Đ 03.7 → Đ 02.8; Đ 03.9 → Đ 02.9; Đ 03.13 → Đ 02.12; MĐ 03.6 → Đ 02.7; MĐ 03.22 → MĐ 03.3; MĐ 03.23 → MĐ 03.4; BĐ 03.20 → BĐ 03.2; ĐL 03.21 → ĐL 03.5; ĐL 03.28 → ĐL 03.10 |
|  | 628 | ĐL 03.28 → ĐL 03.10 |
|  | 636, 717 | MĐ 03.22 → MĐ 03.3 |
|  | 700 | MĐ 03.23 → MĐ 03.4 |
|  | 946, 1402 | BĐ 03.20 → BĐ 03.2 |
|  | 1003 | Đ 03.13 → Đ 02.12 |
|  | 1325 | Đ 03.15 → Đ 02.14 |
|  | 1409 | ĐL 03.21 → ĐL 03.5 |

Số dòng là của ngày 2026-12-24; người sửa ở G6 chạy lại script vì dòng có thể đã dịch. Ánh xạ có hoán vị (03.20 → 03.2 trong khi 03.2 → 02.4; 03.21 → 03.5; 03.22 → 03.3), nên thay đồng thời bằng mã giữ chỗ (mục 8, rủi ro 6).

### 6.5 Các chỗ dẫn "02.k" trong Bài 03 hiện tại

Ghi chú, deck và storyboard Bài 03 được viết lại toàn bộ, nên các chỗ dưới đây mất cùng bản cũ; bảng chỉ để người viết không chép lại số cũ. Ánh xạ cũ → mới của Bài 02 (outline Bài 02 mục 6.4): Định nghĩa 02.1, 02.3, 02.14, Nhận xét 02.17, Ví dụ 02.8 giữ số; Định nghĩa 02.5 → **02.4**; Định nghĩa 02.8 → **02.12**; Định nghĩa 02.12 → **02.9**; Mệnh đề 02.13 → **Mệnh đề 02.10**; Định nghĩa 02.16 → **02.7**.

| Tệp | Dòng | Số cũ |
|---|---|---|
| `materials/lec-03/lecture-note.md` | 20 | Đ 02.1, Đ 02.3 |
| | 21, 181 | Đ 02.5 |
| | 22, 639 | Đ 02.8 |
| | 23 | Đ 02.12; MĐ 02.13 |
| | 24 | Đ 02.14, Đ 02.16; NX 02.17 |
| | 74, 728 | Đ 02.14 |
| | 78 | MĐ 02.13 |
| | 114 | Đ 02.1 |
| | 151 | Đ 02.3 (hai chỗ) |
| | 268, 302, 356 | Đ 02.16 |
| | 477 | Đ 02.12 |
| | 675 | Ví dụ 02.8 |
| | 1279 | NX 02.17 |
| `lecture-03-qua-trinh-quyet-dinh-markov.html` | 28 | Đ 02.5; MĐ 02.13; Đ 02.14 |
| | 29 | Đ 02.5, 02.8, 02.12, 02.14, 02.16; MĐ 02.13 |
| | 310, 361, 570 | MĐ 02.13 |
| | 324 | Đ 02.12; MĐ 02.13 |
| | 400 | Đ 02.14 |
| `planning/lec-03/storyboard.md` | 12 | Đ 02.14 |
| | 78, 108 | MĐ 02.13 |

`exercises.md` Bài 03 hiện tại không dẫn số Bài 02. Bản mới dẫn Bài 02 theo danh sách "Nhắc lại:" sau (Kiến thức tiên quyết của ghi chú, trang Tiên quyết của deck): Định nghĩa 02.3 (trạng thái kết thúc), 02.7 ($p$, $p(s'\mid s,a)$, $r(s,a)$), 02.8, 02.9, Mệnh đề 02.10, Định nghĩa 02.12, Nhận xét 02.13 (chính sách tất định), Định nghĩa 02.14, 02.15, Nhận xét 02.16, 02.17; Ví dụ 02.1, 02.5, 02.9, 02.10, 02.11, 02.12; Bài tập 02.6, 02.7.

### 6.6 Chỗ phải sửa ở Bài 02 (G6, một câu)

Đoạn liên kết cuối "Tóm tắt chương" của ghi chú Bài 02 (dòng 873) viết "Bài 04 dùng các giá trị đó để tìm chính sách tốt nhất". Nếu điều phối viên chốt rủi ro 1 theo KN, câu này đổi thành: Bài 03 viết $v_\pi$ thành nghiệm của phương trình Bellman và đặc trưng chính sách tốt nhất bằng phương trình Bellman tối ưu; Bài 04 tính chính sách đó bằng phép lặp. Trang tài liệu tham khảo của deck Bài 02 ("Bài 03: hệ thức giữa giá trị các trạng thái kề nhau") giữ nguyên.

## 7. Bài tập từ giáo trình chuẩn cho `exercises.md` và trang "Bài tập: …" (BT-RL-1)

Nguồn: Sutton và Barto (2018), số trang in (trang PDF trừ 22); lời giải gọn ở báo cáo nguồn mục 5. Mức: NB nhận biết, TT tính toán hoặc chứng minh, VD vận dụng. Bài 02 đã dùng 3.1–3.12, 3.15, 3.16. Bài 04 hiện có dùng 3.22 (04.16), 3.24 (04.17), 3.25–3.28 (04.13): mục 8, rủi ro 5.

Số hiệu theo `exercises.md` sau G3 (đánh số lại theo mức).

| Số mới | Bài giáo trình | Trang in | Mức | Mạch | Trang "Bài tập: …" |
|---|---|---:|---|---|---|
| 03.7 | 3.18 và 3.19 gộp (hai sơ đồ cập nhật một tầng; kỳ vọng ở 3.19 không mang chỉ số $\pi$: chỗ dùng tính Markov) | 62 | NB | 2 | không |
| 03.8 | 3.25–3.28 gộp ($v_*$ theo $q_*$; $q_*$ theo $v_*$ và $p$; $\pi_*$ theo $q_*$; $\pi_*$ theo $v_*$ và $p$) | 67 | NB | 6 | mạch 6, đề trên mặt trang (`L03-6-11`, `#/6/12`) |
| 03.9 | 3.13 ($q_\pi$ theo $v_\pi$ và $p$ bốn biến) | 58 | TT | 2 | không |
| 03.10 | 3.17 (phương trình Bellman cho $q_\pi$ theo $q_\pi(s',a')$) | 61 | TT | 2 | không |
| 03.11 | 3.14 (kiểm phương trình Bellman ở ô giữa lưới $5\times5$; đáp số $0{,}675\approx0{,}7$; dữ kiện Ví dụ 3.5 chép đủ) | 60 | TT | 4 | mạch 4, đề trên mặt trang (`L03-4-10`, `#/4/11`; kiểm phần dư của một nghiệm làm tròn) |
| 03.12 | 3.29 (bốn phương trình Bellman viết theo $p(s'\mid s,a)$, $r(s,a)$; nối với $P_\pi$, $r_\pi$) | 67 | TT | 6 | không |
| 03.13 | 3.23 (phương trình Bellman cho $q_*$ của robot thu gom lon; đề chép đủ dữ kiện Ví dụ 3.3, tr. 52–53) | 67 | TT | 6 | không |
| 03.14 | 3.22 (MDP tiếp diễn một quyết định trái/phải; chính sách tối ưu khi $\gamma=0$; $0{,}9$; $0{,}5$) | 66 | VD | 6 | **bài nòng cốt**, bài tập tổng hợp ở cuối mạch 6: đề và "Lời giải:" trên mặt trang (`L03-6-12`, `L03-6-13`; `#/6/13`, `#/6/14`); `exercises.md` có dòng "Trùng trang chiếu" trỏ tới hai trang |

Không dùng: 3.20, 3.21 (golf; cần Hình 3.3, định tính, khó chấm); 3.24 (để Bài 04, 04.17); 3.15, 3.16 (Bài 02).

**Bài tập củng cố trong ghi chú** (03.1–03.6, trên xe đua, một bài mỗi `##` từ §2, theo khung Bài 02; số liệu ở mục 3):

| Số | Mục | Mức | Nội dung |
|---|---|---|---|
| 03.1 | §2 | NB | viết phương trình Bellman kỳ vọng của $\pi_{\mathrm{deu}}$ tại Mát và Nóng ($\gamma=\tfrac12$, chưa giải); từ $v_{\pi_1}$ tính $q_{\pi_1}(\mathrm N,\mathrm{ch})$, $q_{\pi_1}(\mathrm N,\mathrm{nh})$; chỉ ra bước dùng tính Markov |
| 03.2 | §3 | TT | $\gamma=1$: với mỗi chính sách trong năm chính sách, $I-P_\pi$ có khả nghịch không; nối với việc lượt có chắc kết thúc; giải cho $\pi_{\mathrm{deu}}$ được $(0;-6)$ (trang 55 của bài giảng gốc không ghi số) |
| 03.3 | §4 | TT | chạy `ĐÁNH-GIÁ-GIẢI-HỆ` cho $\pi_{\mathrm{deu}}$ với $\gamma=\tfrac12$: $P$, $r$, định thức $\tfrac{17}{32}$, $v=(\tfrac{24}{17};-\tfrac{84}{17})$, phần dư; so với $v_{\pi_1}$ |
| 03.4 | §5 | NB | với $\gamma=0$: giá trị bốn chính sách tất định; mọi cặp so được hay không; $v_*=(2;1)$ |
| 03.5 | §6 | VD | chi phí $c=13$ mỗi bước: giá trị bốn chính sách tất định; kiểm $v=(-\tfrac{67}3;-23)$ thỏa phương trình tối ưu; chính sách tối ưu là luôn nhanh |
| 03.6 | §6 | VD | với mọi $\gamma\in[0,1)$: $v_{\pi_1}(\mathrm M)-v_{\pi_1}(\mathrm N)=1$, $q_{\pi_1}(\mathrm M,\mathrm{nh})-q_{\pi_1}(\mathrm M,\mathrm{ch})=1-\tfrac\gamma2$; kết luận $\pi_1$ tối ưu với mọi $\gamma<1$; số ở $\gamma=0{,}9$ |

Mục tiêu 4 (nghiệm duy nhất) không có bài giáo trình phù hợp trong chương 3; dựa vào Bài tập 03.2 của ghi chú (BT9), ghi lý do vào `review-log.md`.

Sửa chung ở G3: "Hướng dẫn và ký hiệu" viết theo xe đua và ký hiệu mục 3; bảng `Mạch | Mở phần | Bài tập` theo bảy mạch mới, liên kết `#/N/1`. Trang "Bài tập về nhà" ở mạch 7 xếp mỗi bài vào mạch cung cấp kiến thức cuối cùng nó cần: mạch 2: 03.7, 03.9, 03.10; mạch 4: 03.11; mạch 6: 03.8, 03.12, 03.13, 03.14. G3 đã sắp lại số theo mức như Bài 02; mục 1.3 và mục 7 ghi số sau G3.

## 8. Rủi ro và quyết định cần điều phối viên chốt

Lượt dựng lại chạy tự động; điều phối viên chốt từng mục, ghi lý do vào `review-log.md`. Mỗi mục một khuyến nghị (KN).

1. **Phần tối ưu nằm ở Bài 03 hay Bài 04.** Deck pptx không có $v_*$, phương trình Bellman tối ưu; chúng ở PDF Bài 04 gốc tr. 4–9 và ở ghi chú Bài 04 hiện có (Định nghĩa 04.19, Định lý 04.20, 04.25). Nhật ký trình tự mục 4 chỉ ghi phương trình kỳ vọng và giải hệ cho Bài 03; bản giao việc G1 liệt kê thêm thứ tự, $v_*$, $q_*$, phương trình tối ưu. **KN:** đưa vào Bài 03 thành mạch 5–6, theo thứ tự Sutton và Barto chương 3 (§3.6 ngay sau §3.5); ghi vào danh sách lệch P1 ("thêm, theo PDF Bài 04 gốc tr. 4–9 và Sutton và Barto §3.6"). Bài 04 giữ nguyên nội dung tới lượt dựng lại; khi dựng lại, Bài 04 nhắc lại Định nghĩa 03.13, 03.14, Định lý 03.17 thay vì định nghĩa lại. Sửa một câu ở Bài 02 (mục 6.6). Phương án thay: bỏ mạch 5–6, deck còn 50 trang, ghi chú ≈ 9 500 từ, giới hạn "phi tuyến" không còn ở Bài 03.
2. **Sự tồn tại nghiệm của phương trình tối ưu.** Chứng minh cần tính co của $T_*$ hoặc lặp chính sách. **KN:** Bài 03 chứng minh đầy đủ Định lý 03.17 (nếu có nghiệm thì nghiệm là $v_*$, duy nhất, và chính sách tham lam là tối ưu) chỉ bằng Định lý 03.10 và chuỗi Neumann; sự tồn tại phát biểu ở Nhận xét 03.20 (Đọc thêm) và một dòng "Lưu ý:" trên deck, dẫn Sutton và Barto tr. 64, Szepesvári (2010) §2.3 tr. 14 và Phụ lục A.2, Bertsekas (2020) §5.1.2 (GC25). Trên xe đua, nghiệm được chỉ ra trực tiếp, nên mọi kết luận của Ví dụ 03.10 không cần định lý tồn tại. Không câu nào chỉ tới Bài 04 ngoài đoạn liên kết cuối chương (GC14, luật cố định).
3. **Bổ đề 03.2 giữ bốn phần (a)–(d).** Bài 04, 05, 06, 09, 10 và deck 09 dẫn từng phần. **KN:** giữ nguyên nội dung và chữ cái của bốn phần; phần chính chỉ phát biểu và một đoạn trực quan; chứng minh đầy đủ ở Đọc thêm. Ở deck chỉ phát biểu (b) và (d).
4. **Nguồn của ví dụ.** Bài học CS188 của Bài 02 (báo cáo nguồn mục 7). **KN:** Ví dụ 03.1 mở bằng "Nhắc lại:" Ví dụ 02.1, nguồn như Bài 02 (Klein và Abbeel, CS188); chính sách chọn đều và $\gamma=1$ ghi "theo bài giảng gốc (2025–2026), tr. 55; số do học phần tính"; lưới $5\times5$, robot, MDP trái/phải ghi Sutton và Barto Ví dụ 3.5, 3.3, Bài tập 3.22 trong thân bài; không dùng ví dụ Student (Silver 2015) ở bất cứ đâu (TB25).
5. **Bài tập trùng với Bài 04.** Sutton và Barto 3.22, 3.25–3.28 đang là Bài tập 04.16, 04.13. **KN:** Bài 03 dùng chúng (chương 3, ăn khớp mạch 6; 3.22 bù chỗ xe đua không cho chính sách tối ưu đổi theo $\gamma$); `exercises.md` Bài 04 giữ nguyên tới lượt dựng lại Bài 04, khi đó bỏ hai bài này; ghi vào `de-xuat-tac-gia-*.md` của Bài 03. 3.24 ở lại Bài 04.
6. **Đổi số chéo ở G6.** Ánh xạ có hoán vị và có số chuyển sang bài khác (03.9 → 02.9; 03.20 → 03.2; 03.2 → 02.4). **KN:** G6 thay đồng thời bằng script có mã giữ chỗ trên bảng mục 6.4, rồi chạy lại `refs.py` và đọc lại từng câu đổi "Bài 03" thành "Bài 02"; commit sửa các bài khác riêng, sau khi Bài 03 đã đẩy lên.
7. **Một cách tham số hóa (TB25, luật cố định).** Mạch 5 dùng $\gamma=0$ làm ví dụ của mạch; $\gamma=0{,}9$, $c=13$ là dòng kết quả. **KN:** coi $\gamma=0$ là phản ví dụ dựng trên chính ví dụ chung (luật cố định: một lần dùng lại ví dụ chung), vì xe đua ở $\gamma=\tfrac12$ không có cặp chính sách nào không so sánh được và ví dụ thứ hai bị cấm; $\gamma=0{,}9$ và $c=13$ chỉ một dòng trên mặt trang, tính đủ ở Bài tập 03.5, 03.6.
8. **Tình huống 03.2 (CartPole).** Số liệu lấy từ notebook Bài 04, phụ thuộc hạt giống; phần "hậu quả quan sát được" dùng một chính sách do phương pháp của Bài 04 tìm ra. **KN:** giữ tình huống (GC-RL-8 cần một tình huống có giả thiết bị vi phạm thật; ô CartPole mất tính Markov), rút còn phần đánh giá chính sách cố định $\pi_0$ bằng giải hệ $324$ ẩn và bước của Bổ đề 03.2 bị hỏng; chỉ giữ số mà vai số liệu chạy lại được trong notebook; bỏ câu về chính sách do Bài 04 tìm.
9. **Ứng dụng.** **KN:** chỉ dùng mục "có" của báo cáo nguồn mục 4: tồn kho (Bertsekas 2020 Ví dụ 1.3.2; Szepesvári §2.2), nhìn trước một bước của chương trình backgammon và AlphaZero (Bertsekas 2020 §1.1), backgammon $10^{20}$ trạng thái (Sutton và Barto tr. 66), PageRank (MMDS §5.1.5, nói rõ là cùng dạng hệ, không phải MDP). Không dùng khuyến nghị theo MDP (chỉ có tóm tắt) và định giá động (chưa kiểm).
10. **Lỗi của nguồn ghi vào danh sách lệch P1** (`review-log.md`). **KN:** sửa và ghi: tr. 47 hàng cuối $\mathcal P_{11}\dots$ → $\mathcal P_{n1}\dots\mathcal P_{nn}$; tr. 44 thiếu lý do của bước thay $G_{t+1}$ bằng $v(S_{t+1})$ (thêm Bổ đề 03.2); tr. 48 thiếu điều kiện khả nghịch; tr. 55 không có số; tr. 34 $\gamma\in[0,1]$ không điều kiện; tr. 45, 47, 57 ký hiệu Silver đổi sang Sutton và Barto; tr. 58 "Intro to Probability" không tác giả (bỏ); ví dụ Student bỏ; PDF Bài 04 gốc tr. 9 ý chứng minh thiếu sự tồn tại nghiệm, tr. 7 không nói lớp chính sách.
11. **Tên các chính sách.** Bài 02 gọi chính sách "chậm ở Mát, nhanh ở Nóng" là $\pi'$ (Bài tập 02.7). **KN:** Bài 03 gọi nó $\pi_2$ và dẫn "Bài tập 02.7"; $\pi'$ dành cho chính sách bất kỳ trong Định lý 03.17; chính sách chọn đều là $\pi_{\mathrm{deu}}$ (chữ đứng không dấu, VP-RL-5).
12. **Luận điểm bìa.** Phương án 1 (22 âm tiết) nêu cấu trúc một bước bằng từ đã có; phương án 2 (16 âm tiết) nêu hệ phương trình. **KN:** phương án 1; điều kiện $\gamma<1$ và phần tối ưu ở ghi chú diễn giả của bìa và ở "Vấn đề trung tâm: kết luận".
13. **$\gamma=1$.** Định lý 03.10 chỉ cho $\gamma<1$. **KN:** trường hợp $\gamma=1$ chỉ ở phản ví dụ (luôn chậm), một dòng kết quả (luôn nhanh), Bài tập 03.2 và Đọc thêm; mỗi lần đều kiểm trực tiếp định thức và nêu lượt kết thúc chắc chắn; dòng "Phạm vi" của Định lý 03.10 dẫn Sutton và Barto §4.1 tr. 74.
14. **Toán tử Bellman.** **KN:** Bài 03 không định nghĩa $T_\pi$, $T_*$ (Bài 04 đã có Định nghĩa 04.1, 04.22); chứng minh viết vế phải tường minh $r_\pi+\gamma P_\pi v$.
15. **Khối phải bỏ theo quy định mới.** "Liên hệ với các bài sau" (GC-RL-3), mọi nhãn "Điều kiện áp dụng." (GC-RL-7), "Trong thực hành" quá một lần mỗi `##` (GC-RL-9), "véc-tơ" (VP-RL-8). **KN:** bỏ hết; "Trong thực hành" một lần ở §4 và một lần ở §6.
16. **Tài liệu tham khảo không có tệp.** Puterman (1994) §6.1, Bertsekas (2019), "Intro to Probability" của deck nguồn. **KN:** bỏ khỏi Bài 03; dùng Szepesvári (2010), Bertsekas (2020), MMDS (có tệp, báo cáo nguồn mục 3).
17. **Mạch 6 có trang "Bài tập: …".** Mạch 6 là vòng cải tiến rút gọn. **KN:** coi là mạch thuật toán theo luật cố định (câu hỏi nhanh và một trang "Bài tập: …" cuối mạch), dùng Bài tập 03.12 (số sau G3: 03.8); tổng vẫn 69 trang.
18. **Trang "Hội tụ: …" của một phương pháp trực tiếp.** **KN:** tiêu đề "Hội tụ: phép giải trực tiếp" (luật cố định gộp đánh giá vào trang "Hội tụ: …"); nội dung là dừng sau hữu hạn phép tính, chi phí, dữ liệu cần; không viết "hội tụ" như một phép lặp.
19. **Ngân sách trang và từ.** Deck 69 trang; ghi chú phần chính ≈ 12 600, Đọc thêm ≈ 1 950. Rủi ro: mạch 6 (12 trang) và §6 vượt khi viết đủ chứng minh. **KN:** cắt theo thứ tự cuối mục 2 (trang) và cuối mục 4 (từ); không vượt 70 trang nếu không có lý do sư phạm ghi trong storyboard.

### Chốt của điều phối viên (2026-12-24, G1)

Điều phối viên chấp nhận mọi kiến nghị (KN) của rủi ro 1–19, không sửa. Riêng ba điểm sau ghi thêm:

- **Rủi ro 1.**
  - Mạch 5–6 (thứ tự chính sách, $v_*$, $q_*$, phương trình tối ưu) đặt ở Bài 03, theo Sutton và Barto §3.6. Đây là một chỗ lệch P1 so với deck nguồn; lệch này được ghi lại.
  - Câu ở ghi chú Bài 02 dòng 873 sửa ở G6 của Bài 03 và commit riêng (fix materials-02).
- **Rủi ro 2.** Chứng minh đầy đủ Định lý 03.17 chỉ dùng hệ tuyến tính và chuỗi Neumann. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn (Szepesvári 2010, Định lý 2), không chứng minh, và để Bài 04 xử lý. Câu dẫn nguồn ghi đúng GC25.
- **Rủi ro 19.** Deck không vượt 70 trang.
