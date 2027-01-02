# Sửa tự động mạch 4 Bài 01 theo NT-RL-24 … NT-RL-28 (2027-01-03)

Tóm tắt mạch sau khi sửa. Mạch 4 có ba cụm, khớp ba cụm khóa của trang tiêu đề mạch:

1. Chính sách ngẫu nhiên và tất định: "Quy tắc chọn nước" (`L01-4-01`, tình huống), "Chính sách" (`L01-4-02`, định nghĩa có bảng ký hiệu), "Nhận dạng chính sách" (`L01-4-03`, ranh giới), "Chính sách tất định" (`L01-4-04`, lớp con).
2. Giá trị của chính sách: "Thế cờ tốt đến đâu cho X" (`L01-4-05`, tình huống), "Hàm giá trị" (`L01-4-06`, định nghĩa có chú giải), "Ví dụ: giá trị của thế cờ dưới ba chính sách" (`L01-4-07`, ví dụ tính tay của mạch theo NT23, khép bằng tính chất "giá trị là xác suất thắng"). Trang `L01-4-08` "Hàm giá trị: ví dụ và phi ví dụ" bị bỏ; lý do ở mục của trang.
3. Mô hình và lập kế hoạch: "Kỳ vọng sau từng nước đầu" (`L01-4-09`, tình huống), "Mô hình" (`L01-4-10`, định nghĩa, có dòng "Nhắc lại:" về động lực), "Chính sách, giá trị và mô hình" (`L01-4-11`, so sánh ba thành phần), "Lập kế hoạch với mô hình sai" (`L01-4-12`), "Có mô hình và phi mô hình" (`L01-4-13`, ứng dụng), "Câu hỏi: bảng tỉ lệ thắng" (`L01-4-14`), "Bài tập: chơi luôn tham lam" (`L01-4-15`).

Deck còn 72 trang (trước 73), bằng trần. Mạch 4 còn 15 trang.

Quyết định chung của lượt này:

- **Tên thế cờ.** Mặt trang và hình không còn tên riêng $p$, $q$ (NT-RL-26; theo brief, $q$ đụng $Q$ của trang "Phân loại môi trường" và $q_\pi$ của các bài sau, còn $p$ đụng $p(s'\mid s,a)$). Trang nào cần thế cờ thì vẽ lại bàn cờ. Khi công thức cần ký hiệu, trang gọi thế cờ trên hình là $s$, biến trạng thái chung của định nghĩa (`L01-4-07`, `L01-4-09`). Trang có hai thế cờ (`L01-4-04`) phân biệt hai bàn bằng hình nhỏ cạnh bảng và bằng tính chất "có nước thắng ngay". Ghi chú diễn giả nói "thế cờ trên hình"; dòng "Nguồn:" ghi tên trong ghi chú bài giảng ("thế cờ $q$") để giảng viên tra được.
- **Mỗi chính sách một lời chú giải** (NT-RL-28 p, NT-RL-26): $\pi_u$ chọn đều, $\pi_w$ ưu tiên thắng, $\pi_d$ thắng rồi chặn. Trang nào dùng lại một chính sách thì ghi kèm lời này.
- **Động lực và mô hình tách rõ** (quyết định của tác giả: "mô hình" chỉ có từ mạch 4; câu của tác giả ở `L01-2-06`: "Luật chuyển trạng thái và sinh phần thưởng được gọi là động lực (dynamics)."). `L01-4-10` mở bằng dòng "Nhắc lại:" về động lực, định nghĩa mô hình là dự báo của tác tử về động lực, và khép bằng "Mô hình nằm trong tác tử nên có thể khác động lực thật." Cột "mô hình đúng (σ)" của hình `L01-4-12` đổi thành "động lực thật", vì luật thật của O không phải một mô hình. Trước `L01-4-10`, mặt trang chỉ nói "luật" (NT-RL-28 k).
- **Từ đúng lúc** (NT-RL-28 k, lint `KN-TRUOC`): `L01-4-01` không dùng chữ "chính sách"; `L01-4-05` không dùng chữ "giá trị" (ô giá trị của hình đổi thành "thế cờ tốt đến đâu?"); `L01-4-09` không dùng chữ "mô hình".
- **Ghi chú diễn giả là lời giảng** (NT-RL-28 q, lint `KN-GHICHU`): không câu nào mở bằng số hiệu khối; bỏ "Thừa hưởng:", "Việc của mạch:", "Đầu ra:", "kiểm năng lực", "tệp bài tập" và số mạch; số hiệu về dòng "Nguồn:".
- **Số âm, ô bảng** (NT-RL-28 f, j): mạch 4 không có số âm; ô bảng đọc thành câu cùng tên hàng và tên cột (cột "chọn ô 6", ô "chọn ô 6 với xác suất 1").

---

## Giai đoạn A: `L01-4-00` … `L01-4-04`

### Chính sách, hàm giá trị và mô hình (L01-4-00, #/4/1), trang tiêu đề mạch

Mẫu theo: `L01-2-00` (cụm khóa chỉ gọi tên, mỗi cụm khóa ứng với một cụm trang).

Vấn đề:
- Năm cụm khóa dài, mang lời giải thích ("như phân phối trên hành động hợp lệ", "trường hợp con của …", "hậu quả của mô hình sai"): trái mẫu `L01-2-00` và NT-RL-27 (i).
- Ghi chú có "Thừa hưởng:", "Việc của mạch:", "Đầu ra:" (NT-RL-28 q).

Quyết định: sửa.

Bản sau:

```
4. Chính sách, hàm giá trị và mô hình
• chính sách ngẫu nhiên và tất định      → 4-01 … 4-04
• giá trị của chính sách                 → 4-05 … 4-07
• mô hình và lập kế hoạch                → 4-09 … 4-13
```

Tên mạch giữ nguyên, vì trùng trang "Nội dung" và bảng của `exercises.md`. Cụm "giá trị của chính sách" theo đúng mục tiêu tác giả viết ("Chính sách và giá trị của chính sách"). Ghi chú diễn giả viết lại thành lời giảng ba bước, nối từ lợi tức của mạch 3.

### Quy tắc chọn nước ở mọi thế cờ (L01-4-01, #/4/2)

Mẫu theo: `L01-2-01` (tình huống của ví dụ đang chạy; câu nhận xét nói quan hệ, không kể lại hình); `L01-3-09` (ô bảng đọc thành câu).

Vấn đề:
- Chiếm 74% diện tích, vượt trần 70% (`AREA70`, NT-RL-25). Nguyên nhân là ba công thức chia trường hợp với ba ký hiệu mới $\mathrm U$, $W(s)$, $B(s)$ ngay ở trang tình huống (NT-RL-28 o; NT-RL-27 d: chú giải của các ký hiệu nằm trong tiêu đề cột bảng).
- Câu mở dùng chữ "Chính sách" trước trang định nghĩa (`KN-TRUOC`, NT-RL-28 k).
- Câu và hình dùng tên riêng $q$ (NT-RL-26).
- Ô bảng mang công thức; cột "ô 6, 9" không đọc thành câu (NT-RL-28 j).
- Ghi chú mở bằng "Ví dụ 01.6."; một câu ghi chú nối hai dấu ";" (`KN-GHICHU`).

Quyết định: sửa.

Bản sau:

```
Quy tắc chọn nước
Ở thế cờ bên cạnh, X chọn giữa ô 6 để thắng ngay và ô 9 để chặn O.
[hình bàn cờ, nhãn dưới bàn "thế cờ"]   [bảng] Quy tắc | Cách chọn | chọn ô 6 | chọn ô 9
                                          π_u | chọn đều các ô trống            | ½ | ½
                                          π_w | ưu tiên nước thắng ngay         | 1 | 0
                                          π_d | thắng ngay, nếu không thì chặn  | 1 | 0
[bước 1] Nhận xét.
• Một quy tắc phải cho X nước đi ở mọi thế cờ, không chỉ ở thế cờ này.
• Quy tắc có thể chọn ngẫu nhiên, như π_u.
```

Lý do:
- Ba quy tắc viết bằng lời, đủ để đọc ba hàng xác suất. Định nghĩa đầy đủ, kể cả phá hòa bằng ô số nhỏ nhất, vào ghi chú diễn giả (NT-RL-28 m).
- Hai nhận xét nêu hai nhu cầu dẫn tới định nghĩa: quy tắc xác định ở mọi trạng thái, và quy tắc là một phân phối (NT-RL-27 b).
- Tiêu đề bỏ "ở mọi thế cờ", vì ý đó là nhận xét thứ nhất.

Hình cần sửa: `ban-co-q-deck.svg`, nhãn "thế cờ q" thành "thế cờ".

### Chính sách (L01-4-02, #/4/3)

Mẫu theo: `L01-2-02` (định nghĩa hình thức dạng "X là …"; bảng ký hiệu đối chiếu ví dụ đang chạy).

Vấn đề:
- Định nghĩa là mẩu "Chính sách (policy) π: gán …", không phải câu "X là …" (NT-RL-27 c).
- Ba gạch đầu dòng in đậm nói lại điều công thức đã viết (NT-RL-28 e; NT-RL-24 c).
- Không có bảng đối chiếu các ký hiệu $s$, $\mathcal A(s)$, $\pi(a\mid s)$ với Tic-tac-toe (NT-RL-27 d). Câu "tác tử theo π" chỉ có ở ghi chú.
- Ghi chú mở bằng "Định nghĩa 01.11." (`KN-GHICHU`).

Quyết định: sửa.

Bản sau:

```
Chính sách
Định nghĩa. Chính sách (policy) π là quy tắc gán cho mỗi trạng thái s một phân phối trên A(s):
$$π(a|s) ≥ 0 ∀a ∈ A(s),   Σ_{a∈A(s)} π(a|s) = 1.$$
[bước 1, bảng] Ký hiệu | Nghĩa | Ở Tic-tac-toe
   s      | trạng thái chưa kết thúc   | thế cờ đến lượt X đi
   A(s)   | tập hành động hợp lệ ở s   | các ô trống của s
   π(a|s) | xác suất chọn a ở s        | xác suất X đánh ô a
[bước 2] Ở mỗi bước, khi S_t = s, tác tử theo π chọn A_t = a với xác suất π(a|s).
```

Lý do: "chưa kết thúc" và "tập hành động hợp lệ" chuyển từ câu định nghĩa vào bảng ký hiệu, để câu định nghĩa không quá 20 chữ (`LINE20`). Câu về vai trò trong vòng tương tác đứng riêng một dòng (NT-RL-27 c). Ba điều kiện của định nghĩa và tên "chính sách ngẫu nhiên (stochastic policy)" vào ghi chú diễn giả.

### Chính sách: ví dụ và phi ví dụ (L01-4-03, #/4/4)

Mẫu theo: `L01-3-03` "Nhận dạng phần thưởng" (bảng Tín hiệu | Phần thưởng? | Lý do, các hàng hiện lần lượt); `L01-2-03` (tiêu đề nói điều trang chỉ ra).

Vấn đề:
- Tiêu đề gọi tên loại trang "ví dụ và phi ví dụ" (`KN-TIEUDE`, NT-RL-27 a; tác giả đã bỏ "Phi ví dụ").
- Trang dùng tên $q$ mà không vẽ thế cờ (`KN-XA`, NT-RL-26).
- Hàng đầu viết kiểu mã "$\pi_u$: ½, ½; $\pi_w$: 1, 0", ô lý do để "—" (NT-RL-28 j).

Quyết định: sửa.

Bản sau:

```
Nhận dạng chính sách
[hình bàn cờ, "thế cờ"]  [bảng] Quy tắc ở thế cờ này | Chính sách? | Lý do
                           chọn ô 6 với xác suất 1          | có    | không âm, tổng bằng 1
                           [bước 1] luôn đánh ô 5            | không | ô 5 đã có quân
                           [bước 2] mỗi ô trống xác suất 0,6 | không | tổng bằng 1,2
                           [bước 3] đánh ô O định đánh       | không | không xác định từ thế cờ
```

Lý do: mỗi hàng "không" vi phạm đúng một điều của định nghĩa (hành động hợp lệ, tổng bằng 1, chỉ dựa vào trạng thái). Hàng "có" cho thấy dồn hết xác suất vào một nước vẫn là chính sách. Ví dụ robot "thấy sạch thì sang phải" vào ghi chú diễn giả.

### Chính sách ngẫu nhiên và chính sách tất định (L01-4-04, #/4/5)

Mẫu theo: `L01-3-02` (chỉ nói điều trang thêm); `L01-2-07` (hình hiện theo lớp).

Vấn đề:
- Cụm "mỗi trạng thái chưa kết thúc" lặp trang trước (`KN-LAPTRUOC`, NT-RL-28 e). Định nghĩa là mẩu "…: mỗi trạng thái … một hành động".
- Hình ghi "ở q", "ở p", "ở p: bốn ô"; câu cuối "$\pi_w$ tất định ở $q$ nhưng ngẫu nhiên ở $p$" dùng hai thế cờ mà trang không vẽ (NT-RL-26).
- Chiếm 63% diện tích (`AREA55`, nhẹ).
- Ghi chú mở bằng "Định nghĩa 01.12." (`KN-GHICHU`).

Quyết định: sửa.

Bản sau:

```
Chính sách tất định
Định nghĩa. Chính sách tất định (deterministic policy) là chính sách chọn chắc chắn π(s) ∈ A(s) ở mỗi trạng thái s:
$$π(a|s) = 1 nếu a = π(s), 0 nếu a ≠ π(s).$$
[hình, lớp 1: bàn nhỏ có nước thắng ở ô 6, bảng π_w, π_d: 1, 0; nhãn "ô 6 thắng ngay"]
[bước 1: bàn nhỏ không có nước thắng, bảng π_w: 1/4 ×4, π_d: 0, 0, 0, 1]
[bước 2: hai tập lồng nhau; cạnh π_w ghi "chọn đều khi không thắng", dưới π_d ghi "mỗi thế cờ một nước"]
[bước 3] Chính sách là tất định khi và chỉ khi ở mọi trạng thái, nó có một xác suất bằng 1.
```

Sửa sau lint: bản đầu của dòng bước 3 ("π_w (ưu tiên thắng) chọn đều khi không có nước thắng ngay, nên không tất định.") lặp hai nhãn hình "không có nước thắng", "chọn đều khi không thắng" (`KN-LAP`, NT-RL-24 c). Dòng mới nói tiêu chuẩn chung mà hình minh họa; lý do $\pi_w$ không tất định chuyển vào ghi chú. Hình thu từ 760 xuống 700 px.

Hình cần sửa: `chinh-sach-hai-the-co-deck-{l2,l1,base}.svg` (thay ô "ở q", "ở p" bằng bàn cờ nhỏ; đổi hai nhãn của hình tập lồng nhau).

---

## Giai đoạn B: `L01-4-05` … `L01-4-08`

### Thế cờ q tốt đến đâu cho X (L01-4-05, #/4/6)

Mẫu theo: `L01-2-01` (tình huống; nhận xét nói quan hệ, không kể lại hình).

Vấn đề:
- Hình có ô "giá trị $v_\pi(s)$" trước trang định nghĩa giá trị (`KN-TRUOC`, NT-RL-28 k).
- Tiêu đề, câu và hình dùng tên $q$ (NT-RL-26).
- Câu duy nhất "Cùng thế cờ $q$, các chính sách cho xác suất thắng khác nhau." kể lại nhãn hình (NT-RL-24 c). Nhãn $\pi_u$, $\pi_w$ không có lời chú giải trên trang (NT-RL-26, NT-RL-28 p).

Quyết định: sửa.

Bản sau:

```
Thế cờ tốt đến đâu cho X
[hình: khối tác tử có ô chính sách π(a|s) và ô tô vàng "thế cờ / tốt đến đâu?"; bàn "thế cờ" → 1 (thắng), 0 (hòa); nhãn π_u: ½, π_w: 1 / π_u: ½, π_w: 0]
[bước 1] Nhận xét.
• Một ván cho lợi tức 1 hoặc 0, nên một ván chưa đủ để đánh giá thế cờ.
• Chính sách của X quyết định xác suất mỗi nhánh: π_u chọn đều, π_w ưu tiên thắng.
```

Sửa sau lint: câu thứ hai đổi trật tự để chủ ngữ là chính sách và dòng cuối không còn một chữ ở 1600 (`KN-DONG`).

Hình cần sửa: `vong-tuong-tac-don-deck-l6.svg` (ô giá trị, nhãn "thế cờ q").

### Hàm giá trị (L01-4-06, #/4/7)

Mẫu theo: `L01-3-05` (định nghĩa bằng công thức có chú giải, rồi "Trực quan."); `mau-sua-tay-2027-01-02.md` mục `L01-4-06`, nơi đã ghi hai lỗi của trang: "luật cố định" treo cuối câu, và "Trực quan." là danh ngữ.

Vấn đề:
- "luật cố định" treo cuối mẩu định nghĩa; dòng "Trực quan." là danh ngữ không có động từ (NT18, VP23).
- Tiêu đề là "Hàm giá trị" mà mặt trang không định nghĩa hàm giá trị (NT-RL-27 c).
- Chú giải "(3) trạng thái hiện tại" không nói bước nào.
- Ghi chú mở bằng "Định nghĩa 01.13" (`KN-GHICHU`).

Quyết định: sửa.

Bản sau:

```
Hàm giá trị
Định nghĩa. Khi luật của môi trường cố định, giá trị (value) của trạng thái s dưới π là
$$v_π(s) = E_π[G_t | S_t = s]$$  (ngoặc dưới (1), (2), (3))
(1) kỳ vọng khi tác tử theo π · (2) lợi tức từ bước t · (3) trạng thái ở bước t
Hàm giá trị (value function) là ánh xạ s ↦ v_π(s).
[bước 1] Trực quan. Khi X theo π chơi nhiều ván từ s, lợi tức trung bình của các ván gần v_π(s).
```

Chú giải (2) dùng cùng kiểu lời với chú giải $G_{t+1}$ ở `L01-3-07` ("lợi tức từ bước $t+1$"), theo NT-RL-28 (p).

### Ví dụ: giá trị của q dưới ba chính sách (L01-4-07, #/4/8)

Mẫu theo: `L01-3-07b` (ví dụ tính tay: hình nhỏ mở cùng hàng bảng; công thức rồi số); `L01-2-05`.

Vấn đề:
- Tiêu đề, câu, hình và ô kết quả $v_{\pi_u}(q)$ dùng tên $q$ (NT-RL-26).
- Bảng chỉ có số, không có công thức đang tính (NT23: công thức rồi số). Hàng chỉ ghi $\pi_u$, không ghi đại lượng $v_{\pi_u}(s)$.
- Câu cuối "Cây … nhỏ nên liệt kê hết được; cây lớn phải ước lượng." là ý phụ và có dấu ";" (NT-RL-28 o).

Quyết định: sửa.

Bản sau:

```
Ví dụ: giá trị của thế cờ dưới ba chính sách
[hình cây: bàn "thế cờ s"; X 6 → thắng, R = 1, G = 1; X 9, O 6 → hòa, R = 0, G = 0; lớp 1–3 tô hàng π_u, π_w, π_d và ô v(s)]
Từ thế cờ s, O không còn lựa chọn, nên mọi ngẫu nhiên đến từ chính sách của X.
$$v_π(s) = π(6|s)·1 + π(9|s)·0$$
[bước 1] π_u (chọn đều)       | v_πu(s) = ½·1 + ½·0 = ½
[bước 2] π_w (ưu tiên thắng)  | v_πw(s) = 1·1 + 0·0 = 1
[bước 3] π_d (thắng rồi chặn) | v_πd(s) = 1·1 + 0·0 = 1
[bước 4] Lợi tức của ván chỉ là 1 hoặc 0, nên v_π(s) là xác suất X thắng từ s.
```

Lý do: câu cuối mang tính chất "giá trị là xác suất thắng" của trang bị bỏ `L01-4-08`. Câu hỏi `L01-4-14` cần đúng tính chất này.

Hình cần sửa: `cay-mot-muc-q-deck-{base,l1,l2,l3}.svg` ("thế cờ q" thành "thế cờ s", "(q)" thành "(s)").

### Hàm giá trị: ví dụ và phi ví dụ (L01-4-08, #/4/9)

Vấn đề:
- Tiêu đề và cột bảng "Phi ví dụ" (`KN-TIEUDE`, NT-RL-27 a, NT-RL-24 d).
- Tên $q$ không có hình (`KN-XA`).
- Phi ví dụ thứ nhất ("giá trị của $q$ là ½", lý do "giá trị đổi theo chính sách") nói lại điều `L01-4-07` vừa cho thấy bằng ba con số (NT-RL-28 e, NT-RL-27 k).
- Hình robot là ví dụ thứ hai của cụm giá trị, trong khi NT23 cho mỗi mạch đúng một ví dụ tính tay.
- Ô "thiếu thưởng sau" và "$R_1=0$ của nước 4" là mẩu mã (NT-RL-28 j).

Quyết định: bỏ.

Nội dung đi đâu:
- "giá trị là xác suất thắng": câu cuối của `L01-4-07`.
- "giá trị đổi theo chính sách" và giá trị robot $0{,}7$; $0{,}8$; $0{,}9$; $1$: ghi chú diễn giả của `L01-4-07`.
- "phần thưởng $R_1=0$ không phải giá trị": ghi chú diễn giả của `L01-4-06`.
- Bước "ranh giới" của cụm giá trị (NT-RL-27 i) gộp vào trang so sánh ba thành phần `L01-4-11` (giá trị trả về lợi tức kỳ vọng, không dự báo) và câu hỏi `L01-4-14`.

Tệp `gia-tri-robot-deck.svg` không còn dùng trong deck.

---

## Giai đoạn C: `L01-4-09` … `L01-4-12`

### Tính trước bốn kỳ vọng cần biết gì về O (L01-4-09, #/4/10 → #/4/9)

Mẫu theo: `L01-2-01` (tình huống); `L01-3-07b` (hình mở lớp).

Vấn đề:
- Tiêu đề là câu hỏi (NT-RL-27 a; lint không bắt vì không có dấu "?").
- Tên $p$ và $\pi_w$ không có hình hay chú giải (NT-RL-26). Hình bên trái là bàn cờ sau khi X đi ô 9, không phải thế cờ xuất phát.
- Bốn ý trên một trang: bốn kỳ vọng, vì sao ô 9 tốt nhất (hình X 9 và "Kết luận:"), $v_{\pi_w}(p)$, và nhu cầu biết luật cùng cách O chọn (NT-RL-28 o). Công thức $v_{\pi_w}(p)$ lặp nhãn cuối hình (NT-RL-24 c).
- Chiếm 58% diện tích (`AREA55`).
- Ghi chú mở bằng "Ví dụ 01.9."; một câu nối ba dấu ";" (`KN-GHICHU`).

Quyết định: sửa.

Bản sau:

```
Kỳ vọng sau từng nước đầu
X đi một nước đầu từ thế cờ s, rồi O chọn đều các ô trống.
Sau nước của O, X theo π_w (ưu tiên thắng).
[bàn cờ mới "thế cờ", ô trống 1, 4, 6, 9]  [hình bốn hàng như cũ, lớp 0–3; nhãn cuối v_πw(s) = 2/3, v_πd(s) = 1]
[bước 4] Tính trước các kỳ vọng này cần biết luật chơi và cách O chọn nước.
```

Lý do: trang giữ một ý, là nhu cầu dẫn tới mô hình. Lời giải thích "X có hai đường thắng, O chỉ chặn được một" vào ghi chú diễn giả; lớp 3 của hình vẫn ghi nước thắng của X ở hàng X 9.

Hình cần sửa: `ky-vong-bon-nuoc-p-deck-l2.svg` ("(p)" thành "(s)"); hình mới `ban-co-p-deck.svg`. Tệp `x9-hai-duong-deck.svg` không còn dùng trong deck.

### Mô hình (L01-4-10, #/4/11 → #/4/10)

Mẫu theo: `L01-2-06` (câu định nghĩa dễ nắm; vai trò tách câu riêng); `L01-2-04`.

Vấn đề:
- Định nghĩa là mẩu "Mô hình (model): từ … dự báo …" (NT-RL-27 c). Ở 1600 px, dòng cuối chỉ còn chữ "chúng." (`KN-DONG`).
- Trang không nối mô hình với động lực của mạch 2, nên sinh viên không thấy mô hình là bản dự báo của tác tử về luật thật (quyết định của tác giả, brief).
- Nhãn hình "S₀ = p", "S₁ = q" (NT-RL-26).
- Ghi chú mở bằng "Định nghĩa 01.15." (`KN-GHICHU`).

Quyết định: sửa.

Bản sau:

```
Mô hình
Nhắc lại: động lực là luật môi trường dùng để sinh S_{t+1} và R_{t+1} từ S_t và A_t.
Định nghĩa. Mô hình (model) là dự báo của tác tử về động lực: với (S_t, A_t), mô hình cho (S_{t+1}, R_{t+1}).
[hình một bước: bàn S₀, A₀: X 4 → ô mô hình trong tác tử → ba nhánh 1/3; nhánh O 1 có R₁ = 0 tới bàn S₁; ngoài khung: X 6 thắng, G₀ = 1]
[bước 1] Dự báo có thể là một kết quả hay một phân phối, như ba nhánh trên hình.
[bước 2] Mô hình nằm trong tác tử nên có thể khác động lực thật.
```

Hình cần sửa: `mo-hinh-mot-buoc-deck.svg` (bỏ "= p", "= q").

### Mô hình: ví dụ và phi ví dụ (L01-4-11, #/4/12 → #/4/11)

Mẫu theo: `L01-2-08`, `L01-2-10` (so sánh, nói thẳng chỗ khác nhau).

Vấn đề:
- Tiêu đề gọi tên loại trang; có dòng "Phi ví dụ: …" (`KN-TIEUDE`, NT-RL-24 d).
- Nhãn hình "q", "p, X 4", "thế cờ q" (NT-RL-26).
- Hai câu "Chỉ mô hình dự báo phản hồi của môi trường." và "Phi ví dụ: chính sách và giá trị không dự báo." nói một ý hai lần.

Quyết định: sửa.

Bản sau:

```
Chính sách, giá trị và mô hình
[hình ba hàng trong khối tác tử: chính sách → xác suất chọn; giá trị → lợi tức kỳ vọng; mô hình (vào "X đi ô 4") → xác suất phản hồi, ba bàn, R₁ = 0, "hết ván"]
[bước 1: hai hàng trên mờ đi] Chỉ mô hình dự báo phản hồi của môi trường, gồm trạng thái và phần thưởng kế tiếp.
[bước 2: thẻ "học bằng đếm nước O"]
```

Lý do: trang thành bước so sánh ba thành phần của mạch (NT-RL-27 i), đồng thời là bước ranh giới của cụm giá trị sau khi bỏ `L01-4-08`.

Hình cần sửa: `ba-vai-tro-q-p-deck-base.svg`.

### Lập kế hoạch với mô hình sai (L01-4-12, #/4/13 → #/4/12)

Mẫu theo: `L01-3-08` (phát biểu trên, ví dụ dưới); `L01-2-06` (mô tả bằng lời thì không gắn nhãn "Định nghĩa.").

Vấn đề:
- Nhãn "Định nghĩa." đứng trước câu không có ký hiệu (`KN-DINHNGHIA`, NT-RL-27 c).
- Dòng "Kết luận:" lặp nhãn hình "mô hình sai" (`KN-LAP`).
- Hình gọi luật thật của O là "mô hình đúng (σ)", trái với sự phân biệt động lực và mô hình; $\sigma$ không có trên mặt trang nào.
- Hình dùng tên $p$ mà trang không vẽ thế cờ (NT-RL-26).
- Nhãn thẻ viết kiểu mã "cùng 1: lấy ô nhỏ" (NT-RL-24 e).
- Ghi chú mở bằng "Ví dụ 01.10." (`KN-GHICHU`).

Quyết định: sửa.

Bản sau:

```
Lập kế hoạch với mô hình sai
Lập kế hoạch (planning) là dùng mô hình xét trước diễn biến rồi mới chọn hành động.
[bàn cờ "thế cờ"]  [hình: cột "nước đầu của X"; "mô hình sai / O đánh ô nhỏ nhất": bốn kỳ vọng 1; "động lực thật / O chọn đều": thanh 2/3, 1/3, 2/3, 1]
[bước 1: hàng X 1 viền vàng, nhánh "O 9 thắng", "mô hình bỏ sót"]
[bước 2: thẻ "bằng nhau: chọn ô nhỏ nhất", "chọn kỳ vọng lớn nhất", "ô 9 tốt nhất"]
[bước 3] Kết luận: dự báo sai về O làm X chọn ô 1, thắng với xác suất 2/3 thay vì 1.
```

Hình cần sửa: `mo-hinh-sai-deck-base.svg`, `mo-hinh-sai-deck-l2.svg`; thêm `ban-co-p-deck.svg`.

---

## Giai đoạn D: `L01-4-13` … `L01-4-15`

### So sánh: chính sách, giá trị, mô hình trong AlphaGo và DQN (L01-4-13, #/4/14 → #/4/13)

Mẫu theo: `L01-2-11`, `L01-3-09` (bảng hệ thống thật, ô đọc thành câu).

Vấn đề:
- Tiêu đề dài hai dòng và trùng ý trang `L01-4-11` sau khi trang ấy thành trang so sánh ba thành phần.
- Bảng không có cột mô hình, trong khi trang nói về có mô hình và phi mô hình.
- Ô "mạng đề xuất", "lệnh giá trị cao nhất" không đọc thành câu (NT-RL-28 j); "lệnh" chưa gắn với trò Atari.
- Hai gạch đầu dòng là mẩu "Có mô hình (model-based), như AlphaGo: …" (NT18).

Quyết định: sửa.

Bản sau:

```
Có mô hình và phi mô hình
[bảng] Hệ thống | Chính sách | Giá trị | Mô hình
   AlphaGo                          | mạng chính sách               | mạng giá trị                  | luật cờ vây
   DQN (Deep Q-Network), trò Atari  | lệnh có giá trị cao nhất | lợi tức kỳ vọng từng lệnh | không có
[bước 1] • Phương pháp có mô hình (model-based), như AlphaGo, lập kế hoạch bằng mô hình.
[bước 2] • Phương pháp phi mô hình (model-free) học chính sách hay giá trị trực tiếp từ tương tác, như DQN.
Silver và cộng sự (2016); Mnih và cộng sự (2015).
```

### Câu hỏi: bảng tỉ lệ thắng là gì (L01-4-14, #/4/15 → #/4/14)

Mẫu theo: `L01-2-12` (hộp không lặp nhãn; lời giải một câu và hai gạch đầu dòng).

Vấn đề:
- Hộp lặp nhãn "Câu hỏi:" dưới tiêu đề "Câu hỏi: …" (`KN-HOPCAUHOI`, NT-RL-27 a).
- Tiêu đề là câu hỏi ("… là gì").
- "$\pi_w$" không có chú giải (NT-RL-26). Lời giải nối ba ý bằng ":" và ";".
- Ghi chú viện dẫn trang khác và bài tập ("đã có ở trang …").

Quyết định: sửa.

Bản sau:

```
Câu hỏi: bảng tỉ lệ thắng
[hộp] X chơi theo một chính sách cố định và ghi tỉ lệ thắng từ mỗi thế cờ vào một bảng. Bảng đó là gì?
a. Mô hình.   b. Ước lượng của hàm giá trị.   c. Chính sách.
[bước 1] Lời giải: phương án b, vì tỉ lệ thắng ước lượng kỳ vọng của lợi tức.
• Bảng không dự báo bước kế tiếp, nên không là mô hình.
• Bảng không chọn nước đi, nên không là chính sách.
```

Trang không vẽ hình: đối tượng được hỏi là một bảng số và đã nêu đủ trong hộp. NT-RL-27 (g) chỉ đòi vẽ lại đối tượng vốn có hình.

### Bài tập: chơi luôn tham lam (L01-4-15, #/4/16 → #/4/15)

Mẫu theo: `L01-3-10` (bài tập nêu đủ luật ngay trên trang).

Vấn đề:
- Tên $p$ không có hình (`KN-XA`).
- Câu (a) là mẩu cụt "Ô 9 bị đánh giá thấp: X tham lam có thể bỏ qua mãi không?".
- Ghi chú có "kiểm năng lực", "tệp bài tập" (`KN-GHICHU`).

Quyết định: sửa.

Bản sau:

```
Bài tập: chơi luôn tham lam
Từ thế cờ bên cạnh, X ước lượng tỉ lệ thắng sau từng nước đầu.        [bàn cờ "thế cờ"]
X sửa ước lượng sau mỗi ván; O chơi theo một quy tắc cố định.
X tham lam luôn đánh nước có ước lượng cao nhất; X thăm dò thỉnh thoảng thử nước khác.
a. Ô 9 bị ước lượng thấp từ đầu: X tham lam có thể bỏ qua ô 9 mãi không?
b. Thăm dò giúp X điều gì, và làm X mất gì?
```

Liên kết: dòng 53 của `exercises.md` trỏ `#/4/16`. Sau khi bỏ `L01-4-08`, trang bài tập nằm ở `#/4/15`. Lượt này không được sửa tệp bài tập; xem "Việc cho điều phối viên".

Sửa sau lint ở giai đoạn D: hai ô bảng của `L01-4-13` quá 6 chữ (`CELL6`) nên rút thành "lệnh có giá trị cao nhất", "lợi tức kỳ vọng từng lệnh"; gạch đầu dòng thứ nhất đổi trật tự để bỏ dòng cuối một chữ (`KN-DONG`); ở `L01-4-14` câu "Bảng không dự báo trạng thái và phần thưởng kế tiếp" lặp cụm của `L01-4-11` (`KN-LAPTRUOC`) nên rút thành "Bảng không dự báo bước kế tiếp". Ở `L01-4-12`, câu định nghĩa lập kế hoạch bỏ "để", "các" để dòng cuối không còn một chữ. Ghi chú `L01-4-07` viết giá trị robot bằng công thức $1-0{,}1(4-k)$ thay cho chuỗi ba dấu ";" (`KN-GHICHU`).

---

## Kiểm soát bằng lint

`khainiem_lint.py --strands 4` (mạch 4):

| Mã | Trước | Sau |
|---|---:|---:|
| KN-GHICHU | 13 | 0 |
| KN-TIEUDE | 3 | 0 |
| KN-XA | 3 | 0 |
| KN-TRUOC | 2 | 0 |
| KN-LAPTRUOC | 1 | 0 |
| KN-DINHNGHIA | 1 | 0 |
| KN-LAP | 1 | 0 |
| KN-HOPCAUHOI | 1 | 0 |
| KN-DONG | 1 | 0 |
| Tổng | 26 | 0 |

Cảnh báo phát sinh giữa chừng rồi đã sửa: `KN-LAP` ×2 (`L01-4-04`), `KN-GHICHU` ×1 (`L01-4-07`), `KN-DONG` ×3 (`L01-4-05`, `L01-4-12`, `L01-4-13`), `KN-LAPTRUOC` ×1 (`L01-4-14`).

`deck_lint.py --course rl-plan`: mạch 4 có 0 dòng trước và 0 dòng sau (không SEMI2, NOVERB, vượt trần). Giữa chừng có `LINE20` ở `L01-4-04` và `CELL6` ×2 ở `L01-4-13`, đã sửa. Cả deck: 15 dòng trước, 15 dòng sau, đều ở mạch khác.

`mach1_lint.py`: 0 → 0.

`area_check.py` (15 trang mạch 4):

| | Trước | Sau |
|---|---|---|
| Trung vị | 43 % | 51 % |
| Lớn nhất | 74 % (`L01-4-01`) | 62 % (`L01-4-04`) |
| Tràn khung / vượt trần 70 % | 0 / 1 | 0 / 0 |
| Trên mục tiêu 55 % (nhẹ) | 2 (`L01-4-04`, `L01-4-09`) | 5: `L01-4-02` 57 %, `L01-4-04` 62 %, `L01-4-09` 56 %, `L01-4-12` 55 %, `L01-4-13` 60 % |

Trung vị tăng vì các trang được vẽ lại bàn cờ (NT-RL-26, NT-RL-27 g) và `L01-4-02` có bảng ký hiệu (NT-RL-27 d). Năm trang trên mục tiêu đều dưới trần; `L01-4-04` có hai bảng nhỏ cạnh hai bàn cờ trong cùng một hình, muốn xuống 55 % phải tách trang, mà deck đã ở trần 72 trang.

`formula_overflow.py`: ở 390 px chỉ `L01-3-08` (mạch 3) tràn; mạch 4 không có. `footer_check.py`: chỉ `L01-1-06`, `L01-2-12`. Trình duyệt: 0 lỗi console, 0 yêu cầu hỏng, 0 `.katex-error` trên cả 15 trang. Số trang deck: 72, mã trang duy nhất, dấu `$` cân. Ghi chú diễn giả 83–134 tiếng, trang nào cũng có dòng "Nguồn:". Ảnh chụp: `/tmp/claude-1000/s/987046995359/scratchpad/mach4/` (trước sửa trong `before/`).

## Tính lại các số của mạch

Thế cờ của `L01-4-05`, `L01-4-07` (X ở 3, 4, 5; O ở 1, 2, 7, 8; trống 6, 9): X đi ô 6 thắng đường 4–5–6, lợi tức 1; X đi ô 9 thì O đi ô 6, bàn đầy, không ai thắng, lợi tức 0. $v_{\pi_u}(s)=\tfrac12$, $v_{\pi_w}(s)=v_{\pi_d}(s)=1$. Khớp.

Thế cờ của `L01-4-09`, `L01-4-12` (X ở 3, 5; O ở 2, 7, 8; trống 1, 4, 6, 9), O chọn đều, sau đó X thắng ngay nếu được (liệt kê bằng chương trình, phân số chính xác):

| Nước đầu | Nước O → kết quả | Kỳ vọng |
|---|---|---|
| X 1 | O 4 → 1 (X 9), O 6 → 1 (X 9), O 9 → 0 (O thắng 7–8–9) | $\tfrac23$ |
| X 4 | O 1 → 1 (X 6), O 6 → 0, O 9 → 0 (O thắng) | $\tfrac13$ |
| X 6 | O 1 → 1, O 4 → 1, O 9 → 0 (O thắng) | $\tfrac23$ |
| X 9 | O 1, O 4, O 6 → 1, 1, 1 | $1$ |

$v_{\pi_w}(s)=\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)=\tfrac23$; $v_{\pi_d}(s)=1$. Khớp hình `ky-vong-bon-nuoc-p-deck-l2.svg` và ghi chú.

Mô hình sai (O đánh ô nhỏ nhất): X 1 → O 4 → X 9 thắng; X 4 → O 1 → X 6 thắng; X 6 → O 1 → X 4 hoặc 9 thắng; X 9 → O 1 → X 6 thắng. Bốn kỳ vọng bằng 1, X chọn ô 1, xác suất thắng thật $\tfrac23$ thay vì 1 (ô 9). Khớp.

Mô hình một bước (`L01-4-10`): sau X 4, O chọn đều ba ô 1, 6, 9, mỗi nhánh $\tfrac13$; $R_1=0$ ở cả ba nhánh; sau O 1, X 6 thắng, $G_0=1$. Khớp.

Robot dãy bốn ô (ghi chú `L01-4-07`): giá trị ở ô $k$ là $1-0{,}1(4-k)$: $0{,}7$; $0{,}8$; $0{,}9$; $1$. Khớp ghi chú bài giảng Ví dụ 01.8. Robot trượt (ghi chú `L01-4-11`): $9/10=0{,}9$.

Bảng nhận dạng chính sách (`L01-4-03`): $0{,}6+0{,}6=1{,}2\ne1$; $\tfrac12+\tfrac13=\tfrac56\ne1$. Khớp.

## Đề xuất cho ghi chú

Không có đề xuất bắt buộc. Một đề xuất tùy chọn cho tác giả: ghi chú gọi hai thế cờ là $p$, $q$, còn deck gọi thế cờ trên hình là $s$ (NT-RL-26). Ghi chú có thể giữ nguyên vì là văn bản dài, có tên để tra; dòng "Nguồn:" của deck đã ghi "thế cờ $p$", "thế cờ $q$".

## Việc cho điều phối viên

1. `materials/lec-01/exercises.md` dòng 53 trỏ `#/4/16`: sau khi bỏ `L01-4-08`, trang "Bài tập: chơi luôn tham lam" ở `#/4/15`. Lượt này không được sửa tệp bài tập.
2. `planning/lec-01/storyboard.md` nhắc `L01-4-08` 8 lần, và các mục mạch 4 cần khớp tiêu đề, thứ tự mới; `outline.md` không nhắc mã này.
3. Hai hình không còn dùng trong deck: `img/lec-01/gia-tri-robot-deck.svg`, `img/lec-01/x9-hai-duong-deck.svg`. Hình mới: `img/lec-01/ban-co-p-deck.svg`.
4. Tên hình vẫn chứa `q`, `p` (`cay-mot-muc-q-…`, `ky-vong-bon-nuoc-p-…`, `ba-vai-tro-q-p-…`): chỉ là tên tệp, không hiện trên trang; không đổi để tránh sửa đường dẫn.
5. Mạch khác có thể còn tên $p$, $q$ trên mặt trang; lượt này không kiểm.

## Việc cho tác giả

- Bỏ trang `L01-4-08` "Hàm giá trị: ví dụ và phi ví dụ" (deck 73 → 72). Tính chất "giá trị là xác suất thắng" lên dòng cuối `L01-4-07`; giá trị robot và "giá trị đổi theo chính sách" vào ghi chú `L01-4-07`; "$R_1=0$ không phải giá trị" vào ghi chú `L01-4-06`.
- Thế cờ trên hình được gọi là $s$ khi công thức cần ký hiệu (`L01-4-07`, `L01-4-09`).
- `L01-4-13` đổi thành bảng bốn cột có cột "Mô hình" và hai gạch đầu dòng định nghĩa có mô hình / phi mô hình.
- `L01-4-14` (câu hỏi) không có hình: đối tượng là một bảng số đã nêu đủ trong hộp.
- Năm trang trên mục tiêu diện tích 55 % (nhẹ, dưới trần 70 %).

## Khoảng trống và báo động giả của quy tắc, công cụ

- `KN-LAP` bắt mọi cụm 3 chữ trùng nhãn hình, kể cả câu kết luận hợp lệ dùng lại đúng tên đối tượng (NT-RL-24 c muốn cấm kể lại hình, không cấm gọi tên). Ở `L01-4-04` phải đổi câu kết luận sang một tiêu chuẩn chung.
- `LINE20` (20 token) va với kiểu định nghĩa "X (english) là …" của NT-RL-27 (c): câu định nghĩa có tên tiếng Anh và ký hiệu dễ vượt 20; ở `L01-4-04` phải bỏ một chữ.
- `KN-TRUOC` chỉ đọc chữ, không đọc ký hiệu: $\pi$ hay $v_\pi$ xuất hiện trước định nghĩa không bị bắt (mạch này đã tự tránh).
- `KN-XA` miễn $s$, $a$: đúng cho quy ước dùng $s$ làm tên thế cờ, nhưng cũng để lọt một $s$ không có hình.
- `KN-DONG` (dòng cuối một chữ ở 1600) bắt ba lần và mỗi lần chỉ sửa bằng cách đổi trật tự câu; hữu ích nhưng nhạy với bề rộng.
- NT-RL-27 (a) cấm tiêu đề là câu hỏi, còn trang câu hỏi dùng tiêu đề "Câu hỏi: <đối tượng>"; lint chấp nhận dạng này, quy tắc nên ghi rõ.
- `area_check` tăng khi vẽ lại bàn cờ theo NT-RL-26/27 g: hai quy tắc kéo ngược nhau trên trang định nghĩa có hình; nên nêu thứ tự ưu tiên.

## Sửa theo kiểm chính xác (2027-01-03)

Vai: biên tập viên trang chiếu (Opus 5.5, effort high), chỉ sửa `lecture-01-gioi-thieu-hoc-tang-cuong.html`, các trang `L01-4-*`; không sửa SVG. Căn cứ: `kiem-chinh-xac-mach4-tu-dong-2027-01-03.md` và phân loại của điều phối viên (mục 1–10 chấp nhận, mục 11 bác bỏ, giữ nguyên).

| Mục | Trang | Trước | Sau |
|---|---|---|---|
| 1 | "Chính sách" (`L01-4-02`) | "Chính sách (policy) $\pi$ là quy tắc gán cho mỗi trạng thái $s$ một phân phối trên $\mathcal A(s)$:" | "Chính sách (policy) $\pi$ gán cho mỗi trạng thái chưa kết thúc $s$ một phân phối trên $\mathcal A(s)$:" (bỏ "là quy tắc" để dòng còn 20 chữ, LINE20; "quy tắc" vẫn ở câu đầu ghi chú diễn giả) |
| 1 | "Chính sách tất định" (`L01-4-04`) | "… là chính sách chọn chắc chắn $\pi(s)\in\mathcal A(s)$ ở mỗi trạng thái $s$:" | "… chọn chắc chắn $\pi(s)\in\mathcal A(s)$ ở mỗi trạng thái chưa kết thúc $s$:" (bỏ "là chính sách", LINE20) |
| 5 | "Chính sách" (`L01-4-02`), lần bấm 2 | "Ở mỗi bước, khi $S_t=s$, tác tử theo $\pi$ chọn $A_t=a$ với xác suất $\pi(a\mid s)$." | "Chính sách theo định nghĩa này còn gọi là chính sách ngẫu nhiên (stochastic policy)." Câu cũ chuyển vào ghi chú diễn giả, thay câu "Dạng tổng quát này còn gọi là chính sách ngẫu nhiên (stochastic policy)". Lý do: thêm một dòng thứ tư làm trang tràn chân trang (area_check OVERFLOW); nhét tên vào câu định nghĩa làm dòng 30 chữ (LINE20); dòng hàng $\pi(a\mid s)$ của bảng đã nói nghĩa xác suất chọn. |
| 4 | "Nhận dạng chính sách" (`L01-4-03`) | cột "Chính sách?" | cột "Thuộc chính sách?" ("Là phần của một chính sách?" và "Phần của chính sách?" làm tiêu đề và ô lý do xuống dòng, trang 68–71 %; "Thuộc chính sách?" giữ mọi hàng một dòng, 55 %) |
| 6 | "Hàm giá trị" (`L01-4-06`) | không có | dòng mới sau chú giải: "**Nhắc lại:** lợi tức $G_t=R_{t+1}+R_{t+2}+\dots+R_T$." (màu $\tB{G_t}$, $\tA{R}$ như mạch 3; trang dưới 55 %) |
| 7 | `L01-4-06`, ghi chú diễn giả | "… không phải giá trị của nước đó." | "… không phải kỳ vọng của lợi tức sau nước đó." |
| 2 | "Kỳ vọng sau từng nước đầu" (`L01-4-09`) | "X đi một nước đầu từ thế cờ $s$, rồi O chọn đều các ô trống." | "X đi một nước đầu từ thế cờ $s'$ bên trái, rồi O chọn đều các ô trống." |
| 2 | `L01-4-09`, alt lớp hình l2 | "v π d (s) = 1", "v π w (s) = 2/3" | "v π d (s′) = 1", "v π w (s′) = 2/3" (alt bàn cờ giữ "Dưới bàn ghi thế cờ." vì nhãn SVG vẫn là "thế cờ") |
| 2 | `L01-4-09`, ghi chú diễn giả | "$v_{\pi_w}(s)=\tfrac14(\dots)=\tfrac23$, nhỏ hơn $v_{\pi_d}(s)=1$." | "$v_{\pi_w}(s')=\dots=\tfrac23$, nhỏ hơn $v_{\pi_d}(s')=1$. Thế cờ $s'$ khác thế cờ $s$ của ví dụ ba chính sách, nơi $v_{\pi_w}(s)=1$." |
| 8 | `L01-4-09`, ghi chú diễn giả | "Nếu không, O chọn một ô trống." | "Nếu không, O chọn một ô trống, và nếu O có ba quân thẳng hàng thì ván kết thúc với phần thưởng $0$." |
| 9 | "Mô hình" (`L01-4-10`), ghi chú diễn giả | "… còn lợi tức của ván là $1$ và nằm ngoài dự báo một bước." | "… còn lợi tức của ván, khi X đi tiếp ô 6, là $1$ và nằm ngoài dự báo một bước." |
| 3 | "Lập kế hoạch với mô hình sai" (`L01-4-12`), ghi chú diễn giả | "… Tra bảng giá trị có sẵn rồi chọn nước cao nhất không dự báo bước tới, nên không phải lập kế hoạch." | câu bị bỏ |
| 10 | `L01-4-12` | không có | dòng thứ hai: "Sau nước của O, nếu có nước thắng thì X đánh ngay." (cách viết "X thắng ngay nếu được" bị `KN-LAP` bắt vì lặp cụm "O, X thắng" của nhãn hình) |
| 11 | `L01-4-13` | — | giữ nguyên (bác bỏ) |

Kiểm tra (từ `2627-1`, máy chủ 8765):

- `khainiem_lint.py --strands 4 --url …`: 2 cảnh báo (trước 0), cả hai giữ có lý do:
  - `L01-4-04 KN-LAPTRUOC` "mỗi trạng thái chưa kết thúc": điều phối viên yêu cầu (mục 1) phạm vi định nghĩa như Định nghĩa 01.12 của ghi chú.
  - `L01-4-01 KN-TRUOC` "ngẫu nhiên": "Quy tắc có thể chọn ngẫu nhiên, như $\pi_u$" dùng từ thường sinh viên đã có; cảnh báo xuất hiện chỉ vì `L01-4-02` nay giới thiệu thuật ngữ "chính sách ngẫu nhiên". Trang `L01-4-01` không thuộc phạm vi sửa.
- `deck_lint.py --course rl-plan`: không dòng nào của mạch 4 (đã cắt ghi chú `L01-4-09` về ≤ 150 chữ).
- `area_check.py` trên `L01-4-02, -03, -04, -06, -09, -12`: 0 tràn khung, 0 vượt trần; 61 %, 55 %, 62 %, ≤ 55 %, 57 %, 59 % (trước: 58, ≤ 55, 62, ≤ 55, 56, 55).
- `$` cân bằng ở mọi trang `L01-4-*`; không `.katex-error`, không lỗi trang hay console; ảnh 1600×900 hiện hết lần bấm đã xem: không chữ mồ côi, không chạm chân trang.

## Trang 4-09: Hàm giá trị phụ thuộc luật của môi trường (2027-01-03)

Vai: biên tập viên trang chiếu (Opus 5.5, effort high), chỉ sửa trang `L01-4-09` (`#/4/9`). Căn cứ: yêu cầu của tác giả 2027-01-03 "slide KỲ VỌNG SAU TỪNG NƯỚC ĐẦU nên thay nội dung thành / Tiêu đề: Hàm giá trị phụ thuộc luật của môi trường / nội dung cần thay thế để support tiêu đề này". Bản sao trước khi sửa: `/tmp/claude-1000/s/987046995359/scratchpad/deck01.before-409.html`.

**Bản trước.** Tiêu đề "Kỳ vọng sau từng nước đầu"; hai câu dữ kiện ("X đi một nước đầu từ thế cờ $s'$ bên trái, rồi O chọn đều các ô trống.", "Sau nước của O, X theo $\pi_w$ (ưu tiên thắng)."); bàn cờ `ban-co-p-deck.svg`; cây bốn lớp `ky-vong-bon-nuoc-p-deck-{base,l1,l2,l3}.svg` (chỉ luật O chọn đều: 2/3, 1/3, 2/3, 1; $v_{\pi_w}(s')=2/3$, $v_{\pi_d}(s')=1$); câu cuối "Tính trước các kỳ vọng này cần biết luật chơi và cách O chọn nước."

**Bản sau.**

```
Hàm giá trị phụ thuộc luật của môi trường
Ở thế cờ s', X theo π_w: thắng ngay nếu được, nếu không thì chọn đều các ô trống.
[trái: bàn cờ s' (ban-co-luat-b-deck-base), lớp l1 ở bước 2 (đường 7–8–9, "O có thể thắng"), lớp l2 ở bước 3 (X ở ô 9, hai đường 1–5–9 và 3–6–9, "O chỉ chặn một đường")]
[phải] Hai luật của môi trường chỉ khác nhau ở cách O chọn nước:
  • (bước 1) Luật A: O chọn đều các ô trống.
  • (bước 2) Luật B: O thắng ngay nếu được, nếu không thì chặn một nước thắng của X.
  Luật | kỳ vọng sau khi X đi: ô 1 | ô 4 | ô 6 | ô 9 | v_πw(s')
  (bước 1) A | 2/3 | 1/3 | 2/3 | 1 | ¼(2/3+1/3+2/3+1) = 2/3
  (bước 2) B | 0 | 0 | 0 | (bước 3) 1 | (bước 3) ¼(0+0+0+1) = ¼
(bước 4) Giá trị đổi theo luật, nên muốn tính trước giá trị, X cần biết luật của môi trường.
```

Ghi chú diễn giả (deck_lint dưới 150): hàng A; từng số của luật B (O đi ô 9 thắng 7–8–9 sau X 1, 4, 6; sau X 9, O chặn ô 1 hay ô 6, X thắng bằng ô còn lại); luật B đủ để tính ở mọi nước đầu; trung bình vì $\pi_w$ chọn đều; $\pi_d$ đi ô 9 nên có giá trị 1 dưới cả hai luật. Dòng "Nguồn:" ghi luật B là biến thể dựng cho bài giảng.

**Hình.** Ba tệp mới `img/lec-01/ban-co-luat-b-deck-{base,l1,l2}.svg`: bản sao của `ban-co-p-de-doa-deck-{base,l1,l2}.svg` (chưa dùng trên deck), chỉ đổi `viewBox` thành `0 10 390 510` (cắt phần trống bên phải để nhãn 28 px hiện khoảng 21 px ở bề rộng 290) và `title`/`desc` bỏ tên "p". Cây `ky-vong-bon-nuoc-p-deck-*.svg` không còn dùng trên deck (vẫn được nhắc trong `storyboard.md`, `review-log.md`); không xóa tệp nào.

**Liệt kê kiểm số** (`/tmp/claude-1000/s/987046995359/scratchpad/mach4/s409/enum409.py`, phân số đúng, duyệt hết cây trò chơi tới lúc kết thúc; X theo $\pi_w$ sau nước đầu; luật B: O thắng ngay nếu được, nếu không thì chọn đều giữa các nước chặn, nếu không nữa thì chọn đều):

```
Luat A chon deu
  sau X1: O choi {4: 1/3, 6: 1/3, 9: 1/3}  ky vong voi pi_w = 2/3
  sau X4: O choi {1: 1/3, 6: 1/3, 9: 1/3}  ky vong voi pi_w = 1/3
  sau X6: O choi {1: 1/3, 4: 1/3, 9: 1/3}  ky vong voi pi_w = 2/3
  sau X9: O choi {1: 1/3, 4: 1/3, 6: 1/3}  ky vong voi pi_w = 1
  v_pi_w(s') = 2/3   v_pi_d(s') = 1   (pi_u: 5/12)
Luat B thang-chan
  sau X1: O choi {9: 1}  ky vong voi pi_w = 0
  sau X4: O choi {9: 1}  ky vong voi pi_w = 0
  sau X6: O choi {9: 1}  ky vong voi pi_w = 0
  sau X9: O choi {1: 1/2, 6: 1/2}  ky vong voi pi_w = 1
  v_pi_w(s') = 1/4   v_pi_d(s') = 1   (pi_u: 1/8)
board s (X 3,4,5; O 1,2,7,8): luat A va B deu cho v_pi_w = 1, v_pi_d = 1, v_pi_u = 1/2
```

Nhánh "nếu không nữa thì chọn đều" của luật B không xảy ra từ $s'$ (sau X 1, 4, 6 O thắng được; sau X 9 X có hai nước thắng). Hàng A trùng Ví dụ 01.9 của ghi chú và cột "động lực thật" của `L01-4-12`.

**Kiểm tra** (từ `2627-1`, máy chủ 8765):

- `khainiem_lint.py --strands 4 --url …`: một dòng mới của trang, `L01-4-09 KN-BANGHINH` (hàng A hiện ở bước 1 mà hình không mở lớp). Giữ có lý do: luật A không gắn với một đường hay một ô nào trên bàn; tô bốn ô trống sẽ lặp câu "O chọn đều các ô trống". Các hàng và bước của luật B có lớp hình đi cùng.
- `deck_lint.py --course rl-plan`: không dòng nào của `L01-4-09` (bản nháp đầu bị `LINE20`, `CELL6`, rồi `NOTES150`; đã sửa).
- `area_check.py --slides L01-4-09`: 44 %, 0 tràn khung (bản nháp đầu bảng tràn phải, `OVERFLOW`; đã đổi bố cục).
- `$` cân bằng; không `.katex-error`, không lỗi trang, console hay yêu cầu hỏng; ảnh 1600×900 ở lúc vào trang, từng bước và hiện hết, ảnh 390×844: `/tmp/claude-1000/s/987046995359/scratchpad/mach4/s409/final-*.png`.
- `no-ai-slop` Edit: một sửa trong ghi chú ("Quy tắc thắng rồi chặn luôn đi ô 9, nên …" thay câu nối nhân quả mơ hồ); chữ trên trang không có mẫu cần cắt.

**Cần đồng bộ (không sửa ở lượt này).**

- `storyboard.md` mục 1.4 (sơ đồ neo: "`L01-4-09` mở bằng hình bốn kỳ vọng ở $p$") và hàng "Mô hình" của bảng 1.6 cần ghi nội dung mới: trang mở cụm mô hình bằng cùng $\pi_w$, cùng $s'$ dưới hai luật.
- Đề xuất cho ghi chú: §4.2 (sau công thức (4.1), chỗ "Giả sử luật của môi trường cố định") hay §4.3 (sau Ví dụ 01.9) thêm một nhận xét ngắn với luật B và hai giá trị $\tfrac23$, $\tfrac14$, để dòng "Nguồn:" của trang trỏ được vào ghi chú.

## Đồng bộ ghi chú theo GC-RL-24 (2027-01-03)

Người viết ghi chú (tác tử con general-purpose, effort high; `no-ai-slop` Edit). Bản lưu trước khi sửa: `/tmp/claude-1000/s/987046995359/scratchpad/lecture-note.before-gc24.md`. Không đánh số lại khối nào (mọi thêm là đoạn không số, một phần nối thêm vào Ví dụ 01.9, hoặc một mệnh đề chèn).

**Các thêm vào `materials/lec-01/lecture-note.md`.**

| Mục ghi chú | Mở đầu | Độ dài | Trang phục vụ |
|---|---|---|---|
| §4.3, nối vào cuối Ví dụ 01.9 (sau "Kiểm tra lại") + một câu sau khối | "**Đổi luật của O.** Gọi cách chọn của O ở trên, chọn đều trong các ô trống, là luật A …" | khoảng 150 từ, một bảng 2 hàng | `L01-4-09` Hàm giá trị phụ thuộc luật của môi trường |
| §1, sau định nghĩa bài toán quyết định tuần tự | "Phân loại ảnh không có ba đặc điểm đó: …" | 1 câu | `L01-1-06` (hình so sánh với phân loại ảnh) |
| §2.2, Định nghĩa 01.3, chèn mệnh đề | "**Luật của môi trường** (environment dynamics), gọi tắt là **động lực**, …" | 5 từ | `L01-1-03` (mục tiêu), `L01-2-06`, `L01-4-10`, `L01-4-12` |
| §2.2, sau đoạn trạng thái robot | "Luật là tất định khi $(S_{t+1},R_{t+1})$ là một hàm của $(S_t,A_t)$ …" + bảng 2×2 | 2 câu, bảng 2×2 | `L01-2-07` Phân loại môi trường |
| §3.1, sau đoạn phần thưởng bị trễ | "Lần ngược từ phần thưởng cuối ván về các nước trước nó … bài toán gán công (credit assignment)." | 1 câu | `L01-3-04` (ghi chú diễn giả) |
| §3.2, sau đoạn cận $\lvert G_t\rvert\le LR_{\max}$ | "Cận trên cần $L$ hữu hạn. Nếu robot dọn dãy bốn ô … luôn chọn $\text{trái}$ …" | 2 câu | `L01-3-08b` Phiên không giới hạn độ dài |
| §4.2, cuối đoạn "Trên phiên hữu hạn, …" | "Khi X theo $\pi$ chơi nhiều ván độc lập từ $s$, trung bình lợi tức …" | 1 câu | `L01-4-06` (dòng "Trực quan.") |
| §4.3, câu DQN sau Nhận xét 01.16 (mở rộng câu có sẵn) | "DQN ước lượng lợi tức kỳ vọng của từng lệnh rồi chọn lệnh có ước lượng cao nhất, …" | +10 từ | `L01-4-13` Có mô hình và phi mô hình (ô bảng DQN) |
| §5, Tình huống 01.3 (DQN) | "Khi đánh giá, lợi tức từ đầu phiên là tổng các thay đổi điểm số, tức điểm cuối trừ điểm đầu." | 1 câu | `L01-3-09` (ô bảng Atari) |

**Tính lại.** `/tmp/claude-1000/s/987046995359/scratchpad/note-sync/check_ruleB.py` (liệt kê bằng phân số đúng, X theo $\pi_w$/$\pi_d$): luật A $\tfrac23,\tfrac13,\tfrac23,1$, $v_{\pi_w}(p)=\tfrac23$, $v_{\pi_d}(p)=1$; luật B $0,0,0,1$, $v_{\pi_w}(p)=\tfrac14$, $v_{\pi_d}(p)=1$; luật B không gặp thế cờ thiếu cả nước thắng lẫn nước chặn. Khớp trang `L01-4-09`.

**Chọn chỗ cho luật B.** §4.3 sau Ví dụ 01.9, không ở §4.2: hàng A (bốn kỳ vọng) chỉ được tính từng bước trong Ví dụ 01.9, nên nối luật B vào đó giữ dữ kiện và bảng trong cùng một khối (GC23) mà không đánh số lại; câu sau khối nối thẳng vào Định nghĩa 01.15 (mô hình), đúng vai trò của trang `L01-4-09` trong deck (mở cụm mô hình).

**Rà mạch 1–4 (mặt trang và ghi chú diễn giả).**

| Điểm của deck | Kết quả |
|---|---|
| Luật B, $v_{\pi_w}=\tfrac14$, $\pi_d$ bằng $1$ dưới hai luật (`L01-4-09`) | đã thêm (Ví dụ 01.9) |
| Tác tử chỉ nhận một phần trạng thái (`L01-2-06`) | có sẵn: Định nghĩa 01.3 ($O_t$ là hàm của $S_t$), dòng 80 |
| "Động lực" là tên của luật môi trường (`L01-1-03`, `L01-2-06`, `L01-4-10`, `L01-4-12`) | đã thêm (Định nghĩa 01.3) |
| Bảng bốn loại môi trường (`L01-2-07`) | đã thêm (§2.2), không dùng ký hiệu $f,h,P,Q$ để khỏi thêm ký hiệu mới vào bảng ký hiệu |
| So sánh với phân loại ảnh (`L01-1-06`) | đã thêm (§1) |
| Phiên không giới hạn độ dài, robot kẹt ở mép (`L01-3-08b`) | ý đã có ở Nhận xét 01.18 (H1); ví dụ robot đã thêm (§3.2) |
| Gán công (`L01-3-04`, ghi chú diễn giả) | thuật ngữ có ở H3 (§6.4); đã thêm lần giới thiệu ở §3.1 |
| Quảng cáo hiện một lần không có phần thưởng trễ (`L01-3-04`, ghi chú diễn giả) | không thêm: ghi chú vượt trần `main` 16 000; là ý phụ trong ghi chú diễn giả |
| Bảng Atari / quảng cáo / robot (`L01-3-09`) | quảng cáo có sẵn (Tình huống 01.4, dòng "Mục tiêu là tổng số lần bấm"); robot $0{,}7$ có sẵn (Ví dụ 01.5); Atari "điểm cuối trừ điểm đầu" đã thêm (Tình huống 01.3); phần thưởng cắt khi huấn luyện có sẵn |
| Định hình phần thưởng, ví dụ cờ vua ăn quân (`L01-3-02`) | có sẵn: §3.1 và Ví dụ 01.13 |
| Hình "Thế cờ tốt đến đâu cho X": chính sách của X và phản ứng của môi trường quyết định xác suất mỗi nhánh; $\tfrac12$ và $1$ (`L01-4-05`) | có sẵn: §4.1 ("Chính sách cùng luật của môi trường xác định xác suất của mọi diễn biến trong phiên"), Ví dụ 01.7 |
| Trung bình nhiều ván gần $v_\pi(s)$ (`L01-4-06`, "Trực quan.") | đã thêm (§4.2) |
| Có mô hình và phi mô hình, AlphaGo/DQN (`L01-4-13`) | có sẵn: Định nghĩa 01.15, câu AlphaGo/DQN, mạng chính sách (§4.1), mạng giá trị (§4.2); cách DQN chọn lệnh đã thêm |
| "chính sách ngẫu nhiên (stochastic policy)" (`L01-4-02`) | có sẵn: Định nghĩa 01.11 |
| "Nếu O cũng học thì O là một tác tử khác" (`L01-2-03`, ghi chú diễn giả) | không thêm vì trần; H7 của Nhận xét 01.18 đã nói trường hợp nhiều tác tử |
| "Nếu phiên luôn dừng nhưng độ dài không bị chặn, mỗi $G_t$ vẫn hữu hạn" (`L01-3-08b`, ghi chú diễn giả) | không thêm vì trần |
| "Ở Tic-tac-toe $G_0=R_T$" (`L01-3-05`), "từ $p$, $T\le2$" (`L01-3-08`) | không thêm: suy ra ngay từ nội dung có sẵn |

**Độ dài.** Trước: `wc -w` 18 826, `prose` 16 655, `main` 15 543. Sau: `wc -w` 19 360, `prose` 17 110, `main` 15 998 (trần GC-RL-4 16 000, vùng "Đọc thêm" 1 112 không tính). Câu khung lặp: 27 cụm, giống hệt trước khi sửa (không cụm mới).

**Kiểm tra.** `note_checks.py`: mục 3–7 không đổi; `git diff --check` sạch; `$` cân bằng. Trình xem (1600×900 và 390×844): không `.katex-error`, không yêu cầu hỏng, không dòng `:::` thô, không cuộn ngang trang; lỗi console duy nhất là CSP chặn script nội tuyến do `reloadserver` chèn (không thuộc ghi chú). Ảnh: `/tmp/claude-1000/s/987046995359/scratchpad/note-sync/{wide,narrow}-*.png`.

**Việc cho điều phối viên.**

- Dòng "Nguồn:" cần trỏ lại: `L01-4-09` → Ví dụ 01.9, phần "Đổi luật của O" (bỏ "luật B là biến thể dựng cho bài giảng"); `L01-2-07` → §2.2 (bảng bốn loại môi trường); `L01-3-08b` → §3.2 và Nhận xét 01.18 (H1); `L01-3-09` → Tình huống 01.3; `L01-4-13` → §4.3.
- Trang `L01-4-09` gọi thế cờ là $s'$, ghi chú gọi là $p$.
- `L01-3-03` ghi "Định nghĩa 01.6" trong dòng Nguồn; số 01.6 của ghi chú là Nhận xét 01.6 (và phần thưởng là Định nghĩa 01.7).
- `outline.md`, bảng thuật ngữ: hàng "luật của môi trường" có thể ghi thêm "động lực".
- Ghi một hàng vào `review-log.md` theo GC-RL-24.

**Đề xuất cho tác giả (không sửa, vì đổi câu có sẵn).**

- Ghi chú có 9 chỗ "chọn đều trên các ô trống"; tác giả dùng "chọn đều trong các ô trống" (2027-01-03), và các đoạn mới dùng cách này.
- Định nghĩa 01.10 viết "trong các ví dụ của chương, $\sigma$ chọn đều trên các ô trống"; Nhận xét 01.1 và phần luật B của Ví dụ 01.9 xét cách chơi khác của O. Có thể thêm "trừ khi ghi khác".
- Tiêu đề Ví dụ 01.9 ("… khi biết luật và $\sigma$") nay gồm hai luật của O; có thể đổi thành "… dưới hai luật của O".
- H3 ghi lại "(credit assignment)" sau lần giới thiệu mới ở §3.1 (VP2: tiếng Anh ở lần đầu).

## Trang 4-12: Lập kế hoạch (2027-01-03)

Vai: biên tập viên trang chiếu (Opus 5.5, effort high), chỉ sửa trang `L01-4-12` (`#/4/12`); vẽ hình giao cho một tác tử con (general-purpose, Opus, effort medium), ba lượt. Căn cứ, theo thứ tự tác giả nói ngày 2027-01-03: (1) "slide : LẬP KẾ HOẠCH VỚI MÔ HÌNH SAI / không nên nói việc với mô hình sai ngay / slide này chỉ nên nói khái niệm Lập kế hoạch thôi / sau đó, nhận xét: khi mô hình sai thì ... (hệ quả)"; (2) "hình cũng chỉ cần nói là mô hình của tác tử (không nói mô hình sai)"; (3) "thêm một trang "Khi mô hình sai" thay cho nhận xét", nên trang này bỏ hẳn dòng nhận xét về mô hình sai; trang mới do điều phối viên giao riêng sau khi tác giả xác nhận. Bản sao trước khi sửa: `/tmp/claude-1000/s/987046995359/scratchpad/deck01.before-412.html`; hình cũ: `/tmp/claude-1000/s/987046995359/scratchpad/svg-412-backup/`.

**Bản trước.** Tiêu đề "Lập kế hoạch với mô hình sai"; câu định nghĩa; "Sau nước của O, nếu có nước thắng thì X đánh ngay."; bàn cờ `ban-co-p-deck.svg`; hình `mo-hinh-sai-deck-{base,l1,l2}.svg` (cột "mô hình sai", cột "động lực thật"); "Kết luận: dự báo sai về O làm X chọn ô 1, thắng với xác suất $\tfrac23$ thay vì $1$."

**Bản sau.**

```
Lập kế hoạch
Lập kế hoạch (planning) là dùng mô hình xét trước diễn biến rồi mới chọn hành động.
Ở thế cờ s', sau nước của O, X thắng ngay nếu được.
[trái: bàn cờ s' (ban-co-luat-b-deck-base, như L01-4-09), rộng 200]
[phải: lap-ke-hoach-deck-base, rộng 640: cột nước đầu của X (X 1, X 4, X 6, X 9); cột "mô hình của tác tử / O chọn đều trong các ô trống"; cột "kỳ vọng"]
(bước 1) lớp l1: ba nước đáp của O và lợi tức ở mỗi hàng (X 1: O 4 → 1, O 6 → 1, O 9 → 0; X 4: O 1 → 1, O 6 → 0, O 9 → 0; X 6: O 1 → 1, O 4 → 1, O 9 → 0; X 9: O 1 → 1, O 4 → 1, O 6 → 1)
(bước 2) lớp l2: thanh kỳ vọng 2/3, 1/3, 2/3, 1
(bước 3) lớp l3: viền vàng hàng X 9, thẻ "kỳ vọng lớn nhất: ô 9" dưới tiêu đề cột kỳ vọng
(bước 3) Nhờ mô hình, X chọn được ô 9 mà chưa phải đánh thử nước nào.
```

Ghi chú diễn giả: lập kế hoạch là tính trước bằng mô hình; mô hình của X cho O chọn đều, mỗi nước đáp $\tfrac13$; hàng X 1 tính ra $\tfrac23$; ba hàng còn lại $\tfrac13,\tfrac23,1$; X chọn ô 9 mà không đánh thử. "Nguồn:" Định nghĩa 01.15, Ví dụ 01.9 (thế cờ $s'$ là $p$ của ghi chú), đoạn sau Định nghĩa 01.15 ở §4.3.

**Hình.** Bốn tệp mới `img/lec-01/lap-ke-hoach-deck-{base,l1,l2,l3}.svg`, cùng `viewBox="8 0 894 416"`; base có nền trắng, l1–l3 là lớp phủ trong suốt; chữ nhỏ nhất 23 đơn vị (khoảng 16,5 px ở khung 1280 khi rộng 640). Không nhãn nào nói "mô hình sai". Không còn dùng trên deck: `mo-hinh-sai-deck-base.svg`, `-l1.svg`, `-l2.svg` (vẫn được nhắc trong `storyboard.md`); `mo-hinh-sai-deck.svg` vẫn là hình của ghi chú (§4.3); `ban-co-p-deck.svg` vẫn dùng ở `L01-4-15`. Không xóa tệp nào.

**Liệt kê kiểm số** (`/tmp/claude-1000/s/987046995359/scratchpad/s412/enum412.py`, phân số đúng, duyệt hết cây; X thắng ngay nếu được, nếu không thì chọn đều; mọi nhánh không thắng ngay đều cho lợi tức $0$ nên quy tắc dự phòng không đổi kết quả):

```
uniform  {1: 2/3, 4: 1/3, 6: 2/3, 9: 1}  choice 9, true value 1
smallest {1: 1, 4: 1, 6: 1, 9: 1}        choice 1, true value 2/3   (cho trang "Khi mô hình sai")
X1 [(4,1),(6,1),(9,0)]  X4 [(1,1),(6,0),(9,0)]  X6 [(1,1),(4,1),(9,0)]  X9 [(1,1),(4,1),(6,1)]
```

**Kiểm tra** (từ `2627-1`, máy chủ 8765): `khainiem_lint.py --strands 4 --url …` không dòng nào của `L01-4-12`; `deck_lint.py --course rl-plan` không dòng nào của `L01-4-12` (ghi chú diễn giả dưới 150); `area_check.py --slides L01-4-12` 55 %, 0 tràn khung (bản nháp có dòng nhận xét tràn chân trang và 58–61 %); `$` cân bằng; không `.katex-error`, không lỗi trang, console hay yêu cầu hỏng; `git diff --check` sạch. Ảnh 1600×900 lúc vào trang, từng bước, hiện hết và 390×844: `/tmp/claude-1000/s/987046995359/scratchpad/s412/final-*.png`.

**Ghi chú bài giảng (GC-RL-24).** Không thêm: định nghĩa lập kế hoạch, bốn kỳ vọng dưới $\sigma$ và câu "phép tính bốn kỳ vọng trước khi đánh là lập kế hoạch" đã có ở §4.3 (Định nghĩa 01.15, Ví dụ 01.9, đoạn sau định nghĩa); ghi chú đang ở trần `main` 16 000.

**Cần đồng bộ (không sửa ở lượt này).** `storyboard.md` (mục `L01-4-12`, bảng hình dòng 1286, mục 32, 43, 49) còn ghi tiêu đề và hình cũ; `outline.md` dòng 328 (hình `mo-hinh-sai-deck.svg` gắn D12) giữ cho ghi chú. Trang kề: `L01-4-13` ("Phương pháp có mô hình … lập kế hoạch bằng mô hình") vẫn khớp; `L01-4-10` ("Mô hình nằm trong tác tử nên có thể khác động lực thật") là chỗ dẫn vào trang "Khi mô hình sai" sắp thêm.

## Trang 4-12b: Khi mô hình sai (2027-01-03)

Tác giả: "thêm một trang "Khi mô hình sai" thay cho nhận xét … còn mô hình của X vẫn là O chọn đều"; sau câu hỏi về thế cờ $s'$, chọn "Dùng mô hình "O đánh ô nhỏ nhất"". Trang mới `L01-4-12b`, đặt ngay sau `L01-4-12` "Lập kế hoạch", trong mạch 4; deck thành 73 trang.

```
Khi mô hình sai
Ở thế cờ s', X lập kế hoạch bằng một mô hình khác với cách O thật chơi.
Sau nước của O, X thắng ngay nếu được.
[trái: bàn cờ s' (ban-co-luat-b-deck-base), rộng 200]
[phải: khi-mo-hinh-sai-deck-base, rộng 640: cột nước đầu của X (X 1, X 4, X 6, X 9); nhóm "mô hình của X / O đánh ô trống nhỏ nhất" có trục kỳ vọng; nhóm "môi trường thật / O chọn đều trong các ô trống" có trục kỳ vọng]
(bước 1) lớp l1: một nước đáp mỗi hàng theo mô hình (X 1: O 4 → 1; X 4, X 6, X 9: O 1 → 1), thanh kỳ vọng theo mô hình 1, 1, 1, 1
(bước 2) lớp l2: viền vàng hàng X 1; thẻ "bằng nhau → chọn ô nhỏ nhất: ô 1"
(bước 3) lớp l3: thanh kỳ vọng thật 2/3, 1/3, 2/3, 1; thẻ "tốt nhất thật: ô 9, được 1"
(bước 3) Vì mô hình sai, X chọn ô 1 với kỳ vọng thật 2/3, trong khi ô 9 cho 1.
```

Ghi chú diễn giả: bàn cờ và cách O thật chơi giữ nguyên, chỉ mô hình đổi; mỗi nước của X có một nước đáp và X luôn thắng ngay, nên bốn kỳ vọng bằng 1; X chọn ô 1; O thật đi ô 9 với xác suất một phần ba và thắng đường 7–8–9; mô hình bỏ mất đe dọa đó. "Nguồn:" Ví dụ 01.10 ($s'$ là $p$, mô hình của X là $\hat\sigma$), Ví dụ 01.9, §4.3.

**Hình.** Bốn tệp mới `img/lec-01/khi-mo-hinh-sai-deck-{base,l1,l2,l3}.svg`, cùng `viewBox="8 0 894 456"` (dải dưới cho hai thẻ), hàng cùng hình học với `lap-ke-hoach` (Y0 112, DY 76); chữ nhỏ nhất 23 đơn vị; thanh theo mô hình màu #2F3E7A mờ 0,55, thanh thật màu lục lam như trang trước. Vẽ bởi tác tử con (general-purpose, opus, effort medium), bộ sinh `/tmp/claude-1000/s/987046995359/scratchpad/s412b/svg/gen.py`. Các tệp cũ `mo-hinh-sai-deck-{base,l1,l2}.svg` không dùng lại, không xóa.

**Liệt kê kiểm số** (`/tmp/claude-1000/s/987046995359/scratchpad/s412b/enum412b.py`, phân số đúng): theo mô hình "ô trống nhỏ nhất" {1: 1, 4: 1, 6: 1, 9: 1}, chọn ô 1, kỳ vọng thật 2/3; nước đáp theo mô hình X 1 → O 4, X 4 → O 1, X 6 → O 1, X 9 → O 1, mỗi nhánh giá trị 1; O chọn đều {1: 2/3, 4: 1/3, 6: 2/3, 9: 1}.

**Kiểm tra.** `khainiem_lint.py --strands 4 --url …`: còn một dòng `KN-LAPTRUOC` ("Sau nước của O, X thắng ngay nếu được." đã có ở `L01-4-12`) — giữ theo NT-RL-26: luật này cần để tự tính bốn kỳ vọng trên trang; bản nháp đầu có ba dòng `KN-LAP` và một `KN-LAPTRUOC` do câu mở lặp nhãn hình, đã sửa câu mở. `deck_lint.py --course rl-plan`: 73 trang, không dòng nào của `L01-4-12b` (bản nháp có hai `LINE20`, đã sửa). `area_check.py --slides L01-4-12b`: 51 %, 0 tràn khung. Không `.katex-error`, không lỗi trang, console hay yêu cầu hỏng. Ảnh 1600×900 (vào trang, ba lần bấm) và 390×844: `/tmp/claude-1000/s/987046995359/scratchpad/s412b/v2-L01-4-12b-*.png`.

**Ghi chú bài giảng (GC-RL-24).** Không thêm: Ví dụ 01.10 ở §4.3 đã có đủ mô hình $\hat\sigma$, bốn nước đáp, bốn kỳ vọng bằng 1, quy tắc phá hòa ô nhỏ nhất, lựa chọn ô 1 và so sánh $\tfrac23$ với $1$.

**Cần đồng bộ (không sửa ở lượt này).** Liên kết `#/4/k` tới các trang sau `L01-4-12` (từ `L01-4-13` trở đi) lùi một chỉ số dọc; `storyboard.md` chưa có mục `L01-4-12b`.

## Rút cụm "chọn đều trên các ô trống" (2027-01-03)

Tác giả: "rút 9 chỗ "chọn đều trên các ô trống" trong ghi chú bài giảng Bài 01 như đề xuất". Cách chơi đều của O nêu đủ một lần ở Định nghĩa 01.10 ("$\sigma$ chọn đều trong các ô trống"); các khối sau gọi gọn "O theo $\sigma$ (chọn đều)", vẫn tự đủ dữ kiện (GC23) vì $\sigma$ có trong bảng ký hiệu và Định nghĩa 01.10. Chữ "trên" đổi thành "trong" theo cách viết của tác giả trên deck. Người sửa: tác tử con (general-purpose, opus, effort high). Bản lưu trước khi sửa: `/tmp/claude-1000/s/987046995359/scratchpad/lecture-note.before-trim9.md`.

| # | Vị trí | Trước | Sau |
|---|---|---|---|
| 1 | §1.2, đoạn sau hình cây trò chơi (trước Định nghĩa 01.10) | "Giả sử O chọn đều trên các ô trống" | "Giả sử O chọn đều trong các ô trống" (giữ đủ vì đứng trước định nghĩa) |
| 2 | Định nghĩa 01.10 | "$\sigma$ chọn đều trên các ô trống." | "$\sigma$ chọn đều trong các ô trống." (chỗ nêu đủ duy nhất cho O) |
| 3 | Ví dụ 01.6, $\pi_u$ | "chọn đều trên các ô trống;" | "chọn đều trong các ô trống;" (chính sách của X, giữ đủ) |
| 4 | Ví dụ 01.6, $\pi_w$ | "nếu không có thì chọn đều trên các ô trống;" | "nếu không có thì chọn đều trong các ô trống;" (giữ đủ) |
| 5 | Ví dụ 01.9, Dữ kiện | "O chọn đều trên các ô trống;" | "O theo $\sigma$ (chọn đều);" (câu "Mỗi nước trả lời của O có xác suất $\tfrac13$" giữ nguyên) |
| 6 | Ví dụ 01.10, Dữ kiện | "O thật chọn đều trên các ô trống." | "O thật theo $\sigma$ (chọn đều)." |
| 7 | §4, câu hỏi tự kiểm tra 1 | "Chính sách chọn ô 6 ở $q$ và chọn đều trên các ô trống ở mọi thế cờ khác" | "Chính sách chọn ô 6 ở $q$ và theo $\pi_u$ ở mọi thế cờ khác" (chính sách của X; lời giải "đặt xác suất $\tfrac14$ lên mỗi ô trống" vẫn đúng) |
| 8 | Ví dụ 01.12, Dữ kiện | "O đe dọa đường 1–4–7 ở ô 4 và chọn đều trên các ô trống." | "O đe dọa đường 1–4–7 ở ô 4 và chơi theo $\sigma$ (chọn đều)." |
| 9 | Bài tập 01.9 | "O chọn đều trên các ô trống," | "O theo $\sigma$ (chọn đều)," |

Cắt thêm (lặp thuần, không đổi số liệu hay điều kiện):

| Vị trí | Trước | Sau | Lý do |
|---|---|---|---|
| §2.2, bảng quan sát, hàng "Quan sát đầy đủ" | "Tic-tac-toe khi O chọn đều trong các ô trống" | "Tic-tac-toe khi O chọn đều" | cùng cụm, đã nêu đủ ở §1.2 |
| Ví dụ 01.3, Dữ kiện | "Thế cờ $p$: X ở ô 3, 5; O ở ô 2, 7, 8; đến lượt X đi." | "Thế cờ $p$ như Ví dụ 01.1." | lặp nguyên dữ kiện Ví dụ 01.1; dạng "như Ví dụ 01.x" đã dùng ở Ví dụ 01.10 |
| Ví dụ 01.9, "Đổi luật của O" | "Gọi cách chọn của O ở trên, chọn đều trong các ô trống, là luật A." | "Gọi cách chọn $\sigma$ của O ở trên là luật A." | lặp cụm trong cùng khối (Dữ kiện vừa nêu) |
| Ví dụ 01.9, sau bảng hai luật | "Vì $\pi_w$ chọn đều bốn nước ở $p$, dưới luật B $v_{\pi_w}(p)=…$" | "Dưới luật B, $v_{\pi_w}(p)=…$" | lý do đã nêu ở "Kiểm tra lại" cùng khối; phép tính giữ nguyên |
| Ví dụ 01.12, Dữ kiện | "Sau nước đầu tiên, X theo $\pi_u$ như phép tính $v_{\pi_u}(p)$ ở mục 4.2." | "Sau nước đầu tiên, X theo $\pi_u$." | bỏ chỉ dẫn ngược, không mang dữ kiện |

Kiểm lại các chỗ O chơi khác $\sigma$: Nhận xét 01.1 ("Nếu O luôn đánh nước thắng ngay khi có"), câu hỏi tự kiểm tra §1 số 2, luật B ở Ví dụ 01.9, $\hat\sigma$ ở Ví dụ 01.10 và câu hỏi ôn cuối chương 1 đều nêu rõ luật riêng; không sửa. Định nghĩa 01.10 chỉ đổi "trên" → "trong".

**Độ dài** (`note_checks.py`; `main` = cột `prose` của ghi chú sau khi bỏ mục "## Đọc thêm: Khi nào giả thuyết phần thưởng đúng", tức từ dòng tiêu đề đó đến trước "## Hướng dẫn đọc thêm và tài liệu tham khảo"; vùng đó 1 112, không đổi). Trước: `wc -w` 19 396, `prose` 17 146, `main` 16 034. Sau: `wc -w` 19 350, `prose` 17 097, `main` 15 985 (trần GC-RL-4 16 000). Câu khung lặp: 27 cụm; cụm "chọn đều trên các ô trống" không còn, "dữ kiện thế cờ x ở ô o ở ô" 6 → 5.

**Kiểm tra.** `grep -c 'chọn đều trên'` = 0; `git diff --check` sạch. Trình xem (1600×900 và 390×844): 0 `.katex-error`, không tràn ngang, không yêu cầu hỏng; 12 đoạn đã sửa hiển thị đúng. Console có hai thông báo CSP về script nội tuyến, không đến từ ghi chú (ghi chú không có thẻ script trước và sau khi sửa). Ảnh: `/tmp/claude-1000/s/987046995359/scratchpad/trim9/{1600,390}-NN.png`.
