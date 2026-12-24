# Dàn ý Bài 04: Giải MDP bằng quy hoạch động (dựng lại theo NT-RL-14, GC-RL-20)

Bản kế hoạch G1 của lượt dựng lại 2026-12-24 (`planning/quy-trinh-dung-bai.md` mục 3). Bản này thay dàn ý cũ (deck 72 trang, 7 mạch, mô hình hai trạng thái $\mathrm s_0,\mathrm s_1$); bản cũ còn trong lịch sử git. Ba tệp `analysis.md`, `storyboard.md`, `revision-plan-2026-10-12.md` là kế hoạch của bản cũ, không dùng làm đặc tả.

**Căn cứ.**
- Quy định: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL-1–21, NT-RL-8, NT-RL-13–18, TB1–TB33, VP-RL-3, VP-RL-5, VP-RL-8, VP-RL-11, BT-RL-1) và `tools/courses/rl-plan/luat-co-dinh.md`.
- Trình tự: `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 2–3, hàng 04 (hai bài toán; $T_\pi$ co → đánh giá chính sách lặp; định lý cải thiện → lặp chính sách; cải tiến: cập nhật tại chỗ, lịch quét, lặp giá trị, lặp chính sách tổng quát, quy hoạch động bất đồng bộ; 6 mạch).
- Báo cáo phân tích nguồn G1b `scratchpad/lec04/phan-tich-nguon.md`: mục 1 (bản đồ deck nguồn), mục 4 (ứng dụng), mục 5 (bài tập Sutton–Barto), mục 6 (lỗi, mâu thuẫn, số đã tính lại), mục 8 (notebook).
- Deck nguồn `RL-hk2-2025-2026/lecture04-solving-MDP.pdf` (38 trang): tr. 4–10 ôn MDP, phương trình Bellman, tối ưu, toán tử (phần lớn đã ở Bài 03); tr. 12–15 tổng quan quy hoạch động, đánh giá lặp, đồng bộ và bất đồng bộ; tr. 17–21 mô hình hai trạng thái, cải thiện, lặp chính sách, định lý cải thiện; tr. 23–29 lặp giá trị, dãy năm ô, so sánh; tr. 30–34 tính co, hội tụ, tiêu chuẩn dừng; tr. 35–37 CartPole rời rạc hóa; tr. 38 tổng kết.
- Sutton và Barto (2018) §4.1–4.7 (tr. in 74–88), Bài tập 4.1–4.10 (tr. in 76, 82, 84).
- Szepesvári (2010) §2.3–2.4 và Phụ lục A; Bertsekas (2020) §1.1, §5.1–5.3 (có tệp trong `/data/tqlong/qa/sources/`). Puterman (1994) không có tệp: không dẫn số mục (GC-RL-5), như Bài 03.
- Ghi chú, outline và deck Bài 03 mới (commit 45a65f9; số hiệu đồng bộ ở a252a35) cho mọi số hiệu Bài 02, Bài 03.

**Ranh giới Bài 03 / Bài 04 (đã chốt, không bàn lại).** Bài 03 đã có:
- phương trình Bellman kỳ vọng cho $v_\pi$, $q_\pi$ (Định lý 03.5, Mệnh đề 03.3, 03.4, Hệ quả 03.6);
- dạng ma trận và nghiệm duy nhất khi $\gamma<1$ qua chuỗi Neumann (Mệnh đề 03.9, Định lý 03.10);
- giải trực tiếp bằng khử Gauss, chi phí cỡ $n^3$ (Thuật toán 03.11, Nhận xét 03.12);
- thứ tự bộ phận, $v_*$, $q_*$ trên lớp $\Pi$ các chính sách trên trạng thái (Định nghĩa 03.13, 03.14);
- chính sách tham lam, phép nhìn trước một bước và quy tắc phá hòa (Định nghĩa 03.16);
- phương trình Bellman tối ưu và định lý chứng nhận (Định lý 03.17, Hệ quả 03.18);
- giới hạn của giải trực tiếp (Nhận xét 03.19), chính sách phụ thuộc lịch sử (Nhận xét 03.20, chỉ dẫn).

Bài 04 chỉ nhắc lại các kết quả đó ("Nhắc lại:", Kiến thức tiên quyết), không định nghĩa lại. Bài mở từ đúng ba giới hạn Bài 03 để lại (ghi chú Bài 03 §6.3, Đọc thêm "Sự tồn tại của chính sách tối ưu"):
1. giải hệ tốn cỡ $n^3$ phép tính cho mỗi chính sách;
2. phương trình tối ưu có phép cực đại, nên không giải được bằng một hệ tuyến tính;
3. Định lý 03.17 chỉ kiểm một ứng viên cho trước; sự tồn tại nghiệm của phương trình tối ưu chỉ được dẫn (Bertsekas 2020, Szepesvári 2010).

Bài 04 chứng minh sự tồn tại đó bằng lặp chính sách (mục 8, rủi ro 2).

Mọi con số dưới đây là số dự kiến. Vai số liệu (G1c) tính lại bằng script trong `scratchpad/lec04/so-lieu/`, vai độ chính xác tính lại độc lập. Số đánh dấu "(đã thử)" được người lập kế hoạch tính bằng phân số đúng trong `scratchpad/lec04/g1a/xe_dua4.py`.

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.1 Câu hỏi trung tâm (một ý)

**Khi biết hàm động lực, phép lặp nào tính được giá trị của một chính sách và tìm được chính sách tối ưu?**

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" chỉ có câu trên (TB20, NT11). Câu trả lời có điều kiện của từng mạch đặt ở ghi chú diễn giả.
- Đoạn dẫn của ghi chú (GC16, GC-RL-1) nêu câu hỏi trên cùng bốn đối tượng chính:
  - toán tử Bellman đánh giá $T_\pi$ và tính co của nó;
  - đánh giá chính sách lặp, đồng bộ và tại chỗ;
  - định lý cải thiện chính sách và lặp chính sách;
  - toán tử Bellman tối ưu $T_*$, lặp giá trị và lịch cập nhật bất đồng bộ.
- Luận điểm trang bìa (NT11, NT-RL-8, ≤ 22 âm tiết, chỉ dùng từ sinh viên đã có sau Bài 03): "Lặp lại phép nhìn trước một bước đưa mọi bảng giá trị về nghiệm Bellman." (16 âm tiết; "nhìn trước một bước" có ở Bài 03, Định nghĩa 03.16 và §6.1). Phương án khác: "Áp dụng lặp phương trình Bellman thu hẹp sai số theo hệ số chiết khấu." (16 âm tiết; không nói tới chính sách tối ưu). Điều kiện $\gamma<1$, MDP hữu hạn và phần tối ưu đặt ở ghi chú diễn giả của bìa (mục 8, rủi ro 17).

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Bài 03 giải hệ $(I-\gamma P_\pi)v=r_\pi$ để có $v_\pi$, với chi phí cỡ $n^3$ cho mỗi chính sách, và chỉ kiểm được một ứng viên tối ưu cho trước; liệt kê bốn chính sách tất định của xe đua cần bốn lần giải, còn CartPole rời rạc hóa có $2^{324}$ chính sách tất định.
2. Vế phải của phương trình Bellman biến một bảng bất kỳ thành bảng mới: từ $(0;0)$, $T_{\pi_1}$ cho $(2;1)$, rồi $(2{,}75;1{,}75)$; sai số so với $(3{,}5;2{,}5)$ giảm đúng một nửa mỗi lần, vì $T_\pi$ là ánh xạ co với hệ số $\gamma=\tfrac12$ (đã thử).
3. Đọc ngay giá trị vừa ghi trong cùng lượt quét cho sai số $0{,}625$ sau hai lượt, thay cho $0{,}75$ của lượt quét đồng bộ (đã thử).
4. Từ luôn nhanh, $Q(\mathrm M,\mathrm{ch})=\tfrac23>-\tfrac23=v(\mathrm M)$; đổi tham lam ở mọi trạng thái cho luôn chậm với giá trị $(2;2)\ge(-\tfrac23;-10)$, rồi $\pi_1$, rồi dừng: lặp chính sách tìm chính sách tối ưu sau ba lần đánh giá, và chính sách dừng thỏa phương trình Bellman tối ưu (đã thử).
5. Gộp cải thiện vào từng lượt quét cho lặp giá trị: từ giá trị của luôn nhanh, một lượt quét cho $(\tfrac23;-\tfrac53)$ và chính sách tham lam luôn chậm, lượt thứ hai cho $(1{,}75;0{,}75)$ và $\pi_1$; $T_*$ cũng co với hệ số $\gamma$, và lịch cập nhật bất kỳ hội tụ khi mọi trạng thái được cập nhật vô hạn lần (đã thử).

### 1.3 Mục tiêu học tập

**Deck** (NT-RL-13: mở bằng "Sau bài này, sinh viên có thể:", 8 âm tiết; định tính; mỗi dòng ≤ 12 âm tiết; trần 60 âm tiết; "Bellman" tính 2 âm tiết; `luat-co-dinh.md`: 3–5 dòng):

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| 1 | Giải thích tính co của toán tử Bellman. | 9 | 2, 5 | 04.1, 04.2; 04.8 |
| 2 | Thực hiện đánh giá lặp, đồng bộ và tại chỗ. | 10 | 2, 3 | 04.1, 04.3; 04.7, 04.8, 04.10 |
| 3 | Giải thích định lý cải thiện chính sách. | 8 | 4 | 04.4; 04.11 |
| 4 | Thực hiện lặp chính sách và lặp giá trị. | 9 | 4, 5 | 04.4, 04.5, 04.6; 04.9, 04.12, 04.14, 04.15 |
| 5 | So sánh điều kiện hội tụ của các phương pháp. | 11 | 3, 5 | 04.2, 04.5; 04.11, 04.13 |

Tổng 47 âm tiết, cộng dòng mở 8: 55 ≤ 60. Năm dòng thỏa cả bản giao việc (5–7) lẫn `luat-co-dinh.md` (3–5). Số bài tập theo mục 7.

**Ghi chú** (danh sách đầy đủ, mỗi dòng động từ + đối tượng):

1. Viết phương trình Bellman kỳ vọng dưới dạng điểm bất động $v_\pi=T_\pi v_\pi$; chứng minh $T_\pi$ đơn điệu và co với hệ số $\gamma$ theo chuẩn cực đại.
2. Chạy đánh giá chính sách lặp, đồng bộ và tại chỗ, trên một MDP nhỏ; chọn ngưỡng dừng theo sai số cho phép bằng chặn phần dư.
3. Tính giá trị nhìn trước một bước, lập chính sách tham lam với quy tắc phá hòa, và dùng định lý cải thiện chính sách để chứng minh giá trị không giảm ở trạng thái nào.
4. Chạy lặp chính sách tới chính sách ổn định; chứng minh nó dừng sau hữu hạn vòng và chính sách ổn định là tối ưu, nên phương trình Bellman tối ưu có nghiệm.
5. Chạy lặp giá trị, trích chính sách tham lam, đọc chặn hội tụ hình học và chặn sai số theo phần dư tối ưu.
6. So sánh lặp chính sách, lặp giá trị và lịch bất đồng bộ theo mức hoàn tất của bước đánh giá, chi phí và điều kiện hội tụ; nêu bảo đảm nào còn lại khi MDP là mô hình rời rạc hóa của một môi trường liên tục.

## 2. Bố cục mạch (GC-RL-20, NT-RL-14; bài có hai bài toán)

Bài 04 theo đủ mười bước của NT-RL-14 cho hai bài toán: (1) đánh giá chính sách khi biết mô hình, (2) tìm chính sách tối ưu khi biết mô hình. Bố cục chuẩn của bài hai bài toán: mạch 1 giới thiệu; mạch 2 tính chất và thuật toán chính của bài toán 1; mạch 3 cải tiến của bài toán 1; mạch 4–5 bài toán 2 theo cùng mẫu; mạch 6 "Tổng kết". Không có mạch "Phụ lục": các chứng minh dài nằm ở vùng `## Đọc thêm: …` của ghi chú.

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển |
|---|---|---|
| 1–3 bài toán, ví dụ, ứng dụng | mạch 1 | mạch 1 |
| 4 tính chất | mạch 2: $v_\pi=T_\pi v_\pi$, tính đơn điệu và tính co của $T_\pi$ | mạch 4: giá trị nhìn trước, định lý cải thiện chính sách |
| 5 ý tưởng + một cập nhật tính tay | mạch 2: lặp $T_\pi$; $T_{\pi_1}(0;0)=(2;1)$ | mạch 4: xen kẽ đánh giá và cải thiện; $Q(\mathrm M,\mathrm{ch})=\tfrac23$ theo $v_{\pi_{\mathrm{nh}}}$ |
| 6 listing + chạy tay | mạch 2: `ĐÁNH-GIÁ-LẶP`; ba lượt quét cho $\pi_1$ | mạch 4: `LẶP-CHÍNH-SÁCH`; ba vòng từ luôn nhanh |
| 7 cài đặt | mạch 2 | mạch 4 |
| 8 đánh giá | mạch 2: hội tụ $\gamma^k$, chặn phần dư, chi phí $O(n^2m)$ mỗi lượt quét | mạch 4: dừng hữu hạn, chính sách ổn định là tối ưu, chi phí mỗi vòng |
| 9 cải tiến (vòng rút gọn) | mạch 3: cập nhật tại chỗ, thứ tự quét | mạch 5: lặp giá trị; lặp chính sách tổng quát; quy hoạch động bất đồng bộ |
| 10 bài tập | "Câu hỏi:" và "Bài tập: …" cuối mạch 2, 3 | "Câu hỏi:" và "Bài tập: …" cuối mạch 4, 5; bài tổng hợp có lời giải cuối mạch 5 |

Sáu mạch, ≤ 8 (NT-RL-15(a)). Mỗi mạch có ít nhất một "Câu hỏi:" đặt sau ý chính cuối (bài học Bài 01). Mạch 6 "Tổng kết" (TB32, NT-RL-9, GC-RL-15).

**Vòng đủ và vòng rút gọn.**
- Hai thuật toán chính (đánh giá chính sách lặp, lặp chính sách) đi đủ bước 5–8: ý tưởng với một cập nhật tính tay → listing tách hàm con → chạy tay hiện dần → trang "Cài đặt" (không mã) → hội tụ, tính đúng, chi phí.
- Các cải tiến (tại chỗ; lặp giá trị; lặp chính sách tổng quát; bất đồng bộ) đi vòng rút gọn: giới hạn của thuật toán trước bằng một số → ý tưởng với một cập nhật tính tay → chỗ thay đổi trong listing (dòng đổi được tô) → kết quả trên ví dụ chung → bảo đảm và điều kiện. Lặp giá trị có thêm chạy tay ba lượt, vì đó là thuật toán được dùng lại ở Bài 05 và Bài 11 (Thuật toán 04.22).

**Sơ đồ neo** (TB2, NT-RL-14: chuỗi bài toán → thuật toán chính → cải tiến): năm khối "Hai bài toán khi biết mô hình" → "Đánh giá chính sách lặp" → "Tại chỗ và thứ tự quét" → "Lặp chính sách" → "Lặp giá trị và bất đồng bộ". Vẽ ở trang "Nội dung". Trang tiêu đề mạch 2–5 có bản thu nhỏ với khối của mạch được tô (mạch $k$ tô khối $k$). "Tổng kết" dùng lại sơ đồ, chỉ ghi tên khối, thêm dòng giới hạn dưới mỗi khối (TB32).

**Khung chung** (CLAUDE.md của học phần):
- Bài toán trung tâm như 1.1.
- Đối tượng chung: MDP hữu hạn với $\mathcal S=\{s_1,\dots,s_n\}$, trạng thái kết thúc, $\mathcal A(s)$ với $m=\max_s\lvert\mathcal A(s)\rvert$, hàm động lực $p(s',r\mid s,a)$, $\gamma$; chính sách trên trạng thái $\pi(a\mid s)$, chính sách tất định $\pi(s)$; $v_\pi$, $q_\pi$, $v_*$, $q_*$ (Bài 03); bảng $V\in\mathbb R^n$ với $V=0$ ở trạng thái kết thúc; $T_\pi$, $T_*$; giá trị nhìn trước $Q_V(s,a)$; phần dư $\Delta_\pi(V)$, $\Delta_*(V)$; ngưỡng $\eta$, sai số cho phép $\varepsilon$, ngân sách $K$; lịch cập nhật $\sigma_0,\sigma_1,\dots$.
- Giả thiết: các tập hữu hạn; luật của môi trường và chính sách không đổi theo thời gian; phần thưởng bị chặn bởi $R_{\max}$; $0\le\gamma<1$; hàm động lực biết đủ. $\gamma=1$ chỉ ở phản ví dụ và Đọc thêm.
- Chuỗi định nghĩa → kết quả → phương pháp: phương trình Bellman kỳ vọng (Định lý 03.5) → $T_\pi$, $v_\pi=T_\pi v_\pi$ → tính co của $T_\pi$ → hội tụ $\gamma^k$ và chặn phần dư → đánh giá chính sách lặp → cập nhật tại chỗ, thứ tự quét → giá trị nhìn trước, định lý cải thiện → lặp chính sách, dừng hữu hạn, chính sách ổn định thỏa phương trình tối ưu, Định lý 03.17 cho tối ưu và tồn tại nghiệm → $T_*$ co → lặp giá trị → lặp chính sách tổng quát → quy hoạch động bất đồng bộ.
- Giới hạn: cần $p$ đầy đủ; mỗi lượt quét tốn $O(n^2m)$ với mô hình đặc, $O(nmd)$ khi mỗi cặp $(s,a)$ có tối đa $d$ trạng thái kế tiếp; số lượt quét tăng như $1/(1-\gamma)$; mọi bảo đảm thuộc về MDP hữu hạn đã cho, không thuộc về môi trường liên tục mà MDP đó xấp xỉ (lời nguyền số chiều, Sutton và Barto §4.7).

**Liên kết trên mỗi trang** (bài học Bài 01): mỗi trang nội dung có một câu nối ≤ 12 từ nêu kết quả được thừa hưởng và nhu cầu mới, tính vào mật độ. Storyboard ghi câu này cho từng trang. Trang chiếu giữ đúng mức chắc chắn của ghi chú (một kết quả có giả thiết trong ghi chú không được viết như kết quả không điều kiện trên trang).

**Lệch P1 so với deck nguồn** (ghi vào `review-log.md`, danh sách lệch):
- ví dụ chung đổi từ mô hình hai trạng thái (tr. 17–21) sang xe đua của Bài 02–03 (TB25; mục 3); dãy năm ô (tr. 25–28) chỉ còn một hình kết quả cho thứ tự quét ở mạch 3, không chạy tay;
- tr. 4–10 (ôn MDP, phương trình Bellman, $v_*$, phương trình tối ưu, Định lý 1 tồn tại) chỉ còn "Nhắc lại:" vì Bài 03 đã có; phần tồn tại được chứng minh lại ở mạch 4 bằng lặp chính sách, sửa chỗ chứng minh vòng quanh của tr. 9 (`phan-tich-nguon.md` 6a.2);
- thứ tự theo Sutton và Barto chương 4 và NT-RL-14: đánh giá → cải tiến của đánh giá → cải thiện, lặp chính sách → lặp giá trị → lặp chính sách tổng quát, bất đồng bộ; tính co của $T_*$ (tr. 30–32) chuyển vào mạch 5 ngay trước lặp giá trị, hội tụ của lặp chính sách (tr. 33) vào mạch 4;
- bổ sung bốn chỗ deck nguồn thiếu (`phan-tich-nguon.md` 6a): tính co của $T_\pi$ (tr. 31); ngưỡng dừng gắn với sai số (tr. 24, 34); quy tắc phá hòa trong cải thiện (tr. 20, 33); phân biệt "tại chỗ" (mạch 3) với "bất đồng bộ" (mạch 5) (tr. 15);
- tr. 13 "Ba ý tưởng then chốt" thành sơ đồ neo; tr. 29 "thường ít vòng hơn" chỉ giữ dưới dạng số đo của ví dụ chung và CartPole, không thành khẳng định chung;
- tr. 35–37 CartPole thu về một trang so sánh và giới hạn ở mạch 5 và hai tình huống của ghi chú.

### Mạch 1. Mở đầu (khung NT11; mã `L04-A`, 9 trang)

Không có trang tiêu đề mạch (NT-RL-18: chỉ mạch 2–6). Câu chuyện: Bài 03 cho $v_\pi$ bằng giải hệ và kiểm được một ứng viên tối ưu; hai bài toán của Bài 04 là tính $v_\pi$ không cần giải hệ và tìm ứng viên đó không cần liệt kê.

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | A01 | (bìa) | luận điểm 1.1 | — |
| 2 | A02 | Tiên quyết và quy ước | "Nhắc lại:" Định lý 03.5 (Bellman kỳ vọng), Định lý 03.10 (nghiệm duy nhất khi $\gamma<1$), Định nghĩa 03.16 (tham lam, phá hòa), Định lý 03.17 (chứng nhận); "Ký hiệu:" $\mathcal S$, $n$, $m$, $p(s',r\mid s,a)$, bảng $V$, $\lVert\cdot\rVert_\infty$ | — |
| 3 | A03 | Mục tiêu học tập | bảng 1.3 | — |
| 4 | A04 | Nội dung | sơ đồ neo năm khối + "Tổng kết" | `anchor-chain-deck.svg` |
| 5 | A05 | Vấn đề trung tâm | hộp "Câu hỏi:" 1.1 | — |
| 6 | A06 | Xe đua: mô hình đã biết | đồ thị hai trạng thái, bảng $p$, $r$ của Ví dụ 03.1; $\gamma=\tfrac12$; năm chính sách đã đánh giá ở Bài 03 | `racing-mdp-deck.svg` (chép từ `img/lec-03/`) |
| 7 | A07 | Hai bài toán khi biết mô hình | (1) đánh giá $\pi_1$; (2) tìm $\pi_*$. Giới hạn của Bài 03 bằng số: một hệ $n^3$ cho mỗi chính sách; xe đua $2^2=4$ chính sách tất định, CartPole rời rạc hóa $2^{324}$; "Câu hỏi:" mạch 1 (dưới đây) | `two-problems-deck.svg` |
| 8 | A08 | Ứng dụng: MDP hữu hạn có mô hình | bảo trì mặt đường Arizona (Golabi và cộng sự 1982: mô hình Markov của độ xuống cấp, mạng 7 400 dặm); thay động cơ xe buýt (Rust 1987: quyết định thay theo số dặm, nghiệm điểm bất động của phương trình Bellman); một dòng giới hạn: hơn 6 000 tài xế của Schneider phải dùng quy hoạch động xấp xỉ (Simão và cộng sự 2009) | `applications-dp-deck.svg` |
| 9 | A09 | Khung chung | đối tượng, giả thiết, chuỗi định nghĩa → kết quả → phương pháp (mục 2, "Khung chung"); dạng bảng ba cột | — |

- **Câu vào:** bìa. **Câu ra** (A09): "Bài toán 1 trước: tính $v_\pi$ chỉ bằng phép tính vế phải."
- **Câu hỏi:** (A07) "Liệt kê để tìm chính sách tối ưu của CartPole rời rạc hóa cần giải bao nhiêu hệ $324\times324$?" Trả lời trên mặt trang bằng một dòng: $2^{324}$ hệ, mỗi hệ cỡ $324^3\approx3{,}4\cdot10^7$ phép tính.
- **Ví dụ của mạch** (NT23): không có ví dụ tính tay; xe đua chỉ được nêu dữ liệu.
- **Ghi chú:** `## 1. Hai bài toán khi biết mô hình` (≈ 1 050 từ): đoạn mở (≈ 120: kết quả thừa hưởng, bài toán, hình sơ đồ neo); `### 1.1 Xe đua và giới hạn của giải hệ` (≈ 450: Ví dụ 04.1 nhắc dữ liệu và năm giá trị đã biết; hai bài toán; chi phí và số chính sách); `### 1.2 Ứng dụng` (≈ 380: ba ứng dụng có nguồn, mỗi ứng dụng nêu trạng thái, hành động, mô hình và cách giải; chỉ nêu điều tóm tắt hoặc bài báo xác nhận, mục 8 rủi ro 6); "Câu hỏi tự kiểm tra" (≈ 100).
- **Bỏ** so với bản cũ: §1.1 "Mô hình hai trạng thái và lợi tức" (387 từ, thay bằng xe đua); bảng ký hiệu dài (644 → ≈ 250 từ, ≤ 15 dòng, GC-RL-6).

### Mạch 2. Đánh giá chính sách lặp (bài toán 1, vòng đủ; mã `L04-B`, 14 trang)

Câu chuyện: phương trình Bellman kỳ vọng đọc như phương trình điểm bất động $v_\pi=T_\pi v_\pi$; $T_\pi$ co với hệ số $\gamma$ theo chuẩn cực đại, nên lặp $T_\pi$ từ bảng bất kỳ hội tụ về $v_\pi$ với tốc độ $\gamma^k$; phần dư cho biết khi nào dừng.

Trang tiêu đề `L04-B00`, `id="mach-2"`: "2." + h2 "Đánh giá chính sách lặp" + `p.strand-keys` "toán tử $T_\pi$ · chuẩn cực đại · tính co · phần dư · lượt quét".

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | B00 | Đánh giá chính sách lặp | tiêu đề mạch | `anchor-chain-l2.svg` |
| 2 | B01 | Phương trình Bellman là phương trình điểm bất động | Định nghĩa 04.1 ($T_\pi$), công thức có `\underbrace` ba số hạng: xác suất chọn, phần thưởng một bước, giá trị kế tiếp chiết khấu; "Nhắc lại:" Định lý 03.5 cho $v_\pi=T_\pi v_\pi$ | — |
| 3 | B02 | Ý tưởng: lặp vế phải | một cập nhật tính tay: $T_{\pi_1}(0;0)$ tại M: $2+\tfrac12(\tfrac12\cdot0+\tfrac12\cdot0)=2$; tại N: $1$; sai số $\tfrac72\to\tfrac32$ | `one-step-backup-deck.svg` |
| 4 | B03 | Chuẩn cực đại và ánh xạ co | Định nghĩa 04.2; số: $U=(4;0)$, $V=(0;0)$, $\lVert U-V\rVert_\infty=4$, $\lVert T_{\pi_1}U-T_{\pi_1}V\rVert_\infty=1\le2$ | `contraction-pair-deck.svg` |
| 5 | B04 | Mệnh đề: $T_\pi$ đơn điệu và co | Mệnh đề 04.3 (Giả thiết, Kết luận); `\underbrace` cho $\gamma$ và $P_\pi$; "Trực quan." một dòng | — |
| 6 | B05 | Ý tưởng chứng minh: tính co của $T_\pi$ | ba bước: $T_\pi U-T_\pi V=\gamma P_\pi(U-V)$; mỗi hàng của $P_\pi$ không âm, tổng ≤ 1; lấy cực đại theo hàng (trần 50) | — |
| 7 | B06 | Hội tụ từ mọi bảng đầu | Định lý 04.4 (điểm bất động, một dòng) và Hệ quả 04.5: $\lVert V_k-v_\pi\rVert_\infty\le\gamma^k\lVert V_0-v_\pi\rVert_\infty$; phản ví dụ $\gamma=1$, luôn chậm: $T V=V+(1;1)$, không có điểm bất động | `error-halving-deck.svg` |
| 8 | B07 | Phần dư Bellman và chặn sai số | Định nghĩa 04.6, Hệ quả 04.7: $\lVert V-v_\pi\rVert_\infty\le\Delta_\pi(V)/(1-\gamma)$; ngưỡng $\eta=(1-\gamma)\varepsilon$; thế số: $\Delta_{\pi_1}(0)=2$ cho chặn $4\ge\tfrac72$ | — |
| 9 | B08 | Thuật toán ĐÁNH-GIÁ-LẶP | Thuật toán 04.8: hai hàm `QUÉT-ĐỒNG-BỘ(V)`, `ĐÁNH-GIÁ-LẶP(π, η, K)`; ≤ 20 dòng, hai cột | — |
| 10 | B09 | Chạy tay trên $\pi_1$ | bảng $k$ / $V_k(\mathrm M)$ / $V_k(\mathrm N)$ / $\Delta$ / chặn / sai số thật, bốn hàng hiện dần (mục 3, bảng số) | — |
| 11 | B10 | Cài đặt | không mã: hai mảng $V$, $V'$; $P_\pi V$ là tích ma trận–vector; dừng khi $\Delta\le\eta$ hoặc hết $K$, kèm nhãn "đạt ngưỡng" / "hết ngân sách, chưa đạt ngưỡng"; trả về $V$ và $\Delta$ cuối | — |
| 12 | B11 | Hội tụ và chi phí | mỗi lượt quét $O(n^2m)$ (thưa: $O(nmd)$) so với $n^3$ của Thuật toán 03.11; số lượt $k\ge\log\bigl(\Delta_0/((1-\gamma)\varepsilon)\bigr)/\log(1/\gamma)$; xe đua, $\varepsilon=0{,}01$: 9 lượt với $\gamma=\tfrac12$, 70 lượt với $\gamma=0{,}9$ (trần 50) | `sweeps-vs-gamma-deck.svg` |
| 13 | B12 | Câu hỏi: phần dư và sai số | trắc nghiệm, $\gamma=0{,}9$, $\Delta=0{,}03$; phương án $0{,}03$ / $0{,}27$ / $0{,}3$ / $3$; lời giải trên mặt trang (fragment): $0{,}3$; $0{,}27$ là chặn cho bảng sau một lượt nữa | — |
| 14 | B13 | Bài tập: đánh giá lặp cho chính sách chọn đều | đề Bài tập 04.1 (chỉ đề) | — |

- **Câu vào:** "Bài toán 1: tính $v_\pi$ chỉ bằng phép tính vế phải." **Câu ra** (B13): "Mỗi lượt quét đồng bộ chưa dùng giá trị vừa tính."
- **Câu hỏi:** B12, sau ý chính cuối (chi phí, ngưỡng). Hiểu lầm có thật: lấy phần dư làm sai số (Sutton và Barto §4.1 dừng theo $\max_s\lvert V_{k+1}(s)-V_k(s)\rvert$ mà không nêu sai số; `phan-tich-nguon.md` 6a.6).
- **Ví dụ của mạch** (NT23): đánh giá $\pi_1$ từ $(0;0)$; B02 là bước đầu, B07 thế số, B09 bảng đủ. Chọn đều chỉ ở bài tập.
- **Ghi chú:** `## 2. Đánh giá chính sách lặp` (≈ 2 800 từ):
  - đoạn mở (≈ 80);
  - `### 2.1 Phương trình Bellman như phương trình điểm bất động` (≈ 450): Định nghĩa 04.1, Ví dụ 04.2 (một lượt $T_{\pi_1}$);
  - `### 2.2 Tính co của toán tử đánh giá` (≈ 800): Định nghĩa 04.2, Mệnh đề 04.3 (đơn điệu, co; chứng minh), Ví dụ 04.3 (cặp $U$, $V$; hằng số dịch chuyển cho dấu bằng; phản ví dụ $\gamma=1$), Định lý 04.4 (phát biểu, chứng minh ở Đọc thêm), Hệ quả 04.5;
  - `### 2.3 Phần dư và ngưỡng dừng` (≈ 450): Định nghĩa 04.6, Hệ quả 04.7 (chứng minh hai dòng);
  - `### 2.4 Thuật toán và chạy tay` (≈ 450): Thuật toán 04.8, Ví dụ 04.4;
  - `### 2.5 Cài đặt` (≈ 200 + khối ```` ```python fold ```` `bellman_pi`, `residual`, `policy_evaluation`, tên hàm khớp notebook);
  - `### 2.6 Hội tụ và chi phí` (≈ 270): Nhận xét 04.9, Ví dụ 04.5 (9 và 70 lượt);
  - "Câu hỏi tự kiểm tra" (≈ 100).
- **Giữ, rút** từ bản cũ: §1.2 (1 047 → 450), §1.3 (1 559 → 800), §1.4 (1 163 → 1 100 gồm 2.3–2.6); Hệ quả 04.6(c) cũ bỏ, vì trùng Định lý 03.10.

### Mạch 3. Cập nhật tại chỗ và thứ tự quét (cải tiến bài toán 1, vòng rút gọn; mã `L04-C`, 8 trang)

Câu chuyện: lượt quét đồng bộ giữ hai bảng và chưa dùng giá trị vừa tính; ghi đè ngay cho cùng điểm bất động, vẫn co với hệ số $\gamma$, và trên xe đua sai số sau hai lượt giảm từ $0{,}75$ xuống $0{,}625$; thứ tự quét quyết định giá trị mới lan nhanh đến đâu.

Trang tiêu đề `L04-C00`, `id="mach-3"`: "3." + h2 "Cập nhật tại chỗ và thứ tự quét" + `p.strand-keys` "một bảng · ghi đè · thứ tự quét · cùng điểm bất động".

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | C00 | Cập nhật tại chỗ và thứ tự quét | tiêu đề mạch | `anchor-chain-l3.svg` |
| 2 | C01 | Quét đồng bộ bỏ phí giá trị mới | giới hạn bằng số: ở lượt 1, $V_1(\mathrm M)=2$ đã có khi tính N, nhưng N vẫn dùng $V_0(\mathrm M)=0$; ý tưởng và một cập nhật: $V(\mathrm N)\leftarrow1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot0)=\tfrac32$ thay cho $1$ | `two-arrays-vs-one-deck.svg` |
| 3 | C02 | Thuật toán ĐÁNH-GIÁ-TẠI-CHỖ | Thuật toán 04.10: chỉ hàm quét đổi so với Thuật toán 04.8, dòng đổi được tô | — |
| 4 | C03 | Chạy tay: ba cách quét | bảng lượt / đồng bộ / M rồi N / N rồi M, cột sai số: $\tfrac32,\tfrac32,\tfrac32$; $\tfrac34,\tfrac58,\tfrac{11}{16}$; $\tfrac38,\tfrac{33}{128},\tfrac{75}{256}$ (đã thử) | — |
| 5 | C04 | Hội tụ của cập nhật tại chỗ | Mệnh đề 04.11: mỗi lượt tại chỗ là ánh xạ co hệ số $\gamma$, cùng điểm bất động $v_\pi$; "Bảo đảm:" một dòng; ý tưởng chứng minh hai dòng (quy nạp theo thứ tự quét) (trần 50) | — |
| 6 | C05 | Thứ tự quét trên dãy năm ô | Nhận xét 04.12; hình kết quả (không chạy tay): quét ngược từ ô đích lan giá trị trong một lượt, quét xuôi cần bốn lượt (deck nguồn tr. 25–28; số do vai c kiểm) | `chain-five-order-deck.svg` |
| 7 | C06 | Câu hỏi: thứ tự quét | "Với thứ tự N rồi M, lượt 1 cho $V(\mathrm M)$ bằng bao nhiêu?" Lời giải trên mặt trang: $V(\mathrm N)=1$, rồi $V(\mathrm M)=2+\tfrac12(\tfrac12\cdot0+\tfrac12\cdot1)=\tfrac94$ | — |
| 8 | C07 | Bài tập: đánh giá tại chỗ | đề Bài tập 04.3 (chỉ đề) | — |

- **Câu vào:** "Mỗi lượt quét đồng bộ chưa dùng giá trị vừa tính." **Câu ra** (C07): "Bài toán 2: dùng $v_\pi$ để tìm chính sách tốt hơn."
- **Câu hỏi:** C06, sau ý chính cuối (thứ tự quét).
- **Ví dụ của mạch** (NT23): đánh giá tại chỗ $\pi_1$ hai thứ tự (C01 bước đầu, C03 bảng đủ). Dãy năm ô chỉ là hình kết quả (`luat-co-dinh.md`: ví dụ phụ chỉ dưới dạng hình kết quả).
- **Phân biệt** "tại chỗ" với "bất đồng bộ" (deck nguồn tr. 15 lẫn hai khái niệm): mạch 3 giữ quét đủ mọi trạng thái mỗi lượt, chỉ đổi chỗ đọc giá trị; lịch bất kỳ để ở mạch 5.
- **Ghi chú:** `## 3. Cập nhật tại chỗ và thứ tự quét` (≈ 1 100 từ): đoạn mở (≈ 60); `### 3.1 Dùng ngay giá trị vừa tính` (≈ 480: giới hạn, Thuật toán 04.10, Ví dụ 04.6); `### 3.2 Hội tụ và thứ tự quét` (≈ 460: Mệnh đề 04.11 có chứng minh, Nhận xét 04.12, Ví dụ 04.7 dãy năm ô dạng kết quả); "Câu hỏi tự kiểm tra" (≈ 100).
- **Lấy từ** bản cũ: §5.2 (1 236 → 480 cho phần tại chỗ; phần bất đồng bộ sang mạch 5), §4.5 dãy năm ô (546 → 150).

### Mạch 4. Lặp chính sách (bài toán 2, vòng đủ; mã `L04-D`, 15 trang)

Câu chuyện: Định lý 03.17 kiểm một ứng viên nhưng không chỉ cách tìm; từ $v_\pi$, đổi sang hành động tham lam ở mọi trạng thái không làm giá trị giảm ở đâu (định lý cải thiện, chứng minh bằng nghịch đảo không âm của Định lý 03.10); xen kẽ đánh giá và cải thiện dừng sau hữu hạn vòng ở một chính sách ổn định, chính sách đó thỏa phương trình Bellman tối ưu và do đó tối ưu; vì vậy phương trình tối ưu có nghiệm.

Trang tiêu đề `L04-D00`, `id="mach-4"`: "4." + h2 "Lặp chính sách" + `p.strand-keys` "giá trị nhìn trước · cải thiện chính sách · chính sách ổn định · dừng hữu hạn".

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | D00 | Lặp chính sách | tiêu đề mạch | `anchor-chain-l4.svg` |
| 2 | D01 | Tìm chính sách tốt hơn từ $v_\pi$ | bài toán 2; "Nhắc lại:" Định nghĩa 03.14 ($v_*$ trên $\Pi$), Định nghĩa 03.16, Định lý 03.17; giới hạn: chứng nhận cần một ứng viên | — |
| 3 | D02 | Ý tưởng: đổi hành động ở một trạng thái | luôn nhanh, $v=(-\tfrac23;-10)$; một cập nhật: $Q(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot(-\tfrac23)=\tfrac23>-\tfrac23=v(\mathrm M)$ | `lookahead-switch-deck.svg` |
| 4 | D03 | Giá trị nhìn trước | Định nghĩa 04.13 ($Q_V$, `\underbrace` hai số hạng); bảng $Q_{v_{\pi_{\mathrm{nh}}}}$: $\tfrac23$, $-\tfrac23$, $-\tfrac53$, $-10$; tham lam cho luôn chậm | — |
| 5 | D04 | Định lý cải thiện chính sách | Định lý 04.14 (Giả thiết: $\sum_a\pi'(a\mid s)Q_{v_\pi}(s,a)\ge v_\pi(s)$ với mọi $s$; Kết luận: $v_{\pi'}\ge v_\pi$, chặt ở $s$ nếu chặt ở $s$); thế số: $v_{\pi_{\mathrm{ch}}}=(2;2)\ge(-\tfrac23;-10)$; phản ví dụ một dòng: đổi $\pi_1$ sang chậm ở M, nơi $Q=\tfrac{11}4<\tfrac72$, cho $(2;2)$, giảm ở cả hai trạng thái | — |
| 6 | D05 | Ý tưởng chứng minh: cải thiện chính sách | $v_{\pi'}-v_\pi=(I-\gamma P_{\pi'})^{-1}\bigl(T_{\pi'}v_\pi-v_\pi\bigr)$; ma trận nghịch đảo là $\sum_k\gamma^kP_{\pi'}^k\ge0$ (Định lý 03.10); vế phải không âm (trần 50) | — |
| 7 | D06 | Thuật toán LẶP-CHÍNH-SÁCH | Thuật toán 04.15: hàm `ĐÁNH-GIÁ(π)` (Thuật toán 03.11 hoặc 04.8), `CẢI-THIỆN-THAM-LAM(V, π)` giữ hành động cũ khi hòa, vòng lặp đến khi không đổi; ≤ 20 dòng, hai cột | — |
| 8 | D07 | Chạy tay từ luôn nhanh | bảng vòng / $\pi$ / $v_\pi$ / $Q_{v_\pi}$ / chính sách mới, ba hàng hiện dần: luôn nhanh → luôn chậm → $\pi_1$ → ổn định | — |
| 9 | D08 | Cài đặt | không mã: đánh giá chính xác (giải hệ) hay gần đúng (Thuật toán 04.8 với ngưỡng); so sánh có dung sai khi xét hòa; kiểm ổn định bằng mảng hành động; ngân sách $I_{\max}$, nhãn "ổn định" / "chưa chứng nhận" | — |
| 10 | D09 | Dừng sau hữu hạn vòng | Mệnh đề 04.17: mỗi vòng chưa dừng tăng chặt giá trị ở ít nhất một trạng thái, nên không chính sách tất định nào lặp lại; số vòng ≤ $\prod_s\lvert\mathcal A(s)\rvert$; quy tắc phá hòa cần cho bước dừng | `policy-lattice-path-deck.svg` |
| 11 | D10 | Chính sách ổn định là tối ưu | Định lý 04.18: ổn định ⇒ $v_\pi=T_*v_\pi$ ⇒ tối ưu (Định lý 03.17); phương trình tối ưu có nghiệm; có chính sách tất định tối ưu; thế số: $Q_{v_{\pi_1}}=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$, cực đại ở M là $\tfrac72$, ở N là $\tfrac52$ | — |
| 12 | D11 | Ý tưởng chứng minh: tồn tại chính sách tối ưu | ba bước: dừng hữu hạn (Mệnh đề 04.17); ổn định cho $T_*v_\pi=T_\pi v_\pi=v_\pi$; Định lý 03.17 (trần 50) | — |
| 13 | D12 | Chi phí mỗi vòng | mỗi vòng = một đánh giá ($n^3$ hoặc $k$ lượt quét) + một cải thiện $O(n^2m)$; số đo: xe đua ba lần đánh giá; CartPole rời rạc hóa sáu vòng, số ô đổi hành động $173,87,23,10,1,0$ (notebook) | `pi-changes-cartpole-deck.svg` |
| 14 | D13 | Câu hỏi: vòng đầu từ chọn đều | trắc nghiệm, phương án $\pi_1$ / luôn chậm / luôn nhanh / $\pi_2$; hiểu lầm: chọn theo phần thưởng tức thời (nhanh ở M có $r=2$); lời giải trên mặt trang: $Q_{v_{\pi_{\mathrm{deu}}}}=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$, tham lam cho luôn chậm | — |
| 15 | D14 | Bài tập: lặp chính sách từ chọn đều | đề Bài tập 04.4 (chỉ đề) | — |

- **Câu vào:** "Bài toán 2: dùng $v_\pi$ để tìm chính sách tốt hơn." **Câu ra** (D14): "Mỗi vòng đánh giá đến hội tụ, dù chính sách đã đổi sớm."
- **Câu hỏi:** D13, sau ý chính cuối (chi phí).
- **Ví dụ của mạch** (NT23): lặp chính sách từ luôn nhanh (D02 bước đầu, D03 bảng $Q$, D07 bảng đủ, D10 kiểm ổn định).
- **Ghi chú:** `## 4. Lặp chính sách` (≈ 2 600 từ):
  - đoạn mở (≈ 80);
  - `### 4.1 Giá trị nhìn trước và cải thiện một trạng thái` (≈ 420): Định nghĩa 04.13, Ví dụ 04.8;
  - `### 4.2 Định lý cải thiện chính sách` (≈ 650): Định lý 04.14 có chứng minh qua chuỗi Neumann, phản ví dụ đổi sai hướng;
  - `### 4.3 Thuật toán và chạy tay` (≈ 480): Thuật toán 04.15 (hàm con `CẢI-THIỆN-THAM-LAM`), Ví dụ 04.9;
  - `### 4.4 Cài đặt` (≈ 200 + khối fold `lookahead`, `greedy_keep_ties`, `policy_iteration`);
  - `### 4.5 Dừng hữu hạn và tính tối ưu` (≈ 670): Định nghĩa 04.16, Mệnh đề 04.17, Định lý 04.18 có chứng minh, Nhận xét 04.19 (chi phí; đánh giá gần đúng);
  - "Câu hỏi tự kiểm tra" (≈ 100).
- **Lấy từ** bản cũ: §2.1–2.2 (1 844 → 1 070), §3.1–3.3 (2 249 → 1 350); Định nghĩa 04.12 cũ bỏ (trùng Định nghĩa 03.16), Định nghĩa 04.19 cũ bỏ (lệch Định nghĩa 03.14 về $\Pi$ và $q_*$; chỉ nhắc lại), Định lý 04.20 cũ thành một bước của Định lý 04.18.

### Mạch 5. Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ (cải tiến bài toán 2, vòng rút gọn; mã `L04-E`, 15 trang)

Câu chuyện: trên xe đua, đánh giá luôn chậm tới sai số $0{,}01$ cần 9 lượt quét, nhưng chính sách tham lam đã là $\pi_1$ sau một lượt; một lượt rồi cải thiện ngay là một lần áp dụng $T_*$; $T_*$ co với hệ số $\gamma$, nên lặp giá trị hội tụ về $v_*$ và phần dư tối ưu cho ngưỡng dừng; lặp chính sách và lặp giá trị là hai đầu của lặp chính sách tổng quát; lịch cập nhật bất kỳ vẫn hội tụ khi mọi trạng thái được cập nhật vô hạn lần.

Trang tiêu đề `L04-E00`, `id="mach-5"`: "5." + h2 "Lặp giá trị và quy hoạch động bất đồng bộ" + `p.strand-keys` "toán tử $T_*$ · lặp giá trị · lặp chính sách tổng quát · lịch cập nhật".

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | E00 | Lặp giá trị và quy hoạch động bất đồng bộ | tiêu đề mạch | `anchor-chain-l5.svg` |
| 2 | E01 | Đánh giá đến hội tụ ở mỗi vòng là thừa | giới hạn bằng số: từ $v_{\pi_{\mathrm{nh}}}$, 9 lượt quét để đánh giá luôn chậm tới $0{,}01$, chính sách tham lam đã là $\pi_1$ sau lượt 1 (đã thử); ý tưởng và một cập nhật: $V(\mathrm M)\leftarrow\max\{\tfrac23,-\tfrac23\}=\tfrac23$ | `pi-vs-vi-sweeps-deck.svg` |
| 3 | E02 | Toán tử Bellman tối ưu và tính co | Định nghĩa 04.20 ($T_*$, $\Delta_*$, `\underbrace` cho $\max$); Mệnh đề 04.21: (a) $\lvert\max f-\max g\rvert\le\max\lvert f-g\rvert$, (b) $T_*$ đơn điệu, co hệ số $\gamma$ | `max-gap-deck.svg` |
| 4 | E03 | Thuật toán LẶP-GIÁ-TRỊ | Thuật toán 04.22: dòng đổi so với Thuật toán 04.8 ($\max$ thay trung bình) được tô; trích chính sách tham lam ở cuối | — |
| 5 | E04 | Chạy tay từ giá trị của luôn nhanh | bảng $k$ / $V_k$ / hành động đạt cực đại / $\Delta_*$ / sai số, bốn hàng: $(-\tfrac23;-10)$, $(\tfrac23;-\tfrac53)$, $(\tfrac74;\tfrac34)$, $(\tfrac{21}8;\tfrac{13}8)$ | — |
| 6 | E05 | Hội tụ và điều kiện dừng | Hệ quả 04.23: (a) $v_*$ là nghiệm duy nhất của $V=T_*V$; (b) $\lVert V_k-v_*\rVert_\infty\le\gamma^k\lVert V_0-v_*\rVert_\infty$; (c) $\lVert V-v_*\rVert_\infty\le\Delta_*(V)/(1-\gamma)$; thế số ở $V_1$: $\Delta_*=\tfrac{29}{12}$, chặn $\tfrac{29}6\ge\tfrac{25}6$ (trần 50) | — |
| 7 | E06 | So sánh lặp chính sách và lặp giá trị | Nhận xét 04.24; bảng Phương pháp / mỗi vòng / xe đua / CartPole / dừng: lặp chính sách 6 vòng, lặp giá trị 736 lượt quét (notebook, $\gamma=0{,}99$); không khẳng định chung "ít vòng hơn" | — |
| 8 | E07 | Lặp chính sách tổng quát | Định nghĩa 04.25; hình hai mũi tên đánh giá ↔ cải thiện; ba điểm: đánh giá đủ (lặp chính sách), một lượt (lặp giá trị), $\ell$ lượt (lặp chính sách cải biên, Đọc thêm) | `gpi-loop-deck.svg` |
| 9 | E08 | Quy hoạch động bất đồng bộ | Thuật toán 04.26 (lịch $\sigma_t$ chọn trạng thái) và Định lý 04.27 (Giả thiết: mỗi trạng thái được chọn vô hạn lần; Kết luận: $V_t\to v_*$; cùng lập luận cho $T_\pi$) (trần 50) | — |
| 10 | E09 | Lịch bỏ sót một trạng thái | phản ví dụ: chỉ cập nhật M, $V(\mathrm N)=0$ giữ nguyên: $V(\mathrm M)\to\tfrac83\ne\tfrac72$ (đã thử) | `async-skip-deck.svg` |
| 11 | E10 | Mô hình rời rạc hóa của CartPole | giới hạn: các bảo đảm thuộc về MDP 324 ô ước lượng từ mẫu, không thuộc về CartPole; số đo của notebook cho chính sách tìm được (mục 3, Tình huống 04.1) | — |
| 12 | E11 | Câu hỏi: lịch nào không bảo đảm hội tụ? | phương án: M, N luân phiên / chọn ngẫu nhiên đều mỗi bước / chỉ M / M 100 lần rồi chỉ N; đáp: hai phương án sau; hiểu lầm: "đã cập nhật nhiều lần là đủ" | — |
| 13 | E12 | Bài tập: lặp giá trị và ngưỡng dừng | đề Bài tập 04.5 (chỉ đề) | — |
| 14 | E13 | Bài tập tổng hợp: chi phí mỗi bước | đề Bài tập 04.6: mọi phần thưởng trừ $c=13$, lặp chính sách từ $\pi_1$ | — |
| 15 | E14 | Bài tập tổng hợp: chi phí mỗi bước, lời giải | "Lời giải:" hiện dần: $v_{\pi_1}=(-\tfrac{45}2;-\tfrac{47}2)$, $Q=(-\tfrac{93}4;-\tfrac{45}2;-\tfrac{47}2;-23)$ → luôn nhanh; $v=(-\tfrac{67}3;-23)$, $Q=(-\tfrac{139}6;-\tfrac{67}3;-\tfrac{70}3;-23)$ → ổn định; luôn nhanh tối ưu khi $c=13$ (đã thử) | — |

- **Câu vào:** "Mỗi vòng đánh giá đến hội tụ, dù chính sách đã đổi sớm." **Câu ra** (E14): "Sáu kết quả, bốn thuật toán, một điều kiện $\gamma<1$."
- **Câu hỏi:** E11, sau ý chính cuối (lịch, giới hạn). Bài tổng hợp có lời giải trên mặt trang ở cuối mạch nội dung cuối (`luat-co-dinh.md`).
- **Ví dụ của mạch** (NT23): lặp giá trị từ $v_{\pi_{\mathrm{nh}}}$ (E01 bước đầu, E04 bảng, E05 thế số). Lịch bỏ sót và bài tổng hợp là kết quả một dòng hoặc bài tập. Lặp giá trị từ $(0;0)$ chỉ được nêu một dòng ở ghi chú (trùng đánh giá $\pi_1$, vì hành động đạt cực đại là $\pi_1$ ngay từ đầu; mục 8, rủi ro 1).
- **Ghi chú:** `## 5. Lặp giá trị, lặp chính sách tổng quát và quy hoạch động bất đồng bộ` (≈ 2 400 từ):
  - đoạn mở (≈ 80);
  - `### 5.1 Gộp cải thiện vào một lượt quét` (≈ 350: giới hạn bằng số, Ví dụ 04.10);
  - `### 5.2 Toán tử Bellman tối ưu và tính co` (≈ 520: Định nghĩa 04.20, Mệnh đề 04.21 có chứng minh);
  - `### 5.3 Thuật toán lặp giá trị` (≈ 560: Thuật toán 04.22, chạy tay trong Ví dụ 04.10, Hệ quả 04.23 có chứng minh; khối fold `value_iteration`);
  - `### 5.4 Lặp chính sách tổng quát` (≈ 300: Nhận xét 04.24, Định nghĩa 04.25);
  - `### 5.5 Quy hoạch động bất đồng bộ` (≈ 500: Thuật toán 04.26, Định lý 04.27 có chứng minh ba ý, Ví dụ 04.11 lịch bỏ sót, Nhận xét 04.28);
  - "Câu hỏi tự kiểm tra" (≈ 100).
- **Lấy từ** bản cũ: §4.1–4.4 (2 307 → 1 430), §5.1 (308 → gộp vào Nhận xét 04.9), §5.2 phần bất đồng bộ (→ 500), §5.3 (384 → 300), §5.4 CartPole (1 674 → Tình huống 04.1, ≈ 450), §4.3 "Tồn tại chính sách tối ưu" (762 → Định lý 04.18 ở mạch 4 và Định lý 04.29 ở Đọc thêm).

### Mạch 6. Tổng kết (mã `L04-G`, 8 trang)

Trang tiêu đề `L04-G00`, `id="mach-6"`: "6." + h2 "Tổng kết" + `p.strand-keys` "điểm bất động · tính co · cải thiện · lịch cập nhật". Không khái niệm mới (TB32, NT15).

| # | Mã | Tiêu đề | Nội dung chính |
|---|---|---|---|
| 1 | G00 | Tổng kết | tiêu đề mạch; sơ đồ neo đủ năm khối, mỗi khối một dòng giới hạn |
| 2 | G01 | Kết quả chính | bảng `Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán`: Mệnh đề 04.3, Hệ quả 04.7, Định lý 04.14, Định lý 04.18, Mệnh đề 04.21, Định lý 04.27 |
| 3 | G02 | Bốn thuật toán | bảng `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Điều kiện dừng`: ĐÁNH-GIÁ-LẶP, ĐÁNH-GIÁ-TẠI-CHỖ, LẶP-CHÍNH-SÁCH, LẶP-GIÁ-TRỊ (bất đồng bộ một dòng) |
| 4 | G03 | Điều kiện hội tụ | bảng `Phương pháp | Giả thiết không được bỏ | Kết luận` (MDP hữu hạn, $\gamma<1$, $p$ đúng, lịch đủ) |
| 5 | G04 | Vấn đề trung tâm | câu trả lời có điều kiện cho cả bài: lặp $T_\pi$ cho $v_\pi$; xen kẽ đánh giá và cải thiện, hoặc lặp $T_*$, cho $\pi_*$; điều kiện $\gamma<1$, mô hình đúng; nguồn ở ghi chú diễn giả |
| 6 | G05 | Câu hỏi tự kiểm tra | "Câu hỏi: trả lời và nêu kết quả đã dùng." + 3 câu ngắn |
| 7 | G06 | Bài tập về nhà | bảng `Mục | Bài tập` theo mạch cấp kiến thức cuối (mục 7); dòng "Ghi chú bài giảng · Bài tập" |
| 8 | G07 | Tài liệu tham khảo | Sutton và Barto §4.1–4.7; Szepesvári §2.3–2.4; Bertsekas (2020); Golabi và cộng sự (1982); Rust (1987); Simão và cộng sự (2009); deck nguồn; một dòng nối Bài 05 |

- **Ghi chú:** `## Tình huống áp dụng và ứng dụng` (≈ 800), `## Tóm tắt chương` (≈ 450), `## Bài tập củng cố` (≈ 900), mục 4.

### Tổng số trang và thời gian

| Mạch | Trang | Phút (dự kiến) |
|---|---:|---:|
| 1. Mở đầu | 9 | 12 |
| 2. Đánh giá chính sách lặp | 14 | 27 |
| 3. Cập nhật tại chỗ và thứ tự quét | 8 | 13 |
| 4. Lặp chính sách | 15 | 28 |
| 5. Lặp giá trị và quy hoạch động bất đồng bộ | 15 | 28 |
| 6. Tổng kết | 8 | 12 |
| **Tổng** | **69** | **120** |

69 ≤ 70 ≤ 72 (`luat-co-dinh.md`). Dự phòng 1–3 trang cho tách trang vượt mật độ ở G3; trang nào thêm phải bớt một trang khác trong cùng mạch.

### Phân loại chủ đề (`note-topic-id`, bốn nhóm; chỉ ở đây, không thành mục của ghi chú)

Bốn khái niệm cốt lõi (GC18, hai đến bốn mỗi chương): tính co của $T_\pi$; đánh giá chính sách lặp với ngưỡng theo phần dư; định lý cải thiện chính sách cùng lặp chính sách; $T_*$ cùng lặp giá trị. Mỗi khái niệm cốt lõi có đủ thành phần GC18, ví dụ và phản ví dụ cạnh phát biểu (GC9, GC10).

| `note-topic-id` | Chủ đề | Nhóm | Mục ghi chú | Mạch |
|---|---|---|---|---|
| `lec-04-topic-01` | Hai bài toán khi biết mô hình, giới hạn của giải hệ | cầu nối | §1.1 | 1 |
| `lec-04-topic-02` | Ứng dụng: MDP hữu hạn có mô hình | bổ sung | §1.2 | 1 |
| `lec-04-topic-03` | $T_\pi$, chuẩn cực đại, tính đơn điệu và tính co | cốt lõi | §2.1–2.2 | 2 |
| `lec-04-topic-04` | Phần dư, ngưỡng dừng, đánh giá chính sách lặp | cốt lõi | §2.3–2.6 | 2 |
| `lec-04-topic-05` | Cập nhật tại chỗ và thứ tự quét | bổ sung | §3 | 3 |
| `lec-04-topic-06` | Giá trị nhìn trước, định lý cải thiện, lặp chính sách, tồn tại chính sách tối ưu | cốt lõi | §4 | 4 |
| `lec-04-topic-07` | $T_*$, lặp giá trị, chặn theo phần dư tối ưu | cốt lõi | §5.1–5.3 | 5 |
| `lec-04-topic-08` | Lặp chính sách tổng quát | cầu nối | §5.4 | 5 |
| `lec-04-topic-09` | Quy hoạch động bất đồng bộ, lịch bỏ sót | bổ sung | §5.5 | 5 |
| `lec-04-topic-10` | CartPole rời rạc hóa; vi phạm giả thiết mô hình | bổ sung | Tình huống | 5 |
| `lec-04-topic-11` | Banach, chính sách phụ thuộc lịch sử, lặp chính sách cải biên, chặn Singh–Yee, $\gamma=1$ | đọc thêm | Đọc thêm | — |

Mã cũ `lec-04-part-01` … `lec-04-part-13` bỏ (không trang nào ngoài Bài 04 dẫn; vai a đã kiểm bằng `grep -rln "lec-04-part" 2627-1`: chỉ có trong ghi chú Bài 04 và tệp kế hoạch của Bài 04).

### Danh sách SVG (`img/lec-04/`)

Mọi hình có `role="img"`, `<title>`, `<desc>`, nhãn ≤ 5 âm tiết đặt trên phần tử, phần thay đổi được tô (NT25, NT30). Hình được vẽ trước khi viết deck (bài học Bài 02); hình nhiều lớp dùng tệp `-base`/`-l1`/… như Bài 03.

| Tệp | Trang | Ghi chú | Nội dung |
|---|---|---|---|
| `anchor-chain-deck.svg` (+ `-l2` … `-l5`, `-summary`) | A04, B00–E00, G00 | ghi chú §1 (bản `anchor-chain.svg`) | năm khối sơ đồ neo; bản thu nhỏ tô khối của mạch; bản tổng kết có dòng giới hạn |
| `racing-mdp-deck.svg` | A06 | §1.1 | chép từ `img/lec-03/` (cùng dữ liệu), không vẽ lại |
| `two-problems-deck.svg` | A07 | — | hai hộp: đầu vào $p,\pi$ → $v_\pi$; đầu vào $p$ → $\pi_*$; dưới mỗi hộp chi phí Bài 03 |
| `applications-dp-deck.svg` | A08 | §1.2 | ba ô ứng dụng: trạng thái, hành động, quy mô (chỉ số có nguồn) |
| `one-step-backup-deck.svg` | B02 | §2.1 | cây một bước của $\pi_1$ từ M và N với $V_0=0$, số trên cạnh |
| `contraction-pair-deck.svg` | B03 | §2.2 | hai cột thanh: $\lvert U-V\rvert$ theo trạng thái (4; 0) và $\lvert TU-TV\rvert$ (1; 1), đường $\gamma\lVert U-V\rVert=2$ |
| `error-halving-deck.svg` | B06 | §2.2 | sai số $\lVert V_k-v_{\pi_1}\rVert$, $k=0..4$, cột thật và đường $\gamma^k\cdot\tfrac72$ |
| `sweeps-vs-gamma-deck.svg` | B11 | §2.6 | số lượt quét tới $\varepsilon=0{,}01$ theo $\gamma$ (vai c tính bảng; $\gamma=\tfrac12$: 9, $0{,}9$: 70) |
| `two-arrays-vs-one-deck.svg` | C01 | §3.1 | quét đồng bộ hai mảng / tại chỗ một mảng, mũi tên đọc giá trị mới tô màu |
| `chain-five-order-deck.svg` | C05 | §3.2 | dãy năm ô, giá trị sau một lượt quét ngược và sau từng lượt quét xuôi (số do vai c) |
| `lookahead-switch-deck.svg` | D02 | §4.1 | cây nhìn trước từ M theo $v_{\pi_{\mathrm{nh}}}$: hai nhánh $\tfrac23$ và $-\tfrac23$, nhánh tốt hơn tô |
| `policy-lattice-path-deck.svg` | D09 | §4.5 | bốn chính sách tất định trong mặt phẳng $(v(\mathrm M),v(\mathrm N))$, đường đi luôn nhanh → luôn chậm → $\pi_1$ (dựng từ `policy-square-deck.svg` của Bài 03) |
| `pi-changes-cartpole-deck.svg` | D12 | Tình huống 04.1 | cột số ô đổi hành động theo vòng: 173, 87, 23, 10, 1, 0 (notebook) |
| `pi-vs-vi-sweeps-deck.svg` | E01 | §5.1 | sai số tới $v_{\pi_{\mathrm{ch}}}$ theo lượt và thời điểm chính sách tham lam thành $\pi_1$ (lượt 1) |
| `max-gap-deck.svg` | E02 | §5.2 | hai hàm theo hành động, khoảng cách hai cực đại ≤ khoảng cách lớn nhất |
| `gpi-loop-deck.svg` | E07 | §5.4 | vòng đánh giá ↔ cải thiện; ba điểm dừng đánh giá: đủ, $\ell$ lượt, một lượt |
| `async-skip-deck.svg` | E09 | §5.5 | $V_t(\mathrm M)$ theo $t$ khi chỉ cập nhật M: tiến tới $\tfrac83$, đường $v_*(\mathrm M)=\tfrac72$ |

17 tệp chính (không kể lớp). Không ảnh raster (VP10).

## 3. Ví dụ chung: xe đua (Bài 02–03; CS188, Klein và Abbeel)

Một ví dụ, một tham số (TB25): dữ liệu của Ví dụ 03.1, $\gamma=\tfrac12$, không đổi số. Ví dụ phụ duy nhất là dãy năm ô của deck nguồn, chỉ ở hình kết quả C05 (`luat-co-dinh.md`). Mô hình hai trạng thái $\mathrm s_0,\mathrm s_1$ của bản cũ bị bỏ.

| $(s,a)$ | Kết quả | $r$ | $p$ |
|---|---|---:|---:|
| (Mát, chậm) | Mát | $1$ | $1$ |
| (Mát, nhanh) | Mát / Nóng | $2$ | $\tfrac12$ / $\tfrac12$ |
| (Nóng, chậm) | Mát / Nóng | $1$ | $\tfrac12$ / $\tfrac12$ |
| (Nóng, nhanh) | Quá nhiệt (kết thúc) | $-10$ | $1$ |

Chính sách đã đặt tên ở Bài 03: $\pi_1$ (nhanh ở M, chậm ở N); luôn chậm $\pi_{\mathrm{ch}}$; luôn nhanh $\pi_{\mathrm{nh}}$; $\pi_2$ (chậm ở M, nhanh ở N); chọn đều $\pi_{\mathrm{deu}}$.

**Bảng số** (phân số đúng; $\gamma=\tfrac12$ trừ khi ghi khác; "đã thử" = `scratchpad/lec04/g1a/xe_dua4.py`; vai c dựng lại toàn bộ trong `scratchpad/lec04/so-lieu/`):

| Đối tượng | Số | Dùng ở |
|---|---|---|
| $v_{\pi_1}=v_*$, $v_{\pi_{\mathrm{ch}}}$, $v_{\pi_{\mathrm{nh}}}$, $v_{\pi_2}$, $v_{\pi_{\mathrm{deu}}}$ | $(\tfrac72;\tfrac52)$, $(2;2)$, $(-\tfrac23;-10)$, $(2;-10)$, $(\tfrac{24}{17};-\tfrac{84}{17})$ (Bài 03) | A06, D07 |
| đánh giá $\pi_1$ từ $(0;0)$: $V_1..V_4$ | $(2;1)$, $(\tfrac{11}4;\tfrac74)$, $(\tfrac{25}8;\tfrac{17}8)$, $(\tfrac{53}{16};\tfrac{37}{16})$; sai số $\tfrac72,\tfrac32,\tfrac34,\tfrac38,\tfrac3{16}$; phần dư $2,\tfrac34,\tfrac38,\tfrac3{16}$; chặn $4,\tfrac32,\tfrac34,\tfrac38$ (chặt từ $k=1$) | B02, B07, B09 |
| số lượt tới sai số $0{,}01$ | $\gamma=\tfrac12$: 9 lượt (dừng theo phần dư cũng $k=9$, sai số $0{,}00586$); $\gamma=0{,}9$: $v_{\pi_1}=(15{,}5;14{,}5)$, 70 lượt (sai số $0{,}0094$) | B11 |
| cặp co | $U=(4;0)$, $V=0$: $T_{\pi_1}U=(3;2)$, $T_{\pi_1}V=(2;1)$, khoảng cách $1\le2$; $U=(2;2)$: khoảng cách $1=\tfrac12\cdot2$ (dấu bằng) | B03 |
| phản ví dụ $\gamma=1$ | luôn chậm: $T V=V+(1;1)$, không điểm bất động (Ví dụ 03.5) | B06 |
| đánh giá chọn đều | $V_1=(\tfrac32;-\tfrac92)$, $V_2=(\tfrac32;-\tfrac{39}8)$, $V_3=(\tfrac{93}{64};-\tfrac{315}{64})$; sai số $\tfrac{84}{17},\tfrac{15}{34},\tfrac3{34},\tfrac{45}{1088}$; phần dư $\tfrac92,\tfrac38,\tfrac3{64}$ | Bài tập 04.1 |
| tại chỗ $\pi_1$, M rồi N | $(2;\tfrac32)$, $(\tfrac{23}8;\tfrac{67}{32})$, $(\tfrac{415}{128};\tfrac{1195}{512})$; sai số $\tfrac32,\tfrac58,\tfrac{33}{128}$ | C01, C03 |
| tại chỗ $\pi_1$, N rồi M | $(\tfrac94;1)$, $(\tfrac{193}{64};\tfrac{29}{16})$, $(\tfrac{3385}{1024};\tfrac{565}{256})$; sai số $\tfrac32,\tfrac{11}{16},\tfrac{75}{256}$ | C03, C06 |
| lặp chính sách từ luôn nhanh | $Q_{v_{\pi_{\mathrm{nh}}}}=(\tfrac23;-\tfrac23;-\tfrac53;-10)$ → luôn chậm; $Q_{v_{\pi_{\mathrm{ch}}}}=(2;3;2;-10)$ → $\pi_1$; $Q_{v_{\pi_1}}=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ → ổn định; ba lần đánh giá. Thứ tự các thành phần: (M, chậm), (M, nhanh), (N, chậm), (N, nhanh) | D02, D03, D07, D10 |
| lặp chính sách từ chọn đều, từ $\pi_2$ | $Q_{v_{\pi_{\mathrm{deu}}}}=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$ → luôn chậm → $\pi_1$; $Q_{v_{\pi_2}}=(2;0;-1;-10)$ → luôn chậm → $\pi_1$ | D13, Bài tập 04.4 |
| hòa với chi phí $c=\tfrac{25}2$ | $v_{\pi_1}=v_{\pi_{\mathrm{nh}}}=(-\tfrac{43}2;-\tfrac{45}2)$; $Q(\mathrm N,\mathrm{ch})=Q(\mathrm N,\mathrm{nh})=-\tfrac{45}2$: hai chính sách tối ưu, lặp chính sách không phá hòa có thể đổi qua lại mãi (đã thử) | Bài tập 04.11 (S–B 4.4) |
| bài tổng hợp $c=13$ | từ $\pi_1$: $v=(-\tfrac{45}2;-\tfrac{47}2)$ → luôn nhanh; $v=(-\tfrac{67}3;-23)$, ổn định | E13, E14 |
| lặp giá trị từ $v_{\pi_{\mathrm{nh}}}$ | $V_1=(\tfrac23;-\tfrac53)$ (cực đại tại luôn chậm), $V_2=(\tfrac74;\tfrac34)$, $V_3=(\tfrac{21}8;\tfrac{13}8)$ (cực đại tại $\pi_1$ từ $k=1$); sai số $\tfrac{25}2,\tfrac{25}6,\tfrac74,\tfrac78$; phần dư $\tfrac{25}3,\tfrac{29}{12},\tfrac78,\tfrac7{16}$ | E01, E04, E05 |
| đánh giá luôn chậm từ $v_{\pi_{\mathrm{nh}}}$ | 9 lượt tới sai số $0{,}01$; tham lam là $\pi_1$ từ lượt 1 | E01 |
| lặp giá trị từ $(0;0)$ | trùng đánh giá $\pi_1$ (cực đại tại $\pi_1$ ở mọi lượt); $\gamma=0{,}9$: 48 lượt tới sai số $0{,}1$ | ghi chú §5.3, một dòng |
| lịch bỏ sót | chỉ cập nhật M, $V(\mathrm N)=0$: $V(\mathrm M)\to\tfrac83$ (nghiệm của $V=2+\tfrac14V$) | E09 |
| CartPole (notebook, `phan-tich-nguon.md` 6b) | lặp chính sách 6 vòng, số ô đổi $173/87/23/10/1/0$; lặp giá trị 736 lượt (chặn 917); 324 ô; $\gamma=0{,}99$; các số $84{,}473$, $95{,}377$ (ô 74) và năm hạt giống $343{,}4/221{,}3/219{,}2/500{,}0/220{,}2$ | D12, E06, E10, Tình huống |

**Ký hiệu và màu** (giữ như Bài 03, NT32: một đại lượng một màu trong cả deck, không chỉ dựa vào màu): `\tA` phần thưởng $r$; `\tB` hệ số chiết khấu $\gamma$; `\tC` chính sách $\pi$ (và xác suất chọn); `\tD` giá trị ($V$, $v_\pi$, $v_*$). $\max$ của $T_*$ không tô màu riêng; phần dư in đậm trong bảng, không thêm màu thứ năm.

**Ký hiệu đề xuất cho ghi chú** (mục 8, rủi ro 8): ngưỡng $\eta$, sai số cho phép $\varepsilon$, ngân sách $K$ (khớp notebook); góc cột $\theta$, $\dot\theta$ (khớp Bài 03 và mã notebook); một dòng tương ứng trong Bảng ký hiệu: Sutton và Barto viết $\theta$ cho ngưỡng; phần chữ của notebook viết $\phi$ cho góc.

## 4. Kế hoạch cắt chữ (GC-RL-4, GC30)

Số đo bản hiện tại (`count_note_words.py`): raw 25 441, **prose 20 324**, toàn bộ ở phần chính (Đọc thêm chỉ 172 từ, không gắn `<!-- note-collapsed -->`); cờ "GC-RL-4 main > 16000". **Đích: phần chính ≈ 12 500–13 000 prose (khoảng 9 500–13 000, trần 16 000); Đọc thêm ≈ 2 150 (≤ 4 000).** Mỗi tiểu mục giữ trong ngân sách + 10%; người viết đo sau mỗi đợt 150 dòng bằng `tools/docs/note_checks.py` (mục 8, rủi ro 12).

| Mục mới | Lấy từ mục cũ (prose cũ) | Từ đích | Việc |
|---|---|---:|---|
| Đoạn dẫn, Mục tiêu, Tiên quyết, Bảng ký hiệu | Mục tiêu 246, Tiên quyết 382, Bảng ký hiệu 644 | 800 | viết lại; tiên quyết nhắc Định lý 03.5, 03.10, Định nghĩa 03.14, 03.16, Định lý 03.17 và kết thúc bằng "**Câu hỏi ôn nhanh.**"; bỏ đoạn giải thích chữ "dừng" (dòng 21); bảng ký hiệu ≤ 15 dòng, một dòng tương ứng ký hiệu |
| §1 Hai bài toán khi biết mô hình | §1 mở 511, §1.1 387 | 1 050 | viết mới quanh xe đua; §1.2 ứng dụng mới có nguồn |
| §2 Đánh giá chính sách lặp | §1.2 1 047, §1.3 1 559, §1.4 1 163 | 2 800 | rút; thay mô hình hai trạng thái bằng xe đua; chứng minh Banach sang Đọc thêm; bỏ Hệ quả 04.6(c) (trùng Định lý 03.10); gộp Bổ đề 04.2 và Mệnh đề 04.4 |
| §3 Cập nhật tại chỗ và thứ tự quét | §5.2 phần tại chỗ (≈ 600), §4.5 Dãy năm ô 546 | 1 100 | tách phần tại chỗ khỏi phần bất đồng bộ; dãy năm ô chỉ còn kết quả |
| §4 Lặp chính sách | §2 56 + 421 + 1 423, §3 53 + 373 + 673 + 1 203 | 2 600 | bỏ Định nghĩa 04.12, 04.19 cũ (trùng hoặc lệch Bài 03); chứng minh cải thiện qua chuỗi Neumann thay cho lập luận đơn điệu và giới hạn; chứng minh tồn tại bằng lặp chính sách |
| §5 Lặp giá trị, lặp chính sách tổng quát, bất đồng bộ | §4 mở 93, §4.1 201, §4.2 402, §4.4 942, §5 mở 89, §5.1 308, §5.2 phần bất đồng bộ (≈ 640), §5.3 384 | 2 400 | §4.3 cũ (762) chia cho Định lý 04.18 và Đọc thêm; §5.1 gộp vào Nhận xét 04.9 |
| Tình huống áp dụng và ứng dụng | Tình huống 1 078, §5.4 CartPole 1 674 | 750 | Tình huống 04.1 (CartPole, notebook) và 04.2 (vi phạm giả thiết mô hình; viết lại dòng 1 673, mục 8 rủi ro 9) |
| Tóm tắt chương | 906 | 450 | 5–8 gạch có công thức và số; bỏ đoạn "Liên hệ với các bài sau" (GC-RL-3) |
| Bài tập củng cố | 952 | 850 | sáu bài mới trên xe đua (mục 7) |
| Hướng dẫn đọc thêm và tài liệu tham khảo | 172 + 438 | 250 | giữ nguồn có kiểm; bỏ Puterman §6.5 (không có tệp) |
| **Phần chính** | **20 324** | **≈ 13 050** | |

**Cắt hẳn** (không chuyển sang Đọc thêm):
- mô hình hai trạng thái $\mathrm s_0,\mathrm s_1$ và mọi ví dụ, bài tập trên nó (Ví dụ 04.1–04.13, 04.16(i); Bài tập 04.1–04.3, 04.5–04.7 cũ);
- ví dụ CartPole trong thân bài (Ví dụ 04.15, 04.17, 04.18 cũ): số cần giữ chuyển vào Tình huống 04.1;
- phần trùng Bài 03: Hệ quả 04.6(c), Định nghĩa 04.12, Định nghĩa 04.19, phần chứng nhận của Định lý 04.20 và 04.25(c);
- 14 nhãn "Điều kiện áp dụng." (GC-RL-7 cấm) và 40 nhãn "**Bước k**" trong chứng minh (GC-RL-20: không ghi "Bước 1", "Bước 2" trong ghi chú; Bài 03 có 0 lần); chứng minh viết thành đoạn có câu mở nêu ý, hoặc chia theo ý (a), (b);
- phản ví dụ giải tích $F(V)=V+1$, $\sqrt{V^2+1}$ và chuỗi hành động $a_j$: thay bằng phản ví dụ trên xe đua ($\gamma=1$, luôn chậm; đổi sai hướng ở M; lịch bỏ sót).

**Đọc thêm** (`<!-- note-collapsed -->` + `## Đọc thêm: Điểm bất động, chính sách phụ thuộc lịch sử và các biến thể`, ≈ 2 150 từ):

| Tiểu mục | Nội dung | Từ |
|---|---|---:|
| Chứng minh Định lý 04.4 | dãy Cauchy, giới hạn, duy nhất trên $\mathbb R^n$ với chuẩn cực đại | 500 |
| Tối ưu trên chính sách phụ thuộc lịch sử | Định lý 04.29: $v_*$ của Định nghĩa 03.14 cũng là cận trên trên mọi cách chọn theo $H_t$; lấy từ Bước 3–5 của chứng minh Định lý 04.25 cũ; khớp Nhận xét 03.20 | 600 |
| Lặp chính sách cải biên | $\ell$ lượt đánh giá mỗi vòng (ký hiệu $\ell$ của notebook, nhiệm vụ 7); hai đầu $\ell=1$, $\ell=\infty$ | 400 |
| Chất lượng của chính sách tham lam | nếu $\lVert V-v_*\rVert_\infty\le\epsilon$ thì $v_{\pi_V}\ge v_*-\tfrac{2\gamma\epsilon}{1-\gamma}$ (Singh và Yee 1994; dạng theo $V$; Szepesvári tr. 17 nêu dạng theo $Q$; vai độ chính xác kiểm hằng số) | 350 |
| Trường hợp không chiết khấu | $\gamma=1$, chính sách chắc chắn kết thúc: đánh giá lặp vẫn hội tụ (Sutton và Barto §4.1; lập luận $P_\pi^m$ của Bài 03 Đọc thêm) | 300 |

## 5. Bảng thuật ngữ Việt–Anh (VP-RL-11: tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu)

| Tiếng Việt | Tiếng Anh | Lần đầu | Ghi chú |
|---|---|---|---|
| quy hoạch động | dynamic programming | đoạn dẫn, A01 | |
| lập kế hoạch (khi biết mô hình) | planning | §1 | |
| bài toán dự đoán / đánh giá chính sách | prediction / policy evaluation | §1.1 | |
| bài toán điều khiển | control | §1.1 | |
| toán tử Bellman đánh giá | Bellman expectation operator | Định nghĩa 04.1 | ký hiệu $T_\pi$ |
| toán tử Bellman tối ưu | Bellman optimality operator | Định nghĩa 04.20 | ký hiệu $T_*$ |
| điểm bất động | fixed point | §2.1 | |
| chuẩn cực đại | max norm, sup norm | Định nghĩa 04.2 | |
| ánh xạ co, hệ số co | contraction mapping, modulus | Định nghĩa 04.2 | |
| tính đơn điệu | monotonicity | Mệnh đề 04.3 | |
| định lý điểm bất động Banach | Banach fixed-point theorem | Định lý 04.4 | |
| lượt quét | sweep | Định nghĩa 04.1 | |
| đánh giá chính sách lặp | iterative policy evaluation | Thuật toán 04.8 | |
| phần dư Bellman | Bellman residual | Định nghĩa 04.6 | |
| ngưỡng dừng; ngân sách lượt quét | threshold; budget | Thuật toán 04.8 | $\eta$, $K$ |
| cập nhật đồng bộ | synchronous update | Định nghĩa 04.1 | |
| cập nhật tại chỗ | in-place update | Thuật toán 04.10 | Sutton và Barto §4.1 |
| thứ tự quét | sweep order | Nhận xét 04.12 | |
| giá trị nhìn trước một bước | one-step lookahead | Định nghĩa 04.13 | thuật ngữ của Bài 03 |
| cải thiện chính sách | policy improvement | §4.1 | |
| định lý cải thiện chính sách | policy improvement theorem | Định lý 04.14 | |
| quy tắc phá hòa | tie-breaking rule | Thuật toán 04.15 | notebook: "quy tắc giữ hòa", một dòng tương ứng |
| lặp chính sách | policy iteration | Thuật toán 04.15 | |
| chính sách ổn định | stable policy | Định nghĩa 04.16 | |
| lặp giá trị | value iteration | Thuật toán 04.22 | |
| lặp chính sách tổng quát | generalized policy iteration (GPI) | Định nghĩa 04.25 | |
| lặp chính sách cải biên | modified policy iteration | Đọc thêm | |
| quy hoạch động bất đồng bộ | asynchronous dynamic programming | Thuật toán 04.26 | |
| lịch cập nhật | update schedule | Thuật toán 04.26 | |
| chính sách trên trạng thái | (stationary Markov) policy | Kiến thức tiên quyết | Định nghĩa 02.12; thay "chính sách Markov dừng" |
| lời nguyền số chiều | curse of dimensionality | §5.5 / Tình huống | |
| rời rạc hóa | discretization | Tình huống 04.1 | |

## 6. Bảng số hiệu cũ → mới

### 6.1 Khối có số (một bộ đếm cho Định nghĩa/Định lý/Mệnh đề/Bổ đề/Hệ quả/Nhận xét/Thuật toán)

| Mới | Khối | Mục | Cũ |
|---|---|---|---|
| Định nghĩa 04.1 | Toán tử Bellman đánh giá, lượt quét đồng bộ | §2.1 | Định nghĩa 04.1 |
| Định nghĩa 04.2 | Khoảng cách theo chuẩn cực đại, ánh xạ co | §2.1 | Định nghĩa 04.3 |
| Mệnh đề 04.3 | (a) $T_\pi$ đơn điệu; (b) $T_\pi$ co hệ số $\gamma$ | §2.1 | Bổ đề 04.2 → (a); Mệnh đề 04.4 → (b) |
| Định lý 04.4 | Điểm bất động của ánh xạ co trên $\mathbb R^n$ (chứng minh đủ ở Đọc thêm) | §2.1 | Định lý 04.5 |
| Hệ quả 04.5 | Lặp $T_\pi$ hội tụ về $v_\pi$ từ mọi $V_0$, $\lVert V_k-v_\pi\rVert\le\gamma^k\lVert V_0-v_\pi\rVert$ (chứng minh qua Định lý 04.4) | §2.1 | Hệ quả 04.6 (a)(b); (c) bỏ, dùng Mệnh đề 03.9, Định lý 03.10 |
| Định nghĩa 04.6 | Phần dư Bellman $\Delta_\pi(V)$ | §2.2 | Định nghĩa 04.7 |
| Hệ quả 04.7 | Chặn sai số theo phần dư: (a) cho $V$, (b) cho $T_\pi V$, (c) ngưỡng dừng $\eta=(1-\gamma)\varepsilon$ | §2.2 | Hệ quả 04.8 (cùng ba phần) |
| Thuật toán 04.8 | ĐÁNH-GIÁ-LẶP (đồng bộ, ngưỡng $\eta$, ngân sách $K$) | §2.3 | Thuật toán 04.9 |
| Nhận xét 04.9 | Chi phí một lượt quét, số lượt theo $\gamma$ | §2.4 | Nhận xét 04.10, Nhận xét 04.30 |
| Thuật toán 04.10 | ĐÁNH-GIÁ-TẠI-CHỖ | §3.1 | mới (phần tại chỗ của Thuật toán 04.31) |
| Mệnh đề 04.11 | Lượt quét tại chỗ: (a) co hệ số $\gamma$; (b) cùng điểm bất động $v_\pi$ và hai chặn | §3.2 | mới |
| Nhận xét 04.12 | Thứ tự quét | §3.2 | phần của Nhận xét 04.33 |
| Định nghĩa 04.13 | Giá trị nhìn trước $Q_V$ | §4.1 | Định nghĩa 04.11 |
| Định lý 04.14 | Định lý cải thiện chính sách, kể cả chặn $v_{\pi'}-v_\pi\ge T_{\pi'}v_\pi-v_\pi$ | §4.2 | Định lý 04.13 |
| Thuật toán 04.15 | LẶP-CHÍNH-SÁCH (hàm con CẢI-THIỆN-THAM-LAM, phá hòa giữ hành động cũ) | §4.3 | Thuật toán 04.17; Thuật toán 04.14 thành hàm con; quy tắc phá hòa của Định nghĩa 04.12 (nay nhắc lại Bài 03, sau Định nghĩa 03.16) |
| Định nghĩa 04.16 | Chính sách ổn định | §4.4 | Định nghĩa 04.16 |
| Mệnh đề 04.17 | Lặp chính sách dừng sau hữu hạn vòng (dãy $\pi^{(0)},\pi^{(1)},\dots$) | §4.4 | Mệnh đề 04.18 |
| Định lý 04.18 | Chính sách ổn định là tối ưu; phương trình tối ưu có nghiệm; có chính sách tất định tối ưu | §4.4 | Định lý 04.20; phần tồn tại của Định lý 04.25 |
| Nhận xét 04.19 | Chi phí mỗi vòng; đánh giá gần đúng | §4.4 | Nhận xét 04.15, Nhận xét 04.21 |
| Định nghĩa 04.20 | Toán tử Bellman tối ưu $T_*$, phần dư $\Delta_*$ | §5.1 | Định nghĩa 04.22 |
| Mệnh đề 04.21 | (a) khoảng cách hai cực đại; (b) $T_*$ đơn điệu; (c) $T_*$ co hệ số $\gamma$ | §5.1 | Bổ đề 04.23 → (a); (b) mới; Mệnh đề 04.24 → (c) |
| Thuật toán 04.22 | LẶP-GIÁ-TRỊ | §5.2 | Thuật toán 04.28 |
| Hệ quả 04.23 | (a) $v_*$ là điểm bất động duy nhất của $T_*$; (b) hội tụ hình học; (c) chặn theo $\Delta_*$ | §5.2 | phần duy nhất của Định lý 04.25; Hệ quả 04.26 → (b); Hệ quả 04.27 → (c) |
| Nhận xét 04.24 | So sánh lặp chính sách và lặp giá trị | §5.3 | Nhận xét 04.29 |
| Định nghĩa 04.25 | Lặp chính sách tổng quát | §5.3 | Định nghĩa 04.34 |
| Thuật toán 04.26 | Quy hoạch động bất đồng bộ (lịch $\sigma_t$, số bước $L$) | §5.4 | Thuật toán 04.31 |
| Định lý 04.27 | Hội tụ bất đồng bộ khi mọi trạng thái được cập nhật vô hạn lần (cho $T_*$ và $T_\pi$) | §5.4 | Định lý 04.32 |
| Nhận xét 04.28 | Chọn lịch cập nhật; lời nguyền số chiều | §5.4 | Nhận xét 04.33 (phần lịch) |
| Định lý 04.29 | Tối ưu trên chính sách phụ thuộc lịch sử | Đọc thêm | phần lịch sử của Định lý 04.25 |
| Mệnh đề 04.30 | Hội tụ đơn điệu của lặp chính sách cải biên | Đọc thêm | mới |
| Mệnh đề 04.31 | Chặn của Singh và Yee cho chính sách tham lam theo bảng gần đúng | Đọc thêm | mới |
| — | Giới hạn của mô hình gộp | Tình huống 04.2 | Nhận xét 04.35 |

**Đọc câu với Định lý 04.25 cũ** (dẫn ở Bài 06, 07, 09, 11): "có chính sách tất định tối ưu", "không cần chính sách ngẫu nhiên" → Định lý 04.18; "$v_*$ là nghiệm duy nhất", "$T_*$ có điểm bất động" → Hệ quả 04.23(a); "kể cả chính sách nhớ lịch sử" → Định lý 04.29.

**Ví dụ** (bộ đếm riêng): 04.1 xe đua (dữ liệu, năm giá trị); 04.2 một lượt $T_{\pi_1}$; 04.3 hai bảng dưới $T_{\pi_1}$, có trường hợp dấu bằng (phản ví dụ $\gamma=1$ ở đoạn sau Mệnh đề 04.3); 04.4 chạy tay ĐÁNH-GIÁ-LẶP cho $\pi_1$; 04.5 số lượt theo $\gamma$; 04.6 tại chỗ hai thứ tự; 04.7 dãy năm ô (kết quả); 04.8 cải thiện từ luôn nhanh; 04.9 chạy tay LẶP-CHÍNH-SÁCH; 04.10 lặp giá trị từ $v_{\pi_{\mathrm{nh}}}$; 04.11 lịch bỏ sót. Ví dụ 04.1–04.18 cũ không được dẫn ngoài Bài 04 (đã kiểm).

**Tình huống:** 04.1 CartPole rời rạc hóa: lặp chính sách và lặp giá trị trên mô hình 324 ô (notebook); 04.2 khi mô hình sai hoặc trạng thái gộp không Markov. Không bài nào khác dẫn Tình huống 04.k.

**Bài tập:** ghi chú 04.1–04.6, `exercises.md` 04.7–04.15 (mục 7). Không bài nào khác dẫn Bài tập 04.k (đã kiểm).

### 6.2 Tham chiếu "04.k" trong Bài 05–13 (68 dòng; `refs.py` và `grep` cho cùng số; notebook không có)

Viết bằng `scratchpad/lec04/g1a/refs.py` trên ghi chú, bài tập, notebook và deck Bài 05–13 cùng `index.html`. "đọc câu" = Định lý 04.25 cũ, chọn số theo nội dung câu (6.1). Cột cuối là số mới dự kiến; vai đồng bộ (G-sau) sửa từng dòng sau khi ghi chú Bài 04 chốt số. Ngoài bảng: `lecture-07-xap-xi-ham.html`:62 (ghi chú diễn giả) dẫn "ghi chú Bài 04, Mục 1" cho $P_\pi$ → "Mục 2"; cùng chỗ dẫn "ghi chú Bài 03, Mục 4–5", đã lệch với Bài 03 mới (dạng ma trận nay ở Mục 3), báo cho vai đồng bộ Bài 07.

| Tệp | Dòng | Số cũ → số mới |
|---|---|---|
| `lecture-05-du-doan-phi-mo-hinh.html` | 544 | HQ 04.8 → HQ 04.7 |
| `lecture-09-double-dqn-va-gradient-chinh-sach.html` | 286 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 670 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
| `lecture-11-lap-ke-hoach-dua-tren-mo-hinh.html` | 429 | ĐL 04.13 → ĐL 04.14 |
|  | 437 | ĐL 04.13 → ĐL 04.14 |
|  | 440 | ĐL 04.13 → ĐL 04.14 |
|  | 637 | TT 04.28 → TT 04.22 |
|  | 709 | BĐ 04.23 → MĐ 04.21(a); ĐL 04.5 → ĐL 04.4 |
| `materials/lec-05/lecture-note.md` | 27 | Đ 04.1 → Đ 04.1; Đ 04.3 → Đ 04.2; Đ 04.7 → Đ 04.6; MĐ 04.4 → MĐ 04.3(b); ĐL 04.5 → ĐL 04.4; HQ 04.6 → HQ 04.5 [(c) → MĐ 03.9, ĐL 03.10] |
|  | 79 | HQ 04.6 → HQ 04.5 [(c) → MĐ 03.9, ĐL 03.10] |
|  | 931 | Đ 04.1 → Đ 04.1 |
|  | 1321 | Đ 04.1 → Đ 04.1 |
|  | 1348 | Đ 04.1 → Đ 04.1 |
|  | 1351 | HQ 04.6 → HQ 04.5 [(c) → MĐ 03.9, ĐL 03.10] |
|  | 1613 | ĐL 04.32 → ĐL 04.27 |
|  | 1746 | HQ 04.8 → HQ 04.7 |
|  | 1829 | ĐL 04.5 → ĐL 04.4 |
|  | 1849 | HQ 04.6 → HQ 04.5 [(c) → MĐ 03.9, ĐL 03.10] |
|  | 1954 | HQ 04.6 → HQ 04.5 [(c) → MĐ 03.9, ĐL 03.10] |
| `materials/lec-06/lecture-note.md` | 23 | Đ 04.1 → Đ 04.1; Đ 04.3 → Đ 04.2; BĐ 04.2 → MĐ 04.3(a); MĐ 04.4 → MĐ 04.3(b); HQ 04.6 → HQ 04.5 [(c) → MĐ 03.9, ĐL 03.10] |
|  | 24 | Đ 04.12 → Đ 03.16 + quy tắc phá hòa ở TT 04.15; ĐL 04.13 → ĐL 04.14 |
|  | 25 | Đ 04.19 → Đ 03.14; Đ 04.22 → Đ 04.20; BĐ 04.23 → MĐ 04.21(a); MĐ 04.24 → MĐ 04.21(c); ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 86 | ĐL 04.13 → ĐL 04.14 |
|  | 175 | Đ 04.19 → Đ 03.14; ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 280 | Đ 04.12 → Đ 03.16 + quy tắc phá hòa ở TT 04.15 |
|  | 301 | ĐL 04.13 → ĐL 04.14 |
|  | 325 | Đ 04.1 → Đ 04.1 |
|  | 334 | BĐ 04.2 → MĐ 04.3(a); MĐ 04.4 → MĐ 04.3(b); HQ 04.6 → HQ 04.5 [(c) → MĐ 03.9, ĐL 03.10] |
|  | 357 | ĐL 04.13 → ĐL 04.14 |
|  | 397 | ĐL 04.13 → ĐL 04.14 |
|  | 408 | ĐL 04.13 → ĐL 04.14 |
|  | 1043 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 1045 | MĐ 04.24 → MĐ 04.21(c); BĐ 04.23 → MĐ 04.21(a) |
|  | 1047 | BĐ 04.23 → MĐ 04.21(a) |
|  | 1519 | Đ 04.19 → Đ 03.14 |
| `materials/lec-07/lecture-note.md` | 23 | Đ 04.19 → Đ 03.14; ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 24 | Đ 04.1 → Đ 04.1; Đ 04.3 → Đ 04.2; MĐ 04.4 → MĐ 04.3(b); HQ 04.6 → HQ 04.5 [(c) → MĐ 03.9, ĐL 03.10] |
|  | 879 | HQ 04.6 → HQ 04.5 [(c) → MĐ 03.9, ĐL 03.10] |
| `materials/lec-09/exercises.md` | 137 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
| `materials/lec-09/lecture-note.md` | 25 | Đ 04.19 → Đ 03.14 |
|  | 26 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 444 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 499 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 558 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 563 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 567 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 1233 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 1307 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
| `materials/lec-10/lecture-note.md` | 24 | ĐL 04.13 → ĐL 04.14 |
|  | 381 | ĐL 04.13 → ĐL 04.14 |
|  | 1083 | ĐL 04.13 → ĐL 04.14 |
| `materials/lec-11/lecture-note.md` | 22 | Đ 04.1 → Đ 04.1; Đ 04.22 → Đ 04.20; BĐ 04.23 → MĐ 04.21(a); MĐ 04.4 → MĐ 04.3(b); MĐ 04.24 → MĐ 04.21(c); ĐL 04.5 → ĐL 04.4; ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 23 | ĐL 04.13 → ĐL 04.14 |
|  | 24 | TT 04.28 → TT 04.22; TT 04.31 → TT 04.26; ĐL 04.32 → ĐL 04.27 |
|  | 81 | ĐL 04.32 → ĐL 04.27 |
|  | 96 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 580 | TT 04.28 → TT 04.22; TT 04.31 → TT 04.26 |
|  | 589 | ĐL 04.32 → ĐL 04.27 |
|  | 698 | ĐL 04.13 → ĐL 04.14 |
|  | 702 | ĐL 04.13 → ĐL 04.14 |
|  | 950 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 952 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 1466 | BĐ 04.23 → MĐ 04.21(a) |
|  | 1473 | ĐL 04.5 → ĐL 04.4 |
|  | 1475 | ĐL 04.25 → ĐL 04.18 / HQ 04.23(a) / ĐL 04.29 (đọc câu) |
|  | 1478 | Đ 04.22 → Đ 04.20; MĐ 04.24 → MĐ 04.21(c); BĐ 04.23 → MĐ 04.21(a) |
|  | 1502 | TT 04.28 → TT 04.22 |
|  | 1697 | TT 04.28 → TT 04.22 |

Viết tắt chỉ dùng trong bảng này: Đ định nghĩa, ĐL định lý, MĐ mệnh đề, BĐ bổ đề, HQ hệ quả, TT thuật toán. Các dòng đầu chương (lec-05:27, lec-06:23–25, lec-07:23–24, lec-09:25–26, lec-11:22–24) là đoạn tiên quyết: viết lại cả câu theo khối mới, không chỉ đổi số (Bổ đề 04.2 + Mệnh đề 04.4 → Mệnh đề 04.3; Bổ đề 04.23 + Mệnh đề 04.24 → Mệnh đề 04.21(a), (c); tính đơn điệu của $T_*$ là 04.21(b)). Bài 06 dòng 24, 280 dẫn Định nghĩa 04.12 (tham lam) → Định nghĩa 03.16. Bài 06 dòng 25, 175, 1519, Bài 07 dòng 23, Bài 09 dòng 25 dẫn Định nghĩa 04.19 → Định nghĩa 03.14.

**Thuật ngữ "chính sách Markov dừng" ngoài Bài 04** (đổi thành "chính sách trên trạng thái" trong lượt đồng bộ của từng bài, không trong Bài 04): ghi chú Bài 05 (6), 07 (1), 09 (5), 10 (14), 11 (13); `exercises.md` Bài 05 (1), 11 (1); deck 05 (6), 06 (1), 09 (2), 10 (3), 11 (7). Trong Bài 04: ghi chú 34, `exercises.md` 2, deck 15, notebook 0.

### 6.3 Tham chiếu 02.k, 03.k trong Bài 04 (để kiểm khi viết lại; deck và notebook không có)

Đã đổi số ở a252a35. Ghi chú mới viết lại các câu này; danh sách dùng để kiểm rằng mỗi số còn đúng nội dung ở Bài 02–03 mới.

| Tệp | Dòng | Số |
|---|---|---|
| ghi chú | 19 | Định nghĩa 02.4, 02.8 |
| | 20 | Định nghĩa 02.9; Mệnh đề 02.10 |
| | 21 | Định nghĩa 02.12, 02.14, 02.15; Bổ đề 03.2(c) (hai lần) |
| | 22 | Định lý 03.5; Mệnh đề 03.3, 03.4 |
| | 24 | Mệnh đề 03.9; Định lý 03.10 |
| | 78 | Định lý 03.5, 03.10; Thuật toán 03.11 |
| | 416 | Mệnh đề 02.10; Định lý 03.5 |
| | 428, 431 | Định lý 03.10 |
| | 638 | Mệnh đề 03.3 |
| | 724 | Mệnh đề 03.4 |
| | 918 | Định nghĩa 02.14 |
| | 1673 | Tình huống 03.2; Định lý 03.10 (câu phải viết lại, mục 8 rủi ro 9) |
| | 1774 | Mệnh đề 03.4; Bổ đề 03.2; Định nghĩa 02.14, 02.15 |
| | 1807 | Mệnh đề 03.3 |
| `exercises.md` | 63, 72, 147, 473 | Mệnh đề 03.3, 03.4 |

Số mới của Bài 03 cần dùng thêm: Định nghĩa 03.13, 03.14, 03.16; Định lý 03.17; Hệ quả 03.18; Nhận xét 03.19, 03.20; Ví dụ 03.1, 03.5; phương trình (2.3), (6.1) của Bài 03.

### 6.4 Notebook `thuc-hanh-cartpole-quy-hoach-dong.ipynb` (giữ nguyên; chỉ ghi chỗ đồng bộ, `phan-tich-nguon.md` mục 8)

1. Ngưỡng $\eta$, sai số $\varepsilon$, ngân sách $K$, $I_{\max}$, $\ell$: ghi chú mới dùng đúng các chữ này (bản cũ viết $\theta$, $\kappa$).
2. Góc cột: ghi chú viết $\theta$, $\dot\theta$ (như Bài 03 và mã `theta`); phần chữ notebook viết $\phi$: một dòng tương ứng trong Bảng ký hiệu và trong Tình huống 04.1.
3. "Quy tắc giữ hòa" (notebook) và "quy tắc phá hòa" (ghi chú, deck): giữ "phá hòa", một dòng tương ứng.
4. Nhãn dừng: dùng nguyên văn "đạt ngưỡng", "hết ngân sách, chưa đạt ngưỡng", "ổn định", "chưa chứng nhận" của notebook.
5. Ô 45 nhắc "quy trình bốn bước của Bài 04", ô 43 nhắc "mục dạng ma trận": Thuật toán 04.8 giữ đủ ngưỡng, ngân sách, nhãn dừng và phần dư cuối; §2.6 có một câu nhắc dạng ma trận $T_\pi V=r_\pi+\gamma P_\pi V$ của Bài 03.
6. Tên hàm trong khối fold của ghi chú khớp notebook: `bellman_pi`, `policy_evaluation`, `lookahead`, `greedy_keep_ties`, `policy_iteration`, `value_iteration`, `value_iteration_in_place`.
7. Đoạn "Trong thực hành." dẫn đúng số mục của notebook (6.1–6.6, 7.1–7.6, 8.1–8.3, nhiệm vụ 6, 7, 11); vai c kiểm lại tên mục trước khi ghi chú dẫn.
8. Ô 0 dẫn deck nguồn tr. 35–37, ô 95 dẫn Sutton và Barto §4.1–4.4 và Singh và Yee: còn đúng.

## 7. Bài tập

**Ghi chú, "Bài tập củng cố"** (dựng trên xe đua, có gợi ý và lời giải; GC-RL-12):

| Số | Mức | Đề | Mạch | Số đã thử |
|---|---|---|---|---|
| 04.1 | nhận biết | Ba lượt ĐÁNH-GIÁ-LẶP cho chọn đều từ $(0;0)$; sai số thật, phần dư, chặn | 2 | mục 3 |
| 04.2 | tính toán hoặc chứng minh | Chứng minh dấu bằng trong Mệnh đề 04.3 khi $U-V$ là hằng số và chính sách không kết thúc; số lượt cần cho $\varepsilon=0{,}01$ với $\gamma=\tfrac12$ và $0{,}9$ | 2 | 9, 70 |
| 04.3 | tính toán hoặc chứng minh | Hai lượt đánh giá tại chỗ cho $\pi_1$ theo hai thứ tự; so với đồng bộ | 3 | mục 3 |
| 04.4 | tính toán hoặc chứng minh | Lặp chính sách từ chọn đều; đếm số lần đánh giá | 4 | luôn chậm → $\pi_1$ |
| 04.5 | vận dụng | Lặp giá trị từ $(0;0)$ với $\gamma=0{,}9$: ngưỡng $\eta$ để sai số ≤ $0{,}1$; giải thích vì sao bảng trùng đánh giá $\pi_1$ | 5 | 48 lượt (vai c kiểm ngưỡng) |
| 04.6 | vận dụng | Bài tổng hợp: chi phí $c=13$ mỗi bước, lặp chính sách từ $\pi_1$; diễn giải chính sách tối ưu (lời giải trên deck E14) | 5 | mục 3 |

**`exercises.md`** (BT-RL-1: chỉ Bài tập 4.1–4.10 của Sutton và Barto; số nối tiếp 04.7; dữ liệu nêu lại trong đề; bản trên xe đua ghi "theo Bài tập 4.k"):

| Số | Nguồn | Mức | Dữ liệu | Mạch | Ghi chú |
|---|---|---|---|---|---|
| 04.7 | S–B 4.1 | nhận biết | lưới 4×4, chọn đều (Ví dụ 4.1) | 2 | $-1$; $-15$ (`phan-tich-nguon.md` mục 5) |
| 04.8 | S–B 4.3 | nhận biết / chứng minh | phương trình cho $q_\pi$; hai lượt trên xe đua cho $\pi_1$ | 2 | |
| 04.9 | S–B 4.10 | nhận biết | cập nhật lặp giá trị cho $q$; hai lượt trên xe đua | 5 | |
| 04.10 | S–B 4.2 | tính toán | lưới 4×4 thêm trạng thái 15 | 2 | $-20$ cả hai câu |
| 04.11 | S–B 4.4 | tính toán / chứng minh | lỗi phá hòa; xe đua với chi phí $c=\tfrac{25}2$ cho trường hợp hòa | 4 | mục 3 (đã thử) |
| 04.12 | S–B 4.5 | vận dụng | lặp chính sách cho giá trị hành động; chạy trên xe đua | 4 | |
| 04.13 | S–B 4.6 | vận dụng (định tính) | chính sách $\varepsilon$-mềm | 4 | |
| 04.14 | S–B 4.8 | vận dụng | người đánh bạc, dạng chính sách tối ưu | 5 | 72/99 mức vốn có hòa (bản cũ, vai c kiểm) |
| 04.15 | S–B 4.9 [Lập trình] | vận dụng | lặp giá trị cho người đánh bạc, $p_h=0{,}25$ và $0{,}55$ | 5 | |

Bỏ: 04.13 cũ (S–B 3.25–3.28) và 04.16 cũ (S–B 3.22) vì Bài 03 mới đã dùng; 04.17 cũ (S–B 3.24, lưới 5×5) vì thuộc chương 3 và Tình huống 03.1 đã tính $v_*(\mathrm A)$. Không dùng S–B 4.7 (kho xe Jack, lập trình): quá tải cho bài về nhà; nêu ở mục mở rộng của notebook nếu cần (mục 8, rủi ro 11).

**Deck:** "Bài tập: …" cuối mạch 2 (04.1), 3 (04.3), 4 (04.4), 5 (04.5); bài tổng hợp 04.6 có lời giải ở E13–E14. Trang G06 xếp 04.7–04.15 theo mạch ở bảng trên.

## 8. Rủi ro và quyết định (điều phối viên chốt từng dòng "KN:")

1. **Lặp giá trị từ $(0;0)$ không cho thấy phép cực đại đổi hành động.** Trên xe đua, hành động đạt cực đại là $\pi_1$ ở mọi lượt (đã thử với $\gamma=\tfrac12$ và $0{,}9$), nên bảng trùng đánh giá $\pi_1$ của mạch 2.
   KN: chạy tay lặp giá trị từ $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$ (lượt 1 cực đại tại luôn chậm, từ lượt 2 tại $\pi_1$); trường hợp $(0;0)$ chỉ một dòng ở §5.3 và Bài tập 04.5.
2. **Chứng minh tồn tại bằng lặp chính sách thay cho dẫn nguồn.** Bài 03 chỉ dẫn sự tồn tại nghiệm của phương trình tối ưu; Bài 04 chứng minh: Định lý 04.14 (qua nghịch đảo không âm của Định lý 03.10) → Mệnh đề 04.17 (dừng hữu hạn, cần quy tắc phá hòa) → Định lý 04.18 (ổn định ⇒ $v_\pi=T_*v_\pi$ ⇒ tối ưu theo Định lý 03.17). Chuỗi không dùng $v_*$ hay Banach, nên không vòng quanh (sửa lỗi tr. 9 của deck nguồn). Câu cuối Đọc thêm Bài 03 ("chứng minh sự tồn tại … dùng tính co …") vẫn đúng, vì đó là một cách chứng minh khác.
   KN: giữ; vai độ chính xác kiểm riêng chuỗi này (không bước nào giả thiết tồn tại $v_*$).
3. **"Chính sách Markov dừng".** 34 lần trong ghi chú, 2 trong `exercises.md`, 15 trong deck; Bài 02 dùng "chính sách trên trạng thái" (Định nghĩa 02.12), Bài 03 lấy $\Pi$ là tập các chính sách đó (Định nghĩa 03.14). Còn ở Bài 05, 06, 07, 09, 10, 11 (6.2).
   KN: Bài 04 mới chỉ dùng "chính sách trên trạng thái", bỏ đoạn giải thích chữ "dừng" (dòng 21 cũ); các bài sau đổi trong lượt đồng bộ của từng bài, ghi vào `nhat-ky/dung-lai-rl-plan.md`.
4. **Định nghĩa 04.19 cũ lệch Định nghĩa 03.14** ($\Pi$ gồm cả chính sách phụ thuộc lịch sử; $q_*$ định nghĩa qua $v_*$ thay cho $\sup_\pi q_\pi$).
   KN: Bài 04 không định nghĩa lại, chỉ "Nhắc lại:" Định nghĩa 03.14; phần lớp lịch sử thành Định lý 04.29 ở Đọc thêm (khớp Nhận xét 03.20). Các dòng Bài 06:25, 175, 1519; Bài 07:23; Bài 09:25 dẫn Định nghĩa 04.19: vai đồng bộ đọc câu, dẫn Định nghĩa 03.14 hoặc Định lý 04.29 theo nghĩa.
5. **Đổi số 68 dòng ở Bài 05–11, có gộp khối.** 18 dòng dẫn Định lý 04.25 cũ phải đọc câu (6.1); các đoạn tiên quyết đầu chương phải viết lại cả câu.
   KN: vai đồng bộ làm sau khi ghi chú Bài 04 chốt số (G-cuối), mỗi bài một commit `fix(materials-NN)`/`fix(lecture-NN)`; số dự kiến ở 6.2 không được dùng trước khi chốt.
6. **Ứng dụng chưa đọc toàn văn.** Golabi và cộng sự (1982) và Simão và cộng sự (2009) chỉ kiểm qua tóm tắt; Rust (1987) chỉ kiểm qua thư mục, chi tiết vòng lặp điểm bất động bên trong chưa kiểm (`phan-tich-nguon.md` mục 4). Golabi giải bằng quy hoạch tuyến tính, không bằng lặp.
   KN: chỉ nêu điều tóm tắt xác nhận (mô hình Markov hữu hạn, quy mô, cách giải); với Golabi nói rõ cách giải là quy hoạch tuyến tính (cùng bài toán, phương pháp khác, Sutton và Barto §4.7); với Rust chỉ nêu bài toán thay thế và phương trình Bellman, không nêu chi tiết thuật toán; nếu điều phối viên muốn nêu thêm, giao vai b đọc toàn văn.
7. **Lệch P1: bỏ mô hình hai trạng thái và chạy tay dãy năm ô của deck nguồn.**
   KN: theo TB25 (một ví dụ chung) và `luat-co-dinh.md` (ví dụ phụ chỉ dạng hình kết quả); ghi danh sách lệch ở mục 2 vào `review-log.md`.
8. **Ký hiệu ngưỡng và góc cột.** Bản cũ: ngưỡng $\theta$, sai số $\kappa$, góc $\phi$; notebook: ngưỡng $\eta$, sai số $\varepsilon$, góc $\phi$ ở phần chữ, `theta` trong mã; Bài 03 mới: góc $\theta$.
   KN (đề xuất): ghi chú mới dùng $\eta$, $\varepsilon$ (khớp notebook) và $\theta$ cho góc (khớp Bài 03 và mã notebook); một dòng tương ứng trong Bảng ký hiệu (Sutton và Barto viết $\theta$ cho ngưỡng; phần chữ notebook viết $\phi$ cho góc). Phương án khác: giữ $\phi$ như notebook, khi đó Tình huống 04.1 cần dòng tương ứng với Tình huống 03.2.
9. **Dòng 1 673 (Tình huống 04.2) dẫn hai số $84{,}47$, $95{,}38$ như của Tình huống 03.2.** Tình huống 03.2 mới chỉ báo phần dư $2{,}1\cdot10^{-14}$ và dải $6{,}335$–$31{,}080$ của $\pi_0$ (luật theo dấu góc) trên 324 ô; hai số kia chỉ có ở ô 74 của notebook.
   KN: viết lại Tình huống 04.2 dẫn notebook (ô 74) cho hai số đó; nếu cần nối Bài 03, chỉ dẫn số của Tình huống 03.2 mới.
10. **Bài tập trùng Bài 03.** 04.13 cũ (S–B 3.25–3.28), 04.16 cũ (S–B 3.22) đã dùng ở Bài 03; 04.17 cũ (S–B 3.24) trùng Tình huống 03.1.
    KN: bỏ cả ba; `exercises.md` mới chỉ dùng S–B 4.1–4.6, 4.8–4.10 (mục 7).
11. **Bài tập S–B 4.4 cần trường hợp hòa; S–B 4.7 không dùng.** Xe đua với $\gamma=\tfrac12$ không có hòa; với chi phí $c=\tfrac{25}2$ mỗi bước, $\pi_1$ và luôn nhanh cùng tối ưu, $Q(\mathrm N,\mathrm{ch})=Q(\mathrm N,\mathrm{nh})=-\tfrac{45}2$ (đã thử). Chi phí mỗi bước là biến thể đã có ở Bài tập 03.5, không phải tham số mới của ví dụ chung.
    KN: dùng $c=\tfrac{25}2$ cho 04.11; S–B 4.7 (kho xe Jack) không vào `exercises.md`.
12. **Ngân sách chữ.** Đích ≈ 13 050 sát cận trên 13 000; người viết bản cũ vượt trần 16 000.
    KN: người viết đo sau mỗi đợt 150 dòng; nếu vượt, cắt theo thứ tự: Tình huống, §1.2, phần chữ quanh các bảng số; không cắt chứng minh của bốn khái niệm cốt lõi.
13. **Ngân sách trang và mật độ.** 69 trang; mạch 4, 5 mỗi mạch 15 trang. Các trang "Hội tụ/Ý tưởng chứng minh" dùng trần 50 của NT-RL-15(b), nhưng `deck_lint.py` áp trần 40 (đề xuất T4 của Bài 03 còn chờ tác giả). Listing hai cột ≤ 20 dòng.
    KN: ghi ngoại lệ trần 50 cho B05, B11, C04, D05, D11, E02, E05, E08 trong storyboard; giữ 69 trang, trang thêm phải bớt trang khác cùng mạch.
14. **40 nhãn "**Bước k**" trong chứng minh và 14 nhãn "Điều kiện áp dụng."** GC-RL-20 cấm "Bước 1, Bước 2" trong ghi chú; GC-RL-7 cấm "Điều kiện áp dụng.".
    KN: chứng minh mới viết thành đoạn, mỗi đoạn mở bằng câu nêu ý; điều kiện đưa vào "Giả thiết." hoặc "Phạm vi.".
15. **Phạm vi của Định lý 04.27 (bất đồng bộ).** Bài 05:1613 viết Định lý 04.32 cũ "phát biểu cho $T_*$, lập luận như vậy cho $T_\pi$".
    KN: Định lý 04.27 phát biểu cho cả $T_*$ và $T_\pi$; vai đồng bộ sửa câu Bài 05:1613.
16. **Định lý 04.4 (Banach) không còn cần trong chuỗi chính** ($v_\pi$ có từ Định lý 03.10, $v_*$ từ Định lý 04.18), nhưng Bài 05:1829 và Bài 11:1473 dùng nó cho toán tử khác.
    KN: giữ phát biểu có số ở §2.2 (một khối ngắn, dùng ở Hệ quả 04.5 và Hệ quả 04.23(a) như một cách thứ hai), chứng minh ở Đọc thêm. Phương án khác: đưa cả khối sang Đọc thêm, giữ số.
17. **Luận điểm trang bìa.** "Lặp lại phép nhìn trước một bước đưa mọi bảng giá trị về nghiệm Bellman." (16 âm tiết) gói cả đánh giá lẫn tối ưu, nhưng "nghiệm Bellman" ngắn hơn tên đầy đủ; phương án 2 chỉ nói tính co.
    KN: chọn một trong hai câu ở 1.1, hoặc giao người viết storyboard đề xuất câu thứ ba ≤ 22 âm tiết.
18. **Dãy năm ô (C05).** Khẳng định "quét ngược một lượt, quét xuôi bốn lượt" phải tính lại trên dữ liệu deck nguồn tr. 25–28, với quy ước Left tại $c_1$ do ghi chú cũ thêm (`phan-tich-nguon.md` 6a.10).
    KN: vai c tính lại; nếu không đúng như vậy, hình chỉ ghi số lượt đo được.
19. **Số liệu CartPole lấy từ output notebook** (gymnasium 1.3.0); không chạy lại trong G1.
    KN: ghi chú và deck nêu "notebook" làm nguồn của số; không `assert` theo số này (quy định notebook).
20. **Câu hỏi E11 có hai phương án đúng.**
    KN: đổi lời thành "Hai lịch nào không bảo đảm hội tụ?" hoặc giữ một phương án sai duy nhất; người viết storyboard chọn.

## Chốt của điều phối viên

### Chốt của điều phối viên (2026-12-24, G1)

**Quy tắc chung.** Chấp nhận dòng "KN:" của cả 20 rủi ro. Riêng các rủi ro dưới đây có quyết định cụ thể:

- **Rủi ro 2 (tồn tại $v_*$):** giữ chuỗi chứng minh.
  - Số chính sách tất định hữu hạn.
  - Lặp chính sách cho dãy giá trị tăng đơn điệu, nên dừng sau hữu hạn bước tại một chính sách thỏa phương trình Bellman tối ưu.
  - Định lý 03.17 kết luận chính sách đó tối ưu, nên $v_*$ tồn tại.

  Vai độ chính xác ở G2 kiểm từng bước. Không bước nào được giả thiết trước rằng $v_*$ tồn tại.
- **Rủi ro 13 (trần mật độ):** các trang "Hội tụ" và "Ý tưởng chứng minh" dùng trần 50 theo NT-RL-15(b), 40 nếu trang có hình. Mỗi trang được ghi là ngoại lệ trong storyboard. Lỗi lint trên các trang này coi là báo sai; đề xuất T4 của Bài 03 vẫn chờ tác giả. Số trang mục tiêu là 69, tối đa 72.
- **Rủi ro 14 (nhãn bị cấm):** bỏ hết các nhãn "**Bước k**" và "Điều kiện áp dụng." trong ghi chú, theo GC-RL-20 và GC-RL-7.
- **Rủi ro 17 (luận điểm trang bìa):** chọn phương án 1, "Lặp lại phép nhìn trước một bước đưa mọi bảng giá trị về nghiệm Bellman." (16 âm tiết). Người viết storyboard được đề xuất câu khác, ≤ 22 âm tiết.
- **Rủi ro 18 (dãy năm ô):** vai số liệu ở G2 tính lại. Nếu không khớp, ghi chú chỉ ghi số lượt đo được.
- **Rủi ro 20 (câu hỏi E11):** người viết storyboard chọn một phương án duy nhất đúng.

**Đồng bộ các bài sau.** Tham chiếu 04.k trong Bài 05–13 (68 dòng, §6.2) đồng bộ ở G6, sau khi số hiệu chốt. Mỗi bài một commit. Thuật ngữ "chính sách Markov dừng" trong các bài sau đổi khi dựng lại từng bài.

**Độ dài và nhãn.** Ghi chú nhắm khoảng 13 000 chữ phần chính, trần 16 000; Đọc thêm khoảng 2 150. Bố cục gồm 6 mạch: 9 / 14 / 8 / 15 / 15 / 8 trang, tổng 69. Ví dụ chung duy nhất là xe đua với $\gamma=\tfrac12$.
