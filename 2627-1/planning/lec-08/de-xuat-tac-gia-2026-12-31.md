# Đề xuất và câu hỏi cho tác giả: Bài 08 (Mạng Q sâu, DQN), dựng lại ngày 2026-12-31

Dựng lại theo quy trình NT-RL-17 (G1–G6), bắt đầu 10:19. Tệp này gom các điểm cần thầy quyết, các góp ý còn lại khi dừng chấm, và các lệch giữa deck với ghi chú.

## 1. Sản phẩm và commit

| Sản phẩm | Commit | Ghi chú |
|---|---|---|
| Dàn bài | a509848 | `outline.md`; đồng bộ với deck cuối ở G6 |
| Ghi chú | 5a95fb0, 4813a34 | khoảng 12 800 từ; 22 SVG; 4813a34 thêm ký hiệu ν |
| Bài tập | 4813a34 | 08.7–08.10 |
| Storyboard | 18e5493, lượt G6 | 72 trang; hai vòng chấm; đồng bộ với deck cuối ở G6 |
| Deck | fe37b43, 556c5e4, ea05aec | 72 trang, sáu mạch; trung vị mật độ 35; 33 trang có hình |
| Dẫn chiếu 08.k ở Bài 09–13 | commit G6 | 49 chỗ trong 7 tệp (ghi chú 09, 10, 11; hai notebook lec-09; deck 09, 11), đối chiếu bản cũ 45bf4c8 |

## 2. Điểm cuối cùng

### Storyboard

| Phần | Vòng 1 | Vòng 2 |
|---|---|---|
| Toàn bài | 7,5–8,5 | 7,5–8,5 |
| Mạch 1–5 | 7,5–8,5 | 7,5–8,5 |
| Mạch 6 | 7–8 | 7–8 |

Sau vòng 2 đứng điểm, storyboard được lấp các chỗ hổng phần kể lại rồi đóng băng (v3) để sang G5.

### Deck

| Mạch | Vòng 1 | Vòng 2 | Vòng 3 | Vòng 4 | Kết thúc |
|---|---|---|---|---|---|
| 1. Mở đầu | 7,5–8 | 8–8,5 | 8,5–9 | 8,5–9 | đạt điều kiện dừng ở vòng 4 |
| 2. Mạng Q và hai nguồn bất ổn | 7,5–8,5 | 8–9 | 8,5–9 | 8,5–9 | đứng điểm lần 2 ở vòng 4 |
| 3. DQN: bộ nhớ phát lại và mạng mục tiêu | 7,5–8,5 | 8–8,5 | 8,5–9 | — | đứng điểm lần 2 ở vòng 3 |
| 4. Bộ tối ưu thích nghi | 6,5–7,5 | 7,5–8 | 8–8,5 | 8–8,5 | đứng điểm lần 2 ở vòng 4 |
| 5. Tiền xử lý quan sát Atari | 7–8 | 7,5–8,5 | 8–8,5 | 8–8,5 | đứng điểm lần 2 ở vòng 4 |
| 6. Tổng kết | 7,5–8,5 | 8–8,5 | 8,5–9 | 8–9 | đứng điểm lần 2 ở vòng 4 |

Sau mỗi lượt sửa có một lần kiểm độ chính xác: bốn lần, không còn mục chặn bàn giao, nghiêm trọng hay trung bình nào mở. Báo cáo chấm: `nhan-xet-{codex,claude}-machK-2026-12-31-vongR.md`.

## 3. Điểm thầy có thể muốn quyết lại

1. **Đoạn mở §4 của ghi chú.** Đoạn này dùng lập luận "một bước học chung không hợp hai tọa độ gradient lệch mười lần" trên lô {τ₁, τ₃}. Nhưng lô này chỉ có mẫu ở Nóng: Hessian của L_B là diag(2; 2), và SGD đi đúng nửa đường tới cực tiểu (½; −5). Ví dụ vì vậy không minh họa được giới hạn ấy.
   - Deck đổi giới hạn thành "bước SGD tỉ lệ với thang của gradient": nhân mọi phần thưởng với 2 thì bước SGD gấp đôi, còn bước RMSProp và Adam giữ nguyên. Cách nói này khớp Bài tập 08.5(d).
   - Đề xuất: sửa đoạn mở §4 theo hướng này, hoặc đổi sang một lô có hai trạng thái với độ cong khác nhau.
   - Báo cáo vòng 4 mạch 4 tính thêm, trên lô đó với mục tiêu cố định: L_B giảm từ 25,25 còn 6,31 sau bước SGD, 20,25 sau RMSProp, 22,63 sau Adam. Thầy có muốn thêm một dòng kết quả từ nguồn ngoài (Kingma và Ba, 2015) về lợi ích thật của bước theo tọa độ không?
2. **Hai nguồn bất ổn chưa có định nghĩa đánh số.** Ghi chú trình bày mục tiêu di động và mẫu liền nhau tương quan là hiện tượng (§2.4, Nhận xét 08.7). Deck in đậm tên khái niệm, không dùng nhãn "Định nghĩa.". Đề xuất thêm một định nghĩa đánh số vào ghi chú §2.
3. **Ví dụ 5-04 trên deck.** Deck dùng θ⁻ = (3/8; 15/32) của mạch 3, vốn học từ thưởng chưa cắt, và ghi giả định "giữ θ⁻ của mạch 3; chỉ cắt thưởng ở lô này". Nếu cắt từ đầu lượt thì θ⁻ = (3/8; 15/64), δ = (73/64; −47/32); số này đã ghi trong ghi chú diễn giả. Thầy có muốn ghi chú có một ví dụ DQN với thưởng cắt từ đầu không?
4. **Các ý mạch 5 mà ghi chú chưa có.** Người chấm đề nghị nhiều lần, deck không làm vì ghi chú không có:
   - ví dụ quan sát chưa Markov sau chồng khung (bóng bị che 5 khung);
   - phần thưởng gộp qua 4 khung bỏ qua;
   - phi ví dụ "chia thưởng cho 10";
   - cách lập chồng khung đầu lượt;
   - các số ½ và ¾ cho mẫu bay xuống.
5. **Tên mạch 5.** Gần nửa mạch nói về cắt phần thưởng, vốn không phải tiền xử lý quan sát. Đề xuất đổi tên thành "Tiền xử lý Atari: chồng khung và cắt phần thưởng".
6. **Ký hiệu Bài 09.** Bài 09 dùng hệ số 1/b, bước học η, cỡ lô b; Bài 08 mới dùng 1/(2|B|), α, |B|. Đề xuất đồng bộ khi dựng lại Bài 09. Lượt G6 chỉ sửa số hiệu 08.k.
7. **Câu hỏi lặp lại của người chấm, cần thầy chốt luật:**
   - Khi khung khái niệm (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế) xung đột với NT-RL-14 (ví dụ → ứng dụng → tính chất), deck theo NT-RL-14, nên 1-09 đứng trước 1-08. Thầy xác nhận thứ tự ưu tiên này?
   - Ô "k . n" ở góc phải dưới là số trang của reveal.js, không phải huy hiệu. Người chấm hỏi ở cả bốn vòng.
   - Trang "Bài tập: …" của mỗi mạch dẫn bài trong ghi chú (08.1–08.6), còn NT-RL-14 viết "một bài của tệp bài tập". Bảng 6-05 xếp bài tệp bài tập 08.7–08.10 theo mạch. Thầy chọn cách dẫn nào?
   - Mảnh hai trạng thái dùng γ = ¾, khác tham số của ví dụ chung xe đua (γ = ½), vì cần γ > ½ để phân kỳ. Có ghi thành ngoại lệ chính thức của TB25 không?
   - Mạch 2 (tính chất) và mạch 3 (thuật toán chính) tách làm hai, trong khi NT-RL-14 viết "một mạch tính chất + thuật toán chính".
   - Nhãn "phi ví dụ" trong hình (2-03, 5-02) không có trong danh sách nhãn được phép. Có được dùng không?
   - Trang 2-05 giới thiệu cùng lúc lô, L_B và dừng gradient. Tách trang thì vượt trần 72 trang. Thầy có chấp nhận mật độ này?

## 4. Góp ý trình bày còn lại (không làm vì đã dừng chấm)

Mục "Vấn đề còn lại" và "Đề xuất hình" trong các báo cáo chấm cuối:

| Mạch | Báo cáo cuối | Tiêu chí thấp nhất |
|---|---|---|
| 2 | `nhan-xet-claude-mach2-2026-12-31-vong4.md` | ý đồ, hiểu trực quan thuật toán, mạch dẫn dắt (8,5) |
| 3 | `nhan-xet-claude-mach3-2026-12-31-vong3.md` | ý đồ, hiểu trực quan thuật toán, mạch dẫn dắt, trực quan hóa, từ lý thuyết đến thuật toán (8,5) |
| 4 | `nhan-xet-claude-mach4-2026-12-31-vong4.md` | hiểu trực quan thuật toán, cân bằng, từ lý thuyết đến thuật toán (8) |
| 5 | `nhan-xet-claude-mach5-2026-12-31-vong4.md` | hiểu trực quan thuật toán, mạch dẫn dắt, cân bằng, từ lý thuyết đến thuật toán (8) |
| 6 | `nhan-xet-codex-mach6-2026-12-31-vong4.md` | bảng phương pháp và giới hạn, liên kết ví dụ–toán (8) |

Mạch 1 đạt điều kiện dừng; các góp ý nhỏ còn lại nằm trong `nhan-xet-claude-mach1-2026-12-31-vong4.md`.

## 5. Ghi chú kỹ thuật

- Tệp phần `_lec08-phan-*.html` dùng để sửa song song đã xóa sau khi ghép. Deck cuối là một tệp.
- Đã xóa 14 SVG cũ của Bài 08 mà không trang nào còn dùng. Giữ `termination-truncation.svg` vì ghi chú Bài 10 dùng.
- Số trang reveal.js (`slideNumber: true`) vẫn bật, như các bài trước.
