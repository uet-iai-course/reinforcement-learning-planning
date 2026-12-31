# Đề xuất và câu hỏi cho tác giả: Bài 09 (DQN kép và gradient chính sách), dựng lại 2026-12-31 → 2027-01-01

Dựng lại theo quy trình NT-RL-17 (G1–G6), bắt đầu 18:46 ngày 2026-12-31, theo quy tắc điều phối mới của thầy (2026-12-31): tối đa hai vòng chấm mỗi phần, effort theo vai. Tệp này gom các điểm cần thầy quyết, các góp ý còn lại khi dừng chấm, và các lệch giữa deck với ghi chú.

## 1. Sản phẩm và commit

| Sản phẩm | Commit | Ghi chú |
|---|---|---|
| Dàn bài | 63219c5 | `outline.md`; năm mạch, ví dụ chung xe đua nối Ví dụ 08.11; đồng bộ với deck cuối ở G6 |
| Ghi chú | 5b56f2c | khoảng 18 800 từ (`wc -w`) |
| Bài tập | 5a27d07 | 09.12–09.16 từ Sutton và Barto (2018) |
| Storyboard | ea96c3e, lượt G6 | 71 trang ở v3; đồng bộ với deck cuối (72 trang) ở G6 |
| Deck | 10236c2 | 72 trang, năm mạch (13/22/16/14/7); trung vị mật độ 35; 19 trang có hình |
| Dẫn chiếu 09.k ở Bài 10, 12 và hai notebook Bài 09 | commit G6 | đối chiếu theo nội dung với bản ghi chú trước 5b56f2c |

## 2. Điểm cuối cùng

Thứ tự tiêu chí: ý đồ của mạch / hiểu trực quan thuật toán / mạch dẫn dắt / trực quan hóa / liên kết ví dụ–toán / cân bằng trực giác–chứng minh / từ lý thuyết đến thuật toán (mạch 5: câu hỏi trung tâm, bảng phương pháp, câu hỏi tự kiểm tra thay ba tiêu chí 2, 4, 7). Cả hai phần đều do Claude CLI chấm thay Codex.

### Storyboard (chốt sau hai vòng)

| Phần | Vòng 2 |
|---|---|
| Toàn bài | 8 / 8 / 7,5 / 8 / 8,5 / 8,5 / 8,5 |
| Mạch 1 | 7,5 / 7,5 / 7,5 / 7,5 / 8 / 7,5 / 7,5 |
| Mạch 2 | 8 / 8,5 / 8 / 8 / 8,5 / 8 / 8,5 |
| Mạch 3 | 8 / 8 / 7,5 / 8 / 8 / 8 / 8 |
| Mạch 4 | 8 / 8 / 7,5 / 8 / 8 / 7,5 / 8 |
| Mạch 5 | 8 / 7,5 / 7,5 / 7,5 / 7,5 / 7,5 / 8,5 |

### Deck (chốt sau hai vòng; lượt sửa cuối chưa được chấm lại)

| Mạch | Vòng 1 | Vòng 2 |
|---|---|---|
| 1. Mở đầu | 7,5 / 7,5 / 7 / 7,5 / 7,5 / 8 / 7,5 | 8,5 / 8 / 8 / 7,5 / 8 / 8 / 8 |
| 2. Chệch dương của phép cực đại và DQN kép | 8 / 8 / 7,5 / 8 / 7,5 / 8,5 / 8 | 8,5 / 8,5 / 8,5 / 8,5 / 8,5 / 9 / 8,5 |
| 3. Chính sách tham số hóa và định lý gradient chính sách | 8 / 8 / 7,5 / 8 / 8,5 / 8,5 / 8 | 8,5 / 8,5 / 8 / 8 / 8,5 / 8,5 / 8,5 |
| 4. REINFORCE | 8 / 8 / 7,5 / 7,5 / 8,5 / 8 / 8,5 | 8,5 / 8,5 / 7,5 / 7,5 / 8,5 / 8,5 / 8,5 |
| 5. Tổng kết | 8 / 7,5 / 7 / 7 / 7,5 / 7,5 / 8 | 8,5 / 8,5 / 8 / 8 / 8 / 7,5 / 8,5 |

Sau mỗi lượt sửa có một lần kiểm độ chính xác (ba lần; lần cuối 24/24 số bằng script và khoảng 210 số tay khớp). Không còn mục chặn bàn giao, nghiêm trọng hay trung bình nào mở. Báo cáo chấm: `nhan-xet-claude-machK-2026-12-31-vong1.md`, `nhan-xet-claude-machK-2027-01-01-vong2.md`.

Lý do còn dưới 9:
- Trần 72 trang và trung vị 35 không cho thêm trang hay hình lớn: người chấm muốn thêm hình cho chạy tay, tính không chệch và hội tụ ở mạch 4, hình đường cong Atari ở 1-07 (ghi chú không có số liệu để vẽ).
- Khung năm mạch (mục 3, câu 1) bị cả năm báo cáo nêu.
- Nguồn ngoài ghi chú (Silver và cộng sự 2016 cho AlphaGo) bị bác theo NT3.

## 3. Điểm thầy có thể muốn quyết lại

1. **Khung mạch.** Bài toán 1 dồn tính chất, thuật toán và cải tiến (Q-learning kép) vào mạch 2; bài toán 2 tách tính chất (mạch 3) và thuật toán chính (mạch 4). NT-RL-14 ghi "một mạch tính chất + thuật toán chính, rồi một mạch cải tiến". Em giữ năm mạch vì tách thêm sẽ thêm trang tiêu đề và vượt 72 trang. Thầy có duyệt đây là biến thể hợp lệ không?
2. **Nhãn "Phi ví dụ:"** dùng ở 2-03, 2-13, 3-03, 3-04, 3-08, 4-08 như deck 08, nhưng không có trong danh sách nhãn được phép của `CLAUDE.md`. Đề xuất thêm chính thức vào danh sách (NT19 và danh sách nhãn của học phần).
3. **Số hiệu kết quả trên mặt trang.** "(Mệnh đề 09.2)" còn ở 2-04, "(Mệnh đề 09.16)" ở 3-08, 3-11; quy tắc học phần cho tối đa một lần mỗi trang. Người chấm đề nghị thống nhất cả mạch (giữ hết hoặc bỏ hết).
4. **Ranh giới với Bài 10.** Trang tài liệu 5-06 và trang 4-07 nêu "đường cơ sở (baseline) trừ khỏi lợi tức để giảm phương sai" trong một mệnh đề. Thầy có coi đây là quá phạm vi "chỉ gọi tên" không?
5. **Trần 4 ký hiệu nội dòng** (TB11) bị vượt ở 3-05, 3-08, 3-09, 3-10, 3-12 và các trang bài tập 4-11, 4-12. Tách trang thì vượt 72. Thầy chấp nhận mật độ ký hiệu này, hay muốn bỏ một trang (ứng viên: 3-12, định lý theo phân bố chiếm dụng) để tách?
6. **Thứ tự bước đánh giá ở mạch 4**: deck đi không chệch → phương sai → chệch → hội tụ kèm chi phí; NT-RL-14 liệt kê điểm bất động và hội tụ → chệch–phương sai → chi phí. Thứ tự trong ngoặc có bắt buộc không?
7. **Ký hiệu "Q" cho trạng thái Quá nhiệt** (1-02) trùng chữ với $Q_\theta$ trên cùng trang. Đây là quy ước từ Ví dụ 08.11; đề xuất giữ.
8. **"Mệnh đề 09.16" và "Bài tập 09.16"** cùng số (hai bộ đếm riêng theo GC-RL; đúng quy tắc, nhưng người chấm hỏi lại).

9. **Notebook Bài 09 sau khi ghi chú viết lại** (từ lượt đồng bộ dẫn chiếu G6; bảng đối chiếu trong `review-log.md`):
   - Các ô kiểm tay của hai notebook vẫn dùng bài toán hai hành động của ghi chú cũ; ghi chú mới dùng ví dụ chung xe đua. Có viết lại ô kiểm theo xe đua không?
   - Hai khẳng định trong notebook mất chỗ dựa trong ghi chú mới: Định lý 09.20 vẫn đúng theo lượt cho chính sách theo quan sát không Markov (ô 44, 64; đoạn "Phạm vi" cũ đã bỏ) và lưới năm ô (ô 43). Đã bỏ phần trỏ số; nội dung chờ thầy quyết.
   - Tình huống 09.1 của ghi chú ghi Lunar Lander 137,4 so với 187,3; ô 39 của notebook cartpole in 124,6 so với 184,3 (trên `SEL_SEED`). Có thể là hai thước đo khác nhau, cần kiểm khi chạy lại notebook.
10. **Ký hiệu đặc trưng**: Bài 10 viết đặc trưng softmax là $\phi(s,a)$, Bài 09 mới viết $x(s,a)$ và sở thích $h$. Chưa đổi Bài 10 (ký hiệu nội bộ của bài đó); đề xuất đổi khi dựng lại Bài 10.

## 4. Lỗi đã sửa ngoài deck (cần thầy biết)

- **Hình `softmax-vs-greedy.svg` của ghi chú** (và bản deck) đặt chấm đặc tại hiệu 0 ở mức 0,9. Ghi chú quy ước hòa thì chọn hành động đứng trước, tức chậm (dòng 319), nên xác suất chọn nhanh tại 0 là $\varepsilon/2=0{,}1$. Đã đổi chấm đặc xuống 0,1, chấm rỗng lên 0,9, dời nhãn $\varepsilon/2$, $1-\varepsilon/2$ và sửa mô tả. Đây là sửa hình của ghi chú đã đăng (commit 10236c2).

## 5. Góp ý trình bày còn lại (không làm vì đã dừng chấm)

- Mạch 1: người chấm muốn hình đường cong Atari (1-07; ghi chú không có số liệu) và đề nghị cho trang ứng dụng 1-07 mô tả DQN kép trong một vế trước khi mạch 2 giới thiệu.
- Mạch 2: vẽ quá trình "chép trễ" và "gần độc lập" (2-09, 2-18); nối đồng xu và dòng $Q_1+Q_2$ của Q-learning kép với giả thiết độc lập (2-15, 2-16).
- Mạch 3: hình thanh cho ba cách tính $\nabla J(0)$ ở 3-13.
- Mạch 4: câu hỏi 4-10 gần trùng bài tập tổng hợp 4-12(c); hình cho tính không chệch (4-06); dòng 2.4 của listing dùng $\alpha$ cố định, khác giả thiết $\alpha_k$ của kết quả hội tụ (đã ghi trên 4-09 là nằm ngoài giả thiết).
- Mạch 5: thêm dòng Ký hiệu vào bảng tổng kết 5-01 (trang ở 79/80).

## 6. Ghi chú kỹ thuật

- Viewer: lỗi CSP trên console và `min-width` 900 px của viewer có từ trước, không thuộc Bài 09.
- Deck được viết song song bởi bốn biên tập viên trên tệp phần rồi ghép; tệp phần đã xóa.
- Đã xóa `img/lec-09/reinforce-three-steps-slide.svg`, `anchor-max-deck-slide.svg` (deck không còn dùng). `anchor-max-l2…l4.svg` còn trong repo, chỉ dàn bài và storyboard nhắc tới.
