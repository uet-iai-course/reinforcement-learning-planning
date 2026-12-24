# Đề xuất và câu hỏi cho tác giả: Bài 04 (Giải MDP bằng quy hoạch động), dựng lại ngày 2026-12-24/25

Theo yêu cầu chạy tự động, điều phối viên tự quyết mọi điểm để công việc không dừng. Các mục dưới đây là những chỗ thầy có thể muốn quyết lại; mỗi mục ghi rõ điều phối viên đã chọn gì.

## 1. Điểm cuối cùng

### Storyboard

Ba vòng chấm. Vòng 3 được 8,0–9,0, sau đó có một lượt sửa gọn.

### Deck

Hai chu kỳ chấm, gồm bốn vòng. Lượt sửa gọn nằm giữa vòng 3 và vòng 4.

| Mạch | Vòng 2 | Vòng 3 | Vòng 4 | Tiêu chí còn dưới 9 ở vòng 4 |
|---|---|---|---|---|
| 1. Mở đầu | 8,0–8,5 | 8,0–9,0 | 8,0–9,0 | mạch dẫn dắt 8; ý đồ, cân bằng 8,5 (trực quan hóa, từ lý thuyết đến thuật toán: miễn) |
| 2. Đánh giá chính sách | 8,5–9,0 | 8,5–9,0 | 8,5–9,0 | ý đồ, trực quan hóa 8,5 |
| 3. Cập nhật tại chỗ | 8,5–9,0 | 8,5–9,0 | 8,5–9,0 | hiểu trực quan, trực quan hóa, liên kết ví dụ–toán 8,5 |
| 4. Lặp chính sách | 8,5–9,0 | 8,5–9,0 | 8,5–9,0 | mạch dẫn dắt, trực quan hóa 8,5 |
| 5. Lặp giá trị và quy hoạch động tổng quát | 8,0–9,0 | 8,0–8,5 | 8,5 | cả bảy tiêu chí 8,5 |
| 6. Tổng kết | 8,0–8,5 | 8,0–9,0 | 8,5–9,0 | ý đồ, mạch dẫn dắt, bảng phương pháp, liên kết, cân bằng 8,5 |

Lượt sửa gọn đã làm sau lần thứ hai điểm không tăng. Vì vậy, theo quy trình, mọi mạch dừng ở vòng 4.

Báo cáo các vòng: `nhan-xet-claude-mach{1..6}-2026-12-2{4,5}-vong{1..4}.md`.

## 2. Ngoại lệ đã tự quyết

1. **Ký hiệu ngưỡng dừng.** Bài 04 dùng $\eta$ cho ngưỡng và $\varepsilon$ cho sai số, trái VP-RL-5 (ngưỡng là $\theta$), vì $\theta$ đã là góc của CartPole trong notebook. Đề xuất ghi ngoại lệ này vào `NGUYEN-TAC-HOC-PHAN.md` mục 6, nếu thầy đồng ý.
2. **Trang vượt trần đã nhận làm ngoại lệ.** Bảy trang chứng minh và hội tụ (2-04, 3-04, 4-05, 4-11, 5-03, 5-06, 5-10) nằm trong trần 50, hoặc 40 nếu có hình. Riêng 1-04 có cờ NOTECOPY.
3. **Sáu mục tiêu ở 1-03.** Quy tắc 3–5 mục tiêu xung đột NT-RL-13, vốn giữ mọi mục tiêu của ghi chú và ánh xạ bài tập theo số. Điều phối viên giữ sáu mục.
4. **Lỗi CSS dùng chung.** `reveal.css` đặt `list-style-type: decimal` cho `ol`, nên `ol type="a"` và `ol type="A"` hiện 1, 2, 3. Bài 03 cũng gặp lỗi này. Deck dùng dòng "(a) …" để tránh. Muốn sửa gốc thì phải đổi `shared/css/lecture-style.css` và đồng bộ mọi học phần.

## 3. Câu hỏi của người chấm

Điều phối viên đã kiểm từng câu. Cột "Đã chọn" ghi lựa chọn hiện tại trên deck.

| Trang | Câu hỏi | Đã chọn |
|---|---|---|
| 1-07 | Golabi (1982), Rust (1987), Simão (2009): nguồn nào có bước đánh giá một chính sách cho sẵn? Vòng trong của Rust có phải phép lặp co rồi Newton–Kantorovich không? Mô hình có bao nhiêu trạng thái quãng đường? | Giữ ba thẻ ứng dụng như ghi chú, không thêm số chưa kiểm. Cần thầy kiểm nguồn trước khi ghi "lặp vế phải" hay số trạng thái. |
| 1-06 / 4-11 | 1-06 dẫn "(Bài 03)" cho "nghiệm phương trình tối ưu thì tối ưu", còn 4-11(b) chứng minh lại. | Định lý 03.17 (Chứng nhận tối ưu) đã có ở Bài 03, nên 1-06 đúng. Đề xuất: 4-11(b) ghi "Nhắc lại: Định lý 03.17" thay cho chứng minh lại. Chưa sửa, vì deck đã khóa sau vòng 4. |
| 1-08 / 4-03 | CartPole 324 ô thuộc "Bài 03" hay "notebook Bài 04"? Hai trang ghi khác nhau. | Nên thống nhất là "notebook Bài 04". Chưa sửa. |
| 4-03 | CartPole là bài kiểm chuẩn, không phải ứng dụng thực tế. Có chấp nhận nó cho bước "ứng dụng" của mạch 4 không? | Giữ, vì 1-07 đã có ba ứng dụng có nguồn. |
| 4-01 | "mọi chính sách" ở 4-01 so với "chính sách trên trạng thái" ở 4-04 và 4-12 | Bài 02–03 quy ước chính sách là $\pi(a\mid s)$ (Định nghĩa 02.12), nên không có lỗ hổng. |
| 2-02 | $\lVert\cdot\rVert_\infty$ đã có ở Bài 03 chưa? | Đã dùng ở Bài 03, mạch nghiệm duy nhất. |
| 5-12, 5-13/14 | Theo TB25, biến thể $\gamma=0{,}9$ và =13$ có được xem là một cách tham số hóa của xe đua không? | Coi là tham số hóa của cùng ví dụ. |
| 6 | Mốc 9 của tiêu chí "Cân bằng" đòi trực giác trên ví dụ, nhưng TB32 cấm dùng số ở Tổng kết. | Coi trực giác định tính là đủ. Cần thầy xác nhận cho mọi bài. |
| 3-05 | Biểu đồ xe đua bị lớp dãy năm ô thay ở bước bấm 1. | Cố ý: hai hình không cùng hiện. |

## 4. Điểm trừ không sửa được trong giới hạn vòng cuối

Các điểm này cần thêm trang, thêm hình, thay đổi ghi chú, hoặc vượt trần mật độ.

**Từ deck (`deck-xu-ly-v3`):**
- 1-07: vì sao bài toán của Rust cần nghiệm Bellman; chưa có hình.
- 1-05 và 1-08: sự bùng nổ ^n$ mới có chữ, chưa có hình.
- 2-05: ô sai số thừa. 2-10: nhãn "chặn 73".
- 3-03: chú giải ô vàng. 3-05: mũi tên "đọc ô chưa ghi".
- 4-02: chữ lệch hình. 4-09: sơ đồ chưa mang điểm cài đặt.
- 5-03/5-04: dòng chứng minh chặn \gamma\varepsilon/(1-\gamma)$; trang đã ở trần.
- 5-07: "chưa chứng nhận" chưa vẽ. 5-08: chi phí chưa vẽ.
- 5-13/14: =13$ không có trong ghi chú.
- 6-04: $, $, $\lVert\cdot\rVert_\infty$ và hai bước ngầm của hàng 5; trang ở 60/60.

**Từ storyboard (`sb-xu-ly-vong3`, 17 mục):** các mục chính:
- 2-10: hàng chệch–phương sai; cần thêm câu nguồn vào Nhận xét 04.9 của ghi chú.
- 2-02/2-03: tính đơn điệu (a) không được dùng trên deck.
- 6-03: tách trang "Ý tưởng chứng minh: năm kết quả", tức thêm trang thứ 71.
- 3-04: tách trang hình "lượt tại chỗ co".
- 1-05/1-06: chọn tên phép tính "nhìn trước, lặp".

Danh sách đủ 17 mục:

1. 2-10: hàng chệch–phương sai (bước 8 của bài toán 1). Ghi chú không có câu nguồn; cần tác giả thêm vào Nhận xét 04.9.
2. 2-02/2-03: tính đơn điệu (a) không có chỗ dùng trên deck. Bỏ (a) hay thêm chỗ dùng là thay đổi nội dung, cần tác giả.
3. 4-03 và 6 (Mạch dẫn): ứng dụng có nguồn cho bài toán 2 (Golabi 1982 hay Rust 1987). Thêm dòng nguồn đẩy 4-03 lên trên 30, trung vị lên 30,5.
4. 6-03: nếu bảng năm hàng và hiển thị ba dòng tràn khung 16:9, phải tách trang "Ý tưởng chứng minh: năm kết quả" (71 trang). Vòng này cấm thêm trang.
5. 3-04: tách trang hình "lượt tại chỗ co" (thêm trang).
6. 6-05: dải hình "một lượt, ℓ lượt, tới hội tụ" trên bảng (hình mới); mũi tên giới hạn → hàng dưới; số tròn 2–5 khớp 6-01.
7. 4-08: mũi tên "đánh giá lại" giữa hai hàng bảng (yếu tố hình mới); "V như bảng mở đầu" (trang 39/40).
8. 4-10: góc phần tư "không giảm" trên `policy-lattice-path` (vẽ thêm vùng, không chỉ nhãn).
9. 4-12: mở rộng chữ của ba mục `ol` ("quay lại thì phải đứng yên", "Bài 03: bảng thỏa phương trình tối ưu là $v_*$"): trang 29/30 trong nhóm ≤ 30 của trung vị; ý đã nằm ở hiển thị (1).
10. 5-09: cột "sai số sau 6 lần cập nhật một ô" ($\tfrac{43}{128}$ không có trong ghi chú).
11. 5-11: lời giải nêu A, B (trang 40/40); 5-06(a) "chính sách ổn định" (trang 49/50); 5-05 "khớp tính co"; 3-06 dòng Lưu ý cho A, C (đẩy trang lên trên 30).
12. 5-07: nhãn "bảng không thuộc chính sách nào" (8 âm tiết, vượt trần 60); đường tính số 917.
13. 1-05, 1-06: nhãn mũi tên "nhìn trước, lặp" để thống nhất tên với bìa (cần tác giả chọn tên phép tính).
14. 2-04: chú giải (2) "chia ½: gấp 2" (trang 50/50).
15. 6-01: chuyển dòng Giả thiết từ 6-02 lên 6-01 (6-01 rời nhóm ≤ 30); thẻ "thuật toán chính/cải tiến", số tròn 2–5.
16. 6-06: câu thêm về giả thiết "biết $p$".
17. Thống nhất nhãn giới hạn 3 → 4 ở 1-04, 6-01, 6-04 (toàn bài, mục C).

## 5. Đồng bộ các bài sau

Sáu commit (0a5a7bc … 90c014e) đổi 75 dòng dẫn chiếu 04.k ở Bài 05–11.

Còn hai chỗ chưa đổi vì không dẫn Bài 04:
- chữ "Markov dừng" ở ghi chú Bài 09 dòng 25;
- deck Bài 11 dòng 440, "Bỏ $\pi_0$ Markov dừng".

Khi dựng lại Bài 09 và Bài 11 sẽ thống nhất hai chỗ này với Định nghĩa 02.12.
