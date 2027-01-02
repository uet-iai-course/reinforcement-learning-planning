# Mạch 2, Bài 01: đề xuất và sửa tự động `L01-2-06` … `L01-2-13` (đêm 2027-01-02)

## Đọc trước (báo cáo buổi sáng cho tác giả)

Xem trực tiếp: http://localhost:8765/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/2/7 đến `#/2/14`. Chưa commit. Bản trước lượt sửa: `/tmp/claude-1000/s/987046995359/scratchpad/deck01.before-mach2-auto.html`.

**Quy trình đêm qua.** Biên tập viên (agent con, Opus 5.5, high) đề xuất và sửa tám trang theo tệp mẫu, rồi viết các mục bên dưới. Agent vẽ (Opus 5.5, medium) vẽ lại bốn hình H1–H4. Agent kiểm độ chính xác (Opus 5.5, high, chỉ đọc) báo 0 lỗi chặn bàn giao, 0 nghiêm trọng, 3 trung bình, 14 nhẹ; báo cáo ở `kiem-chinh-xac-mach2-tu-dong-2027-01-03.md`. Một lượt sửa nhỏ (Opus 5.5, high) xử lý ba lỗi trung bình và phần lớn lỗi nhẹ. Các mục "Bản sau" bên dưới là bản của biên tập viên; những dòng đổi sau đó ghi ở bảng này.

| Trang | Đổi sau kiểm chính xác | Lý do |
|---|---|---|
| `2-06` | "Ô 1, 2, 3 cho cùng quan sát dù khác trạng thái, nên robot quan sát một phần (partially observable)." | thêm tên tiếng Anh; ghi chú diễn giả thêm điều kiện "khi O chọn nước chỉ theo thế cờ hiện tại" |
| `2-07` | "Để phân biệt các trạng thái cho cùng quan sát, tác tử phải dùng cả lịch sử hành động và quan sát." | bản cũ "tác tử cần dùng…" nói quá: quy tắc chỉ theo quan sát hiện tại vẫn đưa robot tới rác (Nhận xét 01.4); hình thu về rộng 500 để khỏi chạm chân trang |
| `2-08` | hình hiện hai bước: lớp nhãn có sẵn, lớp phần thưởng cùng nhận xét thứ hai | mỗi câu hiện cùng phần hình nó nói tới; nguồn S&B Ch. 2 tr. 25 chuyển từ `2-10` sang |
| `2-09` | nhãn dưới khối không giám sát: "không có nhãn" | khớp Định nghĩa 01.5; "không có đầu ra đúng" không tách được khối này với khối tăng cường |
| `2-10` | hàng "quan hệ giữa các mẫu": "cặp (đầu vào, nhãn) độc lập" / "cặp $(O_t, A_t)$ sau phụ thuộc cặp trước"; câu cuối "Vì phần thưởng có thể đến trễ, đánh giá một nước phải xét mọi phần thưởng từ sau nước đó tới hết ván." | tên hàng khớp nội dung ô; "mẫu" có nghĩa trên mặt trang |
| `2-11` | InstructGPT "nhãn, rồi điểm của bộ chấm", AlphaGo "nhãn, rồi phần thưởng cuối ván" | cả hai học có giám sát trước rồi mới học tăng cường (Ouyang 2022 §3.5) |
| `2-12` | "Chương trình của robot không đổi tùy ý được điều cảm biến báo, nên cảm biến thuộc môi trường." / "Dù biết luật dịch chuyển, chương trình cũng không đổi được luật, nên luật thuộc môi trường." | tác tử là chương trình, không phải thân robot (chính là nhầm lẫn của phương án a); tiêu chí "tùy ý" của Định nghĩa 01.2 |
| `2-13` | (c) "X chơi với một đối thủ chưa biết. Sau mỗi nước, X nhận thế cờ mới, và nhận 1 khi vừa thắng, 0 nếu không." | trả lại dữ kiện mà lời giải (c) dùng; bỏ màu phần thưởng trên 1 và 0 vì màu lộ đáp án; bỏ câu quy trình trong ghi chú diễn giả (VP8) |

**Kiểm máy cuối (bản hiện tại, hình mới đã lắp).**
- `area_check.py`: `2-06` 48 %, `2-07` 37 %, `2-08` 36 %, `2-09` 45 %, `2-10` 65 % (bảng, trần 85 %), `2-11` 66 % (trên mục tiêu 55 %, dưới trần 70 %), `2-12` 36 %, `2-13` 45 %; 0 tràn khung.
- `deck_lint.py`: trên mạch 2 còn `LINE20` ở `2-07` (22 từ), `2-10` (23), `2-13` (25), giữ có chủ ý vì bản ngắn hơn phải bỏ điều kiện hoặc dữ kiện; cùng `LINE20` ở `2-02`, `2-04` đã báo trước. `mach1_lint`: 0 cảnh báo.
- Trình duyệt 1600 × 900 và 390 × 844, tám trang: 0 lỗi trang, 0 yêu cầu hỏng, 0 lỗi KaTeX; ảnh đã xem.

**Thầy cần quyết.**
1. `2-06`: giữ các bộ giá trị trạng thái (1, còn rác, 0)… trên mặt trang (thêm một dòng "Ký hiệu:"), hay chỉ $S_0, S_1, S_2$ như bản hiện tại (giá trị ở ghi chú diễn giả)?
2. `2-09`: đưa hai hàng kiện tướng (tập ván có nhãn, kết quả ván của kiện tướng) lên mặt trang thành bảng nhỏ, hay để ở ghi chú diễn giả như bản hiện tại?
3. Ba dòng `LINE20` ở `2-07`, `2-10`, `2-13`: chấp nhận, hay tách thành hai dòng?
4. Thứ tự cụm "phần thưởng và nhãn" đổi: `2-08` mở bằng hình nhãn và phần thưởng ở thế cờ $p$, `2-09` mới định nghĩa tín hiệu học. Thầy có đồng ý thứ tự này không?
5. Ngoài phạm vi: `L01-3-02` vẫn định nghĩa lại phần thưởng bằng "Định nghĩa." dù `2-04` đã giới thiệu. Đổi thành "Nhắc lại:" và chỉ giữ các tính chất?

Sau khi thầy duyệt: đồng bộ `storyboard.md`/`outline.md` với tiêu đề mới, thêm các trang được duyệt vào `mau-trang-chieu-tac-gia.md`, xóa các tệp hình không còn dùng (`robot-four-cells-deck.svg`, `robot-four-cells-deck-l1.svg`, `nhan-thuong-p-deck.svg`, `the-co-p-tuan-tu-deck-l4.svg`, sau khi kiểm không trang nào dùng), rồi commit.

---

Tác giả giao (2027-01-02, trước khi đi ngủ): "hãy tiếp tục tiến hành tự động đề xuất, tự chỉnh sửa các slide của mạch 2 … sáng mai tôi sẽ cho ý kiến trên các slide bạn sửa". Tám trang đã sửa thẳng trong `lecture-01-gioi-thieu-hoc-tang-cuong.html`, chưa commit. Mẫu theo: `planning/mau-trang-chieu-tac-gia.md`.

**Tóm tắt thay đổi cấp mạch**

- Giữ tám trang và mọi `data-slide-id`; không thêm, không bớt trang (deck vẫn 70 trang).
- Cụm "trạng thái và quan sát": `2-06` có định nghĩa hai câu "X là …" trên hai dòng, hình hiện dần theo hai bước (bàn cờ X thấy cả bàn, rồi robot), mỗi câu hiện cùng phần hình nó nói tới; thuật ngữ "quan sát đầy đủ", "quan sát một phần" được giới thiệu ở đây. `2-07` bỏ hai dòng chữ lặp tên hai trục của hình, thay bằng "Nhận xét." nêu hai hệ quả; nhãn "O chọn đều (σ)" bỏ ký hiệu chưa giới thiệu.
- Cụm "phần thưởng và nhãn" đổi thứ tự theo hành trình khái niệm: `2-08` mở cụm bằng hình nhãn và phần thưởng ở thế cờ $p$ (kiểu trang `L01-2-01`), `2-09` định nghĩa tín hiệu học kèm hình ba dạng học (kiểu trang `L01-2-04`), `2-10` là bảng so sánh, `2-11` là ba hệ thống thật. Bảng "ví dụ và phi ví dụ" cũ của `2-09` bỏ khỏi mặt trang: hai hàng đầu trùng hình `2-08`, hai hàng kiện tướng vào ghi chú diễn giả.
- `2-10` bỏ cột "Bài toán con" (gán công, thăm dò thuộc mạch 3 và mạch 6) và nhãn "Kết luận:"; bốn hàng theo đúng bốn điểm của Nhận xét 01.6; câu cuối là câu nhân quả nối sang mạch 3.
- `2-11`, `2-12`, `2-13`: các ô bảng viết cùng một kiểu, câu đủ chủ ngữ, không nối ý bằng ";".
- Hình: bốn tệp cần agent vẽ sửa (mục cuối). Trong lúc chờ, deck cắt tạm ba hình bằng đoạn `#svgView(viewBox(…))` trong `src` để trang hiển thị đúng bố cục; sau khi có tệp mới, điều phối viên thay các khối `<img>` theo mục "HTML sau khi có hình".

---

### L01-2-06 Trạng thái và quan sát

**Mẫu theo:** `L01-2-04` (định nghĩa có hình hiện dần: định nghĩa tách hai câu đứng hai dòng, câu hiện cùng phần hình nó nói tới) và `L01-2-02` (định nghĩa là câu "X là …").

**Bản trước:**

```
Trạng thái và quan sát
[hình, rộng 900: bàn cờ "X thấy cả bàn", "O_t = S_t"; dãy bốn ô với "sạch ×3", "bẩn",
 ngoặc "O_0 = O_1 = O_2: sạch", "chưa biết vị trí", S_0 = (1, còn rác, 0), S_1, S_2,
 ba đường chỉ "vị trí", "tình trạng ô 4", "lệnh đã dùng", "hết 4 lệnh: dừng", "khác trạng thái";
 lớp hiện dần: ngoặc "từ ô 1, hai lệnh phải"]
Định nghĩa.
• Trạng thái (state) S_t: thông tin luật của môi trường dùng để sinh bước kế tiếp;
• quan sát (observation) O_t: phần thông tin tác tử nhận được.
```

**Bản sau:**

```
Trạng thái và quan sát
Định nghĩa. Trạng thái (state) S_t là thông tin mà luật của môi trường dùng cùng A_t để sinh R_{t+1} và S_{t+1}.
Quan sát O_t là phần thông tin về trạng thái mà tác tử nhận được.
[hình, bước 1: bàn cờ, "X thấy cả bàn cờ"]
[bước 1] Khi O_t = S_t ở mọi bước, tác tử quan sát đầy đủ (fully observable).
[hình, bước 2: dãy bốn ô, robot ở ô 1, rác ở ô 4, ba mũi tên "phải",
 ngoặc "O_0 = O_1 = O_2 = sạch", "bẩn" ở ô 4, S_0, S_1, S_2 dưới ô 1, 2, 3]
[bước 2] Robot ở ô 1, 2, 3 nhận cùng quan sát dù khác trạng thái, nên chỉ quan sát một phần.
```

Ghi chú diễn giả: thêm bộ ba trạng thái (vị trí, tình trạng ô 4, số lệnh đã dùng) với $L=4$, $S_0$, $S_1$, $S_2$ cụ thể, dữ kiện robot (ô 1, rác ô 4, cảm biến chỉ báo ô đang đứng); bỏ câu trùng với mặt trang.

**Lý do:**

- Định nghĩa thành hai câu đầy đủ "X là …", mỗi câu một dòng (mẫu `L01-2-02`, `L01-2-04`); "bước kế tiếp" thay bằng đúng hai đại lượng luật sinh ra, khớp Định nghĩa 01.3 của ghi chú.
- "X thấy cả bàn" chuyển về đúng trang này (quyết định khi sửa `L01-2-05`); thuật ngữ "quan sát đầy đủ", "quan sát một phần" được giới thiệu ở đây vì hình `L01-2-07` dùng chúng làm tên trục (NT-RL-24 e: nhãn không mang tên trang chưa dùng).
- Hình chỉ giữ điều trang cần để thấy "cùng quan sát, khác trạng thái"; ba đường chỉ thành phần, "hết 4 lệnh: dừng", "từ ô 1, hai lệnh phải" là ý phụ, vào ghi chú diễn giả (NT17 "bớt ý, không bớt chữ", NT-RL-24 c).
- Mỗi câu hiện cùng bước hình nó nói tới (bài học `L01-2-04`).

**Hình cần sửa:** có, `robot-four-cells-deck.svg` tách thành hai tệp (mục cuối, H1).

**Điểm cần tác giả quyết:**

- Hình bản sau ghi $S_0$, $S_1$, $S_2$ mà không ghi giá trị bộ ba; giá trị ở ghi chú diễn giả. Nếu thầy muốn giữ bộ ba trên mặt trang, cần thêm một dòng "Ký hiệu:" cho ba thành phần (vị trí, tình trạng ô 4, số lệnh đã dùng) và lý do có số lệnh (lượt dừng sau 4 lệnh), trang sẽ thêm một ý.

---

### L01-2-07 Hai cách phân loại môi trường

**Mẫu theo:** `L01-2-01` (hình là tâm điểm, "Nhận xét." với hai gạch đầu dòng nói quan hệ, không kể lại hình) và bài học `L01-1-06` (chữ và hình không lặp nhau).

**Bản trước:**

```
Môi trường: hai cách phân loại
Môi trường phân loại theo hai trục độc lập:
• luật tất định hay ngẫu nhiên;
• tác tử quan sát đủ hay thiếu.
[hình lưới 2 × 2: cột luật tất định / ngẫu nhiên, hàng quan sát đủ / thiếu; ô robot
 "đã dùng 0/4 lệnh", "thấy đủ bốn ô", "(biến thể)"; ô Tic-tac-toe "O chọn đều (σ)";
 ô robot "chỉ thấy một ô"; ô robot "lệnh có khi trượt", "chỉ thấy một ô", "(biến thể)";
 mũi tên "tính kết quả trung bình", "nhớ quan sát cũ"]
```

**Bản sau:**

```
Hai cách phân loại môi trường
[hình lưới 2 × 2, giữa trang: cột luật tất định / luật ngẫu nhiên, hàng quan sát đầy đủ / quan sát một phần;
 ô robot "thấy cả dãy và số lệnh đã dùng"; ô Tic-tac-toe "O chọn đều các ô trống";
 ô robot "chỉ thấy một ô"; ô robot "lệnh có khi trượt", "chỉ thấy một ô"]
Nhận xét.   (hiện sau)
• Khi luật ngẫu nhiên, kết quả của một ván chưa đủ để biết nước đi tốt hay xấu.
• Khi chỉ quan sát một phần, tác tử cần dùng cả hành động và quan sát ở các bước trước.
```

**Lý do:**

- Hai dòng "luật tất định hay ngẫu nhiên; tác tử quan sát đủ hay thiếu" nói lại đúng tên hai trục của hình (NT-RL-24 c); tiêu đề gọi tên điều trang chỉ ra, không mở bằng "Môi trường:".
- Hai hệ quả trước nằm ở hai mũi tên nhãn cụt ("tính kết quả trung bình", "nhớ quan sát cũ"); nay là hai câu đủ chủ ngữ dưới "Nhận xét." (NT-RL-20, VP25), câu thứ hai theo ghi chú §2.2 ("những gì nó đã làm và đã thấy từ đầu lượt").
- Nhãn "(σ)" mang ký hiệu chưa giới thiệu trên mặt trang (NT-RL-24 e); $\sigma$ giữ ở ghi chú diễn giả. "(biến thể)" và đồng hồ "đã dùng 0/4 lệnh" là chi tiết phụ; ghi chú diễn giả nói hai ô là biến thể của robot.
- Bố cục cũ đặt danh sách ở góc dưới trái, hình lệch phải; bản sau đặt hình giữa trang (mẫu `L01-1-07`).

**Hình cần sửa:** có, `phan-loai-moi-truong-deck.svg` (mục cuối, H2).

**Điểm cần tác giả quyết:** không. (`mach1_lint` báo `M1-LAP` vì câu nhận xét nhắc cụm "luật ngẫu nhiên" của tên cột; đây là câu nêu hệ quả của trục đó, không lặp ý, nên giữ.)

---

### L01-2-08 Phần thưởng và nhãn

**Mẫu theo:** `L01-2-01` (trang mở cụm: tiêu đề danh từ, hình hiện dần hai bước, "Nhận xét." hai ý, mỗi ý một dòng, văn phong học thuật).

**Bản trước:**

```
Tín hiệu học và ba dạng học
X thấy bàn cờ, nhưng chưa biết nước nào tốt.
Định nghĩa. Tín hiệu học: thông tin người học nhận về đầu ra hay hành động.
[hình: bàn p "nhãn", "chỉ ô 9"; bàn p có X ở ô 4, "O đáp 1", R_1 = 0, "phần thưởng",
 "kết quả sau ô 4", "?: X chưa thử, chưa biết"]
[hình hiện sau: ba khối có giám sát / không giám sát / tăng cường]
```

**Bản sau:**

```
Phần thưởng và nhãn
[hình, bước 1: bàn p, ô 9 tô, "nhãn: nước đúng là ô 9"]
[hình, bước 2: bàn p, X ở ô 4, "O đi ô 1", R_1 = 0, "phần thưởng", dấu ? ở ô 1, 6, 9, "?: nước X chưa thử"]
Nhận xét.
• [bước 1] Nhãn chỉ ra nước đúng ở thế cờ p, bất kể X đã đi nước nào.
• [bước 2] Phần thưởng chỉ đánh giá nước X đã đi, không cho biết nước khác tốt hơn hay kém hơn.
```

Ghi chú diễn giả: thêm hai ván cùng $R_1=0$ (nước 1 trong ván thua), phản hồi đánh giá (evaluative feedback), phản hồi chỉ dẫn (instructive feedback), thử và sai (trial-and-error).

**Lý do:**

- Trang cũ mang ba ý (đối chiếu nhãn và phần thưởng, định nghĩa tín hiệu học, ba dạng học); bản sau giữ một ý, đúng cụm khóa "phần thưởng và nhãn" của trang tiêu đề mạch (NT17 "một ý chính mỗi trang").
- Định nghĩa dạng mẩu "Tín hiệu học: …" chuyển sang `2-09` thành câu "… là …" (mẫu `L01-2-02`).
- Câu nhận xét nói quan hệ giữa hai tín hiệu, điều hình không nói bằng chữ (NT-RL-24 c); câu thứ hai theo ghi chú §2.3 ("con số không nói hành động khác tốt hơn hay kém hơn").
- `data-buoc` đổi `tinh-chat` → `bai-toan` (trang mở cụm, như `L01-2-01`).

**Hình cần sửa:** có, `nhan-thuong-p-deck.svg` tách hai lớp và cắt khung (mục cuối, H3).

**Điểm cần tác giả quyết:** không.

---

### L01-2-09 Tín hiệu học

**Mẫu theo:** `L01-2-04` (định nghĩa câu đầy đủ, câu thứ hai hiện cùng hình) và `L01-2-02` (định nghĩa "X là …").

**Bản trước:**

```
Tín hiệu học ở thế cờ p: ví dụ và phi ví dụ
[bảng] Dữ kiện | Vai trò | Vì sao
   R_1 = 0             | phần thưởng       | chấm nước đã đi
   "ô 9 đúng"          | nhãn              | chỉ nước cần chọn
   nước kiện tướng     | nhãn              | mẫu để X bắt chước
   điểm ván kiện tướng | không phải thưởng | X không chơi ván ấy   (in nghiêng)
```

**Bản sau:**

```
Tín hiệu học
Định nghĩa. Tín hiệu học là thông tin người học nhận về đầu ra hay hành động của mình.
[hiện sau] Học có giám sát, học không giám sát và Học tăng cường khác nhau ở tín hiệu học.
[hiện sau, hình ba khối] Có giám sát · Không giám sát · Tăng cường, mỗi khối một nhãn tín hiệu bên dưới
```

Ghi chú diễn giả: Định nghĩa 01.5 với tên tiếng Anh của ba dạng học; hai hàng kiện tướng của bảng cũ (nước kiện tướng là nhãn khi X bắt chước; kết quả ván kiện tướng không là phần thưởng cho hành động của X).

**Lý do:**

- Tiêu đề cũ mang "ví dụ và phi ví dụ", tác giả đã bỏ cách đặt tên này ở `L01-2-03`; hai hàng đầu của bảng trùng hình `2-08` (NT-RL-24 c).
- Cụm đi theo hành trình khái niệm: tình huống và trực giác ở `2-08`, định nghĩa ở `2-09`, tính chất ở `2-10`, ứng dụng ở `2-11`.
- Hai hàng kiện tướng là ví dụ thứ hai của cùng một ý; NT23 giữ một ví dụ tính tay mỗi mạch, nên chúng vào ghi chú diễn giả (câu tự kiểm tra 3 của ghi chú hỏi đúng ý này).
- `data-buoc` đổi `vi-du` → `tinh-chat` (trang định nghĩa, như `L01-2-02`, `L01-2-04`).

**Hình cần sửa:** có, `learning-signals-deck-nhom.svg` cắt khung và sửa ba nhãn (mục cuối, H4).

**Điểm cần tác giả quyết:**

- Có giữ hai hàng kiện tướng trên mặt trang không. Nếu giữ, đề xuất đặt thành một bảng hai hàng ở trang này dưới hình, tiêu đề cột "Dữ kiện | Nhãn hay phần thưởng | Vì sao", các ô viết cùng một kiểu; trang sẽ thêm một ý.

---

### L01-2-10 So sánh: Học tăng cường và học có giám sát

**Mẫu theo:** `L01-2-03` (bảng các hàng cùng một kiểu, một từ cho một khái niệm) và `L01-2-05` (kết luận là câu có quan hệ nhân quả, không là nhãn "Kết luận:"; hàng bảng hiện theo phần hình tương ứng).

**Bản trước:**

```
So sánh: Học tăng cường và học có giám sát
[bảng, từng hàng hiện dần]   | Có giám sát | Tăng cường | Bài toán con
   tín hiệu       | nhãn      | thưởng        | tìm nước tốt
   phản hồi       | sẵn có    | trễ được      | gán công (credit assignment): R_2 cho nước 4, 6
   nước chưa chọn | không thử | chưa phản hồi | thử ô 9 hay dùng ô 4
   dữ liệu        | có sẵn    | do cách chơi  | phải đi tới q
Kết luận: đánh giá nước cần gộp thưởng cả ván.
[hình cây: X luôn đi ô 1, không gặp q]
```

**Bản sau:**

```
So sánh: Học tăng cường và học có giám sát
[bảng]                | Học có giám sát  | Học tăng cường
   tín hiệu học       | nhãn             | phần thưởng
   thời điểm phản hồi | ngay với mỗi mẫu | có thể trễ tới cuối ván        (hiện 1)
   thứ tự dữ liệu     | các mẫu độc lập  | mẫu sau phụ thuộc mẫu trước    (hiện 2)
   dữ liệu về sau     | cho trước        | do hành động quyết định        (hiện 3, cùng hình cây)
[hình cây: X luôn đi ô 1, không gặp q]   (hiện 3)
Vì phần thưởng có thể đến trễ, muốn đánh giá một nước phải xét các phần thưởng tới hết ván.   (hiện 4)
```

**Lý do:**

- Cột "Bài toán con" đưa trước gán công và thăm dò, khai thác, hai khái niệm thuộc mạch 3 (phần thưởng trễ) và mạch 6 (hệ quả H3); trang một ý giữ phép so sánh (NT17, NT-RL-24 a: đặt ở chỗ dùng đầu tiên).
- Bốn hàng theo đúng bốn điểm của Nhận xét 01.6 của ghi chú (chỉ có phần thưởng; phản hồi trễ; thứ tự có vai trò; hành động quyết định dữ liệu về sau); ô viết đủ nghĩa thay cho "trễ được", "chưa phản hồi", "do cách chơi" (NT-RL-20); "thưởng" viết đủ "phần thưởng".
- Nhãn "Kết luận:" không thuộc danh sách nhãn của đợt sửa; câu cuối là câu nhân quả, nối sang lợi tức của mạch 3.
- Hàng "nước chưa chọn" (thử và sai) nay là câu nhận xét thứ hai ở `2-08` và ghi chú diễn giả `2-08`.

**Hình cần sửa:** không.

**Điểm cần tác giả quyết:** không.

---

### L01-2-11 Ba hệ thống Học tăng cường

**Mẫu theo:** `L01-2-03` (bảng các hàng cùng một kiểu; cột tác tử, môi trường gọi tên đối tượng; tiêu đề nói điều trang chỉ ra).

**Bản trước:**

```
So sánh: tác tử, môi trường, tín hiệu học trong ba hệ thống   (tiêu đề xuống hai dòng)
[bảng] Hệ thống | Tác tử | Môi trường | Tín hiệu học
   InstructGPT | mô hình ngôn ngữ             | câu lệnh, bộ chấm cố định | điểm được chấm
   TD-Gammon   | chơi backgammon (cờ xúc xắc) | bàn, xúc xắc, đối thủ     | thưởng khi thắng
   AlphaGo     | chơi cờ vây                  | bàn, đối thủ              | nhãn, rồi thưởng
Ouyang và cộng sự (2022); Tesauro (1995); Silver và cộng sự (2016).
```

**Bản sau:**

```
Ba hệ thống Học tăng cường
[bảng] Hệ thống | Tác tử | Môi trường | Tín hiệu học
   InstructGPT | mô hình ngôn ngữ                     | câu lệnh, bộ chấm cố định | điểm của bộ chấm
   TD-Gammon   | chương trình backgammon (cờ xúc xắc) | bàn cờ, xúc xắc, đối thủ  | phần thưởng khi thắng ván
   AlphaGo     | chương trình cờ vây                  | bàn cờ, đối thủ           | nhãn, rồi phần thưởng
Ouyang và cộng sự (2022), Tesauro (1995), Silver và cộng sự (2016).
```

**Lý do:**

- Cột tác tử lẫn danh từ ("mô hình ngôn ngữ") với động từ ("chơi cờ vây"); bản sau gọi tên đối tượng ở mọi hàng (bài học `L01-2-03`). "thưởng" viết đủ "phần thưởng".
- Tiêu đề cũ xuống hai dòng và mở bằng "So sánh:" dù trang là liên hệ thực tế; tiêu đề mới một dòng.
- Dòng nguồn nối bằng dấu phẩy thay hai dấu ";" (`SEMI2`).

**Hình cần sửa:** không.

**Điểm cần tác giả quyết:** không.

---

### L01-2-12 Câu hỏi: ranh giới giữa tác tử và môi trường

**Mẫu theo:** bản gợi ý cho trang này trong `planning/lec-01/mau-sua-tay-2027-01-02.md` (thầy chưa điền bản của thầy), và tiêu đề `L01-2-03`.

**Bản trước:**

```
Câu hỏi: tác tử hay môi trường
Câu hỏi: với robot, câu nào đúng?
a. Cảm biến thuộc tác tử.
b. Luật thuộc tác tử vì tác tử biết luật.
c. Cả hai thuộc môi trường.
Lời giải: c: tác tử chỉ chọn lệnh; biết luật không đổi được luật.
```

**Bản sau:**

```
Câu hỏi: ranh giới giữa tác tử và môi trường
Câu hỏi: Với robot dọn dãy bốn ô, câu nào đúng?
a. Cảm biến thuộc tác tử.
b. Luật dịch chuyển thuộc tác tử, vì tác tử biết luật.
c. Cả cảm biến và luật dịch chuyển thuộc môi trường.
Lời giải: phương án c.   (hiện sau)
• Robot không đổi được điều cảm biến báo, nên cảm biến thuộc môi trường.
• Robot biết luật nhưng không đổi được luật, nên luật cũng thuộc môi trường.
```

**Lý do:**

- "Lời giải: c: …; …" ghép ba ý bằng dấu hai chấm và dấu chấm phẩy; bản sau mỗi lý do một dòng, câu có quan hệ "nên" (NT-RL-20, `SEMI2`).
- Lời giải cũ không giải thích vì sao cảm biến thuộc môi trường; bản sau giải thích cả hai phương án sai.
- "Cả hai" và "luật" nay gọi đủ tên ("cả cảm biến và luật dịch chuyển"); câu hỏi nêu robot nào (NT-RL-20: câu đọc riêng vẫn hiểu).
- Tiêu đề dùng lại tên khái niệm của `L01-2-03`.

**Hình cần sửa:** không.

**Điểm cần tác giả quyết:** không.

---

### L01-2-13 Bài tập: nhận dạng tín hiệu học

**Mẫu theo:** bài học chung của các mẫu: câu đủ chủ ngữ và quan hệ, không nối ý bằng ";" (`L01-2-02`, `L01-2-05`).

**Bản trước:**

```
Bài tập: nhận dạng tín hiệu học
Xếp mỗi tình huống vào một dạng học; nêu tín hiệu học.
a. Ảnh ô sàn có nhãn sạch, bẩn; đoán nhãn ảnh mới.
b. Ảnh ô sàn không nhãn; chia nhóm.
c. X chơi với đối thủ lạ; nhận 1 khi vừa thắng, 0 nếu không.
d. Sinh viên chỉ biết điểm tổng kết cuối học kỳ, sau khi đã chọn cách học.
```

**Bản sau:**

```
Bài tập: nhận dạng tín hiệu học
Xếp mỗi tình huống vào một trong ba dạng học và nêu tín hiệu học.
a. Từ các ảnh ô sàn đã gán nhãn sạch hoặc bẩn, cần đoán nhãn của ảnh mới.
b. Từ các ảnh ô sàn không có nhãn, cần chia ảnh thành các nhóm giống nhau.
c. X chơi với một đối thủ chưa biết, nhận 1 khi vừa thắng và 0 nếu không.   (1, 0 tô màu phần thưởng)
d. Một sinh viên chọn cách học suốt học kỳ và chỉ biết điểm tổng kết ở cuối kỳ.
```

**Lý do:**

- Năm câu cũ tách ý bằng ";" thành mẩu ("Ảnh ô sàn không nhãn; chia nhóm."); bản sau là câu đủ, lời lẽ theo Bài tập 01.2 của ghi chú (NT-RL-20, VP25).
- "đối thủ lạ" đổi "đối thủ chưa biết" theo ghi chú; $1$, $0$ tô màu phần thưởng như ở `L01-2-05`.

**Hình cần sửa:** không.

**Điểm cần tác giả quyết:** không.

---

## Hình cần sửa (cho agent vẽ SVG)

Quy ước chung: giữ màu của deck (xanh đậm `#2F3E7A` cho tác tử và hành động, cam `#B15A2B` cho phần thưởng và đại lượng trả về, lục cho nước của O); nhãn ≤ 10 âm tiết (NT-RL-23), nằm trên phần tử nó gọi tên; `role="img"`, `<title>` khớp nội dung mới; sau khi sửa, điều phối viên sửa `alt` và bỏ đoạn `#svgView(…)` tạm trong `src`.

**H1. `robot-four-cells-deck.svg` → hai tệp mới, cùng `viewBox` (gợi ý `0 0 1180 300`, cắt theo nội dung mới), chồng trong `r-stack`:**

- `robot-four-cells-deck-ban-co.svg` (bước 1): chỉ bàn cờ nhỏ bên trái như hiện tại; dưới bàn một nhãn "X thấy cả bàn cờ". Bỏ nhãn "$O_t = S_t$" (câu trên trang đã nêu).
- `robot-four-cells-deck-robot.svg` (bước 2): dãy bốn ô bên phải như hiện tại, số ô 1–4, robot ở ô 1, rác ở ô 4, ba mũi tên "phải".
  - Bỏ: ba chữ "sạch" rời, nhãn "chưa biết vị trí", nhãn "hút", ba bộ giá trị "(1, còn rác, 0)", "(2, còn rác, 1)", "(3, còn rác, 2)", ba đường chỉ và nhãn "vị trí", "tình trạng ô 4", "lệnh đã dùng", nét đứt "hết 4 lệnh: dừng", mũi tên và nhãn "khác trạng thái".
  - Giữ hoặc thêm: ngoặc lục trên ô 1–3 với nhãn "$O_0 = O_1 = O_2 = $ sạch" (đổi dấu hai chấm thành dấu bằng); nhãn "bẩn" trên ô 4; dưới ô 1, 2, 3 lần lượt "$S_0$", "$S_1$", "$S_2$" (chữ nghiêng, chỉ số dưới); một nhãn nhỏ phía trên bên trái dãy: "robot dọn dãy bốn ô"; một nhãn nhỏ cạnh ngoặc (chỗ của "chưa biết vị trí"): "cảm biến chỉ báo ô đang đứng".
- `robot-four-cells-deck-l1.svg` không còn dùng.
- HTML sau khi có hình (thay khối `r-stack` của `L01-2-06`):

```html
<div class="r-stack">
<img class="fragment" data-fragment-index="1" src="img/lec-01/robot-four-cells-deck-ban-co.svg" width="760" alt="Bên trái một bàn cờ nhỏ, X ở ô 3, 5; O ở ô 2, 7, 8; dưới bàn ghi X thấy cả bàn cờ."/>
<img class="fragment" data-fragment-index="2" src="img/lec-01/robot-four-cells-deck-robot.svg" width="760" alt="Bên phải dãy bốn ô 1 đến 4, trên dãy ghi robot dọn dãy bốn ô; robot ở ô 1, rác ở ô 4, ba mũi tên phải. Ngoặc lục trên ô 1, 2, 3 ghi O 0 = O 1 = O 2 = sạch, cạnh ngoặc ghi cảm biến chỉ báo ô đang đứng; trên ô 4 ghi bẩn. Dưới ô 1, 2, 3 ghi S 0, S 1, S 2."/>
</div>
```

**H2. `phan-loai-moi-truong-deck.svg` (sửa tại chỗ):**

- Nhãn hàng: "quan sát đủ" → "quan sát đầy đủ"; "quan sát thiếu" → "quan sát một phần".
- Ô (đầy đủ, tất định): bỏ đồng hồ, "đã dùng 0/4 lệnh", "thấy đủ bốn ô", "(biến thể)"; thêm "thấy cả dãy và số lệnh đã dùng" (có thể hai dòng).
- Ô (đầy đủ, ngẫu nhiên): "O chọn đều (σ)" → "O chọn đều các ô trống" (giữ màu lục).
- Ô (một phần, ngẫu nhiên): bỏ "(biến thể)"; giữ nét đứt cong, "lệnh có khi trượt", "chỉ thấy một ô".
- Bỏ mũi tên và nhãn "tính kết quả trung bình" dưới cột luật ngẫu nhiên, mũi tên và nhãn "nhớ quan sát cũ" bên phải hàng quan sát thiếu (hai câu "Nhận xét." trên trang thay chúng).
- Cắt `viewBox` theo nội dung còn lại. Không đổi tên tệp; `alt` viết lại theo nội dung mới.

**H3. `nhan-thuong-p-deck.svg` → hai tệp mới, cùng `viewBox` cắt theo nội dung (gợi ý `0 0 1000 215`; phần dưới trống của lớp ba dạng học bỏ hẳn):**

- `nhan-thuong-p-deck-nhan.svg` (bước 1): bàn $p$ bên trái, ô 9 tô vàng, mũi tên tới ô 9; hai nhãn "nhãn", "chỉ ô 9" gộp thành một nhãn "nhãn: nước đúng là ô 9".
- `nhan-thuong-p-deck-thuong.svg` (bước 2): bàn bên phải với X ở ô 4 tô vàng, mũi tên lục tới thẻ "$R_1 = 0$" màu cam.
  - Nhãn mũi tên "O đáp 1" → "O đi ô 1" (cùng cách ghi với `L01-2-01`, `L01-2-05`).
  - Giữ "phần thưởng" (cam) cạnh thẻ $R_1=0$; bỏ "kết quả", "sau ô 4".
  - Dấu "?" ở ô 1, 6, 9 giữ; nhãn "?: X chưa thử, chưa biết" → "?: nước X chưa thử".
- HTML sau khi có hình (thay `<img>` của `L01-2-08`):

```html
<div class="r-stack">
<img class="fragment" data-fragment-index="1" src="img/lec-01/nhan-thuong-p-deck-nhan.svg" width="760" alt="Bên trái bàn p: X ở ô 3, 5; O ở ô 2, 7, 8; ô 9 tô vàng, mũi tên tới ô 9 với nhãn nhãn: nước đúng là ô 9."/>
<img class="fragment" data-fragment-index="2" src="img/lec-01/nhan-thuong-p-deck-thuong.svg" width="760" alt="Bên phải bàn p với X vừa đi ô 4 (tô vàng); mũi tên lục ghi O đi ô 1 tới thẻ R 1 = 0 màu cam, cạnh thẻ ghi phần thưởng; ô 1, 6, 9 mang dấu hỏi, nhãn dấu hỏi: nước X chưa thử."/>
</div>
```

**H4. `learning-signals-deck-nhom.svg` (sửa tại chỗ):**

- Cắt `viewBox` còn phần ba khối (gợi ý `0 205 1000 380`; nội dung hiện ở y 220–580).
- Nhãn dưới khối "Không giám sát": "không có tín hiệu học" → "không có đầu ra đúng" (ghi chú, Định nghĩa 01.5: học không giám sát vẫn là một dạng học, chỉ không có nhãn; dạng thứ hai "không cho đầu ra nào").
- Khối "Tăng cường": trong khối "phần thưởng / đánh giá / hành động đã chọn" → "phần thưởng sau mỗi hành động"; nhãn dưới khối "chấm hành động" → "đánh giá hành động đã chọn" (văn phong học thuật; không lặp chữ trong khối).
- Giữ khối "Có giám sát" ("nhãn đúng cho mỗi mẫu", dưới khối "đầu ra đúng") và hình các ảnh ô sàn.
- HTML sau khi có hình: trong `L01-2-09`, bỏ `#svgView(viewBox(0,205,1000,380))` khỏi `src`, sửa `alt` theo nhãn mới.

Cũng bỏ đoạn `#svgView(…)` tạm ở `L01-2-06` và `L01-2-08` khi thay khối theo H1, H3.

## Kiểm máy sau lượt sửa của biên tập viên (bản tạm, trước khi có hình mới; bản cuối ở đầu tệp)

- `deck_lint.py --course rl-plan`: 0 phát hiện trên `L01-2-06` … `L01-2-13` (trước lượt: `SEMI2` ở `2-11`); toàn deck 11 phát hiện: `LINE20` ở `2-02`, `2-04` (hai trang tác giả đã duyệt), tám phát hiện ở mạch 6 và `STRUCT` cấp deck, đều có từ trước lượt này.
- `area_check.py`: `2-06` 49 %, `2-07` 45 %, `2-08` 36 %, `2-09` 44 %, `2-10` 51 % (bảng), `2-11` 66 % (trên mục tiêu 55 %, dưới trần 70 %), `2-12` 34 %, `2-13` 43 %; 0 tràn khung.
- Ảnh 1600 × 900 và 390 × 844 đã xem; 0 lỗi KaTeX, 0 lỗi trang.
