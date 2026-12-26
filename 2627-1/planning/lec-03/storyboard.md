# Storyboard Bài 03: Phương trình Bellman (dựng lại theo NT-RL-14; bản 3, G4 sửa theo cổng NT v1 và ba vòng chấm storyboard, 2026-12-24)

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

**Bìa (Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88)):** không có dòng luận điểm. Câu cũ "Giá trị mỗi trạng thái là kỳ vọng của phần thưởng một bước cộng giá trị chiết khấu của trạng thái kế." bỏ khỏi mặt trang; ý của nó nằm ở ghi chú diễn giả của bìa.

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
| 3 ứng dụng có nguồn | `L03-1-08` (tồn kho, Szepesvári 2010; backgammon của Tesauro và AlphaZero, Bertsekas 2020); nguồn ở đầu mỗi cột của bảng, ghi chú diễn giả và `L03-7-07` |
| 4 tính chất | mạch 2 (Bổ đề 03.2, Mệnh đề 03.3, 03.4, Định lý 03.5, Hệ quả 03.6) và mạch 3 (Mệnh đề 03.9, Định lý 03.10), chu trình TB27 |
| 5 ý tưởng + một cập nhật tính tay | `L03-4-01` (bảng vết khử ẩn trên hệ của $\pi_1$: lập → khử Gauss → giải → thế ngược → kiểm, ra $(3{,}5;2{,}5)$) |
| 6 listing + chạy tay | `L03-4-02`, `L03-4-03` (listing chia hàm con `LẬP-HỆ`, `GIẢI-TUYẾN-TÍNH`, `KIỂM-PHẦN-DƯ`, `TÍNH-Q`); `L03-4-04` … `L03-4-06` (chạy tay trên luôn nhanh, hiện dần) |
| 7 cài đặt | `L03-4-07` (điểm lưu ý, tên hàm như ghi chú: `lap_he`, `giai_tuyen_tinh`, `kiem_phan_du`, `tinh_q`) |
| 8 đánh giá | `L03-4-08` "Hội tụ: phép giải trực tiếp" (dừng sau hữu hạn phép tính, thời gian, bộ nhớ, dữ liệu; "Bảo đảm:") |
| 9 cải tiến | mạch 5 (so sánh mọi chính sách, $v_*$), mạch 6 (phương trình tối ưu, chứng nhận, giới hạn) |
| 10 câu hỏi, bài tập | "Câu hỏi:" cuối mỗi mạch `L03-1-09`, `L03-2-10`, `L03-3-08`, `L03-4-09`, `L03-5-06`, `L03-6-10`, `L03-7-05`; câu hỏi của bước then chốt `L03-2-08`, `L03-3-06`, `L03-6-06`; "Bài tập: …" `L03-4-10` (03.11), `L03-6-11` (03.8); bài tổng hợp có lời giải `L03-6-12`, `L03-6-13` (03.14) ở cuối mạch 6, mạch nội dung cuối |
| Tổng kết (TB32) | mạch 7 |

**Chu trình khái niệm TB27 theo mạch** (bài toán → trực quan → định nghĩa → kết quả → ví dụ; kiểm tra ở cuối):

| Mạch | Bài toán | Trực quan | Định nghĩa | Kết quả | Ví dụ | Kiểm tra |
|---|---|---|---|---|---|---|
| 2 | `L03-2-01` (câu nối: hệ thức chung cho chọn đều) | `L03-2-01` (lợi tức tách, dòng "Trực quan."), `L03-2-02` (cây có ba nhãn) | không áp dụng ($v_\pi$, $q_\pi$ đã định nghĩa ở Bài 02) | `L03-2-03`, `L03-2-04`, `L03-2-06`, `L03-2-07`, `L03-2-09` | `L03-2-02`, `L03-2-05` (NT23, một ví dụ hai trang); dòng thay số ở `L03-2-06`, `L03-2-07` | `L03-2-08`, `L03-2-10` |
| 3 | `L03-3-01` | dòng "Trực quan." `L03-3-04`, hình đồ thị `L03-3-02` | `L03-3-03` | `L03-3-04`, `L03-3-05`, `L03-3-06` | `L03-3-02` (NT23; giải hệ ở `L03-4-01`); phản ví dụ `L03-3-07` trên chính ví dụ chung | `L03-3-06`, `L03-3-08` |
| 5 | `L03-5-01` | `L03-5-02` (hình hai nhóm cột) | `L03-5-03`, `L03-5-04`, `L03-5-05` | Nhận xét ở `L03-5-05` (hình mặt phẳng giá trị) | `L03-5-02` (NT23); dòng $\gamma=0$ ở `L03-5-04` | `L03-5-06` |
| 6 | `L03-6-01` | `L03-6-02` (hai sơ đồ cập nhật) | `L03-6-04` | `L03-6-05`, `L03-6-06`, `L03-6-07` | `L03-6-03`, `L03-6-08` (NT23) | `L03-6-10`, `L03-6-11`; bài tổng hợp `L03-6-12`, `L03-6-13` |

**Ví dụ tính tay duy nhất mỗi mạch (NT23, TB25):** mạch 1: bảng giá trị Bài 02 và năm chính sách (dựng ví dụ, TB24); mạch 2: một bước từ Mát dưới $\pi_1$ (`L03-2-02`, Ví dụ 03.2) và tiếp nối đổi hành động đầu (`L03-2-05`, Ví dụ 03.3); mạch 3: ma trận của $\pi_1$ (`L03-3-02`, Ví dụ 03.4); mạch 4: khử Gauss trên hệ của $\pi_1$ (`L03-4-01`, cùng số với Ví dụ 03.6) và chạy tay trên luôn nhanh (`L03-4-04` … `L03-4-06`, Ví dụ 03.7), giải hệ của chọn đều ở câu hỏi (`L03-4-09`, Bài tập 03.3 của ghi chú); phản ví dụ $\gamma=1$ (`L03-3-07`, Ví dụ 03.5) là một lần dùng lại ví dụ chung; mạch 4: lượt chạy trên luôn nhanh, ba trang tiếp nối (Ví dụ 03.7); mạch 5: $\gamma=0$ (`L03-5-02`, Ví dụ 03.9); bảng $\gamma=\tfrac12$ ở `L03-5-01` là kết quả thuật toán, chỉ $\pi_2$ có một dòng tính; mạch 6: chứng nhận $\pi_1$ (`L03-6-03`, `L03-6-08`, Ví dụ 03.10); $\gamma=0{,}9$ và chi phí $13$ là dòng kết quả. Bài tổng hợp (S&B 3.22, `L03-6-12`, `L03-6-13`) là bài tập trên một MDP khác, không phải ví dụ thứ hai. Mạch 7 không dùng số mới (TB32).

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
| sơ đồ cập nhật | `L03-2-02` | backup diagram | `L03-2-09`, `L03-6-02` |
| ma trận chuyển $P_\pi$, vector phần thưởng $r_\pi$ | `L03-3-03` | transition matrix, reward vector | `L03-4-02` |
| chuỗi Neumann | `L03-3-05` | Neumann series | `L03-6-06` |
| chuẩn cực đại $\lVert x\rVert_\infty=\max_i\lvert x_i\rvert$ | `L03-3-06` (định nghĩa trong dòng (1)) | max norm | — |
| khử Gauss; phần dư | `L03-4-01`; `L03-4-03` | Gaussian elimination; residual | `L03-4-05`, `L03-4-07`; `L03-6-06` |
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
| 1 | `L03-1-09` | dưới chọn đều, từ Mát, $\mathbb E[R_2]$ bằng bao nhiêu (câu tự kiểm tra 1 của ghi chú §1.1) | kết quả cụ thể | $\mathbb E[R_2]=0$, $\mathbb E[R_3]=-\tfrac3{16}$; dưới $\pi_1$ thưởng kỳ vọng giữ $1{,}5$ từ bước hai (hình hai hàng) | (A) lẫn điều kiện hội tụ của chuỗi với cấu trúc của chính sách; (C) nghĩ luôn nhanh ngẫu nhiên vì phản hồi ngẫu nhiên |
| 2 | `L03-2-08` | dòng nào của chứng minh hỏng khi quy tắc đổi theo bước chẵn, lẻ | kết quả cụ thể | dòng ③ | — (câu tự giải thích TB28 Đ9) |
| 2 | `L03-2-10` | chọn đều ở Mát, $q=x$, $q=y$: $v(\mathrm M)$ | ba phương án | (B) $\tfrac12(x+y)$ | (A) $\max(x,y)$: thay trung bình bằng cực đại; (C) $x+y$: quên trọng số |
| 3 | `L03-3-06` | dòng nào hỏng khi $\gamma=1$ | kết quả cụ thể | dòng (2), dòng co | — (TB28 Đ9) |
| 3 | `L03-3-08` | $r_\pi\ge0$ ở mọi trạng thái (giả thiết chung, $\gamma<1$): $v_\pi$ có thể âm không | ba phương án | (B) không, mọi số hạng của chuỗi Neumann không âm | (A) "có, vì $I-\gamma P_\pi$ có phần tử âm": suy dấu của nghịch đảo từ dấu phần tử (ở $\pi_1$, $I-\tfrac12P_{\pi_1}$ có phần tử $-\tfrac14$ mà nghịch đảo dương; câu tự kiểm tra 3 của ghi chú §3); (C) "tùy $\gamma$": quên rằng mọi $\gamma^k\ge0$. Lệch dàn ý (câu $\gamma=1$ suy biến): trang `L03-3-07` đã trả lời câu đó trên mặt trang; câu mới kiểm Định lý 03.10(c), ý chính cuối của mạch (mục 7, lệch 6) |
| 4 | `L03-4-09` | chọn đều: `LẬP-HỆ` cho hàng Nóng nào, hệ cho giá trị nào | kết quả cụ thể | trọng số $\tfrac12\cdot\tfrac12$, $\tfrac12\cdot\tfrac12$, $\tfrac12\cdot1$; hàng $(\tfrac14;\tfrac14)$, $r_{\mathrm N}=-4{,}5$; $v=(\tfrac{24}{17};-\tfrac{84}{17})$, đóng ô "?" (ghi chú: Ví dụ 03.1, lời giải Bài tập 03.3) | lỗi thường gặp: chia lại xác suất để hàng Nóng có tổng 1 (ghi chú diễn giả) |
| 5 | `L03-5-06` | $v_\pi=(3;0)$, $v_{\pi'}=(2;2)$: điều nào đúng | ba phương án | (C) không so sánh được; $v_*\ge(3;2)$ | (A) "$\pi$, vì lớn hơn ở trạng thái đầu": so ở trạng thái xuất phát; (B) "$\pi'$, vì tổng lớn hơn": so bằng tổng (cả hai: câu tự kiểm tra 1 và đoạn sau Định nghĩa 03.13 của ghi chú) |
| 6 | `L03-6-10` | chi phí 13, ứng viên là giá trị luôn nhanh: hành động đạt cực đại ở Nóng | kết quả cụ thể | nhanh, $-23>-\tfrac{70}3$; ở Mát cũng nhanh | — (hiểu nhầm "quá nhiệt luôn tệ nhất" nói ở ghi chú diễn giả) |
| 7 | `L03-7-05` | ba câu tự kiểm tra (hai khái niệm, một vận dụng) | trả lời và nêu kết quả đã dùng | ghi chú diễn giả (NT15) | — |

**Quy ước markup** (`scratchpad/brief-deck-markup.md`, docstring `tools/courses/rl-plan/order_check.py`):

- Mạch 1 `data-mach="mo-dau"`; mạch 2, 3, 5 `data-mach="khai-niem"`, `data-bai-toan="1"`; mạch 4 `data-mach="chinh"`, `data-bai-toan="1"`; mạch 6 `data-mach="cai-tien"`, `data-bai-toan="1"` (có "Câu hỏi:" và "Bài tập: …"; không listing); mạch 7 `data-mach="tong-ket"`.
- Trang `bai-toan`, `vi-du`, `ung-dung` của mạch 1 mang `data-bai-toan="1"`.
- Thuật toán `data-thuat-toan="giai-he"` trên `L03-4-01` (`y-tuong`), `L03-4-02`, `L03-4-03` (`thuat-toan`, `data-vai="chinh"`, mỗi trang có `<pre>`), `L03-4-04` … `L03-4-06` (`chay-tay`, có `.fragment`), `L03-4-07` (`cai-dat`), `L03-4-08` (`danh-gia`), `L03-4-09` (`cau-hoi`), `L03-4-10` (`bai-tap`). Kiểm bằng `order_check.py --lenient`.
- Mã trang `L03-k-mm`, trang tiêu đề mạch `L03-k-00` với `id="mach-k"`, bìa `L03-1-01`. Fragment chỉ thêm, không ẩn; mạch 1 và mạch 7 được hiện dần (NT-RL-15(c)).
- Không ghi "Bước" kèm số, mã trang hay số phút trên mặt trang và ghi chú diễn giả; bảng dùng cột "dòng", không cột "Bước".
- Hình có chữ nhỏ đặt rộng ≥ 900 px CSS; `gridworld-5x5-slide.svg` thay `gridworld-5x5.svg` trên deck.

**Sơ đồ neo (TB2):** `chapter-structure-deck.svg` ở `L03-1-04`, `chapter-structure-summary.svg` ở `L03-7-01` (bốn khối "Giá trị khi biết p" → "Phương trình Bellman kỳ vọng" → "Giải hệ tuyến tính" → "Phương trình Bellman tối ưu"). NT-RL-18 chỉ cho `h2` và `p.strand-keys` trên trang tiêu đề mạch, nên bản thu nhỏ trên trang tiêu đề mạch của dàn ý không dùng (như Bài 02; mục 7, lệch 2).

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề | Chức năng | Đầu vào | Đầu ra | Đóng góp vào câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---|---|
| 1. Mở đầu | `mo-dau` | bìa `L03-1-01` (`#/1`) | khung NT11; bài toán đánh giá chính sách, ví dụ xe đua với năm chính sách, vấn đề trung tâm, ứng dụng có nguồn, câu hỏi | $v_\pi$, $q_\pi$, truy hồi của lợi tức, giá trị bốn chính sách tất định (Bài 02) | chọn đều chưa có giá trị; cách tính của Bài 02 dựa vào cấu trúc riêng | đặt câu hỏi | 9 | 13 |
| 2. Phương trình Bellman kỳ vọng | `khai-niem` | `L03-2-00` (`#/2`) | vấn đề và trực giác (lợi tức tách); một bước từ Mát, sơ đồ cập nhật; tính Markov của phần tương lai; $q_\pi$ theo $v_\pi$, $v_\pi$ theo $q_\pi$; phương trình Bellman cho $v_\pi$, $q_\pi$ | truy hồi $G_t=R_{t+1}+\gamma G_{t+1}$; bảng giá trị của mạch 1 | $3{,}5=2+\tfrac12\cdot3$; $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$; một phương trình mỗi trạng thái | phương trình nối giá trị các trạng thái kề nhau | 11 | 22 |
| 3. Dạng ma trận và nghiệm duy nhất | `khai-niem` | `L03-3-00` (`#/3`) | hệ hai ẩn của $\pi_1$; $P_\pi$, $r_\pi$; dạng ma trận; nghiệm duy nhất, chuỗi Neumann; phản ví dụ $\gamma=1$; câu hỏi về dấu | phương trình Bellman của mạch 2 | $(I-\gamma P_\pi)v=r_\pi$ có đúng một nghiệm khi $\gamma<1$; chuỗi Neumann cho $\pi_1$ ra $(3{,}5;2{,}5)$ | giá trị là nghiệm duy nhất của một hệ tuyến tính | 9 | 18 |
| 4. Đánh giá chính sách bằng giải hệ | `chinh` | `L03-4-00` (`#/4`) | bảng vết khử ẩn trên hệ của $\pi_1$; listing `ĐÁNH-GIÁ-GIẢI-HỆ` với bốn hàm con; chạy tay trên luôn nhanh (đồ thị → ma trận); cài đặt; chi phí; câu hỏi giải hệ của chọn đều; bài tập lưới $5\times5$ | nghiệm duy nhất, chuỗi Neumann của mạch 3 | thuật toán `ĐÁNH-GIÁ-GIẢI-HỆ`; $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$; $q(\mathrm M,\mathrm{ch})=\tfrac23>v(\mathrm M)$; ô "?" của chọn đều $(\tfrac{24}{17};-\tfrac{84}{17})$; $\tfrac23n^3$ phép tính | quy trình tính giá trị cho MDP hữu hạn bất kỳ | 11 | 20 |
| 5. Thứ tự giữa các chính sách và giá trị tối ưu | `khai-niem` | `L03-5-00` (`#/5`) | bảng bốn chính sách; hai chính sách không so sánh được ($\gamma=0$); thứ tự bộ phận; $v_*$, $q_*$; chính sách tối ưu | `ĐÁNH-GIÁ-GIẢI-HỆ` và $q>v$ của mạch 4; giá trị bốn chính sách | $\pi_1$ trội ở $\gamma=\tfrac12$ và $\gamma=0$; $v_*=\sup$ riêng ở từng trạng thái; chính sách tối ưu; vô số chính sách | "chính sách tốt nhất" có nghĩa | 7 | 11 |
| 6. Phương trình Bellman tối ưu | `cai-tien` | `L03-6-00` (`#/6`) | hình vuông chính sách; cực đại thay trung bình; chính sách tham lam; định lý chứng nhận và ý tưởng chứng minh; phương trình cho $q_*$; chứng nhận $\pi_1$; giới hạn; câu hỏi; bài tập 03.8; bài tổng hợp 03.14 có lời giải | $v_*$, thứ tự của mạch 5; nghiệm duy nhất và chuỗi Neumann của mạch 3 | $\pi_1$ tối ưu trên mọi chính sách, $v_*=(3{,}5;2{,}5)$; chi phí 13 đổi chính sách tối ưu; trên MDP trái–phải, chính sách tối ưu đổi tại $\gamma=\tfrac12$ | phương trình xác định giá trị tối ưu và chính sách tối ưu | 14 | 28 |
| 7. Tổng kết | `tong-ket` | `L03-7-00` (`#/7`) | sơ đồ neo cuối; vấn đề trung tâm có điều kiện; bảng kết quả; bảng phương pháp và giới hạn; câu hỏi tự kiểm tra; bài tập về nhà; tài liệu | mạch 1–6 | trả lời câu hỏi trung tâm kèm giới hạn | trả lời | 8 | 8 |
| **Cộng** | | | | | | | **70** | **120** |

**Liên kết giữa các mạch (NT13).** Vòng 2 (toàn bài): đầu ra của mỗi mạch được mạch sau dùng đích danh trên mặt trang, ở câu nối vào (in nghiêng là chữ trên mặt trang):

- **1 → 2.** Bài 02 tính mỗi giá trị bằng một cách riêng; cách tính của $\pi_1$ cần phần thưởng kỳ vọng như nhau ở mọi bước, chọn đều không có cấu trúc nào như vậy. Mạch 1 kết thúc bằng phân phối trạng thái trôi dưới chọn đều (`L03-1-09`); `L03-2-01` mở bằng *"Hệ thức chung, dùng được cho chọn đều."*, nêu trực giác tách lợi tức, rồi kiểm $v_{\pi_1}(\mathrm M)=3{,}5$ bằng một bước ở `L03-2-02`.
- **2 → 3.** `L03-2-10` ra bằng *"Hai trạng thái: hai phương trình, hai ẩn."*; `L03-3-01` mở bằng *"Phương trình Bellman của $\pi_1$ tại hai trạng thái:"* và nêu chọn đều cho hệ cùng dạng, chưa giải được.
- **3 → 4.** Hệ có nghiệm duy nhất; câu nối ra `L03-3-08` nêu giới hạn: còn cần cách giải hệ $n$ ẩn. `L03-4-01` mở bằng *"Nghiệm duy nhất: khử từng ẩn."* và bảng vết khử Gauss trên hệ của $\pi_1$, rồi mạch viết quy trình lập và giải hệ cho MDP bất kỳ, kèm chi phí, và đóng ô "?" của chọn đều ở `L03-4-09`.
- **4 → 5.** `TÍNH-Q` cho $q_{\pi_{\mathrm{nh}}}>v_{\pi_{\mathrm{nh}}}$ ở hai cặp: đổi hành động đầu thì được nhiều hơn. `L03-4-10` ra bằng *"Chưa biết chính sách nào tốt hơn."*; `L03-5-01` mở bằng *"`ĐÁNH-GIÁ-GIẢI-HỆ` cho bốn chính sách:"* và hỏi khi nào một chính sách tốt hơn chính sách khác.
- **5 → 6.** Liệt kê chỉ chạm bốn chính sách tất định; chính sách ngẫu nhiên có vô số. `L03-5-06` ra bằng *"Vô số chính sách, không liệt kê hết."*; `L03-6-01` mở bằng *"Tối ưu: hơn vô số chính sách khác."* (chính sách tối ưu của `L03-5-05`) và báo trước một phép kiểm thay việc giải từng hệ; mạch 6 thay trung bình bằng cực đại để chứng nhận mà không liệt kê.
- **6 → 7.** Phương trình tối ưu có cực đại, nên giải hệ tuyến tính không đủ; bài tổng hợp cuối mạch 6 đã luyện cả hai phương trình trên một MDP khác. `L03-6-13` ra bằng *"Chưa có cách giải phương trình tối ưu."*; `L03-7-01` đặt giới hạn đó thành ô nét đứt "chưa có cách tìm ứng viên" sau khối 4, nhãn mũi tên ghi khối sau dùng gì của khối trước; mạch 7 gom bốn khối thành câu trả lời có điều kiện và nêu giới hạn.

## 3. Mục từng trang

Mỗi mục ghi: dữ liệu markup; mặt trang; số đếm ước lượng; ghi chú diễn giả (ý chính); lý do tồn tại, mục tiêu, liên kết; quyết định so với deck cũ `lecture-03-qua-trinh-quyet-dinh-markov.html` (mã `L03R-…`) và trang nguồn (P1).

### Mạch 1. Mở đầu

`#/1`, `data-mach="mo-dau"`, 9 trang, 13 phút.

**Dòng dẫn (cho người viết, không lên trang):** mạch đặt bài toán đánh giá chính sách khi biết mô hình, trên xe đua của Bài 02, và cho thấy các cách tính của Bài 02 dựa vào cấu trúc riêng của từng chính sách.

**Câu chuyện.** Bài 02 có giá trị của bốn chính sách tất định trên xe đua, mỗi giá trị bằng một cách riêng: chuỗi hình học cho $\pi_1$, liệt kê số bước ở lại Mát cho luôn nhanh. Chính sách chọn đều không có cấu trúc nào như vậy, nên ô của nó còn trống. Bài toán đánh giá chính sách hỏi: khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách bất kỳ. Cùng bài toán có ở quản lý tồn kho và ở chương trình chơi cờ chọn nước bằng nhìn trước một bước với hàm giá trị. Câu hỏi cuối mạch tính phần thưởng kỳ vọng ở bước thứ hai dưới chọn đều: $0$, khác $1{,}5$ của bước đầu, vì phân phối trạng thái đổi theo bước; cách tính của $\pi_1$ cần phần thưởng kỳ vọng như nhau ở mọi bước từ bước 1.

**Thứ tự trên deck:** `L03-1-01` → `L03-1-02` → `L03-1-03` → `L03-1-04` → `L03-1-05` → `L03-1-06` → `L03-1-08` → `L03-1-09` → `L03-1-07` (vòng chấm deck 1: vấn đề trung tâm chuyển về cuối mạch, mã trang giữ nguyên).

#### `L03-1-01` Bìa
- **Dữ liệu:** `data-buoc="bia"`.
- **Mặt trang:**
  - h3 "Học tăng cường · Bài 03"
  - h1 "Phương trình Bellman"
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không tính (bìa).
- **Ghi chú diễn giả:** luận điểm đúng với MDP hữu hạn, chính sách không đổi theo thời gian và $0\le\gamma<1$; viết cho mọi trạng thái, nó thành một hệ phương trình có đúng một nghiệm. Nửa sau của bài thay kỳ vọng theo chính sách bằng cực đại theo hành động để đặc trưng chính sách tốt nhất. (≈ 70 âm tiết)
- **Lý do:** khung NT11, NT-RL-8. **Mục tiêu:** khung. **Liên kết:** → tiên quyết.
- **Quyết định:** sửa `L03R-01-01` (tên bài đổi từ "Quá trình quyết định Markov" thành "Phương trình Bellman", luận điểm mới; phần MDP đã sang Bài 02). Nguồn: deck nguồn tr. 28.
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** bỏ `p.thesis` khỏi mặt trang; ghi chú diễn giả giữ ý của câu cũ, viết thành câu thường.

#### `L03-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`.
- **Mặt trang:**
  - "**Nhắc lại:** (Bài 02)"
  - hiển thị: $$G_t=\tA{R_{t+1}}+\tB{\gamma}\,G_{t+1},\qquad \tD{v_{\tC\pi}}(s)=\mathbb E_{\tC\pi}[G_t\mid S_t=s],\qquad \tD{q_{\tC\pi}}(s,a)=\mathbb E_{\tC\pi}[G_t\mid S_t=s,A_t=a]$$
  - "Kỳ vọng toàn phần:"
  - hiển thị: $$\mathbb E[X]=\sum_y\Pr(Y=y)\,\mathbb E[X\mid Y=y]$$
  - "**Giả thiết:** giả thiết chung là MDP hữu hạn, chính sách dừng (không đổi theo bước) trên trạng thái, $\tB\gamma\in[0,1)$." (hiện dần)
  - chú giải (`.formula-legend`, ngay dưới hiển thị thứ nhất; khóa màu cho cả deck, không nhãn): "thưởng · chiết khấu · chính sách · giá trị" (mỗi từ bọc `span.term-a` … `span.term-d`, tô đúng màu của nó)
- **Số đếm:** 35 (đo; 1 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 1): dòng khóa màu thành chú giải không nhãn ("Màu:" không thuộc bộ nhãn); dòng $r(s,a)$, $p(s'\mid s,a)$ chuyển sang "Dạng khác:" của `L03-2-04`, nơi dùng tới (TB19), vì nó không phải kỳ vọng toàn phần. Vòng 2 (mạch 1; toàn bài S6): kỳ vọng toàn phần có tên và dòng $r(s,a)$, $p(s\'\mid s,a)$ được nhắc lại cho `L03-2-04`, `L03-3-03`; dòng khóa màu thay dòng "Ký hiệu:" (NT25); "$v(\mathrm Q)=0$" thành nhãn ở nút Quá nhiệt của `racing-mdp-deck.svg`, thứ tự $(\mathrm M;\mathrm N)$ thành nhãn ở `matrix-graph-pi1-deck.svg`. Mỗi công thức nội dòng một quan hệ (`INLINEREL`).
- **Ghi chú diễn giả:** truy hồi là Mệnh đề 02.10(a), đúng trên từng quỹ đạo; $v_\pi$ là Định nghĩa 02.14, $q_\pi(s,a)$ ấn định thêm hành động đầu (Định nghĩa 02.15). Kỳ vọng toàn phần dùng với $Y$ nhận hữu hạn giá trị; ở mạch 2, $Y$ là hành động đầu rồi phản hồi đầu. "Giả thiết chung" gồm cả phần thưởng bị chặn và luật của môi trường không đổi theo thời gian; mọi khối kết quả sau ghi lại tên này. Chính sách tất định viết $\pi(s)$. (≈ 100 âm tiết)
- **Lý do:** TB19 (nhắc đúng công thức sắp dùng), TB28 Đ7 (giả thiết chung phát biểu một lần); gộp trang "Ngữ cảnh" của P5. **Mục tiêu:** khung. **Liên kết:** bìa → mục tiêu; kỳ vọng toàn phần dùng ở `L03-2-08`.
- **Quyết định:** sửa `L03R-01-01b`, `L03R-01-01d` (gộp hai trang; nhắc lại các mục của Bài 02 thay cho định nghĩa lại). Công thức nghịch đảo $2\times2$ đặt ở `L03-4-01`, nơi dùng nó (TB19).
- **Vòng chấm deck 1 (2026-12-24):** nhãn "Giả thiết:" mở bằng tên **giả thiết chung**; "chính sách dừng" giải nghĩa ở ghi chú diễn giả. Số đếm sau sửa: 35, trần 40.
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
  - hình: `chapter-structure-deck.svg` (rộng ≥ 900 px): dưới mỗi khối ghi số mạch "1", "2", "3–4", "5–6"; trên mũi tên khối 2 → khối 3 hai nhãn cùng dòng "mỗi trạng thái", "một phương trình"
  - danh sách đánh số 1–7, liên kết `#/k`: "Mở đầu" · "Phương trình Bellman kỳ vọng" · "Dạng ma trận và nghiệm duy nhất" · "Đánh giá chính sách bằng giải hệ" · "Thứ tự giữa các chính sách và giá trị tối ưu" · "Phương trình Bellman tối ưu" · "Tổng kết"
- **Số đếm:** 39 (đo); trần 60. `NOTECOPY` ở tên mạch "Thứ tự giữa các chính sách và giá trị tối ưu" là ngoại lệ theo luật (tên mạch trùng tiêu đề `##` của ghi chú, NT-RL-18; NT28). Vòng 2 (mạch 1, hình D): số mạch dưới mỗi khối, nhãn mũi tên khối 2 → khối 3 (8 âm tiết, tính vào số đếm, khoảng 47/60).
- **Ghi chú diễn giả:** bốn khối của sơ đồ là bốn câu hỏi của bài theo thứ tự phụ thuộc: giá trị khi biết $p$; phương trình nối giá trị các trạng thái kề nhau (mạch 2); hệ tuyến tính và cách giải (mạch 3–4); phương trình cho giá trị tốt nhất (mạch 5–6). Mũi tên chỉ khối sau dùng kết quả của khối trước. (≈ 75 âm tiết)
- **Lý do:** TB2 (sơ đồ neo ở mở đầu). **Mục tiêu:** khung. **Liên kết:** → bài toán.
- **Quyết định:** sửa `L03R-01-02` (bảy mạch mới, sơ đồ neo bốn khối vẽ lại).
#### `L03-1-05` Bài toán: giá trị của một chính sách bất kỳ
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "**Đánh giá chính sách** (policy evaluation): biết $p,\ \tC\pi,\ \tB\gamma$, tính $\tD{v_\pi}$ ở mọi trạng thái."
  - bảng (xe đua; hàng "chọn đều" hiện dần; ô góc trái ghi $\tB\gamma=\tfrac12$):

    | $\tB\gamma=\tfrac12$ | $\tD v(\mathrm M)$ | $\tD v(\mathrm N)$ | Ở Bài 02 |
    |---|---:|---:|---|
    | $\tC{\pi_1}$ | $3{,}5$ | $2{,}5$ | chuỗi hình học |
    | luôn nhanh | $-\tfrac23$ | $-10$ | liệt kê |
    | chọn đều | **?** | **?** | chưa tính được |

- **Số đếm:** 28 (đo; 2 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 1, toàn bài G8): $\gamma=\tfrac12$ lên mặt trang ở ô góc trái của bảng, trước mọi số $3{,}5$, $-\tfrac23$. Câu nối bỏ: cột "Ở Bài 02" đã nói mỗi giá trị có một cách tính riêng (L7: không dùng "mẹo"). Ô bảng ≤ 6 chữ (`CELL6`). $\pi_1$ là ký hiệu của Bài 02 (Ví dụ 02.9); hàng luôn chậm ($v=2$, thưởng 1 mỗi bước) để ở ghi chú diễn giả. Vòng 2 (mạch 1): ba đầu vào $p,\pi,\gamma$ gộp một công thức nội dòng; dòng "Nhắc lại: xe đua, $\gamma=\tfrac12$" không thêm (giữ trần mức nhắm; $\gamma$ đã có ở dòng đầu, $\gamma=\tfrac12$ ở ghi chú diễn giả).
- **Ghi chú diễn giả:** Ví dụ 02.9 dùng chuỗi hình học vì dưới $\pi_1$ xe sang Mát hay Nóng với xác suất $\tfrac12$ dù đang ở đâu; Ví dụ 02.10 liệt kê số bước ở lại Mát (ô "liệt kê") vì mọi quỹ đạo của luôn nhanh chỉ khác nhau ở một số nguyên ngẫu nhiên. Dưới chọn đều, từ Mát xe sang Nóng với xác suất $\tfrac14$, từ Nóng quá nhiệt với xác suất $\tfrac12$; phân phối của trạng thái đổi sau mỗi bước, số bước trước khi kết thúc cũng ngẫu nhiên. Luôn chậm có $v=2$ vì mỗi bước thưởng 1. Đây là bài toán dự đoán của Nhận xét 02.17 khi biết đúng $p$. (≈ 130 âm tiết)
- **Lý do:** bước 1 của NT-RL-14; TB3 (bảng nhỏ cho thấy giới hạn của công cụ cũ). **Mục tiêu:** 1, 3. **Liên kết:** ← mục tiêu; → ví dụ đặt tên năm chính sách.
- **Quyết định:** thêm (deck cũ đặt bài toán đánh giá chính sách ở `L03R-06-01`, giữa bài; nay lên mạch mở đầu theo NT-RL-14). Nguồn: ghi chú §1.
- **Vòng chấm deck 1 (2026-12-24):** cột "Ở Bài 02": "liệt kê: Nóng kết thúc", "đường đi quay lại Mát". Số đếm sau sửa: 33, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** ô cột "Ở Bài 02": "liệt kê: hết lượt sau Nóng", "Nóng quay về Mát". Số đếm sau sửa: 33, trần 40.
- **Vòng chấm deck 3 (2026-12-24):** ô "Ở Bài 02" của luôn nhanh: "liệt kê: Mát…Mát, Nóng, hết" (mọi đường đi một dạng; cạnh "Nóng quay về Mát" cho lý do liệt kê hỏng). Số đếm sau sửa: 32, trần 40.
#### `L03-1-06` Ví dụ: xe đua và bốn chính sách
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - hình: `racing-mdp-deck.svg` (cột trái, khoảng 60% bề rộng; bảng ở cột phải; `figure.trace-stack`: `-base`, `-l1`); nhãn "v = 0" ở nút Quá nhiệt; lớp `-l1` (hiện dần) tô cạnh chậm Nóng → Mát, nhãn "quay lại Mát"
  - bảng:

    |  | Mát | Nóng |
    |---|---|---|
    | $\tC{\pi_1}$ | nhanh | chậm |
    | $\tC{\pi_{\mathrm{ch}}}$, luôn chậm | chậm | chậm |
    | $\tC{\pi_{\mathrm{nh}}}$, luôn nhanh | nhanh | nhanh |
    | $\tC{\pi_2}$ | chậm | nhanh |
    | $\tC{\pi_{\mathrm{deu}}}$, chọn đều | mỗi hành động ½ | mỗi hành động ½ |

  - nguồn: "Theo CS188 (Klein và Abbeel)."
- **Số đếm:** 29 (đo; 0 ký hiệu nội dòng); trần 30 (trang có hình). Câu nối bỏ (câu điện tín, L8): tiêu đề đã nêu xe đua và năm chính sách. Năm tên chính sách là một phần tử mới (bảng tên), ngoại lệ TB24 ghi ở mục 7. Ký hiệu $\mathrm M,\mathrm N,\mathrm Q$ có sẵn trên hình ("Mát (M)", "Nóng (N)", "Quá nhiệt (Q)"). Vòng 2 (mạch 1, hình C): nhãn "v = 0" ở Quá nhiệt (thay dòng "Ký hiệu:" của `L03-1-02`); lớp hiện dần tô cạnh chậm Nóng → Mát cho thấy vòng Mát → Nóng → Mát; ô "mỗi hành động ½" đúng chữ của ghi chú.
- **Ghi chú diễn giả:** nhắc sáu dòng hàm động lực theo cạnh của hình: Mát–chậm về Mát, thưởng 1; Mát–nhanh về Mát hay sang Nóng, mỗi nhánh $\tfrac12$, thưởng 2; Nóng–chậm về Mát hay ở lại Nóng, mỗi nhánh $\tfrac12$, thưởng 1; Nóng–nhanh vào Quá nhiệt, thưởng $-10$, kết thúc. $\gamma=\tfrac12$ trong cả bài, trừ mạch 5 ($\gamma=0$) và các dòng kết quả. $\pi_2$ là $\pi'$ của Bài tập 02.7; "đều" nghĩa là chọn mỗi hành động với xác suất $\tfrac12$. Xe đua theo bài giảng MDP của CS188 (Klein và Abbeel, UC Berkeley); học phần thêm hai điểm: Nóng–nhanh nhận $-10$, Quá nhiệt kết thúc. (≈ 140 âm tiết)
- **Lý do:** bước 2 của NT-RL-14, TB24 (dựng ví dụ trước khi tính), TB25 (một ví dụ chung). **Mục tiêu:** 1–5 (dựng ví dụ). **Liên kết:** ← bảng "?"; → câu hỏi trung tâm.
- **Quyết định:** thêm (thay robot thu gom lon `L03R-01-03` bằng xe đua của Bài 02). Nguồn: deck nguồn tr. 51, 54–55.
- **Vòng chấm deck 1 (2026-12-24):** tiêu đề "bốn chính sách"; bỏ dòng $\pi_2$ khỏi bảng (chuyển ghi chú diễn giả, cùng câu $\gamma$ của báo cáo chính xác và lý do cạnh vàng); alt của lớp `-l1` theo nhãn mới. Số đếm sau sửa: 23, trần 30.
#### `L03-1-08` Ứng dụng: đánh giá quy tắc đặt hàng và nước đi backgammon
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - bảng (ô ≤ 6 chữ):

    |  | Tồn kho (Szepesvári, 2010) | Backgammon (Bertsekas, 2020) |
    |---|---|---|
    | Trạng thái | hàng tồn | thế cờ |
    | Chính sách | quy tắc đặt hàng cố định | chọn nước theo mạng |
    | Thưởng | lãi | thắng, thua |
    | Nhìn trước | lãi nay, giá trị mai | thắng thua, giá trị thế kế |

- **Số đếm:** 40 (đo; 0 ký hiệu nội dòng); trần 40. Câu nối bỏ: tiêu đề đã nêu hai ứng dụng. Nguồn của mỗi ứng dụng ở đầu cột (bước 3 của NT-RL-14 đòi ứng dụng có nguồn; vòng 1, mạch 1 và toàn bài D4), không ở chân trang; số mục ở ghi chú diễn giả và `L03-7-07`. Hàng "Chính sách" nêu quy tắc cố định được đánh giá. Vòng 2 (mạch 1): ô "Nhìn trước" của backgammon cùng khuôn hai phần với cột tồn kho (thắng thua, giá trị thế kế), đúng câu của ghi chú.
- **Ghi chú diễn giả:** hai hệ thống thật có cùng bài toán. Tồn kho theo Szepesvári (2010), §2.2: trạng thái là lượng hàng tồn mỗi tối, thưởng là lãi trong ngày; nhu cầu các ngày độc lập, cùng phân phối, nên lượng hàng ngày mai chỉ phụ thuộc lượng hàng hôm nay, lượng đặt và nhu cầu; với một quy tắc đặt hàng cố định, đó là bài toán đánh giá chính sách. Backgammon theo Bertsekas (2020), §1.1: chương trình của Tesauro dùng mạng nơ-ron cho giá trị thế cờ và nhìn trước một hoặc hai nước; AlphaZero cũng chọn nước bằng tìm kiếm nhìn trước với mạng giá trị đã huấn luyện. Hai hàm giá trị ở đây là xấp xỉ học được, không phải nghiệm đúng. (≈ 140 âm tiết)
- **Lý do:** bước 3 của NT-RL-14 (ứng dụng có nguồn; mỗi ứng dụng một cột: trạng thái, chính sách cố định, thưởng, quan hệ nhìn trước một bước). **Mục tiêu:** 1. **Liên kết:** ← câu hỏi trung tâm; → câu hỏi cuối mạch.
- **Quyết định:** thêm. Lệch dàn ý: dàn ý có hai trang ứng dụng; storyboard gộp thành một bảng hai cột, dành trang cho listing hai trang ở mạch 4 (mục 7, lệch 4). Hàng "Nhìn trước" không dùng tên "phương trình Bellman" vì thuật ngữ được dạy ở `L03-2-07` (TB11).
- **Vòng chấm deck 1 (2026-12-24):** bảng hai cột thay bằng hình `applications-lookahead-deck.svg` và dòng nguồn "Theo Szepesvári (2010), §2.2 và Bertsekas (2020), §1.1."; tiêu đề mới. Số đếm sau sửa: 8, trần 30.
#### `L03-1-09` Câu hỏi: vì sao cách tính của Bài 02 không đủ
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp (câu hỏi kiêm câu nối): "**Câu hỏi:** Dưới chọn đều, xuất phát ở Mát, $\mathbb E[\tA{R_2}]$ bằng bao nhiêu?"
  - hình (hiện dần cùng lời giải): `state-dist-steps.svg` (rộng ≥ 900 px): hai hàng thanh xếp chồng theo bước 0, 1, 2; hàng "$\pi_1$": (M 1) → (M ½, N ½) → (M ½, N ½), dưới mỗi thanh thưởng kỳ vọng kế 2; 1,5; 1,5; hàng "chọn đều": (M 1) → (M ¾, N ¼) → (M ⅝, N ¼, Q ⅛), dưới thanh 1,5; 0; −0,19; giữa cột 0 và 1 của hàng chọn đều hai mũi tên "chậm ½ → M", "nhanh ½ → chia đôi"; chú thích góc ba nhãn "chọn đều, một bước:", "Mát: 1,5", "Nóng: −4,5"; ba màu M, N, Q như `racing-mdp.svg`, kèm chữ; nhãn ≤ 5 âm tiết
  - "**Lời giải:**" (hiện dần)
  - hiển thị (hiện dần): $$\mathbb E[\tA{R_2}]=\underbrace{\tfrac34}_{\Pr(S_1=\mathrm M)}\cdot\underbrace{\tA{1{,}5}}_{\mathbb E[R_2\mid S_1=\mathrm M]}+\underbrace{\tfrac14}_{\Pr(S_1=\mathrm N)}\cdot\underbrace{(\tA{-4{,}5})}_{\mathbb E[R_2\mid S_1=\mathrm N]}=0$$
  - "**Kết luận:** chuỗi hình học cần thưởng kỳ vọng không đổi theo bước." (hiện dần)
- **Số đếm:** 28 (đo; 1 ký hiệu nội dòng); trần 30 (có hình). Vòng 3 (mạch 1): "Kết luận:" nêu tên cách tính bị bác bỏ, khớp tiêu đề; hai thừa số $\mathbb E[R_2\mid S_1=\cdot]$ có nhãn, nên phép tính khớp từng số hạng với kỳ vọng toàn phần của `L03-1-02`; vế $\mathbb E[R_3]$ rời khỏi hiển thị vì hình đã ghi số đó; nhãn hình theo bản đã vẽ (danh sách hình deck v3). Vòng 2 (mạch 1, toàn bài M1/S1): phép so $\mathbb E[R_2]\ne\mathbb E[R_1]$ cũng đúng dưới $\pi_1$ ($1{,}5\ne2$), nên lý do đổi thành "phân phối giữ hay trôi": hình hai hàng cho thấy dưới $\pi_1$ thưởng kỳ vọng $1{,}5$ từ bước hai, dưới chọn đều $1{,}5;0;-\tfrac3{16}$; nhãn $\Pr(S_1=\cdot)$ cho thấy đây là kỳ vọng toàn phần của `L03-1-02`. Số đã kiểm: $\tfrac58\cdot1{,}5+\tfrac14\cdot(-4{,}5)=-\tfrac3{16}$. Câu hỏi kết quả cụ thể trên chọn đều, câu tự kiểm tra 1 của ghi chú §1.1 (vòng 1: mạch 1, toàn bài G4); thay câu về luôn nhanh, vì ô "?" của bài toán là của chọn đều.
- **Ghi chú diễn giả:** câu này là câu tự kiểm tra 1 của ghi chú §1.1. Bước đầu, $\mathbb E[R_1]=\tfrac12\cdot1+\tfrac12\cdot2=1{,}5$. Sau một bước, xe ở Mát với xác suất $\tfrac12+\tfrac14=\tfrac34$, ở Nóng với xác suất $\tfrac14$. Ở Nóng, phần thưởng kỳ vọng một bước là $\tfrac12\cdot1+\tfrac12\cdot(-10)=-4{,}5$, nên $\mathbb E[R_2]=0$. Cách tính của $\pi_1$ ở Bài 02 cần phần thưởng kỳ vọng như nhau ở mọi bước từ bước 1; dưới chọn đều, phân phối của trạng thái đổi sau mỗi bước, nên phần thưởng kỳ vọng đổi theo bước và cần một hệ thức đúng cho mọi chính sách. Luôn nhanh cũng vậy: phần thưởng kỳ vọng ở bước $k\ge1$ là $-8\cdot(\tfrac12)^k$. (≈ 140 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch; câu nối ra. **Mục tiêu:** 1. **Liên kết:** ← ứng dụng; → mạch 2.
- **Quyết định:** thêm (dàn ý mạch 1 trang 10; nhầm lẫn thật: câu tự kiểm tra 3 của Bài 02 §5).
**Thời lượng mạch 1:** bìa 0,5; tiên quyết 1,5; mục tiêu 1; nội dung 1; bài toán 2; ví dụ 2; vấn đề 1; ứng dụng 2; câu hỏi 2 → 13 phút.
- **Vòng chấm deck 1 (2026-12-24):** "Lời giải: $Y=S_1$:"; dòng kết luận ở hiện dần thứ hai; chuỗi tính chuyển ghi chú diễn giả (công thức hiển thị tràn khung, bác). Số đếm sau sửa: 30, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** câu hỏi rút gọn; "Kết luận: cộng chuỗi cần thưởng kỳ vọng không đổi; liệt kê cần Nóng không về Mát." Số đếm sau sửa: 30, trần 30.
- **Vòng chấm deck 3 (2026-12-24):** hình tách lớp `state-dist-steps-base.svg` (hiện từ đầu: phân phối, "không đổi", đường tính 3,5) và `-l1.svg` (hiện dần 1 cùng Lời giải: 0, −3/16, "trôi", "v(M) = ?"); câu hỏi không còn lộ đáp số. Số đếm sau sửa: 29, trần 30.

#### `L03-1-07` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách?"
- **Số đếm:** 18 (đo); trần 40. `NOTECOPY` theo luật (NT11 đòi chép đúng câu hỏi trung tâm của ghi chú; NT28).
- **Ghi chú diễn giả (câu trả lời có điều kiện theo mạch, NT11):** mạch 2: giá trị thỏa phương trình Bellman kỳ vọng, nhờ tính Markov và tính dừng của chính sách. Mạch 3: với $\gamma<1$, các phương trình đó là một hệ tuyến tính có đúng một nghiệm. Mạch 4: giải hệ tốn khoảng $\tfrac23n^3$ phép tính và cần $p$. Mạch 5: so sánh chính sách ở từng trạng thái cho giá trị tối ưu. Mạch 6: phương trình Bellman tối ưu chứng nhận chính sách tối ưu nhưng không còn tuyến tính. (≈ 110 âm tiết)
- **Lý do:** NT11, TB20 (đứng ngay sau ví dụ mở bài). **Mục tiêu:** khung. **Liên kết:** ← ví dụ; → ứng dụng.
- **Quyết định:** sửa `L03R-01-02b` (câu hỏi mới của ghi chú). Lệch dàn ý: dàn ý đặt trang này trước bài toán; storyboard đặt sau ví dụ theo TB19, TB20 (mục 7, lệch 3).

### Mạch 2. Phương trình Bellman kỳ vọng

`#/2`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 11 trang, 22 phút. Ghi chú `## 2.`.

**Dòng dẫn (cho người viết, không lên trang):** từ một bước trên xe đua, mạch dựng hai hệ thức giữa $v_\pi$ và $q_\pi$, ghép thành phương trình Bellman kỳ vọng và chỉ ra chỗ dùng tính Markov.

**Câu chuyện.** Chọn đều cần một hệ thức chung. Lợi tức là phần thưởng đầu cộng $\gamma$ lần lợi tức từ bước sau; nếu kỳ vọng của phần sau là giá trị của trạng thái kế, thì giá trị tách như lợi tức, và $3{,}5$ ở Mát dưới $\pi_1$ được kiểm bằng một dòng trên cây một bước, tức sơ đồ cập nhật. Phép tính đó gồm ba việc, ba nhãn trên cây: tách lợi tức, lấy kỳ vọng theo tầng hành động rồi tầng phản hồi, và thay kỳ vọng của phần sau bằng $v_\pi(s')$, việc cần tính Markov và tính dừng. Ấn định hành động đầu cho $q_\pi$ theo $v_\pi$; lấy trung bình theo $\pi$ cho $v_\pi$ theo $q_\pi$; ghép hai hệ thức cho phương trình Bellman kỳ vọng. Mỗi trạng thái có một phương trình, nhưng mọi giá trị trong đó đều chưa biết.

**Thứ tự trên deck:** `L03-2-00` → `L03-2-01` → … → `L03-2-10`.

**Chu trình TB27:** bài toán và trực quan (`L03-2-01`: câu nối, lợi tức tách, dòng "Trực quan.") → ví dụ có số (`L03-2-02`, cây có ba nhãn) → kết quả (`L03-2-03`, `L03-2-04`, `L03-2-06`, `L03-2-07`, `L03-2-09`) → ví dụ tiếp nối (`L03-2-05`; dòng thay số `L03-2-06`, `L03-2-07`) → kiểm tra (`L03-2-08`, `L03-2-10`). Định nghĩa: không áp dụng ($v_\pi$, $q_\pi$ có từ Bài 02). Từ ví dụ sang công thức: hai tầng của cây thành hai tổng $\sum_a\pi(a\mid s)$ và $\sum_{s',r}p(s',r\mid s,a)$; mỗi lá $r+\gamma v_\pi(s')$ thành số hạng trong ngoặc.

#### `L03-2-00` Phương trình Bellman kỳ vọng (điểm vào mạch 2)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-2"`.
- **Mặt trang:** `span.strand-number` "2."; h2 "Phương trình Bellman kỳ vọng"; `p.strand-keys` "tính Markov của phần tương lai · giá trị hành động qua giá trị trạng thái kế · giá trị trạng thái như kỳ vọng của giá trị hành động · phương trình Bellman kỳ vọng cho $v_\pi$ và $q_\pi$ · chỗ dùng tính dừng của chính sách".
- **Số đếm:** không tính (trang tiêu đề mạch).
- **Ghi chú diễn giả:** ý chính của mạch: giá trị của một trạng thái bằng kỳ vọng của phần thưởng một bước cộng giá trị chiết khấu của trạng thái kế. Thừa hưởng: truy hồi của lợi tức và bảng giá trị của mạch 1. Việc của mạch: tách giá trị theo cùng cách tách lợi tức. Đầu ra: một phương trình cho mỗi trạng thái. (≈ 70 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← câu hỏi `L03-1-09`; → vấn đề `L03-2-01`.
- **Quyết định:** sửa trang tiêu đề mạch 5 của deck cũ (`L03R-05-00`, "Phương trình Bellman kỳ vọng"); bỏ dòng dẫn và mã chữ cái.
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "tính Markov của phần tương lai · $q_\pi$ theo $v_\pi$ · $v_\pi$ theo $q_\pi$ · phương trình Bellman · sơ đồ cập nhật".

#### `L03-2-01` Vấn đề: giá trị qua một bước
- **Dữ liệu:** `data-buoc="bai-toan"`.
- **Mặt trang:**
  - câu nối: "Chọn đều còn ô "?": cần hệ thức chung."
  - hình: `return-split-deck.svg` (rộng ≥ 900 px): dòng thời gian $R_{t+1}, R_{t+2},\dots$; ngoặc trên ghi $G_t$, ngoặc dưới ghi $\gamma G_{t+1}$; đoạn bên trái ghi "lịch sử $H_t$"; mũi tên từ ngoặc dưới tới ô "kỳ vọng $=v(S_{t+1})$?". Nhãn ≤ 5 âm tiết.
  - "**Trực quan.** Phần sau chỉ phụ thuộc trạng thái kế thì giá trị tách được như lợi tức." (hiện dần)
- **Số đếm:** 26 (đo; 0 ký hiệu nội dòng); trần 30 (có hình). Vòng 3 (mạch 2, mục 4): câu nối nêu lý do của mạch ngay trên trang mở mạch (ô "?" của chọn đều). Vòng 2 (mạch 2, đề xuất 1; Mạch dẫn dắt 7,5): vấn đề và trực giác đứng trước ví dụ có số; câu nối gọi đích danh chọn đều, ô "?" của mạch 1; ký hiệu $H_t$ có nhãn trên hình trước khi bổ đề `L03-2-03` dùng nó.
- **Ghi chú diễn giả:** mạch 1 cho thấy dưới chọn đều phân phối trạng thái đổi theo bước, nên không cộng được một chuỗi hình học. Ta tìm một hệ thức đúng cho mọi chính sách. Hình là Mệnh đề 02.10(a): ngoặc dưới ôm đúng các số hạng của $G_{t+1}$, mỗi số hạng mang thêm một thừa số $\gamma$; đẳng thức đúng trên mọi quỹ đạo, chưa cần xác suất. Dòng trực quan nói điều kiện để làm như vậy: khi biết cả lịch sử, kỳ vọng của phần sau vẫn chỉ cần trạng thái kế; khi đó giá trị bằng phần thưởng một bước cộng $\gamma$ lần giá trị của trạng thái kế. Trang sau thử điều này trên xe đua. (≈ 130 âm tiết)
- **Lý do:** bài toán và trực quan của TB27 (vấn đề → trực giác trước ví dụ có số). **Mục tiêu:** 1. **Liên kết:** ← tiêu đề mạch, câu hỏi `L03-1-09`; → ví dụ một bước.
- **Quyết định:** sửa nhóm `L03R-05-…` (trang "tách lợi tức" của deck cũ; vòng 2 đổi chỗ với ví dụ).
#### `L03-2-02` Ví dụ: một bước từ Mát dưới $\pi_1$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "**Nhắc lại:** $\tD{v_{\pi_1}}=(3{,}5;\,2{,}5)$ và $\tB\gamma=\tfrac12$."
  - hình: `one-step-tree-deck.svg` (cột trái, khoảng 60%; `figure.trace-stack`: `-base`, rồi `-l1` ①, `-l2` ②, `-l3` ③, mỗi lớp một fragment): cây một bước từ Mát, nhánh chậm mờ; nhãn đề hình "**sơ đồ cập nhật** (backup diagram)"; ba nhãn đánh số trên hình, hiện dần cùng ba dòng tính: ① "tách lợi tức" trên đường từ gốc tới lá; ② "trung bình $\pi$, $p$" cạnh hai tầng cạnh; ③ "thay bằng $v(s')$" dưới mỗi lá, kèm tam giác xám "tương lai" thu về số $3{,}5$ hoặc $2{,}5$. Nhãn số ≤ 5 âm tiết.
  - hiển thị (hiện dần, ba dòng trong `aligned`): $$\begin{aligned}\tD{v_{\pi_1}}(\mathrm M)&\overset{?}{=}\underbrace{\tfrac12}_{p}\bigl[\tA2+\underbrace{\tB{\tfrac12}}_{\gamma}\cdot\tD{3{,}5}\bigr]+\tfrac12\bigl[\tA2+\tB{\tfrac12}\cdot\tD{2{,}5}\bigr]\\&=\tA2+\tB{\tfrac12}\bigl(\tfrac12\cdot\tD{3{,}5}+\tfrac12\cdot\tD{2{,}5}\bigr)\\&=\tA2+\tB{\tfrac12}\cdot3=\tD{3{,}5}\end{aligned}$$
  - "**Kết luận:** vế phải bằng $\tD{v_{\pi_1}}(\mathrm M)$, không cần chuỗi hình học." (hiện dần)
- **Số đếm:** 16 (đo; 3 ký hiệu nội dòng); trần 30 (có hình). Vòng 3 (mạch 2, mục 6): hai số $\tfrac12$ khác nghĩa ở dòng tính đầu có nhãn chữ $p$, $\gamma$ (NT25). Vòng 2 (mạch 2, đề xuất 1): danh sách "ba việc" của bản trước thành ba nhãn đánh số trên cây (một quá trình được vẽ, NT30); tên "sơ đồ cập nhật" đặt ở đây, trên cây đầu tiên của bài, nên `L03-2-09` chỉ còn một phần tử mới (hết ngoại lệ TB11). Câu nối bỏ: tiêu đề nêu ví dụ.
- **Ghi chú diễn giả:** đọc cây từ gốc. Ở Mát, $\pi_1$ chọn nhanh với xác suất 1, nhánh chậm mờ. Nhánh nhanh có hai phản hồi, mỗi phản hồi xác suất $\tfrac12$, thưởng 2, tới Mát hoặc Nóng. Ba nhãn là ba việc: tách lợi tức, đúng trên từng quỹ đạo; lấy kỳ vọng theo tầng hành động với trọng số $\pi(a\mid s)$ rồi tầng phản hồi với trọng số $p(s',r\mid s,a)$ (Bổ đề 03.1); thay kỳ vọng của phần sau bằng $v_{\pi_1}(s')$. Việc thứ ba không hiển nhiên: kỳ vọng ở dòng đầu lấy điều kiện theo cả lịch sử, còn $v_\pi(s')$ chỉ biết trạng thái; mạch này chứng minh điều đó. Kiểu cây này gọi là sơ đồ cập nhật: gốc là trung bình có trọng số của các lá. Tại Nóng, cùng cách cho $1+\tfrac12\cdot3=2{,}5$ (Ví dụ 03.2). (≈ 190 âm tiết)
- **Lý do:** ví dụ có số của TB27 trên ví dụ chung; ví dụ duy nhất của mạch (NT23), phần một. Trang là **lộ trình chứng minh** của `L03-2-03`, `L03-2-04` (TB28, M10): ba nhãn ứng với các dòng ①, ②a–②b, ③ của `L03-2-08`. **Mục tiêu:** 1. **Liên kết:** ← vấn đề `L03-2-01`; → bổ đề cho việc thứ ba.
- **Quyết định:** thêm (thay cây một bước của robot pin thấp trong nhóm `L03R-05-…` bằng xe đua; gộp trang "hai tầng kỳ vọng" của deck cũ thành ba nhãn trên cây). Nguồn: deck nguồn tr. 44–45 (cây nhìn trước), 56–57.
- **Vòng chấm deck 1 (2026-12-24):** dấu ngoặc dưới $\pi\cdot p$ và ③; "Kết luận: vế phải khớp $v_{\pi_1}(\mathrm M)$; chỗ thay ③ còn cần lý do." Số đếm sau sửa: 18, trần 30.
#### `L03-2-03` Bổ đề: tính Markov của phần tương lai
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - hình: `two-histories.svg` (cột phải, khoảng 40%): hai lịch sử $(\mathrm M,\mathrm{nh},2,\mathrm M)$ và $(\mathrm N,\mathrm{ch},1,\mathrm M)$ cùng dồn về một nút Mát; từ Mát ra một hình nón "tương lai" dùng chung, nhãn "cùng $p$, cùng $\pi_1$"; bên phải ghi "kỳ vọng 3,5" cho cả hai. Nhãn ≤ 5 âm tiết.
  - "**Bổ đề.** Giả thiết chung; lịch sử $h_t$ có xác suất dương, kết thúc ở $s$."
  - "Từ bước này, theo $\tC\pi$:"
  - hiển thị: $$\mathbb E\bigl[G_t\mid H_t=h_t\bigr]=\tD{v_\pi}(s)$$
  - "Ấn định hành động đầu, rồi theo $\tC\pi$:"
  - hiển thị: $$\mathbb E\bigl[G_t\mid H_t=h_t,\,A_t=a\bigr]=\tD{q_\pi}(s,a)$$
- **Số đếm:** 29 (đo; 4 ký hiệu nội dòng); trần 30 (có hình). Vòng 2 (mạch 2, đề xuất 2): hình "hai lịch sử, một tương lai" trả lời vì sao lịch sử không thêm thông tin, có số $3{,}5$ cho bổ đề; "Từ bước này" thay "Từ đó" để khỏi đọc thành "do đó". Điều kiện của hai đẳng thức ở mặt trang (vòng 1, mạch 2); "lịch sử $h_t$" đặt tên ngay chỗ dùng (L13). Bốn ký hiệu nội dòng (luật cố định); "cặp $(h_t,a)$ có xác suất dương" ở ghi chú diễn giả. Dòng "Ý nghĩa:" có số ở ghi chú diễn giả: bổ đề là kết quả phụ (NT6), lộ trình chứng minh ở `L03-2-02`.
- **Ghi chú diễn giả:** việc thứ ba cần bỏ lịch sử. Một cách trực quan, từ $s$ quá trình bắt đầu lại với cùng $p$ và cùng chính sách. Đây là phần (b) và (d) của Bổ đề 03.2; ghi chú phát biểu đủ bốn phần. Đẳng thức thứ hai ấn định hành động đầu $a$, cặp $(h_t,a)$ có xác suất dương, và tác tử theo $\pi$ từ bước $t+1$. Vì sao đúng: xác suất của $K$ bước kế, khi biết lịch sử, là tích xen kẽ các thừa số $\pi(a\mid s)$ và $p(s',r\mid s,a)$; tích chỉ chứa trạng thái hiện tại của từng bước nhờ tính Markov, và chứa cùng hàm $\pi$, cùng hàm $p$ ở mọi bước nhờ tính dừng. Phần đuôi sau $K$ bước nhỏ hơn $\gamma^KR_{\max}/(1-\gamma)$. Ý nghĩa: trên xe đua, lịch sử (Mát, nhanh, 2, Mát) cho kỳ vọng $3{,}5$, đúng giả định của ví dụ. (≈ 180 âm tiết)
- **Lý do:** kết quả của TB27, bước then chốt của mục tiêu 2 (chỗ dùng tính Markov và tính dừng; báo cáo nguồn mục 6.1: deck nguồn tr. 44 bỏ qua bước này). **Mục tiêu:** 1 (dòng 1). **Liên kết:** ← ví dụ có ba nhãn `L03-2-02`; → hệ thức thứ nhất.
- **Quyết định:** sửa trang bổ đề tính Markov của nhóm `L03R-05-…` (chỉ phát biểu (b), (d); bỏ nhãn "Điều kiện áp dụng." theo GC-RL-7).
- **Vòng chấm deck 2 (2026-12-24):** ghi chú diễn giả: "nhỏ hơn" thành "có trị tuyệt đối không vượt quá" (báo cáo chính xác v2). Số đếm sau sửa: 29, trần 30.
#### `L03-2-04` Mệnh đề: $q_\pi$ theo $v_\pi$
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Mệnh đề.** Giả thiết chung; với mọi cặp $(s,a)$:"
  - hiển thị: $$\tD{q_\pi}(s,a)=\sum_{s',r}\underbrace{p(s',r\mid s,a)}_{(2)}\bigl[\underbrace{\tA r}_{(3)}+\underbrace{\tB\gamma\,\tD{v_\pi}(s')}_{(4)}\bigr]$$
  - chú giải: "(2) phản hồi · (3) thưởng · (4) giá trị kế, chiết khấu"
  - "**Dạng khác:**" (hiện dần)
  - hiển thị (hiện dần; `aligned`, hai dòng): $$\begin{aligned}\tD{q_\pi}(s,a)&=\underbrace{\tA{r(s,a)}}_{(3)}+\underbrace{\tB\gamma\sum_{s'}p(s'\mid s,a)\,\tD{v_\pi}(s')}_{(4)}\\\tA{r(s,a)}&=\sum_{s',r}\tA r\,p(s',r\mid s,a),\qquad p(s'\mid s,a)=\sum_r p(s',r\mid s,a)\end{aligned}$$
  - "**Trực quan.** $\tB\gamma=0$: chỉ còn thưởng một bước." (hiện dần)
- **Số đếm:** 30 (đo; 2 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 1): dòng định nghĩa $r(s,a)$, $p(s'\mid s,a)$ chuyển từ `L03-1-02` về đây, nơi dùng tới (TB19); vẫn hai công thức hiển thị. Nhãn (2)–(4) cùng bộ số với định lý `L03-2-07`, nên phép thế ở định lý đúng theo chữ (vòng 1, mạch 2); dạng có $r(s,a)$ ở dòng "Dạng khác:" cho mạch 3. Vòng 2 (mạch 2, đề xuất 7): dòng "Dạng khác:" có nhãn (3), (4), để $r(s,a)$ hiện ra là (3) sau khi lấy trung bình ($r(s,a)$ được nhắc ở `L03-1-02`).
- **Ghi chú diễn giả:** hệ thức ấn định hành động đầu; phần sau theo $\pi$. Dòng "Trực quan.": khi $\gamma=0$ chỉ còn phần thưởng một bước. Mệnh đề đúng cả khi $\pi(a\mid s)=0$: hành động đầu do ta ấn định, chính sách chỉ có mặt qua $v_\pi(s')$ từ bước sau. Chứng minh ba dòng theo đúng ba việc: tách lợi tức; kỳ vọng theo tầng phản hồi, phần thưởng đi ra ngoài; bổ đề vừa rồi thay kỳ vọng của phần sau bằng $v_\pi(s')$. Dạng có $r(s,a)$ gom tổng theo phần thưởng; trạng thái kết thúc có giá trị 0 nên bỏ khỏi tổng (Mệnh đề 03.3). (≈ 110 âm tiết)
- **Lý do:** hệ thức thứ nhất (công thức trung tâm phụ của mạch, NT31: ba nhãn, chú giải, dòng "Trực quan."; dòng thay số ở trang kế). Chứng minh: lộ trình ở `L03-2-02`, ba dòng ở ghi chú diễn giả (TB28). **Mục tiêu:** 1. **Liên kết:** ← bổ đề; → ví dụ đổi hành động đầu.
- **Quyết định:** sửa trang "$q_\pi$ theo $v_\pi$" của nhóm `L03R-05-…` (thêm `\underbrace`, chú giải).
- **Vòng chấm deck 1 (2026-12-24):** bỏ "Dạng khác" và "với mọi cặp $(s,a)$" (lên ghi chú diễn giả); Trực quan "Ấn định $a$, rồi theo $\pi$: tương lai là $v_\pi(s')$." Số đếm sau sửa: 28, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** hình mới `q-backup-general-deck.svg` (`short-m`) trên dòng Trực quan; Trực quan thêm "(bổ đề)". Số đếm sau sửa: 30, trần 30.
#### `L03-2-05` Ví dụ: giá trị hai hành động ở Mát dưới $\pi_1$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Bước đầu chậm ở Mát, sau đó theo $\tC{\pi_1}$."
  - hình: `one-step-tree-slow-deck.svg`
  - hiển thị (hiện dần): $$\tD{q_{\pi_1}}(\mathrm M,\mathrm{ch})=\tA1+\tB{\tfrac12}\cdot\tD{3{,}5}=2{,}75$$
  - "Bài 02 cộng cả một chuỗi để ra cùng số." (hiện dần)
  - "Nhanh ở Nóng: $\tD{q_{\pi_1}}(\mathrm N,\mathrm{nh})=\tA{-10}+\tB{\tfrac12}\cdot\tD v(\mathrm Q)=-10$." (hiện dần)
- **Số đếm:** 23 (đo; 2 ký hiệu nội dòng); trần 30 (có hình). Vòng 2: dòng Nóng viết $v(\mathrm Q)$ thay số 0 (mạch 2, đề xuất 7).
- **Ghi chú diễn giả:** tầng hành động chỉ còn nhánh chậm, được ấn định, nên không có trọng số $\pi_1$. Lá duy nhất: thưởng 1, về Mát, giá trị $3{,}5$. Ví dụ 02.11 cộng chuỗi phần thưởng kỳ vọng $1, 2, 1{,}5, 1{,}5, \dots$ để ra $2{,}75$; mệnh đề gói phần chuỗi từ bước 1 vào $v_{\pi_1}(\mathrm M)$. Cùng cách, nhanh ở Nóng cho $-10+\tfrac12\cdot0=-10$ (Ví dụ 03.3). (≈ 100 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch, phần hai (đổi hành động đầu; NT23); dòng thay số của công thức ở `L03-2-04` (NT31). **Mục tiêu:** 1. **Liên kết:** ← $q_\pi$ theo $v_\pi$; → chiều ngược lại.
- **Quyết định:** thêm (deck cũ tính $q$ trên robot).
- **Vòng chấm deck 1 (2026-12-24):** `compact`, hình `short-m`; "Dạng khác: $r(s,a)$ …" với công thức một dòng; hai dòng thay số $q(\mathrm M,\mathrm{ch})$, $q(\mathrm M,\mathrm{nh})$; dòng $q(\mathrm N,\mathrm{nh})$ chuyển ghi chú diễn giả (chạm chân trang). Số đếm sau sửa: 11, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** tiêu đề "Ví dụ: giá trị hai hành động ở Mát dưới $\pi_1$"; "Dạng khác" giải nghĩa cả $r(s,a)$ và $p(s'\mid s,a)$. Số đếm sau sửa: 13, trần 30.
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
- **Vòng chấm deck 1 (2026-12-24):** `compact`; hai cột: dòng thay số và Trực quan bên hình mới `q-average-tree-deck.svg`. Số đếm sau sửa: 25, trần 30.
#### `L03-2-07` Định lý: phương trình Bellman kỳ vọng (Bellman expectation equation)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - câu nối: "Thế hệ thức $\tD{q_\pi}$ vào hệ thức $\tD{v_\pi}$."
  - "**Định lý.** Giả thiết chung; với mọi $s$:"
  - hiển thị (công thức trung tâm của mạch): $$\tD{v_\pi}(s)=\sum_a\underbrace{\tC{\pi(a\mid s)}}_{(1)}\sum_{s',r}\underbrace{p(s',r\mid s,a)}_{(2)}\bigl[\underbrace{\tA r}_{(3)}+\underbrace{\tB\gamma\,\tD{v_\pi}(s')}_{(4)}\bigr]$$
  - chú giải: "(1) chọn · (2) phản hồi · (3) thưởng · (4) giá trị kế, chiết khấu"
  - hiển thị (hiện dần; dòng thay số tại Nóng dưới $\pi_1$): $$\tD{v_{\pi_1}}(\mathrm N)=\underbrace{\tC1}_{(1)}\Bigl(\underbrace{\tfrac12}_{(2)}\bigl[\underbrace{\tA1}_{(3)}+\underbrace{\tB{\tfrac12}\cdot\tD{3{,}5}}_{(4)}\bigr]+\tfrac12\bigl[\tA1+\tB{\tfrac12}\cdot\tD{2{,}5}\bigr]\Bigr)+\tC0\cdot\bigl(\tA{-10}+\tB{\tfrac12}\cdot\underbrace{0}_{v(\mathrm Q)}\bigr)=\tD{2{,}5}$$
- **Số đếm:** 29 (đo; 3 ký hiệu nội dòng); trần 40. Vòng 2 (mạch 2, đề xuất 3): câu nối "thế hệ thức $q_\pi$ vào hệ thức $v_\pi$" lên mặt trang (bản trước chỉ ở ghi chú diễn giả); bốn nhãn chữ trên ngoặc đầu của dòng thay số (NT25); dòng "Trực quan." bỏ, ý "gốc là trung bình các lá" đã ở sơ đồ cập nhật `L03-2-02`; dòng thay số thành công thức hiển thị (hai công thức hiển thị, TB12). "(1)" … tính là chữ. Ghi chú diễn giả đọc đủ bốn nhãn (tác tử chọn, môi trường phản hồi, thưởng bước đầu, giá trị kế chiết khấu).
- **Ghi chú diễn giả:** thế hệ thức thứ nhất vào hệ thức thứ hai. Tên chính thức: phương trình Bellman kỳ vọng, phương trình (3.14) của Sutton và Barto. Bốn thành phần đọc theo cây: tầng hành động, tầng phản hồi, phần thưởng của bước đầu, giá trị của trạng thái kế chiết khấu một lần; $v_\pi(s')=0$ khi $s'$ kết thúc. Vế phải chỉ chứa $n$ giá trị chưa biết, nên với $n$ trạng thái không kết thúc ta có $n$ phương trình, $n$ ẩn. Dòng tại Nóng: $\pi_1$ chọn chậm, hai phản hồi về Mát và ở Nóng, $\tfrac12(3{,}5+2{,}5)=3$, nên vế phải là $1+\tfrac12\cdot3=2{,}5$. Giả thiết chung có mặt đầy đủ: thiếu tính Markov hay tính dừng thì phương trình sai (Định lý 03.5). (≈ 150 âm tiết)
- **Lý do:** kết quả chính của mạch (NT31, NT32: bốn nhãn, chú giải, dòng thay số, dòng "Trực quan."; TB28: giả thiết trên mặt trang). **Mục tiêu:** 1. **Liên kết:** ← hai hệ thức; → ý tưởng chứng minh.
- **Quyết định:** sửa trang định lý Bellman của nhóm `L03R-05-…` (bốn `\underbrace`, thay số trên xe đua). Nguồn: deck nguồn tr. 45–46, 56.
- **Vòng chấm deck 1 (2026-12-24):** bỏ câu dẫn; dấu ngoặc ngoài "$=q_\pi(s,a)$"; $v(\mathrm Q)$ viết thẳng. Số đếm sau sửa: 21, trần 40.
#### `L03-2-08` Ý tưởng chứng minh: phương trình Bellman kỳ vọng
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị (`aligned`, bốn dòng, mỗi dòng có nhãn ①, ②a, ②b, ③ ở cuối, cùng số với ba nhãn của cây `L03-2-02`, cột nhãn HTML ngoài KaTeX hoặc `\text{①}`; nhãn dòng khác bộ nhãn (1)–(4) của số hạng): $$\begin{aligned}\tD{v_\pi}(s)&=\mathbb E\bigl[\tA{R_1}+\tB\gamma G_1\mid S_0=s\bigr]&&\text{①}\\&=\textstyle\sum_a\tC{\pi(a\mid s)}\,\mathbb E\bigl[\tA{R_1}+\tB\gamma G_1\mid S_0=s,A_0=a\bigr]&&\text{②a}\\&=\textstyle\sum_a\tC{\pi(a\mid s)}\sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\mathbb E[G_1\mid H_1]\bigr]&&\text{②b}\\&=\textstyle\sum_a\tC{\pi(a\mid s)}\sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\tD{v_\pi}(s')\bigr]&&\text{③}\end{aligned}$$
  - chú giải: "① tách lợi tức · ②a, ②b hai tầng, Markov một bước"
  - hộp (hiện dần): "**Câu hỏi:** Quy tắc lái đổi theo bước chẵn, lẻ thì dòng nào hỏng?"
  - "**Lời giải:** dòng ③." (hiện dần)
  - chú giải (hiện dần sau lời giải): "③ bổ đề: Markov mọi bước sau, tính dừng"
- **Số đếm:** 38 (đo; 0 ký hiệu nội dòng); trần lint 40. Câu nối bỏ: chú giải đã gắn mỗi dòng với kết quả nó dùng. Vòng 2 (mạch 2, đề xuất 6): nhãn dòng khác bộ nhãn (1)–(4) của số hạng. Vòng 3 (mạch 2 mục 1; toàn bài D1): nhãn dòng đánh lại cho trùng nghĩa với ba nhãn đã vẽ trên cây `L03-2-02` (① tách lợi tức; ② trung bình $\pi$, $p$ thành ②a, ②b; ③ thay bằng $v(s')$), nên dòng hỏng ở câu hỏi là đúng nhãn ③ của cây; chú giải ③ gọi tên bổ đề `L03-2-03`.
- **Ghi chú diễn giả:** mỗi dòng dùng một kết quả đã có. Dòng ① là Mệnh đề 02.10(a), đẳng thức trên từng quỹ đạo. Dòng ②a là tầng hành động, trọng số $\pi(a\mid s)$. Dòng ②b là tầng phản hồi; trong nhóm đã biết phản hồi, phần thưởng $r$ đi ra ngoài kỳ vọng. Dòng ③ là bổ đề tính Markov của phần tương lai với lịch sử $H_1=(s,a,r,s')$; mọi lợi tức bị chặn bởi $R_{\max}/(1-\gamma)$ nên các kỳ vọng tồn tại. Lời giải câu hỏi: nếu người lái chậm ở bước chẵn và nhanh ở bước lẻ, lợi tức kỳ vọng từ Mát phụ thuộc bước hiện tại chẵn hay lẻ, nên không có một số $v(\mathrm M)$ chung để thay vào dòng ③; ba dòng trên nó chỉ dùng bước 0 (Nhận xét 03.7). (≈ 170 âm tiết, trang chứng minh)
- **Lý do:** NT6 (ý tưởng chứng minh trên trang riêng, 3–5 bước); trang này là ý tưởng chứng minh của `L03-2-06`, `L03-2-07` và `L03-2-09` (TB28, M10); câu tự giải thích TB28 Đ9 cho vế "tính dừng" của mục tiêu 1. **Mục tiêu:** 1 (chỗ dùng tính Markov). **Liên kết:** ← định lý; → phương trình cho $q_\pi$.
- **Quyết định:** sửa trang chứng minh của nhóm `L03R-05-…` (bốn dòng có nhãn, câu hỏi bước then chốt).
- **Vòng chấm deck 1 (2026-12-24):** dấu ngoặc $q$ dưới ②a; chú giải "② a: $v$ theo $q$ · ②b–③: $q$ theo $v$, $H_1$"; câu hỏi "Chính sách đổi theo bước chẵn, lẻ…"; "Lời giải: dòng ③; bổ đề cần tính dừng." Số đếm sau sửa: 35, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** chú giải thêm "② kỳ vọng toàn phần". Số đếm sau sửa: 40, trần 40.
#### `L03-2-09` Hệ quả: phương trình Bellman cho $q_\pi$
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - câu nối: "Thế $\tD{v_\pi}(s')$ vào hệ thức thứ nhất."
  - "**Hệ quả.** Giả thiết chung; với mọi cặp $(s,a)$:"
  - hiển thị: $$\tD{q_\pi}(s,a)=\sum_{s',r}p(s',r\mid s,a)\Bigl[\tA r+\tB\gamma\underbrace{\sum_{a'}\tC{\pi(a'\mid s')}\,\tD{q_\pi}(s',a')}_{=\,\tD{v_\pi}(s')}\Bigr]$$
  - hình: `backup-diagrams-deck.svg` (rộng ≥ 900 px)
  - "Sơ đồ cập nhật của hai phương trình: tầng trên, tầng dưới đổi chỗ."
  - hiển thị (hiện dần; dòng thay số trên $\pi_1$; nếu ảnh chụp 1280×720 tràn chiều cao thì dòng này về ghi chú diễn giả): $$\tD{q_{\pi_1}}(\mathrm M,\mathrm{ch})=\tA1+\tB{\tfrac12}\underbrace{\bigl(\tC0\cdot\tD{2{,}75}+\tC1\cdot\tD{3{,}5}\bigr)}_{=\,\tD{v_{\pi_1}}(\mathrm M)}=2{,}75$$
- **Số đếm:** 30 (đo; 2 ký hiệu nội dòng); trần 30 (có hình). Vòng 3 (mạch 2, mục 3): dòng thay số cho tầng $a'$ một con số (khớp `L03-2-05`), không tốn âm tiết. Một phần tử mới (phương trình cho $q_\pi$); tên "sơ đồ cập nhật" đã đặt ở `L03-2-02` (vòng 2, mạch 2 đề xuất 4: hết ngoại lệ TB11). Hai sơ đồ cạnh nhau thay cho chú giải bằng chữ (NT30).
- **Ghi chú diễn giả:** cùng cách như định lý, ta viết phương trình chỉ chứa $q_\pi$: thế hệ thức thứ hai vào hệ thức thứ nhất (chứng minh, TB28). Trong phương trình cho $q_\pi$, $a$ là hành động ấn định ở bước đầu, $a'$ là hành động chính sách chọn ở bước sau, nên trọng số là $\pi(a'\mid s')$; tổng ngoài mang xác suất của môi trường, tổng trong mang xác suất của chính sách, ngược thứ tự với phương trình cho $v_\pi$. Đọc hình: vòng rỗng là trạng thái, chấm đặc là cặp trạng thái–hành động; sơ đồ trái là phương trình cho $v_\pi$, sơ đồ phải cho $q_\pi$. Sơ đồ không phải đồ thị chuyển: hai nút Mát là cùng một trạng thái. Xe đua có hai phương trình cho $v$, bốn phương trình cho $q$ (Hệ quả 03.6; Sutton và Barto tr. 59, 61). (≈ 160 âm tiết)
- **Lý do:** kết quả cuối của mạch; sơ đồ cập nhật dùng lại ở mạch 6 (`L03-6-02`). **Mục tiêu:** 1. **Liên kết:** ← ý tưởng chứng minh; → câu hỏi.
- **Quyết định:** sửa trang hệ quả và trang sơ đồ cập nhật của nhóm `L03R-05-…` (gộp hai trang thành một). Nguồn: deck nguồn tr. 56–57.
- **Vòng chấm deck 1 (2026-12-24):** hình `short`; dòng thay số $q_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75$ trên mặt trang. Số đếm sau sửa: 9, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** "Nhận xét. $q_\pi(\mathrm M,\mathrm{ch})$ ở cả hai vế: bảng $q$ tự thỏa một hệ, không cần $v$." Số đếm sau sửa: 25, trần 30.
#### `L03-2-10` Câu hỏi: trung bình theo chính sách
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Chọn đều ở Mát, hai giá trị hành động là $x$, $y$. Giá trị ở Mát bằng"
  - hiển thị (ba phương án): $$\text{(A)}\ \max(x,y)\qquad\text{(B)}\ \tfrac12(x+y)\qquad\text{(C)}\ x+y$$
  - "**Lời giải:** (B): trung bình theo chính sách." (hiện dần)
  - hiển thị (hiện dần): $$x=\tD q(\mathrm M,\mathrm{ch})=\tA1+\tB{\tfrac12}\,\tD v(\mathrm M)$$
  - câu nối ra: "$\tD v(\mathrm M)$ ở hai vế: hai phương trình, hai ẩn." (hiện dần)
- **Số đếm:** 36 (đo; 3 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 2, mục 2; Mạch dẫn dắt, Từ lý thuyết đến thuật toán): một dòng hiển thị cho thấy ẩn $v(\mathrm M)$ của chọn đều ở cả hai vế (nhánh chậm ở Mát quay lại Mát), nên câu nối ra có chỗ dựa và mạch 3 nhận một hệ sinh viên đã thấy. Ba phương án gom vào một công thức hiển thị (luật cố định ≤ 4 ký hiệu nội dòng); giá trị gọi $x$, $y$ để không trùng chữ $a$ chỉ hành động. Câu nối ra trên mặt trang (vòng 1). Vòng 2: câu nối ra "hai phương trình, hai ẩn" khớp câu nối vào của mạch 3 (mạch 2, đề xuất 5).
- **Ghi chú diễn giả:** theo hệ thức $v_\pi$ theo $q_\pi$, $v(\mathrm M)=\tfrac12x+\tfrac12y$, tức lấy trung bình có trọng số là xác suất chọn của chính sách, không phải cực đại. (A) thay trung bình bằng cực đại, lỗi đã gặp trong lời giải cũ của học phần; cực đại thuộc về phương trình tối ưu ở mạch 6. (C) quên trọng số xác suất. Với chọn đều, $v(\mathrm M)$ và $v(\mathrm N)$ đều chưa biết và cùng xuất hiện ở vế phải của hai phương trình, nên phương trình chưa cho ngay một con số; mạch 3 gom chúng thành một hệ. (≈ 120 âm tiết)
- **Lý do:** "Câu hỏi:" của mạch sau ý chính cuối (NT33, nhầm lẫn thật: Nhận xét 03.25 cũ, lời giải 03.15 cũ); câu nối ra. **Mục tiêu:** 1. **Liên kết:** ← hệ quả; → mạch 3.
- **Quyết định:** thêm.
**Thời lượng mạch 2:** tiêu đề 0,5; ví dụ 3; trực quan 2; bổ đề 2,5; $q$ theo $v$ 2; ví dụ chậm 1,5; $v$ theo $q$ 2; định lý 3; ý tưởng chứng minh 2,5; hệ quả 1,5; câu hỏi 1,5 → 22 phút.
- **Vòng chấm deck 1 (2026-12-24):** "Bellman tại Mát và tại Nóng: hai phương trình, hai ẩn." Số đếm sau sửa: 38, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** dòng Lời giải là phương trình Bellman đủ tại Mát dưới chọn đều, dấu ngoặc dưới $x$, $y$; ghi chú diễn giả bỏ chỉ dẫn mạch sau. Số đếm sau sửa: 38, trần 40.

### Mạch 3. Dạng ma trận và nghiệm duy nhất

`#/3`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 9 trang, 18 phút. Ghi chú `## 3.`.

**Dòng dẫn (cho người viết, không lên trang):** mạch viết các phương trình Bellman của một chính sách thành một hệ tuyến tính, chứng minh hệ có đúng một nghiệm khi $\gamma<1$ và nêu khi nào hệ suy biến; cách giải hệ để cho mạch 4.

**Câu chuyện.** Dưới $\pi_1$, phương trình Bellman tại Mát và Nóng là hai phương trình tuyến tính, hai ẩn. Lấy trung bình theo chính sách trước cho ma trận chuyển $P_\pi$ và vector phần thưởng $r_\pi$, và hệ thành $v=r_\pi+\gamma P_\pi v$. Nhân với $P_\pi$ không làm tăng phần tử lớn nhất về trị tuyệt đối, nên với $\gamma<1$ hệ chỉ có một nghiệm, là $v_\pi$; chuỗi Neumann đọc nghiệm đó theo từng bước. Bỏ $\gamma<1$, luôn chậm làm hệ vô nghiệm. Mạch dừng ở chỗ biết hệ có đúng một nghiệm nhưng chưa có cách giải hệ $n$ ẩn; mạch 4 nhận việc đó.

**Thứ tự trên deck:** `L03-3-00` → `L03-3-01` → … → `L03-3-08`.

**Chu trình TB27 (thứ tự vòng 1: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):** bài toán (`L03-3-01`) → trực giác và ví dụ có số (hình đồ thị và ma trận của $\pi_1$, `L03-3-02`) → định nghĩa (`L03-3-03`, kèm dòng "Ví dụ." trên chọn đều) → kết quả (`L03-3-04`, `L03-3-05`, `L03-3-06`) → vận dụng (phản ví dụ `L03-3-07` trên chính ví dụ chung) → kiểm tra (`L03-3-06`, `L03-3-08`); phép giải một lần là trang đầu của mạch 4 (`L03-4-01`). Từ ví dụ sang công thức: mỗi cạnh của đồ thị $\pi_1$ là một ô của $P_{\pi_1}$; hai phương trình của `L03-3-01` là hai hàng của $v=r_\pi+\gamma P_\pi v$.

#### `L03-3-00` Dạng ma trận và nghiệm duy nhất (điểm vào mạch 3)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-3"`.
- **Mặt trang:** `span.strand-number` "3."; h2 "Dạng ma trận và nghiệm duy nhất"; `p.strand-keys` "ma trận chuyển và vector phần thưởng của chính sách · phương trình Bellman kỳ vọng dạng ma trận · nghiệm duy nhất của phương trình Bellman kỳ vọng · nghiệm dạng chuỗi Neumann · khả năng suy biến của hệ khi không chiết khấu".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: giá trị của một chính sách là nghiệm duy nhất của một hệ tuyến tính khi $\gamma<1$. Thừa hưởng: một phương trình Bellman cho mỗi trạng thái. Việc của mạch: viết các phương trình thành dạng ma trận và chứng minh hệ có đúng một nghiệm. Đầu ra: công thức $v_\pi=(I-\gamma P_\pi)^{-1}r_\pi$ và định lý nghiệm duy nhất. (≈ 75 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← câu hỏi `L03-2-10`; → bài toán hai ẩn.
- **Quyết định:** sửa trang tiêu đề mạch 6 của deck cũ (`L03R-06-00`); bỏ dòng dẫn.
- **Vòng chấm deck 1 (2026-12-24):** từ khóa "hệ có thể suy biến khi $\gamma=1$".
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "ma trận chuyển $P_\pi$, vector $r_\pi$ · dạng ma trận · nghiệm duy nhất khi $\gamma\lt 1$ · chuỗi Neumann · hệ có thể suy biến khi $\gamma=1$".

#### `L03-3-01` Bài toán: hai phương trình, hai ẩn
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - câu nối: "Phương trình Bellman của $\tC{\pi_1}$ tại hai trạng thái:"
  - hiển thị: $$\begin{aligned}\tD v(\mathrm M)&=\tA2+\underbrace{\tB{\tfrac12}}_{\gamma}\bigl(\tfrac12\tD v(\mathrm M)+\tfrac12\tD v(\mathrm N)\bigr)\\\tD v(\mathrm N)&=\tA1+\underbrace{\tB{\tfrac12}}_{\gamma}\bigl(\tfrac12\tD v(\mathrm M)+\tfrac12\tD v(\mathrm N)\bigr)\end{aligned}$$
  - "Chọn đều cho hệ cùng dạng, cách cũ không dùng được." (hiện dần)
  - "Cần dạng chung và điều kiện có đúng một nghiệm." (hiện dần)
- **Số đếm:** 30 (đo; 1 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 3, điểm 1, 2, 10): $\gamma$ có nhãn chữ trong hiển thị (NT25); "chưa giải được" đổi thành chỗ thiếu thật (cách tính của Bài 02 không dùng được), dòng sau rút gọn để giữ số đếm. Hai phương trình là của $\pi_1$ tại Mát và Nóng. Vòng 2 (mạch 3, Ý đồ 1–2; toàn bài): câu nối gọi đích danh đầu ra của mạch 2 (phương trình Bellman); dòng chọn đều nối mạch với ô "?" của `L03-1-05`; câu "điều kiện" viết lại cho khỏi hai nghĩa. $\gamma=\tfrac12$ là hệ số $\tB{\tfrac12}$ trong hiển thị, đọc ở ghi chú diễn giả.
- **Ghi chú diễn giả:** mỗi hệ số $\tfrac14$ là $\gamma=\tfrac12$ nhân xác suất chuyển $\tfrac12$. Hai ẩn là $v(\mathrm M)$, $v(\mathrm N)$; hệ tuyến tính vì phương trình Bellman tuyến tính theo giá trị. Với chọn đều, hệ cũng có hai ẩn nhưng hệ số khác ở mỗi hàng. Hai câu cần trả lời trước khi giải: hệ có dạng chung nào cho MDP bất kỳ, và khi nào nó có đúng một nghiệm, nghiệm đó là $v_\pi$. (≈ 100 âm tiết)
- **Lý do:** bài toán của TB27 cho mạch, dựng trên ví dụ chung. **Mục tiêu:** 2, 3. **Liên kết:** ← tiêu đề mạch, câu nối ra `L03-2-10`; → ví dụ ma trận `L03-3-02`.
- **Quyết định:** sửa `L03R-06-01` (hệ của robot thay bằng hệ của $\pi_1$; bài toán đánh giá chính sách đã lên `L03-1-05`).
- **Vòng chấm deck 1 (2026-12-24):** dòng hiện dần "Hệ có thể vô nghiệm hay nhiều nghiệm: cần dạng chung và điều kiện có đúng một nghiệm." Số đếm sau sửa: 38, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** "cộng chuỗi hình học không dùng được"; "Hệ vô nghiệm hay vô số nghiệm thì giải hệ không cho $v_\pi$: cần điều kiện một nghiệm." Số đếm sau sửa: 40, trần 40.
#### `L03-3-02` Ví dụ: ma trận của $\pi_1$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Mỗi cạnh của đồ thị là một ô."
  - hình: `matrix-graph-pi1-deck.svg` (rộng ≥ 900 px): bên trái đồ thị $\pi_1$, bốn cạnh ½ (M→M, M→N dưới nhanh; N→M, N→N dưới chậm), nút Q xám, không cạnh nào đi vào; bên phải lưới $P_{\pi_1}$ toàn ½, nhãn hàng, cột "M", "N" và nhãn "thứ tự (M; N)"; góc mỗi ô ghi cạnh của nó ("M→M", "M→N", "N→M", "N→N"; không mũi tên nối, vì bốn mũi tên phải cắt nhau); cột $r$ ghi 2, 1; cột "tổng hàng" ghi 1, 1. Nhãn ≤ 5 âm tiết.
  - hiển thị (hiện dần): $$P_{\pi_1}=\begin{pmatrix}\tfrac12&\tfrac12\\[2pt]\tfrac12&\tfrac12\end{pmatrix},\qquad\tA{r_{\pi_1}}=\begin{pmatrix}2\\1\end{pmatrix}$$
  - "Tổng hàng bằng 1 trừ xác suất kết thúc." (hiện dần)
  - "Luôn nhanh có hàng Nóng $(0;\,0)$: xe chắc chắn sang $\mathrm Q$." (hiện dần)
- **Số đếm:** 28 (đo; 2 ký hiệu nội dòng); trần 30 (có hình). Ví dụ có số đứng trước định nghĩa (vòng 1, mạch 3).
- **Ghi chú diễn giả:** đọc hình: mỗi cạnh của đồ thị bên trái là một ô của lưới bên phải; cạnh từ $s_i$ tới $s_j$ ghi $(P_{\pi_1})_{ij}$, cột bên cạnh ghi $(r_{\pi_1})_i$. Mỗi trạng thái có một hành động với xác suất 1, nên hàng $i$ là phân phối của trạng thái kế dưới hành động đó: nhanh ở Mát, chậm ở Nóng. Với luôn nhanh, $P=\begin{pmatrix}\tfrac12&\tfrac12\\0&0\end{pmatrix}$ và $r=(2;-10)$; hàng Nóng bằng 0 đúng bằng xác suất 1 quá nhiệt (Ví dụ 03.4). (≈ 130 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch, phần một (NT23); hình thay chữ (NT30). **Mục tiêu:** 3. **Liên kết:** ← bài toán `L03-3-01`; → định nghĩa `L03-3-03`.
- **Quyết định:** thêm (thay ma trận của robot).
- **Vòng chấm deck 1 (2026-12-24):** bỏ công thức hiển thị; hình đủ khung; alt cập nhật. Số đếm sau sửa: 28, trần 30.
#### `L03-3-03` Định nghĩa: ma trận chuyển (transition matrix) và vector phần thưởng (reward vector)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Với $\mathcal S=\{s_1,\dots,s_n\}$ và chính sách $\tC\pi$:"
  - hiển thị: $$(P_\pi)_{ij}=\sum_a\underbrace{\tC{\pi(a\mid s_i)}}_{(1)}\,p(s_j\mid s_i,a),\qquad(\tA{r_\pi})_i=\sum_a\tC{\pi(a\mid s_i)}\,\tA{r(s_i,a)}$$
  - chú giải: "(1) trung bình theo chính sách · mỗi ô: xác suất một bước"
  - "**Trực quan.** $\tC\pi$ tất định: hàng $i$ là phân phối kế." (hiện dần)
  - "**Ví dụ.** Chọn đều ở Mát:" (hiện dần)
  - hiển thị (hiện dần): $$\tfrac12\underbrace{(1;\,0)}_{\mathrm{ch}}+\tfrac12\underbrace{(\tfrac12;\,\tfrac12)}_{\mathrm{nh}}=(\tfrac34;\,\tfrac14),\qquad\tfrac12\cdot\tA1+\tfrac12\cdot\tA2=\tA{1{,}5}$$
- **Số đếm:** 37 (đo; 4 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 3, điểm 6): dòng "Trực quan." (trường hợp tất định, cầu nối từ `L03-3-02`) đứng trước "Ví dụ." trên chọn đều. Tên tiếng Anh ở tiêu đề (không tính mật độ). Dòng "Ví dụ." trên chọn đều cho nhãn "trung bình theo chính sách" một con số (vòng 1, mạch 3). Vòng 2: hai vector của dòng "Ví dụ." có nhãn hành động bằng chỉ số chữ đứng (mạch 3, điểm 9).
- **Ghi chú diễn giả:** chính sách cố định, nên ta lấy trung bình theo hành động trước. Dòng "Trực quan.": với chính sách tất định, mỗi hàng $i$ chính là phân phối của trạng thái kế dưới hành động $\pi(s_i)$. $(P_\pi)_{ij}$ là xác suất chuyển từ $s_i$ sang $s_j$ trong một bước khi theo $\pi$; $(r_\pi)_i$ là phần thưởng kỳ vọng một bước từ $s_i$. Dãy trạng thái khi theo $\pi$ là chuỗi Markov cảm sinh (induced Markov chain) của $\pi$; chuỗi này kèm phần thưởng là quá trình phần thưởng Markov (Markov reward process, MRP), tên dùng trong deck nguồn tr. 30, 34. Tổng hàng $i$ bằng 1 trừ xác suất kết thúc trong một bước từ $s_i$ (Định nghĩa 03.8). Ví dụ chọn đều ở Mát lấy trung bình hàng của chậm, $(1;0)$, và hàng của nhanh, $(\tfrac12;\tfrac12)$, với trọng số $\tfrac12$; thưởng kỳ vọng là trung bình của 1 và 2. (≈ 160 âm tiết)
- **Lý do:** định nghĩa của TB27 (một phần tử mới: cặp $P_\pi$, $r_\pi$); định nghĩa đại lượng cốt lõi, có trong bảng công thức trung tâm (NT31: nhãn, chú giải, dòng thay số ở `L03-3-02`, dòng "Trực quan."). Hai tên "chuỗi Markov cảm sinh", "MRP" để ở ghi chú diễn giả (TB11; lệch dàn ý, mục 7, lệch 5). **Mục tiêu:** 3. **Liên kết:** ← ví dụ ma trận `L03-3-02`; → dạng ma trận `L03-3-04`.
- **Quyết định:** sửa trang định nghĩa của nhóm `L03R-06-…` (ký hiệu Sutton và Barto thay ký hiệu $\mathcal P^\pi$, $\mathcal R^\pi$ của deck nguồn). Nguồn: deck nguồn tr. 30, 34.
- **Vòng chấm deck 1 (2026-12-24):** "các trạng thái không kết thúc"; Trực quan ở hiện dần 1; bỏ chú giải "mỗi ô". Số đếm sau sửa: 37, trần 40.
- **Vòng chấm deck 4 (2026-12-24):** dòng "Trực quan. Hàng $i$: xác suất sang từng trạng thái kế sau một bước." (bỏ "tất định", hết mâu thuẫn với hàng Nóng $(0;0)$ ở `L03-3-02`). Số đếm sau sửa: 40, trần 40.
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
- **Vòng chấm deck 1 (2026-12-24):** dấu ngoặc "$=(3;3)$"; chứng minh một câu theo hệ số $(P_\pi)_{ij}$. Số đếm sau sửa: 40, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** Trực quan "Mỗi hàng: Bellman tại một trạng thái."; chứng minh "Quá nhiệt: không cột." Số đếm sau sửa: 38, trần 40.
- **Vòng chấm deck 4 (2026-12-24):** chú giải "(2) giá trị kế, chiết khấu"; chứng minh "$v(\mathrm Q)=0$: không cột". Số đếm sau sửa: 40, trần 40.

#### `L03-3-05` Định lý: nghiệm duy nhất và chuỗi Neumann (Neumann series)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định lý.** Giả thiết chung, $\tB\gamma<1$: $I-\tB\gamma P_\pi$ khả nghịch, nghiệm duy nhất:"
  - hiển thị: $$\tD{v_\pi}=(I-\tB\gamma P_\pi)^{-1}\tA{r_\pi}=\sum_{k\ge0}\underbrace{\tB{\gamma^k}}_{(1)}\,\underbrace{P_\pi^k}_{(2)}\,\tA{r_\pi}$$
  - chú giải: "(1) chiết khấu · (2) chuyển $k$ bước"
  - "**Trực quan.** Thế phương trình vào chính nó: thêm một $\tB\gamma P_\pi$, phần còn lại co về 0." (hiện dần)
  - "**Ý nghĩa:**" (hiện dần)
  - hiển thị (hiện dần): $$P_{\pi_1}^2=P_{\pi_1}\ \Rightarrow\ P_{\pi_1}^k\tA{r_{\pi_1}}=\tA{(1{,}5;\,1{,}5)}\ (k\ge1),\qquad\tD{v_{\pi_1}}(\mathrm M)=\tA2+\tA{1{,}5}\,\tB{\bigl(\tfrac12+\tfrac14+\cdots\bigr)}=\tD{3{,}5}$$
- **Số đếm:** 38 (đo; 4 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 3, điểm 3, 11, 13; toàn bài G3): dòng "Trực quan." thêm bước "phần còn lại co về 0" (chuẩn của nó không quá $\gamma^K\lVert v_\pi\rVert_\infty$), chỗ $\gamma<1$ đi vào chuỗi; nhãn (2) nói $k$ bước; "với $\pi_1$" bỏ vì hiển thị đã có $P_{\pi_1}$. Ba mục (a)–(c) gộp vào câu định lý và công thức hiển thị, đường tính của $1{,}5$ ở hiển thị thứ hai (luật cố định ≤ 4 ký hiệu nội dòng; vòng 1, mạch 3). Vòng 2 (mạch 3, điểm 4, 6, 10, 12; toàn bài M2/S4): giả thiết $\gamma<1$ lên dòng định lý; nhãn tách (1) chiết khấu, (2) chuyển nhiều bước; dòng "Trực quan." (thế phương trình vào chính nó) đứng ngay sau công thức, trước phần "Ý nghĩa:", và là ý tưởng chứng minh của chuỗi Neumann; $P_{\pi_1}^2=P_{\pi_1}$ lấp bước nhảy $P^k$.
- **Ghi chú diễn giả:** còn lại điều kiện để hệ có đúng một nghiệm. khả nghịch nghĩa là hệ vuông có đúng một nghiệm, và nghiệm đó là giá trị của chính sách; chuỗi Neumann đọc nghiệm theo bước: hàng $i$ của $P_\pi^k$ là phân phối của trạng thái ở bước $k$ khi xuất phát ở $s_i$, phần thiếu là xác suất đã kết thúc, nên $\gamma^kP_\pi^kr_\pi$ là phần thưởng kỳ vọng của bước $k$, chiết khấu $k$ lần. Dòng "Trực quan.": với $\gamma=0$ chỉ còn số hạng $k=0$. Với $\pi_1$, $P_{\pi_1}^k=P_{\pi_1}$ và $P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$: chuỗi Neumann là chuỗi hình học của Bài 02 viết bằng ma trận. Với tập trạng thái vô hạn, nghiệm chỉ duy nhất trong lớp hàm bị chặn (Định lý 03.10). (≈ 150 âm tiết)
- **Lý do:** kết quả chính của mạch (TB28: giả thiết trên mặt trang qua "giả thiết chung"; NT31: nhãn, chú giải, dòng thay số). Dòng "Phạm vi" của dàn ý chuyển sang `L03-3-07`, nơi có phản ví dụ $\gamma=1$. **Mục tiêu:** 2. **Liên kết:** ← dạng ma trận; → ý tưởng chứng minh.
- **Quyết định:** sửa `L03R-06-07b` (thêm chuỗi Neumann và nghĩa theo bước).
- **Vòng chấm deck 1 (2026-12-24):** hình mới `neumann-steps-deck.svg` lên đầu; Trực quan (hiện dần 1); định lý không hộp, tổng `\textstyle`, chú giải "$P^k r$: thưởng kỳ vọng sau $k$ bước"; câu "Thế phương trình vào chính nó" chuyển ghi chú diễn giả. Số đếm sau sửa: 30, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** alt thêm "…" sau các khối (báo cáo chính xác v2). Số đếm sau sửa: 30, trần 30.
#### `L03-3-06` Ý tưởng chứng minh: nghiệm duy nhất
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị (`aligned`, ba dòng, nhãn `\quad(1)` … `\quad(3)` ở cuối dòng như `L03-2-08`): $$\begin{aligned}&\lVert x\rVert_\infty=\max_i\lvert x_i\rvert,\qquad\lVert P_\pi x\rVert_\infty\le\lVert x\rVert_\infty&&(1)\\&x=\tB\gamma P_\pi x\ \Rightarrow\ \lVert x\rVert_\infty\le\tB\gamma\lVert x\rVert_\infty\ \Rightarrow\ x=0&&(2)\\&(I-\tB\gamma P_\pi)\,\tD{v_\pi}=\tA{r_\pi}&&(3)\end{aligned}$$
  - `ol` (số thứ tự trùng nhãn dòng):
    - "Hàng không âm, tổng không quá 1: không tăng **chuẩn cực đại** (max norm)."
    - "Hiệu hai nghiệm thỏa hệ thuần nhất: bằng 0."
    - "$\tD{v_\pi}$ thỏa hệ: nghiệm duy nhất."
  - hộp (hiện dần): "**Câu hỏi:** Với $\tB\gamma=1$, dòng nào hỏng?"
  - "**Lời giải:** dòng (2)." (hiện dần)
- **Số đếm:** 40 (đo; 2 ký hiệu nội dòng); trần lint 40. Câu nối bỏ: nó in sẵn lời giải (cổng M3). Ba ý đánh số (1)–(3) như `L03-2-08`, không gọi "bước" (luật cố định). Chuẩn cực đại định nghĩa ngay trong dòng (1) (L13). Vòng 2 (mạch 3, điểm 3): mục 2 nêu "hiệu hai nghiệm"; mục 1 viết "tổng không quá 1" bằng chữ.
- **Ghi chú diễn giả:** chứng minh bằng chuẩn cực đại. Dòng (1): phần tử của $P_\pi$ không âm và tổng hàng không quá 1, nên $\lvert(P_\pi x)_i\rvert\le\sum_j(P_\pi)_{ij}\lvert x_j\rvert\le\lVert x\rVert_\infty$. Dòng (2): nếu $x=\gamma P_\pi x$ thì $\lVert x\rVert_\infty\le\gamma\lVert x\rVert_\infty$, và $\gamma<1$ buộc $x=0$; ma trận vuông chỉ có nghiệm tầm thường thì khả nghịch. Dòng (3): theo mệnh đề dạng ma trận, $v_\pi$ là một nghiệm. Chuỗi Neumann: tổng lồng cho $(I-\gamma P_\pi)S_K=I-\gamma^KP_\pi^K$, và $\gamma^KP_\pi^K\to0$. Lời giải: dòng (2); với $\gamma=1$, bất đẳng thức $\lVert x\rVert\le\lVert x\rVert$ không ép $x=0$; luôn chậm có $x=\mathbf 1$ thỏa $x=Px$. (≈ 170 âm tiết, trang chứng minh)
- **Lý do:** NT6; câu tự giải thích TB28 Đ9 (câu tự kiểm tra 1 của ghi chú §3). **Mục tiêu:** 2. **Liên kết:** ← định lý; → phản ví dụ $\gamma=1$.
- **Quyết định:** thêm (deck cũ chỉ phát biểu, không có ý tưởng chứng minh).
- **Vòng chấm deck 1 (2026-12-24):** bỏ dòng (3) của công thức; ba mục ngắn bên hình mới `contraction-bars-deck.svg`; "Lời giải: dòng (2)." Số đếm sau sửa: 29, trần 30.
- **Vòng chấm deck 3 (2026-12-24):** "Chỉ nghiệm 0: khả nghịch."; "Lời giải: dòng (2): còn $\lVert x\rVert_\infty\le\lVert x\rVert_\infty$."; chuỗi Neumann chuyển sang trang mới `L03-3-09`. Số đếm sau sửa: 30, trần 30.
- **Vòng chấm deck 4 (2026-12-24):** danh sách đánh số đổi thành gạch đầu dòng (không trùng nhãn dòng (1), (2)). Số đếm sau sửa: 30, trần 30.
#### `L03-3-07` Ví dụ: $\gamma=1$, luôn chậm suy biến
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Luôn chậm, $\tB\gamma=1$: dòng (2) hỏng."
  - hiển thị: $$P_{\pi_{\mathrm{ch}}}=\begin{pmatrix}1&0\\\tfrac12&\tfrac12\end{pmatrix},\qquad I-P_{\pi_{\mathrm{ch}}}=\begin{pmatrix}0&0\\-\tfrac12&\tfrac12\end{pmatrix},\qquad(I-P_{\pi_{\mathrm{ch}}})\,\mathbf 1=\mathbf 0,\qquad\mathbf 1=(1;\,1)\ne0$$
  - "$\tD v(\mathrm M)=\tA1+\tD v(\mathrm M)$: vô nghiệm." (hiện dần)
  - "**Lưu ý:** như luôn nhanh, mọi lượt chắc chắn kết thúc thì hệ vẫn có một nghiệm." (hiện dần)
  - hiển thị (hiện dần): $$\begin{pmatrix}\tfrac12&-\tfrac12\\0&1\end{pmatrix}\tD v=\tA{\begin{pmatrix}2\\-10\end{pmatrix}},\quad\det=\tfrac12\ \Rightarrow\ \tD{v_{\pi_{\mathrm{nh}}}}=(-6;\,-10)$$
- **Số đếm:** 26 (đo; 2 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 3, điểm 4, 5, 12): hiển thị thứ hai có $r_{\pi_{\mathrm{nh}}}=(2;-10)$, nên $(-6;-10)$ tính lại được (hàng Nóng cho $-10$, hàng Mát $\tfrac12v(\mathrm M)+5=2$); "Lưu ý:" gọi tên luôn nhanh làm lý do chuyển sang định thức của nó. Vòng 2 (mạch 3, điểm 5, 11): câu nối trỏ lại dòng (2) của `L03-3-06` (vector $\mathbf 1\ne0$ thỏa $x=P_{\pi_{\mathrm{ch}}}x$); $(-6;-10)$ của luôn nhanh có đường tính bằng định thức $\tfrac12$, thay dòng chữ. Dòng "Lưu ý:" theo đúng "Phạm vi" của Định lý 03.10: chỉ (a), (b), và lượt kết thúc với xác suất 1 từ mọi trạng thái (cổng M4); chuỗi mệnh đề nối bằng dấu chấm phẩy tách thành hai dòng (L8). $\mathbf 1$ định nghĩa trong công thức (L13).
- **Ghi chú diễn giả:** ma trận của luôn chậm với $\gamma=1$: Mát–chậm về Mát với xác suất 1, Nóng–chậm về Mát hay ở Nóng, mỗi nhánh $\tfrac12$; phần thưởng 1 ở cả hai. Vector toàn 1 bị đưa về 0, nên ma trận không khả nghịch; lượt không bao giờ kết thúc và lợi tức $1+1+\cdots$ không hữu hạn, Định nghĩa 02.14 không cho giá trị. Với luôn nhanh, $I-P$ có định thức $\tfrac12$, hệ cho $(-6;-10)$, khớp $-6$ của Ví dụ 02.10, vì xe chắc chắn quá nhiệt. Phạm vi theo Sutton và Barto §4.1 (Ví dụ 03.5). $\pi_1$ và $\pi_2$ cũng suy biến khi $\gamma=1$ vì không bao giờ kết thúc (số liệu G2). (≈ 150 âm tiết)
- **Lý do:** phản ví dụ của TB27 trên chính ví dụ chung (luật cố định); dòng "Phạm vi" của định lý (mục tiêu 2, rủi ro 13). **Mục tiêu:** 2. **Liên kết:** ← ý tưởng chứng minh (dòng (2) hỏng); → câu hỏi `L03-3-08`.
- **Quyết định:** sửa trang phản ví dụ $\gamma=1$ của nhóm `L03R-06-…` (robot thay bằng luôn chậm).
- **Vòng chấm deck 1 (2026-12-24):** dựng lại: tiêu đề "Ví dụ: $\gamma=1$, luôn chậm suy biến", hình mới `gamma1-two-policies-deck.svg`; trái: $I-P$ và vô nghiệm; phải: Lưu ý và hệ của luôn nhanh (kết quả $(-6;-10)$ trên nhãn hình); ma trận $P$ ở ghi chú diễn giả. Số đếm sau sửa: 30, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** "Luôn chậm: tổng hàng 1, $\mathbf 1=P\mathbf 1$: dòng (2) hỏng."; Lưu ý "luôn nhanh: ma trận tam giác, đường chéo khác 0: đúng một nghiệm." Số đếm sau sửa: 27, trần 30.
- **Vòng chấm deck 3 (2026-12-24):** dòng hiển thị gọi tên $\mathbf 1=(1;1)$; Lưu ý "luôn nhanh: ma trận tam giác: một nghiệm." Số đếm sau sửa: 22, trần 30.
- **Vòng chấm deck 4 (2026-12-24):** Lưu ý "luôn nhanh: ma trận tam giác, đường chéo khác 0: một nghiệm." (ghi lại điều kiện, kiểm chính xác v4). Số đếm sau sửa: 26, trần 30.

#### `L03-3-09` Ý tưởng chứng minh: chuỗi Neumann
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`, `compact`; đứng sau `L03-3-07` (vòng chấm deck 4).
- **Mặt trang:**
  - hiển thị (`aligned`, hai dòng, nhãn (a), (b)): $(I-\gamma P_\pi)\sum_{k<K}(\gamma P_\pi)^k=I-(\gamma P_\pi)^K$; $\lVert(\gamma P_\pi)^Kx\rVert_\infty\le\gamma^K\lVert x\rVert_\infty\to0$.
  - chú giải: "(a) tổng lồng: số hạng giữa triệt tiêu · (b) lặp dòng (1)".
  - hiện dần 1: "**Kết luận:** cho $K\to\infty$:" và $(I-\gamma P_\pi)^{-1}=\sum_{k\ge0}\gamma^kP_\pi^k$.
  - hiện dần 2: "**Ví dụ.** $\pi_1$ từ Mát, các số hạng: $2;\ 0{,}75;\ 0{,}375;\ \dots$, tổng $3{,}5$."
- **Số đếm:** 27 (đo), trần 40; 4 ký hiệu nội dòng.
- **Ghi chú diễn giả:** tổng lồng, lặp dòng (1) của `L03-3-06`, số hạng trên xe đua, $\gamma=1$ với luôn chậm ($P^K\mathbf 1=\mathbf 1$).
- **Lý do:** vòng chấm deck 3, mạch 3: dấu bằng thứ hai của định lý (chuỗi Neumann), dùng ở `L03-3-08` và `L03-6-06`, chỉ có trực giác, chưa có dòng chứng minh (tiêu chí hiểu trực quan, cân bằng). Trang `L03-3-06` ở trần 30 của trang có hình nên không chứa thêm được. **Mục tiêu:** 2. **Liên kết:** ← phản ví dụ $\gamma=1$ (vòng chấm deck 4); → câu hỏi dấu `L03-3-08`.
- **Quyết định:** thêm (vòng chấm deck 3, 2026-12-24); mã `L03-3-09` để không đánh số lại.
- **Vòng chấm deck 4 (2026-12-24):** đứng sau `L03-3-07` (thứ tự 3-06 → 3-07 → 3-09 → 3-08: câu hỏi $\gamma=1$ được trả lời ngay trang sau; chứng minh chuỗi đứng ngay trước câu hỏi dùng chuỗi); chú giải "tổng lồng (telescoping)"; Kết luận "$I-\gamma P_\pi$ khả nghịch; $K\to\infty$ trong (a) cho $(I-\gamma P_\pi)^{-1}=\sum_{k\ge0}\gamma^kP_\pi^k$" (nội dòng); Ví dụ thành dòng hiển thị minh họa (a), (b) với $K=3$: $2+0{,}75+0{,}375=3{,}125$, phần còn $((\gamma P)^3v_\pi)(\mathrm M)=\tfrac18\cdot3=0{,}375\le\tfrac18\cdot3{,}5$, tổng $3{,}5$; ghi chú diễn giả kiểm $P_{\pi_1}^3=P_{\pi_1}$, $(P_{\pi_1}v_{\pi_1})(\mathrm M)=3$. Số đếm sau sửa: 25, trần 40.

#### `L03-3-08` Câu hỏi: dấu của giá trị
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Nếu $\tA{r_\pi}\ge0$, $\tD{v_\pi}$ có phần tử âm được không?"
  - `ol type="A"`: "có, vì $I-\tB\gamma P_\pi$ có phần tử âm" · "không, chuỗi Neumann không âm" · "tùy hệ số chiết khấu"
  - "**Lời giải:** (B)." (hiện dần)
  - câu nối ra: "Chưa có thủ tục cho hệ $n$ ẩn." (hiện dần)
- **Số đếm:** 40 (đo; 4 ký hiệu nội dòng); trần 40. Câu nối ra trên mặt trang nêu giới hạn của mạch (vòng 1).
- **Ghi chú diễn giả:** giả thiết chung có $\gamma<1$. Theo chuỗi Neumann, mỗi $P_\pi^k$ có phần tử không âm và $\gamma^k\ge0$, nên mọi số hạng $\gamma^kP_\pi^kr_\pi$ không âm và tổng cũng không âm. (A) suy dấu của nghịch đảo từ dấu phần tử của $I-\gamma P_\pi$; ở $\pi_1$, ma trận có $-\tfrac14$ mà nghịch đảo có mọi phần tử dương. (C) quên rằng mọi $\gamma^k$ không âm. Câu nối ra: nghịch đảo tay chỉ làm được ở hệ nhỏ; mạch 4 cần một quy trình lập và giải hệ cho MDP hữu hạn bất kỳ, kèm chi phí. (≈ 130 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch (NT33; câu tự kiểm tra 3 của ghi chú §3); câu nối ra. Lệch dàn ý: câu "$\gamma=1$, chính sách nào suy biến" đã được `L03-3-07` trả lời trên mặt trang (mục 7, lệch 6). **Mục tiêu:** 2. **Liên kết:** ← $\gamma=1$ `L03-3-07`; → mạch 4.
- **Quyết định:** thêm.
**Thời lượng mạch 3:** tiêu đề 0,5; bài toán 2; định nghĩa 2,5; ví dụ ma trận 2; dạng ma trận 2; định lý 3; ý tưởng chứng minh 2,5; $\gamma=1$ 2; câu hỏi 1,5 → 18 phút. Thứ tự: bài toán `L03-3-01` → ví dụ ma trận `L03-3-02` → định nghĩa `L03-3-03` → dạng ma trận → định lý → ý tưởng chứng minh → $\gamma=1$ → câu hỏi (vấn đề → trực giác → ví dụ có số → phát biểu, vòng 1).
- **Vòng chấm deck 1 (2026-12-24):** "Lời giải: B."; phương án C "tùy $\gamma$"; "Chọn đều: ô \"?\" có đúng một giá trị." (lý do ở ghi chú diễn giả). Số đếm sau sửa: 36, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** câu hỏi rút gọn, phương án C "tùy hệ số chiết khấu"; "Kết luận: $\gamma<1$ nên ô \"?\" có đúng một giá trị." Số đếm sau sửa: 38, trần 40.

### Mạch 4. Đánh giá chính sách bằng giải hệ

`#/4`, `data-mach="chinh"`, `data-bai-toan="1"`, 11 trang, 20 phút. Ghi chú `## 4.`. Thuật toán chính `ĐÁNH-GIÁ-GIẢI-HỆ`, vòng rút gọn (ý tưởng và cập nhật tính tay ở `L03-4-01`).

**Dòng dẫn (cho người viết, không lên trang):** mạch gói ba việc của mạch 3 thành thuật toán `ĐÁNH-GIÁ-GIẢI-HỆ` có bốn hàm con, chạy tay trên luôn nhanh, nêu điểm cài đặt và chi phí.

**Câu chuyện.** Hệ có nghiệm duy nhất; khử Gauss tìm nó sau hữu hạn phép tính: trên hệ của $\pi_1$, khử $v(\mathrm M)$ khỏi hàng Nóng, giải, thế ngược, kiểm, ra $(3{,}5;2{,}5)$. Ba việc lập ma trận, giải hệ, kiểm nghiệm thành ba hàm con `LẬP-HỆ`, `GIẢI-TUYẾN-TÍNH`, `KIỂM-PHẦN-DƯ`; hàm thứ tư `TÍNH-Q` lấy $q_\pi$ từ $v_\pi$ theo hệ thức thứ nhất của mạch 2. Chạy trên luôn nhanh: hàng Nóng của $P$ bằng 0, hệ cho $v=(-\tfrac23;-10)$, khớp phép liệt kê của Bài 02, phần dư 0. `TÍNH-Q` cho thấy lái chậm một bước rồi theo luôn nhanh được nhiều hơn luôn nhanh ở cả hai trạng thái. Thuật toán dừng sau hữu hạn phép tính, tốn khoảng $\tfrac23n^3$ phép tính, $n^2$ ô nhớ và cần biết $p$, với $\gamma<1$ để $A$ khả nghịch. Câu hỏi cuối mạch giải hệ của chọn đều, đóng ô "?" của mở đầu. Thuật toán đánh giá một chính sách mỗi lần, chưa cho biết chính sách nào tốt hơn.

**Thứ tự trên deck:** `L03-4-00` → `L03-4-01` → … → `L03-4-10`. Vòng rút gọn: ý tưởng (`L03-4-01`) → listing (`L03-4-02`, `L03-4-03`) → chạy tay (`L03-4-04` … `L03-4-06`) → cài đặt (`L03-4-07`) → đánh giá (`L03-4-08`) → câu hỏi (`L03-4-09`) → bài tập (`L03-4-10`). Ký hiệu trong listing, chạy tay và ghi chú khớp nhau: $P$, $r$, $A=I-\gamma P$, $v$, $q$, $\rho$ (một giá trị phần thưởng), $\eta$ (dung sai).

#### `L03-4-00` Đánh giá chính sách bằng giải hệ (điểm vào mạch 4)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-4"`.
- **Mặt trang:** `span.strand-number` "4."; h2 "Đánh giá chính sách bằng giải hệ"; `p.strand-keys` "hệ tuyến tính lập từ hàm động lực · kiểm nghiệm bằng phần dư · giá trị hành động suy từ giá trị trạng thái · chi phí thời gian và bộ nhớ của phép giải hệ · sự phụ thuộc vào mô hình".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: đánh giá một chính sách là lập rồi giải một hệ tuyến tính, sau hữu hạn phép tính. Thừa hưởng: hệ có đúng một nghiệm. Việc mở đầu: khử từng ẩn trên hệ $2\times2$ của $\pi_1$. Việc của mạch: viết quy trình cho MDP hữu hạn bất kỳ, chạy tay trên luôn nhanh, nêu chi phí. Đầu ra: thuật toán `ĐÁNH-GIÁ-GIẢI-HỆ` và giá trị hành động của luôn nhanh. (≈ 85 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← câu hỏi `L03-3-08`; → ý tưởng `L03-4-01`.
- **Quyết định:** thêm (deck cũ đặt thuật toán trong mạch 6 cùng dạng ma trận; nay tách mạch thuật toán chính theo NT-RL-14).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "khử Gauss · lập hệ · phần dư · giá trị hành động · chi phí bậc ba".

#### `L03-4-01` Ý tưởng: khử từng ẩn, hữu hạn bước
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - câu nối: "Không cộng chuỗi: khử từng ẩn."
  - bảng vết khử ẩn `table.trace.calc` (hình chính của mạch; mỗi hàng `tr.trace-step.fragment`, ô vừa đổi `td.trace-cell-changed`; cột "việc" là quá trình lập → khử → giải → thế ngược → kiểm, mỗi phép biến đổi một hàng):

    | việc | phép tính | kết quả |
    |---|---|---|
    | lập hệ | $(I-\tB{\tfrac12}P_{\pi_1})\tD v=\tA{r_{\pi_1}}$ | $\begin{aligned}\tfrac34\tD v(\mathrm M)-\tfrac14\tD v(\mathrm N)&=\tA2\\-\tfrac14\tD v(\mathrm M)+\tfrac34\tD v(\mathrm N)&=\tA1\end{aligned}$ |
    | **khử Gauss** (Gaussian elimination) | hàng Nóng cộng $\tfrac13$ hàng Mát, $\tfrac13=\tfrac14:\tfrac34$ | $0\cdot\tD v(\mathrm M)+\tfrac23\tD v(\mathrm N)=\tfrac53$ |
    | giải | chia cho $\tfrac23$ | $\tD v(\mathrm N)=2{,}5$ |
    | thế ngược | $\tfrac34\tD v(\mathrm M)=\tA2+\tfrac14\cdot2{,}5$ | $\tD v(\mathrm M)=3{,}5$ |
    | kiểm | hàng Nóng: $-\tfrac14\cdot3{,}5+\tfrac34\cdot2{,}5-\tA1$ | $0$ |

- **Số đếm:** 30 (đo; 0 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 4 A1–A3; toàn bài G2): câu nối nói lý do bỏ chuỗi Neumann (một số hữu hạn phép tính); ô kết quả của hàng khử ghi $0\cdot v(\mathrm M)$ và là `td.trace-cell-changed`, cho thấy một ẩn biến mất; hệ số $\tfrac13$ có đường tính; hàng "kiểm" dùng hàng Nóng, hàng chưa dùng để thế ngược, nên phép kiểm bắt được lỗi ở bước khử. Vòng 2 (mạch 4, tiêu chí Trực quan hóa 7; toàn bài S3): trang dựng lại quanh một bảng vết khử ẩn, mỗi phép biến đổi một hàng hiện dần; cột "việc" thay ba gạch đầu dòng lập–giải–kiểm; tên "khử Gauss" đặt ngay trên hàng khử. Hàng lập hệ dùng hệ của $\pi_1$ ở `L03-3-04`, hai hàng giải, thế ngược cho lại $(3{,}5;2{,}5)$ của chuỗi Neumann `L03-3-05` (ý này đọc ở ghi chú diễn giả để giữ trần). Phép nghịch đảo $2\times2$ bỏ khỏi mặt trang, nên trang ý tưởng và listing cùng một cách giải (hết mâu thuẫn "nghịch đảo ở đây, không tính $A^{-1}$ ở listing"). Một tên mới (khử Gauss); "phần dư" đặt tên ở `L03-4-03`.
- **Ghi chú diễn giả:** mạch 3 cho biết hệ có đúng một nghiệm; ta tìm nó sau hữu hạn phép tính thay vì cộng chuỗi Neumann. Khử Gauss bỏ dần từng ẩn. Cộng $\tfrac13$ lần hàng Mát vào hàng Nóng để hệ số của $v(\mathrm M)$ thành 0: vế trái còn $(\tfrac34-\tfrac1{12})v(\mathrm N)=\tfrac23v(\mathrm N)$, vế phải $1+\tfrac23=\tfrac53$, nên $v(\mathrm N)=2{,}5$. Thế ngược vào hàng Mát: $\tfrac34v(\mathrm M)=2+0{,}625=2{,}625$, nên $v(\mathrm M)=3{,}5$. Hàng cuối thay nghiệm vào hệ: độ lệch bằng 0; độ lệch này có tên ở trang sau. Ví dụ 03.6 của ghi chú lập nghịch đảo $2\times2$ (định thức $\tfrac12$) và được cùng nghiệm; với $n$ lớn, lập nghịch đảo tốn khoảng $2n^3$ phép tính, gấp ba lần khử Gauss (Nhận xét 03.12). Với $n$ trạng thái, khử Gauss làm đúng các bước này: khử lần lượt từng ẩn, rồi thế ngược. (≈ 190 âm tiết)
- **Lý do:** bước 5 của NT-RL-14 cho thuật toán giải hệ (ý tưởng và một cập nhật tính tay, vòng rút gọn), trên $\pi_1$ của mạch 3; vết chạy tay của bước 6 dùng luôn nhanh (`L03-4-04` … `L03-4-06`). Cả hai trên ví dụ chung (TB25). **Mục tiêu:** 3. **Liên kết:** ← tiêu đề mạch, định lý nghiệm duy nhất `L03-3-05`; → listing.
- **Quyết định:** sửa trang nghịch đảo của nhóm `L03R-06-…` (robot thay bằng $\pi_1$; vòng 2: nghịch đảo thay bằng bảng vết khử Gauss, cùng số với Ví dụ 03.6). Nguồn: deck nguồn tr. 48.
- **Vòng chấm deck 1 (2026-12-24):** câu nối "Chọn đều cần thủ tục cho hệ $n$ ẩn; thử trên $\pi_1$, đáp số đã biết."; hai cột: hình mới `gauss-augmented-deck` (`-base`, `-l1`, `-l2`) và bảng việc | kết quả bốn hàng. Số đếm sau sửa: 29, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** câu dẫn nêu **khử Gauss**; bảng còn hai hàng "lập hệ", "kiểm"; alt lớp 1 thêm dòng dưới. Số đếm sau sửa: 26, trần 30.
- **Vòng chấm deck 3 (2026-12-24):** tiêu đề "khử từng ẩn, hữu hạn bước"; hàng "kiểm hàng Nóng". Số đếm sau sửa: 28, trần 30.
#### `L03-4-02` Thuật toán: ĐÁNH-GIÁ-GIẢI-HỆ và LẬP-HỆ
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="giai-he"`, `data-vai="chinh"`, `class="listing"`.
- **Mặt trang:**
  - "**Đầu vào:** hàm động lực của MDP hữu hạn, chính sách, hệ số chiết khấu dưới 1, dung sai $\eta$."
  - "**Đầu ra:** hai hàm giá trị $\tD v$, $\tD q$."
  - `div.algo-listing-cols`, hai `pre.algo-listing` (→ là TAB; `span.algo-name` cho tên thủ tục):
    - cột trái (6 dòng):
      ```
      ĐÁNH-GIÁ-GIẢI-HỆ(p, π, γ, η)
      →(P, r) ← LẬP-HỆ(p, π, η)
      →v ← GIẢI-TUYẾN-TÍNH(P, r, γ)  // nghiệm duy nhất khi γ < 1
      →KIỂM-PHẦN-DƯ(P, r, γ, v, η)  // độ lệch khỏi v = r + γPv
      →q ← TÍNH-Q(p, γ, v)          // q theo v: đổi hành động đầu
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
      →nếu một tổng hàng của P > 1 + η: báo lỗi  // p hợp lệ thì tổng hàng ≤ 1
      →trả (P, r)
      ```
- **Số đếm:** 28 (đo; 3 ký hiệu nội dòng); chữ trong `<pre>` không tính; trần 40. Đầu vào viết bằng chữ (luật cố định ≤ 4 ký hiệu nội dòng); vòng 2: "dưới 1" đưa $\gamma<1$ lên mặt trang mạch 4 và "dung sai $\eta$" nối chữ với đối số (mạch 4, B2); chú thích cuối dòng trong listing gắn mỗi bước với tính chất của nó (vòng 1, mạch 4).
- **Ghi chú diễn giả:** ba việc của mạch trước thành ba hàm con. Thủ tục chính gọi bốn hàm con theo đúng ba việc của mạch 3 cộng một việc mới. `LẬP-HỆ` là định nghĩa ma trận chuyển viết thành vòng lặp: mỗi bộ (hành động, trạng thái kế, phần thưởng) có xác suất dương góp trọng số $w$ vào phần thưởng kỳ vọng của hàng $i$ và, nếu trạng thái kế không kết thúc, vào ô $P_{ij}$. Trạng thái kết thúc không có cột, đúng như ở luôn nhanh. Tổng hàng vượt 1 là lỗi dữ liệu. Thuật toán 03.11 trong ghi chú có cùng tên và cùng dòng. (≈ 130 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (listing đủ bước; listing dài chia hai trang liên tiếp, NT-RL-14 cho phép). Lệch bản giao việc ("listing ≤ 8 dòng"): mỗi cột ≤ 9 dòng, toàn thuật toán 28 dòng chia hai trang (mục 7, lệch 7). **Mục tiêu:** 3. **Liên kết:** ← ý tưởng `L03-4-01`; → ba hàm con còn lại.
- **Quyết định:** sửa `L03R-06-07c` (tách hàm con, đổi tên thành `ĐÁNH-GIÁ-GIẢI-HỆ`, thêm dung sai và kiểm tổng hàng).
- **Vòng chấm deck 1 (2026-12-24):** Đầu ra "$v$; $q$: được hay mất khi đổi hành động đầu."; chú thích "▷ duy nhất: $\gamma<1$, tổng hàng ≤ 1". Số đếm sau sửa: 29, trần 40.
- **Vòng chấm deck 3 (2026-12-24):** Đầu ra "$q$: giá trị khi ấn định hành động đầu." Số đếm sau sửa: 29, trần 40.
#### `L03-4-03` Thuật toán: GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ, TÍNH-Q
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="giai-he"`, `data-vai="chinh"`, `class="listing"`.
- **Mặt trang:**
  - câu nối: "Giải, kiểm nghiệm, rồi tính $\tD q$."
  - "**Phần dư** (residual): độ lệch khi thay nghiệm vào hệ."
  - `div.algo-listing-cols`:
    - cột trái (8 dòng):
      ```
      GIẢI-TUYẾN-TÍNH(P, r, γ)
      →A ← I − γP          // từ v = r + γPv
      →giải Av = r bằng khử Gauss
      →trả v               // không tính A⁻¹

      KIỂM-PHẦN-DƯ(P, r, γ, v, η)
      →e ← ‖v − r − γPv‖∞   // chuẩn cực đại
      →nếu e > η·max(1, ‖r‖∞): báo sai số làm tròn lớn  // dung sai theo cỡ của r
      ```
    - cột phải (5 dòng):
      ```
      TÍNH-Q(p, γ, v)   // làm a trước, sau đó theo π (qua v)
      →với mỗi cặp (s, a):
      →→q(s, a) ← Σ p(s′, ρ | s, a) · [ρ + γ·v(s′)]
      →→        // v(s′) = 0 khi s′ kết thúc
      →trả q
      ```
- **Số đếm:** 16 (đo; 1 ký hiệu nội dòng); trần 40. Một tên mới (phần dư); khử Gauss đã đặt tên và chạy tay ở `L03-4-01` (vòng 2). Chú thích cuối dòng gắn $A$, dung sai và `TÍNH-Q` với tính chất của chúng (vòng 2, mạch 4, B3).
- **Ghi chú diễn giả:** theo định lý nghiệm duy nhất, $A$ khả nghịch khi $\gamma<1$, nên dòng giải luôn cho đúng một nghiệm và nghiệm đó là $v_\pi$. Khử Gauss làm đúng các bước của bảng vết ở trang ý tưởng; lập nghịch đảo rồi nhân tốn gấp khoảng ba lần. Phần dư đo xem nghiệm số có thỏa hệ tới sai số làm tròn; dung sai tương đối theo $\lVert r\rVert_\infty$. `TÍNH-Q` là hệ thức $q_\pi$ theo $v_\pi$: nó không nhận $\pi$, vì hành động đầu được ấn định và chính sách có mặt qua $v$. Thuật toán không có vòng lặp theo sai số nên không có điều kiện dừng nào khác. (≈ 140 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (phần hai của listing). **Mục tiêu:** 3. **Liên kết:** ← listing phần một; → chạy tay.
- **Quyết định:** sửa `L03R-06-07d` (tách `KIỂM-PHẦN-DƯ`, `TÍNH-Q`).
- **Vòng chấm deck 2 (2026-12-24):** bỏ câu dẫn; chú thích "▷ khử cột k = 1..n−1, rồi thế ngược", "▷ ngưỡng tương đối", "▷ ấn định a, rồi theo π (qua v)". Số đếm sau sửa: 10, trần 40.
- **Vòng chấm deck 3 (2026-12-24):** chú thích KIỂM-PHẦN-DƯ "▷ = ‖A(v − v_π)‖∞" và "▷ làm tròn theo cỡ số". Số đếm sau sửa: 10, trần 40.
- **Vòng chấm deck 4 (2026-12-24):** chú thích KIỂM-PHẦN-DƯ "▷ = ‖A(v − v<sub>π</sub>)‖∞, vì Av<sub>π</sub> = r" (chuẩn viết thẳng ngoài phần nghiêng, $\pi$ là chỉ số dưới). Số đếm sau sửa: 10, trần 40.
#### `L03-4-04` Chạy tay: luôn nhanh, LẬP-HỆ
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - câu nối: "Chạy trên luôn nhanh, $\tB\gamma=\tfrac12$, thứ tự $(\mathrm M;\mathrm N)$."
  - hình: `matrix-graph-pinh.svg` (cột trái, khoảng 55%; cùng kiểu `matrix-graph-pi1-deck.svg` của `L03-3-02`; `figure.trace-stack`: `-base`, `-l1` hàng Mát, `-l2` hàng Nóng): bên trái đồ thị M, N, Q (Q ô xám, nhãn "kết thúc"); ba cạnh của luôn nhanh nét liền, nhãn trên cạnh "½, +2" (M→M), "½, +2" (M→N), "1, −10" (N→Q); các cạnh chậm vẽ mờ. Bên phải lưới $P$ (hàng, cột M, N) ghi ½, ½ / 0, 0; cột $r$ ghi 2 / −10; cột "tổng hàng" ghi 1 / 0. Mũi tên cùng màu nối mỗi cạnh với ô của nó; cạnh N→Q chỉ nối tới ô $r$ của Nóng, nhãn "không cột Q". Fragment của mỗi hàng bảng tô đồng thời các cạnh và hàng lưới của trạng thái đó. Nhãn ≤ 5 âm tiết.
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment`; ô đổi `td.trace-cell-changed`:

    | $s$ | phản hồi: $\tC\pi\cdot p$ | $\tA{r_i}$ | hàng $i$ của $P$ | tổng hàng |
    |---|---|---:|---|---:|
    | $\mathrm M$ | $(\mathrm M,2)$: $\tC1\cdot\tfrac12$; $(\mathrm N,2)$: $\tC1\cdot\tfrac12$ | $\tfrac12\cdot2+\tfrac12\cdot2=2$ | $(\tfrac12,\ \tfrac12)$ | $1$ |
    | $\mathrm N$ | $(\mathrm Q,-10)$: $\tC1\cdot1$ | $-10$ | $(0,\ 0)$ | $0$ |

- **Số đếm:** 14 (đo; 2 ký hiệu nội dòng); trần 30 (có hình). Vòng 2 (mạch 4, C5): hình đồ thị → ma trận cho `LẬP-HỆ`, fragment đồng bộ với hàng bảng; cột phản hồi ghi $\pi\cdot p$ để thừa số $\pi=1$ hiện ra; dòng "Hàng Nóng toàn 0" bỏ vì nhãn "không cột Q" trên hình mang ý đó (NT30).
- **Ghi chú diễn giả:** dòng lặp của `LẬP-HỆ` duyệt từng trạng thái. Ở Mát, luôn nhanh chọn nhanh với xác suất 1; hai phản hồi, mỗi phản hồi trọng số $\tfrac12$, góp $\tfrac12\cdot2$ vào $r_{\mathrm M}$ và $\tfrac12$ vào mỗi ô của hàng Mát. Ở Nóng, phản hồi duy nhất là Quá nhiệt với thưởng $-10$; trạng thái kết thúc không có cột nên hàng Nóng của $P$ bằng 0, tổng hàng 0 bằng xác suất 1 kết thúc. Kiểm tổng hàng không báo lỗi (Ví dụ 03.7). (≈ 110 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (chạy tay ngay sau listing, hiện dần, một hàng mỗi trạng thái); vết chạy tay của mạch (luôn nhanh), phần một (NT23). **Mục tiêu:** 3. **Liên kết:** ← listing; → giải hệ.
- **Quyết định:** thêm (deck cũ chạy thuật toán trên robot không có bảng vết).
- **Vòng chấm deck 1 (2026-12-24):** dòng "Luôn nhanh có cạnh sang trạng thái kết thúc; $\gamma=\tfrac12$, thứ tự (M; N)." Số đếm sau sửa: 17, trần 30.
#### `L03-4-05` Chạy tay: GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment`; ô tên hàm con chỉ ghi ở hàng đầu của mỗi nhóm (`rowspan`):

    | hàm | phép tính | kết quả |
    |---|---|---|
    | `GIẢI-TUYẾN-TÍNH` | $A=I-\tB{\tfrac12}P$ | $\begin{pmatrix}\tfrac34&-\tfrac14\\0&1\end{pmatrix}$ |
    |  | khử: hàng Nóng một ẩn | $\tD v(\mathrm N)=\tA{-10}$ |
    |  | hàng Mát, thế $\tD v(\mathrm N)$ | $\tfrac34\tD v(\mathrm M)-\tfrac14(-10)=\tA2$ |
    |  | chuyển vế: $\tA2-\tfrac52$ | $\tfrac34\tD v(\mathrm M)=-\tfrac12$ |
    |  | chia cho $\tfrac34$ | $\tD v(\mathrm M)=-\tfrac23$ |
    | `KIỂM-PHẦN-DƯ` | hàng Mát: $-\tfrac23-\tA2-\tB{\tfrac12}\bigl(\tfrac12(-\tfrac23)+\tfrac12(-10)\bigr)$ | $0$ |
    |  | hàng Nóng: $-10-(\tA{-10})-0$ | $0$ |

  - "**Diễn giải:** khớp phép liệt kê của Bài 02." (hiện dần)
- **Số đếm:** 32 (đo; 0 ký hiệu nội dòng); trần 40. Câu nối bỏ: tiêu đề nêu hai hàm con. Hàng "thế $v(\mathrm N)$" thêm bước thế trước khi chuyển vế (NT23, L14); bảng 7 hàng, mỗi hàng một phép tính (TB31). Vòng 2 (mạch 4, D6): hàng 2 nói bước khử ở đây rỗng (ma trận đã tam giác), nối với bảng vết khử ẩn của `L03-4-01`.
- **Ghi chú diễn giả:** định thức của $A$ là $\tfrac34$, khác 0, như định lý nghiệm duy nhất báo trước. Hàng Nóng của $A$ là $(0,1)$ nên cho ngay $v(\mathrm N)=-10$. Thế vào hàng Mát: $\tfrac34v(\mathrm M)-\tfrac14\cdot(-10)=2$, nên $\tfrac34v(\mathrm M)=-\tfrac12$ và $v(\mathrm M)=-\tfrac23$. Phần dư hàng Mát: tổng trong ngoặc là $\tfrac12(-\tfrac23)+\tfrac12(-10)=-\tfrac{16}3$, nên $-\tfrac23-2+\tfrac83=0$. Bài 02 có cùng giá trị bằng cách liệt kê số bước ở lại Mát (Ví dụ 02.10). (≈ 140 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (một phép tính mỗi dòng, TB31); vết chạy tay của mạch (luôn nhanh), phần hai. **Mục tiêu:** 3. **Liên kết:** ← `LẬP-HỆ`; → `TÍNH-Q`.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** tiêu đề "Chạy tay: GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ"; hàng "hàng Nóng một ẩn: không khử"; KIỂM-PHẦN-DƯ với $-0{,}667$ làm tròn, ngưỡng $\eta=10^{-3}\max(1,10)$, "0,00025 ≤ 0,01: qua". Số đếm sau sửa: 34, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** hàng KIỂM-PHẦN-DƯ thêm bước chuẩn $e=\max(\lvert-0{,}00025\rvert,0)$ (báo cáo chính xác v2); ghi chú diễn giả giải thích $\eta=10^{-3}$. Số đếm sau sửa: 34, trần 40.
- **Vòng chấm deck 3 (2026-12-24):** hàng "hàng Nóng: cột Mát đã 0", "chia cho ¾"; ô ngưỡng "$\eta=10^{-3}$ (ba chữ số)"; dòng "Trực quan. Phần dư $=A(v-v_\pi)$: $\tfrac34\cdot(-0{,}00033)=-0{,}00025$." thay "Diễn giải: khớp Bài 02." (chuyển ghi chú diễn giả). Số đếm sau sửa: 35, trần 40.
- **Vòng chấm deck 4 (2026-12-24):** ô ngưỡng "$10^{-3}\cdot\max(1;10)$". Số đếm sau sửa: 35, trần 40.
#### `L03-4-06` Chạy tay: luôn nhanh, TÍNH-Q
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - câu nối: "Từ $\tD v=(-\tfrac23;-10)$, tính bốn $\tD q$."
  - bảng `table.trace.calc`, mỗi hàng `tr.trace-step.fragment`; hai ô $\tD q$ của cặp "chậm" là `td.trace-cell-changed`:

    | cặp | phép tính | $\tD q$ | $\tD v(s)$ | $\tD q-\tD v$ |
    |---|---|---:|---:|---:|
    | $(\mathrm M,\mathrm{ch})$ | $1\cdot\bigl[\tA1+\tB{\tfrac12}\bigl(-\tfrac23\bigr)\bigr]$ | $\tfrac23$ | $-\tfrac23$ | $\tfrac43$ |
    | $(\mathrm M,\mathrm{nh})$ | $\tfrac12\bigl[\tA2+\tB{\tfrac12}(-\tfrac23)\bigr]+\tfrac12\bigl[\tA2+\tB{\tfrac12}(-10)\bigr]$ | $-\tfrac23$ | $-\tfrac23$ | $0$ |
    | $(\mathrm N,\mathrm{ch})$ | $\tfrac12\bigl[\tA1+\tB{\tfrac12}(-\tfrac23)\bigr]+\tfrac12\bigl[\tA1+\tB{\tfrac12}(-10)\bigr]$ | $-\tfrac53$ | $-10$ | $\tfrac{25}3$ |
    | $(\mathrm N,\mathrm{nh})$ | $1\cdot\bigl[\tA{-10}+\tB{\tfrac12}\cdot0\bigr]$ | $-10$ | $-10$ | $0$ |

  - "**Diễn giải:** chậm ở bước đầu rồi luôn nhanh: lợi tức lớn hơn, nên luôn nhanh chưa tốt nhất." (hiện dần)
- **Số đếm:** 27 (đo; 2 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 4 B1; toàn bài G6): ô phép tính theo đúng dòng `TÍNH-Q` của listing (tổng theo phản hồi của $p\,[\rho+\gamma v(s')]$), giá trị không đổi; "Diễn giải:" rút dữ kiện $q>v$ thành vấn đề của mạch 5. Hai ô tô màu có $q>v$: ghi chú diễn giả nói bằng chữ (NT25).
- **Ghi chú diễn giả:** mỗi dòng là hệ thức $q_\pi$ theo $v_\pi$: phần thưởng một bước cộng $\tfrac12$ lần giá trị kỳ vọng của trạng thái kế. Chậm ở Mát về Mát; chậm ở Nóng về Mát hay ở Nóng, tổng trong ngoặc $-\tfrac13-5=-\tfrac{16}3$; nhanh ở Nóng vào Quá nhiệt, giá trị 0. Hai cặp do luôn nhanh chọn có $q=v$, đúng hệ thức $v_\pi$ theo $q_\pi$ cho chính sách tất định. Hai cặp chậm vượt $v$ một khoảng $\tfrac43$ ở Mát và $\tfrac{25}3$ ở Nóng: đổi hành động đầu thì được nhiều hơn, ở cả hai trạng thái. (≈ 150 âm tiết)
- **Lý do:** bước 6 của NT-RL-14 (hàm con thứ tư); vết chạy tay của mạch (luôn nhanh), phần ba; dữ kiện mở mạch 5. **Mục tiêu:** 3, 4. **Liên kết:** ← giải hệ; → cài đặt.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** Diễn giải theo báo cáo chính xác ("lợi tức kỳ vọng lớn hơn ở cả hai trạng thái"); "Cần so sánh các chính sách." thành dòng riêng. Số đếm sau sửa: 34, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** bảng ba cột cặp | phép tính | $q$ bên hình mới `q-vs-v-bars-deck.svg`; "Cần so sánh các chính sách." chuyển ghi chú diễn giả. Số đếm sau sửa: 25, trần 30.
#### `L03-4-07` Cài đặt: ĐÁNH-GIÁ-GIẢI-HỆ với numpy
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - `ul`:
    - "Thứ tự trạng thái cố định, trạng thái kết thúc không có cột."
    - "Gọi `np.linalg.solve`; lập nghịch đảo tốn gấp ba."
    - "Kiểm $\tB\gamma<1$, tổng hàng và phần dư."
- **Số đếm:** 28 (đo; 1 ký hiệu nội dòng); trần 40. Câu nối bỏ: tiêu đề nêu `numpy`. Vòng 2: lý do không lập nghịch đảo lên mặt trang (ghi chú §4.3, Nhận xét 03.12; mạch 4 A1, toàn bài S3); kiểm $\gamma<1$ có trong mã `giai_tuyen_tinh` (mạch 4, E9); dòng chọn đều chuyển xuống `L03-4-09`, nơi hệ của chọn đều được giải có đường tính (toàn bài S2).
- **Ghi chú diễn giả:** bốn hàm trong ghi chú bài giảng: `lap_he`, `giai_tuyen_tinh`, `kiem_phan_du`, `tinh_q`. Hàm động lực là một từ điển, khóa là cặp (trạng thái, hành động), giá trị là danh sách bộ (xác suất, trạng thái kế, phần thưởng); trạng thái kết thúc không nằm trong danh sách trạng thái nên không có cột và có giá trị 0. `np.linalg.solve` dùng khử Gauss; `np.linalg.inv(A) @ r` cho cùng $v$ nhưng tốn khoảng $2n^3$ phép tính, gấp ba lần. Với luôn nhanh, bốn hàm cho đúng các số vừa tính tay; với chọn đều, cho $v\approx(1{,}41;-4{,}94)$, như phép giải tay ở câu hỏi cuối mạch. (≈ 150 âm tiết)
- **Lý do:** bước 7 của NT-RL-14 (điểm lưu ý, không đoạn mã; luật cố định "Cài đặt" cho bài khái niệm). Ô "?" của `L03-1-05` đóng ở `L03-4-09` (TB3). **Mục tiêu:** 3. **Liên kết:** ← chạy tay; → đánh giá.
- **Quyết định:** thêm (deck cũ không có trang cài đặt).
- **Vòng chấm deck 1 (2026-12-24):** "nghịch đảo tốn gấp ba" ($2n^3$ ở ghi chú diễn giả); "phần dư với $\eta=10^{-9}$". Số đếm sau sửa: 28, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** "Gọi np.linalg.solve, không lập nghịch đảo."; ngưỡng $10^{-9}$ (số thực 64 bit) và $10^{-3}$ (tính tay). Số đếm sau sửa: 38, trần 40.
#### `L03-4-08` Hội tụ: phép giải trực tiếp
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - bảng (không hàng tiêu đề; ô ≤ 6 chữ):

    |  |  |
    |---|---|
    | Dừng | sau hữu hạn phép tính |
    | Thời gian | $\sum_k2(n-k)^2\approx\tfrac23n^3$ phép tính |
    | Bộ nhớ | $n^2$ số |
    | Sai số | chỉ làm tròn, nếu đúng $p$ |
    | Mỗi lần | một chính sách |

  - "**Bảo đảm:** $\tB\gamma<1$ nên $A$ khả nghịch; nghiệm là $\tD{v_\pi}$." (hiện dần)
- **Số đếm:** 35 (đo; 3 ký hiệu nội dòng); vòng 3 (mạch 4 E1; toàn bài G10): ô Thời gian có đường tính (khử ẩn thứ $k$ sửa khoảng $(n-k)^2$ ô, mỗi ô hai phép tính); "Bảo đảm:" bỏ vế làm tròn, đã có ở hàng "Sai số"; trần lint 40 (NT-RL-15(b) cho 50, nhưng lint chỉ cho 40). Câu nối bỏ: hàng "Dừng" đã nói thuật toán không lặp. Vòng 2 (mạch 4, B2): "Bảo đảm:" nêu $\gamma<1$ và nối về định lý nghiệm duy nhất; chữ "khoảng" ở hàng Thời gian bỏ để giữ trần.
- **Ghi chú diễn giả:** bảo đảm đến từ định lý nghiệm duy nhất: $I-\gamma P_\pi$ khả nghịch nên dòng giải cho đúng $v_\pi$; sai số chỉ do số thực máy tính. Chi phí: `LẬP-HỆ` tỉ lệ với số bộ chuyển có xác suất dương, phần dư tốn $n^2$ phép nhân, khử Gauss trên ma trận đầy tốn khoảng $\tfrac23n^3$: $n=324$ ô của CartPole rời rạc hóa cho khoảng $2{,}3\cdot10^7$. Cần biết $p$; khi chỉ có mẫu chuyển phải ước lượng $\hat p$ trước, và nghiệm là giá trị trên MDP ước lượng. So sánh $k$ chính sách cần giải $k$ hệ (Nhận xét 03.12). Với $n=1000$: $\tfrac23\cdot10^9\approx6{,}7\cdot10^8$ phép tính, $10^6$ ô nhớ; với $n=10^6$: cỡ $10^{18}$ phép tính, $10^{12}$ ô nhớ. Hàng "Sai số": nếu $p$ đúng, nghiệm không chệch và không có phương sai vì không lấy mẫu; chỉ còn sai số làm tròn. (≈ 200 âm tiết)
- **Lý do:** bước 8 của NT-RL-14 ("Hội tụ: phép giải trực tiếp", chốt rủi ro 18; "Bảo đảm:" NT19). Hàng "Mỗi lần" là giới hạn mở mạch 5. **Mục tiêu:** 3. **Liên kết:** ← cài đặt; → câu hỏi chi phí.
- **Quyết định:** sửa trang chi phí $O(N^3)$ của nhóm `L03R-06-…`. Nguồn: deck nguồn tr. 48.
- **Vòng chấm deck 1 (2026-12-24):** hai cột: bảng bốn hàng và hình mới `gauss-cost-staircase-deck.svg`; $\sum_{k=1}^{n-1}$; hàng "Mỗi lần" chuyển ghi chú diễn giả. Số đếm sau sửa: 27, trần 30.
- **Vòng chấm deck 4 (2026-12-24):** bảng thêm hàng "Lấy mẫu | không". Số đếm sau sửa: 30, trần 30.
#### `L03-4-09` Câu hỏi: LẬP-HỆ và ô "?" của chọn đều
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Chọn đều: `LẬP-HỆ` cho hàng Nóng nào, hệ cho giá trị nào?"
  - "**Lời giải:** trọng số là xác suất chọn nhân xác suất phản hồi:" (hiện dần)
  - hiển thị (hiện dần; `aligned`, hai dòng): $$\begin{aligned}w&=\tC{\tfrac12}\cdot\tfrac12,\ \ \tC{\tfrac12}\cdot\tfrac12,\ \ \tC{\tfrac12}\cdot1\ \Rightarrow\ (\tfrac14;\,\tfrac14)\\\tA{r_{\mathrm N}}&=\tfrac14\cdot\tA1+\tfrac14\cdot\tA1+\tfrac12\cdot(\tA{-10})=\tA{-4{,}5}\end{aligned}$$
  - hiển thị (hiện dần; `aligned`, hai dòng; hàng Mát lấy từ `L03-3-03`): $$\begin{aligned}\bigl(I-\tB{\tfrac12}P\bigr)\tD v=\begin{pmatrix}\tfrac58&-\tfrac18\\[2pt]-\tfrac18&\tfrac78\end{pmatrix}\tD v&=\tA{\begin{pmatrix}1{,}5\\-4{,}5\end{pmatrix}}\\\tfrac{17}{20}\tD v(\mathrm N)=\tA{-4{,}5}+\tfrac15\cdot\tA{1{,}5}\ \Rightarrow\ \tD v&=\bigl(\tfrac{24}{17};\,-\tfrac{84}{17}\bigr)\approx(1{,}41;\,-4{,}94)\end{aligned}$$
  - "Ô "?" của bài toán đã điền." (hiện dần)
- **Số đếm:** 33 (đo; 0 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 4 D1): hiển thị thứ hai cho $A=I-\tfrac12P$ và một bước khử (hàng Nóng cộng $\tfrac15$ hàng Mát), nên $(\tfrac{24}{17};-\tfrac{84}{17})$ có đường tính; dòng "Thêm hàng Mát đã có:" bỏ. Vòng 2: tiêu đề khớp nội dung (mạch 4 D7, toàn bài M4); thừa số $\pi\cdot p$ hiện ra ở dòng $w$ (mạch 4 D7); hệ của chọn đều giải có đường tính và đóng ô "?" của `L03-1-05` (toàn bài S2, mạch 4 E9). Dòng "Tổng hàng ½…" bỏ: `L03-3-02` đã nói ý này.
- **Ghi chú diễn giả:** chọn đều ở Nóng: chậm với xác suất $\tfrac12$, về Mát hay ở lại Nóng, mỗi nhánh $\tfrac12$, nên trọng số $w=\tfrac12\cdot\tfrac12=\tfrac14$ cho mỗi nhánh, thưởng 1; nhanh với xác suất $\tfrac12$, vào Quá nhiệt chắc chắn, trọng số $\tfrac12\cdot1$, thưởng $-10$, không có cột. Hàng Nóng của ma trận là $(\tfrac14;\tfrac14)$, tổng $\tfrac12$, đúng bằng 1 trừ xác suất kết thúc; lỗi thường gặp là chia lại để tổng hàng bằng 1. Hàng Mát, như ở trang định nghĩa: $(\tfrac34;\tfrac14)$, thưởng $1{,}5$. Ma trận của hệ là $I-\tfrac12P$; nhân hai hàng với 8: $5v(\mathrm M)-v(\mathrm N)=12$, $-v(\mathrm M)+7v(\mathrm N)=-36$. Khử $v(\mathrm M)$: hàng hai cộng $\tfrac15$ hàng một, $\tfrac{34}5v(\mathrm N)=-\tfrac{168}5$, nên $v(\mathrm N)=-\tfrac{84}{17}$; thế ngược, $v(\mathrm M)=\tfrac{24}{17}$. Đây là Bài tập 03.3 của ghi chú. (≈ 200 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch (sau "Hội tụ: …", dàn ý); kết quả cụ thể (NT33); đóng bài toán mở đầu (TB3). **Mục tiêu:** 3. **Liên kết:** ← đánh giá; → bài tập.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** công thức canh hàng thêm dòng thế ngược. Số đếm sau sửa: 26, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** dựng lại: câu hỏi LẬP-HỆ hàng Nóng của chọn đều; Lời giải trọng số $\pi\cdot p$; hình mới `gauss-uniform-deck` (`-base`, `-l1`, `-l2`); kết quả $v_{\pi_{\mathrm{deu}}}\approx(1{,}41;-4{,}94)$. Số đếm sau sửa: 28, trần 30.
- **Vòng chấm deck 3 (2026-12-24):** dấu ngoặc dưới ba trọng số "→M", "→N", "→Q"; hình `short-l` (chữ ≥ 15 px sau khi hình rộng ra). Số đếm sau sửa: 28, trần 30.
#### `L03-4-10` Bài tập: phương trình Bellman trên lưới 5×5
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="giai-he"`.
- **Mặt trang:**
  - hình: `gridworld-5x5-slide.svg` (hai ô: (a) động lực, (b) $v_\pi$ với $\gamma=0{,}9$; rộng ≥ 900 px)
  - "Bài tập 03.11 (Sutton và Barto, Bài tập 3.14)."
  - "Chọn đều bốn hướng, $\tB\gamma=0{,}9$; động lực và phần thưởng ở hình trái."
  - "Viết phương trình Bellman tại ô giữa; kiểm giá trị $0{,}7$ từ bốn ô kề (hình phải)."
  - "**Gợi ý:** trong `LẬP-HỆ`, hàng của ô giữa có bốn số $\tfrac14$." (hiện dần)
  - câu nối ra: "Chưa biết chính sách nào tốt hơn."
- **Số đếm:** 58 (đo; 3 ký hiệu nội dòng); trần 60 (trang "Bài tập: …" không có lời giải). Vòng 2 (mạch 4, E11): câu nối ra không lặp hàng "Mỗi lần" của `L03-4-08`; nêu giới hạn mà mạch 5 nhận.
- **Ghi chú diễn giả (NT-RL-10):** dữ kiện theo Sutton và Barto, Ví dụ 3.5: hành động đưa ra ngoài lưới giữ nguyên ô, thưởng $-1$; từ A mọi hành động sang A′ thưởng $+10$; từ B sang B′ thưởng $+5$; mọi chuyển khác thưởng 0. Gợi ý: ô giữa không chạm biên và không phải A, B, nên mọi phần thưởng bằng 0 và phương trình chỉ còn trung bình của bốn giá trị kề nhân $\gamma$. Lời giải ở Bài tập 03.11 trong tệp bài tập; với $n=25$, `ĐÁNH-GIÁ-GIẢI-HỆ` cho toàn bộ hình phải. (≈ 130 âm tiết)
- **Lý do:** "Bài tập: …" cuối mạch thuật toán (NT-RL-14 bước 10, luật cố định; tin của điều phối viên: 03.11 cuối mạch 4); câu nối ra của mạch. **Mục tiêu:** 3. **Liên kết:** ← câu hỏi; → mạch 5.
- **Quyết định:** sửa `L03R-06-07e` (lưới $5\times5$ từ trang ví dụ thành trang bài tập, hình `gridworld-5x5-slide.svg`).
**Thời lượng mạch 4:** tiêu đề 0,5; ý tưởng, giải một lần 2; listing 2,5 + 2; `LẬP-HỆ` 1,5; giải và phần dư 2,5; `TÍNH-Q` 2; cài đặt 2; hội tụ 2; câu hỏi 1,5; bài tập 1,5 → 20 phút.
- **Vòng chấm deck 3 (2026-12-24):** bỏ "Chưa biết chính sách nào tốt hơn." (L03-5-01 tự nêu bài toán). Số đếm sau sửa: 53, trần 60.

### Mạch 5. Thứ tự giữa các chính sách và giá trị tối ưu

`#/5`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 7 trang, 11 phút. Ghi chú `## 5.`. Mở vòng cải tiến (bước 9 của NT-RL-14).

**Dòng dẫn (cho người viết, không lên trang):** mạch so sánh các chính sách theo từng trạng thái, cho thấy đó là thứ tự bộ phận, và định nghĩa giá trị tối ưu, chính sách tối ưu.

**Câu chuyện.** Giải hệ cho bốn chính sách tất định ở $\gamma=\tfrac12$ cho thấy $\pi_1$ lớn nhất ở cả hai trạng thái. Với $\gamma=0$, giá trị là phần thưởng một bước: luôn nhanh hơn luôn chậm ở Mát nhưng kém ở Nóng, nên hai chính sách không so sánh được, còn $\pi_1$ vẫn trội cả hai. So sánh ở mọi trạng thái cùng lúc là một thứ tự bộ phận. Giá trị tối ưu lấy cận trên trên mọi chính sách, riêng ở từng trạng thái; chính sách tối ưu phải đạt cận trên đó ở mọi trạng thái cùng lúc, và vô số chính sách ngẫu nhiên không liệt kê được.

**Thứ tự trên deck:** `L03-5-00` → `L03-5-01` → … → `L03-5-06`.

**Chu trình TB27:** bài toán (`L03-5-01`) → trực quan (`L03-5-02`, hình hai nhóm cột) → định nghĩa (`L03-5-03`, `L03-5-04`, `L03-5-05`) → kết quả (dòng "Lưu ý:" `L03-5-05`, từ Nhận xét 03.15) → ví dụ (`L03-5-02`; dòng $\gamma=0$ ở `L03-5-04`) → kiểm tra (`L03-5-06`). Từ ví dụ sang công thức: so từng cột của hình thành bất đẳng thức theo từng thành phần; cột cao nhất ở mỗi nhóm thành $\sup$ riêng ở mỗi trạng thái.

#### `L03-5-00` Thứ tự giữa các chính sách và giá trị tối ưu (điểm vào mạch 5)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-5"`.
- **Mặt trang:** `span.strand-number` "5."; h2 "Thứ tự giữa các chính sách và giá trị tối ưu"; `p.strand-keys` "thứ tự bộ phận theo giá trị ở từng trạng thái · cặp chính sách không so sánh được · giá trị tối ưu lấy riêng ở từng trạng thái · giá trị hành động tối ưu · chính sách tối ưu trội mọi chính sách".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: một chính sách tốt hơn chính sách khác khi giá trị của nó lớn hơn hoặc bằng ở mọi trạng thái. Thừa hưởng: thuật toán giải hệ, và giá trị hành động lớn hơn giá trị trạng thái ở luôn nhanh. Việc của mạch: định nghĩa thứ tự, giá trị tối ưu, chính sách tối ưu. Đầu ra: $v_*$, $q_*$ và câu hỏi một chính sách có đạt $v_*$ ở mọi trạng thái hay không. (≈ 90 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← bài tập `L03-4-10`; → bảng bốn chính sách.
- **Quyết định:** thêm (deck cũ không có phần tối ưu).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "so sánh hai chính sách · thứ tự bộ phận · $v_*$ · $q_*$ · chính sách tối ưu".

#### `L03-5-01` Bài toán: chính sách nào tốt nhất
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - câu nối: "`ĐÁNH-GIÁ-GIẢI-HỆ` cho bốn chính sách:"
  - bảng ($\gamma=\tfrac12$, kết quả của `ĐÁNH-GIÁ-GIẢI-HỆ`; số lớn nhất mỗi cột giá trị in đậm):

    |  | Ở Mát | Ở Nóng | $\tD v(\mathrm M)$ | $\tD v(\mathrm N)$ |
    |---|---|---|---:|---:|
    | $\tC{\pi_1}$ | nhanh | chậm | $\mathbf{3{,}5}$ | $\mathbf{2{,}5}$ |
    | $\tC{\pi_{\mathrm{ch}}}$ | chậm | chậm | $2$ | $2$ |
    | $\tC{\pi_2}$ | chậm | nhanh | $2$ | $-10$ |
    | $\tC{\pi_{\mathrm{nh}}}$ | nhanh | nhanh | $-\tfrac23$ | $-10$ |

  - hiển thị (hiện dần; đường tính hai hàng mới): $$\tD{v_{\pi_{\mathrm{ch}}}}=\textstyle\sum_k\tB{(\tfrac12)^k}\cdot\tA1=(2;\,2),\qquad\tD{v_{\pi_2}}(\mathrm M)=\tA1+\tB{\tfrac12}\tD{v_{\pi_2}}(\mathrm M)=2,\quad\tD{v_{\pi_2}}(\mathrm N)=\tA{-10}$$
  - "Trong bốn chính sách, $\tC{\pi_1}$ lớn nhất ở cả hai trạng thái." (hiện dần)
- **Số đếm:** 29 (đo; 1 ký hiệu nội dòng); trần 40. Vòng 2 (mạch 5; toàn bài M3/S5): câu nối gọi đích danh thuật toán của mạch 4 (hết mâu thuẫn "câu nối bỏ" của bản trước); hai hàng $\pi_{\mathrm{ch}}$, $\pi_2$ có đường tính; "trong bốn" chặn cách hiểu "$\pi_1$ tối ưu". Nhãn "(luôn nhanh)" bỏ: hai cột hành động đã nói chính sách chọn gì. $\gamma=\tfrac12$ ghi ở chú thích bảng.
- **Ghi chú diễn giả:** đã đánh giá được từng chính sách; nay cần so sánh chúng. Xe đua có $2^2=4$ chính sách tất định. Ba dòng lấy từ các phép giải đã làm: $\pi_1$ bằng nghịch đảo, luôn chậm vì mỗi bước thưởng 1, luôn nhanh bằng thuật toán. Dòng của $\pi_2$: ở Nóng lái nhanh vào Quá nhiệt ngay, $v(\mathrm N)=-10$; ở Mát lái chậm, thưởng 1 và ở lại Mát. Ở Mát, hai chính sách lái nhanh đứng đầu và cuối bảng: hành động tốt ở một trạng thái phụ thuộc hành động ở trạng thái kia (Ví dụ 03.8). Bài toán điều khiển của Nhận xét 02.17: chọn chính sách tốt nhất khi giá trị là một vector. (≈ 140 âm tiết)
- **Lý do:** bài toán của TB27; bảng là kết quả thuật toán, chỉ $\pi_2$ có dòng tính (dàn ý). **Mục tiêu:** 4. **Liên kết:** ← tiêu đề mạch; → ví dụ $\gamma=0$.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** hàng $\pi_{\mathrm{deu}}$ $(1{,}41;-4{,}94)$, tô ô đổi; bỏ dòng dẫn xuất; "Còn vô số chính sách ngẫu nhiên ngoài bảng." Số đếm sau sửa: 38, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** tiêu đề cột "Mát", "Nóng"; "π1 không kém cả năm; còn vô số chính sách ngẫu nhiên." Số đếm sau sửa: 39, trần 40.
#### `L03-5-02` Ví dụ: $\gamma=0$, ghép hành động tốt hơn ở từng trạng thái
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Mọi cặp trên so sánh được; thử $\tB\gamma=0$."
  - "$\tB\gamma=0$: chỉ còn thưởng một bước."
  - hiển thị (`aligned`, hiện dần từng dòng): $$\begin{aligned}\tD{v_{\pi_{\mathrm{ch}}}}&=\bigl(\tA{r(\mathrm M,\mathrm{ch})};\,\tA{r(\mathrm N,\mathrm{ch})}\bigr)=(1;\,1)\\\tD{v_{\pi_{\mathrm{nh}}}}&=\bigl(\tA{r(\mathrm M,\mathrm{nh})};\,\tA{r(\mathrm N,\mathrm{nh})}\bigr)=(2;\,-10)\\\tD{v_{\pi_1}}&=\bigl(\tA{r(\mathrm M,\mathrm{nh})};\,\tA{r(\mathrm N,\mathrm{ch})}\bigr)=(2;\,1)\\\tD{v_{\pi_2}}&=\bigl(\tA{r(\mathrm M,\mathrm{ch})};\,\tA{r(\mathrm N,\mathrm{nh})}\bigr)=(1;\,-10)\end{aligned}$$
  - hình: `gamma0-values-deck.svg` (rộng ≥ 900 px; hiện sau dòng tính; `figure.trace-stack`: `-base`, `-l1` hai mũi tên "hơn", `-l2` vạch "cao nhất"; $\pi_2$ chỉ có ở dòng tính): hai nhóm Mát, Nóng, mỗi nhóm ba cột luôn chậm, luôn nhanh, $\pi_1$, số ghi trên đầu cột; cột $-10$ cắt bằng dấu gãy trục; cột phân biệt bằng mẫu tô kèm nhãn; một fragment vẽ mũi tên "hơn" giữa luôn nhanh và luôn chậm ở mỗi nhóm, hai mũi tên ngược chiều; fragment cuối vẽ vạch ngang đứt trên mỗi nhóm ở chiều cao cột cao nhất (Mát 2, Nóng 1), nhãn "cao nhất"; nhãn cột ghi kèm ký hiệu ("luôn chậm $\pi_{\mathrm{ch}}$")
  - "$\tC{\pi_{\mathrm{nh}}}$ lớn hơn $\tC{\pi_{\mathrm{ch}}}$ ở Mát, nhỏ hơn ở Nóng và theo tổng." (hiện dần)
- **Số đếm:** 27 (đo; 4 ký hiệu nội dòng); trần 30 (có hình); vòng 3 (mạch 5): lý do $\gamma=0$ đứng trước phép tính dùng nó; dòng cuối thêm "theo tổng" ($-8<2$), gốc của phương án (B) ở `L03-5-06` và của định nghĩa theo mọi trạng thái; nhãn hình đều ≤ 5 âm tiết. Vòng 2 (mạch 5): dòng "$\gamma=0$: chỉ còn thưởng một bước" cho lý do chọn $\gamma=0$ (cùng dòng "Trực quan." của `L03-2-04`); thêm hàng $\pi_2$ cho đủ bốn điểm của hình `L03-5-05`; fragment "cao nhất" là trực giác của nhãn (1) ở `L03-5-04`.
- **Ghi chú diễn giả:** với $\gamma=0$, lợi tức chỉ còn phần thưởng đầu, nên giá trị của chính sách tất định là phần thưởng kỳ vọng của hành động nó chọn. Đọc hình: hai nhóm cột theo trạng thái; ở Mát cột luôn nhanh cao hơn cột luôn chậm, ở Nóng thứ tự đảo lại. Cột $\pi_1$ cao bằng cột cao nhất ở cả hai nhóm. Trong sáu cặp chính sách tất định, chỉ cặp luôn chậm và luôn nhanh có mỗi bên hơn ở một trạng thái; $\pi_2$ cho $(1;-10)$ (Ví dụ 03.9). (≈ 120 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch (NT23; chốt rủi ro 7: phản ví dụ dựng trên ví dụ chung); trực quan của TB27 bằng hình (NT30). **Mục tiêu:** 4. **Liên kết:** ← bảng bốn chính sách; → định nghĩa thứ tự.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** ba dòng hiển thị; "$\gamma=0$: giá trị là thưởng một bước."; hai dòng hiện dần so $\pi_{\mathrm{nh}}$, $\pi_{\mathrm{ch}}$, $\pi_1$. Số đếm sau sửa: 25, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** tiêu đề "Ví dụ: $\gamma=0$, ghép hành động tốt hơn ở từng trạng thái"; bỏ hai dòng hiện dần so sánh; alt "ghi ghép". Số đếm sau sửa: 15, trần 30.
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
- **Vòng chấm deck 1 (2026-12-24):** hai cột với hình mới `order-quadrants-gamma0` (`-base`, `-l1`); "thứ tự bộ phận (partial order)"; "Ý nghĩa" chuyển ghi chú diễn giả. Số đếm sau sửa: 26, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** định nghĩa kết thúc "ở mọi trạng thái xuất phát." Số đếm sau sửa: 28, trần 30.

#### `L03-5-04` Định nghĩa: hàm giá trị tối ưu (optimal value function)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Với $\Pi$ là mọi chính sách trên trạng thái, kể cả ngẫu nhiên:"
  - hiển thị (công thức trung tâm của mạch): $$\tD{v_*}(s)=\underbrace{\sup_{\tC\pi\in\Pi}}_{(1)}\tD{v_\pi}(s),\qquad\underbrace{\tD{q_*}(s,a)}_{(2)}=\sup_{\tC\pi\in\Pi}\tD{q_\pi}(s,a)$$
  - chú giải: "(1) cận trên đúng, lấy riêng ở từng trạng thái · (2) hành động đầu ấn định"
  - "**Trực quan.** $\tB\gamma=0$:" (hiện dần)
  - hiển thị (hiện dần): $$\tD{v_\pi}(s)=\sum_a\tC{\pi(a\mid s)}\,\underbrace{\tA{r(s,a)}}_{=\,\tD{q_\pi}(s,a)\,=\,\tD{q_*}(s,a)}\le\max_a\tA{r(s,a)}$$
  - "$\tC{\pi_1}$ đạt cận này: $\tD{v_*}=(2;\,1)$." (hiện dần)
- **Số đếm:** 39 (đo; 4 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 5): nhãn dưới $r(s,a)$ thêm khâu $q_\pi$ (ở $\gamma=0$, $q_\pi=r$ không chứa $\pi$), tránh cách nhớ sai $v_\pi=\sum_a\pi\,q_*$. Dòng thay số $\gamma=0$ thành bất đẳng thức hiển thị, có đường tính cho $(2;1)$ và phủ cả chính sách ngẫu nhiên (vòng 1, mạch 5); nhãn (2) cho $q_*$. Vòng 2 (mạch 5): "cận trên đúng" (thuật ngữ của ghi chú); dòng cuối nói có chính sách đạt cận; nhãn $=q_*(s,a)$ cho $q_*$ một con số ở $\gamma=0$ ($q_*=r$, ví dụ $q_*(\mathrm N,\mathrm{nh})=-10$).
- **Ghi chú diễn giả:** cận trên lấy trên mọi chính sách, riêng ở từng trạng thái. Cận trên đúng hữu hạn vì mọi giá trị bị chặn bởi $R_{\max}/(1-\gamma)$ (Nhận xét 02.16); $v_*=0$ ở trạng thái kết thúc. Lớp chính sách là chính sách trên trạng thái của Bài 02, kể cả ngẫu nhiên; chính sách phụ thuộc lịch sử không cho giá trị lớn hơn, ghi chú nêu ở phần đọc thêm. Dòng $\gamma=0$: không chính sách nào nhận hơn $\max_ar(s,a)$ ở bước đầu, $\pi_1$ chọn đúng hành động đạt cực đại đó ở mỗi trạng thái (Định nghĩa 03.14; Bài tập 03.4). (≈ 130 âm tiết)
- **Lý do:** công thức trung tâm của mạch (NT31: nhãn, chú giải, dòng "Trực quan." kiêm dòng thay số). **Mục tiêu:** 4. **Liên kết:** ← thứ tự; → chính sách tối ưu.
- **Quyết định:** thêm. Nguồn: `lecture04-solving-MDP.pdf` tr. 4 (định nghĩa $v_*$, $q_*$).
- **Vòng chấm deck 1 (2026-12-24):** Trực quan $\gamma=0$ đi trước (công thức canh hàng); định nghĩa không dấu ngoặc dưới, chú giải "sup … · $q_*$ …", $\sup$ dạng `\textstyle`; bảng $q_*$ và "$\pi_1$ đạt cận: $v_*=(2;1)$". Số đếm sau sửa: 40, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** Trực quan "$\gamma=0$: trung bình không vượt lớn nhất; $q_\pi=r$."; định nghĩa nêu $\Pi$ gồm cả chính sách ngẫu nhiên; bảng $q_*=r$, $v_*$; "π1 đạt cận." Số đếm sau sửa: 40, trần 40.
- **Vòng chấm deck 3 (2026-12-24):** "trung bình không vượt cực đại" (cùng chữ với mạch 6 và Tổng kết). Số đếm sau sửa: 40, trần 40.
#### `L03-5-05` Định nghĩa: chính sách tối ưu (optimal policy)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - hình: `value-plane-gamma0.svg` (rộng ≥ 900 px; tệp mới): trục ngang $v(\mathrm M)$ từ 0 đến 2,5, trục đứng $v(\mathrm N)$ từ $-10$ đến 1,5, gãy trục giữa $-9$ và $0$; bốn điểm màu chính sách, mỗi điểm một hình dạng, nhãn kèm ký hiệu: luôn chậm $(1;1)$, luôn nhanh $(2;-10)$, $\pi_2$ $(1;-10)$, $\pi_1$ $(2;1)$; hình chữ nhật tô nhạt $[1;2]\times[-10;1]$, nhãn "chính sách ngẫu nhiên". Fragment 1: vạch dọc đứt tại $v(\mathrm M)=2$, nhãn "cao nhất ở Mát"; vạch ngang đứt tại $v(\mathrm N)=1$, nhãn "cao nhất ở Nóng"; hai vạch gặp nhau ở ngôi sao rỗng màu giá trị, nhãn "$v_*$". Fragment 2: $\pi_1$ trùng ngôi sao, góc dưới–trái của ngôi sao tô nhạt, nhãn "$\pi_1$ tối ưu". Nhãn ≤ 5 âm tiết.
  - "**Định nghĩa.** $\tC{\pi_*}$ là **chính sách tối ưu** nếu $\tD{v_{\pi_*}}=\tD{v_*}$ ở mọi trạng thái."
  - "**Lưu ý:** hai cực đại có thể thuộc hai chính sách; $\tC{\pi_*}$ phải ở giao điểm." (hiện dần cùng fragment 1, trước fragment 2)
- **Số đếm:** 30 (đo; 3 ký hiệu nội dòng); trần 30 (có hình). Vòng 3 (mạch 5): dòng "Với $\gamma=0$, $\pi_1$ tối ưu." bỏ, nhãn "$\pi_1$ tối ưu" của lớp `-l2` mang ý đó; "Lưu ý:" nêu hệ quả của Nhận xét 03.15 ($\pi_*$ ở giao hai vạch) và hiện trước lớp `-l2`. Vòng 2 (mạch 5, Trực quan hóa): mặt phẳng giá trị vẽ $v_*$ là giao của hai cực đại riêng và $\pi_1$ đạt nó; dòng "Lưu ý:" rút gọn vì hai vạch trên hình mang ví dụ của Nhận xét 03.15. Câu nối bỏ (tiêu đề đủ; ý "cần một chính sách đạt $v_*$" ở ghi chú diễn giả).
- **Ghi chú diễn giả:** có $v_*$, cần một chính sách đạt nó. Chính sách tối ưu là chính sách tốt hơn hoặc bằng mọi chính sách trong $\Pi$. Định nghĩa không nói chính sách đó tồn tại: $v_*$ lấy $\sup$ riêng ở từng trạng thái, cận trên có thể không đạt, và nếu đạt ở mỗi trạng thái thì có thể bởi những chính sách khác nhau. Liệt kê và giải hệ cho từng chính sách như bảng đầu mạch không dùng được, vì $\Pi$ chứa vô số chính sách ngẫu nhiên; với $\lvert\mathcal A\rvert$ hành động và $n$ trạng thái, riêng chính sách tất định đã có $\lvert\mathcal A\rvert^n$ (Nhận xét 03.15). (≈ 140 âm tiết)
- **Lý do:** định nghĩa thứ ba của mạch; dòng "Lưu ý:" là Nhận xét 03.15, giới hạn mở mạch 6. Lệch dàn ý: dàn ý đặt Nhận xét trên trang riêng (trang 6) và định nghĩa chính sách tối ưu trong trang định nghĩa $v_*$; storyboard tách định nghĩa chính sách tối ưu ra trang này và gộp Nhận xét vào dòng "Lưu ý:" để trang $v_*$ dưới trần (mục 7, lệch 8). **Mục tiêu:** 4. **Liên kết:** ← giá trị tối ưu; → câu hỏi.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** hình lên trước (lớp 1, 2); định nghĩa và Lưu ý ở hiện dần 3; alt cập nhật. Số đếm sau sửa: 30, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** Lưu ý "$\gamma>0$: hành động tốt còn tùy trạng thái kế; π* vẫn tồn tại (Szepesvári, 2010)." Số đếm sau sửa: 28, trần 30.
- **Vòng chấm deck 3 (2026-12-24):** định nghĩa dùng thứ tự của `L03-5-03`: "$\pi_*$ tối ưu nếu tốt hơn hoặc bằng mọi chính sách: $v_{\pi_*}=v_*$." Số đếm sau sửa: 30, trần 30.
#### `L03-5-06` Câu hỏi: so sánh hai chính sách
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Điều nào đúng?"
  - hiển thị: $$\tD{v_\pi}=(3;\,0),\qquad\tD{v_{\pi'}}=(2;\,2)$$
  - `ol type="A"`: "$\tC\pi$: hơn ở trạng thái đầu" · "$\tC{\pi'}$, vì tổng lớn hơn" · "không so sánh được; $\tD{v_*}\ge(3;2)$"
  - "**Lời giải:** (C); mỗi bên hơn một trạng thái." (hiện dần)
  - câu nối ra: "Ngoài $\tB\gamma=0$, chưa chặn được vô số chính sách." (hiện dần)
- **Số đếm:** 40 (đo; 4 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 5): câu nối ra nói chỗ cách chặn của `L03-5-04` hỏng (chỉ dùng được ở $\gamma=0$), bù bằng phương án (A) ngắn hơn. Dữ kiện lên công thức hiển thị (luật cố định ≤ 4 ký hiệu nội dòng); câu nối ra trên mặt trang (vòng 1). Vòng 2 (mạch 5): "Lời giải:" nêu lý do (mỗi bên hơn ở một trạng thái).
- **Ghi chú diễn giả:** $3>2$ ở trạng thái thứ nhất nhưng $0<2$ ở trạng thái thứ hai, nên hai chính sách không so sánh được. (A) so ở trạng thái xuất phát, (B) so bằng tổng: cả hai cho thứ tự toàn phần nhưng phụ thuộc lựa chọn, như ở luôn chậm và luôn nhanh. Theo định nghĩa, $v_*\ge v_\pi$ và $v_*\ge v_{\pi'}$ ở từng trạng thái, nên $v_*\ge(3;2)$; chưa biết có chính sách nào đạt $(3;2)$ hay không. Câu nối ra: cần một phương trình nhận ra chính sách tối ưu mà không liệt kê. (≈ 130 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch (NT33; hiểu nhầm có nguồn: câu tự kiểm tra 1 và đoạn sau Định nghĩa 03.13 của ghi chú). Lệch dàn ý: câu của dàn ý dùng đúng hai chính sách mà `L03-5-02` (hai mũi tên "hơn" ngược chiều) và dòng thứ ba của `L03-5-03` đã trả lời; câu mới dùng số mới và kiểm thêm $\sup$ riêng ở từng trạng thái (mục 7, lệch 6). **Mục tiêu:** 4. **Liên kết:** ← chính sách tối ưu; → mạch 6.
- **Quyết định:** thêm.
**Thời lượng mạch 5:** tiêu đề 0,5; bài toán 2; ví dụ 2; thứ tự 1,5; giá trị tối ưu 2; chính sách tối ưu 1,5; câu hỏi 1,5 → 11 phút.
- **Vòng chấm deck 1 (2026-12-24):** ba phương án mới; "Lời giải: C: mỗi bên hơn một trạng thái."; "$\gamma>0$: chưa chặn được vô số chính sách." Số đếm sau sửa: 39, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** dữ kiện $v_\pi=(3;0)$, $v_{\pi'}=(2;2)$ thành một dòng hiển thị; ba phương án ngắn; cận $v_*\ge(3;2)$; `compact`. Số đếm sau sửa: 37, trần 40.
- **Vòng chấm deck 3 (2026-12-24):** "trung bình ≤ cực đại". Số đếm sau sửa: 37, trần 40.

### Mạch 6. Phương trình Bellman tối ưu

`#/6`, `data-mach="cai-tien"`, `data-bai-toan="1"`, 14 trang, 28 phút. Ghi chú `## 6.`. Cải tiến (bước 9 của NT-RL-14), không có listing; kết bằng "Câu hỏi:", "Bài tập: …" và bài tổng hợp có lời giải (bước 10; TB32: mạch nội dung cuối).

**Dòng dẫn (cho người viết, không lên trang):** mạch thay trung bình theo chính sách bằng cực đại theo hành động, chứng minh một nghiệm của phương trình tối ưu chứng nhận chính sách tham lam là tối ưu, áp vào xe đua, nêu giới hạn của phép giải trực tiếp, và kết bằng bài tổng hợp có lời giải.

**Câu chuyện.** Chính sách ngẫu nhiên của xe đua lấp kín một hình vuông; phép liệt kê chỉ chạm bốn góc. Nếu từ bước sau tác tử đã hành động tối ưu, bước đầu chỉ cần chọn hành động cho số lớn nhất: tầng hành động của phương trình Bellman đổi từ trung bình sang cực đại, tầng phản hồi giữ nguyên. Nếu một vector thỏa phương trình đó, chính sách tham lam theo nó có đúng giá trị ấy, và mọi chính sách khác không vượt, nhờ nghịch đảo không âm của chuỗi Neumann; vậy vector là $v_*$. Trên xe đua, $(3{,}5;2{,}5)$ thỏa phương trình, nên $\pi_1$ tối ưu trên cả hình vuông; khi trừ chi phí 13 mỗi bước, chính sách tối ưu đổi thành luôn nhanh. Phương trình có cực đại không còn là hệ tuyến tính, và số chính sách tất định tăng theo lũy thừa. Bài tổng hợp trên một MDP khác xe đua luyện cả hai phương trình: giải hệ cho hai chính sách, rồi kiểm phương trình tối ưu tại gốc; chính sách tối ưu đổi theo $\gamma$.

**Thứ tự trên deck:** `L03-6-00` → `L03-6-01` → … → `L03-6-13`.

**Chu trình TB27 (thứ tự vòng 1):** bài toán (`L03-6-01`) → trực giác (`L03-6-02`, hai sơ đồ cập nhật) → ví dụ có số (`L03-6-03`: bốn số trong cực đại tại $v_{\pi_1}$, hành động đạt cực đại là $\pi_1$) → định nghĩa (`L03-6-04`) → kết quả (`L03-6-05`, `L03-6-06`, `L03-6-07`) → vận dụng (`L03-6-08`) → kiểm tra (`L03-6-06`, `L03-6-10`, `L03-6-11`; bài tổng hợp `L03-6-12`, `L03-6-13`). Từ ví dụ sang công thức: bốn ô của bảng ở `L03-6-03` là bốn giá trị của biểu thức trong $\max_a$; cực đại ở mỗi hàng là vế trái.

#### `L03-6-00` Phương trình Bellman tối ưu (điểm vào mạch 6)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-6"`.
- **Mặt trang:** `span.strand-number` "6."; h2 "Phương trình Bellman tối ưu"; `p.strand-keys` "cực đại thay kỳ vọng ở tầng hành động · chính sách tham lam và quy tắc phá hòa · chứng nhận tối ưu bằng phương trình Bellman tối ưu · chính sách tối ưu đọc từ giá trị hành động tối ưu · tính phi tuyến của phương trình tối ưu".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: giá trị tối ưu thỏa phương trình Bellman với cực đại theo hành động thay cho trung bình theo chính sách, và một nghiệm của phương trình đó chứng nhận chính sách tối ưu. Thừa hưởng: định nghĩa $v_*$, thứ tự bộ phận, nghiệm duy nhất và chuỗi Neumann. Đầu ra: $\pi_1$ tối ưu trên mọi chính sách của xe đua, và giới hạn của phép giải trực tiếp. (≈ 95 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← câu hỏi `L03-5-06`; → hình vuông chính sách.
- **Quyết định:** thêm (deck cũ không có phần tối ưu).
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "cực đại thay trung bình · chính sách tham lam · chứng nhận tối ưu · $q_*$ · giới hạn của giải trực tiếp".

#### `L03-6-01` Bài toán: so $\pi_1$ với mọi chính sách ngẫu nhiên
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - câu nối: "Tối ưu: không kém vô số chính sách."
  - hình: `policy-square-deck.svg` (rộng ≥ 900 px): trục ngang "nhanh ở Mát", trục đứng "nhanh ở Nóng", từ 0 tới 1; bốn góc ghi tên và giá trị (luôn chậm $(2;2)$, $\pi_1$ $(3{,}5;2{,}5)$, $\pi_2$ $(2;-10)$, luôn nhanh $(-\tfrac23;-10)$); tâm "chọn đều"; nhãn "mỗi điểm", "một chính sách"
  - "Liệt kê chỉ chạm bốn góc; cần phép kiểm không giải từng hệ." (hiện dần)
- **Số đếm:** 21 (đo; 0 ký hiệu nội dòng); trần 30 (có hình); nhãn hình ≤ 5 âm tiết, "mỗi điểm một chính sách" thành nhãn hình. Vòng 2 (mạch 6, điểm 1; toàn bài): câu nối dùng đích danh đầu ra của mạch 5 (chính sách tối ưu, vô số chính sách); dòng hiện dần báo trước cách giải: một phép kiểm thay việc giải từng hệ.
- **Ghi chú diễn giả:** cần chứng nhận $\pi_1$ trên cả miền mà không giải vô số hệ. Một chính sách ngẫu nhiên của xe đua được xác định bởi hai số: xác suất lái nhanh ở Mát và xác suất lái nhanh ở Nóng, nên tập chính sách là hình vuông đơn vị, một miền liên tục. Bốn góc là bốn chính sách tất định đã so ở mạch 5, tâm là chọn đều với $v\approx(1{,}41;-4{,}94)$. Mạch 5 chỉ cho biết $\pi_1$ trội bốn góc; chưa loại được một điểm trong hình vuông vượt $\pi_1$ ở một trạng thái. (≈ 110 âm tiết)
- **Lý do:** bài toán của cải tiến (bước 9 của NT-RL-14: giới hạn của công cụ trước, một dòng); hình thay chữ (NT30). **Mục tiêu:** 5. **Liên kết:** ← tiêu đề mạch; → cực đại thay trung bình.
- **Quyết định:** thêm. Dàn ý: trang 2 của mạch 6, thứ ba trong thứ tự cắt khi thiếu chỗ.
- **Vòng chấm deck 1 (2026-12-24):** "Chính sách tối ưu không kém vô số chính sách."; "… cần kiểm một ứng viên $v$, không giải từng hệ." Số đếm sau sửa: 26, trần 30.
#### `L03-6-02` Phương trình Bellman tối ưu (Bellman optimality equation)
- **Dữ liệu:** `data-buoc="cai-tien"`.
- **Mặt trang:**
  - hình: `backup-mean-max-deck.svg` (rộng ≥ 900 px): hai cây từ Mát tại $v=(3{,}5;2{,}5)$, chấm hành động 2,75 và 3,5, lá 2,75; 3,75; 3,25; nhãn "lá: r + γv(s′)"; cây trái không ghi giá trị ở gốc, cây phải ghi "= 3,5"
  - hiển thị (công thức trung tâm của mạch): $$\tD{v_*}(s)=\underbrace{\max_a}_{(1)}\sum_{s',r}\underbrace{p(s',r\mid s,a)}_{(2)}\bigl[\tA r+\tB\gamma\,\tD{v_*}(s')\bigr]$$
  - chú giải: "(1) cực đại theo $a$, thay $\tC\pi$ · (2) môi trường: vẫn trung bình"
  - "Tại Nóng, thử ứng viên $\tD{v_{\pi_1}}=(3{,}5;\,2{,}5)$:" (hiện dần)
  - hiển thị (hiện dần; dòng thay số): $$\max\bigl\{\tA1+\tB{\tfrac12}\cdot\tfrac12\bigl(\tD{3{,}5}+\tD{2{,}5}\bigr),\ \tA{-10}+\tB{\tfrac12}\cdot0\bigr\}=\tD{2{,}5}$$
  - "**Trực quan.** Bước sau tối ưu, bước đầu chọn cực đại." (hiện dần)
- **Số đếm:** 30 (đo; 3 ký hiệu nội dòng); trần 30 (có hình). Tên phương trình và tên tiếng Anh ở tiêu đề. Cổng N4: thêm dòng thay số ngay dưới công thức (một hàng, tại Nóng; bảng đủ bốn cặp ở `L03-6-03`) và dòng "Trực quan."; câu nối "từ bước sau, giả sử tác tử hành động tối ưu" là giả thiết của lập luận, chuyển xuống ghi chú diễn giả. Hai công thức hiển thị (TB12). Vòng 2 (mạch 6; toàn bài S8): ứng viên gọi tên và lấy từ $v_{\pi_1}$; chú giải (2) nói ai chọn ở tầng dưới; lá của hình có nhãn $r+\gamma v(s')$ (NT25).
- **Ghi chú diễn giả:** giả sử từ bước sau tác tử hành động tối ưu. Nếu từ bước 1 tác tử đã hành động tốt nhất có thể, kỳ vọng của lợi tức từ trạng thái kế là $v_*(s')$; ở bước đầu, hành động $a$ cho $r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)v_*(s')$, và tác tử chọn hành động cho số lớn nhất. Hai sơ đồ chỉ khác ở tầng hành động: bên trái trung bình theo $\pi$, bên phải cung "max". Tầng phản hồi vẫn là trung bình theo $p$, vì tác tử không chọn được phản hồi của môi trường. Lập luận này giả định có một chính sách đạt $v_*$ ở mọi trạng thái kế; định lý chứng nhận bỏ giả định đó. Dòng thay số: tại Nóng, chậm cho $1+\tfrac12\cdot3=2{,}5$, nhanh cho $-10$, cực đại $2{,}5$ đúng bằng $v(\mathrm N)$; ở Mát, trang ví dụ sẽ kiểm. Dòng "Trực quan.": với $\gamma=0$, phương trình còn $v_*(s)=\max_ar(s,a)$. Sutton và Barto (3.19), Hình 3.4. (≈ 200 âm tiết)
- **Lý do:** trực quan của TB27 bằng hình (NT30); công thức trung tâm của mạch (NT31: hai nhãn, chú giải, dòng thay số ngay dưới, dòng "Trực quan."). **Mục tiêu:** 5. **Liên kết:** ← bài toán; → chính sách tham lam.
- **Quyết định:** thêm. Nguồn: `lecture04-solving-MDP.pdf` tr. 8.
- **Vòng chấm deck 1 (2026-12-24):** dựng lại: hình `short`, Trực quan (hiện dần 1), hai cột "Giả thiết chung; với mọi $s$:" và công thức; nguồn Szepesvári ở ghi chú diễn giả. Số đếm sau sửa: 30, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** chú giải "(2) môi trường: trung bình". Số đếm sau sửa: 29, trần 30.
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
  - "Vậy ứng viên thỏa phương trình." (hiện dần)
- **Số đếm:** 30 (đo; 3 ký hiệu nội dòng); trần 40. Ví dụ có số đứng ngay sau phương trình, trước định nghĩa chính sách tham lam (vòng 1: mạch 6 và toàn bài D2). Vòng 2 (mạch 6, điểm 1, 7): đầu cột giữ "phép tính" (đổi tên ba thành phần làm trang vượt mức nhắm; nhãn chữ của ba thành phần có ở lá hình `L03-6-02`); dòng chốt "ứng viên thỏa phương trình" là giả thiết thứ nhất của định lý trên ví dụ.
- **Ghi chú diễn giả:** $v=(3{,}5;2{,}5)$ là giá trị của $\pi_1$ đã giải ở đầu mạch 4; bốn hàng là `TÍNH-Q` trên vector đó. Mỗi hàng là biểu thức bên trong $\max_a$ của phương trình tối ưu, tính tại $v$: phần thưởng một bước cộng $\tfrac12$ lần giá trị kỳ vọng của trạng thái kế. Ở mỗi trạng thái, cực đại của hai hàng bằng đúng $v$ ở trạng thái đó, nên $v$ thỏa phương trình tối ưu. Hai hành động đạt cực đại là nhanh ở Mát, chậm ở Nóng: đúng $\pi_1$ (Ví dụ 03.10). (≈ 120 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch, phần một (NT23); dòng thay số của công thức trung tâm (NT31). **Mục tiêu:** 5. **Liên kết:** ← phương trình tối ưu `L03-6-02`; → chính sách tham lam `L03-6-04`.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** tô ô cực đại; "Kết luận: phần dư $\max_a q-v$ bằng 0 ở cả hai trạng thái." Số đếm sau sửa: 36, trần 40.
#### `L03-6-04` Định nghĩa: chính sách tham lam (greedy policy)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** $\tC\pi$ là **chính sách tham lam** theo $\tD v$ nếu chỉ chọn hành động trong"
  - hiển thị: $$\operatorname*{arg\,max}_{a}\ \sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\tD v(s')\bigr]$$
  - "Theo $\tD q$: chọn trong $\arg\max_a\tD q(s,a)$, không cần hàm động lực." (hiện dần)
- **Số đếm:** 26 (đo; 4 ký hiệu nội dòng); trần 40. Câu nối bỏ (định nghĩa nói đủ); "hàm động lực" viết bằng chữ để còn bốn ký hiệu nội dòng. Dòng "tham lam theo $v_{\pi_{\mathrm{nh}}}$ cho luôn chậm" ở ghi chú diễn giả.
- **Ghi chú diễn giả:** tham lam theo $v$ cần $p$ để nhìn trước một bước; tham lam theo $q$ chỉ so các số $q(s,\cdot)$. Khi tập arg max có nhiều phần tử, chính sách tham lam tất định chọn một phần tử theo một quy tắc phá hòa (tie-breaking) cố định, chẳng hạn hành động đứng đầu trong một thứ tự cho trước. Dòng cuối: với $v=v_{\pi_{\mathrm{nh}}}$, các số trong arg max là $q_{\pi_{\mathrm{nh}}}$ của mạch 4; chậm lớn hơn ở cả hai trạng thái, nên chính sách tham lam là luôn chậm (Định nghĩa 03.16). (≈ 130 âm tiết)
- **Lý do:** định nghĩa của TB27 (một phần tử mới). Ghi chú diễn giả nối với bảng `TÍNH-Q` ở `L03-4-06`. "Phá hòa" để ở ghi chú diễn giả (TB11). **Mục tiêu:** 5. **Liên kết:** ← ví dụ `L03-6-03`; → định lý chứng nhận.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** "Theo $q$: … không cần $p$."; "Ví dụ. Tham lam theo $v_{\pi_1}$ là $\pi_1$." Số đếm sau sửa: 32, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** định nghĩa không tên biến thừa; "không cần hàm động lực"; ví dụ "nhanh ở Mát, chậm ở Nóng". Số đếm sau sửa: 35, trần 40.
- **Vòng chấm deck 4 (2026-12-24):** định nghĩa "đặt xác suất chỉ lên các hành động trong arg max" (cho phép trộn các hành động hòa). Số đếm sau sửa: 39, trần 40.
#### `L03-6-05` Định lý: chứng nhận tối ưu
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định lý.** Giả thiết chung; $\tD v$ thỏa phương trình tối ưu; $\tC\pi$ tham lam theo $\tD v$:"
  - hiển thị: $$\text{(a)}\ \tD{v_\pi}=\tD v,\qquad\text{(b)}\ \tD{v_{\pi'}}\le\tD v\ \ \forall\,\tC{\pi'}\in\Pi,\qquad\text{(c)}\ \tD v=\tD{v_*}$$
  - "Vậy $\tC\pi$ tối ưu trên mọi chính sách, kể cả ngẫu nhiên." (hiện dần)
  - "**Lưu ý:** nghiệm tồn tại, là giá trị tối ưu (Szepesvári, 2010)." (hiện dần)
- **Số đếm:** 40 (đo; 4 ký hiệu nội dòng); trần 40. Câu nối điện tín bỏ (L8): tiêu đề nêu việc chứng nhận. Vòng 2 (toàn bài S9): "Lưu ý:" nói nghiệm tồn tại là giá trị tối ưu; bỏ "Khi đó" để giữ trần.
- **Ghi chú diễn giả:** định lý kiểm một nghiệm thay cho liệt kê. Giả thiết: MDP hữu hạn, $\gamma<1$, và $v$ thỏa phương trình Bellman tối ưu ở mọi trạng thái, $v=0$ ở trạng thái kết thúc. (a) chính sách tham lam có đúng giá trị $v$; (b) không chính sách nào trong $\Pi$, kể cả ngẫu nhiên, vượt $v$ ở trạng thái nào; (c) suy ra $v=v_*$ và phương trình có nhiều nhất một nghiệm. Định lý giả thiết có nghiệm; sự tồn tại nghiệm và của một chính sách tối ưu tất định với MDP hữu hạn, $\gamma<1$, theo Szepesvári (2010), §2.3 và Phụ lục A.2, bài này không chứng minh (Định lý 03.17). (≈ 150 âm tiết)
- **Lý do:** kết quả chính của mạch; giữ đúng mức chắc chắn của ghi chú (tồn tại chỉ dẫn nguồn, chốt rủi ro 2; bài học Bài 01–02). **Mục tiêu:** 5. **Liên kết:** ← chính sách tham lam; → ý tưởng chứng minh.
- **Quyết định:** thêm. Nguồn: `lecture04-solving-MDP.pdf` tr. 9.
- **Vòng chấm deck 1 (2026-12-24):** dòng Trực quan trước định lý; Lưu ý "nghiệm tồn tại (Szepesvári, 2010)". Số đếm sau sửa: 38, trần 40.
#### `L03-6-06` Ý tưởng chứng minh: chứng nhận tối ưu
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - hiển thị (`aligned`, bốn dòng, nhãn `(1)` … `(4)` ở cuối dòng): $$\begin{aligned}&\tD v=\tA{r_\pi}+\tB\gamma P_\pi\tD v\ \Rightarrow\ \tD v=\tD{v_\pi}\ \Rightarrow\text{(a)}&&(1)\\&\tD v\ge\tA{r_{\pi'}}+\tB\gamma P_{\pi'}\tD v&&(2)\\&u:=\tD v-\tA{r_{\pi'}}-\tB\gamma P_{\pi'}\tD v=(I-\tB\gamma P_{\pi'})(\tD v-\tD{v_{\pi'}})\ge0&&(3)\\&\tD v-\tD{v_{\pi'}}=\textstyle\sum_k\tB{\gamma^k}P_{\pi'}^k\,u\ge0\ \Rightarrow\text{(b)};\quad\text{(a)},\text{(b)}\Rightarrow\tD v=\tD{v_*}&&(4)\end{aligned}$$
  - chú giải: "(1) tham lam · (2) trung bình ≤ cực đại · (3) $u$: phần dư của $\tC{\pi'}$ · (4) Neumann"
  - "Ở Mát, $\tC{\pi'}$ chọn đều:" (hiện dần)
  - hiển thị (hiện dần): $$\tC{\tfrac12}\cdot2{,}75+\tC{\tfrac12}\cdot3{,}5=3{,}125\le3{,}5=\tD v(\mathrm M)\qquad(2)$$
  - "**Lưu ý:** dòng (4) cần mọi $P_{\pi'}^k$ không âm." (hiện dần)
- **Số đếm:** 30 (đo; 4 ký hiệu nội dòng); trần lint 40. Vòng 3 (mạch 6, điểm 2): $\pi'$ ở dòng thay số được gọi tên (chọn đều), nhãn (2) chuyển vào cuối hiển thị. Vòng 2 (mạch 6, điểm 2): dòng (3) cho thấy $u$ là phần dư (tên của `L03-4-03`) của $v$ trong hệ của $\pi'$, nên $u\ge0$ chính là dòng (2); dấu $\Rightarrow$(a), $\Rightarrow$(b) nối dòng với ba vế của định lý; dòng thay số $3{,}125\le3{,}5$ dùng hai ô của bảng `L03-6-03` (hai số của ghi chú, một phép trung bình). Để giữ trần lint 40, hộp câu hỏi đổi thành dòng "Lưu ý:"; mạch còn "Câu hỏi:" ở `L03-6-10`. Câu nối điện tín bỏ (L8): nhãn (4) nêu chuỗi Neumann.
- **Ghi chú diễn giả:** dòng 1: chính sách tham lam chỉ chọn hành động đạt cực đại, nên $r_\pi+\gamma P_\pi v=v$; theo định lý nghiệm duy nhất, $v=v_\pi$. Dòng 2: với $\pi'$ bất kỳ, trung bình theo $\pi'$ không vượt cực đại. Dòng 3: trừ phương trình Bellman của $\pi'$, $v_{\pi'}=r_{\pi'}+\gamma P_{\pi'}v_{\pi'}$. Dòng 4: nghịch đảo của $I-\gamma P_{\pi'}$ là chuỗi Neumann, mọi số hạng không âm, nhân với $u\ge0$ cho số không âm. Lời giải câu hỏi: với ma trận $A=\begin{pmatrix}1&2\\0&1\end{pmatrix}$ và $d=(-1;1)$, $Ad=(1;1)\ge0$ nhưng $d$ có phần tử âm; dòng 4 cần nghịch đảo không âm. (≈ 170 âm tiết, trang chứng minh)
- **Lý do:** NT6 (bốn bước); câu tự giải thích TB28 Đ9 (câu tự kiểm tra 1 của ghi chú §6). **Mục tiêu:** 5. **Liên kết:** ← định lý; → phương trình cho $q_*$.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** chú giải bốn dòng; ví dụ chọn đều $u=(0{,}375;6{,}25)\ge0$, $v-v_{\pi'}\approx(2{,}09;7{,}44)$ bên hình mới `loss-per-step-deck.svg`; Lưu ý trong cột trái. Số đếm sau sửa: 26, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** "$\pi'$ chọn đều; $u(\mathrm M)=3{,}5-3{,}125$:". Số đếm sau sửa: 28, trần 30.
- **Vòng chấm deck 3 (2026-12-24):** "$\pi'$ chọn đều; $u$: cực đại trừ trung bình:" và dòng $u=(3{,}5-3{,}125;\ 2{,}5+3{,}75)=(0{,}375;6{,}25)$; Lưu ý $P^k\ge0$ chuyển ghi chú diễn giả. Số đếm sau sửa: 27, trần 30.
- **Vòng chấm deck 4 (2026-12-24):** dòng thay số tách hai thành phần, cùng dạng "cực đại trừ trung bình", số lấy từ bảng `L03-6-03`: $u(\mathrm M)=3{,}5-\tfrac12(2{,}75+3{,}5)=0{,}375$, $u(\mathrm N)=2{,}5-\tfrac12(2{,}5-10)=6{,}25$. Số đếm sau sửa: 27, trần 30.
#### `L03-6-07` Hệ quả: phương trình Bellman tối ưu cho $q_*$, chọn hành động không cần $p$
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Hệ quả.** Giả thiết chung; $\tD{v_*}$ thỏa phương trình tối ưu:"
  - hiển thị: $$\tD{q_*}(s,a)=\sum_{s',r}p(s',r\mid s,a)\bigl[\tA r+\tB\gamma\,\tD{v_*}(s')\bigr],\qquad\tD{v_*}(s)=\max_a\tD{q_*}(s,a)$$
  - hiển thị (hiện dần): $$\tD{q_*}(s,a)=\sum_{s',r}p(s',r\mid s,a)\Bigl[\tA r+\tB\gamma\max_{a'}\tD{q_*}(s',a')\Bigr]$$
  - "**Ý tưởng chứng minh.** Dòng đầu: bước sau không vượt $\tD{v_*}$, mà tham lam theo $\tD{v_*}$ đạt đúng."
  - "Thế đẳng thức thứ hai vào đẳng thức đầu." (hiện dần)
- **Số đếm:** 38 (đo; 3 ký hiệu nội dòng); trần 40. Vòng 3 (mạch 6, điểm 1; toàn bài): dòng ý tưởng chứng minh nêu lý do ($v_\pi\le v_*$ ở trạng thái kế, tham lam theo $v_*$ đạt dấu bằng), không chỉ khẳng định. Giả thiết "$v_*$ thỏa phương trình tối ưu" như Hệ quả 03.18; hiển thị thứ nhất cho $q_*$ theo $v_*$, dòng "Ý tưởng chứng minh." trên mặt trang (vòng 1, mạch 6). Vòng 2 (mạch 6, điểm 3): "Ý tưởng chứng minh." cho cả lý do của dòng đầu (tham lam theo $v_*$ có $q$ lớn nhất); bỏ "với mọi cặp $(s,a)$" và dòng "tham lam theo $q_*$ … không cần $p$" (ý này ở `L03-6-04`, làm ở `L03-6-08`).
- **Ghi chú diễn giả:** cực đại trong ngoặc bằng 0 khi $s'$ kết thúc. Chứng minh: gọi $\pi$ tham lam theo $v_*$; với mọi $\pi'$, hệ thức $q$ theo $v$ cho $q_{\pi'}\le q_\pi$ vì $v_{\pi'}\le v_*$, nên $q_*=q_\pi$; thế vào phương trình tối ưu được $v_*=\max_aq_*$. Mỗi số $q_*(s,a)$ đã gói phép nhìn trước một bước mà chính sách tham lam theo $v_*$ phải làm với $p$; có $q_*$ thì chỉ cần so các số ở trạng thái hiện tại (Hệ quả 03.18; Sutton và Barto (3.20), tr. 65). (≈ 140 âm tiết)
- **Lý do:** kết quả cuối của phần lý thuyết; dòng "không cần $p$" là cơ sở cho mục tiêu 5 ("đọc nó từ $q_*$"). **Mục tiêu:** 5. **Liên kết:** ← ý tưởng chứng minh; → ví dụ chứng nhận.
- **Quyết định:** thêm. Hình `backup-optimal.svg` không dùng trên deck (đủ ở ghi chú; trang đã có một công thức hiển thị dài).
- **Vòng chấm deck 2 (2026-12-24):** "Giả thiết chung; nghiệm tồn tại, theo (c) là $v_*$:"; "Thế vế phải vào dòng đầu." Số đếm sau sửa: 36, trần 40.
- **Vòng chấm deck 3 (2026-12-24):** "Thế $v_*(s')=\max_{a'}q_*(s',a')$ vào dòng đầu." Số đếm sau sửa: 35, trần 40.
- **Vòng chấm deck 4 (2026-12-24):** tiêu đề "Hệ quả: phương trình Bellman tối ưu cho $q_*$, chọn hành động không cần $p$". Số đếm sau sửa: 35, trần 40.
#### `L03-6-08` Ví dụ: chứng nhận $\pi_1$, đọc chính sách từ $q_*$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "**Kết luận:** $\tC{\pi_1}$ tham lam theo ứng viên thỏa phương trình, nên tối ưu trên mọi chính sách."
  - hình: `policy-square-certified.svg` (cột phải, khoảng 45%; cùng trục với `policy-square-deck.svg` của `L03-6-01`): cả hình vuông tô nhạt một màu; góc của $\pi_1$ đánh dấu sao, nhãn "$\pi_1$: (3,5; 2,5)"; ba góc kia giữ giá trị như ở `L03-6-01`; tâm ghi "chọn đều", mũi tên nhãn "≤ $\pi_1$". Nhãn ≤ 5 âm tiết.
  - bảng $\tD{q_*}$ (ô cực đại mỗi hàng tô màu và in đậm, `td.trace-cell-changed`):

    | $\tD{q_*}$ | chậm | nhanh |
    |---|---:|---:|
    | Mát | $2{,}75$ | $\mathbf{3{,}5}$ |
    | Nóng | $\mathbf{2{,}5}$ | $-10$ |

  - "Với $\tB\gamma=0{,}9$, cùng chính sách cho $\tD{v_*}=(15{,}5;\,14{,}5)$." (hiện dần)
- **Số đếm:** 29 (đo; 3 ký hiệu nội dòng); trần 30 (có hình). Vòng 2 (mạch 6, điểm 4, 6): "Kết luận:" đứng đầu và dẫn hai giả thiết đã kiểm ở `L03-6-03`; hình cho thấy chứng nhận phủ cả hình vuông, kể cả chọn đều; $v_*=(3{,}5;2{,}5)$ thành nhãn hình; câu nối "đọc chính sách" bỏ vì tiêu đề đã nêu. Giá trị của chọn đều không ghi trên hình.
- **Ghi chú diễn giả:** theo định lý chứng nhận, $\pi_1$ tối ưu trên mọi chính sách trên trạng thái, kể cả mọi điểm của hình vuông; theo hệ quả, $q_*$ là cột giá trị của bảng trang trước, trùng $q_{\pi_1}$ của mạch 2. Đọc chính sách: ở mỗi hàng chọn ô lớn nhất, không cần $p$. Hiệu ở Mát $3{,}5-2{,}75=0{,}75$, ở Nóng $2{,}5-(-10)=12{,}5$. Với $\gamma=0{,}9$, bốn ô là $14{,}95$; $15{,}5$; $14{,}5$; $-10$, cực đại vẫn ở nhanh tại Mát, chậm tại Nóng (Bài tập 03.6: đúng với mọi $\gamma<1$). Mỗi so sánh tầm thường như vậy chỉ được nhờ số trạng thái nhỏ. (≈ 150 âm tiết)
- **Lý do:** ví dụ duy nhất của mạch, phần hai (NT23); "đọc chính sách từ $q_*$" (mục tiêu 5); dòng $\gamma=0{,}9$ là dòng kết quả (TB25 Đ2). **Mục tiêu:** 5. **Liên kết:** ← chứng nhận; → giới hạn.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** dòng $\gamma=0{,}9$ chuyển ghi chú diễn giả; alt cập nhật. Số đếm sau sửa: 22, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** kết luận ngắn; dòng "Bảng: $q_{\pi_1}$; ô lớn nhất mỗi hàng cho $\pi_1$." Số đếm sau sửa: 26, trần 30.
- **Vòng chấm deck 3 (2026-12-24):** tiêu đề "Ví dụ: chứng nhận $\pi_1$, đọc chính sách từ $q_*$"; `compact`; "Diễn giải: $v_*=v_{\pi_1}$ nên $q_*=q_{\pi_1}$; ô lớn nhất mỗi hàng cho $\pi_1$."; dòng thay số $q_*(\mathrm M,\mathrm{nh})=2+\tfrac12(\tfrac12\max\{2{,}75;3{,}5\}+\tfrac12\max\{2{,}5;-10\})=3{,}5$ (hiện dần). Số đếm sau sửa: 29, trần 30.
#### `L03-6-09` Giới hạn: phép giải trực tiếp
- **Dữ liệu:** `data-buoc="danh-gia"`.
- **Mặt trang:**
  - câu nối: "`GIẢI-TUYẾN-TÍNH` không áp được; định lý chỉ kiểm."
  - hình: `bellman-max-kink.svg` (cột trái, khoảng 55%): trục ngang $v(\mathrm M)$ từ 0 đến 8, giữ $v(\mathrm N)=2{,}5$; đường "chậm" $1+\tfrac12x$ và đường "nhanh" $2{,}625+\tfrac14x$; đường bao trên tô đậm, gãy tại $x=6{,}5$; đường $y=x$ cắt đường bao tại $x=3{,}5$, nơi hai đường cao $2{,}75$ và $3{,}5$, đúng hai ô của bảng `L03-6-03`; nhãn "chậm", "nhanh", "nghiệm 3,5", "gãy 6,5".
  - bảng (không hàng tiêu đề; ô ≤ 6 chữ):

    |  |  |
    |---|---|
    | Số chính sách | $\lvert\mathcal A\rvert^n$ tất định; xe đua có $4$ |
    | Mỗi lần giải | khoảng $\tfrac23n^3$, cần $p$ |
    | Quy mô | backgammon khoảng $10^{20}$ trạng thái |

- **Số đếm:** 27 (đo; 0 ký hiệu nội dòng); trần 30 (có hình). Vòng 2 (mạch 6, điểm 6, 8): hàng "Phi tuyến" thành hình đường bao gãy (cực đại của hai đường thẳng, mỗi nhánh một hệ tuyến tính của một chính sách tất định); câu nối gắn giới hạn với hàm `GIẢI-TUYẾN-TÍNH` của mạch 4. Số đã kiểm: nhánh nhanh $2+\tfrac12(\tfrac12x+\tfrac12\cdot2{,}5)=2{,}625+\tfrac14x$; hai nhánh bằng nhau tại $x=6{,}5$; nghiệm $x=2{,}625+\tfrac14x$ cho $x=3{,}5$.
- **Ghi chú diễn giả:** chứng nhận được một nghiệm cho trước, nhưng chưa có cách tìm nghiệm. `GIẢI-TUYẾN-TÍNH` không giải được phương trình có cực đại. Một cách khác là giải hệ cho mọi chính sách tất định rồi so: có $\prod_s\lvert\mathcal A(s)\rvert$ chính sách, mỗi lần tốn khoảng $\tfrac23n^3$ phép tính và cần $p$. Backgammon có khoảng $10^{20}$ trạng thái (Sutton và Barto, §3.6), quá nhiều để lưu một vector giá trị. Chương trình của Tesauro và AlphaZero chọn nước tham lam theo một hàm giá trị xấp xỉ học được; hàm xấp xỉ nói chung không thỏa đúng phương trình tối ưu, nên định lý chứng nhận không áp dụng (Nhận xét 03.19; Bertsekas 2020, §1.1). (≈ 150 âm tiết)
- **Lý do:** giới hạn của công cụ vừa học (luật cố định: nêu giới hạn cụ thể, không nêu tên bài sau). `data-buoc="danh-gia"` không gắn `data-thuat-toan` (mạch cải tiến không có listing). **Mục tiêu:** 5. **Liên kết:** ← ví dụ; → câu hỏi.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** "Cực đại làm vế phải gãy khúc; GIẢI-TUYẾN-TÍNH không áp được."; bảng ba hàng; alt có phương trình hai đường. Số đếm sau sửa: 23, trần 30.
- **Vòng chấm deck 2 (2026-12-24):** "Cực đại làm vế phải gãy: kiểm ứng viên rẻ, tìm phải thử từng nhánh."; hàng "Số hệ (mỗi chính sách tất định)". Số đếm sau sửa: 30, trần 30.
#### `L03-6-10` Câu hỏi: chi phí mỗi bước đổi chính sách tối ưu
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - câu nối: "Trừ $13$ mỗi bước; ứng viên: luôn nhanh."
  - hộp: "**Câu hỏi:** Với ứng viên $\tD v=(-\tfrac{67}3;\,-23)$, ở Nóng hành động nào đạt cực đại?"
  - "**Lời giải:** nhanh, cả ở Mát: luôn nhanh tối ưu." (hiện dần)
  - hiển thị (hiện dần): $$\tD q(\mathrm N,\mathrm{ch})=\tA{-12}+\tB{\tfrac12}\bigl(\tfrac12\cdot(-\tfrac{67}3)+\tfrac12\cdot(-23)\bigr)=-\tfrac{70}3<-23=\tD q(\mathrm N,\mathrm{nh})$$
- **Số đếm:** 32 (đo; 2 ký hiệu nội dòng); trần 40. Vòng 2 (mạch 6, điểm 7; toàn bài S10): câu nối cho biết ứng viên lấy từ đâu (luôn nhanh với thưởng trừ 13: $v(\mathrm N)=-23$, $\tfrac34v(\mathrm M)=-11-5{,}75$, $v(\mathrm M)=-\tfrac{67}3$); vế trái ghi $q$, chưa là $q_*$ khi chưa kiểm; lời giải nói cả Mát, đủ cho kết luận (chậm $-\tfrac{139}6<-\tfrac{67}3$ nhanh). Câu hỏi dạng kết quả cụ thể, bỏ hai phương án (NT33, cổng L3).
- **Ghi chú diễn giả:** với chi phí 13 trừ vào mọi phần thưởng, bốn phần thưởng thành $-12$, $-11$, $-12$, $-23$. Ở Nóng, lái chậm nhận $-12$ rồi ở lại xe đua, nơi mỗi bước tốn thêm; lái nhanh nhận $-23$ một lần rồi kết thúc. $-\tfrac{70}3\approx-23{,}3$ nhỏ hơn $-23$, nên nhanh tốt hơn. Ở Mát, nhanh cũng đạt cực đại, nên chính sách tối ưu là luôn nhanh, $v_*=(-\tfrac{67}3;-23)$ thỏa phương trình tối ưu. Hiểu nhầm thường gặp: coi quá nhiệt luôn là kết cục tệ nhất, nên chọn chậm; Ví dụ 02.12 đã cho thấy ngược lại khi chi phí vượt $12{,}5$ (Bài tập 03.5). (≈ 150 âm tiết)
- **Lý do:** "Câu hỏi:" sau ý chính cuối của mạch (sau giới hạn; NT33, kết quả cụ thể); dòng kết quả của tham số thứ hai (TB25 Đ2). **Mục tiêu:** 5. **Liên kết:** ← giới hạn; → bài tập.
- **Quyết định:** thêm.
- **Vòng chấm deck 1 (2026-12-24):** dữ kiện $v$ của luôn nhanh $(-\tfrac{67}3;-23)$; bảng $q$ và Lời giải hai cột; Diễn giải chuyển ghi chú diễn giả. Số đếm sau sửa: 36, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** Lời giải ngắn; "Diễn giải: luôn chậm chỉ được $-24$." Số đếm sau sửa: 38, trần 40.
- **Vòng chấm deck 3 (2026-12-24):** bỏ "(ĐÁNH-GIÁ-GIẢI-HỆ)"; "Diễn giải: Quá nhiệt cắt phạt; luôn chậm: $-12/(1-\tfrac12)=-24$." Số đếm sau sửa: 39, trần 40.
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
  - hình: `left-right-mdp-deck.svg` (rộng ≥ 900 px): ba nút, gốc ở giữa, "trái" và "phải" hai bên; cạnh gốc → trái ghi $+1$, trái → gốc ghi $0$, gốc → phải ghi $0$, phải → gốc ghi $+2$; hai cạnh ra từ gốc ghi tên hành động "trái", "phải"; không có trạng thái kết thúc
  - "Bài tập 03.14 (Sutton và Barto, Bài tập 3.22)."
  - `ul`:
    - "Ba trạng thái, mọi chuyển tất định, không kết thúc (hình)."
    - "Chỉ ở gốc có lựa chọn: trái hoặc phải."
  - hộp: "**Câu hỏi:** Với $\tB\gamma=0$, $0{,}9$ và $0{,}5$, chính sách nào tối ưu?"
- **Số đếm:** 41 (đo; 3 ký hiệu nội dòng); trần 60 (trang "Bài tập: …" không có lời giải trên chính trang). Thứ tự $\gamma$ theo đề 03.14(b) của `exercises.md` (L10); chuỗi dấu chấm phẩy tách thành hai mục (L8). Vòng 2 (mạch 6, điểm 9): hình đề bài có đặc tả.
- **Ghi chú diễn giả:** dữ kiện: từ gốc, trái nhận $+1$ rồi về gốc với phần thưởng 0; phải nhận 0 rồi về gốc với phần thưởng $+2$; bài toán tiếp diễn, không có trạng thái kết thúc. Chỉ có hai chính sách tất định, rẽ trái và rẽ phải. Gợi ý: viết hệ Bellman ba ẩn cho mỗi chính sách, thế phương trình của trạng thái bên vào phương trình tại gốc; rồi kiểm phương trình tối ưu tại gốc, vì hai trạng thái bên chỉ có một hành động. (≈ 120 âm tiết)
- **Lý do:** bài tập tổng hợp có lời giải trên mặt trang, ở cuối mạch nội dung cuối (luật cố định dòng 14, NT-RL-14 bước 10, TB32; quyết định của điều phối viên sau cổng NT v1); một MDP khác ví dụ chung; đề và lời giải tách hai trang (NT23 tách trang tiếp nối). Liên kết "Trùng trang chiếu" của `exercises.md`: `#/6/13` (đề), `#/6/14` (lời giải), điền ở G6. **Mục tiêu:** 3, 4, 5. **Liên kết:** ← Bài tập 03.8; → lời giải.
- **Quyết định:** thêm (thay bài tổng hợp robot của deck cũ `L03R-07-04`).
- **Vòng chấm deck 2 (2026-12-24):** "$\gamma=0;\ 0{,}9;\ 0{,}5$". Số đếm sau sửa: 38, trần 60.
#### `L03-6-13` Bài tập: chính sách tối ưu đổi theo hệ số chiết khấu, lời giải
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "**Lời giải:** phương trình Bellman tại gốc, qua hai bước:"
  - hiển thị: $$\tD{v_{\pi_{\mathrm{trai}}}}(\mathrm g)=\tA1+\tB\gamma\cdot\tA0+\tB{\gamma^2}\tD{v_{\pi_{\mathrm{trai}}}}(\mathrm g)=\frac{\tA1}{1-\tB{\gamma^2}},\qquad\tD{v_{\pi_{\mathrm{phai}}}}(\mathrm g)=\tA0+\tB\gamma\cdot\tA2+\tB{\gamma^2}\tD{v_{\pi_{\mathrm{phai}}}}(\mathrm g)=\frac{\tA2\,\tB\gamma}{1-\tB{\gamma^2}}$$
  - bảng (mỗi hàng hiện dần):

    | $\tB\gamma$ | $\tD{v_{\pi_{\mathrm{trai}}}}(\mathrm g)$ | $\tD{v_{\pi_{\mathrm{phai}}}}(\mathrm g)$ | tối ưu |
    |---:|---:|---:|---|
    | $0$ | $1$ | $0$ | trái |
    | $0{,}9$ | $\approx5{,}26$ | $\approx9{,}47$ | phải |
    | $0{,}5$ | $\tfrac43$ | $\tfrac43$ | cả hai |

  - hiển thị (hiện dần; phương trình tối ưu tại gốc): $$\tD q(\mathrm g,\mathrm{trai})-\tD q(\mathrm g,\mathrm{phai})=\bigl(\tA1+\tB{\gamma^2}\tD v(\mathrm g)\bigr)-\bigl(\tA2\tB\gamma+\tB{\gamma^2}\tD v(\mathrm g)\bigr)=\tA1-\tA2\tB\gamma$$
  - "Trạng thái khác chỉ có một hành động." (hiện dần)
  - "**Kết luận:** tối ưu đổi tại $\tB\gamma=\tfrac12$." (hiện dần)
  - câu nối ra: "Chưa có cách giải phương trình tối ưu." (hiện dần)
- **Số đếm:** 39 (đo; 1 ký hiệu nội dòng); trần 40 (lint: trang "Bài tập" có "Lời giải:"). Hiển thị thứ nhất cho đường tính từ phương trình Bellman, hiển thị thứ hai là phép kiểm tối ưu tại gốc (vòng 1, mạch 7 và toàn bài G10); câu nối ra của mạch 6 trên mặt trang. Màu: phần thưởng 1, 2 mang `\tA`, $\gamma$ mang `\tB`. Vòng 2 (mạch 6): hiển thị thứ nhất viết đủ hai bước ($\tA1+\gamma\cdot0$, $0+\gamma\cdot\tA2$).
- **Ghi chú diễn giả:** với rẽ trái, $v(\mathrm G)=1+\gamma v(\mathrm{Tr})$ và $v(\mathrm{Tr})=\gamma v(\mathrm G)$, nên $v(\mathrm G)=1+\gamma^2v(\mathrm G)$; với rẽ phải, $v(\mathrm G)=\gamma v(\mathrm{Ph})$ và $v(\mathrm{Ph})=2+\gamma v(\mathrm G)$, nên $v(\mathrm G)=2\gamma+\gamma^2v(\mathrm G)$. Hiệu ở mọi trạng thái là $\tfrac{1-2\gamma}{1-\gamma^2}$ nhân một vector không âm, nên hai chính sách luôn so sánh được. Kiểm phương trình tối ưu tại gốc: với bất kỳ $v$ thỏa hai phương trình tại $\mathrm{Tr}$, $\mathrm{Ph}$, $q(\mathrm G,\mathrm{trai})=1+\gamma^2v(\mathrm G)$ và $q(\mathrm G,\mathrm{phai})=2\gamma+\gamma^2v(\mathrm G)$, nên hiệu hai giá trị hành động là $1-2\gamma$; theo định lý chứng nhận, rẽ trái tối ưu khi $\gamma\le\tfrac12$, rẽ phải khi $\gamma\ge\tfrac12$; tại $\tfrac12$ mọi chính sách đều tối ưu. Hai lỗi thường gặp: chỉ so phần thưởng một bước rồi chọn trái với mọi $\gamma$; quên rằng tác tử về gốc, viết $2\gamma$ thay cho $\tfrac{2\gamma}{1-\gamma^2}$. Trực giác của ngưỡng: trái nhận 1 ngay, phải nhận 2 sau một bước, nên phải tốt hơn khi $2\gamma>1$. Lời giải đủ ở Bài tập 03.14 của tệp bài tập. Câu nối ra của mạch: phương trình tối ưu có cực đại, nên giải hệ tuyến tính một lần không đủ để tìm $v_*$. (≈ 270 âm tiết, trang lời giải)
- **Lý do:** "Lời giải:" trên mặt trang, mỗi dòng một bước, kết thúc bằng kết luận ngắn (CLAUDE.md của học phần); khớp lời giải của `exercises.md` 03.14 (cùng số, cùng thứ tự $\gamma$ ở bảng câu (b) là $0$; $0{,}9$; $0{,}5$); câu nối ra của mạch 6 ở mặt trang. **Mục tiêu:** 3, 4, 5. **Liên kết:** ← đề; → mạch 7.
- **Quyết định:** thêm.
**Thời lượng mạch 6:** tiêu đề 0,5; bài toán 2; phương trình tối ưu 2,5; tham lam 2; định lý 3; ý tưởng chứng minh 2,5; hệ quả 2; chứng nhận 2,5; đọc $q_*$ 2; giới hạn 2; câu hỏi 1,5; bài tập 1,5; đề tổng hợp 2; lời giải 2 → 28 phút.
- **Vòng chấm deck 1 (2026-12-24):** ký hiệu G, Tr, Ph theo tệp bài tập; "Lời giải: Bellman tại gốc G, qua hai bước:"; Diễn giải về dấu $1-2\gamma$. Số đếm sau sửa: 32, trần 40.
- **Vòng chấm deck 2 (2026-12-24):** dòng hiệu $q(\mathrm G,\mathrm{Tr})-q(\mathrm G,\mathrm{Ph})=1-2\gamma$ trước bảng; hàng xếp $\gamma=0;0{,}5;0{,}9$; Diễn giải "mọi ứng viên cho cùng tham lam". Số đếm sau sửa: 35, trần 40.
- **Vòng chấm deck 3 (2026-12-24):** "Diễn giải: tham lam ở gốc theo dấu $1-2\gamma$; chứng nhận phủ cả chính sách trộn." Số đếm sau sửa: 37, trần 40.
- **Vòng chấm deck 4 (2026-12-24):** "Diễn giải: tham lam ở gốc theo dấu $1-2\gamma$; chứng nhận phủ chính sách trộn." (công thức không bị ngắt dòng). Số đếm sau sửa: 36, trần 40.

### Mạch 7. Tổng kết

`#/7`, `data-mach="tong-ket"`, 8 trang, 8 phút. Ghi chú `## Tóm tắt chương`. TB32, NT15, NT-RL-9; hiện dần được dùng (NT-RL-15(c)).

**Dòng dẫn (cho người viết, không lên trang):** mạch gom bốn khối của sơ đồ neo thành câu trả lời có điều kiện, hai bảng kết quả và phương pháp, câu hỏi tự kiểm tra, bài tập về nhà và tài liệu.

**Câu chuyện.** Sơ đồ neo trở lại với bốn khối đã học. Câu hỏi trung tâm có câu trả lời theo từng điều kiện: phương trình Bellman kỳ vọng nhờ tính Markov; một hệ tuyến tính có đúng một nghiệm khi $\gamma<1$; giải hệ tốn khoảng $\tfrac23n^3$ và cần $p$; chính sách tốt nhất thỏa một phương trình có cực đại, kiểm được nhưng chưa giải được. Mạch không dùng số của ví dụ (TB32); câu 1 của `L03-7-05` có số riêng của câu hỏi.

**Thứ tự trên deck:** `L03-7-00` → `L03-7-01` → … → `L03-7-07`. Bài tập tổng hợp đã ở cuối mạch 6 (`L03-6-12`, `L03-6-13`).

#### `L03-7-00` Tổng kết (điểm vào mạch 7)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-7"`.
- **Mặt trang:** `span.strand-number` "7."; h2 "Tổng kết"; `p.strand-keys` "phương trình Bellman kỳ vọng và nghiệm duy nhất · đánh giá chính sách bằng giải hệ tuyến tính · thứ tự bộ phận giữa các chính sách · phương trình Bellman tối ưu và chứng nhận tối ưu · giới hạn của phép giải trực tiếp".
- **Số đếm:** không tính.
- **Ghi chú diễn giả:** ý chính của mạch: câu hỏi trung tâm có câu trả lời kèm điều kiện, và mỗi kết quả của bài có một giả thiết không được bỏ. Thừa hưởng: hai phương trình Bellman, thuật toán giải hệ, định lý chứng nhận. Việc của mạch: gom kết quả, chỉ ra giới hạn. (≈ 60 âm tiết)
- **Lý do:** NT15, NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← lời giải bài tổng hợp `L03-6-13`; → sơ đồ neo.
- **Quyết định:** sửa trang tiêu đề mạch 7 của deck cũ (`L03R-07-00`).
- **Vòng chấm deck 1 (2026-12-24):** từ khóa "chứng nhận tối ưu".
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** dòng từ khóa viết lại theo kiến thức thu được sau mạch; cũ: "Bellman kỳ vọng · giải hệ · thứ tự · chứng nhận tối ưu".

#### `L03-7-01` Tổng kết: sơ đồ của bài
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - hình: `chapter-structure-summary.svg` (rộng ≥ 900 px; cùng bốn khối với `L03-1-04`; `figure.trace-stack`: `-base`, `-l1` thẻ vai trò, `-l2`, `-l3`, `-l4` nhãn ba mũi tên, `-l5` ô nét đứt): trên mỗi khối một thẻ vai trò xám "bài toán", "tính chất", "thuật toán chính", "cải tiến"; nhãn trên ba mũi tên, mỗi mũi tên hai nhãn ≤ 5 âm tiết: 1→2 "tách bước đầu" / "tính Markov", 2→3 "n trạng thái" / "gom n phương trình", 3→4 "so mọi chính sách" / "trung bình ≤ cực đại"; sau khối 4 một mũi tên nét đứt tới ô "chưa tìm được ứng viên"
- **Số đếm:** 0 (đo; 0 ký hiệu nội dòng); trần 60 (tiêu đề "Tổng kết: …"). Vòng 3 (mạch 7): câu nối bỏ (10 chữ, vượt quy ước ≤ 8, lặp việc của ba nhãn mũi tên); nhãn hình theo bản đã vẽ. Vòng 2 (mạch 7, ưu tiên 1): nhãn mũi tên nói khối sau dùng gì của khối trước, nhãn "$n$ trạng thái" cho $n$ nghĩa trước `L03-7-02`; ô nét đứt là giới hạn cụ thể, không nêu tên bài sau. Nhãn dài hơn 5 âm tiết tính vào số đếm (khoảng +30, dưới trần 60).
- **Ghi chú diễn giả:** khối 1 đặt bài toán giá trị khi biết $p$. Khối 2 cho phương trình Bellman kỳ vọng, trung bình theo $\pi$, nhờ tính Markov và tính dừng. Khối 3 viết các phương trình thành hệ tuyến tính có đúng một nghiệm khi $\gamma<1$ và cho thuật toán giải hệ. Khối 4 thay trung bình bằng cực đại theo hành động, cho phương trình mà nghiệm chứng nhận chính sách tối ưu. (≈ 100 âm tiết)
- **Lý do:** TB2, TB32 (sơ đồ neo cuối chỉ ghi tên khối và công cụ). **Mục tiêu:** khung. **Liên kết:** ← tiêu đề mạch; → câu trả lời.
- **Quyết định:** sửa `L03R-07-01` (sơ đồ bốn khối mới).
#### `L03-7-02` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách?"
  - `ul` (hiện dần từng mục; huy hiệu cùng màu với bốn khối của `L03-7-01`: ① cạnh hộp "Câu hỏi:" (khối bài toán), ② trước dòng 1, một huy hiệu ③ cao hai dòng trước dòng 2–3, ④ trước dòng 4):
    - "Phương trình Bellman kỳ vọng, nhờ tính Markov và tính dừng."
    - "MDP hữu hạn, $\tB\gamma<1$: hệ tuyến tính, đúng một nghiệm."
    - "Giải hệ: bậc $n^3$ phép tính, cần $p$."
    - "Tối ưu: phi tuyến; kiểm được ứng viên, chưa tìm được."
- **Số đếm:** 60 (đo; 3 ký hiệu nội dòng); trần 60. `NOTECOPY` ở câu hỏi trung tâm theo luật (NT11; NT28). Vòng 2 (mạch 7, ưu tiên 2): dòng 4 nêu cả kết quả lẫn giới hạn; "bậc $n^3$" định tính (hằng số $\tfrac23$ ở `L03-4-08`); $n$ có nghĩa nhờ nhãn mũi tên ở `L03-7-01`.
- **Ghi chú diễn giả:** câu trả lời của cả bài, mỗi dòng một điều kiện. Dòng 1 cần tính dừng của cả chính sách và hàm động lực. Dòng 2 còn đúng với $\gamma=1$ khi lượt chắc chắn kết thúc; luôn chậm cho thấy điều kiện đó không bỏ được. Dòng 3 là chi phí của khử Gauss trên ma trận đầy và cần biết đúng $p$. Dòng 4: phương trình tối ưu chứng nhận một nghiệm đề xuất; sự tồn tại nghiệm dẫn từ Szepesvári (2010); tìm nghiệm khi không liệt kê được chính sách là việc còn lại. Nguồn: Sutton và Barto §3.5–3.6, §4.1. (≈ 150 âm tiết)
- **Lý do:** NT11, TB32 (kết luận định tính kèm điều kiện, không số của ví dụ). **Mục tiêu:** khung. **Liên kết:** ← sơ đồ; → bảng kết quả.
- **Quyết định:** sửa `L03R-07-02` (câu hỏi mới, bốn điều kiện).
- **Vòng chấm deck 1 (2026-12-24):** bốn dòng đánh số ①–④ theo khối sơ đồ; dòng ④ "ứng viên thỏa đúng thì tham lam tối ưu". Số đếm sau sửa: 58, trần 60.
- **Vòng chấm deck 2 (2026-12-24):** dựng lại quanh hình mới `chapter-strip-deck.svg` (bốn khối đánh số 1–4); bốn dòng ①–④ khớp số khối: bài toán, Bellman kỳ vọng, giải hệ, tối ưu. Số đếm sau sửa: 60, trần 60.
#### `L03-7-03` Tổng kết: bảng kết quả
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - "**Ký hiệu:** $P_\pi$, $\tA{r_\pi}$: chuyển, thưởng một bước dưới $\tC\pi$."
  - bảng (hiện dần từng hàng):

    | Kết quả | Giả thiết không được bỏ | Công thức |
    |---|---|---|
    | Phương trình Bellman kỳ vọng | tính Markov, chính sách dừng, $\tB\gamma<1$ | $\tD{v_\pi}=\tA{r_\pi}+\tB\gamma P_\pi\tD{v_\pi}$ |
    | Nghiệm duy nhất | hữu hạn, $\tB\gamma<1$ | $\tD{v_\pi}=(I-\tB\gamma P_\pi)^{-1}\tA{r_\pi}=\sum_k\tB{\gamma^k}P_\pi^k\tA{r_\pi}$ |
    | Giá trị tối ưu | hữu hạn, $\tB\gamma<1$ | $\tD{v_*}(s)=\sup_{\tC\pi\in\Pi}\tD{v_\pi}(s)$ |
    | Chứng nhận tối ưu | hữu hạn, $\tB\gamma<1$, $\tD v$ thỏa đúng | $\tD v(s)=\max_a\sum_{s',r}p(s',r\mid s,a)[\tA r+\tB\gamma\tD v(s')]\Rightarrow\tD v=\tD{v_*}$, tham lam theo $\tD v$ tối ưu |

  - "Tồn tại nghiệm: Szepesvári (2010)." (hiện dần cùng hàng 4)

- **Số đếm:** 58 (đo; 3 ký hiệu nội dòng); trần 60 (tiêu đề khớp `CAP60_TITLE`, cổng N5). Vòng 3 (mạch 7): cột Giả thiết của hàng 4 ghi giả thiết thật của Định lý 03.17 ("$v$ thỏa đúng", câu 3 của `L03-7-05` kiểm nó); sự tồn tại nghiệm là kết quả dẫn nguồn, ra khỏi cột Giả thiết thành một dòng dưới bảng. Vòng 2 (mạch 7, ưu tiên 1): hàng 3 không còn ghi "chính sách ngẫu nhiên" là giả thiết (có chính sách tất định tối ưu, ghi chú dòng 921); ý "kể cả ngẫu nhiên" sang ô Bảo đảm của `L03-7-04`; hàng 2 có chuỗi Neumann làm lý do; hàng 4 đủ đối số, kết luận và nguồn của sự tồn tại nghiệm. Bảng sửa theo cổng L6: hàng 1 dùng dạng ma trận (ngắn, đủ đối số), hàng 3 ghi giả thiết, hàng 4 có công thức. Cột cuối mang tên "Công thức" (dàn ý: "Công thức hoặc thuật toán"; thuật toán ở bảng sau).
- **Ghi chú diễn giả:** mỗi hàng là một kết quả có tên trong ghi chú: Định lý 03.5, Định lý 03.10, Định nghĩa 03.14, Định lý 03.17. Cột giữa là giả thiết mà phản ví dụ của bài cho thấy không bỏ được: quy tắc đổi theo bước chẵn, lẻ làm hỏng dòng cuối của chứng minh; $\gamma=1$ với luôn chậm làm hệ vô nghiệm; $v_*$ lấy cận trên trên mọi chính sách, kể cả ngẫu nhiên, nên bốn chính sách tất định chưa đủ để so; một vector không thỏa phương trình tối ưu không chứng nhận gì, và chứng minh chứng nhận cần chuỗi Neumann, tức $\gamma<1$. (≈ 120 âm tiết)
- **Lý do:** bảng tổng kết của CLAUDE.md (`Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán`), TB32. **Mục tiêu:** 1, 2, 4, 5. **Liên kết:** ← vấn đề trung tâm; → bảng phương pháp.
- **Quyết định:** sửa `L03R-07-03` (bốn hàng mới, thêm phần tối ưu).
- **Vòng chấm deck 1 (2026-12-24):** hàng 1 thêm "hữu hạn"; ký hiệu $P_\pi^k$; hàng 3 "Thứ tự, giá trị tối ưu" với định nghĩa thứ tự; hàng 4 nêu giả thiết, nguồn tồn tại và "tham lam theo $v$ hay $q_*$: tối ưu". Số đếm sau sửa: 59, trần 60.
- **Vòng chấm deck 2 (2026-12-24):** cột đầu đánh số ①–④ khớp khối: hàng ① bài toán đánh giá (mới), ② Bellman kỳ vọng, ③ nghiệm duy nhất, ④ thứ tự bộ phận, $v_*$ và chứng nhận gộp. Số đếm sau sửa: 58, trần 60.
- **Vòng chấm deck 3 (2026-12-24):** hàng ④: định nghĩa thứ tự $\pi\ge\pi'\Leftrightarrow v_\pi\ge v_{\pi'}\ \forall s$ và $v_*=\max_aq_*$ trong ô Công thức. Số đếm sau sửa: 60, trần 60.
- **Vòng chấm deck 4 (2026-12-24):** hàng ④, dòng cuối ô Công thức: "$\forall s\Rightarrow v=v_*=\max_aq_*$; $q_*$: $a$ đầu ấn định" (thay "tham lam theo $v$ hay $q_*$", đã có ở `L03-7-04`). Số đếm sau sửa: 59, trần 60.
#### `L03-7-04` Tổng kết: phương pháp và giới hạn
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - bảng (hiện dần từng hàng; mũi tên cong từ ô Giới hạn của mỗi hàng xuống ô Phương pháp của hàng sau):

    | Phương pháp | Quy tắc | Dữ liệu dùng | Bảo đảm | Giới hạn |
    |---|---|---|---|---|
    | Cách tính của Bài 02 | chuỗi; đếm số bước | $p$, $\tC\pi$, $\tB\gamma$ | đúng, cấu trúc riêng | chọn đều chưa tính |
    | Giải hệ | $(I-\tB\gamma P_\pi)\tD v=\tA{r_\pi}$ | $p$, $\tC\pi$, $\tB\gamma$ | đúng $\tD{v_\pi}$, mọi $\tC\pi$ | $n^3$ mỗi lần; vô số chính sách |
    | Chứng nhận | kiểm phương trình tối ưu | $p$, $\tB\gamma$, $\tD v$ đề xuất | tham lam theo $\tD v$ không kém mọi $\tC\pi$ | cần sẵn ứng viên; phi tuyến |

- **Số đếm:** 58 (đo; 0 ký hiệu nội dòng); trần 60 (tiêu đề khớp `CAP60_TITLE`, cổng N5). Câu nối bỏ (N1), ý của nó thành mũi tên trên bảng (vòng 2, mạch 7); "Mẹo" đổi thành "Cách tính" (L7). Vòng 2: ô Bảo đảm nói rõ trên lớp chính sách nào; thêm "vô số chính sách" ("không cần $p$" giữ ở `L03-6-04`, để giữ trần 60 và `CELL6`); cột Dữ liệu ghi $\gamma$ ở cả ba hàng.
- **Ghi chú diễn giả:** ba cách tính giá trị, theo thứ tự xuất hiện trong bài, và giới hạn của mỗi cách. Cách tính của Bài 02 dựa vào cấu trúc riêng của từng chính sách, nên chọn đều không tính được. Giải hệ dùng cho mọi chính sách của MDP hữu hạn, dừng sau hữu hạn phép tính, nhưng mỗi lần chỉ đánh giá một chính sách và tốn cỡ $n^3$. Chứng nhận kiểm một nghiệm đề xuất của phương trình tối ưu; nó không cho cách tìm nghiệm khi số chính sách tất định $\lvert\mathcal A\rvert^n$ quá lớn để liệt kê. Cột "Giới hạn" là chỗ mở cho cải tiến tiếp theo (NT-RL-14). (≈ 140 âm tiết)
- **Lý do:** bảng phương pháp của TB32 và NT-RL-14 (cột "Giới hạn"). **Mục tiêu:** 3, 5. **Liên kết:** ← bảng kết quả; → câu hỏi tự kiểm tra.
- **Quyết định:** sửa (trang phương pháp của deck cũ, thêm cột Giới hạn).
- **Vòng chấm deck 1 (2026-12-24):** hàng 1 "cộng chuỗi theo bước" / "thưởng kỳ vọng không đổi"; hàng 2 "khi $\gamma<1$"; hàng 3 "$v$; hay $q$, không cần $p$". Số đếm sau sửa: 60, trần 60.
- **Vòng chấm deck 2 (2026-12-24):** cột đầu ghi số khối ①, ③, ④; hàng giải hệ "khử Gauss …, kiểm phần dư"; hàng chứng nhận "chưa tìm được ứng viên". Số đếm sau sửa: 60, trần 60.
- **Vòng chấm deck 3 (2026-12-24):** hàng ③ "khử Gauss …, kiểm phần dư, tính $q$"; hàng ④ Dữ liệu "$p,\gamma,v$", Bảo đảm "tham lam theo $v$ hay $q_*$: tối ưu". Số đếm sau sửa: 60, trần 60.
- **Vòng chấm deck 4 (2026-12-24):** hàng ③ "tính $q_\pi$". Số đếm sau sửa: 60, trần 60.
#### `L03-7-05` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** nêu kết quả đã dùng."
  - `ol` (hiện dần từng câu):
    - "Với $\tD{q_*}(s,\cdot)=(4;4;1)$, tại $s$ có mấy chính sách tất định tham lam, cùng giá trị không?"
    - "Giải hệ mọi chính sách tất định rồi so: có phủ chính sách ngẫu nhiên?"
    - "Giá trị học được thỏa gần đúng phương trình tối ưu; định lý chứng nhận còn áp dụng không?"
- **Số đếm:** 57 (đo; 2 ký hiệu nội dòng); trần 60. Câu 3 bỏ chữ "chỉ" để còn 20 đơn vị (`LINE20`, cổng L12). Vòng 2 (mạch 7, ưu tiên 3): câu 2 cũ nhắc lại `L03-3-07`, thay bằng câu ôn 1 của ghi chú, kiểm mạch 5 (thứ tự bộ phận, cần chứng nhận trên cả chính sách ngẫu nhiên).
- **Ghi chú diễn giả (lời giải, NT15):** câu 1 (câu ôn 3 của ghi chú): hai, chọn hành động thứ nhất hoặc thứ hai theo quy tắc phá hòa; theo hệ quả về $q_*$, cả hai đều tối ưu nên cùng giá trị $v_*$. Câu 2 (câu ôn 1 của ghi chú): không; phép so chỉ chạm bốn góc của hình vuông chính sách. Định lý chứng nhận phủ cả chính sách ngẫu nhiên; nếu dùng kết quả tồn tại chính sách tất định tối ưu (chỉ dẫn nguồn), phép so là đủ nhưng tốn $\lvert\mathcal A\rvert^n$ lần giải. Câu 3: không; định lý cần $v$ thỏa đúng phương trình tối ưu ở mọi trạng thái, nên với hàm xấp xỉ của chương trình chơi cờ, chính sách tham lam không có bảo đảm tối ưu từ định lý này. (≈ 150 âm tiết)
- **Lý do:** câu hỏi tự kiểm tra của TB32 (hai câu khái niệm, một câu vận dụng); `data-buoc="cau-hoi"` cho mạch tổng kết. **Mục tiêu:** 1, 2, 5. **Liên kết:** ← bảng phương pháp; → bài tập về nhà.
- **Quyết định:** sửa `L03R-07-05` (câu hỏi mới).
- **Vòng chấm deck 1 (2026-12-24):** bốn câu hỏi mới (hai chính sách tham lam và trộn; so với mọi chính sách ngẫu nhiên; phần dư khác 0; $\gamma=1$ không trạng thái kết thúc); lời giải ở ghi chú diễn giả. Số đếm sau sửa: 58, trần 60.
- **Vòng chấm deck 2 (2026-12-24):** bốn câu hỏi gắn ví dụ đã có: bài tổng hợp $\gamma=\tfrac12$ (trộn), bảng $q_*$ xe đua không có hàm động lực, ứng viên làm tròn (phần dư $0{,}00025$ ở mạch 4), luôn chậm $\gamma=1$; hộp không còn "nêu kết quả đã dùng". Số đếm sau sửa: 58, trần 60.
- **Vòng chấm deck 3 (2026-12-24):** câu 2 "Chỉ có $v_*$, không hàm động lực: đọc được chính sách tối ưu? Còn $q_*$?"; câu 4 "Chọn đều, $\gamma=1$: hệ còn đúng một nghiệm?" (có: $\det(I-P)=\tfrac18$). Số đếm sau sửa: 59, trần 60.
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
- **Vòng chấm deck 1 (2026-12-24):** hai cột "Tệp bài tập", "Ghi chú bài giảng"; 03.8, 03.11, 03.14 ghi "(trên lớp)". Số đếm sau sửa: 55, trần 60.
- **Vòng chấm deck 2 (2026-12-24):** 03.14 ghi "(tổng hợp, trên lớp)"; vẫn ở mạch 6. Số đếm sau sửa: 57, trần 60.

#### `L03-7-07` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`.
- **Mặt trang:**
  - `ul`:
    - "Sutton và Barto (2018). *Reinforcement Learning: An Introduction*, §3.5–3.6, §4.1."
    - "Szepesvári (2010). *Algorithms for Reinforcement Learning*, §2.2–2.3, Phụ lục A.2."
    - "Bertsekas (2020). *Rollout, Policy Iteration, and Distributed Reinforcement Learning*, §1.1, §5.1.2."
    - "Klein và Abbeel (bài giảng trực tuyến). CS188, UC Berkeley."
  - "Bài 04: giải MDP bằng quy hoạch động." (liên kết `lecture-04-giai-mdp-bang-quy-hoach-dong.html`)
- **Số đếm:** 49 (đo; 0 ký hiệu nội dòng); trần 60 (lint có đếm trang này: `is_ref` chỉ bỏ các kiểm câu, cổng N1). Viết gọn như deck 02 (tác giả, năm, tên sách, mục); tên đầy đủ, ấn bản, nhà xuất bản ở ghi chú diễn giả. Vòng 2 (mạch 7, tinh chỉnh): Bertsekas thêm §5.1.2 (nguồn của sự tồn tại nghiệm trong ghi chú); CS188 ghi "bài giảng trực tuyến" như ghi chú.
- **Ghi chú diễn giả:** Sutton, R. S. và Barto, A. G., ấn bản 2, MIT Press; Szepesvári, C., Morgan & Claypool; Bertsekas, D. P., Athena Scientific; Klein, D. và Abbeel, P., CS188: Introduction to Artificial Intelligence. Sutton và Barto §3.5–3.6 cho phương trình Bellman, sơ đồ cập nhật, lưới $5\times5$ và phương trình tối ưu; §4.1 cho phạm vi $\gamma=1$. Szepesvári §2.2 cho ví dụ tồn kho, §2.3 và Phụ lục A.2 cho sự tồn tại nghiệm và chính sách tối ưu tất định. Bertsekas §1.1 cho backgammon và AlphaZero. Ví dụ xe đua theo bài giảng MDP của CS188 (Klein và Abbeel). Deck nguồn: bài giảng học kỳ 2 năm học 2025–2026, MDP tr. 28–58, giải MDP tr. 4–9. (≈ 130 âm tiết)
- **Lý do:** CLAUDE.md của học phần (trang cuối, một dòng tới bài sau; NT-RL-9); bài học Bài 01–02 (nguồn CS188 ở trang dựng ví dụ và ở trang tài liệu). Người viết deck đối chiếu tên sách, năm, mục với danh mục tài liệu của ghi chú. **Mục tiêu:** khung. **Liên kết:** ← bài tập về nhà; → Bài 04.
- **Quyết định:** sửa `L03R-07-07` (danh mục mới).
**Thời lượng mạch 7:** tiêu đề 0,5; sơ đồ 1; vấn đề trung tâm 1,5; bảng kết quả 1,5; bảng phương pháp 1,5; câu hỏi tự kiểm tra 1; bài tập về nhà 0,5; tài liệu 0,5 → 8 phút.
- **Vòng chấm deck 2 (2026-12-24):** dòng nối "Tiếp theo: cách tìm ứng viên cho phương trình tối ưu." thay dòng nêu tên bài sau (luật cố định dòng 38). Số đếm sau sửa: 54, trần 60.

## 4. Mật độ đo từng trang

Số đo bằng `scratchpad/lec03/sb/dem_mat_do.py` (hàm `syll`, `n_inl`, `words`, `svg_labels`, `CAP60_TITLE` của `deck_lint.py`), chạy trên bản này; bìa và trang tiêu đề mạch không tính, "Tài liệu tham khảo" có tính (lint đếm trang này). Trần theo lint: 60 khi tiêu đề khớp `CAP60_TITLE` hoặc trang "Bài tập: …" không có "Lời giải:"; 30 cho trang có hình; 40 cho trang còn lại, kể cả "Ý tưởng chứng minh: …" và "Hội tụ: …". Cột cuối là số công thức nội dòng ngoài bảng (luật cố định "≤ 4"; ngoại lệ ở mục 7).

| Trang | Tiêu đề | Số đo | Trần | Nội dòng |
|---|---|---:|---:|---:|
| `L03-1-01` | Bìa | không tính | — | — |
| `L03-1-02` | Tiên quyết và quy ước | 35 | 40 | 2 |
| `L03-1-03` | Mục tiêu học tập | 58 | 60 | 0 |
| `L03-1-04` | Nội dung | 39 | 60 | 0 |
| `L03-1-05` | Bài toán: giá trị của một chính sách bất kỳ | 32 | 40 | 2 |
| `L03-1-06` | Ví dụ: xe đua và bốn chính sách | 23 | 30 | 0 |
| `L03-1-07` | Vấn đề trung tâm | 18 | 40 | 0 |
| `L03-1-08` | Ứng dụng: đánh giá quy tắc đặt hàng và nước đi backgammon | 8 | 30 | 0 |
| `L03-1-09` | Câu hỏi: vì sao cách tính của Bài 02 không đủ | 29 | 30 | 2 |
| `L03-2-00` | Phương trình Bellman kỳ vọng | không tính | — | — |
| `L03-2-01` | Vấn đề: giá trị qua một bước | 26 | 30 | 0 |
| `L03-2-02` | Ví dụ: một bước từ Mát dưới $\pi_1$ | 18 | 30 | 3 |
| `L03-2-03` | Bổ đề: tính Markov của phần tương lai | 29 | 30 | 4 |
| `L03-2-04` | Mệnh đề: $q_\pi$ theo $v_\pi$ | 30 | 30 | 3 |
| `L03-2-05` | Ví dụ: giá trị hai hành động ở Mát dưới $\pi_1$ | 13 | 30 | 3 |
| `L03-2-06` | Mệnh đề: $v_\pi$ theo $q_\pi$ | 25 | 30 | 3 |
| `L03-2-07` | Định lý: phương trình Bellman kỳ vọng (Bellman expectation equation) | 21 | 40 | 1 |
| `L03-2-08` | Ý tưởng chứng minh: phương trình Bellman kỳ vọng | 40 | 40 | 5 |
| `L03-2-09` | Hệ quả: phương trình Bellman cho $q_\pi$ | 25 | 30 | 4 |
| `L03-2-10` | Câu hỏi: trung bình theo chính sách | 38 | 40 | 2 |
| `L03-3-00` | Dạng ma trận và nghiệm duy nhất | không tính | — | — |
| `L03-3-01` | Bài toán: hai phương trình, hai ẩn | 40 | 40 | 2 |
| `L03-3-02` | Ví dụ: ma trận của $\pi_1$ | 28 | 30 | 2 |
| `L03-3-03` | Định nghĩa: ma trận chuyển (transition matrix) và vector phần thưởng (reward vector) | 40 | 40 | 3 |
| `L03-3-04` | Mệnh đề: dạng ma trận của phương trình Bellman kỳ vọng | 40 | 40 | 3 |
| `L03-3-05` | Định lý: nghiệm duy nhất và chuỗi Neumann (Neumann series) | 30 | 30 | 4 |
| `L03-3-06` | Ý tưởng chứng minh: nghiệm duy nhất | 30 | 30 | 3 |
| `L03-3-07` | Ví dụ: $\gamma=1$, luôn chậm suy biến | 26 | 30 | 2 |
| `L03-3-09` | Ý tưởng chứng minh: chuỗi Neumann | 25 | 40 | 3 |
| `L03-3-08` | Câu hỏi: dấu của giá trị | 38 | 40 | 4 |
| `L03-4-00` | Đánh giá chính sách bằng giải hệ | không tính | — | — |
| `L03-4-01` | Ý tưởng: khử từng ẩn, hữu hạn bước | 28 | 30 | 2 |
| `L03-4-02` | Thuật toán: ĐÁNH-GIÁ-GIẢI-HỆ và LẬP-HỆ | 29 | 40 | 3 |
| `L03-4-03` | Thuật toán: GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ, TÍNH-Q | 10 | 40 | 0 |
| `L03-4-04` | Chạy tay: luôn nhanh, LẬP-HỆ | 17 | 30 | 2 |
| `L03-4-05` | Chạy tay: GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ | 35 | 40 | 2 |
| `L03-4-06` | Chạy tay: luôn nhanh, TÍNH-Q | 25 | 30 | 1 |
| `L03-4-07` | Cài đặt: ĐÁNH-GIÁ-GIẢI-HỆ với numpy | 38 | 40 | 3 |
| `L03-4-08` | Hội tụ: phép giải trực tiếp | 30 | 30 | 3 |
| `L03-4-09` | Câu hỏi: LẬP-HỆ và ô "?" của chọn đều | 28 | 30 | 4 |
| `L03-4-10` | Bài tập: phương trình Bellman trên lưới 5×5 | 53 | 60 | 3 |
| `L03-5-00` | Thứ tự giữa các chính sách và giá trị tối ưu | không tính | — | — |
| `L03-5-01` | Bài toán: chính sách nào tốt nhất | 39 | 40 | 3 |
| `L03-5-02` | Ví dụ: $\gamma=0$, ghép hành động tốt hơn ở từng trạng thái | 15 | 30 | 1 |
| `L03-5-03` | Định nghĩa: thứ tự giữa các chính sách | 28 | 30 | 4 |
| `L03-5-04` | Định nghĩa: hàm giá trị tối ưu (optimal value function) | 40 | 40 | 5 |
| `L03-5-05` | Định nghĩa: chính sách tối ưu (optimal policy) | 30 | 30 | 4 |
| `L03-5-06` | Câu hỏi: so sánh hai chính sách | 37 | 40 | 3 |
| `L03-6-00` | Phương trình Bellman tối ưu | không tính | — | — |
| `L03-6-01` | Bài toán: so $\pi_1$ với mọi chính sách ngẫu nhiên | 26 | 30 | 1 |
| `L03-6-02` | Phương trình Bellman tối ưu (Bellman optimality equation) | 29 | 30 | 3 |
| `L03-6-03` | Ví dụ: phương trình tối ưu tại giá trị của $\pi_1$ | 36 | 40 | 4 |
| `L03-6-04` | Định nghĩa: chính sách tham lam (greedy policy) | 39 | 40 | 4 |
| `L03-6-05` | Định lý: chứng nhận tối ưu | 38 | 40 | 4 |
| `L03-6-06` | Ý tưởng chứng minh: chứng nhận tối ưu | 27 | 30 | 3 |
| `L03-6-07` | Hệ quả: phương trình Bellman tối ưu cho $q_*$, chọn hành động không cần $p$ | 35 | 40 | 4 |
| `L03-6-08` | Ví dụ: chứng nhận $\pi_1$, đọc chính sách từ $q_*$ | 29 | 30 | 4 |
| `L03-6-09` | Giới hạn: phép giải trực tiếp | 30 | 30 | 0 |
| `L03-6-10` | Câu hỏi: chi phí mỗi bước đổi chính sách tối ưu | 39 | 40 | 4 |
| `L03-6-11` | Bài tập: giá trị tối ưu và chính sách tối ưu viết qua nhau | 42 | 60 | 4 |
| `L03-6-12` | Bài tập: chính sách tối ưu đổi theo hệ số chiết khấu | 38 | 60 | 1 |
| `L03-6-13` | Bài tập: chính sách tối ưu đổi theo hệ số chiết khấu, lời giải | 36 | 40 | 3 |
| `L03-7-00` | Tổng kết | không tính | — | — |
| `L03-7-01` | Tổng kết: sơ đồ của bài | 0 | 60 | 0 |
| `L03-7-02` | Tổng kết: vấn đề trung tâm | 60 | 60 | 4 |
| `L03-7-03` | Tổng kết: bảng kết quả | 59 | 60 | 5 |
| `L03-7-04` | Tổng kết: phương pháp và giới hạn | 60 | 60 | 0 |
| `L03-7-05` | Tổng kết: câu hỏi tự kiểm tra | 59 | 60 | 4 |
| `L03-7-06` | Bài tập về nhà | 57 | 60 | 0 |
| `L03-7-07` | Tài liệu tham khảo | 54 | 60 | 0 |

Trung vị của 63 trang được đếm (sau vòng chấm deck 4, `deck_lint.py --counts` trên HTML): **30** (NT17: ≤ 30); 33 trang ≤ 30; 0 trang vượt trần lint (lớn nhất 60). Cột cuối là số công thức nội dòng do lint đếm.

## 5. Hình dùng trên từng trang

Tên tệp và lớp hiện dần theo danh sách hình deck v3 (vẽ xong 2026-12-24). Hình có lớp dùng `figure.trace-stack`: `img` nền `<tên>-base.svg`, rồi mỗi lớp `<tên>-lk.svg` mang `class="fragment"`; tệp `<tên>.svg` là hình đủ đã gộp lớp.

| Trang | Tệp (`img/lec-03/`) | Lớp hiện dần | Vai trò (NT30) |
|---|---|---|---|
| `L03-1-04` | `chapter-structure-deck.svg` | không | sơ đồ neo bốn khối (TB2); số mạch dưới khối; mũi tên 2 → 3 hai nhãn "mỗi trạng thái", "một phương trình" |
| `L03-1-06` | `racing-mdp-deck.svg` | `-base`, `-l1` | đồ thị chuyển của xe đua, nhãn cạnh $a\cdot p\cdot r$; "v = 0" ở Quá nhiệt; lớp `-l1` tô cạnh chậm N → M, nhãn "quay lại Mát" |
| `L03-1-08` | `applications-lookahead-deck.svg` | không | hai ứng dụng nhìn trước một bước: tồn kho, backgammon; thay bảng hai cột (vòng chấm deck 1) |
| `L03-1-09` | `state-dist-steps.svg` | `-base`, `-l1` (vòng chấm deck 3: lớp 1 mang 0, −3/16, "trôi", "v(M) = ?") | phân phối trạng thái theo bước dưới $\pi_1$ (giữ) và chọn đều (trôi, rò sang Quá nhiệt); mũi tên "chậm ½ → M", "nhanh ½ → chia đôi"; chú thích góc "chọn đều, một bước:", "Mát: 1,5", "Nóng: −4,5" |
| `L03-2-01` | `return-split-deck.svg` | không | tách lợi tức $G_t=R_{t+1}+\gamma G_{t+1}$; "lịch sử $H_t$", ô "kỳ vọng $=v(S_{t+1})$?" |
| `L03-2-02` | `one-step-tree-deck.svg` | `-base`, `-l1` ①, `-l2` ②, `-l3` ③ | cây một bước từ Mát dưới $\pi_1$; nhãn đề "sơ đồ cập nhật (backup diagram)"; ba nhãn đồng bộ ba dòng tính và ba nhãn dòng của `L03-2-08` |
| `L03-2-03` | `two-histories.svg` | không | hai lịch sử dồn về Mát, một tương lai chung; "cả hai: kỳ vọng 3,5" dưới hình nón |
| `L03-2-04` | `q-backup-general-deck.svg` | không | nửa dưới sơ đồ cập nhật, dạng tổng quát: $(s,a)$ ấn định, nhãn (2) $p$, (3) $r$, (4) $\gamma v_\pi(s')$ (vòng chấm deck 2, chờ vẽ) |
| `L03-2-05` | `one-step-tree-slow-deck.svg` | không | cây khi hành động đầu ấn định là chậm |
| `L03-2-06` | `q-average-tree-deck.svg` | không | $v_\pi(s)$ là trung bình theo $\pi$ của các $q_\pi(s,a)$ |
| `L03-2-09` | `backup-diagrams-deck.svg` | không | hai sơ đồ cập nhật cho $v_\pi$, $q_\pi$; chú giải "○ trạng thái", "● cặp $(s,a)$"; mũi tên nhạt "cập nhật" từ lá lên gốc |
| `L03-3-02` | `matrix-graph-pi1-deck.svg` | không | cạnh của đồ thị thành ô của $P_{\pi_1}$ (góc ô ghi cạnh "M→M" …, không mũi tên nối), cột $r_{\pi_1}$, cột tổng hàng, "thứ tự (M; N)"; Q xám, không cạnh vào |
| `L03-3-05` | `neumann-steps-deck.svg` | không | chuỗi Neumann: thưởng kỳ vọng từng bước nhân $\gamma^k$ |
| `L03-3-06` | `contraction-bars-deck.svg` | không | trung bình theo hàng không tăng chuẩn cực đại |
| `L03-3-07` | `gamma1-two-policies-deck.svg` | không | $\gamma=1$: luôn chậm không tới Q (vô nghiệm), luôn nhanh mọi lượt tới Q, $v=(-6;-10)$ |
| `L03-4-01` | `gauss-augmented-deck.svg` | `-base`, `-l1`, `-l2` | ma trận mở rộng của hệ $\pi_1$: khử ẩn, thế ngược |
| `L03-4-04` | `matrix-graph-pinh.svg` | `-base`, `-l1` hàng M, `-l2` hàng N | ba cạnh của luôn nhanh thành hàng của $P$ và ô của $r$; cạnh N → Q chỉ tới $r$, nhãn "không cột Q"; lớp đồng bộ hai hàng bảng vết `LẬP-HỆ` |
| `L03-4-06` | `q-vs-v-bars-deck.svg` | không | cột $q$ bốn cặp so với vạch $v$; được hay mất khi đổi hành động đầu (vòng chấm deck 2, chờ vẽ) |
| `L03-4-08` | `gauss-cost-staircase-deck.svg` | không | bậc thang chi phí khử Gauss, $\approx\tfrac23n^3$ |
| `L03-4-09` | `gauss-uniform-deck.svg` | `-base`, `-l1`, `-l2` | ma trận mở rộng của hệ chọn đều: khử ẩn, thế ngược, ô "?" (vòng chấm deck 2, chờ vẽ) |
| `L03-4-10` | `gridworld-5x5-slide.svg` | không | lưới $5\times5$: +10 ở A, +5 ở B, −1 khi ra biên, mũi tên A → A′, B → B′ |
| `L03-5-02` | `gamma0-values-deck.svg` | `-base`, `-l1` hai mũi tên "hơn", `-l2` vạch "cao nhất" | ba cột mỗi nhóm Mát, Nóng ($\pi_{\mathrm{ch}}$, $\pi_{\mathrm{nh}}$, $\pi_1$), cột $-10$ gãy trục; $\pi_2$ chỉ ở dòng tính |
| `L03-5-03` | `order-quadrants-gamma0.svg` | `-base`, `-l1` | thứ tự bộ phận trên mặt phẳng giá trị ở $\gamma=0$ |
| `L03-5-05` | `value-plane-gamma0.svg` | `-base`, `-l1` hai vạch và sao rỗng $v_*$, `-l2` góc dưới–trái tô nhạt, "π₁ tối ưu" | mặt phẳng giá trị ở $\gamma=0$: bốn chính sách tất định, miền chính sách ngẫu nhiên, $v_*$ là giao hai vạch cao nhất |
| `L03-6-01` | `policy-square-deck.svg` | không | hình vuông chính sách, bốn góc tất định có giá trị, tâm chọn đều; nhãn "mỗi điểm", "một chính sách" |
| `L03-6-02` | `backup-mean-max-deck.svg` | không | trung bình theo $\pi$ và cực đại theo $a$ từ Mát tại $v=(3{,}5;2{,}5)$; chấm hành động 2,75 / 3,5; lá 2,75; 3,75; 3,25; nhãn "lá: r + γv(s′)"; cây phải ghi "= 3,5" |
| `L03-6-06` | `loss-per-step-deck.svg` | không | các số hạng $\gamma^k(P^ku)(\mathrm M)\ge0$ của $v-v_{\pi'}$ cho chọn đều |
| `L03-6-08` | `policy-square-certified.svg` | không | cùng trục `policy-square-deck.svg`: chứng nhận phủ cả hình vuông, $\pi_1$ đánh dấu sao, tâm "chọn đều", mũi tên "≤ $\pi_1$" |
| `L03-6-09` | `bellman-max-kink.svg` | không | vế phải của phương trình tối ưu tại Mát là cực đại của hai đường thẳng (gãy tại 6,5), cắt $y=x$ tại $3{,}5$ |
| `L03-6-12` | `left-right-mdp-deck.svg` | không | MDP trái–phải của bài tổng hợp: gốc ở giữa, hai nút hai bên, không trạng thái kết thúc |
| `L03-7-01` | `chapter-structure-summary.svg` | `-base`, `-l1` thẻ vai trò, `-l2`, `-l3`, `-l4` nhãn ba mũi tên, `-l5` ô nét đứt | cùng bốn khối với `L03-1-04`; mỗi mũi tên hai nhãn ≤ 5 âm tiết; ô nét đứt "chưa tìm được ứng viên" |
| `L03-7-02` | `chapter-strip-deck.svg` | không | dải bốn khối đánh số 1–4 khớp các dòng ①–④ của `L03-7-02`, `L03-7-03`, `L03-7-04` (vòng chấm deck 2, chờ vẽ) |

Không dùng trên deck (chỉ ở ghi chú bài giảng): `racing-values.svg`, `backup-optimal.svg`, `gridworld-5x5.svg`, `gridworld-5x5-deck.svg` và các bản ghi chú `chapter-structure.svg`, `racing-mdp.svg`, `return-split.svg`, `one-step-tree.svg`, `one-step-tree-slow.svg`, `backup-diagrams.svg`, `matrix-graph-pi1.svg`, `gamma0-values.svg`, `policy-square.svg`, `backup-mean-max.svg`, `left-right-mdp.svg`. Bảng $q_*$ ở `L03-6-08` và bảng vết khử ẩn ở `L03-4-01` là bảng HTML, không có tệp SVG. Các tệp `robot-p0*.svg` trong `img/lec-03/` thuộc deck cũ; bỏ ở G6 sau khi deck mới thay thế (không xóa ở bước này). Nhãn hình theo yêu cầu sửa của vòng chấm deck 1 (`scratchpad/lec03/hinh/yeu-cau-v1.md`, B1–B12) đã vẽ lại tại chỗ; chín hình mới A1–A9 ở các hàng trên.

Vòng chấm deck 2: bốn hình mới A10–A13 ở các hàng trên và sửa nhãn tại chỗ B13–B28 (trong đó `two-histories` đổi $h_t$ thành $h_1$) theo `scratchpad/lec03/hinh/yeu-cau-v2.md`; chưa vẽ khi đồng bộ tệp này.

Vòng chấm deck 3: tách lớp A14 và sửa nhãn B29–B39 theo `scratchpad/lec03/hinh/yeu-cau-v3.md`.

## 6. Số trang và thời lượng

| Mạch | Trang | Phút |
|---|---:|---:|
| 1. Mở đầu | 9 | 13 |
| 2. Phương trình Bellman kỳ vọng | 11 | 22 |
| 3. Dạng ma trận và nghiệm duy nhất | 10 | 18 |
| 4. Đánh giá chính sách bằng giải hệ | 11 | 20 |
| 5. Thứ tự giữa các chính sách và giá trị tối ưu | 7 | 11 |
| 6. Phương trình Bellman tối ưu | 14 | 28 |
| 7. Tổng kết | 8 | 8 |
| **Cộng** | **70** | **120** |

70 trang (trần NT-RL-15(a) 72, chốt của điều phối viên 70; dàn ý ước 69; vòng chấm deck 3 thêm `L03-3-09`), bảy mạch. 30 phút còn lại của ba tiết dành cho bài tập và chạy bốn hàm `numpy` (CLAUDE.md của học phần, "Timing").

## 7. Lệch so với dàn ý và bản giao việc

1. **Bài tổng hợp ở cuối mạch 6** (`L03-6-12`, `L03-6-13`), theo luật cố định (dòng 14), NT-RL-14 bước 10, TB32 và quyết định của điều phối viên sau cổng NT v1; lệch dàn ý và bảng mạch hiện tại của `exercises.md` (mạch 7). Liên kết "Trùng trang chiếu" của 03.14 là `#/6/13`, `#/6/14`; bảng mạch của `exercises.md` cập nhật ở G6. Mạch 6 có 14 trang, 28 phút; mạch 7 còn 8 trang, 8 phút.
2. **Trang tiêu đề mạch không có bản thu nhỏ sơ đồ neo.** NT-RL-18 chỉ cho số mạch, `h2`, `p.strand-keys`; như Bài 02.
3. **"Vấn đề trung tâm" đứng sau ví dụ** (`L03-1-07`), không trước bài toán như dàn ý: TB19, TB20.
4. **Hai trang ứng dụng gộp thành một bảng** (`L03-1-08`), để listing chia hai trang mà mạch 1 vẫn 9 trang.
5. **Tên "chuỗi Markov cảm sinh", "quá trình phần thưởng Markov (MRP)" ở ghi chú diễn giả** `L03-3-03`, không lên mặt trang (TB11: một phần tử mới mỗi trang).
6. **Câu hỏi mạch 3 và mạch 5 đổi.** Câu của dàn ý ($\gamma=1$, chính sách nào suy biến; luôn chậm và luôn nhanh ở $\gamma=0$) được trả lời ngay trên mặt trang `L03-3-07` và trên nhãn hình `gamma0-values.svg`. Câu mới: dấu của $v_\pi$ khi $r_\pi\ge0$ (chuỗi Neumann; câu tự kiểm tra 3 của ghi chú §3) và $v_\pi=(3;0)$, $v_{\pi'}=(2;2)$ (thứ tự bộ phận và $\sup$ từng trạng thái).
7. **Listing hai trang.** Bản giao việc ghi "listing ≤ 8 dòng"; `ĐÁNH-GIÁ-GIẢI-HỆ` với bốn hàm con có 28 dòng, chia `L03-4-02` (6 + 9 dòng, chú thích cuối dòng gắn bước với tính chất) và `L03-4-03` (8 + 5 dòng); mỗi cột ≤ 9 dòng, trong giới hạn 14 dòng mỗi cột của NT-RL-14.
8. **Mạch 5:** định nghĩa chính sách tối ưu tách khỏi trang $v_*$ (`L03-5-05`) và Nhận xét 03.15 thành dòng "Lưu ý:" của trang đó, thay trang Nhận xét riêng của dàn ý; cùng 7 trang.
9. **Luận điểm bìa:** "trung bình" đổi thành "kỳ vọng" (TB26), cùng 22 âm tiết.
10. **Mục tiêu:** năm dòng thay sáu (luật cố định "3–5 dòng"); mục tiêu 1 và 2 của dàn ý gộp; bảng NT34 phủ đủ sáu mục tiêu của ghi chú.
11. **Câu nối** (cổng N1, N2): mỗi câu nối ≤ 8 chữ, và bỏ ở trang mà tiêu đề đã nêu chỗ chuyển; ý của câu nối bỏ chuyển xuống ghi chú diễn giả, mở đầu mục đó. Vòng 1: mỗi mạch có câu nối vào (kết quả thừa hưởng hoặc bài toán) và câu nối ra (giới hạn cụ thể) trên mặt trang, ≤ 8 chữ: mạch 2 `L03-2-01` / `L03-2-10`; mạch 3 `L03-3-01` / `L03-3-08`; mạch 4 `L03-4-01` / `L03-4-10`; mạch 5 `L03-5-01` / `L03-5-06`; mạch 6 `L03-6-01` / `L03-6-13`. Số đo sau sửa: trung vị 30, không trang nào vượt trần lint.
12. **Bảng kết quả** `L03-7-03` có cột "Công thức" thay "Công thức hoặc thuật toán"; thuật toán ở bảng phương pháp `L03-7-04`.
13. **Ứng dụng tồn kho không có hình** `inventory-day.svg` của Bài 02 (nhãn "Thấy", "Dừng" riêng của Bài 02; không trong danh sách hình của Bài 03); bảng hai cột thay hình.
14. **Ví dụ của mạch 2 dùng hai trang tiếp nối** (`L03-2-02`, `L03-2-05`) như dàn ý; vòng 2 đổi chỗ trang vấn đề–trực giác (`L03-2-01`) lên trước ví dụ có số (`L03-2-02`).
15. **Luật cố định "≤ 4 ký hiệu nội dòng" giữ ở mọi trang** (vòng 1, quyết định của điều phối viên: ngoại lệ ở `L03-2-03`, `L03-2-10`, `L03-3-05` không được chấp nhận). `L03-2-03` đưa điều kiện vào hai dòng chữ ngắn; `L03-2-10` gom ba phương án vào một công thức hiển thị; `L03-3-05` gộp (a)–(c) vào câu định lý và công thức hiển thị; `L03-4-02` viết đầu vào bằng chữ; `L03-5-04` chuyển dòng thay số thành bất đẳng thức hiển thị; `L03-5-06` đưa dữ kiện lên công thức hiển thị. Cột cuối mục 4: mọi trang ≤ 4.
16. **Ngoại lệ "≤ 1 phần tử mới" (TB11, TB24; cổng L1):** `L03-1-06` (bảng tên năm chính sách tính là một phần tử), (vòng 2: `L03-2-09` hết ngoại lệ, tên "sơ đồ cập nhật" chuyển về cây ở `L03-2-02`), `L03-5-04` (cặp $v_*$, $q_*$ cùng một định nghĩa; $\Pi$ là lớp đã có từ Bài 02); `L03-5-03` đặt "thứ tự bộ phận" ở dòng hiện dần riêng.
17. **Chứng minh của kết quả phụ (NT6, TB28; cổng M10):** `L03-2-02` (cây có ba nhãn, vòng 2) là lộ trình chứng minh của `L03-2-03`, `L03-2-04`; `L03-2-08` là ý tưởng chứng minh của `L03-2-06`, `L03-2-07`, `L03-2-09`; `L03-3-04` có dòng "Chứng minh."; `L03-6-07` có dòng "Ý tưởng chứng minh." trên mặt trang (vòng 1); chứng minh đủ ở ghi chú diễn giả. Dòng "Ý nghĩa:" có số của `L03-2-03` ở ghi chú diễn giả, để trang dưới trần.
18. **Thứ tự trang đổi ở vòng 1** (trình tự vấn đề → trực giác → ví dụ có số → phát biểu; NT-RL-14 bước 5): ví dụ ma trận của $\pi_1$ `L03-3-02` đứng trước định nghĩa `L03-3-03`; trang ý tưởng "giải hệ một lần" chuyển từ cuối mạch 3 về đầu mạch 4 (`L03-4-01`), ngay trước listing; ví dụ có số của phương trình tối ưu `L03-6-03` đứng trước định nghĩa chính sách tham lam và định lý (`L03-6-04` … `L03-6-07`). Số trang không đổi (69); mạch 3 còn 9 trang, mạch 4 có 11. Mã trang trong tệp này đã đánh lại theo thứ tự mới.
19. **`NOTECOPY` theo luật (NT28; cổng L11):** câu hỏi trung tâm ở `L03-1-07`, `L03-7-02` (NT11 đòi chép đúng câu của ghi chú) và tên mạch "Thứ tự giữa các chính sách và giá trị tối ưu" ở `L03-1-04` (trùng tiêu đề `##`, NT-RL-18).
20. **Vòng 2 (2026-12-24), sửa theo tám báo cáo chấm storyboard** (bảng xử lý `scratchpad/lec03/sb-xu-ly-vong2.md`): mạch 4 dựng lại quanh bảng vết khử ẩn ở `L03-4-01` (khử Gauss trên hệ của $\pi_1$ thay phép nghịch đảo $2\times2$ của Ví dụ 03.6; cùng số, lệch cách giải của ghi chú, câu hỏi cho tác giả T12) và hình đồ thị → ma trận ở `L03-4-04`; $\gamma<1$ lên mặt trang `L03-4-02`, `L03-4-07`, `L03-4-08`, `L03-3-05`; hệ của chọn đều giải có đường tính ở `L03-4-09` (đóng ô "?"); mỗi mạch dùng đích danh đầu ra của mạch trước ở câu nối vào (mục 2); bảy hình mới (mục 5). Số trang giữ 69: hai đề xuất thêm trang của mạch 2 (tách `L03-2-09`, trang vận dụng chọn đều ở Nóng) không làm, vì trang vận dụng trả lời trước câu hỏi `L03-4-09` và trùng Bài tập 03.1(a) (câu hỏi T2 của vòng 1); tên "sơ đồ cập nhật" chuyển về `L03-2-02` để `L03-2-09` còn một phần tử mới.

21. **Vòng chấm deck 1 (2026-12-24)**, sửa theo bảy báo cáo chấm deck và báo cáo chính xác (bảng xử lý `scratchpad/lec03/deck-xu-ly-v1.md`): 52 trang đổi mặt trang (dòng "Vòng chấm deck 1" ở từng mục); vấn đề trung tâm `L03-1-07` chuyển về sau câu hỏi `L03-1-09` (mã giữ); bảng ứng dụng `L03-1-08` thành hình; chín hình mới (mục 5); mạch 4 giữ chạy tay trên luôn nhanh như Ví dụ 03.7 của ghi chú (đề xuất đổi sang chọn đều bị bác, P1). Số trang giữ 69.

22. **Vòng chấm deck 2 (2026-12-24)**, sửa theo bảy báo cáo chấm deck vòng 2 và bốn mục được nhận của báo cáo chính xác v2 (bảng xử lý `scratchpad/lec03/deck-xu-ly-v2.md`): 39 trang đổi mặt trang, 1 trang chỉ đổi ghi chú diễn giả (dòng "Vòng chấm deck 2" ở từng mục). Mạch 7 dựng lại quanh dải bốn khối đánh số `chapter-strip-deck.svg`: số ①–④ ở `L03-7-02`, `L03-7-03`, `L03-7-04` khớp khối; câu tự kiểm tra `L03-7-05` gắn ví dụ đã có. `L03-7-07` bỏ tên bài sau (luật cố định dòng 38), giữ dòng nối của NT15. Bài tập 03.14 vẫn ở mạch 6 (đề xuất chuyển sang Tổng kết của báo cáo chính xác v2 không nhận, giữ quyết định vòng 1). Bốn hình mới (mục 5). Số trang giữ 69.

23. **Vòng chấm deck 3 (2026-12-24)**, sửa theo chỗ hổng trong phần kể lại của bảy báo cáo vòng 3 (bảng xử lý `scratchpad/lec03/deck-xu-ly-v3.md`): 21 trang đổi, một trang mới `L03-3-09` "Ý tưởng chứng minh: chuỗi Neumann" (70 trang, trong trần 72). Mạch 4: phần dư gắn với sai số qua đồng nhất $v-r-\gamma Pv=A(v-v_\pi)$ (dòng thay số ở `L03-4-05`, chú thích ở `L03-4-03`); cận $e/(1-\gamma)$ vẫn không đưa lên (bác hai lần, P1). Hình: A14, B29–B39 (mục 5).

24. **Vòng chấm deck 4 (2026-12-24)**, một lượt sửa gọn ở mạch 3, 4, 6, 7 theo bốn báo cáo vòng 4 (bảng xử lý `scratchpad/lec03/deck-xu-ly-v4.md`): chỉ các sửa xong trong một trang, không thêm trang, không hình mới, không sửa SVG. Thứ tự mạch 3 đổi thành `L03-3-06` → `L03-3-07` → `L03-3-09` → `L03-3-08`. Mạch 1, 2, 5 không đổi. Cận $e/(1-\gamma)$ vẫn không đưa lên (bác hai lần, P1).

## 8. Điểm chưa chắc cho điều phối viên

- Bảng mạch của `exercises.md` và dòng "Trùng trang chiếu" của 03.14 (`#/6/13`, `#/6/14`) cần cập nhật ở G6 theo chỗ đặt mới; bảng "Bài tập về nhà" `L03-7-06` đã xếp 03.14 vào mạch 6.
- Số đo trong tệp này lấy từ `dem_mat_do.py` trên storyboard; người viết deck đo lại bằng `deck_lint.py` trên HTML. Các trang 35–40 của trần 40 (`L03-1-02`, `L03-1-08`, `L03-2-08`, `L03-2-10`, `L03-3-03`, `L03-3-05`, `L03-3-06`, `L03-3-08`, `L03-4-08`, `L03-4-09`, `L03-5-03`, `L03-5-04`, `L03-5-06`, `L03-6-05`, `L03-6-07`, `L03-6-13`) và các trang có hình ở 29–30 (`L03-1-06`, `L03-1-09`, `L03-2-03`, `L03-2-09`, `L03-5-05`, `L03-6-02`, `L03-6-08`) không được thêm chữ khi dựng.
- Bài tập 03.8 trên `L03-6-11` gộp (a), (b) và (c)–(e) của tệp bài tập thành hai mục; lời giải ở tệp bài tập không đổi.
- Câu hỏi cho tác giả từ vòng 1 (nguồn trên trang ứng dụng, trần trang bài tập có hình, trần trang "Hội tụ", câu hỏi trung tâm, vị trí $q_*$, vai trò mạch 5, dòng "Bài 04" ở trang tài liệu, ký hiệu trong ô bảng) ghi ở `sb-xu-ly-vong1.md`; câu hỏi mới của vòng 2 (T11–T15: vị trí vấn đề trung tâm theo TB20, khử Gauss thay nghịch đảo ở `L03-4-01`, bài 03.8 trùng `L03-6-07`, câu tự kiểm tra 1 của ghi chú §1.1, cặp $v_*$, $q_*$ là một phần tử mới) ghi ở `sb-xu-ly-vong2.md`; G6 chuyển cả hai sang tệp đề xuất cho tác giả.
- Bảy hình mới của vòng 2 (mục 5) cần vẽ trước khi dựng deck; `L03-7-01` sẽ lên khoảng 40/60 khi nhãn mũi tên dài hơn 5 âm tiết được đếm trên SVG thật.
- Dòng "Bài 04: giải MDP bằng quy hoạch động." ở `L03-7-07` theo tiền lệ Bài 02 (NT-RL-9); luật cố định cấm tên bài sau ở các trang khác.
