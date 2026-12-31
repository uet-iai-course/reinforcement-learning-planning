# Storyboard Bài 08: Mạng Q sâu (DQN)

- **Deck:** `2627-1/lecture-08-deep-q-learning.html` (dựng lại toàn bộ theo NT-RL-14; tên tệp giữ vì `index.html`, deck 09 và notebook dẫn tới nó, dàn ý mục 8, KN 1; `data-slide-id` cũ bỏ theo NT-RL-15(g)). Storyboard này thay storyboard của bản cũ (61 trang, bảy mạch); bản cũ còn trong lịch sử git.
- **Nguồn nội dung duy nhất:** ghi chú `materials/lec-08/lecture-note.md` (commit `4813a34`) (NT3, P1). Số liệu: bảng mục 3 của dàn ý (kiểm độc lập ở `scratchpad/lec08/g1c/ket-qua.md`), số mới của ghi chú (`scratchpad/lec08/so-moi.md`). Số mới của storyboard (không có trong ghi chú) ghi ở mục 8, chờ vai độ chính xác kiểm. Bài tập: 08.1–08.6 ở "Bài tập củng cố" của ghi chú; 08.7–08.10 ở `exercises.md` (Sutton và Barto 9.7, 9.8, 2.7, 11.1; đang viết song song). Trang chiếu nêu đề 08.3 (`L08-2-15`), 08.4 (`L08-3-21`), 08.5 (`L08-4-07`) và bài tổng hợp 08.6 có lời giải trên mặt trang (`L08-5-07`, `L08-5-08`).
- **Quy tắc:** NT1–NT34, P1–P11, NT-RL-7–20, TB1–TB33 của `NGUYEN-TAC-HOC-PHAN.md`; `CLAUDE.md` của học phần, mục "Deck structure and content"; `tools/courses/rl-plan/luat-co-dinh.md`; yêu cầu chung của tác giả 2026-12-26/27 (bìa không luận điểm, khóa mạch là kiến thức thu được, khung khái niệm NT-RL-19, câu đủ nghĩa NT-RL-20, không mã nội bộ, không huy hiệu số, mọi tên được giải thích ở lần dùng đầu trên mặt trang, nói rõ "trường hợp riêng"). Chữ mặt trang và ghi chú diễn giả viết theo `no-ai-slop`, chế độ Edit.
- **Dàn ý:** `planning/lec-08/outline.md` (G1, commit `a509848`), với các chốt của điều phối viên (dàn ý mục 8; `review-log.md`, hàng G1) và các chốt sau rà ghi chú (`scratchpad/lec08/phan-loai-ra-v1.md`). Chỗ lệch dàn ý ở mục 7, bảng mã ở mục 7.1.
- **Phiên bản:** v3, 2026-12-31, sau vòng chấm 2 (`nhan-xet-*-storyboard-*-vong2.md`, phân loại `scratchpad/lec08/xu-ly-sb-v2.md`): lấp chỗ hổng trong lời kể lại, cụm mẫu cũ chuyển ra sau mục tiêu DQN (mục 7, lệch 17); đóng băng cho G5.
- **Số đếm:** cách đếm của `deck_lint.py` (âm tiết ngoài KaTeX, cộng 1 mỗi công thức nội dòng, cộng mọi âm tiết của nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, chữ trong `<pre>`, số trong ô bảng, ghi chú diễn giả không tính). Số "đo" ở từng mục trang lấy từ `scratchpad/lec08/dem_mat_do8.py` (bản của `scratchpad/lec06/ra-sb/dem_mat_do.py` cho mã `L08-…`, thêm trần 50 cho tiêu đề "Tính đúng: …") trên các chuỗi mặt trang của storyboard; chưa cộng nhãn hình, nên mọi nhãn hình giữ ≤ 5 âm tiết. Người viết deck đo lại bằng `deck_lint.py` (bài học Bài 05–06: ước lượng bằng mắt thấp hơn 40–55 %). Trần theo NT-RL-20 (nới 2026-12-27) và `luat-co-dinh.md`: trang chữ và trang có hình trần 40 (nhắm 30, trang có hình nhắm 20–30); trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" không hình trần 50, có hình trần 40; trang mục tiêu, nội dung, "So sánh …", tổng kết, tài liệu và trang "Bài tập: …" không lời giải trần 80; trung vị deck ≤ 35.
- **Quy ước viết mục "Mặt trang":** chuỗi trong ngoặc kép lên mặt trang đúng chữ; ngoặc kép bên trong chuỗi viết “…”. Dòng đầu mỗi trang nội dung là câu nối ≤ 12 chữ (kết quả thừa hưởng, nhu cầu mới), tính vào mật độ. `hộp:` một hộp nhấn; `hiển thị:` công thức hiển thị; `chú giải:` dòng `.formula-legend`; `bảng:` một bảng; `hình:` một tệp SVG trong `img/lec-08/` với độ rộng đặt trên trang; `listing:` khối `pre.algo-listing` (thụt một TAB mỗi mức); "(hiện dần k)" là `fragment` với `data-fragment-index="k"`.
- **Ký hiệu của bộ tối ưu:** moment bậc hai của RMSProp và Adam viết $\nu$, $\hat\nu$ (điều phối viên 2026-12-31), để không trùng $\hat v(s,w)$ và không trùng phần thưởng $r$; ghi chú đang được sửa theo.
- **Số hiệu khối:** theo ghi chú (Định nghĩa 08.1 … Nhận xét 08.21; Ví dụ 08.1 … 08.16; Tình huống 08.1, 08.2). "(Định nghĩa 08.k)" hay "(Mệnh đề 08.k)" tối đa một lần mỗi trang. Số của bài trước (`06.k`, `07.k`) chỉ ở ghi chú diễn giả, trừ dòng "Nhắc lại:" và câu "trường hợp riêng" (ở đó viết "Bài 07").


## Đồng bộ với deck cuối (2026-12-31)

Tệp này đã được đồng bộ với deck cuối `2627-1/lecture-08-deep-q-learning.html` (commit `ea05aec`, 72 trang, sau bốn vòng chấm). Phần còn lại là storyboard v3; nội dung trang không viết lại. Khi hai bên khác nhau, deck cuối là chuẩn.

- **Thứ tự trang.** Các mục từng trang ở mục 3 đã xếp theo thứ tự deck:
  - mạch 1: `L08-1-09` (ứng dụng Atari) đứng trước `L08-1-08` (câu hỏi);
  - mạch 3: `L08-3-05` (mục tiêu DQN với hai cờ) đứng trước `L08-3-04` (ví dụ mục tiêu cố định);
  - mạch 3: cụm mẫu cũ `L08-3-06`, `L08-3-07` chuyển xuống sau `L08-3-16`, trước `L08-3-18`;
  - mạch 3: `L08-3-17` thành trạm "DQN: phần đã xử lý và phần còn mở" (bảng năm hàng), đặt sau `L08-3-19`; thứ tự cuối mạch là 3-18, 3-19, 3-17, 3-20, 3-21.
- **Tiêu đề.** Tiêu đề các mục `####` lấy theo `h2` của deck (đổi ở 1-05, 1-07, 3-06, 3-14, 3-15, 3-17, 3-18, 3-19, 3-20, 4-01, 4-02, 4-03, 4-06).
- **Câu hỏi.** Mặt trang của 1-08, 2-14, 3-20, 4-06, 5-06 và 6-04 chép lại từ deck, ghi "(theo deck cuối ea05aec)"; bảng mục 1.9 cập nhật theo. Đổi chính:
  - 1-08 dùng $\theta$ thay $w$, lời giải kèm hình `rays-vs-qstar-deck.svg`;
  - 3-20 dùng $C=4$ (một chu kỳ), đáp án $\tfrac{687}{512}$;
  - 4-06 đổi sang bước thứ hai của RMSProp, đáp án $(\tfrac1{\sqrt7};-\tfrac1{\sqrt7})$;
  - 5-06 so hai cặp đường bay, đáp án c và d.
- **Hình.** Mục 5 lập lại theo deck. Trang có hình khác storyboard v3 mang thêm dòng "Hình trên deck cuối (ea05aec)". Hình mới sau vòng chấm: `rays-vs-qstar-deck`, `sg-two-paths-deck`, `online-step-deck`, `two-sources-deck`, `old-sample-target`, `w-chase-target-deck`, `rmsprop-bars-deck`, `w-steps-deck`, `special-case-stairs-deck`. Hình tách lớp: `q-network-racing-deck-{base,mat,nong}`, `fixed-vs-moving-deck-{base,l1,l2,l3}`, `optimizer-steps-deck-{base,l1,l1x2,l2,l3,l4}`, `stack-shift-deck-{base,l1,l2}`.
- **Số đếm.** Bảy trang chép lại mặt trang có số đếm đo lại bằng `dem_mat_do_l08.py`; `L08-3-17` đo 41, trên trần 40 của storyboard một đơn vị (bảng năm hàng của deck). Các trang khác và mục 4 giữ số đo của v3 (trung vị vẫn 35). Số của `deck_lint.py` trên deck là chuẩn.
- **Chưa đồng bộ.** Mặt trang các trang nội dung khác giữ chữ của v3 và có thể lệch câu chữ với deck sau vòng chấm 3–4.

## 1. Câu hỏi, bìa, mục tiêu, khung chung

### 1.1 Câu hỏi trung tâm

"Khi quan sát quá lớn để thiết kế đặc trưng, học giá trị hành động bằng mạng nơ-ron thế nào để quá trình học ổn định?" (đoạn dẫn của ghi chú; dàn ý 1.1). Hộp "Câu hỏi:" ở `L08-1-10`, sau trang bài toán và trang ứng dụng (TB33 dòng 329 của `NGUYEN-TAC-HOC-PHAN.md`: trang "Vấn đề trung tâm" đứng sau hiện tượng mở bài; như deck 04–07); nhắc lại ở `L08-6-03` cùng câu trả lời có điều kiện cho cả bài. Câu trả lời từng mạch chỉ ở ghi chú diễn giả của `L08-1-10` (NT11).

### 1.2 Bìa (NT-RL-8, sửa 2026-12-26)

Bìa không có dòng luận điểm: `h3` "Học tăng cường và lập kế hoạch · Bài 08", `h1` "Mạng Q sâu: bộ nhớ phát lại và mạng mục tiêu" (dàn ý 1.0; VP-RL-11, tiếng Việt trước), tên trường, năm học (khuôn bìa deck 05–07). Ý trung tâm ở trang "Vấn đề trung tâm" và ở ghi chú diễn giả của bìa.

### 1.3 Mục tiêu học tập (NT-RL-13, NT34)

Trang `L08-1-03`: "Sau bài này, sinh viên có thể:" rồi năm dòng (NT-RL-13: 3–5 dòng; chốt 6 của điều phối viên, vòng 1). Ghi chú giữ sáu mục tiêu; dòng 3 gộp mục tiêu 3 (chạy tay DQN) và 4 (dùng lại mẫu cũ) của ghi chú, dòng 5 viết "bước tối ưu thích nghi" thay "bước Adam" vì tên Adam chỉ giải nghĩa ở `L08-4-03` (mục 7, lệch 1). Tính âm tiết: "TD" 2, "DQN" 3, "Q-learning" 3.

| # | Dòng trên trang | Âm tiết | Trang phục vụ | Bài tập của ghi chú | Bài tập của `exercises.md` |
|---|---|---:|---|---|---|
| 1 | Tính hàm mất mát TD của mạng Q trên một lô. | 12 | `L08-2-01`–`L08-2-07`, `L08-3-05`, `L08-3-08` | 08.1, 08.2(a) | 08.7 (gradient qua một nơ-ron), 08.8 (entropy chéo thay bình phương) |
| 2 | Chạy tay Q-learning trực tuyến, đo hai nguồn bất ổn. | 12 | `L08-2-08`–`L08-2-15` | 08.2(b), 08.3 | — |
| 3 | Chạy tay DQN, giải thích điều kiện dùng mẫu cũ. | 12 | `L08-3-01`–`L08-3-16`, `L08-3-21`, `L08-5-01`–`L08-5-03`, `L08-5-06` | 08.4, 08.6(a)–(d) | 08.10 (TD $n$ bước khác chính sách) |
| 4 | Chứng tỏ mạng mục tiêu không ngăn phân kỳ. | 9 | `L08-3-17`–`L08-3-20` | 08.6(e) | — |
| 5 | Tính bước thích nghi, đánh giá việc cắt phần thưởng. | 10 | `L08-4-01`–`L08-4-07`, `L08-5-04`, `L08-5-05`, `L08-5-07`, `L08-5-08` | 08.5, 08.6 | 08.9 |

- Mỗi dòng có trang sinh viên làm đúng việc của động từ: dòng 1 ở `L08-2-05` (thay số $L_B$ trên $\tau_0$), `L08-2-07` (hướng bán gradient và gradient đầy đủ), `L08-3-08` (một bước trên lô hai mẫu); dòng 2 ở bảng chạy tay `L08-2-10`, hai trang đo `L08-2-11`, `L08-2-12`, "Câu hỏi:" `L08-2-14`; dòng 3 ở `L08-3-11`, `L08-3-12` (chạy), `L08-3-06`, `L08-3-07` (Mệnh đề 08.9 và ý tưởng chứng minh), `L08-5-01`, `L08-5-02` (giả thiết Markov bị vi phạm và chồng khung); dòng 4 ở `L08-3-18`, `L08-3-19` và "Câu hỏi:" `L08-3-20`; dòng 5 ở `L08-4-04` (ba bộ tối ưu), "Câu hỏi:" `L08-4-06`, `L08-5-04`, `L08-5-05` (cắt phần thưởng trên xe đua) và bài tổng hợp `L08-5-08`.
- Dòng 1 bao cả việc đọc vector $\mathbf q_\theta(o)$ (Bài tập 08.1): đọc vector là bước đầu của mọi phép tính hàm mất mát.
- Bài 08.7–08.10 của `exercises.md` theo bản bài tập đã rà (điều phối viên 2026-12-31): 08.7 mạch 2, 08.8 mạch 2, 08.9 mạch 4, 08.10 mạch 3. Bài 08.8 (entropy chéo thay bình phương) đổi hàm mất mát trên lô, nên xếp dòng 1; dàn ý 7.2 xếp nó ở mạch 4 (mục 7, lệch 10).
- Trang khung (bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm, tiêu đề mạch, mạch "Tổng kết") phục vụ cả bài; các trang bài toán, ví dụ và ứng dụng của mạch 1 cho dữ liệu của mọi mục tiêu.

### 1.4 Khung lý thuyết chung

- **Bài toán:** điều khiển từ quan sát lớn (Định nghĩa 08.1): MDP có trạng thái kết thúc, $p$ không đổi và không được đọc; tác tử thấy quan sát $O_t$ (ảnh hay vector), $\mathcal O$ lớn đến mức phần lớn quan sát gặp không quá một lần; quan sát Markov; $\mathcal A$ hữu hạn; tìm $Q_\theta(o,a)$ không qua hàm đặc trưng chọn trước sao cho chính sách tham lam theo $Q_\theta$ có lợi tức kỳ vọng cao.
- **Đối tượng:** mạng Q $\mathbf q_\theta(o)\in\mathbb R^{\lvert\mathcal A\rvert}$, $Q_\theta(o,a)$; mạng mục tiêu $Q_{\theta^-}$; mẫu chuyển $(O,A,R,O',Z,U)$; lô $B$, cỡ $\lvert B\rvert$; mục tiêu $y_i$, dự đoán $q_i$, sai số TD $\delta_i$; $\operatorname{sg}$; hàm mất mát $L_B$; bộ nhớ $\mathcal D$, dung lượng $N$; $t$, $k_{\mathrm{opt}}$, $N_{\mathrm{start}}$, $F$, $C$, $T$; bước học $\alpha$; $\varepsilon$; chính sách hành vi $b$; $g$, $m$, $\nu$, $\hat m$, $\hat\nu$, $\rho$, $\beta_1$, $\beta_2$, $\epsilon_{\mathrm{opt}}$; chồng khung $\varphi_t$, số khung $L$.
- **Giả thiết:** $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma<1$; quan sát Markov để viết mục tiêu theo $O_{t+1}$; $Q_\theta$ khả vi theo $\theta$ hầu khắp nơi. Không giả thiết lồi, không giả thiết $q_*$ thuộc lớp hàm.
- **Chuỗi định nghĩa → kết quả → phương pháp:** mạng Q (Định nghĩa 08.2) → hàm tuyến tính và bảng là mạng không tầng ẩn (Hệ quả 08.3) → hàm mất mát TD với mục tiêu dừng gradient (Định nghĩa 08.4) → lô một mẫu cho cập nhật bán gradient (Mệnh đề 08.5) → Q-learning trực tuyến với mạng (Thuật toán 08.6) → hai nguồn bất ổn (Nhận xét 08.7) → bộ nhớ phát lại (Định nghĩa 08.8) và mục tiêu một bước trên mẫu cũ (Mệnh đề 08.9) → mạng mục tiêu (Định nghĩa 08.10), mục tiêu DQN (Định nghĩa 08.11) → DQN (Thuật toán 08.12) với trường hợp riêng Q-learning trực tuyến (Hệ quả 08.13) → bộ ba bất ổn trong DQN, mạng mục tiêu trên mảnh hai trạng thái (Mệnh đề 08.16) → SGD, RMSProp, Adam (Định nghĩa 08.18) không đổi mục tiêu, dữ liệu, lớp hàm (Nhận xét 08.19) → chồng khung (Định nghĩa 08.20), tiền xử lý của DQN (Nhận xét 08.21), cắt phần thưởng (Ví dụ 08.15).
- **Giới hạn:** không có định lý hội tụ cho DQN; tác dụng của bộ nhớ phát lại và mạng mục tiêu chỉ đo bằng thí nghiệm; $N$, $\lvert B\rvert$, $C$ chọn bằng thử; chồng khung không bảo đảm Markov; cắt phần thưởng đổi bài toán được học; mục tiêu dùng phép cực đại (dòng "**Lưu ý:**" ở `L08-6-06`; mặt trang không nêu tên bài sau, `luat-co-dinh.md`).

### 1.5 Ánh xạ NT-RL-14 (một bài toán; cách làm thô, thuật toán chính, hai cải tiến)

| Bước | Cách làm thô: Q-learning trực tuyến với mạng (mạch 2, vòng rút gọn) | DQN (mạch 3, vòng đủ) | Cải tiến 1: bộ tối ưu thích nghi (mạch 4, vòng rút gọn) | Cải tiến 2: tiền xử lý quan sát (mạch 5, vòng rút gọn) |
|---|---|---|---|---|
| 1 bài toán | `L08-1-05` (quan sát Atari, bảng không lưu được), `L08-1-06` (Định nghĩa 08.1) | — | — | — |
| 2 ví dụ | `L08-1-07` (xe đua với quan sát mức nóng, phi ví dụ của bài toán; mốc của Bài 07 ở `L08-2-10`) | — | — | — |
| 3 ứng dụng có nguồn | `L08-1-09` | — | — | — |
| 4 tính chất | `L08-2-01`–`L08-2-07` (mạng Q, trường hợp riêng, hàm mất mát TD, Mệnh đề 08.5, dừng gradient) | — | — | — |
| 9 giới hạn có số | `L08-1-08`: với đặc trưng mức nóng, hiệu $o\,(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ cùng dấu ở hai trạng thái | `L08-2-13`: $\delta(\tau_0)$ giữ $2$; sáu chuyển ở Mát đổi hành động ở Nóng | `L08-4-01`: $g=(-1;10)$, SGD đi $(\tfrac14;-\tfrac52)$ | `L08-5-01`: hai trạng thái cùng một khung, cùng $\mathbf q_\theta$ |
| 5 ý tưởng + cập nhật tính tay | `L08-2-08`: $\tau_0$ từ $\theta=0$: $\theta=(0;\tfrac12)$ | `L08-3-01`–`L08-3-08` (bộ nhớ, Mệnh đề 08.9, mạng mục tiêu, mục tiêu DQN); `L08-3-08`: lô $\{\tau_0,\tau_1\}$, $\theta=(\tfrac14;\tfrac14)$ | `L08-4-01`: RMSProp một bước, $(\tfrac12;-\tfrac12)$ | `L08-5-01`, `L08-5-02`: hai khung chồng cho hai đầu vào khác nhau |
| 6 listing + chạy tay | `L08-2-09` (dòng đổi so với Thuật toán 07.27 tô); `L08-2-10` | `L08-3-09`, `L08-3-10` (thân chính, hàm con); `L08-3-11`, `L08-3-12` | `L08-4-03` (dòng đổi của `BƯỚC-GRADIENT` tô, `adam_step`); `L08-4-04` (hàng SGD cạnh bên) | `L08-5-03` (dòng đổi của `DQN` tô, `stack_frames`, `clip_reward`); `L08-5-04` (chồng khung dịch một ô, `clip_reward` trên lượt 1) |
| 7 cài đặt | ghi chú diễn giả `L08-2-09` | `L08-3-13`, `L08-3-14` | `L08-4-03` | ghi chú (dòng chú thích ▷) `L08-5-03` |
| 8 đánh giá | `L08-2-11`–`L08-2-13` (mục tiêu di động, mẫu liền nhau, hai nguồn) | `L08-3-15`–`L08-3-19` (chi phí, 49 trò, phép thử loại bỏ, bộ ba bất ổn, Mệnh đề 08.16, ý tưởng chứng minh) | `L08-4-05` (bộ tối ưu không đổi bài toán học) | `L08-5-05` (cắt phần thưởng đổi bài toán; chồng khung không bảo đảm Markov) |
| 10 câu hỏi, bài tập | `L08-2-14`, `L08-2-15` (Bài tập 08.3) | `L08-3-20`, `L08-3-21` (Bài tập 08.4) | `L08-4-06`, `L08-4-07` (Bài tập 08.5) | `L08-5-06`; bài tổng hợp `L08-5-07`, `L08-5-08` (Bài tập 08.6, lời giải trên mặt trang) |

- **Vòng đủ** (DQN): hai cơ chế, mỗi cơ chế đi khung NT-RL-19 (nhu cầu từ `L08-2-12`, `L08-2-11`; trực quan; định nghĩa; ví dụ và phi ví dụ có số; liên hệ thực tế) → ý tưởng với câu "tương tự … nhưng khác ở …" và một cập nhật tính tay → listing thân chính và hàm con (hai trang tiếp nối) → chạy tay hiện dần trên lượt 1, rồi so với cách làm thô, cùng trường hợp riêng → "Cài đặt" (không khối mã; tên hàm của ghi chú ở dạng `code`) và cấu hình Atari → đánh giá: chi phí, kết quả có nguồn, phép thử loại bỏ, phạm vi bảo đảm (Mệnh đề 08.16, ý tưởng chứng minh ngay sau).
- **Vòng rút gọn** (cách làm thô, hai cải tiến): giới hạn có số của công cụ trước → ý tưởng với một cập nhật tính tay → listing chỉ tô dòng đổi → chạy tay trên cùng dữ liệu, cột của công cụ trước cạnh bên → đánh giá. Điểm cài đặt của cách làm thô ở ghi chú diễn giả của listing; của tiền xử lý ở dòng chú thích ▷ của listing.
- **Quan hệ tổng quát–riêng nói rõ trên mặt trang** (yêu cầu tác giả; mỗi câu viết "… là trường hợp riêng …"):
  - hàm giá trị hành động tuyến tính của Bài 07 là trường hợp riêng của mạng Q không tầng ẩn; bảng $Q$ là trường hợp riêng với đầu vào chỉ thị (Hệ quả 08.3): `L08-2-04`;
  - với lô một mẫu và mạng không tầng ẩn, cập nhật Q-learning bán gradient của Bài 07 là trường hợp riêng của bước gradient trên $L_B$ (Mệnh đề 08.5): `L08-2-06`; bảng chạy tay `L08-2-10` cho lại đúng số của Bài 07;
  - Q-learning trực tuyến là trường hợp riêng của DQN với $N=1$, $\lvert B\rvert=1$, $N_{\mathrm{start}}=1$, $F=1$, $C=1$ (Hệ quả 08.13): `L08-3-12`; $C=1$ là trường hợp không có mạng mục tiêu: `L08-3-04` và Mệnh đề 08.16 (`L08-3-18`);
  - RMSProp với $\rho=\beta_2$ là trường hợp riêng của Adam với $\beta_1=0$ và bỏ hiệu chỉnh độ chệch: `L08-4-03`.

### 1.6 Màu (NT32)

| Macro | Lớp | Đại lượng | Màu |
|---|---|---|---|
| `\tA` | `term-a` | phần thưởng $R$, $R_i$, $R_{t+1}$, $r$ | #B15A2B |
| `\tB` | `term-b` | $\gamma$ | #1565C0 |
| `\tC` | `term-c` | mục tiêu $y$, $y_i$; tham số mạng mục tiêu $\theta^-$ khi viết riêng; nhãn $2\gamma w^-$ của mảnh hai trạng thái | #7B5EA7 |
| `\tD` | `term-d` | giá trị $Q_\theta$, $\mathbf q_\theta$, dự đoán $q$, $q_i$, $q_*$ | #00796B |

- Màu khớp bộ hình (`scratchpad/lec08/hinh/danh-sach.md`: phần thưởng #B15A2B, mục tiêu và $\theta^-$ #7B5EA7, giá trị #00796B, nền đổi #FFE9A8) và Bài 05–07.
- $\theta$, $\alpha$, $\delta_i$, $\nabla q_i$, $g$, $\nu$, $m$, $\kappa_C$ không tô; chúng được đánh dấu bằng `\underbrace` và dòng chú giải. Màu không bao giờ là kênh duy nhất: mỗi số hạng có nhãn hay chú giải bằng chữ.
- Trong mục tiêu, $\tfrac12$ là $\gamma$ (xanh); trong quy tắc cập nhật, $\tfrac14$ là $\alpha$ (đen); trên mảnh hai trạng thái $\gamma=\tfrac34$ (xanh).
- KaTeX: không `\tag`, không chữ Việt trong `\text{}` (NT26); trạng thái và hành động chữ đứng: $\mathrm M$, $\mathrm N$, $\mathrm Q$, $\mathrm{ch}$, $\mathrm{nh}$, $\theta_{\mathrm{ch}}$, $\theta_{\mathrm{nh}}$, $k_{\mathrm{opt}}$, $N_{\mathrm{start}}$, $\epsilon_{\mathrm{opt}}$. Nhãn `\underbrace` viết `_{(1)}`, chữ của nhãn ở dòng chú giải.

### 1.7 Công thức trung tâm mỗi mạch (NT31, NT32)

| Mạch | Công thức | Số hạng có nhãn | Dòng thay số (ví dụ của mạch) | Trang |
|---|---|---|---|---|
| 2 | $L_B(\theta)=\tfrac1{2\lvert B\rvert}\sum_i\bigl(\underbrace{\operatorname{sg}(\tC{y_i})}_{(1)}-\underbrace{\tD{q_i}}_{(2)}\bigr)^2$, $\tC{y_i}=\tA{R_i}+\tB\gamma(1-Z_i)\max_{a'}\tD{Q_\theta(O'_i,a')}$ | (1) mục tiêu, không nhận gradient; (2) dự đoán $Q_\theta(O_i,A_i)$, nhận gradient | $\tau_0$, $\theta=0$: $y=\tA2+\tB{\tfrac12}\cdot0=2$, $q=0$, $L_B=\tfrac12\cdot2^2=2$ | `L08-2-05` |
| 2 | $-\nabla L_B=\tfrac1{\lvert B\rvert}\sum_i\underbrace{\delta_i}_{(1)}\underbrace{\nabla q_i}_{(2)}$ | (1) sai số TD của mẫu; (2) hướng chỉ qua đầu ra của hành động đã làm | $\tau_2$: $\delta=\tfrac{17}8$, $\nabla q=(0;1)$, hướng $(0;\tfrac{17}8)$ | `L08-2-06`, `L08-2-07` |
| 3 | $\tC{y_i}=\underbrace{\tA{R_i}}_{(1)}+\tB\gamma\,\underbrace{(1-Z_i)}_{(2)}\,\underbrace{\max_{a'}Q_{\tC{\theta^-}}(O'_i,a')}_{(3)}$ | (1) thưởng một bước; (2) mặt nạ kết thúc; (3) giá trị tốt nhất ở quan sát kế, đọc trên mạng mục tiêu | $\tau_0$, $\theta^-=0$: $y=\tA2+\tB{\tfrac12}\cdot1\cdot0=2$; $\tau_3$, $Z=1$: $y=-10$ | `L08-3-05` |
| 3 | $\kappa_C=\underbrace{2\tB\gamma}_{(1)}-\underbrace{(2\tB\gamma-1)(1-\alpha)^C}_{(2)}$ | (1) hệ số của nhãn đứng yên $2\gamma w^-$; (2) phần khoảng cách còn lại sau $C$ bước | $\tB\gamma=\tfrac34$, $\alpha=\tfrac14$, $C=2$: $\tfrac32-\tfrac12\cdot\tfrac9{16}=\tfrac{39}{32}$ | `L08-3-18` |
| 4 | $\theta_j\leftarrow\theta_j-\alpha\,\dfrac{\overbrace{g_j}^{(1)}}{\underbrace{\sqrt{\nu_j}}_{(2)}+\epsilon_{\mathrm{opt}}}$, $\nu_j\leftarrow\rho\nu_j+(1-\rho)g_j^2$ | (1) gradient của tọa độ $j$; (2) độ lớn gradient trung bình của tọa độ đó | $\rho=\tfrac34$: $\nu=(\tfrac14;25)$, $\sqrt\nu=(\tfrac12;5)$, bước $(\tfrac12;-\tfrac12)$ | `L08-4-02` |
| 5 | $\varphi_t=\bigl(\underbrace{x_{t-L+1}}_{(1)},\dots,\underbrace{x_t}_{(2)}\bigr)$ | (1) khung cũ nhất được giữ; (2) khung hiện tại | $L=4$: $(x_{t-3},x_{t-2},x_{t-1},x_t)$, $84\cdot84\cdot4=28\,224$ số | `L08-5-02` |

- Mỗi trang có công thức trung tâm có một dòng "Trực quan." (NT31). Dòng thay số viết một phép tính mỗi dòng và kết thúc ở một số dùng lại ở trang sau.
- Mỗi kết quả chính có dòng "vì" hay trang "Ý tưởng chứng minh" ngay sau: Hệ quả 08.3 (`L08-2-04`, "vì hai công thức trùng nhau từng chữ"), Mệnh đề 08.5 (`L08-2-06`, dòng đầu của khối hiển thị đạo hàm qua $\operatorname{sg}$), Mệnh đề 08.9 (`L08-3-07` "Ý tưởng chứng minh"), Hệ quả 08.13 (`L08-3-12`, câu mở trang; lý do ở ghi chú diễn giả), Mệnh đề 08.16 (`L08-3-18`; `L08-3-19` "Ý tưởng chứng minh"), Nhận xét 08.19 (`L08-4-05`, quy nạp theo dấu), Ví dụ 08.15 (`L08-5-05`, thế $v=(2;2)$ vào phương trình Bellman tối ưu).

### 1.8 Ký hiệu và thuật ngữ

- Ký hiệu theo Bảng ký hiệu của ghi chú. Vector viết $(a;b)$. Trên xe đua: $\theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$, $\mathbf q_\theta(o)=(Q_\theta(o,\mathrm{ch});Q_\theta(o,\mathrm{nh}))$; mạng chạy tay là mạng không tầng ẩn $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$; mẫu chuyển viết $(\mathrm M,\mathrm{nh},2,\mathrm N)$ theo thứ tự quan sát, hành động, phần thưởng, quan sát kế.
- Tên được giải thích ở lần dùng đầu trên mặt trang (yêu cầu tác giả 2026-12-27):
  - DQN "mạng Q sâu (Deep Q-Network)", $\theta$ thay $w$: dòng "Ký hiệu:" `L08-1-02`; TD "sai phân thời gian (TD)": chú giải công thức `L08-1-02` (v3, theo nhận xét vòng 2: mỗi tên ở nơi sinh viên cần dùng);
  - $O_t$ (quan sát): hình và hộp định nghĩa `L08-1-06`; $Q_\theta(o,a)$: hộp định nghĩa `L08-1-06`; mạng Q, $\mathbf q_\theta(o)$: định nghĩa `L08-2-01`;
  - Mát (M), Nóng (N), Quá nhiệt (Q), chậm (ch), nhanh (nh), quan sát $o=1$, $o=2$: hình và dòng đầu `L08-1-07`; lượt 1 và $\tau_0,\dots,\tau_3$: dòng "Lượt 1, với ch: chậm, nh: nhanh:" `L08-1-07`, dùng lại ở mọi bảng chạy tay; $q_*$, $\pi_*$: `L08-1-07`;
  - $\mathcal O$, $\mathcal A$: `L08-1-06`; $h(o)$, $u_a$ (tầng ẩn, hàng của tầng ra): `L08-2-02`; $\hat v(o,\theta)$: `L08-2-03`; $x(o)$, $e_a$: `L08-2-04`;
  - lô $B$, cỡ lô $\lvert B\rvert$, $y_i$, $q_i$, $\delta_i$, $Z_i$, $\operatorname{sg}$, $L_B$: `L08-2-05`; $\nabla q_i$: `L08-2-06`;
  - $\mathcal D$, dung lượng $N$: `L08-3-01`; $\theta^-$: định nghĩa `L08-3-03` (v3: cụm mẫu cũ chuyển ra sau mục tiêu DQN, nên $\theta^-$ có trước khi dùng); $C$: `L08-3-03`; $k_{\mathrm{opt}}$, $t$: `L08-3-08`; $U$: `L08-3-05`; $T$, $N_{\mathrm{start}}$, $F$: bảng `L08-3-09`; $\kappa_C$, $w$, $w^-$, $s_1$, $s_2$: `L08-3-18`;
  - $g$: `L08-4-01`; $\nu$, $\rho$, $\epsilon_{\mathrm{opt}}$: `L08-4-02`; $m$, $\beta_1$, $\beta_2$, $\hat m$, $\hat\nu$: `L08-4-03`;
  - $x_t$ (khung), $L$, $\varphi_t$: `L08-5-02`.
- Thuật ngữ (VP-RL-11): tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu trên trang nội dung. Lần đầu: mạng Q (Q-network) `L08-2-01`; tầng ẩn (hidden layer), tầng ra (output layer) `L08-2-01`; lô (minibatch), phép dừng gradient (stop-gradient), hàm mất mát TD `L08-2-05`; phép chọn theo hành động `L08-2-07`; bộ nhớ phát lại (experience replay), bộ đệm vòng `L08-3-01`; tỉ số lấy mẫu quan trọng (importance sampling ratio) `L08-3-07`; mạng mục tiêu (target network), đồng bộ `L08-3-03`; cờ kết thúc, cờ cắt ngắn `L08-3-05`; phép thử loại bỏ (ablation) `L08-3-16`; bộ ba bất ổn (deadly triad) `L08-1-02`; bộ tối ưu thích nghi `L08-4-01`; SGD "hạ gradient ngẫu nhiên (stochastic gradient descent, SGD)" `L08-4-01`; hiệu chỉnh độ chệch (bias correction) `L08-4-03`; chồng khung hình (frame stacking) `L08-5-02`; cắt phần thưởng (reward clipping) `L08-5-03`.
- Tên thuật toán và thủ tục viết hoa theo ghi chú: Q-HỌC-TRỰC-TUYẾN, DQN; CHỌN-ε-THAM-LAM, MỤC-TIÊU-CỰC-ĐẠI, BƯỚC-GRADIENT, LƯU-MẪU, RÚT-LÔ, MỤC-TIÊU-DQN, ĐỒNG-BỘ (Thuật toán 08.6, 08.12, Định nghĩa 08.8). Listing của mạch 4, 5 dùng tên hàm của ghi chú `adam_step`, `stack_frames`, `clip_reward` (chốt 11), không đặt tên thủ tục mới.
- Tên hàm Python (ghi chú §2.3, §3.3, §4.1, §5): `q_net`, `grad_q`, `td_loss`, `gradient_step_batch`, `max_target`, `epsilon_greedy_action`, `online_q_learning`, `Replay` (`add`, `sample`), `dqn_target`, `train_dqn`, `rmsprop_step`, `adam_step`, `stack_frames`, `clip_reward`; notebook: `dqn_loss`, `gather`, `torch.no_grad()`.

### 1.9 Câu hỏi mỗi mạch và hiểu nhầm (NT33, TB22)

| Mạch | Trang | Câu hỏi (mặt trang deck cuối) | Đáp án đúng | Phương án sai ↔ hiểu nhầm (ghi chú diễn giả của deck) |
|---|---|---|---|---|
| 1 | `L08-1-08` | $\theta_{\mathrm{ch}}\ne\theta_{\mathrm{nh}}$: tham lam đạt chính sách nào? | B. luôn chậm hoặc luôn nhanh | A. cả bốn chính sách tất định ↔ đếm tham số thay cho xét dấu; C. chỉ $\pi_*$ ↔ hiệu của $q_*$ trái dấu ở Mát và Nóng, mạng không tầng ẩn không đạt; D. không có ↔ $\theta=(0;1)$ cho luôn nhanh, $\theta=(1;0)$ cho luôn chậm |
| 2 | `L08-2-14` | Một cập nhật trên $\tau_0$ từ $\theta=(0;0)$, $\alpha=\tfrac18$; $\delta(\tau_0)$ sau bước? | C. $2$ ($q'=\tfrac14$, $y'=\tfrac94$) | A. $0$ ↔ hồi quy với nhãn cố định; B. $\tfrac74$ ↔ giữ mục tiêu $y=2$; D. $\tfrac94$ ↔ lấy mục tiêu mới làm sai số, quên trừ dự đoán mới |
| 3 | `L08-3-20` | Mảnh hai trạng thái, sau bốn cập nhật, $w$ bằng bao nhiêu? ($\gamma=\tfrac34$, $\alpha=\tfrac14$, $C=4$, $w_0=1$) | C. $\tfrac{687}{512}\approx1{,}34$ | A. $(\tfrac98)^4$ ↔ không có mạng mục tiêu; B. $(\tfrac{39}{32})^2$ ↔ kết quả với $C=2$; D. $\tfrac32$ ↔ nhầm giới hạn của $\kappa_C$ khi $C$ lớn với $w$ |
| 4 | `L08-4-06` | RMSProp, $\rho=\tfrac34$, $\epsilon_{\mathrm{opt}}\approx0$, nhận lại $g=(-1;10)$ ở bước 2. Bước bằng bao nhiêu? | B. $(\tfrac1{\sqrt7};-\tfrac1{\sqrt7})$ | A. $(\tfrac12;-\tfrac12)$ ↔ coi $\nu$ khởi tạo lại mỗi lần gọi; C. $(\tfrac14;-\tfrac14)$ ↔ bước đầu của Adam; D. $(\tfrac14;-\tfrac52)$ ↔ bước SGD |
| 5 | `L08-5-06` | Số: hàng của bóng. Đầu vào nào phân biệt cả hai cặp? (cặp 1: $2\to5$ và $8\to5$; cặp 2: $2\to5$ và $5\to2$) | c (chồng bốn khung) và d (chồng hai khung cuối) | a. khung cuối ↔ sai ở cặp 1, khung hiện tại trùng nhau; b. ảnh trung bình ↔ sai ở cặp 2, trung bình như nhau |

- Mỗi câu đứng sau ý chính cuối của mạch (NT33, TB22), trước trang "Bài tập: …". Lời giải trên mặt trang (fragment) phân biệt đáp án đúng với từng phương án nhiễu (bài học Bài 05), và hình hay bảng lời giải là fragment hiện cùng "Lời giải:".
- Câu hỏi của mạch 1 (`L08-1-08`, dàn ý A08) đứng ngay sau ví dụ xe đua, như `L07-1-08` của Bài 07; nó chỉ ra giới hạn mở mạch 2.

### 1.10 Quy ước markup (`order_check.py`)

- Mạch 1 `data-mach="mo-dau"`; mạch 2 `data-mach="chinh" data-bai-toan="1"`; mạch 3 `data-mach="chinh" data-bai-toan="1"`; mạch 4 và 5 `data-mach="cai-tien" data-bai-toan="1"`; mạch 6 `data-mach="tong-ket"`. Một bài toán (dàn ý mục 2).
- Bài toán 1: `bai-toan` `L08-1-05` (đầu tiên), `vi-du` `L08-1-07`, `bai-toan` `L08-1-06` (Định nghĩa 08.1), `ung-dung` `L08-1-09`, `tinh-chat` đầu tiên `L08-2-01`; các trang này mang `data-bai-toan="1"`. Thứ tự lần đầu bai-toan → vi-du → ung-dung → tinh-chat đúng.
- `data-thuat-toan` và `data-vai`:
  - `q-hoc-truc-tuyen` (`L08-2-08`–`L08-2-15`), `data-vai="cai-tien"` ở `L08-2-09`: `y-tuong` `L08-2-08` trước listing, `chay-tay` `L08-2-10` ngay sau, `danh-gia` `L08-2-11`–`L08-2-13`;
  - `dqn` (`L08-3-01`–`L08-3-21`), `data-vai="chinh"` ở `L08-3-09`, `L08-3-10` (listing hai trang tiếp nối). Thứ tự trên deck cuối: `y-tuong` `L08-3-01`, `L08-3-02`, `L08-3-03`, `L08-3-05`, `L08-3-04`, `L08-3-08`; `chay-tay` `L08-3-11` (có `.fragment`), `L08-3-12`; `cai-dat` `L08-3-13`, `L08-3-14`; `danh-gia` `L08-3-15`, `L08-3-16`; `tinh-chat` `L08-3-06`; `y-tuong-chung-minh` `L08-3-07`; `danh-gia` `L08-3-18`; `y-tuong-chung-minh` `L08-3-19`; `danh-gia` `L08-3-17`; `cau-hoi` `L08-3-20`; `bai-tap` `L08-3-21`.
  - `bo-toi-uu-thich-nghi` (`L08-4-01`–`L08-4-07`), `data-vai="cai-tien"` ở `L08-4-03`: `y-tuong` `L08-4-01`, `L08-4-02`, `chay-tay` `L08-4-04`, `danh-gia` `L08-4-05` (cài đặt ở ghi chú diễn giả `L08-4-03`);
  - `tien-xu-ly` (`L08-5-01`–`L08-5-08`), `data-vai="cai-tien"` ở `L08-5-03`: `y-tuong` `L08-5-01`, `L08-5-02`; `chay-tay` `L08-5-04`; `danh-gia` `L08-5-05`.
- Mỗi mạch `chinh`/`cai-tien` có `cau-hoi` và `bai-tap`: `L08-2-14`/`L08-2-15`, `L08-3-20`/`L08-3-21`, `L08-4-06`/`L08-4-07`, `L08-5-06`/`L08-5-07`, `L08-5-08`. Ghi chú diễn giả của `L08-1-09` có năm và "Nguồn".
- Listing: `div.algo-listing-cols` (hai cột, `code-left`), `pre.algo-listing` > `code.hljs.nohighlight[data-noescape data-trim]`, `span.algo-name`, `span.line-changed` (dòng đổi), `span.algo-comment` ("▷ …"), một TAB mỗi mức thụt. Mỗi thủ tục ≤ 20 dòng, mỗi cột ≤ 14 dòng.
- Chạy tay: `table.trace.calc`, mỗi lượt bấm một hàng `tr.trace-step.fragment[data-fragment-index]` ứng một lần chạy các dòng của listing (ghi ở ghi chú diễn giả); ô đổi `td.trace-cell-changed`; fragment chỉ thêm, không xóa.
- Mã trang `L08-k-mm` (NGUYEN-TAC-HOC-PHAN §5): bìa `L08-1-01`; trang tiêu đề mạch `L08-k-00`, `id="mach-k"`, `section.strand-title`. Ánh xạ từ mã dàn ý ở mục 7.1.
- Không có "Bước <số>" trên mặt trang hay trong ghi chú diễn giả; không mã trang, không huy hiệu số ngoài danh sách đánh số trên cùng trang; không nêu tên hay số hiệu bài sau trên mặt trang (`luat-co-dinh.md`).

### 1.11 Sơ đồ neo (TB2, NT-RL-14)

- `anchor-chain-deck.svg` (khối bài toán "Điều khiển từ quan sát lớn" → "Q-learning trực tuyến với mạng" → "DQN: bộ nhớ phát lại, mạng mục tiêu" → "Bộ tối ưu thích nghi" → "Tiền xử lý ảnh Atari" → "Tổng kết"; dưới mũi tên là giới hạn mở khối sau) ở `L08-1-04`.
- `anchor-chain-l6.svg` (cùng chuỗi, dưới mỗi khối một giới hạn định tính, TB32) ở `L08-6-01`, sau khi bỏ nhãn "Bài 09: chệch cực đại" (H1 ở mục "Hình cần vẽ"; `luat-co-dinh.md`: không nêu tên bài sau trên mặt trang).
- Trang tiêu đề mạch không có bản thu nhỏ: NT-RL-18 chỉ cho `h2` và `p.strand-keys`, như deck 04–07. Bản thu nhỏ `anchor-chain-l2…l5.svg` không dùng (mục 7, lệch 2; mục 8, điểm 1).

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề mạch | Chức năng | Đầu vào | Đầu ra | Đóng góp cho câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---:|---:|
| 1. Mở đầu | `mo-dau` | không (bìa `L08-1-01`) | quan sát Atari quá lớn cho bảng; xe đua với quan sát mức nóng và mốc của Bài 07; câu hỏi về chính sách đạt được; Định nghĩa 08.1; ứng dụng; câu hỏi trung tâm | Bài 07: $\hat q(s,a,w)=w_a^\top x(s)$ trên đặc trưng chọn tay, Q-learning bán gradient có đủ bộ ba bất ổn | $28\,224$ số mỗi quan sát Atari; trên xe đua, mọi $w$ chỉ cho "luôn chậm" hay "luôn nhanh" | nêu câu hỏi; cho thấy cần một hàm tự học đặc trưng | 10 | 12 |
| 2. Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến | `chinh`, bài toán 1 | `L08-2-00` (`#/2`) | mạng Q, trường hợp riêng; hàm mất mát TD, dừng gradient, Mệnh đề 08.5; cách làm thô Q-HỌC-TRỰC-TUYẾN (vòng rút gọn); hai nguồn bất ổn có số | mạng thay đặc trưng tay; cần cách học nó từ mẫu chuyển | $\theta=(\tfrac58;-5)$ sau lượt 1, trùng Bài 07; $\delta(\tau_0)$ giữ $2$; sáu chuyển ở Mát đổi hành động ở Nóng | học mạng bằng bước gradient trên mục tiêu Q-learning, và hai lý do việc học đó bất ổn | 16 | 27 |
| 3. DQN: bộ nhớ phát lại và mạng mục tiêu | `chinh`, bài toán 1 | `L08-3-00` (`#/3`) | bộ nhớ phát lại, Mệnh đề 08.9; mạng mục tiêu; mục tiêu DQN; DQN vòng đủ; Hệ quả 08.13; cài đặt, cấu hình Atari; chi phí, 49 trò, phép thử loại bỏ; bộ ba bất ổn, Mệnh đề 08.16 | cần mục tiêu đứng yên và mẫu không liền nhau | $\theta=(\tfrac38;-\tfrac{129}{64})$ sau lượt 1; trường hợp riêng cho lại $(\tfrac58;-5)$; $\kappa_C>1$ với mọi $C$ | hai cơ chế ổn định có bằng chứng thực nghiệm; không bảo đảm hội tụ | 22 | 42 |
| 4. Bộ tối ưu thích nghi | `cai-tien`, bài toán 1 | `L08-4-00` (`#/4`) | giới hạn: một bước học chung; RMSProp; Adam (vòng rút gọn, cấu hình thực ở ghi chú diễn giả); bộ tối ưu không đổi bài toán học | trên lô $\{\tau_1,\tau_3\}$, $g=(-1;10)$ | SGD $(\tfrac14;-\tfrac52)$, RMSProp $(\tfrac12;-\tfrac12)$, Adam $(\tfrac14;-\tfrac14)$; $w$ của mảnh hai trạng thái vẫn tăng | bước đều hơn giữa các tọa độ, không thêm bảo đảm | 8 | 13 |
| 5. Tiền xử lý quan sát Atari | `cai-tien`, bài toán 1 | `L08-5-00` (`#/5`) | giới hạn: một khung không Markov; chồng khung; tiền xử lý của DQN (vòng rút gọn); chạy tay chồng khung; so sánh cắt phần thưởng; bài tổng hợp | mục tiêu theo $O_{t+1}$ cần quan sát Markov; một khung không cho hướng bay | chồng khung phân biệt hai hướng bay; $q_*$ sau cắt $(2;2;2;-1)$; bài tổng hợp $\theta=(\tfrac58;\tfrac{25}{64})$ | chồng khung giữ thông tin chuyển động, không bảo đảm Markov; cắt phần thưởng cho một bước học chung, với cái giá đổi bài toán | 9 | 15 |
| 6. Tổng kết | `tong-ket` | `L08-6-00` (`#/6`) | kết quả chính; bốn phương pháp trên sơ đồ neo; câu trả lời có điều kiện; câu hỏi tự kiểm tra; bài tập về nhà; tài liệu | mạch 1–5 | câu trả lời của bài; giới hạn: không bảo đảm hội tụ, quan sát chỉ gần Markov | trả lời câu hỏi trung tâm kèm giả thiết | 7 | 11 |
| **Tổng** | | | | | | | **72** | **120** |

**Liên kết giữa các mạch.**

- 1 → 2: với đặc trưng mức nóng, hiệu $o\,(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ cùng dấu ở Mát và Nóng, nên cần một hàm học đặc trưng từ mức nóng (mặt trang: `L08-1-08`, câu nối `L08-2-01`).
- 2 → 3: $\delta(\tau_0)$ giữ $2$ sau mọi bước, và sáu mẫu liền nhau ở Mát đổi hành động ở Nóng; cần mục tiêu cố định một thời gian và lô trộn mẫu cũ với mới (mặt trang: `L08-2-13`; câu nối `L08-3-03`; ghi chú diễn giả `L08-3-01`).
- 3 → 4: mỗi bước tối ưu của DQN dùng một bước học $\alpha$ chung, trong khi trên lô $\{\tau_1,\tau_3\}$ hai tọa độ gradient lệch mười lần (mặt trang: `L08-4-01`).
- 4 → 5: bộ tối ưu đổi bước, nhưng mục tiêu theo $O_{t+1}$ vẫn cần quan sát Markov, mà một khung Atari không cho vận tốc (mặt trang: `L08-4-05`, `L08-5-01`).
- 5 → 6: mọi cải tiến giữ mục tiêu Q-learning một bước và đủ ba yếu tố của bộ ba bất ổn; bằng chứng ổn định là thực nghiệm (mặt trang: `L08-5-05`, `L08-6-01`, `L08-6-02`).

Số trang: 72 ≤ 72 (mục 6). Dàn ý có 66 trang; chênh lệch ở mục 7 (lệch 4–9). Danh sách 72 mã trang ở mục 7.1 là chuẩn.

## 3. Mục từng trang

### Mạch 1. Mở đầu

`#/1`, `data-mach="mo-dau"`, `L08-1-01`–`L08-1-10`, 10 trang, 12 phút; ghi chú phần mở chương, tiên quyết, §1.1–§1.3.

**Dòng dẫn (cho người viết, không lên trang).** Từ quan sát Atari quá lớn cho một bảng, phát biểu bài toán điều khiển từ quan sát lớn; xe đua là bản tính tay của bài toán và cho thấy đặc trưng chọn tay của Bài 07 giới hạn các chính sách tham lam đạt được.

**Câu chuyện.** Bài 07 thay bảng bằng hàm tuyến tính trên đặc trưng chọn trước, và cách học đó có đủ bộ ba bất ổn. Trên Atari, một quan sát có $28\,224$ số, nên không bảng nào lưu được, và đặc trưng chọn tay phụ thuộc từng trò. Bài toán điều khiển từ quan sát lớn đòi học $Q_\theta(o,a)$ từ tương tác, với quan sát Markov và tập hành động hữu hạn. Xe đua thỏa mọi giả thiết trừ quan sát lớn; với đặc trưng mức nóng, hiệu nhanh trừ chậm ở Nóng gấp đôi ở Mát, nên chỉ "luôn chậm" và "luôn nhanh" đạt được, không đạt $\pi_*$. DQN trên Atari là ứng dụng xuyên bài; câu hỏi trung tâm hỏi cách học mạng Q cho ổn định.

**Thứ tự trên deck.** bìa → tiên quyết → mục tiêu → nội dung → quan sát Atari (`bai-toan`) → bài toán điều khiển từ quan sát lớn (`bai-toan`, Định nghĩa 08.1) → xe đua (`vi-du`, phi ví dụ của bài toán) → ứng dụng (`ung-dung`) → câu hỏi về chính sách đạt được → vấn đề trung tâm (thứ tự deck cuối). Thứ tự theo góp ý mạch 1 vòng 1, §6: bài toán phát biểu trước, xe đua làm phi ví dụ ngay sau định nghĩa. `order_check.py` chỉ xét lần đầu của mỗi bước: `bai-toan` `L08-1-05` → `vi-du` `L08-1-07` → `ung-dung` `L08-1-09` → `tinh-chat` `L08-2-01`.

**Cụm khái niệm.** Mạch 1 không có khái niệm cốt lõi mới. Bài toán (Định nghĩa 08.1) là khung của bài (mục 1.4); phi ví dụ của nó (xe đua, chỉ hai quan sát) ở mặt trang `L08-1-07`. Giới hạn của đặc trưng chọn tay (`L08-1-08`) là đầu vào của mạng Q (`L08-2-01`).

#### `L08-1-01` Mạng Q sâu: bộ nhớ phát lại và mạng mục tiêu
- **Dữ liệu:** `data-buoc="bia"`; section ngoài `data-mach="mo-dau"`. Mã dàn ý A01.
- **Mặt trang:**
  - h3: "Học tăng cường và lập kế hoạch · Bài 08"
  - h1: "Mạng Q sâu: bộ nhớ phát lại và mạng mục tiêu"
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không đếm (bìa). Không dòng luận điểm (NT-RL-8, sửa 2026-12-26).
- **Ghi chú diễn giả:** Bài 07 học giá trị hành động bằng hàm tuyến tính trên đặc trưng chọn trước. Bài này thay hàm đó bằng một mạng nơ-ron nhận thẳng quan sát, gọi là mạng Q. Học mạng Q từng chuyển một thì bất ổn vì hai lý do; DQN thêm bộ nhớ phát lại và mạng mục tiêu để giảm hai lý do đó. Cuối bài là bộ tối ưu thích nghi và cách xử lý ảnh Atari. (≈ 95 âm tiết)
- **Lý do:** NT11, NT-RL-8. **Mục tiêu:** khung. **Liên kết:** → tiên quyết.
- **Quyết định:** sửa (bìa cũ `L08-01` mang tên tiếng Anh "Deep Q-Learning"; tên tiếng Việt trước theo VP-RL-11, dàn ý 1.0; không dòng luận điểm, NT-RL-8).

#### `L08-1-02` Tiên quyết: Q-learning bán gradient
- **Dữ liệu:** `data-buoc="tien-quyet"`. Mã dàn ý A02.
- **Mặt trang:**
  - "**Nhắc lại:**"
  - hiển thị: $$w\leftarrow w+\alpha\,\underbrace{\bigl[\tC{Y_t}-\tD{\hat q(S_t,A_t,w)}\bigr]}_{(1)}\,\underbrace{\nabla_w\tD{\hat q(S_t,A_t,w)}}_{(2)},\qquad \tC{Y_t}=\tA{R_{t+1}}+\tB\gamma\max_a\tD{\hat q(S_{t+1},a,w)}$$
  - chú giải: "(1) sai số sai phân thời gian (TD) · (2) hướng tăng"
  - "Bộ ba bất ổn (deadly triad) vẫn đủ khi dùng mạng."
  - "**Ký hiệu:** DQN, mạng Q sâu (Deep Q-Network); $\theta$ thay $w$."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** TD là sai phân thời gian: hiệu giữa mục tiêu một bước và dự đoán. Mục tiêu $Y_t$ phụ thuộc $w$, nhưng Bài 07 coi nó là hằng khi lấy đạo hàm, nên cập nhật gọi là bán gradient. Bộ ba bất ổn gồm xấp xỉ hàm, bootstrap và học khác chính sách; khi cả ba có mặt, tham số có thể phân kỳ, như trên mảnh hai trạng thái của Bài 07, nơi mỗi bước nhân $w$ với $1+\alpha(2\gamma-1)$. Trong bài này, tác tử nhận quan sát $O_t$ của trạng thái $S_t$; mạng Q sâu thay hàm tuyến tính và vẫn giữ đủ ba yếu tố. Bài cũng dùng mạng nhiều tầng với hàm kích hoạt ReLU, $\max(0;z)$, và lan truyền ngược để tính gradient theo mọi tham số. Mặt trang nói thẳng: thay hàm tuyến tính bằng mạng thì cả ba yếu tố vẫn còn, nên việc học vẫn có thể phân kỳ. Bài này viết $O_t$ cho quan sát của trạng thái $S_t$ và $\theta$ cho tham số thay $w$. (≈ 170 âm tiết)
- **Lý do:** NT11 ("Nhắc lại:" theo mục tiên quyết của ghi chú); DQN, TD có tên đầy đủ trước trang mục tiêu (yêu cầu tác giả 2026-12-27); bộ ba bất ổn trên mặt trang để chữ "ổn định" của câu hỏi trung tâm có lý do (góp ý mạch 1, §3.4). **Mục tiêu:** khung, 1, 2. **Liên kết:** ← bìa; → mục tiêu.
- **Quyết định:** sửa (ba trang tiên quyết cũ `L08-01b`, `L08-01b2`, `L08-01c` gộp thành một; mạng nhiều tầng sang ghi chú diễn giả để giữ trần 40).

#### `L08-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`. Mã dàn ý A03.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - `ol`, mỗi mục hiện dần: năm dòng của bảng mục 1.3, đúng chữ.
- **Số đếm:** ≈ 64 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Dòng một: viết mục tiêu, dự đoán và hàm mất mát trên một lô mẫu, rồi tính gradient. Dòng hai: chạy tay Q-learning với mạng trên lượt 1 và đo mục tiêu di động cùng mẫu liền nhau. Dòng ba: chạy tay DQN với bộ nhớ bốn mẫu và mạng mục tiêu đồng bộ mỗi hai bước, và nêu các giả thiết để mẫu cũ cho đúng kỳ vọng của mục tiêu. Dòng bốn: tính hệ số chu kỳ trên mảnh hai trạng thái. Dòng năm: tính một bước SGD, RMSProp, Adam, và tác động của cắt phần thưởng lên giá trị tối ưu của xe đua. (≈ 145 âm tiết)
- **Lý do:** NT11, NT-RL-13 (3–5 dòng), NT34 (bảng ở mục 1.3). **Mục tiêu:** cả năm. **Liên kết:** ← tiên quyết; → nội dung.
- **Quyết định:** sửa `A03` của dàn ý (năm dòng gộp sáu mục tiêu của ghi chú: mục tiêu 3 và 4 của ghi chú thành dòng 3; mục 7, lệch 1).

#### `L08-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`. Mã dàn ý A04.
- **Mặt trang:**
  - `ol`:
    - "Mở đầu"
    - "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến"
    - "DQN: bộ nhớ phát lại và mạng mục tiêu"
    - "Bộ tối ưu thích nghi"
    - "Tiền xử lý quan sát Atari"
    - "Tổng kết"
  - hình: `anchor-chain-deck.svg` (rộng 820 px); alt: "Sơ đồ của bài, sáu khối nối bằng mũi tên. Bài toán: điều khiển từ quan sát lớn, ảnh Atari và xe đua. Cách làm thô: Q-learning trực tuyến với mạng, học từng chuyển. Thuật toán: DQN với bộ nhớ phát lại và mạng mục tiêu, lô rút từ bộ nhớ. Cải tiến: bộ tối ưu thích nghi, bước theo tọa độ. Cải tiến: tiền xử lý ảnh Atari, chồng bốn khung. Tổng kết: kết quả, bài tập. Dưới các mũi tên là giới hạn mở khối sau: hai nguồn bất ổn, một bước học chung, một khung thiếu vận tốc."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Mạch 2 dựng mạng Q, viết hàm mất mát TD và chạy cách làm thô: Q-learning trực tuyến với mạng, học từng chuyển. Cách đó bất ổn vì hai lý do có số đo trên xe đua. Mạch 3 sửa hai lý do bằng bộ nhớ phát lại và mạng mục tiêu, được DQN, rồi xét DQN còn thiếu bảo đảm gì. Mạch 4 đổi bộ tối ưu, mạch 5 xử lý ảnh Atari và phần thưởng. Mỗi mũi tên giữ phần trước và thêm đúng một cơ chế. (≈ 115 âm tiết)
- **Lý do:** NT11, TB2 (sơ đồ neo). **Mục tiêu:** khung. **Liên kết:** ← mục tiêu; → quan sát Atari.
- **Quyết định:** sửa (bảy mạch của bản cũ thành sáu; hình neo mới `anchor-chain-deck.svg`).

#### `L08-1-05` Bảng và đặc trưng chọn tay không đủ cho Atari
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`. Mã dàn ý A06 (Ví dụ 08.1).
- **Mặt trang:**
  - "Một quan sát Atari gồm bốn khung ảnh $84\times84$."
  - hiển thị: $$84\cdot84\cdot4=28\,224,\qquad 2^{28\,224}\approx1{,}86\cdot10^{8\,496}$$
  - "Dù mỗi số chỉ nhận hai giá trị, bảng $\tD Q$ vẫn quá lớn."
  - hình: `representation-three-deck.svg` (rộng 820 px; hình mới, H4); alt: "Ba cột cùng nhận một quan sát. Bảng Q: hàng là quan sát, cột là hành động, ô vừa cập nhật tô đậm, các hàng chưa gặp để trắng. Hàm tuyến tính: quan sát đi qua khối đặc trưng chọn trước có biểu tượng khóa, rồi tới các trọng số học được. Mạng Q: quan sát đi qua khối đặc trưng học được, rồi tới các giá trị hành động; cả hai khối có tham số học."
  - "Đặc trưng chọn tay phụ thuộc từng trò."
- **Số đếm:** ≈ 30 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Máy Atari 2600 trả khung $210\times160$ điểm ảnh, $128$ màu, $60$ khung mỗi giây; DQN thu nhỏ mỗi khung còn $84\times84$ và ghép bốn khung gần nhất. Dòng hiển thị: số các số của một quan sát, và số quan sát khác nhau nếu mỗi số chỉ nhận hai giá trị; phần lớn quan sát vì thế chỉ gặp một lần. Trước DQN, các phương pháp học tăng cường trên Atari học hàm tuyến tính trên đặc trưng thiết kế theo hiểu biết về trò chơi. Hình đặt ba cách biểu diễn cạnh nhau: bảng lưu riêng từng ô, hàm tuyến tính học trọng số trên đặc trưng cố định, mạng Q học cả đặc trưng. Ở hai cột sau, một cập nhật có thể đổi dự đoán ở quan sát chưa gặp. (≈ 175 âm tiết)
- **Lý do:** NT-RL-14 bước 1 (bài toán: quan sát lớn, bảng và đặc trưng tay không dùng được); số liệu Ví dụ 08.1; NT30 (hình ba cột thay câu về tham số dùng chung, góp ý mạch 1, §3.1). **Mục tiêu:** khung. **Liên kết:** ← nội dung; → bài toán.
- **Quyết định:** sửa (trang cũ `L08-03`, hình `table-vs-dqn.svg`; hình mới ba cột H4; kết quả 43/49 trò chuyển về trang đánh giá `L08-3-15` để không nêu đánh giá trước thuật toán; mục 7, lệch 7).

#### `L08-1-06` Bài toán điều khiển từ quan sát lớn
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`. Mã dàn ý A08 (Định nghĩa 08.1).
- **Mặt trang:**
  - "$p$ cố định, chưa biết; $\mathcal A$ hữu hạn."
  - hình: `markov-observation-deck.svg` (rộng 640 px; hình mới, H5); alt: "Ô (O_t, A_t) nối tới cụm ba ô có nhãn phân phối: phần thưởng, quan sát kế, cờ kết thúc. Một đường nét đứt từ ô lịch sử cũ tới cụm ba ô, gạch chéo, ghi không cần lịch sử."
  - hộp: "**Định nghĩa.** Khi hầu hết $O_t$ chỉ gặp một lần, học $\tD{Q_\theta(o,a)}$ từ tương tác để chính sách tham lam có lợi tức kỳ vọng cao."
- **Số đếm:** ≈ 34 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Hàm động lực $p$ không đổi theo thời gian và tác tử không đọc nó; phần thưởng bị chặn và $\gamma$ nhỏ hơn 1. Hình nói rằng biết quan sát và hành động hiện tại thì phân phối của phần thưởng, quan sát kế và cờ kết thúc không phụ thuộc lịch sử cũ hơn; nhờ đó mục tiêu Q-learning viết được theo quan sát kế như ở Bài 06. Bài toán không cấm tiền xử lý ảnh: nó chỉ bỏ giả định có sẵn đặc trưng chọn tay. Phi ví dụ ở trang sau: xe đua thỏa mọi giả thiết trừ quan sát lớn. Atari không thỏa giả thiết Markov với một khung; mạch 5 xét chồng khung, không bảo đảm Markov. (≈ 165 âm tiết)
- **Lý do:** NT-RL-14 bước 1 (bài toán: có gì, cần gì); hình giả thiết Markov thay bảng cụm cụt (góp ý mạch 1, §3.5; NT30); thứ tự Atari → bài toán → xe đua theo góp ý mạch 1, §6. **Mục tiêu:** khung. **Liên kết:** ← Atari; → xe đua.
- **Quyết định:** sửa `A08` của dàn ý (hình và một hộp thay các dòng "Đầu vào:", "Đầu ra:"; câu hỏi của A08 tách sang `L08-1-08`; dời lên trước xe đua, mục 7, lệch 13).

#### `L08-1-07` Xe đua: phi ví dụ đủ nhỏ để tính tay
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A07 (Ví dụ 08.2).
- **Mặt trang:**
  - "Tác tử chỉ thấy mức nóng $o$; $\tB\gamma=\tfrac12$."
  - hai cột (`grid2 fig-left`):
    - hình: `racing-observation-deck.svg` (rộng 600 px); alt: "Xe đua. Ba nút Mát (M), Nóng (N), Quá nhiệt (Q) ghi kết thúc, giá trị 0. Mỗi cạnh ghi hành động chậm hay nhanh, dấu hỏi cho xác suất bị che, và phần thưởng: từ Mát, chậm +1 về Mát, nhanh +2 sang Mát hay Nóng; từ Nóng, chậm +1 sang Mát hay Nóng, nhanh −10 vào Quá nhiệt. Dưới Mát ghi o = 1, dưới Nóng ghi o = 2."
    - bảng (ô lớn nhất mỗi hàng viền đậm):

      | $\tD{q_*}$ đã biết | chậm | nhanh |
      |---|---:|---:|
      | Mát | $\tfrac{11}4$ | $\tfrac72$ |
      | Nóng | $\tfrac52$ | $-10$ |

  - "Lượt 1, với ch: chậm, nh: nhanh:"
  - hiển thị: $$\mathrm M\xrightarrow[\tau_0]{\mathrm{nh},\,+2}\mathrm N\xrightarrow[\tau_1]{\mathrm{ch},\,+1}\mathrm M\xrightarrow[\tau_2]{\mathrm{nh},\,+2}\mathrm N\xrightarrow[\tau_3]{\mathrm{nh},\,-10}\mathrm Q$$
  - "Phi ví dụ của bài toán: thiếu quan sát lớn. Chạy tay dùng $\tD{Q_\theta(o,a)}=o\,\theta_a$."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Đây là xe đua của các bài trước: chậm ở Mát cho một điểm và giữ Mát; nhanh ở Mát cho hai điểm và sang Nóng với xác suất một nửa; nhanh ở Nóng cho âm mười và vào Quá nhiệt. Bảng $q_*$ tính từ $v_*=(\tfrac72;\tfrac52)$ của Bài 03; tác tử không được biết bảng này, ta chỉ dùng nó để đối chiếu. Ô viền đậm là hành động tối ưu: nhanh ở Mát, chậm ở Nóng. Mỗi chuyển $\tau_i$ viết theo thứ tự quan sát, hành động, phần thưởng, quan sát kế, như $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$; bốn tên $\tau_0$ đến $\tau_3$ dùng lại ở mọi bảng chạy tay. Xe đua thỏa mọi giả thiết của bài toán trừ quan sát lớn: chỉ hai quan sát, bảng bốn ô lưu được $q_*$; nó là bản tính tay của bài toán. Lượt 2 gồm $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$. Các bảng chạy tay của mạch 2 và 3 dùng mạng không tầng ẩn $Q_\theta(o,a)=o\,\theta_a$ với $\theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$, $\theta_0=(0;0)$, $\alpha=\tfrac14$: mạng có tầng ẩn minh họa việc học đặc trưng, mạng không tầng ẩn cho phép đối chiếu từng cập nhật với Bài 07. (≈ 190 âm tiết)
- **Lý do:** NT-RL-14 bước 2 (ví dụ chung của bài, TB25); NT23; NT-RL-19 (phi ví dụ của bài toán trên mặt trang, góp ý mạch 1, §7); dải đường đi thay bảng bốn bộ số (góp ý mạch 1, §3.2). **Mục tiêu:** 1, 2 (dữ liệu của mọi bảng chạy tay). **Liên kết:** ← bài toán; → câu hỏi về chính sách đạt được.
- **Quyết định:** thêm (bản cũ không dùng xe đua; dữ liệu theo Ví dụ 08.2; mốc $w=(\tfrac58;-5)$ của Bài 07 chuyển sang `L08-2-10`).

#### `L08-1-09` Ứng dụng: DQN trên Atari
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`. Mã dàn ý A09.
- **Mặt trang:**
  - "Mnih và cộng sự (2015) huấn luyện riêng DQN cho từng trò Atari từ điểm ảnh."
  - hình: `atari-pipeline.svg` (rộng 820 px; sửa nhãn, H3); alt: "Từ trái sang phải: bốn khung thô, tiền xử lý, mạng tích chập, rồi một giá trị cho mỗi hành động hợp lệ; giá trị lớn nhất viền đậm là hành động được chọn."
  - "Cùng kiến trúc và bộ siêu tham số cho 49 trò; bốn khung chưa bảo đảm Markov."
- **Số đếm:** ≈ 33 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Nguồn: Mnih và cộng sự (2015, tr. 529–530): một kiến trúc, một bộ siêu tham số, học riêng từng trò trong 49 trò từ điểm ảnh; tác tử chọn hành động có giá trị lớn nhất. Mạng tích chập là mạng có các tầng quét cùng một bộ trọng số nhỏ trên khắp ảnh. Các ứng dụng khác của cùng ý: TD-Gammon của Tesauro (1992–1995), mạng một tầng ẩn học giá trị thế cờ bằng TD (Sutton và Barto 2018, tr. 436–437); notebook của bài dùng mạng hai tầng ẩn trên CartPole, Lunar Lander, Flappy Bird với quan sát 4, 8 và 12 số. Hình: bốn khung đầu vào là bốn khung đã xử lý $84\times84$, không là bốn khung thô liên tiếp; ô lớn nhất là hành động tham lam, còn chính sách hành vi có khám phá. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 3 (ứng dụng có nguồn, năm ở ghi chú diễn giả theo `order_check.py`); một ứng dụng dùng xuyên bài thay bảng ba hệ thống (góp ý mạch 1, §3.6). **Mục tiêu:** khung. **Liên kết:** ← câu hỏi; → vấn đề trung tâm.
- **Quyết định:** sửa `A09` của dàn ý (hình `atari-pipeline.svg` của bản cũ thay bảng ba hệ thống; TD-Gammon và notebook sang ghi chú diễn giả; kết quả "29 trò từ 75 %" để ở `L08-3-15`).

#### `L08-1-08` Câu hỏi: chính sách nào đạt được với mức nóng
- **Dữ liệu:** `data-buoc="cau-hoi"`. Mã dàn ý A08, tách (câu hỏi của mạch 1).
- **Hình trên deck cuối (ea05aec):** `rays-vs-qstar-deck.svg`.
- **Mặt trang:** (theo deck cuối ea05aec)
  - hiển thị: $$\Delta(o)=\tD{Q_\theta(o,\mathrm{nh})}-\tD{Q_\theta(o,\mathrm{ch})}=o\,(\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}})$$
  - hai cột (`grid2`):
    - chú giải: "$\Delta(o)>0$: chọn nhanh"
    - hộp:
      - "**Câu hỏi:** $\theta_{\mathrm{ch}}\ne\theta_{\mathrm{nh}}$: tham lam đạt chính sách nào?"
    - `ol type="A"`:
      - "cả bốn chính sách tất định"
      - "luôn chậm hoặc luôn nhanh"
      - "chỉ $\pi_*$"
      - "không có"
    - (hiện dần 1) "**Lời giải:** B: hiệu cùng dấu; mức nóng không đủ."
    - (hiện dần 1) hình: `rays-vs-qstar-deck.svg` (rộng 545 px); alt: "Hai tia qua gốc của mạng không tầng ẩn với θ = (5/8; −5) sau lượt 1: hiệu nhanh trừ chậm là −45/8 ở Mát và −45/4 ở Nóng, cùng dấu. Bốn giá trị q*: hiệu là +3/4 ở Mát và −25/2 ở Nóng, trái dấu."
- **Số đếm:** ≈ 39 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Một phút cho mỗi người chọn. Đây là mạng không tầng ẩn của Bài 07 trên đặc trưng mức nóng; $\Delta(s)$ là giá trị nhanh trừ giá trị chậm ở trạng thái $s$. Phương án A đếm tham số: hai tham số, hai trạng thái, tưởng đủ để chọn riêng ở mỗi trạng thái. Nhưng $o(s)$ dương ở cả hai trạng thái, nên $\Delta$ ở Nóng gấp đôi $\Delta$ ở Mát và cùng dấu: hai trạng thái chọn cùng hành động. $\pi_*$ cần $\Delta$ dương ở Mát, âm ở Nóng. Phương án D sai vì $w=(0;1)$ cho luôn nhanh, $w=(1;0)$ cho luôn chậm. Giả thiết hai trọng số khác nhau loại trường hợp hòa: khi hòa, mọi hành động đều cực đại. Bảng bốn ô thì lưu được $q_*$; giới hạn ở đây do đặc trưng, không do kích thước bài toán. (≈ 200 âm tiết)
- **Lý do:** NT33 (dự đoán trên ví dụ của mạch; phương án sai theo hiểu nhầm ở mục 1.9; điều kiện hòa theo góp ý mạch 1, §3.3); nêu giới hạn có số của đặc trưng chọn tay. **Mục tiêu:** khung (giới hạn mở mạch 2). **Liên kết:** ← xe đua; → ứng dụng.
- **Quyết định:** tách từ `A08` của dàn ý (câu hỏi của mạch 1 ghi ở A08 thành trang riêng, câu tự kiểm tra 2 của ghi chú §1.3; mục 7, lệch 4).

#### `L08-1-10` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`. Mã dàn ý A05 (vấn đề trung tâm của dàn ý 1.1).
- **Mặt trang:**
  - hộp:
    - "**Câu hỏi:** Khi quan sát quá lớn để thiết kế đặc trưng, học giá trị hành động bằng mạng nơ-ron thế nào để việc học ổn định?"
- **Số đếm:** ≈ 27 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Bài trả lời theo bốn bước. Mạch 2 học mạng Q bằng bước gradient trên hàm mất mát TD và chỉ ra hai nguồn bất ổn khi học từng chuyển: mục tiêu đi theo dự đoán, và mẫu liền nhau. Mạch 3 thêm bộ nhớ phát lại và mạng mục tiêu, được DQN; cả hai có bằng chứng thực nghiệm nhưng không bảo đảm hội tụ. Mạch 4 đổi bộ tối ưu để bước đều giữa các tọa độ. Mạch 5 chồng khung ảnh cho quan sát gần Markov hơn và cắt phần thưởng về một thang. (≈ 130 âm tiết)
- **Lý do:** NT11 (một hộp "Câu hỏi:"; câu trả lời từng mạch chỉ ở ghi chú diễn giả). **Mục tiêu:** khung. **Liên kết:** ← ứng dụng; → mạch 2 thừa hưởng "cần một hàm tự học đặc trưng".
- **Quyết định:** giữ (vị trí cuối mạch 1 như deck 04–07; mục 7, lệch 3).
Thời lượng mạch 1: 12 phút (bìa đến nội dung 3, Atari và bài toán 3, xe đua 2, câu hỏi 2, ứng dụng 1, vấn đề trung tâm 1).

### Mạch 2. Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến

`#/2`, `data-mach="chinh" data-bai-toan="1"`, `L08-2-00`–`L08-2-15`, 16 trang, 27 phút; ghi chú §2.1–§2.4.

**Dòng dẫn (cho người viết, không lên trang).** Mạng Q thay đặc trưng chọn tay; viết mục tiêu Q-learning thành hàm mất mát có dừng gradient; học từng chuyển như Bài 07 cho đúng số của Bài 07, rồi đo trên xe đua hai lý do việc học đó bất ổn.

**Câu chuyện.** Mức nóng không đạt $\pi_*$, nên chúng ta để mạng tự học đặc trưng: mạng Q nhận quan sát, trả một giá trị cho mỗi hành động, dùng chung tham số. Hai nơ-ron ẩn ReLU đã cho đúng $q_*$ của xe đua; bỏ tầng ẩn thì được đúng hàm tuyến tính của Bài 07. Hàm mất mát TD giữ mục tiêu bằng phép dừng gradient, và với lô một mẫu, bước gradient của nó là cập nhật bán gradient của Bài 07. Cách làm thô học từng chuyển một: trên lượt 1 nó cho $\theta=(\tfrac58;-5)$, đúng mốc của Bài 07. Hai phép đo cho thấy cái giá: sai số của $\tau_0$ giữ $2$ vì mục tiêu đi theo dự đoán, và sáu mẫu liền nhau ở Mát đổi hành động ở Nóng.

**Thứ tự trên deck.** tiêu đề mạch → định nghĩa mạng Q (`tinh-chat` đầu tiên của bài toán 1) → mạng Q trên xe đua (ví dụ có số) → mạng nhận cặp và mạng giá trị trạng thái (ví dụ khác kiến trúc, phi ví dụ) → trường hợp riêng không tầng ẩn → hàm mất mát TD (công thức trung tâm) → gradient của hàm mất mát, Mệnh đề 08.5 với thay số trên $\tau_0$ → bán gradient và gradient đầy đủ trên $\tau_2$ → ý tưởng cách làm thô với một cập nhật tính tay → listing → chạy tay trên lượt 1 → mục tiêu đi theo dự đoán → mẫu liền nhau → hai nguồn bất ổn → câu hỏi → bài tập.

**Cụm khái niệm (NT-RL-19).**

- *Mạng Q* (cốt lõi): nhu cầu `L08-1-08` và câu nối `L08-2-01`; trực quan: hình `q-network-deck.svg` (tầng ẩn thay vector đặc trưng) `L08-2-01`; định nghĩa `L08-2-01`; ví dụ có số `L08-2-02` ($h(1)=(1;0)$, $\mathbf q_\theta(1)=(\tfrac{11}4;\tfrac72)$); ví dụ khác kiến trúc và phi ví dụ `L08-2-03` (mạng nhận cặp cần $\lvert\mathcal A\rvert$ lần tính; $\hat v(o,\theta)$ vi phạm "giá trị cho mọi hành động"); trường hợp riêng `L08-2-04`; liên hệ thực tế: mạng tích chập của DQN, ghi chú diễn giả `L08-2-03`.
- *Hàm mất mát TD với dừng gradient* (cốt lõi): nhu cầu ở câu nối `L08-2-05`; trực quan dòng "Trực quan." `L08-2-05`; định nghĩa `L08-2-05`; ví dụ có số $\tau_0$ `L08-2-06`; phi ví dụ có số: gradient đầy đủ trên $\tau_2$, hướng $(-\tfrac{17}8;\tfrac{17}8)$ hạ cả mục tiêu, `L08-2-07`; liên hệ thực tế: `F.mse_loss` không có $\tfrac12$, `torch.no_grad()`, ghi chú diễn giả `L08-2-05`, `L08-2-07`.

#### `L08-2-00` Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến (điểm vào mạch 2)
- **Dữ liệu:** `section.strand-title`, `id="mach-2"`, `data-buoc="tieu-de-mach"`. Mã dàn ý B00.
- **Mặt trang:**
  - khối `div.strand-title-body`:
    - h2: `span.strand-number` "2." + "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến"
    - `p.strand-keys strand-keys-list`, 5 `span.key`:
      - "mạng Q ước lượng giá trị từng hành động từ quan sát"
      - "hàm tuyến tính và bảng Q là trường hợp riêng không tầng ẩn"
      - "hàm mất mát TD không lấy gradient qua mục tiêu"
      - "học từng chuyển với mạng không tầng ẩn cho lại số của Bài 07"
      - "mẫu liền nhau và mục tiêu di động đã có ở Bài 07"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: đặc trưng mức nóng chỉ cho "luôn chậm" hay "luôn nhanh". Việc của mạch: định nghĩa mạng Q, viết hàm mất mát TD, chạy cách làm thô là Q-learning với mạng học từng chuyển, rồi đo hai lý do nó bất ổn. Đầu ra: hai nguồn bất ổn có số, mỗi nguồn gợi một cơ chế mà mạch 3 thêm vào. (≈ 85 âm tiết)
- **Lý do:** NT-RL-18 (h2 và khóa là kiến thức thu được). **Mục tiêu:** 1, 2. **Liên kết:** ← vấn đề trung tâm; → định nghĩa mạng Q.
- **Quyết định:** sửa `B00` của dàn ý (không bản thu nhỏ; mục 7, lệch 2).

#### `L08-2-01` Mạng Q (Q-network)
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B01 (Định nghĩa 08.2).
- **Mặt trang:**
  - "Mạng học đặc trưng từ mức nóng."
  - hai cột (`grid2 fig-left`):
    - hình: `q-network-deck.svg` (rộng 720 px); alt: "Sơ đồ mạng Q: quan sát o vào các tầng ẩn, ghi đặc trưng học được; tầng ra tuyến tính cho hai giá trị Q theta của o với chậm và với nhanh; ghi một lần tính cho mọi hành động, tham số theta dùng chung."
    - hộp:
      - "**Định nghĩa.** Mạng Q $\tD{Q_\theta(o,a)}$ có ba thuộc tính:"
      - `ul`:
        - "nhận thẳng quan sát $o$;"
        - "cho giá trị $\tD{\mathbf q_\theta(o)}$ của mọi hành động;"
        - "một bộ tham số chung, khả vi hầu khắp nơi."
- **Số đếm:** ≈ 39 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Tầng ẩn đóng vai vector đặc trưng $x(s)$ của Bài 07, nhưng tham số của nó được học cùng tầng ra. Thuộc tính thứ nhất: giá trị chỉ phụ thuộc quan sát, hành động và $\theta$, không qua hàm đặc trưng chọn tay. Thuộc tính thứ hai: một lần tính xuôi cho cả vector, nên phép cực đại trong mục tiêu và hành động tham lam đều đọc trên một vector. Thuộc tính thứ ba: cùng $\theta$ cho mọi quan sát, và khả vi theo $\theta$ hầu khắp nơi, đủ để dùng lan truyền ngược. Dạng thường gặp: $\mathbf q_\theta(o)=W\,h_\phi(o)+c$. (≈ 140 âm tiết)
- **Lý do:** NT-RL-19 (nhu cầu, trực quan bằng hình, định nghĩa); NT-RL-14 bước 4 (tính chất đầu tiên của bài toán 1). **Mục tiêu:** 1. **Liên kết:** ← vấn đề trung tâm (giới hạn của mức nóng); → mạng Q trên xe đua.
- **Quyết định:** sửa (trang cũ `L08-07` chỉ vẽ vector đầu ra; thêm ba thuộc tính theo Định nghĩa 08.2).

#### `L08-2-02` Mạng Q trên xe đua
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý B02 (Ví dụ 08.3).
- **Hình trên deck cuối (ea05aec):** `q-network-racing-deck-base.svg`, `q-network-racing-deck-mat.svg`, `q-network-racing-deck-nong.svg`.
- **Mặt trang:**
  - "Ví dụ. Tầng ẩn (hidden layer) ReLU lấy phần dương: mức nóng thành chỉ thị."
  - hiển thị: $$h(o)=\bigl(\max(0;2-o);\ \max(0;o-1)\bigr),\qquad \tD{Q_\theta(o,a)}=u_a^\top h(o)$$
  - hai cột (`grid2 fig-left`):
    - hình: `q-network-racing-deck.svg` (rộng 720 px); alt: "Mạng hai nơ-ron ẩn ReLU. Quan sát o vào hai nơ-ron max(0; 2 − o) và max(0; o − 1), rồi tầng ra cho Q chậm và Q nhanh; số trên cạnh là trọng số 11/4, 5/2, 7/2, −10. Bảng dưới: Mát, o = 1, tầng ẩn (1; 0), giá trị 11/4 và 7/2, tham lam nhanh; Nóng, o = 2, tầng ẩn (0; 1), giá trị 5/2 và −10, tham lam chậm; ghi bốn số đúng bằng q*."
    - "Tầng ra (output layer) có hai hàng $u_{\mathrm{ch}}$, $u_{\mathrm{nh}}$."
    - "Tám tham số biểu diễn đúng $\tD{q_*}$; tham lam là $\pi_*$."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Nơ-ron thứ nhất bằng 1 ở Mát và 0 ở Nóng, nơ-ron thứ hai ngược lại; trọng số vào tầng ẩn là âm 1 và 1, độ lệch là 2 và âm 1. Tầng ra không độ lệch, hàng của chậm là $(\tfrac{11}4;\tfrac52)$, hàng của nhanh là $(\tfrac72;-10)$. Thế $o=1$ được $h=(1;0)$ và hai giá trị $\tfrac{11}4$, $\tfrac72$; thế $o=2$ được $h=(0;1)$ và $\tfrac52$, âm 10. Đặc trưng mức nóng của Bài 07 không làm được điều này, vì nó bắt hai trạng thái chọn cùng hành động. Đây là mạng được dựng tay để có số tròn; mạng học từ dữ liệu không nhất thiết ra đúng các trọng số này. (≈ 150 âm tiết)
- **Lý do:** NT-RL-19 (ví dụ có số); NT23. **Mục tiêu:** 1 (đọc vector $\mathbf q_\theta$, Bài tập 08.1). **Liên kết:** ← định nghĩa; → các dạng mạng khác.
- **Quyết định:** thêm (bản cũ không có mạng Q tính tay).

#### `L08-2-03` Mạng nhận cặp và mạng giá trị trạng thái
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B02, tách (Ví dụ 08.3, hai đoạn cuối).
- **Mặt trang:**
  - hình: `q-network-forms-deck.svg` (rộng 820 px); alt: "Hai sơ đồ cùng khung. Trái, ghi ví dụ: mạng nhận cặp (o, a), trả một đầu ra Q theta của o, a; một số mỗi lần tính, phép cực đại cần |A| lần tính. Phải, ghi phi ví dụ: mạng giá trị trạng thái nhận o, trả một đầu ra v mũ của o, theta; không so được hành động khi không có mô hình."
  - "Mạng nhận cặp $(o,a)$: phép cực đại cần $\lvert\mathcal A\rvert$ lần tính."
  - "$\hat v(o,\theta)$ không là mạng Q: thiếu giá trị từng hành động."
  - "Mạng tích chập của DQN: mỗi hành động một đầu ra."
- **Số đếm:** ≈ 33 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mạng nhận cặp thỏa cả ba thuộc tính: đầu vào là quan sát và mã của hành động, có giá trị cho mọi hành động, tham số dùng chung. Nó chỉ khác ở chi phí: muốn có cả vector thì tính xuôi một lần cho mỗi hành động. Mạng giá trị trạng thái có một đầu ra, vi phạm thuộc tính thứ hai; không có mô hình $p$ thì không so được chậm với nhanh. DQN dùng mạng tích chập một lần tính: đầu vào là bốn khung ảnh, mỗi hành động hợp lệ một đầu ra (Mnih và cộng sự 2015, Methods); lan truyền ngược chỉ đi qua đầu ra của hành động đã làm (Sutton và Barto 2018, tr. 439). (≈ 150 âm tiết)
- **Lý do:** NT-RL-19 (ví dụ khác kiến trúc, phi ví dụ nêu đối tượng, thuộc tính vi phạm và lý do; liên hệ thực tế). **Mục tiêu:** 1. **Liên kết:** ← mạng Q trên xe đua; → trường hợp riêng.
- **Quyết định:** thêm (hình `q-network-forms-deck.svg` thay đoạn chữ của ghi chú).

#### `L08-2-04` Hàm tuyến tính và bảng Q là trường hợp riêng
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B03 (Hệ quả 08.3).
- **Mặt trang:**
  - "Chạy tay: mạng không tầng ẩn đã đủ hai nguồn bất ổn."
  - hai cột (`grid2 fig-left`):
    - hình: `nested-classes-deck.svg` (rộng 720 px); alt: "Ba khung lồng nhau. Ngoài cùng: mạng Q, có tầng ẩn, ví dụ hai nơ-ron ẩn. Giữa: hàm tuyến tính của Bài 07, không tầng ẩn, trên xe đua o nhân (theta chậm; theta nhanh). Trong cùng: bảng Q, đầu vào chỉ thị, mỗi cặp một tham số. Ghi khung trong là trường hợp riêng."
    - hộp:
      - "**Hệ quả.** Hàm tuyến tính Bài 07: mạng Q không tầng ẩn, đầu vào $x(o)$ cố định; bảng $\tD Q$ dùng chỉ thị $e_o$."
    - hiển thị: $$\tD{Q_\theta(o,a)}=\theta_a^\top x(o)\ \overset{\theta=w}{=}\ w_a^\top x(s),\qquad x(o)=e_o:\ \tD{Q_\theta(o,a)}=\theta_{(o,a)}$$
    - hiển thị: $$\tD{\mathbf q_\theta(o)}=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$$
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mạng không tầng ẩn là $Q_\theta(o,a)=\theta_a^\top x(o)$ với $x$ cố định. Khi quan sát là trạng thái, đây đúng là $\hat q(s,a,w)$ của Bài 07, và gradient theo $\theta$ là đặc trưng cặp: khối của hành động $a$ bằng $x(s)$, các khối khác bằng 0. Thế đặc trưng chỉ thị, mỗi cặp có một tham số riêng, đó là bảng. Mọi lượt chạy tay của bài dùng mạng không tầng ẩn với $x(o)=o$: $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$, bắt đầu từ $\theta=(0;0)$. Hai nguồn bất ổn đã có trong Q-learning bán gradient tuyến tính của Bài 07; mạng sâu không tạo ra chúng (Nhận xét 08.7), nên chạy tay trên mạng không tầng ẩn vẫn đo đúng hai nguồn ấy. (≈ 125 âm tiết)
- **Lý do:** yêu cầu tác giả (nói rõ "trường hợp riêng"); kết quả có dòng "vì" ngay sau. **Mục tiêu:** 1. **Liên kết:** ← các dạng mạng; → hàm mất mát.
- **Quyết định:** thêm (bản cũ không nối mạng Q với Bài 07).

#### `L08-2-05` Hàm mất mát TD với mục tiêu dừng gradient
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B04 (Định nghĩa 08.4).
- **Hình trên deck cuối (ea05aec):** `sg-two-paths-deck.svg`.
- **Mặt trang:**
  - "Lan truyền ngược (backpropagation) cần hàm mất mát trên lô."
  - hiển thị: $$\tC{y_i}=\tA{R_i}+\tB\gamma\,(1-Z_i)\max_{a'}\tD{Q_\theta(O'_i,a')},\qquad \tD{q_i}=\bigl[\tD{\mathbf q_\theta(O_i)}\bigr]_{A_i}$$
  - hiển thị: $$L_B(\theta)=\frac1{2\lvert B\rvert}\sum_{i\in B}\Bigl(\underbrace{\operatorname{sg}(\tC{y_i})}_{(1)}-\underbrace{\tD{q_i}}_{(2)}\Bigr)^2$$
  - chú giải: "(1) mục tiêu · (2) dự đoán"
  - "Lô (minibatch) $B$; dừng gradient (stop-gradient) $\operatorname{sg}$ giữ giá trị, đạo hàm 0."
  - "**Trực quan.** Mục tiêu là hằng khi lấy đạo hàm."
- **Số đếm:** ≈ 39 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mỗi mẫu là quan sát, hành động, phần thưởng, quan sát kế và cờ kết thúc. Mục tiêu là mục tiêu Q-learning, bằng phần thưởng khi lượt kết thúc. Dự đoán lấy thành phần của hành động đã làm trong vector giá trị; phép lấy đó là phép chọn theo hành động. Phép dừng gradient, viết sg, không đổi giá trị nhưng có đạo hàm 0, nên mục tiêu được tính bằng $\theta$ mà không nhận gradient. Với một mẫu, $L_B$ là một nửa bình phương sai số của hồi quy, nhưng nhãn đổi mỗi khi $\theta$ đổi. Mnih và cộng sự (2015) và hàm `F.mse_loss` của PyTorch không có hệ số một nửa, nên bước học ở đó bằng một nửa bước học ở đây. $Z_i=1$: quan sát $O'_i$ kết thúc, phần tương lai bị tắt. Mục tiêu là hằng khi lấy đạo hàm, nhưng đổi sau mỗi cập nhật vì cùng $\theta$ tạo ra nó. (≈ 150 âm tiết)
- **Lý do:** NT31, NT32 (công thức trung tâm mạch 2, hai số hạng có nhãn, "Trực quan."); NT-RL-19 (định nghĩa, nhu cầu ở câu nối). **Mục tiêu:** 1. **Liên kết:** ← trường hợp riêng; → gradient của hàm mất mát.
- **Quyết định:** sửa (trang cũ `L08-08`, `L08-17` tách mục tiêu và hàm mất mát; KN 1: bình phương có $\tfrac12$, mục tiêu dừng gradient).

#### `L08-2-06` Gradient của hàm mất mát TD
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B04, tách (Mệnh đề 08.5).
- **Mặt trang:**
  - "Ví dụ trên $\tau_0$:"
  - hiển thị: $$\theta=(0;0):\quad \tC y=\tA2+\tB{\tfrac12}\cdot0=2,\quad \tD q=0,\quad \delta=2,\quad L_B=\tfrac12\cdot2^2=2$$
  - (hiện dần 1) hộp:
    - "**Mệnh đề.** (a)"
    - hiển thị: $$\begin{aligned}-\nabla_\theta L_B&=\frac1{\lvert B\rvert}\sum_{i\in B}-\nabla_\theta\tfrac12\bigl(\operatorname{sg}(\tC{y_i})-\tD{q_i}\bigr)^2\\&=\frac1{\lvert B\rvert}\sum_{i\in B}-\bigl(\tC{y_i}-\tD{q_i}\bigr)\bigl(0-\nabla_\theta\tD{q_i}\bigr)\\&=\frac1{\lvert B\rvert}\sum_{i\in B}\underbrace{\delta_i}_{(1)}\,\underbrace{\nabla_\theta\tD{q_i}}_{(2)}\end{aligned}$$
    - chú giải: "(1) sai số TD $\delta_i=\tC{y_i}-\tD{q_i}$ · (2) qua đầu ra $A_i$"
    - "(b) Lô một mẫu, mạng không tầng ẩn: bước này là Q-learning bán gradient."
- **Số đếm:** ≈ 31 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Đạo hàm của một nửa bình phương $(\operatorname{sg}(y_i)-q_i)$ là sai số nhân với đạo hàm của hiệu; đạo hàm của $\operatorname{sg}(y_i)$ bằng 0, nên còn âm $\delta_i$ nhân $\nabla_\theta q_i$. Lấy trung bình theo lô được (a): bước gradient là trung bình các hướng bán gradient của từng mẫu. Với một mẫu và mạng không tầng ẩn, $\nabla_\theta q$ là đặc trưng cặp, và mục tiêu là mục tiêu Q-learning của Bài 07; đó là (b). Dòng cuối thay số trên $\tau_0$: Nóng có giá trị 0 ở cả hai hành động, nên mục tiêu là phần thưởng 2. (≈ 135 âm tiết)
- **Lý do:** NT-RL-14 bước 4; kết quả có dòng "vì" ngay sau; dòng thay số của công thức trung tâm (NT31). **Mục tiêu:** 1. **Liên kết:** ← hàm mất mát; → ví dụ dừng gradient.
- **Quyết định:** thêm (bản cũ không có mệnh đề gradient; yêu cầu tác giả: nói rõ "trường hợp riêng").

#### `L08-2-07` Ví dụ: bán gradient và gradient đầy đủ trên $\tau_2$
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B05 (Ví dụ 08.4).
- **Mặt trang:**
  - "Ví dụ. $\theta=(\tfrac58;\tfrac12)$ sau hai chuyển đầu của lượt 1; chuyển $\tau_2$ ở Mát."
  - hiển thị: $$\tD{\mathbf q_\theta(2)}=(\tfrac54;1),\quad \tC y=\tA2+\tB{\tfrac12}\cdot\tfrac54=\tfrac{21}8,\quad \tD q=\tfrac12,\quad \delta=\tfrac{17}8$$
  - hiển thị: $$\nabla_\theta\tD q=(0;1),\quad \tC y=\tA2+\tB{\tfrac12}\cdot2\theta_{\mathrm{ch}}\Rightarrow\nabla_\theta\tC y=(1;0),\quad \delta\,(\nabla_\theta\tD q-\nabla_\theta\tC y)=(-\tfrac{17}8;\tfrac{17}8)$$
  - hai cột (`grid2 fig-left`):
    - hình: `stop-gradient-deck.svg` (rộng 720 px); alt: "Mặt phẳng theta chậm, theta nhanh, điểm theta = (5/8; 1/2); chuyển (Mát, nhanh, 2, Nóng), sai số TD 17/8. Mũi tên bán gradient (0; 17/8), ghi chỉ đổi theta nhanh. Mũi tên gradient đầy đủ (−17/8; 17/8), ghi giảm nhánh chậm; mũi tên nét đứt nằm ngang (−17/8; 0) từ đầu mũi tên bán gradient tới đầu mũi tên gradient đầy đủ, ghi qua mục tiêu. Ghi bước học chưa nhân."
    - "**Nhận xét.** Bỏ dừng gradient: gradient đầy đủ còn đổi $\tD{Q_\theta(2,\mathrm{ch})}$, dù mẫu chỉ ghi nhanh ở Mát."
- **Số đếm:** ≈ 32 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Ở Nóng, chậm có giá trị $\tfrac54$, nhanh có 1, nên phép cực đại lấy chậm và mục tiêu là $\tfrac{21}8$. Bán gradient nhân sai số với gradient của dự đoán, $(0;1)$, được $(0;\tfrac{17}8)$. Gradient đầy đủ coi mục tiêu cũng là hàm của $\theta$: $\nabla_\theta y=\tfrac12\cdot2\cdot(1;0)=(1;0)$, nên hướng giảm là $\tfrac{17}8\bigl((0;1)-(1;0)\bigr)$, hạ $\theta_{\mathrm{ch}}$ để kéo mục tiêu về phía dự đoán. Đó không là hàm mất mát TD của định nghĩa. Trong PyTorch, mục tiêu tính trong `torch.no_grad()`, và dự đoán lấy bằng `gather` theo hành động. Bán gradient chỉ đổi $\theta_{\mathrm{nh}}$, tham số của hành động đã làm. Phi ví dụ: bỏ phép dừng gradient, giữ mọi thứ khác. (≈ 145 âm tiết)
- **Lý do:** NT-RL-19 (phi ví dụ có số của hàm mất mát TD); NT30 (hình hai hướng thay đoạn chữ). **Mục tiêu:** 1. **Liên kết:** ← mệnh đề; → ý tưởng cách làm thô.
- **Quyết định:** thêm (trang cũ `L08-10`, `L08-10b` vẽ đồ thị tính toán `dqn-computation-graph.svg`; nay so hai hướng bằng số theo Ví dụ 08.4).

#### `L08-2-08` Ý tưởng: học từng chuyển với mạng Q
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="q-hoc-truc-tuyen"`. Mã dàn ý B06 (§2.3, đoạn đầu).
- **Hình trên deck cuối (ea05aec):** `online-step-deck.svg`.
- **Mặt trang:**
  - "Tương tự Q-learning bán gradient, nhưng $\tD{Q_\theta}$ là mạng và cập nhật là bước gradient."
  - hiển thị: $$B_t=\{(O_t,A_t,\tA{R_{t+1}},O_{t+1},Z_{t+1})\},\qquad \theta\leftarrow\theta-\alpha\,\nabla_\theta L_{B_t}(\theta)$$
  - "Một cập nhật trên $\tau_0$, từ $\theta=(0;0)$, $\alpha=\tfrac14$:"
  - hiển thị: $$-\nabla_\theta L_B=\delta\,\nabla_\theta\tD q=2\cdot(0;1)=(0;2),\qquad \theta\leftarrow(0;0)+\tfrac14(0;2)=(0;\tfrac12)$$
  - "Mỗi chuyển: hai lần tính xuôi, một lần lan truyền ngược."
- **Số đếm:** ≈ 34 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Cách làm thô giữ nguyên Q-learning bán gradient của Bài 07: mỗi chuyển vừa thu được dùng một lần, ngay khi thu, theo đúng thứ tự thời gian. Chỉ đổi hai chỗ: giá trị do mạng Q tính, và cập nhật là một bước gradient của hàm mất mát trên lô chỉ có chuyển đó. Ở $\tau_0$, $\nabla_\theta q$ là $(0;1)$ vì hành động là nhanh và quan sát ở Mát bằng 1. Hai lần tính xuôi là tại quan sát hiện tại để chọn hành động và tại quan sát kế để lấy mục tiêu. Hai lần tính xuôi: một cho mục tiêu ở $O_{t+1}$, một cho dự đoán ở $O_t$. (≈ 120 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (ý tưởng với câu "tương tự … nhưng …" và một cập nhật tính tay). **Mục tiêu:** 2. **Liên kết:** ← ví dụ dừng gradient; → listing.
- **Quyết định:** thêm (bản cũ không có cách làm thô).

#### `L08-2-09` Thuật toán Q-learning trực tuyến với mạng
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="q-hoc-truc-tuyen"`, `data-vai="cai-tien"`. Mã dàn ý B07 (Thuật toán 08.6).
- **Mặt trang:**
  - listing hai cột (`algo-listing-cols code-left`):
    - listing (`algo-listing`), thân chính:
      ```
      Q-HỌC-TRỰC-TUYẾN(γ, K)   ▷ K: số lượt; θ0, εk, α cho trước
      1  θ ← θ0
      2  với k = 1, …, K:
      2.1    quan sát O0; t ← 0
      2.2    At ← CHỌN-ε-THAM-LAM(qθ(Ot), εk); thực hiện At
               quan sát Rt+1, Ot+1, Zt+1, Ut+1
      2.3    y ← MỤC-TIÊU-CỰC-ĐẠI(Rt+1, qθ(Ot+1), Zt+1, γ)      [đổi]
      2.4    Bt ← {(Ot, At, Rt+1, Ot+1, Zt+1)}
               θ ← BƯỚC-GRADIENT(θ, Bt, y, α)                    [đổi]
      2.5    nếu Zt+1 = 1 hay Ut+1 = 1: sang lượt mới
               ngược lại: t ← t+1, về dòng 2.2
      3  trả θ
      ```
    - listing (`algo-listing`), hàm con:
      ```
      MỤC-TIÊU-CỰC-ĐẠI(r, q′, z, γ)
      1  nếu z = 1: trả r
      2  trả r + γ · maxa q′a

      BƯỚC-GRADIENT(θ, B, y, α)
      1  với mỗi mẫu i của B: δi ← yi − [qθ(Oi)]Ai
      2  trả θ + α/|B| · Σi δi ∇θ Qθ(Oi, Ai)
      ```
  - "$Z$: cờ kết thúc, tắt phần tương lai; $U$: cờ cắt ngắn, chỉ dừng lượt."
  - "Dòng tô khác Bài 07: cực đại trên vector, bước gradient của mạng."
- **Số đếm:** ≈ 28 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Thân chính đi theo lượt; mỗi lần qua dòng 2.2 đến 2.5 là một chuyển. Dòng 2.3 đọc phép cực đại trên vector giá trị tại quan sát kế; cờ $Z$ thay câu hỏi "trạng thái kế có kết thúc không". Dòng 2.4 lập lô một mẫu và gọi bước gradient của Mệnh đề 08.5. Cờ cắt ngắn $U$ bật khi lượt bị dừng vì hết giờ; nó chỉ kết thúc lượt, không làm mục tiêu bằng phần thưởng. Cài đặt của ghi chú: `q_net`, `grad_q`, `td_loss`, `gradient_step_batch`, `max_target`, `epsilon_greedy_action`, `online_q_learning`; với mạng có tầng ẩn, `q_net` và `grad_q` thay bằng mạng của notebook và đạo hàm tự động. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (listing chỉ tô dòng đổi; vòng rút gọn); bước 7 của cách làm thô ở ghi chú diễn giả. **Mục tiêu:** 2. **Liên kết:** ← ý tưởng; → chạy tay.
- **Quyết định:** thêm (bản cũ không có thuật toán trực tuyến; thân chính 12 dòng, hàm con 6 dòng).

#### `L08-2-10` Chạy tay Q-learning trực tuyến trên lượt 1
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="q-hoc-truc-tuyen"`. Mã dàn ý B08 (Ví dụ 08.5).
- **Mặt trang:**
  - "Lượt 1, $\theta_0=(0;0)$, $\alpha=\tfrac14$; mỗi hàng chạy dòng 2.2–2.5 một lần."
  - hiển thị: $$\theta_{A_t}\leftarrow\theta_{A_t}+\alpha\,\delta_t\,o_t,\qquad \delta_t=\tC{y_t}-\tD{q_t}$$
  - bảng `trace calc` (hàng 2–5 hiện dần 1–4; tọa độ vừa cập nhật in đậm):

    | Chuyển | $o$ | $\tC y$ | $\tD q$ | $\delta$ | $\theta$ mới | $\tC y(\tau_0)$ sau |
    |---|---:|---|---:|---:|---|---:|
    | $\tau_0$ | $1$ | $\tA2+\tfrac12\cdot0$ | $0$ | $2$ | $(0;\boldsymbol{\tfrac12})$ | $\tfrac52$ |
    | $\tau_1$ | $2$ | $\tA1+\tfrac12\cdot\tfrac12$ | $0$ | $\tfrac54$ | $(\boldsymbol{\tfrac58};\tfrac12)$ | $\tfrac{21}8$ |
    | $\tau_2$ | $1$ | $\tA2+\tfrac12\cdot\tfrac54$ | $\tfrac12$ | $\tfrac{17}8$ | $(\tfrac58;\boldsymbol{\tfrac{33}{32}})$ | $\tfrac{97}{32}$ |
    | $\tau_3$ | $2$ | $\tA{-10}$ | $\tfrac{33}{16}$ | $-\tfrac{193}{16}$ | $(\tfrac58;\boldsymbol{-5})$ | $\tfrac{21}8$ |

  - (hiện dần 5) "Sau lượt 1, $\theta=(\tfrac58;-5)$, đúng mốc Bài 07; tham lam chọn chậm ở cả hai trạng thái."
- **Số đếm:** ≈ 31 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Hàng hai: ở Nóng chọn chậm, quan sát kế là Mát với giá trị $(0;\tfrac12)$, nên cực đại là một nửa và mục tiêu 5 phần 4; quan sát Nóng bằng 2, nên $\theta_{\mathrm{ch}}$ tăng một phần tư nhân 5 phần 4 nhân 2. Hàng ba: ở Nóng, chậm có $\tfrac54$ lớn hơn nhanh có 1. Hàng bốn: $Z=1$, mục tiêu chỉ là âm 10; ở Nóng bước học nhân bình phương quan sát bằng 1, nên giá trị đặt đúng bằng mục tiêu, $2\cdot(-5)=-10$. Cột $o$ nhắc rằng gradient theo tọa độ vừa cập nhật bằng quan sát: ở Nóng, bước nhân 2, như $\tfrac14\cdot\tfrac54\cdot2=\tfrac58$. Cột cuối là mục tiêu của $\tau_0$ tính lại bằng $\theta$ mới của hàng: $\tfrac52$, $\tfrac{21}8$, $\tfrac{97}{32}$, $\tfrac{21}8$; nó đổi sau mọi bước, kể cả các bước không dùng $\tau_0$. Kết quả trùng Bài 07 vì mỗi bước là một bước Q-learning bán gradient. (≈ 170 âm tiết)
- **Lý do:** NT23 (ví dụ duy nhất của mạch, một hàng mỗi bước, phép tính trong ô); NT-RL-14 bước 6; trường hợp riêng cho lại số của Bài 07; cột $o$, cột dự đoán và mục tiêu của $\tau_0$ sau cập nhật theo góp ý mạch 2, §3.5. **Mục tiêu:** 2. **Liên kết:** ← listing; → mục tiêu đi theo dự đoán (cột cuối).
- **Quyết định:** thêm (bản cũ không có chạy tay trực tuyến).

#### `L08-2-11` Mục tiêu đi theo dự đoán
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="q-hoc-truc-tuyen"`. Mã dàn ý B09 (Ví dụ 08.6).
- **Mặt trang:**
  - "Mục tiêu của $\tau_0$ đổi sau mọi bước chạy tay. Tách riêng: lặp $\tau_0$ từ $\theta=0$."
  - hai cột (`grid2 fig-left`):
    - hình: `moving-target-deck.svg` (rộng 720 px); alt: "Ba cột trên trục giá trị, trước bước 1, 2, 3: dự đoán q bằng 0, 1/2, 1; mục tiêu y bằng 2, 5/2, 3; khoảng cách δ = 2 ở cả ba cột. Ghi cùng tham số theta; chuyển lặp lại (Mát, nhanh, 2, Nóng); bước học 1/4."
    - hiển thị: $$\theta_{\mathrm{ch}}=0\le\theta_{\mathrm{nh}}:\quad \tC y=\tA2+\tB{\tfrac12}\cdot2\theta_{\mathrm{nh}}=2+\theta_{\mathrm{nh}},\quad \tD q=\theta_{\mathrm{nh}},\quad \delta=2$$
    - "Dự đoán tăng bao nhiêu, mục tiêu tăng bấy nhiêu."
    - "Mỗi bước tăng một nửa, không chặn, dù $\tD{q_*}=\tfrac72$."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Khi $\theta_{\mathrm{ch}}=0$ không lớn hơn $\theta_{\mathrm{nh}}$, phép cực đại ở Nóng lấy nhanh, bằng $2\theta_{\mathrm{nh}}$; nhân $\gamma$ một nửa được $\theta_{\mathrm{nh}}$. Hệ số của $\theta_{\mathrm{nh}}$ trong mục tiêu là $\gamma$ nhân mức nóng ở Nóng, bằng 1, đúng bằng hệ số của nó trong dự đoán là mức nóng ở Mát. Vì vậy sai số giữ 2 sau mọi bước, và giảm bước học cũng không đổi điều đó. Nguyên nhân: mục tiêu và dự đoán dùng chung $\theta$. Chuỗi lặp này là dữ liệu dựng để tách hiện tượng; nó không là một lượt của xe đua. (≈ 135 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (đánh giá cách làm thô: giới hạn có số); NT30. **Mục tiêu:** 2. **Liên kết:** ← chạy tay (cột cuối); → mẫu liền nhau.
- **Quyết định:** sửa (trang cũ `L08-07b`, hình `moving-target-step.svg`; hình `moving-target-deck.svg` và số theo Ví dụ 08.6).

#### `L08-2-12` Mẫu liền nhau đổi hành động ở trạng thái khác
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="q-hoc-truc-tuyen"`. Mã dàn ý B10 (Ví dụ 08.7).
- **Mặt trang:**
  - "Sau lượt 1, giả sử sáu chuyển liền là $(\mathrm M,\mathrm{nh},\tA2,\mathrm M)$: 6/6 mẫu ở Mát."
  - hai cột (`grid2 fig-left`):
    - hình: `correlated-drift-deck.svg` (rộng 720 px); alt: "Đường theta nhanh theo số chuyển liền nhau ở Mát, n từ 0 đến 6: −5; −3,17; −1,80; −0,77; −0,001; 0,58; 1,01. Theta chậm giữ 5/8, không đổi. Đường cắt mức 5/8 giữa n = 5 và n = 6; từ đó ở Nóng chọn nhanh. Ghi chuyển (Mát, nhanh, 2, Mát), từ theta = (5/8; −5)."
    - hiển thị: $$\theta_{\mathrm{nh}}\le\tfrac58:\quad \tC y=\tA2+\tB{\tfrac12}\cdot\tfrac58=\tfrac{37}{16},\qquad \theta_{\mathrm{nh}}\leftarrow\theta_{\mathrm{nh}}+\tfrac14\bigl(\tC{\tfrac{37}{16}}-\tD{\theta_{\mathrm{nh}}}\bigr)$$
    - hiển thị: $$\tD{Q_\theta(2,\mathrm{nh})}=2\theta_{\mathrm{nh}}:\quad 1{,}15<\tfrac54\ (n=5),\qquad 2{,}02>\tfrac54\ (n=6)$$
    - "Tham số nhanh chung cho Mát, Nóng: tham lam ở Nóng thành nhanh."
    - "Bảng $\tD Q$ chỉ đổi ô $(\mathrm M,\mathrm{nh})$."
- **Số đếm:** ≈ 33 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Lấy $\theta=(\tfrac58;-5)$ sau lượt 1: ở Nóng, chậm có $\tfrac54$, nhanh có âm 10. Một lượt khác bắt đầu bằng sáu lần chạy nhanh mà xe vẫn Mát; mỗi lần có xác suất một nửa, nên quỹ đạo này có xác suất dương. Mỗi bước chỉ dùng mẫu ở Mát, kéo $\theta_{\mathrm{nh}}$ một phần tư đường về $\tfrac{37}{16}$. Sau sáu bước $\theta_{\mathrm{nh}}$ khoảng 1,01, nên giá trị nhanh ở Nóng là khoảng 2,02, lớn hơn chậm: giá trị âm 10 học từ $\tau_3$ bị xóa dù không mẫu nào ở Nóng được dùng. Với bảng, sáu mẫu chỉ đổi một ô. Mnih và cộng sự (2015, tr. 529) gọi hiện tượng này là tương quan trong chuỗi quan sát; trên xe đua ta chỉ đếm 6/6 mẫu ở Mát, không tính hệ số tương quan. Dạng đóng: $\theta_{\mathrm{nh}}^{(n)}=\tfrac{37}{16}-\tfrac{117}{16}(\tfrac34)^n$. (≈ 190 âm tiết)
- **Lý do:** NT-RL-14 bước 8; "Giả sử" theo ghi chú (quỹ đạo dựng). **Mục tiêu:** 2. **Liên kết:** ← mục tiêu di động; → bảng hai nguồn.
- **Quyết định:** thêm (trang cũ `L08-28`, hình `correlated-minibatch.svg`; hình `correlated-drift-deck.svg` và số theo Ví dụ 08.7).

#### `L08-2-13` Hai nguồn bất ổn của Q-learning trực tuyến
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="q-hoc-truc-tuyen"`. Mã dàn ý B11 (Nhận xét 08.7).
- **Hình trên deck cuối (ea05aec):** `two-sources-deck.svg`.
- **Mặt trang:**
  - bảng:

    | Nguồn | Trên xe đua | Điều cần thêm |
    |---|---|---|
    | mẫu liền nhau tương quan | 6/6 ở Mát; $\theta_{\mathrm{nh}}$ chung đổi Nóng | trộn mẫu cũ |
    | mục tiêu di động | cùng $\theta$ cho mục tiêu, dự đoán | giữ mục tiêu cố định |

- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Hàng một: mục tiêu và dự đoán dùng chung $\theta$, nên bước nào đẩy dự đoán lên cũng đẩy mục tiêu lên; cần giữ mục tiêu cố định một thời gian. Hàng hai: các mẫu gần đây thuộc cùng một vùng quan sát, nên kéo tham số chung về vùng đó; cần trộn mẫu cũ với mẫu mới trong mỗi bước. Hàm tuyến tính của Bài 07 đã có cả hai nguồn; mạng sâu không tạo ra chúng. Mnih và cộng sự (2015, tr. 529) nêu ba nguyên nhân: tương quan trong chuỗi quan sát, phân phối dữ liệu đổi theo chính sách, và tương quan giữa giá trị và mục tiêu. Hai phép đo cho hai điều cần thêm; tham số nhanh dùng chung cho Mát và Nóng nên mẫu ở Mát đổi hành động ở Nóng. Ở mục tiêu di động, sai số của $\tau_0$ giữ 2 ở mọi bước. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 9 (giới hạn có số mở mạch 3); NT30 (bảng thay đoạn). **Mục tiêu:** 2. **Liên kết:** ← mẫu liền nhau; → câu hỏi.
- **Quyết định:** sửa (trang cũ `L08-27` nêu hai nguồn cùng hai cơ chế; bảng theo Nhận xét 08.7, cơ chế để mạch 3).

#### `L08-2-14` Câu hỏi: giảm bước học có bỏ được mục tiêu di động
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`, `data-thuat-toan="q-hoc-truc-tuyen"`. Mã dàn ý B12.
- **Mặt trang:** (theo deck cuối ea05aec)
  - hộp:
    - "**Câu hỏi:** Một cập nhật trên $\tau_0$ từ $\theta=(0;0)$, $\alpha=\tfrac18$; $\delta(\tau_0)$ sau bước?"
  - hiển thị: $$\text{A. }0\qquad\text{B. }\tfrac74\qquad\text{C. }2\qquad\text{D. }\tfrac94$$
  - (hiện dần 1) hiển thị: $$\theta=(0;\tfrac14):\quad \tD{q'}=\tfrac14,\quad \tC{y'}=\tA2+\tB{\tfrac12}\cdot2\cdot\tfrac14=\tfrac94,\quad \delta'=2$$
  - (hiện dần 1) "**Lời giải:** C. Mục tiêu và dự đoán cùng tăng $\tfrac14$, nên giảm $\alpha$ không bỏ được mục tiêu di động. B là $\delta$ nếu giữ $\tC y=2$."
- **Số đếm:** ≈ 40 (đo trên mặt trang chép từ deck cuối, `dem_mat_do_l08.py`; `deck_lint.py` trên deck là chuẩn); trần 40.
- **Ghi chú diễn giả:** Một phút cho mỗi người chọn. Phương án A là cách nghĩ của hồi quy: nhãn cố định, bước đưa dự đoán về nhãn; nhưng bước học một phần tám không đi hết đường, và nhãn cũng đổi. Phương án B giữ mục tiêu bằng 2 như trước bước: đó là số ta có nếu mục tiêu được giữ cố định, và mạch 3 dùng đúng ý này. Phương án D lấy mục tiêu mới làm sai số. Bước tăng dự đoán và mục tiêu cùng một lượng, bằng bước học nhân sai số, nên sai số giữ 2 với mọi bước học: giảm bước học không bỏ được mục tiêu di động. Bước nhỏ hơn vẫn tăng mục tiêu và dự đoán bằng nhau, nên sai số giữ 2. A coi một bước đưa dự đoán tới mục tiêu; B giữ mục tiêu cũ; D lấy mục tiêu mới làm sai số. (≈ 145 âm tiết)
- **Lý do:** NT33 (một câu hỏi sau ý chính cuối; phương án sai theo hiểu nhầm ở mục 1.9; lời giải phân biệt từng phương án). **Mục tiêu:** 2. **Liên kết:** ← hai nguồn; → bài tập.
- **Quyết định:** sửa (câu hỏi của dàn ý B12 hỏi $\delta$ với $\alpha=\tfrac14$, trùng `L08-2-11`; đổi sang $\alpha=\tfrac18$ theo câu tự kiểm tra 3 của ghi chú §2.4; mục 7, lệch 5).

#### `L08-2-15` Bài tập: mục tiêu di động trên chuyển ở Nóng
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="q-hoc-truc-tuyen"`. Mã dàn ý B13 (Bài tập 08.3).
- **Mặt trang:**
  - "Chuyển $\tau_1=(\mathrm N,\mathrm{ch},\tA1,\mathrm M)$ được dùng nhiều lần liền, từ $\theta=(0;0)$, $\alpha=\tfrac14$."
  - `ol type="a"`:
    - "Mục tiêu theo $\theta$ hiện hành: tính $\theta_{\mathrm{ch}}$ sau ba bước và giới hạn của nó."
    - "Mục tiêu theo $\theta^-=(0;0)$ cố định: tính $\theta_{\mathrm{ch}}$ sau một và hai bước."
    - "Với $\tau_0$ lặp lại, $\theta_{\mathrm{nh}}$ tăng $\tfrac12$ mỗi bước, không chặn. Giải thích vì sao ở (a) $\theta_{\mathrm{ch}}$ có giới hạn."
- **Số đếm:** ≈ 60 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Bài này làm ở nhà, lời giải ở ghi chú. Ý (b) dùng một tham số mục tiêu cố định, khái niệm mà mạch 3 định nghĩa; ở đây chỉ cần tính mục tiêu bằng $\theta=(0;0)$ ở mọi bước. Gợi ý cho (c): so hệ số của $\theta_{\mathrm{ch}}$ trong mục tiêu, là $\gamma$ nhân mức nóng ở Mát, với hệ số của nó trong dự đoán, là mức nóng ở Nóng. (≈ 95 âm tiết)
- **Lý do:** NT-RL-14 bước 10 (bài tập của mạch). **Mục tiêu:** 2. **Liên kết:** ← câu hỏi; → mạch 3.
- **Quyết định:** giữ `B13` của dàn ý (Bài tập 08.3; ý (b) nêu $\theta^-$ là tham số cố định, không cần định nghĩa của mạch 3).
Thời lượng mạch 2: 27 phút (tiêu đề 1, mạng Q và hai dạng 6, trường hợp riêng 2, hàm mất mát và gradient 6, ý tưởng và listing 4, chạy tay 3, hai phép đo và bảng 4, câu hỏi và bài tập 1; phần làm câu hỏi tính vào 30 phút bài tập).

### Mạch 3. DQN: bộ nhớ phát lại và mạng mục tiêu

`#/3`, `data-mach="chinh" data-bai-toan="1"`, `L08-3-00`–`L08-3-21`, 22 trang, 42 phút; ghi chú §3.1–§3.4.

**Dòng dẫn (cho người viết, không lên trang).** Mỗi nguồn bất ổn của mạch 2 được sửa bằng một cơ chế: bộ nhớ phát lại trộn mẫu, mạng mục tiêu giữ nhãn. Ghép hai cơ chế vào cách làm thô được DQN; chạy tay DQN trên lượt 1, nối với cách làm thô bằng trường hợp riêng, rồi đánh giá: cài đặt, cấu hình Atari, chi phí, kết quả thực nghiệm, và giới hạn trên mảnh hai trạng thái.

**Câu chuyện.** Mẫu liền nhau kéo tham số về một vùng; bộ nhớ phát lại giữ $N$ chuyển gần nhất và rút đều một lô, nên lô có mẫu ở Quá nhiệt đưa hành động ở Nóng về chậm, còn lô hai chuyển mới nhất thì không. Dưới bốn giả thiết (Markov và $p$ cố định; hành vi chọn $A_i$ từ lịch sử và ngẫu nhiên độc lập; rút đều; $\theta^-$ không phụ thuộc phần tiếp nối), kỳ vọng có điều kiện của mục tiêu trên mẫu cũ không phụ thuộc hành vi; với mẫu ghi trước lần đồng bộ gần nhất, kết luận chỉ gần đúng. Mạng mục tiêu giữ nhãn của từng mẫu trong một chu kỳ $C$ bước tối ưu: sai số của $\tau_0$ giảm $2$, $\tfrac32$, $\tfrac98$ thay vì giữ $2$. DQN ghép hai cơ chế, có hai bộ đếm; trên lượt 1 nó cho $\theta=(\tfrac38;-\tfrac{129}{64})$, và với bộ nhớ một ô, đồng bộ mỗi bước, nó trở về cách làm thô. Thực nghiệm trên Atari cho thấy cả hai cơ chế đều cần, nhưng DQN vẫn đủ bộ ba bất ổn, và trên mảnh hai trạng thái mạng mục tiêu làm chậm nhưng không ngăn phân kỳ.

**Thứ tự trên deck (deck cuối ea05aec).** tiêu đề mạch → bộ nhớ phát lại → lô rút đều và lô mới nhất (ví dụ, phi ví dụ) → mạng mục tiêu → mục tiêu DQN với hai cờ (công thức trung tâm) → mục tiêu cố định trên $\tau_0$ (ví dụ) → ý tưởng DQN → listing thân chính → listing hàm con → chạy tay lượt 1 → trường hợp riêng (Hệ quả 08.13) → cài đặt → cấu hình Atari → chi phí và kết quả → phép thử loại bỏ → mục tiêu trên mẫu cũ (Mệnh đề 08.9) → ý tưởng chứng minh → mảnh hai trạng thái → ý tưởng chứng minh $\kappa_C>1$ (Mệnh đề 08.16) → trạm "đã xử lý / còn mở" → câu hỏi → bài tập. Không trang đánh giá nào chen giữa ý tưởng, listing và chạy tay.

**Cụm khái niệm (NT-RL-19).**

- *Bộ nhớ phát lại* (cốt lõi): nhu cầu `L08-2-12`, `L08-2-13` và câu nối `L08-3-01`; trực quan hình bộ đệm vòng `L08-3-01`; định nghĩa `L08-3-01`; ví dụ có số (lô rút đều, $\theta_{\mathrm{nh}}=-\tfrac{111}{64}$) và phi ví dụ có số (lô hai chuyển mới nhất, $\theta=(\tfrac{177}{256};\tfrac{41}{32})$) `L08-3-02`; trường hợp riêng $N=1$ ở `L08-3-12`; liên hệ thực tế: Atari $N=10^6$, $\lvert B\rvert=32$ (`L08-3-14`), notebook rút có hoàn lại (ghi chú diễn giả `L08-3-10`).
- *Mạng mục tiêu* (cốt lõi): nhu cầu `L08-2-11` và câu nối `L08-3-03`; trực quan hình bậc thang `L08-3-03`; định nghĩa `L08-3-03`; ví dụ có số (bảng $\delta$: $2$, $\tfrac32$, $\tfrac98$) và phi ví dụ (mạng khác kiến trúc) `L08-3-04`; trường hợp riêng $C=1$ `L08-3-04`; liên hệ thực tế: Atari $C=10^4$ (`L08-3-14`), phép thử loại bỏ (`L08-3-16`).
- *Mục tiêu DQN với hai cờ*: định nghĩa và thay số `L08-3-05`; phi ví dụ $1-\max(Z,U)$ ở ghi chú diễn giả `L08-3-13` và Bài tập 08.4(b).

#### `L08-3-00` DQN: bộ nhớ phát lại và mạng mục tiêu (điểm vào mạch 3)
- **Dữ liệu:** `section.strand-title`, `id="mach-3"`, `data-buoc="tieu-de-mach"`. Mã dàn ý C00.
- **Mặt trang:**
  - khối `div.strand-title-body`:
    - h2: `span.strand-number` "3." + "DQN: bộ nhớ phát lại và mạng mục tiêu"
    - `p.strand-keys strand-keys-list`, 5 `span.key`:
      - "rút đều giảm việc học từ các chuyển liền nhau"
      - "mẫu cũ dùng được dưới các giả thiết xác định"
      - "mạng mục tiêu giữ nhãn của từng mẫu trong một chu kỳ"
      - "Q-learning trực tuyến là trường hợp riêng của DQN"
      - "DQN không có bảo đảm hội tụ tổng quát"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: hai nguồn bất ổn đo trên xe đua, mục tiêu di động và mẫu liền nhau. Việc của mạch: thêm hai cơ chế, bộ nhớ phát lại và mạng mục tiêu, ghép thành DQN, chạy tay, rồi đánh giá trên Atari và trên mảnh hai trạng thái. Đầu ra: DQN có bằng chứng thực nghiệm nhưng không có bảo đảm hội tụ, và mỗi bước tối ưu vẫn dùng một bước học chung. (≈ 95 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 3, 4. **Liên kết:** ← bài tập mạch 2; → bộ nhớ phát lại.
- **Quyết định:** sửa `C00` của dàn ý (không bản thu nhỏ; khóa cuối nêu giới hạn).

#### `L08-3-01` Bộ nhớ phát lại (experience replay)
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C01 (Định nghĩa 08.8).
- **Mặt trang:**
  - "Sáu chuyển ở Mát đổi hành động ở Nóng."
  - hai cột (`grid2 fig-left`):
    - hình: `replay-ring-deck.svg` (rộng 720 px); alt: "Bộ đệm vòng dung lượng N = 4 sau lượt 1: bốn ô tau 0 (M, nhanh, 2, N), tau 1 (N, chậm, 1, M), tau 2 (M, nhanh, 2, N), tau 3 (N, nhanh, −10, Q); con trỏ ghi đè chỉ vào ô tau 0, mẫu cũ nhất. Bên dưới, lô hai mẫu rút đều: sáu lô {tau 0, tau 1}, {tau 0, tau 2}, {tau 0, tau 3}, {tau 1, tau 2}, {tau 1, tau 3}, {tau 2, tau 3}, mỗi lô xác suất 1/6."
    - hộp:
      - "**Định nghĩa.** Bộ nhớ phát lại $\mathcal D$ giữ $N$ chuyển gần nhất; lô gồm $\lvert B\rvert$ vị trí khác nhau, chọn đều."
  - "Nửa số lô vẫn liền nhau: không độc lập."
- **Số đếm:** ≈ 39 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Bộ nhớ là một bộ đệm vòng: thêm mẫu cho tới khi đủ $N$, sau đó mỗi mẫu mới ghi đè mẫu cũ nhất. Phép rút chọn đều một tập con cỡ $\lvert B\rvert$, mỗi tập con có xác suất một chia số tổ hợp; nó chỉ dùng vị trí, không dùng nội dung mẫu. Với $N=4$ sau lượt 1 có sáu lô hai mẫu, mỗi lô xác suất một phần sáu; chuyển đầu của lượt 2 ghi đè $\tau_0$. Với $N=6$, chuyển cuối của lượt 2 mới ghi đè $\tau_0$: dung lượng chỉ đổi thời gian một mẫu ở lại. Bộ nhớ không làm các mẫu độc lập cùng phân phối; nó chỉ làm các mẫu trong một lô ít liền nhau hơn. Mở trang bằng kết quả của mạch 2: sáu chuyển ở Mát đã làm xe chọn sai ở Nóng. Trong sáu lô, ba lô gồm hai chuyển liền nhau, $\{\tau_0,\tau_1\}$, $\{\tau_1,\tau_2\}$, $\{\tau_2,\tau_3\}$, nên xác suất lấy hai chuyển kề nhau là $\tfrac36=\tfrac12$: rút đều giảm khả năng học liền các chuyển kề nhau, nhưng dữ liệu vẫn có thể phụ thuộc nhau. `LƯU-MẪU` ghi đè mẫu cũ nhất khi bộ nhớ đầy; `RÚT-LÔ` chọn đều các vị trí khác nhau. Trực tuyến, mọi lô đều liền nhau; ở đây còn một nửa: bộ nhớ không tạo dữ liệu độc lập cùng phân phối. (≈ 160 âm tiết)
- **Lý do:** NT-RL-19 (nhu cầu ở câu nối, trực quan bằng hình, định nghĩa); NT-RL-14 bước 5 (ý tưởng thứ nhất của DQN). **Mục tiêu:** 3. **Liên kết:** ← bài tập mạch 2 (nguồn "mẫu liền nhau"); → hai lô trên cùng bộ nhớ.
- **Quyết định:** sửa (trang cũ `L08-13`, hình `replay-buffer.svg`, không có số; hình `replay-ring-deck.svg` theo Ví dụ 08.8).

#### `L08-3-02` Lô rút đều và lô hai chuyển mới nhất
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C02 (Ví dụ 08.8, hai đoạn cuối).
- **Mặt trang:**
  - "Sau ba chuyển đầu, mạng chọn nhanh ở Nóng."
  - hai cột (`grid2 fig-left`):
    - hình: `replay-batches-deck.svg` (rộng 720 px); alt: "Hai bộ đệm bốn ô cùng θ = (5/8; 33/32), xếp từ cũ nhất tới mới nhất: (N, nhanh, −10, Q), (M, nhanh, 2, N), (N, chậm, 1, M), (M, nhanh, 2, N). Trái, một lô rút đều gồm (M, nhanh, 2, N) và (N, nhanh, −10, Q): θ mới = (5/8; −111/64), ở Nóng về chậm. Phải, lô hai chuyển mới nhất (N, chậm, 1, M) và (M, nhanh, 2, N): θ mới = (177/256; 41/32), ở Nóng vẫn chọn nhanh."
    - hiển thị: $$\begin{aligned}\theta&=(\tfrac58;\tfrac{33}{32})\\ \delta_1&=\tC{\tfrac{97}{32}}-\tD{\tfrac{33}{32}}=2\\ \delta_2&=\tA{-10}-\tD{\tfrac{33}{16}}=-\tfrac{193}{16}\\ \theta_{\mathrm{nh}}&\leftarrow\tfrac{33}{32}+\tfrac14\cdot\tfrac12\bigl(2\cdot\underbrace{1}_{o}-\tfrac{193}{16}\cdot\underbrace{2}_{o}\bigr)=-\tfrac{111}{64}\end{aligned}$$
    - "Ví dụ: lô rút đều có mẫu Quá nhiệt cũ; mạng chọn lại chậm."
    - "Phi ví dụ: hai chuyển mới nhất; mạng vẫn chọn nhanh."
- **Số đếm:** ≈ 34 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Giả sử bộ nhớ chứa, theo thứ tự lưu, một chuyển Nóng–nhanh vào Quá nhiệt có từ trước, rồi $\tau_0$, $\tau_1$, $\tau_2$; mục tiêu tính bằng chính $\theta$. Mẫu Mát–nhanh có mục tiêu 2 cộng một nửa của $\tfrac{33}{16}$, sai số 2. Mẫu kết thúc có mục tiêu âm 10, sai số âm $\tfrac{193}{16}$. Cả hai mẫu đều là hành động nhanh nên chỉ $\theta_{\mathrm{nh}}$ đổi; giá trị nhanh ở Nóng về âm $\tfrac{111}{32}$, nhỏ hơn $\tfrac54$. Lô hai chuyển mới nhất luôn là một đoạn liền nhau, nên nó không là phép rút đều; sai số của Nóng–chậm là $\tfrac{17}{64}$, của Mát–nhanh là 2, và $\theta_{\mathrm{nh}}$ tiếp tục tăng lên $\tfrac{41}{32}$. Ô đầu bộ nhớ là mẫu Quá nhiệt thu ở lượt trước, trước lượt 1; ba ô sau là $\tau_0,\tau_1,\tau_2$. Cả hai nhánh tính mục tiêu bằng chính mạng hiện hành, như Ví dụ 08.8, nên chỉ cách lấy lô thay đổi. Lô hai chuyển mới nhất vẫn có thể là kết quả của một lần rút đều; phi ví dụ là quy tắc luôn lấy chúng. $\theta=(\tfrac58;\tfrac{33}{32})$ là tham số sau ba chuyển đầu của cách làm thô trên lượt 1 (bảng chạy tay mạch 2). (≈ 160 âm tiết)
- **Lý do:** NT-RL-19 (ví dụ và phi ví dụ có số, phi ví dụ nêu thuộc tính vi phạm: rút đều); NT30. **Mục tiêu:** 3. **Liên kết:** ← định nghĩa; → mẫu cũ có dùng được không.
- **Quyết định:** thêm (trang cũ `L08-28` chỉ có lô liền nhau; ví dụ và phi ví dụ có số theo Ví dụ 08.8).

#### `L08-3-03` Mạng mục tiêu (target network)
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C04 (Định nghĩa 08.10).
- **Mặt trang:**
  - "Trộn mẫu, mục tiêu vẫn đổi theo mạng."
  - hộp:
    - "**Định nghĩa.** Mạng mục tiêu $Q_{\tC{\theta^-}}$ cùng kiến trúc $\tD{Q_\theta}$:"
    - `ul`:
      - "khởi tạo $\tC{\theta^-}\leftarrow\theta$;"
      - "giữ yên khi mạng chính học;"
      - "đồng bộ $\tC{\theta^-}\leftarrow\theta$ mỗi $C$ bước tối ưu."
  - hình: `target-network-timeline.svg` (rộng 820 px); alt: "Hai đường theo bộ đếm bước tối ưu k opt, với các mốc 0, C, 2C, 3C. Mạng trực tuyến theta đổi ở mọi bước. Mạng mục tiêu theta trừ là đường bậc thang, giữ cố định C bước rồi nhảy lên bằng theta ở mỗi mốc đồng bộ."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mạng mục tiêu tính phần bootstrap của mục tiêu. $k_{\mathrm{opt}}$ đếm số bước tối ưu đã làm; sau mỗi bước làm $k_{\mathrm{opt}}$ chia hết cho $C$, tham số mục tiêu được gán bằng tham số trực tuyến. Giữa hai mốc, mạng trực tuyến giải một bài toán hồi quy với nhãn cố định; tại mỗi mốc, nhãn của mọi mẫu đổi cùng lúc. Đường bậc thang trong hình là mục tiêu của DQN. (≈ 105 âm tiết)
- **Lý do:** NT-RL-19 (nhu cầu ở câu nối, trực quan bằng hình, định nghĩa); NT-RL-14 bước 5 (ý tưởng thứ hai của DQN). **Mục tiêu:** 3. **Liên kết:** ← hai lô (trộn mẫu vẫn để mục tiêu đổi); → ví dụ mục tiêu cố định.
- **Quyết định:** sửa (trang cũ `L08-07c` giữ hình bậc thang, thêm ba quy tắc của Định nghĩa 08.10).

#### `L08-3-05` Mục tiêu DQN với cờ kết thúc và cờ cắt ngắn
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý mới (Định nghĩa 08.11).
- **Mặt trang:**
  - "Mẫu có thêm cờ kết thúc $Z$ và cờ cắt ngắn $U$."
  - hiển thị: $$\tC{y_i}=\underbrace{\tA{R_i}}_{(1)}+\tB\gamma\,\underbrace{(1-Z_i)}_{(2)}\,\underbrace{\max_{a'}Q_{\tC{\theta^-}}(O'_i,a')}_{(3)}$$
  - chú giải: "(1) thưởng · (2) mặt nạ kết thúc · (3) cực đại kế theo $\tC{\theta^-}$"
  - hiển thị: $$\tau_0,\ \tC{\theta^-}=0:\ \tC y=\tA2+\tB{\tfrac12}\cdot1\cdot0=2;\qquad \tau_3,\ Z=1:\ \tC y=\tA{-10}$$
  - "**Trực quan.** Cờ kết thúc tắt phần tương lai, cờ cắt ngắn thì không."
- **Số đếm:** ≈ 39 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** $Z$ bằng 1 khi quan sát kế là của trạng thái kết thúc của MDP; $U$ bằng 1 khi lượt dừng vì giới hạn số bước mà quan sát kế chưa kết thúc. Lượt mới bắt đầu khi một trong hai cờ bật. Mặt nạ $1-Z$ đặt giá trị phần tiếp nối bằng 0 chỉ khi lượt thật sự kết thúc; khi lượt bị cắt ngắn, mục tiêu vẫn bootstrap tại quan sát kế. Với $\theta^-=\theta$, đây là mục tiêu của hàm mất mát TD. Trên xe đua chỉ $\tau_3$ có $Z=1$, nên mục tiêu của nó là âm 10 với mọi $\theta^-$. (≈ 135 âm tiết)
- **Lý do:** NT31, NT32 (công thức trung tâm mạch 3, ba số hạng có nhãn, thay số, "Trực quan."). **Mục tiêu:** 3. **Liên kết:** ← mục tiêu cố định; → mẫu cũ (cần $\theta^-$ và lần đồng bộ đã định nghĩa).
- **Quyết định:** thêm (trang cũ `L08-12`, `L08-12b` tách hai cờ khỏi công thức; nay công thức có nhãn và thay số, theo Định nghĩa 08.11).

#### `L08-3-04` Ví dụ: mục tiêu cố định trên $\tau_0$
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C04, tách (Ví dụ 08.9).
- **Hình trên deck cuối (ea05aec):** `fixed-vs-moving-deck-base.svg`, `fixed-vs-moving-deck-l1.svg`, `fixed-vs-moving-deck-l2.svg`, `fixed-vs-moving-deck-l3.svg`.
- **Mặt trang:**
  - "Ví dụ. Dùng $\tau_0$ ba lần liền, $\tC{\theta^-}=(0;0)$ giữ yên."
  - hai cột (`grid2 fig-left`):
    - hình: `fixed-vs-moving-deck.svg` (rộng 720 px; hình mới, H7); alt: "Hai ô đồ thị cùng trục: lần cập nhật trên tau 0 và giá trị. Ô trái, học trực tuyến: dự đoán 0, 1/2, 1; mục tiêu 2, 5/2, 3; đoạn sai số bằng 2 ở cả ba lần. Ô phải, mạng mục tiêu: dự đoán 0, 1/2, 7/8; mục tiêu nằm ngang ở 2; đoạn sai số 2, 3/2, 9/8. Dự đoán nét liền, mục tiêu nét đứt."
    - hiển thị: $$\tC 2-\theta_{\mathrm{nh}}'=\bigl(1-\tfrac14\bigr)\bigl(\tC 2-\theta_{\mathrm{nh}}\bigr)$$
    - "Sai số giữ 2 khi học trực tuyến, giảm khi giữ nhãn."
  - "$C=1$: không có mạng mục tiêu. Mạng nhỏ hơn tính mục tiêu không là mạng mục tiêu."
- **Số đếm:** ≈ 39 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mục tiêu là 2 cộng một nửa giá trị cực đại ở Nóng theo $\theta^-=0$, tức 2, ở mọi bước. Mỗi bước kéo $\theta_{\mathrm{nh}}$ một phần tư đường về 2, nên khoảng cách tới 2 nhân ba phần tư. Ở trang mục tiêu đi theo dự đoán, sai số giữ 2; ở đây nó giảm còn $\tfrac32$ rồi $\tfrac98$. Với $C=1$, $\theta^-$ bằng $\theta$ trước mỗi bước, các số trùng trang đó. Một mạng nhỏ hơn dùng để tính mục tiêu không là mạng mục tiêu, vì phép gán $\theta^-\leftarrow\theta$ không xác định khi hai mạng khác kiến trúc. Phi ví dụ: một bản sao cùng kiến trúc nhưng được gán lại $\theta$ sau mỗi bước giữa chu kỳ không giữ nhãn yên; đó là cách làm thô. Một mạng khác kiến trúc, khác số tham số, không gán trực tiếp được $\theta^-\leftarrow\theta$. (≈ 140 âm tiết)
- **Lý do:** NT-RL-19 (ví dụ có số, trường hợp riêng, phi ví dụ). **Mục tiêu:** 3. **Liên kết:** ← định nghĩa; → mục tiêu DQN.
- **Quyết định:** sửa (trang cũ `L08-29`, hình `target-sync-step.svg`; bảng số theo Ví dụ 08.9).

#### `L08-3-08` Ý tưởng DQN: hai vòng, hai bộ đếm
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C05 (§3.3, Ví dụ 08.10).
- **Mặt trang:**
  - "Tương tự Q-learning trực tuyến, nhưng lô rút từ $\mathcal D$ và mục tiêu theo $\tC{\theta^-}$."
  - hình: `dqn-training-loop.svg` (rộng 820 px); alt: "Hai vòng của DQN. Vòng thu thập, tăng t: môi trường trả quan sát O′ cho mạng trực tuyến theta, mạng chọn hành động A ε-tham lam; mẫu (O, A, R, O′, Z, U) được lưu vào bộ nhớ phát lại D. Vòng tối ưu, tăng k opt: rút đều |B| mẫu thành lô B, mạng mục tiêu theta trừ cho mục tiêu y_i, bước gradient theo L_B cập nhật theta; mũi tên theta trừ ← theta ghi mỗi C bước tối ưu."
  - hiển thị: $$\{\tau_0,\tau_1\},\ \theta=\tC{\theta^-}=0:\quad \tC y=(2;1),\quad \delta=(2;1),\quad \theta\leftarrow\tfrac14\cdot\tfrac12\bigl[2\underbrace{(0;1)}_{\mathrm M,\,\mathrm{nh}}+1\underbrace{(2;0)}_{\mathrm N,\,\mathrm{ch}}\bigr]=(\tfrac14;\tfrac14)$$
  - "$t$ đếm bước môi trường, $k_{\mathrm{opt}}$ đếm bước tối ưu."
- **Số đếm:** ≈ 25 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** DQN giữ mục tiêu Q-learning và mạng Q, và thêm hai chỗ đổi: lô của mỗi bước tối ưu rút từ bộ nhớ thay cho chuyển vừa thu, và mục tiêu dùng mạng mục tiêu thay cho mạng trực tuyến. Vòng thu thập chạy mỗi bước môi trường và thêm một mẫu; vòng tối ưu chạy khi bộ nhớ đủ mẫu, đổi $\theta$ và có thể đồng bộ $\theta^-$. Dòng tính tay: gradient của dự đoán là $(0;1)$ cho $\tau_0$, nhanh ở Mát, và $(2;0)$ cho $\tau_1$, chậm ở Nóng; một phần hai là trung bình theo lô. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (câu "tương tự … nhưng …", một cập nhật tính tay); NT30. **Mục tiêu:** 3. **Liên kết:** ← ý tưởng chứng minh; → listing.
- **Quyết định:** sửa (trang cũ `L08-11` có hình vòng huấn luyện, không có bước tính tay; thêm dòng tính tay theo Ví dụ 08.10).

#### `L08-3-09` Thuật toán DQN
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`, `data-vai="chinh"`. Mã dàn ý C06 (Thuật toán 08.12, thân chính).
- **Mặt trang:**
  - listing hai cột (`algo-listing-cols code-left`):
    - listing (`algo-listing`):
      ```
      DQN(T)   ▷ γ, εt, α, N, |B|, Nstart, F, C cho trước
      1  θ ← θ0; θ⁻ ← θ; D ← ∅; kopt ← 0; quan sát O     [đổi]
      2  với t = 1, …, T:
      2.1    A ← CHỌN-ε-THAM-LAM(qθ(O), εt); thực hiện A
               quan sát R, O′, Z, U
      2.2    LƯU-MẪU(D, (O, A, R, O′, Z, U), N)                [đổi]
      2.3    nếu Z = 1 hay U = 1: O ← quan sát đầu lượt mới
               ngược lại: O ← O′
      2.4    nếu |D| ≥ Nstart và t mod F = 0:                 [đổi]
      2.4.1      B ← RÚT-LÔ(D, |B|)                             [đổi]
      2.4.2      yi ← MỤC-TIÊU-DQN(Ri, O′i, Zi, θ⁻, γ), i ∈ B   [đổi]
      2.4.3      θ ← BƯỚC-GRADIENT(θ, B, y, α); kopt ← kopt + 1   [đổi]
      2.4.4      ĐỒNG-BỘ(θ⁻, θ, kopt, C)                        [đổi]
      3  trả θ
      ```
    - bảng:

      | Ký hiệu | Nghĩa |
      |---|---|
      | $T$ | số bước môi trường |
      | $N_{\mathrm{start}}$ | số mẫu trước bước tối ưu đầu, để lô đầu không toàn mẫu đầu |
      | $F$ | số bước môi trường mỗi bước tối ưu |

  - "Dòng tô là dòng đổi; $\lvert B\rvert\le N_{\mathrm{start}}\le N$."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Dòng 2.1 đến 2.3 là vòng thu thập: chọn hành động ε-tham lam theo mạng trực tuyến, lưu mẫu sáu thành phần, và đặt lại môi trường khi một trong hai cờ bật. Mẫu lưu quan sát kế trước khi đặt lại, vì quan sát đầu của lượt mới không là quan sát kế của chuyển cuối. Dòng 2.4 là vòng tối ưu, chỉ chạy khi bộ nhớ có ít nhất $N_{\mathrm{start}}$ mẫu và $t$ chia hết cho $F$. $N_{\mathrm{start}}$ không nhỏ hơn cỡ lô; trên Atari, các mẫu đầu thu bằng chính sách đều ngẫu nhiên. Lịch khám phá giảm theo $t$. (≈ 135 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (thuật toán chính, listing tách thân chính và hàm con, dòng đổi tô). **Mục tiêu:** 3. **Liên kết:** ← ý tưởng; → hàm con.
- **Quyết định:** sửa (trang cũ `L08-18a`, `L08-18`, `L08-19` chia listing theo pha; nay thân chính 13 dòng, hàm con ở trang sau).

#### `L08-3-10` Thuật toán DQN: các hàm con
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`, `data-vai="chinh"`. Mã dàn ý C07 (Định nghĩa 08.8, Thuật toán 08.12, hàm con).
- **Mặt trang:**
  - listing hai cột (`algo-listing-cols code-left`):
    - listing (`algo-listing`):
      ```
      LƯU-MẪU(D, τ, N)
      1  nếu |D| = N: xóa mẫu cũ nhất của D
      2  thêm τ vào D

      RÚT-LÔ(D, |B|)
      1  chọn đều |B| vị trí khác nhau của D
      2  trả các mẫu ở các vị trí đó
      ```
    - listing (`algo-listing`):
      ```
      MỤC-TIÊU-DQN(r, o′, z, θ⁻, γ)
      1  trả MỤC-TIÊU-CỰC-ĐẠI(r, qθ⁻(o′), z, γ)

      ĐỒNG-BỘ(θ⁻, θ, kopt, C)
      1  nếu kopt mod C = 0: θ⁻ ← θ
      ```
  - "`BƯỚC-GRADIENT`, `MỤC-TIÊU-CỰC-ĐẠI` giữ như Q-HỌC-TRỰC-TUYẾN."
  - "Mỗi bước tối ưu: cập nhật $\theta$, tăng $k_{\mathrm{opt}}$, rồi kiểm đồng bộ."
- **Số đếm:** ≈ 18 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Lưu mẫu là phép ghi của bộ đệm vòng. Rút lô chọn đều các vị trí, không hoàn lại; lớp `Replay` của notebook rút có hoàn lại, khác biệt nhỏ khi bộ nhớ lớn. Mục tiêu DQN gọi lại hàm mục tiêu cực đại của cách làm thô, nhưng đọc vector giá trị trên mạng mục tiêu. Đồng bộ dùng bộ đếm bước tối ưu, không dùng bộ đếm bước môi trường. Thứ tự trong một bước tối ưu quyết định lần đồng bộ đầu: với $C=2$, lần đồng bộ đầu xảy ra ngay sau bước tối ưu thứ hai. (≈ 125 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (hàm con tách riêng, mỗi thủ tục ≤ 3 dòng); bài học Bài 05–07 (listing tách thân chính và hàm con). **Mục tiêu:** 3. **Liên kết:** ← thân chính; → chạy tay.
- **Quyết định:** thêm (bản cũ gộp hàm con vào thân chính).

#### `L08-3-11` Chạy tay DQN trên lượt 1
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C08 (Ví dụ 08.11).
- **Mặt trang:**
  - hiển thị: $$N=4,\quad \lvert B\rvert=2,\quad N_{\mathrm{start}}=2,\quad F=1,\quad C=2,\quad \theta_0=(0;0)$$
  - bảng `trace calc` (hàng 2–5 hiện dần 1–4):

    | $t$ | $\tC{\theta^-}$ trước | Lô | $\tC y$ | $\tD q$ | $\delta$ | $\theta$ sau | $k_{\mathrm{opt}}$ |
    |---:|---|---|---|---|---|---|---|
    | $1$ | — | chưa tối ưu | | | | $(0;0)$ | $0$ |
    | $2$ | $(0;0)$ | $\{\tau_0,\tau_1\}$ | $(2;1)$ | $(0;0)$ | $(2;1)$ | $(\tfrac14;\tfrac14)$ | $1$ |
    | $3$ | $(0;0)$ | $\{\tau_1,\tau_2\}$ | $(1;2)$ | $(\tfrac12;\tfrac14)$ | $(\tfrac12;\tfrac74)$ | $(\tfrac38;\tfrac{15}{32})$ | $2$, đồng bộ |
    | $4$ | $(\tfrac38;\tfrac{15}{32})$ | $\{\tau_0,\tau_3\}$ | $(\boldsymbol{\tfrac{79}{32}};-10)$ | $(\tfrac{15}{32};\tfrac{15}{16})$ | $(2;-\tfrac{175}{16})$ | $(\tfrac38;\boldsymbol{-\tfrac{129}{64}})$ | $3$ |

  - (hiện dần 5) hiển thị: $$t=4:\quad \tC{y(\tau_0)}=\tA2+\tB{\tfrac12}\max(\tfrac34;\tfrac{15}{16})=\tfrac{79}{32}$$
  - (hiện dần 5) "Mẫu Quá nhiệt chỉ chiếm nửa lô, nên $\theta_{\mathrm{nh}}$ dừng ở $-\tfrac{129}{64}$, không về $-5$. DQN và cách làm thô vẫn chọn chậm ở hai trạng thái."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mỗi hàng chạy dòng 2.1 đến 2.4 một lần; ở bước $t$, lưu mẫu thêm $\tau_{t-1}$. Hàng một: bộ nhớ mới có một mẫu, chưa tối ưu. Hàng hai là bước tính tay của trang ý tưởng. Hàng ba: mục tiêu vẫn dùng $\theta^-=0$, nên là $(1;2)$; sau bước, $k_{\mathrm{opt}}=2$ chia hết cho $C$, nên $\theta^-$ được gán bằng $(\tfrac38;\tfrac{15}{32})$. Hàng bốn: theo $\theta^-$ mới, giá trị ở Nóng là $(\tfrac34;\tfrac{15}{16})$, nên mục tiêu của $\tau_0$ là 2 cộng một nửa của $\tfrac{15}{16}$; bước theo $\theta_{\mathrm{nh}}$ là một phần tám nhân $(2-\tfrac{175}8)$, bằng âm $\tfrac{159}{64}$. Cả hai thuật toán đều cho tham lam chọn chậm ở cả hai trạng thái. Cột thứ hai là tham số mục tiêu trước bước: $(0;0)$ ở $t=2$ và $t=3$, rồi bản sao $(\tfrac38;\tfrac{15}{32})$ sau đồng bộ ở $t=3$. Ô $\tfrac{79}{32}$ cho thấy mục tiêu của cùng $\tau_0$ chỉ cố định giữa hai lần đồng bộ. Trong DQN, mẫu Quá nhiệt chỉ chiếm nửa lô, nên $\theta_{\mathrm{nh}}$ giảm ít hơn cách làm thô. (≈ 175 âm tiết)
- **Lý do:** NT23 (ví dụ duy nhất của mạch, một hàng mỗi bước); NT-RL-14 bước 6. **Mục tiêu:** 3. **Liên kết:** ← hàm con; → trường hợp riêng.
- **Quyết định:** sửa (thay trang cũ `L08-19b`, truy dấu hai bộ đếm; số theo Ví dụ 08.11).

#### `L08-3-12` Trường hợp riêng: bộ nhớ một ô, đồng bộ mỗi bước
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C09 (Hệ quả 08.13).
- **Mặt trang:**
  - "Vì $N=1$, lô là chuyển vừa thu; vì $C=1$, mạng mục tiêu bằng mạng chính trước mỗi bước."
  - hộp:
    - "**Hệ quả.** Với cùng mạng, $\theta_0$, $\varepsilon$ và nguồn ngẫu nhiên, Q-learning trực tuyến là trường hợp riêng của DQN khi"
    - hiển thị: $$N=\lvert B\rvert=N_{\mathrm{start}}=F=C=1;\qquad \tau_0,\dots,\tau_3:\ \theta=(\tfrac58;-5)$$
- **Số đếm:** ≈ 39 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Với bộ nhớ một ô, sau khi lưu, bộ nhớ chỉ chứa chuyển vừa thu; $N_{\mathrm{start}}=1$ và $F=1$ làm mỗi bước môi trường có đúng một bước tối ưu. Với $C=1$, sau mỗi bước tối ưu $\theta^-$ được gán bằng $\theta$, nên mục tiêu DQN đúng là mục tiêu của cách làm thô. Quy nạp theo $t$: cùng $\theta$ cho cùng hành động, cùng mục tiêu và cùng bước. Trên xe đua, cấu hình này cho $(\tfrac58;-5)$ sau lượt 1 và $(\tfrac{51}{64};-5)$ sau lượt 2, trùng mốc của Bài 07, nên ba thuật toán nằm trên một chuỗi trường hợp riêng: Q-learning bán gradient của Bài 07, Q-learning trực tuyến với mạng, DQN. Lý do: lô là chuyển vừa thu, và $\theta^-=\theta$ trước mỗi bước. (≈ 140 âm tiết)
- **Lý do:** yêu cầu tác giả (trường hợp riêng nói rõ); kết quả có dòng "vì" ngay sau; nối thuật toán chính với cách làm thô. **Mục tiêu:** 3. **Liên kết:** ← chạy tay; → cài đặt.
- **Quyết định:** thêm (bản cũ không có hệ quả này).

#### `L08-3-13` Cài đặt DQN
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C10 (Nhận xét 08.14).
- **Mặt trang:**
  - bảng:

    | Việc | Nếu sai |
    |---|---|
    | nhân $1-Z$ (`terminated`) | $1-\max(Z,U)$ tắt cả lượt hết giờ |
    | lưu $O'$ trước khi đặt lại | nhãn theo đầu lượt mới |
    | `gather` theo $A$ | gradient vào mọi hành động |
    | mục tiêu trong `torch.no_grad()` | gradient qua mục tiêu |

- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Gymnasium trả hai cờ `terminated` và `truncated`, tức $Z$ và $U$; dùng $1-\max(Z,U)$ trong mục tiêu là đặt giá trị 0 cho một quan sát chưa kết thúc. Dự đoán lấy bằng `gather` theo hành động; mục tiêu tính trong `torch.no_grad()` bằng mạng mục tiêu. Lịch khám phá và điều kiện chia hết cho $F$ dùng $t$; đồng bộ dùng $k_{\mathrm{opt}}$, nên $C$ bước tối ưu ứng với $C$ nhân $F$ bước môi trường. Chính sách được đánh giá trên các lượt riêng, không cập nhật, với $\varepsilon=0{,}05$, trên nhiều hạt giống. Hàm `dqn_loss` của notebook không có một nửa, và `Replay` rút có hoàn lại. Các hàm của ghi chú: `Replay` với `add` và `sample`, `dqn_target`, `train_dqn`. Hàng một: dùng $1-\max(Z,U)$ là đặt giá trị 0 cho một quan sát chưa kết thúc (lượt hết giờ). Mọi ý theo Nhận xét 08.14. (≈ 165 âm tiết)
- **Lý do:** NT-RL-14 bước 7 (cài đặt: tên hàm của ghi chú, không khối mã); Nhận xét 08.14. **Mục tiêu:** 3. **Liên kết:** ← trường hợp riêng; → cấu hình Atari.
- **Quyết định:** sửa (trang cũ `X02`, `X02b` là bài tập lỗi cài đặt mục tiêu, `L08-20` là cỡ tensor; nay bảng việc–tên hàm theo Nhận xét 08.14, cỡ tensor sang `L08-5-03`).

#### `L08-3-14` Cấu hình DQN trên Atari (Mnih và cộng sự, 2015)
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C11 (Ví dụ 08.12).
- **Mặt trang:**
  - "Mnih và cộng sự (2015); một bước môi trường gồm 4 khung thô."
  - hai cột (`grid2`):
    - bảng:

      | Ký hiệu | Giá trị |
      |---|---|
      | $\tB\gamma$ | $0{,}99$ |
      | $T$ | $5\cdot10^7$ |
      | $N$ | $10^6$ |
      | $\lvert B\rvert$ | $32$ |
      | $N_{\mathrm{start}}$ | $5\cdot10^4$ |
      | $F$ | $4$ |
      | $C$ | $10^4$ |
      | $\varepsilon_t$ | $1\to0{,}1$ trong $10^6$ bước |

    - `ul`:
      - "Khoảng $T/F=1{,}25\cdot10^7$ bước tối ưu."
      - "Khoảng $1\,250$ lần đồng bộ."
      - "Bộ nhớ đầy: mỗi mẫu được rút trung bình $\lvert B\rvert/F=8$ lần."
- **Số đếm:** ≈ 40 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Nguồn: Mnih và cộng sự (2015), Methods và Extended Data Table 1. Bài báo ghi $T$, $N$, $N_{\mathrm{start}}$ và lịch khám phá theo "khung", nghĩa là khung tác tử thấy; mỗi khung là một bước môi trường gồm bốn khung thô, vì mỗi hành động được lặp bốn khung. Kiểm tra: $5\cdot10^7$ nhân 4 khung thô ở 60 khung mỗi giây là khoảng 38,6 ngày chơi, khớp con số khoảng 38 ngày của bài báo. Giữa hai lần đồng bộ có $C$ nhân $F$ bằng $4\cdot10^4$ bước môi trường. Mỗi bước môi trường thêm một mẫu và rút trung bình 8 mẫu, nên khi bộ nhớ đầy, một mẫu được rút khoảng 8 lần trước khi bị ghi đè. (≈ 160 âm tiết)
- **Lý do:** NT-RL-14 bước 7 (cấu hình thực); liên hệ thực tế của hai khái niệm. **Mục tiêu:** 3. **Liên kết:** ← cài đặt; → chi phí và kết quả.
- **Quyết định:** giữ `C11` của dàn ý, sửa số: dàn ý ghi số bước tối ưu sai đơn vị; dùng đơn vị của Ví dụ 08.12, $1{,}25\cdot10^7$ bước tối ưu và $1\,250$ lần đồng bộ (mục 7, lệch 6).

#### `L08-3-15` Chi phí và kết quả trên 49 trò Atari (Mnih và cộng sự, 2015)
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C12 gộp C13 (Nhận xét 08.15, hai đoạn đầu).
- **Mặt trang:**
  - bảng:

    | Bước | Tính |
    |---|---|
    | môi trường | 1 lần xuôi |
    | tối ưu | xuôi $\theta$, $\tC{\theta^-}$ trên $\lvert B\rvert$ mẫu; 1 lần ngược |

  - "Mnih và cộng sự (2015), 49 trò: hơn phương pháp đặc trưng chọn tay tốt nhất ở 43; Montezuma's Revenge 0 điểm."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mỗi bước môi trường cần một lần tính xuôi trên một quan sát để chọn hành động. Mỗi bước tối ưu tính xuôi cả mạng trực tuyến và mạng mục tiêu trên cỡ lô quan sát, rồi lan truyền ngược qua mạng trực tuyến. Bộ nhớ gồm hai bộ tham số và $N$ mẫu chuyển. Với cùng kiến trúc và siêu tham số cho mọi trò, DQN đạt từ 75 phần trăm điểm người chơi chuyên nghiệp ở 29 trò. Montezuma's Revenge cần khám phá dài trước phần thưởng đầu; DQN không học được trò này. Nguồn: Mnih và cộng sự (2015), tr. 529–530 và Extended Data Table 2. (≈ 145 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (chi phí và kết quả có nguồn); kết quả đánh giá chỉ đứng sau chạy tay và cài đặt. **Mục tiêu:** 3. **Liên kết:** ← cấu hình; → phép thử loại bỏ.
- **Quyết định:** gộp `C12`, `C13` của dàn ý (chi phí và kết quả 49 trò trên một trang; 43/49 dời từ mạch 1 về đây, mục 7, lệch 7; phép thử loại bỏ tách sang `L08-3-16`).

#### `L08-3-16` So sánh: bỏ bộ nhớ hay bỏ mạng mục tiêu
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C13, tách (Nhận xét 08.15, phép thử loại bỏ).
- **Mặt trang:**
  - "Phép thử loại bỏ (ablation): năm trò, $10^7$ khung, ba bước học; điểm lượt trung bình cao nhất qua các lần kiểm định."
  - bảng:

    | Trò | Cả hai | Chỉ bộ nhớ | Chỉ mạng mục tiêu | Không cả hai |
    |---|---:|---:|---:|---:|
    | Breakout | $316{,}8$ | $240{,}7$ | $10{,}2$ | $3{,}2$ |
    | Enduro | $1\,006{,}3$ | $831{,}4$ | $141{,}9$ | $29{,}1$ |
    | River Raid | $7\,446{,}6$ | $4\,102{,}8$ | $2\,867{,}7$ | $1\,453{,}0$ |
    | Seaquest | $2\,894{,}4$ | $822{,}6$ | $1\,003{,}0$ | $275{,}8$ |
    | Space Invaders | $1\,088{,}9$ | $826{,}3$ | $373{,}2$ | $302{,}0$ |

  - "Bỏ bộ nhớ hại hơn bỏ mạng mục tiêu ở bốn trò; Seaquest ngược lại. Bảng không cho độ phân tán."
- **Số đếm:** ≈ 64 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Nguồn: Mnih và cộng sự (2015), Extended Data Table 3. Mỗi tổ hợp huấn luyện năm trò với $10^7$ khung và ba bước học; mỗi ô là điểm lượt trung bình cao nhất qua các lần kiểm định, lấy ở bước học tốt nhất. Cột "Chỉ bộ nhớ" là có bộ nhớ, không mạng mục tiêu; cột "Chỉ mạng mục tiêu" là không bộ nhớ, có mạng mục tiêu. Ở Breakout, bỏ bộ nhớ làm điểm từ 316,8 còn 10,2, bỏ mạng mục tiêu còn 240,7. Mỗi ô là điểm tốt nhất trong nhiều lần đo, không phải trung bình nhiều lần chạy, nên không so được độ chênh với nhiễu. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (kết quả thực nghiệm có điều kiện đo, KN 4 của dàn ý); NT30 (bảng). **Mục tiêu:** 3. **Liên kết:** ← chi phí và kết quả; → bộ ba bất ổn.
- **Quyết định:** tách từ `C13` của dàn ý (tiêu đề "So sánh: …", điều kiện đo trên mặt trang theo KN 4; thay bài tập cũ `X03`, `X03b`).

#### `L08-3-06` Mẫu do $\theta$ cũ sinh ra: mục tiêu không phụ thuộc hành vi cũ
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C03 (Mệnh đề 08.9).
- **Mặt trang:**
  - "Mẫu cũ do tham số cũ chọn hành động."
  - hộp:
    - "**Mệnh đề.** Nếu:"
    - `ul`:
      - "$p$ cố định;"
      - "$A_i$ chỉ dựa vào lịch sử, ngẫu nhiên riêng;"
      - "rút đều; $\tC{\theta^-}$ độc lập với phần tiếp nối $(\tA{R_i},O'_i,Z_i)$."
    - hiển thị: $$\mathbb E\bigl[\tC{y_i}\mid O_i=o,A_i=a\bigr]=\mathbb E_{p(\cdot\mid o,a)}\Bigl[\tA R+\tB\gamma(1-Z)\max_{a'}Q_{\tC{\theta^-}}(O',a')\Bigr]$$
    - "Kỳ vọng không chứa hành vi."
- **Số đếm:** ≈ 40 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mỗi mẫu trong bộ nhớ do hành vi của một phiên bản tham số cũ sinh ra, còn mục tiêu đánh giá chính sách tham lam hiện hành. Mệnh đề nói kỳ vọng của mục tiêu, khi biết quan sát và hành động của mẫu, chỉ phụ thuộc hàm động lực và $\theta^-$. Phần tiếp nối là phần thưởng, quan sát kế và cờ kết thúc của mẫu. Ở cách làm thô, $\theta^-$ chính là $\theta$; trong DQN, $\theta^-$ là một bản sao đứng yên. Giả thiết về $\theta^-$ thỏa cho mẫu ghi sau lần đồng bộ gần nhất; với mẫu ghi trước đó, mệnh đề là một xấp xỉ. Kỳ vọng có điều kiện không chứa chính sách hành vi, nhưng từng $y_i$ vẫn ngẫu nhiên. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 4 (tính chất được thuật toán khai thác). **Mục tiêu:** 3. **Liên kết:** ← mục tiêu DQN; → ý tưởng chứng minh.
- **Quyết định:** sửa (trang cũ `L08-05r`, hình `offpolicy-replay.svg`; mệnh đề có giả thiết theo Mệnh đề 08.9).

#### `L08-3-07` Ý tưởng chứng minh: mẫu cũ không cần tỉ số lấy mẫu quan trọng
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý mới.
- **Hình trên deck cuối (ea05aec):** `old-sample-target.svg`.
- **Mặt trang:**
  - `ol`, mỗi mục hiện dần:
    - "**Khi ghi:** $A_i$ chọn trước, phần tiếp nối theo $p(\cdot\mid o,a)$."
    - "**Khi rút:** theo vị trí, không theo nội dung."
    - "**Kỳ vọng:** biết $\tC{\theta^-}$, $\tC{y_i}$ là hàm của phần tiếp nối."
  - (hiện dần 4) "Mẫu ghi trước lần đồng bộ gần nhất đã góp vào $\tC{\theta^-}$, nên kết luận chỉ gần đúng."
- **Số đếm:** ≈ 48 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 50.
- **Ghi chú diễn giả:** Bước một: hành động của mẫu được chọn từ lịch sử và một nguồn ngẫu nhiên riêng, không dùng phần thưởng hay quan sát kế chưa xảy ra; theo tính Markov, phần tiếp nối có cùng phân phối với mọi tham số cũ. Bước hai: phép rút đều không nhìn nội dung, nên điều kiện theo quan sát và hành động không đổi phân phối đó. Bước ba: mục tiêu là hàm xác định của phần tiếp nối khi biết $\theta^-$. Trên xe đua, $\tau_2$ do hành vi theo $\theta=(\tfrac58;\tfrac12)$ sinh ra; khi được rút về sau, mục tiêu của nó tính lại theo $\theta^-$ hiện hành. Hành vi vẫn quyết định tần suất của từng cặp trong bộ nhớ: đó là thành phần học khác chính sách. Khi quan sát không Markov, như một khung ảnh Atari, mệnh đề không áp. Theo ghi chú: giả thiết về $\theta^-$ thỏa cho mọi mẫu ghi sau lần đồng bộ gần nhất, vì phần tiếp nối của mẫu đó xảy ra khi $\theta^-$ đã cố định; với mẫu ghi trước đó, $\theta^-$ có thể đã học trên chính mẫu này, và Mệnh đề 08.9 chỉ là một xấp xỉ. Trên bảng chạy tay, $\tau_0$ có mục tiêu 2 ở lần học đầu và $\tfrac{79}{32}$ sau đồng bộ. (≈ 190 âm tiết)
- **Lý do:** NT6 (ý tưởng chứng minh trên trang riêng, ba bước theo chứng minh của ghi chú). **Mục tiêu:** 3. **Liên kết:** ← mệnh đề; → ý tưởng DQN.
- **Quyết định:** thêm (bản cũ không chứng minh).

#### `L08-3-18` Mảnh hai trạng thái của Bài 07: mạng mục tiêu không ngăn phân kỳ
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C15, tách (Mệnh đề 08.16).
- **Mặt trang:**
  - hai cột (`grid2 fig-left`):
    - hình: `two-state-target-deck.svg` (rộng 600 px; hình mới, H2); alt: "Hai nút: s_1 với v̂ = w, s_2 với v̂ = 2w; mũi tên từ s_1 sang s_2 ghi thưởng 0; mũi tên cập nhật về s_1 ghi mục tiêu γ·2w⁻, màu tím; dưới hai nút ghi w⁻ đồng bộ mỗi C bước."
    - hộp:
      - "**Mệnh đề.** Chỉ học $s_1\to s_2$, thưởng 0; $\tC{w^-}\leftarrow w$ mỗi $C$ bước. Mỗi chu kỳ nhân $w$ với"
      - hiển thị: $$\begin{aligned}\kappa_C&=\underbrace{2\tB\gamma}_{(1)}-\underbrace{(2\tB\gamma-1)(1-\alpha)^C}_{(2)},\qquad \tB\gamma>\tfrac12\ \Rightarrow\ \kappa_C>1\\ \kappa_2&=\tfrac32-\tfrac12\cdot\tfrac9{16}=\tfrac{39}{32}\quad(\tB\gamma=\tfrac34,\ \alpha=\tfrac14)\\ &0<\alpha<1,\quad w_0\ne0\end{aligned}$$
      - chú giải: "(1) hệ số nhãn $2\tB\gamma\tC{w^-}$ · (2) khoảng còn lại tới nhãn"
  - "**Trực quan.** $w$ đuổi nhãn đứng yên; đồng bộ đẩy nhãn lên."
- **Số đếm:** ≈ 40 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mảnh của Bài 07: hai trạng thái có giá trị $w$ và $2w$, chỉ cập nhật chuyển từ $s_1$ sang $s_2$ với phần thưởng 0. Không có mạng mục tiêu, mỗi cập nhật nhân $w$ với một cộng $\alpha$ nhân $(2\gamma-1)$. Nay sai số là $\gamma$ nhân $2w^-$ trừ $w$, với $w^-$ đứng yên $C$ cập nhật rồi được gán bằng $w$. Số hạng (1) là hệ số của nhãn: nếu khớp hết, $w$ tới $2\gamma w^-$. Số hạng (2) là phần còn thiếu, giảm theo $(1-\alpha)^C$. Khi $\gamma>\tfrac12$, nhãn lớn hơn $w^-$, nên mỗi chu kỳ đẩy $w$ ra xa 0. Với $C=1$, $\kappa_1=\tfrac98$, đúng hệ số của Bài 07. Đây là mảnh hai trạng thái của Bài 07, thêm $w^-$; $\gamma=\tfrac34$ thuộc riêng phản ví dụ này, xe đua vẫn dùng $\gamma=\tfrac12$. Mạng mục tiêu làm chậm vòng phản hồi nhưng không cắt nó. Đây là bài toán dự đoán: nguy cơ của bộ ba không do điều khiển gây ra. Trong chu kỳ, $w$ đuổi nhãn đứng yên $2\gamma w^-$; đồng bộ đẩy nhãn lên theo $w$, nên mạng mục tiêu chỉ làm chậm vòng phản hồi. (≈ 160 âm tiết)
- **Lý do:** NT31, NT32 (công thức có nhãn, thay số, "Trực quan."); NT-RL-14 bước 8; Mệnh đề 08.16 có giả thiết trên mặt trang; đề xuất tác giả Bài 07 (`planning/lec-07/de-xuat-tac-gia-2026-12-31.md` §4: $\kappa$ có nghĩa không vòng, có hình quá trình). **Mục tiêu:** 4. **Liên kết:** ← bộ ba bất ổn; → ý tưởng chứng minh.
- **Quyết định:** tách từ `C15` của dàn ý (phát biểu Mệnh đề 08.16 trên trang riêng, trước ý tưởng chứng minh; thay trang cũ `L08-30b`, hình `two-state-shared.svg`, bằng hình mới H2 có $w^-$).

#### `L08-3-19` Ý tưởng chứng minh: $\kappa_C>1$ với mọi $C$ khi $\tB\gamma>\tfrac12$
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C15.
- **Hình trên deck cuối (ea05aec):** `w-chase-target-deck.svg`.
- **Mặt trang:**
  - `ol`, mỗi mục hiện dần:
    - "**Trong chu kỳ:** nhãn $2\tB\gamma\tC{w^-}$ đứng yên, mỗi bước hồi quy về nó:"
    - "**Cuối chu kỳ:** $w_C=\kappa_C\tC{w^-}$, vì chu kỳ bắt đầu ở $\tC{w^-}$."
    - "**Dấu:** dương khi $\tB\gamma>\tfrac12$."
  - hiển thị (cùng mục 1): $$w_{n+1}-2\tB\gamma\tC{w^-}=(1-\alpha)\bigl(w_n-2\tB\gamma\tC{w^-}\bigr)$$
  - hiển thị (cùng mục 3): $$\kappa_C-1=(2\tB\gamma-1)\bigl[1-(1-\alpha)^C\bigr]>0$$
  - (hiện dần 4) bảng ($\tB\gamma=\tfrac34$, $\alpha=\tfrac14$):

    | $C$ | $1$ | $2$ | $4$ | $10$ |
    |---|---:|---:|---:|---:|
    | có mạng mục tiêu | $\tfrac98$ | $\tfrac{39}{32}$ | $\tfrac{687}{512}$ | $\approx1{,}47$ |
    | không mạng mục tiêu | $\tfrac98$ | $\tfrac{81}{64}$ | $\approx1{,}60$ | $\approx3{,}25$ |

  - (hiện dần 4) "Mỗi lần đồng bộ nhân $w$ với hệ số lớn hơn 1."
- **Số đếm:** ≈ 48 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 50.
- **Ghi chú diễn giả:** Bước một: với $w^-$ cố định, mỗi cập nhật là $w$ cộng $\alpha$ nhân nhãn trừ $w$, nên khoảng cách tới nhãn nhân $1-\alpha$. Bước hai: chu kỳ bắt đầu ngay sau đồng bộ, nên $w$ bằng $w^-$; khoảng cách ban đầu là $(1-2\gamma)w^-$, sau $C$ bước còn $(1-\alpha)^C$ lần, cho $w_C=\kappa_C w^-$. Bước ba: cả hai thừa số dương khi $\gamma>\tfrac12$. Đồng bộ đặt $w^-$ bằng $w_C$, nên sau $j$ chu kỳ $w$ bằng $\kappa_C^j w_0$. Hàng dưới của bảng là hệ số sau cùng số bước khi không có mạng mục tiêu: mạng mục tiêu làm $w$ tăng chậm hơn, và $\kappa_C$ tiến về $2\gamma=\tfrac32$ khi $C$ lớn. Sutton và Barto (2018, tr. 264–265): nguy cơ của bộ ba không do bài toán điều khiển gây ra. (≈ 185 âm tiết)
- **Lý do:** NT6 (ý tưởng chứng minh trên trang riêng); đề xuất tác giả Bài 07 §4 (vẽ quá trình phân kỳ: bảng hai hàng). **Mục tiêu:** 4. **Liên kết:** ← mệnh đề; → câu hỏi.
- **Quyết định:** giữ `C15` của dàn ý (ba bước của chứng minh Mệnh đề 08.16, bảng hệ số chu kỳ).

#### `L08-3-17` DQN: phần đã xử lý và phần còn mở
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C14 (§3.4, bảng ba yếu tố).
- **Mặt trang:** (theo deck cuối ea05aec; trạm "đã xử lý / còn mở", đặt sau 3-19)
  - bảng hai cột, không tiêu đề cột:

    | | |
    |---|---|
    | mẫu liền nhau | giảm, chưa xóa |
    | mục tiêu đổi | đứng yên một chu kỳ |
    | bộ ba bất ổn | còn đủ ba yếu tố |
    | phép cực đại | có thể chệch lên |
    | bước học | chung mọi tọa độ |

- **Số đếm:** ≈ 41 (đo trên mặt trang chép từ deck cuối, `dem_mat_do_l08.py`; `deck_lint.py` trên deck là chuẩn); trần 40.
- **Ghi chú diễn giả:** Nhắc lại Bài 07: bộ ba bất ổn là xấp xỉ hàm, bootstrap và học khác chính sách cùng có mặt; đủ ba yếu tố thì tham số có thể phân kỳ, không buộc phân kỳ. DQN có đủ cả ba: mạng Q dùng chung tham số cho mọi quan sát; mục tiêu chứa giá trị cực đại ở quan sát kế theo mạng mục tiêu; hành vi ε-tham lam và dữ liệu của các phiên bản tham số cũ khác chính sách đích tham lam. Mạng mục tiêu tách mục tiêu khỏi $\theta$ trong mỗi chu kỳ; mảnh hai trạng thái của Bài 07 cho biết như thế đã đủ chưa. Các định lý hội tụ của Bài 06–07 không áp cho DQN vì cả ba yếu tố cùng có mặt; bằng chứng ổn định là thực nghiệm: 49 trò Atari và phép thử loại bỏ (Nhận xét 08.17). (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (phạm vi bảo đảm); tên đầy đủ trên tiêu đề. **Mục tiêu:** 4. **Liên kết:** ← phép thử loại bỏ; → Mệnh đề 08.16.
- **Quyết định:** sửa (trang cũ `L08-30`, hình `deadly-triad.svg`; bảng theo §3.4 của ghi chú).

#### `L08-3-20` Câu hỏi: $w$ sau một chu kỳ dài
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C16.
- **Mặt trang:** (theo deck cuối ea05aec)
  - hộp:
    - "**Câu hỏi:** Mảnh hai trạng thái, sau bốn cập nhật, $w$ bằng bao nhiêu?"
    - hiển thị: $$\tB\gamma=\tfrac34,\quad \alpha=\tfrac14,\quad C=4,\quad w_0=1$$
  - `ol type="A"`:
    - "$(\tfrac98)^4\approx1{,}60$"
    - "$(\tfrac{39}{32})^2\approx1{,}49$"
    - "$\tfrac{687}{512}\approx1{,}34$"
    - "$\tfrac32$"
  - (hiện dần 1) "**Lời giải:** C, vì bốn cập nhật với $C=4$ là một chu kỳ:"
  - (hiện dần 1) hiển thị: $$w=\kappa_4=\tfrac32-\tfrac12\cdot\tfrac{81}{256}=\tfrac{687}{512}$$
- **Số đếm:** ≈ 31 (đo trên mặt trang chép từ deck cuối, `dem_mat_do_l08.py`; `deck_lint.py` trên deck là chuẩn); trần 40.
- **Ghi chú diễn giả:** Một phút cho mỗi người chọn, vẫn với $\gamma=\tfrac34$, $\alpha=\tfrac14$. Bốn cập nhật với $C=2$ là hai chu kỳ đủ, nên $w=\kappa_2^2=\tfrac{1521}{1024}$, khoảng 1,485. Phương án A là $w$ khi không có mạng mục tiêu: mỗi cập nhật nhân $\tfrac98$. Phương án B dừng sau một chu kỳ. Phương án D nhầm giới hạn của hệ số chu kỳ khi $C$ lớn với giá trị của $w$; thực ra $w$ tăng không chặn. Cả bốn phương án đều lớn hơn 1: không cách đọc nào cho thấy mạng mục tiêu ngăn được phân kỳ trên mảnh này. (≈ 135 âm tiết)
- **Lý do:** NT33 (câu hỏi sau ý chính cuối; phương án sai theo hiểu nhầm ở mục 1.9; lời giải phân biệt từng phương án). **Mục tiêu:** 4. **Liên kết:** ← ý tưởng chứng minh; → bài tập.
- **Quyết định:** sửa (dàn ý C16 hỏi $C=10$, mà bảng `L08-3-19` đã cho $\kappa_{10}$; đổi sang câu tự kiểm tra 3 của ghi chú §3.4; mục 7, lệch 5).

#### `L08-3-21` Bài tập: DQN với một chuỗi lô khác
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="dqn"`. Mã dàn ý C17 (Bài tập 08.4).
- **Mặt trang:**
  - "DQN trên lượt 1, bộ nhớ rỗng lúc đầu, cấu hình như trang chạy tay; các lô lần lượt là $\{\tau_0,\tau_1\}$, $\{\tau_0,\tau_2\}$, $\{\tau_0,\tau_3\}$."
  - hiển thị: $$\theta_0=(0;0),\quad N=4,\quad \lvert B\rvert=2,\quad N_{\mathrm{start}}=2,\quad F=1,\quad C=2$$
  - `ol type="a"`:
    - "Lập bảng $t$, lô, $\tC y$, $\tD q$, $\delta$, $\theta$ sau bước, $k_{\mathrm{opt}}$ và đồng bộ."
    - "Giả sử, khác (a), lượt bị cắt ngắn ngay sau $\tau_2$: $U=1$, $Z=0$. Với $\tC{\theta^-}=(\tfrac14;\tfrac{11}{16})$, mục tiêu của $\tau_2$ bằng bao nhiêu? Cài đặt dùng $1-\max(Z,U)$ cho số nào?"
- **Số đếm:** ≈ 66 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Bài này làm ở nhà, lời giải ở ghi chú. Khác trang chạy tay ở lô thứ hai, nên $\theta$ ở bước ba và $\theta^-$ sau đồng bộ đều khác. Ý (b) kiểm đúng chỗ cài đặt hay sai ở trang cài đặt: cờ cắt ngắn không vào mục tiêu. (≈ 70 âm tiết)
- **Lý do:** NT-RL-14 bước 10. **Mục tiêu:** 3. **Liên kết:** ← câu hỏi; → mạch 4.
- **Quyết định:** giữ `C17` của dàn ý (Bài tập 08.4).
Thời lượng mạch 3: 42 phút (tiêu đề 1, bộ nhớ và hai lô 5, mẫu cũ và ý tưởng chứng minh 5, mạng mục tiêu và ví dụ 4, mục tiêu DQN 2, ý tưởng 3, listing 5, chạy tay và trường hợp riêng 5, cài đặt và cấu hình 4, chi phí và loại bỏ 3, bộ ba bất ổn và Mệnh đề 08.16 5; câu hỏi và bài tập tính vào 30 phút bài tập).

### Mạch 4. Bộ tối ưu thích nghi

`#/4`, `data-mach="cai-tien" data-bai-toan="1"`, `L08-4-00`–`L08-4-07`, 8 trang, 13 phút; ghi chú §4.1–§4.2. Vòng rút gọn (NT-RL-14): giới hạn có số → ý tưởng (RMSProp) → listing chỉ dòng đổi, cấu hình thực ở ghi chú diễn giả → chạy tay cạnh SGD → đánh giá → câu hỏi → bài tập.

**Câu chuyện.** Trên lô $\{\tau_1,\tau_3\}$ hai tọa độ gradient lệch nhau mười lần, nên một bước học chung buộc chọn giữa bước quá ngắn ở $\theta_{\mathrm{ch}}$ và bước quá dài ở $\theta_{\mathrm{nh}}$. RMSProp chia bước của từng tọa độ cho căn trung bình bình phương gradient của tọa độ đó; Adam thêm trung bình trượt của gradient và hiệu chỉnh độ chệch, và RMSProp là trường hợp riêng của nó. Trên cùng lô, hai bộ tối ưu thích nghi cho hai tọa độ bước cùng độ dài. Bộ tối ưu chỉ đổi bước: mục tiêu, dữ liệu, lớp hàm và hành vi giữ nguyên, nên trên mảnh hai trạng thái cả ba bộ tối ưu đều đẩy $w$ ra xa 0.

**Cụm khái niệm (NT-RL-19).** *Bộ tối ưu thích nghi* (bổ sung, không cốt lõi): nhu cầu có số `L08-4-01`; định nghĩa RMSProp `L08-4-02`, Adam `L08-4-03`; ví dụ có số `L08-4-04`; trường hợp riêng (RMSProp của Adam, SGD khi bỏ phép chia) `L08-4-03`; phi ví dụ: chia mọi tọa độ cho cùng một số `L08-4-02`; Adam bỏ hiệu chỉnh: hàng RMSProp của `L08-4-04` (số ở Bài tập 08.5(c)), giải thích ở mảnh hiện dần 4 và ghi chú diễn giả `L08-4-04`; liên hệ thực tế: cấu hình RMSProp của Mnih và cộng sự (2015) và Adam của notebook `L08-4-03`.

#### `L08-4-00` Bộ tối ưu thích nghi (điểm vào mạch 4)
- **Dữ liệu:** `section.strand-title`, `id="mach-4"`, `data-buoc="tieu-de-mach"`. Mã dàn ý D00.
- **Mặt trang:**
  - khối `div.strand-title-body`:
    - h2: `span.strand-number` "4." + "Bộ tối ưu thích nghi"
    - `p.strand-keys strand-keys-list`, 4 `span.key`:
      - "một bước học chung không hợp hai tọa độ gradient lệch mười lần"
      - "RMSProp chia bước từng tọa độ cho độ lớn gradient của nó"
      - "RMSProp là trường hợp riêng của Adam"
      - "bộ tối ưu đổi bước, không đổi mục tiêu hay dữ liệu"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: DQN với một bước gradient dùng bước học chung cho mọi tọa độ, và trên mảnh hai trạng thái mạng mục tiêu không ngăn phân kỳ. Việc của mạch: thay dòng bước gradient bằng một bộ tối ưu thích nghi và đo tác dụng trên cùng một lô. Đầu ra: bước có độ dài theo từng tọa độ, và kết luận rằng bộ tối ưu không bỏ được yếu tố nào của bộ ba bất ổn. (≈ 85 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 5. **Liên kết:** ← bài tập mạch 3; → giới hạn một bước học chung.
- **Quyết định:** sửa `D00` của dàn ý (không bản thu nhỏ).

#### `L08-4-01` Bước SGD tỉ lệ với thang của gradient
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="bo-toi-uu-thich-nghi"`. Mã dàn ý D01, tách (§4 mở đầu).
- **Hình trên deck cuối (ea05aec):** `optimizer-steps-deck-base.svg`, `optimizer-steps-deck-l1.svg`, `optimizer-steps-deck-l1x2.svg`.
- **Mặt trang:**
  - "Ví dụ. Lô $\{\tau_1,\tau_3\}$, cả hai mẫu ở Nóng: $\delta=(1;-10)$."
  - hiển thị: $$\theta=\tC{\theta^-}=0:\quad g=-\tfrac12\Bigl[\underbrace{1\cdot(2;0)}_{\delta_1\nabla q_1}+\underbrace{(-10)\cdot(0;2)}_{\delta_3\nabla q_3}\Bigr]=(-1;10)$$
  - hiển thị: $$\text{SGD},\ \alpha=\tfrac14:\qquad -\alpha g=-\tfrac14(-1;10)=(\tfrac14;-\tfrac52)$$
  - hình: `optimizer-steps-deck.svg`, chỉ lớp mũi tên SGD (rộng 520 px; hiện dần từng mũi tên, H3); alt: "Mặt phẳng theta chậm, theta nhanh; một mũi tên SGD từ gốc tới (1/4; âm 5/2), gần song song trục theta nhanh."
  - "Hạ gradient ngẫu nhiên (stochastic gradient descent, SGD) nhân $g$ với một $\alpha$ chung."
  - "Tăng $\alpha$ cho tọa độ chậm thì tọa độ nhanh cũng đi xa gấp mười."
- **Số đếm:** ≈ 39 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Gradient tính theo Mệnh đề 08.5: ở $\theta=0$ mọi giá trị bằng 0, nên sai số là phần thưởng, 1 cho $\tau_1$ và âm 10 cho $\tau_3$; cả hai mẫu ở Nóng, mức nóng 2, nên gradient theo tọa độ đã chọn là 2. Trung bình theo lô chia hai. Với bước học chung, hai tọa độ của bước giữ đúng tỉ lệ của gradient: lệch mười lần. Một bước học vừa cho tọa độ nhanh thì quá nhỏ cho tọa độ chậm, và ngược lại. Ta cần một bước có độ dài chỉnh riêng cho từng tọa độ. $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ kết thúc; với $\theta=\theta^-=0$, sai số là $(1;-10)$. (≈ 130 âm tiết)
- **Lý do:** NT-RL-14 bước 9 (giới hạn có số của DQN với SGD mở cải tiến); tách khỏi RMSProp theo cổng NT và góp ý mạch 4, §3.1. **Mục tiêu:** 5. **Liên kết:** ← tiêu đề mạch; → RMSProp.
- **Quyết định:** tách `D01` của dàn ý (giới hạn SGD một trang, RMSProp trang sau; chỗ trống lấy từ trang cài đặt cũ `L08-4-04`, gộp vào listing và ghi chú diễn giả).

#### `L08-4-02` RMSProp (root mean square propagation): bước thích nghi theo từng tọa độ
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="bo-toi-uu-thich-nghi"`. Mã dàn ý D01 (Định nghĩa 08.18 hàng RMSProp).
- **Hình trên deck cuối (ea05aec):** `rmsprop-bars-deck.svg`.
- **Mặt trang:**
  - "Mỗi tọa độ giữ trung bình trượt của $g_j^2$."
  - hiển thị: $$\nu_j\leftarrow\rho\,\nu_j+(1-\rho)g_j^2,\qquad \theta_j\leftarrow\theta_j-\alpha\,\frac{\overbrace{g_j}^{(1)}}{\underbrace{\sqrt{\nu_j}}_{(2)}+\epsilon_{\mathrm{opt}}}$$
  - chú giải: "(1) gradient · (2) căn của $\nu_j$"
  - hiển thị: $$\rho=\tfrac34,\ \epsilon_{\mathrm{opt}}\approx0:\quad \nu=\tfrac14(1;100)=(\tfrac14;25),\quad \sqrt\nu=(\tfrac12;5),\quad -\alpha\,\frac{g}{\sqrt\nu}=(\tfrac12;-\tfrac12)$$
  - "**Trực quan.** Gradient lệch mười lần, bước vẫn bằng nhau."
  - "Chia mọi tọa độ cùng một số: chỉ đổi $\alpha$."
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** RMSProp, viết tắt của root mean square propagation. $\rho$ là hệ số giữ lại của trung bình trượt: phần cũ giữ ba phần tư, bình phương mới góp một phần tư. $\epsilon_{\mathrm{opt}}$ là hằng nhỏ cộng vào mẫu số để không chia cho 0; ở đây bỏ qua. Bước đầu, $\nu$ là một phần tư bình phương gradient, căn là một nửa độ lớn gradient, nên mỗi tọa độ đi đúng một nửa đơn vị, theo chiều ngược dấu gradient. Phi ví dụ: nếu chia cả hai tọa độ cho cùng một số, chẳng hạn căn của trung bình mọi bình phương, thì bước vẫn lệch mười lần như SGD với một bước học khác. (≈ 160 âm tiết)
- **Lý do:** NT31, NT32 (công thức trung tâm của mạch, hai số hạng có nhãn, dòng thay số, "Trực quan."); khởi tạo $\nu=0$ và bỏ qua $\epsilon_{\mathrm{opt}}$ trên mặt trang (góp ý mạch 4, §3.2); phi ví dụ cô lập phép chia theo từng tọa độ (góp ý mạch 4, §3.5). **Mục tiêu:** 5. **Liên kết:** ← giới hạn SGD; → Adam.
- **Quyết định:** sửa (trang cũ `L08-22`–`L08-24` trình bày SGD, RMSProp từng trang không có số; bước tính tay theo Ví dụ 08.13).

#### `L08-4-03` Thuật toán: bước Adam (adaptive moment estimation) trong DQN
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="bo-toi-uu-thich-nghi"`, `data-vai="cai-tien"`. Mã dàn ý D02 (Định nghĩa 08.18 hàng Adam, hàm `adam_step` của ghi chú).
- **Mặt trang:**
  - "Adam (adaptive moment estimation) thêm trung bình trượt $m$."
  - listing hai cột (`algo-listing-cols code-left`):
    - listing (`algo-listing`):
      ```
      BƯỚC-GRADIENT(θ, B, y, α)          ▷ bản dùng Adam; m, ν, kopt là trạng thái của DQN
      1  với mỗi mẫu i của B: δi ← yi − [qθ(Oi)]Ai
      2  g ← −1/|B| · Σi δi ∇θ Qθ(Oi, Ai)                 [đổi]
      3  θ, m, ν ← adam_step(θ, g, m, ν, kopt + 1, α)     [đổi]
      4  trả θ

      adam_step(θ, g, m, ν, k, α)   ▷ m, ν lưu qua các lần gọi; m = ν = 0 lúc đầu
                                    ▷ bình phương, căn, chia: theo từng tọa độ
      1  m ← β1·m + (1 − β1)·g;   ν ← β2·ν + (1 − β2)·g²
      2  m̂ ← m / (1 − β1^k);      ν̂ ← ν / (1 − β2^k)      ▷ hiệu chỉnh độ chệch
      3  trả θ − α · m̂ / (√ν̂ + εopt), m, ν
      ```
    - `ul`:
      - "Hai trung bình từ 0 kéo bước đầu về 0; hiệu chỉnh độ chệch (bias correction) bù lại."
      - "RMSProp với $\rho=\beta_2$ là Adam với $\beta_1=0$, bỏ hiệu chỉnh."
- **Số đếm:** ≈ 37 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Chỉ hai dòng của `BƯỚC-GRADIENT` đổi: thủ tục tính gradient $g$ rồi giao cho bộ tối ưu, thay cho dòng $\theta-\alpha g$. Adam giữ hai đại lượng giữa các lần gọi: trung bình trượt $m$ của gradient và $\nu$ của bình phương gradient, gọi là moment bậc một và bậc hai; nếu khởi tạo lại chúng ở mỗi lần gọi, mọi bước đều thành bước đầu. Đối số thứ năm là số thứ tự của bước tối ưu này, $k_{\mathrm{opt}}+1$, vì DQN tăng $k_{\mathrm{opt}}$ sau khi gọi `BƯỚC-GRADIENT`; Adam không giữ bộ đếm riêng. Phép chia cho $1-\beta^k$ là hiệu chỉnh độ chệch (bias correction). Hai hàm `rmsprop_step`, `adam_step` của ghi chú cài đặt đúng các dòng này. Cấu hình công bố: Mnih và cộng sự (2015, Extended Data Table 1) dùng RMSProp với bước học 0,00025, hệ số giữ lại 0,95 cho trung bình bình phương gradient và hằng 0,01 cộng vào mẫu số; họ còn cắt sai số TD vào khoảng âm một đến một. Notebook dùng Adam với bước học 0,001 trên CartPole; hàm `dqn_loss` của notebook không có hệ số một nửa, nên gradient gấp đôi gradient của $L_B$. (≈ 250 âm tiết)
- **Lý do:** NT-RL-14 bước 6 và 7, vòng rút gọn (listing chỉ thủ tục đổi, dòng đổi tô; cấu hình thực ở ghi chú diễn giả, gồm "CartPole: Adam, $\alpha=10^{-3}$" của cổng NT, vì trang cài đặt cũ gộp vào đây); quyết định 11 của điều phối viên: tên hàm `adam_step` của ghi chú thay tên mới `BƯỚC-TỐI-ƯU`; quyết định 13: `data-vai="cai-tien"` như `L07-3-04`, `L07-5-02`. **Mục tiêu:** 5. **Liên kết:** ← RMSProp; → chạy tay ba bộ tối ưu.
- **Quyết định:** sửa (trang cũ `L08-25` có công thức Adam, không listing; trang cài đặt `L08-4-04` của bản v1 gộp vào đây; mục 7, lệch 11).

#### `L08-4-04` Chạy tay: SGD, RMSProp, Adam trên cùng một lô
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="bo-toi-uu-thich-nghi"`. Mã dàn ý D03 (Ví dụ 08.13).
- **Hình trên deck cuối (ea05aec):** `optimizer-steps-deck-base.svg`, `optimizer-steps-deck-l1.svg`, `optimizer-steps-deck-l2.svg`, `optimizer-steps-deck-l3.svg`, `optimizer-steps-deck-l4.svg`.
- **Mặt trang:**
  - "Cùng $g=(-1;10)$, $\alpha=\tfrac14$."
  - hai cột (`grid2 fig-right`):
    - bảng `trace calc` (hàng 2–4 hiện dần 1–3, mỗi hàng cùng mũi tên của nó trên hình):

      | Bộ tối ưu | Đại lượng | Chia cho | Bước |
      |---|---|---|---|
      | SGD | — | $1$ | $(\tfrac14;-\tfrac52)$ |
      | RMSProp, $\rho=\tfrac34$ | $\nu=(\tfrac14;25)$ | $(\tfrac12;5)$ | $(\tfrac12;-\tfrac12)$ |
      | Adam, $k_{\mathrm{opt}}=1$ | $\hat m=\frac{(1-\beta_1)g}{1-\beta_1}=g$, $\hat\nu=g^2$ | $(1;10)$ | $(\tfrac14;-\tfrac14)$ |

    - hình: `optimizer-steps-deck.svg` (rộng 520 px; sửa nhãn, H3); alt: "Mặt phẳng tham số theta chậm, theta nhanh; ba mũi tên từ gốc, hiện lần lượt: SGD (1/4; âm 5/2) dài theo trục theta nhanh; RMSProp (1/2; âm 1/2) và Adam (1/4; âm 1/4) cùng hướng chéo, ghi cùng độ dài."
  - (hiện dần 4) "Bước thích nghi khác SGD cả hướng lẫn độ dài; RMSProp là Adam bỏ hiệu chỉnh, bước gấp đôi."
- **Số đếm:** ≈ 33 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Hàng SGD là giới hạn của trang đầu mạch. Hàng RMSProp chia tọa độ chậm cho một nửa và tọa độ nhanh cho 5, nên hai tọa độ đi cùng một nửa đơn vị. Hàng Adam dùng bước đầu: $m$ bằng $(1-\beta_1)g$ và $\nu$ bằng $(1-\beta_2)g^2$; hiệu chỉnh với $k_{\mathrm{opt}}=1$ chia đúng cho $1-\beta_1$ và $1-\beta_2$, cho lại $g$ và $g^2$, nên tỉ số là dấu của $g$ ở từng tọa độ. Bỏ hiệu chỉnh, hai trung bình còn nhỏ và tỉ số $m/\sqrt\nu$ khác dấu của $g$ một hệ số; con số cụ thể là việc của bài tập cuối mạch. Trong hình, mũi tên SGD gần song song trục tham số nhanh; hai mũi tên thích nghi nằm trên đường chéo. Hàng RMSProp với $\rho=\tfrac34$ là Adam với $\beta_1=0$, $\beta_2=\tfrac34$ bỏ hiệu chỉnh: $\nu=\tfrac14g^2$, $\sqrt\nu=\tfrac12\lvert g\rvert$, nên bước dài gấp đôi bước Adam. Bỏ qua $\epsilon_{\mathrm{opt}}$ trong mọi hàng. (≈ 170 âm tiết)
- **Lý do:** NT23 (ví dụ duy nhất của mạch, một hàng mỗi bộ tối ưu, cột SGD để so); NT30; phép hiệu chỉnh hiện trong ô Adam (góp ý mạch 4, §3.4); phi ví dụ "bỏ hiệu chỉnh" nêu trên mặt trang, số để bài tập (góp ý mạch 4, §3.5). **Mục tiêu:** 5. **Liên kết:** ← listing; → giới hạn của bộ tối ưu.
- **Quyết định:** sửa (thay trang cũ `L08-26`, so sánh ba bộ tối ưu, và `X04`, bước đầu của Adam; bảng theo Ví dụ 08.13; hàng "không hiệu chỉnh" của góp ý cả bài không thêm, vì Bài tập 08.5(c) hỏi đúng số này, mục 7).

#### `L08-4-05` Bộ tối ưu không đổi bài toán học
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="bo-toi-uu-thich-nghi"`. Mã dàn ý D05 (Nhận xét 08.19).
- **Hình trên deck cuối (ea05aec):** `w-steps-deck.svg`.
- **Mặt trang:**
  - "Bộ tối ưu không đổi mục tiêu, dữ liệu, hành vi: bộ ba bất ổn còn nguyên."
  - "Mảnh hai trạng thái, $w_0>0$, mục tiêu theo $w$:"
  - hiển thị: $$\delta=\tB{\tfrac34}\cdot2w-w=\tfrac12w>0,\qquad g=-\delta<0$$
  - hiển thị: $$w_k>0\ \Rightarrow\ g_k<0,\ m_k<0\ \Rightarrow\ w_{k+1}>w_k>0$$
  - "DQN trên Atari dùng RMSProp; notebook dùng Adam."
- **Số đếm:** ≈ 34 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Bộ tối ưu chỉ đổi cách đi từ gradient tới bước, có thể đổi cả hướng lẫn độ dài. Nó không đổi nhãn, không đổi mẫu trong bộ nhớ, không đổi mạng và không đổi chính sách hành vi, nên ba yếu tố xấp xỉ hàm, bootstrap và khác chính sách còn đủ. Trên mảnh hai trạng thái, chỉ học chuyển $s_1\to s_2$ với thưởng 0, mục tiêu tính bằng $w$ hiện hành, tức đồng bộ mỗi bước. Với $w_0$ dương: $w$ dương nên sai số dương, gradient âm; mọi gradient trước đó âm nên $m$ âm và $\nu$ dương; bước của cả ba bộ tối ưu dương, và $w$ tăng ở mọi bước. Bộ tối ưu thích nghi chỉ có thể đổi tốc độ tăng; bộ ba bất ổn còn nguyên. Mnih và cộng sự (2015) dùng một bản RMSProp có thêm trung bình gradient; Định nghĩa 08.18 là bản giản lược. (≈ 170 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (đánh giá: phạm vi của cải tiến, có số); giả thiết của phản ví dụ và bước quy nạp trên mặt trang (góp ý mạch 4, §4.4; triage: trường hợp đồng bộ mỗi bước). **Mục tiêu:** 5. **Liên kết:** ← chạy tay; → câu hỏi.
- **Quyết định:** giữ `D05` của dàn ý (dạng câu thay bảng yếu tố, theo Nhận xét 08.19).

#### `L08-4-06` Câu hỏi: bước thứ hai của RMSProp
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`, `data-thuat-toan="bo-toi-uu-thich-nghi"`. Mã dàn ý D06.
- **Mặt trang:** (theo deck cuối ea05aec)
  - hộp:
    - "**Câu hỏi:** RMSProp, $\rho=\tfrac34$, $\epsilon_{\mathrm{opt}}\approx0$, nhận lại $g=(-1;10)$ ở bước 2. Bước bằng bao nhiêu?"
  - hiển thị: $$\text{A. }(\tfrac12;-\tfrac12)\qquad\text{B. }(\tfrac1{\sqrt7};-\tfrac1{\sqrt7})\qquad\text{C. }(\tfrac14;-\tfrac14)\qquad\text{D. }(\tfrac14;-\tfrac52)$$
  - (hiện dần 1) "**Lời giải:** B, khoảng $1{,}51\alpha$: $\nu$ lớn dần nên bước ngắn dần về $\alpha$; Adam đi $\alpha$ từ bước đầu."
  - (hiện dần 1) hiển thị: $$\begin{aligned}\nu&=\tfrac34(\tfrac14;25)+\tfrac14(1;100)=(\tfrac7{16};\tfrac{175}4)\\ -\alpha\,\frac{g}{\sqrt\nu}&=(\tfrac1{\sqrt7};-\tfrac1{\sqrt7})\approx(0{,}378;-0{,}378)\end{aligned}$$
- **Số đếm:** ≈ 35 (đo trên mặt trang chép từ deck cuối, `dem_mat_do_l08.py`; `deck_lint.py` trên deck là chuẩn); trần 40.
- **Ghi chú diễn giả:** Một phút cho mỗi người chọn. Gradient gấp đôi xuất hiện khi dùng hàm mất mát không có một nửa, như `dqn_loss` của notebook. Phương án A là bước SGD trên gradient mới, gấp đôi bước cũ. Phương án B nghĩ rằng chia cho độ lớn gradient gấp đôi thì bước giảm một nửa; thực ra $\hat m$ cũng gấp đôi. Phương án D là bước SGD trên gradient cũ $(-1;10)$, quên cả phép chuẩn hóa lẫn hệ số 2. Với hiệu chỉnh độ chệch ở bước đầu, tỉ số là dấu của từng tọa độ, nên bước vẫn là một phần tư theo mỗi tọa độ. Dữ kiện giữ $\alpha=\tfrac14$, bỏ qua $\epsilon_{\mathrm{opt}}$. Bước Adam không đổi khi gradient nhân với một hằng dương, nên hệ số 2 giữa `dqn_loss` và $L_B$ không đổi bước (ghi chú §4.1). (≈ 120 âm tiết)
- **Lý do:** NT33 (câu hỏi sau ý chính cuối; phương án sai theo hiểu nhầm ở mục 1.9). **Mục tiêu:** 5. **Liên kết:** ← đánh giá; → bài tập.
- **Quyết định:** giữ câu hỏi `D06` của dàn ý (câu tự kiểm tra 1 của ghi chú §4.2).

#### `L08-4-07` Bài tập: hiệu chỉnh độ chệch của Adam
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="bo-toi-uu-thich-nghi"`. Mã dàn ý D07 (Bài tập 08.5).
- **Mặt trang:**
  - "Lô $\{\tau_1,\tau_3\}$, $g=(-1;10)$, $\alpha=\tfrac14$; bỏ qua $\epsilon_{\mathrm{opt}}$."
  - hiển thị: $$\beta_1=0{,}9,\qquad \beta_2=0{,}999$$
  - `ol type="a"`:
    - "Tính bước SGD."
    - "Tính $m$, $\nu$, $\hat m$, $\hat\nu$ và bước đầu của Adam."
    - "Bỏ hiệu chỉnh độ chệch, dùng $m/\sqrt\nu$. Tính bước."
    - "Gradient gấp đôi. Bước đầu của Adam có hiệu chỉnh đổi thế nào?"
- **Số đếm:** ≈ 42 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Bài này làm ở nhà, lời giải ở ghi chú. Ý (c) cho thấy vì sao cần hiệu chỉnh: ở bước đầu, $m$ chỉ bằng một phần mười gradient và $\nu$ một phần nghìn bình phương, nên tỉ số lệch khỏi dấu của gradient. Ý (d) là câu hỏi của trang trước, nay với hệ số của bài. (≈ 85 âm tiết)
- **Lý do:** NT-RL-14 bước 10. **Mục tiêu:** 5. **Liên kết:** ← câu hỏi; → mạch 5.
- **Quyết định:** giữ `D07` của dàn ý (Bài tập 08.5).
Thời lượng mạch 4: 13 phút (tiêu đề 1, giới hạn và RMSProp 4, Adam và listing 4, chạy tay 2, đánh giá 2; câu hỏi và bài tập tính vào 30 phút bài tập).

### Mạch 5. Tiền xử lý quan sát Atari

`#/5`, `data-mach="cai-tien" data-bai-toan="1"`, `L08-5-00`–`L08-5-08`, 9 trang, 15 phút; ghi chú §5.1–§5.2 và Tình huống 08.2. Vòng rút gọn (NT-RL-14): giới hạn có số → ý tưởng (chồng khung) → listing chỉ dòng đổi, tên hàm `stack_frames`, `clip_reward` của ghi chú → chạy tay (chồng khung dịch một ô, `clip_reward` trên lượt 1) → so sánh và đánh giá (cắt phần thưởng trên xe đua) → câu hỏi → bài tập tổng hợp và lời giải.

**Câu chuyện.** Kết quả về mẫu cũ cần quan sát Markov, mà một khung Atari không cho hướng bay của vật: hai trạng thái cùng khung nhận cùng vector giá trị. Chồng bốn khung gần nhất theo thứ tự cho cả vị trí lẫn hướng; ảnh trung bình của bốn khung thì không, vì nó bỏ thứ tự. DQN đổi đầu vào từ $O$ sang $\varphi$ và lưu phần thưởng đã cắt (`stack_frames`, `clip_reward`); chạy tay cho chồng $[2,3,4,5]$ thành $[3,4,5,6]$. Trên xe đua, cắt phần thưởng làm hai hành động ở Mát ngang giá trị: chính sách luôn chậm tối ưu cho bài toán đã cắt nhưng kém $\tfrac32$ ở Mát theo phần thưởng gốc. Chỉ cắt phần thưởng và $Z=1$ khi mất mạng chơi đổi bài toán được học; chồng khung không bảo đảm Markov.

**Cụm khái niệm (NT-RL-19).** *Chồng khung hình* (bổ sung): nhu cầu có số `L08-5-01`; trực quan bằng hình và định nghĩa `L08-5-02`; ví dụ (bốn khung theo thứ tự) và phi ví dụ có lý do (ảnh trung bình bỏ thứ tự, hình hàng dưới) `L08-5-02`; chạy tay `L08-5-04`; trường hợp riêng $L=1$ là một khung `L08-5-02`; liên hệ thực tế: $84\times84\times4$ của Mnih và cộng sự (2015) `L08-5-02`, `L08-5-03`. *Cắt phần thưởng*: định nghĩa ở listing `L08-5-03` (`clip_reward`); ví dụ có số `L08-5-04` (lượt 1), `L08-5-05` ($q_*$ sau cắt); phi ví dụ: lấy dấu của cả mục tiêu thay vì chỉ phần thưởng (ghi chú diễn giả `L08-5-08`, Bài tập 08.6).

#### `L08-5-00` Tiền xử lý quan sát Atari (điểm vào mạch 5)
- **Dữ liệu:** `section.strand-title`, `id="mach-5"`, `data-buoc="tieu-de-mach"`. Mã dàn ý E00.
- **Mặt trang:**
  - khối `div.strand-title-body`:
    - h2: `span.strand-number` "5." + "Tiền xử lý quan sát Atari"
    - `p.strand-keys strand-keys-list`, 4 `span.key`:
      - "một khung có thể thiếu hướng bay"
      - "chồng khung giữ thông tin chuyển động"
      - "chồng khung không bảo đảm tính Markov"
      - "cắt phần thưởng có thể đổi chính sách tối ưu"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: DQN với bộ tối ưu thích nghi, và Mệnh đề về mẫu cũ cần quan sát Markov. Việc của mạch: chỉ ra rằng một khung Atari vi phạm giả thiết đó, xây đầu vào bốn khung chồng, rồi thêm cắt phần thưởng để dùng một cấu hình cho mọi trò. Đầu ra: thuật toán DQN đúng như trên Atari, cùng hai chỗ nó đổi bài toán được học. (≈ 90 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 3, 5. **Liên kết:** ← bài tập mạch 4; → một khung không cho hướng bay.
- **Quyết định:** sửa `E00` của dàn ý (không bản thu nhỏ).

#### `L08-5-01` Một khung không cho hướng bay của quả bóng
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="tien-xu-ly"`. Mã dàn ý E01 (Ví dụ 08.14, Tình huống 08.2).
- **Mặt trang:**
  - hai cột (`grid2 fig-left`):
    - hình: `frame-ambiguity-deck.svg` (rộng 640 px; sửa nhãn, H3); alt: "Hai khung ảnh giống hệt nhau, quả bóng ở cùng ô (5; 3); mũi tên nét đứt ngoài khung cho thấy bên trái bóng bay lên, bên phải bay xuống; khung kế bên phải mỗi hàng có bóng ở ô (4; 3) và ô (6; 3). Ngoặc nối hai khung giữa với cùng một đầu ra của mạng Q, ghi khung x và q theta của x."
    - `ul`:
      - "Hai trạng thái cùng khung $x$, nên cùng $\tD{\mathbf q_\theta(x)}$."
      - "Vợt chỉ đỡ bóng bay xuống: không $\tD{\mathbf q_\theta(x)}$ nào đúng cả hai."
      - "Tỉ lệ hai trạng thái sau $x$ tùy hành vi: kỳ vọng mục tiêu có thể tùy hành vi."
- **Số đếm:** ≈ 40 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Ở trạng thái $s$, bóng ở ô $(5;3)$ và bay lên; ở $s'$, bóng ở cùng ô và bay xuống. Một khung ảnh chụp vị trí, không chụp hướng, nên hai trạng thái cho cùng khung $x$ và mạng trả cùng một vector. Ở bước kế, bóng ở ô $(4;3)$ hay ô $(6;3)$: phân phối của khung kế phụ thuộc hướng bay, thông tin không có trong khung. Giả thiết Markov của Định nghĩa 08.1 vì thế bị vi phạm, và Mệnh đề 08.9 không còn áp dụng: kỳ vọng của mục tiêu trên mẫu cũ có thể phụ thuộc hành vi đã ghi mẫu, vì hành vi quyết định trạng thái nào thường đứng sau một khung. Khi vợt chỉ đỡ được bóng bay xuống, hai trạng thái có giá trị hành động khác nhau, và không một vector nào đúng cho cả hai. (≈ 190 âm tiết)
- **Lý do:** NT-RL-14 bước 9 (giới hạn có số của DQN trên Atari mở cải tiến); ba câu ngắn theo góp ý mạch 5, `L08-5-01`; ký hiệu khung $x$ thống nhất với $\varphi$ (cổng NT). **Mục tiêu:** 3. **Liên kết:** ← tiêu đề mạch; → chồng khung.
- **Quyết định:** sửa (trang cũ `L08-32`, hình `frame-stack-markov.svg`, gộp giới hạn với cách sửa; tách giới hạn ra trang riêng với hình `frame-ambiguity-deck.svg`; câu "Mệnh đề về mẫu cũ cần quan sát Markov" thay bằng hệ quả trên mẫu).

#### `L08-5-02` Chồng khung hình (frame stacking)
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="tien-xu-ly"`. Mã dàn ý E02 (Định nghĩa 08.20).
- **Mặt trang:**
  - hiển thị: $$\varphi_t=\bigl(\underbrace{x_{t-L+1}}_{(1)},\dots,\underbrace{x_t}_{(2)}\bigr),\qquad L=4:\ 84\cdot84\cdot4=28\,224$$
  - chú giải: "(1) cũ nhất · (2) hiện tại"
  - hai cột (`grid2 fig-left`):
    - hình: `frame-stack-deck.svg` (rộng 640 px; sửa nhãn và thêm hàng phi ví dụ, H3); alt: "Hàng trên: bốn khung theo thời gian, bóng ở hàng 2, 3, 4, 5 của cột 3. Hàng dưới: cùng bốn khung theo thứ tự ngược, bóng ở hàng 5, 4, 3, 2. Bên phải mỗi hàng là ảnh trung bình với bốn vị trí bóng cùng độ đậm 1/4; hai chồng khung nối bằng dấu khác, hai ảnh trung bình nối bằng dấu bằng. Góc hình ghi L = 1: một khung."
    - `ul`:
      - "$L$ khung đã xử lý gần nhất, theo thứ tự."
      - "Thông tin cũ hơn có thể ẩn: chưa bảo đảm Markov."
  - "**Trực quan.** Thứ tự cho hướng bay; ảnh trung bình bỏ thứ tự."
- **Số đếm:** ≈ 40 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Với hai khung chồng, $\varphi$ của $s$ có bóng ở ô dưới rồi ô $(5;3)$, còn $\varphi$ của $s'$ có bóng ở ô trên rồi ô $(5;3)$: hai đầu vào khác nhau, nên mạng có thể trả hai vector khác nhau. DQN chọn bốn khung cho Atari; bốn không là số tối thiểu, cũng không luôn đủ để khôi phục trạng thái. Hình dưới: bay xuống qua bốn ô và bay lên qua đúng bốn ô ấy cho cùng một ảnh trung bình, vì phép trung bình bỏ thứ tự thời gian. Theo Sutton và Barto (2018, tr. 438), chồng khung làm nhiều trò gần Markov hơn, nhưng thông tin từ quá khứ xa hơn bốn khung vẫn có thể thiếu. Chồng khung không bảo đảm Markov: bốn khung chỉ cho vị trí các vật trong bốn khung gần nhất, trạng thái của trò có thể phụ thuộc thông tin cũ hơn (lời giải câu tự kiểm tra 2, §5.2). (≈ 160 âm tiết)
- **Lý do:** NT-RL-19 (định nghĩa, phi ví dụ bằng hình, trường hợp riêng); NT31 (công thức có nhãn, "Trực quan."); triage quyết định 3: chồng khung "không bảo đảm Markov", không gọi là phép đổi bài toán. **Mục tiêu:** 3. **Liên kết:** ← một khung; → listing.
- **Quyết định:** sửa (trang cũ `L08-31`, hình `atari-pipeline.svg`, và `L08-32`; phi ví dụ ảnh trung bình theo §5.1 và câu tự kiểm tra 1 của §5, vẽ thành hàng thứ hai của hình).

#### `L08-5-03` Thuật toán: DQN với tiền xử lý Atari
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="tien-xu-ly"`, `data-vai="cai-tien"`. Mã dàn ý E03 (Nhận xét 08.21, §5.2).
- **Mặt trang:**
  - "Điểm thưởng giữa các trò khác thang, nên DQN cắt phần thưởng (reward clipping): dương về 1, âm về $-1$, 0 giữ nguyên."
  - listing (`algo-listing`), dòng đổi của `DQN`:
    ```
    1    … ; x ← khung đầu đã xử lý; φ ← chồng khung của lượt mới   [đổi]
    2.1  A ← CHỌN-ε-THAM-LAM(qθ(φ), εt)                            [đổi]
           giữ A trong 4 khung thô    ▷ giảm số lần chọn hành động  [đổi]
           quan sát R, Z, U           ▷ Z = 1 cả khi mất một lượt chơi
    2.1b x′ ← cực đại hai khung thô cuối  ▷ giữ vật chỉ hiện ở khung chẵn hay khung lẻ  [đổi]
           x′ ← kênh độ sáng Y của x′, thu về 84 × 84   ▷ giảm số đầu vào  [đổi]
           φ′ ← stack_frames(các khung đã xử lý tới x′, L = 4)   [đổi]
    2.2  LƯU-MẪU(D, (φ, A, clip_reward(R), φ′, Z, U), N)            [đổi]
    2.3  nếu Z = 1 hay U = 1: φ ← chồng khung của lượt mới            [đổi]
           ngược lại: φ ← φ′
    ```
  - "DQN nhận chồng khung $\varphi$ thay $O$."
- **Số đếm:** ≈ 30 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Hai con số bốn khác nhau: bốn khung thô trong lúc giữ một hành động cho một khung đã xử lý; bốn khung đã xử lý gần nhất tạo một quan sát của mạng. Dòng 1 và dòng 2.3: chồng khung của một lượt chỉ dùng khung của lượt đó; khung của lượt trước không lọt sang lượt sau. Bảng sáu bước của Nhận xét 08.21 cho lý do của từng thao tác; khởi đầu ngẫu nhiên với tối đa 30 hành động "không làm gì" chỉ nêu ở Methods khi đánh giá. Hàm `clip_reward` của ghi chú giữ dấu của phần thưởng. Dòng kích thước: lô 32 quan sát, mỗi quan sát bốn khung $84\times84$; mạng Q trả một giá trị cho mỗi hành động; phép chọn theo hành động đã làm cho một số mỗi mẫu. Một lô: $[32,4,84,84]\to[32,\lvert\mathcal A\rvert]\to[32]$. Mnih và cộng sự đặt $Z=1$ mỗi khi tác tử mất một lượt chơi (Nhận xét 08.21). (≈ 180 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (listing chỉ dòng đổi, chú thích ▷ cho lý do của từng thao tác theo Nhận xét 08.21, góp ý mạch 5, `L08-5-03`); quyết định 11 của điều phối viên: tên `stack_frames`, `clip_reward` của ghi chú thay `TIỀN-XỬ-LÝ`, `CẮT-PHẦN-THƯỞNG`; cổng NT: $\varphi$ ở dòng 2.3 và dòng khởi tạo $\varphi$. **Mục tiêu:** 3, 5. **Liên kết:** ← chồng khung; → chạy tay.
- **Quyết định:** sửa `E03` của dàn ý (dàn ý dùng bảng sáu bước; listing thay bảng, bảng sang ghi chú diễn giả; dòng `2.1b` là số dòng mới; cách tạo chồng khung đầu lượt không có trong ghi chú, ghi ở mục 8).

#### `L08-5-04` Chạy tay: chồng khung và cắt phần thưởng
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="tien-xu-ly"`. Mã dàn ý E04, sửa (Định nghĩa 08.20, câu tự kiểm tra 1 của §5; Ví dụ 08.15, dữ kiện).
- **Hình trên deck cuối (ea05aec):** `stack-shift-deck-base.svg`, `stack-shift-deck-l1.svg`, `stack-shift-deck-l2.svg`.
- **Mặt trang:**
  - "Ví dụ. Bóng bay xuống ở cột 3; chồng mới khác chồng của bóng bay lên."
  - hình: `stack-shift-deck.svg` (rộng 820 px; hình mới, H8); alt: "Ba lần hiện. Một: chồng cũ bốn khung, bóng ở hàng 2, 3, 4, 5. Hai: khung mới x′ có bóng ở hàng 6; khung cũ nhất bị gạch. Ba: chồng mới, bóng ở hàng 3, 4, 5, 6."
  - (hiện dần 1–3) theo hình.
  - (hiện dần 4) "Lượt 1 xe đua, dòng 2.2: `clip_reward` đổi $\tA2,\tA1,\tA2,\tA{-10}$ thành $\tA1,\tA1,\tA1,\tA{-1}$; phần bootstrap giữ nguyên."
- **Số đếm:** ≈ 31 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Mỗi bước, dòng 2.1b bỏ khung cũ nhất và thêm khung vừa xử lý: chồng $[2,3,4,5]$ thành $[3,4,5,6]$. Thứ tự giữ nguyên, nên mạng đọc được bóng đang đi xuống. Dòng 2.2 lưu phần thưởng đã cắt: trên lượt 1, phần thưởng 2 của hai lần chạy nhanh ở Mát về 1, phần thưởng âm 10 của Quá nhiệt về âm 1; phần thưởng 1 giữ nguyên. Phần bootstrap của mục tiêu không bị cắt. (≈ 110 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (chạy tay ngay sau listing, trên chính các dòng đổi; triage quyết định 4: chạy tay dòng chồng khung, cắt phần thưởng thành phép so sánh riêng ở trang sau); `order_check.py` (trang sau listing là `chay-tay` có `.fragment`). **Mục tiêu:** 3, 5. **Liên kết:** ← listing; → so sánh trên xe đua.
- **Quyết định:** sửa `E04` của dàn ý (chạy tay chồng khung theo câu tự kiểm tra 1 của §5 và dòng 2.2 trên lượt 1; phép thử Bellman của Ví dụ 08.15 sang `L08-5-05`).

#### `L08-5-05` So sánh: cắt phần thưởng trên xe đua
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="tien-xu-ly"`. Mã dàn ý E04, E05 (Ví dụ 08.15, Nhận xét 08.21, §5.2).
- **Mặt trang:**
  - "Thưởng đã cắt, $\tB\gamma=\tfrac12$:"
  - hiển thị: $$v=(2;2):\quad q(\cdot,\mathrm{ch})=\tA1+\tB{\tfrac12}\cdot2=2,\quad q(\mathrm M,\mathrm{nh})=\tA1+\tB{\tfrac12}\bigl(\tfrac12\cdot2+\tfrac12\cdot2\bigr)=2,\quad q(\mathrm N,\mathrm{nh})=\tA{-1};\qquad \bigl(\max(2;2);\max(2;-1)\bigr)=(2;2)$$
  - "**Kết luận:** $(2;2)$ là nghiệm của phương trình Bellman tối ưu, tức $v_*$ của bài toán đã cắt."
  - bảng `trace calc` (hàng 2 hiện dần 1):

    | $q_*$ | $(\mathrm M,\mathrm{ch})$ | $(\mathrm M,\mathrm{nh})$ | $(\mathrm N,\mathrm{ch})$ | $(\mathrm N,\mathrm{nh})$ |
    |---|---:|---:|---:|---:|
    | thưởng gốc | $\tfrac{11}4$ | $\tfrac72$ | $\tfrac52$ | $-10$ |
    | sau cắt | $2$ | $2$ | $2$ | $-1$ |

  - (hiện dần 2) "Sau cắt, luôn chậm cũng tối ưu. Theo thưởng gốc, chỉ đổi hành động đầu ở Mát mất $\tfrac34$; luôn chậm mất nhiều hơn:"
  - (hiện dần 2) hiển thị: $$v_*(\mathrm M)-v_{\pi_{\mathrm{ch}}}(\mathrm M)=\tfrac72-\frac{\tA1}{1-\tB{\tfrac12}}=\tfrac32$$
  - (hiện dần 2) chú giải: "$\pi_{\mathrm{ch}}$: luôn chậm"
  - (hiện dần 3) "Khi huấn luyện, $Z=1$ cả lúc mất một lượt chơi: bài toán được học cũng đổi. Đánh giá vẫn dùng điểm gốc."
- **Số đếm:** ≈ 75 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Mnih và cộng sự (2015, Methods) cắt phần thưởng khi huấn luyện để dùng một bước học cho mọi trò. Phép thử: thay $v=(2;2)$ vào phương trình Bellman tối ưu với thưởng đã cắt; ở mỗi trạng thái cực đại lại bằng 2, nên $v$ là nghiệm. Hai khoảng cách khác nhau: $\tfrac34$ là $q_*(\mathrm M,\mathrm{nh})-q_*(\mathrm M,\mathrm{ch})$, khi chỉ hành động đầu là chậm rồi tiếp tục tối ưu; $\tfrac32$ là khi luôn chậm, giá trị $1/(1-\tfrac12)=2$. Chính sách tối ưu của bài toán đã cắt có thể không tối ưu cho phần thưởng gốc. Đặt $Z=1$ khi mất một mạng chơi làm mục tiêu dừng bootstrap khi huấn luyện, còn điểm đánh giá tính trên cả trò. Chồng khung không đổi bài toán; nó chỉ không bảo đảm Markov. (≈ 200 âm tiết)
- **Lý do:** triage quyết định 3 và 4 (chỉ cắt phần thưởng và $Z=1$ khi mất mạng chơi đổi bài toán; cắt phần thưởng thành phép so sánh riêng); góp ý mạch 5, `L08-5-04`, `L08-5-05` (lý do cắt trên mặt trang, kiểm tra $(2;2)$, phân biệt $\tfrac34$ với $\tfrac32$); tiêu đề "So sánh: …" cho trần 80 (NT-RL-20). **Mục tiêu:** 5. **Liên kết:** ← chạy tay; → câu hỏi.
- **Quyết định:** sửa `E04`, `E05` của dàn ý (phép thử Bellman của Ví dụ 08.15 và bảng ba phép đổi gộp thành một trang so sánh; chồng khung rời khỏi danh sách phép đổi bài toán; tiêu đề "Tiền xử lý đổi bài toán được học" bỏ).

#### `L08-5-06` Câu hỏi: đầu vào nào phân biệt được hướng bay
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`, `data-thuat-toan="tien-xu-ly"`. Mã dàn ý E06.
- **Mặt trang:** (theo deck cuối ea05aec)
  - hộp:
    - "**Câu hỏi:** Số: hàng của bóng. Đầu vào nào phân biệt cả hai cặp?"
    - hiển thị: $$\begin{aligned}&\text{(1)}\quad \downarrow:\ 2\to3\to4\to5\qquad\uparrow:\ 8\to7\to6\to5\\ &\text{(2)}\quad \downarrow:\ 2\to3\to4\to5\qquad\uparrow:\ 5\to4\to3\to2\end{aligned}$$
  - `ol type="A"`:
    - "khung cuối"
    - "ảnh trung bình"
    - "chồng bốn khung"
    - "chồng hai khung cuối"
  - (hiện dần 1) "**Lời giải:** c và d; a sai ở (1), b sai ở (2)."
- **Số đếm:** ≈ 39 (đo trên mặt trang chép từ deck cuối, `dem_mat_do_l08.py`; `deck_lint.py` trên deck là chuẩn); trần 40.
- **Ghi chú diễn giả:** Một phút cho mỗi người chọn. Bay xuống, bóng qua các ô $(2;3)$, $(3;3)$, $(4;3)$, $(5;3)$; bay lên, qua bốn ô ấy theo thứ tự ngược. Phương án A thay thiếu thông tin thời gian bằng thiếu chi tiết ảnh. Phương án B dùng nhiều khung nhưng bỏ thứ tự: ảnh trung bình có mức một phần tư ở cả bốn ô trong hai trường hợp. Phương án D cho rằng phần thưởng mang hướng bay; ở đây phần thưởng như nhau. Chồng khung có bóng ở bốn ô theo hai thứ tự khác nhau, nên hai đầu vào khác nhau ở cả bốn khung. Dữ liệu theo câu tự kiểm tra 1 của §5.1: bóng ở cột 3; bay xuống qua hàng 2, 3, 4, 5, bay lên qua đúng bốn ô ấy theo thứ tự ngược lại. Ảnh trung bình, tập bốn khung và cặp khung đầu–cuối không thứ tự trùng nhau; chỉ chồng khung theo thứ tự phân biệt được. (≈ 115 âm tiết)
- **Lý do:** NT33 (câu hỏi sau ý chính cuối; phương án sai theo hiểu nhầm ở mục 1.9, dữ liệu theo câu tự kiểm tra 1 của ghi chú §5.2). **Mục tiêu:** 3. **Liên kết:** ← đánh giá; → bài tập tổng hợp.
- **Quyết định:** sửa câu hỏi `E06` của dàn ý (thêm dữ liệu bốn ô để câu hỏi có một kết quả cụ thể).

#### `L08-5-07` Bài tập: một bước DQN có cắt phần thưởng
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="tien-xu-ly"`. Mã dàn ý E07 (Bài tập 08.6).
- **Mặt trang:**
  - "Lô rút đều $\{(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{nh},-10,\mathrm Q)\}$, phần thưởng được cắt."
  - hiển thị: $$\theta=\tC{\theta^-}=(\tfrac58;\tfrac{33}{32}),\quad \alpha=\tfrac14,\quad \tB\gamma=\tfrac12,\qquad o(\mathrm M)=1,\ o(\mathrm N)=2,\ \tD{Q_\theta(o,a)}=o\,\theta_a$$
  - hiển thị: $$\tB\gamma=\tfrac34,\quad \alpha=\tfrac14,\quad C=2$$
  - `ol type="a"`:
    - "Tính mục tiêu, dự đoán và sai số của hai mẫu."
    - "Tính $\theta$ sau một bước và hành động tham lam ở Nóng."
    - "So sánh độ dài bước cập nhật khi giữ phần thưởng gốc."
    - "Trên mảnh hai trạng thái với dữ kiện ở dòng trên, tính hệ số chu kỳ và so với $(\tfrac98)^2$: mạng mục tiêu có ngăn phân kỳ không?"
- **Số đếm:** ≈ 71 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Bài tổng hợp của bài giảng: ý (a) đến (c) dùng bộ nhớ phát lại, mạng mục tiêu và cắt phần thưởng trên cùng lô của trang lô rút đều; ý (d) dùng Mệnh đề về mạng mục tiêu trên mảnh hai trạng thái. Mười phút làm tại lớp; lời giải ở trang sau. Các ý (a)–(d) trên mặt trang gộp năm ý của Bài tập 08.6 trong ghi chú: (a)+(b), (c)+(d) đầu, (d) cuối, (e). (≈ 105 âm tiết)
- **Lý do:** quy tắc mạch tổng kết của học phần (một bài tổng hợp có lời giải trên mặt); NT-RL-14 bước 10. **Mục tiêu:** 1, 3, 4, 5. **Liên kết:** ← câu hỏi; → lời giải.
- **Quyết định:** giữ `E07` của dàn ý (Bài tập 08.6), gộp năm ý thành bốn trên mặt trang để giữ ≤ 4 mục (TB13).

#### `L08-5-08` Lời giải: một bước DQN có cắt phần thưởng
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`, `data-thuat-toan="tien-xu-ly"`. Mã dàn ý E08 (lời giải Bài tập 08.6).
- **Mặt trang:**
  - "**Lời giải:**"
  - hiển thị (mỗi dòng hiện dần 1–3): $$\begin{aligned}\tC y&=\bigl(\tA1+\tB{\tfrac12}\max(\tfrac54;\tfrac{33}{16});\ \tA{-1}\bigr)=(\tfrac{65}{32};-1),\quad \tD q=(\tfrac{33}{32};\tfrac{33}{16}),\quad \delta=(1;-\tfrac{49}{16})\\ \theta_{\mathrm{nh}}&\leftarrow\tfrac{33}{32}+\underbrace{\tfrac14\cdot\tfrac12}_{(1)}\bigl(1\cdot1-\tfrac{49}{16}\cdot2\bigr)=\tfrac{33}{32}-\tfrac{41}{64}=\tfrac{25}{64}\\ \kappa_2&=2\tB\gamma-(2\tB\gamma-1)(1-\alpha)^2=\tfrac32-\tfrac12\cdot\tfrac9{16}=\tfrac{39}{32}<\tfrac{81}{64}\end{aligned}$$
  - chú giải: "(1) bước học chia cỡ lô · 1, 2: mức nóng"
  - (hiện dần 4) "(b) $\tD{Q_\theta(\mathrm N,\mathrm{nh})}=\tfrac{25}{32}<\tfrac54$: tham lam ở Nóng là chậm. (c) Không cắt, bước dài hơn:"
  - (hiện dần 4) hiển thị: $$\tfrac14\cdot\tfrac12\bigl(2\cdot1-\tfrac{193}{16}\cdot2\bigr)=-\tfrac{177}{64}$$
  - (hiện dần 5) "(d) $\kappa_2>1$: $w$ vẫn phân kỳ, chậm hơn."
- **Số đếm:** ≈ 34 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 40.
- **Ghi chú diễn giả:** Chỉ phần thưởng bị cắt: phần bootstrap một nửa nhân $\tfrac{33}{16}$ giữ nguyên, nên mục tiêu của mẫu đầu là $\tfrac{65}{32}$; mẫu kết thúc có mục tiêu âm một thay cho âm mười. Cả hai mẫu là hành động nhanh nên chỉ $\theta_{\mathrm{nh}}$ đổi; mẫu ở Nóng có mức nóng 2. Hành động tham lam ở Nóng về chậm như ở lô không cắt, nhưng bước kéo xuống chỉ âm $\tfrac{41}{64}$ thay cho âm $\tfrac{177}{64}$. Ở ý (d), hệ số chu kỳ nhỏ hơn hệ số sau hai bước không có mạng mục tiêu nhưng vẫn lớn hơn một. Câu (b): cả hai mẫu có hành động nhanh, nên $\theta_{\mathrm{ch}}$ giữ $\tfrac58$. Câu (c): không cắt, $\delta=(2;-\tfrac{193}{16})$ và $\theta_{\mathrm{nh}}=-\tfrac{111}{64}$. Câu (d): trên mảnh hai trạng thái, mạng mục tiêu làm chậm sự tăng của tham số nhưng vẫn để tham số phân kỳ. Phi ví dụ của phép cắt: lấy dấu của cả mục tiêu sau khi cộng phần bootstrap cho $1$ thay cho $\tfrac{65}{32}$ ở mẫu đầu; DQN chỉ cắt phần thưởng. (≈ 150 âm tiết)
- **Lý do:** quy tắc mạch tổng kết của học phần (lời giải trên mặt trang, một bước lập luận mỗi dòng, kết luận ngắn). **Mục tiêu:** 1, 3, 4, 5. **Liên kết:** ← bài tập; → mạch 6.
- **Quyết định:** giữ `E08` của dàn ý.
Thời lượng mạch 5: 15 phút (tiêu đề 1, một khung 2, chồng khung 3, listing 3, chạy tay 3, đánh giá 3; câu hỏi và bài tổng hợp tính vào 30 phút bài tập).

### Mạch 6. Tổng kết

`#/6`, `data-mach="tong-ket"`, `L08-6-00`–`L08-6-06`, 7 trang, 11 phút; ghi chú "Tóm tắt chương", "Câu hỏi ôn cuối chương", "Hướng dẫn đọc thêm và tài liệu tham khảo". Không khái niệm mới (NT15); mọi trang trần 80 theo loại trang (NT-RL-20); hình định tính, không số.

#### `L08-6-00` Tổng kết (điểm vào mạch 6)
- **Dữ liệu:** `section.strand-title`, `id="mach-6"`, `data-buoc="tieu-de-mach"`. Mã dàn ý F00.
- **Mặt trang:**
  - khối `div.strand-title-body`:
    - h2: `span.strand-number` "6." + "Tổng kết"
    - `p.strand-keys strand-keys-list`, 5 `span.key`:
      - "hai nguồn bất ổn và cách DQN xử lý"
      - "chuỗi trường hợp riêng từ bảng Q đến DQN"
      - "điều kiện dùng lại mẫu cũ"
      - "việc bộ tối ưu và chồng khung làm và không làm"
      - "giới hạn hội tụ của DQN"
- **Số đếm:** không đếm (trang tiêu đề mạch).
- **Ghi chú diễn giả:** Thừa hưởng: bốn phương pháp của bài, từ Q-learning trực tuyến với mạng đến DQN với tiền xử lý Atari. Việc của mạch: gom kết quả với giả thiết của chúng, đặt bốn phương pháp lên chuỗi chung, và trả lời câu hỏi của bài có điều kiện. Đầu ra: bảng để ôn và danh sách bài tập. (≈ 75 âm tiết)
- **Lý do:** NT15, NT-RL-18. **Mục tiêu:** tất cả. **Liên kết:** ← lời giải bài tổng hợp; → kết quả chính.
- **Quyết định:** sửa `F00` của dàn ý (hình neo chuyển sang `L08-6-02`, trang tiêu đề không có hình).

#### `L08-6-01` Tổng kết: bốn phương pháp
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F01.
- **Mặt trang:**
  - hình: `anchor-chain-l6.svg` (rộng 1 000 px; sửa nhãn, H1, H3); alt: "Chuỗi khối: bài toán quan sát lớn → Q-learning trực tuyến → DQN → bộ tối ưu thích nghi → tiền xử lý ảnh Atari. Dưới mỗi khối, nét đứt, giới hạn dẫn sang khối sau: hai nguồn bất ổn; một bước học chung; một khung thiếu vận tốc."
  - bảng:

    | Phương pháp | Cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
    |---|---|---|---|---|
    | Q-learning trực tuyến | mục tiêu theo chính $\theta$ | chuyển vừa thu | không | mục tiêu di động; mẫu liền nhau |
    | DQN | mục tiêu theo $\tC{\theta^-}$ | lô rút đều từ bộ nhớ | mẫu cũ dùng được | một bước học chung |
    | RMSProp, Adam | bước riêng từng tọa độ | như trên | không thêm | một khung thiếu vận tốc |
    | tiền xử lý | như trên | bốn khung chồng, thưởng cắt | không thêm | chưa Markov; đổi bài toán |

- **Số đếm:** ≈ 79 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Năm hàng theo thứ tự của bài: Hệ quả 08.3, Mệnh đề 08.5, Mệnh đề 08.9, Hệ quả 08.13, Mệnh đề 08.16. Cột giữa là giả thiết mà bỏ đi thì kết luận sai: với mạng có tầng ẩn, mạng Q không còn là hàm tuyến tính của tham số; không dừng gradient ở mục tiêu thì bước là gradient đầy đủ; khi quan sát không Markov, kỳ vọng của mục tiêu phụ thuộc hành vi; mạng mục tiêu chỉ làm hệ số chu kỳ nhỏ hơn hệ số không có mạng mục tiêu, vẫn lớn hơn một. Không hàng nào là định lý hội tụ cho DQN. (≈ 150 âm tiết)
- **Lý do:** quy tắc mạch tổng kết của học phần; NT15. **Mục tiêu:** 1, 2, 3, 4. **Liên kết:** ← tiêu đề mạch; → bốn phương pháp.
- **Quyết định:** giữ `F01` của dàn ý.

#### `L08-6-02` Tổng kết: kết quả chính
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F02.
- **Hình trên deck cuối (ea05aec):** `special-case-stairs-deck.svg`.
- **Mặt trang:**
  - "Trường hợp riêng: bảng Q, hàm tuyến tính của mạng Q; Q-learning trực tuyến của DQN."
  - bảng:

    | Kết quả | Giả thiết | Lý do |
    |---|---|---|
    | kỳ vọng mục tiêu mẫu cũ không tùy hành vi | Markov, động lực cố định; hành động chọn trước kết quả; rút đều; $\tC{\theta^-}$ độc lập với phần tiếp nối | hành động là đối số; bước kế lấy cực đại |
    | mạng mục tiêu không ngăn phân kỳ | mảnh hai trạng thái, $\tB\gamma>\tfrac12$, $w_0\ne0$ | hệ số chu kỳ lớn hơn 1 |

- **Số đếm:** ≈ 78 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Mỗi phương pháp giữ mục tiêu Q-learning một bước của phương pháp trước và đổi một chỗ: Q-learning trực tuyến thay bảng bằng mạng; DQN đổi dữ liệu và mục tiêu; bộ tối ưu đổi bước; tiền xử lý đổi đầu vào và phần thưởng. Q-learning trực tuyến là trường hợp riêng của DQN, và DQN với SGD là trường hợp riêng của DQN với RMSProp khi bỏ phép chia. Cột giới hạn là lý do của phương pháp sau ở ba hàng đầu; hàng cuối giữ đủ ba yếu tố của bộ ba bất ổn. (≈ 140 âm tiết)
- **Lý do:** quy tắc mạch tổng kết của học phần (bảng `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | …` cho bài nhiều thuật toán; cột cuối "Giới hạn" thay "Điều kiện dừng" vì bốn phương pháp cùng dừng theo số bước $T$, mục 7); NT-RL-14 (sơ đồ neo cuối bài, TB32). **Mục tiêu:** 3, 5. **Liên kết:** ← kết quả chính; → vấn đề trung tâm.
- **Quyết định:** sửa `F00`, `F02` của dàn ý (gộp hình neo với bảng phương pháp; hàng cuối không nêu chệch dương của phép cực đại để không đưa khái niệm mới, mục 7).

#### `L08-6-03` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="tong-ket"` (như `L07-6-04`; tiêu đề "Tổng kết: …" cho trần 80 của `deck_lint.py`). Mã dàn ý F03.
- **Mặt trang:**
  - hộp:
    - "**Câu hỏi:** Khi quan sát quá lớn để thiết kế đặc trưng, học giá trị hành động bằng mạng nơ-ron thế nào để việc học ổn định?"
  - `ul`:
    - "Mạng có tầng ẩn học đặc trưng từ bốn khung chồng, gần Markov."
    - "Rút đều từ bộ nhớ giảm học liền chuyển kề nhau."
    - "Mạng mục tiêu giữ mục tiêu cố định giữa hai lần đồng bộ."
    - "Phép thử loại bỏ ủng hộ hai cơ chế; DQN vẫn không bảo đảm hội tụ."
- **Số đếm:** ≈ 80 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Câu trả lời có điều kiện cho cả bài. Mạng Q cho mọi hành động từ một lần tính và tự học đặc trưng từ quan sát lớn. Học từng chuyển không ổn định vì hai nguồn: mục tiêu đi theo dự đoán và mẫu liền nhau. DQN sửa nguồn thứ hai bằng bộ nhớ phát lại, hợp lệ theo Mệnh đề 08.9 khi quan sát Markov, mà trên Atari chỉ gần đúng nhờ chồng khung; sửa nguồn thứ nhất bằng mạng mục tiêu, nhưng Mệnh đề 08.16 cho thấy nó không ngăn được phân kỳ. Bộ tối ưu thích nghi và cắt phần thưởng làm bước đều hơn mà không đổi bộ ba bất ổn. Bằng chứng ổn định là 43 trên 49 trò và phép thử loại bỏ của Mnih và cộng sự (2015); không có định lý hội tụ. (≈ 190 âm tiết)
- **Lý do:** NT11, quy tắc mạch tổng kết của học phần (câu trả lời có điều kiện cho cả bài, nguồn ở ghi chú diễn giả). **Mục tiêu:** tất cả. **Liên kết:** ← bốn phương pháp; → câu hỏi tự kiểm tra.
- **Quyết định:** giữ `F03` của dàn ý.

#### `L08-6-04` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F04 (câu hỏi ôn cuối chương 1, 2, 3).
- **Mặt trang:** (theo deck cuối ea05aec)
  - `ol`:
    - "Thay SGD bằng Adam, trọng số trên mảnh hai trạng thái có thôi tăng không?"
    - "Nếu động lực $p$ đổi sau khi ghi mẫu, mẫu cũ còn cho đúng kỳ vọng của mục tiêu không?"
    - "Dùng hành động kế của hành vi cũ thay phép cực đại: mẫu cũ còn đúng kỳ vọng không?"
    - "Một trò có thưởng +1 và +100. Sau khi cắt phần thưởng, chính sách tối ưu có thể đổi không?"
- **Số đếm:** ≈ 74 (đo trên mặt trang chép từ deck cuối, `dem_mat_do_l08.py`; `deck_lint.py` trên deck là chuẩn); trần 80.
- **Ghi chú diễn giả:** Lời giải ở ghi chú, phần câu hỏi ôn cuối chương. Câu một: Q-learning trực tuyến với mạng, theo Hệ quả về trường hợp riêng; $\theta=(\tfrac58;-5)$. Câu hai: mục tiêu một bước dùng hành động của mẫu làm đối số và tính trọn phép cực đại ở quan sát kế; cần quan sát Markov, động lực không đổi và $\theta^-$ không phụ thuộc phần tiếp nối. Câu ba: không; $\kappa_{10}$ khoảng 1,47, lớn hơn một, nhỏ hơn $(\tfrac98)^{10}$ khoảng 3,25. (≈ 140 âm tiết)
- **Lý do:** quy tắc mạch tổng kết của học phần (mở bằng "Câu hỏi: trả lời và nêu kết quả đã dùng.", 2–4 câu ngắn). **Mục tiêu:** 3, 4. **Liên kết:** ← vấn đề trung tâm; → bài tập về nhà.
- **Quyết định:** giữ `F04` của dàn ý.

#### `L08-6-05` Bài tập về nhà
- **Dữ liệu:** `data-buoc="tong-ket"`. Mã dàn ý F05.
- **Mặt trang:**
  - bảng:

    | Mạch | Bài trong ghi chú | Bài trong tệp bài tập |
    |---|---|---|
    | 2. Mạng Q và hai nguồn bất ổn | 08.1, 08.2, 08.3 | 08.7, 08.8 |
    | 3. DQN | 08.4 | 08.10 |
    | 4. Bộ tối ưu thích nghi | 08.5 | 08.9 |
    | 5. Tiền xử lý quan sát Atari | 08.6 | — |

  - liên kết: "Ghi chú bài giảng · Bài tập" (`material-viewer.html?doc=materials/lec-08/lecture-note.md&deck=lecture-08-deep-q-learning.html`, `…/exercises.md…`)
- **Số đếm:** ≈ 35 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Mỗi bài đặt ở mạch cấp kiến thức cuối cùng nó cần. Bài 08.7 và 08.8 về một nơ-ron logistic cần mạng Q và hàm mất mát của mạch 2; bài 08.10 về TD nhiều bước khác chính sách dùng mục tiêu theo mạng mục tiêu của mạch 3; bài 08.9 về bước học hằng không có độ chệch khởi tạo cần trung bình trượt của mạch 4. Bài 08.6 là bài tổng hợp đã giải ở cuối mạch 5. (≈ 120 âm tiết)
- **Lý do:** quy tắc mạch tổng kết của học phần (bảng xếp mỗi bài vào mạch, liên kết trình xem). **Mục tiêu:** tất cả. **Liên kết:** ← câu hỏi tự kiểm tra; → tài liệu.
- **Quyết định:** sửa `F05` của dàn ý (08.8 ở mạch 2 theo bài tập đã rà, điều phối viên 2026-12-31; dàn ý 7.2 xếp ở mạch 4; mục 7, lệch 10).

#### `L08-6-06` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`. Mã dàn ý F06.
- **Mặt trang:**
  - `ul`:
    - "V. Mnih và cộng sự, Playing Atari with Deep Reinforcement Learning, NIPS Deep Learning Workshop, 2013."
    - "V. Mnih và cộng sự, Human-level control through deep reinforcement learning, Nature 518, 2015."
    - "R. S. Sutton, A. G. Barto, Reinforcement Learning: An Introduction, ấn bản 2, 2018, §7.3, §9.7, §11.2–11.3, §16.5."
    - "Notebook: DQN trên CartPole, Lunar Lander, Flappy Bird."
  - "**Lưu ý:** Phép cực đại trong mục tiêu DQN có thể làm mục tiêu chệch lên (độ chệch dương)."
- **Số đếm:** ≈ 75 (đo v3, `dem_mat_do_l08.py`, gồm nhãn hình); trần 80.
- **Ghi chú diễn giả:** Bài báo năm 2015 là nguồn của cấu hình Atari, tiền xử lý, kết quả trên 49 trò và phép thử loại bỏ, ở phần Methods và các bảng Extended Data. Bài năm 2013 có lập luận về bộ nhớ phát lại ở trang 4 và 5. Sutton và Barto tóm tắt DQN ở mục 16.5, mạng nhiều tầng ở mục 9.7 và bộ ba bất ổn ở mục 11.3. Notebook cài đặt DQN bằng PyTorch với một hàm huấn luyện cho ba môi trường. (≈ 115 âm tiết)
- **Lý do:** quy tắc mạch tổng kết của học phần (trang cuối, một dòng nối bài sau); yêu cầu tác giả (không nêu tên bài sau trên mặt trang). **Mục tiêu:** —. **Liên kết:** ← bài tập về nhà; → hết.
- **Quyết định:** sửa `F06` của dàn ý (dòng nối không nêu "Bài 09"; mục 7, lệch 9).
Thời lượng mạch 6: 11 phút (tiêu đề và kết quả chính 3, bốn phương pháp 3, vấn đề trung tâm 2, câu hỏi tự kiểm tra 2, bài tập và tài liệu 1).

## 4. Mật độ (NT17, NT-RL-20)

Đo bằng `ra-sb/dem_mat_do_l08.py` của điều phối viên trên bản v3, với các tệp hình đã vẽ lại theo H1–H8 (`hinh/danh-sach.md`, 2026-12-31): chữ trong chuỗi mặt trang, chữ ô bảng, một cho mỗi công thức nội dòng, cộng âm tiết nhãn SVG dài hơn 5 âm tiết. Tiêu đề, công thức hiển thị, `<pre>` và ghi chú diễn giả không tính.

| Nhóm | Trang và số đếm |
|---|---|
| có hình, trần 40 | `L08-1-05` 30, `L08-1-06` 34, `L08-1-07` 35, `L08-1-09` 33, `L08-2-01` 39, `L08-2-02` 35, `L08-2-03` 33, `L08-2-04` 35, `L08-2-07` 32, `L08-2-11` 35, `L08-2-12` 33, `L08-3-01` 39, `L08-3-02` 34, `L08-3-03` 35, `L08-3-04` 39, `L08-3-08` 25, `L08-3-18` 40, `L08-4-01` 39, `L08-4-04` 33, `L08-5-01` 40, `L08-5-02` 40, `L08-5-04` 31 |
| chữ, không hình, trần 40 | `L08-1-02` 35, `L08-1-08` 39, `L08-1-10` 27, `L08-2-05` 39, `L08-2-06` 31, `L08-2-08` 34, `L08-2-09` 28, `L08-2-10` 31, `L08-2-13` 35, `L08-2-14` 39, `L08-3-05` 39, `L08-3-06` 40, `L08-3-09` 35, `L08-3-10` 18, `L08-3-11` 35, `L08-3-12` 39, `L08-3-13` 35, `L08-3-14` 40, `L08-3-15` 35, `L08-3-17` 40, `L08-3-20` 40, `L08-4-02` 35, `L08-4-03` 37, `L08-4-05` 34, `L08-4-06` 40, `L08-5-03` 30, `L08-5-06` 35, `L08-5-08` 34 |
| ý tưởng chứng minh, trần 50 | `L08-3-07` 48, `L08-3-19` 48 |
| trần 80 | `L08-1-03` 64, `L08-1-04` 35, `L08-2-15` 60, `L08-3-16` 64, `L08-3-21` 66, `L08-4-07` 42, `L08-5-05` 75, `L08-5-07` 71, `L08-6-01` 79, `L08-6-02` 78, `L08-6-03` 80, `L08-6-04` 66, `L08-6-05` 35, `L08-6-06` 75 |

- Trung vị 66 trang: 35 (trần deck 35), tính cả nhãn hình hiện có. Không trang nào vượt trần; không nhãn hình nào dài hơn 5 âm tiết được tính.
- Trang ở đúng trần: `L08-3-06`, `L08-3-14`, `L08-3-17`, `L08-3-18`, `L08-3-20`, `L08-4-06`, `L08-5-01`, `L08-5-02`, `L08-6-03`. Người dựng không thêm chữ ở các trang này; chữ thêm khi dựng bù bằng cách bớt ở trang cùng mạch.
- Trung vị đúng trần: 34 trang ≤ 35, trong đó 15 trang ở 35. Chữ thêm ở trang từ 35 trở xuống phải bù ở trang khác.
- Công thức nội dòng còn trên 4 (TB): `L08-3-03` 5, `L08-3-07` 5, `L08-3-18` 6, `L08-3-19` 5, `L08-3-20` 7, `L08-4-01` 5, `L08-4-06` 5 (trần 40–50); `L08-2-15`, `L08-3-21`, `L08-4-07`, `L08-5-05` (bài tập, so sánh, trần 80). Bản v2 có 20 trang như vậy.

## 5. Hình theo trang

Theo deck cuối (ea05aec); hình nhiều lớp ghi đủ tên các lớp.

| Trang | Hình | Rộng (px) | Trạng thái |
|---|---|---:|---|
| `L08-1-04` | `anchor-chain-deck.svg` | 790 | có; sửa nhãn (H3) |
| `L08-1-05` | `representation-three-deck.svg` | 820 | mới (H4) |
| `L08-1-06` | `markov-observation-deck.svg` | 640 | mới (H5) |
| `L08-1-07` | `racing-observation-deck.svg` | 545 | có |
| `L08-1-09` | `atari-pipeline.svg` | 820 | có; sửa nhãn (H3) |
| `L08-1-08` | `rays-vs-qstar-deck.svg` | 545 | mới sau vòng chấm (hiện cùng lời giải) |
| `L08-2-01` | `q-network-deck.svg` | 720 | có; sửa nhãn (H3) |
| `L08-2-02` | `q-network-racing-deck-base.svg`, `q-network-racing-deck-mat.svg`, `q-network-racing-deck-nong.svg` | 720 | có; tách hai nhóm tham số (H3); tách thành lớp |
| `L08-2-03` | `q-network-forms-deck.svg` | 820 | có; vẽ lại hai lần tính (H3) |
| `L08-2-04` | `nested-classes-deck.svg` | 720 | có; đổi nhãn ba khung (H3) |
| `L08-2-05` | `sg-two-paths-deck.svg` | 720 | mới sau vòng chấm |
| `L08-2-07` | `stop-gradient-deck.svg` | 720 | có; thêm mũi tên nét đứt (H3) |
| `L08-2-08` | `online-step-deck.svg` | 720 | mới sau vòng chấm |
| `L08-2-11` | `moving-target-deck.svg` | 720 | có |
| `L08-2-12` | `correlated-drift-deck.svg` | 720 | có; sửa nhãn (H3) |
| `L08-2-13` | `two-sources-deck.svg` | 720 | mới sau vòng chấm |
| `L08-3-01` | `replay-ring-deck.svg` | 720 | có; sửa nhãn, nhóm lô kề nhau (H3) |
| `L08-3-02` | `replay-batches-deck.svg` | 720 | có; sửa nhãn (H3) |
| `L08-3-03` | `target-network-timeline.svg` | 820 | có |
| `L08-3-04` | `fixed-vs-moving-deck-base.svg`, `fixed-vs-moving-deck-l1.svg`, `fixed-vs-moving-deck-l2.svg`, `fixed-vs-moving-deck-l3.svg` | 720 | mới (H7); tách thành lớp |
| `L08-3-08` | `dqn-training-loop.svg` | 800 | có; sửa nhãn (H3) |
| `L08-3-07` | `old-sample-target.svg` | 560 | mới sau vòng chấm |
| `L08-3-18` | `two-state-target-deck.svg` | 600 | mới (H2) |
| `L08-3-19` | `w-chase-target-deck.svg` | 560 | mới sau vòng chấm |
| `L08-4-01` | `optimizer-steps-deck-base.svg`, `optimizer-steps-deck-l1.svg`, `optimizer-steps-deck-l1x2.svg` | 520 | có; hiện dần từng mũi tên (H3); tách thành lớp |
| `L08-4-02` | `rmsprop-bars-deck.svg` | 600 | mới sau vòng chấm |
| `L08-4-04` | `optimizer-steps-deck-base.svg`, `optimizer-steps-deck-l1.svg`, `optimizer-steps-deck-l2.svg`, `optimizer-steps-deck-l3.svg`, `optimizer-steps-deck-l4.svg` | 520 | có; sửa nhãn (H3); tách thành lớp |
| `L08-4-05` | `w-steps-deck.svg` | 520 | mới sau vòng chấm |
| `L08-5-01` | `frame-ambiguity-deck.svg` | 640 | có; sửa nhãn, thêm khung kế (H3) |
| `L08-5-02` | `frame-stack-deck.svg` | 640 | có; thêm hàng phi ví dụ (H3) |
| `L08-5-04` | `stack-shift-deck-base.svg`, `stack-shift-deck-l1.svg`, `stack-shift-deck-l2.svg` | 820 | mới (H8); tách thành lớp |
| `L08-6-01` | `anchor-chain-l6.svg` | 790 | có; sửa nhãn (H1, H3) |
| `L08-6-02` | `special-case-stairs-deck.svg` | 900 | mới sau vòng chấm |

- Độ rộng lấy theo thuộc tính `width` của deck cuối.
- Bảng HTML: `L08-2-10`, `L08-2-13` (thêm hình), `L08-3-09` (ký hiệu), `L08-3-11`, `L08-3-13`–`L08-3-17`, `L08-3-19` (thêm hình), `L08-4-04`, `L08-5-05`, `L08-6-01`, `L08-6-02`, `L08-6-05`.
- Mỗi mạch nội dung có ít nhất một hình (NT29). Số trang có hình trên deck cuối: mạch 1 sáu, mạch 2 mười, mạch 3 tám, mạch 4 bốn (ba tệp), mạch 5 ba, mạch 6 hai.
- Hình của bản cũ không dùng: `correlated-minibatch.svg`, `deadly-triad.svg`, `dqn-computation-graph.svg`, `frame-stack-markov.svg`, `moving-target-step.svg`, `offpolicy-replay.svg`, `optimizer-step.svg`, `q-vector.svg`, `replay-buffer.svg`, `table-vs-dqn.svg` (thay bằng H4), `target-sync-step.svg`, `tensor-contract.svg`, `termination-truncation.svg`, `two-state-shared.svg`, `anchor-chain-l2…l5.svg`. Không xóa tệp (deck cũ còn tham chiếu cho tới khi deck mới thay).

## 6. Số trang và thời lượng

| Mạch | Trang | Phút |
|---|---:|---:|
| 1. Mở đầu | 10 | 12 |
| 2. Mạng Q và hai nguồn bất ổn | 16 | 27 |
| 3. DQN | 22 | 42 |
| 4. Bộ tối ưu thích nghi | 8 | 13 |
| 5. Tiền xử lý quan sát Atari | 9 | 15 |
| 6. Tổng kết | 7 | 11 |
| **Tổng** | **72** | **120** |

72 trang, đúng trần 72 (NT-RL-14). 30 phút còn lại của ba tiết: câu hỏi mỗi mạch, các trang "Bài tập: …" và bài tổng hợp `L08-5-07`, `L08-5-08`.

## 7. Lệch so với dàn ý

1. **Mục tiêu:** năm dòng (NT-RL-13, chốt 6 của điều phối viên, vòng 1) thay bảy dòng của dàn ý 1.3; ghi chú giữ sáu mục tiêu, dòng 3 gộp mục tiêu 3 và 4 của ghi chú (mục 1.3).
2. **Bản thu nhỏ:** dàn ý đặt `anchor-chain-l2…l5.svg` trên trang tiêu đề mạch; NT-RL-18 chỉ cho `h2` và `p.strand-keys`, như deck 04–07. Bỏ bản thu nhỏ (mục 8, điểm 1).
3. **Vấn đề trung tâm và khung chung:** "Vấn đề trung tâm" (A05) dời về cuối mạch 1, sau trang bài toán và ứng dụng (TB33, như deck 04–07); bỏ trang khung chung A10, nội dung của nó nằm ở trang bài toán `L08-1-06` và ghi chú diễn giả `L08-1-10`.
4. **Số trang 66 → 72:** tách câu hỏi mạch 1 khỏi A08 (`L08-1-08`); tách B02 (`L08-2-03`), B04 (`L08-2-06`); thêm `L08-3-07` (ý tưởng chứng minh Mệnh đề 08.9), `L08-3-04` (tách C04, Ví dụ 08.9), `L08-3-05` (mục tiêu DQN, Định nghĩa 08.11), `L08-3-16` (tách C13, phép thử loại bỏ), `L08-3-18` (tách C15, phát biểu Mệnh đề 08.16); gộp C12 với C13 (`L08-3-15`); bỏ A10. Hiệu: +1 −1 ở mạch 1, +2 ở mạch 2, +4 ở mạch 3.
5. **Câu hỏi:** B12 ($\alpha=\tfrac14$, trùng `L08-2-11`) đổi sang $\alpha=\tfrac18$ (`L08-2-14`); C16 ($C=10$, trùng bảng `L08-3-19`) đổi sang $w$ sau bốn cập nhật với $C=2$ (`L08-3-20`); E06 thêm dữ liệu trong ghi chú diễn giả.
6. **Đơn vị Atari:** C11 ghi $3{,}1\cdot10^6$ bước tối ưu và 312 lần đồng bộ; Ví dụ 08.12 của ghi chú cho $T/F=1{,}25\cdot10^7$ bước tối ưu và $1\,250$ lần đồng bộ (`L08-3-14`).
7. **Kết quả 43/49 và 29 trò:** dàn ý đặt ở A06, A09; dời về `L08-3-15` để không nêu đánh giá trước thuật toán (NT-RL-14 bước 8).
8. **Cài đặt:** C10 không khối mã; trang cài đặt dùng bảng việc–tên hàm của ghi chú (`L08-3-13`); D04 (bảng hai cấu hình) gộp vào ghi chú diễn giả của listing `L08-4-03` để tách giới hạn SGD khỏi RMSProp (cổng NT); cỡ tensor ở `L08-5-03`.
9. **Bài sau:** F02 và F06 nêu "Bài 09" và chệch dương của phép cực đại; mặt trang không nêu tên bài sau (`luat-co-dinh.md`); `L08-6-06` có một dòng "**Lưu ý:** Phép cực đại trong mục tiêu DQN có thể làm mục tiêu chệch lên (độ chệch dương)." (chốt 9), theo câu cuối của ghi chú, không số hiệu bài.
10. **Bài 08.8:** dàn ý 7.2 xếp ở mạch 4; theo bài tập đã rà (điều phối viên 2026-12-31) xếp ở mạch 2 (`L08-6-05`, mục 1.3).
11. **Tên thủ tục:** bản v1 đặt tên mới `BƯỚC-TỐI-ƯU`, `TIỀN-XỬ-LÝ`, `CẮT-PHẦN-THƯỞNG`; theo chốt 11 dùng tên hàm của ghi chú: `adam_step` (`L08-4-03`), `stack_frames`, `clip_reward` (`L08-5-03`, `L08-5-04`); các bước cực đại hai khung, kênh độ sáng, thu nhỏ viết thẳng trong listing với chú thích ▷ theo Nhận xét 08.21.
12. **Hình neo cuối bài:** F00 đặt `anchor-chain-l6.svg` trên trang tiêu đề mạch 6; nay ở `L08-6-01` cùng bảng phương pháp có cột "Bảo đảm" (F02, chốt của điều phối viên); kết quả chính và giả thiết sang `L08-6-02` (F01). Cột cuối là "Giới hạn" thay "Điều kiện dừng" vì bốn phương pháp cùng dừng theo $T$.
13. **Thứ tự mạch 1:** Atari → bài toán → xe đua → câu hỏi → ứng dụng (góp ý mạch 1, §6): Định nghĩa 08.1 (A08) đứng trước xe đua (A07), xe đua là phi ví dụ của bài toán; mã `L08-1-06`/`L08-1-07`/`L08-1-08` đổi theo.
14. **Mạch 4:** D01 tách thành `L08-4-01` (giới hạn SGD) và `L08-4-02` (RMSProp); D02–D03 thành `L08-4-03`, `L08-4-04`; D04 gộp (mục 7, lệch 8).
15. **Mạch 5:** E04 thành chạy tay dòng chồng khung và `clip_reward` (`L08-5-04`); phép thử Bellman của Ví dụ 08.15 và bảng E05 gộp thành trang so sánh `L08-5-05` (chốt 3, 4); chồng khung không còn trong danh sách phép đổi bài toán.
16. **Góp ý không áp dụng, kèm lý do:**
    - thêm một lượt chạy tay cập nhật mạng có tầng ẩn (góp ý mạch 2): bị bác ở bảng phân loại; ví dụ duy nhất của mạch là mạng không tầng ẩn (NT23);
    - trang cài đặt riêng cho Q-learning trực tuyến: bị bác ở bảng phân loại;
    - hàng "Adam không hiệu chỉnh" có số trong bảng `L08-4-04` (góp ý cả bài): Bài tập 08.5(c) hỏi đúng số này; mặt trang chỉ nêu "bỏ hiệu chỉnh thì bước Adam đổi" (góp ý mạch 4, §3.5 cũng đề nghị giữ số cho bài tập);
    - hình hai nguồn hành vi cho `L08-3-07` (góp ý mạch 3, §4.3): hình làm trang có trần 40 thay 50, không còn chỗ cho câu giới hạn đồng bộ; câu giới hạn được giữ, hình bỏ;
    - cảnh báo "mạng mục tiêu đã học từ mẫu cũ" trên `L08-3-11` (góp ý mạch 3, §4.3): đặt ở `L08-3-07` (hiện dần 5) và ghi chú diễn giả `L08-3-11`, vì `L08-3-11` ở 35;
    - hình hai nhánh tính toán thay công thức mục tiêu ở `L08-2-05` (góp ý mạch 2, §3.4): trang ở 38, hình mới cộng nhãn; dòng "Trực quan." mới nói đúng ý mục tiêu đứng yên khi lấy đạo hàm; đề xuất vẽ ở vòng sau nếu Codex còn trừ điểm;
    - dải bảy giá trị $	heta_{\mathrm{nh}}$ và hai dấu quyết định trên `correlated-drift-deck.svg` (góp ý mạch 2, §3.7): hình hiện có đã vẽ đường và mốc cắt; giá trị $1{,}15$ và $2{,}02$ lên mặt trang;
    - bộ dãy bóng $4,5,6,5$ và $6,5,4,5$ cho câu hỏi `L08-5-06` (góp ý mạch 5): dữ liệu không có trong ghi chú (P1); mục 8, điểm 10;
    - "chệch–phương sai" và "điểm bất động Bellman" ở `L08-3-15`, `L08-3-17` (góp ý mạch 3, §4.7): ghi chú không có hai ý này ở phần đánh giá DQN (chốt 8); mục 8, điểm 9;
    - nhịp kiểm định 250 000 khung, 135 000 khung trên `L08-3-16` (góp ý cả bài): ghi chú không có các số này (P1); `L08-3-16` giữ "năm trò, $10^7$ khung, ba bước học".
    - (v3) hình hai nhánh tính toán cho `L08-2-05`, `L08-2-08` (góp ý mạch 2 vòng 2, §3.1): hình mới cần nhãn và trang đã ở 39; câu nối "Lan truyền ngược (backpropagation) cần hàm mất mát trên lô" và lượt $\tau_0$ ở `L08-2-06` nói cùng ý; storyboard đóng băng sau vòng này;
    - (v3) lý do mới cho mạch 4 "bước SGD tỉ lệ thang gradient; trên lô này bước thích nghi không giảm $L_B$ hơn SGD" (góp ý mạch 4, §3.1): con số $L_B$ sau một bước không có trong ghi chú (P1); mặt trang giữ động cơ của ghi chú §4 ("một bước học chung"), thêm tên SGD, câu "RMSProp là Adam bỏ hiệu chỉnh" và câu hỏi `L08-4-06` kiểm tính bất biến theo thang (ghi chú §4.1, "Trong thực hành"); mục 8, điểm 14;
    - (v3) vai trò của $m$ trong Adam (góp ý mạch 4, §3.4; cả bài): ghi chú không nêu; mặt trang chỉ nói Adam thêm trung bình trượt $m$; mục 8, điểm 14;
    - (v3) sơ đồ luồng Adam thay cột chữ `L08-4-03`, sơ đồ bộ tối ưu trong dòng xử lý `L08-4-05`, hình ba thanh ở `L08-5-05`, hình đường $w$ theo chu kỳ ở `L08-3-18`, hình `special-cases-l6.svg` ở `L08-6-02` (góp ý mạch 3–6 vòng 2): hình mới chưa vẽ, storyboard đóng băng; ý của từng hình đã lên mặt trang bằng chữ (câu "RMSProp là Adam với $\beta_1=0$", "bộ ba bất ổn còn nguyên", kết luận phép thử Bellman, dòng "Trực quan." của Mệnh đề 08.16, câu trường hợp riêng ở `L08-6-02`);
    - (v3) tên RMSProp "căn trung bình bình phương" trên `L08-4-02`: ghi chú không giải nghĩa tên; giữ ở ghi chú diễn giả (mục 8, điểm 7);
    - (v3) câu "Bốn mẫu liền nhau chỉ đáng khoảng một mẫu độc lập" ở `L08-3-15` và $2/N$ ở `L08-3-14` (góp ý mạch 3, cả bài): chỉ có ở mục Đọc thêm của ghi chú; mục 8, điểm 9 và 16;
    - (v3) "$w=0$ là điểm bất động" ở `L08-3-19` (góp ý cả bài): ghi chú không nêu cho mảnh hai trạng thái; câu cuối giữ "Mỗi lần đồng bộ nhân $w$ với hệ số lớn hơn 1";
    - (v3) câu giải thích độ chệch dương "cực đại của các ước lượng có nhiễu lớn hơn giá trị thật" ở `L08-6-06` (góp ý mạch 6): ghi chú chỉ có một câu ở cuối bài; mặt trang nói "làm mục tiêu chệch lên"; mục 8, điểm 19;
    - (v3) dòng "**Câu hỏi:** Trả lời và nêu kết quả đã dùng." ở `L08-6-04` (góp ý mạch 6): câu là chỉ dẫn cho sinh viên (VP); trang có bốn câu hỏi, câu 3 và 4 mới kiểm giả thiết Markov và giới hạn hội tụ;
    - (v3) "mạng sống (life)" thay "lượt chơi" (góp ý mạch 5): ghi chú viết "mất một lượt chơi"; mặt trang theo ghi chú; mục 8, điểm 18.
17. **Bản v3 (sau vòng 2):** cụm mẫu cũ (`L08-3-06` Mệnh đề 08.9, `L08-3-07` ý tưởng chứng minh) chuyển ra sau mạng mục tiêu và mục tiêu DQN (`L08-3-03`–`L08-3-05`), để $\theta^-$ và "lần đồng bộ" có trước khi dùng (góp ý mạch 3, §4.1); mã trang đổi theo vị trí (cũ 3-05, 3-06, 3-07, 3-03, 3-04 → mới 3-03, 3-04, 3-05, 3-06, 3-07), cấu trúc mạch giữ nguyên. Câu hỏi `L08-5-06` đổi phương án theo dữ liệu câu tự kiểm tra 1 của ghi chú §5.1 để chỉ C đúng. Định nghĩa cắt phần thưởng lên `L08-5-03`, trước listing.

### 7.1 Ánh xạ mã dàn ý → mã trang

A01 `L08-1-01`; A02 `L08-1-02`; A03 `L08-1-03`; A04 `L08-1-04`; A05 `L08-1-10`; A06 `L08-1-05`; A07 `L08-1-07`; A08 `L08-1-06` (câu hỏi tách sang `L08-1-08`); A09 `L08-1-09`; A10 bỏ.
B00 `L08-2-00`; B01 `L08-2-01`; B02 `L08-2-02`, `L08-2-03`; B03 `L08-2-04`; B04 `L08-2-05`, `L08-2-06`; B05 `L08-2-07`; B06 `L08-2-08`; B07 `L08-2-09`; B08 `L08-2-10`; B09 `L08-2-11`; B10 `L08-2-12`; B11 `L08-2-13`; B12 `L08-2-14`; B13 `L08-2-15`.
C00 `L08-3-00`; C01 `L08-3-01`; C02 `L08-3-02`; C03 `L08-3-06`; mới `L08-3-07`; C04 `L08-3-03`, `L08-3-04`; mới `L08-3-05`; C05 `L08-3-08`; C06 `L08-3-09`; C07 `L08-3-10`; C08 `L08-3-11`; C09 `L08-3-12`; C10 `L08-3-13`; C11 `L08-3-14`; C12 và C13 `L08-3-15`; C13 `L08-3-16`; C14 `L08-3-17`; C15 `L08-3-18`, `L08-3-19`; C16 `L08-3-20`; C17 `L08-3-21`.
D00 `L08-4-00`; D01 `L08-4-01`, `L08-4-02`; D02 `L08-4-03`; D03 `L08-4-04`; D04 gộp vào `L08-4-03` (ghi chú diễn giả); D05–D07 `L08-4-05`–`L08-4-07`.
E00–E03 `L08-5-00`–`L08-5-03`; E04 `L08-5-04`, `L08-5-05`; E05 `L08-5-05`; E06–E08 `L08-5-06`–`L08-5-08`.
F00 `L08-6-00`; F01 `L08-6-02`; F02 `L08-6-01`; F03–F06 `L08-6-03`–`L08-6-06`.

## 8. Điểm chưa chắc

1. **Bản thu nhỏ trên trang tiêu đề mạch:** không dùng (chốt 12 của điều phối viên), như deck 04–07.
2. **`data-vai="cai-tien"` cho Q-HỌC-TRỰC-TUYẾN và bộ tối ưu:** theo chốt 13, dùng giá trị của Bài 07 cho thuật toán phụ (`L07-3-04`, `L07-5-02`); deck 07 không dùng "tho". `order_check.py` đòi `y-tuong` trước và `danh-gia` sau listing, không đòi `cai-dat`.
3. **Dòng `1` và `2.1b` ở `L08-5-03`:** ghi chú không nói cách tạo chồng khung đầu lượt; listing ghi "chồng khung của lượt mới", không lấy khung của lượt trước. Đề xuất cho tác giả: thêm một câu vào Nhận xét 08.21.
4. **`L08-3-07` mang `y-tuong-chung-minh` giữa các trang ý tưởng và listing:** `order_check.py` chỉ cấm trang chen giữa listing và chạy tay; người dựng chạy kiểm tra sớm.
5. **Trung vị 35 đúng trần (v3, đo trên hình đã vẽ lại):** 34 trang ≤ 35, 9 trang ở đúng trần (mục 4); người dựng không thêm chữ.
6. **Ký hiệu moment bậc hai $\nu$, $\hat\nu$:** theo ghi chú hiện hành (commit `4813a34`); tên biến của notebook không lên mặt trang.
7. **Tên tiếng Anh RMSProp, Adam:** RMSProp giải nghĩa ở ghi chú diễn giả `L08-4-02` (root mean square propagation), Adam ở mặt trang `L08-4-03` (adaptive moment estimation).
8. **`L08-3-12` (v3):** câu mở là dòng "vì" ("Vì $N=1$, lô là chuyển vừa thu; vì $C=1$, mạng mục tiêu bằng mạng chính trước mỗi bước"), hộp Hệ quả viết "là trường hợp riêng của DQN", hiển thị cho lại $(\tfrac58;-5)$.
9. **Đề xuất cho tác giả (chốt 8):** ghi chú chưa có "chệch–phương sai" của trung bình lô với mẫu tương quan (phần cỡ mẫu hiệu dụng chỉ ở mục Đọc thêm) và "$q_*$ là điểm bất động Bellman tối ưu, DQN không bảo đảm hội tụ tới nó" ở phần đánh giá. Nếu tác giả thêm vào §3.4 của ghi chú, `L08-3-17` nhận một dòng.
10. **Câu hỏi `L08-5-06` (v3):** dùng dữ liệu câu tự kiểm tra 1 của ghi chú §5.1 (hàng 2, 3, 4, 5 và 5, 4, 3, 2); phương án A, B, D đều bỏ thứ tự nên chỉ C đúng. Dãy $4,5,6,5$ / $6,5,4,5$ (góp ý mạch 5) không cần nữa.
11. **`L08-1-06` có hình mới `markov-observation-deck.svg`:** thay bảng bốn hàng để giữ trần 40 với câu Markov đủ nghĩa; nếu người vẽ không kịp, dùng bảng hai hàng "Quan sát", "Markov" và bỏ dòng động lực lên ghi chú diễn giả.

12. **Câu hỏi cho tác giả, vòng 2 (mạch 3):** phản ví dụ mảnh hai trạng thái ($\gamma=\tfrac34$, cách tham số hóa thứ hai) có được ghi thành ngoại lệ của TB25 trong quy ước không?
13. **Câu hỏi cho tác giả, vòng 2 (mạch 3, 4):** có thêm nhãn "Phi ví dụ:" vào danh sách nhãn được phép không? Bản v3 giữ nhãn này ở `L08-1-07`, `L08-3-02`; ở các trang khác phi ví dụ viết thành câu.
14. **Câu hỏi cho tác giả, vòng 2 (mạch 4):** ghi chú §4 có bổ sung (a) một câu: trên lô $\{\tau_1,\tau_3\}$ bước thích nghi không giảm $L_B$ hơn SGD, lợi ích của nó là bất biến theo thang gradient; (b) lý do của trung bình $m$ trong Adam? Sau đó mạch 4 mới đổi động cơ trên mặt trang.
15. **Câu hỏi cho tác giả, vòng 2 (cả bài, mạch 2):** Định nghĩa 08.2 đòi "không qua hàm đặc trưng chọn tay", Hệ quả 08.3 coi $\theta_a^\top x(o)$ với $x$ cố định là mạng Q. Bản v3 viết "mạng Q không tầng ẩn, đầu vào $x(o)$ cố định" ở `L08-2-04`; tác giả có sửa ghi chú theo cùng cách hiểu không?
16. **Câu hỏi cho tác giả, vòng 2 (cả bài):** (a) có đưa một dòng kết quả học của mạng hai nơ-ron ẩn (DQN đạt $\pi_*$) vào ghi chú không; (b) phần định lượng của mục Đọc thêm (cỡ mẫu hiệu dụng, $2/N$) có được dùng trên mặt trang không; (c) "tệp bài tập" ở NT-RL-14 là bài trong ghi chú (08.3–08.5) hay `exercises.md`? `L08-2-15`, `L08-3-21`, `L08-4-07` hiện dùng bài trong ghi chú.
17. **Câu hỏi cho tác giả, vòng 2 (mạch 4, 5):** luật "tiếp theo một mạch cải tiến" đọc là "ít nhất một"? Các bước cực đại hai khung, kênh độ sáng, thu nhỏ, lặp hành động ở `L08-5-03` có được coi là chú thích cài đặt, không phải phần tử mới?
18. **Câu hỏi cho tác giả, vòng 2 (mạch 5):** ghi chú viết "mất một lượt chơi", deck dùng "lượt" cho cả một episode; tác giả chốt "lượt chơi", "mạng sống (life)" hay từ khác cho cả ghi chú và deck?
19. **Câu hỏi cho tác giả, vòng 2 (mạch 6):** (a) khung bảy trang của mạch Tổng kết có cố định không (nếu bảng năm cột ở `L08-6-01` vượt 80 khi dựng); (b) câu giải thích độ chệch dương có bị coi là khái niệm mới ở mạch Tổng kết không?

## 9. Khung khái niệm (NT-RL-19)

| Khái niệm | Tầng | Trang | Ví dụ | Phi ví dụ | Quan hệ | Nguồn liên hệ thực tế |
|---|---|---|---|---|---|---|
| mạng Q | cốt lõi | `L08-2-01`–`L08-2-04` | hai nơ-ron ẩn ReLU biểu diễn đúng $q_*$ (`L08-2-02`); mạng nhận cặp (`L08-2-03`) | mạng giá trị trạng thái (`L08-2-03`) | hàm tuyến tính trên $x$ cố định và bảng $Q$ là mạng không tầng ẩn (`L08-2-04`) | Mnih và cộng sự (2015); notebook |
| hàm mất mát TD với mục tiêu dừng gradient | cốt lõi | `L08-2-05`–`L08-2-07` | $\tau_0$, $\theta=0$: $L_B=2$ (`L08-2-05`) | gradient đầy đủ trên $\tau_2$ (`L08-2-07`) | Q-learning bán gradient là trường hợp riêng $\lvert B\rvert=1$ (`L08-2-06`) | `smooth_l1_loss`, `dqn_loss` của notebook |
| bộ nhớ phát lại | cốt lõi | `L08-3-01`–`L08-3-07` | lô rút đều có mẫu Quá nhiệt của lượt trước (`L08-3-02`) | lấy hai chuyển mới nhất (`L08-3-02`) | $N=1$: Q-learning trực tuyến (`L08-3-12`) | Atari $N=10^6$, $\lvert B\rvert=32$ (`L08-3-14`) |
| mạng mục tiêu | cốt lõi | `L08-3-03`–`L08-3-05`, `L08-3-18` | $\tau_0$ ba lần, $\delta$: $2$, $\tfrac32$, $\tfrac98$ (`L08-3-04`) | mạng nhỏ hơn dùng tính mục tiêu (`L08-3-04`, Ví dụ 08.9) | $C=1$: không có mạng mục tiêu (`L08-3-04`, `L08-3-19`) | Atari $C=10^4$ (`L08-3-14`); phép thử loại bỏ (`L08-3-16`) |
| bộ tối ưu thích nghi | bổ sung | `L08-4-01`–`L08-4-05` | ba bước trên $\{\tau_1,\tau_3\}$ (`L08-4-04`) | chia mọi tọa độ cho cùng một số (`L08-4-02`); Adam bỏ hiệu chỉnh (`L08-4-04`, Bài tập 08.5(c)) | RMSProp là trường hợp riêng của Adam (`L08-4-03`) | RMSProp của Mnih và cộng sự (2015); Adam của notebook (ghi chú diễn giả `L08-4-03`) |
| chồng khung hình | bổ sung | `L08-5-01`–`L08-5-04` | bốn khung theo thứ tự (`L08-5-02`, `L08-5-04`) | ảnh trung bình bốn khung (`L08-5-02` dòng "Trực quan.", hình hàng dưới; `L08-5-06`) | $L=1$: một khung (`L08-5-02`); không bảo đảm Markov | $84\times84\times4$ (Mnih và cộng sự 2015, Methods) |
| cắt phần thưởng | bổ sung | `L08-5-03`–`L08-5-05` | `clip_reward` trên lượt 1 (`L08-5-04`); $q_*$ xe đua thành $(2;2;2;-1)$ (`L08-5-05`) | lấy dấu của cả mục tiêu: phần bootstrap giữ nguyên (`L08-5-04`) | định nghĩa và động cơ `L08-5-03`; đổi bài toán được học, cùng $Z=1$ khi mất một lượt chơi (`L08-5-05`) | Mnih và cộng sự (2015, Methods) |

## Hình cần vẽ

Quy ước chung: nhãn ≤ 5 âm tiết, đặt trên phần tử; nhãn xếp chồng cùng $x$ bị bộ đếm gộp, nên rút chữ chứ không tách dòng; màu theo `\tA`…`\tD` (`\tC` tím `#7B5EA7` cho mục tiêu, $\theta^-$, $w^-$); chữ hình ≥ cỡ tối thiểu của học phần; `role="img"`, `<title>`, `<desc>`. Bảng nhãn dự kiến dùng để đo nằm ở `v2/h3.json` trong thư mục tạm của bài.

- **H1** `anchor-chain-l6.svg` (sửa, `L08-6-01`): bỏ nhãn "Bài 09: chệch cực đại" và mũi tên tới nó; "Điều khiển từ quan sát lớn" thành "Bài toán quan sát lớn"; giữ năm khối và các dòng giới hạn nét đứt.
- **H2** `two-state-target-deck.svg` (mới, `L08-3-18`, hiển thị 600 px): nút $s_1$ ghi "$s_1$: $\hat v=w$", nút $s_2$ ghi "$s_2$: $\hat v=2w$"; mũi tên $s_1\to s_2$ ghi "thưởng 0" và "chỉ cập nhật $s_1$"; mũi tên cập nhật nét đứt quay về $s_1$ ghi "mục tiêu $\gamma\cdot2w^-$" màu `\tC`; dòng dưới "đồng bộ mỗi $C$ bước", mốc "$w^-=w_0$".
- **H3** sửa nhãn và chi tiết của hình có sẵn:
  - `anchor-chain-deck.svg` (`L08-1-04`): "Điều khiển từ quan sát lớn" thành "Bài toán quan sát lớn"; "kết quả, bài tập" thành "kết quả chính".
  - `atari-pipeline.svg` (`L08-1-09`): "tích chập, kết nối đầy đủ" thành "mạng tích chập"; viền đậm ô giá trị lớn nhất.
  - `q-network-deck.svg` (`L08-2-01`): "một lần tính cho mọi hành động" thành "một lần tính", đặt riêng trên kiến trúc nhiều đầu ra.
  - `q-network-racing-deck.svg` (`L08-2-02`): đường bao hai nhóm tham số (hai trọng số vào và hai độ lệch của tầng ẩn; bốn trọng số ra); hiện dần đường truyền của Mát rồi Nóng, làm mờ nhánh có tín hiệu 0.
  - `q-network-forms-deck.svg` (`L08-2-03`): vẽ lại bên trái thành hai lần tính của cùng một mạng nhận cặp, "Mát, chậm" cho $\tfrac{11}4$ và "Mát, nhanh" cho $\tfrac72$, gặp nhau ở "cực đại"; "một số mỗi lần tính" thành "hai lần tính"; bỏ "khi không có mô hình"; bên phải giữ mạng giá trị trạng thái một đầu ra, ghi phi ví dụ.
  - `nested-classes-deck.svg` (`L08-2-04`): ba khung ghi "Mạng Q" (ngoài), "Mạng không tầng ẩn" (giữa), "Bảng Q" (trong); mạng hai nơ-ron ẩn ở vùng ngoài khung giữa; mạng mức nóng ở vùng giữa, ngoài khung bảng; khung trong ghi đầu vào chỉ thị "(1; 0), (0; 1)"; bỏ "có tầng ẩn", "không tầng ẩn", "khung trong: trường hợp riêng".
  - `stop-gradient-deck.svg` (`L08-2-07`): "bán gradient" và "(0; 17/8)" gộp thành một nhãn; "hạ cả mục tiêu" thành "giảm nhánh chậm"; thêm mũi tên nét đứt nằm ngang $(-\tfrac{17}8;0)$ từ đầu mũi tên bán gradient tới đầu mũi tên gradient đầy đủ, ghi "qua mục tiêu"; "sai số TD δ = 17/8" thành "δ = 17/8"; "chuyển (Mát, nhanh, 2, Nóng)" bỏ chữ "chuyển".
  - `correlated-drift-deck.svg` (`L08-2-12`): "ở Nóng: chọn nhanh" thành "Nóng: chọn nhanh"; "số chuyển liền nhau ở Mát" thành "số chuyển ở Mát"; "chuyển (Mát, nhanh, 2, Mát), từ θ = (5/8; −5)" thành "lặp Mát–nhanh–Mát"; thêm dải sáu ô "M" phía trên trục.
  - `replay-ring-deck.svg` (`L08-3-01`): "dung lượng N = 4, sau lượt 1" thành "N = 4"; chú giải "M: Mát, N: Nóng, Q: Quá nhiệt" thành ba nhãn cạnh nhau theo chiều ngang; sáu lô chia hai nhóm bằng viền, ba lô kề nhau $\{\tau_0,\tau_1\}$, $\{\tau_1,\tau_2\}$, $\{\tau_2,\tau_3\}$ chung một kiểu viền, ghi "3/6".
  - `replay-batches-deck.svg` (`L08-3-02`): chú giải tách ba nhãn ngang như trên; "ô tô vàng: mẫu trong lô" thành "mẫu trong lô"; ô đầu ghi "lượt trước".
  - `dqn-training-loop.svg` (`L08-3-08`): "lưu (O, A, R, O′, Z, U)" thành "lưu mẫu"; vẽ hai đầu vào: $(O,A)$ tới mạng trực tuyến, $(R,O′,Z)$ tới mạng mục tiêu.
  - `optimizer-steps-deck.svg` (`L08-4-01`, `L08-4-04`): bỏ "lô hai mẫu, từ θ = 0:", "(N, chậm, 1, M)…", chú giải M/N/Q và "Adam, RMSProp: cùng hướng"; "thích nghi: hai tọa độ bước cùng độ dài" thành "cùng độ dài"; mỗi mũi tên một lớp `fragment` để `L08-4-01` chỉ hiện mũi tên SGD và `L08-4-04` hiện từng mũi tên cùng hàng của nó.
  - `frame-ambiguity-deck.svg` (`L08-5-01`): "ảnh không chứa hướng bay" thành "cùng khung x"; "cùng" thành "cùng qθ(x)"; "hai trạng thái, cùng giá trị" thành "hai trạng thái"; "nét đứt: hướng bay thật" thành "hướng bay ẩn"; thêm cột khung kế với bóng ở ô (4; 3) và (6; 3).
  - `frame-stack-deck.svg` (`L08-5-02`): bỏ "φt = (xt−3, …, xt)", "84 × 84 × 4", "đầu vào DQN" (đã ở mặt trang), giữ "theo thứ tự"; "nét đứt: vị trí cũ" thành "vị trí cũ"; "đủ để biết hướng bay" thành "đủ biết hướng bay"; thêm hàng dưới: cùng bốn khung theo thứ tự ngược và hai ảnh trung bình nối bằng dấu bằng; góc hình ghi "L = 1: một khung".
- **H4** `representation-three-deck.svg` (mới, `L08-1-05`, 820 px): ba cột "Bảng Q", "Hàm tuyến tính", "Mạng Q" cùng nhận "quan sát"; cột 1 ô "vừa cập nhật" tô đậm, hàng "chưa gặp" để trắng; cột 2 khối "đặc trưng chọn trước" có khóa rồi "trọng số học"; cột 3 khối "đặc trưng học được" rồi đầu ra. Thay `table-vs-dqn.svg`.
- **H5** `markov-observation-deck.svg` (mới, `L08-1-06`, 640 px): ô "(Oₜ, Aₜ)" nối tới cụm ba ô "phần thưởng", "quan sát kế", "cờ kết thúc" có nhãn "phân phối"; ô "lịch sử cũ" nối nét đứt bị gạch, ghi "không cần lịch sử".
- **H6** (không dùng; hình hai nguồn hành vi cho `L08-3-07` bị bỏ, mục 7, lệch 16).
- **H7** `fixed-vs-moving-deck.svg` (mới, `L08-3-04`, 720 px): hai ô đồ thị cùng trục "lần cập nhật" và giá trị; ô "trực tuyến": dự đoán $0,\tfrac12,1$, mục tiêu $2,\tfrac52,3$, đoạn "δ = 2" ở cả ba lần; ô "mạng mục tiêu": dự đoán $0,\tfrac12,\tfrac78$, mục tiêu nằm ngang ở 2, đoạn sai số $2,\tfrac32,\tfrac98$; dự đoán nét liền màu `\tD`, mục tiêu nét đứt màu `\tC`; mỗi lần cập nhật một `fragment`.
- **H8** `stack-shift-deck.svg` (mới, `L08-5-04`, 820 px): ba lần hiện: "chồng cũ" bốn khung, bóng ở hàng 2, 3, 4, 5 của cột 3; "khung mới x′" có bóng ở hàng 6 và khung cũ nhất gạch, ghi "bỏ khung cũ nhất"; "chồng mới", bóng ở hàng 3, 4, 5, 6; trục "thời gian".
- **H9** sửa thêm sau vòng 2 (2026-12-31; nhãn ≤ 5 âm tiết, không đổi số đếm):
  - `atari-pipeline.svg` (`L08-1-09`, góp ý Codex mạch 1): "lớn nhất: được chọn" thành "hành động tham lam"; đầu vào vẽ theo thứ tự "khung thô" → khối "tiền xử lý" → bốn khung $84\times84$ theo thời gian (cùng cách vẽ bốn khung của `L08-1-05`, `L08-5-02`).
  - `anchor-chain-deck.svg` (`L08-1-04`, góp ý Codex mạch 1): mũi tên Q-learning trực tuyến → DQN tách hai nhãn: "mẫu liền nhau" chỉ vào "bộ nhớ phát lại", "mục tiêu di động" chỉ vào "mạng mục tiêu".
  - `replay-ring-deck.svg` (`L08-3-01`, góp ý cả bài): cạnh nhóm "3/6" thêm dải nhỏ "trực tuyến: luôn kề" với tỉ lệ 1.
  - `stack-shift-deck.svg` (`L08-5-04`, góp ý mạch 5, ưu tiên 3): thêm dải trên cùng hiện ở lượt bấm 1: bốn khung thô, hai khung cuối tô; mũi tên "cực đại" tới một khung; mũi tên "84 × 84" tới khung $x'$; ngoặc dưới bốn khung thô ghi "một hành động".
  - `frame-ambiguity-deck.svg` (`L08-5-01`): trên mũi tên sang khung kế của hai hàng ghi "cùng hành động".
  - Tùy chọn (không bắt buộc cho G5): `optimizer-steps-deck.svg` lớp RMSProp nối dài nét đứt từ đầu mũi tên Adam, nhãn "chệch về 0"; `frame-stack-deck.svg` nhãn góc "$L=1$: một khung"; `anchor-chain-l6.svg` dải xám "bộ ba còn nguyên" dưới năm khối.
