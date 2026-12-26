# Đề xuất chờ tác giả: Bài 01 dựng lại theo GC-RL-22 (2026-12-27)

Bài 01 đã dựng lại xong: dàn ý, ghi chú, bài tập, storyboard và deck 72 trang. Kèm theo là các sửa dẫn chiếu ở Bài 02–11. Theo luật dừng, việc chấm deck dừng sau vòng 5 vì nhiều mạch đứng điểm lần hai.

Các mục dưới đây là đề xuất của người chấm mà điều phối viên không tự làm, vì chúng thuộc một trong ba loại:
- đổi cấu trúc (thứ tự trang, thêm hoặc gộp trang);
- trái một luật đã có;
- đòi sửa ghi chú trước.

Thầy chọn mục nào, em làm mục đó.

## 1. Điểm cuối của deck (vòng 5)

| Mạch | Ý đồ | Hiểu | Dẫn dắt | Trực quan | VD–toán | Cân bằng | Kết quả |
|---|---|---|---|---|---|---|---|
| 1 Mở đầu | 9 | 8,5 | 9 | 8,5 | 9 | 9 | **đạt** (luật mạch mở đầu) |
| 2 Tác tử, môi trường, tín hiệu học | 8,5 | 8,5 | 8 | 8,5 | 9 | 8,5 | đứng điểm |
| 3 Phần thưởng, lợi tức | 8,5 | 8,5 | 8,5 | 8,5 | 8,5 | 9 | đứng điểm |
| 4 Chính sách, giá trị, mô hình | 9 | 8,5 | 9 | 8,5 | 9 | 9 | gần đạt |
| 5 Ứng dụng | 9 | 8,5 | 8,5 | 8,5 | 9 | 9 | đứng điểm |
| 6 Giả thuyết phần thưởng, các phần | 8,5 | 8,5 | 8 | 8,5 | 9 | 8 | đứng điểm |
| 7 Tổng kết | 9 | 9 | 9 | 8,5 (bảng) | 9 | 9 | gần đạt |

Các báo cáo nằm ở `nhan-xet-*-mach?-2026-12-2[67]-vong{1..5}.md`. Nhật ký xử lý nằm ở `review-log.md`, mục "Dựng lại theo GC-RL-22".

## 2. Đề xuất cấu trúc (cần thầy quyết)

**S1. Thứ tự mạch 2** (tiêu chí "dẫn dắt" đang 8). Đề xuất của người chấm:
- gộp 2-01 với 2-02;
- tách 2-08 thành hai trang "Tín hiệu học" và "Ba dạng học", đặt trang thứ hai trước 2-13;
- dời 2-12 lên sau 2-07;
- đặt 2-11 trước 2-10.

Lý do: robot xuất hiện ở 2-03 và $S_t$ dùng ở 2-04, cả hai trước định nghĩa ở 2-06.

**S2. Gộp 6-07 với 6-09** thành trang "Hệ quả của giả thuyết và bảy phần" (tiêu chí "dẫn dắt" mạch 6 đang 8). Trang được giải phóng dùng cho "Ý tưởng chứng minh: trộn ô 4 và ô 6 ở $p'$", kèm đồ thị và $\mathbb E_{\text{trộn}}=\tfrac12\mathbb E_4+\tfrac12\mathbb E_6$.

**S3. Trang riêng cho phần thưởng trễ** (mạch 3), đủ khung GC-RL-23. Deck đang ở trần 72 trang, nên phải gộp hoặc bỏ một trang khác.

**S4. Trang định nghĩa riêng "mô tả một ứng dụng"** (mạch 5), đặt trước 5-01. Cũng vướng trần 72.

**S5. Gộp hai trang mục tiêu** 1-03 và 1-04. Kèm theo, huy hiệu khối trên trang mục tiêu cần thêm một lớp CSS.

**S6. Thứ tự trong mạch 3:**
- chuyển định nghĩa lượt từ 3-04 sang 3-03;
- đưa bảng ứng dụng 3-09 lên trước 3-07;
- đổi thứ tự hiện dần ở 3-06, vì lời giải hiện trước câu hỏi.

## 3. Đề xuất đòi sửa ghi chú trước

**N1. Định nghĩa 01.5 (tín hiệu học):** mở rộng để bao cả học không giám sát. Trang 2-08 chép đúng định nghĩa này.

**N2. Bài tập 01.2(d):** đổi thành "Mỗi kỳ, sinh viên chọn cách học, rồi dựa điểm cuối kỳ để chọn lại kỳ sau."

**N3. Tình huống 01.4 (quảng cáo):** người chấm muốn bảng 3-09 phân loại theo cách cộng lợi tức, với quảng cáo $T=1$ và bỏ DQN. Ghi chú hiện mô tả quảng cáo với nhiều lần ghé.

**N4. Nhận xét 01.18, H5:** cột "vì" của H5 đổi thành "quá nhiều hành động để so", thay cho "$\mathbb E_\pi[G_0]$ đổi theo $\pi$".

**N5. Câu hỏi trung tâm ở 1-07:** muốn mở rộng thì sửa ghi chú trước, vì NT11 buộc dùng câu hỏi của ghi chú.

## 4. Câu hỏi về ký hiệu và luật

**K1.** Nước của O được ghi "O 1" ngay cạnh quan sát $O_1$. Có nên đổi một trong hai cách ghi không?

**K2.** Trang 2-07 (phân loại môi trường) còn hai ô trống. Có hai cách:
- điền bằng biến thể robot (người vẽ đã có `phan-loai-moi-truong-deck-chua-xet.svg`);
- để trống như hiện nay.

**K3.** Trang 7-04 (Bài tập về nhà): có rút tên mạch trong cột "mạch" không? Lint báo CELL6.

**K4.** Trang 7-02 (Tổng kết): người chấm muốn chú thích tiếng Việt dưới dấu ngoặc của công thức. Luật cấm chữ Việt trong `\text{}`, nên hiện chưa làm.

## 5. Sửa hình còn lại (không cần quyết, làm được nếu thầy muốn tăng "trực quan hóa")

Mạch 2–6 còn khoảng 15 đề xuất về màu, nhãn và phóng to hình. Ví dụ:
- 2-10: tô ô "gán công" cùng màu với ô "gộp thưởng";
- 4-11: nhãn "ví dụ"/"phi ví dụ";
- 5-02: tô hàng InstructGPT.

Danh sách đầy đủ: `g5/xu-ly-bien-tap-deck-v6.md` (trong scratchpad), tóm ở bảng mục "Chờ tác giả".

## 6. Ngoài Bài 01

- "Định nghĩa 02.12" đã đổi thành "Nhận xét 02.12" ở Bài 02–05, 09 và 11.
- Có 44 dẫn chiếu 01.k ở Bài 02 và Bài 11, xử lý như sau: 21 giữ nguyên, 16 đổi số, 7 viết lại.
- Bài 02 đổi $L=5$ thành $L=4$.

Các đề xuất ghi chú cũ về kỳ vọng và truy hồi ở Bài 02, 03 (`de-xuat-tac-gia-2026-12-23.md`) vẫn chờ thầy quyết.
