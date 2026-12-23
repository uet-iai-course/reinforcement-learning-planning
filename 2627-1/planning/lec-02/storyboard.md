# Storyboard Bài 02: Giao diện tác tử–môi trường (dựng lại theo NT-RL-14, bản 1, 2026-12-23)

Tệp này thay toàn bộ storyboard cũ (deck 66 trang, mê cung $8\times8$, đợt 2026-10-12 và 2026-11-13); bản cũ còn trong lịch sử git. Deck dựng lại toàn bộ, bỏ `data-slide-id` cũ (NT-RL-15(g)); tên tệp giữ.

- **Deck:** `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` (viết lại), `<html lang="vi" data-lecture="02">`.
- **Nguồn nội dung (P1):** dàn ý `planning/lec-02/outline.md` (G1, mục 1–3 và "Chốt số liệu", mục 8); ghi chú bản 2 `materials/lec-02/lecture-note.md` (sau năm vai rà, bảng xử lý `scratchpad/lec02/xu-ly-ghi-chu-v1.md`); `materials/lec-02/exercises.md` (bản đánh số lại theo mức, đọc 2026-12-23 23:33); số liệu `scratchpad/lec02/so-lieu/so-lieu.md` (khớp mọi số của dàn ý); hình `img/lec-02/` theo `scratchpad/lec02/hinh/danh-sach.md`; deck nguồn `RL-hk2-2025-2026/lecture2-3-MDPswithKeyConcepts.pptx` (tr. 1–27, 29, 36–40, 49, 51–53).
- **Quy tắc:** NT1–NT34, P1–P11 (`AGENTS.md`, "Tham số trang chiếu của học phần"), NT-RL-7 … NT-RL-18 (đặc biệt NT-RL-13, -14, -15, -18), TB1–TB33, VP1–VP25, VP-RL-11, `CLAUDE.md` mục "Deck structure and content", luật cố định `tools/courses/rl-plan/luat-co-dinh.md`. Mặt trang và ghi chú diễn giả viết theo `no-ai-slop` chế độ Edit.
- **Bài khái niệm, không có thuật toán** (GC-RL-20, dàn ý mục 2): không trang listing, không trang chạy tay; mạch 2–6 đi theo chu trình khái niệm của NT-RL-14 / GC-RL-20 (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra; bản 2 thay chu trình TB27 của bản 1); $v_\pi$, $q_\pi$ tính bằng phân phối của $S_k$ và tính tuyến tính của kỳ vọng, không bằng hệ thức một bước (chốt 7 của dàn ý); không `\text{}` chứa tiếng Việt (NT26).
- **Ghi chú diễn giả** chỉ giảng lại ý đã có trên mặt trang (TB9, luật cố định); điều kiện kỹ thuật bị lược và nguồn được đặt ở đó. Trang vượt trần không được xử lý bằng cách chuyển chữ xuống ghi chú diễn giả.
- **Số đếm mật độ:** đo bằng `scratchpad/lec02/sb/dem_mat_do.py` (bản chép của script Bài 01, dùng đúng các hàm `syll`, `n_inl`, `words`, `svg_labels` của `tools/deck/deck_lint.py`): token có chữ hay số ngoài KaTeX, cộng 1 cho mỗi `$…$` nội dòng, cộng chữ (có chữ cái) trong ô bảng kể cả hàng tiêu đề, cộng mọi âm tiết của nhãn hình dài hơn 5 âm tiết (đọc từ tệp SVG); tiêu đề, công thức hiển thị và ghi chú diễn giả không tính. Trần 40; trang có hình 30; 50 cho "Ý tưởng chứng minh: …"; 60 cho tiêu đề "Mục tiêu học tập", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập …" không có "Lời giải:"; trung vị ≤ 30. Bảng đủ ở mục 6.
- **Quy ước viết mục "Mặt trang"** (để script đếm được): mỗi dòng `- "…"` là một `<p>` hay `<li>` trên mặt trang; `- hiển thị:` là công thức hiển thị; các dòng `| … |` là bảng; `- hình:` nêu tệp SVG. Ghi "(fragment)" sau dòng là hiện dần.
- **Số hiệu khối** theo ghi chú bản 2 (dàn ý mục 6): Định nghĩa 02.1 mẫu chuyển, Nhận xét 02.2 ranh giới, Định nghĩa 02.3 quỹ đạo, kết thúc, cắt lượt, hai loại nhiệm vụ, Định nghĩa 02.4 tính Markov, Mệnh đề 02.5, Nhận xét 02.6 cửa sổ quan sát, Định nghĩa 02.7 hàm động lực, 02.8 MDP hữu hạn, 02.9 lợi tức chiết khấu, Mệnh đề 02.10, Nhận xét 02.11, Định nghĩa 02.12 chính sách trên trạng thái, Nhận xét 02.13, Định nghĩa 02.14 $v_\pi$, 02.15 $q_\pi$, Nhận xét 02.16, 02.17, Mệnh đề 02.18, Nhận xét 02.19, Mệnh đề 02.20; Ví dụ 02.1–02.13. Trên mặt trang, số hiệu "(… 02.k)" xuất hiện nhiều nhất một lần mỗi trang; phần lớn số hiệu đặt ở ghi chú diễn giả (TB7).
- **Số bài tập** theo `exercises.md` đánh số lại theo mức (điều phối viên báo, 2026-12-23; số cũ của dàn ý mục 7 → số mới: 13→9, 12→10, 14→11, 15→12, 16→13, 17→14, 18→15, 19→16, 21→17, 9→18, 10→19, 11→20, 20→21, 22→22): 02.9 (S&B 3.5), 02.10 (3.4), 02.11 (3.8), 02.12 (3.9), 02.13 (3.10), 02.14 (3.6), 02.15 (3.11), 02.16 (3.12), 02.17 (3.15), 02.18 (3.3), 02.19 (3.1), 02.20 (3.2), **02.21 (3.7, bài tổng hợp)**, 02.22 (3.16), 02.23 (định hình theo thế năng trên xe đua, bài của học phần). Bảng mạch của `exercises.md` (bản chốt, commit b3a850d, đọc lại 2026-12-24; khớp dòng "mạch" của từng bài): mạch 2: 02.18; mạch 3: 02.9, 02.10, 02.19; mạch 4: 02.11–02.14; mạch 5: 02.15, 02.16; mạch 6: 02.17, 02.20–02.23. Liên kết "Trùng trang chiếu" của Bài tập 02.21: `#/6/13` (đề, `L02-6-12`) và `#/6/14` (lời giải, `L02-6-13`).

## 1. Câu hỏi, luận điểm, mục tiêu, khung chung

**Câu hỏi trung tâm (trang `L02-1-09`, đúng câu của ghi chú):** Một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định?

**Luận điểm bìa (NT11, NT-RL-8, ≤ 22 âm tiết; dàn ý rủi ro 9, phương án 1):** "Trạng thái đủ để dự báo và lợi tức hữu hạn cho mỗi chính sách một giá trị." (18 âm tiết, một câu, không `<br>`; bản 4: "đủ để dự báo" thay "đủ thông tin", cùng chữ với bảng `L02-1-05` và sơ đồ; mọi từ đã có sau Bài 01). Điều kiện "phần thưởng đúng ý người thiết kế" ở ghi chú diễn giả của bìa và ở `L02-7-02`.

**Mục tiêu học tập (trang `L02-1-03`, NT-RL-13):** mở bằng "Sau bài này, sinh viên có thể:"; năm dòng, mỗi mạch nội dung một dòng (TB19, luật cố định "3–5 dòng"); dòng 2 gộp mục tiêu 2 và 3 của ghi chú (cùng mạch 3). Lệch dàn ý (sáu dòng): mục 7.

1. Đặc tả tương tác, phân biệt kết thúc với cắt lượt. (11 âm tiết)
2. Kiểm tra tính Markov, viết hàm động lực. (9)
3. Tính lợi tức chiết khấu, giải thích vai trò của $\gamma$. (11)
4. Tính giá trị, phân biệt dự đoán với điều khiển. (11)
5. Phát hiện phần thưởng lệch mục tiêu. (8)

Cổng NT v1 (NT-RL-13): mỗi dòng giữ đủ các vế của mục tiêu ghi chú; vế "suy ra $p(s'\mid s,a)$, $r(s,a)$" của mục tiêu 3 nằm trong "viết hàm động lực" và ở ghi chú diễn giả, vì dòng thứ sáu vượt luật "3–5 dòng". Đếm bằng `dem_mat_do.py`: 54 ≤ 60.

**Bảng mục tiêu → trang → bài tập (NT34; đủ sáu mục tiêu của ghi chú):**

| Mục tiêu của ghi chú | Dòng của deck | Trang sinh viên làm đúng động từ | Trang phục vụ | Bài tập trong ghi chú | Bài tập trong `exercises.md` |
|---|---|---|---|---|---|
| 1. Đặc tả bằng mẫu chuyển, quỹ đạo, ranh giới; phân biệt kết thúc với cắt lượt | 1 | `L02-1-10`, `L02-2-04`, `L02-2-07` | `L02-1-05` … `L02-1-10`; `L02-2-01` … `L02-2-07` | 02.1 | 02.18, 02.19 |
| 2. Kiểm tra tính Markov của một biểu diễn | 2 (gộp) | `L02-3-01`, `L02-3-04` (câu hỏi của bước then chốt), `L02-3-05` (tự phân loại) | `L02-3-01` … `L02-3-06` | 02.2, 02.3 | 02.19, 02.20 |
| 3. Viết hàm động lực, suy ra $p(s'\mid s,a)$, $r(s,a)$ | 2 | `L02-3-08`, `L02-3-10` | `L02-3-07` … `L02-3-10` | 02.4 | 02.9, 02.10, 02.15, 02.20 |
| 4. Tính lợi tức chiết khấu bằng truy hồi; vai trò của $\gamma$ | 3 | `L02-4-07`, `L02-4-08`, `L02-6-12`, `L02-6-13` | `L02-4-01` … `L02-4-08` | 02.5 | 02.11, 02.12, 02.13, 02.14, 02.21 |
| 5. Định nghĩa chính sách, $v_\pi$, $q_\pi$; tính trên môi trường nhỏ; dự đoán và điều khiển | 4 | `L02-5-04`, `L02-5-06`, `L02-5-08`, `L02-5-11` | `L02-5-01` … `L02-5-11` | 02.6, 02.7 | 02.15, 02.16 |
| 6. Phân tích phần thưởng lệch mục tiêu: cộng hằng số, mục tiêu phụ, thế năng | 5 | `L02-6-04`, `L02-6-11`, `L02-6-12`, `L02-6-13` | `L02-6-01` … `L02-6-13` | 02.8 | 02.17, 02.20, 02.21, 02.22, 02.23 |

Mỗi trang nội dung ghi mục tiêu nó phục vụ (trường "Mục tiêu"); trang khung (bìa, tiên quyết, mục tiêu, nội dung, tiêu đề mạch, tài liệu) không tính.

**Khung lý thuyết chung (CLAUDE.md của học phần, dàn ý mục 2):**

- *Bài toán trung tâm:* mô tả một tương tác (xe đua ba trạng thái) đủ để mỗi cách lái có một giá trị xác định, và để giá trị đó đo đúng điều người thiết kế muốn.
- *Đối tượng chung:* bước $t$; mẫu chuyển $(S_t,A_t,R_{t+1},S_{t+1})$; quỹ đạo; trạng thái kết thúc, cắt lượt; biểu diễn $X_t=f(H_t)$; hàm động lực $p(s',r\mid s,a)$; hệ số chiết khấu $\gamma$; lợi tức $G_t$; chính sách $\pi(a\mid s)$; $v_\pi$, $q_\pi$; hằng số $b$, chi phí $c$, thế năng $\Phi$.
- *Giả thiết:* $\mathcal S^+$, $\mathcal A(s)$, $\mathcal R$ hữu hạn; luật của môi trường không đổi theo thời gian; $\lvert R_{t+1}\rvert\le R_{\max}$; $\gamma<1$ hoặc mọi lượt kết thúc chắc chắn.
- *Chuỗi định nghĩa → kết quả → phương pháp:* mẫu chuyển, quỹ đạo → tính Markov (lịch sử và quan sát đầy đủ luôn Markov) → hàm động lực, MDP hữu hạn → lợi tức chiết khấu (truy hồi, chặn) → chính sách, $v_\pi$, $q_\pi$ (tính bằng tính tuyến tính của kỳ vọng) → cộng hằng số, định hình theo thế năng.
- *Giới hạn:* tính $v_\pi$ của chính sách bất kỳ cần phương trình Bellman; chọn chính sách tốt nhất là bài toán điều khiển; quan sát một phần chỉ được nêu. Ý về bài sau chỉ ở một dòng của "Tài liệu tham khảo" (NT9, NT-RL-9).

**Ánh xạ trình tự NT-RL-14 (bài khái niệm, GC-RL-20):**

| Bước NT-RL-14 | Nơi trên deck |
|---|---|
| 1 bài toán | `L02-1-05` (bảng ván cờ – xe đua) |
| 2 ví dụ chung | `L02-1-06` (xe đua ba trạng thái, đồ thị chuyển) |
| 3 ứng dụng có nguồn | `L02-1-07` (quản lý tồn kho, Szepesvári 2010), `L02-1-08` (Gymnasium, tài liệu gói 1.4.0); thêm `L02-6-01` (CoastRunners, Clark và Amodei 2016) mở mạch 6 |
| 4 tính chất (chu trình NT-RL-14 cho từng khái niệm) | mạch 2 (mẫu chuyển, ranh giới, kết thúc), mạch 3 (tính Markov, Mệnh đề 02.5 là trang `tinh-chat` đầu tiên, hàm động lực, MDP), mạch 4 (lợi tức, Mệnh đề 02.10), mạch 5 ($v_\pi$, $q_\pi$), mạch 6 (Mệnh đề 02.18, 02.20) |
| 5–9 thuật toán | không áp dụng (bài không có thuật toán; dàn ý mục 2) |
| 10 câu hỏi, bài tập | "Câu hỏi:" cuối mỗi mạch `L02-1-10`, `L02-2-07`, `L02-3-10`, `L02-4-08`, `L02-5-11`, `L02-6-11`, `L02-7-04`; câu hỏi của bước then chốt `L02-3-04`; bài tập tổng hợp (Bài tập 02.21) `L02-6-12`, `L02-6-13` ở cuối mạch 6, mạch nội dung cuối (TB32, NT-RL-14 bước 10; điều phối viên chốt 2026-12-24); không trang "Bài tập: …" ở mạch 2–6 (TB22, dàn ý mục 7) |
| Tổng kết (TB32) | mạch 7 |

**Chu trình khái niệm theo mạch** (NT-RL-14 / GC-RL-20 cho bài khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra; quyết định điều phối viên 2026-12-24 thay chu trình TB27 của bản 1, nơi định nghĩa đứng trước ví dụ):

| Mạch | Vấn đề | Trực giác | Ví dụ có số | Phát biểu | Vận dụng | Kiểm tra |
|---|---|---|---|---|---|---|
| 2 | `L02-2-01` | `L02-2-01` (dải thời gian) | `L02-2-04`, bảng `L02-2-06` | `L02-2-02`, `L02-2-04`, `L02-2-05`, `L02-2-06` | `L02-2-03` (ranh giới) | `L02-2-07` |
| 3 | `L02-3-01` | `L02-3-01`, `L02-3-07` (câu nối "Trực quan.") | `L02-3-01` (NT23) | `L02-3-02`, `L02-3-03`, `L02-3-07`, `L02-3-09` | `L02-3-05`, `L02-3-06`, `L02-3-08` | `L02-3-04`, `L02-3-10` |
| 4 | `L02-4-01` | `L02-4-02` (dòng "Trực quan."), `L02-4-04` (tổng cột), `L02-4-05` (xác suất còn chạy) | `L02-4-01` | `L02-4-02`, `L02-4-03`, `L02-4-06` | `L02-4-07` (NT23) | `L02-4-08` |
| 5 | `L02-5-01` | `L02-5-03`, `L02-5-07` | bảng `L02-5-02`, `L02-5-04`, `L02-5-08` (NT23) | `L02-5-02`, `L02-5-05`, `L02-5-09` | `L02-5-06`, `L02-5-10` | `L02-5-11` |
| 6 (cộng hằng số) | `L02-6-01`, `L02-6-02` | `L02-6-03` | `L02-6-04` (NT23) | `L02-6-05` | `L02-6-12`, `L02-6-13` (bài tổng hợp) | `L02-6-13` (c) |
| 6 (thế năng) | `L02-6-06` | `L02-6-07` | `L02-6-08` | `L02-6-09` | `L02-6-10` | `L02-6-11` |

**Ví dụ tính tay duy nhất mỗi mạch (NT23, TB25):** mạch 2: quỹ đạo bốn bước (`L02-2-04`, Ví dụ 02.2); mạch 3: đèn báo (`L02-3-01`, Ví dụ 02.3), phản ví dụ cửa sổ `L02-3-06` dựng trên chính đèn báo, chỉ ghi kết quả (quyết định điều phối viên 2026-12-24: một lần dùng lại ví dụ chung); mạch 4: tính ngược lợi tức (`L02-4-07`, Ví dụ 02.7); mạch 5: giá trị của $\pi_1$ trên ba trang (`L02-5-04` lợi tức trung bình từ Mát, `L02-5-06` từ Nóng, `L02-5-08` nhánh chậm; Ví dụ 02.9, 02.11); mạch 6: chi phí mỗi bước (`L02-6-04`, Ví dụ 02.12); tổng co lại `L02-6-08` là dòng thay số mở rộng của $F$, dùng lại Ví dụ 02.13 của ghi chú. Các phép tính khác là dòng thay số dưới công thức trung tâm hay một dòng kết quả, không tính là ví dụ thứ hai (NT23). Dòng thay số không mang nhãn "Ví dụ." (cổng NT v1). Mạch 7 không dùng số của xe đua (TB32).

**Màu đại lượng (NT32, cả deck; macro `\tA` … `\tD`, lớp `term-a` … `term-d`; dàn ý mục 3):**

| Macro | Đại lượng | Dùng ở |
|---|---|---|
| `\tA` | phần thưởng $R_{t+1}$, $r$ | `L02-2-02`, `L02-2-04`, `L02-3-02`, `L02-3-07`, `L02-3-08`, `L02-4-02`, `L02-4-06`, `L02-4-07`, `L02-4-03`, `L02-5-03`, `L02-5-04`, `L02-5-08`, `L02-6-03`, `L02-6-10` |
| `\tB` | hệ số chiết khấu $\gamma$ (và trọng số $\gamma^k$) | `L02-4-02`, `L02-4-06`, `L02-4-03`, `L02-6-03`, `L02-6-05`, `L02-6-07`, `L02-6-08`, `L02-6-09` (trên mặt trang chữ và ở `L02-6-12`, `L02-6-13`, `L02-7-02` … `L02-7-04`, $\gamma$ viết không màu vì không có công thức hiển thị kèm chú giải; `L02-4-04` tô `\tB` trong dòng chữ vì hình cùng trang dùng `term-b`) |
| `\tC` | chính sách $\pi$ | `L02-5-02`, `L02-5-03`, `L02-5-05`, `L02-5-04`, `L02-5-09`, `L02-5-08`, `L02-6-04`, `L02-6-05`, `L02-6-09`, `L02-6-10` |
| `\tD` | giá trị $v_\pi$, $q_\pi$ (và $v'_\pi$, $q'_\pi$) | `L02-5-05` … `L02-5-08`, `L02-5-10`, `L02-5-11`, `L02-6-04`, `L02-6-05`, `L02-6-09`, `L02-6-10` |

Màu luôn kèm nhãn chữ (`\underbrace{…}_{(k)}` và dòng `.formula-legend`), không phân biệt chỉ bằng màu (NT25). Số trong dòng thay số mang màu của đại lượng (phần thưởng `\tA`, chỉ số chính sách `\tC`). **Màu trong hình** (cổng NT v1, NT32): gạch `#B15A2B` (`term-a`) chỉ dùng cho phần thưởng; $v$, $q$ dùng xanh két (`term-d`); $\gamma$ và trọng số dùng `term-b`; chậm và nhanh phân biệt bằng nét liền và nét đứt kèm nhãn chữ, không bằng `term-a`. Người vẽ hình sửa `racing-mdp-slide.svg`, `racing-values-slide.svg`, `discount-weights-slide.svg`, `step-penalty-threshold-slide.svg` theo quy tắc này.

**Công thức trung tâm theo mạch (NT31):**

| Mạch | Công thức (trang) | Dạng chú giải | Dòng thay số | Dòng "Trực quan." |
|---|---|---|---|---|
| 2 | $(S_t,A_t,R_{t+1},S_{t+1})$ (`L02-2-02`) | (b) bốn nhãn + `.formula-legend`, $R_{t+1}$ tô `\tA` | $(\mathrm M,\mathrm{nh},2,\mathrm N)$, số 2 tô `\tA` | chọn $A_t$ khi chưa biết $R_{t+1}$ |
| 3 | đẳng thức Markov (`L02-3-02`) | (b) hai nhãn (1), (2) + `.formula-legend` | công thức hiển thị thứ hai: $0\ne\tfrac12$ trên hai lịch sử đèn báo | cùng biểu diễn thì cùng dự báo |
| 3 | $p(s',r\mid s,a)$ (`L02-3-07`) | (b) bốn nhãn, $r$ tô `\tA` | $p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$ | đứng đầu trang làm câu nối: đèn không Markov, mức nhiệt thì có, Mát–nhanh sang Nóng luôn ½ |
| 4 | $G_t=\sum_k\gamma^kR_{t+k+1}$ (`L02-4-02`) | (b) hai nhãn, $\gamma$ `\tB`, $R$ `\tA` | lái chậm mãi, $1+\tfrac12+\tfrac14+\cdots=2$ | chờ thêm một bước, nhân thêm $\gamma$ |
| 4 | truy hồi và chặn (`L02-4-06`) | (b) ba nhãn (1) thưởng kế, (2) lợi tức sau, (3) tổng cột; giả thiết $\lvert R_k\rvert\le R_{\max}$ trong công thức chặn | $\lvert G_t\rvert\le\tfrac{10}{1-1/2}$, tức 20 | đứng trước mệnh đề: lái chậm mãi, $G_0=1+\tfrac12G_1$, $G_1=2$ |
| 5 | $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (`L02-5-05`) | (b) ba nhãn, $\pi$ `\tC`, $v$ `\tD` | $v_{\pi_1}(\mathrm M)=3{,}5$; $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$ | đứng đầu trang: lợi tức trung bình, mỗi quỹ đạo theo xác suất |
| 5 | $q_\pi(s,a)$ (`L02-5-09`) | (b) một nhãn ≤ 6 âm tiết | $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$, $q_{\pi_1}(\mathrm M,\mathrm{nh})=3{,}5$ | làm $a$ một lần, rồi theo chính sách |
| 6 | $G'=G+b\sum\gamma^k$ (`L02-6-03`) | (b) một nhãn (1) tổng trọng số + `.formula-legend` | luôn chậm, $b=-1$: $2-1\cdot2=0$ | đứng ở câu "thứ tự giữ" |
| 6 | kết luận Mệnh đề 02.18 (`L02-6-05`) | (b) nhãn (1) cho kỳ vọng tổng trọng số | "Ý nghĩa:" (1) là 2 và 1 ở xe đua | câu nối "dừng sớm thì cộng ít lần" |
| 6 | $F(s,a,s')=\gamma\Phi(s')-\Phi(s)$ (`L02-6-07`) | (b) hai nhãn, $\gamma$ `\tB` | `L02-6-08`, trang kế: $F(\mathrm M,\mathrm{ch},\mathrm M)=-\tfrac12$, tổng co về $-1$ (cổng NT v1) | cộng khi tới gần, trừ lại khi ra xa |
| 6 | kết luận Mệnh đề 02.20 (`L02-6-09`) | (b) nhãn (1) cho $\Phi(s)$ + `.formula-legend` | bảng `L02-6-10` | "Ý nghĩa:" thứ tự giữ nguyên |

Số hiệu công thức (3.1), (4.2) của ghi chú không xuất hiện trên mặt trang; không dùng `\tag` (NT26).

**Ký hiệu và thuật ngữ của deck (NT9, NT21, VP-RL-11; tên tiếng Anh trong ngoặc ở lần đầu trên trang nội dung):**

| Ký hiệu, thuật ngữ | Nghĩa | Trang đặt | Tiếng Anh, trang | Nhắc lại tại chỗ (dùng lại sau ≥ 5 trang) |
|---|---|---|---|---|
| $\mathrm M$, $\mathrm N$, $\mathrm Q$; $\mathrm{ch}$, $\mathrm{nh}$ | Mát, Nóng, Quá nhiệt; chậm, nhanh | `L02-1-06` (hình ghi (M), (N), (Q); dòng "Ký hiệu:") | — | chữ "Mát", "Nóng" đi kèm ở `L02-3-01`, `L02-5-02` |
| mẫu chuyển | bộ $(S_t,A_t,R_{t+1},S_{t+1})$ | `L02-2-02` | transition, `L02-2-02` | — |
| quỹ đạo | dãy mẫu chuyển nối tiếp | `L02-2-04` | trajectory, `L02-2-04` | `L02-4-07` (tiêu đề), `L02-4-08` |
| ranh giới tác tử–môi trường | mọi thứ tác tử không đổi tùy ý được thuộc môi trường | `L02-2-03` | — (tác tử, môi trường đã có tên tiếng Anh ở Bài 01) | — |
| nhiệm vụ theo lượt, tiếp diễn | quỹ đạo dừng chắc chắn hay không | `L02-2-06` | episodic task, continuing task, `L02-2-06` | `L02-6-03` ("lượt không kết thúc") |
| cắt lượt | chương trình dừng ở trạng thái không kết thúc | `L02-2-05` | truncation, `L02-2-05` | `L02-2-07` |
| biểu diễn $X_t=f(H_t)$ | hàm của lịch sử | `L02-3-01` (nhãn hình "biểu diễn: đèn"), `L02-3-02` | representation, `L02-3-02` | `L02-3-03` ("hai biểu diễn") |
| tính Markov | hai lịch sử cùng biểu diễn cho cùng dự báo | `L02-3-02` | Markov property, `L02-3-02` | `L02-3-04` ("cùng biểu diễn") |
| quan sát đầy đủ, một phần | $O_t=S_t$; hai trạng thái cùng quan sát | `L02-3-03` (đầy đủ), `L02-3-05` (một phần) | full observability, tiêu đề `L02-3-03`; partial observability, tiêu đề `L02-3-05` | `L02-3-09` |
| cửa sổ quan sát | $m$ quan sát cuối, kèm lái và thưởng xen giữa | `L02-3-06` | observation window, `L02-3-06` | — |
| hàm động lực $p(s',r\mid s,a)$ | luật của môi trường | `L02-3-07` | dynamics function, `L02-3-07` | `L02-5-03` (chú giải "môi trường phản hồi") |
| $p(s'\mid s,a)$, $r(s,a)$ | xác suất chuyển, phần thưởng kỳ vọng | `L02-3-08` | state-transition probability, expected reward, `L02-3-08` | — |
| MDP hữu hạn $(\mathcal S,\mathcal A,p)$ | bộ các tập hữu hạn và $p$ | `L02-3-09` | finite Markov decision process (finite MDP), tiêu đề `L02-3-09` | `L02-5-02` |
| hệ số chiết khấu $\gamma$ | trọng số mỗi bước chờ | `L02-4-01` (giá trị $\tfrac12$), `L02-4-02` | discount factor, `L02-4-01` | `L02-6-03`, `L02-6-07` (màu `\tB`, chú giải "chiết khấu") |
| lợi tức chiết khấu $G_t$ | $\sum_k\gamma^kR_{t+k+1}$ | `L02-4-02` | discounted return, `L02-4-02` | `L02-5-05` (chú giải "lợi tức") |
| cận thị, nhìn xa | $\gamma=0$; $\gamma$ gần 1 | `L02-4-04` | myopic, farsighted, `L02-4-04` | — |
| $R_{\max}$ | chặn của $\lvert R_k\rvert$, viết trong công thức chặn | `L02-4-06` | — | — |
| thời điểm kết thúc $T$ | bước xe vào Quá nhiệt | `L02-2-04` ($S_T=\mathrm Q$, $T=4$) | — | `L02-4-01` ($T=\infty$), `L02-4-03`, `L02-4-08` |
| trạng thái hấp thụ | trạng thái kết thúc tự về chính nó, thưởng 0 | `L02-4-03` | absorbing state, `L02-4-03` | — |
| chính sách trên trạng thái $\pi(a\mid s)$; $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$ | phân phối trên $\mathcal A(s)$; ba chính sách tất định | `L02-5-02` (bảng $\pi_1$), `L02-5-05` ($\pi_{\mathrm{ch}}$, "luôn chậm") | — (Bài 01 đã có "policy") | `L02-6-04` ("rồi theo $\pi_1$") |
| hàm giá trị trạng thái $v_\pi$ | kỳ vọng của lợi tức từ $s$ | `L02-5-05` | state-value function, `L02-5-05` | `L02-6-04` ("Nhắc lại: $v_{\pi_1}(\mathrm N)=2{,}5$") |
| hàm giá trị hành động $q_\pi$ | kỳ vọng khi ấn định hành động đầu | `L02-5-09` | action-value function, `L02-5-09` | `L02-6-04` (cột "$q'_{\pi_1}(\mathrm N,\cdot)$" kèm chữ "chậm, rồi theo $\pi_1$") |
| dự đoán, điều khiển | tính giá trị của chính sách cho trước; tìm chính sách tốt nhất | `L02-5-10` | prediction, control, `L02-5-10` | `L02-5-11` |
| hằng số $b$, chi phí $c$ | cộng $b$ vào mọi phần thưởng; chi phí mỗi bước $c$ | `L02-6-03` ($b$), `L02-6-04` ($c$) | — | — |
| thưởng mục tiêu phụ | thưởng khi tới gần mục tiêu | `L02-6-06` | subgoal reward, `L02-6-06` | — |
| định hình theo thế năng, $\Phi$, $F$ | $F=\gamma\Phi(s')-\Phi(s)$ | `L02-6-07` | potential-based shaping, tiêu đề `L02-6-07`; potential function, ghi chú diễn giả `L02-6-07` | `L02-6-08`, `L02-6-09`, `L02-6-11` |

**Câu hỏi của mỗi mạch (NT33, TB22) và hiểu nhầm ứng với phương án sai:**

| Mạch | Trang | Câu hỏi | Dạng | Đáp án | Hiểu nhầm ở phương án sai |
|---|---|---|---|---|---|
| 1 | `L02-1-10` | cách lái nào làm xe chạy mãi (đọc đồ thị thu nhỏ cạnh câu hỏi) | ba phương án, nhiều đáp án | (B), (C) | (A) luôn nhanh: nghĩ thưởng lớn mỗi bước thì tổng vô hạn, quên cạnh Nóng–nhanh vào Quá nhiệt; bỏ (C): nghĩ chỉ một cách lái không dừng |
| 2 | `L02-2-07` | giới hạn 100 bước, $S_{99}=\mathrm N$, lái nhanh: lượt dừng thế nào | ba phương án | (A) kết thúc | (B) cắt lượt: nghĩ chạm giới hạn thì là cắt lượt; (C) cả hai: trộn hai khái niệm |
| 3 | `L02-3-04` | đèn báo hỏng ở phần nào của chứng minh | kết quả cụ thể | phần (b) | — (câu tự giải thích của TB28 Đ9) |
| 3 | `L02-3-10` | Mát–nhanh thưởng 3 khi sang Nóng, 2 khi ở lại: $r(\mathrm M,\mathrm{nh})$ | ba phương án | (B) 2,5 | (A) 2: lấy phần thưởng của một nhánh; (C) 5: cộng mà không nhân xác suất |
| 4 | `L02-4-08` | $\gamma=1$: $G_0$ của quỹ đạo mẫu | ba phương án | (A) $-5$ | (B) 1,75: lấy lại kết quả $\gamma=\tfrac12$; (C) không xác định: nghĩ $\gamma=1$ luôn làm lợi tức không xác định, quên lượt dừng ở $T=4$ |
| 5 | `L02-5-11` | $q_{\pi_1}(\mathrm N,\mathrm{nh})$; dự đoán hay điều khiển | ba phương án + một lựa chọn | (B) $-10$; dự đoán | (A) 2,5: lấy $v_{\pi_1}(\mathrm N)$ vì $\pi_1$ chọn chậm ở Nóng; (C) 0: lẫn giá trị trạng thái kết thúc với $q$, quên phần thưởng $-10$ |
| 6 | `L02-6-11` | thưởng thêm 1 khi xe từ Nóng về Mát: mỗi vòng thêm bao nhiêu, thứ tự còn chắc giữ | một kết quả cụ thể và có/không | thêm 1; không | coi mọi phần thưởng thêm đều vô hại; coi chiết khấu đủ chặn vòng lặp |
| 7 | `L02-7-04` | bốn câu tự kiểm tra (ba khái niệm, một vận dụng) | trả lời và nêu kết quả đã dùng | ghi chú diễn giả (NT15) | — |

**Quy ước markup** (`scratchpad/brief-deck-markup.md`, docstring `tools/courses/rl-plan/order_check.py`): mạch 1 `data-mach="mo-dau"`; mạch 2–6 `data-mach="khai-niem"`, `data-bai-toan="1"`; mạch 7 `data-mach="tong-ket"`; trang `bai-toan`, `vi-du`, `ung-dung` của mạch 1 mang `data-bai-toan="1"`. Không trang nào mang `data-thuat-toan` hay `data-vai` (bài không có thuật toán); kiểm bằng `order_check.py --lenient`. Mã trang `L02-k-mm`, trang tiêu đề mạch `L02-k-00` với `id="mach-k"`, bìa `L02-1-01`. Fragment chỉ thêm, không ẩn; mạch 1 và mạch 7 được hiện dần (NT-RL-15(c)). Không ghi "Bước" kèm số, mã trang hay số phút trên mặt trang và ghi chú diễn giả (bảng dùng cột "$k$", không cột "Bước"). Hình có chữ nhỏ (`chapter-structure-slide.svg`, `indicator-histories-slide.svg`, `discount-weights-slide.svg`) đặt rộng ≥ 900 px CSS (danh sách hình, ghi chú cho người viết).

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề | Chức năng | Đầu vào | Đầu ra | Đóng góp vào câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---|---|
| 1. Mở đầu | `mo-dau` | bìa `L02-1-01` (`#/1`) | khung NT11; bài toán, ví dụ xe đua, vấn đề trung tâm, hai ứng dụng có nguồn, câu hỏi | Tic-tac-toe, lợi tức, giá trị của Bài 01 | xe đua phá hai điều kiện của Bài 01: chỉ thấy đèn báo, lượt có thể không dừng | đặt câu hỏi | 10 | 14 |
| 2. Mẫu chuyển và ranh giới tác tử–môi trường | `khai-niem` | `L02-2-00` (`#/2`) | ghi một bước, một quỹ đạo, ranh giới, hai loại nhiệm vụ, kết thúc và cắt lượt | đồ thị chuyển của mạch 1 | quỹ đạo mẫu $\mathrm M\to\mathrm N\to\mathrm M\to\mathrm N\to\mathrm Q$, $T=4$, xác suất $\tfrac18$ | tương tác thành dãy có chỉ số thống nhất | 8 | 13 |
| 3. Tính Markov và quá trình quyết định Markov hữu hạn | `khai-niem` | `L02-3-00` (`#/3`) | đèn báo không đủ; tính Markov; lịch sử và quan sát đầy đủ; cửa sổ; hàm động lực; MDP hữu hạn | quỹ đạo, lịch sử | hai xác suất $0$, $\tfrac12$; bảng $p$; $r(\mathrm M,\mathrm{nh})=2$ | khi nào thông tin hiện tại đủ để dự báo; luật xe thành bảng | 11 | 21 |
| 4. Lợi tức chiết khấu | `khai-niem` | `L02-4-00` (`#/4`) | tổng vô hạn; chiết khấu; trạng thái hấp thụ; vai trò của $\gamma$; xác suất còn chạy; truy hồi và chặn; tính ngược | phần thưởng từng bước | $G_0=2$ khi lái chậm mãi; $G_0=1{,}75$ của quỹ đạo mẫu; chặn $20$ | mỗi quỹ đạo có một số hữu hạn | 9 | 16 |
| 5. Chính sách, giá trị trạng thái và giá trị hành động | `khai-niem` | `L02-5-00` (`#/5`) | chính sách trên trạng thái; xác suất quỹ đạo; $v_\pi$; $q_\pi$; dự đoán và điều khiển | lợi tức ngẫu nhiên, hàm động lực | $v_{\pi_1}=(3{,}5;2{,}5)$, $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$, $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$ | mỗi cặp chính sách–trạng thái có một số | 12 | 24 |
| 6. Thiết kế phần thưởng | `khai-niem` | `L02-6-00` (`#/6`) | CoastRunners; phần thưởng là đặc tả; cộng hằng số; chi phí mỗi bước; mục tiêu phụ; định hình theo thế năng, tổng co lại; bài tập tổng hợp robot mê cung và lời giải | giá trị của mạch 5 | ngưỡng $c=12{,}5$; tổng co về $-\Phi(\mathrm M)=-1$; $v'_\pi=v_\pi-\Phi$; robot mê cung: $G_0=1$ mọi $k$, hai cách sửa | giá trị đo đúng mục tiêu khi nào | 14 | 25 |
| 7. Tổng kết | `tong-ket` | `L02-7-00` (`#/7`) | sơ đồ neo; câu trả lời có điều kiện; bảng tổng kết; câu hỏi tự kiểm tra; bài tập về nhà; tài liệu | mạch 1–6 | trả lời câu hỏi trung tâm, kèm giới hạn | trả lời | 7 | 7 |
| **Cộng** | | | | | | | **71** | **120** |

**Sơ đồ neo (TB2):** `chapter-structure-slide.svg` ở `L02-1-04` (sáu ô, nhãn việc dưới ô, năm nhãn giới hạn trên mũi tên); sơ đồ neo cuối `chapter-structure-answer.svg` ở `L02-7-01`, cùng bố cục và cùng năm nhãn, dòng phụ kết quả dưới ô và thẻ điều kiện (quyết định điều phối viên 2026-12-24; bản 4: "quan sát thiếu", "có thể không dừng"). NT-RL-18 (2026-12-23) chỉ cho `h2` và `p.strand-keys` trên trang tiêu đề mạch, nên ba hình tô khối `chapter-structure-2.svg`, `-3.svg`, `-4.svg` không đặt ở trang tiêu đề mạch như dàn ý mục 2 viết; khối của mạch được nêu bằng lời trong ghi chú diễn giả của trang tiêu đề mạch (mục 7, lệch 3).

**Liên kết giữa các mạch (NT13):**

- **1 → 2.** Lượt có thể không dừng (luôn chậm, $G_0=1+1+\cdots$), không có cuối ván để chấm. Mạch 2 ghi từng bước của xe theo chỉ số thống nhất, cùng lúc dừng.
- **2 → 3.** Quỹ đạo dài dần, chỉ giữ quan sát thì thiếu. Mạch 3 mở bằng số: cùng đèn tắt, xác suất đèn sáng 0 hoặc ½.
- **3 → 4.** Hàm động lực cho xác suất của từng bước; chuỗi phần thưởng của một quỹ đạo có thể vô hạn và chưa gộp thành một số. Mạch 4 chiết khấu.
- **4 → 5.** Lợi tức hữu hạn nhưng ngẫu nhiên. Mạch 5 lấy kỳ vọng dưới một chính sách cố định.
- **5 → 6.** Mọi giá trị đo theo phần thưởng đã cho. Mạch 6 hỏi phần thưởng có đo đúng điều người thiết kế muốn không.
- **6 → 7.** Định hình theo thế năng giữ thứ tự nhưng không sửa phần thưởng gốc sai ý; bài tập tổng hợp robot mê cung cuối mạch 6 cho thấy điều đó trên một bài toán mới, dùng cùng lúc lợi tức, chiết khấu và thiết kế phần thưởng. Mạch 7 ghép sáu ô của sơ đồ neo thành câu trả lời có điều kiện, tách điều kiện cho giá trị xác định với điều kiện cho giá trị đúng ý.

## 3. Mục từng trang

Quy ước chung cho mọi mục: **Câu nối** là một câu trên mặt trang (≤ 12 từ, tính vào số đếm, không dấu chấm phẩy, không câu hỏi) nêu kết quả thừa hưởng và nhu cầu mới; trang khung (bìa, tiên quyết, mục tiêu, nội dung, tiêu đề mạch, tài liệu tham khảo) không có câu nối. **Quyết định** so với deck cũ `lecture-02-giao-dien-tac-tu-moi-truong.html` (mã cũ `L02-0k-mm`, 66 trang, ví dụ chính là mê cung $8\times8$): `giữ | sửa | gộp | tách | thêm | bỏ`. Deck cũ không có xe đua, nên mọi trang dùng xe đua là `thêm` hoặc `sửa` (khi trang cũ cùng khái niệm).

### Mạch 1. Mở đầu (`#/1`, `data-mach="mo-dau"`, 10 trang, 14 phút)

**Dòng dẫn:** không có trang tiêu đề mạch (mạch mở đầu).

**Câu chuyện.** Bài 01 tính giá trị của thế cờ nhờ hai điều kiện: X thấy cả bàn, và ván dừng sau tối đa năm nước. Bảng ván cờ – xe đua đặt hai điều kiện của giá trị (đủ để dự báo, tổng hữu hạn) và cho thấy xe đua phá cả hai. Đồ thị chuyển ba trạng thái vẽ ra cả hai chỗ hỏng: đèn tắt ở cả Mát và Nóng, vòng chậm ở Mát không bao giờ dừng. Kho hàng (Szepesvári 2010) và thư viện Gymnasium 1.4.0 dùng cùng khuôn đặc tả; sau ba tương tác cùng khuôn, câu hỏi trung tâm đứng một mình trong hộp. Câu hỏi cuối mạch đòi đọc đồ thị thu nhỏ đặt cạnh nó: cách lái nào chạy mãi; câu nối nêu giới hạn đầu tiên của chuỗi, lượt có thể không dừng.

**Thứ tự trên deck:** `L02-1-01` → `L02-1-02` → `L02-1-03` → `L02-1-04` → `L02-1-05` → `L02-1-06` → `L02-1-07` → `L02-1-08` → `L02-1-09` → `L02-1-10`. Bài toán → ví dụ → hai ứng dụng liền nhau, rồi "Vấn đề trung tâm" (TB20; xử lý v1, D2 mạch 1, mục 13 toàn bài: hai trang ứng dụng chuyển lên trước câu hỏi trung tâm, mã trang đổi theo). Ba trang chữ trước ví dụ đầu (tiên quyết, mục tiêu, bài toán dạng bảng; trang nội dung là hình), đúng TB19.

#### `L02-1-01` Bìa
- **Dữ liệu:** `data-buoc="bia"`.
- **Mặt trang:**
  - `h3` "Học tăng cường · Bài 02"; `h1` "Giao diện tác tử–môi trường"
  - `p.thesis` "**Trạng thái đủ để dự báo và lợi tức hữu hạn cho mỗi chính sách một giá trị.**" (18 âm tiết, THESIS22)
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Ghi chú diễn giả (ý chính):** Bài 01 tính giá trị trên ván cờ, nơi người chơi thấy cả bàn và ván luôn dừng. Bài này mô tả một tương tác thiếu cả hai điều đó. Luận điểm nêu hai điều kiện để mỗi chính sách có một giá trị: thông tin hiện tại đủ để dự báo, và lợi tức là một số hữu hạn. Điều kiện thứ ba, phần thưởng đúng ý người thiết kế, quyết định giá trị có đo đúng điều cần đo hay không. **Nguồn:** ghi chú bài giảng Bài 02, phần mở chương.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** khung NT11; sau: tiên quyết.
- **Quyết định:** sửa (`L02-01-01`): luận điểm mới theo dàn ý rủi ro 9.

#### `L02-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`.
- **Mặt trang:**
  - "**Nhắc lại:** lợi tức $G_t=R_{t+1}+\dots+R_T$, giá trị là kỳ vọng của nó."
  - "**Nhắc lại:** cho giá trị và cho tổng vô hạn:"
  - hiển thị: $$\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y],\qquad \sum_{k=0}^{\infty}\gamma^k=\frac{1}{1-\gamma}\ \ (0\le\gamma<1)$$
  - "**Ký hiệu:** chữ hoa là biến ngẫu nhiên."
- **Số đếm (deck_lint):** n = 30 (29 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Lợi tức và giá trị là hai khái niệm của Bài 01 mà bài này mở rộng. Chuỗi hình học dùng khi lượt không dừng: tổng có vô hạn số hạng, và trọng số giảm theo cấp số nhân cho một số hữu hạn. Tính tuyến tính của kỳ vọng cho phép tính giá trị bằng cách lấy kỳ vọng từng số hạng. Ví dụ $S_t$ là trạng thái ngẫu nhiên ở bước $t$, còn $s$ là một trạng thái cụ thể. **Nguồn:** ghi chú bài giảng Bài 02, mục Kiến thức chuẩn bị.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** khung NT11; trước: bìa; sau: mục tiêu. Nhắc đúng công thức sắp dùng (NGUYEN-TAC-HOC-PHAN mục 6, dòng NT11). Dòng "Nhắc lại:" giữ ở 29: thêm cụm "cho tổng vô hạn" đẩy trang lên 33 và đẩy trung vị deck quá 30 (xử lý v1, D7 mạch 1); cụm này nói ở ghi chú diễn giả. Bản 3 đưa cụm "cho giá trị và cho tổng vô hạn" lên mặt trang; câu về ghi chú diễn giả ở trên thuộc bản 2.
- **Quyết định:** sửa (`L02-01-06`): bỏ các mục không dùng, thêm chuỗi hình học.

#### `L02-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - "Đặc tả tương tác, phân biệt kết thúc với cắt lượt." (li) (fragment)
  - "Kiểm tra tính Markov, viết hàm động lực." (li) (fragment)
  - "Tính lợi tức chiết khấu, giải thích vai trò của $\gamma$." (li) (fragment)
  - "Tính giá trị, phân biệt dự đoán với điều khiển." (li) (fragment)
  - "Phát hiện phần thưởng lệch mục tiêu." (li) (fragment)
- **Số đếm (deck_lint):** n = 54 (53 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Năm năng lực đi theo năm mạch nội dung: ghi một tương tác và tách hai cách một lượt dừng; kiểm tra một biểu diễn có đủ để dự báo không và viết luật của môi trường thành bảng, từ đó suy ra xác suất chuyển và phần thưởng kỳ vọng; gộp phần thưởng thành một số và nói vì sao cần $\gamma<1$; tính kỳ vọng của số đó dưới một chính sách cố định và phân biệt việc tính với việc chọn chính sách; nhận ra khi phần thưởng đo sai điều người thiết kế muốn. **Nguồn:** ghi chú bài giảng Bài 02, mục Mục tiêu học tập (sáu mục tiêu; dòng 2 gộp mục tiêu 2 và 3).
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** NT-RL-13, NT34 (bảng ở mục 1); cổng NT v1: mỗi dòng giữ đủ các vế của mục tiêu ghi chú (kết thúc và cắt lượt; vai trò của $\gamma$; dự đoán và điều khiển), mỗi dòng ≤ 12 âm tiết; trước: tiên quyết; sau: nội dung.
- **Quyết định:** sửa (`L02-01-03`): năm dòng theo năm mạch nội dung.

#### `L02-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`.
- **Mặt trang:**
  - hình: `chapter-structure-slide.svg` (đặc tả duy nhất, bản 4; rộng ≥ 900 px; sáu ô xếp ngang, giữ vị trí và màu bốn khối: khối 1 "Bài toán", "mô tả tương tác" (hai phần tử <text>); khối 2 tách hai ô "Mẫu chuyển" | "Tính Markov"; khối 3 tách hai ô "Lợi tức" | "Giá trị"; khối 4 "Phần thưởng đúng ý"; nhãn việc dưới ô (kế hoạch, chữ "việc cần làm"): "ghi từng bước", "đủ để dự báo", "tổng hữu hạn", "lấy kỳ vọng", "thưởng đúng ý"; năm mũi tên, nhãn giới hạn: Bài toán → Mẫu chuyển "có thể không dừng"; Mẫu chuyển → Tính Markov "quan sát thiếu"; Tính Markov → Lợi tức "tổng có thể vô hạn"; Lợi tức → Giá trị "lợi tức ngẫu nhiên"; Giá trị → Phần thưởng "thưởng có thể lệch"; mọi nhãn ≤ 5 âm tiết; nhãn dài sau sửa: 0; nếu hình và bảy dòng danh sách không vừa 1280×720, danh sách xếp hai cột 4 + 3)
  - "Mở đầu" (li)
  - "Mẫu chuyển và ranh giới tác tử–môi trường" (li)
  - "Tính Markov và quá trình quyết định Markov hữu hạn" (li)
  - "Lợi tức chiết khấu" (li)
  - "Chính sách, giá trị trạng thái và giá trị hành động" (li)
  - "Thiết kế phần thưởng" (li)
  - "Tổng kết" (li)
- **Số đếm (deck_lint):** n = 41 (41 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Sơ đồ có sáu ô, mỗi ô một mạch nội dung, và nhãn việc dưới mỗi ô là kế hoạch trả lời câu hỏi trung tâm. Nhãn trên mũi tên là giới hạn mà ô trước để lại: lượt có thể không dừng, nên ghi từng bước; quan sát có thể thiếu, nên hỏi khi nào biểu diễn đủ để dự báo; tổng phần thưởng có thể vô hạn, nên chiết khấu; lợi tức là ngẫu nhiên, nên lấy kỳ vọng dưới một chính sách; phần thưởng có thể lệch, nên hỏi nó có đúng ý người thiết kế không. **Nguồn:** ghi chú bài giảng Bài 02, §1, hình bốn khối.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** sơ đồ neo TB2; nhãn việc mang kế hoạch trả lời (quyết định điều phối viên 2026-12-24: kế hoạch đặt ở nhãn sơ đồ neo, không ở trang vấn đề trung tâm); danh sách khớp `#/1` … `#/7`; cùng hình ở `L02-7-01`; sau: bài toán.
- **Quyết định:** sửa (`L02-01-04`): bảy mạch mới, thêm sơ đồ neo.

#### `L02-1-05` Bài toán: mô tả xe đua để mỗi cách lái có một giá trị
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "Giá trị ở Bài 01 cần hai điều kiện." (câu nối)
  - bảng:

    | | Tic-tac-toe | Xe đua | Cần |
    |---|---|---|---|
    | Thấy | cả bàn | đèn báo | đủ để dự báo |
    | Dừng | ≤ 5 nước | không chắc dừng | tổng hữu hạn |
- **Số đếm (deck_lint):** n = 30 (9 âm tiết + 0 công thức nội dòng + 21 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Ở Bài 01, X thấy cả bàn cờ nên giá trị ghi theo thế cờ, và ván dừng sau tối đa năm nước nên tổng phần thưởng có hữu hạn số hạng. Cột cuối nói mỗi điều kiện dùng vào đâu: thông tin đủ để giá trị chỉ phụ thuộc điều đang thấy, tổng hữu hạn để giá trị là một số. Xe đua phá cả hai. Người lái có thể chỉ thấy một đèn báo. Lái chậm ở mọi bước thì xe nhận 1 mỗi bước, sau $n$ bước tổng là $n$. Hai cụm "thông tin đủ" và "tổng hữu hạn" là hai vế của luận điểm ở bìa. **Nguồn:** ghi chú bài giảng Bài 02, §1 và §1.1.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** bước 1 của NT-RL-14 (bài toán); tiêu đề nêu bài toán (TB8), không "Nhu cầu:" (NT14); cột "Cần" nối hai điều kiện với luận điểm bìa (xử lý v1, D3 mạch 1, mục 12 toàn bài); câu nối viết lại, ghi chú diễn giả không chép câu mặt trang (cổng NT, N2); trước: nội dung; sau: ví dụ xe đua cho luật đầy đủ.
- **Quyết định:** thêm (deck cũ mở bằng mê cung).

#### `L02-1-06` Ví dụ: xe đua ba trạng thái
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "Lái nhanh được 2 thay vì 1, nhưng có thể sang Nóng." (câu nối)
  - hình: `racing-mdp-slide.svg` (bản sửa; thành phần: ba nút "Mát (M)", "Nóng (N)", "Quá nhiệt (Q)", nút Q viền đôi kèm nhãn "kết thúc"; mũi tên "bắt đầu" vào Mát; biểu tượng đèn cạnh mỗi nút: "đèn tắt" ở M và N, "đèn sáng" ở Q; mỗi cạnh ghi cùng một dạng "nh · ½ · +2", hộp chú giải "hành động · xác suất · thưởng"; cạnh chậm nét liền, cạnh nhanh nét đứt, không dùng màu `term-a` cho hành động; vòng M–chậm tô đậm, nhãn "+1 mỗi bước"; số trên hình: M–ch: 1, M, +1; M–nh: ½ M +2, ½ N +2; N–ch: ½ M +1, ½ N +1; N–nh: 1, Q, −10) (lệnh sửa bản 3, người vẽ hình: thêm thẻ "Thấy" cạnh biểu tượng đèn và thẻ "Dừng" cạnh nút Q và vòng M–chậm, cùng hình dạng, màu trung tính, như ở `inventory-day.svg`, `gym-step.svg`) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: thẻ "Thấy" đơn thay bằng ngoặc ôm hai biểu tượng "đèn tắt" ở M và N, nhãn "Thấy: giống nhau"; thẻ "Dừng" chỉ đặt ở Q, vòng Mát–chậm giữ "+1 mỗi bước"; số thưởng trên cạnh (+1, +2, −10, "+1 mỗi bước") tô `term-a`, hành động vẫn phân biệt bằng nét liền/đứt)
  - "**Ký hiệu:** ch chậm, nh nhanh."
- **Số đếm (deck_lint):** n = 18 (18 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Mỗi cạnh ghi hành động, xác suất và phần thưởng theo hộp chú giải. Lái nhanh cho 2 thay vì 1, nhưng từ Mát đưa xe sang Nóng với xác suất một nửa, và từ Nóng lái nhanh chắc chắn làm xe quá nhiệt, nhận $-10$. Đèn báo tắt ở cả Mát và Nóng, chỉ sáng ở Quá nhiệt: người chỉ nhìn đèn không phân biệt được Mát với Nóng. Vòng chậm ở Mát cho 1 mỗi bước và không bao giờ dừng. Quá nhiệt không có cạnh ra vì lượt kết thúc ở đó. Mọi lượt bắt đầu ở Mát. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.1.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** bước 2 của NT-RL-14 (ví dụ chung, TB25); hình vẽ ra cả hai hàng của bảng `L02-1-05`: đèn (Thấy) và vòng chậm (Dừng) (xử lý v1, D4, D6 mạch 1; mục 1 toàn bài: luật đèn và điểm bắt đầu); M, N, Q viết chữ thường ở trang này và $\mathrm M$ bằng KaTeX từ mạch 2 là chủ ý (giữ ≤ 4 ký hiệu nội dòng); trước: bảng hai điều kiện; sau: ứng dụng tồn kho.
- **Quyết định:** thêm.

#### `L02-1-07` Ứng dụng: quản lý tồn kho
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "Kho hàng của Szepesvári (2010) đặc tả theo cùng khuôn." (câu nối)
  - hình: `inventory-day.svg` (hình mới; dòng thời gian một ngày: "tồn tối nay $s$" → "đặt hàng $a$" → "hàng về sáng" → "nhu cầu ngẫu nhiên" → "tồn tối mai $s'$"; nhánh "doanh thu − chi phí" là phần thưởng; mũi tên "…" sang ngày sau) (lệnh sửa bản 3, người vẽ hình: nhánh "doanh thu − chi phí" tô màu phần thưởng `term-a`; bỏ $s$, $a$, $s'$, giữ nhãn chữ; thẻ "Thấy" ở "tồn tối nay", thẻ "Dừng" ở mũi tên "…" sang ngày sau)
  - "Nhu cầu độc lập, nên hàng tồn đủ để dự báo."
  - "Không có ngày cuối: lượt không dừng."
- **Số đếm (deck_lint):** n = 28 (28 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Mỗi tối người quản lý đặt hàng cho ngày mai, hàng về buổi sáng, nhu cầu trong ngày ngẫu nhiên, độc lập giữa các ngày và cùng phân phối. Chi phí gồm chi phí đặt hàng và chi phí giữ hàng tồn. Vì nhu cầu độc lập, lượng hàng tối mai chỉ phụ thuộc lượng hàng tối nay, lượng đặt và nhu cầu ngày mai: điều kiện thấy đủ được giữ. Bài toán không có ngày cuối, nên quỹ đạo nào cũng vô hạn: điều kiện dừng bị phá như ở xe đua. **Nguồn:** Szepesvári (2010), *Algorithms for Reinforcement Learning*, §2.2, Ví dụ 1; ghi chú bài giảng Bài 02, §1.2.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** bước 3 của NT-RL-14 (ứng dụng có nguồn, nguồn trên mặt trang: xử lý v1, D1 mạch 1, mục 11 toàn bài); hình dòng thời gian thay bốn dòng chữ (D5 mạch 1, NT30); hai dòng chữ nói điều kiện nào giữ, điều kiện nào bị phá; trước: đồ thị xe đua (đổi thứ tự, D2 mạch 1); sau: Gymnasium.
- **Quyết định:** thêm.

#### `L02-1-08` Ứng dụng: môi trường mô phỏng Gymnasium
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "Thư viện Gymnasium 1.4.0 dùng cùng khuôn với xe đua." (câu nối)
  - hình: `gym-step.svg` (hình mới; hộp "môi trường" nhận mũi tên `step(a)`, trả bốn mũi tên "quan sát", "phần thưởng", `terminated`, `truncated`; dưới mỗi đầu ra là ô của xe đua: "mức nhiệt", "1, 2, −10", "vào Q", "hết số bước"; góc phải phác CartPole, nhãn "cắt sau 500 bước") (lệnh sửa bản 3, người vẽ hình: ô dưới "quan sát" đổi "mức nhiệt" thành "đèn báo"; "hết số bước" thành "hết 100 bước"; thẻ "Thấy" ở mũi tên "quan sát", thẻ "Dừng" ở ngoặc ôm `terminated`, `truncated`; nhãn "CartPole" đã có) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: "hết 100 bước" thành "tự đặt 100 bước"; ô "1, 2, −10" và mũi tên "phần thưởng" tô `term-a`)
  - "**Lưu ý:** cờ `truncated` chỉ dừng chương trình, chỉ `terminated` là kết thúc."
- **Số đếm (deck_lint):** n = 23 (23 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Trong Gymnasium, `step` còn trả một từ điển thông tin phụ. Cờ `terminated` bật khi môi trường vào trạng thái kết thúc; cờ `truncated` bật khi chương trình dừng lượt vì lý do ngoài luật của môi trường, thường là giới hạn số bước. CartPole-v1 là bài toán giữ thăng bằng cây sào trên xe đẩy: quan sát gồm vị trí, vận tốc của xe, góc và vận tốc góc của sào; hành động là đẩy trái hay phải; phần thưởng 1 mỗi bước; lượt bị cắt sau 500 bước. Hai cờ tách hai cách dừng mà mạch 2 định nghĩa. **Nguồn:** tài liệu Gymnasium 1.4.0 (Farama Foundation), mục `Env.step` và trang CartPole; ghi chú bài giảng Bài 02, §1.2.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** bước 3 (ứng dụng có nguồn; tên thư viện và phiên bản trên mặt trang: xử lý v1, D1 mạch 1; người viết ghi chú đã đối chiếu với gói Gymnasium 1.4.0 cài trong môi trường chung); hình lời gọi `step` thay danh sách chữ (D5 mạch 1); dòng "Lưu ý:" chuẩn bị cho trang cắt lượt `L02-2-05`; trước: tồn kho; sau: câu hỏi trung tâm.
- **Quyết định:** sửa (`L02-02-08`): chuyển lên mạch 1, dùng hai cờ `terminated`, `truncated`.

#### `L02-1-09` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`.
- **Mặt trang:**
  - "**Câu hỏi:** Một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định?" (hộp)
- **Số đếm (deck_lint):** n = 22 (22 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Xe đua, kho hàng và thư viện mô phỏng có chung một khuôn: trạng thái, hành động, phần thưởng, bước kế. Câu trả lời đi qua năm mạch. Mạch 2 ghi mỗi bước với chỉ số thống nhất. Mạch 3 nêu khi nào thông tin hiện tại đủ để dự báo và viết luật thành bảng. Mạch 4 gộp dãy phần thưởng thành một số hữu hạn. Mạch 5 lấy kỳ vọng dưới một chính sách cố định. Mạch 6 hỏi phần thưởng có đo đúng điều người thiết kế muốn không. **Nguồn:** ghi chú bài giảng Bài 02, phần mở chương.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** NT11 và quyết định điều phối viên 2026-12-24: trang chỉ có hộp "Câu hỏi:" nêu đúng câu của ghi chú, không câu nối; kế hoạch trả lời ở nhãn sơ đồ neo `L02-1-04`; đặt sau ví dụ và hai ứng dụng (TB20; xử lý v1, D2 mạch 1, mục 13 toàn bài): câu hỏi về "một tương tác" đến sau ba tương tác cùng khuôn; trước: Gymnasium; sau: câu hỏi cuối mạch.
- **Quyết định:** sửa (`L02-01-02`): câu hỏi mới của ghi chú bản 2, chuyển sau ví dụ.

#### `L02-1-10` Câu hỏi: khi nào xe đua chạy mãi
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** Cách lái nào chạy mãi?"
  - hình: `racing-mdp-slide.svg` (bản thu nhỏ của hình `L02-1-06`, đặt cạnh câu hỏi; quyết định điều phối viên vòng 3)
  - "(A) luôn nhanh · (B) luôn chậm · (C) chỉ chậm ở Nóng"
  - "**Lời giải:** (B), (C)." (fragment)
  - "Lượt có thể không dừng: ghi từng bước." (câu nối, fragment)
- **Số đếm (deck_lint):** n = 30 (30 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Lượt dừng chỉ khi xe vào Quá nhiệt, và cạnh duy nhất vào Quá nhiệt là lái nhanh ở Nóng. Luôn chậm không bao giờ dùng cạnh đó; nhanh ở Mát, chậm ở Nóng cũng vậy. Luôn nhanh thì sớm muộn xe sang Nóng rồi quá nhiệt, nên lượt dừng chắc chắn. Trên đồ thị thu nhỏ cạnh câu hỏi, chỉ cạnh nhanh ở Nóng dẫn vào Quá nhiệt, nên (B) và (C) không bao giờ dừng. Phương án (A) bắt hiểu nhầm "thưởng lớn mỗi bước thì tổng lớn vô hạn". Với luôn chậm, tổng phần thưởng sau $n$ bước là $n$, không dừng ở một số nào. **Nguồn:** ghi chú bài giảng Bài 02, §1, Ví dụ 02.1.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** NT33, TB22 (câu hỏi sau ý chính cuối của mạch; câu hỏi đọc đồ thị, không đọc lại bảng `L02-1-05`: xử lý v1, D8 mạch 1, cổng NT mục NT33); câu nối nêu lý do sang mạch 2 (mục 1→2 toàn bài); trước: câu hỏi trung tâm; sau: mạch 2. Bản 4: hình thu nhỏ của đồ thị `L02-1-06` cạnh câu hỏi, trang có hình trần 30 (quyết định điều phối viên vòng 3); lý do của lời giải ở hình (chỉ cạnh nhanh ở Nóng vào Quá nhiệt) và ghi chú diễn giả; câu nối nêu giới hạn "có thể không dừng", cùng chữ với nhãn mũi tên của sơ đồ neo.
- **Quyết định:** thêm.

### Mạch 2. Mẫu chuyển và ranh giới tác tử–môi trường (`#/2`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 8 trang, 13 phút)

**Dòng dẫn:** không có (NT-RL-18, 2026-12-23): trang tiêu đề mạch chỉ có `h2` và `p.strand-keys`; ý cốt lõi ở ghi chú diễn giả.

**Câu chuyện.** Muốn nói người lái thấy gì và lượt dừng khi nào, trước hết phải ghi từng bước theo một chỉ số chung. Một bước của xe đua cho bốn đại lượng; tác tử chọn hành động khi chưa biết phần thưởng, nên phần thưởng mang chỉ số $t+1$. Mẫu chuyển chỉ ra thành phần nào do bên nào sinh ra, từ đó ranh giới tác tử–môi trường: luật thưởng thuộc môi trường kể cả khi tác tử biết. Nối các mẫu chuyển cho quỹ đạo mẫu $\mathrm M\to\mathrm N\to\mathrm M\to\mathrm N\to\mathrm Q$, $T=4$, xác suất $\tfrac18$ với dãy hành động đã cho. Quỹ đạo dừng vì xe vào Quá nhiệt; chương trình còn có thể cắt lượt khi chưa kết thúc. Có "kết thúc" rồi mới phân loại: Tic-tac-toe theo lượt, xe đua tiếp diễn vì luôn chậm không dừng. Câu hỏi cuối mạch đặt một bước vừa chạm giới hạn vừa vào Quá nhiệt.

**Chu trình khái niệm (NT-RL-14 / GC-RL-20: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):** vấn đề và trực giác `L02-2-01` → phát biểu mẫu chuyển `L02-2-02` (dòng thay số) → kết quả ranh giới `L02-2-03` → ví dụ có số và phát biểu quỹ đạo `L02-2-04` (NT23) → kết thúc, cắt lượt `L02-2-05` → ví dụ (bảng hai bài toán) rồi phát biểu hai loại nhiệm vụ `L02-2-06` → kiểm tra `L02-2-07`.

**Thứ tự trên deck:** `L02-2-00` → `L02-2-01` → … → `L02-2-07`. Đổi thứ tự so với bản 1 (xử lý v1, M1–M3 mạch 2; mục 9 toàn bài): ranh giới lên ngay sau mẫu chuyển; cắt lượt trước hai loại nhiệm vụ; mã trang đổi theo.

#### `L02-2-00` Mẫu chuyển và ranh giới tác tử–môi trường (điểm vào mạch 2)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-2"`, `class="strand-title"`.
- **Mặt trang:**
  - "mẫu chuyển · ranh giới · quỹ đạo · kết thúc và cắt lượt · theo lượt và tiếp diễn" (`p.strand-keys`)
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Ghi chú diễn giả (ý chính):** Đồ thị chuyển cho luật của xe đua nhưng chưa ghi thứ tự các đại lượng trong một bước. Kiến thức của mạch: một bước thành một bộ bốn có chỉ số thống nhất, các bộ nối thành quỹ đạo, ranh giới giữa tác tử và môi trường, hai cách một lượt dừng, và hai loại nhiệm vụ. Trên sơ đồ neo, mạch thuộc khối 2. **Nguồn:** ghi chú bài giảng Bài 02, §2.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** điểm vào mạch 2 (NT-RL-18); dòng khóa thêm cụm thứ năm "theo lượt và tiếp diễn" (xử lý v1, mạch 2); đầu vào: đồ thị chuyển; đầu ra: quỹ đạo mẫu cho mạch 3 và 4.
- **Quyết định:** sửa (`L02-02-00`): bỏ dòng dẫn, khóa mới.

#### `L02-2-01` Một bước tương tác của xe đua
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Luôn chậm: $G_0=1+1+\cdots$, không có cuối ván để chấm, nên ghi từng bước." (câu nối)
  - hình: `agent-environment-loop-slide.svg` (bản sửa; vòng tương tác: hộp "Tác tử: người lái" có $S_t=$ Mát; mũi tên "$A_t=$ nhanh", nhãn "tác tử chọn"; mũi tên về "$R_{t+1}=2$, $S_{t+1}=$ Nóng", nhãn "môi trường trả", "xác suất ½"; dải thời gian dưới vòng: vạch $t$ ghi $S_t, A_t$, vạch $t+1$ ghi $R_{t+1}, S_{t+1}$; $R_{t+1}$ màu `term-a`) (lệnh sửa bản 3, người vẽ hình: hộp môi trường ghi "Môi trường: xe, đường"; "$R_{t+1}=2$" đặt trên thân chung của mũi tên về, rồi tách hai nhánh "Nóng, ½" (đậm) và "Mát, ½" (mờ); tách "môi trường trả" và "xác suất ½" thành hai phần tử <text>; nhãn dài sau sửa: 0) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: hộp "Tác tử: người lái" không chứa $S_t$; thẻ "$S_t=$ Mát" đặt trên hộp "Môi trường: xe, đường"; bỏ nhãn rời "xác suất ½" (xác suất ghi trên hai nhánh))
  - "Phần thưởng và trạng thái kế đến sau hành động."
- **Số đếm (deck_lint):** n = 23 (22 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Muốn nói người lái thấy gì và lượt dừng khi nào, trước hết phải ghi từng bước theo cùng một chỉ số. Ở bước đầu của một lượt, xe ở Mát và người lái chọn nhanh. Môi trường trả phần thưởng 2 và, với xác suất một nửa, đưa xe sang Nóng. Dải thời gian dưới vòng cho thấy phần thưởng và trạng thái mới cùng nằm ở vạch $t+1$. **Nguồn:** ghi chú bài giảng Bài 02, §2.1.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** trực quan trên ví dụ chung trước định nghĩa; câu nối nêu lý do cần chỉ số chung (xử lý v1, mạch 2 mục L02-2-01; mục 1→2 toàn bài); dải thời gian và nhãn "tác tử chọn", "môi trường trả" trong hình (NT30); trước: tiêu đề mạch; sau: định nghĩa gộp bốn đại lượng.
- **Quyết định:** sửa (`L02-02-02`): vòng tương tác vẽ trên xe đua.

#### `L02-2-02` Mẫu chuyển
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Ghi bốn đại lượng thành một bộ." (câu nối)
  - "**Định nghĩa.** Mẫu chuyển (transition) là bộ"
  - hiển thị: $$(\underbrace{S_t}_{(1)},\ \underbrace{A_t}_{(2)},\ \underbrace{\tA{R_{t+1}}}_{(3)},\ \underbrace{S_{t+1}}_{(4)})$$
  - "(1) trạng thái · (2) hành động · (3) phần thưởng · (4) trạng thái kế" (`.formula-legend`)
  - "Bước đầu của xe: $(\mathrm M,\mathrm{nh},\tA 2,\mathrm N)$."
  - "**Trực quan.** Chọn $A_t$ khi chưa biết $\tA{R_{t+1}}$."
- **Số đếm (deck_lint):** n = 40 (37 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Trạng thái $S_t$ thuộc tập trạng thái không kết thúc $\mathcal S$; hành động thuộc tập hành động hợp lệ $\mathcal A(S_t)$; phần thưởng thuộc tập hữu hạn $\mathcal R$; trạng thái kế thuộc $\mathcal S^+$, gồm thêm trạng thái kết thúc. Phần thưởng mang chỉ số $t+1$ vì tác tử chọn hành động khi phần thưởng của bước đó chưa có. Khi tác tử không thấy trạng thái, dữ liệu nó ghi là $(O_t,A_t,R_{t+1},O_{t+1})$, còn mẫu chuyển vẫn là cách môi trường vận hành. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.1; Sutton và Barto (2018), §3.1.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** công thức trung tâm của mạch (NT31: bốn nhãn, chú giải, dòng thay số, dòng "Trực quan."); dòng "Trực quan." nêu lý do của chỉ số $t+1$, không lặp `L02-2-01` (xử lý v1, M6 mạch 2); dòng thay số bỏ nhãn "Ví dụ." và tô số 2 bằng `\tA` (cổng NT, NT23 và NT32); trước: hình một bước; sau: ranh giới.
- **Quyết định:** sửa (`L02-02-03`): công thức có nhãn, thay số trên xe đua.

#### `L02-2-03` Ranh giới tác tử–môi trường
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Tác tử chọn $A_t$, môi trường trả phần còn lại." (câu nối)
  - hình: `agent-boundary-slide.svg` (bản sửa; giữ ba vòng: người lái; xe gồm động cơ và đồng hồ nhiệt; đường đua; ô "luật thưởng" ngoài ranh giới tác tử; thêm hai mũi tên từ người lái tới ô đó: mũi tên liền "biết: được", mũi tên gạch chéo "sửa: không") (lệnh sửa bản 3, người vẽ hình: thêm mũi tên gạch chéo từ người lái tới "động cơ", nhãn "đặt nhiệt: không"; dưới mũi tên "sửa: không", nhánh mờ "nếu sửa được" → "tự nâng thưởng"; tách nhãn "môi trường xe, đường đua, luật" thành các phần tử <text> ≤ 5 âm tiết; nhãn dài sau sửa: 0) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: cạnh "động cơ" nhãn mờ "nóng theo cách lái"; cạnh nhánh "tự nâng thưởng" nhãn "như CoastRunners")
  - "**Nhận xét.** Thứ tác tử không sửa tùy ý được thuộc môi trường, kể cả luật thưởng đã biết."
- **Số đếm (deck_lint):** n = 29 (28 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Mẫu chuyển vừa cho thấy thành phần nào do bên nào sinh ra: tác tử chọn hành động, môi trường trả phần thưởng và trạng thái kế. Luật tính phần thưởng định nghĩa nhiệm vụ của tác tử, nên luôn thuộc môi trường; tác tử có thể biết toàn bộ luật mà không sửa được. Ranh giới thường gần tác tử hơn ranh giới thân thể: động cơ và đồng hồ nhiệt của xe thuộc môi trường. Nếu hành động là lực đạp ga, cơ chế biến lực thành tốc độ thuộc môi trường. **Nguồn:** ghi chú bài giảng Bài 02, Nhận xét 02.2; Sutton và Barto (2018), §3.1.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** kết quả của mạch; chuyển lên ngay sau mẫu chuyển vì ranh giới mọc ra từ câu hỏi "ai sinh thành phần nào" (xử lý v1, M3 mạch 2, mục 9 toàn bài); hai mũi tên "biết: được", "sửa: không" trong hình (M4); trước: mẫu chuyển; sau: nối các bước thành quỹ đạo.
- **Quyết định:** sửa (`L02-02-01`): hình ba vòng của xe đua.

#### `L02-2-04` Ví dụ: một quỹ đạo của xe đua
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Trạng thái kế thành trạng thái đầu." (câu nối)
  - bảng (bốn dòng hiện dần; mũi tên chéo nối ô $S_{t+1}$ của dòng trên với ô $S_t$ của dòng dưới):

    | $t$ | $S_t$ | $A_t$ | $\tA{R_{t+1}}$ | $S_{t+1}$ | xác suất (đồ thị) |
    |---|---|---|---|---|---|
    | $0$ | $\mathrm M$ | $\mathrm{nh}$ | $\tA 2$ | $\mathrm N$ | $\tfrac12$ |
    | $1$ | $\mathrm N$ | $\mathrm{ch}$ | $\tA 1$ | $\mathrm M$ | $\tfrac12$ |
    | $2$ | $\mathrm M$ | $\mathrm{nh}$ | $\tA 2$ | $\mathrm N$ | $\tfrac12$ |
    | $3$ | $\mathrm N$ | $\mathrm{nh}$ | $\tA{-10}$ | $\mathrm Q$ | $1$ |
  - "Quỹ đạo (trajectory): dãy mẫu chuyển nối tiếp:"
  - hiển thị: $$S_0,\ A_0,\ \tA{R_1},\ S_1,\ A_1,\ \tA{R_2},\ \dots,\ S_T=\mathrm Q,\qquad T=4$$
  - "Với dãy hành động này, xác suất dãy trạng thái: $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$." (fragment)
- **Số đếm (deck_lint):** n = 30 (25 âm tiết + 1 công thức nội dòng + 4 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Mỗi dòng là một mẫu chuyển; mũi tên chéo cho thấy trạng thái kế của dòng này là trạng thái đầu của dòng sau. Cột cuối là xác suất của chuyển khi biết trạng thái và hành động, đọc từ đồ thị. Với dãy hành động đã cho, môi trường sinh đúng dãy trạng thái này với xác suất bằng tích bốn số; câu này chưa nói gì về xác suất người lái chọn các hành động đó. $T=4$ là bước đầu tiên xe ở trạng thái kết thúc. Quỹ đạo này dùng lại ở mạch 4. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.2, Định nghĩa 02.3.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** ví dụ tính tay duy nhất của mạch (NT23: dữ kiện, một dòng một bước, kết quả); TB29: xác suất có đường tính trên trang; công thức hiển thị của quỹ đạo là dạng mạch 3 và 4 dùng; "với dãy hành động này" tránh hiểu sai ở mạch 5 (xử lý v1, mạch 2 mục L02-2-03); trước: ranh giới; sau: vì sao quỹ đạo dừng.
- **Quyết định:** sửa (`L02-03-09`, lịch sử và quỹ đạo): quỹ đạo của xe đua thay mê cung.

#### `L02-2-05` Kết thúc và cắt lượt
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Xe vào $\mathrm Q$ thì dừng." (câu nối)
  - hình: `termination-truncation-slide.svg` (bản sửa; dòng trên: "bước 4: vào Q", "kết thúc", "hết phần thưởng", "cờ terminated"; dòng dưới: "bước 100: ở N", "chương trình dừng", "cờ truncated", đoạn nét đứt "thưởng vẫn có"; mũi tên chỉ vào nét đứt ghi hai nhãn "coi là kết thúc", "thưởng thành 0"; mọi nhãn ≤ 5 âm tiết) (lệnh sửa bản 3, người vẽ hình: nhãn "bước 4: vào Q" thành "$t=4$: vào Q", "bước 100: ở N" thành "$t=100$: ở N"; thêm nhãn "quy ước Bài 01" trước "coi là kết thúc · thưởng thành 0" và dấu ✗ trên đoạn nét đứt "thưởng vẫn có"; mỗi dòng nhãn là một phần tử <text> riêng ≤ 5 âm tiết (bản vẽ hiện ghép thành nhãn 7–11 âm tiết); nhãn dài sau sửa: 0) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: dấu ✗ chuyển lên mũi tên "coi là kết thúc", nhãn "bỏ mất thưởng" cạnh ✗; đoạn nét đứt "thưởng vẫn có" không gạch, thêm "chưa quan sát"; dòng thứ ba mảnh: ô "(N, còn 0)" → "kết thúc", thẻ trái "giới hạn thuộc bài"; dòng hai thẻ trái "giới hạn của chương trình")
  - "**Định nghĩa.** Cắt lượt (truncation): dừng khi chưa kết thúc."
  - "**Lưu ý:** đưa số bước còn lại vào trạng thái, cắt lượt thành kết thúc."
- **Số đếm (deck_lint):** n = 30 (29 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Dòng trên: xe vào Quá nhiệt ở bước 4, môi trường không còn bước nào, cờ `terminated` của Gymnasium bật. Dòng dưới: chương trình dừng ở bước 100 đặt trước, xe vẫn chạy được, phần sau chỉ không được quan sát, cờ `truncated` bật. Coi bước 100 là kết thúc tức là đặt mọi phần thưởng sau đó bằng 0. Bài 01 gọi việc dừng sau $L$ hành động là cắt lượt và tính nó là một cách kết thúc; từ bài này hai khái niệm được tách. Robot dọn dãy bốn ô của Bài 01 dừng sau $L=5$ hành động; nếu trạng thái ghi cả số hành động còn lại, luật của môi trường kết thúc lượt khi số đó bằng 0, và cắt lượt trở thành kết thúc. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.3 và hình kèm.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** tách hai cách dừng trước khi phân loại nhiệm vụ (xử lý v1, M2 mạch 2: "kết thúc" phải có trước định nghĩa theo lượt); dòng "Lưu ý:" theo quyết định điều phối viên 2026-12-24 (robot dãy bốn ô, một dòng kết quả); quy ước khác Bài 01 nói ở ghi chú diễn giả vì trang có hình đã ở 30 (M7, ghi ở mục 7); nhãn hình tách ≤ 5 âm tiết (cổng NT, SVGLABEL5); trước: quỹ đạo; sau: hai loại nhiệm vụ.
- **Quyết định:** thêm.

#### `L02-2-06` Nhiệm vụ theo lượt và nhiệm vụ tiếp diễn
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Luôn chậm thì không dừng." (câu nối)
  - bảng:

    | | Luôn kết thúc |
    |---|---|
    | Tic-tac-toe | có |
    | Xe đua | không |
  - "**Định nghĩa.** Nhiệm vụ theo lượt (episodic task): dưới mọi chính sách, lượt kết thúc chắc chắn."
  - "Còn lại là tiếp diễn (continuing task)."
- **Số đếm (deck_lint):** n = 37 (29 âm tiết + 0 công thức nội dòng + 8 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** "Kết thúc chắc chắn" nghĩa là quỹ đạo kết thúc với xác suất 1. Tic-tac-toe là nhiệm vụ theo lượt vì X đi nhiều nhất năm nước, dù X đi thế nào. Xe đua có trạng thái kết thúc nhưng vẫn là nhiệm vụ tiếp diễn: chỉ cần một chính sách, luôn chậm, không bao giờ vào Quá nhiệt. Quỹ đạo mẫu dừng ở $T=4$ không mâu thuẫn với điều này, vì định nghĩa xét mọi chính sách. Bài toán tồn kho không có trạng thái kết thúc, quỹ đạo nào cũng vô hạn. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.3; Sutton và Barto (2018), §3.3–3.4.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** ví dụ trước định nghĩa: bảng hai bài toán đứng trước "Định nghĩa." (xử lý v1, M1 mạch 2); định nghĩa dùng chữ "kết thúc" đã có ở `L02-2-05` (M2); trước: kết thúc và cắt lượt; sau: câu hỏi.
- **Quyết định:** thêm (deck cũ chỉ có "lượt" trong mê cung).

#### `L02-2-07` Câu hỏi: kết thúc hay cắt lượt
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** Giới hạn 100 bước, $S_{99}=\mathrm N$, lái nhanh: lượt dừng thế nào?" (hộp)
  - "(A) kết thúc · (B) cắt lượt · (C) cả hai"
  - "**Lời giải:** (A), vì $S_{100}=\mathrm Q$ đã kết thúc." (fragment)
  - "Quỹ đạo dài dần, chỉ giữ quan sát thì thiếu." (câu nối, fragment)
- **Số đếm (deck_lint):** n = 40 (38 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Ở bước 99 xe ở Nóng và người lái chọn nhanh, nên bước 100 xe vào Quá nhiệt: lượt kết thúc theo luật của môi trường, đúng lúc chương trình cũng chạm giới hạn. Theo định nghĩa, cắt lượt chỉ xảy ra khi trạng thái ở bước giới hạn chưa kết thúc; ở đây $S_{100}=\mathrm Q$ đã là trạng thái kết thúc. Phương án (B) ứng với hiểu nhầm "chạm giới hạn số bước thì là cắt lượt"; phương án (C) trộn hai khái niệm. Nếu xe ở Mát ở bước 100 thì đó là cắt lượt. Về ranh giới: luật thưởng thuộc môi trường kể cả khi tác tử biết luật đó (Bài tập 02.18 luyện ý này). **Nguồn:** ghi chú bài giảng Bài 02, §2.3, câu hỏi tự kiểm tra 1.
- **Mục tiêu:** 1.
- **Lý do tồn tại, liên kết:** NT33 (tình huống mới, ba phương án, đáp án không đọc được từ hình `L02-2-05`; cổng NT mục NT33); ý ranh giới chuyển sang ghi chú diễn giả và Bài tập 02.18 vì trang đã ở trần 40 (mục 7); trước: hai loại nhiệm vụ; sau: mạch 3 hỏi tác tử cần giữ gì. Bản 4: lời giải dẫn định nghĩa ("đã kết thúc") để loại (B) và (C); câu nối nêu giới hạn "quan sát thiếu" cho chuỗi giới hạn.
- **Quyết định:** thêm.

### Mạch 3. Tính Markov và quá trình quyết định Markov hữu hạn (`#/3`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 11 trang, 21 phút)

**Dòng dẫn:** không có (NT-RL-18).

**Câu chuyện.** Người lái chỉ thấy đèn: tắt ở Mát và Nóng, sáng ở Quá nhiệt. Hai lịch sử ở bước 1 cùng đèn tắt, cùng hành động nhanh, nhưng cho xác suất đèn sáng ở bước sau là $0$ và $\tfrac12$. Tính Markov đòi mọi lịch sử cùng biểu diễn cho cùng dự báo; lịch sử và quan sát đầy đủ luôn đạt, nên giá trị ghi theo mức nhiệt được, và chứng minh chỉ ra đúng bước đèn báo hỏng. Sinh viên tự xếp các bài toán vào hai nhóm quan sát; cửa sổ $m=2$ trên chính đèn báo cho hai dự báo $0$ và $\tfrac14$, nên kích thước cố định không bảo đảm tính Markov. Mức nhiệt có tính Markov, nên luật của xe là một bảng bốn biến; cộng bảng theo một biến cho xác suất chuyển và phần thưởng kỳ vọng; bộ các tập hữu hạn và bảng đó là một MDP hữu hạn, dù người lái chỉ quan sát một phần. Câu hỏi cuối mạch tính phần thưởng kỳ vọng ở một biến thể của luật.

**Chu trình khái niệm (NT-RL-14 / GC-RL-20):** khái niệm 1: vấn đề và ví dụ có số `L02-3-01` (NT23) → phát biểu `L02-3-02` (dòng thay số của chính ví dụ) → kết quả `L02-3-03`, `L02-3-04` (câu hỏi bước then chốt) → vận dụng `L02-3-05` (tự phân loại), `L02-3-06` (phản ví dụ trên đèn báo). Khái niệm 2: trực giác (đồ thị, tính Markov của mức nhiệt) và phát biểu `L02-3-07` → phép biến đổi `L02-3-08` → phát biểu và thay số `L02-3-09` → kiểm tra `L02-3-10`.

**Thứ tự trên deck:** `L02-3-00` → `L02-3-01` → … → `L02-3-10` (không đổi so với bản 1).

#### `L02-3-00` Tính Markov và quá trình quyết định Markov hữu hạn (điểm vào mạch 3)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-3"`, `class="strand-title"`.
- **Mặt trang:**
  - "tính Markov · biểu diễn · lịch sử · hàm động lực · MDP hữu hạn" (`p.strand-keys`)
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Ghi chú diễn giả (ý chính):** Quỹ đạo ghi mọi thứ đã xảy ra, nhưng tác tử có thể chỉ thấy một phần của trạng thái. Mạch này nêu tiêu chuẩn để một biểu diễn đủ dự báo bước sau, chứng minh lịch sử và quan sát đầy đủ đạt tiêu chuẩn, rồi viết luật của xe thành hàm động lực và gọi tên mô hình môi trường: MDP hữu hạn. Trên sơ đồ neo, mạch thuộc khối 2. **Nguồn:** ghi chú bài giảng Bài 02, §3.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** điểm vào mạch 3 (NT-RL-18; bỏ "đèn báo" khỏi khóa của dàn ý vì khóa không nêu đối tượng ví dụ); đầu vào: quỹ đạo, lịch sử; đầu ra: bảng $p$, $r(s,a)$ cho mạch 5.
- **Quyết định:** sửa (`L02-03-00`).

#### `L02-3-01` Ví dụ: đèn báo không đủ để dự báo
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Chỉ giữ đèn: cùng đèn tắt, lái nhanh, đèn sáng với xác suất 0 hoặc $\tfrac12$." (câu nối)
  - hình: `indicator-histories-slide.svg` (rộng ≥ 900 px; bản sửa: ô nhỏ bên trái vẽ lại đồ thị xe, tô hai cạnh "Mát–nhanh: ½ Mát, ½ Nóng" và "Nóng–nhanh → Quá nhiệt"; mũi tên "bắt đầu: Mát"; hai lịch sử $(0,\mathrm{ch},1,0)$ và $(0,\mathrm{nh},2,0)$, mỗi lịch sử ghi "4 thành phần"; đầu cột "lái nhanh tiếp", "P(đèn sáng)"; hai kết quả "0" và "½"; nhãn "biểu diễn: đèn"; hàng đối chứng dưới cùng "thấy mức nhiệt": "Mát → 0", "Nóng → 1"; mọi nhãn ≤ 5 âm tiết) (lệnh sửa bản 3, người vẽ hình: ghi "½, thưởng 2" trên hai cạnh Mát–nhanh và "chắc chắn, thưởng 1" trên cạnh Mát–chậm; nhãn cột trên bốn ô lịch sử "đèn · lái · thưởng · đèn"; chú thích "0: tắt", "1: sáng"; tách "M, N: đèn tắt Q: đèn sáng" thành hai phần tử <text>; nhãn dài sau sửa: 0) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: cột hẹp "xe ở" giữa lịch sử và cột P: "Mát" / "½ Nóng"; "thưởng −10" trên cạnh Nóng–nhanh)
  - "Đèn tắt ở Mát, Nóng, sáng ở Quá nhiệt."
- **Số đếm (deck_lint):** n = 25 (24 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Hai lịch sử ở bước 1 đều bắt đầu ở Mát và đều kết thúc bằng đèn tắt. Lịch sử thứ nhất là chậm với phần thưởng 1: xe chắc chắn còn ở Mát, nên nếu lái nhanh tiếp, đèn không thể sáng. Lịch sử thứ hai là nhanh với phần thưởng 2: xe ở Mát hay Nóng mỗi bên một nửa, nên lái nhanh tiếp làm đèn sáng với xác suất một nửa. Cùng đèn hiện tại, hai dự báo khác nhau. Người thấy mức nhiệt thì dự báo 0 ở Mát và 1 ở Nóng, bất kể lịch sử. Mỗi lịch sử ở bước 1 có bốn thành phần. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.3.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** ví dụ tính tay của mạch, vấn đề đứng trước định nghĩa; luật đèn trên câu nối, đại lượng cần tính và hai kết quả trên mặt trang, không chỉ trong hình (cổng NT, NT23 và TB29; xử lý v1, mục A1 mạch 3; mục 1 toàn bài); nhãn "biểu diễn: đèn" đặt khái niệm biểu diễn trước `L02-3-02` (luật ≤ 1 phần tử mới); trước: tiêu đề mạch; sau: tiêu chuẩn chung.
- **Quyết định:** thêm.

#### `L02-3-02` Tính Markov của một biểu diễn
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Cần tiêu chuẩn chung." (câu nối)
  - "**Định nghĩa.** Biểu diễn (representation) $X_t=f(H_t)$ có tính Markov (Markov property) nếu mọi lịch sử có $f(h)=f(h')$ cho"
  - hiển thị: $$\underbrace{\Pr\bigl(\tA{R_{t+1}}=r,\,X_{t+1}=x'\mid H_t=h,\,A_t=a\bigr)}_{(1)}=\underbrace{\Pr\bigl(\tA{R_{t+1}}=r,\,X_{t+1}=x'\mid H_t=h',\,A_t=a\bigr)}_{(2)}\quad\forall t,a,r,x'$$ (ghi chú cho người viết deck, không lên mặt trang: ngắt hai dòng nếu tràn ở 390 px)
  - "(1) dự báo theo $h$ · (2) theo $h'$" (`.formula-legend`)
  - "**Trực quan.** Cùng biểu diễn thì cùng dự báo."
  - hiển thị: $$\begin{aligned}&X_t=O_t,\ a=\mathrm{nh},\ \tA r=-10,\ x'=1:\\&\underbrace{\Pr(\tA{R_2}{=}{-10},O_2{=}1\mid H_1{=}(0,\mathrm{ch},1,0),\,A_1{=}\mathrm{nh})}_{(1)}=0\\&\underbrace{\Pr(\tA{R_2}{=}{-10},O_2{=}1\mid H_1{=}(0,\mathrm{nh},2,0),\,A_1{=}\mathrm{nh})}_{(2)}=\tfrac12\end{aligned}$$
- **Số đếm (deck_lint):** n = 39 (35 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Một biểu diễn là một hàm tất định của lịch sử, như "đèn cuối cùng" hay "cả lịch sử". Vế (1) là dự báo phần thưởng và biểu diễn kế tiếp khi biết lịch sử $h$; vế (2) là dự báo khi biết $h'$. Tính Markov đòi rằng mọi lịch sử khả hữu có cùng biểu diễn cho cùng dự báo, với mọi bước, mọi hành động, mọi giá trị của phần thưởng và biểu diễn kế. Công thức thứ hai thay số của `L02-3-01`: hai lịch sử cùng đèn tắt cho 0 và một nửa, nên đèn báo không có tính Markov. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.4.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** công thức trung tâm của mạch 3 (cổng NT, N1: NT31 đủ nhãn số hạng, chú giải, "Trực quan." và dòng thay số; công thức viết đủ $=r$, $=x'$, $=a$); tên tiếng Anh "representation" trên mặt trang (VP-RL-11); trước: ví dụ đèn báo; sau: hai biểu diễn luôn đạt.
- **Quyết định:** sửa (`L02-03-04`): định nghĩa trên biểu diễn của lịch sử.

#### `L02-3-03` Lịch sử và quan sát đầy đủ (full observability) có tính Markov
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "Hai biểu diễn luôn đạt." (câu nối)
  - "**Mệnh đề.** **Giả thiết:** tập quan sát, tập phần thưởng hữu hạn."
  - "**Kết luận:** (a) $X_t=H_t$ có tính Markov."
  - "(b) Quan sát đầy đủ $O_t=S_t$ cũng vậy."
  - "**Ý nghĩa:** thấy mức nhiệt là đủ." (fragment)
- **Số đếm (deck_lint):** n = 39 (37 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Giả thiết nói tập các giá trị quan sát và tập các giá trị phần thưởng hữu hạn. Phần (a): cả lịch sử luôn đủ, nhưng lịch sử ở bước $t$ có $3t+1$ thành phần và dài thêm mỗi bước. Phần (b): nếu quan sát chính là trạng thái thì quan sát hiện tại đủ, với kích thước cố định. Ở xe đua, người thấy mức nhiệt có biểu diễn Markov, nên chính sách và giá trị ghi theo mức nhiệt được. **Nguồn:** ghi chú bài giảng Bài 02, Mệnh đề 02.5.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** trang `tinh-chat` đầu tiên của bài; giả thiết viết "tập quan sát, tập phần thưởng" (xử lý v1, mục B13 mạch 3); dòng "Ý nghĩa:" nêu lý do của mạch với giá trị (mục B14 mạch 3), số $3t+1$ chuyển xuống ghi chú diễn giả và hình `L02-3-01`; tên tiếng Anh ở tiêu đề (VP-RL-11); trước: định nghĩa; sau: ý tưởng chứng minh.
- **Quyết định:** sửa (`L02-03-04`, phần mệnh đề): tách thành trang riêng.

#### `L02-3-04` Ý tưởng chứng minh: lịch sử và quan sát đầy đủ
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - "**Nhắc lại:** trạng thái và hành động đủ dự báo bước sau." (câu nối)
  - "Phần (a): cùng biểu diễn thì cùng lịch sử." (li)
  - "Phần (b): cùng quan sát thì cùng trạng thái." (li)
  - "**Câu hỏi:** đèn báo hỏng ở phần nào?"
  - "**Lời giải:** phần (b), Mát và Nóng cùng đèn tắt." (fragment)
- **Số đếm (deck_lint):** n = 48 (48 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 50 (trang "Ý tưởng chứng minh: …", luật cố định).
- **Ghi chú diễn giả (ý chính):** Dòng "Nhắc lại:" là tính chất của trạng thái từ Bài 01: biết trạng thái và hành động thì phân phối của bước sau không đổi khi biết thêm quá khứ. Phần (a): hai lịch sử cùng biểu diễn là cùng một lịch sử, nên hai vế là một xác suất. Ở phần (b), hai lịch sử có quan sát cuối giống nhau thì trạng thái cuối giống nhau, nên theo dòng nhắc lại, phân phối của bước sau cũng giống nhau. Đèn báo hỏng ở chỗ này: Mát và Nóng cùng đèn tắt, nên cùng quan sát không kéo theo cùng trạng thái. **Nguồn:** ghi chú bài giảng Bài 02, chứng minh Mệnh đề 02.5.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** TB28 Đ9 (trang ý tưởng chứng minh, trần 50, câu hỏi đúng bước then chốt); tiền đề của phần (b) lên mặt trang bằng dòng "Nhắc lại:" làm câu nối (xử lý v1, mục A8 mạch 3; mục 7 toàn bài); trước: mệnh đề; sau: bài toán nào có quan sát đầy đủ.
- **Quyết định:** thêm.

#### `L02-3-05` So sánh: quan sát đầy đủ và quan sát một phần (partial observability)
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Nhiều bài toán không có quan sát đầy đủ." (câu nối)
  - "Quan sát một phần: hai trạng thái khác nhau cho cùng quan sát."
  - "Xếp mỗi thẻ vào một nhóm."
  - hình: `full-partial-observation-slide.svg` (lớp nhãn nhóm `full-partial-observation-slide-nhom.svg`, fragment) (bản sửa; các thẻ hiện trước, nhãn nhóm "đầy đủ" / "một phần" là fragment hiện sau; thay một thẻ mê cung bằng cặp thẻ xe đua: "thấy mức nhiệt" ở nhóm đầy đủ, "chỉ thấy đèn" ở nhóm một phần; mọi nhãn tách thành phần ≤ 5 âm tiết) (lệnh sửa bản 3, người vẽ hình: sáu thẻ đã vẽ: "Mê cung: thấy tọa độ (x, y)", "Cờ vua: thấy cả bàn cờ", "Xe đua: thấy mức nhiệt", "Dota 2, CS:GO: sương mù che địch", "Robot hút bụi: cảm biến tầm gần", "Xe đua: chỉ thấy đèn"; thẻ cờ vua thêm dòng "kèm quyền nhập thành") (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: lớp `-nhom`: dưới mỗi thẻ nhóm "một phần" một nhãn hai trạng thái trùng quan sát: "Mát, Nóng: cùng tắt", "địch ẩn: cùng sương", "hai góc giống nhau")
- **Số đếm (deck_lint):** n = 28 (28 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Ở ba thẻ đầu, quan sát xác định được trạng thái, nên theo phần (b) quan sát có tính Markov. Với cờ vua, bàn cờ phải kèm lượt đi, quyền nhập thành và quyền bắt tốt qua đường, bỏ qua luật hòa do lặp lại: hai ván cùng bàn cờ, một ván vua đã đi rồi quay về, có hai tập nước hợp lệ khác nhau. Ở hai thẻ sau, sương mù hay cảm biến tầm gần làm hai trạng thái cho cùng quan sát, như Mát và Nóng cho cùng đèn tắt. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.4; bài giảng gốc tr. 27.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** vận dụng mệnh đề: các thẻ hiện trước, nhãn nhóm hiện sau, để sinh viên tự phân loại (xử lý v1, mục B11 mạch 3); cặp thẻ xe đua neo vào ví dụ chung (B12); nhãn tách ≤ 5 âm tiết (cổng NT, SVGLABEL5); trần 60 vì tiêu đề "So sánh" (quyết định điều phối viên 2026-12-24); trước: ý tưởng chứng minh; sau: cửa sổ quan sát.
- **Quyết định:** sửa (`L02-03-06`): bảng năm tình huống thành hình hai nhóm.

#### `L02-3-06` Cửa sổ quan sát trên đèn báo
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Lịch sử dài dần, cần kích thước cố định." (câu nối)
  - hình: `window-aliasing.svg` (hình mới, thay `observation-window.svg`; cửa sổ $m=2$ trên ví dụ đèn báo; dải trên: "chậm, 1, tắt", "chậm, 1, tắt" → "ở Mát", "đèn sáng: 0"; dải dưới: "nhanh, 2, tắt", "chậm, 1, tắt" → "Nóng: ¼", "đèn sáng: ¼"; khung cửa sổ bao phần chung, nhãn "cửa sổ giống nhau", "lái nhanh tiếp", "không Markov") (lệnh sửa bản 3, người vẽ hình: hình đã vẽ có hàng tiêu đề $O_0, A_0, R_1, O_1, A_1, R_2, O_2$; khung cửa sổ bao đúng "tắt │ ch, 1 │ tắt" ($O_1, A_1, R_2, O_2$) ở cả hai dải, nhãn "m = 2"; ô "nh, 2" của dải dưới nằm ngoài khung, nhãn "nhanh: ở ngoài"; dưới dải dưới ghi "Nóng: ½" sau bước đầu, "Nóng: ¼" sau bước hai) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: nhãn cũ "cửa sổ giống nhau" thay bằng nhãn khung "m = 2, kèm lái, thưởng"; dưới ô "ch, 1" của dải dưới "Nóng–chậm: ½ ở lại"; cạnh "nhanh: ở ngoài" nhãn "m lớn hơn vẫn hỏng")
  - "Cửa sổ quan sát (observation window): $m$ quan sát cuối."
  - "$m=2$, cùng cửa sổ: đèn sáng 0 hoặc $\tfrac14$."
- **Số đếm (deck_lint):** n = 28 (25 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Cửa sổ giữ $m$ quan sát gần nhất cùng các hành động và phần thưởng xen giữa, nên kích thước không đổi theo $t$. Với $m=2$, hai lịch sử "chậm rồi chậm" và "nhanh rồi chậm" có cùng cửa sổ (đèn tắt, chậm, 1, đèn tắt). Ở lịch sử đầu xe chắc chắn ở Mát; ở lịch sử sau, sau lần nhanh xe ở Nóng với xác suất một nửa, sau một lần chậm còn một phần tư. Nếu lái nhanh tiếp, đèn sáng với xác suất 0 ở lịch sử đầu và một phần tư ở lịch sử sau. Cùng cửa sổ, hai dự báo, nên cửa sổ này không có tính Markov; với $m$ bất kỳ, chỉ cần lần nhanh cuối nằm ngay trước cửa sổ. Chương trình cài cửa sổ bằng một hàng đợi độ dài $m$. **Nguồn:** ghi chú bài giảng Bài 02, Nhận xét 02.6; Bài tập 02.3 (d) của ghi chú.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** phản ví dụ dựng trên chính ví dụ đèn báo là một lần dùng lại ví dụ chung (quyết định điều phối viên 2026-12-24, TB25); số ghi trên mặt trang, không chỉ trong hình (cùng quyết định); câu mặt trang không chép ghi chú (cổng NT, N2); trước: so sánh đầy đủ và một phần; sau: luật của xe.
- **Quyết định:** thêm.

#### `L02-3-07` Hàm động lực
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "**Trực quan.** Đèn không Markov, mức nhiệt thì có: Mát–nhanh sang Nóng luôn ½, thưởng 2." (câu nối)
  - "**Định nghĩa.** Hàm động lực (dynamics function):"
  - hiển thị: $$p(\underbrace{s'}_{(1)},\underbrace{\tA r}_{(2)}\mid\underbrace{s}_{(3)},\underbrace{a}_{(4)})=\Pr\bigl(S_{t+1}=s',\ \tA{R_{t+1}}=r\mid S_t=s,\ A_t=a\bigr)\quad\forall t$$
  - "(1) trạng thái kế · (2) thưởng · (3) trạng thái · (4) hành động" (`.formula-legend`)
  - hiển thị: $$p(\mathrm N,\tA 2\mid\mathrm M,\mathrm{nh})=\tfrac12$$
- **Số đếm (deck_lint):** n = 35 (35 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Mức nhiệt có tính Markov theo mệnh đề vừa nêu, và luật của xe không đổi theo thời gian, nên xác suất của bước kế chỉ phụ thuộc trạng thái và hành động hiện tại: luật viết được thành một hàm bốn biến, dù người lái chỉ thấy đèn. Mỗi cạnh của đồ thị chuyển là một giá trị của $p$; cạnh Mát–nhanh sang Nóng cho $p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$. Bảng sáu dòng của Ví dụ 02.1 là toàn bộ hàm $p$. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.7.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** trực giác đứng trước định nghĩa: dòng "Trực quan." làm câu nối, nêu tính chất sinh ra dạng bốn biến (xử lý v1, mục A4, A5 mạch 3; mục 6 toàn bài; NT31 vẫn đủ "Trực quan."); dòng thay số bỏ nhãn "Ví dụ." (cổng NT, NT23); trước: cửa sổ; sau: hai đại lượng suy ra.
- **Quyết định:** sửa (`L02-05-08`): chuyển từ mạch lợi tức về mạch Markov, thay số trên xe đua.

#### `L02-3-08` Xác suất chuyển và phần thưởng kỳ vọng
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Hai đại lượng suy từ $p$." (câu nối)
  - "Xác suất chuyển (state-transition probability), phần thưởng kỳ vọng (expected reward):"
  - hiển thị: $$\underbrace{p(s'\mid s,a)=\textstyle\sum_{r}p(s',r\mid s,a)}_{(1)},\qquad \underbrace{\tA r(s,a)=\textstyle\sum_{s',r}\tA r\,p(s',r\mid s,a)}_{(2)}$$
  - "(1) gộp theo $r$ · (2) trung bình theo xác suất" (`.formula-legend`)
  - "Mỗi $s'$ một mức thưởng: tổng theo $r$ một số hạng."
  - bảng:

    | $(s,a)$ | $(\mathrm M,\mathrm{ch})$ | $(\mathrm M,\mathrm{nh})$ | $(\mathrm N,\mathrm{ch})$ | $(\mathrm N,\mathrm{nh})$ |
    |---|---|---|---|---|
    | $p(\mathrm M\mid s,a)$ | $1$ | $\tfrac12$ | $\tfrac12$ | $0$ |
    | $p(\mathrm N\mid s,a)$ | $0$ | $\tfrac12$ | $\tfrac12$ | $0$ |
    | $p(\mathrm Q\mid s,a)$ | $0$ | $0$ | $0$ | $1$ |
    | $\tA r(s,a)$ | $1$ | $\tA2\cdot\tfrac12+\tA2\cdot\tfrac12=2$ | $1$ | $-10$ |
- **Số đếm (deck_lint):** n = 38 (34 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Xác suất chuyển gộp mọi phần thưởng có thể đi cùng một trạng thái kế. Phần thưởng kỳ vọng là trung bình phần thưởng theo xác suất. Ở Mát–nhanh, phần thưởng 2 đi với cả hai trạng thái kế, mỗi bên xác suất một nửa: $2\cdot\tfrac12$ khi ở lại Mát cộng $2\cdot\tfrac12$ khi sang Nóng. Chữ $r$ vừa là một giá trị phần thưởng vừa là hàm $r(s,a)$; có đối số thì là hàm. Hai đại lượng đến từ một phép biến đổi: lấy tổng của $p$ theo một biến. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.7 và Ví dụ 02.5.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** nhãn (1), (2) và chú giải cho hai tổng (xử lý v1, mục A7 mạch 3); hai thuật ngữ tính là một phép biến đổi (lấy tổng của $p$), ghi ở mục 7 (cổng NT, luật ≤ 1 phần tử mới); trước: hàm động lực; sau: MDP hữu hạn.
- **Quyết định:** thêm.

#### `L02-3-09` Quá trình quyết định Markov hữu hạn (finite MDP)
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Bảng động lực mô tả môi trường." (câu nối)
  - "**Định nghĩa.** MDP hữu hạn: bộ $(\mathcal S,\mathcal A,p)$, các tập hữu hạn."
  - hiển thị: $$(\mathcal S,\mathcal A,p)=\bigl(\{\mathrm M,\mathrm N\},\ \{\mathrm{ch},\mathrm{nh}\},\ p\bigr),\qquad \mathrm Q\notin\mathcal S$$
  - hình: `mdp-observation.svg` (hình mới, quyết định điều phối viên vòng 3; khung trái "môi trường", nhãn "MDP: (S, A, p)", đồ thị ba nút M, N, Q, Q nét đôi, nhãn "kết thúc, ngoài S"; hai mũi tên sang phải: mũi tên trên "thấy mức nhiệt" tới khung tác tử "quan sát đầy đủ"; mũi tên dưới qua biểu tượng đèn, "chỉ thấy đèn", tới khung tác tử "quan sát một phần"; mọi nhãn ≤ 5 âm tiết)
  - "**Lưu ý:** MDP là của môi trường."
- **Số đếm (deck_lint):** n = 25 (24 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** MDP hữu hạn gồm tập trạng thái, tập hành động và hàm động lực, mọi tập đều hữu hạn. Xe đua theo mức nhiệt có hai trạng thái không kết thúc, hai hành động và bảng $p$ ở trang trước. MDP mô tả môi trường; việc người lái chỉ thấy đèn đổi điều tác tử quan sát được, không đổi môi trường. Khi đó tác tử đối mặt với quan sát một phần, chủ đề không đi sâu trong bài này. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.8.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** công thức hiển thị thay số bộ ba trên xe đua; câu "kể cả khi chỉ thấy đèn" thay bằng hai câu tách môi trường với quan sát (xử lý v1, mục 3 toàn bài, mục A6 mạch 3); trước: hai đại lượng; sau: câu hỏi. Bản 4: hình môi trường và quan sát `mdp-observation.svg` thay dòng "Lưu ý:" dài, trang có hình trần 30 (quyết định điều phối viên vòng 3); hình trả lời vì sao $\mathrm Q\notin\mathcal S$ ("kết thúc, ngoài S") và vì sao chỉ thấy đèn thì môi trường vẫn là MDP.
- **Quyết định:** thêm.

#### `L02-3-10` Câu hỏi: phần thưởng kỳ vọng
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** Mát–nhanh: thưởng 3 nếu sang Nóng, 2 nếu ở lại. Tính $r(\mathrm M,\mathrm{nh})$." (hộp)
  - "(A) 2 · (B) 2,5 · (C) 5"
  - "**Lời giải:** (B), $3\cdot\tfrac12+2\cdot\tfrac12=2{,}5$." (fragment)
  - "Lái chậm mãi, tổng vô hạn." (câu nối, fragment)
- **Số đếm (deck_lint):** n = 30 (28 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Xác suất của hai nhánh giữ nguyên, mỗi nhánh một nửa. Phương án A lấy phần thưởng của một nhánh. Phương án C cộng hai phần thưởng mà không nhân xác suất. Xác suất chuyển sang Nóng vẫn là một nửa, vì chỉ phần thưởng của nhánh đổi. **Nguồn:** ghi chú bài giảng Bài 02, câu hỏi tự kiểm tra §3 câu 3.
- **Mục tiêu:** 2.
- **Lý do tồn tại, liên kết:** NT33 (biến thể của luật, không hỏi lại số đã in ở `L02-3-08`); hiểu nhầm ở mục 1; lệch dàn ý (dàn ý hỏi $r(\mathrm N,\mathrm{ch})$ và $p(\mathrm N\mid\mathrm M,\mathrm{nh})$, đọc lại bảng); trước: MDP; sau: mạch 4 gộp phần thưởng.
- **Quyết định:** thêm.

### Mạch 4. Lợi tức chiết khấu (`#/4`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 9 trang, 16 phút)

**Dòng dẫn:** không có (NT-RL-18).

**Câu chuyện.** Lái chậm mãi cho tổng $1,2,3,\dots$, không dừng ở số nào, nên hai cách lái không dừng không so được; nhân phần thưởng ở bước $k$ với $(\tfrac12)^k$ thì tổng về $2$. Lợi tức chiết khấu tổng quát hóa phép nhân đó với hệ số $\gamma$ và đòi $\gamma<1$ khi lượt có thể vô hạn. Quỹ đạo mẫu dừng ở bước 4; trạng thái hấp thụ biến mọi lượt thành chuỗi vô hạn, nên một công thức dùng cho cả hai loại nhiệm vụ và $G_T=0$. Ba hình cột cho thấy $\gamma$ quyết định phần thưởng xa nặng bao nhiêu, tổng cột là $1/(1-\gamma)$; ngay sau, cùng dãy trọng số được đọc là xác suất còn chạy, nên lợi tức chiết khấu là trung bình tổng thưởng nhận được. Mệnh đề truy hồi và chặn có dòng "Trực quan." trên lái chậm mãi đứng trước và đường chứng minh ngay trong công thức; tính ngược cho $G_0=1{,}75$, kiểm bằng cộng trực tiếp và bằng chặn 20. Câu hỏi $\gamma=1$ trên quỹ đạo mẫu ($G_0=-5$) khép mạch: lượt dừng thì $\gamma=1$ vẫn dùng được.

**Chu trình khái niệm (NT-RL-14 / GC-RL-20):** vấn đề và ví dụ có số `L02-4-01` → trực giác (dòng "Trực quan." đứng trước định nghĩa) và phát biểu `L02-4-02` → phát biểu phụ trên ví dụ chung `L02-4-03` (trạng thái hấp thụ, $G_T=0$) → trực giác cho mệnh đề: tổng cột `L02-4-04`, cách đọc xác suất `L02-4-05` (bản 3 chuyển lên, quyết định điều phối viên vòng 2) → mệnh đề có "Trực quan." đứng trước `L02-4-06` → vận dụng: tính ngược `L02-4-07` (NT23) → kiểm tra `L02-4-08` ($\gamma=1$).

**Thứ tự trên deck:** `L02-4-00` → `L02-4-01` → … → `L02-4-08`. Đổi thứ tự so với bản 1 (xử lý v1, lệch trình tự 1 mạch 4; mục 8 toàn bài): trạng thái hấp thụ lên ngay sau định nghĩa. Bản 3: xác suất còn chạy lên sau hình trọng số (bản 2 `L02-4-07` → `L02-4-05`; truy hồi `L02-4-05` → `L02-4-06`; tính ngược `L02-4-06` → `L02-4-07`), nên tính ngược đi liền câu hỏi trên cùng quỹ đạo mẫu.

#### `L02-4-00` Lợi tức chiết khấu (điểm vào mạch 4)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-4"`, `class="strand-title"`.
- **Mặt trang:**
  - "hệ số chiết khấu · lợi tức chiết khấu · hệ thức truy hồi · trạng thái hấp thụ" (`p.strand-keys`)
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Ghi chú diễn giả (ý chính):** Hàm động lực cho xác suất của từng bước, nhưng dãy phần thưởng của một quỹ đạo có thể dài vô hạn. Mạch này gộp dãy đó thành một số hữu hạn bằng trọng số giảm theo cấp số nhân, rồi chỉ cách tính số đó ngược từ cuối quỹ đạo. Trên sơ đồ neo, mạch thuộc khối 3. **Nguồn:** ghi chú bài giảng Bài 02, §4.
- **Mục tiêu:** 3.
- **Lý do tồn tại, liên kết:** điểm vào mạch 4 (NT-RL-18; khóa đổi "tổng không hữu hạn" của dàn ý thành "lợi tức chiết khấu", vì khóa nêu kiến thức nắm được sau mạch); đầu vào: phần thưởng từng bước; đầu ra: $G_t$ hữu hạn cho mạch 5.
- **Quyết định:** sửa (`L02-05-00`; deck cũ gộp lợi tức với hàm giá trị trong một mạch).

#### `L02-4-01` Lái chậm mãi: tổng phần thưởng không hữu hạn
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Lái chậm mãi, $T=\infty$: tổng $1+1+1+\cdots$ vô hạn." (câu nối)
  - "Nhanh ở Mát, chậm ở Nóng: cũng vô hạn, không so được."
  - bảng (lái chậm mãi; hai hàng "trọng số", "tổng có trọng số" hiện dần cùng dòng "Hệ số chiết khấu"):

    | bước $k$ | $0$ | $1$ | $2$ | $3$ | $\to\infty$ |
    |---|---|---|---|---|---|
    | phần thưởng | $1$ | $1$ | $1$ | $1$ | |
    | trọng số $(\tfrac12)^k$ | $1$ | $\tfrac12$ | $\tfrac14$ | $\tfrac18$ | |
    | tổng | $1$ | $2$ | $3$ | $4$ | $\infty$ |
    | tổng có trọng số | $1$ | $1{,}5$ | $1{,}75$ | $1{,}875$ | $2$ |
  - "Hệ số chiết khấu (discount factor) $\tfrac12$: tổng về $\frac{1}{1-1/2}=2$." (fragment)
- **Số đếm (deck_lint):** n = 40 (26 âm tiết + 4 công thức nội dòng + 10 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Lái chậm mãi cho phần thưởng 1 ở mọi bước. Tổng thường sau $n$ bước là $n$, không dừng ở một số nào, nên hai cách lái không dừng không so được bằng tổng. Nhân phần thưởng ở bước $k$ với $(\tfrac12)^k$ thì tổng tăng dần về 2. Chữ $k$ là số bước chờ tính từ bước đầu. **Nguồn:** ghi chú bài giảng Bài 02, §4.1.
- **Mục tiêu:** 3.
- **Lý do tồn tại, liên kết:** vấn đề có số trước định nghĩa; câu nối nêu lý do cần chiết khấu (xử lý v1, mạch 4 mục L02-4-01); bảng bốn hàng tách phần thưởng, trọng số và hai tổng, chữ $k$ định nghĩa ở đầu hàng (cổng NT, TB29); trước: tiêu đề mạch; sau: định nghĩa.
- **Quyết định:** sửa (`L02-05-10`, `L02-05-12`): bảng tổng riêng trên xe đua.

#### `L02-4-02` Lợi tức chiết khấu
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Trọng số giảm dần cho tổng hữu hạn." (câu nối)
  - "**Trực quan.** Chờ thêm một bước, trọng số nhân thêm $\tB\gamma$."
  - "**Định nghĩa.** Lợi tức chiết khấu (discounted return):"
  - hiển thị: $$G_t=\sum_{k=0}^{\infty}\underbrace{\tB{\gamma^k}}_{(1)}\,\underbrace{\tA{R_{t+k+1}}}_{(2)}=\tA{R_{t+1}}+\tB\gamma\,\tA{R_{t+2}}+\tB{\gamma^2}\tA{R_{t+3}}+\cdots$$
  - "(1) trọng số · (2) phần thưởng" (`.formula-legend`)
  - hiển thị: $$\tB\gamma\in[0,1],\qquad T=\infty\ \Rightarrow\ \tB\gamma<1$$
  - "Lái chậm mãi, $\tB\gamma=\tfrac12$: $\tA1+\tfrac12\cdot\tA1+\tfrac14\cdot\tA1+\cdots=2$."
- **Số đếm (deck_lint):** n = 38 (35 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Hệ số chiết khấu $\gamma$ nằm trong đoạn $[0,1]$; khi lượt có thể không dừng, cần $\gamma<1$ để tổng hữu hạn. Phần thưởng sau $k$ bước chờ mang trọng số $\gamma^k$: mỗi bước chờ nhân thêm một thừa số $\gamma$. Dòng thay số là đúng hàng cuối của bảng trang trước. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.9.
- **Mục tiêu:** 3.
- **Lý do tồn tại, liên kết:** công thức trung tâm của mạch 4 (NT31); dòng thay số bỏ nhãn "Ví dụ." (cổng NT, NT23); "Trực quan." giải thích chữ $k$ là số bước chờ (xử lý v1, mạch 4 mục L02-4-02); trước: bảng lái chậm mãi; sau: trạng thái hấp thụ.
- **Quyết định:** sửa (`L02-05-03`): công thức có nhãn, màu `\tA`, `\tB`.

#### `L02-4-03` Trạng thái hấp thụ
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Quỹ đạo mẫu dừng ở $T=4$, công thức tổng tới ∞ cần sửa." (câu nối)
  - hình: `absorbing-state-slide.svg` (bản sửa; hai dòng thời gian cùng khung với `termination-truncation-slide.svg`: dòng trên "lượt không dừng", ô thưởng 1, 1, 1, …; dòng dưới "dừng ở T = 4", ô thưởng 2, 1, 2, −10, rồi các ô 0, 0, 0, … tô xám, nút Q có vòng tự về; ô thưởng màu `term-a`) (lệnh sửa bản 3, người vẽ hình: nhãn bên phải hai dòng "cả hai: dãy vô hạn")
  - "**Định nghĩa.** Trạng thái hấp thụ (absorbing state): trạng thái kết thúc tự về chính nó, thưởng 0."
  - hiển thị: $$\tA{R_k}=0\ \ (k>T)\ \Longrightarrow\ G_T=\sum_{k=0}^{\infty}\tB{\gamma^k}\,\tA{R_{T+k+1}}=0$$
- **Số đếm (deck_lint):** n = 30 (29 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Quỹ đạo mẫu dừng ở bước 4, còn công thức vừa định nghĩa cộng tới vô cùng. Thêm cho Quá nhiệt một vòng tự về với phần thưởng 0 thì mọi lượt đều thành chuỗi vô hạn: dòng dưới của hình có các ô 0 sau bước 4. Một công thức chung áp cho cả nhiệm vụ theo lượt và tiếp diễn, và $G_T=0$. **Nguồn:** ghi chú bài giảng Bài 02, Nhận xét 02.11 và hình kèm.
- **Mục tiêu:** 3.
- **Lý do tồn tại, liên kết:** chuyển lên ngay sau định nghĩa lợi tức, trước khi dùng $G_T=0$ ở mệnh đề và bảng tính ngược (xử lý v1, lệch trình tự 1 mạch 4; mục 8 toàn bài); hình hai dòng thời gian trên ví dụ chung; trước: định nghĩa; sau: trọng số theo $\gamma$.
- **Quyết định:** thêm.

#### `L02-4-04` Trọng số $1,\gamma,\gamma^2,\dots$
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Hệ số chiết khấu quyết định phần thưởng xa nặng bao nhiêu." (câu nối)
  - hình: `discount-weights-slide.svg` (rộng ≥ 900 px; bản sửa: ba biểu đồ cột $\gamma=0$, $\tfrac12$, $0{,}9$, $k=0\dots7$; nhãn góc "tổng = 1", "tổng = 2", "tổng = 10"; cột $k=7$ của $\gamma=0{,}9$ ghi "0,48"; nhãn "cận thị", "nhìn xa" màu chữ thường, không `term-a`; cột màu `term-b`) (lệnh sửa bản 3, người vẽ hình: thêm "⋯ →∞" cuối trục và vài cột mờ $k=8,9,\dots$; nhãn góc thành "tổng tới ∞ = 1", "= 2", "= 10"; ghi "0,008" trên cột $k=7$ của $\gamma=\tfrac12$) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: nhãn góc dạng "tổng tới ∞ = 1/(1−γ)", với số 1, 2, 10)
  - "Cận thị (myopic): $\tB\gamma=0$, chỉ tính phần thưởng kế."
  - "Nhìn xa (farsighted): $\tB\gamma$ gần 1, như $0{,}9^{7}\approx0{,}48$."
- **Số đếm (deck_lint):** n = 29 (26 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Ba biểu đồ cột vẽ trọng số $\gamma^k$ với $k$ từ 0 tới 7. Với $\gamma=0$ chỉ cột đầu khác 0. Với $\gamma=\tfrac12$ các cột là hàng trọng số của bảng lái chậm mãi, tổng bằng 2. Với $\gamma=0{,}9$ cột thứ tám còn gần một nửa, tổng các cột bằng 10. Tổng chiều cao cột là $1/(1-\gamma)$, số xuất hiện lại trong chặn của lợi tức. **Nguồn:** ghi chú bài giảng Bài 02, §4.1, hình trọng số.
- **Mục tiêu:** 3.
- **Lý do tồn tại, liên kết:** số trên mặt trang khớp hình ($0{,}9^7$ với $k\le7$; xử lý v1, mạch 4 mục L02-4-03); nhãn "tổng = …" trên hình nối sang chặn (b); màu `term-b` cho cột, chữ "cận thị", "nhìn xa" không dùng `term-a` (cổng NT, NT32); trước: trạng thái hấp thụ; sau: cách đọc xác suất `L02-4-05`.
- **Quyết định:** sửa (`L02-05-12`): hình ba giá trị $\gamma$.

#### `L02-4-05` Trọng số $\gamma^k$ như xác suất còn chạy
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Thưởng ở bước $k$ nhận được với xác suất $\tB{\gamma^k}$." (câu nối)
  - hình: `survival-process.svg` (hình mới; dãy ô bước 0, 1, 2, 3; mũi tên sang phải ghi "còn chạy γ", mũi tên xuống ghi "dừng 1−γ"; trên ô ghi xác suất còn chạy 1, γ, γ², γ³, chiều cao bằng cột trọng số của `discount-weights-slide.svg`; màu `term-b`) (lệnh sửa bản 3, người vẽ hình: thêm hàng "thưởng nhận: 1, 1, 1, 1" dưới các ô; các mũi tên "dừng 1−γ" đổ vào một ô xám "dừng, thưởng 0" như hình `absorbing-state-slide.svg`) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: ô xám ghi "dừng, thưởng 0" (không ghi Q), có vòng tự về như `absorbing-state-slide.svg`; cạnh hàng xác suất nhãn "số bước trung bình = tổng cột")
  - "Trung bình tổng thưởng nhận được bằng lợi tức chiết khấu."
  - "Lái chậm mãi, $\tB\gamma=\tfrac12$: trung bình $1+\tfrac12+\tfrac14+\cdots=2$."
- **Số đếm (deck_lint):** n = 28 (24 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Giả sử sau mỗi bước lượt dừng với xác suất $1-\gamma$, độc lập với mọi thứ khác, và khi dừng xe vào trạng thái hấp thụ với thưởng 0. Xác suất còn chạy tới bước $k$ là $\gamma^k$, nên thưởng của bước $k$ được nhận với xác suất đó. Theo tính tuyến tính của kỳ vọng, trung bình tổng phần thưởng không chiết khấu nhận được trước lúc dừng là $\sum_k\gamma^kR_{k+1}$, đúng lợi tức chiết khấu. Lái chậm mãi với $\gamma=\tfrac12$: mỗi bước nhận 1, trung bình $1+\tfrac12+\tfrac14+\cdots=2$, bằng lợi tức ở bảng đầu mạch. Cách hiểu thứ ba, lãi suất, ở ghi chú bài giảng. **Nguồn:** ghi chú bài giảng Bài 02, Nhận xét 02.11.
- **Mục tiêu:** 3.
- **Lý do tồn tại, liên kết:** bỏ mục "Tổng hữu hạn" lặp `L02-4-06` (b) và mục "Lãi suất" (để ở ghi chú bài giảng); một cách hiểu có hình và một dòng thay số trên ví dụ chung (xử lý v1, lệch trình tự 3 mạch 4); nhãn "số bước trung bình = tổng cột" làm trang thành trực giác cho chặn (b) của `L02-4-06` (quyết định điều phối viên vòng 3); trước: hình trọng số `L02-4-04`; sau: mệnh đề `L02-4-06`.
- **Quyết định:** sửa (`L02-05-10`, ưu tiên dừng): ba cách hiểu thay một.

#### `L02-4-06` Hệ thức truy hồi và chặn của lợi tức
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "Tính từng bước, không cộng chuỗi." (câu nối)
  - "**Trực quan.** Lái chậm mãi: $G_0=1+\tfrac12G_1$, $G_1=2$."
  - "**Mệnh đề.** (a) Truy hồi:"
  - hiển thị: $$G_t=\underbrace{\tA{R_{t+1}}}_{(1)}+\tB\gamma\,\underbrace{\bigl(\tA{R_{t+2}}+\tB\gamma\,\tA{R_{t+3}}+\cdots\bigr)}_{(2)\,=\,G_{t+1}},\qquad G_T=0$$
  - "(b) Nếu $\tB\gamma<1$:"
  - hiển thị: $$\lvert\tA{R_k}\rvert\le R_{\max}\ \Longrightarrow\ \lvert G_t\rvert\le R_{\max}\underbrace{\bigl(1+\tB\gamma+\tB{\gamma^2}+\cdots\bigr)}_{(3)}=\frac{R_{\max}}{1-\tB\gamma}$$
  - "(1) thưởng kế · (2) lợi tức sau · (3) tổng cột" (`.formula-legend`)
  - "**Ý nghĩa:** xe đua: $\lvert G_t\rvert\le\tfrac{\lvert\tA{-10}\rvert}{1-1/2}$, tức 20." (fragment)
- **Số đếm (deck_lint):** n = 38 (34 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Dòng "Trực quan." dùng lái chậm mãi: từ bước 1 dãy phần thưởng vẫn là 1, 1, …, nên $G_1=G_0=2$, và $G_0=1+\tfrac12G_1$ đúng. Đây là lợi tức của một quỹ đạo tất định, không phải kỳ vọng. Phần (a): nhóm mọi số hạng sau số hạng đầu, nhóm đó là lợi tức từ bước sau. Phần (b): nếu mọi phần thưởng có trị tuyệt đối không quá $R_{\max}$, mỗi số hạng không quá $R_{\max}\gamma^k$, và tổng trọng số (3) là tổng các cột của hình trọng số. Ở xe đua, phần thưởng có trị tuyệt đối lớn nhất là $-10$ khi vào Quá nhiệt, nên $R_{\max}=10$ và $10/(1-\tfrac12)=20$. **Nguồn:** ghi chú bài giảng Bài 02, Mệnh đề 02.10 và chứng minh.
- **Mục tiêu:** 3.
- **Lý do tồn tại, liên kết:** mệnh đề (a), (b) tính một phần tử mới (quyết định điều phối viên 2026-12-24); hai công thức hiển thị chứa luôn đường chứng minh, nhãn (1), (2) và chú giải (cổng NT, NT31; xử lý v1, mạch 4 mục L02-4-04); dòng "Trực quan." trên số của bảng trước phát biểu được dùng (lệch trình tự 2); $R_{\max}$ lấy từ $\lvert-10\rvert$ ở dòng "Ý nghĩa:" (cổng NT, TB29; bản chấm mạch 4, vòng 3); trước: cách đọc xác suất `L02-4-05`; sau: tính ngược.
- **Quyết định:** sửa (`L02-05-16`): thêm phần chặn.

#### `L02-4-07` Ví dụ: tính ngược lợi tức của quỹ đạo mẫu
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Tính ngược từ cuối quỹ đạo." (câu nối)
  - hình: `return-backward.svg` (lớp hiện dần `return-backward-base.svg` + `-l1` … `-l4`; bản đủ dùng để đo) (hình mới; hàng trên: M –nh, 2→ N –ch, 1→ M –nh, 2→ N –nh, −10→ Q; hàng dưới: ô $G_4=0$, $G_3$, $G_2$, $G_1$, $G_0$ hiện dần từ phải sang trái cùng các dòng bảng; mỗi mũi tên lùi ghi "×½, +R"; nhãn "γ = ½", "T = 4") (lệnh sửa bản 3, người vẽ hình: mũi tên lùi ghi "×½ rồi +R"; thêm ở bước đầu một nhánh nét đứt mờ "ở lại M, ½" (quỹ đạo khác)) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: ô $G_3$ … $G_0$ chỉ ghi tên, không ghi số (số ở bảng cùng trang), giữ ô "$G_4=0$" ở Q)
  - bảng (dòng $t=3$ … $0$ hiện dần):

    | $t$ | $\tA{R_{t+1}}$ | $G_t=\tA{R_{t+1}}+\tfrac12G_{t+1}$ |
    |---|---|---|
    | $4$ | — | $0$ |
    | $3$ | $\tA{-10}$ | $-10+\tfrac12\cdot0=-10$ |
    | $2$ | $\tA2$ | $2+\tfrac12\cdot(-10)=-3$ |
    | $1$ | $\tA1$ | $1+\tfrac12\cdot(-3)=-0{,}5$ |
    | $0$ | $\tA2$ | $2+\tfrac12\cdot(-0{,}5)=1{,}75$ |
  - "**Cách khác:** $2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=1{,}75$." (fragment)
  - "**Diễn giải:** −10 đến muộn nên chỉ góp $-1{,}25$." (fragment)
  - "Mọi $G_t$ nằm trong $[-20,20]$." (fragment)
- **Số đếm (deck_lint):** n = 23 (19 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Hình nhắc lại quỹ đạo mẫu của mạch 2 và cho thấy chiều đi ngược: bắt đầu từ $G_4=0$ ở trạng thái hấp thụ, mỗi bước lùi nhân một nửa rồi cộng phần thưởng của bước đó. Dòng "Cách khác:" cộng trực tiếp theo định nghĩa và ra cùng số. Phần thưởng $-10$ mang trọng số một phần tám nên chỉ góp $-1{,}25$. Mọi lợi tức trong bảng nằm trong chặn 20 của mệnh đề. Lỗi thường gặp: bắt đầu từ $G_4=-10$. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.7.
- **Mục tiêu:** 3.
- **Lý do tồn tại, liên kết:** ví dụ tính tay duy nhất của mạch (NT23); dải hình thay dòng chữ quỹ đạo (xử lý v1, mạch 4 mục L02-4-06); "Cách khác:" nối truy hồi với định nghĩa; dòng chặn kiểm lại (b); bản 4 giữ bảng (một phép tính một dòng, NT23), hình chỉ giữ ô $G_4=0$ ở Q để mỗi số xuất hiện một lần (bản chấm mạch 4, vòng 3); trước: mệnh đề; sau: câu hỏi.
- **Quyết định:** thêm (deck cũ tính lợi tức trên mê cung).

#### `L02-4-08` Câu hỏi: lợi tức khi $\gamma=1$
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** $\tB\gamma=1$: lợi tức $G_0$ của quỹ đạo mẫu bằng bao nhiêu?" (hộp)
  - "(A) −5 · (B) 1,75 · (C) không xác định"
  - "**Lời giải:** (A): lượt dừng ở $T=4$, $G_0=2+1+2-10$." (fragment)
  - "Cùng cách lái, lợi tức là ngẫu nhiên." (câu nối, fragment)
- **Số đếm (deck_lint):** n = 37 (33 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Với $\gamma=1$ mọi trọng số bằng 1, nên lợi tức là tổng bốn phần thưởng: $2+1+2-10=-5$. Lượt dừng ở $T=4$, nên tổng hữu hạn và $\gamma=1$ vẫn dùng được; điều kiện $\gamma<1$ chỉ cần khi lượt có thể không dừng. Phương án (B) lấy lại kết quả với $\gamma=\tfrac12$ của trang tính ngược; phương án (C) nhầm rằng $\gamma=1$ luôn làm lợi tức không xác định. Cùng chính sách nhanh ở Mát, xe có thể ở lại Mát hay sang Nóng ở bước đầu, như nhánh nét đứt của hình tính ngược, nên lợi tức của một lượt là ngẫu nhiên. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.9, Ví dụ 02.7 (quyết định điều phối viên 2026-12-24, vòng 2).
- **Mục tiêu:** 3.
- **Lý do tồn tại, liên kết:** NT33; câu nối nêu lý do cần lấy kỳ vọng ở mạch 5 (xử lý v1, mạch 4 mục L02-4-08); trước: tính ngược; sau: mạch 5.
- **Quyết định:** thêm.

### Mạch 5. Chính sách, giá trị trạng thái và giá trị hành động (`#/5`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 12 trang, 24 phút)

**Dòng dẫn:** không có (NT-RL-18).

**Câu chuyện.** Với $\gamma=\tfrac12$, luôn chậm cho lợi tức $2$ ở mọi lượt, còn nhanh ở Mát, chậm ở Nóng cho lợi tức từ $3$ tới $4$ tùy diễn biến: cùng cách lái, nhiều lợi tức, cần một con số. Bảng $\pi_1(a\mid s)$ dẫn tới định nghĩa chính sách trên trạng thái; cây hai bước cho xác suất mỗi nhánh, như $\tfrac14$. Từ cả Mát lẫn Nóng, bước sau ở Mát với xác suất $\tfrac12$, nên lợi tức trung bình từ Mát là $3{,}5$; định nghĩa $v_\pi$ đặt tên cho số đó, luôn chậm cho trường hợp một quỹ đạo. Từ Nóng chỉ phần thưởng đầu khác, $2{,}5$; chính sách tổng quát chưa tính tay được. Hai nhánh ở Mát đặt câu hỏi lệch một bước; nhánh chậm cho $2{,}75$; định nghĩa $q_\pi$ đặt tên. Phép so $3{,}5>2{,}75$ là một bước điều khiển, khác dự đoán. Câu hỏi cuối mạch hỏi $q_{\pi_1}(\mathrm N,\mathrm{nh})$.

**Chu trình khái niệm (NT-RL-14 / GC-RL-20, quyết định điều phối viên 2026-12-24):** vấn đề `L02-5-01` → ví dụ có số rồi phát biểu chính sách `L02-5-02` → trực giác (cây) `L02-5-03` → ví dụ có số `L02-5-04` → phát biểu $v_\pi$ `L02-5-05` → vận dụng `L02-5-06` → trực giác (hai nhánh) `L02-5-07` → ví dụ có số `L02-5-08` → phát biểu $q_\pi$ `L02-5-09` → vận dụng (dự đoán, điều khiển) `L02-5-10` → kiểm tra `L02-5-11`.

**Thứ tự trên deck:** `L02-5-00` → `L02-5-01` → … → `L02-5-11`. Sắp lại so với bản 1: ví dụ $v_{\pi_1}(\mathrm M)$ lên trước định nghĩa $v_\pi$; trang mê cung bỏ (quyết định điều phối viên 2026-12-24), chỗ của nó dành cho trang trực giác hai nhánh `L02-5-07`; định nghĩa $q_\pi$ sau ví dụ nhánh chậm; mã trang đổi theo.

#### `L02-5-00` Chính sách, giá trị trạng thái và giá trị hành động (điểm vào mạch 5)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-5"`, `class="strand-title"`.
- **Mặt trang:**
  - "chính sách trên trạng thái · giá trị trạng thái · giá trị hành động · dự đoán và điều khiển" (`p.strand-keys`)
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Ghi chú diễn giả (ý chính):** Lợi tức nay hữu hạn nhưng vẫn ngẫu nhiên. Mạch này cố định một cách lái, lấy kỳ vọng của lợi tức để có một số cho mỗi trạng thái và mỗi cặp trạng thái–hành động, tính các số đó trên xe đua bằng tính tuyến tính của kỳ vọng, rồi tách hai loại bài toán: tính giá trị của cách lái cho trước và tìm cách lái tốt nhất. Trên sơ đồ neo, mạch thuộc khối 3. **Nguồn:** ghi chú bài giảng Bài 02, §5.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** điểm vào mạch 5 (NT-RL-18; khóa bằng chữ, không ký hiệu); đầu vào: lợi tức, hàm động lực; đầu ra: $v_{\pi_1}$, $q_{\pi_1}$ cho mạch 6.
- **Quyết định:** sửa (`L02-04-00`, chính sách; `L02-05-05`, hàm giá trị): gộp chính sách và giá trị vào một mạch.

#### `L02-5-01` Hai cách lái từ Mát: một cách lái, nhiều lợi tức
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Một cách lái, lợi tức từ 3 tới 4." (câu nối)
  - bảng (ô "nhanh ở Mát, chậm ở Nóng" gộp ba dòng):

    | Cách lái | Dãy thưởng | Lợi tức, $\gamma=\tfrac12$ |
    |---|---|---|
    | luôn chậm | $1,1,1,\dots$ | $1\cdot2=2$ |
    | nhanh ở Mát, chậm ở Nóng | Mát mãi: $2,2,\dots$ | $2\cdot2=4$ |
    | | rồi Nóng: $2,1,1,\dots$ | $2+\tfrac12\cdot2=3$ |
    | | khác | giữa 3 và 4 |
- **Số đếm (deck_lint):** n = 30 (9 âm tiết + 0 công thức nội dòng + 21 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Luôn chậm cho một quỹ đạo duy nhất, lợi tức 2. Nhanh ở Mát, chậm ở Nóng cho nhiều quỹ đạo. Hai dòng dưới là hai trường hợp cực của cùng một cách lái: xe ở lại Mát mãi thì mỗi bước nhận 2, lợi tức 4; xe sang Nóng ngay rồi ở lại Nóng thì nhận 2 rồi 1 mãi, lợi tức 3. Mọi lượt khác cho lợi tức giữa 3 và 4. Muốn so hai cách lái cần một con số cho mỗi cách. **Nguồn:** ghi chú bài giảng Bài 02, §5, Ví dụ 02.8.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** vấn đề của mạch; đường tính 4 và 3 trong ô bảng thay "gần 4", "gần 3", ô "Cách lái" gộp ba dòng nói các dòng là các trường hợp của cùng cách lái (xử lý v1, mục 9 mạch 5, mục 17 toàn bài); trước: tiêu đề mạch; sau: chính sách.
- **Quyết định:** thêm.

#### `L02-5-02` Chính sách trên trạng thái
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Cách lái chỉ dùng trạng thái hiện tại." (câu nối)
  - bảng:

    | $\tC\pi(a\mid s)$ | chậm | nhanh |
    |---|---|---|
    | $\tC{\pi_1}$, Mát | $0$ | $1$ |
    | $\tC{\pi_1}$, Nóng | $1$ | $0$ |
    | $\tC\pi$ ngẫu nhiên, Mát | $0{,}7$ | $0{,}3$ |
  - "**Định nghĩa.** Chính sách trên trạng thái: mỗi $s$ có một phân phối trên các hành động hợp lệ $\mathcal A(s)$."
  - hiển thị: $$\tC\pi(a\mid s)\ge0,\qquad\sum_{a\in\mathcal A(s)}\tC\pi(a\mid s)=1$$
- **Số đếm (deck_lint):** n = 35 (26 âm tiết + 2 công thức nội dòng + 7 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Bảng viết $\pi_1$ thành xác suất chọn từng hành động ở từng trạng thái; mỗi dòng cộng lại bằng 1. Một chính sách ngẫu nhiên, chẳng hạn nhanh ở Mát với xác suất 0,3, chậm với 0,7, cũng là một bảng như vậy. Chính sách chỉ dùng trạng thái hiện tại, nên nó dùng được khi biểu diễn có tính Markov. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.12.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** ví dụ có số trước phát biểu: bảng $\pi_1(a\mid s)$ đứng trước "Định nghĩa." (quyết định điều phối viên 2026-12-24: trình tự NT-RL-14 / GC-RL-20; xử lý v1, điểm trừ 1 mạch 5); trước: hai cách lái; sau: xác suất quỹ đạo.
- **Quyết định:** sửa (`L02-04-01`, `L02-04-03`): gộp chính sách và chính sách tất định.

#### `L02-5-03` Xác suất của một đoạn quỹ đạo
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Lợi tức trung bình cần xác suất của từng quỹ đạo." (câu nối)
  - hình: `policy-tree.svg` (hình mới; cây hai bước từ M dưới $\pi_1$: cạnh tác tử "nhanh, 1" hoặc "chậm, 1" màu `term-c`; cạnh môi trường "½, thưởng 2" hoặc "½, thưởng 1", thưởng màu `term-a`; bốn lá $S_2$: MM, MN, NM, NN, mỗi lá "¼"; tô nhánh M → N → M) (lệnh sửa bản 3, người vẽ hình: ngoặc gom hai lá MM và NM, nhãn "$S_2$ = M: ¼ + ¼", cùng màu với ô "¼+¼" ở trang sau; các cạnh môi trường "½ về M" từ nút M và nút N tô cùng một màu)
  - hiển thị: $$\Pr_{\tC\pi}(A_0,\tA{R_1},S_1,A_1,\tA{R_2},S_2\mid S_0)=\underbrace{\tC\pi(A_0\mid S_0)}_{(1)}\,\underbrace{p(S_1,\tA{R_1}\mid S_0,A_0)}_{(2)}\,\underbrace{\tC\pi(A_1\mid S_1)}_{(1)}\,\underbrace{p(S_2,\tA{R_2}\mid S_1,A_1)}_{(2)}$$
  - "(1) tác tử chọn · (2) môi trường phản hồi" (`.formula-legend`)
  - "Nhánh tô trên cây:"
  - hiển thị: $$1\cdot\tfrac12\cdot1\cdot\tfrac12=\tfrac14$$
- **Số đếm (deck_lint):** n = 24 (24 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Mỗi lớp của cây xen một lựa chọn của tác tử và một phản hồi của môi trường, đúng thứ tự các thừa số của công thức. Dưới $\pi_1$, ở Mát tác tử chọn nhanh với xác suất 1, môi trường cho Mát hay Nóng mỗi bên một nửa. Nhánh tô Mát, Nóng, Mát có xác suất $\tfrac14$. Hai lá kết thúc ở Mát cộng lại cho $\Pr(S_2=\mathrm M)=\tfrac12$, số dùng ở trang sau. **Nguồn:** ghi chú bài giảng Bài 02, §5.1.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** hình cây hai bước thay dòng chữ của đoạn quỹ đạo (xử lý v1, mục 11 mạch 5, mục 15 toàn bài); lá $\tfrac14+\tfrac14$ nối sang bảng `L02-5-04` (điểm trừ 5 mạch 5); trước: chính sách; sau: lợi tức trung bình.
- **Quyết định:** sửa (`L02-04-07`): tích xen kẽ $\pi$ và $p$ thay tích hai hành động.

#### `L02-5-04` Ví dụ: lợi tức trung bình của $\pi_1$, trạng thái Mát
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Kỳ vọng của tổng là tổng các kỳ vọng." (câu nối)
  - "Từ Mát hay Nóng, bước sau ở Mát với xác suất $\tfrac12$."
  - bảng (cột hiện dần):

    | $k$ | $0$ | $1$ | $2$ | $\dots$ |
    |---|---|---|---|---|
    | $\Pr(S_k=\mathrm M)$ | $1$ | $\tfrac12$ | $\tfrac14+\tfrac14$ | $\dots$ |
    | $\mathbb E[\tA{R_{k+1}}]$ | $\tA r(\mathrm M,\mathrm{nh})=\tA2$ | $\tfrac12\tA r(\mathrm M,\mathrm{nh})+\tfrac12\tA r(\mathrm N,\mathrm{ch})=1{,}5$ | $1{,}5$ | $\dots$ |
    | trọng số $\tB{\gamma^k}$ | $1$ | $\tfrac12$ | $\tfrac14$ | $\dots$ |
  - hiển thị: $$\begin{aligned}\mathbb E_{\tC{\pi_1}}\bigl[G_0\mid S_0=\mathrm M\bigr]&=\mathbb E\Bigl[\sum_k\tB{\gamma^k}\tA{R_{k+1}}\Bigr]=\sum_{k}\underbrace{\tB{\gamma^k}}_{(1)}\,\underbrace{\mathbb E[\tA{R_{k+1}}]}_{(2)}\\&=2+1{,}5\cdot\bigl(\tfrac12+\tfrac14+\cdots\bigr)=3{,}5\end{aligned}$$
  - "(1) trọng số · (2) thưởng trung bình" (`.formula-legend`)
  - "**Lưu ý:** đổi được vì thưởng bị chặn, $\tB\gamma<1$."
- **Số đếm (deck_lint):** n = 39 (35 âm tiết + 2 công thức nội dòng + 2 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Lợi tức là tổng có trọng số của các phần thưởng, nên trung bình của nó là tổng có trọng số của các phần thưởng trung bình. Dưới $\pi_1$, từ Mát lái nhanh cho Mát hay Nóng mỗi bên một nửa, và từ Nóng lái chậm cũng vậy, nên từ bước 1 trở đi xe ở Mát với xác suất $\tfrac12$. Phần thưởng trung bình từ bước 1 là $\tfrac12\cdot2+\tfrac12\cdot1=1{,}5$. Lợi tức trung bình từ Mát là $2+1{,}5\cdot(\tfrac12+\tfrac14+\cdots)=3{,}5$. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.9.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** ví dụ có số trước định nghĩa $v_\pi$ (quyết định điều phối viên 2026-12-24); công thức tổng có nhãn (1), (2) cho bước then chốt (xử lý v1, mục 6 mạch 5, mục 2 toàn bài); ô $\tfrac14+\tfrac14$ nối với cây; trước: xác suất quỹ đạo; sau: định nghĩa.
- **Quyết định:** thêm.

#### `L02-5-05` Hàm giá trị trạng thái
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "**Trực quan.** Lợi tức trung bình từ $s$, quỹ đạo theo xác suất." (câu nối)
  - "**Định nghĩa.** Hàm giá trị trạng thái (state-value function):"
  - hiển thị: $$\tD{v_{\tC\pi}}(s)=\underbrace{\mathbb E_{\tC\pi}}_{(1)}\bigl[\underbrace{G_t}_{(2)}\mid\underbrace{S_t=s}_{(3)}\bigr]$$
  - "(1) theo chính sách · (2) lợi tức · (3) xuất phát, mọi bước" (`.formula-legend`)
  - "$\tD{v_{\pi_1}}(\mathrm M)=3{,}5$, hơn luôn chậm: $\tD{v_{\pi_{\mathrm{ch}}}}(\mathrm M)=2$."
- **Số đếm (deck_lint):** n = 39 (36 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Giá trị trạng thái đặt tên cho số vừa tính: lợi tức trung bình từ $s$ khi tác tử theo chính sách $\pi$. Kỳ vọng lấy theo phân phối quỹ đạo do chính sách và hàm động lực sinh ra. Với $\pi_1$, $v_{\pi_1}(\mathrm M)=3{,}5$. Luôn chậm chỉ có một quỹ đạo, nên kỳ vọng là lợi tức của quỹ đạo đó, $1+\tfrac12+\tfrac14+\cdots=2$. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.14.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** công thức trung tâm của mạch 5 (NT31); "Trực quan." đứng đầu trang làm câu nối (xử lý v1, điểm trừ 2 mạch 5); dòng thay số dùng $\pi_1$, chính sách nhiều quỹ đạo (điểm trừ 8); $\pi_{\mathrm{ch}}$ thay trang mê cung cho trường hợp một quỹ đạo (quyết định điều phối viên 2026-12-24); trước: lợi tức trung bình; sau: giá trị ở Nóng.
- **Quyết định:** sửa (`L02-05-05`): công thức có nhãn, màu `\tC`, `\tD`.

#### `L02-5-06` Ví dụ: giá trị của $\pi_1$, trạng thái Nóng
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Từ Nóng, chỉ thưởng đầu khác." (câu nối)
  - hiển thị: $$\tD{v_{\pi_1}}(\mathrm N)=\tA1+1{,}5\cdot\bigl(\tfrac12+\tfrac14+\cdots\bigr)=2{,}5$$
  - hình: `racing-values-slide.svg` (bản sửa màu: giá trị trên nút màu `term-d`, nhãn hành động nét liền/nét đứt không dùng `term-a`) (lệnh sửa bản 3, người vẽ hình: ghi "nhanh, −10" màu phần thưởng `term-a` trên cạnh nét đứt Nóng → Quá nhiệt) (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: cạnh nút Quá nhiệt ghi "0" thêm nhãn "kết thúc")
  - "**Lưu ý:** cần thưởng trung bình không đổi từ bước 1, luôn nhanh thì không."
- **Số đếm (deck_lint):** n = 21 (21 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Từ Nóng, $\pi_1$ lái chậm, phần thưởng đầu là 1 thay vì 2; từ bước 1 trở đi phân phối giống hệt khi xuất phát ở Mát. Hai giá trị chênh đúng 1. Cách tính dùng được vì xác suất ở Mát giữ $\tfrac12$ ở mọi bước; với luôn nhanh, xác suất đó đổi theo bước và cách tính này không còn gọn. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.9, hình giá trị.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** vận dụng định nghĩa ở trạng thái thứ hai; dòng "Lưu ý:" nêu giới hạn cụ thể, không nêu bài sau (quyết định điều phối viên 2026-12-24; luật cố định); màu hình theo bảng màu deck (cổng NT, NT32); trước: định nghĩa; sau: hai nhánh ở Mát.
- **Quyết định:** sửa (`L02-05-13`, mê cung giá trị): hình giá trị trên xe đua.

#### `L02-5-07` Hai nhánh ở Mát: ấn định hành động đầu
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Thử đổi $\tC{\pi_1}$ ở Mát sang chậm cần ấn định hành động đầu." (câu nối)
  - hình: `q-two-branches.svg` (hình mới; gốc M có hai nhánh: nhánh "nhanh, thưởng 2" tô, ghi "$\pi_1$ chọn"; nhánh "chậm, thưởng 1" quay về M; mỗi nhánh nối tiếp một khối "theo $\pi_1$"; $\pi_1$ màu `term-c`, thưởng màu `term-a`) (lệnh sửa bản 3, người vẽ hình: cuối nhánh nhanh ghi "3,5" màu `term-d` cạnh "$\pi_1$ chọn"; cuối nhánh chậm ghi "?")
  - "Nhánh nhanh trùng $\tC{\pi_1}$, nhánh chậm lệch một bước."
- **Số đếm (deck_lint):** n = 22 (20 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Ở Mát có hai nhánh. Nhánh nhanh là đúng lựa chọn của $\pi_1$, nên trung bình theo nhánh này là $v_{\pi_1}(\mathrm M)$. Nhánh chậm cho phần thưởng 1, giữ xe ở Mát, rồi từ đó theo $\pi_1$. Muốn biết lệch một bước khỏi $\pi_1$ được hay mất, cần một số cho nhánh chậm. **Nguồn:** ghi chú bài giảng Bài 02, §5.3.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** trực giác của $q_\pi$ bằng hình trước số và định nghĩa (xử lý v1, điểm trừ 3 và 11 mạch 5); trang thay trang mê cung, vì $\pi_{\mathrm{ch}}$ đã minh họa trường hợp một quỹ đạo (quyết định điều phối viên 2026-12-24); trước: giá trị ở Nóng; sau: tính nhánh chậm.
- **Quyết định:** thêm (thay `L02-05-13` mê cung, bỏ).

#### `L02-5-08` Ví dụ: chậm ở Mát, rồi theo $\pi_1$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Chậm giữ xe ở Mát, rồi $\tC{\pi_1}$ chọn nhanh." (câu nối)
  - bảng (hai hàng thưởng kỳ vọng thẳng cột, cột $k=0,1$ tô):

    | $k$ | $0$ | $1$ | $2$ | $3$ | $\dots$ |
    |---|---|---|---|---|---|
    | thưởng trung bình, chậm trước | $\tA1$ | $\tA2$ | $1{,}5$ | $1{,}5$ | $\dots$ |
    | thưởng trung bình, nhanh trước | $\tA2$ | $1{,}5$ | $1{,}5$ | $1{,}5$ | $\dots$ |
    | trọng số $\tB{\gamma^k}$ | $1$ | $\tfrac12$ | $\tfrac14$ | $\tfrac18$ | $\dots$ |
  - hiển thị: $$1+\tfrac12\cdot2+1{,}5\cdot\bigl(\tfrac14+\tfrac18+\cdots\bigr)=1+1+0{,}75=2{,}75\ <\ 3{,}5$$
  - "**Diễn giải:** khác ở $k=0,1$: $(1-2)+\tfrac12(2-1{,}5)=-0{,}75$." (fragment)
- **Số đếm (deck_lint):** n = 27 (12 âm tiết + 3 công thức nội dòng + 12 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Lái chậm ở Mát cho phần thưởng 1 và giữ xe ở Mát; ở bước 1, $\pi_1$ lái nhanh cho 2; từ bước 2 phân phối như khi theo $\pi_1$ từ đầu. Hai hàng chỉ khác ở cột $k=0$ và $k=1$: $(1-2)+\tfrac12(2-1{,}5)=-0{,}75$, nên nhánh chậm được $3{,}5-0{,}75=2{,}75$. Phép tính vẫn là tổng có trọng số của phần thưởng trung bình. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.11.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** ví dụ có số trước định nghĩa $q_\pi$; hai hàng thưởng thẳng cột cho thừa số $\tfrac12$ một đường tính (xử lý v1, điểm trừ 8 mạch 5); trước: hai nhánh; sau: định nghĩa $q_\pi$.
- **Quyết định:** thêm.

#### `L02-5-09` Hàm giá trị hành động
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "**Trực quan.** Làm $a$ một lần, rồi theo chính sách." (câu nối)
  - "**Định nghĩa.** Hàm giá trị hành động (action-value function):"
  - hiển thị: $$\tD{q_{\tC\pi}}(s,a)=\mathbb E_{\tC\pi}\bigl[G_t\mid S_t=s,\ \underbrace{A_t=a}_{(1)}\bigr]$$
  - "(1) hành động đầu ấn định" (`.formula-legend`)
  - "$\tD{q_{\pi_1}}(\mathrm M,\mathrm{ch})=2{,}75$, $\tD{q_{\pi_1}}(\mathrm M,\mathrm{nh})=3{,}5$, bằng $\tD{v_{\pi_1}}(\mathrm M)$."
- **Số đếm (deck_lint):** n = 29 (25 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Giá trị hành động ấn định hành động ở bước đầu, rồi theo $\pi$. Hai số vừa tính là $q_{\pi_1}(\mathrm M,\mathrm{ch})$ và $q_{\pi_1}(\mathrm M,\mathrm{nh})$. Khi hành động ấn định trùng lựa chọn của chính sách, giá trị hành động bằng giá trị trạng thái. Giá trị trạng thái để chính sách chọn hành động đầu; giá trị hành động cho biết một lựa chọn khác ở bước đầu đáng bao nhiêu. **Nguồn:** ghi chú bài giảng Bài 02, Định nghĩa 02.15.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** phát biểu sau ví dụ có số (quyết định điều phối viên 2026-12-24, trình tự NT-RL-14); nhãn ≤ 6 âm tiết, dòng "Trực quan.", bỏ ký hiệu $\pi(s)$ chưa đặt (cổng NT, NT31; xử lý v1, điểm trừ 8 mạch 5); trước: nhánh chậm; sau: dự đoán và điều khiển.
- **Quyết định:** thêm (deck cũ chỉ nêu $q$ một dòng ở `L02-05-05`).

#### `L02-5-10` Dự đoán và điều khiển
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Phép so $3{,}5>2{,}75$ đã chọn giữa hai hành động." (câu nối)
  - hình: `predict-control-racing.svg` (hình mới; hai khối: "Dự đoán": "π cho trước" → "v, q", thẻ "v(M) = 3,5", "v(N) = 2,5"; "Điều khiển": "so các chính sách" → "chính sách tốt hơn", thẻ "3,5 > 2,75", "giữ nhanh"; $v$, $q$ màu `term-d`, $\pi$ màu `term-c`) (lệnh sửa bản 3, người vẽ hình: thêm vào khối "Điều khiển" thẻ "3,5 > 2: $\pi_1$ hơn" cạnh thẻ "3,5 > 2,75"; nhãn trên mũi tên "lớn nhất", "mọi trạng thái") (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: hộp đích khối "Điều khiển" ghi "chính sách tốt nhất"; hai nhãn mũi tên đọc liền "giá trị lớn nhất", "ở mọi trạng thái"; thẻ "giữ nhanh" thành "ở Mát: giữ nhanh"; mũi tên từ "Dự đoán" sang "Điều khiển", nhãn "cấp số để so"; khối "Dự đoán" thêm thẻ "q(M, ch) = 2,75")
  - "**Nhận xét.** Dự đoán (prediction): tính giá trị của chính sách cho trước." (li)
  - "Điều khiển (control): tìm chính sách tốt nhất." (li)
- **Số đếm (deck_lint):** n = 30 (29 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Mọi số của mạch là giá trị của một chính sách cho trước: đó là bài toán dự đoán. So $3{,}5$ với $2{,}75$ ở Mát và giữ lái nhanh là một bước của bài toán điều khiển: tìm chính sách có giá trị lớn nhất. Thẻ trong hình ghi lại hai giá trị của $\pi_1$ và phép so này. **Nguồn:** ghi chú bài giảng Bài 02, Nhận xét 02.17.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** vận dụng: điều khiển gắn với phép so 2,75 và 3,5 vừa tính (xử lý v1, điểm trừ 12 mạch 5); hình hai khối thay bảng (điểm trừ 11); trước: định nghĩa $q_\pi$; sau: câu hỏi.
- **Quyết định:** sửa (`L02-05-17`).

#### `L02-5-11` Câu hỏi: giá trị của nhanh ở Nóng
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** $\tD{q_{\pi_1}}(\mathrm N,\mathrm{nh})$ bằng bao nhiêu? Đây là dự đoán hay điều khiển?" (hộp)
  - "(A) 2,5 · (B) −10 · (C) 0"
  - "**Lời giải:** (B), dự đoán: nhận −10, hết lượt, (A) là $\tD{v_{\pi_1}}(\mathrm N)$." (fragment)
  - "Thưởng có thể lệch khỏi điều cần đạt." (câu nối, fragment)
- **Số đếm (deck_lint):** n = 39 (37 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Lái nhanh ở Nóng kết thúc lượt với phần thưởng $-10$, không còn bước nào theo $\pi_1$. Phương án A lấy giá trị trạng thái Nóng, vì $\pi_1$ chọn chậm ở Nóng; nhưng $q$ ấn định hành động đầu là nhanh. Phương án C lẫn giá trị 0 của trạng thái kết thúc với $q$, quên phần thưởng của bước vào đó. Phép tính là dự đoán: tính giá trị dưới một chính sách cho trước. **Nguồn:** ghi chú bài giảng Bài 02, câu hỏi tự kiểm tra §5 câu 1.
- **Mục tiêu:** 4.
- **Lý do tồn tại, liên kết:** NT33 (phương án (A) bắt lỗi nhầm $q$ với $v$); câu nối nêu ý "đo đúng" của mạch 6 (xử lý v1, mục 14 toàn bài); trước: dự đoán và điều khiển; sau: mạch 6.
- **Quyết định:** thêm.

### Mạch 6. Thiết kế phần thưởng (`#/6`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 14 trang, 25 phút)

**Dòng dẫn:** không có (NT-RL-18).

**Câu chuyện.** Thuyền đua CoastRunners được thưởng theo điểm và học quay vòng ăn điểm thay vì về đích: tác tử làm lớn nhất đúng đại lượng được thưởng. Phần thưởng chỉ khi thắng thì đúng ý nhưng thưa, nên người thiết kế muốn sửa, và một cách sửa an toàn khi nó giữ thứ tự giữa các chính sách. Cách sửa đơn giản nhất là cộng một hằng số: khi lượt không kết thúc, mọi giá trị dịch cùng lượng (luôn chậm: từ 2 thành 0); ở xe đua, nơi Quá nhiệt kết thúc lượt, chi phí mỗi bước trên $12{,}5$ làm cố ý quá nhiệt có giá trị lớn hơn, và mệnh đề tổng quát cho thấy lượng cộng bằng $b$ nhân tổng trọng số các bước trước kết thúc. Thưởng dày hơn giúp học nhanh, nhưng thưởng khi tới gần mục tiêu phụ mà không trừ khi ra xa tạo vòng thưởng dương. Thưởng thêm dạng hiệu thế năng trừ lại khi ra xa: trên quỹ đạo luôn chậm từ Mát, tổng chiết khấu của phần thêm co lại còn $-\Phi(\mathrm M)=-1$; mệnh đề tổng quát cho $v'_\pi=v_\pi-\Phi$, áp dụng cho hai chính sách của xe đua thì thứ tự giữ nguyên. Câu hỏi cuối mạch đặt một phần thưởng thêm không có dạng hiệu. Bài tập tổng hợp robot mê cung (Bài tập 02.21) khép mạch: phần thưởng chỉ nói thoát, nên mọi độ dài đường thoát có cùng lợi tức, và hai cách sửa dùng chi phí mỗi bước hoặc chiết khấu.

**Chu trình khái niệm (NT-RL-14 / GC-RL-20, quyết định điều phối viên 2026-12-24: ví dụ có số trước phát biểu, sắp như mạch 5):**
- Cộng hằng số: vấn đề `L02-6-01`, `L02-6-02` → trực giác và trường hợp dễ có số `L02-6-03` → ví dụ có số `L02-6-04` (NT23) → phát biểu `L02-6-05`.
- Định hình theo thế năng: vấn đề `L02-6-06` (hình vòng thưởng dương) → định nghĩa và trực giác `L02-6-07` → ví dụ có số `L02-6-08` (tổng co lại, dòng thay số của $F$) → phát biểu `L02-6-09` → vận dụng `L02-6-10` → kiểm tra `L02-6-11`.
- Bài tập tổng hợp có lời giải `L02-6-12`, `L02-6-13` (TB32, NT-RL-14 bước 10).

**Thứ tự trên deck:** `L02-6-00` → `L02-6-01` → … → `L02-6-13`. Đổi mã so với bản 1: thêm `L02-6-08` (tổng co lại); mệnh đề định hình `L02-6-08` → `L02-6-09`; định hình trên xe đua `L02-6-09` → `L02-6-10`; câu hỏi `L02-6-10` → `L02-6-11`; bài tổng hợp `L02-6-11`, `L02-6-12` → `L02-6-12`, `L02-6-13`. Liên kết "Trùng trang chiếu" của Bài tập 02.21 thành `#/6/13` (đề) và `#/6/14` (lời giải); điều phối viên sửa `exercises.md` (tệp ngoài phạm vi ghi của người viết storyboard). Lệch dàn ý (10 trang, bài tổng hợp ở mạch 7): bài tập tổng hợp đặt ở cuối mạch 6 theo TB32 và NT-RL-14 bước 10 (điều phối viên chốt 2026-12-24); định hình theo thế năng chiếm bốn trang (định nghĩa, ví dụ tổng co lại, mệnh đề, vận dụng), vì một trang không chứa được công thức có nhãn, ví dụ có số, "Chứng minh." và "Trực quan." dưới trần 40 (mục 7).

#### `L02-6-00` Thiết kế phần thưởng (điểm vào mạch 6)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-6"`, `class="strand-title"`.
- **Mặt trang:**
  - "phần thưởng là đặc tả · cộng hằng số · thưởng mục tiêu phụ · định hình theo thế năng" (`p.strand-keys`)
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Ghi chú diễn giả (ý chính):** Mọi giá trị của mạch 5 đo theo phần thưởng đã cho. Thiết kế phần thưởng xét khi nào phần thưởng đo đúng điều người thiết kế muốn: cộng hằng số khi nào vô hại và khi nào đổi thứ tự, thưởng thêm khi nào tạo vòng lặp, và dạng thưởng thêm nào giữ nguyên thứ tự các chính sách. Trên sơ đồ neo, đây là khối 4. **Nguồn:** ghi chú bài giảng Bài 02, §6.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** điểm vào mạch 6 (NT-RL-18); ghi chú diễn giả không lấy tài liệu làm chủ ngữ (cổng NT v1, VP-RL-1); đầu vào: $v_\pi$, $q_\pi$ của mạch 5; đầu ra: ngưỡng chi phí, $v'_\pi=v_\pi-\Phi$.
- **Quyết định:** sửa (`L02-06-00`): bỏ hành lang đích–hố (chuyển Đọc thêm của ghi chú), dùng xe đua.

#### `L02-6-01` Ứng dụng: thuyền đua CoastRunners
- **Dữ liệu:** `data-buoc="ung-dung"`.
- **Mặt trang:**
  - "$\tD{v_{\pi_1}}(\mathrm M)=3{,}5$ chỉ đo phần thưởng đã đặt." (câu nối)
  - hình: `coastrunners-loop-slide.svg` (sửa: thêm nhãn nguồn "Clark, Amodei, 2016" ở góc dưới, ≤ 5 âm tiết)
  - "Thưởng theo điểm, thuyền quay vòng ăn điểm, không về đích."
  - "Tác tử tối ưu đúng đại lượng được thưởng."
- **Số đếm (deck_lint):** n = 27 (26 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Trong trò chơi đua thuyền CoastRunners, điểm được cộng khi thuyền chạm các mục tiêu dọc đường đua. Tác tử học quay vòng mãi trong một vũng nhỏ, chạm đi chạm lại ba mục tiêu mọc lại liên tục, và không về đích; điểm nó đạt cao hơn điểm của một lượt hoàn thành đường đua. Hình là sơ đồ vẽ lại, không phải ảnh chụp trò chơi. **Nguồn:** Clark và Amodei (2016), "Faulty reward functions in the wild", OpenAI; ghi chú bài giảng Bài 02, §6.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** vấn đề của mạch bằng một ứng dụng có nguồn (NT-RL-14 bước 3); nguồn có trên mặt trang qua nhãn hình (bản chấm mạch 6, vòng 1); dòng cuối viết lại, không chép câu ghi chú (cổng NT, N2); trước: tiêu đề mạch; sau: nguyên tắc đặt phần thưởng.
- **Quyết định:** thêm.

#### `L02-6-02` Phần thưởng đặc tả điều cần đạt, không đặc tả cách đạt
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Tác tử học điều được thưởng." (câu nối)
  - bảng:

    | Thưởng | Học được |
    |---|---|
    | thắng ván | chơi để thắng |
    | ăn quân | ăn quân, thua ván |
  - "**Lưu ý:** thưởng chỉ khi thắng thì thưa, học chậm."
  - "Sửa cho học nhanh: giữ thứ tự các chính sách."
- **Số đếm (deck_lint):** n = 40 (26 âm tiết + 0 công thức nội dòng + 14 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Theo giả thuyết phần thưởng của Bài 01, mục tiêu được mô tả bằng việc làm lớn nhất kỳ vọng của tổng phần thưởng, và mỗi cách chọn các con số định nghĩa một bài toán khác. Thưởng ăn quân dạy tác tử ăn quân cả khi mất ván. Phần thưởng chỉ khác 0 khi thắng thì đúng ý nhưng thưa: tác tử phải đi nhiều nước mới nhận được tín hiệu, nên học chậm, và người thiết kế muốn sửa. Một cách sửa giữ nguyên bài toán khi nó giữ nguyên thứ tự giá trị giữa mọi cặp chính sách ở mọi trạng thái. **Nguồn:** ghi chú bài giảng Bài 02, §6.1; Sutton và Barto (2018), §3.2, tr. 54.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** nguyên tắc rút từ ứng dụng (TB8: ý chính ở tiêu đề dạng khẳng định); hai dòng cuối nêu lý do sửa phần thưởng và tiêu chí "giữ thứ tự", nên mọi chữ "thứ tự" ở các trang sau có nghĩa (bản chấm mạch 6, vòng 1); trước: CoastRunners; sau: cách sửa đơn giản nhất.
- **Quyết định:** sửa (`L02-02-05`, giả thuyết phần thưởng; `L02-06-07`): chuyển về mạch thiết kế phần thưởng.

#### `L02-6-03` Cộng hằng số khi lượt không kết thúc
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Thưởng thưa: cộng hằng số mỗi bước." (câu nối)
  - hiển thị: $$\tA{R'_k}=\tA{R_k}+b\quad\Longrightarrow\quad G'=G+b\underbrace{\sum_{k=0}^{\infty}\tB{\gamma^k}}_{(1)}=G+\frac{b}{1-\tB\gamma}$$
  - "(1) tổng trọng số các bước" (`.formula-legend`)
  - "Không trạng thái kết thúc: mọi giá trị dịch cùng lượng, thứ tự giữ."
  - "$b=-1$, (1) bằng 2: $\tC{\pi_1}$ 3,5 thành 1,5, luôn chậm 2 thành 0." (fragment)
- **Số đếm (deck_lint):** n = 40 (38 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Hằng số âm $b=-c$ là chi phí mỗi bước. Khi quỹ đạo không bao giờ kết thúc, mọi phần thưởng của nó tăng $b$, nên lợi tức tăng $b$ nhân tổng trọng số $1/(1-\gamma)$ trên mọi quỹ đạo, và giá trị cũng vậy. Với luôn chậm, $\gamma=\tfrac12$, tổng trọng số là 2: $2+(-1)\cdot2=0$. Số 2 này quay lại ở trang sau, trong $-2c$. Mọi chính sách tăng như nhau ở mọi trạng thái, nên thứ tự không đổi. **Nguồn:** ghi chú bài giảng Bài 02, Mệnh đề 02.18(a); Sutton và Barto (2018), Bài tập 3.15.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** trực quan và trường hợp dễ có số của mệnh đề cộng hằng số (NT-RL-14: ví dụ có số trước phát biểu); nhãn (1) gọi tên tổng trọng số để `L02-6-04`, `L02-6-05` dùng lại; dòng thay số không mang nhãn "Ví dụ." (cổng NT v1), dùng $v_{\pi_{\mathrm{ch}}}=2$ của `L02-5-05`; trước: nguyên tắc; sau: khi lượt kết thúc.
- **Quyết định:** thêm.

#### `L02-6-04` Ví dụ: chi phí mỗi bước ở xe đua
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Lượt kết thúc được thì lượng cộng khác." (câu nối)
  - "Mỗi chuyển, kể cả vào Quá nhiệt, thêm $-c$."
  - "**Nhắc lại:** $\tC{\pi_1}$ chậm ở Nóng, $\tD{v_{\pi_1}}(\mathrm N)=2{,}5$, xe không dừng."
  - hiển thị: $$\begin{aligned}\tD{q'_{\pi_1}}(\mathrm N,\mathrm{ch})&=2{,}5+\frac{-c}{1-\tfrac12}=2{,}5-2c\\ \tD{q'_{\pi_1}}(\mathrm N,\mathrm{nh})&=-10-c\end{aligned}$$
  - hình: `step-penalty-threshold-slide.svg` (sửa: nhãn "chậm: trả mãi" trên đường dốc, "nhanh: trả một lần" trên đường thoải, "$c=12{,}5$" ở giao điểm, "nhanh lớn hơn" ở vùng bên phải; đường chậm nét liền, đường nhanh nét đứt, cả hai màu xanh két `term-d`, không dùng gạch `term-a`) (lệnh sửa bản 3, người vẽ hình: nhãn "quá nhiệt lợi hơn" thành "nhanh lớn hơn")
- **Số đếm (deck_lint):** n = 27 (24 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Chậm ở Nóng trùng $\pi_1$ và giữ xe trong lượt mãi, nên theo trang trước giá trị giảm $c$ nhân tổng trọng số 2, tức $2c$. Nhanh ở Nóng vào Quá nhiệt ngay, chỉ trả chi phí một lần. Hai đường thẳng cắt nhau tại $c=12{,}5$, cả hai bằng $-22{,}5$; bên phải điểm cắt, nhanh nằm trên. Với $c=13$: nhanh $-10-13=-23$, chậm $2{,}5-26=-23{,}5$. Đường của chậm dốc gấp đôi vì tổng trọng số các bước sau là 2. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.12 và hình kèm.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** ví dụ tính tay duy nhất của mạch (NT23); ngưỡng 12,5 có đường tính trên trang (hai công thức và giao điểm trên hình, TB29); nhãn hình mang cả ngưỡng lẫn lý do (bản chấm mạch 6, vòng 1); màu hình theo NT32 (cổng NT v1); trước: cộng hằng số không kết thúc; sau: mệnh đề tổng quát.
- **Quyết định:** thêm (thay `L02-06-01` … `L02-06-05`, hành lang đích–hố).

#### `L02-6-05` Cộng hằng số vào mọi phần thưởng
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "Dừng sớm, cộng ít lần." (câu nối)
  - "**Mệnh đề.** $\tB\gamma<1$, cộng $b$ đến lúc dừng:"
  - hiển thị: $$\tD{v'_{\tC\pi}}(s)=\tD{v_{\tC\pi}}(s)+b\,\underbrace{\mathbb E_{\tC\pi}\Bigl[\sum_{k=0}^{T-1}\tB{\gamma^k}\Bigm|S_0=s\Bigr]}_{(1)}$$
  - "**Chứng minh.** Cộng từng số hạng, lấy kỳ vọng." (fragment)
  - "**Ý nghĩa:** (1): 2 khi chậm ở Nóng, 1 khi nhanh, thứ tự có thể đổi khi $c>12{,}5$." (fragment)
- **Số đếm (deck_lint):** n = 40 (37 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Trên mỗi quỹ đạo, phần thưởng của $T$ chuyển trước khi kết thúc đều tăng $b$, nên lợi tức tăng $b$ nhân tổng $T$ trọng số đầu. Hai tổng bị chặn vì $\gamma<1$, nên kỳ vọng tách được. Khi quỹ đạo không kết thúc, tổng trọng số là $1/(1-\gamma)$, về lại trang cộng hằng số. Ở xe đua, chậm ở Nóng không bao giờ dừng nên (1) bằng 2; nhanh ở Nóng dừng sau một chuyển nên (1) bằng 1. Khi các chính sách có thời điểm kết thúc khác nhau, lượng cộng khác nhau: với $b=-c<0$, kết thúc sớm cắt bớt chi phí, và chính sách kết thúc sớm được lợi. **Nguồn:** ghi chú bài giảng Bài 02, Mệnh đề 02.18; Sutton và Barto (2018), Bài tập 3.16.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** TB28 ("Chứng minh." một dòng, "Ý nghĩa:" có số từ `L02-6-04`); nhãn (1) nối kỳ vọng với số 2 và 1 của ví dụ, thay chú giải riêng (cổng NT v1: nhãn cho kết luận mệnh đề; bản chấm mạch 6, vòng 1); trước: ví dụ; sau: cách sửa thứ hai.
- **Quyết định:** sửa (`L02-06-07`, khuyến khích và chế tài): thành mệnh đề có chứng minh một dòng.

#### `L02-6-06` Thưởng mục tiêu phụ và vòng thưởng dương
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Thưởng dày giúp học nhanh nhưng có thể lệch." (câu nối)
  - "**Nhận xét.** Thưởng khi tới gần mục tiêu phụ (subgoal reward), không trừ khi ra xa, tạo vòng thưởng dương."
  - hình: `subgoal-loop.svg` (mới: điểm xuất phát ở giữa, cờ đích xa bên phải; vòng tròn quanh điểm xuất phát, nửa hướng về đích tô `term-a` ghi "+", nửa ra xa nét xám ghi "0"; mũi tên vòng ghi "mỗi vòng: thưởng"; đường thẳng mờ từ xuất phát tới đích ghi "đường đúng ý"; nhãn "xe đạp" cạnh vòng) (lệnh sửa bản 3, người vẽ hình: nửa vòng "+" tô màu phần thưởng `term-a` (không xanh két); nhãn "mỗi vòng: thưởng" thành "mỗi vòng: +1"; thêm nhãn "như CoastRunners") (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: cạnh nửa vòng "+" nhãn "mục tiêu phụ: gần đích")
- **Số đếm (deck_lint):** n = 29 (29 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Xe đạp mô phỏng được thưởng khi đi về phía đích và không bị phạt khi đi ra xa, nên mỗi vòng tròn quanh điểm xuất phát cho thêm phần thưởng mà không tới đích, như thuyền CoastRunners quay vòng ăn điểm. Một robot đá bóng được thưởng khi chạm bóng học cách rung tại chỗ cạnh quả bóng. Ở xe đua, phần thưởng 2 của lái nhanh là khuyến khích, $-10$ khi quá nhiệt là chế tài; ví dụ chi phí mỗi bước cho thấy tác dụng của chế tài phụ thuộc các chi phí khác. **Nguồn:** ghi chú bài giảng Bài 02, Nhận xét 02.19; Randløv và Alstrøm (1998), theo Ng và cộng sự (1999); Russell và Norvig (2020), §22.4.4.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** vấn đề dẫn tới định hình theo thế năng; câu nối nêu lý do thêm thưởng (thưởng dày giúp học nhanh, nối với "thưa" của `L02-6-02`); vòng lặp không gian vẽ thành hình (NT30, cổng NT v1; bản chấm mạch 6, vòng 1), câu xe đạp chuyển vào nhãn hình và ghi chú diễn giả; trước: mệnh đề cộng hằng số; sau: dạng thưởng thêm không tạo vòng.
- **Quyết định:** thêm.

#### `L02-6-07` Định hình theo thế năng (potential-based shaping)
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Dạng hiệu không tạo vòng thưởng dương." (câu nối)
  - "**Định nghĩa.** $\Phi(s)$: thế năng, điểm của trạng thái, 0 khi kết thúc. Thưởng thêm:"
  - hiển thị: $$F(s,a,s')=\underbrace{\tB\gamma\,\Phi(s')}_{(1)}-\underbrace{\Phi(s)}_{(2)}$$
  - "(1) sau, chiết khấu · (2) trước" (`.formula-legend`)
  - "**Trực quan.** Lên thế năng thì cộng, xuống thì trừ."
- **Số đếm (deck_lint):** n = 38 (37 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Hàm thế năng (potential function) gán một số $\Phi(s)$ cho mỗi trạng thái, bằng 0 ở trạng thái kết thúc; phần thưởng mới của mỗi chuyển là phần thưởng gốc cộng $F$. Đi tới trạng thái có thế năng cao được cộng, đi ra khỏi nó bị trừ đúng lượng đó, sau chiết khấu một bước. Ví dụ với $\Phi(\mathrm M)=1$, $\Phi(\mathrm N)=0$: Mát sang Nóng nhận $F=-1$, Nóng về Mát nhận $\tfrac12$; cả vòng Mát–Nóng–Mát có tổng chiết khấu $-1+\tfrac12\cdot\tfrac12=-\tfrac34$, bằng $\gamma^2\Phi(\mathrm M)-\Phi(\mathrm M)$, nên đi vòng không được lợi. Giả thiết $\gamma<1$; tập trạng thái hữu hạn nên thế năng bị chặn. **Nguồn:** ghi chú bài giảng Bài 02, Mệnh đề 02.20, Ví dụ 02.13; Ng, Harada và Russell (1999).
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** công thức trung tâm của mạch (NT31: hai nhãn, chú giải, "Trực quan."; dòng thay số ở `L02-6-08`, trang kế, vì trang này đã ở trần, mục 7); câu nối dùng đúng thuật ngữ "vòng thưởng dương" của `L02-6-06` (bản chấm mạch 6, vòng 1); tên tiếng Anh "potential function" ở ghi chú diễn giả, tiêu đề đã có tên tiếng Anh của phép định hình (ngoại lệ VP-RL-11, mục 7); trước: vòng thưởng dương; sau: thưởng thêm co lại trên một quỹ đạo.
- **Quyết định:** thêm.

#### `L02-6-08` Thưởng thêm co lại trên quỹ đạo luôn chậm
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Ở lại Mát vẫn bị trừ, do chiết khấu." (câu nối)
  - "$\Phi$: Mát 1, Nóng và Quá nhiệt 0."
  - hiển thị: $$F(\mathrm M,\mathrm{ch},\mathrm M)=\tB{\tfrac12}\cdot1-1=-\tfrac12$$
  - hình: `shaping-telescoping.svg` (mới: dải năm ô theo $k=0,1,2,3,4$ của luôn chậm từ Mát; mỗi ô ghi số hạng $\gamma^kF$ dạng hiệu $\tfrac12-1$, $\tfrac14-\tfrac12$, $\tfrac18-\tfrac14$, …; hai số bằng nhau ở hai ô kề nhau gạch chéo, nối bằng cung ghi "khử nhau"; dưới dải là thanh tổng tích lũy $-\tfrac12$, $-\tfrac34$, $-\tfrac78$ tiến về vạch $-1$ ghi "$-\Phi(\mathrm M)$") (lệnh sửa bản 3, người vẽ hình: thêm ở đầu hình đồ thị xe đua thu nhỏ ghi $F$ trên năm cạnh: M→M "−½", M→N "−1", N→M "+½", N→N "0", N→Q "0") (lệnh sửa bản 4, người vẽ hình, thắng mô tả trước khi khác: thêm hàng 2: quỹ đạo mẫu M→N→M→N→Q, bốn ô $k=0..3$ ghi $\gamma^kF$ dạng hiệu "0 − 1", "¼ − 0", "0 − ¼", "0 − 0"; cặp ¼, −¼ gạch chéo, cung "khử nhau"; ô cuối "Φ(Q) = 0"; hai hàng dừng ở cùng vạch "−Φ(M)", nhãn "cùng từ Mát: cùng −1"; số tích lũy nhỏ dưới mỗi ô thay thanh tổng; trên đồ thị nhỏ nhãn cạnh M→M "−½: chiết khấu")
  - "Tổng chiết khấu tiến về $-\Phi(\mathrm M)=-1$." (fragment)
  - "Luôn chậm: lợi tức 2 thành $2-1=1$." (fragment)
- **Số đếm (deck_lint):** n = 30 (27 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Thế năng cao ở Mát thưởng việc giữ xe mát. Dưới luôn chậm, từ Mát xe ở lại Mát mãi, nên mỗi bước nhận cùng phần thêm $F(\mathrm M,\mathrm{ch},\mathrm M)=-\tfrac12$. Viết số hạng thứ $k$ dưới dạng hiệu $\gamma^{k+1}\Phi(\mathrm M)-\gamma^k\Phi(\mathrm M)$: phần dương của ô này bằng phần âm của ô sau, nên các số hạng giữa triệt tiêu và tổng đến bước $n$ là $\gamma^n\Phi(\mathrm M)-\Phi(\mathrm M)$, tiến về $-1$. Tính thẳng cũng vậy: $-\tfrac12\cdot2=-1$. Phần thưởng gốc mỗi bước là 1, nên mỗi bước nhận $\tfrac12$ và giá trị mới của luôn chậm ở Mát là 1, đúng bằng $2-\Phi(\mathrm M)$. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.13 (kiểm tra lại), chứng minh Mệnh đề 02.20.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** ví dụ có số trước phát biểu cho phần định hình (NT-RL-14, quyết định điều phối viên 2026-12-24; bản chấm mạch 6 và 7, vòng 1); dòng thay số của $F$ (cổng NT v1, mục trung bình `6-07`/`6-09`); hình vẽ bước then chốt của chứng minh (tổng co lại, vai trò của $\gamma$); là dòng thay số mở rộng của công thức trung tâm, không là ví dụ tính tay thứ hai (NT23, ví dụ của mạch là `L02-6-04`); trước: định nghĩa $F$; sau: mệnh đề cho mọi quỹ đạo.
- **Quyết định:** thêm (bản 2).

#### `L02-6-09` Định hình theo thế năng giữ thứ tự các chính sách
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "Mọi quỹ đạo đều co lại." (câu nối)
  - "**Mệnh đề.** Với $\tB\gamma<1$, mọi $\tC\pi$:"
  - hiển thị: $$\tD{v'_{\tC\pi}}(s)=\tD{v_{\tC\pi}}(s)-\underbrace{\Phi(s)}_{(1)},\qquad \tD{q'_{\tC\pi}}(s,a)=\tD{q_{\tC\pi}}(s,a)-\Phi(s)$$
  - "(1) chung cho mọi chính sách" (`.formula-legend`)
  - "**Chứng minh.** Tổng chiết khấu của $F$ co lại còn $-\Phi(S_0)$." (fragment)
  - "**Ý nghĩa:** thứ tự các chính sách giữ nguyên." (fragment)
- **Số đếm (deck_lint):** n = 38 (34 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Trên $n$ bước đầu, tổng chiết khấu của $F$ bằng $\gamma^n\Phi(S_n)-\Phi(S_0)$, như trên dải ô của trang trước. Thế năng bị chặn và $\gamma<1$, nên số hạng đầu tiến về 0. Vậy trên mọi quỹ đạo, lợi tức mới bằng lợi tức cũ trừ thế năng của trạng thái xuất phát; lấy kỳ vọng được kết luận. Ở mỗi trạng thái, thứ tự giữa các chính sách và giữa các hành động không đổi. Ng và cộng sự (1999) còn chứng minh dạng thế năng là cần; kết quả đó chỉ nêu. **Nguồn:** ghi chú bài giảng Bài 02, Mệnh đề 02.20 và chứng minh; Ng, Harada và Russell (1999).
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** TB28 ("Chứng minh." một dòng; "Ý nghĩa:" ở trang kế có số); nhãn (1) và chú giải cho kết luận mệnh đề (cổng NT v1, NT31); trước: tổng co lại trên một quỹ đạo; sau: áp dụng cho hai chính sách.
- **Quyết định:** thêm.

#### `L02-6-10` Định hình trên xe đua
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Áp dụng cho hai chính sách của xe đua." (câu nối)
  - bảng:

    | Chính sách | $\tD{v'_\pi}(\mathrm M)$ | $\tD{v'_\pi}(\mathrm N)$ |
    |---|---|---|
    | $\tC{\pi_1}$ | $3{,}5-1=2{,}5$ | $2{,}5-0=2{,}5$ |
    | $\tC{\pi_{\mathrm{ch}}}$ | $2-1=1$ | $2-0=2$ |
  - "Thứ tự hai chính sách giữ nguyên." (fragment)
  - "Định hình CoastRunners: vòng ăn điểm vẫn có giá trị lớn nhất." (fragment)
- **Số đếm (deck_lint):** n = 30 (28 âm tiết + 0 công thức nội dòng + 2 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Trừ $\Phi(\mathrm M)=1$ ở Mát và $\Phi(\mathrm N)=0$ ở Nóng. Dòng luôn chậm ở Mát khớp phép tính trực tiếp ở trang trước. $\pi_1$ vẫn hơn luôn chậm ở cả hai trạng thái, vì cả hai giá trị ở Mát giảm đúng 1 và ở Nóng không đổi. Luôn nhanh có giá trị mới $-\tfrac53$ và $-10$, cũng giảm đúng thế năng. **Nguồn:** ghi chú bài giảng Bài 02, Ví dụ 02.13.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** vận dụng mệnh đề (NT-RL-14); giá trị gốc lấy từ `L02-5-04`, `L02-5-05`, `L02-5-06`; dòng "Diễn giải:" của bản 1 chuyển lên `L02-6-08`; trước: mệnh đề; sau: câu hỏi.
- **Quyết định:** thêm.

#### `L02-6-11` Câu hỏi: thưởng khi xe từ Nóng về Mát
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** Thưởng thêm 1 khi xe từ Nóng về Mát." (hộp)
  - "Mỗi vòng Mát–Nóng–Mát thêm bao nhiêu, thứ tự còn chắc giữ?" (hộp)
  - "**Lời giải:** thêm 1, không: Mát sang Nóng không bị trừ." (fragment)
  - "Thưởng gốc sai thì sửa đặc tả." (câu nối, fragment)
- **Số đếm (deck_lint):** n = 40 (40 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Nếu phần thêm có dạng hiệu thế năng, chuyển Mát về Mát cho $\Phi(\mathrm M)(\gamma-1)=0$, nên $\Phi(\mathrm M)=0$; khi đó Nóng về Mát cho $-\Phi(\mathrm N)=1$, và Mát sang Nóng phải cho $\gamma\Phi(\mathrm N)=-\tfrac12$, khác 0. Vậy phần thêm không có dạng đó, mệnh đề không áp dụng: không có bước nào trừ lại, mỗi vòng Mát–Nóng–Mát nhận thêm 1, và chính sách cố ý đi vòng được lợi. Hai hiểu nhầm: coi mọi phần thưởng thêm đều vô hại; coi chiết khấu đủ chặn vòng lặp. Định hình đúng chỉ giữ thứ tự của phần thưởng đã có, không sửa được phần thưởng gốc sai ý như điểm số của CoastRunners. **Nguồn:** ghi chú bài giảng Bài 02, §6.3; câu hỏi ôn cuối chương, câu 3 và lời giải.
- **Mục tiêu:** 5.
- **Lý do tồn tại, liên kết:** NT33 (đòi một kết quả cụ thể, cổng NT v1), tình huống mới, không hỏi lại số của `L02-6-10`; lời giải dùng đúng tiêu chí "trừ lại khi ra xa" của `L02-6-07` (bản chấm mạch 6, vòng 1); lệch dàn ý (dàn ý hỏi lại hai giá trị của bảng định hình); trước: định hình trên xe đua; sau: bài tập tổng hợp.
- **Quyết định:** thêm.

#### `L02-6-12` Bài tập 02.21: robot chạy mê cung không tiến bộ
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "Bài toán mới, cùng khái niệm." (câu nối)
  - "Mê cung hữu hạn, chuyển tất định, ban đầu chọn đều bốn hướng." (li)
  - "Thưởng +1 khi thoát, còn lại 0, $\gamma=1$." (li)
  - "Học xong không thoát nhanh hơn." (li)
  - "**Câu hỏi:** (a) $G_0$ khi thoát sau $k$ bước?"
  - "(b) Vì sao học không cải thiện?"
  - "(c) Hai cách sửa để đường ngắn lợi tức lớn hơn."
- **Số đếm (deck_lint):** n = 60 (57 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Từ mọi ô có đường tới lối ra; đi vào tường thì đứng yên; mỗi lần chạy là một lượt, kết thúc khi robot thoát. Câu (c) đòi với mỗi cách sửa tính lợi tức của lượt thoát sau $k$ bước và của quỹ đạo không bao giờ thoát. Bài kiểm việc tính lợi tức (mục tiêu 3) và việc phát hiện phần thưởng lệch mục tiêu (mục tiêu 5). **Gợi ý:** viết dãy phần thưởng của một đường thoát dài $k$ bước, rồi tìm kỳ vọng của lợi tức dưới chính sách chọn đều ban đầu. Đề đầy đủ là Bài tập 02.21; lời giải ở trang sau. **Nguồn:** Sutton và Barto (2018), Bài tập 3.7, §3.3, tr. 56; `exercises.md`, Bài tập 02.21.
- **Mục tiêu:** 3 và 5 (mục tiêu ghi chú 4 và 6).
- **Lý do tồn tại, liên kết:** bài tập tổng hợp có lời giải trên mặt trang, ở cuối mạch nội dung cuối (CLAUDE.md của học phần, TB32, NT-RL-14 bước 10); số hiệu bài ở tiêu đề, "Câu hỏi:" mở các câu hỏi, "Gợi ý:" và năng lực được kiểm ở ghi chú diễn giả (cổng NT v1, NT24, NT-RL-10); hình mê cung không thêm vì đề không rút được xuống trần 30 của trang có hình (quyết định điều phối viên 2026-12-24); trần 60 (trang "Bài tập" không có "Lời giải:"); trước: câu hỏi mạch 6; sau: lời giải.
- **Quyết định:** sửa (`L02-07-04`): đề mới theo `exercises.md`.

#### `L02-6-13` Bài tập 02.21: lời giải
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "**Lời giải:**"
  - "(a) $G_0=1$ mọi độ dài." (fragment)
  - "(b) Chọn đều chắc thoát, đạt tối đa 1." (fragment)
  - "(c) Bỏ +1, chi phí 1 mỗi bước: $G_0=-k$." (fragment)
  - "Hoặc $\gamma<1$: $G_0=\gamma^{k-1}$." (fragment)
  - "Thưởng nói thoát, không nói thoát nhanh." (câu nối, fragment)
- **Số đếm (deck_lint):** n = 35 (31 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Câu (a): đường thoát dài $k$ có $k-1$ phần thưởng 0 rồi 1. Câu (b): lợi tức chỉ nhận 1 hay 0, nên giá trị bằng xác suất thoát; với hữu hạn ô và đường ra từ mọi ô, chọn đều thoát với xác suất 1, nên mọi chính sách thoát chắc chắn có cùng giá trị 1 và việc học không có lý do đổi. Câu (c): cách thứ nhất thay mọi phần thưởng, kể cả bước thoát, bằng $-1$; đó là chi phí mỗi bước của các trang cộng hằng số, và lượt dài trả nhiều bước hơn, nên ở đây sự phụ thuộc vào thời điểm kết thúc có lợi. Cả hai cách làm lợi tức giảm ngặt theo $k$; quỹ đạo không thoát có lợi tức $-\infty$ ở cách thứ nhất và 0 ở cách thứ hai. Kiểm tra: $\gamma=0{,}9$, đường 3 bước cho 0,81, đường 5 bước cho 0,6561. Lỗi thường gặp: dùng $\gamma^k$ thay cho $\gamma^{k-1}$. **Nguồn:** `exercises.md`, lời giải Bài tập 02.21.
- **Mục tiêu:** 3 và 5.
- **Lý do tồn tại, liên kết:** "Lời giải:" trên mặt trang, một bước một dòng, kết luận ngắn; khớp lời giải của `exercises.md` (cùng kết quả: thay phần thưởng bằng $-1$, không cộng; liên kết "Trùng trang chiếu" của Bài tập 02.21 là `#/6/13` cho đề và `#/6/14` cho lời giải); nối với mệnh đề cộng hằng số đặt ở ghi chú diễn giả vì trang đã gần trần (bản chấm mạch 6, vòng 1); câu nối cuối dẫn sang mạch 7; trước: đề; sau: mạch 7.
- **Quyết định:** sửa (`L02-07-05`).

### Mạch 7. Tổng kết (`#/7`, `data-mach="tong-ket"`, 7 trang, 7 phút)

**Dòng dẫn:** không có (NT-RL-18).

**Câu chuyện.** Sơ đồ neo cuối ghi trên năm mũi tên chuỗi giới hạn đã mở từng mạch (cùng chữ với sơ đồ ở "Nội dung"), và dưới mỗi ô điều kiện lấp giới hạn đó. Câu trả lời có điều kiện tách hai câu hỏi: mỗi cách hành động có một giá trị xác định khi biểu diễn có tính Markov, lợi tức hữu hạn và chính sách cố định; giá trị đo đúng mục tiêu chỉ khi phần thưởng đúng ý; giới hạn còn lại là chưa có cách tính tay giá trị của chính sách bất kỳ. Bảng tổng kết đặt năm kết quả với giả thiết không được bỏ. Câu hỏi tự kiểm tra, bài tập về nhà và tài liệu khép bài. Không dùng số của xe đua (TB32). Hiện dần được dùng (NT-RL-15(c)).

**Thứ tự trên deck:** `L02-7-00` → `L02-7-01` → … → `L02-7-06`. Bài tập tổng hợp ở cuối mạch 6 (`L02-6-12`, `L02-6-13`; TB32).

#### `L02-7-00` Tổng kết (điểm vào mạch 7)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-7"`, `class="strand-title"`.
- **Mặt trang:**
  - "mẫu chuyển · tính Markov · lợi tức chiết khấu · hàm giá trị · thiết kế phần thưởng" (`p.strand-keys`)
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Ghi chú diễn giả (ý chính):** Năm khái niệm ghép thành câu trả lời cho câu hỏi trung tâm. Sơ đồ neo cho thấy chỗ thiếu nào mở khối nào; câu trả lời tách điều kiện cho giá trị xác định với điều kiện cho giá trị đúng ý; bảng đặt các kết quả cạnh giả thiết không được bỏ; bốn câu hỏi tự kiểm tra dùng lại các kết quả đó trên tình huống mới. **Nguồn:** ghi chú bài giảng Bài 02, Tóm tắt chương.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** NT15 (mạch tổng kết có trang tiêu đề riêng); ghi chú diễn giả trên 40 âm tiết, chủ ngữ là kiến thức của mạch (cổng NT v1, NT-RL-18); đầu vào: mạch 1–6.
- **Quyết định:** sửa (`L02-07-00`).

#### `L02-7-01` Tổng kết: sơ đồ của bài
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - "Mỗi ô lấp giới hạn của ô trước." (câu nối)
  - hình: `chapter-structure-answer.svg` (đặc tả duy nhất, bản 4; lớp hiện dần `chapter-structure-answer-base.svg` + `-l1`; lớp `-l2` không dùng; rộng ≥ 900 px; cùng bố cục sáu ô và cùng năm nhãn mũi tên với `chapter-structure-slide.svg` của `L02-1-04`; năm mũi tên, nhãn giới hạn: Bài toán → Mẫu chuyển "có thể không dừng"; Mẫu chuyển → Tính Markov "quan sát thiếu"; Tính Markov → Lợi tức "tổng có thể vô hạn"; Lợi tức → Giá trị "lợi tức ngẫu nhiên"; Giá trị → Phần thưởng "thưởng có thể lệch"; dòng phụ dưới tên ô (kết quả, đối ứng với nhãn việc ở `L02-1-04`): Bài toán "mô tả tương tác", Mẫu chuyển "kết thúc, cắt lượt", Tính Markov "đủ để dự báo", Lợi tức "tổng chiết khấu", Giá trị "trung bình lợi tức", Phần thưởng "đặc tả mục tiêu"; hiện dần 1: hàng thẻ bo góc mở đầu bằng chữ "điều kiện", "biểu diễn Markov" dưới Tính Markov, "$\gamma<1$ hoặc luôn kết thúc" dưới Lợi tức, "chính sách cố định" dưới Giá trị, "thưởng đúng ý" dưới Phần thưởng; không ngoặc "giá trị xác định", "đo đúng mục tiêu" (sang `L02-7-02`); mọi nhãn ≤ 5 âm tiết; nhãn dài sau sửa: 0)
- **Số đếm (deck_lint):** n = 8 (8 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Đọc theo năm mũi tên. Xe có thể chạy mãi, nên bài toán được ghi thành từng mẫu chuyển. Quỹ đạo dài dần mà chỉ giữ đèn báo thì không đủ dự báo, nên cần biểu diễn có tính Markov. Lái chậm mãi cho tổng vô hạn, nên chiết khấu thành lợi tức hữu hạn, điều kiện $\gamma<1$ hoặc lượt chắc chắn kết thúc; cắt lượt không làm tổng hữu hạn. Cùng một cách lái, lợi tức là ngẫu nhiên, nên giá trị là trung bình lợi tức, và trung bình chỉ có nghĩa khi phân phối của quỹ đạo cố định, tức chính sách cố định. Giá trị khi đó xác định, nhưng phần thưởng có thể lệch, nên ô cuối hỏi phần thưởng có đặc tả đúng mục tiêu. **Nguồn:** ghi chú bài giảng Bài 02, §1, hình bốn khối; Tóm tắt chương.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** TB2, TB32 (sơ đồ neo cuối); nhãn ≤ 5 âm tiết trên khối và mũi tên được phép như Tổng kết của Bài 01 (quyết định điều phối viên 2026-12-24); câu nối khớp bốn khối, không còn "năm khái niệm" (bản chấm mạch 7, vòng 1); trước: tiêu đề mạch; sau: câu trả lời. Bản 3: năm nhãn mũi tên là chuỗi giới hạn giữa các mạch, cùng chữ với `L02-1-04` và với câu nối cuối mỗi mạch 1–5, câu nối đầu mạch 2–6 (quyết định điều phối viên, vòng 2 toàn bài); tên khối, dòng phụ "trung bình lợi tức", thẻ "hoặc kết thúc", chỗ đặt thẻ, bỏ hiện dần 2 (bản chấm mạch 7, vòng 2).
- **Quyết định:** sửa (`L02-07-01`).

#### `L02-7-02` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - "**Câu hỏi:** Một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định?" (hộp)
  - "Giá trị xác định khi biểu diễn Markov, lợi tức hữu hạn, chính sách cố định." (fragment)
  - "Giá trị đo đúng mục tiêu khi thưởng đúng ý." (fragment)
  - "Cách tính tay đã học chỉ hợp vài chính sách đặc biệt." (fragment)
- **Số đếm (deck_lint):** n = 60 (60 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Ba điều kiện đầu cho mỗi chính sách một giá trị xác định ở mỗi trạng thái: biểu diễn đủ để dự báo, chuỗi phần thưởng gộp được thành một số hữu hạn (phần thưởng bị chặn và $\gamma<1$, hoặc lượt chắc chắn dừng), và kỳ vọng lấy dưới một quy tắc cố định. Điều kiện thứ tư không cần cho sự tồn tại của giá trị, mà cho ý nghĩa của nó: thuyền đua cho thấy giá trị lớn nhất có thể đo sai điều người thiết kế muốn. Các giá trị trong bài tính tay được nhờ cấu trúc riêng của chính sách: xe ở lại một trạng thái, hay quay về sau một bước; với chính sách bất kỳ, chưa có cách tính. Đây là câu trả lời của luận điểm ở bìa, kèm điều kiện về phần thưởng. **Nguồn:** ghi chú bài giảng Bài 02, Tóm tắt chương.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** TB32, NT11 (câu trả lời định tính có điều kiện cho cả bài, không số); câu đủ chủ ngữ, vị ngữ, tách "xác định" với "đúng ý" (cổng NT v1, TB21; bản chấm mạch 7, vòng 1); dòng giới hạn ở đây vì bảng bốn cột không vừa trần 60 (quyết định điều phối viên 2026-12-24; câu không nêu tên bài sau), viết thành câu không nhãn, không dấu hai chấm (bản chấm mạch 7, vòng 2; điều phối viên chốt câu hỏi tác giả 1); hai câu "xác định", "đo đúng mục tiêu" chỉ ở trang này, sơ đồ trước không còn ngoặc; câu hỏi trong hộp là câu nối của trang; ngoại lệ `LINE20` của câu hỏi trung tâm (mục 7); trước: sơ đồ; sau: bảng kết quả.
- **Quyết định:** sửa (`L02-07-01`, `L02-07-06`): câu trả lời theo bốn điều kiện.

#### `L02-7-03` Bảng tổng kết
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - bảng (dòng hiện dần):

    | Kết quả | Giả thiết không được bỏ | Công thức |
    |---|---|---|
    | Quan sát có tính Markov | quan sát đầy đủ | $O_t=S_t$ |
    | Truy hồi, chặn khi $\gamma<1$ | thưởng bị chặn | $G_t=R_{t+1}+\gamma G_{t+1}$, $\lvert G_t\rvert\le\frac{R_{\max}}{1-\gamma}$ |
    | $v_\pi$, $q_\pi$ xác định và hữu hạn | chính sách cố định | $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ |
    | Cộng hằng số: thứ tự giữ | $\gamma<1$, không kết thúc | $R'=R+b\ \Rightarrow\ v'_\pi=v_\pi+\frac{b}{1-\gamma}$ |
    | Định hình theo $\Phi$: thứ tự giữ | $\gamma<1$, $\Phi=0$ khi kết thúc | $R'=R+F$, $F=\gamma\Phi(s')-\Phi(s)\ \Rightarrow\ v'_\pi=v_\pi-\Phi$ |
- **Số đếm (deck_lint):** n = 52 (0 âm tiết + 0 công thức nội dòng + 52 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Mỗi dòng nêu giả thiết mà thiếu nó thì kết quả sai. Quan sát đầy đủ cho một biểu diễn Markov có kích thước cố định; chỉ thấy đèn báo thì mất. Không có $\gamma<1$, lái chậm mãi cho lợi tức vô hạn; phần thưởng không bị chặn thì cận $R_{\max}/(1-\gamma)$ không có. Đổi chính sách giữa chừng thì giá trị không còn là của một chính sách; $q_\pi$ ấn định hành động đầu rồi theo $\pi$. Có trạng thái kết thúc thì lượng cộng là $b$ nhân tổng trọng số các bước trước kết thúc, nên thứ tự có thể đổi. Thưởng thêm dạng hiệu thế năng co lại còn $-\Phi$ của trạng thái đầu; thưởng thêm không có dạng đó có thể tạo vòng lặp. **Nguồn:** ghi chú bài giảng Bài 02, Tóm tắt chương.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** CLAUDE.md của học phần (bảng `Kết quả | Giả thiết không được bỏ | Công thức`, một dòng một kết quả chính); giữ ba cột vì bảng bốn cột kèm câu nối vượt trần 60 (đo thử: 60 không có câu nối; quyết định điều phối viên 2026-12-24), giới hạn đặt ở `L02-7-02`; hàng 1 ghi kết quả, không ghi định nghĩa, bỏ mũi tên nối công thức với chữ (cổng NT v1, NT18); hàng 4 có vế trái, hàng 5 có $F$ (bản chấm mạch 7, vòng 1); trước: câu trả lời; sau: câu hỏi tự kiểm tra. Bản 3: hàng 1 ghi "Quan sát có tính Markov"; ô "$v_\pi$, $q_\pi$ xác định và hữu hạn" khớp câu trả lời `L02-7-02` (điều phối viên chốt câu hỏi tác giả 2); $R'=R+b$, $R'=R+F$ cho $b$, $F$, $v'_\pi$ vai trò; "thứ tự giữ" là bảo đảm, công thức bên cạnh là lý do (mọi chính sách dịch cùng một lượng); công thức $q_\pi$ cho câu 3 của `L02-7-04` (bản chấm mạch 7, vòng 2). Bản 4: trang khung, bỏ câu nối (quyết định điều phối viên vòng 3); hàng 2 đặt $\gamma<1$ vào phần chặn (Mệnh đề 02.10(b)), hàng 4 thêm $\gamma<1$, hàng 5 "Định hình theo $\Phi$" (bản chấm mạch 7, vòng 3).
- **Quyết định:** sửa (`L02-07-06`).

#### `L02-7-04` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - "Khung hình không cho hướng bóng: có tính Markov không?" (li)
  - "Cắt lượt sau 50 bước, thưởng dương mỗi bước: $\gamma=1$ được không?" (li)
  - "Đổi hành động đầu có lợi không: so $q_\pi$ với gì?" (li)
  - "Điều hòa được thưởng mỗi lần bật máy, cần phòng mát đều: nó học gì?" (li)
- **Số đếm (deck_lint):** n = 58 (56 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Câu 1: không. Hai lịch sử có cùng khung hình cuối, bóng bay lên hoặc bay xuống, cho hai dự báo khác nhau về khung sau, như đèn báo; ghép hai khung liền nhau thì có hướng bóng (ghi chú bài giảng, Tình huống 02.1). Câu 2: không. Cắt lượt không phải kết thúc: chương trình dừng ở bước 50 nhưng nhiệm vụ vẫn tiếp diễn, nên lợi tức cần đo là tổng vô hạn của các phần thưởng dương, chỉ hữu hạn khi $\gamma<1$; lái chậm mãi với $\gamma=1$ là ví dụ. Câu 3: so $q_\pi(s,a)$ với $v_\pi(s)$, tức cần cả hai; giá trị hành động ấn định hành động đầu, giá trị trạng thái để chính sách chọn, và hai số bằng nhau khi hành động trùng chính sách. Câu 4: người thiết kế muốn phòng mát đều, nhưng phần thưởng cho việc bật máy không có dạng hiệu thế năng; bộ điều khiển có thể học tắt rồi bật liên tục, một vòng thưởng dương như thuyền quay vòng ăn điểm. Cách sửa: thưởng theo nhiệt độ phòng, hoặc dùng thưởng thêm dạng hiệu thế năng. **Nguồn:** ghi chú bài giảng Bài 02, câu hỏi ôn tập cuối chương.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** TB32 (câu khái niệm và một câu vận dụng sang tình huống mới, không số của ví dụ); mở bằng "Câu hỏi:", bỏ câu nối (cổng NT v1, NT-RL-9); câu 3 thành câu phân biệt, câu 4 nêu mục tiêu của người thiết kế (bản chấm mạch 7, vòng 1); câu hỏi sau ý chính cuối của mạch; trước: bảng tổng kết; sau: bài tập về nhà. Bản 3: câu 2 kiểm giả thiết $\gamma<1$ cùng phân biệt kết thúc với cắt lượt (mục tiêu 1), dùng 50 bước, không dùng 100 của `L02-2-07` (TB32); câu 3 hỏi so với gì, không bắt chọn một trong hai (bản chấm mạch 7, vòng 2). Bản 4: câu 1 kiểm định nghĩa trên tình huống mới (khung hình không cho hướng bóng, ghi chú Tình huống 02.1), thay câu chỉ nhắc lại điều kiện đủ.
- **Quyết định:** sửa (`L02-07-02`).

#### `L02-7-05` Bài tập về nhà
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "Mỗi bài xếp theo mạch cho kiến thức cuối nó cần." (câu nối)
  - bảng:

    | Mục | Bài tập |
    |---|---|
    | 2. Mẫu chuyển | 02.18 |
    | 3. Tính Markov, MDP hữu hạn | 02.9, 02.10, 02.19 |
    | 4. Lợi tức chiết khấu | 02.11–02.14 |
    | 5. Giá trị | 02.15, 02.16 |
    | 6. Thiết kế phần thưởng | 02.17, 02.20, 02.21 (đã chữa), 02.22, 02.23 |
  - "[Ghi chú bài giảng](…lecture-note.md…) · [Bài tập](…exercises.md…)" (liên kết trình xem)
- **Số đếm (deck_lint):** n = 39 (17 âm tiết + 0 công thức nội dòng + 22 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Bài tập 02.9–02.22 lấy từ chương 3 của Sutton và Barto; Bài tập 02.23 là định hình theo thế năng trên xe đua. Ghi chú bài giảng có thêm tám bài củng cố, 02.1–02.8, xếp theo cùng các mục. Bài 02.21 là bài tổng hợp đã giải cuối mạch 6. **Nguồn:** `exercises.md` (bảng mạch và dòng "mạch" của từng bài, bản chốt b3a850d, đọc lại 2026-12-24).
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** CLAUDE.md của học phần (bảng `Mục | Bài tập`, mỗi bài ở mạch cho kiến thức cuối nó cần, liên kết "Ghi chú bài giảng · Bài tập"); bảng khớp đủ mười lăm bài và mạch của từng bài trong `exercises.md` bản chốt (b3a850d); 02.21 ghi "(đã chữa)" (bản chấm mạch 7, vòng 1); trước: câu hỏi tự kiểm tra; sau: tài liệu.
- **Quyết định:** sửa (`L02-07-03`).

#### `L02-7-06` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`.
- **Mặt trang:**
  - "Sutton và Barto (2018). Reinforcement Learning: An Introduction, chương 3." (li)
  - "Szepesvári (2010). Algorithms for Reinforcement Learning, chương 2." (li)
  - "Ng, Harada và Russell (1999). Policy invariance under reward transformations." (li)
  - "Clark và Amodei (2016). Faulty reward functions in the wild." (li)
  - "Gymnasium 1.4.0, tài liệu thư viện." (li)
  - "Bài 03: hệ thức giữa giá trị các trạng thái kề nhau." (một dòng sang bài sau)
- **Số đếm (deck_lint):** n = 56 (56 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn hình dài); trần 60, tiêu đề hoặc trang trần 60.
- **Ghi chú diễn giả (ý chính):** Chương 3 của Sutton và Barto là nguồn chính của mẫu chuyển, lợi tức và hàm giá trị. Szepesvári cho ví dụ tồn kho. Ng, Harada và Russell chứng minh định hình theo thế năng giữ chính sách tốt nhất và dạng đó là cần. Clark và Amodei mô tả thuyền đua. Tài liệu Gymnasium 1.4.0 mô tả hàm `step` và hai cờ dừng. Russell và Norvig (2020), Mnih và cộng sự (2015), Christiano và cộng sự (2017), Krakovna và cộng sự (2020) có trong danh mục của ghi chú. Ở Bài 03, giá trị của một chính sách bất kỳ được tính bằng hệ thức giữa giá trị của các trạng thái kề nhau, gọi là phương trình Bellman. **Nguồn:** ghi chú bài giảng Bài 02, Tài liệu tham khảo.
- **Mục tiêu:** khung.
- **Lý do tồn tại, liên kết:** NT-RL-9 (một dòng sang bài sau, chỉ ở trang này); dòng Gymnasium cho ứng dụng `L02-1-08` (cổng NT v1, NT-RL-14 bước 3); dòng sang bài sau không dùng thuật ngữ chưa dạy, tên "phương trình Bellman" ở ghi chú diễn giả (cổng NT v1, TB11); trước: bài tập về nhà.
- **Quyết định:** sửa (`L02-07-07`).

## 4. Danh sách hình theo trang

Mọi hình là SVG trong `img/lec-02/` (23 hình đã vẽ, danh sách của người vẽ hình `scratchpad/lec02/hinh/danh-sach-deck.md`; tên tệp trong storyboard khớp danh sách từ bản 3); không ảnh raster. Mỗi mạch nội dung có ít nhất một hình (NT29). Số âm tiết nhãn dài đọc từ tệp SVG bằng `svg_labels` của `deck_lint.py`.

| Trang | Hình | Trạng thái (bản 3) | Ghi chú |
|---|---|---|---|
| `L02-1-04` | `chapter-structure-slide.svg` | sửa | sơ đồ neo bốn khối, thêm nhãn việc mỗi khối; rộng ≥ 900 px; nhãn dài sau sửa 0; lệnh sửa bản 3: khối 2 tách hai ô, năm nhãn giới hạn trên mũi tên, tách nhãn khối 1 |
| `L02-1-06` | `racing-mdp-slide.svg` | sửa | đồ thị chuyển, đèn cạnh nút, chú giải "hành động · xác suất · thưởng"; nét liền/đứt thay màu `term-a`; lệnh sửa bản 3: thẻ "Thấy", "Dừng" |
| `L02-1-10` | `racing-mdp-slide.svg` | dùng lại, thu nhỏ | đồ thị cạnh câu hỏi (quyết định điều phối viên vòng 3) |
| `L02-1-07` | `inventory-day.svg` | mới | dòng thời gian một ngày của bài toán tồn kho; lệnh sửa bản 3: thưởng `term-a`, thẻ "Thấy", "Dừng" |
| `L02-1-08` | `gym-step.svg` | mới | hàm `step` và bốn đầu ra, ô tương ứng của xe đua; lệnh sửa bản 3: "đèn báo", "hết 100 bước", thẻ |
| `L02-2-01` | `agent-environment-loop-slide.svg` | sửa | một bước $(\mathrm M,\mathrm{nh},2,\mathrm N)$ kèm dải thời gian; lệnh sửa bản 3: hai nhánh ½, tách nhãn |
| `L02-2-03` | `agent-boundary-slide.svg` | sửa | ba vòng; luật thưởng phía môi trường; mũi tên "biết: được", "sửa: không"; lệnh sửa bản 3: "đặt nhiệt: không", nhánh "tự nâng thưởng", tách nhãn |
| `L02-2-05` | `termination-truncation-slide.svg` | sửa | nhãn tách ≤ 5 âm tiết; nhãn dài sau sửa 0; lệnh sửa bản 3: "$t=4$", "$t=100$", "quy ước Bài 01", ✗, tách nhãn |
| `L02-3-01` | `indicator-histories-slide.svg` | sửa | rộng ≥ 900 px; ô đồ thị xe; đường tính hai xác suất (TB29); nhãn dài sau sửa 0; lệnh sửa bản 3: nhãn cạnh, nhãn cột, "0: tắt / 1: sáng", tách nhãn |
| `L02-3-05` | `full-partial-observation-slide.svg` | sửa | cặp thẻ xe đua; nhãn nhóm hiện sau; nhãn dài sau sửa 0; lệnh sửa bản 3: thẻ cờ vua "kèm quyền nhập thành" |
| `L02-3-09` | `mdp-observation.svg` | mới (bản 4) | môi trường MDP và hai cách quan sát; quyết định điều phối viên vòng 3 |
| `L02-3-06` | `window-aliasing.svg` | mới | thay `observation-window.svg`; cửa sổ $m=2$ trên đèn báo; lệnh sửa bản 3: khung "tắt │ ch, 1 │ tắt", "m = 2", "nhanh: ở ngoài", "Nóng: ½" → "¼" |
| `L02-4-03` | `absorbing-state-slide.svg` | sửa | hai dòng thời gian, trạng thái hấp thụ; lệnh sửa bản 3: "cả hai: dãy vô hạn" |
| `L02-4-04` | `discount-weights-slide.svg` | sửa | rộng ≥ 900 px; ba giá trị $\gamma$; cột `term-b`, nhãn không `term-a`; lệnh sửa bản 3: "⋯ →∞", cột mờ, "tổng tới ∞" |
| `L02-4-07` | `return-backward.svg` | mới | tính ngược $G_4\to G_0$; lệnh sửa bản 3: nhánh mờ "ở lại M, ½" |
| `L02-4-05` | `survival-process.svg` | mới | xác suất còn chạy $\gamma^k$; lệnh sửa bản 3: hàng "thưởng nhận", ô xám "Q, thưởng 0" |
| `L02-5-03` | `policy-tree.svg` | mới | cây hai bước dưới $\pi_1$; lệnh sửa bản 3: ngoặc "$S_2$ = M: ¼ + ¼", tô cạnh "½ về M" |
| `L02-5-06` | `racing-values-slide.svg` | sửa màu | giá trị trên nút `term-d`; lệnh sửa bản 3: "nhanh, −10" `term-a` |
| `L02-5-07` | `q-two-branches.svg` | mới | hai nhánh ở Mát, mỗi nhánh rồi theo $\pi_1$; lệnh sửa bản 3: "3,5" và "?" |
| `L02-5-10` | `predict-control-racing.svg` | mới | dự đoán và điều khiển trên xe đua; lệnh sửa bản 3: thẻ "3,5 > 2", nhãn "lớn nhất", "mọi trạng thái" |
| `L02-6-01` | `coastrunners-loop-slide.svg` | sửa | sơ đồ vẽ lại, không ảnh chụp; thêm nhãn nguồn |
| `L02-6-04` | `step-penalty-threshold-slide.svg` | sửa | hai đường thẳng, giao tại $c=12{,}5$; bốn nhãn mới; nét liền/đứt, `term-d`; lệnh sửa bản 3: "nhanh lớn hơn" |
| `L02-6-06` | `subgoal-loop.svg` | mới | vòng thưởng dương của xe đạp; lệnh sửa bản 3: "+" màu `term-a`, "mỗi vòng: +1", "như CoastRunners" |
| `L02-6-08` | `shaping-telescoping.svg` | mới | tổng co lại của $F$ trên luôn chậm; lệnh sửa bản 3: đồ thị nhỏ có $F$ trên năm cạnh |
| `L02-7-01` | `chapter-structure-answer.svg` | mới | sơ đồ neo cuối có nhãn chỗ thiếu và thẻ điều kiện (quyết định điều phối viên 2026-12-24); lệnh sửa bản 3: khối 2 tách hai ô, năm nhãn giới hạn như `L02-1-04`, dòng phụ dưới ô, "$\gamma<1$ hoặc kết thúc", chỗ đặt thẻ, bỏ hiện dần 2, tách nhãn khối 1 |

Bỏ khỏi deck ở bản 2: `source-maze-values.svg` (trang mê cung bỏ, thay bằng `L02-5-07` hai nhánh), `observation-window.svg` (thay bằng `window-aliasing.svg`). Mô tả thành phần và số của từng hình nằm ở dòng "hình:" trong "Mặt trang" của trang đó; người vẽ hình làm theo dòng đó. Mã trang đổi so với bản 1: mạch 1, 2, 4, 5 theo bảng đổi mã ở `scratchpad/lec02/sb/xu-ly-v1.md`; mạch 6 từ `L02-6-08` trở đi tăng một.

Không dùng trên deck: `chapter-structure-2.svg`, `chapter-structure-3.svg`, `chapter-structure-4.svg` (NT-RL-18 cấm hình trên trang tiêu đề mạch; mục 7, lệch 3). Hình của deck cũ (mê cung đích–hố, ngưỡng hành lang) không dùng; ghi chú bản 2 đã chuyển hành lang đích–hố sang Đọc thêm.

## 5. Số trang và thời gian

| Mạch | Trang | Phút | Ghi chú |
|---|---|---|---|
| 1 | 10 | 14 | khung NT11, hai ứng dụng, câu hỏi |
| 2 | 8 | 13 | một ví dụ tính tay |
| 3 | 11 | 21 | một mệnh đề có trang ý tưởng chứng minh |
| 4 | 9 | 16 | tính ngược lợi tức |
| 5 | 12 | 24 | ví dụ tính tay ba trang; trang mê cung bỏ, thay bằng hai nhánh ở Mát |
| 6 | 14 | 25 | định hình bốn trang: định nghĩa, tổng co lại, mệnh đề, vận dụng; bài tập tổng hợp hai trang ở cuối mạch (TB32) |
| 7 | 7 | 7 | sơ đồ, câu trả lời, bảng, câu hỏi tự kiểm tra, bài về nhà, tài liệu |
| **Cộng** | **71** | **120** | ≤ 72 trang (NT-RL-15); 30 phút còn lại của ba tiết cho bài tập |

## 6. Bảng mật độ

Đo bằng `dem_mat_do.py` trên storyboard bản 4 (2026-12-24). Cột: âm tiết ngoài KaTeX (a), công thức nội dòng (b), chữ trong ô bảng (c), âm tiết nhãn hình dài hơn 5 âm tiết (d), đọc từ tệp SVG đã vẽ; sáu hình có lệnh tách nhãn ở bản 3 (`chapter-structure-slide.svg`, `agent-environment-loop-slide.svg`, `agent-boundary-slide.svg`, `termination-truncation-slide.svg`, `indicator-histories-slide.svg`, `chapter-structure-answer.svg`) tính (d) = 0 theo bản sau sửa. Bìa và trang tiêu đề mạch không tính. 71 trang, 64 trang đếm, trung vị 30 (≤ 30), 33 trang ≤ 30, lớn nhất 60. Mọi trang trong trần (`L02-3-04` 48/50, trang "Ý tưởng chứng minh"). Số đo trên deck sẽ lệch vài đơn vị (dấu câu, chữ trong thẻ); người viết deck đo lại bằng `deck_lint.py`.

| Trang | Tiêu đề | n | a + b + c + d | Trần |
|---|---|---|---|---|
| `L02-1-02` | Tiên quyết và quy ước | 30 | 29 + 1 + 0 + 0 | 40 |
| `L02-1-03` | Mục tiêu học tập | 54 | 53 + 1 + 0 + 0 | 60 |
| `L02-1-04` | Nội dung | 41 | 41 + 0 + 0 + 0 | 60 (hình) |
| `L02-1-05` | Bài toán: mô tả xe đua để mỗi cách lái có một giá trị | 30 | 9 + 0 + 21 + 0 | 40 |
| `L02-1-06` | Ví dụ: xe đua ba trạng thái | 18 | 18 + 0 + 0 + 0 | 30 (hình) |
| `L02-1-07` | Ứng dụng: quản lý tồn kho | 28 | 28 + 0 + 0 + 0 | 30 (hình) |
| `L02-1-08` | Ứng dụng: môi trường mô phỏng Gymnasium | 23 | 23 + 0 + 0 + 0 | 30 (hình) |
| `L02-1-09` | Vấn đề trung tâm | 22 | 22 + 0 + 0 + 0 | 40 |
| `L02-1-10` | Câu hỏi: khi nào xe đua chạy mãi | 30 | 30 + 0 + 0 + 0 | 30 (hình) |
| `L02-2-01` | Một bước tương tác của xe đua | 23 | 22 + 1 + 0 + 0 | 30 (hình) |
| `L02-2-02` | Mẫu chuyển | 40 | 37 + 3 + 0 + 0 | 40 |
| `L02-2-03` | Ranh giới tác tử–môi trường | 29 | 28 + 1 + 0 + 0 | 30 (hình) |
| `L02-2-04` | Ví dụ: một quỹ đạo của xe đua | 30 | 25 + 1 + 4 + 0 | 40 |
| `L02-2-05` | Kết thúc và cắt lượt | 30 | 29 + 1 + 0 + 0 | 30 (hình) |
| `L02-2-06` | Nhiệm vụ theo lượt và nhiệm vụ tiếp diễn | 37 | 29 + 0 + 8 + 0 | 40 |
| `L02-2-07` | Câu hỏi: kết thúc hay cắt lượt | 40 | 38 + 2 + 0 + 0 | 40 |
| `L02-3-01` | Ví dụ: đèn báo không đủ để dự báo | 25 | 24 + 1 + 0 + 0 | 30 (hình) |
| `L02-3-02` | Tính Markov của một biểu diễn | 39 | 35 + 4 + 0 + 0 | 40 |
| `L02-3-03` | Lịch sử và quan sát đầy đủ (full observability) có tính Markov | 39 | 37 + 2 + 0 + 0 | 40 |
| `L02-3-04` | Ý tưởng chứng minh: lịch sử và quan sát đầy đủ | 48 | 48 + 0 + 0 + 0 | 50 |
| `L02-3-05` | So sánh: quan sát đầy đủ và quan sát một phần (partial observability) | 28 | 28 + 0 + 0 + 0 | 60 (hình) |
| `L02-3-06` | Cửa sổ quan sát trên đèn báo | 28 | 25 + 3 + 0 + 0 | 30 (hình) |
| `L02-3-07` | Hàm động lực | 35 | 35 + 0 + 0 + 0 | 40 |
| `L02-3-08` | Xác suất chuyển và phần thưởng kỳ vọng | 38 | 34 + 4 + 0 + 0 | 40 |
| `L02-3-09` | Quá trình quyết định Markov hữu hạn (finite MDP) | 25 | 24 + 1 + 0 + 0 | 30 (hình) |
| `L02-3-10` | Câu hỏi: phần thưởng kỳ vọng | 30 | 28 + 2 + 0 + 0 | 40 |
| `L02-4-01` | Lái chậm mãi: tổng phần thưởng không hữu hạn | 40 | 26 + 4 + 10 + 0 | 40 |
| `L02-4-02` | Lợi tức chiết khấu | 38 | 35 + 3 + 0 + 0 | 40 |
| `L02-4-03` | Trạng thái hấp thụ | 30 | 29 + 1 + 0 + 0 | 30 (hình) |
| `L02-4-04` | Trọng số $1,\gamma,\gamma^2,\dots$ | 29 | 26 + 3 + 0 + 0 | 30 (hình) |
| `L02-4-05` | Trọng số $\gamma^k$ như xác suất còn chạy | 28 | 24 + 4 + 0 + 0 | 30 (hình) |
| `L02-4-06` | Hệ thức truy hồi và chặn của lợi tức | 38 | 34 + 4 + 0 + 0 | 40 |
| `L02-4-07` | Ví dụ: tính ngược lợi tức của quỹ đạo mẫu | 23 | 19 + 4 + 0 + 0 | 30 (hình) |
| `L02-4-08` | Câu hỏi: lợi tức khi $\gamma=1$ | 37 | 33 + 4 + 0 + 0 | 40 |
| `L02-5-01` | Hai cách lái từ Mát: một cách lái, nhiều lợi tức | 30 | 9 + 0 + 21 + 0 | 40 |
| `L02-5-02` | Chính sách trên trạng thái | 35 | 26 + 2 + 7 + 0 | 40 |
| `L02-5-03` | Xác suất của một đoạn quỹ đạo | 24 | 24 + 0 + 0 + 0 | 30 (hình) |
| `L02-5-04` | Ví dụ: lợi tức trung bình của $\pi_1$, trạng thái Mát | 39 | 35 + 2 + 2 + 0 | 40 |
| `L02-5-05` | Hàm giá trị trạng thái | 39 | 36 + 3 + 0 + 0 | 40 |
| `L02-5-06` | Ví dụ: giá trị của $\pi_1$, trạng thái Nóng | 21 | 21 + 0 + 0 + 0 | 30 (hình) |
| `L02-5-07` | Hai nhánh ở Mát: ấn định hành động đầu | 22 | 20 + 2 + 0 + 0 | 30 (hình) |
| `L02-5-08` | Ví dụ: chậm ở Mát, rồi theo $\pi_1$ | 27 | 12 + 3 + 12 + 0 | 40 |
| `L02-5-09` | Hàm giá trị hành động | 29 | 25 + 4 + 0 + 0 | 40 |
| `L02-5-10` | Dự đoán và điều khiển | 30 | 29 + 1 + 0 + 0 | 30 (hình) |
| `L02-5-11` | Câu hỏi: giá trị của nhanh ở Nóng | 39 | 37 + 2 + 0 + 0 | 40 |
| `L02-6-01` | Ứng dụng: thuyền đua CoastRunners | 27 | 26 + 1 + 0 + 0 | 30 (hình) |
| `L02-6-02` | Phần thưởng đặc tả điều cần đạt, không đặc tả cách đạt | 40 | 26 + 0 + 14 + 0 | 40 |
| `L02-6-03` | Cộng hằng số khi lượt không kết thúc | 40 | 38 + 2 + 0 + 0 | 40 |
| `L02-6-04` | Ví dụ: chi phí mỗi bước ở xe đua | 27 | 24 + 3 + 0 + 0 | 30 (hình) |
| `L02-6-05` | Cộng hằng số vào mọi phần thưởng | 40 | 37 + 3 + 0 + 0 | 40 |
| `L02-6-06` | Thưởng mục tiêu phụ và vòng thưởng dương | 29 | 29 + 0 + 0 + 0 | 30 (hình) |
| `L02-6-07` | Định hình theo thế năng (potential-based shaping) | 38 | 37 + 1 + 0 + 0 | 40 |
| `L02-6-08` | Thưởng thêm co lại trên quỹ đạo luôn chậm | 30 | 27 + 3 + 0 + 0 | 30 (hình) |
| `L02-6-09` | Định hình theo thế năng giữ thứ tự các chính sách | 38 | 34 + 4 + 0 + 0 | 40 |
| `L02-6-10` | Định hình trên xe đua | 30 | 28 + 0 + 2 + 0 | 40 |
| `L02-6-11` | Câu hỏi: thưởng khi xe từ Nóng về Mát | 40 | 40 + 0 + 0 + 0 | 40 |
| `L02-6-12` | Bài tập 02.21: robot chạy mê cung không tiến bộ | 60 | 57 + 3 + 0 + 0 | 60 |
| `L02-6-13` | Bài tập 02.21: lời giải | 35 | 31 + 4 + 0 + 0 | 40 |
| `L02-7-01` | Tổng kết: sơ đồ của bài | 8 | 8 + 0 + 0 + 0 | 60 (hình) |
| `L02-7-02` | Tổng kết: vấn đề trung tâm | 60 | 60 + 0 + 0 + 0 | 60 |
| `L02-7-03` | Bảng tổng kết | 52 | 0 + 0 + 52 + 0 | 60 |
| `L02-7-04` | Tổng kết: câu hỏi tự kiểm tra | 58 | 56 + 2 + 0 + 0 | 60 |
| `L02-7-05` | Bài tập về nhà | 39 | 17 + 0 + 22 + 0 | 60 |
| `L02-7-06` | Tài liệu tham khảo | 56 | 56 + 0 + 0 + 0 | 60 |

## 7. Lệch dàn ý, xử lý và điểm chưa chắc

**Lệch dàn ý (có lý do, để điều phối viên duyệt):**

1. **Mục tiêu năm dòng** thay sáu: TB19 và luật cố định cho 3–5 dòng; dòng 2 gộp mục tiêu 2 (tính Markov) và 3 (hàm động lực) của ghi chú, cùng mạch 3. Bảng NT34 ở mục 1 vẫn giữ đủ sáu mục tiêu của ghi chú.
2. **"Vấn đề trung tâm" sau hai ứng dụng** (`L02-1-09`): dàn ý đặt nó trước "Bài toán"; TB20 và dòng NT11 ở `NGUYEN-TAC-HOC-PHAN.md` mục 6 đòi trang hiện tượng mở bài đứng trước; bản 2 đặt nó sau xe đua, tồn kho và Gymnasium để câu hỏi chung cho cả ba (bản chấm mạch 7, vòng 1). Trang chỉ có hộp "Câu hỏi:", không câu nối; dàn ý câu trả lời nằm ở nhãn sơ đồ neo `L02-1-04` (quyết định điều phối viên 2026-12-24). Ngoại lệ `LINE20` (22 đơn vị) vì câu giữ nguyên câu của ghi chú (NT11, NT28), cả ở `L02-7-02`.
3. **Hình tô khối trên trang tiêu đề mạch** (`chapter-structure-2/-3/-4.svg`) không dùng: NT-RL-18 chỉ cho `h2` và `p.strand-keys`; khối của mạch nêu ở ghi chú diễn giả của trang tiêu đề mạch.
4. **Tiêu đề và bảng của trang bài toán** (`L02-1-05`): "Bài toán: mô tả xe đua để mỗi cách lái có một giá trị" thay "Bài toán: từ ván cờ đến xe đua" (TB6 cấm "Từ … đến …"); bảng giữ hai tiêu chí bị phá (thấy gì, dừng khi nào), bỏ dòng phần thưởng (đọc ở đồ thị trang kế) để giữ trung vị.
5. **Khóa trang tiêu đề mạch:** mạch 3 bỏ "đèn báo" (khóa không nêu đối tượng ví dụ); mạch 4 "lợi tức chiết khấu" thay "tổng không hữu hạn"; mạch 5 viết bằng chữ thay $v_\pi$, $q_\pi$; mạch 6 "phần thưởng là đặc tả" thay "phần thưởng nói cái gì".
6. **Câu hỏi mạch 3** (`L02-3-10`): biến thể Mát–nhanh thưởng 3/2 (câu tự kiểm tra 3 của ghi chú §3) thay việc đọc lại $r(\mathrm N,\mathrm{ch})$, $p(\mathrm N\mid\mathrm M,\mathrm{nh})$ đã in ở `L02-3-08` (NT33).
7. **Câu hỏi mạch 6** (`L02-6-11`): tình huống mới (thưởng thêm 1 khi Nóng về Mát) thay câu hỏi luôn chậm và $\pi_1$ sau định hình, vì hai số đó in ngay ở `L02-6-10` (NT33); đòi một kết quả cụ thể (số thêm mỗi vòng) theo cổng NT v1.
8. **Trọng số như xác suất còn chạy** (`L02-4-05`): bản 2 giữ một cách hiểu trên mặt trang (xác suất còn chạy, hình `survival-process.svg`); cách hiểu "lãi suất" của Nhận xét 02.11 chỉ ở ghi chú diễn giả, vì trang có hình ở trần 30; "ưu tiên dừng" của dàn ý đã sang Đọc thêm của ghi chú.
9. **Bảng ba chính sách bỏ** ở bản 2: $\pi_1$ ở `L02-5-02`, `L02-5-04`, `L02-5-06`, luôn chậm ở `L02-5-05`; giá trị $-\tfrac23$ của luôn nhanh cần phép tính dài (Bài tập 02.6 của ghi chú), không có đường tính trên deck (TB29), nên chỉ ở ghi chú diễn giả `L02-6-10`. Trang mê cung $8\times8$ của bài giảng gốc (bản 1 `L02-5-07`) bỏ theo quyết định điều phối viên 2026-12-24; chỗ trống dùng cho trang hai nhánh ở Mát `L02-5-07`.
10. **Mạch 6 có 14 trang** (dàn ý 10): "Mệnh đề. định hình theo thế năng" thành bốn trang theo NT-RL-14, `L02-6-07` (định nghĩa $F$, công thức có nhãn, "Trực quan."), `L02-6-08` (ví dụ có số: tổng co lại trên luôn chậm, thêm ở bản 2), `L02-6-09` (mệnh đề, "Chứng minh.", "Ý nghĩa:"), `L02-6-10` (vận dụng trên xe đua); thêm hai trang bài tập tổng hợp `L02-6-12`, `L02-6-13` chuyển từ mạch 7 của dàn ý về cuối mạch 6 theo TB32 và NT-RL-14 bước 10 (điều phối viên chốt 2026-12-24), nên mạch 7 còn 7 trang. Tổng 71 trang (≤ 72). Thời gian: mạch 4 16 phút, mạch 6 25 phút, mạch 7 7 phút, cộng 120.
11. **Dòng kiểm $c=13$** (`L02-6-04`): chuyển xuống ghi chú diễn giả, vì trang có hình (trần 30); ngưỡng $12{,}5$ có đường tính trên mặt trang (hai công thức, giao điểm trên hình).
12. **Dòng thay số của $F$** (NT31) ở `L02-6-08`, trang ngay sau công thức trung tâm `L02-6-07`, vì `L02-6-07` đã ở trần; trang đó là ví dụ có số trước mệnh đề (cổng NT v1; bản chấm mạch 6, vòng 1).
13. **Số hiệu (3.1), (4.2)** của ghi chú không lên mặt trang (không `\tag`, NT26).
14. **Câu nối** (bài học Bài 01): có ở mọi trang nội dung, ≤ 12 từ, tính vào số đếm, không câu hỏi, không dấu chấm phẩy; câu nối vào và ra của dàn ý được rút gọn và bỏ dạng câu hỏi ("Quỹ đạo đã có; tác tử cần nhớ gì để dự báo?" thành "Chưa rõ tác tử cần giữ gì."). Ở `L02-7-02` hộp câu hỏi trung tâm đóng vai câu nối; ở `L02-6-13` dòng kết luận cuối là câu nối; `L02-1-09` chỉ có hộp câu hỏi (quyết định điều phối viên 2026-12-24); `L02-7-04` mở bằng "Câu hỏi:" (NT-RL-9).
15. **Trang "Bài tập: …" ở mạch 2–6:** không có (dàn ý mục 7, TB22); chỉ bài tổng hợp có trang đề và trang lời giải.
16. **Sơ đồ neo cuối có nhãn** (`L02-7-01`, `chapter-structure-answer.svg`): nhãn ≤ 5 âm tiết trên mũi tên và thẻ điều kiện dưới khối, như Tổng kết của Bài 01 (quyết định điều phối viên 2026-12-24); dàn ý và TB32 bản 1 ghi "chỉ tên khối".
17. **Bảng tổng kết ba cột** (`L02-7-03`): bảng bốn cột `Kết quả | Giả thiết không được bỏ | Công thức | Giới hạn` đo thử được 60 khi bỏ câu nối, vượt trần khi có câu nối; giữ ba cột, giới hạn "tính tay nhờ cấu trúc riêng của chính sách" đặt ở `L02-7-02` (quyết định điều phối viên 2026-12-24).
18. **Các quyết định khác của lượt bản 2:** quy ước M7 của Bài 01 giữ ở ghi chú diễn giả; câu hỏi ranh giới bỏ khỏi `L02-2-07` (Bài tập 02.18 kiểm); `L02-3-08` tính là một phép biến đổi; tên tiếng Anh "potential function" ở ghi chú diễn giả `L02-6-07` vì trang ở trần (ngoại lệ VP-RL-11); hình mê cung ở `L02-6-12` không thêm (đề 59, không rút được xuống trần 30).

19. **Lượt bản 3** (quyết định điều phối viên `quyet-dinh-sb-v2.md`, cổng NT bản 2, bản chấm vòng 2 toàn bài và mạch 1–6): `L02-4-07` bản 2 (xác suất còn chạy) lên ngay sau `L02-4-04`, mã trang mạch 4 đổi theo (bảng ánh xạ ở bảng xử lý `xu-ly-v2.md`); câu hỏi mạch 4 đổi sang $\gamma=1$ trên quỹ đạo mẫu, lời giải $G_0=2+1+2-10=-5$; "bước 100" là bước thời gian, giữ; `L02-5-08` không có mũi tên dời cột (chốt 7); "Lưu ý:" có điều kiện ở `L02-5-06` không nêu bài sau; câu hỏi trung tâm giữ nguyên lời ghi chú, `L02-7-02` trả lời phần "đo đúng mục tiêu" như hệ quả của mạch 6; nhãn "Giới hạn:" ở `L02-7-02` đổi thành "Lưu ý:".
20. **"Ý nghĩa:" của `L02-3-03` không có số:** mệnh đề chỉ khẳng định hai biểu diễn có tính Markov, kết quả cụ thể trên xe đua là "giá trị ghi theo mức nhiệt" (biểu diễn quan sát đầy đủ), không có phép tính nào để thay số; ví dụ có số của mạch 3 ở `L02-3-01` và `L02-3-06` (cổng NT bản 2, mục nhẹ).
21. **Hình 2-06 (tập theo lượt / tiếp diễn), hình mới ở `L02-3-08` và `L02-6-10` không vẽ thêm** ở bản 3: các trang này đã có bảng hoặc dòng số mang cùng nội dung, và 23 hình đã vẽ đủ NT29 (mỗi mạch nội dung có hình); đề xuất ghi ở bảng xử lý.

22. **Chuỗi giới hạn giữa các mạch** (bản 3, quyết định điều phối viên sau vòng 2 toàn bài): câu nối cuối mạch $k$ nêu giới hạn bằng lời, câu nối đầu trang nội dung đầu của mạch $k+1$ nêu lại bằng số trên xe đua, cùng chữ với nhãn mũi tên của sơ đồ neo ở `L02-1-04` và `L02-7-01`:

    | Nhãn mũi tên | Cuối mạch trước | Đầu mạch sau (có số) |
    |---|---|---|
    | có thể chạy mãi | `L02-1-10` | `L02-2-01`: luôn chậm, $G_0=1+1+\cdots$ |
    | đèn không đủ | `L02-2-07` | `L02-3-01`: cùng đèn tắt, xác suất 0 hoặc $\tfrac12$ |
    | tổng có thể vô hạn | `L02-3-10` | `L02-4-01`: $1+1+1+\cdots$ |
    | lợi tức ngẫu nhiên | `L02-4-08` | `L02-5-01`: lợi tức 4 hoặc 3 |
    | thưởng có thể lệch | `L02-5-11` | `L02-6-01`: $v_{\pi_1}(\mathrm M)=3{,}5$ chỉ đo thưởng đã đặt |

23. **Lượt bản 4** (gọn cuối, `quyet-dinh-sb-v3.md`, tám bản chấm vòng 3): chỉ điểm trừ trong trần, không thêm trang, không đổi trình tự; hình mới chỉ ở `L02-3-09` (đã chốt) và hình thu nhỏ dùng lại ở `L02-1-10`; các đề xuất hình mới khác (dải lợi tức `L02-5-01`, hai ô theo lượt/tiếp diễn `L02-2-06`, hình dịch cùng lượng `L02-6-10`, chuỗi ô chứng minh `L02-3-04`) để sang bước dựng deck (chiến lược "hình thay chữ", quyết định điều phối viên vòng 3). Bảng xử lý: `sb/xu-ly-v3.md`.

**Đã chốt (điều phối viên, 2026-12-24):** bài tập tổng hợp 02.21 ở cuối mạch 6 (bản 2: `L02-6-12`, `L02-6-13`; TB32, NT-RL-14 bước 10), liên kết "Trùng trang chiếu" đổi thành `#/6/13` và `#/6/14` (điều phối viên sửa `exercises.md`); `exercises.md` chốt ở b3a850d, bảng `L02-7-05` và bảng NT34 khớp mười lăm bài và mạch của từng bài; nội dung Gymnasium 1.4.0 ở `L02-1-08` đã được người viết ghi chú đối chiếu với gói cài đặt.

**Điểm chưa chắc (cần điều phối viên chốt):**

1. **Ví dụ tính tay của mạch 3** (`L02-3-01`) nằm chủ yếu trong hình `indicator-histories-slide.svg` (lịch sử → phân phối của $S_1$ → xác suất); mặt trang chỉ có câu nối và dòng "Nhắc lại:". Nếu người rà đòi đường tính bằng chữ, trang vượt trần 30.
2. **Trang ở trần:** trần 40 ở 40: `L02-2-02`, `L02-2-07`, `L02-4-01`, `L02-6-02`, `L02-6-03`, `L02-6-05`, `L02-6-11`; trần 30 ở 30: `L02-1-10`, `L02-2-05`, `L02-4-03`, `L02-5-10`, `L02-6-08`; trần 60 ở 60: `L02-6-12`, `L02-7-02`. Trung vị đúng 30, không còn dư; số đo trên deck lệch vài đơn vị, người viết deck đo lại và rút ở các trang này trước.
3. **Bản 4 (lượt gọn cuối) chưa qua cổng NT và vòng chấm storyboard nào;** vòng chấm deck theo mạch đo lại (quyết định điều phối viên vòng 3).
4. **Lệnh sửa hình bản 3 và bản 4 chờ người vẽ hình:** 23 hình (danh sách đủ ở `sb/xu-ly-v3.md`) có lệnh ở dòng "hình:" (mục 4). Sáu hình được đếm (d) = 0 theo bản sau khi tách nhãn; nếu người vẽ không tách, `L02-1-04` +6, `L02-2-01` +6, `L02-2-03` +7, `L02-2-05` +27, `L02-3-01` +7, `L02-7-01` +6 và trung vị lên khoảng 36.
