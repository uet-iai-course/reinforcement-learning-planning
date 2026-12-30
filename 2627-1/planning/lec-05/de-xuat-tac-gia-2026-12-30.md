# Đề xuất và câu hỏi cho tác giả: Bài 05 (Dự đoán phi mô hình), dựng lại ngày 2026-12-30

Bài được làm theo quy trình NT-RL-17 (`../quy-trinh-dung-bai.md`) và yêu cầu chung của thầy ngày 2026-12-26/27. Vì chạy tự động, điều phối viên tự quyết mọi điểm. Mỗi mục dưới đây ghi rõ đã chọn gì, để thầy quyết lại nếu muốn.

## 1. Sản phẩm và commit

| Sản phẩm | Commit | Ghi chú |
|---|---|---|
| Ghi chú | d855302, 4afc7bb | 13 299 từ phần chính; 24 hình SVG mới; Nhận xét 05.24 tách cộng dồn tới cuối lượt với cập nhật trực tuyến |
| Bài tập | db89d39 | 05.7–05.15, lấy từ Sutton–Barto 5.2, 5.5, 5.9, 2.4, 6.1–6.6 |
| Storyboard | 3e20451, 6491294 | 72 trang; v5 sau bốn vòng chấm; thứ tự trang đồng bộ với deck |
| Deck | a192161, 122b273, e6fddd7 | 72 trang, năm mạch; trung vị mật độ 35 |
| Dẫn chiếu 05.k ở Bài 06, 07, 10, 11 | 231e47c, a04be83, 6ecbdb2, 32be39c | 37 dòng; bảng chi tiết trong review-log |
| Trang mục lục, viewer | 6491294, 2432636 | thẻ Bài 5 viết lại; viewer dùng tên đầy đủ "Học tăng cường và lập kế hoạch" |

## 2. Điểm cuối cùng

### Storyboard
Bốn vòng chấm cho toàn bài và từng mạch. Vòng cuối được 8,0–8,5; mạch 5 được 7,5–9,0. Cả sáu phần đứng điểm, nên dừng chấm. 22 đề xuất trình bày còn lại nằm trong bảng "Đề xuất còn lại sau vòng cuối" của `storyboard.md` §7.

### Deck
| Mạch | Vòng 1 | Vòng 2 | Vòng 3 | Vòng 4 | Tiêu chí thấp nhất ở vòng cuối |
|---|---|---|---|---|---|
| 1. Mở đầu | 7,5–8,0 | 7,5–8,5 | 7,5–8,5 | — | mạch dẫn dắt 7,5; hiểu trực quan, trực quan hóa, cân bằng, từ lý thuyết đến thuật toán 8,0 |
| 2. Monte Carlo lần ghé đầu tiên | 7,5–8,0 | 7,5–8,5 | 7,5–8,5 | — | cân bằng trực giác–chứng minh 7,5; mạch dẫn dắt, trực quan hóa, liên kết, từ lý thuyết đến thuật toán 8,0 |
| 3. TD(0) | 7,5–8,5 | 7,5–8,5 | 7,5–8,5 | — | cân bằng 7,5; hiểu trực quan, mạch dẫn dắt, liên kết, từ lý thuyết đến thuật toán 8,0 |
| 4. Cập nhật theo lô | 6,0–8,5 | 7,5–8,5 | 7,5–8,5 | 7,5–8,5 | mạch dẫn dắt 7,5; trực quan hóa, liên kết, từ lý thuyết đến thuật toán 8,0 |
| 5. Tổng kết | 7,0–8,5 | 7,0–8,5 | 7,5–8,5 | 8,0–8,5 | cân bằng trực giác–chứng minh 8,0; sáu tiêu chí khác 8,5 |

Mạch 1–3 đứng điểm lần hai ở vòng 3, mạch 4 ở vòng 4, nên dừng chấm theo quy trình §4. Mạch 5 đứng điểm lần đầu ở vòng 4. Hộp thời gian của G5 đã hết, nên điều phối viên dừng mạch 5 ở đó, không đổi chiến lược thêm. Lời giải 4-12 lộ đáp án là điểm trừ lặp lại ở mạch 4: người chấm thấy hình vì ảnh chụp mở mọi phần hiện dần (xem mục 5.4).

Chiến lược đã thử:
- Sau vòng 2 (đứng điểm lần 1 ở mạch 1, 2, 3, 5): sắp lại trang trong mạch và viết câu chuyển có lý do. Tiêu chí nhắm tới là "Mạch dẫn dắt".
- Sau vòng 3 (đứng điểm lần 1 ở mạch 4): lấy "lượt quét đi $\alpha n$ quãng tới trung bình mục tiêu" làm trực giác chung, thêm thay số, ý tưởng chứng minh co và chi phí ở trang hội tụ.

Báo cáo các vòng: `nhan-xet-{codex,claude}-mach{1..5}-2026-12-30-vong{1..4}.md`. Mạch 4–5 ở vòng 2 và vòng 4 do Claude chấm, vì Codex đứt kết nối.

## 3. Điểm thầy có thể muốn quyết lại

1. **Tính đúng của TD(0) bước hằng (đã sửa ghi chú, 4afc7bb).** Câu cũ "TD bước hằng hội tụ theo kỳ vọng về $v_\pi$" sai khi cập nhật trực tuyến. Mô phỏng trên bước ngẫu nhiên 5 trạng thái, $\alpha=0{,}15$, 20 000 lần chạy cho thấy:
   - cập nhật trực tuyến: kỳ vọng lệch khoảng $\pm0{,}04$;
   - cộng dồn số gia tới cuối lượt: lệch khoảng 0.
   Nhận xét 05.24, dòng tổng kết và Bài tập 05.15(b) nay phân biệt hai cách này.
2. **Số hiệu mới.** "Nhận xét 05.2" cũ nay là Định nghĩa 05.2 (mô hình đếm). Mệnh đề 05.20 có các phần (a)–(d), Định lý 05.12 có (a)–(c), Mệnh đề 05.27 có (a)–(b). Bài 06, 07, 10, 11 đã theo số mới. Ở Bài 06, vế $\gamma=1$ đã bị bỏ vì Định lý 05.23 chỉ phát biểu cho $\gamma<1$. Ở Bài 11, cụm "MDP thực nghiệm" đổi thành "mô hình đếm".
3. **Hình đôi trong ghi chú còn tiêu đề "Ví dụ/Phi ví dụ".** Ba hình `bootstrap-pair`, `first-visit-pair`, `mc-target-pair`. Alt text đã bỏ hai chữ này; deck dùng bản `-base` không có tiêu đề. Nếu thầy muốn bỏ cả trong hình của ghi chú thì cần sửa ba SVG.
4. **Câu hỏi 4-12 còn ba phương án.** Để giữ trần 40, phương án "tiến về trung bình mẫu" đã bỏ; câu hỏi còn ba phương án.
5. **Trang vượt trần đã nhận làm ngoại lệ.** Các trang "Hội tụ/Tính đúng/Ý tưởng chứng minh" không có hình theo NT-RL-15(b), trần 50: 2-05, 2-14, 3-13, 4-11. `deck_lint` vẫn gắn cờ SYLL40 cho bốn trang này. OBJ12 ở 2-09, 3-03, 3-04, 3-05 là cờ sai, vì dòng bắt đầu bằng "Mục tiêu". NOTECOPY ở 1-04 là tên mạch.

## 4. Đề xuất chưa làm (cần thầy quyết)

### Từ các vòng chấm deck
- **4-09:** hình đường đi của Mát qua các lượt quét: TD đi 0; 0,875; 0,922; 0,680; …; tới −0,769; Monte Carlo đi $\tfrac58(1-(\tfrac34)^k)$. Hình cho thấy TD gần $v_\pi$ hơn sau hai lượt quét, còn ở giới hạn thì thứ tự đảo lại. Chưa làm vì chiến lược của lượt này không vẽ hình mới, và ghi chú chưa có các giá trị này.
- **4-02:** nền ví dụ dùng TD trực tuyến với cùng $\alpha=\tfrac18$ (hai thứ tự cho Nóng −2,24 và −2,07), thay cho bản chép lại 4-01 với $\alpha=\tfrac12$.
- **4-11:** con số "23 lượt quét giảm sai lệch 100 lần" ($(13/16)^{23}<0{,}01$). Ghi chú chưa có số này.
- **5-01:**
  - mũi tên nối "TD theo lô: giá trị mô hình đếm" về mốc mô hình đếm ở khối bài toán;
  - phóng hình tới khoảng 85% chiều ngang;
  - nhãn "tần suất có thể sai" treo vào hộp "mốc: mô hình đếm".
- **Mạch 1:** đặt trang ứng dụng (1-09) trước trang mô hình đếm (1-08). Biên tập viên giữ thứ tự cũ theo NT-RL-14 bước 2.
- **AlphaGo:** người chấm đề nghị dẫn thêm Silver và cộng sự (2016), *Nature* 529, cho số 30 triệu thế cờ. Ghi chú hiện dẫn Sutton–Barto §16.6 cho chi tiết này.

### Từ storyboard
22 mục trong `storyboard.md` §7, bảng "Đề xuất còn lại sau vòng cuối". Phần lớn là sửa nhãn hình hoặc thêm hình mới. Trong đó có hai mục về ghi chú:
- hai phi ví dụ của bài toán ở 1-06–1-09;
- lý do ô gộp mất tính Markov.
Hai mục này ghi chú hiện chưa có (NT3).

### Từ người viết storyboard
- Phi ví dụ "luôn chọn chậm" và "bỏ tự chuyển" cho bài toán dự đoán.
- Hình quỹ đạo của cập nhật theo lô.
- Biểu đồ cột độ lệch chuẩn theo số lượt (2-15).
- Các điểm dao động khi $\alpha=\tfrac12$ trên một thang chung (4-12): 0; 3,50; −6,25; 5,28; −7,30; 6,27; −8,34.

## 5. Việc của workspace (không thuộc Bài 05)

1. **Viewer ghi chú:** hình hiện 900 px trong khung 808 px, do quy tắc `min-width: 900px` của CSS học phần. Đề xuất bỏ `min-width` cho `figure img` của viewer.
2. **`ol[type="A"]`:** deck 03 cần CSS cho chữ hoa; deck 05 dùng `type="a"`, vì quy tắc CSS hiện có khớp cả hai.
3. **Nhãn số phương trình chồng chữ ở 390 px** trong một số công thức có `\tag`.
4. **Ảnh chụp chấm điểm mở mọi phần hiện dần** (`Reveal.slide(h,v,99)`), nên người chấm luôn báo "lộ đáp án" ở trang câu hỏi. Đề xuất `codex_review.py` chụp thêm trạng thái trước lời giải cho các trang "Câu hỏi:".
5. **Codex đứt kết nối** ở vòng 2 và vòng 4. `--engine auto` chuyển sang Claude được, nhưng mỗi lần mất khoảng 20 phút chờ.

## 6. Câu hỏi còn mở từ bài trước
- Bài 01: có bỏ H1–H7 khỏi bảng hệ quả trong ghi chú không? (đã hỏi ngày 2026-12-27)
