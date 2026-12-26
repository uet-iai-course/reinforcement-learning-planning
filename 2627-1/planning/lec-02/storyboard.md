# Storyboard Bài 02: Giao diện tác tử–môi trường (dựng lại theo NT-RL-14; bản 5, đồng bộ với deck 72 trang, 2026-12-24)

Tệp này thay toàn bộ storyboard cũ (deck 66 trang, mê cung $8\times8$, đợt 2026-10-12 và 2026-11-13); bản cũ còn trong lịch sử git. Deck dựng lại toàn bộ, bỏ `data-slide-id` cũ (NT-RL-15(g)); tên tệp giữ.

**Bản 5 (G6, 2026-12-24):** đồng bộ với deck bản cuối (72 trang, sau năm vòng chấm deck theo mạch). Mục 3–6 sinh lại từ deck: mặt trang từng trang (không chép ghi chú diễn giả), hình theo trang, số trang, mật độ. Mục 1 và bản đồ mạch ở mục 2 sửa các chỗ deck đã đổi; mục 7 giữ lịch sử bản 1–4; mục 8 liệt kê các lệch so với bản 4 khi dựng deck.

- **Deck:** `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` (viết lại), `<html lang="vi" data-lecture="02">`.
- **Nguồn nội dung (P1):** dàn ý `planning/lec-02/outline.md` (G1, mục 1–3 và "Chốt số liệu", mục 8); ghi chú bản 2 `materials/lec-02/lecture-note.md` (sau năm vai rà, bảng xử lý `scratchpad/lec02/xu-ly-ghi-chu-v1.md`); `materials/lec-02/exercises.md` (bản đánh số lại theo mức, đọc 2026-12-23 23:33); số liệu `scratchpad/lec02/so-lieu/so-lieu.md` (khớp mọi số của dàn ý); hình `img/lec-02/` theo `scratchpad/lec02/hinh/danh-sach.md`; deck nguồn `RL-hk2-2025-2026/lecture2-3-MDPswithKeyConcepts.pptx` (tr. 1–27, 29, 36–40, 49, 51–53).
- **Quy tắc:** NT1–NT34, P1–P11 (`AGENTS.md`, "Tham số trang chiếu của học phần"), NT-RL-7 … NT-RL-18 (đặc biệt NT-RL-13, -14, -15, -18), TB1–TB33, VP1–VP25, VP-RL-11, `CLAUDE.md` mục "Deck structure and content", luật cố định `tools/courses/rl-plan/luat-co-dinh.md`. Mặt trang và ghi chú diễn giả viết theo `no-ai-slop` chế độ Edit.
- **Bài khái niệm, không có thuật toán** (GC-RL-20, dàn ý mục 2): không trang listing, không trang chạy tay; mạch 2–6 đi theo chu trình khái niệm của NT-RL-14 / GC-RL-20 (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra; bản 2 thay chu trình TB27 của bản 1); $v_\pi$, $q_\pi$ tính bằng phân phối của $S_k$ và tính tuyến tính của kỳ vọng, không bằng hệ thức một bước (chốt 7 của dàn ý); không `\text{}` chứa tiếng Việt (NT26).
- **Ghi chú diễn giả** chỉ giảng lại ý đã có trên mặt trang (TB9, luật cố định); điều kiện kỹ thuật bị lược và nguồn được đặt ở đó. Trang vượt trần không được xử lý bằng cách chuyển chữ xuống ghi chú diễn giả.
- **Số đếm mật độ:** lấy từ `tools/deck/deck_lint.py --course rl-plan --counts` trên deck bản cuối (mục 6): âm tiết ngoài KaTeX, cộng 1 cho mỗi `$…$` nội dòng, chữ trong ô bảng kể cả hàng tiêu đề, âm tiết của nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính. Trần 40; trang có hình 30; 60 cho "Mục tiêu học tập", "Nội dung", "Tổng kết …", "Bài tập về nhà", "Tài liệu tham khảo" và trang "Bài tập …" không có "Lời giải:"; `L02-3-04` (ý tưởng chứng minh có hình) theo trần 40 do điều phối viên đặt; trung vị ≤ 30.
- **Quy ước viết mục "Mặt trang"** (bản 5): mỗi dòng `"…"` là một `<p>` hay `<li>`; `hộp:` là khung câu hỏi; `hiển thị:` là công thức hiển thị; `chú giải:` là dòng `.formula-legend`; `bảng:` kèm các hàng; `hình:` nêu tệp SVG (và lớp CSS cỡ); `nguồn:` là dòng `.source-note`; "(hiện dần k)" là fragment, k là chỉ số khi có.
- **Số hiệu khối** theo ghi chú bản 2 (dàn ý mục 6): Định nghĩa 02.1 mẫu chuyển, Nhận xét 02.2 ranh giới, Định nghĩa 02.3 quỹ đạo, kết thúc, cắt lượt, hai loại nhiệm vụ, Định nghĩa 02.4 tính Markov, Mệnh đề 02.5, Nhận xét 02.6 cửa sổ quan sát, Định nghĩa 02.7 hàm động lực, 02.8 MDP hữu hạn, 02.9 lợi tức chiết khấu, Mệnh đề 02.10, Nhận xét 02.11, Định nghĩa 02.12 chính sách trên trạng thái, Nhận xét 02.13, Định nghĩa 02.14 $v_\pi$, 02.15 $q_\pi$, Nhận xét 02.16, 02.17, Mệnh đề 02.18, Nhận xét 02.19, Mệnh đề 02.20; Ví dụ 02.1–02.13. Trên mặt trang, số hiệu "(… 02.k)" xuất hiện nhiều nhất một lần mỗi trang; phần lớn số hiệu đặt ở ghi chú diễn giả (TB7).
- **Số bài tập** theo `exercises.md` đánh số lại theo mức (điều phối viên báo, 2026-12-23; số cũ của dàn ý mục 7 → số mới: 13→9, 12→10, 14→11, 15→12, 16→13, 17→14, 18→15, 19→16, 21→17, 9→18, 10→19, 11→20, 20→21, 22→22): 02.9 (S&B 3.5), 02.10 (3.4), 02.11 (3.8), 02.12 (3.9), 02.13 (3.10), 02.14 (3.6), 02.15 (3.11), 02.16 (3.12), 02.17 (3.15), 02.18 (3.3), 02.19 (3.1), 02.20 (3.2), **02.21 (3.7, bài tổng hợp)**, 02.22 (3.16), 02.23 (định hình theo thế năng trên xe đua, bài của học phần). Bảng mạch của `exercises.md` (bản chốt, commit b3a850d, đọc lại 2026-12-24; khớp dòng "mạch" của từng bài): mạch 2: 02.18; mạch 3: 02.9, 02.10, 02.19; mạch 4: 02.11–02.14; mạch 5: 02.15, 02.16; mạch 6: 02.17, 02.20–02.23. Liên kết "Trùng trang chiếu" của Bài tập 02.21: `#/6/13` (đề, `L02-6-12`) và `#/6/14` (lời giải, `L02-6-13`).

## 1. Câu hỏi, luận điểm, mục tiêu, khung chung

**Câu hỏi trung tâm (trang `L02-1-09`, đúng câu của ghi chú):** Một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định?

**Bìa (Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88)):** không có dòng luận điểm. Câu cũ "Trạng thái đủ để dự báo và lợi tức hữu hạn cho mỗi chính sách một giá trị." bỏ khỏi mặt trang; ý của nó nằm ở ghi chú diễn giả của bìa.

**Mục tiêu học tập (trang `L02-1-03`, NT-RL-13):** mở bằng "Sau bài này, sinh viên có thể:"; năm dòng, mỗi mạch nội dung một dòng (TB19, luật cố định "3–5 dòng"); dòng 2 gộp mục tiêu 2 và 3 của ghi chú (cùng mạch 3). Lệch dàn ý (sáu dòng): mục 7.

1. Đặc tả tương tác, phân biệt kết thúc với cắt lượt. (11 âm tiết)
2. Kiểm tra tính Markov, viết hàm động lực. (9)
3. Tính lợi tức chiết khấu, giải thích vai trò của $\gamma$. (11)
4. Tính giá trị, phân biệt dự đoán với điều khiển. (11)
5. Phát hiện thưởng lệch, sửa thưởng giữ thứ tự. (9)

Cổng NT v1 (NT-RL-13): mỗi dòng giữ đủ các vế của mục tiêu ghi chú; vế "suy ra $p(s'\mid s,a)$, $r(s,a)$" của mục tiêu 3 nằm trong "viết hàm động lực" và ở ghi chú diễn giả, vì dòng thứ sáu vượt luật "3–5 dòng". Đếm bằng `dem_mat_do.py`: 54 ≤ 60.

**Bảng mục tiêu → trang → bài tập (NT34; đủ sáu mục tiêu của ghi chú):**

| Mục tiêu của ghi chú | Dòng của deck | Trang sinh viên làm đúng động từ | Trang phục vụ | Bài tập trong ghi chú | Bài tập trong `exercises.md` |
|---|---|---|---|---|---|
| 1. Đặc tả bằng mẫu chuyển, quỹ đạo, ranh giới; phân biệt kết thúc với cắt lượt | 1 | `L02-1-10`, `L02-2-04`, `L02-2-07` | `L02-1-05` … `L02-1-10`; `L02-2-01` … `L02-2-07` | 02.1 | 02.18, 02.19 |
| 2. Kiểm tra tính Markov của một biểu diễn | 2 (gộp) | `L02-3-01`, `L02-3-04` (câu hỏi của bước then chốt), `L02-3-05` (tự phân loại) | `L02-3-01` … `L02-3-06` | 02.2, 02.3 | 02.19, 02.20 |
| 3. Viết hàm động lực, suy ra $p(s'\mid s,a)$, $r(s,a)$ | 2 | `L02-3-08`, `L02-3-11`, `L02-3-10` | `L02-3-07`, `L02-3-08`, `L02-3-11`, `L02-3-09`, `L02-3-10` | 02.4 | 02.9, 02.10, 02.15, 02.20 |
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
| 2 | `L02-2-01` | `L02-2-01` (luôn chậm: ghi từng bước), `L02-2-02` ("Trực quan.") | `L02-2-04`, hình `L02-2-06` | `L02-2-02`, `L02-2-04`, `L02-2-06`, `L02-2-05` | `L02-2-03` (ranh giới, ngay sau hình một bước), `L02-2-05` (Lưu ý 100 bước) | `L02-2-07` |
| 3 | `L02-3-01` | `L02-3-01`, `L02-3-02`, `L02-3-07`, `L02-3-08`, `L02-3-11` (dòng "Trực quan." trước định nghĩa) | `L02-3-01` (NT23) | `L02-3-02`, `L02-3-03`, `L02-3-07`, `L02-3-08`, `L02-3-11`, `L02-3-09` | `L02-3-05`, `L02-3-06` | `L02-3-04`, `L02-3-10` |
| 4 | `L02-4-01` | `L02-4-02` (dòng "Trực quan."), `L02-4-04` (tổng cột), `L02-4-05` (xác suất còn chạy) | `L02-4-01` | `L02-4-02`, `L02-4-03`, `L02-4-06` | `L02-4-07` (NT23) | `L02-4-08` |
| 5 | `L02-5-01` | `L02-5-03`, `L02-5-07` | bảng `L02-5-02`, `L02-5-04`, `L02-5-08` (NT23) | `L02-5-02`, `L02-5-05`, `L02-5-09` | `L02-5-06`, `L02-5-10` | `L02-5-11` |
| 6 (cộng hằng số) | `L02-6-01`, `L02-6-02` | `L02-6-03` | `L02-6-04` (NT23) | `L02-6-05` | `L02-6-12`, `L02-6-13` (bài tổng hợp) | `L02-6-13` (c) |
| 6 (thế năng) | `L02-6-06` | `L02-6-07` | `L02-6-08` | `L02-6-09` | `L02-6-10` | `L02-6-11` |

**Ví dụ tính tay duy nhất mỗi mạch (NT23, TB25):** mạch 2: quỹ đạo bốn bước (`L02-2-04`, Ví dụ 02.2); mạch 3: đèn báo (`L02-3-01`, Ví dụ 02.3), phản ví dụ cửa sổ `L02-3-06` dựng trên chính đèn báo, chỉ ghi kết quả (quyết định điều phối viên 2026-12-24: một lần dùng lại ví dụ chung); mạch 4: tính ngược lợi tức (`L02-4-07`, Ví dụ 02.7); mạch 5: giá trị của $\pi_1$ trên ba trang (`L02-5-04` lợi tức trung bình từ Mát, `L02-5-06` từ Nóng, `L02-5-08` nhánh chậm; Ví dụ 02.9, 02.11); mạch 6: chi phí mỗi bước (`L02-6-04`, Ví dụ 02.12); tổng co lại `L02-6-08` là dòng thay số mở rộng của $F$, dùng lại Ví dụ 02.13 của ghi chú. Các phép tính khác là dòng thay số dưới công thức trung tâm hay một dòng kết quả, không tính là ví dụ thứ hai (NT23). Dòng thay số không mang nhãn "Ví dụ." (cổng NT v1). Mạch 7 không dùng số của xe đua (TB32).

**Màu đại lượng (NT32, cả deck; macro `\tA` … `\tD`, lớp `term-a` … `term-d`; dàn ý mục 3):**

| Macro | Đại lượng | Dùng ở |
|---|---|---|
| `\tA` | phần thưởng $R_{t+1}$, $r$ | `L02-2-02`, `L02-2-04`, `L02-3-02`, `L02-3-07`, `L02-3-08`, `L02-3-11`, `L02-4-02`, `L02-4-06`, `L02-4-07`, `L02-4-03`, `L02-5-03`, `L02-5-04`, `L02-5-08`, `L02-6-03`, `L02-6-10` |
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
| $p(s'\mid s,a)$, $r(s,a)$ | xác suất chuyển, phần thưởng kỳ vọng | `L02-3-08`, `L02-3-11` | state-transition probability, `L02-3-08`; expected reward, `L02-3-11` | — |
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
| 1 | `L02-1-10` | cách lái nào làm xe chạy mãi (đồ thị cạnh câu hỏi, lớp lời giải hiện sau) | ba phương án, nhiều đáp án | (B), (C) | (A) luôn nhanh: nghĩ thưởng lớn mỗi bước thì tổng vô hạn, quên cạnh Nóng–nhanh vào Quá nhiệt; bỏ (C): nghĩ chỉ một cách lái không dừng |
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
| 2. Mẫu chuyển và ranh giới tác tử–môi trường | `khai-niem` | `L02-2-00` (`#/2`) | ghi một bước, ranh giới, mẫu chuyển, quỹ đạo, hai loại nhiệm vụ, kết thúc và cắt lượt | đồ thị chuyển của mạch 1 | quỹ đạo mẫu $\mathrm M\to\mathrm N\to\mathrm M\to\mathrm N\to\mathrm Q$, $T=4$, xác suất $\tfrac18$ | tương tác thành dãy có chỉ số thống nhất | 8 | 13 |
| 3. Tính Markov và quá trình quyết định Markov hữu hạn | `khai-niem` | `L02-3-00` (`#/3`) | đèn báo không đủ; tính Markov; lịch sử và quan sát đầy đủ; cửa sổ; hàm động lực; xác suất chuyển; phần thưởng kỳ vọng; MDP hữu hạn | quỹ đạo, lịch sử | hai xác suất $0$, $\tfrac12$; bảng $p$; $r(\mathrm M,\mathrm{nh})=2$ | khi nào thông tin hiện tại đủ để dự báo; luật xe thành bảng | 12 | 21 |
| 4. Lợi tức chiết khấu | `khai-niem` | `L02-4-00` (`#/4`) | tổng vô hạn; chiết khấu; trạng thái hấp thụ; vai trò của $\gamma$; xác suất còn chạy; truy hồi và chặn; tính ngược | phần thưởng từng bước | $G_0=2$ khi lái chậm mãi; $G_0=1{,}75$ của quỹ đạo mẫu; chặn $20$ | mỗi quỹ đạo có một số hữu hạn | 9 | 16 |
| 5. Chính sách, giá trị trạng thái và giá trị hành động | `khai-niem` | `L02-5-00` (`#/5`) | chính sách trên trạng thái; xác suất quỹ đạo; $v_\pi$; $q_\pi$; dự đoán và điều khiển | lợi tức ngẫu nhiên, hàm động lực | $v_{\pi_1}=(3{,}5;2{,}5)$, $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$, $v_{\pi_{\mathrm{ch}}}(\mathrm M)=2$ | mỗi cặp chính sách–trạng thái có một số | 12 | 24 |
| 6. Thiết kế phần thưởng | `khai-niem` | `L02-6-00` (`#/6`) | CoastRunners; phần thưởng là đặc tả; cộng hằng số; chi phí mỗi bước; mục tiêu phụ; định hình theo thế năng, tổng co lại; bài tập tổng hợp robot mê cung và lời giải | giá trị của mạch 5 | ngưỡng $c=12{,}5$; tổng co về $-\Phi(\mathrm M)=-1$; $v'_\pi=v_\pi-\Phi$; robot mê cung: $G_0=1$ mọi $k$, hai cách sửa | giá trị đo đúng mục tiêu khi nào | 14 | 25 |
| 7. Tổng kết | `tong-ket` | `L02-7-00` (`#/7`) | sơ đồ neo có thẻ A–D; bảng tổng kết theo thẻ; câu trả lời có điều kiện gom từ bảng; câu hỏi tự kiểm tra; bài tập về nhà; tài liệu | mạch 1–6 | trả lời câu hỏi trung tâm, kèm giới hạn | trả lời | 7 | 7 |
| **Cộng** | | | | | | | **72** | **120** |

**Sơ đồ neo (TB2):** `chapter-structure-slide.svg` ở `L02-1-04` (sáu ô theo sáu mạch, ô 6 "Thiết kế phần thưởng", nhãn cách khắc phục dưới ô, năm nhãn giới hạn trên mũi tên; cỡ `short-l`). Sơ đồ neo cuối ở `L02-7-01` là hai lớp chồng (`figure.trace-stack`): `chapter-structure-answer-base.svg` (cùng sáu ô và năm nhãn) rồi `chapter-structure-answer-l1.svg` (hiện dần: thẻ A biểu diễn Markov, B "γ < 1, hoặc / π: chắc chắn kết thúc", C chính sách trên trạng thái, D thưởng đặc tả điều cần đạt; nét đứt "không tính cắt lượt" từ ô Mẫu chuyển tới thẻ B). Hai SVG rộng 1312. NT-RL-18 chỉ cho `h2` và `p.strand-keys` trên trang tiêu đề mạch, nên `chapter-structure-2/-3/-4.svg` không dùng (mục 7, lệch 3).

**Liên kết giữa các mạch (NT13):**

- **1 → 2.** Lượt có thể không dừng (luôn chậm, $G_0=1+1+\cdots$), không có cuối ván để chấm. Mạch 2 ghi từng bước của xe theo chỉ số thống nhất, cùng lúc dừng.
- **2 → 3.** Quỹ đạo dài dần, chỉ giữ quan sát thì thiếu. Mạch 3 mở bằng số: cùng đèn tắt, xác suất đèn sáng 0 hoặc ½.
- **3 → 4.** Hàm động lực cho xác suất của từng bước; chuỗi phần thưởng của một quỹ đạo có thể vô hạn và chưa gộp thành một số. Mạch 4 chiết khấu.
- **4 → 5.** Lợi tức hữu hạn nhưng ngẫu nhiên. Mạch 5 lấy kỳ vọng dưới một chính sách cố định.
- **5 → 6.** Mọi giá trị đo theo phần thưởng đã cho. Mạch 6 hỏi phần thưởng có đo đúng điều người thiết kế muốn không.
- **6 → 7.** Định hình theo thế năng giữ thứ tự nhưng không sửa phần thưởng gốc sai ý; bài tập tổng hợp robot mê cung cuối mạch 6 cho thấy điều đó trên một bài toán mới, dùng cùng lúc lợi tức, chiết khấu và thiết kế phần thưởng. Mạch 7 ghép sáu ô của sơ đồ neo thành câu trả lời có điều kiện, tách điều kiện cho giá trị xác định với điều kiện cho giá trị đúng ý.

## 3. Mục từng trang

Mỗi mục ghi mặt trang đúng như deck bản cuối, rút gọn: thuộc tính, các khối theo thứ tự trên trang, số đếm của `deck_lint`. Ghi chú diễn giả không chép lại (xem deck). Mã trang giữ nguyên qua các bản; vì vậy thứ tự trên deck có chỗ không theo số (mạch 2, 3, 4, 7).

### Mạch 1. Mở đầu (`#/1`, `data-mach="mo-dau"`, 10 trang, 14 phút)

**Câu chuyện.** Bài 01 tính giá trị trên Tic-tac-toe, nơi người chơi thấy cả bàn và ván dừng sau tối đa chín nước. Bảng bài toán đặt hai điều kiện (đủ để dự báo, tổng hữu hạn) và hậu quả khi thiếu: một cái thấy, hai tương lai; $1+1+\cdots$ vô hạn. Xe đua ba trạng thái (theo CS188) phá cả hai: cùng đèn tắt, lái nhanh cho $+2$ ở Mát, $-10$ ở Nóng. Tồn kho (Szepesvári 2010) và Gymnasium 1.4.0 dùng cùng khuôn Thấy–Dừng; câu hỏi trung tâm đứng riêng một trang. Câu hỏi cuối mạch: luôn chậm và chỉ chậm ở Nóng chạy mãi; $G_0=1+1+\cdots$ không có $T$, nên phải ghi từng bước.

**Thứ tự trên deck:** `L02-1-01` → `L02-1-02` → `L02-1-03` → `L02-1-04` → `L02-1-05` → `L02-1-06` → `L02-1-07` → `L02-1-08` → `L02-1-09` → `L02-1-10`.

#### `L02-1-01` Bìa
- **Dữ liệu:** `data-buoc="bia"`.
- **Mặt trang:**
  - h3 "Học tăng cường · Bài 02"
  - h1 "Giao diện tác tử–môi trường"
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** bỏ `p.thesis` khỏi mặt trang; ghi chú diễn giả giữ ý của câu cũ, viết thành câu thường.

#### `L02-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`.
- **Mặt trang:**
  - "**Nhắc lại:** lợi tức $G_t=R_{t+1}+\dots+R_T$, lượt dừng ở bước $T$; giá trị là kỳ vọng của nó."
  - "**Nhắc lại:** dùng khi lấy trung bình lợi tức, khi cộng thưởng mãi:"
  - hiển thị: $$\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y],\qquad \sum_{k=0}^{\infty}\gamma^k=\frac{1}{1-\gamma}\ \ (0\le\gamma\lt 1)$$
  - "**Ký hiệu:** chữ hoa là biến ngẫu nhiên."
- **Số đếm:** n = 38 (36 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - "Đặc tả tương tác, phân biệt kết thúc với cắt lượt." (hiện dần)
  - "Kiểm tra tính Markov, viết hàm động lực." (hiện dần)
  - "Tính lợi tức chiết khấu, giải thích vai trò của $\gamma$." (hiện dần)
  - "Tính giá trị, phân biệt dự đoán với điều khiển." (hiện dần)
  - "Phát hiện thưởng lệch, sửa thưởng giữ thứ tự." (hiện dần)
- **Số đếm:** n = 56 (55 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.

#### `L02-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`, `class="compact"`.
- **Mặt trang:**
  - hình: `chapter-structure-slide.svg` (short-l)
  - "Mở đầu"
  - "Mẫu chuyển và ranh giới tác tử–môi trường"
  - "Tính Markov và quá trình quyết định Markov hữu hạn"
  - "Lợi tức chiết khấu"
  - "Chính sách, giá trị trạng thái và giá trị hành động"
  - "Thiết kế phần thưởng"
  - "Tổng kết"
- **Số đếm:** n = 41 (41 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.

#### `L02-1-05` Bài toán: mô tả tương tác để mỗi cách hành động có một giá trị
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "Giá trị để so các cách hành động."
  - bảng:

    |  | Tic-tac-toe | Cần | Thiếu: có thể không so được |
    |---|---|---|---|
    | Thấy | cả bàn | đủ để dự báo | một cái thấy, hai tương lai |
    | Dừng | ≤ 9 nước | tổng hữu hạn | $1+1+\cdots$ vô hạn |

- **Số đếm:** n = 36 (8 âm tiết + 0 công thức nội dòng + 28 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-1-06` Ví dụ: xe đua ba trạng thái
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "Ở Mát, lái nhanh được 2 thay vì 1, nhưng có thể sang Nóng."
  - hình: `racing-mdp-slide.svg`
  - "Cùng đèn tắt, lái nhanh: $+2$ ở Mát, $-10$ ở Nóng."
  - nguồn: "Theo CS188 (Klein, Abbeel)."
- **Số đếm:** n = 29 (27 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-1-07` Ứng dụng: quản lý tồn kho
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "Tồn kho (Szepesvári, 2010): kiểm Thấy và Dừng như xe đua."
  - hình: `inventory-day.svg`
  - "Hàng tồn đủ dự báo, vì nhu cầu mỗi ngày độc lập."
- **Số đếm:** n = 23 (23 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-1-08` Ứng dụng: môi trường mô phỏng Gymnasium
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "Gymnasium 1.4.0: mỗi bước trả quan sát, thưởng và hai cờ dừng."
  - hình: `gym-step.svg`
  - "**Lưu ý:** sau `truncated` thưởng vẫn còn, sau `terminated` thì hết."
- **Số đếm:** n = 23 (23 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-1-09` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Một tương tác cần được mô tả thế nào để mỗi cách hành động có một giá trị xác định?"
- **Số đếm:** n = 22 (22 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-1-10` Câu hỏi: khi nào xe đua chạy mãi
- **Dữ liệu:** `data-buoc="cau-hoi"`, `class="compact"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Cách lái nào chắc chạy mãi?"
  - "(A) luôn nhanh · (B) luôn chậm · (C) chỉ chậm ở Nóng"
  - hình: `racing-question-base.svg`
  - hình: `racing-question-l1.svg` (hiện dần 1)
  - "**Lời giải:** (B), (C)." (hiện dần 1)
  - "$G_0=1+1+\cdots$: không có $T$, ghi từng bước." (hiện dần)
- **Số đếm:** n = 30 (28 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

### Mạch 2. Mẫu chuyển và ranh giới tác tử–môi trường (`#/2`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 8 trang, 13 phút)

**Câu chuyện.** Luôn chậm không có cuối ván, nên tương tác được ghi từng bước: một bước của xe đua cho trạng thái, hành động, rồi phần thưởng và trạng thái kế. Ranh giới đi ngay sau hình một bước: thứ người lái không sửa tùy ý được, kể cả luật thưởng đã biết, thuộc môi trường. Mẫu chuyển đặt tên cho bộ một bước; nối các mẫu chuyển cho quỹ đạo mẫu $\mathrm M\to\mathrm N\to\mathrm M\to\mathrm N\to\mathrm Q$, $T=4$, xác suất $\tfrac18$. Quỹ đạo mẫu dừng, luôn chậm thì không: nhiệm vụ theo lượt và tiếp diễn. Chạy mãi thì chương trình phải cắt; cắt lượt khác kết thúc, và bộ đếm 100 bước thuộc môi trường. Câu hỏi kiểm định nghĩa kết thúc; dòng cuối "chỉ thấy đèn: chưa biết N hay M" mở mạch 3.

**Thứ tự trên deck:** `L02-2-00` → `L02-2-01` → `L02-2-03` → `L02-2-02` → `L02-2-04` → `L02-2-06` → `L02-2-05` → `L02-2-07`.

#### `L02-2-00` Mẫu chuyển và ranh giới tác tử–môi trường (trang tiêu đề mạch)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `class="strand-title"`.
- **Mặt trang:**
  - khóa: "mẫu chuyển từ bước hiện tại sang bước kế · ranh giới quanh phần tác tử thay đổi tùy ý được · quỹ đạo và thời điểm kết thúc · cắt lượt ở trạng thái không kết thúc · nhiệm vụ theo lượt và nhiệm vụ tiếp diễn"
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "ranh giới · mẫu chuyển · quỹ đạo · theo lượt và tiếp diễn · kết thúc và cắt lượt".

#### `L02-2-01` Một bước tương tác của xe đua
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Luôn chậm: tổng $1+1+\cdots$ không dừng ở số nào, không có cuối ván để chấm, nên ghi từng bước."
  - hình: `agent-environment-loop-slide.svg`
  - "Phần thưởng và trạng thái kế đến sau hành động."
- **Số đếm:** n = 29 (28 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-2-03` Ranh giới tác tử–môi trường
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Động cơ trong xe, nhưng người lái không đặt nhiệt được."
  - hình: `agent-boundary-slide.svg`
  - "**Nhận xét.** Thứ tác tử không sửa tùy ý được thuộc môi trường, kể cả luật thưởng đã biết."
- **Số đếm:** n = 30 (30 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-2-02` Mẫu chuyển
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "**Trực quan.** Ghi từng bước: mỗi bước một bộ."
  - "**Định nghĩa.** Mẫu chuyển (transition): bộ một bước"
  - hiển thị: $$(\underbrace{S_t}_{(1)},\ \underbrace{A_t}_{(2)},\ \underbrace{\tA{R_{t+1}}}_{(3)},\ \underbrace{S_{t+1}}_{(4)})$$
  - chú giải: "(1) trạng thái · (2) hành động · (3) phần thưởng · (4) trạng thái kế"
  - hình: `transition-tuple.svg` (short)
- **Số đếm:** n = 30 (30 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-2-04` Ví dụ: quỹ đạo mẫu của xe đua
- **Dữ liệu:** `data-buoc="vi-du"`, `class="compact"`.
- **Mặt trang:**
  - bảng:

    | $t$ | $S_t$ | $A_t$ | $\tA{R_{t+1}}$ | $S_{t+1}$ | xác suất chuyển |
    |---|---|---|---|---|---|
    | $0$ | $\mathrm M$ | $\mathrm{nh}$ | $\tA 2$ | $\mathrm N$ | $\tfrac12$ (hiện dần) |
    | $1$ | $\mathrm N$ | $\mathrm{ch}$ | $\tA 1$ | $\mathrm M$ | $\tfrac12$ (hiện dần) |
    | $2$ | $\mathrm M$ | $\mathrm{nh}$ | $\tA 2$ | $\mathrm N$ | $\tfrac12$ (hiện dần) |
    | $3$ | $\mathrm N$ | $\mathrm{nh}$ | $\tA{-10}$ | $\mathrm Q$ | $1$ (hiện dần) |

  - hình: `trajectory-graph.svg` (short-l)
  - "Quỹ đạo (trajectory): dãy mẫu chuyển nối tiếp:"
  - hiển thị: $$S_0,\ A_0,\ \tA{R_1},\ S_1,\ A_1,\ \tA{R_2},\ \dots,\ S_T=\mathrm Q,\qquad T=4$$
  - "Từ M, biết dãy hành động: nhãn cạnh chỉ phụ thuộc nút và hành động, nên nhân:" (hiện dần 5)
  - hiển thị: $$\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$$ (hiện dần 5)
- **Số đếm:** n = 28 (25 âm tiết + 0 công thức nội dòng + 3 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-2-06` Nhiệm vụ theo lượt và nhiệm vụ tiếp diễn
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Quỹ đạo mẫu dừng; luôn chậm thì không."
  - "**Định nghĩa.** Nhiệm vụ theo lượt (episodic task): mọi chính sách, lượt kết thúc chắc chắn."
  - "Còn lại: tiếp diễn (continuing task)."
  - hình: `episodic-continuing.svg` (short-l)
- **Số đếm:** n = 30 (30 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-2-05` Kết thúc và cắt lượt
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Chạy mãi: phải cắt."
  - hình: `termination-truncation-slide.svg`
  - "**Định nghĩa.** Cắt lượt (truncation): dừng khi chưa kết thúc."
  - "**Lưu ý:** đua đúng 100 bước: bộ đếm thuộc môi trường, đưa vào trạng thái."
- **Số đếm:** n = 29 (29 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-2-07` Câu hỏi: kết thúc hay cắt lượt
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Giới hạn 100 bước, $S_{99}=\mathrm N$, lái nhanh: dừng thế nào?"
  - "(A) kết thúc · (B) cắt lượt · (C) cả hai"
  - "**Lời giải:** (A): $S_{100}=\mathrm Q$; cắt lượt chỉ khi chưa kết thúc." (hiện dần)
  - "Chỉ thấy đèn: chưa biết N hay M." (hiện dần)
- **Số đếm:** n = 40 (38 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

### Mạch 3. Tính Markov và quá trình quyết định Markov hữu hạn (`#/3`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 12 trang, 21 phút)

**Câu chuyện.** Chỉ giữ đèn: cùng đèn tắt, lái nhanh, đèn sáng với xác suất 0 hoặc $\tfrac12$. Tính Markov đòi cùng biểu diễn cho cùng dự báo; lịch sử và quan sát đầy đủ đạt (mệnh đề; trang ý tưởng chứng minh hỏi đèn báo trái giả thiết phần nào). Sinh viên xếp thẻ vào hai nhóm quan sát; cửa sổ quan sát trên đèn báo cho thấy mọi $m$ đều có hai dự báo khác nhau. Hàm động lực ghi nhãn cạnh của đồ thị; xác suất chuyển gộp $p$ theo thưởng (bảng $p$); phần thưởng kỳ vọng là thưởng trung bình một bước (bảng $r$, $r(\mathrm M,\mathrm{nh})=2$); MDP hữu hạn là bộ $(\mathcal S,\mathcal A,p)$, từ đây tác tử thấy mức nhiệt. Câu hỏi tính $r(\mathrm M,\mathrm{nh})=2{,}5$ trên một biến thể; dòng cuối: luôn chậm, thưởng 1 mỗi bước, tổng vô hạn.

**Thứ tự trên deck:** `L02-3-00` → `L02-3-01` → `L02-3-02` → `L02-3-03` → `L02-3-04` → `L02-3-05` → `L02-3-06` → `L02-3-07` → `L02-3-08` → `L02-3-11` → `L02-3-09` → `L02-3-10`.

#### `L02-3-00` Tính Markov và quá trình quyết định Markov hữu hạn (trang tiêu đề mạch)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `class="strand-title"`.
- **Mặt trang:**
  - khóa: "tính Markov của biểu diễn tính từ lịch sử · tính Markov của lịch sử và của quan sát đầy đủ · quan sát một phần và cửa sổ quan sát · hàm động lực của MDP hữu hạn · xác suất chuyển và phần thưởng kỳ vọng suy từ hàm động lực"
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "tính Markov · biểu diễn · lịch sử · hàm động lực · MDP hữu hạn".

#### `L02-3-01` Ví dụ: đèn báo không đủ để dự báo
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Chỉ giữ đèn: cùng đèn tắt, lái nhanh, đèn sáng với xác suất 0 hoặc $\tfrac12$."
  - hình: `indicator-histories-slide.svg`
  - "Cùng đèn tắt, tương lai khác: giá trị của “đèn tắt” không xác định."
- **Số đếm:** n = 30 (29 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-3-02` Tính Markov của một biểu diễn
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "**Trực quan.** Cùng biểu diễn thì cùng dự báo."
  - "**Định nghĩa.** Biểu diễn (representation) $X_t=f(H_t)$ có tính Markov (Markov property) nếu mọi lịch sử khả hữu có $f(h)=f(h')$, mọi $t,a,r,x'$ cho:"
  - hiển thị: $$\begin{aligned}&\underbrace{\Pr(\tA{R_{t+1}}=r,\,X_{t+1}=x'\mid H_t=h,\,A_t=a)}_{(1)}\\&\quad=\underbrace{\Pr(\tA{R_{t+1}}=r,\,X_{t+1}=x'\mid H_t=h',\,A_t=a)}_{(2)}\end{aligned}$$
  - chú giải: "(1) dự báo theo $h$ · (2) theo $h'$"
  - hiển thị: $$\begin{aligned}&(1)\ \ \Pr(\tA{R_2}{=}{-10},X_2{=}O_2{=}1\mid H_1{=}(0,\mathrm{ch},1,0),\,A_1{=}\mathrm{nh})=0\\&(2)\ \ \Pr(\tA{R_2}{=}{-10},X_2{=}O_2{=}1\mid H_1{=}(0,\mathrm{nh},2,0),\,A_1{=}\mathrm{nh})=\tfrac12\end{aligned}$$
- **Số đếm:** n = 39 (34 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-3-03` Lịch sử và quan sát đầy đủ (full observability) có tính Markov
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Trực quan.** Giữ cả lịch sử thì không mất gì; thấy mức nhiệt như hàng đối chứng."
  - "**Mệnh đề.** **Giả thiết:** các tập hữu hạn."
  - "**Kết luận:** (a) $X_t=H_t$ có tính Markov."
  - "(b) Quan sát đầy đủ $O_t=S_t$ cũng vậy."
- **Số đếm:** n = 40 (38 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-3-04` Ý tưởng chứng minh: lịch sử và quan sát đầy đủ
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - "**Nhắc lại:** nhãn cạnh chỉ phụ thuộc nút và hành động."
  - "Phần (a): cùng biểu diễn thì cùng lịch sử."
  - "Phần (b): cùng quan sát, cùng nút."
  - hình: `same-observation-node-base.svg` (short)
  - hình: `same-observation-node-l1.svg` (short) (hiện dần 1)
  - hộp: "**Câu hỏi:** đèn báo trái giả thiết phần nào?"
  - "**Lời giải:** phần (b)." (hiện dần 1)
- **Số đếm:** n = 40 (40 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-3-05` So sánh: quan sát đầy đủ và quan sát một phần (partial observability)
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "Nhiều bài toán không có quan sát đầy đủ."
  - "Quan sát một phần: hai trạng thái khác nhau cho cùng quan sát."
  - "**Câu hỏi:** xếp mỗi thẻ vào một nhóm."
  - hình: `full-partial-observation-slide.svg`
  - hình: `full-partial-observation-slide-nhom.svg` (hiện dần 1)
- **Số đếm:** n = 30 (30 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.

#### `L02-3-06` Cửa sổ quan sát trên đèn báo
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "Lịch sử Markov nhưng dài thêm mỗi bước: cần cỡ cố định."
  - hình: `window-aliasing.svg`
  - "Cửa sổ quan sát (observation window): $m$ quan sát cuối."
  - "Mọi $m$: cùng cửa sổ, khác dự báo."
- **Số đếm:** n = 30 (28 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-3-07` Hàm động lực
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "Môi trường sinh bước sau từ trạng thái của nó."
  - "**Trực quan.** $p$ ghi nhãn cạnh, dù tác tử thấy gì."
  - "**Định nghĩa.** Hàm động lực (dynamics function):"
  - hiển thị: $$p(\underbrace{s'}_{(1)},\underbrace{\tA r}_{(2)}\mid\underbrace{s}_{(3)},\underbrace{a}_{(4)})=\Pr\bigl(S_{t+1}=s',\ \tA{R_{t+1}}=r\mid S_t=s,\ A_t=a\bigr)\quad\forall t$$
  - hình: `dynamics-graph.svg` (short-l)
- **Số đếm:** n = 28 (27 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-3-08` Xác suất chuyển
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "Xe tới đâu, bỏ qua thưởng: gộp $p$ theo $\tA r$."
  - "**Trực quan.** Ở xe đua, mỗi $s'$ một mức thưởng: tổng một số hạng."
  - "**Định nghĩa.** Xác suất chuyển (state-transition probability):"
  - hiển thị: $$p(s'\mid s,a)=\underbrace{\textstyle\sum_{\tA r}p(s',\tA r\mid s,a)}_{(1)}$$
  - chú giải: "(1) gộp mọi mức thưởng đi cùng $s'$"
  - bảng:

    | $(s,a)$ | $(\mathrm M,\mathrm{ch})$ | $(\mathrm M,\mathrm{nh})$ | $(\mathrm N,\mathrm{ch})$ | $(\mathrm N,\mathrm{nh})$ |
    |---|---|---|---|---|
    | $p(\mathrm M\mid s,a)$ | $1$ | $\tfrac12$ | $\tfrac12$ | $0$ |
    | $p(\mathrm N\mid s,a)$ | $0$ | $\tfrac12$ | $\tfrac12$ | $0$ |
    | $p(\mathrm Q\mid s,a)$ | $0$ | $0$ | $0$ | $1$ |

- **Số đếm:** n = 39 (35 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-3-11` Phần thưởng kỳ vọng
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Giá trị cộng thưởng trung bình qua các bước: cần thưởng trung bình một bước."
  - "**Trực quan.** Thưởng trung bình của một bước từ $(s,a)$."
  - "**Định nghĩa.** Phần thưởng kỳ vọng (expected reward):"
  - hiển thị: $$\tA r(s,a)=\underbrace{\textstyle\sum_{s',\tA r}\tA r\,p(s',\tA r\mid s,a)}_{(2)}$$
  - chú giải: "(2) trung bình thưởng theo xác suất"
  - bảng:

    | $(s,a)$ | $(\mathrm M,\mathrm{ch})$ | $(\mathrm M,\mathrm{nh})$ | $(\mathrm N,\mathrm{ch})$ | $(\mathrm N,\mathrm{nh})$ |
    |---|---|---|---|---|
    | $\tA r(s,a)$ | $1$ | $\tA2\cdot\tfrac12+\tA2\cdot\tfrac12=2$ | $1$ | $-10$ |

- **Số đếm:** n = 40 (39 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-3-09` Quá trình quyết định Markov hữu hạn (finite MDP)
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "Trạng thái, hành động, $p$ đủ mô tả môi trường."
  - "**Định nghĩa.** MDP hữu hạn: bộ $(\mathcal S,\mathcal A,p)$, các tập hữu hạn."
  - hiển thị: $$(\mathcal S,\mathcal A,p)=\bigl(\{\mathrm M,\mathrm N\},\ \{\mathrm{ch},\mathrm{nh}\},\ p\bigr),\qquad \mathrm Q\notin\mathcal S,\ \ s'\in\mathcal S\cup\{\mathrm Q\}$$
  - hình: `mdp-observation.svg` (short-l)
  - "**Lưu ý:** từ đây tác tử thấy mức nhiệt."
- **Số đếm:** n = 30 (28 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-3-10` Câu hỏi: phần thưởng kỳ vọng
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Mát–nhanh: thưởng 3 nếu sang Nóng, 2 nếu ở lại. Tính $\tA r(\mathrm M,\mathrm{nh})$."
  - "(A) 2 · (B) 2,5 · (C) 5"
  - "**Lời giải:** (B), $3\cdot\tfrac12+2\cdot\tfrac12=2{,}5$." (hiện dần)
  - "Luôn chậm: $\tA r(\mathrm M,\mathrm{ch})=1$ mỗi bước, tổng vô hạn." (hiện dần)
- **Số đếm:** n = 32 (29 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

### Mạch 4. Lợi tức chiết khấu (`#/4`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 9 trang, 16 phút)

**Câu chuyện.** Luôn chậm, $T=\infty$: tổng $1,2,3,\dots$; nhân trọng số $(\tfrac12)^k$ thì tổng về 2. Lợi tức chiết khấu tổng quát hóa phép nhân đó (ở lại Mát mãi: tổng 4). Ba biểu đồ cột cho thấy $\gamma$ quyết định thưởng xa nặng bao nhiêu; trạng thái hấp thụ kéo dài quỹ đạo mẫu thành dãy vô hạn, $G_T=0$. Trọng số $\gamma^k$ đọc như xác suất còn chạy: cộng theo lúc dừng cho $G_0=1{,}75$. Hệ thức truy hồi và chặn $R_{\max}/(1-\gamma)$ (20 ở xe đua); tính ngược trên quỹ đạo mẫu cho mọi $G_t$, cùng $G_0=1{,}75$. Câu hỏi $\gamma=1$: $G_0=-5$; xe có thể ở lại Mát nên lợi tức ngẫu nhiên.

**Thứ tự trên deck:** `L02-4-00` → `L02-4-01` → `L02-4-02` → `L02-4-04` → `L02-4-03` → `L02-4-05` → `L02-4-06` → `L02-4-07` → `L02-4-08`.

#### `L02-4-00` Lợi tức chiết khấu (trang tiêu đề mạch)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `class="strand-title"`.
- **Mặt trang:**
  - khóa: "hệ thức truy hồi của lợi tức · chặn của lợi tức khi phần thưởng bị chặn · trạng thái hấp thụ thay trạng thái kết thúc · tác tử cận thị và tác tử nhìn xa · hệ số chiết khấu như xác suất không dừng mỗi bước"
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "hệ số chiết khấu · lợi tức chiết khấu · hệ thức truy hồi · trạng thái hấp thụ".

#### `L02-4-01` Luôn chậm: tổng phần thưởng không hữu hạn
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Luôn chậm, $T=\infty$: tổng $1+1+1+\cdots$ vô hạn."
  - "Chỉ chậm ở Nóng: cũng vô hạn, không so được."
  - bảng:

    | bước $k$ | $0$ | $1$ | $2$ | $3$ | $\to\infty$ |
    |---|---|---|---|---|---|
    | phần thưởng | $\tA1$ | $\tA1$ | $\tA1$ | $\tA1$ |  |
    | tổng | $1$ | $2$ | $3$ | $4$ | $\infty$ |
    | trọng số $(\tfrac12)^k$ | $1$ | $\tfrac12$ | $\tfrac14$ | $\tfrac18$ |  (hiện dần) |
    | tổng có trọng số | $1$ | $1{,}5$ | $1{,}75$ | $1{,}875$ | $2$ (hiện dần) |

  - "Hệ số chiết khấu (discount factor) $\tfrac12$: tổng về $\frac{1}{1-1/2}=2$." (hiện dần 1)
- **Số đếm:** n = 37 (23 âm tiết + 4 công thức nội dòng + 10 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-4-02` Lợi tức chiết khấu
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "Trọng số giảm, tổng hữu hạn."
  - "**Trực quan.** Chờ thêm một bước: nhân thêm $\tB\gamma$."
  - "**Định nghĩa.** Lợi tức chiết khấu (discounted return):"
  - hiển thị: $$G_t=\sum_{k=0}^{\infty}\underbrace{\tB{\gamma^k}}_{(1)}\,\underbrace{\tA{R_{t+k+1}}}_{(2)}=\tA{R_{t+1}}+\tB\gamma\,\tA{R_{t+2}}+\tB{\gamma^2}\tA{R_{t+3}}+\cdots$$
  - chú giải: "(1) trọng số · (2) phần thưởng"
  - hiển thị: $$\tB\gamma\in[0,1],\qquad T=\infty\ \Rightarrow\ \tB\gamma\lt 1$$
  - "Nhanh ở Mát, xe ở lại Mát mãi: $\tA2+\tB{\tfrac12}\cdot\tA2+\tB{\tfrac14}\cdot\tA2+\cdots=4$."
- **Số đếm:** n = 38 (36 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-4-04` Trọng số $1,\gamma,\gamma^2,\dots$
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "Hệ số chiết khấu quyết định phần thưởng xa nặng bao nhiêu."
  - hình: `discount-weights-slide.svg`
  - "Cận thị (myopic): $\tB\gamma=0$, chỉ tính phần thưởng kế."
  - "Nhìn xa (farsighted): $\tB\gamma$ gần 1; bước 7: $\tB{0{,}9}^{7}\approx0{,}48$."
- **Số đếm:** n = 30 (27 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-4-03` Trạng thái hấp thụ
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "Quỹ đạo mẫu dừng ở $T=4$: kéo dài dãy thưởng bằng 0."
  - hình: `absorbing-state-slide.svg` (short-l)
  - "**Định nghĩa.** Trạng thái hấp thụ (absorbing state): trạng thái kết thúc tự về chính nó, thưởng 0."
  - hiển thị: $$\tA{R_k}=0\ \ (k>T)\ \Longrightarrow\ G_T=\sum_{k=0}^{\infty}\tB{\gamma^k}\,\tA{R_{T+k+1}}=0$$
- **Số đếm:** n = 30 (29 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-4-05` Trọng số $\gamma^k$ như xác suất còn chạy
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "**Giả thiết:** mỗi bước, một đồng xu riêng cho dừng, xác suất $1-\tB\gamma$."
  - hình: `survival-process.svg`
  - hiển thị: $$G_0=\tB{\tfrac12}\cdot\tA2+\tB{\tfrac14}\cdot\tA{(2+1)}+\tB{\tfrac18}\cdot\tA{(2+1+2)}+\tB{\tfrac18}\cdot\tA{(2+1+2-10)}=1{,}75$$
  - "**Kết luận:** $\tB\gamma\lt 1$ như dừng ngẫu nhiên; $G_0$ là trung bình tổng thưởng theo đồng xu."
- **Số đếm:** n = 29 (26 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-4-06` Hệ thức truy hồi (recursion) và chặn của lợi tức
- **Dữ liệu:** `data-buoc="tinh-chat"`, `class="compact"`.
- **Mặt trang:**
  - "Lùi một lượt, có mọi $G_t$."
  - "**Trực quan.** Luôn chậm: $\tfrac12+\tfrac14+\cdots=\tfrac12\cdot(1+\tfrac12+\cdots)$; $G_0=1+\tfrac12\cdot2$."
  - "**Mệnh đề.** (a) Truy hồi; (b) chặn khi $\tB\gamma\lt 1$:"
  - hiển thị: $$G_t=\underbrace{\tA{R_{t+1}}}_{(1)}+\tB\gamma\,\underbrace{\bigl(\tA{R_{t+2}}+\tB\gamma\,\tA{R_{t+3}}+\cdots\bigr)}_{(2)\,=\,G_{t+1}},\qquad G_T=0$$
  - hiển thị: $$\lvert\tA{R_k}\rvert\le \tA{R_{\max}}\ \Longrightarrow\ \lvert G_t\rvert\le \tA{R_{\max}}\underbrace{\bigl(1+\tB\gamma+\tB{\gamma^2}+\cdots\bigr)}_{(3)}=\frac{\tA{R_{\max}}}{1-\tB\gamma}$$
  - chú giải: "(1) thưởng kế · (2) lợi tức sau · (3) tổng trọng số"
  - "**Ý nghĩa:** mọi cách lái, $\lvert G_t\rvert\le\lvert\tA{-10}\rvert/(1-\tfrac12)$, tức 20." (hiện dần)
- **Số đếm:** n = 40 (35 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-4-07` Ví dụ: tính ngược lợi tức của quỹ đạo mẫu
- **Dữ liệu:** `data-buoc="vi-du"`, `class="compact"`.
- **Mặt trang:**
  - hình: `return-backward-base.svg` (short-l)
  - hình: `return-backward-l1.svg` (short-l) (hiện dần 1)
  - hình: `return-backward-l2.svg` (short-l) (hiện dần 2)
  - hình: `return-backward-l3.svg` (short-l) (hiện dần 3)
  - hình: `return-backward-l4.svg` (short-l) (hiện dần 4)
  - bảng:

    | $t$ | $\tA{R_{t+1}}$ | $G_t=\tA{R_{t+1}}+\tfrac12G_{t+1}$ |
    |---|---|---|
    | $3$ | $\tA{-10}$ | $-10+\tfrac12\cdot0=-10$ (hiện dần) |
    | $2$ | $\tA2$ | $2+\tfrac12\cdot(-10)=-3$ (hiện dần) |
    | $1$ | $\tA1$ | $1+\tfrac12\cdot(-3)=-0{,}5$ (hiện dần) |
    | $0$ | $\tA2$ | $2+\tfrac12\cdot(-0{,}5)=1{,}75$ (hiện dần) |

  - "Một lượt lùi cho mọi $G_t$."
  - "**Cách khác:** cộng chuỗi, cùng 1,75." (hiện dần 5)
  - "**Diễn giải:** −10 đến muộn nên chỉ góp $-1{,}25$." (hiện dần 6)
  - "Mọi $G_t$ trong $[-20,20]$: khớp chặn (b)." (hiện dần 7)
- **Số đếm:** n = 28 (24 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-4-08` Câu hỏi: lợi tức khi $\gamma=1$
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** $\tB\gamma=1$: $G_0$ của quỹ đạo mẫu bằng bao nhiêu?"
  - "(A) −5 · (B) 1,75 · (C) không xác định"
  - "**Lời giải:** (A): dừng ở $T=4$, $G_0=2+1+2-10$." (hiện dần)
  - "Xe có thể ở lại Mát: lợi tức ngẫu nhiên, chưa so được." (hiện dần)
- **Số đếm:** n = 39 (35 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

### Mạch 5. Chính sách, giá trị trạng thái và giá trị hành động (`#/5`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 12 trang, 24 phút)

**Câu chuyện.** Từ Mát, $\gamma=\tfrac12$: một cách lái cho nhiều lợi tức (hình trục số), nên cần một số. Trạng thái đủ để dự báo, nên chính sách chọn theo trạng thái (bảng $\pi_1$ và một chính sách ngẫu nhiên). Xác suất một nhánh là tích các xác suất chọn và phản hồi, như $\tfrac14$, không tùy bước bắt đầu. Phân phối của $S_k$ cho thưởng trung bình mỗi bước; cộng có trọng số được $3{,}5$, định nghĩa $v_\pi$ đặt tên cho số đó; từ Nóng được $2{,}5$. Hai nhánh ở Mát: chậm một lần rồi theo $\pi_1$ cho $2{,}75<3{,}5$; định nghĩa $q_\pi$; tính giá trị là dự đoán, dùng phép so để chọn là điều khiển. Câu hỏi $q_{\pi_1}(\mathrm N,\mathrm{nh})=-10$; giá trị chỉ đo phần thưởng đã đặt.

**Thứ tự trên deck:** `L02-5-00` → `L02-5-01` → `L02-5-02` → `L02-5-03` → `L02-5-04` → `L02-5-05` → `L02-5-06` → `L02-5-07` → `L02-5-08` → `L02-5-09` → `L02-5-10` → `L02-5-11`.

#### `L02-5-00` Chính sách, giá trị trạng thái và giá trị hành động (trang tiêu đề mạch)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `class="strand-title"`.
- **Mặt trang:**
  - khóa: "chính sách như phân phối hành động theo trạng thái · chính sách tất định như trường hợp riêng · giá trị trạng thái như kỳ vọng của lợi tức · giá trị hành động với hành động đầu cố định · bài toán dự đoán và bài toán điều khiển"
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "chính sách trên trạng thái · giá trị trạng thái · giá trị hành động · dự đoán và điều khiển".

#### `L02-5-01` Một cách lái, nhiều lợi tức
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Từ Mát, $\tB\gamma=\tfrac12$: lợi tức đổi theo lần chạy."
  - hình: `return-range.svg`
  - "**Kết luận:** một cách lái có thể cho nhiều lợi tức; so cách lái cần một số."
- **Số đếm:** n = 26 (25 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-5-02` Chính sách trên trạng thái
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Trạng thái đủ để dự báo, nên chính sách chọn theo trạng thái."
  - bảng:

    | $\tC\pi(a\mid s)$ | chậm | nhanh |
    |---|---|---|
    | $\tC{\pi_1}$, Mát | $0$ | $1$ |
    | $\tC{\pi_1}$, Nóng | $1$ | $0$ |
    | $\tC\pi$ ngẫu nhiên, Mát | $0{,}7$ | $0{,}3$ |

  - "**Định nghĩa.** Chính sách trên trạng thái: mỗi $s$ một phân phối trên hành động, không đổi theo $t$."
  - hiển thị: $$\tC\pi(a\mid s)\ge0,\qquad\sum_{a}\tC\pi(a\mid s)=1$$
- **Số đếm:** n = 39 (30 âm tiết + 2 công thức nội dòng + 7 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-5-03` Xác suất nhánh: không tùy bước bắt đầu
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - hình: `policy-tree.svg`
  - hiển thị: $$\Pr_{\tC\pi}(A_0,\tA{R_1},S_1,\dots,S_2\mid S_0)=\textstyle\prod_{k=0}^{1}\underbrace{\tC\pi(A_k\mid S_k)}_{(1)}\,\underbrace{p(S_{k+1},\tA{R_{k+1}}\mid S_k,A_k)}_{(2)}$$
  - chú giải: "(1) tác tử chọn · (2) môi trường phản hồi"
  - "Nhánh tô trên cây: $1\cdot\tfrac12\cdot1\cdot\tfrac12=\tfrac14$."
- **Số đếm:** n = 14 (13 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-5-04` Ví dụ: lợi tức trung bình của $\pi_1$, trạng thái Mát
- **Dữ liệu:** `data-buoc="vi-du"`, `class="compact"`.
- **Mặt trang:**
  - hình: `state-distribution.svg` (short-l)
  - hiển thị: $$\mathbb E_{\tC{\pi_1}}\bigl[G_0\mid S_0=\mathrm M\bigr]=\sum_{k}\underbrace{\tB{\gamma^k}}_{(1)}\,\underbrace{\mathbb E[\tA{R_{k+1}}]}_{(2)}=2+1{,}5\cdot\bigl(\tfrac12+\tfrac14+\cdots\bigr)=3{,}5$$ (hiện dần 2)
  - chú giải: "(1) trọng số · (2) thưởng trung bình, $k\ge1$: $\tfrac12\cdot\tA2+\tfrac12\cdot\tA1=1{,}5$" (hiện dần 2)
  - "**Lưu ý:** thưởng bị chặn, $\tB\gamma\lt 1$: $\lvert G_0\rvert\le20$, nên đổi được chỗ kỳ vọng và tổng." (hiện dần 2)
- **Số đếm:** n = 24 (20 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-5-05` Hàm giá trị trạng thái
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "**Trực quan.** Lợi tức trung bình từ $s$."
  - "**Định nghĩa.** Hàm giá trị trạng thái (state-value function), khi $\tB\gamma\lt 1$ hoặc lượt chắc chắn kết thúc dưới $\tC\pi$:"
  - hiển thị: $$\tD{v_{\tC\pi}}(s)=\underbrace{\mathbb E_{\tC\pi}}_{(1)}\bigl[\underbrace{G_t}_{(2)}\mid\underbrace{S_t=s}_{(3)}\bigr]$$
  - chú giải: "(1) trung bình theo $\tC\pi\cdot p$ · (2) lợi tức · (3) xuất phát ở $s$"
  - hiển thị: $$\tD{v_{\pi_1}}(\mathrm M)=3{,}5,\qquad \tD{v_{\pi_{\mathrm{ch}}}}(\mathrm M)=\tD{v_{\pi_{\mathrm{ch}}}}(\mathrm N)=2$$
- **Số đếm:** n = 40 (35 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-5-06` Ví dụ: giá trị của $\pi_1$, trạng thái Nóng
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Từ Nóng: thưởng đầu 1 thay vì 2."
  - hiển thị: $$\tD{v_{\pi_1}}(\mathrm N)=\tA1+1{,}5\cdot\bigl(\tfrac12+\tfrac14+\cdots\bigr)=2{,}5$$
  - hình: `racing-values-slide.svg`
  - "**Lưu ý:** thưởng trung bình không đổi nên cộng gọn; luôn nhanh: đổi theo bước."
- **Số đếm:** n = 23 (23 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-5-07` Hai nhánh ở Mát: ấn định hành động đầu
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "$v$ cho Mát một số; so nhanh với chậm: chậm một lần, rồi theo $\tC{\pi_1}$."
  - hình: `q-two-branches.svg`
  - "Luôn chậm, giá trị 2, đổi mọi bước; ở đây chỉ đổi bước đầu."
- **Số đếm:** n = 29 (27 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-5-08` Ví dụ: chậm ở Mát, rồi theo $\pi_1$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Chậm giữ xe ở Mát, rồi $\tC{\pi_1}$ chọn nhanh."
  - bảng:

    | $k$ | $0$ | $1$ | $2$ | $3$ | $\dots$ |
    |---|---|---|---|---|---|
    | thưởng trung bình, chậm trước | $\tA1$ | $\tA2$ | $1{,}5$ | $1{,}5$ | $\dots$ |
    | thưởng trung bình, nhanh trước | $\tA2$ | $1{,}5$ | $1{,}5$ | $1{,}5$ | $\dots$ |
    | trọng số $\tB{\gamma^k}$ | $1$ | $\tfrac12$ | $\tfrac14$ | $\tfrac18$ | $\dots$ |

  - hiển thị: $$1+\tfrac12\cdot2+1{,}5\cdot\bigl(\tfrac14+\tfrac18+\cdots\bigr)=1+1+0{,}75=2{,}75\ \lt\ 3{,}5$$
  - "**Diễn giải:** khác ở $k=0,1$: $(1-2)+\tfrac12(2-1{,}5)=-0{,}75$, tức $2{,}75-3{,}5$." (hiện dần)
- **Số đếm:** n = 29 (13 âm tiết + 4 công thức nội dòng + 12 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-5-09` Hàm giá trị hành động
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "**Trực quan.** Làm $a$ một lần, rồi theo $\tC\pi$."
  - "**Định nghĩa.** Hàm giá trị hành động (action-value function):"
  - chú giải: "(1) hành động đầu ấn định"
  - hiển thị: $$\tD{q_{\tC\pi}}(s,a)=\mathbb E_{\tC\pi}\bigl[G_t\mid S_t=s,\ \underbrace{A_t=a}_{(1)}\bigr]$$
  - hình: `q-two-branches-filled.svg`
- **Số đếm:** n = 24 (22 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-5-10` Dự đoán và điều khiển
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Phép so $3{,}5>2{,}75$ đã chọn giữa hai hành động."
  - hình: `predict-control-racing.svg`
  - "**Nhận xét.** Dự đoán (prediction): tính giá trị của chính sách cho trước."
  - "Điều khiển (control): tìm chính sách tốt nhất."
- **Số đếm:** n = 30 (29 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-5-11` Câu hỏi: giá trị của nhanh ở Nóng
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** $\tD{q_{\pi_1}}(\mathrm N,\mathrm{nh})$ bằng bao nhiêu? Đây là dự đoán hay điều khiển?"
  - "(A) 2,5 · (B) −10 · (C) 0"
  - "**Lời giải:** (B), dự đoán: nhận −10, hết lượt, (A) là $\tD{v_{\pi_1}}(\mathrm N)$." (hiện dần)
  - "Giá trị chỉ đo phần thưởng đã đặt." (hiện dần)
- **Số đếm:** n = 39 (37 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

### Mạch 6. Thiết kế phần thưởng (`#/6`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 14 trang, 25 phút)

**Câu chuyện.** CoastRunners: thuyền tối ưu đúng điểm được thưởng, không về đích. Phần thưởng đặc tả điều cần đạt; thưởng thưa thì học chậm, thêm thưởng phải giữ thứ tự. Cộng hằng số khi lượt không kết thúc dịch đều mọi giá trị ($b=-1$: 3,5 thành 1,5; 2 thành 0); ở xe đua lượt kết thúc được, chi phí $c>12{,}5$ làm quá nhiệt tốt hơn; mệnh đề cộng hằng số với tổng trọng số đến lúc dừng. Thưởng mục tiêu phụ chỉ hướng nhưng tạo vòng thưởng dương; định hình theo thế năng cộng khi lên, trừ khi xuống; tổng $F$ co lại; mệnh đề $v'_\pi=v_\pi-\Phi$; bảng trên xe đua giữ chênh lệch. Câu hỏi: thưởng thêm 1 khi Nóng về Mát không chắc giữ thứ tự (bảng so với thế năng). Cuối mạch: bài tập tổng hợp 02.21 (robot mê cung) và lời giải.

**Thứ tự trên deck:** `L02-6-00` → `L02-6-01` → `L02-6-02` → `L02-6-03` → `L02-6-04` → `L02-6-05` → `L02-6-06` → `L02-6-07` → `L02-6-08` → `L02-6-09` → `L02-6-10` → `L02-6-11` → `L02-6-12` → `L02-6-13`.

#### `L02-6-00` Thiết kế phần thưởng (trang tiêu đề mạch)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `class="strand-title"`.
- **Mặt trang:**
  - khóa: "phần thưởng cho điều cần đạt, không cho cách đạt · độ dịch giá trị khi cộng hằng số · vòng thưởng dương từ thưởng mục tiêu phụ · phép định hình theo thế năng giữ thứ tự chính sách"
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "phần thưởng là đặc tả · cộng hằng số · thưởng mục tiêu phụ · định hình theo thế năng".

#### `L02-6-01` Ứng dụng: thuyền đua CoastRunners
- **Dữ liệu:** `data-buoc="ung-dung"`.
- **Mặt trang:**
  - "$\tD{v_{\pi_1}}(\mathrm M)=3{,}5$ chỉ đo phần thưởng đã đặt."
  - hình: `coastrunners-loop-slide.svg`
  - "Thưởng theo điểm, thuyền quay vòng ăn điểm, không về đích."
  - "Tác tử tối ưu đúng đại lượng được thưởng."
- **Số đếm:** n = 27 (26 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-6-02` Phần thưởng đặc tả điều cần đạt, không đặc tả cách đạt
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - hình: `sparse-dense-reward.svg`
  - "**Lưu ý:** thưa thì học chậm."
  - "Thêm thưởng để học nhanh; chính sách hơn vẫn phải hơn."
- **Số đếm:** n = 17 (17 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-6-03` Cộng hằng số khi lượt không kết thúc
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Chi phí thời gian: cộng $b$ mỗi bước."
  - hiển thị: $$\tA{R'_k}=\tA{R_k}+b\quad\Longrightarrow\quad G'=G+b\underbrace{\sum_{k=0}^{\infty}\tB{\gamma^k}}_{(1)}=G+\frac{b}{1-\tB\gamma}$$
  - chú giải: "(1) tổng trọng số các bước"
  - "$\tB\gamma\lt 1$, lượt không kết thúc: giá trị dịch đều, thứ tự giữ."
  - "$b=-1$; $\tC{\pi_1}$ và luôn chậm không vào Q: 3,5 thành 1,5, 2 thành 0." (hiện dần)
- **Số đếm:** n = 40 (36 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-6-04` Ví dụ: chi phí mỗi bước ở xe đua
- **Dữ liệu:** `data-buoc="vi-du"`, `class="compact"`.
- **Mặt trang:**
  - "Lượt kết thúc được thì lượng cộng khác."
  - "Mỗi chuyển, kể cả vào Quá nhiệt, thêm $b=-c$."
  - "**Nhắc lại:** $\tC{\pi_1}$ chậm ở Nóng, $\tD{v_{\pi_1}}(\mathrm N)=2{,}5$, xe không dừng."
  - hiển thị: $$\begin{aligned}\tD{q'_{\pi_1}}(\mathrm N,\mathrm{ch})&=2{,}5+\frac{-c}{1-\tfrac12}\\&=2{,}5-2c\\ \tD{q'_{\pi_1}}(\mathrm N,\mathrm{nh})&=-10-c\end{aligned}$$
  - hình: `step-penalty-threshold-slide.svg`
- **Số đếm:** n = 27 (24 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-6-05` Cộng hằng số khi lượt kết thúc được
- **Dữ liệu:** `data-buoc="tinh-chat"`, `class="compact"`.
- **Mặt trang:**
  - "**Mệnh đề.** $\tB\gamma\lt 1$, cộng $b$ đến lúc dừng:"
  - hiển thị: $$\tD{v'_{\tC\pi}}(s)=\tD{v_{\tC\pi}}(s)+b\,\underbrace{\mathbb E_{\tC\pi}\bigl[\textstyle\sum_{k=0}^{T-1}\tB{\gamma^k}\bigm|S_0=s\bigr]}_{(1)}$$
  - hình: `constant-shift-weights.svg` (short-l)
  - "**Chứng minh.** Cộng từng số hạng, lấy kỳ vọng." (hiện dần)
  - "**Ý nghĩa:** thứ tự có thể đổi khi $c\gt 12{,}5$." (hiện dần)
- **Số đếm:** n = 26 (23 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-6-06` Thưởng mục tiêu phụ và vòng thưởng dương
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Hằng số không chỉ hướng; thưởng theo trạng thái thì chỉ hướng."
  - "**Nhận xét.** Thưởng tới gần mục tiêu phụ (subgoal reward), ra xa không trừ."
  - hình: `subgoal-loop.svg`
- **Số đếm:** n = 26 (26 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-6-07` Định hình theo thế năng (potential-based shaping)
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - hình: `potential-loop.svg` (short-l)
  - "**Trực quan.** Lên cộng, xuống trừ."
  - "**Định nghĩa.** $\Phi(s)$: thế năng, cao ở trạng thái tốt, 0 khi kết thúc. Thưởng thêm:"
  - hiển thị: $$F(s,a,s')=\underbrace{\tB\gamma\,\Phi(s')}_{(1)}-\underbrace{\Phi(s)}_{(2)}$$
  - chú giải: "(1) sau, chiết khấu · (2) trước"
- **Số đếm:** n = 28 (27 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-6-08` Thưởng thêm co lại trên hai quỹ đạo từ Mát
- **Dữ liệu:** `data-buoc="khac"`, `class="compact"`.
- **Mặt trang:**
  - "Mát sang Nóng: $-1$ ngay, không chờ $-10$."
  - "$\Phi$: Mát 1, an toàn; Nóng, Quá nhiệt 0."
  - hiển thị: $$F(\mathrm M,\mathrm{ch},\mathrm M)=\tB{\tfrac12}\cdot1-1=-\tfrac12$$
  - hình: `shaping-telescoping.svg`
  - "Tổng tiến về $-1$; luôn chậm: lợi tức 2 thành $2-1=1$." (hiện dần)
- **Số đếm:** n = 28 (23 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30.

#### `L02-6-09` Định hình theo thế năng giữ thứ tự các chính sách
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "Mọi quỹ đạo co lại."
  - "**Mệnh đề.** Với $\tB\gamma\lt 1$, mọi $\tC\pi$:"
  - hiển thị: $$\tD{v'_{\tC\pi}}(s)=\tD{v_{\tC\pi}}(s)-\underbrace{\Phi(s)}_{(1)},\qquad \tD{q'_{\tC\pi}}(s,a)=\tD{q_{\tC\pi}}(s,a)-\Phi(s)$$
  - chú giải: "(1) chung cho mọi chính sách"
  - "**Chứng minh.** Tổng chiết khấu của $F$ co lại còn $-\Phi(S_0)$." (hiện dần)
  - "**Ý nghĩa:** thứ tự giữ nguyên." (hiện dần)
- **Số đếm:** n = 34 (30 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-6-10` Định hình trên xe đua
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "Trừ $\Phi$, không cần cộng $F$ trên từng quỹ đạo."
  - bảng:

    | Chính sách | $\tD{v'_\pi}(\mathrm M)$ | $\tD{v'_\pi}(\mathrm N)$ |
    |---|---|---|
    | $\tC{\pi_1}$ | $3{,}5-1=2{,}5$ | $2{,}5-0=2{,}5$ |
    | $\tC{\pi_{\mathrm{ch}}}$ | $2-1=1$ | $2-0=2$ |
    | chênh lệch | $1{,}5$ | $0{,}5$ |

  - hiển thị: $$\tD{q'_{\pi_1}}(\mathrm M,\mathrm{ch})=2{,}75-1=1{,}75\lt 2{,}5=\tD{v'_{\pi_1}}(\mathrm M)$$ (hiện dần)
  - "Chênh lệch giữ nguyên, nên thứ tự giữ." (hiện dần)
  - "Định hình CoastRunners: vòng ăn điểm vẫn tốt nhất; thưởng gốc sai thì sửa đặc tả." (hiện dần)
- **Số đếm:** n = 38 (32 âm tiết + 2 công thức nội dòng + 4 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-6-11` Câu hỏi: thưởng khi xe từ Nóng về Mát
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Thêm 1 khi Nóng về Mát: mỗi vòng thêm bao nhiêu, thứ tự chắc giữ?"
  - "**Lời giải:** thêm 1; không chắc giữ." (hiện dần)
  - bảng: (hiện dần)

    | Đường | Đề bài | Thế năng, $\Phi(\mathrm M)=1$ |
    |---|---|---|
    | $\mathrm N\to\mathrm M$ | $+1$ | $\tfrac12\cdot1-0=+\tfrac12$ |
    | $\mathrm M\to\mathrm N$ | $0$ | $\tfrac12\cdot0-1=-1$ |
    | $\mathrm M\to\mathrm N\to\mathrm M$, $\tB\gamma=\tfrac12$ | $0+\tfrac12\cdot1=\tfrac12$ | $-1+\tfrac12\cdot\tfrac12=-\tfrac34$ |

  - "**Kết luận:** thế năng trừ lại khi rời Mát." (hiện dần)
- **Số đếm:** n = 38 (33 âm tiết + 0 công thức nội dòng + 5 chữ trong bảng + 0 nhãn dài); trần 40.

#### `L02-6-12` Bài tập 02.21: robot chạy mê cung không tiến bộ
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "Bài toán mới, cùng khái niệm."
  - "Mê cung hữu hạn, chuyển tất định, ban đầu chọn đều bốn hướng."
  - "Thưởng +1 khi thoát, còn lại 0, $\tB\gamma=1$."
  - "Học xong không thoát nhanh hơn."
  - "**Câu hỏi:** (a) $G_0$ khi thoát sau $k$ bước?"
  - "(b) Vì sao học không cải thiện?"
  - "(c) Hai cách sửa để đường ngắn lợi tức lớn hơn."
- **Số đếm:** n = 60 (57 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.

#### `L02-6-13` Bài tập 02.21: lời giải
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "**Lời giải:**"
  - "(a) $G_0=1$ mọi độ dài." (hiện dần)
  - "(b) Chọn đều chắc thoát, đạt tối đa 1." (hiện dần)
  - "(c) Chi phí 1 mỗi bước: $G_0=-k$." (hiện dần)
  - "Hoặc $\tB\gamma\in(0,1)$: $G_0=\tB{\gamma}^{k-1}$." (hiện dần)
  - "Thế năng: mọi đường thoát cùng thành $1-\Phi(S_0)$, vẫn hòa: không sửa được." (hiện dần)
- **Số đếm:** n = 39 (34 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.

### Mạch 7. Tổng kết (`#/7`, `data-mach="tong-ket"`, 7 trang, 7 phút)

**Câu chuyện.** Sơ đồ của bài: mỗi ô lấp giới hạn của ô trước; lớp sau thêm thẻ điều kiện A–D. Bảng tổng kết đặt từng thẻ vào hàng kết quả, kèm giả thiết không được bỏ và công thức. Trang vấn đề trung tâm gom bảng: A, B, C đủ để giá trị xác định; D để giá trị đo đúng; giới hạn: khi thưởng trung bình đổi theo bước, $v_\pi$ chưa cộng gọn. Bốn câu hỏi tự kiểm tra lần lượt kiểm A, B, C, D; tiếp theo là bài tập về nhà theo mạch, tài liệu tham khảo và một dòng sang Bài 03.

**Thứ tự trên deck:** `L02-7-00` → `L02-7-01` → `L02-7-03` → `L02-7-02` → `L02-7-04` → `L02-7-05` → `L02-7-06`.

#### `L02-7-00` Tổng kết (trang tiêu đề mạch)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `class="strand-title"`.
- **Mặt trang:**
  - khóa: "tính Markov của biểu diễn · hàm động lực của MDP hữu hạn · hệ thức truy hồi và chặn của lợi tức · giá trị trạng thái và giá trị hành động · cách sửa phần thưởng giữ nguyên bài toán"
- **Số đếm:** không tính (bìa hoặc trang tiêu đề mạch).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "mẫu chuyển · tính Markov · lợi tức chiết khấu · hàm giá trị · thiết kế phần thưởng".

#### `L02-7-01` Tổng kết: sơ đồ của bài
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - "Mỗi ô lấp giới hạn của ô trước."
  - hình: `chapter-structure-answer-base.svg`
  - hình: `chapter-structure-answer-l1.svg` (hiện dần 1)
- **Số đếm:** n = 8 (8 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.

#### `L02-7-03` Tổng kết: bảng theo thẻ A–D
- **Dữ liệu:** `data-buoc="tong-ket"`, `class="compact"`.
- **Mặt trang:**
  - bảng:

    | Kết quả | Giả thiết không được bỏ | Công thức |
    |---|---|---|
    | **A** Lịch sử, quan sát / đầy đủ: Markov | tập hữu hạn | $X_t=H_t$; / $O_t=S_t$: $p(s',\tA r\mid s,a)$ (hiện dần) |
    | **B** Truy hồi; / chặn khi $\tB\gamma\lt 1$ | $\lvert\tA R\rvert\le\tA{R_{\max}}$ | $G_t=\tA{R_{t+1}}+\tB\gamma G_{t+1}$, $G_T=0$ / $\lvert G_t\rvert\le\tA{R_{\max}}/(1-\tB\gamma)$ (hiện dần) |
    | **B, C** $\tD{v_{\tC\pi}}$, $\tD{q_{\tC\pi}}$ xác định | $\tC\pi$ trên trạng thái; / $\tB\gamma\lt 1$ hoặc chắc / kết thúc dưới $\tC\pi$ | $\tD{v_{\tC\pi}}(s)=\mathbb E_{\tC\pi}[G_t\mid S_t=s]$ / $\tD{q_{\tC\pi}}(s,a)=\mathbb E_{\tC\pi}[G_t\mid S_t=s,A_t=a]$ (hiện dần) |
    | **D** Cộng hằng số: thứ tự giữ | $\tB\gamma\lt 1$, / không kết thúc | $\tA{R'}=\tA R+b\ \Rightarrow\ \tD{v'_{\tC\pi}}=\tD{v_{\tC\pi}}+\frac{b}{1-\tB\gamma}$ (hiện dần) |
    | **D** Thế năng: tổng $F$ / co lại, thứ tự giữ | $\tB\gamma\lt 1$, / $\Phi=0$ khi kết thúc | $\tA{R'}=\tA R+F$, $F=\tB\gamma\Phi(s')-\Phi(s)$ / $\Rightarrow\ \tD{v'_{\tC\pi}}=\tD{v_{\tC\pi}}-\Phi$ (hiện dần) |

- **Số đếm:** n = 59 (0 âm tiết + 0 công thức nội dòng + 59 chữ trong bảng + 0 nhãn dài); trần 60.

#### `L02-7-02` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Mô tả tương tác thế nào để mỗi cách hành động có giá trị xác định?"
  - "Từ bảng: đủ" (hiện dần)
  - "**A** biểu diễn Markov;" (hiện dần)
  - "**B** $\tB\gamma\lt 1$ hoặc chắc kết thúc dưới $\tC\pi$;" (hiện dần)
  - "**C** $\tC\pi$ trên trạng thái." (hiện dần)
  - "**D** Đo đúng: thưởng đặc tả điều cần đạt." (hiện dần)
  - "**Lưu ý:** khi thưởng trung bình đổi theo bước, $\tD{v_{\tC\pi}}$ chưa cộng gọn." (hiện dần)
- **Số đếm:** n = 60 (56 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.

#### `L02-7-04` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - "Một khung hình không cho hướng bóng: Markov không?"
  - "Tiếp diễn, cắt sau 50 bước, thưởng dương: $\tB\gamma=1$ được?"
  - "Đổi hành động đầu: so $\tD{q_{\tC\pi}}$ với gì? Tính $\tD{q_{\tC\pi}}$: dự đoán hay điều khiển?"
  - "Điều hòa thưởng mỗi lần bật, cần mát đều: định hình theo thế năng sửa được?"
- **Số đếm:** n = 60 (57 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.

#### `L02-7-05` Bài tập về nhà
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "Mỗi bài xếp vào mạch cuối cùng mà nó cần."
  - bảng:

    | Mục | Bài tập |
    |---|---|
    | 2. Mẫu chuyển | 02.18 |
    | 3. Tính Markov, MDP hữu hạn | 02.9, 02.10, 02.19 |
    | 4. Lợi tức chiết khấu | 02.11–02.14 |
    | 5. Giá trị | 02.15, 02.16 |
    | 6. Thiết kế phần thưởng | 02.17, 02.20, 02.21 (đã chữa), 02.22, 02.23 |

  - "02.1–02.8: trong ghi chú bài giảng."
  - "Ghi chú bài giảng · Bài tập"
- **Số đếm:** n = 44 (22 âm tiết + 0 công thức nội dòng + 22 chữ trong bảng + 0 nhãn dài); trần 60.

#### `L02-7-06` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`.
- **Mặt trang:**
  - "Sutton và Barto (2018). *Reinforcement Learning: An Introduction*, chương 3."
  - "Szepesvári (2010). *Algorithms for Reinforcement Learning*, chương 2."
  - "Ng, Harada và Russell (1999). Policy invariance under reward transformations."
  - "Clark và Amodei (2016). Faulty reward functions in the wild."
  - "Tài liệu Gymnasium 1.4.0."
  - "Klein và Abbeel. CS188, UC Berkeley."
  - "Bài 03: hệ thức giữa giá trị các trạng thái kề nhau."
- **Số đếm:** n = 60 (60 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.

## 4. Danh sách hình theo trang

Mọi hình là SVG trong `img/lec-02/`, không ảnh raster. Bảng sinh từ deck bản cuối. Cột "So với bản 4": "có" là tệp đã có trong danh sách hình bản 4; "mới" là tệp thêm khi dựng deck (lớp chồng của `figure.trace-stack` hay hình thay bảng, chữ theo NT30). Mỗi mạch nội dung có ít nhất một hình (NT29).

| Trang | Hình | Hiện dần | Cỡ | So với bản 4 |
|---|---|---|---|---|
| `L02-1-04` | `chapter-structure-slide.svg` | — | short-l | có |
| `L02-1-06` | `racing-mdp-slide.svg` | — | mặc định | có |
| `L02-1-07` | `inventory-day.svg` | — | mặc định | có |
| `L02-1-08` | `gym-step.svg` | — | mặc định | có |
| `L02-1-10` | `racing-question-base.svg` | — | mặc định | mới |
| `L02-1-10` | `racing-question-l1.svg` | lớp 1 | mặc định | mới |
| `L02-2-01` | `agent-environment-loop-slide.svg` | — | mặc định | có |
| `L02-2-03` | `agent-boundary-slide.svg` | — | mặc định | có |
| `L02-2-02` | `transition-tuple.svg` | — | short | mới |
| `L02-2-04` | `trajectory-graph.svg` | — | short-l | mới |
| `L02-2-06` | `episodic-continuing.svg` | — | short-l | mới |
| `L02-2-05` | `termination-truncation-slide.svg` | — | mặc định | có |
| `L02-3-01` | `indicator-histories-slide.svg` | — | mặc định | có |
| `L02-3-04` | `same-observation-node-base.svg` | — | short | mới |
| `L02-3-04` | `same-observation-node-l1.svg` | lớp 1 | short | mới |
| `L02-3-05` | `full-partial-observation-slide.svg` | — | mặc định | có |
| `L02-3-05` | `full-partial-observation-slide-nhom.svg` | lớp 1 | mặc định | mới |
| `L02-3-06` | `window-aliasing.svg` | — | mặc định | có |
| `L02-3-07` | `dynamics-graph.svg` | — | short-l | mới |
| `L02-3-09` | `mdp-observation.svg` | — | short-l | có |
| `L02-4-04` | `discount-weights-slide.svg` | — | mặc định | có |
| `L02-4-03` | `absorbing-state-slide.svg` | — | short-l | có |
| `L02-4-05` | `survival-process.svg` | — | mặc định | có |
| `L02-4-07` | `return-backward-base.svg` | — | short-l | mới |
| `L02-4-07` | `return-backward-l1.svg` | lớp 1 | short-l | mới |
| `L02-4-07` | `return-backward-l2.svg` | lớp 2 | short-l | mới |
| `L02-4-07` | `return-backward-l3.svg` | lớp 3 | short-l | mới |
| `L02-4-07` | `return-backward-l4.svg` | lớp 4 | short-l | mới |
| `L02-5-01` | `return-range.svg` | — | mặc định | mới |
| `L02-5-03` | `policy-tree.svg` | — | mặc định | có |
| `L02-5-04` | `state-distribution.svg` | — | short-l | mới |
| `L02-5-06` | `racing-values-slide.svg` | — | mặc định | có |
| `L02-5-07` | `q-two-branches.svg` | — | mặc định | có |
| `L02-5-09` | `q-two-branches-filled.svg` | — | mặc định | mới |
| `L02-5-10` | `predict-control-racing.svg` | — | mặc định | có |
| `L02-6-01` | `coastrunners-loop-slide.svg` | — | mặc định | có |
| `L02-6-02` | `sparse-dense-reward.svg` | — | mặc định | mới |
| `L02-6-04` | `step-penalty-threshold-slide.svg` | — | mặc định | có |
| `L02-6-05` | `constant-shift-weights.svg` | — | short-l | mới |
| `L02-6-06` | `subgoal-loop.svg` | — | mặc định | có |
| `L02-6-07` | `potential-loop.svg` | — | short-l | mới |
| `L02-6-08` | `shaping-telescoping.svg` | — | mặc định | có |
| `L02-7-01` | `chapter-structure-answer-base.svg` | — | mặc định | mới |
| `L02-7-01` | `chapter-structure-answer-l1.svg` | lớp 1 | mặc định | mới |

44 tệp SVG trên deck. Trace-stack (`figure.trace-stack`, lớp sau là `img.fragment`): `L02-1-10` (đồ thị và lớp lời giải), `L02-3-04` (nút cùng quan sát và khung đối chứng), `L02-4-07` (bốn lớp tính ngược), `L02-7-01` (sơ đồ và thẻ A–D). `L02-3-05` thêm lớp nhóm `full-partial-observation-slide-nhom.svg` theo cùng cách.

Không dùng trên deck (còn trong thư mục): `absorbing-state.svg`, `agent-boundary.svg`, `agent-environment-loop.svg`, `aliasing-pair-deck.svg`, `aliasing-pair.svg`, `chapter-structure-2.svg`, `chapter-structure-3.svg`, `chapter-structure-4.svg`, `chapter-structure-answer.svg`, `chapter-structure.svg`, `coastrunners-loop.svg`, `delayed-feedback.svg`, `discount-weights.svg`, `full-partial-observation.svg`, `goal-hole-threshold.svg`, `incentive-maze.svg`, `incentive-threshold.svg`, `indicator-histories.svg`, `interaction-timeline.svg`, `learning-signals.svg`, `markov-summary.svg`, `maze-local.svg`, `maze-mdp.svg`, `maze-observations.svg`, `maze-policy-path.svg`, `observability.svg`, `observation-window.svg`, `prediction-control.svg`, `racing-mdp.svg`, `racing-question.svg`, `racing-values.svg`, `return-backward.svg`, `rl-components.svg`, `same-observation-node.svg`, `source-maze-values.svg`, `source-maze.svg`, `source-policy.svg`, `source-tictactoe.svg`, `source-values.svg`, `state-observation-representation.svg`, `state-observation.svg`, `step-penalty-threshold.svg`, `termination-truncation.svg`.

## 5. Số trang và thời gian

| Mạch | Trang | Phút |
|---|---|---|
| 1. Mở đầu | 10 | 14 |
| 2. Mẫu chuyển và ranh giới tác tử–môi trường | 8 | 13 |
| 3. Tính Markov và quá trình quyết định Markov hữu hạn | 12 | 21 |
| 4. Lợi tức chiết khấu | 9 | 16 |
| 5. Chính sách, giá trị trạng thái và giá trị hành động | 12 | 24 |
| 6. Thiết kế phần thưởng | 14 | 25 |
| 7. Tổng kết | 7 | 7 |
| **Cộng** | **72** | **120** |

≤ 72 trang (NT-RL-15); 30 phút còn lại của ba tiết cho bài tập.

## 6. Bảng mật độ

Đo bằng `deck_lint.py --counts` trên deck bản cuối (2026-12-24). Cột: âm tiết ngoài KaTeX (a), công thức nội dòng (b), chữ trong ô bảng (c), âm tiết nhãn hình dài hơn 5 âm tiết (d). 65 trang được đếm; deck_lint báo trung vị 30 trên 65 trang nội dung, 29 trang trên 30. Phát hiện còn lại đã chấp nhận: FIG30 ở `L02-3-04` (40, trần 40 của điều phối viên) và ba NOTECOPY ở `L02-1-04` (tên mạch trong ghi chú diễn giả).

| Trang | Tiêu đề | n | a + b + c + d | Trần |
|---|---|---|---|---|
| `L02-1-02` | Tiên quyết và quy ước | 38 | 36 + 2 + 0 + 0 | 40 |
| `L02-1-03` | Mục tiêu học tập | 56 | 55 + 1 + 0 + 0 | 60 |
| `L02-1-04` | Nội dung | 41 | 41 + 0 + 0 + 0 | 60 (hình) |
| `L02-1-05` | Bài toán: mô tả tương tác để mỗi cách hành động có một giá trị | 36 | 8 + 0 + 28 + 0 | 40 |
| `L02-1-06` | Ví dụ: xe đua ba trạng thái | 29 | 27 + 2 + 0 + 0 | 30 (hình) |
| `L02-1-07` | Ứng dụng: quản lý tồn kho | 23 | 23 + 0 + 0 + 0 | 30 (hình) |
| `L02-1-08` | Ứng dụng: môi trường mô phỏng Gymnasium | 23 | 23 + 0 + 0 + 0 | 30 (hình) |
| `L02-1-09` | Vấn đề trung tâm | 22 | 22 + 0 + 0 + 0 | 40 |
| `L02-1-10` | Câu hỏi: khi nào xe đua chạy mãi | 30 | 28 + 2 + 0 + 0 | 30 (hình) |
| `L02-2-01` | Một bước tương tác của xe đua | 29 | 28 + 1 + 0 + 0 | 30 (hình) |
| `L02-2-03` | Ranh giới tác tử–môi trường | 30 | 30 + 0 + 0 + 0 | 30 (hình) |
| `L02-2-02` | Mẫu chuyển | 30 | 30 + 0 + 0 + 0 | 30 (hình) |
| `L02-2-04` | Ví dụ: quỹ đạo mẫu của xe đua | 28 | 25 + 0 + 3 + 0 | 30 (hình) |
| `L02-2-06` | Nhiệm vụ theo lượt và nhiệm vụ tiếp diễn | 30 | 30 + 0 + 0 + 0 | 30 (hình) |
| `L02-2-05` | Kết thúc và cắt lượt | 29 | 29 + 0 + 0 + 0 | 30 (hình) |
| `L02-2-07` | Câu hỏi: kết thúc hay cắt lượt | 40 | 38 + 2 + 0 + 0 | 40 |
| `L02-3-01` | Ví dụ: đèn báo không đủ để dự báo | 30 | 29 + 1 + 0 + 0 | 30 (hình) |
| `L02-3-02` | Tính Markov của một biểu diễn | 39 | 34 + 5 + 0 + 0 | 40 |
| `L02-3-03` | Lịch sử và quan sát đầy đủ (full observability) có tính Markov | 40 | 38 + 2 + 0 + 0 | 40 |
| `L02-3-04` | Ý tưởng chứng minh: lịch sử và quan sát đầy đủ | 40 | 40 + 0 + 0 + 0 | 40 (hình) |
| `L02-3-05` | So sánh: quan sát đầy đủ và quan sát một phần (partial observability) | 30 | 30 + 0 + 0 + 0 | 60 (hình) |
| `L02-3-06` | Cửa sổ quan sát trên đèn báo | 30 | 28 + 2 + 0 + 0 | 30 (hình) |
| `L02-3-07` | Hàm động lực | 28 | 27 + 1 + 0 + 0 | 30 (hình) |
| `L02-3-08` | Xác suất chuyển | 39 | 35 + 4 + 0 + 0 | 40 |
| `L02-3-11` | Phần thưởng kỳ vọng | 40 | 39 + 1 + 0 + 0 | 40 |
| `L02-3-09` | Quá trình quyết định Markov hữu hạn (finite MDP) | 30 | 28 + 2 + 0 + 0 | 30 (hình) |
| `L02-3-10` | Câu hỏi: phần thưởng kỳ vọng | 32 | 29 + 3 + 0 + 0 | 40 |
| `L02-4-01` | Luôn chậm: tổng phần thưởng không hữu hạn | 37 | 23 + 4 + 10 + 0 | 40 |
| `L02-4-02` | Lợi tức chiết khấu | 38 | 36 + 2 + 0 + 0 | 40 |
| `L02-4-04` | Trọng số $1,\gamma,\gamma^2,\dots$ | 30 | 27 + 3 + 0 + 0 | 30 (hình) |
| `L02-4-03` | Trạng thái hấp thụ | 30 | 29 + 1 + 0 + 0 | 30 (hình) |
| `L02-4-05` | Trọng số $\gamma^k$ như xác suất còn chạy | 29 | 26 + 3 + 0 + 0 | 30 (hình) |
| `L02-4-06` | Hệ thức truy hồi (recursion) và chặn của lợi tức | 40 | 35 + 5 + 0 + 0 | 40 |
| `L02-4-07` | Ví dụ: tính ngược lợi tức của quỹ đạo mẫu | 28 | 24 + 4 + 0 + 0 | 30 (hình) |
| `L02-4-08` | Câu hỏi: lợi tức khi $\gamma=1$ | 39 | 35 + 4 + 0 + 0 | 40 |
| `L02-5-01` | Một cách lái, nhiều lợi tức | 26 | 25 + 1 + 0 + 0 | 30 (hình) |
| `L02-5-02` | Chính sách trên trạng thái | 39 | 30 + 2 + 7 + 0 | 40 |
| `L02-5-03` | Xác suất nhánh: không tùy bước bắt đầu | 14 | 13 + 1 + 0 + 0 | 30 (hình) |
| `L02-5-04` | Ví dụ: lợi tức trung bình của $\pi_1$, trạng thái Mát | 24 | 20 + 4 + 0 + 0 | 30 (hình) |
| `L02-5-05` | Hàm giá trị trạng thái | 40 | 35 + 5 + 0 + 0 | 40 |
| `L02-5-06` | Ví dụ: giá trị của $\pi_1$, trạng thái Nóng | 23 | 23 + 0 + 0 + 0 | 30 (hình) |
| `L02-5-07` | Hai nhánh ở Mát: ấn định hành động đầu | 29 | 27 + 2 + 0 + 0 | 30 (hình) |
| `L02-5-08` | Ví dụ: chậm ở Mát, rồi theo $\pi_1$ | 29 | 13 + 4 + 12 + 0 | 40 |
| `L02-5-09` | Hàm giá trị hành động | 24 | 22 + 2 + 0 + 0 | 30 (hình) |
| `L02-5-10` | Dự đoán và điều khiển | 30 | 29 + 1 + 0 + 0 | 30 (hình) |
| `L02-5-11` | Câu hỏi: giá trị của nhanh ở Nóng | 39 | 37 + 2 + 0 + 0 | 40 |
| `L02-6-01` | Ứng dụng: thuyền đua CoastRunners | 27 | 26 + 1 + 0 + 0 | 30 (hình) |
| `L02-6-02` | Phần thưởng đặc tả điều cần đạt, không đặc tả cách đạt | 17 | 17 + 0 + 0 + 0 | 30 (hình) |
| `L02-6-03` | Cộng hằng số khi lượt không kết thúc | 40 | 36 + 4 + 0 + 0 | 40 |
| `L02-6-04` | Ví dụ: chi phí mỗi bước ở xe đua | 27 | 24 + 3 + 0 + 0 | 30 (hình) |
| `L02-6-05` | Cộng hằng số khi lượt kết thúc được | 26 | 23 + 3 + 0 + 0 | 30 (hình) |
| `L02-6-06` | Thưởng mục tiêu phụ và vòng thưởng dương | 26 | 26 + 0 + 0 + 0 | 30 (hình) |
| `L02-6-07` | Định hình theo thế năng (potential-based shaping) | 28 | 27 + 1 + 0 + 0 | 30 (hình) |
| `L02-6-08` | Thưởng thêm co lại trên hai quỹ đạo từ Mát | 28 | 23 + 5 + 0 + 0 | 30 (hình) |
| `L02-6-09` | Định hình theo thế năng giữ thứ tự các chính sách | 34 | 30 + 4 + 0 + 0 | 40 |
| `L02-6-10` | Định hình trên xe đua | 38 | 32 + 2 + 4 + 0 | 40 |
| `L02-6-11` | Câu hỏi: thưởng khi xe từ Nóng về Mát | 38 | 33 + 0 + 5 + 0 | 40 |
| `L02-6-12` | Bài tập 02.21: robot chạy mê cung không tiến bộ | 60 | 57 + 3 + 0 + 0 | 60 |
| `L02-6-13` | Bài tập 02.21: lời giải | 39 | 34 + 5 + 0 + 0 | 40 |
| `L02-7-01` | Tổng kết: sơ đồ của bài | 8 | 8 + 0 + 0 + 0 | 60 (hình) |
| `L02-7-03` | Tổng kết: bảng theo thẻ A–D | 59 | 0 + 0 + 59 + 0 | 60 |
| `L02-7-02` | Tổng kết: vấn đề trung tâm | 60 | 56 + 4 + 0 + 0 | 60 |
| `L02-7-04` | Tổng kết: câu hỏi tự kiểm tra | 60 | 57 + 3 + 0 + 0 | 60 |
| `L02-7-05` | Bài tập về nhà | 44 | 22 + 0 + 22 + 0 | 60 |
| `L02-7-06` | Tài liệu tham khảo | 60 | 60 + 0 + 0 + 0 | 60 |

## 7. Lệch dàn ý, xử lý và điểm chưa chắc (lịch sử bản 1–4)

Mục này giữ nguyên từ bản 4. Những gì deck đổi sau đó ghi ở mục 8; nơi hai mục khác nhau, mục 8 và deck đúng.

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

## 8. Lệch so với bản 4 khi dựng deck

Căn cứ: bảng xử lý deck `scratchpad/lec02/deck-xu-ly-v1.md` … `deck-xu-ly-v4.md` (và quyết định điều phối viên `quyet-dinh-deck-v1.md` … `-v4.md`) qua năm vòng chấm deck theo mạch. Mục 1–6 ở trên đã theo deck.

| # | Lệch | Trang | Lý do | Bảng xử lý |
|---|---|---|---|---|
| 1 | Trang "Xác suất chuyển và phần thưởng kỳ vọng" tách hai: `L02-3-08` "Xác suất chuyển" (bảng $p$) và trang mới `L02-3-11` "Phần thưởng kỳ vọng" (bảng $r$), đặt giữa `L02-3-08` và `L02-3-09`; deck 71 → 72 trang | `L02-3-08`, `L02-3-11` | trang quá dày, hai định nghĩa một trang; dùng chỗ trống tới trần 72; mã mới để giữ mọi mã cũ; dòng "Trực quan." lên trước định nghĩa (NT-RL-14) | v2, v3 |
| 2 | Đổi chỗ trạng thái hấp thụ và hình trọng số: `L02-4-02` → `L02-4-04` → `L02-4-03` → `L02-4-05` | `L02-4-03`, `L02-4-04` | `L02-4-03` chen giữa định nghĩa $\gamma$ và trực giác về $\gamma$; câu dẫn `L02-4-03` "Quỹ đạo mẫu dừng ở $T=4$: kéo dài dãy thưởng bằng 0." | v1 |
| 3 | Mạch 2 sắp lại: `L02-2-01` → `L02-2-03` → `L02-2-02` → `L02-2-04` → `L02-2-06` → `L02-2-05` → `L02-2-07` | mạch 2 | Mạch dẫn dắt: ranh giới đi ngay sau hình một bước; theo lượt/tiếp diễn trước kết thúc/cắt lượt, để "chạy mãi: phải cắt" dẫn vào cắt lượt; khóa trang `L02-2-00` đổi theo | v2 |
| 4 | Mạch 7: `L02-7-01` → `L02-7-03` → `L02-7-02`; `L02-7-03` thành "Tổng kết: bảng theo thẻ A–D", chữ thẻ đầu mỗi hàng; `L02-7-02` mở danh sách bằng "Từ bảng: đủ" và gắn A–D | mạch 7 | Mạch dẫn dắt của mạch 7 chỉ 8,0 ở vòng 4: bảng đặt từng thẻ của sơ đồ vào hàng kết quả, rồi câu trả lời gom bảng, thay vì chép lại thẻ; "đủ" thay "cần" vì A–C là điều kiện đủ (rà độ chính xác bản 5) | v4 (bản 5) |
| 5 | Hình chồng lớp `figure.trace-stack`: `L02-1-10` (`racing-question-base` + `-l1`, lời giải tô cạnh "cạnh xanh: không vào Q"); `L02-3-04` (`same-observation-node-base` + `-l1`, khung đối chứng hiện cùng Lời giải); `L02-4-07` (`return-backward-base` + `-l1` … `-l4`, từng bước lùi); `L02-7-01` (`chapter-structure-answer-base` + `-l1`, thẻ A–D) | bốn trang | hình `L02-1-10` cũ lặp `L02-1-06`; lời giải và khung đối chứng phải hiện sau câu hỏi; tính ngược hiện từng bước cùng hàng bảng | v1, v3, v4 |
| 6 | Hình mới thay chữ hay bảng (NT30, NT29): `transition-tuple.svg` (`L02-2-02`), `trajectory-graph.svg` (`L02-2-04`), `episodic-continuing.svg` (`L02-2-06`), `dynamics-graph.svg` (`L02-3-07`), `state-distribution.svg` (`L02-5-04`), `q-two-branches-filled.svg` (`L02-5-09`), `sparse-dense-reward.svg` (`L02-6-02`), `constant-shift-weights.svg` (`L02-6-05`), `potential-loop.svg` (`L02-6-07`), `full-partial-observation-slide-nhom.svg` (`L02-3-05`) | nhiều trang | chấm Trực quan hóa: chữ hay bảng thay được bằng hình; cột "So với bản 4" ở mục 4 | v1–v3 |
| 7 | `L02-5-01` thành hình có số: bỏ bảng hai cách lái, `return-range.svg` cỡ đầy đủ, tiêu đề "Một cách lái, nhiều lợi tức" | `L02-5-01` | trang bị trừ nhiều nhất ở vòng 1; bảng lặp hình; kết luận yếu (NT30) | v1, v2 |
| 8 | `L02-6-11` thành bảng có số: `Đường \| Đề bài \| Thế năng` với N→M, M→N, M→N→M có chiết khấu; "Kết luận: thế năng trừ lại khi rời Mát." | `L02-6-11` | Lời giải một dòng, không có số (NT30) | v2, v3 |
| 9 | Nguồn ví dụ xe đua: dòng `p.source-note` "Theo CS188 (Klein, Abbeel)." ở `L02-1-06`; "Klein và Abbeel. CS188, UC Berkeley." ở `L02-7-06` | `L02-1-06`, `L02-7-06` | ví dụ chung cần nguồn (quyết định điều phối viên 1, vòng 2); không ghi năm vì không xác minh được | v2, v4 |
| 10 | Tiêu đề đổi: `L02-1-05` "…mô tả tương tác để mỗi cách hành động có một giá trị"; `L02-2-04` "Ví dụ: quỹ đạo mẫu của xe đua"; `L02-4-01` "Luôn chậm: …"; `L02-4-06` thêm "(recursion)"; `L02-5-03` "Xác suất nhánh: không tùy bước bắt đầu"; `L02-6-05` "Cộng hằng số khi lượt kết thúc được"; `L02-6-08` "…trên hai quỹ đạo từ Mát" | bảy trang | khớp câu hỏi trung tâm; một tên cho quỹ đạo mẫu và cho "luôn chậm" trong cả deck; tên tiếng Anh ở lần đầu; tiêu đề nêu đúng phạm vi mệnh đề và ví dụ | v1–v4 |
| 11 | Mục tiêu 5 trên `L02-1-03`: "Phát hiện thưởng lệch, sửa thưởng giữ thứ tự." | `L02-1-03` | phủ cả hai vế của mạch 6 (phát hiện và sửa giữ thứ tự) | bản nháp deck đầu |
| 12 | Mệnh đề cộng hằng số và định hình (`L02-6-05`, `L02-6-09`) và hàng 5 bảng `L02-7-03` chỉ giả thiết $\gamma<1$ | `L02-6-05`, `L02-6-09`, `L02-7-03` | khớp Mệnh đề 02.18, 02.20 của ghi chú (rà độ chính xác, bản 3) | v3 |
| 13 | Cỡ hình chỉnh để vừa khung: `L02-1-04` `short-l` (SVG rộng 1312); `L02-5-03` hình cỡ đầy đủ, công thức `\textstyle\prod`; `L02-2-04`, `L02-3-07` thêm `class="compact"` | các trang nêu | `footer_check` báo chạm đáy; chữ hình ≥ 16 px ở cỡ 1280 | v2–v4 |

Không lệch: bìa, tiên quyết và các trang mở giữ như quyết định vòng 3; `L02-2-07` giữ câu hỏi kiểm định nghĩa; dòng Bài 03 ở `L02-7-06` giữ (NT9); mọi `data-slide-id` của bản 4 còn nguyên.
