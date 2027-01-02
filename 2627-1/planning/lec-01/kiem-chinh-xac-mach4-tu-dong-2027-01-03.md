# Kiểm tra độ chính xác mạch 4 Bài 01 (bản sau sửa, 2027-01-03)

Vai: người rà độc lập toán và Học tăng cường (Opus 5.5, effort high), chỉ đọc; chỉ ghi tệp này.
Đối tượng: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html`, các trang `L01-4-00` … `L01-4-15` (14 trang nội dung và trang tiêu đề mạch), ghi chú diễn giả, mọi SVG trang dùng trong `img/lec-01/`. Chuẩn: `materials/lec-01/lecture-note.md` §4 (Ví dụ 01.6–01.11, Định nghĩa 01.10–01.15, Nhận xét 01.14, 01.16), §1.1–1.2, §2 (Định nghĩa 01.3), §3 (Định nghĩa 01.7, 01.8); `exercises.md` Bài tập 01.14. So với bản trước `deck01.before-mach4.html`.

## Kết luận

Đạt về độ chính xác: mọi con số, bàn cờ và phép tính của mạch 4 khớp phép liệt kê độc lập và khớp ghi chú. Không có lỗi `chặn bàn giao` hay `nghiêm trọng`. Còn 3 điểm `trung bình` (phạm vi định nghĩa chính sách mất cụm "chưa kết thúc"; cùng ký hiệu $s$ cho hai thế cờ khác nhau ở hai trang liền nhau nên $v_{\pi_w}(s)$ hiện là $1$ rồi $\tfrac23$; một câu ghi chú diễn giả về "tra bảng giá trị" không có trong ghi chú và không đúng với bảng giá trị trạng thái) và 9 điểm `nhẹ`.

Trình duyệt: chụp 1600×900 mọi lần bấm của 14 trang, không lỗi trang hay lỗi console; bàn cờ trong hình đối chiếu bằng mắt trên ảnh chụp.

## Tính lại độc lập

Tập lệnh `ttt_liet_ke.py` (trong thư mục nháp của phiên, phân số chính xác) cài luật một bước của Định nghĩa 01.10: X đặt quân; X ba quân thẳng hàng thì $R_{t+1}=1$ và hết ván; bàn đầy thì hòa; nếu không O chọn theo $\sigma$ (đều) hoặc $\hat\sigma$ (ô nhỏ nhất); O thắng hay bàn đầy thì $R_{t+1}=0$ và hết ván. Ba chính sách $\pi_u,\pi_w,\pi_d$ đúng như Ví dụ 01.6 (phá hòa ô nhỏ nhất cho $\pi_d$).

| Đại lượng | Tính lại | Trên trang | Khớp |
|---|---|---|---|
| Thế cờ $q$ (X 3,4,5; O 1,2,7,8): hợp lệ, chưa kết thúc, tới được từ $p$ qua X 4, O 1 | đúng | `L01-4-01`, `-03`, `-04`, `-05`, `-07`, `-11` | có |
| Thế cờ $p$ (X 3,5; O 2,7,8): hợp lệ, chưa kết thúc, O đi trước | đúng | `L01-4-04`, `-09`, `-10`, `-12`, `-15` | có |
| $\pi_u(\cdot\mid q)$, $\pi_w(\cdot\mid q)$, $\pi_d(\cdot\mid q)$ | $(\tfrac12,\tfrac12)$, $(1,0)$, $(1,0)$ | `L01-4-01`, `-04`, `-05`, `-07` | có |
| $\pi_w(\cdot\mid p)$, $\pi_d(\cdot\mid p)$ | $\tfrac14$ mỗi ô; ô 9 xác suất 1 | `L01-4-04` hình | có |
| $v_{\pi_u}(q),v_{\pi_w}(q),v_{\pi_d}(q)$ | $\tfrac12,1,1$ | `L01-4-07`, `-11` ($v_{\pi_w}=1$) | có |
| Kỳ vọng sau nước đầu ở $p$, O đều, rồi $\pi_w$ | $1\to\tfrac23$, $4\to\tfrac13$, $6\to\tfrac23$, $9\to1$ | `L01-4-09`, `-12` | có |
| 12 nhánh con (ví dụ X 4, O 6: X không có nước thắng, $\pi_w$ chọn đều ô 1 hay 9, cả hai cho $0$; X 9, O 4: X thắng ở ô 1 hoặc 6) | đúng từng nhánh | `L01-4-09` ba lớp hình | có |
| $v_{\pi_w}(p)=\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)$ | $\tfrac23$ | `L01-4-09` hình, ghi chú diễn giả | có |
| $v_{\pi_d}(p)$ | $1$ (cũng bằng kỳ vọng hàng X 9, vì $\pi_d$ và $\pi_w$ cùng đánh nước thắng ở ba nhánh) | `L01-4-09` | có |
| $v_{\pi_u}(p)$ (chỉ ghi chú) | $\tfrac5{12}$; $Q_u$: $\tfrac13,\tfrac16,\tfrac12,\tfrac23$ | không dùng trên trang | có (ghi chú) |
| Mô hình sai $\hat\sigma$: nước O dự báo | X1→O4, X4→O1, X6→O1, X9→O1; X thắng ngay ở cả bốn (ô 9; 6; 4 hay 9; 6) | `L01-4-12` | có |
| Kỳ vọng theo $\hat\sigma$; nước chọn; kỳ vọng thật | cả bốn bằng $1$; phá hòa nhỏ nhất chọn ô 1; thật $\tfrac23$ (phá hòa lớn nhất chọn ô 9) | `L01-4-12` | có |
| Mô hình một bước từ $(p,4)$ | ba nhánh O 1, O 6, O 9 mỗi nhánh $\tfrac13$, $R_1=0$; O 9 hết ván (O thắng 7–8–9); O 1 cho $S_1=q$ | `L01-4-10`, `-11` | có |
| Ván X 4, O 1, X 6 | $R_1=0$, $R_2=1$, $G_0=1$ | `L01-4-10` | có |
| Robot $\pi_r$, $c=0{,}1$ | $v(k)=1-0{,}1(4-k)$: $0{,}7;0{,}8;0{,}9;1$ | `L01-4-07` ghi chú diễn giả | có |
| Robot trượt | $\hat p=\tfrac9{10}=0{,}9$ | `L01-4-11` ghi chú diễn giả | có |

Các khẳng định định tính cũng đúng: $\pi_w$ không tất định (ngẫu nhiên ở $p$), $\pi_d$ tất định, $\pi_u$ không tất định; chính sách luôn đánh ô 1 ở $p$ không bao giờ tới $q$; sau X 9 ở $p$, X có hai đường thắng (1–5–9, 3–6–9) mà O chặn được một; tỉ lệ thắng ước lượng $v_\pi$ vì lợi tức của ván là $1$ hoặc $0$; AlphaGo dùng mạng chính sách (phân phối trên nước hợp lệ), mạng giá trị và luật cờ vây trong tìm kiếm cây Monte Carlo; DQN không mô phỏng trước, học giá trị từng lệnh.

Thuật ngữ (VP-RL-12): không có "lượt" đứng một mình theo nghĩa phiên, không có "chuyển" làm danh từ; "ván", "bước", "đến lượt X đi" dùng đúng. Chú giải $G_t$ ("lợi tức từ bước $t$") cùng lời với chú giải $G_{t+1}$ của mạch 3 (NT-RL-28 p).

## Phát hiện

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| trung bình | "Chính sách" (`L01-4-02`); "Chính sách tất định" (`L01-4-04`) | Câu định nghĩa trên mặt trang bỏ cụm "chưa kết thúc" mà bản trước và ghi chú có: chính sách chỉ xác định ở trạng thái chưa kết thúc (ở trạng thái kết thúc không có $\mathcal A(s)$). Ở `L01-4-02` cụm này chỉ hiện sau một lần bấm, trong dòng $s$ của bảng; ở `L01-4-04` không còn chỗ nào. | Trang: "gán cho mỗi trạng thái $s$ một phân phối trên $\mathcal A(s)$", "ở mỗi trạng thái $s$". Ghi chú Định nghĩa 01.11: "mỗi trạng thái chưa kết thúc $s\in\mathcal S$"; Định nghĩa 01.12: "mỗi trạng thái chưa kết thúc $s$". Bản trước: "gán mỗi trạng thái chưa kết thúc $s$". | Viết lại "mỗi trạng thái chưa kết thúc $s$" trong câu định nghĩa ở cả hai trang (dòng $s$ của bảng `L01-4-02` có thể giữ). |
| trung bình | "Kỳ vọng sau từng nước đầu" (`L01-4-09`), sau "Ví dụ: giá trị của thế cờ dưới ba chính sách" (`L01-4-07`) | Hai trang liền nhau dùng cùng chữ $s$ cho hai thế cờ khác nhau ($q$ rồi $p$), nên sinh viên thấy "$v_{\pi_w}(s)=1$" rồi ngay sau đó "$v_{\pi_w}(s)=\tfrac23$" (và $v_{\pi_d}(s)=1$ ở cả hai). Số đúng, nhưng đọc liền hai trang thì giống mâu thuẫn. Hình `L01-4-07` ghi "thế cờ s", hình `L01-4-09` chỉ ghi "thế cờ". | `L01-4-07` bảng tính: $v_{\pi_w}(s)=1$. `L01-4-09` lớp hình l2: "X chọn đều → v π w (s) = 2/3"; câu mở "X đi một nước đầu từ thế cờ $s$". | Đặt tên riêng cho từng thế cờ ngay trên trang có hình (NT-RL-26 g cho phép khi tên và hình cùng trang), ví dụ $s$ ở `L01-4-07` và $s'$ ở `L01-4-09`, ghi dưới bàn cờ và trong nhãn $v_{\pi_w}(s')=\tfrac23$, $v_{\pi_d}(s')=1$; hoặc dùng $q$ và $p$ như ghi chú, ghi ngay dưới hình. |
| trung bình | "Lập kế hoạch với mô hình sai" (`L01-4-12`), ghi chú diễn giả | Câu mới "Tra bảng giá trị có sẵn rồi chọn nước cao nhất không dự báo bước tới, nên không phải lập kế hoạch" không có trong ghi chú (NT3: trang chiếu tóm tắt ghi chú) và không đúng trong mọi trường hợp: với bảng giá trị trạng thái $v(s)$, muốn chọn nước theo bảng thì phải dự báo $S_{t+1}$ sau mỗi nước, tức phải có mô hình. Câu chỉ đúng với bảng đánh giá trực tiếp từng nước (bảng $Q$, hay bảng thế cờ sau nước đi của X như người chơi ở `L01-4-15`). | Ghi chú Định nghĩa 01.15 và Nhận xét 01.16 không nói về tra bảng; bản trước không có câu này. | Bỏ câu; hoặc giới hạn: "Tra bảng ước lượng cho từng nước, như bảng tỉ lệ thắng sau nước của X, rồi chọn nước cao nhất thì không cần dự báo nước của O." Nếu giữ, ghi đề xuất thêm vào ghi chú cho tác giả. |
| nhẹ | "Nhận dạng chính sách" (`L01-4-03`) | Dòng đầu "chọn ô 6 với xác suất $1$ … Chính sách? có" trả lời cho một quy tắc chỉ nói về một thế cờ, trong khi `L01-4-01` vừa nói "Một quy tắc phải cho X nước đi ở mọi thế cờ". Ghi chú (Bài tập 01.5) nói đúng hơn: "có thể là phần ở $q$ của một chính sách". | Tiêu đề cột "Quy tắc ở thế cờ này", "Chính sách?"; `L01-4-01` nhận xét thứ nhất. | Đổi tiêu đề cột thành "Là phần của một chính sách?" hoặc dòng đầu "như $\pi_w$: chọn ô 6 với xác suất $1$". |
| nhẹ | "Chính sách" (`L01-4-02`), "Chính sách tất định" (`L01-4-04`) | Thuật ngữ "chính sách ngẫu nhiên" (stochastic policy) chỉ có trong ghi chú diễn giả `L01-4-02` và trong elip của hình `L01-4-04`; không trang nào giới thiệu nó trên mặt trang kèm tên tiếng Anh (NT-RL-28 k). | `L01-4-04` lớp base: "chính sách ngẫu nhiên"; `L01-4-02` mặt trang không có cụm này. | Thêm vào câu định nghĩa `L01-4-02` "(dạng tổng quát này gọi là chính sách ngẫu nhiên, stochastic policy)" hoặc một dòng ở `L01-4-04`. |
| nhẹ | "Hàm giá trị" (`L01-4-06`) | Công thức dùng $G_t$ nhưng trang không nhắc lại $G_t=R_{t+1}+\dots+R_T$; chú giải chỉ gọi tên "lợi tức từ bước $t$" (NT-RL-26 trang tự đủ). | Mặt trang `L01-4-06`. | Thêm một dòng "Nhắc lại: $G_t=R_{t+1}+\dots+R_T$" nếu mật độ cho phép; nếu không, để trong ghi chú diễn giả. |
| nhẹ | "Hàm giá trị" (`L01-4-06`), ghi chú diễn giả | "phần thưởng $R_1=0$ sau nước 4 không phải giá trị của nước đó": "giá trị của một nước" (giá trị hành động) chưa được định nghĩa; hàm giá trị trên trang là giá trị trạng thái. | Ghi chú mục 4.2: "không phải kỳ vọng của lợi tức sau nước đó". | Viết theo ghi chú: "không phải kỳ vọng của lợi tức sau nước đó". |
| nhẹ | "Kỳ vọng sau từng nước đầu" (`L01-4-09`), ghi chú diễn giả | Đoạn nhắc luật bỏ trường hợp O có ba quân thẳng hàng thì hết ván với phần thưởng $0$, mà ngay sau đó dùng ("O đi ô 9 thì thắng đường 7–8–9"). | Định nghĩa 01.10, luật bước 4. | Thêm "Nếu O có ba quân thẳng hàng thì ván kết thúc, phần thưởng $0$." |
| nhẹ | "Mô hình" (`L01-4-10`), ghi chú diễn giả | "ở nhánh O đi ô 1 … lợi tức của ván là $1$" chỉ đúng khi X đi tiếp ô 6 (như mũi tên nét đứt trên hình); dưới $\pi_u$ lợi tức có thể là $0$. | Hình `mo-hinh-mot-buoc-deck.svg`: "X 6 thắng", "G 0 = 1". | "… còn lợi tức của ván, khi X đi tiếp ô 6, là $1$ …". |
| nhẹ | "Lập kế hoạch với mô hình sai" (`L01-4-12`) | Mặt trang không nói X làm gì sau nước của O; các nhãn "X 9 thắng", "X 6 thắng" và các thanh $\tfrac23,\tfrac13,\tfrac23,1$ dựa vào giả thiết X đánh nước thắng ngay khi có (nêu ở trang trước). Số không đổi với mọi cách chơi sau đó có đánh nước thắng ngay, nên không sai, chỉ thiếu dữ kiện trên trang. | Mặt trang `L01-4-12`; `L01-4-09` dòng "Sau nước của O, X theo $\pi_w$". | Thêm vào tiêu đề cột hay chú thích hình: "sau nước O, X thắng ngay nếu được". |
| nhẹ | "Có mô hình và phi mô hình" (`L01-4-13`) | Ô DQN hơi quá: khi học, DQN chọn theo $\varepsilon$-tham lam, không luôn chọn lệnh giá trị cao nhất; giá trị nó ước lượng là tổng có chiết khấu của phần thưởng đã cắt về $\pm1$, không đúng là "lợi tức" không chiết khấu của mạch 3. Ở mức Bài 01 chấp nhận được và khớp Tình huống 01.3 của ghi chú. | Mnih và cộng sự (2015), Methods; ghi chú Tình huống 01.3. | Giữ mặt trang; có thể thêm vào ghi chú diễn giả "khi học, DQN thỉnh thoảng chọn lệnh ngẫu nhiên để thăm dò". |
| nhẹ | "Có mô hình và phi mô hình" (`L01-4-13`) | Dòng nguồn "Silver và cộng sự (2016); Mnih và cộng sự (2015)." nằm trên mặt trang; `CLAUDE.md` của học phần để nguồn ở ghi chú diễn giả hay trang tài liệu tham khảo. Không phải lỗi chính xác. | `p.source-note` trên mặt trang. | Điều phối viên xét theo quy ước của học phần; ghi chú diễn giả đã có dòng "Nguồn:". |

## Ghi chú thêm

- Trang `L01-4-08` cũ ("Hàm giá trị: ví dụ và phi ví dụ") đã bỏ; hai phi ví dụ của nó chuyển vào ghi chú diễn giả `L01-4-06` và `L01-4-07`, nội dung vẫn đúng với Nhận xét 01.14.
- Trang bài tập `L01-4-15` khớp Bài tập 01.14 và lời giải trong `exercises.md` (ô 9 giữ ước lượng $0{,}5$ chừng nào X tham lam còn đánh ô 1; liên kết `#/4/15` trỏ đúng trang).
