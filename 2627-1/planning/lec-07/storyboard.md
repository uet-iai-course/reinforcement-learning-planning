# Storyboard Bài 07: Xấp xỉ hàm

- **Deck:** `2627-1/lecture-07-xap-xi-ham.html` (dựng lại toàn bộ theo NT-RL-14; tên tệp giữ, `data-slide-id` cũ bỏ theo NT-RL-15(g)). Storyboard này thay storyboard của bản cũ (2026-11-13, bảy mạch, chuỗi năm trạng thái); bản cũ còn trong lịch sử git.
- **Nguồn nội dung duy nhất:** ghi chú `materials/lec-07/lecture-note.md` (commit `dd21883`) (NT3, P1). Số liệu: dàn ý mục 3 và các ví dụ của ghi chú; số mới của storyboard (không có trong ghi chú) ghi ở mục 8, chờ vai độ chính xác kiểm. Bài tập: 07.1–07.6 ở "Bài tập củng cố" của ghi chú; 07.7–07.15 ở `exercises.md` (commit 87ff9ad: 07.8 là Sutton và Barto 10.1, 07.9–07.12 là 9.2, 9.3, 9.5, 9.6, 07.13 là 11.4); trang chiếu nêu đề 07.2 (`L07-2-16`, chỉ phần không có số đã in), 07.4 (`L07-3-12`), 07.8 (`L07-4-11`) và bài tổng hợp 07.6 của ghi chú, đổi số (`L07-5-10`, `L07-5-11`, lời giải trên mặt trang). Số mới của vòng 1 tính bằng `scratchpad/lec07/sb-sua/so_mach2.py`…`so_mach5.py`.
- **Quy tắc:** NT1–NT34, P1–P11, NT-RL-7–20, TB1–TB33 của `NGUYEN-TAC-HOC-PHAN.md`; `CLAUDE.md` của học phần, mục "Deck structure and content"; `tools/courses/rl-plan/luat-co-dinh.md`; yêu cầu chung của tác giả 2026-12-26/27 (bìa không luận điểm, khóa mạch là kiến thức thu được, khung khái niệm NT-RL-19, câu đủ nghĩa NT-RL-20, không mã nội bộ, không huy hiệu số, mọi tên được giải thích ở lần dùng đầu, nói rõ "trường hợp riêng"). Chữ mặt trang và ghi chú diễn giả viết theo `no-ai-slop`, chế độ Edit.
- **Dàn ý:** `planning/lec-07/outline.md` (G1, commit `7ae6f9d`). Chỗ lệch dàn ý ở mục 7, bảng mã ở mục 7.1.
- **Số đếm:** cách đếm của `deck_lint.py` (âm tiết ngoài KaTeX, cộng 1 mỗi công thức nội dòng, cộng mọi âm tiết của nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, chữ trong `<pre>`, số trong ô bảng, ghi chú diễn giả không tính). Số "đo" ở từng mục trang lấy từ `scratchpad/lec07/dem_mat_do.py` (bản của `scratchpad/lec06/ra-sb/dem_mat_do.py`, cùng cách đếm) trên các chuỗi mặt trang của storyboard; chưa cộng nhãn hình, nên nhãn hình giữ ≤ 5 âm tiết; người viết deck đo lại bằng `deck_lint.py` (bài học Bài 05–06: ước lượng bằng mắt thấp hơn 40–55 %). Trần theo NT-RL-20 (nới 2026-12-27): trang chữ và trang có hình trần 40 (nhắm 30, trang có hình nhắm 20–30); trang so sánh, mục tiêu, nội dung, tổng kết, tài liệu và trang "Bài tập: …" không lời giải trần 80; trang "Hội tụ: …", "Ý tưởng chứng minh: …" trần 40 (trần của `deck_lint`, quyết định của điều phối viên vòng 1); trang "Bài tập …, lời giải" trần 40; trung vị deck ≤ 33 (quyết định vòng 1).
- **Quy ước viết mục "Mặt trang":** `câu nối:` là câu nối ≤ 12 chữ (kết quả thừa hưởng, nhu cầu mới); `hộp:` một hộp nhấn; `hiển thị:` công thức hiển thị; `chú giải:` dòng `.formula-legend`; `bảng:` một bảng; `hình:` một tệp SVG trong `img/lec-07/` với độ rộng đặt trên trang; `listing:` khối `pre.algo-listing` (→ là một TAB); "(hiện dần k)" là `fragment` với `data-fragment-index="k"`. Chuỗi trong ngoặc kép lên mặt trang đúng chữ.
- **Số hiệu khối:** theo ghi chú (Định nghĩa 07.1 … Nhận xét 07.34; Ví dụ 07.1 … 07.20; Tình huống 07.1, 07.2). "(Định nghĩa 07.k)" hay "(Định lý 07.k)" tối đa một lần mỗi trang. Số của bài trước viết `05.k`, `06.k`, chỉ ở ghi chú diễn giả, trừ dòng "Nhắc lại:" và câu "trường hợp riêng".

## 1. Câu hỏi, bìa, mục tiêu, khung chung

### 1.1 Câu hỏi trung tâm

"Khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào?" (dàn ý 1.1; đoạn dẫn của ghi chú). Hộp "Câu hỏi:" ở `L07-1-10`; nhắc lại ở `L07-6-04` cùng câu trả lời có điều kiện. Câu trả lời từng mạch chỉ ở ghi chú diễn giả của `L07-1-10` (NT11).

### 1.2 Bìa (NT-RL-8, sửa 2026-12-26)

Bìa không có dòng luận điểm: `h3` "Học tăng cường và lập kế hoạch · Bài 07", `h1` "Xấp xỉ hàm", tên trường, năm học (khuôn bìa deck 05–06). Ý trung tâm của bài ở trang "Vấn đề trung tâm" và ở ghi chú diễn giả của bìa.

### 1.3 Mục tiêu học tập (NT-RL-13, NT34)

Trang `L07-1-03`: "Sau bài này, sinh viên có thể:" rồi năm dòng, mỗi dòng ≤ 12 âm tiết, viết định tính. Ghi chú có bảy mục tiêu, phần lớn có số ("tính", "chạy tay … nêu giả thiết"); `luat-co-dinh.md` cho 3–5 dòng định tính, nên bảy mục tiêu gộp thành năm dòng (mục 7, lệch 1). Tính âm tiết: "gradient" 3, "Monte Carlo" 4, "TD" 2. Cột bài tập theo dòng "Mức độ:" của `exercises.md` (commit 87ff9ad): mỗi bài ghi mục tiêu của ghi chú và mạch; bài xếp vào dòng trên trang chứa mục tiêu ấy.

| # | Dòng trên trang | Âm tiết | Mục tiêu của ghi chú | Trang phục vụ | Bài tập của ghi chú | Bài tập của `exercises.md` (mức độ) |
|---|---|---:|---|---|---|---|
| 1 | Giải thích vì sao một cập nhật lan qua đặc trưng (feature). | 12 | 1 | `L07-1-07`, `L07-1-08`, `L07-2-01`–`L07-2-03`, `L07-4-02`, `L07-4-04` | 07.1 | 07.7 (nhận biết); 07.9, 07.10, 07.11 (tính toán); 07.12 (chứng minh và tính toán) |
| 2 | Đánh giá hàm xấp xỉ bằng sai số giá trị. | 10 | 2 | `L07-2-04`–`L07-2-07`, `L07-2-16` | 07.2 | 07.13 (tính toán) |
| 3 | Chạy tay thuật toán dự đoán và điều khiển. | 9 | 3, 4, 6 | `L07-2-08`–`L07-2-11`, `L07-3-02`–`L07-3-05`, `L07-4-05`–`L07-4-08`, `L07-5-01`–`L07-5-03` | 07.1, 07.3, 07.5 | 07.7, 07.8 (nhận biết); 07.14 (tính toán) |
| 4 | So sánh cực tiểu sai số với điểm cố định TD. | 11 | 3, 4, 5 | `L07-2-12`–`L07-2-15`, `L07-3-06`–`L07-3-12`, `L07-4-09`, `L07-5-04` | 07.4 | 07.13 (tính toán) |
| 5 | Nhận ra bộ ba bất ổn trong một thuật toán. | 10 | 7 | `L07-5-05`–`L07-5-11` | 07.6 | 07.15 (vận dụng) |

- Mỗi mục tiêu có trang sinh viên làm đúng việc của động từ: dòng 1 ở "Câu hỏi:" `L07-1-08` và hình `L07-2-03` (một cập nhật ở Mát đổi Nóng $\tfrac78$, đặc trưng chỉ thị đổi $0$); dòng 2 ở `L07-2-05` (thay số $\overline{\mathrm{VE}}(0)$), `L07-2-06` (hai cách cân), `L07-2-07` (cực tiểu), bài tập `L07-2-16`; dòng 3 ở `L07-2-10`, `L07-3-05`, `L07-4-07`, `L07-5-03` (bốn bảng chạy tay trên cùng hai lượt); dòng 4 ở `L07-2-15` và `L07-3-11` (lần ghé đầu, sai số giá trị tại $w_{\mathrm{TD}}$), `L07-3-10` (bảng so sánh, cận (9.14) cho nhiệm vụ tiếp diễn), bài tập `L07-3-12`; dòng 5 ở `L07-5-08` (bảng có/không), "Câu hỏi:" `L07-5-09`, bài tổng hợp `L07-5-10`, `L07-5-11`.
- Năng lực "nêu giả thiết hội tụ" của mục tiêu 3 nằm ở dòng 4 (so sánh hai điểm dừng kèm giả thiết của từng định lý, `L07-2-12`, `L07-3-08`); cận (9.14) của mục tiêu 5 ở `L07-3-10`.
- Bài 07.9, 07.10 ghi "mở rộng mục Đọc thêm 'Đặc trưng thường dùng'" chứ không ghi số mục tiêu; chúng dựng vector đặc trưng theo Định nghĩa 07.3, nên xếp vào dòng 1. Bài 07.8 ghi "mở rộng Mục tiêu học tập 3 sang bài toán điều khiển": dòng 3.
- Trang khung (bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm, tiêu đề mạch, mạch "Tổng kết") phục vụ cả bài; trang bài toán, ví dụ và ứng dụng của mạch 1 cho dữ liệu của mọi mục tiêu.

### 1.4 Khung lý thuyết chung

- **Bài toán:** dự đoán với xấp xỉ hàm (Định nghĩa 07.1): từ các lượt của $\pi$ cố định và một hàm đặc trưng $x$ chọn trước, tìm $w$ để $\hat v(\cdot,w)$ gần $v_\pi$ ở trạng thái $\pi$ hay ghé; điều khiển với xấp xỉ hàm (Định nghĩa 07.2): tìm $w$ để chính sách tham lam hay ε-tham lam theo $\hat q(\cdot,\cdot,w)$ có giá trị cao.
- **Đối tượng:** $x(s)$, $x(s,a)\in\mathbb R^d$ ($x=0$ ở trạng thái kết thúc); $w\in\mathbb R^d$; $\hat v(s,w)=w^\top x(s)$, $\hat q(s,a,w)=w^\top x(s,a)$; $h$, $\eta$, $\mu$; $\overline{\mathrm{VE}}$; mục tiêu $Y_t$ và sai số $Y_t-\hat v(S_t,w)$; $\Phi$, $D$, $\Pi$, $\mathbf A$, $\mathbf c$; $w_{\mathrm{MC}}$, $w_{\mathrm{TD}}$; chính sách hành vi $b$.
- **Giả thiết:** $\mathcal S$ hữu hạn trong các kết quả dạng ma trận; luật môi trường không đổi; phần thưởng và đặc trưng bị chặn; $0\le\gamma<1$; lượt kết thúc với xác suất 1; $\Sigma_\mu$ khả nghịch (cột của $\Phi$ độc lập tuyến tính); bước học Robbins–Monro. Các định lý hội tụ chỉ phát biểu cho dữ liệu theo chính sách (Định lý 07.12, 07.19).
- **Chuỗi định nghĩa → kết quả → phương pháp:** hàm tuyến tính (Định nghĩa 07.3) → lan cập nhật (Mệnh đề 07.5) → $\mu$, $\overline{\mathrm{VE}}$ (Định nghĩa 07.6, 07.7) → cực tiểu $w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu$ (Mệnh đề 07.8) → Monte Carlo gradient là gradient ngẫu nhiên (Mệnh đề 07.9, Định lý 07.12) → bán gradient (Định nghĩa 07.14) → điểm cố định $\mathbf Aw=\mathbf c$, toán tử Bellman chiếu (Mệnh đề 07.18, Định lý 07.19) → đặc trưng cặp (Định nghĩa 07.21) → Sarsa bán gradient → Q-learning bán gradient → phân kỳ (Mệnh đề 07.28) → bộ ba bất ổn (Định nghĩa 07.29).
- **Giới hạn:** đặc trưng chọn trước và cố định; chỉ hàm tuyến tính; không có bảo đảm chung cho học khác chính sách với bootstrap; cận (9.14) chỉ cho nhiệm vụ tiếp diễn, với $\mu$ là phân bố dừng.

### 1.5 Ánh xạ NT-RL-14 (hai bài toán, mỗi bài toán một vòng đủ và một vòng rút gọn)

| Bước | Bài toán 1: Monte Carlo gradient (mạch 2, vòng đủ) | Bài toán 1: TD(0) bán gradient (mạch 3, vòng rút gọn) | Bài toán 2: Sarsa bán gradient (mạch 4, vòng đủ) | Bài toán 2: Q-learning bán gradient (mạch 5, vòng rút gọn) |
|---|---|---|---|---|
| 1 bài toán | `L07-1-05` (bảng tra khi trạng thái nhiều), `L07-1-06` (hàng "Dự đoán", Định nghĩa 07.1) | — | `L07-1-06` (hàng "Điều khiển"); `L07-4-01` (Định nghĩa 07.2 đầy đủ: chọn hành động cần giá trị của cặp) | — |
| 2 ví dụ, mốc thô | `L07-1-07` (xe đua với một tham số; không $w$ nào khớp $v_{\pi_{\mathrm{deu}}}$; $w=0$ sai ở cả hai trạng thái) | — | `L07-4-02` (đặc trưng cặp trên xe đua) | — |
| 3 ứng dụng có nguồn | `L07-1-09` | — | `L07-4-03` | — |
| 4 tính chất | `L07-2-01`–`L07-2-07` (hàm tuyến tính, đặc trưng, lan cập nhật, $\mu$, $\overline{\mathrm{VE}}$, cực tiểu) | — | `L07-4-04` (đặc trưng quyết định chính sách tham lam đạt được) | — |
| 9 giới hạn có số | — | `L07-3-01`: ở lượt 1, Monte Carlo gradient chỉ có mục tiêu khi hết bốn bước | — | `L07-5-01`: nếu dừng với $\varepsilon=\tfrac12$, Sarsa cho $\hat q(\mathrm M,\mathrm{ch})=\tfrac{743}{729}$, giá trị của chính sách còn thăm dò |
| 5 ý tưởng + cập nhật tính tay | `L07-2-08`: $G_0=\tfrac74$, $w=\tfrac7{16}$ | `L07-3-02`: $Y_0=2$, $\delta_0=2$, $w=\tfrac12$; `L07-3-03` (bán gradient so với gradient đầy đủ) | `L07-4-05`: $Y_0=2$, $w=(0;\tfrac12)$ | `L07-5-01`: $Y_2=\tfrac{21}8$ so với $\tfrac52$ của Sarsa, $w=(\tfrac58;\tfrac{33}{32})$ |
| 6 listing + chạy tay | `L07-2-09`; `L07-2-10` | `L07-3-04` (dòng đổi tô); `L07-3-05` (cột Monte Carlo cạnh bên) | `L07-4-06`; `L07-4-07` | `L07-5-02` (dòng đổi tô); `L07-5-03` (cột Sarsa cạnh bên) |
| 7 cài đặt | `L07-2-11` | ghi chú diễn giả `L07-3-04` | `L07-4-08` | ghi chú diễn giả `L07-5-02` |
| 8 đánh giá | `L07-2-12`–`L07-2-14` (Định lý 07.12, ý tưởng chứng minh, chi phí và hai loại sai số) | `L07-3-06`–`L07-3-10` (hướng trung bình, điểm cố định, Bellman chiếu, Định lý 07.19, $\mathbf A$ xác định dương, so sánh, cận (9.14)) | `L07-4-09` (điểm dừng nhất quán; nhất quán chưa là hội tụ; bảo đảm khi $\pi$ cố định) | `L07-5-04`–`L07-5-08` (điểm dừng khi học khác chính sách, không có bảo đảm tổng quát; phản ví dụ TD(0) dự đoán khác chính sách; bộ ba bất ổn) |
| 10 câu hỏi, bài tập | `L07-2-15`, `L07-2-16` (Bài tập 07.2, phần mới) | `L07-3-11`, `L07-3-12` (Bài tập 07.4) | `L07-4-10`, `L07-4-11` (Bài tập 07.8) | `L07-5-09`; bài tổng hợp `L07-5-10`, `L07-5-11` (Bài tập 07.6 đổi số, lời giải trên mặt trang) |

- **Vòng đủ** (Monte Carlo gradient, Sarsa bán gradient): ý tưởng với một cập nhật tính tay và câu "tương tự … nhưng khác ở …" → listing tách thủ tục con có tên (`TÍNH-LỢI-TỨC`, `CẬP-NHẬT-GRADIENT`; `CHỌN-ε-THAM-LAM`, `MỤC-TIÊU-SARSA`) → chạy tay hiện dần trên lượt 1, lượt 2 → "Cài đặt" (không mã; tên hàm khớp ghi chú ở ghi chú diễn giả) → đánh giá: điểm dừng, điều kiện hội tụ, chi phí, giới hạn.
- **Vòng rút gọn** (TD(0) bán gradient, Q-learning bán gradient): giới hạn có số của thuật toán trước → ý tưởng với một cập nhật tính tay → listing chỉ tô dòng đổi → chạy tay trên cùng hai lượt, cột của thuật toán trước cạnh bên → đánh giá. Điểm cài đặt của vòng rút gọn ở ghi chú diễn giả của listing (chỉ khác hàm mục tiêu).
- **Quan hệ tổng quát–riêng nói rõ trên mặt trang** (yêu cầu tác giả): mỗi câu viết "… cho lại …" hay "… là trường hợp riêng"; khóa mạch nói "trường hợp riêng":
  - bảng tra là hàm tuyến tính với đặc trưng chỉ thị (Hệ quả 07.4): `L07-2-02`;
  - gộp trạng thái là hàm tuyến tính với đặc trưng chỉ thị của nhóm: `L07-2-02`;
  - Monte Carlo gradient với đặc trưng chỉ thị là Monte Carlo mọi lần ghé dạng bảng của Bài 05: `L07-2-09`;
  - TD(0) bán gradient với đặc trưng chỉ thị là TD(0) dạng bảng (Hệ quả 07.16): `L07-3-04`;
  - đặc trưng chỉ thị của cặp cho lại bảng $Q$, nên Sarsa bán gradient với đặc trưng ấy là Sarsa dạng bảng (Hệ quả 07.22): `L07-4-02` (câu trên mặt trang), câu nối `L07-4-06` (thuật toán);
  - Q-learning bán gradient với đặc trưng chỉ thị của cặp là Q-learning dạng bảng: `L07-5-02`;
  - bảng tra là trường hợp riêng của hàm tuyến tính, nhắc lại ở bảng kết quả `L07-6-02`.

### 1.6 Màu (NT32)

| Macro | Lớp | Đại lượng | Màu |
|---|---|---|---|
| `\tA` | `term-a` | phần thưởng $r$, $R_{t+1}$ | #B15A2B |
| `\tB` | `term-b` | $\gamma$ | #1565C0 |
| `\tC` | `term-c` | mục tiêu cập nhật $Y$, $Y_t$, $G_t$ khi đóng vai mục tiêu, ảnh Bellman $T_\pi\Phi w$ | #7B5EA7 |
| `\tD` | `term-d` | giá trị $\hat v$, $\hat q$, $v_\pi$, $V$, $Q$ | #00796B |

- $w$, $x(s)$, $x(s,a)$, $\alpha$, $\mu$, $\delta_t$, $\mathbf A$, $\mathbf c$ không tô; chúng được đánh dấu bằng `\underbrace` và dòng chú giải. Màu giữ như Bài 05–06 (cùng bộ hình, `scratchpad/lec07/hinh/danh-sach.md`).
- Màu không bao giờ là kênh duy nhất: mỗi số hạng có nhãn hay chú giải bằng chữ.
- Hình: chậm nét liền, nhanh nét đứt, luôn kèm chữ; nền vàng #FFE9A8 đánh dấu phần đổi; ô đổi của bảng chạy tay dùng `td.trace-cell-changed`. Trong mục tiêu, $\tfrac12$ là $\gamma$ (xanh); trong quy tắc cập nhật, $\tfrac14$ là $\alpha$ (đen).
- KaTeX: không `\tag`, không chữ Việt trong `\text{}` (NT26); trạng thái và hành động chữ đứng: $\mathrm M$, $\mathrm N$, $\mathrm Q$, $\mathrm{ch}$, $\mathrm{nh}$, $\pi_{\mathrm{deu}}$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_1$, $w_{\mathrm{MC}}$, $w_{\mathrm{TD}}$. Nhãn `\underbrace` viết `_{(1)}`, chữ của nhãn ở dòng chú giải.

### 1.7 Công thức trung tâm mỗi mạch (NT31, NT32)

| Mạch | Công thức | Số hạng có nhãn | Dòng thay số (ví dụ của mạch) | Trang |
|---|---|---|---|---|
| 2 | $\hat v(s,w)=\sum_i\underbrace{w_i}_{(1)}\underbrace{x_i(s)}_{(2)}$ | (1) tham số dùng chung; (2) đặc trưng thứ $i$ của $s$ | $\tD{\hat v(\mathrm N,w)}=w\cdot2$ | `L07-2-01` |
| 2 | $\overline{\mathrm{VE}}(w)=\sum_s\underbrace{\mu(s)}_{(1)}\underbrace{\bigl[\tD{v_\pi(s)}-\tD{\hat v(s,w)}\bigr]^2}_{(2)}$ | (1) tỉ lệ bước ở $s$; (2) bình phương sai số ở $s$ | $w=0$: $\tfrac34\bigl(\tfrac{24}{17}\bigr)^2+\tfrac14\bigl(\tfrac{84}{17}\bigr)^2=\tfrac{2196}{289}\approx7{,}60$ | `L07-2-05` |
| 2 | $w\leftarrow w+\alpha\,\bigl[\underbrace{\tC{G_t}}_{(1)}-\underbrace{\tD{\hat v(S_t,w)}}_{(2)}\bigr]\underbrace{x(S_t)}_{(3)}$ | (1) lợi tức; (2) dự đoán; (3) đặc trưng của trạng thái được ghé | $w=0+\tfrac14\bigl(\tfrac74-0\bigr)\cdot1=\tfrac7{16}$ | `L07-2-08` |
| 3 | $w\leftarrow w+\alpha\,\bigl[\underbrace{\tC{Y_t}}_{(1)}-\tD{\hat v(S_t,w)}\bigr]\underbrace{\nabla\tD{\hat v(S_t,w)}}_{(2)}$ | (1) mục tiêu, giữ như hằng số; (2) đạo hàm chỉ qua ước lượng hiện tại, bằng $x(S_t)$ | $Y_0=\tA2+\tB{\tfrac12}\cdot0=2$, $\delta_0=2$, $w=0+\tfrac14\cdot2\cdot1=\tfrac12$ | `L07-3-02` |
| 3 | $\mathbb E[\delta_t\,x_t]=\underbrace{\mathbf c}_{(1)}-\underbrace{\mathbf A}_{(2)}w$, $x_t=x(S_t)$ | (1) phần thưởng kéo theo đặc trưng; (2) đặc trưng hiện tại trừ đặc trưng kế, chiết khấu | $\mathbf A=\tfrac{35}{32}$, $\mathbf c=-\tfrac98$, $w_{\mathrm{TD}}=-\tfrac{36}{35}$ | `L07-3-06` |
| 4 | $\tC{Y_t}=\underbrace{\tA{R_{t+1}}}_{(1)}+\tB\gamma\,\underbrace{\tD{\hat q(S_{t+1},A_{t+1},w)}}_{(2)}$ | (1) thưởng một bước; (2) giá trị có tham số của cặp kế tiếp đã chọn | $Y_0=\tA2+\tB{\tfrac12}\cdot0=2$, $w=(0;\tfrac12)$ | `L07-4-05` |
| 5 | $\tC{Y_t}=\tA{R_{t+1}}+\tB\gamma\,\underbrace{\max_a\tD{\hat q(S_{t+1},a,w)}}_{(1)}$ | (1) giá trị kế tiếp theo chính sách tham lam | $Y_2=\tA2+\tB{\tfrac12}\max(\tfrac54;1)=\tfrac{21}8$ | `L07-5-01` |

- Mỗi trang có công thức trung tâm có một dòng "Trực quan." (NT31). Dòng thay số viết một phép tính mỗi dòng và kết thúc ở một số dùng lại trên trang sau.
- Mỗi kết quả chính có một dòng "vì" hay trang "Ý tưởng chứng minh": Mệnh đề 07.5 (`L07-2-03`, "vì $\hat v(s,w)=w^\top x(s)$"), Mệnh đề 07.8 (`L07-2-07`, gradient bằng 0), Mệnh đề 07.9 (`L07-2-08`, "vì $\mathbb E[G_t\mid S_t]=v_\pi$"), Định lý 07.12 (`L07-2-13`), Mệnh đề 07.18 (`L07-3-06`, lấy kỳ vọng theo $\mu$), Định lý 07.19 (`L07-3-09`), Mệnh đề 07.28 (`L07-5-06`), Nhận xét 07.25 (`L07-4-09`, nguồn ở ghi chú diễn giả).

### 1.8 Ký hiệu và thuật ngữ

- Ký hiệu theo Bảng ký hiệu của ghi chú: $w$, $x(s)$, $x(s,a)$ chữ thường không đậm; chỉ $\mathbf A$, $\mathbf c$ in đậm. Vector viết $(a;b)$. Trên xe đua: giá trị $(v(\mathrm M);v(\mathrm N))$; tham số điều khiển $w=(w_{\mathrm{ch}};w_{\mathrm{nh}})$; bảng $\hat q$ trên mặt trang luôn là bảng hai hàng Mát, Nóng và hai cột chậm, nhanh; thứ tự bốn số $(\mathrm M,\mathrm{ch};\mathrm M,\mathrm{nh};\mathrm N,\mathrm{ch};\mathrm N,\mathrm{nh})$ chỉ ở storyboard và ghi chú diễn giả. Ma trận của bổ đề xác định dương là $B=D(I-\gamma P_\pi)$ (ghi chú đổi tên từ $M$).
- Tên được giải thích ở lần dùng đầu trên mặt trang (yêu cầu tác giả 2026-12-27):
  - Mát (M), Nóng (N), Quá nhiệt (Q), chậm (ch), nhanh (nh): nhãn hình `L07-1-07`; mức nóng $x$: dòng đầu `L07-1-07`; thứ tự (Mát; Nóng): hàng của bảng `L07-1-07` và nhãn hình `L07-2-02`;
  - $\pi_{\mathrm{deu}}$: dòng đầu `L07-1-07` ("chọn đều");
  - lượt 1, lượt 2: hai lớp hình `L07-1-07` (dải "lượt 1: …", "lượt 2: …"), dùng lại ở mọi bảng chạy tay;
  - $w$, $x$: `L07-1-07` (cột "Dự đoán $w\,x(s)$"); $x(s)\in\mathbb R^d$, $d$: định nghĩa ở `L07-2-01`; $e$ (mục tiêu trừ dự đoán): `L07-2-03`; $h$ (phân bố trạng thái đầu), $P_\pi$: `L07-2-04`;
  - $\eta$, $\mu$: `L07-2-04`; $\overline{\mathrm{VE}}$: `L07-2-05`; $\Sigma_\mu$, $z_\mu$, $w_{\mathrm{MC}}$: `L07-2-07`; $\kappa$ (hằng của bước học): `L07-2-11`;
  - $Y_t$, $\delta_t$: `L07-3-02`; $\mathbf A$, $\mathbf c$, $w_{\mathrm{TD}}$: `L07-3-06`; $\Phi$ (mỗi hàng là đặc trưng của một trạng thái), $\Pi$, $T_\pi$: `L07-3-07`; $D$, $B$: `L07-3-09`;
  - $x(s,a)$, $e_a$, $w_{\mathrm{ch}}$, $w_{\mathrm{nh}}$: `L07-4-02`; $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_1$: `L07-4-04`; $\varepsilon$, CHỌN-ε-THAM-LAM: dòng "Nhắc lại:" `L07-4-06`;
  - $m$ (số hành động): `L07-4-08`, nhắc ở `L07-5-02`; $b$: `L07-5-04`; $s_1$, $s_2$, $\gamma$, $\alpha$ của mảnh hai trạng thái: `L07-5-05`.
- Thuật ngữ (VP-RL-11): tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu trên trang nội dung. Lần đầu: xấp xỉ hàm (function approximation) `L07-1-05`; bảng tra (lookup table) `L07-1-05`; khái quát hóa (generalization) `L07-2-03`; đặc trưng (feature) `L07-1-03`; vector đặc trưng (feature vector) `L07-2-01`; đặc trưng chỉ thị (indicator feature), gộp trạng thái (state aggregation) `L07-2-02`; phân bố ghé theo lượt (on-policy distribution) `L07-2-04`; sai số giá trị (value error) `L07-2-05`; Monte Carlo gradient (gradient Monte Carlo) `L07-2-08`; bán gradient (semi-gradient) `L07-3-02`; điểm cố định TD (TD fixed point) `L07-3-06`; toán tử Bellman chiếu (projected Bellman operator) `L07-3-07`; xác định dương (positive definite) `L07-3-09`; đặc trưng của cặp (state–action features) `L07-4-02`; bộ ba bất ổn (deadly triad) `L07-5-07`; bootstrap: `L07-5-07` (mục tiêu dùng ước lượng hiện tại).
- Chữ viết tắt viết đủ ở lần đầu: TD "sai phân thời gian" (`L07-1-02`). Nhãn hình "MC" và chỉ số $w_{\mathrm{MC}}$ chỉ Monte Carlo gradient, dùng sau khi tên đủ đã có ở `L07-2-07`.
- Tên thuật toán viết hoa: MC-GRADIENT, TD0-BÁN-GRADIENT, SARSA-BÁN-GRADIENT, Q-LEARNING-BÁN-GRADIENT; thủ tục con TÍNH-LỢI-TỨC, CẬP-NHẬT-GRADIENT, MỤC-TIÊU-TD, CHỌN-ε-THAM-LAM, MỤC-TIÊU-SARSA, MỤC-TIÊU-CỰC-ĐẠI (theo Thuật toán 07.10, 07.15, 07.23, 07.27 của ghi chú). Tên hàm Python ở ghi chú diễn giả trang cài đặt: `compute_returns`, `gradient_step`, `mc_gradient` (notebook `mc_linear`), `td_target`, `td0_semi_gradient` (notebook `td0_linear`), `x_sa`, `q_values`, `epsilon_greedy_action`, `sarsa_target`, `sarsa_semi_gradient`, `max_target`, `q_learning_semi_gradient`.

### 1.9 Câu hỏi mỗi mạch và hiểu nhầm (NT33, TB22)

| Mạch | Trang | Câu hỏi | Đáp án đúng | Phương án sai ↔ hiểu nhầm (nguồn) |
|---|---|---|---|---|
| 1 | `L07-1-08` | Cập nhật ở Mát tăng $w$ thêm $\tfrac7{16}$. Dự đoán ở Nóng tăng bao nhiêu? | C. $\tfrac78$ | A. $0$: nghĩ như bảng tra, cập nhật chỉ chạm trạng thái được ghé (Sutton và Barto 2018, tr. 198: khái quát hóa); B. $\tfrac7{16}$: bỏ qua mức nóng $x(\mathrm N)=2$. Phương án "không tính được khi chưa ghé Nóng" bỏ vì trần 40 (cùng hiểu nhầm với A) |
| 2 | `L07-2-15` | Monte Carlo gradient lần ghé đầu cân đều hai trạng thái. Với Robbins–Monro, $w_k$ tới đâu? | B. $-\tfrac{144}{85}$ | A. $-\tfrac{96}{119}$: dùng lại cực tiểu theo $\mu$ của mọi lần ghé, quên rằng lần ghé đầu đổi trọng số (Nhận xét 07.13); C. $\tfrac{24}{17}$: nghĩ mục tiêu không chệch thì ước lượng tới giá trị thật |
| 3 | `L07-3-11` | Trên xe đua, sai số giá trị tại $w_{\mathrm{TD}}$ so với cực tiểu thế nào? | B. lớn hơn 1,3 % ($\tfrac{76}{75}$, theo phân rã sai số của `L07-2-14`) | A. bằng nhau: nghĩ TD(0) bán gradient là gradient ngẫu nhiên của $\overline{\mathrm{VE}}$ (Sutton và Barto 2018, tr. 202); C. nhỏ hơn: quên rằng $w_{\mathrm{MC}}$ là cực tiểu duy nhất; D. gấp đôi, đúng cận: đọc cận (9.14) như đẳng thức, và cận chỉ cho nhiệm vụ tiếp diễn |
| 4 | `L07-4-10` | Xe đua, $\varepsilon=\tfrac12$. Giả sử tham lam $\pi_{\mathrm{nh}}$, điểm cố định TD là $(-0{,}323;-3{,}082)$. Có nhất quán không? | B. không: $-0{,}323>-3{,}082$, tham lam theo $w$ đó là $\pi_{\mathrm{ch}}$ | A. có: nghĩ mọi điểm cố định TD trên cặp là điểm dừng, quên điều kiện nhất quán (ghi chú, đoạn trước Ví dụ 07.16); C. tùy $\alpha$: nghĩ bước học quyết định điểm dừng (bước học hằng chỉ đổi độ dao động, Nhận xét 07.25). Câu của dàn ý ($\pi_1$ với GLIE) bỏ vì `L07-4-04` đã in "$\pi_1$ tối ưu nằm ngoài lớp này" (mục 7, lệch 9) |
| 5 | `L07-5-09` | Q-learning bán gradient trên xe đua được bảo đảm gì? | B. có điểm dừng nhất quán (điểm dừng chưa chắc ổn định, nên chưa suy ra hội tụ) | A. hội tụ vì có điểm dừng: nghĩ tồn tại điểm dừng kéo theo hội tụ; C. phân kỳ vì đủ bộ ba: đọc bộ ba như định lý phân kỳ, trong khi nó chỉ là nguy cơ (Nhận xét 07.30; Sutton và Barto 2018, tr. 263–264). Phương án "thiếu bootstrap" của bản trước bỏ: tồn tại điểm dừng không bác được phân kỳ (bản chấm toàn bài vòng 2 §4.7). Câu của dàn ý (chọn thuật toán có đủ ba) bỏ vì bảng `L07-5-08` đã in cờ ba yếu tố (mục 7, lệch 12) |

- Mỗi câu hỏi có đúng một phương án đúng; "Lời giải:" là fragment trên cùng trang, loại từng phương án sai bằng một lý do.
- Câu hỏi đặt sau ý chính cuối của mạch (đánh giá) và không hỏi lại số đã in ở trang trước (NT33; quyết định điều phối vòng 1, điểm 3): $\hat v(\mathrm N)$ tăng $\tfrac78$ chỉ in ở `L07-2-03`, sau câu hỏi `L07-1-08`; $-\tfrac{144}{85}$ (lần ghé đầu) không in ở trang nào trước `L07-2-15`; tỉ số $\tfrac{76}{75}$ chỉ ở lời giải `L07-3-11`, và bảng `L07-3-10` không in số $\overline{\mathrm{VE}}$ tại hai điểm; điểm quanh $\pi_{\mathrm{nh}}$ không in ở `L07-4-09`; `L07-5-08` không có hàng Q-learning bán gradient. Câu hỏi là trang riêng; lời giải là fragment trên cùng trang (đề xuất "câu hỏi bị trả lời trước" khi lời giải là fragment: bác bỏ theo quyết định điều phối).
- Cách dùng trên lớp (chỉ ở storyboard, VP5, VP8): giơ tay chọn phương án trong một phút, rồi bấm hiện lời giải.

### 1.10 Quy ước markup (`order_check.py`)

- Mạch 1 `data-mach="mo-dau"`; mạch 2 `data-mach="chinh" data-bai-toan="1"`; mạch 3 `data-mach="cai-tien" data-bai-toan="1"`; mạch 4 `data-mach="chinh" data-bai-toan="2"`; mạch 5 `data-mach="cai-tien" data-bai-toan="2"`; mạch 6 `data-mach="tong-ket"` (khuôn hai bài toán của deck 04).
- Bài toán 1: `bai-toan` `L07-1-05`, `vi-du` `L07-1-07`, `ung-dung` `L07-1-09`, `tinh-chat` đầu tiên `L07-2-01`, mỗi trang mang `data-bai-toan="1"`. Bài toán 2: `bai-toan` `L07-4-01`, `vi-du` `L07-4-02`, `ung-dung` `L07-4-03`, `tinh-chat` `L07-4-04`, mỗi trang mang `data-bai-toan="2"` (khuôn `L04-4-01`–`L04-4-03`). `L07-1-06` (Định nghĩa 07.1) mang `data-buoc="bai-toan"` và `data-bai-toan="1"` (một giá trị mỗi trang).
- `data-thuat-toan`: `mc-gradient` (`L07-2-08`–`L07-2-15`), `td0-ban-gradient` (`L07-3-01`–`L07-3-11`), `sarsa-ban-gradient` (`L07-4-05`–`L07-4-10`), `q-learning-ban-gradient` (`L07-5-01`–`L07-5-09`). `data-vai`: `chinh` ở `L07-2-09`, `L07-4-06`; `cai-tien` ở `L07-3-04`, `L07-5-02`.
- Máy kiểm: `y-tuong` trước listing (`L07-2-08`; `L07-3-02`, `L07-3-03`; `L07-4-05`; `L07-5-01`); trang ngay sau listing là `chay-tay` có `.fragment` (`L07-2-10`, `L07-3-05`, `L07-4-07`, `L07-5-03`); vai `chinh` có `cai-dat` (`L07-2-11`, `L07-4-08`) và `danh-gia` (`L07-2-12`, `L07-4-09`) sau; vai `cai-tien` có `danh-gia` sau (`L07-3-06`, `L07-5-04`); mỗi mạch `chinh`/`cai-tien` có `cau-hoi` và `bai-tap`. Ghi chú diễn giả của `L07-1-09`, `L07-4-03` có năm và "Nguồn".
- Listing: `div.algo-listing-cols` (hai cột, `code-left`), `pre.algo-listing` > `code.hljs.nohighlight[data-noescape data-trim]`, `span.algo-name`, `span.line-changed` (dòng đổi), `span.algo-comment` ("▷ …"), một TAB mỗi mức thụt. Mỗi thủ tục ≤ 20 dòng, mỗi cột ≤ 14 dòng.
- Chạy tay: `table.trace.calc`, mỗi lượt bấm một hàng `tr.trace-step.fragment[data-fragment-index]` ứng một lần chạy các dòng của listing được ghi ở ghi chú diễn giả; ô đổi `td.trace-cell-changed`; fragment chỉ thêm, không xóa.
- Hình nhiều lớp: `figure.trace-stack` với `anchor-two-rows-summary-base.svg` và ba lớp `-l1`…`-l3` ở `L07-6-01` (mục "Hình cần sửa khi dựng").
- Mã trang `L07-k-mm` (NGUYEN-TAC-HOC-PHAN §5): bìa `L07-1-01`; trang tiêu đề mạch `L07-k-00`, `id="mach-k"`, `section.strand-title`. Ánh xạ từ mã dàn ý ở mục 7.1.
- Không có "Bước <số>" trên mặt trang hay trong ghi chú diễn giả; không mã trang, không huy hiệu số ngoài danh sách đánh số trên cùng trang; không nêu tên hay số hiệu bài sau trên mặt trang (`luat-co-dinh.md`).

### 1.11 Sơ đồ neo (TB2, NT-RL-14)

- `anchor-two-rows-out-deck.svg` (H6; hàng "Dự đoán": "Hàm tuyến tính, sai số giá trị" → "Monte Carlo gradient" → "TD(0) bán gradient"; hàng "Điều khiển": "Sarsa bán gradient" → "Q-learning bán gradient"; đầu mỗi hàng hình nhỏ của đầu ra cần học; mũi tên dọc "từ trạng thái sang cặp"; ô "Tổng kết") ở `L07-1-04`.
- `anchor-two-rows-summary-base.svg` + ba lớp ở `L07-6-01`, cùng hình học với `L07-1-04`, hiện dần: mục tiêu dưới từng thuật toán, ba ô của bộ ba bất ổn, giới hạn trên cạnh; dải "đặc trưng chọn tay" (H1 ở mục "Hình cần sửa khi dựng").
- Trang tiêu đề mạch không có bản thu nhỏ: NT-RL-18 chỉ cho `h2` và `p.strand-keys`, như deck 01–06. Bản thu nhỏ `anchor-two-rows-l2…l5.svg` không vẽ (mục 8, điểm 1).

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề mạch | Chức năng | Đầu vào | Đầu ra | Đóng góp cho câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---:|---:|
| 1. Mở đầu | `mo-dau` | không (bìa `L07-1-01`) | đặt bài toán dự đoán và điều khiển với xấp xỉ hàm (`L07-1-06`, hai hàng); xe đua với một tham số và hai lượt chung; ứng dụng | Bài 05–06: bảng $V$, $Q$ học từ các lượt, mỗi ô chỉ học từ lần ghé của nó | Lunar Lander: $1\,896$ trên $9\,216$ ô có ước lượng; xe đua với $x=(1;2)$, không $w$ nào khớp $v_{\pi_{\mathrm{deu}}}$ | nêu câu hỏi; cho thấy cần hàm dùng chung tham số và cần một thước đo sai | 10 | 14 |
| 2. Hàm giá trị tuyến tính và Monte Carlo gradient | `chinh`, bài toán 1 | `L07-2-00` (`#/2`) | hàm tuyến tính; đặc trưng; lan cập nhật; $\mu$, $\overline{\mathrm{VE}}$, $w_{\mathrm{MC}}$; MC-GRADIENT vòng đủ; Định lý 07.12; chi phí, hai loại sai số | không $w$ nào khớp $v_{\pi_{\mathrm{deu}}}$; cần cân sai số | $w_{\mathrm{MC}}=-\tfrac{96}{119}$, $\overline{\mathrm{VE}}\approx6{,}46$; $w=-5$ sau mỗi lượt với $\alpha=\tfrac14$; giới hạn: chờ hết lượt | cách thứ nhất: gradient ngẫu nhiên của $\overline{\mathrm{VE}}$ với mục tiêu lợi tức | 17 | 30 |
| 3. TD(0) bán gradient và điểm cố định TD | `cai-tien`, bài toán 1 | `L07-3-00` (`#/3`) | mục tiêu TD; bán gradient; TD0-BÁN-GRADIENT; $\mathbf A$, $\mathbf c$; Bellman chiếu; Định lý 07.19; so sánh | Monte Carlo gradient chỉ có mục tiêu khi hết lượt | $w_{\mathrm{TD}}=-\tfrac{36}{35}$, $\overline{\mathrm{VE}}$ gấp $\tfrac{76}{75}$ cực tiểu; bảo đảm chỉ theo chính sách | cách thứ hai: cập nhật sau mỗi chuyển, hội tụ về điểm cố định của toán tử Bellman chiếu | 13 | 26 |
| 4. Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính | `chinh`, bài toán 2 | `L07-4-00` (`#/4`) | đặc trưng cặp; chính sách tham lam đạt được; ứng dụng điều khiển; SARSA-BÁN-GRADIENT vòng đủ; điểm dừng nhất quán | dự đoán xong, chọn hành động cần giá trị của cặp | $w=(\tfrac3{32};-5)$ sau hai lượt; điểm dừng $(1{,}019;-0{,}885)$ với $\varepsilon=\tfrac12$; $\pi_1$ không đạt được | điều khiển theo chính sách bằng cùng khung cập nhật trên cặp | 12 | 22 |
| 5. Q-learning bán gradient và bộ ba bất ổn | `cai-tien`, bài toán 2 | `L07-5-00` (`#/5`) | mục tiêu cực đại; Q-LEARNING-BÁN-GRADIENT; điểm dừng khi học khác chính sách; mảnh hai trạng thái; bộ ba bất ổn; bài tổng hợp | nếu dừng với $\varepsilon=\tfrac12$, Sarsa cho $\hat q(\mathrm M,\mathrm{ch})=\tfrac{743}{729}$, giá trị của chính sách còn thăm dò | $w=(\tfrac{51}{64};-5)$ sau hai lượt; điểm dừng nhất quán, không bảo đảm tổng quát; hệ số $\tfrac98$ mỗi cập nhật trên mảnh hai trạng thái ($w_0\ne0$); ba yếu tố | học chính sách tham lam từ dữ liệu thăm dò, và điều kiện làm tham số phân kỳ | 12 | 20 |
| 6. Tổng kết | `tong-ket` | `L07-6-00` (`#/6`) | sơ đồ neo với mục tiêu, lớp bộ ba bất ổn và giới hạn trên cạnh; bảng kết quả; bảng bốn phương pháp; câu trả lời có điều kiện; câu hỏi tự kiểm tra; bài tập về nhà; tài liệu | mạch 1–5 | câu trả lời của bài; giới hạn: đặc trưng chọn tay, bộ ba bất ổn có thể gây phân kỳ | trả lời câu hỏi trung tâm kèm giả thiết | 8 | 8 |
| **Tổng** | | | | | | | **72** | **120** |

**Liên kết giữa các mạch.**

- 1 → 2: không $w$ nào cho $\hat v=v_{\pi_{\mathrm{deu}}}$ ở cả hai trạng thái, nên cần nói sai ở trạng thái nào nặng bao nhiêu (mặt trang: câu nối `L07-2-04`).
- 2 → 3: ở lượt 1, Monte Carlo gradient chỉ có mục tiêu đầu tiên khi xe vào Quá nhiệt sau bốn bước (mặt trang: `L07-2-14`, `L07-3-01`).
- 3 → 4: hai thuật toán dự đoán đánh giá một chính sách cố định; muốn chọn hành động mà không đọc $p$, cần giá trị của cặp (mặt trang: `L07-4-01`).
- 4 → 5: nếu Sarsa với $\varepsilon=\tfrac12$ dừng, điểm dừng là giá trị của chính sách còn thăm dò, ví dụ $\hat q(\mathrm M,\mathrm{ch})=\tfrac{743}{729}$, không của chính sách tham lam (mặt trang: `L07-4-09`, `L07-5-01`).
- 5 → 6: bốn thuật toán cùng khung $w\leftarrow w+\alpha[Y-\hat v]x$, khác mục tiêu; các bảo đảm hội tụ của bài cần dữ liệu theo chính sách và giả thiết riêng (mặt trang: `L07-5-08`, `L07-6-01`, `L07-6-03`).

Số trang: 72 ≤ 72 (mục 6). Dàn ý có 70 trang; thêm trang ứng dụng của bài toán 2 (`L07-4-03`), trang chi phí và giới hạn của Monte Carlo gradient (`L07-2-14`), trang sơ đồ neo của tổng kết (`L07-6-01`); bớt trang khung chung (A10). Danh sách 72 mã trang ở mục 7.1 là chuẩn (mục 7, lệch 17).

## 3. Mục từng trang

### Mạch 1. Mở đầu

`#/1`, `data-mach="mo-dau"`, 10 trang, 14 phút; ghi chú phần mở chương, tiên quyết, §1.1–§1.3.

**Dòng dẫn (cho người viết, không lên trang).** Từ giới hạn của bảng tra trên Lunar Lander, đặt hai bài toán (dự đoán, điều khiển) với một hàm có tham số, rồi cho thấy trên xe đua với một tham số hai điều: một cập nhật lan sang trạng thái khác, và hàm không khớp được giá trị thật ở mọi trạng thái.

**Câu chuyện.** Bài 05–06 lưu một ô cho mỗi trạng thái hay mỗi cặp, và mỗi ô chỉ học từ lần ghé của chính nó. Trên Lunar Lander rời rạc hóa, $1\,958$ lượt kết thúc thật chỉ ghé $1\,896$ trong $9\,216$ ô. Bài toán dự đoán và bài toán điều khiển với xấp xỉ hàm đặt hàm có tham số vào chỗ bảng: dự đoán học $\hat v(s,w)$ cho một chính sách cố định, điều khiển học $\hat q(s,a,w)$ để chọn hành động. Xe đua với một tham số $w$ và mức nóng $x(\mathrm M)=1$, $x(\mathrm N)=2$ cho hai dự đoán $w$, $2w$ cùng dấu, trong khi hai giá trị thật trái dấu, nên không $w$ nào khớp $v_{\pi_{\mathrm{deu}}}$. Câu hỏi của mạch hỏi một cập nhật ở Mát đổi gì ở Nóng. Các hệ thống thực dùng tổ hợp tuyến tính của đặc trưng chọn trước, và mạch 2 bắt đầu từ đó.

**Thứ tự trên deck.** bìa → tiên quyết → mục tiêu → nội dung → bảng tra khi trạng thái nhiều → hai bài toán → xe đua với một tham số (có hai lượt dùng chung của bài) → câu hỏi về lan cập nhật → ứng dụng → vấn đề trung tâm. Bài toán (`bai-toan`, `L07-1-05`, `L07-1-06`) đứng trước ví dụ (`vi-du`, `L07-1-07`) theo `order_check.py` (vòng 1: đổi chỗ hai trang hai bài toán và xe đua, cổng NT và bản chấm mạch 1 §4.1); "Vấn đề trung tâm" (A05) cuối mạch như deck 04–06 (mục 7, lệch 2).

**Cụm khái niệm.** Mạch 1 không có khái niệm cốt lõi mới. Hai bài toán là khung của bài (mục 1.4); phi ví dụ của bài toán dự đoán (đọc được xác suất chuyển: quy hoạch động của Bài 03, không cần lượt) ở ghi chú diễn giả `L07-1-06`. Khái niệm "khái quát hóa" (tầng gọn, mục 9) bắt đầu ở câu hỏi `L07-1-08` và hoàn tất ở `L07-2-03` (định nghĩa, hình lan và không lan, phi ví dụ đặc trưng chỉ thị). Bảng hai ô của Bài 05 là trường hợp riêng của hàm tuyến tính (đặc trưng chỉ thị, `L07-2-02`), không phải phi ví dụ (vòng 1, bản chấm toàn bài §5.1).

#### `L07-1-01` Xấp xỉ hàm
- **Dữ liệu:** `data-buoc="bia"`; section ngoài `data-mach="mo-dau"`. Mã dàn ý A01.
- **Mặt trang:**
  - h3: "Học tăng cường và lập kế hoạch · Bài 07"
  - h1: "Xấp xỉ hàm"
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không đếm (bìa). Không dòng luận điểm (NT-RL-8, sửa 2026-12-26).
- **Ghi chú diễn giả:** Bài 05 và Bài 06 lưu giá trị trong một bảng, mỗi trạng thái hay mỗi cặp một ô. Bài này thay bảng bằng một hàm có ít tham số dùng chung cho mọi trạng thái. Ta học hàm đó bằng bốn thuật toán: Monte Carlo gradient và TD(0) bán gradient cho dự đoán, Sarsa và Q-learning bán gradient cho điều khiển, rồi xem khi nào tham số có thể phân kỳ. (≈ 80 âm tiết)
- **Lý do:** NT11, NT-RL-8. **Mục tiêu:** khung. **Liên kết:** → tiên quyết.
- **Quyết định:** sửa (bìa cũ có dòng luận điểm; bỏ theo NT-RL-8).

#### `L07-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`. Mã dàn ý A02.
- **Mặt trang:**
  - "**Nhắc lại:** Monte Carlo, TD (sai phân thời gian) sửa ô trạng thái; Sarsa, Q-learning sửa ô cặp."
  - hiển thị (`aligned`, hai dòng): $$\begin{aligned}\tD{V(s)}&\leftarrow\underbrace{\tD{V(s)}}_{(1)}+\underbrace{\alpha}_{(2)}\,\underbrace{\bigl[\tC Y-\tD{V(s)}\bigr]}_{(3)}\\ \tC Y&=\tC{G_t}\ \ (\text{Monte Carlo}),\qquad \tC Y=\tA{R_{t+1}}+\tB\gamma\,\tD{V(S_{t+1})}\ \ (\text{TD(0)})\end{aligned}$$
  - chú giải: "(1) giá trị cũ; (2) bước học; (3) mục tiêu trừ giá trị cũ."
- **Số đếm:** đo 32; trần 40. Một công thức hiển thị; nhãn `\underbrace` theo bản chấm mạch 1 (`L07-1-02`): khung "cũ + bước học × sai số" dùng lại ở mọi thuật toán của bài. Trong `\text{}` chỉ có tên riêng "Monte Carlo" và "TD(0)" (NT26). Phương trình Bellman, điều kiện Robbins–Monro và chính sách ε-tham lam được nhắc ở trang dùng chúng (`L07-3-07`, `L07-2-12`, `L07-4-06`).
- **Ghi chú diễn giả:** Dòng đầu là quy tắc chung của Bài 05: mục tiêu của Monte Carlo là lợi tức, mục tiêu của TD(0) là phần thưởng một bước cộng giá trị chiết khấu của trạng thái kế, với giá trị bằng 0 ở trạng thái kết thúc. Sarsa và Q-learning của Bài 06 làm như vậy trên ô của từng cặp trạng thái và hành động. Ở cả bốn thuật toán, một cập nhật chỉ đổi đúng một ô. Bài này giữ dạng "giá trị cũ cộng bước học nhân sai số" và thay ô bằng một vector tham số. (≈ 115 âm tiết)
- **Lý do:** NT11 ("Nhắc lại:" theo mục tiên quyết của ghi chú); "TD" có tên đầy đủ ở lần đầu. **Mục tiêu:** khung. **Liên kết:** ← bìa; → mục tiêu.
- **Quyết định:** sửa (trang cũ nhắc chuỗi năm trạng thái; vòng 1: nhãn ba thành phần của cập nhật, cặp ghi đủ "trạng thái–hành động").

#### `L07-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`. Mã dàn ý A03.
- **Mặt trang:**
Sau bài này, sinh viên có thể: rồi `ol` năm dòng của mục 1.3 (mỗi mục hiện dần).
- **Số đếm:** đo 59 (cả dòng mở); trần 80 (trang mục tiêu); mỗi dòng ≤ 12 âm tiết (NT-RL-13). "(feature)" ở dòng 1 là lần đầu "đặc trưng" lên mặt trang (VP-RL-11).
- **Ghi chú diễn giả:** Dòng một: tính độ thay đổi của hàm giá trị tuyến tính ở mọi trạng thái sau một cập nhật. Dòng hai: tính phân bố ghé, sai số giá trị và tham số cực tiểu. Dòng ba: chạy tay Monte Carlo gradient, TD(0) bán gradient cho dự đoán, Sarsa và Q-learning bán gradient cho điều khiển, trên hai lượt cho trước. Dòng bốn: tính điểm cố định TD, so với cực tiểu sai số giá trị, và nêu giả thiết của hai định lý hội tụ. Dòng năm: với một thuật toán cho trước, nói nó có dùng chung tham số, bootstrap và học khác chính sách hay không. (≈ 125 âm tiết)
- **Lý do:** NT11, NT-RL-13, NT34 (bảng ở mục 1.3). **Mục tiêu:** cả năm. **Liên kết:** ← tiên quyết; → nội dung.
- **Quyết định:** sửa `A03` của dàn ý (năm dòng định tính thay bảy mục tiêu có số; mục 7, lệch 1; vòng 1: dòng 3 nêu cả dự đoán và điều khiển).

#### `L07-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`. Mã dàn ý A04.
- **Mặt trang:**
  - hai cột: `ol` có liên kết bên trái, hình bên phải
    - "Mở đầu" (`#/1`)
    - "Hàm giá trị tuyến tính và Monte Carlo gradient" (`#/2`)
    - "TD(0) bán gradient và điểm cố định TD" (`#/3`)
    - "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính" (`#/4`)
    - "Q-learning bán gradient và bộ ba bất ổn" (`#/5`)
    - "Tổng kết" (`#/6`)
  - hình: `anchor-two-rows-out-deck.svg` (rộng 820 px, cột phải; hàng "Dự đoán" và hàng "Điều khiển"; đầu mỗi hàng một hình nhỏ của đầu ra cần học: "Mát → $\hat v$" ghi "đánh giá chính sách", "Mát → chậm, nhanh → $\hat q$" ghi "so sánh hành động"; thẻ "tính chất", "thuật toán", "cải tiến"; mũi tên dọc "từ trạng thái sang cặp"; ô "Tổng kết"; H6)
- **Số đếm:** đo 41; trần 80 (trang nội dung). Sáu mục danh sách: trang nội dung không chịu giới hạn bốn mục (`luat-co-dinh.md`). Nếu hai cột tràn 1280 px hay chữ hình dưới 15 px, đặt danh sách trên, hình dưới rộng 900 px (không thu nhỏ chữ).
- **Ghi chú diễn giả:** Hàng trên là bài toán dự đoán: hàm tuyến tính và sai số giá trị, rồi Monte Carlo gradient, rồi TD(0) bán gradient đổi mục tiêu. Hàng dưới là bài toán điều khiển: đầu ra là giá trị của từng hành động, để so sánh và chọn; Sarsa bán gradient đặt mục tiêu TD lên cặp trạng thái và hành động, rồi Q-learning bán gradient đổi sang mục tiêu cực đại. Mỗi mũi tên ngang giữ hàm có tham số và đổi mục tiêu cập nhật. Mạch 5 kết bằng điều kiện có thể làm tham số phân kỳ. (≈ 115 âm tiết)
- **Lý do:** NT11, TB2 (sơ đồ neo). **Mục tiêu:** khung. **Liên kết:** ← mục tiêu; → bảng tra.
- **Quyết định:** sửa (bảy mạch của bản cũ thành sáu; vòng 1: hình đầu ra của hai hàng, nhãn mũi tên dọc, H6).

#### `L07-1-05` Bảng tra khi trạng thái nhiều
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`. Mã dàn ý A06 (phần Ví dụ 07.1).
- **Mặt trang:**
  - "Chia nhỏ trạng thái liên tục thì bảng tra (lookup table) rất lớn."
  - hình: `lookup-coverage-deck.svg` (rộng 820 px, H7; nhãn lượt là "1 958 lượt kết thúc thật"; trái: thanh ngang "9 216 ô", phần tô "1 896 ô đã ghé" chiếm 20,6 %, phần còn lại "7 320 ô chưa ghé", dưới thanh "1 958 lượt kết thúc"; phải: hai ô kề "ô vừa sửa" (viền đậm, mũi tên cập nhật) và "ô kề: không đổi" (viền đứt))
  - "Xấp xỉ hàm (function approximation) cho các trạng thái dùng chung tham số."
- **Số đếm:** đo 26; trần 40 (trang có hình). Hình (tiêu đề hình "Lunar Lander") thay bảng số liệu, câu "ô chưa ghé giữ giá trị khởi tạo" và câu "cập nhật một ô không chạm ô khác" (NT30). `tabular-vs-parametric.svg` (có $w^\top x$ trước khi định nghĩa) không dùng ở trang này; $w^\top x$ ở `L07-2-01` (bản chấm mạch 1). Số 2 000 lượt và 42 lượt bị cắt ở ghi chú diễn giả.
- **Ghi chú diễn giả:** Notebook Lunar Lander chia sáu biến liên tục thành ba hay bốn khoảng và ghép với hai cờ chạm đất, được 9 216 ô. Trong 2 000 lượt huấn luyện, 42 lượt bị cắt ở 1 000 bước; 1 958 lượt kết thúc thật ghé 1 896 ô. Hơn bảy nghìn ô còn lại chỉ có giá trị khởi tạo. Bảng tra có ba giới hạn: số ô tăng theo hàm mũ của số biến, ô càng nhiều thì mỗi ô càng ít mẫu, và cập nhật một ô không đổi ô bên cạnh dù hai trạng thái chỉ khác chút ít về độ cao. Xấp xỉ hàm cho các trạng thái dùng chung tham số, nên một lần ghé dạy được cả trạng thái gần nó. (≈ 145 âm tiết)
- **Lý do:** NT-RL-14 bước 1 (bài toán: không gian lớn, số mẫu ít); số liệu Ví dụ 07.1. **Mục tiêu:** 1. **Liên kết:** ← nội dung; → hai bài toán.
- **Quyết định:** sửa (vòng 1: hình độ phủ thay bảng nhỏ, nêu trạng thái liên tục và lượt kết thúc thật; bản chấm mạch 1 `L07-1-05`).

#### `L07-1-06` Hai bài toán với xấp xỉ hàm
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`. Mã dàn ý A08 (Định nghĩa 07.1, phần điều khiển của Định nghĩa 07.2).
- **Mặt trang:**
  - "Học $w$ từ các lượt; đặc trưng chọn trước; không biết xác suất chuyển."
  - bảng `| Học $w$ để` (hai hàng; cột đầu là tên bài toán, ô tiêu đề trống):

    | | Học $w$ để |
    |---|---|
    | Dự đoán | với $\pi$ cố định, $\tD{\hat v(s,w)}$ gần $\tD{v_\pi(s)}$ nơi hay ghé |
    | Điều khiển | chọn chính sách tốt bằng $\tD{\hat q(s,a,w)}$ |
- **Số đếm:** đo 32; trần 40. Định nghĩa 07.1 đầy đủ ("Dữ liệu:" theo ghi chú: các lượt của $\pi$, $x(s)\in\mathbb R^d$, $x=0$ ở trạng thái kết thúc; $\gamma<1$) ở ghi chú diễn giả; Định nghĩa 07.2 đầy đủ ở `L07-4-01`. Bảng hai hàng thay hai hộp (bản chấm mạch 1: hai bài toán ngang hàng từ đầu).
- **Ghi chú diễn giả:** Cả hai bài toán giữ giả thiết của Bài 05 và 06: tác tử học từ các lượt, không đọc hàm động lực, mỗi lượt kết thúc với xác suất một. Dữ liệu thêm một hàm đặc trưng chọn trước, không đổi khi học, bằng 0 ở trạng thái kết thúc; $w$ là vector tham số cần học, $d$ là số đặc trưng. Bài toán dự đoán chỉ đòi gần giá trị thật ở trạng thái chính sách hay ghé, vì với số tham số ít hơn số trạng thái thường không khớp được mọi trạng thái. Phi ví dụ: nếu tác tử đọc được xác suất chuyển, nó tính thẳng giá trị bằng quy hoạch động của Bài 03, không cần lượt. Bài toán điều khiển đặt đặc trưng lên cặp trạng thái và hành động; mạch 4 nói chi tiết. (≈ 165 âm tiết)
- **Lý do:** NT-RL-14 bước 1 (bài toán: có gì, cần gì, cho cả hai bài toán); bản chấm mạch 1 §3 (`L07-1-07` cũ). **Mục tiêu:** khung. **Liên kết:** ← bảng tra; → xe đua làm hai bài toán cụ thể.
- **Quyết định:** sửa (vòng 1: đặt trước xe đua, đổi tên "Hai bài toán với xấp xỉ hàm", thêm hàng điều khiển; mục 7, lệch 3).

#### `L07-1-07` Xe đua với một tham số
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A07 (Ví dụ 07.2).
- **Mặt trang:**
  - "Chính sách $\pi_{\mathrm{deu}}$ chọn đều, $\tB\gamma=\tfrac12$; đặc trưng $x$ là mức nóng."
  - hình: `racing-feature-deck-base.svg` (rộng 560 px, cột trái; ba nút "Mát (M)", "Nóng (N)", "Quá nhiệt (Q)" ghi "kết thúc"; cạnh ghi hành động "chậm", "nhanh" và phần thưởng; xác suất che; dưới ba nút "$x=1$", "$x=2$", "$x=0$"); hai lớp hiện dần `racing-feature-deck-l1.svg`, `racing-feature-deck-l2.svg` (`figure.trace-stack`, H8): dải "lượt 1: M → N → M → N → Q", thưởng "2, 1, 2, −10", hành động "nh, ch, nh, nh"; dải "lượt 2: M → M → N → Q", thưởng "1, 2, −10", hành động "ch, nh, nh"
  - cột phải, bảng:

    | | Dự đoán $w\,x(s)$ | $w=0$ | Giá trị thật (Bài 04) |
    |---|---|---|---|
    | Mát | $w$ | $0$ | $\tD{\tfrac{24}{17}}$ |
    | Nóng | $2w$ | $0$ | $\tD{-\tfrac{84}{17}}$ |
  - "Không $w$ nào cho hai dự đoán trái dấu như giá trị thật."
- **Số đếm:** đo 33; trần 40 (trang có hình). Bảng thay vector $(\tfrac{24}{17};-\tfrac{84}{17})$ và câu "Nóng luôn gấp đôi Mát" (cổng NT, câu cụt dễ hiểu là giá trị thật gấp đôi). Hai lượt hiện trên hình là hai lượt mọi bảng chạy tay dùng lại (bản chấm mạch 1). Mốc thô $w=0$ (sai ở cả hai trạng thái) ở ghi chú diễn giả, số ở `L07-2-05`.
- **Ghi chú diễn giả:** Xe có ba trạng thái: Mát, Nóng và Quá nhiệt, trạng thái kết thúc. Ở Mát và Nóng người lái chọn chậm hay nhanh; lái nhanh ở Nóng cho phần thưởng âm mười và vào Quá nhiệt. Tác tử thấy trạng thái, hành động, phần thưởng, không biết xác suất chuyển. Giá trị thật lấy từ Bài 04. Mỗi trạng thái được mô tả bằng một số, mức nóng, nên $d$ bằng 1. Hàm $w\,x(s)$ cho Nóng gấp đôi Mát, nên hai dự đoán luôn cùng dấu; $w=0$ cho 0 ở cả hai, sai ở cả hai. Hai lượt trên hình là dữ liệu chung của mọi bảng chạy tay trong bài. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 2 (ví dụ chung của bài, TB25; mốc thô $w=0$); NT23. Nguồn xe đua: Klein và Abbeel, CS188 (ghi chú diễn giả của `L07-1-09` và trang tài liệu). **Mục tiêu:** 1, 2. **Liên kết:** ← hai bài toán; → câu hỏi về lan cập nhật.
- **Quyết định:** thêm (bản cũ dùng chuỗi năm trạng thái; vòng 1: bảng dự đoán–giá trị thật, hai lượt hiện dần, H8).

#### `L07-1-08` Câu hỏi: một cập nhật ở Mát đổi gì ở Nóng
- **Dữ liệu:** `data-buoc="cau-hoi"`. Mã dàn ý A08.
- **Mặt trang:**
  - "**Câu hỏi:** Cập nhật ở Mát tăng $w$ thêm $\tfrac7{16}$. Dự đoán ở Nóng tăng bao nhiêu?"
  - `ol type="A"`: "$0$" · "$\tfrac7{16}$" · "$\tfrac78$"
  - (hiện dần 1) "**Lời giải:** C, vì hai trạng thái chung $w$; A là bảng tra, B bỏ qua mức nóng 2."
  - (hiện dần 1) hiển thị: $$2\cdot\tfrac7{16}=\tfrac78$$
- **Số đếm:** đo 39; trần 40. Ba phương án (phương án "không tính được" bỏ vì trần 40; nó chung hiểu nhầm với A, mục 1.9).
- **Ghi chú diễn giả:** Mức tăng của $w$ là dữ kiện cho trước. Một phút cho mỗi người chọn. Phương án A là cách nghĩ của bảng tra: một lần ghé chỉ đổi ô của trạng thái được ghé. Với một tham số dùng chung, mọi trạng thái có đặc trưng khác 0 đều đổi, theo hệ số là đặc trưng của nó. Biết mức đổi của $w$ là đủ để tính. Con số $\tfrac7{16}$ là cập nhật Monte Carlo gradient đầu tiên ở mạch 2. (≈ 95 âm tiết)
- **Lý do:** NT33 (dự đoán trên ví dụ của mạch; phương án sai theo hiểu nhầm của mục 1.9). **Mục tiêu:** 1. **Liên kết:** ← xe đua; → ứng dụng.
- **Quyết định:** thêm theo `A08` của dàn ý (vòng 1: câu hỏi nói rõ dữ kiện, lời giải câu đủ, phép nhân hiển thị).

#### `L07-1-09` Ứng dụng: hàm giá trị tuyến tính
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`. Mã dàn ý A09.
- **Mặt trang:**
  - "Các hệ thống dưới đây chọn trước đặc trưng và học hệ số từ dữ liệu."
  - hình: `applications-groups-deck.svg` (rộng 820 px; hai nhóm "dự đoán" (cờ đam, Samuel 1959; Lunar Lander) và "điều khiển" (bộ nhớ DRAM, İpek 2008; Atari 2600, Bellemare 2013; Flappy Bird); Lunar Lander và Flappy Bird ghi nguồn "Bài thực hành"; mỗi hàng cột "đặc trưng" và "học gì"; H9)
- **Số đếm:** đo 16; trần 40 (trang có hình). Dòng "DQN là mạng Q sâu" bỏ (hàng Atari ghi "Atari 2600", không viết tắt DQN). Năm và tác giả trên hình, nguồn đầy đủ ở ghi chú diễn giả (bản chấm mạch 1 `L07-1-09`).
- **Ghi chú diễn giả:** Nguồn: Samuel (1959) chấm điểm thế cờ đam bằng tổ hợp tuyến tính của đặc trưng vị trí (Sutton và Barto 2018, §16.2, tr. 426–427). İpek và cộng sự (2008) dùng Sarsa chọn lệnh cho bộ điều khiển bộ nhớ truy cập ngẫu nhiên động (DRAM), giá trị hành động tuyến tính trên mã hóa ô xếp 32 lưới (§16.4, tr. 434). Bellemare và cộng sự (2013) báo hệ tốt nhất trên Atari 2600 trước mạng Q sâu dùng hàm tuyến tính trên đặc trưng thiết kế tay (§16.5, tr. 438). Lunar Lander dùng cơ sở Fourier 156 chiều; Flappy Bird dùng mã hóa bốn khối 771 chiều. Xe đua: Klein và Abbeel, CS188. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 3 (ứng dụng có nguồn, năm ở ghi chú diễn giả theo `order_check.py`). **Mục tiêu:** khung. **Liên kết:** ← câu hỏi; → vấn đề trung tâm.
- **Quyết định:** thêm (vòng 1: nhóm dự đoán và điều khiển, năm trên hình, giải nghĩa DRAM, H9).

#### `L07-1-10` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`. Mã dàn ý A05.
- **Mặt trang:**
  - hộp "**Câu hỏi:** Khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào?"
- **Số đếm:** đo 21; trần 40. Chỉ một hộp "Câu hỏi:" (NT11); câu hỏi đúng câu của ghi chú (NT3).
- **Ghi chú diễn giả:** Bài trả lời theo bốn bước. Mạch 2 đo sai bằng sai số giá trị cân theo tần suất ghé, và Monte Carlo gradient đi theo gradient ngẫu nhiên của nó về cực tiểu. Mạch 3, TD(0) bán gradient, cập nhật sau mỗi chuyển và hội tụ về điểm cố định của toán tử Bellman chiếu khi học theo chính sách. Mạch 4 đặt cùng khung lên giá trị hành động để điều khiển bằng Sarsa. Mạch 5 dùng mục tiêu cực đại của Q-learning và chỉ ra rằng dùng chung tham số, bootstrap và học khác chính sách cùng lúc có thể làm tham số phân kỳ. (≈ 135 âm tiết)
- **Lý do:** NT11 (một hộp "Câu hỏi:"; câu trả lời từng mạch chỉ ở ghi chú diễn giả). **Mục tiêu:** khung. **Liên kết:** ← ứng dụng; → mạch 2 thừa hưởng "không $w$ nào khớp".
- **Quyết định:** giữ (vị trí cuối mạch 1 như deck 04–06; mục 7, lệch 2).

Thời lượng mạch 1: 14 phút (bìa đến nội dung 4, bảng tra và hai bài toán 4, xe đua 2, câu hỏi 2, ứng dụng và vấn đề trung tâm 2).

### Mạch 2. Hàm giá trị tuyến tính và Monte Carlo gradient

`#/2`, `data-mach="chinh" data-bai-toan="1"`, `L07-2-00`–`L07-2-16`, 17 trang, 30 phút; ghi chú §2.1–§2.4.

**Dòng dẫn (cho người viết, không lên trang).** Từ "không $w$ nào khớp $v_{\pi_{\mathrm{deu}}}$", dựng hàm tuyến tính, đo sai bằng $\overline{\mathrm{VE}}$ cân theo $\mu$, tìm cực tiểu $w_{\mathrm{MC}}=-\tfrac{96}{119}$, rồi tới nó từ các lượt bằng Monte Carlo gradient.

**Câu chuyện.** Hàm $\hat v(s,w)=w^\top x(s)$ có bảng tra và gộp trạng thái làm trường hợp riêng, và một cập nhật ở $s$ đổi giá trị ở $s'$ theo tích $x(s)^\top x(s')$: trên xe đua, cập nhật đầu giúp Mát nhưng làm Nóng sai hơn. Vì không $w$ nào khớp mọi trạng thái, sai số được cân theo tỉ lệ số bước $\mu=(\tfrac34;\tfrac14)$; cân đều cho Nóng trọng số quá lớn. Cực tiểu của $\overline{\mathrm{VE}}$ là $w_{\mathrm{MC}}=-\tfrac{96}{119}$, với sai số $6{,}46$ do đặc trưng quyết định. Tác tử không biết $v_\pi$ và $\mu$: lợi tức thay giá trị thật, và cập nhật ở mọi lần ghé tự tạo trọng số $\mu$, nên mỗi cập nhật là một bước gradient ngẫu nhiên của $\overline{\mathrm{VE}}$. Trên hai lượt với $\alpha=\tfrac14$, $w$ về $-5$ sau mỗi lượt, xa đáy; với bước học Robbins–Monro, $w_k\to w_{\mathrm{MC}}$. Cái giá là chờ hết lượt.

**Thứ tự trên deck.** tiêu đề mạch → hàm tuyến tính → ba cách chọn đặc trưng → lan cập nhật → phân bố ghé → sai số giá trị → vì sao cân theo lần ghé (phi ví dụ) → cực tiểu → ý tưởng Monte Carlo gradient → listing → chạy tay → cài đặt → hội tụ → ý tưởng chứng minh → giới hạn → câu hỏi → bài tập. Vòng 1: phi ví dụ trọng số đều (`L07-2-06`) đứng trước tính chất cực tiểu (`L07-2-07`), theo bản chấm mạch 2 §4.3 và bản chấm toàn bài §5.2.

**Cụm khái niệm (NT-RL-19).**

- "Hàm giá trị tuyến tính" (tầng đầy đủ): nhu cầu `L07-1-07` → định nghĩa `L07-2-01` (phi ví dụ vector đặc trưng: $x'$ đổi theo $w$, vi phạm "chọn trước") → ví dụ và phi ví dụ `L07-2-02` (mức nóng, chỉ thị, gộp; phi ví dụ $\max(0;w\,x(s))$: vi phạm "tuyến tính theo $w$", vì với $w<0$ gradient bằng 0) → tính chất `L07-2-03` (Mệnh đề 07.5) → liên hệ thực tế `L07-1-09`.
- "Sai số giá trị" (tầng đầy đủ): nhu cầu câu nối `L07-2-04` → phân bố ghé `L07-2-04` → định nghĩa `L07-2-05` → phi ví dụ `L07-2-06` (trọng số đều $(\tfrac12;\tfrac12)$: vi phạm duy nhất "cân theo $\mu$", vì Mát chiếm $\tfrac34$ số bước) → tính chất `L07-2-07` (cực tiểu) → liên hệ thực tế `L07-2-14` (sai số kiểm tra trên Lunar Lander).
- Từ ví dụ sang công thức: $x=(1;2)$ của `L07-1-07` là cột đầu của hình `L07-2-02`; $\eta=(6;2)$ ở `L07-2-04` cho $\mu$ trong $\overline{\mathrm{VE}}$ ở `L07-2-05`; thanh tám ô của `L07-2-04` dùng lại ở `L07-2-08`; $\Sigma_\mu=\tfrac74$ ở `L07-2-07` là hệ số $\tfrac74$ ở `L07-2-11` và `L07-2-13`; parabol của `L07-2-07` dùng lại ở `L07-2-14`.

#### `L07-2-00` Hàm giá trị tuyến tính và Monte Carlo gradient (điểm vào mạch 2)
- **Dữ liệu:** `section.strand-title`, `id="mach-2"`, `data-buoc="tieu-de-mach"`. Mã dàn ý B00.
- **Mặt trang:**
  - h2: `span.strand-number` "2." + "Hàm giá trị tuyến tính và Monte Carlo gradient"
  - `p.strand-keys strand-keys-list`, năm `span.key`:
    - "hàm tuyến tính và các trường hợp riêng"
    - "mức lan của một cập nhật"
    - "sai số giá trị theo tần suất ghé"
    - "nghiệm cực tiểu của sai số giá trị"
    - "Monte Carlo gradient và điều kiện hội tụ"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: một tham số dùng chung không khớp được giá trị thật ở cả Mát và Nóng. Việc của mạch: viết hàm giá trị tuyến tính tổng quát, đo sai bằng sai số giá trị cân theo tần suất ghé, tìm tham số cực tiểu, rồi tới nó từ các lượt bằng Monte Carlo gradient. Đầu ra: cực tiểu âm 96 phần 119, điều kiện hội tụ, và giới hạn chờ hết lượt. Khung "cũ cộng bước học nhân sai số nhân đặc trưng" dùng lại ở cả bốn thuật toán của bài. (≈ 110 âm tiết)
- **Lý do:** NT-RL-18 (h2 và khóa là kiến thức thu được). **Mục tiêu:** 1, 2, 3, 4. **Liên kết:** ← vấn đề trung tâm; → hàm tuyến tính.
- **Quyết định:** sửa `B00` của dàn ý (khóa thứ hai nói rõ điều kiện lan, Mệnh đề 07.5; vòng 1: khóa cuối theo cổng NT, mục 7, lệch 4).

#### `L07-2-01` Hàm giá trị tuyến tính và vector đặc trưng (feature vector)
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B01.
- **Mặt trang:**
  - hộp "**Định nghĩa.** Mỗi trạng thái có $d$ đặc trưng cố định:"
  - hiển thị: $$\tD{\hat v(s,w)}=w^\top x(s)=\sum_{i=1}^{d}\underbrace{w_i}_{(1)}\,\underbrace{x_i(s)}_{(2)}$$
  - chú giải: "(1) hệ số học; (2) đặc trưng."
  - hiển thị (thay số): $$d=1:\ \ \tD{\hat v(\mathrm N,w)}=w\cdot2,\qquad \nabla_w\tD{\hat v(s,w)}=x(s)$$
  - "**Trực quan.** $\lvert x_i(s)\rvert$ lớn thì $\tD{\hat v}$ nhạy với $w_i$."
  - "Đặc trưng đổi khi học vi phạm điều kiện cố định."
- **Số đếm:** đo 38; trần 40. Hai công thức hiển thị (TB12). Tiếng Anh ở tiêu đề (không đếm). $d$ là số đặc trưng: định nghĩa ghi $\mathbb R^d$, chú giải và ghi chú diễn giả nói tên. "$x=0$ ở trạng thái kết thúc" và ma trận $\Phi$ ở ghi chú diễn giả; $\Phi$ lên mặt trang ở `L07-3-07`. Phi ví dụ của vector đặc trưng (cổng NT, nghiêm trọng). Câu nối "Một tham số không khớp cả hai giá trị; đặc trưng quyết định dự đoán đạt được" (bản chấm toàn bài §3) ở ghi chú diễn giả vì trần.
- **Ghi chú diễn giả:** Một tham số không khớp cả hai giá trị của xe đua; câu hỏi của trang là đặc trưng quyết định gì. Mỗi trạng thái được mô tả bằng $d$ số chọn trước, $d$ là số đặc trưng, và mỗi số có một hệ số. Hệ số dùng chung cho mọi trạng thái và được học; đặc trưng cố định khi học, bằng 0 ở trạng thái kết thúc. Hàm tuyến tính theo hệ số, không nhất thiết tuyến tính theo trạng thái. Gradient theo $w$ là vector đặc trưng, không phụ thuộc $w$, nên mọi cập nhật của mạch này dời $w$ theo hướng $x(s)$. Một hàm mô tả trạng thái mà đổi khi $w$ đổi thì không còn là đặc trưng, và gradient không còn bằng $x(s)$. (≈ 160 âm tiết)
- **Lý do:** NT-RL-14 bước 4; NT31 (công thức trung tâm, thay số $d=1$, "Trực quan."); NT-RL-19 (phi ví dụ); Định nghĩa 07.3. **Mục tiêu:** 1. **Liên kết:** ← vấn đề trung tâm; → ba cách chọn $x$.
- **Quyết định:** sửa (trang cũ "Xấp xỉ tuyến tính" dùng chuỗi năm trạng thái; vòng 1: câu nối nối với mâu thuẫn của xe đua, phi ví dụ, "Trực quan." câu đủ).

#### `L07-2-02` Ba cách chọn đặc trưng
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B02.
- **Mặt trang:**
  - hình: `feature-columns-deck.svg` (rộng 820 px; ba cột "Mức nóng", "Chỉ thị trạng thái", "Gộp trạng thái"; mỗi cột ghi $x$ và $\hat v$ ở Mát, Nóng: $w,2w$; $w_1,w_2$; $w,w$; cột "Gộp" có khung nhóm bao Mát và Nóng ghi "một nhóm"; tiêu đề hàng "(Mát; Nóng)"; H3)
  - "Bảng tra (chỉ thị, indicator feature) và gộp trạng thái (state aggregation) là trường hợp riêng."
  - "$\max(0;w\,x(s))$ không tuyến tính theo $w$: độ dốc đổi tại $w=0$."
- **Số đếm:** đo 27; trần 40 (trang có hình). Hình thay ba câu mô tả ba cột (NT30); thứ tự vector "(Mát; Nóng)" ghi trên hình (cổng NT, tên dùng trước khi giải thích). Hai câu trường hợp riêng đủ chủ ngữ (bản chấm toàn bài §5); câu "cả hai là trường hợp riêng của hàm tuyến tính" và quy tắc "mỗi trạng thái thuộc đúng một nhóm" ở ghi chú diễn giả, khung nhóm trên hình chở quy tắc. Phi ví dụ nêu đối tượng, thuộc tính vi phạm và lý do (NT-RL-20).
- **Ghi chú diễn giả:** Cột giữa là bảng tra viết thành hàm tuyến tính: đặc trưng chỉ thị cho mỗi trạng thái một hệ số riêng, nên số hệ số bằng số trạng thái (Hệ quả 07.4). Cột phải gộp hai trạng thái thành một nhóm: mỗi trạng thái thuộc đúng một nhóm, đặc trưng là chỉ thị của nhóm, nên mọi trạng thái trong nhóm có cùng giá trị ước lượng. Cả bảng tra và gộp trạng thái là trường hợp riêng của hàm tuyến tính. Hàm lấy cực đại với 0 không tuyến tính theo $w$: khi $w$ âm, giá trị bằng 0 ở mọi trạng thái và gradient bằng 0, khác $x(s)$. Notebook Lunar Lander dùng đặc trưng Fourier bậc ba, 156 chiều. (≈ 160 âm tiết)
- **Lý do:** NT-RL-19 (ví dụ và phi ví dụ cùng đối tượng); yêu cầu tác giả: nói rõ "trường hợp riêng". Ví dụ 07.3, Hệ quả 07.4. **Mục tiêu:** 1. **Liên kết:** ← định nghĩa; → lan cập nhật trên hai cột đầu.
- **Quyết định:** sửa (trang cũ "Thiết kế đặc trưng" liệt kê họ đặc trưng; vòng 1: hai câu trường hợp riêng, quy tắc một nhóm, tên tiếng Anh đầy đủ).

#### `L07-2-03` Một cập nhật lan sang trạng thái khác
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B03.
- **Mặt trang:**
  - "Khái quát hóa (generalization): cập nhật ở $s$ đổi dự đoán ở $s'$."
  - "**Mệnh đề.** Với $e$ là mục tiêu trừ dự đoán và $w'=w+\alpha\,e\,x(s)$:"
  - hiển thị: $$\tD{\hat v(s',w')}-\tD{\hat v(s',w)}=\alpha\,e\,x(s)^\top x(s')$$
  - hình: `shared-parameter-effect.svg` (rộng 820 px, H10; trái "mức nóng": thanh Mát từ 0 lên "+7/16", mũi tên "về 24/17"; thanh Nóng từ 0 lên "+7/8", mũi tên "xa −84/17"; phải "chỉ thị": Nóng "+0")
  - "Mát gần đúng hơn, Nóng sai hơn."
- **Số đếm:** đo 32; trần 40 (trang có hình). Câu định nghĩa khái quát hóa mở trang (bản chấm toàn bài §5); câu "vì" cũ thành ghi chú diễn giả (dòng mở câu bằng "vì" bị chê là câu cụt). Hình chở ba dòng thay số của Ví dụ 07.4 (NT30) và hướng tới giá trị thật (bản chấm mạch 2 §4.1).
- **Ghi chú diễn giả:** Mệnh đề đúng vì $\hat v(s',w)=w^\top x(s')$: thay $w'$ vào, phần đổi là bước học nhân sai số nhân tích vô hướng của hai vector đặc trưng. Tích dương thì cùng chiều, âm thì ngược chiều, bằng 0 thì không đổi. Với mức nóng, tích của Mát và Nóng là 2, nên Nóng tăng gấp đôi Mát: Mát tiến về 24 phần 17, Nóng rời xa âm 84 phần 17. Với đặc trưng chỉ thị, tích bằng 0: đúng bảng tra. Với gộp, tích là 1, Nóng tăng đúng bằng Mát. Lan có ích khi trạng thái có đặc trưng gần nhau có giá trị gần nhau; trên xe đua, giá trị thật trái dấu, nên cần một thước đo để cân hai chiều sai. (≈ 165 âm tiết)
- **Lý do:** NT-RL-14 bước 4 (tính chất dùng để giải); Mệnh đề 07.5. **Mục tiêu:** 1. **Liên kết:** ← ba cách chọn; → cần thước đo sai.
- **Quyết định:** sửa (trang cũ "Ví dụ: một cập nhật lan" có số chuỗi năm trạng thái; vòng 1: mở bằng định nghĩa khái quát hóa, giải nghĩa $e$, hình chỉ hướng tới giá trị thật).

#### `L07-2-04` Phân bố ghé theo lượt (on-policy distribution)
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B04.
- **Mặt trang:**
  - "**Định nghĩa.** $\eta(s)$: số bước trung bình ở $s$ mỗi lượt; $\mu=\eta/\sum\eta$; $h$: phân bố đầu."
  - "Sai ở trạng thái hay gặp ảnh hưởng nhiều bước hơn:"
  - hiển thị: $$\begin{aligned}\eta&=h+P_\pi^\top\eta,\quad h=(1;0)\ \Rightarrow\ \eta=(6;2),\quad \mu=\bigl(\tfrac34;\tfrac14\bigr)\\ \eta(\mathrm N)&=\tfrac14\eta(\mathrm M)+\tfrac14\eta(\mathrm N)=\tfrac14\cdot6+\tfrac14\cdot2=2\end{aligned}$$
  - hình: `visit-distribution-deck-base.svg` + `visit-distribution-deck-l1.svg`, `visit-distribution-deck-l2.svg` (`figure.trace-stack`, rộng 640 px, H11; đồ thị chuyển, cạnh ghi xác suất 3/4, 1/4, 1/4, 1/4, 1/2; mũi tên "bắt đầu" vào Mát; hai cạnh vào Nóng tô; dưới đồ thị thanh tám ô, sáu ô "Mát", hai ô "Nóng", nhãn "6/8", "2/8", chú thích "trung bình nhiều lượt"); nền: đồ thị và "bắt đầu"; lớp 1: tô hai cạnh vào Nóng (phương trình cân bằng ở dòng thứ hai của khối hiển thị); lớp 2: thanh tám ô
- **Số đếm:** đo 27; trần 40 (trang có hình). $h$ là phân bố trạng thái đầu và $P_\pi$ là ma trận chuyển dưới $\pi$: câu thứ hai nói vai trò, ghi chú diễn giả nói tên đầy đủ (cổng NT). Câu nối cũ "Sai ở trạng thái hay ghé thì nặng hơn." chuyển vào ghi chú diễn giả. Phi ví dụ của $\mu$ ở `L07-2-06` (cổng NT cho phép một trong hai trang).
- **Ghi chú diễn giả:** Sai ở trạng thái hay ghé thì nặng hơn, nên trước hết đếm lần ghé. $h$ là phân bố trạng thái đầu; mọi lượt bắt đầu ở Mát, nên $h=(1;0)$. $P_\pi$ là ma trận xác suất chuyển dưới chính sách chọn đều. Một bước ở $s$ hoặc là bước đầu, hoặc đến từ một bước trước đó; cộng hai nguồn được phương trình trên. Phương trình ở Nóng cho $\eta(\mathrm N)=\tfrac13\eta(\mathrm M)$; thế vào phương trình ở Mát được $\eta(\mathrm M)=6$. Một lượt dài trung bình 8 bước, trong đó 6 bước ở Mát; tỉ lệ này tính trên nhiều lượt nối tiếp. Chuẩn hóa được phân bố ghé theo lượt, ba phần tư và một phần tư. (≈ 165 âm tiết)
- **Lý do:** NT-RL-14 bước 4; Định nghĩa 07.6, Ví dụ 07.5 (dòng kết quả có số, không chuỗi tính dài, NT23); NT30 (thanh tám ô). **Mục tiêu:** 2. **Liên kết:** ← lan cập nhật; → trọng số của sai số giá trị.
- **Quyết định:** thêm (bản cũ không tính $\mu$ trên ví dụ; vòng 1: câu nguồn gốc của phương trình, thanh tám ô, ba lớp hiện dần).

#### `L07-2-05` Sai số giá trị (mean squared value error)
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B05.
- **Mặt trang:**
  - hộp "**Định nghĩa.**":
  - hiển thị: $$\overline{\mathrm{VE}}(w)=\sum_s\underbrace{\mu(s)}_{(1)}\,\underbrace{\bigl[\tD{v_\pi(s)}-\tD{\hat v(s,w)}\bigr]^2}_{(2)}$$
  - chú giải: "(1) tỉ lệ bước ở $s$; (2) bình phương sai số."
  - hiển thị (thay số): $$\overline{\mathrm{VE}}(0)=\tfrac34\bigl(\tfrac{24}{17}\bigr)^2+\tfrac14\bigl(\tfrac{84}{17}\bigr)^2=\tfrac{2196}{289}\approx7{,}60$$
  - "**Trực quan.** Đại lượng này là trung bình có trọng số của các bình phương sai số."
- **Số đếm:** đo 30; trần 40. Hai công thức hiển thị. Thay số $w=0$ là mốc thô của `L07-1-07`. Câu nối cũ bỏ: chú giải (1) đã nói trọng số.
- **Ghi chú diễn giả:** Sai số giá trị cộng bình phương sai số ở từng trạng thái, cân theo tỉ lệ số bước. Lấy đều một bước trong rất nhiều lượt và đo bình phương sai số tại trạng thái của bước đó: kỳ vọng là sai số giá trị. Với $w=0$, sai số ở Mát là 24 phần 17, ở Nóng là 84 phần 17; cân ba phần tư và một phần tư được khoảng 7,60. Bảng hai ô của Bài 05, khi đúng bằng giá trị thật, có sai số giá trị bằng 0. (≈ 115 âm tiết)
- **Lý do:** NT31 (công thức trung tâm, chú giải ≤ 4 số hạng, thay số, "Trực quan."); Định nghĩa 07.7. **Mục tiêu:** 2. **Liên kết:** ← phân bố ghé; → vì sao cân theo lần ghé.
- **Quyết định:** sửa (trang cũ "Sai số giá trị" không có thay số; vòng 1: tên tiếng Anh như Định nghĩa 07.7, "Trực quan." câu đủ).

#### `L07-2-06` Vì sao cân theo lần ghé
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B06.
- **Mặt trang:**
  - "Giữ hai bình phương sai số tại $w=0$, chỉ đổi trọng số:"
  - hiển thị: $$\underbrace{\tfrac34\bigl(\tfrac{24}{17}\bigr)^2+\tfrac14\bigl(\tfrac{84}{17}\bigr)^2}_{\mu}\approx7{,}60,\qquad \underbrace{\tfrac12\bigl(\tfrac{24}{17}\bigr)^2+\tfrac12\bigl(\tfrac{84}{17}\bigr)^2}_{(\frac12;\frac12)}\approx13{,}20$$
  - hình: `two-weightings-deck.svg` (rộng 820 px, H12; hai thanh cùng độ dài: thanh trên ba phần "Mát", một phần "Nóng", nhãn "theo μ"; thanh dưới chia đôi, nhãn "đều"; hai ô sai số "Mát 24/17", "Nóng 84/17" nối tới cả hai thanh)
  - "Trọng số $(\tfrac12;\tfrac12)$ không là $\mu$, vì Mát chiếm $\tfrac34$ số bước."
- **Số đếm:** đo 24; trần 40 (trang có hình). Phi ví dụ của sai số giá trị và của $\mu$ (NT-RL-19; cổng NT, nghiêm trọng): chỉ đổi một thuộc tính, trọng số; bình phương và phép cộng giữ nguyên (bản chấm mạch 2 §4.3). Nhãn dưới ngoặc "theo $\mu$", "đều" là nhãn ngắn, không dấu tiếng Việt dài trong `\text{}`; nếu `deck_lint` báo NT26, chuyển hai nhãn ra hình. $\tfrac{3816}{289}\approx13{,}20$ tính bằng Python (`sb-sua/so_mach2.py`). Cực tiểu với trọng số đều ($-\tfrac{144}{85}$) không in: lời giải câu hỏi `L07-2-15`. Sai số lớn nhất ($\tfrac{396}{119}$ ở Nóng) chuyển vào ghi chú diễn giả.
- **Ghi chú diễn giả:** Hai tổng có cùng hai bình phương sai số; chỉ trọng số khác. Cân đều cho Nóng một nửa, trong khi tác tử chỉ ở Nóng một phần tư số bước, nên sai số lớn ở Nóng bị đếm quá mức, và tổng gần gấp đôi. Thước đo nào cũng cho một hàm sai số hợp lệ; câu hỏi là thuật toán nào cực tiểu thước đo nào. Monte Carlo gradient cập nhật ở mọi bước với cùng quy tắc, nên trọng số tự nhiên của nó là tỉ lệ bước $\mu$. Một thước đo khác bỏ hẳn trọng số là sai số lớn nhất theo trạng thái; tại cực tiểu của sai số giá trị, nó bằng 396 phần 119, đạt ở Nóng. (≈ 165 âm tiết)
- **Lý do:** NT-RL-19 (phi ví dụ trước tính chất, vi phạm một thuộc tính), NT-RL-20; NT30 (hai thanh). **Mục tiêu:** 2. **Liên kết:** ← định nghĩa; → cực tiểu của thước đo đúng.
- **Quyết định:** sửa (vòng 1: đổi chỗ với trang cực tiểu; phi ví dụ sai số lớn nhất đổi ba thuộc tính nên thay bằng trọng số đều; mục 7, lệch 5).

#### `L07-2-07` Nghiệm cực tiểu của sai số giá trị
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B07.
- **Mặt trang:**
  - hai cột; trái:
    - "**Mệnh đề.** Nếu $\Sigma_\mu=\sum_s\mu(s)x(s)x(s)^\top$ khả nghịch, cực tiểu duy nhất là nơi gradient bằng 0:"
    - hiển thị: $$-\tfrac12\nabla\overline{\mathrm{VE}}(w)=z_\mu-\Sigma_\mu w=0\ \Rightarrow\ w_{\mathrm{MC}}=\Sigma_\mu^{-1}z_\mu,\qquad z_\mu=\sum_s\mu(s)\,\tD{v_\pi(s)}\,x(s)$$
    - hiển thị (thay số, `aligned`, hai dòng): $$\begin{aligned}\Sigma_\mu&=\tfrac34\cdot1+\tfrac14\cdot4=\tfrac74,\qquad z_\mu=\tfrac{18}{17}-\tfrac{42}{17}=-\tfrac{24}{17}\\ w_{\mathrm{MC}}&=-\tfrac{96}{119}\approx-0{,}807,\qquad \overline{\mathrm{VE}}(w_{\mathrm{MC}})\approx6{,}46\end{aligned}$$
    - "Đáy nằm phía âm vì đóng góp của Nóng lớn hơn."
  - phải: hình `ve-curve-deck.svg` (rộng 720 px, H13; parabol, "$w = 0$", "7,60", "đáy 6,46", "$w_{\mathrm{MC}}$"; dưới trục, tại $w=0$, hai mũi tên ngược chiều "Mát +18/17", "Nóng −42/17" và mũi tên tổng "−24/17" chỉ về phía đáy)
- **Số đếm:** đo 26; trần 40 (trang có hình). Hai công thức hiển thị. Câu nối cũ ("hàm bậc hai của $w$") và dòng "vì $\nabla\overline{\mathrm{VE}}=2(\Sigma_\mu w-z_\mu)$" ở ghi chú diễn giả; dòng cuối thay bằng lý do vị trí đáy (bản chấm mạch 2 §4.5). Hai số hạng của $z_\mu$ là hai mũi tên trên hình, tính bằng Python (`sb-sua/so_mach2.py`). Hai cột: trái 500 px, phải 720 px; nếu công thức tràn 500 px thì đặt hình dưới, rộng 720 px.
- **Ghi chú diễn giả:** Với hàm tuyến tính, khai triển bình phương thì sai số giá trị là hàm bậc hai của $w$ với ma trận $\Sigma_\mu$. Gradient bằng hai lần $\Sigma_\mu w$ trừ $z_\mu$, bằng 0 tại nghiệm của hệ chuẩn. $\Sigma_\mu$ khả nghịch thì xác định dương, nên cực tiểu duy nhất. Khả nghịch nghĩa là các cột của ma trận đặc trưng độc lập tuyến tính trên trạng thái được ghé; với $d=1$, là có một trạng thái được ghé với đặc trưng khác 0. $\Sigma_\mu$ quyết định độ cong; $z_\mu$ cộng đóng góp của giá trị thật theo đặc trưng. Nóng ít được ghé nhưng có giá trị lớn hơn và đặc trưng gấp đôi, nên kéo đáy về phía âm. Đáy là 13068 phần 2023, khoảng 6,46, không chạm 0: đó là sai số nhỏ nhất mà mức nóng cho phép, dù dùng thuật toán nào. (≈ 185 âm tiết)
- **Lý do:** NT-RL-14 bước 4 (điểm đích của thuật toán chính); Mệnh đề 07.8; NT30 (mũi tên đóng góp). **Mục tiêu:** 2, 4. **Liên kết:** ← vì sao cân theo lần ghé; → tác tử không biết $v_\pi$, $\mu$.
- **Quyết định:** thêm (bản cũ không có nghiệm đóng trên ví dụ chung; vòng 1: đứng sau phi ví dụ, hình đóng góp).

#### `L07-2-08` Ý tưởng: lợi tức thay giá trị chưa biết
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="mc-gradient"`. Mã dàn ý B08.
- **Mặt trang:**
  - "**Trực quan.** Lợi tức trung bình bằng giá trị thật; cập nhật mọi lần ghé tự tạo trọng số $\mu$."
  - hiển thị: $$w\leftarrow w+\alpha\,\bigl[\underbrace{\tC{G_t}}_{(1)}-\underbrace{\tD{\hat v(S_t,w)}}_{(2)}\bigr]\,\underbrace{x(S_t)}_{(3)}$$
  - chú giải: "(1) lợi tức; (2) dự đoán; (3) đặc trưng."
  - hiển thị (thay số, lượt 1, $t=0$): $$w\leftarrow0+\tfrac14\bigl(\tfrac74-0\bigr)\cdot1=\tfrac7{16}$$
  - hình: `visit-distribution-deck-bar.svg` (rộng 560 px, H11b; thanh tám ô của `L07-2-04`, sáu ô "Mát" nối "6 lần", hai ô "Nóng" nối "2 lần", cả hai vào khối "cùng quy tắc"; nhãn thanh "trung bình nhiều lượt")
- **Số đếm:** đo 29; trần 40 (trang có hình). Hai câu đầu theo bản chấm toàn bài §5.1 (hai phép thay thế). Dòng "Trực quan." cũ ("$G_t$ không chệch …") ở ghi chú diễn giả; hình thanh tám ô chở ý "trạng thái thường gặp được cập nhật nhiều hơn" (NT30). Tên tiếng Anh *gradient Monte Carlo* ở trang nội dung `L07-1-04` không có; đặt ở tiêu đề listing `L07-2-09`.
- **Ghi chú diễn giả:** Gradient của sai số giá trị là tổng theo $\mu$ của sai số nhân đặc trưng. Tác tử không biết giá trị thật và không biết $\mu$. Lợi tức có kỳ vọng bằng giá trị thật, nên thay được giá trị thật. Còn $\mu$ không cần tính: mỗi lượt có trung bình 6 bước ở Mát và 2 bước ở Nóng, và mỗi bước cho một cập nhật cùng quy tắc, nên Mát tự được cập nhật nhiều gấp ba. Lợi tức không chứa $w$, nên mỗi số hạng là gradient đầy đủ của một bình phương sai số; theo Mệnh đề 07.9, trung bình các cập nhật của một lượt theo hướng âm gradient của sai số giá trị. Cập nhật đầu đặt $w$ bằng 7 phần 16, đúng số của câu hỏi mạch 1; lợi tức 7 phần 4 tính ngược từ lượt 1. (≈ 175 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (tính chất được khai thác: gradient của $\overline{\mathrm{VE}}$; một cập nhật tính tay); NT31. **Mục tiêu:** 3. **Liên kết:** ← cực tiểu; → listing.
- **Quyết định:** sửa (trang cũ "Monte Carlo gradient" gộp ý tưởng và thuật toán; vòng 1: hai phép thay thế lên mặt trang, hình thanh tám ô dùng lại).

#### `L07-2-09` Thuật toán Monte Carlo gradient (gradient Monte Carlo, MC-GRADIENT)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="mc-gradient"`, `data-vai="chinh"`. Mã dàn ý B09.
- **Mặt trang:**
  - câu nối: "Dòng 2.3 sửa hệ số thay cho ô."
  - "**Đầu vào:** $K$ lượt của $\pi$; $\alpha_k$ hằng trong lượt. **Đầu ra:** $w$."
  - listing hai cột (`div.algo-listing-cols code-left`; dòng 2.3 và lời gọi `CẬP-NHẬT-GRADIENT` có `span.line-changed`):
    - trái:
      ```
      MC-GRADIENT(π, x, γ, K, (α_k))
      1   w ← 0
      2   với k = 1, …, K:
      2.1 →  (S_0, R_1, …, R_T, S_T) ← SINH-LƯỢT(π)   ▷ lượt bị cắt: bỏ
      2.2 →  (G_0, …, G_{T−1}) ← TÍNH-LỢI-TỨC(R_1, …, R_T, γ)
      2.3 →  với t = 0, 1, …, T − 1:   ▷ duyệt xuôi                [đổi]
      →  →  w ← CẬP-NHẬT-GRADIENT(w, x(S_t), G_t, α_k)           [đổi]
      3   trả w
      ```
    - phải:
      ```
      TÍNH-LỢI-TỨC(R_1, …, R_T, γ)
      1  G ← 0
      2  với t = T − 1, …, 0:   ▷ duyệt ngược
      →  G ← R_{t+1} + γ G;  G_t ← G
      3  trả (G_0, …, G_{T−1})

      CẬP-NHẬT-GRADIENT(w, x, Y, α)
      1  e ← Y − wᵀx   ▷ sai số
      2  trả w + α e x
      ```
  - "Chỉ thị trạng thái cho lại Monte Carlo dạng bảng."
- **Số đếm:** đo 31 (ngoài khối mã); trần 40. Cột trái 8 dòng, cột phải 9 dòng (≤ 14). Listing theo Thuật toán 07.10 của ghi chú; thân `TÍNH-LỢI-TỨC` theo Thuật toán 05.9 và hàm `compute_returns`. $K$, $\alpha_k$ giải nghĩa ở dòng đầu vào; $T$ là độ dài lượt, quy ước của Bài 05 (ghi chú diễn giả). Chi phí $O(dT)$ chuyển sang `L07-2-14` (bản chấm toàn bài, bước 8). Câu trường hợp riêng không dùng ký hiệu $e_s$ (cổng NT).
- **Ghi chú diễn giả:** Thân chính sinh một lượt, tính mọi lợi tức bằng một lần duyệt ngược, rồi duyệt xuôi và gọi thủ tục cập nhật ở mỗi bước. $T$ là số bước của lượt, như Bài 05. Lượt bị cắt trước khi kết thúc không cho lợi tức đúng, nên bị bỏ. So với Monte Carlo mọi lần ghé của Bài 05 với bước học hằng, chỉ dòng 2.3 đổi: thay vì ghi vào ô của trạng thái, thủ tục ghi vào vector dùng chung. Với đặc trưng chỉ thị, $x(S_t)$ có đúng một số 1, nên thủ tục sửa đúng một hệ số: đó là Monte Carlo mọi lần ghé dạng bảng. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (listing tách thủ tục con có tên, TB31). **Mục tiêu:** 3. **Liên kết:** ← ý tưởng; → chạy tay.
- **Quyết định:** sửa (trang cũ có listing một khối, không thủ tục con; vòng 1: đầu vào đủ, chi phí chuyển đi, câu trường hợp riêng bằng chữ).

#### `L07-2-10` Chạy tay Monte Carlo gradient trên hai lượt
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="mc-gradient"`. Mã dàn ý B10.
- **Mặt trang:**
  - câu nối: "Hai lượt xe đua, $\alpha=\tfrac14$, $w=0$; mỗi hàng một lời gọi."
  - bảng dữ kiện nhỏ:

    | Lượt | Dãy |
    |---|---|
    | 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,\tA2}\mathrm N\xrightarrow{\mathrm{ch},\,\tA1}\mathrm M\xrightarrow{\mathrm{nh},\,\tA2}\mathrm N\xrightarrow{\mathrm{nh},\,\tA{-10}}\mathrm Q$ |
    | 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,\tA1}\mathrm M\xrightarrow{\mathrm{nh},\,\tA2}\mathrm N\xrightarrow{\mathrm{nh},\,\tA{-10}}\mathrm Q$ |
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment` (hiện dần 1–7):

    | Lượt | $t$ | $S_t$ | $\tC{G_t}$ | $\tD{\hat v(S_t,w)}$ | $e$ | $w$ mới |
    |---:|---:|---|---:|---:|---:|---:|
    | 1 | 0 | $\mathrm M$ | $\tfrac74$ | $0$ | $\tfrac74$ | $\tfrac7{16}$ |
    | 1 | 1 | $\mathrm N$ | $-\tfrac12$ | $\tfrac78$ | $-\tfrac{11}8$ | $-\tfrac14$ |
    | 1 | 2 | $\mathrm M$ | $-3$ | $-\tfrac14$ | $-\tfrac{11}4$ | $-\tfrac{15}{16}$ |
    | 1 | 3 | $\mathrm N$ | $-10$ | $-\tfrac{15}8$ | $-\tfrac{65}8$ | $-5$ |
    | 2 | 0 | $\mathrm M$ | $-\tfrac12$ | $-5$ | $\tfrac92$ | $-\tfrac{31}8$ |
    | 2 | 1 | $\mathrm M$ | $-3$ | $-\tfrac{31}8$ | $\tfrac78$ | $-\tfrac{117}{32}$ |
    | 2 | 2 | $\mathrm N$ | $-10$ | $-\tfrac{117}{16}$ | $-\tfrac{43}{16}$ | $-5$ |
  - (hiện dần 8) "Ở Nóng, $\tfrac14\cdot2^2=1$: bước cuối sửa hết sai số, nên mỗi lượt kết thúc ở $w=-5$."
- **Số đếm:** đo 31; trần 40. Câu nối ≤ 12 từ (cổng NT); mã trang trong câu nối là liên kết nội bộ, người viết deck ghi "Hai lượt ở trang xe đua" nếu `deck_lint` báo VP8. Cột $\tC{G_t}$ hiện trước cả bảng ở lớp 0 (lợi tức tính ngược trước các cập nhật xuôi, bản chấm mạch 2 §4.7); đường nối mảnh "×2" từ $w$ mới của hàng 1 sang $\hat v$ hàng 2 (`td.trace-link`, nếu CSS không có thì ở ghi chú diễn giả). Ô $w$ mới tô `td.trace-cell-changed`. Hai bảng: nếu cao quá 720 px, đặt bảng dữ kiện thành hai dòng hiển thị trên đầu trang.
- **Ghi chú diễn giả:** Cột lợi tức tính trước, ngược từ cuối lượt với gamma một phần hai: lượt 1 cho 7 phần 4, âm một phần hai, âm 3, âm 10; lượt 2 cho âm một phần hai, âm 3, âm 10. Rồi các cập nhật đi xuôi. Hàng đầu là cập nhật của trang ý tưởng. Hàng hai: ở Nóng giá trị ước lượng là 2 nhân 7 phần 16, tức 7 phần 8; sai số âm 11 phần 8; $w$ giảm một phần tư nhân sai số nhân 2. Ở Nóng, bước học nhân bình phương đặc trưng bằng 1, nên bước cuối đặt giá trị ở Nóng đúng bằng âm 10 và $w$ bằng âm 5 bất kể trước đó; với bước học một phần tám thì $w$ chia đôi trừ 5 phần 2. Âm 5 xa cực tiểu âm 0,807: bước học hằng làm $w$ đi theo mẫu cuối. (≈ 185 âm tiết)
- **Lý do:** NT23 (ví dụ của mạch, mỗi hàng một bước); NT-RL-14 bước 6 (chạy tay ngay sau listing). **Mục tiêu:** 3. **Liên kết:** ← listing; → cài đặt.
- **Quyết định:** sửa (trang cũ chạy tay trên chuỗi năm trạng thái; vòng 1: câu nối ngắn, lợi tức hiện trước, câu kết đủ).

#### `L07-2-11` Cài đặt Monte Carlo gradient
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-bai-toan="1"`, `data-thuat-toan="mc-gradient"`. Mã dàn ý B11.
- **Mặt trang:**
  - danh sách (ba mục):
    - "Đặc trưng ở trạng thái kết thúc bằng 0."
    - "Bỏ lượt bị cắt vì chưa đủ lợi tức; dữ liệu có thể lệch."
    - "$\kappa$: phần sai số sửa mỗi bước:"
  - hiển thị: $$\alpha=\frac{\kappa}{\mathbb E_\mu\lVert x\rVert^2},\qquad \kappa=\tfrac14\cdot\tfrac74=\tfrac7{16}$$
- **Số đếm:** đo 30; trần 40. Không đoạn mã (NT-RL-14 bước 7). "Tính lợi tức ngược, rồi cập nhật xuôi" đã là chú thích của listing, chuyển vào ghi chú diễn giả. Hệ số đổi tên $c\to\kappa$ để không trùng $\mathbf c$ của mạch 3 (cổng NT); phép chọn bước học thành khối hiển thị (bản chấm mạch 2 §5.1). $\mathbb E_\mu\lVert x\rVert^2=\tfrac74$ là $\Sigma_\mu$ của `L07-2-07` với $d=1$. Lệch phân bố khi bỏ lượt bị cắt theo ghi chú, phần Đọc thêm "Lượt bị cắt ngắn".
- **Ghi chú diễn giả:** Lợi tức tính ngược, rồi cập nhật đi xuôi. Ba hàm của ghi chú: compute_returns cho TÍNH-LỢI-TỨC, gradient_step cho CẬP-NHẬT-GRADIENT, mc_gradient cho MC-GRADIENT; notebook Lunar Lander gọi hàm sau là mc_linear. Notebook bỏ 42 lượt bị cắt ở 1 000 bước; nếu khả năng bị cắt phụ thuộc trạng thái, các lượt còn lại không cùng phân bố với lượt của chính sách. Ở Nóng, bước một phần tư nhân bình phương đặc trưng 4 cho 1: dự đoán nhảy hết sai số, như hàng cuối bảng chạy tay. Sutton và Barto đề nghị chia bước học cho kỳ vọng bình phương chuẩn đặc trưng, để mỗi cập nhật dời dự đoán ở một trạng thái điển hình khoảng một phần kappa của sai số; trên xe đua kappa bằng 7 phần 16, lớn so với 0,01 của notebook. (≈ 170 âm tiết)
- **Lý do:** NT-RL-14 bước 7; Nhận xét 07.11 (Sutton và Barto 2018, (9.19), tr. 222–223). **Mục tiêu:** 3. **Liên kết:** ← chạy tay; → hội tụ với bước học giảm dần.
- **Quyết định:** sửa (trang cũ "Monte Carlo gradient trong thực hành" có đoạn mã; vòng 1: bỏ câu nối, câu đủ, mục đích của quy tắc bước học, $\kappa$).

#### `L07-2-12` Hội tụ: Monte Carlo gradient
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="mc-gradient"`. Mã dàn ý B12.
- **Mặt trang:**
  - hộp "**Định lý.**":
    - "**Giả thiết:** $\mathcal S$ hữu hạn; thưởng, đặc trưng bị chặn; lượt độc lập của $\pi$ cố định, cùng $h$, kết thúc hầu chắc chắn; $\Sigma_\mu$ khả nghịch; $\alpha_k$ hằng trong lượt, Robbins–Monro:"
    - hiển thị: $$\sum_k\alpha_k=\infty,\qquad \sum_k\alpha_k^2<\infty$$
    - "**Kết luận:** $w_k\to w_{\mathrm{MC}}$ hầu chắc chắn."
- **Số đếm:** đo 40; trần 40 (trang "Hội tụ:", trần của `deck_lint`). Giả thiết đủ của Định lý 07.12 (cổng NT, bản chấm toàn bài §4.1); phần chung ($\mathcal S$ hữu hạn, chặn, lượt độc lập cùng $h$, Robbins–Monro) nêu một lần ở đây, `L07-3-08` ghi "giả thiết chung như Monte Carlo gradient" và chỉ nêu điều kiện riêng. "Hầu chắc chắn" là "với xác suất 1" của ghi chú, cùng thuật ngữ các bài 05, 06. Câu nối cũ và dòng "Nhắc lại:" chuyển vào ghi chú diễn giả.
- **Ghi chú diễn giả:** Hai lượt vừa xét dùng bước học hằng; định lý xét bước học giảm dần. Định lý 07.12 theo Sutton và Barto, trang 202 và 205. Giả thiết chung dùng lại cho TD ở mạch 3: không gian trạng thái hữu hạn, phần thưởng và đặc trưng bị chặn, các lượt độc lập do chính sách cố định sinh ra, cùng phân bố trạng thái đầu $h$, kết thúc với xác suất 1, và bước học thỏa hai điều kiện Robbins–Monro của Bài 05. Ma trận $\Sigma_\mu$ khả nghịch bảo đảm cực tiểu duy nhất. Kết luận nói về tham số sau lượt thứ $k$; giới hạn là cực tiểu toàn cục của sai số giá trị, không phải giá trị thật. Bước học hằng một phần tư không thỏa điều kiện thứ hai. (≈ 165 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (điểm dừng và điều kiện hội tụ, giả thiết đủ trên mặt trang). **Mục tiêu:** 4. **Liên kết:** ← cài đặt; → ý tưởng chứng minh.
- **Quyết định:** sửa (trang cũ "Hội tụ" không nêu điểm dừng có số; vòng 1: giả thiết đủ, tách chung và riêng).

#### `L07-2-13` Ý tưởng chứng minh: hội tụ của Monte Carlo gradient
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`, `data-bai-toan="1"`, `data-thuat-toan="mc-gradient"`. Mã dàn ý B13.
- **Mặt trang:**
  - "Giữ $w$ cố định trong lượt:"
  - hiển thị: $$\Delta w_k=\alpha_k\Bigl[\underbrace{8\cdot\tfrac74\,(w_{\mathrm{MC}}-w)}_{(1)}+\underbrace{\xi_k}_{(2)}\Bigr]$$
  - chú giải: "(1) hướng trung bình, trung bình 8 bước mỗi lượt; (2) nhiễu, kỳ vọng 0."
  - danh sách:
    - "$\sum_k\alpha_k=\infty$: đi tới đáy."
    - "$\sum_k\alpha_k^2<\infty$: tổng nhiễu hội tụ."
    - "Sửa $w$ trong lượt thêm sai khác bậc $\alpha_k^2$."
- **Số đếm:** đo 39; trần 40 (trang "Ý tưởng chứng minh:"). Phần trung bình viết $14(w_{\mathrm{MC}}-w)$ dưới dạng $8\cdot\tfrac74(\dots)$ để thấy độ dài lượt và $\Sigma_\mu$ (bản chấm mạch 2 §4.9; $8\cdot(-\tfrac{24}{17})=14\,w_{\mathrm{MC}}$, `sb-sua/so_mach2.py`). Hai điều kiện viết bằng công thức nội dòng (mỗi công thức đếm 1, gọn hơn lời). Dòng cuối thay viện dẫn số hiệu định lý (cổng NT; bản chấm toàn bài §4.2); "định lý Robbins–Monro của Bài 05" ở ghi chú diễn giả.
- **Ghi chú diễn giả:** Tổng cập nhật của một lượt bằng bước học nhân phần trung bình cộng nhiễu. 8 là độ dài trung bình của lượt, 7 phần 4 là $\Sigma_\mu$; phần trung bình bằng 14 nhân $w_{\mathrm{MC}}$ trừ $w$: $w$ ở bên trái đáy thì bị đẩy sang phải, ở bên phải thì bị kéo sang trái. Nhiễu có kỳ vọng 0 khi biết quá khứ và phương sai bị chặn theo bình phương chuẩn của $w$. Điều kiện thứ nhất cho tổng các bước đủ dài; điều kiện thứ hai, như định lý Robbins–Monro của Bài 05, cho tổng nhiễu hội tụ. Thuật toán thật sửa $w$ sau từng lần ghé; khi bước học giảm, sai khác so với bản giữ $w$ cố định có bậc hai theo bước học, với hệ số phụ thuộc độ dài lượt. (≈ 175 âm tiết)
- **Lý do:** TB28 (trang "Ý tưởng chứng minh" riêng, 3–5 bước); NT-RL-14 bước 8. **Mục tiêu:** 4. **Liên kết:** ← định lý; → giới hạn.
- **Quyết định:** thêm (bản cũ không có ý tưởng chứng minh; vòng 1: hướng trung bình dạng $w_{\mathrm{MC}}-w$, dòng sai khác bậc hai).

#### `L07-2-14` Giới hạn của Monte Carlo gradient
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="mc-gradient"`. Mã dàn ý B13 (Nhận xét 07.13).
- **Mặt trang:**
  - "Lợi tức không chệch, phương sai lớn; mỗi lượt tốn $O(dT)$."
  - hiển thị: $$\overline{\mathrm{VE}}(w_k)=\underbrace{\overline{\mathrm{VE}}(w_{\mathrm{MC}})}_{(1)}+\underbrace{(w_k-w_{\mathrm{MC}})^\top\Sigma_\mu\,(w_k-w_{\mathrm{MC}})}_{(2)}$$
  - chú giải: "(1) do đặc trưng; (2) do ước lượng."
  - hình: `ve-curve-deck-split.svg` (rộng 640 px, H13b; parabol của `L07-2-07`, thêm điểm "$w=-5$" ở mức "37,23"; đoạn đứng từ trục tới "6,46" ghi "(1)", đoạn từ 6,46 lên 37,23 ghi "(2)" và "30,77")
  - "Trên Lunar Lander, sai số theo lợi tức gồm cả phương sai."
- **Số đếm:** đo 31; trần 40 (trang có hình). Hình thay chú giải số (NT30); $\overline{\mathrm{VE}}(-5)=\tfrac{43039}{1156}\approx37{,}23$, phần (2) $\approx30{,}77$, tính bằng Python (`sb-sua/so_mach2.py`). Chi phí chuyển từ `L07-2-09` (bản chấm toàn bài, bước 8). Câu nối cũ "Hội tụ về …, nhưng:" thành câu đủ (bản chấm mạch 2 §5.3). Dòng Lunar Lander là liên hệ thực tế của "sai số giá trị" (bản chấm toàn bài §5.2).
- **Ghi chú diễn giả:** Cập nhật đầu tiên của một lượt chỉ có khi lượt kết thúc; một lượt Lunar Lander của notebook dài trung bình khoảng 270 bước. Mỗi cập nhật tốn $O(d)$ phép tính, một lượt $O(dT)$, và bộ nhớ giữ cả lượt. Lợi tức cộng mọi phần thưởng ngẫu nhiên tới cuối lượt, nên nhiễu lớn khi lượt dài, bước học phải nhỏ và cần nhiều lượt. Sai số giá trị tách thành hai phần. Phần đầu do đặc trưng quyết định, 6,46 với mức nóng, không giảm khi chạy thêm. Phần sau là sai số ước lượng: sau hai lượt với bước học hằng, $w=-5$ cho tổng khoảng 37,23; theo định lý, phần này về 0. Notebook không biết giá trị thật, nên đo sai bằng lợi tức của các lượt kiểm tra, và con số ấy còn chứa nhiễu của lợi tức. Muốn giảm phần đầu phải đổi đặc trưng; muốn cập nhật trước khi hết lượt phải đổi mục tiêu. (≈ 205 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (chi phí, độ chệch, phương sai, giới hạn có số mở cải tiến, bước 9). **Mục tiêu:** 4. **Liên kết:** ← ý tưởng chứng minh; → câu hỏi.
- **Quyết định:** thêm (mục 7, lệch 6: tách đánh giá thành trang hội tụ và trang giới hạn; vòng 1: chi phí, hình hai phần sai số trên parabol, dòng Lunar Lander).

#### `L07-2-15` Câu hỏi: lần ghé đầu tiên hội tụ về đâu
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`, `data-thuat-toan="mc-gradient"`. Mã dàn ý B14.
- **Mặt trang:**
  - "**Câu hỏi:** Monte Carlo gradient lần ghé đầu cân đều hai trạng thái. Với Robbins–Monro, $w_k$ tới đâu?"
  - `ol type="A"`: "$-\tfrac{96}{119}$" · "$-\tfrac{144}{85}$" · "$\tfrac{24}{17}$"
  - (hiện dần 1) "**Lời giải:** B; A cân theo $\mu$, C là $v_\pi(\mathrm M)$:"
  - (hiện dần 1) hiển thị: $$w=\frac{\tfrac12\cdot\tfrac{24}{17}+\tfrac12\cdot2\cdot\bigl(-\tfrac{84}{17}\bigr)}{\tfrac12\cdot1+\tfrac12\cdot4}=-\tfrac{144}{85}$$
- **Số đếm:** đo 31; trần 40. Câu hỏi về số chưa in (cổng NT; quyết định điều phối 3): dùng phi ví dụ trọng số đều của `L07-2-06` và công thức cực tiểu của `L07-2-07`. Phương án A là hiểu nhầm "mọi biến thể Monte Carlo tới cùng một điểm"; C là hiểu nhầm "mục tiêu không chệch thì ước lượng tiến tới giá trị thật" (mục 1.9). $-\tfrac{144}{85}$ kiểm bằng Python (`sb-sua/so_mach2.py`).
- **Ghi chú diễn giả:** Một phút chọn. Lần ghé đầu cho mỗi trạng thái tối đa một cập nhật mỗi lượt; trên xe đua mọi lượt ghé cả Mát lẫn Nóng, nên hai trạng thái được cân như nhau. Cực tiểu với trọng số đều là âm 144 phần 85, khoảng âm 1,69, khác cực tiểu âm 96 phần 119 của sai số giá trị. Phương án C sai vì hàm $w\,x(s)$ không đi qua giá trị thật; mục tiêu không chệch không kéo theo ước lượng không chệch. (≈ 110 âm tiết)
- **Lý do:** NT33 (câu hỏi sau ý chính cuối của mạch; phương án sai theo hiểu nhầm; không hỏi lại số đã in). **Mục tiêu:** 2, 4. **Liên kết:** ← giới hạn; → bài tập.
- **Quyết định:** sửa `B14` của dàn ý (vòng 1: hỏi điểm tới của lần ghé đầu thay cho $w_{\mathrm{MC}}$ đã in).

#### `L07-2-16` Bài tập: sai số giá trị với hai cách cân
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`. Mã dàn ý B15. Bài tập 07.2 (c)(d) của ghi chú.
- **Mặt trang:**
  - "Xe đua, mức nóng $x=(1;2)$, chính sách $\pi_{\mathrm{deu}}$, mọi lượt bắt đầu ở Mát."
  - danh sách (a)–(b):
    - "(a) Giải thích vì sao Monte Carlo gradient lần ghé đầu cân đều hai trạng thái."
    - "(b) Tính sai số giá trị theo $\mu$ tại nghiệm cân đều, và so với sai số nhỏ nhất khi cập nhật mọi lần ghé."
- **Số đếm:** đo 55; trần 80 (trang "Bài tập:" không lời giải). Không nhãn "Câu hỏi:" (cổng NT; quyết định điều phối 2). Chỉ giữ phần chưa in (quyết định điều phối 3): 07.2(a)(b) đã in ở `L07-2-04`–`L07-2-07`; nghiệm $-\tfrac{144}{85}$ là lời giải `L07-2-15`, nên (b) dùng nó làm dữ kiện. Lời giải ($\tfrac{56628}{7225}\approx7{,}84>6{,}46$) ở ghi chú, không trên mặt trang (NT-RL-14 bước 10).
- **Ghi chú diễn giả:** Câu (a) dùng ý: lần ghé đầu cập nhật mỗi trạng thái tối đa một lần mỗi lượt, nên trọng số là xác suất ghé trong một lượt. Gợi ý: trên xe đua mọi lượt ghé cả Mát lẫn Nóng. Câu (b) thay nghiệm của câu hỏi vừa rồi vào sai số giá trị cân theo ba phần tư và một phần tư. Hai câu (a), (b) của Bài tập 07.2 trong ghi chú tính lại các số của mạch bằng tay. (≈ 95 âm tiết)
- **Lý do:** NT-RL-14 bước 10; NT-RL-10. **Mục tiêu:** 2. **Liên kết:** ← câu hỏi; → mạch 3.
- **Quyết định:** sửa (trang cũ "Bài tập" mạch 2 dùng chuỗi năm trạng thái; vòng 1: bỏ nhãn "Câu hỏi:", chỉ giữ hai phần chưa in).

Thời lượng mạch 2: 30 phút (hàm và đặc trưng 6, phân bố ghé đến cực tiểu 8, ý tưởng đến chạy tay 8, cài đặt đến giới hạn 6, câu hỏi và bài tập 2).

### Mạch 3. TD(0) bán gradient và điểm cố định TD

`#/3`, `data-mach="cai-tien" data-bai-toan="1"`, `L07-3-00`–`L07-3-12`, 13 trang, 26 phút; ghi chú §3.1–§3.4.

**Dòng dẫn (cho người viết, không lên trang).** Từ "Monte Carlo gradient chờ hết bốn bước", thay lợi tức bằng mục tiêu TD, bỏ đạo hàm qua mục tiêu, chạy tay trên cùng hai lượt, rồi tìm điểm $w$ hướng tới khi bước học giảm dần: $w_{\mathrm{TD}}=-\tfrac{36}{35}$, điểm cố định của toán tử Bellman chiếu, với sai số giá trị gấp $\tfrac{76}{75}$ cực tiểu.

**Câu chuyện.** Ở lượt 1, Monte Carlo gradient chỉ có mục tiêu đầu tiên khi xe vào Quá nhiệt. Mục tiêu TD có ngay sau mỗi chuyển, nhưng chứa $w$; cập nhật bán gradient giữ mục tiêu cố định khi lấy đạo hàm, nên bỏ một số hạng của hướng giảm đầy đủ, và hướng TD nói chung không là hướng gradient của $\overline{\mathrm{VE}}$. Trên hai lượt, TD(0) bán gradient đi lên dương trong lượt 1 trong khi Monte Carlo đi xuống âm; chuyển cuối đưa cả hai về $-5$ vì bước học $\tfrac14$. Để tìm điểm tới khi bước học giảm dần, lấy hướng trung bình $\mathbf c-\mathbf Aw$: điểm dừng là $w_{\mathrm{TD}}=\mathbf A^{-1}\mathbf c=-\tfrac{36}{35}$, điểm cố định của $\Pi T_\pi$, khác $w_{\mathrm{MC}}$. Với dữ liệu do chính sách đang đánh giá sinh ra, $\mathbf A$ xác định dương, hướng trung bình kéo $w$ về $w_{\mathrm{TD}}$ từ hai phía, và thuật toán hội tụ về đó.

**Thứ tự trên deck.** tiêu đề mạch → giới hạn của Monte Carlo và mục tiêu TD → cập nhật bán gradient → bán gradient so với hướng giảm đầy đủ → listing → chạy tay có cột Monte Carlo → hướng trung bình, điểm cố định → toán tử Bellman chiếu → hội tụ → ý tưởng chứng minh → so sánh → câu hỏi → bài tập.

**Cụm khái niệm (NT-RL-19).** Vòng 1 sửa tầng theo cổng NT: bán gradient tầng đầy đủ, điểm cố định TD tầng gọn (mục 9).

- "Cập nhật bán gradient" (tầng đầy đủ): nhu cầu `L07-3-01` → định nghĩa `L07-3-02` → ví dụ và phi ví dụ `L07-3-03` (ví dụ: hướng $\tfrac12$; phi ví dụ: hướng giảm đầy đủ $\tfrac38$ của $\tfrac12\delta_1^2$, vi phạm "giữ mục tiêu cố định", vì lấy đạo hàm cả qua mục tiêu) → tính chất `L07-3-03` (hướng TD nói chung không là hướng gradient của $\overline{\mathrm{VE}}$) và `L07-3-04` (TD(0) dạng bảng là trường hợp riêng) → liên hệ thực tế `L07-3-10` (Lunar Lander cập nhật sau từng chuyển).
- "Điểm cố định TD" (tầng gọn): định nghĩa và ví dụ xe đua `L07-3-06` → phi ví dụ `L07-3-07` ($\Pi v_\pi=\Phi w_{\mathrm{MC}}$: vi phạm "điểm cố định của $\Pi T_\pi$", vì $\mathbf Aw_{\mathrm{MC}}=-\tfrac{15}{17}\ne\mathbf c=-\tfrac98$) → bảo đảm `L07-3-08`.
- Từ ví dụ sang công thức: $\delta_0=2$, $\delta_1=\tfrac14$ của `L07-3-02`, `L07-3-03` là hai hàng đầu của bảng `L07-3-05`; bảng đóng góp của `L07-3-06` lấy $\mu$ và các cạnh của hình `L07-2-04` ($\tfrac38$, $\tfrac{13}8$ là đặc trưng trừ $\gamma$ lần đặc trưng kế trung bình); parabol của `L07-2-07` dùng lại ở lời giải `L07-3-11`.

#### `L07-3-00` TD(0) bán gradient và điểm cố định TD (điểm vào mạch 3)
- **Dữ liệu:** `section.strand-title`, `id="mach-3"`, `data-buoc="tieu-de-mach"`. Mã dàn ý C00.
- **Mặt trang:**
  - h2: `span.strand-number` "3." + "TD(0) bán gradient và điểm cố định TD"
  - `p.strand-keys strand-keys-list`, năm `span.key`:
    - "cập nhật ngay sau mỗi chuyển"
    - "bán gradient giữ mục tiêu khi lấy đạo hàm"
    - "TD(0) dạng bảng là trường hợp riêng"
    - "điểm cố định của toán tử Bellman chiếu"
    - "điều kiện hội tụ khi học theo chính sách"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: Monte Carlo gradient hội tụ về cực tiểu của sai số giá trị nhưng chờ hết lượt. Việc của mạch: dùng mục tiêu TD của Bài 05 trên hàm tuyến tính, hiểu vì sao cập nhật mới chỉ là bán gradient, và tìm điểm nó hướng tới. Đầu ra: điểm cố định âm 36 phần 35, định lý hội tụ khi dữ liệu do chính sách đang đánh giá sinh ra, và bảng so sánh với Monte Carlo gradient. (≈ 100 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 3, 4. **Liên kết:** ← giới hạn của Monte Carlo gradient; → mục tiêu TD.
- **Quyết định:** sửa `C00` của dàn ý (vòng 1: năm khóa ngắn theo bản chấm mạch 3 §6; khóa cuối nêu điều kiện, không khẳng định hội tụ trơn; mục 7, lệch 4).

#### `L07-3-01` Mục tiêu TD thay lợi tức
- **Dữ liệu:** `data-buoc="cai-tien"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C01.
- **Mặt trang:**
  - câu nối: "Ở lượt 1, Monte Carlo gradient chờ cả bốn bước."
  - hình: `target-times-deck.svg` (rộng 820 px, H4; dải lượt 1 bốn chuyển; hàng "Monte Carlo": "chờ hết lượt", $G_0,\dots,G_3$ ở cuối; hàng "TD(0)": "sau mỗi chuyển", $Y_0,\dots,Y_3$ dưới từng chuyển; không ghi số)
  - "**Nhắc lại:** mục tiêu TD của Bài 05, $\tA{R_{t+1}}+\tB\gamma\tD{V(S_{t+1})}$, có ngay sau một chuyển."
- **Số đếm:** đo 24; trần 40 (trang có hình). Câu nối ≤ 12 từ (cổng NT). Hình không ghi $Y_0=2$, … trước khi tính (H4). Giới hạn có số của thuật toán trước (NT-RL-14 bước 9).
- **Ghi chú diễn giả:** Dải trên hình là lượt 1. Monte Carlo gradient cần lợi tức, nên bốn cập nhật dồn ở cuối, khi xe đã vào Quá nhiệt. Mục tiêu TD của Bài 05 chỉ cần phần thưởng một bước và giá trị ước lượng ở trạng thái kế, nên có ngay sau chuyển. Trên hàm tuyến tính, giá trị ước lượng ở trạng thái kế là $w$ nhân đặc trưng, nên mục tiêu chứa chính tham số đang học. Một lượt Lunar Lander dài khoảng 270 bước; TD cập nhật ở từng bước. (≈ 120 âm tiết)
- **Lý do:** NT-RL-14 bước 9 (giới hạn có số mở vòng mới), bước 5 (tính chất được khai thác: bootstrap). **Mục tiêu:** 3. **Liên kết:** ← mạch 2; → cập nhật bán gradient.
- **Quyết định:** sửa (trang cũ "Từ Monte Carlo sang TD" không có hình thời điểm; vòng 1: câu nối ngắn, hình không số).

#### `L07-3-02` Cập nhật bán gradient (semi-gradient)
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C02.
- **Mặt trang:**
  - hộp "**Định nghĩa.**":
  - hiển thị: $$w\leftarrow w+\alpha\,\bigl[\underbrace{\tA{R_{t+1}}+\tB\gamma\,\tD{\hat v(S_{t+1},w)}}_{(1)\ \tC{Y_t}}-\tD{\hat v(S_t,w)}\bigr]\,\underbrace{\nabla\tD{\hat v(S_t,w)}}_{(2)}$$
  - chú giải: "(1) mục tiêu TD, giữ như hằng số; (2) chỉ qua ước lượng, bằng $x(S_t)$."
  - hiển thị (thay số, chuyển đầu của lượt 1): $$\tC{Y_0}=\tA2+\tB{\tfrac12}\cdot0=2,\quad \delta_0=2-0=2,\quad w=0+\tfrac14\cdot2\cdot1=\tfrac12$$
  - "**Trực quan.** Khi lấy đạo hàm, thuật toán giữ nguyên mục tiêu TD."
- **Số đếm:** đo 30; trần 40. Hai công thức hiển thị; thay số thành khối hiển thị (giảm ký hiệu nội dòng, bản chấm mạch 3 §6). Sai số TD $\delta_t=\tC{Y_t}-\tD{\hat v(S_t,w)}$ gọi tên ở ghi chú diễn giả (Bài 05 đã có tên này).
- **Ghi chú diễn giả:** Nhắc lại từ Bài 05: mục tiêu TD và sai số TD, với ô $V$ thay bằng giá trị ước lượng. Mục tiêu chứa $w$, nên nếu lấy đạo hàm của bình phương sai số theo $w$ một cách đầy đủ, sẽ có thêm một số hạng đến từ mục tiêu. Cập nhật bán gradient bỏ số hạng đó: mục tiêu được giữ như hằng số, đạo hàm chỉ đi qua ước lượng ở trạng thái hiện tại. Với hàm tuyến tính, đạo hàm đó là vector đặc trưng. Chuyển đầu của lượt 1 cho mục tiêu 2, sai số 2, và $w$ thành một phần hai; vì $w=0$, phần dự đoán tương lai chưa lộ ra, chuyển thứ hai sẽ cho thấy nó. (≈ 145 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (ý tưởng, một cập nhật tính tay); NT31; Định nghĩa 07.14, Ví dụ 07.8. **Mục tiêu:** 3. **Liên kết:** ← mục tiêu TD; → vì sao gọi là bán gradient.
- **Quyết định:** sửa (trang cũ "TD(0) bán gradient" không có thay số; vòng 1: "Trực quan." câu đủ, thay số hiển thị).

#### `L07-3-03` Bán gradient và hướng giảm đầy đủ
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C03.
- **Mặt trang:**
  - câu nối: "Chuyển Nóng → Mát, $w=\tfrac12$."
  - hình: `semi-full-gradient-deck-l1.svg` rồi `semi-full-gradient-deck-l2.svg` (rộng 720 px, H14; hai ảnh đầy đủ thay nhau, không chồng; nút "$w$ = 1/2" tách hai nhánh: nhánh trái tới "$\hat v$(Nóng) = 1", nhánh phải tới "$\hat v$(Mát) = 1/2" rồi "mục tiêu 5/4"; hai nhánh gặp ở "δ = 1/4"; lớp 1: đường qua Nóng tô, nhánh mục tiêu có vạch chặn, mũi tên "hướng bán gradient" (cả hai ảnh ghi "trước khi nhân bước học") $\tfrac12$; lớp 2: nhánh mục tiêu mở, mũi tên "hướng giảm của $\tfrac12\delta_1^2$" $\tfrac38$, đoạn chênh "−1/8")
  - hiển thị (`aligned`): $$\begin{aligned}\delta_1\,x(\mathrm N)&=\tfrac14\cdot2=\tfrac12\\ -\nabla\tfrac12\delta_1^2=\delta_1\bigl[x(\mathrm N)-\tB\gamma\,x(\mathrm M)\bigr]&=\tfrac14\bigl(2-\tfrac12\bigr)=\tfrac38\end{aligned}$$
  - "Hướng $\tfrac38$ lấy đạo hàm qua cả mục tiêu nên không là bán gradient."
  - "Hướng TD nói chung không là gradient của sai số giá trị."
- **Số đếm:** đo 30; trần 40 (trang có hình). Hai mũi tên là hướng trước khi nhân bước học (ghi chú diễn giả). Hướng chỉ thị $(0;\tfrac54)$ và Hệ quả 07.16 chuyển sang `L07-3-04` (bản chấm mạch 3 §3.3, bản chấm toàn bài: một phép so sánh mỗi trang). Phi ví dụ có lý do trên mặt trang (cổng NT). Ba đại lượng tách bạch: hướng bán gradient, hướng giảm của $\tfrac12\delta_1^2$ và hướng gradient của $\overline{\mathrm{VE}}$; câu cuối nói về đại lượng thứ ba, kiểm bằng hai nghiệm khác nhau ở `L07-3-06`.
- **Ghi chú diễn giả:** Chuyển thứ hai của lượt 1 đi từ Nóng về Mát với phần thưởng 1, khi $w$ đã là một phần hai. Tham số đi vào sai số TD qua hai đường: dự đoán ở Nóng bằng 1, và dự đoán ở Mát bằng một phần hai nằm trong mục tiêu 5 phần 4. Sai số TD là một phần tư. Bán gradient chặn đường qua mục tiêu: hướng là sai số nhân đặc trưng ở Nóng, một phần hai. Hướng giảm của nửa bình phương sai số TD lấy đạo hàm qua cả hai đường, thêm âm một phần tám, được 3 phần 8. Cả hai là hướng trước khi nhân bước học. Vì mục tiêu TD chứa $w$, cập nhật TD nói chung không là bước gradient của sai số giá trị; mạch này sẽ thấy nó dừng ở một điểm khác cực tiểu. (≈ 165 âm tiết)
- **Lý do:** NT-RL-19 (ví dụ và phi ví dụ cùng chuyển); NT30 (hình hai nhánh); Ví dụ 07.9. **Mục tiêu:** 3. **Liên kết:** ← định nghĩa; → listing.
- **Quyết định:** thêm (bản cũ không so hai hướng; vòng 1: hình hai nhánh, hai hướng hiển thị, lý do phi ví dụ, tính chất không là gradient của $\overline{\mathrm{VE}}$; trường hợp bảng chuyển sang `L07-3-04`).

#### `L07-3-04` Thuật toán TD(0) bán gradient (TD0-BÁN-GRADIENT)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`, `data-vai="cai-tien"`. Mã dàn ý C04 (gộp C06).
- **Mặt trang:**
  - câu nối: "Hai chỗ đổi: cập nhật trong vòng bước, mục tiêu TD."
  - "**Đầu vào:** lượt của $\pi$, tối đa $L$ bước. **Đầu ra:** $w$."
  - listing hai cột (`span.line-changed` ở dòng đánh dấu [đổi]):
    - trái:
      ```
      TD0-BÁN-GRADIENT(π, x, γ, K, L, (α_k))
      1   w ← 0
      2   với k = 1, …, K:
      2.1 →  quan sát S_0; t ← 0                                     [đổi]
      2.2 →  chọn A_t ~ π(·|S_t); quan sát R_{t+1}, S_{t+1}           [đổi]
      2.3 →  Y_t ← MỤC-TIÊU-TD(R_{t+1}, S_{t+1}, w, γ)                 [đổi]
      2.4 →  w ← CẬP-NHẬT-GRADIENT(w, x(S_t), Y_t, α_k)
      2.5 →  nếu S_{t+1} kết thúc hay t + 1 = L: sang lượt mới           [đổi]
      →     ngược lại: t ← t + 1, về dòng 2.2
      3   trả w
      ```
    - phải:
      ```
      MỤC-TIÊU-TD(r, s′, w, γ)                                        [đổi]
      1  nếu s′ kết thúc: trả r
      2  trả r + γ wᵀx(s′)    ▷ cả khi lượt bị cắt

      CẬP-NHẬT-GRADIENT(w, x, Y, α)   ▷ như MC-GRADIENT
      1  e ← Y − wᵀx
      2  trả w + α e x
      ```
  - "Đặc trưng chỉ thị cho lại TD(0) dạng bảng."
- **Số đếm:** đo 32 (ngoài khối mã); trần 40. Cột trái 10 dòng, cột phải 6 dòng. Listing theo Thuật toán 07.15. "Đầu vào:" thêm theo cổng NT. Câu trường hợp riêng (Hệ quả 07.16) chuyển từ `L07-3-03` (bản chấm mạch 3 §3.3); chú thích "cả khi lượt bị cắt" ở dòng 2 của `MỤC-TIÊU-TD` (bản chấm mạch 3, bước 7). Chi phí chuyển sang hàng "chi phí" của `L07-3-10`.
- **Ghi chú diễn giả:** So với Monte Carlo gradient, thân lượt không còn sinh cả lượt rồi tính lợi tức; mỗi chuyển được dùng ngay. Thủ tục cập nhật giữ nguyên, chỉ mục tiêu đổi. Ở trạng thái kết thúc mục tiêu là phần thưởng, vì đặc trưng ở đó bằng 0. Lượt bị cắt ở $L$ bước vẫn dùng được: chuyển cuối bootstrap, vì trạng thái kế chưa phải trạng thái kết thúc thật. Với đặc trưng chỉ thị và $w=(\tfrac12;0)$, chuyển Nóng về Mát chỉ sửa thành phần của Nóng, thêm một phần tư nhân 5 phần 4: đúng TD(0) dạng bảng, theo Hệ quả 07.16. Trong ghi chú, hai hàm Python là td_target và td0_semi_gradient; notebook Lunar Lander gọi hàm sau là td0_linear. (≈ 160 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (vòng rút gọn: dòng đổi tô); vai `cai-tien`; yêu cầu tác giả ("trường hợp riêng"). **Mục tiêu:** 3. **Liên kết:** ← hai hướng; → chạy tay cùng hai lượt.
- **Quyết định:** sửa (trang cũ không đánh dấu dòng đổi; vòng 1: đầu vào, câu trường hợp riêng, chú thích lượt bị cắt).

#### `L07-3-05` Chạy tay TD(0) bán gradient, cột Monte Carlo
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C05.
- **Mặt trang:**
  - câu nối: "Cùng hai lượt, $\alpha=\tfrac14$; cột cuối là Monte Carlo gradient."
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment` (hiện dần 1–7):

    | Lượt | $t$ | Chuyển | $\tC{Y_t}$ | $\delta_t$ | $w$ mới | Monte Carlo sau lượt |
    |---:|---:|---|---|---:|---:|---:|
    | 1 | 0 | $\mathrm M\xrightarrow{2}\mathrm N$ | $2+\tfrac12\cdot0=2$ | $2$ | $\tfrac12$ | $\tfrac7{16}$ |
    | 1 | 1 | $\mathrm N\xrightarrow{1}\mathrm M$ | $1+\tfrac12\cdot\tfrac12=\tfrac54$ | $\tfrac14$ | $\tfrac58$ | $-\tfrac14$ |
    | 1 | 2 | $\mathrm M\xrightarrow{2}\mathrm N$ | $2+\tfrac12\cdot\tfrac54=\tfrac{21}8$ | $2$ | $\tfrac98$ | $-\tfrac{15}{16}$ |
    | 1 | 3 | $\mathrm N\xrightarrow{-10}\mathrm Q$ | $-10$ | $-\tfrac{49}4$ | $-5$ | $-5$ |
    | 2 | 0 | $\mathrm M\xrightarrow{1}\mathrm M$ | $1+\tfrac12\cdot(-5)=-\tfrac32$ | $\tfrac72$ | $-\tfrac{33}8$ | $-\tfrac{31}8$ |
    | 2 | 1 | $\mathrm M\xrightarrow{2}\mathrm N$ | $2+\tfrac12\cdot(-\tfrac{33}4)=-\tfrac{17}8$ | $2$ | $-\tfrac{29}8$ | $-\tfrac{117}{32}$ |
    | 2 | 2 | $\mathrm N\xrightarrow{-10}\mathrm Q$ | $-10$ | $-\tfrac{11}4$ | $-5$ | $-5$ |
  - (hiện dần 8) "Ở lượt 1, trước chuyển cuối, hai tham số trái dấu."
  - (hiện dần 8) hiển thị: $$w+\tfrac14\,(-10-2w)\cdot2=-5$$
  - (hiện dần 8) "Với bước học này, chuyển cuối đưa cả hai về $-5$."
- **Số đếm:** đo 39; trần 40. Cột cuối đổi tên "Monte Carlo sau lượt" (bản chấm mạch 3, bước 6: Monte Carlo không cập nhật sau từng chuyển; hàng của nó tính khi hết lượt). Lớp 8 khoanh bốn ô $-5$ (`td.trace-cell-changed` và viền chung, bản chấm toàn bài §3) và thêm phép tính của chuyển cuối (bản chấm mạch 3 §3.1, Bài tập 07.3(b)). Số sau "$\tfrac12\cdot$" trong cột $Y_t$ là $\hat v(S_{t+1},w)$ với $w$ trước cập nhật (ghi chú diễn giả).
- **Ghi chú diễn giả:** Mỗi hàng chạy các dòng 2.2 đến 2.4 một lần. Trong cột mục tiêu, số sau một phần hai là giá trị ước lượng ở trạng thái kế với $w$ trước cập nhật. Trong lượt 1, TD đưa $w$ lên một phần hai, năm phần tám, chín phần tám, vì mục tiêu TD đọc giá trị ước lượng còn dương; Monte Carlo, tính sau khi hết lượt, xuống âm từ bước hai, vì lợi tức đã chứa phần thưởng âm mười. Ở chuyển cuối, cả hai có mục tiêu âm 10, đặc trưng ở Nóng là 2 và bước học một phần tư, nên giá trị trước bị triệt tiêu và cả hai về âm 5. Đó là kết quả của một lần chạy với bước học hằng, chưa phải điểm tới. (≈ 165 âm tiết)
- **Lý do:** NT23; NT-RL-14 (chạy tay trên cùng lượt, cột của thuật toán trước). **Mục tiêu:** 3. **Liên kết:** ← listing; → TD đi về đâu khi bước học giảm dần.
- **Quyết định:** sửa (trang cũ chạy tay trên chuỗi năm trạng thái; vòng 1: tên cột, lý do cùng về $-5$, câu trái dấu).

#### `L07-3-06` Hướng trung bình và điểm cố định TD (TD fixed point)
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C07.
- **Mặt trang:**
  - câu nối: "Để tìm điểm tới, xét hướng trung bình khi giữ $w$ cố định."
  - hộp "**Mệnh đề.**" (Mệnh đề 07.18(a)), trạng thái theo $\mu$:
  - hiển thị: $$\mathbb E\bigl[\delta_t\,x_t\bigr]=\underbrace{\mathbb E\bigl[\tA{R_{t+1}}\,x_t\bigr]}_{\mathbf c}-\underbrace{\mathbb E\bigl[x_t\bigl(x_t-\tB\gamma\,x_{t+1}\bigr)^\top\bigr]}_{\mathbf A}\,w$$
  - bảng đóng góp (hiện dần sau công thức):

    | Trạng thái | $\mu$ | $x$ | $\mathbb E[\tA R]$ | $\mathbb E[x']$ | $x-\tB\gamma\,\mathbb E[x']$ |
    |---|---:|---:|---:|---:|---:|
    | Mát | $\tfrac34$ | $1$ | $\tfrac32$ | $\tfrac54$ | $\tfrac38$ |
    | Nóng | $\tfrac14$ | $2$ | $-\tfrac92$ | $\tfrac34$ | $\tfrac{13}8$ |
  - hiển thị (thay số): $$\mathbf A=\tfrac34\cdot1\cdot\tfrac38+\tfrac14\cdot2\cdot\tfrac{13}8=\tfrac{35}{32},\quad \mathbf c=\tfrac34\cdot\tfrac32\cdot1+\tfrac14\cdot\bigl(-\tfrac92\bigr)\cdot2=-\tfrac98,\quad w_{\mathrm{TD}}=-\tfrac{36}{35}$$
  - "**Trực quan.** $w_{\mathrm{TD}}$ là chỗ cập nhật trung bình bằng 0."
- **Số đếm:** đo 30; trần 40. Hai công thức hiển thị; dưới ngoặc chỉ ký hiệu $\mathbf c$, $\mathbf A$ (không chữ trong `\text{}`). $x_t$ là đặc trưng hiện tại $x(S_t)$ (ghi chú diễn giả). Bảng đóng góp thay dòng chú giải và câu "đặc trưng kế trung bình …" (bản chấm toàn bài §3, bản chấm mạch 3 §3.4); số kiểm bằng `sb-sua/so_mach3.py`. Câu nối theo bản chấm mạch 3 §3.1, ≤ 12 từ.
- **Ghi chú diễn giả:** Thuật toán chỉ thấy từng chuyển; kỳ vọng xuất hiện khi phân tích điểm tới. $x_t$ viết gọn cho đặc trưng hiện tại. Hướng của một chuyển tách thành phần chứa thưởng và phần chứa $w$; lấy trung bình hai phần được $\mathbf c$ và $\mathbf A$. Bảng đọc từ các cạnh của hình phân bố ghé: ở Mát, thưởng trung bình 3 phần 2 và đặc trưng kế trung bình 5 phần 4; ở Nóng, âm 9 phần 2 và 3 phần 4. Cân theo $\mu$ và nhân với đặc trưng hiện tại được $\mathbf A$ bằng 35 phần 32, $\mathbf c$ bằng âm 9 phần 8. Dạng ma trận $\Phi^\top D(I-\gamma P_\pi)\Phi$ và $\Phi^\top Dr_\pi$ là Định nghĩa 07.17; Sutton và Barto viết $\mathbf b$ cho $\mathbf c$. Điểm cố định âm 36 phần 35 khác cực tiểu âm 96 phần 119. (≈ 185 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (điểm bất động); NT31; NT30 (bảng đóng góp); Định nghĩa 07.17, Mệnh đề 07.18(a), Ví dụ 07.11. **Mục tiêu:** 4. **Liên kết:** ← chạy tay; → ý nghĩa hình học.
- **Quyết định:** sửa (trang cũ cho $\mathbf A$, $\mathbf b$ không thay số; vòng 1: câu nối từ bảng chạy tay, công thức tách hai phần, bảng đóng góp).

#### `L07-3-07` Toán tử Bellman chiếu (projected Bellman operator)
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C08.
- **Mặt trang:**
  - câu nối: "**Nhắc lại:** toán tử Bellman $T_\pi v=\tA{r_\pi}+\tB\gamma P_\pi v$."
  - "$\Phi w$: dự đoán; hàng của $\Phi$ là đặc trưng."
  - "$\Pi$ chọn dự đoán tuyến tính có sai số bình phương theo $\mu$ nhỏ nhất."
  - "**Mệnh đề.** $\mathbf Aw=\mathbf c$ khi và chỉ khi $\Phi w=\Pi T_\pi(\Phi w)$."
  - hình: `projected-bellman-deck-base.svg` + `projected-bellman-deck-l1.svg`, `projected-bellman-deck-l2.svg` (`figure.trace-stack`, rộng 720 px, cột phải, H15; đường MC → Bellman → chiếu tới $-\tfrac{225}{238}\approx-0{,}945$; trục "v(Mát)", "v(Nóng)"; ba lớp: (1) đường "mọi w·x" qua gốc, hướng (1;2); (2) điểm "$v_\pi$", nét đứt chiếu tới "MC" $\Phi w_{\mathrm{MC}}$; (3) điểm "TD" $\Phi w_{\mathrm{TD}}$, mũi tên "Bellman" tới $(\tfrac67;-\tfrac{171}{35})$, nét đứt chiếu về "TD"; mũi tên ngắn từ "MC" qua Bellman rồi chiếu, ghi "không trở lại"; ô phóng to đoạn đường chứa hai điểm, ghi "$w=-0{,}807$", "$w=-1{,}029$"; không vẽ dấu góc vuông)
  - (hiện dần 3) hiển thị: $$\mathbf Aw_{\mathrm{MC}}=-\tfrac{15}{17}\ne\mathbf c=-\tfrac98$$
- **Số đếm:** đo 38; trần 40 (trang có hình). Phi ví dụ có phép kiểm trên mặt trang (cổng NT; bản chấm mạch 3 §3.5): $\Phi w_{\mathrm{MC}}$ nằm trong lớp dự đoán, chỉ vi phạm "điểm cố định của $\Pi T_\pi$". Câu về $\Phi$ (bản chấm toàn bài §7) và câu phép chiếu (bản chấm toàn bài §3) lên mặt trang; dòng thay số $T_\pi(\Phi w_{\mathrm{TD}})\xrightarrow{\Pi}\Phi w_{\mathrm{TD}}$ chuyển lên hình (lớp 3). Phép chiếu theo $\mu$ không vuông góc trong hệ trục thường (ghi chú diễn giả). Gộp trạng thái không in: câu (a) của bài tập `L07-3-12`.
- **Ghi chú diễn giả:** Ma trận $\Phi$ có hàng là vector đặc trưng của từng trạng thái, nên $\Phi w$ là vector giá trị ước lượng; trên xe đua nó nằm trên đường thẳng hướng một, hai, Nóng luôn gấp đôi Mát. Phép chiếu lấy điểm trên đường có sai số bình phương nhỏ nhất cân theo $\mu$, nên nét chiếu không vuông góc trong hệ trục thường. Monte Carlo gradient hướng tới chiếu của giá trị thật. Áp toán tử Bellman lên điểm TD đưa nó ra khỏi đường, tới 6 phần 7, âm 171 phần 35; chiếu lại thì rơi đúng chỗ cũ. Điểm Monte Carlo qua Bellman rồi chiếu thì không trở lại chính nó: $\mathbf A w_{\mathrm{MC}}$ bằng âm 15 phần 17, khác $\mathbf c$. Hai điểm gần nhau trên đường, âm 0,807 và âm 1,029. (≈ 175 âm tiết)
- **Lý do:** NT30 (hình chở quan hệ hình học, ba lớp); NT-RL-19 (phi ví dụ có phép kiểm); Mệnh đề 07.18(b), Ví dụ 07.11. **Mục tiêu:** 4. **Liên kết:** ← điểm cố định; → khi nào hội tụ về đó.
- **Quyết định:** sửa (trang cũ trên chuỗi năm trạng thái; vòng 1: câu $\Phi$ và phép chiếu, ba lớp hình, mũi tên "không trở lại", phép kiểm phi ví dụ).

#### `L07-3-08` Hội tụ: TD(0) bán gradient
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C09.
- **Mặt trang:**
  - hộp "**Định lý.**":
    - "**Giả thiết:** như Monte Carlo gradient, $\tB\gamma<1$; dữ liệu và $\mu$ do chính $\pi$ sinh ra; cột đặc trưng độc lập trên trạng thái được ghé."
    - "**Kết luận:** $\mathbf A$ xác định dương và $w_k\to w_{\mathrm{TD}}$ hầu chắc chắn."
  - hình: `td-pull-deck.svg` (rộng 720 px, H16; trục số $w$; điểm "$w_{\mathrm{TD}}$" giữa, ghi "hướng trung bình = 0"; tại "$w=-2$" mũi tên sang phải "+17/16"; tại "$w=0$" mũi tên sang trái "−9/8"; tiêu đề hình "kéo về $w_{\mathrm{TD}}$")
  - hiển thị: $$\mathbf c-\mathbf Aw=-\tfrac{35}{32}\bigl(w-w_{\mathrm{TD}}\bigr)$$
- **Số đếm:** đo 39; trần 40 (trang "Hội tụ:", trần của `deck_lint`). Chỉ điều kiện riêng của Định lý 07.19 (quyết định điều phối, ưu tiên một); phần chung đã nêu ở `L07-2-12` ("Giả thiết chung"). Hình trục số và công thức nối "xác định dương" với lực kéo về nghiệm (bản chấm mạch 3 §3.6); $\tfrac{17}{16}$, $-\tfrac98$ tính bằng `sb-sua/so_mach3.py`. Cận (9.14) chuyển sang `L07-3-10`; tỉ số $\tfrac{76}{75}$ là lời giải `L07-3-11`.
- **Ghi chú diễn giả:** Định lý 07.19. Giả thiết chung như Monte Carlo gradient: trạng thái hữu hạn, phần thưởng và đặc trưng bị chặn, các lượt độc lập cùng phân bố đầu, kết thúc hầu chắc chắn, bước học Robbins–Monro. Điều kiện riêng: gamma nhỏ hơn 1; dữ liệu do chính chính sách đang đánh giá sinh ra, nên $\mu$ là phân bố ghé của chính sách ấy; các cột đặc trưng độc lập tuyến tính trên các trạng thái được ghé. Với $d=1$, hướng trung bình bằng âm 35 phần 32 nhân $w$ trừ $w_{\mathrm{TD}}$: bên trái điểm cố định hướng dương, bên phải hướng âm, nên hai phía đều kéo về nghiệm; đó là ý nghĩa của "xác định dương". Phần (a) được chứng minh ở trang sau; phần (b) trích dẫn Sutton và Barto, trang 206 đến 208, và Tsitsiklis và Van Roy năm 1997, phát biểu cho nhiệm vụ tiếp diễn; bài toán theo lượt đưa về đó bằng cách nối các lượt. (≈ 200 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (điều kiện hội tụ, giả thiết quyết định trên mặt trang); NT30. **Mục tiêu:** 4. **Liên kết:** ← Bellman chiếu; → vì sao $\mathbf A$ xác định dương.
- **Quyết định:** sửa (trang cũ thay số vào cận (9.14) cho bài toán theo lượt; vòng 1: giả thiết riêng đủ, hình lực kéo, cận chuyển đi).

#### `L07-3-09` Ý tưởng chứng minh: $\mathbf A$ xác định dương (positive definite)
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C10.
- **Mặt trang:**
  - hiển thị: $$\mathbf A=\Phi^\top B\,\Phi,\qquad B=D\,(I-\tB\gamma P_\pi),\qquad D=\operatorname{diag}(\mu)$$
  - danh sách (hiện dần 1–4), trên các trạng thái có $\mu>0$:
    - "Đường chéo của $B$ dương, ngoài đường chéo không dương."
    - "Tổng hàng dương, ít nhất $(1-\tB\gamma)\mu(s)$."
    - "Tổng cột không âm vì $\mu$, $P_\pi$ cùng từ $\pi$:"
    - "Chéo trội và cột đặc trưng độc lập cho $\mathbf A$ xác định dương."
  - hiển thị (hiện dần 3, `aligned`): $$\begin{aligned}\eta^\top-\eta^\top P_\pi&=h^\top\\ \mathbf 1^\top B&=(1-\tB\gamma)\,\mu^\top+\frac{\tB\gamma\,h^\top}{\sum_s\eta(s)}\ \ge0\end{aligned}$$
- **Số đếm:** đo 39; trần 40 (trang "Ý tưởng chứng minh:"). Định nghĩa $B$ thành khối hiển thị (bản chấm mạch 3 §6); quan hệ của $\eta$ nổi bật ở lớp 3 (bản chấm mạch 3 §3.6). Ma trận $B$ của xe đua và tổng hàng, tổng cột ($B\mathbf 1=(\tfrac38;\tfrac3{16})$, $\mathbf 1^\top B=(\tfrac7{16};\tfrac18)$) ở ghi chú diễn giả vì hai khối hiển thị đã dùng. Phạm vi "$\mu>0$" theo Mệnh đề 07.31.
- **Ghi chú diễn giả:** Tách $\mathbf A$ thành $\Phi^\top B\Phi$; đủ chứng minh $B+B^\top$ xác định dương. Đường chéo của $B$ dương và phần ngoài không dương. Tổng hàng ít nhất là một trừ gamma nhân $\mu(s)$. Tổng cột dùng phương trình của $\eta$: số bước ở mỗi trạng thái bằng phân bố đầu cộng số bước đến từ trạng thái khác; điều này chỉ đúng khi chính sách sinh ra tần suất ghé cũng là chính sách tạo ma trận chuyển trong $\mathbf A$. Học khác chính sách làm hỏng đúng bước này; mạch 5 có phản ví dụ. Trên xe đua, $B$ có hàng 15 phần 32, âm 3 phần 32 và âm 1 phần 32, 7 phần 32; tổng hàng 3 phần 8 và 3 phần 16, tổng cột 7 phần 16 và 1 phần 8, đều dương. (≈ 175 âm tiết)
- **Lý do:** TB28; chỗ dùng giả thiết theo chính sách được chỉ trên mặt trang. **Mục tiêu:** 4. **Liên kết:** ← định lý; → so sánh hai thuật toán.
- **Quyết định:** sửa (trang cũ chép đủ chứng minh; vòng 1: $B$ hiển thị, phạm vi $\mu>0$, quan hệ $\eta$ nổi bật, số xe đua vào ghi chú diễn giả).

#### `L07-3-10` So sánh Monte Carlo gradient và TD(0) bán gradient
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C11.
- **Mặt trang:**
  - bảng `Tiêu chí | Monte Carlo gradient | TD(0) bán gradient`:

    | | Monte Carlo gradient | TD(0) bán gradient |
    |---|---|---|
    | mục tiêu | $\tC{G_t}$ | $\tA{R_{t+1}}+\tB\gamma\,\tD{\hat v(S_{t+1},w)}$ |
    | độ chệch của mục tiêu | không | có thể, do dự đoán kế |
    | nguồn phương sai | cả phần lượt còn lại | một chuyển |
    | chi phí mỗi bước | $O(d)$, giữ lượt | $O(d)$, không giữ lượt |
    | điểm tới | cực tiểu $\overline{\mathrm{VE}}$ | điểm cố định $\Pi T_\pi$ |
  - "**Bảo đảm:** nhiệm vụ tiếp diễn, $\mu$ dừng của $\pi$:"
  - hiển thị: $$\overline{\mathrm{VE}}(w_{\mathrm{TD}})\le\frac1{1-\tB\gamma}\,\min_w\overline{\mathrm{VE}}(w)$$
  - "TD bình phương tối thiểu (least-squares TD, LSTD) giải hệ ước lượng từ dữ liệu Lunar Lander."
- **Số đếm:** đo 73; trần 80 (trang so sánh). Hàng "bảo đảm" cũ bỏ: hai cột so hai loại thuộc tính khác nhau (bản chấm mạch 3 §5.6); giả thiết hội tụ đã ở `L07-2-12`, `L07-3-08`. Cận (9.14) chuyển từ `L07-3-08`, với phạm vi đủ (cổng NT, ưu tiên một). Cột "điểm tới" ghi bằng lời, không ghi số, để câu hỏi `L07-3-11` không hỏi lại số đã in. Tên LSTD tiếng Việt trước (cổng NT; bản chấm toàn bài §5.3).
- **Ghi chú diễn giả:** Monte Carlo gradient có mục tiêu không chệch nhưng phương sai của cả phần lượt còn lại, và chỉ cập nhật khi hết lượt. TD(0) bán gradient có mục tiêu có thể chệch khi ước lượng ở trạng thái kế còn sai, nhưng phương sai của một chuyển, và cập nhật ngay; trên Lunar Lander nó cập nhật sau từng chuyển của lượt bay. Cả hai tốn $O(d)$ mỗi bước; Monte Carlo phải giữ cả lượt. Cận của Sutton và Barto, công thức 9.14, chỉ phát biểu cho nhiệm vụ tiếp diễn với $\mu$ là phân bố dừng của chính sách đang đánh giá; với gamma 0,99 hệ số là 100, và xe đua theo lượt không thuộc phạm vi của cận. Khi đã có một tập chuyển, LSTD ước lượng thẳng $\mathbf A$ và $\mathbf c$ bằng trung bình mẫu rồi giải hệ; notebook Lunar Lander có hàm lstd. (≈ 185 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (so sánh, chi phí); TB24; Nhận xét 07.20. **Mục tiêu:** 4. **Liên kết:** ← ý tưởng chứng minh; → câu hỏi.
- **Quyết định:** sửa (trang cũ có tám hàng, có số; vòng 1: hàng chệch, phương sai, chi phí, điểm tới viết lại; cận với phạm vi; LSTD có tên tiếng Việt).

#### `L07-3-11` Câu hỏi: sai số giá trị tại điểm cố định TD
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`, `data-thuat-toan="td0-ban-gradient"`. Mã dàn ý C12.
- **Mặt trang:**
  - "**Câu hỏi:** Trên xe đua, sai số giá trị tại $w_{\mathrm{TD}}$ so với cực tiểu thế nào?"
  - `ol type="A"`: "bằng nhau" · "lớn hơn 1,3 %" · "nhỏ hơn" · "gấp đôi, đúng cận"
  - (hiện dần 1) hình: `ve-curve-deck-td.svg` (rộng 640 px, H13c; parabol của `L07-2-07`, điểm "MC" $(-0{,}807;\,6{,}46)$ ở đáy, điểm "TD" $(-1{,}029;\,6{,}55)$ cao hơn; đoạn đứng giữa hai mức ghi "tăng 1,3 %")
  - (hiện dần 1) "**Lời giải:** B; cận D chỉ cho nhiệm vụ tiếp diễn:"
  - (hiện dần 1) hiển thị (`aligned`): $$\begin{aligned}\overline{\mathrm{VE}}(w_{\mathrm{TD}})&=\overline{\mathrm{VE}}(w_{\mathrm{MC}})+\tfrac74\bigl(-\tfrac{36}{35}+\tfrac{96}{119}\bigr)^2\approx6{,}546\\ \overline{\mathrm{VE}}(w_{\mathrm{TD}})/\overline{\mathrm{VE}}(w_{\mathrm{MC}})&=\tfrac{76}{75}\approx1{,}013\end{aligned}$$
- **Số đếm:** đo 39; trần 40. Câu hỏi về số chưa in (quyết định điều phối 3: so sánh sai số giá trị); tỉ số và parabol hai điểm theo bản chấm toàn bài §3, đặt ở lời giải để không in trước. Phương án A: hiểu nhầm "hai thuật toán hội tụ về cùng điểm"; C: "TD ít phương sai nên sai số nhỏ hơn"; D: áp cận của nhiệm vụ tiếp diễn cho bài toán theo lượt, và nhầm cận là đẳng thức. Số kiểm bằng `sb-sua/so_mach3.py`.
- **Ghi chú diễn giả:** Một phút chọn. Cực tiểu của sai số giá trị là đáy parabol, nên mọi điểm khác cho sai số lớn hơn: loại A và C. Phương sai nhỏ giúp đi nhanh hơn, không đổi điểm tới. Cận một chia một trừ gamma bằng 2 với gamma một phần hai, nhưng cận chỉ phát biểu cho nhiệm vụ tiếp diễn, và cận là chặn trên, không phải giá trị. Trên xe đua, sai số tại điểm TD khoảng 6,546, chỉ lớn hơn cực tiểu 6,460 khoảng 1,3 phần trăm. (≈ 120 âm tiết)
- **Lý do:** NT33 (câu hỏi sau ý chính cuối của mạch; không hỏi lại số đã in). **Mục tiêu:** 4. **Liên kết:** ← so sánh; → bài tập.
- **Quyết định:** sửa `C12` của dàn ý (vòng 1: hỏi so sánh sai số giá trị thay cho điểm tới đã in ở `L07-3-06`).

#### `L07-3-12` Bài tập: điểm cố định với gộp trạng thái
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`. Mã dàn ý C13. Bài tập 07.4 của ghi chú.
- **Mặt trang:**
  - "Xe đua dùng chính sách chọn đều. Gộp Mát và Nóng vào một nhóm: $x(\mathrm M)=x(\mathrm N)=1$."
  - danh sách (a)–(c):
    - "(a) Tính ma trận $\mathbf A$, vector $\mathbf c$, điểm cố định TD và cực tiểu sai số giá trị."
    - "(b) Tính tỉ số sai số giá trị tại hai điểm đó."
    - "(c) Kiểm $\Pi T_\pi(\Phi w_{\mathrm{TD}})=\Phi w_{\mathrm{TD}}$."
- **Số đếm:** đo 48; trần 80. Không nhãn "Câu hỏi:" (cổng NT; quyết định điều phối 2). Câu chữ theo bản chấm mạch 3 §6. Lời giải ở ghi chú.
- **Ghi chú diễn giả:** Gộp trạng thái cho cùng một giá trị ước lượng ở Mát và Nóng. Câu (a) dùng bảng đóng góp của trang điểm cố định với đặc trưng bằng 1 ở cả hai trạng thái. Câu (b) cho thấy với đặc trưng này hai điểm dừng gần nhau đến mức nào. Câu (c) kiểm mệnh đề về toán tử Bellman chiếu trên một đường khác. Gợi ý: phần thưởng trung bình cân theo $\mu$ bằng 0. (≈ 90 âm tiết)
- **Lý do:** NT-RL-14 bước 10. **Mục tiêu:** 4. **Liên kết:** ← câu hỏi; → mạch 4.
- **Quyết định:** sửa (trang cũ dùng chuỗi năm trạng thái; vòng 1: bỏ nhãn "Câu hỏi:", câu đủ, câu (a) bằng lời).

Thời lượng mạch 3: 26 phút (mục tiêu TD và bán gradient 7, listing và chạy tay 6, điểm cố định và Bellman chiếu 6, hội tụ và chứng minh 4, so sánh, câu hỏi, bài tập 3).

### Mạch 4. Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính

`#/4`, `data-mach="chinh" data-bai-toan="2"`, `L07-4-00`–`L07-4-11`, 12 trang, 22 phút; ghi chú §4.1–§4.3, Định nghĩa 07.2, §1.3, Tình huống 07.2.

**Dòng dẫn (cho người viết, không lên trang).** Từ "hai thuật toán trước chỉ đánh giá một chính sách cố định", đặt bài toán điều khiển, dựng đặc trưng cặp, thấy lớp chính sách tham lam đạt được chỉ gồm $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$ và chọn đều, rồi chạy Sarsa bán gradient vòng đủ tới điểm dừng nhất quán với $\pi_{\mathrm{ch}}$.

**Câu chuyện.** Không biết mô hình thì $\hat v$ chưa chọn được hành động, nên điều khiển dùng $\hat q(s,a,w)=w^\top x(s,a)$. Đặc trưng cặp $e_a\otimes x(s)$ đặt $x(s)$ vào khối của hành động; với chỉ thị của cặp, nó là bảng $Q$ của Bài 06. Với mức nóng, mỗi cột của bảng $\hat q$ dùng chung một tham số, nên chính sách tham lam chỉ là $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$ hay chọn đều khi đồng hạng, và $\pi_1$ tối ưu không đạt được bằng thuật toán nào. Sarsa bán gradient đặt mục tiêu Sarsa lên $\hat q$ và cập nhật khối của hành động vừa thực hiện, nên cả cột giá trị đổi; trên hai lượt, $w$ về $(\tfrac3{32};-5)$, tham lam $\pi_{\mathrm{ch}}$. Nếu Sarsa có điểm dừng với $\varepsilon=\tfrac12$ cố định, điểm ấy phải nhất quán: giả sử tham lam $\pi_{\mathrm{ch}}$, giải điểm cố định TD trên cặp được $(\tfrac{743}{729};-\tfrac{215}{243})$, tham lam lại là $\pi_{\mathrm{ch}}$. Nhất quán chưa kéo theo hội tụ; giá trị học được là của chính sách còn thăm dò.

**Thứ tự trên deck.** tiêu đề mạch → bài toán điều khiển → đặc trưng cặp → ứng dụng → lớp chính sách tham lam → ý tưởng → listing → chạy tay → cài đặt → điểm dừng và bảo đảm → câu hỏi → bài tập. Bước 1–4 của bài toán 2 ở đầu mạch 4, như deck 04 (`L04-4-01`–`L04-4-03`).

**Cụm khái niệm (NT-RL-19).** "Đặc trưng của cặp" (tầng gọn): nhu cầu `L07-4-01` → định nghĩa và ví dụ số `L07-4-02` (hình bảng $2\times2$ với $w=(1;-1)$, khác số của bảng chạy tay) → phi ví dụ `L07-4-02` ($x(s,a)=x(s)$: vi phạm "khối khác bằng 0", vì hai hành động luôn cùng giá trị, không so được) → trường hợp riêng: chỉ thị cặp là bảng $Q$ (`L07-4-02`) → liên hệ thực tế `L07-4-03`. Giới hạn của lớp tham lam ở `L07-4-04` ($\pi_1$ đổi thứ tự hai hành động giữa hai trạng thái) là dòng giới hạn, không phải phi ví dụ của đặc trưng cặp (vòng 1, cổng NT). Từ ví dụ sang công thức: hai khối $w_{\mathrm{ch}}$, $w_{\mathrm{nh}}$ của hình là hai thành phần trong hiệu $x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ ở `L07-4-04`; vòng kiểm tra bốn khối của `L07-4-09` dùng lại ở `L07-5-04`.

#### `L07-4-00` Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính (điểm vào mạch 4)
- **Dữ liệu:** `section.strand-title`, `id="mach-4"`, `data-buoc="tieu-de-mach"`. Mã dàn ý D00.
- **Mặt trang:**
  - h2: `span.strand-number` "4." + "Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính"
  - `p.strand-keys strand-keys-list`, bốn `span.key`:
    - "giá trị hành động chọn được hành động không cần mô hình"
    - "đặc trưng giới hạn các chính sách tham lam"
    - "Sarsa dạng bảng là trường hợp riêng với chỉ thị cặp"
    - "điểm dừng phải nhất quán với chính sách"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: Monte Carlo gradient và TD(0) bán gradient dự đoán giá trị của một chính sách cố định. Việc của mạch: đặt bài toán điều khiển, dựng giá trị hành động tuyến tính trên đặc trưng của cặp, xem đặc trưng giới hạn chính sách nào, và chạy Sarsa bán gradient. Với đặc trưng chỉ thị của cặp, Sarsa bán gradient là Sarsa dạng bảng của Bài 06. Đầu ra: tham số sau hai lượt, điểm dừng nhất quán với $\varepsilon$ cố định, và giới hạn: đó là giá trị của chính sách còn thăm dò. (≈ 120 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 1, 3, 4. **Liên kết:** ← mạch 3; → bài toán điều khiển.
- **Quyết định:** sửa `D00` của dàn ý (vòng 1: bốn khóa ngắn theo bản chấm mạch 4 §4.1).

#### `L07-4-01` Bài toán điều khiển với xấp xỉ hàm
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="2"`. Mã dàn ý D01 (Định nghĩa 07.2).
- **Mặt trang:**
  - câu nối: "Không biết mô hình, $\tD{\hat v}$ chưa chọn được hành động."
  - hình: `v-vs-q-deck.svg` (rộng 640 px, H17; hai nhánh từ "Mát": trên, một ô "$\hat v$", hai mũi tên "chậm", "nhanh" tới trạng thái kế, xác suất che, nhãn "cần mô hình"; dưới, hai ô "$\hat q$ chậm", "$\hat q$ nhanh" với dấu so sánh, nhãn "so trực tiếp")
  - hộp "**Định nghĩa.**" (Định nghĩa 07.2):
    - "**Đầu vào:** các lượt tác tử tự sinh, đặc trưng cặp $x(s,a)$."
    - "**Đầu ra:** $w$ để chính sách tham lam theo $\tD{\hat q}$ có giá trị cao."
  - hiển thị: $$\tD{\hat q(s,a,w)}=w^\top x(s,a),\qquad \nabla_w\tD{\hat q(s,a,w)}=x(s,a)$$
- **Số đếm:** đo 38; trần 40 (trang có hình). Ký hiệu $p$ bỏ khỏi câu nối; hình chở lý do "cần mô hình" (bản chấm mạch 4 §4.1, §6). Giả thiết "như bài toán dự đoán, trừ chính sách do tác tử đặt" ở ghi chú diễn giả. Chính sách ε-tham lam được nhắc ở `L07-4-06`.
- **Ghi chú diễn giả:** Bài 06 chọn hành động theo bảng $Q$, vì chọn theo bảng $V$ cần xác suất chuyển để tính giá trị của từng hành động. Lý do đó còn nguyên với hàm có tham số: nhánh trên của hình phải biết xác suất của các mũi tên, nhánh dưới chỉ cần so hai ô. Bài toán điều khiển giữ giả thiết của bài toán dự đoán, trừ chính sách: tác tử tự đặt chính sách và có thể đổi nó giữa các bước. Đặc trưng giờ là của cặp trạng thái và hành động, bằng 0 khi trạng thái kết thúc. (≈ 130 âm tiết)
- **Lý do:** NT-RL-14 bước 1 cho bài toán 2; NT30. **Mục tiêu:** khung. **Liên kết:** ← mạch 3; → đặc trưng cặp trên xe đua.
- **Quyết định:** thêm (bản cũ mở mạch Sarsa bằng thuật toán; vòng 1: hình hai nhánh, câu nối không dùng $p$).

#### `L07-4-02` Đặc trưng của cặp (state–action features) trên xe đua
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="2"`. Mã dàn ý D02.
- **Mặt trang:**
  - "**Định nghĩa.** $x(s,a)=e_a\otimes x(s)$: khối của $a$ chứa $x(s)$, khối khác bằng 0."
  - hình: `pair-features-example-deck.svg` (rộng 720 px, H5; đầu cột "$e_{\mathrm{ch}}=(1;0)$", "$e_{\mathrm{nh}}=(0;1)$"; cạnh ô Nóng, nhanh ô gạch "$(1;2)$", thành phần 1 khoanh đỏ; tiêu đề cột "chậm: $w_{\mathrm{ch}}=1$", "nhanh: $w_{\mathrm{nh}}=-1$"; hàng "Mát": vector $(1;0)$, $(0;1)$, giá trị $1$, $-1$; hàng "Nóng": $(2;0)$, $(0;2)$, giá trị $2$, $-2$; thành phần hoạt động viền đậm, thành phần 0 nền nhạt; đường dọc mỗi cột ghi "chung tham số")
  - "Nóng, nhanh: $(0;2)$, không phải $(1;2)$."
  - "Bảng $\tD Q$ là trường hợp riêng với chỉ thị của cặp."
- **Số đếm:** đo 29; trần 40 (trang có hình). $w=(1;-1)$ khác $w=(\tfrac58;-5)$ của bảng chạy tay, để hình không in trước kết quả `L07-4-07` (quyết định điều phối 10); số kiểm bằng `sb-sua/so_mach4.py`. Câu định nghĩa nói thao tác đặt vào khối (bản chấm mạch 4 §4.2); $e_a$ là vector đơn vị của $a$ (ghi chú diễn giả). Phi ví dụ đúng đối tượng (cổng NT; bản chấm mạch 4 §4.2), câu hệ quả đủ nghĩa.
- **Ghi chú diễn giả:** Đặc trưng cặp xếp theo khối hành động; $e_a$ là vector đơn vị của hành động $a$: khối của hành động được chọn bằng đặc trưng trạng thái, khối kia bằng 0. Trên xe đua có hai hành động, nên $w$ có hai thành phần, $w_{\mathrm{ch}}$ cho chậm và $w_{\mathrm{nh}}$ cho nhanh. Ở Mát giá trị của mỗi hành động bằng tham số của nó, ở Nóng gấp đôi; mỗi cột dùng chung một tham số. Nếu dùng thẳng $x(s)$ cho mọi hành động, hai hành động luôn cùng giá trị và không chọn được. Với đặc trưng chỉ thị của cặp, mỗi cặp có một tham số riêng, nên Sarsa và Q-learning bán gradient thành Sarsa và Q-learning dạng bảng của Bài 06 (Hệ quả 07.22). (≈ 165 âm tiết)
- **Lý do:** NT-RL-14 bước 2 cho bài toán 2 (ví dụ chung); yêu cầu tác giả ("trường hợp riêng"); Định nghĩa 07.21, Ví dụ 07.13, Hệ quả 07.22. **Mục tiêu:** 1. **Liên kết:** ← bài toán; → ứng dụng.
- **Quyết định:** sửa (trang cũ "Đặc trưng cặp, bốn khối" dùng chuỗi năm trạng thái; vòng 1: $w$ khác, phi ví dụ đúng đối tượng, hình khối).

#### `L07-4-03` Ứng dụng: điều khiển với giá trị hành động tuyến tính
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="2"`. Không có mã dàn ý (trang mới).
- **Mặt trang:**
  - bảng `Hệ thống | Thuật toán | Hành động`:

    | Hệ thống | Thuật toán | Hành động |
    |---|---|---|
    | bộ điều khiển bộ nhớ | Sarsa | chọn lệnh |
    | Flappy Bird | Sarsa, Q-learning | vỗ cánh hay không |
  - hình: `flappy-bars-deck.svg` (rộng 640 px, H18; ba thanh ngang cùng gốc 0, nhãn "Sarsa 38,04", "luật tay 34,30", "Q-learning 28,86"; trục "số ống trung bình"; chú thích "100 lượt kiểm tra", "một lần huấn luyện")
- **Số đếm:** đo 22; trần 40 (trang có hình). Cột "Hành động" thay cột đặc trưng kỹ thuật; "bộ điều khiển bộ nhớ" thay "DRAM" (bản chấm mạch 4 §4.3). Thanh ngang thay dòng số (NT30); chú thích "một lần chạy" tránh đọc thành xếp hạng hai thuật toán. Ô bảng ≤ 6 âm tiết (`CELL6`). Câu nối cũ bỏ: tiêu đề đã nói.
- **Ghi chú diễn giả:** Nguồn: İpek và cộng sự (2008) dùng Sarsa chọn lệnh cho bộ điều khiển bộ nhớ truy cập ngẫu nhiên động (DRAM), giá trị hành động tuyến tính trên mã hóa ô xếp 32 lưới (Sutton và Barto 2018, §16.4, tr. 434). Notebook Flappy Bird của bài, Tình huống 07.2: mười hai biến liên tục, hai hành động, mã hóa bốn khối 771 chiều, 4 000 lượt. Trên 100 lượt kiểm tra của một lần chạy, Sarsa qua trung bình 38,04 ống, luật viết tay 34,30, Q-learning 28,86, chính sách ngẫu nhiên 0,03; muốn so hai thuật toán phải dùng nhiều hạt giống. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 3 cho bài toán 2 (năm và "Nguồn" ở ghi chú diễn giả theo `order_check.py`). **Mục tiêu:** khung. **Liên kết:** ← đặc trưng cặp; → đặc trưng giới hạn chính sách.
- **Quyết định:** thêm (mục 7, lệch 8; vòng 1: cột hành động, thanh số ống).

#### `L07-4-04` Đặc trưng quyết định chính sách tham lam
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="2"`. Mã dàn ý D03.
- **Mặt trang:**
  - hiển thị: $$\tD{\hat q(s,\mathrm{nh},w)}-\tD{\hat q(s,\mathrm{ch},w)}=x(s)\,\bigl(w_{\mathrm{nh}}-w_{\mathrm{ch}}\bigr)$$
  - hình: `greedy-classes-deck.svg` (rộng 720 px, H19; bảng ba hàng "$w_{\mathrm{ch}}>w_{\mathrm{nh}}$", "$w_{\mathrm{nh}}>w_{\mathrm{ch}}$", "bằng nhau"; hai cột "Mát", "Nóng" ghi "chậm", "nhanh", "chọn đều"; đầu hàng ghi "$\pi_{\mathrm{ch}}$", "$\pi_{\mathrm{nh}}$", "$\pi_{\mathrm{deu}}$"; hàng đối chiếu cuối "$\pi_1$ tối ưu": "nhanh", "chậm", ô đảo thứ tự tô; dưới hình, ví dụ $w=(1;-1)$: "−2", "−4", cùng dấu)
  - "Mức nóng dương giữ nguyên thứ tự hai hành động. Khi đồng hạng, chính sách chọn đều."
  - "$\pi_1$ tối ưu nằm ngoài lớp này."
- **Số đếm:** đo 24; trần 40 (trang có hình). Trường hợp đồng hạng (cổng NT; bản chấm toàn bài §4; bản chấm mạch 4 §4.4); câu theo bản chấm toàn bài. Câu nối cũ bỏ; "Mỗi cột dùng chung một tham số" ở hình `L07-4-02` và ghi chú diễn giả. $\pi_1$ là dòng giới hạn. Hai hiệu $-2$, $-4$ dùng $w$ của `L07-4-02` (`sb-sua/so_mach4.py`). Giá trị $v_{\pi_1}=(\tfrac72;\tfrac52)$, $v_{\pi_{\mathrm{ch}}}=(2;2)$ ở ghi chú diễn giả.
- **Ghi chú diễn giả:** Mỗi cột dùng chung một tham số. Hiệu giá trị của hai hành động là mức nóng nhân hiệu hai tham số. Mức nóng dương ở cả Mát và Nóng, nên hiệu cùng dấu ở hai trạng thái: với $w$ của trang trước, hiệu là âm 2 ở Mát và âm 4 ở Nóng, độ lớn đổi nhưng dấu giữ nguyên. Tham lam lái chậm ở cả hai, hay nhanh ở cả hai, hay đồng hạng thì chọn đều. Chính sách $\pi_1$ lái nhanh ở Mát và chậm ở Nóng là chính sách tối ưu, giá trị 7 phần 2 và 5 phần 2; nó cần thứ tự hai hành động đảo giữa hai trạng thái, điều mà mức nóng không cho. Giới hạn thuộc về đặc trưng, không phụ thuộc thuật toán; $\pi_{\mathrm{ch}}$ có giá trị 2 ở cả hai trạng thái. (≈ 175 âm tiết)
- **Lý do:** NT-RL-14 bước 4 cho bài toán 2; NT30 (bảng ba trường hợp); Ví dụ 07.13. **Mục tiêu:** 1. **Liên kết:** ← ứng dụng; → học $w$ bằng Sarsa.
- **Quyết định:** thêm (vòng 1: trường hợp đồng hạng, hình ba hàng và hàng $\pi_1$).

#### `L07-4-05` Ý tưởng: mục tiêu Sarsa trên giá trị có tham số
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="2"`, `data-thuat-toan="sarsa-ban-gradient"`. Mã dàn ý D04.
- **Mặt trang:**
  - câu nối: "Như Sarsa của Bài 06, nhưng ghi vào $w$ dùng chung."
  - hiển thị: $$\tC{Y_t}=\tA{R_{t+1}}+\tB\gamma\,\underbrace{\tD{\hat q(S_{t+1},A_{t+1},w)}}_{(1)},\qquad w\leftarrow w+\alpha\,\underbrace{\bigl[\tC{Y_t}-\tD{\hat q(S_t,A_t,w)}\bigr]}_{(2)\ \delta_t}\,x(S_t,A_t)$$
  - chú giải: "(1) cặp kế đã chọn; (2) sai số TD, mục tiêu giữ cố định."
  - hiển thị (thay số, lượt 1, $(\mathrm M,\mathrm{nh},\tA2,\mathrm N,\mathrm{ch})$): $$\tC{Y_0}=\tA2+\tB{\tfrac12}\cdot0=2,\qquad w=(0;0)+\tfrac14\,(2-0)\,(0;1)=\bigl(0;\tfrac12\bigr)$$
  - hình: `pair-update-deck.svg` (rộng 560 px, H5b; bảng $2\times2$ của `L07-4-02`, mỗi ô "trước → sau": Mát, nhanh "0 → 1/2" viền đậm; Nóng, nhanh "0 → 1"; hai ô chậm "0"; mũi tên dọc cột nhanh "chung tham số")
  - "**Trực quan.** Khối của hành động vừa thực hiện đổi, nên cả cột đổi."
- **Số đếm:** đo 39; trần 40 (trang có hình). Hai công thức hiển thị; phép trừ tạo sai số hiện trong thay số (bản chấm mạch 4 §4.5). Hình thay câu "giá trị ở Nóng, nhanh thành 1 theo" (NT30). "Trực quan." nói rõ hành động vừa thực hiện, khác hành động kế đã chọn (bản chấm mạch 4 §6).
- **Ghi chú diễn giả:** Mục tiêu Sarsa của Bài 06 với giá trị có tham số thay cho bảng: phần thưởng một bước cộng gamma nhân giá trị của cặp kế tiếp, với hành động kế tiếp do chính sách ε-tham lam chọn. Sai số TD là mục tiêu trừ giá trị của cặp hiện tại; khi lấy gradient, mục tiêu được giữ cố định như mạch 3, và cập nhật đi theo đặc trưng của cặp hiện tại. Chuyển đầu của lượt 1 là lái nhanh ở Mát, sang Nóng, rồi chọn chậm. Mục tiêu là 2, giá trị hiện tại là 0, sai số là 2, và chỉ $w_{\mathrm{nh}}$ đổi thành một phần hai. Giá trị ở Nóng, nhanh thành 1 dù tác tử chưa lái nhanh ở Nóng: cùng một tham số. (≈ 160 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (một cập nhật tính tay, câu "như … nhưng …"); NT31; NT30; Ví dụ 07.14. **Mục tiêu:** 3. **Liên kết:** ← lớp tham lam; → listing.
- **Quyết định:** sửa (trang cũ gộp ý tưởng và thuật toán; vòng 1: sai số trong công thức, phép trừ hiện ra, hình trước–sau).

#### `L07-4-06` Thuật toán Sarsa bán gradient (SARSA-BÁN-GRADIENT)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="2"`, `data-thuat-toan="sarsa-ban-gradient"`, `data-vai="chinh"`. Mã dàn ý D05.
- **Mặt trang:**
  - câu nối: "Với chỉ thị cặp, cập nhật chỉ đổi một ô như Sarsa dạng bảng."
  - "**Đầu vào:** $K$ lượt, tối đa $L$ bước, $\alpha_k$, $\varepsilon_k$. **Đầu ra:** $w$."
  - listing hai cột (`span.line-changed` ở dòng 2.4, 2.5 và `MỤC-TIÊU-SARSA`; mũi tên `algo-link` từ $A_{t+1}$ ở dòng 2.3 tới chú thích dòng 2.6, hai chỗ $A_{t+1}$ gạch chân):
    - trái:
      ```
      SARSA-BÁN-GRADIENT(γ, K, L, (α_k), (ε_k))
      1   w ← 0
      2   với k = 1, …, K:
      2.1 →  quan sát S_0; A_0 ← CHỌN-ε-THAM-LAM(q̂(S_0, ·, w), ε_k); t ← 0
      2.2 →  thực hiện A_t, quan sát R_{t+1}, S_{t+1}
      2.3 →  nếu S_{t+1} kết thúc: A_{t+1} ← rỗng
      →     ngược lại: A_{t+1} ← CHỌN-ε-THAM-LAM(q̂(S_{t+1}, ·, w), ε_k)
      2.4 →  Y_t ← MỤC-TIÊU-SARSA(R_{t+1}, S_{t+1}, A_{t+1}, w, γ)      [đổi]
      2.5 →  w ← CẬP-NHẬT-GRADIENT(w, x(S_t, A_t), Y_t, α_k)              [đổi]
      2.6 →  nếu S_{t+1} kết thúc hay t + 1 = L: sang lượt mới
      →     ngược lại: t ← t + 1, về dòng 2.2   ▷ dùng lại A_{t+1} đã chọn
      3   trả w
      ```
    - phải:
      ```
      MỤC-TIÊU-SARSA(r, s′, a′, w, γ)                               [đổi]
      1  nếu s′ kết thúc: trả r
      2  trả r + γ q̂(s′, a′, w)

      CẬP-NHẬT-GRADIENT(w, x, Y, α)   ▷ như MC-GRADIENT
      1  e ← Y − wᵀx   ▷ e là δ_t
      2  trả w + α e x
      ```
  - "**Nhắc lại:** CHỌN-ε-THAM-LAM chọn đều với xác suất $\varepsilon$, còn lại tham lam."
- **Số đếm:** đo 40 (ngoài khối mã); trần 40. Cột trái 13 dòng, cột phải 6 dòng (≤ 14). Listing theo Thuật toán 07.23; $A_{t+1}$ rỗng khi kết thúc và chú thích "e là δ_t" theo bản chấm mạch 4 §4.6. Chi phí $O(dm)$ chuyển sang `L07-4-08`. `CHỌN-ε-THAM-LAM` là hàm con của Thuật toán 06.9, không chép lại.
- **Ghi chú diễn giả:** Thân chính giữ thứ tự của Sarsa dạng bảng: hành động kế tiếp được chọn trước khi cập nhật và được thực hiện đúng ở bước sau, kể cả khi cập nhật vừa đổi thứ tự hai hành động. Hai chỗ đổi: mục tiêu đọc giá trị có tham số thay cho bảng, và thủ tục cập nhật ghi vào vector $w$ thay cho một ô. $K$ là số lượt, $L$ là số bước tối đa mỗi lượt; lịch bước học và lịch thăm dò là đầu vào, cố định hay giảm dần. Khi trạng thái kế kết thúc, không có hành động kế, và mục tiêu chỉ là phần thưởng. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (thuật toán chính của bài toán 2, listing tách thủ tục con). **Mục tiêu:** 3. **Liên kết:** ← ý tưởng; → chạy tay.
- **Quyết định:** sửa (trang cũ có listing một khối; vòng 1: đầu vào, $A_{t+1}$ rỗng, mũi tên "dùng lại").

#### `L07-4-07` Chạy tay Sarsa bán gradient trên hai lượt
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="2"`, `data-thuat-toan="sarsa-ban-gradient"`. Mã dàn ý D06.
- **Mặt trang:**
  - câu nối: "Hai lượt đã ghi đều có thể xảy ra khi thăm dò."
  - "$\alpha=\tfrac14$, $\varepsilon=\tfrac12$, $w=(0;0)$."
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment` (hiện dần 1–7):

    | Lượt | $t$ | $(S_t,A_t,R_{t+1},S_{t+1},A_{t+1})$ | $\tC{Y_t}$ | $\delta_t$ | $w$ mới |
    |---:|---:|---|---|---:|---|
    | 1 | 0 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N,\mathrm{ch})$ | $2+\tfrac12\cdot0=2$ | $2$ | $(0;\tfrac12)$ |
    | 1 | 1 | $(\mathrm N,\mathrm{ch},\tA1,\mathrm M,\mathrm{nh})$ | $1+\tfrac12\cdot\tfrac12=\tfrac54$ | $\tfrac54$ | $\bigl(\underbrace{\tfrac14\cdot\tfrac54\cdot2}_{5/8};\tfrac12\bigr)$ |
    | 1 | 2 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N,\mathrm{nh})$ | $2+\tfrac12\cdot\underbrace{1}_{\mathrm{nh}}=\tfrac52$, $\ \hat q(\mathrm N,\mathrm{ch})=\tfrac54$ | $2$ | $(\tfrac58;1)$ |
    | 1 | 3 | $(\mathrm N,\mathrm{nh},\tA{-10},\mathrm Q,\cdot)$ | $-10$ | $-10-2=-12$ | $(\tfrac58;-5)$ |
    | 2 | 0 | $(\mathrm M,\mathrm{ch},\tA1,\mathrm M,\mathrm{nh})$ | $1+\tfrac12\cdot(-5)=-\tfrac32$ | $-\tfrac{17}8$ | $(\tfrac3{32};-5)$ |
    | 2 | 1 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N,\mathrm{nh})$ | $2+\tfrac12\cdot(-10)=-3$ | $2$ | $(\tfrac3{32};-\tfrac92)$ |
    | 2 | 2 | $(\mathrm N,\mathrm{nh},\tA{-10},\mathrm Q,\cdot)$ | $-10$ | $-1$ | $(\tfrac3{32};-5)$ |
  - (hiện dần 2) "Nhanh ở Mát đã chọn trước cập nhật, nên vẫn được thực hiện."
  - (hiện dần 8) "Sau hai lượt $w=(\tfrac3{32};-5)$, tham lam là $\pi_{\mathrm{ch}}$."
- **Số đếm:** đo 38; trần 40. Câu nối theo bản chấm mạch 4 §4.7; dữ kiện $\alpha$, $\varepsilon$, $w$ một dòng riêng. Ô hàng $t=1$ ghi phép tính, ô hàng $t=3$ ghi $-10-2$ (bản chấm mạch 4 §4.7). Lớp 2 gắn vào hàng $t=1$: sau cập nhật, chậm ở Mát ($\tfrac58$) lớn hơn nhanh ($\tfrac12$), nhưng hành động đã chọn vẫn là nhanh (dòng 2.3 của listing). Ô đổi của $w$ tô `td.trace-cell-changed`.
- **Ghi chú diễn giả:** Mỗi hàng chạy các dòng 2.2 đến 2.5 một lần, với hành động đã ghi trong lượt; với $\varepsilon$ một phần hai, mỗi hành động có xác suất ít nhất một phần tư, nên chính sách ε-tham lam sinh được cả hai lượt. Hàng hai: ở Nóng, chậm; giá trị kế là Mát, nhanh, bằng một phần hai; chỉ $w_{\mathrm{ch}}$ đổi, tăng một phần tư nhân 5 phần 4 nhân 2. Sau hàng này chậm ở Mát đã hơn nhanh, nhưng nhanh đã được chọn ở dòng 2.3 nên vẫn được thực hiện. Hàng ba: ở Nóng chậm có giá trị 5 phần 4, nhanh có 1, nhưng mục tiêu dùng 1 vì nhanh đã được chọn; mạch 5 đổi đúng chỗ này. Hàng bốn: sai số âm 10 trừ 2. Đầu lượt 2 giữ $w$ của cuối lượt 1. (≈ 175 âm tiết)
- **Lý do:** NT23; NT-RL-14 bước 6. **Mục tiêu:** 3. **Liên kết:** ← listing; → cài đặt.
- **Quyết định:** sửa (trang cũ chạy tay trên chuỗi năm trạng thái; vòng 1: câu nối, phép tính trong ô, lớp "chọn trước").

#### `L07-4-08` Cài đặt Sarsa bán gradient
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-bai-toan="2"`, `data-thuat-toan="sarsa-ban-gradient"`. Mã dàn ý D07.
- **Mặt trang:**
  - danh sách (bốn mục):
    - "Mỗi chuyển tính $m$ giá trị hành động: $O(dm)$."
    - "Ước lượng kế còn sai có thể gây chệch."
    - "Phương sai đến từ một chuyển và hành động kế."
    - "Đặc trưng lớn thì bước học nhỏ; phần sai số được sửa:"
  - hiển thị: $$\alpha\,x(\mathrm M)^2=\tfrac14,\qquad \alpha\,x(\mathrm N)^2=1$$
- **Số đếm:** đo 40; trần 40. Không đoạn mã (NT-RL-14 bước 7). Câu đủ, không dòng mở "Khi viết thành chương trình" (bản chấm mạch 4 §4.8, §6). $w_a$ không lên mặt trang (cổng NT). Chi phí chuyển từ `L07-4-06`; $m$ là số hành động (ghi chú diễn giả). Khối hiển thị dùng phương án thứ hai của bản chấm mạch 4 §4.8.
- **Ghi chú diễn giả:** Chọn hành động cần giá trị của cả $m$ hành động ở trạng thái kế, mỗi giá trị một tích vô hướng, nên mỗi chuyển tốn $O(dm)$ phép tính. Hàm của ghi chú: x_sa dựng đặc trưng cặp, q_values trả giá trị của mọi hành động, epsilon_greedy_action là CHỌN-ε-THAM-LAM của Bài 06, sarsa_target và sarsa_semi_gradient. Với bước một phần tư, cập nhật ở Mát dời giá trị một phần tư sai số, ở Nóng dời cả sai số: đó là lý do $w_{\mathrm{nh}}$ về âm 5 ở cuối mỗi lượt. Chuẩn của đặc trưng cặp bằng chuẩn của đặc trưng trạng thái, nên quy tắc chia bước học cho kỳ vọng bình phương chuẩn đặc trưng dùng lại được. Khi môi trường phát lại hai lượt, hàm trả đúng $(\tfrac3{32};-5)$. (≈ 170 âm tiết)
- **Lý do:** NT-RL-14 bước 7; Nhận xét 07.24. **Mục tiêu:** 3. **Liên kết:** ← chạy tay; → điểm dừng.
- **Quyết định:** thêm (bản cũ không có trang cài đặt cho Sarsa; vòng 1: câu đủ, chi phí, tác động của bước học ở hai trạng thái).

#### `L07-4-09` Hội tụ: điểm dừng của Sarsa bán gradient
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="2"`, `data-thuat-toan="sarsa-ban-gradient"`. Mã dàn ý D08 (Ví dụ 07.16, Nhận xét 07.25).
- **Mặt trang:**
  - "Khi chính sách cố định, Sarsa là TD(0) trên chuỗi cặp:"
  - hiển thị: $$\mathbb E_\mu\bigl[\delta_t\,x(S_t,A_t)\bigr]=\mathbf c-\mathbf Aw=0$$
  - hình: `sarsa-consistency-deck.svg` (rộng 900 px, H20; hai hàng, mỗi hàng bốn khối nối mũi tên: hàng 1 "giả sử $\pi_{\mathrm{ch}}$" → "hành vi ε = 1/2, chậm 3/4" → $(1{,}019;-0{,}885)$ → "so hai hệ số" → mũi tên vòng về khối đầu, nhãn "nhất quán"; hàng 2 "hành vi chọn đều" → "mỗi hành động 1/2" → $(\tfrac{67}{245};-\tfrac{571}{245})$ → "cho $\pi_{\mathrm{ch}}$", mũi tên vòng đứt, nhãn "không nhất quán")
  - "**Bảo đảm:** $\pi$ cố định: như TD(0). $\pi$ theo $w$: có thể dao động."
  - "Nhất quán chưa kéo theo hội tụ."
- **Số đếm:** đo 32; trần 40 (trang "Hội tụ:"; không đổi tiêu đề thành "So sánh" để lấy trần 80, vì quyết định điều phối không đổi trần). Hình thay bảng bốn cột (bản chấm toàn bài §3, bản chấm mạch 4 §4.9); hàng 2 gọi là "hành vi chọn đều" (quyết định điều phối 9); "quanh" không lên mặt trang (cổng NT). "Nhất quán" được hình định nghĩa: tham lam theo điểm cố định TD cho lại chính sách đã giả sử. Câu đầu theo bản chấm toàn bài §4. Hàng $\pi_{\mathrm{nh}}$ không in: câu hỏi `L07-4-10` (NT33). Nhãn hình ≤ 5 âm tiết. Nhận xét chệch–phương sai ở ghi chú diễn giả vì trần.
- **Ghi chú diễn giả:** Với $\varepsilon$ cố định, khi $w$ thôi đổi thì chính sách hành vi là chính sách ε-tham lam theo một chính sách tham lam, và $w$ phải là điểm cố định TD trên cặp, nghiệm của $\mathbf Aw=\mathbf c$ với phân bố ghé cặp của chính sách đó, như mạch 3. Giả sử tham lam là luôn chậm: hành vi chọn chậm với xác suất ba phần tư; giải hệ hai ẩn được 743 phần 729 và âm 215 phần 243, khoảng 1,019 và âm 0,885; tham lam lại là luôn chậm, nên điểm này nhất quán. Hành vi chọn đều cho điểm cố định mà tham lam là luôn chậm, khác chọn đều. Bảo đảm: Sutton và Barto trang 244 cho chính sách cố định; Gordon 1996 và 2001 cho dao động khi chính sách đổi theo $w$; giữ $\varepsilon$ cố định không làm chính sách cố định. Tìm được điểm nhất quán không chứng minh dãy tham số tới đó. Mục tiêu một bước có thể chệch khi giá trị kế còn sai, nhưng chỉ lấy mẫu một chuyển. (≈ 205 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (điểm dừng, điều kiện, nguồn của bảo đảm ở ghi chú diễn giả); NT30. **Mục tiêu:** 4. **Liên kết:** ← cài đặt; → câu hỏi.
- **Quyết định:** thêm (bản cũ không có điểm dừng của Sarsa; vòng 1: vòng kiểm tra bốn khối, hàng "hành vi chọn đều", nhất quán khác hội tụ, bảo đảm tách hai trường hợp).

#### `L07-4-10` Câu hỏi: điểm cố định khi giả sử lái nhanh
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="2"`, `data-thuat-toan="sarsa-ban-gradient"`. Mã dàn ý D09.
- **Mặt trang:**
  - "**Câu hỏi:** Xe đua, $\varepsilon=\tfrac12$. Giả sử tham lam $\pi_{\mathrm{nh}}$, điểm cố định TD là $(-0{,}323;-3{,}082)$. Có nhất quán không?"
  - `ol type="A"`: "có" · "không" · "tùy $\alpha$"
  - (hiện dần 1) "**Lời giải:** B: $-0{,}323>-3{,}082$, tham lam là $\pi_{\mathrm{ch}}$."
- **Số đếm:** đo 32; trần 40. Ngữ cảnh đủ: xe đua, đặc trưng cặp, $\varepsilon$ cố định (cổng NT); "nhất quán" thay "dừng ở đó" (bản chấm mạch 4 §4.10). Phương án A: hiểu nhầm "điểm cố định TD trên cặp là điểm dừng"; C: "bước học quyết định điểm dừng". Số chính xác $(-\tfrac{1283}{3971};-\tfrac{12239}{3971})$ (`sb-sua/so_mach4.py`).
- **Ghi chú diễn giả:** Một phút chọn. Điểm cố định khi giả sử luôn nhanh có $w_{\mathrm{ch}}$ khoảng âm 0,323, lớn hơn $w_{\mathrm{nh}}$ khoảng âm 3,082, nên tham lam theo nó là lái chậm, trái giả thiết. Nếu Sarsa đứng ở đó, chính sách ε-tham lam đổi sang theo luôn chậm, dữ liệu đổi, và điểm cố định đổi theo. Bước học hằng chỉ đổi độ dao động, không đổi nghiệm của hệ. (≈ 105 âm tiết)
- **Lý do:** NT33. **Mục tiêu:** 4. **Liên kết:** ← điểm dừng; → bài tập.
- **Quyết định:** sửa `D09` của dàn ý (câu hỏi mới; mục 7, lệch 9; vòng 1: ngữ cảnh đủ, chữ "nhất quán").

#### `L07-4-11` Bài tập: Monte Carlo cho điều khiển với xấp xỉ hàm
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="2"`. Mã dàn ý D10. Bài tập 07.8 của `exercises.md` (Sutton và Barto, Bài tập 10.1).
- **Mặt trang:**
  - "Trong bài toán xe leo núi (mountain car), xe phải lùi lấy đà để lên đỉnh. Mỗi bước nhận thưởng $-1$; có ba mức ga."
  - danh sách (a)–(c):
    - "(a) Mô tả phương pháp Monte Carlo cho điều khiển với xấp xỉ hàm."
    - "(b) Giải thích vì sao không cần mã giả riêng cho phương pháp đó."
    - "(c) Mô tả hoạt động của phương pháp đó trên xe leo núi."
- **Số đếm:** đo 66; trần 80. Không nhãn "Câu hỏi:" (cổng NT; quyết định điều phối 2); câu mở đủ nghĩa (bản chấm mạch 4 §4.11). Lời giải ở `exercises.md`. Bài tập 07.5 của ghi chú ở bảng bài tập về nhà của mạch 5 (mục 7, lệch 10).
- **Ghi chú diễn giả:** Bài tập theo Sutton và Barto, Bài tập 10.1. Gợi ý: phương pháp Monte Carlo thay mục tiêu Sarsa bằng lợi tức và cập nhật sau khi lượt kết thúc, như Monte Carlo gradient của mạch 2 trên đặc trưng cặp. Câu (b) dùng khung chung: chỉ mục tiêu đổi. Câu (c) cần nghĩ tới việc lượt đầu tiên có thể rất dài khi xe chưa biết lấy đà, và mọi cập nhật phải chờ lượt kết thúc. (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 10. **Mục tiêu:** 3. **Liên kết:** ← câu hỏi; → mạch 5.
- **Quyết định:** thêm (vòng 1: bỏ nhãn "Câu hỏi:", câu mở đủ nghĩa).

Thời lượng mạch 4: 22 phút (bài toán, đặc trưng, ứng dụng, lớp tham lam 6, ý tưởng đến chạy tay 8, cài đặt và điểm dừng 5, câu hỏi và bài tập 3).

### Mạch 5. Q-learning bán gradient và bộ ba bất ổn

`#/5`, `data-mach="cai-tien" data-bai-toan="2"`, `L07-5-00`–`L07-5-11`, 12 trang, 20 phút; ghi chú §5.1–§5.3, Bài tập 07.5, 07.6.

**Dòng dẫn (cho người viết, không lên trang).** Từ "Sarsa với $\varepsilon=\tfrac12$ học $\hat q(\mathrm M,\mathrm{ch})=\tfrac{743}{729}$ của chính sách còn thăm dò", thay mục tiêu Sarsa bằng mục tiêu cực đại, chạy tay trên cùng hai lượt có cột Sarsa, thấy điểm dừng nhất quán trên xe đua nhưng không có bảo đảm hội tụ tổng quát, rồi chuyển sang một bài toán dự đoán nhỏ: TD(0) bán gradient học khác chính sách trên mảnh hai trạng thái nhân $w$ với $\tfrac98$ sau mỗi cập nhật, và gọi tên ba yếu tố gây ra nó.

**Câu chuyện.** Sarsa với $\varepsilon=\tfrac12$ cố định học giá trị của chính sách đang thăm dò. Mục tiêu cực đại của Bài 06, đặt lên $\hat q$, lấy giá trị của hành động tốt nhất ở trạng thái kế; nó khác Sarsa từ $t=2$ của lượt 1 ($\tfrac{21}8$ so với $\tfrac52$) và sau hai lượt cho $w=(\tfrac{51}{64};-5)$, cùng tham lam $\pi_{\mathrm{ch}}$. Trên xe đua, giả sử đích $\pi_{\mathrm{ch}}$ thì điểm cố định TD trên cặp cho lại $\pi_{\mathrm{ch}}$: điểm dừng nhất quán, nhưng Q-learning bán gradient không có bảo đảm hội tụ tổng quát, kể cả với hàm tuyến tính. Ngay cả khi chính sách đích cố định, tham số vẫn có thể phân kỳ: trên mảnh hai trạng thái, với $w_0\ne0$ và chỉ chuyển $s_1\to s_2$ được cập nhật, sai số TD là $(2\gamma-1)w$ và $\lvert w\rvert$ tăng không chặn khi $\gamma>\tfrac12$. Ba yếu tố cùng có mặt ở đó là xấp xỉ hàm, bootstrap và học khác chính sách; đủ ba yếu tố có thể gây phân kỳ, nhưng không buộc phân kỳ, và các phương pháp đối chiếu có bảo đảm hội tụ với giả thiết riêng.

**Thứ tự trên deck.** tiêu đề mạch → ý tưởng (giới hạn của Sarsa, mục tiêu cực đại, một cập nhật tính tay) → listing → chạy tay có cột Sarsa → điểm dừng khi học khác chính sách → phân kỳ khi dự đoán bằng TD(0) khác chính sách → ý tưởng chứng minh → bộ ba bất ổn → so sánh theo ba yếu tố → câu hỏi → bài tổng hợp → lời giải.

**Cụm khái niệm (NT-RL-19).** "Bộ ba bất ổn" (tầng đầy đủ): nhu cầu `L07-5-05` (mảnh hai trạng thái phân kỳ, một hiện tượng chưa có tên) → trực quan `L07-5-06` (chuyển ra khỏi $s_2$ không được cập nhật nên sai số ở $s_2$ không được sửa) → định nghĩa `L07-5-07` (nhãn vòng lấy từ dấu hiệu của mảnh: chung $w$, ước lượng kế, bỏ chuyển từ $s_2$) → ví dụ và phi ví dụ `L07-5-08` (mảnh hai trạng thái: đủ ba; Q-learning dạng bảng thiếu đúng dùng chung tham số; TD(0) bán gradient theo chính sách thiếu đúng học khác chính sách; Monte Carlo gradient thiếu hai yếu tố, là hàng đối chiếu thêm, không phải phi ví dụ một thuộc tính) → kiểm tra `L07-5-09` → liên hệ thực tế `L07-5-08` (Flappy Bird sơ bộ, $\lVert w\rVert$ Q-learning tới $1\,895{,}1$). Từ ví dụ sang định nghĩa: ba thứ của mảnh hai trạng thái (một $w$ cho hai trạng thái, mục tiêu $\gamma\cdot2w$, chuyển ra khỏi $s_2$ bị bỏ) là ba nhãn của hình `L07-5-07`. Phản ví dụ Baird (tầng phụ) chỉ ở ghi chú diễn giả `L07-5-08` và Bài tập 07.15.

#### `L07-5-00` Q-learning bán gradient và bộ ba bất ổn (điểm vào mạch 5)
- **Dữ liệu:** `section.strand-title`, `id="mach-5"`, `data-buoc="tieu-de-mach"`. Mã dàn ý E00.
- **Mặt trang:**
  - h2: `span.strand-number` "5." + "Q-learning bán gradient và bộ ba bất ổn"
  - `p.strand-keys strand-keys-list`, bốn `span.key`:
    - "mục tiêu cực đại học giá trị tham lam từ dữ liệu thăm dò"
    - "điểm dừng nhất quán chưa là hội tụ"
    - "đủ ba yếu tố có thể gây phân kỳ, nhưng không buộc phân kỳ"
    - "mỗi cách tránh bộ ba có giới hạn riêng"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: Sarsa bán gradient và điểm dừng của nó với $\varepsilon$ cố định, giá trị của chính sách đang thăm dò. Việc của mạch: đặt mục tiêu cực đại lên giá trị có tham số, chạy tay, tìm điểm dừng, rồi xem vì sao học khác chính sách có thể làm tham số phân kỳ, ngay cả trong một bài toán dự đoán. Đầu ra: tham số sau hai lượt, hệ số nhân của mảnh hai trạng thái, ba yếu tố của bộ ba bất ổn, và các phương pháp có bảo đảm hội tụ với giả thiết riêng. (≈ 130 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 4, 5. **Liên kết:** ← mạch 4; → mục tiêu cực đại.
- **Quyết định:** sửa `E00` của dàn ý (vòng 1: khóa 3 theo bản chấm toàn bài; khóa 4 theo Nhận xét 07.30 "tránh được bất ổn", không nói "có định lý hội tụ").

#### `L07-5-01` Ý tưởng: mục tiêu cực đại trên giá trị có tham số
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="2"`, `data-thuat-toan="q-learning-ban-gradient"`. Mã dàn ý E01 (Định nghĩa 07.26).
- **Mặt trang:**
  - câu nối: "Nếu dừng với $\varepsilon=\tfrac12$, Sarsa cho $\tD{\hat q(\mathrm M,\mathrm{ch})}=\tfrac{743}{729}$, giá trị của chính sách còn thăm dò."
  - hiển thị: $$\tC{Y_t}=\tA{R_{t+1}}+\tB\gamma\,\underbrace{\max_a\tD{\hat q(S_{t+1},a,w)}}_{(1)},\qquad w\leftarrow w+\alpha\,\delta_t\,x(S_t,A_t)$$
  - chú giải: "(1) giá trị kế theo tham lam."
  - hình: `max-vs-sarsa-deck.svg` (rộng 640 px, H21; nút "Mát, nhanh" → mũi tên "thưởng 2" → nút "Nóng"; từ Nóng hai nhánh "chậm $2\cdot\tfrac58=\tfrac54$" (nét liền, ghi "Q-learning", nối tới "mục tiêu 21/8") và "nhanh $2\cdot\tfrac12=1$" (nét đứt, ghi "Sarsa", nối tới "mục tiêu 5/2"); mũi tên quay về "Mát, nhanh" ghi "cập nhật cặp này"; ghi "$w=(5/8;1/2)$ trước cập nhật")
  - hiển thị (thay số, lượt 1, $t=2$, `aligned`): $$\begin{aligned}\tC{Y_2}&=\tA2+\tB{\tfrac12}\max\bigl(\tfrac54;1\bigr)=\tfrac{21}8,\qquad \delta_2=\tfrac{21}8-\tfrac12=\tfrac{17}8\\ w_{\mathrm{nh}}&\leftarrow\tfrac12+\tfrac14\cdot\tfrac{17}8=\tfrac{33}{32}\end{aligned}$$
  - "**Trực quan.** Mục tiêu lấy hành động tốt nhất."
- **Số đếm:** đo 31; trần 40 (trang có hình). Giới hạn có số của Sarsa trong câu nối (cổng NT: $\tfrac{743}{729}$ từ `L07-4-09`). Hình thay dòng Sarsa của khối thay số và phân biệt ba vai của hành động (bản chấm mạch 5 §3.2; bản chấm toàn bài §3). Sai số $\tfrac{17}8$ có đường tính. Câu trường hợp riêng chuyển sang `L07-5-02`.
- **Ghi chú diễn giả:** Mục tiêu Q-learning của Bài 06 với giá trị có tham số: phần thưởng cộng gamma nhân giá trị lớn nhất ở trạng thái kế, không cần hành động kế tiếp mà hành vi sẽ chọn. Ở $t=2$ của lượt 1, tham số là năm phần tám và một phần hai, nên ở Nóng giá trị chậm là 5 phần 4 và nhanh là 1. Xe vừa lái nhanh ở Mát; Sarsa lấy giá trị của hành động đã chọn ở Nóng, nhanh, được 5 phần 2; mục tiêu cực đại lấy chậm, 5 phần 4, được 21 phần 8. Cặp được sửa vẫn là Mát, nhanh: sai số là 21 phần 8 trừ một phần hai, và chỉ $w_{\mathrm{nh}}$ đổi. Giá trị 743 phần 729 của Sarsa là điểm dừng nhất quán ở mạch 4. (≈ 165 âm tiết)
- **Lý do:** NT-RL-14 bước 9 và 5 của vòng rút gọn (giới hạn có số, một cập nhật tính tay); NT31; NT30. **Mục tiêu:** 4. **Liên kết:** ← mạch 4 (`L07-4-09`); → listing.
- **Quyết định:** sửa `E01` của dàn ý (vòng 1: số trong câu nối, hình hai nhánh, đường tính của sai số, "Trực quan." câu đủ).

#### `L07-5-02` Thuật toán Q-learning bán gradient (Q-LEARNING-BÁN-GRADIENT)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="2"`, `data-thuat-toan="q-learning-ban-gradient"`, `data-vai="cai-tien"`. Mã dàn ý E02 (Thuật toán 07.27).
- **Mặt trang:**
  - câu nối: "Mục tiêu cực đại không cần hành động kế."
  - listing hai cột (`span.line-changed` ở dòng 2.2, 2.3 và `MỤC-TIÊU-CỰC-ĐẠI`):
    - trái:
      ```
      Q-LEARNING-BÁN-GRADIENT(γ, K, L, (α_k), (ε_k))
      1   w ← 0
      2   với k = 1, …, K:
      2.1 →  quan sát S_0; t ← 0
      2.2 →  A_t ← CHỌN-ε-THAM-LAM(q̂(S_t, ·, w), ε_k)              [đổi]
      →      thực hiện A_t, quan sát R_{t+1}, S_{t+1}
      2.3 →  Y_t ← MỤC-TIÊU-CỰC-ĐẠI(R_{t+1}, S_{t+1}, w, γ)         [đổi]
      2.4 →  w ← CẬP-NHẬT-GRADIENT(w, x(S_t, A_t), Y_t, α_k)
      2.5 →  nếu S_{t+1} kết thúc hay t + 1 = L: sang lượt mới
      →      ngược lại: t ← t + 1, về dòng 2.2
      3   trả w
      ```
    - phải:
      ```
      MỤC-TIÊU-CỰC-ĐẠI(r, s′, w, γ)                                 [đổi]
      1  nếu s′ kết thúc: trả r
      2  trả r + γ max_a q̂(s′, a, w)
      ```
      và dưới đó hình nhỏ `order-sarsa-q-deck.svg` (rộng 520 px, H22; hai chuỗi khối: "Sarsa: chọn kế → mục tiêu → cập nhật"; "Q-learning: mục tiêu → cập nhật → chọn kế"; khối "chọn kế" tô)
  - "**Đầu ra:** $w$; mỗi chuyển xét $m$ hành động, $O(dm)$."
  - "Với chỉ thị của cặp, Q-learning dạng bảng là trường hợp riêng."
- **Số đếm:** đo 31 (ngoài khối mã); trần 40. Cột trái 11 dòng, cột phải 3 dòng cộng hình nhỏ. Câu nối nói lý do đổi thứ tự (bản chấm mạch 5 §3.3), ≤ 12 từ; $m$ là số hành động, nguồn của chi phí. Câu trường hợp riêng chuyển từ `L07-5-01`. `CHỌN-ε-THAM-LAM`, `CẬP-NHẬT-GRADIENT` như `L07-4-06`, không chép lại.
- **Ghi chú diễn giả:** So với Sarsa bán gradient, mục tiêu thay bằng cực đại, nên không cần biết trước hành động kế tiếp; hành động ở bước sau được chọn theo tham số vừa cập nhật. Mọi dòng khác giữ nguyên, kể cả thủ tục cập nhật gradient. Mỗi chuyển phải tính giá trị của cả $m$ hành động ở trạng thái kế để lấy cực đại, mỗi giá trị $d$ phép nhân. Với đặc trưng chỉ thị của cặp, thuật toán này là Q-learning dạng bảng của Bài 06. Khi cài đặt, chỉ thay hàm mục tiêu: max_target thay sarsa_target, và q_learning_semi_gradient dùng lại x_sa, q_values, epsilon_greedy_action và gradient_step. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 6 và 7 của vòng rút gọn (listing tô dòng đổi, cài đặt ở ghi chú diễn giả). **Mục tiêu:** 4. **Liên kết:** ← ý tưởng; → chạy tay.
- **Quyết định:** sửa (trang cũ có listing một khối; vòng 1: câu nối nêu lý do, hình thứ tự, nguồn của chi phí, câu trường hợp riêng).

#### `L07-5-03` Chạy tay Q-learning bán gradient, cột Sarsa
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="2"`, `data-thuat-toan="q-learning-ban-gradient"`. Mã dàn ý E03 (Ví dụ 07.17).
- **Mặt trang:**
  - câu nối: "Phát lại hai lượt, $\alpha=\tfrac14$; chạy thật thì hành động kế chọn theo $w$ vừa sửa."
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment` (hiện dần 1–7):

    | Lượt | $t$ | $(S_t,A_t,\tA{R_{t+1}},S_{t+1})$ | $\tC{Y_t}$ | $\delta_t$ | $w$ mới | $w$ Sarsa |
    |---:|---:|---|---|---:|---|---|
    | 1 | 0 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N)$ | $2+\tfrac12\max(0;0)=2$ | $2$ | $(0;\tfrac12)$ | $(0;\tfrac12)$ |
    | 1 | 1 | $(\mathrm N,\mathrm{ch},\tA1,\mathrm M)$ | $1+\tfrac12\max(0;\tfrac12)=\tfrac54$ | $\tfrac54$ | $(\tfrac58;\tfrac12)$ | $(\tfrac58;\tfrac12)$ |
    | 1 | 2 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N)$ | $2+\tfrac12\max(\tfrac54;1)=\tfrac{21}8$ | $\tfrac{17}8$ | $(\tfrac58;\tfrac{33}{32})$ | $(\tfrac58;1)$ |
    | 1 | 3 | $(\mathrm N,\mathrm{nh},\tA{-10},\mathrm Q)$ | $-10$ | $-\tfrac{193}{16}$ | $(\tfrac58;-5)$ | $(\tfrac58;-5)$ |
    | 2 | 0 | $(\mathrm M,\mathrm{ch},\tA1,\mathrm M)$ | $1+\tfrac12\max(\tfrac58;-5)=\tfrac{21}{16}$ | $\tfrac{11}{16}$ | $(\tfrac{51}{64};-5)$ | $(\tfrac3{32};-5)$ |
    | 2 | 1 | $(\mathrm M,\mathrm{nh},\tA2,\mathrm N)$ | $2+\tfrac12\max(\tfrac{51}{32};-10)=\tfrac{179}{64}$ | $\tfrac{499}{64}$ | $(\tfrac{51}{64};-\tfrac{781}{256})$ | $(\tfrac3{32};-\tfrac92)$ |
    | 2 | 2 | $(\mathrm N,\mathrm{nh},\tA{-10},\mathrm Q)$ | $-10$ | $-\tfrac{499}{128}$ | $(\tfrac{51}{64};-5)$ | $(\tfrac3{32};-5)$ |
  - (hiện dần 5) hình nhỏ `wch-split-deck.svg` (rộng 420 px, H23; từ "5/8" hai mũi tên: "Q: 51/64" lên, ghi "Q: dùng 5/8 (chậm)", "Sarsa: 3/32" xuống, ghi "Sarsa: dùng −5 (nhanh)")
  - (hiện dần 8) "Tham số khác nhau, nhưng cả hai cùng chọn chậm ở hai trạng thái."
- **Số đếm:** đo 33; trần 40. Cột "$\max_a\hat q$" bỏ (quyết định điều phối 8): phép cực đại nằm trong ô $\tC{Y_t}$. Chỉ tô ô thật sự khác cột Sarsa (hàng 3, hàng 5–7; hàng 4 bằng nhau trở lại, bản chấm mạch 5 §3.4). Lý do hàng 4 bằng nhau ($w_{\mathrm{nh}}+\tfrac14(-10-2w_{\mathrm{nh}})\cdot2=-5$) ở ghi chú diễn giả, như `L07-3-05`. Bảng rộng: người dựng đo ở 390 px và cho cuộn ngang trong khung bảng nếu cần.
- **Ghi chú diễn giả:** Mỗi hàng chạy các dòng 2.2 đến 2.4 một lần. Hai hàng đầu trùng Sarsa vì hành động đã chọn ở trạng thái kế cũng là hành động tốt nhất. Hai cột tách nhau ở hàng ba, cập nhật vừa tính ở trang trước. Cuối lượt 1, cả hai về âm 5: mục tiêu âm 10, đặc trưng ở Nóng 2, bước học một phần tư, nên giá trị trước bị triệt tiêu. Ở lượt 2, từ cùng năm phần tám, mục tiêu cực đại tại Mát dùng giá trị chậm năm phần tám, nên $w_{\mathrm{ch}}$ tăng lên 51 phần 64; Sarsa dùng giá trị nhanh âm 5 của hành động thăm dò, nên $w_{\mathrm{ch}}$ giảm còn 3 phần 32. Chính sách tham lam như nhau, $w$ khác nhau. (≈ 165 âm tiết)
- **Lý do:** NT23; NT-RL-14 bước 6 của vòng rút gọn (cột thuật toán trước cạnh bên). **Mục tiêu:** 4. **Liên kết:** ← listing; → điểm dừng.
- **Quyết định:** sửa (trang cũ chạy tay trên chuỗi năm trạng thái; vòng 1: bỏ cột cực đại, hình tách $w_{\mathrm{ch}}$, câu kết đủ).

#### `L07-5-04` Hội tụ: điểm dừng khi học khác chính sách
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="2"`, `data-thuat-toan="q-learning-ban-gradient"`. Mã dàn ý E04 (Ví dụ 07.18).
- **Mặt trang:**
  - "Hành vi $b$ sinh dữ liệu; chính sách đích tham lam theo $\tD{\hat q}$."
  - hiển thị (hàng đầu của $\mathbf Aw=\mathbf c$, đích $\pi_{\mathrm{ch}}$): $$\tfrac58\,w_{\mathrm{ch}}=\tfrac78\ \Rightarrow\ w_{\mathrm{ch}}=\tfrac75>\tfrac{743}{729}$$
  - hình: `sarsa-consistency-deck-q.svg` (rộng 900 px, H20b; vòng bốn khối của `L07-4-09`, khối thứ ba đổi thành "kế tiếp: tham lam", tô; hàng 1 "đích $\pi_{\mathrm{ch}}$" → "hành vi $\varepsilon=\tfrac12$" → $(\tfrac75;-\tfrac{19}{36})$ → "so hai hệ số" → "nhất quán"; hàng 2 "hành vi chọn đều" → $(\tfrac54;-\tfrac{179}{112})$ → "nhất quán")
  - "Mục tiêu bỏ nhánh nhanh âm nên $w_{\mathrm{ch}}$ lớn hơn. **Bảo đảm:** không có bảo đảm hội tụ chung."
- **Số đếm:** đo 32; trần 40 (trang "Hội tụ:"). Hình dùng lại vòng của `L07-4-09` với khối đổi (bản chấm toàn bài §3); bảng cũ và tiêu đề cột "$w$ cố định" bỏ (cổng NT). Câu bảo đảm theo bản chấm toàn bài §4. Hệ phương trình $\bigl(\begin{smallmatrix}5/8&0\\-5/32&3/8\end{smallmatrix}\bigr)w=(\tfrac78;-\tfrac5{12})$ ở ghi chú diễn giả vì trần.
- **Ghi chú diễn giả:** Q-learning học khác chính sách: dữ liệu do chính sách hành vi sinh, còn mục tiêu là giá trị của chính sách tham lam. Ứng viên điểm dừng là điểm cố định TD trên cặp, với hành động kế tiếp là hành động tham lam. Giả sử đích là luôn chậm và hành vi ε-tham lam với $\varepsilon$ một phần hai: hệ là năm phần tám, 0; âm năm phần ba mươi hai, ba phần tám, nhân $w$ bằng bảy phần tám, âm năm phần mười hai; nghiệm 7 phần 5 và âm 19 phần 36; tham lam theo đó vẫn là luôn chậm, nên nhất quán. Với hành vi chọn đều cũng vậy. Có điểm nhất quán không chứng minh dãy tham số tới đó. Nguồn của bảo đảm: Watkins và Dayan cho dạng bảng; Melo, Meyn và Ribeiro 2008, theo Szepesvári 2010, mục 4.3.2. (≈ 185 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (điểm dừng, điều kiện, nguồn của bảo đảm ở ghi chú diễn giả); chính sách hành vi $b$ gọi tên ở lần dùng đầu. **Mục tiêu:** 4, 5. **Liên kết:** ← chạy tay; → phân kỳ khi dự đoán.
- **Quyết định:** sửa `E04` của dàn ý (vòng 1: hình vòng thay bảng, câu không có bảo đảm tổng quát).

#### `L07-5-05` Phân kỳ khi dự đoán bằng TD(0) khác chính sách
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="2"`. Mã dàn ý E05 (Mệnh đề 07.28, Ví dụ 07.19).
- **Mặt trang:**
  - câu nối: "Ngay cả khi chính sách đích cố định, tham số vẫn có thể phân kỳ."
  - hình: `two-state-offpolicy-deck-base.svg` + `two-state-offpolicy-deck-l1.svg`, `two-state-offpolicy-deck-l2.svg` (`figure.trace-stack`, rộng 760 px, H2; nền và hai lớp: (1) nút "$s_1$" $x=1$, $\hat v=w$ và nút "$s_2$" $x=2$, $\hat v=2w$, mũi tên "thưởng 0"; (2) mũi tên cập nhật về $s_1$ ghi "mục tiêu $\gamma\cdot2w$", chuyển ra khỏi $s_2$ nét đứt, gạch chéo, ghi "không cập nhật" và "hành vi đi, đích không chọn"; (3) dưới hai nút "(1; 2) → (9/8; 9/4)")
  - "**Mệnh đề.** Giả sử $w_0\ne0$, bước học hằng, chỉ chuyển $s_1\to s_2$ được cập nhật. Sau $n$ cập nhật:"
  - hiển thị: $$w_n=\bigl(1+\alpha(2\tB\gamma-1)\bigr)^n\,w_0,\qquad \tB\gamma>\tfrac12\ \Rightarrow\ \lvert w_n\rvert\to\infty$$
  - hiển thị (thay số): $$\delta=\tB\gamma\cdot2w-w=(2\tB\gamma-1)\,w,\qquad \alpha=\tfrac14,\ \tB\gamma=\tfrac34:\ \ w\leftarrow\bigl(1+\tfrac14\cdot\tfrac12\bigr)w=\tfrac98\,w$$
- **Số đếm:** đo 33; trần 40 (trang có hình). Tiêu đề và câu nối nói rõ đây là phản ví dụ TD(0) dự đoán khác chính sách, không phải lần chạy Q-learning (bản chấm toàn bài §4; bản chấm mạch 5 §3.6). Giả thiết $w_0\ne0$ và bước học hằng (cổng NT; quyết định điều phối, ưu tiên một). Mặt trang và hình cùng dùng $s_1$, $s_2$ (cổng NT). Chữ SVG phải đạt 15 px sau thu phóng: chữ gốc ≥ 22 px trong viewBox 1100 (bản chấm mạch 5 §3.7). Dãy $1,\tfrac98,\tfrac{81}{64},\dots$ bỏ: một lần thay số trên hình đủ (`sb-sua/so_mach5.py`).
- **Ghi chú diễn giả:** Một bài toán dự đoán nhỏ của Sutton và Barto, tách riêng cơ chế bất ổn khỏi xe đua. Hai trạng thái có đặc trưng 1 và 2, nên giá trị là $w$ và $2w$. Chuyển từ $s_1$ sang $s_2$ có thưởng 0 và là chuyển duy nhất được cập nhật. Sai số TD là gamma nhân $2w$ trừ $w$; mỗi cập nhật nhân $w$ với một cộng alpha nhân $2\gamma-1$. Khi gamma lớn hơn một phần hai, hệ số lớn hơn 1 với mọi bước học dương, và $\lvert w\rvert$ tăng không chặn. Nếu $w_0=0$, mọi sai số bằng 0 và $w$ đứng yên. Với alpha một phần tư, gamma ba phần tư, hệ số là 9 phần 8; từ $w=1$, hai giá trị thành 9 phần 8 và 9 phần 4, cùng tăng vì dùng chung tham số. (≈ 175 âm tiết)
- **Lý do:** NT-RL-19 (nhu cầu của khái niệm bộ ba bất ổn: hiện tượng trước tên); Mệnh đề 07.28. **Mục tiêu:** 5. **Liên kết:** ← điểm dừng trên xe đua; → vì sao phân kỳ.
- **Quyết định:** sửa (vòng 1: tiêu đề và câu nối nêu phạm vi, $w_0\ne0$, ba lớp hình, $s_1$, $s_2$ thống nhất).

#### `L07-5-06` Ý tưởng chứng minh: vì sao bỏ chuyển ra khỏi $s_2$ gây phân kỳ
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`, `data-bai-toan="2"`. Mã dàn ý E06.
- **Mặt trang:**
  - hình: `two-state-push-pull-deck.svg` (rộng 640 px, H24; hai hàng dùng hai nút của `L07-5-05`: hàng trên mũi tên $s_1\to s_2$, nhãn "đẩy ra"; hàng dưới, ghi "nếu học theo chính sách", mũi tên $s_2\to$ "kết thúc", "thưởng 0", nhãn "kéo về 0"; trục $w$ có mốc 0)
  - hiển thị (`aligned`): $$\begin{aligned}(1)\ s_1\to s_2:&\quad \Delta w=\alpha\,(2\tB\gamma-1)\,w\\ (2)\ s_2\to\varnothing:&\quad \Delta w=\alpha\,(0-2w)\cdot2=-4\alpha w\\ (1)+(2):&\quad \Delta w=-\alpha\,(5-2\tB\gamma)\,w,\qquad 4>2\tB\gamma-1\end{aligned}$$
  - danh sách (hiện dần):
    - "$\lvert w\rvert$ tăng thì mục tiêu càng xa dự đoán đang sửa."
    - "Bỏ chuyển ra khỏi $s_2$ nên sai số ở $s_2$ không được sửa."
    - "Xe đua theo chính sách: $\mathbf A=\tfrac{35}{32}>0$, nên TD(0) hội tụ."
- **Số đếm:** đo 34; trần 40 (trang "Ý tưởng chứng minh:"). Hai hàng lực đẩy, lực kéo thay hai câu bước 1, 3 cũ (bản chấm mạch 5 §3.8). Dòng xe đua nêu rõ dự đoán và trung bình theo chuyển thật (bản chấm toàn bài §4; bản chấm mạch 5 §3.8: chuyển Mát–nhanh đến Nóng riêng lẻ góp 0). Chữ "kết thúc" trong `\text{}` là nhãn trạng thái của hình; nếu `deck_lint` báo NT26, viết $s_2\to\varnothing$ và để chữ trên hình. Hệ số kỳ vọng $\tfrac9{16}$ không in: câu (c) của bài tổng hợp.
- **Ghi chú diễn giả:** Hàng trên: mục tiêu của $s_1$ chứa giá trị của $s_2$, mà giá trị đó dùng chung tham số, nên đuổi theo mục tiêu làm mục tiêu chạy xa hơn; khi gamma lớn hơn một phần hai, mỗi cập nhật đẩy $\lvert w\rvert$ ra. Hàng dưới: chuyển từ $s_2$ về kết thúc có sai số âm $2w$ và kéo $w$ về 0 một lượng bốn alpha nhân $w$, lớn hơn lượng đẩy ra. Khi học khác chính sách, tỉ số lấy mẫu quan trọng của Bài 06 bằng 0 ở chuyển này, nên sai số ở $s_2$ không bao giờ được sửa. Trên xe đua, với TD(0) dự đoán trên đặc trưng cặp, phần góp của bốn cặp vào $\mathbf A$ khi lấy trung bình theo chuyển thật là một phần hai, một phần tư, 5 phần 2 và 4, đều dương. (≈ 175 âm tiết)
- **Lý do:** NT6 (ý tưởng chứng minh trên trang riêng); NT30. **Mục tiêu:** 5. **Liên kết:** ← mảnh hai trạng thái; → bộ ba bất ổn.
- **Quyết định:** sửa `E06` của dàn ý (vòng 1: hình đẩy–kéo, hai công thức, dòng xe đua có phạm vi).

#### `L07-5-07` Bộ ba bất ổn (deadly triad)
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="2"`. Mã dàn ý E07 (Định nghĩa 07.29).
- **Mặt trang:**
  - hình (cột trái): `deadly-triad.svg` (rộng 680 px, H25; ba vòng "xấp xỉ hàm" / "chung tham số $w$", "bootstrap" / "dùng ước lượng kế", "khác chính sách" / "bỏ chuyển từ $s_2$"; vùng giao tô, nhãn "có thể phân kỳ"; chữ gốc ≥ 22 px)
  - cột phải, hộp "**Định nghĩa.** Bộ ba bất ổn: ba yếu tố cùng có mặt."
  - "Khác chính sách: phân bố của chuyển được cập nhật khác phân bố của chính sách đích."
  - "**Trực quan.** Sai số ở trạng thái kế không được sửa."
- **Số đếm:** đo 40; trần 40 (trang có hình). Nhãn vòng là dấu hiệu của mảnh hai trạng thái, chữ trên mặt trang là nghĩa tổng quát (bản chấm mạch 5 §3.9). "Trực quan." câu đủ (cổng NT). Nhãn hình ≤ 5 âm tiết.
- **Ghi chú diễn giả:** Mảnh hai trạng thái có ba thứ cùng lúc: một tham số cho hai trạng thái, một mục tiêu dùng ước lượng ở trạng thái kế, và một phân bố cập nhật bỏ chuyển ra khỏi $s_2$ mà chính sách đích có. Sutton và Barto gọi ba thứ đó là bộ ba bất ổn. Khi học theo chính sách, trạng thái kế cũng được cập nhật nên sai số của nó được sửa; khi học khác chính sách, trạng thái kế có thể không bao giờ được cập nhật. Đủ ba yếu tố thì ma trận $\mathbf A$ có thể không xác định dương; đó là điều kiện để có thể phân kỳ, không phải định lý phân kỳ. (≈ 145 âm tiết)
- **Lý do:** NT-RL-19 (định nghĩa sau hiện tượng và trực quan); NT31 ("Trực quan."). **Mục tiêu:** 5. **Liên kết:** ← ý tưởng chứng minh; → so sánh theo ba yếu tố.
- **Quyết định:** sửa (vòng 1: nhãn vòng theo ví dụ, định nghĩa và nghĩa của khác chính sách thành câu đủ).

#### `L07-5-08` So sánh theo bộ ba bất ổn
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="2"`. Mã dàn ý E08 (Ví dụ 07.20, Nhận xét 07.30).
- **Mặt trang:**
  - câu nối: "Hàng đầu đủ ba yếu tố; ba hàng sau thiếu ít nhất một và hội tụ."
  - bảng `Thuật toán | Dùng chung tham số | Bootstrap | Khác chính sách | Kết quả` (hàng đầu là ví dụ, hai hàng sau là phi ví dụ; đường phân cách mảnh trước hàng Monte Carlo; ô không tô nền):

    | Thuật toán | Dùng chung tham số | Bootstrap | Khác chính sách | Kết quả |
    |---|---|---|---|---|
    | TD(0), mảnh hai trạng thái | có | có | có | phân kỳ, $\tB\gamma>\tfrac12$ |
    | Q-learning dạng bảng | không | có | có | về $q_*$ (độ phủ, Robbins–Monro) |
    | TD(0) bán gradient, $\pi$ cố định | có | có | không | về $w_{\mathrm{TD}}$ |
    | Monte Carlo gradient, $\pi$ cố định | có | không | không | về $w_{\mathrm{MC}}$ |
  - "Trên Flappy Bird, $\lVert w\rVert$ lớn nhất là $1\,895{,}1$ với Q-learning, $15{,}1$ với Sarsa."
- **Số đếm:** đo 79; trần 80 (trang so sánh). Câu nối theo quyết định điều phối (cổng NT: không nói "thiếu một yếu tố thì có định lý"). Hàng Monte Carlo là hàng đối chiếu thêm, thiếu hai yếu tố (bản chấm toàn bài §5; bản chấm mạch 5 §3.10). Cột "Dùng chung tham số" thay "Xấp xỉ hàm" (bản chấm toàn bài §5). Dòng Flappy Bird lên mặt trang, giữ chữ "sơ bộ" (Tình huống 07.2 của ghi chú: ba hạt giống, 48 đặc trưng). Hàng Q-learning bán gradient không in: câu hỏi `L07-5-09`.
- **Ghi chú diễn giả:** Hàng đầu đủ ba yếu tố và phân kỳ theo mệnh đề vừa chứng minh. Hai hàng sau là phi ví dụ, mỗi hàng thiếu đúng một yếu tố: Q-learning dạng bảng không dùng chung tham số, vì mỗi cập nhật chỉ đổi một ô, và hội tụ về $q_*$ khi mọi cặp được thử vô hạn lần và bước học thỏa Robbins–Monro; TD(0) bán gradient với dữ liệu của chính sách đang đánh giá hội tụ theo Định lý 07.19. Monte Carlo gradient thiếu hai yếu tố và hội tụ theo Định lý 07.12. Mỗi cách bỏ có giá: mất khái quát hóa, chờ hết lượt, hay chỉ học giá trị của chính sách đang dùng. Phản ví dụ Baird là một bài toán dự đoán khác chính sách, phân kỳ với mọi bước học dương; nó ở Bài tập 07.15. Flappy Bird: thử nghiệm sơ bộ với 48 đặc trưng, ba hạt giống; một chuẩn tham số lớn chưa đủ để kết luận phân kỳ. (≈ 190 âm tiết)
- **Lý do:** NT-RL-19 (ví dụ, phi ví dụ một thuộc tính, liên hệ thực tế); NT-RL-20. **Mục tiêu:** 5. **Liên kết:** ← định nghĩa; → câu hỏi.
- **Quyết định:** sửa `E08` của dàn ý (vòng 1: câu nối có giả thiết, cột "Dùng chung tham số", hàng Monte Carlo đối chiếu thêm, điều kiện của Q-learning dạng bảng, dòng Flappy Bird; mục 7, lệch 13).

#### `L07-5-09` Câu hỏi: bộ ba bất ổn trên xe đua
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="2"`, `data-thuat-toan="q-learning-ban-gradient"`. Mã dàn ý E09.
- **Mặt trang:**
  - "**Câu hỏi:** Q-learning bán gradient trên xe đua được bảo đảm gì?"
  - `ol type="A"`: "Hội tụ vì có điểm dừng." · "Có điểm dừng nhất quán." · "Phân kỳ vì đủ bộ ba."
  - (hiện dần 1) "**Lời giải:** B; điểm dừng chưa chắc ổn định."
- **Số đếm:** đo 38; trần 40. Thân câu theo quyết định điều phối 3 (câu đủ, hành vi ε-tham lam nêu ở ghi chú diễn giả vì trần); phương án C là khẳng định sai chứng minh được bằng `L07-5-04` (cổng NT). Câu hỏi đòi nhận ra ba yếu tố, việc chưa trang nào in cho Q-learning bán gradient (hàng này vắng ở `L07-5-08`). Phương án A: hiểu nhầm "mục tiêu cực đại không bootstrap".
- **Ghi chú diễn giả:** Một phút chọn. Mục tiêu cực đại dùng tham số chung và chứa ước lượng hiện tại; hành vi ε-tham lam khác chính sách đích tham lam. Vậy đủ ba yếu tố, loại A. Nhưng điểm cố định với hành vi ε-tham lam theo luôn chậm là 7 phần 5 và âm 19 phần 36, và nó nhất quán, nên C sai. Bộ ba bất ổn chỉ nói rằng không có bảo đảm; Sutton và Barto ghi rằng Q-learning chưa được thấy phân kỳ khi hành vi gần chính sách đích, nhưng chưa có phân tích lý thuyết. (≈ 125 âm tiết)
- **Lý do:** NT33. **Mục tiêu:** 5. **Liên kết:** ← so sánh; → bài tổng hợp.
- **Quyết định:** sửa `E09` của dàn ý (vòng 1: thân câu đủ, phương án C sai chứng minh được; mục 7, lệch 12).

#### `L07-5-10` Bài tập: mảnh hai trạng thái theo và khác chính sách
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="2"`. Mã dàn ý E10. Bài tập 07.6 của ghi chú, số liệu đổi (bài tổng hợp).
- **Mặt trang:**
  - "Mảnh hai trạng thái, $\alpha=\tfrac14$, $w_0=1$."
  - danh sách (a)–(d):
    - "(a) Với $\tB\gamma=\tfrac9{10}$, viết hệ số nhân $w$ sau mỗi cập nhật."
    - "(b) Với $\tB\gamma=\tfrac34$, sau bao nhiêu cập nhật thì $w>100$?"
    - "(c) Với $\tB\gamma=\tfrac34$, thêm chuyển $s_2\to$ kết thúc, thưởng 0, cập nhật cùng tần suất với $s_1\to s_2$. Tính $\mathbf A$ và hệ số kỳ vọng mỗi cập nhật."
    - "(d) Yếu tố nào của bộ ba bất ổn mất ở (c)? Vì sao?"
  - "**Gợi ý:** tổng theo các chuyển $s\to s'$:"
  - hiển thị: $$\mathbf A=\sum_{s\to s'}\tfrac12\,x(s)\bigl[x(s)-\tB\gamma\,x(s')\bigr],\qquad \mathbb E[\Delta w]=-\alpha\,\mathbf A\,w$$
- **Số đếm:** đo 76; trần 80 ("Bài tập: …" không lời giải). Không nhãn "Câu hỏi:" (cổng NT). Đổi số để không hỏi lại số đã in (quyết định điều phối 3): (a) $\gamma=\tfrac9{10}$ thay $\tfrac34$ (hệ số $\tfrac98$ in ở `L07-5-05`); (b) $w>100$ thay $w>10$; (d) bỏ nửa đầu đã in ở `L07-5-08`. Gợi ý thành khối hiển thị và thêm $\mathbb E[\Delta w]=-\alpha\mathbf Aw$ (bản chấm mạch 5 §3.12). Chữ "chuyển" trong `\text{}` là chỉ số tổng; nếu `deck_lint` báo NT26, viết "tổng theo các chuyển" bằng chữ ngoài công thức. Đề trên trang khác Bài tập 07.6 của ghi chú ở (a), (b), (d): ghi chú diễn giả nói rõ.
- **Ghi chú diễn giả:** Bài tổng hợp của bài: nó dùng mệnh đề phân kỳ của mạch này, ma trận $\mathbf A$ của hướng trung bình ở mạch 3, và định nghĩa bộ ba bất ổn. Đề trên trang đổi số so với Bài tập 07.6 của ghi chú, để không lặp số đã có trên các trang trước. Câu (c) đặt mảnh hai trạng thái về học theo chính sách: chuyển ra khỏi $s_2$ cũng được cập nhật. Với phần thưởng 0, hướng trung bình là âm $\mathbf A$ nhân $w$, nên hệ số kỳ vọng là một trừ alpha nhân $\mathbf A$. (≈ 115 âm tiết)
- **Lý do:** NT-RL-14 bước 10; NT15 (một bài tổng hợp có lời giải trên mặt trang). **Mục tiêu:** 5. **Liên kết:** ← câu hỏi; → lời giải.
- **Quyết định:** sửa `E10` của dàn ý (vòng 1: số mới, động từ ở mọi câu, gợi ý hiển thị).

#### `L07-5-11` Bài tập: mảnh hai trạng thái, lời giải
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="2"`. Mã dàn ý E11.
- **Mặt trang:**
  - "**Lời giải:**"
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment` (hiện dần 1–4):

    | Câu | Tính | Kết quả |
    |---|---|---|
    | (a) | $1+\tfrac14\bigl(2\cdot\tfrac9{10}-1\bigr)=\tfrac65$ | hệ số $\tfrac65$ |
    | (b) | $(\tfrac98)^{39}\approx98{,}8$, $(\tfrac98)^{40}\approx111{,}2$ | cập nhật thứ 40 |
    | (c) | $\mathbf A=\underbrace{-\tfrac14}_{s_1\to s_2}+\underbrace{2}_{s_2\to\varnothing}=\tfrac74$; $1-\tfrac14\cdot\tfrac74=\tfrac9{16}$ | trung bình kéo $w$ về 0 |
    | (d) | chuyển ra khỏi $s_2$ được cập nhật | mất khác chính sách |
  - (hiện dần 5) "Với $\tB\gamma=\tfrac12$, hệ số bằng 1: đúng ngưỡng của mệnh đề."
- **Số đếm:** đo 40; trần 40 ("Bài tập …, lời giải"). Một bước lập luận mỗi hàng; hai phần góp trái dấu của $\mathbf A$ hiện ra (bản chấm mạch 5 §3.12). Mọi số kiểm bằng `sb-sua/so_mach5.py`.
- **Ghi chú diễn giả:** Câu (a): sai số TD là $2\gamma-1$ nhân $w$, nhân đặc trưng 1 và bước học một phần tư; với gamma chín phần mười được 6 phần 5. Câu (b): lũy thừa ba mươi chín của 9 phần 8 khoảng 98,8, chưa tới 100; lũy thừa bốn mươi khoảng 111,2. Câu (c): chuyển từ $s_1$ góp âm một phần tư, đẩy ra; chuyển từ $s_2$ về kết thúc góp 2, kéo về; tổng 7 phần 4, dương, nên cập nhật trung bình nhân $w$ với 9 phần 16. Với bước học một phần tư, riêng chuyển thứ hai đưa $w$ về đúng 0 ngay khi nó được cập nhật. Câu (d): bản (c) cập nhật đúng các chuyển mà chính sách sinh ra, nên mất yếu tố khác chính sách; hai yếu tố còn lại vẫn có. (≈ 180 âm tiết)
- **Lý do:** NT15; `CLAUDE.md` của học phần (bài có "Lời giải:" trên mặt trang, một bước mỗi dòng, kết thúc bằng kết luận ngắn). **Mục tiêu:** 5. **Liên kết:** ← đề; → mạch 6.
- **Quyết định:** sửa `E11` của dàn ý (vòng 1: số mới, hai phần góp của $\mathbf A$, câu (d) theo dấu hiệu của bài).

Thời lượng mạch 5: 20 phút (mục tiêu cực đại, listing, chạy tay 7, điểm dừng 2, mảnh hai trạng thái và chứng minh 4, bộ ba bất ổn và so sánh 3, câu hỏi 1, bài tổng hợp 3).

### Mạch 6. Tổng kết

`#/6`, `data-mach="tong-ket"`, `L07-6-00`–`L07-6-07`, 8 trang, 8 phút; ghi chú: Tóm tắt chương, Câu hỏi ôn cuối chương, Bài tập củng cố, Hướng dẫn đọc thêm và tài liệu tham khảo.

**Dòng dẫn (cho người viết, không lên trang).** Đặt bốn thuật toán cạnh nhau trên sơ đồ neo của `L07-1-04`, theo mục tiêu, ba yếu tố của bộ ba bất ổn và giới hạn; ghi mỗi kết quả chính với giả thiết không được bỏ; trả lời câu hỏi trung tâm có điều kiện. Không khái niệm mới, không số của ví dụ (NT15).

**Câu chuyện.** Bốn thuật toán của bài dùng một khung cập nhật tham số theo mục tiêu, với bốn mục tiêu. Monte Carlo gradient là gradient thật; ba thuật toán còn lại là bán gradient. Với dữ liệu do chính sách đang đánh giá sinh ra và đủ giả thiết, Monte Carlo gradient tới cực tiểu của sai số giá trị và TD(0) bán gradient tới điểm cố định TD. Sarsa bán gradient với chính sách cố định thừa hưởng bảo đảm của TD(0); khi chính sách đổi theo $w$, tham số có thể dao động, và nếu dừng thì ở điểm nhất quán, giá trị của chính sách còn thăm dò. Q-learning bán gradient dùng mục tiêu cực đại trên dữ liệu của chính sách hành vi, có đủ ba yếu tố của bộ ba bất ổn và không có bảo đảm hội tụ tổng quát. Đặc trưng chọn trước quyết định sai số nhỏ nhất và các chính sách tham lam đạt được.

**Thứ tự trên deck.** tiêu đề mạch → sơ đồ neo có lớp → kết quả chính → bốn phương pháp → vấn đề trung tâm → câu hỏi tự kiểm tra → bài tập về nhà → tài liệu. Thứ tự như deck 06 (`L06-5-01`–`L06-5-07`), trừ bảng kết quả đứng trước bảng phương pháp theo dàn ý (F01, F02).

#### `L07-6-00` Tổng kết (điểm vào mạch 6)
- **Dữ liệu:** `section.strand-title`, `id="mach-6"`, `data-buoc="tieu-de-mach"`. Mã dàn ý F00 (phần tiêu đề).
- **Mặt trang:**
  - h2: `span.strand-number` "6." + "Tổng kết"
  - `p.strand-keys strand-keys-list`, năm `span.key`:
    - "một khung cập nhật tham số, bốn mục tiêu"
    - "theo chính sách: cực tiểu sai số giá trị hay điểm cố định TD"
    - "Sarsa học giá trị chính sách thăm dò, Q-learning nhắm chính sách tham lam"
    - "bộ ba bất ổn có thể gây phân kỳ"
    - "đặc trưng và phân bố dữ liệu giới hạn kết quả đạt được"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: bốn thuật toán trên cùng xe đua và cùng hai lượt, cùng mảnh hai trạng thái phân kỳ. Việc của mạch: đặt mục tiêu, bảo đảm và giới hạn của chúng cạnh nhau, rồi trả lời câu hỏi trung tâm. Đầu ra: câu trả lời có điều kiện, và giới hạn chung: đặc trưng chọn tay, bất ổn khi học khác chính sách. (≈ 85 âm tiết)
- **Lý do:** NT-RL-18, NT15. **Mục tiêu:** cả năm. **Liên kết:** ← bài tổng hợp; → sơ đồ neo.
- **Quyết định:** sửa `F00` của dàn ý (sơ đồ neo đủ khối chuyển sang `L07-6-01`, vì trang tiêu đề mạch chỉ có `h2` và khóa, NT-RL-18; mục 7, lệch 14; vòng 1: khóa không gọi Monte Carlo gradient là bán gradient, bản chấm toàn bài §6 và bản chấm mạch 6).

#### `L07-6-01` Tổng kết: bốn thuật toán trên sơ đồ neo
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F00 (phần sơ đồ neo).
- **Mặt trang:**
  - hiển thị: $$w\leftarrow w+\alpha\,\underbrace{\bigl[\,\underbrace{\tC{Y_t}}_{(1)}-\tD{\hat v(S_t,w)}\,\bigr]}_{(2)}\,\underbrace{x(S_t)}_{(3)}$$
  - chú giải `.formula-legend`: "(1) mục tiêu, khác nhau giữa bốn thuật toán; (2) sai số; (3) đặc trưng của trạng thái vừa ghé."
  - "Lợi tức không chứa $w$, nên Monte Carlo gradient là gradient thật. Mục tiêu TD chứa $w$ mà không lấy đạo hàm qua nó: bán gradient."
  - "Đủ bộ ba, sai số ở trạng thái kế có thể không được sửa, nên $w$ có thể phân kỳ."
  - `figure.trace-stack`: `anchor-two-rows-summary-base.svg` (rộng 900 px; hình học của `anchor-two-rows-out-deck.svg`, H1: khối "hàm tuyến tính" ở đầu; hàng "Dự đoán $v_\pi$" với "Monte Carlo gradient" → "TD(0) bán gradient", hàng "Điều khiển" với "Sarsa bán gradient" → "Q-learning bán gradient"; mũi tên dọc TD → Sarsa ghi "từ trạng thái sang cặp"; dải dưới hình "đặc trưng chọn tay") và ba lớp hiện dần:
    - (hiện dần 1) `anchor-two-rows-summary-l1.svg`: dưới mỗi khối, mục tiêu, tô `term-c`: "lợi tức", "mục tiêu TD", "giá trị cặp kế", "cực đại cặp kế"
    - (hiện dần 2) `anchor-two-rows-summary-l2.svg`: dưới mỗi khối ba ô cờ của bộ ba (chú thích một lần ở lề trái: "tham số dùng chung", "bootstrap", "khác chính sách"; ô tô là có): Monte Carlo ■□□, TD(0) ■■□, Sarsa ■■□, Q-learning ■■■; khối Q-learning viền đỏ, ghi "có thể phân kỳ"; cạnh khối Sarsa ghi "$\pi$ cố định: như TD"
    - (hiện dần 3) `anchor-two-rows-summary-l3.svg`: trên mỗi cạnh, giới hạn: "chờ hết lượt" (Monte Carlo → TD), "chưa chọn hành động" (TD → Sarsa), "giá trị thăm dò" (Sarsa → Q-learning)
- **Số đếm:** đo 66; trần 80 (trang "Tổng kết: …"). Nhãn hình ≤ 5 âm tiết. Không số của ví dụ (NT15). Lớp 2 vẽ bộ ba thay cột "Bảo đảm" lặp với `L07-6-03` (bản chấm mạch 6, mục 4 của `L07-6-01`); thanh "theo chính sách" bỏ, Sarsa có chú thích riêng (bản chấm toàn bài §6.1). Hai nhãn công thức (2), (3) và dòng "giá trị và đặc trưng chuyển sang cặp" theo hai bản chấm.
- **Ghi chú diễn giả:** Bốn thuật toán dùng một quy tắc: kéo giá trị có tham số về một mục tiêu, theo hướng đặc trưng của trạng thái hay cặp vừa ghé. Đặc trưng quyết định cập nhật lan sang trạng thái nào. Monte Carlo gradient có mục tiêu không chứa $w$, nên là gradient thật; ba mục tiêu sau chứa $w$. Lớp một: lợi tức, mục tiêu TD, mục tiêu Sarsa với hành động kế đã chọn, và mục tiêu cực đại. Lớp hai: chỉ Q-learning bán gradient có đủ ba yếu tố của bộ ba bất ổn. Sarsa với chính sách cố định là TD(0) trên cặp, nên thừa hưởng bảo đảm của TD(0). Lớp ba: mỗi giới hạn mở thuật toán bên cạnh. Dải dưới cùng là giới hạn chung: đặc trưng do người thiết kế chọn trước. (≈ 165 âm tiết)
- **Lý do:** NT15, TB2 (sơ đồ neo của tổng kết có lớp, cùng hình học với sơ đồ mở đầu). **Mục tiêu:** cả năm. **Liên kết:** ← tiêu đề mạch; → kết quả chính.
- **Quyết định:** thêm (mục 7, lệch 14; hình H1; vòng 1: hình học của `L07-1-04`, lớp 2 là bộ ba, nhãn mũi tên dọc, ba nhãn công thức).

#### `L07-6-02` Tổng kết: kết quả chính
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F01.
- **Mặt trang:**
  - "**Giả thiết chung:** $\mathcal S$ hữu hạn; thưởng, đặc trưng bị chặn; Robbins–Monro; cột đặc trưng độc lập."
  - "Monte Carlo dừng ở đáy sai số, TD nơi hướng trung bình bằng 0."
  - bảng `Kết quả | Giả thiết không được bỏ | Công thức` (hàng hiện dần theo mạch):

    | Kết quả | Giả thiết riêng | Công thức |
    |---|---|---|
    | Bảng tra: trường hợp riêng | chỉ thị | $\hat v(s,w)=w_s$ |
    | Monte Carlo gradient: cực tiểu sai số giá trị | theo chính sách, mọi lần ghé | $\nabla\overline{\mathrm{VE}}(w_{\mathrm{MC}})=0$ |
    | TD(0) bán gradient: điểm cố định TD | theo chính sách, $\tB\gamma<1$ | $\mathbb E[\delta_t\,x(S_t)]=0$ |
    | Mảnh hai trạng thái phân kỳ | chỉ chuyển đầu, $w_0\ne0$, $\alpha$ hằng | $\tB\gamma>\tfrac12$ |
- **Số đếm:** đo 80; trần 80. Không câu nối (trang khung NT15); dòng đầu nêu giả thiết chung của hai định lý một lần, cùng phạm vi với `L07-2-12`; nghĩa của "theo chính sách" (dữ liệu do chính sách đang đánh giá sinh ra) ở ghi chú diễn giả vì trần (bản chấm toàn bài §6; bản chấm mạch 6, mục 3 của `L07-6-02`). Hàng lan cập nhật trả lời mục tiêu 1 (Mệnh đề 07.5). Hai điều kiện dừng đặt cạnh nhau cho thấy hướng TD không là gradient của $\overline{\mathrm{VE}}$ (bản chấm mạch 6, mục 4); $\Sigma_\mu^{-1}z_\mu$, $\mathbf A^{-1}\mathbf c$ bỏ. "Mọi lần ghé" là giả thiết không được bỏ: lần ghé đầu tới điểm khác (`L07-2-15`). Đầu cột "Công thức" theo khuôn của `CLAUDE.md` của học phần. Ký hiệu nội dòng vượt 4: chấp nhận ở bảng tổng kết (quyết định điều phối 4).
- **Ghi chú diễn giả:** "Theo chính sách" nghĩa là dữ liệu do chính sách đang đánh giá sinh ra. Hàng một gộp ba hệ quả: với đặc trưng chỉ thị của trạng thái hay của cặp, Monte Carlo gradient, TD(0), Sarsa và Q-learning bán gradient thành bản dạng bảng của Bài 05 và Bài 06. Hàng hai là lý do hàm tuyến tính giúp được: một cập nhật đổi giá trị ở mọi trạng thái có đặc trưng không trực giao với đặc trưng vừa ghé. Hàng ba và bốn: hai điều kiện dừng khác nhau, gradient của sai số giá trị bằng 0 cho Monte Carlo, sai số TD trung bình nhân đặc trưng bằng 0 cho TD; vì vậy hai điểm khác nhau. Hàng cuối: chỉ chuyển $s_1$ sang $s_2$ được cập nhật, hệ số một cộng alpha nhân $2\gamma-1$ lớn hơn 1. Nguồn: Hệ quả 07.4, 07.16, 07.22; Mệnh đề 07.5, 07.8; Định lý 07.12; Mệnh đề 07.18 và Định lý 07.19; Mệnh đề 07.28; Sutton và Barto chương 9 và 11; Tsitsiklis và Van Roy 1997. (≈ 190 âm tiết)
- **Lý do:** NT15; `CLAUDE.md` của học phần (bảng kết quả của mạch tổng kết). **Mục tiêu:** 1, 2, 5. **Liên kết:** ← sơ đồ neo; → bốn phương pháp.
- **Quyết định:** sửa `F01` của dàn ý (ba hệ quả gộp một hàng; Mệnh đề 07.18 gộp với Định lý 07.19; vòng 1: giả thiết chung, hàng lan cập nhật, hai điều kiện dừng, "mọi lần ghé").

#### `L07-6-03` Tổng kết: bốn phương pháp
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F02.
- **Mặt trang:**
  - hiển thị: $$w\leftarrow w+\alpha\,\bigl(\tC{Y_t}-w^\top x\bigr)\,x,\qquad x\in\bigl\{x(S_t),\ x(S_t,A_t)\bigr\}$$
  - bảng `Phương pháp | Mục tiêu | Dữ liệu dùng | Bảo đảm | Giới hạn` (hàng hiện dần):

    | | Mục tiêu | Dữ liệu | Bảo đảm | Giới hạn |
    |---|---|---|---|---|
    | Monte Carlo gradient | $\tC{G_t}$ | cả lượt | cực tiểu sai số | chờ hết lượt, phương sai lớn |
    | TD(0) bán gradient | $\tA{R_{t+1}}+\tB\gamma\,\tD{\hat v(S_{t+1},w)}$ | một chuyển | điểm cố định TD | chưa chọn hành động |
    | Sarsa bán gradient | $\tA{R_{t+1}}+\tB\gamma\,\tD{\hat q(S_{t+1},A_{t+1},w)}$ | chuyển, hành động kế | $\pi$ cố định: như TD; $\pi$ theo $w$: có thể dao động | giá trị chính sách thăm dò |
    | Q-learning bán gradient | $\tA{R_{t+1}}+\tB\gamma\max_a\tD{\hat q(S_{t+1},a,w)}$ | chuyển do chính sách hành vi sinh | không bảo đảm hội tụ chung | có thể phân kỳ |
- **Số đếm:** đo 78; trần 80. Dòng quy tắc chung trên bảng (bản chấm toàn bài §6.2); hai hàng điều khiển dùng $\hat q$ và đặc trưng cặp, như cột mục tiêu cho thấy (ghi chú diễn giả). Ô giới hạn nêu lý do dẫn sang phương pháp sau; ô Sarsa phân biệt chính sách cố định với chính sách đổi theo $w$ (Nhận xét 07.25); ô dữ liệu của Q-learning cho thấy học khác chính sách (bản chấm mạch 6). Bốn công thức ở cột mục tiêu (bảng tổng kết, mục 8, điểm 3). Ký hiệu nội dòng vượt 4: chấp nhận ở bảng tổng kết (quyết định điều phối 4).
- **Ghi chú diễn giả:** Hai hàng điều khiển thay $\hat v$ bằng $\hat q$ và đặc trưng trạng thái bằng đặc trưng cặp. Cột mục tiêu là chỗ khác duy nhất trong khung chung; các cột sau là hệ quả. Lợi tức cần cả lượt; mục tiêu TD và mục tiêu cực đại chỉ cần một chuyển; mục tiêu Sarsa cần thêm hành động kế tiếp đã chọn. Với chính sách cố định, Sarsa bán gradient hội tụ như TD(0); khi chính sách đổi theo $w$, Gordon chỉ ra tham số có thể dao động trong một vùng bị chặn, và nếu dừng thì dừng ở điểm nhất quán. Q-learning bán gradient học từ chuyển do chính sách hành vi sinh, nên học khác chính sách. Bỏ một yếu tố của bộ ba có giá: bảng mất khái quát hóa, Monte Carlo chờ hết lượt và có phương sai lớn, học theo chính sách chỉ cho giá trị của chính sách đang dùng. (≈ 170 âm tiết)
- **Lý do:** NT15; `CLAUDE.md` của học phần (bảng phương pháp của bài nhiều thuật toán, có giới hạn mở cải tiến kế tiếp, TB32). **Mục tiêu:** 2, 3, 4. **Liên kết:** ← kết quả chính; → vấn đề trung tâm.
- **Quyết định:** sửa `F02` của dàn ý (cột "Bảo đảm" nói hội tụ về đâu, không số; vòng 1: quy tắc chung, ô Sarsa và Q-learning, giới hạn nêu lý do).

#### `L07-6-04` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F03.
- **Mặt trang:**
  - hộp "**Câu hỏi:** Khi không gian trạng thái quá lớn để lập bảng, học hàm giá trị từ các lượt thế nào?"
  - `ul` (mỗi mục hiện dần):
    - "Tham số dùng chung lan cập nhật sang trạng thái khác."
    - "Theo chính sách: Monte Carlo gradient tới cực tiểu sai số, TD(0) tới điểm cố định."
    - "Sarsa học giá trị thăm dò; Q-learning đủ bộ ba, có thể phân kỳ."
    - "Định lý cần trạng thái hữu hạn; đặc trưng giới hạn sai số và chính sách đạt được."
- **Số đếm:** đo 80; trần 80. Bốn mục đầu theo bản chấm toàn bài §6.3; mục năm theo bản chấm mạch 6 (vai trò của đặc trưng). Câu đủ chủ vị; không số (NT15). Cây điều kiện của bản chấm mạch 6 không vẽ: trùng lớp 2 của `L07-6-01`.
- **Ghi chú diễn giả:** Câu trả lời có điều kiện cho cả bài. Hàm có tham số dùng chung cho mỗi cập nhật lan sang mọi trạng thái có đặc trưng chung; sai số nhỏ nhất do đặc trưng quyết định. Với dữ liệu theo chính sách và đủ giả thiết, hai thuật toán dự đoán hội tụ, về hai điểm khác nhau. Trong điều khiển, Sarsa học giá trị của chính sách còn thăm dò; Q-learning học giá trị tham lam nhưng có đủ xấp xỉ hàm, bootstrap và học khác chính sách. Đủ ba yếu tố có thể gây phân kỳ, không buộc phân kỳ. Các định lý của bài giả thiết số trạng thái hữu hạn; trên không gian liên tục chúng không áp dụng nguyên văn. Nguồn: Sutton và Barto chương 9 đến 11; Tsitsiklis và Van Roy 1997; Melo, Meyn và Ribeiro 2008. (≈ 175 âm tiết)
- **Lý do:** NT11, NT15 (câu trả lời có điều kiện cho cả bài, nguồn ở ghi chú diễn giả). **Mục tiêu:** cả năm. **Liên kết:** ← bốn phương pháp; → câu hỏi tự kiểm tra.
- **Quyết định:** sửa (bản cũ trả lời theo từng mạch; vòng 1: bốn mục theo bản chấm toàn bài, thêm vai trò đặc trưng).

#### `L07-6-05` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F04.
- **Mặt trang:**
  - "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - `ol` (mỗi câu hiện dần):
    - "Hai trạng thái cùng nhóm gộp. Sau một cập nhật, dự đoán của chúng đổi giống hay khác?"
    - "Vì sao TD(0) bán gradient không là gradient của sai số giá trị? Nó tới điểm nào, dưới giả thiết nào?"
    - "Một robot học từ dữ liệu của chính sách cũ, dùng chung tham số, lấy cực đại làm mục tiêu. Bảo đảm của TD theo chính sách còn áp dụng không?"
- **Số đếm:** đo 80; trần 80. Câu 1 vận dụng lan cập nhật thay câu nhắc lại hàng 1 của `L07-6-02` (bản chấm mạch 6); câu 2 thêm giả thiết; câu 3 là tình huống mới (bản chấm toàn bài §6.4; quyết định điều phối).
- **Ghi chú diễn giả:** Câu 1: hai trạng thái có cùng đặc trưng nên cùng giá trị; cập nhật ở trạng thái này đổi giá trị trạng thái kia đúng bằng lượng nó đổi ở trạng thái vừa ghé, alpha nhân sai số. Câu 2 (câu "nó tới đâu" kiểm cả giả thiết): mục tiêu TD chứa $w$, cập nhật bán gradient bỏ đạo hàm qua mục tiêu, nên hướng trung bình là $\mathbf c$ trừ $\mathbf A$ nhân $w$, không phải gradient của sai số giá trị; với dữ liệu theo chính sách, $\mathcal S$ hữu hạn, các cột độc lập và bước học Robbins–Monro, nó tới điểm cố định TD. Câu 3: không; dữ liệu của chính sách cũ làm việc học khác chính sách, nên giả thiết theo chính sách của Định lý 07.19 bị vi phạm; robot có đủ ba yếu tố của bộ ba bất ổn, nên có thể phân kỳ. (≈ 185 âm tiết)
- **Lý do:** NT15 (mở bằng "Câu hỏi: trả lời và nêu kết quả đã dùng.", ba câu ngắn). **Mục tiêu:** 1, 3, 5. **Liên kết:** ← vấn đề trung tâm; → bài tập về nhà.
- **Quyết định:** sửa `F04` của dàn ý (vòng 1: câu 1 vận dụng, câu 3 tình huống mới).

#### `L07-6-06` Bài tập về nhà
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F05.
- **Mặt trang:**
  - bảng `Mạch | Bài trong ghi chú | Bài trong tệp bài tập` (mỗi bài xếp vào mạch cấp kiến thức cuối nó cần; tên mạch rút gọn như trang tiêu đề mạch):

    | Mạch | Bài trong ghi chú | Bài trong tệp bài tập |
    |---|---|---|
    | 2. Monte Carlo gradient | 07.2 | 07.7, 07.9, 07.10, 07.11, 07.12 |
    | 3. TD(0) bán gradient | 07.1, 07.3, 07.4 | 07.13 |
    | 4. Sarsa bán gradient | — | 07.8 |
    | 5. Q-learning bán gradient và bộ ba bất ổn | 07.5, 07.6 | 07.14, 07.15 |
  - "Ghi chú bài giảng · Bài tập" (hai liên kết xem tài liệu `material-viewer.html?doc=materials/lec-07/lecture-note.md&deck=lecture-07-xap-xi-ham.html` và `…exercises.md…`)
- **Số đếm:** đo 33; trần 80. Số bài theo bản đánh số mới của `exercises.md` (commit 87ff9ad). Bài 07.1 và 07.3 của ghi chú xếp vào mạch 3 vì câu (c) của 07.1 và câu (b) của 07.3 cần TD(0) bán gradient. Tên tệp deck theo người dựng.
- **Ghi chú diễn giả:** Bài 07.2, 07.4 và 07.8 có đề đổi số trên trang chiếu cuối các mạch 2, 3 và 4; bài 07.6 có lời giải, đổi số, ở cuối mạch 5. Bài 07.15 là bài lập trình: Q-learning bán gradient trên phản ví dụ Baird. Bài 07.14 dựng Sarsa kỳ vọng bán gradient từ mục tiêu kỳ vọng của Bài 06. Bài 07.5 cần cả mục tiêu Sarsa và mục tiêu cực đại, nên xếp vào mạch 5. (≈ 110 âm tiết)
- **Lý do:** NT15; `CLAUDE.md` của học phần (bảng `Mục | Bài tập` theo mạch cấp kiến thức cuối; liên kết xem tài liệu). **Mục tiêu:** cả năm. **Liên kết:** ← câu hỏi tự kiểm tra; → tài liệu.
- **Quyết định:** sửa `F05` của dàn ý (số mới; 07.1, 07.3 ở mạch 3; mục 7, lệch 16).

#### `L07-6-07` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`. Mã dàn ý F06.
- **Mặt trang:**
  - `ul`:
    - "Sutton và Barto (2018), *Reinforcement Learning: An Introduction*: §9.1–9.6, §9.8, §10.1, §11.1–11.3, §11.7, §16.2, §16.4, §16.5."
    - "Tsitsiklis và Van Roy (1997): hội tụ của TD tuyến tính. Szepesvári (2010), *Algorithms for Reinforcement Learning*: §4.3.2."
    - "Gordon (1996, 2001); Perkins và Precup (2003); Melo, Meyn và Ribeiro (2008): điều khiển với xấp xỉ hàm."
    - "Samuel (1959): cờ đam. Ipek và cộng sự (2008): DRAM. Bellemare và cộng sự (2013): Atari. Klein và Abbeel, CS188: xe đua."
  - dòng cuối: liên kết "Bài tiếp theo" tới deck kế tiếp (không ghi số hay tên bài trên mặt trang, `luat-co-dinh.md`).
- **Số đếm:** đo 77; trần 80 (trang tài liệu). Nguồn của ví dụ chung lên mặt trang (bản chấm mạch 6). Deck nguồn của dàn ý không lên mặt trang; nó có trong danh sách tài liệu của ghi chú bài giảng. "İpek" viết như ghi chú nếu phông có dấu; người dựng kiểm.
- **Ghi chú diễn giả:** Sutton và Barto chương 9 đến 11 là nguồn chính của dự đoán, điều khiển và bất ổn với xấp xỉ hàm; chương 16 cho các ứng dụng. Tsitsiklis và Van Roy chứng minh hội tụ của TD tuyến tính theo chính sách. Szepesvári dẫn kết quả có điều kiện cho Q-learning tuyến tính. Danh sách đầy đủ, có số trang, ở cuối ghi chú bài giảng, kể cả hai notebook thực hành. Bài sau dùng mạng sâu, có đủ ba yếu tố của bộ ba bất ổn. (≈ 125 âm tiết)
- **Lý do:** NT15, `CLAUDE.md` của học phần (trang cuối "Tài liệu tham khảo" với liên kết bài sau). **Mục tiêu:** khung. **Liên kết:** ← bài tập về nhà; → bài sau.
- **Quyết định:** sửa `F06` của dàn ý (thêm Gordon, Perkins và Precup, Melo và cộng sự; deck nguồn bỏ khỏi mặt trang; vòng 1: thêm Klein và Abbeel).

Thời lượng mạch 6: 8 phút (tiêu đề 0,5; sơ đồ neo 1,5; kết quả chính 1,5; bốn phương pháp 1,5; vấn đề trung tâm 1; câu hỏi tự kiểm tra 1; bài tập về nhà 0,5; tài liệu 0,5).

## 4. Mật độ

Số đếm trong các mục trang là số đo bằng `scratchpad/lec07/sb-sua/dem_mat_do.py` trên chuỗi mặt trang (cách đếm của `deck_lint.py`: âm tiết ngoài KaTeX, cộng một cho mỗi `$…$` nội dòng; trong ô bảng chỉ đếm chữ có chữ cái; tiêu đề, công thức hiển thị, khối mã và ghi chú diễn giả không đếm). Script không cộng nhãn hình; mọi nhãn hình, kể cả nhãn mới của mục "Hình cần sửa khi dựng", giữ ≤ 5 âm tiết. Người dựng đo lại bằng `deck_lint.py --course rl-plan` và sửa theo thứ tự NT30 → chuyển sang ghi chú diễn giả → tách. Bảng đo đầy đủ: `scratchpad/lec07/sb-sua/do-cuoi.txt`.

| Loại trang | Trần | Trang | Lớn nhất đo được |
|---|---:|---|---:|
| nội dung, có hay không có hình, kể cả "Bài tập …, lời giải" | 40 | mọi trang khác | 40 (`L07-4-06`, `L07-4-08`, `L07-5-07`, `L07-5-11`) |
| "Hội tụ: …", "Ý tưởng chứng minh: …" (trần của `deck_lint`, quyết định vòng 1) | 40 | `L07-2-12` 40, `L07-2-13` 39, `L07-3-08` 39, `L07-3-09` 39, `L07-4-09` 32, `L07-5-04` 32, `L07-5-06` 32 | 40 |
| mục tiêu, nội dung, so sánh, tổng kết, tài liệu, "Bài tập: …" không lời giải | 80 | `L07-1-03` 59, `L07-1-04` 41, `L07-2-16` 55, `L07-3-10` 73, `L07-3-12` 48, `L07-4-11` 66, `L07-5-08` 79, `L07-5-10` 76, `L07-6-01` 66, `L07-6-02` 80, `L07-6-03` 78, `L07-6-04` 80, `L07-6-05` 80, `L07-6-06` 33, `L07-6-07` 77 | 80 |

- Trung vị của 66 trang có đếm (trừ bìa và năm trang tiêu đề mạch `L07-2-00`…`L07-6-00`): 33 ≤ 33 (bản sửa vòng 2). Không trang nào vượt trần.
- Trang trần 40 sát trần (38–40): `L07-2-12`, `L07-4-06`, `L07-4-08`, `L07-5-07`, `L07-5-11` 40; `L07-1-08`, `L07-2-13`, `L07-3-05`, `L07-3-08`, `L07-3-09`, `L07-3-11`, `L07-4-05` 39; `L07-2-01`, `L07-3-07`, `L07-4-01`, `L07-4-07`, `L07-5-09` 38. Trang trần 80 sát trần: `L07-6-02`, `L07-6-04`, `L07-6-05` 80, `L07-5-08` 79. Nếu `deck_lint.py` đếm cao hơn, câu nối hay dòng giải thích chuyển sang ghi chú diễn giả trước.
- Trung vị đúng đích: 30 trang ≤ 32 và bốn trang bằng 33 (`L07-1-07`, `L07-5-03`, `L07-5-05`, `L07-6-06`). Một trang ≤ 33 tăng quá 33 khi dựng thì trung vị vượt 33; khi đó cắt một dòng ở trang 33 đó hoặc ở một trang 34–35.
- Giới hạn khác: ≤ 4 mục danh sách (TB13; `L07-6-04` có bốn mục), ≤ 2 công thức hiển thị (TB12; khối `aligned` tính một), ≤ 1 hộp chữ. TB11 (≤ 4 ký hiệu nội dòng): chấp nhận ở bảng chạy tay và bảng tổng kết (quyết định điều phối vòng 1, điểm 4); trang chữ vượt TB11 người dựng đo và chuyển ký hiệu sang công thức hiển thị nếu còn chỗ.
- Listing: `L07-2-09`, `L07-3-04`, `L07-4-06`, `L07-5-02`, mỗi listing một trang riêng (TB14); số đếm chỉ tính chữ ngoài khối mã.

## 5. Hình theo trang

Mọi hình ở `img/lec-07/`, đã vẽ xong (đợt 2, `scratchpad/lec07/hinh/danh-sach.md`, mục "Đợt 2"). Tên tệp và độ rộng dưới đây là tên và độ rộng deck dùng; ở độ rộng này chữ hiển thị nhỏ nhất 15,1 px. Cột "Trạng thái": "có" là dùng nguyên; "sửa nhãn", "thêm nhãn" là việc ở mục "Hình cần sửa khi dựng".

| Trang | Hình | Rộng (px) | Mã | Trạng thái |
|---|---|---:|---|---|
| `L07-1-04` | `anchor-two-rows-out-deck.svg` | 820 | H6 | có; kiểm nhãn |
| `L07-1-05` | `lookup-coverage-deck.svg` | 820 | H7 | có; sửa nhãn |
| `L07-1-07` | `racing-feature-deck-base.svg` + `racing-feature-deck-l1.svg`, `racing-feature-deck-l2.svg` (`figure.trace-stack`) | 560 | H8 | có; sửa nhãn |
| `L07-1-09` | `applications-groups-deck.svg` | 820 | H9 | có; sửa nhãn |
| `L07-2-02` | `feature-columns-deck.svg` | 820 | H3 | có; sửa nhãn |
| `L07-2-03` | `shared-parameter-effect.svg` | 820 | H10 | có |
| `L07-2-04` | `visit-distribution-deck-base.svg` + `visit-distribution-deck-l1.svg`, `visit-distribution-deck-l2.svg` (`figure.trace-stack`) | 640 | H11 | có; sửa nhãn |
| `L07-2-06` | `two-weightings-deck.svg` | 820 | H12 | có |
| `L07-2-07` | `ve-curve-deck.svg` | 720 | H13 | có |
| `L07-2-08` | `visit-distribution-deck-bar.svg` | 560 | H11b | có; sửa nhãn |
| `L07-2-14` | `ve-curve-deck-split.svg` | 640 | H13b | có; thêm nhãn |
| `L07-3-01` | `target-times-deck.svg` | 820 | H4 | có |
| `L07-3-03` | `semi-full-gradient-deck-l1.svg`, `semi-full-gradient-deck-l2.svg` (hai ảnh đầy đủ thay nhau, không chồng) | 720 | H14 | có; sửa nhãn |
| `L07-3-07` | `projected-bellman-deck-base.svg` + `projected-bellman-deck-l1.svg`, `projected-bellman-deck-l2.svg` (`figure.trace-stack`) | 720 | H15 | có; sửa nhãn |
| `L07-3-08` | `td-pull-deck.svg` | 720 | H16 | có; sửa nhãn |
| `L07-3-11` | `ve-curve-deck-td.svg` | 640 | H13c | có; thêm nhãn |
| `L07-4-01` | `v-vs-q-deck.svg` | 640 | H17 | có |
| `L07-4-02` | `pair-features-example-deck.svg` | 720 | H5 | có; thêm nhãn |
| `L07-4-03` | `flappy-bars-deck.svg` | 640 | H18 | có; sửa nhãn |
| `L07-4-04` | `greedy-classes-deck.svg` | 720 | H19 | có; thêm nhãn |
| `L07-4-05` | `pair-update-deck.svg` | 560 | H5b | có |
| `L07-4-09` | `sarsa-consistency-deck.svg` | 900 | H20 | có |
| `L07-5-01` | `max-vs-sarsa-deck.svg` | 640 | H21 | có; sửa nhãn |
| `L07-5-02` | `order-sarsa-q-deck.svg` (cột phải, dưới listing) | 520 | H22 | có |
| `L07-5-03` | `wch-split-deck.svg` | 420 | H23 | có; sửa nhãn |
| `L07-5-04` | `sarsa-consistency-deck-q.svg` | 900 | H20b | có |
| `L07-5-05` | `two-state-offpolicy-deck-base.svg` + `two-state-offpolicy-deck-l1.svg`, `two-state-offpolicy-deck-l2.svg` (`figure.trace-stack`) | 760 | H2 | có; sửa nhãn |
| `L07-5-06` | `two-state-push-pull-deck.svg` | 640 | H24 | có; thêm nhãn |
| `L07-5-07` | `deadly-triad.svg` | 680 | H25 | có |
| `L07-6-01` | `anchor-two-rows-summary-base.svg` + `anchor-two-rows-summary-l1.svg`, `-l2.svg`, `-l3.svg` (`figure.trace-stack`) | 900 | H1 | có; sửa nhãn |

- Bảng HTML (không vẽ hình): `L07-1-06`, `L07-1-07`, `L07-2-10`, `L07-3-05`, `L07-3-10`, `L07-4-07`, `L07-5-03`, `L07-5-08`, `L07-5-11`, `L07-6-02`, `L07-6-03`, `L07-6-06`.
- Mạch nội dung nào cũng có ít nhất một hình (NT29): mạch 2 bảy hình, mạch 3 năm hình, mạch 4 sáu hình, mạch 5 bảy hình.
- Tệp của ghi chú, deck không dùng (ghi chú dd21883 giữ nguyên): `anchor-two-rows-deck.svg`, `applications-linear-deck.svg`, `racing-feature-deck.svg`, `visit-distribution-deck.svg`, `semi-full-gradient-deck.svg`, `projected-bellman.svg`, `pair-features-deck.svg`, `two-state-offpolicy.svg`.
- Không dùng trên deck: `tabular-vs-parametric.svg`, `chapter-map.svg`, `five-state-features.svg`, `chain-strip-dc.svg`, `two-state-features.svg`, `control-loop.svg`, `mc-update-vector.svg`, `feature-domains.svg`, `linear-pipeline.svg`. Bản thu nhỏ `anchor-two-rows-l2…l5.svg` không vẽ (mục 1.11).

## 6. Số trang và thời lượng

| Mạch | Trang | Phút |
|---|---:|---:|
| 1. Mở đầu | 10 | 14 |
| 2. Hàm giá trị tuyến tính và Monte Carlo gradient | 17 | 30 |
| 3. TD(0) bán gradient và điểm cố định TD | 13 | 26 |
| 4. Sarsa bán gradient: điều khiển với giá trị hành động tuyến tính | 12 | 22 |
| 5. Q-learning bán gradient và bộ ba bất ổn | 12 | 20 |
| 6. Tổng kết | 8 | 8 |
| **Tổng** | **72** | **120** |

72 ≤ 72 (NT-RL-14). Không còn dự phòng: một trang tách thêm phải đi kèm một trang gộp (ứng viên gộp: `L07-2-14` vào `L07-2-12`; `L07-6-05` vào `L07-6-04`).

## 7. Lệch so với dàn ý

1. Mục tiêu học tập: năm dòng viết lại theo NT34 (động từ + đối tượng, ≤ 12 âm tiết) và bảng mục tiêu → trang → bài tập ở mục 1.3, cột bài tập theo dòng "Mức độ:" của `exercises.md`.
2. "Vấn đề trung tâm" (A05) đặt cuối mạch 1 (`L07-1-10`), sau ứng dụng, như deck 04–06.
3. "Hai bài toán của bài" (A08) là `L07-1-06`, đặt trước xe đua (A07, `L07-1-07`) vì `order_check.py` đòi `bai-toan` trước `vi-du`: bảng hai hàng dự đoán, điều khiển; Định nghĩa 07.2 đầy đủ ở `L07-4-01`; quan hệ "bảng $V$ là trường hợp riêng của hàm tuyến tính với chỉ thị trạng thái, $d=\lvert\mathcal S\rvert$" (không phải phi ví dụ) sang `L07-2-02`.
4. Khóa của B00, C00, E00, F00 sửa để mỗi khóa nêu một kiến thức có được và không mạnh hơn ghi chú (E00: "đủ ba yếu tố có thể gây phân kỳ, nhưng không buộc phân kỳ", "mỗi cách tránh bộ ba có giới hạn riêng"; F00: Monte Carlo gradient không gọi là bán gradient).
5. Phi ví dụ của sai số giá trị (B06, `L07-2-06`) là trọng số đều, $\overline{\mathrm{VE}}$ 7,60 so với 13,20 tại $w=0$; phi ví dụ sai số lớn nhất của dàn ý sang ghi chú diễn giả vì nó đổi cả ba thuộc tính. Nghiệm cực tiểu (B07) ở `L07-2-07`, đúng thứ tự dàn ý.
6. Đánh giá Monte Carlo gradient tách: `L07-2-12` (hội tụ, B12, giả thiết đủ) và `L07-2-14` (chi phí của B12, hai loại sai số của Nhận xét 07.13 trong B13, giới hạn có số mở mạch 3).
7. C06 (trường hợp riêng: đặc trưng chỉ thị) gộp vào listing `L07-3-04` thành câu "Đặc trưng chỉ thị cho lại TD(0) dạng bảng."
8. Thêm `L07-4-03` (ứng dụng của bài toán 2): `order_check.py` đòi `ung-dung` cho mỗi bài toán.
9. Câu hỏi mạch 4 (D09) đổi: `L07-4-04` đã in "$\pi_1$ tối ưu nằm ngoài lớp này", nên câu hỏi mới hỏi điều kiện nhất quán của điểm quanh $\pi_{\mathrm{nh}}$ (mục 1.9).
10. Bài tập mạch 4 (D10) là Bài tập 07.8 của `exercises.md` (Monte Carlo cho điều khiển với xấp xỉ hàm); Bài tập 07.5 của ghi chú cần mục tiêu cực đại, nên xếp vào dòng mạch 5 của `L07-6-06`.
11. `L07-5-05` in hệ số $\tfrac98$ ($\gamma=\tfrac34$), nên bài tổng hợp `L07-5-10` đổi số so với Bài tập 07.6: (a) $\gamma=\tfrac9{10}$, (b) $w>100$, (d) chỉ hỏi yếu tố mất ở (c); `L07-5-06` không tính $\mathbf A=\tfrac74$ (câu (c)).
12. Câu hỏi mạch 5 (E09) đổi: bảng `L07-5-08` đã in cờ ba yếu tố của các thuật toán đối chiếu; câu mới hỏi kết luận đúng về Q-learning bán gradient trên xe đua, phương án sai "đủ bộ ba nên phân kỳ" bị bác bằng `L07-5-04` (mục 1.9).
13. Bảng `L07-5-08`: cột "Dùng chung tham số"; hàng Monte Carlo gradient là đối chiếu thêm (thiếu hai yếu tố), sau đường phân cách; hàng Baird và liên hệ DQN ở ghi chú diễn giả; dòng Flappy Bird sơ bộ lên mặt trang; hàng Q-learning bán gradient không in (câu hỏi `L07-5-09`).
14. Sơ đồ neo đủ khối của tổng kết (F00) chuyển sang trang riêng `L07-6-01`; trang tiêu đề mạch 6 chỉ có `h2` và khóa (NT-RL-18).
15. Trang khung chung (A10) bỏ: khung $w\leftarrow w+\alpha[Y-\hat v]x$ có ở `L07-2-08`, `L07-3-02`, công thức của `L07-6-01` và dòng đầu `L07-6-03`.
16. Số bài tập theo `exercises.md` commit 87ff9ad (07.8 ↔ S–B 10.1, 07.9–07.12 ↔ S–B 9.2, 9.3, 9.5, 9.6, 07.13 ↔ S–B 11.4); Bài tập 07.1, 07.3 của ghi chú xếp vào mạch 3 vì cần TD(0) bán gradient.
17. Tổng số trang 72 (dàn ý 70): thêm `L07-2-14`, `L07-4-03`, `L07-6-01`; bỏ A10. Mạch 4 có 12 trang (dàn ý 11), mạch 6 có 8 (dàn ý 7). Danh sách 72 mã ở mục 7.1 là chuẩn.
18. Tiêu đề "Hội tụ: …" cho `L07-4-09`, `L07-5-04` (dàn ý: "Điểm dừng …"), "Ý tưởng chứng minh: …" cho `L07-5-06` (dàn ý: "Vì sao mảnh này phân kỳ"), cùng khuôn với mạch 2, 3; trần 40 như mọi trang "Hội tụ:".
19. `L07-5-05` đổi tiêu đề thành "Phân kỳ khi dự đoán bằng TD(0) khác chính sách" và thêm $w_0\ne0$, bước học hằng (Mệnh đề 07.28): phản ví dụ là bài toán dự đoán, không phải lần chạy Q-learning.
20. Câu hỏi và bài tập trên trang không hỏi lại số đã in (vòng 1): `L07-2-15` hỏi điểm tới của lần ghé đầu ($-\tfrac{144}{85}$); `L07-2-16` chỉ giữ phần mới của Bài tập 07.2; `L07-3-11` so sánh $\overline{\mathrm{VE}}$ tại $w_{\mathrm{TD}}$ với cực tiểu. Trang bài tập không mang nhãn "Câu hỏi:"; mỗi mạch đúng một "Câu hỏi:".
21. Tổng kết (vòng 1): `L07-6-01` lớp 2 vẽ ba ô của bộ ba thay điểm dừng; `L07-6-02` thêm hàng lan cập nhật (Mệnh đề 07.5) và ghi hai điều kiện dừng thay $\Sigma_\mu^{-1}z_\mu$, $\mathbf A^{-1}\mathbf c$; `L07-6-04` năm mục; `L07-6-05` câu 1 vận dụng lan cập nhật, câu 3 là tình huống robot.

### 7.1 Bảng mã

| Mã dàn ý | Trang | Mã dàn ý | Trang | Mã dàn ý | Trang |
|---|---|---|---|---|---|
| A01 | `L07-1-01` | B11 | `L07-2-11` | D04 | `L07-4-05` |
| A02 | `L07-1-02` | B12 | `L07-2-12` | D05 | `L07-4-06` |
| A03 | `L07-1-03` | B13 | `L07-2-13`, `L07-2-14` | D06 | `L07-4-07` |
| A04 | `L07-1-04` | B14 | `L07-2-15` | D07 | `L07-4-08` |
| A05 | `L07-1-10` | B15 | `L07-2-16` | D08 | `L07-4-09` |
| A06 | `L07-1-05` | C00 | `L07-3-00` | D09 | `L07-4-10` |
| A07 | `L07-1-07` | C01 | `L07-3-01` | D10 | `L07-4-11` |
| A08 | `L07-1-06`, `L07-1-08` | C02 | `L07-3-02` | — | `L07-4-03` (mới) |
| A09 | `L07-1-09` | C03 | `L07-3-03` | E00–E11 | `L07-5-00`–`L07-5-11` |
| A10 | bỏ | C04, C06 | `L07-3-04` | F00 | `L07-6-00`, `L07-6-01` |
| B00 | `L07-2-00` | C05 | `L07-3-05` | F01 | `L07-6-02` |
| B01 | `L07-2-01` | C07 | `L07-3-06` | F02 | `L07-6-03` |
| B02 | `L07-2-02` | C08 | `L07-3-07` | F03 | `L07-6-04` |
| B03 | `L07-2-03` | C09 | `L07-3-08` | F04 | `L07-6-05` |
| B04 | `L07-2-04` | C10 | `L07-3-09` | F05 | `L07-6-06` |
| B05 | `L07-2-05` | C11 | `L07-3-10` | F06 | `L07-6-07` |
| B06 | `L07-2-06` | C12 | `L07-3-11` | | |
| B07 | `L07-2-07` | C13 | `L07-3-12` | | |
| B08 | `L07-2-08` | D00 | `L07-4-00` | | |
| B09 | `L07-2-09` | D01 | `L07-4-01` | | |
| B10 | `L07-2-10` | D02, D03 | `L07-4-02`, `L07-4-04` | | |

## 8. Điểm chưa chắc

1. Bản thu nhỏ sơ đồ neo trên trang tiêu đề mạch không vẽ (NT-RL-18 chỉ cho `h2` và khóa, như deck 01–06; đề xuất của bản chấm bị bác theo quyết định điều phối vòng 1).
2. Thuật ngữ tiếng Anh đặt trong tiêu đề ở nhiều trang (`L07-2-01`, `L07-2-04`, `L07-2-05`, `L07-3-02`, `L07-3-06`, `L07-3-07`, `L07-3-09`, `L07-4-02`, `L07-5-07`) để không tăng số đếm; VP-RL-11 đòi "ở lần đầu trên trang nội dung", tiêu đề là một phần của trang, nhưng người rà có thể đòi đặt trong thân.
3. Trang chữ có thể vượt TB11 (≤ 4 ký hiệu nội dòng): `L07-2-15`, `L07-2-16`, `L07-3-07`, `L07-3-09`, `L07-3-12`, `L07-5-05`, `L07-5-10`; bảng chạy tay và bảng tổng kết được miễn (quyết định vòng 1, điểm 4).
4. NT26 (vòng 2): `L07-5-06` dùng $s_2\to\varnothing$, `L07-5-10` ghi "tổng theo các chuyển $s\to s'$" bằng chữ ngoài công thức; `L07-4-07` ghi chỉ số $\mathrm{nh}$ dưới ngoặc. Không còn chữ Việt trong `\text{}` ở mặt trang.
5. Số mới của vòng 2 kiểm bằng `so_v2.py` (cùng thư mục): $\tfrac14\cdot6+\tfrac14\cdot2=2$, $\mathbb E[x'\mid\mathrm M]=\tfrac54$, $\overline{\mathrm{VE}}(w_{\mathrm{TD}})=\overline{\mathrm{VE}}(w_{\mathrm{MC}})+\tfrac74(w_{\mathrm{TD}}-w_{\mathrm{MC}})^2\approx6{,}546$, tỉ số $\tfrac{76}{75}$, hai lượt TD/Monte Carlo trước chuyển cuối ($\tfrac98$ với $-\tfrac{15}{16}$; $-\tfrac{29}8$ với $-\tfrac{117}{32}$), hàng Sarsa $\tfrac34w_{\mathrm{ch}}-\tfrac18w_{\mathrm{nh}}=\tfrac78$, hàng Q-learning $\tfrac58w_{\mathrm{ch}}=\tfrac78\Rightarrow\tfrac75$, câu (c) của `L07-5-10` với $\gamma=\tfrac34$: $\mathbf A=\tfrac74$, hệ số $\tfrac9{16}$; $37{,}23-6{,}46=30{,}77$. Số mới cần kiểm ở lượt rà độ chính xác (script ở `scratchpad/lec07/sb-sua/`): `so_mach2.py` ($-\tfrac{144}{85}$, $\tfrac{56628}{7225}$, $\overline{\mathrm{VE}}(-5)$ và hai phần của nó, $\kappa=\tfrac7{16}$); `so_mach3.py` ($\tfrac38$, $c-\mathbf Aw$ tại $w=-2$ là $\tfrac{17}{16}$, $\mathbf Aw_{\mathrm{MC}}=-\tfrac{15}{17}$, $\tfrac{331056}{50575}$, $\tfrac{76}{75}$); `so_mach4.py` (giá trị cặp với $w=(1;-1)$, $\alpha x(\mathrm M)^2=\tfrac14$, $\alpha x(\mathrm N)^2=1$, ba điểm cố định Sarsa); `so_mach5.py` ($\tfrac{743}{729}$, $\tfrac{21}8$, $\tfrac{17}8$, $\tfrac{33}{32}$, $\tfrac{51}{64}$, $\tfrac3{32}$, $\tfrac98$, $\tfrac94$, $\tfrac65$, $(\tfrac98)^{39}\approx98{,}8$, $(\tfrac98)^{40}\approx111{,}2$, $\mathbf A=-\tfrac14+2=\tfrac74$, $\tfrac9{16}$). Số chạy tay của `L07-5-03` và điểm cố định Q-learning $(\tfrac75;-\tfrac{19}{36})$, $(\tfrac54;-\tfrac{179}{112})$ chép từ Ví dụ 07.17, 07.18.
6. `L07-5-03` có bảy cột; ở 390 px bảng phải cuộn ngang trong khung. Người dựng đo.
7. Trang đúng ở trần: trần 40 `L07-2-12`, `L07-4-06`, `L07-4-08`, `L07-5-07`, `L07-5-11`; trần 80 `L07-6-02`, `L07-6-04`, `L07-6-05`. Người dựng đo lại bằng `deck_lint.py` trước khi thêm chữ.
8. Tên tệp deck (`lecture-07-xap-xi-ham.html`) trong liên kết `L07-6-06` theo người dựng.
9. Dòng "Mức độ:" của `exercises.md` dẫn bảy mục tiêu của ghi chú; deck có năm dòng. Bảng mục 1.3 cho ánh xạ; 07.9, 07.10 không ghi số mục tiêu (dẫn mục Đọc thêm), nên xếp theo nội dung vào dòng 1.

## 9. Khung khái niệm (NT-RL-19)

| Khái niệm | Tầng | Trang | Ví dụ | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Liên hệ thực tế (nguồn) |
|---|---|---|---|---|---|---|
| hàm giá trị tuyến tính | đầy đủ | `L07-1-07`, `L07-2-01`–`L07-2-03` | $x=(1;2)$: $\hat v(\mathrm N,w)=2w$; đặc trưng chỉ thị; gộp trạng thái | $\max(0;w\,x(s))$ (không tuyến tính theo $w$), `L07-2-02` | bảng tra và gộp trạng thái là trường hợp riêng | notebook Lunar Lander, Fourier $d=156$ (`L07-1-09`); cờ đam của Samuel |
| vector đặc trưng | gọn | `L07-2-01`, `L07-2-02` | mức nóng $(1;2)$; chỉ thị của từng trạng thái | đặc trưng đổi khi học (vi phạm điều kiện cố định), `L07-2-01` | hàng của $\Phi$ | ô xếp 32 lưới của bộ điều khiển DRAM (`L07-4-03`) |
| khái quát hóa | gọn | `L07-1-08`, `L07-2-03` | cập nhật ở Mát đổi $\hat v(\mathrm N)$ thêm $\tfrac78$ | đặc trưng chỉ thị: không lan | hệ quả của tham số dùng chung | Lunar Lander: $1\,896$ trên $9\,216$ ô (`L07-1-05`) |
| phân bố ghé theo lượt $\mu$ | gọn | `L07-2-04`, `L07-2-08` | $\eta=(6;2)$, $\mu=(\tfrac34;\tfrac14)$ | trọng số đều $(\tfrac12;\tfrac12)$, `L07-2-06` | trọng số của $\overline{\mathrm{VE}}$ và của $D$ | — |
| sai số giá trị $\overline{\mathrm{VE}}$ | đầy đủ | `L07-2-05`–`L07-2-07` | $\overline{\mathrm{VE}}(0)=\tfrac{2196}{289}$, $\overline{\mathrm{VE}}(w_{\mathrm{MC}})=\tfrac{13068}{2023}$ | cân đều ($\tfrac{3816}{289}$ tại $w=0$), `L07-2-06`; sai số lớn nhất ở ghi chú diễn giả | Monte Carlo gradient cực tiểu nó; TD không | Ví dụ 9.1 của Sutton và Barto (ghi chú diễn giả) |
| cập nhật bán gradient | đầy đủ | `L07-3-01`–`L07-3-03`, `L07-3-10` | $\delta_1x(\mathrm N)=\tfrac12$ | $-\nabla\tfrac12\delta_1^2=\tfrac38$ (lấy đạo hàm qua mục tiêu), `L07-3-03` | khung của TD, Sarsa, Q-learning với xấp xỉ hàm; Monte Carlo gradient là gradient thật | cờ đam của Samuel; notebook Lunar Lander |
| điểm cố định TD, toán tử Bellman chiếu | gọn | `L07-3-06`–`L07-3-08` | $w_{\mathrm{TD}}=-\tfrac{36}{35}$, hướng $c-\mathbf Aw=-\tfrac{35}{32}(w-w_{\mathrm{TD}})$ | $\Pi v_\pi=\Phi w_{\mathrm{MC}}$ ($\mathbf Aw_{\mathrm{MC}}=-\tfrac{15}{17}\ne\mathbf c$), `L07-3-07` | nghiệm của $\mathbf Aw=\mathbf c$; LSTD | Lunar Lander: LSTD (ghi chú diễn giả) |
| đặc trưng của cặp | gọn | `L07-4-01`–`L07-4-04` | $e_a\otimes x(s)$ với $w=(1;-1)$ | $(1;2)$ cho cặp (Nóng, nhanh) (khối chậm khác 0), `L07-4-02`; $\pi_1$ ngoài lớp tham lam, `L07-4-04` | bảng $Q$ là trường hợp riêng với chỉ thị cặp | Flappy Bird và bộ điều khiển DRAM (bảng ứng dụng và hình số ống trung bình `L07-4-03`) |
| điểm dừng nhất quán | gọn | `L07-4-09`, `L07-4-10`, `L07-5-04` | giả sử $\pi_{\mathrm{ch}}$: $(\tfrac{743}{729};-\tfrac{215}{243})$ cho lại $\pi_{\mathrm{ch}}$ | giả sử $\pi_{\mathrm{nh}}$: tham lam theo nghiệm là $\pi_{\mathrm{ch}}$, `L07-4-10` | nhất quán chưa là hội tụ | — |
| bộ ba bất ổn | đầy đủ | `L07-5-05`–`L07-5-09` | mảnh hai trạng thái | Q-learning dạng bảng; TD(0) theo chính sách (mỗi hàng thiếu đúng một yếu tố); Monte Carlo gradient là đối chiếu thêm | lý do của các giả thiết theo chính sách; có thể gây phân kỳ, không buộc phân kỳ | Flappy Bird sơ bộ: $\lVert w\rVert$ của Q-learning tới $1\,895{,}1$ (`L07-5-08`) |
| gộp trạng thái, ô xếp, Fourier, phản ví dụ Baird | phụ | `L07-2-02`, `L07-1-09`, ghi chú diễn giả `L07-5-08` | — | — | — | — |
| lần ghé, mục tiêu TD, ε-tham lam, chính sách hành vi và đích | nhắc lại | `L07-1-02`, `L07-3-01`, `L07-4-06`, `L07-5-04` | — | — | — | — |

## Hình cần sửa khi dựng

Mọi hình đã có (mục 5). Dưới đây chỉ còn các sửa nhãn do bản chấm storyboard vòng 2 và bản sửa này đặt ra; mỗi mục ghi tệp, chỗ sửa và chữ mới. Nhãn mới ≤ 5 âm tiết, cùng cỡ chữ gốc của tệp; sửa xong đo lại chữ hiển thị ≥ 15 px ở độ rộng mục 5. Dòng "hình:" của mục trang đã ghi theo bản sau khi sửa.

**Mạch 1**
- **H6** `anchor-two-rows-out-deck.svg`: kiểm hình nhỏ hàng "Điều khiển" có hai ô giá trị tách rời "$\hat q$ chậm", "$\hat q$ nhanh"; nếu đang là một ô, tách làm hai.
- **H7** `lookup-coverage-deck.svg`: "1 958 lượt kết thúc" → "1 958 lượt kết thúc thật" (phân biệt với lượt bị cắt).
- **H8** `racing-feature-deck-base.svg`: nút Quá nhiệt ghi thêm "kết thúc"; `racing-feature-deck-l1.svg`, `-l2.svg`: dưới mỗi mũi tên của dải lượt ghi hành động "nh" hoặc "ch" như bảng chạy tay `L07-4-07`.
- **H9** `applications-groups-deck.svg`: hàng Lunar Lander và Flappy Bird ghi nguồn "Bài thực hành" thay chỗ năm và tác giả.

**Mạch 2**
- **H3** `feature-columns-deck.svg`: tiêu đề cột "Chỉ thị" → "Chỉ thị trạng thái", "Gộp" → "Gộp trạng thái".
- **H11** `visit-distribution-deck-l2.svg` và **H11b** `visit-distribution-deck-bar.svg`: nhãn thanh tám ô "số bước trung bình" → "trung bình nhiều lượt".
- **H13b** `ve-curve-deck-split.svg`: cạnh đoạn "(2)" ghi "30,77" ($37{,}23-6{,}46$).

**Mạch 3**
- **H14** `semi-full-gradient-deck-l1.svg`, `-l2.svg`: thêm "trước khi nhân bước học" cạnh hai mũi tên hướng; ở `-l2`, "hướng giảm đầy đủ" → "hướng giảm của $\tfrac12\delta_1^2$".
- **H15** `projected-bellman-deck-l2.svg`: trong ô phóng to, "−1,029", "−0,807" → "$w=-1{,}029$", "$w=-0{,}807$".
- **H16** `td-pull-deck.svg`: "hướng = 0" → "hướng trung bình = 0".
- **H13c** `ve-curve-deck-td.svg`: đoạn đứng giữa hai mức 6,46 và 6,55, nhãn "tăng 1,3 %".

**Mạch 4**
- **H5** `pair-features-example-deck.svg`: đầu hai cột ghi "$e_{\mathrm{ch}}=(1;0)$", "$e_{\mathrm{nh}}=(0;1)$"; cạnh ô Nóng, nhanh đặt ô gạch "$(1;2)$" với thành phần 1 khoanh đỏ (phi ví dụ của mặt trang).
- **H18** `flappy-bars-deck.svg`: trục "số ống" → "số ống trung bình"; "một lần chạy" → "một lần huấn luyện".
- **H19** `greedy-classes-deck.svg`: đầu mỗi hàng ghi tên chính sách "$\pi_{\mathrm{ch}}$", "$\pi_{\mathrm{nh}}$", "$\pi_{\mathrm{deu}}$"; hàng đối chiếu giữ "$\pi_1$ tối ưu".

**Mạch 5**
- **H21** `max-vs-sarsa-deck.svg`: hai nhánh "chậm 5/4", "nhanh 1" → "chậm $2\cdot\tfrac58=\tfrac54$", "nhanh $2\cdot\tfrac12=1$".
- **H23** `wch-split-deck.svg`: hai mũi tên ghi lý do "Q: dùng 5/8 (chậm)", "Sarsa: dùng −5 (nhanh)".
- **H2** `two-state-offpolicy-deck-l1.svg`: trên chuyển nét đứt ra khỏi $s_2$, cạnh "không cập nhật", thêm "hành vi đi, đích không chọn".
- **H24** `two-state-push-pull-deck.svg`: hàng dưới ghi "nếu học theo chính sách".

**Mạch 6**
- **H1** `anchor-two-rows-summary-l2.svg`: chú thích lề trái ô đầu của bộ ba "xấp xỉ hàm" → "tham số dùng chung" (cùng tên với mặt trang `L07-6-04`).
