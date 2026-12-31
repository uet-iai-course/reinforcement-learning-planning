# Dàn ý Bài 08: Mạng Q sâu (dựng lại theo NT-RL-14, GC-RL-20, GC-RL-23, NT-RL-18–20)

Bản kế hoạch G1 của lượt dựng lại 2026-12-31 (`planning/quy-trinh-dung-bai.md` mục 3, dòng G1). Bản này thay dàn ý cũ (deck 61 trang theo quy tắc cũ; ghi chú 28 052 từ `prose`; ví dụ một tham số $Q_\theta\equiv\theta$ với $\gamma=0{,}9$, mảnh hai trạng thái với $\alpha=0{,}1$, $\gamma=0{,}9$); bản cũ còn trong lịch sử git. `storyboard.md`, `note-for-author.md` và `review-log.md` hiện có là của bản cũ; các quyết định trong `note-for-author.md` mục "Các quyết định phải giữ" được giữ khi không trái bản này (mục 8, KN 12).

**Căn cứ.**
- Quy định: `NGUYEN-TAC-HOC-PHAN.md` (GC-RL-1–23, BT-RL-1, BT-RL-6, NT-RL-8, NT-RL-13–20, TB1–TB33, VP-RL-3, VP-RL-4, VP-RL-11) và `tools/courses/rl-plan/luat-co-dinh.md`. Yêu cầu chung của tác giả 2026-12-26/27 (`scratchpad/brief-chung.md`): bìa không có luận điểm; dòng từ khóa mạch là kiến thức thu được; khái niệm mới theo khung GC-RL-23/NT-RL-19; trường hợp riêng gọi đúng tên "trường hợp riêng"; câu đủ nghĩa (NT-RL-20); không mã nội bộ, không nhãn huy hiệu; trần mật độ: trang có hình 40, trang so sánh hoặc tổng hợp 80, trung vị ≤ 35.
- Trình tự: `lectures/nhat-ky/trinh-tu-rl-plan-2026-12-23.md` mục 4, hàng 08 (bài toán: điều khiển từ quan sát lớn với $\hat q(s,a,\theta)$ là mạng nơ-ron; cách làm thô: Q-learning trực tuyến với mạng; tính chất → thuật toán chính: tương quan mẫu và mục tiêu di động → DQN với bộ nhớ phát lại và mạng mục tiêu; cải tiến: hàm mất mát và bộ tối ưu, tiền xử lý; giới hạn: ổn định, chệch dương của phép cực đại mở Bài 09). Hàng này ghi "chờ tác giả"; theo `NGUYEN-TAC-HOC-PHAN.md` mục 7 ("Bố cục mạch từng bài"), điều phối viên tự chốt; các điểm cần chốt ghi "KN:" ở mục 8.
- Nguồn: deck nguồn `RL-hk2-2025-2026/lecture8-dqn.pdf` (36 trang); Sutton và Barto (2018), `/data/tqlong/qa/sources/sutton-barto-rl2020/original.pdf`, trang in = trang PDF − 22: §9.6 (tr. in 222–223, RMSprop và Adam chỉ được nêu tên ở ghi chú lịch sử tr. 238), §9.7 (tr. 223–228, mạng nhiều tầng, lan truyền ngược), §11.3 (tr. 264–265, bộ ba bất ổn), §16.5 (tr. 436–441, DQN trên Atari: tiền xử lý 84×84×4, bộ nhớ phát lại, mạng mục tiêu, cắt sai số, RMSProp); Mnih và cộng sự (2013), `scratchpad/lec01/nguon-dl/1312.5602.pdf`; Mnih và cộng sự (2015, Nature), `scratchpad/lec01/nguon-dl/dqn-nature2.pdf` (Methods; Algorithm 1; Extended Data Table 1–4); Goodfellow, Bengio và Courville (2016): chưa có tệp trong `/data/tqlong/qa/sources/` (vai b kiểm lại), chỉ dẫn theo chương 6, 8 cho mạng, hàm mất mát và bộ tối ưu ở mức định nghĩa.
- Báo cáo phân tích nguồn G1b `scratchpad/lec08/phan-tich-nguon.md` (xong 2026-12-31, kèm `vi_du_chung.py`, `kiem_so_nguon.py`): bản đồ deck nguồn, số trang Mnih và cộng sự (2013, 2015), Extended Data Table 1–4, lỗi của deck nguồn và ghi chú cũ, bài tập ứng viên; số và trang dẫn trong bản này lấy từ đó. Ví dụ chung của vai b (xe đua, $\hat q$ tuyến tính trên đặc trưng cặp, nối Ví dụ 07.17) trùng lựa chọn ở mục 3; số của vai b và của `g1a/*.py` khớp nhau ở mọi điểm chung.
- Ghi chú và outline mới của Bài 06 (ghi chú 9551930) và Bài 07 (ghi chú dd21883, deck 75181de). Số hiệu dẫn dưới đây đã kiểm bằng `grep '^::: '` trên hai ghi chú đó (mục 6.3).

**Ranh giới với Bài 01–07 (đã chốt, không bàn lại).** Bài 08 chỉ "Nhắc lại:", không định nghĩa lại:
- xe đua, $\gamma=\tfrac12$, $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$, $\pi_*=\pi_1$ (nhanh ở Mát, chậm ở Nóng) (Ví dụ 03.1, Bài 03–04); hai lượt của Bài 05–07 (Ví dụ 02.2, 05.1);
- ε-tham lam (Định nghĩa 06.5); chính sách hành vi $b$, chính sách đích, học theo và khác chính sách (Định nghĩa 06.20); mục tiêu Q-learning (Định nghĩa 06.21); Q-LEARNING (Thuật toán 06.22); Nhận xét 06.23 (Q-learning một bước và dữ liệu hành vi); Định lý 06.24; Nhận xét 06.26 (khung mục tiêu, thiên lệch cực đại); tỉ số lấy mẫu quan trọng (Định nghĩa 06.27);
- hàm giá trị tuyến tính, vector đặc trưng (Định nghĩa 07.3); mức lan (Mệnh đề 07.5); cập nhật bán gradient (Định nghĩa 07.14); đặc trưng cặp $x(s)\otimes e_a$ và lớp chính sách tham lam đạt được (Định nghĩa 07.21, Ví dụ 07.13); Hệ quả 07.22; Q-learning bán gradient (Định nghĩa 07.26, Thuật toán 07.27, hàm con `MỤC-TIÊU-CỰC-ĐẠI`, `CẬP-NHẬT-GRADIENT`); chạy tay Q-learning bán gradient trên hai lượt (Ví dụ 07.17: $(\tfrac58;-5)$ sau lượt 1, $(\tfrac{51}{64};-5)$ sau lượt 2); điểm dừng (Ví dụ 07.18); mảnh hai trạng thái (Mệnh đề 07.28, Ví dụ 07.19: $\alpha=\tfrac14$, $\gamma=\tfrac34$, hệ số $\tfrac98$); bộ ba bất ổn (Định nghĩa 07.29, Ví dụ 07.20, Nhận xét 07.30); Định lý 07.19 (TD(0) tuyến tính theo chính sách).

Bài 08 mở từ đúng giới hạn Bài 07 để lại: (i) đặc trưng do người thiết kế chọn quyết định cả sai số tốt nhất lẫn lớp chính sách tham lam (trên xe đua, $x(s)\otimes e_a$ không biểu diễn được $\pi_*$, Ví dụ 07.13); với quan sát là ảnh hay nhiều biến liên tục, không có sẵn bộ đặc trưng tốt; (ii) Q-learning bán gradient có đủ ba yếu tố của bộ ba bất ổn, và với hàm phi tuyến không có định lý nào thay Định lý 07.19.

**Ranh giới với Bài 09 trở đi.** Chệch dương của phép cực đại (maximization bias) và DQN kép (Double DQN) thuộc Bài 09; Bài 08 chỉ nêu giới hạn này một câu ở trang "Tổng kết" và "Tài liệu tham khảo" (mục 8, KN 9). Gradient chính sách thuộc Bài 09–10. Không có phát lại ưu tiên, DQN đấu tay đôi (dueling), mục tiêu nhiều bước, cập nhật mềm mạng mục tiêu, Rainbow (ngoài nguồn của bài; chỉ một câu ở "Hướng dẫn đọc thêm" nếu vai b tìm được nguồn có tệp).

Mọi con số dưới đây tính bằng phân số đúng trong `scratchpad/lec08/g1a/` (`xe_dua8.py`, `dqn8.py`, `them8.py`; `/data/tqlong/lectures/.venv/bin/python`). Vai số liệu (G1c) dựng lại toàn bộ ở thư mục riêng, vai độ chính xác tính lại độc lập (mục 8, KN 15).

## 1. Câu hỏi trung tâm, câu chuyện, mục tiêu

### 1.0 Tiêu đề bài (VP-RL-11)

**Bài 08 — Mạng Q sâu (DQN)**; tiêu đề đầy đủ ở bìa: "Mạng Q sâu: bộ nhớ phát lại và mạng mục tiêu". Lần đầu trên mặt trang và trong ghi chú: "mạng Q sâu (Deep Q-Network, DQN)"; "DQN" thuộc danh sách giữ của VP-RL-11. Tên tệp deck `lecture-08-deep-q-learning.html` giữ (đổi tên làm gãy liên kết của `index.html`, Bài 09 và notebook; mục 8, KN 1).

### 1.1 Câu hỏi trung tâm (một ý)

**Khi quan sát quá lớn để thiết kế đặc trưng, học giá trị hành động bằng mạng nơ-ron thế nào để quá trình học ổn định?**

- Trang "Vấn đề trung tâm" của deck: hộp "Câu hỏi:" chỉ có câu trên (TB20, NT11). Câu trả lời có điều kiện của từng mạch ở ghi chú diễn giả và ở trang "Vấn đề trung tâm" của mạch Tổng kết.
- Đoạn dẫn của ghi chú (GC16, GC-RL-1) nêu câu hỏi trên cùng bốn đối tượng chính:
  - mạng Q $\mathbf q_\theta:\mathcal O\to\mathbb R^{\lvert\mathcal A\rvert}$, một đầu ra cho mỗi hành động, tham số $\theta\in\mathbb R^d$ dùng chung;
  - hàm mất mát sai phân thời gian (TD) trên một lô nhỏ, với mục tiêu bị dừng gradient: $L_B(\theta)=\tfrac1{2\lvert B\rvert}\sum_{i\in B}\bigl(\operatorname{sg}(y_i)-Q_\theta(O_i,A_i)\bigr)^2$;
  - bộ nhớ phát lại $\mathcal D$ (dung lượng $N$, rút đều lô $\lvert B\rvert$ mẫu) và mạng mục tiêu $\theta^-$ đồng bộ sau mỗi $C$ bước tối ưu, ghép thành DQN;
  - hai cải tiến: bộ tối ưu thích nghi (RMSProp của Mnih và cộng sự 2015, Adam của notebook) và tiền xử lý quan sát (chồng bốn khung, cắt phần thưởng).
- Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26).

### 1.2 Câu chuyện của bài (TB1, năm câu)

1. Trên trò chơi Atari, mỗi quan sát sau tiền xử lý là $84\cdot84\cdot4=28\,224$ số, nên bảng không lưu được, và mốc tuyến tính tốt nhất trên đặc trưng thiết kế tay thua DQN ở 43/49 trò chơi (Mnih và cộng sự 2015, Extended Data Table 2); ngay trên xe đua, đặc trưng mức nóng của Bài 07 không biểu diễn được $\pi_*$, còn một mạng hai nơ-ron ẩn biểu diễn được đúng $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$.
2. Cách làm thô là Q-learning trực tuyến với mạng: mỗi chuyển một bước gradient trên hàm mất mát TD có mục tiêu dừng gradient; với mạng không có tầng ẩn, đó đúng là Q-learning bán gradient của Bài 07, và trên lượt 1 của xe đua nó cho $\theta=(\tfrac58;-5)$.
3. Cách làm thô có hai nguồn bất ổn: mục tiêu di động (một bước trên chuyển $(\mathrm M,\mathrm{nh},2,\mathrm N)$ nâng dự đoán từ $0$ lên $\tfrac12$ và nâng luôn mục tiêu từ $2$ lên $\tfrac52$, nên sai số TD vẫn là $2$) và mẫu liền nhau tương quan (sáu chuyển liền nhau ở Mát đủ làm hành động tham lam ở Nóng đổi sang "nhanh", hành động dẫn tới quá nhiệt).
4. DQN lưu các chuyển vào bộ nhớ phát lại, rút đều một lô nhỏ, và tính mục tiêu bằng một bản sao $\theta^-$ giữ cố định $C$ bước; trên cùng lượt 1, với $N=4$, $\lvert B\rvert=2$, $C=2$, DQN cho $\theta=(\tfrac38;-\tfrac{129}{64})$, mẫu kết thúc không còn ghi đè tham số; với $N=1$, $\lvert B\rvert=1$, $C=1$, DQN là trường hợp riêng: Q-learning trực tuyến.
5. RMSProp và Adam chia bước theo độ lớn gradient của từng tọa độ, chồng bốn khung đưa vận tốc vào quan sát; nhưng mọi cải tiến đều giữ đủ ba yếu tố của bộ ba bất ổn, và trên mảnh hai trạng thái của Bài 07, mạng mục tiêu chỉ hạ hệ số tăng mỗi chu kỳ từ $(\tfrac98)^C$ xuống $\tfrac32-\tfrac12(\tfrac34)^C>1$; DQN không có bảo đảm hội tụ, và phép cực đại trong mục tiêu còn chệch dương, bài toán của Bài 09.

### 1.3 Mục tiêu học tập

**Deck** (NT-RL-13: mở bằng "Sau bài này, sinh viên có thể:", 8 âm tiết; bản giao việc: 5–7; chọn 7; mỗi dòng ≤ 12 âm tiết; trần 80 theo NT-RL-20; "DQN" tính 3 âm tiết, "TD" 2, "Q-learning" 3, "gradient" 3):

| # | Dòng trên trang | Âm tiết | Mạch | Bài tập (ghi chú; `exercises.md`) |
|---|---|---:|---|---|
| 1 | Đọc vector giá trị hành động của mạng Q. | 10 | 2 | 08.1; 08.7 |
| 2 | Tính hàm mất mát TD trên một lô. | 9 | 2, 3 | 08.2; 08.8 |
| 3 | Nêu hai nguồn bất ổn của Q-learning trực tuyến. | 11 | 2 | 08.3 |
| 4 | Chạy tay DQN với bộ nhớ phát lại. | 10 | 3 | 08.4; 08.10 |
| 5 | Tính mục tiêu với mạng mục tiêu cố định. | 9 | 3 | 08.4, 08.6 |
| 6 | Tính một bước của RMSProp và Adam. | 11 | 4 | 08.5; 08.9 |
| 7 | Nêu vì sao DQN thiếu bảo đảm hội tụ. | 11 | 3, 5 | 08.6 |

Tổng 71 âm tiết, cộng dòng mở 8: 79 ≤ 80 ("RMSProp" tính 4 âm tiết, "Adam" 2). Dòng 1 là lần đầu "mạng Q" lên mặt trang ngoài bìa: thêm "(Q-network)" ở dòng đó hay ở trang A08 (VP-RL-11). Số bài tập theo mục 7.

**Ghi chú, "Mục tiêu học tập"** (GC-RL-1; mỗi mục một động từ và một đối tượng đo được, ≈ 260 từ):
1. Đọc vector $\mathbf q_\theta(o)$ do mạng Q trả về, lấy giá trị của hành động đã thực hiện, và chỉ ra vì sao hàm giá trị hành động tuyến tính của Bài 07 là trường hợp riêng của mạng Q.
2. Tính mục tiêu, sai số TD và hàm mất mát TD trên một lô nhỏ, chỉ ra phần nào bị dừng gradient, và kiểm rằng với một mẫu, bước gradient trùng cập nhật bán gradient của Bài 07.
3. Chạy tay Q-learning trực tuyến với mạng và đo trên ví dụ hai nguồn bất ổn: mục tiêu di động và mẫu liền nhau tương quan.
4. Viết và chạy tay DQN với bộ nhớ phát lại và mạng mục tiêu, theo hai bộ đếm bước môi trường và bước tối ưu, và giải thích vì sao mục tiêu một bước dùng được dữ liệu của hành vi cũ.
5. Tính độ thay đổi của mục tiêu khi đồng bộ mạng mục tiêu, và hệ số tăng mỗi chu kỳ trên mảnh hai trạng thái của Bài 07.
6. Tính một bước SGD, RMSProp và Adam trên cùng một gradient, và nêu điều bộ tối ưu không đổi trong bài toán học.
7. Nêu các bước tiền xử lý quan sát Atari, và giải thích vì sao DQN có đủ ba yếu tố của bộ ba bất ổn nên không có bảo đảm hội tụ tổng quát.

## 2. Bố cục mạch (GC-RL-20, NT-RL-14; một bài toán, thuật toán chính và hai mạch cải tiến)

Bài 08 có một bài toán: điều khiển từ quan sát lớn với giá trị hành động do mạng nơ-ron tính. Bố cục (NT-RL-14, bài một bài toán, có nhiều cải tiến nên tách mạch cải tiến thành hai): mạch 1 giới thiệu bài toán (bước 1–3) trong khung NT11; mạch 2 tính chất của bài toán (bước 4), dựng trên cách làm thô; mạch 3 thuật toán chính DQN (bước 5–8, 10); mạch 4 cải tiến 1: bộ tối ưu thích nghi (bước 9, 5–8 rút gọn, 10); mạch 5 cải tiến 2: tiền xử lý quan sát Atari (bước 9, rút gọn, 10, bài tổng hợp); mạch 6 "Tổng kết". Sáu mạch, ≤ 8 (NT-RL-15(a)). Không có mạch "Phụ lục": chứng minh dài và phần kỹ thuật ở `## Đọc thêm: …` của ghi chú. Tách bước 4 (mạch 2) khỏi bước 5–8 (mạch 3) là lệch bố cục chuẩn "mạch 2 = tính chất + thuật toán chính"; lý do và phương án gộp ở mục 8, KN 3.

| Bước | Mạch | Nội dung |
|---|---|---|
| 1–3 bài toán, ví dụ, ứng dụng | 1 | quan sát Atari $84\times84\times4$ ($28\,224$ số), bảng không lưu được, đặc trưng thiết kế tay là mốc yếu; xe đua với quan sát "mức nóng" $o\in\{1;2\}$; mốc so sánh từ Bài 07: Q-learning bán gradient với $x(s)\otimes e_a$ cho $(\tfrac58;-5)$ sau lượt 1 và không biểu diễn được $\pi_*$; bài toán: điều khiển từ quan sát lớn với mạng Q; ứng dụng: DQN trên 49 trò chơi Atari, notebook CartPole, Lunar Lander, Flappy Bird |
| 4 tính chất (dựng trên cách làm thô) | 2 | mạng Q (khái niệm đầy đủ); mạng không tầng ẩn là trường hợp riêng (Bài 07); hàm mất mát TD với mục tiêu dừng gradient (gọn); cách làm thô Q-learning trực tuyến với mạng, vòng rút gọn (listing dòng đổi so với Thuật toán 07.27, chạy tay lượt 1); hai tính chất có số: mục tiêu di động, mẫu liền nhau tương quan |
| 5 ý tưởng + một cập nhật tính tay | 3 | bộ nhớ phát lại (đầy đủ) phá chuỗi liền nhau; mạng mục tiêu (gọn) giữ mục tiêu cố định $C$ bước; một cập nhật trên lô $\{\tau_0,\tau_1\}$: $y=(2;1)$, $\delta=(2;1)$, $\theta=(\tfrac14;\tfrac14)$ |
| 6 listing + chạy tay | 3 | `DQN` với hàm con `LƯU-MẪU`, `RÚT-LÔ`, `MỤC-TIÊU-DQN`, `BƯỚC-GRADIENT`, `ĐỒNG-BỘ`; chạy tay lượt 1 với $N=4$, $\lvert B\rvert=2$, $N_{\mathrm{start}}=2$, $F=1$, $C=2$ |
| 7 cài đặt | 3 | cờ kết thúc $Z$ và cờ cắt ngắn $U$; quan sát cuối lấy trước khi đặt lại; chọn theo hành động; dừng gradient; hai bộ đếm $t$, $k_{\mathrm{opt}}$; lịch $\varepsilon$; đánh giá bằng chính sách tham lam trên lượt riêng; cấu hình của Mnih và cộng sự (2015) |
| 8 đánh giá | 3 | chi phí mỗi bước môi trường và mỗi bước tối ưu, bộ nhớ; kết quả có nguồn (49 trò chơi, phép thử loại bỏ); không có bảo đảm hội tụ: đủ bộ ba bất ổn; mảnh hai trạng thái với mạng mục tiêu vẫn phân kỳ (Mệnh đề 08.16) |
| 9 cải tiến 1 | 4 | giới hạn có số: trên lô $\{\tau_1,\tau_3\}$, gradient $(-1;10)$ lệch mười lần giữa hai tọa độ, một bước học chung không hợp cả hai; SGD, RMSProp, Adam trên cùng gradient |
| 9 cải tiến 2 | 5 | giới hạn: một khung không cho vận tốc, quan sát không Markov; chồng khung hình; tiền xử lý của Mnih và cộng sự; cắt phần thưởng và cái giá của nó trên xe đua |
| 10 bài tập | 2, 3, 4, 5 | "Câu hỏi:" sau ý chính cuối của mỗi mạch; "Bài tập: …" cuối mạch 2, 3, 4; bài tổng hợp có lời giải cuối mạch 5 |

**Vòng đủ và vòng rút gọn.**
- Q-learning trực tuyến với mạng (cách làm thô, mạch 2) đi vòng rút gọn: ý tưởng một câu và một cập nhật (B06), listing chỉ tô dòng đổi so với Thuật toán 07.27 (B07), chạy tay lượt 1 (B08, số trùng Ví dụ 07.17), không có trang cài đặt riêng; phần đánh giá chính là hai tính chất B09–B11.
- DQN (thuật toán chính, mạch 3) đi đủ bước 5–8: ý tưởng với một cập nhật tính tay (C05) → listing tách hàm con (C06–C07) → chạy tay hiện dần trên lượt 1 (C08–C09) → "Cài đặt" (C10–C11, không mã) → chi phí, kết quả có nguồn, phạm vi bảo đảm (C12–C15).
- Bộ tối ưu thích nghi (mạch 4) đi vòng rút gọn: listing chỉ đổi hàm con `BƯỚC-GRADIENT` (một dòng ở D02); một bước tính tay của ba bộ tối ưu trên cùng gradient; đánh giá một trang.
- Tiền xử lý (mạch 5) không có listing riêng: ánh xạ $\varphi$ thay quan sát thô ở dòng chọn hành động và dòng lưu mẫu của `DQN`; vòng rút gọn chỉ có ý tưởng, ví dụ, đánh giá.

**Sơ đồ neo** (TB2, NT-RL-14): một chuỗi bốn khối "Q-learning trực tuyến với mạng" → "DQN: bộ nhớ phát lại, mạng mục tiêu" → "bộ tối ưu thích nghi" → "tiền xử lý Atari", đặt dưới một khối bài toán "điều khiển từ quan sát lớn". Nhãn mỗi dòng ≤ 5 âm tiết, tự đủ nghĩa (NT-RL-20): "Q-learning" / "trực tuyến" / "với mạng"; "DQN" / "bộ nhớ phát lại" / "mạng mục tiêu"; "bộ tối ưu" / "thích nghi"; "tiền xử lý" / "ảnh Atari". Vẽ ở trang "Nội dung"; trang tiêu đề mạch 2–6 có bản thu nhỏ, khối của mạch được tô; "Tổng kết" dùng lại, thêm dòng giới hạn dưới mỗi khối (TB32). Hình cũ `table-vs-dqn.svg` dùng lại cho A06 sau khi sửa nhãn; `dqn-training-loop.svg` dùng lại cho C06 hay C10, giữ nhãn $k_{\mathrm{opt}}$ (mục 8, KN 6, KN 11).

**Khung chung** (CLAUDE.md của học phần):
- Bài toán trung tâm như 1.1.
- Đối tượng chung: MDP có trạng thái kết thúc, tác tử chỉ thấy quan sát $O_t\in\mathcal O$ (ảnh hay vector), tập hành động hữu hạn $\mathcal A$; hàm động lực $p$ không được đọc; mạng Q $\mathbf q_\theta(o)\in\mathbb R^{\lvert\mathcal A\rvert}$, mạng mục tiêu $\mathbf q_{\theta^-}$; mẫu chuyển $(O_t,A_t,R_{t+1},O_{t+1},Z_{t+1},U_{t+1})$; bộ nhớ $\mathcal D$, dung lượng $N$; lô $B$ cỡ $\lvert B\rvert$; mục tiêu $y_i$, sai số TD $\delta_i=y_i-q_i$; hàm mất mát $L_B$; bước học $\alpha$; bộ đếm bước môi trường $t$ và bước tối ưu $k_{\mathrm{opt}}$; $N_{\mathrm{start}}$, $F$, $C$; chính sách hành vi $b$ là ε-tham lam theo $\mathbf q_\theta$ (cỡ lô viết $\lvert B\rvert$, vì chữ $b$ đã là chính sách hành vi từ Bài 06; mục 8, KN 6).
- Giả thiết: $\lvert R_{t+1}\rvert\le R_{\max}$; $0\le\gamma<1$; quan sát (sau tiền xử lý) đủ Markov để viết mục tiêu theo $O_{t+1}$; $\mathbf q_\theta$ khả vi theo $\theta$ hầu khắp nơi; không có giả thiết lồi, không có giả thiết $q_*$ thuộc lớp hàm.
- Chuỗi định nghĩa → kết quả → phương pháp: mạng Q, hàm tuyến tính Bài 07 là trường hợp riêng → hàm mất mát TD với dừng gradient, gradient trùng hướng bán gradient → Q-learning trực tuyến với mạng (cách làm thô) → hai tính chất: mục tiêu di động, mẫu liền nhau tương quan → bộ nhớ phát lại (mục tiêu một bước dùng được dữ liệu hành vi cũ, Mệnh đề 08.9) và mạng mục tiêu → DQN; DQN với $N=1$, $\lvert B\rvert=1$, $C=1$ là cách làm thô → bộ ba bất ổn vẫn đủ: mảnh hai trạng thái phân kỳ với mọi $C$ (Mệnh đề 08.16) → RMSProp, Adam, tiền xử lý: đổi bước và đầu vào, không đổi ba yếu tố.
- Giới hạn: không có định lý hội tụ cho DQN; hiệu quả của bộ nhớ phát lại và mạng mục tiêu chỉ đo bằng thí nghiệm; $C$, $N$, $\lvert B\rvert$ chọn bằng thử; chồng khung không bảo đảm Markov; cắt phần thưởng đổi bài toán; phép cực đại trong mục tiêu chệch dương (Bài 09).

**Các cặp tổng quát–riêng nói rõ trên mặt trang và trong ghi chú** (yêu cầu chung của tác giả):
- hàm giá trị hành động tuyến tính của Bài 07 là trường hợp riêng của mạng Q: mạng không có tầng ẩn, đầu vào là $x(s)$, tầng ra là $w$; trên xe đua, $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ là $\hat q(s,a,w)=x(s)\,w_a$ với $x(s)\otimes e_a$ (Hệ quả 08.3); Mnih và cộng sự (2015, Extended Data Table 4) chạy đúng trường hợp riêng này (một tầng tuyến tính, cùng bộ nhớ phát lại và mạng mục tiêu);
- với một mẫu ($\lvert B\rvert=1$), bước gradient của hàm mất mát TD có dừng gradient là cập nhật bán gradient của Định nghĩa 07.14 và Định nghĩa 07.26 (Mệnh đề 08.5);
- Q-learning trực tuyến với mạng là trường hợp riêng của DQN với $N=1$, $\lvert B\rvert=1$, $N_{\mathrm{start}}=1$, $F=1$, $C=1$ (Hệ quả 08.13): trên lượt 1, DQN với các tham số đó cho đúng $(\tfrac58;-5)$; với mạng không tầng ẩn, đó là Ví dụ 07.17;
- Adam với $\beta_1=0$ và bỏ hiệu chỉnh lệch là RMSProp với $\rho=\beta_2$, sai khác ở vị trí hằng số $\epsilon_{\mathrm{opt}}$ (mục 8, KN 13);
- bảng $Q$ là trường hợp riêng của mạng Q với đầu vào chỉ thị (một nóng) và không tầng ẩn (Hệ quả 07.22 qua Hệ quả 08.3);
- học theo chính sách là trường hợp $b=\pi$ của học khác chính sách (Định nghĩa 06.20); bộ nhớ phát lại làm DQN học khác chính sách ngay cả khi $\varepsilon=0$ (dữ liệu của các phiên bản $\theta$ cũ).

**Liên kết trên mỗi trang** (bài học Bài 01, giữ như Bài 05–07): mỗi trang nội dung có một câu nối ≤ 12 chữ nêu kết quả được thừa hưởng và nhu cầu mới, tính vào mật độ; storyboard ghi câu này cho từng trang. Mặt trang giữ đúng mức chắc chắn của ghi chú.

**Lệch P1 so với deck nguồn** (ghi vào `review-log.md`; G1b mục 1 có bản đồ từng trang):
- deck nguồn tr. 3–7 (Q-learning dạng bảng, ε-tham lam, tính chất) chỉ còn "Nhắc lại:" ở A02: trùng Bài 06;
- tr. 8–11 (độ phức tạp mẫu $\tilde O(SA/((1-\gamma)^4\epsilon^2))$, $\tilde O(d/((1-\gamma)^3\epsilon^2))$) bỏ: cận không có mô hình lấy mẫu và xác suất thành công, không nguồn (quyết định đã có ở `note-for-author.md`); ý "giả thiết biểu diễn được, bao phủ, ổn định" của tr. 11 còn một câu ở C14;
- tr. 12–13 (bốn thách thức, "bags of tricks") gộp vào B11 và C13;
- tr. 14–17 (vì sao tham số hóa, MLP/CNN) gộp vào A06, B01–B03;
- tr. 18–21 (quy trình DQN, Algorithm 1) thành C05–C09, với listing tách hàm con và chạy tay trên xe đua; tr. 19 có chữ tiếng Anh: viết lại tiếng Việt;
- tr. 22–28 (SGD, RMSprop, Adam, so sánh) thành D01–D03 và Đọc thêm, rút từ bảy trang xuống ba: bộ tối ưu là cải tiến phụ; công thức Adam của nguồn giữ nguyên ($\sqrt{\hat v}+\epsilon_{\mathrm{opt}}$, quy ước của `note-for-author.md`);
- tr. 29–34 (hai nguyên nhân bất ổn, replay, target network) chuyển lên trước thuật toán (B09–B11, C01–C04), vì NT-RL-14 đặt tính chất trước thuật toán; deck nguồn đặt chúng sau mã giả;
- tr. 35 (Atari: bốn khung, CNN) thành mạch 5; tr. 36 (câu hỏi thảo luận) thành "Câu hỏi:" của mạch 3 và 4;
- lỗi của deck nguồn, sửa theo nguồn (`phan-tich-nguon.md` mục 6.1): tr. 19 "target parameters … updated frequently" sai, Mnih và cộng sự (2015, tr. 529) đồng bộ định kỳ mỗi $C=10^4$ bước tối ưu; tr. 35 "phần thưởng: thay đổi điểm số tức thời" sai, phần thưởng bị cắt về $+1$, $-1$, $0$ theo dấu (Methods; Sutton và Barto tr. in 439), nay ở E03–E04; tr. 20 ký hiệu $w_i^-$ lẫn $\theta$ và chữ Anh xen: viết lại; tr. 21 thiếu $F$, $N_{\mathrm{start}}$, lịch $\varepsilon$: bổ sung ở C06, C11; tr. 13 nhắc Double DQN: bỏ tên (Bài 09); tr. 12 "bộ ba nguy hiểm" đổi thành "bộ ba bất ổn" (Định nghĩa 07.29); tr. 27–28 ("Adam thường giúp tăng tốc", "RMSprop xử lý tốt mục tiêu nhiễu") không nguồn: bỏ, chỉ giữ sự kiện Mnih dùng RMSProp; tr. 30 "quên vùng cũ" không nguồn: không dùng thành câu khẳng định chung, chỉ nêu điều tính được trên xe đua (B10).
- thêm: ví dụ chung xe đua (TB25), cắt phần thưởng (Mnih và cộng sự 2015, Methods; Sutton và Barto §16.5 tr. in 438–439) và một câu về cắt sai số ở C11, D04, phép thử loại bỏ (Extended Data Table 3), mảnh hai trạng thái với mạng mục tiêu (Mệnh đề 08.16, từ Mệnh đề 07.28);
- ký hiệu: $Q_\theta(s,a)$, $\phi(s)$ của nguồn đổi thành $Q_\theta(o,a)$, $\mathbf q_\theta(o)$, $\varphi$; $\hat Q$ (mạng mục tiêu, tr. 21) đổi thành $Q_{\theta^-}$; $w_i^-$ (tr. 20) đổi thành $\theta^-$.

### Mạch 1. Mở đầu (khung NT11; mã `L08-A`, 10 trang)

Không có trang tiêu đề mạch (NT-RL-18 chỉ cho mạch 2–6). Câu chuyện: Bài 07 thay bảng bằng hàm tuyến tính theo đặc trưng chọn tay; với ảnh Atari không có bộ đặc trưng như vậy, và ngay trên xe đua, đặc trưng của Bài 07 không biểu diễn được $\pi_*$; bài toán của bài là học giá trị hành động bằng một mạng tự học đặc trưng từ quan sát.

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | A01 | (bìa) | "Mạng Q sâu: bộ nhớ phát lại và mạng mục tiêu", học phần, học kỳ; không dòng luận điểm | — |
| 2 | A02 | Tiên quyết và quy ước | "Nhắc lại:" Thuật toán 06.22, Định nghĩa 06.20 (hành vi $b$, chính sách đích), Định nghĩa 07.14, 07.26 (bán gradient, Q-learning bán gradient), Định nghĩa 07.29 (bộ ba bất ổn); "Ký hiệu:" $O_t$ quan sát, $\theta$ tham số mạng, $\nabla$ theo $\theta$, $Q_\theta(o,a)$, $\mathbf q_\theta(o)$; mạng nhiều tầng và lan truyền ngược là kiến thức học máy tiên quyết (Sutton và Barto §9.7, tr. in 223–228; Goodfellow và cộng sự 2016 chưa có tệp nên chỉ ghi ở "Hướng dẫn đọc thêm") | — |
| 3 | A03 | Mục tiêu học tập | bảng 1.3 | — |
| 4 | A04 | Nội dung | sơ đồ neo + "Tổng kết" | `anchor-chain-deck.svg` (mới) |
| 5 | A05 | Vấn đề trung tâm | hộp "Câu hỏi:" 1.1 | — |
| 6 | A06 | Quan sát Atari quá lớn cho bảng | Ví dụ 08.1: khung $210\times160$, bảng 128 màu; sau tiền xử lý, bốn khung $84\times84$ (Mnih và cộng sự 2015, Methods; Sutton và Barto tr. in 437): $28\,224$ số mỗi quan sát; bảng không lưu được; DQN hơn mốc tuyến tính tốt nhất trên đặc trưng thiết kế tay ở 43/49 trò chơi (Extended Data Table 2, đếm lại ở `phan-tich-nguon.md` mục 3.5); cùng bộ nhớ và mạng mục tiêu, mạng tích chập hơn một tầng tuyến tính ở cả năm trò của Extended Data Table 4 (Breakout $316{,}8$ so với $3{,}0$) | `table-vs-dqn.svg` (dùng lại, sửa nhãn ≤ 5 âm tiết) |
| 7 | A07 | Xe đua với quan sát mức nóng | Ví dụ 08.2: xe đua, $\gamma=\tfrac12$, quan sát $o(\mathrm M)=1$, $o(\mathrm N)=2$, hành động chậm, nhanh; $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$, $\pi_*$: nhanh ở Mát, chậm ở Nóng; mốc so sánh từ Bài 07: $\hat q(s,a,w)=x(s)\,w_a$ cho $(\tfrac58;-5)$ sau lượt 1 (Ví dụ 07.17), và mọi $w$ chỉ cho tham lam "luôn chậm" hay "luôn nhanh" (Ví dụ 07.13) | đồ thị xe đua của Bài 05–07, thêm nhãn $o=1$, $o=2$ |
| 8 | A08 | Bài toán của bài | Định nghĩa 08.1 dạng trang: "Đầu vào:" tương tác với môi trường qua quan sát $O_t$ (ảnh hay vector), tập hành động hữu hạn, không đọc $p$; "Đầu ra:" $\theta$ để chính sách tham lam theo $\mathbf q_\theta$ có lợi tức cao; giới hạn: mỗi quan sát hiếm khi lặp lại, không có đặc trưng chọn sẵn; "Câu hỏi:" mạch 1 | — |
| 9 | A09 | Ứng dụng: học giá trị bằng mạng | bảng mỗi hàng một hệ thống (ô ≤ 6 âm tiết, `CELL6`): DQN trên 49 trò chơi Atari (Mnih và cộng sự 2015; Sutton và Barto §16.5); TD-Gammon: mạng một tầng ẩn học giá trị bằng TD (Sutton và Barto tr. in 436–437, chi tiết ở §16.1); notebook của bài: CartPole, Lunar Lander, Flappy Bird; nguồn ở ghi chú diễn giả | bảng, không ảnh raster |
| 10 | A10 | Khung chung | đối tượng, giả thiết, chuỗi định nghĩa → kết quả → phương pháp (mục 2, "Khung chung"), bảng ba cột | — |

- **Câu vào:** bìa. **Câu ra** (A10): "Một mạng thay bảng và đặc trưng tay; cần cách học nó."
- **Câu hỏi** (A08): "Trên xe đua, Q-learning bán gradient của Bài 07 dùng $\hat q(s,a,w)=x(s)\,w_a$ với $x(\mathrm M)=1$, $x(\mathrm N)=2$. Chính sách tham lam nào đạt được với một $w$ nào đó?" Phương án: mọi chính sách tất định (nghĩ: học đủ lâu thì đạt $\pi_*$) / chỉ "luôn chậm" hay "luôn nhanh" / chỉ $\pi_*$ / không chính sách nào; lời giải trên mặt trang (fragment): chỉ "luôn chậm" hay "luôn nhanh", vì $\hat q(s,\mathrm{nh})-\hat q(s,\mathrm{ch})=x(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}})$ cùng dấu ở hai trạng thái (Ví dụ 07.13). Hiểu lầm có nguồn: chuyển kết luận dạng bảng sang xấp xỉ hàm (Sutton và Barto tr. in 244 chỉ nói hội tụ khi chính sách hằng); câu này nhắc lại kết quả D09 của Bài 07 với số mới, làm nhu cầu cho mạng Q, không phải câu hỏi mới về đặc trưng.
- **Ví dụ của mạch** (NT23): không chạy tay thuật toán; dữ liệu xe đua và một dòng kết quả của Bài 07.
- **Ghi chú:** `## 1. Từ đặc trưng chọn tay đến mạng Q` (≈ 900 từ): đoạn mở (≈ 150: kết quả thừa hưởng, bài toán, hình sơ đồ neo); `### 1.1 Quan sát lớn và giới hạn của đặc trưng chọn tay` (≈ 300: Ví dụ 08.1, Ví dụ 08.2); `### 1.2 Bài toán điều khiển từ quan sát lớn` (≈ 200: Định nghĩa 08.1); `### 1.3 Ứng dụng` (≈ 150: ba hệ thống có nguồn); "Câu hỏi tự kiểm tra" (≈ 100).
- **Bỏ** so với bản cũ: Ví dụ 08.1 cũ (Lunar Lander rời rạc hóa, $1\,935$ ô: nay là Ví dụ 07.1 của Bài 07 với số $1\,896$, mâu thuẫn số ghi ở mục 8, KN 10), bốn gạch đầu dòng chép từ deck nguồn tr. 12, 14–15.

### Mạch 2. Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến (tính chất, dựng trên cách làm thô; mã `L08-B`, 14 trang; deck cuối 16 trang `L08-2-00`–`L08-2-15`)

Câu chuyện: mạng Q nhận quan sát và trả một giá trị cho mỗi hành động, với tham số dùng chung; mạng không tầng ẩn trên đặc trưng $x(s)$ là hàm tuyến tính của Bài 07, còn một tầng ẩn nhỏ đã biểu diễn được $q_*$ của xe đua; học mạng bằng hàm mất mát TD, trong đó mục tiêu bị dừng gradient, nên với một mẫu, bước gradient là cập nhật bán gradient của Bài 07; cách làm thô làm một bước như vậy sau mỗi chuyển; trên lượt 1, nó cho thấy hai tính chất: mục tiêu đi theo dự đoán, nên một bước có thể không giảm sai số TD; và các mẫu liền nhau dồn ở một vùng làm tham số quên vùng khác.

Trang tiêu đề `L08-B00`, `id="mach-2"`: "2." + h2 "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến" + `p.strand-keys strand-keys-list`, năm cụm (kiến thức thu được, NT-RL-18):
- mạng Q trả một giá trị cho mỗi hành động từ một lần tính
- hàm giá trị hành động tuyến tính là mạng Q không có tầng ẩn
- hàm mất mát TD có mục tiêu dừng gradient cho lại cập nhật bán gradient
- mục tiêu di động khi dự đoán và mục tiêu dùng chung tham số
- mẫu liền nhau làm tham số khớp vùng gần đây, quên vùng khác

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | B00 | (tiêu đề mạch) | như trên | `anchor-chain-l2.svg` |
| 2 | B01 | Mạng Q | Định nghĩa 08.2 (đầy đủ tầng): $\mathbf q_\theta:\mathcal O\to\mathbb R^{\lvert\mathcal A\rvert}$, $Q_\theta(o,a)=[\mathbf q_\theta(o)]_a$; ba thuộc tính có nhãn đậm: đầu vào chỉ là quan sát; một đầu ra cho mỗi hành động; tham số $\theta$ dùng chung, khả vi; `\underbrace` hai phần: đặc trưng do tầng ẩn tính, tầng ra tuyến tính; nhu cầu: bảng và đặc trưng tay của A06–A07 | sơ đồ mạng: quan sát → tầng ẩn → hai đầu ra "chậm", "nhanh" |
| 3 | B02 | Mạng Q trên xe đua: ví dụ và phi ví dụ | ví dụ 1 (Ví dụ 08.3): hai nơ-ron ẩn $h(o)=(\max(0;2-o);\max(0;o-1))$, $h(\mathrm M)=(1;0)$, $h(\mathrm N)=(0;1)$, tầng ra $v_{\mathrm{ch}}=(\tfrac{11}4;\tfrac52)$, $v_{\mathrm{nh}}=(\tfrac72;-10)$: $\mathbf q_\theta(1)=(\tfrac{11}4;\tfrac72)$, $\mathbf q_\theta(2)=(\tfrac52;-10)$, đúng $q_*$, tham lam là $\pi_*$; ví dụ 2 khác ở đặc điểm không thiết yếu: mạng nhận cặp $(o,a)$ và trả một số, cần $\lvert\mathcal A\rvert$ lần tính để lấy phép cực đại (Mnih và cộng sự 2015, Methods); phi ví dụ NT-RL-20: "Mạng giá trị trạng thái $\hat v(o,\theta)$ chỉ có một đầu ra. Nó không cho giá trị của từng hành động, nên không chọn được hành động khi không có mô hình $p$"; liên hệ thực tế: mạng tích chập của DQN, một đầu ra cho mỗi hành động hợp lệ, từ $4$ tới $18$ tùy trò (Methods) | hai sơ đồ nhỏ cùng khung |
| 4 | B03 | Trường hợp riêng: mạng không có tầng ẩn | Hệ quả 08.3 (gọn): mạng không tầng ẩn với đầu vào $x(s)$, $\mathbf q_\theta(o)_a=\theta_a^\top x$, là $\hat q(s,a,w)$ của Định nghĩa 07.21 với $w=\theta$; trên xe đua $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$; với đầu vào chỉ thị, là bảng $Q$; thế số $\theta=(\tfrac58;-5)$: $\mathbf q_\theta(1)=(\tfrac58;-5)$, $\mathbf q_\theta(2)=(\tfrac54;-10)$; lý do dùng trường hợp riêng này cho mọi lượt chạy tay của bài (mục 3) | tập lồng: bảng ⊂ tuyến tính ⊂ mạng Q |
| 5 | B04 | Hàm mất mát TD với mục tiêu dừng gradient | Định nghĩa 08.4 (gọn): mục tiêu $y=R+\gamma(1-Z)\max_{a'}Q(O',a')$, phép dừng gradient $\operatorname{sg}$, $L_B(\theta)=\tfrac1{2\lvert B\rvert}\sum_i(\operatorname{sg}(y_i)-q_i)^2$; Mệnh đề 08.5 một dòng: $-\nabla L_B=\tfrac1{\lvert B\rvert}\sum_i\delta_i\nabla q_i$, với $\lvert B\rvert=1$ là cập nhật bán gradient (Định nghĩa 07.14); thế số trên $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\theta=0$: $y=2$, $q=0$, $L=2$, $-\nabla L=(0;2)$, bước $\alpha=\tfrac14$: $\theta=(0;\tfrac12)$ | — |
| 6 | B05 | Dừng gradient: ví dụ và phi ví dụ | ví dụ: $\theta=(\tfrac58;\tfrac12)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$: $y=\tfrac{21}8$, $\delta=\tfrac{17}8$, hướng bán gradient $(0;\tfrac{17}8)$ chỉ đổi $\theta_{\mathrm{nh}}$; phi ví dụ NT-RL-20: "Gradient đầy đủ của $\tfrac12\delta^2$ lấy cả đạo hàm qua mục tiêu. Trên chuyển này, hướng của nó là $(-\tfrac{17}8;\tfrac{17}8)$, nên nó hạ giá trị ở Nóng để mục tiêu xuống gần dự đoán"; mạng trả phép chọn theo hành động $q_i=[\mathbf q_\theta(O_i)]_{A_i}$: chỉ đầu ra của hành động đã làm nhận gradient | hai mũi tên trên mặt phẳng $(\theta_{\mathrm{ch}},\theta_{\mathrm{nh}})$ |
| 7 | B06 | Cách làm thô: một bước sau mỗi chuyển | ý tưởng: "tương tự Q-learning bán gradient của Bài 07 nhưng khác ở: bước gradient của một mạng thay cho cập nhật theo đặc trưng"; một cập nhật tính tay: B04 là bước đầu của lượt 1 | — |
| 8 | B07 | Thuật toán Q-HỌC-TRỰC-TUYẾN | Thuật toán 08.6 (vòng rút gọn): listing Thuật toán 07.27, tô hai dòng đổi: `MỤC-TIÊU-CỰC-ĐẠI` dùng $\mathbf q_\theta(O_{t+1})$ và cờ $Z$; `BƯỚC-GRADIENT`$(\theta,B,\alpha)$ thay `CẬP-NHẬT-GRADIENT`; "Đầu vào:", "Đầu ra:"; ≤ 14 dòng | — |
| 9 | B08 | Chạy tay trên lượt 1 | bảng $t$ / chuyển / $\max_a Q_\theta(O',a)$ / $y_t$ / $\delta_t$ / $\theta$ mới, thêm cột "mục tiêu của $(\mathrm M,\mathrm{nh},2,\mathrm N)$ theo $\theta$ hiện hành": $2,\tfrac52,\tfrac{21}8,\tfrac{97}{32}$; $\theta$: $(0;\tfrac12)$, $(\tfrac58;\tfrac12)$, $(\tfrac58;\tfrac{33}{32})$, $(\tfrac58;-5)$; dòng kết quả: trùng Ví dụ 07.17 vì mạng không tầng ẩn là trường hợp riêng (B03) | — |
| 10 | B09 | Mục tiêu đi theo dự đoán | tính chất 1 (Nhận xét 08.7(a)): một bước trên $\tau_0$ từ $\theta=0$: $q$ từ $0$ lên $\tfrac12$, $y$ từ $2$ lên $\tfrac52$, $\delta$ vẫn $2$; lặp bước này: $\delta=2$ mãi, $\theta_{\mathrm{nh}}$ tăng $\tfrac12$ mỗi bước, không chặn; nguyên nhân: $y$ chứa $\max_{a'}Q_\theta(O',a')$ cùng $\theta$ với $q$; Mnih và cộng sự (2015, Methods): cập nhật tăng $Q(s_t,a_t)$ thường tăng cả $Q(s_{t+1},a)$ | trục giá trị: $q$, $y$ trước và sau, hai mũi tên cùng lên |
| 11 | B10 | Mẫu liền nhau dồn ở một vùng | tính chất 2 (Nhận xét 08.7(b)): sau lượt 1, $\theta=(\tfrac58;-5)$; sáu chuyển liền nhau $(\mathrm M,\mathrm{nh},2,\mathrm M)$ (xe nhanh mà vẫn Mát): với $n\le6$ (khi $\theta_{\mathrm{nh}}\le\tfrac58$, phép cực đại ở Mát lấy $\theta_{\mathrm{ch}}$), $\theta_{\mathrm{nh}}=\tfrac{37}{16}-\tfrac{117}{16}(\tfrac34)^n$: $-5$, $-\tfrac{203}{64}$, $-\tfrac{461}{256}$, $-\tfrac{791}{1024}$, …; tới bước $6$, $\theta_{\mathrm{nh}}\approx1{,}011>\tfrac58$: ở Nóng, $Q_\theta(2,\mathrm{nh})>Q_\theta(2,\mathrm{ch})$, tham lam chọn "nhanh", hành động dẫn tới quá nhiệt; điều học từ $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ bị xóa vì không mẫu nào ở Nóng; giới hạn $\theta_{\mathrm{nh}}\to4$ | đường $\theta_{\mathrm{nh}}$ theo bước, vạch ngang $\tfrac58$ |
| 12 | B11 | Hai nguồn bất ổn | Nhận xét 08.7: bảng `Nguồn | Trên xe đua | Điều cần thêm`: mục tiêu di động | $\delta(\tau_0)$ giữ $2$ | mục tiêu cố định một thời gian; mẫu liền nhau | sáu bước ở Mát đổi hành động ở Nóng | trộn mẫu cũ và mới; một câu: cả hai có trong Q-learning bán gradient tuyến tính (Bài 07), không riêng mạng sâu; Mnih và cộng sự (2015) nêu ba nguyên nhân: tương quan trong chuỗi quan sát, dữ liệu đổi theo chính sách, tương quan giữa giá trị và mục tiêu (tr. 529) | bảng |
| 13 | B12 | Câu hỏi: một bước trên chuyển Mát–nhanh | "Từ $\theta=(0;0)$, $\alpha=\tfrac14$, Q-learning trực tuyến làm một bước trên $(\mathrm M,\mathrm{nh},2,\mathrm N)$. Sai số TD của chính chuyển đó sau bước là?" Phương án $0$ (nghĩ như hồi quy có nhãn cố định) / $\tfrac32$ (nghĩ mục tiêu giữ $2$) / $2$ / $\tfrac52$; lời giải trên mặt trang (fragment): $2$, vì $q=\tfrac12$ và $y=2+\tfrac12\cdot2\cdot\tfrac12=\tfrac52$ | — |
| 14 | B13 | Bài tập: mục tiêu di động trên chuyển ở Nóng | đề Bài tập 08.3 (chỉ đề) | — |

- **Câu vào:** "Một mạng thay bảng và đặc trưng tay; cần cách học nó." **Câu ra** (B13): "Cần mục tiêu đứng yên và mẫu không liền nhau."
- **Câu hỏi:** B12, sau ý chính cuối (B11). Hiểu lầm có nguồn: Sutton và Barto tr. in 202 (bán gradient bỏ ảnh hưởng của $w$ lên mục tiêu) và deck nguồn tr. 31 ("mô hình đuổi theo một mục tiêu đang di chuyển"); phương án $\tfrac32$ là đúng với mạng mục tiêu, dùng lại ở C04.
- **Ví dụ của mạch** (NT23): Q-learning trực tuyến trên lượt 1 (B04 bước đầu, B08 bảng đủ); B09–B10 là phép kiểm trên cùng số liệu.
- **Khái niệm** (GC-RL-23, NT-RL-19): mạng Q (đầy đủ, B01–B03, cùng B12 của mạch 1 làm nhu cầu), hàm mất mát TD với mục tiêu dừng gradient (gọn, B04–B05; mức hai của "cập nhật bán gradient", Định nghĩa 07.14: "Nhắc lại:" một câu, định nghĩa mới, câu GC14 nói nó viết lại cập nhật đó thành bước gradient của một hàm, phép kiểm trên ví dụ Bài 07), phép chọn theo hành động (phụ, B05). Bảng khái niệm ở cuối mục 2.
- **Ghi chú:** `## 2. Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến` (≈ 2 600 từ):
  - đoạn mở (≈ 80);
  - `### 2.1 Mạng Q` (≈ 750): Định nghĩa 08.2, Ví dụ 08.3 (hai ví dụ, phi ví dụ, liên hệ thực tế), Hệ quả 08.3 có chứng minh hai dòng;
  - `### 2.2 Hàm mất mát TD và phép dừng gradient` (≈ 650): Định nghĩa 08.4, Mệnh đề 08.5 có chứng minh, Ví dụ 08.4 (dừng gradient và gradient đầy đủ);
  - `### 2.3 Q-learning trực tuyến với mạng` (≈ 500 + khối ```` ```python fold ```` `td_loss`, `online_q_learning`): Thuật toán 08.6, Ví dụ 08.5 (chạy tay);
  - `### 2.4 Mục tiêu di động và mẫu liền nhau` (≈ 520): Ví dụ 08.6 (một bước trên $\tau_0$), Ví dụ 08.7 (sáu chuyển ở Mát), Nhận xét 08.7;
  - "Câu hỏi tự kiểm tra" (≈ 100).
- **Lấy từ** bản cũ: Định nghĩa 08.1 (791 → 400), mục "Một tham số tạo cả dự đoán lẫn mục tiêu" (350 → thay bằng Ví dụ 08.6 trên xe đua), Định nghĩa 08.10, 08.12 (843 + 879 → 650), Ví dụ 08.9 (cỡ mẫu hiệu dụng, sang Đọc thêm), Nhận xét 08.19 (849 → 250).

### Mạch 3. DQN: bộ nhớ phát lại và mạng mục tiêu (thuật toán chính, vòng đủ; mã `L08-C`, 18 trang; deck cuối 22 trang `L08-3-00`–`L08-3-21`)

Câu chuyện: bộ nhớ phát lại giữ $N$ chuyển gần nhất và rút đều một lô, nên một bước tối ưu trộn mẫu của nhiều vùng; mục tiêu Q-learning một bước không phụ thuộc hành vi đã sinh mẫu, nên mẫu của các phiên bản $\theta$ cũ vẫn dùng được, không cần tỉ số lấy mẫu quan trọng; mạng mục tiêu tính phần bootstrap bằng $\theta^-$ giữ cố định $C$ bước tối ưu, nên trong mỗi chu kỳ một bước tối ưu là một bước hồi quy về nhãn đứng yên; DQN ghép hai cơ chế vào vòng của Q-learning; trên lượt 1, mẫu kết thúc không còn ghi đè tham số; với $N=1$, $\lvert B\rvert=1$, $C=1$, DQN là cách làm thô; DQN vượt các phương pháp trước trên phần lớn 49 trò chơi Atari, và bỏ một trong hai cơ chế làm điểm giảm; nhưng DQN vẫn đủ ba yếu tố của bộ ba bất ổn, và trên mảnh hai trạng thái, mạng mục tiêu không ngăn phân kỳ với bất kỳ $C$ nào.

Trang tiêu đề `L08-C00`, `id="mach-3"`: "3." + h2 "DQN: bộ nhớ phát lại và mạng mục tiêu" + `p.strand-keys strand-keys-list`, năm cụm:
- bộ nhớ phát lại trộn mẫu của nhiều vùng trong một lô
- mục tiêu một bước dùng được dữ liệu của hành vi cũ
- mạng mục tiêu giữ mục tiêu cố định giữa hai lần đồng bộ
- Q-learning trực tuyến là DQN với bộ nhớ một mẫu và đồng bộ mỗi bước
- DQN vẫn đủ ba yếu tố của bộ ba bất ổn

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | C00 | (tiêu đề mạch) | như trên | `anchor-chain-l3.svg` |
| 2 | C01 | Bộ nhớ phát lại | Định nghĩa 08.8 (đầy đủ tầng): bộ đệm vòng dung lượng $N$, mẫu mới ghi đè mẫu cũ nhất khi đầy, mỗi bước tối ưu rút đều lô $B$ cỡ $\lvert B\rvert$; nhu cầu: B10; ví dụ 1 (Ví dụ 08.8): $N=4$, sau lượt 1 $\mathcal D=\{\tau_0,\tau_1,\tau_2,\tau_3\}$, $\binom42=6$ lô hai mẫu khác nhau, mỗi lô có xác suất $\tfrac16$ | bộ đệm vòng bốn ô |
| 3 | C02 | Bộ nhớ phát lại: ví dụ và phi ví dụ | ví dụ 2 khác ở đặc điểm không thiết yếu: $N=6$ sau hai lượt, chuyển đầu của lượt 2 ghi đè ô cũ nhất; trường hợp riêng: $N=1$, lô là chuyển vừa thu; phép so trên cùng $\theta=\theta^-=(\tfrac58;\tfrac{33}{32})$ (sau bước $t=2$ của lượt 1, tham lam ở Nóng đã là "nhanh"): lô rút trộn $\{(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{nh},-10,\mathrm Q)\}$: $\delta=(2;-\tfrac{193}{16})$, $\theta=(\tfrac58;-\tfrac{111}{64})$, tham lam ở Nóng về "chậm"; phi ví dụ NT-RL-20: "Lô gồm $\lvert B\rvert$ chuyển mới nhất theo thứ tự thời gian, ở đây $\{(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{ch},1,\mathrm M)\}$. Lô này không rút đều từ bộ nhớ, nên vẫn là chuỗi liền nhau: $\delta=(2;\tfrac{17}{64})$, $\theta=(\tfrac{177}{256};\tfrac{41}{32})$, $\theta_{\mathrm{nh}}$ tiếp tục tăng"; liên hệ thực tế: bộ nhớ $10^6$ khung gần nhất (Mnih và cộng sự 2015, Extended Data Table 1) | hai bộ đệm cạnh nhau, ô được rút tô |
| 4 | C03 | Dữ liệu cũ trong bộ nhớ | Mệnh đề 08.9 ("Giả thiết:" quan sát Markov, động lực không đổi, hành vi tại $t$ chỉ phụ thuộc lịch sử; "Kết luận:" kỳ vọng có điều kiện của mục tiêu một bước theo $(O,A)$ không phụ thuộc hành vi); tính chất: Q-learning với bộ nhớ không cần tỉ số lấy mẫu quan trọng (Định nghĩa 06.27) vì $A_i$ là đối số của $Q_\theta(O_i,A_i)$ và phép cực đại ở $O'_i$ tính trọn; quan hệ: bộ nhớ thêm nguồn khác chính sách thứ hai (dữ liệu của $\theta$ cũ); trên xe đua: $\tau_2$ do hành vi theo $\theta=(\tfrac58;\tfrac12)$ sinh, mục tiêu tính lại theo $\theta^-$ hiện hành | — |
| 5 | C04 | Mạng mục tiêu | Định nghĩa 08.10 (gọn): $\theta^-\leftarrow\theta$ khi khởi tạo; không đổi khi $\theta$ cập nhật; gán $\theta^-\leftarrow\theta$ sau mỗi $C$ bước tối ưu; ví dụ: một bước trên $\tau_0$ từ $\theta=\theta^-=0$: $q=\tfrac12$, $y$ giữ $2$, $\delta$ từ $2$ xuống $\tfrac32$ (so với B09: $\delta$ giữ $2$); phi ví dụ NT-RL-20: "Với $C=1$, $\theta^-$ bằng $\theta$ trước mỗi bước. Mục tiêu lại đổi sau mỗi bước, như ở B09"; quan hệ: mục tiêu đổi theo từng đợt; Định nghĩa 08.11 (phụ): mẫu chuyển sáu thành phần, cờ $Z$, $U$, mục tiêu $y=R+\gamma(1-Z)\max_{a'}Q_{\theta^-}(O',a')$ | đường bậc thang $\theta^-$ theo $k_{\mathrm{opt}}$ (`target-network-timeline.svg` dùng lại) |
| 6 | C05 | Ý tưởng DQN: một bước trên một lô | "tương tự Q-learning trực tuyến nhưng khác ở hai chỗ: lô rút từ bộ nhớ thay cho chuyển vừa thu, mục tiêu tính bằng $\theta^-$"; một cập nhật tính tay (Ví dụ 08.10): lô $\{\tau_0,\tau_1\}$, $\theta=\theta^-=0$: $y=(2;1)$, $q=(0;0)$, $\delta=(2;1)$, $-\nabla L_B=\tfrac12(2;2)$… viết đủ: $\theta\leftarrow0+\tfrac14\cdot\tfrac12\,[2\,(0;1)+1\,(2;0)]=(\tfrac14;\tfrac14)$ | — |
| 7 | C06 | Thuật toán DQN | Thuật toán 08.12, thân chính: "Đầu vào:" $\gamma$, $\varepsilon$ hay lịch $\varepsilon_t$, $\alpha$, $N$, $\lvert B\rvert$, $N_{\mathrm{start}}$, $F$, $C$, ngân sách $T$; "Đầu ra:" $\theta$; khởi tạo $\theta^-\leftarrow\theta$, $t\leftarrow0$, $k_{\mathrm{opt}}\leftarrow0$; vòng: `CHỌN-ε-THAM-LAM` (Thuật toán 06.22) → thực hiện → `LƯU-MẪU` → đặt lại khi $Z\lor U$ → nếu $\lvert\mathcal D\rvert\ge N_{\mathrm{start}}$ và $t\bmod F=0$: `RÚT-LÔ`, `MỤC-TIÊU-DQN`, `BƯỚC-GRADIENT`, $k_{\mathrm{opt}}\leftarrow k_{\mathrm{opt}}+1$, `ĐỒNG-BỘ`; ≤ 14 dòng mỗi cột | `dqn-training-loop.svg` (sửa nhãn) ở cột phải hay trang C10 |
| 8 | C07 | Thuật toán DQN: các hàm con | `LƯU-MẪU`$(\mathcal D,\tau,N)$; `RÚT-LÔ`$(\mathcal D,b)$; `MỤC-TIÊU-DQN`$(R,O',Z,\theta^-,\gamma)$ = `MỤC-TIÊU-CỰC-ĐẠI` của Thuật toán 07.27 với $\theta^-$; `BƯỚC-GRADIENT`$(\theta,B,y,\alpha)$: $\theta\leftarrow\theta+\tfrac{\alpha}{\lvert B\rvert}\sum_i\delta_i\nabla q_i$; `ĐỒNG-BỘ`$(\theta^-,\theta,k_{\mathrm{opt}},C)$; thứ tự: cập nhật, tăng $k_{\mathrm{opt}}$, rồi kiểm $C$ | — |
| 9 | C08 | Chạy tay trên lượt 1 | $N=4$, $\lvert B\rvert=2$, $N_{\mathrm{start}}=2$, $F=1$, $C=2$, $\alpha=\tfrac14$; mỗi fragment một hàm con; bảng $t$ / $\lvert\mathcal D\rvert$ / lô / $y$ / $q$ / $\delta$ / $\theta$ / $k_{\mathrm{opt}}$ / đồng bộ: $t=1$: không tối ưu; $t=2$: lô $\{\tau_0,\tau_1\}$, $\theta=(\tfrac14;\tfrac14)$, $k_{\mathrm{opt}}=1$; $t=3$: lô $\{\tau_1,\tau_2\}$, $y=(1;2)$, $q=(\tfrac12;\tfrac14)$, $\delta=(\tfrac12;\tfrac74)$, $\theta=(\tfrac38;\tfrac{15}{32})$, $k_{\mathrm{opt}}=2$, $\theta^-\leftarrow(\tfrac38;\tfrac{15}{32})$; $t=4$: lô $\{\tau_0,\tau_3\}$, $y=(\tfrac{79}{32};-10)$, $q=(\tfrac{15}{32};\tfrac{15}{16})$, $\delta=(2;-\tfrac{175}{16})$, $\theta=(\tfrac38;-\tfrac{129}{64})$, $k_{\mathrm{opt}}=3$; các lô "rút được" ghi trong đề | — |
| 10 | C09 | Chạy tay: so với cách làm thô | dòng kết quả: DQN $(\tfrac38;-\tfrac{129}{64})\approx(0{,}375;-2{,}02)$, cách làm thô $(\tfrac58;-5)$: mẫu kết thúc không còn đặt $Q_\theta(1,\mathrm{nh})=-5$; Hệ quả 08.13 (trường hợp riêng): $N=1$, $\lvert B\rvert=1$, $N_{\mathrm{start}}=1$, $F=1$, $C=1$ cho đúng $(\tfrac58;-5)$; tham lam của cả hai: chậm ở hai trạng thái (giới hạn của mạng không tầng ẩn, B03) | — |
| 11 | C10 | Cài đặt | không mã: cờ kết thúc $Z$ (của MDP) khác cờ cắt ngắn $U$ (giới hạn bước), đặt lại khi $Z\lor U$, mục tiêu chỉ dùng $1-Z$ (API `terminated`, `truncated` của Gymnasium như notebook dùng; Pardo và cộng sự 2018 chưa có tệp nên không dẫn); lưu quan sát cuối trước khi môi trường tự đặt lại; phép chọn theo hành động và dừng gradient (`gather`, `no_grad`); hai bộ đếm $t$, $k_{\mathrm{opt}}$; chờ đủ $N_{\mathrm{start}}$; đánh giá bằng chính sách $\varepsilon$-tham lam với $\varepsilon=0{,}05$ trên lượt riêng, nhiều hạt giống | — |
| 12 | C11 | Cấu hình của Mnih và cộng sự | bảng `Ký hiệu | Nghĩa | Giá trị` (Extended Data Table 1): $\gamma=0{,}99$; $N$: $10^6$ khung gần nhất; $\lvert B\rvert=32$; $N_{\mathrm{start}}=5\cdot10^4$ (chính sách đều ngẫu nhiên trước khi học); $F=4$ hành động; lặp mỗi hành động $4$ khung; $C=10^4$ bước tối ưu; $\varepsilon$ giảm tuyến tính $1\to0{,}1$ trong $10^6$ khung đầu; RMSProp, bước $0{,}00025$; một câu có nguồn: Mnih và cộng sự (2015, Methods) còn cắt sai số TD vào $[-1,1]$, bài này giữ hàm mất mát bình phương; một dòng có số: mỗi mẫu được rút trung bình $\lvert B\rvert/F=8$ lần; $50\cdot10^6$ khung cho khoảng $3{,}1\cdot10^6$ bước tối ưu và khoảng $312$ lần đồng bộ (tính lại, `kiem_so_nguon.py`) (trần 80, trang bảng) | bảng |
| 13 | C12 | Đánh giá: chi phí | mỗi bước môi trường: một lần tính xuôi trên một quan sát; mỗi bước tối ưu: tính xuôi mạng $\theta$ và mạng $\theta^-$ trên $\lvert B\rvert$ quan sát, một lần lan truyền ngược qua mạng $\theta$; bộ nhớ: hai bộ tham số và $N$ mẫu chuyển; một đầu ra mỗi hành động nên phép cực đại cần một lần tính xuôi, không phải $\lvert\mathcal A\rvert$ lần (Mnih và cộng sự 2015, Methods); chỉ nêu phép đếm, không số đo thời gian tự đặt | — |
| 14 | C13 | Đánh giá: kết quả có nguồn | 49 trò chơi, cùng kiến trúc và siêu tham số: hơn phương pháp học tăng cường tốt nhất trước đó ở 43 trò, đạt từ $75\%$ điểm người chơi chuyên nghiệp ở 29 trò (Mnih và cộng sự 2015, tr. 529–530); Montezuma's Revenge $0$ điểm; phép thử loại bỏ (Extended Data Table 3, năm trò, $10^7$ khung, điểm kiểm định cao nhất, một lần chạy mỗi tổ hợp): bảng bốn cột có/không bộ nhớ, có/không mạng mục tiêu, ví dụ Breakout $316{,}8$ / $240{,}7$ / $10{,}2$ / $3{,}2$; bỏ bộ nhớ hại hơn bỏ mạng mục tiêu ở 4/5 trò (Seaquest ngược lại); notebook: CartPole, bỏ bộ nhớ giảm $188{,}7$ bước (SE $59{,}9$) | bảng $5\times4$ |
| 15 | C14 | Đánh giá: phạm vi bảo đảm | Nhận xét 08.17: ba yếu tố của Định nghĩa 07.29 đều có trong DQN (bảng ba hàng: xấp xỉ hàm: mạng; bootstrap: $\max Q_{\theta^-}$; khác chính sách: hành vi ε-tham lam và dữ liệu cũ); Mệnh đề 08.16 ("Giả thiết:" mảnh hai trạng thái của Mệnh đề 07.28, mục tiêu dùng $w^-$ đồng bộ sau mỗi $C$ bước; "Kết luận:" mỗi chu kỳ nhân $w$ với $2\gamma-(2\gamma-1)(1-\alpha)^C>1$ khi $\gamma>\tfrac12$, $0<\alpha<1$); thế số $\gamma=\tfrac34$, $\alpha=\tfrac14$: $\tfrac32-\tfrac12(\tfrac34)^C$: $C=1$: $\tfrac98$; $C=2$: $\tfrac{39}{32}$; $C=10$: $\approx1{,}472$ | bảng $C$ / hệ số chu kỳ / không mạng mục tiêu $(\tfrac98)^C$ |
| 16 | C15 | Ý tưởng chứng minh: mạng mục tiêu trên mảnh hai trạng thái | ba bước: trong chu kỳ mục tiêu là hằng $2\gamma w^-$, nên $w_{n+1}-2\gamma w^-=(1-\alpha)(w_n-2\gamma w^-)$ (hồi quy có điểm dừng); sau $C$ bước $w_C=[2\gamma-(2\gamma-1)(1-\alpha)^C]\,w^-$; hệ số lớn hơn $1$ vì $(1-\alpha)^C<1$; so trên cùng số bước: $C=10$ cho $\approx1{,}472$, không mạng mục tiêu $(\tfrac98)^{10}\approx3{,}25$ | — |
| 17 | C16 | Câu hỏi: mạng mục tiêu có ngăn phân kỳ không | "Mảnh hai trạng thái, $\gamma=\tfrac34$, $\alpha=\tfrac14$, mạng mục tiêu với $C=10$. Sau nhiều chu kỳ, $w$:" Phương án hội tụ về $0$ (nghĩ mạng mục tiêu bỏ bộ ba bất ổn) / tăng nhanh hơn khi không có mạng mục tiêu (so hệ số chu kỳ $1{,}47$ với hệ số bước $\tfrac98$) / tăng không chặn, chậm hơn khi không có mạng mục tiêu / dao động quanh $0$; lời giải trên mặt trang: phương án ba, $1{,}47$ mỗi $10$ bước so với $3{,}25$ | — |
| 18 | C17 | Bài tập: DQN với một chuỗi lô khác | đề Bài tập 08.4 (chỉ đề) | — |

- **Câu vào:** "Cần mục tiêu đứng yên và mẫu không liền nhau." **Câu ra** (C17): "Một bước học chung cho mọi tọa độ gradient."
- **Câu hỏi:** C16, sau ý chính cuối (phạm vi bảo đảm). Hiểu lầm có nguồn: Sutton và Barto tr. in 264–265 (bộ ba bất ổn không do điều khiển hay xấp xỉ phi tuyến riêng gây ra) và Mnih và cộng sự (2013, tr. 6: "despite lacking any theoretical convergence guarantees"), deck nguồn tr. 28 ("replay memory và target network vẫn là thiết yếu", dễ đọc thành "đủ để ổn định").
- **Ví dụ của mạch** (NT23): DQN trên lượt 1 (C05 bước đầu, C08 bảng đủ, C09 kết quả). C02, C04 là thế số một dòng trên cùng dữ liệu.
- **Khái niệm** (GC-RL-23, NT-RL-19): bộ nhớ phát lại (đầy đủ, C01–C03; lệch dự kiến "gọn" của GC-RL-23 dòng 101, mục 8, KN 4), mạng mục tiêu và chu kỳ đồng bộ (gọn, C04), lô nhỏ (phụ, trong C01), cờ kết thúc và cờ cắt ngắn (phụ, C04, C10).
- **Ghi chú:** `## 3. DQN: bộ nhớ phát lại và mạng mục tiêu` (≈ 3 400 từ):
  - đoạn mở (≈ 80);
  - `### 3.1 Bộ nhớ phát lại` (≈ 750): Định nghĩa 08.8, Ví dụ 08.8 (ví dụ, phi ví dụ, liên hệ thực tế), Mệnh đề 08.9 có chứng minh;
  - `### 3.2 Mạng mục tiêu` (≈ 450): Định nghĩa 08.10, Ví dụ 08.9, Định nghĩa 08.11 (mẫu sáu thành phần, mục tiêu DQN);
  - `### 3.3 Thuật toán DQN` (≈ 800): Ví dụ 08.10 (một bước), Thuật toán 08.12, Ví dụ 08.11 (chạy tay), Hệ quả 08.13;
  - `### 3.4 Cài đặt` (≈ 450 + khối fold `replay_buffer`, `dqn_target`, `gradient_step_batch`, `dqn`; notebook: `ReplayBuffer`, `dqn_loss`, `train_dqn`): Nhận xét 08.14, Ví dụ 08.12 (hai nhịp với cấu hình Atari);
  - `### 3.5 Chi phí, kết quả thực nghiệm và phạm vi bảo đảm` (≈ 750): Nhận xét 08.15, Mệnh đề 08.16 có chứng minh, Nhận xét 08.17;
  - "Câu hỏi tự kiểm tra" (≈ 120).
- **Lấy từ** bản cũ: Định nghĩa 08.3 (755 → 300), Định nghĩa 08.4, 08.6, Ví dụ 08.7, 08.8 (669 + 258 + 674 → 300; ví dụ cắt ngắn sang Bài tập 08.4), §3 cũ (3 725 → 750; Ví dụ 08.11, Nhận xét 08.9 sang Đọc thêm), Thuật toán 08.13 và §4 vòng huấn luyện (1 924 → 800), tensor (948 → Đọc thêm), §6 cũ (2 992 → 750; Ví dụ 08.23 thành một câu, Ví dụ 08.24 thành Mệnh đề 08.16 với số mới).

### Mạch 4. Bộ tối ưu thích nghi (cải tiến 1, vòng rút gọn; mã `L08-D`, 8 trang)

Câu chuyện: trên lô $\{\tau_1,\tau_3\}$, gradient của hàm mất mát TD là $(-1;10)$, hai tọa độ lệch nhau mười lần, nên với một bước học chung, SGD đẩy $\theta_{\mathrm{nh}}$ đi $\tfrac52$ trong khi $\theta_{\mathrm{ch}}$ chỉ đi $\tfrac14$; RMSProp (bộ tối ưu của DQN gốc) và Adam (bộ tối ưu của notebook) chia bước theo độ lớn gradient của từng tọa độ, nên ở bước đầu hai tọa độ đi cùng một độ dài; bộ tối ưu đổi độ dài bước, không đổi mục tiêu, dữ liệu, lớp hàm hay dấu của bước, nên trên mảnh hai trạng thái $w$ vẫn tăng. Hàm mất mát giữ là bình phương (`note-for-author.md`); cắt sai số của Mnih và cộng sự chỉ có một câu ở C11 và D04 (mục 8, KN 12).

Trang tiêu đề `L08-D00`, `id="mach-4"`: "4." + h2 "Bộ tối ưu thích nghi" + `p.strand-keys strand-keys-list`, ba cụm:
- gradient các tọa độ lệch nhau nhiều lần trên cùng một lô
- RMSProp và Adam chia bước theo độ lớn gradient từng tọa độ
- đổi độ dài bước không bỏ được bộ ba bất ổn

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | D00 | (tiêu đề mạch) | như trên | `anchor-chain-l4.svg` |
| 2 | D01 | Một bước học cho hai tọa độ lệch mười lần | giới hạn có số (bước 9): lô $\{\tau_1,\tau_3\}$, $\theta=\theta^-=0$: $\delta=(1;-10)$, $g=\nabla L_B=-\tfrac12(2\cdot1;\,2\cdot(-10))=(-1;10)$; SGD $\alpha=\tfrac14$: bước $(\tfrac14;-\tfrac52)$; muốn $\theta_{\mathrm{ch}}$ đi xa hơn thì phải tăng $\alpha$, và $\theta_{\mathrm{nh}}$ đi xa gấp mười | hai mũi tên bước trên mặt phẳng $(\theta_{\mathrm{ch}},\theta_{\mathrm{nh}})$ |
| 3 | D02 | SGD, RMSProp và Adam | Định nghĩa 08.18 (phụ tầng, một trang): bảng `Bộ tối ưu | Đại lượng giữ | Bước` cho SGD ($\theta\leftarrow\theta-\alpha g$), RMSProp ($v\leftarrow\rho v+(1-\rho)g^2$, $\theta\leftarrow\theta-\alpha g/(\sqrt v+\epsilon_{\mathrm{opt}})$), Adam ($m$, $v$, hiệu chỉnh lệch $\hat m=m/(1-\beta_1^{k_{\mathrm{opt}}})$, $\hat v=v/(1-\beta_2^{k_{\mathrm{opt}}})$, $\theta\leftarrow\theta-\alpha\hat m/(\sqrt{\hat v}+\epsilon_{\mathrm{opt}})$); phép toán theo từng tọa độ; $g=\nabla L_B$; dòng đổi trong Thuật toán 08.12: `BƯỚC-GRADIENT` gọi bộ tối ưu thay cho $\theta\leftarrow\theta-\alpha g$ | bảng |
| 4 | D03 | Một bước của ba bộ tối ưu | cùng lô, $\alpha=\tfrac14$; bảng `Bộ tối ưu | Bước $(\Delta\theta_{\mathrm{ch}};\Delta\theta_{\mathrm{nh}})$`: SGD $(\tfrac14;-\tfrac52)$; RMSProp $\rho=\tfrac34$, $v=(\tfrac14;25)$: $(\tfrac12;-\tfrac12)$; Adam bước đầu: $\hat m=g$, $\hat v=g^2$, $(\tfrac14;-\tfrac14)$, tức $\alpha$ nhân dấu (bỏ qua $\epsilon_{\mathrm{opt}}$); dòng kết quả: hai bộ tối ưu thích nghi cho hai tọa độ bước cùng độ dài dù gradient lệch mười lần | — |
| 5 | D04 | Cài đặt | không mã: Mnih và cộng sự (2015): RMSProp, bước $0{,}00025$, hệ số $0{,}95$, chặn dưới bình phương gradient $0{,}01$; một câu có nguồn: Mnih và cộng sự (2015, Methods) còn cắt sai số TD vào $[-1,1]$, bài này giữ hàm mất mát bình phương; notebook: Adam, bước $10^{-3}$ (CartPole), hàm mất mát bình phương; hàm mất mát Huber (`smooth_l1_loss`, notebook ô 27) là một lựa chọn thực hành khác | — |
| 6 | D05 | Đánh giá: điều bộ tối ưu không đổi | bảng `Yếu tố của bộ ba | Có trong DQN với RMSProp hay Adam`: cả ba còn nguyên; trên mảnh hai trạng thái ($\gamma=\tfrac34$, $\alpha=\tfrac14$): $\delta=\tfrac12w>0$ khi $w>0$, bước theo $w$ của cả ba bộ tối ưu cùng dấu với $\delta$, nên $w$ tăng ở mọi bước; không có nguồn nói bộ tối ưu thích nghi bảo đảm hội tụ của DQN | — |
| 7 | D06 | Câu hỏi: gradient gấp đôi thì bước Adam đầu tiên ra sao | "Cùng lô nhưng gradient $g=(-2;20)$. Bước đầu của Adam với $\alpha=\tfrac14$ là?" Phương án $(\tfrac12;-5)$ (nghĩ bước tỉ lệ gradient như SGD) / $(\tfrac18;-\tfrac18)$ / $(\tfrac14;-\tfrac14)$ / $(\tfrac14;-\tfrac52)$; lời giải trên mặt trang: $(\tfrac14;-\tfrac14)$, vì $\hat m/\sqrt{\hat v}=g/\lvert g\rvert$ ở bước đầu | — |
| 8 | D07 | Bài tập: hiệu chỉnh lệch của Adam | đề Bài tập 08.5 (chỉ đề) | — |

- **Câu vào:** "Một bước học chung cho mọi tọa độ gradient." **Câu ra** (D07): "Bước đã ổn hơn; đầu vào một khung còn thiếu vận tốc."
- **Câu hỏi:** D06. Hiểu lầm có nguồn: deck nguồn tr. 23–24 trình bày SGD với bước tỉ lệ gradient trước RMSProp, Adam; phương án $(\tfrac12;-5)$ chuyển tính chất đó sang Adam.
- **Ví dụ của mạch** (NT23): một bước của ba bộ tối ưu trên lô $\{\tau_1,\tau_3\}$ (D01 dữ liệu và SGD, D03 bảng đủ).
- **Khái niệm:** RMSProp, Adam (phụ, D02–D03; công thức trong ghi chú, không có bộ ba ví dụ–phi ví dụ–liên hệ).
- **Ghi chú:** `## 4. Bộ tối ưu thích nghi` (≈ 800 từ): đoạn mở (≈ 60); `### 4.1 SGD, RMSProp và Adam` (≈ 450): Ví dụ 08.13 (ba bộ tối ưu), Định nghĩa 08.18; `### 4.2 Điều bộ tối ưu không đổi` (≈ 200): Nhận xét 08.19 (một câu về cắt sai số của Mnih và cộng sự, có nguồn; Huber là lựa chọn thực hành khác); "Câu hỏi tự kiểm tra" (≈ 90). Hiệu chỉnh lệch của Adam, so sánh bốn bộ tối ưu, cắt sai số và hàm mất mát Huber: Đọc thêm.
- **Lấy từ** bản cũ: §5 (2 058 → 650 + Đọc thêm 600).

### Mạch 5. Tiền xử lý quan sát Atari (cải tiến 2, vòng rút gọn, bài tổng hợp; mã `L08-E`, 9 trang)

Câu chuyện: mục tiêu của DQN viết theo $O_{t+1}$ nên cần quan sát đủ Markov; một khung Atari cho vị trí quả bóng mà không cho hướng bay, nên hai trạng thái có giá trị khác nhau cho cùng một ảnh; chồng bốn khung gần nhất thêm thông tin vận tốc; Mnih và cộng sự (2015) còn lấy cực đại hai khung liền để bỏ nhấp nháy, lấy kênh độ sáng, thu về $84\times84$, lặp mỗi hành động bốn khung và cắt phần thưởng theo dấu; cắt phần thưởng cho phép một bước học cho mọi trò, nhưng đổi bài toán: trên xe đua, hai hành động ở Mát thành ngang giá trị.

Trang tiêu đề `L08-E00`, `id="mach-5"`: "5." + h2 "Tiền xử lý quan sát Atari" + `p.strand-keys strand-keys-list`, bốn cụm:
- một khung ảnh không cho vận tốc nên không Markov
- chồng bốn khung gần nhất thêm thông tin chuyển động
- tiền xử lý của DQN: cực đại hai khung, độ sáng, $84\times84$
- cắt phần thưởng theo dấu đổi chính sách tối ưu có thể đạt

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | E00 | (tiêu đề mạch) | như trên | `anchor-chain-l5.svg` |
| 2 | E01 | Một khung không cho hướng bay | giới hạn (bước 9): Ví dụ 08.14 (quả bóng): hai trạng thái, bóng ở cùng ô, bay lên hay bay xuống, cùng một khung; mạng nhận một khung trả cùng $\mathbf q_\theta(o)$ cho cả hai; mục tiêu theo $O_{t+1}$ khi đó không là mục tiêu Q-learning của một MDP (Nhận xét 08.21) | hai khung giống nhau, mũi tên hướng khác nhau |
| 3 | E02 | Chồng khung hình | Định nghĩa 08.20 (gọn): $\varphi_t=(x_{t-m+1},\dots,x_t)$, $m=4$; ví dụ: hai khung liền cho hướng bay của quả bóng; ví dụ 2 khác ở đặc điểm không thiết yếu: $m=3$ hay $5$ cho kết quả tương tự (Mnih và cộng sự 2015, Methods); phi ví dụ NT-RL-20: "Trung bình bốn khung là một ảnh. Ảnh đó mất thứ tự thời gian, nên bóng bay lên và bay xuống lại cho cùng đầu vào"; liên hệ thực tế: đầu vào $84\times84\times4$ của DQN | bốn khung chồng, mũi tên thời gian |
| 4 | E03 | Tiền xử lý của DQN | bảng `Bước | Việc | Lý do`: cực đại theo điểm ảnh của khung hiện tại và khung trước (nhấp nháy); kênh độ sáng $Y$; thu về $84\times84$; chồng $m=4$; lặp mỗi hành động $4$ khung; tối đa $30$ hành động "không làm gì" ở đầu lượt khi đánh giá; một dòng tensor: lô $[32,4,84,84]$, đầu ra $[32,\lvert\mathcal A\rvert]$, phép chọn cho $[32]$ (Mnih và cộng sự 2015, Methods; Extended Data Table 1) | bảng |
| 5 | E04 | Cắt phần thưởng trên xe đua | phần thưởng $1,2,-10$ cắt thành $1,1,-1$; $q_*$ gốc $(\tfrac{11}4;\tfrac72;\tfrac52;-10)$; $q_*$ sau cắt $(2;2;2;-1)$: ở Mát hai hành động ngang giá trị, chênh lệch $\tfrac34$ mất; tính: $v(\mathrm M)=1+\tfrac12v(\mathrm M)=2$, $v(\mathrm N)=1+\tfrac14(2+v(\mathrm N))=2$; dòng kết quả: cắt phần thưởng đổi bài toán, không chỉ đổi thang đo (Mnih và cộng sự 2015, Methods: "could affect the performance… since it cannot differentiate between rewards of different magnitude") | bảng hai hàng |
| 6 | E05 | Đánh giá: điều tiền xử lý không bảo đảm | chồng khung không xóa hết quan sát một phần, chỉ làm nhiều trò "gần Markov hơn" (Sutton và Barto tr. in 438); trạng thái của Mnih và cộng sự là cả dãy lịch sử, $\varphi$ là biểu diễn độ dài cố định; kết thúc lượt khi mất một mạng trong huấn luyện đổi cờ $Z$; Montezuma's Revenge $0$ điểm: tiền xử lý không giúp khám phá | — |
| 7 | E06 | Câu hỏi: vì sao chồng khung mà không lấy trung bình | "Để mạng phân biệt bóng bay lên với bay xuống, đầu vào nào đủ?" Phương án một khung độ phân giải cao hơn (nghĩ thiếu chi tiết ảnh) / trung bình bốn khung / bốn khung chồng theo thứ tự / một khung cùng phần thưởng; lời giải trên mặt trang: phương án ba | — |
| 8 | E07 | Bài tập tổng hợp: một bước DQN có cắt phần thưởng | đề trên mặt trang: lô $\{(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{nh},-10,\mathrm Q)\}$ rút từ bộ nhớ, $\theta=\theta^-=(\tfrac58;\tfrac{33}{32})$, $\gamma=\tfrac12$, $\alpha=\tfrac14$, phần thưởng cắt theo dấu, hàm mất mát bình phương, SGD; (a) mục tiêu, (b) sai số, (c) $\theta$ mới, (d) hành động tham lam ở Nóng, so với C02 | — |
| 9 | E08 | Bài tập tổng hợp: lời giải | mỗi dòng một bước: $y_1=1+\tfrac12\max(\tfrac54;\tfrac{33}{16})=\tfrac{65}{32}$, $q_1=\tfrac{33}{32}$, $\delta_1=1$; $y_2=-1$, $q_2=\tfrac{33}{16}$, $\delta_2=-\tfrac{49}{16}$; $\theta_{\mathrm{nh}}=\tfrac{33}{32}+\tfrac18(1\cdot1-\tfrac{49}{16}\cdot2)=\tfrac{25}{64}$, $\theta_{\mathrm{ch}}=\tfrac58$; ở Nóng: $Q_\theta(2,\mathrm{nh})=\tfrac{25}{32}<\tfrac54$, tham lam về "chậm"; so với C02 (phần thưởng gốc, $\theta_{\mathrm{nh}}=-\tfrac{111}{64}$): cắt phần thưởng làm bước kéo xuống ngắn hơn ($-\tfrac{41}{64}$ thay cho $-\tfrac{177}{64}$), vẫn sửa được hành động ở Nóng; kết luận một câu | — |

- **Câu vào:** "Bước đã ổn hơn; đầu vào một khung còn thiếu vận tốc." **Câu ra** (E08): "DQN đủ cải tiến vẫn chỉ có bằng chứng thực nghiệm."
- **Câu hỏi:** E06. Hiểu lầm có nguồn: Mnih và cộng sự (2013, tr. 2; 2015, Methods) nêu một khung là quan sát một phần; phương án "độ phân giải cao hơn" ứng với cách hiểu thiếu thông tin ảnh thay cho thiếu thông tin thời gian.
- **Ví dụ của mạch** (NT23): cắt phần thưởng trên xe đua (E04); bài tổng hợp E07–E08 dùng lại dữ liệu C02. Quả bóng (E01–E02) là ví dụ khái niệm, không tính tay.
- **Khái niệm:** chồng khung hình (gọn, E01–E02); cắt phần thưởng, bỏ khung (phụ, E03–E04).
- **Ghi chú:** `## 5. Tiền xử lý quan sát Atari` (≈ 800 từ): đoạn mở (≈ 50); `### 5.1 Chồng khung hình` (≈ 400): Ví dụ 08.14, Định nghĩa 08.20, Nhận xét 08.21 (Markov theo quan sát, tiền xử lý của Mnih và cộng sự); `### 5.2 Cắt phần thưởng` (≈ 250): Ví dụ 08.15; "Câu hỏi tự kiểm tra" (≈ 100).
- **Lấy từ** bản cũ: Ví dụ 08.2, Nhận xét 08.2, Ví dụ 08.4 (322 + 518 → 400; sửa câu "phần thưởng: thay đổi điểm số tức thời" và "ảnh xám" theo Mnih và cộng sự 2015).

### Mạch 6. Tổng kết (NT15; mã `L08-F`, 7 trang)

Trang tiêu đề `L08-F00`, `id="mach-6"`: "6." + h2 "Tổng kết" + `p.strand-keys strand-keys-list`, ba cụm: "kết quả và giả thiết của bài" · "trả lời vấn đề trung tâm" · "bài tập và tài liệu". Không khái niệm mới.

| # | Mã | Tiêu đề | Nội dung chính | Hình |
|---|---|---|---|---|
| 1 | F00 | (tiêu đề mạch) | như trên | `anchor-chain-l6.svg` (thêm dòng giới hạn dưới mỗi khối) |
| 2 | F01 | Kết quả chính | bảng `Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán`: Hệ quả 08.3, Mệnh đề 08.5, Mệnh đề 08.9, Hệ quả 08.13, Mệnh đề 08.16 (trần 80) | — |
| 3 | F02 | Các phương pháp của bài | bảng `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Giới hạn`: Q-learning trực tuyến với mạng; DQN; DQN với RMSProp hay Adam; DQN với tiền xử lý; cột "Giới hạn" dòng cuối: phép cực đại trong mục tiêu chệch dương (một câu, không định nghĩa, nối Bài 09) | — |
| 4 | F03 | Vấn đề trung tâm | trả lời có điều kiện câu hỏi 1.1 cho cả bài: mạng Q thay bảng và đặc trưng tay; ổn định hơn nhờ bộ nhớ phát lại (phá chuỗi liền nhau, dùng lại dữ liệu cũ hợp lệ vì Mệnh đề 08.9) và mạng mục tiêu (mục tiêu cố định trong chu kỳ); RMSProp, Adam, chồng khung làm bước và đầu vào tốt hơn; không có bảo đảm hội tụ: bằng chứng là 49 trò chơi và phép thử loại bỏ | — |
| 5 | F04 | Câu hỏi tự kiểm tra | "Câu hỏi: trả lời và nêu kết quả đã dùng." 3 câu: DQN với $N=1$, $\lvert B\rvert=1$, $C=1$ là thuật toán nào (Hệ quả 08.13); vì sao không cần tỉ số lấy mẫu quan trọng (Mệnh đề 08.9); mạng mục tiêu có ngăn phân kỳ trên mảnh hai trạng thái không (Mệnh đề 08.16) | — |
| 6 | F05 | Bài tập về nhà | bảng `Mục | Bài tập`: mỗi bài của `exercises.md` (mục 7) đặt ở mạch cấp kiến thức cuối cùng nó cần; dòng "Ghi chú bài giảng · Bài tập" | — |
| 7 | F06 | Tài liệu tham khảo | Mnih và cộng sự (2013, 2015); Sutton và Barto (2018) §9.7, §11.3, §16.5; notebook; một dòng nối Bài 09: "Bài 09: giảm chệch của phép cực đại và các biến thể của DQN." | — |

- **Câu vào:** "DQN đủ cải tiến vẫn chỉ có bằng chứng thực nghiệm." **Câu ra:** dòng nối Bài 09 ở F06.
- **Ghi chú:** "Tóm tắt chương" (≈ 450: sáu gạch đầu dòng có công thức và số), "Câu hỏi ôn tập cuối chương" (≈ 200, đáp án thu gọn), "Bài tập củng cố" (≈ 900, mục 7), "Tài liệu tham khảo" (≈ 150), "Hướng dẫn đọc thêm" (≈ 150). Bài tổng hợp có lời giải của deck (E07–E08) là Bài tập 08.6 của ghi chú.

### Tổng số trang

| Mạch | Mã | Trang | Thuật toán | Vòng |
|---|---|---:|---|---|
| 1 Mở đầu | L08-A | 10 | — | — |
| 2 Mạng Q và hai nguồn bất ổn | L08-B | 16 | Q-learning trực tuyến với mạng (cách làm thô) | rút gọn |
| 3 DQN | L08-C | 22 | DQN | đủ (bước 5–8) |
| 4 Bộ tối ưu thích nghi | L08-D | 8 | `BƯỚC-GRADIENT` gọi bộ tối ưu | rút gọn |
| 5 Tiền xử lý Atari | L08-E | 9 | — (ánh xạ $\varphi$) | rút gọn |
| 6 Tổng kết | L08-F | 7 | — | — |
| **Tổng** | | **72** | | |

**Đồng bộ với deck cuối (2026-12-31).** Bảng trên ghi số trang của deck cuối `lecture-08-deep-q-learning.html` (commit `ea05aec`): 72 trang, đúng trần 72 (NT-RL-14). Dàn ý G1 dự kiến 66 trang (mạch 2: 14, mạch 3: 18); storyboard thêm hai trang ở mạch 2 và bốn trang ở mạch 3 (storyboard mục 7). Các bảng từng mạch dưới đây giữ mã dàn ý G1; ánh xạ sang mã trang ở storyboard mục 7.1. Thời lượng (120 phút, storyboard mục 6): mạch 1 ≈ 12, mạch 2 ≈ 27, mạch 3 ≈ 42, mạch 4 ≈ 13, mạch 5 ≈ 15, mạch 6 ≈ 11. Mật độ: các trang bảng A09, C11, C13, D02, D03, E03, F01, F02 dùng trần 80; mọi trang khác trần 40 (hình 30); trung vị nhắm ≤ 30. Không mạch nào cần tách thêm trang nếu D02 giữ dạng bảng.

### Bảng khái niệm (GC-RL-23, NT-RL-19)

| Khái niệm | Tầng | Trang | Ví dụ | Phi ví dụ | Quan hệ | Liên hệ thực tế |
|---|---|---|---|---|---|---|
| mạng Q | đầy đủ | B01–B03 (nhu cầu A06–A07) | hai nơ-ron ẩn cho đúng $q_*$; mạng nhận $(o,a)$ | mạng giá trị trạng thái $\hat v(o)$ một đầu ra | trường hợp riêng: tuyến tính (Bài 07), bảng | mạng tích chập của DQN, 4–18 đầu ra |
| bộ nhớ phát lại | đầy đủ | C01–C03 (nhu cầu B10) | $N=4$, sáu lô hai mẫu; $N=6$ ghi đè | lô $\lvert B\rvert$ chuyển mới nhất theo thứ tự | trường hợp riêng $N=1$; Mệnh đề 08.9 | $10^6$ khung, Mnih và cộng sự (2015) |
| hàm mất mát TD với mục tiêu dừng gradient | gọn | B04–B05 | $\tau_2$: hướng $(0;\tfrac{17}8)$ | gradient đầy đủ $(-\tfrac{17}8;\tfrac{17}8)$ | mức hai của bán gradient (Định nghĩa 07.14); Mệnh đề 08.5 | `detach`, `no_grad` (notebook) |
| mạng mục tiêu và chu kỳ đồng bộ $C$ | gọn | C04 | $\theta^-=0$ cố định: $\delta$ từ $2$ xuống $\tfrac32$ | $C=1$: mục tiêu đổi mỗi bước | trường hợp riêng $C=1$ là không có mạng mục tiêu | $C=10^4$ |
| chồng khung hình | gọn | E01–E02 | bốn khung, $m=3$ hay $5$ | trung bình bốn khung | Markov theo quan sát (Nhận xét 08.21) | $84\times84\times4$ |
| lô nhỏ | phụ | C01 | — | — | — | — |
| phép chọn theo hành động | phụ | B05, C10 | — | — | — | `gather` |
| cờ kết thúc, cờ cắt ngắn | phụ | C04, C10 | — | — | — | `terminated`, `truncated` |
| RMSProp, Adam | phụ | D02–D03 | — | — | — | — |
| cắt phần thưởng, lặp hành động | phụ | E03–E04 | — | — | — | — |

Hai khái niệm đầy đủ, ba gọn: trong giới hạn "đầy đủ ≤ 4" của GC-RL-23. Bộ nhớ phát lại lên "đầy đủ" thay cho "gọn" như GC-RL-23 dòng 101 dự kiến (mục 8, KN 4).

## 3. Ví dụ chung

**Chọn: xe đua với quan sát mức nóng** (Ví dụ 07.2 của Bài 07). Lý do: số nhỏ, tính tay được bằng phân số; nối thẳng Ví dụ 07.17 (Q-learning bán gradient, hai lượt); có sẵn giới hạn của đặc trưng tay (Ví dụ 07.13) làm nhu cầu cho mạng Q; có một chuyển kết thúc với phần thưởng lớn ($-10$) để thấy mục tiêu di động, sai số lớn và cắt phần thưởng. Vai b (`phan-tich-nguon.md` mục 9) đề xuất cùng ví dụ, cùng tham số. Các số của hàm mất mát Huber và cắt sai số (lô $t=4$, chỉ cắt ở bước đó: sai số cắt $(1;-1)$, $\theta_{\mathrm{nh}}=\tfrac{11}{32}$ thay cho $-\tfrac{129}{64}$; cắt ở mọi cập nhật của DQN trong Ví dụ 08.11: $\theta=(\tfrac38;\tfrac18)$ (Q-learning trực tuyến cắt ở mọi bước của lượt 1: $(\tfrac12;0)$); $\ell_1(-\tfrac{175}{16})=\tfrac{167}{16}$; cách làm thô $t=3$: $\tfrac{17}{32}$ thay cho $-5$) chỉ còn ở Đọc thêm (KN 12). Ví dụ thứ hai chỉ ở mức kết quả: CartPole của notebook (Tình huống 08.1). Quả bóng Atari (Ví dụ 08.14) là ví dụ khái niệm, không tính tay. KN 2.

**Dữ liệu** (nhắc lại trong mọi khối ví dụ, GC-RL-5):
- trạng thái Mát (M), Nóng (N), Quá nhiệt (Q, kết thúc); hành động chậm (ch), nhanh (nh); động lực: Mát–chậm → Mát, $+1$; Mát–nhanh → Mát hay Nóng, mỗi bên $\tfrac12$, $+2$; Nóng–chậm → Mát hay Nóng, mỗi bên $\tfrac12$, $+1$; Nóng–nhanh → Quá nhiệt, $-10$;
- $\gamma=\tfrac12$, $\alpha=\tfrac14$; $q_*=(\tfrac{11}4;\tfrac72;\tfrac52;-10)$ theo thứ tự $(\mathrm M,\mathrm{ch})$, $(\mathrm M,\mathrm{nh})$, $(\mathrm N,\mathrm{ch})$, $(\mathrm N,\mathrm{nh})$; $\pi_*$: nhanh ở Mát, chậm ở Nóng;
- quan sát $o(\mathrm M)=1$, $o(\mathrm N)=2$ (là $x(s)$ của Ví dụ 07.13; ở Quá nhiệt không cần quan sát vì $Z=1$);
- mạng dùng để chạy tay: mạng không tầng ẩn $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$, $\theta_0=(0;0)$ (Hệ quả 08.3; trùng $\hat q(s,a,w)$ của Bài 07 với $w=\theta$). Lý do không chạy tay mạng có tầng ẩn: thêm tích của hai tham số ở mỗi bước, phân số lớn nhanh; một bước với một nơ-ron ẩn (vai b mục 9F: $v=\tfrac{81}{64}$ sau bước $t=2$) chỉ ở Đọc thêm hay bài tập, để thấy một cập nhật đổi giá trị của cả hai hành động. KN 2;
- mạng ví dụ khái niệm (không học): hai nơ-ron ẩn ReLU $h(o)=(\max(0;2-o);\max(0;o-1))$, tầng ra $v_{\mathrm{ch}}=(\tfrac{11}4;\tfrac52)$, $v_{\mathrm{nh}}=(\tfrac72;-10)$, cho đúng $q_*$;
- lượt 1: $\tau_0=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$, $\tau_2=(\mathrm M,\mathrm{nh},2,\mathrm N)$, $\tau_3=(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ với $Z=1$; lượt 2: $(\mathrm M,\mathrm{ch},1,\mathrm M)$, $(\mathrm M,\mathrm{nh},2,\mathrm N)$, $(\mathrm N,\mathrm{nh},-10,\mathrm Q)$ (đúng hai lượt của Ví dụ 07.2, 07.17);
- quy ước bước: $L_B(\theta)=\tfrac1{2\lvert B\rvert}\sum_{i\in B}(\operatorname{sg}(y_i)-q_i)^2$, $\theta\leftarrow\theta-\alpha\nabla L_B=\theta+\tfrac{\alpha}{\lvert B\rvert}\sum_i\delta_i\nabla q_i$, $\nabla q_i=o_i\,e_{A_i}$ (KN 5).

**Bảng số** (mọi số tính bằng phân số đúng trong `g1a/xe_dua8.py`, `dqn8.py`, `them8.py`; vai b kiểm độc lập trong `vi_du_chung.py`; G1c dựng lại ở thư mục riêng):

| Dùng ở | Phép tính | Kết quả |
|---|---|---|
| B04, Ví dụ 08.4 | một bước trên $\tau_0$ từ $\theta=0$ | $y=2$, $\delta=2$, $\theta=(0;\tfrac12)$ |
| B05 | $\tau_2$ tại $\theta=(\tfrac58;\tfrac12)$ | $y=\tfrac{21}8$, $\delta=\tfrac{17}8$; bán gradient $(0;\tfrac{17}8)$; gradient đầy đủ $(-\tfrac{17}8;\tfrac{17}8)$ |
| B08, Ví dụ 08.5 | Q-learning trực tuyến, lượt 1 | $y=(2;\tfrac54;\tfrac{21}8;-10)$, $\delta=(2;\tfrac54;\tfrac{17}8;-\tfrac{193}{16})$, $\theta$: $(0;\tfrac12)$, $(\tfrac58;\tfrac12)$, $(\tfrac58;\tfrac{33}{32})$, $(\tfrac58;-5)$ |
| bài tập 08.2 | lượt 2 | $y=(\tfrac{21}{16};\tfrac{179}{64};-10)$, $\delta=(\tfrac{11}{16};\tfrac{499}{64};-\tfrac{499}{128})$, $\theta$ cuối $(\tfrac{51}{64};-5)$ (Ví dụ 07.17) |
| B08 cột phụ | mục tiêu của $(\mathrm M,\mathrm{nh},2,\mathrm N)$ theo $\theta$ trước mỗi bước | $2,\tfrac52,\tfrac{21}8,\tfrac{97}{32}$ |
| B09, Ví dụ 08.6 | lặp $\tau_0$ từ $0$, mục tiêu theo $\theta$ | $y=2,\tfrac52,3$; $\delta=2,2,2$; $\theta_{\mathrm{nh}}=\tfrac12,1,\tfrac32$ |
| C04, Ví dụ 08.9 | lặp $\tau_0$, $\theta^-=0$ cố định | $y=2,2,2$; $\delta=2,\tfrac32,\tfrac98$; $\theta_{\mathrm{nh}}=\tfrac12,\tfrac78,\tfrac{37}{32}$; $\theta_{\mathrm{nh}}-2$ nhân $\tfrac34$ |
| B10, Ví dụ 08.7 | $(\mathrm M,\mathrm{nh},2,\mathrm M)$ lặp từ $(\tfrac58;-5)$ | với $n\le6$: $\theta_{\mathrm{nh}}^{(n)}=\tfrac{37}{16}-\tfrac{117}{16}(\tfrac34)^n$ (công thức hết đúng sau $n=6$, vì phép cực đại ở Mát chuyển sang $\theta_{\mathrm{nh}}$): $-\tfrac{203}{64}$, $-\tfrac{461}{256}$, $-\tfrac{791}{1024}$, …; $n=6$: $\approx1{,}011>\tfrac58$, tham lam ở Nóng thành "nhanh"; giới hạn $4$ |
| C01, Ví dụ 08.8 | bộ đệm $N=4$ sau lượt 1 | $\{\tau_0,\dots,\tau_3\}$, $6$ lô hai mẫu khác nhau, mỗi lô $\tfrac16$ |
| C02 | một bước, $\theta=\theta^-=(\tfrac58;\tfrac{33}{32})$ | lô trộn $\{(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{nh},-10,\mathrm Q)\}$: $\delta=(2;-\tfrac{193}{16})$, $\theta=(\tfrac58;-\tfrac{111}{64})$; lô liền nhau $\{(\mathrm M,\mathrm{nh},2,\mathrm N),(\mathrm N,\mathrm{ch},1,\mathrm M)\}$: $\delta=(2;\tfrac{17}{64})$, $\theta=(\tfrac{177}{256};\tfrac{41}{32})$ |
| C05, Ví dụ 08.10 | lô $\{\tau_0,\tau_1\}$, $\theta=\theta^-=0$ | $y=(2;1)$, $\delta=(2;1)$, $\theta=(\tfrac14;\tfrac14)$ |
| C08, Ví dụ 08.11 | DQN lượt 1, $N=4$, $\lvert B\rvert=2$, $N_{\mathrm{start}}=2$, $F=1$, $C=2$; lô rút được $(\tau_0,\tau_1)$, $(\tau_1,\tau_2)$, $(\tau_0,\tau_3)$ | $t=2$: $(\tfrac14;\tfrac14)$, $k_{\mathrm{opt}}=1$; $t=3$: $y=(1;2)$, $q=(\tfrac12;\tfrac14)$, $\delta=(\tfrac12;\tfrac74)$, $(\tfrac38;\tfrac{15}{32})$, $k_{\mathrm{opt}}=2$, đồng bộ; $t=4$: $y=(\tfrac{79}{32};-10)$, $q=(\tfrac{15}{32};\tfrac{15}{16})$, $\delta=(2;-\tfrac{175}{16})$, $(\tfrac38;-\tfrac{129}{64})$, $k_{\mathrm{opt}}=3$ |
| bài tập 08.4 | cùng DQN, lô rút được $(\tau_0,\tau_1)$, $(\tau_0,\tau_2)$, $(\tau_0,\tau_3)$ | $\theta$ cuối $(\tfrac14;-\tfrac{61}{32})$ |
| C09, Hệ quả 08.13 | DQN, $N=1$, $\lvert B\rvert=1$, $N_{\mathrm{start}}=1$, $F=1$, $C=1$ | lượt 1: $(\tfrac58;-5)$; lượt 2: $(\tfrac{51}{64};-5)$ |
| C14–C15, Mệnh đề 08.16 | mảnh hai trạng thái, $\gamma=\tfrac34$, $\alpha=\tfrac14$ | hệ số chu kỳ $\tfrac32-\tfrac12(\tfrac34)^C$: $C=1$: $\tfrac98$; $C=2$: $\tfrac{39}{32}$; $C=3$: $\tfrac{165}{128}$; $C=4$: $\tfrac{687}{512}$; $C=10$: $\approx1{,}472$ (so với $(\tfrac98)^{10}\approx3{,}247$); kiểm lặp $C=4$, tám bước: $w_8=(\tfrac{687}{512})^2$ |
| D01, D03, Ví dụ 08.13 | lô $\{\tau_1,\tau_3\}$, $\theta=0$, $g=(-1;10)$ | SGD $(\tfrac14;-\tfrac52)$; RMSProp $\rho=\tfrac34$: $(\tfrac12;-\tfrac12)$; Adam bước đầu $(\tfrac14;-\tfrac14)$ (bỏ qua $\epsilon_{\mathrm{opt}}$); D06: $g=(-2;20)$ cho cùng bước Adam |
| E04, Ví dụ 08.15 | cắt phần thưởng $(1,2,-10)\to(1,1,-1)$ | $q_*=(2;2;2;-1)$; ở Mát hai hành động ngang giá trị |
| E07–E08, Bài tập 08.6 | lô trộn, phần thưởng cắt, bình phương, $\theta=\theta^-=(\tfrac58;\tfrac{33}{32})$ | $y=(\tfrac{65}{32};-1)$, $\delta=(1;-\tfrac{49}{16})$, $\theta=(\tfrac58;\tfrac{25}{64})$; tham lam ở Nóng về "chậm" |

Lưu ý khi viết: (a) ở Nóng $\alpha\,o^2=1$, nên một bước bình phương trên một mẫu ở Nóng đặt $Q_\theta(2,a)$ đúng bằng mục tiêu (Bài 07 đã nêu); vì vậy bước $t=3$ của cách làm thô đưa $Q_\theta(2,\mathrm{nh})$ về đúng $-10$, và phải nói ra để sinh viên không tổng quát hóa; (b) quỹ đạo của B10 ($(\mathrm M,\mathrm{nh},2,\mathrm M)$ sáu lần liền) có xác suất dương theo động lực ($(\tfrac12)^6$ nhân xác suất chọn "nhanh"), không phải dữ liệu bịa; nói rõ điều đó; (c) vai b có thêm ví dụ vòng Mát–nhanh–Nóng–chậm lặp bốn lần (mục 9B, B''), cho thấy mạng mục tiêu một mình không sửa được dữ liệu tương quan ($C=2$: $\theta=(\tfrac78;2)$ sau tám bước); dùng làm một câu ở C14 hay Bài tập 08.3, không thêm trang.

## 4. Kế hoạch cắt chữ (GC-RL-4, GC30)

Ghi chú cũ: $28\,052$ từ `prose` (`count_note_words.py`: raw $32\,509$, main $28\,052$, Đọc thêm $0$); đếm từng mục bằng `g1a/section_words.py`. Đích: thân $\approx12\,300$ (khoảng $9\,500$–$13\,000$, trần $16\,000$); Đọc thêm $\approx3\,100$ (trần $4\,000$, khối `<!-- note-collapsed -->`, GC-RL-21). Cắt $\approx15\,750$ từ thân: $\approx3\,100$ sang Đọc thêm, $\approx12\,650$ cắt hẳn hay nén.

| Mục mới | Lấy từ mục cũ (prose cũ) | Từ đích | Việc |
|---|---|---:|---|
| tiêu đề, mở đầu, mục tiêu | tiêu đề 131, Mục tiêu 219 | 350 | viết lại theo 1.1–1.3; bảy mục tiêu ghi chú |
| Tiên quyết | 549 | 450 | nhóm: MDP và Q-learning (Bài 06), xấp xỉ hàm (Bài 07), bộ ba bất ổn (Bài 07), học máy (mạng, lan truyền ngược); "Câu hỏi ôn nhanh." |
| Bảng ký hiệu | 573 | 300 | một nghĩa mỗi chữ; $\lvert B\rvert$ cỡ lô, $b$ hành vi, $\alpha$ bước học, $k_{\mathrm{opt}}$ bước tối ưu, $\varepsilon$ khám phá, $\epsilon_{\mathrm{opt}}$ ổn định số; bỏ $\eta$, $\mu$, $\epsilon_{\mathrm{exp}}$ |
| §1 Từ đặc trưng chọn tay đến mạng Q | §1 cũ 419, "Giới hạn bảng" 488, "Atari 4 khung" 322 | 900 | Ví dụ 08.1 (Atari) giữ gọn; Ví dụ 08.1 cũ (Lunar Lander) bỏ; thêm Ví dụ 08.2 (xe đua), Định nghĩa 08.1, ứng dụng |
| §2.1 Mạng Q | "Mạng giá trị hành động" 791 | 750 | Định nghĩa 08.2 thêm thuộc tính có nhãn; Ví dụ 08.3 thay bằng mạng hai nơ-ron ẩn; thêm Hệ quả 08.3 |
| §2.2 Hàm mất mát TD, dừng gradient | "Hàm mất mát" 843, "Phép chọn + dừng gradient" 879 | 650 | gộp Định nghĩa 08.10, 08.12 cũ thành Định nghĩa 08.4; thêm Mệnh đề 08.5; Ví dụ 08.13 cũ thay bằng $\tau_2$; Nhận xét 08.11 (không lồi) còn một câu |
| §2.3 Q-learning trực tuyến với mạng | mới (dựa Thuật toán 07.27) | 500 | Thuật toán 08.6 và Ví dụ 08.5 |
| §2.4 Hai nguồn bất ổn | "Một tham số" 350, "Hai nguồn" 849, "Tương quan" 499 | 520 | Ví dụ 08.5 cũ (một tham số) thay bằng Ví dụ 08.6 trên xe đua; thêm Ví dụ 08.7; Nhận xét 08.19 cũ thành Nhận xét 08.7 |
| §3.1 Bộ nhớ phát lại | "Bộ nhớ phát lại" 1 126, "Dữ liệu khác chính sách" 1 256 | 750 | Định nghĩa 08.7 cũ thành 08.8; Ví dụ 08.10 cũ thành 08.8 với $N=4$; Mệnh đề 08.8 cũ thành 08.9, giữ chứng minh; Ví dụ 08.11, 08.12, Nhận xét 08.9 cũ sang Đọc thêm hay bỏ |
| §3.2 Mạng mục tiêu | "Mạng mục tiêu" 755, "Mục tiêu hồi quy" 669, "Ví dụ terminal" 258, "Kết thúc và cắt ngắn" 674 | 450 | Định nghĩa 08.3 cũ thành 08.10; Định nghĩa 08.4, 08.6 cũ gộp thành 08.11; Ví dụ 08.6, 08.7, 08.8 cũ thay bằng Ví dụ 08.9; ví dụ cắt ngắn chuyển thành câu của Bài tập 08.4 |
| §3.3 Thuật toán DQN | "Vòng huấn luyện" 1 924 | 800 | Thuật toán 08.13 cũ viết lại theo mẫu Thuật toán 07.27 có hàm con; Ví dụ 08.15 cũ (hai bộ đếm) thay bằng Ví dụ 08.11 trên xe đua; thêm Ví dụ 08.10, Hệ quả 08.13 |
| §3.4 Cài đặt | phần cài đặt trong "Vòng huấn luyện", "Kết thúc và cắt ngắn" | 450 | Nhận xét 08.14 (cờ, quan sát cuối, hai bộ đếm, $N_{\mathrm{start}}$, đánh giá); Ví dụ 08.14 cũ thành Ví dụ 08.12 (cấu hình Atari, đơn vị "khung" và "hành động" tách rõ) |
| §3.5 Chi phí, kết quả, phạm vi bảo đảm | "Kết quả" 337, "So sánh" 1 193 (một phần), "Mục tiêu qua mốc đồng bộ" 644, "Bộ ba bất ổn" 846, "Ví dụ hai trạng thái" 653 | 750 | Nhận xét 08.15 (chi phí, bảng loại bỏ); Ví dụ 08.24 cũ thành Mệnh đề 08.16 với $\gamma=\tfrac34$, $\alpha=\tfrac14$; khối "Định nghĩa 07.29 (nhắc lại)" thành một câu nhắc; Nhận xét 08.21 cũ thành 08.17, bỏ nhãn "Điều kiện áp dụng." và dẫn "bài giảng gốc (trang 11)"; Nhận xét 08.20, Ví dụ 08.23 cũ còn một câu |
| §4 Bộ tối ưu thích nghi | §5 cũ: "Vai trò" 505, SGD 435, RMSprop 347, Adam 390, "So sánh" 381 | 800 | bộ tối ưu nén vào Định nghĩa 08.18 và Ví dụ 08.13 (thay Ví dụ 08.18–08.22 cũ); Nhận xét 08.19 có một câu về cắt sai số (Mnih và cộng sự 2015, Methods) |
| §5 Tiền xử lý Atari | "Bốn khung và Markov" 518, Ví dụ 08.4 cũ | 800 | Nhận xét 08.2 cũ thành 08.21; sửa "ảnh xám" và "phần thưởng: thay đổi điểm số"; thêm cắt phần thưởng (Ví dụ 08.15) |
| Tình huống ứng dụng | "Tình huống" 936 | 700 | Tình huống 08.1 (CartPole, notebook; số ở ô 60, 63, 65, ghi "một lần chạy" hay "sáu hạt giống" như notebook) và Tình huống 08.2 (Atari một khung: giả thiết Markov bị vi phạm thật); bỏ đoạn "Ứng dụng" dẫn "Bài 11 (DDPG)" và $\tau=0{,}001$ |
| Tóm tắt chương | 524 | 450 | sáu gạch đầu dòng có công thức và số |
| Câu hỏi ôn tập cuối chương | "Câu hỏi" 264 | 200 | đáp án thu gọn |
| Bài tập củng cố | $36+26+1\,599+2\,065=3\,726$ | 900 | sáu bài trên xe đua (mục 7); bài cũ 08.1–08.7 bỏ hay chuyển thành một câu của bài mới |
| Câu hỏi tự kiểm tra (năm mục) | rải rác | 520 | một khối mỗi `##` (GC27) |
| Tài liệu tham khảo, Hướng dẫn đọc thêm | "Hướng dẫn đọc thêm" 496 | 300 | giữ các mục có tệp; Goodfellow và cộng sự (2016), Lin (1992), Pardo và cộng sự (2018) ghi "chưa kiểm" thì không dẫn trong thân |
| **Thân** | | **≈ 12 300** | trong khoảng 9 500–13 000; cận trên, vì đoạn "Câu hỏi tự kiểm tra" của mạch 1 có ở cả hàng §1 và hàng tự kiểm tra |

**Cắt hẳn** ($\approx12\,650$ từ, gồm phần nén ở bảng trên): §7 cũ "Tổng kết và chuyển tiếp" (Kết quả 337 giữ ý ở §3.5; "So sánh" 1 193 còn bảng F02; "Trả lời" 323 thành F03 và tóm tắt; "Bài tập về nhà" 168 chuyển sang `exercises.md`); Ví dụ 08.1 cũ (Lunar Lander, trùng Ví dụ 07.1 và lệch số $1\,935$ so với $1\,896$); Ví dụ 08.12 cũ; Ví dụ 08.23 cũ (còn một câu); Ví dụ 08.16–08.17 cũ (tensor Atari: một dòng ở E03, phần tính bộ nhớ $56{,}4$ GB sang Đọc thêm); Bài tập 08.2, 08.3 cũ (lỗi cài đặt, thiết kế phép thử loại bỏ: ý còn ở Tình huống 08.1), 08.4 cũ (một bước CartPole), 08.7 cũ ($F=3$); mọi câu dẫn "Bài 11 (DDPG)"; cận độ phức tạp mẫu của deck nguồn tr. 8–11 (đã không có trong bản cũ, giữ quyết định ở `note-for-author.md`).

**Đọc thêm** (`## Đọc thêm: …`, mỗi khối `<!-- note-collapsed -->`):

| Khối | Lấy từ | Từ đích |
|---|---|---:|
| Đọc thêm: Tensor và bộ nhớ của DQN trên Atari | Nhận xét 08.14 cũ (phần tensor 948), Ví dụ 08.16–08.17 cũ | 600 |
| Đọc thêm: Cỡ mẫu hiệu dụng của chuỗi tương quan | Ví dụ 08.9 cũ (ghi rõ $0{,}9^\ell$ là giả thiết của ví dụ) | 300 |
| Đọc thêm: Dữ liệu khác chính sách và tỉ số lấy mẫu quan trọng | Ví dụ 08.11, Nhận xét 08.9 cũ | 400 |
| Đọc thêm: Giới hạn của bộ nhớ đều và độ trễ của mạng mục tiêu | "Giới hạn bộ nhớ" 844 (phát lại đều không phân biệt mẫu quan trọng; Mnih và cộng sự 2013, tr. 4–5); Nhận xét 08.20 cũ | 400 |
| Đọc thêm: Hiệu chỉnh lệch của Adam và so sánh bộ tối ưu | Ví dụ 08.20–08.22 cũ, "So sánh" 381; nối Bài tập 08.9 ($\text{S–B}$ 2.7) | 600 |
| Đọc thêm: Một cập nhật của mạng có tầng ẩn | mới (vai b mục 9F: một nơ-ron ẩn, $v=\tfrac{81}{64}$ sau ba chuyển; một cập nhật đổi giá trị của cả hai hành động) | 300 |
| Đọc thêm: Cắt sai số và hàm mất mát Huber | mới (Mnih và cộng sự 2015, Methods; công thức Huber theo `phan-tich-nguon.md` mục 3.3): lô $t=4$ của Ví dụ 08.11, chỉ cắt ở bước đó: sai số cắt $(1;-1)$, $\theta_{\mathrm{nh}}=\tfrac{11}{32}$; cắt ở mọi cập nhật của DQN trong Ví dụ 08.11: $\theta=(\tfrac38;\tfrac18)$ (Q-learning trực tuyến cắt ở mọi bước của lượt 1: $(\tfrac12;0)$); $\ell_1(-\tfrac{175}{16})=\tfrac{167}{16}$; một câu: lựa chọn thực hành khác, bài dùng bình phương | 300 |
| Đọc thêm: Chứng minh đầy đủ của Mệnh đề 08.16 với $\gamma$, $\alpha$ tổng quát | Ví dụ 08.24 cũ | 200 |
| **Tổng** | | **3 100** |

Kiểm sau khi viết: `../tools/docs/note_checks.py` và `count_note_words.py` (cột `prose`, `main`, `doc_them`); thân vượt $13\,000$ thì cắt Tình huống 08.2 xuống $\approx200$ và §3.4 xuống $\approx350$ trước, không cắt ví dụ chung.

## 5. Bảng thuật ngữ Việt–Anh (VP2, VP-RL-4, VP-RL-11)

Tiếng Anh chỉ trong ngoặc ở lần đầu trên mặt trang và trong ghi chú; tên giữ nguyên theo VP-RL-11: DQN, Q-learning, TD, bootstrap, ReLU, SGD, RMSProp, Adam, Atari, CartPole, Lunar Lander, Flappy Bird. Tên hàm Python và tên tham số thư viện để trong mã (`gather`, `detach`, `smooth_l1_loss`) không cần dịch.

| Tiếng Việt | Tiếng Anh | Lần đầu | Ghi chú |
|---|---|---|---|
| mạng Q sâu | Deep Q-Network, DQN | A01 (bìa), §mở đầu | tiêu đề bài: "Mạng Q sâu (DQN)"; trên mặt trang sau lần đầu viết DQN |
| mạng Q | Q-network | B01, §2.1 | mạng trả $\mathbf q_\theta(o)\in\mathbb R^{\lvert\mathcal A\rvert}$ |
| mạng nơ-ron nhiều tầng | multilayer perceptron, MLP | A02, §tiên quyết | kiến thức học máy tiên quyết |
| tầng ẩn, tầng ra | hidden layer, output layer | B02, §2.1 | "tầng" như ghi chú cũ và vai b; "lớp" đã dùng cho "lớp hàm" |
| hàm kích hoạt ReLU | rectified linear unit | B02, §2.1 | |
| mạng tích chập | convolutional neural network, CNN | B02, §2.1 | |
| lan truyền ngược | backpropagation | A02, §tiên quyết | |
| quan sát | observation | A02, §1.2 | $O_t$; khác trạng thái $S_t$ |
| hàm mất mát TD | TD loss | B04, §2.2 | |
| phép dừng gradient | stop-gradient | B04, §2.2 | $\operatorname{sg}(\cdot)$ |
| gradient đầy đủ | full gradient, residual gradient | B05, §2.2 | phi ví dụ; tên "residual gradient" chỉ trong ghi chú (Sutton và Barto §11.5) |
| phép chọn theo hành động | action selection, `gather` | B05, §2.2 | |
| mục tiêu di động | moving target, non-stationary target | B09, §2.4 | deck nguồn tr. 31 |
| tương quan giữa các mẫu liền nhau | correlated samples | B10, §2.4 | |
| bộ nhớ phát lại | experience replay, replay memory | C01, §3.1 | |
| bộ đệm vòng | ring buffer | C01, §3.1 | |
| lô nhỏ | minibatch | C01, §3.1 | trên mặt trang và ghi chú viết "lô"; KN 7 |
| mạng trực tuyến | online network | C04, §3.2 | $\theta$ |
| mạng mục tiêu | target network | C04, §3.2 | VP-RL-4: "mạng mục tiêu", không "mạng đích"; KN 8 |
| đồng bộ, chu kỳ đồng bộ | hard update, target update period | C04, §3.2 | $C$; "cập nhật mềm" (soft update) để Bài 09 trở đi |
| cờ kết thúc, cờ cắt ngắn | terminated, truncated | C04, §3.2 | $Z$, $U$ |
| bước môi trường, bước tối ưu | environment step, optimizer step | C06, §3.3 | $t$, $k_{\mathrm{opt}}$ |
| tần suất cập nhật | update frequency | C06, §3.3 | $F$ |
| cỡ khởi động | replay start size | C06, §3.3 | $N_{\mathrm{start}}$ |
| phép thử loại bỏ | ablation study | C13, §3.5 | |
| hàm mất mát Huber | Huber loss | D04, §4.2 | chỉ như lựa chọn thực hành khác (`note-for-author.md`; KN 12) |
| cắt sai số | error clipping | C11, §3.4 | một câu có nguồn (Mnih và cộng sự 2015, Methods) |
| bộ tối ưu, bộ tối ưu thích nghi | optimizer, adaptive optimizer | D02, §4.1 | |
| hạ gradient ngẫu nhiên | stochastic gradient descent, SGD | D01, §4.1 | |
| hiệu chỉnh lệch | bias correction | D02, §4.1 | Adam |
| chồng khung hình | frame stacking | E02, §5.1 | $m=4$ |
| lặp hành động, bỏ khung | action repeat, frame skipping | E03, §5.1 | $4$ khung mỗi hành động |
| tiền xử lý | preprocessing | E03, §5.1 | ánh xạ $\varphi$ |
| nhấp nháy | flickering | E03, §5.1 | |
| kênh độ sáng | luminance channel | E03, §5.1 | kênh $Y$ |
| cắt phần thưởng | reward clipping | E04, §5.2 | |
| quan sát một phần | partial observability | E05, §5.1 | |
| bộ ba bất ổn | deadly triad | C14, §3.5 | thuật ngữ của Bài 07 (Định nghĩa 07.29); deck nguồn tr. 12 "bộ ba nguy hiểm" đổi theo |
| chệch dương của phép cực đại | maximization bias | F02 | một câu, Bài 09 định nghĩa |

## 6. Số hiệu cũ → mới và tham chiếu chéo

### 6.1 Khối có số (một bộ đếm cho Định nghĩa/Mệnh đề/Hệ quả/Nhận xét/Thuật toán; Ví dụ, Bài tập, Tình huống đếm riêng)

| Mới | Khối | Mục | Cũ |
|---|---|---|---|
| 08.1 | Định nghĩa: bài toán điều khiển từ quan sát lớn | §1.2 | mới |
| 08.2 | Định nghĩa: mạng Q | §2.1 | Định nghĩa 08.1 |
| 08.3 | Hệ quả: hàm tuyến tính và bảng là mạng Q không tầng ẩn | §2.1 | mới |
| 08.4 | Định nghĩa: mục tiêu, phép dừng gradient, hàm mất mát TD trên lô | §2.2 | Định nghĩa 08.10 + 08.12 |
| 08.5 | Mệnh đề: gradient của hàm mất mát TD là tổng cập nhật bán gradient | §2.2 | mới (Nhận xét 08.11 cũ còn một câu) |
| 08.6 | Thuật toán: Q-learning trực tuyến với mạng | §2.3 | mới |
| 08.7 | Nhận xét: hai nguồn bất ổn | §2.4 | Nhận xét 08.19 |
| 08.8 | Định nghĩa: bộ nhớ phát lại, lô nhỏ | §3.1 | Định nghĩa 08.7 |
| 08.9 | Mệnh đề: mục tiêu một bước không phụ thuộc hành vi | §3.1 | Mệnh đề 08.8 |
| 08.10 | Định nghĩa: mạng mục tiêu, chu kỳ đồng bộ | §3.2 | Định nghĩa 08.3 |
| 08.11 | Định nghĩa: mẫu chuyển sáu thành phần, cờ kết thúc và cắt ngắn, mục tiêu DQN | §3.2 | Định nghĩa 08.4 + 08.6 (Nhận xét 08.5 cũ còn một câu) |
| 08.12 | Thuật toán: DQN | §3.3 | Thuật toán 08.13 |
| 08.13 | Hệ quả: DQN với $N=1$, $\lvert B\rvert=1$, $C=1$ là Q-learning trực tuyến | §3.3 | mới |
| 08.14 | Nhận xét: cài đặt | §3.4 | Nhận xét 08.14 (phần không phải tensor) |
| 08.15 | Nhận xét: chi phí và kết quả thực nghiệm | §3.5 | mới (một phần §7 cũ) |
| 08.16 | Mệnh đề: mạng mục tiêu trên mảnh hai trạng thái | §3.5 | Ví dụ 08.24 |
| 08.17 | Nhận xét: phạm vi bảo đảm | §3.5 | Nhận xét 08.21 (Nhận xét 08.20 cũ còn một câu) |
| 08.18 | Định nghĩa: SGD, RMSProp, Adam | §4.1 | Định nghĩa 08.15, 08.16, 08.17, 08.18 |
| 08.19 | Nhận xét: điều bộ tối ưu không đổi; một câu về cắt sai số của Mnih và cộng sự | §4.2 | mới |
| 08.20 | Định nghĩa: chồng khung hình | §5.1 | mới |
| 08.21 | Nhận xét: Markov theo quan sát, tiền xử lý của Mnih và cộng sự | §5.1 | Nhận xét 08.2 |

Ví dụ: 08.1 Atari (cũ 08.2); 08.2 xe đua với quan sát mức nóng (mới); 08.3 mạng Q trên xe đua (cũ 08.3, thay số); 08.4 dừng gradient (cũ 08.13); 08.5 chạy tay Q-learning trực tuyến (mới); 08.6 mục tiêu di động (thay cũ 08.5); 08.7 sáu chuyển ở Mát (mới); 08.8 bộ đệm vòng (cũ 08.10); 08.9 mục tiêu với $\theta^-$ cố định (thay cũ 08.6); 08.10 một cập nhật DQN (mới); 08.11 chạy tay DQN (thay cũ 08.15); 08.12 hai nhịp Atari (cũ 08.14); 08.13 ba bộ tối ưu (thay cũ 08.18–08.22); 08.14 quả bóng (cũ 08.4); 08.15 cắt phần thưởng trên xe đua (mới). Hàm mất mát Huber và cắt sai số không có ví dụ có số trong thân (KN 12); số của chúng ở Đọc thêm. Bỏ: cũ 08.1 (Lunar Lander), 08.7, 08.8 (thành câu), 08.12, 08.23 (thành câu); sang Đọc thêm: cũ 08.9, 08.11, 08.16, 08.17, 08.20–08.22 (một phần). Bài tập: ghi chú 08.1–08.6, `exercises.md` 08.7–08.10 (mục 7). Tình huống 08.1 (CartPole), 08.2 (Atari một khung) giữ số.

### 6.2 Tham chiếu tới số hiệu Bài 08 trong Bài 09–13 (bỏ `planning/lec-11`)

Ánh xạ: Định nghĩa 08.3 → 08.10; 08.4 → 08.11; 08.6 → 08.11; 08.7 → 08.8; 08.10 → 08.4; 08.12 → 08.4; 08.15, 08.16, 08.18 → 08.18; Thuật toán 08.13 → 08.12; Nhận xét 08.2 → 08.21; 08.19 → 08.7; 08.21 → 08.17; Mệnh đề 08.8 → 08.9; Ví dụ 08.4 → 08.14.

| Tệp | Dòng | Số cũ | Số mới |
|---|---|---|---|
| `materials/lec-09/lecture-note.md` | 18 | Định nghĩa 08.3, 08.4; Thuật toán 08.13 | 08.10, 08.11; 08.12 |
| | 21 | Định nghĩa 08.10, 08.12 | 08.4 (một số) |
| | 22 | Định nghĩa 08.6 | 08.11 |
| | 23 | Định nghĩa 08.7; Nhận xét 08.19, 08.21 | 08.8; 08.7, 08.17 |
| | 24 | Định nghĩa 08.16 | 08.18 |
| | 88 | Thuật toán 08.13; Nhận xét 08.19 | 08.12; 08.7 |
| | 121 | Định nghĩa 08.7; Định nghĩa 08.3 | 08.8; 08.10 |
| | 123 | Nhận xét 08.21 | 08.17 |
| | 338 | Thuật toán 08.13 (hai lần) | 08.12 |
| | 357 | Thuật toán 08.13 | 08.12 |
| | 367 | Nhận xét 08.21 | 08.17 |
| | 871 | Định nghĩa 08.16 | 08.18 |
| | 1195, 1199 | Thuật toán 08.13 | 08.12 |
| | 1213 | Nhận xét 08.21 | 08.17 |
| | 1256, 1262 | Thuật toán 08.13 | 08.12 |
| `2627-1/lecture-09-*.html` (deck 09) | 35 | Định nghĩa 08.4, 08.6 | 08.11 (một số) |
| | 44 | Định nghĩa 08.3, 08.4, 08.6, 08.10, 08.12 | 08.10, 08.11, 08.4 |
| | 108 | Định nghĩa 08.4 | 08.11 |
| | 169 | Định nghĩa 08.4, 08.12 | 08.11, 08.4 |
| | 182, 191, 616 | Thuật toán 08.13 | 08.12 |
| | 626 | Nhận xét 08.21 | 08.17 |
| `materials/lec-10/lecture-note.md` | 27 | Định nghĩa 08.4, 08.6, 08.10, 08.12, 08.16, 08.18 | 08.11, 08.4, 08.18 |
| | 316 | Định nghĩa 08.12 | 08.4 |
| | 657, 2454 | Định nghĩa 08.6 | 08.11 |
| | 2470 | Định nghĩa 08.4 | 08.11 |
| `materials/lec-11/lecture-note.md` | 30 | Định nghĩa 08.7, 08.15, 08.16 | 08.8, 08.18 |
| | 413 | Định nghĩa 08.7 | 08.8 |
| `2627-1/lecture-11-*.html` (deck 11) | 554 | Định nghĩa 08.16 | 08.18 |
| `materials/lec-09/` notebook breakout (ô theo dòng JSON) | 24 | Nhận xét 08.2; Ví dụ 08.4; Thuật toán 08.13 | 08.21; Ví dụ 08.14; 08.12 |
| | 175 | Nhận xét 08.2 | 08.21 |
| | 2027 | Ví dụ 08.4; Mệnh đề 08.8 | Ví dụ 08.14; 08.9 |
| | 2152 | Nhận xét 08.2; Ví dụ 08.4; Thuật toán 08.13; Mệnh đề 08.8 | 08.21; Ví dụ 08.14; 08.12; 08.9 |
| `materials/lec-09/` notebook cartpole-lunarlander-flappybird | 12, 1000, 1073 | Thuật toán 08.13 | 08.12 |
| | 3756 | Thuật toán 08.13; Nhận xét 08.21 | 08.12; 08.17 |

Dòng 1273 của notebook breakout ("08.0…") và dòng 1334, 1416, 2749 của notebook cartpole là số thực, không phải tham chiếu. Bài 12, Bài 13, mọi `exercises.md`, `index.html`: không có tham chiếu. Các dòng trên là của bản cũ hiện thời; khi ghi chú Bài 08 mới chốt số, người sửa chạy lại `grep -n '0[8]\.[0-9]\+' ` trên các tệp này, vì Bài 09–11 có thể đổi dòng. Sửa tham chiếu ở Bài 09–11 là việc sau khi Bài 08 xong (mục 8, KN 9); notebook của Bài 08 không sửa trong lượt này (KN 11).

Notebook của Bài 08 (`thuc-hanh-dqn-cartpole-lunarlander-flappybird.ipynb`): dẫn số cũ ở các ô 0, 1, 7, 11, 12, 15, 22, 23, 25, 26, 28, 30, 31, 34, 36, 37, 48, 53, 60, 61, 63, 64, 65, 67, 69, 71, 93, 94, 96; dẫn "Định nghĩa 07.38", "Nhận xét 07.39" (số cũ của Bài 07, nay 07.29, 07.30) ở ô 64, 93, 94, 96; các `assert` ở ô 24 (bộ đệm, Ví dụ 08.10 cũ), 28–30 (`dqn_loss` với $y=(4{,}6;-2)$, $L_B=1{,}25$ của Ví dụ 08.7, 08.8, 08.13 cũ và Bài tập 08.1 cũ), 34–35 (hai bộ đếm, Ví dụ 08.15 cũ) mất đích dẫn khi ghi chú bỏ các ví dụ đó; ký hiệu ô 1 ($\eta$, $\epsilon_{\mathrm{exp}}$, $b$ cỡ lô, $\rho$ phần ngân sách giảm $\varepsilon$) lệch bảng ký hiệu mới ($\alpha$, $\varepsilon$, $\lvert B\rvert$); $k_{\mathrm{opt}}$, $\epsilon_{\mathrm{opt}}$ khớp. Ghi vào `de-xuat-tac-gia-<ngày>.md` của Bài 08 như danh sách đồng bộ.

### 6.3 Tham chiếu tới Bài 01–07 trong Bài 08

Mọi số dẫn trong ghi chú và deck cũ đã kiểm tồn tại trong ghi chú mới của Bài 06 (06.5, 06.11, 06.13, 06.14, 06.17, 06.18, 06.20, 06.21, 06.22, 06.23, 06.24, 06.26, 06.27) và Bài 07 (07.3, 07.5, 07.14, 07.19, 07.21, 07.22, 07.25, 07.26, 07.27, 07.28, 07.29, 07.30; Ví dụ 07.1, 07.2, 07.13, 07.17, 07.18, 07.19, 07.20). Số Bài 07 dùng trong bài mới (theo đính chính của điều phối viên, 2026-12-31): Thuật toán Sarsa bán gradient 07.23; Định nghĩa Q-learning bán gradient 07.26; Thuật toán Q-learning bán gradient 07.27; Mệnh đề phân kỳ mảnh hai trạng thái 07.28; Định nghĩa bộ ba bất ổn 07.29; Nhận xét đọc đúng bộ ba 07.30; cập nhật bán gradient Định nghĩa 07.14; hàm giá trị hành động tuyến tính Định nghĩa 07.21; bảng là trường hợp riêng Hệ quả 07.22; giá trị bị chặn, chính sách dao động Nhận xét 07.25. Số Bài 06: hành vi và chính sách đích Định nghĩa 06.20; Q-learning Thuật toán 06.22 (chọn ε-tham lam trong đó); tỉ số lấy mẫu quan trọng Định nghĩa 06.27; Q-learning dạng bảng hội tụ Định lý 06.24.

Thay đổi so với bản cũ:
- khối "Định nghĩa 07.29 (nhắc lại)" ở ghi chú cũ dòng 1038 bỏ; còn một câu nhắc trong §3.5 và một dòng "Nhắc lại:" ở A02, C14;
- câu "Mệnh đề 07.28" ở ghi chú cũ dòng 246, 992, 1046, 1059, 1179, 1184 nay dẫn ở §3.5 (Mệnh đề 08.16 dựng trên đó);
- ghi chú Bài 07 dòng 1243 dẫn "DQN (Mục 1.3)" là mục ứng dụng của chính Bài 07, không phải mục của Bài 08: không cần đồng bộ.

## 7. Bài tập

### 7.1 "Bài tập củng cố" của ghi chú (BT-RL-6: Bài 08–10 chỉ đặt bài tự dựng ở đây; ba mức, có gợi ý và lời giải thu gọn)

| Số | Mức | Nội dung | Mạch | Mục tiêu | Trang chiếu | Cũ |
|---|---|---|---|---|---|---|
| 08.1 | nhận biết | đọc mạng Q: với $\theta=(\tfrac58;-5)$ của mạng không tầng ẩn, $\mathbf q_\theta(1)=(\tfrac58;-5)$, $\mathbf q_\theta(2)=(\tfrac54;-10)$, tham lam "chậm" ở cả hai; với mạng hai nơ-ron ẩn của Ví dụ 08.3, tham lam là $\pi_*$; giải thích vì sao mạng thứ nhất không thể cho $\pi_*$ | 2 | 1 | — | mới |
| 08.2 | tính toán | hàm mất mát TD trên lô $\{\tau_1,\tau_3\}$ tại $\theta=0$: $L_B=\tfrac{101}4$, $\nabla L_B=(-1;10)$; chạy tay Q-learning trực tuyến lượt 2 từ $(\tfrac58;-5)$: $\delta=(\tfrac{11}{16};\tfrac{499}{64};-\tfrac{499}{128})$, $\theta=(\tfrac{51}{64};-5)$, so với Ví dụ 07.17 | 2 | 2 | — | thay Bài tập 08.1 cũ |
| 08.3 | tính toán | mục tiêu di động trên chuyển ở Nóng: lặp $(\mathrm N,\mathrm{ch},1,\mathrm M)$ từ $\theta=0$; mục tiêu theo $\theta$: $\theta_{\mathrm{ch}}=\tfrac12,\tfrac58,\tfrac{21}{32}\to\tfrac23$; mục tiêu theo $\theta^-=0$: $\tfrac12$ sau một bước rồi đứng yên; giải thích vì sao ở đây mục tiêu di động không làm $\theta$ tăng mãi (hệ số của $\theta_{\mathrm{ch}}$ trong $y$ là $\gamma\,o(\mathrm M)=\tfrac12$, trong $q$ là $o(\mathrm N)=2$), khác Ví dụ 08.6 | 2 | 3, 5 | B13 | thay Bài tập 08.5 cũ |
| 08.4 | tính toán | DQN lượt 1 với lô rút được $(\tau_0,\tau_1)$, $(\tau_0,\tau_2)$, $(\tau_0,\tau_3)$, $N=4$, $\lvert B\rvert=2$, $N_{\mathrm{start}}=2$, $F=1$, $C=2$: $\theta$: $(\tfrac14;\tfrac14)$, $(\tfrac14;\tfrac{11}{16})$ và đồng bộ, $(\tfrac14;-\tfrac{61}{32})$; (b) nếu lượt bị cắt sau $\tau_2$ ($U=1$, $Z=0$), mục tiêu của $\tau_2$ vẫn bootstrap: $y=2+\tfrac12\max_aQ_{\theta^-}(2,a)$ | 3 | 4, 5 | C17 | thay Bài tập 08.6, 08.7 cũ |
| 08.5 | tính toán | hiệu chỉnh lệch của Adam: lô $\{\tau_1,\tau_3\}$, $\theta=0$, $g=(-1;10)$, $\alpha=\tfrac14$, $\beta_1=0{,}9$, $\beta_2=0{,}999$; (a) bước SGD $(\tfrac14;-\tfrac52)$; (b) Adam bước đầu: $m=(-0{,}1;1)$, $v=(0{,}001;0{,}1)$, $\hat m=g$, $\hat v=g^2$, bước $(\tfrac14;-\tfrac14)$; (c) bỏ hiệu chỉnh lệch: $\lvert m_j\rvert/\sqrt{v_j}=\sqrt{10}\approx3{,}162$, bước $\approx(0{,}791;-0{,}791)$; (d) gradient gấp đôi: bước Adam không đổi | 4 | 6 | D07 | mới (thay Ví dụ 08.20, 08.22 cũ) |
| 08.6 | vận dụng | bài tổng hợp của E07–E08 (bộ nhớ, mạng mục tiêu, cắt phần thưởng): $\theta=(\tfrac58;\tfrac{25}{64})$, tham lam ở Nóng về "chậm"; (e) mảnh hai trạng thái với $C=2$: hệ số chu kỳ $\tfrac{39}{32}$, so với $(\tfrac98)^2=\tfrac{81}{64}$; kết luận về bảo đảm hội tụ | 5 (và 3) | 4–7 | E07–E08 (lời giải trên mặt trang) | mới |

Số của 08.2: $L_B=\tfrac1{2\cdot2}(1^2+10^2)=\tfrac{101}4$. Số của 08.5: $m=(1-\beta_1)g$, $v=(1-\beta_2)g^2$; $\hat m=m/0{,}1=g$, $\hat v=v/0{,}001=g^2$; không hiệu chỉnh: $0{,}1/\sqrt{0{,}001}=\sqrt{10}$, bước $\tfrac14\sqrt{10}\approx0{,}791$ theo dấu. Số của 08.6: $\delta=(1;-\tfrac{49}{16})$, bước theo $\theta_{\mathrm{nh}}$: $\tfrac18(1-\tfrac{49}8)=-\tfrac{41}{64}$. G1c đã kiểm 43 đại lượng của bản trước (`scratchpad/lec08/g1c/ket-qua.md`); các số mới của 08.5, 08.6, E08 và D06 cần G1c kiểm lại.

### 7.2 `exercises.md` (BT-RL-1: chỉ bài của giáo trình)

| Số | Nguồn | Trang in | Mức | Nội dung | Mạch | Cũ |
|---|---|---|---|---|---|---|
| 08.7 | Sutton và Barto, Bài tập 9.7 | 237 | tính toán | một đơn vị với hàm logistic; dẫn quy tắc học từ (9.7) không còn ký hiệu gradient | 2 (gradient qua một nơ-ron của mạng Q) | mới |
| 08.8 | Sutton và Barto, Bài tập 9.8 | 237 | tính toán | cùng mô hình, thay sai số bình phương bằng entropy chéo; so độ phức tạp với 9.7 | 2 (hàm mất mát của mạng Q; deck cuối, trang "Bài tập về nhà") | mới |
| 08.9 | Sutton và Barto, Bài tập 2.7 | 35 | chứng minh | bước học $\beta_n=\alpha/\bar o_n$ khử độ chệch khởi tạo | 4 (cơ chế hiệu chỉnh lệch của Adam) | Bài tập 08.8 |
| 08.10 | Sutton và Barto, Bài tập 11.1 | 259 | vận dụng | đổi TD $n$ bước khác chính sách sang dạng bán gradient | 3 (mục tiêu bootstrap khác chính sách của DQN) | Bài tập 08.9 |

Dự phòng: Sutton và Barto, Bài tập 11.2 (tr. in 259, Q($\sigma$) $n$ bước bán gradient), chỉ khi cần một bài khó. Không dùng lại 9.1–9.6, 10.1, 10.2, 11.3, 11.4 (Bài 07 đã dùng). Giáo trình không có bài nào về bộ nhớ phát lại, mạng mục tiêu, hàm mất mát Huber hay tiền xử lý; chương 16 không có bài tập; Goodfellow và cộng sự (2016) chưa có tệp và không có bài cuối chương (`phan-tich-nguon.md` mục 5). Vì vậy các mục tiêu 3–7 dựa vào "Bài tập củng cố" của ghi chú và các "Câu hỏi:", "Bài tập:" của deck; ghi lý do này vào `review-log.md` (BT9, BT-RL-6). Không dựng câu hỏi từ deck nguồn tr. 36 cho `exercises.md` (KN 14).

Trên deck cuối: "Bài tập: …" cuối mạch 2 (`L08-2-15`, 08.3), mạch 3 (`L08-3-21`, 08.4), mạch 4 (`L08-4-07`, 08.5), bài tổng hợp có lời giải trên mặt trang cuối mạch 5 (`L08-5-07`–`L08-5-08`, 08.6). Trang "Bài tập về nhà" `L08-6-05` xếp bài theo mạch:

| Mạch | Bài trong ghi chú | Bài trong `exercises.md` |
|---|---|---|
| 2. Mạng Q và hai nguồn bất ổn | 08.1, 08.2, 08.3 | 08.7, 08.8 |
| 3. DQN | 08.4 | 08.10 |
| 4. Bộ tối ưu thích nghi | 08.5 | 08.9 |
| 5. Tiền xử lý quan sát Atari | 08.6 | — |

Bài 08.6 dùng cả kiến thức mạch 3 (cột "Mạch" của mục 7.1 ghi "5 (và 3)"); deck xếp nó ở mạch 5.

## 8. Rủi ro và quyết định

**Điều phối viên chốt 2026-12-31:** KN 1–5, 7–10, 13–20 chấp nhận như khuyến nghị; KN 6, 11, 12 chốt như dòng "Chốt:" ở từng mục. Mỗi mục có một dòng "KN:" (khuyến nghị cho điều phối viên). "Chờ tác giả" chỉ ghi khi quyết định đổi một lựa chọn tác giả đã ghi hay đổi phạm vi bài; các mục còn lại điều phối viên chốt (`NGUYEN-TAC-HOC-PHAN.md` mục 7).

1. **Tiêu đề và tên tệp.** Tiêu đề "Bài 08 — Mạng Q sâu (DQN)", bìa "Mạng Q sâu: bộ nhớ phát lại và mạng mục tiêu" (VP-RL-11, Việt trước). Tên tệp `lecture-08-deep-q-learning.html` có chữ Anh nhưng được `index.html`, deck 09 và notebook dẫn.
   KN: giữ tên tệp, đổi tiêu đề trong `<title>`, bìa, `index.html` (NT-RL-15(g) đã quy định). Điều phối viên chốt.
2. **Ví dụ chung và mạng dùng để chạy tay.** Xe đua với quan sát mức nóng; mọi lượt chạy tay dùng mạng không tầng ẩn, là hàm tuyến tính của Bài 07 (Hệ quả 08.3), nên số trùng Ví dụ 07.17 và tính được bằng tay. Rủi ro: sinh viên nghĩ DQN chỉ là Q-learning tuyến tính có thêm bộ nhớ. Giảm rủi ro: mạng hai nơ-ron ẩn (Ví dụ 08.3) ở B02 cho thấy điều mạng không tầng ẩn không làm được, Mnih và cộng sự (2015, Extended Data Table 4) chạy đúng trường hợp tuyến tính này và thua mạng tích chập ở cả năm trò, và Đọc thêm có một cập nhật của mạng một nơ-ron ẩn.
   KN: chốt như trên (vai b đề xuất cùng lựa chọn). Điều phối viên chốt.
3. **Tách tính chất (mạch 2) khỏi thuật toán chính (mạch 3).** NT-RL-14 đặt bước 4 và bước 5–8 trong một mạch. Gộp lại cho một mạch 32 trang, gần nửa deck: mỗi vòng rà theo mạch phải chấm cùng lúc cách làm thô, hai tính chất và DQN đủ bước. Tách thì mạch 2 có thuật toán thô (vòng rút gọn) và hai tính chất có số, mạch 3 có DQN đủ bước.
   KN: tách như bố cục; ghi lệch vào `review-log.md`. Phương án dự phòng nếu điều phối viên muốn gộp: bỏ B06 (ý tưởng gộp vào B07), B12 và C15 (ý tưởng chứng minh sang ghi chú), mạch gộp 29 trang. Điều phối viên chốt.
4. **Tầng của bộ nhớ phát lại.** GC-RL-23 dòng 101 dự kiến "gọn"; bản này nâng lên "đầy đủ" vì nó có kết quả riêng (Mệnh đề 08.9), có phi ví dụ có số (lô liền nhau, C02) và bỏ nó làm điểm giảm nhiều hơn bỏ mạng mục tiêu ở 4/5 trò của phép thử loại bỏ. Tổng khái niệm đầy đủ vẫn là hai.
   KN: chốt "đầy đủ"; ghi lệch. Điều phối viên chốt.
5. **Quy ước hàm mất mát.** $L_B=\tfrac1{2\lvert B\rvert}\sum(\operatorname{sg}(y_i)-q_i)^2$ để bước $\alpha$ trùng bước bán gradient của Bài 07 (Định nghĩa 07.14, 07.26); Mnih và cộng sự viết không có $\tfrac12$ (hệ số gộp vào bước học); ghi chú cũ cũng không có $\tfrac12$ nên lệch hệ số $2$ ($\alpha=2\eta$).
   KN: dùng $\tfrac12$; nói một câu về hệ số $2$ khi so với Mnih và với `F.mse_loss` của notebook (trung bình bình phương không có $\tfrac12$). Điều phối viên chốt.
6. **Ký hiệu.** Bản kế hoạch đầu đề nghị $k$ cho bộ đếm bước tối ưu và hai dạng epsilon trần ($\varepsilon$ khám phá, $\epsilon$ ổn định số). `note-for-author.md` đã ghi $\epsilon_{\mathrm{exp}}$, $\epsilon_{\mathrm{opt}}$, $k_{\mathrm{opt}}$; ghi chú cũ và notebook dùng $\eta$ cho bước học, $b$ cho cỡ lô; Bài 06–07 dùng $\varepsilon$ cho khám phá, $\alpha$ cho bước học, $b$ cho chính sách hành vi.
   KN: giữ quyết định của tác giả ở chỗ không trái các bài trước.
   Chốt (điều phối viên 2026-12-31): $k_{\mathrm{opt}}$ cho bộ đếm bước tối ưu; $\epsilon_{\mathrm{opt}}$ cho hằng ổn định số, không dùng epsilon trần; $\lvert B\rvert$ cho cỡ lô; $Q_\theta(o,a)$, $\mathbf q_\theta(o)$ như ghi chú cũ, một câu nối với $\hat q(s,a,\theta)$ của Bài 07. Hai chỗ đổi so với `note-for-author.md`, do điều phối viên quyết: khám phá viết $\varepsilon$ (bỏ $\epsilon_{\mathrm{exp}}$), vì Bài 06–07 dùng $\varepsilon$; bước học viết $\alpha$ (bỏ $\eta$), vì Bài 07 dùng $\alpha$. Đề xuất cho tác giả: sửa mục "Quy ước ký hiệu" của `note-for-author.md` theo hai chỗ đổi này, và đổi $\eta$, $\epsilon_{\mathrm{exp}}$ trong notebook ở lượt sửa notebook (KN 11).
7. **"lô" thay "mini-batch".** Ghi chú cũ Bài 08 dùng "mini-batch" 110 lần, Bài 09 14 lần, Bài 10 45 lần.
   KN: Bài 08 viết "lô" (và "lô nhỏ (minibatch)" ở lần đầu); Bài 09–10 giữ chữ cũ đến lượt dựng lại của chúng, ghi vào danh sách đồng bộ. Điều phối viên chốt.
8. **"mạng mục tiêu", không "mạng đích".** VP-RL-4 (tác giả, 2026-10-22) giữ "mạng mục tiêu"; bản giao việc và `phan-tich-nguon.md` viết "mạng đích".
   KN: dùng "mạng mục tiêu" ở mọi tệp của Bài 08. Đã có quyết định của tác giả, không cần hỏi lại.
9. **Ranh giới với Bài 09 và tham chiếu chéo.** Double DQN, dueling, phát lại ưu tiên, $n$ bước, cập nhật mềm thuộc Bài 09; Bài 08 chỉ có một câu về chệch dương của phép cực đại ở F02, F06. Đổi số hiệu làm sai khoảng 35 dòng dẫn ở Bài 09–11 và hai notebook của Bài 09 (mục 6.2).
   KN: sửa tham chiếu ở Bài 09–11 trong một commit riêng ngay sau khi ghi chú Bài 08 mới chốt số, chạy lại `grep` vì dòng có thể đã đổi. Điều phối viên chốt.
10. **Mâu thuẫn số Lunar Lander.** Ví dụ 08.1 cũ ghi $1\,935$ ô có mẫu, Ví dụ 07.1 ghi $1\,896$ (lượt kết thúc thật).
    KN: bỏ ví dụ ở Bài 08; Bài 08 không dẫn số này. Điều phối viên chốt.
11. **Notebook và hình không sửa trong lượt này.** Notebook của Bài 08 dẫn số cũ ở 29 ô, dùng $\eta$, $\epsilon_{\mathrm{exp}}$, $b$ cỡ lô, MSE, Adam; `assert` ở ô 24, 28–30, 34–35 dựa vào ví dụ cũ sẽ bị bỏ. Hình `dqn-training-loop.svg` có nhãn $k_{\mathrm{opt}}$.
    KN: không sửa notebook; ghi danh sách đồng bộ (mục 6.2) vào `de-xuat-tac-gia-<ngày>.md`; hình giữ nhãn $k_{\mathrm{opt}}$ (khớp KN 6).
    Chốt (điều phối viên 2026-12-31): không sửa notebook; danh sách đồng bộ ở mục 6.2 đi vào đề xuất cho tác giả.
12. **Các quyết định của `note-for-author.md`.** Giữ: bỏ cận độ phức tạp mẫu; mẫu chuyển sáu thành phần; $Z$ khác $U$, đặt lại khi $Z\lor U$, mục tiêu dùng $1-Z$; lưu quan sát cuối trước khi đặt lại; dừng gradient và phép chọn theo hành động; bộ nhớ không tạo dữ liệu độc lập cùng phân phối và không bảo đảm hội tụ; hai nguồn lệch hành vi, không cần tỉ số lấy mẫu quan trọng; mạng mục tiêu không bảo đảm hội tụ, chỉ làm chậm vòng phản hồi; không khẳng định Markov cho bốn khung; bộ tối ưu là khái niệm phụ; deadly triad đặt sau hai cơ chế; phản ví dụ một mạng vừa đổi dự đoán vừa đổi mục tiêu đặt trước mạng mục tiêu. Bàn lại: (a) "dùng MSE như lựa chọn của bài; nhắc Huber chỉ như lựa chọn thực hành khác": bản kế hoạch đầu thêm cắt sai số và Huber thành một nửa mạch 4 (12 trang, tổng 70), vì Mnih và cộng sự (2015, Methods) cắt sai số trong chính DQN gốc; (b) quy ước ký hiệu (KN 6); (c) "dạy schema chuyển tiếp trước replay": $Z$ có ở B04 (trước bộ nhớ), sáu thành phần đủ ở C04 (sau bộ nhớ, trước listing); (d) "ba trang optimizer theo chiều dọc": deck mới không có trang dọc, bộ tối ưu gọn trong D01–D03.
    KN: giữ phần "Giữ"; (b) theo KN 6; (c), (d) điều phối viên chốt.
    Chốt (điều phối viên 2026-12-31) cho (a): tôn trọng quyết định của tác giả. Thuật toán chính và mọi lượt chạy tay dùng hàm mất mát bình phương; Huber chỉ được nhắc như lựa chọn thực hành khác (D04, Nhận xét 08.19); cắt sai số còn một câu có nguồn (Mnih và cộng sự 2015, Methods) ở C11 và D04. Mạch 4 thành "Bộ tối ưu thích nghi", 8 trang; deck 66 trang; số Huber chuyển sang Đọc thêm (300 từ).
    Đề xuất cho tác giả (phương án đủ): mạch 4 "Cắt sai số, hàm mất mát Huber và bộ tối ưu thích nghi", 12 trang (tổng 70), thêm bốn trang: giới hạn có số (ở bước $t=4$ của lượt chạy tay DQN, mẫu kết thúc có $\delta=-\tfrac{175}{16}$, đóng góp $-\tfrac{175}{64}$ vào bước của $\theta_{\mathrm{nh}}$ so với $\tfrac14$ của mẫu kia), Định nghĩa Huber với $\ell_\kappa^{\prime}=\operatorname{clip}(\delta,-\kappa,\kappa)$, ví dụ và phi ví dụ (cắt phần thưởng đổi mục tiêu, cắt sai số đổi bước), một bước có cắt (chỉ cắt ở $t=4$: $\theta_{\mathrm{nh}}=\tfrac{11}{32}$ thay cho $-\tfrac{129}{64}$; cắt ở mọi cập nhật của DQN trong Ví dụ 08.11: $\theta=(\tfrac38;\tfrac18)$ (Q-learning trực tuyến cắt ở mọi bước của lượt 1: $(\tfrac12;0)$)); lý do: DQN gốc cắt sai số, nên chạy DQN "như Mnih" cần nó.
13. **Ví dụ bộ tối ưu và các quan hệ.** Lô $\{\tau_1,\tau_3\}$ được chọn vì cho gradient khác không ở cả hai tọa độ; lô $t=4$ chỉ có gradient theo $\theta_{\mathrm{nh}}$ (tọa độ kia $0/0$ trong RMSProp, Adam). Quan hệ: Adam với $\beta_1=0$, bỏ hiệu chỉnh lệch là RMSProp với $\rho=\beta_2$ (khác vị trí của $\epsilon_{\mathrm{opt}}$); RMSProp của Mnih và cộng sự có thêm "gradient momentum" (dạng có tâm), ghi chú chỉ nêu tham số, không định nghĩa dạng đó. Nếu tác giả chọn phương án đủ của KN 12, bước cắt sai số trên lô $\{\tau_1,\tau_3\}$ là $(\tfrac14;-\tfrac14)$, trùng bước đầu của Adam.
    KN: D01, D03 dùng lô $\{\tau_1,\tau_3\}$; nếu có phương án đủ, trang cắt sai số dùng lô $t=4$, không dùng lô $\{\tau_1,\tau_3\}$. Điều phối viên chốt.
14. **Bài tập giáo trình ít.** Chỉ bốn bài (9.7, 9.8, 2.7, 11.1), không bài nào về bộ nhớ, mạng mục tiêu, tiền xử lý.
    KN: giữ bốn bài; mục tiêu 3–7 dựa vào "Bài tập củng cố" và deck; không thêm bài tự dựng vào `exercises.md` (BT-RL-1). Điều phối viên chốt.
15. **Số liệu.** Mọi số của mục 3 và 7 tính bằng phân số trong hai bộ script độc lập (`g1a/*.py` của vai a, `vi_du_chung.py` và `kiem_so_nguon.py` của vai b), khớp nhau ở mọi điểm chung; số của Bài tập 08.3–08.6 mới tính một lần (vai a).
    KN: G1c dựng lại toàn bộ bảng mục 3 và mục 7 ở thư mục riêng trước storyboard. Điều phối viên chốt.
16. **Tiền xử lý thành mạch cải tiến riêng.** Có thể coi chồng khung là một phần của bài toán (bước 1–3) thay cho cải tiến. Bản này đặt ở mạch 5 vì nó có giới hạn có số trước nó (mục tiêu theo $O_{t+1}$ cần quan sát đủ Markov), có phi ví dụ, và cho bài tổng hợp chỗ đứng sau mọi cải tiến; A06 chỉ nêu cỡ đầu vào.
    KN: giữ mạch 5. Điều phối viên chốt.
17. **Cách nói về kết quả thực nghiệm.** Bảng loại bỏ là điểm kiểm định cao nhất trong huấn luyện, một lần chạy mỗi tổ hợp, $10^7$ khung; Sutton và Barto ghi "46 trò" và "22 trò" ở tr. in 438, Mnih và cộng sự ghi 49 và tính lại được 23.
    KN: dẫn Mnih và cộng sự (2015); mặt trang C13 ghi đủ điều kiện "điểm cao nhất, một lần chạy"; không dùng số "hơn người ở 22/23 trò". Điều phối viên chốt.
18. **Ví dụ "mẫu liền nhau" (B10).** Hiện tượng "quên vùng cũ" của deck nguồn tr. 30 không có nguồn. B10 chỉ nêu điều tính được: sáu chuyển ở Mát làm tham lam ở Nóng thành "nhanh"; quỹ đạo có xác suất dương. Vai b có phương án khác (vòng Mát–Nóng lặp bốn lần, $\theta_{\mathrm{nh}}$ tăng không chặn), gộp mục tiêu di động với tương quan nên khó tách hai nguồn.
    KN: giữ B10 với câu chữ "tham số khớp các mẫu gần đây"; không dùng từ "quên thảm họa" (catastrophic forgetting) vì không có nguồn đã kiểm. Điều phối viên chốt.
19. **Câu hỏi A08 gần câu hỏi D09 của Bài 07.** Cùng kết luận (đặc trưng mức nóng chỉ cho "luôn chậm" hay "luôn nhanh"), đặt ở đây làm nhu cầu cho mạng Q.
    KN: giữ, viết bằng ký hiệu mạng ($\mathbf q_\theta(o)=o\,\theta$) để câu hỏi là câu hỏi về mạng không tầng ẩn; nếu storyboard gate thấy trùng, thay bằng câu hỏi về số ô của bảng Atari. Điều phối viên chốt.
20. **Mật độ và độ dài các trang listing, bảng.** C06 (listing chính ≤ 14 dòng), C08 (bảng chạy tay sáu cột), C11, C13, E03 dễ vượt trần.
    KN: C06–C07 tách thân chính và hàm con như Bài 07; C08 hiện dần theo fragment, bảng một hàng mỗi bước; nếu C13 vượt 80, chuyển hàng Space Invaders, River Raid sang ghi chú diễn giả và giữ ba trò. Điều phối viên chốt.
