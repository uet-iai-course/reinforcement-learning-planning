# Đổi thuật ngữ phiên, bước, ván, lượt đi — Bài 01 (ghi chú, bài tập), 2027-01-03

Căn cứ: VP-RL-12 và VP-RL-3 (`NGUYEN-TAC-HOC-PHAN.md` §4). Phạm vi: `materials/lec-01/lecture-note.md`, `materials/lec-01/exercises.md`. Không sửa deck, hình, tệp planning khác.

## Số lần đổi theo loại

| Loại | Ghi chú | Bài tập | Cách đổi |
|---|---|---|---|
| "lượt" nghĩa episode, ngữ cảnh chung hoặc robot | 58 | 0 | → "phiên" |
| "lượt" nghĩa episode, ngữ cảnh chỉ Tic-tac-toe | 12 | 0 | → "ván" (dòng 47, 250, 356, 532, 541, 542, 543, 559, 678, 1149, 1161, 1259) |
| "chuyển" danh từ (transition) | 46 | 2 | → "bước"; ba chỗ thành "lần chuyển từ bước $t$ sang bước $t+1$" (dòng 53, 377, 387) |
| "phiên" nghĩa lượt đi của người chơi ("đến phiên X", "ở mỗi phiên", "phần lớn các phiên") | 18 | 19 | → "lượt đi" ("đến lượt X đi", "ở mỗi lượt đi") |
| "lần lượt" (trạng từ) | 4 | 1 | giữ |
| "chuyển" động từ hay từ ghép ("di chuyển", "dịch chuyển", "chuyển động", "xác suất chuyển", "X chuyển sang ô 4") | 15 | 1 | giữ |
| "luân phiên" (động từ, xen kẽ) | 2 | 0 | giữ |
| "lượt" nghĩa một lần chạy thuật toán, "lượt quét" | 0 | 0 | không có |

Thêm một câu ở Định nghĩa 01.7: "Trong Tic-tac-toe, một ván là một phiên." Tên tiếng Anh "(episode)" ghi một lần ở Định nghĩa 01.7, như trước.

Lý do đổi "đến phiên X": khi "phiên" là episode, "ở mỗi phiên, X tra bảng" (bài tập, dòng 45) đọc thành "ở mỗi episode", sai nghĩa; VP-RL-12 dành "lượt đi" cho phần của một người chơi.

## Câu sửa vượt quá thay một từ

| tệp:dòng | trước | sau |
|---|---|---|
| lecture-note.md:53 | phần thưởng của chuyển từ bước $t$ sang bước $t+1$ | phần thưởng của bước $t$, tức lần chuyển từ bước $t$ sang bước $t+1$ |
| lecture-note.md:101 | nếu ô 9 còn trống ở phiên O, O đánh ô 9 thì thắng | nếu đến lượt O đi mà ô 9 còn trống, O đánh ô 9 thì thắng |
| lecture-note.md:105–107 | ô 9 vẫn trống ở phiên O | ô 9 vẫn trống khi đến lượt O đi |
| lecture-note.md:118 | một nước hợp lệ của người đến phiên | một nước hợp lệ của người đến lượt đi |
| lecture-note.md:356 | phần thưởng $R_{t+1}$ của chuyển đó cùng việc lượt kết thúc | phần thưởng $R_{t+1}$ của bước $t$ cùng việc ván kết thúc |
| lecture-note.md:377 | nó đánh giá chuyển (transition) từ bước $t$ sang bước $t+1$ | nó đánh giá bước $t$, tức lần chuyển (transition) từ bước $t$ sang bước $t+1$ |
| lecture-note.md:379 | **Lượt** (episode) … gọi là cắt lượt (truncation). | **Phiên** (episode) … gọi là cắt phiên (truncation). Trong Tic-tac-toe, một ván là một phiên. |
| lecture-note.md:387 | **mỗi chuyển một số:** $R_{t+1}$ gắn với đúng một chuyển, từ bước $t$ sang bước $t+1$ | **mỗi bước một số:** $R_{t+1}$ gắn với đúng một bước, lần chuyển từ bước $t$ sang bước $t+1$ |
| lecture-note.md:429 | không phải lợi tức khi lượt còn chuyển sau bước $t+1$ | không phải lợi tức khi phiên chưa kết thúc ở bước $t+1$ (cùng điều kiện $T>t+1$) |
| lecture-note.md:773 | mọi chuyển chưa kết thúc có phần thưởng $0$ | mọi bước chưa kết thúc ván có phần thưởng $0$ |
| lecture-note.md:1044, 1049 | không phần thưởng nào trên chuyển | không phần thưởng nào trên từng bước |
| lecture-note.md:1147 | ai đến phiên | đến lượt ai đi |
| lecture-note.md:1243 | hàm phần thưởng $r$ trên chuyển và một hệ số chiết khấu phụ thuộc chuyển $\gamma(\tau)$ … với mọi chuyển $\tau$ | hàm phần thưởng $r$ trên các bước và một hệ số chiết khấu phụ thuộc bước $\gamma(\tau)$ … với mọi bước $\tau$ |
| exercises.md:30 | từ một thế cờ, đến phiên X hay đến phiên O | từ một thế cờ, khi đến lượt X đi hay đến lượt O đi |
| exercises.md:45, 111, 179, 232 | Phần lớn các phiên, X đánh | Ở phần lớn các lượt đi, X đánh |
| exercises.md:58 | Người chơi không tham lam phần lớn các phiên đánh nước | Ở phần lớn các lượt đi, người chơi không tham lam đánh nước |

## Chỗ còn "lượt" (ngoài "lần lượt")

Mọi chỗ còn lại là "lượt đi" (hay "lượt X đi", "lượt O đi", "lượt ai đi"), nghĩa phần của một người chơi theo VP-RL-12: ghi chú dòng 60, 61, 99, 101, 105, 106, 107, 118, 234, 241, 530, 534, 543, 578 (hai lần), 997, 1147, 1157; bài tập dòng 21, 22, 28, 30 (hai lần), 33, 34, 45 (hai lần), 58, 67, 71, 87, 111, 138 (hai lần), 179, 214, 232. Không còn "lượt" nào nghĩa episode.

## Kiểm tra

- `note_checks.py`: trước và sau cùng các mục; chỉ đổi chữ trong các cụm lặp đã có ("lượt bị cắt" → "phiên bị cắt", "đến phiên x" → "đến lượt x đi", "chuyển vừa xảy ra" → "bước vừa xảy ra"); độ dài 18 668 → 18 712 từ (prose 16 501 → 16 544), vẫn "TRÊN MỨC NHẮM" như trước.
- `$…$`: không dòng nào lẻ dấu `$`; ghi chú thêm 6 dấu `$` (ba chỗ "bước $t$").
- Khối `:::`: cùng số dòng và vị trí; chỉ đổi chữ trong tiêu đề Định nghĩa 01.7 và Nhận xét 01.14.
- Việc cần làm ở nơi khác: deck, hình SVG và `outline.md` còn "đến phiên X" hay "lượt" nghĩa episode thì phải đổi theo cùng cách để khớp ghi chú.
