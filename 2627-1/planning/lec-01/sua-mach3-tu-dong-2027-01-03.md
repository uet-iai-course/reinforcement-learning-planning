# Sửa tự động mạch 3 Bài 01 theo NT-RL-25/26/27 (2027-01-03)

Tóm tắt mạch sau khi sửa. Mạch 3 có bốn cụm, khớp bốn cụm khóa của trang tiêu đề mạch:

1. Phần thưởng của một bước: "Phần thưởng của một bước" (`L01-3-01`), "Tính chất của phần thưởng" (`L01-3-02`, có định hình phần thưởng), "Nhận dạng phần thưởng" (`L01-3-03`).
2. Phiên và phần thưởng trễ: "Phiên và phần thưởng trễ" (`L01-3-04`).
3. Lợi tức và hệ thức truy hồi: "Lợi tức" (`L01-3-05`), "Câu hỏi: lợi tức ở cuối phiên" (`L01-3-06`), "Hệ thức truy hồi của lợi tức" (`L01-3-07`), rồi trang mới "Ví dụ: tính lùi lợi tức của robot" (`L01-3-07b`). Trang mới là ví dụ tính tay của mạch (NT23), dựa trên Ví dụ 01.5 của ghi chú, và cùng dạng bảng với bài tập `L01-3-10`.
4. Cận trên của lợi tức (`L01-3-08`), rồi bảng liên hệ thực tế (`L01-3-09`) và bài tập (`L01-3-10`).

Mạch không định nghĩa lại phần thưởng (NT-RL-27 k). Không còn tiêu đề câu hỏi, tiêu đề "ví dụ và phi ví dụ" hay nhãn "Phi ví dụ". "Định nghĩa." chỉ đứng trước định nghĩa hình thức (phiên, lợi tức). Thuật ngữ theo quyết định của tác giả ngày 2027-01-03: "phiên (episode)", "bước" (danh từ, thay "chuyển"), "cận trên". Không trang nào nói lại điều trang trước trong mạch đã nêu. Deck có 72 trang, bằng trần; `L01-3-07b` là trang thêm duy nhất.

## Quyết định của tác giả trong lượt này (2027-01-03)

| Nội dung | Lời tác giả | Đã áp ở |
|---|---|---|
| Thuật ngữ cho cả học phần: episode = "phiên (episode)"; lần chuyển từ $t$ sang $t+1$ = "bước"; một ván = một phiên; lượt của người chơi = "lượt đi", "nước đi"; "dãy tương tác" giữ nguyên | "ok theo đề xuất (thuật ngữ cho cả học phần)" | mặt trang, ghi chú diễn giả và alt của `L01-3-00` … `L01-3-10`; tên tiếng Anh "(episode)" chỉ ghi ở `L01-3-04`, lần đầu trong deck |
| "đến phiên X" thành "đến lượt X đi" (VP-RL-12, bổ sung của điều phối viên) | | mạch 3 không có chỗ nào; mạch 1–2 còn, xem "Việc cho điều phối viên" |
| "cận của lợi tức" thành "cận trên của lợi tức" | "cận của lợi tức --> cận trên của lợi tức" | cụm khóa `L01-3-00`; tiêu đề và ghi chú `L01-3-08` |
| Tính chất thứ nhất: "là một số thực (có thể âm, dương hoặc bằng 0)" | nguyên văn | `L01-3-02` |
| Bổ sung khái niệm định hình phần thưởng (reward shaping) | "cần bổ sung khái niệm reward shaping" | `L01-3-02`; ghi chú bài giảng §3.1 |
| Khối định hình phần thưởng dùng đúng bản của tác giả | "đoạn này dài quá", kèm khối viết lại: tiêu đề in đậm và hai dòng | `L01-3-02`, giữ nguyên văn; ý "để tác tử học nhanh hơn" chuyển sang ghi chú diễn giả |
| Giả thiết chặn dùng $R_t$ | "dùng R_t thay vì R_t+1" | `L01-3-02`: $\lvert R_t\rvert\le R_{\max}$; các chỗ khác giữ $R_{t+1}$ sau $A_t$ |
| Câu mở `L01-3-02` bỏ "mà môi trường trả về" | "bỏ cụm 'mà môi trường trả về' vì việc này đã nói rồi" | `L01-3-02`. Bài học áp cho cả mạch: trang không nói lại điều trang trước trong mạch đã nêu. Vì vậy dòng "Nhắc lại:" của `L01-3-03` cũng bị bỏ, vì ba tính chất nằm ngay ở trang trước |
| Ô đầu của bảng `L01-3-03` viết lại để không đọc nhầm "−0,1" thành "−0" | "-0 nghĩa là gì ?", "ok hãy viết lại để không bị hiểu nhầm" | `L01-3-03`: "robot bị trừ 0,1 mỗi lần di chuyển: $R_{t+1}=-0{,}1$" (công thức xuống dòng trong ô), thêm một câu nêu quy tắc của robot. Cả mạch: không để số âm trần ngay sau động từ như "nhận"; ở `L01-3-07b`, `L01-3-09` và `L01-3-10` dùng "$R_{t+1}=…$", "bị trừ" và "được cộng" |
| Dùng lint để kiểm soát sau từng trang | "trong quá trình làm mạch 3, sử dụng tool lint để kiểm soát" | mục "Kiểm soát bằng lint" |

---

### Phần thưởng và lợi tức (L01-3-00), trang tiêu đề mạch

Mẫu theo: `L01-2-00` (cụm khóa chỉ gọi tên, mỗi cụm khóa ứng với một cụm trang).

Bản trước:

```
3. Phần thưởng và lợi tức
• phần thưởng của một chuyển do bài toán quy định
• phần thưởng trễ
• lợi tức, tổng phần thưởng tới hết lượt
• hệ thức truy hồi của lợi tức
• cận của lợi tức trên lượt hữu hạn
```

Bản sau:

```
3. Phần thưởng và lợi tức
• phần thưởng của một bước
• phiên và phần thưởng trễ
• lợi tức và hệ thức truy hồi
• cận trên của lợi tức
```

Lý do:
- Theo NT-RL-27 (i), mỗi cụm khóa ứng với một cụm trang: 3-01…3-03, 3-04, 3-05…3-07b, 3-08.
- Phần giải thích ("do bài toán quy định", "tổng phần thưởng tới hết lượt") chuyển sang ghi chú diễn giả, như tác giả làm ở `L01-2-00`.
- Cụm khóa dùng thuật ngữ mới: "bước", "phiên", "cận trên".

Hình cần sửa: không.

Điểm cần tác giả quyết: không.

### Phần thưởng của một bước (L01-3-01)

Mẫu theo:
- `L01-2-04`: khái niệm được giới thiệu bằng câu định danh; câu hiện cùng phần hình nó nói; câu tổng kết hiện sau cùng.
- `L01-2-01`: tiêu đề là danh từ.

Bản trước:

```
Kết quả của ván ghi bằng con số nào
Kết quả ván phải ghi thành số sau mỗi chuyển (transition) S_t → S_{t+1}.
[hình vòng tương tác; bước 1: mũi tên A_t, O_{t+1}, R_{t+1}, dải "một chuyển"]
[bước 2, bảng ngang] Sau chuyển | thắng | hòa | thua | chưa hết ván ; phần thưởng | 1 | 0 | 0 | 0
```

Bản sau:

```
Phần thưởng của một bước
Bước từ t sang t+1 đưa trạng thái S_t, qua hành động A_t, tới trạng thái S_{t+1}.
[hình trái, như cũ]      | [bước 1] Phần thưởng R_{t+1} đánh giá bước đó, nên mang chỉ số t+1.
                         | [bước 2] Ở Tic-tac-toe, mục tiêu thắng ván được ghi thành phần thưởng của từng bước.
                         |          [bảng dọc] Sau bước | Phần thưởng: X thắng 1; hòa 0; X thua 0; chưa hết ván 0
```

Lý do:
- Tiêu đề cũ là câu hỏi; tiêu đề mới là danh từ gọi tên khái niệm (NT-RL-27 a).
- Trang nêu khái niệm "bước" theo nghĩa một lần chuyển trạng thái, kèm ký hiệu (NT-RL-27 c, d). Câu về chỉ số $t+1$ là điều mạch 3 thêm vào so với mạch 2.
- Câu Tic-tac-toe cùng bảng thuộc ví dụ đang chạy (NT-RL-27 b) và hiện sau cùng (e). Bảng chuyển sang dạng dọc để trang không tràn khung (NT-RL-25).
- Tên tiếng Anh "(transition)" chuyển sang ghi chú diễn giả ("một lần chuyển trạng thái (transition)"), khớp ghi chú bài giảng.

Hình cần sửa: `vong-tuong-tac-don-deck-l3.svg` (tùy chọn).
- Dải thời gian dưới khối tác tử đang ghi "O_t, A_t" ở mốc $t$ và "R_{t+1}, O_{t+1}" ở mốc $t+1$. Đề xuất đổi thành "S_t" và "S_{t+1}": trang định nghĩa bước trên trạng thái, và các mũi tên đã mang $A_t$, $O_{t+1}$, $R_{t+1}$ (NT-RL-24 c).
- Giữ vị trí, màu và thẻ `<img>`. Alt đổi "mốc t ghi O t, A t, mốc t + 1 ghi R t+1, O t+1" thành "mốc t ghi S t, mốc t + 1 ghi S t+1".
- Nhãn "một bước" do tác tử sửa hình thuật ngữ đổi; alt đã ghi "nhãn một bước".

Điểm cần tác giả quyết:
- Có ghi tên tiếng Anh "(transition)" trên mặt trang không? Hiện tên này chỉ ở ghi chú diễn giả, vì "bước" là từ thường và đã dùng từ mạch 2 ("tại mỗi bước $t$").

### Tính chất của phần thưởng (L01-3-02)

Mẫu theo:
- `L01-2-06`: trang đã rõ là trang khái niệm thì không cần nhãn "Định nghĩa."; mỗi tính chất là một câu ngắn riêng.
- Các bản sửa tay của tác giả ngày 2027-01-03 trên chính trang này.

Bản trước:

```
Phần thưởng
Định nghĩa. Phần thưởng (reward) R_{t+1}: số môi trường trả sau A_t.
• một số thực;   • mỗi chuyển một số;   • do bài toán quy định.
Giả thiết: |R_{t+1}| ≤ R_max, độ lớn tối đa của thưởng; cờ: R_max = 1.
```

Bản sau:

```
Tính chất của phần thưởng
Phần thưởng R_{t+1} sau hành động A_t có ba tính chất:
• là một số thực (có thể âm, dương hoặc bằng 0);
• gắn với đúng một bước;
• do bài toán quy định, tác tử không đổi được.
[bước 1] Định hình phần thưởng (reward shaping):
• Người đặt bài toán có thể thưởng/phạt thêm cho bước tiến gần/xa đích.
• Phần thưởng mới có thể thay đổi hành vi tốt nhất.
[bước 2] Giả thiết: có hằng số R_max với |R_t| ≤ R_max ở mọi bước; ở Tic-tac-toe, R_max = 1.
```

Lý do:
- Mạch 2 (`L01-2-04`) đã định nghĩa phần thưởng. Trang này không định nghĩa lại và không ghi lại "(reward)" (NT-RL-27 k, `KN-LAPDN`). Trang chỉ nêu điều mạch 3 thêm: các tính chất, quyền đổi cách tính phần thưởng của người đặt bài toán, và giả thiết chặn.
- Câu mở, tính chất thứ nhất, khối định hình phần thưởng và $R_t$ trong giả thiết theo đúng lời tác giả (xem bảng quyết định).
- Ghi chú diễn giả có hai ví dụ, nguồn Sutton và Barto (2018), §3.2, tr. 54 và §17.4:
  - robot được thưởng thêm $+0{,}1$ mỗi lần sang phải, nên bước tiến về ô 4 nhận $0$ thay vì $-0{,}1$;
  - thưởng cho việc ăn quân trong cờ vua có thể khiến tác tử ăn quân mà thua ván.

Sửa ghi chú bài giảng (`materials/lec-01/lecture-note.md`, chỉ §3.1, được điều phối viên cho phép):
- Thêm một đoạn sau đoạn "Ván X 4, O 1, X 6 … vẫn thỏa Định nghĩa 01.7". Đoạn này nói bốn ý:
  - tác tử không đổi được phần thưởng, nhưng người đặt bài toán đổi được cách tính;
  - việc thưởng thêm cho bước tiến gần đích để học nhanh hơn gọi là định hình phần thưởng (reward shaping);
  - ví dụ robot: $-0{,}1+0{,}1=0$;
  - khoản thưởng thêm có thể làm hành vi tốt nhất thay đổi (Sutton và Barto 2018, §17.4).
- Thêm "§17.4 cho định hình phần thưởng" vào mục Sutton và Barto của tài liệu tham khảo.
- Câu trong ghi chú được viết khác câu trên trang, để không vướng `NOTECOPY` (NT4). `note_checks.py` đạt.

Hình cần sửa: không.

Điểm cần tác giả quyết:
- Giả thiết $R_{\max}$ hiện ở bước 2, sau khối định hình phần thưởng. Có đưa lên ngay sau ba tính chất không? Trang `L01-3-08` nêu lại giả thiết dưới dạng $\lvert R_k\rvert\le R_{\max}$ để trang đó tự đủ (NT-RL-26).

### Nhận dạng phần thưởng (L01-3-03)

Mẫu theo:
- `L01-2-03`: tiêu đề nói điều trang chỉ ra, không gọi tên loại trang; các hàng bảng viết cùng một kiểu.
- Ô đầu của bảng theo đúng bản tác giả ngày 2027-01-03.

Bản trước:

```
Phần thưởng: ví dụ và phi ví dụ
Ví dụ: X thắng, R_1 = 0, R_2 = 1.
[bảng] Phi ví dụ | Vi phạm: "ô 9 đúng" | một số thực; thiếu R_1 | mỗi chuyển một số; X tự cộng điểm | do bài toán quy định
[bước] Lượt (episode): các chuyển từ đầu tới bước cuối T.
```

Bản sau:

```
Nhận dạng phần thưởng
Robot dọn dãy bốn ô được cộng 1 khi hút được rác và bị trừ 0,1 mỗi lần di chuyển.
[bảng] Tín hiệu | Phần thưởng? | Lý do
  robot bị trừ 0,1 mỗi lần di chuyển:
  R_{t+1} = −0,1 | có | phần thưởng có thể âm
  [bước] câu "nước đúng là ô 9" | không | không phải một số
  [bước] điểm cả ván, ghi một lần | không | không gắn với một bước
  [bước] X tự cộng điểm cho mình | không | do tác tử tự đặt
```

Lý do:
- Bỏ tiêu đề "ví dụ và phi ví dụ" và nhãn "Phi ví dụ" (NT-RL-27 a, NT-RL-24 d; `KN-TIEUDE`, `M1-PHIVIDU`).
- Hàng "thiếu $R_1$" đổi thành "điểm cả ván, ghi một lần", theo đúng phi ví dụ của ghi chú §3.1 (NT3).
- Chi phí di chuyển của robot xuất hiện lần đầu trên trang này. Câu đầu nêu đủ quy tắc của robot để trang tự đủ (NT-RL-26). Ghi chú diễn giả nêu $c=0{,}1$.
- Bỏ dòng "Nhắc lại:" ba tính chất, vì chúng ở ngay trang trước (bài học từ quyết định của tác giả về `L01-3-02`). Nhờ vậy diện tích giảm từ 84% xuống 61%.
- Dòng "Lượt (episode)" chuyển sang `L01-3-04`, nơi hình có $T$.

Hình cần sửa: không.

Điểm cần tác giả quyết:
- Hàng "X tự cộng điểm cho mình" không có trong ghi chú. Hàng này minh họa tính chất thứ ba và có từ bản trước. Giữ, hay thay bằng một hàng của ghi chú?

### Phiên và phần thưởng trễ (L01-3-04)

Mẫu theo:
- `L01-2-04`: định nghĩa hiện cùng phần hình nó nói; câu tổng kết hiện sau cùng.
- `L01-2-06b`: chữ đặt dưới hình, mỗi câu một dòng.

Bản trước:

```
Hai nước cùng nhận 0, kết quả khác nhau
[chữ trái, hẹp]
[bước 3] Định nghĩa. Phần thưởng trễ (delayed reward): hậu quả của một nước chỉ hiện ở các phần thưởng sau.
[bước 3] Phi ví dụ: quảng cáo hiện một lần, thưởng đến ngay.
[hình phải: hai ván; bước 1 kết quả; bước 2 thẻ T và mũi tên "nước 4 góp phần"]
```

Bản sau:

```
Phiên và phần thưởng trễ
[hình trên, rộng 780, các bước như cũ]
[bước 2] Định nghĩa. Phiên (episode) là dãy tương tác từ bước 0 tới bước kết thúc T.
[bước 3] Phần thưởng bị trễ (delayed reward) khi hậu quả của một nước chỉ hiện ở các bước sau.
```

Lý do:
- Tiêu đề là danh từ và khớp cụm khóa (NT-RL-27 a).
- Nhãn "Định nghĩa." (NT-RL-27 c, `KN-DINHNGHIA`):
  - "Phiên" có ký hiệu $T$, nên là định nghĩa hình thức và giữ nhãn.
  - Phần thưởng trễ chỉ là mô tả, nên bỏ nhãn. Câu cũ còn là mẩu không động từ (`NOVERB`).
- Thứ tự hiện (NT-RL-27 e): định nghĩa phiên hiện cùng lớp thẻ $T$ ở bước 2. Câu phần thưởng trễ là hệ quả của cả trang, nên đứng cuối và hiện sau cùng.
- Phép so sánh với quảng cáo là ý phụ, nên chuyển sang ghi chú diễn giả dưới dạng "So sánh với …" (NT-RL-24 d, NT17). Việc cắt phiên sau $L$ hành động cũng để ở ghi chú.
- Hình đưa lên trên, chữ xuống dưới toàn bề rộng, nên mỗi câu gọn một dòng thay vì bốn dòng hẹp (NT-RL-27 h).

Hình cần sửa: `delayed-reward-deck-l2.svg`.
- Tách mũi tên đứt màu vàng cùng nhãn "nước 4 góp phần" ra một lớp mới `delayed-reward-deck-l2b.svg`: cùng viewBox 0 0 1200 600, nền trong suốt, giữ màu và vị trí.
- Lớp `l2` chỉ còn hai thẻ $T=2$ và $T=1$. Alt của `l2` đổi thành "Thẻ T = 2 dưới bàn thắng ở hàng trên, thẻ T = 1 bên phải bàn thua ở hàng dưới."
- Thêm thẻ `<img>` ngay sau lớp `l2`. Nhờ vậy mũi tên "góp phần" hiện cùng câu phần thưởng trễ (NT-RL-27 e):

```html
<img class="fragment" data-fragment-index="3" src="img/lec-01/delayed-reward-deck-l2b.svg" width="780" alt="Mũi tên đứt màu vàng từ nhãn R 2 = 1 vòng ngược về nước X 4 của bước đầu, nhãn nước 4 góp phần."/>
```

Điểm cần tác giả quyết: không.

### Lợi tức (L01-3-05)

Mẫu theo: `L01-2-02` (định nghĩa là câu đầy đủ "X là …" có ký hiệu); công thức theo NT31.

Bản trước:

```
Lợi tức
[hình trái: hai ván, G_0 = 0 + 1 = 1, G_0 = 0, hộp "giữa ván thưởng 0, nên G_0 = R_T"]
[bước 1] Trực quan. Hai ván cùng thưởng đầu 0 nhưng lợi tức khác nhau.
[bước 2] Định nghĩa. Lợi tức (return) từ bước t:
[bước 2] G_t = R_{t+1} (1) + R_{t+2}+…+R_T (2), G_T = 0.   (1) thưởng ngay sau t · (2) thưởng còn lại
```

Bản sau:

```
Lợi tức
Định nghĩa. Lợi tức (return) từ bước t là tổng mọi phần thưởng đến sau bước t:
G_t = R_{t+1} (1) + R_{t+2}+…+R_T (2), G_T = 0.
(1) phần thưởng ngay sau bước t · (2) các phần thưởng còn lại tới bước T
[bước 1, hình trái]   | [bước 2] Trực quan. Hai ván cùng nhận R_1 = 0, nhưng lợi tức G_0 phân biệt ván thắng với ván thua.
```

Lý do:
- Trang trước đã đặt tình huống cần lợi tức (hai nước cùng nhận $0$). Trang này là bước định nghĩa của cụm (NT-RL-27 i).
- Hình hiện sau công thức, đóng vai dòng thế số của định nghĩa (NT31). Ở bản trước, hình mang $G_0$ trước khi $G_t$ được định nghĩa.
- Câu định nghĩa viết đầy đủ; chú giải gọi đúng tên từng số hạng, không rút thành "thưởng".
- Câu "Trực quan." cũ thiếu động từ (`NOVERB`). Câu mới có động từ và nói điều hình chưa nói.
- Ý "$G_0=R_T$ ở Tic-tac-toe" chuyển sang ghi chú diễn giả.

Hình cần sửa: `delayed-reward-deck-l3.svg`.
- Bỏ hộp xanh dưới cùng "giữa ván thưởng 0, nên G 0 = R T". Ý này đã ở ghi chú diễn giả, và hình chỉ nên mang điều trang đang nói (NT-RL-27 e). Có thể thu viewBox phía dưới cho gọn.
- Thẻ `<img>` giữ nguyên. Alt bỏ câu cuối "Dưới cùng một hộp xanh hai dòng: giữa ván thưởng 0, nên G 0 = R T."

Điểm cần tác giả quyết: không.

### Câu hỏi: lợi tức ở cuối phiên (L01-3-06)

Mẫu theo: `L01-2-12` (tiêu đề "Câu hỏi: …", hộp không lặp nhãn, vẽ lại đối tượng được hỏi, lời giải hiện sau).

Bản trước:

```
Lợi tức: ví dụ và phi ví dụ
[hình: dải "Ví dụ" G_0, G_1; dải "Phi ví dụ"; bước 1: R_1 ≠ G_0, thiếu R_2; bước 3: G_2 = 0 và R_1 + R_2 ≠ G_2]
[bước 2, hộp] Câu hỏi: ở ván thắng, R_1 + R_2 có phải G_2?
[bước 3] Lời giải: không; sau bước 2 không còn thưởng nên G_2 = 0.
```

Bản sau:

```
Câu hỏi: lợi tức ở cuối phiên
[hộp] Một ván thắng có R_1 = 0, R_2 = 1 và kết thúc ở bước 2. Tổng R_1 + R_2 có phải lợi tức G_2 không?
[hình: dải trái G_0, G_1; bước 1: G_2 = 0 và R_1 + R_2 ≠ G_2, "đã nhận đến bước 2"]
[bước 1] Lời giải: không, vì sau bước 2 không còn phần thưởng nào, nên G_2 = 0.
```

Lý do:
- Trang thành câu hỏi của mạch (NT33). Tiêu đề có dạng "Câu hỏi: …" và hộp không lặp nhãn (NT-RL-27 a). Tiêu đề cũ gọi tên loại trang (`KN-TIEUDE`).
- Dữ kiện của ván thắng nằm ngay trong hộp, nên trang tự đủ (NT-RL-26). Hình ở trạng thái đầu không lộ lời giải (NT-RL-27 g).
- Bỏ lớp "R_1 ≠ G_0", vì trang "Lợi tức" đã nói ý này. Lớp lời giải hiện cùng câu "Lời giải:", nên `KN-DONGBO` không còn.
- Nhầm lẫn "lấy riêng $R_1$ làm $G_0$" chuyển sang ghi chú diễn giả.

Hình cần sửa: `truc-loi-tuc-deck-base.svg` và `truc-loi-tuc-deck-l2.svg`.
- `base`:
  - bỏ nhãn "Ví dụ" và "Phi ví dụ";
  - dải trái ghi "lợi tức từ mỗi mốc" (5 âm tiết);
  - dải phải không có tiêu đề, vì tiêu đề ở đó sẽ lộ lời giải;
  - alt đổi "Dải trái, Ví dụ: …" thành "Dải trái, lợi tức từ mỗi mốc: …" và "Dải phải, Phi ví dụ: chỉ có trục" thành "Dải phải: chỉ có trục".
- `l2`: dời ngoặc đỏ, "R_1 + R_2 ≠ G_2" và "đã nhận đến bước 2" lên khoảng trống của lớp `l1` cũ (y ≈ 340–420 trong viewBox 0 0 1000 420), để hình thấp hơn. Lớp `truc-loi-tuc-deck-l1.svg` không còn được dùng.
- Thẻ `<img>` giữ như hiện tại: base không có fragment; `l2` là fragment 1, rộng 700.

Điểm cần tác giả quyết:
- Trang câu hỏi giữ vị trí cũ, ngay sau định nghĩa lợi tức và trước hệ thức truy hồi. Nếu muốn câu hỏi đứng cuối cụm như ở mạch 2 thì phải đổi thứ tự trang; lượt này không đổi.

### Hệ thức truy hồi của lợi tức (L01-3-07)

Mẫu theo: `L01-2-02` (phát biểu có ký hiệu, tính chất ngắn); công thức theo NT31.

Bản trước:

```
Hệ thức truy hồi của lợi tức
Mệnh đề. Lượt kết thúc tại T:
G_t = R_{t+1} + [R_{t+2}+…+R_T]_{G_{t+1}}
[bước 1] G_t = R_{t+1} + G_{t+1}, 0 ≤ t < T, G_T = 0.
Chứng minh. Ngoặc trên là G_{t+1}.        | [hình bảng tính ngược ván thắng, bước 2–4]
[bước 5] Nhận xét. Tính lùi từ cuối, mỗi bước một phép cộng, nên cần ván đã kết thúc.
```

Bản sau:

```
Hệ thức truy hồi của lợi tức
Mệnh đề. Với một phiên kết thúc tại bước T:
G_t = R_{t+1} (1) + G_{t+1} (2), 0 ≤ t < T, G_T = 0.
(1) phần thưởng của bước kế tiếp · (2) lợi tức từ bước t+1
[bước 1] Chứng minh. Tách số hạng đầu khỏi tổng định nghĩa lợi tức:
[bước 1] G_t = R_{t+1} + [R_{t+2}+…+R_T]_{G_{t+1}}.
[bước 2] Nhận xét. Khi phiên đã kết thúc, hệ thức tính lùi được mọi lợi tức từ G_T = 0.
```

Lý do:
- Phát biểu đứng trước chứng minh. Công thức trung tâm có hai số hạng gắn nhãn, kèm chú giải (NT31).
- Dòng chứng minh nói phép biến đổi bằng một câu đầy đủ.
- Bảng tính ngược của ván thắng chuyển thành ví dụ tính tay ở trang mới `L01-3-07b`, với dữ liệu robot có phần thưởng khác $0$ ở cả bốn bước. Phép thế số trên ván thắng nằm ở ghi chú diễn giả. Mỗi trang một ý (NT-RL-27 h).
- Nhận xét gọn một dòng; ý "mỗi bước một phép cộng" chuyển sang ghi chú diễn giả.

Hình cần sửa: không. Các tệp `truy-hoi-loi-tuc-deck-*.svg` không còn được dùng; giữ hay xóa do điều phối viên quyết.

Điểm cần tác giả quyết: không.

### Ví dụ: tính lùi lợi tức của robot (L01-3-07b, trang mới)

Mẫu theo: `L01-2-05` (dãy nhiều bước là bảng một hàng mỗi bước, hiện dần; kết luận là một câu, không là nhãn).

Bản trước: không có. Bảng tính ngược của ván thắng nằm trong hình của `L01-3-07`.

Bản sau:

```
Ví dụ: tính lùi lợi tức của robot
Từ ô 1, robot dọn dãy bốn ô sang phải ba lần rồi hút rác ở ô 4, nên T = 4.
Mỗi lần di chuyển cho R_{t+1} = −0,1, lần hút được rác cho R_{t+1} = 1.
[bảng] t | R_{t+1} | G_t = R_{t+1} + G_{t+1}
  4 | — | 0
  [bước 1] 3 | 1 | 1 + 0 = 1
  [bước 2] 2 | −0,1 | −0,1 + 1 = 0,9
  [bước 3] 1 | −0,1 | −0,1 + 0,9 = 0,8
  [bước 4] 0 | −0,1 | −0,1 + 0,8 = 0,7
[bước 5] Cộng trực tiếp theo định nghĩa cho cùng kết quả:
         G_0 = 3·(−0,1) + 1 = 0,7.
```

Lý do:
- Đây là ví dụ tính tay duy nhất của mạch (NT23): công thức ở đầu cột, mỗi hàng một bước, đủ mọi giá trị trung gian, có phép kiểm. Số liệu theo Ví dụ 01.5 của ghi chú và đã được tính lại: $3\cdot(-0{,}1)+1=0{,}7$.
- Quy tắc phần thưởng viết dưới dạng "$R_{t+1}=…$", không để số âm trần sau động từ (quyết định của tác giả về `L01-3-03`).
- Trang thỏa `KN-HANHTRINH`: trước lượt này, mạch có định nghĩa mà không có trang "Ví dụ".
- Bài tập `L01-3-10` dùng cùng dạng bảng và cùng robot (CLAUDE.md của học phần, mục trang bài tập).
- Trang này dùng suất trang thêm duy nhất; deck lên 72 trang, bằng trần NT-RL-15(a).

Hình cần sửa (tùy chọn): hình mới `robot-tinh-lui-deck.svg`.
- Kích thước: viewBox khoảng 0 0 700 120.
- Nội dung: dãy bốn ô 1–4 (kiểu ô của `robot-cau-hoi-deck.svg`), robot ở ô 1, rác ở ô 4. Ba mũi tên "sang phải" nối các ô, mỗi mũi tên ghi "R = −0,1" màu cam của `\tA`. Ở ô 4 ghi "hút: R = 1". Không có lớp hiện dần.
- Vị trí: giữa hai câu dữ kiện và bảng:

```html
<img class="fig-center" src="img/lec-01/robot-tinh-lui-deck.svg" width="560" alt="Dãy bốn ô 1 đến 4, robot ở ô 1, rác ở ô 4; ba mũi tên sang phải, mỗi mũi tên ghi R = −0,1; ở ô 4 ghi hút: R = 1."/>
```

- Trang đang sát chân trang (diện tích 46%, phép kiểm cuối gần footer). Nếu thêm hình thì phải gộp hai câu dữ kiện vào hình và đo lại.

Điểm cần tác giả quyết:
- Có thêm hình dãy bốn ô nói trên không? Hiện hai câu dữ kiện đã đủ để tính.

### Cận trên của lợi tức (L01-3-08)

Mẫu theo: `L01-2-04` (hình và chữ hiện cùng nhịp; câu hệ quả cuối trang hiện sau cùng).

Bản trước:

```
Cận của lợi tức khi độ dài lượt bị chặn
[hình cận lợi tức, không fragment] [bước 3: robot kẹt ở mép]
Giả thiết: mọi lượt T ≤ L; |R_k| ≤ R_max.
|G_t| ≤ Σ|R_k| ≤ (T−t)R_max ≤ L R_max        | [bước 2] Chứng minh. Bất đẳng thức tam giác, rồi đếm T − t số hạng.
[bước 1] |G_0| = |0+1| ≤ … ≤ 2·1 ≤ 5·1      | [bước 3] Lưu ý: lượt vô hạn có thể làm tổng thưởng vô hạn.
```

Bản sau:

```
Cận trên của lợi tức
[bước 2: hình cận lợi tức] [bước 3: robot kẹt ở mép]
Giả thiết: mỗi phiên có T ≤ L hành động và |R_k| ≤ R_max ở mọi bước.
|G_t| ≤ Σ|R_k| ≤ (T−t)R_max ≤ L R_max        | [bước 1] Chứng minh. Áp dụng bất đẳng thức tam giác, rồi đếm T − t số hạng.
[bước 2] |G_0| = |0+1| ≤ … ≤ 2·1 ≤ 5·1      | [bước 3] Lưu ý: khi số hành động không bị chặn, lợi tức có thể không hữu hạn.
```

Lý do:
- Tiêu đề theo lời tác giả, dạng ngắn "Cận trên của lợi tức" (≤ 10 từ, `KN-TIEUDE`).
- Giả thiết nói rõ $L$ là số hành động, nên trang tự đủ (NT-RL-26).
- Thứ tự hiện (NT-RL-27 e):
  1. giả thiết và cận tổng quát;
  2. chứng minh;
  3. hình ván cờ, cùng dòng thế số mà hình minh họa;
  4. trường hợp số hành động không bị chặn.
- Dòng chứng minh có động từ (`NOVERB`). Dòng "Lưu ý" gọi đúng đại lượng (lợi tức) thay cho "tổng thưởng".
- Diện tích 64%, dưới trần 70%. Sau bảng `L01-3-09`, đây là trang đậm nhất của mạch; muốn giảm thêm thì sửa hình như dưới đây.

Hình cần sửa: `can-loi-tuc-deck.svg`.
- Nhãn "p" trên bàn cờ đổi thành "thế cờ"; nhãn "từ p: T ≤ 2" đổi thành "từ thế cờ này: T ≤ 2". Lý do: NT-RL-26 không cho dùng tên riêng đặt ở mạch khác.
- Alt trên deck đã viết theo bản sau ("Bên trái một thế cờ", "từ thế cờ này, T ≤ 2").
- Thẻ `<img>` giữ như hiện tại: fragment 2, rộng 560.

Điểm cần tác giả quyết:
- Tiêu đề đầy đủ "Cận trên của lợi tức khi độ dài phiên bị chặn" có 11 từ, vượt giới hạn 10 từ của `KN-TIEUDE`. Đã chọn dạng ngắn; điều kiện về độ dài phiên nằm ở dòng "Giả thiết:".

### So sánh: phần thưởng và lợi tức (L01-3-09)

Mẫu theo:
- `L01-2-10`: câu tổng kết nêu hệ quả, đứng cuối, hiện sau cùng.
- `L01-2-05`: kết luận là câu nhân quả, không dùng nhãn "Kết luận:".

Bản trước:

```
So sánh: phần thưởng và lợi tức
[bảng] trò Atari, khi đánh giá | mức đổi điểm | điểm cuối trừ đầu
       Quảng cáo, nhiều lần ghé | bấm 1, khác 0 | tổng lần bấm
       Robot, từ ô 1 | đi −0,1, hút 1 | 1 − 3·0,1 = 0,7
[bước 1: cây "cùng nước 4" từ bàn p]
[bước 2] Kết luận: một ván cho một lợi tức; đánh giá nước 4 cần nhiều diễn biến.
```

Bản sau:

```
So sánh: phần thưởng và lợi tức
[bảng] trò Atari, khi đánh giá | mức đổi điểm | điểm cuối trừ đầu
       quảng cáo, nhiều lần ghé | bấm 1, khác 0 | tổng lần bấm
       robot, từ ô 1 | đi: −0,1, hút: 1 | 1 − 3·0,1 = 0,7
[bước 1: cây "cùng nước 4"]
[bước 2] Lợi tức của nước 4 đổi theo từng ván, nên một ván chưa đủ để đánh giá nước này.
```

Lý do:
- Nhãn "Kết luận:" và dấu ";" được thay bằng một câu nhân quả (mẫu `L01-2-05`). Câu hệ quả hiện sau cùng (NT-RL-27 e).
- Các hàng bảng viết cùng một kiểu, chữ thường (NT-RL-27 f). Trong ô robot, dấu ":" tách động từ khỏi số âm, theo quyết định của tác giả về `L01-3-03`.
- Ghi chú diễn giả dùng "phiên" và bỏ "$p$". Câu về TD-Gammon được bỏ để ghi chú dưới 150 âm tiết (TD-Gammon đã có ở `L01-2-11`).

Hình cần sửa: `cung-nuoc-4-deck.svg`.
- Nhãn "p" dưới bàn cờ đổi thành "thế cờ" (NT-RL-26).
- Sau khi sửa hình, alt đổi "Từ bàn p, nước X 4 …" thành "Từ một thế cờ, nước X 4 …". Hiện alt vẫn khớp với hình cũ.
- Thẻ `<img>` giữ nguyên.

Điểm cần tác giả quyết: không.

### Bài tập: lợi tức trên dãy bốn ô có ghế (L01-3-10)

Mẫu theo: `L01-2-13` (đề bài viết thành câu đầy đủ, các mục mở đầu bằng động từ).

Bản trước:

```
Bài tập: lợi tức trên dãy bốn ô có ghế (biến thể robot)
Robot đi sang ô bên không tốn gì; va vào ghế nhận −1: dãy (0,−1,0,1), T = 4.
a. Tính ngược các lợi tức; kiểm tra lợi tức đầu lượt bằng tổng.
b. Trong các bước 0,1,2,3, bước nào có lợi tức nhỏ hơn phần thưởng cuối, vì sao?
```

Bản sau:

```
Bài tập: lợi tức trên dãy bốn ô có ghế
Robot dọn dãy bốn ô bị trừ 1 khi va ghế, được cộng 1 khi hút rác ở ô 4.
Một phiên cho (R_1, R_2, R_3, R_4) = (0, −1, 0, 1) và T = 4.
a. Tính lùi G_4, G_3, …, G_0 bằng hệ thức truy hồi, rồi kiểm tra G_0 bằng định nghĩa.
b. Bước t nào trong 0, 1, 2, 3 có lợi tức nhỏ hơn phần thưởng cuối R_4? Vì sao?
```

Lý do:
- Bỏ "(biến thể robot)" khỏi tiêu đề.
- Dữ kiện viết thành hai câu có chủ ngữ và tên đại lượng, khớp Bài tập 01.3 của ghi chú (NT-RL-20, NT-RL-26). Dùng "bị trừ", "được cộng" thay cho "nhận −1" (quyết định của tác giả về `L01-3-03`).
- Mục (a) nêu rõ các đại lượng cần tính và hai công cụ, cùng dạng với `L01-3-07b`.
- Ba ý sau nằm ở ghi chú diễn giả: robot bắt đầu ở ô 1; va ghế không cản robot sang ô kế tiếp; các bước khác nhận $0$. Ghi chú có cả gợi ý và kết quả ($G_0=G_1=0$, $G_2=G_3=1$).

Hình cần sửa: không.

Điểm cần tác giả quyết: không.

---

## Kiểm soát bằng lint

Lint chạy sau từng trang, từ thư mục `2627-1/`. Cột "Trước" là bản trước lượt này (`deck-before-m3`); cột "Sau" là bản hiện tại.

| Công cụ | Trước | Sau |
|---|---|---|
| `deck_lint.py --course rl-plan` (mạch 3) | 3 `NOVERB`: `L01-3-04`, `L01-3-05`, `L01-3-08` | 1 `CELL6` ở `L01-3-03` (cả deck: 14 phát hiện, 13 còn lại đều ngoài mạch 3) |
| `khainiem_lint.py --strands 3 --url …` | 6: `KN-LAPDN` ở `L01-3-02`; `KN-TIEUDE` ở `L01-3-03` và `L01-3-06`; `KN-DINHNGHIA` ở `L01-3-04`; `KN-DONGBO` ở `L01-3-06`; `KN-HANHTRINH` cho cả mạch 3 | 0 (kể cả `KN-DONG` ở 1600 px) |
| `mach1_lint.py --all` (dòng `L01-3-*`) | 3 `M1-PHIVIDU`: `L01-3-03`, `L01-3-04`, `L01-3-06` | 0 |
| `formula_overflow.py` (390 px) | — | 0 |

Lý do giữ cảnh báo còn lại:
- `CELL6` ở `L01-3-03`: ô "robot bị trừ 0,1 mỗi lần di chuyển: $R_{t+1}=-0{,}1$" là nguyên văn của tác giả; công thức xuống dòng trong ô theo cách tác giả cho phép.

`area_check.py --course rl-plan` (mục tiêu 55%, trần 70%, trần của trang bảng 85%):

| Trang | Trước | Sau | Ghi chú |
|---|---:|---:|---|
| Phần thưởng của một bước (`L01-3-01`) | 44% | 51% | |
| Tính chất của phần thưởng (`L01-3-02`) | 22% | 39% | thêm khối định hình phần thưởng |
| Nhận dạng phần thưởng (`L01-3-03`) | 28% | 61% | `AREA55` nhẹ, giữ: bảng bốn hàng cùng câu quy tắc của robot để trang tự đủ (NT-RL-26); dưới trần 70% |
| Phiên và phần thưởng trễ (`L01-3-04`) | 59% | 54% | |
| Lợi tức (`L01-3-05`) | 63% | 62% | `AREA55` nhẹ, giữ: công thức trung tâm cùng chú giải (NT31) và hình thế số; sẽ giảm khi bỏ hộp xanh của `delayed-reward-deck-l3.svg` |
| Câu hỏi: lợi tức ở cuối phiên (`L01-3-06`) | 45% | 41% | |
| Hệ thức truy hồi của lợi tức (`L01-3-07`) | 57% | 62% | `AREA55` nhẹ, giữ: phát biểu có chú giải số hạng (NT31) cùng dòng chứng minh; hai công thức hiển thị (TB12) |
| Ví dụ: tính lùi lợi tức của robot (`L01-3-07b`) | — | 46% | trang mới |
| Cận trên của lợi tức (`L01-3-08`) | 60% | 64% | `AREA55` nhẹ, giữ: cận tổng quát, dòng thế số và hai hình; dưới trần |
| So sánh: phần thưởng và lợi tức (`L01-3-09`) | 68% | 69% | trang bảng, trần 85% |
| Bài tập: lợi tức trên dãy bốn ô có ghế (`L01-3-10`) | 32% | 37% | |
| Cả mạch | trung vị 51%, lớn nhất 68%, 0 tràn | trung vị 54%, lớn nhất 69%, 0 tràn, 0 vượt trần | |

Kiểm tra khác:
- Dấu `$…$` cân trong mạch 3; 13 thẻ `<section>` mở và 13 thẻ đóng.
- Deck có 72 `data-slide-id`; mọi mã cũ giữ nguyên.
- Ảnh chụp 1600×900 các trang đã sửa, cùng 390×844 cho `L01-3-05`, `L01-3-07b`, `L01-3-08`: không lỗi console, không yêu cầu hỏng, không `.katex-error`.

## Việc cho điều phối viên (ngoài phạm vi mạch 3)

- "đến phiên X" còn ở mạch 1–2 và trái nghĩa mới của "phiên":
  - alt và nhãn hình `the-co-p-tuan-tu-deck-base.svg` (`L01-1-06`);
  - bảng ký hiệu `L01-2-02` ("bàn cờ khi đến phiên X");
  - ghi chú diễn giả `L01-2-06`.
- Chữ "lượt" theo nghĩa cũ còn ở tiêu đề "Kết quả của một lượt" (`L01-2-01`) và alt của `noi-dung-deck.svg` ("đánh giá cả lượt").
- `storyboard.md` (các dòng M2/M3 dẫn `L01-3-01` … `L01-3-09`) cần thêm `L01-3-07b` và ghi `L01-3-06` là câu hỏi của mạch.
- Các tệp hình không còn dùng: `truc-loi-tuc-deck-l1.svg`, `truy-hoi-loi-tuc-deck-base.svg`, `-l1`, `-l2`, `-l3`.
- Ghi chú bài giảng §3.1 có thêm đoạn định hình phần thưởng, và tài liệu tham khảo có thêm §17.4. Các thay đổi thuật ngữ khác trong ghi chú là của lượt điều phối viên, chưa commit.

## Sửa theo kiểm chính xác (2027-01-03)

Nguồn: `kiem-chinh-xac-mach3-tu-dong-2027-01-03.md`; các mục "chờ hình" điều phối viên đã làm trước lượt này. Biên tập viên sửa (Opus 5.5, effort high, `no-ai-slop` Edit), chưa commit.

| Trang / tệp | Trước | Sau |
|---|---|---|
| "Bài tập: lợi tức trên dãy bốn ô có ghế" (`L01-3-10`), mặt trang | "Robot dọn dãy bốn ô bị trừ $1$ khi va ghế, được cộng $1$ khi hút rác ở ô 4." | Hai dòng: "Robot dọn dãy bốn ô không bị trừ khi di chuyển." / "Robot chỉ bị trừ $1$ khi va ghế và được cộng $1$ khi hút rác ở ô 4." (một câu gộp vượt `LINE20`, 28 > 20) |
| "Phần thưởng của một bước" (`L01-3-01`), ghi chú diễn giả | "đường duy nhất qua đó tác tử biết mình làm tốt hay không; tác tử chỉ nhận số" | "Mũi tên được tô mang tín hiệu đánh giá duy nhất mà tác tử nhận. Tín hiệu này là một số, nên …" |
| "Tính chất của phần thưởng" (`L01-3-02`), ghi chú diễn giả | "Giả thiết … đúng cho mọi phần thưởng và là điều kiện …; với mã hóa $(1,0,0)$ …, $R_{\max}=1$." | "Giả thiết … áp cho phần thưởng ở mọi bước và là điều kiện của cận trên của lợi tức về sau." ($R_{\max}=1$ đã có trên mặt trang.) Thêm mục thông tin của báo cáo: "Ở robot này hành vi tốt nhất không đổi; ở cờ vua, tác tử được thưởng khi ăn quân …". "Ví dụ, robot …" nối bằng dấu hai chấm để ghi chú giữ ≤ 150 (`NOTES150`). |
| "Nhận dạng phần thưởng" (`L01-3-03`), ghi chú diễn giả | "$-c$ khi di chuyển và $+1$ khi hút rác" | "$-c$ khi di chuyển, $0$ khi hút ở ô sạch và $+1$ khi hút rác" (theo Ví dụ 01.5 của ghi chú) |
| "Cận trên của lợi tức" (`L01-3-08`), mặt trang | "Lưu ý: khi số hành động không bị chặn, lợi tức có thể không hữu hạn." | "Lưu ý: khi phiên có thể kéo dài vô hạn, lợi tức có thể không hữu hạn." (khoảng trắng không ngắt trong "vô hạn", "không hữu hạn" để dòng cuối không còn một chữ lẻ) |
| `L01-3-08`, ghi chú diễn giả | — | Thêm: "Phiên luôn dừng nhưng độ dài không bị chặn thì mỗi $G_t$ vẫn hữu hạn, chỉ mất cận chung." |
| "So sánh: phần thưởng và lợi tức" (`L01-3-09`), nguồn ghi chú diễn giả | "Sutton và Barto (2018), §16.1, §16.7" | "§16.5, §16.7" (§16.5 cho Atari/DQN, §16.7 cho quảng cáo cá nhân hóa; TD-Gammon đã bỏ) |
| `robot-di-mai-deck.svg` `<title>` | "Lượt không kết thúc: …" | "Phiên không kết thúc: …" |
| `delayed-reward-deck-base.svg`, `-l1.svg` `<title>`/`<desc>` | "từ thế cờ p", "từ bàn p", "tới bàn q" | "từ một thế cờ", "tới thế cờ mới" (khớp alt) |
| `the-co-p-tuan-tu-deck-base/l1/l2/l3/l4.svg` `<title>`, `-l1` `<desc>` | "ở thế cờ p", "từ bàn p" | "ở một thế cờ", "từ bàn đầu" |
| `kinh-nghiem-p-deck.svg` `<desc>` (`L01-1-07`, mặt trang không gọi tên $p$) | "bàn p", "từ p", "về bàn p" | "một bàn cờ", "từ bàn này", "về bàn bên trái" |

`can-loi-tuc-deck.svg`, `cung-nuoc-4-deck.svg`, `delayed-reward-deck-l2/l2b/l3.svg` đã sạch sau lượt của điều phối viên. Các SVG đã sửa đều phân tích được bằng `xml.etree`; chỉ đổi `<title>`/`<desc>`, không đổi nhãn hiện.

Kiểm tra: `deck_lint.py` mạch 3 chỉ còn `CELL6` đã biết ở `L01-3-03`; `khainiem_lint.py --strands 3`: 0; `area_check.py` `L01-3-08` 65% (`AREA55` nhẹ, dưới trần, 0 tràn), `L01-3-10` dưới mục tiêu; ảnh 1600×900 `L01-3-08`, `L01-3-10`: không `.katex-error`, không lỗi console.

Ngoài phạm vi, chuyển điều phối viên:
- Nhãn hiện "đến phiên X" trong `cay-p-phay-x6-deck.svg` (`L01-6-03`) và `<desc>` của nó; trái VP-RL-12.
- Hình của mạch 2, 4, 6, 7 còn gọi bàn cờ là p, q, p′, p″ trong `<title>`/`<desc>`; mặt các trang đó vẫn dùng $p$, $q$ nên giữ. `mo-hinh-mot-buoc-deck.svg`, `ba-vai-tro-q-p-deck-*.svg`, `mo-hinh-sai-deck-*.svg` (`L01-4-10` … `L01-4-12`) dùng p, q trong khi mặt trang không gọi tên; cần xem khi rà mạch 4.

## Sửa theo hai vai rà (2027-01-03)

Nguồn: `nhan-xet-nguoi-doc-mach1-3-2027-01-03.md`, `nhan-xet-sinh-vien-mach1-3-2027-01-03.md`; nhóm A (tác giả: "hãy sửa ngay nhóm A") và quyết định nhóm B của tác giả ngày 2027-01-03, kèm sửa thêm của tác giả cho cột "Hệ thống" ở `L01-3-09`. Biên tập viên sửa (Opus 5.5, effort high, `no-ai-slop` Edit), chưa commit. Bản sao trước khi sửa: thư mục nháp của phiên, `deck01.before-fixAB.html`.

| Mục | Trang | Trước | Sau |
|---|---|---|---|
| A1 | "Vấn đề trung tâm" (`L01-1-07`), ghi chú | "Mạch 2: tác tử chọn hành động, môi trường trả phần thưởng và trạng thái; …" | "Mạch 2 tách tác tử khỏi môi trường: tác tử chọn hành động, môi trường trả lại quan sát mới và phần thưởng." Mỗi mạch một câu có chủ ngữ, bỏ chuỗi ";" |
| A1 | Bìa (`L01-1-01`), ghi chú | "trao đổi hành động, trạng thái, phần thưởng; …; mô hình là tùy chọn" | "Tác tử gửi hành động, môi trường trả lại quan sát và phần thưởng." + hai câu riêng cho mục tiêu và mô hình |
| A2 | Tiêu đề mạch 2, 3 (`L01-2-00`, `L01-3-00`), ghi chú | Nhãn "Thừa hưởng:", "Việc của mạch:", "Đầu ra:", "Ba/Bốn cụm của mạch:" | Lời giảng 80–95 âm tiết, cùng nội dung; không dùng "Mạch này" (`BANNED`) |
| A3 | `L01-2-01`, `L01-2-05`, `L01-2-13`, `L01-3-10`, `L01-1-05`, ghi chú | "Lớp tô làm nổi …"; "Cuốn sổ X ghi …"; "kiểm năng lực …"; "tệp bài tập không có bài nào cho mạch 3"; "ví dụ và phi ví dụ" | "Khối tác tử được tô nổi, vì …"; "Nếu X ghi xác suất thắng vào một cuốn sổ, …"; "Bài này yêu cầu phân biệt …"; bỏ câu về tệp bài tập; "một trường hợp để so sánh" |
| A4 | "Bài toán quyết định tuần tự: một ván Tic-tac-toe" (`L01-1-06`), ghi chú | "ba đặc điểm trên"; "xác suất thắng sau bốn nước là $\tfrac23,\tfrac13,\tfrac23,1$" | "các đặc điểm trên"; "xác suất X thắng sau nước 1, 4, 6, 9 lần lượt là …" (khớp ghi chú §1.2 và Nhận xét 01.1: bốn số ứng với bốn nước ứng viên, không phải bốn nước liên tiếp) |
| A5 | "Hệ thức truy hồi của lợi tức" (`L01-3-07`), chú giải | "(1) phần thưởng của bước kế tiếp" | "(1) phần thưởng ngay sau bước $t$" (cùng lời với `L01-3-05`) |
| A6 | "So sánh: Học tăng cường và học có giám sát" (`L01-2-10`) | "sau phụ thuộc cặp trước" | "sau phụ thuộc vào cặp trước" (khoảng trắng không ngắt ở "cặp trước", "các mẫu", "độc lập" để không còn chữ lẻ cuối ô) |
| A7 | "Quan sát đầy đủ và quan sát một phần" (`L01-2-06b`) | Vào trang chỉ thấy tiêu đề | Bàn cờ và câu "Khi $O_t=S_t$ …" hiện sẵn; robot và câu quan sát một phần ở lần bấm 1; câu tác giả giữ nguyên |
| nhẹ | Ghi chú `L01-1-03`, `L01-2-07` | Chuỗi ";" | Câu nói được, mỗi mạch / mỗi ô một câu; bỏ nhãn "Hệ quả:" |
| nhẹ | Ghi chú `L01-2-02`, `L01-2-04`, `L01-2-09`, `L01-2-10`, `L01-2-11`, `L01-3-01`, `L01-3-02`, `L01-3-04`, `L01-3-05`, `L01-3-06`, `L01-3-07`, `L01-3-07b`, `L01-3-08` | Mở bằng "Định nghĩa 01.x, phần …", "Nhận xét 01.6, …", "Liên hệ thực tế …", "Câu tự kiểm tra 3 …" | Mở bằng câu giảng; số hiệu còn ở dòng "Nguồn:" |
| nhẹ | Ghi chú `L01-3-02` | "tác tử được thưởng khi ăn quân có thể ăn quân cả khi phải thua ván" | "nếu tác tử được thưởng mỗi lần ăn quân, nó có thể ăn quân cả khi nước đó làm nó thua ván" |
| nhẹ | Ghi chú `L01-1-06`, `L01-2-05`, `L01-2-08`, `L01-2-10`, `L01-3-05`, `L01-3-06`, `L01-3-07`, `L01-3-08` | "X 4, O 1, X 6", "X 1, O 9", "Nước O 1" | "X đi ô 4, O đi ô 1, X đi ô 6", … |
| B4 | "Nhận dạng phần thưởng" (`L01-3-03`) | "điểm cả ván, ghi một lần" | "điểm cả ván" |
| B5 | "Cận trên của lợi tức" (`L01-3-08`) | Hình robot kẹt ở mép và "Lưu ý:" ở lần bấm 3 | Bỏ; hàng ví dụ còn hình Tic-tac-toe cạnh dòng thế số (cùng lần bấm 2). Ghi chú thêm: nhãn "L = 5" trên hình là cả ván từ bàn trống |
| B5 | Trang mới "Phiên không giới hạn độ dài" (`L01-3-08b`, `tinh-chat`, `compact`) | — | Hai câu bối cảnh (robot dọn dãy bốn ô kẹt ở mép trái, không bị giới hạn số lệnh; mỗi lần di chuyển bị trừ 0,1: $R_{t+1}=-0{,}1$), hình `robot-di-mai-deck.svg`, câu kết hiện sau: "Khi phiên có thể kéo dài vô hạn, lợi tức có thể không hữu hạn." Ghi chú mang các câu robot chuyển từ `L01-3-08`; nguồn §3.2, Nhận xét 01.18 (H1). Deck thành 73 trang (trần 72), theo chỉ thị tác giả |
| B6 + sửa tay | "So sánh: phần thưởng và lợi tức" (`L01-3-09`) | "trò Atari, khi đánh giá \| mức đổi điểm \| điểm cuối trừ đầu"; "quảng cáo, nhiều lần ghé \| bấm $1$, khác $0$ \| tổng lần bấm"; "robot, từ ô 1 \| đi: $-0{,}1$, hút: $1$" | "trò Atari \| thay đổi điểm sau mỗi bước \| điểm cuối trừ điểm đầu"; "quảng cáo \| bấm = $1$, không bấm = $0$ \| tổng số lần bấm"; "robot \| đi = $-0{,}1$, hút rác = $1$". Phần bỏ khỏi cột "Hệ thống" ở ghi chú: Atari tính khi đánh giá, quảng cáo qua nhiều lần ghé, robot xuất phát từ ô 1 |
| B7 | "Mục tiêu học tập" (`L01-1-03`) | "Mô hình động lực (dynamics)" | "Luật của môi trường (động lực)"; ghi chú: động lực ở mạch 2, mô hình (bản dự báo luật) ở mạch 4 |
| B8 | "Vấn đề trung tâm" (`L01-1-07`) | "Bài toán ra quyết định tuần tự cần mô tả thế nào?" | "Bài toán ra quyết định tuần tự được mô tả bằng những thành phần nào?" |

Rà "mô hình" trên mặt trang và nhãn hình mạch 2–3: chỉ có "mô hình ngôn ngữ" ở "Ba hệ thống Học tăng cường" (`L01-2-11`), là tên tác tử của InstructGPT, không chỉ luật của môi trường. Nhãn "Chính sách, hàm giá trị và mô hình" của `noi-dung-deck.svg` (`L01-1-05`) là tên mạch 4.

Không sửa: ghi chú `L01-2-06` (còn mở bằng "Định nghĩa 01.3.") vì trang đang có người vẽ hình; mặt trang `L01-2-07` (nhận xét `nghiêm trọng` của vai sinh viên) và các đề xuất mặt trang khác ngoài danh sách nhóm A/B.

Kiểm tra: `deck_lint.py` mạch 1–3 không thêm cảnh báo nào ngoài `CELL6` ở `L01-2-10` (câu do tác giả chốt); `khainiem_lint.py --strands 2,3` từ 32 xuống 13 cảnh báo, hai cảnh báo mới là cố ý (`KN-LAPTRUOC` ở `L01-3-07`, do chú giải $R_{t+1}$ được thống nhất theo A5; `KN-LAP` "kẹt ở mép" ở `L01-3-08b`, do bối cảnh phải nêu trên mặt trang); `mach1_lint.py`: 0; `area_check.py` tám trang: trung vị 46%, lớn nhất 65%, 0 tràn, 0 vượt trần, `L01-3-03` 61% (`AREA55` nhẹ). 73 `data-slide-id`, không trùng; `$` cân. Ảnh 1600×900 lúc vào trang và hiện hết của `L01-1-03`, `L01-1-07`, `L01-2-06b`, `L01-2-10`, `L01-3-03`, `L01-3-07`, `L01-3-08`, `L01-3-08b`, `L01-3-09`: không `.katex-error`, không lỗi console hay yêu cầu hỏng, không chữ lẻ cuối dòng, không chạm chân trang.
