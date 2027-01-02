# Mẫu trang chiếu do tác giả sửa tay

Tệp này ghi các trang tác giả đã sửa tay, mỗi trang gồm bản trước, bản sau và điều rút ra. Yêu cầu của tác giả (2027-01-02, nhật ký yêu cầu thay đổi hàng 100): dùng chính các trang này làm mẫu trong mọi bản giao việc dựng hay sửa deck, gồm người viết storyboard, người viết HTML, biên tập viên, lượt rút chữ và lượt người đọc. Nguyên tắc rút ra: `NGUYEN-TAC-HOC-PHAN.md` NT-RL-24 (mạch 1), NT-RL-21–23.

Cách dùng trong bản giao việc: dẫn đường dẫn tệp này, nêu mục trang cùng loại với trang được giao, và yêu cầu viết theo tinh thần của bản sau (điều rút ra ở cuối mỗi mục). Không chép nguyên cụm từ của mẫu sang bài khác: mỗi bài tự chọn lời cho hợp nội dung (tác giả 2027-01-02: "đừng làm các nguyên tắc cứng nhắc như thế (cố định từ, ngữ)").

---

## Mạch 1, Bài 01 (2027-01-02)

### `L01-1-02` Tiên quyết và quy ước: bỏ cả trang

Tác giả: "quá đột ngột, không cần thiết".

Bản trước:

```
Kỳ vọng: trung bình theo xác suất.
$$\mathbb E[Z]=\sum_z z\,\Pr(Z=z)$$
$Z=1$ khi X thắng, $Z=0$ khi không; $Y=y$: ván đi qua thế cờ đang xét.
$$\mathbb E[Z\mid Y=y]=0\cdot\Pr(Z=0\mid Y=y)+1\cdot\Pr(Z=1\mid Y=y)=\Pr(Z=1\mid Y=y)$$
Ký hiệu: X chọn ở bước $t=0,1,\dots$; O đáp trước bước $t+1$; ô đánh số 1–9 theo hàng.
```

Bản sau: không có trang. Số ô đã ghi trên hình bàn cờ, câu quy ước vào ghi chú diễn giả của `L01-1-06`; chỉ số thời gian vào ghi chú diễn giả của `L01-2-04`; kỳ vọng vào ghi chú diễn giả của `L01-4-06`.

Rút ra: phần mở không chen trang nhắc lại giữa bìa và bài toán; quy ước đặt ở chỗ dùng đầu tiên (NT-RL-24 a).

### `L01-1-03`, `L01-1-04` Mục tiêu học tập: hai trang thành một

Tác giả: "rút thành 1 slide, chỉ nói về việc nắm được các khái niệm sau".

Bản trước (hai trang, chín mục):

```
Sau bài này, sinh viên có thể:
1. Phân ranh giới tác tử và môi trường.
2. Phân biệt phần thưởng với nhãn.
3. Tính lợi tức ngược trên một lượt.
4. Viết chính sách tất định thành một phân phối.
5. Tính giá trị bằng cách liệt kê các diễn biến.
6. Giải thích vì sao mô hình sai có thể gây chọn sai.
7. Mô tả một ứng dụng bằng bốn thành phần.
8. Phát biểu giả thuyết phần thưởng, phân biệt hai dạng thất bại.
9. Ghép mỗi hệ quả của giả thuyết với một phần học phần.
```

Bản sau (một trang):

```
Sau bài này, sinh viên nắm được các khái niệm sau:
• Tác tử và môi trường
• Phần thưởng, lợi tức tích lũy
• Mô hình động lực (dynamics)
• Chính sách và giá trị của chính sách
• Giả thuyết phần thưởng
```

Rút ra: mục tiêu nêu điều sinh viên nắm được, không liệt kê thao tác tính; ít mục, mỗi mục một cụm danh từ. Bài 01 chỉ có khái niệm nên lời dẫn ghi "các khái niệm sau"; bài có cả khái niệm, kết quả, thuật toán thì lời dẫn dừng ở "nắm được:" và mỗi mục mở bằng tên loại (tác giả: "có thể là nắm được khái niệm, nắm được thuật toán, ... chứ không phải mỗi khái niệm"; NT-RL-24 b).

### `L01-1-06` Bài toán quyết định tuần tự: một ván Tic-tac-toe

Tác giả: "phần phi ví dụ bị lặp text và hình; xoá text đi, chuyển hình qua thay thế; đặt tên là phi ví dụ nó lạ lạ, không thuận tai; nói là so sánh với bài toán phân loại ảnh"; "không phải là ảnh sau không đổi → thay thành 'không ảnh hưởng đến nhãn ảnh sau'".

Bản trước:

```
[hình ván cờ, lớp cuối chồng thêm khung "phi ví dụ: phân loại ảnh" ở góc dưới trái]
• Trong một ván, X chọn nhiều nước, xen với nước của O.
• Mỗi nước đổi lựa chọn về sau.
• Hết ván mới biết thắng thua.
[hộp] Phi ví dụ: phân loại ảnh, nơi mỗi ảnh chỉ được chọn nhãn một lần.
   nhãn trong khung: "chọn một lần", "ảnh sau không đổi"
```

Bản sau:

```
[hình ván cờ, không còn khung phân loại ảnh; nhãn dưới bàn "thế cờ", không còn "p"]
• Một ván = chuỗi quyết định-phản ứng
• X chọn nước, O phản ứng
• Mỗi nước đổi lựa chọn về sau.
• Hết ván mới biết thắng thua.
So sánh với bài toán phân loại ảnh
[hình: ảnh 1 → nhãn, ảnh 2 → nhãn; mũi tên gạch chéo]
   nhãn: "chọn một lần", "không ảnh hưởng đến nhãn ảnh sau"
```

Rút ra: chữ và hình không nói cùng một điều; hình so sánh thay chỗ dòng chữ; gọi là "so sánh với …", không "phi ví dụ"; nhãn nói đúng quan hệ (NT-RL-24 c, d, e). Dòng đầu danh sách tác giả sửa qua ba lần: "Một ván = nhiều lần (X chọn nước, O phản ứng)" → "Một ván = chuỗi quyết định-phản ứng" → tách phần trong ngoặc thành dòng riêng. Rút ra thêm: dòng đầu gọi tên cấu trúc (chuỗi quyết định-phản ứng), dòng sau nói ai làm gì; mỗi dòng một ý; ký hiệu chưa giới thiệu không xuất hiện trên nhãn.

### `L01-1-07` Vấn đề trung tâm

Tác giả: "đưa hình ra giữa; thế cờ p → thế cờ; X chưa biết O đáp → X không biết cách O chơi; ví dụ các ván cũ → nhưng có thể thu thập các ván cũ với O"; câu hỏi đổi; "X muốn thắng nhưng chỉ biết cách O đáp qua các ván đã chơi → Bài toán: đưa ra chuỗi quyết định tuần tự nhưng chỉ biết ... (tự điền chỗ ...)".

Bản trước:

```
[hình, lệch trái] nhãn: "X muốn thắng", "thế cờ p", "ví dụ các ván cũ", "kinh nghiệm", "X chưa biết O đáp"
X muốn thắng nhưng chỉ biết cách O đáp qua các ván đã chơi.
[hộp] Câu hỏi: Bài toán của Học tăng cường được mô tả bằng những thành phần nào?
```

Bản sau:

```
[hình, giữa trang] nhãn: "X muốn thắng", "thế cờ", "nhưng có thể thu thập các ván cũ với O", "kinh nghiệm", "X không biết cách O chơi"
Bài toán: đưa ra chuỗi quyết định tuần tự nhưng chỉ biết kết quả qua kinh nghiệm.
[hộp] Câu hỏi: Bài toán ra quyết định tuần tự cần mô tả thế nào?
```

Phần "kết quả qua kinh nghiệm" do điều phối viên điền theo yêu cầu của tác giả.

Rút ra: hình giữa trang; hai nhãn đọc nối thành câu; câu dưới hình phát biểu bài toán chung, không kể lại hình; câu hỏi hỏi về bài toán, không hỏi về tên ngành (NT-RL-24 e, f).

## Mạch 2, Bài 01 (2027-01-02)

### `L01-2-00` Trang tiêu đề mạch

Tác giả: "đề xuất làm gọn các ý trên slide này"; sau đó viết tên mạch và ba cụm khóa.

Bản trước:

```
2. Tác tử, môi trường và tín hiệu học
• ranh giới tác tử–môi trường theo quyền điều khiển
• vòng tương tác giữa tác tử và môi trường
• trạng thái khác quan sát khi quan sát một phần
• phần thưởng như phản hồi đánh giá
• khác biệt giữa Học tăng cường và học có giám sát
```

Bản sau:

```
2. Tác tử và Môi trường
• quan hệ tác tử - môi trường
• trạng thái và quan sát
• phần thưởng và nhãn
```

Rút ra: cụm khóa chỉ gọi tên, phần giải thích ("theo quyền điều khiển", "khi quan sát một phần") vào ghi chú diễn giả; mỗi cụm khóa ứng với một cụm trang của mạch; tên mạch ngắn, gọi đúng hai đối tượng chính.

### `L01-2-01` Trang mở cụm khái niệm đầu mạch

Tác giả: "slide này kiểu văn nói → cần chuyển văn phong học thuật".

Bản trước:

```
Ai chọn nước ở thế cờ p
Ở p, X chọn nước, rồi mới thấy O trả lời.
[hình: khối tác tử · X, mũi tên hành động, khối môi trường có bàn cờ]
Trực quan. Tác tử chỉ đổi được nước mình chọn; nước O đến từ bên ngoài.
```

Bản sau:

```
Quyền quyết định
[hình, bước 1: mũi tên hành động, "X đi ô 4", X hiện ở ô 4]
[hình, bước 2: mũi tên ngược về tác tử, "phản hồi", "O đi ô 1", ô 1 tô nền]
Nhận xét.
• Kết quả của một lượt phụ thuộc vào quyết định của X và phản hồi của O.
• X chỉ kiểm soát phần quyết định của mình.
```

Rút ra: tiêu đề là danh từ gọi tên khái niệm, không là câu hỏi; câu dùng từ học thuật ("quyết định", "phản hồi", "kiểm soát") thay lời nói ("chọn", "rồi mới thấy", "trả lời", "đến từ bên ngoài"); tên chung đi trước, tên trong ví dụ ghi trong ngoặc ("phản hồi (nước đi)"); câu nhận xét nói quan hệ giữa các thành phần, không kể lại hình; "Tại mỗi thế cờ" thay cho ký hiệu chưa giới thiệu. Bản trung gian có câu "Tại mỗi thế cờ, X quyết định nước đi, sau đó nhận phản hồi (nước đi) của O."; tác giả bỏ câu này và yêu cầu hình hiện dần hành động rồi phản hồi: điều hình kể được thì hình kể, chữ chỉ giữ nhận xét; nhận xét tách thành hai ý, mỗi ý một dòng.

### `L01-2-02` Trang định nghĩa khái niệm

Tác giả: "cần có mô tả hình thức hoá các khái niệm như quan sát, hành động"; chọn phương án có bảng, câu cuối "Tác tử chỉ gồm phần điều khiển được".

Bản trước:

```
Tác tử
Định nghĩa. Tác tử (agent): bên nhận quan sát và chọn hành động (action) hợp lệ.
• ra quyết định: X cần quy tắc chọn ô trống;
• chỉ gồm phần điều khiển được: O nằm ngoài X.
```

Bản sau:

```
Tác tử
Định nghĩa. Tác tử (agent) là bên ra quyết định: tại mỗi bước t = 0, 1, 2, …, tác tử nhận quan sát (observation) O_t rồi chọn một hành động (action) hợp lệ A_t.
[bảng] Ký hiệu | Ở Tic-tac-toe
   t   | số nước X đã đi
   O_t | bàn cờ khi đến phiên X
   A_t | một ô trống, như ô 4 trong {1, 4, 6, 9}
Tác tử chỉ gồm phần điều khiển được.
```

Rút ra: định nghĩa là câu đầy đủ "X là …", không là mẩu "X: …"; khái niệm trong định nghĩa có ký hiệu và chỉ số thời gian ngay từ đầu; mỗi ký hiệu có một dòng đối chiếu với ví dụ đang chạy, số trong ví dụ khớp với trang trước; tính chất đứng riêng thành câu ngắn, lời giải thích của tính chất vào ghi chú diễn giả; ký hiệu cần khái niệm chưa có (ở đây tập hành động hợp lệ theo trạng thái) để sau.

### `L01-2-03` Trang ví dụ của khái niệm

Tác giả: "X chọn ô / O chọn nước → không đồng nhất (ô hay nước)"; chọn tiêu đề "Ranh giới giữa tác tử và môi trường".

Bản trước:

```
Tác tử: ví dụ và phi ví dụ
[bảng] Tác tử | Môi trường | Lý do
   X chọn ô           | O chọn nước       | X không chọn thay O
   chương trình robot | bánh xe, cảm biến | chương trình chỉ ra lệnh
[hình thân robot]
```

Bản sau:

```
Ranh giới giữa tác tử và môi trường
[bảng] Tác tử | Môi trường | Lý do
   người chơi X       | người chơi O, bàn cờ | X không chọn nước thay O
   chương trình robot | bánh xe, cảm biến    | chương trình chỉ ra lệnh
[hình thân robot]
```

Rút ra: các hàng của một bảng viết cùng một kiểu (ở đây cột tác tử, môi trường gọi tên đối tượng); một khái niệm dùng một từ trong cả trang ("nước", không lẫn "ô"); tiêu đề nói điều trang chỉ ra (ranh giới), không gọi tên loại trang ("ví dụ và phi ví dụ").

### `L01-2-04` Trang định nghĩa có hình hiện dần

Tác giả: "chưa có khái niệm phần thưởng"; chọn giới thiệu phần thưởng trong định nghĩa môi trường; "không cần bảng ví dụ (có hình rồi)"; "bỏ trục thời gian"; "định nghĩa tách thành hai câu đứng hai dòng"; "khi hiện O_t+1 R_t+1 trên hình thì mới hiện đoạn 2, sau đó hiện đoạn về vòng tương tác"; "đẩy hình lên cao, đưa đoạn 3 ra giữa".

Bản sau:

```
Môi trường và vòng tương tác
[hình, canh trên: hai khối cùng cỡ, X lớn trong khối tác tử; hiện dần O_t → A_t → O_{t+1}, R_{t+1} (cùng màu cam)]   Định nghĩa. Môi trường (environment) là mọi thứ nằm ngoài tác tử.
                                                                                                                   [cùng bước với O_{t+1}, R_{t+1}] Sau mỗi hành động A_t, môi trường trả về theo luật của nó quan sát mới O_{t+1} và một số thực R_{t+1}, gọi là phần thưởng (reward).
[giữa trang, bước cuối] O_0, A_0, R_1, O_1, A_1, R_2, …
Quá trình này gọi là vòng tương tác (interaction loop) giữa tác tử và môi trường.
```

Rút ra: khái niệm nào dùng trên trang thì được giới thiệu trên trang đó, ít nhất bằng một mệnh đề "gọi là …"; câu hiện cùng lúc với phần hình nó nói tới; hình đã chỉ rõ thì không thêm bảng ví dụ; phần tổng kết của trang (dãy, tên gọi) đứng riêng, căn giữa, hiện sau cùng; hình không mang chi tiết lặp lại công thức (trục thời gian); hai thứ cùng được trả về thì cùng màu.

### `L01-2-05` Trang ví dụ tính tay

Tác giả: "đề xuất điều chỉnh slide này"; chọn phương án hình gọn, dãy thành bảng.

Bản trước: hình chín nhãn ("X thấy cả bàn", "phản hồi · O chọn đều (σ)", "X chưa biết luật O", "lần chọn đầu/sau", ngoặc "X 4, O 1"); "Phần thưởng: 1 khi X vừa thắng, 0 nếu không."; hai công thức ngoặc dưới ở hai mép trang; "q: thế cờ sau X 4, O 1."; "Kết luận: dãy dừng sau R_2 vì ván kết thúc."

Bản sau:

```
Ví dụ: dãy tương tác của một ván
[hình: thế cờ p → (X đi ô 4; R_1 = 0; O đi ô 1) → thế cờ q → (X đi ô 6; R_2 = 1) → X thắng]
Phần thưởng bằng 1 khi X vừa thắng và bằng 0 trong mọi trường hợp khác.
[bảng, từng hàng hiện theo mũi tên] t | O_t | A_t | R_{t+1}:  0 | p | 4 | 0;  1 | q | 6 | 1
Ván kết thúc sau R_2, nên dãy tương tác dừng ở đó.
```

Rút ra: hình ví dụ chỉ mang điều trang đang tính, ý của trang khác về trang đó; ký hiệu chưa giới thiệu không lên hình; dãy nhiều bước viết thành bảng một hàng mỗi bước, hiện cùng phần hình tương ứng; tên đối tượng đã ghi trên hình thì không định nghĩa lại bằng chữ; kết luận là câu có quan hệ nhân quả, không là nhãn "Kết luận:".

### `L01-2-06` Trang định nghĩa một cặp khái niệm liên quan

Tác giả (2027-01-03, sửa bản tự động đêm trước): "Nên chia thành 3: Trạng thái (state) S_t là toàn bộ thông tin của môi trường / Quan sát O_t là phần thông tin về trạng thái mà tác tử nhận được / Khi môi trường nhận hành động A_t, ..."; "Định nghĩa. → bỏ chữ này đi".

Bản trước:

```
Định nghĩa. Trạng thái (state) S_t là thông tin mà luật của môi trường dùng cùng A_t để sinh R_{t+1} và S_{t+1}.
Quan sát O_t là phần thông tin về trạng thái mà tác tử nhận được.
```

Bản sau:

```
Trạng thái (state) S_t là toàn bộ thông tin của môi trường tại bước t.
Quan sát O_t là phần thông tin về trạng thái mà tác tử nhận được.
Khi nhận hành động A_t, môi trường chuyển sang trạng thái S_{t+1} và tạo phần thưởng R_{t+1}.
Tác tử chỉ quan sát được O_{t+1} và R_{t+1}.
```

(Bản trung gian, tác giả thay câu 3: "Khi môi trường nhận hành động A_t, luật chỉ cần thêm S_t để sinh R_{t+1} và S_{t+1}." Hình robot và hai câu quan sát đầy đủ, một phần chuyển sang trang riêng `L01-2-06b`.)

Rút ra: câu định nghĩa nói đối tượng là gì bằng hình ảnh dễ nắm; vai trò của nó trong luật của môi trường tách thành câu riêng, mở bằng tình huống ("Khi …"); trang đã rõ là trang khái niệm thì không cần nhãn "Định nghĩa."; câu nói tác tử thấy gì tách khỏi câu nói môi trường làm gì, khớp vòng tương tác của `L01-2-04`.

### `L01-2-07` Trang phân loại bằng bảng hình thức hóa

Tác giả (2027-01-03): "các ô nên hiện dần ra (animation); tiêu đề: Phân loại môi trường; nên ghi hình thức hoá: ví dụ: ô luật tất định và quan sát đầy đủ: ghi O_t = S_t, S_t+1, R_t+1 = f(S_t, A_t); chuyển ví dụ vào ghi chú của slide".

Bản trước: tiêu đề "Hai cách phân loại môi trường"; hình lưới 2×2, mỗi ô một ví dụ vẽ (robot, Tic-tac-toe) kèm nhãn; "Nhận xét." hai hệ quả.

Bản sau:

```
Phân loại môi trường
[bảng, bốn ô hiện lần lượt]
                   luật tất định                        luật ngẫu nhiên
quan sát đầy đủ    O_t = S_t; (S_{t+1}, R_{t+1}) = f(S_t, A_t)    O_t = S_t; (S_{t+1}, R_{t+1}) ~ P(· | S_t, A_t)
quan sát một phần  O_t = h(S_t); … = f(S_t, A_t)                  O_t = h(S_t); … ~ P(· | S_t, A_t)
Ký hiệu: f là một hàm, P là một phân phối xác suất. h có thể cho cùng quan sát ở hai trạng thái khác nhau.
```

Rút ra: một phân loại được viết bằng công thức của từng lớp, không bằng hình ví dụ; ví dụ cụ thể cho từng ô nằm ở ghi chú diễn giả; ô bảng hiện lần lượt để giảng từng trường hợp; tiêu đề gọi tên việc trang làm, ngắn nhất có thể.

### `L01-2-08` Trang so sánh hai loại phản hồi

Tác giả (2027-01-03): "lại có thế cờ p ở đây"; "nên lấy ví dụ với nước đi của X, thay vì O"; "bỏ chữ thế cờ p → thế cờ"; sau đó nêu NT-RL-26 ("nội dung một trang slide phải đầy đủ để hiểu").

Bản trước: hình hai bàn cờ, mũi tên lục "O đi ô 1" tới $R_1=0$; "Nhãn chỉ ra nước đúng ở thế cờ $p$, bất kể X đã đi nước nào."

Bản sau:

```
Phần thưởng và nhãn
[hình: bàn trái, ô 9 tô vàng, "nhãn: nước đúng là ô 9"; bàn phải, "X đi ô 4" → R_1 = 0 "phần thưởng", "?: nước X chưa thử"]
Nhận xét.
• Nhãn chỉ ra nước đúng ở thế cờ, bất kể X đã đi nước nào.
• Phần thưởng chỉ đánh giá nước X đã đi, không so sánh với các nước khác.
```

Rút ra: ví dụ của khái niệm gắn với hành động của tác tử; tên riêng đặt ở trang khác (thế cờ $p$) không dùng khi trang tự vẽ đối tượng; mỗi trang tự đủ để hiểu (NT-RL-26).

### `L01-2-10` Trang so sánh bằng bảng có hình

Tác giả (2027-01-03): "hình cây tương ứng với 2 dòng cuối của bảng (có thể đưa bảng hiện cùng dòng thứ 3)"; câu "Vì phần thưởng có thể đến trễ…" "đã đúng thứ tự vì nó như 1 câu tổng kết của slide về hệ quả của các ý trong bảng".

Bản sau (thứ tự hiện): hàng "tín hiệu học" → "thời điểm phản hồi" → "quan hệ giữa các mẫu" cùng hình cây "X luôn đi ô 1 … không bao giờ gặp" → "dữ liệu về sau" → câu hệ quả "Vì phần thưởng có thể đến trễ, đánh giá một nước phải xét mọi phần thưởng từ sau nước đó tới hết ván."

Rút ra: hình minh họa hiện cùng hàng bảng đầu tiên nó ứng với; câu tổng kết nêu hệ quả của cả bảng đứng cuối trang và hiện sau cùng, dù nó gần với một hàng cụ thể.

### `L01-3-02` Trang tính chất có thêm một khái niệm phụ

Tác giả (2027-01-03): câu mở "Phần thưởng $R_{t+1}$ mà môi trường trả về sau hành động $A_t$ có ba tính chất:" → bỏ "mà môi trường trả về" "vì việc này đã nói rồi"; tính chất đầu "là một số thực (có thể âm, dương hoặc bằng 0)"; sau tính chất "do bài toán quy định, tác tử không đổi được" thêm khái niệm định hình phần thưởng; giả thiết chặn viết $\lvert R_t\rvert\le R_{\max}$.

Bản trước (đoạn định hình, do biên tập viên viết):

```
Người đặt bài toán có thể thưởng thêm cho bước tiến gần đích để tác tử học nhanh hơn.
Cách làm này gọi là định hình phần thưởng (reward shaping).
Phần thưởng thêm vào có thể làm đổi hành vi tốt nhất.
```

Bản sau (tác giả: "đoạn này dài quá"):

```
Định hình phần thưởng (reward shaping):
• Người đặt bài toán có thể thưởng/phạt thêm cho bước tiến gần/xa đích.
• Phần thưởng mới có thể thay đổi hành vi tốt nhất.
```

Rút ra: khái niệm phụ đặt tên ở nhãn đầu khối, các ý là gạch đầu dòng, không cần câu "Cách làm này gọi là …"; mục đích (học nhanh hơn) để ghi chú diễn giả; câu mở không nhắc lại điều trang trước đã nói (ai trả phần thưởng).

### `L01-3-08` Trang kết quả có ví dụ thế số

Tác giả (2027-01-03), về bản có hình ví dụ ở đầu trang, giả thiết và cận ở giữa: "đẩy phần này lên trên, ví dụ cho xuống dưới".

Bản sau (thứ tự từ trên xuống): "Giả thiết: mỗi phiên có $T\le L$ hành động và $\lvert R_k\rvert\le R_{\max}$ ở mọi bước." → cận $\lvert G_t\rvert\le\sum\lvert R_k\rvert\le(T-t)R_{\max}\le L R_{\max}$ cạnh "Chứng minh." → hàng ví dụ: hình ván cờ cùng dòng thế số $\lvert G_0\rvert\le 2\cdot1\le5\cdot1$; hình robot kẹt ở mép cùng "Lưu ý:".

Rút ra: trên trang kết quả, phát biểu (giả thiết, kết quả, chứng minh) đứng đầu trang; hình và dòng thế số của ví dụ đứng dưới, hiện sau.

### `L01-3-07b` Trang ví dụ tính tay có bảng và hình mở lớp

Tác giả (2027-01-03): "thêm hình nhỏ, mở ra dần theo hiển thị dòng của bảng".

Bản sau: hai câu dữ kiện (đường đi và $T=4$; luật −0,1 mỗi lần di chuyển, +1 khi hút được rác); bên trái hình dãy bốn ô với mốc $t=0,\dots,4$ và $G_4=0$, bên phải bảng $t \mid R_{t+1} \mid G_t=R_{t+1}+G_{t+1}$; mỗi lần bấm hiện một hàng (tính lùi: $t=3,2,1,0$) và hình mở cùng lúc mũi tên của bước đó, phần thưởng và $G_t$, tô phần mới; cuối trang dòng kiểm "Cộng trực tiếp theo định nghĩa cho cùng kết quả: $G_0=3\cdot(-0{,}1)+1=0{,}7$."

Rút ra: ví dụ tính tay có hình nhỏ của ví dụ đang chạy, hình và bảng đi cùng một nhịp bấm; trang khép bằng phép kiểm theo đường khác.
