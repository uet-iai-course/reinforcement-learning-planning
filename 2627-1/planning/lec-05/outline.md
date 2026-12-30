# Dàn ý Bài 05: Dự đoán phi mô hình (dựng lại theo NT-RL-14, GC-RL-20, GC-RL-23, NT-RL-18–20)

Bản kế hoạch G1 của lượt dựng lại 2026-12-30 (`planning/quy-trinh-dung-bai.md` mục 3). Bản này thay dàn ý cũ (deck 70 trang theo quy tắc cũ, sáu mạch, ví dụ "tàu đổ bộ thu nhỏ" trên dãy bốn ô với $\gamma=1$); bản cũ còn trong lịch sử git. Ba tệp `analysis.md`, `storyboard.md`, `revision-plan-2026-10-12.md` là kế hoạch của bản cũ, không dùng làm đặc tả.

**Căn cứ.**
- Quy định: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL-1–23, NT-RL-8, NT-RL-13–20, TB1–TB33, VP-RL-3, VP-RL-11, BT-RL-1) và `tools/courses/rl-plan/luat-co-dinh.md`. Yêu cầu chung của tác giả 2026-12-26/27 (`scratchpad/brief-chung.md`): bìa không có luận điểm; dòng từ khóa mạch là kiến thức thu được; khái niệm mới theo khung GC-RL-23/NT-RL-19; trường hợp riêng nói rõ là trường hợp riêng; câu đủ nghĩa (NT-RL-20); không mã nội bộ trên mặt trang.
- Trình tự: `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 4, hàng 05 (bài toán: ước lượng $v_\pi$ từ các lượt; tính chất $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ → Monte Carlo lần ghé đầu tiên, dạng tăng dần; cải tiến TD(0) và cập nhật theo lô, có thể tách hai mạch; §4 cũ "Độ chệch, phương sai và hội tụ" chuyển vào bước đánh giá của từng thuật toán). Hàng 06–07: điều khiển (Monte Carlo điều khiển, Sarsa, Q-learning) thuộc Bài 06; không bài nào trong kế hoạch có TD $n$ bước hay TD($\lambda$).
- Báo cáo phân tích nguồn G1b `scratchpad/lec05/phan-tich-nguon.md` (mục 9: xe đua dưới chọn đều, bộ lượt ngắn, bộ lô; các mục còn lại khi có).
- Deck nguồn `RL-hk2-2025-2026/lecture-05-du-doan-phi-mo-hinh.pdf`; Sutton và Barto (2018) §5.1 (tr. in 92–94), §6.1 (tr. in 119–122), §6.2 (tr. in 124–126), §6.3 (tr. in 126–128), §16.1 (tr. in 421), §16.6 (tr. in 441–446); bài tập 5.2, 5.5, 5.9, 2.4, 6.1–6.6.
- Ghi chú và outline mới của Bài 01–04 (Bài 04: commit 5718b5f). Số hiệu dẫn dưới đây đã kiểm bằng `grep` trên các ghi chú đó (mục 6.3).

**Ranh giới với Bài 01–04 (đã chốt, không bàn lại).** Bài 05 chỉ "Nhắc lại:", không định nghĩa lại:
- lượt, phần thưởng, thời điểm kết thúc (Định nghĩa 01.7); lợi tức và hệ thức truy hồi (Định nghĩa 01.8, Mệnh đề 01.9); có mô hình và phi mô hình (Định nghĩa 01.15);
- mẫu chuyển (Định nghĩa 02.1); quỹ đạo, kết thúc, cắt lượt (Định nghĩa 02.3); lợi tức chiết khấu và chặn $R_{\max}/(1-\gamma)$ (Định nghĩa 02.9, Mệnh đề 02.10); hàm giá trị trạng thái $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (Định nghĩa 02.14); dự đoán và điều khiển (Nhận xét 02.17);
- tính Markov của phần tương lai (Bổ đề 03.2); phương trình Bellman kỳ vọng (Định lý 03.5); dạng ma trận, nghiệm duy nhất (Mệnh đề 03.9, Định lý 03.10);
- toán tử $T_\pi$ (Định nghĩa 04.1), tính co (Mệnh đề 04.3), ĐÁNH-GIÁ-LẶP (Thuật toán 04.8), quy hoạch động bất đồng bộ và điều kiện "mọi trạng thái được cập nhật vô hạn lần" (Thuật toán 04.26, Định lý 04.27).

Bài 05 mở từ đúng giới hạn Bài 04 để lại (ghi chú Bài 04, dòng 1210: "Mọi thuật toán của chương đọc hàm động lực $p$ ở mỗi phép cập nhật"): khi chỉ có các lượt tương tác, kỳ vọng trong $(T_\pi V)(s)$ không tính được.

**Ranh giới với Bài 06 trở đi.** Bài 05 chỉ dự đoán cho một chính sách cố định, dữ liệu theo chính sách. Không có $q$ học từ dữ liệu, không ε-tham lam, không dữ liệu khác chính sách (lấy mẫu quan trọng). Một câu nối ra ở trang "Tài liệu tham khảo" và cuối Tóm tắt chương: muốn cải thiện chính sách mà không có mô hình thì cần giá trị hành động. TD $n$ bước chỉ có một đoạn ở Đọc thêm, vì notebook (mục 12) dùng nó ở phần gợi mở.

Mọi con số dưới đây đã tính bằng phân số đúng trong `scratchpad/lec05/g1a/xe_dua5.py`, `luot5.py`, `them5.py` (`/data/tqlong/lectures/.venv/bin/python`); số đánh dấu "(G1b)" lấy từ `phan-tich-nguon.md` mục 9. Vai số liệu (G1c) dựng lại toàn bộ trong `scratchpad/lec05/so-lieu/`, vai độ chính xác tính lại độc lập.

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.1 Câu hỏi trung tâm (một ý)

**Khi không biết hàm động lực mà chỉ có các lượt sinh theo một chính sách, ước lượng giá trị của chính sách đó thế nào?**

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" chỉ có câu trên (TB20, NT11). Câu trả lời có điều kiện của từng mạch đặt ở ghi chú diễn giả và ở trang "Vấn đề trung tâm" của mạch Tổng kết.
- Đoạn dẫn của ghi chú (GC16, GC-RL-1) nêu câu hỏi trên cùng bốn đối tượng chính:
  - lần ghé một trạng thái và lợi tức sau lần ghé, có kỳ vọng $v_\pi(s)$;
  - quy tắc cập nhật $V(s)\leftarrow V(s)+\alpha\,[Y-V(s)]$ với mục tiêu cập nhật $Y$ và bước học $\alpha$; trung bình mẫu là trường hợp $\alpha_n=1/n$;
  - Monte Carlo lần ghé đầu tiên (mục tiêu $G_t$, không bootstrap) và TD(0) (mục tiêu $R_{t+1}+\gamma V(S_{t+1})$, bootstrap), cùng độ chệch, phương sai và điều kiện hội tụ của hai mục tiêu;
  - cập nhật theo lô trên dữ liệu cố định và hai nghiệm của nó.
- Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26).

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Bài 04 tính $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$ của xe đua bằng các lượt quét đọc hàm động lực; khi hàm động lực bị che, tác tử chỉ có các lượt như $\mathrm M\xrightarrow{\mathrm{nh},2}\mathrm N\xrightarrow{\mathrm{ch},1}\mathrm M\xrightarrow{\mathrm{nh},2}\mathrm N\xrightarrow{\mathrm{nh},-10}\mathrm Q$ của Ví dụ 02.2, và không tính được kỳ vọng trong $T_\pi$.
2. Vì $v_\pi(s)$ là kỳ vọng của lợi tức sau mỗi lần ghé $s$, trung bình các lợi tức sau lần ghé đầu tiên là một ước lượng không chệch: hai lượt cho $V(\mathrm M)=\tfrac12(\tfrac74-\tfrac12)=\tfrac58$; viết dạng tăng dần, đó là quy tắc cập nhật với bước học $\alpha_n=1/n$, và theo luật mạnh số lớn nó hội tụ về $v_\pi$, với độ lệch chuẩn $\sigma(\mathrm M)/\sqrt n\approx1{,}97/\sqrt n$.
3. Monte Carlo phải chờ hết lượt (trung bình 8 bước từ Mát) và không có mẫu nào khi lượt không kết thúc, như dưới $\pi_1$; TD(0) thay $G_t$ bằng $R_{t+1}+\gamma V(S_{t+1})$, cập nhật ngay sau mỗi chuyển: chuyển đầu của lượt trên cho $V(\mathrm M)=0+\tfrac12(2-0)=1$.
4. Mục tiêu TD chệch theo sai lệch của bảng, vì kỳ vọng của nó là $(T_\pi V)(s)$, nhưng mục tiêu một bước lý tưởng có phương sai $1{,}35$ ở Mát so với $3{,}88$ của lợi tức; với bước học thỏa điều kiện Robbins–Monro, TD(0) dạng bảng cũng hội tụ về $v_\pi$.
5. Khi chỉ có hai lượt, quét lại chúng tới khi bảng hết đổi: Monte Carlo theo lô cho trung bình mẫu $(\tfrac58;-\tfrac{21}4)$, TD theo lô cho giá trị của mô hình đếm từ dữ liệu $(-\tfrac{10}{13};-\tfrac{84}{13})$; hai nghiệm khác nhau, và nghiệm nào gần $v_\pi$ hơn tùy dữ liệu và tính Markov.

### 1.3 Mục tiêu học tập

**Deck** (NT-RL-13: mở bằng "Sau bài này, sinh viên có thể:", 8 âm tiết; `luat-co-dinh.md`: 3–5 dòng; bản giao việc: 5–7; chọn 5 để thỏa cả hai; mỗi dòng ≤ 12 âm tiết; trần 80 theo NT-RL-20; "Monte Carlo" tính 4 âm tiết, "TD(0)" tính 3):

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| 1 | Tính lợi tức sau lần ghé đầu và mọi lần ghé. | 11 | 2 | 05.1; 05.7, 05.8 |
| 2 | Thực hiện Monte Carlo lần ghé đầu dạng tăng dần. | 12 | 2 | 05.2; 05.9, 05.10 |
| 3 | Thực hiện cập nhật sai phân thời gian TD(0). | 11 | 3 | 05.3; 05.11, 05.12 |
| 4 | So sánh độ chệch, phương sai và điều kiện hội tụ. | 11 | 2, 3 | 05.4; 05.13, 05.14, 05.15 |
| 5 | Tính nghiệm Monte Carlo và nghiệm TD theo lô. | 12 | 4 | 05.5, 05.6 |

Tổng 57 âm tiết, cộng dòng mở 8: 65 ≤ 80. Dòng 3 là lần đầu "TD" lên mặt trang: thêm "(temporal difference, TD)" sau "sai phân thời gian" (VP-RL-11; +4 âm tiết, vẫn ≤ 80). Số bài tập theo mục 7.

**Ghi chú** (danh sách đầy đủ, mỗi dòng động từ + đối tượng):

1. Liệt kê các lần ghé một trạng thái trong một lượt, tính lợi tức sau lần ghé đầu tiên và sau mọi lần ghé bằng truy hồi ngược, và giải thích vì sao mỗi lợi tức đó có kỳ vọng $v_\pi(s)$.
2. Chạy Monte Carlo lần ghé đầu tiên dạng tăng dần trên một vài lượt; viết trung bình mẫu thành quy tắc cập nhật với bước học $\alpha_n=1/n$, và so với bước học hằng.
3. Chạy TD(0) trên một lượt có tự chuyển và chuyển vào trạng thái kết thúc; tính mục tiêu TD và sai số TD ở từng chuyển.
4. Tính độ chệch của mục tiêu TD qua $(T_\pi V)(s)$, so phương sai của lợi tức với phương sai của mục tiêu một bước lý tưởng, và phát biểu đủ giả thiết của định lý hội tụ cho Monte Carlo và cho TD(0) dạng bảng, kèm chi phí mỗi cập nhật.
5. Chạy cập nhật theo lô trên một tập lượt cố định, tính nghiệm Monte Carlo theo lô và nghiệm TD theo lô, và nêu điều kiện để mỗi nghiệm gần $v_\pi$.

## 2. Bố cục mạch (GC-RL-20, NT-RL-14; một bài toán, hai mạch cải tiến)

Bài 05 có một bài toán: dự đoán $v_\pi$ khi không có mô hình. Bố cục chuẩn cho bài một bài toán có nhiều cải tiến (NT-RL-14): mạch 1 giới thiệu (bước 1–3); mạch 2 tính chất và thuật toán chính (bước 4–8, 10); mạch cải tiến tách hai (mạch 3 TD(0), mạch 4 cập nhật theo lô; bước 9 rồi 5–8, 10); mạch 5 "Tổng kết". Không có mạch "Phụ lục": chứng minh dài nằm ở `## Đọc thêm: …` của ghi chú.

| Bước | Mạch | Nội dung |
|---|---|---|
| 1–3 bài toán, ví dụ, ứng dụng | 1 | dự đoán khi hàm động lực bị che; xe đua với hai lượt; mốc so sánh: đếm tần suất rồi giải hệ; AlphaGo, TD-Gammon, notebook Lunar Lander |
| 4 tính chất | 2 | $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$; lợi tức sau mỗi lần ghé có kỳ vọng $v_\pi(s)$ (Mệnh đề 05.4) |
| 5 ý tưởng + một cập nhật tính tay | 2 | thay kỳ vọng bằng trung bình mẫu: $V(\mathrm M)=\tfrac74$, rồi $\tfrac58$ |
| 6 listing + chạy tay | 2 | `MC-LẦN-GHÉ-ĐẦU`; hai lượt |
| 7 cài đặt | 2 | tính lợi tức ngược, đánh dấu lần ghé đầu, bỏ lượt bị cắt |
| 8 đánh giá | 2 | không chệch, phương sai $\sigma^2(s)/n$, hội tụ hầu chắc chắn; mọi lần ghé chệch ở $n$ hữu hạn; chi phí $O(T)$ mỗi lượt, chờ hết lượt |
| 9 cải tiến 1 (bootstrap) | 3 | giới hạn: chờ hết lượt, $\pi_1$ không kết thúc; TD(0), một lượt chạy tay; độ chệch $(T_\pi V)(s)-v_\pi(s)$, phương sai, Robbins–Monro, chi phí $O(1)$ mỗi chuyển |
| 9 cải tiến 2 (dữ liệu cố định) | 4 | giới hạn: hai lượt, kết quả phụ thuộc thứ tự; cập nhật theo lô; hai nghiệm; điều kiện bước học; chi phí mỗi lượt quét |
| 10 bài tập | 2, 3, 4 | "Câu hỏi:" sau ý chính cuối của mỗi mạch; "Bài tập: …" cuối mạch 2, 3, 4; bài tổng hợp có lời giải cuối mạch 4 |

Năm mạch, ≤ 8 (NT-RL-15(a)). Mạch 5 "Tổng kết" (TB32, NT-RL-9, GC-RL-15).

**Vòng đủ và vòng rút gọn.**
- Thuật toán chính (Monte Carlo lần ghé đầu tiên, dạng tăng dần) đi đủ bước 5–8: ý tưởng với một cập nhật tính tay → listing tách hàm con → chạy tay hiện dần → "Cài đặt" (không mã) → hội tụ, phương sai, chi phí.
- TD(0) đi vòng rút gọn về listing (chỉ dòng đổi so với listing Monte Carlo được tô), nhưng có chạy tay đủ một lượt và ba trang đánh giá (độ chệch, phương sai, hội tụ), vì kế hoạch chung chuyển §4 cũ "Độ chệch, phương sai và hội tụ" vào bước đánh giá của từng thuật toán và TD(0) là thuật toán Bài 06, 07 dùng lại (như lặp giá trị ở Bài 04; mục 8, rủi ro 5).
- Cập nhật theo lô đi vòng rút gọn: giới hạn bằng số → ý tưởng với một cập nhật → dòng đổi trong listing → hai lượt quét chạy tay → hai nghiệm → điều kiện bước học và chi phí trên một trang.

**Sơ đồ neo** (TB2, NT-RL-14): bốn khối "Dự đoán không có mô hình" → "Monte Carlo lần ghé đầu" → "TD(0): bootstrap" → "Cập nhật theo lô". Vẽ ở trang "Nội dung"; trang tiêu đề mạch 2–4 có bản thu nhỏ, khối của mạch được tô; "Tổng kết" dùng lại sơ đồ, thêm dòng giới hạn dưới mỗi khối (TB32). Nhãn ≤ 5 âm tiết, tự đủ nghĩa (NT-RL-20).

**Khung chung** (CLAUDE.md của học phần):
- Bài toán trung tâm như 1.1.
- Đối tượng chung: MDP hữu hạn có trạng thái kết thúc, hàm động lực $p$ không được đọc; chính sách cố định $\pi(a\mid s)$; các lượt $S_0,A_0,R_1,\dots,S_T$ sinh theo $\pi$; lợi tức $G_t$, $G_T=0$; bảng ước lượng $V$ với $V=0$ ở trạng thái kết thúc; bộ đếm $N(s)$; mục tiêu cập nhật $Y$; bước học $\alpha$ hoặc $\alpha_n(s)$; sai số TD $\delta_t$; tập dữ liệu cố định $\mathcal D$; mô hình đếm $\hat p$, $\hat r$.
- Giả thiết: $\mathcal S$ hữu hạn; $\pi$ và luật của môi trường không đổi; dữ liệu theo chính sách; $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma<1$ trong phần chính ($\gamma=1$ chỉ ở Đọc thêm và bài tập của Sutton và Barto, kèm giả thiết lượt kết thúc với xác suất 1); Monte Carlo cần lượt kết thúc.
- Chuỗi định nghĩa → kết quả → phương pháp: $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (Định nghĩa 02.14) → lần ghé, lợi tức sau lần ghé có kỳ vọng $v_\pi(s)$ → trung bình mẫu, dạng tăng dần, quy tắc cập nhật với mục tiêu và bước học → Monte Carlo lần ghé đầu, không chệch, luật mạnh số lớn → phương trình Bellman kỳ vọng (Định lý 03.5) → mục tiêu TD bootstrap, sai số TD, sai số Monte Carlo là tổng sai số TD → kỳ vọng của mục tiêu TD là $(T_\pi V)(s)$, phương sai nhỏ hơn, Robbins–Monro → TD(0) → cập nhật theo lô, trung bình mẫu và mô hình đếm.
- Giới hạn: Monte Carlo cần lượt kết thúc và có phương sai của cả lợi tức; TD dựa vào tính Markov của trạng thái và chệch khi bảng sai; cả hai chỉ đánh giá chính sách sinh dữ liệu; bảng cần $\lvert\mathcal S\rvert$ ô được ghé đủ nhiều (Lunar Lander rời rạc hóa: 1 935/9 216 ô được ghé, notebook).

**Liên kết trên mỗi trang** (bài học Bài 01): mỗi trang nội dung có một câu nối ≤ 12 chữ nêu kết quả được thừa hưởng và nhu cầu mới, tính vào mật độ; storyboard ghi câu này cho từng trang. Mặt trang giữ đúng mức chắc chắn của ghi chú.

**Lệch P1 so với deck nguồn** (ghi vào `review-log.md`, danh sách lệch; vai b bổ sung số trang nguồn ở `phan-tich-nguon.md` mục 1):
- ví dụ chung đổi từ ví dụ của bản cũ (tàu đổ bộ thu nhỏ, $\gamma=1$) sang xe đua của Bài 02–04 với $\gamma=\tfrac12$ và chọn đều (TB25; mục 3); dãy bảy ô của bản cũ bị bỏ;
- thứ tự theo NT-RL-14: Monte Carlo đủ vòng; TD(0) và cập nhật theo lô là hai cải tiến; §4 cũ chia vào bước đánh giá của mạch 2 (Monte Carlo) và mạch 3 (TD);
- ví dụ A–B tám lượt (Sutton và Barto Ví dụ 6.4) chỉ còn một dòng kết quả và một hình ở mạch 4, vì notebook mục 9.1 kiểm lại nó;
- thêm mốc so sánh "đếm tần suất rồi giải hệ" ở mạch 1 (NT-RL-14 bước 2), trùng nghiệm TD theo lô ở mạch 4.

### Mạch 1. Mở đầu (khung NT11; mã `L05-A`, 9 trang)

Không có trang tiêu đề mạch (NT-RL-18 chỉ cho mạch 2–5). Câu chuyện: Bài 04 đánh giá chính sách bằng các lượt quét đọc $p$; khi chỉ có các lượt, cần ước lượng $v_\pi$ từ chính các lượt đó.

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | A01 | (bìa) | tên bài, học phần, học kỳ; không dòng luận điểm (NT-RL-8 sửa 2026-12-26) | — |
| 2 | A02 | Tiên quyết và quy ước | "Nhắc lại:" Định nghĩa 02.14 ($v_\pi$ là kỳ vọng của lợi tức), Mệnh đề 02.10 ($G_t=R_{t+1}+\gamma G_{t+1}$), Định lý 03.5, Định nghĩa 04.1 ($T_\pi$ đọc $p$); "Ký hiệu:" lượt $S_0,A_0,R_1,\dots,S_T$, $G_T=0$, bảng $V$ với $V=0$ ở trạng thái kết thúc | — |
| 3 | A03 | Mục tiêu học tập | bảng 1.3 | — |
| 4 | A04 | Nội dung | sơ đồ neo bốn khối + "Tổng kết" | `anchor-chain-deck.svg` |
| 5 | A05 | Vấn đề trung tâm | hộp "Câu hỏi:" 1.1 | — |
| 6 | A06 | Xe đua khi hàm động lực bị che | đồ thị xe đua: cạnh ghi hành động và phần thưởng, xác suất thay bằng dấu hỏi; $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$; bảng hai lượt (mục 3) | `racing-hidden-deck.svg` (dựng từ `img/lec-03/` hoặc `img/lec-04/racing-mdp-deck.svg`) |
| 7 | A07 | Bài toán dự đoán phi mô hình | "Đầu vào:" $\pi$, các lượt theo $\pi$; "Đầu ra:" bảng $V\approx v_\pi$; giới hạn: không đọc $p$, mỗi chuyển cho một kết quả, số lượt hữu hạn; mốc so sánh: đếm từ hai lượt cho tần suất Mát → Nóng $\tfrac34$ (thật: $\tfrac14$), giải hệ của mô hình đếm cho $(-\tfrac{10}{13};-\tfrac{84}{13})$, xa $(\tfrac{24}{17};-\tfrac{84}{17})$; "Câu hỏi:" mạch 1 | `count-model-deck.svg` |
| 8 | A08 | Ứng dụng: ước lượng giá trị từ các ván tự chơi | AlphaGo: mạng giá trị học bằng đánh giá chính sách Monte Carlo trên các ván tự chơi của mạng chính sách học tăng cường, 30 triệu thế cờ, mỗi thế lấy từ một ván riêng (Sutton và Barto §16.6, tr. in 444–446; Silver và cộng sự 2016); AlphaGo Zero: đầu giá trị cực tiểu $(z-v)^2$ với $z$ là kết quả cuối ván (Silver và cộng sự 2017, phương trình 1; có tệp kiểm); TD-Gammon: xác suất thắng học bằng TD($\lambda$) với mạng nơ-ron từ các ván tự chơi (Tesauro 1995; Sutton và Barto §16.1, tr. in 421); notebook: giá trị của bộ điều khiển heuristic Lunar Lander từ 2 000 lượt | `applications-pred-deck.svg` |
| 9 | A09 | Khung chung | đối tượng, giả thiết, chuỗi định nghĩa → kết quả → phương pháp (mục 2, "Khung chung"), bảng ba cột | — |

- **Câu vào:** bìa. **Câu ra** (A09): "Monte Carlo trước: giá trị là kỳ vọng của lợi tức."
- **Câu hỏi:** (A07) "Hai lượt có bao nhiêu chuyển xuất phát từ Mát, và bao nhiêu chuyển trong đó sang Nóng?" Lời giải trên mặt trang (fragment): bốn chuyển, ba sang Nóng; tần suất $\tfrac34$, trong khi dưới chọn đều xác suất thật là $\tfrac14$.
- **Ví dụ của mạch** (NT23): không tính tay; xe đua chỉ được nêu dữ liệu, mốc so sánh là một dòng kết quả.
- **Ghi chú:** `## 1. Dự đoán khi không có mô hình` (≈ 1 100 từ): đoạn mở (≈ 120: kết quả thừa hưởng, bài toán, hình sơ đồ neo); `### 1.1 Xe đua khi hàm động lực bị che` (≈ 380: Ví dụ 05.1 hai lượt, Định nghĩa 05.1 bài toán dự đoán phi mô hình); `### 1.2 Mốc so sánh: đếm tần suất rồi giải hệ` (≈ 200: Nhận xét 05.2, Ví dụ 05.2); `### 1.3 Ứng dụng` (≈ 300: ba ứng dụng có nguồn, mục 8 rủi ro 7); "Câu hỏi tự kiểm tra" (≈ 100).
- **Bỏ** so với bản cũ: Ví dụ 05.1 cũ (tàu đổ bộ thu nhỏ), Nhận xét 05.2 cũ, §1.2 "Khung chung của các quy tắc cập nhật" (chuyển vào mạch 2, Định nghĩa 05.7); bảng ký hiệu dài (626 → ≈ 250 từ, ≤ 15 dòng).

### Mạch 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên (thuật toán chính, vòng đủ; mã `L05-B`, 16 trang)

Câu chuyện: giá trị là kỳ vọng của lợi tức; lợi tức sau mỗi lần ghé một trạng thái có kỳ vọng đó; trung bình các lợi tức sau lần ghé đầu tiên là ước lượng không chệch; viết dạng tăng dần, trung bình mẫu là quy tắc cập nhật với bước học $1/n$; độ lệch chuẩn giảm như $1/\sqrt n$, nhưng phải chờ hết lượt.

Trang tiêu đề `L05-B00`, `id="mach-2"`: "2." + h2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên" + `p.strand-keys strand-keys-list`, bốn cụm (kiến thức thu được, NT-RL-18):
- lợi tức sau mỗi lần ghé có kỳ vọng bằng giá trị của trạng thái
- trung bình lợi tức sau lần ghé đầu tiên là ước lượng không chệch
- trung bình mẫu là quy tắc cập nhật với bước học $1/n$
- độ lệch chuẩn của ước lượng giảm theo căn bậc hai số lượt

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | B00 | (tiêu đề mạch) | như trên | `anchor-chain-l2.svg` |
| 2 | B01 | Giá trị là kỳ vọng của lợi tức | "Nhắc lại:" Định nghĩa 02.14; lượt 1 tính ngược như Ví dụ 02.7: $G_3=-10$, $G_2=-3$, $G_1=-\tfrac12$, $G_0=\tfrac74$; mỗi $G_t$ là một mẫu của biến có kỳ vọng $v_\pi(S_t)$ | `returns-backward-deck.svg` |
| 3 | B02 | Lần ghé một trạng thái | Định nghĩa 05.3 (lần ghé, lần ghé đầu tiên, mọi lần ghé; danh sách có nhãn đậm); trục thời gian lượt 1, Mát ở $t=0,2$, Nóng ở $t=1,3$, lần ghé đầu được tô | `visits-timeline-deck.svg` |
| 4 | B03 | Lần ghé đầu tiên: ví dụ và phi ví dụ | trái: lượt 2, Mát ở $t=0$ và $t=1$ liền nhau qua tự chuyển, lần ghé đầu vẫn là $t=0$ (hai lần ghé liền nhau là đặc điểm không thiết yếu); phải: phi ví dụ NT-RL-20: "Thời điểm $t=2$ của lượt 1 là một lần ghé Mát nhưng không là lần ghé đầu tiên, vì Mát đã được ghé ở $t=0$." | hai hình nhỏ cùng khung |
| 5 | B04 | Lợi tức sau lần ghé có kỳ vọng $v_\pi(s)$ | Mệnh đề 05.4: với lần ghé thứ $k$ có thật, $\mathbb E_\pi[G_{t_k}]=v_\pi(s)$; ý tưởng chứng minh một dòng: Bổ đề 03.2 áp tại thời điểm ghé (trần 50) | — |
| 6 | B05 | Ý tưởng: thay kỳ vọng bằng trung bình mẫu | một cập nhật tính tay: sau lượt 1, $V(\mathrm M)=\tfrac74$; sau lượt 2, $V(\mathrm M)=\tfrac12(\tfrac74-\tfrac12)=\tfrac58$; "tương tự ĐÁNH-GIÁ-LẶP nhưng khác ở: trung bình trên các lượt thay kỳ vọng theo $p$" | `mc-average-deck.svg` |
| 7 | B06 | Mục tiêu cập nhật và bước học | Định nghĩa 05.7, công thức có `\underbrace` bốn số hạng: ước lượng cũ, bước học, mục tiêu, sai lệch; thế số: $\tfrac58=\tfrac74+\tfrac12(-\tfrac12-\tfrac74)$ | — |
| 8 | B07 | Trung bình mẫu là trường hợp $\alpha_n=1/n$ | Mệnh đề 05.6 (trung bình gia tăng) như trường hợp riêng, câu nói rõ "là trường hợp riêng"; bước hằng là trường hợp khác, trọng số $\alpha(1-\alpha)^{n-i}$ (Mệnh đề 05.8); bảng hai cột $1/n$ \| $\alpha=\tfrac12$: sau lượt 1 $\tfrac74$ \| $\tfrac78$; sau lượt 2 $\tfrac58$ \| $\tfrac3{16}$ | bảng |
| 9 | B08 | Mục tiêu Monte Carlo: ví dụ và phi ví dụ | ví dụ: $G_0=\tfrac74$ là mục tiêu tại Mát ở lượt 1; ví dụ thứ hai khác ở quy tắc chọn lần ghé: $G_2=-3$ theo mọi lần ghé; phi ví dụ NT-RL-20: "Phần thưởng $R_1=2$ không là mục tiêu Monte Carlo tại Mát: nó bỏ các phần thưởng sau, nên kỳ vọng là $\tfrac32$, khác $v_\pi(\mathrm M)=\tfrac{24}{17}$." | hai hình nhỏ |
| 10 | B09 | Thuật toán MC-LẦN-GHÉ-ĐẦU | Thuật toán 05.9: `SINH-LƯỢT(π)`, `TÍNH-LỢI-TỨC(lượt, γ)` (tính ngược), `CẬP-NHẬT-TRUNG-BÌNH(s, g)`; "Đầu vào:", "Đầu ra:"; ≤ 20 dòng, hai cột | — |
| 11 | B10 | Chạy tay trên hai lượt | bảng lượt / $t$ / $S_t$ / lần ghé đầu? / $G_t$ / $N(s)$ / $V(s)$, mỗi fragment một lời gọi hàm con (mục 3) | — |
| 12 | B11 | Cài đặt | không mã: lượt phải kết thúc, $G_T=0$, không cập nhật trạng thái kết thúc; một lần quét ngược cho mọi $G_t$; lần ghé đầu nhận ra bằng thời điểm ghé nhỏ nhất của mỗi trạng thái; $N(s)$ riêng mỗi trạng thái; lượt bị cắt ngắn bị bỏ (notebook: 42 trong 2 000 lượt) | — |
| 13 | B12 | Hội tụ: Monte Carlo lần ghé đầu tiên | Định lý 05.12 ("Giả thiết:" lượt kết thúc, lượt độc lập cùng phân phối trạng thái đầu, mỗi trạng thái được ghé với xác suất dương, $\lvert R\rvert\le R_{\max}$; "Kết luận:" không chệch, phương sai $\sigma^2(s)/n$, hội tụ hầu chắc chắn); thế số $\sigma^2(\mathrm M)\approx3{,}88$: cần $n\ge389$ lượt để độ lệch chuẩn ≤ $0{,}1$; mọi lần ghé: hội tụ nhưng chệch ở $n$ hữu hạn (Định lý 05.13, một dòng) (trần 50) | — |
| 14 | B13 | Chi phí: chờ hết lượt | thời gian $O(T)$ mỗi lượt, bộ nhớ $O(\lvert\mathcal S\rvert)$ cho $V$, $N$ và $O(T)$ cho lượt đang chạy; số đo: từ Mát trung bình 8 bước, $\Pr(T>20)\approx0{,}051$; mọi cập nhật chờ tới $S_T$ | `episode-length-deck.svg` |
| 15 | B14 | Câu hỏi: mẫu của lần ghé đầu tiên | "Theo lần ghé đầu tiên, lượt 1 cho mẫu nào tại Mát?" phương án $\tfrac74$ / $-3$ (lấy lần ghé cuối) / $-\tfrac58$ (trung bình hai lần ghé, tức mọi lần ghé) / $2$ (chỉ phần thưởng đầu); lời giải trên mặt trang: $\tfrac74$ | — |
| 16 | B15 | Bài tập: lần ghé và lợi tức trên lượt thứ ba | đề Bài tập 05.1 (chỉ đề) | — |

- **Câu vào:** "Monte Carlo trước: giá trị là kỳ vọng của lợi tức." **Câu ra** (B15): "Mọi cập nhật phải chờ lượt kết thúc."
- **Câu hỏi:** B14, sau ý chính cuối (hội tụ, chi phí). Ba hiểu lầm có trong bản cũ và đề Bài tập 5.2, 5.5 của Sutton và Barto (lần ghé đầu với mọi lần ghé; lợi tức với phần thưởng); nguồn từng hiểu lầm ghi trong storyboard (mục 8, rủi ro 6).
- **Ví dụ của mạch** (NT23): Monte Carlo lần ghé đầu trên lượt 1, lượt 2: B05 bước đầu, B06 thế số, B10 bảng đủ.
- **Khái niệm** (GC-RL-23, NT-RL-19): lần ghé (đủ tầng, B02–B04 cùng B14); mục tiêu cập nhật (đủ tầng, B05–B08); bước học (gọn, B06–B07, trường hợp riêng $\alpha_n=1/n$); ước lượng không chệch, hội tụ hầu chắc chắn (phụ, B12). Bảng khái niệm ở mục 2, cuối mạch 4.
- **Ghi chú:** `## 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên` (≈ 3 300 từ):
  - đoạn mở (≈ 80);
  - `### 2.1 Lợi tức sau lần ghé` (≈ 900): Ví dụ 05.3 (lượt 1 tính ngược, dẫn Ví dụ 02.7), Định nghĩa 05.3, Ví dụ 05.4 (lượt 2 và phi ví dụ), Mệnh đề 05.4 có chứng minh, liên hệ AlphaGo (một mẫu mỗi ván);
  - `### 2.2 Trung bình mẫu, mục tiêu cập nhật và bước học` (≈ 750): Định nghĩa 05.5 (ước lượng Monte Carlo), Mệnh đề 05.6 (trung bình gia tăng, chứng minh hai dòng), Định nghĩa 05.7, Mệnh đề 05.8 (trọng số của bước hằng), Ví dụ 05.5 (hai cột $1/n$, $\tfrac12$), phi ví dụ $R_1$;
  - `### 2.3 Thuật toán dự đoán Monte Carlo` (≈ 450; tên giữ gần tên notebook ô 39 dẫn): Thuật toán 05.9 giữ hai pha của notebook ô 37 (tính $G$ ngược, rồi duyệt xuôi với tập $H$ các trạng thái đã ghé), Ví dụ 05.6;
  - `### 2.4 Cài đặt` (≈ 200 + khối ```` ```python fold ```` `compute_returns`, `mc_prediction`, tên khớp notebook): Nhận xét 05.10;
  - `### 2.5 Hội tụ, phương sai và chi phí` (≈ 820): Định nghĩa 05.11, Định lý 05.12 có chứng minh, Định lý 05.13 (chứng minh ở Đọc thêm), Nhận xét 05.14 (mọi lần ghé chệch ở $n$ hữu hạn, Sutton và Barto Bài tập 5.5; bước hằng không hội tụ), Nhận xét 05.15 (chi phí), Ví dụ 05.7 (389 lượt; độ dài lượt);
  - "Câu hỏi tự kiểm tra" (≈ 100).
- **Lấy từ** bản cũ: §2.1 (1 036 → 250, bỏ Định nghĩa 05.3 và Mệnh đề 05.4 cũ trùng Bài 01–02), §2.2 (1 026 → 650), §2.3 + §2.4 (1 401 → 750), §2.5 (661 → 450), §2.6 (1 701 → 820; chứng minh Định lý 05.17 cũ sang Đọc thêm).

### Mạch 3. Sai phân thời gian TD(0) (cải tiến 1; mã `L05-C`, 15 trang)

Câu chuyện: Monte Carlo chờ hết lượt và không có mẫu khi lượt không kết thúc; phương trình Bellman cho phép thay phần đuôi $G_{t+1}$ bằng giá trị ước lượng của trạng thái kế tiếp; mục tiêu mới bootstrap, có ngay sau mỗi chuyển, chệch theo sai lệch của bảng nhưng phương sai nhỏ hơn; với bước học Robbins–Monro, TD(0) dạng bảng hội tụ về $v_\pi$.

Trang tiêu đề `L05-C00`, `id="mach-3"`: "3." + h2 "Sai phân thời gian TD(0)" + `p.strand-keys strand-keys-list`, năm cụm:
- mục tiêu TD gồm phần thưởng một bước và giá trị ước lượng của trạng thái kế tiếp
- sai số Monte Carlo bằng tổng chiết khấu của các sai số TD
- kỳ vọng của mục tiêu TD bằng toán tử Bellman đánh giá áp vào bảng
- mục tiêu một bước lý tưởng có phương sai không lớn hơn lợi tức
- điều kiện Robbins–Monro của bước học cho hội tụ của TD(0) dạng bảng

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | C00 | (tiêu đề mạch) | như trên | `anchor-chain-l3.svg` |
| 2 | C01 | Monte Carlo chờ hết lượt | giới hạn bằng số: ở lượt 1, $V(\mathrm M)$ chỉ đổi sau bước thứ tư; dưới $\pi_1$ (nhanh ở Mát, chậm ở Nóng), lượt không bao giờ kết thúc, nên không có lợi tức nào, dù $v_{\pi_1}=(\tfrac72;\tfrac52)$ (Bài 03) | `update-times-deck.svg` (thời điểm cập nhật của hai phương pháp trên lượt 1) |
| 3 | C02 | Ý tưởng: một bước rồi dùng giá trị ước lượng | "Nhắc lại:" Định lý 03.5; $G_t=R_{t+1}+\gamma G_{t+1}$, thay $G_{t+1}$ bằng $V(S_{t+1})$; một cập nhật tính tay, chuyển đầu của lượt 1, $\alpha=\tfrac12$: $Y=2+\tfrac12\cdot0=2$, $\delta=2$, $V(\mathrm M)=1$; "tương tự ĐÁNH-GIÁ-TẠI-CHỖ (Thuật toán 04.10) nhưng khác ở: một mẫu chuyển thay kỳ vọng theo $p$" | `td-backup-deck.svg` |
| 4 | C03 | Mục tiêu TD và sai số TD | Định nghĩa 05.16 (mục tiêu TD, sai số TD, cập nhật TD(0); mục tiêu bootstrap), `\underbrace` ba số hạng: phần thưởng một bước, giá trị ước lượng kế tiếp chiết khấu, ước lượng hiện tại; "Monte Carlo là trường hợp mục tiêu không bootstrap"; thế số $t=1$: $Y=1+\tfrac12\cdot1=\tfrac32$ | — |
| 5 | C04 | Mục tiêu bootstrap: ví dụ và phi ví dụ | ví dụ: ở $t=1$ của lượt 1, mục tiêu đọc $V(\mathrm M)=1$ vừa học; phi ví dụ NT-RL-20: "Ở $t=3$ của lượt 1, Nóng sang Quá nhiệt; giá trị của trạng thái kết thúc cố định bằng $0$, nên mục tiêu $-10$ không đọc ước lượng nào và trùng $G_3$." Trường hợp riêng $\gamma=0$: mục tiêu TD và Monte Carlo đều là $R_{t+1}$ | hai hình nhỏ |
| 6 | C05 | Sai số Monte Carlo là tổng các sai số TD | Mệnh đề 05.17 (bảng cố định trong lượt): $G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k$; thế số lượt 1 với $V=(1;-5)$: $\delta=(-\tfrac32,\tfrac{13}2,-\tfrac32,-5)$, tổng chiết khấu $\tfrac34=G_0-V(\mathrm M)$ | — |
| 7 | C06 | Thuật toán TD(0) | Thuật toán 05.18: dòng đổi so với Thuật toán 05.9 được tô: bỏ `TÍNH-LỢI-TỨC`, gọi `CẬP-NHẬT-TD(s, r, s′)` sau mỗi chuyển | — |
| 8 | C07 | Chạy tay TD(0) trên lượt 1 | bảng $t$ / chuyển / $R_{t+1}$ / $Y_t$ / $\delta_t$ / giá trị mới, bốn hàng hiện dần (mục 3); dòng kết quả lượt 2: $(\tfrac{93}{128};-\tfrac{117}{16})$ | — |
| 9 | C08 | Cài đặt | không mã: $V$ ở trạng thái kết thúc cố định bằng $0$; đọc $V(S_{t+1})$ trước khi ghi $V(S_t)$ (tự chuyển Mát → Mát của lượt 2); lượt bị cắt ngắn: mục tiêu ở điểm cắt vẫn bootstrap, không đặt $V=0$ (Tình huống 05.2); bước hằng hay lịch theo $N(s)$; giá trị khởi tạo đi vào mục tiêu của trạng thái đứng trước | — |
| 10 | C09 | Độ chệch của mục tiêu TD | Mệnh đề 05.20: $\mathbb E_\pi[Y_t\mid S_t=s]=(T_\pi V)(s)$, độ chệch $\gamma\sum_{s'}P_\pi(s'\mid s)\,[V(s')-v_\pi(s')]$, bằng $0$ khi $V=v_\pi$; thế số $V=0$: $\mathbb E[Y\mid\mathrm M]=\tfrac32$, độ chệch $\tfrac3{34}$; Ý nghĩa: TD(0) là phiên bản lấy mẫu của Định nghĩa 04.1 | — |
| 11 | C10 | Phương sai của hai mục tiêu | Định lý 05.21: $\operatorname{Var}(R_{t+1}+\gamma v_\pi(S_{t+1})\mid S_t=s)\le\operatorname{Var}(G_t\mid S_t=s)$ (luật phương sai toàn phần); bảng Mát $1{,}35$ / $3{,}88$, Nóng $26{,}85$ / $28{,}90$; Nhận xét 05.22 một dòng: mục tiêu thật dùng $V$, không dùng $v_\pi$ | `variance-bars-deck.svg` |
| 12 | C11 | Hội tụ: TD(0) dạng bảng | Định lý 05.23 ("Giả thiết:" $\mathcal S$ hữu hạn, dữ liệu theo $\pi$, $\lvert R\rvert\le R_{\max}$, $\gamma<1$, mọi trạng thái được cập nhật vô hạn lần, $\sum_n\alpha_n(s)=\infty$, $\sum_n\alpha_n(s)^2<\infty$; "Kết luận:" $V\to v_\pi$ hầu chắc chắn); dẫn Sutton và Barto §6.2, chứng minh ngoài phạm vi; "Bảo đảm:" một dòng cho bước hằng: không hội tụ, dao động quanh $v_\pi$ (trần 50) | — |
| 13 | C12 | So sánh: Monte Carlo và TD(0) | bảng Tiêu chí / Monte Carlo lần ghé đầu / TD(0): mục tiêu; độ chệch; phương sai; cập nhật lúc nào; cần lượt kết thúc; chi phí mỗi chuyển $O(1)$ cả hai, nhưng Monte Carlo cần thêm bộ nhớ $O(T)$; cần tính Markov; dòng số liệu notebook (đường học mục 8.1, một lần chạy đã nhúng) | — |
| 14 | C13 | Câu hỏi: một bước TD(0) | "Ở chuyển Nóng → Mát của lượt 1, bảng ngay trước là $V=(1;0)$, $\alpha=\tfrac12$. $V(\mathrm N)$ mới bằng bao nhiêu?" phương án $\tfrac34$ / $\tfrac12$ (đọc $V(\mathrm M)=0$ của đầu lượt) / $-\tfrac14$ (dùng $G_1=-\tfrac12$ làm mục tiêu) / $\tfrac32$ (bỏ bước học); lời giải trên mặt trang: $Y=1+\tfrac12\cdot1=\tfrac32$, $V(\mathrm N)=0+\tfrac12\cdot\tfrac32=\tfrac34$ | — |
| 15 | C14 | Bài tập: TD(0) với thứ tự lượt đảo ngược | đề Bài tập 05.3 (chỉ đề) | — |

- **Câu vào:** "Mọi cập nhật phải chờ lượt kết thúc." **Câu ra** (C14): "Hai lượt, đổi thứ tự thì bảng TD đổi."
- **Câu hỏi:** C13, sau ý chính cuối (so sánh).
- **Ví dụ của mạch** (NT23): TD(0) trên lượt 1 với $\alpha=\tfrac12$ từ $V=0$ (C02 bước đầu, C03 thế số, C07 bảng đủ). C05 và C09 là thế số một dòng trên cùng ví dụ.
- **Khái niệm:** mục tiêu bootstrap (gọn, C03–C04, là trường hợp con của mục tiêu cập nhật; Monte Carlo là trường hợp không bootstrap); sai số TD (gọn, C03, C05); độ chệch của mục tiêu (phụ, C09).
- **Ghi chú:** `## 3. Sai phân thời gian TD(0)` (≈ 3 200 từ):
  - đoạn mở (≈ 80: giới hạn bằng số, không nhắc lại thiếu hụt mà kết mục 2 đã nêu, GC-RL-2);
  - `### 3.1 Mục tiêu một bước và bootstrap` (≈ 750): Ví dụ 05.8 (một bước), Định nghĩa 05.16, Ví dụ 05.9 (ví dụ, phi ví dụ $t=3$, $\gamma=0$), Mệnh đề 05.17 có chứng minh (bảng cố định), một câu cho bảng thay đổi trong lượt (Sutton và Barto Bài tập 6.1);
  - `### 3.2 Thuật toán TD(0) và các trường hợp biên` (≈ 650; tên notebook ô 44 dẫn): Thuật toán 05.18, Ví dụ 05.10 (lượt 1, kết quả lượt 2), Nhận xét 05.19 (chuyển vào trạng thái kết thúc dùng $0$, tự chuyển, lượt bị cắt dùng $V(S_{t+1})$, như notebook ô 42);
  - `### 3.3 Cài đặt` (≈ 100 + khối fold `td0_update`, `td0_prediction`, tên khớp notebook);
  - `### 3.4 Độ chệch của mục tiêu TD` (≈ 450; tên notebook ô 53 dẫn): Mệnh đề 05.20 có chứng minh, Ví dụ 05.11 (độ chệch với $V=0$);
  - `### 3.5 Phương sai của mục tiêu` (≈ 400): Định lý 05.21 có chứng minh, Ví dụ 05.12 (bảng phương sai), Nhận xét 05.22;
  - `### 3.6 Hội tụ và chi phí` (≈ 670): Định lý 05.23 (dẫn, ý tưởng xấp xỉ ngẫu nhiên một đoạn, chi tiết ở Đọc thêm), Nhận xét 05.24 (vai trò giả thiết, chi phí, so sánh), một đoạn "Trong thực hành." dẫn notebook mục 8;
  - "Câu hỏi tự kiểm tra" (≈ 100).
- **Lấy từ** bản cũ: §3.1 (783 → 600), §3.2 (1 192 → 700, ví dụ Lunar Lander tự chuyển 05.11, 05.12 cũ còn một câu trong Nhận xét 05.19), §4.1 (549 → bỏ, thay bằng C12), §4.2 (1 216 → 450), §4.3 (1 427 → 450, dãy bảy ô bỏ), §4.4 (1 198 → 670).

### Mạch 4. Cập nhật theo lô (cải tiến 2; mã `L05-D`, 11 trang)

Câu chuyện: chỉ có hai lượt; TD trực tuyến cho bảng khác nhau khi đổi thứ tự lượt; quét lại dữ liệu nhiều lần, cộng dồn gia số với bảng giữ cố định trong một lượt quét; Monte Carlo theo lô dừng ở trung bình mẫu, TD theo lô dừng ở giá trị của mô hình đếm, tức mốc so sánh của mạch 1; trên hai lượt của xe đua, trung bình mẫu gần $v_\pi$ hơn, trên ví dụ A–B thì ngược lại; bước học phải đủ nhỏ.

Trang tiêu đề `L05-D00`, `id="mach-4"`: "4." + h2 "Cập nhật theo lô" + `p.strand-keys strand-keys-list`, bốn cụm:
- lượt quét cộng dồn gia số trên một tập lượt cố định
- nghiệm Monte Carlo theo lô là trung bình mẫu của lợi tức
- nghiệm TD theo lô là giá trị của mô hình đếm từ dữ liệu
- bước học theo lô phải nhỏ so với số mẫu của mỗi trạng thái

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | D00 | (tiêu đề mạch) | như trên | `anchor-chain-l4.svg` |
| 2 | D01 | Hai lượt, hai thứ tự, hai bảng | giới hạn bằng số: TD(0) $\alpha=\tfrac12$, lượt 1 rồi lượt 2 cho $(\tfrac{93}{128};-\tfrac{117}{16})$, lượt 2 rồi lượt 1 cho $(\tfrac{91}{128};-\tfrac{381}{64})$; ý tưởng và một cập nhật: giữ bảng cố định trong một lượt quét, cộng dồn gia số TD tại Mát $2+2+1+2=7$, với $\alpha=\tfrac18$ cho $V(\mathrm M)=\tfrac78$ | `order-two-tables-deck.svg` |
| 3 | D02 | Thuật toán CẬP-NHẬT-THEO-LÔ | Thuật toán 05.25: dòng đổi được tô: vòng lượt quét $k$, `CỘNG-GIA-SỐ(Δ, mẫu)` với mục tiêu Monte Carlo hay TD, ghi $V\leftarrow V+\alpha\Delta$ sau lượt quét, dừng khi $\max_s\alpha\lvert\Delta(s)\rvert\le\eta$ hoặc hết $K$ | — |
| 4 | D03 | Chạy tay hai lượt quét | bảng lượt quét / TD: $V(\mathrm M)$, $V(\mathrm N)$ / Monte Carlo lần ghé đầu: $V(\mathrm M)$, $V(\mathrm N)$; $\alpha=\tfrac18$: $k=1$: $(\tfrac78;-\tfrac{19}8)$ \| $(\tfrac5{32};-\tfrac{21}{16})$; $k=2$: $(\tfrac{59}{64};-\tfrac{487}{128})$ \| $(\tfrac{35}{128};-\tfrac{147}{64})$; hiện dần | — |
| 5 | D04 | Nghiệm Monte Carlo theo lô | Mệnh đề 05.26: điểm dừng là trung bình mẫu, cực tiểu tổng bình phương sai lệch với các lợi tức của dữ liệu; số: lần ghé đầu $(\tfrac58;-\tfrac{21}4)$, mọi lần ghé $(-\tfrac{19}{16};-\tfrac{41}6)$ | — |
| 6 | D05 | Nghiệm TD theo lô: mô hình đếm | Mệnh đề 05.27: điểm dừng thỏa phương trình Bellman của mô hình đếm $\hat p$, $\hat r$ (ước lượng tương đương chắc chắn, định nghĩa gọn); bảng đếm: từ Mát $\hat p(\mathrm M)=\tfrac14$, $\hat p(\mathrm N)=\tfrac34$, $\hat r=\tfrac74$; từ Nóng $\hat p(\mathrm M)=\tfrac13$, $\hat p(\mathrm Q)=\tfrac23$, $\hat r=-\tfrac{19}3$; nghiệm $(-\tfrac{10}{13};-\tfrac{84}{13})$, trùng mốc của mạch 1 | `count-model-deck.svg` (dùng lại, tô số đếm) |
| 7 | D06 | Nghiệm nào gần $v_\pi$ hơn | bảng nghiệm / sai số cực đại so với $(\tfrac{24}{17};-\tfrac{84}{17})$: Monte Carlo lần ghé đầu $0{,}79$, mọi lần ghé $2{,}60$, TD theo lô $2{,}18$; lý do: tần suất đếm $\tfrac34$ so với $\tfrac14$; ví dụ A–B (Sutton và Barto Ví dụ 6.4), một dòng kết quả: $V(\mathrm A)=0$ theo Monte Carlo, $\tfrac34$ theo TD; notebook mục 9.2 (ô gộp, không Markov): $J$ của Monte Carlo theo lô $1\,627$ nhỏ hơn của TD theo lô $1\,836$ | `ab-batch-deck.svg` |
| 8 | D07 | Hội tụ và chi phí của cập nhật theo lô | điều kiện $\alpha\,n(s)\le1$ với $n(s)$ là số mẫu của $s$ trong dữ liệu (Mệnh đề 05.26, 05.27); thế số: TD có $n(\mathrm M)=4$, $\alpha=\tfrac14$ hội tụ, $\alpha=\tfrac12$ phân kỳ; chi phí mỗi lượt quét $O(\lvert\mathcal D\rvert)$ chuyển, bộ nhớ lưu cả $\mathcal D$ (trần 50) | — |
| 9 | D08 | Câu hỏi: bước học theo lô | "TD theo lô trên hai lượt với $\alpha=\tfrac12$: bảng làm gì?" phương án: hội tụ về $(-\tfrac{10}{13};-\tfrac{84}{13})$ nhanh hơn / phân kỳ / hội tụ về trung bình mẫu / dao động quanh nghiệm; hiểu lầm "bước lớn hội tụ nhanh hơn"; lời giải trên mặt trang: phân kỳ, vì $\alpha\,n(\mathrm M)=2>1$ | — |
| 10 | D09 | Bài tập tổng hợp: thêm lượt thứ ba | đề Bài tập 05.6: thêm lượt 3 vào dữ liệu; tính Monte Carlo lần ghé đầu và TD theo lô; so với $v_\pi$ | — |
| 11 | D10 | Bài tập tổng hợp: thêm lượt thứ ba, lời giải | "Lời giải:" hiện dần: lợi tức lượt 3 $2,0,-4,-10$; Monte Carlo lần ghé đầu $(\tfrac{13}{12};-\tfrac{29}6)$, sai số cực đại $0{,}33$; mô hình đếm từ Mát $\tfrac13$, $\tfrac23$, $\hat r=\tfrac{11}6$; từ Nóng $\tfrac15$, $\tfrac15$, $\tfrac35$, $\hat r=-\tfrac{28}5$; TD theo lô $(-\tfrac{13}{43};-\tfrac{269}{43})$, sai số $1{,}71$; kết luận: tần suất đếm Mát → Nóng $\tfrac23$ còn xa $\tfrac14$ | — |

- **Câu vào:** "Hai lượt, đổi thứ tự thì bảng TD đổi." **Câu ra** (D10): "Ba phương pháp, một quy tắc cập nhật, hai loại mục tiêu."
- **Câu hỏi:** D08, sau ý chính cuối (hội tụ, chi phí). Bài "Bài tập: …" của mạch là bài tổng hợp D09–D10 (lời giải trên mặt trang, cuối mạch nội dung cuối; `luat-co-dinh.md`); Bài tập 05.5 (lượt quét theo lô) xếp ở trang "Bài tập về nhà" (mục 8, rủi ro 16).
- **Ví dụ của mạch** (NT23): hai lượt quét trên lượt 1, lượt 2 (D01 bước đầu, D03 bảng, D04–D05 điểm dừng). A–B chỉ là một dòng kết quả và hình (`luat-co-dinh.md`: ví dụ phụ dạng hình kết quả).
- **Khái niệm:** ước lượng tương đương chắc chắn (gọn, D05; ví dụ: mô hình đếm của hai lượt; phi ví dụ: trung bình mẫu của Monte Carlo không lập mô hình nào); lượt quét dữ liệu (phụ).
- **Ghi chú:** `## 4. Cập nhật theo lô` (≈ 1 500 từ): đoạn mở (≈ 60); `### 4.1 Quét lại một tập lượt cố định` (≈ 450: Ví dụ 05.13 thứ tự lượt, Thuật toán 05.25, Ví dụ 05.14 hai lượt quét); `### 4.2 Hai nghiệm theo lô` (≈ 650: Mệnh đề 05.26, 05.27 có chứng minh gọn, Ví dụ 05.15 ba nghiệm và sai số, Ví dụ 05.16 A–B một đoạn); `### 4.3 Điều kiện bước học và chi phí` (≈ 240: Nhận xét 05.28); "Câu hỏi tự kiểm tra" (≈ 100).
- **Lấy từ** bản cũ: §5.1 (278 → 120), §5.2 (451 → 330), §5.3 (1 386 → 890).

### Mạch 5. Tổng kết (mã `L05-E`, 8 trang)

Trang tiêu đề `L05-E00`, `id="mach-5"`: "5." + h2 "Tổng kết" + `p.strand-keys strand-keys-list`, ba cụm:
- một quy tắc cập nhật với hai loại mục tiêu: lợi tức và mục tiêu bootstrap
- độ chệch, phương sai và điều kiện hội tụ của từng mục tiêu
- hai nghiệm theo lô: trung bình mẫu và giá trị của mô hình đếm

Không khái niệm mới (TB32, NT15); fragment được dùng (NT-RL-15(c)).

| # | Mã | Tiêu đề | Nội dung chính |
|---|---|---|---|
| 1 | E00 | (tiêu đề mạch) | sơ đồ neo đủ bốn khối, mỗi khối một dòng giới hạn |
| 2 | E01 | Kết quả chính | bảng `Kết quả \| Giả thiết không được bỏ \| Công thức hoặc thuật toán`: Mệnh đề 05.4, Mệnh đề 05.6, Định lý 05.12, Mệnh đề 05.17, Mệnh đề 05.20, Định lý 05.21, Định lý 05.23, Mệnh đề 05.26–05.27 |
| 3 | E02 | Ba phương pháp | bảng `Phương pháp \| Quy tắc cập nhật \| Dữ liệu dùng \| Điều kiện dừng \| Giới hạn`: Monte Carlo lần ghé đầu, TD(0), cập nhật theo lô (Monte Carlo, TD) |
| 4 | E03 | Điều kiện hội tụ | bảng `Phương pháp \| Giả thiết không được bỏ \| Kết luận` |
| 5 | E04 | Vấn đề trung tâm | câu trả lời có điều kiện cho cả bài; nguồn ở ghi chú diễn giả |
| 6 | E05 | Câu hỏi tự kiểm tra | "Câu hỏi: trả lời và nêu kết quả đã dùng." + 3 câu ngắn (khái niệm và vận dụng) |
| 7 | E06 | Bài tập về nhà | bảng `Mục \| Bài tập` theo mạch cấp kiến thức cuối (mục 7); dòng "Ghi chú bài giảng · Bài tập" |
| 8 | E07 | Tài liệu tham khảo | Sutton và Barto §5.1, §6.1–6.3, §16.1, §16.6; Szepesvári (2010) §3.1.1–3.1.2 (tr. 18–23); Silver và cộng sự (2016); Tesauro (1995); deck nguồn; một dòng nối Bài 06: cải thiện chính sách khi không có mô hình cần giá trị hành động |

- **Ghi chú:** `## Tình huống áp dụng và ứng dụng` (≈ 800), `## Tóm tắt chương` (≈ 450), `## Bài tập củng cố` (≈ 850), mục 4.

### Tổng số trang và thời gian

| Mạch | Trang | Phút (dự kiến) |
|---|---:|---:|
| 1. Mở đầu | 9 | 13 |
| 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên | 16 | 34 |
| 3. Sai phân thời gian TD(0) | 15 | 34 |
| 4. Cập nhật theo lô | 11 | 25 |
| 5. Tổng kết | 8 | 14 |
| **Tổng** | **59** | **120** |

59 ≤ 70 ≤ 72. Bài ít nội dung hơn Bài 04, nên không thêm trang để đạt trần (NT-RL-15(a)). Dự phòng tới 66 trang cho tách trang vượt mật độ ở G4–G5.

### Bảng khái niệm (GC-RL-23, NT-RL-19; storyboard chép và điền đủ cột)

| Khái niệm | Tầng | Trang | Ví dụ | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Liên hệ thực tế (nguồn) |
|---|---|---|---|---|---|---|
| lần ghé; lần ghé đầu tiên, mọi lần ghé | đầy đủ | B02–B04, B14 | lượt 1: Mát ở $t=0,2$; lượt 2: Mát ở $t=0,1$ qua tự chuyển | $t=2$ của lượt 1 không là lần ghé đầu tiên (Mát đã ghé ở $t=0$) | lần ghé đầu là trường hợp riêng của lần ghé; với lượt ghé $s$ một lần, hai quy tắc trùng nhau | AlphaGo lấy một thế cờ mỗi ván để các mẫu độc lập (Sutton và Barto tr. in 446) |
| mục tiêu cập nhật (và quy tắc cập nhật) | đầy đủ | B05–B08, C03 | $G_0=\tfrac74$ tại Mát; $G_2=-3$ theo mọi lần ghé | $R_1=2$ (kỳ vọng $\tfrac32\ne\tfrac{24}{17}$: bỏ phần thưởng sau) | tổng quát của cả ba phương pháp; Monte Carlo: không bootstrap; TD: bootstrap | mạng giá trị AlphaGo hồi quy về kết quả ván (mục tiêu Monte Carlo); TD-Gammon dùng mục tiêu TD |
| bước học | gọn | B06–B07, C11, D07 | $\alpha_n=1/n$ cho $\tfrac58$; $\alpha=\tfrac12$ cho $\tfrac3{16}$ | — (gọn: phi ví dụ một dòng: $\alpha_n=1/n^2$ vi phạm $\sum\alpha_n=\infty$, dừng ở giữa đường) | trung bình mẫu là trường hợp $\alpha_n=1/n$ | tùy chọn |
| mục tiêu bootstrap | gọn | C03–C04 | $t=1$ lượt 1 đọc $V(\mathrm M)=1$ | $t=3$: chuyển vào trạng thái kết thúc, mục tiêu $-10$ không đọc ước lượng | trường hợp con của mục tiêu cập nhật; $\gamma=0$ hay $S_{t+1}$ kết thúc: trùng mục tiêu Monte Carlo | TD-Gammon (Tesauro 1995) |
| sai số TD | gọn | C03, C05 | $\delta_0=2$ ở chuyển đầu | — | tổng chiết khấu bằng sai số Monte Carlo (Mệnh đề 05.17); kỳ vọng bằng phần dư Bellman tại $s$ | tùy chọn |
| ước lượng tương đương chắc chắn | gọn | D05 | mô hình đếm của hai lượt | trung bình mẫu Monte Carlo không lập mô hình | nghiệm TD theo lô; mốc của mạch 1 | tùy chọn |
| ước lượng không chệch, hội tụ hầu chắc chắn; độ chệch của mục tiêu; lượt quét dữ liệu | phụ | B12, C09, D02 | một ví dụ tại chỗ | — | — | — |
| lượt, lợi tức, mẫu chuyển, lượt bị cắt ngắn | nhắc lại (Định nghĩa 01.7, 01.8, 02.1, 02.3) | A02, B01 | — | — | — | — |

## 3. Ví dụ chung: xe đua dưới chính sách chọn đều (Bài 02–04; CS188, Klein và Abbeel)

KN đã chọn: **xe đua** làm ví dụ chung xuyên bài (TB25), một cách tham số hóa: dữ liệu của Ví dụ 03.1 và 04.1, $\gamma=\tfrac12$, chính sách cần đánh giá $\pi_{\mathrm{deu}}$ (chậm hay nhanh, mỗi hành động $\tfrac12$, ở cả Mát và Nóng). Lý do:
- nghiệm đúng $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$ đã có ở Bài 03 (giải hệ) và Bài 04 (Bài tập 04.1), nên mọi ước lượng so được với nghiệm đúng;
- lượt kết thúc với xác suất 1 (từ Nóng, mỗi bước có xác suất $\tfrac12$ vào Quá nhiệt; từ Mát, $\tfrac14$ sang Nóng), trung bình 8 bước từ Mát, 4 bước từ Nóng; mọi lượt từ Mát ghé cả Mát và Nóng (G1b 9.2);
- Mát có tự chuyển (chậm, hay nhanh rồi ở lại), nên lần ghé đầu tiên khác mọi lần ghé ngay trên lượt ngắn;
- lượt 1 là quỹ đạo của Ví dụ 02.2, lợi tức đã tính ngược ở Ví dụ 02.7, nên Bài 05 dùng lại dữ liệu sinh viên đã có;
- $\pi_1$ của cùng xe đua cho phi ví dụ có số: lượt không kết thúc, Monte Carlo không có mẫu, TD vẫn cập nhật.

Ví dụ phụ (chỉ một dòng kết quả và một hình, `luat-co-dinh.md`): A–B tám lượt (Sutton và Barto 2018, Ví dụ 6.4, tr. in 127), vì notebook mục 9.1 kiểm lại nó và vì nó cho thấy trường hợp TD theo lô gần giá trị hợp lý hơn. Ghi nguồn theo GC25. Bỏ tàu đổ bộ thu nhỏ và dãy bảy ô của bản cũ (mục 4).

**Dữ liệu** (Ví dụ 03.1; xác suất chỉ dùng để tính nghiệm đúng, tác tử không đọc):

| $(s,a)$ | Kết quả | $r$ | $p$ |
|---|---|---:|---:|
| (Mát, chậm) | Mát | $1$ | $1$ |
| (Mát, nhanh) | Mát / Nóng | $2$ | $\tfrac12$ / $\tfrac12$ |
| (Nóng, chậm) | Mát / Nóng | $1$ | $\tfrac12$ / $\tfrac12$ |
| (Nóng, nhanh) | Quá nhiệt (kết thúc) | $-10$ | $1$ |

Dưới $\pi_{\mathrm{deu}}$: $P_\pi=\begin{pmatrix}\tfrac34&\tfrac14\\ \tfrac14&\tfrac14\end{pmatrix}$ (hàng Nóng thiếu $\tfrac12$, xác suất vào Quá nhiệt), $r_\pi=(\tfrac32;-\tfrac92)$.

**Các lượt** (mọi lượt bắt đầu ở Mát, như quy ước của Bài 02):

| Lượt | Dãy (trạng thái, hành động, phần thưởng) | Xác suất dưới $\pi_{\mathrm{deu}}$ | $G_0,G_1,\dots$ |
|---|---|---:|---|
| lượt 1 (Ví dụ 02.2) | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $\tfrac1{128}$ | $\tfrac74,-\tfrac12,-3,-10$ |
| lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $\tfrac1{16}$ | $-\tfrac12,-3,-10$ |
| lượt 3 (bài tổng hợp) | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $\tfrac1{128}$ | $2,0,-4,-10$ |

Các lượt được chọn tay trong số lượt ngắn có thể xảy ra (G1b 9.4: lượt sinh ngẫu nhiên dài trung bình 8 bước, mẫu số $2^k$ lớn). Ghi chú nói rõ "hai lượt quan sát được", không nói chúng là mẫu điển hình; cả hai kết thúc sớm bằng $-10$, nên mọi ước lượng từ chúng đều thấp hơn nghiệm đúng (mục 8, rủi ro 2).

**Bảng số** (phân số đúng; $\gamma=\tfrac12$; "G1b" = `phan-tich-nguon.md` mục 9; còn lại = `scratchpad/lec05/g1a/`):

| Đối tượng | Số | Dùng ở |
|---|---|---|
| nghiệm đúng | $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})\approx(1{,}412;-4{,}941)$; $v_{\pi_1}=(\tfrac72;\tfrac52)$; $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$ | A06, B01, C01, D06 |
| độ dài lượt từ Mát | trung bình 8 (từ Nóng 4); $\Pr(T=1)=0$, $\Pr(T=2)=\Pr(T=3)=\tfrac18$, $\Pr(T=4)=\tfrac7{64}$, $\Pr(T=5)=\tfrac3{32}$; $\Pr(T>20)\approx0{,}051$; trung vị 6, độ lệch chuẩn $6{,}32$ (G1b) | B13, hình `episode-length-deck.svg` |
| mốc: mô hình đếm từ lượt 1, 2 | từ Mát 4 chuyển: 1 ở lại Mát ($r=1$), 3 sang Nóng ($r=2$): $\hat p=(\tfrac14;\tfrac34)$, $\hat r(\mathrm M)=\tfrac74$; từ Nóng 3 chuyển: 1 về Mát ($r=1$), 2 vào Quá nhiệt ($r=-10$): $\hat p=(\tfrac13;0;\tfrac23)$, $\hat r(\mathrm N)=-\tfrac{19}3$; giải hệ: $(-\tfrac{10}{13};-\tfrac{84}{13})\approx(-0{,}769;-6{,}462)$ | A07, D05 |
| lần ghé | lượt 1: Mát $t=0,2$, Nóng $t=1,3$; lượt 2: Mát $t=0,1$, Nóng $t=2$ | B02, B03 |
| Monte Carlo lần ghé đầu, $\alpha_n=1/n$ | lượt 1: $V(\mathrm M)=\tfrac74$, $V(\mathrm N)=-\tfrac12$; lượt 2: $V(\mathrm M)=\tfrac58$, $V(\mathrm N)=-\tfrac{21}4$; sai số cực đại $0{,}787$ | B05, B06, B10 |
| Monte Carlo mọi lần ghé | mẫu Mát $\tfrac74,-3,-\tfrac12,-3$; Nóng $-\tfrac12,-10,-10$; $V=(-\tfrac{19}{16};-\tfrac{41}6)$; sai số $2{,}599$ | B08, D04 |
| Monte Carlo lần ghé đầu, $\alpha=\tfrac12$ | lượt 1: $V(\mathrm M)=\tfrac78$, $V(\mathrm N)=-\tfrac14$; lượt 2: $V(\mathrm M)=\tfrac3{16}$, $V(\mathrm N)=-\tfrac{41}8$ | B07 |
| phi ví dụ mục tiêu | $\mathbb E[R_1\mid S_0=\mathrm M]=r_\pi(\mathrm M)=\tfrac32\ne\tfrac{24}{17}$ | B08 |
| phương sai | $\operatorname{Var}(G_t\mid\mathrm M)=\tfrac{108824}{28033}\approx3{,}882$, $\operatorname{Var}(G_t\mid\mathrm N)=\tfrac{810208}{28033}\approx28{,}902$; mục tiêu một bước lý tưởng $Y^*=R_{t+1}+\gamma v_\pi(S_{t+1})$: $\operatorname{Var}(Y^*\mid\mathrm M)=\tfrac{779}{578}\approx1{,}348$ (ba giá trị $\tfrac{29}{17},\tfrac{46}{17},-\tfrac8{17}$ với xác suất $\tfrac12,\tfrac14,\tfrac14$), $\operatorname{Var}(Y^*\mid\mathrm N)=\tfrac{913}{34}\approx26{,}853$; $\sigma(\mathrm M)\approx1{,}970$; độ lệch chuẩn ≤ $0{,}1$ cần $n\ge389$ lượt | B12, C10, Bài tập 05.4 |
| TD(0) trên lượt 1, $\alpha=\tfrac12$, $V_0=0$ | $t=0$ M→N, $r=2$: $Y=2$, $\delta=2$, $V(\mathrm M)=1$; $t=1$ N→M, $r=1$: $Y=\tfrac32$, $\delta=\tfrac32$, $V(\mathrm N)=\tfrac34$; $t=2$ M→N, $r=2$: $Y=\tfrac{19}8$, $\delta=\tfrac{11}8$, $V(\mathrm M)=\tfrac{27}{16}$; $t=3$ N→Q, $r=-10$: $Y=-10$, $\delta=-\tfrac{43}4$, $V(\mathrm N)=-\tfrac{37}8$ | C02, C03, C07, C13 |
| TD(0) tiếp lượt 2 | $t=0$ M→M, $r=1$: $Y=\tfrac{59}{32}$, $\delta=\tfrac5{32}$, $V(\mathrm M)=\tfrac{113}{64}$; $t=1$ M→N: $Y=-\tfrac5{16}$, $\delta=-\tfrac{133}{64}$, $V(\mathrm M)=\tfrac{93}{128}$; $t=2$ N→Q: $Y=-10$, $\delta=-\tfrac{43}8$, $V(\mathrm N)=-\tfrac{117}{16}$; bảng $(\tfrac{93}{128};-\tfrac{117}{16})\approx(0{,}727;-7{,}313)$, sai số $2{,}371$ | C07 (dòng kết quả), D01 |
| TD(0), lượt 2 rồi lượt 1 | $(\tfrac{91}{128};-\tfrac{381}{64})$ | D01, Bài tập 05.3 |
| sai số TD với bảng cố định $V=(1;-5)$ trên lượt 1 | $\delta=(-\tfrac32,\tfrac{13}2,-\tfrac32,-5)$; $\sum_k\gamma^k\delta_k=\tfrac34=G_0-V(\mathrm M)$ | C05 |
| cùng phép kiểm với $V=v_\pi$ | lượt 1: $\delta=(-\tfrac{32}{17},\tfrac{113}{17},-\tfrac{32}{17},-\tfrac{86}{17})$, tổng $\tfrac{23}{68}$; lượt 2: $\delta=(\tfrac5{17},-\tfrac{32}{17},-\tfrac{86}{17})$, tổng $-\tfrac{65}{34}$ | ghi chú §3.1, Bài tập 05.3 |
| độ chệch mục tiêu TD | $\mathbb E[Y\mid S_t=s]=(T_\pi V)(s)$; với $V=0$: $(\tfrac32;-\tfrac92)$, độ chệch $(\tfrac3{34};\tfrac{15}{34})$; với $V=(\tfrac{93}{128};-\tfrac{117}{16})$: $(T_\pi V)=(\tfrac{879}{1024};-\tfrac{5451}{1024})$ | C09, Bài tập 05.4 |
| theo lô, $\alpha=\tfrac18$, $V_0=0$ | TD: gia số lượt quét 1 tại Mát $2+2+1+2=7$, tại Nóng $1-10-10=-19$; $k=1$: $(\tfrac78;-\tfrac{19}8)$; $k=2$: $(\tfrac{59}{64};-\tfrac{487}{128})$; giới hạn $(-\tfrac{10}{13};-\tfrac{84}{13})$. Monte Carlo lần ghé đầu: $k=1$: $(\tfrac5{32};-\tfrac{21}{16})$; $k=2$: $(\tfrac{35}{128};-\tfrac{147}{64})$; giới hạn $(\tfrac58;-\tfrac{21}4)$. Monte Carlo mọi lần ghé: $k=1$: $(-\tfrac{19}{32};-\tfrac{41}{16})$, giới hạn $(-\tfrac{19}{16};-\tfrac{41}6)$ | D01, D03, D04, D05 |
| điều kiện bước học theo lô | $n(\mathrm M)=4$, $n(\mathrm N)=3$ chuyển; TD theo lô $\alpha=\tfrac14$: hội tụ về $(-\tfrac{10}{13};-\tfrac{84}{13})$; $\alpha=\tfrac12$: phân kỳ (sau 50 lượt quét $\approx(-188;75)$) | D07, D08 |
| sai số cực đại so với $v_\pi$ (hai lượt) | Monte Carlo lần ghé đầu $0{,}787$ (Mát $0{,}787$, Nóng $0{,}309$); mọi lần ghé $2{,}599$; TD trực tuyến $2{,}371$; TD theo lô $2{,}181$ (Mát $2{,}181$, Nóng $1{,}520$) | D06 |
| bài tổng hợp: thêm lượt 3 | Monte Carlo lần ghé đầu $(\tfrac{13}{12};-\tfrac{29}6)$, sai số $0{,}328$; mọi lần ghé $(-\tfrac{11}{24};-\tfrac{69}{10})$; mô hình đếm: từ Mát $\hat p=(\tfrac13;\tfrac23)$, $\hat r=\tfrac{11}6$; từ Nóng $\hat p=(\tfrac15;\tfrac15;\tfrac35)$, $\hat r=-\tfrac{28}5$; TD theo lô $(-\tfrac{13}{43};-\tfrac{269}{43})\approx(-0{,}302;-6{,}256)$, sai số $1{,}714$; TD(0) trực tuyến $\alpha=\tfrac12$ qua ba lượt $(-\tfrac{57}{1024};-\tfrac{959}{128})$ | D09, D10, Bài tập 05.6 |
| A–B (Sutton và Barto Ví dụ 6.4) | Monte Carlo theo lô $V(\mathrm A)=0$, $V(\mathrm B)=\tfrac34$; TD theo lô $V(\mathrm A)=V(\mathrm B)=\tfrac34$ ($\gamma=1$); notebook 9.1 in lại cùng số | D06, ghi chú §4.2 |
| bộ thay thế của G1b 9.5 | B1–B3 (hai lượt bắt đầu ở Nóng) cho MC $(-3;-7)$, TD $(-\tfrac32;-7)$; C1 một lượt; không dùng, vì lệch quy ước "bắt đầu ở Mát" hoặc thêm lượt ngoài ví dụ (mục 8, rủi ro 3) | — |
| mô phỏng (G1b) | 10 000 lượt, Monte Carlo lần ghé đầu $(1{,}431;-4{,}891)$; TD(0) $\alpha=0{,}1$ sau 1 000 lượt $(1{,}63;-2{,}70)$, sau 10 000 lượt $(1{,}45;-5{,}29)$ | chỉ ghi chú diễn giả hay một câu ghi chú, kèm "mô phỏng của học phần, hạt giống …" (mục 8, rủi ro 4) |

**Notebook Lunar Lander** (số đã nhúng; vai b đối chiếu lại ở `phan-tich-nguon.md` mục 8): 9 216 ô, 1 935 ô được ghé; tập huấn luyện 2 000 lượt, 546 869 chuyển, 42 lượt bị cắt ngắn; tỉ lệ tự chuyển $0{,}70$; $J$ của Monte Carlo theo lô $1\,627$, TD theo lô $1\,836$, TD(0) $\alpha=0{,}5$ $2\,101$; ô 3426 ghé 48 lần trong một lượt, lần ghé đầu cho $G_{166}=55{,}22$, mọi lần ghé trung bình $67{,}09$.

**Ký hiệu và màu** (NT32, một đại lượng một màu trong cả deck, không chỉ dựa vào màu; giữ như Bài 03–04 cho phần chung): `\tA` phần thưởng $r$, $R_{t+1}$; `\tB` hệ số chiết khấu $\gamma$; `\tC` mục tiêu cập nhật $Y$ (Bài 03–04 dùng `\tC` cho chính sách; Bài 05 không có công thức chứa $\pi$ cạnh $Y$; mục 8, rủi ro 9); `\tD` giá trị ($V$, $v_\pi$). Bước học $\alpha$ và sai số TD $\delta$ không tô màu riêng, đánh dấu bằng `\underbrace`.

**Tên hàm** (ghi chú, deck, notebook): `SINH-LƯỢT`, `TÍNH-LỢI-TỨC` ↔ `compute_returns`; `CẬP-NHẬT-TRUNG-BÌNH`, `MC-LẦN-GHÉ-ĐẦU` ↔ `mc_prediction` (tham số chọn lần ghé); `CẬP-NHẬT-TD` ↔ `td0_update`; `TD(0)` ↔ `td0_prediction`; `CẬP-NHẬT-THEO-LÔ` ↔ `batch_sweep`, `batch_td`.

## 4. Kế hoạch cắt chữ (GC-RL-4, GC30)

Số đo bản hiện tại (`count_note_words.py 05`): raw 26 424, **prose 21 227**, toàn bộ ở phần chính (main 21 227, Đọc thêm 0, mã 0); cờ "GC-RL-4 main > 16000". Đo theo mục bằng `scratchpad/lec05/g1a/sec_count.py`. **Đích: phần chính ≈ 12 300 prose (khoảng 9 500–13 000, trần 16 000); Đọc thêm ≈ 2 400 (≤ 4 000); mã không tính.** Mỗi tiểu mục giữ trong ngân sách + 10%; người viết đo sau mỗi đợt 150 dòng bằng `tools/docs/note_checks.py` và `count_note_words.py`.

| Mục mới | Lấy từ mục cũ (prose cũ) | Từ đích | Việc |
|---|---|---:|---|
| Đoạn dẫn, Mục tiêu, Tiên quyết, Bảng ký hiệu | đầu 143, Mục tiêu 281, Tiên quyết 453, Bảng ký hiệu 626 | 900 | viết lại; tiên quyết nhắc Định nghĩa 01.7, 01.15, 02.1, 02.3, 02.9, 02.14, Mệnh đề 02.10, Bổ đề 03.2, Định lý 03.5, Định nghĩa 04.1, Thuật toán 04.8, công cụ xác suất (luật kỳ vọng lặp, luật phương sai toàn phần, luật mạnh số lớn), kết thúc bằng "**Câu hỏi ôn nhanh.**"; bỏ "chính sách Markov dừng" (dùng "chính sách trên trạng thái", Nhận xét 02.12); bảng ký hiệu ≤ 15 dòng, bỏ các dòng tên ô của ví dụ cũ và tám quy ước đọc (giữ ≤ 3) |
| §1 Dự đoán khi không có mô hình | §1 mở 417, §1.1 895, §1.2 159 | 1 100 | viết mới quanh xe đua; mốc đếm tần suất; §1.3 ứng dụng có nguồn |
| §2 Dự đoán bằng Monte Carlo lần ghé đầu tiên | §2 mở 61, §2.1 1 036, §2.2 1 026, §2.3 780, §2.4 621, §2.5 661, §2.6 1 701 | 3 300 | bỏ Định nghĩa 05.3, Mệnh đề 05.4 cũ (trùng Định nghĩa 01.7, 01.8, 02.9, Mệnh đề 01.9, 02.10); Bổ đề 05.5 cũ sang Đọc thêm ($\gamma=1$); Nhận xét 05.12 (hai trục) gộp vào Nhận xét 05.14; chứng minh Định lý 05.17 cũ sang Đọc thêm; mọi ví dụ đổi sang xe đua |
| §3 Sai phân thời gian TD(0) | §3 mở 71, §3.1 783, §3.2 1 192, §4 mở 71, §4.1 549, §4.2 1 216, §4.3 1 427, §4.4 1 198 | 3 200 | §4.1 cũ (hai bảng, giá trị chuẩn) bỏ: số so sánh nằm ở C12 và Ví dụ 05.15; §4.2 gộp Định nghĩa 05.24, Mệnh đề 05.25, Hệ quả 05.26, Mệnh đề 05.27 cũ thành Mệnh đề 05.20; §4.3 bỏ dãy bảy ô, giữ Định lý 05.28 cũ với số xe đua; §4.4: ý tưởng xấp xỉ ngẫu nhiên và trường hợp $\gamma=1$ sang Đọc thêm; Ví dụ 05.11, 05.12 cũ (Lunar Lander tự chuyển) còn một câu ở Nhận xét 05.19 và ở Tình huống 05.1 |
| §4 Cập nhật theo lô | §5 mở 103, §5.1 278, §5.2 451, §5.3 1 386 | 1 500 | ví dụ chạy tay đổi sang hai lượt xe đua; A–B còn một đoạn (Ví dụ 05.16); chứng minh dài của Mệnh đề 05.34 cũ (điều kiện bước học) rút còn phần đủ cho $\alpha\,n(s)\le1$, phần còn lại sang Đọc thêm |
| Tình huống áp dụng và ứng dụng | 1 372 | 800 | Tình huống 05.1 (Lunar Lander, bộ điều khiển heuristic, notebook, một lần chạy đã nhúng); Tình huống 05.2 (coi điểm cắt là trạng thái kết thúc: giả thiết bị vi phạm có thật, 42 lượt bị cắt) |
| Tóm tắt chương | 907 | 450 | 5–8 gạch có công thức và số hiệu (GC-RL-3), rồi "**Câu hỏi ôn cuối chương.**"; bỏ đoạn liên hệ bài sau, giữ một câu nối ra (Bài 06 cần $q$) |
| Bài tập củng cố | 969 | 850 | sáu bài mới trên xe đua (mục 7) |
| Hướng dẫn đọc thêm và tài liệu tham khảo | 69 + 325 | 300 | giữ nguồn có tệp; Bertsekas và Tsitsiklis (1996) không có tệp: chỉ dẫn qua Szepesvári (2010) hay ghi không số trang (`phan-tich-nguon.md` 3, 6.2) |
| **Phần chính** | **21 227** | **≈ 12 400** | |

**Cắt hẳn** (không chuyển sang Đọc thêm):
- ví dụ tàu đổ bộ thu nhỏ trên dãy bốn ô và mọi ví dụ, bài tập trên nó (Ví dụ 05.1–05.3, 05.5–05.10, 05.13–05.16 cũ; Bài tập 05.1–05.10, 05.13, 05.16 cũ);
- dãy bảy ô (Ví dụ 05.17, 05.18 cũ) và Bài tập 05.10 cũ;
- phần trùng Bài 01–04: Định nghĩa 05.3, Mệnh đề 05.4 cũ (lượt, lợi tức, truy hồi), đoạn tiên quyết dài về $T_\pi$ (giữ một câu và số hiệu);
- nhãn "Điều kiện áp dụng." (GC-RL-7 cấm; có ở Định lý 05.16, 05.17, 05.30 cũ) và nhãn "**Bước k**" trong chứng minh (GC-RL-20); chứng minh viết thành đoạn có câu mở nêu ý;
- câu "TD nhạy với giá trị khởi tạo hơn Monte Carlo (bài giảng gốc)" không có căn cứ ngoài deck nguồn tr. 28 (`phan-tich-nguon.md` 6.1): còn ý có chứng minh (giá trị khởi tạo đi vào mục tiêu của trạng thái đứng trước, C08), không còn so sánh chung.

**Đọc thêm** (`<!-- note-collapsed -->` + `## Đọc thêm: Hội tụ, trường hợp không chiết khấu và TD nhiều bước`, ≈ 2 400 từ):

| Tiểu mục | Nội dung | Từ |
|---|---|---:|
| Chứng minh Định lý 05.13 | Monte Carlo mọi lần ghé hội tụ: tỉ số hai tổng theo lượt, luật mạnh số lớn theo lượt (lấy từ chứng minh Định lý 05.17 cũ) | 550 |
| Trường hợp không chiết khấu | $\gamma=1$ khi lượt kết thúc với xác suất 1: đuôi hình học của $T$ (Bổ đề 05.29, Bổ đề 05.5 cũ), mômen hữu hạn của lợi tức; trên xe đua $\gamma=1$ cho $v_{\pi_{\mathrm{deu}}}=(0;-6)$ (G1b 9.1) | 450 |
| Ý tưởng xấp xỉ ngẫu nhiên cho TD(0) | cập nhật = $(T_\pi V)(s)-V(s)$ cộng nhiễu kỳ vọng $0$; phần tất định co, Robbins–Monro tắt nhiễu; lịch $ct^{-\eta}$ với $\tfrac12<\eta\le1$; bước hằng hội tụ theo phân phối với phương sai tỉ lệ $\alpha$ (Szepesvári 2010, §3.1.1, tr. 19–20) | 600 |
| Điều kiện bước học của cập nhật theo lô | lượt quét là ánh xạ co khi $0<\alpha\,n(s)\le1$; phân kỳ khi $\alpha$ lớn (xe đua $\alpha=\tfrac12$); phần còn lại của chứng minh Mệnh đề 05.33, 05.34 cũ | 400 |
| TD $n$ bước | mục tiêu $G_{t:t+n}$ nối Monte Carlo ($n\ge T-t$) và TD(0) ($n=1$); notebook mục 12 có `n_step_td_prediction`; Sutton và Barto chương 7 | 400 |

## 5. Bảng thuật ngữ Việt–Anh (VP-RL-11: tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu)

| Tiếng Việt | Tiếng Anh | Lần đầu | Ghi chú |
|---|---|---|---|
| dự đoán (đánh giá chính sách) | prediction (policy evaluation) | đoạn dẫn, A07 | Nhận xét 02.17 |
| phi mô hình | model-free | đoạn dẫn, A01 | Định nghĩa 01.15 |
| dự đoán phi mô hình | model-free prediction | Định nghĩa 05.1 | |
| lượt; lượt bị cắt ngắn | episode; truncated episode | Kiến thức tiên quyết | Định nghĩa 01.7, 02.3 |
| mẫu chuyển | transition sample | Kiến thức tiên quyết | Định nghĩa 02.1 |
| mô hình đếm; ước lượng tương đương chắc chắn | count-based (maximum-likelihood) model; certainty-equivalence estimate | Nhận xét 05.2; Mệnh đề 05.27 | Sutton và Barto §6.3 |
| lần ghé; lần ghé đầu tiên; mọi lần ghé | visit; first visit; every visit | Định nghĩa 05.3 | |
| Monte Carlo lần ghé đầu tiên; Monte Carlo mọi lần ghé | first-visit Monte Carlo; every-visit Monte Carlo | Thuật toán 05.9 | giữ "Monte Carlo" (tên riêng, VP-RL-11) |
| ước lượng Monte Carlo; trung bình mẫu | Monte Carlo estimate; sample average | Định nghĩa 05.5 | |
| trung bình gia tăng (dạng tăng dần) | incremental mean | Mệnh đề 05.6 | bản giao việc gọi "dạng tăng dần"; ghi chú dùng "trung bình gia tăng", deck dùng "dạng tăng dần" ở mục tiêu học tập; một dòng tương ứng |
| mục tiêu cập nhật | update target | Định nghĩa 05.7 | |
| bước học | step size (learning rate) | Định nghĩa 05.7 | ký hiệu $\alpha$, $\alpha_n(s)$ |
| quy tắc cập nhật | update rule | Định nghĩa 05.7 | |
| ước lượng không chệch; độ chệch | unbiased estimator; bias | Định nghĩa 05.11; Mệnh đề 05.20 | |
| phương sai | variance | Định lý 05.12 | |
| hội tụ hầu chắc chắn | almost-sure convergence | Định nghĩa 05.11 | |
| luật mạnh số lớn | strong law of large numbers | Kiến thức tiên quyết | |
| luật phương sai toàn phần | law of total variance | Kiến thức tiên quyết | |
| sai phân thời gian | temporal difference (TD) | đoạn dẫn, A03 | giữ "TD" (VP-RL-11) |
| TD(0), TD một bước | TD(0), one-step TD | Định nghĩa 05.16 | |
| mục tiêu TD; sai số TD | TD target; TD error | Định nghĩa 05.16 | $Y_t$, $\delta_t$ như notebook |
| bootstrap; mục tiêu bootstrap | bootstrapping | Định nghĩa 05.16 | giữ "bootstrap" (VP-RL-3, VP-RL-11) |
| mục tiêu một bước lý tưởng | ideal one-step target | Định lý 05.21 | thuật ngữ của học phần, $Y^*=R_{t+1}+\gamma v_\pi(S_{t+1})$ |
| cập nhật mẫu; cập nhật kỳ vọng | sample update; expected update | §3.1 | Sutton và Barto §6.1, tr. in 121 |
| điều kiện Robbins–Monro | Robbins–Monro conditions | Định lý 05.23 | |
| xấp xỉ ngẫu nhiên | stochastic approximation | §3.6, Đọc thêm | |
| tự chuyển | self-transition | Nhận xét 05.19 | |
| cập nhật theo lô | batch updating | Thuật toán 05.25 | |
| lượt quét dữ liệu; gia số | sweep (over the batch); increment | Thuật toán 05.25 | "lượt quét" đã có ở Bài 04 (Định nghĩa 04.1) cho quét trạng thái; Bài 05 nói rõ "lượt quét qua dữ liệu" |
| sai số bình phương trung bình | mean squared error | Mệnh đề 05.26 | |
| đường học | learning curve | Tình huống 05.1 | |
| TD $n$ bước | $n$-step TD | Đọc thêm | |

## 6. Bảng số hiệu cũ → mới

### 6.1 Khối có số (một bộ đếm cho Định nghĩa/Định lý/Mệnh đề/Bổ đề/Hệ quả/Nhận xét/Thuật toán)

| Mới | Khối | Mục | Cũ |
|---|---|---|---|
| Định nghĩa 05.1 | Bài toán dự đoán phi mô hình | §1.1 | Định nghĩa 05.1 |
| Nhận xét 05.2 | Mốc so sánh: mô hình đếm rồi giải hệ | §1.2 | mới (Nhận xét 05.2 cũ "Mẫu, mô hình và giá trị chuẩn" bỏ) |
| Định nghĩa 05.3 | Lần ghé, lần ghé đầu tiên, mọi lần ghé | §2.1 | Định nghĩa 05.6 |
| Mệnh đề 05.4 | Kỳ vọng của lợi tức sau lần ghé thứ $k$ | §2.1 | Mệnh đề 05.7 |
| Định nghĩa 05.5 | Ước lượng Monte Carlo | §2.2 | Định nghĩa 05.8 |
| Mệnh đề 05.6 | Trung bình gia tăng (trường hợp $\alpha_n=1/n$) | §2.2 | Mệnh đề 05.9 |
| Định nghĩa 05.7 | Mục tiêu cập nhật, bước học, quy tắc cập nhật | §2.2 | Định nghĩa 05.10 |
| Mệnh đề 05.8 | Trọng số của bước học hằng | §2.2 | Mệnh đề 05.11 |
| Thuật toán 05.9 | Dự đoán Monte Carlo, MC-LẦN-GHÉ-ĐẦU (tham số chọn mọi lần ghé) | §2.3 | Thuật toán 05.13 |
| Nhận xét 05.10 | Trạng thái kết thúc và lượt bị cắt trong Monte Carlo | §2.4 | Nhận xét 05.14 |
| Định nghĩa 05.11 | Ước lượng không chệch, hội tụ hầu chắc chắn | §2.5 | Định nghĩa 05.15 |
| Định lý 05.12 | Hội tụ của Monte Carlo lần ghé đầu tiên | §2.5 | Định lý 05.16 |
| Định lý 05.13 | Hội tụ của Monte Carlo mọi lần ghé (chứng minh ở Đọc thêm) | §2.5 | Định lý 05.17 |
| Nhận xét 05.14 | Hai trục lựa chọn; mọi lần ghé chệch ở số lượt hữu hạn; bước hằng không hội tụ | §2.5 | Nhận xét 05.12, 05.18, 05.19 |
| Nhận xét 05.15 | Chi phí của Monte Carlo | §2.5 | phần Monte Carlo của Nhận xét 05.23 |
| Định nghĩa 05.16 | Mục tiêu TD, sai số TD, cập nhật TD(0), mục tiêu bootstrap | §3.1 | Định nghĩa 05.20 |
| Mệnh đề 05.17 | Sai số Monte Carlo là tổng chiết khấu của sai số TD (bảng cố định) | §3.1 | Bài tập 05.14 cũ |
| Thuật toán 05.18 | TD(0) dạng bảng | §3.2 | Thuật toán 05.21 |
| Nhận xét 05.19 | Trạng thái kết thúc, tự chuyển, lượt bị cắt | §3.2 | Nhận xét 05.22 |
| Mệnh đề 05.20 | Kỳ vọng và độ chệch của mục tiêu TD: (a) $\mathbb E[Y_t\mid S_t=s]=(T_\pi V)(s)$; (b) độ chệch $\gamma\sum_{s'}P_\pi(s'\mid s)[V(s')-v_\pi(s')]$; (c) $\mathbb E[\delta_t\mid S_t=s]=(T_\pi V)(s)-V(s)$; (d) không chệch khi $V=v_\pi$ | §3.4 | Định nghĩa 05.24 (thành câu trong (b)); Mệnh đề 05.25 → (a), (b); Mệnh đề 05.27 → (c); Hệ quả 05.26 → (d) |
| Định lý 05.21 | Phương sai của mục tiêu một bước lý tưởng | §3.5 | Định lý 05.28 |
| Nhận xét 05.22 | Không có thứ tự phương sai chung với bảng đang học | §3.5 | Nhận xét 05.29 |
| Định lý 05.23 | Hội tụ của TD(0) dạng bảng | §3.6 | Định lý 05.30 |
| Nhận xét 05.24 | Vai trò của từng giả thiết; chi phí; so sánh với Monte Carlo | §3.6 | Nhận xét 05.31; phần TD của Nhận xét 05.23 |
| Thuật toán 05.25 | Cập nhật theo lô | §4.1 | Thuật toán 05.32 |
| Mệnh đề 05.26 | Nghiệm Monte Carlo theo lô | §4.2 | Mệnh đề 05.33 |
| Mệnh đề 05.27 | Nghiệm TD theo lô (ước lượng tương đương chắc chắn) | §4.2 | Mệnh đề 05.34 |
| Nhận xét 05.28 | Hai tiêu chuẩn; điều kiện bước học; chi phí | §4.3 | Nhận xét 05.35 |
| Bổ đề 05.29 | Thời điểm kết thúc có đuôi hình học | Đọc thêm | Bổ đề 05.5 |
| — | (bỏ) Lượt, thời điểm kết thúc, lợi tức; truy hồi của lợi tức | — | Định nghĩa 05.3, Mệnh đề 05.4 → Định nghĩa 01.7, 01.8, 02.9; Mệnh đề 01.9, 02.10 |

**Ví dụ** (bộ đếm riêng): 05.1 xe đua khi hàm động lực bị che, hai lượt; 05.2 mô hình đếm từ hai lượt; 05.3 lượt 1 tính ngược và các lần ghé; 05.4 lượt 2 (lần ghé liền nhau) và phi ví dụ $t=2$; 05.5 hai cấu hình bước học trên hai lượt, phi ví dụ $R_1$; 05.6 chạy tay MC-LẦN-GHÉ-ĐẦU; 05.7 số lượt cho độ lệch chuẩn $0{,}1$, độ dài lượt; 05.8 một bước TD(0); 05.9 mục tiêu bootstrap: ví dụ, phi ví dụ, phép kiểm Mệnh đề 05.17; 05.10 chạy tay TD(0) trên lượt 1; 05.11 độ chệch với $V=0$; 05.12 bảng phương sai; 05.13 thứ tự lượt; 05.14 hai lượt quét theo lô; 05.15 ba nghiệm và sai số; 05.16 A–B (Sutton và Barto Ví dụ 6.4). Ví dụ 05.k cũ không được dẫn ngoài Bài 05 (đã kiểm bằng `refs.py`).

**Tình huống:** 05.1 dự đoán giá trị của bộ điều khiển heuristic trên Lunar Lander (notebook); 05.2 coi điểm cắt là trạng thái kết thúc. Giữ hai số cũ; không bài nào khác dẫn Tình huống 05.k.

**Bài tập:** ghi chú 05.1–05.6 (Bài tập củng cố), `exercises.md` 05.7–05.15 (mục 7). Bài tập 05.11 cũ (lịch Robbins–Monro) → Bài tập 05.4; Bài tập 05.14 cũ (tổng sai số TD) → Mệnh đề 05.17.

### 6.2 Tham chiếu "05.k" trong Bài 06–13 (37 dòng; notebook, Bài 08, 09, 12, 13 và `index.html` không có)

Lấy bằng `scratchpad/lec05/g1a/refs.py 05 06 … 13` (ghi chú, bài tập, notebook, deck); đối chiếu `grep -rnE '(^|[^0-9.])05\.[0-9]+'` cho cùng 37 dòng (các số kiểu `05.375677` trong output notebook Bài 06, 08 là số đo, không phải chỗ dẫn). Cột cuối là số mới dự kiến; vai đồng bộ (G6) sửa từng dòng sau khi ghi chú Bài 05 chốt số.

| Tệp | Dòng | Số cũ → số mới |
|---|---|---|
| `materials/lec-06/exercises.md` | 146 | MĐ 05.9 → MĐ 05.6 |
| `materials/lec-06/lecture-note.md` | 26 | Đ 05.6 → Đ 05.3; Đ 05.8 → Đ 05.5; MĐ 05.9 → MĐ 05.6; TT 05.13 → TT 05.9 |
|  | 27 | Đ 05.10 → Đ 05.7; Đ 05.20 → Đ 05.16; TT 05.21 → TT 05.18 |
|  | 28 | ĐL 05.30 → ĐL 05.23; BT 05.11 → BT 05.4 (hai lần) |
|  | 86 | TT 05.13 → TT 05.9; TT 05.21 → TT 05.18 |
|  | 456 | TT 05.13 → TT 05.9 |
|  | 487 | Đ 05.6 → Đ 05.3 |
|  | 499 | Đ 05.6 → Đ 05.3 |
|  | 501 | MĐ 05.9 → MĐ 05.6 |
|  | 585 | TT 05.13 → TT 05.9 |
|  | 604 | Đ 05.6 → Đ 05.3 |
|  | 629 | Đ 05.20 → Đ 05.16 |
|  | 699 | Đ 05.20 → Đ 05.16; ĐL 05.30 → ĐL 05.23 |
|  | 1033 | ĐL 05.30 → ĐL 05.23 |
|  | 1102 | ĐL 05.30 → ĐL 05.23 |
|  | 1133 | ĐL 05.30 → ĐL 05.23 |
|  | 1207 | BT 05.11 → BT 05.4 |
|  | 1529 | BT 05.11 → BT 05.4 |
| `materials/lec-07/lecture-note.md` | 27 | Đ 05.6 → Đ 05.3; Đ 05.10 → Đ 05.7; Đ 05.20 → Đ 05.16; TT 05.13 → TT 05.9; TT 05.21 → TT 05.18 |
|  | 28 | ĐL 05.30 → ĐL 05.23; NX 05.19 → NX 05.14 |
|  | 611 | Đ 05.6 → Đ 05.3 |
|  | 613 | MĐ 05.33 → MĐ 05.26 |
|  | 678 | ĐL 05.16 → ĐL 05.12; ĐL 05.17 → ĐL 05.13 |
|  | 734 | Đ 05.20 → Đ 05.16 |
|  | 791 | MĐ 05.25 → MĐ 05.20(a), (b) |
|  | 1080 | NX 05.29 → NX 05.22 |
| `lecture-07-xap-xi-ham.html` | 69 | NX 05.29 → NX 05.22 |
| `materials/lec-10/lecture-note.md` | 25 | Đ 05.20 → Đ 05.16; MĐ 05.27 → MĐ 05.20(c); BT 05.14 → MĐ 05.17 |
|  | 498 | Đ 05.20 → Đ 05.16 |
|  | 582 | MĐ 05.27 → MĐ 05.20(c) |
|  | 704 | Đ 05.20 → Đ 05.16 |
|  | 743 | BT 05.14 → MĐ 05.17 (đọc câu: "Bổ đề 10.12 tổng quát hóa Mệnh đề 05.17") |
| `materials/lec-11/lecture-note.md` | 25 | Đ 05.8 → Đ 05.5; MĐ 05.9 → MĐ 05.6; MĐ 05.34 → MĐ 05.27 |
|  | 165 | MĐ 05.34 → MĐ 05.27 |
|  | 536 | MĐ 05.9 → MĐ 05.6 |
| `lecture-11-lap-ke-hoach-dua-tren-mo-hinh.html` | 173 | MĐ 05.34 → MĐ 05.27 |
|  | 376 | MĐ 05.9 → MĐ 05.6 |

Viết tắt chỉ dùng trong bảng này: Đ định nghĩa, ĐL định lý, MĐ mệnh đề, NX nhận xét, TT thuật toán, BT bài tập. Các dòng đầu chương (lec-06:26–28, lec-07:27–28, lec-10:25, lec-11:25) là đoạn tiên quyết: vai đồng bộ đọc cả câu, vì Mệnh đề 05.20 mới gộp bốn khối cũ. Ngoài bảng: deck Bài 06 dòng 69 và 74 nhắc "Bài 05 cập nhật $V(S_t)\leftarrow V(S_t)+\alpha[Y-V(S_t)]$, $Y$ là mục tiêu", không có số, vẫn đúng; Bài 07 `exercises.md` dòng 40 và ghi chú dòng 104 nhắc "Bài 05–06", "Thực hành Bài 05" (9 216 ô), vẫn đúng.

**Thuật ngữ "chính sách Markov dừng" trong Bài 05** (đổi thành "chính sách trên trạng thái", Nhận xét 02.12, trong lượt dựng lại này): ghi chú 6 lần, `exercises.md` 1, deck 6 (đếm của Bài 04 outline 6.2). Notebook ô 0 ghi tiên quyết "Bài 03 (MDP, lợi tức chiết khấu, …)": lệch nhẹ (nay ở Bài 02), không sửa notebook (mục 8, rủi ro 11).

### 6.3 Tham chiếu 01.k–04.k trong Bài 05 hiện có (32 dòng; để kiểm khi viết lại)

Lấy bằng `refs.py 01|02|03|04 05`. Mọi số dưới đây đã đối chiếu với danh sách khối của ghi chú mới Bài 01–04 (`grep '^::: '`): đúng nội dung, trừ hai chỗ đánh dấu. Ghi chú mới viết lại các câu này; danh sách dùng để kiểm số còn đúng nghĩa.

| Tệp | Dòng | Số | Kiểm |
|---|---|---|---|
| ghi chú | 23 | Định nghĩa 02.4, 02.7, 02.8; Nhận xét 02.12 | đúng (02.4 tính Markov, 02.7 hàm động lực, 02.8 MDP hữu hạn, 02.12 chính sách trên MDP); dòng mới thêm 02.1, 02.3 |
| | 24 | Định nghĩa 02.9; Mệnh đề 02.10 | đúng |
| | 25 | Định nghĩa 02.14; Bổ đề 03.2(b) | đúng |
| | 26 | Định lý 03.5; Bổ đề 03.2 | đúng; câu "$\gamma=1$ … Bertsekas và Tsitsiklis chương 2" chuyển sang Đọc thêm |
| | 27 | Mệnh đề 03.9; Định nghĩa 04.1, 04.2, 04.6; Mệnh đề 04.3; Định lý 04.4; Hệ quả 04.5 | đúng (đã đồng bộ ở G6 Bài 04); dòng mới chỉ giữ 04.1, 04.3, Thuật toán 04.8 |
| | 79 | Định lý 03.10; Hệ quả 04.5 | đúng |
| | 260, 264, 296 | Định nghĩa 02.9; Mệnh đề 02.10(a), (b) | đúng; nằm trong Định nghĩa 05.3, Bổ đề 05.5 cũ (bị bỏ/chuyển) |
| | 395, 406, 421, 423 | Bổ đề 03.2(b), (c) | đúng; dùng trong chứng minh Mệnh đề 05.4 mới |
| | 931, 1321, 1348 | Định nghĩa 04.1 | đúng |
| | 1284 | Định lý 03.5 | đúng |
| | 1351 | Hệ quả 04.5 | đúng |
| | 1493 | Bổ đề 03.2(b) | đúng |
| | 1613 | Định lý 04.27 | đúng; Bài 04 mới phát biểu cho cả $T_*$ và $T_\pi$, câu "lập luận như vậy cho $T_\pi$" bỏ |
| | 1746 | Hệ quả 04.7(b) | đúng (04.7(b): chặn cho $T_\pi V$); dòng này thuộc Ví dụ 05.22 cũ (A–B, ngưỡng $\theta$): ghi chú mới dùng ngưỡng $\eta$ như Bài 04 |
| | 1829 | Định lý 04.4 | đúng; dùng cho mô hình đếm ở Mệnh đề 05.27 |
| | 1849 | Mệnh đề 03.9; Định lý 03.10 | đúng |
| | 1954 | Hệ quả 04.5 | đúng |
| deck | 544 | Hệ quả 04.7(b) | đúng; deck dựng lại bỏ trang này |

Số mới của Bài 01–04 cần dùng thêm (chưa có trong Bài 05 cũ): Định nghĩa 01.7, 01.8, 01.15; Mệnh đề 01.9; Định nghĩa 02.1, 02.3; Nhận xét 02.17; Ví dụ 02.2, 02.7; Ví dụ 03.1; Ví dụ 04.1; Thuật toán 04.8, 04.10, 04.26; Bài tập 04.1 (đánh giá chọn đều). Tình huống 01.1 (TD-Gammon) của Bài 01 đã dẫn Tesauro 1995: Bài 05 chỉ nhắc lại.

## 7. Bài tập

**Ghi chú, "Bài tập củng cố"** (dựng trên xe đua, có gợi ý và lời giải; số đã tính ở mục 3):

| Số | Mức | Đề | Mạch | Số đã tính |
|---|---|---|---|---|
| 05.1 | nhận biết | Lượt 3: liệt kê lần ghé Mát, Nóng; lợi tức sau lần ghé đầu và sau mọi lần ghé | 2 | $G=(2,0,-4,-10)$; Mát: lần đầu $2$, mọi lần $2,0$; Nóng: lần đầu $-4$, mọi lần $-4,-10$ |
| 05.2 | tính toán | Monte Carlo lần ghé đầu với $1/n$ và với $\alpha=\tfrac12$ trên lượt 1, 2, 3; sai số so với $v_\pi$ | 2 | $1/n$: $(\tfrac{13}{12};-\tfrac{29}6)$, sai số $0{,}328$; $\alpha=\tfrac12$: $(\tfrac{35}{32};-\tfrac{73}{16})$ |
| 05.3 | tính toán | TD(0) $\alpha=\tfrac12$ với lượt 2 rồi lượt 1; so với thứ tự ngược; kiểm Mệnh đề 05.17 trên lượt 2 với $V=v_\pi$ | 3 | $(\tfrac{91}{128};-\tfrac{381}{64})$; tổng $-\tfrac{65}{34}$ |
| 05.4 | tính toán hoặc chứng minh | (a) năm lịch bước học $1/n$, $1/\sqrt n$, $0{,}1$, $1/n^2$, $n^{-0{,}6}$: lịch nào thỏa Robbins–Monro; (b) $\mathbb E[Y\mid S_t=\mathrm M]$ với $V=0$ và độ chệch; (c) $\operatorname{Var}(Y^*\mid\mathrm M)$ từ ba giá trị | 3 | (a) $1/n$, $n^{-0{,}6}$; (b) $\tfrac32$, $\tfrac3{34}$; (c) $\tfrac{779}{578}$ |
| 05.5 | tính toán | Cập nhật theo lô trên lượt 1, 2 với $\alpha=\tfrac18$: hai lượt quét TD và Monte Carlo; giới hạn; vì sao $\alpha=\tfrac12$ phân kỳ | 4 | mục 3 |
| 05.6 | vận dụng (tổng hợp, lời giải trên deck D09–D10) | Thêm lượt 3: Monte Carlo lần ghé đầu, mô hình đếm, TD theo lô; so với $v_\pi$; giải thích độ lệch của mô hình đếm | 4 | $(\tfrac{13}{12};-\tfrac{29}6)$; $(-\tfrac{13}{43};-\tfrac{269}{43})$ |

**`exercises.md`** (BT-RL-1: chỉ bài của Sutton và Barto; số nối tiếp 05.7; dữ liệu nêu lại trong đề; giữ lời giải cũ đã rà khi nội dung không đổi, sửa số hiệu và dẫn chiếu):

| Số | Nguồn | Trang in | Mức | Dữ liệu | Mạch | Cũ |
|---|---|---:|---|---|---|---|
| 05.7 | S–B 5.2 | 94 | nhận biết | Blackjack, lần ghé đầu với mọi lần ghé (không trạng thái nào lặp trong một ván) | 2 | 05.17 |
| 05.8 | S–B 5.5 | 105 | tính toán | một trạng thái tự chuyển, lượt 10 bước, lợi tức 10: lần đầu $10$, mọi lần $5{,}5$ | 2 | 05.18 |
| 05.9 | S–B 5.9 | 109 | tính toán | sửa listing Monte Carlo lần ghé đầu sang trung bình gia tăng; chạy trên lượt 1, 2 của xe đua | 2 | mới |
| 05.10 | S–B 2.4 | 33 | chứng minh | trọng số của mẫu khi bước học thay đổi | 2 | 05.19 |
| 05.11 | S–B 6.3 | 126 | tính toán | dãy ô ngẫu nhiên, lượt đầu chỉ đổi $V(\mathrm A)$, $-0{,}05$ | 3 | 05.20 |
| 05.12 | S–B 6.1 | 121 | chứng minh | tổng sai số TD khi $V$ đổi trong lượt | 3 | 05.21 |
| 05.13 | S–B 6.6 | 126 | tính toán | giá trị đúng của dãy ô ngẫu nhiên, hai cách (Bài 03, Bài 04) | 3 | 05.22 |
| 05.14 | S–B 6.2 | 123 | vận dụng | lái xe về nhà từ tòa nhà mới | 3 | 05.23 |
| 05.15 | S–B 6.5 | 126 | vận dụng | sai số của TD tăng lại với bước học lớn | 3 | 05.24 |

Không dùng: S–B 5.1 (cần Hình 5.1, nặng chữ), 5.3, 5.4 (Bài 06 đã dùng: 06.14, 06.16), 5.6–5.8, 5.10, 6.7 (lấy mẫu quan trọng, ngoài chính sách, Bài 06 trở đi), 6.4 (định tính, trùng ý 05.15). Cập nhật theo lô không có bài của Sutton và Barto; mục tiêu 5 dựa vào Bài tập 05.5, 05.6 của ghi chú (BT9; ghi lý do vào `review-log.md`).

**Deck:** "Bài tập: …" cuối mạch 2 (05.1), mạch 3 (05.3); bài tổng hợp 05.6 có lời giải ở D09–D10. Trang E06 xếp 05.2, 05.4, 05.5 và 05.7–05.15 theo mạch ở hai bảng trên.

## 8. Rủi ro và việc KN phải quyết

1. **TD theo lô xa nghiệm đúng hơn Monte Carlo trên dữ liệu xe đua.** Với hai lượt, Monte Carlo lần ghé đầu sai số $0{,}787$, TD theo lô $2{,}181$; ba lượt: $0{,}328$ và $1{,}714$. Nguyên nhân có số: mô hình đếm cho Mát → Nóng tần suất $\tfrac34$ (đúng $\tfrac14$) và Nóng → Quá nhiệt $\tfrac23$ (đúng $\tfrac12$); TD theo lô tin mô hình đếm, còn Monte Carlo chỉ trung bình lợi tức. Sutton và Barto (Ví dụ 6.3, 6.4) kể chiều ngược lại trên dãy ô ngẫu nhiên và A–B. Kế hoạch: D06 nói đúng số liệu ("trên hai lượt này"), Ví dụ 05.16 (A–B) cho trường hợp TD hợp lý hơn, Nhận xét 05.28 nêu tiêu chuẩn của từng nghiệm (sai số bình phương trên dữ liệu với hợp lý cực đại của mô hình), không xếp hạng chung; notebook 9.2 ($J$ $1\,627$ với $1\,836$) cùng chiều với xe đua.
   KN: đồng ý trình bày "phụ thuộc dữ liệu" và giữ A–B làm ví dụ phụ, hay đổi bộ lượt (G1b 9.5: B1–B3 bắt đầu ở Nóng) để TD theo lô gần hơn?
2. **Hai lượt ngắn chọn tay, cả hai kết thúc bằng $-10$ sớm.** Ước lượng nào cũng thấp hơn $v_\pi$; sinh viên có thể nghĩ Monte Carlo "chệch". Kế hoạch: B04 ghi xác suất từng lượt ($\tfrac1{128}$, $\tfrac1{16}$), B13 cho phân phối độ dài và kết quả mô phỏng một dòng; Nhận xét 05.14 tách "không chệch theo kỳ vọng" với "sai trên hai mẫu".
   KN: chấp nhận lượt chọn tay (lượt 1 là Ví dụ 02.2) thay vì lượt sinh ngẫu nhiên dài?
3. **Bộ lượt thay thế của G1b 9.5 không dùng.** Lý do: lệch quy ước "bắt đầu ở Mát" của Bài 02, thêm dữ liệu ngoài ví dụ chung (`luat-co-dinh.md`).
   KN: xác nhận bỏ.
4. **Số mô phỏng.** GC-RL-9 và NT-RL-14 bước 8 cho phép đánh giá bằng số đo, nhưng số mô phỏng xe đua (10 000 lượt) không có trong notebook. Kế hoạch: trên trang và ghi chú chỉ dùng số đúng (phân số) và số đã nhúng của notebook Lunar Lander; số mô phỏng xe đua chỉ vào ghi chú diễn giả, hoặc một câu ghi chú có hạt giống và script trong `tools/courses/rl-plan/`.
   KN: cho phép một câu số mô phỏng trong ghi chú không?
5. **Đánh giá mở rộng trong mạch cải tiến.** Mạch 3 (TD(0)) có ba trang đánh giá (độ chệch, phương sai, hội tụ) vì kết quả lý thuyết chính của bài nằm ở đó; NT-RL-14 đặt đánh giá ở bước 8 cho thuật toán chính (Monte Carlo).
   KN: chấp nhận mạch 3 đi đủ mười bước thu gọn như một thuật toán thứ hai?
6. **Câu hỏi có hiểu lầm cần nguồn (GC11, NT33).** Hiểu lầm "mọi lần ghé cho ước lượng không chệch", "TD luôn phương sai thấp hơn", "bước hằng hội tụ đúng" dựa vào deck nguồn tr. 23, 26–28 (`phan-tich-nguon.md` 6.1) và Sutton và Barto §6.2.
   KN: dùng deck nguồn làm căn cứ hiểu lầm được không?
7. **Ứng dụng chỉ kiểm qua Sutton và Barto, trừ AlphaGo Zero.** AlphaGo 2016 lấy một thế cờ ngẫu nhiên mỗi ván (không phải lần ghé đầu tiên); TD-Gammon dùng TD(λ) với mạng nơ-ron, không phải TD(0) dạng bảng; dopamine qua §15.3–15.6. Trang A08 phải nói đúng dạng mục tiêu ("mục tiêu Monte Carlo", "mục tiêu TD"), không gọi chúng là thuật toán của bài.
   KN: giữ ba ứng dụng hay chỉ AlphaGo Zero và TD-Gammon?
8. **Mốc mô hình đếm là cách có mô hình.** Nhận xét 05.2 dùng nó làm mốc so sánh, rồi Mệnh đề 05.27 cho thấy TD theo lô hội tụ đúng về nghiệm đó. Có nguy cơ sinh viên hỏi "vì sao không dùng luôn mô hình đếm". Kế hoạch: Nhận xét 05.28 nêu chi phí (bộ nhớ $\sim n^2$, giải $\sim n^3$; Sutton và Barto tr. in 128) và Bài 11 nối lại.
   KN: chấp nhận mở bài bằng mốc này?
9. **Màu `\tC`.** Bài 03–04 dùng `\tC` cho chính sách; Bài 05 cần màu cho mục tiêu $Y$. Đổi nghĩa màu giữa các bài vi phạm tinh thần NT32 nếu cùng trang có $\pi$.
   KN: cho `\tC` = $Y$ trong Bài 05, hay để $Y$ không màu (chỉ `\underbrace`)?
10. **"TD" xuất hiện ở mục tiêu học tập trước định nghĩa.** Mục tiêu 3 viết "sai phân thời gian TD(0)"; tên đầy đủ có ở trang nội dung và đoạn dẫn (VP-RL-11).
    KN: chấp nhận.
11. **Đánh số lại 37 dòng tham chiếu ở Bài 06, 07, 10, 11** (mục 6.2), gồm hai chỗ đổi loại khối: Bài tập 05.11 cũ → Bài tập 05.4; Bài tập 05.14 cũ → Mệnh đề 05.17 (câu Bài 10 dòng 743 đổi "Bài tập" thành "Mệnh đề"), và bốn khối cũ gộp thành Mệnh đề 05.20 (a)–(d). Notebook ô 0 ghi tiên quyết "Bài 03" cho lợi tức chiết khấu: lệch nhẹ, không sửa notebook.
    KN: giao G6 sửa sau khi ghi chú chốt số; báo tác giả chỗ lệch notebook hay để nguyên?
12. **Trùng số dễ gây nhầm.** Sau hai lượt, Monte Carlo lần ghé đầu cho $V(\mathrm N)=-\tfrac{21}4$, trùng giá trị Monte Carlo mọi lần ghé của riêng lượt 1 tại Nóng ($\tfrac{-1/2-10}2$). Người viết không ghép hai số này cạnh nhau mà không ghi cấu hình.
    KN: ghi nhận.
13. **$\gamma=\tfrac12$ thay $\gamma=1$ của bản cũ.** Định lý hội tụ, Bổ đề đuôi hình học cũ viết cho $\gamma=1$; bản mới phát biểu với $\gamma<1$ ở phần chính, $\gamma=1$ ở Đọc thêm. Notebook dùng $\gamma=0{,}99$, khớp.
    KN: chấp nhận.
14. **Trang vượt trần thường.** B04 (bảng lượt), B12 (phương sai), C11 (hội tụ, trần 50 theo NT-RL-15(b)), D07 (điều kiện bước học) dự kiến 40–50 âm tiết; kế hoạch vẽ bảng hay hình trước, rồi tách.
    KN: cho trần 50 ở C11; các trang còn lại phải ≤ 40.
15. **TD $n$ bước chỉ ở Đọc thêm.** Kế hoạch chung (`trinh-tu-rl-plan-2026-12-23.md` dòng 05) không có $n$ bước hay TD(λ); notebook mục 12 có `n_step_td_prediction` làm nhiệm vụ mở rộng.
    KN: giữ một tiểu mục Đọc thêm, hay bỏ hẳn?
16. **Bài tập 05.5 (theo lô) không lên trang "Bài tập".** Mạch 4 dùng trang bài tập cho bài tổng hợp 05.6 (D09–D10); 05.5 chỉ ở E06.
    KN: chấp nhận.
17. **Monte Carlo theo lô: lần ghé đầu hay mọi lần ghé.** Sutton và Barto §6.3 gọi Monte Carlo bước hằng (mọi lần ghé); nghiệm lô là trung bình mẫu mọi lần ghé. Bài 05 lấy lần ghé đầu làm thuật toán chính. Kế hoạch: Mệnh đề 05.26 phát biểu cho cả hai (trung bình của các mẫu được dùng), D04 cho số cả hai, nói rõ cấu hình.
    KN: chấp nhận.
18. **Nhãn cũ bị cấm.** Bản cũ có "Điều kiện áp dụng." (ba định lý) và "**Bước k**" trong chứng minh; người viết bỏ hết (GC-RL-7, GC-RL-20). `note_checks.py` phải không còn cờ.
    KN: ghi nhận.
19. **Độ dài.** Phần chính dự kiến ≈ 12 400 (trần 16 000), Đọc thêm ≈ 2 400. Rủi ro tràn ở §2 và §3 (mỗi mục ≥ 3 200) vì có chứng minh. Kế hoạch: đo sau mỗi đợt 150 dòng; chứng minh dài sang Đọc thêm trước khi cắt ví dụ.
    KN: ghi nhận; vượt 13 000 cần lý do trong `review-log.md`.

## Chốt của điều phối viên (2026-12-30)

Số liệu mục 3 đã được vai độ chính xác tính lại độc lập bằng `fractions` (bảng mục 3, các số của mục 2 và 7, ba khẳng định định tính): không lệch dòng nào.

| Rủi ro | Chốt | Lý do |
|---|---|---|
| 1. TD theo lô xa $v_\pi$ hơn MC trên hai lượt (2,18 so với 0,79) | Giữ dữ liệu. Ghi chú nói: TD theo lô cho giá trị của mô hình đếm, MC theo lô cho trung bình mẫu; bên nào gần $v_\pi$ hơn tùy dữ liệu. Ở đây tần suất M→N đếm được là $\tfrac34$ trong khi xác suất thật là $\tfrac14$, nên mô hình đếm lệch. A–B là trường hợp ngược lại. Không viết "TD luôn tốt hơn". | Đúng mức chắc chắn của Sutton–Barto §6.3; một phản ví dụ có số dạy tốt hơn một khẳng định chung |
| 2. Lượt chọn tay | Giữ; ghi chú nói "hai lượt quan sát được", không gọi là mẫu điển hình | trung thực về dữ liệu |
| 3. Số mô phỏng | Chỉ ở ghi chú diễn giả hoặc một câu trong ghi chú, kèm hạt giống | GC25 |
| 4. Mạch TD có bước đánh giá riêng | Đồng ý | NT-RL-14 bước 9 cho mỗi thuật toán |
| 5. Hiểu nhầm cho câu hỏi chỉ lấy từ deck nguồn | Đồng ý; không bịa hiểu nhầm khác | GC11 |
| 6. Ứng dụng kiểm qua Sutton–Barto | Ghi "theo Sutton và Barto (2018), tr. …"; AlphaGo Zero dẫn bài gốc | GC25 |
| 7. `\tC` đổi nghĩa sang mục tiêu $Y$ | Đồng ý trong Bài 05; một đại lượng một màu trong deck này (NT32) | Bài 05 không có công thức chứa $\pi$ cạnh $Y$ |
| 8. Đánh số lại, gộp khối | Đồng ý bảng mục 6; G6 sửa 37 chỗ dẫn ở Bài 06/07/10/11 | bảng số hiệu |
| D08 (điều kiện bước học theo lô) | Phương án nhiễu viết "dao động quanh nghiệm với biên độ không đổi"; đáp án đúng: dao động với biên độ tăng (trị riêng trội $\approx-1{,}076$) | vai độ chính xác |
| Các rủi ro còn lại | theo dòng "KN:" của người lập kế hoạch | — |

Áp các yêu cầu chung của tác giả (2026-12-26/27) cho mọi sản phẩm của bài:
- bìa không có luận điểm;
- khóa mạch là kiến thức thu được;
- khung khái niệm GC-RL-23/NT-RL-19;
- câu đủ nghĩa NT-RL-20;
- không mã nội bộ, không huy hiệu số;
- tên được nói rõ ở lần dùng đầu.
