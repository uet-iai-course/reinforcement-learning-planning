# Storyboard Bài 05: Dự đoán phi mô hình

- **Deck:** `2627-1/lecture-05-du-doan-phi-mo-hinh.html` (dựng lại toàn bộ theo NT-RL-14; tên tệp giữ, `data-slide-id` cũ bỏ theo NT-RL-15(g)).
- **Nguồn nội dung duy nhất:** ghi chú `materials/lec-05/lecture-note.md` (bản đã sửa Nhận xét 05.24, commit `4afc7bb`) (P1). Số liệu: dàn ý mục 3, `scratchpad/lec05/so-moi.md`, `scratchpad/lec05/g1c/kiem-so-lieu.md` (0 dòng lệch). Bài tập: 05.1–05.6 ở ghi chú; 05.7–05.15 ở `exercises.md`, bản đã chốt (commit `db89d39`; 05.9(d) dùng lượt 3 rồi lượt 1, kết quả $(\tfrac{15}8;-\tfrac94)$; 05.12(c) dùng lượt 3) (chỉ đọc).
- **Quy tắc:** NT1–NT34, P1–P11, NT-RL-7–20, TB1–TB33 của `NGUYEN-TAC-HOC-PHAN.md`; `CLAUDE.md` của học phần, mục "Deck structure and content"; `tools/courses/rl-plan/luat-co-dinh.md`; yêu cầu chung của tác giả 2026-12-26/27 (bìa không luận điểm, khóa mạch là kiến thức thu được, khung khái niệm NT-RL-19, câu đủ nghĩa NT-RL-20, không mã nội bộ, không huy hiệu số, mọi tên được giải thích ở lần dùng đầu). Mọi chữ lên mặt trang và ghi chú diễn giả viết theo `no-ai-slop`, chế độ Edit.
- **Dàn ý:** `planning/lec-05/outline.md` (G1, đã chốt, kể cả "Chốt của điều phối viên"). Chỗ lệch dàn ý ở mục 7, bảng mã ở mục 7.1.
- **Số đếm:** cách đếm của `deck_lint.py` (âm tiết ngoài KaTeX, cộng 1 mỗi công thức nội dòng, cộng mọi âm tiết của nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, chữ trong `<pre>`, số trong ô bảng, ghi chú diễn giả không tính). Số "(đo)" ở mục 4 lấy từ `scratchpad/lec05/dem_mat_do.py` chạy trên tệp này; số trong từng mục trang là ước lượng. Trần theo NT-RL-20 (nới 2026-12-27): trang có hình trần 40 (nhắm 30), trang chữ trần 40, trang so sánh, mục tiêu, nội dung, tổng kết, tài liệu trần 80; trang "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50 (NT-RL-15(b)); trung vị deck ≤ 35.
- **Quy ước viết mục "Mặt trang":** `câu nối:` là câu nối ≤ 12 chữ (kết quả thừa hưởng, nhu cầu mới); `hộp:` một hộp nhấn; `hiển thị:` công thức hiển thị; `chú giải:` dòng `.formula-legend`; `bảng:` một bảng (hàng thụt bốn dấu cách); `hình:` một tệp SVG trong `img/lec-05/` với độ rộng đặt trên trang; `listing:` khối `pre.algo-listing` (→ là một TAB); "(hiện dần)" là `fragment`. Mọi chuỗi trong ngoặc kép lên mặt trang đúng chữ.
- **Số hiệu khối:** theo ghi chú (Định nghĩa 05.1 … Mệnh đề 05.27; Ví dụ 05.1 … 05.16); "(Định nghĩa 05.k)" hay "(Định lý 05.k)" tối đa một lần mỗi trang. Số của bài trước viết `02.k`, `03.k`, `04.k`.

## 1. Câu hỏi, bìa, mục tiêu, khung chung

### 1.1 Câu hỏi trung tâm

"Khi không biết hàm động lực mà chỉ có các lượt sinh theo một chính sách, ước lượng giá trị của chính sách đó thế nào?" (dàn ý 1.1; hộp "Câu hỏi:" ở `L05-1-10`, nhắc lại ở `L05-5-04` cùng câu trả lời có điều kiện). Vòng 2: câu dẫn của hộp ở hai trang viết "một chính sách cố định", theo Định nghĩa 05.1 (Codex toàn bài); câu hỏi trong hộp giữ nguyên lời của ghi chú (NT11), nên không thêm "trực tiếp".

### 1.2 Bìa (NT-RL-8, sửa 2026-12-26)

Bìa không có dòng luận điểm: `h3` "Học tăng cường và lập kế hoạch · Bài 05", `h1` "Dự đoán phi mô hình", tên trường, năm học (khuôn bìa deck 04). Ý trung tâm của bài ở trang "Vấn đề trung tâm" và ở ghi chú diễn giả của bìa.

### 1.3 Mục tiêu học tập (NT-RL-13, NT34)

Trang `L05-1-03`: "Sau bài này, sinh viên có thể:" rồi năm dòng, mỗi dòng ≤ 12 âm tiết, viết định tính (NT-RL-13). Dòng 1 và 5 đổi động từ "Tính" của dàn ý thành "Chứng minh", "Giải thích", vì NT-RL-13 cấm cụ thể hóa thành phép tính (mục 7, lệch 3). Vòng 1: dòng 1 mang năng lực "giải thích vì sao lợi tức sau lần ghé có kỳ vọng $v_\pi$" của mục tiêu 1 trong ghi chú (cổng NT); "Giải thích vì sao …" dài 13 âm tiết, nên dùng "Chứng minh"; việc phân biệt lần ghé đầu và mọi lần ghé ở ghi chú diễn giả của `L05-1-03`.

| # | Dòng trên trang | Âm tiết | Trang phục vụ | Bài tập |
|---|---|---:|---|---|
| 1 | Chứng minh lợi tức sau lần ghé có kỳ vọng $v_\pi$. | 11 | `L05-2-01`–`L05-2-05`, `L05-2-09` | 05.1; 05.7, 05.8 |
| 2 | Cập nhật bảng bằng Monte Carlo lần ghé đầu tiên. | 10 | `L05-2-06`–`L05-2-08`, `L05-2-10`–`L05-2-13`, `L05-2-20` | 05.2; 05.9 (câu (d) ở `L05-2-20`), 05.10 |
| 3 | Thực hiện cập nhật sai phân thời gian (temporal difference) TD(0). | 11 | `L05-3-02`–`L05-3-10` | 05.3; 05.11, 05.12 |
| 4 | So sánh độ chệch, phương sai và điều kiện hội tụ. | 11 | `L05-2-14`–`L05-2-19`, `L05-3-01`, `L05-3-11`–`L05-3-16` | 05.4; 05.13, 05.14, 05.15 |
| 5 | Giải thích hai nghiệm khi quét lại dữ liệu cố định. | 11 | `L05-1-08`, `L05-4-01`–`L05-4-15` | 05.5, 05.6 |

- Vòng 2: dòng 2 và dòng 5 viết lại để sinh viên hiểu trước khi học thuật ngữ "tăng dần", "theo lô" (Codex mạch 1; Codex toàn bài). Năm mục tiêu của ghi chú giữ nghĩa: mục tiêu 1 của ghi chú (liệt kê lần ghé, tính lợi tức, kỳ vọng $v_\pi(s)$) ở dòng 1; mục tiêu 2 ở dòng 2; mục tiêu 3 ở dòng 3; mục tiêu 4 ở dòng 4; mục tiêu 5 ở dòng 5. Điều kiện và cách làm ở ghi chú diễn giả của `L05-1-03`.
- Dòng 3 là lần đầu "TD" lên mặt trang: tên tiếng Việt đầy đủ trước, tiếng Anh trong ngoặc (VP-RL-11, rủi ro 10 của dàn ý). "Monte Carlo" là tên riêng của phương pháp, không cần chú tiếng Anh.
- Trang khung (bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm, tiêu đề mạch, mạch "Tổng kết") phục vụ cả bài; trang bài toán, ví dụ và ứng dụng của mạch 1 phục vụ mục tiêu 5 qua mốc mô hình đếm và cho dữ liệu của mọi mục tiêu.
- Mỗi mục tiêu có trang sinh viên làm đúng việc của động từ: dòng 1 ở `L05-2-04`, `L05-2-05` (mệnh đề và ý tưởng chứng minh) và câu hỏi tự kiểm tra; dòng 2 ở `L05-2-11`, `L05-2-12` (chạy tay); dòng 3 ở `L05-3-08`, `L05-3-09`; dòng 4 ở "Câu hỏi:" `L05-2-19`, `L05-3-15` và bài tập `L05-3-16` (05.14(a), theo `exercises.md`); dòng 5 ở `L05-4-05`, `L05-4-06`, "Câu hỏi:" `L05-4-12` và bài tổng hợp `L05-4-13`–`L05-4-15`.

### 1.4 Khung lý thuyết chung

- **Bài toán:** dự đoán phi mô hình: cho chính sách $\pi$ cố định và các lượt sinh theo $\pi$, không cho $p$, tìm bảng $V\approx v_\pi$ (Định nghĩa 05.1).
- **Đối tượng:** MDP hữu hạn có trạng thái kết thúc; lượt $S_0,A_0,R_1,\dots,S_T$; lợi tức $G_t$, $G_T=0$; bảng $V$ với $V=0$ ở trạng thái kết thúc; bộ đếm $N(s)$; mục tiêu cập nhật $Y$; bước học $\alpha$ hay $\alpha_n(s)$; sai số TD $\delta_t$; tập dữ liệu cố định $\mathcal D$; mô hình đếm $(\hat p,\hat r)$.
- **Giả thiết:** $\mathcal S$ hữu hạn; $\pi$ và luật của môi trường không đổi; dữ liệu theo chính sách; $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma<1$; Monte Carlo cần lượt kết thúc.
- **Chuỗi định nghĩa → kết quả → phương pháp:** $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ → lợi tức sau lần ghé có kỳ vọng $v_\pi(s)$ (Mệnh đề 05.4) → quy tắc cập nhật, trung bình mẫu là $\alpha_n=1/n$ (Định nghĩa 05.7, Mệnh đề 05.6) → MC-LẦN-GHÉ-ĐẦU, không chệch, hội tụ hầu chắc chắn (Định lý 05.12) → phương trình Bellman kỳ vọng → mục tiêu TD bootstrap, sai số TD (Định nghĩa 05.16, Mệnh đề 05.17) → kỳ vọng $(T_\pi V)(s)$, phương sai của mục tiêu lý tưởng, Robbins–Monro (Mệnh đề 05.20, Định lý 05.21, 05.23) → cập nhật theo lô, trung bình mẫu và ước lượng tương đương chắc chắn (Mệnh đề 05.26, 05.27).
- **Giới hạn:** Monte Carlo chờ hết lượt và mang phương sai của cả lợi tức; TD dựa vào tính Markov và có thể chệch khi bảng sai; cả hai chỉ đánh giá chính sách sinh dữ liệu; bảng cần mọi trạng thái được ghé đủ nhiều.
- Trên deck, khung nằm ở dòng "Nhắc lại:", "Ký hiệu:" của `L05-1-02`, "Giả thiết:" của `L05-1-02` (vòng 2: dòng giả thiết chung chuyển lên trang tiên quyết), sơ đồ neo `L05-1-04`, `L05-5-01` và hai bảng `L05-5-02`, `L05-5-03`. Trang "Khung chung" riêng (A09) bỏ (mục 7, lệch 2).

### 1.5 Ánh xạ NT-RL-14 (một bài toán, hai mạch cải tiến)

| Bước | Monte Carlo lần ghé đầu (mạch 2, vòng đủ) | TD(0) (mạch 3, vòng rút gọn có đánh giá) | Cập nhật theo lô (mạch 4, vòng rút gọn) |
|---|---|---|---|
| 1 bài toán | `L05-1-05` | — | — |
| 2 ví dụ, mốc thô | `L05-1-06`, `L05-1-07` (hai lượt), `L05-1-08` (đếm tần suất rồi giải hệ) | — | — |
| 3 ứng dụng có nguồn | `L05-1-09` | — | — |
| 4 tính chất | `L05-2-01`–`L05-2-05` | — | — |
| 9 giới hạn có số | — | `L05-3-01`: Monte Carlo đổi bảng sau bước thứ tư; dưới $\pi_1$ không cập nhật lần nào | `L05-4-01`: đổi thứ tự hai lượt, $V(\mathrm N)$ lệch $1{,}36$ |
| 5 ý tưởng + cập nhật tính tay | `L05-2-06`: $V(\mathrm M)=\tfrac74$, rồi $\tfrac58$; `L05-2-07`–`L05-2-09` | `L05-3-02`: $Y=2$, $\delta=2$, $V(\mathrm M)=1$; `L05-3-03`–`L05-3-06` | `L05-4-02`: $\Delta(\mathrm M)=7$, $V(\mathrm M)=\tfrac78$; `L05-4-03` |
| 6 listing + chạy tay | `L05-2-10`; `L05-2-11`, `L05-2-12` | `L05-3-07` (dòng đổi tô); `L05-3-08`, `L05-3-09` | `L05-4-04` (dòng đổi tô); `L05-4-05`, `L05-4-06` |
| 7 cài đặt | `L05-2-13` | `L05-3-10` (ba hàng hình) | câu chi phí ở `L05-4-04`; ghi chú diễn giả `L05-4-11` |
| 8 đánh giá | `L05-2-14`–`L05-2-18` | `L05-3-11`–`L05-3-14` | `L05-4-07`–`L05-4-11` |
| 10 câu hỏi, bài tập | `L05-2-19`, `L05-2-20` | `L05-3-15`, `L05-3-16` | `L05-4-12`; bài tổng hợp `L05-4-13`–`L05-4-15` (lời giải trên mặt trang) |

- **Vòng đủ** (Monte Carlo lần ghé đầu): ý tưởng với một cập nhật tính tay → định nghĩa quy tắc cập nhật, trường hợp riêng $\alpha_n=1/n$, mục tiêu Monte Carlo → listing tách ba thủ tục có tên → chạy tay hiện dần trên lượt 1, lượt 2 → "Cài đặt" (không mã, tên hàm khớp ghi chú) → hội tụ, phương sai, chi phí.
- **Vòng rút gọn** (TD(0), cập nhật theo lô): giới hạn có số của thuật toán trước → ý tưởng với một cập nhật tính tay, mở bằng câu "tương tự … nhưng …" → listing chỉ tô dòng đổi → chạy tay trên cùng hai lượt → đánh giá. TD(0) có thêm ba trang đánh giá (độ chệch, phương sai, hội tụ) và một trang so sánh, theo chốt "Mạch TD có bước đánh giá riêng" của điều phối viên.

### 1.6 Màu (NT32; chốt của điều phối viên, rủi ro 9)

| Macro | Lớp | Đại lượng | Màu |
|---|---|---|---|
| `\tA` | `term-a` | phần thưởng $r$, $R_{t+1}$, $r_\pi$, $\hat r$ | #B15A2B |
| `\tB` | `term-b` | $\gamma$ | #1565C0 |
| `\tC` | `term-c` | mục tiêu cập nhật $Y$, $Y_t$, $Y^*_t$ | #7B5EA7 |
| `\tD` | `term-d` | giá trị $V$, $v_\pi$, $\hat V$ | #00796B |

- $\alpha$, $\delta_t$, $\Delta$, $G_t$, $N(s)$, $p$, $P_\pi$, $\hat p$ không tô; $\alpha$ và $\delta_t$ được đánh dấu bằng `\underbrace` và hàng chú giải. Ở Bài 05 không công thức nào có $\pi(a\mid s)$ cạnh $Y$, nên `\tC` đổi nghĩa so với Bài 03–04 mà không trùng trên một trang (chốt 7).
- Màu không bao giờ là kênh duy nhất: mỗi số hạng có nhãn hay chú giải bằng chữ.
- Hình: hành động chậm nét liền, nhanh nét đứt, luôn kèm chữ; nền vàng #FFE9A8 đánh dấu phần đổi (lần ghé đầu, chuyển quan sát); ô đổi của bảng chạy tay dùng `td.trace-cell-changed`.
- KaTeX: không `\tag`, không chữ Việt trong `\text{}` (NT26); trạng thái và hành động chữ đứng: $\mathrm M$, $\mathrm N$, $\mathrm Q$, $\mathrm{ch}$, $\mathrm{nh}$, $\pi_{\mathrm{deu}}$, $\pi_1$, $\mathrm A$, $\mathrm B$.

### 1.7 Công thức trung tâm mỗi mạch (NT31, NT32)

| Mạch | Công thức | Số hạng có nhãn | Dòng thay số (ví dụ của mạch) | Trang |
|---|---|---|---|---|
| 2 | $V(s)\leftarrow\underbrace{\tD{V(s)}}_{(1)}+\underbrace{\alpha}_{(2)}\bigl[\underbrace{\underbrace{\tC Y}_{(3)}-\tD{V(s)}}_{(4)}\bigr]$ | (1) giá trị cũ; (2) bước học; (3) mục tiêu cập nhật, từ dữ liệu; (4) sai lệch; hình trục số `update-step-axis-deck.svg` | $\tfrac58=\tfrac74+\tfrac12\bigl(-\tfrac12-\tfrac74\bigr)$ (Mát, lượt 2) | `L05-2-07` |
| 2 | $\operatorname{Var}\bigl(V_n(s)\bigr)=\sigma^2(s)/n$ (Định lý 05.12(b)) | vòng 3: `L05-2-14` giữ hai kết luận có nhãn (1) không chệch, (2) hội tụ hầu chắc chắn, và dòng ý tưởng chứng minh; kết luận phương sai là dòng một của công thức `L05-2-15`, $\sigma^2$ gọi tên ở câu nối | $3{,}882/389\approx0{,}00998\le0{,}01$ | `L05-2-14`, `L05-2-15` |
| 3 | $\tD{V(S_t)}\leftarrow\tD{V(S_t)}+\alpha\delta_t$, $\delta_t=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB\gamma\,\tD{V(S_{t+1})}}_{(2)}-\underbrace{\tD{V(S_t)}}_{(3)}$, với $\tC{Y_t}=(1)+(2)$ | (1) thưởng vừa nhận; (2) giá trị kế, chiết khấu; (3) dự báo cũ | $\delta_1=1+\tfrac12\cdot1-0=\tfrac32$, $V(\mathrm N)\leftarrow0+\tfrac12\cdot\tfrac32=\tfrac34$ | `L05-3-03` |
| 3 | $\mathbb E_\pi[\delta_t\mid S_t=s]=(T_\pi\tD V)(s)-\tD{V(s)}$ và $\mathbb E_\pi[\tC{Y_t}\mid s]-\tD{v_\pi(s)}=\tB\gamma\sum_{s'}P_\pi(s'\mid s)[\tD{V(s')}-\tD{v_\pi(s')}]$ (Mệnh đề 05.20) | không là công thức trung tâm, không gắn nhãn; hình `td-mean-direction-deck.svg` cho thấy hướng trung bình của cập nhật; nghĩa từng thừa số ở ghi chú diễn giả | $\tD V=0$, Mát: $\tfrac12\bigl[\tfrac34(0-\tfrac{24}{17})+\tfrac14(0+\tfrac{84}{17})\bigr]=\tfrac3{34}$ (công thức hiển thị thứ hai, vòng 2) | `L05-3-11` |
| 4 | $\tD{V_{k+1}(s)}=\tD{V_k(s)}+\alpha\underbrace{\Delta_k(s)}_{(1)}$, $\Delta_k(s)=\sum_{i:\,s_i=s}[\underbrace{\tC{Y_i}}_{(2)}-\underbrace{\tD{V_k(s)}}_{(3)}]$ | (1) tổng sai lệch; (2) mục tiêu của mẫu; (3) dự báo đầu lượt quét (vòng 2: mục tiêu Monte Carlo không đọc bảng) | $\Delta_0(\mathrm M)=3\cdot(2-0)+(1-0)=7$, $V_1(\mathrm M)=0+\tfrac18\cdot7=\tfrac78$ | `L05-4-03` |
| 4 | $\Delta(s)=n(s)[(\hat T\tD V)(s)-\tD{V(s)}]$, $\hat T\tD V=\tA{\hat r}+\tB\gamma\hat p\tD V$ (Mệnh đề 05.27(a)) | không là công thức trung tâm, không gắn nhãn; dòng một viết gia số tại Mát từ dữ liệu; $n(s)$, $\hat T$ có chú giải trên mặt trang, $\hat p$, $\hat r$ đọc trên hình mô hình đếm dùng lại (vòng 2) | nghiệm $(-\tfrac{10}{13};-\tfrac{84}{13})$ thỏa $\hat V=\hat T\hat V$ | `L05-4-08` |

- Quy tắc $V_n=V_{n-1}+\tfrac1n[g_n-V_{n-1}]$ của `L05-2-08` là trường hợp riêng của công thức trung tâm mạch 2, không có nhãn riêng (vòng 1: $g_n(s)$, $V_n(s)$ định nghĩa ở câu nối).
- Chỉ số tổng ở mạch 4 viết $\sum_{i:\,s_i=s}$, không dùng chữ Việt trong `\text{}` (NT26).
- Mỗi trang có công thức trung tâm có một dòng "Trực quan." (NT31).
- Vòng 3, khuôn "đường tính và mắt xích" (điều phối viên vòng 3): dòng thay số của công thức trung tâm viết một phép tính mỗi dòng và kết thúc ở một số đã có trên trang trước (`L05-1-08`: $2{,}18$ so với $v_\pi$ của `L05-1-06`; `L05-2-07`: $\tfrac58$ là trung bình mẫu của `L05-2-06`; `L05-3-03`: ô $V(\mathrm M)=1$ vừa học ở `L05-3-02`; `L05-4-03`: $\tfrac78$ của hình `L05-4-02`). Mỗi kết quả hội tụ hay phương sai có khối "Ý tưởng chứng minh" 2–3 mắt xích lấy từ chứng minh của ghi chú: `L05-2-05` (Mệnh đề 05.4), `L05-2-14` (Định lý 05.12), `L05-3-12` (Định lý 05.21), `L05-3-13` (Định lý 05.23), `L05-4-07` (truy hồi của Mệnh đề 05.26), `L05-4-08` và câu nối `L05-4-11` (Mệnh đề 05.27). Khối nằm trên chính trang kết quả, không thêm trang (trần 72 không còn chỗ; xem "Xử lý vòng 3").

### 1.8 Ký hiệu và thuật ngữ

- Ký hiệu theo Bảng ký hiệu của ghi chú. Vector theo thứ tự $(\mathrm M;\mathrm N)$; $v_\pi$ viết tắt cho $v_{\pi_{\mathrm{deu}}}$ khi chỉ có một chính sách trên trang.
- Tên được giải thích ở lần dùng đầu trên mặt trang (yêu cầu tác giả 2026-12-27):
  - Mát (M), Nóng (N), Quá nhiệt (Q), chậm, nhanh: hình `racing-hidden-deck.svg` và câu dưới hình ở `L05-1-06`; chữ viết tắt ch, nh của bảng lượt: dòng "**Ký hiệu:** ch là chậm, nh là nhanh." ở `L05-1-07`;
  - $\pi_{\mathrm{deu}}$: câu "Chính sách chọn đều $\pi_{\mathrm{deu}}$: chậm hay nhanh, mỗi hành động xác suất $\tfrac12$ …" ở `L05-1-06`;
  - lượt 1, lượt 2: câu dẫn bảng ở `L05-1-07`; lượt 3: đề bài tập `L05-2-20`, nhắc lại ở đề bài tổng hợp `L05-4-13`;
  - $\pi_1$: dòng dưới hình ở `L05-3-01` ("Chính sách $\pi_1$ chọn nhanh ở Mát, chậm ở Nóng …");
  - A, B: dòng dưới hình ở `L05-4-10` ("Hai trạng thái A, B, …").
- Thuật ngữ theo dàn ý mục 5 (VP-RL-11): tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu trên mặt trang. Lần đầu: dự đoán phi mô hình (model-free prediction) `L05-1-05` (tiêu đề); dữ liệu theo chính sách (on-policy data) ở ghi chú diễn giả `L05-1-05`, mặt trang nói "lượt sinh theo chính sách $\pi$ cố định" (vòng 2: thuật ngữ không lên mặt trang vì trang ở sát trần, Codex toàn bài 7.3 ghi nhận lệch giữa mục này và mặt trang); mô hình đếm (count-based model) `L05-1-08`, cùng $\hat p$ (tần suất chuyển) và $\hat r$ (thưởng trung bình) ở chú giải; sai phân thời gian (temporal difference) `L05-1-03`; lần ghé (visit), lần ghé đầu tiên (first visit) `L05-2-02`; mọi lần ghé (every visit) `L05-2-03`; bước học (step size), mục tiêu cập nhật (update target) `L05-2-07`; không chệch (unbiased), hội tụ hầu chắc chắn (almost surely) `L05-2-14`; mục tiêu TD (TD target), sai số TD (TD error) `L05-3-03`; mục tiêu bootstrap (bootstrap target) `L05-3-04`; điều kiện Robbins–Monro `L05-3-13`; cập nhật theo lô (batch updating) `L05-4-03`; ước lượng tương đương chắc chắn (certainty-equivalence estimate) `L05-4-08`.
- "Monte Carlo (MC)": tên viết tắt MC chỉ có trong tên thuật toán MC-LẦN-GHÉ-ĐẦU; tiêu đề `L05-2-10` viết đủ "Thuật toán Monte Carlo lần ghé đầu tiên (MC-LẦN-GHÉ-ĐẦU)". Số hiệu Mệnh đề chỉ đứng ở đầu khối của nó (`L05-2-04`, `L05-3-06`), không trước khối. Vector đầu tiên `L05-1-06` ghi thứ tự $(v_\pi(\mathrm M);v_\pi(\mathrm N))$.
- Tên đầy đủ của hai phương pháp ở lần đầu: "Monte Carlo lần ghé đầu tiên" (`L05-1-03` dòng 2, `L05-1-04`), "sai phân thời gian TD(0)" (`L05-1-03` dòng 3, `L05-1-04`).

### 1.9 Câu hỏi mỗi mạch và hiểu nhầm (NT33, TB22; chốt 5: hiểu nhầm chỉ lấy từ deck nguồn tr. 23, 26–28 và Sutton và Barto §6.2–6.3)

| Mạch | Trang | Câu hỏi | Đáp án đúng | Phương án sai ↔ hiểu nhầm (nguồn) |
|---|---|---|---|---|
| 1 | `L05-1-07` | Hai lượt có mấy chuyển bắt đầu ở Mát, mấy chuyển trong đó sang Nóng? | kết quả cụ thể: bốn chuyển, ba sang Nóng; tần suất $\tfrac34$, xác suất thật $\tfrac14$ | không trắc nghiệm; lời giải ở trang kế `L05-1-08`, nơi hình đếm in các tần suất, để câu hỏi không hỏi lại số đã in (NT33) |
| 2 | `L05-2-19` | (tiêu đề: tại Mát, từ bảng 0) Cấu hình nào bảo đảm không chệch? | A. lần ghé đầu tiên, $\alpha_n=1/n$; chỉ A có định lý không chệch, C chỉ có hội tụ | B. lần ghé đầu tiên, $\alpha=\tfrac12$: "Monte Carlo không chệch" bất kể bước học (deck nguồn tr. 23; `phan-tich-nguon.md` 6.1); C. mọi lần ghé, $\alpha_n=1/n$: cùng khẳng định tr. 23 áp cho mọi lần ghé; D. cả ba cấu hình: cùng khẳng định tr. 23 |
| 3 | `L05-3-15` | Với bảng $V=(0;-20)$ và cây ba nhánh trên hình, phương sai của mục tiêu TD tại Mát bằng bao nhiêu? | C. $16{,}5$, lớn hơn $3{,}88$ của lợi tức | A. $0{,}25$: phương sai khi bảng bằng 0 (Nhận xét 05.22), ứng với hiểu nhầm "mục tiêu TD luôn có phương sai nhỏ hơn lợi tức", phát biểu chung ở deck nguồn tr. 26–27 (vòng 2: ba phương án là ba số tách biệt, Codex mạch 3, 5.4); B. $1{,}35$: lẫn mục tiêu TD đang học với mục tiêu lý tưởng $R_{t+1}+\gamma v_\pi(S_{t+1})$ mà tr. 26 gọi là không chệch |
| 4 | `L05-4-12` | (tiêu đề: hai lượt, từ bảng 0) Mục tiêu TD, $\alpha=\tfrac12$: giá trị Mát theo lô làm gì? | D. đổi phía, biên độ tăng (phân kỳ trên dữ liệu này); lời giải: $\alpha n(\mathrm M)=2$, ngoài điều kiện đủ | A. hội tụ về nghiệm: "TD(0) hội tụ tới $v_\pi$" không kèm điều kiện bước học (deck nguồn tr. 28); B. dao động quanh nghiệm với biên độ không đổi (chốt D08; cùng nguồn tr. 28 và Sutton và Barto §6.2, tr. 124 về bước hằng); C. hội tụ về trung bình mẫu $(\tfrac58;-\tfrac{21}4)$: lẫn hai nghiệm theo lô (Sutton và Barto §6.3, tr. 126) |

- Mỗi câu hỏi có đúng một phương án đúng; lời giải trên mặt trang (hiện dần). Câu hỏi đặt sau ý chính cuối của mạch (chi phí ở mạch 2, so sánh ở mạch 3, điều kiện bước học ở mạch 4).
- Cách dùng trên lớp (chỉ ở storyboard, VP5, VP8): giơ tay chọn phương án trong một phút, rồi bấm hiện lời giải.
- Câu hỏi mạch 3 dùng Nhận xét 05.22; số $16{,}5$ vì vậy không lên mặt trang phương sai `L05-3-12` (chỉ ở ghi chú diễn giả của trang đó), để câu hỏi không hỏi lại số đã in (NT33).

### 1.10 Quy ước markup (`order_check.py`)

- Mạch 1 `data-mach="mo-dau"`; mạch 2 `data-mach="chinh" data-bai-toan="1"`; mạch 3 và mạch 4 `data-mach="cai-tien" data-bai-toan="1"`; mạch 5 `data-mach="tong-ket"`.
- Trang `bai-toan` (`L05-1-05`), `vi-du` (`L05-1-06`–`L05-1-08`), `ung-dung` (`L05-1-09`) mang `data-bai-toan="1"`; `tinh-chat` đầu tiên ở `L05-2-01`, nên thứ tự bài toán → ví dụ → ứng dụng → tính chất đúng.
- `data-thuat-toan`: `mc-lan-ghe-dau` (`L05-2-06`–`L05-2-20`), `td0` (`L05-3-01`–`L05-3-16`), `cap-nhat-theo-lo` (`L05-4-01`–`L05-4-15`). `data-vai`: `chinh` ở `L05-2-10`; `cai-tien` ở `L05-3-07`, `L05-4-04`.
- Trình tự máy kiểm: `y-tuong` trước listing (`L05-2-06`, `L05-3-02`, `L05-4-02`, `L05-4-03`); trang ngay sau listing là `chay-tay` có `.fragment` (`L05-2-11`, `L05-3-08`, `L05-4-05`; `L05-4-06` cũng là `chay-tay`); vai `chinh` có `cai-dat` (`L05-2-13`) và `danh-gia` (`L05-2-14`) sau; vai `cai-tien` có `danh-gia` sau (`L05-3-11`, `L05-4-07`); mỗi mạch `chinh`/`cai-tien` có `cau-hoi` và `bai-tap`. Ghi chú diễn giả của `L05-1-09` có năm và "Nguồn".
- Listing: `div.algo-listing-cols` (hai cột, `code-left`), `pre.algo-listing` > `code.hljs.nohighlight[data-noescape data-trim]`, `span.algo-name`, `span.line-changed` (dòng đổi), `span.algo-comment` ("▷ …"), một TAB mỗi mức thụt. Mỗi thủ tục ≤ 20 dòng, mỗi cột ≤ 14 dòng.
- Chạy tay: `table.trace.calc`, mỗi lượt bấm một hàng `tr.trace-step.fragment[data-fragment-index]` ứng một lời gọi hàm con của listing; ô đổi `td.trace-cell-changed`; fragment chỉ thêm, không xóa.
- Hình nhiều lớp: `figure.trace-stack` với `anchor-chain-summary-base.svg` và ba lớp `-l1`…`-l3` ở `L05-5-01`; `order-two-tables-base.svg` và lớp `order-two-tables-l1.svg` ở `L05-4-02` (deck không dùng `order-two-tables-deck.svg`, tệp của ghi chú); `batch-samples-deck.svg` với lớp `-td` ở `L05-4-05`, lớp `-mc` ở `L05-4-06`.
- Mã trang `L05-k-mm` (NGUYEN-TAC-HOC-PHAN §5): bìa `L05-1-01`; trang tiêu đề mạch `L05-k-00`, `id="mach-k"`, `section.strand-title`. Ánh xạ từ mã dàn ý ở mục 7.1.
- Không có "Bước <số>" trên mặt trang hay trong ghi chú diễn giả; không mã trang, không huy hiệu số ngoài danh sách đánh số trên cùng trang.

### 1.11 Sơ đồ neo (TB2, NT-RL-14)

- `anchor-chain-deck.svg` (năm khối "Dự đoán phi mô hình" → "Monte Carlo lần ghé đầu" → "TD(0)" → "Cập nhật theo lô" → "Tổng kết", thẻ vai trò "bài toán", "thuật toán", "cải tiến", nhãn mạch 1–5, giới hạn nét đứt dưới mỗi mũi tên: "mô hình đếm lệch", "chờ hết lượt", "phụ thuộc thứ tự lượt") ở `L05-1-04`; vòng 2: nhãn hành động và nhãn giới hạn đổi theo H8.
- `anchor-chain-summary-base.svg` + ba lớp (bảo đảm và giới hạn của từng khối) ở `L05-5-01`, hiện dần.
- Trang tiêu đề mạch không có bản thu nhỏ: NT-RL-18 chỉ cho `h2` và `p.strand-keys`, như Bài 02–04. Ba dải `anchor-chain-l2…l4.svg` của danh sách hình không dùng (mục 8, điểm 1).

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề mạch | Chức năng | Đầu vào | Đầu ra | Đóng góp cho câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---:|---:|
| 1. Mở đầu | `mo-dau` | không (bìa `L05-1-01`) | đặt bài toán dự đoán phi mô hình trên xe đua với hai lượt; mốc đếm tần suất rồi giải hệ; ứng dụng | Bài 04: đánh giá chính sách đọc $p$ ở mỗi lượt quét; $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$ | bài toán, hai lượt, mốc $(-\tfrac{10}{13};-\tfrac{84}{13})$ sai $2{,}18$ ở Mát | nêu câu hỏi; cho thấy dựng mô hình từ hai lượt lệch vì tần suất $\tfrac34$ so với $\tfrac14$ | 10 | 12 |
| 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên | `chinh`, bài toán 1 | `L05-2-00` (`#/2`) | lợi tức sau lần ghé có kỳ vọng $v_\pi(s)$; quy tắc cập nhật; MC-LẦN-GHÉ-ĐẦU vòng đủ; hội tụ, phương sai, chi phí | định nghĩa $v_\pi$ là kỳ vọng của lợi tức; hai lượt | $(\tfrac58;-\tfrac{21}4)$, sai $0{,}79$; không chệch, phương sai $\sigma^2/n$; chờ hết lượt | cách thứ nhất: trung bình lợi tức sau lần ghé đầu tiên | 21 | 34 |
| 3. Sai phân thời gian TD(0) | `cai-tien`, bài toán 1 | `L05-3-00` (`#/3`) | mục tiêu bootstrap; TD(0); độ chệch, phương sai, hội tụ; so với Monte Carlo | Monte Carlo chờ hết lượt, không cập nhật lần nào dưới $\pi_1$ | $(\tfrac{93}{128};-\tfrac{117}{16})$ sau hai lượt; kỳ vọng mục tiêu $(T_\pi V)(s)$; Robbins–Monro | cách thứ hai: cập nhật sau mỗi chuyển, chạy được khi lượt không kết thúc | 17 | 34 |
| 4. Cập nhật theo lô | `cai-tien`, bài toán 1 | `L05-4-00` (`#/4`) | quét lại tập lượt cố định; hai nghiệm; điều kiện bước học, chi phí; bài tổng hợp | TD(0) phụ thuộc thứ tự lượt và dùng mỗi chuyển một lần | trung bình mẫu với mục tiêu Monte Carlo khi $0<\alpha n(s)<2$; ước lượng tương đương chắc chắn với mục tiêu TD, điều kiện đủ $0<\alpha n(s)\le1$ | cách thứ ba khi dữ liệu cố định; nối lại mốc của mạch 1 | 16 | 27 |
| 5. Tổng kết | `tong-ket` | `L05-5-00` (`#/5`) | sơ đồ neo có bảo đảm và giới hạn, hai bảng, câu trả lời có điều kiện, câu hỏi tự kiểm tra, bài tập về nhà, tài liệu | mạch 1–4 | câu trả lời của bài; nối bài tiếp theo (cần giá trị hành động để chọn hành động) | trả lời câu hỏi trung tâm kèm giả thiết | 8 | 13 |
| **Tổng** | | | | | | | **72** | **120** |

**Liên kết giữa các mạch.**

- 1 → 2: mô hình đếm sai $2{,}18$ ở Mát và vẫn phải dựng rồi giải hệ; mỗi lượt đã cho sẵn các lợi tức (mặt trang: câu nối của `L05-2-01`).
- 2 → 3: Monte Carlo chỉ đổi bảng sau bước thứ tư của lượt 1, và dưới $\pi_1$ không cập nhật lần nào dù $v_{\pi_1}=(\tfrac72;\tfrac52)$ (mặt trang: `L05-3-01`).
- 3 → 4: cùng bảy mẫu chuyển, hai thứ tự lượt cho hai bảng TD(0) lệch nhau $1{,}36$ ở Nóng (mặt trang: `L05-4-01`).
- 4 → 5: trên cùng dữ liệu, hai mục tiêu cho hai nghiệm theo lô khác nhau, và nghiệm nào gần $v_\pi$ hơn phụ thuộc dữ liệu; cả ba phương pháp chỉ đánh giá một chính sách cố định (mặt trang: `L05-4-09`, `L05-5-01`, bảng `L05-5-03`; vòng 2: liên kết viết định tính, Codex toàn bài).

Số trang: mục 6 (72 ≤ 72). Mười ba trang nhiều hơn bản đếm của dàn ý (59), do tách theo mật độ và theo khung khái niệm; danh sách ở mục 7. Vòng 1: mạch 4 thêm trang ý tưởng `L05-4-02` và tách chạy tay theo mục tiêu (`L05-4-05`, `L05-4-06`); mạch 5 gộp hai bảng kết quả và điều kiện hội tụ.

## 3. Mục từng trang

### Mạch 1. Mở đầu

`#/1`, `data-mach="mo-dau"`, 10 trang, 12 phút. Ghi chú: đoạn mở, Mục tiêu học tập, Kiến thức tiên quyết, `## 1. Dự đoán khi không có mô hình`. Khung NT11; hiện dần được dùng (NT-RL-15(c)). Không có trang tiêu đề mạch (NT-RL-18 chỉ cho mạch 2–5).

**Dòng dẫn (cho người viết, không lên trang):** mạch đặt bài toán ước lượng $v_\pi$ khi chỉ có các lượt, trên xe đua với hai lượt, và cho thấy cách thô nhất, đếm tần suất rồi giải hệ, sai xa vì hai lượt quá ít.

**Câu chuyện.** Bài 04 tính $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$ bằng các lượt quét đọc xác suất $p$. Khi xác suất bị che, tác tử chỉ có các lượt đã ghi; trên xe đua là hai lượt, cả hai bắt đầu ở Mát. Cách thô nhất là đếm tần suất chuyển rồi giải phương trình Bellman của mô hình đếm: hai lượt cho tần suất Mát sang Nóng $\tfrac34$ trong khi xác suất thật là $\tfrac14$, nên nghiệm sai $2{,}18$ ở Mát. AlphaGo, TD-Gammon và notebook Lunar Lander đều học giá trị từ dữ liệu tương tác như vậy. Câu hỏi của bài: ước lượng $v_\pi$ từ chính các lượt, không qua mô hình, thế nào.

**Thứ tự trên deck:** `L05-1-01` → `L05-1-02` → … → `L05-1-10`. Bài toán đứng trước ví dụ vì `order_check.py` đòi thứ tự bài toán → ví dụ → ứng dụng; "Vấn đề trung tâm" đứng cuối mạch, sau khi ví dụ đã cho thấy vấn đề (TB19, TB20).

#### `L05-1-01` Bìa
- **Dữ liệu:** `data-buoc="bia"`. Mã dàn ý A01.
- **Mặt trang:**
  - h3: "Học tăng cường và lập kế hoạch · Bài 05"
  - h1: "Dự đoán phi mô hình"
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không đếm (bìa). Không dòng luận điểm (NT-RL-8, sửa 2026-12-26).
- **Ghi chú diễn giả:** Bài 04 đánh giá một chính sách bằng các lượt quét đọc hàm động lực $p$. Bài này bỏ giả thiết biết $p$: tác tử chỉ có các lượt tương tác sinh theo một chính sách cố định. Ba phương pháp ước lượng $v_\pi$ từ các lượt đó dùng chung một quy tắc cập nhật. Monte Carlo lấy trung bình lợi tức; TD(0) dùng mục tiêu một bước đọc bảng đang học; cập nhật theo lô quét lại một tập lượt cố định. Các bảo đảm cần MDP hữu hạn, chính sách cố định và $0\le\gamma<1$. (≈ 105 âm tiết)
- **Lý do:** NT11, NT-RL-8. **Mục tiêu:** khung. **Liên kết:** → tiên quyết.
- **Quyết định:** giữ `A01` của dàn ý (bìa không luận điểm, NT-RL-8).

#### `L05-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`, `class="compact"`. Mã dàn ý A02.
- **Mặt trang:**
  - "**Nhắc lại:** lợi tức tính từ lượt; Bellman cần $p$:"
  - hiển thị (`aligned`, hai dòng): $$\begin{aligned}\tD{v_\pi(s)}&=\mathbb E_\pi[G_t\mid S_t=s],\qquad G_t=\tA{R_{t+1}}+\tB\gamma\,G_{t+1},\quad G_T=0\\ \tD{v_\pi(s)}&=\mathbb E_\pi\bigl[\tA{R_{t+1}}+\tB\gamma\,\tD{v_\pi(S_{t+1})}\bigm|S_t=s\bigr]=(T_\pi\tD{v_\pi})(s)\end{aligned}$$
  - "**Ký hiệu:** lượt $S_0,A_0,R_1,\dots,S_T$; $\tD V=0$ khi kết thúc."
  - "**Giả thiết:** MDP hữu hạn, động lực không đổi, thấy đủ trạng thái, thưởng bị chặn, $\tB\gamma\in[0,1)$."
- **Số đếm:** đo 35; trần 40. Một công thức hiển thị hai dòng (TB12); bốn ký hiệu nội dòng (TB11). Vòng 2: dòng "Nhắc lại:" tách hai việc, lợi tức của một lượt tính từ phần thưởng đã ghi, còn phép lấy kỳ vọng của Bellman mới cần $p$ (Codex mạch 1, 3.1); dòng hai của công thức hiện dần sau dòng một. "Giả thiết:" thêm "động lực không đổi" theo Định nghĩa 05.1 (Codex toàn bài 6.1). Giả thiết chung của mọi kết quả trong bài nằm ở trang này; giả thiết riêng của bài toán (chính sách cố định, không có $p$) ở `L05-1-05` (Codex 5.1).
- **Ghi chú diễn giả:** Dòng đầu là Định nghĩa 02.14 và Mệnh đề 02.10: lợi tức từ bước $t$ là tổng chiết khấu các phần thưởng tới cuối lượt, tính ngược từ $G_T=0$. Dòng hai là Định lý 03.5; toán tử Bellman đánh giá $T_\pi$ của Định nghĩa 04.1 lấy kỳ vọng này bằng các xác suất $p(s',r\mid s,a)$. Bài dùng thêm Bổ đề 03.2(b): kỳ vọng của $G_t$ khi biết lịch sử chỉ phụ thuộc trạng thái cuối. Công cụ xác suất: luật kỳ vọng lặp, luật phương sai toàn phần, luật mạnh số lớn. Dòng giả thiết là giả thiết của Định nghĩa 05.1 cộng chặn phần thưởng: hàm động lực không đổi theo thời gian, trạng thái quan sát được có tính Markov. (≈ 150 âm tiết)
- **Lý do:** NT11 ("Nhắc lại:" theo mục tiên quyết của ghi chú; "Ký hiệu:"). **Mục tiêu:** khung. **Liên kết:** ← bìa; → mục tiêu.
- **Quyết định:** giữ `A02` của dàn ý.

#### `L05-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`. Mã dàn ý A03.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - `ol` (mỗi mục hiện dần):
    - "Chứng minh lợi tức sau lần ghé có kỳ vọng $\tD{v_\pi}$."
    - "Cập nhật bảng bằng Monte Carlo lần ghé đầu tiên."
    - "Thực hiện cập nhật sai phân thời gian (temporal difference) TD(0)."
    - "So sánh độ chệch, phương sai và điều kiện hội tụ."
    - "Giải thích hai nghiệm khi quét lại dữ liệu cố định."
- **Số đếm:** đo 61; trần 80 (trang mục tiêu, NT-RL-20); mỗi dòng ≤ 12 âm tiết (NT-RL-13).
- **Ghi chú diễn giả:** Dòng một: liệt kê các lần ghé một trạng thái trong lượt, phân biệt lần ghé đầu với mọi lần ghé, tính lợi tức bằng truy hồi ngược, và giải thích vì sao mỗi lợi tức đó có kỳ vọng $v_\pi(s)$. Dòng hai: viết trung bình mẫu thành quy tắc cập nhật với bước học $1/n$, so với bước học hằng. Dòng ba: tính mục tiêu và sai số TD ở từng chuyển, kể cả tự chuyển và chuyển vào trạng thái kết thúc. Dòng bốn: độ chệch của mục tiêu TD qua $T_\pi V$, phương sai của hai mục tiêu, giả thiết của hai định lý hội tụ và chi phí. Dòng năm: nghiệm của hai mục tiêu khi quét lại một tập lượt cố định, và khi nào mỗi nghiệm gần $v_\pi$. (≈ 150 âm tiết)
- **Lý do:** NT11, NT-RL-13, NT34 (bảng ở mục 1.3). **Mục tiêu:** cả năm. **Liên kết:** ← tiên quyết; → nội dung.
- **Quyết định:** sửa `A03` của dàn ý (dòng 1 và 5 viết lại bằng động từ định tính, NT-RL-13; mục 7, lệch 3). Vòng 2: dòng 2 nói vật được cập nhật (bảng) và tên đầy đủ "lần ghé đầu tiên"; dòng 5 thay "theo lô", chưa có nghĩa ở trang mục tiêu, bằng "quét lại dữ liệu cố định" (Codex mạch 1, 3.2); dòng 2 và 5 đều 12 và 11 âm tiết. Vòng 1: dòng 1 giữ năng lực "vì sao lợi tức sau lần ghé có kỳ vọng $v_\pi$" của mục tiêu 1 trong ghi chú; câu "Giải thích vì sao …" dài 13 âm tiết, nên động từ là "Chứng minh" (11 âm tiết), phần "phân biệt hai quy tắc" sang ghi chú diễn giả.

#### `L05-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`. Mã dàn ý A04.
- **Mặt trang:**
  - `ol` có liên kết:
    - "Mở đầu" (`#/1`)
    - "Dự đoán bằng Monte Carlo lần ghé đầu tiên" (`#/2`)
    - "Sai phân thời gian TD(0)" (`#/3`)
    - "Cập nhật theo lô" (`#/4`)
    - "Tổng kết" (`#/5`)
  - hình: `anchor-chain-open-deck.svg` (rộng 820 px, dưới danh sách; bản deck của `anchor-chain-deck.svg`, H8; năm khối với thẻ vai trò, mỗi khối phương pháp một dòng hành động "trung bình lợi tức", "cập nhật mỗi chuyển", "quét lại dữ liệu"; giới hạn nét đứt dưới mũi tên "tần suất có thể sai", "chờ hết lượt", "phụ thuộc thứ tự lượt"; sửa nhãn H8 ở mục "Hình cần vẽ")
- **Số đếm:** đo 22 (nhãn hình ≤ 5 âm tiết, không cộng); trần 80 (trang nội dung). Không câu nối: trang khung NT11.
- **Ghi chú diễn giả:** Khối đầu là bài toán: dự đoán khi chỉ có các lượt. Ba khối sau là ba phương pháp, xếp theo giới hạn mà phương pháp trước để lại. Mô hình đếm từ hai lượt lệch xa xác suất thật, nên Monte Carlo dùng thẳng lợi tức. Monte Carlo chờ hết lượt, nên TD(0) cập nhật sau mỗi chuyển. TD(0) phụ thuộc thứ tự các lượt, nên cập nhật theo lô quét lại cả tập lượt với bảng giữ cố định trong mỗi lượt quét. Mạch Tổng kết dùng lại sơ đồ này, thêm bảo đảm và giới hạn của từng khối. (≈ 120 âm tiết)
- **Lý do:** NT11, TB2 (sơ đồ neo). **Mục tiêu:** khung. **Liên kết:** ← mục tiêu; → bài toán.
- **Quyết định:** giữ `A04` của dàn ý. Nhãn "mạch 1"–"mạch 5" của hình giữ: chúng khớp danh sách đánh số trên cùng trang (NT-RL-20; điều phối viên bác đề nghị bỏ). Người dựng đo ở 1280×720; nếu danh sách và hình 820 px tràn khung, đặt hai cột (danh sách trái, hình phải).

#### `L05-1-05` Bài toán dự đoán phi mô hình (model-free prediction)
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`. Mã dàn ý A07 (phần bài toán).
- **Mặt trang:**
  - câu nối: "Mỗi lượt quét của Bài 04 cần $p$ ở mọi trạng thái."
  - "**Đầu vào:** hữu hạn lượt sinh theo $\pi$ cố định; không có $p$."
  - "**Đầu ra:** bảng $\tD V\approx\tD{v_\pi}$ ở trạng thái không kết thúc."
- **Số đếm:** đo 35; trần 40; bốn ký hiệu nội dòng (TB11). Giả thiết chung ở dòng "Giả thiết:" của `L05-1-02`; "chính sách cố định" nằm trong dòng đầu vào. Không hình: trang nêu bài toán bằng ba dòng nhãn; hình của bài toán là `racing-hidden-deck.svg` ở trang kế.
- **Ghi chú diễn giả:** Đây là Định nghĩa 05.1. Mỗi lượt là dãy mẫu chuyển $(S_t,A_t,R_{t+1},S_{t+1})$ với $A_t\sim\pi(\cdot\mid S_t)$ và phản hồi theo $p$; dữ liệu như vậy gọi là dữ liệu theo chính sách (on-policy data). Tác tử quan sát đủ trạng thái. Bài toán khác bài toán điều khiển ở chỗ chính sách không đổi trong khi học, và khác đánh giá chính sách của Bài 04 ở đầu vào: dữ liệu thay cho $p$. Giới hạn: mỗi chuyển chỉ cho một kết quả, và số lượt hữu hạn. (≈ 110 âm tiết)
- **Lý do:** NT-RL-14 bước 1 (dự đoán; tác tử có các lượt; cần $v_\pi$; giới hạn không có $p$, số lượt hữu hạn). **Mục tiêu:** khung, dữ liệu cho mọi mục tiêu. **Liên kết:** ← nội dung; → ví dụ xe đua.
- **Quyết định:** tách `A07` của dàn ý (bài toán ở trang này, mốc so sánh ở `L05-1-08`); đặt trước ví dụ theo `order_check.py` (mục 7, lệch 1).

#### `L05-1-06` Ví dụ: xe đua khi hàm động lực bị che
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A06.
- **Mặt trang:**
  - câu nối: "Xe đua của Bài 02–04, nay xác suất chuyển bị che."
  - hình: `racing-hidden-deck.svg` (rộng 600 px, viewBox 800; ba nút Mát (M), Nóng (N), Quá nhiệt (Q, kết thúc); cạnh ghi hành động, dấu hỏi thay xác suất, phần thưởng; H26 ở mục "Hình cần vẽ": xác suất chọn ½ dưới tên hành động, chậm nét liền, nhanh nét đứt)
  - "Chính sách chọn đều $\pi_{\mathrm{deu}}$: chậm hay nhanh, mỗi hành động xác suất $\tfrac12$; $\tB\gamma=\tfrac12$."
  - "Giá trị đúng, chỉ để so sánh: $\bigl(\tD{v_\pi(\mathrm M)};\tD{v_\pi(\mathrm N)}\bigr)=(\tfrac{24}{17};-\tfrac{84}{17})$."
- **Số đếm:** đo 34 (nhãn hình ≤ 5 âm tiết, không cộng); trần 40. Vector giá trị đầu tiên của deck viết rõ thứ tự (Mát; Nóng); từ đây mọi bảng viết theo thứ tự này, ghi chú diễn giả nói một lần.
- **Ghi chú diễn giả:** Nhắc lại Ví dụ 03.1 và 04.1; ví dụ theo Klein và Abbeel, CS188. Ở Mát, chậm giữ xe ở Mát với phần thưởng $1$; nhanh cho phần thưởng $2$ và đưa xe sang Mát hay Nóng, mỗi khả năng một nửa. Ở Nóng, chậm cho $1$ và đưa xe về Mát hay ở lại Nóng; nhanh cho $-10$ và vào Quá nhiệt. Tác tử thấy trạng thái, hành động và phần thưởng của từng bước, nhưng không thấy các xác suất trên hình. Giá trị đúng tính ở Bài 04 bằng $p$, ở đây chỉ để đo sai số của các ước lượng. Từ đây mọi bảng giá trị viết Mát trước, Nóng sau. (≈ 130 âm tiết)
- **Lý do:** NT-RL-14 bước 2, TB25 (ví dụ chung của Bài 02–04), NT-RL-1. **Mục tiêu:** dữ liệu cho mọi mục tiêu. **Liên kết:** ← bài toán; → hai lượt quan sát được.
- **Quyết định:** giữ `A06` của dàn ý (hình xe đua).

#### `L05-1-07` Ví dụ: hai lượt quan sát được
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A06 (bảng hai lượt), A07 (câu hỏi).
- **Mặt trang:**
  - câu nối: "Tác tử chỉ có hai lượt:"
  - bảng:
    | Lượt | Dãy của lượt | $T$ |
    |---|---|---:|
    | lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $4$ |
    | lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $3$ |
  - "**Ký hiệu:** ch: chậm; nh: nhanh."
  - "**Câu hỏi:** Bao nhiêu chuyển bắt đầu ở Mát, bao nhiêu trong số đó đến Nóng?"
- **Số đếm:** đo 34; trần 40. Lời giải ở trang kế (NT33 cho phép trang kế), vì hình đếm in sẵn tần suất. Vòng 2: "rời Mát" dễ bị đọc là "ra khỏi Mát" và bỏ tự chuyển Mát về Mát, nên câu hỏi dùng "bắt đầu ở Mát" (Codex mạch 1, 3.6); câu nối rút để giữ trần.
- **Ghi chú diễn giả:** Lượt 1 là quỹ đạo của Ví dụ 02.2, xác suất $\tfrac1{128}$ dưới $\pi_{\mathrm{deu}}$; lượt 2 có xác suất $\tfrac12\cdot1\cdot\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac1{16}$. Cả hai lượt bắt đầu ở Mát. Hai lượt cho bảy mẫu chuyển; tự chuyển Mát về Mát của lượt 2 cũng là một chuyển bắt đầu ở Mát. Chuyển nhanh từ Mát xuất hiện ba lần và lần nào cũng sang Nóng, nên dữ liệu không cho thấy khả năng ở lại Mát của hành động này. Hai lượt là dữ liệu quan sát được, không là mẫu điển hình: cả hai kết thúc sớm bằng phần thưởng $-10$. (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 2; NT33 (câu hỏi mạch mở đầu đòi một kết quả cụ thể); NT-RL-20 (tên lượt 1, lượt 2 và chữ ch, nh được giải thích ở lần dùng đầu). **Mục tiêu:** 5 (dữ liệu của mô hình đếm). **Liên kết:** ← xe đua; → mốc đếm tần suất.
- **Quyết định:** tách `A06` của dàn ý (bảng hai lượt sang trang riêng vì mật độ).

#### `L05-1-08` Mốc so sánh: đếm tần suất rồi giải hệ
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A07 (mốc so sánh).
- **Mặt trang:**
  - hình: `count-model-deck.svg` (rộng 820 px; đếm từ Mát và từ Nóng, tần suất cạnh xác suất thật; cột giá trị: nghiệm mô hình đếm cạnh $v_\pi$)
  - "**Lời giải:** bốn chuyển, ba đến Nóng."
  - "Mô hình đếm (count-based model) dựng tần suất $\hat p$, thưởng trung bình $\tA{\hat r}$ theo trạng thái, rồi giải:"
  - hiển thị (`aligned`, hai dòng; dòng hai là hàng Mát, hiện dần): $$\begin{aligned}\hat{\tD V}&=\tA{\hat r}+\tB\gamma\,\hat p\,\hat{\tD V}\\\hat{\tD V}(\mathrm M)&=\tA{\tfrac74}+\tB{\tfrac12}\bigl[\tfrac14\hat{\tD V}(\mathrm M)+\tfrac34\hat{\tD V}(\mathrm N)\bigr]\\\bigl\lvert\hat{\tD V}(\mathrm M)-\tD{v_\pi(\mathrm M)}\bigr\rvert&=\bigl\lvert-\tfrac{10}{13}-\tfrac{24}{17}\bigr\rvert\approx2{,}18\end{aligned}$$
  - "Hai lượt cho tần suất $\tfrac34$ quá cao, kéo nghiệm Mát xuống thấp."
- **Số đếm:** đo 38; trần 40. Vòng 2: câu mô hình đếm nói nó dựng $(\hat p,\hat r)$ theo trạng thái, không "thay $p$" (Codex mạch 1, 3.7: $\hat p$ đếm theo trạng thái dưới chính sách, không theo cặp trạng thái và hành động); dòng thay số ở Mát nối $\tfrac74$, $\tfrac14$, $\tfrac34$ của hình với phương trình; câu cuối nêu chiều của sai số (ghi chú §1.2: mô hình tin tần suất $\tfrac34$ nên đánh giá Mát thấp). Hình đã ghi phần thưởng $+2,+2,+1,+2$ trên bốn chuyển từ Mát và "thưởng trung bình: 7/4", nên không vẽ lại. Câu nối bỏ: tiêu đề hình "Đếm từ hai lượt" đã nêu việc. $\hat p$, $\hat r$ có chú giải ở lần đầu lên mặt trang (NT9); hình đã in $\tfrac74$, $-\tfrac{19}3$ ở hàng "thưởng trung bình", nên chú giải chỉ nêu nghĩa (Codex 3.1: cách tính $\hat r$ và cách đưa vào hệ).
- **Ghi chú diễn giả:** Đây là Định nghĩa 05.2 và Ví dụ 05.2. Từ Mát: $\hat p(\mathrm M\mid\mathrm M)=\tfrac14$, $\hat p(\mathrm N\mid\mathrm M)=\tfrac34$, $\hat r(\mathrm M)=\tfrac74$. Từ Nóng: $\hat p(\mathrm M\mid\mathrm N)=\tfrac13$, vào Quá nhiệt $\tfrac23$, $\hat r(\mathrm N)=-\tfrac{19}3$. Giải $\hat V=\hat r+\tfrac12\hat p\hat V$ được $(-\tfrac{10}{13};-\tfrac{84}{13})$, sai $2{,}18$ ở Mát và $1{,}52$ ở Nóng. Dưới chọn đều, xác suất thật từ Mát sang Nóng là $\tfrac12\cdot\tfrac12=\tfrac14$; mô hình tin tần suất $\tfrac34$ nên đánh giá Mát thấp. Hàng Mát gộp chuyển chậm và chuyển nhanh, vì $\hat p$ đếm theo trạng thái dưới chính sách đang xét. Cách này là có mô hình: tác tử dựng $(\hat p,\hat r)$ trước khi tính giá trị. (≈ 130 âm tiết)
- **Lý do:** NT-RL-14 bước 2 (cách làm thô làm mốc so sánh cho các thuật toán sau); NT33 (lời giải trang kế); NT30 (số đếm và tần suất ở hình, không chép thành chữ). **Mục tiêu:** 5. **Liên kết:** ← hai lượt; → ứng dụng.
- **Quyết định:** tách `A07` của dàn ý (mốc so sánh sang trang riêng, có lời giải câu hỏi của trang trước).  Vòng 3 (khuôn đường tính): dòng ba của công thức cho nghĩa của $2{,}18$: khoảng cách giữa nghiệm mô hình đếm và giá trị đúng $v_\pi$ của `L05-1-06`, mốc tính bằng mô hình thật (Codex mạch 1 vòng 2, ưu tiên 1).  Vòng cuối (sửa câu): câu cuối không còn "xuống 2,18", trái với dòng ba của công thức (Claude mạch 1 vòng 3).

#### `L05-1-09` Ứng dụng: học giá trị từ dữ liệu tương tác
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`. Mã dàn ý A08.
- **Mặt trang:**
  - hình: `applications-pred-deck.svg` (rộng 820 px; ba hàng AlphaGo, TD-Gammon, Lunar Lander; cột dữ liệu, giá trị cần học, mục tiêu; sửa nhãn H7: hàng AlphaGo thêm "mỗi ván một thế", hàng Lunar Lander thêm "ô gộp, mất Markov")
  - "Mạng giá trị của AlphaGo đánh giá một chính sách cố định; mục tiêu là kết quả cuối ván."
  - "TD-Gammon đổi chính sách khi học; mục tiêu đọc giá trị thế cờ kế tiếp."
- **Số đếm:** đo 34 (nhãn hình dài: "xác suất thắng, mạng nơ-ron" tách hai nhãn ≤ 5); trần 40. Câu nối bỏ: tiêu đề đã nêu ý; chỗ dành cho hai câu có chủ thể, nói hệ thống nào đánh giá chính sách cố định (NT-RL-20; Codex 3.1; ghi chú §1.3). Nguồn ở ghi chú diễn giả và trang tài liệu, không ghi cạnh hình (`CLAUDE.md` học phần: không chú nguồn trên từng trang).
- **Ghi chú diễn giả:** Mạng giá trị của AlphaGo được huấn luyện bằng đánh giá chính sách Monte Carlo trên $30$ triệu thế cờ tự chơi, mỗi thế cờ lấy từ một ván riêng để các mẫu không tương quan; mục tiêu là kết quả cuối ván (Nguồn: Silver và cộng sự 2016; theo Sutton và Barto 2018, §16.6, tr. 445–446). Đầu giá trị của AlphaGo Zero cực tiểu $(z-v)^2$ với $z$ là kết quả ván (Silver và cộng sự 2017, phương trình 1). TD-Gammon học xác suất thắng bằng TD($\lambda$) với mạng nơ-ron (Tesauro 1995; theo Sutton và Barto 2018, §16.1, tr. 421–424). Hàng cuối là bài thực hành: một bộ điều khiển cố định, $2\,000$ lượt, bảng $9\,216$ ô; ô gộp của quan sát liên tục không có tính Markov. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 3 (nguồn ở ghi chú diễn giả và trang tài liệu; `order_check.py` cần năm hay "Nguồn"); chốt 6 của điều phối viên (dẫn "theo Sutton và Barto (2018), tr. …", AlphaGo Zero từ bài gốc); rủi ro 7 (mặt trang nói đúng dạng mục tiêu, không gọi đó là thuật toán của bài). **Mục tiêu:** khung. **Liên kết:** ← mốc so sánh; → vấn đề trung tâm.
- **Quyết định:** giữ `A08` của dàn ý (tiêu đề rộng hơn: ba ứng dụng).

#### `L05-1-10` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`. Mã dàn ý A05.
- **Mặt trang:**
  - hộp, hai đoạn: "Tác tử không biết hàm động lực, chỉ có các lượt sinh theo một chính sách cố định." / "**Câu hỏi:** ước lượng giá trị của chính sách đó thế nào?"
- **Số đếm:** đo 30; trần 40. Vòng 2: thêm "cố định" (Codex mạch 1, 3.9). Câu hỏi giữ nguyên câu hỏi trung tâm của ghi chú (NT11); đề nghị thêm "trực tiếp" không làm, vì mô hình đếm cũng là một câu trả lời mà mạch 4 dùng lại.
- **Ghi chú diễn giả:** Mạch 2 trả lời bằng trung bình các lợi tức sau lần ghé đầu tiên: ước lượng không chệch, nhưng phải chờ hết lượt. Mạch 3 thay phần đuôi của lợi tức bằng giá trị ước lượng của trạng thái kế tiếp: cập nhật ngay sau mỗi chuyển, đổi lại mục tiêu chệch khi bảng còn sai. Mạch 4 quét lại một tập lượt cố định: Monte Carlo dừng ở trung bình mẫu, TD dừng ở nghiệm của mô hình đếm. (≈ 85 âm tiết)
- **Lý do:** NT11 (một hộp duy nhất, câu hỏi trung tâm của ghi chú; câu trả lời theo mạch ở ghi chú diễn giả). **Mục tiêu:** khung. **Liên kết:** ← ứng dụng; → tiêu đề mạch 2.
- **Quyết định:** sửa `A05` của dàn ý (đặt cuối mạch, sau ví dụ và ứng dụng; mục 7, lệch 1). Trang khung chung `A09` bỏ (mục 7, lệch 2).

**Thời lượng mạch 1:** 12 phút (bìa đến mục tiêu 2; nội dung 1; bài toán 1,5; xe đua 1,5; hai lượt 1,5; mốc 2; ứng dụng 1,5; vấn đề trung tâm 1).

### Mạch 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên

`#/2`, `data-mach="chinh" data-bai-toan="1"`, 21 trang, 34 phút. Ghi chú: `## 2.` (§2.1–§2.4). Thuật toán chính, vòng đủ (NT-RL-14 bước 4–8, 10).

**Dòng dẫn (cho người viết, không lên trang):** mạch dùng thẳng các lợi tức đã xảy ra: chọn lợi tức nào làm mẫu, vì sao mẫu có kỳ vọng $v_\pi(s)$, viết trung bình thành quy tắc cập nhật, chạy thuật toán trên hai lượt, rồi đo sai số, phương sai và chi phí.

**Câu chuyện.** Mỗi lượt cho sẵn các lợi tức, và với một bước cố định, lợi tức có kỳ vọng bằng giá trị. Lượt 1 ghé Mát hai lần, nên phải chọn lần ghé; lợi tức sau lần ghé thứ $k$ vẫn có kỳ vọng $v_\pi(s)$ vì tương lai chỉ phụ thuộc trạng thái hiện tại. Lấy trung bình các lợi tức sau lần ghé đầu tiên: $V(\mathrm M)=\tfrac74$ sau lượt 1, $\tfrac58$ sau lượt 2; trung bình này là quy tắc cập nhật với bước học $1/n$. Ước lượng không chệch, phương sai $\sigma^2/n$, nên ở Mát cần $389$ lượt cho độ lệch chuẩn $0{,}1$. Mọi cập nhật phải chờ lượt kết thúc, trung bình $8$ bước từ Mát.

**Thứ tự trên deck:** `L05-2-00` (điểm vào mạch 2) → tính chất `L05-2-01`–`L05-2-05` → ý tưởng và quy tắc cập nhật `L05-2-06`–`L05-2-09` → thuật toán `L05-2-10` → chạy tay `L05-2-11`, `L05-2-12` → cài đặt `L05-2-13` → đánh giá `L05-2-14`–`L05-2-18` (hội tụ lần ghé đầu, phương sai, hội tụ mọi lần ghé, bước hằng, chi phí) → câu hỏi `L05-2-19` → bài tập `L05-2-20`.

**Cụm khái niệm** (NT-RL-19): lần ghé (tầng đầy đủ: `L05-2-02` định nghĩa, ví dụ và phi ví dụ trên một hình hai khung, `L05-2-03` phân loại hai quy tắc, `L05-2-04` tính chất); mục tiêu cập nhật (tầng đầy đủ: nhu cầu `L05-2-06`, định nghĩa `L05-2-07`, ví dụ và phi ví dụ `L05-2-09`, quan hệ: mạch 3 thêm mục tiêu bootstrap); bước học (tầng gọn: `L05-2-07`, `L05-2-08` với phi ví dụ $\alpha=2$, trường hợp riêng $\alpha_n=1/n$); ước lượng không chệch, hội tụ hầu chắc chắn (phụ, `L05-2-14`).

#### `L05-2-00` Dự đoán bằng Monte Carlo lần ghé đầu tiên (điểm vào mạch 2)
- **Dữ liệu:** `section.strand-title`, `id="mach-2"`, `data-buoc="tieu-de-mach"`. Mã dàn ý B00.
- **Mặt trang:**
  - h2: `span.strand-number` "2." + "Dự đoán bằng Monte Carlo lần ghé đầu tiên"
  - `p.strand-keys strand-keys-list`, bốn `span.key`:
    - "lợi tức sau mỗi lần ghé có kỳ vọng bằng giá trị của trạng thái"
    - "trung bình lợi tức sau lần ghé đầu tiên là ước lượng không chệch"
    - "trung bình mẫu là quy tắc cập nhật với bước học $1/n$"
    - "độ lệch chuẩn của ước lượng tỉ lệ nghịch với căn bậc hai số mẫu"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: mô hình đếm từ hai lượt sai $2{,}18$ ở Mát, và vẫn phải dựng rồi giải một hệ. Việc của mạch: dùng thẳng các lợi tức của từng lượt, chọn lợi tức làm mẫu, và lấy trung bình. Đầu ra: thuật toán Monte Carlo lần ghé đầu tiên, bảng $(\tfrac58;-\tfrac{21}4)$ sau hai lượt, ước lượng không chệch có phương sai giảm theo số mẫu, và giới hạn: mọi cập nhật chờ hết lượt. Số mẫu tại một trạng thái là số lượt có ghé nó, có thể nhỏ hơn số lượt. (≈ 105 âm tiết)
- **Lý do:** NT-RL-18 (h2 và khóa là kiến thức thu được). **Mục tiêu:** 1, 2, 4. **Liên kết:** ← vấn đề trung tâm; → giá trị là kỳ vọng của lợi tức.
- **Quyết định:** sửa `B00` của dàn ý (bỏ dòng dẫn, khóa mới theo dàn ý). Vòng 1: khóa cuối viết "số mẫu", vì không phải trạng thái nào cũng được ghé trong mọi lượt (Codex 6.3). Vòng 2: khóa cuối nói "tỉ lệ nghịch" (Codex mạch 2, 4.1).

#### `L05-2-01` Giá trị là kỳ vọng của lợi tức
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B01.
- **Mặt trang:**
  - câu nối: "Mô hình đếm sai $2{,}18$ ở Mát; mỗi lượt cho sẵn lợi tức để ước lượng trực tiếp."
  - hình: `returns-backward-deck.svg` (rộng 820 px; lượt 1 trên trục thời gian, mũi tên cong tính ngược $G_3=-10$, $G_2=-3$, $G_1=-\tfrac12$, $G_0=\tfrac74$)
  - hiển thị: $$\mathbb E_\pi[G_t\mid S_t=s]=\tD{v_\pi(s)}$$
  - "Khi xe ở $s$ tại bước cố định $t$, $G_t$ là một mẫu có kỳ vọng $\tD{v_\pi(s)}$."
- **Số đếm:** đo 35; trần 40. Bốn lợi tức nằm trên hình, không chép thành chữ (NT30).
- **Ghi chú diễn giả:** Đây là Ví dụ 05.3. Tính ngược theo $G_t=R_{t+1}+\tfrac12G_{t+1}$ từ $G_4=0$: $G_3=-10$, $G_2=2+\tfrac12\cdot(-10)=-3$, $G_1=1+\tfrac12\cdot(-3)=-\tfrac12$, $G_0=2+\tfrac12\cdot(-\tfrac12)=\tfrac74$. Hình đọc từ phải sang trái, đúng thứ tự tính. Đẳng thức trên mặt trang là Bổ đề 03.2(c), đúng với một bước $t$ cố định. Mát có hai lợi tức khác xa nhau, $\tfrac74$ và $-3$, vì phần thưởng $-10$ cách $t=0$ bốn bước nhưng cách $t=2$ chỉ hai bước. (≈ 115 âm tiết)
- **Lý do:** NT-RL-14 bước 4 (tính chất $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ dùng để chọn cách giải); TB30 (câu mở của trang đầu mạch nêu bài toán của mạch). **Mục tiêu:** 1. **Liên kết:** ← tiêu đề mạch; → lần ghé.
- **Quyết định:** giữ `B01` của dàn ý. Vòng 2: câu nối nói lý do chuyển sang Monte Carlo là lợi tức có sẵn để ước lượng trực tiếp, không chỉ là mô hình đếm sai (Codex toàn bài 4.1; Codex mạch 2, 4.1); câu dưới công thức nói rõ điều kiện "xe ở $s$", tránh đọc thành kỳ vọng không điều kiện.

#### `L05-2-02` Lần ghé và lần ghé đầu tiên
- **Dữ liệu:** `data-buoc="tinh-chat"`. Mã dàn ý B02, B03.
- **Mặt trang:**
  - "**Định nghĩa.** Một lần ghé (visit) $s$ là bước $t<T$ có $S_t=s$."
  - "Lần ghé đầu tiên (first visit) là lần ghé sớm nhất."
  - hình: `first-visit-pair-base.svg` (rộng 820 px; bản deck, tiêu đề khung "lần ghé đầu, t = 0" và "lần ghé sau, t = 2"; trái: lượt 2, Mát ở $t=0$ và $t=1$ qua tự chuyển, lần ghé đầu nền vàng; phải: lượt 1, Mát ở $t=2$ viền đứt, mũi tên về $t=0$)
  - "Bước 2 của lượt 1 không là lần ghé đầu, vì bước 0 đã ghé Mát."
- **Số đếm:** đo 39; trần 40 (trang có hình). Vòng 2: gộp trang định nghĩa (v1 `L05-2-02`) với trang ví dụ và phi ví dụ (v1 `L05-2-03`); hình hai khung mang cả ví dụ (khung trái) lẫn phi ví dụ (khung phải), nên hình trục thời gian `visits-timeline-deck.svg` không dùng trên deck (điều phối viên vòng 2, chốt 1; Codex mạch 2, 4.10). Câu nối "Kiểm định nghĩa trên hai lượt" bỏ (Codex mạch 2, mục 5). Phi ví dụ là một câu đủ: đối tượng (bước 2 của lượt 1), thuộc tính vi phạm (sớm nhất), lý do (NT-RL-20).
- **Ghi chú diễn giả:** Đây là Định nghĩa 05.3 và Ví dụ 05.4. Điều kiện $t<T$ bảo đảm sau bước đó còn ít nhất một phần thưởng; bước $T$ ở trạng thái kết thúc không là lần ghé nào. Các lần ghé $s$ trong một lượt viết $t_1<t_2<\dots<t_{N_e(s)}$, với $N_e(s)$ là số lần ghé. Ở lượt 2, chuyển chậm giữ xe ở Mát, nên Mát được ghé ở $t=0$ và $t=1$; lần ghé đầu tiên là $t=0$. Ở lượt 1, Mát được ghé ở $t=0$ và $t=2$; bước 2 vẫn là một lần ghé, chỉ không sớm nhất. Khoảng cách giữa hai lần ghé không thuộc định nghĩa. (≈ 135 âm tiết)
- **Lý do:** NT-RL-19 (định nghĩa, tầng đầy đủ, ví dụ và phi ví dụ cạnh nhau); NT-RL-20; NT30 (thời điểm ghé vẽ thành hai dải). **Mục tiêu:** 1. **Liên kết:** ← lợi tức; → hai quy tắc.
- **Quyết định:** gộp `B02` và `B03` của dàn ý (vòng 2; trang được giải phóng dùng để tách `L05-2-16`, `L05-2-17`; mục 7, lệch 16).

#### `L05-2-03` So sánh hai quy tắc: lần ghé đầu tiên và mọi lần ghé
- **Dữ liệu:** `data-buoc="tinh-chat"`. Mã dàn ý B02 (phần quy tắc của Định nghĩa 05.3).
- **Mặt trang:**
  - "Gọi $t_k$ là lần ghé thứ $k$ của $s$ trong lượt."
  - "Lần ghé đầu tiên lấy $G_{t_1}$; mọi lần ghé (every visit) lấy mọi $G_{t_k}$."
  - bảng:
    | Quy tắc | Mát, lượt 1 | Mát, lượt 2 | Nóng, lượt 1 | Nóng, lượt 2 |
    |---|---|---|---|---|
    | lần ghé đầu tiên | $\tfrac74$ | $-\tfrac12$ | $-\tfrac12$ | $-10$ |
    | mọi lần ghé | $\tfrac74$; $-3$ | $-\tfrac12$; $-3$ | $-\tfrac12$; $-10$ | $-10$ |
  - hiển thị (lượt 1): $$\tfrac74=G_0=2+\tfrac12\cdot1+\tfrac14\,G_2,\qquad G_2=-3$$
  - "Lợi tức từ $t=0$ chứa lợi tức từ $t=2$, nên hai mẫu của Mát ở lượt 1 không độc lập."
- **Số đếm:** đo 62; trần 80 (trang so sánh, tiêu đề "So sánh …" khớp `CAP60_TITLE`).
- **Ghi chú diễn giả:** Đây là phần sau của Định nghĩa 05.3. Sau hai lượt, Mát có hai mẫu theo lần ghé đầu tiên và bốn mẫu theo mọi lần ghé; Nóng có hai và ba. Mẫu lần ghé đầu tiên của các lượt độc lập thì độc lập; các mẫu mọi lần ghé trong một lượt dùng chung phần đuôi, như $\tfrac74$ và $-3$ của lượt 1 cùng chứa phần thưởng $-10$. Lần ghé đầu tiên là trường hợp $k=1$ của lần ghé thứ $k$. (≈ 95 âm tiết)
- **Lý do:** NT-RL-19 (phân loại, trường hợp con: bảng hai hàng với quan hệ "trùng nhau khi chỉ ghé một lần"); NT30 (so sánh là bảng). **Mục tiêu:** 1. **Liên kết:** ← ví dụ và phi ví dụ; → kỳ vọng của mẫu.
- **Quyết định:** tách `B02` của dàn ý (quy tắc sang trang riêng vì mật độ; mục 7, lệch 4). Vòng 2: $t_k$ được gọi tên ở lần dùng đầu (Codex toàn bài 7.3); Nóng tách theo lượt, để hai số $-10$ không bị đọc là cùng lượt (Codex mạch 2, 4.2); câu "phần đuôi chung" chuyển lên đây từ trang mọi lần ghé, nơi bảng có đúng hai mẫu đó (Codex toàn bài 4.2; Codex mạch 2, 4.4). Câu "Nóng ở lượt 2 chỉ một mẫu" sang ghi chú diễn giả.  Vòng cuối (sửa lý do): phần thưởng cuối $-10$ là hằng số, tự nó không tạo phụ thuộc; lý do đúng là $G_0$ chứa $G_2$ (Claude mạch 2 vòng 3, mục 3).

#### `L05-2-04` Lợi tức sau lần ghé thứ $k$ có kỳ vọng $v_\pi(s)$
- **Dữ liệu:** `data-buoc="tinh-chat"`. Mã dàn ý B04.
- **Mặt trang:**
  - hình: `visit-histories-deck.svg` (rộng 760 px; H9 ở mục "Hình cần vẽ": lịch sử lượt 1 tới Mát ở bước 2 và lịch sử lượt 2 tới Mát ở bước 1, hai nút Mát thẳng hàng, quá khứ làm mờ, sau mỗi nút cùng một cây tương lai, nhãn "cùng phân phối")
  - "**Mệnh đề 05.4.** Với các giả thiết chung của bài:"
  - hiển thị: $$\Pr_\pi\bigl(N_e(s)\ge k\bigr)>0\ \Longrightarrow\ \mathbb E_\pi\bigl[G_{t_k}\bigm|N_e(s)\ge k\bigr]=\tD{v_\pi(s)}$$
  - chú giải: "$N_e(s)$: số lần ghé trong lượt · lần ghé đầu tiên: $k=1$"
  - "**Trực quan.** Sau Mát, phần còn lại của lượt có cùng phân phối."
- **Số đếm:** đo 34; trần 40. Bốn ký hiệu nội dòng, cả ở chú giải (TB11; Codex 6.3); điều kiện xác suất dương vào công thức hiển thị. Số hiệu "Mệnh đề 05.4" lên mặt trang một lần ở đây, để `L05-2-14` và mạch 3 nhắc được bằng lời (cổng NT). Quan hệ chung–riêng "lần ghé đầu tiên là $k=1$" ở chú giải (bản giao việc; cổng NT).
- **Ghi chú diễn giả:** Giả thiết chung ở trang tiên quyết: MDP hữu hạn, trạng thái quan sát được, phần thưởng bị chặn, $0\le\gamma<1$. Ý nghĩa: mọi mẫu của hai quy tắc lần ghé đều có kỳ vọng $v_\pi(s)$. Với một bước cố định, đẳng thức là định nghĩa giá trị; cái mới là thời điểm ghé $t_k$ phụ thuộc chính lượt. Lần ghé đầu tiên là trường hợp $k=1$. Khi trạng thái không có tính Markov, như ô gộp của Lunar Lander, lợi tức sau lần ghé đầu và sau các lần ghé sau có thể có kỳ vọng khác nhau. (≈ 85 âm tiết)
- **Lý do:** NT-RL-14 bước 4, TB27–TB28 (phát biểu đủ giả thiết; ý tưởng chứng minh ở trang kế). **Mục tiêu:** 1. **Liên kết:** ← hai quy tắc; → ý tưởng chứng minh.
- **Quyết định:** sửa `B04` của dàn ý (phát biểu với lần ghé thứ $k$; ý tưởng chứng minh ở `L05-2-05`). Vòng 2: hình hai lịch sử cùng tới Mát thay câu nối; dòng "Trực quan." chuyển từ trang ý tưởng chứng minh sang đây, đặt cạnh hình (Codex mạch 2, 4.3: hai lợi tức $\tfrac74$ và $-3$ khác nhau, mà cùng kỳ vọng). $t_k$ đã gọi tên ở trang trước, nên chú giải bỏ.

#### `L05-2-05` Ý tưởng chứng minh: lợi tức sau lần ghé thứ $k$
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`. Mã dàn ý B04.
- **Mặt trang:**
  - `ol`:
    - "Biến cố "lần ghé thứ $k$ ở bước $t$" chỉ phụ thuộc lịch sử tới bước đó."
    - "Trên biến cố đó, tính Markov cho kỳ vọng $\tD{v_\pi(s)}$."
    - "Cộng theo mọi bước, chia cho xác suất có lần ghé thứ $k$."
  - hiển thị (`aligned`, hai dòng, dòng hai hiện dần): $$\begin{aligned}\mathbb E_\pi\bigl[G_t\,\mathbf 1\{t_k=t\}\bigr]&=\tD{v_\pi(s)}\,\Pr_\pi(t_k=t)\\\mathbb E_\pi\bigl[G_{t_k}\,\mathbf 1\{N_e(s)\ge k\}\bigr]&=\tD{v_\pi(s)}\,\Pr_\pi\bigl(N_e(s)\ge k\bigr)\end{aligned}$$
  - chú giải: "$\mathbf 1\{\cdot\}$: 1 khi biến cố xảy ra, 0 khi không"
- **Số đếm:** đo 50; trần 50 (NT-RL-15(b); điều phối viên vòng 1, mục 7 lệch 14). Tính Markov nhắc bằng lời thay số bổ đề (Codex 5.3); Bổ đề 03.2(b) ở ghi chú diễn giả. Ba mục `ol` viết thường, không nhãn đậm; $H_t=(S_0,A_0,R_1,\dots,S_t)$ ở ghi chú diễn giả.
- **Ghi chú diễn giả:** Ba mục trùng ba đoạn chứng minh Mệnh đề 05.4 của ghi chú, với $H_t=(S_0,A_0,R_1,\dots,S_t)$; ý hai là Bổ đề 03.2(b). Biến cố $\{t_k=t\}$ nghĩa là trong $S_0,\dots,S_t$ có đúng $k$ phần tử bằng $s$ và $S_t=s$, nên nó là hàm của $H_t$; luật kỳ vọng lặp đưa chỉ báo ra ngoài kỳ vọng có điều kiện. Tổng theo $t$ có nhiều nhất một số hạng khác $0$, bị chặn bởi $R_{\max}/(1-\gamma)$, nên đổi được thứ tự tổng và kỳ vọng; chia cho $\Pr_\pi(N_e(s)\ge k)$ được kết luận. Ý đầu hỏng với lần ghé cuối cùng: biến cố đó đòi $S_{t+1},\dots,S_T$ khác $s$, nên không là hàm của $H_t$. Ở lượt 1, phần sau lần quay lại Mát ở $t=2$ là lượt $\mathrm M\to\mathrm N\to\mathrm Q$. (≈ 150 âm tiết)
- **Lý do:** TB28, NT4, NT6 (lộ trình ba bước; chỗ giả thiết vào; trường hợp hỏng khi đổi giả thiết). **Mục tiêu:** 1. **Liên kết:** ← mệnh đề; → ý tưởng thuật toán.
- **Quyết định:** tách `B04` của dàn ý (ý tưởng chứng minh sang trang riêng, TB28; mục 7, lệch 5). Vòng 2: ba mục viết bằng lời, bớt ký hiệu lặp (Codex toàn bài 7.2: sáu cụm toán); dòng hai của công thức là kết quả sau khi cộng, cho thấy phép chia cuối; hàm chỉ báo có chú giải (Codex mạch 2, 4.3). "Trực quan." chuyển sang trang mệnh đề, cạnh hình hai lịch sử.

#### `L05-2-06` Ý tưởng: thay kỳ vọng bằng trung bình mẫu
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B05.
- **Mặt trang:**
  - câu nối: "Mỗi lượt có ghé Mát góp một mẫu; lượt độc lập cho mẫu độc lập."
  - hình: `mc-average-deck.svg`, vẽ lại thành hai hàng (rộng 820 px; hàng trên: lượt 1 và lượt 2 thành hai dải trạng thái, lần ghé Mát đầu tiên của mỗi dải khoanh nền vàng, mũi tên xuống mẫu $\tfrac74$ và $-\tfrac12$; hàng dưới: trục số cũ với $v_\pi(\mathrm M)=\tfrac{24}{17}$, $V(\mathrm M)=\tfrac74$ sau lượt 1, $\tfrac58$ sau lượt 2; mục "Hình cần vẽ")
  - "Tương tự đánh giá lặp của Bài 04, nhưng lấy trung bình trên lượt thay kỳ vọng theo $p$."
- **Số đếm:** đo 34; trần 40. Cập nhật tính tay của bước 5 nằm trên hình (hai trạng thái của trục số), không chép thành chữ. Câu nối nói lý do thống kê của việc chỉ lấy lần ghé đầu (Codex 3.2, 7.2): mỗi lượt góp đúng một mẫu, nên các mẫu kế thừa tính độc lập của các lượt.
- **Ghi chú diễn giả:** Lấy Mát làm ví dụ. Sau lượt 1, mẫu lần ghé đầu tiên duy nhất là $G_0=\tfrac74$, nên $V(\mathrm M)=\tfrac74$. Lượt 2 thêm mẫu $G_0=-\tfrac12$, nên $V(\mathrm M)=\tfrac12(\tfrac74-\tfrac12)=\tfrac58$. Đây là Định nghĩa 05.5, ước lượng Monte Carlo: trung bình các mẫu mà quy tắc lần ghé chọn tại $s$. Ước lượng ở mỗi trạng thái không đọc ước lượng ở trạng thái khác. Hai mẫu đều thấp hơn hay cao hơn $\tfrac{24}{17}$ tùy lượt; trung bình tiến về $v_\pi$ khi số lượt tăng. Mạng giá trị của AlphaGo cũng lấy một thế cờ mỗi ván để các mẫu không tương quan; cách chọn đó không trùng với quy tắc lần ghé đầu. (≈ 145 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (tính chất được khai thác, câu "tương tự … nhưng khác ở …", một cập nhật tính tay). **Mục tiêu:** 2. **Liên kết:** ← ý tưởng chứng minh; → quy tắc cập nhật.
- **Quyết định:** giữ `B05` của dàn ý; vòng 1 sửa câu nối và vẽ lại hình thành hai hàng (Codex 3.2, 7.2; điều phối viên mục 4).

#### `L05-2-07` Quy tắc cập nhật: mục tiêu và bước học
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B06.
- **Mặt trang:**
  - "**Định nghĩa.** Quy tắc cập nhật:"
  - hiển thị: $$\tD{V(s)}\leftarrow\underbrace{\tD{V(s)}}_{(1)}+\underbrace{\alpha}_{(2)}\bigl[\underbrace{\underbrace{\tC Y}_{(3)}-\tD{V(s)}}_{(4)}\bigr]$$
  - chú giải: "(1) giá trị cũ · (2) bước học (step size), $\alpha\in(0,1]$ · (3) mục tiêu (update target), từ lượt · (4) sai lệch"
  - hiển thị (thay số, Mát sau lượt 2, `aligned`, mỗi dòng một phép tính): $$\begin{aligned}\tC{-\tfrac12}-\tfrac74&=-\tfrac94\\\tfrac74+\tfrac12\cdot\bigl(-\tfrac94\bigr)&=\tfrac58=\tfrac12\bigl(\tfrac74-\tfrac12\bigr)\end{aligned}$$
  - hình: `update-step-axis-deck.svg` (rộng 760 px; H10 ở mục "Hình cần vẽ": trục số Mát, giá trị cũ $\tfrac74$, mục tiêu $-\tfrac12$, mũi tên sai lệch $-\tfrac94$, mũi tên nửa độ dài tới $\tfrac58$, vạch $v_\pi$ ở $\tfrac{24}{17}$)
  - "**Trực quan.** Giá trị mới đi một phần $\alpha$ của sai lệch."
- **Số đếm:** đo 38; trần 40. Câu nối là dòng định nghĩa; trang trước đã cho trung bình $\tfrac58$, dòng thay số dùng lại. Miền $(0,1]$ của bước học nêu ở đây, trước phi ví dụ $\alpha=2$ của trang kế; mục tiêu được nói bằng lời là một số tính từ dữ liệu (Codex 5.2). Tên tiếng Anh "update rule" không lên trang: nó không có trong bảng thuật ngữ của dàn ý, và trang ở sát trần.
- **Ghi chú diễn giả:** Đây là Định nghĩa 05.7, quy tắc (2.1). Bước học $\alpha$ thuộc $(0,1]$ và có thể đổi theo lần cập nhật, viết $\alpha_n(s)$ ở lần cập nhật thứ $n$ của $s$. Quy tắc sửa một ô $V(s)$ của bảng. Mục tiêu $Y$ là một số tính từ dữ liệu; mọi ô khác của bảng giữ nguyên. Vì $\alpha\le1$, giá trị mới $(1-\alpha)V(s)+\alpha Y$ nằm giữa ước lượng cũ và mục tiêu. Dòng thay số: ước lượng cũ $\tfrac74$, bước học $\tfrac12$, mục tiêu $-\tfrac12$, sai lệch $-\tfrac94$. Mọi phương pháp của bài dùng dạng này, chỉ khác ở mục tiêu và bước học. (≈ 120 âm tiết)
- **Lý do:** NT31 (công thức trung tâm của mạch, bốn số hạng có nhãn, dòng thay số, "Trực quan."); NT32 (`\tC` cho mục tiêu, `\tD` cho giá trị). **Mục tiêu:** 2. **Liên kết:** ← ý tưởng; → trường hợp $\alpha_n=1/n$.
- **Quyết định:** giữ `B06` của dàn ý. Vòng 2: chú giải (3) nói mục tiêu là số tính từ lượt, khớp mục "Số đếm" (Codex toàn bài 4.2); hình trục số cho thấy phép trừ và phép nhân của dòng thay số (Codex mạch 2, 4.5). Trang có hình, trần 40; đo lại ở mục 4.  Vòng 3 (khuôn đường tính): dòng thay số tách sai lệch rồi bước; kết quả $\tfrac58$ khớp trung bình mẫu của trang trước (điều phối viên vòng 3, mục 1).

#### `L05-2-09` Mục tiêu Monte Carlo: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B08.
- **Mặt trang:**
  - câu nối: "Mục tiêu Monte Carlo là lợi tức từ lần ghé $s$ tới hết lượt, không đọc bảng."
  - hình: `mc-target-pair-base.svg` (rộng 820 px; bản deck, tiêu đề khung "mục tiêu Monte Carlo" và "chỉ phần thưởng đầu"; trái: lợi tức gom bốn phần thưởng của lượt 1, $G_0=\tfrac74$ theo lần ghé đầu, $G_2=-3$ theo mọi lần ghé; phải: chỉ $R_1=2$, kỳ vọng $\tfrac32\ne\tfrac{24}{17}$)
  - "Phần thưởng $R_1=2$ không là mục tiêu Monte Carlo, vì nó bỏ mọi phần thưởng sau bước đầu."
- **Số đếm:** đo 35; trần 40. Câu nối là phần cuối của Định nghĩa 05.7. Phi ví dụ là câu đủ, không nhãn; phần kể lại hình không có trên chữ (Codex 6.2, 6.3).
- **Ghi chú diễn giả:** Mục tiêu Monte Carlo gom mọi phần thưởng từ bước $t$ đến hết lượt và không đọc bảng $V$. Ở lượt 1, quy tắc lần ghé đầu tiên dùng mục tiêu $G_0=\tfrac74$ tại Mát; quy tắc mọi lần ghé dùng thêm $G_2=-3$. Phần thưởng $R_1$ có kỳ vọng $r_\pi(\mathrm M)=\tfrac32$, khác $v_\pi(\mathrm M)=\tfrac{24}{17}$, nên quy tắc dùng nó ước lượng phần thưởng một bước chứ không ước lượng giá trị. Ở bài toán khác, chẳng hạn ước lượng phần thưởng trung bình, $R_1$ là một mục tiêu cập nhật hợp lệ. (≈ 125 âm tiết)
- **Lý do:** NT-RL-19 (mục tiêu cập nhật, tầng đầy đủ: ví dụ và phi ví dụ cùng lượt, có số); NT-RL-20 (phi ví dụ nêu đối tượng, thuộc tính, lý do). **Mục tiêu:** 1, 2. **Liên kết:** ← trung bình mẫu; → thuật toán.
- **Quyết định:** giữ `B08` của dàn ý. Vòng 2: câu nối thêm "tới hết lượt" và "không đọc bảng đang học", chỗ mạch 3 đổi (Codex mạch 2, 4.7; Định nghĩa 05.16). Số $\tfrac32$ trên hình giữ: ghi chú tính nó ở phi ví dụ của §2.2.

#### `L05-2-08` Trung bình mẫu là trường hợp $\alpha_n=1/n$
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B07.
- **Mặt trang:**
  - câu nối: "Với $g_n(s)$ là mẫu thứ $n$, $V_n(s)$ là trung bình $n$ mẫu đầu:"
  - hiển thị (`aligned`, hai dòng): $$\begin{aligned}V_n(s)&=\frac{(n-1)V_{n-1}(s)+g_n(s)}{n}\\&=V_{n-1}(s)+\tfrac1n\bigl[g_n(s)-V_{n-1}(s)\bigr]\end{aligned}$$
  - bảng:
    | Sau lượt | $\tD V$ với $\alpha_n=\tfrac1n$ | $\tD V$ với $\alpha=\tfrac12$ |
    |---|---|---|
    | $1$ | $(\tfrac74;-\tfrac12)$ | $(\tfrac78;-\tfrac14)$ |
    | $2$ | $(\tfrac58;-\tfrac{21}4)$ | $(\tfrac3{16};-\tfrac{41}8)$ |
  - "Bước học 2 nằm ngoài $(0,1]$: nó đưa Mát từ 0 tới $\tfrac72$, vượt mục tiêu $\tfrac74$."
- **Số đếm:** đo 34; trần 40. Ký hiệu nội dòng ngoài bảng: $g_n(s)$, $n$, $V_n(s)$, $n$ (TB11; Codex 6.3); khoảng và phân số không chứa ký hiệu. $g_n(s)$ và $V_n(s)$ được định nghĩa ở câu nối, lần đầu lên mặt trang (cổng NT, NT9). Phi ví dụ là câu đủ, không nhãn. Công thức của trang là trường hợp riêng của công thức trung tâm `L05-2-07`, không xếp vào công thức trung tâm (mục 1.7), nên không cần dòng "Trực quan.".
- **Ghi chú diễn giả:** Đẳng thức là Mệnh đề 05.6, trường hợp mục tiêu $g_n(s)$ và bước học $\tfrac1n$ của quy tắc cập nhật: tổng của $n-1$ mẫu đầu bằng $(n-1)V_{n-1}(s)$, nên không cần giữ mọi mẫu. Cột trái là trung bình mẫu, cột phải là bước hằng $\tfrac12$. Tại Mát, hàng hai: $\tfrac74+\tfrac12(-\tfrac12-\tfrac74)=\tfrac58$ và $\tfrac78+\tfrac12(-\tfrac12-\tfrac78)=\tfrac3{16}$. Với bước $\tfrac1n$, mẫu đầu tiên xóa hẳn giá trị khởi tạo; với bước hằng, giá trị khởi tạo còn một phần. Phi ví dụ vi phạm điều kiện $\alpha\le1$ của định nghĩa: giá trị mới không còn nằm giữa ước lượng cũ và mục tiêu. (≈ 125 âm tiết)
- **Lý do:** yêu cầu tác giả 2026-12-27 (quan hệ chung–riêng nói rõ: trung bình mẫu là $\alpha_n=1/n$); NT-RL-19 (bước học tầng gọn: ví dụ hai cột, phi ví dụ có số). **Mục tiêu:** 2. **Liên kết:** ← quy tắc cập nhật; → mục tiêu Monte Carlo.
- **Quyết định:** sửa `B07` của dàn ý (trọng số của bước hằng, Mệnh đề 05.8, chuyển sang `L05-2-17`; phi ví dụ $\alpha=2$ theo ghi chú thay $\alpha_n=1/n^2$ của bảng khái niệm dàn ý; mục 7, lệch 6). Vòng 2: dòng một của công thức cho thấy vì sao bước $\tfrac1n$ cho trung bình mẫu (Codex mạch 2, 4.6; Mệnh đề 05.6). Bảng vẫn là lần ghé đầu tiên từ bảng $0$, nói ở ghi chú diễn giả.

#### `L05-2-10` Thuật toán Monte Carlo lần ghé đầu tiên (MC-LẦN-GHÉ-ĐẦU)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="mc-lan-ghe-dau"`, `data-vai="chinh"`. Mã dàn ý B09.
- **Mặt trang:**
  - "**Thuật toán.** Ước lượng giá trị của chính sách từ các lượt; cập nhật khi mỗi lượt kết thúc."
  - "**Đầu vào:** chính sách, hệ số chiết khấu, số lượt $M$. **Đầu ra:** bảng giá trị $\tD V$, bảng đếm $N$."
  - listing (`div.algo-listing-cols`, hai cột):
    ```
    MC-LẦN-GHÉ-ĐẦU(π, γ, M)
    1  V(s) ← 0, N(s) ← 0 với mọi s
    2  lặp M lần
    3  →  lượt ← SINH-LƯỢT(π)            ▷ bỏ lượt bị cắt
    4  →  G ← TÍNH-LỢI-TỨC(R₁,…,R_T, γ)
    5  →  𝒱 ← ∅                          ▷ trạng thái đã ghé
    6  →  với t = 0, 1, …, T−1
    7  →  →  nếu S_t ∉ 𝒱
    8  →  →  →  thêm S_t vào 𝒱
    9  →  →  →  CẬP-NHẬT-TRUNG-BÌNH(S_t, G_t)
    10 trả (V, N)

    TÍNH-LỢI-TỨC(R₁,…,R_T, γ)
    1  g ← 0
    2  với t = T−1, …, 1, 0
    3  →  g ← R_{t+1} + γ·g
    4  →  G_t ← g
    5  trả (G_0, …, G_{T−1})

    CẬP-NHẬT-TRUNG-BÌNH(s, g)
    1  N(s) ← N(s) + 1
    2  α ← 1/N(s)
    3  V(s) ← V(s) + α·[g − V(s)]
    ```
- **Số đếm:** đo 39 ngoài khối mã; trần 40. Cột trái 10 dòng (thân chính), cột phải 10 dòng (hai thủ tục); mỗi thủ tục ≤ 20 dòng, mỗi cột ≤ 14 dòng (NT-RL-14 bước 6).
- **Ghi chú diễn giả:** Đây là Thuật toán 05.9. Thân chính gọi ba thủ tục: sinh một lượt bằng cách chạy chính sách, tính mọi lợi tức bằng một lần quét ngược, rồi duyệt xuôi và chỉ cập nhật ở lần ghé đầu tiên của mỗi trạng thái. Thuật toán không đọc $p$ ở dòng nào. Với quy tắc mọi lần ghé, bỏ phép thử ở dòng 7 và gọi cập nhật ở mọi $t$. Chữ nghiêng $M$ là số lượt và $N$ là bảng đếm, khác Mát, Nóng viết chữ đứng. (≈ 120 âm tiết)
- **Lý do:** TB31 (câu bài toán, "Đầu vào:", "Đầu ra:", mọi đại lượng có công thức trong bước); NT-RL-14 bước 6 (listing chia hàm con có tên, không lược bước). **Mục tiêu:** 2. **Liên kết:** ← mục tiêu Monte Carlo; → chạy tay lượt 1.
- **Quyết định:** sửa `B09` của dàn ý (tiêu đề viết tên đầy đủ trước chữ viết tắt, lần đầu "MC" lên mặt trang, cổng NT; ba thủ tục như ghi chú; dàn ý ghi `TÍNH-LỢI-TỨC(lượt, γ)`, ghi chú ghi `TÍNH-LỢI-TỨC(R₁,…,R_T, γ)`: theo ghi chú). Vòng 2: phần chữ còn ba ký hiệu nội dòng (Codex toàn bài 7.2); chú thích "hoặc α hằng" bỏ, vì đầu vào không có bước hằng và bước hằng không cho trung bình mẫu (Codex mạch 2, 4.8).

#### `L05-2-11` Chạy tay MC-LẦN-GHÉ-ĐẦU, lượt 1
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B10.
- **Mặt trang:**
  - câu nối: "Từ $\tD V=(0;0)$, $N=(0;0)$ và $\alpha_n=\tfrac1n$, chạy lượt 1:"
  - "Lợi tức tính ngược; lần ghé đầu xét xuôi:" (hiện dần, lượt bấm 1)
  - hiển thị (hiện dần, lượt bấm 1): $$(G_0,G_1,G_2,G_3)=\bigl(\tfrac74,-\tfrac12,-3,-10\bigr)$$
  - bảng (`table.trace.calc`; mỗi hàng một lượt bấm 2–5, hàng có lần ghé đầu là một lời gọi `CẬP-NHẬT-TRUNG-BÌNH`, ô đổi tô):
    | $t$ | $S_t$ | Lần ghé đầu? | $G_t$ | $N(S_t)$ | $\tD{V(S_t)}$ mới |
    |---:|---|---|---:|---:|---|
    | $0$ | $\mathrm M$ | có | $\tfrac74$ | $1$ | $0+1\cdot(\tfrac74-0)=\tfrac74$ |
    | $1$ | $\mathrm N$ | có | $-\tfrac12$ | $1$ | $0+1\cdot(-\tfrac12-0)=-\tfrac12$ |
    | $2$ | $\mathrm M$ | không | $-3$ | $1$ | giữ $\tfrac74$ |
    | $3$ | $\mathrm N$ | không | $-10$ | $1$ | giữ $-\tfrac12$ |
  - "Sau lượt 1: $\tD V=(\tfrac74;-\tfrac12)$." (hiện dần, lượt bấm 6)
- **Số đếm:** đo 31; trần 40.
- **Ghi chú diễn giả:** Lượt bấm đầu là lời gọi `TÍNH-LỢI-TỨC`, cùng bốn số đã tính ngược ở đầu mạch. Bốn hàng sau là vòng duyệt xuôi. Ở $t=0$, Mát chưa có trong tập đã ghé, nên được thêm vào và cập nhật với bước $1/N=1$; ở $t=2$, Mát đã có, nên bảng giữ nguyên. Nóng tương tự ở $t=1$ và $t=3$. Bước học $1$ ở mẫu đầu xóa hẳn giá trị khởi tạo. (≈ 85 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (chạy tay ngay sau listing, mỗi lượt bấm một hàm con, phần đổi tô, fragment chỉ thêm); NT23 (một phép tính mỗi dòng, công thức rồi số); NT-RL-5 (khuôn bảng cố định). **Mục tiêu:** 2. **Liên kết:** ← thuật toán; → lượt 2.
- **Quyết định:** tách `B10` của dàn ý thành hai trang theo lượt (bảy hàng một trang quá cao ở 720 px; mục 7, lệch 7). Vòng 2: hai chiều duyệt nói bằng một câu; dãy lợi tức thành công thức hiển thị (Codex mạch 2, 4.8; Codex toàn bài 7.2). Duyệt xuôi chọn lần ghé đầu; nếu đánh dấu khi duyệt ngược, thuật toán chọn lần ghé cuối (ghi chú diễn giả).

#### `L05-2-12` Chạy tay MC-LẦN-GHÉ-ĐẦU, lượt 2
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B10.
- **Mặt trang:**
  - câu nối: "Tập đã ghé xóa về rỗng; bảng giữ $\tD V=(\tfrac74;-\tfrac12)$, $N=(1;1)$:"
  - hiển thị (hiện dần, lượt bấm 1): $$(G_0,G_1,G_2)=\bigl(-\tfrac12,-3,-10\bigr)$$
  - bảng (cùng khuôn trang trước; mỗi hàng một lượt bấm 2–4):
    | $t$ | $S_t$ | Lần ghé đầu? | $G_t$ | $N(S_t)$ | $\tD{V(S_t)}$ mới |
    |---:|---|---|---:|---:|---|
    | $0$ | $\mathrm M$ | có | $-\tfrac12$ | $2$ | $\tfrac74+\tfrac12(-\tfrac12-\tfrac74)=\tfrac58$ |
    | $1$ | $\mathrm M$ | không, tự chuyển | $-3$ | $2$ | giữ $\tfrac58$ |
    | $2$ | $\mathrm N$ | có | $-10$ | $2$ | $-\tfrac12+\tfrac12(-10+\tfrac12)=-\tfrac{21}4$ |
  - "**Kết luận:** $\tD V=(\tfrac58;-\tfrac{21}4)$, cách $\tD{v_\pi}$ $0{,}79$ ở Mát và $0{,}31$ ở Nóng." (hiện dần, lượt bấm 5)
- **Số đếm:** đo 32; trần 40.
- **Ghi chú diễn giả:** Bảng và bộ đếm giữ nguyên từ lượt 1; tập đã ghé làm lại từ rỗng ở đầu lượt. Ở $t=1$, xe vẫn ở Mát sau chuyển chậm, nhưng Mát đã có trong tập, nên mẫu $-3$ không được dùng. Bước học $\tfrac12$ ở mẫu thứ hai cho trung bình của hai mẫu. Gọi `mc_prediction` của ghi chú trên hai lượt cho cùng kết quả, với $N=(2;2)$. Hai lượt đều kết thúc sớm bằng $-10$, nên cả hai ước lượng thấp hơn giá trị đúng; điều đó là sai số của hai mẫu, không là độ chệch. (≈ 120 âm tiết)
- **Lý do:** như trang trước; lượt 2 có tự chuyển, trường hợp lần ghé không là lần đầu dù liền kề. **Mục tiêu:** 2. **Liên kết:** ← lượt 1; → cài đặt.
- **Quyết định:** tách (như trang trước). Vòng 2: câu nối nói cái gì xóa, cái gì giữ khi sang lượt mới (Codex mạch 2, 4.8); dãy lợi tức thành công thức hiển thị.

#### `L05-2-13` Cài đặt Monte Carlo lần ghé đầu tiên
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B11.
- **Mặt trang:**
  - `ul`:
    - "Lượt bị cắt bị bỏ, nên ước lượng nghiêng về lượt ngắn."
    - "Lợi tức tính ngược một lần từ $G_T=0$."
    - "Lần ghé đầu nhận ra khi duyệt xuôi."
    - "Sang lượt mới, chỉ xóa tập đã ghé; $\tD V$, $N$ giữ nguyên."
- **Số đếm:** đo 40; trần 40. Không đoạn mã trên trang (NT-RL-14 bước 7); tên hàm khớp ghi chú §2.3. Câu dẫn "Từ bảng chạy tay sang mã" bỏ; mục đầu thành câu có chủ thể (Codex 6.3; cổng NT, NT-RL-20).
- **Ghi chú diễn giả:** Đây là Nhận xét 05.10 và hai khối mã của ghi chú. Trạng thái kết thúc giữ $V=0$; vòng duyệt xuôi dừng ở $t=T-1$. Một lượt dừng ở bước $L$ khi $S_L$ chưa kết thúc thiếu mọi phần thưởng sau điểm cắt; bài thực hành Lunar Lander bỏ $42$ trong $2\,000$ lượt. Hàm `mc_prediction` nhận cờ chọn lần ghé đầu tiên hay mọi lần ghé, và bước học hằng hay $1/N(s)$; nó trả thêm số lượt bị bỏ. (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 7 (chỉ điểm cần lưu ý, không mã; mã ở ghi chú và notebook). **Mục tiêu:** 2. **Liên kết:** ← chạy tay; → hội tụ.
- **Quyết định:** sửa `B11` của dàn ý (bốn mục ngắn; số lượt bị cắt sang ghi chú diễn giả vì mật độ). Vòng 2: bốn mục là bốn lỗi cài đặt có thể làm sai kết quả (Codex mạch 2, 4.8); tên hàm `compute_returns`, `mc_prediction` sang ghi chú diễn giả. Mục một thêm hệ quả của việc bỏ lượt bị cắt theo Tình huống 05.2, tách thao tác cài đặt khỏi giả thiết của định lý (Codex toàn bài 6.1).

#### `L05-2-14` Hội tụ: trung bình mẫu lần ghé đầu tiên
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B12.
- **Mặt trang:**
  - "**Định lý.** **Giả thiết:** lượt độc lập, cùng phân phối, kết thúc hầu chắc chắn, xác suất ghé $s$ dương."
  - hiển thị: $$\underbrace{\mathbb E\bigl[V_n(s)\bigr]=\tD{v_\pi(s)}}_{(1)},\qquad\underbrace{\Pr\Bigl(\lim_{n\to\infty}V_n(s)=\tD{v_\pi(s)}\Bigr)=1}_{(2)}$$
  - chú giải: "(1) không chệch (unbiased) · (2) hội tụ hầu chắc chắn (almost surely)"
  - "**Ý tưởng chứng minh.** Xác suất ghé dương cho vô hạn mẫu; luật mạnh số lớn cho (2)."
- **Số đếm:** đo 50; trần 50 (NT-RL-15(b); điều phối viên vòng 1: trần 50 cho mọi trang "Hội tụ: …" không hình, thay rủi ro 14 của dàn ý, mục 7 lệch 14). Giả thiết quyết định lên mặt trang: lượt độc lập, kết thúc, xác suất ghé dương (Codex 5.1); giả thiết chung ở `L05-1-02`. Số mẫu $n$ và số lượt $M$ tách bằng hai dòng hiển thị và chú giải (Codex 2, 5.1). Dòng cuối tách hai tính chất bằng phản ví dụ của ghi chú (Codex 5.2). $\sigma^2(s)$ được gọi tên ở câu nối của trang kế, nơi nó được thế số.
- **Ghi chú diễn giả:** Đây là Định lý 05.12 với ba kết luận (a), (b), (c); xác suất ghé dương đúng ở Mát và Nóng. Ước lượng không chệch nghĩa là kỳ vọng bằng số cần ước lượng; hội tụ hầu chắc chắn nghĩa là dãy ước lượng tiến về số đó với xác suất $1$ (Định nghĩa 05.11). Ước lượng chỉ giữ mẫu đầu $g_1(s)$ có kỳ vọng $v_\pi(s)$ ở mọi $n$ nhưng không đổi khi thêm lượt: nó không chệch mà không hội tụ. Lộ trình: mỗi lượt có ghé $s$ góp đúng một mẫu, nên các mẫu độc lập cùng phân phối; Mệnh đề 05.4 cho kỳ vọng; lợi tức bị chặn bởi $R_{\max}/(1-\gamma)$ nên phương sai hữu hạn; luật mạnh số lớn cho hội tụ, áp dụng cho số mẫu rồi cho trung bình. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (điểm bất động và điều kiện hội tụ, nêu giả thiết quyết định trên mặt trang); NT31 (chú giải từng vế). **Mục tiêu:** 4. **Liên kết:** ← cài đặt; → phương sai trên xe đua.
- **Quyết định:** tách `B12` của dàn ý (phát biểu ở trang này; số lượt cần thiết ở trang kế; bốn cấu hình ở `L05-2-16`, `L05-2-17`). Vòng 2: thêm "cùng phân phối đầu" (Định lý 05.12; Codex toàn bài 4.2); ba kết luận có nhãn, $\sigma^2(s)$ gọi tên ở lần xuất hiện đầu (Codex toàn bài 7.3); một dòng lý do nối giả thiết với hội tụ (Codex toàn bài 4.2, 8; Codex mạch 2, 4.9). Câu phản ví dụ "chỉ giữ mẫu đầu" sang ghi chú diễn giả theo đề nghị của Codex toàn bài 4.2, vì trang ở trần 50.  Vòng 3 (khuôn mắt xích): dòng ý tưởng chứng minh nêu hai lần dùng luật mạnh số lớn của Định lý 05.12, xác suất ghé dương cho số mẫu tăng vô hạn, rồi trung bình mẫu hội tụ (Codex toàn bài vòng 3, mục 4.2); kết luận (b) về phương sai chuyển sang `L05-2-15`, nơi nó được dùng.  Vòng cuối (ký hiệu): bỏ $V^{(M)}$ chưa định nghĩa, (2) viết theo $V_n$; tiêu đề nêu trung bình mẫu, tức bước $1/n$ (Claude mạch 2 vòng 3, mục 1).

#### `L05-2-16` Hội tụ: Monte Carlo mọi lần ghé
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B12 (dòng mọi lần ghé).
- **Mặt trang:**
  - "**Định lý.** Thêm giả thiết: số lần ghé có kỳ vọng hữu hạn."
  - "Ước lượng mọi lần ghé hội tụ hầu chắc chắn về $\tD{v_\pi(s)}$."
  - hình: `shared-tail-deck.svg` (rộng 820 px; H11 ở mục "Hình cần vẽ": dải lượt 1, hai ngoặc lợi tức từ Mát ở bước 0 và bước 2, phần chung tô nền vàng, nhãn "không độc lập")
  - "Luật mạnh số lớn áp cho tổng lợi tức và tổng số lần ghé."
- **Số đếm:** đo 39; trần 40 (trang có hình; tiêu đề "Hội tụ: …" nhưng có hình, nên trần 40). Vòng 2: tách khỏi trang bước hằng (Codex mạch 2, 4.10; Codex toàn bài 4.2): trang chỉ nói lựa chọn "mẫu nào", trang sau nói "trọng số bao nhiêu". "Thêm vào giả thiết trên" giữ các giả thiết của `L05-2-14` (Codex toàn bài 6.1). Ý tưởng chứng minh một dòng theo đoạn sau Định lý 05.13 của ghi chú.
- **Ghi chú diễn giả:** Đây là Định lý 05.13: như Định lý 05.12, thêm $\mathbb E[N_e(s)]<\infty$. Trên lượt 1, lợi tức từ Mát ở bước 0 gom bốn phần thưởng $2,1,2,-10$, lợi tức từ bước 2 gom hai phần thưởng cuối $2,-10$; hai mẫu $\tfrac74$ và $-3$ cùng chứa phần thưởng $-10$. Ước lượng mọi lần ghé là tổng các lợi tức chia tổng số lần ghé; mỗi tổng cộng theo các lượt độc lập. Ở số lượt hữu hạn, ước lượng có thể chệch, vì kỳ vọng của một tỉ số khác tỉ số hai kỳ vọng khi mẫu số ngẫu nhiên (Nhận xét 05.14). (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 8; NT30 (phần đuôi chung vẽ thành hai ngoặc). **Mục tiêu:** 4. **Liên kết:** ← số lượt; → bước học hằng.
- **Quyết định:** tách (vòng 2: v1 `L05-2-17` thành hai trang; mục 7, lệch 16).

#### `L05-2-15` Phương sai và số lượt trên xe đua
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B12.
- **Mặt trang:**
  - câu nối: "Mọi lượt bắt đầu ở Mát, nên số lượt bằng số mẫu; $\sigma^2$ tính từ mô hình thật."
  - hiển thị (`aligned`, ba dòng; dòng một là kết luận (b) của Định lý 05.12): $$\begin{aligned}\operatorname{Var}\bigl(V_n(s)\bigr)&=\frac{\sigma^2(s)}{n}\\\sigma^2(\mathrm M)&=\mathbb E[G_0^2]-\tD{v_\pi(\mathrm M)}^2=\tfrac{9688}{1649}-\tfrac{576}{289}\approx3{,}882\\\frac{\sigma(\mathrm M)}{\sqrt n}\le0{,}1&\iff n\ge\frac{3{,}882}{0{,}01}\approx388{,}2\end{aligned}$$
  - "Cần ít nhất $389$ lượt để độ lệch chuẩn không vượt $0{,}1$."
- **Số đếm:** đo 30; trần 40. Không hình: trang là dòng thay số của công thức phương sai (NT31). Câu nối nói rõ $3{,}882$ là số phân tích tính từ mô hình thật, không là dữ liệu tác tử có (Codex 3.2), và tại Mát số mẫu bằng số lượt.
- **Ghi chú diễn giả:** Đây là Ví dụ 05.7. Mômen bậc hai $m(s)=\mathbb E[G_t^2\mid S_t=s]$ thỏa một hệ tuyến tính cùng dạng phương trình Bellman, $m=c+\gamma^2P_\pi m$, với $c(s)=\mathbb E[R_{t+1}^2\mid s]+2\gamma\,\mathbb E[R_{t+1}v(S_{t+1})\mid s]$; giải được $m(\mathrm M)=\tfrac{9688}{1649}\approx5{,}875$. Ở Nóng, phương sai của lợi tức là khoảng $28{,}9$, lớn gần bảy lần. Với độ lệch chuẩn $0{,}2$, cần $98$ lượt. (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (độ chệch và phương sai; số tính lại trên ví dụ). **Mục tiêu:** 4. **Liên kết:** ← định lý; → bốn cấu hình.
- **Quyết định:** tách (như trang trước). Vòng 2: câu nối nói $\tfrac{9688}{1649}$ là kết quả của hệ mômen bậc hai trong Ví dụ 05.7 (Codex toàn bài 4.2); câu kết nói độ lệch chuẩn của ước lượng, không hứa sai số thực nhỏ hơn $0{,}1$ (Codex mạch 2, 4.9).  Vòng 3: kết luận phương sai của Định lý 05.12 đứng ở dòng một của công thức, có đường tính tới $389$ lượt; câu nối nói vì sao số lượt bằng số mẫu (Codex toàn bài vòng 3, mục 4.2); câu "gấp bốn số lượt" sang ghi chú diễn giả.  Vòng cuối: câu nối nói $\sigma^2$ tính từ mô hình thật, vì tác tử không biết $p$ (Claude toàn bài vòng 4, mục 8.3); nghĩa "phương sai một mẫu" ở dòng một của công thức.

#### `L05-2-17` Bước học hằng: trọng số của các mẫu
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B07 (bước hằng).
- **Mặt trang:**
  - hiển thị (bước hằng $\alpha$; số hiệu mệnh đề không lên mặt trang): $$V_n=(1-\alpha)^nV_0+\sum_{i=1}^{n}\alpha(1-\alpha)^{n-i}g_i$$
  - hình: `constant-step-weights-deck.svg` (rộng 560 px; thanh ba đoạn "khởi tạo" $\tfrac14$, "mẫu 1" $\tfrac14$, "mẫu 2" $\tfrac12$ nền vàng, mũi tên "mẫu mới hơn"; H2)
  - hiển thị (thay số, Mát sau hai lượt, $\alpha=\tfrac12$): $$\tfrac14\cdot\tD0+\tfrac14\cdot\tC{\tfrac74}+\tfrac12\cdot\bigl(\tC{-\tfrac12}\bigr)=\tD{\tfrac3{16}}$$
  - "Mẫu mới luôn giữ một nửa trọng số, nên ước lượng dao động mãi."
  - "Với các mẫu lần ghé đầu độc lập, phương sai tiến tới $\tfrac{\alpha\sigma^2}{2-\alpha}$, ở Mát khoảng $1{,}29$, không về 0."
- **Số đếm:** đo 34; trần 40 (trang có hình). Vòng 2: nhãn hình là "khởi tạo, mẫu 1, mẫu 2", khớp công thức với $n=2$ (điều phối viên vòng 2; tệp đã vẽ). Dòng thay số cho đúng $\tfrac3{16}$ của bảng `L05-2-08` (Codex toàn bài 4.2). Phương sai giới hạn ghi rõ cấu hình: mẫu lần ghé đầu, độc lập (Codex mạch 2, 4.10: $1{,}29$ không là phương sai của mọi lần ghé).
- **Ghi chú diễn giả:** Đây là phần bước hằng của Nhận xét 05.14 và Mệnh đề 05.8. Giá trị khởi tạo còn trọng số $(1-\alpha)^n$, nên với $V_0=0$ kỳ vọng của $V_n$ là $(1-(1-\alpha)^n)v_\pi(s)$; sau hai lượt ở Mát là $\tfrac34\cdot\tfrac{24}{17}=\tfrac{18}{17}$. Với các mẫu độc lập cùng phân phối, $\operatorname{Var}(V_n)=(1-\alpha)^2\operatorname{Var}(V_{n-1})+\alpha^2\sigma^2$, có giới hạn $\tfrac{\alpha\sigma^2}{2-\alpha}=\tfrac{3{,}882}{3}\approx1{,}29$. Kỳ vọng tiến về $v_\pi(s)$, nhưng bảng dao động quanh nó. (≈ 130 âm tiết)
- **Lý do:** NT-RL-14 bước 8; công thức trọng số không là công thức trung tâm của mạch, nên không gắn nhãn (NT31 áp cho `L05-2-07`); NT30. **Mục tiêu:** 4. **Liên kết:** ← mọi lần ghé; → chi phí.
- **Quyết định:** tách (vòng 2, như trang trước).

#### `L05-2-18` Chi phí: chờ hết lượt
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B13.
- **Mặt trang:**
  - câu nối: "389 lượt từ Mát dài khoảng 3 100 bước; mỗi cập nhật phải chờ hết lượt."
  - hình: `episode-length-deck.svg` (rộng 820 px; cột xác suất của độ dài lượt $T$ từ Mát; cao nhất ở $T=2$, $T=3$, mỗi cột $\tfrac18$; vạch trung bình $8$; đuôi $T>20$ khoảng $0{,}051$)
  - "Mỗi lượt tốn $O(T)$ phép tính; bộ nhớ $O(\lvert\mathcal S\rvert)$ cho hai bảng, và $O(T)$ cho lượt đang giữ."
- **Số đếm:** đo 34; trần 40.
- **Ghi chú diễn giả:** Đây là Nhận xét 05.15 và phần cuối Ví dụ 05.7. Từ Mát, xe sang Nóng với xác suất $\tfrac14$ mỗi bước; từ Nóng, xe vào Quá nhiệt với xác suất $\tfrac12$. Giải hệ cho độ dài trung bình $8$ bước từ Mát và $4$ từ Nóng. Phân phối lệch phải: khoảng $5\,\%$ số lượt dài hơn $20$ bước. $389$ lượt dài trung bình $8$ bước là khoảng $3\,100$ bước tương tác, và mỗi cập nhật chờ tới cuối lượt chứa nó. Hàm `compute_returns` cần mọi phần thưởng của lượt, nên phải giữ cả lượt. (≈ 115 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (chi phí thời gian, bộ nhớ, số mẫu); giới hạn có số mở mạch 3 (bước 9). **Mục tiêu:** 4. **Liên kết:** ← bốn cấu hình; → câu hỏi.
- **Quyết định:** giữ `B13` của dàn ý. Vòng 2: câu nối nối số lượt của trang phương sai với số bước tương tác (Codex mạch 2, 4.11; Ví dụ 05.7).

#### `L05-2-19` Câu hỏi: cấu hình không chệch tại Mát, từ bảng 0
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B14.
- **Mặt trang:**
  - "**Câu hỏi:** Cấu hình nào bảo đảm không chệch?"
  - danh sách lựa chọn (`ol type="A"`):
    - "lần ghé đầu, $\alpha_n=1/n$"
    - "lần ghé đầu, $\alpha=\tfrac12$"
    - "mọi lần ghé, $\alpha_n=1/n$"
    - "cả ba"
  - "**Lời giải:** A. Chỉ A có định lý không chệch; C chỉ có hội tụ." (hiện dần)
  - hiển thị (hiện dần; B giữ trọng số $\tfrac14$ của bảng đầu): $$\text{B:}\quad\mathbb E\bigl[V_2(\mathrm M)\bigr]=\bigl(1-\tfrac14\bigr)\tfrac{24}{17}=\tfrac{18}{17}\ne\tD{v_\pi(\mathrm M)}$$
- **Số đếm:** đo 39; trần 40. Câu hỏi nói rõ đại lượng là số lượt (Codex 5.1); ở Mát mỗi lượt cho một mẫu lần ghé đầu, nên số lượt bằng số mẫu. Lời giải của C viết "có thể chệch", với hữu hạn lượt như câu hỏi, theo Nhận xét 05.14 (Codex 5.1); lý do, mẫu trong một lượt chung phần đuôi, đã ở `L05-2-03`, `L05-2-16` và ở ghi chú diễn giả (cổng NT cho giữ khi trang sát trần).
- **Ghi chú diễn giả:** Phương án B dựa trên khẳng định "Monte Carlo không chệch" của deck nguồn (tr. 23) áp cho mọi bước học; C và D mở rộng cùng khẳng định cho mọi lần ghé. Với B, công thức trọng số cho $n=2$ có trọng số $\tfrac14$, $\tfrac14$, $\tfrac12$ của giá trị khởi tạo, mẫu một và mẫu hai, nên kỳ vọng là $\tfrac34\cdot\tfrac{24}{17}=\tfrac{18}{17}$; độ chệch giảm như $(\tfrac12)^n$. Với C, trạng thái tự chuyển của Bài tập 05.8 cho ước lượng mọi lần ghé chệch ở số lượt hữu hạn (Nhận xét 05.14), vì các mẫu trong một lượt chung phần đuôi; khi số lượt tăng, độ chệch đó về $0$. (≈ 150 âm tiết)
- **Lý do:** NT33 (trắc nghiệm dựng trên hiểu nhầm có nguồn, mục 1.9; sau ý chính cuối của mạch; lời giải trên mặt trang). **Mục tiêu:** 4. **Liên kết:** ← chi phí; → bài tập.
- **Quyết định:** sửa `B14` của dàn ý (câu hỏi "mẫu của lần ghé đầu tiên" hỏi lại số đã in ở bảng `L05-2-03`, trái NT33; thay bằng câu hỏi của mục 1.9; mục 7, lệch 8). Vòng 2: câu hỏi nói rõ trạng thái Mát và số lượt dương (Codex toàn bài 4.2; Codex mạch 2, 4.12: định lý phát biểu theo số mẫu, và Mát được ghé ở mọi lượt); lời giải nêu lý do của B và C, phép tính của B thành công thức hiển thị.  Vòng 3: câu hỏi hỏi phạm vi bảo đảm; lý do loại C nói trọng số theo số lần ghé, vì mẫu số ngẫu nhiên tự nó không gây chệch (Codex toàn bài vòng 3, ưu tiên 1.4; Nhận xét 05.14).  Vòng cuối (câu cụt): lời giải dựa vào hai định lý `L05-2-14`, `L05-2-16`; "Tại Mát, từ bảng 0" lên tiêu đề (Claude mạch 2 vòng 3, mục 4).

#### `L05-2-20` Bài tập: Monte Carlo lần ghé đầu tiên trên lượt 3 và lượt 1
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="mc-lan-ghe-dau"`. Mã dàn ý B15.
- **Mặt trang:**
  - câu nối: "Lượt 3, sinh theo $\pi_{\mathrm{deu}}$ với $\tB\gamma=\tfrac12$, có hai tự chuyển:"
  - bảng (cùng khuôn `L05-1-07`):
    | Lượt | Dãy của lượt | $T$ |
    |---|---|---:|
    | lượt 3 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $4$ |
    | lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $4$ |
  - "**Câu hỏi:** Từ $\tD V=(0;0)$, $N=(0;0)$, $\alpha_n=1/n$, chạy MC-LẦN-GHÉ-ĐẦU trên lượt 3 rồi lượt 1; ghi từng cập nhật."
- **Số đếm:** đo 35; trần 40. Không lời giải trên mặt trang. Số hiệu Bài tập 05.9(d) ở ghi chú diễn giả và ở trang "Bài tập về nhà".
- **Ghi chú diễn giả:** Đây là Bài tập 05.9(d), với $\gamma=\tfrac12$. Bài kiểm việc chạy thuật toán trên dữ liệu mới: tính lợi tức bằng truy hồi ngược, nhận ra lần ghé đầu khi trạng thái tự chuyển, và giữ bảng đếm qua hai lượt. Câu (a) của bài trong tệp bài tập viết lại thủ tục thành một vòng duyệt ngược; vòng đó cho cùng các giá trị. Gợi ý: lượt 3 ghé Mát ở $t=0,1$ và Nóng ở $t=2,3$; lợi tức của lượt 1 đã có ở trang chạy tay lượt 1. Lời giải ở tệp bài tập. (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 10 (đề một bài của `exercises.md` thuộc mạch); NT-RL-10 (năng lực và "Gợi ý:" ở ghi chú diễn giả); điều phối viên 2026-12-30 (bài tập đã chốt, commit db89d39, đề xuất 05.9(d) cho trang bài tập). Bảng dữ liệu cùng khuôn với trang hai lượt. Lượt 3 xuất hiện lần đầu ở đây; bài tổng hợp `L05-4-13` dùng lại. **Mục tiêu:** 2. **Liên kết:** ← câu hỏi; → tiêu đề mạch 3.
- **Quyết định:** sửa `B15` của dàn ý (05.9(d) thay 05.1: 05.1 nằm ở ghi chú, không ở `exercises.md`; mục 7, lệch 9). Vòng 2: câu nối ghi lại $\gamma$ để đề tự đủ dữ kiện (Codex mạch 2, 4.13).

**Thời lượng mạch 2:** 34 phút (tiêu đề 0,5; tính chất `L05-2-01`–`L05-2-05` 9,5; ý tưởng và quy tắc `L05-2-06`–`L05-2-09` 7; thuật toán và chạy tay 6; cài đặt 1,5; đánh giá `L05-2-14`–`L05-2-18` 6,5; câu hỏi 2; bài tập 1). Vòng 2: nửa phút từ phần tính chất (định nghĩa và ví dụ gộp một trang) sang phần đánh giá (mọi lần ghé và bước hằng tách hai trang).

### Mạch 3. Sai phân thời gian TD(0)

`#/3`, `data-mach="cai-tien" data-bai-toan="1"`, 17 trang, 34 phút. Ghi chú: `## 3.` (§3.1–§3.4). Cải tiến, vòng rút gọn (NT-RL-14 bước 9, rồi ý tưởng, listing với dòng đổi tô màu, chạy tay, đánh giá) cộng các kết quả độ chệch, phương sai, hội tụ của ghi chú §3.3–§3.4, vì mục tiêu học tập 3 và 4 cần chúng.

**Dòng dẫn (cho người viết, không lên trang):** mạch thay phần đuôi của lợi tức bằng giá trị ước lượng của trạng thái kế tiếp, để cập nhật sau mỗi chuyển, rồi trả giá cho việc đó: mục tiêu chệch khi bảng còn sai, đổi lại phương sai một bước.

**Câu chuyện.** Monte Carlo chờ hết lượt, và dưới một chính sách không bao giờ kết thúc thì không cập nhật lần nào. Hệ thức $G_t=R_{t+1}+\gamma G_{t+1}$ cho phép dừng sau một bước và thay $G_{t+1}$ bằng $V(S_{t+1})$: chuyển đầu của lượt 1 cho mục tiêu $2$ và $V(\mathrm M)=1$ ngay. Mục tiêu này đọc bảng đang học (bootstrap); tổng chiết khấu các sai số TD bằng sai số Monte Carlo khi bảng cố định. Hai lượt cho bảng $(\tfrac{93}{128};-\tfrac{117}{16})$. Kỳ vọng của mục tiêu là $T_\pi V$, nên chệch khi $V\ne v_\pi$; mục tiêu lý tưởng có phương sai không lớn hơn lợi tức; với bước Robbins–Monro, bảng hội tụ hầu chắc chắn về $v_\pi$.

**Thứ tự trên deck:** `L05-3-00` (điểm vào mạch 3) → giới hạn `L05-3-01` → ý tưởng `L05-3-02` → mục tiêu và sai số TD `L05-3-03` → mục tiêu bootstrap `L05-3-04`, `L05-3-05` → quan hệ với Monte Carlo `L05-3-06` → thuật toán `L05-3-07` → chạy tay `L05-3-08`, `L05-3-09` → cài đặt `L05-3-10` → đánh giá `L05-3-11`–`L05-3-14` → câu hỏi `L05-3-15` → bài tập `L05-3-16`.

**Cụm khái niệm** (NT-RL-19): mục tiêu bootstrap (tầng đầy đủ: nhu cầu `L05-3-01`, `L05-3-02`; định nghĩa `L05-3-04`; ví dụ và phi ví dụ `L05-3-05`; quan hệ: mục tiêu Monte Carlo là mục tiêu không bootstrap, trường hợp riêng $\gamma=0$; tính chất `L05-3-06`, `L05-3-11`); mục tiêu TD và sai số TD (tầng gọn, `L05-3-03`); mục tiêu một bước lý tưởng (phụ, `L05-3-12`).

#### `L05-3-00` Sai phân thời gian TD(0) (điểm vào mạch 3)
- **Dữ liệu:** `section.strand-title`, `id="mach-3"`, `data-buoc="tieu-de-mach"`. Mã dàn ý C00.
- **Mặt trang:**
  - h2: `span.strand-number` "3." + "Sai phân thời gian TD(0)"
  - `p.strand-keys strand-keys-list`, năm `span.key`:
    - "TD(0) cập nhật sau mỗi chuyển, kể cả khi lượt không kết thúc"
    - "mục tiêu TD đọc giá trị ước lượng của trạng thái kế tiếp"
    - "khi bảng cố định, sai số Monte Carlo bằng tổng chiết khấu các sai số TD"
    - "mục tiêu TD có thể chệch khi bảng sai; mục tiêu lý tưởng có phương sai không lớn hơn lợi tức"
    - "cập nhật vô hạn lần và bước học giảm đủ chậm (Robbins–Monro) là điều kiện đủ để TD(0) dạng bảng hội tụ về $v_\pi$"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: quy tắc cập nhật và thuật toán Monte Carlo lần ghé đầu tiên, không chệch nhưng chờ hết lượt, trung bình $8$ bước từ Mát. Việc của mạch: đổi mục tiêu để cập nhật sau mỗi chuyển, rồi đo cái giá của mục tiêu mới. Đầu ra: thuật toán TD(0), bảng $(\tfrac{93}{128};-\tfrac{117}{16})$ sau hai lượt, độ chệch và phương sai của mục tiêu TD, định lý hội tụ, và giới hạn: kết quả phụ thuộc thứ tự các lượt. (≈ 95 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 3, 4. **Liên kết:** ← bài tập mạch 2; → Monte Carlo chờ hết lượt.
- **Quyết định:** sửa `C00` của dàn ý (khóa mới theo dàn ý; bỏ dòng dẫn). Vòng 1: khóa thứ hai mang điều kiện "khi bảng cố định" (Codex 6.3). Vòng 2: năm khóa ngắn hơn, khóa đầu là kết quả thực hành "cập nhật sau mỗi chuyển"; khóa bốn nói "có thể chệch"; khóa năm nói "điều kiện đủ" (Codex mạch 3, 4.2; chốt 2 của điều phối viên áp cho cả mạch 3). Khóa vẫn là câu nêu kiến thức thu được, theo yêu cầu chung của tác giả, nên không rút thành cụm danh từ trần như đề xuất.

#### `L05-3-01` Monte Carlo chờ hết lượt
- **Dữ liệu:** `data-buoc="cai-tien"`. Mã dàn ý C01.
- **Mặt trang:**
  - hình: `update-times-deck.svg` (rộng 820 px; trên: lượt 1, hàng Monte Carlo cập nhật sau bước $4$, hàng TD(0) sau mỗi chuyển; dưới: lượt dưới $\pi_1$ không kết thúc, hàng Monte Carlo trống, hàng TD có dấu cập nhật ở từng chuyển, vạch cắt "giới hạn $L$" rồi đường chạy tiếp nét đứt; lớp mới H12 ở mục "Hình cần vẽ")
  - "Chính sách $\pi_1$ chọn nhanh ở Mát, chậm ở Nóng: xe không bao giờ vào Quá nhiệt."
  - "Dưới $\pi_1$, Monte Carlo không cập nhật lần nào, dù $\tD{v_{\pi_1}}=(\tfrac72;\tfrac52)$."
- **Số đếm:** đo 28; trần 40. Câu nối bỏ: hàng "chờ hết lượt" của hình đã nói thời điểm cập nhật (NT30; Codex 6.2); giữ câu giải thích vì sao $\pi_1$ không kết thúc.
- **Ghi chú diễn giả:** Mạch 2 kết thúc với hai giới hạn có số: cần khoảng $389$ lượt cho độ lệch chuẩn $0{,}1$ ở Mát, và mỗi cập nhật chờ hết lượt chứa nó, trung bình $8$ bước. Dưới $\pi_1$, Mát chỉ có hành động nhanh, sang Mát hay Nóng; Nóng chỉ có hành động chậm, về Mát hay ở lại Nóng. Giá trị $(\tfrac72;\tfrac52)$ là nghiệm của phương trình Bellman kỳ vọng với $\gamma=\tfrac12$. Mọi lượt bị cắt ở số bước tối đa, nên Monte Carlo bỏ mọi lượt. (≈ 110 âm tiết)
- **Lý do:** NT-RL-14 bước 9 (cải tiến mở bằng giới hạn cụ thể của thuật toán trước, không bằng tên hay mã giả). **Mục tiêu:** 4. **Liên kết:** ← tiêu đề mạch; → ý tưởng một bước.
- **Quyết định:** giữ `C01` của dàn ý (tên $\pi_1$ giải thích ở lần dùng đầu, yêu cầu tác giả 2026-12-27). Vòng 2: "không có lợi tức nào" thành "không cập nhật lần nào": lợi tức chiết khấu vẫn xác định khi lượt vô hạn (Codex mạch 3, 4.2). Hàng TD và vạch cắt trên hình nối với trang cài đặt `L05-3-10`.

#### `L05-3-02` Ý tưởng: một bước rồi dùng giá trị ước lượng
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="td0"`. Mã dàn ý C02.
- **Mặt trang:**
  - câu nối: "Trở lại chính sách chọn đều. Từ $G_t=\tA{R_{t+1}}+\tB\gamma G_{t+1}$, thay $G_{t+1}$ chưa biết bằng $\tD{V(S_{t+1})}$:"
  - hình (`figure.trace-stack`): nền `td-backup-base.svg`, bốn lớp `td-backup-l1.svg`…`td-backup-l4.svg` (rộng 820 px; trái: cây chuyển từ Mát của Bài 04, mọi nhánh có xác suất, nhãn "kỳ vọng theo $p$"; phải: một chuyển Mát sang Nóng, phần thưởng $2$, bảng trước chuyển hai ô $0$ và $0$, mũi tên từ ô Nóng tới phép tính "$2+\gamma\cdot0=2$, $\gamma=\tfrac12$", dưới cùng trục số $0$, $1$, $2$: vạch $0$ "dự báo cũ", vạch $2$ "mục tiêu", mũi tên dừng ở $1$ ghi "$\alpha=\tfrac12$"; hiện dần: chuyển, đọc ô Nóng, mục tiêu, sửa ô Mát; lớp mới H13)
  - "Bước học $\alpha=\tfrac12$ kéo dự báo ở Mát đi nửa đường tới mục tiêu 2."
- **Số đếm:** đo 29; trần 40. Cập nhật tính tay nằm ở khung phải của hình.
- **Ghi chú diễn giả:** Đây là Ví dụ 05.8. Chuyển đầu của lượt 1: $S_0=\mathrm M$, $R_1=2$, $S_1=\mathrm N$, bảng $V=(0;0)$, $\alpha=\tfrac12$, $\gamma=\tfrac12$. Mục tiêu $Y_0=2+\tfrac12\cdot0=2$; sai lệch $\delta_0=2-0=2$; giá trị mới $V(\mathrm M)=0+\tfrac12\cdot2=1$. Bảng đổi sau một bước, khi lượt chưa kết thúc. Khung trái cần mọi xác suất của Ví dụ 03.1; khung phải chỉ cần một chuyển đã xảy ra. Cả hai đọc giá trị ước lượng của trạng thái kế tiếp. (≈ 115 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (vòng rút gọn: ý tưởng; "tương tự … nhưng …"; một cập nhật tính tay). **Mục tiêu:** 3. **Liên kết:** ← giới hạn; → mục tiêu và sai số TD.
- **Quyết định:** sửa `C02` của dàn ý (số của xe đua, hình mới). Vòng 2: hình hoàn thành đường tính từ phần thưởng $2$ tới giá trị mới $1$, có bảng trước chuyển và trục số; hai số $\tfrac12$ mang hai nhãn khác nhau, $\gamma$ ở phép tính mục tiêu, $\alpha$ ở mũi tên (Codex mạch 3, 4.1 và 7.1; Codex toàn bài). Câu so sánh với Bài 04 thay bằng nhãn "kỳ vọng theo $p$" ở khung trái.  Vòng 3: câu nối báo hiệu trở lại chính sách chọn đều sau lượt dưới $\pi_1$ của trang trước (Codex toàn bài vòng 3, ưu tiên 2.7).

#### `L05-3-03` Mục tiêu TD và sai số TD
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="td0"`. Mã dàn ý C03.
- **Mặt trang:**
  - "**Định nghĩa.** Mục tiêu TD (TD target) $\tC{Y_t}$ là (1) + (2); sai số TD (TD error):"
  - hiển thị: $$\tD{V(S_t)}\leftarrow\tD{V(S_t)}+\alpha\,\delta_t,\qquad\delta_t=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB\gamma\,\tD{V(S_{t+1})}}_{(2)}-\underbrace{\tD{V(S_t)}}_{(3)}$$
  - chú giải: "(1) thưởng vừa nhận · (2) giá trị kế, chiết khấu · (3) dự báo cũ"
  - hiển thị (thay số, lượt 1, $t=1$, bảng sau trang trước, `aligned`, mỗi dòng một phép tính): $$\begin{aligned}\tC{Y_1}&=\tA1+\tfrac12\cdot\underbrace{\tD1}_{V(\mathrm M)}=\tfrac32\\\delta_1&=\tfrac32-\underbrace{\tD0}_{V(\mathrm N)}=\tfrac32,\qquad\tD{V(\mathrm N)}\leftarrow0+\tfrac12\cdot\tfrac32=\tfrac34\end{aligned}$$
  - "**Trực quan.** Dự báo dịch theo dấu của sai số."
- **Số đếm:** đo 40; trần 40. Hai công thức hiển thị (TB12): quy tắc với sai số TD có nhãn, rồi dòng thay số.
- **Ghi chú diễn giả:** Đây là Định nghĩa 05.16, với $V(s)=0$ ở mọi trạng thái kết thúc. Số hạng (2) đứng chỗ $\gamma G_{t+1}$ chưa biết. Cập nhật TD(0) là quy tắc cập nhật của mạch 2 với mục tiêu $Y_t$, nên sai lệch $Y_t-V(S_t)$ chính là $\delta_t$. Dòng thay số: sau chuyển đầu, $V(\mathrm M)=1$; chuyển Nóng sang Mát có phần thưởng $1$, nên $Y_1=\tfrac32$, $\delta_1=\tfrac32$ và $V(\mathrm N)$ mới là $\tfrac34$. Độ bất ngờ dương: điều vừa xảy ra tốt hơn dự báo. Khi $V=v_\pi$, phần thưởng cộng giá trị chiết khấu của nơi vừa tới có cùng kỳ vọng với $V(S_t)$ theo phương trình Bellman kỳ vọng. (≈ 140 âm tiết)
- **Lý do:** NT31 (công thức trung tâm thứ hai, ba số hạng có nhãn, dòng thay số, "Trực quan."); NT32 (`\tA` phần thưởng, `\tB` chiết khấu, `\tC` mục tiêu, `\tD` giá trị, cố định cả deck). **Mục tiêu:** 3. **Liên kết:** ← ý tưởng; → mục tiêu bootstrap.
- **Quyết định:** sửa `C03` của dàn ý. Vòng 2: chú giải (2) nói phần chiết khấu; "Trực quan." nói hướng của cập nhật thay cho "độ bất ngờ" (Codex mạch 3, 4.1; Codex toàn bài).  Vòng 3 (khuôn đường tính): dòng thay số ghi ô nào được đọc bằng nhãn dưới số; $V(\mathrm M)=1$ là kết quả của trang trước (Claude mạch 3 vòng 2, P5).

#### `L05-3-04` Mục tiêu bootstrap
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="td0"`. Mã dàn ý C04 (phần định nghĩa).
- **Mặt trang:**
  - "**Định nghĩa.** Mục tiêu bootstrap (bootstrap target) đọc một ô đang học của bảng."
  - `ul`:
    - "Mục tiêu TD bootstrap khi $\tB\gamma>0$ và $S_{t+1}$ chưa kết thúc."
    - "Mục tiêu Monte Carlo không đọc bảng; khi $\tB\gamma=0$, hai mục tiêu trùng nhau."
- **Số đếm:** đo 39; trần 40. Câu nối là dòng định nghĩa: tiêu đề nêu khái niệm, trang trước có $V(S_{t+1})$ trong mục tiêu.
- **Ghi chú diễn giả:** Đây là mục cuối của Định nghĩa 05.16. Trường hợp riêng $\gamma=0$: mục tiêu TD và mục tiêu Monte Carlo cùng bằng $R_{t+1}$, nên không mục tiêu nào bootstrap. Bootstrap là dùng một ước lượng để sửa một ước lượng khác. Lợi: mục tiêu có ngay sau một chuyển và chỉ chứa độ ngẫu nhiên của một bước. Giá: khi bảng còn sai, mục tiêu mang sai số của bảng. Đánh giá tại chỗ của Bài 04 cũng đọc giá trị ước lượng của trạng thái kế tiếp, nhưng lấy kỳ vọng theo $p$ thay cho một chuyển. (≈ 100 âm tiết)
- **Lý do:** NT-RL-19 (định nghĩa, tầng đầy đủ; quan hệ với mục tiêu Monte Carlo và trường hợp riêng nói rõ, yêu cầu tác giả 2026-12-27). **Mục tiêu:** 3. **Liên kết:** ← mục tiêu TD; → ví dụ và phi ví dụ.
- **Quyết định:** tách `C04` của dàn ý (định nghĩa sang trang riêng trước cặp ví dụ, NT-RL-19; mục 7, lệch 4). Vòng 2: định nghĩa viết bằng lời, bỏ ký hiệu $s'$ lặp (Codex mạch 3, 6); thêm trường hợp riêng $\gamma=0$ của ghi chú §3.2, để mục tiêu TD không bị hiểu là luôn bootstrap (Codex mạch 3, 5.1).

#### `L05-3-05` Mục tiêu bootstrap: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="td0"`. Mã dàn ý C04.
- **Mặt trang:**
  - câu nối: "Cùng công thức $\tC{Y_t}=\tA{R_{t+1}}+\tfrac12\tD{V(S_{t+1})}$ trên lượt 1:"
  - hình: `bootstrap-pair-deck.svg` (rộng 820 px; trái: $t=1$, Nóng sang Mát, đọc $V(\mathrm M)=1$ vừa học, $Y=\tfrac32$; phải: $t=3$, Nóng sang Quá nhiệt, $V$ cố định $0$, $Y=-10=G_3$)
  - "Mục tiêu $\tC{Y_3}=-10$ không bootstrap: ô Quá nhiệt, trạng thái kết thúc, cố định bằng 0."
  - "TD-Gammon cũng lấy dự báo ở thế cờ kế làm mục tiêu."
- **Số đếm:** đo 35; trần 40. Phi ví dụ là câu đủ, không nhãn (Codex 6.3). Hình thêm nhãn "như TD-Gammon" ở khung trái (Codex 5.2; mục "Hình cần vẽ").
- **Ghi chú diễn giả:** Đây là Ví dụ 05.9. Ở $t=1$, mục tiêu đọc ô $V(\mathrm M)=1$ vừa học ở chuyển trước, nên mang theo ước lượng còn sai của Mát. Ở $t=3$, ô của Quá nhiệt cố định bằng $0$ và không được học, nên mục tiêu chỉ chứa phần thưởng quan sát được và trùng lợi tức $G_3$. Thuộc tính mà khung phải vi phạm là "trạng thái kế không kết thúc". TD-Gammon dùng mục tiêu bootstrap cùng loại: giá trị ước lượng của thế cờ kế tiếp. (≈ 105 âm tiết)
- **Lý do:** NT-RL-19, NT-RL-20 (ví dụ và phi ví dụ cùng công thức, cùng lượt; phi ví dụ nêu đối tượng, thuộc tính, lý do). **Mục tiêu:** 3. **Liên kết:** ← định nghĩa; → quan hệ với sai số Monte Carlo.
- **Quyết định:** giữ `C04` của dàn ý. Vòng 2: nhãn "như TD-Gammon" của hình thành một câu nói điểm giống nhau, chỉ ở cơ chế bootstrap (Codex mạch 3, 5.1; ghi chú §1.3: TD-Gammon dùng TD($\lambda$), nên câu không đồng nhất nó với TD(0) dạng bảng).

#### `L05-3-07` Thuật toán TD(0)
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="td0"`, `data-vai="cai-tien"`. Mã dàn ý C06.
- **Mặt trang:**
  - "**Thuật toán.** TD(0) ghi bảng sau mỗi chuyển, kể cả ở trạng thái đã ghé; dòng tô là dòng đổi."
  - "**Đầu vào:** thêm số bước tối đa $L$, bước hằng tùy chọn. **Đầu ra:** bảng $\tD V$, bảng đếm $N$."
  - listing (`div.algo-listing-cols`, hai cột; `span.line-changed` ở dòng 3–6 của `TD(0)` và dòng 1 của `CẬP-NHẬT-TD`):
    ```
    TD(0)(π, γ, M, L)
    1  V(s) ← 0, N(s) ← 0 với mọi s
    2  lặp M lần
    3  →  quan sát S_0; t ← 0
    4  →  lặp: chọn A_t ~ π(·|S_t), quan sát R_{t+1}, S_{t+1}
    5  →  →  CẬP-NHẬT-TD(S_t, R_{t+1}, S_{t+1})
    6  →  →  dừng lượt nếu S_{t+1} kết thúc hoặc t+1 = L; t ← t+1
    7  trả (V, N)

    CẬP-NHẬT-TD(s, r, s′)
    1  Y ← r + γ·V(s′)            ▷ V(s′) = 0 nếu s′ kết thúc
    2  δ ← Y − V(s)               ▷ dòng 2–5 như CẬP-NHẬT-TRUNG-BÌNH
    3  N(s) ← N(s) + 1
    4  α ← 1/N(s), nếu không cho α hằng
    5  V(s) ← V(s) + α·δ
    ```
- **Số đếm:** đo 39 ngoài khối mã; trần 40.
- **Ghi chú diễn giả:** Đây là Thuật toán 05.18. So với Thuật toán 05.9, thủ tục bỏ `TÍNH-LỢI-TỨC` và tập trạng thái đã ghé: mỗi chuyển gọi `CẬP-NHẬT-TD` một lần, rồi chuyển đó có thể bỏ đi. Lượt bị cắt ở bước $L$ vẫn dùng được: mục tiêu ở điểm cắt đọc $V(S_L)$. Chi phí mỗi chuyển $O(1)$ phép tính; bộ nhớ $O(\lvert\mathcal S\rvert)$ cho $V$ và $N$, không có phần $O(T)$ cho lượt. (≈ 95 âm tiết)
- **Lý do:** NT-RL-14 vòng rút gọn (listing ghi đủ, các dòng đổi so với listing trước tô màu); TB31. **Mục tiêu:** 3. **Liên kết:** ← quan hệ với Monte Carlo; → chạy tay lượt 1.
- **Quyết định:** sửa `C06` của dàn ý. Vòng 2: câu dẫn phân biệt bảng cố định của trang trước với bảng ghi trực tuyến, và giải thích vì sao không còn kiểm lần ghé đầu (Codex mạch 3, 4.3; Codex toàn bài). Bước hằng là đầu vào tùy chọn, đúng Thuật toán 05.18 (Codex mạch 3, 5.2).  Vòng 3: chỉ tô dòng mục tiêu của `CẬP-NHẬT-TD`; dòng 2–5 giống thủ tục cập nhật của mạch 2, nên cùng quy tắc chỉ đổi mục tiêu (Claude mạch 3 vòng 2, P1).

#### `L05-3-08` Chạy tay TD(0), lượt 1
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="td0"`. Mã dàn ý C07.
- **Mặt trang:**
  - câu nối: "Từ $\tD V=(0;0)$, bước hằng $\alpha=\tfrac12$, mỗi hàng một lời gọi `CẬP-NHẬT-TD`:"
  - bảng (`table.trace.calc`; mỗi hàng một lượt bấm 1–4; khi hiện một hàng, ô giá trị mà mục tiêu đọc ở hàng trước viền đậm, ô vừa ghi ở hàng này tô nền):
    | $t$ | Chuyển | $\tC{Y_t}=\tA{R_{t+1}}+\tfrac12\tD{V(S_{t+1})}$ | $\delta_t=\tC{Y_t}-\tD{V(S_t)}$ | Giá trị mới |
    |---:|---|---|---|---|
    | $0$ | $\mathrm M\to\mathrm N$ | $2+\tfrac12\cdot0=2$ | $2-0=2$ | $\tD{V(\mathrm M)}=0+\tfrac12\cdot2=1$ |
    | $1$ | $\mathrm N\to\mathrm M$ | $1+\tfrac12\cdot1=\tfrac32$ | $\tfrac32-0=\tfrac32$ | $\tD{V(\mathrm N)}=0+\tfrac12\cdot\tfrac32=\tfrac34$ |
    | $2$ | $\mathrm M\to\mathrm N$ | $2+\tfrac12\cdot\tfrac34=\tfrac{19}8$ | $\tfrac{19}8-1=\tfrac{11}8$ | $\tD{V(\mathrm M)}=1+\tfrac12\cdot\tfrac{11}8=\tfrac{27}{16}$ |
    | $3$ | $\mathrm N\to\mathrm Q$ | $-10+\tfrac12\cdot0=-10$ | $-10-\tfrac34=-\tfrac{43}4$ | $\tD{V(\mathrm N)}=\tfrac34-\tfrac{43}8=-\tfrac{37}8$ |
  - "Ở $t=2$, mục tiêu đọc giá trị Nóng vừa ghi ở hàng trên." (hiện dần, lượt bấm 5)
- **Số đếm:** đo 28; trần 40.
- **Ghi chú diễn giả:** Bảng là nửa đầu Ví dụ 05.10. Bước hằng $\tfrac12$ được chọn để các phân số ngắn; thuật toán cũng chạy với $\alpha_n=1/n$. Ở $t=3$, Quá nhiệt là trạng thái kết thúc nên mục tiêu dùng $0$. Sau lượt 1, bảng là $(\tfrac{27}{16};-\tfrac{37}8)$; phần thưởng $-10$ mới vào ô Nóng, chưa tới ô Mát. Thông tin đi ngược từ Nóng về Mát trong cùng lượt ở $t=2$. (≈ 95 âm tiết)
- **Lý do:** NT-RL-14 (một chạy tay sau listing; mỗi lượt bấm một lời gọi; fragment chỉ thêm); NT23; khuôn cột theo ghi chú, giữ nguyên ở `L05-3-09` (NT-RL-5). **Mục tiêu:** 3. **Liên kết:** ← thuật toán; → lượt 2.
- **Quyết định:** tách `C07` của dàn ý thành hai trang theo lượt (mục 7, lệch 7). Vòng 2: viền cho ô đọc, nền cho ô ghi, để đọc và ghi không chỉ phân biệt bằng màu (Codex mạch 3, 5.2); câu cuối bớt ký hiệu (Codex mạch 3, 6).

#### `L05-3-09` Chạy tay TD(0), lượt 2
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="td0"`. Mã dàn ý C07.
- **Mặt trang:**
  - câu nối: "Bảng $\tD V=(\tfrac{27}{16};-\tfrac{37}8)$ sang lượt 2; hàng đầu là tự chuyển:"
  - bảng (cùng khuôn; mỗi hàng một lượt bấm 1–3; hàng tự chuyển tô viền, nét cong nối hai lần $\tfrac{27}{16}$ của hàng đó; ở hàng 2, ô $-\tfrac{37}8$ của câu nối và ô $-\tfrac5{16}$ cùng viền nét đứt):
    | $t$ | Chuyển | $\tC{Y_t}=\tA{R_{t+1}}+\tfrac12\tD{V(S_{t+1})}$ | $\delta_t=\tC{Y_t}-\tD{V(S_t)}$ | Giá trị mới |
    |---:|---|---|---|---|
    | $0$ | $\mathrm M\to\mathrm M$ | $1+\tfrac12\cdot\tfrac{27}{16}=\tfrac{59}{32}$ | $\tfrac{59}{32}-\tfrac{27}{16}=\tfrac5{32}$ | $\tD{V(\mathrm M)}=\tfrac{27}{16}+\tfrac12\cdot\tfrac5{32}=\tfrac{113}{64}$ |
    | $1$ | $\mathrm M\to\mathrm N$ | $2+\tfrac12\cdot(-\tfrac{37}8)=-\tfrac5{16}$ | $-\tfrac5{16}-\tfrac{113}{64}=-\tfrac{133}{64}$ | $\tD{V(\mathrm M)}=\tfrac{113}{64}-\tfrac{133}{128}=\tfrac{93}{128}$ |
    | $2$ | $\mathrm N\to\mathrm Q$ | $-10+\tfrac12\cdot0=-10$ | $-10+\tfrac{37}8=-\tfrac{43}8$ | $\tD{V(\mathrm N)}=-\tfrac{37}8-\tfrac{43}{16}=-\tfrac{117}{16}$ |
  - "Phần thưởng $-10$ tới Mát qua giá trị Nóng ở hàng 2." (hiện dần, lượt bấm 2)
  - bảng nhỏ (hiện dần, lượt bấm 4):
    | Sai số với $\tD{v_\pi}$ sau hai lượt | Mát | Nóng |
    |---|---:|---:|
    | TD(0), bước hằng $\tfrac12$ | $0{,}69$ | $2{,}37$ |
    | Monte Carlo, bước $\tfrac1n$ | $0{,}79$ | $0{,}31$ |
- **Số đếm:** đo 40; trần 40. Dòng kết luận ghi bước học của Monte Carlo, vì hai bảng dùng hai bước học khác nhau (Codex 3.3).
- **Ghi chú diễn giả:** Ở tự chuyển $t=0$, mục tiêu đọc $V(\mathrm M)$ trước khi ghi; quy tắc thành $V(\mathrm M)\leftarrow V(\mathrm M)+\alpha[R_1-(1-\gamma)V(\mathrm M)]$ (Nhận xét 05.19). Phần thưởng $-10$ tới ô Mát ở $t=1$, qua mục tiêu đọc $V(\mathrm N)=-\tfrac{37}8$. Trên hai lượt này, bảng TD(0) gần $v_\pi$ hơn ở Mát và xa hơn ở Nóng; hai lượt và hai bước học khác nhau không đủ để kết luận phương pháp nào tốt hơn. Gọi `td0_prediction` với bước $\tfrac12$ cho cùng kết quả. (≈ 115 âm tiết)
- **Lý do:** như trang trước; tự chuyển là trường hợp đặc biệt của cài đặt. **Mục tiêu:** 3. **Liên kết:** ← lượt 1; → cài đặt.
- **Quyết định:** tách (như trang trước). Vòng 2: sai số hai phương pháp vào ô bảng, nhãn hàng ghi bước học (Codex mạch 3, 6; Codex toàn bài); nét cong ở tự chuyển và câu đường đi của phần thưởng $-10$ cho thấy thông tin truyền qua bảng (Codex mạch 3, 5.2). Bảng cuối $\tD V=(\tfrac{93}{128};-\tfrac{117}{16})$ đọc ở cột "Giá trị mới".

#### `L05-3-10` Cài đặt TD(0)
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-thuat-toan="td0"`. Mã dàn ý C08.
- **Mặt trang:**
  - hình: `td-cases-deck.svg` (rộng 820 px; H15 ở mục "Hình cần vẽ": ba hàng cùng khuôn, mỗi hàng một chuyển và ô mà mục tiêu đọc: mũi tên vào Quá nhiệt, ô đọc $0$; vòng tự chuyển ở Mát, ô đọc $\tfrac{27}{16}$ cũ; mũi tên tới vạch cắt "giới hạn $L$" như hình `update-times-deck.svg`, đường xe tiếp nét đứt, ô đọc $V(S_L)$)
  - `ul`, mỗi mục cạnh một hàng của hình:
    - "Chuyển vào trạng thái kết thúc dùng giá trị 0 trong mục tiêu."
    - "Ở tự chuyển, mục tiêu đọc giá trị cũ trước khi ô được ghi."
    - "Lượt bị cắt vẫn dùng được: mục tiêu ở điểm cắt đọc $\tD{V(S_L)}$."
- **Số đếm:** đo 40; trần 40. Không đoạn mã trên trang. Câu dẫn "Từ bảng chạy tay sang mã" bỏ; ba mục thành câu có chủ thể (Codex 6.3; cổng NT, NT-RL-20).
- **Ghi chú diễn giả:** Đây là Nhận xét 05.19 và hai hàm `td0_update`, `td0_prediction` của ghi chú. Biến `terminal` chỉ đúng khi $S_{t+1}$ kết thúc thật; đặt mục tiêu bằng $0$ ở điểm cắt là coi điểm cắt như trạng thái kết thúc, đổi bài toán (Tình huống 05.2). Dưới $\pi_1$, $50$ lượt bị cắt ở bước $200$ với $\alpha=0{,}05$ cho bảng cách $(\tfrac72;\tfrac52)$ không quá $0{,}3$ trong một lần mô phỏng của ghi chú. (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 7. **Mục tiêu:** 3. **Liên kết:** ← chạy tay; → độ chệch.
- **Quyết định:** sửa `C08` của dàn ý. Vòng 2: ba lưu ý thành ba hàng hình cùng khuôn, mỗi hàng giữ một câu đủ; vạch cắt dùng lại hình của `L05-3-01` (Codex mạch 3, 4.2 và 5.3).

#### `L05-3-06` Sai số Monte Carlo là tổng chiết khấu các sai số TD khi bảng cố định
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="td0"`. Mã dàn ý C05.
- **Mặt trang:**
  - "**Mệnh đề 05.17.** Bảng $\tD V$ cố định trong lượt, bằng 0 ở trạng thái kết thúc:"
  - hiển thị: $$G_t-\tD{V(S_t)}=\sum_{k=t}^{T-1}\tB\gamma^{k-t}\delta_k,\qquad t<T$$
  - hình: `td-telescoping-deck.svg` (rộng 820 px; H14 ở mục "Hình cần vẽ": bốn chuyển của lượt 1 trên một hàng, trên ghi bảng cố định $(1;-5)$, dưới mỗi chuyển phần đóng góp sau chiết khấu $-\tfrac32$, $\tfrac{13}4$, $-\tfrac38$, $-\tfrac58$; giữa hai chuyển đầu cặp $-\tfrac52$ và $+\tfrac52$ nối bằng một nét, các cặp sau cùng kiểu nét; cuối hàng "tổng $\tfrac34=\tfrac74-1$")
  - "Hai chuyển liên tiếp đọc cùng bảng, nên các dự báo ở giữa triệt tiêu."
  - "Sai số TD $\delta_0=-\tfrac32$ chỉ nhìn một bước."
- **Số đếm:** đo 39; trần 40. Điều kiện "bảng giữ cố định" ở tiêu đề và dòng mệnh đề, để trang không lẫn với chạy tay TD(0) ngay sau, nơi bảng đổi sau mỗi chuyển (Codex 3.3; điều phối viên mục 5: giữ chỗ, nêu rõ điều kiện, không dời trang). Dòng cuối là phi ví dụ có số của sai số TD (cổng NT; mục 9). Dòng "Trực quan." bỏ: trang không có công thức trung tâm (mục 1.7). Số hiệu "Mệnh đề 05.17" lên mặt trang một lần ở đây, để đề bài `L05-3-16` nhắc được.
- **Ghi chú diễn giả:** Đây là Mệnh đề 05.17. Chứng minh một dòng: $G_t-V(S_t)=\delta_t+\gamma[G_{t+1}-V(S_{t+1})]$, lặp tới $T-1$ và dùng $G_T-V(S_T)=0$. Thế số: $\delta_0=2-\tfrac52-1$, $\delta_1=1+\tfrac12+5$, $\delta_2=2-\tfrac52-1$, $\delta_3=-10+5$. Sai lệch $\tfrac34$ dùng cả phần lượt còn lại; sai số TD ở $t=0$ chỉ là $-\tfrac32$. Khi bảng đổi trong lượt, như ở TD(0) trên hai trang chạy tay, đẳng thức chỉ còn gần đúng (Bài tập 05.12). Sai số Monte Carlo cộng dồn mọi bất ngờ một bước dọc phần lượt còn lại. (≈ 135 âm tiết)
- **Lý do:** NT-RL-14 (quan hệ giữa cải tiến và thuật toán chính, khẳng định có số); NT-RL-19 (tính chất của khái niệm bootstrap). **Mục tiêu:** 3. **Liên kết:** ← ví dụ và phi ví dụ; → thuật toán.
- **Quyết định:** sửa `C05` của dàn ý. Vòng 1: điều kiện bảng cố định lên tiêu đề, thêm phi ví dụ của sai số TD. Vòng 2: hình bốn chuyển thay dòng liệt kê bốn sai số và cho thấy cơ chế triệt tiêu; tiêu đề ghi "tổng chiết khấu"; điều kiện "bằng 0 ở trạng thái kết thúc" lên dòng mệnh đề (Codex mạch 3, 4.3; Codex toàn bài: gạch các cặp triệt tiêu). Trang có hình, trần 40.

#### `L05-3-11` Độ chệch của mục tiêu TD
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="td0"`. Mã dàn ý C09.
- **Mặt trang:**
  - câu nối: "Sai số của bảng ở trạng thái kế tiếp có thể làm mục tiêu hiện tại chệch:"
  - "**Mệnh đề.** Với bảng $\tD V$ cố định:"
  - hiển thị (`aligned`, hai dòng): $$\begin{aligned}\mathbb E_\pi[\delta_t\mid S_t=s]&=(T_\pi\tD V)(s)-\tD{V(s)}\\\mathbb E_\pi[\tC{Y_t}\mid s]-\tD{v_\pi(s)}&=\tB\gamma\sum_{s'}P_\pi(s'\mid s)\bigl[\tD{V(s')}-\tD{v_\pi(s')}\bigr]\end{aligned}$$
  - hình: `td-mean-direction-deck.svg` (rộng 760 px; trục số của Mát với $\tD V=(0;0)$: điểm "dự đoán" $0$, hai mục tiêu mẫu $1$ và $2$, mỗi điểm ghi xác suất $\tfrac12$, điểm "đích trung bình" $\tfrac32$, mũi tên $0\to\tfrac32$ ghi "sai số trung bình", vạch $v_\pi$ ở $\tfrac{24}{17}$; ô phóng đại cho đoạn $\tfrac{24}{17}$–$\tfrac32$ với ngoặc "độ chệch $\tfrac3{34}$"; lớp mới H16)
  - chú giải: "$P_\pi(s'\mid s)$: xác suất sang $s'$ dưới $\pi$"
  - hiển thị (thay số, Mát, $\tD V=(0;0)$): $$\tfrac12\Bigl[\tfrac34\bigl(0-\tfrac{24}{17}\bigr)+\tfrac14\bigl(0+\tfrac{84}{17}\bigr)\Bigr]=\tfrac3{34}$$
- **Số đếm:** đo 31; trần 40 (trang có hình). Dòng đầu của công thức là mắt xích "mỗi cập nhật trung bình đi về $T_\pi V$" (Codex 3.3, 7.2; điều phối viên mục 4); dòng hai là độ chệch. Hình thay câu kể các mục tiêu mẫu (NT30). Một công thức hiển thị hai dòng (TB12), mỗi đẳng thức một dòng để không cuộn ngang ở 390 px (cổng NT).
- **Ghi chú diễn giả:** Đây là Mệnh đề 05.20(a), (b), (d), thêm các giả thiết của Mệnh đề 05.4; theo (d), mục tiêu TD không chệch khi $V=v_\pi$. Kỳ vọng một bước theo $\pi$ và $p$ của $R_{t+1}+\gamma V(S_{t+1})$ là định nghĩa của $T_\pi V$ ở Bài 04; trừ phương trình Bellman $v_\pi=T_\pi v_\pi$ được độ chệch, có trị tuyệt đối không quá $\gamma\lVert V-v_\pi\rVert_\infty$. Thay số ở Mát: $\tfrac12[\tfrac34(0-\tfrac{24}{17})+\tfrac14(0+\tfrac{84}{17})]=\tfrac3{34}$; ở Nóng độ chệch là $\tfrac{15}{34}$. Theo (c), kỳ vọng của một cập nhật TD(0) là $\alpha[(T_\pi V)(s)-V(s)]$: TD(0) là phiên bản lấy mẫu của đánh giá tại chỗ. Trên hình, ở Mát, mục tiêu là $1$ với xác suất $\tfrac12$ và $2$ với xác suất $\tfrac12$. (≈ 160 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (độ chệch có số); NT-RL-4 (không nói "TD chệch" chung chung: điều kiện $V\ne v_\pi$). **Mục tiêu:** 4. **Liên kết:** ← cài đặt; → phương sai.
- **Quyết định:** sửa `C09` của dàn ý. Vòng 1: thêm kỳ vọng của sai số TD và hình hướng cập nhật trung bình. Vòng 2: câu nối nói "có thể", vì bảng sai chưa đủ cho mọi mục tiêu chệch; hình tách ba khoảng cách (sai số mẫu, sai số trung bình, độ chệch) và có ô phóng đại; dòng thay số của Ví dụ 05.11 cho thấy hai sai số trái dấu bù nhau, thay câu kết (Codex mạch 3, 4.4 và 7.2). Hai công thức hiển thị (TB12).

#### `L05-3-12` Phương sai của hai mục tiêu
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="td0"`. Mã dàn ý C10.
- **Mặt trang:**
  - "**Định lý.** Mục tiêu một bước lý tưởng $\tC{Y^*_t}=\tA{R_{t+1}}+\tB\gamma\,\tD{v_\pi(S_{t+1})}$ thỏa"
  - hiển thị: $$\operatorname{Var}_\pi(\tC{Y^*_t}\mid s)=\operatorname{Var}_\pi(G_t\mid s)-\tB\gamma^2\,\mathbb E_\pi\bigl[\operatorname{Var}_\pi(G_{t+1}\mid S_{t+1})\bigm|s\bigr]\le\operatorname{Var}_\pi(G_t\mid s)$$
  - "**Ý tưởng chứng minh.** $\tC{Y^*_t}$ là kỳ vọng của $G_t$ khi biết bước đầu."
  - "Luật phương sai toàn phần tách phần của bước đầu khỏi phần tương lai."
  - hình: `variance-split-deck.svg` (rộng 760 px; H17 ở mục "Hình cần vẽ", thay `variance-bars-deck.svg`: hai thanh phân đoạn cùng thang $0$–$30$; Mát tổng $3{,}88$ gồm đoạn đậm $1{,}35$ "một bước lý tưởng" và đoạn gạch chéo $2{,}53$ "phần tương lai"; Nóng tổng $28{,}90$ gồm $26{,}85$ và $2{,}05$; số hạng bị trừ của công thức viền cùng kiểu gạch chéo)
  - hiển thị (thay số, Mát): $$\tB{\gamma^2}\,\mathbb E_\pi\bigl[\operatorname{Var}_\pi(G_{t+1}\mid S_{t+1})\bigm|\mathrm M\bigr]=\tfrac14\bigl(\tfrac34\cdot3{,}882+\tfrac14\cdot28{,}902\bigr)\approx2{,}53$$
- **Số đếm:** đo 38; trần 40.
- **Ghi chú diễn giả:** Đây là Định lý 05.21, giả thiết như Mệnh đề 05.20. $Y^*_t$ là kỳ vọng có điều kiện của $G_t$ khi biết bước đầu; luật phương sai toàn phần tách phương sai của $G_t$ thành phần của bước đầu và phần của tương lai, nên phương sai của $Y^*_t$ không lớn hơn. Khoảng chênh trên hình là phần tương lai mà mục tiêu một bước bỏ đi: $2{,}53$ ở Mát, $2{,}05$ ở Nóng. Mục tiêu TD thật dùng bảng $V$ đang học; định lý chỉ nói về $Y^*_t$. (≈ 120 âm tiết)
- **Lý do:** NT-RL-14 bước 8; NT30 (so sánh hai phương sai trên hai trạng thái là hình). **Mục tiêu:** 4. **Liên kết:** ← độ chệch; → hội tụ.
- **Quyết định:** sửa `C10` của dàn ý (hình mới). Vòng 2: câu nối nói rõ đối tượng của định lý là bảng đúng, báo hiệu đổi từ bảng đang học sang bảng đúng (Codex mạch 3, 3 và 4.5; Codex toàn bài); thanh phân đoạn vẽ phần phương sai bị loại, dòng thay số lấy từ Ví dụ 05.12 của ghi chú; câu cuối giới hạn bảo đảm (Codex mạch 3, 4.5). Hai công thức hiển thị (TB12).  Vòng 3 (khuôn mắt xích): dòng ý tưởng chứng minh theo lộ trình chứng minh Định lý 05.21 của ghi chú thay câu nối; dấu "≤" ở cuối công thức; câu phạm vi sang ghi chú diễn giả, vì dòng định lý đã nói "lý tưởng" (Claude mạch 3 vòng 2, P3).

#### `L05-3-15` Câu hỏi: phương sai của mục tiêu TD khi bảng sai
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="td0"`. Mã dàn ý C13.
- **Mặt trang:**
  - hình: `td-target-branches-deck.svg` (rộng 640 px; H18 ở mục "Hình cần vẽ": ba nhánh từ Mát, "chậm, ở lại Mát, thưởng $1$, xác suất $\tfrac12$", "nhanh, ở lại Mát, thưởng $2$, xác suất $\tfrac14$", "nhanh, sang Nóng, thưởng $2$, xác suất $\tfrac14$"; bảng $\tD V=(0;-20)$ cạnh cây; ô mục tiêu ở đầu nhánh để trống, hiện cùng lời giải)
  - "**Câu hỏi:** Với bảng trên, phương sai của mục tiêu TD tại Mát bằng bao nhiêu?"
  - danh sách lựa chọn A, B, C (`ol type="A"`): "$0{,}25$" · "$1{,}35$" · "$16{,}5$"
  - hiển thị (hiện dần): $$\begin{aligned}\mathbb E[\tC Y\mid\mathrm M]&=-1,\qquad\mathbb E[\tC Y^2\mid\mathrm M]=17{,}5\\\operatorname{Var}(\tC Y\mid\mathrm M)&=17{,}5-(-1)^2=16{,}5\end{aligned}$$
  - "**Lời giải:** C. Bảng sai có thể cho phương sai $16{,}5$, lớn hơn $3{,}88$ của lợi tức." (hiện dần)
- **Số đếm:** đo 37; trần 40.
- **Ghi chú diễn giả:** Đây là Nhận xét 05.22. Kỳ vọng $\tfrac12+\tfrac12-2=-1$, mômen bậc hai $\tfrac12+1+16=17{,}5$. Ở Mát: chậm cho $1+\tfrac12\cdot0$; nhanh ở lại Mát cho $2+\tfrac12\cdot0$; nhanh sang Nóng cho $2+\tfrac12\cdot(-20)=-8$. Phương sai $17{,}5-1=16{,}5$. Phương sai của lợi tức tại Mát là $3{,}88$. Phương án A, "nhỏ hơn vì mục tiêu chỉ chứa một bước", là khẳng định "TD có phương sai nhỏ hơn" của deck nguồn (tr. 26–27) bỏ mất điều kiện; phương án B dùng $v_\pi$ thay cho bảng đang học. Định lý 05.21 chỉ nói về mục tiêu lý tưởng; mục tiêu thật mang thêm sai số của bảng. Với $V=(0;0)$, phương sai lại là $\tfrac14$, nhỏ hơn $3{,}88$. (≈ 135 âm tiết)
- **Lý do:** NT33 (trắc nghiệm dựng trên hiểu nhầm có nguồn: deck nguồn tr. 26–27; lời giải trên mặt trang); dàn ý chốt 5. **Mục tiêu:** 4. **Liên kết:** ← bảng so sánh; → bài tập.
- **Quyết định:** sửa `C13` của dàn ý (câu hỏi "một bước TD(0)" hỏi lại $V(\mathrm N)=\tfrac34$ đã in ở dòng thay số `L05-3-03`, trái NT33; thay bằng câu hỏi của mục 1.9; mục 7, lệch 8). Vòng 2: cây ba nhánh cho đủ dữ kiện trước khi chọn; ba lựa chọn là ba số tách biệt: A là bảng $0$ của Nhận xét 05.22, B là mục tiêu lý tưởng; lời giải có hai dòng tính (Codex mạch 3, 5.4; Codex toàn bài: $\mathbb E[Y]=-1$, $\operatorname{Var}=16{,}5$). Trang có hình, trần 40.

#### `L05-3-13` Hội tụ: TD(0) dạng bảng
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="td0"`. Mã dàn ý C11.
- **Mặt trang:**
  - "**Định lý.** **Giả thiết:** lượt theo chính sách; mọi ô cập nhật vô hạn lần, xác suất 1; bước học:"
  - hiển thị: $$\underbrace{\sum_{n\ge1}\alpha_n(s)=\infty}_{(1)},\qquad\underbrace{\sum_{n\ge1}\alpha_n(s)^2<\infty}_{(2)}$$
  - "**Kết luận:** $\tD V\to\tD{v_\pi}$ hầu chắc chắn."
  - "**Ý tưởng chứng minh.**" (`ol`):
    - "Mục tiêu có kỳ vọng $(T_\pi\tD V)(s)$."
    - "$T_\pi$ co về $\tD{v_\pi}$."
    - "(1): đi đủ xa; (2): nhiễu tắt dần."
- **Số đếm:** đo 48; trần 50 (NT-RL-15(b); điều phối viên vòng 1, mục 7 lệch 14). Phạm vi của Định lý 05.23 trên mặt trang: dữ liệu theo chính sách, cập nhật vô hạn lần, bước học theo từng trạng thái ($\alpha_n(s)$ trong công thức); giả thiết chung (MDP hữu hạn, phần thưởng bị chặn, $\gamma<1$) ở dòng "Giả thiết:" của `L05-1-02` và ghi chú diễn giả (Codex 5.1). Dòng "Nhắc lại:" nối với hình của trang trước: mỗi cập nhật trung bình đi về $T_\pi V$, và $T_\pi$ co về $v_\pi$ (Codex 3.3, 5.3). Vai trò của hai điều kiện ở chú giải (Codex 3.3). Câu nối và dòng "lịch $1/n$ thỏa" sang ghi chú diễn giả vì trần; dòng bước hằng nằm ở bảng so sánh `L05-3-14`.
- **Ghi chú diễn giả:** Đây là Định lý 05.23, với giả thiết chung của bài: MDP hữu hạn, phần thưởng bị chặn, $0\le\gamma<1$; nhắc lại là Định lý 04.27. Mục tiêu chệch, nhưng bảng vẫn hội tụ: mỗi cập nhật bằng $\alpha[(T_\pi V)(s)-V(s)]$ cộng nhiễu kỳ vọng $0$. Lịch $1/n$ thỏa cả hai điều kiện; $1/\sqrt n$ hỏng điều kiện thứ hai, $1/n^2$ hỏng điều kiện thứ nhất. Với bước hằng và cập nhật trực tuyến, kỳ vọng của bảng dừng ở một bảng lệch khỏi $v_\pi$, lệch ít hơn khi $\alpha$ nhỏ; nếu cộng dồn số gia tới cuối lượt rồi mới ghi và $\alpha$ đủ nhỏ, kỳ vọng hội tụ về $v_\pi$. Ở cả hai cách, bảng dao động với phương sai tỉ lệ $\alpha$ (Nhận xét 05.24). (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (giả thiết quyết định trên mặt trang); NT-RL-4; điều phối viên 2026-12-30 (Nhận xét 05.24 đã sửa, commit 4afc7bb: không viết "bước hằng hội tụ theo kỳ vọng về $v_\pi$" thiếu điều kiện; hàng bước hằng của `L05-3-14` nói đúng trường hợp cập nhật trực tuyến của Thuật toán 05.18). **Mục tiêu:** 4. **Liên kết:** ← phương sai; → bảng so sánh.
- **Quyết định:** sửa `C11` của dàn ý. Vòng 2: câu nối báo hiệu trở lại bảng đang học và nối kỳ vọng của cập nhật với tính co (Codex mạch 3, 3 và 4.6; Định lý 05.23, ý tưởng chứng minh); "với xác suất 1" theo giả thiết của ghi chú (Codex toàn bài). Liên hệ $\tfrac1n$ và bước hằng chuyển sang `L05-3-14` (Codex mạch 3, 4.6).  Vòng 3 (khuôn mắt xích): ba bước ý tưởng chứng minh của Định lý 05.23 thay câu nối và chú giải; bước 3 mang nghĩa của hai nhãn (1), (2) (Codex toàn bài vòng 3; điều phối viên vòng 3).

#### `L05-3-14` So sánh: Monte Carlo và TD(0)
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="td0"`. Mã dàn ý C12.
- **Mặt trang:**
  - bảng:
    | Tiêu chí | Monte Carlo lần ghé đầu | TD(0) |
    |---|---|---|
    | Mục tiêu tại $S_t$ | $G_t$, không bootstrap | $\tA{R_{t+1}}+\tB\gamma\tD{V(S_{t+1})}$, bootstrap |
    | Độ chệch mục tiêu | $0$ | $0$ khi $\tD V=\tD{v_\pi}$ |
    | Phương sai mục tiêu | cả phần còn lại | không lớn hơn khi lý tưởng |
    | Cập nhật | khi lượt kết thúc | sau mỗi chuyển |
    | Chi phí mỗi cập nhật | $O(1)$, giữ cả lượt | $O(1)$, không giữ lượt |
    | Bước hằng $\alpha$ | kỳ vọng về $\tD{v_\pi}$ | trực tuyến có thể lệch |
  - "Bước $\tfrac1n$ thỏa cả hai điều kiện Robbins–Monro; bước hằng không thỏa điều kiện thứ hai."
- **Số đếm:** đo 79; trần 80 (trang so sánh). Vòng 1 (cổng NT, nghiêm trọng; Codex 3.3): ô độ chệch của TD(0) là điều kiện đủ, theo Mệnh đề 05.20(d); ghi chú không cho "chỉ khi", vì các sai số của trạng thái kế có thể triệt tiêu khi lấy trung bình, và khi $\gamma=0$ mục tiêu không đọc bảng. Bảo đảm phương sai chỉ có cho mục tiêu lý tưởng (Định lý 05.21; Codex 3.3): trang `L05-3-12` phát biểu đúng như vậy, ghi chú diễn giả nhắc lại; ô bảng giữ "một bước" vì quy tắc ô ≤ 6 chữ. Hàng "Cập nhật" và "Cần lượt kết thúc" gộp thành một hàng (Codex 6.2); lượt bị cắt ở ghi chú diễn giả. Ô bước hằng của TD(0) ghi "trực tuyến" trên mặt trang, theo Nhận xét 05.24 đã sửa: cập nhật trực tuyến có kỳ vọng dừng lệch khỏi $v_\pi$; trường hợp cộng dồn tới cuối lượt ở ghi chú diễn giả (cổng NT; Codex 5.1). Hàng bước hằng giữ ở trang này, không dời sang tổng kết như Codex 6.2 đề nghị, vì điều phối viên đòi nêu đúng Nhận xét 05.24 ở đây.
- **Ghi chú diễn giả:** Bảng là bảng so sánh cuối §3.4 của ghi chú, bỏ hàng tính Markov, thêm hàng bước hằng. Hàng đó: Monte Carlo lần ghé đầu với các mẫu độc lập cùng phân phối có kỳ vọng về $v_\pi$ (công thức trọng số của mạch 2); TD(0) cập nhật trực tuyến có kỳ vọng dừng ở một bảng lệch khỏi $v_\pi$, lệch ít hơn khi $\alpha$ nhỏ; nếu cộng dồn số gia tới cuối lượt và $\alpha$ đủ nhỏ, kỳ vọng của bảng TD về $v_\pi$; cả hai dao động với phương sai tỉ lệ $\alpha$ (Nhận xét 05.24). Hàng phương sai: khi $V=v_\pi$, phương sai của mục tiêu TD không lớn hơn của $G_t$ (Định lý 05.21); khi bảng còn sai, không có thứ tự chung (Nhận xét 05.22). Không phương pháp nào luôn hội tụ nhanh hơn: có chuỗi Markov trên đó TD(0) nhanh hơn và chuỗi trên đó Monte Carlo nhanh hơn (Szepesvári 2010, §3.1.2, tr. 22–23). (≈ 110 âm tiết)
- **Lý do:** NT30 (so sánh hai phương pháp theo cùng tiêu chí là bảng); NT-RL-14 bước 8. **Mục tiêu:** 4. **Liên kết:** ← hội tụ; → câu hỏi.
- **Quyết định:** sửa `C12` của dàn ý. Vòng 2: hàng thời gian theo Nhận xét 05.15 và bảng của ghi chú §3.4; ô phương sai của TD ghi phạm vi lý tưởng (Định lý 05.21); ô bước hằng "có thể lệch" (Nhận xét 05.24); câu dưới bảng nối điều kiện hội tụ với lựa chọn bước học trong listing, là cặp ví dụ và phi ví dụ của điều kiện (Codex mạch 3, 4.6 và 5.3; Codex toàn bài).

#### `L05-3-16` Bài tập: lái xe về nhà
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="td0"`. Mã dàn ý C14.
- **Mặt trang:**
  - câu nối: "Về tới nhà thì lượt kết thúc; phần thưởng mỗi chặng là số phút vừa đi, $\tB\gamma=1$:"
  - bảng:
    | Trạng thái | Phút đã đi | Phút còn lại dự báo |
    |---|---:|---:|
    | rời văn phòng | $0$ | $30$ |
    | tới xe, trời mưa | $5$ | $35$ |
    | ra khỏi cao tốc | $20$ | $15$ |
    | đường phụ, sau xe tải | $30$ | $10$ |
    | vào phố nhà | $40$ | $3$ |
    | về tới nhà | $43$ | $0$ |
  - "**Câu hỏi:** Tính sai số Monte Carlo và TD ở năm trạng thái đầu."
  - "Giữ nguyên bảng dự báo và kiểm Mệnh đề 05.17 tại $t=0$."
- **Số đếm:** đo 75; trần 80, nhắm ≤ 60 (trang "Bài tập" không lời giải, điều phối viên vòng 1). Dòng "phần thưởng là số phút" vào câu nối; cột dự đoán bỏ chữ lặp lại tiêu đề cột (cổng NT). Mệnh đề 05.17 đã có số hiệu trên mặt trang `L05-3-06`.
- **Ghi chú diễn giả:** Đây là Bài tập 05.14(a), dữ kiện của Sutton và Barto (2018, Ví dụ 6.1). Bài kiểm việc tính hai loại sai số với bảng cố định và nhận ra tổng chiết khấu các sai số TD. Gợi ý: phần thưởng là độ dài các chặng, $5,15,10,10,3$; lợi tức tại một trạng thái là thời gian thực tế còn lại. Câu (b), (c) trong tệp bài tập so hai mục tiêu khi người lái chuyển tới tòa nhà mới. Lời giải ở tệp bài tập. (≈ 115 âm tiết)
- **Lý do:** NT-RL-14 bước 10; NT-RL-10; điều phối viên 2026-12-30 (05.14(a) trong các câu đề xuất). Chọn 05.14(a) thay 05.12(c): 05.12(c) cần câu (a), (b) chứng minh trước, không tự đứng trên một trang. **Mục tiêu:** 4 (theo `exercises.md`, cổng NT). **Liên kết:** ← câu hỏi; → tiêu đề mạch 4.
- **Quyết định:** sửa `C14` của dàn ý (05.14(a) thay 05.3 của ghi chú; mục 7, lệch 9). Vòng 2: câu nối nói điểm kết thúc và phần thưởng của từng chặng; cột "Phút đã đi" là thời gian tích lũy, cột dự báo là số phút còn lại; câu cuối nói bảng giữ cố định, đúng điều kiện của Mệnh đề 05.17 (Codex mạch 3, 5.5).

**Thời lượng mạch 3:** 34 phút (tiêu đề 0,5; giới hạn 2; ý tưởng, định nghĩa, bootstrap, quan hệ `L05-3-02`–`L05-3-06` 10; thuật toán và chạy tay 6,5; cài đặt 1,5; đánh giá `L05-3-11`–`L05-3-14` 9; câu hỏi 3; bài tập 1,5).

### Mạch 4. Cập nhật theo lô

`#/4`, `data-mach="cai-tien" data-bai-toan="1"`, 16 trang, 27 phút. Ghi chú: `## 4.` (§4.1–§4.3). Cải tiến, vòng rút gọn (giới hạn, ý tưởng, listing, chạy tay, đánh giá), cộng hai mệnh đề về nghiệm theo lô; bài tập tổng hợp của bài có lời giải trên mặt trang.

**Dòng dẫn (cho người viết, không lên trang):** mạch dùng lại một tập lượt cố định nhiều lần: giữ bảng cố định trong mỗi lượt quét để bỏ phụ thuộc thứ tự, rồi tìm điểm dừng của hai mục tiêu và so với $v_\pi$.

**Câu chuyện.** TD(0) dùng mỗi chuyển một lần, và hai thứ tự của cùng hai lượt cho hai bảng lệch nhau $1{,}36$ ở Nóng, vì mỗi cập nhật đọc bảng mà các mẫu trước đã sửa. Giữ bảng cố định trong một lượt quét, cộng mọi sai lệch vào một bảng gia số rồi ghi một lần: gia số tại Mát là $7$, bước $\tfrac18$ cho $V(\mathrm M)=\tfrac78$. Mục tiêu TD gom bảy mẫu chuyển, mục tiêu Monte Carlo gom bốn lợi tức lần ghé đầu. Lặp các lượt quét, Monte Carlo dừng ở trung bình mẫu $(\tfrac58;-\tfrac{21}4)$; với mục tiêu TD, gia số tại Mát viết lại thành $4[\tfrac74+\tfrac12(\tfrac14V(\mathrm M)+\tfrac34V(\mathrm N))-V(\mathrm M)]$, nên điểm dừng là nghiệm của mô hình đếm $(-\tfrac{10}{13};-\tfrac{84}{13})$, mốc so sánh của mạch 1. Trên hai lượt này nghiệm Monte Carlo gần $v_\pi$ hơn; trên dữ liệu A, B của Sutton và Barto, nghiệm TD hợp lý hơn nếu quá trình là Markov. Bước học phải nhỏ so với số mẫu của mỗi trạng thái, với hai miền khác nhau cho hai mục tiêu; ngoài điều kiện đủ, bảng có thể dao động với biên độ tăng, như ở $\alpha=\tfrac12$.

**Thứ tự trên deck:** `L05-4-00` (điểm vào mạch 4) → giới hạn `L05-4-01` → ý tưởng `L05-4-02` → định nghĩa và công thức trung tâm `L05-4-03` → thuật toán `L05-4-04` → chạy tay `L05-4-05`, `L05-4-06` → đánh giá `L05-4-07`–`L05-4-11` → câu hỏi `L05-4-12` → bài tập tổng hợp `L05-4-13`–`L05-4-15`.

**Cụm khái niệm:** cập nhật theo lô (tầng gọn: nhu cầu `L05-4-01`; ví dụ có số và phi ví dụ cạnh nhau ở `L05-4-02`: lớp theo lô của hình và TD(0) trực tuyến, đọc ô vừa ghi trong cùng lượt; định nghĩa `L05-4-03`); ước lượng tương đương chắc chắn (tầng gọn: mô hình đếm ở `L05-1-08`; tên và nghĩa ở `L05-4-08`; phi ví dụ có số ở `L05-4-09`: nghiệm Monte Carlo theo lô không thỏa phương trình Bellman của mô hình đếm).

#### `L05-4-00` Cập nhật theo lô (điểm vào mạch 4)
- **Dữ liệu:** `section.strand-title`, `id="mach-4"`, `data-buoc="tieu-de-mach"`. Mã dàn ý D00.
- **Mặt trang:**
  - h2: `span.strand-number` "4." + "Cập nhật theo lô"
  - `p.strand-keys strand-keys-list`, bốn `span.key`:
    - "mọi mẫu của một lượt quét so với cùng bảng đầu lượt quét"
    - "nghiệm Monte Carlo theo lô là trung bình mẫu của lợi tức"
    - "nghiệm TD theo lô là giá trị của mô hình đếm từ dữ liệu"
    - "điều kiện đủ cho bước học theo lô phụ thuộc số mẫu của mỗi trạng thái"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: hai mục tiêu cập nhật, lợi tức và mục tiêu TD, cùng một quy tắc cập nhật; TD(0) sau hai lượt còn sai $2{,}37$ ở Nóng. Việc của mạch: dùng lại một tập lượt cố định nhiều lần mà kết quả không phụ thuộc thứ tự. Đầu ra: thuật toán cập nhật theo lô, hai nghiệm theo lô gắn với trung bình mẫu và mô hình đếm, điều kiện bước học và chi phí. (≈ 90 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 5. **Liên kết:** ← bài tập mạch 3; → hai thứ tự.
- **Quyết định:** sửa `D00` của dàn ý (khóa mới theo dàn ý). Vòng 2: khóa cuối nói "điều kiện đủ", không "phải" (chốt 2 của điều phối viên; Codex mạch 4, 4.1); khóa đầu nói cơ chế bảng đầu lượt quét.

#### `L05-4-01` Hai lượt, hai thứ tự, hai bảng
- **Dữ liệu:** `data-buoc="cai-tien"`. Mã dàn ý D01.
- **Mặt trang:**
  - câu nối: "Chỉ có hai lượt để học; TD(0) sửa bảng sau mỗi chuyển."
  - hình: `order-two-tables-base.svg` (rộng 820 px; hàng 1: lượt 1 rồi lượt 2, $(\tfrac{93}{128};-\tfrac{117}{16})$; hàng 2: lượt 2 rồi lượt 1, $(\tfrac{91}{128};-\tfrac{381}{64})$; lớp H19 ở mục "Hình cần vẽ": hai ô Mát, Nóng có tên ở mỗi hàng, khung chung "$\alpha=\tfrac12$, bảng đầu $(0;0)$", ngoặc đứng nối hai ô Nóng ghi "$1{,}36$")
  - "Mỗi cập nhật đọc bảng mà các mẫu trước đã sửa."
  - "Đảo thứ tự hai lượt làm giá trị Nóng lệch $1{,}36$."
- **Số đếm:** đo 34; trần 40. Hàng theo lô không có trên trang này: nó là việc của trang ý tưởng (Codex 3.4; cổng NT; điều phối viên mục 5). Câu thứ hai nêu nguyên nhân của độ lệch (Codex 3.3, liên kết sang mạch 4).
- **Ghi chú diễn giả:** Đây là Ví dụ 05.13, cùng $\alpha=\tfrac12$, $\gamma=\tfrac12$, từ $V=(0;0)$. Ở lượt 1 chạy trước, mục tiêu ở $t=2$ đọc $V(\mathrm N)=\tfrac34$ vừa ghi ở $t=1$; chạy lượt 2 trước, các ô Mát và Nóng mà lượt 1 đọc đã khác. Hai bảng gần nhau ở Mát, $\tfrac{93}{128}$ và $\tfrac{91}{128}$, nhưng cách nhau $1{,}36$ ở Nóng. Khi chỉ có vài lượt, cần dùng lại mỗi lượt nhiều lần và nhận một kết quả không phụ thuộc thứ tự. (≈ 110 âm tiết)
- **Lý do:** NT-RL-14 bước 9 (giới hạn có số của thuật toán trước). **Mục tiêu:** 5. **Liên kết:** ← tiêu đề mạch; → ý tưởng.
- **Quyết định:** giữ `D01` của dàn ý, phần giới hạn. Vòng 1: hình tách nền và lớp; lớp theo lô hiện ở `L05-4-02`. Vòng 2: câu nối nói nhu cầu dùng lại một tập lượt nhỏ (Codex mạch 4, 4.1); hình nền là `order-two-tables-base.svg` (chốt của điều phối viên), thêm tên ô, khung bước học và ngoặc độ lệch.

#### `L05-4-02` Ý tưởng: giữ bảng cố định trong một lượt quét
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D01.
- **Mặt trang:**
  - "**Định nghĩa.** Cập nhật theo lô (batch updating): bảng giữ nguyên trong lượt quét; ghi tổng sai lệch một lần."
  - hình (`figure.trace-stack`, rộng 820 px): nền `order-two-tables-base.svg` làm mờ; lớp `order-two-tables-l1.svg`, rồi `-l2`…`-l6` (hàng "theo lô, α = 1/8", hai lượt cùng "đọc bảng 0", "gia số tại Mát", "2 + 2 + 1 + 2 = 7", "V(Mát) = 7/8", "không phụ thuộc thứ tự"; H20 ở mục "Hình cần vẽ": tách lớp để bốn đóng góp $2$, $2$, $1$, $2$ hiện lần lượt, tổng $7$ và phép nhân $\tfrac18$ chỉ hiện sau đóng góp thứ tư)
  - "TD(0) trực tuyến không theo lô: mục tiêu đọc ô Nóng vừa sửa." (hiện dần)
- **Số đếm:** đo 33; trần 40. Câu "tương tự … nhưng …" lên mặt trang (cổng NT; NT-RL-14 bước 5). Ví dụ có số (lớp theo lô) và phi ví dụ (TD(0) trực tuyến, hai hàng nền) đứng cạnh nhau trên một hình; câu phi ví dụ nêu đối tượng, thuộc tính vi phạm (bảng giữ cố định trong lượt quét) và lý do (NT-RL-19, NT-RL-20; cổng NT; Codex 5.2). Cập nhật tính tay của bước 5 nằm trên lớp hình.
- **Ghi chú diễn giả:** Bốn chuyển rời Mát: ba chuyển nhanh sang Nóng với phần thưởng $2$, một chuyển chậm ở lại Mát với phần thưởng $1$. Với bảng $0$, mọi mục tiêu TD là phần thưởng, nên gia số tại Mát là $2+2+1+2=7$; bước $\tfrac18$ cho $V(\mathrm M)=\tfrac78$. Đổi thứ tự hai lượt không đổi tổng này. Thuộc tính mà TD(0) trực tuyến vi phạm là "mọi mục tiêu của lượt quét đọc cùng một bảng". (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (ý tưởng, "tương tự … nhưng …", một cập nhật tính tay); NT-RL-19 (cập nhật theo lô, tầng gọn: ví dụ và phi ví dụ). **Mục tiêu:** 5. **Liên kết:** ← hai thứ tự; → định nghĩa.
- **Quyết định:** thêm (vòng 1: lớp theo lô rời trang giới hạn; ý tưởng và phi ví dụ có trang riêng, công thức trung tâm ở trang kế; mục 7, lệch 15). Vòng 2: định nghĩa bằng lời lên đầu trang, thay câu "Tương tự TD(0), nhưng …" (Codex mạch 4, 4.2 và 6.1, 6.3; Codex toàn bài: "sau khi cộng đủ các sai lệch"); tên và nghĩa ở đây, công thức ở trang kế. Phi ví dụ nêu thuộc tính bị vi phạm: đọc bảng đã đổi trong lượt quét. Bước học $\tfrac18$ của hàng theo lô khác $\tfrac12$ của hai hàng nền; nhãn hàng ghi bước học, ghi chú diễn giả nói độ lệch không do bước học.

#### `L05-4-03` Cập nhật theo lô: công thức
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D01.
- **Mặt trang:**
  - "Lượt quét trên tập mẫu cố định $\mathcal D$:"
  - hiển thị: $$\tD{V_{k+1}(s)}=\tD{V_k(s)}+\alpha\,\underbrace{\Delta_k(s)}_{(1)},\qquad\Delta_k(s)=\sum_{i:\,s_i=s}\bigl[\underbrace{\tC{Y_i}}_{(2)}-\underbrace{\tD{V_k(s)}}_{(3)}\bigr]$$
  - chú giải: "(1) tổng sai lệch · (2) mục tiêu của mẫu · (3) dự báo đầu lượt quét"
  - hiển thị (thay số, mục tiêu TD, $\tD{V_0}=0$, $\alpha=\tfrac18$): $$\Delta_0(\mathrm M)=3\cdot(\tC2-\tD0)+(\tC1-\tD0)=7,\qquad\tD{V_1(\mathrm M)}=0+\tfrac18\cdot7=\tfrac78$$
  - "**Trực quan.** Mỗi mẫu so mục tiêu với cùng bảng dự báo."
- **Số đếm:** đo 35; trần 40. Hai công thức hiển thị (TB12). Tên "cập nhật theo lô (batch updating)" ở dòng định nghĩa (cổng NT).
- **Ghi chú diễn giả:** Đây là đoạn trước Thuật toán 05.25 của ghi chú. Tập mẫu $\mathcal D$ gồm các mẫu $i$ xuất phát từ trạng thái $s_i$; mục tiêu (2) là mục tiêu TD hoặc mục tiêu Monte Carlo. Vì mọi mục tiêu đọc cùng bảng $V_k$, thứ tự các mẫu không còn tác dụng. Bước $\tfrac18$ đủ nhỏ để $\alpha n(\mathrm M)=\tfrac12\le1$. Dòng thay số là lớp theo lô của hình trang trước, viết bằng công thức. (≈ 95 âm tiết)
- **Lý do:** NT31 (công thức trung tâm thứ ba, ba số hạng có nhãn, dòng thay số, "Trực quan."). **Mục tiêu:** 5. **Liên kết:** ← ý tưởng; → thuật toán.
- **Quyết định:** tách `D01` của dàn ý (công thức trung tâm sang trang riêng, NT31; mục 7, lệch 4). Vòng 1: câu nối cũ thành dòng định nghĩa; câu "tương tự … nhưng …" và phi ví dụ ở trang trước. Vòng 2 (chặn sai): "Mọi mục tiêu trong lượt quét đọc cùng một bảng" sai với mục tiêu Monte Carlo, vốn không đọc bảng; phần luôn đọc bảng đầu lượt quét là dự báo bị trừ. Chú giải (2) và dòng "Trực quan." sửa theo đó (Codex mạch 4, 4.3; Codex toàn bài). Định nghĩa bằng lời chuyển lên `L05-4-02`.

#### `L05-4-04` Thuật toán CẬP-NHẬT-THEO-LÔ
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="cap-nhat-theo-lo"`, `data-vai="cai-tien"`. Mã dàn ý D02.
- **Mặt trang:**
  - "**Thuật toán.** Mỗi lượt quét đọc mỗi mẫu một lần, rồi ghi bảng."
  - "**Đầu vào:** mẫu chuyển cho mục tiêu TD; lợi tức lần ghé đầu của lượt kết thúc cho Monte Carlo."
  - listing (`div.algo-listing-cols`, hai cột; `span.line-changed` ở dòng 2 và 4 của thủ tục chính và dòng 3 của `CỘNG-GIA-SỐ`; hai dòng mục tiêu giữ màu thường; cột phải chỉ ghi vào Δ, cột trái mới ghi V):
    ```
    CẬP-NHẬT-THEO-LÔ(𝒟, γ, α, η, K)   ▷ η: ngưỡng; K: số lượt quét tối đa
    1  V(s) ← 0 với mọi s; k ← 0
    2  lặp: Δ(s) ← 0 với mọi s
    3  →  với mỗi mẫu của 𝒟: CỘNG-GIA-SỐ(Δ, mẫu)
    4  →  V(s) ← V(s) + α·Δ(s) với mọi s     ▷ ghi đồng thời
    5  →  k ← k + 1
    6  →  dừng nếu max_s α|Δ(s)| ≤ η hoặc k = K
    7  trả (V, k)

    CỘNG-GIA-SỐ(Δ, (s, r, s′, g))
    1  Y ← r + γ·V(s′)        ▷ mục tiêu TD; V(s′) = 0 nếu s′ kết thúc
    2  hoặc Y ← g             ▷ mục tiêu Monte Carlo; chọn trước khi quét
    3  Δ(s) ← Δ(s) + [Y − V(s)]   ▷ V của đầu lượt quét
    ```
- **Số đếm:** đo 33 ngoài khối mã; trần 40. Một ký hiệu nội dòng trong phần chữ (TB11; Codex 6.3): tham số $\gamma$, $\alpha$, $\eta$, $K$ chỉ ở chữ ký thủ tục; phần chữ nói loại mẫu mà mỗi mục tiêu cần (Codex 3.4).
- **Ghi chú diễn giả:** Đây là Thuật toán 05.25. Tham số: chiết khấu $\gamma$, bước học $\alpha$, ngưỡng dừng $\eta$, số lượt quét tối đa $K$. So với TD(0), thủ tục không tương tác với môi trường: nó nhận tập mẫu đã ghi. Mẫu Monte Carlo chỉ có ở lần ghé đầu tiên của lượt kết thúc; hàm `transitions` của ghi chú ghép các lượt thành tập mẫu chuyển. Điều kiện dừng nói bảng đã gần ngừng thay đổi, không nói bảng đã gần $v_\pi$. Mỗi lượt quét tốn $O(\lvert\mathcal D\rvert)$ phép tính. (≈ 115 âm tiết)
- **Lý do:** NT-RL-14 vòng rút gọn; TB31. **Mục tiêu:** 5. **Liên kết:** ← định nghĩa; → chạy tay mục tiêu TD.
- **Quyết định:** sửa `D02` của dàn ý. Vòng 1: đầu vào nói rõ loại mẫu, tham số về chữ ký. Vòng 2: dòng tô là dòng đặt lại Δ, dòng ghi đồng thời và dòng cộng dồn, không phải hai công thức mục tiêu đã học (Codex mạch 4, 4.4); nghĩa của $\eta$, $K$ ở chú thích chữ ký; mẫu Monte Carlo ghi rõ lấy từ lượt kết thúc; câu chi phí theo Nhận xét 05.28 (Codex mạch 4, 5.3): mặt trang giữ "mỗi lượt quét đọc mỗi mẫu một lần"; "không lưu mô hình chuyển" ở ghi chú diễn giả (vòng 3). Dòng "Đầu ra:" sang ghi chú diễn giả vì mật độ.

#### `L05-4-05` Chạy tay hai lượt quét, mục tiêu TD
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D03.
- **Mặt trang:**
  - câu nối: "Mục tiêu TD gom bảy mẫu chuyển; $\alpha=\tfrac18$, từ $\tD{V_0}=(0;0)$:"
  - hình (`figure.trace-stack`, rộng 760 px): nền `batch-samples-deck.svg` (hai dải lượt); lớp `batch-samples-td.svg` (bảy chuyển gom theo nơi rời: bốn rời Mát, ba rời Nóng); mục "Hình cần vẽ"
  - bảng (`table.trace.calc`; mỗi hàng một lượt bấm 1–2; ô đổi tô):
    | Mục tiêu, lượt quét | $\Delta(\mathrm M)$ | $\Delta(\mathrm N)$ | $\tD V$ mới |
    |---|---|---|---|
    | TD, $1$ | $3\cdot2+1=7$ | $1-2\cdot10=-19$ | $(\tfrac78;-\tfrac{19}8)$ |
    | TD, $2$ | $3\cdot(-\tfrac1{16})+\tfrac9{16}=\tfrac38$ | $\tfrac{61}{16}+2\cdot(-\tfrac{61}8)=-\tfrac{183}{16}$ | $(\tfrac{59}{64};-\tfrac{487}{128})$ |
  - hiển thị (hiện dần, trước hàng 2; sai lệch của chuyển Mát sang Nóng và của tự chuyển, đọc bảng đầu lượt quét 2): $$\begin{aligned}\tC{2+\tfrac12\bigl(-\tfrac{19}8\bigr)}-\tD{\tfrac78}&=-\tfrac1{16}\\\tC{1+\tfrac12\cdot\tfrac78}-\tD{\tfrac78}&=\tfrac9{16}\end{aligned}$$
  - "Mọi mẫu của lượt quét 2 đọc bảng $(\tfrac78;-\tfrac{19}8)$ của đầu lượt quét." (hiện dần, lượt bấm 3)
- **Số đếm:** đo 30; trần 40 (trang có hình).
- **Ghi chú diễn giả:** Đây là nửa đầu Ví dụ 05.14. Bảy mẫu chuyển: rời Mát ba chuyển sang Nóng và một tự chuyển; rời Nóng một chuyển về Mát và hai chuyển vào Quá nhiệt. Ở lượt quét 2, chuyển Mát sang Nóng có mục tiêu $2-\tfrac{19}{16}=\tfrac{13}{16}$, sai lệch $-\tfrac1{16}$; tự chuyển có mục tiêu $1+\tfrac{7}{16}=\tfrac{23}{16}$, sai lệch $\tfrac9{16}$. Hai lời gọi `batch_sweep` của ghi chú cho đúng hai hàng. (≈ 110 âm tiết)
- **Lý do:** NT-RL-14 vòng rút gọn (chạy tay ngay sau listing, bảng một hàng mỗi lượt quét, NT23); Codex 3.4, 7.2 (hình gom mẫu cho thấy mẫu nào vào gia số nào; điều phối viên mục 4). **Mục tiêu:** 5. **Liên kết:** ← thuật toán; → mục tiêu Monte Carlo.
- **Quyết định:** sửa `D03` của dàn ý (số của xe đua). Vòng 1: tách theo mục tiêu thành hai trang, mỗi trang một lớp hình gom mẫu (mục 7, lệch 15). Vòng 2: hai dòng sai lệch của Ví dụ 05.14 cho thấy nguồn của $-\tfrac1{16}$ và $\tfrac9{16}$ ở hàng 2 (Codex mạch 4, 4.5).

#### `L05-4-06` Chạy tay hai lượt quét, mục tiêu Monte Carlo
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D03.
- **Mặt trang:**
  - câu nối: "Từ cùng bảng 0 và bước học $\tfrac18$, Monte Carlo dùng bốn lợi tức lần ghé đầu:"
  - hình (`figure.trace-stack`, rộng 760 px): nền `batch-samples-deck.svg`; lớp `batch-samples-mc.svg` (bốn lần ghé đầu tô nền, ba lần ghé sau viền mảnh; Mát $\tfrac74$, $-\tfrac12$; Nóng $-\tfrac12$, $-10$; H21 ở mục "Hình cần vẽ": ghi nhỏ lợi tức $-3$, $-10$, $-3$ cạnh ba lần ghé sau; nhãn "không đọc bảng" thay bằng "mục tiêu không đọc bảng" và mũi tên từ hộp bảng tới phép trừ dự báo)
  - bảng (cùng khuôn trang trước; mỗi hàng một lượt bấm 1–2):
    | Mục tiêu, lượt quét | $\Delta(\mathrm M)$ | $\Delta(\mathrm N)$ | $\tD V$ mới |
    |---|---|---|---|
    | Monte Carlo, $1$ | $\tfrac74-\tfrac12=\tfrac54$ | $-\tfrac12-10=-\tfrac{21}2$ | $(\tfrac5{32};-\tfrac{21}{16})$ |
    | Monte Carlo, $2$ | $\tfrac54-2\cdot\tfrac5{32}=\tfrac{15}{16}$ | $-\tfrac{21}2+2\cdot\tfrac{21}{16}=-\tfrac{63}8$ | $(\tfrac{35}{128};-\tfrac{147}{64})$ |
  - "Sau hai lượt quét, Mát là $0{,}92$ với TD và $0{,}27$ với Monte Carlo." (hiện dần, lượt bấm 3)
- **Số đếm:** đo 40; trần 40 (trang có hình). Bước học và bảng đầu như trang trước, nói ở ghi chú diễn giả. Câu kết không xếp hạng hai phương pháp (cổng NT; rủi ro 1 của dàn ý): sau hai lượt quét, bảng TD còn đi xa giới hạn của chính nó.
- **Ghi chú diễn giả:** Đây là nửa sau Ví dụ 05.14, cùng $\alpha=\tfrac18$ và bảng đầu $(0;0)$. Mục tiêu Monte Carlo không đọc bảng, nên lượt quét 2 cùng bốn mẫu, chỉ trừ bảng mới: $\tfrac54-2\cdot\tfrac5{32}=\tfrac{15}{16}$ tại Mát. Hai bảng tiến về hai giới hạn khác nhau: Mát về $\tfrac58$ với Monte Carlo, về $-\tfrac{10}{13}\approx-0{,}77$ với TD. Tốc độ sau hai lượt quét vì thế không cho biết phương pháp nào tốt hơn. (≈ 100 âm tiết)
- **Lý do:** như trang trước; hai mục tiêu cùng khuôn bảng để so sánh trên cùng số (luật ví dụ chạy suốt). **Mục tiêu:** 5. **Liên kết:** ← mục tiêu TD; → nghiệm Monte Carlo.
- **Quyết định:** tách (như trang trước). Vòng 2: câu nối nhắc bảng đầu và bước học chung với trang trước (Codex mạch 4, 4.5; Codex toàn bài); lớp hình sửa để thấy phần trừ dự báo vẫn đọc bảng (Codex mạch 4, 4.3). Hình đường đi của Mát qua các lượt quét (Codex mạch 4, 4.6) cần giá trị ở lượt quét 5 và 10 mà ghi chú không có: đề xuất tác giả.

#### `L05-4-07` Nghiệm Monte Carlo theo lô
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D04.
- **Mặt trang:**
  - câu nối: "Lợi tức Monte Carlo giữ nguyên qua mọi lượt quét; $\bar g(s)$ là trung bình của $n(s)$ lợi tức tại $s$:"
  - hiển thị (`aligned`, hai dòng): $$\begin{aligned}\Delta_k(s)&=n(s)\bigl[\bar g(s)-\tD{V_k(s)}\bigr]\\\tD{V_{k+1}(s)}-\bar g(s)&=\bigl[1-\alpha n(s)\bigr]\bigl[\tD{V_k(s)}-\bar g(s)\bigr]\end{aligned}$$
  - hình: `mc-batch-contract-deck.svg` (rộng 640 px; H22 ở mục "Hình cần vẽ": đoạn thẳng của Mát với ba điểm "dự báo cũ" $0$, "dự báo mới" $\tfrac5{32}$, "trung bình mẫu" $\tfrac58$; khoảng còn lại ghi "còn $\tfrac34$")
  - "**Mệnh đề.** Nếu $\alpha n(s)\in(0,2)$, khoảng cách tới trung bình mẫu giảm sau mỗi lượt quét."
  - hiển thị (thay số, $\alpha=\tfrac18$, $n(\mathrm M)=2$): $$1-\tfrac18\cdot2=\tfrac34,\qquad\tD{V_k}\to\bigl(\tfrac58;-\tfrac{21}4\bigr)$$
- **Số đếm:** đo 35; trần 40. Ba ký hiệu nội dòng trong phần chữ (TB11; Codex 6.3); điều kiện bước học vào công thức hiển thị.
- **Ghi chú diễn giả:** Đây là Mệnh đề 05.26. Giới hạn $(\tfrac58;-\tfrac{21}4)$ là bảng Monte Carlo của mạch 2. Mỗi trạng thái có $n=2$ mẫu lần ghé đầu, nên hệ số là $1-\tfrac28=\tfrac34$. Gia số tại $s$ là $n(s)[\bar g(s)-V_k(s)]$, nên mỗi lượt quét thu hẹp khoảng cách tới $\bar g(s)$ theo hệ số $1-\alpha n(s)$. Giới hạn $\bar g(s)$ là số làm nhỏ nhất tổng bình phương $\sum_i(g_i(s)-c)^2$. Kiểm số: $\tfrac5{32}-\tfrac58=-\tfrac{15}{32}=\tfrac34\cdot(-\tfrac58)$. Nghiệm Monte Carlo theo lô là trung bình mẫu trên toàn bộ dữ liệu, không thêm thông tin so với Monte Carlo trực tuyến với $\alpha_n=1/n$. (≈ 115 âm tiết)
- **Lý do:** NT-RL-14 (đánh giá: điểm bất động và điều kiện hội tụ). **Mục tiêu:** 5. **Liên kết:** ← chạy tay; → nghiệm TD.
- **Quyết định:** sửa `D04` của dàn ý. Vòng 2: dòng trung gian của chứng minh Mệnh đề 05.26 lên mặt trang dưới dạng truy hồi một lượt quét; điều kiện vào câu mệnh đề; hình đoạn thẳng cho thấy phần khoảng cách bị xóa (Codex mạch 4, 4.7 và 6.2). Trang có hình, trần 40.  Vòng 3: dòng thay số thành công thức hiển thị thứ hai, ghi $n(\mathrm M)=2$ để thấy số mẫu vào hệ số $\tfrac34$; phần chữ còn hai ký hiệu nội dòng (Claude mạch 4 vòng 2, 4.4).

#### `L05-4-08` Nghiệm TD theo lô: mô hình đếm
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D05.
- **Mặt trang:**
  - hình: `count-model-deck.svg` (rộng 560 px, bản thu gọn của trang mốc `L05-1-08`: Mát bốn chuyển, thưởng trung bình $\tfrac74$, tần suất $\tfrac14$ và $\tfrac34$; Nóng ba chuyển, thưởng trung bình $-\tfrac{19}3$, tần suất $\tfrac13$ về Mát và $\tfrac23$ kết thúc)
  - hiển thị (`aligned`, hai dòng; bốn mẫu TD rời Mát, bảng bất kỳ): $$\begin{aligned}\Delta(\mathrm M)&=4\Bigl[\tA{\tfrac74}+\tB{\tfrac12}\bigl(\tfrac14\tD{V(\mathrm M)}+\tfrac34\tD{V(\mathrm N)}\bigr)-\tD{V(\mathrm M)}\Bigr]\\\Delta(s)&=n(s)\bigl[(\hat T\tD V)(s)-\tD{V(s)}\bigr],\qquad\hat T\tD V=\tA{\hat r}+\tB\gamma\,\hat p\,\tD V\end{aligned}$$
  - chú giải: "$\hat T$: $T_\pi$ với $(\hat p,\tA{\hat r})$ thay mô hình thật"
  - "**Mệnh đề.** Khi mỗi trạng thái có mẫu, gia số là 0 đúng khi $\tD V=\hat T\tD V$."
  - "Ước lượng tương đương chắc chắn (certainty-equivalence estimate) coi mô hình đếm là đúng."
- **Số đếm:** đo 37; trần 40. Dòng hai của công thức cho thấy $\hat r(\mathrm M)=\tfrac74$ và tần suất $\tfrac14$, $\tfrac34$ của trang mốc so sánh trở lại trong gia số (Codex 3.4). $\hat p$, $\hat r$ có chú giải vì đã cách trang mốc hơn năm trang (cổng NT, NT9). Tên "ước lượng tương đương chắc chắn" lên mặt trang lần đầu ở đây, kèm nghĩa (điều phối viên mục 6; Codex 5.2). Hệ số co và điều kiện bước học sang `L05-4-11` (Codex 3.4).
- **Ghi chú diễn giả:** Đây là Mệnh đề 05.27(a). Tên "tương đương chắc chắn" nói rằng ước lượng coi mô hình đếm là đúng. Tổng phần thưởng của $n(s)$ mẫu rời $s$ là $n(s)\hat r(s)$, tổng $\gamma V(s')$ là $n(s)\gamma\sum_{s'}\hat p(s'\mid s)V(s')$; ở Mát, $n=4$, phần thưởng $2,2,1,2$ cộng được $7$, và ba trong bốn chuyển sang Nóng. Gia số bằng $0$ ở mọi trạng thái đúng khi bảng thỏa phương trình Bellman của mô hình đếm, nên điểm dừng của TD theo lô là nghiệm của trang mốc so sánh. Mô hình đếm là mô hình hợp lý cực đại của quá trình Markov từ dữ liệu (Sutton và Barto 2018, §6.3, tr. 128). (≈ 155 âm tiết)
- **Lý do:** NT-RL-14 (đánh giá); quan hệ với mốc của mạch 1 nói rõ; NT-RL-19 (ước lượng tương đương chắc chắn: tên, nghĩa). **Mục tiêu:** 5. **Liên kết:** ← nghiệm Monte Carlo; → so sánh với $v_\pi$.
- **Quyết định:** sửa `D05` của dàn ý. Vòng 1: gia số tại Mát viết từ dữ liệu thay cho dòng hệ số co. Vòng 2: giả thiết "mỗi trạng thái có mẫu" vào câu mệnh đề, mệnh đề viết bằng lời (Codex mạch 4, 4.8; Codex toàn bài); tên ước lượng có nghĩa ở lần đầu; hình mô hình đếm của trang mốc dùng lại, thay dòng một của công thức và chú giải $\hat r$, $\hat p$ (Codex mạch 4, 4.8 và 6.2). Nghiệm $(-\tfrac{10}{13};-\tfrac{84}{13})$ đọc trên hình và ở bảng trang kế. Trang có hình, trần 40.  Vòng 3: chú giải nói $\hat T$ là $T_\pi$ của Bài 04 trên mô hình đếm, quan hệ tổng quát và riêng; $n(s)$ đã có nghĩa ở `L05-4-07` và hình ghi bốn, ba chuyển (Claude mạch 4 vòng 2, 4.3).

#### `L05-4-09` So sánh ba nghiệm theo lô với $v_\pi$
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D06.
- **Mặt trang:**
  - câu nối: "Ba nghiệm theo lô trên cùng hai lượt:"
  - bảng (ô sai số nhỏ nhất của mỗi cột tô nền):
    | Nghiệm theo lô | $\tD{V(\mathrm M)}$ | $\tD{V(\mathrm N)}$ | Sai số tuyệt đối, Mát | Sai số tuyệt đối, Nóng |
    |---|---:|---:|---:|---:|
    | giá trị đúng $\tD{v_\pi}$ | $1{,}412$ | $-4{,}941$ | | |
    | Monte Carlo lần ghé đầu | $0{,}625$ | $-5{,}250$ | $0{,}787$ | $0{,}309$ |
    | Monte Carlo mọi lần ghé | $-1{,}188$ | $-6{,}833$ | $2{,}599$ | $1{,}892$ |
    | TD, tương đương chắc chắn | $-0{,}769$ | $-6{,}462$ | $2{,}181$ | $1{,}520$ |
  - "Ở đây Monte Carlo lần ghé đầu gần $\tD{v_\pi}$ nhất; tần suất Mát sang Nóng là $\tfrac34$, thật là $\tfrac14$."
  - "Nghiệm Monte Carlo lần ghé đầu không thỏa phương trình của mô hình đếm:"
  - hiển thị: $$\tA{\tfrac74}+\tB{\tfrac12}\bigl(\tfrac14\cdot\tfrac58+\tfrac34\cdot\bigl(-\tfrac{21}4\bigr)\bigr)=-\tfrac9{64}\ne\tfrac58$$
- **Số đếm:** đo 73; trần 80 (trang so sánh). Câu nối nói "ba nghiệm", khớp ba hàng (cổng NT). Phi ví dụ là câu đủ, không nhãn (Codex 6.3; điều phối viên mục 6). Dòng "nghiệm TD tin tần suất $\tfrac34$" sang ghi chú diễn giả: bảng đã cho các sai số (Codex 6.2).
- **Ghi chú diễn giả:** Đây là Ví dụ 05.15. Hai nghiệm lần ghé đầu và TD khác nhau $\tfrac{145}{104}\approx1{,}39$ ở Mát. Phép thế: $\tfrac74+\tfrac12(\tfrac14\cdot\tfrac58-\tfrac34\cdot\tfrac{21}4)=-\tfrac9{64}$. Nghiệm TD tin tần suất $\tfrac34$ từ Mát sang Nóng, trong khi xác suất thật là $\tfrac14$, nên đánh giá Mát thấp. Trên bài thực hành Lunar Lander, một lần chạy cho sai số $J$ trên lượt kiểm tra $1\,626{,}8$ với Monte Carlo theo lô và $1\,835{,}8$ với TD theo lô; ô gộp không có tính Markov, và thước đo $J$ nghiêng về Monte Carlo. (≈ 140 âm tiết)
- **Lý do:** NT30 (so sánh là bảng); NT-RL-4 (không kết luận phương pháp nào tốt hơn chung chung). Phi ví dụ của ước lượng tương đương chắc chắn có số (NT-RL-19). **Mục tiêu:** 5. **Liên kết:** ← nghiệm TD; → trường hợp ngược lại.
- **Quyết định:** sửa `D06` của dàn ý (tiêu đề "So sánh …" theo `CAP60_TITLE`). Vòng 2: hàng giá trị đúng làm mốc, cột ghi "sai số tuyệt đối", ô nhỏ nhất tô nền; câu kết nêu kết quả và nguyên nhân trên dữ liệu này thay cho câu chung "phụ thuộc dữ liệu"; phép thế đầy đủ thành công thức hiển thị (Codex mạch 4, 4.9; Codex toàn bài). Dòng Lunar Lander (Codex mạch 4, 5.3) ở ghi chú diễn giả vì mật độ.

#### `L05-4-10` Khi TD tận dụng được nhiều mẫu hơn: hai trạng thái A, B
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D06.
- **Mặt trang:**
  - hình: `ab-batch-deck.svg` (rộng 820 px; trái: tám lượt, một lượt A sang B rồi kết thúc, bảy lượt chỉ có B, sáu lượt phần thưởng $1$; phải: Monte Carlo theo lô $V(\mathrm A)=0$, TD theo lô $V(\mathrm A)=\tfrac34=V(\mathrm B)$; H23 ở mục "Hình cần vẽ": thưởng $0$ ghi trên cả hai cạnh của dải đầu, ngoặc gom tám lần ghé B "sáu lần thưởng 1", mũi tên từ cụm B về A tới kết quả TD; H27: nhãn "γ = 1", "≤ 2 bước" trên hình)
  - "Nếu A luôn sang B, thưởng 0, và quá trình Markov thì $v(\mathrm A)=v(\mathrm B)$."
  - "TD ước lượng A từ cả tám lượt, nên được kỳ vọng sai số nhỏ hơn."
- **Số đếm:** đo 29; trần 40. Câu nối bỏ: tiêu đề nêu ý. Giả thiết của ví dụ lên mặt trang: $\gamma=1$, lượt dài nhiều nhất hai bước (Codex 5.1); "A chỉ được ghé một lần" đọc được trên hình. Kết luận viết có điều kiện (Codex 3.4): một lần ghé A không đủ để biết A luôn sang B. Tên A, B giải thích ở lần dùng đầu.
- **Ghi chú diễn giả:** Đây là Ví dụ 05.16 (Sutton và Barto 2018, Ví dụ 6.4, tr. 127–128). Tại B, tám mẫu cho $\tfrac68=\tfrac34$ với cả hai mục tiêu. Tại A, Monte Carlo theo lô lấy lợi tức duy nhất $0$; mô hình đếm có A luôn sang B với phần thưởng $0$, nên TD theo lô cho $\tfrac34$. Với điều kiện trên mặt trang, nghiệm TD được kỳ vọng sai ít hơn trên dữ liệu mới; không có giá trị đúng nào để so. Với $\gamma=1$, nghiệm TD vẫn duy nhất vì mọi lượt kết thúc sau nhiều nhất hai bước; hệ số co của trang sau không áp dụng nguyên văn cho ví dụ này. (≈ 140 âm tiết)
- **Lý do:** NT-RL-4 (cả hai chiều của "phụ thuộc dữ liệu" có số); dàn ý chốt 6 (dẫn nguồn ở ghi chú diễn giả). **Mục tiêu:** 5. **Liên kết:** ← so sánh; → hội tụ.
- **Quyết định:** tách `D06` của dàn ý (ví dụ A, B sang trang riêng vì mật độ; mục 7, lệch 4). Vòng 2: tiêu đề không còn "trường hợp ngược lại", để không đọc thành TD luôn chính xác hơn; câu kết nêu đủ điều kiện "thưởng 0" và "được kỳ vọng" của Ví dụ 05.16 (Codex mạch 4, 4.10; Codex toàn bài; chốt 3 của điều phối viên).  Vòng 3 (khuôn mắt xích): câu điều kiện kết thúc bằng $v(\mathrm A)=v(\mathrm B)$, mắt xích giữa giả thiết Markov và việc TD dùng tám lượt (Ví dụ 05.16; Claude mạch 4 vòng 2, 4.6); $\gamma=1$ và độ dài lượt chuyển thành nhãn hình (H27).

#### `L05-4-11` Hội tụ: cập nhật theo lô
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D07.
- **Mặt trang:**
  - câu nối: "Với điều kiện đủ của TD, ô mới là trung bình có trọng số của ô cũ và $(\hat T\tD{V_k})(s)$:"
  - hiển thị (lượt quét TD, $\beta=\alpha n(s)$): $$\tD{V_{k+1}(s)}=\bigl[1-\alpha n(s)\bigr]\tD{V_k(s)}+\alpha n(s)\,(\hat T\tD{V_k})(s)$$
  - bảng:
    | Mục tiêu | Điều kiện đủ | Trên hai lượt |
    |---|---|---|
    | Monte Carlo | $0<\alpha n(s)<2$ | $n=2$: $\alpha<1$ |
    | TD, $\tB\gamma<1$ | $0<\alpha n(s)\le1$ | $n=(4;3)$: $\alpha\le\tfrac14$ |
  - hiển thị (hệ số co, $\alpha=\tfrac18$): $$c=\max_s\bigl[1-\alpha n(s)(1-\tB\gamma)\bigr]=\max\bigl\{1-\tfrac48\cdot\tfrac12,\ 1-\tfrac38\cdot\tfrac12\bigr\}=\tfrac{13}{16}$$
  - "**Bảo đảm:** với điều kiện đủ, mỗi lượt quét nhân khoảng cách tới nghiệm với nhiều nhất $c$."
- **Số đếm:** đo 48; trần 50 (NT-RL-15(b): tiêu đề "Hội tụ: …", không hình; điều phối viên vòng 1). Hai miền bước học của hai mục tiêu đặt cạnh nhau để không bị đọc là một (Codex 5.1). Hệ số co chuyển từ trang nghiệm TD sang đây (Codex 3.4). Dòng chi phí và dòng Lunar Lander ở ghi chú diễn giả vì trần.
- **Ghi chú diễn giả:** Đây là Mệnh đề 05.26, 05.27(b) và Nhận xét 05.28. Cả hai điều kiện là điều kiện đủ, cần mỗi trạng thái có ít nhất một mẫu; khi $\alpha n(s)$ quá lớn, bảng có thể phân kỳ. Với $\alpha=\tfrac18$: $\beta=\alpha n=(\tfrac12;\tfrac38)$, hệ số $1-\tfrac38\cdot\tfrac12=\tfrac{13}{16}$. Tính thẳng ước lượng tương đương chắc chắn cần bộ nhớ $O(\lvert\mathcal S\rvert^2)$ cho $\hat p$ và khoảng $O(\lvert\mathcal S\rvert^3)$ phép tính; lượt quét tốn $O(\lvert\mathcal D\rvert)$ và không lưu mô hình (Sutton và Barto 2018, §6.3, tr. 128). Trên bài thực hành Lunar Lander, TD theo lô trên toàn bộ tập huấn luyện dừng sau $598$ lượt quét. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (điều kiện hội tụ). **Mục tiêu:** 4, 5. **Liên kết:** ← A, B; → câu hỏi.
- **Quyết định:** sửa `D07` của dàn ý. Vòng 1: tiêu đề theo khuôn "Hội tụ: …"; thêm hệ số co. Vòng 2: dạng trộn của lượt quét cho thấy vì sao số mẫu vào điều kiện: với $0<\alpha n(s)\le1$, ô mới là trung bình có trọng số của dự báo cũ và $\hat T V_k$ (Mệnh đề 05.27(b)); hệ số co có dòng thay số; "Bảo đảm:" giữ chữ "điều kiện đủ" (Codex mạch 4, 4.11; Codex toàn bài; chốt 2). Dòng chi phí sang `L05-4-04`; Lunar Lander $598$ lượt quét ở ghi chú diễn giả vì trần 50.  Vòng 3 (khuôn mắt xích): câu nối là bước một của chứng minh Mệnh đề 05.27(b), trọng số không âm khi $\alpha n(s)\le1$; hệ số co có công thức và dòng thay số; bảo đảm nói $c$ đo gì (Claude mạch 4 vòng 2, 4.2).

#### `L05-4-12` Câu hỏi: bước học lớn theo lô, hai lượt, từ bảng 0
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D08.
- **Mặt trang:**
  - "**Câu hỏi:** Mục tiêu TD, $\alpha=\tfrac12$: giá trị Mát theo lô làm gì?"
  - danh sách lựa chọn (`ol type="A"`):
    - "hội tụ về nghiệm"
    - "dao động đều"
    - "về trung bình mẫu"
    - "đổi phía, biên độ tăng"
  - hình (hiện dần): `batch-oscillation-deck.svg` (rộng 640 px; H24 ở mục "Hình cần vẽ": trục ngang lượt quét, trục đứng giá trị Mát; điểm $0$, $3{,}5$, $-6{,}25$ ở lượt quét 0, 1, 2; trục ngang gãy, điểm $-188{,}4$ ở lượt quét 50 trên thang riêng; đường ngang nét đứt ở nghiệm $-\tfrac{10}{13}$)
  - "**Lời giải:** D. Ở đây $\alpha n(\mathrm M)=2$, ngoài điều kiện đủ." (hiện dần, cùng hình)
- **Số đếm:** đo 40; trần 40. Hai bảng của lời giải ở công thức hiển thị. Các phương án nói rõ đối tượng và mốc ("quanh nghiệm", "về trung bình mẫu"; cổng NT). Lời giải dùng bảng sau $50$ lượt quét của Nhận xét 05.28, cho thấy biên độ tăng (Codex 3.4).
- **Ghi chú diễn giả:** Gia số của lượt quét đầu đã có ở trang chạy tay, $(7;-19)$; chỉ bước học đổi, và $\alpha n(\mathrm M)=2$ vượt điều kiện $\alpha n(s)\le1$. Lượt quét 2 cho $(-6{,}25;-3{,}875)$; ma trận của lượt quét có trị riêng $-1{,}076$, nên dấu đổi sau mỗi lượt quét và biên độ tăng. Phương án A dùng "TD(0) hội tụ tới $v_\pi$" của deck nguồn (tr. 28) không kèm điều kiện bước học; B là hình ảnh dao động của bước hằng trực tuyến (Sutton và Barto 2018, §6.2); C lẫn hai nghiệm theo lô (§6.3). Một bước học hợp lý cho TD(0) trực tuyến là quá lớn ở đây, vì gia số theo lô cộng $n(s)$ sai lệch cùng lúc. (≈ 150 âm tiết)
- **Lý do:** NT33 (trắc nghiệm theo mục 1.9, hiểu nhầm có nguồn; lời giải trên mặt trang). **Mục tiêu:** 5. **Liên kết:** ← hội tụ; → bài tập tổng hợp.
- **Quyết định:** giữ `D08` của dàn ý (phương án theo mục 1.9). Vòng 2: câu hỏi nêu bối cảnh "hai lượt xe đua, từ bảng 0", lời giải chỉ kết luận cho trường hợp đó; hình hiện dần thay công thức hai bảng, dùng ba bảng của Nhận xét 05.28 (Codex mạch 4, 4.12; Codex toàn bài). Đường năm điểm đầu mà Codex đề nghị cần giá trị ở lượt quét 3–5, ghi chú không có: hình dùng các điểm ghi chú có; đề xuất tác giả cho phần còn lại. Trang có hình, trần 40.  Vòng 3 (sửa sai): câu hỏi nói mục tiêu TD; với mục tiêu Monte Carlo, $\alpha n=1$ đưa bảng tới trung bình mẫu sau một lượt quét, nên C cũng đúng (Codex toàn bài vòng 3, ưu tiên 1; Claude mạch 4 vòng 2, 4.1).

#### `L05-4-13` Bài tập tổng hợp: thêm lượt thứ ba
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D09.
- **Mặt trang:**
  - bảng (cùng khuôn `L05-1-07`; hàng lượt 3 tô nền):
    | Lượt | Dãy chuyển | $T$ |
    |---|---|---:|
    | lượt 1 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $4$ |
    | lượt 2 | $\mathrm M\xrightarrow{\mathrm{ch},\,1}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $3$ |
    | lượt 3 | $\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm M\xrightarrow{\mathrm{nh},\,2}\mathrm N\xrightarrow{\mathrm{ch},\,1}\mathrm N\xrightarrow{\mathrm{nh},\,-10}\mathrm Q$ | $4$ |
  - "**Câu hỏi:** Với ba lượt, $\tB\gamma=\tfrac12$:"
  - `ol type="a"`:
    - "Tính nghiệm Monte Carlo lần ghé đầu theo lô."
    - "Giải nghiệm TD theo lô qua mô hình đếm."
    - "So với $\tD{v_\pi}$, giải thích độ lệch mô hình đếm."
- **Số đếm:** đo 40; trần 40 (điều phối viên vòng 1: trang "Bài tập" có lời giải trên mặt trang theo trần 40; cổng NT). Câu nối và ba câu hỏi rút gọn; vòng 2 trả yêu cầu giải thích độ lệch về câu (c).
- **Ghi chú diễn giả:** Đây là Bài tập 05.6 của ghi chú, bài tổng hợp của cả bài: dùng lợi tức và lần ghé đầu của mạch 2, mục tiêu TD và mô hình đếm của mạch 1 và mạch 4, và so sánh với giá trị đúng. Câu (c) còn hỏi vì sao mỗi nghiệm lệch. Gợi ý: nghiệm Monte Carlo theo lô là trung bình mẫu; đếm mọi chuyển rời Mát và rời Nóng trong ba lượt, kể cả tự chuyển; nghiệm TD theo lô thỏa $\hat V=\hat r+\tfrac12\hat p\hat V$. (≈ 110 âm tiết)
- **Lý do:** NT-RL-14 bước 10 (bài tập tổng hợp có "Lời giải:" trên mặt trang, hai trang kế); NT-RL-10. **Mục tiêu:** 2, 5. **Liên kết:** ← câu hỏi; → lời giải phần 1.
- **Quyết định:** giữ `D09` của dàn ý. Vòng 2: câu (c) có lại yêu cầu giải thích của Bài tập 05.6 (Codex mạch 4, 4.13; Codex toàn bài); câu nối "Thêm lượt 3" bỏ, tiêu đề đã nói; hàng lượt 3 tô nền.

#### `L05-4-14` Bài tập tổng hợp: lời giải, nghiệm Monte Carlo và mô hình đếm
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D10.
- **Mặt trang:**
  - "**Lời giải:** (a) Trung bình các lợi tức lần ghé đầu cho nghiệm Monte Carlo:" (hiện dần)
  - hiển thị (hiện dần): $$\tD{V(\mathrm M)}=\tfrac13\bigl(\tC{\tfrac74}-\tC{\tfrac12}+\tC2\bigr)=\tfrac{13}{12},\qquad\tD{V(\mathrm N)}=\tfrac13\bigl(\tC{-\tfrac12}\tC{-10}\tC{-4}\bigr)=-\tfrac{29}6$$
  - "(b) Đếm các chuyển của ba lượt:" (hiện dần)
  - bảng (hiện dần; phần đếm do lượt 3 đóng góp tô nền như ở đề):
    | Rời | Số chuyển | Sang Mát | Sang Nóng | Vào Quá nhiệt | $\tA{\hat r}$ |
    |---|---:|---:|---:|---:|---:|
    | Mát | $6$ | $2$ | $4$ | $0$ | $\tfrac{11}6$ |
    | Nóng | $5$ | $1$ | $1$ | $3$ | $-\tfrac{28}5$ |
- **Số đếm:** đo 34; trần 40.
- **Ghi chú diễn giả:** Lượt 3 có lợi tức $(2,0,-4,-10)$: Mát được ghé ở $t=0,1$, lần ghé đầu cho $2$; Nóng ở $t=2,3$, lần ghé đầu cho $-4$. Trung bình: $(\tfrac74-\tfrac12+2)/3=\tfrac{13}{12}$ và $(-\tfrac12-10-4)/3=-\tfrac{29}6$. Rời Mát: phần thưởng $2,2,1,2,2,2$, tổng $11$. Rời Nóng: phần thưởng $1,-10,-10,1,-10$, tổng $-28$. Tần suất: từ Mát $\hat p=(\tfrac13;\tfrac23)$; từ Nóng $\hat p(\mathrm M)=\hat p(\mathrm N)=\tfrac15$. (≈ 120 âm tiết)
- **Lý do:** NT-RL-14 bước 10 (lời giải trên mặt trang, mỗi dòng một bước); NT23. **Mục tiêu:** 2, 5. **Liên kết:** ← đề; → lời giải phần 2.
- **Quyết định:** tách `D10` của dàn ý thành hai trang lời giải (mật độ; mục 7, lệch 7). Vòng 2: chuỗi "Mẫu lần ghé đầu… nghiệm…" thành câu đủ và công thức hiển thị (Codex mạch 4, 6.3); số đếm của lượt 3 tô cùng kiểu ở đề (Codex mạch 4, 4.13).

#### `L05-4-15` Bài tập tổng hợp: lời giải, nghiệm TD và so sánh
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="cap-nhat-theo-lo"`. Mã dàn ý D10.
- **Mặt trang:**
  - "**Lời giải:** (b) Hệ của mô hình đếm:" (hiện dần)
  - hiển thị (hiện dần): $$\begin{aligned}\tD{\hat V(\mathrm M)}&=\tA{\tfrac{11}6}+\tfrac16\tD{\hat V(\mathrm M)}+\tfrac13\tD{\hat V(\mathrm N)}\\\tD{\hat V(\mathrm N)}&=\tA{-\tfrac{28}5}+\tfrac1{10}\tD{\hat V(\mathrm M)}+\tfrac1{10}\tD{\hat V(\mathrm N)}\end{aligned}$$
  - hiển thị (hiện dần): $$\tD{\hat V}=\bigl(-\tfrac{13}{43};-\tfrac{269}{43}\bigr)\approx(-0{,}30;-6{,}26)$$
  - "(c) Sai số:" và bảng (hiện dần):
    | | Mát | Nóng |
    |---|---:|---:|
    | Monte Carlo | $0{,}33$ | $0{,}11$ |
    | TD | $1{,}71$ | $1{,}31$ |
  - "Tần suất sang Nóng và vào Quá nhiệt quá cao, nên cả hai trạng thái bị đánh giá thấp." (hiện dần)
- **Số đếm:** đo 35; trần 40. Nghiệm ở công thức hiển thị thứ hai; sai số thành bảng một hàng mỗi nghiệm. Dòng cuối nêu tần suất lệch ở cả hai trạng thái (Codex 3.4).
- **Ghi chú diễn giả:** Hệ số $\tfrac16=\tfrac12\cdot\tfrac13$ và $\tfrac1{10}=\tfrac12\cdot\tfrac15$ là $\gamma\hat p$. Phương trình đầu cho $\hat V(\mathrm M)=\tfrac{11}5+\tfrac25\hat V(\mathrm N)$; phương trình sau cho $9\hat V(\mathrm N)=-56+\hat V(\mathrm M)$. Thế vào: $\tfrac{43}5\hat V(\mathrm N)=-\tfrac{269}5$. So với hai lượt, nghiệm Monte Carlo gần $v_\pi$ hơn ($0{,}33$ thay cho $0{,}79$ ở Mát), còn nghiệm TD vẫn sai xa. Mô hình đếm vì vậy đánh giá cả hai trạng thái thấp; ba lượt vẫn quá ít để tần suất gần xác suất thật. Cả ba phương pháp của bài chỉ đánh giá chính sách đã sinh dữ liệu. (≈ 130 âm tiết)
- **Lý do:** như trang trước. **Mục tiêu:** 5. **Liên kết:** ← lời giải phần 1; → tiêu đề mạch 5.
- **Quyết định:** tách (như trang trước). Vòng 2 (sửa số): sai số TD ở Nóng là $\tfrac{961}{731}\approx1{,}3146$, làm tròn hai chữ số là $1{,}31$, không $1{,}32$ (Codex mạch 4, 5.1; ghi chú ghi $1{,}315$). Câu cuối nêu quan hệ nhân quả giữa tần suất lệch và đánh giá thấp, theo câu (c) của ghi chú (Codex mạch 4, 4.13).

**Thời lượng mạch 4:** 27 phút (tiêu đề 0,5; giới hạn 1,5; ý tưởng 1,5; định nghĩa 2; thuật toán 2; chạy tay 4; đánh giá `L05-4-07`–`L05-4-11` 8,5; câu hỏi 2; bài tập tổng hợp 5). Vòng 2: một phút từ phần đánh giá sang chạy tay, cho hai dòng sai lệch mới ở `L05-4-05` (Codex toàn bài).

### Mạch 5. Tổng kết

`#/5`, `data-mach="tong-ket"`, 8 trang, 13 phút. Ghi chú: "Tóm tắt chương", "Câu hỏi ôn cuối chương", "Bài tập củng cố", "Tài liệu tham khảo". Không khái niệm mới (TB32, NT15); fragment được dùng (NT-RL-15(c)). Bài tập tổng hợp có lời giải đã ở `L05-4-13`–`L05-4-15` (bản giao việc: mạch 4 mang Bài tập 05.6).

**Dòng dẫn (cho người viết, không lên trang):** mạch gom bốn khối của bài về một quy tắc cập nhật với hai loại mục tiêu, nêu bảo đảm và giới hạn của từng khối, rồi trả lời có điều kiện câu hỏi trung tâm.

**Câu chuyện.** Sơ đồ của trang nội dung trở lại, mỗi khối thêm bảo đảm và giới hạn; cả ba phương pháp đánh giá chính sách đã sinh dữ liệu và khác nhau ở mục tiêu và thời điểm ghi bảng. Một bảng gom kết quả chính và điều kiện hội tụ với giả thiết không được bỏ; một bảng gom ba phương pháp với mục tiêu, dữ liệu, điều kiện dừng và giới hạn. Câu hỏi trung tâm được trả lời theo điều kiện: Monte Carlo khi lượt kết thúc và độc lập, TD(0) khi cần cập nhật sau mỗi chuyển, cập nhật theo lô khi chỉ có một tập lượt cố định. Ba câu hỏi tự kiểm tra và bảng bài tập về nhà đóng bài.

**Thứ tự trên deck:** `L05-5-00` (điểm vào mạch 5) → `L05-5-01` sơ đồ → `L05-5-02`, `L05-5-03` hai bảng → `L05-5-04` vấn đề trung tâm → `L05-5-05` câu hỏi tự kiểm tra → `L05-5-06` bài tập về nhà → `L05-5-07` tài liệu.

#### `L05-5-00` Tổng kết (điểm vào mạch 5)
- **Dữ liệu:** `section.strand-title`, `id="mach-5"`, `data-buoc="tieu-de-mach"`. Mã dàn ý E00.
- **Mặt trang:**
  - h2: `span.strand-number` "5." + "Tổng kết"
  - `p.strand-keys strand-keys-list`, ba `span.key`:
    - "hai loại mục tiêu, lợi tức và mục tiêu TD; ghi bảng sau từng mẫu hay sau cả lượt quét"
    - "độ chệch, phương sai và điều kiện hội tụ của các phương pháp"
    - "hai nghiệm theo lô: trung bình mẫu và giá trị của mô hình đếm"
- **Số đếm:** không đếm.
- **Ghi chú diễn giả:** Thừa hưởng: ba phương pháp dự đoán phi mô hình, mỗi phương pháp với một thuật toán, một ví dụ tính tay trên xe đua, một bảo đảm và một giới hạn. Việc của mạch: đặt chúng cạnh nhau theo cùng tiêu chí và trả lời câu hỏi trung tâm. Đầu ra: bảng kết quả và điều kiện hội tụ, bảng phương pháp, bài tập về nhà. (≈ 80 âm tiết)
- **Lý do:** NT-RL-18, NT15. **Mục tiêu:** cả năm. **Liên kết:** ← bài tập tổng hợp; → sơ đồ bốn khối.
- **Quyết định:** sửa `E00` của dàn ý. Vòng 2: khóa một nói "lợi tức và mục tiêu TD" và hai thời điểm ghi bảng; khóa hai gọi đúng đối tượng hội tụ là dãy bảng của phương pháp, không là mục tiêu (Codex mạch 5, 3.1; Codex toàn bài).

#### `L05-5-01` Tổng kết: bốn khối, bảo đảm và giới hạn
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E00.
- **Mặt trang:**
  - câu nối: "Các phương pháp khác nhau ở mục tiêu và lúc ghi bảng."
  - "Nghiệm nào gần giá trị thật hơn còn phụ thuộc dữ liệu." (hiện dần, sau lớp 3)
  - hình (`figure.trace-stack`, rộng 820 px): nền `anchor-chain-summary-base.svg` (bốn khối, chú giải viền liền: bảo đảm, nét đứt: giới hạn; H25 ở mục "Hình cần vẽ": khối bài toán vẽ các lượt đi vào bảng giá trị trống, hàm động lực bị che như hình mở bài; nhãn giới hạn đặt trên mũi tên sang khối sau); lớp `anchor-chain-summary-l1.svg` (hiện dần 1: "lần ghé đầu, bước $1/n$: không chệch", phương sai $\sigma^2/n$; mũi tên sang TD "chờ hết lượt"); lớp `-l2` (hiện dần 2: TD(0) với bước Robbins–Monro hội tụ về $v_\pi$; mũi tên sang theo lô "phụ thuộc thứ tự"); lớp `-l3` (hiện dần 3: theo lô, "trung bình mẫu" và "giá trị mô hình đếm" tách hai đầu ra; "lưu dữ liệu")
- **Số đếm:** đo 24; trần 80 (tiêu đề "Tổng kết…"). Câu nối theo Codex 3.5: nói điểm chung và hai trục khác nhau của ba phương pháp, thay câu kể lại hình.
- **Ghi chú diễn giả:** Khối đầu là bài toán: ước lượng $v_\pi$ khi chỉ có các lượt; giới hạn của cách thô nhất là mô hình đếm từ ít lượt lệch xa xác suất thật. Mỗi lượt bấm thêm bảo đảm và giới hạn của một phương pháp, và giới hạn của khối trước là lý do của khối sau: chờ hết lượt dẫn tới TD(0), phụ thuộc thứ tự dẫn tới cập nhật theo lô. Khối cuối dùng được cả hai mục tiêu, và với mục tiêu TD nó quay lại mô hình đếm của mạch 1, lần này là điểm dừng của TD theo lô. (≈ 115 âm tiết)
- **Lý do:** NT15, TB2 (sơ đồ neo trở lại ở tổng kết); NT30. **Mục tiêu:** cả năm. **Liên kết:** ← tiêu đề mạch; → kết quả và điều kiện hội tụ.
- **Quyết định:** tách `E00` của dàn ý (sơ đồ neo đủ bốn khối rời trang tiêu đề mạch sang trang riêng, NT-RL-18; mục 7, lệch 10). Vòng 2: câu nối ngắn; bảo đảm của Monte Carlo gắn với lần ghé đầu và bước $1/n$; "TD cho mô hình đếm" thành "giá trị mô hình đếm", vì TD theo lô không dựng mô hình; giới hạn đặt trên mũi tên dẫn tới cải tiến (Codex mạch 5, 3.2; H25).

#### `L05-5-03` Tổng kết: ba phương pháp
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E02.
- **Mặt trang:**
  - câu nối: "Mỗi lần ghi, bảng sửa một sai lệch hoặc tổng sai lệch:"
  - hiển thị (`aligned`, hai dòng): $$\begin{aligned}&(1)\quad\tD{V(s)}\leftarrow\tD{V(s)}+\alpha\bigl[\tC Y-\tD{V(s)}\bigr]\\&(2)\quad\tD{V(s)}\leftarrow\tD{V(s)}+\alpha\,\Delta(s),\qquad\Delta(s)=\textstyle\sum_{i:\,s_i=s}\bigl[\tC{Y_i}-\tD{V(s)}\bigr]\end{aligned}$$
  - bảng:
    | Phương pháp | Quy tắc cập nhật | Dữ liệu, điều kiện dừng | Bảo đảm | Giới hạn |
    |---|---|---|---|---|
    | Monte Carlo lần ghé đầu | (1), $\tC Y=G_t$, $\alpha_n=\tfrac1n$ | lượt kết thúc; đủ lượt | không chệch | chờ hết lượt |
    | TD(0) | (1), $\tC Y=\tA R+\tB\gamma\,\tD{V(s')}$ | từng chuyển; đủ lượt | hội tụ, Robbins–Monro | thứ tự; bước hằng |
    | Cập nhật theo lô | (2), ghi một lần | tập cố định; bảng đổi ít | hai nghiệm, theo mục tiêu | lưu dữ liệu; cần $\alpha n(s)$ nhỏ |
- **Số đếm:** đo 77; trần 80. Bản vòng 1: ô mục tiêu của cập nhật theo lô thêm "cộng dồn" (vòng 2 thay bằng dòng quy tắc (2)): phương pháp cộng mọi sai lệch rồi mới ghi, không ghi sau từng mẫu như câu nối (Codex 3.5). Bản vòng 1: cột bảo đảm nằm ở bảng trước (vòng 2 trả cột về bảng này).
- **Ghi chú diễn giả:** Quy tắc (1) sửa một sai lệch ngay khi có mẫu; quy tắc (2) trừ dự báo đầu lượt quét ở từng mẫu, cộng các sai lệch rồi ghi mọi ô một lần. Bảo đảm của Monte Carlo là cho trung bình mẫu với bước $\tfrac1n$; với bước hằng, giá trị khởi tạo còn trọng số. Bảo đảm của TD(0) cần mỗi trạng thái được cập nhật vô hạn lần; với bước hằng và cập nhật trực tuyến, kỳ vọng của bảng có thể lệch (Nhận xét 05.24). Hai nghiệm theo lô: mục tiêu Monte Carlo cho trung bình mẫu khi $0<\alpha n(s)<2$, mục tiêu TD cho giá trị của mô hình đếm khi $0<\alpha n(s)\le1$, điều kiện đủ. TD(0) dừng một lượt khi gặp trạng thái kết thúc hoặc ở bước $L$, nên dùng được cả lượt bị cắt. Cập nhật theo lô dừng khi gia số nhỏ hoặc hết $K$ lượt quét; điều kiện dừng đó nói bảng đã gần ngừng thay đổi, không nói bảng đã gần $v_\pi$. (≈ 110 âm tiết)
- **Lý do:** NT15 (bảng `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Điều kiện dừng` cho bài nhiều thuật toán; cột quy tắc thành cột mục tiêu, quy tắc chung ở câu nối). **Mục tiêu:** 2, 3, 5. **Liên kết:** ← kết quả và điều kiện hội tụ; → vấn đề trung tâm.
- **Quyết định:** sửa `E02` của dàn ý (tách khỏi bảng kết quả). Vòng 2: cột "Bảo đảm" trở lại bảng phương pháp; "Dữ liệu dùng" và "Điều kiện dừng" gộp một cột để giữ năm cột (Codex mạch 5, 3.4; Codex toàn bài); hai dòng quy tắc cho thấy cập nhật theo lô trừ dự báo ở từng mẫu rồi mới cộng (Thuật toán 05.25); điều kiện dừng theo lô có cả ngân sách $K$ lượt quét. Ô "bước hằng" ở cột giới hạn nhắc hàng bước hằng của `L05-3-14`.  Vòng 3: tổng sai lệch ghi chỉ số $i:\,s_i=s$ như `L05-4-03`; hàng Monte Carlo ghi bước $1/n$ mà bảo đảm không chệch cần; hàng TD ghi mục tiêu một bước; "$M$ lượt", "$K$" thành chữ (Codex toàn bài vòng 3, ưu tiên 1.3; Claude mạch 5 vòng 2, 3.4).

#### `L05-5-02` Tổng kết: kết quả chính và điều kiện hội tụ
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E01, E03.
- **Mặt trang:**
  - "**Giả thiết:** MDP hữu hạn, Markov, chính sách cố định, $\tB\gamma<1$."
  - bảng (`class="compact"`; hai nhóm Monte Carlo và TD(0), ngăn bằng đường kẻ, mỗi nhóm một lượt bấm):
    | Kết quả | Giả thiết không được bỏ | Kết luận |
    |---|---|---|
    | Lợi tức sau lần ghé | xác suất ghé dương | kỳ vọng $\tD{v_\pi(s)}$ |
    | Lần ghé đầu, $\alpha_n=1/n$, lượt kết thúc | lượt độc lập, cùng phân phối | không chệch, $\operatorname{Var}=\sigma^2/n$ |
    | Kỳ vọng mục tiêu TD | bảng cố định | $(T_\pi\tD V)(s)$ |
    | Phương sai mục tiêu TD | bảng đúng | không lớn hơn của lợi tức |
    | TD(0), Robbins–Monro | được ghé vô hạn lần | hội tụ về $\tD{v_\pi}$ |
- **Số đếm:** đo 76; trần 80 (tiêu đề "Tổng kết…"). Vòng 1: gộp hai bảng cũ "kết quả chính" và "điều kiện hội tụ", vì năm trong bảy hàng trùng kết quả (điều phối viên mục 13; Codex 3.5). Cột thứ ba là "Kết luận", gom cột "Công thức hoặc thuật toán" của khuôn NT15 và cột "Kết luận" của bảng hội tụ. Hai miền bước học theo lô ở hai hàng riêng (Codex 5.1). Hàng Monte Carlo bước hằng bỏ: nó ở bảng so sánh của mạch 3. Mỗi ô ≤ 6 chữ ngoài công thức.
- **Ghi chú diễn giả:** Hàng một là Mệnh đề 05.4, với biến cố có lần ghé thứ $k$ mang xác suất dương; hàng hai Định lý 05.12, thêm cùng phân phối trạng thái đầu và xác suất ghé $s$ dương, $n$ là số mẫu tại $s$; hàng ba Mệnh đề 05.20 với bảng cố định, bằng 0 ở trạng thái kết thúc: trung bình các mục tiêu TD là một cập nhật Bellman $(T_\pi V)(s)$; hàng bốn Định lý 05.21, chỉ cho mục tiêu lý tưởng; hàng năm Định lý 05.23, mỗi trạng thái được cập nhật vô hạn lần với xác suất 1. Cột giữa chỉ ghi giả thiết quyết định; dòng "Giả thiết:" là giả thiết chung, cùng dữ liệu theo chính sách. Hai nghiệm theo lô (Mệnh đề 05.26, 05.27) ở bảng phương pháp: Monte Carlo cần $0<\alpha n(s)<2$, TD đủ với $0<\alpha n(s)\le1$, với $n(s)$ là số mẫu cho mục tiêu đang dùng. Với TD(0) bước hằng, nếu số gia được cộng dồn tới cuối lượt rồi mới ghi và $\alpha$ đủ nhỏ, kỳ vọng của bảng hội tụ về $v_\pi$; cả hai cách đều dao động với phương sai tỉ lệ $\alpha$. Mọi lần ghé hội tụ hầu chắc chắn khi số lần ghé có kỳ vọng hữu hạn, nhưng có thể chệch ở số lượt hữu hạn. (≈ 150 âm tiết)
- **Lý do:** NT15 (bảng `Kết quả | Giả thiết không được bỏ | …` và bảng `Phương pháp | Giả thiết không được bỏ | Kết luận`, gộp làm một). **Mục tiêu:** 1–5. **Liên kết:** ← sơ đồ; → ba phương pháp.
- **Quyết định:** gộp `E01` và `E03` của dàn ý (vòng 1, điều phối viên mục 13; mục 7, lệch 15). Vòng 2: một dòng "Giả thiết:" chung, ô bảng chỉ nêu điều kiện riêng (Codex mạch 5, 3.3); điều kiện xác suất dương của lần ghé ("có lần ghé thứ $k$", "ghé được": xác suất ghé dương, nói ở ghi chú diễn giả) (Codex toàn bài; Định lý 05.12, Mệnh đề 05.4); thêm hàng phương sai mục tiêu TD với điều kiện "bảng đúng" của Định lý 05.21 (Codex mạch 5, 3.3; chốt 3); hàng bước hằng sang cột giới hạn của `L05-5-03`; công thức nội dòng thay bằng lời, $n(s)$ là số mẫu cho mục tiêu đang dùng (ghi chú diễn giả). Ba nhóm hiện dần.  Vòng 3: hàng một nêu điều kiện xác suất ghé dương của Mệnh đề 05.4, bớt hai ký hiệu $k$; hàng hai thêm "cùng phân phối" của Định lý 05.12 (Codex toàn bài vòng 3, ưu tiên 1.2; Claude mạch 5 vòng 2, 3.3).

#### `L05-5-04` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E04.
- **Mặt trang:**
  - hộp, hai đoạn: "Tác tử chỉ có các lượt sinh theo một chính sách cố định." / "**Câu hỏi:** ước lượng giá trị của chính sách đó thế nào?"
  - `ul` (mỗi mục hiện dần):
    - "Lượt kết thúc, độc lập, cùng phân phối: trung bình lợi tức lần ghé đầu không chệch."
    - "Lượt bị cắt hay cần ghi ngay: TD(0) hội tụ khi trạng thái Markov, bước Robbins–Monro."
    - "Tập lượt cố định: quét theo lô; lợi tức cho trung bình mẫu, mục tiêu TD cho giá trị mô hình đếm."
- **Số đếm:** đo 80; trần 80 (tiêu đề "Tổng kết…"). Ba câu trả lời là câu có điều kiện, không dạng "nhãn: cụm" (cổng NT; Codex 3.5); giả thiết chi tiết ở bảng `L05-5-02`.
- **Ghi chú diễn giả:** Mỗi câu trả lời kèm điều kiện của nó. Monte Carlo không chệch nhưng phương sai chứa cả phần lượt còn lại (Định lý 05.12). TD(0) chệch khi bảng còn sai, đổi lại mục tiêu chỉ chứa một bước, và cần mọi trạng thái được cập nhật vô hạn lần (Mệnh đề 05.20, Định lý 05.21, 05.23). Trên dữ liệu cố định, hai nghiệm theo lô khác nhau, và nghiệm nào gần $v_\pi$ hơn phụ thuộc dữ liệu: trên hai lượt xe đua là Monte Carlo; trên dữ liệu A, B, nếu quá trình là Markov và A luôn sang B với thưởng 0, nghiệm TD được kỳ vọng có sai số nhỏ hơn (Sutton và Barto 2018, Ví dụ 6.4). Vế đầu của mỗi câu là điều kiện chọn cách làm; vế sau là bảo đảm, và giả thiết đầy đủ của bảo đảm ở bảng kết quả. Cả ba mới đánh giá một chính sách cố định, chưa cho cách chọn hành động. (≈ 135 âm tiết)
- **Lý do:** NT15 (vấn đề trung tâm của cả bài, câu trả lời có điều kiện, nguồn ở ghi chú diễn giả). **Mục tiêu:** cả năm. **Liên kết:** ← ba phương pháp; → câu hỏi tự kiểm tra.
- **Quyết định:** sửa `E04` của dàn ý. Vòng 2: mỗi câu trả lời tách điều kiện chọn phương pháp (vế trước dấu hai chấm) khỏi điều kiện của bảo đảm; nhánh theo lô nêu nghiệm nào ứng với mục tiêu nào; không câu nào nói cải tiến sau luôn chính xác hơn (chốt 3 của điều phối viên; Codex mạch 5, 3.5 và 5.3; Ví dụ 05.15, 05.16). Hộp thêm "cố định", khớp `L05-1-10`.  Vòng 3: mỗi câu giữ điều kiện của bảo đảm (cùng phân phối; mọi ô cập nhật vô hạn lần) và vế lựa chọn; câu theo lô ghép mục tiêu với nghiệm (Codex toàn bài vòng 3, ưu tiên 1.2); đoạn đầu của hộp rút, câu hỏi trong hộp giữ lời ghi chú (NT11).  Vòng cuối (sửa sai): câu một nêu trung bình, tức bước $1/n$; câu hai nêu Markov và lượt bị cắt; câu ba nói giá trị mô hình đếm, TD theo lô không dựng mô hình (Claude mạch 5 vòng 3, 3.5). Điều kiện "mọi trạng thái được cập nhật vô hạn lần" ở `L05-5-02`.

#### `L05-5-05` Câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E05.
- **Mặt trang:**
  - "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - `ol`:
    - "Vì sao mẫu sau lần ghé có kỳ vọng $\tD{v_\pi(s)}$?"
    - "Nêu điều kiện đủ để mục tiêu TD không chệch."
    - "Mọi lượt bị cắt: dùng cách nào, giả thiết gì?"
- **Số đếm:** đo 40; trần 40 (tiêu đề không thuộc `CAP60_TITLE`). Câu ba thay câu "khi nào nghiệm TD theo lô gần $v_\pi$ hơn": câu cũ cho phép trả lời chung chung "tùy dữ liệu"; câu mới là câu ôn 1 cuối chương của ghi chú, buộc phân biệt lượt kết thúc với lượt bị cắt và nhớ giả thiết hội tụ (Codex 3.5).
- **Ghi chú diễn giả:** Câu một hỏi cho lần ghé thứ $k$ bất kỳ: tương lai sau lần ghé chỉ phụ thuộc trạng thái hiện tại, vì biến cố "lần ghé thứ hai ở bước $t$" là hàm của lịch sử tới $t$ (Mệnh đề 05.4). Câu hai: khi bảng bằng $v_\pi$, vì kỳ vọng của mục tiêu là $(T_\pi V)(s)$ và $T_\pi v_\pi=v_\pi$ (Mệnh đề 05.20(d)); đó là điều kiện đủ. Câu ba: chọn TD(0) chứ không chọn Monte Carlo, vì Monte Carlo bỏ mọi lượt bị cắt (Nhận xét 05.10); Định lý 05.23 cần tính Markov của trạng thái, mọi trạng thái được cập nhật vô hạn lần và bước Robbins–Monro. (≈ 125 âm tiết)
- **Lý do:** NT15 (mở bằng "Câu hỏi: trả lời và nêu kết quả đã dùng.", 2–4 câu ngắn; lời giải ở ghi chú diễn giả). **Mục tiêu:** 1, 3, 4. **Liên kết:** ← vấn đề trung tâm; → bài tập về nhà.
- **Quyết định:** sửa `E05` của dàn ý. Vòng 2: câu hai hỏi điều kiện đủ, vì bảng đúng không là điều kiện cần (Mệnh đề 05.20; Codex mạch 5, 3.6; Codex toàn bài).

#### `L05-5-06` Bài tập về nhà
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý E06.
- **Mặt trang:**
  - bảng:
    | Mục | Bài trong ghi chú | Bài trong tệp bài tập |
    |---|---|---|
    | 2. Monte Carlo lần ghé đầu tiên | 05.1, 05.2 | 05.7, 05.8, 05.9, 05.10 |
    | 3. Sai phân thời gian TD(0) | 05.3, 05.4 | 05.11, 05.12, 05.13, 05.14, 05.15 |
    | 4. Cập nhật theo lô | 05.5, 05.6 | |
  - "Ghi chú bài giảng · Bài tập" (hai liên kết `material-viewer.html?doc=materials/lec-05/lecture-note.md&deck=…` và `…/exercises.md&deck=…`)
- **Số đếm:** đo 31; trần 80 (trang "Bài tập" không có lời giải).
- **Ghi chú diễn giả:** Mỗi bài đặt ở mạch cung cấp kiến thức cuối cùng mà bài cần. Bài tập 05.1–05.6 nằm ở mục "Bài tập củng cố" của ghi chú, dựng trên xe đua; 05.7–05.15 ở tệp bài tập, lấy từ Sutton và Barto (2018), chương 5 và 6. Bài 05.9(d) và 05.14(a) đã có đề ở trang bài tập của mạch 2 và mạch 3; 05.6 đã có lời giải ở mạch 4. (≈ 105 âm tiết)
- **Lý do:** NT15 (bảng `Mục | Bài tập` theo mạch cung cấp kiến thức cuối; liên kết viewer). Xếp theo tệp bài tập đã chốt (commit db89d39): 05.7–05.10 mạch 2; 05.11–05.15 mạch 3. Mạch 4 không thêm trang bài tập không lời giải: 05.5 chỉ ở bảng này (điều phối viên vòng 1 bác đề nghị Codex §4 bước 10). **Mục tiêu:** cả năm. **Liên kết:** ← câu hỏi tự kiểm tra; → tài liệu.
- **Quyết định:** sửa `E06` của dàn ý. Vòng 2: nguồn bài tập lên tiêu đề cột (Codex mạch 5, 3.7); số hiệu và hai liên kết giữ nguyên.

#### `L05-5-07` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`. Mã dàn ý E07.
- **Mặt trang:**
  - `ul`:
    - "Sutton và Barto (2018), *Reinforcement Learning: An Introduction*, ấn bản 2, §5.1, §6.1–6.3, §16.1, §16.6."
    - "Szepesvári (2010), *Algorithms for Reinforcement Learning*, §3.1."
    - "Silver và cộng sự (2016, 2017), *Nature* 529 và 550: AlphaGo, AlphaGo Zero."
    - "Tesauro (1995), *Communications of the ACM* 38(3): TD-Gammon."
  - "Klein và Abbeel, CS188: ví dụ xe đua."
  - "Bài tiếp theo" (liên kết tới deck kế tiếp, không ghi số hay tên bài, `luat-co-dinh.md`)
- **Số đếm:** đo 54; trần 80 (trang tài liệu). Tên đầy đủ của các bài báo ở ghi chú bài giảng.
- **Ghi chú diễn giả:** Sutton và Barto (2018) là giáo trình chính: §5.1 cho Monte Carlo lần ghé đầu, §6.1–6.3 cho TD(0) và cập nhật theo lô, §16.1 cho TD-Gammon, §16.6 cho AlphaGo. Szepesvári (2010, §3.1) cho phát biểu hội tụ và so sánh tốc độ. Hai bài của Silver và cộng sự là nguồn của mạng giá trị AlphaGo và AlphaGo Zero. Ví dụ xe đua theo Klein và Abbeel, CS188. Dòng cuối là liên kết tới deck kế tiếp. (≈ 105 âm tiết)
- **Lý do:** NT15 (trang cuối "Tài liệu tham khảo", một dòng liên kết bài kế). Không ghi tên hay số bài kế tiếp trên mặt trang (`luat-co-dinh.md`). **Mục tiêu:** khung. **Liên kết:** ← bài tập về nhà.
- **Quyết định:** sửa `E07` của dàn ý.

**Thời lượng mạch 5:** 13 phút (tiêu đề 0,5; sơ đồ 2,5; hai bảng 4; vấn đề trung tâm 2; câu hỏi tự kiểm tra 2,5; bài tập về nhà 1; tài liệu 0,5).

## 4. Mật độ

Đếm bằng `scratchpad/lec05/dem_mat_do.py` trên mục "Mặt trang" của storyboard này, theo cách đếm của `deck_lint.py` (mục đầu tệp). Mỗi ô ghi `số đếm/trần`. Trần theo chốt của điều phối viên vòng 1 và vòng 2 (NT-RL-20, NT-RL-15(b)):

| Loại trang | Trần |
|---|---:|
| trang chữ, trang có hình | 40 |
| mục tiêu, nội dung, so sánh, tổng kết, tài liệu, vấn đề trung tâm | 80 |
| "Bài tập" không có lời giải (`L05-2-20`, `L05-3-16`, `L05-4-13`) | 80, nhắm ≤ 60 |
| "Bài tập" có lời giải trên mặt trang (`L05-4-14`, `L05-4-15`) | 40 |
| "Hội tụ: …", "Tính đúng: …", "Ý tưởng chứng minh: …" không hình (`L05-2-05`, `L05-2-14`, `L05-3-13`, `L05-4-11`); trang hội tụ có hình (`L05-2-16`) giữ 40 | 50 |
| trung vị của deck | 35 |

Số đo này là trường "Số đếm: đo …" của mục 3; người viết deck đo lại bằng `deck_lint.py`.

| Mạch | Số đếm/trần |
|---|---|
| 1 | `1-01` bìa; `1-02` 35/40; `1-03` 61/80; `1-04` 22/80; `1-05` 35/40; `1-06` 34/40; `1-07` 34/40; `1-08` 38/40; `1-09` 34/40; `1-10` 30/80 |
| 2 | `2-00` tiêu đề; `2-01` 35/40; `2-02` 39/40; `2-03` 62/80; `2-04` 34/40; `2-05` 50/50; `2-06` 34/40; `2-07` 38/40; `2-08` 34/40; `2-09` 35/40; `2-10` 39/40; `2-11` 31/40; `2-12` 32/40; `2-13` 40/40; `2-14` 50/50; `2-15` 30/40; `2-16` 39/40; `2-17` 34/40; `2-18` 34/40; `2-19` 39/40; `2-20` 35/80 |
| 3 | `3-00` tiêu đề; `3-01` 28/40; `3-02` 29/40; `3-03` 40/40; `3-04` 39/40; `3-05` 35/40; `3-06` 39/40; `3-07` 39/40; `3-08` 28/40; `3-09` 40/40; `3-10` 40/40; `3-11` 31/40; `3-12` 38/40; `3-13` 48/50; `3-14` 79/80; `3-15` 37/40; `3-16` 75/80 |
| 4 | `4-00` tiêu đề; `4-01` 34/40; `4-02` 33/40; `4-03` 35/40; `4-04` 33/40; `4-05` 30/40; `4-06` 40/40; `4-07` 35/40; `4-08` 37/40; `4-09` 73/80; `4-10` 29/40; `4-11` 48/50; `4-12` 40/40; `4-13` 40/80; `4-14` 34/40; `4-15` 35/40 |
| 5 | `5-00` tiêu đề; `5-01` 24/80; `5-02` 76/80; `5-03` 77/80; `5-04` 80/80; `5-05` 40/80; `5-06` 31/80; `5-07` 54/80 |

- Vòng 3 (2026-12-30): đo lại sau khuôn "đường tính và mắt xích"; vẫn 72 trang, 67 trang được đếm, trung vị $35$ (35 trang ≤ 35), không trang nào vượt trần. Bảng trên là số vòng 3.
- Vòng 2 (2026-12-30): 67 trang được đếm (bìa và bốn trang tiêu đề mạch không đếm); trung vị $35$, bằng trần 35 (34 trang ≤ 35); không trang nào vượt trần của bảng trên. Để giữ trung vị, mười bảy trang ở mức 35–38 được rút chữ (bỏ từ lặp, chuyển một vế sang ghi chú diễn giả); không bỏ ý đã chấp nhận ở vòng 2.
- `deck_lint.py` chưa biết trần 50: nó sẽ báo `L05-2-05` (50), `L05-2-14` (50), `L05-3-13` (48), `L05-4-11` (48) vượt 40 (số đo vòng 3, giữ ở vòng cuối). Bốn trang này trong trần của chốt vòng 1; ghi ngoại lệ vào `review-log.md` khi chạy máy kiểm. `L05-2-16` (trang hội tụ có hình H11) giữ trần 40, đo 39; bộ đếm ghi trần 50 cho nó vì tiêu đề "Hội tụ: …".
- `LINE20` ở hộp "Câu hỏi:" của `L05-1-10` và `L05-5-04` là báo nhầm của bộ đếm: hộp có hai đoạn, bộ đếm cộng chung. Bốn dòng quá 20 của bản đầu vòng 2 (`L05-2-07`, `L05-3-13`, `L05-4-02`, `L05-4-10`) đã rút hay tách.
- Số đếm chưa cộng nhãn hình: các hình H7–H26 dùng nhãn ≤ 5 âm tiết, nên `deck_lint.py` không cộng; nhãn dài hơn sẽ làm tăng số đếm của trang có hình.
- Trang sát trần ($\ge39$ trên trần 40): `L05-2-02`, `L05-2-10`, `L05-2-13`, `L05-2-19`, `L05-3-03`, `L05-3-04`, `L05-3-06`, `L05-3-07`, `L05-3-09`, `L05-3-10`, `L05-4-06`, `L05-4-12`. Người viết deck không thêm chữ vào các trang này, và không thêm chữ vào trang ở mức 35 (trung vị); câu cần thêm đi vào ghi chú diễn giả.
- Mỗi trang: ≤ 4 mục danh sách, ≤ 2 công thức hiển thị, ≤ 1 hộp, không "Bước k", không mã trang (NT-RL-20).

## 5. Hình theo trang

Hình có sẵn trong `img/lec-05/` có viewBox rộng 1100, trừ `racing-hidden-deck.svg` rộng 800. Bề rộng hiển thị ≥ 760 px để chữ trên hình không nhỏ hơn cỡ chữ tối thiểu; `racing-hidden-deck.svg` 600 px vì viewBox hẹp hơn; `constant-step-weights-deck.svg` vẽ với viewBox hẹp cho bề rộng 560 px; H18, H22, H24 vẽ với viewBox 900 cho bề rộng 640 px. Cột "Trạng thái": `có`, `đã vẽ` là tệp đã có; `mới`, `sửa nhãn`, `thêm lớp`, `tách lớp` là việc của vòng 2 ở mục "Hình cần vẽ".

| Trang | Hình | Rộng | Trạng thái |
|---|---|---:|---|
| `L05-1-04` | `anchor-chain-open-deck.svg` | 820 | đã vẽ (H8) |
| `L05-1-06` | `racing-hidden-deck.svg` | 600 | có; sửa nhãn (H26) |
| `L05-1-08` | `count-model-deck.svg` | 820 | có |
| `L05-1-09` | `applications-pred-deck.svg` | 820 | có; sửa nhãn (H7) |
| `L05-2-01` | `returns-backward-deck.svg` | 820 | có |
| `L05-2-02` | `first-visit-pair-base.svg` | 820 | đã vẽ (bản deck) |
| `L05-2-04` | `visit-histories-deck.svg` | 760 | mới (H9) |
| `L05-2-06` | `mc-average-deck.svg` | 820 | đã vẽ lại (H1) |
| `L05-2-07` | `update-step-axis-deck.svg` | 760 | mới (H10) |
| `L05-2-09` | `mc-target-pair-base.svg` | 820 | đã vẽ (bản deck) |
| `L05-2-16` | `shared-tail-deck.svg` | 820 | mới (H11) |
| `L05-2-17` | `constant-step-weights-deck.svg` | 560 | đã vẽ (H2) |
| `L05-2-18` | `episode-length-deck.svg` | 820 | có |
| `L05-3-01` | `update-times-deck.svg` | 820 | có; thêm lớp (H12) |
| `L05-3-02` | `td-backup-base.svg` + `td-backup-l1.svg`…`-l4.svg` (`figure.trace-stack`) | 820 | đã vẽ (H13) |
| `L05-3-05` | `bootstrap-pair-deck.svg` | 820 | đã sửa nhãn (H4) |
| `L05-3-06` | `td-telescoping-deck.svg` | 820 | mới (H14) |
| `L05-3-10` | `td-cases-deck.svg` | 820 | mới (H15) |
| `L05-3-11` | `td-mean-direction-deck.svg` | 760 | đã vẽ (H3); sửa lớp (H16) |
| `L05-3-12` | `variance-split-deck.svg` | 760 | mới (H17), thay `variance-bars-deck.svg` |
| `L05-3-15` | `td-target-branches-deck.svg` | 640 | mới (H18) |
| `L05-4-01` | `order-two-tables-base.svg` | 820 | đã vẽ (H5); sửa nhãn (H19) |
| `L05-4-02` | `order-two-tables-base.svg` + `order-two-tables-l1.svg`…`-l6.svg` (`figure.trace-stack`) | 820 | đã vẽ (H5); tách lớp (H20) |
| `L05-4-05` | `batch-samples-deck.svg` + `batch-samples-td.svg` (`figure.trace-stack`) | 760 | đã vẽ (H6) |
| `L05-4-06` | `batch-samples-deck.svg` + `batch-samples-mc.svg` (`figure.trace-stack`) | 760 | đã vẽ (H6); sửa lớp (H21) |
| `L05-4-07` | `mc-batch-contract-deck.svg` | 640 | mới (H22) |
| `L05-4-08` | `count-model-deck.svg` (dùng lại) | 560 | có |
| `L05-4-10` | `ab-batch-deck.svg` | 820 | đã vẽ (H23); thêm nhãn (H27, vòng 3) |
| `L05-4-12` | `batch-oscillation-deck.svg` | 640 | mới (H24) |
| `L05-5-01` | `anchor-chain-summary-base.svg` + `-l1`, `-l2`, `-l3` (`figure.trace-stack`) | 820 | có; sửa nhãn (H25) |

- Mỗi mạch nội dung có ít nhất một hình (NT29): mạch 2 chín hình, mạch 3 tám, mạch 4 tám.
- Không dùng: `visits-timeline-deck.svg` (vòng 2: trang định nghĩa gộp với hình hai khung), `variance-bars-deck.svg` (thay bằng H17), `order-two-tables-deck.svg` (tệp của ghi chú), `anchor-chain-l2.svg`, `-l3.svg`, `-l4.svg` (trang tiêu đề mạch không có bản thu nhỏ, NT-RL-18), `anchor-chain-summary.svg` (bản gộp, thay bằng nền và ba lớp), và các tệp không có hậu tố `-deck` (hình của ghi chú).
- `count-model-deck.svg` ở `L05-4-08` hiển thị 560 px: cần kiểm cỡ chữ; nếu dưới cỡ tối thiểu, người vẽ hình làm bản thu gọn hai hàng (Mát, Nóng) cùng số.
- Mọi `img` có `alt` đọc được nội dung hình, lấy từ chú thích hình của ghi chú hoặc từ mô tả ở mục "Hình cần vẽ"; hình là SVG (VP10).

## 6. Số trang và thời lượng

| Mạch | Trang | Phút | Ghi chú |
|---|---:|---:|---|
| 1. Mở đầu | 10 | 12 | bìa, tiên quyết, mục tiêu, nội dung, bài toán, ba trang ví dụ, ứng dụng, vấn đề trung tâm |
| 2. Dự đoán bằng Monte Carlo lần ghé đầu tiên | 21 | 34 | vòng đủ: tính chất 5, ý tưởng và quy tắc 4, thuật toán 1, chạy tay 2, cài đặt 1, đánh giá 5, câu hỏi, bài tập |
| 3. Sai phân thời gian TD(0) | 17 | 34 | giới hạn, ý tưởng, định nghĩa 3, quan hệ 1, thuật toán, chạy tay 2, cài đặt, đánh giá 4, câu hỏi, bài tập |
| 4. Cập nhật theo lô | 16 | 27 | giới hạn, ý tưởng, định nghĩa, thuật toán, chạy tay 2, đánh giá 5, câu hỏi, bài tập tổng hợp 3 |
| 5. Tổng kết | 8 | 13 | tiêu đề, sơ đồ, hai bảng, vấn đề trung tâm, câu hỏi tự kiểm tra, bài tập về nhà, tài liệu |
| **Tổng** | **72** | **120** | ≤ 72 trang, ≤ 8 mạch (NT-RL-15(a)); 30 phút còn lại cho bài tập và notebook |

Cộng phút theo dòng "Thời lượng mạch k" của mục 3: $12+34+34+27+13=120$.

## 7. Lệch so với dàn ý

Đồng bộ với deck 2026-12-30: thứ tự mục trang ở §3 theo deck đã commit `122b273` (mạch 2: `L05-2-09` trước `L05-2-08`, rồi `L05-2-14`, `L05-2-16`, `L05-2-15`; mạch 3: `L05-3-06` sau `L05-3-10`, `L05-3-15` sau `L05-3-12`; mạch 5: `L05-5-03` trước `L05-5-02`); nội dung trang không đổi.

1. **Vấn đề trung tâm cuối mạch 1** (`L05-1-10`, dàn ý `A05` ở vị trí 5): `order_check.py` đòi bài toán → ví dụ → ứng dụng trước mọi tính chất, và câu hỏi trung tâm đọc rõ hơn sau khi hai lượt và mốc đếm đã cho thấy vấn đề. Bài toán `L05-1-05` đứng trước ví dụ xe đua `L05-1-06` (dàn ý: `A06` trước `A07`).
2. **Bỏ trang "Khung chung"** (`A09`): khung nằm ở "Nhắc lại:", "Ký hiệu:", "Giả thiết:" của `L05-1-02`, "Đầu vào:" của `L05-1-05` và quy tắc cập nhật chung `L05-2-07`; một trang khung riêng lặp lại các chỗ đó và vượt 72 trang.
3. **Mục tiêu dòng 1 và 5** đổi "Tính" thành "Chứng minh", "Giải thích" (NT-RL-13 cấm viết mục tiêu thành phép tính); nghĩa giữ theo mục tiêu 1 và 5 của ghi chú.
4. **Tách trang vì mật độ và khung khái niệm:** `L05-2-03` (hai quy tắc, từ `B02`), `L05-3-04` (định nghĩa bootstrap, từ `C04`), `L05-4-02`, `L05-4-03` (ý tưởng và công thức trung tâm, từ `D01`), `L05-4-10` (A, B, từ `D06`).
5. **Ý tưởng chứng minh Mệnh đề 05.4 có trang riêng** `L05-2-05` (TB28), tách từ `B04`.
6. **Bước học:** phi ví dụ $\alpha=2$ (đưa $V(\mathrm M)$ tới $\tfrac72$, theo ghi chú) thay $\alpha_n=1/n^2$ của bảng khái niệm dàn ý; trọng số của bước hằng (Mệnh đề 05.8) chuyển sang trang mới `L05-2-17` (vòng 2: trang mọi lần ghé `L05-2-16` tách riêng), nơi câu hỏi `L05-2-19` dựa vào.
7. **Chạy tay tách:** Monte Carlo theo lượt `L05-2-11`, `L05-2-12` (`B10`); TD(0) theo lượt `L05-3-08`, `L05-3-09` (`C07` chỉ có lượt 1; lượt 2 có tự chuyển, trường hợp riêng của cài đặt); cập nhật theo lô theo mục tiêu `L05-4-05`, `L05-4-06` (`D03`); lời giải bài tổng hợp `L05-4-14`, `L05-4-15` (`D10`).
8. **Câu hỏi:** mạch 2 và mạch 3 dùng câu hỏi của mục 1.9 thay câu hỏi của dàn ý (`B14` hỏi lại mẫu đã in ở `L05-2-03`; `C13` hỏi lại $V(\mathrm N)=\tfrac34$ đã in ở dòng thay số `L05-3-03`; NT33). Mạch 1 có câu hỏi một kết quả ở `L05-1-07`, lời giải ở trang kế. Mạch 4 giữ `D08`.
9. **Trang "Bài tập" của mạch 2 và 3:** Bài tập 05.9(d) thay 05.1, Bài tập 05.14(a) thay 05.3. Lý do: 05.1 và 05.3 nằm ở mục "Bài tập củng cố" của ghi chú, không ở `exercises.md` (NT-RL-14 bước 10 đòi bài của `exercises.md`); 05.3 có kết quả in ở `L05-4-01`; điều phối viên 2026-12-30 đề xuất 05.9(d), 05.12(c), 05.14(a) sau khi bài tập chốt (commit `db89d39`). 05.12(c) không dùng: nó cần câu (a), (b) chứng minh trước.
10. **Sơ đồ neo đủ bốn khối** rời trang tiêu đề mạch 5 (`E00`) sang `L05-5-01`, vì NT-RL-18 chỉ cho `h2` và `p.strand-keys` trên trang tiêu đề mạch.
11. **Số trang 72** thay 59 của dàn ý: mười ba trang thêm do các mục 4, 5, 7 và trang `L05-2-16`, `L05-5-01`, bỏ `A09`, gộp `E01` với `E03`.
12. **Bảng tổng kết "Ba phương pháp"** (`L05-5-03`): vòng 2 trả lại cột "Quy tắc cập nhật", trỏ tới hai dòng quy tắc (1) sửa một sai lệch, (2) cộng sai lệch rồi ghi một lần; cột "Dữ liệu dùng" và "Điều kiện dừng" gộp một cột để có chỗ cho cột "Bảo đảm" (Codex mạch 5, 3.4).
13. **Mạch 3 dài hơn vòng rút gọn** (bốn trang đánh giá `L05-3-11`–`L05-3-14`): mục tiêu học tập 3 và 4 của ghi chú cần độ chệch, phương sai và định lý hội tụ của TD(0); dàn ý đã có `C09`–`C12`.
14. **Trần 50 thay rủi ro 14 của dàn ý** (điều phối viên vòng 1): mọi trang "Hội tụ: …", "Tính đúng: …", "Ý tưởng chứng minh: …" không hình có trần 50 theo NT-RL-15(b); ở Bài 05 là `L05-2-05`, `L05-2-14`, `L05-3-13`, `L05-4-11`. Rủi ro 14 của dàn ý giữ các trang này ở 40.
15. **Mạch 4 theo vòng rút gọn đủ bước, mạch 5 gộp bảng** (vòng 1): trang ý tưởng `L05-4-02` thêm (tách từ `D01`), hình thứ tự tách nền và lớp; chạy tay tách theo mục tiêu (mục 7, điểm 7); bảng "kết quả chính" (`E01`) và "điều kiện hội tụ" (`E03`) gộp thành `L05-5-02`, vì năm trong bảy hàng trùng kết quả.
16. **Mạch 2 gộp một trang, tách một trang** (vòng 2, chốt 1 của điều phối viên): trang định nghĩa lần ghé (`B02`) và trang ví dụ, phi ví dụ (`B03`) gộp thành `L05-2-02` trên hình hai khung; trang được giải phóng tách v1 `L05-2-17` thành `L05-2-16` (hội tụ của mọi lần ghé, `B12`) và `L05-2-17` (bước học hằng, `B07`). Số trang mạch 2 giữ 21.
17. **Bảng kết quả của tổng kết bỏ hai hàng theo lô** (vòng 2): hai miền bước học và hai nghiệm theo lô nằm ở bảng phương pháp `L05-5-03` (cột "Bảo đảm", "Giới hạn") và ghi chú diễn giả, để `L05-5-02` có hàng phương sai của mục tiêu TD mà vẫn dưới trần 80.

### Xử lý vòng 1

Nguồn: phân loại của điều phối viên (`xu-ly-sb-v1.md`, mục đánh số 1–13 và "Bác bỏ"), cổng NT (`ra-sb/cong-nt.md`), nhận xét chấm toàn bài vòng 1 (`nhan-xet-codex-storyboard-toan-bai-2026-12-30-vong1.md`, mục theo số của báo cáo). Mã trang cũ của bản v1 ghi trong ngoặc "v1" khi khác mã mới. Vòng 2: mã trang mạch 2 trong bảng này đã đổi theo đánh số vòng 2 (v1 `L05-2-02` và `L05-2-03` gộp thành `L05-2-02`; v1 `L05-2-04`…`L05-2-16` lùi một số; v1 `L05-2-17` tách thành `L05-2-16`, `L05-2-17`).

| mục | trang | đã làm / lý do |
|---|---|---|
| ĐPV 1; cổng NT nghiêm trọng | `L05-3-14` | Ô độ chệch của TD(0) ghi "$0$ khi $V=v_\pi$", chỉ điều kiện đủ (Mệnh đề 05.20(d)). Hàng bước hằng: Monte Carlo "kỳ vọng về $v_\pi$", TD(0) "trực tuyến: kỳ vọng lệch" (Nhận xét 05.24); trường hợp cộng dồn tới cuối lượt ở ghi chú diễn giả. |
| ĐPV 2; cổng NT nghiêm trọng | `L05-3-03`, `L05-3-06`; mục 9 | Thêm hàng "sai số TD" (tầng gọn) vào mục 9. Phi ví dụ lên mặt trang `L05-3-06`: "$G_0-V(\mathrm M)=\tfrac34$ là sai số Monte Carlo; sai số TD $\delta_0=-\tfrac32$ chỉ nhìn một bước." |
| ĐPV 3; Codex 5.1 | `L05-2-14` | Dòng "Giả thiết:" có lượt độc lập, kết thúc hầu chắc chắn, ghé $s$ với xác suất dương; "với $n$ mẫu" và "$V^{(M)}$: sau $M$ lượt" tách số mẫu với số lượt. |
| ĐPV 3; Codex 5.1 | `L05-2-16`, `L05-2-19` | `L05-2-16`: "hội tụ hầu chắc chắn nếu số lần ghé có kỳ vọng hữu hạn" (Định lý 05.13); "mẫu trong một lượt chung phần đuôi". `L05-2-19`: "C có thể chệch"; ghi chú diễn giả dẫn Nhận xét 05.14. |
| ĐPV 3; Codex 5.1 | `L05-3-13` | Dòng "Nhắc lại:" $T_\pi$ co, điểm bất động duy nhất $v_\pi$; dòng "Giả thiết:" dữ liệu theo $\pi$, mọi trạng thái cập nhật vô hạn lần, Robbins–Monro. |
| ĐPV 3; Codex 5.1 | `L05-4-07`, `L05-4-11` (v1 `L05-4-05`, `L05-4-09`) | Hai miền bước học: Monte Carlo $0<\alpha n(s)<2$ trong công thức `L05-4-07`; bảng hai hàng ở `L05-4-11`, TD $0<\alpha n(s)\le1$ với $\gamma<1$. |
| ĐPV 3; Codex 5.1 | `L05-4-10` (v1 `L05-4-08`) | "Hai trạng thái A, B, $\gamma=1$; mỗi lượt dài nhiều nhất hai bước." Kết luận có điều kiện "Nếu A luôn sang B và quá trình là Markov …". |
| ĐPV 3; Codex 5.1 | `L05-1-02`, `L05-1-05` | Giả thiết chung ở `L05-1-02` ("MDP hữu hạn, tác tử thấy trạng thái, phần thưởng bị chặn, $\gamma\in[0,1)$"); `L05-1-05` nêu đầu vào "hữu hạn lượt theo $\pi$ cố định; không có $p$". |
| ĐPV 4; Codex 7.2 | `L05-2-06` | Câu nối "Mỗi lượt có ghé Mát góp một mẫu; các lượt độc lập cho các mẫu độc lập."; hình `mc-average-deck.svg` vẽ lại hai hàng (H1). |
| ĐPV 4; Codex 7.2 | `L05-3-11` | Đẳng thức $\mathbb E[\delta_t\mid S_t=s]=(T_\pi V)(s)-V(s)$ lên mặt trang; hình mới `td-mean-direction-deck.svg` (H3); câu "cập nhật trung bình hướng về $\tfrac32$, cao hơn $v_\pi(\mathrm M)$ một lượng $\tfrac3{34}$". |
| ĐPV 4; Codex 7.2, 3.4 | `L05-4-04`, `L05-4-05`, `L05-4-06` | "Đầu vào:" nói loại mẫu của mỗi mục tiêu; hai trang chạy tay, mỗi trang một lớp hình gom mẫu (H6). |
| ĐPV 5 | `L05-3-06` | Tiêu đề và mệnh đề nêu "khi bảng cố định"; trang giữ chỗ cũ, vì đẳng thức là lý do của mục tiêu TD và câu hỏi `L05-3-16` dùng nó. |
| ĐPV 5; cổng NT; Codex 3.4 | `L05-4-01`, `L05-4-02` | Hình thứ tự tách nền (hai hàng TD(0)) và lớp theo lô (H5); lớp chỉ hiện ở trang ý tưởng. Ghi chú diễn giả `L05-4-01` bỏ "chúng ta" và "Hàng 3 của hình". |
| ĐPV 6; NT-RL-20 | toàn deck | Phi ví dụ viết thành câu đủ, không nhãn "Phi ví dụ:" (`L05-2-02`, `L05-2-08`, `L05-2-09`, `L05-3-05`, `L05-3-06`, `L05-4-02`, `L05-4-09`). |
| ĐPV 6; cổng NT; Codex 5.2 | `L05-4-02` | Trang ý tưởng mới: câu "Tương tự TD(0), nhưng bảng chỉ được ghi sau khi đã cộng mọi mẫu."; phi ví dụ TD(0) trực tuyến đọc $V(\mathrm N)=\tfrac34$ vừa ghi, cạnh lớp theo lô. |
| ĐPV 6 | `L05-2-07`, `L05-2-08` | Miền $\alpha\in(0,1]$ ở chú giải `L05-2-07`, trước phi ví dụ $\alpha=2$ của `L05-2-08`. |
| ĐPV 6 | `L05-2-14` | "Chỉ giữ mẫu đầu thì không chệch nhưng không hội tụ." (Định nghĩa 05.11 của ghi chú). |
| ĐPV 6; Codex 5.2 | `L05-4-08`, `L05-4-09` (v1 `L05-4-06`, `L05-4-07`) | Tên "ước lượng tương đương chắc chắn (certainty-equivalence estimate)" lên mặt trang lần đầu ở `L05-4-08`; phi ví dụ ở `L05-4-09`: nghiệm Monte Carlo không thỏa phương trình của mô hình đếm, thế vào được $-\tfrac9{64}\ne\tfrac58$. Mã trang ĐPV ghi theo v1. |
| ĐPV 7; cổng NT | `L05-2-08`, `L05-1-08`, `L05-4-08` | $g_n(s)$, $V_n(s)$ định nghĩa ở câu nối `L05-2-08`; $\hat p$, $\hat r$ có chú giải ở `L05-1-08` và nhắc lại ở `L05-4-08`; mục 1.7 bỏ hàng `L05-2-08` khỏi danh sách công thức trung tâm. |
| ĐPV 7; cổng NT | `L05-1-06` | Vector đầu viết $\bigl(v_\pi(\mathrm M);v_\pi(\mathrm N)\bigr)$, nên thứ tự (Mát; Nóng) đọc được trên mặt trang. |
| ĐPV 7; cổng NT nhẹ | `L05-2-10` | Tiêu đề "Thuật toán Monte Carlo lần ghé đầu tiên (MC-LẦN-GHÉ-ĐẦU)". $M$ (số lượt) nghiêng, $\mathrm M$ (Mát) đứng: ghi ở ghi chú diễn giả. |
| ĐPV 7; cổng NT | `L05-2-04`, `L05-2-14`, `L05-3-06`, `L05-3-16` | Số mệnh đề chỉ ở đầu khối ("**Mệnh đề 05.4.**", "**Mệnh đề 05.17.**"); `L05-2-14` dùng "tính Markov", không dẫn số; `L05-3-16` dẫn 05.17 sau khi khối đã lên ở `L05-3-06`. |
| ĐPV 7 | `L05-2-04`, `L05-2-08`, `L05-4-03`, `L05-4-05` | Mỗi trang ≤ 4 ký hiệu nội dòng ở phần chữ; ký hiệu thừa sang công thức hiển thị hoặc chú giải. |
| ĐPV 8; cổng NT | `L05-1-03`; mục 1.3 | Dòng 1: "Chứng minh lợi tức sau lần ghé có kỳ vọng $v_\pi$." (11 âm tiết; "Giải thích vì sao …" dài 13). |
| ĐPV 9 | `L05-2-00`, `L05-3-00` | Khóa "… căn bậc hai số mẫu"; khóa "khi bảng cố định, sai số Monte Carlo bằng tổng chiết khấu của các sai số TD". |
| ĐPV 10; cổng NT | `L05-2-13`, `L05-2-16`, `L05-3-10`, `L05-4-12`, `L05-5-02` (v1 `L05-4-10`, `L05-5-04`) | Câu cụt "nhãn: cụm" thành câu có chủ thể; phương án câu hỏi mạch 4 nêu đối tượng và mốc ("quanh nghiệm", "về trung bình mẫu"); ô "mô hình đếm; trung bình mẫu" thay bằng hai hàng có phương trình và "trung bình mẫu". |
| ĐPV 10; cổng NT | `L05-1-09` | Hai câu nêu tên hệ thống: AlphaGo (mạng giá trị, chính sách cố định), TD-Gammon (đổi chính sách khi học). |
| ĐPV 10; cổng NT | `L05-2-02`, `L05-1-10`, `L05-5-04` | Câu đủ: "Lần ghé đầu tiên (first visit) $t_1$ là lần ghé sớm nhất trong lượt."; "Tác tử không biết hàm động lực, …". |
| ĐPV 10; cổng NT | `L05-4-06` (v1 `L05-4-04`) | Câu kết không xếp hạng: "Sau hai lượt quét, Mát là $0{,}92$ với TD và $0{,}27$ với Monte Carlo."; hai giới hạn $-0{,}77$ và $0{,}625$ ở ghi chú diễn giả. |
| ĐPV 10; cổng NT | `L05-4-09` (v1 `L05-4-07`) | Câu nối "Cùng hai lượt, ba nghiệm theo lô khác nhau:". |
| ĐPV 10; cổng NT | `L05-3-16`; mục 1.3 | 05.14(a) xếp vào mục tiêu 4, như `exercises.md`. |
| ĐPV 10; cổng NT | `L05-1-04` | Giữ danh sách và hình; nếu trình duyệt cho thấy tràn, đặt hai cột (người viết deck kiểm). |
| ĐPV 10; cổng NT | `L05-2-14`, `L05-3-11` | Các đẳng thức viết bằng `aligned`, mỗi đẳng thức một dòng. |
| ĐPV 10; cổng NT | ghi chú diễn giả `L05-3-13` | Rút về khoảng 150 âm tiết. |
| ĐPV 11 | mục 3, 6 | Phút theo mạch $12+34+34+27+13=120$. |
| ĐPV 12 | `L05-2-06`, `L05-3-05`, `L05-4-11` | Có trong ghi chú §1.3 và bài thực hành: AlphaGo ở ghi chú diễn giả `L05-2-06`; nhãn "như TD-Gammon" ở hình `L05-3-05` (H4); Lunar Lander $598$ lượt quét ở ghi chú diễn giả `L05-4-11` (trang đã 37/50). |
| ĐPV 13 | `L05-5-02` (v1 `L05-5-02`, `L05-5-04`) | Gộp: năm trong bảy hàng của hai bảng trùng kết quả. Mạch 5 còn 8 trang. |
| Codex 3.3 | `L05-4-01` | Câu "Mỗi cập nhật đọc bảng mà các mẫu trước đã sửa." nêu nguyên nhân của độ lệch $1{,}36$. |
| Codex 3.4 | `L05-4-08` (v1 `L05-4-06`) | Gia số tại Mát viết từ dữ liệu (dòng hai của công thức cho $\hat r(\mathrm M)=\tfrac74$, tần suất $\tfrac14$, $\tfrac34$); hệ số co sang `L05-4-11`. |
| Codex 3.4 | `L05-4-12`, `L05-4-15` (v1 `L05-4-10`, `L05-4-13`) | Lời giải câu hỏi có $V_{50}\approx(-188{,}4;75{,}0)$; dòng cuối lời giải bài tổng hợp nêu tần suất lệch ở cả hai trạng thái. |
| Codex 3.5 | `L05-5-01`, `L05-5-03`, `L05-5-04`, `L05-5-05` | Câu nối sơ đồ nói điểm chung và hai trục khác nhau; ô mục tiêu theo lô thêm "cộng dồn"; ba câu trả lời có điều kiện; câu tự kiểm tra 3 thay bằng câu ôn 1 cuối chương (lượt bị cắt). |
| Codex 6.3 | `L05-4-04`, `L05-4-07` | Ký hiệu nội dòng ở phần chữ giảm: tham số thủ tục về chữ ký; điều kiện bước học vào công thức hiển thị. |
| Codex 6.2 | `L05-4-09` | Dòng "nghiệm TD tin tần suất $\tfrac34$" sang ghi chú diễn giả. |
| bác bỏ: Codex 6.2 | 16 trang | Trần 30/60 của bảng luật cũ; trần hiện hành ở mục 4 (điều phối viên). Các trang Codex nêu cách rút cụ thể vẫn được rút khi đi cùng NT30. |
| bác bỏ: Codex 4.10, 8 | mạch 4 | Không thêm trang bài tập không lời giải: 05.5 chỉ ở `L05-5-06`; NT-RL-14 chỉ đòi bài tổng hợp có lời giải ở mạch nội dung cuối (điều phối viên). |
| bác bỏ: nhãn mạch | `L05-1-04` | Giữ nhãn "mạch 1–5" của `anchor-chain-deck.svg`: nhãn khớp danh sách đánh số của trang "Nội dung" (cổng NT, điều phối viên). |
| bác bỏ: nguồn cạnh hình | `L05-1-09` | Nguồn của ứng dụng ở ghi chú diễn giả, không đặt dưới hình (CLAUDE.md của học phần: nguồn ở ghi chú hoặc trang tài liệu). |
| bác bỏ: dời hàng bước hằng | `L05-3-14` | Hàng bước hằng giữ trong bảng so sánh, sửa nội dung theo Nhận xét 05.24 (ĐPV 1); bảng `L05-5-02` có hàng TD(0) bước hằng. |


### Xử lý vòng 2

Nguồn: phân loại và chốt của điều phối viên (`xu-ly-sb-v2.md`), sáu báo cáo chấm 2026-12-30: toàn bài vòng 2 (TB, `nhan-xet-codex-storyboard-toan-bai-2026-12-30-vong2.md`) và năm báo cáo mạch vòng 1 (M1–M5, `nhan-xet-codex-storyboard-mach{1,…,5}-2026-12-30-vong1.md`). Cột "mục" theo số của báo cáo. Báo cáo dùng mã trang bản v2; cột "trang" ghi mã mới (mạch 2: v2 `L05-2-03`…`L05-2-17` thành `L05-2-02`…`L05-2-16`, cộng trang mới `L05-2-17`). Lời kể mẫu trong báo cáo chỉ dùng để kiểm, không chép lên mặt trang (chốt 4).

| báo cáo | mục | trang | xử lý | đã làm hoặc lý do |
|---|---|---|---|---|
| TB | 8, ưu tiên 1.1; 4.2 | `L05-2-17`, H2 | chấp nhận | nhãn hình "khởi tạo, mẫu 1, mẫu 2" (1/4, 1/4, 1/2) theo tệp đã vẽ; dòng thay số cho $\tfrac3{16}$ |
| TB | 8, ưu tiên 1.2; M4 4.3 | `L05-4-03`, `L05-4-06`, H21 | chấp nhận (sửa sai) | mục tiêu Monte Carlo không đọc bảng; chú giải "(3) dự báo đầu lượt quét"; lớp hình có mũi tên "trừ dự báo" |
| TB | 6.1; 8, ưu tiên 1.3 | `L05-1-02`, `L05-2-14`, `L05-2-16`, `L05-3-13`, `L05-4-08`, `L05-4-11` | chấp nhận | "động lực không đổi"; "cùng phân phối"; "Thêm giả thiết"; "xác suất 1"; "khi mỗi trạng thái có mẫu"; "điều kiện đủ" |
| TB | 6.1 | `L05-2-13` | chấp nhận | mục một nói hệ quả của việc bỏ lượt bị cắt (Tình huống 05.2), tách khỏi bảo đảm không chệch của `L05-2-14` |
| TB | 6.1 | `L05-3-16`, `L05-4-10` | chấp nhận | hai trang ghi $\gamma=1$ và lượt hữu hạn; không dẫn bảo đảm co với $\gamma<1$ |
| TB | 8, ưu tiên 1.4; M5 3.4 | `L05-5-03` | chấp nhận | hai quy tắc (1) một sai lệch, (2) tổng sai lệch, ghi một lần; cột "Bảo đảm" trở lại |
| TB | 8, ưu tiên 2.5; M3 4.1 | `L05-3-02`, H13 | chấp nhận | bảng đầu $(0;0)$, $\alpha=\tfrac12$, trục số $0\to1$; hai số ½ mang nhãn $\gamma$ và $\alpha$ |
| TB | 8, ưu tiên 2.6 | `L05-2-14`, `L05-3-12`, `L05-3-13` | chấp nhận | một dòng lý do mỗi trang: luật mạnh số lớn; thanh tách phương sai; kỳ vọng cập nhật đi về $T_\pi V$ |
| TB | 8, ưu tiên 2.7; M4 4.7, 4.11 | `L05-4-07`, `L05-4-11` | chấp nhận | truy hồi một lượt quét, "còn 3/4"; dạng trộn có $n(s)$, hệ số co $\tfrac{13}{16}$ |
| TB | 8, ưu tiên 2.8; 3.2 | `L05-1-08`, `L05-4-08` | chấp nhận | hàng Mát của hệ đếm trên `L05-1-08`; `L05-4-08` dùng lại `count-model-deck.svg` |
| TB | 8, ưu tiên 2.9; 3.2 | `L05-4-10` | chấp nhận | câu kết có "thưởng 0", "Markov", "được kỳ vọng có sai số nhỏ hơn"; tách hai dòng ≤ 20 chữ |
| TB | 8, ưu tiên 3.10 | `L05-2-19`, `L05-3-15`, `L05-4-12` | chấp nhận | phạm vi câu hỏi (Mát, từ bảng 0, hai lượt) và dòng tính lời giải; cây nhánh H18, hình dao động H24 |
| TB | 8, ưu tiên 3.11; M5 3.3, 3.5 | `L05-5-02`–`L05-5-04` | chấp nhận | xem các dòng M5 |
| TB | 8, ưu tiên 3.12 | mục 1.4, 1.7, 1.8, 2 | chấp nhận | đồng bộ với mặt trang; mật độ đo lại (mục 4) |
| TB | 3.2 | `L05-3-13` | chấp nhận | câu dưới bảng `L05-3-14` nối $1/N(s)$ với Robbins–Monro và bước hằng với "có thể lệch" |
| TB | 7.2, 7.3 | `L05-2-03`, `L05-2-05`, `L05-2-10`, `L05-2-14` | chấp nhận | bớt ký hiệu nội dòng; $t_k$, $\sigma^2(s)$ gọi tên ở lần đầu |
| TB | 1.3; NT11 | `L05-1-10`, `L05-5-04` | bác bỏ một phần | thêm "cố định"; không thêm "trực tiếp": câu hỏi giữ lời ghi chú (NT11), và mô hình đếm cũng trả lời câu hỏi |
| M1 | 3.1 | `L05-1-02` | chấp nhận | "Nhắc lại:" tách lợi tức tính từ lượt với Bellman cần $p$; dòng hai hiện dần |
| M1 | 3.2 | `L05-1-03` | chấp nhận | mục tiêu 2 và 5 viết bằng từ đã có ("lần ghé đầu tiên", "quét lại dữ liệu cố định"), ≤ 12 âm tiết |
| M1 | 3.3 | `L05-1-04`, H8 | chấp nhận | nhãn hành động học và giới hạn trên sơ đồ neo |
| M1 | 3.4 | `L05-1-05` | đề xuất tác giả | phi ví dụ "chính sách luôn chọn chậm" không có trong ghi chú (NT3) |
| M1 | 3.5 | `L05-1-06`, H26 | chấp nhận | chính sách và giá trị đúng ("chỉ để so sánh") ở hai dòng riêng dưới hình; hình ghi xác suất chọn ½ dưới tên hành động, chậm nét liền, nhanh nét đứt, dấu hỏi giữ ở xác suất chuyển |
| M1 | 3.6 | `L05-1-07` | chấp nhận | câu hỏi "bắt đầu ở Mát", để tự chuyển Mát → Mát được đếm |
| M1 | 3.7 | `L05-1-08` | chấp nhận | $(\hat p,\hat r)$ dựng theo trạng thái; hàng Mát thay số hiện dần |
| M1 | 3.7 | `L05-1-08` | đề xuất tác giả | phi ví dụ "bỏ tự chuyển" không có trong ghi chú (NT3) |
| M1 | 3.8 | `L05-1-09`, H7 | chấp nhận | nhãn "mỗi ván một thế", "ô gộp, mất Markov"; câu nói hệ thống nào đánh giá chính sách cố định |
| M1 | 3.9 | `L05-1-10` | chấp nhận một phần | như dòng TB 1.3 |
| M2 | 4.1 | `L05-2-00`, `L05-2-01` | chấp nhận | khóa "tỉ lệ nghịch"; câu nối "ước lượng trực tiếp"; "Khi xe ở $s$ tại bước cố định $t$" |
| M2 | 4.2; ưu tiên cao 2 | `L05-2-02`, `L05-2-03` | chấp nhận | gộp định nghĩa với ví dụ, phi ví dụ trên hình hai khung (chốt 1); Nóng tách theo lượt |
| M2 | 4.3; ưu tiên cao 3 | `L05-2-04`, `L05-2-05`, H9 | chấp nhận | hình hai lịch sử cùng tới Mát; "Trực quan." cạnh hình; hàm chỉ báo có chú giải |
| M2 | 4.4; ưu tiên cao 3 | `L05-2-03`, `L05-2-16`, H11 | chấp nhận | câu "phần đuôi chung"; hình hai lợi tức chung phần thưởng cuối |
| M2 | 4.5, 4.6 | `L05-2-07`, `L05-2-08`, H10 | chấp nhận | trục số giá trị cũ, mục tiêu, sai lệch, giá trị mới; dòng biến đổi trung bình gia tăng |
| M2 | 4.7 | `L05-2-09` | chấp nhận | "tới hết lượt", "không đọc bảng" |
| M2 | 4.8 | `L05-2-10`–`L05-2-13` | chấp nhận | bỏ "hoặc α hằng"; câu hai chiều duyệt; cái gì xóa, cái gì giữ; bốn lỗi cài đặt |
| M2 | 4.9 | `L05-2-14` | chấp nhận | ba kết luận có nhãn (1)(2)(3) và một dòng lý do |
| M2 | 4.10; ưu tiên cao 2 | `L05-2-16`, `L05-2-17` | chấp nhận | tách mọi lần ghé khỏi bước hằng (chốt 1), mỗi trang một lựa chọn |
| M2 | 4.11 | `L05-2-15`, `L05-2-18` | chấp nhận | 389 lượt nối với khoảng 3 100 bước; câu kết nói độ lệch chuẩn của ước lượng |
| M2 | 4.11 | `L05-2-15` | đề xuất tác giả | biểu đồ cột độ lệch chuẩn theo số lượt: ghi chú không có các số này |
| M2 | 4.12 | `L05-2-19` | chấp nhận | câu hỏi tại Mát, từ bảng 0, sau mỗi lượt; lời giải A, dòng tính cho B |
| M2 | 4.13 | `L05-2-20` | chấp nhận | câu nối ghi $\gamma=\tfrac12$ |
| M3 | 4.2 | `L05-3-00`, `L05-3-01`, H12 | chấp nhận | khóa "có thể chệch", "điều kiện đủ"; "không cập nhật lần nào"; hàng TD và vạch cắt |
| M3 | 4.2 | `L05-3-00` | bác bỏ | khóa viết thành câu: NT-RL-18 cho khóa là cụm danh từ |
| M3 | 4.3 | `L05-3-06`, `L05-3-07`, H14 | chấp nhận | hình triệt tiêu trên bảng cố định; câu dẫn phân biệt bảng cố định với bảng ghi trực tuyến |
| M3 | 4.4 | `L05-3-11`, H16 | chấp nhận | xác suất ½ trên mục tiêu, mũi tên "sai số trung bình", ô phóng đại cho $\tfrac3{34}$, dòng thay số |
| M3 | 4.5 | `L05-3-12`, H17 | chấp nhận | thanh tách phương sai thay thanh đơn; "Bảo đảm này áp dụng cho mục tiêu lý tưởng." |
| M3 | 4.6 | `L05-3-13`, `L05-3-14` | chấp nhận | câu nối co về $v_\pi$; hàng bước hằng "trực tuyến có thể lệch" |
| M3 | 5.1 | `L05-3-04`, `L05-3-05` | chấp nhận | trường hợp $\gamma=0$; câu TD-Gammon chỉ nói cơ chế bootstrap |
| M3 | 5.2, 5.3 | `L05-3-08`–`L05-3-10`, H15 | chấp nhận | ô đọc viền, ô ghi nền; bảng sai số nhỏ; ba trường hợp thành hình ba hàng |
| M3 | 5.3 | `L05-3-14` | chấp nhận | hàng "Chi phí mỗi cập nhật", "Độ chệch mục tiêu", "Phương sai mục tiêu" có phạm vi |
| M3 | 5.4 | `L05-3-15`, H18 | chấp nhận | cây ba nhánh với bảng $(0;-20)$ trước khi chọn; lựa chọn 0,25 / 1,35 / 16,5; hai dòng tính |
| M3 | 5.5 | `L05-3-16` | chấp nhận | điểm kết thúc, phần thưởng từng chặng, hai cột đổi tên, bảng giữ cố định |
| M4 | 4.1 | `L05-4-00`, `L05-4-01` | chấp nhận | khóa "điều kiện đủ" (chốt 2); câu nối nói nhu cầu dùng lại tập lượt nhỏ |
| M4 | 4.2 | `L05-4-01`, `L05-4-02`, H19, H20 | chấp nhận | nền `order-two-tables-base.svg`; tên ô, khung bước học, ngoặc 1,36; lớp theo lô tách bốn bước |
| M4 | 4.4 | `L05-4-04` | chấp nhận | tô dòng đặt lại Δ, dòng cộng dồn, dòng ghi đồng thời |
| M4 | 4.5 | `L05-4-05`, `L05-4-06` | chấp nhận | hai dòng sai lệch $-\tfrac1{16}$, $\tfrac9{16}$; câu nối nhắc bảng đầu và bước học |
| M4 | 4.6 | `L05-4-06` | đề xuất tác giả | hình đường đi của Mát qua các lượt quét 5, 10: ghi chú không có các giá trị đó |
| M4 | 4.8 | `L05-4-08` | chấp nhận | "Khi mỗi trạng thái có mẫu"; định nghĩa "coi mô hình đếm là đúng" |
| M4 | 4.9 | `L05-4-09` | chấp nhận | hàng $v_\pi$, cột "Sai số tuyệt đối", câu nguyên nhân 3/4 so với 1/4; phép thế $-\tfrac9{64}$ |
| M4 | 4.9, 4.11 | `L05-4-09`, `L05-4-11` | bác bỏ | câu Lunar Lander trên mặt trang: vượt trần; giữ ở ghi chú diễn giả |
| M4 | 4.10 | `L05-4-10`, H23 | chấp nhận | tiêu đề không còn "trường hợp ngược lại"; câu kết có điều kiện |
| M4 | 4.12 | `L05-4-12`, H24 | chấp nhận một phần | hình dao động với 0; 3,5; −6,25; −188,4 (Nhận xét 05.28) |
| M4 | 4.12 | `L05-4-12` | đề xuất tác giả | năm điểm đủ (lượt quét 3–5: 5,28; −7,30; 6,27): ghi chú không có |
| M4 | 4.13 | `L05-4-13`–`L05-4-15` | chấp nhận | câu (c) giải thích độ lệch; hàng lượt 3 tô nền; câu nhân quả ở lời giải |
| M4 | 5.1 | `L05-4-15` | chấp nhận (sửa số) | $1{,}32\to1{,}31$ ($\tfrac{961}{731}\approx1{,}3146$) |
| M5 | 3.1 | `L05-5-00` | chấp nhận | khóa "hai loại mục tiêu … hai thời điểm ghi bảng"; đối tượng hội tụ là bảng của phương pháp |
| M5 | 3.2 | `L05-5-01`, H25 | chấp nhận | giới hạn trên mũi tên; "giá trị mô hình đếm"; câu "phụ thuộc dữ liệu" sau lớp 3 |
| M5 | 3.3 | `L05-5-02` | chấp nhận | một dòng "Giả thiết:" chung; hàng phương sai mục tiêu TD có điều kiện "bảng đúng" (chốt 3) |
| M5 | 3.3 | `L05-5-02` | bác bỏ | giữ hai hàng theo lô ở bảng kết quả: vượt trần 80; hai hàng sang `L05-5-03` (lệch 17) |
| M5 | 3.5 | `L05-5-04` | chấp nhận | điều kiện chọn tách khỏi điều kiện bảo đảm (chốt 3); không câu "cải tiến sau chính xác hơn" |
| M5 | 3.6 | `L05-5-05` | chấp nhận | câu hai hỏi điều kiện đủ |
| M5 | 3.7 | `L05-5-06` | chấp nhận | nguồn bài tập ở tiêu đề cột |
| ĐPV | mật độ | 17 trang mức 35–38 | chấp nhận | rút chữ để trung vị còn 35 (mục 4); bốn dòng quá 20 chữ rút hay tách |


### Xử lý vòng 3

Nguồn: chiến lược và ngân sách của điều phối viên (`xu-ly-sb-v3.md`, lượt đổi chiến lược sau lần đứng điểm thứ nhất); sáu báo cáo: toàn bài vòng 3 (TB3, `nhan-xet-codex-storyboard-toan-bai-2026-12-30-vong3.md`), mạch 1, 2 vòng 2 (M1, M2, Codex), mạch 3, 4, 5 vòng 2 (M3, M4, M5, `nhan-xet-claude-storyboard-mach{3,4,5}-2026-12-30-vong2.md`). Trọng tâm: khuôn "đường tính và mắt xích" (mục 1.7). Quyết định ngân sách: khối "Ý tưởng chứng minh" nằm trên chính trang kết quả, không thêm trang, vì không có cặp trang nào gộp được dưới trần (các cặp thử: `L05-2-11`+`L05-2-12` 63, `L05-4-05`+`L05-4-06` 70, `L05-5-06`+`L05-5-07` 85, `L05-1-03`+`L05-1-04` 83; gộp trang tiêu đề mạch trái NT-RL-18).

| báo cáo | mục | trang | xử lý | đã làm hoặc lý do |
|---|---|---|---|---|
| ĐPV | chiến lược 1 | `L05-1-08`, `L05-2-07`, `L05-3-03`, `L05-4-03` | chấp nhận | dòng thay số một phép tính mỗi dòng, kết thúc ở số của trang trước (mục 1.7) |
| ĐPV | chiến lược 2 | `L05-2-14`, `L05-3-12`, `L05-3-13`, `L05-4-07`, `L05-4-08`, `L05-4-11` | chấp nhận | khối hay dòng "Ý tưởng chứng minh" 2–3 mắt xích theo chứng minh của ghi chú; `L05-2-05` đã có |
| TB3 | 8, ưu tiên 1.1; M4 4.1; M1 7.6 | `L05-4-12`, mục 1.9 | chấp nhận (sửa sai) | câu hỏi nói mục tiêu TD; với Monte Carlo, $\alpha n=1$ cho trung bình mẫu, nên C cũng đúng |
| TB3 | 8, ưu tiên 1.2; M5 3.3, 3.5 | `L05-5-02`, `L05-5-04` | chấp nhận | xác suất ghé dương; "cùng phân phối"; "mọi ô vô hạn lần"; câu theo lô ghép mục tiêu với nghiệm |
| TB3 | 8, ưu tiên 1.3; M5 3.4 | `L05-5-03` | chấp nhận | chỉ số tổng $i:\,s_i=s$; ô quy tắc có $\alpha_n=\tfrac1n$ và mục tiêu TD; "đủ lượt", "bảng đổi ít" thay $M$, $K$ |
| TB3 | 8, ưu tiên 1.4 | `L05-2-19` | chấp nhận | câu hỏi về bảo đảm; lý do loại C là trọng số theo số lần ghé (Nhận xét 05.14) |
| TB3 | 8, ưu tiên 1.5 | mục 2 (Giới hạn) | chấp nhận | "có thể chệch khi bảng sai" |
| TB3 | 8, ưu tiên 2.6 | `L05-2-14`, `L05-2-15` | chấp nhận | xác suất ghé dương cho vô hạn mẫu, luật mạnh số lớn; "Mọi lượt bắt đầu ở Mát, nên số lượt bằng số mẫu"; kết luận phương sai sang `L05-2-15` |
| TB3 | 8, ưu tiên 2.7 | `L05-3-02` | chấp nhận | câu nối "Trở lại chính sách chọn đều." |
| TB3 | 8, ưu tiên 2.8; M4 4.4 | `L05-4-07` | chấp nhận | $\bar g(s)$ là trung bình của $n(s)$ lợi tức; dòng thay số $1-\tfrac18\cdot2=\tfrac34$ thành công thức hiển thị |
| TB3 | 8, ưu tiên 2.8 | `L05-4-04` | hoãn | tách đầu vào theo mục tiêu đã có ở dòng "Đầu vào:"; thêm số mẫu lên listing vượt trần 40 |
| TB3 | 8, ưu tiên 2.9 | `L05-4-06`, `L05-4-09` | hoãn | câu so độ chính xác sau hai lượt quét với nghiệm giới hạn: `L05-4-06` ở trần 40; đưa vào ghi chú diễn giả khi dựng |
| TB3 | 8, ưu tiên 2.10; M4 4.2 | `L05-4-11` | chấp nhận | câu nối là trung bình có trọng số; $c=\max_s[1-\alpha n(s)(1-\gamma)]$ có dòng thay số; "Bảo đảm" nói $c$ nhân khoảng cách |
| TB3 | 8, ưu tiên 3.11; M4 4.3 | `L05-1-08`, `L05-4-08` | chấp nhận | dòng $\lvert-\tfrac{10}{13}-\tfrac{24}{17}\rvert\approx2{,}18$; chú giải $\hat T$ là $T_\pi$ trên mô hình đếm |
| TB3 | 8, ưu tiên 3.12 | `L05-2-18` | chấp nhận | bớt ba ký hiệu nội dòng |
| TB3 | 8, ưu tiên 3.12 | `L05-2-03`, `L05-2-05`, `L05-2-20` | hoãn | bớt ký hiệu nội dòng cần viết lại trang ví dụ; để vòng dựng deck |
| TB3 | 8, ưu tiên 3.13 | mục 1.7, 1.9 | chấp nhận | đồng bộ |
| M1 | 7.1 | `L05-1-08` | chấp nhận | như dòng TB3 3.11 |
| M1 | 7.2 | `L05-1-05`–`L05-2-01` | bác bỏ | sơ đồ đầu vào, đầu ra chung là hình mới; điều phối viên vòng 3 hạn chế hình mới |
| M1 | 7.3, 7.5 | `L05-1-07`, `L05-1-02`, `L05-1-04`, `L05-1-09` | hoãn | tinh chỉnh hình đã vẽ; không đổi ý |
| M1 | 7.4 | `L05-1-06`–`L05-1-08` | đề xuất tác giả | hai phi ví dụ không có trong ghi chú (giữ từ vòng 2) |
| M2 | 7.1 | `L05-2-14`–`L05-2-16`, `L05-2-19` | chấp nhận | như các dòng TB3 1.4, 2.6 |
| M2 | 7.3 | `L05-2-15`, `L05-2-17` | chấp nhận một phần | đường tính $3{,}882\to389$ có ở `L05-2-15`; $1{,}29$ giữ ở ghi chú diễn giả |
| M2 | 7.4 | `L05-2-07`–`L05-2-09` | bác bỏ | đưa mục tiêu Monte Carlo lên trước là đổi thứ tự trang |
| M2 | 7.5 | `L05-2-10`–`L05-2-13` | bác bỏ | hình hai chiều duyệt là hình mới |
| M3 | P1 | `L05-3-07` | chấp nhận | chỉ tô dòng mục tiêu của `CẬP-NHẬT-TD`; chú thích "▷ dòng 2–5 như CẬP-NHẬT-TRUNG-BÌNH" |
| M3 | P2 | `L05-3-11` | hoãn | cây ba nhánh cạnh trục số là lớp hình mới; trang giữ H16 |
| M3 | P3 | `L05-3-12` | chấp nhận | "≤ Var(G)" cuối công thức; ý tưởng chứng minh theo lộ trình Định lý 05.21 |
| M3 | P4 | `L05-3-06` | chấp nhận sẵn | H14 đã vẽ ba số hạng mỗi chuyển và nét triệt tiêu |
| M3 | P5 | `L05-3-03` | chấp nhận | nhãn $V(\mathrm M)$, $V(\mathrm N)$ dưới số trong dòng thay số |
| M3 | P6, P7 | `L05-3-02`, `L05-3-09` | hoãn | trang đã đổi ở vòng 2; tiêu đề khung trên hình đã có ("kỳ vọng theo p") |
| M3 | P8 | `L05-3-15`, `L05-3-00` | chấp nhận | lời giải có $16{,}5$ và $3{,}88$; khóa "bước học giảm đủ chậm (Robbins–Monro)… về $v_\pi$" |
| M3 | P8 | `L05-3-05`, `L05-3-13` | hoãn | câu `L05-3-05` giữ để giữ trung vị; nhãn $n=N(s)$ để vòng dựng |
| M4 | 4.5 | `L05-4-02` | chấp nhận một phần | phi ví dụ "trong lượt quét"; định nghĩa dài hơn 20 chữ không làm |
| M4 | 4.6 | `L05-4-10`, H27 | chấp nhận | câu điều kiện kết thúc bằng $v(\mathrm A)=v(\mathrm B)$; $\gamma=1$, "≤ 2 bước" lên hình |
| M4 | 4.6 | `L05-4-10` | bác bỏ | dòng Lunar Lander trên mặt trang: đã bác ở vòng 2 |
| M4 | 4.7 | `L05-4-09` | chấp nhận | $\tfrac34\cdot(-\tfrac{21}4)$ khớp số hạng $\tfrac34V(\mathrm N)$ |
| M4 | 4.8 | `L05-4-13`–`L05-4-15` | hoãn | hai lợi tức của lượt 3 và hình tần suất: trang lời giải ở gần trần |
| M4 | 4.9 | `L05-4-06`–`L05-4-09` | đề xuất tác giả | hình đường đi qua các lượt quét: ghi chú không có các giá trị (giữ từ vòng 2) |
| M4 | 5 | `L05-4-04`, `L05-4-13`, câu chuyện mạch 4 | chấp nhận | dọn ghi chú cũ trái mặt trang; "ngoài điều kiện đủ, bảng có thể dao động"; ghi chú của `L05-4-02`, `L05-4-07` đã khớp mặt trang |
| M5 | 3.1 | `L05-5-00` | chấp nhận | khóa "ghi bảng sau từng mẫu hay sau cả lượt quét" |
| M5 | 3.2 | `L05-5-01` | bác bỏ | thêm phần tử vào H25 là việc vẽ lớn; điều phối viên hạn chế hình mới |
| M5 | 3.4 | `L05-5-03` | hoãn một phần | giới hạn "chỉ đánh giá một chính sách cố định" ở hàng cuối: bảng ở 78/80 |
| M5 | 3.5 | `L05-5-04` | hoãn một phần | Markov và lượt bị cắt trong câu TD: trang ở 76/80 |
| M5 | 3.6 | `L05-5-05` | hoãn | trang ở trần 40 |


### Đề xuất còn lại sau vòng cuối

Vòng cuối (v4 → v5, 2026-12-30) chỉ sửa lỗi tính đúng của sáu báo cáo (`nhan-xet-claude-storyboard-toan-bai-2026-12-30-vong4.md`, `nhan-xet-claude-storyboard-mach{1,…,5}-2026-12-30-vong3.md`): câu cuối `L05-1-08` trái công thức; lý do phụ thuộc ở `L05-2-03`; ký hiệu $V^{(M)}$ và bước $1/n$ ở `L05-2-14`; nguồn của $\sigma^2$ ở `L05-2-15`; đích hội tụ ở `L05-2-16`; đường tính $1{,}29$ ở `L05-2-17`; lời giải cụt `L05-2-19`; chú giải $P_\pi$ ở `L05-3-11`; câu cụt `L05-3-12`; phương án A và lời giải `L05-4-12`; ba câu của `L05-5-04`; "giá trị mô hình đếm" ở `L05-5-03`; cụm cụt ở `L05-5-02`. Mục 1.9 đồng bộ. Vẫn 72 trang, trung vị 35. Bảng dưới là đề xuất trình bày còn lại, chuyển cho tác giả.

| phần | trang | đề xuất | lý do để lại |
|---|---|---|---|
| mạch 1 | `L05-1-08` | tiêu đề "Mốc có mô hình"; trục số $-0{,}77$, $1{,}41$ với đoạn "sai số 2,18" thay cột giá trị | sửa hình; không thêm hình |
| mạch 1 | `L05-1-04` | nhãn giới hạn đầu "đếm ít lượt dễ sai" | sửa hình |
| mạch 1 | `L05-1-06`–`L05-1-09` | hai phi ví dụ của bài toán; lý do ô gộp mất Markov | ghi chú không có (NT3), đề xuất tác giả từ vòng 2 |
| mạch 2 | `L05-2-14` | lý do của (1) trong công thức: $\mathbb E[V_n]=\tfrac1n\sum\mathbb E[g_i]$ | trình bày; trang ở trần 50 |
| mạch 2 | `L05-2-15` | hình độ lệch chuẩn theo số lượt; phản ví dụ "chỉ giữ mẫu đầu" | hình mới; ghi chú không có các số |
| mạch 2 | `L05-2-01`, `L05-2-04`, `L05-2-03` | lý do chuyển trang; liên hệ AlphaGo trong mạch | trình bày |
| mạch 3 | `L05-3-11`, `L05-3-12`, `L05-3-15` | một cây ba nhánh chạy qua ba trang | hình mới |
| mạch 3 | `L05-3-10` | nhãn kết quả dưới $\pi_1$ (Nhận xét 05.19) | sửa hình |
| mạch 3 | `L05-3-12`, `L05-3-07` | tiêu đề "Đổi lại độ chệch: …"; lý do dùng mọi lần ghé (Markov) | trình bày; trang gần trần |
| mạch 3 | `L05-3-00`, `L05-3-13` | viết đủ hai điều kiện Robbins–Monro trong khóa; nối $n=N(s)$ với listing | trình bày |
| mạch 4 | `L05-4-12` | nhãn "$\alpha n(\mathrm M)=2$", "ngoài điều kiện đủ" trên H24 | sửa hình; lời giải đã có câu này |
| mạch 4 | `L05-4-05`, `L05-4-06` | nhãn $n(s)$ trên H6 | sửa hình |
| mạch 4 | `L05-4-11` | mắt xích "$\hat T$ co hệ số $\gamma$" | trang ở 48/50 |
| mạch 4 | `L05-4-06`, `L05-4-09` | kể sự đảo thứ tự độ chính xác sau hai lượt quét và ở giới hạn | trang ở trần |
| mạch 4 | `L05-4-08` | nhãn nghiệm và "mốc đầu bài" trên hình | sửa hình |
| mạch 4 | `L05-4-13`–`L05-4-15` | dòng lợi tức lượt 3; hình tần suất đếm so với thật | trang gần trần; hình mới |
| mạch 4 | `L05-4-06`–`L05-4-09` | hình đường đi qua các lượt quét | ghi chú không có các giá trị (đề xuất tác giả từ vòng 2) |
| mạch 4 | ghi chú diễn giả `L05-4-02`, `L05-4-04`, `L05-4-09`, `L05-4-11` | ý chỉ có ở ghi chú diễn giả (lý do $\alpha=\tfrac18$, "không lưu mô hình", Lunar Lander) | tác giả chọn đưa lên trang hay bỏ; trang ở trần |
| mạch 5 | `L05-5-01` | vẽ cách chạy của ba phương pháp trên H25 | không thêm hình |
| mạch 5 | `L05-5-02`, `L05-5-03` | đổi chỗ hai bảng; "lượt kết thúc" sang cột giả thiết | đổi cấu trúc; ô quá sáu chữ |
| mạch 5 | `L05-5-04` | câu TD giữ "mọi trạng thái được cập nhật vô hạn lần" (Codex vòng 3) hay "trạng thái Markov" (Claude vòng 3) | hai báo cáo trái nhau, trần 80; bản này giữ Markov, điều kiện kia ở `L05-5-02` |
| mạch 5 | `L05-5-05` | câu hỏi về hai nghiệm theo lô | trình bày; trang ở trần 40 |

### 7.1 Bảng mã

| Dàn ý | Trang | Dàn ý | Trang |
|---|---|---|---|
| A01 | `L05-1-01` | C00 | `L05-3-00` |
| A02 | `L05-1-02` | C01 | `L05-3-01` |
| A03 | `L05-1-03` | C02 | `L05-3-02` |
| A04 | `L05-1-04` | C03 | `L05-3-03` |
| A05 | `L05-1-10` | C04 | `L05-3-04`, `L05-3-05` |
| A06 | `L05-1-06`, `L05-1-07` | C05 | `L05-3-06` |
| A07 | `L05-1-05`, `L05-1-08` | C06 | `L05-3-07` |
| A08 | `L05-1-09` | C07 | `L05-3-08`, `L05-3-09` |
| A09 | bỏ | C08 | `L05-3-10` |
| B00 | `L05-2-00` | C09 | `L05-3-11` |
| B01 | `L05-2-01` | C10 | `L05-3-12` |
| B02 | `L05-2-02` (định nghĩa), `L05-2-03` (hai quy tắc) | C11 | `L05-3-13` |
| B03 | `L05-2-02` (gộp với B02, vòng 2) | C12 | `L05-3-14` |
| B04 | `L05-2-04`, `L05-2-05` | C13 | `L05-3-15` |
| B05 | `L05-2-06` | C14 | `L05-3-16` |
| B06 | `L05-2-07` | D00 | `L05-4-00` |
| B07 | `L05-2-08`, `L05-2-17` | D01 | `L05-4-01`–`L05-4-03` |
| B08 | `L05-2-09` | D02 | `L05-4-04` |
| B09 | `L05-2-10` | D03 | `L05-4-05`, `L05-4-06` |
| B10 | `L05-2-11`, `L05-2-12` | D04 | `L05-4-07` |
| B11 | `L05-2-13` | D05 | `L05-4-08` |
| B12 | `L05-2-14`, `L05-2-15`, `L05-2-16` | D06 | `L05-4-09`, `L05-4-10` |
| B13 | `L05-2-18` | D07 | `L05-4-11` |
| B14 | `L05-2-19` | D08 | `L05-4-12` |
| B15 | `L05-2-20` | D09 | `L05-4-13` |
| E00 | `L05-5-00`, `L05-5-01` | D10 | `L05-4-14`, `L05-4-15` |
| E01 | `L05-5-02` | E02 | `L05-5-03` |
| E03 | `L05-5-02` | E04 | `L05-5-04` |
| E05 | `L05-5-05` | E06 | `L05-5-06` |
| E07 | `L05-5-07` | | |

Deck cũ (tàu đổ bộ thu nhỏ, mã `L05-A01`…`L05-E03`) bị thay toàn bộ vì ví dụ chạy suốt đổi sang xe đua (dàn ý mục 2); cột "Quyết định" của mục 3 so với dàn ý G1, và mọi trang là "thêm" hay "sửa" so với deck cũ về nội dung.

## 8. Điểm chưa chắc

1. **Bản thu nhỏ sơ đồ neo** trên trang tiêu đề mạch không dùng (như Bài 02–04); `anchor-chain-l2…l4.svg` để thừa.
2. **Nhãn "mạch 1" … "mạch 5"** trong `anchor-chain-deck.svg`: điều phối viên vòng 1 chốt giữ (mục 7, "Xử lý vòng 1").
3. **Bốn trang trần 50** (`L05-2-05`, `L05-2-14`, `L05-3-13`, `L05-4-11`) sẽ bị `deck_lint.py` báo vượt 40 (mục 4).
4. **Lượt 3 xuất hiện ở bài tập mạch 2** (`L05-2-20`) trước bài tổng hợp `L05-4-13`; mẫu lần ghé đầu của lượt 3 ($2$ và $-4$) là một dòng của lời giải `L05-4-14`. Bài tổng hợp có lời giải trên mặt trang, nên phần trùng không làm lộ lời giải của bài tập về nhà.
5. **Câu hỏi mạch 3** dựa vào Nhận xét 05.22 (bảng $V=(0;-20)$ không xuất hiện ở trang nào trước); câu nối của `L05-3-15` nêu bảng đó.
6. **Hai mươi việc vẽ của vòng 2** (H7–H26 ở mục "Hình cần vẽ"; H1–H6 đã vẽ): chín hình mới (H9, H10, H11, H14, H15, H17, H18, H22, H24), mười một việc sửa nhãn hay thêm, tách lớp trên hình có sẵn. Bề rộng 560 px của H2 và 640 px của H18, H22, H24 cần kiểm cỡ chữ ở 390 px.
7. **Tiêu đề "Tổng kết: …"** của `L05-5-01`–`L05-5-04` dùng để `deck_lint.py` áp trần 80; khuôn tổng kết của học phần ghi tiêu đề "Kết quả chính", "Ba phương pháp", "Điều kiện hội tụ", "Vấn đề trung tâm".
8. **Số đếm là ước trên storyboard**: KaTeX, nhãn hình và cách tách dòng trên deck có thể đổi vài đơn vị; trang sát trần ở mục 4. Trung vị ở mục 4.
9. **Câu tự kiểm tra 3** (`L05-5-05`) rút gọn câu ôn 1 cuối chương của ghi chú; lời giải ở ghi chú diễn giả dùng Nhận xét 05.10 và Định lý 05.23.

## 9. Khung khái niệm (NT-RL-19)

| Khái niệm | Tầng | Trang | Ví dụ (có số) | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Nguồn liên hệ thực tế |
|---|---|---|---|---|---|---|
| lần ghé; lần ghé đầu tiên, mọi lần ghé | đầy đủ | `L05-2-02`–`L05-2-04` | lượt 2: Mát ở $t=0,1$ qua tự chuyển, lần ghé đầu $t=0$ | $t=2$ của lượt 1 ghé Mát nhưng không sớm nhất (cùng hình hai khung `L05-2-02`) | lần ghé đầu tiên là trường hợp $k=1$; hai quy tắc trùng khi chỉ ghé một lần | AlphaGo lấy một thế cờ mỗi ván (`L05-1-09`, nhãn H7) |
| mục tiêu cập nhật | đầy đủ | `L05-2-06`, `L05-2-07`, `L05-2-09` | $G_0=\tfrac74$ tại Mát, lượt 1 | $R_1=2$: bỏ phần thưởng sau bước đầu, kỳ vọng $\tfrac32\ne\tfrac{24}{17}$ | mạch 3 thêm mục tiêu bootstrap; mạch 4 dùng cả hai | kết quả cuối ván của AlphaGo Zero (`L05-1-09`) |
| bước học | gọn | `L05-2-07`, `L05-2-08` | $\alpha_n=\tfrac1n$: $(\tfrac58;-\tfrac{21}4)$; $\alpha=\tfrac12$: $(\tfrac3{16};-\tfrac{41}8)$ | $\alpha=2$ ngoài $(0,1]$: $V(\mathrm M)=\tfrac72$, vượt mục tiêu | trung bình mẫu là trường hợp $\alpha_n=1/n$ | notebook: $1/N(s)$ và $\alpha$ hằng |
| sai số TD | gọn | `L05-3-03`, `L05-3-06`, `L05-3-11` | lượt 1 với $V=0$: $\delta_0=2$; với $V=(1;0)$: $\delta_1=\tfrac32$ | $G_0-V(\mathrm M)=\tfrac34$ (với $V=(1;-5)$) là sai số Monte Carlo, không là sai số TD: nó cộng mọi bước tới cuối lượt, $\delta_0=-\tfrac32$ chỉ nhìn một bước (`L05-3-06`) | khi bảng cố định, sai số Monte Carlo là tổng chiết khấu của các sai số TD (Mệnh đề 05.17); kỳ vọng $(T_\pi V)(s)-V(s)$ | TD-Gammon học từ sai lệch giữa hai thế cờ liên tiếp (`L05-1-09`, `L05-3-05`) |
| mục tiêu bootstrap | đầy đủ | `L05-3-01`–`L05-3-06`, `L05-3-11` | $t=1$, lượt 1: đọc $V(\mathrm M)=1$, $Y=\tfrac32$ | $t=3$: Quá nhiệt kết thúc, $Y=-10=G_3$ | mục tiêu Monte Carlo không bootstrap; trường hợp riêng $\gamma=0$ trên mặt trang `L05-3-04` (vòng 2) | TD-Gammon (`L05-1-09`; câu ở `L05-3-05`) |
| cập nhật theo lô | gọn | `L05-4-01`–`L05-4-06` | $\Delta_0(\mathrm M)=7$, $V_1(\mathrm M)=\tfrac78$ (lớp hình và dòng thay số, `L05-4-02`, `L05-4-03`) | TD(0) trực tuyến, câu trên mặt trang `L05-4-02`: ở lượt 1, mục tiêu đọc ô Nóng vừa sửa trong lượt, nên vi phạm "bảng giữ nguyên trong lượt quét" (vòng 2: thuộc tính viết đúng cho cả mục tiêu Monte Carlo, vốn không đọc bảng) | cùng quy tắc cập nhật, bảng cố định trong lượt quét | notebook: TD theo lô, $598$ lượt quét |
| ước lượng tương đương chắc chắn | gọn | `L05-1-08`, `L05-4-08`, `L05-4-09` | $(-\tfrac{10}{13};-\tfrac{84}{13})$ từ hai lượt | nghiệm Monte Carlo theo lô không thỏa phương trình của mô hình đếm: thế vào tại Mát được $-\tfrac9{64}\ne\tfrac58$ (`L05-4-09`) | điểm dừng của TD theo lô | Sutton và Barto (2018), §6.3, tr. 128 |

## Hình cần vẽ

H1–H6 đã vẽ ở đợt G4 (2026-12-30, `scratchpad/lec05/hinh/danh-sach.md`); mô tả giữ để đối chiếu, đã sửa theo tệp đã vẽ. H7–H26 là việc của vòng 2, vẽ trước khi dựng deck, vào `img/lec-05/`. Quy ước chung: viewBox rộng 1100 (trừ H2 và các hình ghi kích thước riêng), chữ trên hình ≥ 22 đơn vị viewBox; nhãn ≤ 5 âm tiết, đặt trên phần tử; màu theo mục 1.6 (phần thưởng `#B15A2B`, $\gamma$ `#1565C0`, mục tiêu `#7B5EA7`, giá trị `#00796B`); phần đổi hay phần cần nhìn tô nền vàng `#FFE9A8`; `role="img"` và `alt` theo mô tả dưới đây. Mỗi lớp của `figure.trace-stack` có cùng viewBox với nền. Mọi số trên hình lấy từ ghi chú (dẫn ở từng mục).

### H1. `mc-average-deck.svg`, vẽ lại (`L05-2-06`) — đã vẽ

- **Ý của hình:** mỗi lượt cho một mẫu tại Mát, và ô Mát là trung bình các mẫu.
- **Đã vẽ:** 1100 × 515; hàng trên hai dải viết tắt lượt 1 (M, N, M, N, Q) và lượt 2 (M, M, N, Q), lần ghé đầu nền vàng, mũi tên xuống thẻ "mẫu 7/4", "mẫu −1/2", lần ghé sau nét đứt; hàng dưới trục số với trung bình $\tfrac74$ rồi $\tfrac58$ và vạch $v_\pi=\tfrac{24}{17}$.
- **Alt:** "Hai lượt; lần ghé Mát đầu tiên của mỗi lượt cho một mẫu lợi tức, 7/4 và −1/2; trung bình là 7/4 sau lượt 1 và 5/8 sau lượt 2."

### H2. `constant-step-weights-deck.svg`, mới (`L05-2-17`) — đã vẽ

- **Ý của hình:** với bước hằng $\alpha=\tfrac12$, sau hai mẫu giá trị khởi tạo còn trọng số $\tfrac14$, mẫu mới có trọng số lớn hơn mẫu cũ.
- **Đã vẽ:** viewBox 560 × 180; thanh ba đoạn tỉ lệ $\tfrac14$, $\tfrac14$, $\tfrac12$, nhãn "khởi tạo", "mẫu 1", "mẫu 2" (đoạn "mẫu 2" nền vàng), mũi tên "mẫu mới hơn". Nhãn khớp công thức trọng số với $n=2$ (Mệnh đề 05.8; vòng 2 sửa mô tả "mẫu 1, mẫu 2, mẫu 3" của vòng 1).
- **Alt:** "Thanh trọng số sau hai mẫu với bước học 1/2: giá trị khởi tạo 1/4, mẫu 1 là 1/4, mẫu 2 là 1/2."

### H3. `td-mean-direction-deck.svg`, mới (`L05-3-11`) — đã vẽ; lớp sửa ở H16

- **Đã vẽ:** 1100 × 300; ba hàng mũi tên từ dự đoán $0$: chậm (½) tới $Y=1$, nhanh (½) tới $Y=2$, mũi tên đậm tới đích trung bình $\tfrac32$; vạch đứt $v_\pi=\tfrac{24}{17}$; khoảng chệch $\tfrac3{34}$ nền vàng.
- **Alt:** "Tại Mát với bảng bằng 0, hai mục tiêu TD là 1 và 2, đích trung bình 3/2, cao hơn v_π = 24/17 một lượng 3/34."

### H4. `bootstrap-pair-deck.svg`, sửa nhãn (`L05-3-05`) — đã vẽ

- **Đã vẽ:** tiêu đề khung "bootstrap, t = 1" và "không bootstrap, t = 3", nhãn "như TD-Gammon" ở góc trên phải khung trái. Vòng 2: mặt trang thêm câu về TD-Gammon; nhãn trên hình giữ.
- **Alt:** "Hai mục tiêu trên lượt 1: ở t = 1 mục tiêu đọc V(Mát) = 1 vừa học; ở t = 3 ô Quá nhiệt cố định bằng 0, nên mục tiêu −10 không bootstrap."

### H5. `order-two-tables-base.svg` và lớp `order-two-tables-l1.svg` (`L05-4-01`, `L05-4-02`) — đã vẽ; lớp sửa ở H19, H20

- **Đã vẽ:** nền deck là tệp mới `order-two-tables-base.svg` (1100 × 470, hai hàng hai thứ tự, không có hàng theo lô); lớp `order-two-tables-l1.svg` nền trong suốt: hàng "theo lô, α = 1/8", hai lượt vào "đọc bảng 0" (nền vàng), "gia số tại Mát" $2+2+1+2=7$, "V(Mát) = 7/8" (nền vàng), "không phụ thuộc thứ tự". Ghi chú giữ `order-two-tables-deck.svg` (có hàng ba theo lô); deck không dùng tệp đó.
- **Alt nền:** "Hai thứ tự của cùng hai lượt cho hai bảng TD(0) khác nhau; ô Nóng lệch 1,36." **Alt lớp:** "Theo lô, hai lượt cùng đọc bảng 0; gia số tại Mát là 7, bước 1/8 cho V(Mát) = 7/8, không phụ thuộc thứ tự."

### H6. `batch-samples-deck.svg` và hai lớp `batch-samples-td.svg`, `batch-samples-mc.svg` (`L05-4-05`, `L05-4-06`) — đã vẽ; lớp `-mc` sửa ở H21

- **Đã vẽ:** nền 1100 × 520, hai dải lượt có phần thưởng, hộp "bảng đầu lượt quét"; lớp `-td`: cột "rời Mát" (bốn chuyển, tự chuyển nền vàng), cột "rời Nóng" (ba chuyển), mũi tên "đọc bảng"; lớp `-mc`: bốn lần ghé đầu nền vàng với "lợi tức 7/4", "−1/2", "−1/2", "−10", ba lần ghé sau nét đứt, "không đọc bảng" dưới hộp.
- **Alt `-td`:** "Bảy mẫu chuyển gom theo nơi rời: bốn rời Mát, ba rời Nóng; mọi mẫu đọc bảng đầu lượt quét."

### H7. `applications-pred-deck.svg`, sửa nhãn (`L05-1-09`)

- **Ý:** mỗi hàng nói vì sao hệ thống đó là bài toán dự đoán của bài.
- **Sửa:** hàng AlphaGo thêm nhãn "mỗi ván một thế" (ghi chú §1.3: mỗi thế cờ lấy từ một ván tự chơi riêng); hàng Lunar Lander thêm nhãn "ô gộp, mất Markov" (ghi chú, Tình huống 05.1). Giữ các nhãn đã có.
- **Alt:** "Ba ứng dụng: AlphaGo học giá trị từ 30 triệu thế cờ, mỗi ván một thế, mục tiêu Monte Carlo; TD-Gammon dùng mục tiêu TD; Lunar Lander của bài thực hành dùng ô gộp nên mất tính Markov."

### H8. `anchor-chain-open-deck.svg`, bản deck của `anchor-chain-deck.svg` (`L05-1-04`) — đã vẽ

- **Sửa:** dưới tên mỗi khối phương pháp một nhãn hành động: "trung bình lợi tức", "cập nhật mỗi chuyển", "quét lại dữ liệu"; nhãn giới hạn nét đứt dưới mũi tên: "tần suất có thể sai", "chờ hết lượt", "phụ thuộc thứ tự lượt". Bỏ "mục tiêu bootstrap", "sai phân thời gian" (thuật ngữ chưa học ở trang này). Giữ nhãn "mạch 1–5".
- **Alt:** "Năm khối của bài: bài toán, Monte Carlo trung bình lợi tức, TD(0) cập nhật mỗi chuyển, cập nhật theo lô quét lại dữ liệu, tổng kết; giới hạn của mỗi khối dẫn sang khối sau."

### H9. `visit-histories-deck.svg`, mới (`L05-2-04`)

- **Ý:** hai lịch sử khác nhau cùng tới Mát; từ Mát, phần còn lại của lượt có cùng phân phối.
- **Phần tử:** 1100 × 360. Hai dải ngang: lượt 1 tới Mát ở bước 2 (M, N, M), lượt 2 tới Mát ở bước 1 (M, M); hai nút Mát thẳng hàng một cột, phần quá khứ làm mờ; sau cột Mát, một cây tương lai chung (chậm ½ về Mát, nhanh ½ chia đôi Mát và Nóng), nhãn "cùng phân phối". Số trên cây theo Ví dụ 05.1 của ghi chú.
- **Tô:** cột hai nút Mát.
- **Alt:** "Lượt 1 tới Mát ở bước 2, lượt 2 tới Mát ở bước 1; sau Mát, phần còn lại của lượt có cùng phân phối, nên lợi tức sau mỗi lần ghé có kỳ vọng v_π(Mát)."

### H10. `update-step-axis-deck.svg`, mới (`L05-2-07`)

- **Ý:** quy tắc cập nhật trên một trục số: sai lệch là khoảng tới mục tiêu, giá trị mới đi một phần $\alpha$ khoảng đó.
- **Phần tử:** 1100 × 260; trục Mát từ $-1$ tới $2$; chấm "giá trị cũ" $\tfrac74$, chấm "mục tiêu" $-\tfrac12$; mũi tên dài "sai lệch $-\tfrac94$"; mũi tên nửa độ dài tới chấm "giá trị mới" $\tfrac58$, nhãn "$\alpha=\tfrac12$"; vạch mảnh "$v_\pi$" ở $\tfrac{24}{17}$. Số theo dòng thay số của Định nghĩa 05.7 trong ghi chú.
- **Tô:** chấm giá trị mới.
- **Alt:** "Tại Mát, giá trị cũ 7/4, mục tiêu −1/2, sai lệch −9/4; bước học 1/2 đưa giá trị mới tới 5/8."

### H11. `shared-tail-deck.svg`, mới (`L05-2-16`)

- **Ý:** hai lợi tức của Mát trong lượt 1 chung phần thưởng cuối, nên không độc lập.
- **Phần tử:** 1100 × 280; dải lượt 1 với phần thưởng $2$, $1$, $2$, $-10$; ngoặc trên từ bước 0 tới cuối "lợi tức 7/4", ngoặc dưới từ bước 2 tới cuối "lợi tức −3"; đoạn chung (hai phần thưởng cuối) nền vàng, nhãn "phần chung", "không độc lập".
- **Alt:** "Trong lượt 1, lợi tức từ Mát ở bước 0 là 7/4 và từ Mát ở bước 2 là −3; hai lợi tức chung phần thưởng 2 và −10, nên không độc lập."

### H12. `update-times-deck.svg`, thêm lớp (`L05-3-01`)

- **Sửa:** hàng dưới (lượt dưới $\pi_1$, không kết thúc) thêm hàng TD có dấu cập nhật ở từng chuyển; vạch cắt dọc nhãn "giới hạn $L$"; sau vạch, đường chạy tiếp nét đứt. Hàng Monte Carlo giữ trống. Vạch cắt cùng kiểu dùng lại ở H15.
- **Alt:** "Trên lượt 1, Monte Carlo cập nhật một lần sau bước 4, TD(0) sau mỗi chuyển; dưới π1 lượt không kết thúc, Monte Carlo không cập nhật lần nào, TD(0) vẫn cập nhật tới giới hạn L."

### H13. `td-backup-base.svg` và `td-backup-l1.svg`…`-l4.svg`, bản deck của `td-backup-deck.svg` (`L05-3-02`) — đã vẽ

- **Sửa:** khung trái thêm nhãn "kỳ vọng theo $p$"; khung phải thêm bảng hai ô Mát $0$, Nóng $0$ trước chuyển, mũi tên từ ô Nóng tới phép tính "$2+\gamma\cdot0=2$" có nhãn "$\gamma=\tfrac12$"; dưới cùng trục số $0$, $1$, $2$: vạch $0$ "dự báo cũ", vạch $2$ "mục tiêu", mũi tên dừng ở $1$ nhãn "$\alpha=\tfrac12$". Bốn lớp hiện dần: chuyển, đọc ô Nóng, mục tiêu, sửa ô Mát. Số theo Ví dụ 05.8.
- **Alt:** "Bài 04 lấy kỳ vọng theo p trên mọi nhánh; TD quan sát một chuyển Mát sang Nóng với phần thưởng 2, đọc V(Nóng) = 0, mục tiêu 2, bước học 1/2 đưa V(Mát) từ 0 lên 1."

### H14. `td-telescoping-deck.svg`, mới (`L05-3-06`)

- **Ý:** các dự báo ở giữa triệt tiêu khi cộng chiết khấu các sai số TD trên bảng cố định.
- **Phần tử:** 1100 × 320; bốn chuyển lượt 1 trên một hàng; trên hàng "bảng cố định $(1;-5)$"; dưới mỗi chuyển đóng góp chiết khấu $-\tfrac32$, $\tfrac{13}4$, $-\tfrac38$, $-\tfrac58$; giữa chuyển 1 và 2 cặp "$-\tfrac52$" và "$+\tfrac52$" nối bằng một nét cong, hai cặp sau cùng kiểu nét; cuối hàng "tổng $\tfrac34=\tfrac74-1$". Số theo ghi chú sau Mệnh đề 05.17.
- **Tô:** ô tổng.
- **Alt:** "Với bảng cố định (1; −5), bốn sai số TD chiết khấu là −3/2, 13/4, −3/8, −5/8; các dự báo ở giữa triệt tiêu từng cặp, tổng 3/4 bằng sai số Monte Carlo 7/4 − 1."

### H15. `td-cases-deck.svg`, mới (`L05-3-10`)

- **Phần tử:** 1100 × 420, ba hàng cùng khuôn, mỗi hàng một chuyển và ô mà mục tiêu đọc: mũi tên vào Quá nhiệt, ô đọc "$0$"; vòng tự chuyển ở Mát, ô đọc "$\tfrac{27}{16}$ cũ" (Ví dụ 05.10, lượt 2); mũi tên tới vạch "giới hạn $L$" (kiểu của H12), đường xe tiếp nét đứt, ô đọc "$V(S_L)$".
- **Alt:** "Ba trường hợp của mục tiêu TD: vào trạng thái kết thúc đọc 0; tự chuyển đọc giá trị cũ 27/16; ở điểm cắt đọc V(S_L)."

### H16. `td-mean-direction-deck.svg`, sửa lớp (`L05-3-11`)

- **Sửa:** mỗi chấm mục tiêu ghi xác suất "½"; mũi tên $0\to\tfrac32$ nhãn "sai số trung bình"; ô phóng đại riêng cho đoạn $\tfrac{24}{17}$–$\tfrac32$ với ngoặc "độ chệch $\tfrac3{34}$", trục chính giữ tỉ lệ (Ví dụ 05.11).
- **Alt:** "Tại Mát với bảng bằng 0, mục tiêu 1 và 2 mỗi mục tiêu xác suất 1/2; sai số trung bình đưa dự báo tới 3/2; ô phóng đại cho thấy 3/2 cao hơn v_π = 24/17 một lượng 3/34."

### H17. `variance-split-deck.svg`, mới, thay `variance-bars-deck.svg` (`L05-3-12`)

- **Phần tử:** 1100 × 300; hai thanh phân đoạn cùng thang $0$–$30$. Mát tổng $3{,}88$: đoạn đậm $1{,}35$ "một bước lý tưởng", đoạn gạch chéo $2{,}53$ "phần tương lai"; Nóng tổng $28{,}90$: $26{,}85$ và $2{,}05$. Số theo bảng của Ví dụ 05.12. Kiểu gạch chéo trùng kiểu viền của số hạng bị trừ trong công thức trên trang.
- **Alt:** "Phương sai của lợi tức tách thành phương sai một bước lý tưởng và phần tương lai: Mát 3,88 = 1,35 + 2,53; Nóng 28,90 = 26,85 + 2,05."

### H18. `td-target-branches-deck.svg`, mới (`L05-3-15`)

- **Phần tử:** 640 px hiển thị, viewBox 900 × 360; ba nhánh từ Mát: "chậm, ở lại Mát, thưởng 1, xác suất ½", "nhanh, ở lại Mát, thưởng 2, xác suất ¼", "nhanh, sang Nóng, thưởng 2, xác suất ¼"; bảng "V = (0; −20)" cạnh cây; ô mục tiêu ở đầu nhánh để trống, lớp hiện dần ghi $1$, $2$, $-8$ (Nhận xét 05.22).
- **Alt:** "Ba nhánh từ Mát với xác suất 1/2, 1/4, 1/4 và bảng V = (0; −20); mục tiêu TD là 1, 2, −8."

### H19. `order-two-tables-base.svg`, sửa nhãn (`L05-4-01`)

- **Sửa:** hai ô mỗi bảng có tên "Mát", "Nóng"; khung chung "α = 1/2, bảng đầu (0; 0)"; ngoặc đứng nối hai ô Nóng, nhãn "1,36" (Ví dụ 05.13).
- **Alt:** "Hai thứ tự của cùng hai lượt, α = 1/2 từ bảng 0, cho hai bảng TD(0); giá trị Nóng lệch 1,36."

### H20. `order-two-tables-l1.svg`, tách lớp (`L05-4-02`)

- **Sửa:** tách thành bốn lớp hiện dần cùng viewBox: bốn đóng góp $2$, $2$, $1$, $2$ của bốn chuyển rời Mát vào ô gia số lần lượt; rồi tổng $7$; rồi phép nhân $\tfrac18$ và "V(Mát) = 7/8"; hai đường đọc mẫu theo hai thứ tự cùng dẫn tới ô tổng.
- **Alt:** như H5.

### H21. `batch-samples-mc.svg`, sửa lớp (`L05-4-06`)

- **Sửa:** ghi nhỏ lợi tức $-3$, $-10$, $-3$ cạnh ba lần ghé sau (Ví dụ 05.3, 05.5); nhãn "không đọc bảng" thành "mục tiêu không đọc bảng", thêm mũi tên mảnh từ hộp bảng tới nhãn "trừ dự báo": phần trừ dự báo vẫn đọc bảng đầu lượt quét.
- **Alt:** "Bốn lần ghé đầu cho bốn lợi tức: Mát 7/4 và −1/2, Nóng −1/2 và −10; ba lần ghé sau có −3, −10, −3 nhưng không dùng; mục tiêu không đọc bảng, phần trừ dự báo đọc bảng đầu lượt quét."

### H22. `mc-batch-contract-deck.svg`, mới (`L05-4-07`)

- **Phần tử:** 640 px hiển thị, viewBox 900 × 200; đoạn thẳng của Mát với ba chấm "dự báo cũ" $0$, "dự báo mới" $\tfrac5{32}$, "trung bình mẫu" $\tfrac58$; ngoặc trên đoạn từ dự báo mới tới trung bình mẫu, nhãn "còn 3/4" (Ví dụ 05.14, Mệnh đề 05.26).
- **Alt:** "Một lượt quét Monte Carlo đưa Mát từ 0 lên 5/32; khoảng cách tới trung bình mẫu 5/8 còn 3/4."

### H23. `ab-batch-deck.svg`, sửa nhãn (`L05-4-10`)

- **Sửa:** dải đầu ghi thưởng $0$ trên cả hai cạnh A → B và B → kết thúc; ngoặc gom tám lần ghé B, nhãn "sáu lần thưởng 1"; mũi tên từ cụm B về A dẫn tới kết quả TD $\tfrac34$; mũi tên từ lần ghé A duy nhất tới kết quả Monte Carlo $0$ (Ví dụ 05.16).
- **Alt:** "Tám lượt: một lượt A sang B rồi kết thúc, thưởng 0; tám lần ghé B có sáu lần thưởng 1. Monte Carlo theo lô cho V(A) = 0 từ một lượt; TD theo lô dùng cả tám lần ghé B, cho V(A) = 3/4."

### H24. `batch-oscillation-deck.svg`, mới (`L05-4-12`)

- **Phần tử:** 640 px hiển thị, viewBox 900 × 380; trục ngang lượt quét, trục đứng giá trị Mát; chấm $0$, $3{,}5$, $-6{,}25$ ở lượt quét 0, 1, 2 nối nét liền; trục ngang gãy, chấm $-188{,}4$ ở lượt quét 50 trên thang đứng riêng; đường ngang nét đứt "nghiệm" ở $-\tfrac{10}{13}$ (Nhận xét 05.28). Không vẽ lượt quét 3–49: ghi chú không có các giá trị đó.
- **Alt:** "TD theo lô với α = 1/2 trên hai lượt: giá trị Mát từ 0 lên 3,5, xuống −6,25, và sau 50 lượt quét khoảng −188,4; dãy đổi phía quanh nghiệm −10/13 với biên độ tăng."

### H25. `anchor-chain-summary-base.svg` và ba lớp, sửa nhãn (`L05-5-01`)

- **Sửa nền:** khối bài toán vẽ các lượt đi vào một bảng giá trị trống, hàm động lực bị che như `racing-hidden-deck.svg`; nhãn giới hạn đặt trên mũi tên dẫn sang khối sau.
- **Sửa lớp:** `-l1` "lần ghé đầu, bước 1/n" và "không chệch", mũi tên sang TD "chờ hết lượt"; `-l2` "hội tụ với Robbins–Monro", mũi tên sang theo lô "phụ thuộc thứ tự"; `-l3` hai đầu ra tách "trung bình mẫu", "giá trị mô hình đếm" (không "TD cho mô hình đếm"), giới hạn "lưu dữ liệu".
- **Alt:** "Bốn khối: bài toán chỉ có các lượt; Monte Carlo lần ghé đầu không chệch nhưng chờ hết lượt; TD(0) hội tụ với bước Robbins–Monro nhưng phụ thuộc thứ tự; cập nhật theo lô cho trung bình mẫu hoặc giá trị mô hình đếm và phải lưu dữ liệu."

### H26. `racing-hidden-deck.svg`, sửa nhãn (`L05-1-06`)

- **Ý:** tách xác suất chọn hành động, tác tử biết, khỏi xác suất chuyển của môi trường, tác tử không biết.
- **Sửa:** dưới mỗi tên hành động ghi "½" (chính sách chọn đều); cạnh của hành động chậm nét liền, của hành động nhanh nét đứt, tên hành động giữ trên cạnh; dấu hỏi giữ ở vị trí xác suất chuyển. Không thêm $\gamma$ hay giá trị đúng lên hình: hai thứ này ở hai dòng dưới hình. Nét đứt dùng thêm dạng nét, không chỉ màu.
- **Alt:** "Xe đua ba trạng thái Mát, Nóng, Quá nhiệt; mỗi hành động chậm, nhanh được chọn với xác suất 1/2; xác suất chuyển bị che bằng dấu hỏi; phần thưởng ghi trên cạnh."

### H27. `ab-batch-deck.svg`, thêm hai nhãn (`L05-4-10`) — vòng 3

- **Ý:** chuyển hai điều kiện của ví dụ A–B từ dòng chữ lên hình, để dòng chữ của trang giữ mắt xích $v(\mathrm A)=v(\mathrm B)$.
- **Sửa:** nhãn "γ = 1" cạnh dải lượt đầu; nhãn "≤ 2 bước" trên ngoặc của dải A → B → kết thúc. Hai nhãn ≤ 5 âm tiết, cỡ chữ như các nhãn H23. Không đổi phần khác.
- **Alt:** thêm vào alt của H23: "γ = 1; mỗi lượt dài nhiều nhất hai bước."

H1–H26 đã vẽ (danh sách `scratchpad/lec05/hinh/danh-sach.md`, đợt G4 và vòng 2); H27 là việc vẽ duy nhất của vòng 3.
