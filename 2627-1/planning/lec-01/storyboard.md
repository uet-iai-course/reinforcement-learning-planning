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

**Luận điểm bìa (NT11, ≤ 22 âm tiết):** "Học chọn nước đi tốt từ kết quả của các ván đã chơi." (13 âm tiết, một câu, không `<br>`, chỉ dùng từ sinh viên đã có.)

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
| 6 listing, chạy tay | `L01-5-05`, `L01-5-06` |
| 7 cài đặt | `L01-5-07` (điểm cài đặt, không mã; mã ở ghi chú §5.4) |
| 8 đánh giá | `L01-5-08`, `L01-5-09` |
| 9 cải tiến (vòng rút gọn) | mạch 6: giới hạn có số `L01-6-01`, khái niệm `L01-6-02`, ý tưởng `L01-6-03`, `L01-6-04`, listing các dòng đổi `L01-6-05`, chạy tay `L01-6-06`, đánh giá `L01-6-07` |
| 10 bài tập | `L01-5-10`, `L01-5-11`; `L01-6-08`, `L01-6-09`; bài tập tổng hợp `L01-6-10`, `L01-6-11` |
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
| 3. Phần thưởng và lợi tức | `khai-niem` | `L01-3-00` | phần thưởng trễ, lượt, lợi tức, hệ thức đệ quy, giả thuyết phần thưởng, bài toán Tic-tac-toe | dãy tương tác của mạch 2 | $G_0=1$ (ván thắng), $0$ (ván thua); $G_t=R_{t+1}+G_{t+1}$ | thắng thua thành một con số đo được | 9 | 14 |
| 4. Chính sách, hàm giá trị và mô hình | `khai-niem` | `L01-4-00` | chính sách, hàm giá trị, Mệnh đề 01.14, phân tích một bước (4.1), (4.2), nước tham lam, mô hình | lợi tức, thế cờ $q$ | $v_{\pi_u}(q)=\tfrac12$; bốn giá trị $\tfrac23,\tfrac13,\tfrac23,1$; $a^*=9$; mô hình sai cho ô 1 | chọn nước tốt cần giá trị; phân tích một bước cần mô hình của O | 13 | 25 |
| 5. Học giá trị thế cờ bằng sai phân thời gian | `chinh`, `data-thuat-toan="hoc-gia-tri"` | `L01-5-00` | bảng $V$ trên thế cờ sau nước đi, ý tưởng, cập nhật tay, (5.1), listing, chạy tay, đánh giá, câu hỏi, bài tập | bảng $V$ khởi tạo, hai ván | $V(\tilde s_1)=0{,}25$, $V(\tilde s_4)=0{,}75$ | trả lời: ước lượng giá trị từ ván đã chơi, không cần mô hình O | 12 | 24 |
| 6. Thăm dò bằng nước ε-tham lam | `cai-tien`, `data-thuat-toan="epsilon-tham-lam"` | `L01-6-00` | giới hạn nước luôn tham lam, khai thác và thăm dò, nước ε-tham lam, quy tắc bỏ qua, các dòng đổi, chạy tay, hội tụ, câu hỏi, bài tập, bài tập tổng hợp | bảng $V$ sau hai ván | $0{,}85$ và $0{,}05$; $V(\tilde s_9)=0{,}75$; bài tổng hợp $0{,}625$, $0{,}25$ | điều kiện để học tới nước tốt: mọi nước còn được thử | 12 | 20 |
| 7. Tổng kết | `tong-ket` | `L01-7-00` | sơ đồ neo kèm câu hỏi trung tâm, bảng phương pháp có cột "Giới hạn", vấn đề trung tâm (kết luận có điều kiện), câu hỏi tự kiểm tra, bài tập về nhà, tài liệu | mạch 1–6 | trả lời câu hỏi trung tâm có điều kiện | trả lời | 7 | 8 |
| **Cộng** | | | | | | | **72** | **120** |

Liên kết giữa các mạch (NT13):

- **1 → 2.** Cây trò chơi cho xác suất thắng khi O chọn đều; O đổi cách chơi thì các xác suất đổi. Mạch 2 viết ván cờ mà không cần biết O: X chọn, phần còn lại phản hồi.
- **2 → 3.** Trong dãy tương tác, $R_1=0$ ở cả ván thắng lẫn ván thua; nước đầu tiên chỉ được đánh giá qua phần thưởng về sau. Mạch 3 cộng các phần thưởng đó thành lợi tức.
- **3 → 4.** Lợi tức chỉ có sau ván; trước khi đi, X cần một con số cho thế cờ. Mạch 4 định nghĩa chính sách và giá trị.
- **4 → 5.** Phân tích một bước cần xác suất các nước của O; X không có. Mạch 5 thay kỳ vọng bằng thế cờ thật sự tới tiếp trong ván.
- **5 → 6.** Sau hai ván, $V(\tilde s_9)=0{,}5$ chưa dựa trên ván nào, trong khi X thắng chắc sau ô 9; nước luôn tham lam không thử ô 9. Mạch 6 thêm thăm dò.
- **6 → 7.** Với bốn giả thiết, bảng hội tụ tới xác suất thắng tối ưu; mạch 7 đặt ba cách chọn nước lên một bảng.

### Mạch 1. Mở đầu (`#/1`, `data-mach="mo-dau"`, 10 trang, 14 phút)

**Dòng dẫn:** không có trang tiêu đề mạch; bìa là điểm vào mạch 1 (`id="mach-1"` trên section mạch).

**Câu chuyện.** Bài mở bằng một thế cờ cụ thể, $p$, nơi X còn bốn nước. Nếu O chọn đều, cây trò chơi cho xác suất thắng của từng nước, và nước 9 thắng chắc. Cách làm thô này cần cách chơi của O, và con số đổi khi O đổi cách chơi. Bốn hệ thống thật học từ con số đánh giá như vậy; từ đó câu hỏi trung tâm đặt ra ở trang cuối mạch.

#### `L01-1-01` Bìa
- **Dữ liệu:** `data-buoc="bia"`.
- **Loại (NT30), phần tử mới, ý chính:** khung; không có phần tử mới; luận điểm của bài.
- **Mặt trang:** tiêu đề "Giới thiệu Học tăng cường"; dòng luận điểm `p.thesis`: "Học chọn nước đi tốt từ kết quả của các ván đã chơi."; dòng học phần, học kỳ, Bài 01.
- **Số đếm:** bìa, không tính (luận điểm 13 âm tiết ≤ 22, THESIS22).
- **Ghi chú diễn giả:** Bài dùng trò chơi Tic-tac-toe để đặt các khái niệm đầu tiên của Học tăng cường. Người chơi không được ai chỉ nước đúng; người chơi chỉ biết thắng hay thua khi ván kết thúc. Từ các kết quả đó, người chơi học được cách chọn nước. Nguồn: ghi chú bài giảng Bài 01, phần mở chương.
- **Lý do, mục tiêu, liên kết, quyết định:** khung NT11; luận điểm một câu, 13 âm tiết. Mục tiêu: khung. → `L01-1-02`. Sửa (P00).

#### `L01-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`.
- **Loại (NT30), phần tử mới, ý chính:** khung; ký hiệu ô bàn cờ (không gian, nên vẽ hình bàn số); hai kết quả xác suất bài dùng lại.
- **Mặt trang:**
  - "**Nhắc lại:** kỳ vọng, kỳ vọng toàn phần:"
  - hiển thị: $$\mathbb E[Z]=\sum_z z\,\Pr(Z=z),\qquad \mathbb E[Z]=\sum_y \Pr(Y=y)\,\mathbb E[Z\mid Y=y]$$
  - "Học có giám sát dùng cặp (đầu vào, nhãn) độc lập." (cùng khối "Nhắc lại:")
  - "**Ký hiệu:** X 4, O 9: đánh ô 4, ô 9."
  - hình: `ban-co-so-o.svg` (H0: bàn $3\times3$ đánh số 1 đến 9 theo hàng; cần vẽ thêm một quân X ở ô 4 và một quân O ở ô 9, mục 10.2)
- **Số đếm:** n = 30 (30 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Kỳ vọng toàn phần cho giá trị của một nước: trung bình theo các nước trả lời của O. Học có giám sát được nhắc để so với Học tăng cường: ở đó mỗi đầu vào có nhãn đúng, còn trong Tic-tac-toe không ai cho nước đúng. Chữ $Z$, $Y$ là biến ngẫu nhiên, để không lẫn với người chơi X. Ô đánh số theo hàng, từ trái sang phải, từ trên xuống, như hình; "X 4" là X đánh ô 4. Nguồn: ghi chú bài giảng Bài 01, mục Kiến thức tiên quyết và Bảng ký hiệu.
- **Lý do, mục tiêu, liên kết, quyết định:** khung NT11; dùng $\Pr$ như ghi chú (NT2); bỏ câu "số thập phân viết bằng dấu phẩy" (cổng NT); ký hiệu ô là nội dung không gian nên vẽ thành hình (NT30). Bản sửa 2: hai dòng "Nhắc lại:" gộp một khối (TB13, cổng NT 2); quy ước ghi cả nước của O vì "O 9" dùng ở `L01-1-07`, `L01-1-08` (mạch 1, G8). Bản sửa 3: biến ngẫu nhiên viết $Z$ thay $X$ để không trùng tên người chơi X (mạch 1 vòng 2, S6; lệch chữ so với ghi chú, ghi ở 13.6). Mục tiêu: khung. `L01-1-01` → `L01-1-03`. Sửa (P01a).

#### `L01-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`; hiện dần theo dòng (NT-RL-15(c)).
- **Loại (NT30), phần tử mới, ý chính:** khung; danh sách năm năng lực.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - "Mô tả bài toán học từ phần thưởng, không từ nhãn."
  - "Tính lợi tức bằng hệ thức đệ quy."
  - "Phân biệt chính sách, hàm giá trị và mô hình."
  - "Cập nhật giá trị thế cờ bằng sai phân thời gian."
  - "Giải thích vai trò của thăm dò khi chọn nước."
- **Số đếm:** n = 57 (57 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Năm năng lực đi theo thứ tự các phần của bài, mỗi dòng một năng lực: mô tả bài toán, gồm cả chỗ khác nhau giữa phần thưởng và nhãn; tính lợi tức; phân biệt chính sách, hàm giá trị và mô hình; cập nhật giá trị; giải thích vai trò của thăm dò. Nguồn: ghi chú bài giảng Bài 01, mục Mục tiêu học tập.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-13 (năm dòng, mỗi dòng ≤ 12 âm tiết, định tính; trang "Mục tiêu" miễn trần 4 mục danh sách, quyết định 3 của bản sửa 2); dòng 1 gộp mục tiêu 1 và 2 của ghi chú, dòng 2 giữ "hệ thức đệ quy" của mục tiêu 3 (cổng NT); bảng NT34 ở mục 1 ánh xạ đủ sáu mục tiêu. `L01-1-02` → `L01-1-04`. Sửa (P01).

#### `L01-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`.
- **Loại (NT30), phần tử mới, ý chính:** khung; danh sách mạch và sơ đồ neo chữ.
- **Mặt trang:**
  - "1. Mở đầu"
  - "2. Tác tử, môi trường và tín hiệu học"
  - "3. Phần thưởng và lợi tức"
  - "4. Chính sách, hàm giá trị và mô hình"
  - "5. Học giá trị thế cờ bằng sai phân thời gian"
  - "6. Thăm dò bằng nước ε-tham lam"
  - "7. Tổng kết"
  - hình: `so-do-neo-0.svg` (H1: sáu khối chỉ có chữ, không tô; cần thêm số 1–6 trên khối và nhãn vai trò "bài toán", "khái niệm" (móc chung khối 2–4), "thuật toán chính", "cải tiến", mục 10.2)
- **Số đếm:** n = 48 (48 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60. Các mục liên kết `#/1` … `#/7`.
- **Ghi chú diễn giả:** Sơ đồ có sáu khối đánh số theo danh sách. Khối 1 là bài toán, ba khối giữa là các khái niệm, khối 5 là thuật toán chính, khối 6 là cải tiến; nhãn dưới khối ghi đúng các vai đó. Ở đầu mỗi phần, khối đang học được tô. Nguồn: ghi chú bài giảng Bài 01, mục lục.
- **Lý do, mục tiêu, liên kết, quyết định:** NT11 (danh sách đánh số mọi mạch, kể cả "1. Mở đầu", cổng NT); trang "Nội dung" miễn trần 4 mục (quyết định 3); sửa ghi chú "bốn khối giữa" thành "ba khối giữa"; số khối và nhãn vai trò cho thấy trước chuỗi bài toán, thuật toán chính, cải tiến của mạch 7 (mạch 1, G7). `L01-1-03` → `L01-1-05`. Sửa (P02).

#### `L01-1-05` Bài toán: chọn nước trong Tic-tac-toe
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`.
- **Loại (NT30), phần tử mới, ý chính:** định nghĩa bài toán (chữ, ba dòng có nhãn); phần tử mới: bài toán chọn nước; ý chính: X cần quy tắc chọn nước mà không biết O.
- **Mặt trang:**
  - "Bàn $3\times3$, ba quân thẳng hàng thì thắng."
  - "X chọn từng nước, thắng thua chỉ biết khi hết ván."
  - "**Đầu vào:** luật, các ván đã chơi, không biết O."
  - "**Đầu ra:** cách chọn nước có xác suất thắng cao nhất."
- **Số đếm:** n = 40 (39 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Đây là bài toán điều khiển: X cần chọn nước, không chỉ đánh giá một cách chơi cho trước. X biết luật, nên biết các nước hợp lệ và biết khi nào ván kết thúc. X không biết O chọn nước ra sao, nhưng chơi được nhiều ván và nhớ kết quả. X phải chọn từng nước trước, còn thắng hay thua chỉ biết khi ván kết thúc: không ai chấm từng nước. Nguồn: ghi chú bài giảng Bài 01, §1; Bài giảng gốc (2025–2026), trang 28–29.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 1; NT14 (mở bằng câu khẳng định). Bỏ hình và nhãn "Giới hạn:" ngoài danh sách; giới hạn nằm trong "Đầu vào:" (cổng NT, báo cáo §5). Bản sửa 2: thêm dòng "thắng thua chỉ biết khi hết ván", tiền đề của câu hỏi trung tâm (mạch 1, G1), viết không nhãn (TB13); "thắng nhiều nhất" thành "có xác suất thắng cao nhất" (TB26, cổng NT 2). Bản sửa 3: dòng "X chọn từng nước, thắng thua chỉ biết khi hết ván" nêu thế đối lập chọn trước, biết sau (mạch 1 vòng 2, S2). Mục tiêu: 1. `L01-1-04` → `L01-1-06`. Thêm.

#### `L01-1-06` Ví dụ: thế cờ $p$ và bốn nước
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Loại (NT30), phần tử mới, ý chính:** không gian (năm bàn cờ); phần tử mới: thế cờ $p$; ý chính: chỉ sau X 9, O hết đường thắng.
- **Mặt trang:**
  - "Thế cờ $p$: đến phiên X, còn ô 1, 4, 6, 9."
  - hình: `tictactoe-four-moves.svg` (đã vẽ lại: $p$ ở trên, bốn mũi tên "X đánh ô 1/4/6/9" tới bốn bàn; dưới mỗi bàn "X dọa ô …" và "O dọa ô 9", riêng bàn X 9 "X dọa ô 1, 6" và "O hết đường thắng"; nét đứt cho đường dọa)
  - "Sau X 9, O hết đường thắng, X dọa ô 1, 6, O chặn được một."
- **Số đếm:** n = 28 (27 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Ở $p$, X còn bốn ô trống: 1, 4, 6, 9. Sau X 1, O thắng được ở ô 9 bằng hàng 7–8–9. Sau X 4 hay X 6, O vẫn dọa ô 9. Sau X 9, O hết đường thắng, còn X dọa ô 1 và ô 6 cùng lúc. X 6 cũng dọa hai ô, nhưng O thắng trước ở ô 9; vì vậy cần cả hai điều kiện. Nguồn: ghi chú bài giảng Bài 01, §1.1, Ví dụ 01.1.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 2; ví dụ chung của bài (TB25). Hình đã vẽ lại, `deck_lint` không còn gộp nhãn (0 nhãn dài). Bản sửa 2: dòng chữ nêu lý do X 9 thắng chắc, là lý do của số 1 ở trang sau (mạch 1, G6). Bản sửa 3: dòng nêu cả hai điều kiện (O hết đường thắng, X dọa hai ô), phân biệt X 9 với X 6 (mạch 1 vòng 2, S4). Mục tiêu: 1. `L01-1-05` → `L01-1-07`. Sửa (G00).

#### `L01-1-07` Ví dụ: cây trò chơi cho mỗi nước một con số
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`.
- **Loại (NT30), phần tử mới, ý chính:** cấu trúc (cây hai tầng); phần tử mới: cây trò chơi; ý chính: khi O chọn đều, bốn nước có xác suất thắng $\tfrac23,\tfrac13,\tfrac23,1$.
- **Mặt trang:**
  - hình: `cay-tro-choi-p-slide.svg` (cây hai tầng: cột "nước X", "O trả lời đều", "sau nước của O", "X thắng"; lá ghi 1 hoặc 0; cần sửa nhãn lá X 4 → O 6 thành "X không thắng", mục 10.2)
  - "Sau nước O, X thắng ngay nếu được."
  - "Sau X 1, O chọn đều, kỳ vọng toàn phần:"
  - hiển thị: $$\underbrace{\tfrac13\cdot1}_{\mathrm O\,4}+\underbrace{\tfrac13\cdot1}_{\mathrm O\,6}+\underbrace{\tfrac13\cdot0}_{\mathrm O\,9}=\tfrac23$$
  - "Sau X 1, 4, 6, 9: $\tfrac23$, $\tfrac13$, $\tfrac23$, $1$."
- **Số đếm:** n = 28 (24 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Lập luận đường dọa chỉ dùng được cho thế cờ này; để so bốn nước bằng con số, cần biết O trả lời mỗi nước thế nào. Cây liệt kê mọi nước trả lời của O sau mỗi nước của X. O chọn đều ba ô trống, nên mỗi nhánh có xác suất một phần ba, và xác suất thắng là trung bình của ba lá, đúng công thức kỳ vọng toàn phần ở trang tiên quyết. Sau X 4, chỉ nhánh O 1 cho X thắng ngay, nên xác suất là một phần ba; sau X 9, cả ba nhánh cho X thắng. Nguồn: ghi chú bài giảng Bài 01, §1.2; Bài giảng gốc (2025–2026), trang 6–7, 28.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 2: cách làm thô và mốc so sánh (mạch 5, 6 so với bốn số này). Bản sửa 2: dòng tính cho X 1 nối kỳ vọng toàn phần của `L01-1-02` với cây; "lá" đổi thành "tầng hai" (mạch 1, G2). Bản sửa 3: tiêu đề nêu lý do cần cây (mỗi nước một con số); dòng "Sau nước O" khớp cột hình; dòng tính gọi tên kỳ vọng toàn phần và ghi ô O dưới mỗi số hạng (mạch 1 vòng 2, S1, S3); hình thêm trọng số ⅓, giá trị nút và lá "O chặn ô 6 · 0" (mục 10.2). Mục tiêu: 1. `L01-1-06` → `L01-1-08`. Sửa (G01).

#### `L01-1-08` Cây trò chơi cần biết cách chơi của O
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`; lời giải (bảng) và kết luận hiện bằng `fragment` (NT-RL-15(c)).
- **Loại (NT30), phần tử mới, ý chính:** so sánh (bảng hai hàng × bốn cột); không phần tử mới; ý chính: cả bốn con số của cây đổi khi O đổi cách chơi.
- **Mặt trang:**
  - "**Câu hỏi:** O đổi sang thắng ngay khi được, bốn xác suất là bao nhiêu?"
  - "**Lời giải:**" (fragment, bảng dưới cùng fragment; cột X 9 tô vì không đổi)
  | O chơi | X 1 | X 4 | X 6 | X 9 |
  |---|---|---|---|---|
  | chọn đều | 2/3 | 1/3 | 2/3 | 1 |
  | thắng ngay | 0 | 0 | 0 | 1 |
  - "**Kết luận:** không biết O, X học con số từ ván đã chơi." (fragment)
- **Số đếm:** n = 40 (30 âm tiết + 0 công thức nội dòng + 10 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Bốn con số của trang trước chỉ đúng khi O chọn đều. Khi O thắng ngay mỗi lần được, sau X 1, X 4, X 6 thì O đánh ô 9 và thắng, nên ba số thành 0; sau X 9, O hết đường thắng, số 1 giữ nguyên. Vậy con số của cây phụ thuộc cách chơi của O. X không biết cách chơi đó, nên phải học các con số này từ các ván đã chơi. Nguồn: ghi chú bài giảng Bài 01, §1.2, Nhận xét 01.1.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 2 (cách làm thô hỏng ở đâu, có số). Câu hỏi một kết quả cụ thể (NT33), không phương án nhiễu. Bản sửa 2: câu hỏi hỏi cả bốn số, lời giải là bảng hai hàng (NT30), dòng kết luận nối sang trang ứng dụng (mạch 1, G3); "O đổi sang" giữ ý O đổi cách chơi; bỏ nhãn "Lưu ý:" mở ý mới (TB13, cổng NT 2). Bản sửa 3: kết luận nói X học con số (mạch 1 vòng 2, S5). Đã bỏ dòng "255 168 ván" (giới hạn mạch sau không xử lý; báo cáo vòng 1) và câu $3^{50}$ khỏi ghi chú diễn giả (ý không có trên mặt trang). Mục tiêu: 1. `L01-1-07` → `L01-1-09`. Sửa (A04).

#### `L01-1-09` Ứng dụng: học từ đánh giá đến sau hành động
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`; bốn hàng hiện dần.
- **Loại (NT30), phần tử mới, ý chính:** so sánh (bảng bốn hệ thống, cột nguồn); không phần tử mới; ý chính: các hệ thống lớn cũng học từ con số đánh giá đến sau.
- **Mặt trang:**
  | Hệ thống | Bài toán | Đánh giá | Nguồn |
  |---|---|---|---|
  | TD-Gammon | backgammon | thắng, thua | Tesauro 1995 |
  | DQN | 49 trò Atari | điểm số | Mnih và cs. 2015 |
  | AlphaGo | cờ vây | thắng, thua | Silver và cs. 2016 |
  | InstructGPT | hội thoại | điểm chấm cả câu trả lời | Ouyang và cs. 2022 |
- **Số đếm:** n = 40 (0 âm tiết + 0 công thức nội dòng + 40 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** TD-Gammon học xác suất thắng của mỗi thế cờ backgammon qua các ván tự chơi. DQN học các trò Atari từ ảnh màn hình, với tín hiệu là điểm của trò chơi. AlphaGo học từ kết quả thắng thua của các ván cờ vây. InstructGPT nhận điểm chấm cho cả câu trả lời, sau khi sinh xong cả câu. Ở cả bốn, đánh giá là một con số, không phải nước đi đúng. Nguồn: Tesauro (1995); Mnih và cộng sự (2015); Silver và cộng sự (2016); Ouyang và cộng sự (2022); Sutton và Barto (2018), §16.1, §16.5, §16.6; ghi chú bài giảng Bài 01, §1.3.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 3; nguồn rút gọn (tác giả, năm) trên mặt trang (Đ1); câu khẳng định của bảng nằm ở tiêu đề; bản sửa 2 đưa "đánh giá đến sau" vào tiêu đề và bỏ chữ "mô hình" khỏi ô InstructGPT (trùng nghĩa mô hình môi trường của mạch 4) (mạch 1, G4). Bản sửa 3: cột "Tín hiệu" đổi thành "Đánh giá", khớp tiêu đề (mạch 1 vòng 2, T1). Không thêm cột "đánh giá đến khi" (quyết định 3 cho phép đổi tiêu đề "So sánh: …", nhưng tiêu đề mới đã mang ý đó). Đặt trước trang vấn đề trung tâm (Đ1). Các số liệu cũ ở ghi chú diễn giả (75 %, 4–1) bị bỏ vì không có trên mặt trang. Mục tiêu: 1. `L01-1-08` → `L01-1-10`. Gộp (B01).

#### `L01-1-10` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`.
- **Loại (NT30), phần tử mới, ý chính:** câu hỏi trung tâm trong hộp; không phần tử mới.
- **Mặt trang:**
  - "**Câu hỏi:** không biết đối thủ, thắng thua chỉ biết ở cuối ván, X học chọn nước tốt thế nào?" (hộp)
- **Số đếm:** n = 20 (20 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Câu trả lời đi qua năm bước. Ván cờ được viết thành dãy tương tác giữa X và môi trường. Kết quả ván được đo bằng lợi tức. Giá trị của thế cờ được định nghĩa; tính giá trị bằng cây cần mô hình của O. Học giá trị ước lượng giá trị từ các ván đã chơi, không cần mô hình. Thăm dò cho điều kiện để ước lượng tới giá trị thật: mọi nước còn được thử. Nguồn: ghi chú bài giảng Bài 01, phần mở chương và Tóm tắt chương.
- **Lý do, mục tiêu, liên kết, quyết định:** NT11 và `CLAUDE.md` mục "Opening strand" (câu trả lời từng mạch chỉ ở ghi chú diễn giả, ngoại lệ NT11 đã ghi vào luật cố định, quyết định 2). Bản sửa 2: câu hỏi chứa cả hai khó khăn đã dựng ở `L01-1-05` và `L01-1-08`; sửa đồng bộ mục 1 và `L01-7-01` (mạch 1, G5). Bỏ hình `ban-co-p.svg` (nhãn 6 âm tiết, không mang thêm thông tin). Mục tiêu: 1. `L01-1-09` → `L01-2-00`. Sửa (P03).

### Mạch 2. Tác tử, môi trường và tín hiệu học (`#/2`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 9 trang, 15 phút)

**Dòng dẫn (`p.strand-lead`):** "Không biết O, ván vẫn viết được thành dãy: X chọn, phần còn lại phản hồi." (17 âm tiết; nêu lý do của mạch, Đ2.)

**Câu chuyện.** Mạch 1 để lại một ván cụ thể: X 4, O 1, X 6. Mạch 2 viết ván đó thành dãy tương tác giữa tác tử X và môi trường gồm bàn cờ và O, nên nước của O là phần phản hồi chứ không phải một bước của X; ván thua X 1, O 9 kiểm lại điều đó. Robot dọn dãy bốn ô cho thấy quan sát có thể ít hơn trạng thái, và lịch sử phân biệt được các ô mà quan sát không phân biệt. Cuối mạch, phần thưởng 0 của cả nước thắng lẫn nước thua cho thấy tín hiệu của Học tăng cường khác nhãn của học có giám sát ở bốn điểm.

**Chu trình khái niệm (TB27):** hiện tượng và vấn đề `L01-2-01` → mô hình hóa `L01-2-02` → ví dụ tính tay `L01-2-03` (NT23) → kiểm tra bằng ván thua `L01-2-04` → vấn đề (robot), định nghĩa trạng thái và quan sát `L01-2-05`, lịch sử `L01-2-06` → tính chất (so sánh) `L01-2-07`, `L01-2-08`.

#### `L01-2-00` Tác tử, môi trường và tín hiệu học (điểm vào mạch 2)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-2"`.
- **Mặt trang:** `span.strand-number` "2."; `h2` "Tác tử, môi trường và tín hiệu học"; `p.strand-lead` như trên; `p.strand-keys` "tác tử · môi trường · trạng thái · phần thưởng"; hình neo thu nhỏ `so-do-neo-2.svg` (bản chữ, khối 2 tô; TB2, NT-RL-14 "Sơ đồ neo").
- **Số đếm:** trang tiêu đề mạch, không tính (dòng dẫn 17 âm tiết ≤ 25).
- **Ghi chú diễn giả:** Cây trò chơi cần biết O chọn nước ra sao. Vòng tương tác viết ván cờ mà không cần điều đó: X là tác tử, còn bàn cờ cùng O là môi trường. Một ván thành một dãy tương tác, và phần thưởng khác nhãn của học có giám sát ở bốn điểm. Nguồn: ghi chú bài giảng Bài 01, §2.
- **Lý do, mục tiêu, liên kết, quyết định:** trang tiêu đề mạch (AGENTS.md §"Trang tiêu đề mạch"). Mục tiêu: 1. `L01-1-10` → `L01-2-01`. Sửa (AT, CT gộp); dòng dẫn mới theo Đ2.

#### `L01-2-01` Một ván từ thế cờ $p$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Loại (NT30), phần tử mới, ý chính:** quá trình (dải bốn bàn cờ); phần tử mới: thế cờ $q$; ý chính: sau mỗi nước của X, bàn cờ và O trả lại một thế cờ mới.
- **Mặt trang:**
  - "Cây trò chơi cần biết O, ghi một ván đã chơi thì không."
  - hình: `mot-van-tu-p.svg` (mới, H11, mục 10.1: bốn bàn $p$ → sau X 4 → $q$ → X thắng, quân mới viền đậm; mũi tên thứ nhất và thứ ba "X chọn", ngoặc dưới mũi tên giữa "bàn cờ và O đáp"; nhãn "thế cờ p", "thế cờ q"; bàn cuối kẻ đường 4–5–6, nhãn "X 6: thắng") (nhãn dài: 0)
  - "X chọn ô, bàn cờ và O trả lại thế cờ mới."
- **Số đếm:** n = 25 (25 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Đây là ván thắng dùng nhiều lần trong bài. Từ $p$, X đánh ô 4, O trả lời ô 1, cho thế cờ $q$. Ở $q$ còn ô 6 và ô 9; X đánh ô 6 và thắng bằng hàng 4–5–6. Ván đã chơi ghi lại đúng điều đã xảy ra, nên viết được mà không cần biết O chọn nước ra sao. Với X, nước của O đến từ bên ngoài, cùng với thế cờ mới. Nguồn: ghi chú bài giảng Bài 01, §2, đoạn mở.
- **Lý do, mục tiêu, liên kết, quyết định:** hiện tượng mở khái niệm (không mở bằng định nghĩa). Bản sửa 2: dải bàn cờ thay bảng ba hàng, cho thấy quân mới của mỗi nước (NT30, mạch 2 §`L01-2-01`); dòng đầu nêu lý do xem ván theo cách này. Hình riêng, không dùng `mot-buoc-cua-van.svg` của `L01-3-06` vì hình đó mang nhãn phần thưởng và thế cờ sau nước đi, chưa có ở đây. `ban-co-q.svg` chuyển hẳn sang `L01-4-01`. Bản sửa 3: dòng vấn đề nói rõ "ghi một ván đã chơi"; hình thêm "X chọn" ở mũi tên cuối và đường thắng 4–5–6 (mạch 2 vòng 2). Mục tiêu: 1. `L01-2-00` → `L01-2-02`. Thêm.

#### `L01-2-02` Vòng tương tác
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** quá trình (vòng tác tử–môi trường); phần tử mới: vòng tương tác; ý chính: tác tử chọn, môi trường là mọi thứ còn lại và trả phần thưởng, quan sát.
- **Mặt trang:**
  - hình: `agent-environment-slide.svg` (hộp "Tác tử, người chơi X"; hộp "Môi trường, bàn cờ và O" có bàn cờ nhỏ; mũi tên "nước đi" sang phải, "quan sát" và "phần thưởng" sang trái; cần đổi nhãn "quan sát" thành "quan sát: thế cờ", "phần thưởng" thành "thưởng sau nước đi", mục 10.2) (nhãn dài sau sửa: 0)
  - "**Định nghĩa.** Tác tử (agent) nhận quan sát $O_t$, chọn hành động (action) $A_t$."
  - "Môi trường (environment): mọi thứ ngoài tác tử, trả phần thưởng (reward) $R_{t+1}$ và $O_{t+1}$."
- **Số đếm:** n = 29 (25 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Tác tử là bộ phận ra quyết định; môi trường là mọi thứ nằm ngoài tác tử. Chỉ số $t$ đếm các bước. Phần thưởng và quan sát kế tiếp mang chỉ số $t+1$ vì chúng đến sau hành động $A_t$. Trong Tic-tac-toe, người chơi O thuộc môi trường vì X không điều khiển được nước của người chơi O. Nguồn: ghi chú bài giảng Bài 01, §2.1, Định nghĩa 01.2; Bài giảng gốc (2025–2026), trang 4.
- **Lý do, mục tiêu, liên kết, quyết định:** mô hình hóa (TB27), một phần tử mới (TB11). Bản sửa 2: định nghĩa môi trường là "mọi thứ ngoài tác tử" trên mặt trang, là căn cứ của lời giải `L01-2-04` (mạch 2 §`L01-2-02`); dùng bản `-slide` đã vẽ, các mũi tên ghi bằng chữ, không ghi $A_t$, $O_{t+1}$ trong hình (NT25), ký hiệu nằm ở dòng chữ. Bản sửa 3: "hành động (action)" ở lần đầu; nhãn hình "thưởng sau nước đi", "quan sát: thế cờ" giải thích chỉ số $t+1$ mà không đưa ký hiệu vào SVG (mạch 2 vòng 2). Vòng tương tác là một khái niệm gộp (quyết định 4 của bản sửa 3). Mục tiêu: 1. `L01-2-01` → `L01-2-03`. Sửa (A01).

#### `L01-2-03` Ví dụ: dãy tương tác của ván X 4, O 1, X 6
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Loại (NT30), phần tử mới, ý chính:** công thức có nhãn và thay số căn cột; phần tử mới: dãy tương tác; ý chính: ván có hai bước của X, nước của người chơi O nằm trong quan sát.
- **Mặt trang:**
  - "X thắng cho phần thưởng 1, còn lại 0."
  - hiển thị: $$\begin{aligned}&\underbrace{O_0}_{(1)},&&\underbrace{A_0}_{(2)},&&\underbrace{R_1}_{(3)},&&O_1,&&A_1,&&R_2\\&\ p,&&\ 4,&&\ 0,&&\ q,&&\ 6,&&\ 1\end{aligned}$$
  - "(1) thấy · (2) chọn · (3) đánh giá" (chú giải `.formula-legend`)
  - "X 6 thắng, ván dừng: không có $O_2$."
  - "**Trực quan.** $t$ đếm nước của X, nước người chơi O nằm trong $O_1$."
- **Số đếm:** n = 38 (35 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Dãy bắt đầu ở $p$. X đánh ô 4; chuyển này chưa kết thúc ván nên phần thưởng bằng 0, và quan sát kế tiếp là $q$, đã gồm nước người chơi O đánh ô 1. X đánh ô 6 và thắng, phần thưởng 1, ván dừng sau hai hành động: không có quan sát $O_2$, và bước cuối này cho số $T$ dùng khi tính lợi tức. Mỗi giá trị nằm ngay dưới ký hiệu của nó. Nguồn: ghi chú bài giảng Bài 01, §2.1.
- **Lý do, mục tiêu, liên kết, quyết định:** công thức trung tâm của mạch theo NT31 (nhãn, chú giải, thay số, Trực quan); ví dụ tính tay duy nhất của mạch (NT23). Bản sửa 2 (mạch 2 §`L01-2-03`/`L01-2-04`): trang dãy đứng trước trang câu hỏi (vận dụng trước kiểm tra); luật phần thưởng trên mặt trang cho đường tính của $R_1$, $R_2$; dòng thay số căn cột dưới dòng ký hiệu (một công thức hiển thị `aligned`); "Trực quan." nêu nghĩa của $t$; gọi "người chơi O" cạnh $O_1$ (quyết định 5). Bản sửa 3: luật thưởng ghi "X thắng"; dòng "X 6 thắng, ván dừng: không có $O_2$" chuẩn bị $T$ của phần lợi tức (mạch 2 vòng 2). Chú giải giữ "thấy · chọn · đánh giá" để vừa trần 40. Mục tiêu: 1. `L01-2-02` → `L01-2-04`. Thêm.

#### `L01-2-04` Dãy tương tác của ván thua
- **Dữ liệu:** `data-buoc="cau-hoi"`; lời giải là `fragment`.
- **Loại (NT30), phần tử mới, ý chính:** câu hỏi một kết quả cụ thể; không phần tử mới; ý chính: chỉ X chọn hành động, nước của người chơi O nằm trong phản hồi.
- **Mặt trang:**
  - "**Câu hỏi:** từ $p$, X đánh ô 1, người chơi O đánh ô 9 thắng: viết dãy tương tác."
  - "**Lời giải:**" (fragment)
  - hiển thị: $$O_0=p,\quad A_0=1,\quad R_1=0$$ (cùng fragment)
  - "Nước của người chơi O nằm trong phản hồi, không là $A_1$." (cùng fragment)
- **Số đếm:** n = 33 (31 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Cách đọc sai thường gặp là coi nước của người chơi O là hành động $A_1$; khi đó X điều khiển cả nước của đối thủ. Theo định nghĩa, chỉ X chọn hành động. Sau $A_0=1$, môi trường trả về phần thưởng 0 vì X chưa thắng, và ván kết thúc vì người chơi O vừa thắng; dãy chỉ có một hành động. Nguồn: ghi chú bài giảng Bài 01, §2.1, câu hỏi tự kiểm tra 1.
- **Lý do, mục tiêu, liên kết, quyết định:** câu hỏi của mạch (NT33) trên hiểu nhầm thật ("nước của O là một hành động"), nay đòi vận dụng định nghĩa vào ván mới thay vì chọn phương án; ván X 1, O 9 là ván thua của ví dụ chung, dùng lại ở `L01-2-08`, mạch 3 và `L01-5-03` (mạch 2 §`L01-2-03`/`L01-2-04`). Mỗi dòng một câu (PARA2); dãy lời giải là công thức hiển thị (INLINEREL, ≤ 4 ký hiệu nội dòng). Tiêu đề cụm danh từ (TB6). Bản sửa 3: câu hỏi viết đủ "X đánh ô 1, người chơi O đánh ô 9"; lời giải nói thẳng hiểu nhầm (nước của O không là $A_1$) (mạch 2 vòng 2). Mục tiêu: 1. `L01-2-03` → `L01-2-05`. Sửa (đổi chỗ với trang dãy).

#### `L01-2-05` Trạng thái và quan sát
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** không gian (dãy bốn ô) rồi định nghĩa có ví dụ và phản ví dụ; phần tử mới: cặp trạng thái–quan sát; ý chính: quan sát có thể ít hơn trạng thái.
- **Mặt trang:**
  - hình: `robot-four-cells.svg` (vẽ lại, H12, mục 10.2: bên trái một bàn cờ nhỏ, nhãn "X thấy cả bàn"; bên phải dãy bốn ô, rác ở ô 4, robot ở ô 1, mũi tên "phải" từ ô 1 tới ô 4; trên ô 1–3 "sạch", trên ô 4 "bẩn"; dưới ô 1–3 "còn 3 bước", "còn 2 bước", "còn 1 bước"; dưới dãy "robot thấy một ô") (nhãn dài sau sửa: 0)
  - "**Định nghĩa.** Trạng thái (state) $S_t$: cùng $A_t$ quyết định phản hồi."
  - "Quan sát (observation) $O_t$: phần tác tử thấy."
  - "Ở Tic-tac-toe, $O_t=S_t$."
- **Số đếm:** n = 23 (19 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Robot dọn dãy bốn ô có rác ở ô 4 và chỉ có cảm biến báo sạch hay bẩn ở ô đang đứng. Ở ô 1, 2, 3 nó nhận cùng một quan sát, trong khi số bước tới rác là 3, 2, 1. Trạng thái là cấu hình mà môi trường cần để sinh phần thưởng và trạng thái kế tiếp, nên vị trí của robot thuộc trạng thái. X nhìn thấy cả bàn cờ, nên quan sát trùng trạng thái. Nguồn: ghi chú bài giảng Bài 01, §2.2, Ví dụ 01.2, Định nghĩa 01.3.
- **Lý do, mục tiêu, liên kết, quyết định:** một phần tử mới (TB11). Bản sửa 2: trình tự vấn đề → hình → định nghĩa (mạch 2 §`L01-2-05`); hình robot là một dòng kết quả vẽ thành hình, không tính tay, không thêm số (quyết định 4, TB25); "cấu hình mà luật dùng" thay bằng "quyết định phản hồi kế tiếp". Bản sửa 3: hình đối chiếu "X thấy cả bàn" với "robot thấy một ô" là lý do chuyển sang robot, có mũi tên "phải" cho trang lịch sử; định nghĩa trạng thái nêu vai trò của $A_t$ (mạch 2 vòng 2). Dòng chữ "Robot chỉ thấy ô đang đứng" chuyển vào hình. Mục tiêu: 1. `L01-2-04` → `L01-2-06`. Tách (A00, A00b, A01c).

#### `L01-2-06` Lịch sử
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** định nghĩa có thay số; phần tử mới: lịch sử; ý chính: lịch sử là mọi dữ liệu tác tử có, và phân biệt được điều quan sát không phân biệt.
- **Mặt trang:**
  - "**Định nghĩa.** Lịch sử (history) đến bước $t$:"
  - hiển thị: $$H_t=(O_0,A_0,R_1,\dots,A_{t-1},R_t,O_t)$$
  - "**Ý nghĩa:** $H_t$ là mọi dữ liệu tác tử có khi chọn $A_t$."
  - "Ván thắng: $H_1=(p,4,0,q)$."
  - hình: `lich-su-robot.svg` (mới, H18, mục 10.1: dãy bốn ô vẽ lại hai lần chồng lên nhau, robot ở ô 1 và ở ô 3, cả hai bong bóng "sạch"; ngoặc trên hai robot "cùng quan sát"; dưới robot ô 1 "chưa đi phải", dưới robot ô 3 "phải, phải"; ngoặc dưới "khác lịch sử") (nhãn dài: 0)
- **Số đếm:** n = 24 (20 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Lịch sử dừng ở $O_t$ vì đó là phần dãy tác tử đã có khi chọn hành động ở bước $t$. Robot đi sang phải từ ô 1: ở ô 3, lịch sử có hai nước sang phải; ở ô 1 chưa có nước nào. Quan sát giống nhau, lịch sử khác nhau, nên một quy tắc dựa vào lịch sử phân biệt được hai ô. Nguồn: ghi chú bài giảng Bài 01, §2.2, Định nghĩa 01.3, Nhận xét 01.4.
- **Lý do, mục tiêu, liên kết, quyết định:** lịch sử là miền của chính sách và hàm giá trị (`L01-4-02`, `L01-4-03`); trang riêng giữ một phần tử mới mỗi trang (TB11). Bản sửa 2: dòng "Ý nghĩa:" giải thích vì sao $H_t$ dừng ở $O_t$; dòng robot thành một kết quả kiểm được (mạch 2 §`L01-2-06`). Giữ $H_1$ nội dòng (một công thức hiển thị là đủ). Bản sửa 3: dòng robot thay bằng hình `lich-su-robot.svg` (H18): cùng quan sát, khác lịch sử (mạch 2 vòng 2). Mục tiêu: 1. `L01-2-05` → `L01-2-07`. Tách (A01d).

#### `L01-2-07` Phần thưởng trong lịch sử và ba dạng tín hiệu học
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Loại (NT30), phần tử mới, ý chính:** so sánh (hình ba ô); phần tử mới: Học tăng cường; ý chính: phần thưởng không chỉ ra nước đúng.
- **Mặt trang:**
  - hình: `learning-signals.svg` (vẽ lại, H13, mục 10.2: ô "có giám sát" có cặp bàn $p$ → "nhãn: ô 9"; ô "không giám sát" có cụm điểm không nhãn; ô "tăng cường" có hai dãy ngắn từ $p$: "X 1: 0, thua" và "X 4: 0, rồi 1", dưới ô nhãn "không chỉ ô 9", đối xứng với "nhãn: ô 9") (nhãn dài sau sửa: 0)
  - "Ở $p$, X 1 và X 4 cùng nhận $R_1=0$."
  - "**Định nghĩa.** Học tăng cường (reinforcement learning) học từ phần thưởng của hành động tác tử tự chọn."
- **Số đếm:** n = 28 (26 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Học có giám sát học từ cặp đầu vào và nhãn đúng: ở $p$, nhãn sẽ ghi ô 9. Học không giám sát tìm cấu trúc trong dữ liệu không nhãn. Học tăng cường học từ phần thưởng của các hành động do chính tác tử chọn. Nước 1 dẫn tới thua còn nước 4 có thể dẫn tới thắng, nhưng phần thưởng đầu tiên của cả hai đều bằng 0. Nguồn: ghi chú bài giảng Bài 01, §2.3, Định nghĩa 01.5; Bài giảng gốc (2025–2026), trang 19.
- **Lý do, mục tiêu, liên kết, quyết định:** phần thưởng khác nhãn, chứng bằng số trên ví dụ chung. Bản sửa 2: hình mang nhãn ô 9 và hai dãy thắng thua để dòng "$R_1=0$" có nghĩa (mạch 2 §`L01-2-07`); "đáp án" không dùng (danh sách cấm), nhãn ghi "nhãn: ô 9". Bản sửa 3: tiêu đề nối với lịch sử (phần thưởng là một thành phần của $H_t$); hình thêm nhãn "không chỉ ô 9" viết kết luận lên mặt trang (mạch 2 vòng 2). Mục tiêu: 1 (mục tiêu 2 của ghi chú). `L01-2-06` → `L01-2-08`. Gộp (C00, C03, C04b).

#### `L01-2-08` So sánh: học có giám sát và Học tăng cường
- **Dữ liệu:** `data-buoc="tinh-chat"`; hàng hiện dần.
- **Loại (NT30), phần tử mới, ý chính:** so sánh (bảng bốn tiêu chí); không phần tử mới; ý chính: tín hiệu, thời điểm, thứ tự và nguồn dữ liệu đều khác.
- **Mặt trang:**
  | Điểm | Học có giám sát (supervised learning) | Ván từ $p$ |
  |---|---|---|
  | Tín hiệu | nhãn đúng | số 0 hoặc 1 |
  | Thời điểm | ngay với mỗi mẫu | trễ, đến sau X 6 |
  | Thứ tự dữ liệu | mẫu độc lập | có X 4 mới có $q$ |
  | Ai sinh dữ liệu | cho trước | X 1 thì không gặp $q$ |
- **Số đếm:** n = 46 (0 âm tiết + 0 công thức nội dòng + 46 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Bốn khác biệt cùng thấy trên các ván từ $p$. X không nhận nước đúng, chỉ nhận số. Số 1 của ván thắng chỉ đến sau nước X 6. Thế cờ $q$ chỉ xuất hiện sau X 4, nên các cặp quan sát và hành động trong một ván không độc lập. Cách chọn nước quyết định X gặp thế cờ nào: X đánh ô 1 thì không bao giờ gặp $q$. Nguồn: ghi chú bài giảng Bài 01, §2.3, Nhận xét 01.6; Bài giảng gốc (2025–2026), trang 21.
- **Lý do, mục tiêu, liên kết, quyết định:** kết mạch bằng bảng so sánh (NT30); ô ≤ 6 chữ (CELL6). Bản sửa 2: ô viết bằng điều thấy trên ván, bỏ chữ "chuyển" chưa định nghĩa (mạch 2 §`L01-2-08`). Không thêm câu kiểm tra Bài tập 01.2: trang thứ mười của mạch vượt 72 trang sau khi trả trang cài đặt (quyết định 1), và đặt câu hỏi vào trang này vượt trần 60; ván thua ở `L01-2-04` và dòng "$R_1=0$" ở `L01-2-07` đã kiểm cụm tín hiệu học. Bản sửa 3: không thêm "Câu hỏi:" thứ hai: mỗi mạch đúng một câu hỏi, câu hỏi của mạch là `L01-2-04` (quyết định 4 của bản sửa 3). Mục tiêu: 1 (mục tiêu 2 của ghi chú). `L01-2-07` → `L01-3-00` (phản hồi trễ). Sửa (C04c).

### Mạch 3. Phần thưởng và lợi tức (`#/3`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 9 trang, 14 phút)

**Dòng dẫn:** "Tổng phần thưởng sau một nước phân biệt ván thắng với ván thua, và cho phát biểu đầy đủ của bài toán." (23 âm tiết, ≤ 25; câu chủ động, khác khuôn của mạch 2, NT12.)

**Câu chuyện.** Trong cả ván thắng lẫn ván thua từ $p$, phần thưởng của nước đầu tiên bằng 0; mỗi ván là một lượt. Lợi tức cộng mọi phần thưởng đến sau một nước, nên phân biệt được hai ván. Hệ thức $G_t=R_{t+1}+G_{t+1}$ cho phép tính lợi tức ngược từ cuối lượt, và bảng tính ngược cho lợi tức đầu ván là 1 và 0. Giả thuyết phần thưởng biến kỳ vọng của lợi tức thành xác suất thắng, đúng con số của cây ở mạch 1. Tiếp theo là phát biểu đầy đủ của bài toán Tic-tac-toe: thế cờ sau nước đi, quy tắc $\sigma$ của O, luật một bước và mục tiêu của X. Câu hỏi cuối mạch kiểm cả hệ thức đệ quy lẫn nhánh "X thắng" của luật một bước.

**Chu trình khái niệm:** hiện tượng và lượt `L01-3-01` → mô hình hóa `L01-3-02` → tính chất `L01-3-03` → ví dụ tính tay `L01-3-04` (NT23) → giả thiết mô hình hóa có ví dụ `L01-3-05` → phát biểu bài toán `L01-3-06`, `L01-3-07` (luật một bước vẽ trên các nhánh của ví dụ chung, thay cho bước vận dụng) → kiểm tra `L01-3-08` ở cuối mạch (quyết định 5 của bản sửa 3).

#### `L01-3-00` Phần thưởng và lợi tức (điểm vào mạch 3)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-3"`.
- **Mặt trang:** "3."; `h2` "Phần thưởng và lợi tức"; dòng dẫn; `p.strand-keys` "phần thưởng trễ · lợi tức · hệ thức đệ quy · giả thuyết phần thưởng · bài toán Tic-tac-toe"; `so-do-neo-3.svg` (bản chữ, khối 3 tô).
- **Số đếm:** trang tiêu đề mạch, không tính.
- **Ghi chú diễn giả:** Phần thưởng có thể đến muộn: trong ván thắng, số 1 chỉ đến sau nước thứ hai của X. Lợi tức là tổng các phần thưởng đến sau một bước, và có một hệ thức tính nó ngược từ cuối lượt. Các khái niệm đó ghép lại thành phát biểu đầy đủ của bài toán Tic-tac-toe. Nguồn: ghi chú bài giảng Bài 01, §3.
- **Lý do, mục tiêu, liên kết, quyết định:** dòng dẫn viết lại thành câu chủ động (cổng NT, NT12). Bản sửa 2: dòng khóa báo trước nửa sau của mạch (mạch 3, ưu tiên 2; báo cáo toàn bài §5); ghi chú diễn giả bỏ "Mạch này", "Đầu ra" (cổng NT 2). Mục tiêu: 2. `L01-2-08` → `L01-3-01`. Sửa (DT).

#### `L01-3-01` Phần thưởng trễ: hai ván từ $p$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Loại (NT30), phần tử mới, ý chính:** quá trình (hình hai ván song song); phần tử mới: lượt; ý chính: nước đầu chỉ phân biệt được qua phần thưởng về sau.
- **Mặt trang:**
  - hình: `delayed-reward-slide.svg` (vẽ lại, mục 10.2: hai hàng thẳng cột; hàng thắng $p$ → "X 4, O 1" → thế cờ q → "X 6" → X thắng, nhãn "thưởng 0", "thưởng 1", "hết ván"; hàng thua $p$ → "X 1, O 9" → O thắng hàng 7–8–9, nhãn "thưởng 0", "hết ván"; hai nhãn "thưởng 0" đầu thẳng cột; không ký hiệu $S$, $R$ trong hình) (nhãn dài sau sửa: 0)
  - "Mỗi ván là một lượt (episode), dừng sau $T$ nước của X."
  - "Ở cả hai ván, $R_1=0$."
  - "Nước đầu chỉ phân biệt được qua phần thưởng về sau."
- **Số đếm:** n = 28 (26 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Phần thưởng của X là 1 ở chuyển X thắng và 0 ở mọi chuyển khác. Ở ván thua, X đánh ô 1, O đánh ô 9 và thắng bằng hàng 7–8–9; lượt kết thúc sau một bước, $T=1$. Ở ván thắng, nước 4 đã mở hàng 4–5–6, nhưng phần thưởng của bước đầu vẫn bằng 0; lượt kết thúc ở $T=2$. Nguồn: ghi chú bài giảng Bài 01, §3.1, Ví dụ 01.3, Định nghĩa 01.7; Bài giảng gốc (2025–2026), trang 23.
- **Lý do, mục tiêu, liên kết, quyết định:** hiện tượng trước định nghĩa. Bản sửa 2: hình vẽ cả hai ván đang so (mạch 3, ưu tiên 2); hai dòng chữ về từng ván thành nhãn hình; lượt đặt ở đây để `L01-3-02` chỉ còn một phần tử mới (TB11); hình bỏ "S0 = p", "R1 = 0" (NT25). Bản sửa 3: dòng lượt nói $T$ là số nước của X, nên "$T=2$", "$T=1$" ở trang sau đọc được trên hình (mạch 3 vòng 2). Mục tiêu: 2. `L01-3-00` → `L01-3-02`. Sửa (D00).

#### `L01-3-02` Lợi tức (return)
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** công thức có nhãn; phần tử mới: lợi tức; ý chính: lợi tức cộng đủ phần thưởng muộn.
- **Mặt trang:**
  - "**Định nghĩa.** Lợi tức từ bước $t$ của lượt kết thúc tại $T$:"
  - hiển thị: $$G_t=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{R_{t+2}+\dots+R_T}_{(2)}$$
  - "(1) thưởng kế tiếp · (2) về sau" (chú giải)
  - "Ván thắng ($T=2$), ván thua ($T=1$):"
  - hiển thị: $$G_0=\tA{0}+1=1,\qquad G_0=\tA{0}=0$$
  - "**Trực quan.** Thưởng đến muộn vẫn có trọng số 1."
- **Số đếm:** n = 36 (32 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Lợi tức từ bước $t$ cộng mọi phần thưởng sau bước đó, mỗi số với trọng số một. Ở ván thắng, phần thưởng đầu bằng 0 nhưng lợi tức đầu bằng 1; ở ván thua, lợi tức đầu bằng 0. Hai ván có cùng $R_1$ nhưng khác lợi tức. Nguồn: ghi chú bài giảng Bài 01, §3.1, Định nghĩa 01.8, công thức (3.1).
- **Lý do, mục tiêu, liên kết, quyết định:** NT31 cho lợi tức (nhãn, chú giải, thay số, Trực quan). Bản sửa 2: tiêu đề chỉ còn lợi tức (lượt sang `L01-3-01`); thay số cả hai ván; $G_T=0$ chuyển sang `L01-3-03`; dòng Trực quan nói đúng điều định nghĩa khẳng định (mạch 3, ưu tiên 2 và 3). Mục tiêu: 2. `L01-3-01` → `L01-3-03`. Gộp (D01, D02).

#### `L01-3-03` Mệnh đề: hệ thức đệ quy của lợi tức
- **Dữ liệu:** `data-buoc="tinh-chat"` (tính chất đầu tiên của bài toán 1, sau `ung-dung` ở `L01-1-09`).
- **Loại (NT30), phần tử mới, ý chính:** công thức có nhãn và hình ngoặc lồng nhau; phần tử mới: hệ thức đệ quy; ý chính: phần ván còn lại được tóm bằng một số.
- **Mặt trang:**
  - "**Mệnh đề.** Với $t<T$:"
  - hiển thị: $$G_t=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB{G_{t+1}}}_{(2)},\qquad G_T=0$$
  - "(1) thưởng kế tiếp · (2) về sau" (chú giải)
  - hình: `ngoac-loi-tuc.svg` (mới, H14, mục 10.1: hàng ván thắng $p$ → $q$ → X thắng; ngoặc ngoài trùm hai mũi tên, nhãn "từ p: 0 + 1 = 1"; ngoặc trong trùm mũi tên cuối, nhãn "từ q: 1", màu `term-b`; mũi tên đầu nhãn "thưởng 0", màu `term-a`; bàn cuối nhãn "hết thưởng: 0") (nhãn dài: 0)
  - "**Chứng minh.** Tách $R_{t+1}$ khỏi tổng."
  - "**Trực quan.** Một số tóm cả phần ván còn lại."
- **Số đếm:** n = 27 (25 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Hệ thức đúng trên từng lượt cụ thể, với mọi giá trị phần thưởng và mọi cách chọn hành động. Chứng minh chỉ cần tách số hạng đầu của tổng; khi $t=T-1$, phần còn lại là tổng rỗng, nên $G_T=0$. Trên hình, ngoặc ngoài là lợi tức từ $p$, gồm phần thưởng 0 của bước đầu và ngoặc trong, lợi tức 1 từ $q$. Nguồn: ghi chú bài giảng Bài 01, §3.2, Mệnh đề 01.9, công thức (3.2) và chứng minh.
- **Lý do, mục tiêu, liên kết, quyết định:** công thức trung tâm của mạch (NT31, NT32: $\tA$ phần thưởng, $\tB$ phần sau); TB28 (dòng "Chứng minh."). Bản sửa 2: hình ngoặc lồng nhau thay dòng thay số dừng giữa chừng, cho thấy vì sao $G_T=0$ và cùng màu với hai số hạng (mạch 3, ưu tiên 2); bỏ "(Mệnh đề 01.9)" khỏi mặt trang. Bản sửa 3: $G_T=0$ vào công thức hiển thị như một quy ước, câu dẫn còn "Với $t<T$"; nhãn ngoặc ngoài "từ p: 0 + 1 = 1" là dòng thay số trên hình (nhãn số thuần, quyết định 5 của bản sửa 3) (mạch 3 vòng 2). Mục tiêu: 2. `L01-3-02` → `L01-3-04`. Sửa (D02b).

#### `L01-3-04` Ví dụ: tính lợi tức ngược
- **Dữ liệu:** `data-buoc="vi-du"`; các hàng là `fragment` theo thứ tự tính: trong mỗi ván, hàng $t=T$ (trên) trước, rồi xuống $t=0$.
- **Loại (NT30), phần tử mới, ý chính:** quá trình (bảng, mỗi hàng một bước); không phần tử mới; ý chính: mỗi hàng cộng một phần thưởng vào lợi tức hàng trên nó, và lợi tức đầu ván phân biệt hai ván.
- **Mặt trang:**
  - "Tính ngược từ $G_T=0$, mỗi hàng một phép cộng."
  | Ván | $t$ | $R_{t+1}$ | $G_t=R_{t+1}+G_{t+1}$ |
  |---|---|---|---|
  | thắng | $2$ | — | $0$ |
  | thắng | $1$ | $\tA{1}$ | $\tA{1}+\tB{0}=1$ |
  | thắng | $0$ | $\tA{0}$ | $\tA{0}+\tB{1}=1$ |
  | thua | $1$ | — | $0$ |
  | thua | $0$ | $\tA{0}$ | $\tA{0}+\tB{0}=0$ |
  - "Lợi tức đầu ván: 1 và 0, dù $R_1$ như nhau." (fragment)
  - "Robot đi ba lần, mỗi lần −0,1, rồi hút rác +1: $G_3,\dots,G_0=1;\ 0{,}9;\ 0{,}8;\ 0{,}7$."
- **Số đếm:** n = 38 (29 âm tiết + 3 công thức nội dòng + 6 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Bảng đi từ cuối lượt lên đầu: mỗi hàng cộng phần thưởng của bước đó vào lợi tức vừa tính ở hàng trên. Trong Tic-tac-toe mọi phần thưởng trước chuyển cuối bằng 0, nên các lợi tức của một ván bằng nhau. Robot sang phải ba lần, mỗi lần $-0{,}1$, rồi hút rác được $+1$: tính ngược cho 1; 0,9; 0,8; 0,7. Nguồn: ghi chú bài giảng Bài 01, §3.2, Ví dụ 01.3, Ví dụ 01.4.
- **Lý do, mục tiêu, liên kết, quyết định:** ví dụ tính tay duy nhất của mạch (NT23), một phép tính mỗi hàng; robot một dòng kết quả (TB25). Bản sửa 2: trang ví dụ đứng trước trang câu hỏi (mạch 3, ưu tiên 1); dòng đầu nêu ý chính; dòng đóng câu hỏi của mạch; màu $\tA$, $\tB$ như `L01-3-03`; fragment theo thứ tự tính (quyết định 6), khớp thứ tự hàng của bảng. Bản sửa 3: dòng robot cho cả bốn lợi tức $G_3,\dots,G_0$, cho thấy các $G_t$ khác nhau khi phần thưởng khác 0 ở nhiều bước (mạch 3 vòng 2). Không vẽ mũi tên giữa các hàng bảng: bảng HTML, màu `\tB` và fragment theo thứ tự tính đã nối hàng dưới với hàng trên. Mục tiêu: 2. `L01-3-03` → `L01-3-05`. Gộp (D02c, bảng ván của D00).

#### `L01-3-05` Giả thuyết phần thưởng (reward hypothesis)
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** giả thiết mô hình hóa có hình ví dụ; phần tử mới: giả thuyết phần thưởng; ý chính: với mã hóa $(1,0,0)$, kỳ vọng của lợi tức là xác suất thắng của cây ở mạch 1.
- **Mặt trang:**
  - "**Giả thiết:** mọi mục tiêu viết được thành làm lớn kỳ vọng tổng phần thưởng."
  - "Với $(1,0,0)$ cho (thắng, hòa, thua), kỳ vọng của $G_0$ là xác suất thắng."
  - hình: `loi-tuc-sau-x1.svg` (mới, H15, mục 10.1: nhãn trên gốc "một nước, nhiều ván"; gốc "X 1 từ p", ba nhánh "O 4", "O 6", "O 9", mỗi nhánh ghi "O chọn đều"; lá "X 9, thắng: 1", "X 9, thắng: 1", "O thắng: 0"; dưới hình "trung bình: 2/3") (nhãn dài: 0)
- **Số đếm:** n = 29 (27 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Giả thuyết phần thưởng là một giả thiết mô hình hóa: muốn tác tử làm gì, người thiết kế phải viết điều đó thành các con số. Với mã hóa $(1,0,0)$ ở chuyển cuối, lợi tức đầu ván bằng 1 khi X thắng và 0 khi không. Kỳ vọng lấy theo nước trả lời của O: sau X 1, ba lợi tức 1, 1, 0 cho trung bình hai phần ba, đúng con số của cây trò chơi. Mã hóa này coi hòa xấu như thua. Nguồn: ghi chú bài giảng Bài 01, §3.3, Nhận xét 01.10; Sutton và Barto (2018), §3.2.
- **Lý do, mục tiêu, liên kết, quyết định:** nối lợi tức với xác suất thắng của mạch 1. Bản sửa 2: nhãn "Giả thiết:" thay "Nhận xét." để báo đây là lựa chọn mô hình hóa; hình nhánh X 1 là dòng thay số của "kỳ vọng" và cho biết kỳ vọng lấy theo nước của O; không đặt $\tilde s_1$ trong hình (chưa định nghĩa) (mạch 3, ưu tiên 1). Mã hóa $(1,0,-1)$ không lên deck (quyết định 7). Bản sửa 3: "Giả thiết:" theo câu chữ của ghi chú ("viết được thành"); hình có nhãn vấn đề "một nước, nhiều ván", nhánh "O chọn đều" và lá "X 9, thắng: 1" nói vì sao X thắng (mạch 3 vòng 2). Trang chuyển lên ngay sau ví dụ tính tay vì câu hỏi ra cuối mạch. Mục tiêu: 2. `L01-3-04` → `L01-3-06`. Gộp (D03).

#### `L01-3-06` Thế cờ sau nước đi (afterstate)
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** quá trình (hình "một bước của ván"); phần tử mới: thế cờ sau nước đi; ý chính: nước của X quyết định thế cờ sau nước đi, phần ngẫu nhiên chỉ nằm ở nước của O.
- **Mặt trang:**
  - hình: `mot-buoc-cua-van.svg` (bốn bàn: $p$ →"X 4"→ bàn sau X 4, viền đậm, nhãn "sau nước đi" →"O 1", ngoặc "môi trường"→ $q$ →"X 6"→ bàn X thắng, nhãn "thưởng 1", "kết thúc"; sửa khi dựng: nhãn "S0", "S1" thành "thế cờ p", "thế cờ q", ngoặc dưới ba bàn đầu nhãn "một bước, thưởng 0", mục 10.2) (nhãn dài: 0)
  - "**Định nghĩa.** Thế cờ sau nước đi $\tilde s$: ngay sau nước X, đến phiên O."
  - "Chọn nước là chọn $\tilde s$, phần ngẫu nhiên chỉ nằm ở nước của O."
- **Số đếm:** n = 29 (27 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Hình đi qua một bước của ván thắng: X đánh ô 4 tạo thế cờ sau nước đi, O trả lời ô 1, rồi X ở thế cờ $q$. Một bước của X gồm cả nước trả lời của O. X biết chắc thế cờ sau nước mình đi; điều X không biết là O sẽ trả lời ra sao. Nguồn: ghi chú bài giảng Bài 01, §3.4, Định nghĩa 01.11.
- **Lý do, mục tiêu, liên kết, quyết định:** đặt $\tilde s$ trước khi mạch 4, 5 dùng; hình thay ba dòng chữ (NT30). Bản sửa 2: tiêu đề mang tên khái niệm; dòng $\sigma$ chuyển sang `L01-3-07` để trang còn một phần tử mới (TB11, cổng NT 2); dòng thứ hai là lý do mạch 5 cần khi đặt bảng $V$ trên $\tilde s$ (mạch 3, ưu tiên 2); mô tả hình khớp bốn bàn đã vẽ (quyết định 6); "S0", "S1" là ký hiệu trong hình (NT25, cổng NT 2). Tên tiếng Anh ở tiêu đề (NT21). Bản sửa 3: dòng hai nêu công dụng: chọn nước là chọn $\tilde s$ (mạch 3 vòng 2); nhãn ngoặc "một bước, thưởng 0". Mục tiêu: 1, 2. `L01-3-05` → `L01-3-07`. Tách (G02).

#### `L01-3-07` Bài toán Tic-tac-toe: luật một bước và mục tiêu
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** quá trình rẽ nhánh (sơ đồ); phần tử mới: quy tắc $\sigma$ của O; ý chính: hai nhánh cuối xảy ra sau nước của O theo $\sigma$, và X cần làm lớn kỳ vọng của lợi tức.
- **Mặt trang:**
  - hình: `luat-mot-buoc.svg` (mới, H16, mục 10.1: cây quyết định của một bước, xét từ trên xuống; gốc "đến phiên X" → "X đặt quân" → nút "X thắng?": có → lá "thưởng 1, hết ván" (ví dụ "X 6 ở q"); không → nút "bàn đầy?": có → lá "thưởng 0, hòa"; không → bàn viền đậm "sau nước đi" → "O đi" (nhãn phụ "ví dụ: chọn đều") → nút "O thắng hay đầy?": có → lá "thưởng 0, hết ván" (ví dụ "X 1, O 9"); không → lá "thưởng 0, đến phiên X" (ví dụ "X 4, O 1"), mũi tên cong về gốc) (nhãn dài: 0)
  - "O chọn ô trống của $\tilde s$ với xác suất $\sigma(\cdot\mid\tilde s)$ cố định, X không biết."
  - "Mục tiêu của X: chọn nước để làm lớn kỳ vọng của $G_0$."
- **Số đếm:** n = 28 (25 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Luật một bước cho phần thưởng và trạng thái kế tiếp khi biết thế cờ và nước của X; các nhánh được xét từ trên xuống. X thắng ngay thì phần thưởng 1 và ván dừng, như X 6 ở $q$. Bàn đầy thì hòa. Nếu không, O đi theo $\sigma$: O thắng hay bàn đầy thì ván dừng với phần thưởng 0, như X 1, O 9; còn lại thì đến phiên X, như X 4, O 1. X tính được hai nhánh đầu từ luật, nhưng không tính được xác suất của hai nhánh sau. Nguồn: ghi chú bài giảng Bài 01, §3.4, Định nghĩa 01.11.
- **Lý do, mục tiêu, liên kết, quyết định:** chuẩn bị "phân tích một bước cần mô hình" ở mạch 4. Bản sửa 2: sơ đồ rẽ nhánh có nhãn ví dụ thay bảng, cho thấy thứ tự xét và hai nhánh qua $\sigma$ (mạch 3, ưu tiên 1); $\sigma$ đặt ở đây (cổng NT 2, TB11); dòng mục tiêu hoàn tất phát biểu bài toán; các nhãn trong hình bằng chữ (NT25). Bản sửa 3: hình `luat-mot-buoc.svg` đặc tả đủ thứ tự xét, phần thưởng ở mỗi lá và nhánh hòa; dòng $\sigma$ viết rõ "ô trống của $\tilde s$ với xác suất"; nhãn "ví dụ: chọn đều" cho thấy chọn đều chỉ là cách của ví dụ; dòng mục tiêu có "chọn nước", nối sang chính sách (mạch 3 vòng 2). Mục tiêu: 1, 2. `L01-3-06` → `L01-3-08`. Sửa (G02b).

#### `L01-3-08` Lợi tức sau nước thắng
- **Dữ liệu:** `data-buoc="cau-hoi"`; lời giải là `fragment`.
- **Loại (NT30), phần tử mới, ý chính:** câu hỏi nhiều lựa chọn; không phần tử mới; ý chính: số 1 của nước thắng thuộc $G_t$, không thuộc $G_{t+1}$.
- **Mặt trang:**
  - "**Câu hỏi:** nước thắng nhận $R_{t+1}=1$, vậy $G_{t+1}$ bằng (A) 1, (B) 0 hay (C) chưa xác định?"
  - "**Lời giải:** (B), nhánh X thắng kết thúc ván ngay, $T=t+1$, số 1 nằm trong $G_t$." (fragment)
- **Số đếm:** n = 34 (30 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Phương án A lẫn lợi tức sau nước thắng với phần thưởng của nước thắng: số 1 đã nằm trong $R_{t+1}$, nên thuộc $G_t$. Phương án C bỏ qua quy ước tổng rỗng: sau thời điểm kết thúc không còn phần thưởng nào, nên lợi tức bằng 0. Câu hỏi dùng bước tổng quát $t$, không lấy số của bảng trước. Nguồn: ghi chú bài giảng Bài 01, §3.1, Định nghĩa 01.8.
- **Lý do, mục tiêu, liên kết, quyết định:** NT33; hiểu nhầm về $G_T$ dẫn tới lỗi mục tiêu ở mạch 5. Bản sửa 2: đặt sau ví dụ và hỏi một trường hợp tổng quát để bảng không trả lời sẵn (mạch 3, ưu tiên 1). Tiêu đề cụm danh từ (TB6). Bản sửa 3: chuyển ra cuối mạch (quyết định 5 của bản sửa 3): một câu hỏi kiểm cả hệ thức đệ quy và nhánh "X thắng" của luật một bước; lời giải nhắc nhánh đó (mạch 3 vòng 2). Mục tiêu: 2. `L01-3-07` → `L01-4-00`. Thêm.

### Mạch 4. Chính sách, hàm giá trị và mô hình (`#/4`, `data-mach="khai-niem"`, `data-bai-toan="1"`, 13 trang, 25 phút)

**Dòng dẫn:** "Lợi tức chỉ có sau ván, còn trước khi đi X cần một con số cho thế cờ." (18 âm tiết; câu trần thuật nêu lý do của mạch, Đ2, NT12.)

**Câu chuyện.** Ở thế cờ $q$, hai quy tắc chọn nước cho hai xác suất thắng khác nhau, 1 và $\tfrac12$: giá trị của một thế cờ phụ thuộc chính sách. Mọi lịch sử tới $q$ cho cùng giá trị, nên với X quan sát đầy đủ, giá trị ghi được theo thế cờ. Ở $p$, thay vì đi hết cây như mạch 1, X nhìn một nước rồi tra giá trị đã có: phân tích một bước tách giá trị sau một nước thành phần thưởng kế tiếp cộng giá trị của thế cờ kế tiếp, kỳ vọng lấy theo nước đáp của O. Nước tham lam theo phép tính đó là ô 9. Phép tính cần cách chơi của O: một mô hình sai cho nước khác, và không có mô hình thì không tính được; cách còn lại là học từ ván.

**Chu trình khái niệm:** chính sách: ví dụ `L01-4-01` → định nghĩa có thay số `L01-4-02`; giá trị: định nghĩa có thay số trên mọi lịch sử tới $q$ `L01-4-03` → tính chất `L01-4-04`; phân tích một bước: ví dụ tính tay `L01-4-05` (NT23, vấn đề "không đi hết cây" ở tiêu đề) → mệnh đề (4.1) `L01-4-06` → (4.2) `L01-4-07` → ý tưởng chứng minh `L01-4-08` → dùng để chọn nước `L01-4-09`; mô hình: ví dụ `L01-4-10` → định nghĩa có ví dụ `L01-4-11` → câu hỏi `L01-4-12`.

#### `L01-4-00` Chính sách, hàm giá trị và mô hình (điểm vào mạch 4)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-4"`.
- **Mặt trang:** "4."; `h2` "Chính sách, hàm giá trị và mô hình"; dòng dẫn; `p.strand-keys` "chính sách · hàm giá trị · phân tích một bước · nước tham lam · mô hình"; `so-do-neo-4.svg` (bản chữ, khối 4 "Chính sách, giá trị / mô hình" tô).
- **Số đếm:** trang tiêu đề mạch, không tính.
- **Ghi chú diễn giả:** Lợi tức chỉ đo được sau một ván đã chơi. Trước khi đi, X cần đánh giá một thế cờ cho mọi ván có thể xảy ra từ đó. Chính sách và hàm giá trị cho con số đó; phép phân tích một bước tính nó từ giá trị của các thế cờ kế tiếp, và cần một mô hình của O. Nguồn: ghi chú bài giảng Bài 01, §4.
- **Lý do, mục tiêu, liên kết, quyết định:** dòng dẫn có vị ngữ (cổng NT) và lý do (Đ2). Bản sửa 2: ghi chú diễn giả bỏ "Mạch này", "Đầu ra" (cổng NT 2); hình neo giữ sáu khối như mọi trang tiêu đề mạch (TB2), không đổi thành chuỗi năm ô riêng (mạch 4, mục 12, không sửa). Mục tiêu: 3. `L01-3-08` → `L01-4-01`. Sửa (ET).

#### `L01-4-01` Hai cách chọn nước trên thế cờ $q$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Loại (NT30), phần tử mới, ý chính:** so sánh (bảng) và không gian (bàn $q$); phần tử mới: hai quy tắc $\pi_w$, $\pi_u$; ý chính: cùng thế cờ, hai quy tắc, hai xác suất thắng.
- **Mặt trang:**
  - hình: `ban-co-q.svg` (H2; cần thêm đường 4–5–6 nét liền với nhãn "thắng" ở ô 6 và nhãn "hòa" ở ô 9, mục 10.2) (nhãn dài: 0)
  - "$\pi_w$: thắng ngay nếu được, không thì chọn đều."
  - "$\pi_u$: luôn chọn đều."
  | Quy tắc | chọn ô 6 | chọn ô 9 | X thắng |
  |---|---|---|---|
  | $\pi_w$ | $1$ | $0$ | $1$ |
  | $\pi_u$ | $\tfrac12$ | $\tfrac12$ | $\tfrac12$ |
- **Số đếm:** n = 21 (11 âm tiết + 2 công thức nội dòng + 8 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Thế cờ $q$ là thế cờ của ván thắng sau X 4 và O 1, còn ô 6 và ô 9. Quy tắc thứ nhất đánh nước thắng ngay khi có; quy tắc thứ hai chọn đều, không nhìn bàn cờ. Ô 6 hoàn thành hàng 4–5–6; nếu X đánh ô 9, O đánh ô cuối, bàn đầy và không ai thắng. Cột cuối là xác suất X thắng: cùng thế cờ, hai quy tắc cho hai con số. Nguồn: ghi chú bài giảng Bài 01, §4.1, Ví dụ 01.5.
- **Lý do, mục tiêu, liên kết, quyết định:** hiện tượng trước định nghĩa chính sách; thế cờ hai ô trống để mọi diễn biến liệt kê được. Bản sửa 2: cột "X thắng" đưa hiện tượng "cùng thế cờ, hai xác suất thắng" lên ngay ví dụ; tiêu đề cột ghi "chọn ô" để không đọc nhầm; câu "ô 6 hoàn thành hàng…" chuyển vào hình (mạch 4, mục 9). Mục tiêu: 3. `L01-4-00` → `L01-4-02`. Sửa (E00, E00b).

#### `L01-4-02` Chính sách (policy)
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** định nghĩa có thay số; phần tử mới: chính sách; ý chính: chính sách là phân phối trên hành động theo lịch sử.
- **Mặt trang:**
  - "**Định nghĩa.** Chính sách $\pi$ gán cho mỗi lịch sử $h$ một phân phối trên hành động hợp lệ:"
  - hiển thị: $$\pi(a\mid h)\ge0,\qquad \sum_a\pi(a\mid h)=1$$
  - "Với mọi lịch sử $h$ tới thế cờ $q$:"
  - hiển thị: $$\pi_w(6\mid h)=1,\qquad \pi_u(6\mid h)=\tfrac12$$
- **Số đếm:** n = 28 (24 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Chính sách được dùng mọi dữ liệu tác tử có, tức lịch sử. Hai quy tắc $\pi_w$ và $\pi_u$ chỉ dùng thế cờ cuối. Dòng cuối đọc hai số của bảng ở trang ví dụ thành giá trị của chính sách: ở $q$, $\pi_w$ dồn cả xác suất vào ô 6, còn $\pi_u$ chia đều. Nguồn: ghi chú bài giảng Bài 01, §4.1, Định nghĩa 01.12; Bài giảng gốc (2025–2026), trang 26.
- **Lý do, mục tiêu, liên kết, quyết định:** một phần tử mới. Bản sửa 2: dòng thay số thay câu "tất định" (bỏ một thuật ngữ mới thứ hai, mạch 4, mục 10); bỏ câu "chính sách cùng luật xác định xác suất mọi diễn biến" khỏi ghi chú diễn giả (cổng NT 2). Bản sửa 3: dòng thay số viết trên "mọi lịch sử $h$ tới thế cờ $q$", cùng cách viết với `L01-4-03` (mạch 4 vòng 2, mục 6). Mục tiêu: 3. `L01-4-01` → `L01-4-03`. Sửa (E01).

#### `L01-4-03` Hàm giá trị (value function)
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** công thức có nhãn và thay số; phần tử mới: hàm giá trị; ý chính: giá trị là lợi tức trung bình, nên phụ thuộc chính sách.
- **Mặt trang:**
  - "**Định nghĩa.** Giá trị của $\pi$ tại lịch sử $h$:"
  - hiển thị: $$v_\pi(h)=\mathbb E_\pi\big[\underbrace{G_t}_{(1)}\mid \underbrace{H_t=h}_{(2)}\big]$$
  - "(1) lợi tức · (2) điều đã xảy ra" (chú giải)
  - "Với mọi lịch sử tới thế cờ $q$:"
  - hiển thị: $$v_{\pi_u}(h)=\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12,\qquad v_{\pi_w}(h)=1$$
  - "**Trực quan.** Lợi tức trung bình khi đi tiếp theo $\pi$."
- **Số đếm:** n = 37 (33 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Điều kiện $H_t=h$ cố định những gì đã xảy ra; chỉ số $\pi$ dưới kỳ vọng cố định cách chọn từ bước $t$ trở đi. Dưới $\pi_u$, mỗi ván từ $q$ cho lợi tức 1 hoặc 0, còn giá trị bằng một nửa. Lịch sử nào tới $q$ cũng cho cùng hai con số, điều mà mệnh đề kế tiếp phát biểu. Nguồn: ghi chú bài giảng Bài 01, §4.2, Ví dụ 01.6, Định nghĩa 01.13.
- **Lý do, mục tiêu, liên kết, quyết định:** NT31 cho hàm giá trị (nhãn, chú giải, thay số, Trực quan). Bản sửa 2: dòng thay số viết trên "mọi lịch sử tới thế cờ $q$", không dùng $v(q)$ trước khi mệnh đề cho phép; câu hỏi nó để lại là lý do của `L01-4-04` (mạch 4, mục 5); bỏ câu "phản hồi theo luật của môi trường" khỏi ghi chú diễn giả (báo cáo toàn bài §6). Mục tiêu: 3. `L01-4-02` → `L01-4-04`. Sửa (E01b).

#### `L01-4-04` Mệnh đề 01.14: giá trị ghi theo thế cờ để tra lại
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Loại (NT30), phần tử mới, ý chính:** mệnh đề (giả thiết, kết luận, ý tưởng chứng minh); phần tử mới: $v_\pi(s)$; ý chính: lịch sử tới cùng thế cờ có cùng giá trị.
- **Mặt trang:**
  - "**Giả thiết:** X thấy cả bàn, $\sigma$ và $\pi$ chỉ dựa vào thế cờ."
  - "**Kết luận:** mọi lịch sử tới thế cờ $s$ cùng giá trị $v_\pi(s)$."
  - hiển thị: $$v_{\pi_u}(q)=\tfrac12,\qquad v_{\pi_w}(q)=1$$
  - "**Ý tưởng chứng minh.** Tương lai chỉ dựa vào thế cờ."
- **Số đếm:** n = 38 (34 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Ba giả thiết cùng nói một điều: nước của X, nước của O và kết quả mỗi bước chỉ dựa vào thế cờ hiện tại. X thấy cả bàn; O chọn theo quy tắc $\sigma$ cố định dựa trên thế cờ sau nước đi; cả $\pi_w$ và $\pi_u$ chỉ dùng thế cờ cuối. Vì vậy hai lịch sử tới cùng thế cờ có cùng tương lai; dòng hiển thị ghi hai con số ở $q$ của trang trước thành giá trị của thế cờ. Nhờ đó giá trị tính một lần ở $q$ được tra lại ở mọi ván tới $q$. Nguồn: ghi chú bài giảng Bài 01, §4.2, Mệnh đề 01.14, Nhận xét 01.15.
- **Lý do, mục tiêu, liên kết, quyết định:** tính chất của bài toán (NT-RL-14 bước 4); TB28. Bản sửa 2: giả thiết đủ ba điều kiện (mạch 4, mục 5); vế "bằng 0 ở thế cờ kết thúc" chuyển sang chú giải (2) của `L01-4-06`; số hiệu ở tiêu đề để `L01-4-06`, `L01-4-08` tra lại được (báo cáo toàn bài, Cân bằng; tiêu đề không tính âm tiết). Không thêm hình hai lịch sử (quyết định 8). Bản sửa 3: giả thiết "$\sigma$ và $\pi$ chỉ dựa vào thế cờ" đủ cho ý tưởng chứng minh; dòng hiển thị ghi hai số ở $q$ thành giá trị thế cờ (vận dụng); tiêu đề nêu lý do "để tra lại" (mạch 4 vòng 2, mục 5). Mục tiêu: 3. `L01-4-03` → `L01-4-05`. Sửa (G02c).

#### `L01-4-05` Ví dụ: tra giá trị thay vì đi hết cây ở $p$
- **Dữ liệu:** `data-buoc="vi-du"`; bốn hàng bảng là `fragment` theo thứ tự nước 1, 4, 6, 9.
- **Loại (NT30), phần tử mới, ý chính:** cấu trúc (cây hai tầng có giá trị ở lá) và quá trình (bảng một hàng một nước); không phần tử mới; ý chính: không cần đi hết cây, giá trị sau một nước là trung bình giá trị các thế cờ O để lại.
- **Mặt trang:**
  - "Sau nước của X ở $p$: O chọn đều, rồi X theo $\pi_w$ (thắng ngay nếu được)."
  - "Không nước nào thắng ngay: thưởng $\tA{0}$."
  - hình: `cay-gia-tri-p.svg` (H5 đã vẽ: gốc $p$, bốn nhánh X 1, X 4, X 6, X 9; mỗi nhánh ba nhánh O; lá ghi "X thắng: 1", "O thắng: 0", lá X 4 → O 6 ghi "X không thắng: 0"; nhánh X 9 tô; sửa ở mục 10.2: mỗi cạnh O ghi "⅓", bốn trung bình của nhánh X hiện cùng `data-fragment-index` với hàng bảng, lá X 4 → O 1 vẽ thành bàn $q$ thu nhỏ nhãn "đã tính: 1" với tam giác xám nét đứt "không đi tiếp" bên dưới) (nhãn dài: 0)
  | Nước | Tính | Giá trị |
  |---|---|---|
  | $1$ | $\tA{0}+\tfrac13\tB{(1+1+0)}$ | $\tfrac23$ |
  | $4$ | $\tA{0}+\tfrac13\tB{(1+0+0)}$ | $\tfrac13$ |
  | $6$ | $\tA{0}+\tfrac13\tB{(1+1+0)}$ | $\tfrac23$ |
  | $9$ | $\tA{0}+\tfrac13\tB{(1+1+1)}$ | $1$ |
- **Số đếm:** n = 28 (21 âm tiết + 3 công thức nội dòng + 4 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Mỗi hàng lấy trung bình ba giá trị ở lá: 1 nếu sau nước trả lời của O, X còn nước thắng ngay; 0 nếu O vừa thắng hoặc X không còn nước thắng. Hàng nước 4, nhánh O 6: X không có nước thắng ngay; đánh ô 1 thì O thắng, đánh ô 9 thì hòa, nên giá trị 0. Lá X 4 → O 1 là thế cờ $q$: giá trị 1 của nó đã tính, nên không đi tiếp phần cây bên dưới. Đó là chỗ tra giá trị. Bốn con số trùng xác suất thắng đếm trên cây ở phần mở đầu, nhưng mỗi hàng chỉ nhìn một nước. Nguồn: ghi chú bài giảng Bài 01, §4.3, Ví dụ 01.7.
- **Lý do, mục tiêu, liên kết, quyết định:** ví dụ tính tay duy nhất của mạch (NT23), trước mệnh đề; cây có giá trị thay bảng ba cột (Đ4, NT30). Bản sửa 2: tiêu đề nêu vấn đề "không đi hết cây"; dòng hai giải nghĩa số 0 và số $\tfrac13$; màu $\tA$, $\tB$ trong cột "Tính" khớp hai số hạng của (4.1) (mạch 4, mục 2; báo cáo toàn bài Đ-F). Không vẽ "R = 0" vào hình (NT25); hình đã có lá "X không thắng". Bản sửa 3: tiêu đề nêu vấn đề (không đi hết cây); dòng một đúng thứ tự nước; hình ghi "⅓" trên cạnh O, bàn $q$ "đã tính: 1" và tam giác "không đi tiếp" cho thấy chỗ tra, bốn trung bình hiện cùng hàng bảng (mạch 4 vòng 2, mục 1; mục 10.2). Mục tiêu: 3. `L01-4-04` → `L01-4-06`. Gộp (G03, G03c).

#### `L01-4-06` Phân tích một bước (4.1): đánh $a$ rồi theo $\pi$
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Loại (NT30), phần tử mới, ý chính:** công thức có nhãn; phần tử mới: (4.1); ý chính: nhìn trước một nước, kỳ vọng theo nước đáp của O, rồi dùng giá trị đã có.
- **Mặt trang:**
  - "**Giả thiết:** như Mệnh đề 01.14, $s$ chưa kết thúc."
  - "**Mệnh đề.** Kỳ vọng theo nước đáp của O:"
  - hiển thị: $$\mathbb E_\pi[G_t\mid S_t=s,A_t=a]=\mathbb E\big[\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB{v_\pi(S_{t+1})}}_{(2)}\,\big|\,S_t=s,A_t=a\big]$$
  - "(1) thưởng kế tiếp · (2) giá trị sau, 0 khi hết" (chú giải)
  - hiển thị: $$a=9:\quad \tA{0}+\tfrac13\,\tB{(1+1+1)}=1$$
  - "**Trực quan.** Nhìn trước một nước, rồi tra giá trị."
- **Số đếm:** n = 40 (39 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Vế trái là kỳ vọng của lợi tức khi đi nước $a$ ở $s$ rồi theo $\pi$. Vế phải tách lợi tức đó thành phần thưởng kế tiếp và giá trị của thế cờ kế tiếp; khi lượt kết thúc, giá trị kế tiếp bằng 0. Kỳ vọng lấy theo nước đáp của O. Dòng thay số là hàng nước 9 của bảng ở trang ví dụ, cùng màu. Nguồn: ghi chú bài giảng Bài 01, §4.3, Mệnh đề 01.16, công thức (4.1).
- **Lý do, mục tiêu, liên kết, quyết định:** công thức trung tâm (NT31, NT32); số hiệu "(4.1)" ở tiêu đề (NT26, không `\tag`). Bản sửa 2: dòng "Giả thiết:" (NT2, NT5, cổng NT 2); "kỳ vọng theo nước đáp của O" trên mặt trang làm chỗ dựa cho lời giải `L01-4-12` (mạch 4, mục 1; báo cáo toàn bài, Liên kết ví dụ–toán); dòng thay số thành công thức hiển thị cùng màu. Không thêm nhãn (3) cho vế trái: trang chạm trần 40 (n = 40); nghĩa vế trái ở ghi chú diễn giả chỉ giảng lại nhãn "nhìn trước một nước". Bản sửa 3: tiêu đề nêu nghĩa vế trái "đánh $a$ rồi theo $\pi$" (mạch 4 vòng 2, mục 2). Mục tiêu: 3. `L01-4-05` → `L01-4-07`. Sửa (G03b), tách.

#### `L01-4-07` Mệnh đề: phân tích một bước, giá trị của thế cờ
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Loại (NT30), phần tử mới, ý chính:** công thức có nhãn và thay số; phần tử mới: (4.2); ý chính: giá trị của thế cờ là trung bình giá trị các nước theo chính sách, tính ngược được vì thế cờ sau ít ô trống hơn.
- **Mặt trang:**
  - "**Mệnh đề.** Lấy trung bình (4.1) theo $\pi(a\mid s)$ được (4.2):"
  - hiển thị: $$v_\pi(s)=\sum_a\underbrace{\pi(a\mid s)}_{(1)}\,\underbrace{\mathbb E\big[\tA{R_{t+1}}+\tB{v_\pi(S_{t+1})}\mid S_t=s,A_t=a\big]}_{(2)}$$
  - "(1) xác suất chọn, ở $p$ là $\tfrac14$ · (2) vế phải (4.1)" (chú giải)
  - hiển thị: $$v_{\pi_w}(p)=\tfrac14\big(\tfrac23+\tfrac13+\tfrac23+1\big)=\tfrac23$$
  - "**Trực quan.** Thế cờ sau ít ô trống hơn, tính ngược từ thế cờ kết thúc."
- **Số đếm:** n = 38 (35 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Ở $p$ không có nước thắng ngay, nên $\pi_w$ chọn đều bốn nước, mỗi nước xác suất một phần tư. Thay bốn giá trị của bảng ví dụ vào (4.2) cho giá trị của $p$ dưới $\pi_w$ là hai phần ba. Hệ thức không vòng quanh: mỗi thế cờ kế tiếp có ít ô trống hơn, nên tính được từ các thế cờ kết thúc, nơi giá trị bằng 0, ngược lên. Nguồn: ghi chú bài giảng Bài 01, §4.3, Mệnh đề 01.16, công thức (4.2).
- **Lý do, mục tiêu, liên kết, quyết định:** dòng thay số cho (4.2); NT31. Bản sửa 2: chú giải (1) giải thích số $\tfrac14$; dòng Trực quan trả lời "có vòng quanh không" (mạch 4, mục 3). Bản sửa 3: chú giải (1) giữ "xác suất chọn" (thêm "$a$ ở $s$" vượt 4 ký hiệu nội dòng); $v_{\pi_w}(p)=\tfrac23$ dùng lại ở `L01-4-09` (mạch 4 vòng 2, mục 9). Mục tiêu: 3. `L01-4-06` → `L01-4-08`. Tách (G03b).

#### `L01-4-08` Ý tưởng chứng minh: phân tích một bước
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`; năm dòng hiện dần, dựng bằng `<p>` (không `<li>`, để không vượt 4 mục danh sách), công thức hiển thị cùng dòng dẫn của nó.
- **Loại (NT30), phần tử mới, ý chính:** chuỗi lập luận; không phần tử mới; ý chính: hệ thức đệ quy cộng kỳ vọng toàn phần cho (4.1), trung bình theo chính sách cho (4.2).
- **Mặt trang:**
  - "Hệ thức đệ quy:"
  - hiển thị: $$G_t=R_{t+1}+G_{t+1}$$
  - "Kỳ vọng toàn phần theo thế cờ kế tiếp $s'$, tức theo nước đáp của O."
  - "Biết $s'$: kỳ vọng của $G_{t+1}$ là $v_\pi(s')$, Mệnh đề 01.14."
  - "Trung bình theo xác suất chọn: (4.2)."
  - "Nước 9: thưởng 0, ba giá trị sau đều bằng 1."
- **Số đếm:** n = 49 (45 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40; trần 50 theo luật cố định (trang "Ý tưởng chứng minh: …"), giữ ≤ 40 theo quyết định 13.
- **Ghi chú diễn giả:** Dòng một tách phần thưởng kế tiếp khỏi lợi tức. Dòng hai dùng công thức kỳ vọng toàn phần ở trang tiên quyết, với biến điều kiện là thế cờ kế tiếp. Dòng ba là chỗ cần giả thiết của Mệnh đề 01.14: biết thế cờ kế tiếp thì phần còn lại của ván không phụ thuộc cách đã tới đó. Dòng bốn là trung bình có trọng số. Dòng cuối chạy lập luận trên nước 9 ở $p$: phần thưởng kế tiếp 0, giá trị kế tiếp 1 ở cả ba nhánh. Nguồn: ghi chú bài giảng Bài 01, §4.3, đoạn sau Mệnh đề 01.16.
- **Lý do, mục tiêu, liên kết, quyết định:** TB28 (trang "Ý tưởng chứng minh: …"). Bản sửa 2: hệ thức thành công thức hiển thị, hai dòng giữa nêu đúng thứ tự (kỳ vọng toàn phần rồi mới dùng Mệnh đề 01.14) (báo cáo toàn bài, Cân bằng; mạch 4, mục 11); thêm dòng chạy trên ví dụ; số hiệu 01.14 có ở tiêu đề `L01-4-04`; "Dữ liệu" khớp số dòng. Bản sửa 3: câu kỳ vọng toàn phần nói "tức theo nước đáp của O", dòng ví dụ ghi "ba giá trị sau đều bằng 1"; dựng bằng `<p>`; trần 50 của trang "Ý tưởng chứng minh: …" (quyết định 1 của bản sửa 3), ghi ở danh sách ngoại lệ mục 11 (mạch 4 vòng 2, mục 8). Mục tiêu: 3. `L01-4-07` → `L01-4-09`. Thêm.

#### `L01-4-09` Nước tham lam
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** định nghĩa có kết quả; phần tử mới: nước tham lam; ý chính: nước tham lam ở $p$ là 9, và hàm $v$ có thể là một ước lượng.
- **Mặt trang:**
  - "**Định nghĩa.** Nước tham lam (greedy move) theo hàm $v$:"
  - hiển thị: $$a^*\in\arg\max_a\ \mathbb E\big[\tA{R_{t+1}}+\tB{v(S_{t+1})}\mid S_t=s,A_t=a\big]$$
  - "Quy tắc phá hòa: chọn ô số nhỏ nhất."
  - "Ở $p$, theo $v_{\pi_w}$:"
  - hiển thị: $$a^*=9:\quad \tB{1}\;>\;v_{\pi_w}(p)=\tfrac23$$
  - "Hàm $v$ có thể là ước lượng."
- **Số đếm:** n = 30 (26 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Nước tham lam là nước làm lớn nhất vế phải của (4.1) với hàm $v$ cho trước. Ở $p$, bảng của trang ví dụ tính (4.1) cho nước 9 giá trị 1, lớn hơn ba nước còn lại và lớn hơn giá trị $\tfrac23$ của $p$ dưới $\pi_w$ tính bằng (4.2). Quy tắc phá hòa cố định làm cho nước được chọn xác định, và mọi lượt chạy tay của bài dùng cùng quy tắc. Hàm $v$ có thể là giá trị thật của một chính sách hoặc một ước lượng của nó. Nguồn: ghi chú bài giảng Bài 01, §4.3, Định nghĩa 01.17.
- **Lý do, mục tiêu, liên kết, quyết định:** cầu nối sang hàm CHỌN-NƯỚC-THAM-LAM của Thuật toán 01.20. Bản sửa 2: bỏ dòng đổi cách mã hóa (quyết định 7; ghi chú giữ Ví dụ 01.8); thêm kết quả $a^*=9$ và dòng "$v$ có thể là một ước lượng" (cầu sang học giá trị); đặt tên "quy tắc phá hòa" mà `L01-4-10`, mạch 5 dùng (mạch 4, mục 4; báo cáo toàn bài Đ-G). Bản sửa 3: dòng hiển thị $a^*=9:\ 1>v_{\pi_w}(p)=\tfrac23$ cho (4.2) một vai trò; màu `\tA`, `\tB` khớp (4.1). Không thêm câu "nước tham lam rồi theo $\pi_w$ hơn $\pi_w$": ghi chú không phát biểu kết quả đó (quyết định 8 của bản sửa 3, NT3) (mạch 4 vòng 2, mục 3). Mục tiêu: 3. `L01-4-08` → `L01-4-10`. Sửa (G03d), gộp.

#### `L01-4-10` Ví dụ: tính ở $p$ với giả thiết sai về O
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Loại (NT30), phần tử mới, ý chính:** so sánh (bảng hai cột giá trị); phần tử mới: $\hat\sigma$; ý chính: mô hình sai cho nước sai.
- **Mặt trang:**
  - "Giả thiết sai $\hat\sigma$: O đánh ô trống nhỏ nhất, nên không đi ô 9."
  - hình: `cay-sigma-sai.svg` (mới, H19, mục 10.1: khung cây của `cay-gia-tri-p.svg`; bốn cạnh O mà $\hat\sigma$ chọn (O 4 sau X 1; O 1 sau X 4, X 6, X 9) nét đậm, tới lá "X thắng: 1"; bốn lá 0 tô xám, nhãn chung "giả thiết bỏ qua") (nhãn dài: 0)
  | Nước | theo $\hat\sigma$ | O chọn đều |
  |---|---|---|---|
  | $1$ | $1$ | $\tfrac23$ |
  | $4$ | $1$ | $\tfrac13$ |
  | $6$ | $1$ | $\tfrac23$ |
  | $9$ | $1$ | $1$ |
  - "Phá hòa chọn ô 1, thật ra chỉ thắng $\tfrac23$."
- **Số đếm:** n = 30 (23 âm tiết + 2 công thức nội dòng + 5 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Theo $\hat\sigma$, mỗi nước của X có đúng một nước trả lời, vẽ đậm trên hình; trong cả bốn trường hợp X thắng ở nước sau, nên bốn giá trị bằng 1. Đe dọa 7–8–9 biến mất khỏi phép tính vì O không bao giờ đánh ô 9 khi còn ô nhỏ hơn. Phá hòa chọn ô 1, trong khi trên môi trường thật nước đó chỉ thắng với xác suất hai phần ba. Nguồn: ghi chú bài giảng Bài 01, §4.4, Ví dụ 01.9, Nhận xét 01.19.
- **Lý do, mục tiêu, liên kết, quyết định:** hiện tượng trước định nghĩa mô hình; bảng kết quả so sánh, không phải ví dụ tính tay thứ hai (NT23). Bản sửa 2: cột "O đáp" (theo $\hat\sigma$) cho đường tính của bốn số 1; dòng cuối nêu hệ quả, lý do "đe dọa 7–8–9 biến mất" ở ghi chú diễn giả (mạch 4, mục 6; giữ trung vị ≤ 30). Bản sửa 3: tiêu đề nêu vấn đề mà không dùng "mô hình" trước định nghĩa; hình `cay-sigma-sai.svg` (H19) đưa lý do lên mặt trang: mọi lá 0 nằm ngoài đường của $\hat\sigma$; bỏ cột "O đáp" (mạch 4 vòng 2, mục 4). Bản sửa 3: Vòng 3 toàn bài Đ-6: "nên không đi ô 9" đưa lý do bốn giá trị 1 lên mặt trang. Mục tiêu: 3. `L01-4-09` → `L01-4-11`. Sửa (E02a).

#### `L01-4-11` Mô hình (model) của môi trường
- **Dữ liệu:** `data-buoc="khac"`.
- **Loại (NT30), phần tử mới, ý chính:** định nghĩa và cấu trúc (hình hai cách làm); phần tử mới: mô hình; ý chính: phân tích một bước cần mô hình, học từ ván thì không.
- **Mặt trang:**
  - "**Định nghĩa.** Mô hình dự báo phần thưởng, trạng thái kế tiếp."
  - hình: `mo-hinh-hai-cach.svg` (mới, H17, mục 10.1: khối "mô hình" và khối "ván đã chơi"; mũi tên "có mô hình (model-based)" từ khối mô hình tới "phân tích một bước (4.1)"; mũi tên "phi mô hình (model-free)" từ khối ván tới "học giá trị từ ván") (nhãn dài: 0)
  - "**Ví dụ.** Luật cộng O chọn đều: mô hình đúng."
  - "Luật cộng $\hat\sigma$: mô hình sai."
- **Số đếm:** n = 28 (27 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Mô hình nhận trạng thái và hành động, trả về dự báo của phần thưởng và trạng thái kế tiếp. Trong Tic-tac-toe, luật chơi cùng quy tắc chọn của O tạo thành mô hình; luật cùng $\hat\sigma$ là một mô hình sai. Phân tích một bước dùng mô hình để tính trước khi đi; cách làm phi mô hình học từ các ván đã chơi. Nguồn: ghi chú bài giảng Bài 01, §4.4, Định nghĩa 01.18, Nhận xét 01.19; Bài giảng gốc (2025–2026), trang 26.
- **Lý do, mục tiêu, liên kết, quyết định:** bỏ "lập kế hoạch" (một phần tử mới). Bản sửa 2: hình thay bảng `Cách làm | Loại`; dòng "Ví dụ." nối định nghĩa với hai mô hình đã gặp (mạch 4, mục 7); nhãn hình bằng chữ, không ký hiệu (NT25). Bản sửa 3: nhãn đích "phân tích một bước (4.1)", "học giá trị từ ván" (mạch 4 vòng 2, mục 7). Mục tiêu: 3. `L01-4-10` → `L01-4-12`. Sửa (E02).

#### `L01-4-12` Giá trị khi chưa biết đối thủ
- **Dữ liệu:** `data-buoc="cau-hoi"`; lời giải là `fragment`.
- **Loại (NT30), phần tử mới, ý chính:** câu hỏi nhiều lựa chọn; không phần tử mới; ý chính: không có $\sigma$ thì không tính được (4.1), và coi O chọn đều chỉ là đoán.
- **Mặt trang:**
  - "**Câu hỏi:** chưa biết $\sigma$, X tính được (4.1) ở $p$ không?"
  - "(A) có, nhờ luật · (B) có, coi O chọn đều · (C) không"
  - "**Lời giải:** (C), coi O chọn đều là đoán $\sigma$, có thể sai như $\hat\sigma$." (fragment)
- **Số đếm:** n = 39 (35 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Phương án A lẫn các thế cờ có thể tới, mà luật cho biết, với xác suất tới từng thế cờ, mà chỉ $\sigma$ cho biết. Phương án B dễ được chọn vì mọi ví dụ của bài đều cho O chọn đều; nhưng X không biết điều đó, và một mô hình đoán sai như $\hat\sigma$ cho nước khác. (4.1) lấy kỳ vọng theo nước đáp của O, nên phân tích một bước cần mô hình của O. Nguồn: ghi chú bài giảng Bài 01, §4.4, Nhận xét 01.19.
- **Lý do, mục tiêu, liên kết, quyết định:** câu hỏi của mạch (NT33) trên hiểu nhầm thật; tiêu đề cụm danh từ (TB6); mở nhu cầu của mạch 5 (NT13): cách còn lại là học từ ván, nhánh "phi mô hình" của hình `L01-4-11`. Bản sửa 2: lời giải gỡ chỗ mơ hồ của (B) (mạch 4, mục 8); rút lời các phương án để giữ trần 40. Mục tiêu: 3. `L01-4-11` → `L01-5-00`. Thêm.

### Mạch 5. Học giá trị thế cờ bằng sai phân thời gian (`#/5`, `data-mach="chinh"`, `data-bai-toan="1"`, 12 trang, 24 phút)

**Dòng dẫn:** "X ước lượng giá trị thế cờ từ chính các ván đã chơi, không cần biết O." (17 âm tiết; câu chủ động, NT12.)

**Câu chuyện.** Phân tích một bước cần $\sigma$, mà X không có. Nước của O chỉ phản ứng với thế cờ sau nước đi, nên đại lượng của (4.1) chỉ phụ thuộc thế cờ đó; X giữ một bảng $V$ trên các thế cờ đó, khởi tạo bằng phần thưởng cộng giá trị sau, và sửa bảng trong mỗi ván. Phép sửa dời giá trị của một thế cờ về giá trị của thế cờ thật sự tới tiếp trong ván, nên kết quả cuối ván truyền ngược về các nước trước: sau một ván thua từ $p$, $V(\tilde s_1)$ giảm từ 0,5 xuống 0,25. Thuật toán gồm vòng chơi từng ván và ba hàm con; lượt chạy tay ván thứ hai đưa $V(\tilde s_4)$ lên 0,75. Trang cài đặt nêu các điểm cần giữ khi lập trình. Mạch kết bằng đánh giá: điểm dừng, độ chệch, phương sai, chi phí, và việc nước luôn tham lam không có bảo đảm hội tụ.

**Trình tự NT-RL-14 (luật cố định: Bài 01 là bài khái niệm, vòng rút gọn có thêm một trang "Cài đặt"):** tính chất `L01-5-01` → ý tưởng `L01-5-02` → cập nhật tính tay `L01-5-03` → công thức `L01-5-04` → listing `L01-5-05` → chạy tay `L01-5-06` → cài đặt `L01-5-07` → đánh giá `L01-5-08`, `L01-5-09` → câu hỏi `L01-5-10` → bài tập `L01-5-11`. Mọi trang từ `L01-5-01` mang `data-thuat-toan="hoc-gia-tri"`; trang listing mang `data-vai="chinh"`. Ví dụ tính tay của mạch (NT23): chuỗi hai ván từ $p$, ván thua X 1, O 9 (`L01-5-03`) rồi ván thắng X 4, O 1, X 6 (`L01-5-06`). Nếu listing hai cột tràn bề ngang, gộp `L01-5-08` và `L01-5-09` thành một trang đánh giá rồi tách listing (quyết định 1), tổng vẫn 72.

#### `L01-5-00` Học giá trị thế cờ bằng sai phân thời gian (điểm vào mạch 5)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-5"`.
- **Mặt trang:** "5."; `h2` "Học giá trị thế cờ bằng sai phân thời gian"; dòng dẫn; `p.strand-keys` "thế cờ sau nước đi · bảng giá trị · bước học · sai số"; `so-do-neo-5.svg` (bản chữ, khối 5 "Học giá trị" tô).
- **Số đếm:** trang tiêu đề mạch, không tính.
- **Ghi chú diễn giả:** Phân tích một bước tìm được nước 9 ở $p$, nhưng cần xác suất các nước của O. Học giá trị bỏ yêu cầu đó: X học một bảng giá trị từ chính các ván đã chơi. Thuật toán được chạy tay trên hai ván từ $p$, rồi được đánh giá, kể cả giới hạn khi X luôn chọn nước tham lam. Nguồn: ghi chú bài giảng Bài 01, §5.
- **Lý do, mục tiêu, liên kết, quyết định:** dòng dẫn chủ động (NT12). Bản sửa 2: ghi chú diễn giả bỏ "Mạch này", "Đầu ra" (cổng NT 2); hình neo giữ sáu khối như mọi trang tiêu đề mạch (TB2; mạch 5, `L01-5-00`, không sửa thành chuỗi bốn hộp). Mục tiêu: 4 (mục tiêu 5 của ghi chú). `L01-4-12` → `L01-5-01`. Thêm.

#### `L01-5-01` Bảng giá trị trên thế cờ sau nước đi và khởi tạo
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-thuat-toan="hoc-gia-tri"`.
- **Loại (NT30), phần tử mới, ý chính:** tính chất và khởi tạo có nhãn; phần tử mới: bảng $V$; ý chính: (4.1) chỉ phụ thuộc thế cờ sau nước đi, nên ghi được thành bảng, khởi tạo bằng thưởng cộng giá trị sau.
- **Mặt trang:**
  - "**Nhắc lại:** (4.1), xác suất thắng sau một nước, cần $\sigma$ của O."
  - "O chỉ nhìn $\tilde s_a$, nên (4.1) ghi được thành bảng $V(\tilde s_a)$."
  - "X vừa thắng:"
  - hiển thị: $$V=\underbrace{\tA{1}}_{(1)}+\underbrace{\tB{0}}_{(2)}=1$$
  - "(1) thưởng · (2) giá trị sau" (chú giải)
  - "Bàn đầy 0, còn lại 0,5."
- **Số đếm:** n = 39 (36 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Nước của O và kết quả của chuyển chỉ dựa vào thế cờ ngay sau nước của X, nên vế phải của (4.1) cho nước $a$ chỉ phụ thuộc thế cờ $\tilde s_a$; X lập được $\tilde s_a$ bằng luật. Với mã hóa $(1,0,0)$, đại lượng đó là xác suất thắng. Khởi tạo theo đúng hai số hạng của (4.1), cùng màu: thế cờ X vừa thắng có phần thưởng 1 cộng giá trị 0 của thế cờ kết thúc; bàn đầy được 0; thế cờ khác bắt đầu ở 0,5. Nguồn: ghi chú bài giảng Bài 01, §5.1.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14: tính chất của bài toán được khai thác (Đ7). Bản sửa 2: dòng "Nhắc lại:" nêu giới hạn của mạch 4 trên trang nội dung đầu tiên (mạch 5, `L01-5-01`); khởi tạo viết thành công thức có nhãn cùng màu với (4.1) (báo cáo toàn bài Đ-C, NT32); bỏ hình bốn bàn để giữ trần 40 (hình dùng ở `L01-5-03`). Bản sửa 3: dòng nhắc lại nói (4.1) đo gì (xác suất thắng sau một nước); "khởi tạo" chuyển vào tiêu đề (mạch 5 vòng 2). Mục tiêu: 4. `L01-5-00` → `L01-5-02`. Thêm.

#### `L01-5-02` Ý tưởng: dời giá trị về thế cờ sau
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="hoc-gia-tri"`.
- **Loại (NT30), phần tử mới, ý chính:** quá trình (hình hai hàng có mũi tên dời); phần tử mới: mục tiêu của phép dời; ý chính: kỳ vọng theo mô hình được thay bằng thế cờ thật sự tới tiếp, và kết quả cuối ván truyền ngược qua các lần dời.
- **Mặt trang:**
  - hình: `y-tuong-cap-nhat.svg` (H4 đã vẽ, sửa nhỏ ở mục 10.2 theo quyết định 2 của bản sửa 3: hàng trên là ván 1, nhãn đầu hàng "ván 1: thua", bàn "sau X 1" →"O thắng"→ ô "mục tiêu 0", mũi tên cong "dời về"; hàng dưới là ván 2, nhãn "ván 2: thắng", bàn "sau X 4" →"O 1"→"X 6"→ bàn "sau X 6" ghi "1", mũi tên cong "dời về" cùng màu số đó; ở mũi tên "O 1" thêm hai nhánh mảnh màu xám "O 6", "O 9", đầu mút "?", nhãn nhỏ "không cần biết O") (nhãn dài: 0)
  - "Thay kỳ vọng theo mô hình bằng thế cờ thật sự tới tiếp."
  - "Mỗi ván, kết quả lùi thêm một nước."
- **Số đếm:** n = 21 (21 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Sau mỗi nước của X, thế cờ sau nước trước và thế cờ sau nước mới là hai thế cờ liên tiếp của cùng một ván. Giá trị của thế cờ mới là ước lượng mới hơn của điều thế cờ trước cần dự báo, nên giá trị cũ được dời về phía nó. Hàng trên là ván 1: O kết thúc ván ngay sau nước của X, nên mục tiêu bằng 0. Hàng dưới là ván 2: số 1 của thế cờ X vừa thắng đi về thế cờ sau X 4; ván sau, nó lùi thêm một nước, về thế cờ trước đó. Hai nhánh xám là các nước O có thể đã đi: phép cập nhật chỉ dùng nhánh đã xảy ra, nên không cần biết O chọn thế nào. Nguồn: ghi chú bài giảng Bài 01, §5.1.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 5. Bản sửa 2: dòng "truyền ngược" trả lời "chỉ biết ở cuối ván" trên mặt trang (báo cáo toàn bài Đ-E); câu ý tưởng rút ngắn. Không vẽ lại hình theo phương án hai hàng "phân tích một bước / sai phân thời gian" của báo cáo mạch 5: mô tả khớp hình đã vẽ (bản giao việc), ý so sánh đã ở dòng chữ thứ nhất. Bản sửa 3: câu "Mỗi ván, kết quả lùi thêm một nước." thay "truyền ngược" (đúng với listing và Bài tập 01.8(b)); hình H4 sửa nhỏ theo quyết định 2 của bản sửa 3: đổi thứ tự hai hàng theo thứ tự ván, hai nhánh xám "O 6", "O 9" vẽ ra phép thay kỳ vọng bằng nhánh đã xảy ra; nhãn "không cần biết O" thay "không cần σ" (NT25) (mạch 5 vòng 2). Mục tiêu: 4. `L01-5-01` → `L01-5-03`. Thêm.

#### `L01-5-03` Ví dụ: cập nhật sau ván thua
- **Dữ liệu:** `data-buoc="vi-du"`, `data-thuat-toan="hoc-gia-tri"`; ba dòng tính là `fragment`.
- **Loại (NT30), phần tử mới, ý chính:** quá trình (ba dòng tính) và không gian (bốn bàn, ô của $\tilde s_1$ đổi); phần tử mới: bước học $\alpha$; ý chính: một ván thua kéo $V(\tilde s_1)$ từ 0,5 xuống 0,25.
- **Mặt trang:**
  - hình: `bon-the-co-sau-nuoc-di-van-1-slide.svg` (nhỏ, bên phải: bốn bàn "sau X 1", "sau X 4", "sau X 6", "sau X 9", mỗi bàn mũi tên "O chọn", dưới mỗi bàn ghi 0,5; sửa ở mục 10.2: ô "sau X 1" ghi "0,5 → 0,25", phần "→ 0,25" là `fragment` cùng chỉ số với công thức hiển thị, như `L01-5-06`; ba ô kia ghi 0,5 từ đầu)
  - "Bước học (step size) $\tD{\alpha}=0{,}5$: dời nửa đường."
  - "X đánh ô 1 (ô nhỏ nhất), O đánh ô 9 thắng."
  - "mục tiêu: $\tA{0}+\tB{0}$, thưởng 0, ván hết"
  - "sai số: $0-\tC{0{,}5}=-0{,}5$"
  - hiển thị: $$\tC{V(\tilde s_1)}\leftarrow \tC{0{,}5}+\tD{0{,}5}\cdot(-0{,}5)=0{,}25$$
- **Số đếm:** n = 30 (27 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Bước học một nửa nghĩa là mỗi lần dời một nửa khoảng cách tới mục tiêu. Bốn giá trị ở $p$ bằng nhau, nên X đánh ô 1 theo quy tắc phá hòa. Ván bắt đầu ở $p$, nên khi X chọn nước chưa có thế cờ trước để cập nhật. O đánh ô 9 và thắng bằng đường 7–8–9: mục tiêu là phần thưởng 0 cộng giá trị 0 của ván đã hết. Ba số 0,5 khác vai, phân biệt bằng màu: giá trị cũ tím, bước học xanh lục, còn $-0{,}5$ là sai số. Nguồn: ghi chú bài giảng Bài 01, §5.1, Ví dụ 01.10.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 5: cập nhật tính tay (mục tiêu, sai số, giá trị mới) trước công thức (TB31); NT23. Bản sửa 2: $\alpha$ có tên và nghĩa, tên tiếng Anh đặt ở lần đầu này (mạch 5, `L01-5-03`; cổng NT 2); mục tiêu viết $0+0$ để thấy thưởng cộng giá trị; ba số 0,5 phân biệt bằng màu $\tC$, $\tD$ và các nhãn dòng "mục tiêu:", "sai số:" (quyết định 9; giữ $\alpha=0{,}5$, TB25); bỏ dòng "Tính lại". Giữ hình bảng đã vẽ, không đổi sang trục số (trang ở trần 30). Bản sửa 3: bốn bàn đều ghi 0,5 (lý do X đánh ô 1), "→ 0,25" là fragment; "(ô nhỏ nhất)" thay "(phá hòa)"; mục tiêu tô hai màu $\tA{0}+\tB{0}$ như khởi tạo (NT32) (mạch 5 vòng 2). Bản sửa 3: Vòng 3 toàn bài Đ-9: ô "sau X 1" ghi "0,5 → 0,25", phần mới hiện cùng công thức. Mục tiêu: 4. `L01-5-02` → `L01-5-04`. Thêm.

#### `L01-5-04` Phép cập nhật sai phân thời gian (temporal difference)
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="hoc-gia-tri"`.
- **Loại (NT30), phần tử mới, ý chính:** công thức có nhãn; phần tử mới: (5.1); ý chính: dời giá trị cũ một phần $\alpha$ của sai số về mục tiêu.
- **Mặt trang:**
  - "$\tilde s'$ là thế cờ X vừa chọn:"
  - hiển thị: $$\tC{V(\tilde s)}\leftarrow\underbrace{\tC{V(\tilde s)}}_{(1)}+\underbrace{\tD{\alpha}}_{(2)}\underbrace{\big[\underbrace{\tB{V(\tilde s')}}_{(3)}-\tC{V(\tilde s)}\big]}_{(4)}\qquad(5.1)$$
  - "(1) cũ, thế cờ trước · (2) bước học · (3) mục tiêu · (4) sai số TD (TD error)" (chú giải)
  - "$\tilde s'$ sau X 6: $0{,}5+0{,}5\,(1-0{,}5)=0{,}75$."
  - "**Trực quan.** Sai số: hiệu hai ước lượng liên tiếp."
- **Số đếm:** n = 39 (36 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** $\tilde s$ là thế cờ sau nước trước của X, $\tilde s'$ là thế cờ sau nước X vừa đi; nếu O kết thúc ván, mục tiêu thay bằng 0. Phần thưởng không có số hạng riêng vì nó đã nằm trong giá trị của $\tilde s'$, như khởi tạo $1+0$. Hiệu trong ngoặc là sai số TD, hiệu giữa hai ước lượng ở hai thời điểm liên tiếp; vì vậy phép cập nhật có tên sai phân thời gian. Nguồn: ghi chú bài giảng Bài 01, §5.1, công thức (5.1).
- **Lý do, mục tiêu, liên kết, quyết định:** công thức trung tâm của mạch (NT31: bốn nhãn, chú giải, thay số, Trực quan; NT32: bốn màu). Bản sửa 2: câu dẫn định nghĩa $\tilde s'$; nhãn (4) "sai số TD" cho ngoặc vuông, nên $\delta$ của listing có chỗ dựa; dòng Trực quan giải thích tên "sai phân thời gian"; dòng thay số nói rõ mục tiêu thay bằng 0 (mạch 5, `L01-5-04`; báo cáo toàn bài, Liên kết ví dụ–toán); "(step size)" chuyển sang `L01-5-03`. Bản sửa 3: nhãn (1) "cũ, thế cờ trước" cho $\tilde s$ nghĩa trên trang; dòng thay số nói "mục tiêu 0"; số (5.1) đặt trong công thức hiển thị (mạch 5 vòng 2). Bản sửa 3: Vòng 3 toàn bài Đ-3: nhãn (3) viết trong công thức; dòng thay số dùng trường hợp có $\tilde s'$ (ván 2, sau X 6, mục tiêu 1); trường hợp O kết thúc ván ở `L01-5-03` và chú thích listing. Mục tiêu: 4. `L01-5-03` → `L01-5-05`. Thêm.

#### `L01-5-05` Thuật toán: học giá trị thế cờ bằng sai phân thời gian
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="hoc-gia-tri"`, `data-vai="chinh"`.
- **Loại (NT30), phần tử mới, ý chính:** giả mã hai cột; phần tử mới: thuật toán; ý chính: một vòng chơi từng ván và ba hàm con.
- **Mặt trang (ngoài khối `<pre>`):**
  - "**Đầu vào:** thế cờ xuất phát $s_0$, bước học $\alpha\in(0,1]$, số ván $N$."
  - "**Đầu ra:** bảng $V$ ước lượng xác suất thắng sau mỗi nước, khi O cố định."
- **Listing** (`div.algo-listing-cols.code-left`, hai cột, mỗi cột ≤ 14 dòng, thụt lề bằng TAB trong deck (ở đây viết bằng bốn dấu cách), tên hàm `span.algo-name`, chú thích `span.algo-comment` sau ▷; tiêu đề trang mang "Thuật toán 01.20" trong ghi chú diễn giả):

  Cột 1 (14 dòng):
  ```
  HỌC-GIÁ-TRỊ(s₀, α, N)
      V ← bảng rỗng
      lặp N lần: CHƠI-MỘT-VÁN(s₀, không có)   ▷ chưa có thế cờ trước
      trả về V
  CHƠI-MỘT-VÁN(s, s̃_trước)
      lặp:
          s̃ ← CHỌN-NƯỚC-THAM-LAM(s)
          nếu có s̃_trước:              ▷ (5.1), s̃' = s̃ vừa chọn
              CẬP-NHẬT-GIÁ-TRỊ(s̃_trước, V(s̃))
          nếu s̃ kết thúc: dừng          ▷ giữ 1 hoặc 0, không sửa
          s ← s̃ sau nước của O
          nếu s kết thúc:                ▷ O thắng, bàn đầy
              CẬP-NHẬT-GIÁ-TRỊ(s̃, 0); dừng
          s̃_trước ← s̃
  ```
  Cột 2 (13 dòng):
  ```
  CHỌN-NƯỚC-THAM-LAM(s)
      với mỗi ô trống a của s, tăng dần:
          s̃_a ← s sau khi X đánh ô a
          nếu s̃_a chưa có trong V:
              V(s̃_a) ← GIÁ-TRỊ-BAN-ĐẦU(s̃_a)
      trả về s̃_a có V lớn nhất    ▷ bằng nhau: ô nhỏ nhất
  CẬP-NHẬT-GIÁ-TRỊ(s̃, m)
      δ ← m − V(s̃)                  ▷ sai số TD
      V(s̃) ← V(s̃) + α·δ
  GIÁ-TRỊ-BAN-ĐẦU(s̃)
      nếu X có ba quân thẳng hàng: trả về 1
      nếu bàn đầy: trả về 0
      trả về 0,5
  ```
  `s̃_trước`, `s̃_a`, `s₀` viết bằng `<sub>` trong `<pre data-noescape>`. Thứ tự các dòng thân vòng lặp của CHƠI-MỘT-VÁN trùng dòng 2.1–2.6 của Thuật toán 01.20; dòng 1 của ghi chú ("nếu không cho $\tilde s_{\text{trước}}$ …") ứng với đối số "không có" ở thân chính, hai cách viết tương đương. Chú thích ▷ ở dòng cập nhật nối $\tilde s'$ của (5.1) với biến của listing (Đ9).
- **Số đếm:** n = 29 (25 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40; khối `<pre>` giới hạn theo dòng (NT-RL-14 bước 6). **Phương án dự phòng:** nếu hai cột tràn bề ngang ở 0.752em, tách thành hai trang cùng tiêu đề và gộp hai trang đánh giá `L01-5-08`, `L01-5-09` thành một (quyết định 1); không thu nhỏ chữ.
- **Ghi chú diễn giả:** Đây là Thuật toán 01.20 của ghi chú. Thân chính chơi $N$ ván từ cùng thế cờ xuất phát. Trong một ván, mỗi nước của X gồm ba việc: chọn nước tham lam, dời giá trị của thế cờ sau nước trước về giá trị của thế cờ vừa chọn, và dừng nếu X vừa thắng hay bàn đầy; thế cờ kết thúc giữ giá trị khởi tạo. Sau nước của O, nếu ván kết thúc thì mục tiêu là 0. Hàm chọn nước gán giá trị ban đầu cho thế cờ gặp lần đầu; hàm cập nhật là (5.1). Nguồn: ghi chú bài giảng Bài 01, §5.2, Thuật toán 01.20.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 6, TB31. Bản sửa 2: "thế cờ xuất phát $s_0$" thay "thế cờ đầu" (trùng tên với thế cờ đầu của bài tổng hợp, cổng NT 2); chú thích ▷ "giữ 1 hoặc 0, không sửa" gắn dòng dừng với khởi tạo; chú thích ▷ ở thân chính nói vì sao truyền "không có"; chú thích cập nhật rút ngắn; "sai số TD" khớp nhãn (4) của `L01-5-04` (mạch 5, `L01-5-05`). Mục tiêu: 4. `L01-5-04` → `L01-5-06`. Thêm.

#### `L01-5-06` Chạy tay: ván thứ hai từ $p$
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="hoc-gia-tri"`; năm `tr.trace-step.fragment` với `data-fragment-index` 1–5; mỗi bàn của hình là `fragment` cùng chỉ số với hàng tương ứng (chỉ thêm, không ẩn); nhãn "0,5 → 0,75", chữ "đổi" và mũi tên cong "dời về" là `fragment` riêng chỉ số 4, để hình không lộ kết quả của hàng 4.
- **Loại (NT30), phần tử mới, ý chính:** quá trình (dải bàn cờ và bảng vết); không phần tử mới; ý chính: một ván thắng đưa $V(\tilde s_4)$ từ 0,5 lên 0,75.
- **Mặt trang:**
  - "$\alpha=0{,}5$, $V(\tilde s_1)=0{,}25$, ba nước kia 0,5."
  - hình: `dai-ban-chay-tay.svg` (H6 đã vẽ: "thế cờ p" →"X 4"→ bàn sau X 4, dưới ghi "0,5 → 0,75" và "đổi" →"O 1"→ "thế cờ q" →"X 6"→ bàn X thắng, ô "1"; mũi tên cong "dời về" từ bàn X thắng về bàn sau X 4) (nhãn dài: 0)
  | Lời gọi | Kết quả |
  |---|---|
  | CHỌN-NƯỚC-THAM-LAM($p$) | $\tilde s_4$ |
  | O đánh ô 1 | $q$, nhớ $\tilde s_4$ |
  | CHỌN-NƯỚC-THAM-LAM($q$) | mới: X 6 1, X 9 0,5 → X 6 |
  | CẬP-NHẬT-GIÁ-TRỊ($\tilde s_4$, 1) | sai số 0,5; 0,5 → 0,75, đổi |
  | $\tilde s$ kết thúc | X thắng, dừng |
- **Số đếm:** n = 29 (4 âm tiết + 2 công thức nội dòng + 23 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Hàng một: ô 4, ô 6 và ô 9 cùng 0,5, lớn hơn 0,25 của ô 1, nên phá hòa chọn ô 4. Hàng hai: O đánh ô 1, thế cờ $q$ chưa kết thúc, nên thế cờ sau X 4 được nhớ làm thế cờ trước của nước sau. Hàng ba: hai thế cờ sau nước từ $q$ được gặp lần đầu, nên nhận giá trị khởi tạo; thế cờ sau X 6 có ba quân X thẳng hàng nên nhận 1. Hàng bốn là phép cập nhật duy nhất của ván: sai số $1-0{,}5$, giá trị mới $0{,}5+0{,}5\cdot0{,}5$. Hàng năm: thế cờ vừa chọn là thế cờ kết thúc, ván dừng và giá trị của nó không bị sửa. Nguồn: ghi chú bài giảng Bài 01, §5.3, Ví dụ 01.11.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 6: chạy tay ngay sau listing, mỗi lượt bấm một hàm con, phần đổi được tô kèm chữ "đổi" (TB16, TB17, TB29); dải bàn cờ (Đ10, NT30). Bản sửa 2: các bàn của hình hiện cùng hàng của bảng để hình không lộ trước kết quả; hàng ba nói hai giá trị đến từ khởi tạo; hàng bốn có sai số (mạch 5, `L01-5-06`); bỏ "phá hòa" ở hàng một để giữ trần. Không thêm cột "thế cờ trước" (trần 30). Số khớp `ma-ghi-chu.py` (`V[s_tilde[4]] == 0.75`). Bản sửa 3: nhãn "0,5 → 0,75", "đổi", mũi tên "dời về" là fragment chỉ số 4; hàng 3 ghi thế cờ được chọn "→ X 6" (mạch 5 vòng 2). Ký hiệu trong ô bảng đo bằng `dem_mat_do.py` (quyết định 6 của bản sửa 3). Mục tiêu: 4. `L01-5-05` → `L01-5-07`. Thêm.

#### `L01-5-07` Cài đặt: học giá trị thế cờ
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-thuat-toan="hoc-gia-tri"`.
- **Loại (NT30), phần tử mới, ý chính:** danh sách điểm lưu ý (bốn mục, không mã); không phần tử mới; ý chính: những gì phải giữ để chương trình cho đúng các số của lượt chạy tay.
- **Mặt trang:**
  - "Khóa: chuỗi chín ô."
  - "Gặp lần đầu: ghi khởi tạo."
  - "O kết thúc ván: mục tiêu 0."
  - "Kiểm: O cố định, hai ván từ $p$: 0,25 rồi 0,75."
- **Số đếm:** n = 28 (27 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Trong mã của ghi chú, một thế cờ là chuỗi chín ký tự X, O hoặc dấu chấm, và bảng là một từ điển có khóa là chuỗi đó. Hàm đọc giá trị ghi giá trị khởi tạo cho thế cờ chưa có trong bảng. Thế cờ kết thúc chỉ làm mục tiêu, không bao giờ được dời; khi O kết thúc ván, mục tiêu là 0, không đọc giá trị của bàn đó trong bảng. Để kiểm mã, cố định nước của O như hai ván của ví dụ (O 9 rồi O 1): hai ván từ $p$ phải cho đúng 0,25 rồi 0,75. Nguồn: ghi chú bài giảng Bài 01, §5.4 (khối mã).
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 7; trang "Cài đặt" của bài khái niệm theo luật cố định (quyết định 1; báo cáo toàn bài Đ-I; mạch 5, trang đề xuất L01-5-06b); không mã, bốn mục (TB13). Bản sửa 3: bỏ "hạt giống" (thuật ngữ mới không lý do); hai mục mới là chỗ dễ cài sai (mục tiêu 0 khi O kết thúc ván) và phép thử đơn vị bằng lượt chạy tay (mạch 5 vòng 2). Mục tiêu: 4. `L01-5-06` → `L01-5-08`. Thêm.

#### `L01-5-08` Đánh giá: điểm dừng và độ chệch
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="hoc-gia-tri"`.
- **Loại (NT30), phần tử mới, ý chính:** nhận định có điều kiện (ba dòng); không phần tử mới; ý chính: bảng đứng yên ở trung bình mục tiêu; mục tiêu có thể là ước lượng nên chệch; một ván đơn lẻ dao động mạnh.
- **Mặt trang:**
  - "**Nhận xét.** Lần dời lên, xuống triệt tiêu khi $V$ bằng trung bình mục tiêu."
  - "**Lưu ý:** mục tiêu $V(\tilde s')$ còn 0,5 khởi tạo (X 9 ở $q$): chệch (bias)."
- **Số đếm:** n = 30 (27 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Phép cập nhật dời $V(\tilde s)$ về mục tiêu một phần $\alpha$; khi qua nhiều ván mục tiêu trung bình bằng chính $V(\tilde s)$, các lần dời lên và dời xuống triệt tiêu nhau và giá trị không còn đổi. Trung bình đó lấy theo nước đáp của O qua nhiều ván, như kỳ vọng trong (4.1). Mục tiêu là giá trị của thế cờ sau trong bảng; thế cờ đó có thể chưa được sửa lần nào và vẫn mang 0,5 khởi tạo, như thế cờ sau X 9 ở $q$ trong ván thứ hai, nên mục tiêu lệch khỏi xác suất thắng thật. Nguồn: ghi chú bài giảng Bài 01, §5.1 (mục tiêu là ước lượng mới hơn), câu hỏi tự kiểm tra 1 của §5; đề xuất bổ sung ghi chú ở mục 13.5 (NT3).
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 8. Bản sửa 2: nhãn "Nhận xét." thay "Bảo đảm:" (mô tả điểm dừng không phải bảo đảm, cổng NT 2; mạch 5, `L01-5-07`); ví dụ 0,25 chuyển sang phương sai, độ chệch nêu định tính theo quyết định 10 (mục tiêu là $V$ của thế cờ sau, có thể chỉ là ước lượng), không lấy số từ lời giải Bài tập 01.8 (báo cáo toàn bài Đ-B). Ghi chú §5.4 chỉ có "Chi phí" và "Hội tụ": hai dòng đầu dựa trên §5.1 và câu hỏi tự kiểm tra của §5, kèm đề xuất bổ sung ghi chú (mục 13.5). Bản sửa 3: dòng Nhận xét nói điều kiện dừng và trung bình lấy theo nước O (nối (4.1)); độ chệch có ví dụ X 9 ở $q$ từ lượt chạy tay, không lấy số từ lời giải bài tập; phương sai chuyển sang `L01-5-09` (mạch 5 vòng 2). Nguồn: ghi chú §5.4, đoạn sau danh sách Chi phí, Hội tụ. Bản sửa 3: Vòng 3 toàn bài Đ-5: dòng Nhận xét nêu lý do điểm dừng (các lần dời triệt tiêu); Lưu ý nêu chệch cụ thể ($V(\tilde s')$ còn 0,5 khởi tạo). Mục tiêu: 4. `L01-5-07` → `L01-5-09`. Thêm.

#### `L01-5-09` Hội tụ: phương sai, chi phí và nước luôn tham lam
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="hoc-gia-tri"`.
- **Loại (NT30), phần tử mới, ý chính:** nhận định có số; không phần tử mới; ý chính: phép cập nhật rẻ, bước học dưới 1 giảm dao động, nhưng luôn tham lam thì không bảo đảm hội tụ.
- **Mặt trang:**
  - "Một ván thua: $V(\tilde s_1)=0{,}25$ dù thắng $\tfrac23$: phương sai (variance)."
  - "Bước học cố định dưới 1: bớt dao động, vẫn theo kịp O đổi dần."
  - "Mỗi cập nhật $O(1)$, bảng tối đa $3^9$ ô."
  - "**Lưu ý:** luôn tham lam chỉ sửa thế cờ X chọn: không chắc hội tụ."
- **Số đếm:** n = 49 (45 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Ở ván thua, mục tiêu 0 là số đúng của ván đó, nhưng một ván không đại diện cho mọi nước đáp của O: sau X 1, X thắng với xác suất hai phần ba. Mỗi lần cập nhật gồm một phép trừ, một phép nhân và một phép cộng; bảng chỉ cần các thế cờ ngay sau nước của X, không quá $3^9$ ô. Với bước học 1, một ván thua đưa $V(\tilde s_1)$ về 0 và xóa hết ước lượng cũ; bước học dưới 1 chỉ kéo giá trị đi một phần. Một thế cờ X không bao giờ chọn thì giá trị của nó không bao giờ đổi, nên bảng có thể dừng ở con số sai. Nguồn: ghi chú bài giảng Bài 01, §5.4, câu hỏi tự kiểm tra 1 của §5.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 8; nhận định hội tụ kèm điều kiện. Bản sửa 2: dòng bước học nối phương sai của trang trước với lựa chọn $\alpha<1$ (mạch 5, `L01-5-08`); bỏ số 2 738 khỏi mặt trang (ghi chú giữ) để giữ dòng ngắn. Bản sửa 3: tiêu đề "Hội tụ: …" (quyết định 1 của bản sửa 3, trần 50, ngoại lệ mục 11), nhận dòng phương sai; dòng bước học nói vì sao $\alpha<1$ (mạch 5 vòng 2). Bản sửa 3: Vòng 3 toàn bài Đ-1: dòng bước học cố định nói cả hai mặt (bớt dao động, theo kịp O đổi dần, ghi chú §6.3), làm chỗ dựa cho câu 3 của `L01-7-04`. Mục tiêu: 4. `L01-5-08` → `L01-5-10`. Thêm.

#### `L01-5-10` Nước đầu tiên của ván thứ ba
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="hoc-gia-tri"`; lời giải là `fragment`.
- **Loại (NT30), phần tử mới, ý chính:** câu hỏi nhiều lựa chọn trên bảng số; không phần tử mới; ý chính: nước tham lam đi theo bảng, không theo giá trị thật, và ô 9 chưa được thử.
- **Mặt trang:**
  | Nước ở $p$ | 1 | 4 | 6 | 9 |
  |---|---|---|---|---|
  | $V$ sau hai ván | 0,25 | 0,75 | 0,5 | 0,5 |
  - "**Câu hỏi:** ván thứ ba, X đánh ô nào: (A) 1, (B) 4, (C) 9?"
  - "**Lời giải:** (B), ô 9 chưa thử nên vẫn 0,5." (fragment)
- **Số đếm:** n = 30 (25 âm tiết + 0 công thức nội dòng + 5 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Ván thứ ba cũng bắt đầu ở $p$; ô 4 có giá trị lớn nhất. Phương án A đến từ việc nhớ quy tắc phá hòa mà quên bảng đã đổi. Phương án C đến từ trực giác rằng ô 9 thắng chắc, nhưng X không biết điều đó: bảng chưa có dữ liệu nào về ô 9. X đánh ô 4 lần nữa. Nguồn: ghi chú bài giảng Bài 01, §6.1, Ví dụ 01.12.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 10, NT33. Bản sửa 2: lời giải nói vì sao không chọn ô 9, đúng giới hạn mở mạch 6 (mạch 5, `L01-5-09`). Bản sửa 3: số trong bảng viết chữ thường, không KaTeX (mạch 5 vòng 2). Mục tiêu: 4, 5. `L01-5-09` → `L01-5-11`. Thêm.

#### `L01-5-11` Bài tập: đối xứng của bàn cờ (Bài tập 01.16)
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="hoc-gia-tri"`.
- **Loại (NT30), phần tử mới, ý chính:** đề bài tập; phần tử mới: phép đối xứng; ý chính: vận dụng bảng $V$ và phép cập nhật vào thế cờ đối xứng.
- **Mặt trang:**
  - "Tám phép đối xứng (symmetry): bốn phép quay, bốn phép lật."
  - "**Câu hỏi:** (a) Nêu cách sửa quá trình học để tận dụng đối xứng."
  - "(b) Nêu những điểm mà thay đổi đó cải thiện."
  - "(c) Đối thủ không tận dụng đối xứng: X có nên tận dụng?"
  - "(d) Thế cờ đối xứng có nhất thiết cùng giá trị?"
- **Số đếm:** n = 59 (59 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Đề lấy từ Bài tập 01.16 của tập bài tập (Sutton và Barto 2018, Bài tập 1.2); lời giải ở tập bài tập. Bốn phép quay quanh tâm kể cả phép quay $0^\circ$; bốn phép lật qua hàng giữa, cột giữa và hai đường chéo. Bài kiểm việc dùng bảng $V$ của Thuật toán 01.20: một ô của bảng có thể đứng cho cả một lớp thế cờ đối xứng. Gợi ý: xét hai thế cờ là ảnh của nhau qua một phép quay, rồi hỏi phép cập nhật (5.1) sửa mấy ô của bảng. Nguồn: tập bài tập Bài 01, Bài tập 01.16; Sutton và Barto (2018), Bài tập 1.2, §1.5, trang 12.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 10; đề rút từ `exercises.md` a4ee3a0, giữ bốn câu (a)–(d) và động từ "Nêu"; (b) theo đúng câu chữ của tệp ("Nêu những điểm mà thay đổi đó cải thiện"). Bản sửa 2: nhãn "Câu hỏi:" chuyển từ dòng dữ kiện sang câu (a) (cổng NT 2); dòng dữ kiện có "(bốn phép quay, bốn phép lật)" (mạch 5, `L01-5-10`). Ghi chú diễn giả có dòng "Gợi ý:" (NT-RL-10). Mục tiêu: 3, 4 (mục tiêu 4, 5 của ghi chú). `L01-5-10` → `L01-6-00`. Thêm.

### Mạch 6. Thăm dò bằng nước ε-tham lam (`#/6`, `data-mach="cai-tien"`, `data-bai-toan="1"`, 12 trang, 20 phút)

**Dòng dẫn:** "Luôn chọn nước có giá trị lớn nhất có thể bỏ qua mãi một nước tốt hơn." (17 âm tiết.)

**Câu chuyện.** Sau hai ván, X luôn chọn ô 4, trong khi X thắng chắc sau ô 9; giá trị của một ô chỉ đổi khi X đi ô đó, nên $V(\tilde s_9)$ vẫn 0,5. Khai thác và thăm dò cho tên của vấn đề; nước ε-tham lam cho mọi nước một xác suất dương. Nước thăm dò không làm mục tiêu cho thế cờ trước nó, vì mục tiêu ước lượng ván khi X chơi tốt nhất; thuật toán chỉ đổi hai dòng. Một ván thăm dò từ $p$ đưa $V(\tilde s_9)$ lên 0,75, ngang ô 4; khi các giá trị hội tụ, ô 9 có giá trị 1 và thành nước tham lam: giới hạn ở trang đầu được gỡ. Với bốn giả thiết, các giá trị hội tụ tới xác suất thắng khi X chơi tốt nhất; ε nhỏ thì phải qua $p$ nhiều lần mới thử ô 9.

**Trình tự NT-RL-14 (vòng rút gọn của cải tiến):** giới hạn có số `L01-6-01` → khái niệm `L01-6-02` → ý tưởng `L01-6-03`, `L01-6-04` → listing có dòng đổi tô `L01-6-05` → chạy tay `L01-6-06` → đánh giá `L01-6-07` → câu hỏi `L01-6-08` → bài tập `L01-6-09` → bài tập tổng hợp có lời giải `L01-6-10`, `L01-6-11` (TB32). Mọi trang từ `L01-6-01` mang `data-thuat-toan="epsilon-tham-lam"`; trang listing mang `data-vai="cai-tien"`. Ví dụ tính tay của mạch (NT23): ván thăm dò X 9, O 1, X 6 (`L01-6-06`); thanh xác suất ở `L01-6-03` là thay số của công thức.

#### `L01-6-00` Thăm dò bằng nước ε-tham lam (điểm vào mạch 6)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-6"`.
- **Mặt trang:** "6."; `h2` "Thăm dò bằng nước ε-tham lam"; dòng dẫn; `p.strand-keys` "khai thác · thăm dò · nước ε-tham lam · nước thăm dò"; `so-do-neo-6.svg` (bản chữ, khối 6 "Thăm dò" tô).
- **Số đếm:** trang tiêu đề mạch, không tính.
- **Ghi chú diễn giả:** Thuật toán học giá trị đã có học bảng từ các ván, với X luôn chọn nước tham lam. Cách chọn đó có thể bỏ qua mãi một nước tốt; thăm dò sửa điều này. Thuật toán mới khác thuật toán cũ ở hai dòng, và có điều kiện để các giá trị hội tụ. Nguồn: ghi chú bài giảng Bài 01, §6.
- **Lý do, mục tiêu, liên kết, quyết định:** Bản sửa 2: ghi chú diễn giả bỏ "Mạch này", "Đầu ra là", "Mạch 5" (cổng NT 2). Mục tiêu: 5 (mục tiêu 6 của ghi chú). `L01-5-11` → `L01-6-01`. Sửa (F00).

#### `L01-6-01` Giới hạn của nước luôn tham lam
- **Dữ liệu:** `data-buoc="cai-tien"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Loại (NT30), phần tử mới, ý chính:** so sánh (biểu đồ cột ghép); không phần tử mới; ý chính: ô 4 bị đánh giá quá cao, ô 9 quá thấp và chưa được thử.
- **Mặt trang:**
  - hình: `cot-ghep-bon-nuoc.svg` (H7 đã vẽ: bốn nhóm cột 1, 4, 6, 9; cột giá trị sau hai ván, vạch "thắng khi chơi tốt nhất", chữ "1 ván"/"0 ván" dưới mỗi nhóm; cần đổi chú thích "V sau hai ván" thành "giá trị sau hai ván" (NT25), thêm nhãn "X chọn" trên nhóm ô 4, mục 10.2) (nhãn dài: 0)
  - "X luôn chọn ô 4, mà $V$ một ô chỉ đổi khi X đi ô đó."
  - "Ô 9 chưa thử, vẫn 0,5, và đứng cuối khi phá hòa."
- **Số đếm:** n = 28 (27 âm tiết + 1 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Bảng có bốn ước lượng, nhưng chỉ hai dựa trên dữ liệu, mỗi cái một ván. Vạch trên mỗi nhóm là xác suất thắng khi từ đó X chơi tốt nhất, với O chọn đều. Ô 4 có giá trị lớn nhất nên nước tham lam là ô 4; một ván nữa ở ô 4 chỉ sửa lại giá trị của ô 4. Giá trị 0,5 của ô 9 là giá trị khởi tạo, nên nước thắng chắc có thể không bao giờ được thử. Nguồn: ghi chú bài giảng Bài 01, §6.1, Ví dụ 01.12, Nhận xét 01.22.
- **Lý do, mục tiêu, liên kết, quyết định:** giới hạn có số trước khái niệm (NT-RL-14). Bản sửa 2: dòng một nêu cơ chế "giá trị chỉ đổi khi X đi ô đó" thay câu "một ván với ô 9 cho dữ liệu" (mạch 6, mục 3); bỏ câu "ô 9 có số lớn nhất, phá hòa sang ô khác" khỏi ghi chú diễn giả vì sai thứ tự với $V(\tilde s_4)=0{,}75$ lớn nhất. Bản sửa 3: dòng hai nói điều kiện ô 9 được chọn (cả ba ô kia dưới 0,5), làm căn cứ cho "bỏ qua mãi" của dòng dẫn (mạch 6 vòng 2, mục 4). Bản sửa 3: Vòng 3 toàn bài Đ-4: dòng hai nói cơ chế "mãi": ô 9 đứng cuối khi phá hòa; "thắng chắc" đọc từ vạch của hình. Mục tiêu: 5. `L01-6-00` → `L01-6-02`. Sửa.

#### `L01-6-02` Khai thác và thăm dò
- **Dữ liệu:** `data-buoc="khac"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Loại (NT30), phần tử mới, ý chính:** định nghĩa cặp; phần tử mới: khai thác, thăm dò; ý chính: thăm dò đổi một phần ván thắng lấy dữ liệu.
- **Mặt trang:**
  - "**Trực quan.** Thăm dò có thể thua (ô 1) nhưng cho dữ liệu (ô 9)."
  - "**Định nghĩa.** Khai thác (exploitation): đi nước tham lam theo $V$."
  - "Thăm dò (exploration): đi nước thăm dò, có $V$ dưới mức lớn nhất."
- **Số đếm:** n = 39 (37 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Nước tham lam là nước làm lớn nhất ước lượng $V$ hiện có; mọi nước đạt cực đại đều là nước tham lam. Một nước có ước lượng thấp hơn là nước thăm dò. Ở $p$, nước 4 có $V=0{,}75$, lớn nhất. Khai thác dùng hiểu biết đã thu; thăm dò có thể thua ván đang chơi, đổi lại thông tin cho các lần chọn sau. Nguồn: ghi chú bài giảng Bài 01, §6.2, Định nghĩa 01.21; Bài giảng gốc (2025–2026), trang 27.
- **Lý do, mục tiêu, liên kết, quyết định:** Bản sửa 2: định nghĩa thăm dò không còn vòng quanh; dòng Trực quan nêu vai trò và cái giá của thăm dò (mạch 6, mục 4). Bản sửa 3: Trực quan đặt trước Định nghĩa (vấn đề → trực giác → phát biểu); ví dụ đúng: ô 1 đã thua một ván, ô 9 chưa có dữ liệu; dòng hai đặt tên "nước thăm dò" dùng ở `L01-6-04`, `L01-6-05` (mạch 6 vòng 2, mục 1). Mục tiêu: 5. `L01-6-01` → `L01-6-03`. Sửa.

#### `L01-6-03` Nước ε-tham lam
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Loại (NT30), phần tử mới, ý chính:** công thức có nhãn và hình thay số; phần tử mới: nước ε-tham lam; ý chính: mọi nước có xác suất dương.
- **Mặt trang:**
  - "**Định nghĩa.** Nước ε-tham lam (ε-greedy), $\mathcal A(s)$ là tập ô trống:"
  - hiển thị: $$\Pr(a^*)=\underbrace{1-\varepsilon}_{(1)}+\underbrace{\varepsilon/\lvert\mathcal A(s)\rvert}_{(2)},\qquad \Pr(a)=\varepsilon/\lvert\mathcal A(s)\rvert\ \ (a\ne a^*)$$
  - "(1) nhánh tham lam · (2) chia đều" (chú giải)
  - "Ở $p$, $\varepsilon=0{,}2$:"
  - hình: `thanh-xac-suat-epsilon.svg` (H8 đã vẽ: thanh dài 1; đoạn 0,8 "nhánh tham lam → ô 4"; đoạn 0,2 "chọn đều: 0,2" chia bốn phần, "mỗi ô 0,05"; ngoặc "ô 4: 0,85"; sửa ở mục 10.2: nhãn đoạn 0,2 đổi thành "nhánh ε, chọn đều") (nhãn dài: 0)
  - "**Trực quan.** Nước nào cũng có xác suất dương."
- **Số đếm:** n = 30 (27 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Với xác suất $1-\varepsilon$, X đi nước tham lam; với xác suất $\varepsilon$, X chọn đều mọi nước hợp lệ, kể cả nước tham lam. Ở $p$ có bốn ô trống: ô 4 nhận 0,8 từ nhánh tham lam cộng 0,05 từ nhánh chọn đều, tổng 0,85; ba ô còn lại mỗi ô 0,05. Nguồn: ghi chú bài giảng Bài 01, §6.2, Định nghĩa 01.21 và đoạn sau.
- **Lý do, mục tiêu, liên kết, quyết định:** NT31. Bản sửa 2: $\mathcal A(s)$ định nghĩa trên mặt trang ở lần dùng đầu (quyết định 12); chú giải (2) "chia đều", khớp bốn phần 0,05 của hình (mạch 6, mục 7); câu "20 lần" bỏ khỏi ghi chú diễn giả (ý không có trên mặt trang, cổng NT 2; chi phí lên mặt trang ở `L01-6-08`). Bản sửa 3: chú giải (1) "nhánh tham lam", nhãn thanh "nhánh ε, chọn đều", cùng tên với `L01-6-06`. Không đặt $\mathcal A(p)$ vào hình `L01-6-01`: ký hiệu toán trong SVG trái NT25 (mạch 6 vòng 2, mục 7). Mục tiêu: 5. `L01-6-02` → `L01-6-04`. Sửa.

#### `L01-6-04` Nước thăm dò không làm mục tiêu
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Loại (NT30), phần tử mới, ý chính:** quá trình (dải bàn cờ có nhánh nét đứt); phần tử mới: quy tắc bỏ qua; ý chính: sau nước thăm dò, thế cờ trước không dời về thế cờ thăm dò.
- **Mặt trang:**
  - hình: `quy-tac-bo-qua.svg` (H9 đã vẽ: "thế cờ p" →"sau X 4"→ "thế cờ q"; "X 6, tham lam" → "X thắng" mờ; "X 9, thăm dò" nét đứt → "sau X 9"; mũi tên cập nhật về "sau X 4" bị gạch, nhãn "không dời"; cần thêm "→ O 6 → hòa" sau "sau X 9", mũi tên cập nhật từ "hòa" về "sau X 9" nhãn "vẫn học" (cạnh mũi tên gạch "không dời"), nhãn "thắng ngay" dưới bàn "X thắng", nhãn "O 1" trên mũi tên "sau X 4" → "thế cờ q", mục 10.2; không thêm số, quyết định 11) (nhãn dài: 0)
  - "Ở $q$, X 9 thăm dò: $V(\tilde s_4)$ không dời."
  - "Mục tiêu $V(\tilde s')$ ước lượng ván khi X chơi tốt nhất."
  - "Từ $q$, X chơi tốt nhất thì thắng."
- **Số đếm:** n = 28 (24 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 30, trang có hình
- **Ghi chú diễn giả:** Hình đặt Hình 1.1 của Sutton và Barto lên các bàn cờ của bài. Ở $q$, nước 6 thắng ngay là nước tham lam; X đi nước 9, nên đó là nước thăm dò. Mục tiêu trong (5.1) là giá trị của thế cờ sau nước X vừa đi; dời giá trị sau X 4 về giá trị sau X 9 sẽ hạ nước 4 vì một nước X không chọn khi chơi tốt nhất. Thế cờ sau X 9 vẫn học từ nước sau nó: O đánh ô 6, bàn đầy, nên giá trị sau X 9 được dời về mục tiêu 0, mũi tên "vẫn học". Nguồn: ghi chú bài giảng Bài 01, §6.3; Sutton và Barto (2018), §1.5, Hình 1.1; Bài giảng gốc (2025–2026), trang 30.
- **Lý do, mục tiêu, liên kết, quyết định:** ý tưởng của dòng đổi thứ hai, trước listing; hình trên ví dụ chung thay hình nút a–g (Đ15). Bản sửa 2: dòng hai gọi đúng số hạng $V(\tilde s')$ của (5.1) (mạch 6, mục 2); dòng ba nêu hệ quả; không có số (quyết định 11, TB25; báo cáo toàn bài Đ-D không áp dụng). Câu (a) của Bài tập 01.9 lặp phân loại nước X 9 nhưng hỏi thêm giá trị khởi tạo, nên giữ. Bản sửa 3: hình thêm mũi tên "vẫn học" từ "hòa" về "sau X 9" cạnh mũi tên gạch "không dời", và "O 1" trên mũi tên tới $q$: hình mang cả hai vế của quy tắc, chú thích "cả sau nước thăm dò" của listing có chỗ dựa (mạch 6 vòng 2, mục 6). Bản sửa 3: Vòng 3 toàn bài Đ-2: dòng ba "Từ $q$, X chơi tốt nhất thì thắng." thay lý do dựa vào kết quả hòa; nhãn "thắng ngay" dưới bàn X thắng (không số, quyết định 11). Mục tiêu: 5. `L01-6-03` → `L01-6-05`. Sửa.

#### `L01-6-05` Thuật toán: học giá trị với nước ε-tham lam
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="epsilon-tham-lam"`, `data-vai="cai-tien"`.
- **Loại (NT30), phần tử mới, ý chính:** giả mã hai cột, dòng đổi tô; phần tử mới: hàm CHỌN-NƯỚC-ε-THAM-LAM; ý chính: hai dòng đổi so với Thuật toán 01.20.
- **Mặt trang (ngoài khối):**
  - "Thuật toán 01.23 giống Thuật toán 01.20, trừ các dòng tô."
  - "**Đầu vào:** thêm $\varepsilon\in[0,1]$; $\varepsilon=0$ cho lại Thuật toán 01.20."
- **Listing** (`div.algo-listing-cols.code-left`, hai cột; dòng đổi bọc `span.line-changed`, kèm chú thích ▷ "đổi" để không chỉ dựa vào màu):

  Cột 1 (9 dòng):
  ```
  CHƠI-MỘT-VÁN(s, s̃_trước)
      lặp:
          (s̃, thăm dò) ← CHỌN-NƯỚC-ε-THAM-LAM(s)    ▷ đổi
          nếu có s̃_trước và không thăm dò:          ▷ đổi
              CẬP-NHẬT-GIÁ-TRỊ(s̃_trước, V(s̃))
          nếu s̃ kết thúc: dừng
          s ← s̃ sau nước của O
          nếu s kết thúc: CẬP-NHẬT-GIÁ-TRỊ(s̃, 0); dừng
          s̃_trước ← s̃                    ▷ cả sau nước thăm dò
  ```
  Cột 2 (6 dòng):
  ```
  CHỌN-NƯỚC-ε-THAM-LAM(s)                  ▷ mới
      s̃* ← CHỌN-NƯỚC-THAM-LAM(s)
      với xác suất 1 − ε: s̃ ← s̃*
      còn lại: chọn đều một ô trống a của s; s̃ ← s̃_a    ▷ kể cả ô của s̃*
      thăm dò ← (V(s̃) < V(s̃*))     ▷ định nghĩa thăm dò
      trả về (s̃, thăm dò)
  ```
  Khớp `chon_nuoc_epsilon_tham_lam` và dòng 2.1–2.6 của `choi_mot_van` mới trong ghi chú; `epsilon=0` cho lại Thuật toán 01.20.
- **Số đếm:** n = 21 (19 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40; khối `<pre>` theo dòng.
- **Ghi chú diễn giả:** Đây là Thuật toán 01.23 của ghi chú. Chỉ hai dòng của vòng chơi đổi: dòng chọn nước gọi hàm mới, trả về cả thế cờ và một cờ báo thăm dò; dòng cập nhật bỏ qua khi nước vừa chọn là nước thăm dò. Dòng cuối vẫn nhớ thế cờ vừa chọn, kể cả sau nước thăm dò, nên thế cờ thăm dò học từ nước sau nó. Một nước chọn ngẫu nhiên mà trùng nước đạt cực đại thì không phải nước thăm dò. Nguồn: ghi chú bài giảng Bài 01, §6.3, Thuật toán 01.23.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 vòng rút gọn: dòng đổi tô (luật cố định cho phép listing đủ có dòng đổi tô). Bản sửa 2: CHƠI-MỘT-VÁN hiện đủ chín dòng thay dấu "…", chú thích "▷ cả sau nước thăm dò" ở dòng nhớ thế cờ trước; dòng "$\varepsilon=0$" trên mặt trang (mạch 6, mục 6). Bản sửa 3: dòng đầu ghi số hiệu Thuật toán 01.23 (chỗ dựa cho `L01-6-10`); hai chú thích ▷ nối dòng chọn đều với số hạng (2) của `L01-6-03` và cờ thăm dò với định nghĩa ở `L01-6-02` (mạch 6 vòng 2, mục 5). Bản sửa 3: Vòng 3 toàn bài: tiêu đề hàm CHỌN-NƯỚC-ε-THAM-LAM ghi "▷ mới". Mục tiêu: 5. `L01-6-04` → `L01-6-06`. Sửa.

#### `L01-6-06` Chạy tay: một ván thăm dò từ $p$
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="epsilon-tham-lam"`; bốn `tr.trace-step.fragment`; ô nước 9 của bảng $V$ nhận `fragment` cuối "0,5 → 0,75" (`td.trace-cell-changed`, chữ "đổi").
- **Loại (NT30), phần tử mới, ý chính:** quá trình (bảng vết); không phần tử mới; ý chính: một ván thăm dò đưa $V(\tilde s_9)$ lên 0,75, ngang ô 4.
- **Mặt trang:**
  - "$\alpha=0{,}5$, $\varepsilon=0{,}2$:"
  | Nước ở $p$ | $1$ | $4$ | $6$ | $9$ |
  |---|---|---|---|---|
  | $V$ sau hai ván | $0{,}25$ | $0{,}75$ | $0{,}5$ | $0{,}5\to0{,}75$ |
  | Lời gọi | Kết quả |
  |---|---|
  | CHỌN-NƯỚC-ε-THAM-LAM($p$) | nhánh ε: ô 9, 0,5 < 0,75: thăm dò |
  | O đánh ô 1 | nhớ $\tilde s_9$, dù thăm dò |
  | CHỌN-NƯỚC-ε-THAM-LAM(sau X 9, O 1) | tham lam: X 6 thắng |
  | CẬP-NHẬT-GIÁ-TRỊ($\tilde s_9$, 1) | 0,5 + 0,5 (1 − 0,5) = 0,75, đổi |
  - "**Diễn giải:** ô 9 ngang ô 4."
- **Số đếm:** n = 40 (7 âm tiết + 2 công thức nội dòng + 31 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Hàng một: nhánh ngẫu nhiên chọn ô 9, xác suất 0,05; giá trị 0,5 nhỏ hơn 0,75 của ô 4, nên đây là nước thăm dò. Ván bắt đầu ở $p$, chưa có thế cờ trước, nên dòng cập nhật chưa chạy. Hàng hai: O đánh ô 1, còn ô 4 và ô 6. Hàng ba: thế cờ sau X 6 có hàng 3–6–9, khởi tạo 1; thế cờ sau X 4 nhận 0,5; nhánh tham lam chọn ô 6. Hàng bốn: nước ô 6 không phải nước thăm dò, nên thế cờ sau X 9 được dời về 1: sai số 0,5, giá trị mới 0,75; X thắng, ván dừng. Nguồn: ghi chú bài giảng Bài 01, §6.3, Ví dụ 01.13.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 vòng rút gọn: chạy tay ngay sau listing (TB16, TB17, TB29). Bản sửa 2: hàng bốn gọi hàm trên đúng thế cờ của ván, "sau X 9, O 1", không phải $q$ (cổng NT 2, nghiêm trọng; báo cáo toàn bài Đ-A; quyết định 15); dòng cập nhật chưa chạy ở $p$ nói trong ghi chú diễn giả (không thêm hàng, giữ trần 40); ô nước 9 của bảng đổi, dòng Diễn giải cho thấy giới hạn ở `L01-6-01` được gỡ (mạch 6, mục 1). Bản sửa 3: hàng 1 ghi phép so 0,5 < 0,75; hàng 2 "dù thăm dò" khớp chú thích listing; hàng 4 thay số (5.1). Nhánh bỏ qua không chạy trong lượt này, chạy bằng số ở bài tập tổng hợp (quyết định 3 của bản sửa 3) (mạch 6 vòng 2, mục 3). Mục tiêu: 5. `L01-6-05` → `L01-6-07`. Sửa.

#### `L01-6-07` Hội tụ: học giá trị với nước ε-tham lam
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Loại (NT30), phần tử mới, ý chính:** nhận định có điều kiện; không phần tử mới; ý chính: bốn giả thiết cho hội tụ tới xác suất thắng khi X chơi tốt nhất.
- **Mặt trang:**
  - "**Bảo đảm:** đủ bốn giả thiết, $V$ tới xác suất thắng tối ưu."
  | Giả thiết | Nếu thiếu |
  |---|---|
  | O cố định | đích di chuyển |
  | $\varepsilon>0$ | ô 9 không thử |
  | bước học giảm dần | dao động mãi |
  | bỏ qua sau thăm dò | lệch về thăm dò |
  - "Ô 9 được 1: thành tham lam."
- **Số đếm:** n = 49 (19 âm tiết + 1 công thức nội dòng + 29 chữ trong bảng + 0 nhãn dài); trần 40; trần 50 theo luật cố định (trang "Hội tụ: …"), giữ ≤ 40 theo quyết định 13.
- **Ghi chú diễn giả:** Kết quả lấy từ Sutton và Barto (2018), §1.5 và Bài tập 1.4; chứng minh nằm ngoài phạm vi bài. Mỗi giả thiết có một vai: $\varepsilon>0$ làm mọi nước được thử mãi; bước học của mỗi thế cờ giảm dần theo số lần thế cờ đó được cập nhật, nên giá trị thành trung bình của các mục tiêu thay vì dao động theo ván cuối; bỏ qua sau nước thăm dò làm mục tiêu chỉ đến từ nước tham lam. Khi đó các nước tham lam trở thành nước tối ưu trước đối thủ này; ở $p$, xác suất thắng khi chơi tốt nhất sau ô 9 là 1, lớn nhất trong bốn nước, nên ô 9 thành nước tham lam. Đối thủ đổi cách chơi thì không có xác suất thắng cố định để tới. Thiếu $\varepsilon>0$, ô 9 ở $p$ có thể giữ mãi 0,5. Cập nhật cả sau nước thăm dò kéo giá trị về cách chơi có thăm dò. Nguồn: ghi chú bài giảng Bài 01, §6.3; Sutton và Barto (2018), §1.5.
- **Lý do, mục tiêu, liên kết, quyết định:** nhận định hội tụ nêu đủ giả thiết quyết định. Bản sửa 2: bảng "Nếu thiếu" chuyển vào ghi chú diễn giả, mặt trang thêm dòng Trực quan (mạch 6, mục 5; báo cáo toàn bài "Ý tưởng chứng minh"); "bước học giảm dần" viết bằng chữ, khớp `L01-7-03`. Bản sửa 3: trần 50 của trang "Hội tụ: …" (quyết định 1 của bản sửa 3), ngoại lệ ở mục 11; dòng kết luận nối về giới hạn ở `L01-6-01` (ô 9 thành nước tham lam, ghi chú §6.3: nước tham lam thành nước tối ưu, bảng xác suất thắng ở §6.1); Trực quan gắn với từng giả thiết: thử mãi (ε > 0), trung bình (bước học giảm), mục tiêu từ nước tham lam (bỏ qua). Không vẽ hình: trang có hình còn trần 30 (mạch 6 vòng 2, mục 2). Bản sửa 3: Vòng 3 toàn bài Đ-1 (phương án B): bảng `Giả thiết | Nếu thiếu` lên mặt trang trong trần 50, thay dòng Trực quan; dòng "Ô 9 được 1" giữ lối về `L01-6-01`. Mục tiêu: 5. `L01-6-06` → `L01-6-08`. Sửa.

#### `L01-6-08` Xác suất thử ô 9
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-thuat-toan="epsilon-tham-lam"`; lời giải là `fragment`.
- **Loại (NT30), phần tử mới, ý chính:** câu hỏi nhiều lựa chọn; không phần tử mới; ý chính: nhánh ngẫu nhiên chia đều cả bốn nước, nên ε nhỏ thì ô 9 hiếm được thử.
- **Mặt trang:**
  - "Ở $p$, ô 4 tham lam, $\varepsilon=0{,}1$."
  - "**Câu hỏi:** xác suất đánh ô 9: (A) 0,1, (B) 0,025, (C) 0,1/3?"
  - "**Lời giải:** (B), chia đều bốn nước: $0{,}1/4$." (fragment)
  - "Trung bình 40 lần qua $p$ (1 : 0,025) mới thử ô 9." (fragment)
- **Số đếm:** n = 40 (36 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Phương án A coi cả xác suất $\varepsilon$ dồn cho một nước không tham lam. Phương án C chia $\varepsilon$ cho ba nước còn lại; theo định nghĩa của bài, nhánh ngẫu nhiên chọn đều cả bốn nước. Xác suất chọn ô 4 khi đó là $0{,}9+0{,}025$. Một nước được thử với xác suất 0,025 mỗi lần, nên trung bình 40 lần qua $p$ mới gặp một lần: ε càng nhỏ, càng cần nhiều ván. Nguồn: ghi chú bài giảng Bài 01, §6.2, Định nghĩa 01.21; §6.3, "Chi phí".
- **Lý do, mục tiêu, liên kết, quyết định:** NT33. Bản sửa 2: dòng chi phí theo ε (ghi chú §6.3) chuyển lên mặt trang (mạch 6, mục 8; cổng NT 2 về câu "20 lần" ở `L01-6-03`). Bản sửa 3: dòng 40 lần có đường tính 1 : 0,025, viết chữ thường để giữ 4 ký hiệu nội dòng (mạch 6 vòng 2, mục 9). Mục tiêu: 5. `L01-6-07` → `L01-6-09`. Sửa.

#### `L01-6-09` Bài tập: học cả từ nước thăm dò (Bài tập 01.18)
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Loại (NT30), phần tử mới, ý chính:** đề bài tập; không phần tử mới; ý chính: so hai bộ giá trị, có và không học từ nước thăm dò.
- **Mặt trang:**
  - "**Giả thiết:** nước ε-tham lam, O cố định, $\varepsilon$ giữ nguyên, bước học giảm dần."
  - "**Câu hỏi:** (a) $V$ hội tụ tới đâu khi bỏ qua, khi học cả nước thăm dò?"
  - "(b) X vẫn thăm dò: nên học bộ nào, bộ nào thắng nhiều hơn?"
- **Số đếm:** n = 46 (44 âm tiết + 2 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Đề lấy từ Bài tập 01.18 của tập bài tập (Sutton và Barto 2018, Bài tập 1.4); lời giải ở tập bài tập. Phương pháp chuẩn bỏ qua cập nhật sau nước thăm dò; đề so cách đó với cách cập nhật sau mọi nước. Câu (a) hỏi hai bộ xác suất mà $V$ hội tụ tới, khi bỏ qua và khi học cả từ nước thăm dò. Câu (b) hỏi bộ nào nên học, và bộ nào cho nhiều ván thắng hơn. Gợi ý: với mỗi bộ, hỏi giá trị của một thế cờ đo xác suất thắng khi các nước sau theo cách chơi nào. Nguồn: tập bài tập Bài 01, Bài tập 01.18; Sutton và Barto (2018), Bài tập 1.4, tr. 13.
- **Lý do, mục tiêu, liên kết, quyết định:** NT-RL-14 bước 10. Bản sửa 2: đổi từ Bài tập 01.17 sang Bài tập 01.18 (quyết định 11; Bài tập 01.17 hỏi lại điều `L01-6-01` đã trả lời, mạch 6, mục 9); đề rút từ `exercises.md` a4ee3a0, giữ hai câu và động từ "Mô tả", "Xác định" (câu (b) viết thành câu hỏi để vừa dòng 20); nhãn "Giả thiết:" cho dữ kiện, "Câu hỏi:" cho câu (a) (cổng NT 2). Bài tập 01.17 vào bảng bài tập về nhà `L01-7-05`. Bản sửa 3: bỏ dòng "Giả sử cập nhật cả sau nước thăm dò" trái với câu (a); câu (a) nêu hai cách (mạch 6 vòng 2, mục 8). Mục tiêu: 5. `L01-6-08` → `L01-6-10`. Sửa.

#### `L01-6-10` Bài tập tổng hợp: nước thăm dò giữa ván (Bài tập 01.9)
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-thuat-toan="epsilon-tham-lam"`.
- **Loại (NT30), phần tử mới, ý chính:** đề bài tập tổng hợp (TB32) có hình; không phần tử mới; ý chính: một ván có nước tham lam, nước thăm dò và kết thúc hòa.
- **Mặt trang:**
  - "**Đầu vào:** Thuật toán 01.23, $\alpha=0{,}5$, ván như hình, bảng:"
  - hình: `van-tong-hop.svg` (H10 đã vẽ: "thế cờ đầu" (X ở ô 3, 5, O ở ô 2, 7) → O 8 → "thế cờ p" → X 4 → "sau X 4" → O 1 → "thế cờ q" → X 9 → "sau X 9" → O 6 → "hòa"; cần vẽ X 9 nét đứt như hình `L01-6-04`, mục 10.2) (nhãn dài: 0)
  | Thế cờ | đầu | $\tilde s_1$ | $\tilde s_4$ | $\tilde s_6$ | $\tilde s_9$ |
  |---|---|---|---|---|---|
  | $V$ | $0{,}5$ | $0{,}25$ | $0{,}75$ | $0{,}5$ | $0{,}5$ |
  - "**Câu hỏi:** (a) Nêu giá trị khởi tạo sau X 6, sau X 9 ở $q$."
  - "(b) Liệt kê cặp được cập nhật, cặp bỏ qua và giá trị mới."
  - "(c) Cập nhật cả sau nước thăm dò thì $V(\tilde s_4)$ bằng bao nhiêu, vì sao sai?"
- **Số đếm:** n = 59 (53 âm tiết + 3 công thức nội dòng + 3 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Đây là Bài tập 01.9 của ghi chú; thuật toán chạy CHƠI-MỘT-VÁN từ $p$ với thế cờ trước là thế cờ đầu. Thế cờ đầu là một thế cờ sau nước đi, đến phiên O, nên ván có thế cờ trước ngay từ đầu; O đánh ô 8 cho thế cờ $p$. Bảng ghi giá trị ở thế cờ đầu và ở bốn thế cờ sau nước từ $p$, như sau hai ván. Câu (a) hỏi hai giá trị khởi tạo ở $q$ và từ đó phân loại nước X 9. Ba câu kiểm ba ý: phân loại một nước theo bảng, quy tắc bỏ qua cặp sau nước thăm dò, và lý do của quy tắc. Gợi ý: một cặp được cập nhật khi nước tạo ra thế cờ sau là nước tham lam; khi O kết thúc ván, mục tiêu là 0. Nguồn: ghi chú bài giảng Bài 01, §6.3, Bài tập 01.9.
- **Lý do, mục tiêu, liên kết, quyết định:** TB32: bài tập tổng hợp của bài có lời giải trên mặt trang. Bản sửa 2: nhãn "Đầu vào:" cho dữ kiện, có "Thuật toán 01.23" (cổng NT 2); ba câu theo đúng đề của ghi chú, câu (a) hỏi thêm giá trị khởi tạo nên không chỉ lặp `L01-6-04` (mạch 6, mục 9); tên "thế cờ đầu" chỉ còn dùng cho $\tilde s_{\text{đầu}}$ của bài này, khớp ghi chú ($s_0$ ở `L01-5-05` là "thế cờ xuất phát"). Bản sửa 3: câu (a) hỏi hai giá trị khởi tạo, vì hình đã vẽ X 9 nét đứt (mạch 6 vòng 2, mục 9). Mục tiêu: 5. `L01-6-09` → `L01-6-11`. Sửa.

#### `L01-6-11` Bài tập tổng hợp: lời giải
- **Dữ liệu:** `data-buoc="loi-giai"`, `data-thuat-toan="epsilon-tham-lam"`; ba hàng bảng và dòng (c) là `fragment`.
- **Loại (NT30), phần tử mới, ý chính:** lời giải từng bước (bảng một hàng một nước); không phần tử mới; ý chính: chỉ cặp ngay trước nước thăm dò bị bỏ qua.
- **Mặt trang:**
  - "**Lời giải:** (a) 0,5 sau X 9 dưới 1 sau X 6: thăm dò."
  | Nước | Cặp | Giá trị mới |
  |---|---|---|
  | X 4 | đầu → $\tilde s_4$ | $0{,}5+0{,}5\,(0{,}75-0{,}5)=0{,}625$ |
  | X 9 | $\tilde s_4$ → sau X 9 | bỏ qua, giữ $0{,}75$ |
  | O 6, hòa | sau X 9 → 0 | $0{,}5+0{,}5\,(0-0{,}5)=0{,}25$ |
  - "(c) $0{,}75+0{,}5\,(0{,}5-0{,}75)=0{,}625$: sai, X bỏ nước thắng ở $q$."
- **Số đếm:** n = 40 (21 âm tiết + 2 công thức nội dòng + 17 chữ trong bảng + 0 nhãn dài); trần 40
- **Ghi chú diễn giả:** Câu (a): ở $q$, thế cờ sau X 6 có ba quân X thẳng hàng 4–5–6, khởi tạo 1; thế cờ sau X 9 chưa ai thắng, khởi tạo 0,5. Câu (b): nước X 4 là nước tham lam, nên thế cờ đầu được dời về giá trị 0,75 của thế cờ sau X 4. Nước X 9 là nước thăm dò, nên cặp thế cờ sau X 4 và thế cờ sau X 9 bị bỏ qua. Ván kết thúc hòa sau nước của O, nên thế cờ sau X 9 được dời về 0. Câu (c): từ $q$, X chơi tốt nhất thì thắng, nên hạ giá trị của nước 4 là đánh giá sai. Nguồn: ghi chú bài giảng Bài 01, §6.3, lời giải Bài tập 01.9.
- **Lý do, mục tiêu, liên kết, quyết định:** TB32. Bản sửa 2: dòng (a) gọi tên hai số; ba phép tính cùng dạng giá trị cũ cộng $\alpha$ nhân sai số (mạch 6, mục 9). Bản sửa 3: hàng X 9 ghi cặp $\tilde s_4$ → sau X 9, cột Cặp nhất quán (mạch 6 vòng 2, mục 9). Mục tiêu: 5. `L01-6-10` → `L01-7-00`. Sửa.

### Mạch 7. Tổng kết (`#/7`, `data-mach="tong-ket"`, 7 trang, 8 phút)

**Dòng dẫn:** "Ba khái niệm, sai phân thời gian và thăm dò trả lời câu hỏi của bài." (15 âm tiết; khớp thứ tự từ khóa.)

**Câu chuyện.** Sơ đồ sáu khối đặt lại câu hỏi trung tâm và chuỗi bài toán, học giá trị, thăm dò; mũi tên giữa các khối ghi giới hạn mở khối sau. Bảng phương pháp so ba cách chọn nước trên cùng năm cột; cột "Giới hạn" của mỗi hàng là lý do có hàng sau. Trang vấn đề trung tâm trả lời bằng một kết luận có điều kiện, nêu đủ bốn giả thiết của hàng cuối bảng. Mạch không có khái niệm mới và không có số của ví dụ (TB21). Mọi trang trừ trang tiêu đề được hiện dần (NT-RL-15(c)); trang bài tập về nhà và tài liệu tham khảo hiện một lần.

#### `L01-7-00` Tổng kết (điểm vào mạch 7)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `id="mach-7"`.
- **Mặt trang:** "7."; `h2` "Tổng kết"; dòng dẫn; `p.strand-keys` "chính sách · giá trị · mô hình · sai phân thời gian · thăm dò"; không hình neo (sơ đồ đầy đủ ở trang kế).
- **Số đếm:** trang tiêu đề mạch, không tính.
- **Ghi chú diễn giả:** Bài đã có điều kiện để bảng giá trị tới được xác suất thắng thật. Phần tổng kết ghép các kết quả: sơ đồ của bài, một bảng so ba cách chọn nước, câu trả lời có điều kiện cho câu hỏi trung tâm, câu hỏi tự kiểm tra và bài tập về nhà. Nguồn: ghi chú bài giảng Bài 01, Tóm tắt chương.
- **Lý do, mục tiêu, liên kết, quyết định:** NT15. Bản sửa 2: ghi chú diễn giả bỏ "Mạch 6", "Mạch này" (cổng NT 2); năm cụm từ khóa xếp theo thứ tự khối của sơ đồ (mạch 7, `L01-7-00`). Mục tiêu: cả năm. `L01-6-11` → `L01-7-01`. Sửa (ZT).

#### `L01-7-01` Tổng kết: sơ đồ của bài
- **Dữ liệu:** `data-buoc="tong-ket"`; hộp câu hỏi hiện trước, sáu khối hiện dần (sáu `fragment` trên một hình).
- **Loại (NT30), phần tử mới, ý chính:** cấu trúc (sơ đồ sáu khối, chỉ chữ); không phần tử mới; ý chính: chuỗi chính là bài toán, học giá trị, thăm dò; mỗi mũi tên là một giới hạn.
- **Mặt trang:**
  - "**Câu hỏi:** không biết đối thủ, thắng thua chỉ biết ở cuối ván, X học chọn nước tốt thế nào?" (hộp)
  - hình: `so-do-neo-slide.svg` (H1 đã vẽ: sáu khối "Bài toán", "Tác tử, môi trường", "Phần thưởng, lợi tức", "Chính sách, giá trị / mô hình", "Học giá trị", "Thăm dò"; việc sửa ghi ở mục 10.2 của storyboard (không lên mặt trang): số 1–6 trên khối, viền đậm khối 1, 5, 6; nhãn khối 4 tách hai dòng "Chính sách," / "giá trị, mô hình"; dưới mỗi khối một nhãn phụ hiện cùng fragment của khối: "chỉ biết cuối ván", "ván thành dãy", "thắng thua thành số", "giá trị: xác suất thắng", "lùi mỗi ván một nước", "thử mọi nước"; nhãn mũi tên "không biết O" (khối 4 → 5), "bỏ sót nước tốt" (5 → 6), mũi tên nét đứt "cờ lớn: bảng quá lớn" từ khối 6 tới ô mờ "mạng nơ-ron"; chú giải góc hình "viền đậm: chuỗi chính") (nhãn dài sau sửa: 0)
- **Số đếm:** n = 20 (20 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Khối đầu là bài toán: chọn nước khi kết quả chỉ biết ở cuối ván. Ba khối giữa đặt các khái niệm thuật toán cần: vòng tương tác, lợi tức, rồi chính sách, giá trị và mô hình. Phân tích một bước cần cách chơi của O, nên khối năm học giá trị từ các ván; luôn tham lam thì bỏ sót nước tốt, nên khối sáu thêm thăm dò. Ba khối viền đậm là chuỗi chính: bài toán, học giá trị, thăm dò; ba khối giữa cho các khái niệm mà chuỗi đó dùng. Nhãn phụ dưới mỗi khối là câu trả lời của phần tương ứng. Với trò chơi lớn hơn, bảng quá lớn; TD-Gammon thay bảng bằng một mạng nơ-ron. Nguồn: ghi chú bài giảng Bài 01, Tóm tắt chương, Tình huống 01.1.
- **Lý do, mục tiêu, liên kết, quyết định:** TB2, TB32, NT-RL-14 "Sơ đồ neo và tổng kết"; hình chỉ chữ, không công thức (NT25). Bản sửa 2: hộp câu hỏi trung tâm chuyển lên trang này, đứng trên sơ đồ; nhãn mũi tên ghi giới hạn mở khối sau, mũi tên "bảng quá lớn" nối giới hạn hàng cuối của bảng với bước kế tiếp (mạch 7, `L01-7-01`); trần 60 cho trang "Tổng kết: …" có hình (quyết định 14). Bản sửa 3: nhãn phụ ≤ 5 âm tiết dưới sáu khối mang câu trả lời từng mạch (NT11); nhãn khối 4 tách hai dòng để không thành nhãn 6 âm tiết; mũi tên "cờ lớn: bảng quá lớn"; dòng "Chuỗi chính:" bỏ khỏi mặt trang, nghĩa viền đậm thành chú giải trong hình (mạch 7 vòng 2). Mã "mục 10.2" chỉ ở storyboard, không lên mặt trang. Mục tiêu: cả năm. `L01-7-00` → `L01-7-02`. Sửa.

#### `L01-7-02` Tổng kết: so sánh các cách chọn nước
- **Dữ liệu:** `data-buoc="tong-ket"`; ba hàng hiện dần.
- **Loại (NT30), phần tử mới, ý chính:** so sánh (bảng ba phương pháp, năm cột); không phần tử mới; ý chính: mỗi hàng sửa giới hạn của hàng trên.
- **Mặt trang:**
  | Phương pháp | Quy tắc cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
  |---|---|---|---|---|
  | phân tích một bước | không học, tính (4.1) | luật và O | tối ưu | cần biết O |
  | TD, tham lam | dời $V$ về $V$ kế tiếp | các ván | không có | bỏ sót nước tốt |
  | TD, ε-tham lam | bỏ sau thăm dò | các ván | hội tụ, 4 giả thiết | cờ lớn: bảng quá lớn |
- **Số đếm:** n = 60 (0 âm tiết + 0 công thức nội dòng + 60 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Phân tích một bước không học gì: nó tính (4.1), xác suất thắng sau một nước, từ luật và cách chơi của O; học giá trị bằng sai phân thời gian bỏ yêu cầu đó, dời giá trị mỗi thế cờ về giá trị thế cờ kế tiếp trong ván. Khi luôn tham lam, cách học đó có thể bỏ sót mãi một nước tốt. Nước ε-tham lam thử mọi nước với xác suất dương, không cập nhật sau nước thăm dò, và hội tụ với bốn giả thiết ở trang kế. Giới hạn của hàng cuối là kích thước bảng: trò chơi càng lớn, số thế cờ càng nhiều. Nguồn: ghi chú bài giảng Bài 01, §4.4, §5.4, §6.3; Sutton và Barto (2018), §1.5.
- **Lý do, mục tiêu, liên kết, quyết định:** TB21, TB32, NT-RL-14 "bảng phương pháp thêm cột 'Giới hạn'". Bản sửa 2: bảng đặt trước trang kết luận, vì kết luận dựa trên hàng ε-tham lam (mạch 7, trình tự); cột "Quy tắc chọn" ghi quy tắc chọn nước bằng lời, không còn $\alpha$, $\delta$, $\sigma$ chưa nhắc nghĩa (quyết định 14; mạch 7, `L01-7-03` mục 1–3); tên hàng "TD, …" cho thấy hai hàng dưới cùng phép cập nhật; "hội tụ, bốn giả thiết" khớp trang kế. Không vẽ mũi tên giữa các hàng: sơ đồ trang trước mang các giới hạn đó. Bản sửa 3: cột "Quy tắc cập nhật" thay "Quy tắc chọn" (TB32): hàng 2 là (5.1) bằng lời, hàng 3 là dòng đổi của Thuật toán 01.23; "cờ lớn: bảng quá lớn" nói giới hạn với trò nào; $V$ trong ô đo bằng `dem_mat_do.py` (quyết định 6 của bản sửa 3) (mạch 7 vòng 2). Mục tiêu: 3, 4, 5. `L01-7-01` → `L01-7-03`. Sửa (Z01, Z01b), đổi chỗ với trang kết luận.

#### `L01-7-03` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"`; bốn dòng hiện dần.
- **Loại (NT30), phần tử mới, ý chính:** câu trả lời có điều kiện; không phần tử mới; ý chính: X học $V$ từ ván, không cần mô hình của O, và tới nước tốt nhất với bốn giả thiết.
- **Mặt trang:**
  - "**Kết luận:** X chọn nước có $V$ lớn nhất, đôi khi thử nước khác."
  - "Kết quả cuối ván lùi dần qua $V$, không cần biết O."
  - "**Bảo đảm:** $V$ tới xác suất thắng tối ưu nếu:"
  - "O cố định" (li)
  - "$\varepsilon>0$: thử mọi nước" (li)
  - "bước học giảm: lấy trung bình" (li)
  - "bỏ sau thăm dò: mục tiêu tham lam." (li)
- **Số đếm:** n = 57 (53 âm tiết + 4 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Câu trả lời có hai phần. Cơ chế: X giữ bảng giá trị trên các thế cờ sau nước đi, dời giá trị mỗi thế cờ về giá trị thế cờ kế tiếp trong ván, nên kết quả cuối ván lùi dần về các nước đầu; luật chơi đủ để lập các thế cờ đó. Điều kiện, mỗi điều kiện một vai: đối thủ giữ một cách chơi, để có xác suất thắng cố định mà tới; $\varepsilon>0$, để mọi nước còn được thử; bước học của mỗi thế cờ giảm dần, để giá trị thành trung bình các mục tiêu; nước thăm dò không tạo cập nhật cho thế cờ trước nó, để mục tiêu chỉ đến từ nước tham lam. Khi đó các nước tham lam trở thành nước tối ưu trước đối thủ đó. Nguồn: ghi chú bài giảng Bài 01, §5.1, §6.3, Tóm tắt chương; Sutton và Barto (2018), §1.5.
- **Lý do, mục tiêu, liên kết, quyết định:** `CLAUDE.md` "Conclusion strand" (câu trả lời có điều kiện của cả bài); TB21. Bản sửa 2: "Bảo đảm:" nêu đủ bốn giả thiết (cổng NT 2, nghiêm trọng; quyết định 15; báo cáo toàn bài Đ-H); kết luận có vế chọn nước và cơ chế truyền ngược (mạch 7, `L01-7-02` mục 2–3); hộp câu hỏi chuyển sang `L01-7-01`; trang đổi chỗ với bảng (nội dung "Bảo đảm" mà quyết định 15 gọi là `L01-7-02` nay ở `L01-7-03`). Bản sửa 3: dòng hai nói cơ chế "lùi dần" thay "truyền ngược"; vai trò ngắn của từng giả thiết thành danh sách bốn mục (quyết định 7 của bản sửa 3, trần 60 theo tiêu đề "Tổng kết: …"), chữ cắt ở dòng Bảo đảm và dòng hai để giữ trần (mạch 7 vòng 2). Mục tiêu: 4, 5. `L01-7-02` → `L01-7-04`. Sửa (Z03).

#### `L01-7-04` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="tong-ket"`; bốn câu hiện dần.
- **Loại (NT30), phần tử mới, ý chính:** câu hỏi ngắn; không phần tử mới.
- **Mặt trang:**
  - "**Câu hỏi:** bảng ghi $V=1$ ở thế cờ X vừa thắng, lợi tức từ đó bằng 0: vì sao khác?"
  - "Vì sao bỏ cập nhật sau nước thăm dò?"
  - "O đổi sang thắng ngay khi được: bảng $V$ cần gì để theo kịp?"
  - "Với $\varepsilon=0$, thuật toán trùng hàng nào của bảng, mất giả thiết nào?"
- **Số đếm:** n = 56 (53 âm tiết + 3 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Câu một: bảng ghi phần thưởng của chuyển dẫn tới thế cờ cộng giá trị về sau, một cộng không; lợi tức từ thế cờ kết thúc không còn phần thưởng nào, nên bằng 0. Câu này tách số trong bảng khỏi lợi tức, không chỉ nhắc rằng X vừa nhận phần thưởng 1. Câu hai: nước thăm dò không phản ánh cách X chọn khi chơi tốt nhất, nên dùng nó làm mục tiêu kéo giá trị về cách chơi có thăm dò. Câu ba: giả thiết đối thủ cố định hỏng; bước học cố định để bảng theo kịp đối thủ đổi cách chơi từ từ, và thăm dò để thử lại các nước. Câu bốn: hàng học giá trị với nước tham lam; giả thiết $\varepsilon>0$ mất, nên mất bảo đảm hội tụ. Nguồn: ghi chú bài giảng Bài 01, câu hỏi ôn cuối chương, §5.1, §6.3.
- **Lý do, mục tiêu, liên kết, quyết định:** `CLAUDE.md` "Conclusion strand"; mở bằng "Câu hỏi:" (`NGUYEN-TAC-HOC-PHAN.md` mục 6 bỏ "nêu kết quả đã dùng"). Bản sửa 2: tiêu đề "Tổng kết: …" (trần 60); câu "giả thiết nào hỏng" thay bằng một tình huống mới (O đổi cách chơi) và một câu nối thuật toán với bảng (mạch 7, `L01-7-04`); không dùng tình huống tự chơi vì đó là Bài tập 01.15. Bản sửa 3: câu 1 tách $V$ trong bảng khỏi lợi tức (tránh trả lời đúng bằng hiểu nhầm); câu 4 hỏi thêm giả thiết bị mất (mạch 7 vòng 2). Mục tiêu: 2, 4, 5. `L01-7-03` → `L01-7-05`. Sửa (H04).

#### `L01-7-05` Bài tập về nhà
- **Dữ liệu:** `data-buoc="tong-ket"`; hiện một lần, không `fragment`.
- **Loại (NT30), phần tử mới, ý chính:** bảng tham chiếu; không phần tử mới.
- **Mặt trang:**
  | Mục | Bài tập |
  |---|---|
  | 2–4. Khái niệm | ghi chú: 01.1–01.7, 01.10, 01.11 |
  | 5. Học giá trị | 01.16 (trên lớp); ghi chú: 01.8 |
  | 6. Thăm dò | 01.13, 01.14, 01.15, 01.17, 01.18 (trên lớp), 01.19; ghi chú: 01.9 (trên lớp), 01.12 |
  - "Ghi chú bài giảng · Bài tập" (hai liên kết trình xem)
- **Số đếm:** n = 28 (6 âm tiết + 0 công thức nội dòng + 22 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Mỗi bài đặt ở mục cung cấp kiến thức cuối cùng nó cần. Bài 01.16 cần bảng giá trị và phép cập nhật; các bài của mục 6 cần nước ε-tham lam và quy tắc bỏ qua sau nước thăm dò. Ba bài đánh dấu "trên lớp" đã nêu đề ở cuối mục tương ứng; bài trong ghi chú có lời giải ẩn, dùng để tự học. Nguồn: tập bài tập Bài 01.
- **Lý do, mục tiêu, liên kết, quyết định:** `CLAUDE.md` "Conclusion strand"; bảng khớp bảng `Mạch | Mở phần | Bài tập` của `exercises.md` a4ee3a0. Bản sửa 2: "(trên lớp)" đặt ở 01.16, 01.18 và 01.9 của ghi chú, theo các trang `L01-5-11`, `L01-6-09`, `L01-6-10` (cổng NT 2; quyết định 11); thêm hàng bài tập ghi chú của mục 2–4; trường "Dữ liệu" ghi rõ không hiện dần (mạch 7, `L01-7-05`). Liên kết `material-viewer.html?doc=materials/lec-01/lecture-note.md&deck=lecture-01-gioi-thieu-hoc-tang-cuong.html` và `…doc=materials/lec-01/exercises.md…`. Mục tiêu: cả năm. `L01-7-04` → `L01-7-06`. Sửa (Z00, tách).

#### `L01-7-06` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`; hiện một lần.
- **Loại (NT30), phần tử mới, ý chính:** danh sách tham khảo; không phần tử mới.
- **Mặt trang** (ba `<li>` và một `<p>`; các chữ viết tắt "R. S.", "cs." làm hàm tách câu của PARA2 báo nhầm nếu đặt trong `<p>`):
  - "Sutton, R. S. và Barto, A. G. (2018). *Reinforcement Learning: An Introduction*, ấn bản 2, chương 1, §3.1–3.2, §16.1, §16.5–16.6."
  - "Tesauro, G. (1995). Temporal difference learning and TD-Gammon. *Communications of the ACM* 38(3)."
  - "Mnih và cs. (2015), DQN · Silver và cs. (2016), AlphaGo · Ouyang và cs. (2022), InstructGPT."
  - "Bài 02: các khái niệm này cho mọi môi trường." (`<p>`, liên kết `lecture-02-giao-dien-tac-tu-moi-truong.html`)
- **Số đếm:** n = 58 (58 âm tiết + 0 công thức nội dòng + 0 chữ trong bảng + 0 nhãn dài); trần 60
- **Ghi chú diễn giả:** Chương 1 của Sutton và Barto đọc cùng bài này, đặc biệt mục 1.5 về Tic-tac-toe và Hình 1.1. Bốn bài báo là nguồn của bảng ứng dụng ở phần mở đầu; tên đầy đủ của chúng ở mục tài liệu tham khảo của ghi chú. Bài 02 phát biểu các khái niệm của bài cho mọi môi trường, trong quá trình quyết định Markov. Nguồn: ghi chú bài giảng Bài 01, mục tài liệu tham khảo, đoạn cuối Tóm tắt chương.
- **Lý do, mục tiêu, liên kết, quyết định:** NT11, NT-RL-14 bước 3. Bản sửa 2: ba bài báo ứng dụng gộp một mục để giữ ≤ 4 mục danh sách (TB13); dòng Bài 02 nêu điều bài sau làm, theo câu cuối Tóm tắt chương của ghi chú (mạch 7, `L01-7-06`). Bản sửa 3: Tesauro ghi đủ tên bài và tạp chí theo ghi chú (mạch 7 vòng 2). `dem_mat_do.py` báo PARA2 ở ba `<li>`: chỉ là gợi ý, luật PARA2 áp cho `<p>`. Mục tiêu: khung. `L01-7-05` → hết. Sửa (Z00, tách).

## 10. Danh sách hình

Quy ước chung cho mọi hình mới và hình sửa: SVG `role="img"` có `<title>` và `aria-label`; chữ trong hình là phông của deck, cỡ chữ ≥ 18 px ở khung 1280×720; mỗi nhãn ≤ 5 âm tiết (SVGLABEL5) và nằm trên phần tử nó gọi tên; hai dòng chữ của hai nhãn khác nhau cách nhau theo chiều dọc hơn 1,5 lần cỡ chữ hoặc lệch nhau theo chiều ngang hơn 2 px, để `deck_lint.py` không gộp chúng thành một nhãn dài; không vẽ công thức hay ký hiệu vào SVG (NT25): viết bằng chữ ("sau X 4", "thế cờ p", "giá trị"), ký hiệu đặt trong KaTeX ngoài hình; phần đổi được tô màu kèm chữ hay nét khác, không chỉ dựa vào màu (NT32). Bàn cờ dùng chung một kiểu: lưới 3×3, X đỏ thẫm, O xanh thẫm, ô mới đi viền đậm. Các thế cờ của ví dụ chung: $p$ có X ở ô 3, 5 và O ở ô 2, 7, 8, đến phiên X; $\tilde s_4$ thêm X ở ô 4; $q$ thêm O ở ô 1; bàn X thắng thêm X ở ô 6 (hàng 4–5–6).

Bản sửa 2 dùng các hình đã vẽ trong `img/lec-01/` (kể cả các bản `-slide.svg`); mô tả ở từng trang khớp hình đã vẽ. Mục 10.1 là hình còn phải vẽ mới, mục 10.2 là việc sửa cho người vẽ làm sau.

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

## 11. Bảng số đo mật độ (script `dem_mat_do.py`, 2026-12-23, bản sửa 3)

Đo trên mục "Mặt trang" bằng các hàm của `tools/deck/deck_lint.py` (mục đầu tệp). Cột: âm tiết ngoài KaTeX (a), công thức nội dòng (b), chữ trong ô bảng (c), âm tiết của nhãn hình dài hơn 5 âm tiết (d). Trang tiêu đề mạch và bìa không tính, không vào trung vị.

| Trang | Tiêu đề | a | b | c | d | n | Trần | Tình trạng |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `L01-1-01` | Bìa | | | | | | | không tính |
| `L01-1-02` | Tiên quyết và quy ước | 30 | 0 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-1-03` | Mục tiêu học tập | 57 | 0 | 0 | 0 | 57 | 60 | đạt |
| `L01-1-04` | Nội dung | 48 | 0 | 0 | 0 | 48 | 60 (hình) | đạt |
| `L01-1-05` | Bài toán: chọn nước trong Tic-tac-toe | 39 | 1 | 0 | 0 | 40 | 40 | trên mức nhắm |
| `L01-1-06` | Ví dụ: thế cờ $p$ và bốn nước | 27 | 1 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-1-07` | Ví dụ: cây trò chơi cho mỗi nước một con số | 24 | 4 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-1-08` | Cây trò chơi cần biết cách chơi của O | 30 | 0 | 10 | 0 | 40 | 40 | trên mức nhắm |
| `L01-1-09` | Ứng dụng: học từ đánh giá đến sau hành động | 0 | 0 | 40 | 0 | 40 | 40 | trên mức nhắm |
| `L01-1-10` | Vấn đề trung tâm | 20 | 0 | 0 | 0 | 20 | 40 | đạt |
| `L01-2-00` | Tác tử, môi trường và tín hiệu học | | | | | | | không tính |
| `L01-2-01` | Một ván từ thế cờ $p$ | 25 | 0 | 0 | 0 | 25 | 30 (hình) | trên mức nhắm |
| `L01-2-02` | Vòng tương tác | 25 | 4 | 0 | 0 | 29 | 30 (hình) | trên mức nhắm |
| `L01-2-03` | Ví dụ: dãy tương tác của ván X 4, O 1, X 6 | 35 | 3 | 0 | 0 | 38 | 40 | trên mức nhắm |
| `L01-2-04` | Dãy tương tác của ván thua | 31 | 2 | 0 | 0 | 33 | 40 | trên mức nhắm |
| `L01-2-05` | Trạng thái và quan sát | 19 | 4 | 0 | 0 | 23 | 30 (hình) | trên mức nhắm |
| `L01-2-06` | Lịch sử | 20 | 4 | 0 | 0 | 24 | 30 (hình) | trên mức nhắm |
| `L01-2-07` | Phần thưởng trong lịch sử và ba dạng tín hiệu học | 26 | 2 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-2-08` | So sánh: học có giám sát và Học tăng cường | 0 | 0 | 46 | 0 | 46 | 60 | đạt |
| `L01-3-00` | Phần thưởng và lợi tức | | | | | | | không tính |
| `L01-3-01` | Phần thưởng trễ: hai ván từ $p$ | 26 | 2 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-3-02` | Lợi tức (return) | 32 | 4 | 0 | 0 | 36 | 40 | trên mức nhắm |
| `L01-3-03` | Mệnh đề: hệ thức đệ quy của lợi tức | 25 | 2 | 0 | 0 | 27 | 30 (hình) | trên mức nhắm |
| `L01-3-04` | Ví dụ: tính lợi tức ngược | 29 | 3 | 6 | 0 | 38 | 40 | trên mức nhắm |
| `L01-3-05` | Giả thuyết phần thưởng (reward hypothesis) | 27 | 2 | 0 | 0 | 29 | 30 (hình) | trên mức nhắm |
| `L01-3-06` | Thế cờ sau nước đi (afterstate) | 27 | 2 | 0 | 0 | 29 | 30 (hình) | trên mức nhắm |
| `L01-3-07` | Bài toán Tic-tac-toe: luật một bước và mục tiêu | 25 | 3 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-3-08` | Lợi tức sau nước thắng | 30 | 4 | 0 | 0 | 34 | 40 | trên mức nhắm |
| `L01-4-00` | Chính sách, hàm giá trị và mô hình | | | | | | | không tính |
| `L01-4-01` | Hai cách chọn nước trên thế cờ $q$ | 11 | 2 | 8 | 0 | 21 | 30 (hình) | trên mức nhắm |
| `L01-4-02` | Chính sách (policy) | 24 | 4 | 0 | 0 | 28 | 40 | đạt |
| `L01-4-03` | Hàm giá trị (value function) | 33 | 4 | 0 | 0 | 37 | 40 | trên mức nhắm |
| `L01-4-04` | Mệnh đề 01.14: giá trị ghi theo thế cờ để tra lại | 34 | 4 | 0 | 0 | 38 | 40 | trên mức nhắm |
| `L01-4-05` | Ví dụ: tra giá trị thay vì đi hết cây ở $p$ | 21 | 3 | 4 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-4-06` | Phân tích một bước (4.1): đánh $a$ rồi theo $\pi$ | 39 | 1 | 0 | 0 | 40 | 40 | trên mức nhắm |
| `L01-4-07` | Mệnh đề: phân tích một bước, giá trị của thế cờ | 35 | 3 | 0 | 0 | 38 | 40 | trên mức nhắm |
| `L01-4-08` | Ý tưởng chứng minh: phân tích một bước | 45 | 4 | 0 | 0 | 49 | 50 (Hội tụ / Ý tưởng chứng minh) | ngoại lệ có duyệt |
| `L01-4-09` | Nước tham lam | 26 | 4 | 0 | 0 | 30 | 40 | đạt |
| `L01-4-10` | Ví dụ: tính ở $p$ với giả thiết sai về O | 23 | 2 | 5 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-4-11` | Mô hình (model) của môi trường | 27 | 1 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-4-12` | Giá trị khi chưa biết đối thủ | 35 | 4 | 0 | 0 | 39 | 40 | trên mức nhắm |
| `L01-5-00` | Học giá trị thế cờ bằng sai phân thời gian | | | | | | | không tính |
| `L01-5-01` | Bảng giá trị trên thế cờ sau nước đi và khởi tạo | 36 | 3 | 0 | 0 | 39 | 40 | trên mức nhắm |
| `L01-5-02` | Ý tưởng: dời giá trị về thế cờ sau | 21 | 0 | 0 | 0 | 21 | 30 (hình) | trên mức nhắm |
| `L01-5-03` | Ví dụ: cập nhật sau ván thua | 27 | 3 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-5-04` | Phép cập nhật sai phân thời gian (temporal difference) | 36 | 3 | 0 | 0 | 39 | 40 | trên mức nhắm |
| `L01-5-05` | Thuật toán: học giá trị thế cờ bằng sai phân thời gian | 25 | 4 | 0 | 0 | 29 | 40 | đạt |
| `L01-5-06` | Chạy tay: ván thứ hai từ $p$ | 4 | 2 | 23 | 0 | 29 | 30 (hình) | trên mức nhắm |
| `L01-5-07` | Cài đặt: học giá trị thế cờ | 27 | 1 | 0 | 0 | 28 | 40 | đạt |
| `L01-5-08` | Đánh giá: điểm dừng và độ chệch | 27 | 3 | 0 | 0 | 30 | 40 | đạt |
| `L01-5-09` | Hội tụ: phương sai, chi phí và nước luôn tham lam | 45 | 4 | 0 | 0 | 49 | 50 (Hội tụ / Ý tưởng chứng minh) | ngoại lệ có duyệt |
| `L01-5-10` | Nước đầu tiên của ván thứ ba | 25 | 0 | 5 | 0 | 30 | 40 | đạt |
| `L01-5-11` | Bài tập: đối xứng của bàn cờ (Bài tập 01.16) | 59 | 0 | 0 | 0 | 59 | 60 | đạt |
| `L01-6-00` | Thăm dò bằng nước ε-tham lam | | | | | | | không tính |
| `L01-6-01` | Giới hạn của nước luôn tham lam | 27 | 1 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-6-02` | Khai thác và thăm dò | 37 | 2 | 0 | 0 | 39 | 40 | trên mức nhắm |
| `L01-6-03` | Nước ε-tham lam | 27 | 3 | 0 | 0 | 30 | 30 (hình) | trên mức nhắm |
| `L01-6-04` | Nước thăm dò không làm mục tiêu | 24 | 4 | 0 | 0 | 28 | 30 (hình) | trên mức nhắm |
| `L01-6-05` | Thuật toán: học giá trị với nước ε-tham lam | 19 | 2 | 0 | 0 | 21 | 40 | đạt |
| `L01-6-06` | Chạy tay: một ván thăm dò từ $p$ | 7 | 2 | 31 | 0 | 40 | 40 | trên mức nhắm |
| `L01-6-07` | Hội tụ: học giá trị với nước ε-tham lam | 19 | 1 | 29 | 0 | 49 | 50 (Hội tụ / Ý tưởng chứng minh) | ngoại lệ có duyệt |
| `L01-6-08` | Xác suất thử ô 9 | 36 | 4 | 0 | 0 | 40 | 40 | trên mức nhắm |
| `L01-6-09` | Bài tập: học cả từ nước thăm dò (Bài tập 01.18) | 44 | 2 | 0 | 0 | 46 | 60 | đạt |
| `L01-6-10` | Bài tập tổng hợp: nước thăm dò giữa ván (Bài tập 01.9) | 53 | 3 | 3 | 0 | 59 | 60 (hình) | đạt |
| `L01-6-11` | Bài tập tổng hợp: lời giải | 21 | 2 | 17 | 0 | 40 | 40 | trên mức nhắm |
| `L01-7-00` | Tổng kết | | | | | | | không tính |
| `L01-7-01` | Tổng kết: sơ đồ của bài | 20 | 0 | 0 | 0 | 20 | 60 (hình) | đạt |
| `L01-7-02` | Tổng kết: so sánh các cách chọn nước | 0 | 0 | 60 | 0 | 60 | 60 | đạt |
| `L01-7-03` | Tổng kết: vấn đề trung tâm | 53 | 4 | 0 | 0 | 57 | 60 | đạt |
| `L01-7-04` | Tổng kết: câu hỏi tự kiểm tra | 53 | 3 | 0 | 0 | 56 | 60 | đạt |
| `L01-7-05` | Bài tập về nhà | 6 | 0 | 22 | 0 | 28 | 60 | đạt |
| `L01-7-06` | Tài liệu tham khảo | 58 | 0 | 0 | 0 | 58 | 60 | đạt |

Tổng: 72 trang, 65 trang được đếm; trung vị 30 (DECKMED30: ≤ 30); trang vượt trần: 0 theo trần của storyboard, 3 theo trần 40 của `deck_lint.py`; lớn nhất 60; nhỏ nhất 20. Trang có hình trên mức nhắm 20 nhưng dưới trần 30 được giữ vì hình đã thay phần chữ nó mang (NT30); trang chữ trên mức nhắm 30 nhưng dưới trần 40 ghi "trên mức nhắm".

**Ngoại lệ trần 50 (quyết định 1 của bản sửa 3).** Trang có tiêu đề "Hội tụ: …" hoặc "Ý tưởng chứng minh: …" có trần 50 (40 nếu có hình). `deck_lint.py` chưa biết trần này và sẽ báo vượt ở ba trang sau; khi dựng deck, ghi ba trang này là ngoại lệ đã duyệt, không cắt chữ:
- `L01-4-08` Ý tưởng chứng minh: phân tích một bước, n = 49;
- `L01-5-09` Hội tụ: phương sai, chi phí và nước luôn tham lam, n = 49 (tiêu đề "Hội tụ: …" dù có dòng chi phí);
- `L01-6-07` Hội tụ: học giá trị với nước ε-tham lam, n = 49 (bảng `Giả thiết | Nếu thiếu`).

`dem_mat_do.py` báo "PARA2?" ở ba mục của `L01-7-06`: các mục này là `<li>`, luật PARA2 chỉ áp cho `<p>`, không phải lỗi.

## 12. Tổng số trang và đánh số lại

- **Tổng (bản sửa 2):** 72 trang, đúng trần 72 của NT-RL-14: mạch 1: 10, mạch 2: 9, mạch 3: 9, mạch 4: 13, mạch 5: 12, mạch 6: 12, mạch 7: 7. Thời lượng 14 + 15 + 14 + 25 + 24 + 20 + 8 = 120 phút. Nếu listing `L01-5-05` phải tách hai trang, gộp `L01-5-08` và `L01-5-09` thành một trang đánh giá (quyết định 1); tổng vẫn 72.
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
