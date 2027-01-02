# Nhận xét vai sinh viên: toàn bộ Bài 01 (2027-01-03)

Vai: sinh viên năm ba, đã học xác suất và lập trình, chưa học Học tăng cường. Chỉ đọc mặt trang, không đọc ghi chú người giảng. Ảnh chụp ở 1600×900 với mọi lần bấm đã hiện (`Reveal.slide(h,v,99)`). Với các trang nhiều lần bấm (Chính sách, giá trị và mô hình; Ví dụ: InstructGPT bằng bốn thành phần; Bảy phần của học phần), tôi chụp thêm từng lần bấm. Chữ trên mặt trang lấy từ DOM, đã bỏ `aside.notes`. Số trang ghi theo thanh số trang của deck, trùng với `#/h/v` vì deck đặt `hashOneBasedIndex:true`. Deck có 71 trang, 6 mạch. Mọi con số nêu dưới đây tôi đã tính lại.

Báo cáo trước (`nhan-xet-sinh-vien-mach1-3-2027-01-03.md`) đã nêu nhiều chỗ của mạch 1–3, nên tôi không nhắc lại những chỗ đã sửa. Những chỗ tôi vẫn thấy trên mặt trang được gom vào một bảng ngắn ở cuối, để tác giả quyết định giữ hay sửa.

## Kết luận theo mạch

- **Mạch 1 (Vấn đề trung tâm): hiểu được.** Câu hỏi trung tâm đã nói rõ câu trả lời có dạng gì ("được mô tả bằng những thành phần nào?"). Tên bài toán đã thống nhất là "ra quyết định tuần tự". Mục tiêu tách "luật của môi trường (động lực)" khỏi "mô hình của tác tử". Chỉ còn các điểm nhỏ đã nêu lần trước.
- **Mạch 2 (Tác tử và môi trường): hiểu được, trừ trang Phân loại môi trường (#/2/9).** Trang này vẫn chỉ có công thức, nên tôi không nói được môi trường nào thuộc ô nào. Các trang còn lại đọc trôi.
- **Mạch 3 (Phần thưởng và lợi tức): hiểu được.** Ví dụ tính lùi của robot (#/3/9) tôi tính lại trọn vẹn. Cận trên (#/3/10) vẫn vướng $L=5$. Trang Phiên không giới hạn độ dài (#/3/11) tách riêng, dễ theo hơn trước, nhưng chữ "bị kẹt" làm tôi khựng lại (mục 9).
- **Mạch 4 (Chính sách, hàm giá trị và mô hình): hiểu được ý chính, có hai chỗ hở.**
  - Mạch dẫn dắt tốt: từ quy tắc, sang định nghĩa, sang nhận dạng, rồi tất định, giá trị, mô hình, lập kế hoạch, mô hình sai. Tôi kể lại được vì sao X cần biết luật của O thì mới tính trước được giá trị.
  - Chỗ hở thứ nhất: các quy tắc $\pi_w$, $\pi_d$ được nêu chưa đủ ở đúng trang đòi "quy tắc phải cho X nước đi ở mọi thế cờ".
  - Chỗ hở thứ hai: bảng hai luật A/B (#/4/9) có số tôi không kiểm lại được từ mặt trang.
- **Mạch 5 (Giả thuyết phần thưởng và ứng dụng): hiểu được, nhưng dài và nặng về tính toán.**
  - Ví dụ đổi mã hóa (#/5/4, #/5/5) tôi tính lại đủ cả bốn nước.
  - Lập luận "không phần thưởng nào biểu diễn được" (#/5/11) thiếu đúng một mắt xích: trung bình của hai số không lớn hơn cả hai số.
  - Hai bảng ứng dụng (#/5/6, #/5/7) đọc nhanh, không vướng.
- **Mạch 6 (Tổng kết): tôi bị lạc ở hình tổng kết (#/6/2).**
  - Hình có hai cụm chữ chưa trang nào giải thích: "nếu giữ trạng thái" và "định lại lợi tức".
  - Bảng kết quả chính (#/6/3) có dòng "lập kế hoạch" mà tôi không đọc ra được đó là kết quả gì.
  - Sơ đồ bảy phần (#/6/5) dày nhưng đọc được như một bản đồ.

## Bảng nhận xét (điểm mới)

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| trung bình | Quy tắc chọn nước, #/4/2 | Nhận xét trên trang nói "Một quy tắc phải cho X nước đi ở mọi thế cờ". Thế nhưng mô tả $\pi_w$ ("ưu tiên nước thắng ngay") không nói X làm gì khi không có nước thắng. Tôi thấy trang tự trái với nhận xét của nó. Phần còn lại của $\pi_w$ chỉ xuất hiện ở #/4/5 (nhãn nhỏ trong hình) và #/4/9. | Bảng, dòng $\pi_w$: "ưu tiên nước thắng ngay"; #/4/9: "thắng ngay nếu được, nếu không thì chọn đều trong các ô trống". | Dùng ngay ở #/4/2 mô tả đầy đủ của #/4/9: "thắng ngay nếu được, nếu không thì chọn đều". |
| trung bình | Chính sách tất định, #/4/5 | Hình xếp $\pi_d$ vào vòng "tất định: mỗi thế cờ một nước". Nhưng quy tắc "thắng ngay, nếu không thì chặn" không nói X đi đâu khi không có gì để thắng hay chặn, hoặc khi có hai ô thắng. Vì vậy tôi không chắc $\pi_d$ tất định thật. | Hình: "$\pi_d$ mỗi thế cờ một nước"; #/4/2: "$\pi_d$: thắng ngay, nếu không thì chặn". | Thêm vào mô tả $\pi_d$ (ở #/4/2) một quy tắc phá hòa, ví dụ "…, nếu không thì đánh ô trống nhỏ nhất". Mô hình sai ở #/4/13 đã dùng cách phá hòa này. |
| trung bình | Hàm giá trị phụ thuộc luật của môi trường, #/4/9 | Hình chỉ giải thích cột ô 9 ("O chỉ chặn một đường"). Tôi mất nhiều thời gian mới kiểm lại được $\tfrac13$ của ô 4 và $\tfrac23$ của ô 1, ô 6 dưới luật A. Ô 4 cần xét thêm một tầng: nếu O đi 6, X chọn đều 1 hay 9, và cả hai đều cho 0. Bốn số này quyết định kết luận của trang, rồi được dùng lại ở #/4/12 và #/4/13. | Tôi tính lại được: ô 1: O chọn đều trong {4, 6, 9}, O 9 thắng, nên $\tfrac23$; ô 4: O 1 thì X thắng, O 9 thì O thắng, O 6 thì 0, nên $\tfrac13$; ô 6: $\tfrac23$; ô 9: 1; $\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)=\tfrac23$. Các số trên trang đúng, nhưng mặt trang không cho đủ bước (NT23). | Thêm dưới bảng một dòng cho ô khó nhất: "Ô 4, luật A: O 1 → X thắng, O 6 → hòa hoặc thua, O 9 → O thắng, nên $\tfrac13$". Ô 1, ô 6 để cho người học tự làm. Có thể nhắc lại dòng này ở #/4/12, nơi hình đã có "O 6 → 0". |
| trung bình | Khi giả thuyết không hợp lý, lợi tức kỳ vọng, #/5/11 | Kết luận "không phần thưởng nào xếp cách trộn trên cả hai nước" cần thêm một ý: trung bình của hai số không lớn hơn cả hai số. Trang chỉ nói "là trung bình của hai nước" rồi "Vì vậy…". Bảng lại chỉ kiểm hai phần thưởng. Khi đọc lần đầu, tôi tưởng kết luận rút ra từ hai dòng của bảng. | Dòng đầu: "lợi tức kỳ vọng của cách trộn đều là trung bình của hai nước"; dòng cuối: "Vì vậy không phần thưởng nào xếp cách trộn trên cả hai nước". | Thêm mắt xích vào câu cuối: "Trung bình của hai số không lớn hơn cả hai số, vì vậy…". Bảng giữ làm ví dụ. |
| trung bình | Các thành phần mô tả bài toán, #/6/2 | Hình tổng kết có hai cụm chữ chưa trang nào nói tới. "nếu giữ trạng thái:" (huy hiệu 3): tôi không biết "giữ trạng thái" là gì. "phiên có thể vô hạn → định lại lợi tức" (huy hiệu 4): mạch 3 chỉ nói lợi tức có thể không hữu hạn, không nói phải định lại. Đây là trang tổng kết, nên tôi lo mình đã bỏ sót một khái niệm. | Lần bấm 3–4: nhãn "nếu giữ trạng thái:", "→ đổi thưởng là đủ / chưa đủ", "→ định lại lợi tức". Các cụm chữ này không xuất hiện ở mạch 3 hay mạch 5. | Bỏ "nếu giữ trạng thái:" (hai thẻ "đặt sai → đổi thưởng là đủ", "không hợp lý → đổi thưởng chưa đủ" đã đủ nghĩa). Đổi "định lại lợi tức" thành "lợi tức có thể không hữu hạn", đúng chữ của #/3/11. |
| nhẹ | Thế cờ tốt đến đâu cho X, #/4/6, và Ví dụ: giá trị của thế cờ dưới ba chính sách, #/4/8 | #/4/6 đã tính sẵn "$\pi_u$: ½·1 + ½·0 = ½, $\pi_w$: 1·1 + 0·0 = 1". Hai trang sau, ví dụ tính lại đúng hai phép tính này, chỉ thêm $\pi_d$. Vì vậy ví dụ không còn gì mới để tôi tự tính. | Cột "lợi tức kỳ vọng" ở #/4/6; bảng ở #/4/8. | Ở #/4/6 chỉ để "lợi tức kỳ vọng = ?" hoặc bỏ cột này, nhường phép tính cho #/4/8. |
| nhẹ | Chính sách, giá trị và mô hình, #/4/11 | Thẻ "học bằng đếm nước O" dưới hộp mô hình là một ý mới (cách học mô hình) mà trang không nói thêm. Tôi không biết đếm cái gì để ra 1/3. | Lần bấm 2: thẻ xám "học bằng đếm nước O". | Bỏ thẻ, vì câu trên trang chỉ nói về vai trò của mô hình. Nếu giữ, ghi rõ hơn: "đếm tần suất O chọn mỗi ô". |
| nhẹ | Câu hỏi: bảng tỉ lệ thắng, #/4/15 | Lời giải "tỉ lệ thắng ước lượng kỳ vọng của lợi tức" chỉ đúng khi phần thưởng là 1 lúc thắng, 0 lúc khác. Điều kiện này có ở #/4/8, không có trên trang câu hỏi (NT-RL-26). | Lời giải, dòng 1. | Thêm vào câu hỏi: "phần thưởng 1 khi X thắng, 0 nếu không". |
| nhẹ | Phiên không giới hạn độ dài, #/3/11 | "bị kẹt ở mép trái" và "Mỗi lần di chuyển, robot bị trừ 0,1" làm tôi khựng lại: đã kẹt thì di chuyển thế nào? Hình vẽ robot đứng sát tường. | Dòng 1–2 và hình "kẹt ở mép". | "Robot cứ ra lệnh sang trái ở mép trái nên không bao giờ tới rác; mỗi lệnh bị trừ 0,1." |
| nhẹ | Phần thưởng và nhãn, #/2/10 | Nhãn "nước đúng là ô 9" không nói vì sao ô 9 đúng. Bốn trang trước (#/2/6), X đi ô 4 rồi thắng, nên tôi thắc mắc ô 4 sai ở đâu. | Hình: "nhãn: nước đúng là ô 9"; #/2/6: X đi 4, O đi 1, X đi 6 thắng. | Thêm hai chữ vào nhãn: "nước đúng là ô 9 (chặn O)". |
| nhẹ | Ví dụ: đổi cách mã hóa kết quả ván cờ, bốn nước, #/5/5 | Cột $(P_w,P_d,P_l)$ dùng $P_d$ mà trang trước chỉ giải thích $P_w, P_l$. Tôi đoán được $P_d$ là xác suất hòa nhờ thứ tự (thắng, hòa, thua). | Tiêu đề cột; #/5/4 chỉ có "$P_w(a), P_l(a)$: xác suất thắng, thua sau nước $a$ của X". | Ở #/5/4 ghi "$P_w, P_d, P_l$: xác suất thắng, hòa, thua…". |
| nhẹ | Bài tập: học chơi trò chơi Atari từ ảnh màn hình, #/5/13 | Nửa đầu câu (b) ("DQN … có mô hình hay phi mô hình?") đã được trả lời ở #/4/14, nơi bảng ghi DQN "Mô hình: không có". | Câu (b); #/4/14, dòng DQN. | Hỏi lý do thay vì hỏi lại kết quả: "Trình giả lập sinh được bước kế tiếp, vậy vì sao DQN vẫn được xếp là phi mô hình?" |
| nhẹ | Các kết quả chính, #/6/3 | Tôi không đọc ra dòng "lập kế hoạch · mô hình đúng · $\mathbb E_\pi[G_0]$" nói kết quả gì, vì cột công thức chỉ là một đại lượng. Dòng "cận trên lợi tức · phiên, thưởng bị chặn · $\lvert G_t\rvert\le LR_{\max}$" dùng $L$ mà bảng không gọi tên. | Bảng, dòng 2 và dòng 6. | Giữ công thức tác giả đã chọn, chỉ thêm chữ ở cột Giả thiết: "phiên tối đa $L$ hành động, $\lvert R\rvert\le R_{\max}$"; "mô hình đúng, tính trước $\mathbb E_\pi[G_0]$". |
| nhẹ | Bảy phần của học phần, #/6/5 | Hình dùng vài chữ mới ("định lại lợi tức", "dạng bảng"). Trang là bản đồ học phần nên không cần hiểu hết, nhưng "định lại lợi tức" lặp lại chỗ vướng của #/6/2. | Hàng 1: "định lại lợi tức, chính sách tối ưu"; phần III: "Phi mô hình, dạng bảng". | Đổi "định lại lợi tức" như ở #/6/2. "dạng bảng" có thể giữ. |
| nhẹ | Bài tập về nhà, #/6/6 | Cột "Tệp bài tập" trống ở ba dòng, trông như thiếu dữ liệu. "01.10: thế cờ cuối ván" nằm ở dòng "4. Chính sách, giá trị, mô hình", nhưng trang "Bài tập tổng hợp: thế cờ cuối ván" lại ở mạch 5 (#/5/14). | Bảng, dòng 2, 3, 5 cột 2; dòng 4 cột 3. | Điền "—" vào ô trống. Chuyển 01.10 sang dòng 5, hoặc đổi tên dòng theo mục ghi chú. |
| nhẹ | Tiêu đề mạch 6, #/6/1; tiêu đề mạch 4 (#/4/1) và mạch 5 (#/5/1) | Ở #/6/1, gạch đầu "Bài toán ra quyết định tuần tự" không khớp tiêu đề trang tương ứng ("Các thành phần mô tả bài toán"), và bốn trang sau đó không có trong danh sách. Tiêu đề mạch 4, mạch 5 bẻ dòng giữa một từ: "mô / hình", "ứng / dụng". | Ảnh #/4/1, #/5/1, #/6/1. | Để tiêu đề lớn không bẻ giữa từ (thu cỡ chữ tiêu đề mạch hoặc đặt ngắt dòng trước "và"). Danh sách ở #/6/1 giữ theo ý tác giả. |
| nhẹ | Câu hỏi tự kiểm tra, #/6/4 | Tiêu đề bị đẩy sát mép trên (y ≈ 50), dòng lời giải (3) cách chân trang khoảng 40 px. | Ảnh 1600×900 ở lần bấm cuối. | Thu hình bàn cờ nhỏ lại hoặc gộp dòng "Câu hỏi: nêu lý do." vào tiêu đề. |
| nhẹ | Mục tiêu học tập, #/1/2 | "lợi tức tích lũy" chỉ xuất hiện ở trang này; các trang khác đều viết "lợi tức". | Dòng 3 của danh sách. | "Phần thưởng và lợi tức". |

Đếm: chặn bàn giao 0, nghiêm trọng 0, trung bình 5, nhẹ 13.

## Các điểm của báo cáo trước vẫn thấy trên mặt trang

Các điểm này tôi không tính vào số đếm ở trên. Tác giả đã duyệt deck, nên có thể đã chủ ý giữ; tôi chỉ ghi lại tình trạng.

| mức độ cũ | trang chiếu | tình trạng |
|---|---|---|
| nghiêm trọng | Phân loại môi trường, #/2/9 | Vẫn chỉ có công thức, không có ví dụ nào cho bốn ô. Với tôi đây vẫn là chỗ khó nhất của mạch 2. |
| trung bình | Ví dụ: dãy tương tác của một ván, #/2/6 | Vẫn không có dòng nói nước của O nằm trong quan sát mới. |
| trung bình | Nhận dạng phần thưởng, #/3/4 | "điểm cả ván · không gắn với một bước" vẫn như cũ. |
| trung bình | Tính chất của phần thưởng, #/3/3 | Vẫn có "đích", "hành vi tốt nhất", hai dấu "/". |
| trung bình | Trạng thái và quan sát, #/2/7 | Vẫn không có dòng Tic-tac-toe. |
| trung bình | Tín hiệu học, #/2/11 | Nhãn dưới khối giữa vẫn là "không có nhãn". |
| trung bình | Cận trên của lợi tức, #/3/10 | Vẫn có "từ thế cờ này: T ≤ 2" và "X tối đa 5 nước: L = 5" trên cùng một hình. Chữ của hình nhỏ này rất bé ở 1600×900. |
| nhẹ | Phiên và phần thưởng trễ, #/3/5 | Khung nét đứt vẫn chưa có nhãn. |
| nhẹ | Một ván Tic-tac-toe, #/1/4 | Vẫn có "O thắng: 0", "X thắng: 1". |
| nhẹ | Ranh giới giữa tác tử và môi trường, #/2/4 | Lý do "chương trình chỉ ra lệnh" vẫn như cũ. |
| nhẹ | Tác tử, #/2/3 | "như ô 4 trong {1, 4, 6, 9}" vẫn đòi tôi nhớ bàn cờ của trang khác. |
| nhẹ | Nội dung, #/1/3 | "đánh giá cả phiên" dùng chữ "phiên" trước định nghĩa. |
| nhẹ | Câu hỏi: lợi tức ở cuối phiên, #/3/7 | Vẫn viết "mốc". |
| nhẹ | Tiêu đề mạch 2, #/2/1, và Nội dung, #/1/3 | Vẫn viết hoa chữ "M" trong "Môi trường". |
| nhẹ | Câu hỏi: ranh giới giữa tác tử và môi trường, #/2/14 | Tiêu đề vẫn sát mép trên. |

Đã sửa so với báo cáo trước:

- câu hỏi trung tâm (#/1/5);
- tên bài toán ở #/1/4;
- dòng mục tiêu về động lực và mô hình (#/1/2);
- chú giải (1) ở hệ thức truy hồi (#/3/8);
- "khi đánh giá" ở so sánh phần thưởng và lợi tức (#/3/12);
- trang cận trên đã tách phần robot đi mãi sang #/3/11.

## Kiểm tra ví dụ và câu hỏi của mạch 4–6 (NT23)

- Quy tắc chọn nước (#/4/2), Ví dụ giá trị (#/4/8): thế cờ $s$ có ô trống 6, 9. Tôi tính lại được:
  - $v_{\pi_u}=\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12$;
  - $v_{\pi_w}=v_{\pi_d}=1$;
  - nhánh X 9 buộc O đi 6 và ván hòa.
- Chính sách tất định (#/4/5), thế cờ $s'$ có ô trống 1, 4, 6, 9: X không có nước thắng, O dọa hàng 7–8–9. Vì vậy $\pi_w$ cho $\tfrac14$ mỗi ô, còn $\pi_d$ cho ô 9 xác suất 1. Đúng.
- Luật A/B (#/4/9): các số trên trang đúng (xem bảng). Luật B cho ô 1, 4, 6 bằng 0 vì O thắng ngay ở ô 9. Riêng ô 9 bằng 1 vì X tạo hai đường 1–5–9 và 3–6–9.
- Lập kế hoạch (#/4/12): các nhánh O → kết quả khớp với luật A. Tôi tính lại được $\tfrac23,\tfrac13,\tfrac23,1$, và ô 9 là nước có kỳ vọng lớn nhất.
- Khi mô hình sai (#/4/13): với mô hình "O đánh ô trống nhỏ nhất", cả bốn nước đều cho 1. Phá hòa chọn ô 1, có kỳ vọng thật $\tfrac23<1$. Đúng.
- Đổi mã hóa (#/5/4, #/5/5), thế cờ có O ở 1, 2, 7 và X ở 3, 5. Tôi liệt kê lại từng nhánh với O và X chọn đều:
  - ô 4: $(\tfrac13,\tfrac23,0)$;
  - ô 6: $(\tfrac12,0,\tfrac12)$;
  - ô 8: $(0,\tfrac13,\tfrac23)$;
  - ô 9: $(\tfrac16,\tfrac13,\tfrac12)$.

  Với $r_l=0$, nước tốt nhất là ô 6 ($\tfrac12$). Với $r_l=-1$, nước tốt nhất là ô 4 ($\tfrac13$, so với $0,-\tfrac23,-\tfrac13$). Đúng.
- Khi giả thuyết không hợp lý (#/5/10, #/5/11):
  - xác suất thắng của cách trộn: $\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}$;
  - xác suất thua của cách trộn: $\tfrac12\cdot0+\tfrac12\cdot\tfrac12=\tfrac14$;
  - với phần thưởng $(1,0,-1)$: $\tfrac12\cdot\tfrac13+\tfrac12\cdot0=\tfrac16$.

  Cả ba phép tính đúng.
- Câu hỏi phần thưởng và mục tiêu (#/5/12): trả lời được từ #/5/3, #/5/9, #/5/10.
- Bài tập tổng hợp (#/5/14, #/5/15): X có 3 quân, O có 3 quân, nên đến lượt X; $\mathcal A(s)=\{2,6,8\}$. X đi ô 6 thì có cột 3–6–9, nên $R=1$ và ván kết thúc. Đúng.
- Câu hỏi tự kiểm tra (#/6/4):
  - (1): giá trị đổi từ $\tfrac23$ sang $\tfrac14$, khớp với #/4/9;
  - (3): khớp với #/5/5 (ô 6 thắng $\tfrac12$, nhưng mã hóa $-1$ chọn ô 4, thắng $\tfrac13$).

## Tôi tự giải thích lại (mạch 4–6)

Mạch 4

- #/4/2 Quy tắc chọn nước: Một quy tắc cho X xác suất chọn mỗi ô; $\pi_u$ chọn đều, $\pi_w$ và $\pi_d$ chọn ô thắng.
- #/4/3 Chính sách: Chính sách gán cho mỗi trạng thái chưa kết thúc một phân phối trên các hành động hợp lệ.
- #/4/4 Nhận dạng chính sách: Một quy tắc là chính sách khi xác suất không âm, tổng bằng 1, chỉ đặt trên ô trống và chỉ phụ thuộc vào thế cờ.
- #/4/5 Chính sách tất định: Chính sách tất định đặt xác suất 1 cho đúng một hành động ở mỗi trạng thái. Tôi không chắc $\pi_d$ làm gì khi không có gì để chặn.
- #/4/6 Thế cờ tốt đến đâu: Mỗi nhánh cho một lợi tức; chính sách của X và phản ứng của O quyết định xác suất mỗi nhánh.
- #/4/7 Hàm giá trị: Giá trị của $s$ dưới $\pi$ là lợi tức kỳ vọng khi bắt đầu từ $s$ và theo $\pi$.
- #/4/8 Ví dụ: Từ $s$, giá trị là $\tfrac12$ dưới $\pi_u$ và 1 dưới $\pi_w,\pi_d$. Đó cũng là xác suất thắng.
- #/4/9 Phụ thuộc luật: Cùng chính sách, O chọn đều cho $\tfrac23$, O thắng hoặc chặn cho $\tfrac14$, nên muốn tính trước giá trị phải biết luật.
- #/4/10 Mô hình: Mô hình là dự báo của tác tử về trạng thái và phần thưởng kế tiếp, và có thể sai.
- #/4/11 Ba vai trò: Chính sách chọn, giá trị đánh giá, chỉ mô hình dự báo môi trường.
- #/4/12 Lập kế hoạch: Dùng mô hình tính kỳ vọng của từng nước rồi chọn nước lớn nhất, ở đây là ô 9.
- #/4/13 Mô hình sai: Mô hình sai làm mọi nước trông bằng nhau, nên X chọn ô 1, kém hơn ô 9.
- #/4/14 Có mô hình và phi mô hình: AlphaGo lập kế hoạch bằng mô hình, còn DQN học giá trị trực tiếp từ tương tác.
- #/4/15 Câu hỏi: Bảng tỉ lệ thắng theo một chính sách cố định là hàm giá trị.
- #/4/16 Bài tập: So sánh chính sách luôn tham lam với chính sách thỉnh thoảng thử nước khác.

Mạch 5

- #/5/2 Giả thuyết phần thưởng: Mọi mục tiêu đều viết được thành việc chọn chính sách có lợi tức kỳ vọng lớn nhất.
- #/5/3 Khi hợp lý: Giả thuyết hợp lý khi lợi tức kỳ vọng xếp các chính sách đúng như mục tiêu. Ba ví dụ đều như vậy.
- #/5/4–5 Đổi mã hóa: Không phạt thua thì chọn ô 6, liều; phạt thua thì chọn ô 4, chặn. Hai mã hóa ứng với hai mục tiêu.
- #/5/6–7 Ứng dụng: Tám hệ thống, mỗi hệ thống có đủ tác tử, môi trường, hành động và phần thưởng.
- #/5/8 InstructGPT: Bộ chấm cố định nên thuộc môi trường, và điểm của nó thay cho mục tiêu "hữu ích".
- #/5/9 Đặt sai: Phần thưởng sai làm tổng thưởng tăng mà kết quả thật kém đi, gọi là khai thác kẽ hở.
- #/5/10–11 Không hợp lý: Mục tiêu có ngưỡng xếp cách trộn trên cả hai nước, nhưng với mọi phần thưởng, cách trộn chỉ bằng trung bình của hai nước, nên không phần thưởng nào biểu diễn được mục tiêu này.
- #/5/12–15: Câu hỏi và bài tập, làm được từ các trang trước.

Mạch 6

- #/6/2 Các thành phần: Tác tử chọn, môi trường trả quan sát và thưởng; lợi tức cộng cả phiên; phần thưởng phải xếp chính sách đúng mục tiêu; phiên và thưởng bị chặn thì lợi tức bị chặn. Tôi không hiểu "nếu giữ trạng thái".
- #/6/3 Kết quả chính: Bảng gom các công thức của bài. Dòng "lập kế hoạch" tôi không đọc ra.
- #/6/5 Bảy phần: Mỗi khó khăn (phiên dài, không có mô hình, nhiều trạng thái, nới giả thiết) dẫn tới một phần của học phần.

## Chỗ tôi bị lạc, chán hoặc quá tải

- Lạc:
  - #/2/9 (như lần trước);
  - #/4/9 (số của ô 4 dưới luật A);
  - #/6/2 ("nếu giữ trạng thái", "định lại lợi tức").
- Quá tải:
  - #/6/2: hình bốn khối, nhãn chữ nhỏ, đọc cùng danh sách bốn ý và kết luận;
  - #/6/5: sơ đồ bảy hàng (chấp nhận được vì là bản đồ).
- Hơi dài: mạch 5 có 15 trang. Riêng ba trang mã hóa và ngưỡng (#/5/4, #/5/5, #/5/10) là tính toán xác suất liên tiếp. Tôi theo được, nhưng đến #/5/11 thì đã mệt.
- Dễ theo nhất:
  - #/4/12 và #/4/13: hai bảng song song, một ô viền vàng cho thấy nước được chọn;
  - #/4/8;
  - #/5/4: cây nhánh có xác suất trên từng cạnh.
