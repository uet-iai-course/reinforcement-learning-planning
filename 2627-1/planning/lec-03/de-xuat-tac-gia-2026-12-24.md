# Đề xuất và câu hỏi cho tác giả: Bài 03 (Phương trình Bellman), dựng lại ngày 2026-12-24

Điều phối viên tự quyết mọi điểm để công việc không dừng, theo yêu cầu chạy tự động. Các mục dưới đây là những chỗ thầy có thể muốn quyết lại. Mỗi mục ghi rõ điều phối viên đã chọn gì.

## 1. Điểm cuối cùng

### Storyboard

Ba vòng chấm. Vòng cuối được 8,0–9,0, sau đó có một lượt sửa gọn.

### Deck

Hai chu kỳ chấm, gồm bốn vòng, rồi một lượt sửa gọn.

| Mạch | Vòng 4 | Kết luận |
|---|---|---|
| 1. Mở đầu | 9,0 mọi tiêu chí | đạt |
| 2. Phương trình Bellman kỳ vọng | 9,0 mọi tiêu chí | đạt |
| 3. Nghiệm duy nhất | 8,5–9,0 | đứng điểm lần 2 |
| 4. Giải hệ tuyến tính | 8,5–9,0 | đứng điểm lần 2 |
| 5. Thứ tự và giá trị tối ưu | 9,0 mọi tiêu chí | đạt |
| 6. Phương trình Bellman tối ưu | 8,5–9,0 | đứng điểm lần 2 |
| 7. Tổng kết | 8,5–9,0 | đứng điểm lần 2 |

Các tiêu chí còn 8,5 ở vòng 4, trước lượt sửa gọn:

| Mạch | Tiêu chí còn 8,5 |
|---|---|
| 3 | mạch dẫn dắt, trực quan hóa, liên kết ví dụ–toán |
| 4 | ý đồ, hiểu trực quan, liên kết, cân bằng |
| 6 | ý đồ, hiểu trực quan, mạch dẫn dắt, trực quan hóa, liên kết |
| 7 | ý đồ, liên kết |

Các báo cáo nằm trong thư mục này: `nhan-xet-claude-mach*-vong{1..4}.md`, `nhan-xet-claude-storyboard-*`.

## 2. Đề xuất người chấm nêu lại nhiều lần mà điều phối viên bác

- **Cận sai số $e/(1-\gamma)$ trên mặt trang ở mạch 4.** Bác theo P1: ghi chú không chứng minh cận này. Nếu thầy muốn đưa vào, ghi chú cần thêm một mệnh đề.
- **Thêm mũi tên vào bảng ở trang 7-04.** Bác vì VP10 và trần mật độ.
- **Cây $q_*$ ở trang 6-07.** Bác vì trần trang có hình.
- **Chuyển Bài tập 03.14 sang mạch Tổng kết.** Bác: giữ 03.14 ở cuối mạch 6 theo storyboard; `exercises.md` đã sửa theo.

## 3. Câu hỏi còn mở (T1–T18, trích từ các bảng xử lý storyboard)

- **T1** (mạch 1; toàn bài): Trang ứng dụng 1-08 có được ghi nguồn trên mặt trang không? Bản này ghi nguồn ở đầu cột. `AGENTS.md` dòng 352 chỉ cấm nguồn ở chân từng trang
- **T2** (mạch 2): Trang vận dụng "chọn đều ở Mát", nếu thêm, trùng một nửa Bài tập 03.1(a). Giữ hay sửa đề? Trang chưa thêm (dòng 13)
- **T3** (mạch 4): Trang "Bài tập: …" không có lời giải mà có hình dùng trần nào, 60 hay 30? 4-10 đang 59
- **T4** (mạch 4; toàn bài): Trang "Hội tụ: …" theo NT-RL-15(b) có trần 50, nhưng `deck_lint.py` cho 40. Sửa lint hay giữ 40? 4-08 đang 30
- **T5** (mạch 5): Mạch 5 là phần mở của cải tiến (bước 9) hay mạch khái niệm của bài toán điều khiển? `data-mach` và phần đầu storyboard đang ghi khác nhau
- **T6** (mạch 5): Định nghĩa $q_*$ đặt ở 5-04 (theo Định nghĩa 03.14 của ghi chú) hay ở trang mạch 6 dùng nó?
- **T8** (mạch 7): Dòng "Bài 04: …" ở trang tài liệu tham khảo có thuộc lệnh cấm nêu tên bài sau không?
- **T9** (mạch 7): Ký hiệu nội dòng trong ô bảng của trang tổng kết có được miễn luật "≤ 4" không? `dem_mat_do.py` không tính ô bảng là ký hiệu nội dòng
- **T10** (toàn bài): Câu hỏi trung tâm có nên mở rộng thành "… giá trị của một chính sách, và của chính sách tốt nhất?" không? Đây là thay đổi ghi chú
- **T11 (mạch 1).** TB20 đặt "Vấn đề trung tâm" ngay sau ví dụ mở bài, nên `L03-1-07` chen giữa ví dụ `L03-1-06` và ứng dụng `L03-1-08`. Dời nó ra cuối mạch 1 giữ bước 1–3 của NT-RL-14 liền nhau. TB20 có bắt buộc không?
- **T12 (mạch 4, toàn bài câu hỏi 4).** Ví dụ 03.6 của ghi chú giải hệ $2\times2$ của $\pi_1$ bằng nghịch đảo; storyboard vòng 2 giải cùng hệ bằng khử Gauss trên trang ý tưởng `L03-4-01` (cùng số, cùng cách với Thuật toán 03.11 và `np.linalg.solve`), nghịch đảo đọc ở ghi chú diễn giả. Giữ như vậy, hay sửa Ví dụ 03.6 của ghi chú sang khử Gauss cho khớp?
- **T13 (mạch 6).** Bài tập 03.8 (S&B 3.25–3.28) trên `L03-6-11` là đúng hai đẳng thức của Hệ quả `L03-6-07`. Giữ 03.8 cho trang bài tập cuối mạch, hay đổi sang 03.12 (S&B 3.29)?
- **T14 (toàn bài).** Câu tự kiểm tra 1 của ghi chú §1.1 so $\mathbb E[R_1]$ với $\mathbb E[R_2]$ dưới chọn đều; phép so này cũng khác nhau dưới $\pi_1$ ($2$ và $1{,}5$). Có sửa ghi chú cho khớp `L03-1-09` (thêm $\mathbb E[R_3]=-\tfrac3{16}$, so với $\pi_1$ giữ $1{,}5$ từ bước hai) không?
- **T15 (mạch 5).** `L03-5-04` đặt cùng lúc $v_*$ và $q_*$ (một Định nghĩa 03.14). Cặp này có tính là một phần tử mới (TB11) không? Nếu không, $q_*$ dời sang trang mạch 6 dùng nó.
- **T16.** Các hình mới mà người chấm vòng 3 đề xuất. Mỗi hình nâng tiêu chí Trực quan hóa nhưng thêm một tệp sau khi hình bản 3 đã chốt:
- **T17.** `L03-6-04`: thêm dòng "Chọn một hành động mỗi trạng thái: được chính sách tất định." (toàn bài D3). Dòng này cho hàng "$\lvert\mathcal A\rvert^n$ tất định" ở `L03-6-09` có lý do, nhưng đưa trang từ 26 lên 38 và làm trung vị vượt 30. Tác giả có chấp nhận không?

T7 (vị trí 03.14) và T18 (sửa nhãn trên hình đã vẽ) đã xử lý xong trong G5–G6.

## 4. Đề xuất ngoài bài

- **Trình xem tài liệu ở 390 px:** số phương trình đè lên công thức trong ghi chú Bài 01–03. Đếm được: Bài 01 5/5, Bài 02 7/9, Bài 03 9/11. Ở 1280 px chỉ còn 0–1 chỗ. Cần sửa CSS của trình xem (tệp chung `material-viewer.css`), nên đề xuất chờ thầy duyệt.
- **Trình xem báo lỗi CSP với script nội dòng.** Lỗi có từ trước, không do đợt này.
- **`deck_lint.py`:**
  - Báo NOTECOPY khi tên mạch trên trang "Nội dung" trùng tiêu đề mục trong ghi chú. Điều phối viên coi đây là báo sai.
  - Áp trần 40 cho trang "Hội tụ" trong khi NT-RL-15(b) cho 50 (T4).
- **Việc để lại cho bài sau,** ghi trong `nhat-ky/dung-lai-rl-plan.md`:
  - Bài 04: Tình huống 03.2 không còn hai số 84,47 và 95,38; thống nhất thuật ngữ "chính sách Markov dừng".
  - Bài 10: dòng ~1042 dẫn Định lý 03.10 để chặn $|v_\pi|$, nhưng định lý mới không còn kết luận đó.
- **Hình không còn được dẫn:** 20 tệp `img/lec-03/robot-*.svg` của bản cũ. Điều phối viên chưa xóa, chờ thầy xác nhận.
