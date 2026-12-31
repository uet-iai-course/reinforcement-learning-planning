# Storyboard Bài 09: DQN kép và gradient chính sách

- **Deck:** `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` (dựng lại toàn bộ theo NT-RL-14; tên tệp giữ theo chốt dàn ý mục 8; `data-slide-id` cũ bỏ theo NT-RL-15(g)). Storyboard này thay storyboard 2026-10-28 (bảy mạch, 62 trang); bản cũ còn trong lịch sử git.
- **Nguồn nội dung duy nhất:** ghi chú `materials/lec-09/lecture-note.md` (commit `5b56f2c`) (NT3, P1). Số liệu: bảng mục 3 của dàn ý (kiểm độc lập ở `scratchpad/lec09/g1c/kiem-so.md`), số mới của ghi chú (`scratchpad/lec09/so-moi.md`). Số mới của storyboard (không có trong ghi chú) ghi ở mục 8, chờ vai độ chính xác kiểm. Bài tập: 09.1–09.11 ở "Bài tập củng cố" của ghi chú; 09.12–09.16 ở `exercises.md` (số hiệu theo chốt của điều phối viên 2026-12-31: 09.12 = Sutton và Barto 6.13, 09.13 = 13.3, 09.14 = 13.2, 09.15 = 13.1 hành lang ngắn, 09.16 = 13.5). Trang chiếu nêu đề 09.12 (`L09-2-20`), 09.13 (`L09-3-15`), 09.16 (`L09-4-11`) và bài tổng hợp 09.10 có lời giải trên mặt trang (`L09-4-12`, `L09-4-13`).
- **Quy tắc:** NT1–NT34, P1–P11, NT-RL-7–20, TB1–TB33 của `NGUYEN-TAC-HOC-PHAN.md`; `CLAUDE.md` của học phần, mục "Deck structure and content"; yêu cầu chung của tác giả 2026-12-26/27 (bìa không luận điểm, khóa mạch là kiến thức thu được, khung khái niệm NT-RL-19, câu đủ nghĩa NT-RL-20, không mã nội bộ, không huy hiệu số, mọi tên được giải thích ở lần dùng đầu trên mặt trang, nói rõ "trường hợp riêng"). Chữ mặt trang và ghi chú diễn giả viết theo `no-ai-slop`, chế độ Edit.
- **Dàn ý:** `planning/lec-09/outline.md` (G1, commit `63219c5`), với các chốt của điều phối viên (dàn ý mục 8) và các chốt sau rà ghi chú (`scratchpad/lec09/ra/tong-hop-v1.md`). Chỗ lệch dàn ý ở mục 7, bảng mã ở mục 7.1.
- **Phiên bản:** v3, 2026-12-31, sau vòng chấm 2 (báo cáo độ chính xác `scratchpad/lec09/ra-sb/do-chinh-xac-v2.md`, sáu báo cáo `nhan-xet-claude-storyboard-*-2026-12-31-vong2.md`, phân loại `scratchpad/lec09/xu-ly-sb-v2.md`); v2 sau vòng chấm 1 (cổng NT `scratchpad/lec09/ra-sb/cong-nt-v1.md`, sáu báo cáo `…-vong1.md`, phân loại `scratchpad/lec09/xu-ly-sb-v1.md`). Thay đổi so với v1 ở mục "Thay đổi sau vòng 1", so với v2 ở mục cuối "Thay đổi sau vòng 2".
- **Số đếm:** cách đếm của `deck_lint.py` (âm tiết ngoài KaTeX, cộng 1 mỗi công thức nội dòng, cộng mọi âm tiết của nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, chữ trong `<pre>`, số trong ô bảng, ghi chú diễn giả không tính). Số "đo" ở từng mục trang lấy từ `scratchpad/lec09/sb/dem_mat_do_l09.py` (bản của `lec08/ra-sb/dem_mat_do_l08.py` cho mã `L09-…`), tính cả nhãn của hình. Deck dùng bản `-slide.svg` đã vẽ lại trong `img/lec-09/` (nhãn đều ≤ 5 âm tiết) và `j-policies-line.svg`; hai hình của mục "Hình cần vẽ (v2)", `double-q-cross-slide.svg` và `reinforce-loop-slide.svg`, đã có tệp, không nhãn dài; v3 không cần hình mới. Người viết deck đo lại bằng `deck_lint.py` (bài học Bài 05–06: ước lượng bằng mắt thấp hơn 40–55 %). Trần theo NT-RL-20: trang chữ và trang có hình trần 40 (nhắm 30, trang có hình nhắm 20–30); trang "Tính đúng: …", "Ý tưởng chứng minh: …" không hình trần 50; trang mục tiêu, nội dung, "So sánh …", tổng kết, tài liệu và trang "Bài tập: …" không lời giải trần 80; trung vị deck ≤ 34 (chốt C9, chặt hơn mức 35 của NT-RL-20).
- **Quy ước viết mục "Mặt trang":** chuỗi trong ngoặc kép lên mặt trang đúng chữ; ngoặc kép bên trong chuỗi viết “…”. Dòng đầu mỗi trang nội dung là câu nối ≤ 12 chữ (kết quả thừa hưởng, nhu cầu mới), tính vào mật độ. `hộp:` một hộp nhấn; `hiển thị:` công thức hiển thị; `chú giải:` dòng `.formula-legend`; `bảng:` một bảng; `hình:` một tệp SVG trong `img/lec-09/` (hay thư mục ghi rõ) với độ rộng đặt trên trang; `listing:` khối `pre.algo-listing` (thụt một TAB mỗi mức); "(hiện dần k)" là `fragment` với `data-fragment-index="k"`.
- **Số hiệu khối:** theo ghi chú (Định nghĩa 09.1 … Nhận xét 09.25; Ví dụ 09.1 … 09.14; Tình huống 09.1, 09.2). "(Định nghĩa 09.k)" hay "(Mệnh đề 09.k)" tối đa một lần mỗi trang. Số của bài trước chỉ ở dòng "Nhắc lại:", câu "trường hợp riêng" và ghi chú diễn giả.
- **Ví dụ trong một mạch:** NT-RL-14 bước 5–6 đòi mỗi thuật toán một cập nhật tính tay trước listing và một lượt chạy tay sau listing, và NT-RL-19 đòi ví dụ cho mỗi khái niệm; hai quy định này của học phần thắng câu "mỗi mạch đúng một ví dụ" của NT23. Mỗi trang ví dụ vẫn theo NT23: một phép tính mỗi dòng hay mỗi hàng, mọi đại lượng trung gian có trên trang.
- **Nhãn và ô bảng:** "Phi ví dụ:" dùng như trên mặt trang deck 08 (chốt C2); "Câu hỏi:" cho cả hai trang vấn đề trung tâm (C3). Ở trang bảng ("So sánh …", `L09-5-01`, `L09-5-02`), câu đủ nghĩa của NT-RL-20 thắng `CELL6` (ô ≤ 6 âm tiết), trần ký hiệu nội dòng TB11 không áp cho ô bảng, trần chữ 80 (C6).
- **Bước tiến:** mỗi trang nội dung có trường "Bước tiến:" một dòng, nói trang đưa câu hỏi của mạch (mục 2) tiến thêm điều gì (NT29).

## 1. Câu hỏi, bìa, mục tiêu, khung chung

### 1.1 Câu hỏi trung tâm

"Làm thế nào để học khi phép cực đại trên giá trị ước lượng làm mục tiêu chệch lên và làm chính sách đổi hành động đột ngột?" (đoạn mở của ghi chú; dàn ý 1.1). Hộp "Câu hỏi:" ở `L09-1-13`, sau hai hiện tượng mở bài, hai ứng dụng và trang hai bài toán (TB33: trang "Vấn đề trung tâm" đứng sau hiện tượng mở bài, như deck 04–08); nhắc lại ở `L09-5-03` cùng các câu trả lời có điều kiện. Câu trả lời từng mạch chỉ ở ghi chú diễn giả của `L09-1-13` (NT11).

### 1.2 Bìa (NT-RL-8, sửa 2026-12-26)

Bìa không có dòng luận điểm: `h3` "Học tăng cường và lập kế hoạch · Bài 09", `h1` "DQN kép và gradient chính sách" (dàn ý A01; VP-RL-11; deck cuối bỏ phần sau dấu hai chấm, xem review-log G5), tên trường, năm học (khuôn bìa deck 05–08). Ý trung tâm ở trang "Vấn đề trung tâm" và ở ghi chú diễn giả của bìa.

### 1.3 Mục tiêu học tập (NT-RL-13, NT34)

Trang `L09-1-03`: "Sau bài này, sinh viên có thể:" rồi năm dòng (NT-RL-13: 3–5 dòng; mỗi dòng một năng lực định tính, động từ đầu, ≤ 12 âm tiết, không phép tính hay con số; trang đo 64, trần 80 của trang mục tiêu). Ghi chú giữ bảy mục tiêu; dòng 1 gộp mục tiêu 1–2 của ghi chú, dòng 2 là mục tiêu 3 (phần phạm vi bảo đảm của DQN kép trong mục tiêu 7 phục vụ ở `L09-2-14`, `L09-2-18`), dòng 3 là mục tiêu 4, dòng 4 là mục tiêu 5, dòng 5 gộp mục tiêu 6 và phần REINFORCE của mục tiêu 7 (mục 7, lệch 1). Tính âm tiết: "DQN" 3, "Q-learning" 3, "softmax" 2, "gradient" 3, "REINFORCE" 3.

| # | Dòng trên trang | Âm tiết | Trang phục vụ | Bài tập của ghi chú | Bài tập của exercises.md |
|---|---|---:|---|---|---|
| 1 | Giải thích vì sao phép cực đại trên ước lượng chệch lên. | 12 | `L09-1-05`, `L09-1-06`, `L09-2-01`–`L09-2-06` | 09.1, 09.2 | — |
| 2 | Thực hiện DQN kép và Q-learning kép. | 11 | `L09-2-07`–`L09-2-20` | 09.3, 09.4 | 09.12 (Sarsa kỳ vọng kép) |
| 3 | Giải thích chính sách softmax, hàm mục tiêu và hàm điểm. | 12 | `L09-1-08`–`L09-1-11`, `L09-3-01`–`L09-3-08`, `L09-3-14`, `L09-3-15` | 09.5, 09.6, 09.7 | 09.13 (hàm điểm softmax), 09.15 (hành lang ngắn) |
| 4 | Phát biểu và kiểm tra định lý gradient chính sách. | 12 | `L09-3-09`–`L09-3-13` | 09.8 | 09.14 (định lý có chiết khấu) |
| 5 | Thực hiện REINFORCE, đánh giá độ chệch và phương sai. | 12 | `L09-4-01`–`L09-4-13` | 09.9, 09.10, 09.11 | 09.14(c), 09.16 (Bernoulli–logistic) |

- Mỗi dòng có trang sinh viên làm đúng việc của động từ: dòng 1 ở `L09-2-02` (bốn cặp nhiễu ở Mát), `L09-2-04` (chứng minh $\beta\ge0$), `L09-2-05` (ước lượng kép ở Mát); dòng 2 ở `L09-2-07` (một mục tiêu trên $\tau_0$), bảng chạy tay `L09-2-11`, `L09-2-17` và "Câu hỏi:" `L09-2-19`; dòng 3 ở "Câu hỏi:" `L09-1-11` (giải hệ Bellman), `L09-3-02`, `L09-3-04`, `L09-3-07` và "Câu hỏi:" `L09-3-14`; dòng 4 ở `L09-3-10`, `L09-3-11`, bảng ba cách tính `L09-3-13`; dòng 5 ở `L09-4-02`, bảng chạy tay `L09-4-04`, `L09-4-06`–`L09-4-08` (không chệch, ba lượt, bỏ $\gamma^t$), "Câu hỏi:" `L09-4-10` và bài tổng hợp `L09-4-13`.
- Trang khung (bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm, tiêu đề mạch, mạch "Tổng kết") phục vụ cả bài.

### 1.4 Khung lý thuyết chung

- **Bài toán 1** (giữ khung DQN; ghi chú §1.3): đầu vào là các mẫu chuyển $(O_i,A_i,R_i,O'_i,Z_i)$ trong bộ nhớ phát lại cùng mạng trực tuyến $\theta$ và mạng mục tiêu $\theta^-$; đầu ra là một mục tiêu bootstrap không chệch lên khi các giá trị ước lượng có sai số; tác tử không biết $q_*$ và không quan sát được sai số.
- **Bài toán 2** (bỏ hàm giá trị khỏi bước chọn hành động): đầu vào là các lượt do chính $\pi_\theta$ sinh, không có mô hình $p$; đầu ra là $\theta$ cực đại hóa $J(\theta)=\mathbb E_{\pi_\theta}[G_0]$ trong một lớp chính sách khả vi.
- **Đối tượng:** $q_a$, $\widehat Q_a=q_a+\xi_a$, $\beta$; $\widehat Q^A$, $\widehat Q^B$, $a^*$; $\theta$, $\theta^-$, $\mathbf q_\theta(o)$, $y_i$, $q_i$, $\delta_i$, $k_{\mathrm{opt}}$, $C$; $Q_1$, $Q_2$; $\pi_\theta(a\mid s)$, $h(s,a,\theta)$, $x(s,a)$, $\Delta$, $p_{\mathrm M}$, $p_{\mathrm N}$, $\Lambda$; $J(\theta)$, $\psi_\theta(s,a)$, $\zeta$, $p_\theta(\zeta)$, $G_t$, $H_t$, $\nu^\pi_\gamma$; $\widehat g$, $M$.
- **Giả thiết:** (G1)–(G4) của ghi chú §3.4 cho định lý; cận độ dài lượt trong (G3) thay được bằng MDP hữu hạn với $\gamma<1$ (ghi chú sau Định lý 09.20; Sutton và cộng sự 2000), trường hợp của xe đua; Mệnh đề 09.2 cần ước lượng không chệch, Mệnh đề 09.4 cần hai bản độc lập và bản đánh giá không chệch; REINFORCE cần lượt do $\pi_\theta$ hiện tại sinh.
- **Chuỗi định nghĩa → kết quả → phương pháp:** độ chệch của phép cực đại (Định nghĩa 09.1) → $\beta\ge0$ (Mệnh đề 09.2) → ước lượng kép (Định nghĩa 09.3) không chệch lên (Mệnh đề 09.4) → mục tiêu DQN kép (Định nghĩa 09.5), DQN kép (Thuật toán 09.6), mục tiêu DQN là trường hợp riêng khi $\theta^-=\theta$ (Hệ quả 09.7) → Q-learning kép (Thuật toán 09.10) ‖ chính sách tham số hóa (Định nghĩa 09.11), softmax và Gaussian (Định nghĩa 09.12) → $J$ (Định nghĩa 09.13) → hàm điểm (Định nghĩa 09.14, Mệnh đề 09.15, 09.16) → quỹ đạo (Định nghĩa 09.17, Bổ đề 09.18, 09.19) → định lý gradient chính sách (Định lý 09.20, Hệ quả 09.21) → REINFORCE (Thuật toán 09.22) không chệch (Hệ quả 09.23).
- **Giới hạn:** DQN kép không bảo đảm hết chệch lên vì $\theta^-$ là bản sao trễ của $\theta$; bộ ba bất ổn vẫn còn; REINFORCE có phương sai lớn và không dùng lại lượt cũ (dòng nối ở `L09-5-06` nêu giới hạn phương sai và gọi tên "đường cơ sở", không ghi số hiệu bài sau; chốt C4).

### 1.5 Ánh xạ NT-RL-14 (hai bài toán)

| Bước | Bài toán 1: tính chất (chệch của phép cực đại) | DQN kép (mạch 2, vòng đủ) | Q-learning kép (mạch 2, vòng rút gọn) | Bài toán 2: tính chất (chính sách tham số hóa, hàm điểm, định lý) | REINFORCE (mạch 4, vòng đủ) |
|---|---|---|---|---|---|
| 1 bài toán | `L09-1-05` (mục tiêu DQN lấy giá trị của nhanh ở Nóng), `L09-1-12` (hai bài toán) | — | — | `L09-1-08` (tham lam chỉ là luôn chậm, luôn nhanh), `L09-1-12` | — |
| 2 ví dụ | `L09-1-06` (CartPole: $108{,}5>100$) | — | — | `L09-1-09` (hành động tham lam ở Nóng: đồng hạng → nhanh → chậm) | — |
| 3 ứng dụng có nguồn | `L09-1-07` (Atari, notebook) | — | — | `L09-1-10` (AlphaGo, notebook) | — |
| 4 tính chất | `L09-2-01`–`L09-2-06` (độ chệch, $\tfrac5{16}$ và $0$, phi ví dụ, Mệnh đề 09.2, ước lượng kép $\tfrac{53}{16}$, Mệnh đề 09.4) | — | — | `L09-3-01`–`L09-3-13` (chính sách tham số hóa, $J$, sai phân hữu hạn, hàm điểm, quỹ đạo, Định lý 09.20, kiểm số) | — |
| 5a giới hạn có số của công cụ trước (bước 9 của công cụ trước, mở ý tưởng của công cụ mới) | — | `L09-1-05`: mục tiêu DQN của $\tau_0$ lấy $\tfrac{15}{16}$ của nhanh | `L09-2-15`: Q-learning một bảng ở bước 1 dùng chính $Q(\mathrm M,\mathrm{nh})=\tfrac12$ vừa ghi, $y=\tfrac54$ | `L09-3-05`: sai phân hữu hạn cần $d+1$ giá trị $J$, mỗi giá trị nhiều lượt | `L09-3-05` (cùng giới hạn) |
| 5 ý tưởng + cập nhật tính tay | — | `L09-2-07` (một mục tiêu $\tfrac{19}8$), `L09-2-08` (Định nghĩa 09.5), `L09-2-09` (Hệ quả 09.7) | `L09-2-15` (hai bảng, đồng xu) | — | `L09-4-01` (ý tưởng, công thức), `L09-4-02` (lượt 2: $\widehat g=(3;-3)$) |
| 6 listing + chạy tay | — | `L09-2-10`; `L09-2-11` (bước $t=5$, mục tiêu trên lô $\{\tau_2,\tau'_0\}$), `L09-2-12` (cập nhật, hàng DQN cạnh bên) | `L09-2-16` (dòng đổi tô); `L09-2-17` (lượt 1, cột Q-learning một bảng) | — | `L09-4-03`; `L09-4-04` (lượt 1) |
| 7 cài đặt | — | `L09-2-13` | ghi chú diễn giả `L09-2-16` | — | `L09-4-05` |
| 8 đánh giá | — | `L09-2-14` (chi phí, Atari, bản sao trễ), `L09-2-18` (phạm vi, CartPole) | `L09-2-18` (hội tụ, bộ nhớ, chệch xuống) | — | `L09-4-06`–`L09-4-09` (không chệch, phương sai, bỏ $\gamma^t$ và lượt cũ, hội tụ và chi phí) |
| 10 câu hỏi, bài tập | — | `L09-2-19`, `L09-2-20` (Bài tập 09.12) | (chung mạch 2) | `L09-3-14`, `L09-3-15` (Bài tập 09.13) | `L09-4-10`, `L09-4-11` (Bài tập 09.16); tổng hợp `L09-4-12`, `L09-4-13` (Bài tập 09.10) |

- **Vòng đủ** (DQN kép, REINFORCE): ý tưởng với câu "tương tự … nhưng khác ở …" và một cập nhật tính tay → listing thân chính và hàm con trên một trang hai cột → chạy tay hiện dần ngay sau → "Cài đặt" (không khối mã; tên hàm của ghi chú ở dạng `code`) → đánh giá có nguồn và có số.
- **Vòng rút gọn** (Q-learning kép): giới hạn có số của Q-learning một bảng → ý tưởng → listing chỉ tô dòng đổi → chạy tay trên lượt 1, cột Q-learning một bảng cạnh bên → đánh giá chung với phạm vi của DQN kép.
- **Câu nối giữa hai nửa** (đầu mạch 3, câu nối của `L09-3-01`, và câu cuối ghi chú diễn giả `L09-2-20`): "DQN kép sửa mục tiêu, nhưng hành động vẫn chọn bằng phép cực đại." Trên mặt trang `L09-3-01`, dạng ngắn: "Tham lam nhảy khi $\Delta$ đổi dấu."; dạng đủ "Tham lam theo $Q$ đổi hành động đột ngột khi $\Delta$ đổi dấu." ở ghi chú diễn giả của trang đó (trần 40).
- **Quan hệ tổng quát–riêng nói rõ trên mặt trang** (mỗi câu viết "… là trường hợp riêng …"):
  - phép cực đại là trường hợp riêng của ước lượng kép khi bản $B$ trùng bản $A$: `L09-2-06`;
  - mục tiêu DQN là trường hợp riêng của mục tiêu DQN kép khi $\theta^-=\theta$ (Hệ quả 09.7): `L09-2-09` (dòng cuối: bước $t=4$ vừa đồng bộ của Ví dụ 09.6, một trường hợp riêng, không phải phi ví dụ); câu hỏi `L09-2-19` (với $C=1$, hai thuật toán trùng nhau ở mọi bước);
  - softmax với sở thích tuyến tính là trường hợp riêng của chính sách tham số hóa: `L09-3-02`;
  - lượt một bước là trường hợp riêng của định lý gradient chính sách: mặt trang `L09-3-13`.

### 1.6 Màu (NT32)

| Macro | Lớp | Đại lượng | Màu |
|---|---|---|---|
| `\tA` | `term-a` | phần thưởng $R$, $R_i$, $R_{t+1}$, $r$; lợi tức $G_t$ (tổng phần thưởng) | #B15A2B |
| `\tB` | `term-b` | $\gamma$ | #1565C0 |
| `\tC` | `term-c` | mục tiêu $y$, $y_i$; tham số mạng mục tiêu $\theta^-$ khi viết riêng; chỉ số $B$ của bản đánh giá, $\widehat Q^{\tC B}$ (vai của $\theta^-$ trong DQN kép) | #7B5EA7 |
| `\tD` | `term-d` | giá trị $Q_\theta$, $\mathbf q_\theta$, dự đoán $q$, $q_i$, $q_*$, $q_\pi$, ước lượng $\widehat Q_a$ | #00796B |

- Màu khớp Bài 08 và bộ hình (`scratchpad/lec09/hinh/danh-sach.md`: phần thưởng và $G_t$ nâu #B15A2B, $\gamma$ xanh #1565C0, mạng mục tiêu tím #7B5EA7, giá trị #00796B, nền ô đổi #FFE9A8).
- $\theta$, $\alpha$, $\beta$, $\delta_i$, $\psi$, $\pi_\theta$, $J$, $\Delta$, $\widehat g$ không tô; chúng được đánh dấu bằng `\underbrace` và dòng chú giải. Hàng "hàm điểm" của `trajectory-factors-slide.svg` tô xám đậm #455A64, màu trung tính ngoài bốn màu `\tA`–`\tD` (chốt C10). Trong `double-estimator-mat-slide.svg` và `ddqn-example-slide.svg`, tím #7B5EA7 đánh dấu bản đánh giá (bản $B$, mạng mục tiêu $\theta^-$); công thức viết $\tD{\widehat Q^{\tC B}}$ và $\tD{Q_{\tC{\theta^-}}}$: giá trị lục lam, chỉ số của bản đánh giá tím. Màu không bao giờ là kênh duy nhất (hình có thêm nhãn "bản B", "mạng mục tiêu").
- Trong mục tiêu, $\tfrac12$ là $\gamma$ (xanh); trong quy tắc cập nhật, $\tfrac14$ là $\alpha$ (đen), $\tfrac18=\alpha/\lvert B\rvert$ (đen).
- KaTeX: không `\tag`, không chữ Việt trong `\text{}` (NT26); trạng thái và hành động chữ đứng: $\mathrm M$, $\mathrm N$, $\mathrm Q$, $\mathrm{ch}$, $\mathrm{nh}$, $\theta_{\mathrm{ch}}$, $\theta_{\mathrm{nh}}$, $k_{\mathrm{opt}}$, $p_{\mathrm M}$, $p_{\mathrm N}$. Chỉ số "kép" của $y$ viết trên mặt trang bằng chữ ngoài công thức ("mục tiêu DQN kép $y$"), không viết $y^{\text{kép}}$.

### 1.7 Công thức trung tâm mỗi mạch (NT31, NT32)

| Mạch | Công thức | Số hạng có nhãn | Dòng thay số (ví dụ của mạch) | Trang |
|---|---|---|---|---|
| 1 | $\tC{y}=\tA R+\tB\gamma(1-Z)\max_{a'}\tD{Q_{\tC{\theta^-}}(O',a')}$ ("Nhắc lại:") | (1) phần thưởng; (2) cực đại trên mạng mục tiêu | $\tau_0$: $\tC y=\tA2+\tB{\tfrac12}\max(\tfrac34;\tfrac{15}{16})=\tfrac{79}{32}$ | `L09-1-05` |
| 2 | $\beta=\underbrace{\mathbb E\bigl[\max_a\tD{\widehat Q_a}\bigr]}_{(1)}-\underbrace{\max_a\tD{q_a}}_{(2)}$ | (1) trung bình của cực đại báo về; (2) cực đại đúng | Mát: $\beta_{\mathrm M}=\tfrac{61}{16}-\tfrac72=\tfrac5{16}$; Nóng: $\beta_{\mathrm N}=0$ (hiển thị ở `L09-2-02`) | `L09-2-01` (dòng "Trực quan."), `L09-2-02` |
| 2 | $\tC{y_i}=\underbrace{\tA{R_i}}_{(1)}+\tB\gamma\underbrace{(1-Z_i)}_{(2)}\underbrace{\tD{Q_{\tC{\theta^-}}(O'_i,a^*_i)}}_{(3)}$, $a^*_i=\arg\max_{a'}\tD{Q_\theta(O'_i,a')}$ | (1) phần thưởng; (2) mặt nạ kết thúc; (3) mục tiêu đánh giá $a^*_i$ | $\tau_0$: $a^*=\mathrm{ch}$, $\tC y=\tA2+\tB{\tfrac12}\cdot\tfrac34=\tfrac{19}8$ | `L09-2-08` |
| 3 | $\psi_\theta(s,a)=\underbrace{x(s,a)}_{(1)}-\underbrace{\textstyle\sum_b\pi_\theta(b\mid s)\,x(s,b)}_{(2)}$ | (1) đặc trưng của hành động đã làm; (2) đặc trưng trung bình theo chính sách | Mát, $\theta=0$: $(0;1)-(\tfrac12;\tfrac12)=(-\tfrac12;\tfrac12)$ | `L09-3-07` |
| 3 | $\nabla J(\theta)=\mathbb E_{\pi_\theta}\Bigl[\sum_t\underbrace{\tB\gamma^t}_{(1)}\underbrace{\tA{G_t}}_{(2)}\underbrace{\psi_\theta(S_t,A_t)}_{(3)}\Bigr]$ | (1) chiết khấu; (2) lợi tức sau $A_t$; (3) hàm điểm | $\tau_0$ của lượt 1: $\tA{G_0}=\tfrac74$, $\tfrac74(-\tfrac12;\tfrac12)=(-\tfrac78;\tfrac78)$ | `L09-3-10` (dòng "Trực quan." ở `L09-3-13`) |
| 4 | $\theta\leftarrow\theta+\alpha\,\widehat g$, $\widehat g=\sum_t\underbrace{\tB\gamma^t\tA{G_t}}_{(1)}\,\underbrace{\psi_\theta(S_t,A_t)}_{(2)}$ | (1) lợi tức chiết khấu từ bước $t$; (2) hàm điểm, hướng tăng xác suất của $A_t$ | lượt 2: $\widehat g=(3;-3)$, $\theta=\tfrac14(3;-3)=(\tfrac34;-\tfrac34)$ | `L09-4-01`, `L09-4-02` (dòng "Trực quan.") |

- Mỗi trang có công thức trung tâm có một dòng "Trực quan." (NT31), trừ `L09-3-10`: dòng "Trực quan." của định lý ở `L09-3-13`, ngay sau trang ý tưởng chứng minh và trang dạng phân bố chiếm dụng, vì trang định lý đã đủ trần với giả thiết (mục 7, lệch 9).
- Mỗi kết quả chính có dòng "vì" hay trang "Ý tưởng chứng minh"/"Tính đúng" ngay sau: Mệnh đề 09.2 (`L09-2-04`, dòng "vì"), Mệnh đề 09.4 (`L09-2-06`, chuỗi đẳng thức), Hệ quả 09.7 (`L09-2-09`, dòng "vì"), Mệnh đề 09.15 (`L09-3-07`, dòng "vì"), Mệnh đề 09.16 (`L09-3-08`, dòng "vì"), Bổ đề 09.18 (`L09-3-09`, dòng "vì"), Định lý 09.20 (`L09-3-11` "Ý tưởng chứng minh"), Hệ quả 09.23 (`L09-4-06`, dòng "vì").

### 1.8 Ký hiệu và thuật ngữ

- Ký hiệu theo Bảng ký hiệu của ghi chú. Vector viết $(a;b)$. Trên xe đua: $\theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ ở cả hai vai (mạng Q ở mạch 1–2, chính sách ở mạch 3–4; hai vai không cùng công thức), $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$, $p_{\mathrm M}=\Lambda(\Delta)$, $p_{\mathrm N}=\Lambda(2\Delta)$; nhiễu $\xi_a$; logistic $\Lambda$; quỹ đạo $\zeta$; chuyển đầu của lượt 2 là $\tau'_0=(\mathrm M,\mathrm{ch},1,\mathrm M)$.
- Tên được giải thích ở lần dùng đầu trên mặt trang:
  - Mát (M), Nóng (N), Quá nhiệt (Q), chậm (ch), nhanh (nh), $\gamma$, mức nóng $o$, lượt 1 với $\tau_0,\dots,\tau_3$, lượt 2 với $\tau'_0$, $\theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$: `L09-1-02`;
  - DQN "mạng Q sâu (deep Q-network, DQN)": `L09-1-02`; mạng trực tuyến $\theta$, mạng mục tiêu $\theta^-$ (chép $\theta$ ở lần đồng bộ trước, sau bước 3): hàng bảng `L09-1-05`; $Z$, $O'$: chú giải "Nhắc lại:" `L09-1-05`; giá trị đúng $q_*$: bảng `L09-1-05`; $v_*$: ô bảng `L09-2-07`;
  - $\Delta$: `L09-1-08`; vector giá trị $\mathbf q_\theta(o)$: đầu cột bảng `L09-1-09`; $J$ "lợi tức kỳ vọng từ Mát": bảng `L09-1-08`; $\pi_*$ "chính sách tối ưu": bảng `L09-1-08`; CartPole: `L09-1-06`;
  - $q_a$, $\widehat Q_a$, nhiễu $\xi_a$, tập hành động $\mathcal A$, $\beta$: `L09-2-01`; $c$, $d$: ghi chú diễn giả `L09-2-03` (công thức độ lớn ở ghi chú diễn giả, chốt cổng NT); $\widehat Q^A$, $\widehat Q^B$, $a^*$: `L09-2-05`; ba thành phần của bộ ba bất ổn (xấp xỉ hàm, bootstrap, học khác chính sách): ô bảng `L09-2-18`, tên "bộ ba bất ổn" chỉ ở ghi chú diễn giả;
  - $a^*_i$: `L09-2-08`; $N$, $N_{\mathrm{start}}$, $F$, $C$, $k_{\mathrm{opt}}$, $U$: chú thích `▷` của listing `L09-2-10`; bước học $\alpha$, $\lvert B\rvert$, $N=4$, $C=2$ của ví dụ: dòng "Nhắc lại:" `L09-2-11`; $Q_1$, $Q_2$: `L09-2-15`; $Q_u$, $Q_e$, số lượt $K$, số bước tối đa $L$: `L09-2-16` (Q-learning kép không dùng chữ $M$; $M$ chỉ là số lượt của REINFORCE);
  - $\pi_\theta$, $\theta$ là tham số của chính sách: `L09-3-01` (đổi vai so với mạch 2); $h$, $x(s,a)$ (hai đặc trưng viết ra, không dùng $e_a$ trên mặt trang), $\Lambda$: `L09-3-02`; $\mu_\theta$, $\sigma$, $\varepsilon$: `L09-3-03`; $J(\theta)$, $G_0$: `L09-3-04`; $\epsilon$, $e_k$, $d$: `L09-3-05`; $\psi_\theta$: `L09-3-06`; $c$ (hệ số không phụ thuộc hành động): `L09-3-08`; $\zeta$, $\mu_0$, $p_\theta(\zeta)$, $\psi_t$: `L09-3-09`; $G_t$: `L09-3-10`; $H_t$, $G_{<t}$: `L09-3-11`; $\nu^\pi_\gamma$, $q_\pi$: `L09-3-12`; "hành lang ngắn": `L09-3-15`;
  - $\widehat g$: `L09-4-01`; $M$ (số lượt): `L09-4-03`; $\pi_0$ (chính sách tại $\theta=0$), "lượt ngắn": `L09-4-07`; $T$ (số bước của lượt): `L09-4-09`.
- Thuật ngữ (VP-RL-11): tiếng Việt trước, tiếng Anh trong ngoặc ở lần đầu trên trang nội dung: DQN kép (Double DQN) `L09-1-07`; độ chệch của phép cực đại (maximization bias) `L09-2-01`; ước lượng kép (double estimator) `L09-2-05`; Q-learning kép (Double Q-learning) `L09-2-15`; chính sách tham số hóa (parameterized policy) `L09-3-01`; sở thích hành động (action preference) `L09-3-02`; hàm mục tiêu (objective) `L09-3-04`; sai phân hữu hạn (finite differences) `L09-3-05`; hàm điểm (score function) `L09-3-06`; mẹo tỉ số khả năng (likelihood-ratio trick) `L09-3-11`; phân bố chiếm dụng chiết khấu (discounted state-occupancy distribution) `L09-3-12`; hàm mất mát thay thế (surrogate loss) `L09-4-05`.
- Tên thủ tục viết hoa theo ghi chú: DQN-KÉP, MỤC-TIÊU-DQN-KÉP, CHỌN-ε-THAM-LAM, LƯU-MẪU, RÚT-LÔ, BƯỚC-GRADIENT, ĐỒNG-BỘ (Thuật toán 09.6); CẬP-NHẬT-KÉP (Thuật toán 09.10); REINFORCE, SINH-LƯỢT, TÍNH-LỢI-TỨC, HÀM-ĐIỂM, CẬP-NHẬT-CHÍNH-SÁCH (Thuật toán 09.22).
- Tên hàm Python (ghi chú §2.3, §2.5, §4.2, Nhận xét 09.8, 09.24): `double_dqn_target`, `train_double_dqn`, `double_q_update`, `softmax_policy`, `score_softmax`, `compute_returns`, `reinforce_grad`, `sample_action`, `generate_episode`, `policy_update`, `train_reinforce`; notebook: `dqn_loss(..., double=False)`, `reinforce_loss`, `torch.no_grad()`, `argmax`, `gather`.

### 1.9 Câu hỏi mỗi mạch và hiểu nhầm (NT33, TB22)

| Mạch | Trang | Câu hỏi | Đáp án đúng | Phương án sai ↔ hiểu nhầm |
|---|---|---|---|---|
| 1 | `L09-1-11` | Trên cùng đặc trưng, chính sách chọn nhanh với xác suất $\tfrac14$ ở Mát, $\tfrac1{10}$ ở Nóng: $J$ so với $2$ của luôn chậm? | C. $J>2$: $\tfrac{308}{135}\approx2{,}28$ | A. $J<2$ ↔ nghĩ trộn hai hành động chỉ cho một giá trị nằm giữa hai chính sách tham lam, $-\tfrac23$ và $2$; B. $J=2$ ↔ nghĩ chính sách gần như luôn chậm ($\tfrac34$ ở Mát, $\tfrac9{10}$ ở Nóng) nên có giá trị của luôn chậm. Ghi chú diễn giả thêm hiểu nhầm nền của cả hai: chuyển kết quả "MDP hữu hạn luôn có chính sách tối ưu tất định" sang một lớp bị đặc trưng giới hạn (Sutton và Barto tr. 323 nói ngược lại khi xấp xỉ hàm); phương án "không so được" của dàn ý ở ghi chú diễn giả |
| 2 | `L09-2-19` | Với $C=1$ (đồng bộ sau mỗi bước tối ưu), DQN kép và DQN có cho cùng $\theta$ sau bước $t=5$ của Ví dụ 09.6? (câu tự kiểm tra 2 của ghi chú §2) | A. có | B. không ↔ đọc "giảm đánh giá cao" thành "luôn hạ mục tiêu" (lời giải trên mặt trang bác B); C. chỉ khi $Z=1$ ↔ nghĩ dấu bằng của Hệ quả 09.7 chỉ xảy ra khi mẫu kết thúc |
| 3 | `L09-3-14` | Tại $\theta=(0;-\ln3)$, $\psi_\theta(\mathrm M,\mathrm{nh})$ bằng? | B. $(-\tfrac34;\tfrac34)$ | A. $(0;1)$ ↔ quên trừ đặc trưng trung bình; C. $(-\tfrac14;\tfrac14)$ ↔ đổi chỗ hai xác suất: gán $\tfrac14$ cho đặc trưng của chậm, $\tfrac34$ cho đặc trưng của nhanh, $(0;1)-\bigl(\tfrac14(1;0)+\tfrac34(0;1)\bigr)$; D. $(\tfrac34;-\tfrac34)$ ↔ trừ ngược chiều |
| 4 | `L09-4-10` | $\Delta=-\tfrac32$ đã qua đỉnh ($\Delta\approx-1{,}27$, nêu ở ghi chú diễn giả). Bước REINFORCE trên lượt 2 ($\alpha=\tfrac14$) làm $J$ tăng hay giảm? | B. giảm (bài tổng hợp `L09-4-13` cho $2{,}2792\to2{,}0230$) | A. tăng, vì không chệch ↔ nhầm kỳ vọng với từng lượt (lời giải trên mặt trang bác A); C. không đổi ↔ nghĩ gần điểm dừng thì bước bằng không, trong khi $\widehat g$ của một lượt khác $\nabla J$. Ba phương án, khớp mặt trang (v3 bỏ phương án "tăng, vì $\alpha$ đủ nhỏ" của v2) |

- Mỗi câu đứng sau ý chính cuối của mạch (NT33, TB22), trước trang "Bài tập: …". Đáp án đúng không in ở trang trước: `L09-1-11` cần giải hệ Bellman; `L09-2-19` cần áp Hệ quả 09.7 ở mọi bước rồi quy nạp; `L09-3-14` cần tính hàm điểm tại một $\theta$ mới; `L09-4-10` cần suy chiều của bước từ dấu các đóng góp, trước khi bài tổng hợp tính số. Lời giải trên mặt trang (fragment) nêu đáp án và bác phương án nhiễu hấp dẫn nhất; lý do của từng phương án còn lại ở ghi chú diễn giả. Bảng hay hình lời giải là fragment hiện cùng "Lời giải:".
- Câu hỏi mạch 1 đứng sau hai ví dụ và hai ứng dụng, trước trang hai bài toán: đáp án của nó là lý do của bài toán 2.
- Cách hỏi trên lớp (giơ tay theo phương án, thời gian chờ) chỉ ghi ở đây, không trong ghi chú diễn giả (VP5, VP8): mỗi câu hỏi khoảng 2 phút, người học chọn trước khi hiện lời giải.

### 1.10 Quy ước markup (`order_check.py`)

- Mạch 1 `data-mach="mo-dau"`; mạch 2 `data-mach="chinh" data-bai-toan="1"`; mạch 3 và mạch 4 `data-mach="chinh" data-bai-toan="2"`; mạch 5 `data-mach="tong-ket"`.
- Bài toán 1: `bai-toan` `L09-1-05`, `vi-du` `L09-1-06`, `ung-dung` `L09-1-07` (ba trang mang `data-bai-toan="1"`), `tinh-chat` đầu tiên `L09-2-01`. Bài toán 2: `bai-toan` `L09-1-08`, `vi-du` `L09-1-09`, `ung-dung` `L09-1-10` (mang `data-bai-toan="2"`), `tinh-chat` đầu tiên `L09-3-01`. Trang `L09-1-12` (hai bài toán) `data-buoc="bai-toan"` không có `data-bai-toan`. Thứ tự lần đầu bai-toan → vi-du → ung-dung → tinh-chat đúng cho cả hai.
- `data-thuat-toan` và `data-vai`:
  - `dqn-kep` (`L09-2-07`–`L09-2-14`), `data-vai="chinh"` ở `L09-2-10`: `y-tuong` `L09-2-07`, `L09-2-08`; `tinh-chat` `L09-2-09`; `chay-tay` `L09-2-11` (có `.fragment`) ngay sau listing; `cai-dat` `L09-2-13`; `danh-gia` `L09-2-14`;
  - `q-learning-kep` (`L09-2-15`–`L09-2-18`), `data-vai="phu"` ở `L09-2-16`: `y-tuong` `L09-2-15`, `chay-tay` `L09-2-17` ngay sau listing, `danh-gia` `L09-2-18`; bảng `L09-2-18` đánh giá cả DQN kép (ô "Có bảo đảm", "Không có bảo đảm"), nhưng một trang chỉ mang một `data-thuat-toan`, nên `danh-gia` của `dqn-kep` vẫn là `L09-2-14`;
  - `reinforce` (`L09-4-01`–`L09-4-13`), `data-vai="chinh"` ở `L09-4-03`: `y-tuong` `L09-4-01`, `L09-4-02`; `chay-tay` `L09-4-04` ngay sau listing; `cai-dat` `L09-4-05`; `danh-gia` `L09-4-06`–`L09-4-09`.
- Mỗi mạch `chinh` có `cau-hoi` và `bai-tap`: `L09-2-19`/`L09-2-20`, `L09-3-14`/`L09-3-15`, `L09-4-10`/`L09-4-11`, `L09-4-12`, `L09-4-13`. Ghi chú diễn giả của `L09-1-07`, `L09-1-10` có năm và "Nguồn".
- Trang tiêu đề mạch: `section.strand-title`, `data-buoc="tieu-de-mach"`, `id="mach-k"`, `data-slide-id="L09-k-00"`; `h2` gồm `span.strand-number` và tên; `p.strand-keys strand-keys-list` với ≤ 5 `span.key`; không dòng dẫn, không hình (NT-RL-18).
- Listing: `div.algo-listing-cols code-left`, `pre.algo-listing` > `code.hljs.nohighlight[data-noescape data-trim]`, `span.algo-name`, `span.line-changed`, `span.algo-comment`, một TAB mỗi mức; ≤ 14 dòng mỗi cột, ≤ 20 dòng mỗi thủ tục. Bảng chạy tay: `table.trace.calc`, hàng `tr.trace-step.fragment[data-fragment-index]`, ô đổi `td.trace-cell-changed`.

### 1.11 Sơ đồ neo

`anchor-max-deck-slide.svg` (1000×650, nhãn ≤ 5 âm tiết; đặt rộng 820 px ở `L09-1-04`, 700 px ở `L09-5-03`; deck cuối thay bằng hai SVG nội tuyến, xem quyết định dưới): khối chung "cực đại trên ước lượng"; nhánh trái "bài toán 1: mục tiêu chệch lên" → "thuật toán chính: DQN kép, tách chọn, đánh giá"; nhánh phải "bài toán 2: chính sách đổi đột ngột" → "khái niệm: chính sách tham số hóa" → "tính chất: định lý gradient chính sách" → "thuật toán chính: REINFORCE, lấy mẫu lượt"; hai nhánh gặp ở "Tổng kết". Dùng ở `L09-1-04` (Nội dung, cạnh danh sách năm mạch) và `L09-5-03` (Vấn đề trung tâm, nhắc lại, hình định tính TB32). Hình không có khối Q-learning kép: Q-learning kép là vòng rút gọn trong mạch 2, và danh sách mạch ở `L09-1-04` gọi tên mạch 2 đủ. Các bản tô `anchor-max-l2`, `-l3`, `-l4` không dùng: trang tiêu đề mạch theo NT-RL-18 không có hình (như Bài 08; mục 7, lệch 2).

Quyết định: sửa — deck cuối dùng hình neo nội tuyến ngang (SVG trong trang): `L09-1-04` 978×212, nhánh 1 có thêm khối ước lượng kép và Q-learning kép; `L09-5-03` 1176×244, thêm hai giới hạn mở nét đứt và mũi tên nét đứt từ giới hạn của nhánh 1 sang bài toán 2; `anchor-max-deck-slide.svg` không còn dùng, xem review-log G5.

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề | Câu hỏi của mạch (NT13) | Chức năng | Đầu vào | Đầu ra | Đóng góp | Phút |
|---|---|---|---|---|---|---|---|---:|
| 1. Mở đầu | `mo-dau` | không (bìa) | Phép cực đại trên giá trị ước lượng gây hại ở đâu trong DQN? | hai hiện tượng của phép cực đại, hai ứng dụng, hai bài toán, câu hỏi trung tâm | DQN và Ví dụ 08.11 (Bài 08); đặc trưng mức nóng (Bài 07) | mục tiêu $\tfrac{79}{32}$ lấy giá trị của nhanh; tham lam chỉ đạt $J\le2$; chính sách ngẫu nhiên đạt $\tfrac{308}{135}$ | đặt hai bài toán | 14 |
| 2. Chệch dương của phép cực đại và DQN kép | `chinh` (bài toán 1) | `L09-2-00` | Mục tiêu bootstrap nào không chệch lên khi giá trị ước lượng có sai số, và DQN kép đạt điều đó tới đâu? | tính chất có số, DQN kép vòng đủ, Q-learning kép vòng rút gọn | mục tiêu DQN, $\theta$, $\theta^-$ cuối lượt 1 | $\beta\ge0$; ước lượng kép; mục tiêu DQN kép, chạy tay; phạm vi | giải bài toán 1 | 37 |
| 3. Chính sách tham số hóa và định lý gradient chính sách | `chinh` (bài toán 2) | `L09-3-00` | Viết $\nabla J$ thế nào để ước lượng được từ một lượt, không cần mô hình $p$? | tính chất của bài toán 2 | lớp tham lam bị giới hạn, chính sách $\tfrac{308}{135}$ | softmax, $J$, hàm điểm, $\nabla J=\mathbb E[\sum_t\gamma^tG_t\psi_t]$ | công cụ cho mạch 4 | 32 |
| 4. Học trực tiếp chính sách: REINFORCE | `chinh` (bài toán 2) | `L09-4-00` | Một lượt cho bước tăng gradient nào, và bước đó chệch, dao động, tốn kém bao nhiêu? | thuật toán chính vòng đủ, bài tổng hợp | định lý gradient chính sách | REINFORCE, không chệch, phương sai lớn; $J\approx2{,}24>2$ sau $1\,000$ lượt | giải bài toán 2 | 27 |
| 5. Tổng kết | `tong-ket` | `L09-5-00` | Mỗi cách sửa phép cực đại đúng dưới giả thiết nào, và còn giới hạn gì? | kết quả, phương pháp và giới hạn, trả lời câu hỏi trung tâm, bài tập về nhà | cả bài | giới hạn phương sai, tên "đường cơ sở" | đóng bài | 10 |
| **Tổng** | | | | | | | | **120** |

## 3. Từng trang

### Mạch 1. Mở đầu

- **Dòng dẫn (cho người viết, không lên trang):** phép cực đại trên giá trị ước lượng làm hai việc trong DQN, và mỗi việc gây một hiện tượng có số trên xe đua.
- **Câu chuyện:** Cuối lượt 1 của Ví dụ 08.11, mục tiêu DQN của $\tau_0$ bằng $\tfrac{79}{32}$ vì mạng mục tiêu báo $\tfrac{15}{16}$ cho nhanh ở Nóng, trong khi $q_*(\mathrm N,\mathrm{nh})=-10$; trên CartPole, giá trị mạng báo vượt cận $100$ của mọi lợi tức. Ở bước chọn hành động, đặc trưng mức nóng chỉ cho hai chính sách tham lam, $J=2$ và $J=-\tfrac23$, và hành động tham lam ở Nóng đổi hẳn khi $\theta$ đổi ít. Một chính sách ngẫu nhiên trên cùng đặc trưng đạt $\tfrac{308}{135}>2$ ("Câu hỏi:"). Hai hiện tượng cho hai bài toán: mục tiêu không chệch lên, và học trực tiếp một chính sách khả vi.
- **Thứ tự trên deck:** 1-01 → 1-04, 1-12, 1-05 → 1-11, 1-13 (deck cuối: hai bài toán ngay sau nội dung, rồi NT-RL-14 bước 1–3 cho cả hai bài toán, câu hỏi, vấn đề trung tâm).
- **Quyết định:** sửa — `L09-1-12` dời lên sau `L09-1-04` khi sửa deck v1, mạch 1 vẫn 13 trang, xem review-log G5.

#### `L09-1-01` DQN kép và gradient chính sách
- **Dữ liệu:** `data-buoc="bia"`. Mã dàn ý A01.
- **Mặt trang:** `h3` "Học tăng cường và lập kế hoạch · Bài 09"; `h1` như tiêu đề; tên trường; năm học 2026–2027. Không dòng luận điểm (NT-RL-8).
- **Số đếm:** không đếm.
- **Ghi chú diễn giả:** Bài trước dựng DQN: mạng Q học từ bộ nhớ phát lại, mục tiêu tính bằng mạng mục tiêu. Bài này xét phép cực đại trên giá trị ước lượng, có mặt ở hai chỗ của DQN. Ở mục tiêu, nó làm giá trị chệch lên; DQN kép tách việc chọn hành động khỏi việc đánh giá hành động đó. Ở bước chọn hành động, nó làm chính sách nhảy bậc; gradient chính sách học trực tiếp một phân phối hành động khả vi, với thuật toán REINFORCE. (≈ 110 âm tiết)
- **Lý do:** NT11, NT-RL-8. **Mục tiêu:** khung. **Liên kết:** → tiên quyết.
- **Quyết định:** sửa (bìa cũ `L09-01` có tên tiếng Anh "Double DQN" đứng trước; VP-RL-11).
- **Quyết định:** sửa — `h1` của deck cuối chỉ giữ tên bài, phần sau dấu hai chấm bỏ (tên bài theo VP-RL-11), xem review-log G5.

#### `L09-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`, `class="compact"`. Mã dàn ý A02 (gộp phần đối tượng của A11).
- **Mặt trang:**
  - hai cột (`grid2 fig-left`):
    - hình: `../lec-04/racing-mdp-deck.svg` (`img/lec-04/`, 800×470, chữ nhỏ nhất 22 px; rộng 600 px); alt: "Xe đua. Ba nút Mát (M), Nóng (N), Quá nhiệt (kết thúc, v = 0). Nhãn cạnh: hành động · xác suất · phần thưởng. Mát, chậm · 1 · +1 về Mát; Mát, nhanh · ½ · +2 về Mát và · ½ · +2 sang Nóng; Nóng, chậm · ½ · +1 về Mát và · ½ · +1 ở Nóng; Nóng, nhanh · 1 · −10 vào Quá nhiệt."
    - cột phải:
      - "**Nhắc lại:** xe đua, nhãn cạnh: hành động · xác suất · phần thưởng; $\tB\gamma=\tfrac12$."
      - "Hai lượt của chính sách đều, $\pi(a\mid s)=\tfrac12$:"
      - hiển thị: $$\begin{aligned}&\mathrm M\xrightarrow[\tau_0]{\mathrm{nh},\,\tA{+2}}\mathrm N\xrightarrow[\tau_1]{\mathrm{ch},\,\tA{+1}}\mathrm M\xrightarrow[\tau_2]{\mathrm{nh},\,\tA{+2}}\mathrm N\xrightarrow[\tau_3]{\mathrm{nh},\,\tA{-10}}\mathrm Q\\&\mathrm M\xrightarrow[\tau'_0]{\mathrm{ch},\,\tA{+1}}\mathrm M\xrightarrow{\mathrm{nh},\,\tA{+2}}\mathrm N\xrightarrow{\mathrm{nh},\,\tA{-10}}\mathrm Q\end{aligned}$$
      - "Mức nóng $o(\mathrm M)=1,\ o(\mathrm N)=2$; mạng Q sâu (deep Q-network, DQN) dùng $\tD{Q_\theta(o,a)}=o\,\theta_a,\ \theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$."
- **Số đếm:** ≈ 31 (đo, `dem_mat_do_l09.py`; hình của Bài 04 không có nhãn dài); trần 40.
- **Ghi chú diễn giả:** Đây là xe đua của các bài trước, ví dụ của Klein và Abbeel, CS188. Chậm ở Mát cho một điểm và giữ Mát; nhanh ở Mát cho hai điểm và sang Nóng với xác suất một nửa; nhanh ở Nóng cho âm mười và kết thúc. Với $\gamma=\tfrac12$, $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$, chính sách tối ưu lái nhanh ở Mát, chậm ở Nóng. Hai lượt do chính sách đều sinh; chuyển đầu của lượt 2 viết $\tau'_0$. Ở mạch 3 và 4, cùng chữ $\theta$ là tham số của chính sách; hai vai không bao giờ cùng một công thức. (≈ 140 âm tiết)
- **Lý do:** NT11; mọi tên của ví dụ chung có nghĩa trên mặt trang trước khi dùng (yêu cầu tác giả 2026-12-27); xác suất chuyển trên hình cần cho hệ Bellman của `L09-1-11` và xác suất quỹ đạo `L09-3-09`. **Mục tiêu:** khung. **Liên kết:** ← bìa; → mục tiêu.
- **Bước tiến:** Nêu đủ xe đua, hai lượt và mạng Q của Bài 08, mọi trang sau dùng chúng.
- **Quyết định:** sửa (bốn trang tiên quyết cũ `L09-01b`–`L09-01d` gộp thành một; dòng "Nhắc lại:" của mục tiêu DQN chuyển xuống `L09-1-05`, nơi dùng nó).

#### `L09-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`. Mã dàn ý A03.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - `ol`, mỗi mục hiện dần: năm dòng của bảng mục 1.3, đúng chữ.
- **Số đếm:** ≈ 64 (đo); trần 80.
- **Ghi chú diễn giả:** Dòng một: vì sao trung bình của giá trị lớn nhất trên các ước lượng không chệch vượt giá trị đúng lớn nhất, và khi nào ước lượng kép tránh được điều đó. Dòng hai: mục tiêu DQN kép, một lượt Q-learning kép, và phạm vi bảo đảm của hai thuật toán. Dòng ba: chính sách softmax trên xe đua, lợi tức kỳ vọng của một chính sách, và hàm điểm. Dòng bốn: định lý gradient chính sách cùng giả thiết, và ba cách kiểm nó trên xe đua. Dòng năm: REINFORCE trên một lượt, vì sao ước lượng không chệch, và vì sao nó dao động mạnh. (≈ 125 âm tiết)
- **Lý do:** NT11, NT-RL-13 (3–5 dòng), NT34 (bảng ở mục 1.3). **Mục tiêu:** cả năm. **Liên kết:** ← tiên quyết; → nội dung.
- **Bước tiến:** Đặt năm năng lực mà hai câu hỏi của bài phục vụ.
- **Quyết định:** sửa (bảy mục tiêu của ghi chú gộp thành năm dòng định tính theo NT-RL-13; mục 7, lệch 1).

#### `L09-1-04` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`. Mã dàn ý A04.
- **Mặt trang:**
  - "Hai bài toán của bài cùng một nguồn: phép cực đại trên giá trị ước lượng."
  - hai cột (`grid2`):
    - cột trái, `ol` năm mục, mỗi mục là liên kết tới trang tiêu đề mạch (`#/1` … `#/5`), chữ trùng tên mạch: "Mở đầu" · "Chệch dương của phép cực đại và DQN kép" · "Chính sách tham số hóa và định lý gradient chính sách" · "Học trực tiếp chính sách: REINFORCE" · "Tổng kết"
    - cột phải, hình: `anchor-max-deck-slide.svg` (rộng 560 px); alt: "Sơ đồ neo. Khối chung ở trên: cực đại trên ước lượng. Nhánh trái: bài toán 1, mục tiêu chệch lên, dẫn tới thuật toán chính DQN kép, tách chọn và đánh giá. Nhánh phải: bài toán 2, chính sách đổi đột ngột, dẫn tới khái niệm chính sách tham số hóa, tính chất định lý gradient chính sách, rồi thuật toán chính REINFORCE, lấy mẫu lượt. Hai nhánh gặp nhau ở khối Tổng kết."
- **Số đếm:** ≈ 46 (đo); trần 80.
- **Ghi chú diễn giả:** Sơ đồ là bản đồ của bài. Nhánh trái giữ phép cực đại khi chọn hành động trong mục tiêu, nhưng đánh giá hành động được chọn bằng một bản ước lượng khác: đó là DQN kép ở mạch 2, cùng Q-learning kép. Nhánh phải bỏ phép cực đại khỏi bước chọn hành động: mạch 3 dựng chính sách tham số hóa và định lý gradient chính sách, mạch 4 dựng REINFORCE. Mạch 5 đặt hai nhánh cạnh nhau. (≈ 100 âm tiết)
- **Lý do:** NT11 và `CLAUDE.md` học phần, "Opening strand" (danh sách đánh số các mạch khớp trang tiêu đề mạch và `#/N`, như deck 08); NT25 (hình neo). **Mục tiêu:** khung. **Liên kết:** ← mục tiêu; → hai bài toán.
- **Bước tiến:** Cho thấy hai bài toán cùng một nguồn và năm mạch giải chúng.
- **Quyết định:** sửa (trang cũ `L09-02b` là danh sách chữ; nay danh sách năm mạch có liên kết cạnh hình neo; v2 thêm danh sách theo B1).
- **Quyết định:** sửa — hình `anchor-max-deck-slide.svg` thay bằng hình neo nội tuyến (SVG trong trang, 978×212, `role="img"`, ngang dưới danh sách mạch), thêm khối ước lượng kép và Q-learning kép ở nhánh 1, xem review-log G5.

#### `L09-1-12` So sánh hai bài toán của bài
- **Dữ liệu:** `data-buoc="bai-toan"` (không `data-bai-toan`). Mã dàn ý A09 (phần hai bài toán; ghi chú §1.3).
- **Mặt trang:**
  - "Hai hiện tượng trên cho hai bài toán khác nhau."
  - bảng:

    | | Đầu vào | Đầu ra |
    |---|---|---|
    | Bài toán 1 | mẫu chuyển, mạng trực tuyến, mạng mục tiêu | mục tiêu không chệch lên khi giá trị ước lượng có sai số |
    | Bài toán 2 | lượt do $\pi_\theta$ hiện tại sinh, không có mô hình | $\theta$ làm $J(\theta)=\mathbb E_{\pi_\theta}[\tA{G_0}]$ lớn nhất trong lớp chính sách khả vi |

  - "DQN kép vẫn chọn hành động bằng phép cực đại, nên vẫn chỉ đạt $J\le2$ trên đặc trưng mức nóng."
- **Số đếm:** ≈ 77 (đo); trần 80 (trang so sánh hai bài toán; người viết deck rút ô bảng nếu `deck_lint.py` đếm công thức trong ô).
- **Ghi chú diễn giả:** Bài toán 1 giữ khung của DQN. Tác tử không biết $q_*$, và sai số của các giá trị mạng báo không quan sát được, nên mục tiêu phải được sửa mà không đo trực tiếp sai số. Bài toán 2 bỏ hàm giá trị khỏi bước chọn hành động. Tác tử chỉ có các lượt đã chạy, nên phải ước lượng mọi đại lượng từ chúng. Hai bài toán nối nhau qua phép cực đại: giải xong bài toán 1, chính sách học được vẫn là tham lam. (≈ 115 âm tiết)
- **Lý do:** dàn ý A09; NT-RL-14 bước 1 (phát biểu đầu vào, đầu ra của từng bài toán); câu nối giữa hai nửa ở dòng cuối. **Mục tiêu:** khung, 2, 3. **Liên kết:** ← nội dung; → bài toán 1.
- **Bước tiến:** Phát biểu đầu vào, đầu ra của hai bài toán.
- **Quyết định:** thêm (trang cũ không có phát biểu bài toán dạng đầu vào, đầu ra).
- **Quyết định:** sửa — deck cuối đặt trang ngay sau `L09-1-04` (bài toán trước ví dụ), xem review-log G5.

#### `L09-1-05` Cực đại trong mục tiêu: DQN lấy giá trị của nhanh ở Nóng
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="1"`, `class="compact"`. Mã dàn ý A06 (Ví dụ 09.1).
- **Mặt trang:**
  - hiển thị: $$\tC y=\tA R+\tB\gamma(1-Z)\max_{a'}\tD{Q_{\tC{\theta^-}}(O',a')}$$
  - chú giải: "**Nhắc lại:** $Z$: cờ kết thúc · $O'$: quan sát kế"
  - bảng (ô $\tfrac{15}{16}$ viền đậm):

    | $o(\mathrm N)=2$ | chậm | nhanh |
    |---|---:|---:|
    | trực tuyến $\theta=(\tfrac38;-\tfrac{129}{64})$ | $\tfrac34$ | $-\tfrac{129}{32}$ |
    | mục tiêu, chép sau bước 3: $\tC{\theta^-}=(\tfrac38;\tfrac{15}{32})$ | $\tfrac34$ | $\boldsymbol{\tfrac{15}{16}}$ |
    | đúng $\tD{q_*(\mathrm N,\cdot)}$ | $\tfrac52$ | $-10$ |

  - hiển thị: $$\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N):\quad \tC y=\tA2+\tB{\tfrac12}(1-0)\max(\tfrac34;\tfrac{15}{16})=\tfrac{79}{32}\ <\ \tfrac{13}4=\tA2+\tB{\tfrac12}\max_a\tD{q_*(\mathrm N,a)}$$
  - "Ở đây, cực đại chọn đúng ô có sai số dương lớn nhất."
- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** Mục tiêu $y$ là giá trị mà $Q_\theta(O,A)$ được kéo về trong hàm mất mát của Bài 08. Sau bốn bước của lượt 1 trong Ví dụ 08.11, mạng trực tuyến đã học từ $\tau_3$ rằng nhanh ở Nóng có giá trị âm, $-\tfrac{129}{32}$; mạng mục tiêu là bản chép của $\theta$ ở lần đồng bộ trước, sau bước 3, nên chưa học từ $\tau_3$ và vẫn báo $\tfrac{15}{16}$. Giá trị đúng $-10$ của nhanh ở Nóng là giá trị hành động nhỏ nhất của xe đua, vậy mà phép cực đại chọn đúng ô đó: chệch lên nằm ở giá trị của hành động được chọn. Mục tiêu đúng của $\tau_0$ là $\tfrac{13}4$, vẫn cao hơn $\tfrac{79}{32}$, vì mạng mới học bốn bước và cả hai giá trị mạng mục tiêu báo ở Nóng, $\tfrac34$ và $\tfrac{15}{16}$, còn dưới $\max_aq_*(\mathrm N,a)=\tfrac52$: hiệu $\tfrac{13}4-\tfrac{79}{32}=\tfrac{104-79}{32}=\tfrac{25}{32}=\tfrac12\bigl(\tfrac52-\tfrac{15}{16}\bigr)$. Một mẫu chỉ cho thấy phép cực đại chọn hành động có sai số dương lớn nhất; chiều của độ chệch là một phát biểu về kỳ vọng, và mạch 2 tính kỳ vọng đó. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 1 (bài toán 1 bằng hiện tượng có số); câu hỏi ôn 2 của ghi chú. **Mục tiêu:** 1, 2. **Liên kết:** ← hai bài toán; → CartPole.
- **Bước tiến:** Cho một mẫu mà phép cực đại chọn đúng ô bị đánh giá cao.
- **Quyết định:** sửa (trang cũ `L09-03` nêu mục tiêu DQN không có số; nay số của Ví dụ 09.1; dòng "Nhắc lại:" của mục tiêu DQN chuyển từ trang tiên quyết cũ; v3 bỏ câu nối, thông tin đồng bộ sang hàng "mục tiêu, chép sau bước 3" của bảng, dòng kết theo độ chính xác; mục 7, lệch 24).
- **Quyết định:** sửa — tiêu đề deck cuối mở bằng chỗ của phép cực đại (cặp với `L09-1-08`); thêm hình nội tuyến (SVG trong trang, 960×214, `role="img"`): trục giá trị ở Nóng, hàng chậm $\tfrac52$ và $\tfrac34$ (sai số $-\tfrac74$), hàng nhanh $-10$ và $\tfrac{15}{16}$ (sai số $+\tfrac{175}{16}$), xem review-log G5.

#### `L09-1-06` Giá trị ước lượng vượt mọi lợi tức trên CartPole
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý A07 (Ví dụ 09.2).
- **Mặt trang:**
  - "Trên CartPole, giá trị mạng báo vượt mọi lợi tức."
  - "CartPole (giữ cột đứng trên xe đẩy): thưởng 1 mỗi bước, $\tB\gamma=0{,}99$."
  - hiển thị: $$\tA{G_0}<\sum_{k\ge0}0{,}99^k=\frac1{1-0{,}99}=100<108{,}5=\max_a\tD{Q_\theta(O_0,a)}$$
  - hình: `cartpole-overestimate-slide.svg` (rộng 800 px); alt: "Trục số từ 90 đến 110. Vạch nét đứt tại 100 ghi cận 1 chia (1 trừ gamma). Hình tròn tại 99,3 ghi lợi tức G0. Hình thoi tại 108,5 ghi giá trị ước lượng. Ngoặc từ 100 đến 108,5 ghi vượt cận 8,5."
  - "Vậy $108{,}5$ không là giá trị đúng của chính sách nào."
- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** CartPole giữ một cột đứng trên xe đẩy; mỗi bước giữ được cột cho một điểm. Mọi lợi tức chiết khấu nhỏ hơn tổng cấp số nhân bằng 100; với lượt cắt ở bước 500, lợi tức lớn nhất khoảng 99,3. Một lần chạy notebook của Bài 08 cho giá trị mạng báo 108,5 ở quan sát đầu $O_0$ của một lượt đánh giá. Ở xe đua, một mẫu chưa cho chiều của sai số; ở đây, giá trị báo vượt cả cận của mọi lợi tức. Trong hình, phép cực đại trong mục tiêu là một nguồn của phần vượt 8,5; sai số xấp xỉ của mạng và dữ liệu đổi theo hành vi là các nguồn khác. Đây là một lần chạy; không so DQN với DQN kép trên nó. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 2; NT30 (trục số thay câu so sánh). **Mục tiêu:** 1. **Liên kết:** ← bài toán 1; → ứng dụng.
- **Bước tiến:** Cho thấy hiện tượng có trên một bài thật: giá trị báo vượt mọi lợi tức.
- **Quyết định:** sửa (giữ ý của Ví dụ 09.1 cũ, số theo ghi chú; chốt rà ghi chú: không so hai thuật toán trên một lần chạy; v2 thay dòng kết bằng câu của ghi chú, B5).

#### `L09-1-07` Ứng dụng: DQN kép trên trò chơi Atari
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="1"`. Mã dàn ý A10 (hàng 1).
- **Mặt trang:**
  - "Ở Asterix và Wizard of Wor, giá trị DQN báo tăng vọt đúng lúc điểm giảm."
  - "DQN kép (Double DQN) chỉ đổi dòng tính mục tiêu; thử trên 49 trò Atari."
- **Số đếm:** ≈ 31 (đo); trần 40.
- **Ghi chú diễn giả:** Nguồn: van Hasselt, Guez và Silver (2016), "Deep Reinforcement Learning with Double Q-learning", AAAI, Hình 3 cho hai trò Asterix và Wizard of Wor. Ở hai trò này, giá trị DQN ước lượng tăng vọt đúng lúc điểm của chính sách giảm. Nhóm tác giả giữ kiến trúc mạng, bộ nhớ phát lại và mạng mục tiêu của DQN, chỉ đổi cách tính mục tiêu, rồi so trên cùng 49 trò với cùng siêu tham số. Notebook của bài làm cùng việc trên CartPole, Lunar Lander và Flappy Bird bằng tùy chọn `double` của hàm mất mát. Kết quả và điều kiện của các so sánh ở phần đánh giá của mạch 2. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 3 (ứng dụng có nguồn, năm ở ghi chú diễn giả). **Mục tiêu:** 2. **Liên kết:** ← CartPole; → bài toán 2.
- **Bước tiến:** Cho thấy cách sửa mục tiêu có tác dụng trên Atari.
- **Quyết định:** thêm (bảng ứng dụng A10 tách hai trang theo hai bài toán, để mỗi bài toán có trang `ung-dung` trước trang tính chất đầu; mục 7, lệch 3; v2 đưa câu Asterix và Wizard of Wor từ `L09-2-14` lên đây để trang ứng dụng nêu tác hại của chệch lên).

#### `L09-1-08` Cực đại khi chọn hành động: chính sách tham lam trên mức nóng
- **Dữ liệu:** `data-buoc="bai-toan"`, `data-bai-toan="2"`, `class="compact"`. Mã dàn ý A08 (Ví dụ 09.3, phần lớp chính sách).
- **Mặt trang:**
  - "Cực đại còn ở bước chọn hành động."
  - hiển thị: $$\tD{Q_\theta(s,\mathrm{nh})}-\tD{Q_\theta(s,\mathrm{ch})}=o(s)\,\Delta,\qquad \Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$$
  - "Vì $o(s)>0$, chính sách tham lam chỉ là “luôn chậm” hay “luôn nhanh”."
  - bảng:

    | Chính sách | lợi tức kỳ vọng $J$ |
    |---|---|
    | luôn chậm | $\tfrac1{1-\gamma}=2$ |
    | luôn nhanh | $J=\tA2+\tB{\tfrac12}\bigl(\tfrac12J+\tfrac12(\tA{-10})\bigr)\ \Rightarrow\ J=-\tfrac23$ |
    | tối ưu $\pi_*$ | $\tfrac72$ |

- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** Mạng không tầng ẩn cho hiệu giá trị của nhanh và chậm bằng mức nóng nhân $\Delta$; mức nóng dương ở cả hai trạng thái, nên hai trạng thái luôn chọn cùng hành động. Chính sách tham lam là chính sách tất định, và trên đặc trưng này chỉ có hai chính sách như vậy. Luôn chậm ở lại Mát và nhận một điểm mỗi bước. Luôn nhanh: $v(\mathrm N)=-10$, và ở Mát nửa xác suất về Mát, nửa sang Nóng, ra âm hai phần ba. Chính sách tối ưu cũng tất định, nhưng cần $\Delta>0$ ở Mát và $2\Delta<0$ ở Nóng cùng lúc, nên không thuộc lớp này: giới hạn đến từ lớp chính sách, không từ tính tất định. (≈ 145 âm tiết)
- **Lý do:** NT-RL-14 bước 1 (bài toán 2 bằng giới hạn có số); TB25 (cùng ví dụ chung). **Mục tiêu:** 3. **Liên kết:** ← ứng dụng Atari; → hành động đổi đột ngột.
- **Bước tiến:** Cho thấy lớp tham lam chỉ đạt $J\le2$, dưới $\tfrac72$.
- **Quyết định:** sửa (trang cũ `L09-16`, `L09-16b` dùng lưới gộp ô; ví dụ đổi sang xe đua theo dàn ý, lưới sang Đọc thêm của ghi chú).
- **Quyết định:** sửa — tiêu đề deck cuối mở bằng chỗ thứ hai của phép cực đại, cặp với `L09-1-05`, xem review-log G5.

#### `L09-1-09` Hành động tham lam ở Nóng đổi đột ngột
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="2"`, `class="compact"`. Mã dàn ý A08 (Ví dụ 09.3, phần "đổi đột ngột").
- **Mặt trang:**
  - "Ba bước DQN cho ba giá trị $\theta$."
  - bảng (cột cuối tô nền #FFE9A8 ở ô đổi):

    | Bước $t$ | $\theta$ | $\Delta$ | vector giá trị $\tD{\mathbf q_\theta(2)}$ | tham lam |
    |---:|---|---|---|---|
    | 2 | $(\tfrac14;\tfrac14)$ | $0$ | $(\tfrac12;\tfrac12)$ | đồng hạng, chọn chậm |
    | 3 | $(\tfrac38;\tfrac{15}{32})$ | $\tfrac3{32}$ | $(\tfrac34;\tfrac{15}{16})$ | nhanh |
    | 4 | $(\tfrac38;-\tfrac{129}{64})$ | $-\tfrac{153}{64}$ | $(\tfrac34;-\tfrac{129}{32})$ | chậm |

  - "Xác suất chọn nhanh nhảy giữa 0 và 1 theo dấu của $\Delta$."
- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** Các $\theta$ lấy từ bảng chạy tay DQN của Bài 08; vector giá trị ở Nóng bằng hai lần $\theta$. Cột $\Delta$ là $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$: $\tfrac14-\tfrac14=0$; $\tfrac{15}{32}-\tfrac{12}{32}=\tfrac3{32}$; $-\tfrac{129}{64}-\tfrac{24}{64}=-\tfrac{153}{64}$. Từ bước 2 sang bước 3, $\Delta$ chỉ đổi $\tfrac3{32}$, nhưng xác suất chọn nhanh ở Nóng nhảy từ $0$ (hòa thì chọn chậm, hành động đứng trước) lên $1$. Từ bước 3 sang bước 4, mẫu Quá nhiệt kéo $\theta_{\mathrm{nh}}$ xuống nhiều và chậm thắng. Chính sách tham lam biến mỗi lần $\Delta$ đổi dấu thành một bước nhảy cả xác suất. Theo $\Delta$, lợi tức kỳ vọng của chính sách tham lam là hàm bậc thang, $2$ khi $\Delta<0$ và $-\tfrac23$ khi $\Delta>0$, nên không có gradient để đi theo. Ở mạch 3, chính sách softmax trên cùng các $\theta$ cho xác suất chọn nhanh ở Nóng đi $0{,}5$, $0{,}547$, $0{,}008$. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 2 cho bài toán 2 (ví dụ có số trên cùng dữ liệu của Bài 08). **Mục tiêu:** 3. **Liên kết:** ← tham lam bị giới hạn; → ứng dụng AlphaGo.
- **Bước tiến:** Cho thấy hành động tham lam nhảy khi $\theta$ đổi ít.
- **Quyết định:** thêm (dàn ý A08 gộp hai ý; tách để mỗi trang dưới trần và để bài toán 2 có trang `vi-du` riêng; mục 7, lệch 3; v2 sửa câu nối sai với bảng và thêm cột $\Delta$, B5).
- **Quyết định:** sửa — thêm hình nội tuyến (SVG trong trang, 900×248, `role="img"`): $J$ của chính sách tham lam theo $\Delta$ là hàm bậc thang ($2$ khi $\Delta\le0$, $-\tfrac23$ khi $\Delta>0$), ba điểm $t=2,3,4$, mũi tên "$J$ rơi $\tfrac83$", vạch $\tfrac72$ của $\pi_*$ ngoài lớp, xem review-log G5.

#### `L09-1-10` Ứng dụng: mạng chính sách của AlphaGo
- **Dữ liệu:** `data-buoc="ung-dung"`, `data-bai-toan="2"`. Mã dàn ý A10 (hàng 2).
- **Mặt trang:**
  - "Mạng chính sách của AlphaGo cho xác suất mỗi nước đi."
  - "Gradient chính sách chỉnh nó qua tự chơi."
  - "Nó thắng hơn 80 % số ván trước mạng đã khởi tạo nó."
- **Số đếm:** ≈ 31 (đo); trần 40.
- **Ghi chú diễn giả:** Nguồn: Sutton và Barto (2018), §16.6, tr. 444–446, về AlphaGo của Silver và cộng sự (2016). Mạng chính sách học tăng cường được khởi tạo bằng trọng số của một mạng học có giám sát trên nước đi của chuyên gia, rồi cải thiện bằng gradient chính sách qua các ván tự chơi. Mạng khởi tạo là mạng học có giám sát đó, và hơn 80 % là tỉ lệ thắng khi đấu với nó. Ở mỗi thế cờ, mạng cho một phân phối trên các nước đi hợp lệ, đúng dạng chính sách tham số hóa của mạch 3; dữ liệu là các ván do chính mạng chơi. Notebook của bài chạy REINFORCE trên CartPole, Lunar Lander, Flappy Bird và Breakout. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 3 cho bài toán 2 (năm và "Nguồn" ở ghi chú diễn giả); chốt dàn ý mục 8, KN 15 (nguồn §16.6, trang theo ghi chú). **Mục tiêu:** 3. **Liên kết:** ← hành động đổi đột ngột; → câu hỏi.
- **Bước tiến:** Cho thấy học trực tiếp chính sách có ứng dụng thật.
- **Quyết định:** thêm (tách từ A10; mục 7, lệch 3).
- **Quyết định:** sửa — thêm hình nội tuyến (SVG trong trang, 960×190, `role="img"`): chuỗi ván chuyên gia → học có giám sát → tự chơi → gradient chính sách, lặp, thắng hơn 80 % trước mạng ban đầu, xem review-log G5.

#### `L09-1-11` Câu hỏi: một chính sách ngẫu nhiên trên xe đua
- **Dữ liệu:** `data-buoc="cau-hoi"`, `class="compact"`. Mã dàn ý A09 (phần "Câu hỏi:"; Ví dụ 09.3, phần "một chính sách ngẫu nhiên").
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Chọn nhanh với xác suất $\tfrac14$ ở Mát, $\tfrac1{10}$ ở Nóng. So $J$ với 2."
  - hiển thị: $$\text{A. }J<2\qquad\text{B. }J=2\qquad\text{C. }J>2$$
  - (hiện dần 1) hiển thị (hệ Bellman của chính sách này và dạng rút gọn, một khối): $$\begin{aligned}v(\mathrm M)&=\tfrac34\bigl(\tA1+\tB{\tfrac12}v(\mathrm M)\bigr)+\tfrac14\bigl(\tA2+\tB{\tfrac12}(\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N))\bigr)\\ v(\mathrm N)&=\tfrac9{10}\bigl(\tA1+\tB{\tfrac12}(\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N))\bigr)+\tfrac1{10}(\tA{-10})\\ &\Rightarrow\ 9v(\mathrm M)=20+v(\mathrm N),\ 31v(\mathrm N)=9v(\mathrm M)-4,\ v(\mathrm N)=\tfrac8{15},\ J=v(\mathrm M)=\tfrac{308}{135}\approx2{,}28\end{aligned}$$
  - (hiện dần 1) hình: `j-policies-line.svg` (rộng 760 px); alt: "Trục J. Lớp tham lam gồm luôn nhanh tại âm 2/3 và luôn chậm tại 2. Chính sách ngẫu nhiên xấp xỉ 2,28 (tô). Chính sách tối ưu π sao tại 7/2."
  - (hiện dần 1) "**Lời giải:** C. Giá trị vượt cả hai chính sách tham lam, kể cả luôn chậm."
- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** Hệ Bellman kỳ vọng: ở Mát, ba phần tư chọn chậm, nhận một và ở lại Mát; một phần tư chọn nhanh, nhận hai, rồi nửa về Mát, nửa sang Nóng. Ở Nóng, chín phần mười chọn chậm, nhận một, rồi nửa về Mát, nửa ở Nóng; một phần mười chọn nhanh và rơi vào Quá nhiệt với âm mười. Nhân phương trình đầu với mười sáu và phương trình sau với bốn mươi được hai phương trình rút gọn; thế vào, ba mươi lần $v(\mathrm N)$ bằng mười sáu. Phương án A nghĩ trộn hai hành động chỉ cho giá trị nằm giữa hai chính sách tham lam. Phương án B sai vì $\tfrac{308}{135}-2=\tfrac{38}{135}>0$; nó nghĩ chính sách gần như luôn chậm nên có giá trị của luôn chậm. Cả hai đều chuyển kết quả "MDP hữu hạn có chính sách tối ưu tất định" sang một lớp bị đặc trưng giới hạn, nơi kết quả ấy không áp dụng. (≈ 190 âm tiết)
- **Lý do:** NT33 (câu hỏi của mạch 1, phương án theo hiểu nhầm có nguồn ở mục 1.9, hình lời giải là fragment). **Mục tiêu:** 3. **Liên kết:** ← AlphaGo; → vấn đề trung tâm.
- **Bước tiến:** Cho thấy chính sách ngẫu nhiên vượt lớp tham lam, lý do của bài toán 2.
- **Quyết định:** thêm (bản cũ không có câu hỏi ở mạch mở đầu; câu theo dàn ý A09, phương án rút ngắn; hình lời giải mới; v2 thêm hệ Bellman gốc và sửa lời giải theo hiểu nhầm của phương án, B6, B7).
- **Quyết định:** sửa — tiêu đề deck cuối, xem review-log G5.

#### `L09-1-13` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`. Mã dàn ý A05.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Làm thế nào để học khi phép cực đại trên giá trị ước lượng làm mục tiêu chệch lên và làm chính sách đổi hành động đột ngột?"
- **Số đếm:** ≈ 30 (đo); trần 40.
- **Ghi chú diễn giả:** Câu trả lời của bài có hai phần. Ở mục tiêu, giữ phép cực đại để chọn hành động nhưng đánh giá hành động đó bằng một bản ước lượng khác: mạch 2 chứng minh cách này không chệch lên khi hai bản độc lập, và DQN kép dùng mạng mục tiêu làm bản thứ hai. Ở bước chọn hành động, học trực tiếp một chính sách khả vi: mạch 3 viết gradient của lợi tức kỳ vọng thành kỳ vọng theo lượt, mạch 4 lấy mẫu kỳ vọng đó bằng REINFORCE. (≈ 125 âm tiết)
- **Lý do:** NT11, TB33 (vấn đề trung tâm sau hiện tượng mở bài). **Mục tiêu:** khung. **Liên kết:** ← câu hỏi; → mạch 2.
- **Bước tiến:** Gom hai bài toán thành câu hỏi trung tâm.
- **Quyết định:** sửa (trang cũ `L09-02c` đứng trước mọi hiện tượng; nay đứng sau; v2 bỏ dòng lặp `L09-1-04`, nhãn hộp "Câu hỏi:" theo chốt C3).

### Mạch 2. Chệch dương của phép cực đại và DQN kép

- **Dòng dẫn (cho người viết, không lên trang):** tính kỳ vọng của phép cực đại trên ước lượng có nhiễu, tách chọn khỏi đánh giá, rồi đổi đúng một hàm con của DQN.
- **Câu chuyện:** Với ước lượng không chệch, trung bình của cực đại không nhỏ hơn giá trị đúng lớn nhất, vì cùng một vector vừa chọn hành động thắng vừa báo giá trị của nó: ở Mát $\beta=\tfrac5{16}$, ở Nóng $\beta=0$. Chọn bằng bản $A$, đánh giá bằng bản $B$ độc lập thì kỳ vọng không vượt giá trị đúng lớn nhất ($\tfrac{53}{16}$ ở Mát). DQN kép giao vai bản $A$ cho mạng trực tuyến và vai bản $B$ cho mạng mục tiêu, nên chỉ đổi hàm tính mục tiêu; ngay sau đồng bộ, nó trùng DQN, và ở bước $t=5$ nó tách ra. Hai mạng là bản sao trễ của nhau, nên độ chệch giảm có hướng nhưng không có bảo đảm số; Q-learning kép dùng cùng nguyên tắc với hai bảng.
- **Thứ tự trên deck:** 2-00 → 2-20. Cụm khái niệm: độ chệch (đầy đủ, 2-01–2-04), ước lượng kép (gọn, 2-05–2-06), mục tiêu DQN kép (gọn, 2-07–2-09).

#### `L09-2-00` Chệch dương của phép cực đại và DQN kép (điểm vào mạch 2)
- **Dữ liệu:** `section.strand-title`, `id="mach-2"`, `data-buoc="tieu-de-mach"`, `data-mach="chinh"`, `data-bai-toan="1"`. Mã dàn ý B00.
- **Mặt trang:** `h2`: `span.strand-number` "2." + "Chệch dương của phép cực đại và DQN kép"; `p.strand-keys strand-keys-list`, năm `span.key`:
  - "phép cực đại trên ước lượng không chệch cho kỳ vọng không nhỏ hơn giá trị đúng lớn nhất"
  - "ước lượng kép không chệch lên khi hai bản độc lập và bản đánh giá không chệch"
  - "mục tiêu DQN kép: mạng trực tuyến chọn, mạng mục tiêu đánh giá"
  - "mục tiêu DQN là trường hợp riêng khi hai mạng trùng nhau"
  - "Q-learning kép cập nhật một trong hai bảng ở mỗi bước"
- **Số đếm:** không đếm.
- **Ghi chú diễn giả:** Mạch này giải bài toán 1. Kết quả thừa hưởng là mục tiêu DQN và hai mạng cuối lượt 1. Ý cốt lõi: chệch lên đến từ việc một vector vừa chọn vừa đánh giá; tách hai vai thì hết chệch lên khi hai bản độc lập. Kết quả trao đi: DQN kép với chi phí gần như bằng DQN, và câu hỏi còn lại về bước chọn hành động. (≈ 90 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 1, 2. **Liên kết:** ← vấn đề trung tâm; → định nghĩa độ chệch.
- **Quyết định:** sửa (gộp hai mạch cũ `L09-M2T`, `L09-M3T`; khóa là kiến thức thu được).

#### `L09-2-01` Độ chệch của phép cực đại (maximization bias)
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B01 (Định nghĩa 09.1).
- **Mặt trang:**
  - "Mục tiêu DQN chứa cực đại."
  - "Ước lượng $\tD{\widehat Q_a}=\tD{q_a}+\xi_a$, $a\in\mathcal A$ (tập hành động): giá trị đúng cộng nhiễu, $\mathbb E[\xi_a]=0$ (không chệch)."
  - hiển thị: $$\beta=\underbrace{\mathbb E\Bigl[\max_{a\in\mathcal A}\tD{\widehat Q_a}\Bigr]}_{(1)}-\underbrace{\max_{a\in\mathcal A}\tD{q_a}}_{(2)}$$
  - chú giải: "(1) trung bình của cực đại · (2) cực đại đúng"
  - "**Trực quan.** Cực đại ưu tiên nhiễu dương."
- **Số đếm:** ≈ 39 (đo); trần 40.
- **Ghi chú diễn giả:** Xét một trạng thái cố định với tập hành động hữu hạn. Mỗi hành động có giá trị đúng và một ước lượng; ước lượng không chệch khi nhiễu có trung bình không. Độ chệch của phép cực đại so trung bình của giá trị lớn nhất mà ước lượng báo về với giá trị đúng lớn nhất; $\beta$ dương nghĩa là chệch lên. Trong mục tiêu DQN, phép cực đại lấy tại quan sát kế $O'$: ước lượng là giá trị mạng mục tiêu báo ở $O'$, giá trị đúng là $q_*$. Phép cực đại ưu tiên hành động có nhiễu dương, nên trung bình của nó cao hơn giá trị đúng lớn nhất. Bài 06 gọi hiện tượng này là thiên lệch cực đại. (≈ 150 âm tiết)
- **Lý do:** NT-RL-19 (định nghĩa, nhu cầu ở `L09-1-05`); NT31 (`\underbrace` và chú giải). **Mục tiêu:** 1. **Liên kết:** ← tiêu đề mạch; → Mát và Nóng.
- **Bước tiến:** Cho đại lượng đo chệch lên: $\beta$.
- **Quyết định:** sửa (trang cũ `L09-04` gộp định nghĩa với nhiễu của hành động được chọn; ký hiệu nhiễu đổi thành $\xi_a$ theo ghi chú; v2 thêm dòng "Trực quan.", tên "nhiễu" và "tập hành động", B12, B13).

#### `L09-2-02` Độ chệch ở Mát và ở Nóng
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý B02, B03 (Ví dụ 09.4).
- **Mặt trang:**
  - "Cùng nhiễu $\pm1$, hai trạng thái cho hai độ chệch."
  - hình: `max-bias-mat-nong-slide.svg` (rộng 800 px); alt: "Hai khung cùng bố cục. Khung Mát, giá trị đúng chậm 11/4, nhanh 7/2: bốn cặp ước lượng (7/4; 5/2), (7/4; 9/2), (15/4; 5/2), (15/4; 9/2), ô cực đại tô vàng; trung bình cực đại 61/16, cực đại đúng 7/2, độ chệch 5/16. Khung Nóng, giá trị đúng chậm 5/2, nhanh −10: cực đại luôn ở chậm; trung bình 5/2, độ chệch 0. Nhiễu ±1 độc lập; mỗi hàng có xác suất 1/4."
  - "Mục tiêu của $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$ chệch $\tB\gamma\beta=\tfrac5{32}$."
  - "Ở Nóng, hai giá trị đúng cách nhau $\tfrac{25}2$: nhiễu không đổi được hành động thắng."
- **Số đếm:** ≈ 32 (đo); trần 40.
- **Ghi chú diễn giả:** Nhiễu cộng trừ một, độc lập giữa hai hành động, đồng xác suất: bốn hàng, mỗi hàng một phần tư. Ở Mát, hai giá trị đúng cách nhau ba phần tư, nhỏ hơn hai, độ lệch lớn nhất mà hai nhiễu tạo ra. Ở cặp thứ ba, chậm thắng với giá trị $\tfrac{15}4$, lớn hơn cả giá trị đúng lớn nhất; ở cặp thứ hai, nhiễu dương của nhanh đi thẳng vào cực đại. Trung bình bốn cực đại là $\tfrac{61}{16}$, vượt $\tfrac72$ một khoảng $\tfrac5{16}$. Mục tiêu của $\tau_1$ là một cộng nửa cực đại ở Mát, nên chệch một nửa của $\tfrac5{16}$. Ở Nóng, ước lượng của chậm không dưới $\tfrac32$, của nhanh không trên âm chín. (≈ 145 âm tiết)
- **Lý do:** NT23 (ví dụ có số, tính lại được từ hình); NT-RL-19 (ví dụ thứ hai khác ở đặc điểm không thiết yếu: khoảng cách hai giá trị); NT30. **Mục tiêu:** 1. **Liên kết:** ← định nghĩa; → phi ví dụ.
- **Bước tiến:** Cho $\beta$ bằng số ở hai trạng thái, dương và bằng không.
- **Quyết định:** sửa (trang cũ `L09-05` dùng hai hành động trừu tượng; nay số xe đua; hai trang B02, B03 gộp nhờ hình hai khung, phần phi ví dụ của B03 sang trang sau).

#### `L09-2-03` So sánh: ước lượng không chệch và ước lượng chệch xuống
- **Dữ liệu:** `data-buoc="vi-du"`, `data-bai-toan="1"`. Mã dàn ý B03 (đoạn sau Ví dụ 09.4; công thức của Bài tập 09.2).
- **Mặt trang:**
  - "Bỏ giả thiết không chệch thì dấu của $\beta$ đổi theo ước lượng."
  - bảng (hàng 3 tô nền #FFE9A8):

    | Ước lượng ở Mát | $\tD{\widehat Q_a}$ | $\beta$ |
    |---|---|---|
    | không chệch, nhiễu $\pm1$ | $\tD{q_a}+\xi_a$ | $\tfrac5{16}$ |
    | chệch xuống $\tfrac18$, cùng nhiễu | $\tD{q_a}+\xi_a-\tfrac18$ | $\tfrac5{16}-\tfrac18=\tfrac3{16}>0$ |
    | tất định, chệch xuống $1$ | $\tD{q_a}-1$ | $-1$ |

  - "Phi ví dụ: ước lượng tất định $\tD{\widehat Q_a}=\tD{q_a}-1$. Nó vi phạm giả thiết không chệch, nên phép cực đại cho $\beta=-1<0$."
  - "Chệch xuống nhỏ kèm nhiễu vẫn cho cực đại chệch lên."
- **Số đếm:** ≈ 60 (đo); trần 80 (trang so sánh ví dụ và phi ví dụ, NT-RL-19).
- **Ghi chú diễn giả:** Hàng đầu là ví dụ ở Mát với nhiễu cộng trừ một. Hàng hai trừ một phần tám khỏi cả hai ước lượng: mỗi ước lượng chệch xuống, mọi cực đại giảm đúng một phần tám, nên độ chệch còn ba phần mười sáu, vẫn dương. Hàng ba bỏ nhiễu và trừ một: cực đại giảm đúng một, độ chệch âm một. Vậy chiều của độ chệch phụ thuộc cả giả thiết không chệch lẫn nhiễu. Độ lớn của độ chệch là Bài tập 09.2: hai hành động cách nhau $d$, nhiễu cộng trừ $c$ cho $\beta=\max(0;\tfrac{2c-d}4)$; chỉ cặp nhiễu ngược chiều mới đổi hành động thắng, và chỉ khi khoảng cách nhỏ hơn hai lần nhiễu. Mát có $c=1$, $d=\tfrac34$, cho $\tfrac5{16}$; ở Nóng, $d=\tfrac{25}2$ lớn hơn $2$, nên $\beta=0$. (≈ 170 âm tiết)
- **Lý do:** NT-RL-19 và NT-RL-20 (phi ví dụ nêu đối tượng, thuộc tính vi phạm, vì sao; trang so sánh ví dụ bên trái, phi ví dụ bên phải dạng bảng); chốt rà ghi chú (chệch xuống nhỏ kèm nhiễu vẫn cho $\beta>0$). **Mục tiêu:** 1. **Liên kết:** ← Mát và Nóng; → Mệnh đề 09.2.
- **Bước tiến:** Cho thấy dấu của $\beta$ cần giả thiết không chệch.
- **Quyết định:** thêm (bản cũ có phản ví dụ Cauchy, nay ở Đọc thêm của ghi chú; v2 chuyển công thức độ lớn sang ghi chú diễn giả theo cổng NT).

#### `L09-2-04` Tính đúng: phép cực đại trên ước lượng không chệch chệch lên
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B04 (Mệnh đề 09.2).
- **Mặt trang:**
  - "Kết quả $\beta\ge0$ đúng cho mọi ước lượng không chệch."
  - "**Giả thiết:** $\mathcal A$ hữu hạn; mỗi $\tD{\widehat Q_a}$ khả tích, $\mathbb E[\tD{\widehat Q_a}]=\tD{q_a}$."
  - "**Kết luận:** $\beta\ge0$; dấu bằng khi và chỉ khi một hành động tốt nhất luôn đạt cực đại của ước lượng. (Mệnh đề 09.2)"
  - "**Chứng minh.**"
  - hiển thị: $$a^\circ\in\arg\max_a\tD{q_a}:\quad \max_a\tD{\widehat Q_a}\ge\tD{\widehat Q_{a^\circ}}\ \Rightarrow\ \mathbb E\Bigl[\max_a\tD{\widehat Q_a}\Bigr]\ge\mathbb E\bigl[\tD{\widehat Q_{a^\circ}}\bigr]=\max_a\tD{q_a}$$
- **Số đếm:** ≈ 46 (đo); trần 50 (trang "Tính đúng", không hình).
- **Ghi chú diễn giả:** Lấy một hành động có giá trị đúng lớn nhất. Ở mọi hiện thực, cực đại của ước lượng không nhỏ hơn ước lượng của hành động đó; lấy kỳ vọng hai vế và dùng giả thiết không chệch. Dấu bằng: hiệu giữa cực đại và ước lượng của hành động tốt nhất không âm, nên có kỳ vọng không khi và chỉ khi nó bằng không hầu chắc chắn. Ở Nóng, chậm thắng ở mọi cặp, đúng điều kiện dấu bằng; ở Mát, nhanh thua ở một cặp. Với $m$ hành động cùng giá trị và nhiễu cộng trừ một, $\beta=1-2^{1-m}$: một phần hai với hai hành động, bảy phần tám với bốn. (≈ 150 âm tiết)
- **Lý do:** TB27, TB28 (phát biểu đủ giả thiết, chứng minh trên cùng trang); bài học Bài 05 (dòng "vì"/chứng minh ngay sau kết quả). **Mục tiêu:** 1. **Liên kết:** ← phi ví dụ; → ước lượng kép.
- **Bước tiến:** Chứng minh $\beta\ge0$ cho mọi ước lượng không chệch.
- **Quyết định:** sửa (trang cũ `L09-06`; tính chất có số theo $m$ sang ghi chú diễn giả vì trần; mục 7, lệch 4).

#### `L09-2-05` Ước lượng kép
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B05 (Định nghĩa 09.3, đoạn sau định nghĩa).
- **Mặt trang:**
  - "Trong chứng minh, cùng một vector vừa chọn vừa báo giá trị."
  - "**Ước lượng kép** (double estimator): bản $\tD{\widehat Q^A}$ chọn $a^*=\arg\max_a\tD{\widehat Q^A_a}$, bản $\tD{\widehat Q^B}$ báo $\tD{\widehat Q^B_{a^*}}$."
  - hình: `double-estimator-mat-slide.svg` (rộng 760 px); alt: "Ở Mát, mỗi hàng có xác suất 1/4. Cột bản A chọn: bốn cặp ước lượng (7/4; 5/2), (7/4; 9/2), (15/4; 5/2), (15/4; 9/2), ô lớn hơn viền đậm; hành động được chọn: nhanh, nhanh, chậm, nhanh. Mũi tên sang cột bản B đánh giá: kỳ vọng 7/2, 7/2, 11/4, 7/2. Dưới hình: độ chệch bằng 53/16 trừ 7/2 bằng âm 3/16; một bản: cộng 5/16."
  - hiển thị: $$\mathbb E\bigl[\tD{\widehat Q^B_{a^*}}\bigr]=\tfrac34\cdot\tfrac72+\tfrac14\cdot\tfrac{11}4=\tfrac{53}{16}\ <\ \tfrac72$$
- **Số đếm:** ≈ 25 (đo); trần 40.
- **Ghi chú diễn giả:** Lấy bản $B$ độc lập với bản $A$, cùng phân phối nhiễu như ví dụ trước. Bản $A$ chọn nhanh ở ba cặp và chậm ở một cặp; hòa thì chọn chậm, hành động đứng trước. Khi biết bản $A$, kỳ vọng của bản $B$ tại hành động được chọn là giá trị đúng của hành động đó, nên kỳ vọng là ba phần tư nhân bảy phần hai cộng một phần tư nhân mười một phần tư. Nhiễu của bản $A$ chỉ quyết định hành động nào được đánh giá. Ở Nóng, bản $A$ luôn chọn chậm, độ chệch bằng không. Mục tiêu kỳ vọng của $\tau_1$ thành $\tfrac{85}{32}$, so với $\tfrac{88}{32}$ đúng và $\tfrac{93}{32}$ của một bản. (≈ 150 âm tiết)
- **Lý do:** NT-RL-19 (khái niệm gọn: nhu cầu từ chứng minh, định nghĩa, ví dụ có số trên hình); NT30. **Mục tiêu:** 1. **Liên kết:** ← Mệnh đề 09.2; → Mệnh đề 09.4.
- **Bước tiến:** Cho một mục tiêu không chệch lên trên số của Mát.
- **Quyết định:** sửa (trang cũ `L09-06b` dùng hai hành động trừu tượng; nay Mát; v2 bỏ dòng so sánh mà hình đã mang, NT30).

#### `L09-2-06` Tính đúng: ước lượng kép không chệch lên
- **Dữ liệu:** `data-buoc="tinh-chat"`, `data-bai-toan="1"`. Mã dàn ý B06 (Mệnh đề 09.4).
- **Mặt trang:**
  - "**Giả thiết:** $\tD{\widehat Q^A}$, $\tD{\widehat Q^B}$ độc lập; $\mathbb E[\tD{\widehat Q^B_a}]=\tD{q_a}$; $a^*$ là hàm của $\tD{\widehat Q^A}$."
  - "**Kết luận:** $\mathbb E[\tD{\widehat Q^B_{a^*}}]\le\max_a\tD{q_a}$ (Mệnh đề 09.4). **Chứng minh.**"
  - hiển thị: $$\mathbb E\bigl[\tD{\widehat Q^B_{a^*}}\bigr]=\mathbb E\Bigl[\mathbb E\bigl[\tD{\widehat Q^B_{a^*}}\bigm|\tD{\widehat Q^A}\bigr]\Bigr]=\mathbb E\bigl[\tD{q_{a^*}}\bigr]\le\max_a\tD{q_a}$$
  - "vì độc lập: $\mathbb E[\tD{\widehat Q^B_a}\mid\tD{\widehat Q^A}]=\tD{q_a}$, và $a^*$ là hàm của $\tD{\widehat Q^A}$."
  - "Trường hợp riêng $\tD{\widehat Q^B}=\tD{\widehat Q^A}$ là phép cực đại: không độc lập, cho lại $\tfrac{61}{16}$."
- **Số đếm:** ≈ 44 (đo); trần 50 (trang "Tính đúng", không hình).
- **Ghi chú diễn giả:** Đẳng thức đầu là tính chất tháp. Đẳng thức giữa dùng hai giả thiết: $a^*$ là hàm của bản $A$, nên khi biết bản $A$ nó là một hằng; bản $B$ độc lập với bản $A$, nên kỳ vọng của bản $B$ tại mỗi hành động, khi biết bản $A$, vẫn là giá trị đúng của hành động đó. Kết quả ở Mát, $\tfrac{53}{16}<\tfrac72$, là một trường hợp của mệnh đề. Bất đẳng thức cuối đúng ở mọi hiện thực. Dấu bằng khi bản $A$ luôn chọn một hành động tốt nhất. Kết luận vẫn đúng khi bản $A$ chệch. Khi bản $A$ chọn sai với xác suất dương, ước lượng kép chệch xuống, như âm ba phần mười sáu ở Mát; ở ví dụ này, độ lớn đó nhỏ hơn năm phần mười sáu của một bản. (≈ 140 âm tiết)
- **Lý do:** TB27, TB28; NT-RL-19 (phi ví dụ của ước lượng kép là trường hợp riêng $B=A$, nêu giả thiết bị vi phạm); quan hệ "trường hợp riêng" (yêu cầu tác giả). **Mục tiêu:** 1. **Liên kết:** ← ước lượng kép; → DQN kép.
- **Bước tiến:** Chứng minh ước lượng kép không chệch lên khi hai bản độc lập.
- **Quyết định:** sửa (trang cũ `L09-06c`).

#### `L09-2-07` Ý tưởng DQN kép: một mục tiêu trên $\tau_0$
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="dqn-kep"`. Mã dàn ý B07 (Ví dụ 09.5).
- **Mặt trang:**
  - "Hai mạng của DQN nhận hai vai của ước lượng kép."
  - "Mạng trực tuyến là bản $A$, chọn ở $O'$; mạng mục tiêu là bản $B$, đánh giá."
  - hình: `ddqn-example-slide.svg` (rộng 780 px); alt: "Ở Nóng, o bằng 2, hai hàng giá trị. Hàng trên, mạng mục tiêu: chậm 3/4, nhanh 15/16; DQN lấy cực đại, ô nhanh. Hàng dưới, mạng trực tuyến: chậm 3/4, nhanh âm 129/32; DQN kép chọn chậm; mũi tên đánh giá đi lên ô chậm của hàng trên, 3/4."
  - bảng:

    | | $\tC y$ trên $\tau_0$ |
    |---|---|
    | DQN | $\tA2+\tB{\tfrac12}\cdot\tfrac{15}{16}=\tfrac{79}{32}$ |
    | DQN kép | $\tA2+\tB{\tfrac12}\cdot\tfrac34=\tfrac{76}{32}$ |
    | đúng | $\tA2+\tB{\tfrac12}\max_a\tD{q_*(\mathrm N,a)}=\tfrac{104}{32}$ |

- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** DQN dùng mạng mục tiêu vừa để chọn vừa để đánh giá hành động ở quan sát kế: đó là ước lượng đơn. DQN kép giao vai chọn cho mạng trực tuyến, có sẵn và đã học từ $\tau_3$ rằng nhanh ở Nóng có giá trị âm, nên nó chọn chậm; mạng mục tiêu báo ba phần tư cho chậm. Hai mạng không độc lập, vì mạng mục tiêu là bản sao trễ của mạng trực tuyến; Mệnh đề 09.4 chỉ cho định hướng. DQN kép bỏ phần $\tfrac{15}{16}-\tfrac34$ do chọn nhanh, nên hai mục tiêu cách nhau $\tfrac3{32}$. Cả hai thấp hơn mục tiêu đúng: phần thiếu so với giá trị đúng $\tfrac52$ của chậm ở Nóng là sai số chung của các giá trị ở Nóng, vẫn còn. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 5 (ý tưởng với "tương tự … nhưng khác ở …" và một mục tiêu tính tay); chốt rà ghi chú (hai mục tiêu dưới $\tfrac{13}4$); NT30. **Mục tiêu:** 2. **Liên kết:** ← Mệnh đề 09.4; → Định nghĩa 09.5.
- **Bước tiến:** Ghép hai vai của ước lượng kép với hai mạng có sẵn của DQN.
- **Quyết định:** sửa (trang cũ `L09-08` đặt sau định nghĩa; nay ý tưởng đứng trước, số xe đua; v2 ghép vai bản $A$, bản $B$ với hai mạng, bỏ dòng kết theo T22).

#### `L09-2-08` Mục tiêu DQN kép
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="dqn-kep"`. Mã dàn ý B08 (Định nghĩa 09.5).
- **Mặt trang:**
  - "Chỉ số hạng bootstrap đổi."
  - hiển thị: $$\tC{y_i}=\underbrace{\tA{R_i}}_{(1)}+\tB\gamma\,\underbrace{(1-Z_i)}_{(2)}\,\underbrace{\tD{Q_{\tC{\theta^-}}(O'_i,a^*_i)}}_{(3)},\qquad a^*_i=\arg\max_{a'}\tD{Q_\theta(O'_i,a')}$$
  - chú giải: "(1) phần thưởng · (2) mặt nạ kết thúc · (3) mạng mục tiêu đánh giá $a^*_i$"
  - hiển thị: $$\tau_0:\quad a^*=\mathrm{ch},\qquad \tC y=\tA2+\tB{\tfrac12}\cdot1\cdot\tfrac34=\tfrac{19}8$$
  - "**Trực quan.** Mạng trực tuyến chọn, mạng mục tiêu báo giá trị."
- **Số đếm:** ≈ 32 (đo); trần 40.
- **Ghi chú diễn giả:** Mục tiêu DQN kép giữ phần thưởng và mặt nạ kết thúc của DQN; chỉ số hạng thứ ba đổi. Hành động $a^*_i$ là hành động mạng trực tuyến cho giá trị lớn nhất ở quan sát kế, hòa thì chọn hành động đứng trước; giá trị đọc ở mạng mục tiêu tại đúng hành động đó. Cả $a^*_i$ lẫn mục tiêu được tính mà không lấy gradient, và mục tiêu là hằng trong hàm mất mát trên lô của Bài 08. Cờ cắt ngắn không vào mục tiêu. (≈ 115 âm tiết)
- **Lý do:** NT31 (công thức trung tâm của mạch: ba số hạng có nhãn, dòng thay số, dòng "Trực quan."); NT-RL-19 (khái niệm gọn). **Mục tiêu:** 2. **Liên kết:** ← ý tưởng; → listing.
- **Bước tiến:** Phát biểu mục tiêu DQN kép cùng ý nghĩa từng số hạng.
- **Quyết định:** sửa (trang cũ `L09-07`; v2 viết lại câu nối và dòng "Trực quan." thành câu đủ nghĩa, B13).

#### `L09-2-10` Thuật toán DQN kép
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="dqn-kep"`, `data-vai="chinh"`. Mã dàn ý B09 (Thuật toán 09.6).
- **Mặt trang:**
  - listing (`algo-listing`), thân chính, 14 dòng:
    ```
    DQN-KÉP(Tenv)   ▷ γ, εt, α, N, |B|, Nstart ≥ |B|, F, C cho trước
    1  θ ← θ0; θ⁻ ← θ; D ← ∅; kopt ← 0; quan sát O
    2  với t = 1, …, Tenv:
    2.1    A ← CHỌN-ε-THAM-LAM(qθ(O), εt); thực hiện A, quan sát R, O′, Z, U
    2.2    LƯU-MẪU(D, (O, A, R, O′, Z, U), N)
    2.3    nếu Z = 1 hay U = 1: O ← quan sát đầu lượt mới; ngược lại O ← O′
    2.4    nếu |D| ≥ Nstart và t mod F = 0:
    2.4.1      B ← RÚT-LÔ(D, |B|)
    2.4.2      yi ← MỤC-TIÊU-DQN-KÉP(Ri, O′i, Zi, θ, θ⁻, γ), i ∈ B   [đổi]
    2.4.3      θ ← BƯỚC-GRADIENT(θ, B, y, α); kopt ← kopt + 1
    2.4.4      ĐỒNG-BỘ(θ⁻, θ, kopt, C)
    3  trả θ   ▷ dòng tô: dòng đổi so với DQN
    ```
- **Số đếm:** ≈ 32 (đo); trần 40.
- **Ghi chú diễn giả:** Đây là Thuật toán 09.6. Thân chính giống hệt DQN của Bài 08: vòng thu thập ở dòng 2.1 đến 2.3, vòng tối ưu ở dòng 2.4 khi bộ nhớ có ít nhất $N_{\mathrm{start}}$ mẫu và $t$ chia hết cho $F$. Chỉ dòng 2.4.2 đổi: nó gọi hàm mục tiêu mới. Các hàm con lưu mẫu, rút lô, bước gradient, đồng bộ và chọn ε-tham lam giữ như Thuật toán 08.12. Mẫu lưu quan sát kế trước khi đặt lại, vì quan sát đầu của lượt mới không là quan sát kế của chuyển cuối.
- **Lý do:** NT-RL-14 bước 6 (listing thân chính và hàm con, dòng đổi tô); bài học Bài 07 (tách thân chính và hàm con). **Mục tiêu:** 2. **Liên kết:** ← mục tiêu DQN kép; → hàm con `L09-2-10b`.
- **Bước tiến:** Đặt mục tiêu mới vào thuật toán, đổi đúng một dòng.
- **Quyết định:** sửa (trang cũ `L09-09` viết lại toàn bộ thuật toán không tô dòng đổi; v2 thêm "Đầu vào:/Đầu ra:" và chú thích `▷` cho mọi siêu tham số).
- **Quyết định:** sửa — listing hai cột cao 1030 px, deck cuối tách thành `L09-2-10` (thân chính) và `L09-2-10b` (hàm con, ký hiệu, đầu vào và đầu ra); mạch 2 thành 22 trang, xem review-log G5.

#### `L09-2-10b` Thuật toán DQN kép: hàm con mới
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="dqn-kep"`, `data-vai="chinh"`, `class="listing compact"`. Mã dàn ý B09 (Thuật toán 09.6, phần hàm con).
- **Mặt trang:**
  - hai cột (`algo-listing-cols`):
    - listing (`algo-listing`), hàm con mới:
      ```
      MỤC-TIÊU-DQN-KÉP(r, o′, z, θ, θ⁻, γ)
      1  nếu z = 1: trả r
      2  a* ← argmax_a′ [qθ(o′)]a′
         ▷ hòa: hành động đứng trước
      3  trả r + γ [qθ⁻(o′)]a*
      ```
    - listing (`algo-listing`), khối ký hiệu:
      ```
      ▷ N: sức chứa D; |B|: cỡ lô
      ▷ Nstart: số mẫu trước khi học
      ▷ F: số bước giữa hai lần tối ưu
      ▷ C: số lần tối ưu giữa hai lần đồng bộ
      ▷ Z: cờ kết thúc; U: cờ cắt ngắn
      ▷ kopt: số lần tối ưu đã làm
      ```
  - "**Đầu vào:** môi trường, số bước $T_{\mathrm{env}}$, siêu tham số của DQN."
  - "**Đầu ra:** $\theta$."
  - "Chỉ dòng 2.4.2 đổi; trong hàm con, dòng 2 là bản $A$, dòng 3 là bản $B$."
- **Số đếm:** đo lại bằng `deck_lint.py` trên deck cuối; trần 40.
- **Ghi chú diễn giả:** Hàm con mới có ba dòng. Mẫu kết thúc trả phần thưởng. Ngược lại, mạng trực tuyến chọn hành động cực đại ở quan sát kế, hòa thì chọn hành động đứng trước: đó là vai bản $A$. Mạng mục tiêu cho giá trị tại đúng hành động đó: đó là vai bản $B$. Cột phải nhắc ý nghĩa các siêu tham số của DQN; $\gamma$ là hệ số chiết khấu, $\varepsilon_t$ là lịch thăm dò, $\alpha$ là bước học. Hai bộ đếm khác nhau: $t$ đếm bước môi trường, $k_{\mathrm{opt}}$ đếm bước tối ưu.
- **Lý do:** NT-RL-14 bước 6 (hàm con có dòng đổi); mục 1.10 (≤ 14 dòng mỗi cột). **Mục tiêu:** 2. **Liên kết:** ← thân chính `L09-2-10`; → chạy tay.
- **Bước tiến:** Nêu hàm mục tiêu mới, chỗ duy nhất DQN kép khác DQN.
- **Quyết định:** sửa — trang mới, tách từ `L09-2-10` vì listing hai cột cao 1030 px, xem review-log G5.

#### `L09-2-11` Chạy tay DQN kép: bước $t=5$, mục tiêu trên lô $\{\tau_2,\tau'_0\}$
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="dqn-kep"`. Mã dàn ý B10 (Ví dụ 09.6, bước $t=5$, mục tiêu).
- **Mặt trang:**
  - "**Nhắc lại:** sau $t=4$, $\theta=(\tfrac38;-\tfrac{129}{64})$, $\tC{\theta^-}=(\tfrac38;\tfrac{15}{32})$; $N=4,\ \lvert B\rvert=2,\ \alpha=\tfrac14,\ C=2$."
  - bảng `trace calc` (hàng hiện dần 1–5; cột "Dòng" là dòng của listing `L09-2-10`; "2.4.2: 2" là dòng 2 của hàm con MỤC-TIÊU-DQN-KÉP, gọi ở dòng 2.4.2):

    | Dòng | Phép tính | Kết quả |
    |---|---|---|
    | 2.1 | $O=\mathrm M$ (dòng 2.3 đặt lại sau $\tau_3$); $\tD{\mathbf q_\theta(1)}$: tham lam chọn chậm, như lượt 2; $\tA R=1$ | $\tau'_0=(\mathrm M,\mathrm{ch},1,\mathrm M)$ |
    | 2.2, 2.4.1 | LƯU-MẪU ghi $\tau'_0$ đè $\tau_0$; RÚT-LÔ (lô cho sẵn) | lô $\{\tau_2,\tau'_0\}$ |
    | 2.4.2: 2 | $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$: $\tD{\mathbf q_\theta(2)}=(\tfrac34;-\tfrac{129}{32})$ | $a^*=\mathrm{ch}$ |
    | 2.4.2: 3 | $\tC y=\tA2+\tB{\tfrac12}\tD{Q_{\tC{\theta^-}}(2,\mathrm{ch})}=\tA2+\tB{\tfrac12}\cdot\tfrac34$ | $\tfrac{19}8$ |
    | 2.4.2: 2, 3 | $\tau'_0$: $\tD{\mathbf q_\theta(1)}=(\tfrac38;-\tfrac{129}{64})$, $a^*=\mathrm{ch}$; $\tC y=\tA1+\tB{\tfrac12}\cdot\tfrac38$ | $\tfrac{19}{16}$ |

- **Số đếm:** ≈ 33 (đo; `deck_lint.py` còn đếm công thức trong ô bảng); trần 40.
- **Ghi chú diễn giả:** Đây là bước đầu tiên DQN kép tách khỏi DQN. Ở $t=2$ và $t=3$, mạng mục tiêu bằng không nên mục tiêu không phụ thuộc hành động được chọn; ở $t=4$, mạng mục tiêu vừa đồng bộ nên hai thuật toán cho cùng $\theta$. Sau $\tau_3$, mẫu kết thúc, nên dòng 2.3 đặt quan sát về đầu lượt mới, Mát. Ở $t=5$, $\mathbf q_\theta(1)=(\tfrac38;-\tfrac{129}{64})$, nên hành động tham lam là chậm, đúng hành động của lượt 2 đã ghi; như Ví dụ 08.11, ví dụ dùng hành động đã ghi thay cho lần rút ngẫu nhiên của CHỌN-ε-THAM-LAM, và RÚT-LÔ trả lô cho sẵn $\{\tau_2,\tau'_0\}$. Bộ nhớ chứa bốn mẫu, nên LƯU-MẪU ghi chuyển đầu của lượt 2 đè lên $\tau_0$, mẫu cũ nhất. Ở $\tau_2$, mạng trực tuyến chọn chậm ở Nóng vì $\tfrac34>-\tfrac{129}{32}$; mạng mục tiêu báo ba phần tư cho chậm. Ở $\tau'_0$, mạng trực tuyến chọn chậm ở Mát, và mạng mục tiêu báo $\tfrac38$ cho chậm ở Mát, vì $o(\mathrm M)=1$. DQN kép chọn chậm ở Mát dù nhanh tốt hơn, vì $\theta_{\mathrm{nh}}$ dùng chung cho hai trạng thái. (≈ 160 âm tiết)
- **Lý do:** NT23 (một hàng mỗi bước, mỗi hàng một dòng của listing); NT-RL-14 bước 6 (chạy tay ngay sau listing, mọi hàm con có mặt); chốt dàn ý (bắt đầu từ trạng thái sau $t=4$, "Nhắc lại:" $\theta$, $\theta^-$). **Mục tiêu:** 2. **Liên kết:** ← listing; → cập nhật trên cùng lô.
- **Bước tiến:** Tính mục tiêu DQN kép qua mọi dòng của listing ở bước đầu tiên hai thuật toán tách nhau.
- **Quyết định:** tách (v1 là một trang sáu hàng; v2 thêm các dòng 2.1, 2.2, 2.4.1 và 2.4.4 theo B8, nên tách thành mục tiêu `L09-2-11` và cập nhật `L09-2-12`; chốt C11; v3 đưa siêu tham số của ví dụ vào "Nhắc lại:", dòng 2.1 nêu lý do $O=\mathrm M$ và hành động chậm, câu nối chuyển xuống ghi chú diễn giả để giữ trần).

#### `L09-2-12` Chạy tay DQN kép: bước $t=5$, cập nhật
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="dqn-kep"`. Mã dàn ý B10, B11 (Ví dụ 09.6, bước $t=5$, cập nhật; DQN ở cùng bước).
- **Mặt trang:**
  - "Mỗi sai số đổi một tọa độ."
  - "**Nhắc lại:** mỗi mẫu cộng $\tfrac\alpha{\lvert B\rvert}\delta=\tfrac18\delta$ vào tọa độ của hành động, vì $o(\mathrm M)=1$."
  - bảng `trace calc` (hàng hiện dần 1–5):

    | Dòng | Phép tính | Kết quả |
    |---|---|---|
    | 2.4.3 | $\delta=\tC y-\tD q$: $\tfrac{19}8-(-\tfrac{129}{64})$ và $\tfrac{19}{16}-\tfrac38$ | $(\tfrac{281}{64};\tfrac{13}{16})$ |
    | 2.4.3 | $\tau'_0$ làm chậm: $\theta_{\mathrm{ch}}=\tfrac38+\tfrac18\cdot\tfrac{13}{16}$ | $\tfrac{61}{128}$ |
    | 2.4.3 | $\tau_2$ làm nhanh: $\theta_{\mathrm{nh}}=-\tfrac{129}{64}+\tfrac18\cdot\tfrac{281}{64}$ | $-\tfrac{751}{512}$ |
    | 2.4.4 | $k_{\mathrm{opt}}=4$, $C=2$: $\tC{\theta^-}\leftarrow\theta$ | $(\tfrac{61}{128};-\tfrac{751}{512})$ |
    | DQN | cùng lô: $\tC y=(\tfrac{79}{32};\tfrac{79}{64})$, $\delta=(\tfrac{287}{64};\tfrac{55}{64})$ | $\theta=(\tfrac{247}{512};-\tfrac{745}{512})$ |

- **Số đếm:** ≈ 34 (đo); trần 40.
- **Ghi chú diễn giả:** Dự đoán của $\tau_2$ là giá trị mạng trực tuyến cho nhanh ở Mát, âm $\tfrac{129}{64}$; dự đoán của $\tau'_0$ là giá trị cho chậm ở Mát, ba phần tám. Bước học là một phần tư; hàm mất mát lấy trung bình trên lô hai mẫu, nên mỗi mẫu nhận một nửa bước học, một phần tám. Ở Mát, $o=1$: $\tau'_0$ làm chậm nên chỉ đổi $\theta_{\mathrm{ch}}$, $\tau_2$ làm nhanh nên chỉ đổi $\theta_{\mathrm{nh}}$. Tính lại: $\tfrac{48}{128}+\tfrac{13}{128}=\tfrac{61}{128}$ và $-\tfrac{1032}{512}+\tfrac{281}{512}=-\tfrac{751}{512}$. Đây là lần tối ưu thứ tư, chia hết cho hai, nên mạng mục tiêu chép mạng trực tuyến. Hàng cuối: DQN lấy $\tfrac{15}{16}$ ở Nóng và $\tfrac{15}{32}$ ở Mát, mục tiêu lớn hơn, nên cả hai tọa độ lớn hơn. (≈ 165 âm tiết)
- **Lý do:** NT23; NT-RL-14 bước 6; hàng DQN thay trang so sánh B11 (thứ tự cắt; mục 7, lệch 5). **Mục tiêu:** 2. **Liên kết:** ← mục tiêu trên lô; → cài đặt.
- **Bước tiến:** Hoàn tất bước đó và so tham số với DQN.
- **Quyết định:** tách (phần cập nhật của `L09-2-11` v1, thêm dòng 2.4.4 và quy tắc cập nhật từng tọa độ).

#### `L09-2-13` Cài đặt DQN kép
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-bai-toan="1"`, `data-thuat-toan="dqn-kep"`. Mã dàn ý B12 (Nhận xét 09.8).
- **Mặt trang:**
  - `ul`:
    - "Ba lần tính xuôi (forward pass), hai lần sau không gradient."
    - "`argmax` của mạng trực tuyến chọn; mạng mục tiêu báo giá trị."
    - "Đọc giá trị ở mạng trực tuyến lại thành cực đại."
- **Số đếm:** ≈ 34 (đo); trần 40.
- **Ghi chú diễn giả:** Mỗi bước tối ưu có ba lần tính xuôi, DQN chỉ cần hai: mạng trực tuyến trên quan sát của lô để lấy dự đoán, có gradient; hai lần sau nằm trong `torch.no_grad()`: mạng trực tuyến trên quan sát kế để chọn hành động; mạng mục tiêu trên quan sát kế để đánh giá. Hàm `argmax` chỉ trả chỉ số; giá trị tại chỉ số đó phải đọc từ mạng mục tiêu (trong notebook bằng `gather`), vì đọc từ mạng trực tuyến cho lại ước lượng đơn và đưa gradient vào mục tiêu. Phần bootstrap nhân với một trừ cờ kết thúc; cờ cắt ngắn không vào mục tiêu. Trong notebook, hàm `dqn_loss` có tùy chọn `double`; hàm mất mát lấy trung bình bình phương, không có một phần hai. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 7 (chỉ điểm cài đặt, không đoạn mã; tên hàm của ghi chú). **Mục tiêu:** 2. **Liên kết:** ← chạy tay; → Atari.
- **Bước tiến:** Nêu cách viết mã để mục tiêu không nhận gradient.
- **Quyết định:** thêm (bản cũ không có trang cài đặt; v2 bỏ tên hàm khỏi mặt trang, chỉ giữ tên hàm của ghi chú trong ghi chú diễn giả, lệch 12).

#### `L09-2-14` So sánh DQN và DQN kép trên Atari
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="dqn-kep"`. Mã dàn ý B13 (Nhận xét 09.9, phần chi phí và kết quả).
- **Mặt trang:**
  - "DQN kép thêm một lần tính xuôi, không thêm tham số hay bộ nhớ."
  - bảng:

    | Điểm chuẩn hóa theo người chơi, 49 trò | DQN | DQN kép |
    |---|---:|---:|
    | trung vị | $93{,}5\%$ | $114{,}7\%$ |
    | trung bình | $241{,}1\%$ | $330{,}3\%$ |

  - "Hai thuật toán dùng cùng siêu tham số đã chỉnh cho DQN."
  - "Bản thứ hai là mạng mục tiêu có sẵn, bản sao trễ của mạng trực tuyến."
- **Số đếm:** ≈ 56 (đo); trần 80 (trang so sánh).
- **Ghi chú diễn giả:** Nguồn: van Hasselt và cộng sự (2016), Bảng 1 và Bảng 2. Với lượt bắt đầu từ trạng thái do người chơi tạo, trung vị là $47{,}5\%$ ở DQN và $88{,}4\%$ ở DQN kép, và $116{,}7\%$ với DQN kép đã chỉnh siêu tham số. Ở Pong, DQN đạt chính sách tối ưu dù hơi đánh giá cao. Notebook của bài chạy tám hạt giống; hiệu giữa hai thuật toán trên CartPole, Lunar Lander và Flappy Bird không có ý nghĩa thống kê, nên kết luận về độ chệch dựa trên Atari. (≈ 135 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (đánh giá có nguồn, có điều kiện, có số); chốt rà ghi chú (không so trên một lần chạy). **Mục tiêu:** 2. **Liên kết:** ← cài đặt; → phạm vi bảo đảm.
- **Bước tiến:** Đánh giá DQN kép bằng số đo có nguồn.
- **Quyết định:** thêm (bản cũ `L09-10` không có số; v2 chuyển hàng lượt bắt đầu từ trạng thái người chơi và nguồn sang ghi chú diễn giả, câu Asterix sang `L09-1-07`; chốt C5, C7).

#### `L09-2-09` Tính đúng: phạm vi bảo đảm của DQN kép
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="dqn-kep"`. Mã dàn ý B08 (Hệ quả 09.7).
- **Mặt trang:**
  - "**Kết luận:** với $Z_i=0$, mục tiêu DQN kép $\le$ mục tiêu DQN; bằng khi hai mạng chọn cùng hành động."
  - "**Chứng minh.** Nhân $\tB\gamma$, cộng $\tA{R_i}$ hai vế:"
  - hiển thị: $$\tD{Q_{\tC{\theta^-}}(O'_i,a^*_i)}\le\max_{a'}\tD{Q_{\tC{\theta^-}}(O'_i,a')}$$
  - "Trường hợp riêng $\tC{\theta^-}=\theta$ (đầu $t=4$), trên $\tau_0$:"
  - hiển thị: $$\tC{\theta^-}=\theta=(\tfrac38;\tfrac{15}{32}):\quad a^*=\mathrm{nh},\quad \tC y=\tA2+\tB{\tfrac12}\cdot2\cdot\tfrac{15}{32}=\tfrac{79}{32}$$
  - "Giữa hai lần đồng bộ, $\tC{\theta^-}$ là $\theta$ cũ, nên có thể chệch lên."
- **Số đếm:** ≈ 49 (đo); trần 50 (trang "Tính đúng", không hình).
- **Ghi chú diễn giả:** Giá trị của một hành động không lớn hơn cực đại trên mọi hành động, cùng một mạng. Dấu bằng xảy ra khi hành động mạng trực tuyến chọn cũng là một hành động cực đại của mạng mục tiêu. Khi hai mạng trùng nhau, hành động được chọn là cực đại của chính mạng đánh giá, nên hai mục tiêu bằng nhau. Ngay sau mỗi lần đồng bộ, bước tối ưu kế tiếp của DQN kép tính đúng các mục tiêu của DQN; hai thuật toán chỉ tách khi mạng trực tuyến đã đi khỏi mạng mục tiêu. Khi $Z_i=1$, hai mục tiêu cùng bằng phần thưởng. (≈ 145 âm tiết)
- **Lý do:** quan hệ "trường hợp riêng" trên mặt trang (yêu cầu tác giả: DQN kép với $\theta^-=\theta$ trùng mục tiêu DQN); TB28; kết quả mà câu hỏi `L09-2-19` dùng. **Mục tiêu:** 2. **Liên kết:** ← Atari; → Q-learning kép.
- **Bước tiến:** So mục tiêu mới với mục tiêu DQN: không lớn hơn, bằng khi hai mạng trùng.
- **Quyết định:** thêm (bản cũ không có Hệ quả 09.7; v2 thêm dòng cuối, B2; v3 gọi đúng tên dòng cuối: bước 4 vừa đồng bộ là trường hợp riêng $\theta^-=\theta$ của mục tiêu DQN kép, không phải phi ví dụ, vì nó thỏa mọi giả thiết của Định nghĩa 09.5).
- **Quyết định:** sửa — deck cuối dời trang ra sau `L09-2-14` (`data-buoc="danh-gia"`), đổi tiêu đề thành "Tính đúng: phạm vi bảo đảm của DQN kép", bỏ câu mở, thêm dòng thay số $\tfrac{79}{32}$ và dòng "chệch lên giữa hai lần đồng bộ". Ghi chú diễn giả trên deck thêm số $t=4$ và Nhận xét 09.9, xem review-log G5.

#### `L09-2-15` Q-learning kép dạng bảng (Double Q-learning): giới hạn và ý tưởng
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning-kep"`. Mã dàn ý B15 (ghi chú §2.5, đoạn mở; Ví dụ 09.7, đoạn so sánh).
- **Mặt trang:**
  - "Q-learning cũng dùng một bảng cho hai vai."
  - hiển thị: $$\begin{aligned}\tau_0:&\ \tD{Q(\mathrm M,\mathrm{nh})}=0+\tfrac14\bigl(\tA2+\tB{\tfrac12}\max(0;0)-0\bigr)=\tfrac12\\ \tau_1:&\ \tC y=\tA1+\tB{\tfrac12}\max\bigl(\tD{Q(\mathrm M,\mathrm{ch})};\tD{Q(\mathrm M,\mathrm{nh})}\bigr)=\tA1+\tB{\tfrac12}\cdot\tfrac12=\tfrac54\end{aligned}$$
  - "Một bảng vừa chọn vừa báo $\tfrac12$ vừa ghi từ $\tau_0$."
  - hình: `double-q-cross-slide.svg` (đã vẽ; rộng 760 px); alt: "Một mẫu chuyển đi vào đồng xu một phần hai. Nhánh trên: Q1 chọn a sao ở trạng thái kế, Q2 đánh giá, cập nhật Q1. Nhánh dưới đối xứng: Q2 chọn, Q1 đánh giá, cập nhật Q2. Ở mỗi nhánh, bảng còn lại giữ nguyên."
  - "Khác DQN kép: bản thứ hai là bảng học riêng, không là bản sao trễ."
- **Số đếm:** ≈ 34 (đo; hình đã có, không nhãn dài); trần 40.
- **Ghi chú diễn giả:** Q-learning một bảng trên lượt 1: sau $\tau_0$, giá trị của nhanh ở Mát là một nửa, và mục tiêu của $\tau_1$ lấy ngay giá trị đó trong phép cực đại. Q-learning kép của van Hasselt (2010), có trước DQN kép (2016), giữ hai bảng; ở mỗi bước, một đồng xu chọn bảng được cập nhật. Bảng được cập nhật chọn hành động ở trạng thái kế, bảng kia đánh giá. Hai bảng vẫn phụ thuộc nhau, vì mục tiêu của bảng này lấy giá trị của bảng kia, nên Mệnh đề 09.4 chỉ cho định hướng. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 vòng rút gọn (giới hạn có số của Q-learning một bảng, ý tưởng); tên tiếng Anh ở tiêu đề (VP-RL-11). **Mục tiêu:** 2. **Liên kết:** ← phạm vi bảo đảm; → listing.
- **Bước tiến:** Đưa cùng nguyên tắc về Q-learning dạng bảng, với bản thứ hai học riêng.
- **Quyết định:** sửa (trang cũ `L09-11` nêu ý tưởng không có giới hạn bằng số; v2 thêm sơ đồ thuật toán thay câu mô tả, B16, và gọi đúng tên "Q-learning kép dạng bảng", chốt C8).

#### `L09-2-16` Thuật toán Q-learning kép
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning-kep"`, `data-vai="phu"`. Mã dàn ý B15 (Thuật toán 09.10).
- **Mặt trang:**
  - listing hai cột (`algo-listing-cols code-left`):
    - listing (`algo-listing`), thân chính (cấu trúc của Thuật toán 06.22, Q-LEARNING; dòng 1, 2.2 và 2.3 tô vì đổi):
      ```
      Q-LEARNING-KÉP(γ, K, L), với ε và α ở Đầu vào
      1  Q1(s, a) ← 0, Q2(s, a) ← 0 với mọi cặp                      [đổi]
      2  lặp K lần:
      2.1    bắt đầu lượt: quan sát S0; t ← 0
      2.2    At ← CHỌN-ε-THAM-LAM(Q1 + Q2, St, ε)   ▷ dùng cả hai bảng   [đổi]
             thực hiện At, quan sát Rt+1, St+1
      2.3    với xác suất ½: CẬP-NHẬT-KÉP(Q1, Q2, St, At, Rt+1, St+1)   [đổi]
             ngược lại: CẬP-NHẬT-KÉP(Q2, Q1, St, At, Rt+1, St+1)
      2.4    nếu St+1 kết thúc hoặc t + 1 = L: sang lượt mới
             ngược lại: t ← t + 1, quay lại dòng 2.2
      3  trả Q1, Q2   ▷ chính sách: tham lam theo Q1 + Q2
      ```
    - listing (`algo-listing`), hàm con:
      ```
      CẬP-NHẬT-KÉP(Qu, Qe, s, a, r, s′)   ▷ Qu cập nhật và chọn; Qe đánh giá
      1  nếu s′ kết thúc: y ← r
         ngược lại: a* ← argmax_a′ Qu(s′, a′)   ▷ hòa: hành động đứng trước
                    y ← r + γ Qe(s′, a*)
      2  Qu(s, a) ← Qu(s, a) + α [y − Qu(s, a)]
      ```
  - "**Đầu vào:** như Q-learning: số lượt $K$, số bước tối đa $L$ mỗi lượt, $\alpha,\gamma,\varepsilon$. **Đầu ra:** $Q_1,Q_2$."
  - "Dòng tô đổi so với Q-learning; $Q_u$: bảng cập nhật và chọn, $Q_e$: bảng đánh giá."
- **Số đếm:** ≈ 34 (đo); trần 40.
- **Ghi chú diễn giả:** Thân chính giữ cấu trúc của Q-learning ở Thuật toán 06.22: $K$ lượt, mỗi lượt tối đa $L$ bước. Ba dòng đổi: dòng 1 khởi tạo hai bảng; dòng 2.2 chọn ε-tham lam theo tổng hai bảng, dùng thông tin của cả hai; dòng 2.3 tung đồng xu. Mỗi bước, đồng xu chọn bảng được cập nhật; hàm con nhận bảng cập nhật ở vị trí đầu và bảng đánh giá ở vị trí thứ hai. Trong hàm con, bảng cập nhật chọn hành động cực đại ở trạng thái kế, hòa thì chọn hành động đứng trước, và bảng kia cho giá trị. Cài đặt của ghi chú là hàm `double_q_update`, với bảng lưu thành danh sách giá trị theo hành động. (≈ 110 âm tiết)
- **Lý do:** NT-RL-14 vòng rút gọn (listing chỉ tô dòng đổi; điểm cài đặt ở ghi chú diễn giả). **Mục tiêu:** 2. **Liên kết:** ← ý tưởng; → chạy tay.
- **Bước tiến:** Cho thuật toán Q-learning kép đủ dòng.
- **Quyết định:** sửa (trang cũ `L09-12` đứng sau ví dụ; nay listing trước, chạy tay ngay sau; v2 đánh số đủ dòng 2.1–2.2.3 và thêm "Đầu vào:/Đầu ra:"; v3 viết lại theo cấu trúc của Thuật toán 06.22 như Thuật toán 09.10: tên `Q-LEARNING-KÉP(γ, K, L)`, vòng "lặp $K$ lần" với cận bước $L$, dòng đổi 2.2 và 2.3 như ghi chú, bỏ chữ $M$ cho MDP).

#### `L09-2-17` Chạy tay Q-learning kép trên lượt 1
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning-kep"`. Mã dàn ý B16 (Ví dụ 09.7).
- **Mặt trang:**
  - "Đồng xu chọn $Q_1,Q_2,Q_1,Q_2$; $\alpha=\tfrac14$, hòa chọn chậm."
  - bảng `trace calc` (hàng hiện dần 1–4; cột cuối là Q-learning một bảng):

    | Bước | Cập nhật | $a^*$ | $\tC y$ | Giá trị mới | $\tC y$, một bảng | Giá trị, một bảng |
    |---:|---|---|---|---|---|---|
    | $\tau_0$ | $Q_1$ | chậm | $\tA2+\tB{\tfrac12}\tD{Q_2(\mathrm N,\mathrm{ch})}=2$ | $\tD{Q_1(\mathrm M,\mathrm{nh})}=\tfrac12$ | $2$ | $\tfrac12$ |
    | $\tau_1$ | $Q_2$ | chậm | $\tA1+\tB{\tfrac12}\tD{Q_1(\mathrm M,\mathrm{ch})}=1$ | $\tD{Q_2(\mathrm N,\mathrm{ch})}=\tfrac14$ | $\tfrac54$ | $\tfrac5{16}$ |
    | $\tau_2$ | $Q_1$ | chậm | $\tA2+\tB{\tfrac12}\cdot\tfrac14=\tfrac{17}8$ | $\tfrac12+\tfrac14(\tfrac{17}8-\tfrac12)=\tfrac{29}{32}$ | $\tfrac{69}{32}$ | $\tfrac{117}{128}$ |
    | $\tau_3$ | $Q_2$ | — | $\tA{-10}$ | $\tD{Q_2(\mathrm N,\mathrm{nh})}=-\tfrac52$ | $\tA{-10}$ | $-\tfrac52$ |

  - (hiện dần 5) "Hết lượt, Q-learning kép cho giá trị nhỏ hơn: $\tfrac{29}{32}<\tfrac{117}{128}$, $\tfrac14<\tfrac5{16}$."
- **Số đếm:** ≈ 34 (đo); trần 40.
- **Ghi chú diễn giả:** Hàng một: bảng $Q_1$ chọn ở Nóng, cả hai giá trị bằng không nên chọn chậm; bảng $Q_2$ đánh giá bằng không, mục tiêu bằng hai. Hàng hai: bảng $Q_2$ chọn ở Mát, bảng $Q_1$ đánh giá chậm bằng không, nên mục tiêu là một, trong khi một bảng dùng giá trị một nửa vừa ghi và cho năm phần tư. Hàng ba: bảng $Q_1$ chọn chậm ở Nóng, bảng $Q_2$ báo một phần tư từ hàng hai. Hàng bốn: chuyển kết thúc, mục tiêu là phần thưởng. Hết lượt, cả hai giá trị của Q-learning kép thấp hơn: bảng chọn khác bảng đánh giá, nên giá trị $\tfrac12$ vừa ghi của nhanh không được chọn; $\tfrac{29}{32}$ bằng $\tfrac{116}{128}$. Q-learning kép không phải lúc nào cũng cho mục tiêu thấp hơn. (≈ 145 âm tiết)
- **Lý do:** NT-RL-14 vòng rút gọn (chạy tay trên cùng dữ liệu, cột của công cụ trước cạnh bên); NT23. **Mục tiêu:** 2. **Liên kết:** ← listing; → phạm vi.
- **Bước tiến:** Chạy tay Q-learning kép, so với Q-learning trên cùng lượt.
- **Quyết định:** sửa (trang cũ `L09-13` dùng ví dụ khác; nay lượt 1; v2 tách cột của Q-learning một bảng thành mục tiêu và giá trị, dòng kết thành câu đủ nghĩa, B13).

#### `L09-2-18` So sánh phạm vi bảo đảm của DQN kép và Q-learning kép
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-bai-toan="1"`, `data-thuat-toan="q-learning-kep"`. Mã dàn ý B14, B16 (Nhận xét 09.9, phần giới hạn; ghi chú §2.5, đoạn hội tụ).
- **Mặt trang:**
  - "Hai bản không độc lập."
  - bảng:

    | | Có bảo đảm | Không có bảo đảm |
    |---|---|---|
    | DQN kép | mục tiêu không lớn hơn mục tiêu DQN (mọi mẫu) | không chệch lên: $\tC{\theta^-}$ chép trễ $\theta$; hội tụ: xấp xỉ hàm, bootstrap, học khác chính sách |
    | Q-learning kép | hội tụ tới $\tD{q_*}$ khi MDP hữu hạn, ergodic, hai bảng cập nhật vô hạn lần ở mọi cặp, bước học $\alpha_t$ thỏa $\sum_t\alpha_t=\infty$, $\sum_t\alpha_t^2<\infty$ | không chệch xuống |

  - "Ở $\tau'_0$, mục tiêu đúng là $\tfrac{11}4$: DQN kép ($\tfrac{76}{64}$) xa hơn DQN ($\tfrac{79}{64}$)."
- **Số đếm:** ≈ 79 (đo); trần 80 (trang so sánh).
- **Ghi chú diễn giả:** Mệnh đề về ước lượng kép cần hai bản độc lập; mạng mục tiêu là bản sao trễ của mạng trực tuyến và học trên cùng bộ nhớ, nên mệnh đề chỉ cho hướng giảm độ chệch, không cho số; điều có bảo đảm là Hệ quả 09.7: trên mọi mẫu, mục tiêu DQN kép không lớn hơn mục tiêu DQN. Xấp xỉ hàm, bootstrap và học khác chính sách là bộ ba bất ổn của Bài 08: khi cả ba cùng có mặt, không có bảo đảm hội tụ. Trên CartPole, Tình huống 09.1 của ghi chú cho giá trị ở quan sát đầu $114{,}2$ với DQN và $109{,}5$ với DQN kép, cả hai trên cận $100$. Q-learning kép hội tụ với xác suất một tới $q_*$ (van Hasselt 2010, Định lý 1) khi MDP hữu hạn và ergodic, $\gamma<1$, hai bảng được cập nhật vô hạn lần ở mọi cặp, bước học thỏa điều kiện Robbins–Monro trên mặt trang (tổng các bước vô hạn, tổng bình phương hữu hạn) và phương sai phần thưởng hữu hạn. Bộ nhớ gấp đôi, tính toán mỗi bước như Q-learning. Ở $\tau'_0$: $\tfrac{11}4=1+\tfrac12\cdot\tfrac72$; DQN $1+\tfrac12\cdot\tfrac{15}{32}=\tfrac{79}{64}$, DQN kép $1+\tfrac12\cdot\tfrac38=\tfrac{76}{64}$; mục tiêu thấp hơn chưa chắc đúng hơn. (≈ 165 âm tiết)
- **Lý do:** NT-RL-14 bước 8 cho cả hai thuật toán (DQN kép: phạm vi bảo đảm; Q-learning kép: hội tụ, chi phí); bảng so sánh thay ba đoạn chữ (NT30); ý "mục tiêu thấp hơn không chắc đúng hơn" của trang B11 đã cắt. **Mục tiêu:** 2. **Liên kết:** ← chạy tay Q-learning kép; → câu hỏi.
- **Bước tiến:** Nêu phạm vi bảo đảm của hai thuật toán, trả lời phần "tới đâu" của câu hỏi mạch.
- **Quyết định:** gộp (B14 và dòng đánh giá của B16; mục 7, lệch 6; v2 đưa giả thiết hội tụ của ghi chú vào ô Q-learning kép và lý do vào ô DQN kép, B4, T13; v3: ô "Có bảo đảm" của DQN kép là Hệ quả 09.7, ô Q-learning kép thêm "MDP hữu hạn, ergodic", "hai bảng" và điều kiện bước học viết ra; dòng cuối nói thẳng mục tiêu thấp hơn ở $\tau'_0$ xa giá trị đúng hơn).

#### `L09-2-19` Câu hỏi: DQN kép với đồng bộ sau mỗi bước
- **Dữ liệu:** `data-buoc="cau-hoi"`, `data-bai-toan="1"`. Mã dàn ý B17.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Với $C=1$, sau $t=5$, DQN kép và DQN có cùng $\theta$?"
  - `ol type="A"`: "có" · "không" · "chỉ khi $Z=1$"
  - (hiện dần 1) "**Lời giải:** A. Mỗi lần tối ưu có $\tC{\theta^-}=\theta$, hai mục tiêu bằng nhau; B sai."
- **Số đếm:** ≈ 34 (đo); trần 40.
- **Ghi chú diễn giả:** Với $C=1$, mạng mục tiêu chép mạng trực tuyến sau mỗi lần tối ưu, nên mỗi lần tối ưu kế tiếp bắt đầu với hai mạng trùng nhau. Theo Hệ quả 09.7, khi hai mạng trùng nhau, hai mục tiêu bằng nhau trên mọi mẫu; cùng $\theta$ cùng lô thì cho cùng $\theta$ mới, và hành động cũng chọn bằng cùng $\theta$. Quy nạp theo bước cho cùng $\theta$ ở mọi bước, kể cả $t=5$. Phương án B sai: nó đọc "giảm đánh giá cao" thành "luôn hạ mục tiêu"; Hệ quả 09.7 chỉ cho không lớn hơn, với dấu bằng khi hai mạng chọn cùng hành động. Phương án C nghĩ dấu bằng chỉ xảy ra khi mẫu kết thúc, lúc cả hai mục tiêu bằng phần thưởng. (≈ 175 âm tiết)
- **Lời giải trên hình:** không có hình; lời giải là dòng chữ hiện dần.
- **Lý do:** NT33 (sau ý chính cuối của mạch; phương án theo hiểu nhầm có nguồn ở mục 1.9; câu tự kiểm tra 2 của ghi chú §2, đáp án không in ở trang trước). **Mục tiêu:** 2. **Liên kết:** ← phạm vi; → bài tập.
- **Bước tiến:** Kiểm hiểu quan hệ trường hợp riêng của hai mục tiêu.
- **Quyết định:** thêm (bản cũ không có câu hỏi ở mạch này; v2 thay câu hỏi cũ, vốn hỏi lại kết quả in ở `L09-2-09`, B11).

#### `L09-2-20` Bài tập: Sarsa kỳ vọng kép
- **Dữ liệu:** `data-buoc="bai-tap"`, `data-bai-toan="1"`. Mã dàn ý B18 (Bài tập 09.12, Sutton và Barto Bài tập 6.13).
- **Mặt trang:**
  - "**Câu hỏi:** (Bài tập 09.12) Sarsa kỳ vọng (Expected Sarsa) dùng mục tiêu $\tC y=\tA R+\tB\gamma(1-Z)\sum_a\pi(a\mid S')\,\tD{Q(S',a)}$."
  - "(a) Viết hai phương trình cập nhật của Sarsa kỳ vọng kép với chính sách mục tiêu ε-tham lam, một khi cập nhật $Q_1$, một khi cập nhật $Q_2$; nêu chính sách xây từ bảng nào và kỳ vọng lấy theo bảng nào."
  - "(b) Chứng tỏ khi $\varepsilon=0$ và hành động tham lam duy nhất, hai phương trình thành Q-learning kép."
- **Số đếm:** ≈ 75 (đo); trần 80 (trang "Bài tập" không lời giải).
- **Ghi chú diễn giả:** Bài lấy từ Bài tập 6.13 của Sutton và Barto. Sarsa kỳ vọng thay cực đại bằng trung bình theo chính sách mục tiêu. Câu hỏi cần trả lời: bảng nào dựng chính sách ε-tham lam, bảng nào cho giá trị trong trung bình. Câu (b) kiểm lại rằng Q-learning kép là trường hợp riêng. Lời giải có trong tập bài tập của bài. DQN kép sửa mục tiêu, nhưng hành động vẫn chọn bằng phép cực đại. (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 10. **Mục tiêu:** 2. **Liên kết:** ← câu hỏi; → mạch 3.
- **Bước tiến:** Giao bài luyện cùng nguyên tắc với mục tiêu kỳ vọng.
- **Quyết định:** sửa (trang cũ `X01`, `L09-15` có hai bài; nay một bài của `exercises.md`).

### Mạch 3. Chính sách tham số hóa và định lý gradient chính sách

- **Dòng dẫn (cho người viết, không lên trang):** thay chính sách tham lam bằng một phân phối khả vi theo $\theta$, rồi viết gradient của lợi tức kỳ vọng thành kỳ vọng trên một lượt.
- **Câu chuyện:** Chính sách softmax trên đặc trưng mức nóng cho xác suất chọn nhanh $\Lambda(o(s)\Delta)$, đổi mượt theo $\theta$, và đạt $J\approx2{,}29>2$. Sai phân hữu hạn ước lượng được $\nabla J$ nhưng cần $d+1$ giá trị $J$, mỗi giá trị trung bình trên nhiều lượt. Hàm điểm $\psi_\theta=\nabla\log\pi_\theta$ chỉ cần công thức của chính sách; xác suất quỹ đạo tách thừa số chính sách khỏi thừa số động lực, nên gradient của log xác suất quỹ đạo là tổng hàm điểm. Bỏ phần thưởng trước bước $t$, định lý gradient chính sách cho $\nabla J=\mathbb E[\sum_t\gamma^tG_t\psi_t]$; trên xe đua tại $\theta=0$, ba cách tính cùng cho $\tfrac{414}{289}$.
- **Thứ tự trên deck:** 3-00 → 3-15. Cụm khái niệm: chính sách tham số hóa (đầy đủ, 3-01–3-03), hàm mục tiêu (gọn, 3-04–3-05), hàm điểm (đầy đủ, 3-06–3-08), định lý (3-09–3-13).

#### `L09-3-00` Chính sách tham số hóa và định lý gradient chính sách (điểm vào mạch 3)
- **Dữ liệu:** `section.strand-title`, `id="mach-3"`, `data-buoc="tieu-de-mach"`, `data-mach="chinh"`, `data-bai-toan="2"`. Mã dàn ý C00.
- **Mặt trang:** `h2`: `span.strand-number` "3." + "Chính sách tham số hóa và định lý gradient chính sách"; `p.strand-keys strand-keys-list`, năm `span.key`:
  - "chính sách softmax đổi xác suất mượt theo tham số"
  - "trong một lớp chính sách bị giới hạn, chính sách ngẫu nhiên có thể vượt mọi chính sách tham lam"
  - "hàm điểm chỉ cần công thức của chính sách"
  - "kỳ vọng của hàm điểm bằng không"
  - "gradient của lợi tức kỳ vọng là kỳ vọng trên một lượt"
- **Số đếm:** không đếm.
- **Ghi chú diễn giả:** Mạch này mở bài toán 2. Kết quả thừa hưởng: chính sách tham lam trên đặc trưng mức nóng chỉ đạt $J\le2$ và đổi hành động đột ngột. Ý cốt lõi: học một phân phối khả vi trên hành động, và viết gradient của lợi tức kỳ vọng thành kỳ vọng ước lượng được từ một lượt. Kết quả trao đi: định lý gradient chính sách, mạch 4 lấy mẫu nó. (≈ 95 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 3, 4. **Liên kết:** ← bài tập mạch 2; → Định nghĩa 09.11.
- **Quyết định:** sửa (mạch cũ `L09-M4T` có dòng dẫn; khóa là kiến thức thu được; v2 viết khóa 2 không dùng đối tượng của ví dụ, B14).

#### `L09-3-01` Chính sách tham số hóa
- **Dữ liệu:** `data-buoc="tinh-chat"`. Mã dàn ý C01 (Định nghĩa 09.11).
- **Mặt trang:**
  - "Tham lam nhảy khi $\Delta$ đổi dấu."
  - "**Chính sách tham số hóa** (parameterized policy): họ phân phối $\pi_\theta(\cdot\mid s)$ trên $\mathcal A$, khả vi theo tham số $\theta\in\mathbb R^d$, với"
  - hiển thị: $$\sum_{a\in\mathcal A}\pi_\theta(a\mid s)=1,\qquad \pi_\theta(a\mid s)>0\quad\forall s,a;\qquad A_t\sim\pi_\theta(\cdot\mid S_t)$$
  - "Khi $\mathcal A=\mathbb R$, tổng thành tích phân."
- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** Mỗi $\theta$ cho một chính sách ngẫu nhiên trên trạng thái, như chính sách của Bài 02, có thêm một tham số khả vi. Khi tập hành động hữu hạn, $\pi_\theta(\cdot\mid s)$ là hàm xác suất; khi tập hành động là đường thẳng thực, nó là hàm mật độ. Tính khả vi cho phép đi theo gradient; xác suất dương cho phép lấy log của xác suất, và mọi hành động đều được thử. Từ đây, $\theta$ là tham số của chính sách, không còn là tham số của hàm giá trị như ở mạch 2. Tác tử dùng $\pi_\theta$ cả để điều khiển lẫn để học: nó lấy mẫu hành động $A_t$ từ $\pi_\theta(\cdot\mid S_t)$, rồi chỉnh $\theta$ để hành động dẫn tới lợi tức cao được tăng xác suất. Tham lam theo $Q$ đổi hành động đột ngột khi $\Delta$ đổi dấu; chính sách tham số hóa đổi xác suất liên tục. (≈ 140 âm tiết)
- **Lý do:** NT-RL-19 (khái niệm đầy đủ: nhu cầu ở dòng đầu, định nghĩa ba thuộc tính; ví dụ ở `L09-3-02`, phi ví dụ ở `L09-3-03`). **Mục tiêu:** 3. **Liên kết:** ← tiêu đề mạch; → softmax trên xe đua.
- **Bước tiến:** Định nghĩa lớp chính sách có $\nabla J$.
- **Quyết định:** sửa (trang cũ `L09-17` gộp định nghĩa với softmax).

#### `L09-3-02` Chính sách softmax trên xe đua
- **Dữ liệu:** `data-buoc="vi-du"`, `class="compact"`. Mã dàn ý C02, C04 (Định nghĩa 09.12(a), Ví dụ 09.8).
- **Mặt trang:**
  - "Softmax đổi sở thích hành động $h$ (action preference) thành xác suất."
  - hiển thị: $$\pi_\theta(a\mid s)=\frac{e^{h(s,a,\theta)}}{\sum_{b\in\mathcal A}e^{h(s,b,\theta)}},\qquad h(s,a,\theta)=\theta^\top x(s,a)$$
  - "Xác suất chọn nhanh, với $x(s,\mathrm{ch})=(o(s);0),\ x(s,\mathrm{nh})=(0;o(s))$:"
  - hiển thị: $$p_{\mathrm M}=\Lambda(\Delta),\qquad p_{\mathrm N}=\Lambda(2\Delta),\qquad \Lambda(z)=\frac1{1+e^{-z}}$$
  - bảng:

    | $\theta$ | $p_{\mathrm M}$ | $p_{\mathrm N}$ |
    |---|---:|---:|
    | $(0;0)$ | $\tfrac12$ | $\tfrac12$ |
    | $(0;-\ln3)$ | $\tfrac14$ | $\tfrac1{10}$ |

  - "Softmax với sở thích tuyến tính là trường hợp riêng của chính sách tham số hóa."
- **Số đếm:** ≈ 34 (đo); trần 40.
- **Ghi chú diễn giả:** Với hai hành động, softmax là hàm logistic của hiệu hai sở thích: ở Mát, hiệu là $\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}=\Delta$; ở Nóng, mức nóng bằng hai nên hiệu là $2\Delta$. Sở thích $o(s)\theta_a$ trùng giá trị của mạng Q không tầng ẩn ở Bài 08; chính sách tham lam chọn sở thích lớn nhất với xác suất một, softmax chọn nó với xác suất nhỏ hơn một. Hàng đầu là chính sách đều đã sinh lượt 1 và lượt 2. Hàng hai là chính sách của câu hỏi mạch 1, với $J=\tfrac{308}{135}>2$: một chính sách softmax vượt mọi chính sách tham lam trên cùng đặc trưng. Đặc trưng của chậm là $(o(s);0)$, của nhanh là $(0;o(s))$, chẳng hạn $x(\mathrm N,\mathrm{nh})=(0;2)$; ghi chú viết gọn $x(s,a)=o(s)\,e_a$, với $e_a$ là vector đơn vị của hành động $a$. Softmax với sở thích tuyến tính lại là trường hợp riêng của softmax với sở thích bất kỳ, chẳng hạn do một mạng nơ-ron tính. (≈ 150 âm tiết)
- **Lý do:** NT-RL-19 (ví dụ của chính sách tham số hóa, có số); NT23; quan hệ "trường hợp riêng" trên mặt trang. **Mục tiêu:** 3. **Liên kết:** ← Định nghĩa 09.11; → Gaussian và ε-tham lam.
- **Bước tiến:** Cho một chính sách của lớp trên xe đua, có số.
- **Quyết định:** gộp (C02 định nghĩa softmax và C04 ví dụ xe đua; mục 7, lệch 10).
- **Quyết định:** sửa — thêm hình nội tuyến (SVG trong trang, 470×270, `role="img"`): cơ chế softmax tại $\theta=(0;-\ln3)$, sở thích → mũ → chia tổng, ở Mát $(\tfrac34;\tfrac14)$, ở Nóng $(\tfrac9{10};\tfrac1{10})$, xem review-log G5.

#### `L09-3-03` So sánh: Gaussian, softmax và $\varepsilon$-tham lam
- **Dữ liệu:** `data-buoc="vi-du"`, `class="compact"`. Mã dàn ý C03, C04 (Định nghĩa 09.12(b); đoạn sau Ví dụ 09.8).
- **Mặt trang:**
  - "Một chính sách khác thuộc lớp, một chính sách quen không thuộc."
  - hiển thị: $$\pi_\theta(a\mid s)=\frac1{\sqrt{2\pi}\,\sigma}\exp\Bigl(-\frac{(a-\mu_\theta(s))^2}{2\sigma^2}\Bigr),\qquad \mu_\theta(s)=\theta^\top x(s)$$
  - "Chính sách Gaussian: hành động $a\in\mathbb R$, trung bình $\mu_\theta(s)$, độ lệch chuẩn $\sigma$ cố định; mật độ dương, tích phân bằng 1, nên cũng là chính sách tham số hóa."
  - hình: `softmax-vs-greedy-slide.svg` (rộng 760 px); alt: "Xác suất nhanh ở Nóng theo hiệu theta nhanh trừ theta chậm. Chính sách softmax đổi mượt, qua 0,5 tại 0. Chính sách ε-tham lam với ε bằng 0,2 nhảy bậc tại 0: từ ε/2 lên 1 trừ ε/2."
  - "Phi ví dụ: chính sách ε-tham lam theo $\tD{Q_\theta}$. Tại $\Delta=0$, xác suất chọn nhanh nhảy từ $\tfrac\varepsilon2$ lên $1-\tfrac\varepsilon2$, nên vi phạm tính khả vi."
- **Số đếm:** ≈ 68 (đo, gồm nhãn dài của hình); trần 80 (trang so sánh ví dụ và phi ví dụ, NT-RL-19).
- **Ghi chú diễn giả:** Chính sách Gaussian dùng cho hành động thực, như lực đẩy hay góc lái: trung bình là hàm tuyến tính của đặc trưng trạng thái, độ lệch chuẩn cố định. Hai chính sách của định nghĩa khác nhau ở tập hành động và cùng là chính sách tham số hóa, vì mỗi $\pi_\theta(\cdot\mid s)$ là một phân phối dương, khả vi theo $\theta$. Phi ví dụ là chính sách thăm dò của DQN: hình cho thấy xác suất của nó là hàm bậc thang theo $\Delta$, nên không có đạo hàm tại không. Chính sách tất định "luôn chậm" cũng không thuộc lớp softmax, vì gán xác suất không cho nhanh; nó là giới hạn khi $\Delta$ về âm vô cùng. Khi $\sigma$ dần về không, chính sách Gaussian dồn về hành động tất định $\mu_\theta(s)$ và ra khỏi lớp. (≈ 165 âm tiết)
- **Lý do:** NT-RL-19, NT-RL-20 (ví dụ thứ hai khác ở tập hành động; phi ví dụ nêu đối tượng, thuộc tính vi phạm, vì sao); NT30 (hình so sánh thay câu). **Mục tiêu:** 3. **Liên kết:** ← softmax; → hàm mục tiêu.
- **Bước tiến:** Cho ví dụ thứ hai và phi ví dụ của lớp.
- **Quyết định:** thêm (bản cũ `L09-18` nêu Gaussian không có phi ví dụ).
- **Quyết định:** sửa — tiêu đề deck cuối rút gọn cho vừa một dòng, xem review-log G5.

#### `L09-3-04` Hàm mục tiêu trên xe đua
- **Dữ liệu:** `data-buoc="tinh-chat"`, `class="compact"`. Mã dàn ý C05 (Định nghĩa 09.13, Ví dụ 09.9).
- **Mặt trang:**
  - "Cần một số cho mỗi $\theta$."
  - "**Hàm mục tiêu** (objective): $J(\theta)=\mathbb E_{\pi_\theta}[\tA{G_0}]$, lợi tức kỳ vọng từ trạng thái đầu."
  - "Xe đua, hệ Bellman, $J=\tD{v_{\pi_\theta}(\mathrm M)}$:"
  - hiển thị: $$\begin{aligned}v(\mathrm M)&=p_{\mathrm M}\bigl(\tA2+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N)\bigr)+(1-p_{\mathrm M})\bigl(\tA1+\tfrac12v(\mathrm M)\bigr)\\ v(\mathrm N)&=\tA{-10}\,p_{\mathrm N}+(1-p_{\mathrm N})\bigl(\tA1+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N)\bigr)\end{aligned}$$
  - hình: `j-softmax-curve-slide.svg` (rộng 760 px); alt: "Đường J theo Delta. Vạch ngang: luôn chậm tại 2, luôn nhanh tại âm 2/3. Điểm đều: 24/17 xấp xỉ 1,41; điểm Delta bằng âm ln 3: 308/135 xấp xỉ 2,28; đỉnh xấp xỉ 2,29 tại Delta xấp xỉ âm 1,27."
  - "Phi ví dụ: nhãn $\tC{y_i}$ của DQN đo một mẫu, không đo chính sách."
- **Số đếm:** ≈ 38 (đo); trần 40.
- **Ghi chú diễn giả:** Hàm mục tiêu là lợi tức chiết khấu kỳ vọng từ trạng thái đầu; mọi lượt của xe đua bắt đầu ở Mát. Mục tiêu hồi quy của DQN là nhãn của một mẫu chuyển, giữ cố định trong bước tối ưu; còn $J$ là số đo của cả chính sách, cần làm lớn nhất. Quanh đỉnh, softmax vượt mọi chính sách tham lam. Hệ hai phương trình là hệ Bellman kỳ vọng theo $p_{\mathrm M}$, $p_{\mathrm N}$, với hệ số một phần tư vì $\gamma$ nhân xác suất một nửa. Tại $\theta=0$, $J=\tfrac{24}{17}$; đỉnh khoảng $2{,}29$ tìm bằng tính số. Lớp softmax không tới được $\pi_*$, vì cần $p_{\mathrm M}=1$ và $p_{\mathrm N}=0$ cùng lúc. (≈ 150 âm tiết)
- **Lý do:** NT-RL-19 (khái niệm gọn: nhu cầu, định nghĩa, ví dụ trên hình); NT30. **Mục tiêu:** 3. **Liên kết:** ← Gaussian; → sai phân hữu hạn.
- **Bước tiến:** Định nghĩa $J$ và cho thấy softmax vượt lớp tham lam.
- **Quyết định:** sửa (trang cũ `L09-19` không có hình $J$; v2 gọi tên hệ Bellman, phi ví dụ lên mặt trang, T23).

#### `L09-3-05` Ước lượng gradient bằng sai phân hữu hạn
- **Dữ liệu:** `data-buoc="tinh-chat"`. Mã dàn ý C06 (ghi chú §3.2, đoạn sai phân hữu hạn).
- **Mặt trang:**
  - "Tăng gradient $\theta\leftarrow\theta+\alpha\nabla J(\theta)$ cần $\nabla J$."
  - "**Sai phân hữu hạn** (finite differences), bước $\epsilon$, vector đơn vị $e_k$:"
  - hiển thị: $$\frac{\partial J}{\partial\theta_k}(\theta)\approx\frac{J(\theta+\epsilon e_k)-J(\theta)}{\epsilon},\qquad k=1,\dots,d$$
  - hiển thị: $$\theta=0,\ \epsilon=0{,}1:\qquad \bigl(1{,}4023;\,-1{,}4523\bigr)$$
  - "Không có mô hình: $d+1$ trung bình lợi tức trên nhiều lượt, sai số bị nhân $\tfrac1\epsilon$."
- **Số đếm:** ≈ 34 (đo); trần 40.
- **Ghi chú diễn giả:** Tác tử không biết $p$, nên phải ước lượng $\nabla J$ từ các lượt. Bước sai phân $\epsilon$ khác $\varepsilon$ của chính sách ε-tham lam. Cách trực tiếp nhất là đổi từng tọa độ một chút và đo lại $J$. Trên xe đua, hai giá trị $J$ mới tính bằng hệ Bellman, nên không có sai số mẫu. Không có mô hình, mỗi $J$ là trung bình lợi tức của $n$ lượt; $s_G$ là độ lệch chuẩn của lợi tức. Hiệu của hai trung bình độc lập có độ lệch chuẩn căn hai nhân $s_G$ chia căn $n$, và phép chia cho $\epsilon$ nhân sai số này lên. Cần một biểu thức của $\nabla J$ ước lượng được từ từng lượt. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 (giới hạn có số của cách thô trước công cụ mới); dàn ý C06. **Mục tiêu:** 3. **Liên kết:** ← hàm mục tiêu; → hàm điểm.
- **Bước tiến:** Cho thấy ước lượng $\nabla J$ thô tốn nhiều lượt và khuếch đại sai số.
- **Quyết định:** thêm (bản cũ không có sai phân hữu hạn).

#### `L09-3-06` Hàm điểm
- **Dữ liệu:** `data-buoc="tinh-chat"`. Mã dàn ý C07 (Định nghĩa 09.14).
- **Mặt trang:**
  - "Tác tử chỉ biết công thức của $\pi_\theta$."
  - "**Hàm điểm** (score function), với $\pi_\theta(a\mid s)>0$:"
  - hiển thị: $$\psi_\theta(s,a)=\nabla_\theta\log\pi_\theta(a\mid s)\in\mathbb R^d,\qquad \nabla_\theta\pi_\theta(a\mid s)=\pi_\theta(a\mid s)\,\psi_\theta(s,a)$$
  - "Nhờ đó, gradient của trung bình theo $\pi_\theta$ là trung bình theo $\pi_\theta$, ước lượng được bằng mẫu."
- **Số đếm:** ≈ 32 (đo); trần 40.
- **Ghi chú diễn giả:** Gradient của $J$ cần đạo hàm của một đại lượng mà tác tử tính được. Tác tử không biết xác suất chuyển, nhưng biết công thức của chính sách, nên tính được đạo hàm của log xác suất của hành động. Đẳng thức thứ hai là quy tắc đạo hàm của log. Nhờ nó, một tổng trên hành động có trọng số là gradient của xác suất được viết lại thành tổng có trọng số là chính xác suất, tức là một kỳ vọng theo chính sách, và kỳ vọng thì ước lượng được bằng mẫu. Sutton và Barto gọi đại lượng này là vector vết (eligibility vector). Tọa độ $k$ của hàm điểm là tốc độ tăng của log xác suất theo $\theta_k$: thay đổi tương đối của xác suất, không phải thay đổi tuyệt đối. Một bước nhỏ theo $\psi_\theta(s,a)\ne0$ tăng $\pi_\theta(a\mid s)$. (≈ 150 âm tiết)
- **Lý do:** NT-RL-19 (khái niệm đầy đủ: nhu cầu từ sai phân hữu hạn, định nghĩa, ý nghĩa của từng tọa độ; ví dụ ở trang sau, phi ví dụ ở `L09-3-08`). **Mục tiêu:** 3. **Liên kết:** ← sai phân hữu hạn; → Mệnh đề 09.15.
- **Bước tiến:** Cho đại lượng chỉ cần công thức của chính sách: hàm điểm.
- **Quyết định:** sửa (trang cũ `L09-20`; v2 nêu trên mặt trang vì sao dùng log, gợi ý của báo cáo mạch 3).

#### `L09-3-07` Hàm điểm của chính sách softmax
- **Dữ liệu:** `data-buoc="tinh-chat"`, `class="compact"`. Mã dàn ý C08 (Mệnh đề 09.15).
- **Mặt trang:**
  - "Hàm điểm của softmax có dạng đóng."
  - hiển thị: $$\psi_\theta(s,a)=\underbrace{x(s,a)}_{(1)}-\underbrace{\sum_{b\in\mathcal A}\pi_\theta(b\mid s)\,x(s,b)}_{(2)}$$
  - chú giải: "(1) đặc trưng của $a$ · (2) trung bình theo $\pi_\theta$"
  - "vì $\nabla_\theta\log\sum_be^{\theta^\top x(s,b)}$ bằng hạng (2)."
  - bảng ($\theta=0$; ô Mát, nhanh viền đậm):

    | $\psi_0$ | chậm | nhanh |
    |---|---|---|
    | Mát | $(\tfrac12;-\tfrac12)$ | $(0;1)-(\tfrac12;\tfrac12)=(-\tfrac12;\tfrac12)$ |
    | Nóng | $(1;-1)$ | $(-1;1)$ |

  - "**Trực quan.** $\psi$ đẩy xác suất về hành động đã làm."
- **Số đếm:** ≈ 37 (đo); trần 40.
- **Ghi chú diễn giả:** Lấy log của softmax: sở thích của $a$ trừ log của tổng mũ. Gradient của hạng đầu là đặc trưng của $a$; theo quy tắc chuỗi, gradient của hạng sau là trung bình của đặc trưng theo chính sách. Ở Mát, $\theta=0$, hai đặc trưng là $(1;0)$ và $(0;1)$, trung bình $(\tfrac12;\tfrac12)$. Ở Nóng, mức nóng bằng hai nên hàm điểm dài gấp đôi. Hai tọa độ luôn đối nhau, vì cộng cùng một số vào hai tọa độ của $\theta$ không đổi chính sách. Với chính sách Gaussian, $\psi=\frac{a-\mu_\theta(s)}{\sigma^2}x(s)$: bước theo nó dời trung bình về phía hành động đã lấy mẫu. Trong mã, thư viện tính log xác suất bằng `log_softmax` rồi lấy gradient, thay cho công thức đóng. (≈ 150 âm tiết)
- **Lý do:** NT31 (công thức trung tâm của mạch: hai số hạng có nhãn, dòng thay số trong bảng, dòng "Trực quan."); dòng "vì" (mục 1.7). **Mục tiêu:** 3. **Liên kết:** ← Định nghĩa 09.14; → kỳ vọng của hàm điểm.
- **Bước tiến:** Tính hàm điểm của softmax, dùng ở mọi ví dụ sau.
- **Quyết định:** sửa (trang cũ `L09-21` không có bảng số; hàm điểm Gaussian sang ghi chú diễn giả vì trần).

#### `L09-3-08` Tính đúng: kỳ vọng của hàm điểm bằng không
- **Dữ liệu:** `data-buoc="tinh-chat"`. Mã dàn ý C09 (Mệnh đề 09.16).
- **Mặt trang:**
  - "Ở Mát, $\theta=0$: $\tfrac12(\tfrac12;-\tfrac12)+\tfrac12(-\tfrac12;\tfrac12)=0$."
  - "**Giả thiết:** $s$ cố định, $\mathcal A$ hữu hạn; $\pi_\theta(a\mid s)$ khả vi; tập $\{a:\pi_\theta(a\mid s)>0\}$ không đổi theo $\theta$; $c$ không phụ thuộc hành động."
  - "**Kết luận:** $\mathbb E_{A\sim\pi_\theta(\cdot\mid s)}[c\,\psi_\theta(s,A)]=0$ (Mệnh đề 09.16), vì"
  - hiển thị: $$\sum_a\pi_\theta(a\mid s)\,\psi_\theta(s,a)=\sum_a\nabla_\theta\pi_\theta(a\mid s)=\nabla_\theta\sum_a\pi_\theta(a\mid s)=\nabla_\theta1=0$$
  - "Phi ví dụ: chính sách tất định không có hàm điểm, vì $\log0$ không xác định."
- **Số đếm:** ≈ 50 (đo); trần 50 (trang "Tính đúng", không hình).
- **Ghi chú diễn giả:** Đẳng thức đầu là quy tắc đạo hàm của log; đẳng thức thứ hai đổi gradient với tổng, được vì tập lấy tổng không đổi theo $\theta$. Giả thiết đó cần: phân phối đều trên đoạn từ không tới $\theta$ có hàm điểm âm một chia $\theta$ ở mọi điểm, nên kỳ vọng khác không. Với hành động thực, cần thêm một hàm trội để đổi gradient với tích phân. Hệ số $c$ phải không phụ thuộc hành động; trong định lý gradient chính sách, $G_t$ phụ thuộc hành động, nên vế phải không bằng không. (≈ 140 âm tiết)
- **Lý do:** TB27, TB28 (giả thiết, kết luận, chứng minh trên trang); NT-RL-19 (phi ví dụ của hàm điểm); kết quả mà `L09-3-11` dùng. **Mục tiêu:** 3. **Liên kết:** ← Mệnh đề 09.15; → xác suất quỹ đạo.
- **Bước tiến:** Cho tính chất kỳ vọng bằng không, dùng để bỏ phần thưởng quá khứ.
- **Quyết định:** thêm (bản cũ không có mệnh đề này).

#### `L09-3-09` Xác suất quỹ đạo và tổng hàm điểm
- **Dữ liệu:** `data-buoc="tinh-chat"`, `class="compact"`. Mã dàn ý C10 (Định nghĩa 09.17, Bổ đề 09.18).
- **Mặt trang:**
  - "$\theta$ vào $J$ qua chính sách và qua trạng thái."
  - hiển thị: $$p_\theta(\zeta)=\mu_0(S_0)\prod_{t=0}^{T-1}\pi_\theta(A_t\mid S_t)\,p(S_{t+1},\tA{R_{t+1}}\mid S_t,A_t),\qquad J(\theta)=\sum_\zeta\tA{G_0(\zeta)}\,p_\theta(\zeta)$$
  - "Quỹ đạo $\zeta=(S_0,A_0,\tA{R_1},\dots,S_T)$; $\mu_0$: phân phối trạng thái đầu."
  - hình: `trajectory-factors-slide.svg` (rộng 800 px); alt: "Lượt 1 tại theta bằng 0, bốn bước. Hàng chính sách: π bằng 1/2 ở mỗi bước. Hàng động lực, không chứa theta: p bằng 1/2, 1/2, 1/2, 1. Hàng hàm điểm: ψ của từng hành động. Tích mọi thừa số: 1/128. Tổng ψ: (âm 1; 1)."
  - "**Bổ đề.** $\nabla\log p_\theta(\zeta)=\sum_t\psi_t$, $\psi_t=\psi_\theta(S_t,A_t)$, vì động lực không chứa $\theta$ (Bổ đề 09.18)."
- **Số đếm:** ≈ 32 (đo); trần 40.
- **Ghi chú diễn giả:** Một quỹ đạo là dãy trạng thái, hành động, phần thưởng của một lượt. Xác suất của nó là tích của xác suất trạng thái đầu, các thừa số chính sách và các thừa số động lực. Lợi tức là hàm của quỹ đạo, không phụ thuộc $\theta$ khi quỹ đạo cố định, nên $\theta$ chỉ đi vào qua xác suất quỹ đạo. Trên lượt 1 tại $\theta=0$, bốn thừa số chính sách là một nửa, các thừa số động lực là một nửa, một nửa, một nửa và một. Lấy log biến tích thành tổng; log của phân phối đầu và của các thừa số động lực không phụ thuộc $\theta$, nên gradient của chúng bằng không. (≈ 150 âm tiết)
- **Lý do:** NT30 (hình thừa số thay đoạn tính); dòng "vì" của Bổ đề 09.18 (mục 1.7). **Mục tiêu:** 4. **Liên kết:** ← kỳ vọng của hàm điểm; → định lý.
- **Bước tiến:** Tách động lực khỏi chính sách trong xác suất của một lượt.
- **Quyết định:** sửa (trang cũ `L09-22` không có ví dụ số).

#### `L09-3-10` Định lý gradient chính sách
- **Dữ liệu:** `data-buoc="tinh-chat"`. Mã dàn ý C11 (Định lý 09.20).
- **Mặt trang:**
  - "**Giả thiết:** $\mu_0$, $p$ không chứa $\theta$; $\pi_\theta$ softmax tuyến tính, đặc trưng bị chặn; phần thưởng bị chặn; lượt bị chặn hoặc MDP hữu hạn, $\tB\gamma<1$."
  - hiển thị: $$\nabla J(\theta)=\mathbb E_{\pi_\theta}\Bigl[\sum_{t=0}^{T-1}\underbrace{\tB{\gamma^t}}_{(1)}\,\underbrace{\tA{G_t}}_{(2)}\,\underbrace{\psi_\theta(S_t,A_t)}_{(3)}\Bigr]$$
  - chú giải: "(1) chiết khấu · (2) lợi tức sau $A_t$ · (3) hàm điểm"
  - hiển thị (lượt 1): $$t=0:\quad \tA{G_0}=\tA2+\tfrac12\cdot\tA1+\tfrac14\cdot\tA2-\tfrac18\cdot\tA{10}=\tfrac74,\qquad \tfrac74\,(-\tfrac12;\tfrac12)=(-\tfrac78;\tfrac78)$$
- **Số đếm:** ≈ 38 (đo); trần 40.
- **Ghi chú diễn giả:** Định lý viết gradient thành kỳ vọng trên các lượt của chính sách hiện tại: mỗi bước góp lợi tức từ bước đó, nhân chiết khấu và hàm điểm. Ghi chú phát biểu định lý cho softmax với sở thích tuyến tính hoặc Gaussian với $\sigma$ cố định, đặc trưng bị chặn, giả thiết (G4); giả thiết này đủ cho miền hỗ trợ không đổi và hàm điểm bị chặn. Dòng dưới là lượt 1. Trạng thái có tính Markov. Xe đua không thỏa cận độ dài lượt, vì lượt dài tùy ý; với MDP hữu hạn và $\gamma<1$, kết luận vẫn đúng không cần cận đó (Sutton và cộng sự 2000, tr. 1059, Định lý 1), nên định lý áp dụng cho xe đua. Thừa số $\gamma^t$ đến từ định nghĩa $J=\mathbb E[G_0]$. Mỗi bước, hành động có lợi tức sau nó lớn được đẩy lên mạnh hơn. Dòng dưới là số hạng đầu trên lượt 1; mạch 4 cộng đủ bốn số hạng. (≈ 150 âm tiết)
- **Lý do:** TB27 (giả thiết gọn trên mặt trang); NT31 (ba số hạng có nhãn, dòng thay số); dòng "Trực quan." ở `L09-3-13` (mục 7, lệch 9). **Mục tiêu:** 4. **Liên kết:** ← xác suất quỹ đạo; → ý tưởng chứng minh.
- **Bước tiến:** Phát biểu $\nabla J$ thành kỳ vọng trên lượt, trả lời câu hỏi mạch.
- **Quyết định:** sửa (trang cũ `L09-23` có giả thiết G1–G4 dạng mã; v2 thêm nhánh "MDP hữu hạn, $\gamma<1$" của ghi chú vào giả thiết trên mặt trang, B3).

#### `L09-3-11` Ý tưởng chứng minh: định lý gradient chính sách
- **Dữ liệu:** `data-buoc="y-tuong-chung-minh"`, `class="compact"`. Mã dàn ý C12 (Bổ đề 09.19, chứng minh Định lý 09.20).
- **Mặt trang:**
  - "Hai bước: mẹo tỉ số khả năng, bỏ phần thưởng quá khứ."
  - hiển thị: $$\nabla J=\sum_\zeta\tA{G_0}\,\nabla p_\theta(\zeta)=\mathbb E\bigl[\tA{G_0}\,\nabla\log p_\theta(\zeta)\bigr]=\mathbb E\Bigl[\tA{G_0}\sum_t\psi_t\Bigr]$$
  - "Mẹo tỉ số khả năng (likelihood-ratio trick): $\nabla p_\theta=p_\theta\nabla\log p_\theta$."
  - hình: `past-reward-timeline-slide.svg` (rộng 800 px); alt: "Dòng thời gian một lượt: S0, A0, R1, …, St, At, Rt+1, …, RT. Ngoặc trên S0 tới St: lịch sử Ht. Ngoặc nét đứt R1 tới Rt: G nhỏ hơn t, đã biết. Ngoặc đậm Rt+1 tới RT: gamma mũ t nhân Gt, phụ thuộc At."
  - hiển thị: $$\tA{G_0}=\tA{G_{<t}}+\tB{\gamma^t}\tA{G_t},\qquad \mathbb E[\tA{G_{<t}}\psi_t]=\mathbb E\bigl[\tA{G_{<t}}\,\mathbb E[\psi_t\mid H_t]\bigr]=0$$
  - "$\tA{G_{<t}}$: lợi tức trước bước $t$, hàm của $H_t$; $\mathbb E[\psi_t\mid H_t]=0$ (Mệnh đề 09.16)."
- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** Bước một: $\theta$ chỉ vào $J$ qua xác suất quỹ đạo; đổi gradient với tổng, viết gradient của xác suất bằng xác suất nhân gradient của log, rồi dùng Bổ đề 09.18. Bước hai: mỗi hàm điểm đang nhân với lợi tức của cả lượt, kể cả phần thưởng trước khi chọn hành động. Tách lợi tức thành phần trước bước $t$ và phần từ bước $t$. Phần trước là hàm của lịch sử $H_t$; khi biết lịch sử, hàm điểm có kỳ vọng không theo Mệnh đề 09.16, nên tích có kỳ vọng không theo tính chất tháp. Bước ba: cộng theo $t$, còn lại $\gamma^tG_t\psi_t$. (≈ 150 âm tiết)
- **Lý do:** NT4, NT6 (ý tưởng chứng minh 3 bước trên trang riêng); NT30 (hình dòng thời gian thay câu giải thích vì sao phần thưởng quá khứ bỏ được). **Mục tiêu:** 4. **Liên kết:** ← định lý; → dạng phân bố chiếm dụng.
- **Bước tiến:** Cho ý tưởng chứng minh hai bước.
- **Quyết định:** sửa (trang cũ `L09-24` có bốn bước chữ, không hình; v2 định nghĩa $G_{<t}$ trên mặt trang và nối với Mệnh đề 09.16).

#### `L09-3-12` Định lý gradient chính sách theo phân bố chiếm dụng
- **Dữ liệu:** `data-buoc="tinh-chat"`. Mã dàn ý C14 (Hệ quả 09.21).
- **Mặt trang:**
  - "Thay $\tA{G_t}$ bằng kỳ vọng của nó, $\tD{q_\pi(S_t,A_t)}$."
  - hiển thị: $$\nu^\pi_\gamma(s)=(1-\tB\gamma)\sum_{t\ge0}\tB{\gamma^t}\Pr(S_t=s),\qquad \nabla J(\theta)=\frac1{1-\tB\gamma}\,\mathbb E_{S\sim\nu^\pi_\gamma,\,A\sim\pi_\theta}\bigl[\tD{q_\pi(S,A)}\,\psi_\theta(S,A)\bigr]$$
  - "$\nu^\pi_\gamma$: phân bố chiếm dụng chiết khấu (discounted state-occupancy distribution)."
  - "Thêm giả thiết: $\mathcal S,\mathcal A$ hữu hạn. Xe đua, $\theta=0$:"
  - bảng:

    | | $\tD{q_\pi(\cdot,\mathrm{ch})}$ | $\tD{q_\pi(\cdot,\mathrm{nh})}$ | $\nu^\pi_\gamma$ |
    |---|---:|---:|---:|
    | Mát | $\tfrac{29}{17}$ | $\tfrac{19}{17}$ | $\tfrac{14}{17}$ |
    | Nóng | $\tfrac2{17}$ | $-10$ | $\tfrac2{17}$ |
    | Quá nhiệt | $0$ | $0$ | $\tfrac1{17}$ |

- **Số đếm:** ≈ 31 (đo); trần 40.
- **Ghi chú diễn giả:** Khi biết trạng thái và hành động ở bước $t$, kỳ vọng của lợi tức từ $t$ là giá trị hành động. Phân bố chiếm dụng cộng xác suất ghé mỗi trạng thái theo thời gian, lần ghé ở bước $t$ có trọng số $\gamma^t$; nhân $1-\gamma$ để tổng bằng một. Thừa số $\tfrac1{1-\gamma}$ bù cho phép chuẩn hóa đó. Quá nhiệt là trạng thái kết thúc hấp thụ: lượt ở lại đó với phần thưởng không, nên $q_\pi=0$ và phần xác suất ở đó không góp (giả thiết của Hệ quả 09.21). Trên xe đua tại $\theta=0$, $v(\mathrm M)=\tfrac{24}{17}$, $v(\mathrm N)=-\tfrac{84}{17}$; giá trị hành động là phần thưởng cộng một nửa giá trị kỳ vọng của trạng thái kế, chẳng hạn chậm ở Mát cho $1+\tfrac12\cdot\tfrac{24}{17}=\tfrac{29}{17}$. Mát được ghé gấp bảy lần Nóng theo trọng số chiết khấu. Chứng minh của hệ quả nằm trong phần Đọc thêm của ghi chú. (≈ 160 âm tiết)
- **Lý do:** dạng thứ hai dùng ở `L09-3-13` và ở Bài 10; NT-RL-19 (tên mới giải thích ngay). **Mục tiêu:** 4. **Liên kết:** ← ý tưởng chứng minh; → ba cách tính.
- **Bước tiến:** Cho dạng thứ hai của định lý và số tại $\theta=0$.
- **Quyết định:** thêm (bản cũ không có hệ quả này); đổi chỗ với C13 vì hàng hai của phép kiểm dùng dạng này (mục 7, lệch 16); v2 thay dòng phân bố bằng bảng $q_\pi$ và $\nu^\pi_\gamma$ tại $\theta=0$ để `L09-3-13` tính lại được (B7).

#### `L09-3-13` So sánh ba cách tính $\nabla J(0)$ trên xe đua
- **Dữ liệu:** `data-buoc="tinh-chat"`, `class="compact"`. Mã dàn ý C13 (Ví dụ 09.10).
- **Mặt trang:**
  - "Hai cách chính xác cho cùng gradient; sai phân hữu hạn lệch $0{,}030$."
  - "Quy tắc chuỗi: $\tfrac{dp_{\mathrm M}}{d\Delta}=\tfrac14$, $\tfrac{dp_{\mathrm N}}{d\Delta}=\tfrac12$, $\tfrac{\partial\Delta}{\partial\theta_{\mathrm{ch}}}=-1$."
  - bảng (cột cuối là tọa độ $\theta_{\mathrm{ch}}$; tọa độ $\theta_{\mathrm{nh}}$ đối dấu):

    | Cách | Cần biết | Phép tính | $\partial J/\partial\theta_{\mathrm{ch}}$ |
    |---|---|---|---:|
    | đạo hàm hệ Bellman: $\tfrac{\partial J}{\partial p_{\mathrm M}}=-\tfrac{280}{289}$, $\tfrac{\partial J}{\partial p_{\mathrm N}}=-\tfrac{688}{289}$ | mô hình $p$ | $(-\tfrac{280}{289})\cdot\tfrac14\cdot(-1)+(-\tfrac{688}{289})\cdot\tfrac12\cdot(-1)$ | $\tfrac{414}{289}\approx1{,}4325$ |
    | phân bố chiếm dụng | $\tD{q_\pi}$, $\nu^\pi_\gamma$ | Mát $2\cdot\tfrac{14}{17}\cdot\tfrac{10}{17}\cdot\tfrac14$ + Nóng $2\cdot\tfrac2{17}\cdot\tfrac{172}{17}\cdot\tfrac12$ | $\tfrac{70}{289}+\tfrac{344}{289}=\tfrac{414}{289}$ |
    | sai phân hữu hạn, $\epsilon=0{,}1$ | $J$ ở hai $\theta$ | $\tfrac{J(\epsilon e_{\mathrm{ch}})-J(0)}{\epsilon}$ | $1{,}4023$ |

  - "**Trực quan.** Nóng góp gần gấp năm Mát dù ít được ghé: hai giá trị hành động ở Nóng cách nhau $\tfrac{172}{17}$, ở Mát $\tfrac{10}{17}$."
  - "Lượt một bước là trường hợp riêng: $\nabla J=\mathbb E[\tA{R_1}\psi_\theta(S_0,A_0)]$."
- **Số đếm:** ≈ 75 (đo); trần 80 (trang so sánh).
- **Ghi chú diễn giả:** Hàng một: $J$ chỉ phụ thuộc $\theta$ qua $\Delta$. Đạo hàm hai vế hệ Bellman theo $p_{\mathrm M}$ tại $p_{\mathrm M}=p_{\mathrm N}=\tfrac12$: số hạng mới là $q(\mathrm M,\mathrm{nh})-q(\mathrm M,\mathrm{ch})=-\tfrac{10}{17}$, hệ cho $\tfrac58\,dv(\mathrm M)=-\tfrac{10}{17}+\tfrac18\,dv(\mathrm N)$ và $dv(\mathrm N)=\tfrac17\,dv(\mathrm M)$, nên $dv(\mathrm M)=-\tfrac{280}{289}$. Theo $p_{\mathrm N}$, số hạng mới là $-10-\tfrac2{17}=-\tfrac{172}{17}$, và $dv(\mathrm N)=5\,dv(\mathrm M)$ cho $-\tfrac{688}{289}$. Mỗi số có dấu âm, và $\Delta$ giảm khi $\theta_{\mathrm{ch}}$ tăng, nên hai tích dương. Hàng hai: trọng số ghé không chuẩn hóa là $\tfrac{\nu^\pi_\gamma}{1-\gamma}=2\nu^\pi_\gamma$, tức $\tfrac{28}{17}$ ở Mát và $\tfrac4{17}$ ở Nóng; $2\cdot\tfrac{14}{17}\cdot\tfrac{10}{17}\cdot\tfrac14=\tfrac{280}{1156}=\tfrac{70}{289}$, $2\cdot\tfrac2{17}\cdot\tfrac{172}{17}\cdot\tfrac12=\tfrac{344}{289}$; ở mỗi trạng thái, tổng theo $\pi_\theta$ của $q_\pi\psi$ cho hiệu hai giá trị hành động nhân một phần tư ở Mát, một nửa ở Nóng, vì hàm điểm ở Nóng dài gấp đôi. Hàng ba lệch gradient đúng $0{,}030$. Dạng quỹ đạo của định lý chỉ cần một lượt do $\pi_\theta$ hiện tại sinh và công thức của $\pi_\theta$; mạch 4 dùng dạng đó. (≈ 240 âm tiết)
- **Lý do:** NT31 (dòng "Trực quan." của định lý, mục 7, lệch 9); NT30 (bảng so sánh ba công cụ trên cùng số); kiểm tra kết quả bằng số. **Mục tiêu:** 4. **Liên kết:** ← Hệ quả 09.21; → câu hỏi.
- **Bước tiến:** Kiểm định lý bằng ba cách trên cùng số.
- **Quyết định:** thêm (bản cũ không kiểm định lý bằng số; v2 thêm cột "Cần biết", quy tắc chuỗi có dấu và hai đạo hàm theo $p$ trên mặt trang, cách tính chúng ở ghi chú diễn giả, B7; trường hợp riêng lượt một bước lên mặt trang, N15).

#### `L09-3-14` Câu hỏi: hàm điểm của hành động ít được chọn
- **Dữ liệu:** `data-buoc="cau-hoi"`. Mã dàn ý C15.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Tại $\theta=(0;-\ln3)$, $\pi_\theta(\cdot\mid\mathrm M)=(\tfrac34;\tfrac14)$ cho chậm, nhanh. Tính $\psi_\theta(\mathrm M,\mathrm{nh})$."
  - hiển thị: $$\text{A. }(0;1)\qquad\text{B. }(-\tfrac34;\tfrac34)\qquad\text{C. }(-\tfrac14;\tfrac14)\qquad\text{D. }(\tfrac34;-\tfrac34)$$
  - (hiện dần 1) hiển thị: $$\psi_\theta(\mathrm M,\mathrm{nh})=(0;1)-\bigl(\tfrac34(1;0)+\tfrac14(0;1)\bigr)=(0;1)-(\tfrac34;\tfrac14)=(-\tfrac34;\tfrac34)$$
  - (hiện dần 1) "**Lời giải:** B. A quên trừ trung bình; C đổi chỗ hai xác suất; D trừ ngược chiều."
- **Số đếm:** ≈ 28 (đo); trần 40.
- **Ghi chú diễn giả:** Phương án A chỉ lấy đặc trưng của nhanh, quên trừ đặc trưng trung bình theo chính sách. Phương án C đổi chỗ hai xác suất: gán một phần tư cho đặc trưng của chậm và ba phần tư cho đặc trưng của nhanh, được $(0;1)-(\tfrac14;\tfrac34)=(-\tfrac14;\tfrac14)$. Phương án D trừ ngược chiều, lấy trung bình trừ đặc trưng. So với $(-\tfrac12;\tfrac12)$ tại $\theta=0$, hàm điểm dài hơn: hành động ít được chọn có hàm điểm dài hơn, nên một lần chọn nó đổi xác suất nhiều hơn. (≈ 120 âm tiết)
- **Lý do:** NT33 (sau ý chính cuối của mạch; phương án theo hiểu nhầm ở mục 1.9). **Mục tiêu:** 3. **Liên kết:** ← ba cách tính; → bài tập.
- **Bước tiến:** Kiểm cách tính hàm điểm tại một $\theta$ mới.
- **Quyết định:** sửa (trang cũ `X02` hỏi định nghĩa, không có số; v2 sửa giải thích phương án C, B6).

#### `L09-3-15` Bài tập: hàm điểm của chính sách softmax
- **Dữ liệu:** `data-buoc="bai-tap"`. Mã dàn ý C16 (Bài tập 09.13, Sutton và Barto Bài tập 13.3).
- **Mặt trang:**
  - "**Câu hỏi:** (Bài tập 09.13) Chính sách softmax với sở thích $h(s,a,\theta)$ khả vi theo $\theta$."
  - "(a) Chứng minh $\nabla_\theta\log\pi_\theta(a\mid s)=\nabla_\theta h(s,a,\theta)-\sum_b\pi_\theta(b\mid s)\nabla_\theta h(s,b,\theta)$."
  - "(b) Suy ra hàm điểm của softmax với sở thích tuyến tính (Mệnh đề 09.15) khi $h(s,a,\theta)=\theta^\top x(s,a)$."
  - "(c) Hành lang ngắn có bốn ô, hành động đảo ở ô thứ hai, mọi ô cùng đặc trưng: $x(s,1)=(1;0)$, $x(s,2)=(0;1)$, $p=\pi_\theta(1\mid s)$. Tính hai hàm điểm theo $p$, kiểm $\sum_a\pi_\theta(a\mid s)\psi_\theta(s,a)=0$, rồi tính tại $\theta=(\tfrac12\ln2;0)$."
- **Số đếm:** ≈ 71 (đo); trần 80 (trang "Bài tập" không lời giải).
- **Ghi chú diễn giả:** Bài lấy từ Bài tập 13.3 của Sutton và Barto. Câu (a) chỉ dùng log của thương và quy tắc chuỗi. Câu (c) dùng hành lang ngắn đảo hành động của Sutton và Barto, Ví dụ 13.1: bốn ô trên một hàng, ô cuối là đích, ở ô thứ hai hai hành động bị đảo; mọi ô có cùng đặc trưng, nên chính sách chọn hành động 1 với cùng xác suất $p$ ở mọi ô. Lời giải có trong tập bài tập của bài. Định lý cho gradient là một kỳ vọng; mạch 4 lấy mẫu nó trên từng lượt. (≈ 100 âm tiết)
- **Lý do:** NT-RL-14 bước 10. **Mục tiêu:** 3. **Liên kết:** ← câu hỏi; → mạch 4.
- **Bước tiến:** Giao bài luyện hàm điểm với sở thích tổng quát.
- **Quyết định:** sửa (trang cũ `X02b`; bài của `exercises.md`, số theo điều phối).

### Mạch 4. Học trực tiếp chính sách: REINFORCE

- **Dòng dẫn (cho người viết, không lên trang):** lấy mẫu kỳ vọng của định lý trên một lượt, đi một bước tăng gradient, rồi đo độ chệch, phương sai và chi phí của bước đó.
- **Câu chuyện:** Một lượt của $\pi_\theta$ cho $\widehat g=\sum_t\gamma^tG_t\psi_t$, một mẫu của $\nabla J$; REINFORCE đi một bước $\theta\leftarrow\theta+\alpha\widehat g$ sau mỗi lượt, tương tự Monte Carlo gradient của Bài 07 nhưng theo hướng hàm điểm và để tăng $J$. Trên lượt 2, một bước đưa $J$ từ $1{,}41$ lên $2{,}28$; trên lượt 1, chỉ lên $1{,}75$. Ước lượng không chệch, nhưng độ lệch chuẩn $2{,}355$ lớn hơn độ lớn $1{,}43$ của gradient, và $27\%$ số lượt đẩy $\theta$ ngược hướng gradient; bỏ $\gamma^t$ thì ước lượng chệch, có lúc ngược chiều. Bài tập tổng hợp cho thấy một lượt có thể làm $J$ giảm.
- **Thứ tự trên deck:** 4-00 → 4-13 (vòng đầy đủ NT-RL-14 bước 5–10).

#### `L09-4-00` Học trực tiếp chính sách: REINFORCE (điểm vào mạch 4)
- **Dữ liệu:** `section.strand-title`, `id="mach-4"`, `data-buoc="tieu-de-mach"`, `data-mach="chinh"`, `data-bai-toan="2"`. Mã dàn ý D00.
- **Mặt trang:** `h2`: `span.strand-number` "4." + "Học trực tiếp chính sách: REINFORCE"; `p.strand-keys strand-keys-list`, năm `span.key`:
  - "một lượt cho một ước lượng không chệch của gradient"
  - "mỗi lượt một bước tăng gradient, không phép cực đại"
  - "phương sai đến từ lợi tức, độ dài lượt và hàm điểm"
  - "bỏ trọng số chiết khấu hay dùng lượt cũ làm ước lượng chệch"
  - "bước học Robbins–Monro đưa tới một điểm dừng của lợi tức kỳ vọng"
- **Số đếm:** không đếm.
- **Ghi chú diễn giả:** Mạch này hoàn tất bài toán 2. Kết quả thừa hưởng: định lý gradient chính sách, viết gradient thành kỳ vọng trên một lượt. Ý cốt lõi: thay kỳ vọng bằng một lượt vừa chạy, rồi đi một bước tăng gradient. Kết quả trao đi: thuật toán REINFORCE, cùng phương sai lớn của nó, lý do của đường cơ sở. (≈ 90 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** 5. **Liên kết:** ← bài tập mạch 3; → ý tưởng.
- **Quyết định:** sửa (mạch cũ `L09-M5T`).

#### `L09-4-01` Ý tưởng REINFORCE
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="reinforce"`. Mã dàn ý D01 (ghi chú §4.1, đoạn mở).
- **Mặt trang:**
  - "Không biết $p$, kỳ vọng của định lý thay bằng một lượt."
  - hiển thị: $$\theta\leftarrow\theta+\alpha\,\widehat g,\qquad \widehat g=\sum_{t=0}^{T-1}\underbrace{\tB{\gamma^t}\tA{G_t}}_{(1)}\,\underbrace{\psi_\theta(S_t,A_t)}_{(2)}$$
  - chú giải: "(1) lợi tức từ $t$, chiết khấu về bước $0$ · (2) hướng tăng xác suất của $A_t$ · $\alpha$: bước học"
  - hình: `reinforce-loop-slide.svg` (đã vẽ; rộng 720 px); alt: "Vòng bốn khối nối bằng mũi tên: sinh lượt theo pi theta; tính lợi tức Gt từ cuối lượt; cộng g mũ bằng tổng gamma mũ t nhân Gt nhân psi t, cùng theta; cập nhật theta cộng alpha nhân g mũ. Mũi tên từ khối cuối quay về khối đầu: lượt mới với theta mới."
- **Số đếm:** ≈ 32 (đo; hình đã có, không nhãn dài); trần 40.
- **Ghi chú diễn giả:** Mỗi số hạng của kỳ vọng chỉ cần dữ liệu của một lượt và công thức của chính sách. Ước lượng $\widehat g$ là đại lượng bên trong kỳ vọng của định lý, tính trên lượt vừa chạy; số hạng (1) là lợi tức từ bước $t$, nhân $\gamma^t$ để chiết khấu về bước $0$, như trong $J=\mathbb E[G_0]$. Hình là vòng của thuật toán: sinh một lượt bằng chính sách hiện tại, tính lợi tức ngược từ cuối lượt, cộng các đóng góp, đi một bước tăng gradient, rồi sinh lượt mới. Cả mục tiêu lẫn bước chọn hành động đều không có phép cực đại. Tên REINFORCE là chữ viết tắt Williams (1992) đặt cho họ thuật toán của ông. (≈ 120 âm tiết)
- **Lý do:** NT-RL-14 bước 5 ("tương tự … khác ở …"); NT31 (công thức trung tâm của mạch; dòng thay số và dòng "Trực quan." ở trang sau, cùng tiêu đề). **Mục tiêu:** 5. **Liên kết:** ← tiêu đề mạch; → một cập nhật.
- **Bước tiến:** Thay kỳ vọng của định lý bằng một lượt, cho vòng của thuật toán.
- **Quyết định:** tách (D01 thành ý tưởng và một cập nhật; mục 7, lệch 11; v2 thêm sơ đồ vòng thuật toán, B16, câu so với Monte Carlo gradient sang `L09-4-03`).

#### `L09-4-02` Ý tưởng REINFORCE: một cập nhật trên lượt 2
- **Dữ liệu:** `data-buoc="y-tuong"`, `data-thuat-toan="reinforce"`, `class="compact"`. Mã dàn ý D01 (Ví dụ 09.11).
- **Mặt trang:**
  - "Lượt 2, $\theta=0$, $\tB\gamma=\tfrac12$, $\alpha=\tfrac14$; lợi tức tính ngược."
  - "**Nhắc lại:**"
  - hiển thị: $$\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}},\qquad p_{\mathrm M}=\Lambda(\Delta),\qquad p_{\mathrm N}=\Lambda(2\Delta)$$
  - bảng:

    | $t$ | $(S_t,A_t,\tA{R_{t+1}})$ | $\tA{G_t}$ | $\tB{\gamma^t}\tA{G_t}$ | $\psi_t$ | $\tB{\gamma^t}\tA{G_t}\psi_t$ | góp vào $\widehat g_{\mathrm{nh}}-\widehat g_{\mathrm{ch}}$, chưa nhân $\alpha$ |
    |---:|---|---:|---:|---|---|---:|
    | 0 | $(\mathrm M,\mathrm{ch},1)$ | $-\tfrac12$ | $-\tfrac12$ | $(\tfrac12;-\tfrac12)$ | $(-\tfrac14;\tfrac14)$ | $\tfrac12$ |
    | 1 | $(\mathrm M,\mathrm{nh},2)$ | $-3$ | $-\tfrac32$ | $(-\tfrac12;\tfrac12)$ | $(\tfrac34;-\tfrac34)$ | $-\tfrac32$ |
    | 2 | $(\mathrm N,\mathrm{nh},-10)$ | $-10$ | $-\tfrac52$ | $(-1;1)$ | $(\tfrac52;-\tfrac52)$ | $-5$ |

  - hiển thị: $$\widehat g=(3;-3),\qquad \Delta=\tfrac14(\tfrac12-\tfrac32-5)=-\tfrac32,\qquad J:\ \tfrac{24}{17}\approx1{,}41\ \to\ 2{,}28$$
  - "**Trực quan.** Lợi tức âm giảm xác suất của hành động đã làm, mạnh nhất ở bước cuối."
- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** Lợi tức tính ngược từ cuối lượt: $G_2=-10$, $G_1=2+\tfrac12(-10)=-3$, $G_0=1+\tfrac12(-3)=-\tfrac12$. Hàm điểm lấy từ bảng softmax tại $\theta=0$: ở Mát cộng trừ một nửa, ở Nóng cộng trừ một, dấu cộng ở tọa độ chậm khi hành động là chậm. Cột cuối là tọa độ nhanh trừ tọa độ chậm của đóng góp. Ở $t=0$, hành động là chậm, lợi tức âm, nên đóng góp đẩy $\Delta$ lên một nửa; hai bước sau là nhanh, đẩy $\Delta$ xuống ba phần hai và năm. Tổng âm sáu, nhân bước học một phần tư, cho $\Delta=-\tfrac32$, tức $\theta=(\tfrac34;-\tfrac34)$; xác suất chọn nhanh còn $0{,}182$ ở Mát và $0{,}047$ ở Nóng. (≈ 160 âm tiết)
- **Lý do:** NT31 (dòng thay số của công thức trung tâm); NT-RL-14 bước 5 (một cập nhật tính tay trước listing). **Mục tiêu:** 5. **Liên kết:** ← ý tưởng; → listing.
- **Bước tiến:** Tính tay một cập nhật trên lượt 2.
- **Quyết định:** tách (từ D01; v2 thêm cột đóng góp vào $\Delta$ và dòng "Trực quan." đủ nghĩa).

#### `L09-4-03` Thuật toán REINFORCE
- **Dữ liệu:** `data-buoc="thuat-toan"`, `data-thuat-toan="reinforce"`, `data-vai="chinh"`. Mã dàn ý D02 (Thuật toán 09.22).
- **Mặt trang:**
  - listing hai cột (`algo-listing-cols code-left`):
    - listing (`algo-listing`), thân chính:
      ```
      REINFORCE(M)   ▷ πθ, θ0, γ, α cho trước; M: số lượt
         ▷ T: độ dài lượt, ngẫu nhiên; x(s, a): đặc trưng
      1  θ ← θ0
      2  với k = 1, …, M:
      2.1    (S0, A0, R1, …, RT, ST) ← SINH-LƯỢT(πθ)   ▷ At ∼ πθ(· | St)
      2.2    (G0, …, GT−1) ← TÍNH-LỢI-TỨC(R1, …, RT, γ)   ▷ như Bài 05
      2.3    ĝ ← Σt γ^t Gt · HÀM-ĐIỂM(θ, St, At)   ▷ cùng θ đã sinh lượt
      2.4    θ ← CẬP-NHẬT-CHÍNH-SÁCH(θ, ĝ, α)   ▷ tăng gradient, dấu cộng
      3  trả θ
      ```
    - listing (`algo-listing`), hàm con mới:
      ```
      HÀM-ĐIỂM(θ, s, a)
      1  trả ∇θ log πθ(a | s)
         ▷ softmax, sở thích tuyến tính: x(s, a) − Σb πθ(b | s) x(s, b)

      CẬP-NHẬT-CHÍNH-SÁCH(θ, ĝ, α)
      1  trả θ + α ĝ
      ```
  - "**Đầu vào:** chính sách $\pi_\theta$ khả vi, $\theta_0$, $\tB\gamma$, $\alpha$, số lượt $M$. **Đầu ra:** $\theta$."
  - "Tương tự Monte Carlo gradient của Bài 07: chờ hết lượt, dùng lợi tức thực; khác ở hướng $\psi_\theta$ và chiều tăng $J$."
- **Số đếm:** ≈ 39 (đo); trần 40.
- **Ghi chú diễn giả:** Mỗi vòng ngoài là một lượt. Dòng 2.1 chạy chính sách hiện tại tới khi lượt kết thúc, ghi cả hành động; $\theta$ không đổi trong lượt. Dòng 2.2 tính lợi tức ngược từ cuối lượt, như thủ tục của Bài 05. Dòng 2.3 cộng các đóng góp, mọi hàm điểm tính tại cùng $\theta$ đã sinh lượt. Dòng 2.4 là bước tăng gradient, dấu cộng. Monte Carlo gradient của Bài 07, Thuật toán 07.10, đi theo gradient của giá trị xấp xỉ để giảm sai số bình phương; REINFORCE đi theo hàm điểm để tăng lợi tức kỳ vọng. Không có mạng giá trị, không có bộ nhớ phát lại, không có phép cực đại. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 6 (listing thân chính và hàm con); bài học Bài 07. **Mục tiêu:** 5. **Liên kết:** ← một cập nhật; → chạy tay.
- **Bước tiến:** Cho thuật toán REINFORCE đủ dòng.
- **Quyết định:** sửa (trang cũ `L09-25` cập nhật sau từng bước, $\theta$ đổi trong lượt; nay theo Thuật toán 09.22; v2 thêm "Đầu vào:/Đầu ra:", chú thích `▷` và câu so với Monte Carlo gradient).

#### `L09-4-04` Chạy tay REINFORCE trên lượt 1
- **Dữ liệu:** `data-buoc="chay-tay"`, `data-thuat-toan="reinforce"`, `class="compact"`. Mã dàn ý D03, D04 (Ví dụ 09.12).
- **Mặt trang:**
  - "Lượt 1 bốn bước, cùng $\theta=0$, $\alpha=\tfrac14$."
  - bảng `trace calc` (hàng hiện dần 1–4):

    | $t$ | $(S_t,A_t,\tA{R_{t+1}})$ | $\tA{G_t}$, TÍNH-LỢI-TỨC | $\tB{\gamma^t}\tA{G_t}$ | $\psi_t$, HÀM-ĐIỂM | $\tB{\gamma^t}\tA{G_t}\psi_t$ | góp vào $\widehat g_{\mathrm{nh}}-\widehat g_{\mathrm{ch}}$ |
    |---:|---|---:|---:|---|---|---:|
    | 0 | $(\mathrm M,\mathrm{nh},2)$ | $\tfrac74$ | $\tfrac74$ | $(-\tfrac12;\tfrac12)$ | $(-\tfrac78;\tfrac78)$ | $\tfrac74$ |
    | 1 | $(\mathrm N,\mathrm{ch},1)$ | $-\tfrac12$ | $-\tfrac14$ | $(1;-1)$ | $(-\tfrac14;\tfrac14)$ | $\tfrac12$ |
    | 2 | $(\mathrm M,\mathrm{nh},2)$ | $-3$ | $-\tfrac34$ | $(-\tfrac12;\tfrac12)$ | $(\tfrac38;-\tfrac38)$ | $-\tfrac34$ |
    | 3 | $(\mathrm N,\mathrm{nh},-10)$ | $-10$ | $-\tfrac54$ | $(-1;1)$ | $(\tfrac54;-\tfrac54)$ | $-\tfrac52$ |

  - (hiện dần 5) hiển thị: $$\widehat g=\bigl(-\tfrac78-\tfrac28+\tfrac38+\tfrac{10}8;\ \tfrac78+\tfrac28-\tfrac38-\tfrac{10}8\bigr)=(\tfrac12;-\tfrac12),\qquad \Delta=\tfrac14(\tfrac74+\tfrac12-\tfrac34-\tfrac52)=-\tfrac14$$
  - (hiện dần 6) "Dòng 2.4: $\theta=(\tfrac18;-\tfrac18)$, $p_{\mathrm M}\approx0{,}438$, $p_{\mathrm N}\approx0{,}378$; $J$: $1{,}41\to1{,}75$, kém lượt 2."
- **Số đếm:** ≈ 21 (đo); trần 40.
- **Ghi chú diễn giả:** Hàng một: lợi tức từ đầu là $2+\tfrac12\cdot1+\tfrac14\cdot2-\tfrac18\cdot10=\tfrac74$, dương, nên đóng góp tăng xác suất chọn nhanh ở Mát. Hàng hai: chậm ở Nóng có lợi tức âm một nửa, nên xác suất chọn chậm ở Nóng giảm, dù chậm là hành động tối ưu ở đó. Hàng ba và bốn: lợi tức âm, nhanh bị giảm xác suất. Tổng cột cuối là âm một; nhân bước học một phần tư, $\Delta$ xuống một phần tư, tức $\theta=(\tfrac18;-\tfrac18)$, so với ba phần hai của lượt 2. Hai lượt cho hai bước khác nhau từ cùng $\theta$. Đầu cột ghi hàm con của listing tính cột đó. (≈ 155 âm tiết)
- **Lý do:** NT23 (ví dụ duy nhất của mạch, một hàng mỗi bước; cột ghi hàm con ở ghi chú diễn giả); NT-RL-14 bước 6 (chạy tay ngay sau listing, có `.fragment`). **Mục tiêu:** 5. **Liên kết:** ← listing; → cài đặt.
- **Bước tiến:** Chạy tay trên lượt 1, theo từng hàm con.
- **Quyết định:** gộp (D03 bảng và D04 bước; mục 7, lệch 11; v2 thêm cột đóng góp vào $\Delta$ và tên hàm con ở đầu cột, gợi ý toàn bài).

#### `L09-4-05` Cài đặt REINFORCE
- **Dữ liệu:** `data-buoc="cai-dat"`, `data-thuat-toan="reinforce"`. Mã dàn ý D05 (Nhận xét 09.24).
- **Mặt trang:**
  - `ul`:
    - "Lấy mẫu $A_t\sim\pi_\theta$ (`sample_action`); `argmax` làm mất tính không chệch."
    - "$\tA{G_t}$ có sau khi hết lượt (`compute_returns`); $\theta$ giữ nguyên trong lượt."
    - "Mất mát thay thế (surrogate loss) $L=-\sum_t\tB{\gamma^t}\tA{G_t}\log\pi_\theta(A_t\mid S_t)$, $\tA{G_t}$ hằng: $-\nabla L=\widehat g$ (`reinforce_loss`)."
- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** Chọn `argmax` làm lượt không còn do $\pi_\theta$ sinh, và tính không chệch mất. Hộp REINFORCE của Sutton và Barto cập nhật sau từng bước với $\theta$ đang đổi; chỉ cách cộng dồn cho một mẫu của gradient tại $\theta$ đã sinh lượt. Thư viện học sâu hạ gradient, nên cài đặt cực tiểu hóa $L$; khi $G_t$ là hằng, âm gradient của $L$ bằng $\widehat g$, còn giá trị của $L$ không đo chất lượng chính sách. Lượt bị cắt vì giới hạn số bước thiếu phần thưởng sau điểm cắt; trên xe đua, với giới hạn 200 bước, phần thiếu của lợi tức có trọng số không quá $2^{-200}$. Các hàm `reinforce_grad`, `train_reinforce` ghép mọi bước. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 7 (điểm cài đặt, tên hàm, không đoạn mã). **Mục tiêu:** 5. **Liên kết:** ← chạy tay; → tính không chệch.
- **Bước tiến:** Nêu cách viết mã giữ ước lượng không chệch.
- **Quyết định:** thêm (bản cũ không có trang cài đặt).

#### `L09-4-06` Tính đúng: REINFORCE ước lượng không chệch gradient
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="reinforce"`. Mã dàn ý D06 (Hệ quả 09.23).
- **Mặt trang:**
  - "Tại $\theta=0$, lượt 1 cho $(\tfrac12;-\tfrac12)$, lượt 2 cho $(3;-3)$."
  - "**Giả thiết:** như định lý; lượt do $\pi_\theta$ hiện tại sinh, $\theta$ cố định."
  - "**Kết luận:**"
  - hiển thị: $$\mathbb E[\widehat g]=\nabla J(\theta),\qquad \theta=0:\ \ \mathbb E[\widehat g]=(\tfrac{414}{289};-\tfrac{414}{289})$$
  - "vì $\widehat g$ là đại lượng trong kỳ vọng của định lý."
- **Số đếm:** ≈ 37 (đo); trần 50 (trang "Tính đúng", không hình).
- **Ghi chú diễn giả:** Hệ quả 09.23 là một dòng: kỳ vọng của $\widehat g$ trên lượt có phân phối của chính sách hiện tại là vế phải của định lý. Hai lượt của xe đua cho hai ước lượng rất khác nhau; trung bình trên mọi lượt mới cho gradient. Phi ví dụ, lượt do $\theta$ cũ sinh, ở trang sau, có số. (≈ 115 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (đánh giá: độ chệch, có giả thiết); dòng "vì" (mục 1.7). **Mục tiêu:** 5. **Liên kết:** ← cài đặt; → phương sai.
- **Bước tiến:** Chứng minh một lượt cho ước lượng không chệch.
- **Quyết định:** sửa (trang cũ `L09-26`; v2 phi ví dụ nêu vì sao, T17; v3 chuyển phi ví dụ sang `L09-4-08` dưới dạng một hàng bảng có số của Tình huống 09.2, câu nối nêu hai lượt tại $\theta=0$).

#### `L09-4-07` Phương sai: lợi tức, độ dài lượt, dấu hàm điểm
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="reinforce"`, `class="compact"`. Mã dàn ý D07 (Ví dụ 09.13).
- **Mặt trang:**
  - "Phương sai đến từ lợi tức, độ dài lượt và dấu của hàm điểm."
  - hình, một cột:
    - hình: `reinforce-three-steps-slide.svg` (rộng 760 px, một cột); alt: "Đường J theo Delta. Từ theta bằng 0, J xấp xỉ 1,41, bốn mũi tên: lượt 1 tới Delta âm 1/4, J xấp xỉ 1,75; lượt 2 tới âm 3/2, J xấp xỉ 2,28; lượt ngắn tới âm 13/4, J xấp xỉ 2,07, vượt đỉnh; kỳ vọng tới âm 0,72, J xấp xỉ 2,16."
  - "Lượt ngắn: nhanh ở Mát rồi nhanh ở Nóng."
  - "Tại $\theta=0$, mỗi tọa độ có độ lệch chuẩn $2{,}355>1{,}43=\lvert\partial J/\partial\theta_k\rvert$; $27\%$ số lượt ngược gradient."
- **Số đếm:** ≈ 38 (đo); trần 40.
- **Ghi chú diễn giả:** Xác suất của ba lượt dưới $\pi_0$ là một phần 128, một phần 16 và một phần tám. Lượt ngắn là nhanh ở Mát, sang Nóng, nhanh ở Nóng; nó có xác suất lớn nhất trong mọi lượt và cho $\widehat g=(\tfrac{13}2;-\tfrac{13}2)$, bước dài nhất, đưa $\Delta$ qua đỉnh của đường $J$. Bước kỳ vọng là $\alpha$ nhân gradient đúng. Độ lệch chuẩn, gấp $1{,}6$ lần độ lớn $1{,}43$ của gradient, và tỉ lệ $27\%$ tính bằng máy trên toàn bộ phân phối của lượt. Ba nguồn phương sai: lợi tức ngẫu nhiên; độ dài lượt ngẫu nhiên, kỳ vọng tám bước; hàm điểm đổi dấu theo hành động được lấy mẫu. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (đánh giá có số: phương sai); mục tiêu 5 ("nêu nguồn phương sai"); NT30. **Mục tiêu:** 5. **Liên kết:** ← không chệch; → bỏ $\gamma^t$.
- **Bước tiến:** Đo phương sai và nêu nguồn của nó, trả lời phần "dao động" của câu hỏi mạch.
- **Quyết định:** sửa (trang cũ `L09-27` nêu phương sai không có số; v2 giải thích "lượt ngắn", $\pi_0$, câu nguồn phương sai đủ nghĩa, B13).
- **Quyết định:** sửa — tiêu đề deck cuối nêu ba nguồn phương sai; hình `reinforce-three-steps-slide.svg` thay bằng hình nội tuyến (SVG trong trang, 900×575, `role="img"`): ba bước REINFORCE từ $\theta=0$ trên đường $J$, lượt ngắn vượt đỉnh, một lượt hiếm ngược gradient, bước kỳ vọng ở giữa, vạch $J=2$ của luôn chậm, xem review-log G5.

#### `L09-4-08` Ước lượng chệch: hai lối tắt khi cài đặt
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="reinforce"`. Mã dàn ý D08 (Ví dụ 09.14).
- **Mặt trang:**
  - "Nhiều cài đặt bỏ $\tB{\gamma^t}$ khỏi $\widehat g$."
  - "Lượt 1:"
  - hiển thị: $$\sum_t\tA{G_t}\psi_t=\tfrac74(-\tfrac12;\tfrac12)-\tfrac12(1;-1)-3(-\tfrac12;\tfrac12)-10(-1;1)=(\tfrac{81}8;-\tfrac{81}8)$$
  - bảng:

    | Ước lượng | $\theta$ | kỳ vọng | $\nabla J(\theta)$ |
    |---|---|---|---|
    | bỏ $\tB{\gamma^t}$ | $(0;0)$ | $(11;-11)$ | $(1{,}43;-1{,}43)$ |
    | bỏ $\tB{\gamma^t}$ | $(\tfrac34;-\tfrac34)$ | $(8{,}86;-8{,}86)$ | $(-0{,}094;0{,}094)$ |
    | phi ví dụ: lượt cũ của $\pi_0$ | $(\tfrac34;-\tfrac34)$ | $(1{,}75;-1{,}75)$ | $(-0{,}094;0{,}094)$ |

  - "Tại $(\tfrac34;-\tfrac34)$, cả hai kỳ vọng ngược chiều $\nabla J$: bước đi xuống."
- **Số đếm:** ≈ 33 (đo); trần 40.
- **Ghi chú diễn giả:** Bỏ $\gamma^t$ nghĩa là mỗi bước được tính như bước đầu của một lượt mới. Trên lượt 1, ước lượng thành $(\tfrac{81}8;-\tfrac{81}8)$ thay cho $(\tfrac12;-\tfrac12)$. Tại $\theta=0$, kỳ vọng của nó cùng chiều gradient nhưng dài gấp gần tám lần. Tại $\theta=(\tfrac34;-\tfrac34)$, sau cập nhật của lượt 2, kỳ vọng ngược chiều: gradient đúng muốn tăng $\Delta$ một chút, ước lượng bỏ $\gamma^t$ đẩy $\Delta$ xuống mạnh. Ước lượng này không là mẫu của $\nabla J$ với $J=\mathbb E[G_0]$: lần ghé muộn nặng như lần ghé sớm. Hàng ba là phi ví dụ của tính không chệch, Tình huống 09.2: các lượt cũ của $\pi_0$ trong một bộ nhớ, tính hàm điểm tại $\theta$ hiện tại. Chúng vi phạm giả thiết "lượt do $\pi_\theta$ hiện tại sinh"; tọa độ đầu của kỳ vọng là $-0{,}496$ từ Mát cộng $2{,}243$ từ Nóng, khoảng $1{,}75$, ngược chiều gradient đúng; đó là lý do REINFORCE không dùng bộ nhớ phát lại. (≈ 190 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (giới hạn khi bỏ một giả thiết, có số); NT-RL-20 (phi ví dụ: ước lượng bỏ $\gamma^t$, thuộc tính vi phạm là không chệch, vì sao); số đã kiểm với ghi chú Ví dụ 09.14. **Mục tiêu:** 5. **Liên kết:** ← phương sai; → hội tụ và chi phí.
- **Bước tiến:** Cho thấy bỏ $\gamma^t$ làm mất tính không chệch.
- **Quyết định:** thêm (bản cũ không có; v3 thêm hàng phi ví dụ lượt cũ chuyển từ `L09-4-06`, đổi tiêu đề theo hai hàng).
- **Quyết định:** sửa — tiêu đề deck cuối; hàng ba ghi rõ "giữ $\gamma^t$", câu "nhiều cài đặt bỏ $\gamma^t$" bỏ vì ghi chú không có căn cứ (rà độ chính xác v1), $\pi_0$ không nêu trên mặt trang (rà v3), xem review-log G5.

#### `L09-4-09` Hội tụ của REINFORCE; chi phí $O(Td)$ mỗi lượt
- **Dữ liệu:** `data-buoc="danh-gia"`, `data-thuat-toan="reinforce"`. Mã dàn ý D09 (Nhận xét 09.25).
- **Mặt trang:**
  - "**Giả thiết:** bước học $\alpha_k$ thỏa Robbins–Monro:"
  - hiển thị: $$\sum_k\alpha_k=\infty,\qquad \sum_k\alpha_k^2<\infty$$
  - "**Kết luận:** tới một điểm dừng của $J$, thường là cực đại địa phương."
  - "Mỗi lượt $T$ bước tốn $O(Td)$ phép tính, chỉ dùng một lần."
  - "Xe đua, $\alpha=\tfrac1{32}$ cố định, $1\,000$ lượt: $J$ trung bình $1{,}41\to2{,}24$, dưới đỉnh $2{,}29$."
- **Số đếm:** ≈ 47 (đo); trần 50 (trang "Hội tụ", không hình).
- **Ghi chú diễn giả:** Nguồn của kết luận: Sutton và Barto (2018), tr. 329. Với bước học đủ nhỏ, mỗi bước làm $J$ tăng theo kỳ vọng; điều kiện Robbins–Monro đủ cho hội tụ tới một điểm dừng, thường là cực đại địa phương, không bảo đảm cực đại toàn cục. Mỗi lượt cần $T$ hàm điểm, mỗi hàm điểm $d$ phép tính, và bộ nhớ cho một lượt. Không có mạng giá trị, không có bộ nhớ phát lại. Mỗi lượt chỉ dùng một lần, và phương sai lớn buộc bước học nhỏ. Lần chạy dùng $\alpha=\tfrac1{32}$ cố định, không thỏa Robbins–Monro, trên sáu hạt giống 0 đến 5; đỉnh của lớp softmax là $J\approx2{,}29$ tại $\Delta\approx-1{,}27$, một điểm dừng. Sau một nghìn lượt, trung bình $2{,}24$ đã vượt $2$ của mọi chính sách tham lam nhưng vẫn dưới cực đại $2{,}29$ của lớp softmax. Hội tụ chậm vì phương sai, chưa phải vì độ chệch. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 8 (hội tụ có giả thiết quyết định, chi phí, kết quả chạy có điều kiện). **Mục tiêu:** 5. **Liên kết:** ← bỏ $\gamma^t$; → câu hỏi.
- **Bước tiến:** Nêu giả thiết hội tụ và chi phí, phần "tốn kém" của câu hỏi mạch.
- **Quyết định:** thêm (bản cũ không có số chạy; v2 câu chi phí và kết quả chạy đủ nghĩa, tiêu đề giữ chữ "Hội tụ" ở đầu, B13, N12).
- **Quyết định:** sửa — tiêu đề deck cuối, xem review-log G5.

#### `L09-4-10` Câu hỏi: một bước REINFORCE sau đỉnh của $J$
- **Dữ liệu:** `data-buoc="cau-hoi"`. Mã dàn ý D10.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** $\Delta=-\tfrac32$ đã qua đỉnh. Bước REINFORCE trên lượt 2 làm $J$ tăng hay giảm?"
  - `ol type="A"`: "tăng, vì không chệch" · "giảm" · "không đổi"
  - (hiện dần 1) "**Lời giải:** B. A nhầm kỳ vọng với một lượt; lượt 2 kéo $\Delta$ xa đỉnh."
- **Số đếm:** ≈ 39 (đo); trần 40.
- **Ghi chú diễn giả:** Phương án A nhầm kỳ vọng với từng lượt: không chệch nói về trung bình trên mọi lượt, còn bước này chỉ dùng một lượt. Tại $\Delta=-\tfrac32$, gradient đúng đã đổi chiều, $(-0{,}094;0{,}094)$, nhưng lượt 2 có ba lợi tức âm: bước chậm đầu đẩy $\Delta$ lên một chút, hai bước nhanh, nhất là nhanh ở Nóng với âm mười, kéo $\Delta$ xuống mạnh. Phương án C nghĩ gần điểm dừng thì bước bằng không; ước lượng của một lượt khác gradient, nên bước vẫn dài. Bài tập tổng hợp ngay sau tính số: $J$ giảm từ $2{,}2792$ xuống $2{,}0230$. (≈ 150 âm tiết)
- **Lý do:** NT33 (phương án theo hiểu nhầm ở mục 1.9; đáp án không in ở trang trước, cần suy chiều của bước từ dấu các đóng góp). **Mục tiêu:** 5. **Liên kết:** ← hội tụ; → bài tập.
- **Bước tiến:** Kiểm hiểu khác biệt giữa kỳ vọng và một lượt.
- **Quyết định:** thêm (bản cũ không có câu hỏi ở mạch này; v2 thay câu hỏi cũ, vốn hỏi lại tỉ lệ $27\%$ in ở `L09-4-07`, B11).

#### `L09-4-11` Bài tập: đơn vị Bernoulli–logistic
- **Dữ liệu:** `data-buoc="bai-tap"`. Mã dàn ý D11 (Bài tập 09.16, Sutton và Barto Bài tập 13.5).
- **Mặt trang:**
  - "**Câu hỏi:** (Bài tập 09.16) Đơn vị Bernoulli–logistic, một đơn vị ngẫu nhiên giống nơ-ron: đầu vào $x(S_t)\in\mathbb R^d$, đầu ra $A_t\in\{0,1\}$, $\Pr(A_t=1)=P_t$; softmax trên hai sở thích có hiệu $h(s,1,\theta)-h(s,0,\theta)=\theta^\top x(s)$."
  - "(a) Chứng minh $P_t=\Lambda(\theta^\top x(S_t))$."
  - "(b) Tính $\nabla_\theta\log\pi_\theta(a\mid s)$ cho $a=1$, $a=0$, viết thành một biểu thức theo $a$, $P$, $x(s)$; kiểm kỳ vọng bằng $0$."
  - "(c) Viết cập nhật REINFORCE sau từng bước của Sutton và Barto, $\theta_{t+1}=\theta_t+\alpha\tB{\gamma^t}\tA{G_t}\psi_{\theta_t}(S_t,A_t)$, theo $A_t$, $P_t$, $x(S_t)$; rồi viết hạng thứ $t$ của $\widehat g$."
- **Số đếm:** ≈ 78 (đo); trần 80 (trang "Bài tập" không lời giải).
- **Ghi chú diễn giả:** Bài lấy từ Bài tập 13.5 của Sutton và Barto. Một đơn vị Bernoulli–logistic là một đơn vị ngẫu nhiên giống nơ-ron, cho đầu ra một với xác suất logistic của tổ hợp tuyến tính đầu vào. Trên xe đua, xác suất chọn nhanh $\Lambda(o(s)\Delta)$ là một đơn vị như vậy. Câu (b) dùng Bài tập 09.13(a). Câu (c) phân biệt cập nhật sau từng bước của sách, với $\theta$ đổi trong lượt, và một hạng của $\widehat g$ trong thuật toán của bài, với $\theta$ cố định cả lượt. Lời giải có trong tập bài tập của bài. (≈ 140 âm tiết)
- **Lý do:** NT-RL-14 bước 10. **Mục tiêu:** 5. **Liên kết:** ← câu hỏi; → bài tập tổng hợp.
- **Bước tiến:** Giao bài luyện REINFORCE trên đơn vị hai hành động.
- **Quyết định:** thêm (bài mới của `exercises.md`; v2 câu (c) đúng chữ của `exercises.md`, mở bằng "Câu hỏi:", N10).

#### `L09-4-12` Bài tập: tổng hợp trên xe đua
- **Dữ liệu:** `data-buoc="bai-tap"`. Mã dàn ý D12 (Bài tập 09.10 của ghi chú).
- **Mặt trang:**
  - "**Câu hỏi:** (Bài tập 09.10) Sau cập nhật trên lượt 2, $\theta=(\tfrac34;-\tfrac34)$. Lượt kế tiếp lại là lượt 2: $(\mathrm M,\mathrm{ch},1)$, $(\mathrm M,\mathrm{nh},2)$, $(\mathrm N,\mathrm{nh},-10)$."
  - "(a) Tính $p_{\mathrm M}$, $p_{\mathrm N}$ và ba hàm điểm cần dùng."
  - "(b) Tính $\widehat g$."
  - "(c) Tính $\theta$ sau bước $\alpha=\tfrac14$; so $J$ trước và sau bước."
  - "(d) So cách REINFORCE và mục tiêu DQN kép dùng phần thưởng của chuyển $(\mathrm M,\mathrm{nh},2,\mathrm N)$."
- **Số đếm:** ≈ 62 (đo); trần 80 (trang "Bài tập" không lời giải).
- **Ghi chú diễn giả:** Bài tổng hợp dùng cả hai nửa của bài: hàm điểm và REINFORCE của mạch 3 và 4, mục tiêu DQN kép của mạch 2. Gợi ý: với softmax trên đặc trưng mức nóng, hàm điểm của chậm là $o(s)\,p_s\,(1;-1)$, của nhanh là $o(s)(1-p_s)(-1;1)$. Đỉnh của đường $J$ ở $\Delta\approx-1{,}27$. (≈ 90 âm tiết)
- **Lý do:** dàn ý D12 (bài tổng hợp của bài, lời giải trên mặt trang ở trang sau); NT-RL-14 bước 10. **Mục tiêu:** 2, 5. **Liên kết:** ← bài tập 09.16; → lời giải.
- **Bước tiến:** Giao bài tổng hợp dùng cả hai nửa của bài.
- **Quyết định:** sửa (trang cũ `X03` dùng lưới; nay xe đua).

#### `L09-4-13` Bài tập: tổng hợp trên xe đua, lời giải
- **Dữ liệu:** `data-buoc="bai-tap"`, `class="compact"`. Mã dàn ý D12 (lời giải Bài tập 09.10).
- **Mặt trang:**
  - "**Lời giải:**"
  - bảng `trace calc` (hàng hiện dần 1–5):

    | Câu | Phép tính | Kết quả |
    |---|---|---|
    | (a) | $\Delta=-\tfrac32$: $p_{\mathrm M}=\Lambda(-1{,}5)$, $p_{\mathrm N}=\Lambda(-3)$ | $0{,}1824$; $0{,}0474$ |
    | (a) | $\psi(\mathrm M,\mathrm{ch})=p_{\mathrm M}(1;-1)$, $\psi(\mathrm M,\mathrm{nh})=(1-p_{\mathrm M})(-1;1)$, $\psi(\mathrm N,\mathrm{nh})=2(1-p_{\mathrm N})(-1;1)$ | $0{,}1824(1;-1)$, $0{,}8176(-1;1)$, $1{,}9051(-1;1)$ |
    | (b) | $-\tfrac12\cdot0{,}1824+\tfrac32\cdot0{,}8176+\tfrac52\cdot1{,}9051$ | $\widehat g\approx(5{,}898;-5{,}898)$ |
    | (c) | $\theta=(\tfrac34;-\tfrac34)+\tfrac14\widehat g$, $\Delta\approx-4{,}449$ | $J$: $2{,}2792\to2{,}0230$ |
    | (d) | REINFORCE: $\tB\gamma\tA{G_1}=-\tfrac32$, lợi tức thực; DQN kép: $\tA2+\tB\gamma\,\tD{Q_{\tC{\theta^-}}(\mathrm N,a^*)}$ | không bootstrap ↔ bootstrap |

  - (hiện dần 6) "$\widehat g$ không chệch, nhưng một lượt có thể làm $J$ giảm."
- **Số đếm:** ≈ 32 (đo); trần 40 (trang "Bài tập" có "Lời giải:").
- **Ghi chú diễn giả:** Câu (a): hàm điểm của chậm ở Mát là $p_{\mathrm M}(1;-1)$; của nhanh ở Mát là $(1-p_{\mathrm M})(-1;1)$; của nhanh ở Nóng nhân thêm mức nóng hai. Câu (b): trọng số $\gamma^tG_t$ như cập nhật trước, $(-\tfrac12;-\tfrac32;-\tfrac52)$. Câu (c): $\theta$ trước bước đã qua đỉnh $\Delta\approx-1{,}27$, và lượt này đẩy tiếp cùng chiều, nên $J$ giảm. Câu (d): REINFORCE dùng phần thưởng hai cộng mọi phần thưởng sau đó của lượt thực tế, không phép cực đại; DQN kép dùng phần thưởng một bước cộng giá trị ước lượng ở Nóng, với hành động do mạng trực tuyến chọn bằng phép cực đại. (≈ 150 âm tiết)
- **Lý do:** NT-RL-14 bước 10 (bài tổng hợp có "Lời giải:" trên mặt trang, một hàng mỗi câu). **Mục tiêu:** 2, 5. **Liên kết:** ← đề; → mạch 5.
- **Bước tiến:** Giải bài tổng hợp: một lượt làm $J$ giảm.
- **Quyết định:** sửa (trang cũ `X03b`; v2 tách câu (a) thành xác suất và ba hàm điểm có dấu, T16e).

### Mạch 5. Tổng kết

- **Dòng dẫn (cho người viết, không lên trang):** đặt hai cách sửa phép cực đại cạnh nhau, với giả thiết không được bỏ và giới hạn còn lại.
- **Câu chuyện:** Bài toán 1 được giải bằng cách tách chọn khỏi đánh giá: không chệch lên khi hai bản độc lập, chỉ giảm có hướng khi bản thứ hai là mạng mục tiêu. Bài toán 2 được giải bằng cách học trực tiếp một chính sách khả vi: định lý gradient chính sách cho một kỳ vọng trên lượt, REINFORCE lấy mẫu nó không chệch nhưng với phương sai lớn. Không có khái niệm mới; phương sai lớn mở Bài 10.
- **Thứ tự trên deck:** 5-00 → 5-06. Định tính (TB32): các bảng nêu kết quả và giả thiết, không thêm số mới.

#### `L09-5-00` Tổng kết (điểm vào mạch 5)
- **Dữ liệu:** `section.strand-title`, `id="mach-5"`, `data-buoc="tieu-de-mach"`, `data-mach="tong-ket"`. Mã dàn ý E00.
- **Mặt trang:** `h2`: `span.strand-number` "5." + "Tổng kết"; `p.strand-keys strand-keys-list`, năm `span.key`:
  - "ước lượng kép không chệch lên khi hai bản độc lập và bản đánh giá không chệch"
  - "DQN kép: mạng trực tuyến chọn, mạng mục tiêu đánh giá"
  - "mạng mục tiêu là bản sao trễ, nên DQN kép chỉ giảm chệch lên"
  - "gradient chính sách là kỳ vọng trên lượt"
  - "REINFORCE không chệch, phương sai lớn"
- **Số đếm:** không đếm.
- **Ghi chú diễn giả:** Mạch cuối gom kết quả của cả bài. Kết quả thừa hưởng: DQN kép, Q-learning kép, định lý gradient chính sách và REINFORCE. Việc của mạch: nêu giả thiết không được bỏ của từng kết quả, so ba thuật toán, trả lời câu hỏi trung tâm. Kết quả trao đi: phương sai của REINFORCE, bài toán của bài sau. (≈ 90 âm tiết)
- **Lý do:** NT15, NT-RL-18. **Mục tiêu:** cả năm. **Liên kết:** ← lời giải bài tổng hợp; → bảng kết quả.
- **Quyết định:** sửa (mạch cũ `L09-M6T`).

#### `L09-5-01` Tổng kết các kết quả
- **Dữ liệu:** `data-buoc="tong-ket"`, `class="compact"`. Mã dàn ý E01.
- **Mặt trang:**
  - bảng:

    | Kết quả | Giả thiết không được bỏ | Công thức |
    |---|---|---|
    | phép cực đại chệch lên | ước lượng không chệch | $\mathbb E[\max_a\tD{\widehat Q_a}]\ge\max_a\tD{q_a}$ |
    | ước lượng kép không chệch lên | hai bản độc lập; bản đánh giá không chệch | $\mathbb E[\tD{\widehat Q^B_{a^*}}]\le\max_a\tD{q_a}$ |
    | DQN kép không nâng mục tiêu | cùng $\tC{\theta^-}$, $Z=0$; bằng nhau khi $\tC{\theta^-}=\theta$ | $\tD{Q_{\tC{\theta^-}}(O',a^*)}\le\max_{a'}\tD{Q_{\tC{\theta^-}}(O',a')}$ |
    | định lý gradient chính sách | $p$ không chứa $\theta$; softmax tuyến tính hay Gaussian $\sigma$ cố định; phần thưởng bị chặn; lượt bị chặn hoặc MDP hữu hạn, $\tB\gamma<1$ | $\nabla J=\mathbb E[\sum_t\tB{\gamma^t}\tA{G_t}\psi_t]$ |
    | REINFORCE không chệch | lượt do $\pi_\theta$ hiện tại sinh | $\mathbb E[\widehat g]=\nabla J$ |

- **Số đếm:** ≈ 76 (đo); trần 80.
- **Ghi chú diễn giả:** Hàng một: bỏ giả thiết không chệch thì dấu của độ chệch đổi, như ước lượng chệch xuống một đơn vị. Hàng hai: với một bản, cực đại chệch lên; với hai bản không độc lập, như mạng trực tuyến và mạng mục tiêu, chỉ còn hướng giảm. Hàng ba đúng ở mọi mẫu không kết thúc, và dấu bằng ngay sau đồng bộ. Hàng bốn cần softmax với sở thích tuyến tính hay Gaussian với $\sigma$ cố định, đặc trưng bị chặn, để hàm điểm bị chặn; hai lớp này khả vi và có miền hỗ trợ không đổi, nên giả thiết (G2) đã nằm trong chúng; với MDP hữu hạn và $\gamma<1$, như xe đua, cận độ dài lượt bỏ được (Sutton và cộng sự 2000). Hàng năm: lượt của $\theta$ cũ hay lượt sinh bằng `argmax` làm mất tính không chệch. (≈ 140 âm tiết)
- **Lý do:** NT15 (bảng `Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán`, một hàng mỗi kết quả chính). **Mục tiêu:** 1, 2, 4, 5. **Liên kết:** ← tiêu đề mạch; → so sánh phương pháp.
- **Bước tiến:** Gom các kết quả cùng giả thiết không được bỏ.
- **Quyết định:** sửa (trang cũ `L09-K1` có bảy hàng; v2 sửa giả thiết các hàng 2–4 theo ghi chú, B3; v3 hàng bốn ghi đúng (G4) "softmax tuyến tính hay Gaussian $\sigma$ cố định", câu nối bỏ để giữ trần).

#### `L09-5-02` So sánh ba thuật toán của bài
- **Dữ liệu:** `data-buoc="tong-ket"`, `class="compact"`. Mã dàn ý E02.
- **Mặt trang:**
  - bảng:

    | Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Điều kiện dừng | Giới hạn |
    |---|---|---|---|---|
    | DQN kép | bước gradient về $\tC y=\tA R+\tB\gamma(1-Z)\tD{Q_{\tC{\theta^-}}(O',a^*)}$ | lô từ bộ nhớ phát lại | hết $T_{\mathrm{env}}$ bước | bản sao trễ chỉ giảm chệch lên; vẫn chọn bằng phép cực đại |
    | Q-learning kép | đồng xu chọn bảng; bảng đó chọn, bảng kia đánh giá | từng chuyển | hết $K$ lượt | chỉ dạng bảng; có thể chệch xuống |
    | REINFORCE | $\theta\leftarrow\theta+\alpha\sum_t\tB{\gamma^t}\tA{G_t}\psi_t$ | một lượt của $\pi_\theta$ hiện tại | hết $M$ lượt | phương sai lớn |

- **Số đếm:** ≈ 75 (đo); trần 80.
- **Ghi chú diễn giả:** DQN kép và Q-learning kép bootstrap và học ngoài chính sách; REINFORCE dùng lợi tức thực tế, học trên chính sách, và bỏ mỗi lượt sau một lần dùng. DQN kép vẫn đạt $J\le2$ trên đặc trưng mức nóng, vì hành động chọn bằng phép cực đại. REINFORCE học trong lớp softmax, nơi cực đại $2{,}29$ vượt mọi chính sách tham lam, nhưng mỗi bước dao động mạnh theo lượt. Bộ ba bất ổn vẫn còn với DQN kép. (≈ 115 âm tiết)
- **Lý do:** NT15 (bảng `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Điều kiện dừng` cho bài nhiều thuật toán). **Mục tiêu:** 2, 5. **Liên kết:** ← bảng kết quả; → vấn đề trung tâm.
- **Bước tiến:** So ba thuật toán và giới hạn của từng thuật toán.
- **Quyết định:** thêm (bản cũ không so ba thuật toán; v2 đưa dòng giới hạn vào cột "Giới hạn", B14; v3 cột "Giới hạn" nêu bản sao trễ và chệch xuống, câu nối bỏ để giữ trần; cột "Điều kiện dừng" giữ theo khuôn bảng tổng kết của `CLAUDE.md` học phần).

#### `L09-5-03` Tổng kết: vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`, `class="compact"`. Mã dàn ý E03.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** Làm thế nào để học khi phép cực đại trên giá trị ước lượng làm mục tiêu chệch lên và làm chính sách đổi hành động đột ngột?"
  - hình: `anchor-max-deck-slide.svg` (rộng 700 px); alt như `L09-1-04`.
  - (hiện dần 1) "Mục tiêu: một bản chọn, bản khác đánh giá, không chệch lên khi hai bản độc lập và bản đánh giá không chệch; DQN kép chỉ giảm có hướng."
  - (hiện dần 2) "Chính sách: học trực tiếp $\pi_\theta$ khả vi; REINFORCE trên lượt của $\pi_\theta$ hiện tại không chệch, phương sai lớn."
- **Số đếm:** ≈ 79 (đo); trần 80.
- **Ghi chú diễn giả:** Hai câu trả lời đều có điều kiện. Câu đầu dựa trên Mệnh đề 09.4: độc lập là giả thiết quyết định, và DQN kép, với mạng mục tiêu làm bản thứ hai, chỉ thỏa gần đúng; số đo trên Atari của van Hasselt, Guez và Silver (2016) cho thấy hướng giảm. Câu sau dựa trên định lý gradient chính sách (Sutton và cộng sự 2000) và Hệ quả 09.23, với lượt do chính sách hiện tại sinh; trên xe đua, độ lệch chuẩn của ước lượng lớn gấp $1{,}6$ lần độ lớn gradient. Hai cách không loại trừ nhau: một hàm giá trị có thể giảm phương sai của gradient chính sách, việc của bài sau. (≈ 130 âm tiết)
- **Lý do:** NT11, TB32 (vấn đề trung tâm của cả bài, câu trả lời có điều kiện, hình neo định tính, nguồn ở ghi chú diễn giả). **Mục tiêu:** cả năm. **Liên kết:** ← so sánh; → tự kiểm tra.
- **Bước tiến:** Trả lời câu hỏi trung tâm có điều kiện.
- **Quyết định:** sửa (trang cũ `L09-K3` trả lời theo từng mạch; v2 nhãn hộp "Câu hỏi:" theo chốt C3, hai câu trả lời nêu đủ điều kiện).
- **Quyết định:** sửa — tiêu đề deck cuối; hình `anchor-max-deck-slide.svg` thay bằng hình neo nội tuyến (SVG trong trang, 1176×244, `role="img"`) có khối ước lượng kép, Q-learning kép, hai giới hạn mở nét đứt và mũi tên nét đứt từ giới hạn của nhánh 1 sang bài toán 2, xem review-log G5.

#### `L09-5-04` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="tu-kiem-tra"`. Mã dàn ý E04.
- **Mặt trang:**
  - "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - `ol`:
    - "Giả thiết nào của ước lượng kép mà DQN kép không thỏa?"
    - "Vì sao hàm điểm nhân với $\tB{\gamma^t}\tA{G_t}$ thay cho $\tA{G_0}$ vẫn cho đúng gradient?"
    - "Phép cực đại ở hai chỗ nào của DQN, và mỗi phương pháp của bài sửa chỗ nào?"
    - "Dùng chính sách ε-tham lam theo $\tD{Q_\theta}$ làm $\pi_\theta$ trong REINFORCE thì vi phạm giả thiết nào của định lý?"
- **Số đếm:** ≈ 74 (đo); trần 80.
- **Ghi chú diễn giả:** Lời giải. Một: Mệnh đề 09.4 cần hai bản độc lập; mạng mục tiêu là bản sao trễ của mạng trực tuyến, học trên cùng bộ nhớ, nên hai bản phụ thuộc nhau và giả thiết độc lập không thỏa. Hai: Bổ đề 09.19; $G_0=G_{<t}+\gamma^tG_t$, phần thưởng trước bước $t$ là hàm của lịch sử, và khi biết lịch sử, hàm điểm có kỳ vọng không theo Mệnh đề 09.16; thừa số $\gamma^t$ còn lại vì $J=\mathbb E[G_0]$ chiết khấu về bước $0$. Ba: ở mục tiêu bootstrap, DQN kép tách chọn khỏi đánh giá; ở bước chọn hành động, gradient chính sách thay phép cực đại bằng một chính sách khả vi, REINFORCE học nó. Bốn: giả thiết (G2), chính sách khả vi; xác suất của chính sách ε-tham lam là hàm bậc thang theo $\theta$, không khả vi tại điểm nhảy và có đạo hàm bằng không ở nơi khác, nên nó không là chính sách tham số hóa theo Định nghĩa 09.11. (≈ 190 âm tiết)
- **Lý do:** NT15 (2–4 câu ngắn, câu mở cố định). **Mục tiêu:** 2, 4, 5. **Liên kết:** ← vấn đề trung tâm; → bài tập về nhà.
- **Bước tiến:** Kiểm lại bằng các kết quả đã dùng.
- **Quyết định:** sửa (trang cũ `L09-K4`; v2 viết lại câu một, thêm câu vận dụng bốn, gợi ý của báo cáo mạch 5; v3 câu hai viết $\gamma^tG_t$ thay cho $G_0$ theo độ chính xác, câu một "không thỏa", câu ba thay bằng câu tự kiểm tra 1 của ghi chú §5 (phép cực đại ở hai chỗ), câu bộ nhớ phát lại đã có số ở `L09-4-08`; câu bốn hỏi giả thiết bị vi phạm).
- **Quyết định:** sửa — tiêu đề deck cuối, xem review-log G5.

#### `L09-5-05` Bài tập về nhà
- **Dữ liệu:** `data-buoc="bai-tap-ve-nha"`. Mã dàn ý E05.
- **Mặt trang:**
  - bảng:

    | Mục | Bài tập |
    |---|---|
    | 2. Chệch dương của phép cực đại và DQN kép | 09.12; bài củng cố của ghi chú 09.1–09.4 |
    | 3. Chính sách tham số hóa và định lý gradient chính sách | 09.13, 09.15; bài củng cố của ghi chú 09.5–09.8 |
    | 4. Học trực tiếp chính sách: REINFORCE | 09.14, 09.16; bài củng cố của ghi chú 09.9, 09.11; 09.10 (trên lớp) |

  - "Ghi chú bài giảng · Bài tập" (hai liên kết trình xem, `material-viewer.html?doc=materials/lec-09/lecture-note.md&deck=…` và `…/exercises.md&deck=…`).
- **Số đếm:** ≈ 55 (đo); trần 80.
- **Ghi chú diễn giả:** Mỗi bài đặt ở mạch cho kiến thức cuối cùng nó cần. Bài 09.12 dùng ước lượng kép; Bài 09.13 và 09.15 dùng chính sách softmax, hàm mục tiêu và hàm điểm; Bài 09.14 chứng minh định lý gradient chính sách bằng hệ Bellman của gradient rồi suy ra REINFORCE; Bài 09.16 dùng hàm điểm và REINFORCE. Bài 09.10 của ghi chú là bài tổng hợp đã giải trên trang. Lời giải có trong tập bài tập và ở cuối ghi chú. (≈ 115 âm tiết)
- **Lý do:** NT15 (bảng `Mục | Bài tập`, liên kết trình xem); số bài theo `exercises.md` (điều phối). **Mục tiêu:** cả năm. **Liên kết:** ← tự kiểm tra; → tài liệu.
- **Bước tiến:** Giao bài tập về nhà theo mạch.
- **Quyết định:** sửa (trang cũ `L09-K6`; v2 thêm Bài tập 09.10 với chú thích "(trên lớp)", N6).

#### `L09-5-06` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`. Mã dàn ý E06.
- **Mặt trang:**
  - `ul`:
    - "Sutton và Barto (2018). *Reinforcement Learning: An Introduction*, §6.7, §13.1–13.4, §16.5–16.6."
    - "van Hasselt (2010). Double Q-learning. *NIPS* 23. · van Hasselt, Guez và Silver (2016). Deep Reinforcement Learning with Double Q-learning. *AAAI*."
    - "Williams (1992). *Machine Learning* 8, 229–256. · Sutton và cộng sự (2000). Policy gradient methods for reinforcement learning with function approximation. *NIPS* 12."
    - "Hessel và cộng sự (2018). Rainbow. *AAAI*."
  - "REINFORCE còn phương sai lớn; đường cơ sở giảm nó mà giữ tính không chệch." (liên kết tới deck của bài sau)
- **Số đếm:** ≈ 75 (đo); trần 80.
- **Ghi chú diễn giả:** Chương 13 của Sutton và Barto là nguồn chính cho mạch 3 và 4; §6.7 cho độ chệch của phép cực đại và Q-learning kép; §16.5 tóm tắt DQN, §16.6 AlphaGo. Hai bài của van Hasselt cho Q-learning kép và DQN kép, bài của Hessel và cộng sự cho Rainbow. Bài của Williams là "Simple statistical gradient-following algorithms for connectionist reinforcement learning"; bài của Hessel là "Rainbow: Combining Improvements in Deep Reinforcement Learning". Xe đua là ví dụ của Klein và Abbeel, CS188. Bài sau trừ một đường cơ sở khỏi $G_t$, giữ tính không chệch và giảm phương sai. (≈ 110 âm tiết)
- **Lý do:** NT15 (trang cuối, dòng nối bài sau); chốt C4 (dòng nối nêu giới hạn phương sai và gọi tên "đường cơ sở", không ghi số hiệu bài sau trên mặt trang). **Mục tiêu:** khung. **Liên kết:** ← bài tập về nhà; → bài sau.
- **Bước tiến:** Nêu nguồn và giới hạn còn lại.
- **Quyết định:** sửa (trang cũ `L09-K7`; v2 nguồn ghi *NIPS* như ghi chú, §16.5–16.6, dòng nối theo C4).

## 4. Mật độ (đo bằng `dem_mat_do_l09.py`, 2026-12-31, bản v3)

Không tính bìa và năm trang tiêu đề mạch. Mọi hình dùng bản `-slide.svg`, nhãn ≤ 5 âm tiết (cả hai hình mới của v2, nay đã có tệp), nên cột "chữ" và cột "chữ + nhãn dài" bằng nhau.

- Mạch 1: `1-02` 31/40; `1-03` 64/80; `1-04` 46/80; `1-05` 33/40; `1-06` 33/40; `1-07` 31/40; `1-08` 33/40; `1-09` 33/40; `1-10` 31/40; `1-11` 33/40; `1-12` 77/80; `1-13` 30/40.
- Mạch 2: `2-01` 39/40; `2-02` 32/40; `2-03` 60/80; `2-04` 46/50; `2-05` 25/40; `2-06` 44/50; `2-07` 33/40; `2-08` 32/40; `2-09` 49/50; `2-10` 32/40; `2-11` 33/40; `2-12` 34/40; `2-13` 34/40; `2-14` 56/80; `2-15` 34/40; `2-16` 34/40; `2-17` 34/40; `2-18` 79/80; `2-19` 34/40; `2-20` 75/80.
- Mạch 3: `3-01` 33/40; `3-02` 34/40; `3-03` 68/80; `3-04` 38/40; `3-05` 34/40; `3-06` 32/40; `3-07` 37/40; `3-08` 50/50; `3-09` 32/40; `3-10` 38/40; `3-11` 33/40; `3-12` 31/40; `3-13` 75/80; `3-14` 28/40; `3-15` 71/80.
- Mạch 4: `4-01` 32/40; `4-02` 33/40; `4-03` 39/40; `4-04` 21/40; `4-05` 33/40; `4-06` 37/50; `4-07` 38/40; `4-08` 33/40; `4-09` 47/50; `4-10` 39/40; `4-11` 78/80; `4-12` 62/80; `4-13` 32/40.
- Mạch 5: `5-01` 76/80; `5-02` 75/80; `5-03` 79/80; `5-04` 74/80; `5-05` 55/80; `5-06` 75/80.

Số trang đếm 66; trung vị 34 (chốt C9: không quá 34); 35 trang ở mức ≤ 34, nên mọi chữ thêm vào một trang ≤ 34 phải bù bằng chữ cắt. Không trang nào vượt trần. Trang ở đúng trần hay cách trần một âm tiết: `3-08` (50/50); `2-18`, `5-03` (79/80); `2-01`, `4-03`, `4-10` (39/40); `2-09` (49/50). Người viết deck đo lại bằng `deck_lint.py` và cắt chữ, không thu nhỏ, nếu số đo của công cụ cao hơn (ô bảng có công thức, tên hàm trong backtick).

## 5. Hình theo trang

| Trang | Hình | Trạng thái |
|---|---|---|
| `L09-1-02` | `../lec-04/racing-mdp-deck.svg` (rộng 600 px) | dùng lại hình xe đua của Bài 04 (800×470, chữ nhỏ nhất 22 px, không nhãn dài); đường dẫn `img/lec-04/` |
| `L09-1-04` | hình neo nội tuyến (SVG trong trang, 978×212) | deck cuối; thay `anchor-max-deck-slide.svg` |
| `L09-1-05` | hình nội tuyến: sai số của hai ước lượng ở Nóng (960×214) | deck cuối, mới |
| `L09-1-06` | `cartpole-overestimate-slide.svg` (800 px) | có |
| `L09-1-09` | hình nội tuyến: $J$ bậc thang theo $\Delta$ (900×248) | deck cuối, mới |
| `L09-1-10` | hình nội tuyến: chuỗi huấn luyện AlphaGo (960×190) | deck cuối, mới |
| `L09-1-11` | `j-policies-line.svg` (760 px, fragment lời giải) | có |
| `L09-2-02` | `max-bias-mat-nong-slide.svg` (800 px) | có |
| `L09-2-05` | `double-estimator-mat-slide.svg` (760 px) | có |
| `L09-2-07` | `ddqn-example-slide.svg` (780 px) | có |
| `L09-2-15` | `double-q-cross-slide.svg` (760 px) | có (vẽ sau v2, không nhãn dài) |
| `L09-3-02` | hình nội tuyến: cơ chế softmax tại $(0;-\ln3)$ (470×270) | deck cuối, mới |
| `L09-3-03` | `softmax-vs-greedy-slide.svg` (760 px) | có (G5 sửa chấm đặc: hòa chọn chậm, $P(\mathrm{nh})=\varepsilon/2$) |
| `L09-3-04` | `j-softmax-curve-slide.svg` (760 px) | có |
| `L09-3-09` | `trajectory-factors-slide.svg` (800 px) | có; hàng hàm điểm xám #455A64 |
| `L09-3-11` | `past-reward-timeline-slide.svg` (800 px) | có |
| `L09-4-01` | `reinforce-loop-slide.svg` (720 px) | có (vẽ sau v2, không nhãn dài) |
| `L09-4-07` | hình nội tuyến: ba bước REINFORCE trên đường $J$ (900×575) | deck cuối; thay `reinforce-three-steps-slide.svg` |
| `L09-5-03` | hình neo nội tuyến (SVG trong trang, 1176×244), có giới hạn mở | deck cuối; thay `anchor-max-deck-slide.svg` |

- Quyết định: sửa — bảng theo deck cuối: bảy hình nội tuyến (SVG trong trang, `role="img"`, `aria-label`) ở `L09-1-04`, `1-05`, `1-09`, `1-10`, `3-02`, `4-07`, `5-03`, xem review-log G5.
- Mỗi mạch nội dung có ít nhất một hình (NT29): mạch 2 bốn hình, mạch 3 năm hình, mạch 4 hai hình. Mỗi thuật toán có sơ đồ (NT30, B16): DQN kép ở `ddqn-example-slide.svg`, Q-learning kép ở `double-q-cross-slide.svg`, REINFORCE ở `reinforce-loop-slide.svg`. Không hai trang liền nhau dùng cùng hình.
- Các tệp `img/lec-09/` không có trong bảng thuộc deck cũ hay bản trước khi vẽ lại (`anchor-max-deck.svg`, `cartpole-overestimate.svg`, `max-bias-mat-nong.svg`, `double-estimator-mat.svg`, `ddqn-example.svg`, `softmax-vs-greedy.svg`, `j-softmax-curve.svg`, `trajectory-factors.svg`, `past-reward-timeline.svg`, `reinforce-three-steps.svg`, `aliased-grid-*`, `central-problem`, `double-estimator`, `double-q-*`, `dqn-vs-ddqn`, `maximization-bias`, `one-step-card`, `policy-distributions`, `reinforce-trajectory`, `score-exercise-card`, `softmax-score`), không dùng; `short-corridor.svg` thuộc `exercises.md`.
- Hình rộng 900 với chữ 18 px cần khoảng 800 px để chữ trên trang đạt 16 px; hình rộng 1000 chữ 20 px cần 800–820 px (bài học Bài 03). Ở `L09-1-04`, hình neo đặt 560 px cạnh danh sách mạch: người viết deck kiểm chữ của hình ≥ 15 px; nếu thấp hơn, đặt hình dưới danh sách, rộng 700 px.

## 6. Số trang và thời lượng

| Mạch | Số trang | Trang tiêu đề | Phút |
|---|---:|---|---:|
| 1. Mở đầu | 13 | — | 14 |
| 2. Chệch dương của phép cực đại và DQN kép | 22 | `L09-2-00` | 37 |
| 3. Chính sách tham số hóa và định lý gradient chính sách | 16 | `L09-3-00` | 32 |
| 4. Học trực tiếp chính sách: REINFORCE | 14 | `L09-4-00` | 27 |
| 5. Tổng kết | 7 | `L09-5-00` | 10 |
| **Tổng** | **72** | | **120** |

- Deck cuối 72 trang (13/22/16/14/7), đúng trần 72 (NT-RL-14, chốt C11), 5 mạch. Quyết định: sửa — v3 có 71 trang; deck tách listing DQN kép thành `L09-2-10` và `L09-2-10b`, xem review-log G5. v3 không thêm, không bớt trang. Trang thêm duy nhất của v2 là phần cập nhật của chạy tay DQN kép (`L09-2-12`), tách từ `L09-2-11` của v1 theo B8; các trang `L09-2-12`–`L09-2-19` của v1 đổi mã thành `L09-2-13`–`L09-2-20`.
- Thời lượng: trang chạy tay và trang ví dụ 2–3 phút (`2-11`, `2-12`, `2-17`, `3-13`, `4-04`), trang câu hỏi 2 phút, bài tập tổng hợp 6 phút (`4-12`, `4-13`), các trang khác khoảng 1,5 phút. 30 phút còn lại của ba tiết dành cho bài tập và notebook.

## 7. Lệch so với dàn ý

1. **Năm mục tiêu thay cho bảy dòng của ghi chú** (NT-RL-13: 3–5 dòng, định tính, động từ đầu, ≤ 12 âm tiết). Mục tiêu 1–2 của ghi chú gộp thành dòng 1; mục tiêu 3 là dòng 2, cùng phần DQN kép của mục tiêu 7; mục tiêu 6 và phần REINFORCE của mục tiêu 7 gộp thành dòng 5. Bảng mục 1.3 giữ ánh xạ tới trang và bài tập.
2. **Không hình nhỏ trên trang tiêu đề mạch.** `anchor-max-l2`, `-l3`, `-l4` không dùng (NT-RL-18: trang tiêu đề không hình; như Bài 08).
3. **A11 "Khung chung" bỏ.** Đối tượng chung lên `L09-1-02`; chuỗi định nghĩa → kết quả → phương pháp ở hình neo `L09-1-04`; câu ra của A11 thành dòng dẫn của `L09-1-13`. **A10 tách hai trang ứng dụng** (`L09-1-07`, `L09-1-10`), và **A08 tách hai trang** (`L09-1-08`, `L09-1-09`), để mỗi bài toán có đủ `bai-toan` → `vi-du` → `ung-dung` trước tính chất đầu tiên (order_check).
4. **Tính chất có số theo $m$ hành động** ($\beta=1-2^{1-m}$) ở B04 chuyển sang ghi chú diễn giả `L09-2-04` (trần 50).
5. **B11 thành hàng "DQN" của `L09-2-12`**; ý "mục tiêu thấp hơn không chắc đúng hơn" của B11 sang `L09-2-18` với số $\tau'_0$: $\tfrac{11}4$, $\tfrac{79}{64}$, $\tfrac{76}{64}$.
6. **B14 và phần đánh giá của B16 gộp thành bảng `L09-2-18`** (phạm vi bảo đảm của hai thuật toán, giả thiết hội tụ của Q-learning kép trong ô bảng); chi tiết hội tụ (van Hasselt 2010, Định lý 1) và chi phí ở ghi chú diễn giả.
7. **B03 giữ thành trang "So sánh: …" (`L09-2-03`)** với phi ví dụ có số ($\beta=-1$) và ví dụ chệch xuống nhỏ ($\tfrac3{16}$), trần 80; ví dụ Nóng của B03 lên chung hình với Mát ở `L09-2-02`; công thức độ lớn của Bài tập 09.2 ở ghi chú diễn giả.
8. **Ước lượng kép trải trên hai trang** (`L09-2-05` định nghĩa và số, `L09-2-06` mệnh đề, chứng minh, trường hợp riêng $B=A$).
9. **Dòng "Trực quan." của định lý gradient chính sách ở `L09-3-13`**, không ở `L09-3-10`: trang định lý đã đủ trần với giả thiết, ba nhãn và dòng thay số; chú giải của `L09-3-10` nêu vai của từng số hạng ("lợi tức sau $A_t$"), và ghi chú diễn giả có một câu trực quan.
10. **C04 gộp**: tập lồng và trường hợp riêng lên `L09-3-02` (câu "trường hợp riêng"), chính sách tất định lên phi ví dụ `L09-3-08` và ghi chú diễn giả `L09-3-03`.
11. **D01 tách hai trang** (`L09-4-01` ý tưởng, công thức và sơ đồ vòng, `L09-4-02` một cập nhật trên lượt 2, cùng dòng "Trực quan."); **D03 và D04 gộp** thành `L09-4-04` (bảng hiện dần, rồi tổng và bước).
12. **Trang cài đặt không có đoạn mã** (NT-RL-14 bước 7 thắng chữ "mã gọn" của bản giao việc). `L09-2-13` nêu ý trên mặt trang, tên `dqn_loss` (tùy chọn `double`) ở ghi chú diễn giả; `L09-4-05` giữ trong ngoặc ba tên hàm mà ghi chú dùng (`sample_action`, `compute_returns`, `reinforce_loss`), vì mỗi tên gắn với đúng một điểm cài đặt. Tên notebook ở ghi chú diễn giả `L09-1-07`.
13. **Đánh số bài tập theo `exercises.md`** (điều phối 2026-12-31): 09.12 mạch 2, 09.13 và 09.15 mạch 3, 09.14 và 09.16 mạch 4. Dàn ý C16 ghi "09.14" cho bài hàm điểm softmax: nay 09.13; dàn ý B18 ghi "Q-learning kép kỳ vọng": tên theo `exercises.md` là "Sarsa kỳ vọng kép".
14. **Đánh giá Q-learning kép dùng chung trang với phạm vi DQN kép** (`L09-2-18`), không trang riêng (vòng rút gọn, NT-RL-14).
15. **Q-learning kép đứng sau DQN kép** như dàn ý; ý tưởng (`L09-2-15`) mở bằng giới hạn có số của Q-learning một bảng ($\tC y=\tfrac54$), gọi tên "Q-learning kép dạng bảng" (chốt C8).
16. **C13 và C14 đổi chỗ**: dạng phân bố chiếm dụng (`L09-3-12`) đứng trước phép kiểm ba cách (`L09-3-13`), vì hàng hai của phép kiểm dùng dạng đó; `L09-3-12` mang bảng $q_\pi$ và $\nu^\pi_\gamma$ tại $\theta=0$ cho phép kiểm.
17. **Monte Carlo gradient của Bài 07** (Thuật toán 07.10, theo ghi chú §4.1) thay cho "Monte Carlo (Bài 05)" của dàn ý D01; câu so sánh ở `L09-4-03`.
18. **Câu hỏi mạch 1 bỏ phương án "không so được"** (trần 40); ý đó ở ghi chú diễn giả `L09-1-11`.
19. **Chạy tay DQN kép hai trang** (`L09-2-11` mục tiêu, `L09-2-12` cập nhật), mỗi hàng ghi dòng của listing (B8); tổng 71 trang.
20. **Câu hỏi mạch 2 và mạch 4 đổi** (B11): `L09-2-19` là câu tự kiểm tra 2 của ghi chú §2 ($C=1$); `L09-4-10` hỏi chiều của một bước REINFORCE sau đỉnh của $J$, đáp án có số ở bài tổng hợp `L09-4-13`.
21. **Câu hỏi tự kiểm tra `L09-5-04` có bốn câu**; câu bốn vận dụng phi ví dụ ε-tham lam của `L09-3-03` vào REINFORCE.
22. **Bảng phương pháp `L09-5-02` thêm cột "Giới hạn"** sau bốn cột của NT15 (B14).
23. **`L09-2-14`**: hàng trung vị với lượt bắt đầu từ trạng thái do người chơi tạo và nguồn chuyển sang ghi chú diễn giả; câu Asterix và Wizard of Wor lên trang ứng dụng `L09-1-07`.
24. **v3: năm trang bỏ câu nối đầu trang để giữ trần hay trung vị.** `L09-1-05` (thông tin đồng bộ sang hàng "mục tiêu, chép sau bước 3" của bảng), `L09-2-06` (theo quyết định bắt buộc: dòng "vì" mới thay câu nối), `L09-3-10` (theo quyết định bắt buộc), `L09-5-01`, `L09-5-02` (trang bảng tổng kết; tiêu đề đủ nghĩa). `L09-2-11` mở bằng dòng "Nhắc lại:" thay câu nối; câu "bước đầu tiên DQN kép tách khỏi DQN" ở ghi chú diễn giả.
25. **v3: phi ví dụ của REINFORCE (lượt cũ) chuyển từ `L09-4-06` sang hàng ba của bảng `L09-4-08`**, có số của Tình huống 09.2 (tọa độ đầu $\approx1{,}75$ so với $-0{,}094$); tiêu đề `L09-4-08` đổi thành "Ước lượng chệch: bỏ $\gamma^t$ hay dùng lượt cũ".
26. **v3: listing Q-learning kép (`L09-2-16`) theo cấu trúc Thuật toán 06.22** như Thuật toán 09.10 của ghi chú: `Q-LEARNING-KÉP(γ, K, L)`, "lặp $K$ lần", cận bước $L$, dòng đổi 2.2 và 2.3; không còn chữ $M$ cho MDP.
27. **v3: listing DQN kép (`L09-2-10`)**: bốn dòng chú thích `▷` của siêu tham số chuyển sang cột phải dưới hàm con, cột trái còn 14 dòng (mục 1.10: ≤ 14 dòng mỗi cột).
28. **v3: câu tự kiểm tra `L09-5-04`**: câu ba thay bằng câu tự kiểm tra 1 của ghi chú §5 (phép cực đại ở hai chỗ); câu bộ nhớ phát lại bỏ vì `L09-4-08` đã có phi ví dụ có số.

29. **Deck cuối (G5): thứ tự và trang.** `L09-1-12` đứng ngay sau `L09-1-04`; `L09-2-09` đứng sau `L09-2-14`, tiêu đề "Tính đúng: phạm vi bảo đảm của DQN kép"; listing `L09-2-10` tách thêm `L09-2-10b`; 72 trang; bảy hình nội tuyến mới (mục 5); nhiều tiêu đề đổi (mục từng trang). Quyết định: sửa — xem review-log G5.

### 7.1 Bảng mã dàn ý → mã trang

| Dàn ý | Trang | Dàn ý | Trang | Dàn ý | Trang |
|---|---|---|---|---|---|
| A01 | `L09-1-01` | B07 | `L09-2-07` | C08 | `L09-3-07` |
| A02 | `L09-1-02` | B08 | `L09-2-08`, `L09-2-09` | C09 | `L09-3-08` |
| A03 | `L09-1-03` | B09 | `L09-2-10`, `L09-2-10b` | C10 | `L09-3-09` |
| A04 | `L09-1-04` | B10, B11 | `L09-2-11`, `L09-2-12` | C11 | `L09-3-10` |
| A06 | `L09-1-05` | B12 | `L09-2-13` | C12 | `L09-3-11` |
| A07 | `L09-1-06` | B13 | `L09-2-14` | C14 | `L09-3-12` |
| A10 | `L09-1-07`, `L09-1-10` | B15 | `L09-2-15`, `L09-2-16` | C13 | `L09-3-13` |
| A08 | `L09-1-08`, `L09-1-09` | B16 | `L09-2-17` | C15 | `L09-3-14` |
| A09 | `L09-1-11`, `L09-1-12` | B14, B16 | `L09-2-18` | C16 | `L09-3-15` |
| A05 | `L09-1-13` | B17 | `L09-2-19` | D00–D02 | `L09-4-00`–`L09-4-03` (D01 hai trang) |
| A11 | bỏ | B18 | `L09-2-20` | D03, D04 | `L09-4-04` |
| B00 | `L09-2-00` | C00 | `L09-3-00` | D05–D11 | `L09-4-05`–`L09-4-11` |
| B01 | `L09-2-01` | C01 | `L09-3-01` | D12 | `L09-4-12`, `L09-4-13` |
| B02, B03 | `L09-2-02` | C02, C04 | `L09-3-02` | E00–E06 | `L09-5-00`–`L09-5-06` |
| B03 | `L09-2-03` | C03, C04 | `L09-3-03` | | |
| B04 | `L09-2-04` | C05 | `L09-3-04` | | |
| B05 | `L09-2-05` | C06 | `L09-3-05` | | |
| B06 | `L09-2-06` | C07 | `L09-3-06` | | |

## 8. Điểm chưa chắc

1. **Trung vị đúng 34 và bảy trang sát trần** (mục 4): `deck_lint.py` có thể đếm cao hơn script vài âm tiết (ô bảng có công thức, tên hàm trong backtick). Người viết deck cắt chữ, không đổi chữ thành ký hiệu, không thu nhỏ.
2. **Hai hình của v2 đã có** (`double-q-cross-slide.svg` ở `L09-2-15`, `reinforce-loop-slide.svg` ở `L09-4-01`), nhãn ≤ 5 âm tiết, số đo của mục 4 đã tính chúng. Nhãn của `reinforce-loop-slide.svg` không có "lượt cũ bỏ đi" (gợi ý vòng 2 cho `L09-4-01`); ý đó ở phi ví dụ `L09-4-08`, hình giữ nguyên.
3. **Câu hỏi `L09-4-10`** báo trước chiều của kết quả câu (c) ở bài tổng hợp `L09-4-13`; bài tổng hợp vẫn đòi tính số. Nếu tác giả muốn bài tổng hợp không lộ chiều, câu hỏi đổi sang lượt 1 tại $\theta=(\tfrac34;-\tfrac34)$ (cần tính thêm số).
4. **Hàng 2.1 của `L09-2-11`**: v3 nêu trên mặt trang lý do $O=\mathrm M$ (dòng 2.3 đặt lại sau $\tau_3$) và vì sao hành động là chậm (tham lam theo $\mathbf q_\theta(1)=(\tfrac38;-\tfrac{129}{64})$, trùng lượt 2 đã ghi); lô $\{\tau_2,\tau'_0\}$ "cho sẵn" như Ví dụ 09.6. Phần ngẫu nhiên của CHỌN-ε-THAM-LAM và RÚT-LÔ ở ghi chú diễn giả.
5. **Màu chỉ số $B$**: mục 1.6 tô chỉ số của bản đánh giá bằng `\tC` cho khớp tím của `double-estimator-mat-slide.svg`; các công thức trong storyboard vẫn viết $\tD{\widehat Q^B}$, người viết deck áp quy ước khi dựng.
6. **Dùng lại hình xe đua của Bài 04** (`img/lec-04/racing-mdp-deck.svg`) ở `L09-1-02`: cần kiểm hình hiển thị đúng với đường dẫn tương đối từ deck 09 và nhãn ½ đọc được ở 600 px.
7. **Trạng thái kết thúc viết "Quá nhiệt (Q)"** trùng chữ $Q$ của hàm giá trị; mặt trang dùng $\mathrm Q$ đứng, chỉ ở `L09-1-02` và `L09-3-12`.
8. **`L09-1-10`**: số "hơn 80 %" lấy từ Sutton và Barto (2018, tr. 444–446), theo ghi chú (chốt C5).
9. **Dòng nối `L09-5-06`** chỉ nêu giới hạn phương sai và tên "đường cơ sở", liên kết tới deck của bài sau, không ghi số hiệu bài (chốt C4).
10. **Sáu đề xuất cấu trúc chờ tác giả** (mục "Thay đổi sau vòng 1", phần C), cùng các đề xuất vòng 2 bị bác vì cấu trúc hay trần (mục "Thay đổi sau vòng 2", phần C).
11. **Năm trang không có câu nối đầu trang** (mục 7, lệch 24): người dựng deck không thêm lại câu nối nếu trang chạm trần hay đẩy trung vị lên trên 34.
12. **`L09-4-10` sau v3**: câu hỏi không lặp "của $J$" sau "đỉnh" để giữ trần; tiêu đề trang nói rõ "sau đỉnh của $J$".

## 9. Khung khái niệm (NT-RL-19)

| Khái niệm | Tầng | Trang | Ví dụ | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Liên hệ thực tế |
|---|---|---|---|---|---|---|
| Độ chệch của phép cực đại | đầy đủ | `2-01`–`2-04` | Mát $\tfrac5{16}$; Nóng $0$ (khác ở khoảng cách hai giá trị) | ước lượng tất định $q_a-1$, $\beta=-1$ (vi phạm không chệch) | mục tiêu DQN chứa nó; Bài 06 gọi là thiên lệch cực đại | CartPole $108{,}5>100$ (`1-06`) |
| Ước lượng kép | gọn | `2-05`–`2-06` | Mát $\tfrac{53}{16}$ | $B=A$: phép cực đại, $\tfrac{61}{16}$ (vi phạm độc lập) | phép cực đại là trường hợp riêng không độc lập | Q-learning kép, DQN kép |
| Mục tiêu DQN kép | gọn | `2-07`–`2-09` | $\tau_0$ tại $t=5$: $\tfrac{19}8$; trường hợp riêng $\theta^-=\theta$ ở $t=4$ cho lại $\tfrac{79}{32}$ (mặt trang `2-09`) | đọc giá trị ở mạng trực tuyến tại $a^*$: $Q_\theta(O',a^*)=\max_{a'}Q_\theta(O',a')$, lại là ước lượng đơn của mạng trực tuyến (vi phạm "bản đánh giá khác bản chọn"; Nhận xét 09.8; mặt trang `2-13`, dòng 3). v3: bước $t=4$ là trường hợp riêng, không phải phi ví dụ, vì nó thỏa Định nghĩa 09.5 | mục tiêu DQN là trường hợp riêng $\theta^-=\theta$ | Atari, van Hasselt và cộng sự 2016 (`2-14`, chốt C7) |
| Chính sách tham số hóa | đầy đủ | `3-01`–`3-03` | softmax trên xe đua; Gaussian (khác ở tập hành động) | ε-tham lam theo $Q_\theta$ (vi phạm khả vi tại $\Delta=0$) | softmax với sở thích tuyến tính là trường hợp riêng | AlphaGo (`1-10`) |
| Hàm mục tiêu $J$ | gọn | `3-04` | $J(0)=\tfrac{24}{17}$, đỉnh $\approx2{,}29$ | nhãn hồi quy $y_i$ của DQN (đo một mẫu, không đo chính sách; mặt trang `3-04`) | $J=v_{\pi_\theta}(\mathrm M)$, nghiệm của hệ Bellman | — |
| Hàm điểm | đầy đủ | `3-06`–`3-08` | bảng bốn $\psi$ tại $\theta=0$; $(-\tfrac34;\tfrac34)$ tại $(0;-\ln3)$ | chính sách tất định ($\log0$); phân phối đều trên $[0,\theta]$ (miền hỗ trợ đổi, ghi chú diễn giả) | $\nabla\pi=\pi\psi$; kỳ vọng $0$ | AlphaGo (`1-10`): mạng chính sách cải thiện bằng gradient chính sách qua ván tự chơi (Sutton và Barto 2018, tr. 444–446) |
| Định lý gradient chính sách | kết quả | `3-10`–`3-13` | ba cách cho $\tfrac{414}{289}$ | bỏ $\gamma^t$: chệch (`4-08`) | lượt một bước là trường hợp riêng (`3-13`); dạng chiếm dụng là hệ quả | Sutton và cộng sự 2000 |
| REINFORCE | thuật toán chính | `4-01`–`4-09` | lượt 1, lượt 2 | lượt cũ của $\pi_0$ tại $\theta=(\tfrac34;-\tfrac34)$, kỳ vọng $\approx(1{,}75;-1{,}75)$ so với $\nabla J\approx(-0{,}094;0{,}094)$ (vi phạm "lượt do $\pi_\theta$ hiện tại sinh"; Tình huống 09.2; mặt trang `4-08`) | tương tự Monte Carlo gradient (Bài 07) | notebook CartPole, Lunar Lander, Flappy Bird, Breakout |

## Hình cần vẽ (v2)

Mười hình `-slide.svg` của bản v1 đã vẽ lại (nhãn ≤ 5 âm tiết, $\psi$ xám #455A64) cùng `j-policies-line.svg`; mục này chỉ còn hai hình mới, mỗi hình thay chữ trên một trang thuật toán (B16, NT30). Quy ước chung: khung 900 px, chữ ≥ 18 px (≥ 16 px trên trang); nhãn trên phần tử, ≤ 5 âm tiết, không chú thích dài; `role="img"`, `aria-label` bằng alt của storyboard; màu theo mục 1.6 và luôn kèm nhãn chữ; mũi tên và khung xám đậm #424954; phông như các hình `-slide` của bài.

1. **`double-q-cross-slide.svg`** (`L09-2-15`, rộng 760 px trên trang; thay câu "Hai bảng $Q_1$, $Q_2$; đồng xu chọn bảng cập nhật, bảng kia đánh giá." của v1). Khung 900×300.
   - Trái, giữa chiều cao: khối chữ nhật "mẫu $(S,A,R,S')$" (nhãn "mẫu chuyển", 2 âm tiết, dòng dưới là công thức), mũi tên sang một hình tròn "đồng xu" với nhãn "$\tfrac12$ mỗi nhánh" (3).
   - Từ hình tròn, hai nhánh: nhánh trên ghi "$Q_1$" (nhãn trên mũi tên), nhánh dưới ghi "$Q_2$".
   - Nhánh trên, ba khối nối liền từ trái sang phải: "$Q_1$ chọn $a^*$" (viền lục lam #00796B), "$Q_2$ đánh giá" (viền tím #7B5EA7, vai bản đánh giá như `double-estimator-mat-slide.svg`), "cập nhật $Q_1$" (nền #FFE9A8, phần đổi). Dưới khối cuối, chữ xám nhỏ "$Q_2$ giữ nguyên" (3).
   - Nhánh dưới đối xứng: "$Q_2$ chọn $a^*$", "$Q_1$ đánh giá", "cập nhật $Q_2$", dưới khối cuối "$Q_1$ giữ nguyên".
   - Không công thức cập nhật trong hình (listing `L09-2-16` mang nó). Kiểm: mọi nhãn ≤ 5 âm tiết; hai nhánh cùng kích thước; chữ trong khối ≥ 18 px.
2. **`reinforce-loop-slide.svg`** (`L09-4-01`, rộng 720 px trên trang; sơ đồ thuật toán REINFORCE, B16). Khung 900×300.
   - Bốn khối bo góc nối thành vòng theo chiều kim đồng hồ: (1) trên trái "sinh lượt theo $\pi_\theta$" (4); (2) trên phải "tính $\tA{G_t}$ từ cuối" (4; $G_t$ màu #B15A2B); (3) dưới phải "$\widehat g=\sum_t\tB{\gamma^t}\tA{G_t}\psi_t$" (công thức, $\gamma^t$ màu #1565C0, $G_t$ màu #B15A2B, $\psi_t$ xám #455A64), nhãn nhỏ dưới khối "cùng $\theta$" (2); (4) dưới trái "$\theta\leftarrow\theta+\alpha\widehat g$" (nền #FFE9A8, phần đổi $\theta$).
   - Mũi tên (1)→(2)→(3)→(4); mũi tên từ (4) quay về (1) ghi "lượt mới" (2).
   - Không nhãn nào khác trong hình. Kiểm: nhãn ≤ 5 âm tiết; công thức đọc được ở 720 px; vòng đọc được không cần màu.
   - Nếu hình chưa có khi dựng deck, `reinforce-three-steps-slide.svg` không thay được (nó là hình đánh giá của `L09-4-07`); người dựng deck dừng phần này và báo điều phối viên.

## Hình cần vẽ (v3)

Không cần hình mới. Hai hình của mục "Hình cần vẽ (v2)" đã có tệp, nhãn ≤ 5 âm tiết. Gợi ý vòng 2 về một họ hình trên trục $\Delta$ cho `L09-1-08`, `L09-1-09` được xét theo `xu-ly-sb-v2.md`: hai trang ở 33/40, dưới trung vị, không trang nào trong hai trang phải cắt chữ nhờ hình, nên không vẽ hình mới; hai hình có sẵn trên trục này (`softmax-vs-greedy-slide.svg`, `j-softmax-curve-slide.svg`) dùng softmax, khái niệm chưa có ở mạch 1, nên giữ ở `L09-3-03`, `L09-3-04`. Bản sơ đồ neo có khối Q-learning kép cho `L09-5-03` cũng không vẽ: nó không thay chữ nào trên trang, và mục 1.11 giữ Q-learning kép là vòng rút gọn trong mạch 2.

## Thay đổi sau vòng 1

### A. Các mục B (bắt buộc)

| Mục | Trang | Thay đổi |
|---|---|---|
| B1 | `1-04` | thêm danh sách đánh số năm mạch, mỗi mục liên kết `#/1`…`#/5`, cạnh hình neo |
| B2 | `2-09`, mục 9 | dòng cuối `2-09` là phi ví dụ có số: $\theta^-=\theta$ ở $t=4$ cho lại mục tiêu DQN $\tfrac{79}{32}$; khung khái niệm ghi phi ví dụ và liên hệ thực tế `2-14` |
| B3 | `3-10`, `5-01`, mục 1.4 | giả thiết thêm nhánh "lượt bị chặn hoặc MDP hữu hạn, $\gamma<1$" (ghi chú, Sutton và cộng sự 2000); ghi chú diễn giả `3-10` nói định lý áp dụng cho xe đua |
| B4 | `2-18` | ô Q-learning kép ghi giả thiết hội tụ của ghi chú (mọi cặp cập nhật vô hạn lần, bước học Robbins–Monro); đủ giả thiết ở ghi chú diễn giả |
| B5 | `1-09`, `1-06` | `1-09`: câu nối "Ba bước DQN cho ba giá trị $\theta$", thêm cột $\Delta$, câu kết theo dấu của $\Delta$; `1-06`: bỏ "Phép cực đại góp một phần của 8,5", thay bằng "Vậy 108,5 không là giá trị đúng của chính sách nào."; câu "một nguồn của phần vượt" của ghi chú ở ghi chú diễn giả |
| B6 | `1-11`, `3-14`, mục 1.9 | `1-11`: B gắn hiểu nhầm "gần như luôn chậm", lời giải bác ý "giá trị nằm giữa"; `3-14`: C là đổi chỗ hai xác suất, $(0;1)-(\tfrac14;\tfrac34)$, lời giải trên mặt trang nêu đúng điều đó |
| B7 | `1-11`, `3-12`, `3-13` | `1-11`: hệ Bellman gốc hai phương trình trước dạng rút gọn; `3-12`: bảng $q_\pi$, $\nu^\pi_\gamma$ tại $\theta=0$; `3-13`: quy tắc chuỗi có dấu, hai đạo hàm theo $p$, cột "Cần biết", hàng chiếm dụng tính từ bảng `3-12`; cách lấy đạo hàm hệ Bellman ở ghi chú diễn giả |
| B8 | `2-11`, `2-12` (mới) | bảng chạy tay có cột "Dòng"; thêm các dòng 2.1 (hành động), 2.2 và 2.4.1 (LƯU-MẪU, RÚT-LÔ), 2.4.4 (ĐỒNG-BỘ); tách hai trang, quy tắc cập nhật từng tọa độ ở dòng "Nhắc lại:" |
| B9 | `1-03`, mục 1.3 | năm mục tiêu định tính, động từ đầu, ≤ 12 âm tiết, 59 âm tiết |
| B10 | `1-11`, `2-19`, `3-14`, `4-10`, `4-12` | bỏ "Cho mỗi người một phút", "Cho năm phút…"; cách hỏi trên lớp chỉ ghi ở mục 1.9 |
| B11 | `2-19`, `4-10` | hai câu hỏi mới, đáp án không in ở trang trước (mục 1.9) |
| B12 | `2-01` | thêm "**Trực quan.** Cực đại ưu tiên nhiễu dương." |
| B13 | `2-08`, `2-17`, `4-06`, `4-07`, `4-09`, `4-13`; mục 1.8 | câu cụt viết lại thành câu đủ nghĩa; tên ở lần dùng đầu: "nhiễu" $\xi_a$ và "tập hành động" $\mathcal A$ (`2-01`), $\alpha$, $k_{\mathrm{opt}}$, $C$, $N$, $F$, $U$ (chú thích `▷` của `2-10`), $\psi_t$ (`3-09`), "lượt ngắn" (`4-07`); $\pi_0$ bỏ khỏi mặt trang |
| B14 | `5-02`, `3-00` | cột "Giới hạn" trong bảng phương pháp; khóa 2 của mạch 3 không còn đối tượng của ví dụ |
| B15 | mục 2, mọi trang | cột "Câu hỏi của mạch"; trường "Bước tiến:" ở mọi trang nội dung |
| B16 | `2-15`, `4-01`, "Hình cần vẽ" | sơ đồ Q-learning kép `double-q-cross-slide.svg` và sơ đồ vòng REINFORCE `reinforce-loop-slide.svg` (cần vẽ, đặc tả đủ) |

Không có mục B nào chưa làm.

### B. Gợi ý đã áp dụng (theo tiêu chí thấp trước)

- **Mạch dẫn dắt, toàn bài và mạch 5**: `5-00` năm khóa theo báo cáo mạch 5; `5-01` sửa giả thiết ba hàng; `5-03` hai câu trả lời nêu đủ điều kiện, nhãn "Câu hỏi:" (C3); `5-04` câu một viết lại, thêm câu vận dụng ε-tham lam; `5-05` thêm 09.10 "(trên lớp)" (N6); `5-06` *NIPS* như ghi chú, §16.5–16.6, dòng nối theo C4.
- **Hiểu trực quan, mạch 1**: `1-05` thêm so sánh $\tfrac{79}{32}<\tfrac{13}4$, $(1-0)$ trong dòng thay số, câu "một mẫu chỉ cho thấy…" ở mặt trang và ghi chú diễn giả; `1-06` câu nối của ghi chú, giải thích CartPole; `1-07` câu Asterix và Wizard of Wor; `1-08` công thức luôn nhanh, lý do $\pi_*$ ở ghi chú diễn giả, chữ "tất định"; `1-09` vì sao bước nhảy cản việc học (lợi tức kỳ vọng là hàm bậc thang); `1-10` mạng khởi tạo; `1-13` bỏ dòng lặp `1-04`.
- **Mạch 2**: `2-01` "Tại một trạng thái" ở ghi chú diễn giả, $\mathcal A$ có tên; `2-02` dữ kiện nhiễu ở ghi chú diễn giả; `2-03` công thức độ lớn sang ghi chú diễn giả; `2-06` "vì độc lập"; `2-07` ghép vai bản $A$/$B$ với hai mạng, ghi chú "hai mạng không độc lập", phần $\tfrac{15}{16}-\tfrac34$; `2-08` câu nối và dòng "Trực quan."; `2-10` chú thích `▷`, "dòng 2 là bản $A$, dòng 3 là bản $B$"; `2-11`/`2-12` cột "Dòng", $Q_{\theta^-}(1,\mathrm{ch})=\tfrac38$, "τ2 làm nhanh, τ'0 làm chậm"; `2-13` câu "đọc giá trị ở mạng trực tuyến lại thành cực đại"; `2-14` bỏ hàng 3 và câu nguồn khỏi mặt trang, thêm "bản thứ hai là mạng mục tiêu có sẵn, chép trễ"; `2-15` khác DQN kép ở bản học riêng; `2-17` tách cột một bảng; `2-18` giải thích bộ ba bất ổn trong ô, CartPole $109{,}5>100$ và bộ nhớ ở ghi chú diễn giả.
- **Mạch 3**: `3-01` đổi vai của $\theta$ ở ghi chú diễn giả; `3-02` giá trị $o$, câu $J>2$; `3-03` Gaussian dồn về tất định khi $\sigma\to0$ (ghi chú diễn giả); `3-04` gọi tên hệ Bellman, phi ví dụ lên mặt trang (T23); `3-05` "bước $\epsilon$" và lưu ý $\epsilon$ khác $\varepsilon$ (N13); `3-06` vì sao dùng log; `3-09` $\psi_t$ có định nghĩa, nhãn "**Bổ đề.**" (N4); `3-10` vai của từng số hạng trong chú giải; `3-11` định nghĩa $G_{<t}$, nối Mệnh đề 09.16; `3-13` cột "Cần biết", câu kết về dạng quỹ đạo, trường hợp riêng lượt một bước (N15); `3-15` giải thích hành lang ngắn.
- **Mạch 4**: `4-01` câu "không biết $p$…", chú giải vai số hạng; `4-02`, `4-04` cột đóng góp vào $\Delta$ (tổng $-6$ và $-1$, nhân $\tfrac14$), tên hàm con ở đầu cột, tọa độ thứ hai của $\widehat g$ (N14); `4-03` chú thích `▷`, "Đầu vào:/Đầu ra:" (N2), câu so với Monte Carlo gradient; `4-05` lý do của từng điểm, $-\nabla L=\widehat g$, câu $2^{-200}$ (N9); `4-06` phi ví dụ có "vì sao" (T17); `4-09` tiêu đề "Hội tụ: REINFORCE và chi phí mỗi lượt" (N12), "2,24 > 2, dưới 2,29" ở ghi chú diễn giả; `4-11` giải thích đơn vị Bernoulli–logistic, câu (c) đúng chữ `exercises.md` (N10); `4-13` câu (a) có dấu (T16e).
- **Chung**: câu "Ví dụ trong một mạch" ở đầu tệp (N1, NT-RL-14 thắng NT23); NT-RL-20 thắng `CELL6` cho trang bảng (N17, C6); các trang bài tập mở bằng "**Câu hỏi:**" (N10); bỏ con trỏ trang trong ghi chú diễn giả (N11); mọi hình đổi sang `-slide.svg` (C10); $\psi$ xám #455A64 (mục 1.6).

### C. Gợi ý bác bỏ hay chờ tác giả

| Gợi ý | Nguồn | Quyết định | Lý do |
|---|---|---|---|
| Tách hay gộp mạch (tách mạch 2 thành độ chệch và DQN kép; gộp mạch 3 và 4) | báo cáo toàn bài, mạch 3 | bác bỏ; ghi vào câu hỏi cho tác giả | C1: giữ năm mạch |
| Thêm Silver và cộng sự (2016), giải thích "điểm chuẩn hóa theo người chơi", số Atari ngoài ghi chú | báo cáo mạch 1, mạch 2 | bác bỏ | C5: chỉ dùng nguồn và số có trong ghi chú; câu giải thích điểm chuẩn hóa bỏ cả khỏi ghi chú diễn giả `2-14` |
| Gọi tên "Bài 10" trên mặt trang `5-06` | báo cáo mạch 5 | bác bỏ | C4 |
| Nhãn mới ngoài danh sách ("Câu hỏi trung tâm:" và nhãn khác) | báo cáo mạch 1 | bác bỏ | C2, C3 |
| Cột "Bảo đảm" trong `5-02` | báo cáo mạch 5 | bác bỏ | C9: trang ở 73/80; bảo đảm đã ở `5-01` |
| Dòng thay số $\beta$ hiển thị ở `2-02` | cổng NT, T3 | bác bỏ | NT30: hình `max-bias-mat-nong-slide.svg` đã mang "$\tfrac{61}{16}-\tfrac72=\tfrac5{16}$" |
| Câu hỏi khác cho `3-14` (vì sao vế phải khác không) | báo cáo mạch 3 | bác bỏ | B6 chỉ đòi sửa phương án; câu đó là câu tự kiểm tra của ghi chú, ý chính ở ghi chú diễn giả `3-08` |
| Hiển thị log của softmax ở `3-07`; đổi tiêu đề `3-03` | báo cáo mạch 3 | bác bỏ | C9: `3-07` ở 37/40; tiêu đề "So sánh: …" giữ trần 80 cho trang ví dụ và phi ví dụ |
| Dòng "Trực quan." của định lý trên mặt trang `3-10` | báo cáo toàn bài | bác bỏ | C9: trang ở 40/40; ý trực quan ở chú giải và ghi chú diễn giả, dòng "Trực quan." ở `3-13` (lệch 9) |
| Đưa `1-12` lên ngay sau `1-04` | báo cáo toàn bài | chờ tác giả | đổi thứ tự: đề xuất cấu trúc |
| Đưa `2-09` ra sau chạy tay `2-11`/`2-12` | báo cáo toàn bài | chờ tác giả | đổi thứ tự: đề xuất cấu trúc |
| Đổi thứ tự `4-06` → `4-08` → `4-07` | báo cáo mạch 4 | chờ tác giả | đổi thứ tự: đề xuất cấu trúc |
| Bỏ `3-12` | báo cáo mạch 3 | chờ tác giả | cắt trang: đề xuất cấu trúc; v2 dùng `3-12` cho bảng số của `3-13` |

**Câu hỏi cho tác giả.** (1) Giữ năm mạch như hiện tại (C1), hay tách mạch 2 thành "độ chệch của phép cực đại" và "DQN kép"? (2) Ba đề xuất đổi thứ tự và một đề xuất bỏ trang ở bảng trên. (3) Câu hỏi `L09-4-10` báo trước chiều của bài tổng hợp (mục 8, điểm 3): giữ hay đổi?

## Thay đổi sau vòng 2

Bản v3 theo `scratchpad/lec09/xu-ly-sb-v2.md` (lượt sửa cuối, không có vòng 3) và C1–C11 của `xu-ly-sb-v1.md`. Mọi số mới lấy từ ghi chú hay tính lại, phép tính ở ghi chú diễn giả. Đo lại sau sửa: 71 trang, 66 trang đếm, trung vị 34, không trang vượt trần (mục 4).

### A. Mục bắt buộc (`do-chinh-xac-v2.md`)

| Mục | Mức | Trang | Thay đổi |
|---|---|---|---|
| 5-04 câu 2 | nghiêm trọng | `5-04` | "nhân với $\tB{\gamma^t}\tA{G_t}$ thay cho $\tA{G_0}$"; lời giải ở ghi chú diễn giả thêm $G_0=G_{<t}+\gamma^tG_t$ và lý do còn $\gamma^t$ |
| 3-10, 5-01 hàng 4 | trung bình | `3-10`, `5-01` | `3-10`: "$\pi_\theta$ softmax tuyến tính, đặc trưng bị chặn", bỏ câu nối "Gradient thành kỳ vọng trên lượt." và dòng "Lượt 1:" (nhãn chuyển vào mô tả công thức); `5-01`: "softmax tuyến tính hay Gaussian $\sigma$ cố định", bỏ câu nối "Mỗi kết quả cần đủ giả thiết." (76/80) |
| 2-06 dòng "vì" | trung bình | `2-06` | "vì độc lập: $\mathbb E[\widehat Q^B_a\mid\widehat Q^A]=q_a$, và $a^*$ là hàm của $\widehat Q^A$" (dạng ngắn tương đương của quyết định); bỏ câu nối "Kết quả ở Mát đúng tổng quát." (44/50); ghi chú diễn giả viết lại đẳng thức giữa theo hai giả thiết |
| 5-03, 5-00, 2-00 | trung bình | `5-03` hiện dần 1, khóa 1 `5-00`, khóa 2 `2-00` | "không chệch lên khi hai bản độc lập và bản đánh giá không chệch" |
| 2-11, 2-12 | trung bình | `2-11`, `2-12` | `2-11` "Nhắc lại:" thêm $N=4,\ \lvert B\rvert=2,\ \alpha=\tfrac14,\ C=2$; chữ "lô của ví dụ cho sẵn" đặt ở ô RÚT-LÔ ("(lô cho sẵn)") để giữ trung vị; hàng 2.1 "$O=\mathrm M$ (dòng 2.3 đặt lại sau $\tau_3$); $\mathbf q_\theta(1)$: tham lam chọn chậm, như lượt 2"; `2-12` "$\tfrac\alpha{\lvert B\rvert}\delta=\tfrac18\delta$" |
| 2-16 listing | trung bình | `2-16` | `Q-LEARNING-KÉP(γ, K, L)` theo cấu trúc Thuật toán 06.22: khởi tạo hai bảng, "lặp $K$ lần", dòng 2.1 bắt đầu lượt, dòng 2.2 CHỌN-ε-THAM-LAM theo $Q_1+Q_2$ [đổi], dòng 2.3 đồng xu và CẬP-NHẬT-KÉP [đổi], dòng 2.4 kiểm dừng với cận $L$; $K$, $L$ ở "Đầu vào:"; bỏ chữ $M$ |
| 2-09, mục 9, B2 | nhẹ | `2-09` (Quyết định), mục 1.5, mục 9 | bước $t=4$ gọi là trường hợp riêng $\theta^-=\theta$; mục 9 dùng phi ví dụ thật: đọc giá trị ở mạng trực tuyến tại $a^*$ cho lại ước lượng đơn (Nhận xét 09.8, `2-13` dòng 3). Hàng B2 của "Thay đổi sau vòng 1" giữ nguyên làm lịch sử; chữ "phi ví dụ" ở đó đã được sửa ở đây |
| 2-18 | nhẹ | `2-18` | ô "Có bảo đảm" của DQN kép: "mục tiêu không lớn hơn mục tiêu DQN (mọi mẫu)"; ô Q-learning kép: "hai bảng cập nhật vô hạn lần ở mọi cặp" |
| 3-13 hàng 2 | nhẹ | `3-13` | "Mát $2\cdot\tfrac{14}{17}\cdot\tfrac{10}{17}\cdot\tfrac14$ + Nóng $2\cdot\tfrac2{17}\cdot\tfrac{172}{17}\cdot\tfrac12$"; ghi chú diễn giả: $\tfrac{\nu^\pi_\gamma}{1-\gamma}=2\nu^\pi_\gamma$, $\tfrac{280}{1156}=\tfrac{70}{289}$, $\tfrac{344}{289}$ |
| 3-12 | nhẹ | `3-12` (ghi chú diễn giả) | "trạng thái kết thúc hấp thụ, $q_\pi=0$" ở ghi chú diễn giả (quyết định cho phép); hàng Quá nhiệt của bảng đã ghi $q_\pi=0$ |
| 1-05 | nhẹ | `1-05` | dòng kết "Ở đây, cực đại chọn đúng ô có sai số dương lớn nhất." |
| 1-09 | nhẹ | `1-09` | ghi chú diễn giả "nhảy từ $0$ (hòa thì chọn chậm) lên $1$"; ô bảng bước 2 "đồng hạng, chọn chậm" |
| 2-15 | nhẹ | `2-15` | dòng $\tau_0$: $0+\tfrac14\bigl(\tA2+\tB{\tfrac12}\max(0;0)-0\bigr)=\tfrac12$ |
| 2-17 | nhẹ | `2-17` (ghi chú diễn giả) | "bảng chọn khác bảng đánh giá, nên giá trị $\tfrac12$ vừa ghi của nhanh không được chọn" |
| 4-01 | nhẹ | `4-01` | chú giải (1) "lợi tức từ $t$, chiết khấu về bước $0$" |
| 4-10 và mục 1.9 | nhẹ | `4-10`, mục 1.9 | ba phương án như mặt trang (tăng, vì không chệch · giảm · không đổi); mục 1.9 bỏ phương án "tăng, vì $\alpha$ đủ nhỏ" |
| 3-01 | nhẹ | `3-01` | dòng "Khi $\mathcal A=\mathbb R$, tổng thành tích phân." |

Không có mục bắt buộc nào chưa làm.

### B. Gợi ý vòng 2 đã áp dụng

- **Mạch 1**: `1-02` "chính sách đều, $\pi(a\mid s)=\tfrac12$", gộp công thức nội dòng còn bốn; `1-05` hàng bảng "mục tiêu, chép sau bước 3" nêu $\theta^-$ là bản chép ở lần đồng bộ trước, khoảng cách $\tfrac{13}4-\tfrac{79}{32}=\tfrac{25}{32}=\tfrac12(\tfrac52-\tfrac{15}{16})$ ở ghi chú diễn giả; `1-09` "hòa chọn chậm"; `1-10` câu "Mạng chính sách của AlphaGo cho xác suất mỗi nước đi." giải thích tên; `1-11` hệ Bellman và dạng rút gọn chung một khối (hai công thức hiển thị, TB12), lời giải bác cả A và B ("vượt cả hai chính sách tham lam, kể cả luôn chậm"; $\tfrac{308}{135}-2=\tfrac{38}{135}$ ở ghi chú diễn giả); `1-12` "$\pi_\theta$ hiện tại", "$J(\theta)=\mathbb E_{\pi_\theta}[G_0]$"; mục 1.3 "trang đo 64, trần 80"; mục 1.5 nhãn "5a".
- **Mạch 2**: `2-01` "(không chệch)", $a\in\mathcal A$ gộp; quan sát kế $O'$ ở ghi chú diễn giả; `2-10` chú thích `▷` sang cột phải, cột trái 14 dòng; `2-11` cột "Dòng" ghi "2.4.2: 2" thay "con 2"; `2-12` $\tfrac{19}8-(-\tfrac{129}{64})$; `2-13` "tính xuôi (forward pass)", `gather` thay bằng câu, tên `gather` ở ghi chú diễn giả; `2-14` câu "Hai thuật toán dùng cùng siêu tham số…" thay nhãn "Điều kiện:", "bản sao trễ" theo ghi chú; `2-15` dòng "Một bảng vừa chọn vừa báo $\tfrac12$ vừa ghi từ $\tau_0$.", "bản sao trễ"; `2-16` chú thích "▷ dùng cả hai bảng", "$Q_u$: bảng cập nhật và chọn"; `2-18` "MDP hữu hạn, ergodic", điều kiện bước học viết ra ($\sum_t\alpha_t=\infty$, $\sum_t\alpha_t^2<\infty$), dòng cuối nói thẳng DQN kép xa giá trị đúng hơn ở $\tau'_0$; `2-19` lời giải bác B; mục 2 phút 37 và 27 khớp mục 6.
- **Mạch 3**: `3-01` bỏ nhãn "Điều khiển:", "Học:" ($A_t\sim\pi_\theta$ vào công thức hiển thị), "tham số $\theta$", câu nối đầy đủ ở ghi chú diễn giả; `3-02` hai đặc trưng viết ra thay $e_a$, "softmax với sở thích tuyến tính là trường hợp riêng"; `3-03` tiêu đề có softmax, Gaussian "mật độ dương, tích phân bằng 1"; `3-06` câu "gradient của trung bình theo $\pi_\theta$ là trung bình theo $\pi_\theta$", bỏ dòng 4 (sang ghi chú diễn giả); `3-07` `log_softmax` ở ghi chú diễn giả; `3-08` "$\mathcal A$ hữu hạn"; `3-13` câu nối "Hai cách chính xác cho cùng gradient; sai phân hữu hạn lệch $0{,}030$." thay câu sai "Ba cách cho cùng gradient"; `3-15`(b) nêu tên kết quả.
- **Mạch 4**: `4-00` năm khóa; `4-01` câu nối ngắn hơn, ghi chú diễn giả nói vì sao chiết khấu về bước $0$; `4-02` dòng "Nhắc lại:" hiển thị $\Delta$, $p_{\mathrm M}$, $p_{\mathrm N}$, đầu cột "chưa nhân $\alpha$"; `4-03` HÀM-ĐIỂM dạng chung $\nabla_\theta\log\pi_\theta$, softmax tuyến tính là chú thích, thêm `▷`; `4-04` dòng 2.4 cho $\theta=(\tfrac18;-\tfrac18)$; `4-06` câu nối "lượt 1 cho …, lượt 2 cho …", "$\pi_\theta$ hiện tại", phi ví dụ sang `4-08`; `4-07` so độ lệch chuẩn $2{,}355$ với $\lvert\partial J/\partial\theta_k\rvert=1{,}43$; `4-08` hàng phi ví dụ lượt cũ (Tình huống 09.2), lý do "lần ghé muộn nặng như lần ghé sớm" ở ghi chú diễn giả; `4-09` "$\alpha=\tfrac1{32}$ cố định", "dưới đỉnh $2{,}29$", điểm dừng $\Delta\approx-1{,}27$ ở ghi chú diễn giả; `4-10` lời giải bác A; `4-12`, `4-13` tiêu đề "Bài tập: …".
- **Mạch 5**: `5-00` khóa 3 "mạng mục tiêu là bản sao trễ, nên DQN kép chỉ giảm chệch lên"; `5-01`, `5-02` bỏ câu nối; `5-02` cột "Giới hạn" "bản sao trễ chỉ giảm chệch lên" và "có thể chệch xuống", "hết $K$ lượt"; `5-03` hiện dần 2 "$\pi_\theta$ hiện tại"; `5-04` câu một "không thỏa", câu ba "Phép cực đại ở hai chỗ nào…", câu bốn hỏi giả thiết bị vi phạm; `5-05` "bài củng cố của ghi chú"; `5-06` "REINFORCE còn phương sai lớn; …"; ghi chú diễn giả `4-00`, `5-00` bỏ số hiệu bài sau (C4).
- **Chung**: "bản chép trễ" thành "bản sao trễ" (chữ của ghi chú) ở mọi chỗ; mục 1.8 cập nhật tên ($K$, $L$, $N$, $C$, $\theta^-$, bộ ba bất ổn, đặc trưng); mục 1.10 ghi `2-18`; trung vị ở đầu tệp sửa thành ≤ 34 (C9).

### C. Gợi ý vòng 2 bác bỏ

| Gợi ý | Nguồn | Quyết định | Lý do |
|---|---|---|---|
| Nguồn trên mặt trang `1-07`, `1-10`, dưới bảng `2-14` | báo cáo toàn bài, mạch 2 | bác bỏ | `CLAUDE.md` học phần: nguồn ở ghi chú diễn giả hay trang tài liệu, không ở chân từng trang; ba trang đã ghi nguồn ở ghi chú diễn giả |
| Câu nối `1-05`, `1-08` phát biểu bài toán 1, 2 | báo cáo toàn bài | áp dụng một phần | `1-08` giữ "Cực đại còn ở bước chọn hành động." (đã nêu chỗ thứ hai của phép cực đại); `1-05` bỏ câu nối, tiêu đề nêu hiện tượng, vì trang ở trần sau dòng kết bắt buộc |
| `2-01` câu nối "tại $O'$" | báo cáo mạch 2 | bác bỏ (sang ghi chú diễn giả) | trang 39/40 và đã có bốn công thức nội dòng (TB11) |
| `2-07` dòng kết "DQN kép bỏ phần $\tfrac3{32}$…" | báo cáo mạch 2 | bác bỏ | C9: trang 33/40, thêm 13 âm tiết vượt trần; bảng ba hàng đã cho hai mục tiêu và mục tiêu đúng, ý ở ghi chú diễn giả |
| `2-09` "ngay sau một lần đồng bộ" thay "ở $t=4$" | báo cáo toàn bài | bác bỏ | trang 49/50; ý ở ghi chú diễn giả, dòng trên mặt trang đã gọi đúng "trường hợp riêng" |
| Chuyển hàng DQN kép của `2-18` lên `2-14` | báo cáo toàn bài | bác bỏ | bảng `2-18` so hai thuật toán trên cùng tiêu chí (bảng so sánh 2–4 phương pháp); `2-14` là số đo Atari |
| `2-12` hiện dần "DQN kép cho tọa độ thấp hơn" | báo cáo mạch 2 | bác bỏ | trung vị: trang 34; hàng DQN của bảng đã cho hai bộ tham số |
| `2-18` dòng CartPole $109{,}5$ | báo cáo mạch 2 | bác bỏ | trang 79/80; số ở ghi chú diễn giả |
| Khối Q-learning kép trong hình neo; bản hình neo mới cho `5-03` | báo cáo toàn bài, mạch 5 | bác bỏ | không thay chữ trên trang nào ("Hình cần vẽ (v3)"); mục 1.11 |
| Họ hình trên trục $\Delta$ cho `1-08`, `1-09` | báo cáo mạch 1 | bác bỏ | hai trang dưới trung vị, không cần cắt chữ; hai hình có sẵn dùng softmax, chưa có ở mạch 1 ("Hình cần vẽ (v3)") |
| `1-08` giải thích "tất định" trên mặt trang | báo cáo mạch 1 | bác bỏ | mặt trang không dùng chữ "tất định"; ghi chú diễn giả giải thích |
| `1-09` câu "$J$ tham lam là hàm bậc thang" trên mặt trang | báo cáo mạch 1 | bác bỏ (đã ở ghi chú diễn giả) | trung vị: trang 33; dòng kết "nhảy giữa 0 và 1 theo dấu của $\Delta$" mang ý đó |
| `3-04` câu "là nghiệm của hệ Bellman" | báo cáo mạch 3 | bác bỏ | trang 38/40; dòng "Xe đua, hệ Bellman, $J=v(\mathrm M)$" giữ ý |
| `3-13` thay hàng sai phân hữu hạn bằng hàng "dạng quỹ đạo" | báo cáo mạch 3 | bác bỏ | dạng quỹ đạo là một kỳ vọng trên mọi lượt, không có số tính tay trong ghi chú (C5); hàng sai phân nối với `3-05`; câu nối sai đã sửa |
| `3-03` liên hệ AlphaGo; `3-12` giải thích $\tfrac1{1-\gamma}$ trên mặt trang | báo cáo mạch 3 | bác bỏ (ghi chú diễn giả) | trần và trung vị; `3-12` ghi chú diễn giả đã giải thích thừa số |
| `3-10` chú giải (3) "hướng tăng xác suất của $A_t$" | báo cáo mạch 3 | bác bỏ | trang 38/40 sau giả thiết bắt buộc; chú giải (2) của `4-01` mang đúng câu đó |
| `4-02` dòng "Trực quan." đầy đủ hơn | báo cáo mạch 4 | bác bỏ | trang 33 sau dòng "Nhắc lại:"; dòng hiện tại đã nêu chiều và bước mạnh nhất |
| `4-05` lý do trên mặt trang | báo cáo mạch 4 | bác bỏ (ghi chú diễn giả) | trang 33, thêm lý do vượt trung vị; ghi chú diễn giả có lý do của từng dòng |
| `4-01` nhãn hình "lượt cũ bỏ đi" | báo cáo mạch 4 | bác bỏ | hình đã vẽ, nhãn khớp alt; ý ở phi ví dụ `4-08` |
| `5-01` thêm (G2) "khả vi, miền hỗ trợ không đổi" | báo cáo mạch 5 | bác bỏ | hai lớp của (G4) đã khả vi và có miền hỗ trợ không đổi; ghi chú diễn giả nói điều này; trang 76/80 |
| `5-02` cột "Bảo đảm" thay "Điều kiện dừng" | báo cáo mạch 5 | bác bỏ | khuôn bảng tổng kết của `CLAUDE.md` học phần giữ "Điều kiện dừng"; bảo đảm ở `5-01`; giới hạn đã thêm vào cột "Giới hạn" |
| Tách, gộp mạch; đổi thứ tự lớn | báo cáo toàn bài | bác bỏ; câu hỏi cho tác giả giữ ở "Thay đổi sau vòng 1" | C1, `xu-ly-sb-v2.md` |

**Trang đổi trong v3** (cho lượt kiểm độ chính xác): `1-02`, `1-05`, `1-09`, `1-10`, `1-11`, `1-12`; `2-00`, `2-01`, `2-06`, `2-09` (chỉ Quyết định), `2-10`, `2-11`, `2-12`, `2-13`, `2-14`, `2-15`, `2-16`, `2-17` (ghi chú diễn giả), `2-18`, `2-19`; `3-01`, `3-02`, `3-03`, `3-06`, `3-07` (ghi chú diễn giả), `3-08`, `3-10`, `3-12`, `3-13`, `3-15`; `4-00`, `4-01`, `4-02`, `4-03`, `4-04`, `4-06`, `4-07`, `4-08`, `4-09`, `4-10`, `4-12`, `4-13` (tiêu đề); `5-00`, `5-01`, `5-02`, `5-03`, `5-04`, `5-05`, `5-06`; mục 1.3, 1.5, 1.8, 1.9, 1.10, 2, 4, 5, 6, 7, 8, 9.
