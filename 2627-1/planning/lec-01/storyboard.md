# Storyboard Bài 01: Giới thiệu Học tăng cường (dựng lại theo NT-RL-14, bản sửa 2, 2026-12-23)

Tệp này thay toàn bộ storyboard cũ (70 trang, đợt 2026-10-12 và 2026-11-13); bản cũ còn trong lịch sử git. Deck dựng lại toàn bộ, bỏ `data-slide-id` cũ (NT-RL-15(g)); tên tệp giữ. Bản sửa 1 xử lý báo cáo chấm vòng 1 (`nhan-xet-claude-storyboard-toan-bai-2026-12-23-vong1.md`), báo cáo cổng NT và bảng quyết định trong `review-log.md` (mục "Chấm storyboard toàn bài, vòng 1"). Bản sửa 2 xử lý chín báo cáo chấm (`nhan-xet-claude-storyboard-toan-bai-2026-12-23-vong2.md`, `nhan-xet-claude-storyboard-mach{1..7}-2026-12-23-vong1.md`), cổng NT vòng 2 (`cong-nt-storyboard-2.md`) và 15 quyết định của điều phối viên (bản giao việc sửa 2). Bảng xử lý từng mục ở mục 13 (13.1–13.2 cho bản sửa 1, 13.4 cho bản sửa 2).

- **Deck:** `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` (viết lại), `<html lang="vi" data-lecture="01">`.
- **Nguồn nội dung (P1):** ghi chú `materials/lec-01/lecture-note.md` (bản da8c532, trùng `scratchpad/lec01/frozen/lecture-note-v2.md`); tập bài tập `materials/lec-01/exercises.md` (bản a4ee3a0, Bài tập 01.13–01.19); số liệu `scratchpad/lec01/so-lieu.md`; mã `scratchpad/lec01/ma-ghi-chu.py`; deck nguồn `RL-hk2-2025-2026/` (bản đồ trang ở `phan-tich-nguon.md`).
- **Quy tắc:** NT1–NT34, P1–P11 (`AGENTS.md`, "Tham số trang chiếu của học phần"), NT-RL-7 … NT-RL-17 (đặc biệt NT-RL-13, -14, -15), TB1–TB33, VP1–VP25, VP-RL-11, `CLAUDE.md` mục "Deck structure and content", luật cố định của học phần (`tools/courses/rl-plan/luat-co-dinh.md`). Mặt trang và ghi chú diễn giả viết theo `no-ai-slop` chế độ Edit.
- **Luật cố định áp dụng khi viết bản này:** ghi chú diễn giả chỉ giảng lại ý đã có trên mặt trang, không mang ý mà mặt trang thiếu; ý nào không đặt được lên mặt trang thì bỏ. Không có phương án "chuyển sang ghi chú diễn giả" cho trang vượt trần.
- **Số đếm mật độ:** đo bằng `scratchpad/lec01/sb/dem_mat_do.py`, dùng đúng các hàm `syll`, `n_inl`, `words`, `svg_labels` của `tools/deck/deck_lint.py`: token có chữ hay số ngoài KaTeX, cộng 1 cho mỗi `$…$` nội dòng, cộng chữ (có chữ cái) trong mọi ô bảng kể cả hàng tiêu đề, cộng mọi âm tiết của nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, khối `<pre>` và ghi chú diễn giả không tính. Trần: 40; trang có hình 30; 50 cho "Hội tụ: …", "Ý tưởng chứng minh: …", "Tính đúng: …" theo luật cố định (`deck_lint.py` chưa biết trần này, nên storyboard giữ các trang đó ≤ 40 khi được); 60 cho tiêu đề "Mục tiêu học tập", "Nội dung", "So sánh …", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập …" không có "Lời giải:"; trung vị ≤ 30. Mỗi trang ghi số đo ở dòng "Số đếm"; bảng đủ ở mục 11.
- **Quy ước viết mục "Mặt trang"** (để script đếm được): mỗi dòng `- "…"` là một `<p>` hay `<li>` trên mặt trang; `- hiển thị:` là công thức hiển thị; các dòng `| … |` là bảng; `- hình:` nêu tệp SVG; listing nằm trong khối mã.
- **Số hiệu khối** theo ghi chú da8c532 (Định nghĩa 01.11 bài toán Tic-tac-toe, 01.12 chính sách, 01.13 hàm giá trị, Mệnh đề 01.14, Mệnh đề 01.16, Định nghĩa 01.17 nước tham lam, 01.18 mô hình, Thuật toán 01.20, Định nghĩa 01.21, Thuật toán 01.23; Bài tập 01.9 bài tổng hợp). Trên mặt trang, số hiệu một kết quả xuất hiện nhiều nhất một lần mỗi trang.

## 1. Câu hỏi, luận điểm, mục tiêu, khung chung

**Câu hỏi trung tâm (trang `L01-1-10`):** Không biết đối thủ, thắng thua chỉ biết ở cuối ván, X học chọn nước tốt thế nào? (ghi chú: "Người chơi học chọn nước đi tốt thế nào khi thắng thua chỉ biết ở cuối ván?"; deck thêm "không biết đối thủ" theo mạch 1, G5, và gọi người chơi là X để dòng ≤ 20 âm tiết)

**Bìa (Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88)):** không có dòng luận điểm. Câu cũ "Học chọn nước đi tốt từ kết quả của các ván đã chơi." bỏ khỏi mặt trang; ý của nó nằm ở ghi chú diễn giả của bìa.

**Mục tiêu học tập (NT-RL-13 của học phần thắng NT11: giữ năm dòng; trang `L01-1-03`):** mở bằng "Sau bài này, sinh viên có thể:"

1. Mô tả bài toán học từ phần thưởng, không từ nhãn. (11 âm tiết)
2. Tính lợi tức bằng hệ thức đệ quy. (8)
3. Phân biệt chính sách, hàm giá trị và mô hình. (10)
4. Cập nhật giá trị thế cờ bằng sai phân thời gian. (11)
5. Giải thích vai trò của thăm dò khi chọn nước. (10)

**Bảng mục tiêu → trang → bài tập (NT34; đủ sáu mục tiêu của ghi chú):**

| Mục tiêu của ghi chú | Dòng của deck | Trang phục vụ | Bài tập trong ghi chú | Bài tập trong `exercises.md` |
|---|---|---|---|---|
| 1. Mô tả bài toán bằng tác tử, môi trường, trạng thái, quan sát, hành động, phần thưởng; trạng thái khác quan sát | 1 | `L01-1-05` … `L01-1-10`; `L01-2-01` … `L01-2-06`; `L01-3-06`, `L01-3-07` | 01.1, 01.2, 01.12 | 01.15 |
| 2. Phân biệt phần thưởng với nhãn của học có giám sát | 1 (gộp) | `L01-2-07`, `L01-2-08`, `L01-3-01` | 01.2 | — |
| 3. Tính lợi tức của một lượt bằng hệ thức đệ quy | 2 | `L01-3-01` … `L01-3-05`, `L01-3-08` | 01.3, 01.4, 01.11 | — |
| 4. Phân biệt chính sách, hàm giá trị, mô hình; giá trị phụ thuộc chính sách; phân tích một bước cần mô hình | 3 | `L01-4-01` … `L01-4-12` | 01.5, 01.6, 01.7, 01.10 | 01.15, 01.16, 01.19 |
| 5. Cập nhật giá trị thế cờ bằng sai phân thời gian | 4 | `L01-5-01` … `L01-5-11`; `L01-6-10`, `L01-6-11` | 01.8, 01.9 | 01.16, 01.17, 01.18, 01.19 |
| 6. Xung đột thăm dò–khai thác, vai trò của nước ngẫu nhiên | 5 | `L01-6-01` … `L01-6-11` | 01.9, 01.12 | 01.13, 01.14, 01.17, 01.18, 01.19 |

Mỗi trang nội dung phục vụ ít nhất một mục tiêu (trường "Mục tiêu" của từng trang); trang khung (bìa, tiên quyết, mục tiêu, nội dung, tài liệu) không tính. `exercises.md` ghi mục tiêu theo sáu số của ghi chú; cột đầu dùng đúng sáu số đó.

**Khung lý thuyết chung:** một bài toán, điều khiển trong Tic-tac-toe: X cầm quân, biết luật, không biết cách chơi $\sigma$ của O, cần một quy tắc chọn nước có xác suất thắng cao; giới hạn: không biết O, O có thể đổi cách chơi. Ví dụ chung của cả bài (TB25): thế cờ $p$ (X ở ô 3, 5; O ở ô 2, 7, 8; còn ô 1, 4, 6, 9; đến phiên X), thế cờ $q$ sau X 4, O 1, và hai ván học từ $p$ ($\alpha=0{,}5$, O chọn đều). Robot dọn dãy bốn ô chỉ xuất hiện một dòng kết quả ở mạch 2 và mạch 3.

**Ánh xạ NT-RL-14 (Bài 01 theo GC-RL-20: thuật toán đi vòng rút gọn ý tưởng, mã giả, một lượt tính tay; luật cố định thêm một trang "Cài đặt" cho thuật toán chính, quyết định 1 của bản sửa 2):**

| Bước NT-RL-14 | Nơi trên deck |
|---|---|
| 1 bài toán | `L01-1-05` |
| 2 ví dụ, cách làm thô | `L01-1-06` … `L01-1-08` (cây trò chơi là cách làm thô, mốc so sánh) |
| 3 ứng dụng có nguồn | `L01-1-09` (nguồn rút gọn trên mặt trang) |
| 4 tính chất (chu trình khái niệm TB27) | mạch 2, mạch 3 (Mệnh đề 01.9), mạch 4 (Mệnh đề 01.14, Mệnh đề 01.16) |
| 5 ý tưởng, cập nhật tính tay | `L01-5-01` … `L01-5-04` |
| 6 listing, chạy tay | `L01-5-05`, `L01-5-05b` (listing hai trang), `L01-5-06` |
| 7 cài đặt | `L01-5-07` (điểm cài đặt, không mã; mã ở ghi chú §5.4) |
| 8 đánh giá | `L01-5-08` (trang "Hội tụ: …" gộp điểm dừng, chệch, phương sai, chi phí) |
| 9 cải tiến (vòng rút gọn) | mạch 6: giới hạn có số `L01-6-01`, khái niệm `L01-6-02`, ý tưởng `L01-6-03`, `L01-6-04`, listing các dòng đổi `L01-6-05`, chạy tay `L01-6-06`, đánh giá `L01-6-07` |
| 10 câu hỏi, bài tập | câu hỏi `L01-5-10`, `L01-6-08`; bài tập `L01-5-11`, `L01-6-09`; bài tập tổng hợp `L01-6-10`, `L01-6-11` |
| Tổng kết (TB32) | mạch 7 |

**Màu đại lượng (NT32, cả deck; lớp `term-a` … `term-d` của `lecture-style.css`, macro `\tA` … `\tD`):**

| Macro | Lớp, màu | Đại lượng | Dùng ở |
|---|---|---|---|
| `\tA` | `term-a`, gạch | phần thưởng $R_{t+1}$ | `L01-3-02`, `L01-3-03`, `L01-3-04`, `L01-4-05`, `L01-4-06`, `L01-4-07`, `L01-5-01` |
| `\tB` | `term-b`, xanh dương | phần sau: $G_{t+1}$, $v_\pi(S_{t+1})$, mục tiêu $V(\tilde s')$ | `L01-3-03`, `L01-3-04`, `L01-4-05`, `L01-4-06`, `L01-4-07`, `L01-5-01`, `L01-5-03`, `L01-5-04` |
| `\tC` | `term-c`, tím | giá trị hiện tại $V(\tilde s)$ | `L01-5-03`, `L01-5-04` |
| `\tD` | `term-d`, xanh lục | bước học $\alpha$ | `L01-5-03`, `L01-5-04` |

Màu luôn kèm nhãn chữ (`\underbrace` và dòng `.formula-legend`), không phân biệt bằng màu.

**Ký hiệu và thuật ngữ của deck (kiểm NT9, NT21, NT32, VP-RL-11):** cột "Tiếng Anh" ghi trang nội dung đầu tiên đặt tên tiếng Anh trong ngoặc (NT21: "ở lần đầu trên trang nội dung"); trang khung (mục tiêu ≤ 12 âm tiết mỗi dòng, nội dung) chỉ dùng tên tiếng Việt. Cột "Nhắc lại" ghi trang dùng lại sau ≥ 5 trang và cách nhắc tại chỗ.

| Ký hiệu, thuật ngữ | Nghĩa | Trang đặt | Tiếng Anh, trang | Nhắc lại tại chỗ |
|---|---|---|---|---|
| học có giám sát | học từ cặp (đầu vào, nhãn đúng) | `L01-1-02` | supervised learning, `L01-2-08` | — |
| $p$ | X ở ô 3, 5; O ở ô 2, 7, 8; đến phiên X | `L01-1-06` | — | hình bàn cờ ở `L01-4-05`, `L01-6-01`, `L01-6-04`; bảng ở `L01-6-09` |
| $q$ | sau X 4, O 1 từ $p$ | `L01-2-01` | — | hình `ban-co-q.svg` ở `L01-4-01`; hình ở `L01-6-04` |
| tác tử, môi trường | X; bàn cờ, luật và O | `L01-2-02` | agent, environment, `L01-2-02` | — |
| phần thưởng $R_{t+1}$ | số đánh giá chuyển vừa xảy ra | `L01-2-02` | reward, `L01-2-02` | — |
| trạng thái $S_t$, quan sát $O_t$ | cấu hình luật dùng; phần tác tử thấy | `L01-2-05` | state, observation, `L01-2-05` | — |
| lịch sử $H_t$ | dãy đến $O_t$ | `L01-2-06` | history, `L01-2-06` | `L01-4-02`, `L01-4-03` (chữ "lịch sử" đi kèm ký hiệu) |
| Học tăng cường | học từ phần thưởng của hành động tự chọn | `L01-2-07` | reinforcement learning, `L01-2-07` | — |
| lượt, $T$ | dãy từ bước 0 tới lúc kết thúc; $T$ là số nước của X | `L01-3-01` | episode, `L01-3-01` | `L01-3-02` (tiêu đề) |
| lợi tức $G_t$ | tổng phần thưởng sau bước $t$ | `L01-3-02` | return, tiêu đề `L01-3-02` | `L01-4-03` (chú giải "lợi tức") |
| giả thuyết phần thưởng | mục tiêu là làm lớn kỳ vọng tổng phần thưởng | `L01-3-05` | reward hypothesis, tiêu đề `L01-3-05` | — |
| thế cờ sau nước đi $\tilde s$ | ngay sau nước của X, đến phiên O | `L01-3-06` | afterstate, `L01-3-06` | `L01-5-01` (tiêu đề), `L01-5-04` (chú giải "cũ, thế cờ trước") |
| $\sigma$ | quy tắc chọn ô của O, cố định, X không biết | `L01-3-07` | — | `L01-4-04` … `L01-4-12` (cách ≤ 4 trang); `L01-5-01` ("Nhắc lại: (4.1), xác suất thắng sau một nước, cần $\sigma$ của O"); `L01-7-02` viết "luật và O" bằng chữ |
| chính sách $\pi$; $\pi_w$, $\pi_u$ | phân phối trên hành động theo lịch sử; "thắng ngay nếu được", "chọn đều" | `L01-4-01`, `L01-4-02` | policy, tiêu đề `L01-4-02` | `L01-4-05` ("$\pi_w$ (thắng ngay nếu được)") |
| hàm giá trị $v_\pi$ | lợi tức trung bình theo $\pi$ | `L01-4-03` | value function, tiêu đề `L01-4-03` | — |
| (4.1), (4.2) | phân tích một bước | `L01-4-06`, `L01-4-07` | — | `L01-4-09` (cách 3 trang), `L01-5-01` (dòng "Nhắc lại: (4.1) cần $\sigma$ của O"), `L01-7-02` (cột "Quy tắc chọn") |
| nước tham lam, $a^*$ | nước làm lớn nhất $\mathbb E[R_{t+1}+v(S_{t+1})]$ | `L01-4-09` | greedy move, `L01-4-09` | `L01-6-02` (nhắc "theo $V$") |
| mô hình; có mô hình, phi mô hình | dự báo phần thưởng và trạng thái kế tiếp | `L01-4-11` | model, model-based, model-free, `L01-4-11` | `L01-7-02`, `L01-7-03` (chữ "mô hình của O") |
| bảng $V$ | ước lượng (4.1) theo $\tilde s_a$ | `L01-5-01` | — | — |
| bước học $\alpha$ | tỉ lệ dời về mục tiêu | `L01-5-03` | step size, `L01-5-03` | `L01-5-04` (chú giải "bước học"); `L01-7-02` không dùng ký hiệu |
| sai phân thời gian, sai số TD $\delta$ | hiệu $V(\tilde s')-V(\tilde s)$ | `L01-5-04` | temporal difference, tiêu đề `L01-5-04`; TD error, `L01-5-04` | `L01-5-05` (chú thích "sai số TD") |
| thế cờ xuất phát $s_0$ | thế cờ mỗi ván bắt đầu | `L01-5-05` | — | — |
| đối xứng | tám phép quay, lật của bàn | `L01-5-11` | symmetry, `L01-5-11` | — |
| khai thác, thăm dò, nước thăm dò | đi nước tham lam; đi nước có $V$ dưới mức lớn nhất | `L01-6-02` | exploitation, exploration, `L01-6-02` | — |
| nước ε-tham lam, $\varepsilon$ | xác suất $1-\varepsilon$ tham lam, còn lại chọn đều | `L01-6-03` | ε-greedy, `L01-6-03` | — |
| $\mathcal A(s)$ | tập ô trống của thế cờ $s$ | `L01-6-03` | — | — |
| thế cờ đầu $\tilde s_{\text{đầu}}$ | thế cờ sau nước đi trước $p$ của Bài tập 01.9 | `L01-6-10` | — | `L01-6-11` |

**Công thức trung tâm theo mạch (NT31):** mạch 2: dãy tương tác $O_0,A_0,R_1,O_1,A_1,R_2$ (`L01-2-04`); mạch 3: lợi tức $G_t$ (`L01-3-02`) và $G_t=R_{t+1}+G_{t+1}$ (`L01-3-03`); mạch 4: $v_\pi(h)$ (`L01-4-03`), (4.1) (`L01-4-06`), (4.2) (`L01-4-07`); mạch 5: (5.1) (`L01-5-04`); mạch 6: xác suất của nước ε-tham lam (`L01-6-03`). Mỗi công thức có nhãn `\underbrace{…}_{(k)}` với dòng `.formula-legend` (≤ 4 nhãn, mỗi nhãn ≤ 6 âm tiết), một dòng thay số từ ví dụ chung và một dòng "Trực quan.". Số hiệu "(4.1)", "(4.2)", "(5.1)" đặt trong câu dẫn hoặc tiêu đề của trang công thức, không dùng `\tag` (NT26).

**Quy ước markup:** theo `scratchpad/brief-deck-markup.md`: `data-mach`, `data-buoc`, `data-bai-toan="1"`, `data-thuat-toan` (`hoc-gia-tri` cho Thuật toán 01.20, `epsilon-tham-lam` cho Thuật toán 01.23), `data-vai`; mã trang `L01-k-mm`, trang tiêu đề mạch `L01-k-00` với `id="mach-k"`, bìa `L01-1-01`; listing `pre.algo-listing > code.hljs.nohighlight[data-noescape][data-trim]`, `algo-listing-cols code-left`, thụt lề bằng TAB, cỡ 0.752em; chạy tay `table.trace.calc` với `tr.trace-step.fragment[data-fragment-index]`, ô đổi `td.trace-cell-changed` kèm chữ "đổi". Fragment chỉ thêm, không ẩn; mạch 1 và mạch 7 được hiện dần (NT-RL-15(c)). Không ghi "Bước 1", mã trang hay số phút trên mặt trang và ghi chú diễn giả. Không dùng `\text{}` có chữ tiếng Việt (NT26): ô bảng viết "thế cờ trước", "thế cờ đầu" bằng chữ.

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề | Chức năng | Đầu vào | Đầu ra | Đóng góp vào câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---|---|
| 1. Mở đầu | `mo-dau` (`data-bai-toan="1"` trên trang bài toán, ví dụ, ứng dụng) | bìa `L01-1-01` | khung NT11; bài toán, ví dụ $p$, cây trò chơi (cách làm thô) và giới hạn, ứng dụng, vấn đề trung tâm | xác suất, kỳ vọng, học có giám sát | xác suất thắng $\tfrac23,\tfrac13,\tfrac23,1$ khi O chọn đều; con số đổi khi O đổi cách chơi | đặt câu hỏi: không biết O thì chọn nước thế nào | 10 | 14 |
| 2. Tác tử, môi trường và tín hiệu học | `khai-niem` | `L01-2-00` | vòng tương tác, trạng thái và quan sát, lịch sử, tín hiệu học, bốn khác biệt | ván từ $p$ của mạch 1 | dãy $O_0=p, A_0=4, R_1=0, O_1=q, A_1=6, R_2=1$; tín hiệu đánh giá trễ | ván cờ thành dãy tương tác của X | 9 | 15 |
| 3. Phần thưởng và lợi tức | `khai-niem` | `L01-3-00` | phần thưởng trễ, lượt, lợi tức, hệ thức đệ quy, thế cờ sau nước đi, giả thuyết phần thưởng, bài toán Tic-tac-toe | dãy tương tác của mạch 2 | $G_0=1$ (ván thắng), $0$ (ván thua); $G_t=R_{t+1}+G_{t+1}$ | thắng thua thành một con số đo được | 9 | 14 |
| 4. Chính sách, hàm giá trị và mô hình | `khai-niem` | `L01-4-00` | chính sách, hàm giá trị, Mệnh đề 01.14, phân tích một bước (4.1), (4.2), nước tham lam, mô hình | lợi tức, thế cờ $q$ | $v_{\pi_u}(q)=\tfrac12$; bốn giá trị $\tfrac23,\tfrac13,\tfrac23,1$; $a^*=9$; mô hình sai cho ô 1 | chọn nước tốt cần giá trị; phân tích một bước cần mô hình của O | 13 | 25 |
| 5. Học giá trị thế cờ bằng sai phân thời gian | `chinh`, `data-thuat-toan="hoc-gia-tri"` | `L01-5-00` | bảng $V$ trên thế cờ sau nước đi, ý tưởng, cập nhật tay, (5.1), listing hai trang, chạy tay, cài đặt, trang hội tụ, câu hỏi, bài tập | bảng $V$ khởi tạo, hai ván | $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$ | trả lời: ước lượng giá trị từ ván đã chơi, không cần mô hình O | 12 | 24 |
| 6. Thăm dò bằng nước ε-tham lam | `cai-tien`, `data-thuat-toan="epsilon-tham-lam"` | `L01-6-00` | giới hạn nước luôn tham lam, khai thác và thăm dò, nước ε-tham lam, quy tắc bỏ qua, các dòng đổi, chạy tay, hội tụ, câu hỏi, bài tập, bài tập tổng hợp | bảng $V$ sau hai ván | $0{,}85$ và $0{,}05$; $V(\tilde s_9)=0{,}75$; bài tổng hợp $0{,}625$, $0{,}25$ | điều kiện để học tới nước tốt: mọi nước còn được thử | 12 | 20 |
| 7. Tổng kết | `tong-ket` | `L01-7-00` | sơ đồ neo kèm câu hỏi trung tâm, câu trả lời của bài (kết luận có điều kiện, bốn giả thiết), bảng phương pháp có cột "Giới hạn", câu hỏi tự kiểm tra, bài tập về nhà, tài liệu | mạch 1–6 | trả lời câu hỏi trung tâm có điều kiện | trả lời | 7 | 8 |
| **Cộng** | | | | | | | **72** | **120** |

Liên kết giữa các mạch (NT13):

- **1 → 2.** Cây trò chơi cho xác suất thắng khi O chọn đều; O đổi cách chơi thì các xác suất đổi. Mạch 2 viết ván cờ mà không cần biết O: X chọn, phần còn lại phản hồi.
- **2 → 3.** Trong dãy tương tác, $R_1=0$ ở cả ván thắng lẫn ván thua; nước đầu tiên chỉ được đánh giá qua phần thưởng về sau. Mạch 3 cộng các phần thưởng đó thành lợi tức.
- **3 → 4.** Lợi tức chỉ có sau ván; trước khi đi, X cần một con số cho thế cờ. Mạch 4 định nghĩa chính sách và giá trị.
- **4 → 5.** Phân tích một bước cần xác suất các nước của O; X không có. Mạch 5 thay kỳ vọng bằng thế cờ thật sự tới tiếp trong ván.
- **5 → 6.** Sau hai ván, $V(\tilde s_9)=0{,}5$ chưa dựa trên ván nào, trong khi X thắng chắc sau ô 9; nước luôn tham lam không thử ô 9. Mạch 6 thêm thăm dò.
- **6 → 7.** Với bốn giả thiết, bảng hội tụ tới xác suất thắng tối ưu; mạch 7 trả lời câu hỏi trung tâm bằng kết luận có điều kiện đó, rồi đặt ba cách chọn nước lên một bảng.

### Mạch 1. Mở đầu (`#/1`, `data-mach="mo-dau"`, 10 trang, 14 phút)

**Dòng dẫn:** không có (NT-RL-18, 2026-12-23): trang tiêu đề mạch chỉ có `h2` và `p.strand-keys`; ý cốt lõi ở ghi chú diễn giả.

**Câu chuyện.** Bài mở bằng một thế cờ cụ thể, $p$, nơi X còn bốn nước. Nếu O chọn đều, cây trò chơi cho xác suất thắng của từng nước, và nước 9 thắng chắc. Cách làm thô này cần cách chơi của O, và con số đổi khi O đổi cách chơi. Bốn hệ thống thật học từ con số đánh giá như vậy; từ đó câu hỏi trung tâm đặt ra ở trang cuối mạch.

**Thứ tự trên deck (đồng bộ G6, 2026-12-23):** `L01-1-01` → `L01-1-02` → `L01-1-03` → `L01-1-04` → `L01-1-05` → `L01-1-06` → `L01-1-07` → `L01-1-08` → `L01-1-09` → `L01-1-10`.

#### `L01-1-01` Bìa
- **Dữ liệu:** `data-buoc="bia"`.
- **Mặt trang:**
  - `h3` "Học tăng cường · Bài 01"; `h1` "Giới thiệu Học tăng cường"
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không tính (trang tiêu đề mạch hoặc bìa).
- **Ghi chú diễn giả (ý chính):** Bài dùng trò chơi Tic-tac-toe để đặt các khái niệm đầu tiên của Học tăng cường. Không ai chỉ cho người chơi nước đúng; người chơi chỉ biết thắng hay thua khi ván kết thúc. **Nguồn:** ghi chú bài giảng Bài 01, phần mở chương.
- **Mục tiêu học tập:** khung.
- **Sửa 2026-12-26 (NT-RL-8, NT-RL-18, nhật ký hàng 88):** bỏ `p.thesis` khỏi mặt trang; ghi chú diễn giả giữ ý của câu cũ, viết thành câu thường.

#### `L01-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`.
- **Mặt trang:**
  - "**Nhắc lại:** kỳ vọng, kỳ vọng toàn phần:"
  - hiển thị: $$\begin{gathered}\mathbb E[W]=\sum_w w\,\Pr(W=w),\\ \mathbb E[W]=\sum_z \Pr(Z=z)\,\mathbb E[W\mid Z=z]\end{gathered}$$
  - "Học có giám sát dùng cặp (đầu vào, nhãn) độc lập."
  - "**Ký hiệu:** X 4, O 9: đánh ô 4, ô 9."
  - hình: `ban-co-so-o.svg`
- **Số đếm (deck_lint):** n = 30 (30 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Kỳ vọng toàn phần cho giá trị của một nước: trung bình theo các nước trả lời của O. Học có giám sát được nhắc để so với Học tăng cường: ở đó mỗi đầu vào có nhãn đúng, còn trong Tic-tac-toe không ai cho nước đúng. **Nguồn:** ghi chú bài giảng Bài 01, mục Kiến thức tiên quyết và Bảng ký hiệu.
- **Mục tiêu học tập:** khung.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Kỳ vọng viết bằng $W$; biến điều kiện là $Z$, như Mệnh đề 01.16 của ghi chú ("với $Z=S_{t+1}$"). Ghi chú diễn giả 1-02 và 1-07 nói rõ vai của $W$ và $Z$. Thay cho đề xuất "giữ $Z$, $Y$" của báo cáo độ chính xác.

#### `L01-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - "Mô tả bài toán học từ phần thưởng, không từ nhãn." (li) (fragment)
  - "Tính lợi tức bằng hệ thức đệ quy." (li) (fragment)
  - "Phân biệt chính sách, hàm giá trị và mô hình." (li) (fragment)
  - "Cập nhật giá trị thế cờ bằng sai phân thời gian." (li) (fragment)
  - "Giải thích vai trò của thăm dò khi chọn nước." (li) (fragment)
- **Số đếm (deck_lint):** n = 57 (57 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.
- **Ghi chú diễn giả (ý chính):** Năm năng lực đi theo thứ tự các phần của bài, mỗi dòng một năng lực: mô tả bài toán, gồm cả chỗ khác nhau giữa phần thưởng và nhãn; tính lợi tức; tách ba thành phần của tác tử là chính sách, giá trị và mô hình; cập nhật giá trị; giải thích vai trò của thăm dò. **Nguồn:** ghi chú bài giảng Bài 01, mục Mục tiêu học tập.

#### `L01-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`.
- **Mặt trang:**
  - hình: `so-do-neo-0.svg`
  - "Mở đầu" (li)
  - "Tác tử, môi trường và tín hiệu học" (li)
  - "Phần thưởng và lợi tức" (li)
  - "Chính sách, hàm giá trị và mô hình" (li)
  - "Học giá trị thế cờ bằng sai phân thời gian" (li)
  - "Thăm dò bằng nước ε‑tham lam" (li)
  - "Tổng kết" (li)
- **Số đếm (deck_lint):** n = 41 (41 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60, trang có hình.
- **Ghi chú diễn giả (ý chính):** Sơ đồ có sáu khối đánh số theo danh sách. Khối 1 là bài toán, ba khối giữa là các khái niệm, khối 5 là thuật toán chính, khối 6 là cải tiến; nhãn quanh khối ghi đúng các vai đó. **Nguồn:** ghi chú bài giảng Bài 01, mục lục.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 2: nhãn trên mũi tên 4→5 "không biết O" và 5→6 "bỏ sót nước tốt" (≤ 5 âm tiết, cỡ chữ ≥ 16 px); bỏ nhãn nhóm "bài toán" trùng tên khối 1. Không ghi nhãn 2→3: mũi tên dài 32 đơn vị, không có chỗ. Giữ tên mạch "Mở đầu" · chấm deck vòng 3: nhãn SVG "bỏ sót nước tốt" → "có thể bỏ sót" (cũng là mục nhẹ của ra-2). Không thêm "hết ván mới biết" lên mũi tên 2→3: mũi tên quá ngắn · chấm deck vòng 4: SVG: nhãn 5→6 "có thể sót nước tốt" (5 âm tiết; cụm 6 âm tiết bị lint SVGLABEL5); khối 1 "Mở đầu: bài toán". Nhãn "hết ván mới biết" trên mũi tên 2→3: không làm, mũi tên quá ngắn

#### `L01-1-05` Bài toán: chọn nước trong Tic-tac-toe
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - hình: `van-toi-p.svg`
  - "**Đầu vào:** luật, ván đã chơi; O cố định, X không biết."
  - "**Đầu ra:** cách chọn nước có xác suất thắng cao nhất."
  - "Ở $p$, X so bốn nước."
- **Số đếm (deck_lint):** n = 29 (28 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Đây là bài toán điều khiển: X cần chọn nước, không chỉ đánh giá một cách chơi cho trước. X biết luật của bàn ba nhân ba, ba quân thẳng hàng thì thắng, nên biết các nước hợp lệ và biết khi nào ván kết thúc. **Nguồn:** ghi chú bài giảng Bài 01, §1; Bài giảng gốc (2025–2026), trang 28–29.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: Hình mới `van-toi-p.svg`: bàn trống → "O đi trước …" → thế cờ p (khung đậm) → "X chọn …" → bàn mờ "?" với nhãn "hết ván mới biết". Không vẽ dãy nước cụ thể vì ghi chú không có (NT3); "O đi trước" lấy từ ghi chú dòng 104. · chấm deck vòng 3: Đầu vào rút gọn; thêm dòng chuyển "Ở $p$, X so bốn nước." · chấm deck vòng 4: "ván tự chơi" → "ván đã chơi"

#### `L01-1-06` Ví dụ: thế cờ $p$ và bốn nước
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - hình: `tictactoe-four-moves.svg`
  - "Sau X 9, O hết đe dọa, X dọa ô 1, 6, O chặn được một."
  - "Ba nước kia tùy nước của O: cần trung bình theo O."
- **Số đếm (deck_lint):** n = 28 (28 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Ở $p$, X còn bốn ô trống: 1, 4, 6, 9. Sau X 1, O thắng được ở ô 9 bằng hàng 7–8–9. **Nguồn:** ghi chú bài giảng Bài 01, §1.1, Ví dụ 01.1.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Thêm nhãn "X chưa thắng ngay" bên trái bàn $p$ (đặt tách khỏi "thế cờ p" để lint không gộp thành một nhãn dài). · chấm deck vòng 1: không · chấm deck vòng 2: bỏ dòng "Thế cờ $p$: đến phiên X, còn ô 1, 4, 6, 9." (hình đã có), thêm "Ba nước kia: X thắng hay không tùy nước của O." · chấm deck vòng 3: "Ba nước kia tùy nước của O: cần trung bình theo O." (lý do cần cây ở 1-07)

#### `L01-1-07` Ví dụ: cây trò chơi cho mỗi nước một con số
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - hình: `cay-tro-choi-p-slide.svg`
  - "**Giả thiết:** O chọn đều; X thắng ngay nếu được."
  - "$W=1$ khi X thắng, 0 khi không: $\mathbb E[W]$ là xác suất thắng."
  - "Sau X 1, $Z$ là nước của O:" (fragment)
  - hiển thị: $$\mathbb E[W]=\textstyle\sum_z\underbrace{\Pr(Z=z)}_{1/3}\,\underbrace{\tB{\mathbb E[W\mid Z=z]}}_{\tB{1,\ 1,\ 0}}=\underbrace{\tfrac13\cdot\tB{1}}_{\mathrm O\,4}+\underbrace{\tfrac13\cdot\tB{1}}_{\mathrm O\,6}+\underbrace{\tfrac13\cdot\tB{0}}_{\mathrm O\,9}=\tfrac23$$ (fragment)
- **Số đếm (deck_lint):** n = 30 (27 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Lập luận đường dọa chỉ dùng được cho thế cờ này; để so bốn nước bằng con số, cần biết O trả lời mỗi nước thế nào. Cây liệt kê mọi nước trả lời của O sau mỗi nước của X. **Nguồn:** ghi chú bài giảng Bài 01, §1.2; Bài giảng gốc (2025–2026), trang 6–7, 28.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Thêm "$W=1$ khi X thắng, 0 khi không" và vế trái $\mathbb E[W]$ (công thức tách hai dòng cho vừa 390 px). Ba số cuối gộp thành một ký hiệu nội dòng. Bỏ tiêu đề cột trong hình: hình không có cột. · xử lý báo cáo storyboard vòng 3: Kỳ vọng viết bằng $W$; biến điều kiện là $Z$, như Mệnh đề 01.16 của ghi chú ("với $Z=S_{t+1}$"). Ghi chú diễn giả 1-02 và 1-07 nói rõ vai của $W$ và $Z$. Thay cho đề xuất "giữ $Z$, $Y$" của báo cáo độ chính xác. · xử lý báo cáo storyboard vòng 3: Lá X 4 → O 6 ghi "X hết đường thắng", đúng chữ ghi chú dòng 130. Sửa cả ba hình cho đồng bộ. · chấm deck vòng 1: Thêm dòng "Giả thiết: O chọn đều; X thắng ngay nếu được" (đặt trên lưới hình). Thêm "$W=1$ khi X thắng, 0 khi không: $\mathbb E[W]$ là xác suất thắng"; dòng dẫn "Sau X 1, theo nước của O:". · chấm deck vòng 1: không · chấm deck vòng 2: "Sau X 1, $Z$ là nước của O:"; công thức kỳ vọng toàn phần $\mathbb E[W]=\sum_z\Pr(Z=z)\,\mathbb E[W\mid Z=z]$ với ngoặc "1/3" và "1, 1, 0", nối liền dòng số $=\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0=\tfrac23$; · chấm deck vòng 3: $\mathbb E[W\mid Z=z]$ và ba số 1, 1, 0 tô $\tB{}$ như 4-05 · chấm deck vòng 4: nhãn ngoặc "1, 1, 0" tô $\tB{}$; thêm ngoặc O 4, O 6, O 9 dưới ba số hạng; ba số 1, 1, 0 ở lá cây X 1 tô xanh đậm. Nền X 9: không đổi

#### `L01-1-08` Cây trò chơi cần biết cách chơi của O
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Mặt trang:**
  - "**Câu hỏi:** đổi cách chơi của O, bốn số bằng mấy?"
  - "**Lời giải:**" (fragment)
  - bảng hiện dần (fragment)
  | O chơi | X 1 | X 4 | X 6 | X 9 |
  |---|---|---|---|---|
  | chọn đều | 2/3 | 1/3 | 2/3 | **1** |
  | thắng ngay | 0 | 0 | 0 | **1** |
  | ô nhỏ nhất | **1** | **1** | **1** | **1** |
  - "**Kết luận:** con số đổi theo O: X lấy trung bình các ván." (fragment)
- **Số đếm (deck_lint):** n = 39 (26 âm tiết + 0 công thức nội dòng + 13 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Bốn con số của trang trước chỉ đúng khi O chọn đều. Khi O thắng ngay mỗi lần được, sau X 1, X 4, X 6 thì O đánh ô 9 và thắng, nên ba số thành 0; sau X 9, O hết đe dọa, số 1 giữ nguyên. **Nguồn:** ghi chú bài giảng Bài 01, §1.2, Nhận xét 01.1.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: "Kết luận: con số là trung bình kết quả theo O, ước lượng được từ ván." Câu hỏi rút gọn để giữ trần. Không thêm "O giỏi nhất / X 1 ngang X 4": "giỏi nhất" không có trong ghi chú (NT3), và trang ở trần 40. · chấm deck vòng 2: thêm hàng "ô nhỏ nhất: 1, 1, 1, 1", hiện riêng một lượt bấm. Đã tính lại từng nước: O đánh ô trống nhỏ nhất thì không chặn đường thắng nào, khớp cột "theo $\hat\sigma$" ở 4-10. · chấm deck vòng 3: câu hỏi "đổi cách chơi của O, bốn số bằng mấy?"; in đậm bốn số 1 của hàng "ô nhỏ nhất" · chấm deck vòng 3: kết luận "con số đổi theo O, nên X ước lượng từ ván." Không chọn cách A: bỏ dòng học có giám sát ở 1-02 thì "(supervised learning)" mất chỗ dẫn · chấm deck vòng 3: "không chặn hết đường thắng" · chấm deck vòng 4: "Kết luận: con số đổi theo O: X lấy trung bình các ván." Dòng tiên quyết ở 1-02: không đổi (phương án phụ)

#### `L01-1-09` Ứng dụng: học từ đánh giá đến sau hành động
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`.
- **Mặt trang:**
  | Hệ thống | Bài toán | Đánh giá | Nguồn |
  |---|---|---|---|
  | TD-Gammon | backgammon | thắng, thua | Tesauro 1995 |
  | DQN | trò Atari | điểm, trễ | Mnih và cs. 2015 |
  | AlphaGo | cờ vây | thắng, thua | Silver và cs. 2016 |
  | InstructGPT | hội thoại | điểm chấm cả câu trả lời | Ouyang và cs. 2022 |
- **Số đếm (deck_lint):** n = 40 (0 âm tiết + 0 công thức nội dòng + 40 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** TD-Gammon học xác suất thắng của mỗi thế cờ backgammon qua các ván tự chơi. DQN học các trò Atari từ ảnh màn hình, với tín hiệu là điểm của trò chơi. **Nguồn:** Tesauro (1995); Mnih và cộng sự (2015); Silver và cộng sự (2016); Ouyang và cộng sự (2022); Sutton và Barto (2018), §16.1, §16.5, §16.6; ghi chú bài giảng Bài 01, §1.3.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 4: ô DQN "điểm, trễ"; "49 trò Atari" thành "trò Atari" để giữ 40/40. Dải hình: không làm, vì thêm hình thì trần thành 30 mà bảng đã 40 (quyết định: giữ trong trần)

#### `L01-1-10` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`.
- **Mặt trang:**
  - "**Câu hỏi:** không biết O, thắng thua chỉ biết khi hết ván, X học chọn nước tốt thế nào?"
  - "Cây trò chơi cần cách chơi của O; X chỉ có các ván." (fragment)
- **Số đếm (deck_lint):** n = 32 (32 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Câu trả lời đi qua năm phần. Ván cờ được viết thành dãy tương tác giữa X và môi trường. **Nguồn:** ghi chú bài giảng Bài 01, phần mở chương và Tóm tắt chương.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "không biết O, thắng thua chỉ biết khi hết ván, …" · chấm deck vòng 1: không · chấm deck vòng 3: thêm hai dòng hiện dần nêu lý do của câu hỏi: "Cây trò chơi cần cách chơi của O; X chỉ có các ván." và "Kết quả chỉ đến khi hết ván." · chấm deck vòng 4: bỏ dòng lặp "Kết quả chỉ đến khi hết ván."; giữ dòng nối

### Mạch 2. Tác tử, môi trường và tín hiệu học (`#/2`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 9 trang, 15 phút)

**Dòng dẫn:** không có (NT-RL-18, 2026-12-23): trang tiêu đề mạch chỉ có `h2` và `p.strand-keys`; ý cốt lõi ở ghi chú diễn giả.

**Câu chuyện.** Mạch 1 để lại một ván cụ thể: X 4, O 1, X 6. Mạch 2 viết ván đó thành dãy tương tác giữa tác tử X và môi trường gồm bàn cờ và O, nên nước của O là phần phản hồi chứ không phải một bước của X; Robot dọn dãy bốn ô cho thấy quan sát có thể ít hơn trạng thái, và lịch sử phân biệt được các ô mà quan sát không phân biệt. Cuối mạch, phần thưởng 0 của cả nước thắng lẫn nước thua cho thấy tín hiệu của Học tăng cường khác nhãn của học có giám sát ở bốn điểm. Ván thua X 1, O 9 kiểm lại cả dãy tương tác lẫn việc phần thưởng không chỉ ra nước đúng, ở trang câu hỏi cuối mạch.

**Chu trình khái niệm (TB27):** hiện tượng và vấn đề `L01-2-01` → mô hình hóa `L01-2-02` → ví dụ tính tay `L01-2-03` (NT23) → vấn đề (robot), định nghĩa trạng thái và quan sát `L01-2-05`, lịch sử `L01-2-06` → tính chất (so sánh) `L01-2-07`, `L01-2-08` → kiểm tra bằng ván thua `L01-2-04` ở cuối mạch (deck, chấm deck vòng 3, quyết định của điều phối viên; `data-slide-id` giữ nguyên).

**Thứ tự trên deck (đồng bộ G6, 2026-12-23):** `L01-2-00` → `L01-2-01` → `L01-2-02` → `L01-2-03` → `L01-2-05` → `L01-2-06` → `L01-2-07` → `L01-2-08` → `L01-2-04`.

#### `L01-2-00` Tác tử, môi trường và tín hiệu học
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-2"`, `class="strand-title"`.
- **Mặt trang:**
  - "tác tử · môi trường · trạng thái và quan sát · lịch sử · ba dạng tín hiệu học" (`p.strand-keys`)
- **Số đếm:** không tính (trang tiêu đề mạch hoặc bìa).
- **Ghi chú diễn giả (ý chính):** Cây trò chơi cần biết O chọn nước ra sao. Vòng tương tác viết ván cờ mà không cần điều đó: X là tác tử, còn bàn cờ cùng O là môi trường, và một ván thành dãy quan sát, hành động, phần thưởng. **Nguồn:** ghi chú bài giảng Bài 01, §2.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** NT-RL-18: bỏ dòng dẫn `p.strand-lead`; dòng từ khóa là kiến thức nắm được sau mạch; ý cốt lõi chuyển vào ghi chú diễn giả · xử lý báo cáo storyboard vòng 3: Dòng dẫn bị bỏ; từ khóa có "lịch sử" (xem mục NT-RL-18).

#### `L01-2-01` Một ván từ thế cờ $p$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Cây trò chơi cần biết O, ghi một ván đã chơi thì không cần."
  - hình: `mot-van-tu-p.svg`
  - "X chọn ô, bàn cờ và O trả lại thế cờ mới."
- **Số đếm (deck_lint):** n = 26 (26 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Đây là ván thắng dùng nhiều lần trong bài. Từ $p$, X đánh ô 4, O trả lời ô 1, cho thế cờ $q$. **Nguồn:** ghi chú bài giảng Bài 01, §2, đoạn mở.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: 2-01: "…thì không cần." 2-06 đã vẽ hai hàng. · chấm deck vòng 1: không

#### `L01-2-02` Vòng tương tác
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - hình: `agent-environment-slide.svg`
  - "$A_t$: hành động (action)"
  - "$O_{t+1}$: quan sát (observation)"
  - "$R_{t+1}$: phần thưởng (reward)"
  - "**Định nghĩa.** Tác tử (agent): bên chọn $A_t$ từ $O_t$."
  - "Môi trường (environment): mọi thứ ngoài tác tử."
- **Số đếm (deck_lint):** n = 30 (25 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Tác tử là bộ phận ra quyết định; môi trường là mọi thứ nằm ngoài tác tử. Chỉ số $t$ đếm các bước. **Nguồn:** ghi chú bài giảng Bài 01, §2.1, Định nghĩa 01.2; Bài giảng gốc (2025–2026), trang 4.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Ngoặc "phản hồi" dưới hai mũi tên trả về. · chấm deck vòng 2: hình đặt trong lưới, bên phải ba nhãn HTML theo thứ tự mũi tên: "$A_t$: hành động (action)", "$O_{t+1}$: quan sát", "$R_{t+1}$: phần thưởng (reward)"; · chấm deck vòng 3: "(observation)" chuyển lên 2-02. Ký hiệu trên mũi tên SVG: không làm (NT25). Định nghĩa tác tử giữ, vì trang ở 30/30

#### `L01-2-03` Ví dụ: dãy tương tác của ván X 4, O 1, X 6
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "X thắng cho phần thưởng 1, còn lại 0."
  | Nước X | $t=0$ | $t=1$ |
  |---|---|---|
  | thấy $O_t$ | $p$ | $q$, đã gồm O 1 |
  | chọn $A_t$ | 4 | 6 |
  | thưởng $R_{t+1}$ | 0 | 1 |
  - "Đọc từng cột, trên xuống: $O_0,A_0,R_1,O_1,A_1,R_2$."
  - "X 6 thắng, ván dừng: không có $O_2$."
- **Số đếm (deck_lint):** n = 31 (21 âm tiết + 2 công thức nội dòng + 8 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Dãy bắt đầu ở $p$. X đánh ô 4; chuyển này chưa kết thúc ván nên phần thưởng bằng 0, và quan sát kế tiếp là $q$, đã gồm nước người chơi O đánh ô 1. **Nguồn:** ghi chú bài giảng Bài 01, §2.1.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 2: dãy tương tác thành bảng thời gian HTML, cột $t=0$, $t=1$, hàng "thấy $O_t$", "chọn $A_t$", "đánh giá $R_{t+1}$", giá trị $p$, 4, 0 / "$q$, đã gồm O 1", 6, 1; dòng "Đọc từng cột, trên xuống: $O_0,A_0,R_1,O_1,A_1,R_2$."; · chấm deck vòng 3: "đánh giá" → "thưởng $R_{t+1}$"; đầu hàng "Nước X"; bỏ dòng "Trực quan. $t$ đếm nước của X"

#### `L01-2-05` Trạng thái và quan sát
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - hình: `robot-four-cells-slide.svg`
  - "**Định nghĩa.** Trạng thái (state) $S_t$: cùng $A_t$ cho phân phối thưởng và trạng thái kế."
  - "Quan sát $O_t$: phần tác tử thấy."
  - "Tic-tac-toe: đối thủ chọn theo bàn, $O_t=S_t$."
- **Số đếm (deck_lint):** n = 30 (26 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Robot dọn dãy bốn ô có rác ở ô 4 và chỉ có cảm biến báo sạch hay bẩn ở ô đang đứng. Ở ô 1, 2, 3 nó nhận cùng một quan sát, trong khi số bước tới rác là 3, 2, 1. **Nguồn:** ghi chú bài giảng Bài 01, §2.2, Ví dụ 01.2, Định nghĩa 01.3.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Định nghĩa: "cùng $A_t$ quyết định phân phối của phản hồi" (theo Định nghĩa 01.3: "xác định được phân phối"). Hình robot: ba mũi tên "phải" ngắn; ngoặc "cùng quan sát" trên, "khác trạng thái" dưới. · chấm deck vòng 1: "Ở Tic-tac-toe, O chỉ dựa vào bàn: $O_t=S_t$". Định nghĩa "quyết định phân phối phản hồi" (bản 3). Hình đã có "cùng quan sát / khác trạng thái" (bản 3). Không ghi $S_t$, $O_t$ trong hình: ký hiệu toán trong SVG trái NT25 / QĐ 5. · chấm deck vòng 2: theo Định nghĩa 01.3 của ghi chú: "Trạng thái (state) $S_t$: cùng $A_t$ cho phân phối thưởng và trạng thái kế." Đi "phải" từ "còn 3 bước" tới "còn 2 bước", từ "còn 2 bước" tới "còn 1 bước", nên hai trạng thái khác nhau. · chấm deck vòng 3: "Tic-tac-toe: đối thủ chọn theo bàn, $O_t=S_t$." (hết chữ O hai nghĩa); bỏ "(observation)"

#### `L01-2-06` Lịch sử
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - hình: `lich-su-robot.svg`
  - "**Định nghĩa.** Lịch sử (history) $H_t$: mọi dữ liệu tác tử có khi chọn $A_t$."
  - "Lịch sử cho biết còn 3 hay 1 lần phải."
  - hiển thị: $$H_t=(O_0,A_0,R_1,\dots,A_{t-1},R_t,O_t)$$
  - "Ván thắng: $H_1=(p,4,0,q)$."
- **Số đếm (deck_lint):** n = 28 (25 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Lịch sử dừng ở $O_t$ vì đó là phần dãy tác tử đã có khi chọn hành động ở bước $t$. Robot đi sang phải từ ô 1: ở ô 3, lịch sử có hai nước sang phải; ở ô 1 chưa có nước nào. **Nguồn:** ghi chú bài giảng Bài 01, §2.2, Định nghĩa 01.3, Nhận xét 01.4.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: 2-01: "…thì không cần." 2-06 đã vẽ hai hàng. · chấm deck vòng 1: Hình đặt trước, bên trái. Định nghĩa đặt cạnh: "…đến bước $t$, phân biệt hai robot". Công thức đưa xuống dưới, đủ rộng ở 390 px. Không thêm dòng "Kết luận": trần 30 của trang có hình. Nhãn "khác lịch sử" đã có trong hình. · chấm deck vòng 2: định nghĩa không kèm ví dụ: "Lịch sử (history) $H_t$: mọi dữ liệu tác tử có khi chọn $A_t$."; thêm "Cùng quan sát, khác lịch sử: hai robot tách được." (hết lỗi dấu phẩy đầu dòng). · chấm deck vòng 3: "Lịch sử cho biết còn 3 hay 1 lần phải." Nhãn SVG không thêm, vì nhãn trùng ý dòng này

#### `L01-2-07` Ba dạng tín hiệu học: phần thưởng không chỉ ra nước đúng
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - hình: `learning-signals-slide.svg`
  - "Trong $H_1$ của ván thắng, $R_1=0$; X 1 thua cũng nhận 0."
  - "**Định nghĩa.** Học tăng cường (reinforcement learning) học từ phần thưởng của hành động tác tử tự chọn."
- **Số đếm (deck_lint):** n = 30 (28 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Học có giám sát học từ cặp đầu vào và nhãn đúng: ở $p$, nhãn sẽ ghi ô 9. Học không giám sát tìm cấu trúc trong dữ liệu không nhãn. **Nguồn:** ghi chú bài giảng Bài 01, §2.3, Định nghĩa 01.5; Bài giảng gốc (2025–2026), trang 19.
- **Mục tiêu học tập:** 1 (mục tiêu 2 của ghi chú).
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: tiêu đề: "Ba dạng tín hiệu học: phần thưởng không chỉ nước đúng". Giữ ô "không giám sát": Định nghĩa 01.5 có ba dạng, và từ khóa mạch có "ba dạng tín hiệu học". · chấm deck vòng 2: câu nối đầu trang "Trong $H_1$ của ván thắng, $R_1=0$; X 1 thua cũng nhận 0."; tiêu đề "…không chỉ ra nước đúng"; nhãn hình "không chỉ ra ô 9";

#### `L01-2-08` So sánh: học có giám sát và Học tăng cường
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  | Điểm | Học có giám sát (supervised learning) | Ván từ $p$ | Dẫn tới |
  |---|---|---|---|
  | Tín hiệu | nhãn đúng | số 0, 1 | giả thuyết phần thưởng |
  | Thời điểm | ngay | trễ, đến sau X 6 | lợi tức |
  | Thứ tự dữ liệu | mẫu độc lập | có X 4 mới có $q$ | sai phân thời gian theo $q$ |
  | Ai sinh dữ liệu | cho trước | X 1 thì không gặp $q$ | thăm dò |
- **Số đếm (deck_lint):** n = 57 (0 âm tiết + 0 công thức nội dòng + 57 chữ trong bảng + 0 nhãn dài); trần 60.
- **Ghi chú diễn giả (ý chính):** Bốn khác biệt cùng thấy trên các ván từ $p$. X không nhận nước đúng, chỉ nhận số. **Nguồn:** ghi chú bài giảng Bài 01, §2.3, Nhận xét 01.6; Bài giảng gốc (2025–2026), trang 21.
- **Mục tiêu học tập:** 1 (mục tiêu 2 của ghi chú).
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: Thêm cột "Dẫn tới": phần thưởng · lợi tức · sai phân thời gian · thăm dò (58/60). Ghi chú diễn giả nói lý do từng mục. Tiêu đề cột giữ "Ván từ $p$" vì trần. · chấm deck vòng 2: "Tín hiệu → giả thuyết phần thưởng" (hết lặp vòng, khớp 3-05); "Thứ tự dữ liệu → sai phân thời gian theo $q$" (lý do một dòng: giá trị trước được sửa theo thế cờ đến sau; ô bảng ≤ 6 chữ);

#### `L01-2-04` Dãy tương tác của ván thua
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** từ $p$: X 1, người chơi O 9 thắng."
  - "(a) viết dãy tương tác; (b) dãy có chỉ ra nước đúng?"
  - "**Lời giải:**" (fragment)
  - hiển thị: $$O_0=p,\quad A_0=1,\quad R_1=0$$ (fragment)
  - "(a) O 9 thuộc phản hồi, hết ván." (fragment)
  - "(b) Không: X 4 cũng nhận $R_1=0$." (fragment)
- **Số đếm (deck_lint):** n = 40 (38 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Cách đọc sai thường gặp là coi nước của người chơi O là hành động $A_1$; khi đó X điều khiển cả nước của đối thủ. Theo định nghĩa, chỉ X chọn hành động. **Nguồn:** ghi chú bài giảng Bài 01, §2.1, câu hỏi tự kiểm tra 1.
- **Mục tiêu học tập:** 1.
- **Lý do đổi so với bản sửa 3:** thứ tự: dời về cuối mạch 2, sau `L01-2-08`, để câu hỏi kiểm cả dãy tương tác lẫn việc phần thưởng không chỉ ra nước đúng · xử lý báo cáo storyboard vòng 3: Đề "…, rồi người chơi O đánh ô 9 và thắng…"; lời giải thêm "ván dừng". · chấm deck vòng 1: lời giải "ván dừng, không có $O_1$". Không dời trang về cuối mạch: đề xuất đổi thứ tự trang là cấu trúc, chờ tác giả (CLAUDE.md). · chấm deck vòng 3: dời ra cuối mạch, sau 2-08 (quyết định của điều phối viên). Thêm ý (b) "dãy có chỉ ra nước đúng?", lời giải "(b) Không: X 4 cũng nhận $R_1=0$."; "(a) O 9 thuộc phản hồi, hết ván."; ghi chú diễn giả nêu ý (b)

### Mạch 3. Phần thưởng và lợi tức (`#/3`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 9 trang, 14 phút)

**Dòng dẫn:** không có (NT-RL-18, 2026-12-23): trang tiêu đề mạch chỉ có `h2` và `p.strand-keys`; ý cốt lõi ở ghi chú diễn giả.

**Câu chuyện.** Trong cả ván thắng lẫn ván thua từ $p$, phần thưởng của nước đầu tiên bằng 0; mỗi ván là một lượt. Lợi tức cộng mọi phần thưởng đến sau một nước, nên phân biệt được hai ván. Hệ thức $G_t=R_{t+1}+G_{t+1}$ cho phép tính lợi tức ngược từ cuối lượt, và bảng tính ngược cho lợi tức đầu ván là 1 và 0. Thế cờ sau nước đi tách phần X chọn chắc chắn khỏi phần O đáp ngẫu nhiên; vì O đáp ngẫu nhiên, $G_0$ là 0 hay 1, và giả thuyết phần thưởng biến kỳ vọng của lợi tức thành xác suất thắng, đúng con số của cây ở mạch 1. Tiếp theo là phát biểu đầy đủ của bài toán Tic-tac-toe: quy tắc $\sigma$ của O, luật một bước và mục tiêu của X. Câu hỏi cuối mạch kiểm cả hệ thức đệ quy lẫn nhánh "X thắng" của luật một bước.

**Chu trình khái niệm:** hiện tượng và lượt `L01-3-01` → mô hình hóa `L01-3-02` → tính chất `L01-3-03` → ví dụ tính tay `L01-3-04` (NT23) → thế cờ sau nước đi `L01-3-06` → giả thuyết mô hình hóa có ví dụ `L01-3-05` (deck đổi chỗ hai trang, chấm deck vòng 3; `data-slide-id` giữ nguyên) → phát biểu bài toán `L01-3-07` (luật một bước vẽ trên các nhánh của ví dụ chung, thay cho bước vận dụng) → kiểm tra `L01-3-08` ở cuối mạch (quyết định 5 của bản sửa 3).

**Thứ tự trên deck (đồng bộ G6, 2026-12-23):** `L01-3-00` → `L01-3-01` → `L01-3-02` → `L01-3-03` → `L01-3-04` → `L01-3-06` → `L01-3-05` → `L01-3-07` → `L01-3-08`.

#### `L01-3-00` Phần thưởng và lợi tức
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-3"`, `class="strand-title"`.
- **Mặt trang:**
  - "phần thưởng trễ · lợi tức · hệ thức đệ quy · thế cờ sau nước đi · giả thuyết phần thưởng" (`p.strand-keys`)
- **Số đếm:** không tính (trang tiêu đề mạch hoặc bìa).
- **Ghi chú diễn giả (ý chính):** Phần thưởng có thể đến muộn: trong ván thắng, số 1 chỉ đến sau nước thứ hai của X. Lợi tức là tổng các phần thưởng đến sau một bước, và có một hệ thức tính nó ngược từ cuối lượt. **Nguồn:** ghi chú bài giảng Bài 01, §3.
- **Mục tiêu học tập:** 2.
- **Lý do đổi so với bản sửa 3:** NT-RL-18: bỏ dòng dẫn `p.strand-lead`; dòng từ khóa là kiến thức nắm được sau mạch; ý cốt lõi chuyển vào ghi chú diễn giả · xử lý báo cáo storyboard vòng 3: Thêm "thế cờ sau nước đi" vào từ khóa. Dòng dẫn bỏ theo NT-RL-18.

#### `L01-3-01` Phần thưởng trễ: hai ván từ $p$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - hình: `delayed-reward-slide.svg`
  - "Mỗi ván là một lượt (episode), dừng sau $T$ nước của X."
  - "Ở cả hai ván, $R_1=0$."
  - "Nước đầu chỉ phân biệt được qua phần thưởng về sau."
- **Số đếm (deck_lint):** n = 28 (26 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Phần thưởng của X là 1 ở chuyển X thắng và 0 ở mọi chuyển khác. Ở ván thua, X đánh ô 1, O đánh ô 9 và thắng bằng hàng 7–8–9; lượt kết thúc sau một bước, $T=1$. **Nguồn:** ghi chú bài giảng Bài 01, §3.1, Ví dụ 01.3, Định nghĩa 01.7; Bài giảng gốc (2025–2026), trang 23.
- **Mục tiêu học tập:** 2.

#### `L01-3-02` Lợi tức (return)
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "**Trực quan.** Tổng thưởng tới hết ván, sớm hay muộn như nhau."
  - "**Định nghĩa.** Lợi tức từ bước $t$ của lượt kết thúc tại $T$:"
  - hiển thị: $$G_t=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB{R_{t+2}+\dots+R_T}}_{(2)}$$
  - "(1) thưởng kế tiếp · (2) về sau"
  - "$R_1=0$: ván thắng ($T=2$), ván thua ($T=1$):"
  - hiển thị: $$G_0=\tA{0}+\tB{1}=1,\qquad G_0=\tA{0}+\tB{0}=0$$
- **Số đếm (deck_lint):** n = 39 (34 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Lợi tức từ bước $t$ cộng mọi phần thưởng sau bước đó, mỗi số với trọng số một, nên thưởng đến sớm hay muộn đều tính như nhau. Ở ván thắng, phần thưởng đầu bằng 0 nhưng lợi tức đầu bằng 1; ở ván thua, lợi tức đầu bằng 0. **Nguồn:** ghi chú bài giảng Bài 01, §3.1, Định nghĩa 01.8, công thức (3.1).
- **Mục tiêu học tập:** 2.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: "Trực quan. Mọi thưởng tới hết ván đều tính như nhau." đặt trước định nghĩa. Khối (2) tô `\tB`, số 1 trong $G_0=0+1$ cũng tô `\tB`. Dòng ví dụ: "Cùng $R_1=0$: ván thắng…". · chấm deck vòng 2: vế thua thành $\tA{0}+\tB{0}=0$, khối (2) vẫn hiện · chấm deck vòng 3: 3-03 đưa "Trực quan." lên trước "Mệnh đề."; nhãn SVG "từ q: 1 + 0 = 1" (1 nâu gạch, 0 xanh). 3-02: "Trực quan. Tổng thưởng tới hết ván, sớm hay muộn như nhau."; bỏ chữ "Cùng" để giữ 39/40

#### `L01-3-03` Mệnh đề: hệ thức đệ quy của lợi tức
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Trực quan.** $G_{t+1}$ gói phần còn lại: $G_t$ cần một phép cộng."
  - "**Mệnh đề.** Với $t<T$:"
  - hiển thị: $$G_t=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB{G_{t+1}}}_{(2)},\qquad G_T=0$$
  - "(1) thưởng · (2) về sau"
  - "**Chứng minh.** Tách $R_{t+1}$, phần còn lại là $G_{t+1}$."
  - hình: `ngoac-loi-tuc.svg`
- **Số đếm (deck_lint):** n = 30 (25 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Hệ thức đúng trên từng lượt cụ thể, với mọi giá trị phần thưởng và mọi cách chọn hành động. Chứng minh chỉ cần tách số hạng đầu của tổng; khi $t=T-1$, phần còn lại là tổng rỗng, nên $G_T=0$. **Nguồn:** ghi chú bài giảng Bài 01, §3.2, Mệnh đề 01.9, công thức (3.2) và chứng minh.
- **Mục tiêu học tập:** 2.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "Chứng minh. Tách $R_{t+1}$, phần còn lại là $G_{t+1}$." Nhãn "từ p: 0 + 1 = 1" tô 0 màu term-a, 1 màu term-b. · chấm deck vòng 1: "Trực quan. Biết $G_{t+1}$, $G_t$ chỉ cần một phép cộng." Dòng chứng minh đã đủ hai nửa ở bản 3. · chấm deck vòng 2: "$G_{t+1}$ gói phần còn lại: $G_t$ cần một phép cộng."; chú giải (1) rút thành "thưởng" để vừa trần 30 · chấm deck vòng 3: 3-03 đưa "Trực quan." lên trước "Mệnh đề."; nhãn SVG "từ q: 1 + 0 = 1" (1 nâu gạch, 0 xanh). 3-02: "Trực quan. Tổng thưởng tới hết ván, sớm hay muộn như nhau."; bỏ chữ "Cùng" để giữ 39/40

#### `L01-3-04` Ví dụ: tính lợi tức ngược
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Tính ngược từ $G_T=0$."
  | Ván | $t$ | $R_{t+1}$ | $G_t=R_{t+1}+G_{t+1}$ |
  |---|---|---|---|
  | thắng | $2$ | — | $G_T=0$ |
  | thắng | $1$ | $\tA{1}$ | $\tA{1}+\tB{0}=1$ |
  | thắng | $0$ | $\tA{0}$ | $\tA{0}+\tB{1}=1$ |
  | thua | $1$ | — | $G_T=0$ |
  | thua | $0$ | $\tA{0}$ | $\tA{0}+\tB{0}=0$ |
  - "Ở Tic-tac-toe, mỗi $G_t$ với $t<T$ bằng kết quả cuối ván." (fragment)
  - "Thưởng giữa ván khác 0: robot nhận $(-0{,}1;\,-0{,}1;\,-0{,}1;\,1)$, tính ngược $G_3,\dots,G_0=1;\ 0{,}9;\ 0{,}8;\ 0{,}7$." (fragment)
- **Số đếm (deck_lint):** n = 32 (21 âm tiết + 5 công thức nội dòng + 6 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Bảng đi từ cuối lượt lên đầu: mỗi hàng cộng phần thưởng của bước đó vào lợi tức vừa tính ở hàng trên. Trong Tic-tac-toe mọi phần thưởng trước chuyển cuối bằng 0, nên các lợi tức của một ván bằng nhau. **Nguồn:** ghi chú bài giảng Bài 01, §3.2, Ví dụ 01.3, Ví dụ 01.4.
- **Mục tiêu học tập:** 2.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: Câu đầu "Tính ngược từ $G_T=0$."; hai ô hàng cuối ván ghi "$G_T=0$". Thêm "Ở Tic-tac-toe, mỗi $G_t$ bằng kết quả cuối ván" (thay dòng "Lợi tức đầu ván…", ý đó đã lên 3-02). · chấm deck vòng 2: "Thưởng giữa ván khác 0: robot nhận −0,1 ba lần rồi +1, tính ngược được 1; 0,9; 0,8; 0,7." Giữ chữ "robot", vì ghi chú dùng robot dọn dãy ô · chấm deck vòng 2: "mỗi $G_t$ với $t<T$ bằng kết quả cuối ván" · chấm deck vòng 3: "robot nhận $(-0{,}1;\,-0{,}1;\,-0{,}1;\,1)$, tính ngược $G_3,\dots,G_0=1;\ 0{,}9;\ 0{,}8;\ 0{,}7$". Giữ chữ robot theo quyết định

#### `L01-3-06` Thế cờ sau nước đi (afterstate)
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - hình: `mot-buoc-cua-van.svg`
  - "X biết chắc bàn sau nước, O đáp ngẫu nhiên."
  - "**Định nghĩa.** Thế cờ sau nước đi $\tilde s$: ngay sau nước X, đến phiên O."
  - "Chọn nước là chọn $\tilde s$."
- **Số đếm (deck_lint):** n = 30 (28 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Hình đi qua một bước của ván thắng: X đánh ô 4 tạo thế cờ sau nước đi, O trả lời ô 1, rồi X ở thế cờ $q$. Một bước của X gồm cả nước trả lời của O. **Nguồn:** ghi chú bài giảng Bài 01, §3.4, Định nghĩa 01.11.
- **Mục tiêu học tập:** 1, 2.
- **Lý do đổi so với bản sửa 3:** thứ tự: đứng trước `L01-3-05`, vì "O đáp ngẫu nhiên" là lý do $G_0$ chỉ là 0 hay 1 ở trang giả thuyết · xử lý báo cáo storyboard vòng 3: Hai mũi tên mờ, nét đứt "O 6 …", "O 9 …" tỏa từ bàn "sau nước đi". Ngoặc "môi trường" giữ dưới mũi tên đậm. · chấm deck vòng 1: "Một bước: X chọn chắc chắn, O đáp ngẫu nhiên." đặt trước định nghĩa; dòng cuối "Chọn nước là chọn $\tilde s$." Không ghi $\tilde s$, $\sigma$ trong hình (NT25). Hai mũi tên mờ O 6, O 9 đã có ở bản 3. · chấm deck vòng 2: "X biết chắc bàn sau nước, O đáp ngẫu nhiên." · chấm deck vòng 3: đổi chỗ, nay 3-04 → 3-06 (thế cờ sau nước đi) → 3-05 (giả thuyết) → 3-07; giữ `data-slide-id`. Từ khóa 3-00 đổi thứ tự.

#### `L01-3-05` Giả thuyết phần thưởng (reward hypothesis)
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - hình: `loi-tuc-sau-x1.svg`
  - "Thưởng $(1,0,0)$: $G_0\in\{0,1\}$, kỳ vọng là xác suất thắng."
  - hiển thị: $$\begin{aligned}&\mathbb E[G_0\mid A_0=1]\\&=\tfrac13\cdot1+\tfrac13\cdot1\\&\quad+\tfrac13\cdot0=\tfrac23\end{aligned}$$
  - "**Nhận xét.** Giả thuyết: mọi mục tiêu là làm lớn kỳ vọng tổng thưởng."
- **Số đếm (deck_lint):** n = 23 (21 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Giả thuyết phần thưởng là một giả thiết mô hình hóa: muốn tác tử làm gì, người thiết kế phải viết điều đó thành các con số. Với mã hóa $(1,0,0)$ ở chuyển cuối, lợi tức đầu ván bằng 1 khi X thắng và 0 khi không. **Nguồn:** ghi chú bài giảng Bài 01, §3.3, Nhận xét 01.10; Sutton và Barto (2018), §3.2.
- **Mục tiêu học tập:** 2.
- **Lý do đổi so với bản sửa 3:** thứ tự: đứng sau `L01-3-06` · xử lý báo cáo storyboard vòng 3: Hình trước, rồi dòng (1,0,0), cuối cùng là "Giả thiết:". · chấm deck vòng 2: dòng mở nối với $W$ của cây trò chơi ("$G_0$ chỉ là 1 hay 0, như $W$: kỳ vọng là xác suất thắng"); thêm dòng thay số $\mathbb E[G_0]=\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0=\tfrac23$ (HTML, hai dòng aligned cho 390 px); · chấm deck vòng 2: "Giả thiết:" → "Nhận xét.", đúng khối Nhận xét 01.10 của ghi chú §3.3 · chấm deck vòng 3: đổi chỗ, nay 3-04 → 3-06 (thế cờ sau nước đi) → 3-05 (giả thuyết) → 3-07; giữ `data-slide-id`. Từ khóa 3-00 đổi thứ tự. · chấm deck vòng 3: "Nhận xét. Giả thuyết cho rằng mọi mục tiêu là làm lớn kỳ vọng tổng thưởng."; công thức thành $\mathbb E[G_0\mid A_0=1]$, ba dòng aligned cho vừa cột; bỏ "trung bình: 2/3" khỏi SVG. Nhãn lá ghi $G_0$: không làm (NT25) · độ chính xác vòng 3: "Thưởng $(1,0,0)$: $G_0\in\{0,1\}$, kỳ vọng là xác suất thắng."; "Nhận xét. Giả thuyết: mọi mục tiêu …" (bớt chữ) · độ chính xác vòng 3: nhãn SVG "X thắng ngay nếu được" dưới ba lá (loi-tuc-sau-x1.svg; desc sửa, bỏ "trung bình: 2/3" cũ); dòng chữ trên trang làm tràn đáy nên chuyển vào hình

#### `L01-3-07` Bài toán Tic-tac-toe: luật một bước và mục tiêu
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - hình: `luat-mot-buoc.svg`
  - "O chọn ô trống của $\tilde s$ với xác suất $\sigma(\cdot\mid\tilde s)$ cố định, X không biết."
  - "Mục tiêu của X: làm lớn kỳ vọng của $G_0$, tức xác suất thắng."
- **Số đếm (deck_lint):** n = 29 (26 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Luật một bước cho phần thưởng và trạng thái kế tiếp khi biết thế cờ và nước của X; các nhánh được xét từ trên xuống. X thắng ngay thì phần thưởng 1 và ván dừng, như X 6 ở $q$. **Nguồn:** ghi chú bài giảng Bài 01, §3.4, Định nghĩa 01.11.
- **Mục tiêu học tập:** 1, 2.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: "Mục tiêu của X: làm lớn kỳ vọng của $G_0$, tức xác suất thắng." (29/30). Không đổi nhãn hình sang ký hiệu (NT25). · chấm deck vòng 3: nhãn SVG "ví dụ: chọn đều" → "chọn đều: 1/3 mỗi ô". Ký hiệu $\tilde s$, $\sigma$ trên SVG: không làm (NT25). "Từ thế cờ xuất phát": không làm, trang 29/30 · độ chính xác vòng 3: nhãn "chọn đều ô trống" (luat-mot-buoc.svg)

#### `L01-3-08` Lợi tức sau nước thắng
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** nước thắng nhận $R_{t+1}=1$; $G_{t+1}$ bằng (A) 1, (B) 0 hay (C) tùy nước của O?"
  - "**Lời giải:** (B), X thắng thì hết ván trước phiên O: $T=t+1$, $G_{t+1}$ là $G_T$, bằng 0; số 1 nằm trong $G_t$." (fragment)
- **Số đếm (deck_lint):** n = 40 (34 âm tiết + 6 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Phương án A lẫn lợi tức sau nước thắng với phần thưởng của nước thắng: số 1 đã nằm trong $R_{t+1}$, nên thuộc $G_t$. Phương án C bỏ qua quy ước tổng rỗng: sau thời điểm kết thúc không còn phần thưởng nào, nên lợi tức bằng 0. **Nguồn:** ghi chú bài giảng Bài 01, §3.1, Định nghĩa 01.8.
- **Mục tiêu học tập:** 2.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Giữ đề (số liệu đã rà). Lời giải: "$T=t+1$, nên $G_{t+1}$ là $G_T$, bằng 0; số 1 nằm trong $G_t$" (viết như vậy để tránh INLINEREL). · chấm deck vòng 2: phương án (C) "tùy nước của O"; lời giải "X thắng thì hết ván trước phiên O" (quyết định 1: câu kiểm tra gộp vào trang có sẵn)

### Mạch 4. Chính sách, hàm giá trị và mô hình (`#/4`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 13 trang, 25 phút)

**Dòng dẫn:** không có (NT-RL-18, 2026-12-23): trang tiêu đề mạch chỉ có `h2` và `p.strand-keys`; ý cốt lõi ở ghi chú diễn giả.

**Câu chuyện.** Ở thế cờ $q$, hai quy tắc chọn nước cho hai xác suất thắng khác nhau, 1 và $\tfrac12$: giá trị của một thế cờ phụ thuộc chính sách. Mọi lịch sử tới $q$ cho cùng giá trị, nên với X quan sát đầy đủ, giá trị ghi được theo thế cờ. Ở $p$, thay vì đi hết cây như mạch 1, X nhìn một nước rồi tra giá trị đã có: phân tích một bước tách giá trị sau một nước thành phần thưởng kế tiếp cộng giá trị của thế cờ kế tiếp, kỳ vọng lấy theo nước đáp của O. Nước tham lam theo phép tính đó là ô 9. Phép tính cần cách chơi của O: một mô hình sai cho nước khác, và không có mô hình thì không tính được; cách còn lại là học từ ván.

**Chu trình khái niệm:** chính sách: ví dụ `L01-4-01` → định nghĩa có thay số `L01-4-02`; giá trị: định nghĩa có thay số trên mọi lịch sử tới $q$ `L01-4-03` → tính chất `L01-4-04`; phân tích một bước: ví dụ tính tay `L01-4-05` (NT23, vấn đề "không đi hết cây" ở tiêu đề) → mệnh đề (4.1) `L01-4-06` → (4.2) `L01-4-07` → ý tưởng chứng minh `L01-4-08` → dùng để chọn nước `L01-4-09`; mô hình: ví dụ `L01-4-10` → định nghĩa có ví dụ `L01-4-11` → câu hỏi `L01-4-12`.

**Thứ tự trên deck (đồng bộ G6, 2026-12-23):** `L01-4-00` → `L01-4-01` → `L01-4-02` → `L01-4-03` → `L01-4-04` → `L01-4-05` → `L01-4-06` → `L01-4-07` → `L01-4-08` → `L01-4-09` → `L01-4-10` → `L01-4-11` → `L01-4-12`.

#### `L01-4-00` Chính sách, hàm giá trị và mô hình
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-4"`, `class="strand-title"`.
- **Mặt trang:**
  - "chính sách · hàm giá trị · phân tích một bước · nước tham lam · mô hình" (`p.strand-keys`)
- **Số đếm:** không tính (trang tiêu đề mạch hoặc bìa).
- **Ghi chú diễn giả (ý chính):** Lợi tức chỉ đo được sau một ván đã chơi. Trước khi đi, X cần đánh giá một thế cờ cho mọi ván có thể xảy ra từ đó. **Nguồn:** ghi chú bài giảng Bài 01, §4.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** NT-RL-18: bỏ dòng dẫn `p.strand-lead`; dòng từ khóa là kiến thức nắm được sau mạch; ý cốt lõi chuyển vào ghi chú diễn giả

#### `L01-4-01` Hai cách chọn nước trên thế cờ $q$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - hình: `ban-co-q.svg`
  - "X thắng hay không tùy quy tắc chọn nước."
  - "$\pi_w$: thắng ngay nếu được, không thì chọn đều."
  - "$\pi_u$: luôn chọn đều."
  | Quy tắc | chọn ô 6 | chọn ô 9 | X thắng |
  |---|---|---|---|
  | $\pi_w$ | $1$ | $0$ | $1$ |
  | $\pi_u$ | $\tfrac12$ | $\tfrac12$ | $\tfrac12$ |
- **Số đếm (deck_lint):** n = 30 (20 âm tiết + 2 công thức nội dòng + 8 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Thế cờ $q$ là thế cờ của ván thắng sau X 4 và O 1, còn ô 6 và ô 9. Quy tắc thứ nhất đánh nước thắng ngay khi có; quy tắc thứ hai chọn đều, không nhìn bàn cờ. **Nguồn:** ghi chú bài giảng Bài 01, §4.1, Ví dụ 01.5.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: thêm câu nêu vấn đề "X thắng hay không tùy quy tắc chọn nước." (trang 30/30). Trang 4-00 không còn dòng dẫn từ bản 3 (NT-RL-18)

#### `L01-4-02` Chính sách (policy)
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "**Định nghĩa.** Chính sách $\pi$ gán cho mỗi lịch sử $h$ một phân phối trên hành động hợp lệ:"
  - hiển thị: $$\pi(a\mid h)\ge0,\qquad \sum_a\pi(a\mid h)=1$$
  - "Với mọi lịch sử $h$ tới thế cờ $q$:"
  - hiển thị: $$\pi_w(6\mid h)=1,\qquad \pi_u(6\mid h)=\tfrac12$$
- **Số đếm (deck_lint):** n = 28 (24 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Chính sách được dùng mọi dữ liệu tác tử có, tức lịch sử. Hai quy tắc $\pi_w$ và $\pi_u$ chỉ dùng thế cờ cuối. **Nguồn:** ghi chú bài giảng Bài 01, §4.1, Định nghĩa 01.12; Bài giảng gốc (2025–2026), trang 26.
- **Mục tiêu học tập:** 3.

#### `L01-4-03` Hàm giá trị (value function)
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "**Định nghĩa.** Giá trị của $\pi$ tại lịch sử $h$:"
  - hiển thị: $$v_\pi(h)=\mathbb E_\pi\big[\underbrace{G_t}_{(1)}\mid \underbrace{H_t=h}_{(2)}\big]$$
  - "(1) lợi tức · (2) điều đã xảy ra"
  - "**Trực quan.** Lợi tức trung bình theo nước X và nước O."
  - "Với mọi lịch sử tới thế cờ $q$:"
  - hiển thị: $$v_{\pi_u}(h)=\underbrace{\tfrac12\cdot1}_{\mathrm X\,6}+\underbrace{\tfrac12\cdot0}_{\mathrm X\,9}=\tfrac12,\qquad v_{\pi_w}(h)=1$$
- **Số đếm (deck_lint):** n = 38 (35 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Điều kiện $H_t=h$ cố định những gì đã xảy ra; chỉ số $\pi$ dưới kỳ vọng cố định cách chọn từ bước $t$ trở đi. Dưới $\pi_u$, mỗi ván từ $q$ cho lợi tức 1 hoặc 0, còn giá trị bằng một nửa. **Nguồn:** ghi chú bài giảng Bài 01, §4.2, Ví dụ 01.6, Định nghĩa 01.13.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: nhãn "X 6", "X 9" dưới hai số hạng (underbrace trong công thức hiển thị); Trực quan "Lợi tức trung bình theo nước X và nước O." · chấm deck vòng 3: dòng "Trực quan." lên ngay sau chú giải định nghĩa

#### `L01-4-04` Mệnh đề 01.14: giá trị ghi theo thế cờ để tra lại
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Giả thiết:** X thấy cả bàn, $\sigma$ và $\pi$ chỉ dựa vào thế cờ."
  - "**Kết luận:** mọi lịch sử tới thế cờ $s$ cùng giá trị $v_\pi(s)$."
  - hình: `lich-su-ve-q.svg`
- **Số đếm (deck_lint):** n = 27 (23 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Ba giả thiết cùng nói một điều: nước của X, nước của O và kết quả mỗi bước chỉ dựa vào thế cờ hiện tại. X thấy cả bàn; O chọn theo quy tắc $\sigma$ cố định dựa trên thế cờ sau nước đi; cả $\pi_w$ và $\pi_u$ chỉ dùng thế cờ cuối. **Nguồn:** ghi chú bài giảng Bài 01, §4.2, Mệnh đề 01.14, Nhận xét 01.15.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 2: hình hai lịch sử "O 2 trước O 7" và "O 7 trước O 2" cùng tới thế cờ $p$, rồi X 4, O 1 tới bàn $q$; mũi tên "chỉ dựa vào bàn" dẫn tới một ô "bảng giá trị, q: 1". · chấm deck vòng 3: SVG: hộp bảng giá trị ghi "q: 1" kèm dòng "X thắng ngay" (chính sách $\pi_w$, không đặt ký hiệu vào SVG)

#### `L01-4-05` Ví dụ: tra giá trị thay vì đi hết cây ở $p$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "Sau nước của X ở $p$: O chọn đều, rồi X theo $\pi_w$ (thắng ngay nếu được)."
  - "Không nước nào thắng ngay: thưởng $\tA{0}$."
  - hình: `cay-gia-tri-p.svg`
  | Nước | Tính | X thắng |
  |---|---|---|
  | $1$ | $\tA{0}+\tfrac13\tB{(1+1+0)}$ | $\tfrac23$ |
  | $4$ | $\tA{0}+\tfrac13\tB{(1+0+0)}$ | $\tfrac13$ |
  | $6$ | $\tA{0}+\tfrac13\tB{(1+1+0)}$ | $\tfrac23$ |
  | $9$ | $\tA{0}+\tfrac13\tB{(1+1+1)}$ | $1$ |
- **Số đếm (deck_lint):** n = 28 (21 âm tiết + 3 công thức nội dòng + 4 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Mỗi hàng lấy trung bình ba giá trị ở lá: 1 nếu sau nước trả lời của O, X còn nước thắng ngay; 0 nếu O vừa thắng hoặc X không còn nước thắng. Hàng nước 4, nhánh O 6: X không có nước thắng ngay; đánh ô 1 thì O thắng, đánh ô 9 thì hòa, nên giá trị 0. **Nguồn:** ghi chú bài giảng Bài 01, §4.3, Ví dụ 01.7.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Lá X 4 → O 6 ghi "X hết đường thắng", đúng chữ ghi chú dòng 130. Sửa cả ba hình cho đồng bộ. · xử lý báo cáo storyboard vòng 3: Số ở lá màu term-b; cột "X thắng". Hình còn 745 px, chữ trong hình tăng 23 → 24 để bảng không tràn.

#### `L01-4-06` Mệnh đề 01.16: phân tích một bước (4.1)
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Giả thiết:** như Mệnh đề 01.14, $s$ chưa kết thúc."
  - "**Mệnh đề.** Kỳ vọng theo nước đáp của O:"
  - hiển thị: $$\mathbb E_\pi[G_t\mid S_t=s,A_t=a]=\mathbb E\big[\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB{v_\pi(S_{t+1})}}_{(2)}\,\big|\,S_t=s,A_t=a\big]$$
  - "(1) thưởng · (2) giá trị sau nước O, 0 khi hết"
  - hiển thị: $$s=p,\ \pi=\pi_w,\ a=9:\quad \tA{0}+\tfrac13\,\underbrace{\tB{(1+1+1)}}_{\mathrm{O\,1,\ O\,4,\ O\,6}}=1$$
  - "**Trực quan.** Nhìn trước một nước, rồi tra giá trị."
- **Số đếm (deck_lint):** n = 40 (39 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Vế trái là kỳ vọng của lợi tức khi đi nước $a$ ở $s$ rồi theo $\pi$. Vế phải tách lợi tức đó thành phần thưởng kế tiếp và giá trị của thế cờ kế tiếp; khi lượt kết thúc, giá trị kế tiếp bằng 0. **Nguồn:** ghi chú bài giảng Bài 01, §4.3, Mệnh đề 01.16, công thức (4.1).
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Tiêu đề "Mệnh đề 01.16: phân tích một bước (4.1)" và "Mệnh đề 01.16 (tiếp): giá trị của thế cờ". 4-04 giữ (trần ký hiệu nội dòng). · chấm deck vòng 1: chú thích (2) "giá trị sau nước O, 0 khi hết"; dòng thay số mở bằng "$s=p,\ \pi=\pi_w,\ a=9$"; "(1) thưởng kế tiếp" rút còn "(1) thưởng" để giữ trần 40. Câu "Kỳ vọng theo nước đáp của O" đã nói nghĩa của $\mathbb E$ · chấm deck vòng 2: ngoặc dưới $(1+1+1)$ ghi "O 1, O 4, O 6". Không ghi "O chọn đều" dưới ⅓: chữ Việt trong công thức bị cấm

#### `L01-4-07` Mệnh đề 01.16 (tiếp): giá trị của thế cờ
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "Nước đi tới $p$ cần $v_\pi(p)$ trong (4.1)."
  - "**Mệnh đề.** Trung bình (4.1) theo $\pi(a\mid s)$ được (4.2):"
  - hiển thị: $$v_\pi(s)=\sum_a\underbrace{\pi(a\mid s)}_{(1)}\,\underbrace{\mathbb E\big[\tA{R_{t+1}}+\tB{v_\pi(S_{t+1})}\mid S_t=s,A_t=a\big]}_{(2)}$$
  - "(1) xác suất chọn; $\pi_w$ chọn đều: $\tfrac14$ · (2) vế phải (4.1)"
  - hiển thị: $$v_{\pi_w}(p)=\tfrac14\big(\underbrace{\tfrac23}_{\mathrm X\,1}+\underbrace{\tfrac13}_{\mathrm X\,4}+\underbrace{\tfrac23}_{\mathrm X\,6}+\underbrace{1}_{\mathrm X\,9}\big)=\tfrac23$$
  - hình: `tinh-nguoc-p.svg`
- **Số đếm (deck_lint):** n = 29 (24 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Ở $p$ không có nước thắng ngay, nên $\pi_w$ chọn đều bốn nước, mỗi nước xác suất một phần tư. Thay bốn giá trị của bảng ví dụ vào (4.2) cho giá trị của $p$ dưới $\pi_w$ là hai phần ba. **Nguồn:** ghi chú bài giảng Bài 01, §4.3, Mệnh đề 01.16, công thức (4.2).
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Tiêu đề "Mệnh đề 01.16: phân tích một bước (4.1)" và "Mệnh đề 01.16 (tiếp): giá trị của thế cờ". 4-04 giữ (trần ký hiệu nội dòng). · chấm deck vòng 1: chú thích (1) "xác suất chọn; ở $p$, $\pi_w$ chọn đều: $\tfrac14$". Không vẽ hình ba lớp: trang ở 40/40, không thêm hình được · chấm deck vòng 2: câu mở "Nước đi tới $p$ cần $v_\pi(p)$ trong (4.1)." (lý do cần (4.2)); dòng thay số có ngoặc dưới X 1, X 4, X 6, X 9; câu Trực quan thay bằng dải ba hộp "hết ván 0 → $q$, 2 ô trống 1 → $p$, 4 ô trống 2/3", mũi tên "tra". 29/30

#### `L01-4-08` Ý tưởng chứng minh: phân tích một bước
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`.
- **Mặt trang:**
  - "Hệ thức đệ quy: $$G_t=R_{t+1}+G_{t+1}$$"
  - hình: `chuoi-chung-minh-41.svg`
  - "Biết $s'$: kỳ vọng của $G_{t+1}$ là $v_\pi(s')$." (fragment)
  - "Nước 9: thưởng 0, ba giá trị sau đều bằng 1." (fragment)
- **Số đếm (deck_lint):** n = 23 (20 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40, trang có hình.
- **Ghi chú diễn giả (ý chính):** Khối đầu tách phần thưởng kế tiếp khỏi lợi tức bằng hệ thức đệ quy. Khối giữa dùng công thức kỳ vọng toàn phần ở trang tiên quyết, với biến điều kiện là thế cờ kế tiếp sau nước đáp của O; đây là chỗ cần giả thiết của Mệnh đề 01.14: biết thế cờ kế tiếp thì phần còn lại của ván không phụ thuộc cách đã tới đó, nên được (4.1). **Nguồn:** ghi chú bài giảng Bài 01, §4.3, đoạn sau Mệnh đề 01.16.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "Kỳ vọng toàn phần theo nước đáp của O, tức theo $s'$."; "…, Mệnh đề 01.14, nên được (4.1)." (48/50) · chấm deck vòng 2: chuỗi chứng minh thành sơ đồ ba khối hiện dần "đệ quy: tách thưởng kế" → "Mệnh đề 01.14: kỳ vọng theo O" → (4.1) → "xác suất chọn: trung bình theo X" → (4.2);

#### `L01-4-09` Nước tham lam
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "X cần quy tắc chọn từ bốn số (4.1)."
  - hình: `cay-tham-lam-p.svg`
  - hiển thị: $$\max\big(\tfrac23,\tfrac13,\tfrac23,1\big)=1>\tfrac23$$
  - "Phá hòa: chọn ô số nhỏ nhất."
  - "**Định nghĩa.** Nước tham lam (greedy move) theo $v$, có thể là ước lượng:"
  - hiển thị: $$a^*\in\arg\max_a\ \mathbb E\big[\tA{R_{t+1}}+\tB{v(S_{t+1})}\mid S_t=s,A_t=a\big]$$
- **Số đếm (deck_lint):** n = 30 (29 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Nước tham lam là nước làm lớn nhất vế phải của (4.1) với hàm $v$ cho trước. Ở $p$, hình đặt cạnh nhau hai cách gộp bốn con số của (4.1): $\pi_w$ chọn đều nên lấy trung bình, được $\tfrac23$ theo (4.2); nước tham lam lấy số lớn nhất, được 1 ở nước 9. **Nguồn:** ghi chú bài giảng Bài 01, §4.3, Định nghĩa 01.17.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Hình mới `cay-tham-lam-p.svg`: trung bình (4.2) ⅔ cạnh số lớn nhất 1. Công thức thành $\max(\tfrac23,\tfrac13,\tfrac23,1)=1$, không còn `\tB`. Dòng định nghĩa rút gọn. Trang 27/30. Hình tĩnh, không chia fragment. · chấm deck vòng 1: dòng "Ở $p$, theo $v_{\pi_w}$, trung bình $\tfrac23$:" và công thức "$\max(\dots)=1>\tfrac23$" cho thấy nước tham lam hơn trung bình (4.2); · chấm deck vòng 2: thứ tự vấn đề → trực giác → định nghĩa: câu "X cần quy tắc chọn từ bốn số (4.1)."; hình cây và $\max(\dots)=1>\tfrac23$ đứng trước; định nghĩa xuống dưới, "theo $v$, có thể là ước lượng". · chấm deck vòng 3: bốn số trong SVG đổi màu xanh → đen. Không làm công thức chung max ≥ trung bình: ghi chú không phát biểu, và nhãn ngoặc tiếng Việt trong KaTeX bị cấm

#### `L01-4-10` Ví dụ: (4.1) ở $p$ với giả thiết sai về O
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "$\hat\sigma$: O đánh ô trống nhỏ nhất, nên không đi ô 9."
  - hình: `cay-sigma-sai.svg`
  | Nước | theo $\hat\sigma$ | O thật: chọn đều |
  |---|---|---|
  | $1$ | $1$ | $\tfrac23$ |
  | $4$ | $1$ | $\tfrac13$ |
  | $6$ | $1$ | $\tfrac23$ |
  | $9$ | $1$ | $1$ |
  - "Phá hòa chọn ô 1, thật ra chỉ thắng $\tfrac23$."
- **Số đếm (deck_lint):** n = 28 (20 âm tiết + 2 công thức nội dòng + 6 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Theo $\hat\sigma$, mỗi nước của X có đúng một nước trả lời, vẽ đậm trên hình; trong cả bốn trường hợp X thắng ở nước sau, nên bốn giá trị bằng 1. Đe dọa 7–8–9 biến mất khỏi phép tính vì O không bao giờ đánh ô 9 khi còn ô nhỏ hơn. **Nguồn:** ghi chú bài giảng Bài 01, §4.4, Ví dụ 01.9, Nhận xét 01.19.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Lá X 4 → O 6 ghi "X hết đường thắng", đúng chữ ghi chú dòng 130. Sửa cả ba hình cho đồng bộ. · xử lý báo cáo storyboard vòng 3: "$\hat\sigma$: O đánh ô trống nhỏ nhất, nên không đi ô 9."; cột "O thật chọn đều". Lỗi hàng phân cách chỉ có ở storyboard. · chấm deck vòng 1: tiêu đề cột "O thật: chọn đều". Không đổi câu về $\hat\sigma$ và nhãn lá: cột "O thật" đã ghi ô 9 được 1; nhãn lá của hình đã đặt ở bản 3 · chấm deck vòng 2: tiêu đề "Ví dụ: (4.1) ở $p$ với giả thiết sai về O"

#### `L01-4-11` Mô hình (model) của môi trường
- **Dữ liệu:** `data-buoc="khac"`.
- **Mặt trang:**
  - "**Định nghĩa.** Mô hình dự báo phần thưởng, trạng thái kế tiếp."
  - hình: `mo-hinh-hai-cach.svg`
  - "**Ví dụ.** Luật và $\sigma$: mô hình đúng."
  - "Luật và $\hat\sigma$: mô hình sai."
- **Số đếm (deck_lint):** n = 26 (24 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Mô hình nhận trạng thái và hành động, trả về dự báo của phần thưởng và trạng thái kế tiếp. Trong Tic-tac-toe, luật chơi cùng quy tắc chọn của O tạo thành mô hình; luật cùng $\hat\sigma$ là một mô hình sai. **Nguồn:** ghi chú bài giảng Bài 01, §4.4, Định nghĩa 01.18, Nhận xét 01.19; Bài giảng gốc (2025–2026), trang 26.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Mũi tên vào "thế cờ, nước đi"; trên mũi tên ra "thưởng, thế cờ sau". · chấm deck vòng 3: "Luật và $\sigma$: mô hình đúng." / "Luật và $\hat\sigma$: mô hình sai." Quạt và hộp mới trong SVG: không làm, vì cần dựng lại hình

#### `L01-4-12` Giá trị khi chưa biết đối thủ
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - "**Câu hỏi:** chưa biết $\sigma$, X tính được (4.1) ở $p$?"
  - "(A) có, nhờ luật · (B) có, coi O chọn đều · (C) không"
  - "**Lời giải:** (C): (4.1) cần $\sigma$, luật không cho; O chọn đều là đoán." (fragment)
- **Số đếm (deck_lint):** n = 37 (34 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Phương án A lẫn các thế cờ có thể tới, mà luật cho biết, với xác suất tới từng thế cờ, mà chỉ $\sigma$ cho biết. Phương án B dễ được chọn vì mọi ví dụ của bài đều cho O chọn đều; nhưng X không biết điều đó, và một mô hình đoán sai như $\hat\sigma$ cho nước khác. (4.1) lấy kỳ vọng theo nước đáp của O, nên phân tích một bước cần mô hình của O. **Nguồn:** ghi chú bài giảng Bài 01, §4.4, Nhận xét 01.19.
- **Mục tiêu học tập:** 3.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: "Lời giải: (C): luật thiếu $\sigma$; O chọn đều là đoán, có thể sai như $\hat\sigma$." · chấm deck vòng 3: câu hỏi "chưa biết $\sigma$, X tìm được nước tham lam ở $p$?"; lời giải "(C): tham lam cần (4.1), luật thiếu $\sigma$; O chọn đều là đoán." · độ chính xác vòng 3: câu hỏi "X tính được (4.1) ở $p$?"; lời giải "(C): (4.1) cần $\sigma$, luật không cho; O chọn đều là đoán."

### Mạch 5. Học giá trị thế cờ bằng sai phân thời gian (`#/5`, `data-mach="chinh"`, `data-bai-toan="1"`, 12 trang, 24 phút)

**Dòng dẫn:** không có (NT-RL-18, 2026-12-23): trang tiêu đề mạch chỉ có `h2` và `p.strand-keys`; ý cốt lõi ở ghi chú diễn giả.

**Câu chuyện.** Phân tích một bước cần $\sigma$, mà X không có. Nước của O chỉ phản ứng với thế cờ sau nước đi, nên đại lượng của (4.1) chỉ phụ thuộc thế cờ đó; X giữ một bảng $V$ trên các thế cờ đó, khởi tạo bằng phần thưởng cộng giá trị sau, và sửa bảng trong mỗi ván. Phép sửa dời giá trị của một thế cờ về giá trị của thế cờ thật sự tới tiếp trong ván, nên kết quả cuối ván truyền ngược về các nước trước: sau một ván thua từ $p$, $V(\tilde s_1)$ giảm từ 0,5 xuống 0,25. Thuật toán gồm vòng chơi từng ván và ba hàm con, trên hai trang listing; lượt chạy tay ván thứ hai đưa $V(\tilde s_4)$ lên 0,75. Trang cài đặt nêu các điểm cần giữ khi lập trình. Mạch kết bằng một trang "Hội tụ: …" gộp điểm dừng, độ chệch, phương sai và bước học, rồi câu hỏi ván thứ ba nêu việc nước luôn tham lam không có bảo đảm hội tụ.

**Trình tự NT-RL-14 (luật cố định: Bài 01 là bài khái niệm, vòng rút gọn có thêm một trang "Cài đặt"):** tính chất `L01-5-01` → ý tưởng `L01-5-02` → cập nhật tính tay `L01-5-03` → công thức `L01-5-04` → listing `L01-5-05`, `L01-5-05b` → chạy tay `L01-5-06` → cài đặt `L01-5-07` → đánh giá `L01-5-08` (gộp `L01-5-08`, `L01-5-09` của bản sửa 3) → câu hỏi `L01-5-10` → bài tập `L01-5-11`. Mọi trang từ `L01-5-01` mang `data-thuat-toan="hoc-gia-tri"`; trang listing mang `data-vai="chinh"`. Ví dụ tính tay của mạch (NT23): chuỗi hai ván từ $p$, ván thua X 1, O 9 (`L01-5-03`) rồi ván thắng X 4, O 1, X 6 (`L01-5-06`). Deck đã dùng phương án dự phòng của quyết định 1: listing tách hai trang (`L01-5-05`, `L01-5-05b`), hai trang đánh giá gộp thành `L01-5-08`; tổng vẫn 72.

**Thứ tự trên deck (đồng bộ G6, 2026-12-23):** `L01-5-00` → `L01-5-01` → `L01-5-02` → `L01-5-03` → `L01-5-04` → `L01-5-05` → `L01-5-05b` → `L01-5-06` → `L01-5-07` → `L01-5-08` → `L01-5-10` → `L01-5-11`.

#### `L01-5-00` Học giá trị thế cờ bằng sai phân thời gian
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-5"`, `class="strand-title"`.
- **Mặt trang:**
  - "bảng giá trị · phép cập nhật sai phân thời gian · bước học · thuật toán học giá trị · độ chệch và phương sai" (`p.strand-keys`)
- **Số đếm:** không tính (trang tiêu đề mạch hoặc bìa).
- **Ghi chú diễn giả (ý chính):** Phân tích một bước tìm được nước 9 ở $p$, nhưng cần xác suất các nước của O. Học giá trị bỏ yêu cầu đó: X học một bảng giá trị từ chính các ván đã chơi. **Nguồn:** ghi chú bài giảng Bài 01, §5.
- **Mục tiêu học tập:** 4 (mục tiêu 5 của ghi chú).
- **Lý do đổi so với bản sửa 3:** NT-RL-18: bỏ dòng dẫn `p.strand-lead`; dòng từ khóa là kiến thức nắm được sau mạch; ý cốt lõi chuyển vào ghi chú diễn giả

#### `L01-5-01` Bảng giá trị trên thế cờ sau nước đi và khởi tạo
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-thuat-toan="hoc-gia-tri"`.
- **Mặt trang:**
  - "**Nhắc lại:** (4.1) cần $\sigma$ của O, X không biết $\sigma$."
  - "O chỉ dựa vào $\tilde s_a$, nên (4.1) ghi được thành bảng $V(\tilde s_a)$."
  - "X vừa thắng:"
  - hiển thị: $$V=\underbrace{\tA{1}}_{(1)}+\underbrace{\tB{0}}_{(2)}=1$$
  - "(1) thưởng · (2) giá trị sau"
  - "Bàn đầy 0; chưa biết: 0,5."
- **Số đếm (deck_lint):** n = 38 (34 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Nước của O và kết quả của chuyển chỉ dựa vào thế cờ ngay sau nước của X, nên vế phải của (4.1) cho nước $a$ chỉ phụ thuộc thế cờ $\tilde s_a$; X lập được $\tilde s_a$ bằng luật. Với mã hóa $(1,0,0)$, đại lượng đó là xác suất thắng. **Nguồn:** ghi chú bài giảng Bài 01, §5.1.
- **Mục tiêu học tập:** 4.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "O chỉ dựa vào $\tilde s_a$". · xử lý báo cáo storyboard vòng 3: 5-01 đã ở trần 40. · chấm deck vòng 1: "Nhắc lại: (4.1) cần $\sigma$ của O, X không biết $\sigma$."; "Bàn đầy 0; chưa biết: 0,5."

#### `L01-5-02` Ý tưởng: dời giá trị về thế cờ sau
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="hoc-gia-tri"`.
- **Mặt trang:**
  - hình: `y-tuong-cap-nhat.svg`
  - "Thay kỳ vọng theo mô hình bằng thế cờ thật sự tới tiếp."
  - "Mỗi cập nhật, kết quả lùi một nước."
- **Số đếm (deck_lint):** n = 21 (21 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Sau mỗi nước của X, thế cờ sau nước trước và thế cờ sau nước mới là hai thế cờ liên tiếp của cùng một ván. Giá trị của thế cờ mới là ước lượng mới hơn của điều thế cờ trước cần dự báo, nên giá trị cũ được dời về phía nó. **Nguồn:** ghi chú bài giảng Bài 01, §5.1.
- **Mục tiêu học tập:** 4.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: "Mỗi cập nhật, kết quả lùi một nước."

#### `L01-5-03` Ví dụ: cập nhật sau ván thua
- **Dữ liệu:** `data-buoc="vi-du"`, `data-thuat-toan="hoc-gia-tri"`.
- **Mặt trang:**
  - hình: `cap-nhat-van-1.svg`
  - "Bước học (step size) $\tD{\alpha}=0{,}5$: dời nửa đường."
  - "X đánh ô 1 (ô nhỏ nhất), O đánh ô 9 thắng."
  - "mục tiêu: $\tA{0}+\tB{0}$, thưởng 0, ván hết" (fragment)
  - "sai số: $0-\tC{0{,}5}=-0{,}5$" (fragment)
  - hiển thị: $$\tC{V(\tilde s_1)}\leftarrow \tC{0{,}5}+\tD{0{,}5}\cdot(-0{,}5)=0{,}25$$ (fragment)
- **Số đếm (deck_lint):** n = 30 (27 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Bước học một nửa nghĩa là mỗi lần dời một nửa khoảng cách tới mục tiêu. Bốn giá trị ở $p$ bằng nhau, nên X đánh ô 1 theo quy tắc phá hòa. **Nguồn:** ghi chú bài giảng Bài 01, §5.1, Ví dụ 01.10.
- **Mục tiêu học tập:** 4.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 2: hình mới thay bốn bàn xếp ngang: thế cờ $p$ tỏa bốn nhánh X 1, X 4, X 6, X 9, mỗi nhánh 0,5; nhánh X 1 đậm nối "O 9: O thắng";

#### `L01-5-04` Phép cập nhật sai phân thời gian (temporal difference)
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="hoc-gia-tri"`.
- **Mặt trang:**
  - hiển thị: $$\tC{V(\tilde s)}\leftarrow\underbrace{\tC{V(\tilde s)}}_{(1)}+\underbrace{\tD{\alpha}}_{(2)}\underbrace{\big[\underbrace{\tB{V(\tilde s')}}_{(3)}-\tC{V(\tilde s)}\big]}_{(4)}\qquad(5.1)$$
  - "(1) thế cờ trước · (2) bước học"
  - "(3) mục tiêu, 0 khi O kết thúc · (4) sai số TD (TD error)"
  - "$\tC{V(\tilde s_1)}\leftarrow\tC{0{,}5}+\tD{0{,}5}\,(\tB{0}-\tC{0{,}5})=0{,}25$."
  - "**Diễn giải:** $\tilde s'$ là thế cờ sau nước tham lam kế tiếp; $\tB{V(\tilde s')}$ thay $\tB{v_\pi(S_{t+1})}$ của (4.1)."
- **Số đếm (deck_lint):** n = 39 (35 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** $\tilde s$ là thế cờ sau nước trước của X, $\tilde s'$ là thế cờ sau nước X vừa đi; nếu O kết thúc ván, mục tiêu thay bằng 0. Phần thưởng không có số hạng riêng vì nó đã nằm trong giá trị của $\tilde s'$, như khởi tạo $1+0$. **Nguồn:** ghi chú bài giảng Bài 01, §5.1, công thức (5.1).
- **Mục tiêu học tập:** 4.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "$\tilde s'$ sau X 6, $V=1$ gồm thưởng: …". Câu dẫn và dòng Trực quan rút gọn để giữ ≤ 40. TB Đ-3 không áp: thay số hiện dùng ván 2, có $\tilde s'$. · chấm deck vòng 1: chú thích (3) "mục tiêu: giá trị sau" (nối với (4.1)); dòng thay số "X 6 thắng, $V=1$ gồm thưởng: …" tô màu theo (1)–(3). Không thêm "0 nếu O kết thúc": trang 40/40, ý này ở 5-07 và ghi chú lời. · chấm deck vòng 2: bỏ dòng "$\tilde s'$: thế cờ vừa chọn"; chú thích (3) "mục tiêu, 0 khi O kết thúc" (chú thích tách hai dòng, LINE20); · chấm deck vòng 3: "Diễn giải: $\tilde s'$ là nước tham lam kế tiếp; $\tB{V(\tilde s')}$ thay giá trị sau nước O trong (4.1)."; bỏ "Ván thua:"; chú giải (1) "thế cờ trước" · độ chính xác vòng 3: "$\tilde s'$: thế cờ sau nước tham lam kế tiếp; $V(\tilde s')$ thay $v_\pi(S_{t+1})$ của (4.1)" (cùng màu \tB với (4.1); bớt chữ, 43→≤40)

#### `L01-5-05` Thuật toán: học giá trị thế cờ
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="hoc-gia-tri"`, `data-vai="chinh"`.
- **Mặt trang:**
  - "**Đầu vào:** thế cờ xuất phát $s_0$, bước học $\alpha\in(0,1]$, số ván $N$."
  - "**Đầu ra:** bảng $V$ trên các thế cờ sau nước đi đã gặp."
  ```
  HỌC-GIÁ-TRỊ(s0, α, N)
      V ← bảng rỗng
      lặp N lần:  ▷ chưa có thế cờ trước
          CHƠI-MỘT-VÁN(s0, không có)
      trả về V
  ```
  ```
  CHƠI-MỘT-VÁN(s, s̃trước)
      lặp:
          s̃ ← CHỌN-NƯỚC-THAM-LAM(s)
          nếu có s̃trước:  ▷ (5.1), s̃′ = s̃
              CẬP-NHẬT-GIÁ-TRỊ(s̃trước, V(s̃))
          nếu s̃ kết thúc: dừng  ▷ giữ 1 hoặc 0
          s ← s̃ sau nước của O
          nếu s kết thúc:  ▷ O thắng, bàn đầy
              CẬP-NHẬT-GIÁ-TRỊ(s̃, 0); dừng
          s̃trước ← s̃
  ```
- **Số đếm (deck_lint):** n = 26 (22 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Đây là Thuật toán 01.20 của ghi chú. Thân chính chơi $N$ ván từ cùng thế cờ xuất phát; mỗi ván bắt đầu khi chưa có thế cờ trước. **Nguồn:** ghi chú bài giảng Bài 01, §5.2, Thuật toán 01.20.
- **Mục tiêu học tập:** 4.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: Đầu ra theo ghi chú "bảng $V$ trên các thế cờ sau nước đi đã gặp." Không chuyển chú thích "▷ chưa có thế cờ trước" xuống dòng lời gọi: dòng dài làm cột trái rộng ra, listing bên phải tràn khung (đã thử, kiểm Playwright)

#### `L01-5-05b` Thuật toán: học giá trị thế cờ, ba hàm con
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="hoc-gia-tri"`, `data-vai="chinh"`.
- **Mặt trang:**
  ```
  CHỌN-NƯỚC-THAM-LAM(s)
      với mỗi ô trống a của s, tăng dần:
          s̃a ← s sau khi X đánh ô a
          nếu s̃a chưa có trong V:
              V(s̃a) ← GIÁ-TRỊ-BAN-ĐẦU(s̃a)
      trả về s̃a có V lớn nhất  ▷ bằng nhau: ô nhỏ nhất
  ```
  ```
  CẬP-NHẬT-GIÁ-TRỊ(s̃, m)
      δ ← m − V(s̃)  ▷ sai số TD
      V(s̃) ← V(s̃) + α·δ
  GIÁ-TRỊ-BAN-ĐẦU(s̃)
      nếu X có ba quân thẳng hàng:
          trả về 1
      nếu bàn đầy: trả về 0
      trả về 0,5
  ```
- **Số đếm (deck_lint):** n = 0 (0 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Hàm chọn nước xét các ô trống theo thứ tự tăng dần, gán giá trị ban đầu cho thế cờ gặp lần đầu, rồi trả về thế cờ có giá trị lớn nhất; khi bằng nhau, ô nhỏ nhất được chọn. Hàm cập nhật là (5.1), với hiệu $\delta$ là sai số TD. **Nguồn:** ghi chú bài giảng Bài 01, §5.2, Thuật toán 01.20.
- **Lý do đổi so với bản sửa 3:** trang mới: listing tách hai trang theo phương án dự phòng của quyết định 1 (hai cột tràn bề ngang); trang này giữ ba hàm con của Thuật toán 01.20, `L01-5-05` giữ thân chính và CHƠI-MỘT-VÁN.

#### `L01-5-06` Chạy tay: ván thứ hai từ $p$
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="hoc-gia-tri"`.
- **Mặt trang:**
  - "$\alpha$ = 0,5; $V(\tilde s_1)$ = 0,25, còn lại 0,5."
  | Lời gọi | Kết quả |
  |---|---|
  | CHỌN-NƯỚC-THAM-LAM($p$) | $\tilde s_4$ |
  | O đánh ô 1 | $q$, nhớ $\tilde s_4$ |
  | CHỌN-NƯỚC-THAM-LAM($q$) | mới: X 6: 1, X 9: 0,5 → X 6 |
  | CẬP-NHẬT-GIÁ-TRỊ($\tilde s_4$, 1) | sai số 0,5; 0,5 → 0,75, đổi |
  | $\tilde s$ kết thúc | X thắng, dừng |
  - hình: `dai-ban-chay-tay.svg`
- **Số đếm (deck_lint):** n = 30 (5 âm tiết + 2 công thức nội dòng + 23 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Hàng một: ô 4, ô 6 và ô 9 cùng 0,5, lớn hơn 0,25 của ô 1, nên phá hòa chọn ô 4. Hàng hai: O đánh ô 1, thế cờ $q$ chưa kết thúc, nên thế cờ sau X 4 được nhớ làm thế cờ trước của nước sau. **Nguồn:** ghi chú bài giảng Bài 01, §5.3, Ví dụ 01.11.
- **Mục tiêu học tập:** 4.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "mới: X 6: 1, X 9: 0,5 → X 6". Hình tĩnh giữ nguyên.

#### `L01-5-07` Cài đặt: học giá trị thế cờ
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-thuat-toan="hoc-gia-tri"`.
- **Mặt trang:**
  - "Khóa là chuỗi chín ô sau nước X." (li)
  - "Sửa $V$ của thế cờ trước, ngay sau khi X chọn nước kế." (li)
  - "O kết thúc ván: mục tiêu 0." (li)
  - "Kiểm tra bằng O 9 rồi O 1: 0,25 rồi 0,75." (li)
- **Số đếm (deck_lint):** n = 39 (38 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Trong mã của ghi chú, một thế cờ là chuỗi chín ký tự X, O hoặc dấu chấm, và bảng là một từ điển có khóa là chuỗi đó. Hàm đọc giá trị ghi giá trị khởi tạo cho thế cờ chưa có trong bảng. **Nguồn:** ghi chú bài giảng Bài 01, §5.4 (khối mã).
- **Mục tiêu học tập:** 4.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "Sửa ngay khi X chọn nước kế."; "Kiểm: O 9 rồi O 1, từ $p$: 0,25 rồi 0,75." Giữ "Khóa: chuỗi chín ô." để đúng trung vị. · chấm deck vòng 1: bỏ nhãn "Khóa:", "Kiểm:"; "Khóa là chuỗi chín ô sau nước X.", "Kiểm tra bằng O 9 rồi O 1: 0,25 rồi 0,75." (đã ghi kịch bản O, không còn "O cố định"). · chấm deck vòng 2: "Sửa $V$ của thế cờ trước khi X chọn nước kế." · chấm deck vòng 3: "Sửa $V$ của thế cờ trước, ngay sau khi X chọn nước kế."

#### `L01-5-08` Hội tụ: điểm dừng, độ chệch, phương sai, chi phí
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="hoc-gia-tri"`.
- **Mặt trang:**
  - "**Nhận xét.** Thay đổi trung bình bằng 0 khi:"
  - hiển thị: $$\tfrac13\,\tD{\alpha}(\tB{0}-\tC{V})+\tfrac23\,\tD{\alpha}(\tB{1}-\tC{V})=0\iff\tC{V}=\tfrac23$$
  - hình: `diem-dung-x1.svg`
  - "Chệch (bias): mục tiêu còn 0,5 khởi tạo."
  - "Phương sai (variance): một ván kéo xa."
  - "$\alpha<1$: bớt dao động; $\alpha$ cố định: theo kịp O đổi."
  - "Ba phép tính mỗi bước."
- **Số đếm (deck_lint):** n = 40 (38 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40, trang có hình.
- **Ghi chú diễn giả (ý chính):** Khi qua nhiều ván mục tiêu trung bình bằng chính $V(\tilde s)$, các lần dời lên và dời xuống triệt tiêu nhau. Trên trục số, sau X 1 mục tiêu là 0 khi O đánh ô 9 và 1 khi O đánh ô 4 hoặc ô 6, nên điểm cân bằng là hai phần ba, khi O chọn đều; với $\alpha$ cố định, giá trị vẫn dao động quanh điểm đó theo từng ván. **Nguồn:** ghi chú bài giảng Bài 01, §5.1, §5.4, câu hỏi tự kiểm tra 1 của §5.
- **Mục tiêu học tập:** 4.
- **Lý do đổi so với bản sửa 3:** gộp `L01-5-08`, `L01-5-09` của bản sửa 3 (phương án dự phòng của quyết định 1, vì listing tách hai trang); tiêu đề "Hội tụ: …", có hình nên trần 40 · xử lý báo cáo storyboard vòng 3: "Lên, xuống triệt tiêu khi $V$ bằng trung bình mục tiêu"; "mục tiêu có thể còn 0,5 khởi tạo"; "Bước học dưới 1: bớt dao động, theo kịp O đổi dần" (ghi chú dòng 1264, làm chỗ dựa cho 7-04 câu 3); · chấm deck vòng 2: hình trục số cho thế cờ sau X 1: mục tiêu 0 khi O 9, 1 khi O 4, O 6, "điểm dừng" 2/3, mũi tên "xuống: O 9", "lên: O 4, O 6", vòng "1 ván thua" ở 0,25. Chữ rút để giữ trần 40 của trang "Hội tụ:" có hình: "Nhận xét. · chấm deck vòng 3: "Nhận xét. Thay đổi trung bình bằng 0 khi:" kèm dòng $\tfrac13\alpha(0-V)+\tfrac23\alpha(1-V)=0\iff V=\tfrac23$; nhãn SVG "điểm dừng" → "điểm cân bằng"; "$\alpha<1$: bớt dao động;

#### `L01-5-10` Nước đầu tiên của ván thứ ba
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="hoc-gia-tri"`.
- **Mặt trang:**
  | Nước ở $p$ | 1 | 4 | 6 | 9 |
  |---|---|---|---|---|
  | $V$ sau hai ván | 0,25 | 0,75 | 0,5 | 0,5 |
  - "**Câu hỏi:** ván 3, X đánh ô nào: (A) 1, (B) 4, (C) 9?"
  - "**Lời giải:** (B), lớn nhất; ô 9 thắng chắc nhưng chưa thử." (fragment)
  - "Luôn tham lam: không bảo đảm hội tụ." (fragment)
- **Số đếm (deck_lint):** n = 39 (34 âm tiết + 0 công thức nội dòng + 5 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Ván thứ ba cũng bắt đầu ở $p$; ô 4 có giá trị lớn nhất. Phương án A đến từ việc nhớ quy tắc phá hòa mà quên bảng đã đổi. **Nguồn:** ghi chú bài giảng Bài 01, §6.1, Ví dụ 01.12.
- **Mục tiêu học tập:** 4, 5.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: "Lời giải: (B), lớn nhất; ô 9 chưa thử, vẫn 0,5."; câu hỏi "ván 3" để giữ 30 · chấm deck vòng 2: "Lời giải: (B), lớn nhất; ô 9 thắng chắc nhưng chưa thử, vẫn 0,5." Không thêm câu bảo đảm (trang 33, giữ trung vị) · chấm deck vòng 3: thêm dòng hiện dần "Luôn tham lam: không bảo đảm hội tụ." (ghi chú §5.4, Hội tụ); bỏ "vẫn 0,5" khỏi lời giải (bảng đã có)

#### `L01-5-11` Bài tập: đối xứng của bàn cờ (Bài tập 01.16)
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="hoc-gia-tri"`.
- **Mặt trang:**
  - "Tám phép đối xứng (symmetry): bốn phép quay, bốn phép lật."
  - "**Câu hỏi:** (a) Nêu cách sửa quá trình học để tận dụng đối xứng."
  - "(b) Nêu những điểm mà thay đổi đó cải thiện."
  - "(c) Đối thủ không tận dụng đối xứng: X có nên tận dụng?"
  - "(d) Thế cờ đối xứng có nhất thiết cùng giá trị?"
- **Số đếm (deck_lint):** n = 59 (59 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.
- **Ghi chú diễn giả (ý chính):** Đề lấy từ Bài tập 01.16 của tập bài tập; lời giải ở tập bài tập. Bốn phép quay quanh tâm kể cả phép quay $0^\circ$; bốn phép lật qua hàng giữa, cột giữa và hai đường chéo. **Nguồn:** tập bài tập Bài 01, Bài tập 01.16; Sutton và Barto (2018), Bài tập 1.2, §1.5, trang 12.
- **Mục tiêu học tập:** 3, 4 (mục tiêu 4, 5 của ghi chú).

### Mạch 6. Thăm dò bằng nước ε-tham lam (`#/6`, `data-mach="cai-tien"`, `data-bai-toan="1"`, 12 trang, 20 phút)

**Dòng dẫn:** không có (NT-RL-18, 2026-12-23): trang tiêu đề mạch chỉ có `h2` và `p.strand-keys`; ý cốt lõi ở ghi chú diễn giả.

**Câu chuyện.** Sau hai ván, X luôn chọn ô 4, trong khi X thắng chắc sau ô 9; giá trị của một ô chỉ đổi khi X đi ô đó, nên $V(\tilde s_9)$ vẫn 0,5. Khai thác và thăm dò cho tên của vấn đề; nước ε-tham lam cho mọi nước một xác suất dương. Nước thăm dò không làm mục tiêu cho thế cờ trước nó, vì mục tiêu ước lượng ván khi X chơi tốt nhất; thuật toán chỉ đổi hai dòng. Một ván thăm dò từ $p$ đưa $V(\tilde s_9)$ lên 0,75, ngang ô 4; khi các giá trị hội tụ, ô 9 có giá trị 1 và thành nước tham lam: giới hạn ở trang đầu được gỡ. Với bốn giả thiết, các giá trị hội tụ tới xác suất thắng khi X chơi tốt nhất; ε nhỏ thì phải qua $p$ nhiều lần mới thử ô 9.

**Trình tự NT-RL-14 (vòng rút gọn của cải tiến):** giới hạn có số `L01-6-01` → khái niệm `L01-6-02` → ý tưởng `L01-6-03`, `L01-6-04` → listing có dòng đổi tô `L01-6-05` → chạy tay `L01-6-06` → đánh giá `L01-6-07` → câu hỏi `L01-6-08` → bài tập `L01-6-09` → bài tập tổng hợp có lời giải `L01-6-10`, `L01-6-11` (TB32). Mọi trang từ `L01-6-01` mang `data-thuat-toan="epsilon-tham-lam"`; trang listing mang `data-vai="cai-tien"`. Ví dụ tính tay của mạch (NT23): ván thăm dò X 9, O 1, X 6 (`L01-6-06`); thanh xác suất ở `L01-6-03` là thay số của công thức.

**Thứ tự trên deck (đồng bộ G6, 2026-12-23):** `L01-6-00` → `L01-6-01` → `L01-6-02` → `L01-6-03` → `L01-6-04` → `L01-6-05` → `L01-6-06` → `L01-6-07` → `L01-6-08` → `L01-6-09` → `L01-6-10` → `L01-6-11`.

#### `L01-6-00` Thăm dò bằng nước $\varepsilon$-tham lam
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-6"`, `class="strand-title"`.
- **Mặt trang:**
  - "khai thác và thăm dò · nước ε-tham lam · bỏ cập nhật sau nước thăm dò · bốn giả thiết hội tụ" (`p.strand-keys`)
- **Số đếm:** không tính (trang tiêu đề mạch hoặc bìa).
- **Ghi chú diễn giả (ý chính):** Thuật toán học giá trị đã có học bảng từ các ván, với X luôn chọn nước tham lam. Cách chọn đó có thể bỏ qua mãi một nước tốt; thăm dò sửa điều này. **Nguồn:** ghi chú bài giảng Bài 01, §6.
- **Mục tiêu học tập:** 5 (mục tiêu 6 của ghi chú).
- **Lý do đổi so với bản sửa 3:** NT-RL-18: bỏ dòng dẫn `p.strand-lead`; dòng từ khóa là kiến thức nắm được sau mạch; ý cốt lõi chuyển vào ghi chú diễn giả

#### `L01-6-01` Giới hạn của nước luôn tham lam
- **Dữ liệu:** `data-buoc="cai-tien"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  - hình: `cot-ghep-bon-nuoc.svg`
  - "Ô 4 lớn nhất: chọn lại."
  - "Ô 9 hòa ô 6, phá hòa chọn ô 6: có thể không được thử."
  - "$V(\tilde s_9)$ chỉ đổi khi X đi ô 9."
- **Số đếm (deck_lint):** n = 29 (28 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Bảng có bốn ước lượng, nhưng chỉ hai dựa trên dữ liệu, mỗi cái một ván. Vạch trên mỗi nhóm là xác suất thắng khi từ đó X chơi tốt nhất, với O chọn đều. **Nguồn:** ghi chú bài giảng Bài 01, §6.1, Ví dụ 01.12, Nhận xét 01.22.
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Nhãn "1 ván thua", "1 ván thắng", "chưa ván nào"; số trên vạch 2/3, 1/3, 2/3, 1. Chữ trên trang theo bản đã duyệt ở lượt độ chính xác. · chấm deck vòng 2: "Ô 4 lớn nhất: chọn lại." và "Hòa ô 6, phá hòa chọn ô 6: ô 9 có thể không được thử." · chấm deck vòng 3: "Ô 9 hòa ô 6, phá hòa chọn ô 6: có thể không được thử."

#### `L01-6-02` Khai thác và thăm dò
- **Dữ liệu:** `data-buoc="khac"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  |  | Ván này | Về sau |
  |---|---|---|
  | khai thác: X 4 | $V$ lớn nhất: $0{,}75$ | ô 9 vẫn $0{,}5$, chưa học |
  | thăm dò: X 9 | $V$ kém hơn: $0{,}5<0{,}75$ | học ô 9 |
  - "**Định nghĩa.** Khai thác (exploitation): đi nước tham lam."
  - "Thăm dò (exploration): đi nước có $V$ dưới mức lớn nhất."
- **Số đếm (deck_lint):** n = 40 (19 âm tiết + 1 công thức nội dòng + 20 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Nước tham lam là nước làm lớn nhất ước lượng $V$ hiện có; mọi nước đạt cực đại đều là nước tham lam. Một nước có ước lượng thấp hơn là nước thăm dò. **Nguồn:** ghi chú bài giảng Bài 01, §6.2, Định nghĩa 01.21; Bài giảng gốc (2025–2026), trang 27.
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "…, tức có $V$ dưới mức lớn nhất." · chấm deck vòng 1: Trực quan "Theo $V$, ô 9 kém ô 4; đi mới biết nó thắng chắc." (bỏ ví dụ ô 1 gây nhầm); định nghĩa thăm dò gộp nước thăm dò. Hình hai ô: không làm, trang ở 40/40 và hình mới phải giảm chữ dưới 30 · chấm deck vòng 2: so sánh thành bảng hai hàng hiện dần, cột Ván này / Về sau: "khai thác: X 4, $V$ lớn nhất, ô 9 chưa học" và "thăm dò: X 9, $V$ kém hơn, học ô 9". Bỏ dòng Trực quan; định nghĩa rút gọn để giữ 40/40 · chấm deck vòng 3: bảng lên trước, hai dòng định nghĩa xuống sau; "đi nước có $V$ dưới mức lớn nhất" (giữ trần 40) · chấm deck vòng 3: "$V$ lớn nhất: $0{,}75$", "ô 9 vẫn $0{,}5$, chưa học", "$V$ kém hơn: $0{,}5<0{,}75$" (số của biểu đồ 6-01); không vẽ hình hai mũi tên (tùy chọn)

#### `L01-6-03` Nước $\varepsilon$-tham lam
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  - "**Trực quan.** Nước nào cũng có xác suất dương; ở $p$, $\varepsilon=0{,}2$:"
  - hình: `thanh-xac-suat-epsilon.svg`
  - "**Định nghĩa.** Nước ε-tham lam (ε-greedy), $\mathcal A(s)$ là tập ô trống:"
  - hiển thị: $$\Pr(a^*)=\underbrace{1-\varepsilon}_{(1)}+\underbrace{\varepsilon/\lvert\mathcal A(s)\rvert}_{(2)},\qquad \Pr(a)=\varepsilon/\lvert\mathcal A(s)\rvert\ \ (a\ne a^*)$$
  - "(1) nhánh tham lam · (2) chia đều"
- **Số đếm (deck_lint):** n = 30 (27 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Với xác suất $1-\varepsilon$, X đi nước tham lam; với xác suất $\varepsilon$, X chọn đều mọi nước hợp lệ, kể cả nước tham lam. Ở $p$ có bốn ô trống: ô 4 nhận 0,8 từ nhánh tham lam cộng 0,05 từ nhánh chọn đều, tổng 0,85; ba ô còn lại mỗi ô 0,05. **Nguồn:** ghi chú bài giảng Bài 01, §6.2, Định nghĩa 01.21 và đoạn sau.
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: Ngoặc "ô 4, khai thác: 0,85" và "thăm dò: 0,15". Đoạn 0,2 đổi nhãn thành "nhánh ε: chọn đều". · chấm deck vòng 3: "Trực quan." và hình thanh xác suất lên trước "Định nghĩa."

#### `L01-6-04` Nước thăm dò không làm mục tiêu
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  - hình: `quy-tac-bo-qua.svg`
  - "Mục tiêu $V(\tilde s')$ ước lượng xác suất thắng khi X chơi tốt nhất."
  - "Sau X 9 vẫn học, vì thăm dò để học nước đó."
- **Số đếm (deck_lint):** n = 25 (24 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình.
- **Ghi chú diễn giả (ý chính):** Hình đặt Hình 1.1 của Sutton và Barto lên các bàn cờ của bài. Ở $q$, nước 6 thắng ngay là nước tham lam; X đi nước 9, nên đó là nước thăm dò. **Nguồn:** ghi chú bài giảng Bài 01, §6.3; Sutton và Barto (2018), §1.5, Hình 1.1; Bài giảng gốc (2025–2026), trang 30.
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "…ước lượng xác suất thắng khi X chơi tốt nhất." · chấm deck vòng 1: "Từ $q$, X chơi tốt nhất thì thắng." → "Sau X 9 vẫn học từ O 6." (lý do dòng "cả sau nước thăm dò"). Số trên hình: không làm, trang ở 30/30 và lộ câu (c) của bài 01.9 · chấm deck vòng 2: nhãn SVG: "không dời: giữ 0,75", "sau X 9: 0,5", "thắng ngay: 1", để thấy mục tiêu 0,5 < 1 và $V(\tilde s_4)$ giữ nguyên. Không dùng 0,625. Câu lý do "vẫn học": không thêm, trang 30/30 · chấm deck vòng 3: bỏ dòng "Ở $q$, X 9 thăm dò: …"; "Sau X 9 vẫn học, vì thăm dò để học nước đó."; nhãn SVG "không về 0,5: giữ 0,75" (dời trái 18 đơn vị khỏi dấu gạch)

#### `L01-6-05` Thuật toán: học giá trị với nước $\varepsilon$-tham lam
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="epsilon-tham-lam"`, `data-vai="cai-tien"`.
- **Mặt trang:**
  ```
  CHƠI-MỘT-VÁN(s, s̃trước)
      lặp:
          s̃, thăm dò ← CHỌN-NƯỚC-ε-THAM-LAM(s) ▷ đổi
          nếu có s̃trước và không thăm dò:  ▷ đổi
              CẬP-NHẬT-GIÁ-TRỊ(s̃trước, V(s̃))
          nếu s̃ kết thúc: dừng
          s ← s̃ sau nước của O
          nếu s kết thúc: CẬP-NHẬT-GIÁ-TRỊ(s̃, 0); dừng
          s̃trước ← s̃  ▷ cả sau nước thăm dò
  ```
  - "Như học giá trị bằng sai phân thời gian, trừ dòng tô."
  - "**Đầu vào:** thêm $\varepsilon\in[0,1]$; $\varepsilon=0$ cho lại thuật toán đó."
  ```
  CHỌN-NƯỚC-ε-THAM-LAM(s) ▷ mới
      s̃* ← CHỌN-NƯỚC-THAM-LAM(s)
      với xác suất 1 − ε: s̃ ← s̃*
      còn lại: s̃ ← s̃a, a đều ▷ kể cả s̃*
      thăm dò ← V(s̃) < V(s̃*) ▷ hòa: không
      trả về (s̃, thăm dò)
  ```
- **Số đếm (deck_lint):** n = 22 (20 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Đây là Thuật toán 01.23 của ghi chú. Chỉ hai dòng của vòng chơi đổi: dòng chọn nước gọi hàm mới, trả về cả thế cờ và một cờ báo thăm dò; dòng cập nhật bỏ qua khi nước vừa chọn là nước thăm dò. **Nguồn:** ghi chú bài giảng Bài 01, §6.3, Thuật toán 01.23.
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: "Như học giá trị bằng sai phân thời gian, trừ dòng tô."; "$\varepsilon=0$ cho lại thuật toán đó"; điểm cài đặt đặt vào chú thích listing "▷ hòa: không" (so sánh chặt, ghi chú Thuật toán 01.23).

#### `L01-6-06` Chạy tay: một ván thăm dò từ $p$, $\alpha=0{,}5$, $\varepsilon=0{,}2$
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  | Nước ở $p$ | $1$ | $4$ | $6$ | $9$ |
  |---|---|---|---|---|
  | $V$ (hai ván) | $0{,}25$ | $0{,}75$ | $0{,}5$ | $0{,}5$$\to0{,}75$ |
  | chơi tốt nhất | $2/3$ | $1/3$ | $2/3$ | $1$ |
  | Lời gọi | Kết quả |
  |---|---|
  | CHỌN-NƯỚC-ε-THAM-LAM($p$) | nhánh ε: ô 9; 0,5 < 0,75: thăm dò |
  | O 1 | nhớ $\tilde s_9$, dù thăm dò |
  | CHỌN-NƯỚC-ε-THAM-LAM(sau X 9, O 1) | tham lam: X 6 thắng (1) |
  | CẬP-NHẬT-GIÁ-TRỊ($\tilde s_9$, 1) | $\tC{0{,}5}+\tD{0{,}5}\,(\tB{1}-\tC{0{,}5})=0{,}75$ |
  - "**Diễn giải:** ô 9 ngang ô 4, chưa tới 1." (fragment)
- **Số đếm (deck_lint):** n = 40 (10 âm tiết + 0 công thức nội dòng + 30 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Hàng một: nhánh ngẫu nhiên chọn ô 9, xác suất 0,05; 0,5 nhỏ hơn 0,75 của ô 4: nước thăm dò. Hàng hai: O đánh ô 1, còn ô 4 và ô 6. **Nguồn:** ghi chú bài giảng Bài 01, §6.3, Ví dụ 01.13.
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "$\alpha=0{,}5$ (bước học)"; "O 1"; "nhánh ε: ô 9 (0,05)"; "X 6 thắng (1)"; ô cập nhật tô màu $\tC{}$, $\tD{}$, $\tB{}$. Bỏ câu "chưa có thế cờ trước" khỏi ghi chú diễn giả. · xử lý báo cáo storyboard vòng 3: 5-01 đã ở trần 40. · chấm deck vòng 3: thêm hàng "chơi tốt nhất: 2/3, 1/3, 2/3, 1" hiện ở bấm 5 (vạch của 6-01; kiểm với lời giải 01.18); "Diễn giải: ô 9 ngang ô 4, chưa tới 1."; $\alpha$, $\varepsilon$ chuyển vào tiêu đề; bỏ "(0,05)" ở hàng 1 (có ở 6-03); · chấm deck vòng 3: "ô 9 vượt lên khi nhánh ε lại chọn ô 9, hoặc khi một ván thua kéo giá trị sau X 4 xuống" (không ghi 0,375)

#### `L01-6-07` Hội tụ: $V$ tới xác suất thắng tối ưu khi đủ bốn giả thiết
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  | Giả thiết | Vai trò | Nếu thiếu |
  |---|---|---|
  | O cố định | giá trị thật đứng yên | $V$ phải đuổi theo |
  | $\varepsilon>0$ | thử mọi nước | sót ô 9 |
  | bước học giảm dần thích hợp | $V$ thành trung bình các mục tiêu | $\alpha=0{,}5$: dao động |
  | bỏ sau thăm dò | mục tiêu tham lam | lệch về thăm dò |
- **Số đếm (deck_lint):** n = 48 (0 âm tiết + 0 công thức nội dòng + 48 chữ trong bảng + 0 nhãn dài); trần 50.
- **Ghi chú diễn giả (ý chính):** Kết quả lấy từ Sutton và Barto (2018), §1.5 và Bài tập 1.4; chứng minh nằm ngoài phạm vi bài. Mỗi giả thiết có một vai: $\varepsilon>0$ làm mọi nước được thử mãi; bước học của mỗi thế cờ giảm dần thích hợp theo số lần thế cờ đó được cập nhật, chẳng hạn $1/n$, nên giá trị thành trung bình của các mục tiêu thay vì dao động theo ván cuối (lượt chạy tay dùng $\alpha=0{,}5$ cố định, chưa thỏa giả thiết này); bỏ qua sau nước thăm dò làm mục tiêu chỉ đến từ nước tham lam. **Nguồn:** ghi chú bài giảng Bài 01, §6.3; Sutton và Barto (2018), §1.5.
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "Bảo đảm: $V$ tới xác suất thắng tối ưu."; dòng cuối "Ô 9 luôn có mục tiêu 1: thành tham lam." Ghi chú diễn giả giải thích: sau X 9, O không chặn được cả ô 1 lẫn ô 6. (49/50) · chấm deck vòng 1: bảng ba cột Giả thiết · Vai trò · Nếu thiếu (đích đứng yên, thử mọi nước, trung bình, đích tham lam). Dòng "Ô 9 luôn có mục tiêu 1" chuyển vào ghi chú diễn giả. Trang 50, trần 50 (quyết định 1) · chấm deck vòng 2: hàng bước học "$\alpha$ giảm theo số lần sửa" (đúng chữ ghi chú §6.3); ô Nếu thiếu "chạy tay $\alpha=0{,}5$: dao động" là dòng đối chiếu; "đích tham lam" → "mục tiêu tham lam". · độ chính xác vòng 3: ô thành "bước học giảm dần thích hợp" (chữ ghi chú §6.3, gọn trong CELL6); giữ "chạy tay $\alpha=0{,}5$: dao động"; lint 46 ≤ 50 · chấm deck vòng 3: hàng 1 "giá trị thật đứng yên / $V$ phải đuổi theo"; hàng 3 "$V$ thành trung bình các mục tiêu", "$\alpha=0{,}5$: dao động"; hàng 2 "sót ô 9"; lint 48 ≤ 50

#### `L01-6-08` Xác suất thử ô 9
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  - "Ở $p$, ô 4 tham lam, $\varepsilon=0{,}2$."
  - "**Câu hỏi:** trung bình mấy lần qua $p$, X mới thử ô 9: (A) 5, (B) 15, (C) 20?"
  - "**Lời giải:** (C): mỗi lần ô 9 nhận $0{,}2/4=0{,}05$, nên trung bình $1/0{,}05=20$ lần." (fragment)
- **Số đếm (deck_lint):** n = 40 (35 âm tiết + 5 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Phương án A lấy $1/\varepsilon$, coi cả xác suất $\varepsilon$ dồn cho ô 9. Phương án B chia $\varepsilon$ cho ba nước còn lại, $1/(0{,}2/3)=15$; theo định nghĩa của bài, nhánh ngẫu nhiên chọn đều cả bốn nước. **Nguồn:** ghi chú bài giảng Bài 01, §6.2, Định nghĩa 01.21; §6.3, "Chi phí".
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 2: "Trung bình $1/0{,}025=40$ lần qua $p$ mới thử ô 9." · chấm deck vòng 3: khác đề xuất: không chuyển sang $q$ vì 0,1 và 10 không có trong ghi chú (NT3); hỏi số lần trung bình: (A) 5 (B) 15 (C) 20; Lời giải (C): $0{,}2/4=0{,}05$, $1/0{,}05=20$;

#### `L01-6-09` Bài tập: học cả từ nước thăm dò (Bài tập 01.18)
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  - "**Giả thiết:** nước ε-tham lam, O cố định, $\varepsilon$ giữ nguyên, bước học giảm dần thích hợp."
  - "**Câu hỏi:** (a) $V$ hội tụ tới đâu khi bỏ cập nhật sau nước thăm dò, khi học cả từ nó?"
  - "(b) X vẫn thăm dò: nên học bảng $V$ nào, bảng nào thắng nhiều hơn?"
- **Số đếm (deck_lint):** n = 53 (50 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.
- **Ghi chú diễn giả (ý chính):** Đề lấy từ Bài tập 01.18 của tập bài tập; lời giải ở tập bài tập. Phương pháp chuẩn bỏ qua cập nhật sau nước thăm dò; đề so cách đó với cách cập nhật sau mọi nước. **Nguồn:** tập bài tập Bài 01, Bài tập 01.18; Sutton và Barto (2018), Bài tập 1.4, tr. 13.
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: "khi bỏ cập nhật sau nước thăm dò, khi học cả từ nó"; "bộ" → "bảng $V$"

#### `L01-6-10` Bài tập tổng hợp: nước thăm dò giữa ván (Bài tập 01.9)
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  - hình: `van-tong-hop.svg`
  | Thế cờ | đầu | $\tilde s_1$ | $\tilde s_4$ | $\tilde s_6$ | $\tilde s_9$ |
  |---|---|---|---|---|---|
  | $V$ | $0{,}5$ | $0{,}25$ | $0{,}75$ | $0{,}5$ | $0{,}5$ |
  - "**Đầu vào:** nước ε-tham lam, $\alpha=0{,}5$, ván như hình, bảng:"
  - "**Câu hỏi:** (a) Nêu giá trị khởi tạo sau X 6, sau X 9 ở $q$."
  - "(b) Liệt kê cặp được cập nhật, cặp bỏ qua và giá trị mới."
  - "(c) Cập nhật cả sau nước thăm dò thì $V(\tilde s_4)$ bằng bao nhiêu, vì sao sai?"
- **Số đếm (deck_lint):** n = 59 (53 âm tiết + 3 công thức nội dòng + 3 chữ trong bảng + 0 nhãn dài); trần 60, trang có hình.
- **Ghi chú diễn giả (ý chính):** Đây là Bài tập 01.9 của ghi chú; thuật toán chạy CHƠI-MỘT-VÁN từ $p$ với thế cờ trước là thế cờ đầu. Thế cờ đầu là một thế cờ sau nước đi, đến phiên O, nên ván có thế cờ trước ngay từ đầu; O đánh ô 8 cho thế cờ $p$. **Nguồn:** ghi chú bài giảng Bài 01, §6.3, Bài tập 01.9.
- **Mục tiêu học tập:** 5.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: nhãn SVG "thế cờ đầu" → "đầu, sau nước X" · chấm deck vòng 2: "Đầu vào: nước ε-tham lam, …" thay "Thuật toán 01.23". Câu (c) không đổi

#### `L01-6-11` Bài tập tổng hợp: lời giải
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Mặt trang:**
  - "**Lời giải:** (a) 0,5 sau X 9 dưới 1 sau X 6: thăm dò."
  | Nước | Cặp | Giá trị mới |
  |---|---|---|
  | X 4 | đầu → $\tilde s_4$ | $0{,}5+0{,}5\,(0{,}75-0{,}5)=0{,}625$ |
  | X 9 | $\tilde s_4$ → sau X 9 | bỏ qua, giữ $0{,}75$ |
  | O 6, hòa | sau X 9 → 0 | $0{,}5+0{,}5\,(0-0{,}5)=0{,}25$ |
  - "(c) $0{,}75+0{,}5\,(0{,}5-0{,}75)=0{,}625$: sai, X bỏ nước thắng ở $q$." (fragment)
- **Số đếm (deck_lint):** n = 40 (21 âm tiết + 2 công thức nội dòng + 17 chữ trong bảng + 0 nhãn dài); trần 40.
- **Ghi chú diễn giả (ý chính):** Câu (a): ở $q$, thế cờ sau X 6 có ba quân X thẳng hàng 4–5–6, khởi tạo 1; thế cờ sau X 9 chưa ai thắng, khởi tạo 0,5. Câu (b): nước X 4 là nước tham lam, nên thế cờ đầu được dời về giá trị 0,75 của thế cờ sau X 4. **Nguồn:** ghi chú bài giảng Bài 01, §6.3, lời giải Bài tập 01.9.
- **Mục tiêu học tập:** 5.

### Mạch 7. Tổng kết (`#/7`, `data-mach="tong-ket"`, 7 trang, 8 phút)

**Dòng dẫn:** không có (NT-RL-18, 2026-12-23): trang tiêu đề mạch chỉ có `h2` và `p.strand-keys`; ý cốt lõi ở ghi chú diễn giả.

**Câu chuyện.** Sơ đồ sáu khối đặt lại câu hỏi trung tâm và chuỗi bài toán, học giá trị, thăm dò; mũi tên giữa các khối ghi giới hạn mở khối sau. Trang câu trả lời của bài đứng ngay sau sơ đồ: kết luận có điều kiện, nêu đủ bốn giả thiết, mỗi giả thiết một vai. Bảng phương pháp đến sau, so ba cách chọn nước trên cùng năm cột; ô bảo đảm của hàng cuối trỏ về bốn giả thiết vừa nêu, cột "Giới hạn" của mỗi hàng là lý do có hàng sau. Mạch không có khái niệm mới và không có số của ví dụ (TB21). Mọi trang trừ trang tiêu đề được hiện dần (NT-RL-15(c)); trang bài tập về nhà và tài liệu tham khảo hiện một lần.

**Thứ tự trên deck (đồng bộ G6, 2026-12-23):** `L01-7-00` → `L01-7-01` → `L01-7-03` → `L01-7-02` → `L01-7-04` → `L01-7-05` → `L01-7-06`.

#### `L01-7-00` Tổng kết
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-7"`, `class="strand-title"`.
- **Mặt trang:**
  - "chính sách · giá trị · mô hình · học giá trị bằng sai phân thời gian · thăm dò" (`p.strand-keys`)
- **Số đếm:** không tính (trang tiêu đề mạch hoặc bìa).
- **Ghi chú diễn giả (ý chính):** Bài đã có điều kiện để bảng giá trị tới được xác suất thắng thật. Phần tổng kết ghép các kết quả: sơ đồ của bài, câu trả lời có điều kiện cho câu hỏi trung tâm, một bảng so ba cách chọn nước, câu hỏi tự kiểm tra và bài tập về nhà. **Nguồn:** ghi chú bài giảng Bài 01, Tóm tắt chương.
- **Mục tiêu học tập:** cả năm.
- **Lý do đổi so với bản sửa 3:** NT-RL-18: bỏ dòng dẫn `p.strand-lead`; dòng từ khóa là kiến thức nắm được sau mạch; ý cốt lõi chuyển vào ghi chú diễn giả

#### `L01-7-01` Tổng kết: sơ đồ của bài
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - "**Câu hỏi:** **không biết O**, thắng thua chỉ biết khi hết ván, X **học chọn nước tốt** thế nào?"
  - hình: `so-do-neo-slide.svg`
- **Số đếm (deck_lint):** n = 19 (19 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60, trang có hình.
- **Ghi chú diễn giả (ý chính):** Khối đầu là bài toán: chọn nước khi kết quả chỉ biết ở cuối ván. Ba khối giữa đặt các khái niệm thuật toán cần: vòng tương tác, lợi tức, rồi chính sách, giá trị và mô hình. **Nguồn:** ghi chú bài giảng Bài 01, Tóm tắt chương, Tình huống 01.1.
- **Mục tiêu học tập:** cả năm.
- **Lý do đổi so với bản sửa 3:** xử lý báo cáo storyboard vòng 3: "không biết O, thắng thua chỉ biết khi hết ván, …" · chấm deck vòng 1: nhãn SVG "bỏ sót nước tốt" → "có thể bỏ sót" (cũng là mục nhẹ của ra-2). Nhãn vai trò, tô màu câu hỏi, bài tiếp theo: không làm (cần tọa độ mới trong SVG; số bài chưa biết, câu hỏi 1 của báo cáo) · chấm deck vòng 1: thứ tự mới 7-00 → 7-01 → 7-03 → 7-02 → 7-04, giữ `data-slide-id`. Ô "hội tụ, 4 giả thiết" → "hội tụ, giả thiết trên"; ghi chú diễn giả 7-02 "bốn giả thiết vừa nêu"; ghi chú 7-00 đổi thứ tự liệt kê. · chấm deck vòng 1: ba cụm của câu hỏi in đậm, cùng màu khối trả lời (nâu gạch #B15A2B, xanh đậm #2F3E7A, xanh lá #2E7D32); không tăng số đếm · chấm deck vòng 2: nhãn "lùi mỗi ván một nước" tô lam đậm, "thử mọi nước" tô lục đậm (SVG so-do-neo-slide) · chấm deck vòng 2: "thuật toán chính" trong khối 5, "cải tiến" trong khối 6 · chấm deck vòng 2: "có thể bỏ sót" → "sót nước tốt" · chấm deck vòng 2: hộp nét đứt ghi "bảng quá lớn", mũi tên ghi "cờ lớn"; bỏ "mạng nơ-ron" khỏi mặt trang (còn trong ghi chú diễn giả); 7-06 giữ một dòng liên kết Bài 02 · chấm deck vòng 3: "thuật toán chính", "cải tiến" cỡ 21 → 23 (16,5 px ≥ 16) · chấm deck vòng 3: mũi tên và nhãn "sót nước tốt" xám đậm #444; chỉ "không biết O" giữ cam

#### `L01-7-03` Tổng kết: câu trả lời của bài
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - "X chọn nước $V$ lớn nhất, **đôi khi thử nước khác**." (fragment)
  - "Thắng thua lùi qua $V$, **không cần biết O**." (fragment)
  - "$V$ tối ưu, nước tham lam tốt nhất, nếu:" (fragment)
  - "O cố định: giá trị đứng yên" (li) (fragment)
  - "xác suất thử $\varepsilon>0$: thử mọi nước" (li) (fragment)
  - "bước học giảm thích hợp: lấy trung bình" (li) (fragment)
  - "không dời về thăm dò: mục tiêu tham lam" (li) (fragment)
- **Số đếm (deck_lint):** n = 60 (56 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.
- **Ghi chú diễn giả (ý chính):** Câu trả lời có hai phần. Cơ chế: X giữ bảng giá trị trên các thế cờ sau nước đi, dời giá trị mỗi thế cờ về giá trị thế cờ kế tiếp trong ván, nên kết quả cuối ván lùi dần về các nước đầu. **Nguồn:** ghi chú bài giảng Bài 01, §5.1, §6.3, Tóm tắt chương; Sutton và Barto (2018), §1.5.
- **Mục tiêu học tập:** 4, 5.
- **Lý do đổi so với bản sửa 3:** thứ tự: đứng trước `L01-7-02` (chấm deck mạch 7: câu trả lời và bốn giả thiết trước, bảng so sánh sau dùng "giả thiết trên"); tiêu đề "câu trả lời của bài" · chấm deck vòng 1: "O cố định: đích đứng yên"; "lấy trung bình"; "không cần O". Câu nối "V đúng → nước tham lam tốt nhất" và hình lùi dần: không làm, trang 60/60 · chấm deck vòng 1: ghi chú diễn giả: "Học giá trị …" (chữ hoa); "giảm dần thích hợp" · chấm deck vòng 1: thứ tự mới 7-00 → 7-01 → 7-03 → 7-02 → 7-04, giữ `data-slide-id`. Ô "hội tụ, 4 giả thiết" → "hội tụ, giả thiết trên"; ghi chú diễn giả 7-02 "bốn giả thiết vừa nêu"; ghi chú 7-00 đổi thứ tự liệt kê. · độ chính xác vòng 3: trong vòng 2 mạch 7: "không cần biết O" · chấm deck vòng 2: tiêu đề "Tổng kết: câu trả lời của bài"; "Bảo đảm: $V$ tối ưu, nước tham lam tốt nhất, nếu:" (ghi chú §6.3: "các nước tham lam trở thành nước tối ưu") · chấm deck vòng 2: "đôi khi thử nước khác" lục, "Thắng thua lùi qua $V$" lam, "không cần biết O" cam · chấm deck vòng 2: "xác suất thử $\varepsilon>0$: thử mọi nước" · chấm deck vòng 2: "đích tham lam" song song "đích đứng yên"; bỏ nhãn "Kết luận:" để giữ trần 60 (lint 59) · chấm deck vòng 3: "O cố định: giá trị đứng yên"; "không dời về thăm dò: mục tiêu tham lam" (khớp 6-04, 6-07); không còn chữ "đích" trong deck

#### `L01-7-02` Tổng kết: so sánh các cách chọn nước
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  | Cách | Cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
  |---|---|---|---|---|
  | phân tích một bước | kỳ vọng theo O | luật, O | tốt nhất một bước | cần O đúng |
  | học giá trị, tham lam | dời $V$ về $V$ sau | các ván | không | sót nước tốt |
  | học giá trị, ε-tham lam | dời, trừ về thăm dò | các ván | hội tụ, giả thiết trên | bảng quá lớn |
  - hình: huy hiệu SVG nội tuyến "Khối 4 của sơ đồ"
  - hình: huy hiệu SVG nội tuyến "Khối 5 của sơ đồ"
  - hình: huy hiệu SVG nội tuyến "Khối 6 của sơ đồ"
- **Số đếm (deck_lint):** n = 60 (0 âm tiết + 0 công thức nội dòng + 60 chữ trong bảng + 0 nhãn dài); trần 60, trang có hình.
- **Ghi chú diễn giả (ý chính):** Phân tích một bước không học gì: nó tính (4.1) từ luật và cách chơi của O, nên chỉ bảo đảm nước tốt nhất ở một bước; tham lam theo giá trị của một chính sách kém không bảo đảm chính sách tốt nhất. Học giá trị bằng sai phân thời gian bỏ yêu cầu đó, dời giá trị mỗi thế cờ về giá trị thế cờ kế tiếp trong ván. **Nguồn:** ghi chú bài giảng Bài 01, §4.4, §5.4, §6.3; Sutton và Barto (2018), §1.5.
- **Mục tiêu học tập:** 3, 4, 5.
- **Lý do đổi so với bản sửa 3:** thứ tự: đứng sau `L01-7-03`; ô "hội tụ, giả thiết trên" trỏ về trang trước · chấm deck vòng 1: hàng thành "học giá trị, tham lam", "học giá trị, ε-tham lam" (một tên với sơ đồ); cột "Cập nhật"; ô "kỳ vọng theo O" thay "tính (4.1)"; "dời $V$ về $V$ sau"; giới hạn "có thể bỏ sót"; giữ "tốt nhất một bước". · chấm deck vòng 1: ghi chú diễn giả: "Học giá trị …" (chữ hoa); "giảm dần thích hợp" · chấm deck vòng 2: "dời, trừ sau thăm dò" (ngắn hơn "như trên, …", không tràn ngang) · chấm deck vòng 2: Giới hạn hàng 1 "cần O đúng" (gắn với mô hình sai L01-4-10); giữ "tốt nhất một bước" vì ghi chú chỉ bảo đảm một bước · chấm deck vòng 2: "sót nước tốt", khớp mũi tên 7-01 · chấm deck vòng 3: huy hiệu tròn SVG nhỏ 4/5/6 (lam đậm, cam, lục, chữ trắng, role="img" + title) trước ô Cách; không tính âm tiết, bảng giữ 60 · chấm deck vòng 3: "dời, trừ về thăm dò" (đề xuất "… về nước thăm dò" vượt trần 1 âm tiết)

#### `L01-7-04` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - "**Câu hỏi:**"
  - "$V=1$ ở thế cờ X vừa thắng, lợi tức từ đó là 0: vì sao khác?" (li) (fragment)
  - "Biết cách chơi của O: dùng hàng nào của bảng so sánh?" (li) (fragment)
  - "O đổi sang thắng ngay khi được: bảng $V$ cần gì để theo kịp?" (li) (fragment)
  - "Với $\varepsilon=0$, thuật toán trùng hàng nào của bảng, mất giả thiết nào?" (li) (fragment)
- **Số đếm (deck_lint):** n = 57 (54 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.
- **Ghi chú diễn giả (ý chính):** Câu một: bảng ghi phần thưởng của chuyển dẫn tới thế cờ cộng giá trị về sau, một cộng không; lợi tức từ thế cờ kết thúc không còn phần thưởng nào, nên bằng 0. Câu hai: hàng phân tích một bước; biết luật và cách chơi của O là có mô hình, nên tính được (4.1) mà không cần học từ các ván. **Nguồn:** ghi chú bài giảng Bài 01, câu hỏi ôn cuối chương, §5.1, §6.3.
- **Mục tiêu học tập:** 2, 4, 5.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: câu 1 rút gọn; câu 2 thay bằng "Biết cách chơi của O: dùng hàng nào của bảng so sánh?" (kiểm có mô hình). Nhãn loại câu: không làm · chấm deck vòng 1: ghi chú diễn giả câu hai theo câu hỏi mới: hàng phân tích một bước, có mô hình · chấm deck vòng 2: bốn câu thành danh sách đánh số 1–4 sau "Câu hỏi:"

#### `L01-7-05` Bài tập về nhà
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  | Mục | Bài tập |
  |---|---|
  | 2–4. Khái niệm | ghi chú: 01.1–01.7, 01.10, 01.11 |
  | 5. Học giá trị | 01.16 (trên lớp); ghi chú: 01.8 |
  | 6. Thăm dò | 01.13, 01.14, 01.15, 01.17, 01.18 (trên lớp), 01.19; ghi chú: 01.9 (trên lớp), 01.12 |
  - ""ghi chú": trong ghi chú bài giảng; "(trên lớp)": đã nêu trên lớp."
  - "Ghi chú bài giảng · Bài tập"
- **Số đếm (deck_lint):** n = 41 (19 âm tiết + 0 công thức nội dòng + 22 chữ trong bảng + 0 nhãn dài); trần 60.
- **Ghi chú diễn giả (ý chính):** Mỗi bài đặt ở mục cung cấp kiến thức cuối cùng nó cần. Bài 01.16 cần bảng giá trị và phép cập nhật; các bài của mục 6 cần nước ε-tham lam và quy tắc bỏ qua sau nước thăm dò. **Nguồn:** tập bài tập Bài 01.
- **Mục tiêu học tập:** cả năm.
- **Lý do đổi so với bản sửa 3:** chấm deck vòng 1: thêm dòng giải nghĩa "ghi chú" và "(trên lớp)"

#### `L01-7-06` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`.
- **Mặt trang:**
  - "Sutton, R. S. và Barto, A. G. (2018). Reinforcement Learning: An Introduction, ấn bản 2, chương 1, §3.1–3.2, §16.1, §16.5–16.6." (li)
  - "Tesauro, G. (1995). Temporal difference learning and TD-Gammon. Communications of the ACM 38(3)." (li)
  - "Mnih và cs. (2015), DQN · Silver và cs. (2016), AlphaGo · Ouyang và cs. (2022), InstructGPT." (li)
  - "Bài 02: các khái niệm này cho mọi môi trường."
- **Số đếm (deck_lint):** n = 58 (58 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60.
- **Ghi chú diễn giả (ý chính):** Chương 1 của Sutton và Barto đọc cùng bài này, đặc biệt mục 1.5 về Tic-tac-toe và Hình 1.1. Bốn bài báo là nguồn của bảng ứng dụng ở phần mở đầu; tên đầy đủ của chúng ở mục tài liệu tham khảo của ghi chú. **Nguồn:** ghi chú bài giảng Bài 01, mục tài liệu tham khảo, đoạn cuối Tóm tắt chương.
- **Mục tiêu học tập:** khung.

## 10. Danh sách hình

Quy ước chung cho mọi hình mới và hình sửa: SVG `role="img"` có `<title>` và `aria-label`; chữ trong hình là phông của deck, cỡ chữ ≥ 18 px ở khung 1280×720; mỗi nhãn ≤ 5 âm tiết (SVGLABEL5) và nằm trên phần tử nó gọi tên; hai dòng chữ của hai nhãn khác nhau cách nhau theo chiều dọc hơn 1,5 lần cỡ chữ hoặc lệch nhau theo chiều ngang hơn 2 px, để `deck_lint.py` không gộp chúng thành một nhãn dài; không vẽ công thức hay ký hiệu vào SVG (NT25): viết bằng chữ ("sau X 4", "thế cờ p", "giá trị"), ký hiệu đặt trong KaTeX ngoài hình; phần đổi được tô màu kèm chữ hay nét khác, không chỉ dựa vào màu (NT32). Bàn cờ dùng chung một kiểu: lưới 3×3, X đỏ thẫm, O xanh thẫm, ô mới đi viền đậm. Các thế cờ của ví dụ chung: $p$ có X ở ô 3, 5 và O ở ô 2, 7, 8, đến phiên X; $\tilde s_4$ thêm X ở ô 4; $q$ thêm O ở ô 1; bàn X thắng thêm X ở ô 6 (hàng 4–5–6).

Bản sửa 2 dùng các hình đã vẽ trong `img/lec-01/` (kể cả các bản `-slide.svg`); mô tả ở từng trang khớp hình đã vẽ. Mục 10.1 là hình còn phải vẽ mới, mục 10.2 là việc sửa cho người vẽ làm sau.

### 10.0 Hình ↔ trang trên deck bản cuối (đồng bộ G6, 2026-12-23)

Theo deck đã dựng; mọi hình là SVG nội tuyến từ `img/lec-01/` (`<!--svg-inline-->`), không có ảnh raster. Các mục 10.1, 10.2 là lời dặn vẽ của bản sửa 3: hình có tên ở bảng này đã vẽ xong trên deck; hình ghi "mới ở deck" không có trong bản sửa 3 (lý do ở dòng "Lý do đổi" của trang). Trang tiêu đề mạch 2–7 không có hình neo (NT-RL-18).

| Trang | Tệp hình |
|---|---|
| `L01-1-02` | `ban-co-so-o.svg` |
| `L01-1-04` | `so-do-neo-0.svg` |
| `L01-1-05` | `van-toi-p.svg` (mới ở deck) |
| `L01-1-06` | `tictactoe-four-moves.svg` |
| `L01-1-07` | `cay-tro-choi-p-slide.svg` |
| `L01-2-01` | `mot-van-tu-p.svg` |
| `L01-2-02` | `agent-environment-slide.svg` |
| `L01-2-05` | `robot-four-cells-slide.svg` (bản `-slide` của `robot-four-cells.svg` vẽ lại) |
| `L01-2-06` | `lich-su-robot.svg` |
| `L01-2-07` | `learning-signals-slide.svg` (bản `-slide` của `learning-signals.svg` vẽ lại) |
| `L01-3-01` | `delayed-reward-slide.svg` |
| `L01-3-03` | `ngoac-loi-tuc.svg` |
| `L01-3-06` | `mot-buoc-cua-van.svg` |
| `L01-3-05` | `loi-tuc-sau-x1.svg` |
| `L01-3-07` | `luat-mot-buoc.svg` |
| `L01-4-01` | `ban-co-q.svg` |
| `L01-4-04` | `lich-su-ve-q.svg` (mới ở deck) |
| `L01-4-05` | `cay-gia-tri-p.svg` |
| `L01-4-07` | `tinh-nguoc-p.svg` (mới ở deck) |
| `L01-4-08` | `chuoi-chung-minh-41.svg` (mới ở deck) |
| `L01-4-09` | `cay-tham-lam-p.svg` (mới ở deck) |
| `L01-4-10` | `cay-sigma-sai.svg` |
| `L01-4-11` | `mo-hinh-hai-cach.svg` |
| `L01-5-02` | `y-tuong-cap-nhat.svg` |
| `L01-5-03` | `cap-nhat-van-1.svg` (mới ở deck, thay `bon-the-co-sau-nuoc-di-van-1-slide.svg`) |
| `L01-5-06` | `dai-ban-chay-tay.svg` |
| `L01-5-08` | `diem-dung-x1.svg` (mới ở deck) |
| `L01-6-01` | `cot-ghep-bon-nuoc.svg` |
| `L01-6-03` | `thanh-xac-suat-epsilon.svg` |
| `L01-6-04` | `quy-tac-bo-qua.svg` |
| `L01-6-10` | `van-tong-hop.svg` |
| `L01-7-01` | `so-do-neo-slide.svg` |
| `L01-7-02` | ba huy hiệu SVG nội tuyến nhỏ "Khối 4", "Khối 5", "Khối 6" của sơ đồ neo ở cột tên phương pháp (mới ở deck, chỉ có `<title>`, không có tệp riêng) |

### 10.1 Hình mới cần vẽ (bản sửa 2, bổ sung bản sửa 3)

| Mã | Tệp | Trang | Mô tả cho người vẽ |
|---|---|---|---|
| H11 | `mot-van-tu-p.svg` | `L01-2-01` | Bốn bàn trên một hàng: thế cờ $p$ → bàn sau X 4 → thế cờ $q$ → bàn X thắng (hàng 4–5–6); quân mới mỗi bàn viền đậm. Mũi tên từ bàn 1 sang bàn 2 và từ bàn 3 sang bàn 4 nhãn "X chọn"; ngoặc dưới mũi tên từ bàn 2 sang bàn 3 nhãn "bàn cờ và O đáp". Nhãn dưới bàn 1 "thế cờ p", dưới bàn 3 "thế cờ q". |
| H14 | `ngoac-loi-tuc.svg` | `L01-3-03` | Hàng ván thắng: thế cờ $p$ → thế cờ $q$ → bàn X thắng. Mũi tên đầu nhãn "thưởng 0" (màu `term-a`). Ngoặc ngoài trùm hai mũi tên, nhãn "từ p: 0 + 1 = 1" (bản sửa 3: nhãn số thuần, quyết định 5); ngoặc trong trùm mũi tên cuối, nhãn "từ q: 1" (màu `term-b`). Dưới bàn cuối nhãn "hết thưởng: 0". |
| H15 | `loi-tuc-sau-x1.svg` | `L01-3-05` | Nhãn trên gốc "một nước, nhiều ván". Gốc bàn "X 1 từ p", ba nhánh "O 4", "O 6", "O 9", mỗi nhánh ghi nhỏ "O chọn đều"; ba lá "X 9, thắng: 1", "X 9, thắng: 1", "O thắng: 0". Dưới ba lá một dòng "trung bình: 2/3". (Bản sửa 3.) |
| H16 | `luat-mot-buoc.svg` | `L01-3-07` | Cây quyết định của một bước, đọc từ trên xuống (bản sửa 3). Gốc "đến phiên X" → mũi tên "X đặt quân" → nút thoi "X thắng?". Có → lá "thưởng 1, hết ván", ví dụ nhỏ "X 6 ở q" (nhánh này tách ra trước nước của O). Không → nút "bàn đầy?": có → lá "thưởng 0, hòa"; không → bàn viền đậm "sau nước đi" → mũi tên "O đi", nhãn phụ "ví dụ: chọn đều" → nút "O thắng hay đầy?": có → lá "thưởng 0, hết ván" (ví dụ "X 1, O 9"); không → lá "thưởng 0, đến phiên X" (ví dụ "X 4, O 1"), mũi tên cong về gốc. |
| H17 | `mo-hinh-hai-cach.svg` | `L01-4-11` | Hai khối bên trái: "mô hình" (trên), "ván đã chơi" (dưới). Mũi tên từ "mô hình" tới khối "phân tích một bước (4.1)", nhãn "có mô hình"; mũi tên từ "ván đã chơi" tới khối "học giá trị từ ván", nhãn "phi mô hình". Tên tiếng Anh (model-based, model-free) đặt dưới nhãn bằng chữ nhỏ, mỗi dòng ≤ 5 âm tiết. |
| H18 | `lich-su-robot.svg` | `L01-2-06` | Dãy bốn ô vẽ hai lần, chồng lên nhau: robot ở ô 1 (hàng trên) và ở ô 3 (hàng dưới), cả hai có bong bóng "sạch"; ngoặc bên phải gom hai robot, nhãn "cùng quan sát"; dưới robot ô 1 nhãn "chưa đi phải", dưới robot ô 3 nhãn "phải, phải"; ngoặc dưới cùng nhãn "khác lịch sử". (Bản sửa 3.) |
| H19 | `cay-sigma-sai.svg` | `L01-4-10` | Dùng lại khung cây của `cay-gia-tri-p.svg` (gốc $p$, bốn nhánh X, mỗi nhánh ba cạnh O). Bốn cạnh O mà giả thiết sai chọn (O 4 sau X 1; O 1 sau X 4, X 6, X 9) vẽ nét đậm, tới lá "X thắng: 1". Bốn lá 0 (ba lá "O thắng: 0" sau O 9 và lá X 4 → O 6) tô xám, một nhãn chung "giả thiết bỏ qua". Không ký hiệu $\hat\sigma$ trong hình (NT25). (Bản sửa 3.) |

Hình H0–H10 của bản sửa 1 đã vẽ; tên tệp dùng trên trang: `ban-co-so-o.svg`, `so-do-neo-0..6.svg`, `so-do-neo-slide.svg`, `ban-co-q.svg`, `mot-buoc-cua-van.svg`, `y-tuong-cap-nhat.svg`, `cay-gia-tri-p.svg`, `dai-ban-chay-tay.svg`, `cot-ghep-bon-nuoc.svg`, `thanh-xac-suat-epsilon.svg`, `quy-tac-bo-qua.svg`, `van-tong-hop.svg`; cùng các bản `-slide.svg` đã vẽ: `cay-tro-choi-p-slide.svg`, `agent-environment-slide.svg`, `delayed-reward-slide.svg`, `bon-the-co-sau-nuoc-di-van-1-slide.svg`.

### 10.2 Hình sửa (người vẽ làm sau)

| Tệp | Trang | Sửa |
|---|---|---|
| `ban-co-so-o.svg` | `L01-1-02` | Thêm một quân X ở ô 4 và một quân O ở ô 9, giữ chữ số các ô khác. |
| `so-do-neo-0..6.svg` | `L01-1-04`, các trang tiêu đề mạch | Thêm số 1–6 trên khối; bản 0 thêm nhãn vai trò "bài toán" (khối 1), "khái niệm" (móc chung khối 2–4), "thuật toán chính" (khối 5), "cải tiến" (khối 6). |
| `so-do-neo-slide.svg` | `L01-7-01` | Thêm số 1–6; viền đậm khối 1, 5, 6 và chú giải góc hình "viền đậm: chuỗi chính"; nhãn khối 4 tách hai dòng "Chính sách," / "giá trị, mô hình" (cách nhau hơn 1,5 cỡ chữ); dưới mỗi khối một nhãn phụ, hiện cùng fragment của khối: "chỉ biết cuối ván", "ván thành dãy", "thắng thua thành số", "giá trị: xác suất thắng", "lùi mỗi ván một nước", "thử mọi nước"; nhãn mũi tên "không biết O" (khối 4 → 5), "bỏ sót nước tốt" (5 → 6); mũi tên nét đứt "cờ lớn: bảng quá lớn" từ khối 6 tới một ô mờ "mạng nơ-ron". (Bản sửa 3: nhãn phụ, nhãn khối 4, chú giải, nhãn nét đứt.) |
| `cay-tro-choi-p-slide.svg` | `L01-1-07` | Bản sửa 3: mỗi cạnh từ nước X xuống nước O ghi "⅓"; lá ghi kết quả kèm lý do: "X thắng · 1", "O thắng · 0" (ba lá O 9), "O chặn ô 6 · 0" (lá X 4 → O 6, thay "X không thắng"); nút tầng một ghi trung bình ⅔, ⅓, ⅔, 1; nhánh X 9 tô đậm; hiện dần theo nhánh, nhánh X 1 trước, cùng fragment với dòng hiển thị; ba lá của X 1 theo thứ tự O 4, O 6, O 9. |
| `robot-four-cells.svg` | `L01-2-05` | Vẽ lại (H12; bản hiện có 49 âm tiết nhãn dài). Bản sửa 3: bên trái một bàn cờ nhỏ, nhãn "X thấy cả bàn"; bên phải dãy bốn ô, rác ở ô 4, robot ở ô 1, mũi tên "phải" từ ô 1 tới ô 4; trên ô 1–3 "sạch", trên ô 4 "bẩn"; dưới ô 1–3 "còn 3 bước", "còn 2 bước", "còn 1 bước"; dưới dãy "robot thấy một ô". |
| `learning-signals.svg` | `L01-2-07` | Vẽ lại (H13): ô "có giám sát" có cặp bàn $p$ → "nhãn: ô 9"; ô "không giám sát" có cụm điểm không nhãn; ô "tăng cường" có hai dãy ngắn từ $p$: "X 1: 0, thua" và "X 4: 0, rồi 1", dưới ô nhãn "không chỉ ô 9", đối xứng với "nhãn: ô 9" (bản sửa 3). |
| `delayed-reward-slide.svg` | `L01-3-01` | Vẽ lại hai hàng thẳng cột, chỉ chữ: hàng thắng thế cờ p → "X 4, O 1" → thế cờ q → "X 6" → X thắng, nhãn "thưởng 0", "thưởng 1", "hết ván"; hàng thua thế cờ p → "X 1, O 9" → O thắng hàng 7–8–9, nhãn "thưởng 0", "hết ván"; bỏ "S0 = p", "R1 = 0", "S1 = q", "R2 = 1" (NT25). |
| `mot-buoc-cua-van.svg` | `L01-3-06` | Đổi nhãn "S0", "S1" thành "thế cờ p", "thế cờ q" (NT25); thêm ngoặc dưới ba bàn đầu, nhãn "một bước, thưởng 0" (bản sửa 3). |
| `ban-co-q.svg` | `L01-4-01` | Thêm đường 4–5–6 nét liền; nhãn "thắng" ở ô 6, "hòa" ở ô 9. |
| `y-tuong-cap-nhat.svg` | `L01-5-02` | Sửa nhỏ, không vẽ lại (quyết định 2 của bản sửa 3). (1) Đổi thứ tự hai hàng theo thứ tự ván: hàng trên là ván 1, nhãn đầu hàng "ván 1: thua", bàn "sau X 1" → "O thắng" → ô "mục tiêu 0", mũi tên cong "dời về"; hàng dưới là ván 2, nhãn đầu hàng "ván 2: thắng", bàn "sau X 4" → "O 1" → "X 6" → bàn "sau X 6". (2) Số "1" dưới bàn "sau X 6", mũi tên "dời về" của hàng này cùng màu với số đó. (3) Ở mũi tên "O 1" của ván 2, thêm hai nhánh mảnh màu xám "O 6", "O 9", đầu mút ghi "?", một nhãn nhỏ "không cần biết O" (không ghi ký hiệu σ, NT25). |
| `dai-ban-chay-tay.svg` | `L01-5-06` | Mỗi bàn là một nhóm `<g class="fragment" data-fragment-index="k">` cùng chỉ số với hàng bảng tương ứng (bàn sau X 4: 1, thế cờ q: 2, bàn X thắng: 3, dòng "0,5 → 0,75, đổi" và mũi tên "dời về": 4). |
| `cot-ghep-bon-nuoc.svg` | `L01-6-01` | Chú thích "V sau hai ván" đổi thành "giá trị sau hai ván" (NT25); thêm nhãn "X chọn" trên nhóm ô 4. |
| `quy-tac-bo-qua.svg` | `L01-6-04` | Kéo dải tiếp "→ O 6 → hòa" sau bàn "sau X 9"; bản sửa 3: mũi tên cập nhật từ "hòa" về "sau X 9", nhãn "vẫn học", đặt cạnh mũi tên gạch "không dời"; nhãn "thắng ngay" dưới bàn "X thắng"; nhãn "O 1" trên mũi tên "sau X 4" → "thế cờ q"; không thêm số (quyết định 11). |
| `van-tong-hop.svg` | `L01-6-10` | Mũi tên "X 9" vẽ nét đứt như hình `quy-tac-bo-qua.svg`. |
| `agent-environment-slide.svg` | `L01-2-02` | Bản sửa 3: nhãn "quan sát" đổi thành "quan sát: thế cờ", "phần thưởng" thành "thưởng sau nước đi". |
| `tictactoe-four-moves.svg` | `L01-1-06` | Bản sửa 3: khung đậm cho bàn X 9; trên bàn X 6, đường dọa 7–8–9 của O vẽ cùng kiểu nét đứt với ba bàn đầu. |
| `mot-van-tu-p.svg` (H11) | `L01-2-01` | Bản sửa 3 (vẽ theo mô tả 10.1 với hai thay đổi): mũi tên thứ ba cũng nhãn "X chọn"; bàn cuối kẻ đường 4–5–6, nhãn "X 6: thắng". |
| `cay-gia-tri-p.svg` | `L01-4-05` | Bản sửa 3: mỗi cạnh O ghi "⅓"; bỏ bốn trung bình ⅔, ⅓, ⅔, 1 khỏi phần tĩnh của SVG, mỗi số là `<g class="fragment">` cùng `data-fragment-index` với hàng bảng tương ứng; lá X 4 → O 1 vẽ thành bàn $q$ thu nhỏ (đường 4–5–6 như `ban-co-q.svg`), nhãn "đã tính: 1", dưới nó một tam giác xám nét đứt, nhãn "không đi tiếp". |
| `mo-hinh-hai-cach.svg` (H17) | `L01-4-11` | Bản sửa 3: ô đích "phân tích một bước (4.1)" và "học giá trị từ ván" (đã ghi vào mô tả 10.1). |
| `bon-the-co-sau-nuoc-di-van-1-slide.svg` | `L01-5-03` | Bản sửa 3: bốn bàn đều ghi 0,5; bàn "sau X 1" thêm "→ 0,25" trong một `<g class="fragment">` cùng chỉ số với công thức hiển thị (chỉ thêm, không ẩn), như `dai-ban-chay-tay.svg`. |
| `thanh-xac-suat-epsilon.svg` | `L01-6-03` | Bản sửa 3: nhãn đoạn 0,2 đổi thành "nhánh ε, chọn đều". |

### 10.3 Hình không còn dùng

`explore-exploit.svg` (thay bằng `thanh-xac-suat-epsilon.svg`), `cap-nhat-hinh-1-1.svg` (thay bằng `quy-tac-bo-qua.svg`), `ban-co-p.svg` và `tictactoe-board.svg` (thay bằng `tictactoe-four-moves.svg` và `ban-co-so-o.svg`), `bon-the-co-sau-nuoc-di.svg`, `bon-the-co-sau-nuoc-di-slide.svg` (bản sửa 2 bỏ hình ở `L01-5-01`), `bon-the-co-sau-nuoc-di-van-1.svg` (dùng bản `-slide`), `bon-the-co-sau-nuoc-di-van-2.svg` (thay bằng `dai-ban-chay-tay.svg`), `cay-tro-choi-p.svg`, `agent-environment.svg`, `delayed-reward.svg`, `so-do-neo.svg` (dùng các bản `-slide`), `chapter-map.svg`, `control-learning.svg`, `tictactoe-search.svg`, `course-map.svg`, `rl-components.svg`, `rl-fields.svg`, `robot-manipulation.svg`, `tictactoe-learning.svg`, `tictactoe-value.svg`, `uncertainty.svg`. Các tệp ở lại thư mục; bản deck không liên kết tới chúng.

## 11. Bảng số đo mật độ (`deck_lint.py --course rl-plan --counts` trên deck bản cuối, đồng bộ G6, 2026-12-23)

Deck là nguồn chuẩn: số đo lấy trên `lecture-01-gioi-thieu-hoc-tang-cuong.html`, không đo lại storyboard. Cột: âm tiết ngoài KaTeX (a), công thức nội dòng (b), chữ trong ô bảng (c), âm tiết của nhãn hình dài hơn 5 âm tiết (d). Trang tiêu đề mạch và bìa không tính, không vào trung vị. Trần: 40 trang chữ, 30 trang có hình, 60 cho trang mục tiêu, nội dung, so sánh, tổng kết, tài liệu và đề bài tập; 50 (40 nếu có hình) cho trang "Hội tụ: …", "Ý tưởng chứng minh: …" (quyết định 1).

| Trang | Tiêu đề | a | b | c | d | n | Trần | Tình trạng |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `L01-1-01` | Bìa | | | | | | | không tính |
| `L01-1-02` | Tiên quyết và quy ước | 30 | 0 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-1-03` | Mục tiêu học tập | 57 | 0 | 0 | 0 | 57 | 60 | đạt |
| `L01-1-04` | Nội dung | 41 | 0 | 0 | 0 | 41 | 60 (hình) | đạt |
| `L01-1-05` | Bài toán: chọn nước trong Tic-tac-toe | 28 | 1 | 0 | 0 | 29 | 30 (hình) | trên mức nhắm |
| `L01-1-06` | Ví dụ: thế cờ $p$ và bốn nước | 28 | 0 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-1-07` | Ví dụ: cây trò chơi cho mỗi nước một con số | 27 | 3 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-1-08` | Cây trò chơi cần biết cách chơi của O | 26 | 0 | 13 | 0 | 39 | 40 | trên mức nhắm |
| `L01-1-09` | Ứng dụng: học từ đánh giá đến sau hành động | 0 | 0 | 40 | 0 | 40 | 40 | trên mức nhắm |
| `L01-1-10` | Vấn đề trung tâm | 32 | 0 | 0 | 0 | 32 | 40 | trên mức nhắm |
| `L01-2-00` | Tác tử, môi trường và tín hiệu học | | | | | | | không tính |
| `L01-2-01` | Một ván từ thế cờ $p$ | 26 | 0 | 0 | 0 | 26 | 30 (hình) | trên mức nhắm |
| `L01-2-02` | Vòng tương tác | 25 | 5 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-2-03` | Ví dụ: dãy tương tác của ván X 4, O 1, X 6 | 21 | 2 | 8 | 0 | 31 | 40 | trên mức nhắm |
| `L01-2-05` | Trạng thái và quan sát | 26 | 4 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-2-06` | Lịch sử | 25 | 3 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-2-07` | Ba dạng tín hiệu học: phần thưởng không chỉ ra nước đúng | 28 | 2 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-2-08` | So sánh: học có giám sát và Học tăng cường | 0 | 0 | 57 | 0 | 57 | 60 | đạt |
| `L01-2-04` | Dãy tương tác của ván thua | 38 | 2 | 0 | 0 | 40 | 40 | trên mức nhắm |
| `L01-3-00` | Phần thưởng và lợi tức | | | | | | | không tính |
| `L01-3-01` | Phần thưởng trễ: hai ván từ $p$ | 26 | 2 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-3-02` | Lợi tức (return) | 34 | 5 | 0 | 0 | 39 | 40 | trên mức nhắm |
| `L01-3-03` | Mệnh đề: hệ thức đệ quy của lợi tức | 25 | 5 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-3-04` | Ví dụ: tính lợi tức ngược | 21 | 5 | 6 | 0 | 32 | 40 | trên mức nhắm |
| `L01-3-06` | Thế cờ sau nước đi (afterstate) | 28 | 2 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-3-05` | Giả thuyết phần thưởng (reward hypothesis) | 21 | 2 | 0 | 0 | 23 | 30 (hình) | trên mức nhắm |
| `L01-3-07` | Bài toán Tic-tac-toe: luật một bước và mục tiêu | 26 | 3 | 0 | 0 | 29 | 30 (hình) | trên mức nhắm |
| `L01-3-08` | Lợi tức sau nước thắng | 34 | 6 | 0 | 0 | 40 | 40 | trên mức nhắm |
| `L01-4-00` | Chính sách, hàm giá trị và mô hình | | | | | | | không tính |
| `L01-4-01` | Hai cách chọn nước trên thế cờ $q$ | 20 | 2 | 8 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-4-02` | Chính sách (policy) | 24 | 4 | 0 | 0 | 28 | 40 | đạt |
| `L01-4-03` | Hàm giá trị (value function) | 35 | 3 | 0 | 0 | 38 | 40 | trên mức nhắm |
| `L01-4-04` | Mệnh đề 01.14: giá trị ghi theo thế cờ để tra lại | 23 | 4 | 0 | 0 | 27 | 30 (hình) | trên mức nhắm |
| `L01-4-05` | Ví dụ: tra giá trị thay vì đi hết cây ở $p$ | 21 | 3 | 4 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-4-06` | Mệnh đề 01.16: phân tích một bước (4.1) | 39 | 1 | 0 | 0 | 40 | 40 | trên mức nhắm |
| `L01-4-07` | Mệnh đề 01.16 (tiếp): giá trị của thế cờ | 24 | 5 | 0 | 0 | 29 | 30 (hình) | trên mức nhắm |
| `L01-4-08` | Ý tưởng chứng minh: phân tích một bước | 20 | 3 | 0 | 0 | 23 | 40 (hình) (Hội tụ / Ý tưởng chứng minh) | trên mức nhắm |
| `L01-4-09` | Nước tham lam | 29 | 1 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-4-10` | Ví dụ: (4.1) ở $p$ với giả thiết sai về O | 20 | 2 | 6 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-4-11` | Mô hình (model) của môi trường | 24 | 2 | 0 | 0 | 26 | 30 (hình) | trên mức nhắm |
| `L01-4-12` | Giá trị khi chưa biết đối thủ | 34 | 3 | 0 | 0 | 37 | 40 | trên mức nhắm |
| `L01-5-00` | Học giá trị thế cờ bằng sai phân thời gian | | | | | | | không tính |
| `L01-5-01` | Bảng giá trị trên thế cờ sau nước đi và khởi tạo | 34 | 4 | 0 | 0 | 38 | 40 | trên mức nhắm |
| `L01-5-02` | Ý tưởng: dời giá trị về thế cờ sau | 21 | 0 | 0 | 0 | 21 | 30 (hình) | trên mức nhắm |
| `L01-5-03` | Ví dụ: cập nhật sau ván thua | 27 | 3 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-5-04` | Phép cập nhật sai phân thời gian (temporal difference) | 35 | 4 | 0 | 0 | 39 | 40 | trên mức nhắm |
| `L01-5-05` | Thuật toán: học giá trị thế cờ | 22 | 4 | 0 | 0 | 26 | 40 | đạt |
| `L01-5-05b` | Thuật toán: học giá trị thế cờ, ba hàm con | 0 | 0 | 0 | 0 | 0 | 40 | đạt |
| `L01-5-06` | Chạy tay: ván thứ hai từ $p$ | 5 | 2 | 23 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-5-07` | Cài đặt: học giá trị thế cờ | 38 | 1 | 0 | 0 | 39 | 40 | trên mức nhắm |
| `L01-5-08` | Hội tụ: điểm dừng, độ chệch, phương sai, chi phí | 38 | 2 | 0 | 0 | 40 | 40 (hình) (Hội tụ / Ý tưởng chứng minh) | ngoại lệ có duyệt (quyết định 1) |
| `L01-5-10` | Nước đầu tiên của ván thứ ba | 34 | 0 | 5 | 0 | 39 | 40 | trên mức nhắm |
| `L01-5-11` | Bài tập: đối xứng của bàn cờ (Bài tập 01.16) | 59 | 0 | 0 | 0 | 59 | 60 | đạt |
| `L01-6-00` | Thăm dò bằng nước $\varepsilon$-tham lam | | | | | | | không tính |
| `L01-6-01` | Giới hạn của nước luôn tham lam | 28 | 1 | 0 | 0 | 29 | 30 (hình) | trên mức nhắm |
| `L01-6-02` | Khai thác và thăm dò | 19 | 1 | 20 | 0 | 40 | 40 | trên mức nhắm |
| `L01-6-03` | Nước $\varepsilon$-tham lam | 27 | 3 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-6-04` | Nước thăm dò không làm mục tiêu | 24 | 1 | 0 | 0 | 25 | 30 (hình) | trên mức nhắm |
| `L01-6-05` | Thuật toán: học giá trị với nước $\varepsilon$-tham lam | 20 | 2 | 0 | 0 | 22 | 40 | đạt |
| `L01-6-06` | Chạy tay: một ván thăm dò từ $p$, $\alpha=0{,}5$, $\varepsilon=0{,}2$ | 10 | 0 | 30 | 0 | 40 | 40 | trên mức nhắm |
| `L01-6-07` | Hội tụ: $V$ tới xác suất thắng tối ưu khi đủ bốn giả thiết | 0 | 0 | 48 | 0 | 48 | 50 (Hội tụ / Ý tưởng chứng minh) | ngoại lệ có duyệt (quyết định 1) |
| `L01-6-08` | Xác suất thử ô 9 | 35 | 5 | 0 | 0 | 40 | 40 | trên mức nhắm |
| `L01-6-09` | Bài tập: học cả từ nước thăm dò (Bài tập 01.18) | 50 | 3 | 0 | 0 | 53 | 60 | đạt |
| `L01-6-10` | Bài tập tổng hợp: nước thăm dò giữa ván (Bài tập 01.9) | 53 | 3 | 3 | 0 | 59 | 60 (hình) | đạt |
| `L01-6-11` | Bài tập tổng hợp: lời giải | 21 | 2 | 17 | 0 | 40 | 40 | trên mức nhắm |
| `L01-7-00` | Tổng kết | | | | | | | không tính |
| `L01-7-01` | Tổng kết: sơ đồ của bài | 19 | 0 | 0 | 0 | 19 | 60 (hình) | đạt |
| `L01-7-03` | Tổng kết: câu trả lời của bài | 56 | 4 | 0 | 0 | 60 | 60 | đạt |
| `L01-7-02` | Tổng kết: so sánh các cách chọn nước | 0 | 0 | 60 | 0 | 60 | 60 (hình) | đạt |
| `L01-7-04` | Tổng kết: câu hỏi tự kiểm tra | 54 | 3 | 0 | 0 | 57 | 60 | đạt |
| `L01-7-05` | Bài tập về nhà | 19 | 0 | 22 | 0 | 41 | 60 | đạt |
| `L01-7-06` | Tài liệu tham khảo | 58 | 0 | 0 | 0 | 58 | 60 | đạt |

Tổng: 72 trang, 65 trang nội dung được đếm; trung vị 30 (DECKMED30: ≤ 30); trang có hình 33, trung vị 29 (theo `deck_lint`); công thức nội dòng trung vị 2; lớn nhất 60; nhỏ nhất 0. Phát hiện của `deck_lint`: 7 (hai trang ngoại lệ dưới đây và năm NOTECOPY ở `L01-1-03`, `L01-1-04`: mục tiêu và mục lục trùng tên mạch của ghi chú, giữ). Cần người rà: FORMLEG ở `L01-2-04`, `L01-4-02` (dòng hiển thị là dãy và thay số, không có thành phần cần chú giải). Trang có hình trên mức nhắm 20 nhưng dưới trần 30 được giữ vì hình đã thay phần chữ nó mang (NT30).

**Ngoại lệ trần (quyết định 1).** `deck_lint.py` chưa biết trần của trang "Hội tụ: …" và báo vượt ở các trang sau; khi rà, coi là ngoại lệ đã duyệt, không cắt chữ:
- `L01-5-08` Hội tụ: điểm dừng, độ chệch, phương sai, chi phí: n = 40, trần 40 theo quyết định 1 (trần thường 30; `deck_lint` báo FIG30).
- `L01-6-07` Hội tụ: $V$ tới xác suất thắng tối ưu khi đủ bốn giả thiết: n = 48, trần 50 theo quyết định 1 (trần thường 40; `deck_lint` báo SYLL40).
- `L01-4-08` Ý tưởng chứng minh: n = 23, nay dưới cả trần 30, không còn là ngoại lệ.
- `L01-5-09` của bản sửa 3 không còn: gộp vào `L01-5-08`.

## 12. Tổng số trang và đánh số lại

- **Tổng (bản sửa 2):** 72 trang, đúng trần 72 của NT-RL-14: mạch 1: 10, mạch 2: 9, mạch 3: 9, mạch 4: 13, mạch 5: 12, mạch 6: 12, mạch 7: 7. Thời lượng 14 + 15 + 14 + 25 + 24 + 20 + 8 = 120 phút. Nếu listing `L01-5-05` phải tách hai trang, gộp `L01-5-08` và `L01-5-09` thành một trang đánh giá (quyết định 1); tổng vẫn 72.
- **Đồng bộ G6 với deck bản cuối (2026-12-23, cả bảy mạch):** tổng vẫn 72 trang, số trang mỗi mạch không đổi. Thứ tự trên deck khác bản sửa 3 ở ba chỗ, `data-slide-id` giữ nguyên: `L01-2-04` dời về cuối mạch 2 (sau `L01-2-08`); `L01-3-06` đứng trước `L01-3-05`; mạch 5 thêm `L01-5-05b` (listing tách hai trang) và bỏ `L01-5-09` (gộp vào `L01-5-08` "Hội tụ: …"), theo phương án dự phòng của quyết định 1. Mạch 7 (deck bản cuối): `L01-7-03` (câu trả lời của bài) đứng trước `L01-7-02` (bảng so sánh). Mạch 6 giữ thứ tự. Trang tiêu đề mạch 2–7 theo NT-RL-18: không dòng dẫn, không hình neo.
- **Bản sửa 3:** tổng vẫn 72 trang, phân bố mạch không đổi. Đánh số lại trong mạch 3 (câu hỏi ra cuối mạch, quyết định 5): `3-05` (Lợi tức sau nước thắng) → `3-08`, `3-06` (Giả thuyết phần thưởng) → `3-05`, `3-07` (Thế cờ sau nước đi) → `3-06`, `3-08` (Bài toán Tic-tac-toe) → `3-07`. Báo cáo mạch 3 vòng 2 dùng số cũ; bảng 13.6 ghi số mới. Đổi tiêu đề: `L01-1-07`, `L01-2-07`, `L01-3-00` (dòng dẫn), `L01-4-04`, `L01-4-05`, `L01-4-06`, `L01-4-10`, `L01-5-01`, `L01-5-08`, `L01-5-09`; bảng mục 11 sinh lại theo tiêu đề mới. Quy ước nhãn: mỗi mạch có đúng một trang câu hỏi nhanh (`data-buoc="cau-hoi"` hoặc câu hỏi trong trang vận dụng, quyết định 4); nhãn "**Câu hỏi:**" trên trang "Bài tập: …" chỉ đánh dấu đề, không phải câu hỏi nhanh thứ hai.
- **Thêm ở bản sửa 2:** `L01-5-07` "Cài đặt: học giá trị thế cờ" (`data-buoc="cai-dat"`, quyết định 1).
- **Đánh số lại ở bản sửa 2 (bản sửa 1 → bản sửa 2):** `5-07` → `5-08`, `5-08` → `5-09`, `5-09` → `5-10`, `5-10` → `5-11`; `7-02` (vấn đề trung tâm) ↔ `7-03` (bảng so sánh): bảng đứng trước kết luận. Chín báo cáo chấm và cổng NT vòng 2 dùng số của bản sửa 1; bảng 13.4 ghi số của báo cáo, kèm số mới khi khác.
- **Bản sửa 1 (giữ để tra):** bỏ `L01-4-09` cũ (đổi cách mã hóa), `L01-6-03` cũ (khi nào cần thăm dò), `L01-5-07` cũ (cài đặt, nay thêm lại); thêm `L01-2-06`, `L01-4-07`, hai trang đánh giá; đánh số lại `1-09` ↔ `1-10`, `2-06` → `2-07`, `2-07` → `2-08`, `4-07` → `4-08`, `4-08` → `4-09`, `5-08` → `5-07` và `5-08`, `6-04` … `6-12` → `6-03` … `6-11`.

## 13. Xử lý từng mục của hai báo cáo và quyết định của điều phối viên

### 13.1 Báo cáo cổng NT (`cong-nt-storyboard.md`)

| Mức | Trang (cũ → mới) | Mục | Xử lý |
|---|---|---|---|
| chặn | toàn storyboard | số đếm sai hệ thống | đã sửa: số đo bằng script theo `deck_lint.py` ở mọi trang (mục 11); 0 trang vượt trần, trung vị 30 |
| chặn | `1-02` | FIG30, INLINEREL, LINE20 | đã sửa: hai công thức kỳ vọng thành một dòng hiển thị; hình H0 không nhãn dài; 30/30 |
| chặn | `1-05` | FIG30, nhãn "Giới hạn:" | đã sửa: bỏ hình, ba dòng có nhãn được phép; 30/40 |
| chặn | `1-08` | SYLL40 | đã sửa: dòng số ván bỏ khỏi mặt trang và ghi chú diễn giả; giới hạn mới "O có thể đổi cách chơi"; 33/40 |
| chặn | `4-11` | mật độ, TB11, PARA2 | đã sửa: một định nghĩa và bảng `Cách làm | Loại`; bỏ "lập kế hoạch"; 30/40 |
| chặn | `6-12` → `6-11` | trần 40 | đã sửa: (a) một dòng, ô ≤ 4 chữ; 39/40 |
| chặn | `7-02` | mật độ, LINE20 | đã sửa: ba câu, mỗi câu ≤ 20 âm tiết; 59/60 |
| chặn | `7-03` | mật độ | đã sửa: ô ≤ 4 chữ, công thức ngắn; 54/60 |
| chặn | `7-04` | trần 40 | đã sửa: ba câu ngắn, mở bằng "Câu hỏi:"; 29/40 |
| nghiêm trọng | 30 trang vượt trần | NT17 | đã sửa: mọi trang dưới trần (mục 11), bằng hình hoặc bảng thay chữ, bỏ câu lặp, tách trang (`2-06`, `4-07`, `5-07`/`5-08`); không ý nào bị đẩy sang ghi chú diễn giả |
| nghiêm trọng | `3-02`, `4-03` | NT31 thiếu nhãn số hạng | đã sửa: `\underbrace` (1)(2), chú giải, dòng thay số, "Trực quan." |
| nghiêm trọng | các dòng "Lời giải:" và `3-01`, `3-02`, `4-09`, `4-10`, `4-11`, `6-02`, `6-11` cũ | PARA2 | đã sửa: mỗi dòng một câu; lời giải dạng "(B), …" một câu; script không báo PARA2 trên trang nào (trang tài liệu: `<li>`) |
| trung bình | `1-03`, bảng NT34 | thiếu mục tiêu 2 của ghi chú | đã sửa theo quyết định: deck giữ 5 dòng (NT-RL-13), dòng 1 gộp mục tiêu 1, 2 của ghi chú; bảng NT34 có đủ 6 mục tiêu với trang và bài tập |
| trung bình | `1-04` | thiếu "1. Mở đầu" | đã sửa |
| trung bình | `4-09` cũ | lộ đáp số 01.6(b) | đã sửa: bỏ trang; một dòng kết quả mã hóa $(1,0,-1)$ ở `4-09` mới, không có cột $(1,0,0)$ |
| trung bình | `5-10`, `6-10` → `6-09`, `6-11` → `6-10` | đề lệch `exercises.md` | đã sửa: `5-10` nêu đề 01.16, `6-09` nêu đề 01.17, khớp bản G3; bài tổng hợp ghi "Bài tập 01.9"; "minh họa" (bị cấm) viết thành "xảy ra ở thế cờ $p$" |
| trung bình | `6-11` → `6-10`, `6-07` → `6-06` | số không có trên trang | đã sửa: bảng $V$ ngay trên hai trang |
| trung bình | `1-05`, `5-05`, `5-08`, `6-08` → `6-07` | nhãn ngoài danh sách | đã sửa: "Lưu ý:", "Đầu ra:", "Bảo đảm:"; bỏ "Chi phí:", "Bộ nhớ:", "Hội tụ:", "Bước học cố định:" |
| trung bình | `5-06`, `6-07`, `6-11`, `6-12` cũ | tiếng Việt trong `\text{}` | đã sửa: ô bảng viết "thế cờ trước", "thế cờ đầu" bằng chữ; listing dùng `<sub>` trong `<pre>` |
| trung bình | `7-01` | công thức trong SVG | đã sửa: H1 bản chữ, không công thức, không $\sigma$ |
| trung bình | tiêu đề trang câu hỏi, `6-03` cũ | tiêu đề dạng câu hỏi | đã sửa: tiêu đề cụm danh từ ("Vị trí nước của O trong dãy tương tác", "Lợi tức sau nước thắng", "Nước đầu tiên của ván thứ ba", "Xác suất thử ô 9") |
| trung bình | nhiều trang | > 4 ký hiệu nội dòng, > 1 phần tử mới | đã sửa: script không báo INLINE>4; `2-05`/`2-06` tách, `3-07` dùng hình H3, `4-11` một định nghĩa |
| trung bình | nhiều trang | INLINEREL | đã sửa: các đẳng thức nhiều quan hệ thành công thức hiển thị hoặc ô bảng; script không báo |
| trung bình | `2-07`, `3-08`, `4-01`, `5-06`, `6-07` cũ | CELL6 | đã sửa: ô ≤ 6 chữ; chỉ `7-05` còn ô dài, trang bài tập về nhà được miễn |
| trung bình | toàn deck | tên tiếng Anh lần đầu | đã sửa: bảng thuật ngữ mục 1 ghi trang lần đầu; tiếng Anh đặt ở tiêu đề hoặc dòng định nghĩa (return, policy, value function, model, afterstate, temporal difference, step size, exploitation, exploration, ε-greedy, symmetry) |
| trung bình | `4-09` → `4-09`, `6-01`, `7-03` | NT9 nhắc ký hiệu | đã sửa: "theo $V$", "$\sigma$ của O", chữ thay ký hiệu ở chỗ xa định nghĩa |
| trung bình | khung storyboard | thiếu loại NT30, bảng ký hiệu | đã sửa: mỗi trang có dòng "Loại (NT30), phần tử mới, ý chính"; mục 1 có bảng ký hiệu, thuật ngữ và màu |
| trung bình | dòng dẫn `2-00`, `3-00`, `4-00`, `5-00` | NT12 | đã sửa: mỗi dòng dẫn một câu trần thuật có lý do, không lặp khuôn |
| trung bình | 10 trang | TB13 dấu chấm phẩy | đã sửa: tách thành dòng riêng |
| nhẹ | mạch 5 | vòng đầy đủ thay vòng rút gọn | đã sửa: ghi "vòng rút gọn", bỏ trang cài đặt |
| nhẹ | `1-08` ghi chú diễn giả | số ván sai | đã sửa: câu số ván bỏ khỏi trang |
| nhẹ | `6-01` | "các ván thua" | đã sửa: "các ván X không thắng" |
| nhẹ | `6-12` → `6-11` ghi chú diễn giả | "dời về 0,75" | đã sửa: "dời về phía mục tiêu 0,75, được 0,625" |
| nhẹ | `4-03` | thiếu đối số $(q)$ | đã sửa |
| nhẹ | `1-02` | $P$ thay $\Pr$; thiếu "độc lập" | đã sửa |
| nhẹ | `4-04`, `4-06` | bỏ vế giả thiết, kết luận | đã sửa: `4-04` có vế thế cờ kết thúc; `4-06` có "chưa kết thúc" trong giả thiết |
| nhẹ | `5-04`, `6-04` cũ, `4-06` | nhãn > 6 âm tiết | đã sửa: nhãn (3) "mục tiêu, gồm phần thưởng"; nhãn ε "tham lam", "chọn đều" |
| nhẹ | `4-06`, `5-04`, `7-03`, `4-12`, `4-07` | số hiệu công thức | đã sửa: "(4.1)", "(4.2)", "(5.1)" viết trong dòng chữ dẫn công thức; `7-03` dùng công thức ngắn thay số hiệu |
| nhẹ | `1-04` ghi chú diễn giả | "bốn khối giữa" | đã sửa: "ba khối giữa" |
| nhẹ | ghi chú diễn giả `1-03`, `1-04`, `7-01`, `7-05`; `6-11` | dẫn dàn ý, thời lượng | đã sửa |
| nhẹ | `5-10`, `6-10`, `6-11` cũ | thiếu "Gợi ý:" | đã sửa: `5-10`, `6-09`, `6-10` có câu "Gợi ý:" trong ghi chú diễn giả |
| nhẹ | `7-05` | thiếu "(trên lớp)"; 01.19 ở Tổng kết | đã sửa: bảng khớp `exercises.md` G3 |
| nhẹ | `7-04` | "nêu kết quả đã dùng" | đã sửa |
| nhẹ | `6-06`, `6-10` cũ | "Giống thuật toán của mạch 5" | đã sửa: "Giống Thuật toán 01.20" |
| nhẹ | `1-08` | phương án không có hiểu nhầm | đã sửa: câu hỏi một kết quả cụ thể (0), không phương án |
| nhẹ | `5-05` | lời gọi khác ghi chú | không sửa: đối số "không có" tương đương dòng 1 của ghi chú; ghi lý do ở trang |
| nhẹ | `5-09` | trùng câu đầu 01.8(a) | không sửa: cổng đề nghị giữ (NT33) |

### 13.2 Báo cáo chấm vòng 1 (`nhan-xet-claude-storyboard-toan-bai-2026-12-23-vong1.md`) và quyết định trong `review-log.md`

| Mục | Trang (cũ → mới) | Xử lý |
|---|---|---|
| Đ1 nguồn ứng dụng; mạch 1 kết bằng ứng dụng | `1-09`, `1-10` | đã sửa: nguồn (tác giả, năm) trên bảng ứng dụng `1-09`; vấn đề trung tâm `1-10` đặt sau |
| Đ2 dòng dẫn thiếu lý do | `2-00`, `4-00` | đã sửa |
| Đ4 đường tính ba số mỗi hàng | `4-05` | đã sửa: cây giá trị H5 và bảng `Nước | Tính | Giá trị` |
| Đ7 lý do thế cờ sau nước đi, khởi tạo $1=1+0$ | `5-01` | đã sửa: hai dòng trên mặt trang, mũi tên "O chọn" |
| Đ8 $R_{t+1}$ trong (5.1) | `5-04` | đã sửa: nhãn (3) "mục tiêu, gồm phần thưởng"; "Trực quan." trung bình có trọng số |
| Đ9 vai của $\tilde s$ | `5-05` | đã sửa: chú thích ▷ ở dòng cập nhật |
| Đ10 dải bàn chạy tay | `5-06` | đã sửa: H6 |
| Đ11 điểm dừng, độ chệch | `5-08` → `5-07`, `5-08` | đã sửa: "Bảo đảm:", "Lưu ý:" trên hai trang |
| Đ12 bài tập nhắc kết quả chưa học | `5-10` | đã sửa: đề Bài tập 01.16; 01.15 sang mạch 6 ở `7-05` |
| Đ13 biểu đồ cột ghép, bỏ trang | `6-01`, `6-03` cũ | đã sửa: H7, bỏ trang |
| Đ14 thanh xác suất | `6-04` → `6-03` | đã sửa: H8 |
| Đ15 lý do quy tắc bỏ qua, hình a–g | `6-05` → `6-04` | đã sửa theo phương án A: H9 trên ví dụ chung, lý do trên mặt trang |
| Đ16 chạy tay không gặp lần bỏ qua | `6-07` → `6-06` | đã sửa theo phương án A: giữ ván X 9, O 1, X 6; lần bỏ qua có ở `6-04` và bài tổng hợp; không thêm hàng |
| Đ17 bảng giả thiết | `6-08` → `6-07` | đã sửa: bảng `Giả thiết | Nếu thiếu`; trần 40 vì tiêu đề "Hội tụ: …" không thuộc danh sách 60 |
| hình "một bước của ván" | `3-07` | đã sửa: H3 |
| `1-08` giới hạn số ván | `1-08` | đã sửa |
| `4-09` cũ đổi cách mã hóa | `4-09` cũ | đã sửa theo quyết định (TB25): bỏ trang, một dòng kết quả ở `4-09` mới |
| `4-06` thay số cho (4.2) | `4-06`, `4-07` | đã sửa: trang (4.2) riêng có dòng thay số $\tfrac23$ |
| `4-04` "Ý tưởng chứng minh." | `4-04` | đã sửa |
| `2-03`, `3-04` câu hỏi trước trang vận dụng | `2-04`, `3-05` | đã sửa: dòng nối "Phương án (B) thấy trên dãy:", "Tính ngược từ $G_T=0$, như phương án (B):" ("Đáp án" bị cấm nên dùng "Phương án") |
| `6-11` thiếu đối số | `6-11` → `6-10` | đã sửa: "gọi CHƠI-MỘT-VÁN($p$, thế cờ đầu)" bằng chữ (NT26) |
| sơ đồ neo ở Tổng kết | `7-01` | đã sửa theo quyết định: giữ sáu khối, tô chuỗi bài toán, học giá trị, thăm dò |
| mục 5: nhãn, trần hình, trần bài tập, phần tử mới, ký hiệu nội dòng, ghi chú diễn giả mang ý thiếu, tiếng Anh | nhiều trang | đã sửa toàn bộ; trần trang bài tập theo `deck_lint` (60 khi không có "Lời giải:", 40 khi có); ghi chú diễn giả chỉ giải thích ý đã có trên mặt trang (đã bỏ TD-Gammon mạng nơ-ron, chi phí theo ε, câu "Khi O đổi cách chơi …") |
| `GIÁ-TRỊ-BAN-ĐẦU` không gắn tính chất | `5-01`, `5-05` | đã sửa: dòng khởi tạo $1+0=1$ ở `5-01` |
| Câu hỏi cho tác giả 1–4 | — | đã theo trả lời của điều phối viên trong `review-log.md` |

### 13.3 Đề xuất và ghi chú còn mở (bản sửa 1, cập nhật ở bản sửa 2)

- **NT3, đề xuất sửa ghi chú:** ghi chú viết $\tilde s_{\text{đầu}}$ ở Bài tập 01.9 (tiếng Việt trong `\text{}`); deck viết "thế cờ đầu" bằng chữ (NT26) và chỉ dùng tên này cho bài đó ($s_0$ ở `L01-5-05` là "thế cờ xuất phát"). Đề xuất ghi chú đổi thành $\tilde s_0$; chờ tác giả.
- **NT-RL-15(b):** trần 50 của trang lời giải bài tổng hợp không dùng; `6-11` ở trần 40 của `deck_lint` (39).
- **Trung vị 30** đúng bằng ngưỡng DECKMED30: người dựng deck không thêm chữ trên mặt trang so với storyboard; nếu cần thêm, bớt ở trang khác trong cùng mạch.
- **Giới hạn của script:** chữ trong các hình mới H11, H14–H17 và các hình sửa ở mục 10.2 tính theo đặc tả (nhãn ≤ 5 âm tiết, 0 nhãn dài); khi hình được vẽ, chạy lại `deck_lint.py` trên deck để đo thật.

### 13.4 Bản sửa 2: xử lý chín báo cáo chấm, cổng NT vòng 2 và 15 quyết định

Mã: **Q** quyết định của điều phối viên; **C2** cổng NT vòng 2 (N nghiêm trọng, T trung bình, L nhẹ); **TB** báo cáo toàn bài vòng 2 (Đ-A … Đ-I và góp ý theo trang); **M1** … **M7** báo cáo mạch 1 … 7 vòng 1. Số trang theo báo cáo (bản sửa 1); số mới ghi sau "→" khi khác. Chi tiết từng trang ở trường "Lý do, mục tiêu, liên kết, quyết định" (đoạn "Bản sửa 2:").

| Mã | Trang | Xử lý |
|---|---|---|
| Q1 | `5-07` (mới) | đã làm: trang "Cài đặt" `data-buoc="cai-dat"`, bốn điểm (khóa, khởi tạo khi gặp lần đầu, thế cờ kết thúc không cập nhật, phá hòa và hạt giống cố định), không mã; 72 trang; phương án gộp `5-08`/`5-09` nếu listing tách |
| Q2 | `1-10` | giữ câu trả lời từng phần ở ghi chú diễn giả, viết lại không dùng "Mạch k" |
| Q3 | `1-03`, `1-04`, `1-09` | trang Mục tiêu, Nội dung miễn trần 4 mục; `1-09` giữ tiêu đề "Ứng dụng: …" vì không cần cột "đánh giá đến khi" (40/40) |
| Q4 | `2-05` | hình robot là dòng kết quả vẽ thành hình, không số mới |
| Q5 | `2-03`, `2-04`, `2-05` | mặt trang viết "người chơi O" cạnh $O_t$; ký hiệu ghi chú giữ |
| Q6 | `3-05` → `3-04`/`3-05` | fragment theo thứ tự tính ngược; hình `mot-buoc-cua-van.svg` bốn bàn như đã vẽ |
| Q7 | `4-09`, `3-06` | bỏ dòng đổi mã hóa khỏi deck; ghi chú giữ Ví dụ 01.8 |
| Q8 | `4-04` | không hình lịch sử |
| Q9 | `5-03`, `5-04` | giữ $\alpha=0{,}5$; giá trị cũ `\tC`, bước học `\tD`, mục tiêu `\tB`, dòng có nhãn "mục tiêu:", "sai số:" |
| Q10 | `5-07` → `5-08` | dòng định tính "mục tiêu $V(\tilde s')$ có thể là ước lượng: chệch"; không lấy số từ lời giải bài tập |
| Q11 | `6-04`, `6-09` | `6-04` không số; `6-09` thành Bài tập 01.18, đề khớp `exercises.md` a4ee3a0 (Bài tập 01.17 vào bảng `7-05`) |
| Q12 | `6-03` | "$\mathcal A(s)$ là tập ô trống" trong câu dẫn định nghĩa |
| Q13 | `4-08`, `6-07` | giữ ≤ 40 (40 và 38), không cần ngoại lệ |
| Q14 | `7-01`, `7-02` | trần 60 cho "Tổng kết: …" có hình; bảng `7-02` viết bằng lời, không ký hiệu trong ô |
| Q15 | `6-06`, `7-02` → `7-03` | xem C2-N1, C2-N2 |
| C2-N1 | `6-06` | đã sửa: hàm chọn nước gọi trên "sau X 9, O 1" (X ở ô 3, 5, 9; O ở ô 1, 2, 7, 8), không phải $q$; X 6 thắng bằng 3–6–9 |
| C2-N2 | `7-02` → `7-03` | đã sửa: "Bảo đảm:" nêu đủ O cố định, $\varepsilon>0$ giữ nguyên, bước học giảm dần, không cập nhật sau nước thăm dò |
| C2-T1 | `4-06` | đã sửa: dòng "Giả thiết: như Mệnh đề 01.14, $s$ chưa kết thúc"; Mệnh đề 01.14 (`4-04`) nêu đủ ba giả thiết |
| C2-T2 | `5-07` → `5-08` | đã sửa: nhãn "Nhận xét." thay "Bảo đảm:"; ba dòng dựa trên (5.1), ghi chú §5.1 và câu hỏi tự kiểm tra 1 của §5; đề xuất bổ sung ghi chú ở 13.5 (NT3) |
| C2-T3 | trang tiêu đề mạch 2–7; ghi chú `1-02`, `1-03`, `1-10`, `3-07`, `4-05`, `4-08`, `4-09`, `6-01`, `7-02`, `7-05`, `7-06` | đã sửa: không ghi chú diễn giả nào còn "Mạch này", "Đầu ra là", "ở mạch k" hay "Mạch k" (kiểm bằng `grep`) |
| C2-T4 | `5-05`, `6-10`, `6-11` | đã sửa: "thế cờ xuất phát $s_0$" ở `5-05`; "thế cờ đầu" chỉ cho Bài tập 01.9 |
| C2-T5 | H3, H7 | ghi vào mục 10.2: "S0", "S1" → "thế cờ p", "thế cờ q"; "V sau hai ván" → "giá trị sau hai ván" |
| C2-T6 | ghi chú `6-03`, `4-02` | đã sửa: bỏ câu "20 lần" (chi phí lên mặt trang `6-08`), bỏ câu "chính sách cùng luật …" |
| C2-T7 | `1-06`, `1-07`, `2-02`, `3-01`, `7-01` | `1-06`, `1-07`, `2-02`, `7-01` dùng hình đã vẽ không nhãn dài (bản `-slide` hoặc bản vẽ lại); `3-01`, `2-05`, `2-07` cần vẽ lại, ghi ở mục 10.2 |
| C2-L1 | `1-02` | đã sửa: một dòng "Nhắc lại:", một dòng "Ký hiệu:" |
| C2-L2 | `1-08` | đã sửa: bỏ "Lưu ý:", ý "O đổi cách chơi" ở tiêu đề, câu hỏi và bảng lời giải |
| C2-L3 | `5-10` → `5-11`, `6-09` | đã sửa: "Câu hỏi:" chỉ gắn câu (a); dữ kiện không nhãn hoặc "Giả thiết:" |
| C2-L4 | `5-03` | đã sửa: "Bước học (step size) $\alpha=0{,}5$: dời nửa đường." |
| C2-L5 | `7-05` | đã sửa: 01.9 (trên lớp), 01.16 (trên lớp), 01.18 (trên lớp) |
| C2-L6 | `6-10` | đã sửa: "Đầu vào: Thuật toán 01.23, …" |
| C2-L7 | `1-05` | đã sửa: "cách chọn nước có xác suất thắng cao nhất" |
| C2-L8 | `3-07` | đã sửa: $\sigma$ chuyển sang `3-08` |
| TB Đ-A | `6-06` | đã sửa (C2-N1); hàng cập nhật ghi "0,5 → 0,75, đổi", bảng $V$ đổi ô 9; dòng "chưa có cặp trước" ở ghi chú diễn giả để giữ trần 40 |
| TB Đ-B | `5-07` → `5-08` | đã sửa: tiêu đề "Đánh giá: điểm dừng, độ chệch và phương sai"; ví dụ 0,25 gắn với phương sai |
| TB Đ-C | `5-01` | đã sửa: công thức $V=\tA{1}+\tB{0}=1$ có nhãn "(1) thưởng · (2) giá trị sau" |
| TB Đ-D | `6-04` | không sửa: quyết định 11 (không số) |
| TB Đ-E | `5-02` | đã sửa: dòng "Kết quả cuối ván truyền ngược qua mỗi lần dời." |
| TB Đ-F | `4-05` | đã sửa: màu `\tA` cho 0, `\tB` cho tổng ba lá |
| TB Đ-G | `4-09` | đã sửa: "Ở $p$: $a^*=9$." thay dòng mã hóa |
| TB Đ-H | `7-02` → `7-03` | đã sửa (C2-N2) |
| TB Đ-I | `5-07` (mới) | đã sửa (Q1) |
| TB trang | `4-04`, `4-06`, `4-08`, `5-04`, `6-03`, `6-07`, `2-05` | đã sửa: số hiệu 01.14 ở tiêu đề `4-04`; Trực quan `4-06` giữ "nhìn trước một nước", "kỳ vọng theo nước đáp của O" ở câu dẫn; `4-08` thứ tự kỳ vọng toàn phần rồi Mệnh đề 01.14; nhãn (4) "sai số TD" ở `5-04`; $\mathcal A(s)$ ở `6-03`; Trực quan "Thử mãi mọi nước, rồi lấy trung bình." ở `6-07`; hình robot vẽ lại |
| M1 G1–G9 | `1-02` … `1-10`, `1-01` | đã sửa cả chín mục (G7: nhãn vai trò ở mục 10.2; G9: luận điểm 13 âm tiết ở mục 1 và `1-01`) |
| M2 | `2-00` … `2-08` | đã sửa theo từng trang (đổi chỗ ví dụ trước câu hỏi ở `2-03`/`2-04`, hình H11, H12, H13, định nghĩa môi trường); không thêm trang thứ 10 (trần 72) |
| M3 | `3-00` … `3-08` | đã sửa ưu tiên 1–3 (ví dụ trước câu hỏi, hình H14–H16, "Giả thiết:" ở `3-06`, tiêu đề "Thế cờ sau nước đi (afterstate)") |
| M4 1–12 | `4-00` … `4-12` | đã sửa: 4-01 cột "X thắng", 4-02 dòng thay số, 4-03 "mọi lịch sử tới $q$", 4-04 ba giả thiết, 4-05 tiêu đề và màu, 4-06 câu dẫn và dòng thay số hiển thị, 4-07 chú giải $\tfrac14$ và Trực quan, 4-08 dòng ví dụ, 4-09 phá hòa và ước lượng, 4-10 cột "O đáp", 4-11 hình H17 và dòng "Ví dụ.", 4-12 lời giải; không sửa: nhãn (3) cho vế trái `4-06` (trần 40), hình neo năm ô ở `4-00` (TB2) |
| M5 | `5-00` … `5-10`, trang cài đặt | đã sửa: 5-01 "Nhắc lại:", 5-03 tên $\alpha$ và màu, 5-04 câu dẫn $\tilde s'$ và nhãn (4), 5-05 chú thích "giữ 1 hoặc 0, không sửa", 5-06 hàng khởi tạo, hàng sai số và bàn hiện dần, trang cài đặt, 5-08 phương sai, 5-09 bước học dưới 1, 5-10 lời giải về ô 9, 5-11 "(bốn phép quay, bốn phép lật)"; không sửa: chuỗi bốn hộp ở `5-00` (TB2), vẽ lại `y-tuong-cap-nhat.svg` và trục số ở `5-03` (hình đã vẽ, trần 30), cột "thế cờ trước" ở `5-06` (trần 30), hình điểm dừng ở `5-08` |
| M6 1–9 | `6-01` … `6-11` | đã sửa: 6-06 (C2-N1), 6-04 dòng $V(\tilde s')$ và hình kéo tới "hòa", 6-01 cơ chế, 6-02 định nghĩa và Trực quan, 6-07 Trực quan, 6-05 listing đủ chín dòng và dòng $\varepsilon=0$, 6-03 chú giải, 6-08 dòng 40 lần, 6-09/6-10 nhãn, 6-11 ba phép tính cùng dạng; không sửa: số $V$ trong hình `6-04` (quyết định 11), nhãn "quá cao/quá thấp" ở `6-01` (trần 30), bỏ câu (a) của `6-10` (giữ đúng đề Bài tập 01.9 của ghi chú, câu (a) hỏi thêm giá trị khởi tạo) |
| M7 | `7-00` … `7-06` | đã sửa: từ khóa theo thứ tự khối; câu hỏi trung tâm lên `7-01`, nhãn mũi tên ở mục 10.2; bảng trước kết luận; ô bảng bằng lời, tên hàng "TD, …"; kết luận có vế chọn nước và truyền ngược; câu hỏi tự kiểm tra có tình huống O đổi cách chơi và câu $\varepsilon=0$; trang tài liệu ba mục và dòng Bài 02; không sửa: mũi tên giữa các hàng bảng (sơ đồ `7-01` mang ý này), câu tự chơi (trùng Bài tập 01.15) |

### 13.5 Đề xuất sửa ghi chú (NT3, chờ tác giả)

- **§5.4, "Đánh giá":** thêm hai ý mà trang `L01-5-08` dùng: (i) phép cập nhật (5.1) đứng yên khi $V(\tilde s)$ bằng trung bình của mục tiêu qua các ván; (ii) mục tiêu $V(\tilde s')$ có thể chỉ là ước lượng (chệch), còn một ván đơn lẻ làm giá trị dao động (phương sai, như $V(\tilde s_1)=0{,}25$ so với $\tfrac23$). Hiện ghi chú có ý (ii) rải ở §5.1 và câu hỏi tự kiểm tra 1, chưa có ý (i) thành câu.
- **Bài tập 01.9:** đổi $\tilde s_{\text{đầu}}$ thành $\tilde s_0$ (13.3).

### 13.6 Bản sửa 3: xử lý bảy báo cáo vòng 2 từng mạch, báo cáo toàn bài vòng 3 và tám quyết định

Nguồn: `nhan-xet-claude-storyboard-mach{1..7}-2026-12-23-vong2.md`, `nhan-xet-claude-storyboard-toan-bai-2026-12-23-vong3.md` (TB3), bản giao việc bản sửa 3 (QĐ1–QĐ8). Số trang mạch 3 là số mới (mục 12). Mật độ đo lại bằng `dem_mat_do.py`: 72 trang, 65 trang đếm, trung vị 30, ba ngoại lệ trần 50 (mục 11).

| Nguồn | Mục | Trang | Xử lý |
|---|---|---|---|
| QĐ1 | trần 50 cho "Hội tụ: …", "Ý tưởng chứng minh: …" | `4-08`, `5-09`, `6-07` | đã làm: `5-09` đổi tiêu đề "Hội tụ: …"; ba trang n = 49, ghi ngoại lệ ở mục 11 |
| QĐ2 | sửa nhỏ H4 | `5-02` | đã làm: đổi thứ tự hai hàng, hai nhánh xám "O 6", "O 9"; mô tả đủ ở 10.2 |
| QĐ3 | lượt chạy tay cải tiến giữ nguyên | `6-06` | giữ; nhánh bỏ qua chạy bằng số ở `6-10`, `6-11` |
| QĐ4 | một "Câu hỏi:" mỗi mạch | mọi mạch | giữ; không thêm fragment câu hỏi ở `2-08`; quy ước nhãn ở trang bài tập ghi ở mục 12 |
| QĐ5 | câu hỏi mạch 3 ra cuối; nhãn số thuần trong hình | `3-08`, H14 | đã làm: câu hỏi ở `3-08`, lời giải nhắc nhánh "X thắng"; nhãn "từ p: 0 + 1 = 1" |
| QĐ6 | ký hiệu trong ô bảng đo, không suy | `5-06`, `6-06`, `7-02` | đã đo bằng script |
| QĐ7 | vai trò giả thiết ở `7-03` | `7-03` | đã làm: bốn mục ngắn, n = 57/60, cắt chữ ở dòng Bảo đảm và dòng hai |
| QĐ8 | không thêm "nước tốt nhất đổi khi O đổi" | `4-09` | không thêm; cũng không thêm "tham lam rồi theo $\pi_w$ hơn $\pi_w$" (ghi chú không phát biểu) |
| M1 S1 | vì sao cần cây sau khi thấy X 9 | `1-07` | đã sửa: tiêu đề "cây trò chơi cho mỗi nước một con số", dòng "Sau nước O, X thắng ngay nếu được." |
| M1 S2 | vì sao khó | `1-05` | đã sửa: "X chọn từng nước, thắng thua chỉ biết khi hết ván."; "**Đầu vào:** … không biết O." |
| M1 S3 | gọi tên công thức, khớp hình | `1-07` | đã sửa: "kỳ vọng toàn phần", nhãn O 4 / O 6 / O 9 dưới ba số hạng |
| M1 S4 | phân biệt X 9 với X 6 | `1-06` | đã sửa: "Sau X 9, O hết đường thắng, X dọa ô 1, 6, O chặn được một." |
| M1 S5 | X học gì | `1-08` | đã sửa: "không biết O, X học con số từ ván đã chơi." |
| M1 S6 | $X$ của kỳ vọng trùng tên người chơi | `1-02` | đã sửa: biến $Z$ |
| M1 T1 | cột "Tín hiệu" | `1-09` | đã sửa: "Đánh giá" |
| M1 T2 | câu hỏi không nói O làm gì | `1-10` | không sửa: đáp số không phụ thuộc cách chơi của O (báo cáo tự ghi) |
| M1 H-a, H-b | hình cây, hình bốn nước | `1-07`, `1-06` | đã ghi 10.2: cạnh ⅓, giá trị nút, lá "O chặn ô 6 · 0", hiện theo nhánh; khung đậm X 9, đường dọa 7–8–9 trên bàn X 6 |
| M1 H-c | hình chờ vẽ | `1-02`, `1-04` | đã có ở 10.2 (người vẽ) |
| M2 | vì sao ghi ván thay cho cây | `2-01` | đã sửa: dòng "Cây trò chơi cần biết O, ghi một ván đã chơi thì không."; H11 "X chọn" ở mũi tên thứ ba, "X 6: thắng" |
| M2 | nhãn vòng tương tác | `2-02` | đã sửa: "(action)", nhãn hình "quan sát: thế cờ", "thưởng sau nước đi" (10.2); một khái niệm gộp (QĐ4) |
| M2 | ván dừng, $t$ đếm gì | `2-03` | đã sửa: "X 6 thắng, ván dừng: không có $O_2$."; Trực quan "$t$ đếm nước của X" |
| M2 | lời giải tách nước O khỏi hành động | `2-04` | đã sửa: dòng "Nước của người chơi O nằm trong phản hồi, không là $A_1$." |
| M2 | robot: trạng thái khác quan sát | `2-05`, `2-06` | đã sửa: vẽ lại robot-four-cells (10.2); hình mới H18 `lich-su-robot.svg` thay dòng chữ |
| M2 | tín hiệu học | `2-07` | đã sửa: tiêu đề nêu phần thưởng trong lịch sử; nhãn "không chỉ ô 9" |
| M2 | fragment câu hỏi ở `2-08` | `2-08` | bác bỏ: QĐ4 |
| M3 P1 | câu hỏi giữa mạch | `3-08` | đã sửa: chuyển ra cuối (QĐ5) |
| M3 P1 | luật một bước phải đoán | `3-07` | đã sửa: H16 đặc tả đủ cây quyết định (10.1); dòng $\sigma$ "ô trống của $\tilde s$ với xác suất"; mục tiêu "chọn nước để làm lớn…" |
| M3 P1 | hình kỳ vọng | `3-05` | đã sửa: H15 nhãn "một nước, nhiều ván", "O chọn đều", lá "X 9, thắng: 1" |
| M3 P2 | $G_T=0$ và ngoặc | `3-03` | đã sửa: $G_T=0$ trong công thức hiển thị; nhãn "từ p: 0 + 1 = 1" |
| M3 P2 | lượt, $T$ | `3-01` | đã sửa: "dừng sau $T$ nước của X" |
| M3 P2 | robot ngược | `3-04` | đã sửa: $G_3,\dots,G_0=1;\ 0{,}9;\ 0{,}8;\ 0{,}7$ (kiểm: $G_3=1$, mỗi bước lùi trừ 0,1); không vẽ mũi tên giữa hàng bảng (màu `\tB` và fragment đã nối) |
| M3 P2 | dòng $\tilde s$ có dấu chấm phẩy | `3-06` | đã sửa: "Chọn nước là chọn $\tilde s$, phần ngẫu nhiên…"; ngoặc "một bước, thưởng 0" (10.2) |
| M3 P3 | câu chữ giả thiết, bảng thuật ngữ | `3-05`, mục 1 | đã sửa: "mọi mục tiêu viết được thành…"; "lượt, $T$" tại `3-01`, $\sigma$ tại `3-07`; "giả thuyết phần thưởng" trong Câu chuyện |
| M4 1 | chỗ tra giá trị | `4-05` | đã sửa: tiêu đề nêu vấn đề; hình ⅓, bàn $q$ "đã tính: 1", tam giác "không đi tiếp", trung bình hiện cùng hàng (10.2) |
| M4 2 | nghĩa vế trái (4.1) | `4-06` | đã sửa: tiêu đề "đánh $a$ rồi theo $\pi$" |
| M4 3 | (4.2) treo | `4-09` | đã sửa: $a^*=9:\ 1>v_{\pi_w}(p)=\tfrac23$; màu `\tA`, `\tB`; câu "Nhận xét" so sánh chính sách không thêm (QĐ8, NT3) |
| M4 4, TB3 Đ-6 | lý do mô hình sai | `4-10` | đã sửa: tiêu đề không dùng "mô hình"; hình mới H19; bỏ cột "O đáp"; "nên không đi ô 9" |
| M4 5 | giả thiết đủ, vận dụng trên $q$ | `4-04` | đã sửa: "$\sigma$ và $\pi$ chỉ dựa vào thế cờ"; dòng hiển thị $v_{\pi_u}(q)$, $v_{\pi_w}(q)$; tiêu đề "để tra lại" |
| M4 6 | lịch sử và thế cờ | `4-02` | đã sửa: "Với mọi lịch sử $h$ tới thế cờ $q$:" kèm dòng hiển thị |
| M4 7 | nhãn đích | `4-11` | đã sửa: "phân tích một bước (4.1)", "học giá trị từ ván" |
| M4 8 | trần, nối ví dụ | `4-08` | đã sửa: `<p>`; "tức theo nước đáp của O"; "ba giá trị sau đều bằng 1"; trần 50 (QĐ1) |
| M4 9 | chú giải (1) | `4-07` | bác bỏ: thêm "$a$ ở $s$" vượt 4 ký hiệu nội dòng |
| M5 | (4.1) đo gì | `5-01` | đã sửa: "(4.1), xác suất thắng sau một nước"; "khởi tạo" vào tiêu đề |
| M5 | "truyền ngược" | `5-02` | đã sửa: "Mỗi ván, kết quả lùi thêm một nước."; H4 (QĐ2) |
| M5, TB3 Đ-9 | hình lộ kết quả, màu mục tiêu | `5-03` | đã sửa: bốn bàn 0,5, "0,5 → 0,25" là fragment; "(ô nhỏ nhất)"; $\tA{0}+\tB{0}$ |
| M5, TB3 Đ-3 | nhãn (1), (3); thay số | `5-04` | đã sửa: "cũ, thế cờ trước"; nhãn (3) trong công thức; thay số trên trường hợp có $\tilde s'$ (sau X 6) |
| M5 | lộ kết quả, thế cờ được chọn | `5-06` | đã sửa: nhãn "0,5 → 0,75" fragment 4; hàng 3 "→ X 6" |
| M5, TB3 Đ-8 | "hạt giống" | `5-07` | đã sửa: bỏ; "O kết thúc ván: mục tiêu 0."; "Kiểm: O cố định, hai ván từ $p$: 0,25 rồi 0,75." |
| M5, TB3 Đ-5 | điểm dừng không lý do; chệch | `5-08` | đã sửa: "Lần dời lên, xuống triệt tiêu khi $V$ bằng trung bình mục tiêu."; "$V(\tilde s')$ còn 0,5 khởi tạo (X 9 ở $q$): chệch"; phương sai chuyển sang `5-09`. Hình ba nhánh không thêm (trần 30 của trang có hình) |
| M5, TB3 Đ-1 | bước học dưới 1 | `5-09` | đã sửa: "Bước học cố định dưới 1: bớt dao động, vẫn theo kịp O đổi dần." (ghi chú §6.3), chỗ dựa cho câu 3 của `7-04` |
| M5 | số trong bảng câu hỏi | `5-10` | đã sửa: chữ thường |
| M6 1 | ví dụ thăm dò sai, thứ tự | `6-02` | đã sửa: Trực quan trước Định nghĩa, "thua (ô 1) … dữ liệu (ô 9)"; đặt tên "nước thăm dò" |
| M6 2, TB3 Đ-1 | giới hạn gỡ một nửa; vai trò giả thiết | `6-07` | đã sửa: bảng `Giả thiết | Nếu thiếu` trên mặt trang (trần 50); "Ô 9 được 1: thành tham lam."; ghi chú diễn giả kể vai trò, không mang ý mới |
| M6 3 | đường tính 0,75 | `6-06` | đã sửa: "0,5 < 0,75: thăm dò"; "dù thăm dò"; "0,5 + 0,5 (1 − 0,5) = 0,75". "Chưa có cặp trước" (TB3): không thêm (trần 40), ý đã có ở dòng listing "nếu có $\tilde s_{\text{trước}}$" |
| M6 4, TB3 Đ-4 | căn cứ "mãi" | `6-01` | đã sửa: "Ô 9 chưa thử, vẫn 0,5, và đứng cuối khi phá hòa." |
| M6 5, TB3 | số hiệu thuật toán, chú thích | `6-05` | đã sửa: "Thuật toán 01.23 giống …"; ▷ "kể cả ô của s̃*", "định nghĩa thăm dò", "mới" |
| M6 6, TB3 Đ-2 | thế cờ thăm dò vẫn học; lý do bỏ qua | `6-04` | đã sửa: mũi tên "vẫn học", "O 1", "thắng ngay" (10.2); dòng "Từ $q$, X chơi tốt nhất thì thắng." thay lý do dựa vào ván hòa |
| M6 7 | tên nhánh | `6-03` | đã sửa: "nhánh tham lam", "nhánh ε, chọn đều"; $\mathcal A(p)$ trong hình `6-01`: bác bỏ (NT25) |
| M6 8 | dòng thừa | `6-09` | đã sửa: bỏ dòng; (a) nêu hai cách |
| M6 9 | (a) lặp; cột Cặp; số 40; Câu chuyện | `6-10`, `6-11`, `6-08`, mục mạch 6 | đã sửa cả bốn |
| M7 | dòng dẫn không khớp từ khóa | `7-00` | đã sửa: "Ba khái niệm, sai phân thời gian và thăm dò …" |
| M7 | nhãn phụ, nhãn khối 4, "Chuỗi chính:" | `7-01` | đã sửa: sáu nhãn phụ, khối 4 hai dòng, "cờ lớn: bảng quá lớn", chú giải "viền đậm: chuỗi chính" (10.2); dòng "Chuỗi chính:" bỏ |
| M7, TB3 Đ-10 | thiếu quy tắc cập nhật (TB32) | `7-02` | đã sửa: cột "Quy tắc cập nhật", n = 60 |
| M7 | cơ chế, nước tối ưu | `7-03` | đã sửa: "lùi dần qua $V$"; "xác suất thắng tối ưu"; vai trò giả thiết (QĐ7) |
| M7 | Q1 hiểu nhầm, Q4 đọc bảng | `7-04` | đã sửa: Q1 tách $V$ khỏi lợi tức; Q4 hỏi giả thiết bị mất |
| M7 | Tesauro | `7-06` | đã sửa: tên bài, tạp chí |
| TB3 | dòng dẫn mạch 3 | `3-00` | đã sửa: "…, và cho phát biểu đầy đủ của bài toán." |
| TB3 Đ-7 | luật một bước | `3-07` | đã sửa theo M3 P1 (lá có phần thưởng, nhánh X thắng tách trước nước O) |
| TB3 | $\tilde s_a$ trước khi định nghĩa | `5-01` | không sửa: trang 39/40; báo cáo ghi "đoán được" |
| TB3 | tiêu đề lệch mục 11 | mục 11 | đã sửa: bảng sinh lại |
| TB3 | ánh xạ NT-RL-14 trong `storyboard-chung.md` | — | ngoài phạm vi tệp được giao; chuyển điều phối viên |
| TB3 câu hỏi 4 | "Gợi ý:" trong ghi chú diễn giả bài tập | `5-11`, `6-09`, `6-10` | chờ tác giả |
| 13.5 | đề xuất sửa ghi chú §5.4 | — | ghi chú hiện đã có đoạn điểm dừng, chệch, phương sai sau danh sách §5.4; đề xuất (i), (ii) coi như đã đáp ứng |
