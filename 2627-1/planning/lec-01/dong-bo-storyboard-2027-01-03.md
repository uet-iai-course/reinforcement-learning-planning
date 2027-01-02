# Bài 01: đồng bộ tệp kế hoạch với deck đã duyệt

## Đồng bộ storyboard và outline sau khi duyệt (2027-01-03)

Tác giả duyệt deck Bài 01 ngày 2027-01-03 và yêu cầu "Đồng bộ storyboard.md và outline.md với deck mới." Lượt này chỉ sửa hai tệp kế hoạch; deck, ghi chú, `exercises.md` và các tệp nguyên tắc không đổi. Deck là nguồn: cấu trúc lấy bằng script từ `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` (mã trang, tiêu đề h2, hash `#/h/v` đếm từ 1, `data-buoc`, `data-mach`, tệp hình), chạy hai lần (đầu và cuối lượt); lần hai chỉ khác tên mạch 5 do tác giả đổi giữa lượt.

Bản trước lượt: `scratchpad/storyboard.before-duyet01.md`, `scratchpad/outline.before-duyet01.md` của phiên (storyboard 1 400 dòng, 72 trang, bảy mạch; outline 720 dòng, mã chữ A–G, 70 trang).

### Số đếm

| | Deck | Storyboard |
|---|---:|---:|
| Trang | 71 | 71 mục đúng mã, tiêu đề và hash |
| Mục "bỏ" | — | 7 |
| Tổng mục `####` | — | 78 |
| Mạch | 6 | 6 |
| Tệp hình deck dùng | 105 (đều có trong `img/lec-01/`) | mục 5 liệt kê đủ |

### Mục thêm (trang mới của lượt 2027-01-02/03)

- `L01-2-06b` Quan sát đầy đủ và quan sát một phần (tách từ `L01-2-06`, trang tràn).
- `L01-3-07b` Ví dụ: tính lùi lợi tức của robot (ví dụ tính tay của mạch 3, NT23).
- `L01-3-08b` Phiên không giới hạn độ dài (tác giả, B5).
- `L01-4-12b` Khi mô hình sai (tác giả: "thêm một trang 'Khi mô hình sai'").
- `L01-5-04` Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ (tác giả: ứng dụng "phong phú").
- `L01-6-06b` Khi giả thuyết không hợp lý, lợi tức kỳ vọng (tách từ `L01-6-06`).

### Mục "bỏ" (trang không còn trong deck)

- `L01-1-02` Tiên quyết và quy ước (tác giả 2027-01-02).
- `L01-1-04` Mục tiêu học tập, trang 2 (gộp vào `L01-1-03`).
- `L01-4-08` Hàm giá trị: ví dụ và phi ví dụ (lượt tự động mạch 4).
- `L01-6-00` tiêu đề mạch 6 cũ (gộp mạch 5–6).
- `L01-6-07` Hệ quả của giả thuyết (trùng lớp nền của hình "Bảy phần của học phần").
- `L01-6-08` Bài toán chọn lặp lại một bước (khái niệm mới trong Tổng kết, NT15; định nghĩa ở lại ghi chú).
- `L01-6-11` Bài tập: cải tiến người chơi X học bảng (tác giả: "bỏ slide này").

Mục storyboard cũ không có trang tương ứng và không thành mục "bỏ": không có. Mã chữ `L01-A` … `L01-G` của outline cũ được thay bằng mã trang thật.

### Đổi tiêu đề (tiêu đề storyboard cũ → tiêu đề deck)

| Mã | Cũ | Mới |
|---|---|---|
| `L01-1-06` | Bài toán quyết định tuần tự: thế cờ $p$ | Một ván Tic-tac-toe |
| `L01-2-01` | Ai chọn nước ở thế cờ $p$ | Quyền quyết định |
| `L01-2-05` | Ví dụ: dãy tương tác của ván X 4, O 1, X 6 | Ví dụ: dãy tương tác của một ván |
| `L01-2-07` | Môi trường: hai cách phân loại | Phân loại môi trường |
| `L01-2-08` | Ba dạng tín hiệu học | Phần thưởng và nhãn |
| `L01-2-09` | Tín hiệu học ở thế cờ $p$: ví dụ và phi ví dụ | Tín hiệu học |
| `L01-2-11` | So sánh: tác tử, môi trường, tín hiệu học trong ba hệ thống | Ba hệ thống Học tăng cường |
| `L01-2-12` | Câu hỏi: tác tử hay môi trường | Câu hỏi: ranh giới giữa tác tử và môi trường |
| `L01-3-01` | Kết quả của ván ghi bằng con số nào | Phần thưởng của một bước |
| `L01-3-02` | Phần thưởng | Tính chất của phần thưởng |
| `L01-3-03` | Phần thưởng: ví dụ và phi ví dụ | Nhận dạng phần thưởng |
| `L01-3-04` | Một phần thưởng không phân biệt nước 1 với nước 4 | Phiên và phần thưởng trễ |
| `L01-3-06` | Lợi tức: ví dụ và phi ví dụ | Câu hỏi: lợi tức ở cuối phiên |
| `L01-3-07` | Ví dụ: tính lợi tức ngược bằng hệ thức truy hồi | Hệ thức truy hồi của lợi tức |
| `L01-3-08` | Cận của lợi tức trên lượt hữu hạn | Cận trên của lợi tức |
| `L01-4-01` | Quy tắc chọn nước ở mọi thế cờ | Quy tắc chọn nước |
| `L01-4-03` | Chính sách: ví dụ và phi ví dụ | Nhận dạng chính sách |
| `L01-4-04` | Chính sách ngẫu nhiên và chính sách tất định | Chính sách tất định |
| `L01-4-05` | Thế cờ $q$ tốt đến đâu cho X | Thế cờ tốt đến đâu cho X |
| `L01-4-07` | Ví dụ: giá trị của $q$ dưới ba chính sách | Ví dụ: giá trị của thế cờ dưới ba chính sách |
| `L01-4-09` | Tính trước bốn kỳ vọng cần biết gì về O | Hàm giá trị phụ thuộc luật của môi trường |
| `L01-4-11` | Mô hình: ví dụ và phi ví dụ | Chính sách, giá trị và mô hình |
| `L01-4-12` | Mô hình sai có thể dẫn tới nước sai | Lập kế hoạch |
| `L01-4-13` | So sánh: chính sách, giá trị, mô hình trong AlphaGo và DQN | Có mô hình và phi mô hình |
| `L01-4-14` | Câu hỏi: bảng xác suất thắng là gì | Câu hỏi: bảng tỉ lệ thắng |
| `L01-4-15` | Bài tập: chơi luôn tham lam | Bài tập: tham lam và thăm dò |
| `L01-5-00` | Ứng dụng của Học tăng cường | Giả thuyết phần thưởng và ứng dụng của Học tăng cường |
| `L01-5-02` | So sánh cách người thiết kế chọn phần thưởng | Ứng dụng: trò chơi và quảng cáo |
| `L01-6-02` | Khi giả thuyết áp dụng được | Khi giả thuyết hợp lý |
| `L01-6-03` | Ví dụ: đổi mã hóa kết quả ở thế cờ $p'$ | Ví dụ: đổi cách mã hóa kết quả ván cờ |
| `L01-6-04` | Ví dụ: đổi mã hóa kết quả ở thế cờ $p'$, bốn nước | Ví dụ: đổi cách mã hóa kết quả ván cờ, bốn nước |
| `L01-6-05` | Phần thưởng đặt sai | Khi phần thưởng đặt sai |
| `L01-6-06` | So sánh: bốn mục tiêu giả thuyết gặp khó | Khi giả thuyết không hợp lý |
| `L01-6-09` | Từ hệ quả đến bảy phần của học phần | Bảy phần của học phần |
| `L01-6-10` | Câu hỏi: đặt sai, gặp khó, hay hệ quả nào | Câu hỏi: phần thưởng và mục tiêu |
| `L01-6-12` | Bài tập tổng hợp: thế cờ $p''$ | Bài tập tổng hợp: thế cờ cuối ván |
| `L01-6-13` | Bài tập tổng hợp: thế cờ $p''$, lời giải | Bài tập tổng hợp: thế cờ cuối ván, lời giải |
| `L01-7-01` | Tổng kết: các thành phần mô tả bài toán | Các thành phần mô tả bài toán |
| `L01-7-02` | Tổng kết: bảng kết quả | Các kết quả chính |
| `L01-7-03` | Tổng kết: câu hỏi tự kiểm tra | Câu hỏi tự kiểm tra |

Tiêu đề trang tiêu đề mạch 2, 3, 4, 6 và các trang khác giữ nguyên; trang `L01-2-03` đã mang tên "Ranh giới giữa tác tử và môi trường" từ 2027-01-02.

Chuyển vị trí: `L01-6-09` từ mạch 6 cũ vào mạch Tổng kết; `L01-5-01`, `L01-5-02`, `L01-5-03` và `L01-6-01` … `L01-6-13` vào mạch 5 mới, theo thứ tự tác giả (giả thuyết → khi hợp lý → ứng dụng → trường hợp hỏng).

### Nội dung đã sửa

- `storyboard.md`: viết lại toàn bộ theo deck. Mục 1 (câu hỏi, sáu mục tiêu M1–M6 nối với chín mục tiêu của ghi chú, bảng mục tiêu → trang → bài tập theo hai bổ sung của tác giả ngày 2027-01-03, khung, trình tự, bảng khái niệm); mục 2 (bản đồ sáu mạch, trang, phút, liên kết giữa mạch); mục 3 (một mục cho mỗi trang, trang tiêu đề mạch ghi "điểm vào mạch N", quyết định `giữ | sửa | gộp | tách | thêm | bỏ` của lượt 2027-01-02/03); mục 4 (diện tích đo bằng `area_check.py` và số đếm tham khảo của `deck_lint.py --counts` cho từng trang); mục 5 (tệp hình từng trang, tạo bằng script từ deck); mục 6 (71 trang, 120 phút); mục 7 (lệch so với dàn ý và quy tắc); mục 8 (điểm cho điều phối viên và tác giả); mục 9 (bài học); mục "Hình" thay "Hình cần vẽ".
- `outline.md`: tiêu đề và căn cứ thêm quy định 2027-01-02/03; câu hỏi trung tâm, câu chuyện, mục tiêu (sáu mục của deck, chín mục của ghi chú); khung có động lực $f$, $P$, $h$, $Q$ và mô hình $\hat f$, $\hat P$; bố cục sáu mạch với mã trang thật; danh sách SVG chỉ gồm tệp có thật; bảng khái niệm và bảng số ghi trang thật, thêm luật B ($\tfrac23$, $\tfrac14$) và chính sách trộn ($\tfrac5{12}$, $\tfrac14$; $\tfrac13,\tfrac12,\tfrac5{12}$; $\tfrac13,0,\tfrac16$); mục 5 đổi tên theo mạch 5 và ghi chú §5 (5.1–5.4, Tình huống 01.1–01.8, 01.9 bay lượn), "không hợp lý" thay "gặp khó"; mục 6 số đo ghi chú (prose 17 646, phần chính 16 534, tác giả duyệt vượt trần); mục 7 ghi việc gộp §5–§6 và đánh lại Tình huống; mục 8 thêm thuật ngữ (động lực, quan sát một phần, định hình phần thưởng, cận trên của lợi tức, mô hình sai, giả thuyết hợp lý và không hợp lý, phần thưởng đặt sai, chính sách trộn, khai thác kẽ hở); mục 9 bài tập theo `exercises.md` và deck; mục 10 phân loại chủ đề theo thứ tự mới của ghi chú; mục 11 trạng thái rủi ro.

### Kiểm

- Mỗi `data-slide-id` của deck có đúng một mục `#### \`ID\`` trong `storyboard.md`, tiêu đề và hash khớp deck; bảy mục còn lại là mục "bỏ" (script so sánh, 2027-01-03).
- Mọi tệp `.svg` nêu trong hai tệp có trong `img/lec-01/`, kể cả các lớp `-l*`, `-b*`, `-t*`.
- `git diff --check` sạch trên `storyboard.md` và `outline.md`.
- Số đo dùng lại: `deck_lint.py --course rl-plan --counts` (21 phát hiện, 0 chặn bàn giao, 1 nghiêm trọng `NOTECOPY` ở `L01-1-03`), `area_check.py --course rl-plan --all` (trung vị 51 %, lớn nhất 74 %, 0 vượt trần), `count_note_words.py` (prose 17 646, phần chính 16 534).

### Điểm lệch báo tác giả (không sửa trong lượt này)

1. Đoạn dẫn của ghi chú hỏi "bài toán của Học tăng cường được mô tả bằng những thành phần nào?", deck hỏi "Bài toán ra quyết định tuần tự được mô tả bằng những thành phần nào?".
2. `NOTECOPY` nghiêm trọng ở trang mục tiêu: mục "Giả thuyết phần thưởng và ứng dụng của Học tăng cường" trùng tiêu đề §5 của ghi chú; mục này là lời tác giả, có thể là báo nhầm.
3. Tên lệch: Bài tập 01.14 ở `exercises.md` "Chơi luôn tham lam" so với trang "Bài tập: tham lam và thăm dò"; ghi chú §2 "Tác tử, môi trường và tín hiệu học" so với mạch 2 "Tác tử và Môi trường"; ghi chú §5.2 "Khi giả thuyết áp dụng được" so với trang "Khi giả thuyết hợp lý".
4. Mục tiêu 9 của ghi chú không có mục trên trang mục tiêu; chỉ trang "Bảy phần của học phần" phục vụ nó.
5. Tám tệp SVG không trang, ghi chú hay tệp nào dùng: `mo-hinh-sai-deck-base.svg`, `mo-hinh-sai-deck-l1.svg`, `mo-hinh-sai-deck-l2.svg`, `vong-tuong-tac-deck-base.svg`, `vong-tuong-tac-deck-l1.svg`, `vong-tuong-tac-deck-l2.svg`, `vong-tuong-tac-deck-l3.svg`, `vong-tuong-tac-deck-l4.svg`.
