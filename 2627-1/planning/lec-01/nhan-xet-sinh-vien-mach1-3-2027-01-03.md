# Nhận xét vai sinh viên: mạch 1–3, Bài 01 (2027-01-03)

Vai: sinh viên năm ba ngành CNTT, đã học xác suất và nhập môn học máy, chưa học Học tăng cường. Nguồn nhận xét: ảnh chụp từng lần bấm ở 1600×900 (`Reveal.slide(h,v,f)`, không chuyển cảnh), mặt trang trong HTML hiện tại; ghi chú người giảng chỉ dùng để kiểm tra phần thiếu trên mặt trang. So sánh với bản `HEAD` (d1530f9) qua HTML.

## Kết luận chung

- Bản đồng biên tập dễ đọc hơn rõ rệt: câu trên mặt trang giờ là câu đầy đủ, đọc to được. Bản cũ có những mảnh như "ra quyết định: X cần quy tắc chọn ô trống;" hay "tín hiệu | nhãn | thưởng | tìm nước tốt", bản mới đã bỏ.
- Thuật ngữ thống nhất hơn: "bước", "phiên" thay cho "chuyển", "lượt", và các tiêu đề nêu đúng khái niệm ("Tác tử", "Lợi tức", "Tính chất của phần thưởng").
- Ví dụ tính lùi lợi tức của robot (#/3/9) là trang tôi tự tính lại được trọn vẹn, tốt hơn bảng Tic-tac-toe cũ, nơi mọi phần thưởng giữa ván đều bằng 0.
- Chỗ tôi bị lạc nhiều nhất là bảng phân loại môi trường (#/2/9). Bảng chỉ còn công thức, mất các ví dụ robot và Tic-tac-toe mà hình cũ có, nên tôi không biết ô nào ứng với môi trường nào.
- Có ba chỗ tôi thấy như mâu thuẫn:
  - "điểm cả ván không phải phần thưởng" (#/3/4), trong khi thắng ván thì nhận 1 ở bước cuối (#/3/2);
  - chữ O vừa là người chơi O vừa là quan sát $O_t$ (#/2/6);
  - ví dụ cận trên dùng đồng thời $T\le 2$ và $L=5$ (#/3/10).
- Câu hỏi trung tâm (#/1/5) mơ hồ hơn bản cũ: "cần mô tả thế nào?" không cho tôi biết câu trả lời phải là gì.
- **Mạch 1: dễ hiểu hơn trước.** Bỏ trang kỳ vọng có điều kiện (chưa dùng ở đây), mục tiêu gọn trong một trang, trang Tic-tac-toe thêm hình so sánh với phân loại ảnh. Trừ một điểm: câu hỏi trung tâm kém rõ hơn.
- **Mạch 2: dễ hiểu hơn trước.** Định nghĩa tác tử có bảng ký hiệu gắn với Tic-tac-toe. Trạng thái và quan sát tách thành hai trang. "Phần thưởng và nhãn" tách khỏi "Tín hiệu học". Bảng so sánh với học có giám sát chỉ còn hai cột, dễ đọc. Riêng #/2/9 khó hơn trước, và #/2/7 là trang chữ thuần, không có ví dụ.
- **Mạch 3: dễ hiểu hơn trước.** Bảng "Nhận dạng phần thưởng" có cột có/không và lý do. Câu hỏi về $G_2$ thành trang riêng, không lẫn với ví dụ. Chứng minh hệ thức truy hồi tách số hạng đầu, dễ theo. Còn #/3/10 quá tải, và #/3/4 có mâu thuẫn bề ngoài nêu trên.

## Bảng nhận xét

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | Phân loại môi trường, #/2/9 (L01-2-07) | Bốn ô chỉ có công thức $f,h,P,Q$; tôi không biết môi trường nào thuộc ô nào, và không thấy phân loại để làm gì. Bản cũ có hình với robot và Tic-tac-toe trong từng ô. | Lần bấm 1–4: mỗi ô hiện một cụm công thức; cả trang không có chữ "robot" hay "Tic-tac-toe". Ví dụ cho bốn ô chỉ có trong ghi chú người giảng. | Thêm dưới công thức mỗi ô một nhãn ví dụ, đúng như ghi chú đã có: "robot thấy cả dãy", "Tic-tac-toe, O chọn ngẫu nhiên", "robot chỉ thấy ô đang đứng", "robot chỉ thấy ô đang đứng, lệnh có khi trượt". |
| trung bình | Ví dụ: dãy tương tác của một ván, #/2/6 (L01-2-05); cũng #/2/3, #/2/5 | Chữ O vừa là người chơi O vừa là quan sát $O_t$. Trong bảng, cột $O_t$ đứng ngay cạnh nhãn "O đi ô 1" của hình. Tôi không rõ nước của O nằm ở đâu trong dãy $O_0,A_0,R_1,\dots$. | Lần bấm 1: hình ghi "O đi ô 1" dưới ô $R_1=0$; bảng có cột $O_t$ nhưng không có cột cho nước của O. | Thêm một dòng trên mặt trang: "Nước của người chơi O nằm trong quan sát mới $O_1=q$." Có thể đặt thành "Lưu ý:" ở #/2/3, lần đầu $O_t$ xuất hiện. |
| trung bình | Nhận dạng phần thưởng, #/3/4 (L01-3-03) | "Điểm cả ván, ghi một lần" bị xếp là không phải phần thưởng, nhưng hai trang trước, thắng ván được ghi bằng phần thưởng 1 ở bước cuối. Tôi thấy hai điều này trái nhau. | Lần bấm 2: dòng "điểm cả ván, ghi một lần – không – không gắn với một bước"; ở #/3/2 bảng ghi "X thắng → 1". | Sửa lý do: "không gắn với bước nào; Tic-tac-toe gán kết quả vào bước cuối". |
| trung bình | Tính chất của phần thưởng, #/3/3 (L01-3-02) | Khối định hình phần thưởng có hai chữ tôi chưa có: "đích" (Tic-tac-toe không có đích) và "hành vi tốt nhất" (chưa định nghĩa). Đọc lần đầu, tôi tưởng câu này trái với "tác tử không đổi được" ngay trên. Hai dấu "/" đọc to khó. | Lần bấm 1: "thưởng/phạt thêm cho bước tiến gần/xa đích"; "Phần thưởng mới có thể thay đổi hành vi tốt nhất." | Giữ độ ngắn tác giả đã chọn, chỉ đổi chữ: "thưởng hoặc phạt thêm khi robot tiến về phía rác hoặc ra xa rác"; "có thể làm đổi cách chọn hành động tốt nhất". |
| trung bình | Vấn đề trung tâm, #/1/5 (L01-1-07) | Câu hỏi "cần mô tả thế nào?" không cho tôi biết câu trả lời có dạng gì. Tên bài toán cũng khác giữa hai trang: "quyết định tuần tự" ở #/1/4, "ra quyết định tuần tự" ở đây. | Mặt trang: "Câu hỏi: Bài toán ra quyết định tuần tự cần mô tả thế nào?" Bản cũ hỏi "được mô tả bằng những thành phần nào?" | "Câu hỏi: Bài toán quyết định tuần tự được mô tả bằng những thành phần nào?" |
| trung bình | Mục tiêu học tập, #/1/2 (L01-1-03) | "Mô hình động lực (dynamics)" gộp hai thứ mà #/2/7 và mạch 4 tách ra: "động lực" là luật của môi trường, "mô hình" là bản dự báo của tác tử. Đến mạch 4, tôi sẽ nhầm hai thứ này. | Dòng 3 của danh sách; #/2/7 viết "Luật chuyển trạng thái và sinh phần thưởng được gọi là động lực (dynamics)". | Đổi thành "Động lực (dynamics) và mô hình". |
| trung bình | Trạng thái và quan sát, #/2/7 (L01-2-06) | Trang chỉ có chữ: năm câu, ba khái niệm (trạng thái, quan sát nhắc lại, động lực) và không có ví dụ. Tôi không biết $S_t$ ở Tic-tac-toe là gì. | Một lần hiện: năm đoạn văn, không có hình và không có dòng Tic-tac-toe. Câu "ở Tic-tac-toe, trạng thái là thế cờ đến lượt X" chỉ có trong ghi chú. | Thêm một dòng: "Ở Tic-tac-toe, $S_t$ là thế cờ đến lượt X; động lực gồm luật cờ và cách O chọn nước." |
| trung bình | Tín hiệu học, #/2/11 (L01-2-09), và Bài tập: nhận dạng tín hiệu học, #/2/15 (L01-2-13) | Câu (b) của bài tập yêu cầu nêu tín hiệu học của học không giám sát, nhưng hình chỉ ghi "không có nhãn". Tôi không biết trả lời "không có tín hiệu học" hay "độ giống". | #/2/11, lần bấm 1: dưới khối "Không giám sát" ghi "không có nhãn", trong khối ghi "nhóm theo độ giống". | Đổi nhãn dưới khối thành "không có tín hiệu học". Bản cũ đã ghi như vậy. |
| trung bình | Cận trên của lợi tức, #/3/10 (L01-3-08) | Ví dụ dùng cùng lúc $T\le 2$ ("từ thế cờ này") và $L=5$ ("X tối đa 5 nước"). Phiên bắt đầu từ thế cờ này, nên tôi không hiểu sao $L$ lại là 5. Trang còn có bảy phần tử: giả thiết, chuỗi bất đẳng thức, chứng minh, hình cờ, dòng thế số, hình robot, "Lưu ý:". | Lần bấm 2–3: nhãn "từ thế cờ này: T ≤ 2" và "X tối đa 5 nước: L = 5" trên cùng hình. | Sửa nhãn thành "L = 5: cả ván từ bàn trống". Đề xuất cấu trúc ở mục dưới. |
| nhẹ | Hệ thức truy hồi của lợi tức, #/3/8 (L01-3-07) | Chú giải "(1) phần thưởng của bước kế tiếp" có thể đọc thành bước từ $t+1$ sang $t+2$. #/3/6 viết "(1) phần thưởng ngay sau bước $t$". | Lần bấm 0: dòng chú giải dưới công thức. | Dùng đúng chữ của #/3/6: "(1) phần thưởng ngay sau bước $t$". |
| nhẹ | Phiên và phần thưởng trễ, #/3/5 (L01-3-04) | Khung nét đứt bao hai ô $R_1=0$ không có nhãn. Ý "cùng nhận 0 nhưng kết quả khác" chỉ có trong lời giảng; tiêu đề cũ "Hai nước cùng nhận 0, kết quả khác nhau" có nói ý này. | Lần bấm 0–1: khung nét đứt, không có chữ. | Thêm nhãn "cùng $R_1=0$" cạnh khung nét đứt. |
| nhẹ | Bài toán quyết định tuần tự: một ván Tic-tac-toe, #/1/4 (L01-1-06) | Các nhãn "O thắng: 0", "X thắng: 1" dùng số 0 và 1 khi tôi chưa biết phần thưởng. Tôi không biết 0 và 1 là gì. Ở lần bấm 0, bàn cờ nhỏ nằm sát lề trái, phần còn lại của trang trống. | Lần bấm 3–4: nhãn màu lục "O thắng: 0", nhãn màu gạch "X thắng: 1". | Bỏ ": 0" và ": 1" ở trang này. Số 0, 1 xuất hiện lần đầu ở #/2/6, có câu giải thích. |
| nhẹ | Ranh giới giữa tác tử và môi trường, #/2/4 (L01-2-03) | Lý do "chương trình chỉ ra lệnh" chưa nói vì sao bánh xe thuộc môi trường. Robot xuất hiện ở đây trước khi dãy bốn ô được giới thiệu (#/2/8). | Bảng, dòng 2: "chương trình robot – bánh xe, cảm biến – chương trình chỉ ra lệnh". | "chương trình chỉ ra lệnh, không quyết định bánh xe quay hay cảm biến báo gì". |
| nhẹ | So sánh: Học tăng cường và học có giám sát, #/2/12 (L01-2-10) | Hình "X luôn đi ô 1 → không bao giờ gặp" hiện cùng dòng "quan hệ giữa các mẫu", nhưng minh họa dòng "dữ liệu về sau do hành động quyết định". | Lần bấm 2: hình hiện cùng dòng 3 của bảng. | Cho hình hiện ở lần bấm 3 (`data-fragment-index="3"`). |
| nhẹ | Quan sát đầy đủ và quan sát một phần, #/2/8 (L01-2-06b) | Lần bấm 0 chỉ có tiêu đề, trang trắng. | Ảnh lần bấm 0: chỉ có tiêu đề. | Cho bàn cờ và câu "Khi $O_t=S_t$…" hiện ngay khi vào trang, robot ở lần bấm 1. |
| nhẹ | Môi trường và vòng tương tác, #/2/5 (L01-2-04) | Ở lần bấm 3, nhãn $O_t$ trên mũi tên quan sát đổi thành $O_{t+1}$. $O_t$ biến mất, và tôi phải tự đoán đây là vòng kế tiếp. | Lần bấm 1: "quan sát $O_t$"; lần bấm 3: cùng mũi tên ghi "$O_{t+1}$". | Giữ nhãn $O_t$ ở mũi tên đầu và thêm mũi tên $O_{t+1}$ riêng; hoặc ghi "$O_{t+1}$ (vòng sau)". |
| nhẹ | So sánh: phần thưởng và lợi tức, #/3/11 (L01-3-09) | "trò Atari, khi đánh giá" khó hiểu: tôi không biết "khi đánh giá" là gì. Cột "Phần thưởng" hẹp nên tiêu đề xuống dòng. | Bảng, dòng 1. | Bỏ "khi đánh giá", hoặc viết "trò Atari (điểm trên màn hình)". |
| nhẹ | Tác tử, #/2/3 (L01-2-02) | "như ô 4 trong $\{1,4,6,9\}$" đòi tôi nhớ bàn cờ của #/1/4. Bàn cờ ở #/2/2 không có số ô. | Bảng ký hiệu, dòng $A_t$. | Thêm số ô trống vào bàn cờ ở #/2/2, hoặc viết "một ô trống của thế cờ hiện tại, như ô 4". |
| nhẹ | Nội dung, #/1/3 (L01-1-05) | "đánh giá cả phiên" dùng chữ "phiên" trước khi định nghĩa (#/3/5). | Khối 3 của sơ đồ. | "đánh giá cả ván". |
| nhẹ | Câu hỏi: lợi tức ở cuối phiên, #/3/7 (L01-3-06) | Ở lần bấm 0, dải phải là một trục trống chưa có nghĩa. "mốc" là chữ mới, các trang trước dùng "bước". | Ảnh lần bấm 0. | Cho dải phải hiện cùng lời giải; "lợi tức từ mỗi bước". |
| nhẹ | Câu hỏi: ranh giới giữa tác tử và môi trường, #/2/14 (L01-2-12) | Tiêu đề bị đẩy sát mép trên, gạch đầu dòng cuối của lời giải sát chân trang. | Ảnh lần bấm 1: tiêu đề ở y ≈ 60; dòng cuối ở y ≈ 826, chân trang ở y ≈ 870. | Thu hình robot nhỏ lại, hoặc gộp hai gạch đầu dòng của lời giải thành một câu. |
| nhẹ | Tiêu đề mạch 2, #/2/1 (L01-2-00) | "Tác tử và Môi trường" viết hoa chữ M, các trang khác viết thường. | Mặt trang. | "Tác tử và môi trường". |

## Kiểm tra ví dụ và câu hỏi (NT23)

- Dãy tương tác (#/2/6): thế cờ $q$ = $p$ sau X 4, O 1, gồm X ở 3, 4, 5 và O ở 1, 2, 7, 8. X đi 6 thì thắng theo hàng 4–5–6, nên $R_2=1$. Tôi tính lại được.
- Nhánh ở #/1/4: sau X 4, nếu O đi 9 thì O có hàng 7–8–9 và thắng; nếu O đi 1 thì X còn ô 6, 9. Đúng.
- Tính lùi lợi tức của robot (#/3/9): $G_4=0$, $G_3=1+0=1$, $G_2=-0{,}1+1=0{,}9$, $G_1=0{,}8$, $G_0=0{,}7$. Cộng trực tiếp: $3\cdot(-0{,}1)+1=0{,}7$. Mỗi hàng một phép cộng, có đủ công thức trên trang. Tôi tự tính lại được.
- Câu hỏi về $G_2$ (#/3/7): trả lời được từ $G_T=0$ trong định nghĩa ở #/3/6.
- Cận trên (#/3/10): $|G_0|=|0+1|\le 2\cdot 1\le 5\cdot 1$ đúng, nhưng tôi vướng chỗ $L=5$ (xem bảng).
- Cây ở #/3/11: nhánh O 6 dẫn tới X 9 chặn, O 1 chặn, bàn kín, hòa, $G_0=0$. Đúng.
- Bài tập #/3/12: $G_4=0$, $G_3=1$, $G_2=1$, $G_1=0$, $G_0=0$. Câu (b): $t=0,1$, vì hai lợi tức này còn chứa $R_2=-1$. Làm được từ những gì đã thấy.
- Câu hỏi ranh giới (#/2/14): trả lời được từ "Tác tử chỉ gồm phần điều khiển được" (#/2/3) và bảng ở #/2/4.
- Bài tập tín hiệu học (#/2/15): câu (b) chưa trả lời chắc được (xem bảng).

## Tôi tự giải thích lại

Mạch 1

- #/1/4 Bài toán quyết định tuần tự: Trong một ván cờ, X chọn nhiều nước xen với nước của O, mỗi nước đổi các lựa chọn về sau, và phải hết ván mới biết thắng thua; phân loại ảnh thì khác, mỗi ảnh chọn nhãn một lần và không ảnh hưởng ảnh sau.
- #/1/5 Vấn đề trung tâm: X không biết O chơi thế nào, chỉ học được từ các ván đã chơi, và bài học hỏi ta cần những thành phần nào để mô tả bài toán đó.

Mạch 2

- #/2/2 Quyền quyết định: X chọn nước đi, O phản hồi, và kết quả ván phụ thuộc cả hai, nhưng X chỉ kiểm soát được nước của mình.
- #/2/3 Tác tử: Tác tử là bên ở mỗi bước $t$ nhận quan sát $O_t$ rồi chọn hành động $A_t$; ở Tic-tac-toe, $O_t$ là bàn cờ và $A_t$ là một ô trống.
- #/2/4 Ranh giới giữa tác tử và môi trường: Tác tử chỉ gồm phần ra quyết định, nên O và bàn cờ, hay bánh xe và cảm biến của robot, đều thuộc môi trường.
- #/2/5 Môi trường và vòng tương tác: Môi trường là mọi thứ ngoài tác tử; sau mỗi hành động, nó trả về quan sát mới và một số gọi là phần thưởng, lặp lại thành dãy $O_0,A_0,R_1,O_1,\dots$.
- #/2/6 Ví dụ dãy tương tác: Ván X 4, O 1, X 6 ghi thành hai hàng $(p,4,0)$ và $(q,6,1)$, rồi dừng vì ván kết thúc.
- #/2/7 Trạng thái và quan sát: Trạng thái là toàn bộ thông tin của môi trường, quan sát là phần tác tử nhận được, và luật chuyển trạng thái kèm phần thưởng gọi là động lực.
- #/2/8 Quan sát đầy đủ và một phần: X thấy cả bàn cờ nên quan sát đầy đủ; robot chỉ biết ô đang đứng sạch hay bẩn nên ô 1, 2, 3 trông như nhau, tức quan sát một phần.
- #/2/9 Phân loại môi trường: Môi trường chia theo hai trục, luật tất định hay ngẫu nhiên và quan sát đầy đủ hay một phần. Tôi không nói được ví dụ cho từng ô.
- #/2/10 Phần thưởng và nhãn: Nhãn chỉ thẳng nước đúng bất kể X đã đi gì, còn phần thưởng chỉ chấm nước X đã đi và không nói nước khác tốt hơn.
- #/2/11 Tín hiệu học: Ba dạng học khác nhau ở điều người học được cho biết: nhãn đúng, không có gì, hoặc phần thưởng cho hành động đã chọn.
- #/2/12 So sánh với học có giám sát: Trong Học tăng cường, phần thưởng có thể đến trễ, dữ liệu phụ thuộc nhau và do chính hành động sinh ra, nên muốn đánh giá một nước phải xét mọi phần thưởng tới hết ván.
- #/2/13 Ba hệ thống: InstructGPT, TD-Gammon và AlphaGo đều tách được tác tử, môi trường và tín hiệu học, và hai trong số đó học từ nhãn trước rồi mới học từ phần thưởng.
- #/2/14 Câu hỏi ranh giới: Cảm biến và luật dịch chuyển đều thuộc môi trường, vì chương trình biết luật nhưng không đổi được luật hay điều cảm biến báo.
- #/2/15 Bài tập: Phân loại bốn tình huống theo tín hiệu học mà người học nhận.

Mạch 3

- #/3/2 Phần thưởng của một bước: Mỗi bước từ $S_t$ tới $S_{t+1}$ cho một phần thưởng $R_{t+1}$; ở Tic-tac-toe, chỉ bước X thắng cho 1, mọi bước khác cho 0.
- #/3/3 Tính chất của phần thưởng: Phần thưởng là một số thực cho đúng một bước, do bài toán đặt và tác tử không đổi được; độ lớn của nó bị chặn bởi $R_{\max}$.
- #/3/4 Nhận dạng phần thưởng: Một tín hiệu là phần thưởng khi nó là một số, gắn với một bước và không do tác tử tự đặt; vì vậy phạt $-0{,}1$ mỗi lần di chuyển là phần thưởng, còn câu "ô 9 đúng" thì không.
- #/3/5 Phiên và phần thưởng trễ: Một phiên chạy từ bước 0 tới bước $T$; nước 4 nhận 0 ngay, nhưng công của nó chỉ hiện ra khi X thắng ở bước sau, nên phần thưởng bị trễ.
- #/3/6 Lợi tức: Lợi tức $G_t$ là tổng mọi phần thưởng từ sau bước $t$ tới hết phiên, nên phân biệt được ván thắng với ván thua dù phần thưởng đầu của hai ván bằng nhau.
- #/3/7 Câu hỏi lợi tức ở cuối phiên: Ở bước cuối không còn phần thưởng nào phía sau, nên $G_2=0$, còn $R_1+R_2$ là phần đã nhận.
- #/3/8 Hệ thức truy hồi: Lợi tức bằng phần thưởng ngay sau cộng lợi tức từ bước sau, nên khi phiên đã xong, ta tính lùi từ $G_T=0$.
- #/3/9 Ví dụ tính lùi của robot: Bắt đầu từ $G_4=0$, mỗi bước lùi cộng thêm một phần thưởng và được $G_0=0{,}7$, khớp với cộng trực tiếp.
- #/3/10 Cận trên: Nếu phiên có tối đa $L$ hành động và mỗi phần thưởng có độ lớn không quá $R_{\max}$ thì $|G_t|\le L R_{\max}$; phiên dài vô hạn thì lợi tức có thể không hữu hạn.
- #/3/11 So sánh phần thưởng và lợi tức: Cùng nước 4 có ván cho $G_0=1$, có ván cho $G_0=0$, nên lợi tức của một ván chưa đủ để đánh giá một nước.
- #/3/12 Bài tập: Tính lùi lợi tức trên một phiên có phần thưởng âm ở giữa.

## Chỗ tôi bị lạc, chán hoặc quá tải

- Lạc: #/2/9 (chỉ có công thức) và #/2/7 (năm câu định nghĩa liền nhau, không có ví dụ).
- Quá tải: #/3/10 có bảy phần tử và hai hình khác chủ đề trên cùng một trang.
- Hơi chán: #/2/13 là bảng ba hệ thống không có hình. Trang ngắn, nên chỉ là cảm giác nhẹ.
- Dễ theo nhất: #/2/2, #/2/6, #/3/6, #/3/9. Ở các trang này, hình và bảng đi cùng nhau ở từng lần bấm.

## Đề xuất cấu trúc (chờ tác giả)

1. Cận trên của lợi tức (#/3/10): tách phần robot đi mãi ("kẹt ở mép", "Lưu ý:") sang một trang riêng hoặc vào ghi chú người giảng, để trang chính chỉ còn giả thiết, bất đẳng thức, chứng minh và ví dụ cờ.
2. Phân loại môi trường (#/2/9): nếu nhãn ví dụ trong ô làm trang quá dày, có thể dùng lại lưới hình `phan-loai-moi-truong-deck.svg` của bản cũ cho các ví dụ, giữ công thức trong bảng.
3. Trạng thái và quan sát (#/2/7): cân nhắc gộp câu định nghĩa quan sát (đã có ở #/2/3) thành một dòng "Nhắc lại:", nhường chỗ cho một dòng ví dụ Tic-tac-toe.
