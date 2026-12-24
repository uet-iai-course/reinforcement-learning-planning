# Storyboard Bài 03: Phương trình Bellman (dựng lại theo NT-RL-14; bản 2, G4 sửa theo cổng NT v1, 2026-12-24)

Tệp này thay toàn bộ storyboard cũ (deck 72 trang, robot thu gom lon, đợt 2026-10-12 và 2026-11-13); bản cũ còn trong lịch sử git. Hai tệp `storyboard-mdp-replanned.md`, `detailed-slide-plan.md` là kế hoạch của bản cũ, không dùng. Deck dựng lại toàn bộ, bỏ `data-slide-id` cũ (NT-RL-15(g)); tên tệp giữ.

- **Deck:** `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` (viết lại; tên tệp giữ để không gãy liên kết), `<html lang="vi" data-lecture="03">`, tiêu đề mới "Phương trình Bellman".
- **Nguồn nội dung (P1):** dàn ý `planning/lec-03/outline.md` (G1: mục 1–3, mục 7, mục 8 và "Chốt của điều phối viên"); ghi chú bản 2 `materials/lec-03/lecture-note.md` (commit 8fe9873); số liệu `scratchpad/lec03/so-lieu/so-lieu.md` (khớp mọi số của dàn ý); hình `img/lec-03/` theo `scratchpad/lec03/hinh/danh-sach.md`; deck nguồn `RL-hk2-2025-2026/lecture2-3-MDPswithKeyConcepts.pptx` tr. 28, 30–35, 41–48, 50, 54–58 và `lecture04-solving-MDP.pdf` tr. 4–9 (phần tối ưu, lệch P1 đã chốt ở rủi ro 1 của dàn ý).
- **Quy tắc:** NT1–NT34, P1–P11 (`AGENTS.md`, "Tham số trang chiếu của học phần"), NT-RL-7 … NT-RL-18 (đặc biệt NT-RL-13, -14, -15, -18), TB1–TB33, VP1–VP25, VP-RL-11, `CLAUDE.md` mục "Deck structure and content", luật cố định `tools/courses/rl-plan/luat-co-dinh.md`. Mặt trang và ghi chú diễn giả viết theo `no-ai-slop` chế độ Edit.
- **Bài khái niệm có thuật toán vòng rút gọn** (GC-RL-20, dàn ý mục 2): mạch 2, 3, 5, 6 đi theo chu trình khái niệm TB27; thuật toán chính "giải hệ Bellman" (`ĐÁNH-GIÁ-GIẢI-HỆ`) đi vòng rút gọn: một bước tính tay ở trang ý tưởng (`L03-4-01`), listing (`L03-4-02`, `L03-4-03`), chạy tay hiện dần ngay sau (`L03-4-04` … `L03-4-06`), trang "Cài đặt" (`L03-4-07`), trang "Hội tụ: phép giải trực tiếp" (`L03-4-08`).
- **Ghi chú diễn giả** chỉ giảng lại ý đã có trên mặt trang (TB9), cộng điều kiện kỹ thuật bị lược, số hiệu và nguồn. Trang vượt trần không được xử lý bằng cách chuyển ý chính xuống ghi chú diễn giả. Mục "Ghi chú diễn giả" dưới đây ghi ý chính (40–150 âm tiết khi viết thành lời; trang chứng minh, lời giải đến khoảng 250); người viết deck viết thành câu.
- **Số đếm mật độ** ở mục này là **số đo** bằng `scratchpad/lec03/sb/dem_mat_do.py` (dùng thẳng `syll`, `n_inl`, `words`, `svg_labels`, `CAP60_TITLE` của `deck_lint.py`): âm tiết ngoài KaTeX, cộng 1 cho mỗi `$…$` nội dòng, chữ trong ô bảng trừ số và công thức, nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, ghi chú diễn giả, chữ trong `<pre>` không tính. Người viết deck đo lại bằng `deck_lint.py --course rl-plan --counts`. Trần theo lint: 40; trang có hình 30; 60 khi tiêu đề khớp `CAP60_TITLE` ("Mục tiêu học tập", "Nội dung", "Tổng kết: …", "Tài liệu tham khảo") và trang "Bài tập: …" không có "Lời giải:". Trang "Ý tưởng chứng minh: …", "Hội tụ: …" được 50 theo NT-RL-15(b), nhưng lint chỉ cho 40, nên storyboard giữ chúng ≤ 40. Trang bảng phải có tiêu đề "Tổng kết: …" mới được 60.
- **Quy ước viết mục "Mặt trang":** mỗi dòng `"…"` là một `<p>` hay `<li>`; `câu nối:` là câu nối ≤ 8 chữ, chỉ đặt khi tiêu đề chưa nêu chỗ chuyển (tính vào mật độ, thường là dòng đầu); `hộp:` là khung câu hỏi; `hiển thị:` là công thức hiển thị; `chú giải:` là dòng `.formula-legend`; `bảng:` kèm các hàng; `hình:` nêu tệp SVG trong `img/lec-03/`; `nguồn:` là dòng `.source-note`; `listing:` là khối `pre.algo-listing` (→ là một TAB); "(hiện dần)" là fragment.
- **Số hiệu khối** theo ghi chú bản 2: Bổ đề 03.1 (hai tầng kỳ vọng), Bổ đề 03.2 (tính Markov của phần tương lai), Mệnh đề 03.3 ($q_\pi$ theo $v_\pi$), Mệnh đề 03.4 ($v_\pi$ theo $q_\pi$), Định lý 03.5 (phương trình Bellman kỳ vọng), Hệ quả 03.6 (cho $q_\pi$), Nhận xét 03.7, Định nghĩa 03.8 ($P_\pi$, $r_\pi$), Mệnh đề 03.9 (dạng ma trận), Định lý 03.10 (nghiệm duy nhất), Thuật toán 03.11 (`ĐÁNH-GIÁ-GIẢI-HỆ`), Nhận xét 03.12 (chi phí), Định nghĩa 03.13 (thứ tự), Định nghĩa 03.14 ($v_*$, $q_*$, chính sách tối ưu), Nhận xét 03.15, Định nghĩa 03.16 (chính sách tham lam), Định lý 03.17 (chứng nhận tối ưu), Hệ quả 03.18 (cho $q_*$), Nhận xét 03.19 (giới hạn); Ví dụ 03.1–03.10; Tình huống 03.1 (lưới $5\times5$), 03.2 (CartPole). Trên mặt trang, "(… 03.k)" xuất hiện nhiều nhất một lần mỗi trang; phần lớn số hiệu đặt ở ghi chú diễn giả (TB7).
- **Số bài tập** theo bảng đổi số của điều phối viên (2026-12-24, thay dàn ý mục 7) và bảng mạch của `exercises.md`: ghi chú 03.1–03.6; `exercises.md` 03.7 (S&B 3.18–3.19), 03.8 (3.25–3.28), 03.9 (3.13), 03.10 (3.17), 03.11 (3.14, lưới $5\times5$), 03.12 (3.29), 03.13 (3.23, robot $q_*$), 03.14 (3.22, bài tổng hợp). Trang "Bài tập: …": 03.11 cuối mạch 4 (`L03-4-10`), 03.8 (`L03-6-11`) rồi bài tổng hợp 03.14 có đề và lời giải trên mặt trang (`L03-6-12`, `L03-6-13`) ở cuối mạch 6, mạch nội dung cuối, theo luật cố định (dòng 14), NT-RL-14 bước 10, TB32 và quyết định của điều phối viên sau cổng NT v1. Liên kết "Trùng trang chiếu" của 03.14: `#/6/13` (đề) và `#/6/14` (lời giải); bảng mạch của `exercises.md` (đang ghi 03.14 ở mạch 7) và dòng "Trùng trang chiếu" (BT-RL-9) cập nhật ở G6.

## 1. Câu hỏi, luận điểm, mục tiêu, khung chung

**Câu hỏi trung tâm (trang `L03-1-07`, đúng câu của ghi chú):** Khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách?

**Luận điểm bìa (NT11, NT-RL-8, ≤ 22 âm tiết; dàn ý rủi ro 12, phương án 1):** "Giá trị mỗi trạng thái là kỳ vọng của phần thưởng một bước cộng giá trị chiết khấu của trạng thái kế." (22 âm tiết, một câu, không `<br>`). Lệch dàn ý: "trung bình" đổi thành "kỳ vọng" theo TB26 ("kỳ vọng" cho biến ngẫu nhiên), cùng số âm tiết; mọi từ đã có sau Bài 02. Điều kiện $\gamma<1$, MDP hữu hạn và phần tối ưu ở ghi chú diễn giả của bìa và ở `L03-7-02`.

**Mục tiêu học tập (trang `L03-1-03`, NT-RL-13):** mở bằng "Sau bài này, sinh viên có thể:" (7 âm tiết); năm dòng, mỗi mạch nội dung một dòng (luật cố định "3–5 dòng", TB19). Lệch dàn ý (sáu dòng): gộp mục tiêu 1 và 2 của ghi chú thành dòng 1 (giữ cả tính Markov và tính dừng); dòng 2 giữ vế "hệ suy biến" của mục tiêu 4; dòng "giải hệ" thêm vế chi phí; dòng 5 viết theo mục tiêu 6 của ghi chú, không dùng ký hiệu (NT9). Vế "phương trình tối ưu không là hệ tuyến tính" của mục tiêu 6 ở ghi chú diễn giả và ở `L03-6-09`, `L03-7-02`.

1. Viết phương trình Bellman, chỉ chỗ dùng tính Markov, tính dừng. (11 âm tiết; mạch 2)
2. Giải thích nghiệm duy nhất và khi nào hệ suy biến. (11; mạch 3)
3. Giải hệ Bellman, ước lượng chi phí. (7; mạch 4)
4. So sánh chính sách, định nghĩa giá trị tối ưu. (10; mạch 5)
5. Chứng nhận tối ưu, đọc chính sách từ giá trị hành động. (12; mạch 6)

Số đo 58 ≤ 60; mỗi dòng ≤ 12.

**Bảng mục tiêu → trang → bài tập (NT34; đủ sáu mục tiêu của ghi chú; số bài tập mới):**

| Mục tiêu của ghi chú | Dòng của deck | Trang sinh viên làm đúng động từ | Trang phục vụ | Bài tập trong ghi chú | Bài tập trong `exercises.md` |
|---|---|---|---|---|---|
| 1. Viết phương trình Bellman kỳ vọng cho $v_\pi$, $q_\pi$ và hai hệ thức; kiểm tại một trạng thái | 1 | `L03-2-01`, `L03-2-05`, `L03-2-07` (dòng thay số tại Nóng), `L03-2-10` | `L03-2-01` … `L03-2-10` | 03.1 | 03.7, 03.9, 03.10, 03.11, 03.12 |
| 2. Chỉ ra bước dùng tính Markov và tính dừng | 1 (gộp) | `L03-2-08` (câu hỏi của bước then chốt) | `L03-2-03`, `L03-2-08` | 03.1(c) | 03.7 |
| 3. Lập $P_\pi$, $r_\pi$, giải hệ bằng tay và bằng mã; chi phí | 3 | `L03-3-02`, `L03-4-01`, `L03-4-04` … `L03-4-06`, `L03-4-09`, `L03-4-10` | `L03-3-03`, `L03-4-02` … `L03-4-08` | 03.3 | 03.11, 03.12, 03.14 |
| 4. Giải thích vì sao hệ có nghiệm duy nhất khi $\gamma<1$; một chính sách làm hệ suy biến khi $\gamma=1$ | 2 | `L03-3-06` (câu hỏi bước then chốt), `L03-3-07`, `L03-3-08` | `L03-3-04` … `L03-3-07` | 03.2 | — (dàn ý mục 7: không có bài giáo trình phù hợp) |
| 5. So sánh theo thứ tự bộ phận; định nghĩa $v_*$, $q_*$, chính sách tối ưu | 4 | `L03-5-02`, `L03-5-06` | `L03-5-01` … `L03-5-05` | 03.4 | 03.8, 03.14 |
| 6. Viết phương trình Bellman tối ưu; chứng nhận; đọc chính sách từ $q_*$; vì sao không là hệ tuyến tính | 5 | `L03-6-03`, `L03-6-08`, `L03-6-10`, `L03-6-12`, `L03-6-13` | `L03-6-01` … `L03-6-13` | 03.5, 03.6 | 03.8, 03.12, 03.13, 03.14 |

Mỗi trang nội dung ghi mục tiêu nó phục vụ (trường "Mục tiêu", theo **số dòng của deck** 1–5); trang khung (bìa, tiên quyết, mục tiêu, nội dung, tiêu đề mạch, tài liệu) không tính.

**Khung lý thuyết chung:**

- *Bài toán trung tâm:* khi biết hàm động lực $p$ của một MDP hữu hạn, tính giá trị $v_\pi$ của một chính sách cho trước (đánh giá chính sách), rồi đặc trưng chính sách tốt nhất bằng một phương trình.
- *Đối tượng chung:* MDP hữu hạn $(\mathcal S,\mathcal A,p)$, $\mathcal S^+$, $\gamma$; $p(s'\mid s,a)$, $r(s,a)$; chính sách trên trạng thái $\pi(a\mid s)$; $v_\pi$, $q_\pi$; $P_\pi$, $r_\pi$; $v_*$, $q_*$; chính sách tham lam.
- *Giả thiết (phát biểu một lần ở `L03-1-02` dưới tên "giả thiết chung", TB28 Đ7):* các tập hữu hạn; luật của môi trường và chính sách không đổi theo thời gian; phần thưởng bị chặn; $0\le\gamma<1$. Trường hợp $\gamma=1$ chỉ ở phản ví dụ `L03-3-07`, ở câu hỏi của bước then chốt `L03-3-06` và ở bài tập, mỗi lần kiểm trực tiếp định thức và nêu lượt kết thúc chắc chắn (rủi ro 13).
- *Chuỗi định nghĩa → kết quả → phương pháp:* truy hồi của lợi tức (Bài 02) → tính Markov của phần tương lai → $q_\pi$ theo $v_\pi$, $v_\pi$ theo $q_\pi$ → phương trình Bellman cho $v_\pi$, $q_\pi$ → dạng ma trận, nghiệm duy nhất → thuật toán giải hệ → thứ tự bộ phận, $v_*$, $q_*$ → phương trình Bellman tối ưu, định lý chứng nhận → đọc chính sách tối ưu từ $q_*$.
- *Giới hạn:* cần $p$; khoảng $\tfrac23n^3$ phép tính cho mỗi chính sách; phương trình tối ưu phi tuyến; $\lvert\mathcal A\rvert^n$ chính sách tất định; sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn (Szepesvári 2010, chốt rủi ro 2). Ý về bài sau chỉ ở một dòng của "Tài liệu tham khảo" (NT-RL-9).

**Ánh xạ trình tự NT-RL-14 (bài khái niệm, GC-RL-20; thuật toán giải hệ vòng rút gọn):**

| Bước NT-RL-14 | Nơi trên deck |
|---|---|
| 1 bài toán | `L03-1-05` (đánh giá chính sách; bảng cách tính của Bài 02, chọn đều "?") |
| 2 ví dụ chung | `L03-1-06` (xe đua và năm chính sách, theo CS188 của Klein và Abbeel) |
| 3 ứng dụng có nguồn | `L03-1-08` (tồn kho, Szepesvári 2010; backgammon của Tesauro và AlphaZero, Bertsekas 2020); nguồn ở dòng nguồn, ghi chú diễn giả và `L03-7-07` |
| 4 tính chất | mạch 2 (Bổ đề 03.2, Mệnh đề 03.3, 03.4, Định lý 03.5, Hệ quả 03.6) và mạch 3 (Mệnh đề 03.9, Định lý 03.10), chu trình TB27 |
| 5 ý tưởng + một cập nhật tính tay | `L03-4-01` (giải một lần hệ $n$ ẩn; nghịch đảo $2\times2$ cho $\pi_1$ ra $(3{,}5;2{,}5)$) |
| 6 listing + chạy tay | `L03-4-02`, `L03-4-03` (listing chia hàm con `LẬP-HỆ`, `GIẢI-TUYẾN-TÍNH`, `KIỂM-PHẦN-DƯ`, `TÍNH-Q`); `L03-4-04` … `L03-4-06` (chạy tay trên luôn nhanh, hiện dần) |
| 7 cài đặt | `L03-4-07` (điểm lưu ý, tên hàm như ghi chú: `lap_he`, `giai_tuyen_tinh`, `kiem_phan_du`, `tinh_q`) |
| 8 đánh giá | `L03-4-08` "Hội tụ: phép giải trực tiếp" (dừng sau hữu hạn phép tính, thời gian, bộ nhớ, dữ liệu; "Bảo đảm:") |
| 9 cải tiến | mạch 5 (so sánh mọi chính sách, $v_*$), mạch 6 (phương trình tối ưu, chứng nhận, giới hạn) |
| 10 câu hỏi, bài tập | "Câu hỏi:" cuối mỗi mạch `L03-1-09`, `L03-2-10`, `L03-3-08`, `L03-4-09`, `L03-5-06`, `L03-6-10`, `L03-7-05`; câu hỏi của bước then chốt `L03-2-08`, `L03-3-06`, `L03-6-06`; "Bài tập: …" `L03-4-10` (03.11), `L03-6-11` (03.8); bài tổng hợp có lời giải `L03-6-12`, `L03-6-13` (03.14) ở cuối mạch 6, mạch nội dung cuối |
| Tổng kết (TB32) | mạch 7 |

**Chu trình khái niệm TB27 theo mạch** (bài toán → trực quan → định nghĩa → kết quả → ví dụ; kiểm tra ở cuối):

| Mạch | Bài toán | Trực quan | Định nghĩa | Kết quả | Ví dụ | Kiểm tra |
|---|---|---|---|---|---|---|
| 2 | `L03-2-01` (câu nối: kiểm $3{,}5$ bằng một bước) | `L03-2-01` (cây một bước), `L03-2-02` (lợi tức tách) | không áp dụng ($v_\pi$, $q_\pi$ đã định nghĩa ở Bài 02) | `L03-2-03`, `L03-2-04`, `L03-2-06`, `L03-2-07`, `L03-2-09` | `L03-2-01`, `L03-2-05` (NT23, một ví dụ hai trang); dòng thay số ở `L03-2-06`, `L03-2-07` | `L03-2-08`, `L03-2-10` |
| 3 | `L03-3-01` | dòng "Trực quan." `L03-3-04`, hình đồ thị `L03-3-02` | `L03-3-03` | `L03-3-04`, `L03-3-05`, `L03-3-06` | `L03-3-02`, `L03-4-01` (NT23); phản ví dụ `L03-3-07` trên chính ví dụ chung | `L03-3-06`, `L03-3-08` |
| 5 | `L03-5-01` | `L03-5-02` (hình hai nhóm cột) | `L03-5-03`, `L03-5-04`, `L03-5-05` | Nhận xét ở `L03-5-05` | `L03-5-02` (NT23); dòng $\gamma=0$ ở `L03-5-04` | `L03-5-06` |
| 6 | `L03-6-01` | `L03-6-02` (hai sơ đồ cập nhật) | `L03-6-04` | `L03-6-05`, `L03-6-06`, `L03-6-07` | `L03-6-03`, `L03-6-08` (NT23) | `L03-6-06`, `L03-6-10`, `L03-6-11`; bài tổng hợp `L03-6-12`, `L03-6-13` |

**Ví dụ tính tay duy nhất mỗi mạch (NT23, TB25):** mạch 1: bảng giá trị Bài 02 và năm chính sách (dựng ví dụ, TB24); mạch 2: một bước từ Mát dưới $\pi_1$ (`L03-2-01`, Ví dụ 03.2) và tiếp nối đổi hành động đầu (`L03-2-05`, Ví dụ 03.3); mạch 3: ma trận của $\pi_1$ (`L03-3-02`, Ví dụ 03.4) rồi nghịch đảo (`L03-4-01`, Ví dụ 03.6); phản ví dụ $\gamma=1$ (`L03-3-07`, Ví dụ 03.5) là một lần dùng lại ví dụ chung; mạch 4: lượt chạy trên luôn nhanh, ba trang tiếp nối (Ví dụ 03.7); mạch 5: $\gamma=0$ (`L03-5-02`, Ví dụ 03.9); bảng $\gamma=\tfrac12$ ở `L03-5-01` là kết quả thuật toán, chỉ $\pi_2$ có một dòng tính; mạch 6: chứng nhận $\pi_1$ (`L03-6-03`, `L03-6-08`, Ví dụ 03.10); $\gamma=0{,}9$ và chi phí $13$ là dòng kết quả. Bài tổng hợp (S&B 3.22, `L03-6-12`, `L03-6-13`) là bài tập trên một MDP khác, không phải ví dụ thứ hai. Mạch 7 không dùng số mới (TB32).

**Màu đại lượng (NT32, cả deck; macro `\tA` … `\tD`, lớp `term-a` … `term-d`; giữ bảng màu Bài 02):**

| Macro | Đại lượng | Màu hình |
|---|---|---|
| `\tA` | phần thưởng $R_{t+1}$, $r$, $r(s,a)$, $r_\pi$ | `#B15A2B` |
| `\tB` | hệ số chiết khấu $\gamma$, $\gamma^k$ | `#1565C0` |
| `\tC` | chính sách $\pi$, $\pi'$, $\pi_1$, $\pi_*$ và xác suất chọn $\pi(a\mid s)$ | `#7B5EA7` |
| `\tD` | giá trị $v_\pi$, $q_\pi$, $v_*$, $q_*$, $v$, $q$ | `#00796B` |

Xác suất chuyển $p$, $P_\pi$, ma trận $I$, $A$ không tô màu. Màu luôn kèm nhãn chữ (`\underbrace{…}_{(k)}` và dòng `.formula-legend`), không phân biệt chỉ bằng màu (NT25). Không `\text{}` chứa tiếng Việt (NT26); tên trạng thái, chính sách, hành động viết chữ đứng không dấu: $\mathrm M,\mathrm N,\mathrm Q$; $\mathrm{ch},\mathrm{nh}$; $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_{\mathrm{deu}}$; $v_{\mathrm{trai}}$, $v_{\mathrm{phai}}$. Không dùng `\tag`, không số hiệu công thức (2.3) của ghi chú trên mặt trang. Toán tử $T_\pi$, $T_*$ không dùng (rủi ro 14).

**Công thức trung tâm theo mạch (NT31, NT32):**

| Mạch | Công thức (trang) | Chú giải | Dòng thay số | Dòng "Trực quan." |
|---|---|---|---|---|
| 2 | phương trình Bellman kỳ vọng (`L03-2-07`) | bốn nhãn: (1) chọn, (2) phản hồi, (3) thưởng, (4) giá trị kế | công thức hiển thị tại Nóng dưới $\pi_1$, đi qua đủ bốn nhãn: $1\cdot(\tfrac12[1+\tfrac12\cdot3{,}5]+\tfrac12[1+\tfrac12\cdot2{,}5])+0\cdot(-10+\tfrac12\cdot0)=2{,}5$ | "Gốc của cây một bước là trung bình các lá." |
| 2 | $q_\pi$ theo $v_\pi$ (`L03-2-04`) | ba nhãn (2)–(4) cùng bộ số với định lý: phản hồi, thưởng, giá trị kế chiết khấu; "Dạng khác:" với $r(s,a)$, $p(s'\mid s,a)$ | `L03-2-05` (trang kế): $q_{\pi_1}(\mathrm M,\mathrm{ch})=1+\tfrac12\cdot3{,}5=2{,}75$ | "$\gamma=0$: chỉ còn thưởng một bước." |
| 2 | $v_\pi$ theo $q_\pi$ (`L03-2-06`) | một nhãn: xác suất chính sách chọn $a$ | $v_{\pi_1}(\mathrm M)=0\cdot2{,}75+1\cdot3{,}5$ | "Chính sách tất định chọn đúng một $q$." |
| 3 | $P_\pi$, $r_\pi$ (`L03-3-03`, định nghĩa đại lượng cốt lõi) | một nhãn: trung bình theo chính sách; nghĩa của mỗi ô | `L03-3-02` (trang trước): $P_{\pi_1}$, $r_{\pi_1}=(2;1)$; trên trang: hàng Mát của chọn đều $(\tfrac34;\tfrac14)$, thưởng $1{,}5$ | "$\pi$ tất định: hàng $i$ là phân phối kế." |
| 3 | $v_\pi=r_\pi+\gamma P_\pi v_\pi$ (`L03-3-04`) | hai nhãn: thưởng một bước, giá trị bước sau | hiển thị thứ hai với $P_{\pi_1}$, $r_{\pi_1}$, $(3{,}5;2{,}5)$, tô màu | "Hàng $i$ là phương trình Bellman tại $s_i$." |
| 3 | $v_\pi=(I-\gamma P_\pi)^{-1}r_\pi=\sum_k\gamma^kP_\pi^kr_\pi$ (`L03-3-05`) | một nhãn: thưởng kỳ vọng sau từng bước, đã chiết khấu | "Ý nghĩa:" hiển thị $P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$ và $2+1{,}5(\tfrac12+\tfrac14+\cdots)=3{,}5$ | "$\gamma=0$: chỉ còn thưởng một bước." |
| 5 | $v_*(s)=\sup_\pi v_\pi(s)$ (`L03-5-04`) | hai nhãn: (1) cận trên, lấy riêng ở từng trạng thái, (2) hành động đầu ấn định | hiển thị dưới dòng "Trực quan.": $\gamma=0$, $v_\pi(s)=\sum_a\pi(a\mid s)r(s,a)\le\max_ar(s,a)$, nên $v_*=(2;1)$ | "$\gamma=0$:" kèm bất đẳng thức trung bình ≤ cực đại |
| 6 | phương trình Bellman tối ưu (`L03-6-02`) | hai nhãn: (1) cực đại theo hành động, không còn $\pi$, (2) phản hồi: vẫn trung bình | công thức hiển thị ngay dưới, tại Nóng với $v=(3{,}5;2{,}5)$: $\max\{1+\tfrac12\cdot3,\,-10\}=2{,}5$; bảng đủ bốn cặp ở `L03-6-03` | "Bước sau đã tối ưu thì bước đầu chọn cực đại." |

**Ký hiệu và thuật ngữ của deck (NT9, NT21, VP-RL-11; tên tiếng Anh trong ngoặc ở lần đầu):**

| Ký hiệu, thuật ngữ | Trang đặt | Tiếng Anh | Nhắc lại tại chỗ |
|---|---|---|---|
| giả thiết chung | `L03-1-02` | — | mỗi khối kết quả ghi "giả thiết chung" |
| đánh giá chính sách | `L03-1-05` | policy evaluation | `L03-4-00` |
| $\pi_1$, $\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_2$, $\pi_{\mathrm{deu}}$ | `L03-1-06` | — | "luôn nhanh" viết bằng chữ ở các tiêu đề chạy tay `L03-4-04` … `L03-4-06`; ở `L03-5-01` hai cột hành động nhắc nghĩa của ký hiệu |
| tính Markov của phần tương lai | `L03-2-03` | — | `L03-2-08` |
| phương trình Bellman kỳ vọng | `L03-2-07` | Bellman expectation equation | `L03-3-01` |
| sơ đồ cập nhật | `L03-2-09` | backup diagram | `L03-6-02` |
| ma trận chuyển $P_\pi$, vector phần thưởng $r_\pi$ | `L03-3-03` | transition matrix, reward vector | `L03-4-02` |
| chuỗi Neumann | `L03-3-05` | Neumann series | `L03-6-06` |
| chuẩn cực đại $\lVert x\rVert_\infty=\max_i\lvert x_i\rvert$ | `L03-3-06` (định nghĩa trong dòng (1)) | max norm | — |
| phần dư; khử Gauss | `L03-4-01`; `L03-4-03` | residual; Gaussian elimination | `L03-4-08` |
| thứ tự bộ phận (trên vector giá trị) | `L03-5-03` | partial order | ghi chú diễn giả `L03-5-06` |
| hàm giá trị tối ưu $v_*$, $q_*$ | `L03-5-04` | optimal value function | `L03-6-02` |
| chính sách tối ưu | `L03-5-05` | optimal policy | `L03-6-05` |
| phương trình Bellman tối ưu | `L03-6-02` | Bellman optimality equation | `L03-6-05`, `L03-6-07` |
| chính sách tham lam | `L03-6-04` | greedy policy | `L03-6-05`, `L03-6-08` |
| phá hòa | ghi chú diễn giả `L03-6-04` | tie-breaking | — |
| chuỗi Markov cảm sinh, quá trình phần thưởng Markov | ghi chú diễn giả `L03-3-03` | induced Markov chain, Markov reward process (MRP) | — (lệch dàn ý: không lên mặt trang, TB11) |

**Câu hỏi của mỗi mạch (NT33, TB22) và hiểu nhầm ứng với phương án sai:**

| Mạch | Trang | Câu hỏi | Dạng | Đáp án | Hiểu nhầm ở phương án sai |
|---|---|---|---|---|---|
| 1 | `L03-1-09` | dưới chọn đều, từ Mát, $\mathbb E[R_2]$ bằng bao nhiêu (câu tự kiểm tra 1 của ghi chú §1.1) | kết quả cụ thể | $\tfrac34\cdot1{,}5+\tfrac14\cdot(-4{,}5)=0\ne1{,}5=\mathbb E[R_1]$: phân phối trạng thái đổi theo bước | (A) lẫn điều kiện hội tụ của chuỗi với cấu trúc của chính sách; (C) nghĩ luôn nhanh ngẫu nhiên vì phản hồi ngẫu nhiên |
| 2 | `L03-2-08` | dòng nào của chứng minh hỏng khi quy tắc đổi theo bước chẵn, lẻ | kết quả cụ thể | dòng (4) | — (câu tự giải thích TB28 Đ9) |
| 2 | `L03-2-10` | chọn đều ở Mát, $q=x$, $q=y$: $v(\mathrm M)$ | ba phương án | (B) $\tfrac12(x+y)$ | (A) $\max(x,y)$: thay trung bình bằng cực đại; (C) $x+y$: quên trọng số |
| 3 | `L03-3-06` | dòng nào hỏng khi $\gamma=1$ | kết quả cụ thể | dòng (2), dòng co | — (TB28 Đ9) |
| 3 | `L03-3-08` | $r_\pi\ge0$ ở mọi trạng thái (giả thiết chung, $\gamma<1$): $v_\pi$ có thể âm không | ba phương án | (B) không, mọi số hạng của chuỗi Neumann không âm | (A) "có, vì $I-\gamma P_\pi$ có phần tử âm": suy dấu của nghịch đảo từ dấu phần tử (ở $\pi_1$, $I-\tfrac12P_{\pi_1}$ có phần tử $-\tfrac14$ mà nghịch đảo dương; câu tự kiểm tra 3 của ghi chú §3); (C) "tùy $\gamma$": quên rằng mọi $\gamma^k\ge0$. Lệch dàn ý (câu $\gamma=1$ suy biến): trang `L03-3-07` đã trả lời câu đó trên mặt trang; câu mới kiểm Định lý 03.10(c), ý chính cuối của mạch (mục 7, lệch 6) |
| 4 | `L03-4-09` | chọn đều: `LẬP-HỆ` cho hàng Nóng nào, thưởng kỳ vọng nào | kết quả cụ thể | hàng $(\tfrac14;\tfrac14)$, tổng $\tfrac12$; $r_{\mathrm N}=-4{,}5$ (ghi chú: Ví dụ 03.1, lời giải Bài tập 03.3) | lỗi thường gặp: chia lại xác suất để hàng Nóng có tổng 1 (ghi chú diễn giả) |
| 5 | `L03-5-06` | $v_\pi=(3;0)$, $v_{\pi'}=(2;2)$: điều nào đúng | ba phương án | (C) không so sánh được; $v_*\ge(3;2)$ | (A) "$\pi$, vì lớn hơn ở trạng thái đầu": so ở trạng thái xuất phát; (B) "$\pi'$, vì tổng lớn hơn": so bằng tổng (cả hai: câu tự kiểm tra 1 và đoạn sau Định nghĩa 03.13 của ghi chú) |
| 6 | `L03-6-06` | bước cuối có đúng với ma trận bất kỳ | kết quả cụ thể | không: cần mọi $P_{\pi'}^k$ không âm | — (TB28 Đ9) |
| 6 | `L03-6-10` | chi phí 13: hành động đạt cực đại ở Nóng | kết quả cụ thể | nhanh, $-23>-\tfrac{70}3$ | — (hiểu nhầm "quá nhiệt luôn tệ nhất" nói ở ghi chú diễn giả) |
| 7 | `L03-7-05` | ba câu tự kiểm tra (hai khái niệm, một vận dụng) | trả lời và nêu kết quả đã dùng | ghi chú diễn giả (NT15) | — |

**Quy ước markup** (`scratchpad/brief-deck-markup.md`, docstring `tools/courses/rl-plan/order_check.py`):

- Mạch 1 `data-mach="mo-dau"`; mạch 2, 3, 5 `data-mach="khai-niem"`, `data-bai-toan="1"`; mạch 4 `data-mach="chinh"`, `data-bai-toan="1"`; mạch 6 `data-mach="cai-tien"`, `data-bai-toan="1"` (có "Câu hỏi:" và "Bài tập: …"; không listing); mạch 7 `data-mach="tong-ket"`.
- Trang `bai-toan`, `vi-du`, `ung-dung` của mạch 1 mang `data-bai-toan="1"`.
- Thuật toán `data-thuat-toan="giai-he"` trên `L03-4-01` (`y-tuong`), `L03-4-02`, `L03-4-03` (`thuat-toan`, `data-vai="chinh"`, mỗi trang có `<pre>`), `L03-4-04` … `L03-4-06` (`chay-tay`, có `.fragment`), `L03-4-07` (`cai-dat`), `L03-4-08` (`danh-gia`), `L03-4-09` (`cau-hoi`), `L03-4-10` (`bai-tap`). Kiểm bằng `order_check.py --lenient`.
- Mã trang `L03-k-mm`, trang tiêu đề mạch `L03-k-00` với `id="mach-k"`, bìa `L03-1-01`. Fragment chỉ thêm, không ẩn; mạch 1 và mạch 7 được hiện dần (NT-RL-15(c)).
- Không ghi "Bước" kèm số, mã trang hay số phút trên mặt trang và ghi chú diễn giả; bảng dùng cột "dòng", không cột "Bước".
- Hình có chữ nhỏ đặt rộng ≥ 900 px CSS; `gridworld-5x5-deck.svg` thay `gridworld-5x5.svg` trên deck.

**Sơ đồ neo (TB2):** `chapter-structure.svg` (bốn khối "Giá trị khi biết p" → "Phương trình Bellman kỳ vọng" → "Giải hệ tuyến tính" → "Phương trình Bellman tối ưu") ở `L03-1-04` và `L03-7-01`. NT-RL-18 chỉ cho `h2` và `p.strand-keys` trên trang tiêu đề mạch, nên bản thu nhỏ trên trang tiêu đề mạch của dàn ý không dùng (như Bài 02; mục 7, lệch 2).

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề | Chức năng | Đầu vào | Đầu ra | Đóng góp vào câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---|---|
| 1. Mở đầu | `mo-dau` | bìa `L03-1-01` (`#/1`) | khung NT11; bài toán đánh giá chính sách, ví dụ xe đua với năm chính sách, vấn đề trung tâm, ứng dụng có nguồn, câu hỏi | $v_\pi$, $q_\pi$, truy hồi của lợi tức, giá trị bốn chính sách tất định (Bài 02) | chọn đều chưa có giá trị; cách tính của Bài 02 dựa vào cấu trúc riêng | đặt câu hỏi | 9 | 13 |
| 2. Phương trình Bellman kỳ vọng | `khai-niem` | `L03-2-00` (`#/2`) | một bước từ Mát; tính Markov của phần tương lai; $q_\pi$ theo $v_\pi$, $v_\pi$ theo $q_\pi$; phương trình Bellman cho $v_\pi$, $q_\pi$; sơ đồ cập nhật | truy hồi $G_t=R_{t+1}+\gamma G_{t+1}$; bảng giá trị của mạch 1 | $3{,}5=2+\tfrac12\cdot3$; $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$; một phương trình mỗi trạng thái | phương trình nối giá trị các trạng thái kề nhau | 11 | 22 |
| 3. Dạng ma trận và nghiệm duy nhất | `khai-niem` | `L03-3-00` (`#/3`) | hệ hai ẩn của $\pi_1$; $P_\pi$, $r_\pi$; dạng ma trận; nghiệm duy nhất, chuỗi Neumann; phản ví dụ $\gamma=1$; câu hỏi về dấu | phương trình Bellman của mạch 2 | $(I-\gamma P_\pi)v=r_\pi$ có đúng một nghiệm khi $\gamma<1$; chuỗi Neumann cho $\pi_1$ ra $(3{,}5;2{,}5)$ | giá trị là nghiệm duy nhất của một hệ tuyến tính | 9 | 18 |
| 4. Đánh giá chính sách bằng giải hệ | `chinh` | `L03-4-00` (`#/4`) | listing `ĐÁNH-GIÁ-GIẢI-HỆ` với bốn hàm con; chạy tay trên luôn nhanh; cài đặt; chi phí; câu hỏi; bài tập lưới $5\times5$ | nghiệm duy nhất, chuỗi Neumann của mạch 3; ý tưởng và cập nhật tính tay `L03-4-01` (nghịch đảo $2\times2$ cho $\pi_1$) | $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$; $q(\mathrm M,\mathrm{ch})=\tfrac23>v(\mathrm M)$; khoảng $\tfrac23n^3$ phép tính | quy trình tính giá trị cho MDP hữu hạn bất kỳ | 11 | 20 |
| 5. Thứ tự giữa các chính sách và giá trị tối ưu | `khai-niem` | `L03-5-00` (`#/5`) | bảng bốn chính sách; hai chính sách không so sánh được ($\gamma=0$); thứ tự bộ phận; $v_*$, $q_*$; chính sách tối ưu | $q>v$ của mạch 4; giá trị bốn chính sách | $\pi_1$ trội ở $\gamma=\tfrac12$ và $\gamma=0$; $v_*=\sup$ riêng ở từng trạng thái | "chính sách tốt nhất" có nghĩa | 7 | 11 |
| 6. Phương trình Bellman tối ưu | `cai-tien` | `L03-6-00` (`#/6`) | hình vuông chính sách; cực đại thay trung bình; chính sách tham lam; định lý chứng nhận và ý tưởng chứng minh; phương trình cho $q_*$; chứng nhận $\pi_1$; giới hạn; câu hỏi; bài tập 03.8; bài tổng hợp 03.14 có lời giải | $v_*$, thứ tự của mạch 5; nghiệm duy nhất và chuỗi Neumann của mạch 3 | $\pi_1$ tối ưu trên mọi chính sách, $v_*=(3{,}5;2{,}5)$; chi phí 13 đổi chính sách tối ưu; trên MDP trái–phải, chính sách tối ưu đổi tại $\gamma=\tfrac12$ | phương trình xác định giá trị tối ưu và chính sách tối ưu | 14 | 28 |
| 7. Tổng kết | `tong-ket` | `L03-7-00` (`#/7`) | sơ đồ neo cuối; vấn đề trung tâm có điều kiện; bảng kết quả; bảng phương pháp và giới hạn; câu hỏi tự kiểm tra; bài tập về nhà; tài liệu | mạch 1–6 | trả lời câu hỏi trung tâm kèm giới hạn | trả lời | 8 | 8 |
| **Cộng** | | | | | | | **69** | **120** |

**Liên kết giữa các mạch (NT13):**

- **1 → 2.** Bài 02 tính mỗi giá trị bằng một cách riêng; cách tính của $\pi_1$ cần phần thưởng kỳ vọng như nhau ở mọi bước, chọn đều không có cấu trúc nào như vậy. Mạch 2 kiểm $v_{\pi_1}(\mathrm M)=3{,}5$ bằng một bước rồi tổng quát thành phương trình.
- **2 → 3.** Mỗi trạng thái một phương trình, mọi giá trị đều chưa biết. Mạch 3 gom hai phương trình của $\pi_1$ thành một hệ hai ẩn.
- **3 → 4.** Hệ có nghiệm duy nhất; câu nối ra `L03-3-08` nêu giới hạn: còn cần cách giải hệ $n$ ẩn. Mạch 4 mở bằng phép giải một lần trên hệ $2\times2$ của $\pi_1$, rồi viết quy trình lập và giải hệ cho MDP bất kỳ, kèm chi phí.
- **4 → 5.** `TÍNH-Q` cho $q_{\pi_{\mathrm{nh}}}>v_{\pi_{\mathrm{nh}}}$ ở hai cặp: đổi hành động đầu thì được nhiều hơn. Mạch 5 hỏi khi nào một chính sách tốt hơn chính sách khác.
- **5 → 6.** Liệt kê chỉ chạm bốn chính sách tất định; chính sách ngẫu nhiên có vô số. Mạch 6 thay trung bình bằng cực đại để chứng nhận mà không liệt kê.
- **6 → 7.** Phương trình tối ưu có cực đại, nên giải hệ tuyến tính không đủ; bài tổng hợp cuối mạch 6 đã luyện cả hai phương trình trên một MDP khác. Mạch 7 gom bốn khối thành câu trả lời có điều kiện và nêu giới hạn.

## 3. Mục từng trang

Mỗi mục ghi: dữ liệu markup; mặt trang; số đếm ước lượng; ghi chú diễn giả (ý chính); lý do tồn tại, mục tiêu, liên kết; quyết định so với deck cũ `lecture-03-qua-trinh-quyet-dinh-markov.html` (mã `L03R-…`) và trang nguồn (P1).

### Mạch 1. Mở đầu

`#/1`, `data-mach="mo-dau"`, 9 trang, 13 phút.

**Dòng dẫn (cho người viết, không lên trang):** mạch đặt bài toán đánh giá chính sách khi biết mô hình, trên xe đua của Bài 02, và cho thấy các cách tính của Bài 02 dựa vào cấu trúc riêng của từng chính sách.

**Câu chuyện.** Bài 02 có giá trị của bốn chính sách tất định trên xe đua, mỗi giá trị bằng một cách riêng: chuỗi hình học cho $\pi_1$, liệt kê số bước ở lại Mát cho luôn nhanh. Chính sách chọn đều không có cấu trúc nào như vậy, nên ô của nó còn trống. Bài toán đánh giá chính sách hỏi: khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách bất kỳ. Cùng bài toán có ở quản lý tồn kho và ở chương trình chơi cờ chọn nước bằng nhìn trước một bước với hàm giá trị. Câu hỏi cuối mạch tính phần thưởng kỳ vọng ở bước thứ hai dưới chọn đều: $0$, khác $1{,}5$ của bước đầu, vì phân phối trạng thái đổi theo bước; cách tính của $\pi_1$ cần phần thưởng kỳ vọng như nhau ở mọi bước từ bước 1.

**Thứ tự trên deck:** `L03-1-01` → `L03-1-02` → `L03-1-03` → `L03-1-04` → `L03-1-05` → `L03-1-06` → `L03-1-07` → `L03-1-08` → `L03-1-09`.

#### `L03-1-01` Bìa
- **Dữ liệu:** `data-buoc="bia"`.
- **Mặt trang:**
  - h3 "Học tăng cường · Bài 03"
  - h1 "Phương trình Bellman"
  - luận điểm: "Giá trị mỗi trạng thái là kỳ vọng của phần thưởng một bước cộng giá trị chiết khấu của trạng thái kế."
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không tính (bìa). Luận điểm 22 âm tiết (`THESIS22`).
- **Ghi chú diễn giả:** luận điểm đúng với MDP hữu hạn, chính sách không đổi theo thời gian và $0\le\gamma<1$; viết cho mọi trạng thái, nó thành một hệ phương trình có đúng một nghiệm. Nửa sau của bài thay kỳ vọng theo chính sách bằng cực đại theo hành động để đặc trưng chính sách tốt nhất. (≈ 70 âm tiết)
- **Lý do:** khung NT11, NT-RL-8. **Mục tiêu:** khung. **Liên kết:** → tiên quyết.
- **Quyết định:** sửa `L03R-01-01` (tên bài đổi từ "Quá trình quyết định Markov" thành "Phương trình Bellman", luận điểm mới; phần MDP đã sang Bài 02). Nguồn: deck nguồn tr. 28.

#### `L03-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`.
- **Mặt trang:**
  - "**Nhắc lại:** (Bài 02)"
  - hiển thị: $$G_t=\tA{R_{t+1}}+\tB{\gamma}\,G_{t+1},\qquad \tD{v_{\tC\pi}}(s)=\mathbb E_{\tC\pi}[G_t\mid S_t=s],\qquad \tD{q_{\tC\pi}}(s,a)=\mathbb E_{\tC\pi}[G_t\mid S_t=s,A_t=a]$$
  - hiển thị: $$\mathbb E[X]=\sum_y\Pr(Y=y)\,\mathbb E[X\mid Y=y]$$
  - "**Giả thiết:** giả thiết chung là MDP hữu hạn, chính sách dừng trên trạng thái, $\tB\gamma\in[0,1)$." (hiện dần)
  - "**Ký hiệu:** $\tD v(\mathrm Q)=0$; vector theo thứ tự $(\mathrm M;\mathrm N)$." (hiện dần)
- **Số đếm:** 28 (đo; 3 ký hiệu nội dòng); trần 40. Mỗi công thức nội dòng một quan hệ (`INLINEREL`).
- **Ghi chú diễn giả:** truy hồi là Mệnh đề 02.10(a), đúng trên từng quỹ đạo; $v_\pi$ là Định nghĩa 02.14, $q_\pi(s,a)$ ấn định thêm hành động đầu (Định nghĩa 02.15). Kỳ vọng toàn phần dùng với $Y$ nhận hữu hạn giá trị; ở mạch 2, $Y$ là hành động đầu rồi phản hồi đầu. "Giả thiết chung" gồm cả phần thưởng bị chặn và luật của môi trường không đổi theo thời gian; mọi khối kết quả sau ghi lại tên này. Chính sách tất định viết $\pi(s)$. (≈ 100 âm tiết)
- **Lý do:** TB19 (nhắc đúng công thức sắp dùng), TB28 Đ7 (giả thiết chung phát biểu một lần); gộp trang "Ngữ cảnh" của P5. **Mục tiêu:** khung. **Liên kết:** bìa → mục tiêu; kỳ vọng toàn phần dùng ở `L03-2-08`.
- **Quyết định:** sửa `L03R-01-01b`, `L03R-01-01d` (gộp hai trang; nhắc lại các mục của Bài 02 thay cho định nghĩa lại). Công thức nghịch đảo $2\times2$ đặt ở `L03-4-01`, nơi dùng nó (TB19).

#### `L03-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - "Viết phương trình Bellman, chỉ chỗ dùng tính Markov, tính dừng." (hiện dần)
  - "Giải thích nghiệm duy nhất và khi nào hệ suy biến." (hiện dần)
  - "Giải hệ Bellman, ước lượng chi phí." (hiện dần)
  - "So sánh chính sách, định nghĩa giá trị tối ưu." (hiện dần)
  - "Chứng nhận tối ưu, đọc chính sách từ giá trị hành động." (hiện dần)
- **Số đếm:** 58 (đo); trần 60; mỗi dòng ≤ 12 âm tiết (`OBJ12`).
- **Ghi chú diễn giả:** năm dòng ứng năm mạch nội dung. Dòng 1 gồm hai hệ thức giữa $v_\pi$ và $q_\pi$; tính Markov và tính dừng cùng dùng ở một dòng của chứng minh. Dòng 2: hệ có đúng một nghiệm khi $\gamma<1$, và luôn chậm làm hệ suy biến khi $\gamma=1$. Dòng 3 gồm giải bằng tay và bằng mã. Dòng 5 gồm lý do phương trình tối ưu không còn là hệ tuyến tính. (≈ 75 âm tiết)
- **Lý do:** NT-RL-13, NT34. **Mục tiêu:** khung. **Liên kết:** → nội dung.
- **Quyết định:** sửa `L03R-01-01c` (mục tiêu mới, năm dòng định tính).

#### `L03-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`, `class="compact"`.
- **Mặt trang:**
  - hình: `chapter-structure.svg` (rộng ≥ 900 px)
  - danh sách đánh số 1–7, liên kết `#/k`: "Mở đầu" · "Phương trình Bellman kỳ vọng" · "Dạng ma trận và nghiệm duy nhất" · "Đánh giá chính sách bằng giải hệ" · "Thứ tự giữa các chính sách và giá trị tối ưu" · "Phương trình Bellman tối ưu" · "Tổng kết"
- **Số đếm:** 39 (đo); trần 60. `NOTECOPY` ở tên mạch "Thứ tự giữa các chính sách và giá trị tối ưu" là ngoại lệ theo luật (tên mạch trùng tiêu đề `##` của ghi chú, NT-RL-18; NT28).
- **Ghi chú diễn giả:** bốn khối của sơ đồ là bốn câu hỏi của bài theo thứ tự phụ thuộc: giá trị khi biết $p$; phương trình nối giá trị các trạng thái kề nhau (mạch 2); hệ tuyến tính và cách giải (mạch 3–4); phương trình cho giá trị tốt nhất (mạch 5–6). Mũi tên chỉ khối sau dùng kết quả của khối trước. (≈ 75 âm tiết)
- **Lý do:** TB2 (sơ đồ neo ở mở đầu). **Mục tiêu:** khung. **Liên kết:** → bài toán.
- **Quyết định:** sửa `L03R-01-02` (bảy mạch mới, sơ đồ neo bốn khối vẽ lại).

#### `L03-1-05` Bài toán: giá trị của một chính sách bất kỳ
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "**Đánh giá chính sách** (policy evaluation): biết $p$ và $\tC\pi$, tính $\tD{v_\pi}$ ở mọi trạng thái."
  - bảng (xe đua, $\gamma=\tfrac12$; hàng "chọn đều" hiện dần; cột đầu không tiêu đề):

    |  | $\tD v(\mathrm M)$ | $\tD v(\mathrm N)$ | Ở Bài 02 |
    |---|---:|---:|---|
    | $\tC{\pi_1}$ | $3{,}5$ | $2{,}5$ | chuỗi hình học |
    | luôn nhanh | $-\tfrac23$ | $-10$ | liệt kê |
    | chọn đều | **?** | **?** | chưa tính được |

- **Số đếm:** 30 (đo; 3 ký hiệu nội dòng); trần 40. Câu nối bỏ: cột "Ở Bài 02" đã nói mỗi giá trị có một cách tính riêng (L7: không dùng "mẹo"). Ô bảng ≤ 6 chữ (`CELL6`). $\pi_1$ là ký hiệu của Bài 02 (Ví dụ 02.9); hàng luôn chậm ($v=2$, thưởng 1 mỗi bước) để ở ghi chú diễn giả.
- **Ghi chú diễn giả:** Ví dụ 02.9 dùng chuỗi hình học vì dưới $\pi_1$ xe sang Mát hay Nóng với xác suất $\tfrac12$ dù đang ở đâu; Ví dụ 02.10 liệt kê số bước ở lại Mát (ô "liệt kê") vì mọi quỹ đạo của luôn nhanh chỉ khác nhau ở một số nguyên ngẫu nhiên. Dưới chọn đều, từ Mát xe sang Nóng với xác suất $\tfrac14$, từ Nóng quá nhiệt với xác suất $\tfrac12$; phân phối của trạng thái đổi sau mỗi bước, số bước trước khi kết thúc cũng ngẫu nhiên. Luôn chậm có $v=2$ vì mỗi bước thưởng 1. Đây là bài toán dự đoán của Nhận xét 02.17 khi biết đúng $p$. (≈ 130 âm tiết)
- **Lý do:** bước 1 của NT-RL-14; TB3 (bảng nhỏ cho thấy giới hạn của công cụ cũ). **Mục tiêu:** 1, 3. **Liên kết:** ← mục tiêu; → ví dụ đặt tên năm chính sách.
- **Quyết định:** thêm (deck cũ đặt bài toán đánh giá chính sách ở `L03R-06-01`, giữa bài; nay lên mạch mở đầu theo NT-RL-14). Nguồn: ghi chú §1.

#### `L03-1-06` Ví dụ: xe đua và năm chính sách
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - hình: `racing-mdp.svg` (cột trái, khoảng 60% bề rộng; bảng ở cột phải)
  - bảng:

    |  | Mát | Nóng |
    |---|---|---|
    | $\tC{\pi_1}$ | nhanh | chậm |
    | $\tC{\pi_{\mathrm{ch}}}$, luôn chậm | chậm | chậm |
    | $\tC{\pi_{\mathrm{nh}}}$, luôn nhanh | nhanh | nhanh |
    | $\tC{\pi_2}$ | chậm | nhanh |
    | $\tC{\pi_{\mathrm{deu}}}$, chọn đều | ½ mỗi bên | ½ mỗi bên |

  - nguồn: "Theo CS188 (Klein và Abbeel)."
- **Số đếm:** 27 (đo; 0 ký hiệu nội dòng); trần 30 (trang có hình). Câu nối bỏ (câu điện tín, L8): tiêu đề đã nêu xe đua và năm chính sách. Năm tên chính sách là một phần tử mới (bảng tên), ngoại lệ TB24 ghi ở mục 7. Ký hiệu $\mathrm M,\mathrm N,\mathrm Q$ có sẵn trên hình ("Mát (M)", "Nóng (N)", "Quá nhiệt (Q)").
- **Ghi chú diễn giả:** nhắc sáu dòng hàm động lực theo cạnh của hình: Mát–chậm về Mát, thưởng 1; Mát–nhanh về Mát hay sang Nóng, mỗi nhánh $\tfrac12$, thưởng 2; Nóng–chậm về Mát hay ở lại Nóng, mỗi nhánh $\tfrac12$, thưởng 1; Nóng–nhanh vào Quá nhiệt, thưởng $-10$, kết thúc. $\gamma=\tfrac12$ trong cả bài, trừ mạch 5 ($\gamma=0$) và các dòng kết quả. $\pi_2$ là $\pi'$ của Bài tập 02.7; "đều" nghĩa là chọn mỗi hành động với xác suất $\tfrac12$. Xe đua theo bài giảng MDP của CS188 (Klein và Abbeel, UC Berkeley); học phần thêm hai điểm: Nóng–nhanh nhận $-10$, Quá nhiệt kết thúc. (≈ 140 âm tiết)
- **Lý do:** bước 2 của NT-RL-14, TB24 (dựng ví dụ trước khi tính), TB25 (một ví dụ chung). **Mục tiêu:** 1–5 (dựng ví dụ). **Liên kết:** ← bảng "?"; → câu hỏi trung tâm.
- **Quyết định:** thêm (thay robot thu gom lon `L03R-01-03` bằng xe đua của Bài 02). Nguồn: deck nguồn tr. 51, 54–55.

#### `L03-1-07` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách?"
- **Số đếm:** 18 (đo); trần 40. `NOTECOPY` theo luật (NT11 đòi chép đúng câu hỏi trung tâm của ghi chú; NT28).
- **Ghi chú diễn giả (câu trả lời có điều kiện theo mạch, NT11):** mạch 2: giá trị thỏa phương trình Bellman kỳ vọng, nhờ tính Markov và tính dừng của chính sách. Mạch 3: với $\gamma<1$, các phương trình đó là một hệ tuyến tính có đúng một nghiệm. Mạch 4: giải hệ tốn khoảng $\tfrac23n^3$ phép tính và cần $p$. Mạch 5: so sánh chính sách ở từng trạng thái cho giá trị tối ưu. Mạch 6: phương trình Bellman tối ưu chứng nhận chính sách tối ưu nhưng không còn tuyến tính. (≈ 110 âm tiết)
- **Lý do:** NT11, TB20 (đứng ngay sau ví dụ mở bài). **Mục tiêu:** khung. **Liên kết:** ← ví dụ; → ứng dụng.
- **Quyết định:** sửa `L03R-01-02b` (câu hỏi mới của ghi chú). Lệch dàn ý: dàn ý đặt trang này trước bài toán; storyboard đặt sau ví dụ theo TB19, TB20 (mục 7, lệch 3).

#### `L03-1-08` Ứng dụng: tồn kho và chọn nước đi bằng nhìn trước
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - bảng (ô ≤ 6 chữ):

    |  | Tồn kho (Szepesvári, 2010) | Backgammon (Bertsekas, 2020) |
    |---|---|---|
    | Trạng thái | hàng tồn | thế cờ |
    | Chính sách | quy tắc đặt hàng cố định | chọn nước theo mạng |
    | Thưởng | lãi | thắng, thua |
    | Nhìn trước | lãi nay, giá trị mai | giá trị thế cờ kế |

- **Số đếm:** 39 (đo; 0 ký hiệu nội dòng); trần 40. Câu nối bỏ: tiêu đề đã nêu hai ứng dụng. Nguồn của mỗi ứng dụng ở đầu cột (bước 3 của NT-RL-14 đòi ứng dụng có nguồn; vòng 1, mạch 1 và toàn bài D4), không ở chân trang; số mục ở ghi chú diễn giả và `L03-7-07`. Hàng "Chính sách" nêu quy tắc cố định được đánh giá.
- **Ghi chú diễn giả:** hai hệ thống thật có cùng bài toán. Tồn kho theo Szepesvári (2010), §2.2: trạng thái là lượng hàng tồn mỗi tối, thưởng là lãi trong ngày; nhu cầu các ngày độc lập, cùng phân phối, nên lượng hàng ngày mai chỉ phụ thuộc lượng hàng hôm nay, lượng đặt và nhu cầu; với một quy tắc đặt hàng cố định, đó là bài toán đánh giá chính sách. Backgammon theo Bertsekas (2020), §1.1: chương trình của Tesauro dùng mạng nơ-ron cho giá trị thế cờ và nhìn trước một hoặc hai nước; AlphaZero cũng chọn nước bằng tìm kiếm nhìn trước với mạng giá trị đã huấn luyện. Hai hàm giá trị ở đây là xấp xỉ học được, không phải nghiệm đúng. (≈ 140 âm tiết)
- **Lý do:** bước 3 của NT-RL-14 (ứng dụng có nguồn; mỗi ứng dụng một dòng trạng thái–hành động–thưởng và một dòng quan hệ một bước). **Mục tiêu:** 1. **Liên kết:** ← câu hỏi trung tâm; → câu hỏi cuối mạch.
- **Quyết định:** thêm. Lệch dàn ý: dàn ý có hai trang ứng dụng; storyboard gộp thành một bảng hai cột, dành trang cho listing hai trang ở mạch 4 (mục 7, lệch 4). Hàng "Nhìn trước" không dùng tên "phương trình Bellman" vì thuật ngữ được dạy ở `L03-2-07` (TB11).

#### `L03-1-09` Câu hỏi: vì sao cách tính của Bài 02 không đủ
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp (câu hỏi kiêm câu nối): "**Câu hỏi:** Dưới chọn đều, xuất phát ở Mát, $\mathbb E[\tA{R_2}]$ bằng bao nhiêu?"
  - "**Lời giải:** sau một bước, Mát $\tfrac34$, Nóng $\tfrac14$:" (hiện dần)
  - hiển thị (hiện dần): $$\mathbb E[\tA{R_2}]=\tfrac34\cdot\tA{1{,}5}+\tfrac14\cdot(\tA{-4{,}5})=0\ne\tA{1{,}5}=\mathbb E[\tA{R_1}]$$
  - "Phân phối trạng thái đổi theo bước." (hiện dần)
- **Số đếm:** 29 (đo; 3 ký hiệu nội dòng); trần 40. Câu hỏi kết quả cụ thể trên chọn đều, câu tự kiểm tra 1 của ghi chú §1.1 (vòng 1: mạch 1, toàn bài G4); thay câu về luôn nhanh, vì ô "?" của bài toán là của chọn đều.
- **Ghi chú diễn giả:** câu này là câu tự kiểm tra 1 của ghi chú §1.1. Bước đầu, $\mathbb E[R_1]=\tfrac12\cdot1+\tfrac12\cdot2=1{,}5$. Sau một bước, xe ở Mát với xác suất $\tfrac12+\tfrac14=\tfrac34$, ở Nóng với xác suất $\tfrac14$. Ở Nóng, phần thưởng kỳ vọng một bước là $\tfrac12\cdot1+\tfrac12\cdot(-10)=-4{,}5$, nên $\mathbb E[R_2]=0$. Cách tính của $\pi_1$ ở Bài 02 cần phần thưởng kỳ vọng như nhau ở mọi bước từ bước 1; dưới chọn đều, phân phối của trạng thái đổi sau mỗi bước, nên phần thưởng kỳ vọng đổi theo bước và cần một hệ thức đúng cho mọi chính sách. Luôn nhanh cũng vậy: phần thưởng kỳ vọng ở bước $k\ge1$ là $-8\cdot(\tfrac12)^k$. (≈ 140 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch; câu nối ra. **Mục tiêu:** 1. **Liên kết:** ← ứng dụng; → mạch 2.
- **Quyết định:** thêm (dàn ý mạch 1 trang 10; nhầm lẫn thật: câu tự kiểm tra 3 của Bài 02 §5).

**Thời lượng mạch 1:** bìa 0,5; tiên quyết 1,5; mục tiêu 1; nội dung 1; bài toán 2; ví dụ 2; vấn đề 1; ứng dụng 2; câu hỏi 2 → 13 phút.

### Mạch 2. Phương trình Bellman kỳ vọng

`#/2`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 11 trang, 22 phút. Ghi chú `## 2.`.

**Dòng dẫn (cho người viết, không lên trang):** từ một bước trên xe đua, mạch dựng hai hệ thức giữa $v_\pi$ và $q_\pi$, ghép thành phương trình Bellman kỳ vọng và chỉ ra chỗ dùng tính Markov.

**Câu chuyện.** Lợi tức từ Mát dưới $\pi_1$ là phần thưởng đầu cộng $\tfrac12$ lần lợi tức từ bước sau; nếu kỳ vọng của phần sau là giá trị của trạng thái kế, thì $3{,}5$ được kiểm bằng một dòng. Phép tính đó gồm ba việc: tách lợi tức, lấy kỳ vọng theo tầng hành động rồi tầng phản hồi, và thay kỳ vọng của phần sau bằng $v_\pi(s')$, việc cần tính Markov và tính dừng. Ấn định hành động đầu cho $q_\pi$ theo $v_\pi$; lấy trung bình theo $\pi$ cho $v_\pi$ theo $q_\pi$; ghép hai hệ thức cho phương trình Bellman kỳ vọng. Mỗi trạng thái có một phương trình, nhưng mọi giá trị trong đó đều chưa biết.

**Thứ tự trên deck:** `L03-2-00` → `L03-2-01` → … → `L03-2-10`.

**Chu trình TB27:** bài toán (câu nối `L03-2-01`) → trực quan (`L03-2-01` cây, `L03-2-02` ba việc) → kết quả (`L03-2-03`, `L03-2-04`, `L03-2-06`, `L03-2-07`, `L03-2-09`) → ví dụ (`L03-2-01`, `L03-2-05`; dòng thay số `L03-2-06`, `L03-2-07`) → kiểm tra (`L03-2-08`, `L03-2-10`). Định nghĩa: không áp dụng ($v_\pi$, $q_\pi$ có từ Bài 02). Từ ví dụ sang công thức: hai tầng của cây thành hai tổng $\sum_a\pi(a\mid s)$ và $\sum_{s',r}p(s',r\mid s,a)$; mỗi lá $r+\gamma v_\pi(s')$ thành số hạng trong ngoặc.

#### `L03-2-00` Phương trình Bellman kỳ vọng (điểm vào mạch 2)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-2"`.
- **Mặt trang:** `span.strand-number` "2."; h2 "Phương trình Bellman kỳ vọng"; `p.strand-keys` "tính Markov của phần tương lai · $q_\pi$ theo $v_\pi$ · $v_\pi$ theo $q_\pi$ · phương trình Bellman · sơ đồ cập nhật".
- **Số đếm:** không tính (trang tiêu đề mạch).
- **Ghi chú diễn giả:** ý chính của mạch: giá trị của một trạng thái bằng kỳ vọng của phần thưởng một bước cộng giá trị chiết khấu của trạng thái kế. Thừa hưởng: truy hồi của lợi tức và bảng giá trị của mạch 1. Việc của mạch: tách giá trị theo cùng cách tách lợi tức. Đầu ra: một phương trình cho mỗi trạng thái. (≈ 70 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← câu hỏi `L03-1-09`; → ví dụ một bước.
- **Quyết định:** sửa trang tiêu đề mạch 5 của deck cũ (`L03R-05-00`, "Phương trình Bellman kỳ vọng"); bỏ dòng dẫn và mã chữ cái.

#### `L03-2-01` Ví dụ: một bước từ Mát dưới $\pi_1$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Tìm hệ thức đúng cho mọi chính sách."
  - "**Nhắc lại:** $\tD{v_{\pi_1}}=(3{,}5;\,2{,}5)$ và $\tB\gamma=\tfrac12$."
  - hình: `one-step-tree.svg` (cột trái, rộng ≥ 900 px khi một mình; ở bố cục hai cột, hình khoảng 60%)
  - hiển thị (hiện dần, ba dòng trong `aligned`): $$\begin{aligned}\tD{v_{\pi_1}}(\mathrm M)&\overset{?}{=}\tfrac12\bigl[\tA2+\tB{\tfrac12}\cdot\tD{3{,}5}\bigr]+\tfrac12\bigl[\tA2+\tB{\tfrac12}\cdot\tD{2{,}5}\bigr]\\&=\tA2+\tB{\tfrac12}\bigl(\tfrac12\cdot\tD{3{,}5}+\tfrac12\cdot\tD{2{,}5}\bigr)\\&=\tA2+\tB{\tfrac12}\cdot3=\tD{3{,}5}\end{aligned}$$
  - "**Kết luận:** vế phải bằng $\tD{v_{\pi_1}}(\mathrm M)$, không cần chuỗi hình học." (hiện dần)
- **Số đếm:** 24 (đo; 3 ký hiệu nội dòng); trần 30 (có hình).
- **Ghi chú diễn giả:** đọc cây từ gốc. Ở Mát, $\pi_1$ chọn nhanh với xác suất 1, nhánh chậm mờ. Nhánh nhanh có hai phản hồi, mỗi phản hồi xác suất $\tfrac12$, thưởng 2, tới Mát hoặc Nóng. Mỗi lá góp phần thưởng cộng $\tfrac12$ lần giá trị của trạng thái nó tới; gốc là trung bình có trọng số của các lá. Dòng đầu giả định rằng kỳ vọng của lợi tức từ bước 1, khi xe tới Mát, bằng $v_{\pi_1}(\mathrm M)$; mạch này chứng minh giả định đó. Tại Nóng, cùng cách cho $1+\tfrac12\cdot3=2{,}5$ (Ví dụ 03.2). (≈ 130 âm tiết)
- **Lý do:** bài toán và trực quan của TB27 trên ví dụ chung; ví dụ duy nhất của mạch (NT23), phần một. **Mục tiêu:** 1. **Liên kết:** ← tiêu đề mạch; → ba việc của phép tính.
- **Quyết định:** thêm (thay cây một bước của robot pin thấp trong nhóm `L03R-05-…` bằng xe đua). Nguồn: deck nguồn tr. 44–45 (cây nhìn trước), 56–57.

#### `L03-2-02` Trực quan: tách lợi tức, rồi lấy kỳ vọng hai tầng
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - câu nối: "Phép tính gồm ba việc."
  - hình: `return-split.svg` (rộng ≥ 900 px)
  - danh sách đánh số (hiện dần từng mục):
    - "Tách lợi tức, đúng trên từng quỹ đạo."
    - "Lấy kỳ vọng theo $\tC\pi$, rồi theo $p$."
    - "Thay kỳ vọng của phần sau bằng $\tD{v_\pi}(s')$."
- **Số đếm:** 29 (đo; 3 ký hiệu nội dòng); trần 30 (có hình).
- **Ghi chú diễn giả:** hình là Mệnh đề 02.10(a): ngoặc dưới ôm đúng các số hạng của $G_{t+1}$, mỗi số hạng mang thêm một thừa số $\gamma$; đẳng thức đúng trên mọi quỹ đạo, chưa cần xác suất. Việc thứ hai dùng kỳ vọng toàn phần hai lần: tầng hành động với trọng số $\pi(a\mid s)$, tầng phản hồi với trọng số $p(s',r\mid s,a)$ (Bổ đề 03.1). Việc thứ ba không hiển nhiên: kỳ vọng ở dòng đầu của ví dụ lấy điều kiện theo cả lịch sử, còn $v_\pi(s')$ chỉ biết trạng thái. Trang sau phát biểu điều cho phép thay. (≈ 130 âm tiết)
- **Lý do:** trực quan của TB27 (ba việc trước khi phát biểu); tách việc cần tính Markov khỏi hai việc kia. Trang này là **lộ trình chứng minh** của `L03-2-03`, `L03-2-04` (TB28, M10): ba việc là ba dòng chứng minh, đọc ở ghi chú diễn giả của hai trang đó. **Mục tiêu:** 1. **Liên kết:** ← ví dụ; → bổ đề cho việc thứ ba.
- **Quyết định:** sửa nhóm `L03R-05-…` (trang "tách lợi tức" và "hai tầng kỳ vọng" của deck cũ gộp vào một trang có hình). Dàn ý: trang 3 của mạch 2, đứng đầu thứ tự cắt khi thiếu chỗ.

#### `L03-2-03` Bổ đề: tính Markov của phần tương lai
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Bổ đề.** Giả thiết chung; lịch sử $h_t$ có xác suất dương, kết thúc ở $s$."
  - "Từ đó theo $\tC\pi$:"
  - hiển thị: $$\mathbb E\bigl[G_t\mid H_t=h_t\bigr]=\tD{v_\pi}(s)$$
  - "Ấn định hành động đầu, rồi theo $\tC\pi$:"
  - hiển thị: $$\mathbb E\bigl[G_t\mid H_t=h_t,\,A_t=a\bigr]=\tD{q_\pi}(s,a)$$
- **Số đếm:** 28 (đo; 4 ký hiệu nội dòng); trần 40. Điều kiện của hai đẳng thức ở mặt trang (vòng 1, mạch 2); "lịch sử $h_t$" đặt tên ngay chỗ dùng (L13). Bốn ký hiệu nội dòng (luật cố định); "cặp $(h_t,a)$ có xác suất dương" ở ghi chú diễn giả. Dòng "Ý nghĩa:" có số ở ghi chú diễn giả: bổ đề là kết quả phụ (NT6), lộ trình chứng minh ở `L03-2-02`.
- **Ghi chú diễn giả:** việc thứ ba cần bỏ lịch sử. Một cách trực quan, từ $s$ quá trình bắt đầu lại với cùng $p$ và cùng chính sách. Đây là phần (b) và (d) của Bổ đề 03.2; ghi chú phát biểu đủ bốn phần. Đẳng thức thứ hai ấn định hành động đầu $a$, cặp $(h_t,a)$ có xác suất dương, và tác tử theo $\pi$ từ bước $t+1$. Vì sao đúng: xác suất của $K$ bước kế, khi biết lịch sử, là tích xen kẽ các thừa số $\pi(a\mid s)$ và $p(s',r\mid s,a)$; tích chỉ chứa trạng thái hiện tại của từng bước nhờ tính Markov, và chứa cùng hàm $\pi$, cùng hàm $p$ ở mọi bước nhờ tính dừng. Phần đuôi sau $K$ bước nhỏ hơn $\gamma^KR_{\max}/(1-\gamma)$. Ý nghĩa: trên xe đua, lịch sử (Mát, nhanh, 2, Mát) cho kỳ vọng $3{,}5$, đúng giả định của ví dụ. (≈ 180 âm tiết)
- **Lý do:** kết quả của TB27, bước then chốt của mục tiêu 2 (chỗ dùng tính Markov và tính dừng; báo cáo nguồn mục 6.1: deck nguồn tr. 44 bỏ qua bước này). **Mục tiêu:** 1 (dòng 1). **Liên kết:** ← ba việc; → hệ thức thứ nhất.
- **Quyết định:** sửa trang bổ đề tính Markov của nhóm `L03R-05-…` (chỉ phát biểu (b), (d); bỏ nhãn "Điều kiện áp dụng." theo GC-RL-7).

#### `L03-2-04` Mệnh đề: $q_\pi$ theo $v_\pi$
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Mệnh đề.** Giả thiết chung; với mọi cặp $(s,a)$:"
  - hiển thị: $$\tD{q_\pi}(s,a)=\sum_{s',r}\underbrace{p(s',r\mid s,a)}_{(2)}\bigl[\underbrace{\tA r}_{(3)}+\underbrace{\tB\gamma\,\tD{v_\pi}(s')}_{(4)}\bigr]$$
  - chú giải: "(2) phản hồi · (3) thưởng · (4) giá trị kế, chiết khấu"
  - "**Dạng khác:**" (hiện dần)
  - hiển thị (hiện dần): $$\tD{q_\pi}(s,a)=\tA{r(s,a)}+\tB\gamma\sum_{s'}p(s'\mid s,a)\,\tD{v_\pi}(s')$$
  - "**Trực quan.** $\tB\gamma=0$: chỉ còn thưởng một bước." (hiện dần)
- **Số đếm:** 30 (đo; 2 ký hiệu nội dòng); trần 40. Nhãn (2)–(4) cùng bộ số với định lý `L03-2-07`, nên phép thế ở định lý đúng theo chữ (vòng 1, mạch 2); dạng có $r(s,a)$ ở dòng "Dạng khác:" cho mạch 3.
- **Ghi chú diễn giả:** hệ thức ấn định hành động đầu; phần sau theo $\pi$. Dòng "Trực quan.": khi $\gamma=0$ chỉ còn phần thưởng một bước. Mệnh đề đúng cả khi $\pi(a\mid s)=0$: hành động đầu do ta ấn định, chính sách chỉ có mặt qua $v_\pi(s')$ từ bước sau. Chứng minh ba dòng theo đúng ba việc: tách lợi tức; kỳ vọng theo tầng phản hồi, phần thưởng đi ra ngoài; bổ đề vừa rồi thay kỳ vọng của phần sau bằng $v_\pi(s')$. Dạng có $r(s,a)$ gom tổng theo phần thưởng; trạng thái kết thúc có giá trị 0 nên bỏ khỏi tổng (Mệnh đề 03.3). (≈ 110 âm tiết)
- **Lý do:** hệ thức thứ nhất (công thức trung tâm phụ của mạch, NT31: ba nhãn, chú giải, dòng "Trực quan."; dòng thay số ở trang kế). Chứng minh: lộ trình ở `L03-2-02`, ba dòng ở ghi chú diễn giả (TB28). **Mục tiêu:** 1. **Liên kết:** ← bổ đề; → ví dụ đổi hành động đầu.
- **Quyết định:** sửa trang "$q_\pi$ theo $v_\pi$" của nhóm `L03R-05-…` (thêm `\underbrace`, chú giải).

#### `L03-2-05` Ví dụ: một bước từ Mát dưới $\pi_1$, hành động chậm
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Bước đầu chậm ở Mát, sau đó theo $\tC{\pi_1}$."
  - hình: `one-step-tree-slow.svg`
  - hiển thị (hiện dần): $$\tD{q_{\pi_1}}(\mathrm M,\mathrm{ch})=\tA1+\tB{\tfrac12}\cdot\tD{3{,}5}=2{,}75$$
  - "Bài 02 cộng cả một chuỗi để ra cùng số." (hiện dần)
  - "Nhanh ở Nóng: $\tD{q_{\pi_1}}(\mathrm N,\mathrm{nh})=\tA{-10}+\tB{\tfrac12}\cdot0=-10$." (hiện dần)
- **Số đếm:** 23 (đo; 2 ký hiệu nội dòng); trần 30 (có hình).
- **Ghi chú diễn giả:** tầng hành động chỉ còn nhánh chậm, được ấn định, nên không có trọng số $\pi_1$. Lá duy nhất: thưởng 1, về Mát, giá trị $3{,}5$. Ví dụ 02.11 cộng chuỗi phần thưởng kỳ vọng $1, 2, 1{,}5, 1{,}5, \dots$ để ra $2{,}75$; mệnh đề gói phần chuỗi từ bước 1 vào $v_{\pi_1}(\mathrm M)$. Cùng cách, nhanh ở Nóng cho $-10+\tfrac12\cdot0=-10$ (Ví dụ 03.3). (≈ 100 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch, phần hai (đổi hành động đầu; NT23); dòng thay số của công thức ở `L03-2-04` (NT31). **Mục tiêu:** 1. **Liên kết:** ← $q_\pi$ theo $v_\pi$; → chiều ngược lại.
- **Quyết định:** thêm (deck cũ tính $q$ trên robot).

#### `L03-2-06` Mệnh đề: $v_\pi$ theo $q_\pi$
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Mệnh đề.** Giả thiết chung; với mọi $s$:"
  - hiển thị: $$\tD{v_\pi}(s)=\sum_a\underbrace{\tC{\pi(a\mid s)}}_{(1)}\,\tD{q_\pi}(s,a)$$
  - chú giải: "(1) xác suất chính sách chọn $a$"
  - hiển thị (hiện dần): $$\tD{v_{\pi_1}}(\mathrm M)=\tC0\cdot\underbrace{\tD{2{,}75}}_{q(\mathrm M,\mathrm{ch})}+\tC1\cdot\underbrace{\tD{3{,}5}}_{q(\mathrm M,\mathrm{nh})}=\tD{3{,}5}$$
  - "**Trực quan.** Chính sách tất định chọn đúng một $\tD q$." (hiện dần)
- **Số đếm:** 25 (đo; 3 ký hiệu nội dòng); trần 40. Câu nối bỏ (tiêu đề nêu chiều hệ thức). Dòng "Lưu ý: trung bình, không lấy cực đại" bỏ, vì nó loại sẵn phương án (A) của câu hỏi `L03-2-10` (L2); ý đó ở lời giải `L03-2-10`.
- **Ghi chú diễn giả:** chiều ngược lại gom theo tầng hành động. Chứng minh một dòng: tầng hành động của Bổ đề 03.1 với $X=G_0$, rồi bổ đề tính Markov cho mỗi kỳ vọng có hành động đầu ấn định. Chính sách tất định chọn đúng một giá trị hành động: ở Mát, $\pi_1$ chọn nhanh, $q_{\pi_1}(\mathrm M,\mathrm{nh})=3{,}5$ là phép tính của trang ví dụ đầu. Với chọn đều, hai trọng số đều là $\tfrac12$. Cực đại theo hành động sẽ xuất hiện ở mạch 6, với một nghĩa khác (Mệnh đề 03.4). (≈ 110 âm tiết)
- **Lý do:** hệ thức thứ hai (NT31: một nhãn, chú giải, dòng thay số, dòng "Trực quan."). Chứng minh: ý tưởng ở `L03-2-08` (dòng (2) của chứng minh là đúng hệ thức này cùng bổ đề, TB28). **Mục tiêu:** 1. **Liên kết:** ← ví dụ hành động chậm; → ghép hai hệ thức.
- **Quyết định:** sửa trang "$v_\pi$ theo $q_\pi$" của nhóm `L03R-05-…`.

#### `L03-2-07` Định lý: phương trình Bellman kỳ vọng (Bellman expectation equation)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định lý.** Giả thiết chung; với mọi $s$:"
  - hiển thị (công thức trung tâm của mạch): $$\tD{v_\pi}(s)=\sum_a\underbrace{\tC{\pi(a\mid s)}}_{(1)}\sum_{s',r}\underbrace{p(s',r\mid s,a)}_{(2)}\bigl[\underbrace{\tA r}_{(3)}+\underbrace{\tB\gamma\,\tD{v_\pi}(s')}_{(4)}\bigr]$$
  - chú giải: "(1) chọn · (2) phản hồi · (3) thưởng · (4) giá trị kế, chiết khấu"
  - hiển thị (hiện dần; dòng thay số tại Nóng dưới $\pi_1$): $$\tD{v_{\pi_1}}(\mathrm N)=\tC1\Bigl(\tfrac12\bigl[\tA1+\tB{\tfrac12}\cdot\tD{3{,}5}\bigr]+\tfrac12\bigl[\tA1+\tB{\tfrac12}\cdot\tD{2{,}5}\bigr]\Bigr)+\tC0\cdot\bigl(\tA{-10}+\tB{\tfrac12}\cdot0\bigr)=\tD{2{,}5}$$
  - "**Trực quan.** Gốc cây là trung bình các lá." (hiện dần)
- **Số đếm:** 30 (đo; 1 ký hiệu nội dòng); trần 40. Câu nối bỏ (ý "ghép hai hệ thức" ở ghi chú diễn giả); dòng thay số thành công thức hiển thị (hai công thức hiển thị, TB12). "(1)" … tính là chữ. Ghi chú diễn giả đọc đủ bốn nhãn (tác tử chọn, môi trường phản hồi, thưởng bước đầu, giá trị kế chiết khấu).
- **Ghi chú diễn giả:** thế hệ thức thứ nhất vào hệ thức thứ hai. Tên chính thức: phương trình Bellman kỳ vọng, phương trình (3.14) của Sutton và Barto. Bốn thành phần đọc theo cây: tầng hành động, tầng phản hồi, phần thưởng của bước đầu, giá trị của trạng thái kế chiết khấu một lần; $v_\pi(s')=0$ khi $s'$ kết thúc. Vế phải chỉ chứa $n$ giá trị chưa biết, nên với $n$ trạng thái không kết thúc ta có $n$ phương trình, $n$ ẩn. Dòng tại Nóng: $\pi_1$ chọn chậm, hai phản hồi về Mát và ở Nóng, $\tfrac12(3{,}5+2{,}5)=3$, nên vế phải là $1+\tfrac12\cdot3=2{,}5$. Giả thiết chung có mặt đầy đủ: thiếu tính Markov hay tính dừng thì phương trình sai (Định lý 03.5). (≈ 150 âm tiết)
- **Lý do:** kết quả chính của mạch (NT31, NT32: bốn nhãn, chú giải, dòng thay số, dòng "Trực quan."; TB28: giả thiết trên mặt trang). **Mục tiêu:** 1. **Liên kết:** ← hai hệ thức; → ý tưởng chứng minh.
- **Quyết định:** sửa trang định lý Bellman của nhóm `L03R-05-…` (bốn `\underbrace`, thay số trên xe đua). Nguồn: deck nguồn tr. 45–46, 56.

#### `L03-2-08` Ý tưởng chứng minh: phương trình Bellman kỳ vọng
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị (`aligned`, bốn dòng, mỗi dòng có nhãn `\quad(1)` … `\quad(4)` ở cuối): $$\begin{aligned}\tD{v_\pi}(s)&=\mathbb E\bigl[\tA{R_1}+\tB\gamma G_1\mid S_0=s\bigr]&&(1)\\&=\textstyle\sum_a\tC{\pi(a\mid s)}\,\mathbb E\bigl[\tA{R_1}+\tB\gamma G_1\mid S_0=s,A_0=a\bigr]&&(2)\\&=\textstyle\sum_a\tC{\pi(a\mid s)}\sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\mathbb E[G_1\mid H_1]\bigr]&&(3)\\&=\textstyle\sum_a\tC{\pi(a\mid s)}\sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\tD{v_\pi}(s')\bigr]&&(4)\end{aligned}$$
  - chú giải: "(1) tách lợi tức · (2), (3) hai tầng, Markov một bước"
  - hộp (hiện dần): "**Câu hỏi:** Quy tắc lái đổi theo bước chẵn, lẻ thì dòng nào hỏng?"
  - "**Lời giải:** dòng (4)." (hiện dần)
  - chú giải (hiện dần sau lời giải): "(4) Markov mọi bước sau, tính dừng"
- **Số đếm:** 36 (đo; 0 ký hiệu nội dòng); trần lint 40. Câu nối bỏ: chú giải đã gắn mỗi dòng với kết quả nó dùng.
- **Ghi chú diễn giả:** mỗi dòng dùng một kết quả đã có. Dòng 1 là Mệnh đề 02.10(a), đẳng thức trên từng quỹ đạo. Dòng 2 là tầng hành động, trọng số $\pi(a\mid s)$. Dòng 3 là tầng phản hồi; trong nhóm đã biết phản hồi, phần thưởng $r$ đi ra ngoài kỳ vọng. Dòng 4 là bổ đề tính Markov của phần tương lai với lịch sử $H_1=(s,a,r,s')$; mọi lợi tức bị chặn bởi $R_{\max}/(1-\gamma)$ nên các kỳ vọng tồn tại. Lời giải câu hỏi: nếu người lái chậm ở bước chẵn và nhanh ở bước lẻ, lợi tức kỳ vọng từ Mát phụ thuộc bước hiện tại chẵn hay lẻ, nên không có một số $v(\mathrm M)$ chung để thay vào dòng 4; ba dòng đầu chỉ dùng bước 0 (Nhận xét 03.7). (≈ 170 âm tiết, trang chứng minh)
- **Lý do:** NT6 (ý tưởng chứng minh trên trang riêng, 3–5 bước); trang này là ý tưởng chứng minh của `L03-2-06`, `L03-2-07` và `L03-2-09` (TB28, M10); câu tự giải thích TB28 Đ9 cho vế "tính dừng" của mục tiêu 1. **Mục tiêu:** 1 (chỗ dùng tính Markov). **Liên kết:** ← định lý; → phương trình cho $q_\pi$.
- **Quyết định:** sửa trang chứng minh của nhóm `L03R-05-…` (bốn dòng có nhãn, câu hỏi bước then chốt).

#### `L03-2-09` Hệ quả: phương trình Bellman cho $q_\pi$ và sơ đồ cập nhật
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - câu nối: "Thế $\tD{v_\pi}(s')$ vào hệ thức thứ nhất."
  - "**Hệ quả.** Giả thiết chung; với mọi cặp $(s,a)$:"
  - hiển thị: $$\tD{q_\pi}(s,a)=\sum_{s',r}p(s',r\mid s,a)\Bigl[\tA r+\tB\gamma\underbrace{\sum_{a'}\tC{\pi(a'\mid s')}\,\tD{q_\pi}(s',a')}_{=\,\tD{v_\pi}(s')}\Bigr]$$
  - hình: `backup-diagrams.svg` (rộng ≥ 900 px)
  - "**Sơ đồ cập nhật** (backup diagram) của hai phương trình."
- **Số đếm:** 26 (đo; 2 ký hiệu nội dòng); trần 30 (có hình). Hai phần tử mới (phương trình cho $q_\pi$, tên "sơ đồ cập nhật") là một kết quả và tên hình của nó: ngoại lệ TB11 ghi ở mục 7. Hai sơ đồ cạnh nhau thay cho chú giải bằng chữ (NT30).
- **Ghi chú diễn giả:** cùng cách như định lý, ta viết phương trình chỉ chứa $q_\pi$: thế hệ thức thứ hai vào hệ thức thứ nhất (chứng minh, TB28). Trong phương trình cho $q_\pi$, $a$ là hành động ấn định ở bước đầu, $a'$ là hành động chính sách chọn ở bước sau, nên trọng số là $\pi(a'\mid s')$; tổng ngoài mang xác suất của môi trường, tổng trong mang xác suất của chính sách, ngược thứ tự với phương trình cho $v_\pi$. Đọc hình: vòng rỗng là trạng thái, chấm đặc là cặp trạng thái–hành động; sơ đồ trái là phương trình cho $v_\pi$, sơ đồ phải cho $q_\pi$. Sơ đồ không phải đồ thị chuyển: hai nút Mát là cùng một trạng thái. Xe đua có hai phương trình cho $v$, bốn phương trình cho $q$ (Hệ quả 03.6; Sutton và Barto tr. 59, 61). (≈ 160 âm tiết)
- **Lý do:** kết quả cuối của mạch; sơ đồ cập nhật dùng lại ở mạch 6 (`L03-6-02`). **Mục tiêu:** 1. **Liên kết:** ← ý tưởng chứng minh; → câu hỏi.
- **Quyết định:** sửa trang hệ quả và trang sơ đồ cập nhật của nhóm `L03R-05-…` (gộp hai trang thành một). Nguồn: deck nguồn tr. 56–57.

#### `L03-2-10` Câu hỏi: trung bình theo chính sách
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Chọn đều ở Mát, hai giá trị hành động là $x$, $y$. Giá trị ở Mát bằng"
  - hiển thị (ba phương án): $$\text{(A)}\ \max(x,y)\qquad\text{(B)}\ \tfrac12(x+y)\qquad\text{(C)}\ x+y$$
  - "**Lời giải:** (B): trung bình theo chính sách." (hiện dần)
  - câu nối ra: "Hai vế cùng chứa giá trị chưa biết." (hiện dần)
- **Số đếm:** 35 (đo; 2 ký hiệu nội dòng); trần 40. Ba phương án gom vào một công thức hiển thị (luật cố định ≤ 4 ký hiệu nội dòng); giá trị gọi $x$, $y$ để không trùng chữ $a$ chỉ hành động. Câu nối ra trên mặt trang (vòng 1).
- **Ghi chú diễn giả:** theo hệ thức $v_\pi$ theo $q_\pi$, $v(\mathrm M)=\tfrac12x+\tfrac12y$, tức lấy trung bình có trọng số là xác suất chọn của chính sách, không phải cực đại. (A) thay trung bình bằng cực đại, lỗi đã gặp trong lời giải cũ của học phần; cực đại thuộc về phương trình tối ưu ở mạch 6. (C) quên trọng số xác suất. Với chọn đều, $v(\mathrm M)$ và $v(\mathrm N)$ đều chưa biết và cùng xuất hiện ở vế phải của hai phương trình, nên phương trình chưa cho ngay một con số; mạch 3 gom chúng thành một hệ. (≈ 120 âm tiết)
- **Lý do:** "Câu hỏi:" của mạch sau ý chính cuối (NT33, nhầm lẫn thật: Nhận xét 03.25 cũ, lời giải 03.15 cũ); câu nối ra. **Mục tiêu:** 1. **Liên kết:** ← hệ quả; → mạch 3.
- **Quyết định:** thêm.

**Thời lượng mạch 2:** tiêu đề 0,5; ví dụ 3; trực quan 2; bổ đề 2,5; $q$ theo $v$ 2; ví dụ chậm 1,5; $v$ theo $q$ 2; định lý 3; ý tưởng chứng minh 2,5; hệ quả 1,5; câu hỏi 1,5 → 22 phút.

### Mạch 3. Dạng ma trận và nghiệm duy nhất

`#/3`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 9 trang, 18 phút. Ghi chú `## 3.`.

**Dòng dẫn (cho người viết, không lên trang):** mạch viết các phương trình Bellman của một chính sách thành một hệ tuyến tính, chứng minh hệ có đúng một nghiệm khi $\gamma<1$ và giải tay hệ của $\pi_1$.

**Câu chuyện.** Dưới $\pi_1$, phương trình Bellman tại Mát và Nóng là hai phương trình tuyến tính, hai ẩn. Lấy trung bình theo chính sách trước cho ma trận chuyển $P_\pi$ và vector phần thưởng $r_\pi$, và hệ thành $v=r_\pi+\gamma P_\pi v$. Nhân với $P_\pi$ không làm tăng phần tử lớn nhất về trị tuyệt đối, nên với $\gamma<1$ hệ chỉ có một nghiệm, là $v_\pi$; chuỗi Neumann đọc nghiệm đó theo từng bước. Bỏ $\gamma<1$, luôn chậm làm hệ vô nghiệm. Với hệ $2\times2$ của $\pi_1$, một phép nghịch đảo cho lại $(3{,}5;2{,}5)$.

**Thứ tự trên deck:** `L03-3-00` → `L03-3-01` → … → `L03-3-08`.

**Chu trình TB27 (thứ tự vòng 1: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):** bài toán (`L03-3-01`) → trực giác và ví dụ có số (hình đồ thị và ma trận của $\pi_1$, `L03-3-02`) → định nghĩa (`L03-3-03`, kèm dòng "Ví dụ." trên chọn đều) → kết quả (`L03-3-04`, `L03-3-05`, `L03-3-06`) → vận dụng (phản ví dụ `L03-3-07` trên chính ví dụ chung) → kiểm tra (`L03-3-06`, `L03-3-08`); phép giải một lần là trang đầu của mạch 4 (`L03-4-01`). Từ ví dụ sang công thức: mỗi cạnh của đồ thị $\pi_1$ là một ô của $P_{\pi_1}$; hai phương trình của `L03-3-01` là hai hàng của $v=r_\pi+\gamma P_\pi v$.

#### `L03-3-00` Dạng ma trận và nghiệm duy nhất (điểm vào mạch 3)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-3"`.
- **Mặt trang:** `span.strand-number` "3."; h2 "Dạng ma trận và nghiệm duy nhất"; `p.strand-keys` "ma trận chuyển $P_\pi$ · vector $r_\pi$ · dạng ma trận · nghiệm duy nhất · chuỗi Neumann".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: giá trị của một chính sách là nghiệm duy nhất của một hệ tuyến tính khi $\gamma<1$. Thừa hưởng: một phương trình Bellman cho mỗi trạng thái. Việc của mạch: viết các phương trình thành dạng ma trận và chứng minh hệ có đúng một nghiệm. Đầu ra: công thức $v_\pi=(I-\gamma P_\pi)^{-1}r_\pi$ và một lần giải tay. (≈ 75 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← câu hỏi `L03-2-10`; → bài toán hai ẩn.
- **Quyết định:** sửa trang tiêu đề mạch 6 của deck cũ (`L03R-06-00`); bỏ dòng dẫn.

#### `L03-3-01` Bài toán: hai phương trình, hai ẩn
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - câu nối: "Dưới $\tC{\pi_1}$, mỗi trạng thái một phương trình."
  - hiển thị: $$\begin{aligned}\tD v(\mathrm M)&=\tA2+\tB{\tfrac12}\bigl(\tfrac12\tD v(\mathrm M)+\tfrac12\tD v(\mathrm N)\bigr)\\\tD v(\mathrm N)&=\tA1+\tB{\tfrac12}\bigl(\tfrac12\tD v(\mathrm M)+\tfrac12\tD v(\mathrm N)\bigr)\end{aligned}$$
  - "Cần dạng chung, và điều kiện để nghiệm duy nhất là $\tD{v_\pi}$." (hiện dần)
- **Số đếm:** 20 (đo; 2 ký hiệu nội dòng); trần 40. Hai phương trình là của $\pi_1$ tại Mát và Nóng.
- **Ghi chú diễn giả:** mỗi hệ số $\tfrac14$ là $\gamma=\tfrac12$ nhân xác suất chuyển $\tfrac12$. Hai ẩn là $v(\mathrm M)$, $v(\mathrm N)$; hệ tuyến tính vì phương trình Bellman tuyến tính theo giá trị. Với chọn đều, hệ cũng có hai ẩn nhưng hệ số khác ở mỗi hàng. Hai câu cần trả lời trước khi giải: hệ có dạng chung nào cho MDP bất kỳ, và khi nào nó có đúng một nghiệm, nghiệm đó là $v_\pi$. (≈ 100 âm tiết)
- **Lý do:** bài toán của TB27 cho mạch, dựng trên ví dụ chung. **Mục tiêu:** 2, 3. **Liên kết:** ← tiêu đề mạch; → định nghĩa $P_\pi$, $r_\pi$.
- **Quyết định:** sửa `L03R-06-01` (hệ của robot thay bằng hệ của $\pi_1$; bài toán đánh giá chính sách đã lên `L03-1-05`).

#### `L03-3-02` Ví dụ: ma trận của $\pi_1$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Mỗi cạnh của đồ thị là một ô."
  - hình: `matrix-graph-pi1.svg` (rộng ≥ 900 px)
  - hiển thị (hiện dần): $$P_{\pi_1}=\begin{pmatrix}\tfrac12&\tfrac12\\[2pt]\tfrac12&\tfrac12\end{pmatrix},\qquad\tA{r_{\pi_1}}=\begin{pmatrix}2\\1\end{pmatrix}$$
  - "Tổng hàng bằng 1 trừ xác suất kết thúc." (hiện dần)
  - "Luôn nhanh có hàng Nóng $(0;\,0)$: xe chắc chắn sang $\mathrm Q$." (hiện dần)
- **Số đếm:** 28 (đo; 2 ký hiệu nội dòng); trần 30 (có hình). Ví dụ có số đứng trước định nghĩa (vòng 1, mạch 3).
- **Ghi chú diễn giả:** đọc hình: mỗi cạnh của đồ thị bên trái là một ô của lưới bên phải; cạnh từ $s_i$ tới $s_j$ ghi $(P_{\pi_1})_{ij}$, cột bên cạnh ghi $(r_{\pi_1})_i$. Mỗi trạng thái có một hành động với xác suất 1, nên hàng $i$ là phân phối của trạng thái kế dưới hành động đó: nhanh ở Mát, chậm ở Nóng. Với luôn nhanh, $P=\begin{pmatrix}\tfrac12&\tfrac12\\0&0\end{pmatrix}$ và $r=(2;-10)$; hàng Nóng bằng 0 đúng bằng xác suất 1 quá nhiệt (Ví dụ 03.4). (≈ 130 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch, phần một (NT23); hình thay chữ (NT30). **Mục tiêu:** 3. **Liên kết:** ← định nghĩa; → dạng ma trận.
- **Quyết định:** thêm (thay ma trận của robot).

#### `L03-3-03` Định nghĩa: ma trận chuyển (transition matrix) và vector phần thưởng (reward vector)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Với $\mathcal S=\{s_1,\dots,s_n\}$ và chính sách $\tC\pi$:"
  - hiển thị: $$(P_\pi)_{ij}=\sum_a\underbrace{\tC{\pi(a\mid s_i)}}_{(1)}\,p(s_j\mid s_i,a),\qquad(\tA{r_\pi})_i=\sum_a\tC{\pi(a\mid s_i)}\,\tA{r(s_i,a)}$$
  - chú giải: "(1) trung bình theo chính sách · mỗi ô: xác suất một bước"
  - "**Ví dụ.** Chọn đều ở Mát:" (hiện dần)
  - hiển thị (hiện dần): $$\tfrac12\,(1;\,0)+\tfrac12\,(\tfrac12;\,\tfrac12)=(\tfrac34;\,\tfrac14),\qquad\tfrac12\cdot\tA1+\tfrac12\cdot\tA2=\tA{1{,}5}$$
  - "**Trực quan.** $\tC\pi$ tất định: hàng $i$ là phân phối kế." (hiện dần)
- **Số đếm:** 37 (đo; 4 ký hiệu nội dòng); trần 40. Tên tiếng Anh ở tiêu đề (không tính mật độ). Dòng "Ví dụ." trên chọn đều cho nhãn "trung bình theo chính sách" một con số (vòng 1, mạch 3).
- **Ghi chú diễn giả:** chính sách cố định, nên ta lấy trung bình theo hành động trước. Dòng "Trực quan.": với chính sách tất định, mỗi hàng $i$ chính là phân phối của trạng thái kế dưới hành động $\pi(s_i)$. $(P_\pi)_{ij}$ là xác suất chuyển từ $s_i$ sang $s_j$ trong một bước khi theo $\pi$; $(r_\pi)_i$ là phần thưởng kỳ vọng một bước từ $s_i$. Dãy trạng thái khi theo $\pi$ là chuỗi Markov cảm sinh (induced Markov chain) của $\pi$; chuỗi này kèm phần thưởng là quá trình phần thưởng Markov (Markov reward process, MRP), tên dùng trong deck nguồn tr. 30, 34. Tổng hàng $i$ bằng 1 trừ xác suất kết thúc trong một bước từ $s_i$ (Định nghĩa 03.8). Ví dụ chọn đều ở Mát lấy trung bình hàng của chậm, $(1;0)$, và hàng của nhanh, $(\tfrac12;\tfrac12)$, với trọng số $\tfrac12$; thưởng kỳ vọng là trung bình của 1 và 2. (≈ 160 âm tiết)
- **Lý do:** định nghĩa của TB27 (một phần tử mới: cặp $P_\pi$, $r_\pi$); định nghĩa đại lượng cốt lõi, có trong bảng công thức trung tâm (NT31: nhãn, chú giải, dòng thay số ở `L03-3-02`, dòng "Trực quan."). Hai tên "chuỗi Markov cảm sinh", "MRP" để ở ghi chú diễn giả (TB11; lệch dàn ý, mục 7, lệch 5). **Mục tiêu:** 3. **Liên kết:** ← bài toán; → ma trận của $\pi_1$.
- **Quyết định:** sửa trang định nghĩa của nhóm `L03R-06-…` (ký hiệu Sutton và Barto thay ký hiệu $\mathcal P^\pi$, $\mathcal R^\pi$ của deck nguồn). Nguồn: deck nguồn tr. 30, 34.

#### `L03-3-04` Mệnh đề: dạng ma trận của phương trình Bellman kỳ vọng
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Mệnh đề.** Giả thiết chung:"
  - hiển thị: $$\tD{v_\pi}=\underbrace{\tA{r_\pi}}_{(1)}+\underbrace{\tB\gamma P_\pi\tD{v_\pi}}_{(2)}\quad\Longleftrightarrow\quad(I-\tB\gamma P_\pi)\,\tD{v_\pi}=\tA{r_\pi}$$
  - chú giải: "(1) thưởng một bước · (2) giá trị bước sau"
  - hiển thị (hiện dần): $$\tD{\begin{pmatrix}3{,}5\\2{,}5\end{pmatrix}}=\tA{\begin{pmatrix}2\\1\end{pmatrix}}+\tB{\tfrac12}\begin{pmatrix}\tfrac12&\tfrac12\\[2pt]\tfrac12&\tfrac12\end{pmatrix}\tD{\begin{pmatrix}3{,}5\\2{,}5\end{pmatrix}}$$
  - "**Trực quan.** Hàng $i$ là phương trình Bellman tại $s_i$." (hiện dần)
  - "**Chứng minh.** Đổi thứ tự hai tổng hữu hạn." (hiện dần)
- **Số đếm:** 33 (đo; 2 ký hiệu nội dòng); trần 40. Câu nối "gom $n$ phương trình thành một phương trình vector" ở ghi chú diễn giả; dòng "Chứng minh." thêm theo TB28 (cổng M10). $v_\pi$ là vector cột theo thứ tự trạng thái: ghi chú diễn giả.
- **Ghi chú diễn giả:** gom $n$ phương trình thành một phương trình vector. Chứng minh: viết phương trình Bellman tại $s_i$ với $r(s_i,a)$, đổi thứ tự hai tổng hữu hạn, các hệ số thành đúng $(r_\pi)_i$ và $(P_\pi)_{ij}$ (Mệnh đề 03.9). Trạng thái kết thúc vắng mặt vì giá trị bằng 0. Dòng thay số kiểm hàng Mát: $2+\tfrac12\cdot\tfrac12(3{,}5+2{,}5)=3{,}5$, hàng Nóng: $1+1{,}5=2{,}5$. Hệ có $n$ phương trình, $n$ ẩn; nó có đúng một nghiệm khi và chỉ khi $I-\gamma P_\pi$ khả nghịch. (≈ 130 âm tiết)
- **Lý do:** công thức trung tâm của mạch (NT31: hai nhãn, chú giải, dòng thay số, dòng "Trực quan."). **Mục tiêu:** 2, 3. **Liên kết:** ← ví dụ ma trận; → nghiệm duy nhất.
- **Quyết định:** sửa `L03R-06-07` (dạng ma trận; hàng cuối sửa theo báo cáo nguồn mục 6.1). Nguồn: deck nguồn tr. 47.

#### `L03-3-05` Định lý: nghiệm duy nhất và chuỗi Neumann (Neumann series)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định lý.** Giả thiết chung: $I-\tB\gamma P_\pi$ khả nghịch, nghiệm duy nhất:"
  - hiển thị: $$\tD{v_\pi}=(I-\tB\gamma P_\pi)^{-1}\tA{r_\pi}=\sum_{k\ge0}\underbrace{\tB{\gamma^k}P_\pi^k\tA{r_\pi}}_{(1)}$$
  - chú giải: "(1) thưởng kỳ vọng từng bước, chiết khấu"
  - "**Ý nghĩa:** với $\tC{\pi_1}$:" (hiện dần)
  - hiển thị (hiện dần): $$P_{\pi_1}\tA{r_{\pi_1}}=\tA{(1{,}5;\,1{,}5)},\qquad\tD{v_{\pi_1}}(\mathrm M)=\tA2+\tA{1{,}5}\,\tB{\bigl(\tfrac12+\tfrac14+\cdots\bigr)}=\tD{3{,}5}$$
  - "**Trực quan.** $\tB\gamma=0$: chỉ còn $\tA{r_\pi}$." (hiện dần)
- **Số đếm:** 29 (đo; 4 ký hiệu nội dòng); trần 40. Ba mục (a)–(c) gộp vào câu định lý và công thức hiển thị, đường tính của $1{,}5$ ở hiển thị thứ hai (luật cố định ≤ 4 ký hiệu nội dòng; vòng 1, mạch 3).
- **Ghi chú diễn giả:** còn lại điều kiện để hệ có đúng một nghiệm. khả nghịch nghĩa là hệ vuông có đúng một nghiệm, và nghiệm đó là giá trị của chính sách; chuỗi Neumann đọc nghiệm theo bước: hàng $i$ của $P_\pi^k$ là phân phối của trạng thái ở bước $k$ khi xuất phát ở $s_i$, phần thiếu là xác suất đã kết thúc, nên $\gamma^kP_\pi^kr_\pi$ là phần thưởng kỳ vọng của bước $k$, chiết khấu $k$ lần. Dòng "Trực quan.": với $\gamma=0$ chỉ còn số hạng $k=0$. Với $\pi_1$, $P_{\pi_1}^k=P_{\pi_1}$ và $P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$: chuỗi Neumann là chuỗi hình học của Bài 02 viết bằng ma trận. Với tập trạng thái vô hạn, nghiệm chỉ duy nhất trong lớp hàm bị chặn (Định lý 03.10). (≈ 150 âm tiết)
- **Lý do:** kết quả chính của mạch (TB28: giả thiết trên mặt trang qua "giả thiết chung"; NT31: nhãn, chú giải, dòng thay số). Dòng "Phạm vi" của dàn ý chuyển sang `L03-3-07`, nơi có phản ví dụ $\gamma=1$. **Mục tiêu:** 2. **Liên kết:** ← dạng ma trận; → ý tưởng chứng minh.
- **Quyết định:** sửa `L03R-06-07b` (thêm chuỗi Neumann và nghĩa theo bước).

#### `L03-3-06` Ý tưởng chứng minh: nghiệm duy nhất
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị (`aligned`, ba dòng, nhãn `\quad(1)` … `\quad(3)` ở cuối dòng như `L03-2-08`): $$\begin{aligned}&\lVert x\rVert_\infty=\max_i\lvert x_i\rvert,\qquad\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty&&(1)\\&x=\tB\gamma P_\pi x\ \Rightarrow\ \lVert x\rVert_\infty\le\tB\gamma\lVert x\rVert_\infty\ \Rightarrow\ x=0&&(2)\\&(I-\tB\gamma P_\pi)\,\tD{v_\pi}=\tA{r_\pi}&&(3)\end{aligned}$$
  - `ol` (số thứ tự trùng nhãn dòng):
    - "Hàng của $P_\pi$ không âm, tổng ≤ 1: không tăng **chuẩn cực đại** (max norm)."
    - "Hệ thuần nhất chỉ có nghiệm $0$."
    - "$\tD{v_\pi}$ thỏa hệ: nghiệm duy nhất."
  - hộp (hiện dần): "**Câu hỏi:** Với $\tB\gamma=1$, dòng nào hỏng?"
  - "**Lời giải:** dòng (2)." (hiện dần)
- **Số đếm:** 38 (đo; 4 ký hiệu nội dòng); trần lint 40. Câu nối bỏ: nó in sẵn lời giải (cổng M3). Ba ý đánh số (1)–(3) như `L03-2-08`, không gọi "bước" (luật cố định). Chuẩn cực đại định nghĩa ngay trong dòng (1) (L13).
- **Ghi chú diễn giả:** chứng minh bằng chuẩn cực đại. Dòng (1): phần tử của $P_\pi$ không âm và tổng hàng không quá 1, nên $\lvert(P_\pi x)_i\rvert\le\sum_j(P_\pi)_{ij}\lvert x_j\rvert\le\lVert x\rVert_\infty$. Dòng (2): nếu $x=\gamma P_\pi x$ thì $\lVert x\rVert_\infty\le\gamma\lVert x\rVert_\infty$, và $\gamma<1$ buộc $x=0$; ma trận vuông chỉ có nghiệm tầm thường thì khả nghịch. Dòng (3): theo mệnh đề dạng ma trận, $v_\pi$ là một nghiệm. Chuỗi Neumann: tổng lồng cho $(I-\gamma P_\pi)S_K=I-\gamma^KP_\pi^K$, và $\gamma^KP_\pi^K\to0$. Lời giải: dòng (2); với $\gamma=1$, bất đẳng thức $\lVert x\rVert\le\lVert x\rVert$ không ép $x=0$; luôn chậm có $x=\mathbf 1$ thỏa $x=Px$. (≈ 170 âm tiết, trang chứng minh)
- **Lý do:** NT6; câu tự giải thích TB28 Đ9 (câu tự kiểm tra 1 của ghi chú §3). **Mục tiêu:** 2. **Liên kết:** ← định lý; → phản ví dụ $\gamma=1$.
- **Quyết định:** thêm (deck cũ chỉ phát biểu, không có ý tưởng chứng minh).

#### `L03-3-07` Ví dụ: hệ suy biến khi $\gamma=1$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Luôn chậm, $\tB\gamma=1$:"
  - hiển thị: $$P_{\pi_{\mathrm{ch}}}=\begin{pmatrix}1&0\\\tfrac12&\tfrac12\end{pmatrix},\qquad I-P_{\pi_{\mathrm{ch}}}=\begin{pmatrix}0&0\\-\tfrac12&\tfrac12\end{pmatrix},\qquad(I-P_{\pi_{\mathrm{ch}}})\,\mathbf 1=\mathbf 0,\qquad\mathbf 1=(1;\,1)$$
  - "Hàng Mát, $\tD v(\mathrm M)=\tA1+\tD v(\mathrm M)$, vô nghiệm: lợi tức không hữu hạn." (hiện dần)
  - "**Lưu ý:** với $\tB\gamma=1$, hệ vẫn có nghiệm duy nhất khi từ mọi trạng thái lượt chắc chắn kết thúc." (hiện dần)
  - "Luôn nhanh vẫn có $\tD v=(-6;\,-10)$." (hiện dần)
- **Số đếm:** 38 (đo; 4 ký hiệu nội dòng); trần 40. Dòng "Lưu ý:" theo đúng "Phạm vi" của Định lý 03.10: chỉ (a), (b), và lượt kết thúc với xác suất 1 từ mọi trạng thái (cổng M4); chuỗi mệnh đề nối bằng dấu chấm phẩy tách thành hai dòng (L8). $\mathbf 1$ định nghĩa trong công thức (L13).
- **Ghi chú diễn giả:** ma trận của luôn chậm với $\gamma=1$: Mát–chậm về Mát với xác suất 1, Nóng–chậm về Mát hay ở Nóng, mỗi nhánh $\tfrac12$; phần thưởng 1 ở cả hai. Vector toàn 1 bị đưa về 0, nên ma trận không khả nghịch; lượt không bao giờ kết thúc và lợi tức $1+1+\cdots$ không hữu hạn, Định nghĩa 02.14 không cho giá trị. Với luôn nhanh, $I-P$ có định thức $\tfrac12$, hệ cho $(-6;-10)$, khớp $-6$ của Ví dụ 02.10, vì xe chắc chắn quá nhiệt. Phạm vi theo Sutton và Barto §4.1 (Ví dụ 03.5). $\pi_1$ và $\pi_2$ cũng suy biến khi $\gamma=1$ vì không bao giờ kết thúc (số liệu G2). (≈ 150 âm tiết)
- **Lý do:** phản ví dụ của TB27 trên chính ví dụ chung (luật cố định); dòng "Phạm vi" của định lý (mục tiêu 2, rủi ro 13). **Mục tiêu:** 2. **Liên kết:** ← ý tưởng chứng minh (dòng (2) hỏng); → giải một lần.
- **Quyết định:** sửa trang phản ví dụ $\gamma=1$ của nhóm `L03R-06-…` (robot thay bằng luôn chậm).

#### `L03-3-08` Câu hỏi: dấu của giá trị
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Nếu $\tA{r_\pi}\ge0$, $\tD{v_\pi}$ có phần tử âm được không?"
  - `ol type="A"`: "có, vì $I-\tB\gamma P_\pi$ có phần tử âm" · "không, chuỗi Neumann không âm" · "tùy hệ số chiết khấu"
  - "**Lời giải:** (B)." (hiện dần)
  - câu nối ra: "Còn cần cách giải hệ $n$ ẩn." (hiện dần)
- **Số đếm:** 39 (đo; 4 ký hiệu nội dòng); trần 40. Câu nối ra trên mặt trang nêu giới hạn của mạch (vòng 1).
- **Ghi chú diễn giả:** giả thiết chung có $\gamma<1$. Theo chuỗi Neumann, mỗi $P_\pi^k$ có phần tử không âm và $\gamma^k\ge0$, nên mọi số hạng $\gamma^kP_\pi^kr_\pi$ không âm và tổng cũng không âm. (A) suy dấu của nghịch đảo từ dấu phần tử của $I-\gamma P_\pi$; ở $\pi_1$, ma trận có $-\tfrac14$ mà nghịch đảo có mọi phần tử dương. (C) quên rằng mọi $\gamma^k$ không âm. Câu nối ra: nghịch đảo tay chỉ làm được ở hệ nhỏ; mạch 4 cần một quy trình lập và giải hệ cho MDP hữu hạn bất kỳ, kèm chi phí. (≈ 130 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch (NT33; câu tự kiểm tra 3 của ghi chú §3); câu nối ra. Lệch dàn ý: câu "$\gamma=1$, chính sách nào suy biến" đã được `L03-3-07` trả lời trên mặt trang (mục 7, lệch 6). **Mục tiêu:** 2. **Liên kết:** ← giải một lần; → mạch 4.
- **Quyết định:** thêm.

**Thời lượng mạch 3:** tiêu đề 0,5; bài toán 2; định nghĩa 2,5; ví dụ ma trận 2; dạng ma trận 2; định lý 3; ý tưởng chứng minh 2,5; $\gamma=1$ 2; câu hỏi 1,5 → 18 phút. Thứ tự: ví dụ ma trận `L03-3-02` trước định nghĩa `L03-3-03` (vấn đề → trực giác → ví dụ có số → phát biểu, vòng 1).

### Mạch 4. Đánh giá chính sách bằng giải hệ

`#/4`, `data-mach="chinh"`, `data-bai-toan="1"`, 11 trang, 20 phút. Ghi chú `## 4.`. Thuật toán chính `ĐÁNH-GIÁ-GIẢI-HỆ`, vòng rút gọn (ý tưởng và cập nhật tính tay ở `L03-4-01`).

**Dòng dẫn (cho người viết, không lên trang):** mạch gói ba việc của mạch 3 thành thuật toán `ĐÁNH-GIÁ-GIẢI-HỆ` có bốn hàm con, chạy tay trên luôn nhanh, nêu điểm cài đặt và chi phí.

**Câu chuyện.** Ba việc làm tay ở mạch 3 (lập ma trận, giải hệ, kiểm nghiệm) thành ba hàm con `LẬP-HỆ`, `GIẢI-TUYẾN-TÍNH`, `KIỂM-PHẦN-DƯ`; hàm thứ tư `TÍNH-Q` lấy $q_\pi$ từ $v_\pi$ theo hệ thức thứ nhất của mạch 2. Chạy trên luôn nhanh: hàng Nóng của $P$ bằng 0, hệ cho $v=(-\tfrac23;-10)$, khớp phép liệt kê của Bài 02, phần dư 0. `TÍNH-Q` cho thấy lái chậm một bước rồi theo luôn nhanh được nhiều hơn luôn nhanh ở cả hai trạng thái. Thuật toán dừng sau hữu hạn phép tính, tốn khoảng $\tfrac23n^3$ phép tính, $n^2$ ô nhớ và cần biết $p$; nó đánh giá một chính sách mỗi lần, chưa so sánh được chính sách nào tốt hơn.

**Thứ tự trên deck:** `L03-4-00` → `L03-4-01` → … → `L03-4-10`. Vòng rút gọn: ý tưởng (`L03-4-01`) → listing (`L03-4-02`, `L03-4-03`) → chạy tay (`L03-4-04` … `L03-4-06`) → cài đặt (`L03-4-07`) → đánh giá (`L03-4-08`) → câu hỏi (`L03-4-09`) → bài tập (`L03-4-10`). Ký hiệu trong listing, chạy tay và ghi chú khớp nhau: $P$, $r$, $A=I-\gamma P$, $v$, $q$, $\rho$ (một giá trị phần thưởng), $\eta$ (dung sai).

#### `L03-4-00` Đánh giá chính sách bằng giải hệ (điểm vào mạch 4)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-4"`.
- **Mặt trang:** `span.strand-number` "4."; h2 "Đánh giá chính sách bằng giải hệ"; `p.strand-keys` "lập hệ · giải hệ · phần dư · giá trị hành động · chi phí bậc ba".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: đánh giá một chính sách là lập rồi giải một hệ tuyến tính, sau hữu hạn phép tính. Thừa hưởng: hệ có đúng một nghiệm và một lần giải tay hệ $2\times2$. Việc của mạch: viết quy trình cho MDP hữu hạn bất kỳ, chạy tay trên luôn nhanh, nêu chi phí. Đầu ra: thuật toán `ĐÁNH-GIÁ-GIẢI-HỆ` và giá trị hành động của luôn nhanh. (≈ 85 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← câu hỏi `L03-3-08`; → listing.
- **Quyết định:** thêm (deck cũ đặt thuật toán trong mạch 6 cùng dạng ma trận; nay tách mạch thuật toán chính theo NT-RL-14).

#### `L03-4-01` Ý tưởng: giải hệ một lần
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - câu nối: "Giải một lần, không cộng chuỗi."
  - `ul` (hiện dần từng mục):
    - "Lập $P_\pi$, $\tA{r_\pi}$ từ hàm động lực."
    - "Giải hệ sau hữu hạn phép tính."
    - "Thay nghiệm vào hệ: **phần dư** (residual)."
  - "**Nhắc lại:**" hiển thị $$\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac1{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$$
  - hiển thị (`aligned`, bốn dòng, hiện dần từng dòng; dòng cuối kiểm hàng Mát): $$\begin{aligned}I-\tB{\tfrac12}P_{\pi_1}&=\begin{pmatrix}\tfrac34&-\tfrac14\\[2pt]-\tfrac14&\tfrac34\end{pmatrix},\quad\det=\tfrac34\cdot\tfrac34-\tfrac14\cdot\tfrac14=\tfrac12\\(I-\tB{\tfrac12}P_{\pi_1})^{-1}&=2\begin{pmatrix}\tfrac34&\tfrac14\\[2pt]\tfrac14&\tfrac34\end{pmatrix}=\begin{pmatrix}\tfrac32&\tfrac12\\[2pt]\tfrac12&\tfrac32\end{pmatrix}\\\tD{v_{\pi_1}}&=\begin{pmatrix}\tfrac32\cdot\tA2+\tfrac12\cdot\tA1\\[2pt]\tfrac12\cdot\tA2+\tfrac32\cdot\tA1\end{pmatrix}=\tD{\begin{pmatrix}3{,}5\\2{,}5\end{pmatrix}}\\\tfrac34\cdot\tD{3{,}5}-\tfrac14\cdot\tD{2{,}5}&=\tA2\ \checkmark\end{aligned}$$
- **Số đếm:** 29 (đo; 2 ký hiệu nội dòng); trần 40. Trang chuyển từ cuối mạch 3 về đầu mạch 4, ngay trước listing (vòng 1, toàn bài D6). Ba việc lập, giải, kiểm hiện trên mặt trang; "phần dư" đặt tên ở đây để `L03-4-03` chỉ còn một tên mới.
- **Ghi chú diễn giả:** hệ có nghiệm duy nhất, nên ta giải nó một lần. Chuỗi Neumann cho cùng nghiệm bằng cách cộng vô hạn số hạng; ở đây ta giải một lần. Đây là ý tưởng của thuật toán ở mạch sau: thay vì cộng chuỗi hay lặp, dựng ma trận rồi giải một hệ tuyến tính. Ba dòng là một lần cập nhật tính tay với giá trị đầu là dữ liệu của mô hình: ma trận của hệ, định thức $\tfrac12$, nghịch đảo, rồi nhân với $r_{\pi_1}=(2;1)$. Dòng cuối kiểm hàng Mát của hệ: phần dư $v-r-\gamma Pv$ bằng 0. Với $n=2$ nghịch đảo tính tay được; với $n$ lớn, ta không lập nghịch đảo mà giải hệ bằng khử Gauss, mạch 4 nêu quy trình và chi phí (Ví dụ 03.6). (≈ 120 âm tiết)
- **Lý do:** bước 5 của NT-RL-14 cho thuật toán giải hệ (ý tưởng và một cập nhật tính tay, vòng rút gọn); ví dụ duy nhất của mạch, phần hai (NT23). **Mục tiêu:** 3. **Liên kết:** ← phản ví dụ; → câu hỏi; mạch 4 dùng ý tưởng này.
- **Quyết định:** sửa trang nghịch đảo của nhóm `L03R-06-…` (robot thay bằng $\pi_1$, công thức nghịch đảo $2\times2$ chuyển từ trang tiên quyết cũ tới đây). Nguồn: deck nguồn tr. 48.

#### `L03-4-02` Thuật toán: ĐÁNH-GIÁ-GIẢI-HỆ và LẬP-HỆ
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="giai-he"`, `data-vai="chinh"`, `class="listing"`.
- **Mặt trang:**
  - "**Đầu vào:** hàm động lực của MDP hữu hạn, chính sách, hệ số chiết khấu, dung sai."
  - "**Đầu ra:** hai hàm giá trị $\tD v$, $\tD q$."
  - `div.algo-listing-cols`, hai `pre.algo-listing` (→ là TAB; `span.algo-name` cho tên thủ tục):
    - cột trái (6 dòng):
      ```
      ĐÁNH-GIÁ-GIẢI-HỆ(p, π, γ, η)
      →(P, r) ← LẬP-HỆ(p, π, η)
      →v ← GIẢI-TUYẾN-TÍNH(P, r, γ)  // nghiệm duy nhất
      →KIỂM-PHẦN-DƯ(P, r, γ, v, η)
      →q ← TÍNH-Q(p, γ, v)          // q theo v
      →trả (v, q)
      ```
    - cột phải (9 dòng):
      ```
      LẬP-HỆ(p, π, η)
      →P ← 0 (n×n);  r ← 0 (n)
      →với mỗi i, mỗi a có π(a|sᵢ) > 0:
      →→với mỗi (s′, ρ) có p(s′, ρ | sᵢ, a) > 0:
      →→→w ← π(a|sᵢ) · p(s′, ρ | sᵢ, a)  // trung bình theo π
      →→→rᵢ ← rᵢ + w·ρ        // ρ: một giá trị phần thưởng
      →→→nếu s′ = sⱼ không kết thúc: Pᵢⱼ ← Pᵢⱼ + w
      →nếu một tổng hàng của P > 1 + η: báo lỗi  // tổng hàng ≤ 1
      →trả (P, r)
      ```
- **Số đếm:** 25 (đo; 2 ký hiệu nội dòng); chữ trong `<pre>` không tính; trần 40. Đầu vào viết bằng chữ (luật cố định ≤ 4 ký hiệu nội dòng); chú thích cuối dòng trong listing gắn mỗi bước với tính chất của nó (vòng 1, mạch 4).
- **Ghi chú diễn giả:** ba việc của mạch trước thành ba hàm con. Thủ tục chính gọi bốn hàm con theo đúng ba việc của mạch 3 cộng một việc mới. `LẬP-HỆ` là định nghĩa ma trận chuyển viết thành vòng lặp: mỗi bộ (hành động, trạng thái kế, phần thưởng) có xác suất dương góp trọng số $w$ vào phần thưởng kỳ vọng của hàng $i$ và, nếu trạng thái kế không kết thúc, vào ô $P_{ij}$. Trạng thái kết thúc không có cột, đúng như ở luôn nhanh. Tổng hàng vượt 1 là lỗi dữ liệu. Thuật toán 03.11 trong ghi chú có cùng tên và cùng dòng. (≈ 130 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (listing đủ bước; listing dài chia hai trang liên tiếp, NT-RL-14 cho phép). Lệch bản giao việc ("listing ≤ 8 dòng"): mỗi cột ≤ 8 dòng, toàn thuật toán 22 dòng chia hai trang (mục 7, lệch 7). **Mục tiêu:** 3. **Liên kết:** ← tiêu đề mạch, ý tưởng `L03-4-01`; → ba hàm con còn lại.
- **Quyết định:** sửa `L03R-06-07c` (tách hàm con, đổi tên thành `ĐÁNH-GIÁ-GIẢI-HỆ`, thêm dung sai và kiểm tổng hàng).

#### `L03-4-03` Thuật toán: GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ, TÍNH-Q
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="giai-he"`, `data-vai="chinh"`, `class="listing"`.
- **Mặt trang:**
  - câu nối: "Giải, kiểm nghiệm, rồi tính $\tD q$."
  - "Giải bằng **khử Gauss** (Gaussian elimination)."
  - `div.algo-listing-cols`:
    - cột trái (7 dòng):
      ```
      GIẢI-TUYẾN-TÍNH(P, r, γ)
      →A ← I − γP
      →giải Av = r bằng khử Gauss, không tính A⁻¹; trả v

      KIỂM-PHẦN-DƯ(P, r, γ, v, η)
      →e ← ‖v − r − γPv‖∞   // chuẩn cực đại
      →nếu e > η·max(1, ‖r‖∞): báo sai số làm tròn lớn
      ```
    - cột phải (5 dòng):
      ```
      TÍNH-Q(p, γ, v)
      →với mỗi cặp (s, a):
      →→q(s, a) ← Σ p(s′, ρ | s, a) · [ρ + γ·v(s′)]
      →→        // v(s′) = 0 khi s′ kết thúc
      →trả q
      ```
- **Số đếm:** 12 (đo; 1 ký hiệu nội dòng); trần 40. Một tên mới (khử Gauss); "phần dư" đã đặt tên ở `L03-4-01`.
- **Ghi chú diễn giả:** theo định lý nghiệm duy nhất, $A$ khả nghịch khi $\gamma<1$, nên dòng giải luôn cho đúng một nghiệm và nghiệm đó là $v_\pi$. Khử Gauss giải hệ trực tiếp; lập nghịch đảo rồi nhân tốn gấp khoảng ba lần. Phần dư đo xem nghiệm số có thỏa hệ tới sai số làm tròn; dung sai tương đối theo $\lVert r\rVert_\infty$. `TÍNH-Q` là hệ thức $q_\pi$ theo $v_\pi$: nó không nhận $\pi$, vì hành động đầu được ấn định và chính sách có mặt qua $v$. Thuật toán không có vòng lặp theo sai số nên không có điều kiện dừng nào khác. (≈ 140 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (phần hai của listing). **Mục tiêu:** 3. **Liên kết:** ← listing phần một; → chạy tay.
- **Quyết định:** sửa `L03R-06-07d` (tách `KIỂM-PHẦN-DƯ`, `TÍNH-Q`).

#### `L03-4-04` Chạy tay: luôn nhanh, LẬP-HỆ
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - câu nối: "Chạy trên luôn nhanh, $\tB\gamma=\tfrac12$, thứ tự $(\mathrm M;\mathrm N)$."
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment`; ô đổi `td.trace-cell-changed`:

    | $s$ | phản hồi dưới $\tC{\pi_{\mathrm{nh}}}$ | $\tA{r_i}$ | hàng $i$ của $P$ | tổng hàng |
    |---|---|---:|---|---:|
    | $\mathrm M$ | $(\mathrm M,2)$: $\tfrac12$; $(\mathrm N,2)$: $\tfrac12$ | $\tfrac12\cdot2+\tfrac12\cdot2=2$ | $(\tfrac12,\ \tfrac12)$ | $1$ |
    | $\mathrm N$ | $(\mathrm Q,-10)$: $1$ | $-10$ | $(0,\ 0)$ | $0$ |

  - "Hàng Nóng toàn 0: xe chắc chắn vào Quá nhiệt." (hiện dần)
- **Số đếm:** 25 (đo; 2 ký hiệu nội dòng); trần 40.
- **Ghi chú diễn giả:** dòng lặp của `LẬP-HỆ` duyệt từng trạng thái. Ở Mát, luôn nhanh chọn nhanh với xác suất 1; hai phản hồi, mỗi phản hồi trọng số $\tfrac12$, góp $\tfrac12\cdot2$ vào $r_{\mathrm M}$ và $\tfrac12$ vào mỗi ô của hàng Mát. Ở Nóng, phản hồi duy nhất là Quá nhiệt với thưởng $-10$; trạng thái kết thúc không có cột nên hàng Nóng của $P$ bằng 0, tổng hàng 0 bằng xác suất 1 kết thúc. Kiểm tổng hàng không báo lỗi (Ví dụ 03.7). (≈ 110 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (chạy tay ngay sau listing, hiện dần, một hàng mỗi trạng thái); ví dụ duy nhất của mạch, phần một (NT23). **Mục tiêu:** 3. **Liên kết:** ← listing; → giải hệ.
- **Quyết định:** thêm (deck cũ chạy thuật toán trên robot không có bảng vết).

#### `L03-4-05` Chạy tay: luôn nhanh, GIẢI-TUYẾN-TÍNH và KIỂM-PHẦN-DƯ
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment`; ô tên hàm con chỉ ghi ở hàng đầu của mỗi nhóm (`rowspan`):

    | hàm | phép tính | kết quả |
    |---|---|---|
    | `GIẢI-TUYẾN-TÍNH` | $A=I-\tB{\tfrac12}P$ | $\begin{pmatrix}\tfrac34&-\tfrac14\\0&1\end{pmatrix}$ |
    |  | hàng Nóng: $\tD v(\mathrm N)=\tA{-10}$ | $\tD v(\mathrm N)=-10$ |
    |  | hàng Mát, thế $\tD v(\mathrm N)$ | $\tfrac34\tD v(\mathrm M)-\tfrac14(-10)=\tA2$ |
    |  | chuyển vế: $\tA2-\tfrac52$ | $\tfrac34\tD v(\mathrm M)=-\tfrac12$ |
    |  | chia cho $\tfrac34$ | $\tD v(\mathrm M)=-\tfrac23$ |
    | `KIỂM-PHẦN-DƯ` | hàng Mát: $-\tfrac23-\tA2-\tB{\tfrac12}\bigl(\tfrac12(-\tfrac23)+\tfrac12(-10)\bigr)$ | $0$ |
    |  | hàng Nóng: $-10-(\tA{-10})-0$ | $0$ |

  - "**Diễn giải:** $\tD v=(-\tfrac23;-10)$, đúng phép liệt kê của Bài 02." (hiện dần)
- **Số đếm:** 30 (đo; 1 ký hiệu nội dòng); trần 40. Câu nối bỏ: tiêu đề nêu hai hàm con. Hàng "thế $v(\mathrm N)$" thêm bước thế trước khi chuyển vế (NT23, L14); bảng 7 hàng, mỗi hàng một phép tính (TB31).
- **Ghi chú diễn giả:** định thức của $A$ là $\tfrac34$, khác 0, như định lý nghiệm duy nhất báo trước. Hàng Nóng của $A$ là $(0,1)$ nên cho ngay $v(\mathrm N)=-10$. Thế vào hàng Mát: $\tfrac34v(\mathrm M)-\tfrac14\cdot(-10)=2$, nên $\tfrac34v(\mathrm M)=-\tfrac12$ và $v(\mathrm M)=-\tfrac23$. Phần dư hàng Mát: tổng trong ngoặc là $\tfrac12(-\tfrac23)+\tfrac12(-10)=-\tfrac{16}3$, nên $-\tfrac23-2+\tfrac83=0$. Bài 02 có cùng giá trị bằng cách liệt kê số bước ở lại Mát (Ví dụ 02.10). (≈ 140 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (một phép tính mỗi dòng, TB31); ví dụ duy nhất của mạch, phần hai. **Mục tiêu:** 3. **Liên kết:** ← `LẬP-HỆ`; → `TÍNH-Q`.
- **Quyết định:** thêm.

#### `L03-4-06` Chạy tay: luôn nhanh, TÍNH-Q
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - câu nối: "Từ $\tD v=(-\tfrac23;-10)$, tính bốn $\tD q$."
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment`; hai ô $\tD q$ của cặp "chậm" là `td.trace-cell-changed`:

    | cặp | phép tính | $\tD q$ | $\tD v(s)$ | $\tD q-\tD v$ |
    |---|---|---:|---:|---:|
    | $(\mathrm M,\mathrm{ch})$ | $\tA1+\tB{\tfrac12}\cdot\bigl(-\tfrac23\bigr)$ | $\tfrac23$ | $-\tfrac23$ | $\tfrac43$ |
    | $(\mathrm M,\mathrm{nh})$ | $\tA2+\tB{\tfrac12}\bigl(\tfrac12(-\tfrac23)+\tfrac12(-10)\bigr)$ | $-\tfrac23$ | $-\tfrac23$ | $0$ |
    | $(\mathrm N,\mathrm{ch})$ | $\tA1+\tB{\tfrac12}\bigl(\tfrac12(-\tfrac23)+\tfrac12(-10)\bigr)$ | $-\tfrac53$ | $-10$ | $\tfrac{25}3$ |
    | $(\mathrm N,\mathrm{nh})$ | $\tA{-10}+\tB{\tfrac12}\cdot0$ | $-10$ | $-10$ | $0$ |

  - "**Diễn giải:** cặp luôn nhanh chọn có $\tD q=\tD v$; lái chậm một bước rồi luôn nhanh được nhiều hơn." (hiện dần)
- **Số đếm:** 26 (đo; 3 ký hiệu nội dòng); trần 40. Hai ô tô màu có $q>v$: ghi chú diễn giả nói bằng chữ (NT25).
- **Ghi chú diễn giả:** mỗi dòng là hệ thức $q_\pi$ theo $v_\pi$: phần thưởng một bước cộng $\tfrac12$ lần giá trị kỳ vọng của trạng thái kế. Chậm ở Mát về Mát; chậm ở Nóng về Mát hay ở Nóng, tổng trong ngoặc $-\tfrac13-5=-\tfrac{16}3$; nhanh ở Nóng vào Quá nhiệt, giá trị 0. Hai cặp do luôn nhanh chọn có $q=v$, đúng hệ thức $v_\pi$ theo $q_\pi$ cho chính sách tất định. Hai cặp chậm vượt $v$ một khoảng $\tfrac43$ ở Mát và $\tfrac{25}3$ ở Nóng: đổi hành động đầu thì được nhiều hơn, ở cả hai trạng thái. (≈ 150 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (hàm con thứ tư); ví dụ duy nhất của mạch, phần ba; dữ kiện mở mạch 5. **Mục tiêu:** 3, 4. **Liên kết:** ← giải hệ; → cài đặt.
- **Quyết định:** thêm.

#### `L03-4-07` Cài đặt: ĐÁNH-GIÁ-GIẢI-HỆ với numpy
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - `ul`:
    - "Thứ tự trạng thái cố định, trạng thái kết thúc không có cột."
    - "Gọi `np.linalg.solve`, không lập nghịch đảo."
    - "Kiểm tổng hàng và phần dư."
  - "Chọn đều: $\tD v\approx(1{,}41;\,-4{,}94)$, điền ô "?"." (hiện dần)
- **Số đếm:** 30 (đo; 1 ký hiệu nội dòng); trần 40. Câu nối bỏ: tiêu đề nêu `numpy`.
- **Ghi chú diễn giả:** bốn hàm trong ghi chú bài giảng: `lap_he`, `giai_tuyen_tinh`, `kiem_phan_du`, `tinh_q`. Hàm động lực là một từ điển, khóa là cặp (trạng thái, hành động), giá trị là danh sách bộ (xác suất, trạng thái kế, phần thưởng); trạng thái kết thúc không nằm trong danh sách trạng thái nên không có cột và có giá trị 0. `np.linalg.solve` dùng khử Gauss; `np.linalg.inv(A) @ r` cho cùng $v$ nhưng tốn khoảng $2n^3$ phép tính, gấp ba lần. Với chính sách chọn đều, bốn hàm cho $v=(\tfrac{24}{17};-\tfrac{84}{17})$, hai ô còn trống của bảng mở bài; với luôn nhanh, cho đúng các số vừa tính tay. (≈ 150 âm tiết)
- **Lý do:** bước 7 của NT-RL-14 (điểm lưu ý, không đoạn mã; luật cố định "Cài đặt" cho bài khái niệm). Dòng chọn đều đóng ô "?" của `L03-1-05` (TB3). **Mục tiêu:** 3. **Liên kết:** ← chạy tay; → đánh giá.
- **Quyết định:** thêm (deck cũ không có trang cài đặt).

#### `L03-4-08` Hội tụ: phép giải trực tiếp
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - bảng (không hàng tiêu đề; ô ≤ 6 chữ):

    |  |  |
    |---|---|
    | Dừng | sau hữu hạn phép tính |
    | Thời gian | khoảng $\tfrac23n^3$ phép tính |
    | Bộ nhớ | $n^2$ số |
    | Sai số | chỉ làm tròn, nếu đúng $p$ |
    | Mỗi lần | một chính sách |

  - "**Bảo đảm:** dưới giả thiết chung, nghiệm là $\tD{v_\pi}$ trừ sai số làm tròn." (hiện dần)
- **Số đếm:** 40 (đo; 1 ký hiệu nội dòng); trần lint 40 (NT-RL-15(b) cho 50, nhưng lint chỉ cho 40). Câu nối bỏ: hàng "Dừng" đã nói thuật toán không lặp.
- **Ghi chú diễn giả:** bảo đảm đến từ định lý nghiệm duy nhất: $I-\gamma P_\pi$ khả nghịch nên dòng giải cho đúng $v_\pi$; sai số chỉ do số thực máy tính. Chi phí: `LẬP-HỆ` tỉ lệ với số bộ chuyển có xác suất dương, phần dư tốn $n^2$ phép nhân, khử Gauss trên ma trận đầy tốn khoảng $\tfrac23n^3$: $n=324$ ô của CartPole rời rạc hóa cho khoảng $2{,}3\cdot10^7$. Cần biết $p$; khi chỉ có mẫu chuyển phải ước lượng $\hat p$ trước, và nghiệm là giá trị trên MDP ước lượng. So sánh $k$ chính sách cần giải $k$ hệ (Nhận xét 03.12). Với $n=1000$: $\tfrac23\cdot10^9\approx6{,}7\cdot10^8$ phép tính, $10^6$ ô nhớ; với $n=10^6$: cỡ $10^{18}$ phép tính, $10^{12}$ ô nhớ. Hàng "Sai số": nếu $p$ đúng, nghiệm không chệch và không có phương sai vì không lấy mẫu; chỉ còn sai số làm tròn. (≈ 200 âm tiết)
- **Lý do:** bước 8 của NT-RL-14 ("Hội tụ: phép giải trực tiếp", chốt rủi ro 18; "Bảo đảm:" NT19). Hàng "Mỗi lần" là giới hạn mở mạch 5. **Mục tiêu:** 3. **Liên kết:** ← cài đặt; → câu hỏi chi phí.
- **Quyết định:** sửa trang chi phí $O(N^3)$ của nhóm `L03R-06-…`. Nguồn: deck nguồn tr. 48.

#### `L03-4-09` Câu hỏi: chi phí với một nghìn trạng thái
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Chọn đều: `LẬP-HỆ` cho hàng Nóng và thưởng kỳ vọng nào?"
  - "**Lời giải:** trọng số $\tfrac14$ về Mát, $\tfrac14$ ở Nóng, $\tfrac12$ vào Quá nhiệt:" (hiện dần)
  - hiển thị (hiện dần): $$(\tfrac14;\,\tfrac14),\qquad \tA{r_{\mathrm N}}=\tfrac14\cdot\tA1+\tfrac14\cdot\tA1+\tfrac12\cdot(\tA{-10})=\tA{-4{,}5}$$
  - "Tổng hàng $\tfrac12$: phần thiếu là xác suất kết thúc." (hiện dần)
- **Số đếm:** 37 (đo; 4 ký hiệu nội dòng); trần 40. Câu hỏi về `LẬP-HỆ` trên chọn đều, hàng Nóng (vòng 1, mạch 4); số $n=1000$ chuyển xuống ghi chú diễn giả của `L03-4-08`.
- **Ghi chú diễn giả:** chọn đều ở Nóng: chậm với xác suất $\tfrac12$, về Mát hay ở lại Nóng, mỗi nhánh $\tfrac12$, nên trọng số $w=\tfrac14$, $\tfrac14$, thưởng 1; nhanh với xác suất $\tfrac12$, vào Quá nhiệt, thưởng $-10$, không có cột. Hàng Nóng của ma trận là $(\tfrac14;\tfrac14)$, tổng $\tfrac12$, đúng bằng 1 trừ xác suất kết thúc; $r_{\mathrm N}=-4{,}5$. Lỗi thường gặp là chia lại xác suất để hàng Nóng có tổng 1. Hàng Mát, như ở trang định nghĩa: $(\tfrac34;\tfrac14)$, thưởng $1{,}5$. Giải hệ cho $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$, hai ô "?" của bảng mở đầu; đường tính đầy đủ ở Bài tập 03.3 của ghi chú. (≈ 140 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch (sau "Hội tụ: …", dàn ý); kết quả cụ thể (NT33). **Mục tiêu:** 3. **Liên kết:** ← đánh giá; → bài tập.
- **Quyết định:** thêm.

#### `L03-4-10` Bài tập: phương trình Bellman trên lưới 5×5
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - hình: `gridworld-5x5-deck.svg` (hai ô: (a) động lực, (b) $v_\pi$ với $\gamma=0{,}9$; rộng ≥ 900 px)
  - "Bài tập 03.11 (Sutton và Barto, Bài tập 3.14)."
  - "Chọn đều bốn hướng, $\tB\gamma=0{,}9$; động lực và phần thưởng ở hình trái."
  - "Viết phương trình Bellman tại ô giữa; kiểm giá trị $0{,}7$ từ bốn ô kề (hình phải)."
  - "**Gợi ý:** trong `LẬP-HỆ`, hàng của ô giữa có bốn số $\tfrac14$." (hiện dần)
  - câu nối ra: "Mỗi lần giải chỉ cho một chính sách."
- **Số đếm:** 59 (đo; 3 ký hiệu nội dòng); trần 60 (trang "Bài tập: …" không có lời giải).
- **Ghi chú diễn giả (NT-RL-10):** dữ kiện theo Sutton và Barto, Ví dụ 3.5: hành động đưa ra ngoài lưới giữ nguyên ô, thưởng $-1$; từ A mọi hành động sang A′ thưởng $+10$; từ B sang B′ thưởng $+5$; mọi chuyển khác thưởng 0. Gợi ý: ô giữa không chạm biên và không phải A, B, nên mọi phần thưởng bằng 0 và phương trình chỉ còn trung bình của bốn giá trị kề nhân $\gamma$. Lời giải ở Bài tập 03.11 trong tệp bài tập; với $n=25$, `ĐÁNH-GIÁ-GIẢI-HỆ` cho toàn bộ hình phải. (≈ 130 âm tiết)
- **Lý do:** "Bài tập: …" cuối mạch thuật toán (NT-RL-14 bước 10, luật cố định; tin của điều phối viên: 03.11 cuối mạch 4); câu nối ra của mạch. **Mục tiêu:** 3. **Liên kết:** ← câu hỏi; → mạch 5.
- **Quyết định:** sửa `L03R-06-07e` (lưới $5\times5$ từ trang ví dụ thành trang bài tập, hình `gridworld-5x5-deck.svg`).

**Thời lượng mạch 4:** tiêu đề 0,5; ý tưởng, giải một lần 2; listing 2,5 + 2; `LẬP-HỆ` 1,5; giải và phần dư 2,5; `TÍNH-Q` 2; cài đặt 2; hội tụ 2; câu hỏi 1,5; bài tập 1,5 → 20 phút.

### Mạch 5. Thứ tự giữa các chính sách và giá trị tối ưu

`#/5`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 7 trang, 11 phút. Ghi chú `## 5.`. Mở vòng cải tiến (bước 9 của NT-RL-14).

**Dòng dẫn (cho người viết, không lên trang):** mạch so sánh các chính sách theo từng trạng thái, cho thấy đó là thứ tự bộ phận, và định nghĩa giá trị tối ưu, chính sách tối ưu.

**Câu chuyện.** Giải hệ cho bốn chính sách tất định ở $\gamma=\tfrac12$ cho thấy $\pi_1$ lớn nhất ở cả hai trạng thái. Với $\gamma=0$, giá trị là phần thưởng một bước: luôn nhanh hơn luôn chậm ở Mát nhưng kém ở Nóng, nên hai chính sách không so sánh được, còn $\pi_1$ vẫn trội cả hai. So sánh ở mọi trạng thái cùng lúc là một thứ tự bộ phận. Giá trị tối ưu lấy cận trên trên mọi chính sách, riêng ở từng trạng thái; chính sách tối ưu phải đạt cận trên đó ở mọi trạng thái cùng lúc, và vô số chính sách ngẫu nhiên không liệt kê được.

**Thứ tự trên deck:** `L03-5-00` → `L03-5-01` → … → `L03-5-06`.

**Chu trình TB27:** bài toán (`L03-5-01`) → trực quan (`L03-5-02`, hình hai nhóm cột) → định nghĩa (`L03-5-03`, `L03-5-04`, `L03-5-05`) → kết quả (dòng "Lưu ý:" `L03-5-05`, từ Nhận xét 03.15) → ví dụ (`L03-5-02`; dòng $\gamma=0$ ở `L03-5-04`) → kiểm tra (`L03-5-06`). Từ ví dụ sang công thức: so từng cột của hình thành bất đẳng thức theo từng thành phần; cột cao nhất ở mỗi nhóm thành $\sup$ riêng ở mỗi trạng thái.

#### `L03-5-00` Thứ tự giữa các chính sách và giá trị tối ưu (điểm vào mạch 5)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-5"`.
- **Mặt trang:** `span.strand-number` "5."; h2 "Thứ tự giữa các chính sách và giá trị tối ưu"; `p.strand-keys` "so sánh hai chính sách · thứ tự bộ phận · $v_*$ · $q_*$ · chính sách tối ưu".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: một chính sách tốt hơn chính sách khác khi giá trị của nó lớn hơn hoặc bằng ở mọi trạng thái. Thừa hưởng: thuật toán giải hệ, và giá trị hành động lớn hơn giá trị trạng thái ở luôn nhanh. Việc của mạch: định nghĩa thứ tự, giá trị tối ưu, chính sách tối ưu. Đầu ra: $v_*$, $q_*$ và câu hỏi một chính sách có đạt $v_*$ ở mọi trạng thái hay không. (≈ 90 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← bài tập `L03-4-10`; → bảng bốn chính sách.
- **Quyết định:** thêm (deck cũ không có phần tối ưu).

#### `L03-5-01` Bài toán: chính sách nào tốt nhất
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - câu nối: "Kết quả giải hệ cho bốn chính sách:"
  - bảng ($\gamma=\tfrac12$, kết quả của `ĐÁNH-GIÁ-GIẢI-HỆ`; số lớn nhất mỗi cột giá trị in đậm):

    |  | Ở Mát | Ở Nóng | $\tD v(\mathrm M)$ | $\tD v(\mathrm N)$ |
    |---|---|---|---:|---:|
    | $\tC{\pi_1}$ | nhanh | chậm | $\mathbf{3{,}5}$ | $\mathbf{2{,}5}$ |
    | $\tC{\pi_{\mathrm{ch}}}$ | chậm | chậm | $2$ | $2$ |
    | $\tC{\pi_2}$ | chậm | nhanh | $2$ | $-10$ |
    | $\tC{\pi_{\mathrm{nh}}}$ | nhanh | nhanh | $-\tfrac23$ | $-10$ |

  - "$\tC{\pi_1}$ lớn nhất ở cả hai trạng thái." (hiện dần)
- **Số đếm:** 28 (đo; 1 ký hiệu nội dòng); trần 40. Câu nối bỏ: tiêu đề nêu bài toán. Nhãn "(luôn nhanh)" bỏ: hai cột hành động đã nói chính sách chọn gì. $\gamma=\tfrac12$ ghi ở chú thích bảng.
- **Ghi chú diễn giả:** đã đánh giá được từng chính sách; nay cần so sánh chúng. Xe đua có $2^2=4$ chính sách tất định. Ba dòng lấy từ các phép giải đã làm: $\pi_1$ bằng nghịch đảo, luôn chậm vì mỗi bước thưởng 1, luôn nhanh bằng thuật toán. Dòng của $\pi_2$: ở Nóng lái nhanh vào Quá nhiệt ngay, $v(\mathrm N)=-10$; ở Mát lái chậm, thưởng 1 và ở lại Mát. Ở Mát, hai chính sách lái nhanh đứng đầu và cuối bảng: hành động tốt ở một trạng thái phụ thuộc hành động ở trạng thái kia (Ví dụ 03.8). Bài toán điều khiển của Nhận xét 02.17: chọn chính sách tốt nhất khi giá trị là một vector. (≈ 140 âm tiết)
- **Lý do:** bài toán của TB27; bảng là kết quả thuật toán, chỉ $\pi_2$ có dòng tính (dàn ý). **Mục tiêu:** 4. **Liên kết:** ← tiêu đề mạch; → ví dụ $\gamma=0$.
- **Quyết định:** thêm.

#### `L03-5-02` Ví dụ: hai chính sách không so sánh được, $\gamma=0$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Mọi cặp trên so sánh được; thử $\tB\gamma=0$."
  - hiển thị (`aligned`, hiện dần từng dòng): $$\begin{aligned}\tD{v_{\pi_{\mathrm{ch}}}}&=\bigl(\tA{r(\mathrm M,\mathrm{ch})};\,\tA{r(\mathrm N,\mathrm{ch})}\bigr)=(1;\,1)\\\tD{v_{\pi_{\mathrm{nh}}}}&=\bigl(\tA{r(\mathrm M,\mathrm{nh})};\,\tA{r(\mathrm N,\mathrm{nh})}\bigr)=(2;\,-10)\\\tD{v_{\pi_1}}&=\bigl(\tA{r(\mathrm M,\mathrm{nh})};\,\tA{r(\mathrm N,\mathrm{ch})}\bigr)=(2;\,1)\end{aligned}$$
  - hình: `gamma0-values.svg` (rộng ≥ 900 px; hiện sau dòng tính): hai nhóm Mát, Nóng, mỗi nhóm ba cột luôn chậm, luôn nhanh, $\pi_1$, số ghi trên đầu cột; cột $-10$ cắt bằng dấu gãy trục; cột phân biệt bằng mẫu tô kèm nhãn; một fragment vẽ mũi tên "hơn" giữa luôn nhanh và luôn chậm ở mỗi nhóm, hai mũi tên ngược chiều
  - "$\tC{\pi_{\mathrm{nh}}}$ lớn hơn $\tC{\pi_{\mathrm{ch}}}$ ở Mát, nhỏ hơn ở Nóng." (hiện dần)
- **Số đếm:** 18 (đo; 3 ký hiệu nội dòng); trần 30 (có hình); nhãn hình đều ≤ 5 âm tiết.
- **Ghi chú diễn giả:** với $\gamma=0$, lợi tức chỉ còn phần thưởng đầu, nên giá trị của chính sách tất định là phần thưởng kỳ vọng của hành động nó chọn. Đọc hình: hai nhóm cột theo trạng thái; ở Mát cột luôn nhanh cao hơn cột luôn chậm, ở Nóng thứ tự đảo lại. Cột $\pi_1$ cao bằng cột cao nhất ở cả hai nhóm. Trong sáu cặp chính sách tất định, chỉ cặp luôn chậm và luôn nhanh có mỗi bên hơn ở một trạng thái; $\pi_2$ cho $(1;-10)$ (Ví dụ 03.9). (≈ 120 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch (NT23; chốt rủi ro 7: phản ví dụ dựng trên ví dụ chung); trực quan của TB27 bằng hình (NT30). **Mục tiêu:** 4. **Liên kết:** ← bảng bốn chính sách; → định nghĩa thứ tự.
- **Quyết định:** thêm.

#### `L03-5-03` Định nghĩa: thứ tự giữa các chính sách
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** $\tC\pi\ge\tC{\pi'}$ (**tốt hơn hoặc bằng**) nếu $\tD{v_\pi}(s)\ge\tD{v_{\pi'}}(s)$ ở mọi trạng thái."
  - "Trên vector giá trị, $\ge$ là **thứ tự bộ phận** (partial order)." (hiện dần)
  - "Luôn nhanh và luôn chậm ở $\tB\gamma=0$ không so sánh được." (hiện dần)
- **Số đếm:** 36 (đo; 4 ký hiệu nội dòng); trần 40. "Thứ tự bộ phận" chỉ gọi cho vector giá trị (cổng M6); cặp không so sánh được gọi tên ở dòng riêng (vòng 1, mạch 5).
- **Ghi chú diễn giả:** so sánh ở mọi trạng thái cùng lúc. Trên các vector giá trị, so theo từng thành phần là quan hệ phản xạ, phản đối xứng, bắc cầu, và có cặp không so sánh được, như luôn chậm và luôn nhanh ở trang trước. Trên các chính sách, quan hệ chỉ phản xạ và bắc cầu: hai chính sách khác nhau có thể cùng giá trị, nên không gọi nó là thứ tự bộ phận. So bằng giá trị ở một trạng thái xuất phát, hay bằng tổng hai giá trị, cho một thứ tự toàn phần nhưng phụ thuộc trạng thái hay trọng số được chọn: ở $\gamma=0$, luôn nhanh lớn hơn nếu chỉ xét Mát, luôn chậm lớn hơn nếu xét tổng. Ở $\gamma=\tfrac12$, bốn chính sách xếp thành một chuỗi $\pi_1\ge\pi_{\mathrm{ch}}\ge\pi_2\ge\pi_{\mathrm{nh}}$ (Định nghĩa 03.13; Sutton và Barto §3.6). (≈ 150 âm tiết)
- **Lý do:** định nghĩa của TB27 (một phần tử mới); phản ví dụ ngay cạnh định nghĩa. **Mục tiêu:** 4. **Liên kết:** ← ví dụ $\gamma=0$; → giá trị tối ưu.
- **Quyết định:** thêm.

#### `L03-5-04` Định nghĩa: hàm giá trị tối ưu (optimal value function)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Với $\Pi$ là mọi chính sách trên trạng thái, kể cả ngẫu nhiên:"
  - hiển thị (công thức trung tâm của mạch): $$\tD{v_*}(s)=\underbrace{\sup_{\tC\pi\in\Pi}}_{(1)}\tD{v_\pi}(s),\qquad\underbrace{\tD{q_*}(s,a)}_{(2)}=\sup_{\tC\pi\in\Pi}\tD{q_\pi}(s,a)$$
  - chú giải: "(1) cận trên, lấy riêng ở từng trạng thái · (2) hành động đầu ấn định"
  - "**Trực quan.** $\tB\gamma=0$:" (hiện dần)
  - hiển thị (hiện dần): $$\tD{v_\pi}(s)=\sum_a\tC{\pi(a\mid s)}\,\tA{r(s,a)}\le\max_a\tA{r(s,a)}$$
  - "nên ở xe đua $\tD{v_*}=(2;\,1)$." (hiện dần)
- **Số đếm:** 38 (đo; 3 ký hiệu nội dòng); trần 40. Dòng thay số $\gamma=0$ thành bất đẳng thức hiển thị, có đường tính cho $(2;1)$ và phủ cả chính sách ngẫu nhiên (vòng 1, mạch 5); nhãn (2) cho $q_*$.
- **Ghi chú diễn giả:** cận trên lấy trên mọi chính sách, riêng ở từng trạng thái. Cận trên đúng hữu hạn vì mọi giá trị bị chặn bởi $R_{\max}/(1-\gamma)$ (Nhận xét 02.16); $v_*=0$ ở trạng thái kết thúc. Lớp chính sách là chính sách trên trạng thái của Bài 02, kể cả ngẫu nhiên; chính sách phụ thuộc lịch sử không cho giá trị lớn hơn, ghi chú nêu ở phần đọc thêm. Dòng $\gamma=0$: không chính sách nào nhận hơn $\max_ar(s,a)$ ở bước đầu, $\pi_1$ chọn đúng hành động đạt cực đại đó ở mỗi trạng thái (Định nghĩa 03.14; Bài tập 03.4). (≈ 130 âm tiết)
- **Lý do:** công thức trung tâm của mạch (NT31: nhãn, chú giải, dòng "Trực quan." kiêm dòng thay số). **Mục tiêu:** 4. **Liên kết:** ← thứ tự; → chính sách tối ưu.
- **Quyết định:** thêm. Nguồn: `lecture04-solving-MDP.pdf` tr. 4 (định nghĩa $v_*$, $q_*$).

#### `L03-5-05` Định nghĩa: chính sách tối ưu (optimal policy)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** $\tC{\pi_*}$ là **chính sách tối ưu** nếu $\tD{v_{\pi_*}}=\tD{v_*}$ ở mọi trạng thái."
  - "Với $\tB\gamma=0$, $\tC{\pi_1}$ tối ưu." (hiện dần)
  - "**Lưu ý:** cực đại ở hai trạng thái có thể đạt bởi hai chính sách khác nhau." (hiện dần)
- **Số đếm:** 36 (đo; 4 ký hiệu nội dòng); trần 40. Câu nối bỏ (tiêu đề đủ; ý "cần một chính sách đạt $v_*$" ở ghi chú diễn giả).
- **Ghi chú diễn giả:** có $v_*$, cần một chính sách đạt nó. Chính sách tối ưu là chính sách tốt hơn hoặc bằng mọi chính sách trong $\Pi$. Định nghĩa không nói chính sách đó tồn tại: $v_*$ lấy $\sup$ riêng ở từng trạng thái, cận trên có thể không đạt, và nếu đạt ở mỗi trạng thái thì có thể bởi những chính sách khác nhau. Liệt kê và giải hệ cho từng chính sách như bảng đầu mạch không dùng được, vì $\Pi$ chứa vô số chính sách ngẫu nhiên; với $\lvert\mathcal A\rvert$ hành động và $n$ trạng thái, riêng chính sách tất định đã có $\lvert\mathcal A\rvert^n$ (Nhận xét 03.15). (≈ 140 âm tiết)
- **Lý do:** định nghĩa thứ ba của mạch; dòng "Lưu ý:" là Nhận xét 03.15, giới hạn mở mạch 6. Lệch dàn ý: dàn ý đặt Nhận xét trên trang riêng (trang 6) và định nghĩa chính sách tối ưu trong trang định nghĩa $v_*$; storyboard tách định nghĩa chính sách tối ưu ra trang này và gộp Nhận xét vào dòng "Lưu ý:" để trang $v_*$ dưới trần (mục 7, lệch 8). **Mục tiêu:** 4. **Liên kết:** ← giá trị tối ưu; → câu hỏi.
- **Quyết định:** thêm.

#### `L03-5-06` Câu hỏi: so sánh hai chính sách
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Điều nào đúng?"
  - hiển thị: $$\tD{v_\pi}=(3;\,0),\qquad\tD{v_{\pi'}}=(2;\,2)$$
  - `ol type="A"`: "$\tC\pi$, vì lớn hơn ở trạng thái đầu" · "$\tC{\pi'}$, vì tổng lớn hơn" · "không so sánh được; $\tD{v_*}\ge(3;2)$"
  - "**Lời giải:** (C)." (hiện dần)
  - câu nối ra: "Vô số chính sách, không liệt kê hết." (hiện dần)
- **Số đếm:** 35 (đo; 3 ký hiệu nội dòng); trần 40. Dữ kiện lên công thức hiển thị (luật cố định ≤ 4 ký hiệu nội dòng); câu nối ra trên mặt trang (vòng 1).
- **Ghi chú diễn giả:** $3>2$ ở trạng thái thứ nhất nhưng $0<2$ ở trạng thái thứ hai, nên hai chính sách không so sánh được. (A) so ở trạng thái xuất phát, (B) so bằng tổng: cả hai cho thứ tự toàn phần nhưng phụ thuộc lựa chọn, như ở luôn chậm và luôn nhanh. Theo định nghĩa, $v_*\ge v_\pi$ và $v_*\ge v_{\pi'}$ ở từng trạng thái, nên $v_*\ge(3;2)$; chưa biết có chính sách nào đạt $(3;2)$ hay không. Câu nối ra: cần một phương trình nhận ra chính sách tối ưu mà không liệt kê. (≈ 130 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch (NT33; hiểu nhầm có nguồn: câu tự kiểm tra 1 và đoạn sau Định nghĩa 03.13 của ghi chú). Lệch dàn ý: câu của dàn ý dùng đúng hai chính sách mà nhãn của hình `gamma0-values.svg` đã kết luận "không so sánh được"; câu mới dùng số mới và kiểm thêm $\sup$ riêng ở từng trạng thái (mục 7, lệch 6). **Mục tiêu:** 4. **Liên kết:** ← chính sách tối ưu; → mạch 6.
- **Quyết định:** thêm.

**Thời lượng mạch 5:** tiêu đề 0,5; bài toán 2; ví dụ 2; thứ tự 1,5; giá trị tối ưu 2; chính sách tối ưu 1,5; câu hỏi 1,5 → 11 phút.

### Mạch 6. Phương trình Bellman tối ưu

`#/6`, `data-mach="cai-tien"`, `data-bai-toan="1"`, 14 trang, 28 phút. Ghi chú `## 6.`. Cải tiến (bước 9 của NT-RL-14), không có listing; kết bằng "Câu hỏi:", "Bài tập: …" và bài tổng hợp có lời giải (bước 10; TB32: mạch nội dung cuối).

**Dòng dẫn (cho người viết, không lên trang):** mạch thay trung bình theo chính sách bằng cực đại theo hành động, chứng minh một nghiệm của phương trình tối ưu chứng nhận chính sách tham lam là tối ưu, áp vào xe đua, nêu giới hạn của phép giải trực tiếp, và kết bằng bài tổng hợp có lời giải.

**Câu chuyện.** Chính sách ngẫu nhiên của xe đua lấp kín một hình vuông; phép liệt kê chỉ chạm bốn góc. Nếu từ bước sau tác tử đã hành động tối ưu, bước đầu chỉ cần chọn hành động cho số lớn nhất: tầng hành động của phương trình Bellman đổi từ trung bình sang cực đại, tầng phản hồi giữ nguyên. Nếu một vector thỏa phương trình đó, chính sách tham lam theo nó có đúng giá trị ấy, và mọi chính sách khác không vượt, nhờ nghịch đảo không âm của chuỗi Neumann; vậy vector là $v_*$. Trên xe đua, $(3{,}5;2{,}5)$ thỏa phương trình, nên $\pi_1$ tối ưu trên cả hình vuông; khi trừ chi phí 13 mỗi bước, chính sách tối ưu đổi thành luôn nhanh. Phương trình có cực đại không còn là hệ tuyến tính, và số chính sách tất định tăng theo lũy thừa. Bài tổng hợp trên một MDP khác xe đua luyện cả hai phương trình: giải hệ cho hai chính sách, rồi kiểm phương trình tối ưu tại gốc; chính sách tối ưu đổi theo $\gamma$.

**Thứ tự trên deck:** `L03-6-00` → `L03-6-01` → … → `L03-6-13`.

**Chu trình TB27 (thứ tự vòng 1):** bài toán (`L03-6-01`) → trực giác (`L03-6-02`, hai sơ đồ cập nhật) → ví dụ có số (`L03-6-03`: bốn số trong cực đại tại $v_{\pi_1}$, hành động đạt cực đại là $\pi_1$) → định nghĩa (`L03-6-04`) → kết quả (`L03-6-05`, `L03-6-06`, `L03-6-07`) → vận dụng (`L03-6-08`) → kiểm tra (`L03-6-06`, `L03-6-10`, `L03-6-11`; bài tổng hợp `L03-6-12`, `L03-6-13`). Từ ví dụ sang công thức: bốn ô của bảng ở `L03-6-03` là bốn giá trị của biểu thức trong $\max_a$; cực đại ở mỗi hàng là vế trái.

#### `L03-6-00` Phương trình Bellman tối ưu (điểm vào mạch 6)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-6"`.
- **Mặt trang:** `span.strand-number` "6."; h2 "Phương trình Bellman tối ưu"; `p.strand-keys` "cực đại thay trung bình · chính sách tham lam · chứng nhận tối ưu · $q_*$ · giới hạn của giải trực tiếp".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: giá trị tối ưu thỏa phương trình Bellman với cực đại theo hành động thay cho trung bình theo chính sách, và một nghiệm của phương trình đó chứng nhận chính sách tối ưu. Thừa hưởng: định nghĩa $v_*$, thứ tự bộ phận, nghiệm duy nhất và chuỗi Neumann. Đầu ra: $\pi_1$ tối ưu trên mọi chính sách của xe đua, và giới hạn của phép giải trực tiếp. (≈ 95 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← câu hỏi `L03-5-06`; → hình vuông chính sách.
- **Quyết định:** thêm (deck cũ không có phần tối ưu).

#### `L03-6-01` Bài toán: so $\pi_1$ với mọi chính sách ngẫu nhiên
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - câu nối: "Cần so $\tC{\pi_1}$ với vô số chính sách."
  - hình: `policy-square.svg` (rộng ≥ 900 px)
  - "Mỗi điểm là một chính sách, còn liệt kê chỉ chạm bốn góc." (hiện dần)
- **Số đếm:** 21 (đo; 1 ký hiệu nội dòng); trần 30 (có hình); nhãn hình ≤ 5 âm tiết.
- **Ghi chú diễn giả:** cần chứng nhận $\pi_1$ trên cả miền mà không giải vô số hệ. Một chính sách ngẫu nhiên của xe đua được xác định bởi hai số: xác suất lái nhanh ở Mát và xác suất lái nhanh ở Nóng, nên tập chính sách là hình vuông đơn vị, một miền liên tục. Bốn góc là bốn chính sách tất định đã so ở mạch 5, tâm là chọn đều với $v\approx(1{,}41;-4{,}94)$. Mạch 5 chỉ cho biết $\pi_1$ trội bốn góc; chưa loại được một điểm trong hình vuông vượt $\pi_1$ ở một trạng thái. (≈ 110 âm tiết)
- **Lý do:** bài toán của cải tiến (bước 9 của NT-RL-14: giới hạn của công cụ trước, một dòng); hình thay chữ (NT30). **Mục tiêu:** 5. **Liên kết:** ← tiêu đề mạch; → cực đại thay trung bình.
- **Quyết định:** thêm. Dàn ý: trang 2 của mạch 6, thứ ba trong thứ tự cắt khi thiếu chỗ.

#### `L03-6-02` Phương trình Bellman tối ưu (Bellman optimality equation): cực đại thay trung bình
- **Dữ liệu:** `data-buoc="cai-tien"`.
- **Mặt trang:**
  - hình: `backup-mean-max.svg` (rộng ≥ 900 px)
  - hiển thị (công thức trung tâm của mạch): $$\tD{v_*}(s)=\underbrace{\max_a}_{(1)}\sum_{s',r}\underbrace{p(s',r\mid s,a)}_{(2)}\bigl[\tA r+\tB\gamma\,\tD{v_*}(s')\bigr]$$
  - chú giải: "(1) cực đại theo hành động, thay $\tC\pi$ · (2) phản hồi: vẫn trung bình"
  - "Tại Nóng, thử $\tD v=(3{,}5;\,2{,}5)$:" (hiện dần)
  - hiển thị (hiện dần; dòng thay số): $$\max\bigl\{\tA1+\tB{\tfrac12}\cdot\tfrac12\bigl(\tD{3{,}5}+\tD{2{,}5}\bigr),\ \tA{-10}+\tB{\tfrac12}\cdot0\bigr\}=\tD{2{,}5}$$
  - "**Trực quan.** Bước sau tối ưu, bước đầu chọn cực đại." (hiện dần)
- **Số đếm:** 29 (đo; 2 ký hiệu nội dòng); trần 30 (có hình). Tên phương trình và tên tiếng Anh ở tiêu đề. Cổng N4: thêm dòng thay số ngay dưới công thức (một hàng, tại Nóng; bảng đủ bốn cặp ở `L03-6-03`) và dòng "Trực quan."; câu nối "từ bước sau, giả sử tác tử hành động tối ưu" là giả thiết của lập luận, chuyển xuống ghi chú diễn giả. Hai công thức hiển thị (TB12).
- **Ghi chú diễn giả:** giả sử từ bước sau tác tử hành động tối ưu. Nếu từ bước 1 tác tử đã hành động tốt nhất có thể, kỳ vọng của lợi tức từ trạng thái kế là $v_*(s')$; ở bước đầu, hành động $a$ cho $r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)v_*(s')$, và tác tử chọn hành động cho số lớn nhất. Hai sơ đồ chỉ khác ở tầng hành động: bên trái trung bình theo $\pi$, bên phải cung "max". Tầng phản hồi vẫn là trung bình theo $p$, vì tác tử không chọn được phản hồi của môi trường. Lập luận này giả định có một chính sách đạt $v_*$ ở mọi trạng thái kế; định lý chứng nhận bỏ giả định đó. Dòng thay số: tại Nóng, chậm cho $1+\tfrac12\cdot3=2{,}5$, nhanh cho $-10$, cực đại $2{,}5$ đúng bằng $v(\mathrm N)$; ở Mát, trang ví dụ sẽ kiểm. Dòng "Trực quan.": với $\gamma=0$, phương trình còn $v_*(s)=\max_ar(s,a)$. Sutton và Barto (3.19), Hình 3.4. (≈ 200 âm tiết)
- **Lý do:** trực quan của TB27 bằng hình (NT30); công thức trung tâm của mạch (NT31: hai nhãn, chú giải, dòng thay số ngay dưới, dòng "Trực quan."). **Mục tiêu:** 5. **Liên kết:** ← bài toán; → chính sách tham lam.
- **Quyết định:** thêm. Nguồn: `lecture04-solving-MDP.pdf` tr. 8.

#### `L03-6-03` Ví dụ: phương trình tối ưu tại giá trị của $\pi_1$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Ứng viên $\tD{v_{\pi_1}}$: `TÍNH-Q`, rồi lấy cực đại."
  - bảng `table.calc`, mỗi hàng `tr.fragment`:

    | $(s,a)$ | phép tính | giá trị |
    |---|---|---:|
    | $(\mathrm M,\mathrm{ch})$ | $\tA1+\tB{\tfrac12}\cdot\tD{3{,}5}$ | $2{,}75$ |
    | $(\mathrm M,\mathrm{nh})$ | $\tA2+\tB{\tfrac12}\bigl(\tfrac12\cdot\tD{3{,}5}+\tfrac12\cdot\tD{2{,}5}\bigr)$ | $3{,}5$ |
    | $(\mathrm N,\mathrm{ch})$ | $\tA1+\tB{\tfrac12}\bigl(\tfrac12\cdot\tD{3{,}5}+\tfrac12\cdot\tD{2{,}5}\bigr)$ | $2{,}5$ |
    | $(\mathrm N,\mathrm{nh})$ | $\tA{-10}+\tB{\tfrac12}\cdot0$ | $-10$ |

  - "Ở Mát: $\max\{2{,}75;\,3{,}5\}=3{,}5=\tD v(\mathrm M)$, đạt tại nhanh." (hiện dần)
  - "Ở Nóng: $\max\{2{,}5;\,-10\}=2{,}5=\tD v(\mathrm N)$, đạt tại chậm." (hiện dần)
- **Số đếm:** 24 (đo; 3 ký hiệu nội dòng); trần 40. Ví dụ có số đứng ngay sau phương trình, trước định nghĩa chính sách tham lam (vòng 1: mạch 6 và toàn bài D2).
- **Ghi chú diễn giả:** $v=(3{,}5;2{,}5)$ là giá trị của $\pi_1$ đã giải ở đầu mạch 4; bốn hàng là `TÍNH-Q` trên vector đó. Mỗi hàng là biểu thức bên trong $\max_a$ của phương trình tối ưu, tính tại $v$: phần thưởng một bước cộng $\tfrac12$ lần giá trị kỳ vọng của trạng thái kế. Ở mỗi trạng thái, cực đại của hai hàng bằng đúng $v$ ở trạng thái đó, nên $v$ thỏa phương trình tối ưu. Hai hành động đạt cực đại là nhanh ở Mát, chậm ở Nóng: đúng $\pi_1$ (Ví dụ 03.10). (≈ 120 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch, phần một (NT23); dòng thay số của công thức trung tâm (NT31). **Mục tiêu:** 5. **Liên kết:** ← hệ quả; → đọc chính sách từ $q_*$.
- **Quyết định:** thêm.

#### `L03-6-04` Định nghĩa: chính sách tham lam (greedy policy)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** $\tC\pi$ là **chính sách tham lam** theo $\tD v$ nếu chỉ chọn hành động trong"
  - hiển thị: $$\operatorname*{arg\,max}_{a}\ \sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\tD v(s')\bigr]$$
  - "Theo $\tD q$: chọn trong $\arg\max_a\tD q(s,a)$, không cần hàm động lực." (hiện dần)
- **Số đếm:** 26 (đo; 4 ký hiệu nội dòng); trần 40. Câu nối bỏ (định nghĩa nói đủ); "hàm động lực" viết bằng chữ để còn bốn ký hiệu nội dòng. Dòng "tham lam theo $v_{\pi_{\mathrm{nh}}}$ cho luôn chậm" ở ghi chú diễn giả.
- **Ghi chú diễn giả:** tham lam theo $v$ cần $p$ để nhìn trước một bước; tham lam theo $q$ chỉ so các số $q(s,\cdot)$. Khi tập arg max có nhiều phần tử, chính sách tham lam tất định chọn một phần tử theo một quy tắc phá hòa (tie-breaking) cố định, chẳng hạn hành động đứng đầu trong một thứ tự cho trước. Dòng cuối: với $v=v_{\pi_{\mathrm{nh}}}$, các số trong arg max là $q_{\pi_{\mathrm{nh}}}$ của mạch 4; chậm lớn hơn ở cả hai trạng thái, nên chính sách tham lam là luôn chậm (Định nghĩa 03.16). (≈ 130 âm tiết)
- **Lý do:** định nghĩa của TB27 (một phần tử mới). Ghi chú diễn giả nối với bảng `TÍNH-Q` ở `L03-4-06`. "Phá hòa" để ở ghi chú diễn giả (TB11). **Mục tiêu:** 5. **Liên kết:** ← phương trình tối ưu; → định lý chứng nhận.
- **Quyết định:** thêm.

#### `L03-6-05` Định lý: chứng nhận tối ưu
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định lý.** Giả thiết chung; $\tD v$ thỏa phương trình tối ưu; $\tC\pi$ tham lam theo $\tD v$. Khi đó"
  - hiển thị: $$\text{(a)}\ \tD{v_\pi}=\tD v,\qquad\text{(b)}\ \tD{v_{\pi'}}\le\tD v\ \ \forall\,\tC{\pi'}\in\Pi,\qquad\text{(c)}\ \tD v=\tD{v_*}$$
  - "Vậy $\tC\pi$ tối ưu trên mọi chính sách, kể cả ngẫu nhiên." (hiện dần)
  - "**Lưu ý:** nghiệm tồn tại (Szepesvári, 2010)." (hiện dần)
- **Số đếm:** 37 (đo; 4 ký hiệu nội dòng); trần 40. Câu nối điện tín bỏ (L8): tiêu đề nêu việc chứng nhận.
- **Ghi chú diễn giả:** định lý kiểm một nghiệm thay cho liệt kê. Giả thiết: MDP hữu hạn, $\gamma<1$, và $v$ thỏa phương trình Bellman tối ưu ở mọi trạng thái, $v=0$ ở trạng thái kết thúc. (a) chính sách tham lam có đúng giá trị $v$; (b) không chính sách nào trong $\Pi$, kể cả ngẫu nhiên, vượt $v$ ở trạng thái nào; (c) suy ra $v=v_*$ và phương trình có nhiều nhất một nghiệm. Định lý giả thiết có nghiệm; sự tồn tại nghiệm và của một chính sách tối ưu tất định với MDP hữu hạn, $\gamma<1$, theo Szepesvári (2010), §2.3 và Phụ lục A.2, bài này không chứng minh (Định lý 03.17). (≈ 150 âm tiết)
- **Lý do:** kết quả chính của mạch; giữ đúng mức chắc chắn của ghi chú (tồn tại chỉ dẫn nguồn, chốt rủi ro 2; bài học Bài 01–02). **Mục tiêu:** 5. **Liên kết:** ← chính sách tham lam; → ý tưởng chứng minh.
- **Quyết định:** thêm. Nguồn: `lecture04-solving-MDP.pdf` tr. 9.

#### `L03-6-06` Ý tưởng chứng minh: chứng nhận tối ưu
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị (`aligned`, bốn dòng, nhãn `(1)` … `(4)` ở cuối dòng): $$\begin{aligned}&\tD v=\tA{r_\pi}+\tB\gamma P_\pi\tD v\ \Rightarrow\ \tD v=\tD{v_\pi}&&(1)\\&\tD v\ge\tA{r_{\pi'}}+\tB\gamma P_{\pi'}\tD v&&(2)\\&u:=(I-\tB\gamma P_{\pi'})(\tD v-\tD{v_{\pi'}})\ge0&&(3)\\&\tD v-\tD{v_{\pi'}}=\textstyle\sum_k\tB{\gamma^k}P_{\pi'}^k\,u\ge0&&(4)\end{aligned}$$
  - chú giải: "(1) tham lam, nghiệm duy nhất · (2) trung bình ≤ cực đại · (3) trừ phương trình của $\tC{\pi'}$ · (4) Neumann"
  - hộp (hiện dần): "**Câu hỏi:** Ma trận bất kỳ có cho dòng (4) không?"
  - "**Lời giải:** không: cần mọi $P_{\pi'}^k$ không âm." (hiện dần)
- **Số đếm:** 38 (đo; 2 ký hiệu nội dòng); trần lint 40. Câu nối điện tín bỏ (L8): nhãn (4) nêu chuỗi Neumann.
- **Ghi chú diễn giả:** dòng 1: chính sách tham lam chỉ chọn hành động đạt cực đại, nên $r_\pi+\gamma P_\pi v=v$; theo định lý nghiệm duy nhất, $v=v_\pi$. Dòng 2: với $\pi'$ bất kỳ, trung bình theo $\pi'$ không vượt cực đại. Dòng 3: trừ phương trình Bellman của $\pi'$, $v_{\pi'}=r_{\pi'}+\gamma P_{\pi'}v_{\pi'}$. Dòng 4: nghịch đảo của $I-\gamma P_{\pi'}$ là chuỗi Neumann, mọi số hạng không âm, nhân với $u\ge0$ cho số không âm. Lời giải câu hỏi: với ma trận $A=\begin{pmatrix}1&2\\0&1\end{pmatrix}$ và $d=(-1;1)$, $Ad=(1;1)\ge0$ nhưng $d$ có phần tử âm; dòng 4 cần nghịch đảo không âm. (≈ 170 âm tiết, trang chứng minh)
- **Lý do:** NT6 (bốn bước); câu tự giải thích TB28 Đ9 (câu tự kiểm tra 1 của ghi chú §6). **Mục tiêu:** 5. **Liên kết:** ← định lý; → phương trình cho $q_*$.
- **Quyết định:** thêm.

#### `L03-6-07` Hệ quả: phương trình Bellman tối ưu cho $q_*$
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Hệ quả.** Giả thiết chung; $\tD{v_*}$ thỏa phương trình tối ưu; với mọi cặp $(s,a)$:"
  - hiển thị: $$\tD{q_*}(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\tD{v_*}(s')\bigr],\qquad\tD{v_*}(s)=\max_a\tD{q_*}(s,a)$$
  - hiển thị (hiện dần): $$\tD{q_*}(s,a)=\sum_{s',r}p(s',r\mid s,a)\Bigl[\tA r+\tB\gamma\max_{a'}\tD{q_*}(s',a')\Bigr]$$
  - "**Ý tưởng chứng minh.** Thế đẳng thức thứ hai vào đẳng thức đầu." (hiện dần)
  - "Tham lam theo $\tD{q_*}$ là tối ưu, không cần $p$ để chọn." (hiện dần)
- **Số đếm:** 40 (đo; 4 ký hiệu nội dòng); trần 40. Giả thiết "$v_*$ thỏa phương trình tối ưu" như Hệ quả 03.18; hiển thị thứ nhất cho $q_*$ theo $v_*$, dòng "Ý tưởng chứng minh." trên mặt trang (vòng 1, mạch 6).
- **Ghi chú diễn giả:** cực đại trong ngoặc bằng 0 khi $s'$ kết thúc. Chứng minh: gọi $\pi$ tham lam theo $v_*$; với mọi $\pi'$, hệ thức $q$ theo $v$ cho $q_{\pi'}\le q_\pi$ vì $v_{\pi'}\le v_*$, nên $q_*=q_\pi$; thế vào phương trình tối ưu được $v_*=\max_aq_*$. Mỗi số $q_*(s,a)$ đã gói phép nhìn trước một bước mà chính sách tham lam theo $v_*$ phải làm với $p$; có $q_*$ thì chỉ cần so các số ở trạng thái hiện tại (Hệ quả 03.18; Sutton và Barto (3.20), tr. 65). (≈ 140 âm tiết)
- **Lý do:** kết quả cuối của phần lý thuyết; dòng "không cần $p$" là cơ sở cho mục tiêu 5 ("đọc nó từ $q_*$"). **Mục tiêu:** 5. **Liên kết:** ← ý tưởng chứng minh; → ví dụ chứng nhận.
- **Quyết định:** thêm. Hình `backup-optimal.svg` không dùng trên deck (đủ ở ghi chú; trang đã có một công thức hiển thị dài).

#### `L03-6-08` Ví dụ: chứng nhận $\pi_1$ trên xe đua, đọc chính sách từ $q_*$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Đọc chính sách: ô lớn nhất mỗi hàng."
  - bảng $\tD{q_*}$ (ô cực đại mỗi hàng tô màu và in đậm, `td.trace-cell-changed`):

    | $\tD{q_*}$ | chậm | nhanh |
    |---|---:|---:|
    | Mát | $2{,}75$ | $\mathbf{3{,}5}$ |
    | Nóng | $\mathbf{2{,}5}$ | $-10$ |

  - "**Kết luận:** $\tC{\pi_1}$ tối ưu trên mọi chính sách, $\tD{v_*}=(3{,}5;\,2{,}5)$." (hiện dần)
  - "Với $\tB\gamma=0{,}9$, cùng chính sách cho $\tD{v_*}=(15{,}5;\,14{,}5)$." (hiện dần)
- **Số đếm:** 29 (đo; 4 ký hiệu nội dòng); trần 40.
- **Ghi chú diễn giả:** theo định lý chứng nhận, $\pi_1$ tối ưu trên mọi chính sách trên trạng thái, kể cả mọi điểm của hình vuông; theo hệ quả, $q_*$ là cột giá trị của bảng trang trước, trùng $q_{\pi_1}$ của mạch 2. Đọc chính sách: ở mỗi hàng chọn ô lớn nhất, không cần $p$. Hiệu ở Mát $3{,}5-2{,}75=0{,}75$, ở Nóng $2{,}5-(-10)=12{,}5$. Với $\gamma=0{,}9$, bốn ô là $14{,}95$; $15{,}5$; $14{,}5$; $-10$, cực đại vẫn ở nhanh tại Mát, chậm tại Nóng (Bài tập 03.6: đúng với mọi $\gamma<1$). Mỗi so sánh tầm thường như vậy chỉ được nhờ số trạng thái nhỏ. (≈ 150 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch, phần hai (NT23); "đọc chính sách từ $q_*$" (mục tiêu 5); dòng $\gamma=0{,}9$ là dòng kết quả (TB25 Đ2). **Mục tiêu:** 5. **Liên kết:** ← chứng nhận; → giới hạn.
- **Quyết định:** thêm.

#### `L03-6-09` Giới hạn: phép giải trực tiếp
- **Dữ liệu:** `data-buoc="danh-gia"`.
- **Mặt trang:**
  - câu nối: "Định lý chỉ kiểm một nghiệm cho trước."
  - bảng (không hàng tiêu đề; ô ≤ 6 chữ):

    |  |  |
    |---|---|
    | Phi tuyến | cực đại phá tính tuyến tính |
    | Số chính sách | $\lvert\mathcal A\rvert^n$ tất định; xe đua có $4$ |
    | Mỗi lần giải | khoảng $\tfrac23n^3$, cần $p$ |
    | Quy mô | backgammon khoảng $10^{20}$ trạng thái |

- **Số đếm:** 35 (đo; 0 ký hiệu nội dòng); trần 40.
- **Ghi chú diễn giả:** chứng nhận được một nghiệm cho trước, nhưng chưa có cách tìm nghiệm. `GIẢI-TUYẾN-TÍNH` không giải được phương trình có cực đại. Một cách khác là giải hệ cho mọi chính sách tất định rồi so: có $\prod_s\lvert\mathcal A(s)\rvert$ chính sách, mỗi lần tốn khoảng $\tfrac23n^3$ phép tính và cần $p$. Backgammon có khoảng $10^{20}$ trạng thái (Sutton và Barto, §3.6), quá nhiều để lưu một vector giá trị. Chương trình của Tesauro và AlphaZero chọn nước tham lam theo một hàm giá trị xấp xỉ học được; hàm xấp xỉ nói chung không thỏa đúng phương trình tối ưu, nên định lý chứng nhận không áp dụng (Nhận xét 03.19; Bertsekas 2020, §1.1). (≈ 150 âm tiết)
- **Lý do:** giới hạn của công cụ vừa học (luật cố định: nêu giới hạn cụ thể, không nêu tên bài sau). `data-buoc="danh-gia"` không gắn `data-thuat-toan` (mạch cải tiến không có listing). **Mục tiêu:** 5. **Liên kết:** ← ví dụ; → câu hỏi.
- **Quyết định:** thêm.

#### `L03-6-10` Câu hỏi: chi phí mỗi bước đổi chính sách tối ưu
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - câu nối: "Trừ chi phí $13$ vào mọi phần thưởng."
  - hộp: "**Câu hỏi:** Với ứng viên $\tD v=(-\tfrac{67}3;\,-23)$, ở Nóng hành động nào đạt cực đại?"
  - "**Lời giải:** nhanh." (hiện dần)
  - hiển thị (hiện dần): $$\tD{q_*}(\mathrm N,\mathrm{ch})=\tA{-12}+\tfrac12\bigl(\tfrac12\cdot(-\tfrac{67}3)+\tfrac12\cdot(-23)\bigr)=-\tfrac{70}3<-23=\tD{q_*}(\mathrm N,\mathrm{nh})$$
- **Số đếm:** 25 (đo; 2 ký hiệu nội dòng); trần 40. Câu hỏi dạng kết quả cụ thể, bỏ hai phương án (NT33, cổng L3).
- **Ghi chú diễn giả:** với chi phí 13 trừ vào mọi phần thưởng, bốn phần thưởng thành $-12$, $-11$, $-12$, $-23$. Ở Nóng, lái chậm nhận $-12$ rồi ở lại xe đua, nơi mỗi bước tốn thêm; lái nhanh nhận $-23$ một lần rồi kết thúc. $-\tfrac{70}3\approx-23{,}3$ nhỏ hơn $-23$, nên nhanh tốt hơn. Ở Mát, nhanh cũng đạt cực đại, nên chính sách tối ưu là luôn nhanh, $v_*=(-\tfrac{67}3;-23)$ thỏa phương trình tối ưu. Hiểu nhầm thường gặp: coi quá nhiệt luôn là kết cục tệ nhất, nên chọn chậm; Ví dụ 02.12 đã cho thấy ngược lại khi chi phí vượt $12{,}5$ (Bài tập 03.5). (≈ 150 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch (sau giới hạn; NT33, kết quả cụ thể); dòng kết quả của tham số thứ hai (TB25 Đ2). **Mục tiêu:** 5. **Liên kết:** ← giới hạn; → bài tập.
- **Quyết định:** thêm.

#### `L03-6-11` Bài tập: giá trị tối ưu và chính sách tối ưu viết qua nhau
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "Bài tập 03.8 (Sutton và Barto, Bài tập 3.25–3.28)."
  - hộp: "**Câu hỏi:** Với giả thiết chung:"
  - `ol type="a"`:
    - "Viết $\tD{v_*}$ theo $\tD{q_*}$, rồi $\tD{q_*}$ theo $\tD{v_*}$ và hàm động lực."
    - "Viết một chính sách tối ưu theo từng hàm, nêu điều mỗi cách cần biết."
- **Số đếm:** 42 (đo; 4 ký hiệu nội dòng); trần 60 (trang "Bài tập: …" không có lời giải). Bài tập 03.8 của tệp bài tập có năm câu (a)–(e); trang gộp (a), (b) thành mục 1 và (c), (d), (e) thành mục 2, còn bốn ký hiệu nội dòng (cổng M7). Câu nối ra của mạch chuyển sang cuối bài tổng hợp `L03-6-13`; chuỗi mệnh đề nối bằng dấu chấm phẩy bỏ (L8).
- **Ghi chú diễn giả (NT-RL-10):** gợi ý: bắt đầu từ câu viết $q_*$ theo $v_*$; theo định nghĩa, $q_*$ là cận trên đúng của mọi $q_\pi$; dùng hệ thức $q$ theo $v$ để chặn, rồi một chính sách tham lam theo $v_*$ để đạt cận trên. Chính sách tối ưu theo $q_*$ chỉ cần các số $q_*(s,\cdot)$; theo $v_*$ cần thêm $p$ để nhìn trước một bước. Lời giải ở Bài tập 03.8 của tệp bài tập. (≈ 110 âm tiết)
- **Lý do:** "Bài tập: …" của mạch (NT-RL-14 bước 10; tin của điều phối viên: 03.8 ở mạch 6). **Mục tiêu:** 4, 5. **Liên kết:** ← câu hỏi; → bài tổng hợp.
- **Quyết định:** thêm.

#### `L03-6-12` Bài tập: chính sách tối ưu đổi theo hệ số chiết khấu
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - hình: `left-right-mdp.svg` (rộng ≥ 900 px)
  - "Bài tập 03.14 (Sutton và Barto, Bài tập 3.22)."
  - `ul`:
    - "Ba trạng thái, mọi chuyển tất định, không kết thúc (hình)."
    - "Chỉ ở gốc có lựa chọn: trái hoặc phải."
  - hộp: "**Câu hỏi:** Với $\tB\gamma=0$, $0{,}9$ và $0{,}5$, chính sách nào tối ưu?"
- **Số đếm:** 41 (đo; 3 ký hiệu nội dòng); trần 60 (trang "Bài tập: …" không có lời giải trên chính trang). Thứ tự $\gamma$ theo đề 03.14(b) của `exercises.md` (L10); chuỗi dấu chấm phẩy tách thành hai mục (L8).
- **Ghi chú diễn giả:** dữ kiện: từ gốc, trái nhận $+1$ rồi về gốc với phần thưởng 0; phải nhận 0 rồi về gốc với phần thưởng $+2$; bài toán tiếp diễn, không có trạng thái kết thúc. Chỉ có hai chính sách tất định, rẽ trái và rẽ phải. Gợi ý: viết hệ Bellman ba ẩn cho mỗi chính sách, thế phương trình của trạng thái bên vào phương trình tại gốc; rồi kiểm phương trình tối ưu tại gốc, vì hai trạng thái bên chỉ có một hành động. (≈ 120 âm tiết)
- **Lý do:** bài tập tổng hợp có lời giải trên mặt trang, ở cuối mạch nội dung cuối (luật cố định dòng 14, NT-RL-14 bước 10, TB32; quyết định của điều phối viên sau cổng NT v1); một MDP khác ví dụ chung; đề và lời giải tách hai trang (NT23 tách trang tiếp nối). Liên kết "Trùng trang chiếu" của `exercises.md`: `#/6/13` (đề), `#/6/14` (lời giải), điền ở G6. **Mục tiêu:** 3, 4, 5. **Liên kết:** ← Bài tập 03.8; → lời giải.
- **Quyết định:** thêm (thay bài tổng hợp robot của deck cũ `L03R-07-04`).

#### `L03-6-13` Bài tập: chính sách tối ưu đổi theo hệ số chiết khấu, lời giải
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "**Lời giải:** phương trình Bellman tại gốc, qua hai bước:"
  - hiển thị: $$\tD{v_{\mathrm{trai}}}=\tA1+\tB{\gamma^2}\tD{v_{\mathrm{trai}}}=\frac{\tA1}{1-\tB{\gamma^2}},\qquad\tD{v_{\mathrm{phai}}}=\tA2\,\tB\gamma+\tB{\gamma^2}\tD{v_{\mathrm{phai}}}=\frac{\tA2\,\tB\gamma}{1-\tB{\gamma^2}}$$
  - bảng (mỗi hàng hiện dần):

    | $\tB\gamma$ | $\tD{v_{\mathrm{trai}}}$ | $\tD{v_{\mathrm{phai}}}$ | tối ưu |
    |---:|---:|---:|---|
    | $0$ | $1$ | $0$ | trái |
    | $0{,}9$ | $\approx5{,}26$ | $\approx9{,}47$ | phải |
    | $0{,}5$ | $\tfrac43$ | $\tfrac43$ | cả hai |

  - hiển thị (hiện dần; phương trình tối ưu tại gốc): $$\tD q(\mathrm g,\mathrm{trai})-\tD q(\mathrm g,\mathrm{phai})=\bigl(\tA1+\tB{\gamma^2}\tD v(\mathrm g)\bigr)-\bigl(\tA2\tB\gamma+\tB{\gamma^2}\tD v(\mathrm g)\bigr)=\tA1-\tA2\tB\gamma$$
  - "Trạng thái khác chỉ có một hành động." (hiện dần)
  - "**Kết luận:** tối ưu đổi tại $\tB\gamma=\tfrac12$." (hiện dần)
  - câu nối ra: "Chưa có cách giải phương trình tối ưu." (hiện dần)
- **Số đếm:** 39 (đo; 1 ký hiệu nội dòng); trần 40 (lint: trang "Bài tập" có "Lời giải:"). Hiển thị thứ nhất cho đường tính từ phương trình Bellman, hiển thị thứ hai là phép kiểm tối ưu tại gốc (vòng 1, mạch 7 và toàn bài G10); câu nối ra của mạch 6 trên mặt trang. Màu: phần thưởng 1, 2 mang `\tA`, $\gamma$ mang `\tB`.
- **Ghi chú diễn giả:** với rẽ trái, $v(\mathrm G)=1+\gamma v(\mathrm{Tr})$ và $v(\mathrm{Tr})=\gamma v(\mathrm G)$, nên $v(\mathrm G)=1+\gamma^2v(\mathrm G)$; với rẽ phải, $v(\mathrm G)=\gamma v(\mathrm{Ph})$ và $v(\mathrm{Ph})=2+\gamma v(\mathrm G)$, nên $v(\mathrm G)=2\gamma+\gamma^2v(\mathrm G)$. Hiệu ở mọi trạng thái là $\tfrac{1-2\gamma}{1-\gamma^2}$ nhân một vector không âm, nên hai chính sách luôn so sánh được. Kiểm phương trình tối ưu tại gốc: với bất kỳ $v$ thỏa hai phương trình tại $\mathrm{Tr}$, $\mathrm{Ph}$, $q(\mathrm G,\mathrm{trai})=1+\gamma^2v(\mathrm G)$ và $q(\mathrm G,\mathrm{phai})=2\gamma+\gamma^2v(\mathrm G)$, nên hiệu hai giá trị hành động là $1-2\gamma$; theo định lý chứng nhận, rẽ trái tối ưu khi $\gamma\le\tfrac12$, rẽ phải khi $\gamma\ge\tfrac12$; tại $\tfrac12$ mọi chính sách đều tối ưu. Hai lỗi thường gặp: chỉ so phần thưởng một bước rồi chọn trái với mọi $\gamma$; quên rằng tác tử về gốc, viết $2\gamma$ thay cho $\tfrac{2\gamma}{1-\gamma^2}$. Trực giác của ngưỡng: trái nhận 1 ngay, phải nhận 2 sau một bước, nên phải tốt hơn khi $2\gamma>1$. Lời giải đủ ở Bài tập 03.14 của tệp bài tập. Câu nối ra của mạch: phương trình tối ưu có cực đại, nên giải hệ tuyến tính một lần không đủ để tìm $v_*$. (≈ 270 âm tiết, trang lời giải)
- **Lý do:** "Lời giải:" trên mặt trang, mỗi dòng một bước, kết thúc bằng kết luận ngắn (CLAUDE.md của học phần); khớp lời giải của `exercises.md` 03.14 (cùng số, cùng thứ tự $\gamma$ ở bảng câu (b) là $0$; $0{,}9$; $0{,}5$); câu nối ra của mạch 6 ở ghi chú diễn giả. **Mục tiêu:** 3, 4, 5. **Liên kết:** ← đề; → mạch 7.
- **Quyết định:** thêm.

**Thời lượng mạch 6:** tiêu đề 0,5; bài toán 2; phương trình tối ưu 2,5; tham lam 2; định lý 3; ý tưởng chứng minh 2,5; hệ quả 2; chứng nhận 2,5; đọc $q_*$ 2; giới hạn 2; câu hỏi 1,5; bài tập 1,5; đề tổng hợp 2; lời giải 2 → 28 phút.

### Mạch 7. Tổng kết

`#/7`, `data-mach="tong-ket"`, 8 trang, 8 phút. Ghi chú `## Tóm tắt chương`. TB32, NT15, NT-RL-9; hiện dần được dùng (NT-RL-15(c)).

**Dòng dẫn (cho người viết, không lên trang):** mạch gom bốn khối của sơ đồ neo thành câu trả lời có điều kiện, hai bảng kết quả và phương pháp, câu hỏi tự kiểm tra, bài tập về nhà và tài liệu.

**Câu chuyện.** Sơ đồ neo trở lại với bốn khối đã học. Câu hỏi trung tâm có câu trả lời theo từng điều kiện: phương trình Bellman kỳ vọng nhờ tính Markov; một hệ tuyến tính có đúng một nghiệm khi $\gamma<1$; giải hệ tốn khoảng $\tfrac23n^3$ và cần $p$; chính sách tốt nhất thỏa một phương trình có cực đại, không còn tuyến tính. Mạch không dùng số mới (TB32).

**Thứ tự trên deck:** `L03-7-00` → `L03-7-01` → … → `L03-7-07`. Bài tập tổng hợp đã ở cuối mạch 6 (`L03-6-12`, `L03-6-13`).

#### `L03-7-00` Tổng kết (điểm vào mạch 7)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-7"`.
- **Mặt trang:** `span.strand-number` "7."; h2 "Tổng kết"; `p.strand-keys` "Bellman kỳ vọng · giải hệ · thứ tự · Bellman tối ưu".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: câu hỏi trung tâm có câu trả lời kèm điều kiện, và mỗi kết quả của bài có một giả thiết không được bỏ. Thừa hưởng: hai phương trình Bellman, thuật toán giải hệ, định lý chứng nhận. Việc của mạch: gom kết quả, chỉ ra giới hạn. (≈ 60 âm tiết)
- **Lý do:** NT15, NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← lời giải bài tổng hợp `L03-6-13`; → sơ đồ neo.
- **Quyết định:** sửa trang tiêu đề mạch 7 của deck cũ (`L03R-07-00`).

#### `L03-7-01` Tổng kết: sơ đồ của bài
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - câu nối: "Bốn khối, mỗi khối dùng kết quả của khối trước."
  - hình: `chapter-structure.svg` (rộng ≥ 900 px; cùng hình với `L03-1-04`)
- **Số đếm:** 10 (đo; 0 ký hiệu nội dòng); trần 60 (tiêu đề "Tổng kết: …").
- **Ghi chú diễn giả:** khối 1 đặt bài toán giá trị khi biết $p$. Khối 2 cho phương trình Bellman kỳ vọng, trung bình theo $\pi$, nhờ tính Markov và tính dừng. Khối 3 viết các phương trình thành hệ tuyến tính có đúng một nghiệm khi $\gamma<1$ và cho thuật toán giải hệ. Khối 4 thay trung bình bằng cực đại theo hành động, cho phương trình mà nghiệm chứng nhận chính sách tối ưu. (≈ 100 âm tiết)
- **Lý do:** TB2, TB32 (sơ đồ neo cuối chỉ ghi tên khối và công cụ). **Mục tiêu:** khung. **Liên kết:** ← tiêu đề mạch; → câu trả lời.
- **Quyết định:** sửa `L03R-07-01` (sơ đồ bốn khối mới).

#### `L03-7-02` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách?"
  - `ul` (hiện dần từng mục):
    - "Phương trình Bellman kỳ vọng, nhờ tính Markov và tính dừng."
    - "MDP hữu hạn, $\tB\gamma<1$: một hệ tuyến tính có đúng một nghiệm."
    - "Giải hệ: khoảng $\tfrac23n^3$ phép tính, cần $p$."
    - "Chính sách tốt nhất: phương trình tối ưu, phi tuyến."
- **Số đếm:** 59 (đo; 3 ký hiệu nội dòng); trần 60. `NOTECOPY` ở câu hỏi trung tâm theo luật (NT11; NT28).
- **Ghi chú diễn giả:** câu trả lời của cả bài, mỗi dòng một điều kiện. Dòng 1 cần tính dừng của cả chính sách và hàm động lực. Dòng 2 còn đúng với $\gamma=1$ khi lượt chắc chắn kết thúc; luôn chậm cho thấy điều kiện đó không bỏ được. Dòng 3 là chi phí của khử Gauss trên ma trận đầy và cần biết đúng $p$. Dòng 4: phương trình tối ưu chứng nhận một nghiệm đề xuất; sự tồn tại nghiệm dẫn từ Szepesvári (2010); tìm nghiệm khi không liệt kê được chính sách là việc còn lại. Nguồn: Sutton và Barto §3.5–3.6, §4.1. (≈ 150 âm tiết)
- **Lý do:** NT11, TB32 (kết luận định tính kèm điều kiện, không số của ví dụ). **Mục tiêu:** khung. **Liên kết:** ← sơ đồ; → bảng kết quả.
- **Quyết định:** sửa `L03R-07-02` (câu hỏi mới, bốn điều kiện).

#### `L03-7-03` Tổng kết: bảng kết quả
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - "**Ký hiệu:** $P_\pi$, $\tA{r_\pi}$: xác suất chuyển, thưởng kỳ vọng một bước dưới $\tC\pi$."
  - bảng (hiện dần từng hàng):

    | Kết quả | Giả thiết không được bỏ | Công thức |
    |---|---|---|
    | Phương trình Bellman kỳ vọng | tính Markov, chính sách dừng, $\tB\gamma<1$ | $\tD{v_\pi}=\tA{r_\pi}+\tB\gamma P_\pi\tD{v_\pi}$ |
    | Nghiệm duy nhất | hữu hạn, $\tB\gamma<1$ | $\tD{v_\pi}=(I-\tB\gamma P_\pi)^{-1}\tA{r_\pi}$ |
    | Giá trị tối ưu | $\Pi$ gồm chính sách ngẫu nhiên | $\tD{v_*}(s)=\sup_{\tC\pi\in\Pi}\tD{v_\pi}(s)$ |
    | Chứng nhận tối ưu | hữu hạn, $\tB\gamma<1$, $\tD v$ thỏa đúng | $\tD v=\max_a\sum p\,[\tA r+\tB\gamma\tD v]\Rightarrow\tD v=\tD{v_*}$ |

- **Số đếm:** 55 (đo; 3 ký hiệu nội dòng); trần 60 (tiêu đề khớp `CAP60_TITLE`, cổng N5). Bảng sửa theo cổng L6: hàng 1 dùng dạng ma trận (ngắn, đủ đối số), hàng 3 ghi giả thiết, hàng 4 có công thức. Cột cuối mang tên "Công thức" (dàn ý: "Công thức hoặc thuật toán"; thuật toán ở bảng sau).
- **Ghi chú diễn giả:** mỗi hàng là một kết quả có tên trong ghi chú: Định lý 03.5, Định lý 03.10, Định nghĩa 03.14, Định lý 03.17. Cột giữa là giả thiết mà phản ví dụ của bài cho thấy không bỏ được: quy tắc đổi theo bước chẵn, lẻ làm hỏng dòng cuối của chứng minh; $\gamma=1$ với luôn chậm làm hệ vô nghiệm; $v_*$ lấy cận trên trên mọi chính sách, kể cả ngẫu nhiên, nên bốn chính sách tất định chưa đủ để so; một vector không thỏa phương trình tối ưu không chứng nhận gì, và chứng minh chứng nhận cần chuỗi Neumann, tức $\gamma<1$. (≈ 120 âm tiết)
- **Lý do:** bảng tổng kết của CLAUDE.md (`Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán`), TB32. **Mục tiêu:** 1, 2, 4, 5. **Liên kết:** ← vấn đề trung tâm; → bảng phương pháp.
- **Quyết định:** sửa `L03R-07-03` (bốn hàng mới, thêm phần tối ưu).

#### `L03-7-04` Tổng kết: phương pháp và giới hạn
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - câu nối: "Giới hạn mỗi hàng mở hàng sau."
  - bảng (hiện dần từng hàng):

    | Phương pháp | Quy tắc | Dữ liệu dùng | Bảo đảm | Giới hạn |
    |---|---|---|---|---|
    | Cách tính của Bài 02 | chuỗi, liệt kê riêng | $p$, $\tC\pi$ | đúng | chọn đều chưa tính |
    | Giải hệ | $(I-\tB\gamma P_\pi)\tD v=\tA{r_\pi}$ | $p$, $\tC\pi$, $\tB\gamma$ | nghiệm đúng | $n^3$; từng chính sách một |
    | Chứng nhận | kiểm phương trình tối ưu | $p$, $\tD v$ đề xuất | tối ưu; chọn theo $\tD{q_*}$ | cần sẵn ứng viên; phi tuyến |

- **Số đếm:** 58 (đo; 0 ký hiệu nội dòng); trần 60 (tiêu đề khớp `CAP60_TITLE`, cổng N5). Câu nối bỏ (N1); "Mẹo" đổi thành "Cách tính" (L7).
- **Ghi chú diễn giả:** ba cách tính giá trị, theo thứ tự xuất hiện trong bài, và giới hạn của mỗi cách. Cách tính của Bài 02 dựa vào cấu trúc riêng của từng chính sách, nên chọn đều không tính được. Giải hệ dùng cho mọi chính sách của MDP hữu hạn, dừng sau hữu hạn phép tính, nhưng mỗi lần chỉ đánh giá một chính sách và tốn cỡ $n^3$. Chứng nhận kiểm một nghiệm đề xuất của phương trình tối ưu; nó không cho cách tìm nghiệm khi số chính sách tất định $\lvert\mathcal A\rvert^n$ quá lớn để liệt kê. Cột "Giới hạn" là chỗ mở cho cải tiến tiếp theo (NT-RL-14). (≈ 140 âm tiết)
- **Lý do:** bảng phương pháp của TB32 và NT-RL-14 (cột "Giới hạn"). **Mục tiêu:** 3, 5. **Liên kết:** ← bảng kết quả; → câu hỏi tự kiểm tra.
- **Quyết định:** thêm.

#### `L03-7-05` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - `ol` (hiện dần từng câu):
    - "Với $\tD{q_*}(s,\cdot)=(4;4;1)$, tại $s$ có mấy chính sách tất định tham lam, chúng cùng giá trị không?"
    - "Vì sao hệ Bellman có thể suy biến khi $\tB\gamma=1$?"
    - "Hàm giá trị học được thỏa gần đúng phương trình tối ưu; định lý chứng nhận còn áp dụng không?"
- **Số đếm:** 57 (đo; 3 ký hiệu nội dòng); trần 60. Câu 3 bỏ chữ "chỉ" để còn 20 đơn vị (`LINE20`, cổng L12).
- **Ghi chú diễn giả (lời giải, NT15):** câu 1 (câu ôn 3 của ghi chú): hai, chọn hành động thứ nhất hoặc thứ hai theo quy tắc phá hòa; theo hệ quả về $q_*$, cả hai đều tối ưu nên cùng giá trị $v_*$. Câu 2: khi lượt không chắc chắn kết thúc, $I-P_\pi$ có thể đưa một vector khác 0 về 0, như vector toàn 1 dưới luôn chậm; định lý nghiệm duy nhất cần $\gamma<1$ ở bước co. Câu 3: không; định lý cần $v$ thỏa đúng phương trình tối ưu ở mọi trạng thái, nên với hàm xấp xỉ của chương trình chơi cờ, chính sách tham lam không có bảo đảm tối ưu từ định lý này. (≈ 150 âm tiết)
- **Lý do:** câu hỏi tự kiểm tra của TB32 (hai câu khái niệm, một câu vận dụng); `data-buoc="cau-hoi"` cho mạch tổng kết. **Mục tiêu:** 1, 2, 5. **Liên kết:** ← bảng phương pháp; → bài tập về nhà.
- **Quyết định:** sửa `L03R-07-05` (câu hỏi mới).

#### `L03-7-06` Bài tập về nhà
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - bảng `Mục | Bài tập` (theo bảng mạch của `exercises.md`):

    | Mục | Bài tập |
    |---|---|
    | 2. Phương trình Bellman kỳ vọng | 03.7, 03.9, 03.10; ghi chú 03.1 |
    | 3. Dạng ma trận và nghiệm duy nhất | ghi chú 03.2 |
    | 4. Đánh giá chính sách bằng giải hệ | 03.11; ghi chú 03.3 |
    | 5. Thứ tự giữa các chính sách và giá trị tối ưu | ghi chú 03.4 |
    | 6. Phương trình Bellman tối ưu | 03.8, 03.12, 03.13, 03.14; ghi chú 03.5, 03.6 |

  - liên kết: "Ghi chú bài giảng · Bài tập" (hai liên kết tới `material-viewer.html?doc=materials/lec-03/lecture-note.md&deck=lecture-03-qua-trinh-quyet-dinh-markov.html` và `…exercises.md…`)
- **Số đếm:** 54 (đo; 0 ký hiệu nội dòng); trần 60. 03.14 xếp vào mạch 6 theo chỗ đặt bài tổng hợp; bảng mạch của `exercises.md` cập nhật theo ở G6. `CELL6` không áp cho tiêu đề "Bài tập về nhà".
- **Ghi chú diễn giả:** mỗi bài xếp vào mạch cung cấp kiến thức cuối cùng mà bài cần. Các bài 03.7–03.14 lấy từ chương 3 của Sutton và Barto; bài của ghi chú là bài tập củng cố, có lời giải thu gọn. Nên làm 03.11 sau khi chạy được bốn hàm của trang cài đặt, vì lời giải dùng cùng phương trình trên 25 ô. (≈ 85 âm tiết)
- **Lý do:** CLAUDE.md của học phần ("Bài tập về nhà" với bảng `Mục | Bài tập` và liên kết xem tài liệu). **Mục tiêu:** khung. **Liên kết:** ← câu hỏi tự kiểm tra; → tài liệu.
- **Quyết định:** sửa `L03R-07-06` (số bài mới theo bảng đổi số của điều phối viên).

#### `L03-7-07` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`.
- **Mặt trang:**
  - `ul`:
    - "Sutton và Barto (2018). *Reinforcement Learning: An Introduction*, §3.5–3.6, §4.1."
    - "Szepesvári (2010). *Algorithms for Reinforcement Learning*, §2.2–2.3, Phụ lục A.2."
    - "Bertsekas (2020). *Rollout, Policy Iteration, and Distributed Reinforcement Learning*, §1.1."
    - "Klein và Abbeel. CS188, UC Berkeley."
  - "Bài 04: giải MDP bằng quy hoạch động." (liên kết `lecture-04-giai-mdp-bang-quy-hoach-dong.html`)
- **Số đếm:** 44 (đo; 0 ký hiệu nội dòng); trần 60 (lint có đếm trang này: `is_ref` chỉ bỏ các kiểm câu, cổng N1). Viết gọn như deck 02 (tác giả, năm, tên sách, mục); tên đầy đủ, ấn bản, nhà xuất bản ở ghi chú diễn giả.
- **Ghi chú diễn giả:** Sutton, R. S. và Barto, A. G., ấn bản 2, MIT Press; Szepesvári, C., Morgan & Claypool; Bertsekas, D. P., Athena Scientific; Klein, D. và Abbeel, P., CS188: Introduction to Artificial Intelligence. Sutton và Barto §3.5–3.6 cho phương trình Bellman, sơ đồ cập nhật, lưới $5\times5$ và phương trình tối ưu; §4.1 cho phạm vi $\gamma=1$. Szepesvári §2.2 cho ví dụ tồn kho, §2.3 và Phụ lục A.2 cho sự tồn tại nghiệm và chính sách tối ưu tất định. Bertsekas §1.1 cho backgammon và AlphaZero. Ví dụ xe đua theo bài giảng MDP của CS188 (Klein và Abbeel). Deck nguồn: bài giảng học kỳ 2 năm học 2025–2026, MDP tr. 28–58, giải MDP tr. 4–9. (≈ 130 âm tiết)
- **Lý do:** CLAUDE.md của học phần (trang cuối, một dòng tới bài sau; NT-RL-9); bài học Bài 01–02 (nguồn CS188 ở trang dựng ví dụ và ở trang tài liệu). Người viết deck đối chiếu tên sách, năm, mục với danh mục tài liệu của ghi chú. **Mục tiêu:** khung. **Liên kết:** ← bài tập về nhà; → Bài 04.
- **Quyết định:** sửa `L03R-07-07` (danh mục mới).

**Thời lượng mạch 7:** tiêu đề 0,5; sơ đồ 1; vấn đề trung tâm 1,5; bảng kết quả 1,5; bảng phương pháp 1,5; câu hỏi tự kiểm tra 1; bài tập về nhà 0,5; tài liệu 0,5 → 8 phút.

## 4. Mật độ đo từng trang

Số đo bằng `scratchpad/lec03/sb/dem_mat_do.py` (hàm `syll`, `n_inl`, `words`, `svg_labels`, `CAP60_TITLE` của `deck_lint.py`), chạy trên bản này; bìa và trang tiêu đề mạch không tính, "Tài liệu tham khảo" có tính (lint đếm trang này). Trần theo lint: 60 khi tiêu đề khớp `CAP60_TITLE` hoặc trang "Bài tập: …" không có "Lời giải:"; 30 cho trang có hình; 40 cho trang còn lại, kể cả "Ý tưởng chứng minh: …" và "Hội tụ: …". Cột cuối là số công thức nội dòng ngoài bảng (luật cố định "≤ 4"; ngoại lệ ở mục 7).

| Trang | Tiêu đề | Số đo | Trần | Nội dòng |
|---|---|---:|---:|---:|
| `L03-1-01` | Bìa | không tính | — | — |
| `L03-1-02` | Tiên quyết và quy ước | 28 | 40 | 3 |
| `L03-1-03` | Mục tiêu học tập | 58 | 60 | 0 |
| `L03-1-04` | Nội dung | 39 | 60 | 0 |
| `L03-1-05` | Bài toán: giá trị của một chính sách bất kỳ | 30 | 40 | 3 |
| `L03-1-06` | Ví dụ: xe đua và năm chính sách | 27 | 30 | 0 |
| `L03-1-07` | Vấn đề trung tâm | 18 | 40 | 0 |
| `L03-1-08` | Ứng dụng: tồn kho và chọn nước đi bằng nhìn trước | 39 | 40 | 0 |
| `L03-1-09` | Câu hỏi: vì sao cách tính của Bài 02 không đủ | 29 | 40 | 3 |
| `L03-2-00` | Phương trình Bellman kỳ vọng | không tính | — | — |
| `L03-2-01` | Ví dụ: một bước từ Mát dưới $\pi_1$ | 24 | 30 | 3 |
| `L03-2-02` | Trực quan: tách lợi tức, rồi lấy kỳ vọng hai tầng | 29 | 30 | 3 |
| `L03-2-03` | Bổ đề: tính Markov của phần tương lai | 28 | 40 | 4 |
| `L03-2-04` | Mệnh đề: $q_\pi$ theo $v_\pi$ | 30 | 40 | 2 |
| `L03-2-05` | Ví dụ: một bước từ Mát dưới $\pi_1$, hành động chậm | 23 | 30 | 2 |
| `L03-2-06` | Mệnh đề: $v_\pi$ theo $q_\pi$ | 25 | 40 | 3 |
| `L03-2-07` | Định lý: phương trình Bellman kỳ vọng (Bellman expectation equation) | 30 | 40 | 1 |
| `L03-2-08` | Ý tưởng chứng minh: phương trình Bellman kỳ vọng | 36 | 40 | 0 |
| `L03-2-09` | Hệ quả: phương trình Bellman cho $q_\pi$ và sơ đồ cập nhật | 26 | 30 | 2 |
| `L03-2-10` | Câu hỏi: trung bình theo chính sách | 35 | 40 | 2 |
| `L03-3-00` | Dạng ma trận và nghiệm duy nhất | không tính | — | — |
| `L03-3-01` | Bài toán: hai phương trình, hai ẩn | 20 | 40 | 2 |
| `L03-3-02` | Ví dụ: ma trận của $\pi_1$ | 28 | 30 | 2 |
| `L03-3-03` | Định nghĩa: ma trận chuyển (transition matrix) và vector phần thưởng (reward vector) | 37 | 40 | 4 |
| `L03-3-04` | Mệnh đề: dạng ma trận của phương trình Bellman kỳ vọng | 33 | 40 | 2 |
| `L03-3-05` | Định lý: nghiệm duy nhất và chuỗi Neumann (Neumann series) | 29 | 40 | 4 |
| `L03-3-06` | Ý tưởng chứng minh: nghiệm duy nhất | 38 | 40 | 4 |
| `L03-3-07` | Ví dụ: hệ suy biến khi $\gamma=1$ | 38 | 40 | 4 |
| `L03-3-08` | Câu hỏi: dấu của giá trị | 39 | 40 | 4 |
| `L03-4-00` | Đánh giá chính sách bằng giải hệ | không tính | — | — |
| `L03-4-01` | Ý tưởng: giải hệ một lần | 29 | 40 | 2 |
| `L03-4-02` | Thuật toán: ĐÁNH-GIÁ-GIẢI-HỆ và LẬP-HỆ | 25 | 40 | 2 |
| `L03-4-03` | Thuật toán: GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ, TÍNH-Q | 12 | 40 | 1 |
| `L03-4-04` | Chạy tay: luôn nhanh, LẬP-HỆ | 25 | 40 | 2 |
| `L03-4-05` | Chạy tay: luôn nhanh, GIẢI-TUYẾN-TÍNH và KIỂM-PHẦN-DƯ | 30 | 40 | 1 |
| `L03-4-06` | Chạy tay: luôn nhanh, TÍNH-Q | 26 | 40 | 3 |
| `L03-4-07` | Cài đặt: ĐÁNH-GIÁ-GIẢI-HỆ với numpy | 30 | 40 | 1 |
| `L03-4-08` | Hội tụ: phép giải trực tiếp | 40 | 40 | 1 |
| `L03-4-09` | Câu hỏi: chi phí với một nghìn trạng thái | 37 | 40 | 4 |
| `L03-4-10` | Bài tập: phương trình Bellman trên lưới 5×5 | 59 | 60 | 3 |
| `L03-5-00` | Thứ tự giữa các chính sách và giá trị tối ưu | không tính | — | — |
| `L03-5-01` | Bài toán: chính sách nào tốt nhất | 28 | 40 | 1 |
| `L03-5-02` | Ví dụ: hai chính sách không so sánh được, $\gamma=0$ | 18 | 30 | 3 |
| `L03-5-03` | Định nghĩa: thứ tự giữa các chính sách | 36 | 40 | 4 |
| `L03-5-04` | Định nghĩa: hàm giá trị tối ưu (optimal value function) | 38 | 40 | 3 |
| `L03-5-05` | Định nghĩa: chính sách tối ưu (optimal policy) | 36 | 40 | 4 |
| `L03-5-06` | Câu hỏi: so sánh hai chính sách | 35 | 40 | 3 |
| `L03-6-00` | Phương trình Bellman tối ưu | không tính | — | — |
| `L03-6-01` | Bài toán: so $\pi_1$ với mọi chính sách ngẫu nhiên | 21 | 30 | 1 |
| `L03-6-02` | Phương trình Bellman tối ưu (Bellman optimality equation): cực đại thay trung bình | 29 | 30 | 2 |
| `L03-6-03` | Ví dụ: phương trình tối ưu tại giá trị của $\pi_1$ | 24 | 40 | 3 |
| `L03-6-04` | Định nghĩa: chính sách tham lam (greedy policy) | 26 | 40 | 4 |
| `L03-6-05` | Định lý: chứng nhận tối ưu | 37 | 40 | 4 |
| `L03-6-06` | Ý tưởng chứng minh: chứng nhận tối ưu | 38 | 40 | 2 |
| `L03-6-07` | Hệ quả: phương trình Bellman tối ưu cho $q_*$ | 40 | 40 | 4 |
| `L03-6-08` | Ví dụ: chứng nhận $\pi_1$ trên xe đua, đọc chính sách từ $q_*$ | 29 | 40 | 4 |
| `L03-6-09` | Giới hạn: phép giải trực tiếp | 35 | 40 | 0 |
| `L03-6-10` | Câu hỏi: chi phí mỗi bước đổi chính sách tối ưu | 25 | 40 | 2 |
| `L03-6-11` | Bài tập: giá trị tối ưu và chính sách tối ưu viết qua nhau | 42 | 60 | 4 |
| `L03-6-12` | Bài tập: chính sách tối ưu đổi theo hệ số chiết khấu | 41 | 60 | 3 |
| `L03-6-13` | Bài tập: chính sách tối ưu đổi theo hệ số chiết khấu, lời giải | 39 | 40 | 1 |
| `L03-7-00` | Tổng kết | không tính | — | — |
| `L03-7-01` | Tổng kết: sơ đồ của bài | 10 | 60 | 0 |
| `L03-7-02` | Tổng kết: vấn đề trung tâm | 59 | 60 | 3 |
| `L03-7-03` | Tổng kết: bảng kết quả | 55 | 60 | 3 |
| `L03-7-04` | Tổng kết: phương pháp và giới hạn | 58 | 60 | 0 |
| `L03-7-05` | Tổng kết: câu hỏi tự kiểm tra | 57 | 60 | 3 |
| `L03-7-06` | Bài tập về nhà | 54 | 60 | 0 |
| `L03-7-07` | Tài liệu tham khảo | 44 | 60 | 0 |

Trung vị của 62 trang được đếm: **30** (NT17: ≤ 30); 32 trang ≤ 30; không trang nào vượt trần lint (lớn nhất 59). Không trang nào quá 4 ký hiệu nội dòng. Người viết deck đo lại bằng `deck_lint.py --course rl-plan --counts`.

## 5. Hình dùng trên từng trang

| Trang | Tệp (`img/lec-03/`) | Vai trò (NT30) |
|---|---|---|
| `L03-1-04`, `L03-7-01` | `chapter-structure.svg` | sơ đồ neo bốn khối (TB2); vòng 1: dưới bốn khối ghi "mạch 1", "mạch 2", "mạch 3–4", "mạch 5–6" (nhãn ≤ 5 âm tiết) |
| `L03-1-06` | `racing-mdp.svg` | đồ thị chuyển của xe đua, nhãn cạnh $a\cdot p\cdot r$, ký hiệu (M), (N), (Q) |
| `L03-2-01` | `one-step-tree.svg` | cây một bước từ Mát dưới $\pi_1$, hai tầng |
| `L03-2-02` | `return-split.svg` | tách lợi tức $G_t=R_{t+1}+\gamma G_{t+1}$ |
| `L03-2-05` | `one-step-tree-slow.svg` | cây khi hành động đầu ấn định là chậm |
| `L03-2-09` | `backup-diagrams.svg` | hai sơ đồ cập nhật cho $v_\pi$, $q_\pi$; vòng 1: chú giải "○ trạng thái", "● cặp $(s,a)$", mũi tên nhạt từ lá lên gốc ghi "cập nhật" |
| `L03-3-02` | `matrix-graph-pi1.svg` | cạnh của đồ thị thành ô của $P_{\pi_1}$, cột $r_{\pi_1}$ |
| `L03-4-10` | `gridworld-5x5-deck.svg` | lưới $5\times5$: động lực và $v_\pi$ ($\gamma=0{,}9$); vòng 1: hình trái ghi đủ phần thưởng (+10 ở A, +5 ở B, −1 khi ra khỏi lưới) và mũi tên A→A′, B→B′ |
| `L03-5-02` | `gamma0-values.svg` | hai nhóm cột, hai chính sách không so sánh được; mô tả đủ ở mục trang (vòng 1, mạch 5) |
| `L03-6-01` | `policy-square.svg` | hình vuông chính sách, bốn góc tất định, tâm chọn đều |
| `L03-6-02` | `backup-mean-max.svg` | trung bình theo $\pi$ và cực đại theo $a$; vòng 1: cùng cây từ Mát tại $v=(3{,}5;2{,}5)$, hai lá 2,75 (chậm) và 3,5 (nhanh); nhánh "trung bình" và nhánh "cực đại" ghi trên cạnh, không ghi số mới ngoài hai lá |
| `L03-6-12` | `left-right-mdp.svg` | MDP trái–phải của bài tổng hợp |

Không dùng trên deck: `racing-values.svg`, `backup-optimal.svg`, `gridworld-5x5.svg` (chỉ ở ghi chú bài giảng); bảng $q_*$ ở `L03-6-08` là bảng HTML (danh sách hình). Các tệp `robot-p0*.svg` trong `img/lec-03/` thuộc deck cũ; bỏ ở G6 sau khi deck mới thay thế (không xóa ở bước này). Mạch 4 có bảng vết ở ba trang chạy tay và hình lưới ở trang bài tập; không có hình riêng ở phần thuật toán (NT29 tính bảng vết là hình của trạng thái cấu trúc dữ liệu, NT30).

## 6. Số trang và thời lượng

| Mạch | Trang | Phút |
|---|---:|---:|
| 1. Mở đầu | 9 | 13 |
| 2. Phương trình Bellman kỳ vọng | 11 | 22 |
| 3. Dạng ma trận và nghiệm duy nhất | 9 | 18 |
| 4. Đánh giá chính sách bằng giải hệ | 11 | 20 |
| 5. Thứ tự giữa các chính sách và giá trị tối ưu | 7 | 11 |
| 6. Phương trình Bellman tối ưu | 14 | 28 |
| 7. Tổng kết | 8 | 8 |
| **Cộng** | **69** | **120** |

69 trang (trần NT-RL-15(a) 72, chốt của điều phối viên 70; dàn ý ước 69), bảy mạch. 30 phút còn lại của ba tiết dành cho bài tập và chạy bốn hàm `numpy` (CLAUDE.md của học phần, "Timing").

## 7. Lệch so với dàn ý và bản giao việc

1. **Bài tổng hợp ở cuối mạch 6** (`L03-6-12`, `L03-6-13`), theo luật cố định (dòng 14), NT-RL-14 bước 10, TB32 và quyết định của điều phối viên sau cổng NT v1; lệch dàn ý và bảng mạch hiện tại của `exercises.md` (mạch 7). Liên kết "Trùng trang chiếu" của 03.14 là `#/6/13`, `#/6/14`; bảng mạch của `exercises.md` cập nhật ở G6. Mạch 6 có 14 trang, 28 phút; mạch 7 còn 8 trang, 8 phút.
2. **Trang tiêu đề mạch không có bản thu nhỏ sơ đồ neo.** NT-RL-18 chỉ cho số mạch, `h2`, `p.strand-keys`; như Bài 02.
3. **"Vấn đề trung tâm" đứng sau ví dụ** (`L03-1-07`), không trước bài toán như dàn ý: TB19, TB20.
4. **Hai trang ứng dụng gộp thành một bảng** (`L03-1-08`), để listing chia hai trang mà mạch 1 vẫn 9 trang.
5. **Tên "chuỗi Markov cảm sinh", "quá trình phần thưởng Markov (MRP)" ở ghi chú diễn giả** `L03-3-03`, không lên mặt trang (TB11: một phần tử mới mỗi trang).
6. **Câu hỏi mạch 3 và mạch 5 đổi.** Câu của dàn ý ($\gamma=1$, chính sách nào suy biến; luôn chậm và luôn nhanh ở $\gamma=0$) được trả lời ngay trên mặt trang `L03-3-07` và trên nhãn hình `gamma0-values.svg`. Câu mới: dấu của $v_\pi$ khi $r_\pi\ge0$ (chuỗi Neumann; câu tự kiểm tra 3 của ghi chú §3) và $v_\pi=(3;0)$, $v_{\pi'}=(2;2)$ (thứ tự bộ phận và $\sup$ từng trạng thái).
7. **Listing hai trang.** Bản giao việc ghi "listing ≤ 8 dòng"; `ĐÁNH-GIÁ-GIẢI-HỆ` với bốn hàm con có 26 dòng, chia `L03-4-02` (6 + 9 dòng, chú thích cuối dòng gắn bước với tính chất) và `L03-4-03` (7 + 5 dòng); mỗi cột ≤ 9 dòng, trong giới hạn 14 dòng mỗi cột của NT-RL-14.
8. **Mạch 5:** định nghĩa chính sách tối ưu tách khỏi trang $v_*$ (`L03-5-05`) và Nhận xét 03.15 thành dòng "Lưu ý:" của trang đó, thay trang Nhận xét riêng của dàn ý; cùng 7 trang.
9. **Luận điểm bìa:** "trung bình" đổi thành "kỳ vọng" (TB26), cùng 22 âm tiết.
10. **Mục tiêu:** năm dòng thay sáu (luật cố định "3–5 dòng"); mục tiêu 1 và 2 của dàn ý gộp; bảng NT34 phủ đủ sáu mục tiêu của ghi chú.
11. **Câu nối** (cổng N1, N2): mỗi câu nối ≤ 8 chữ, và bỏ ở trang mà tiêu đề đã nêu chỗ chuyển; ý của câu nối bỏ chuyển xuống ghi chú diễn giả, mở đầu mục đó. Vòng 1: mỗi mạch có câu nối vào (kết quả thừa hưởng hoặc bài toán) và câu nối ra (giới hạn cụ thể) trên mặt trang, ≤ 8 chữ: mạch 2 `L03-2-01` / `L03-2-10`; mạch 3 `L03-3-01` / `L03-3-08`; mạch 4 `L03-4-01` / `L03-4-10`; mạch 5 `L03-5-01` / `L03-5-06`; mạch 6 `L03-6-01` / `L03-6-13`. Số đo sau sửa: trung vị 30, không trang nào vượt trần lint.
12. **Bảng kết quả** `L03-7-03` có cột "Công thức" thay "Công thức hoặc thuật toán"; thuật toán ở bảng phương pháp `L03-7-04`.
13. **Ứng dụng tồn kho không có hình** `inventory-day.svg` của Bài 02 (nhãn "Thấy", "Dừng" riêng của Bài 02; không trong danh sách hình của Bài 03); bảng hai cột thay hình.
14. **Ví dụ của mạch 2 dùng hai trang tiếp nối** (`L03-2-01`, `L03-2-05`) như dàn ý; trang trực quan `L03-2-02` giữ dù đứng đầu thứ tự cắt, vì tổng số trang chưa chạm trần.
15. **Luật cố định "≤ 4 ký hiệu nội dòng" giữ ở mọi trang** (vòng 1, quyết định của điều phối viên: ngoại lệ ở `L03-2-03`, `L03-2-10`, `L03-3-05` không được chấp nhận). `L03-2-03` đưa điều kiện vào hai dòng chữ ngắn; `L03-2-10` gom ba phương án vào một công thức hiển thị; `L03-3-05` gộp (a)–(c) vào câu định lý và công thức hiển thị; `L03-4-02` viết đầu vào bằng chữ; `L03-5-04` chuyển dòng thay số thành bất đẳng thức hiển thị; `L03-5-06` đưa dữ kiện lên công thức hiển thị. Cột cuối mục 4: mọi trang ≤ 4.
16. **Ngoại lệ "≤ 1 phần tử mới" (TB11, TB24; cổng L1):** `L03-1-06` (bảng tên năm chính sách tính là một phần tử), `L03-2-09` (phương trình cho $q_\pi$ và tên hình "sơ đồ cập nhật" của chính nó), `L03-5-04` (cặp $v_*$, $q_*$ cùng một định nghĩa; $\Pi$ là lớp đã có từ Bài 02); `L03-5-03` đặt "thứ tự bộ phận" ở dòng hiện dần riêng.
17. **Chứng minh của kết quả phụ (NT6, TB28; cổng M10):** `L03-2-02` là lộ trình chứng minh của `L03-2-03`, `L03-2-04`; `L03-2-08` là ý tưởng chứng minh của `L03-2-06`, `L03-2-07`, `L03-2-09`; `L03-3-04` có dòng "Chứng minh."; `L03-6-07` có dòng "Ý tưởng chứng minh." trên mặt trang (vòng 1); chứng minh đủ ở ghi chú diễn giả. Dòng "Ý nghĩa:" có số của `L03-2-03` ở ghi chú diễn giả, để trang dưới trần.
18. **Thứ tự trang đổi ở vòng 1** (trình tự vấn đề → trực giác → ví dụ có số → phát biểu; NT-RL-14 bước 5): ví dụ ma trận của $\pi_1$ `L03-3-02` đứng trước định nghĩa `L03-3-03`; trang ý tưởng "giải hệ một lần" chuyển từ cuối mạch 3 về đầu mạch 4 (`L03-4-01`), ngay trước listing; ví dụ có số của phương trình tối ưu `L03-6-03` đứng trước định nghĩa chính sách tham lam và định lý (`L03-6-04` … `L03-6-07`). Số trang không đổi (69); mạch 3 còn 9 trang, mạch 4 có 11. Mã trang trong tệp này đã đánh lại theo thứ tự mới.
19. **`NOTECOPY` theo luật (NT28; cổng L11):** câu hỏi trung tâm ở `L03-1-07`, `L03-7-02` (NT11 đòi chép đúng câu của ghi chú) và tên mạch "Thứ tự giữa các chính sách và giá trị tối ưu" ở `L03-1-04` (trùng tiêu đề `##`, NT-RL-18).

## 8. Điểm chưa chắc cho điều phối viên

- Bảng mạch của `exercises.md` và dòng "Trùng trang chiếu" của 03.14 (`#/6/13`, `#/6/14`) cần cập nhật ở G6 theo chỗ đặt mới; bảng "Bài tập về nhà" `L03-7-06` đã xếp 03.14 vào mạch 6.
- Số đo trong tệp này lấy từ `dem_mat_do.py` trên storyboard; người viết deck đo lại bằng `deck_lint.py` trên HTML. Các trang 35–40 của trần 40 (`L03-1-08`, `L03-2-08`, `L03-2-10`, `L03-3-03`, `L03-3-06`, `L03-3-07`, `L03-3-08`, `L03-4-08`, `L03-4-09`, `L03-5-03`, `L03-5-04`, `L03-5-05`, `L03-5-06`, `L03-6-05`, `L03-6-06`, `L03-6-07`, `L03-6-09`, `L03-6-13`) không được thêm chữ khi dựng.
- Bài tập 03.8 trên `L03-6-11` gộp (a), (b) và (c)–(e) của tệp bài tập thành hai mục; lời giải ở tệp bài tập không đổi.
- Câu hỏi cho tác giả từ vòng 1 (nguồn trên trang ứng dụng, trần trang bài tập có hình, trần trang "Hội tụ", câu hỏi trung tâm, vị trí $q_*$, vai trò mạch 5, dòng "Bài 04" ở trang tài liệu, ký hiệu trong ô bảng) ghi ở `sb-xu-ly-vong1.md` để G6 chuyển sang tệp đề xuất cho tác giả.
- Dòng "Bài 04: giải MDP bằng quy hoạch động." ở `L03-7-07` theo tiền lệ Bài 02 (NT-RL-9); luật cố định cấm tên bài sau ở các trang khác.
