# Nhật ký rà soát Bài 07

## Kiểm kê ban đầu

- Nguồn chính có 45 trang; phiếu bài tập có 3 trang và 8 bài.
- Không có notebook hoặc code demo liên quan trong nguồn.
- Các ảnh minh họa miền ứng dụng và sơ đồ được vẽ lại bằng tám SVG.
- Không dùng ảnh raster và không phụ thuộc tài nguyên mạng.

## Báo cáo lập kế hoạch

Tác tử lập kế hoạch đề nghị giữ Bài 07 trong một buổi. Phần tr. 5–20 lặp kiến thức hội tụ dạng bảng của Bài 06 và chứa một phác thảo chưa đủ chặt, nên được nén thành một cầu nối. Trọng tâm chuyển sang đặc trưng, MC/TD tuyến tính, Bellman chiếu, điều khiển và deadly triad. Kế hoạch 36 trang chính, ba trang bài tập dọc, 110 phút cốt lõi, 10 phút linh hoạt và 30 phút chữa bài đã được điều phối viên chấp nhận.

## Báo cáo ánh xạ nguồn ban đầu

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | `L07-02` | Nguồn dùng lịch $\varepsilon_k=1/k$ như thể tự đủ cho GLIE và chuyển luật số lớn của chính sách cố định sang dãy chính sách thay đổi. | lecture-07.pdf, tr. 5–20. | Không trình bày phác thảo này như chứng minh; chỉ nhắc kết quả dạng bảng có điều kiện. |
| nghiêm trọng | `L07-12`–`L07-19` | Nguồn gọi chung cập nhật theo đích là bán gradient. | lecture-07.pdf, tr. 32–35. | Gọi MC là gradient đầy đủ khi $G_t$ không phụ thuộc $w$; chỉ gọi TD là bán gradient. |
| nghiêm trọng | `L07-17`, `L07-24` | Điều kiện hội tụ thiếu chính sách, phân phối lấy mẫu và tính dừng. | lecture-07.pdf, tr. 27, 34–36. | Nêu riêng trường hợp iid và chuỗi Markov trộn; giới hạn TD ở on-policy với chính sách cố định. |
| nghiêm trọng | `L07-10` | Vector đặc trưng hành động trong nguồn ghép các khối có kích thước không rõ. | lecture-07.pdf, tr. 31. | Dùng một mã hóa khối nhất quán $x(s,a)=e_a\otimes\phi(s)\in\mathbb R^{mp}$. |
| trung bình | `L07-27` | Chuỗi A–E không tự bảo đảm tối đa ba bước. | Phiếu bài tập, tr. 2. | Nêu chân trời cưỡng bức hoặc bổ sung thời gian vào trạng thái. |
| trung bình | `L07-32` | Cách diễn đạt nguồn có thể bị hiểu thành cả ba thành phần luôn gây phân kỳ. | lecture-07.pdf, tr. 41. | Dùng “có thể làm một số thuật toán TD phân kỳ”. |
| trung bình | `L07-34` | Bound mẫu ở trang kết thiếu thiết lập và thước đo sai số. | lecture-07.pdf, tr. 44. | Bỏ bound; giữ bảng phạm vi của các kết luận đã xây dựng. |

## Báo cáo phản biện học thuật ban đầu

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | `L07-21`–`L07-24` | Phương trình Bellman chiếu dễ thành ký hiệu rời nếu thiếu $D$, $\Phi$, $P_\pi$, $r_\pi$ và giả thiết đủ hạng. | Phiếu bài tập, Bài 5 chỉ cho gợi ý $b-Aw$. | Định nghĩa toàn bộ đối tượng trước phương trình; nối $Aw=b$ với phép chiếu. |
| nghiêm trọng | `L07-28`–`L07-31` | Đặt Q-learning trước SARSA sẽ bỏ cầu nối từ TD theo chính sách. | SARSA dùng đúng mẫu mở rộng $(S,A,R,S',A')$ đã có từ Bài 06. | Dạy SARSA, tính một bước, rồi đổi đích sang cực đại của Q-learning. |
| trung bình | `L07-13` | “Return không chệch” có thể bị hiểu quá rộng. | $\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s)$ chỉ dưới đúng chính sách và return tồn tại. | Gắn phát biểu với chính sách cố định và không suy ra không chệch hữu hạn mẫu của $w$. |
| trung bình | `X02` | Phiếu gọi một lượt cập nhật là MC control nhưng không có bước cải thiện chính sách. | HW7 chỉ yêu cầu cập nhật $w$ trên quỹ đạo cố định. | Gọi đây là cập nhật giá trị hành động MC; ghi rõ chưa phải vòng control hoàn chỉnh. |
| trung bình | `L07-32`–`L07-34` | Công thức đúng riêng lẻ nhưng thiếu cầu nối từ khác chính sách sang bất ổn. | Q-learning dùng cực đại trong khi dữ liệu do hành vi sinh ra. | Đặt Q-learning ngay trước deadly triad và dùng ba câu chẩn đoán. |

## Kiểm tra số

### Bài 7

Return theo thứ tự $(D,0),(C,0),(B,0)$ là $(998,999,1000)$. Cập nhật tuần tự cho:

$$
w_1=(299.5,100.5,98.5)^T,
$$

$$
w_2=(339.7,120.6,118.6)^T,
$$

$$
w_3=(381.81,162.71,160.71)^T.
$$

Giá trị cuối là $\hat q(D,0)=1468.85$, $\hat q(C,0)=1087.04$, $\hat q(B,0)=705.23$.

### Bài 8

Ba cập nhật SARSA cho:

$$
w_1=(-0.2,0.6,-1.4)^T,
$$

$$
w_2=(-0.68,0.84,-1.64)^T,
$$

$$
w_3=(8.032,-2.064,1.264)^T.
$$

Giá trị cuối là $\hat q(D,0)=23.296$, $\hat q(C,1)=19.392$, $\hat q(D,1)=27.424$.

## Sai khác có chủ ý so với nguồn

1. Nén tr. 5–20 thành `L07-02` vì lặp Bài 06 và không đủ chặt để dùng như chứng minh.
2. Tách MC gradient đầy đủ khỏi bán gradient TD.
3. Bổ sung miền, kích thước, phân phối dừng, phép chiếu và điều kiện đủ hạng.
4. Đặt SARSA trước Q-learning để giữ thứ tự theo chính sách rồi khác chính sách.
5. Sửa deadly triad thành phát biểu khả năng, không phải kết quả tất định.
6. Bỏ bound mẫu ở tr. 44 vì nguồn thiếu thiết lập.
7. Không dạy chi tiết LSVI ở tr. 42 vì mệnh đề và trích dẫn không đủ để xây một cụm tự đủ.
8. Xem giới hạn ba bước của bài tập là chân trời cưỡng bức; nếu cần MDP dừng, trạng thái phải gồm chỉ số thời gian.

## Ngoại lệ

Không có ngoại lệ raster. Không có tài sản cốt lõi phụ thuộc mạng.

## Trạng thái rà soát

Bản nháp đầu đã được tạo để chuyển sang kiểm định storyboard và bốn vòng rà soát độc lập.

## Báo cáo kiểm định storyboard

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | `L07-04`–`L07-11` | Cụm đặc trưng đặt ví dụ miền sau thiết lập và công thức, nên chu trình chưa có ví dụ cụ thể trước hình thức hóa. | Bản nháp đặt thiết lập và mô hình ở `L07-07`–`L07-08`, còn ví dụ đầu tiên ở `L07-09`. | Dùng `L07-06` làm ví dụ số về chia sẻ tham số trước thiết lập tổng quát. |
| nghiêm trọng | `L07-12`–`L07-17` | Cụm MC đặt phép đạo hàm và thuật toán trước ví dụ số. | Bản nháp có gradient ở `L07-14`, thuật toán ở `L07-15`, ví dụ ở `L07-16`. | Đặt ví dụ hướng sửa ở `L07-14`, gradient ở `L07-15`, thuật toán và kiểm tra ở `L07-16`. |
| nghiêm trọng | `L07-18`–`L07-24` | TD chưa có cập nhật số trước bán gradient; Bellman chiếu đi từ đại số sang trực giác nên khó theo dõi. | Bản nháp mở trực tiếp bằng công thức ở `L07-19`; $b-Aw$ đứng trước hình học chiếu nhưng không có ví dụ đơn giản. | Thêm một cập nhật TD số ở `L07-19`; dùng ví dụ chiếu hai chiều ở `L07-22` trước công thức tổng quát `L07-23`. |
| nghiêm trọng | `L07-26`–`L07-33` | Cầu nối từ điều khiển theo chính sách sang khác chính sách và bộ ba bất ổn chưa tạo tình huống cụ thể trước khi phân loại. | Q-learning được nêu như công thức rời ở `L07-31`; `L07-32` mới giải thích ba cơ chế. | Viết `L07-31` như biến đổi từ SARSA, chỉ ra ba cơ chế trên cùng tình huống rồi mới gọi tên và phân loại ở `L07-32`. |
| trung bình | toàn bài | Bảng thời lượng theo cụm bị chồng lấn ở `L07-31` và không chỉ rõ 10 phút linh hoạt thuộc khoảng nào. | Cụm điều khiển và cụm bất ổn đều tính `L07-31`; tổng theo hàng không truy nguyên được về 110 + 10. | Chia lại thành các khoảng trang rời nhau, ghi riêng cốt lõi và linh hoạt, kiểm tổng 120 phút. |
| trung bình | `L07-24`, `L07-33` | Một số cụm có kết luận nhưng thiếu kiểm tra trực tiếp ngay sau ứng dụng. | Câu kiểm tra Bellman nằm tận `L07-35`; chẩn đoán deadly triad chưa buộc áp dụng vào Q-learning vừa học. | Thêm câu kiểm tra tại `L07-24` và `L07-33`; giữ `L07-35` làm kiểm tra tổng hợp. |

## Quyết định chỉnh sửa sau kiểm định storyboard

1. Giữ đủ 36 trang chính và ba trang dọc; không đổi `data-slide-id`.
2. Sửa `L07-06` thành ví dụ số về hai trạng thái dùng chung tham số. Cụm đặc trưng nay đi theo `L07-04` → `L07-05` → `L07-06` → `L07-07`–`L07-10` → `L07-11`.
3. Đổi vai trò `L07-14`–`L07-16`: ví dụ MC đứng trước gradient; thuật toán kết bằng câu kiểm tra và nối sang bài áp dụng `X02`.
4. Thêm cập nhật TD số ở `L07-19`, sau đó mới khái quát bán gradient và giao diện thuật toán ở `L07-20`.
5. Giữ $b-Aw$ ở `L07-21` như ứng dụng của cập nhật trung bình; bổ sung ví dụ chiếu hai chiều ở `L07-22` trước định nghĩa $\Pi_D$ ở `L07-23` và câu kiểm tra ở `L07-24`.
6. Viết lại `L07-31` thành đúng một biến đổi từ SARSA sang Q-learning; ba cơ chế xuất hiện trên cùng tình huống trước khi được phân loại tại `L07-32`. `L07-33` áp dụng lại phân loại cho Q-learning.
7. Chia thời lượng thành bảy khoảng không chồng lấn. Tổng cốt lõi là 110 phút; phần linh hoạt là 10 phút; ba bài dọc vẫn là 8 + 10 + 12 phút.
8. Rà lại hai trang lân cận của mọi vị trí đổi vai trò. Các câu nối `L07-12`–`L07-17`, `L07-18`–`L07-24` và `L07-29`–`L07-34` đã được cập nhật trong storyboard.

Các lỗi nghiêm trọng của vòng kiểm định storyboard đã được xử lý. Bản này chuyển sang bốn vòng rà soát độc lập; chưa coi mục này là kiểm định cuối.

## Hợp nhất bốn báo cáo độc lập

| Đề xuất | Quyết định | Cách xử lý |
|---|---|---|
| Sửa thứ tự tích Kronecker và không coi đó là mã hóa duy nhất. | chấp nhận | `L07-10` dùng $e_a\otimes\phi(s)$; `L07-27` được gọi rõ là đặc trưng ba chiều thiết kế trực tiếp cho $(s,a)$. |
| Nêu $\gamma=1$ cho hai bài tính. | chấp nhận | Bổ sung tại `L07-27`, `L07-30`, `X02` và `X03`. |
| Viết SARSA như thuật toán control với chính sách hiện hành. | chấp nhận | `L07-28`–`L07-29` nêu $\varepsilon$-greedy theo $\hat q(\cdot,\cdot,w)$, phá hòa, khởi tạo $S,A$, cập nhật chính sách qua $w$ và cảnh báo hội tụ. |
| Hạ mục tiêu Q-learning xuống phân biệt quy tắc đích. | chấp nhận | `L07-03` và outline được sửa; `L07-31` chỉ định nghĩa đích, miền cực đại, trường hợp kết thúc và so sánh trên mẫu `L07-30`. |
| Bỏ phát biểu hội tụ dạng bảng quá rộng. | chấp nhận | `L07-02` chỉ nhắc cập nhật và điều kiện phân tích riêng của Bài 06. |
| Tách $\mu$ của MC khỏi $d_\pi$ của TD và viết kỳ vọng có điều kiện. | chấp nhận | `L07-07`, `L07-13`, `L07-17`, `L07-34` và bảng ký hiệu đã đồng bộ. |
| Chỉ dùng đủ hạng để kết luận nghiệm tham số duy nhất. | chấp nhận | `L07-17`, `L07-23` và ghi chú `L07-24` phân biệt tồn tại dự đoán, khả nghịch và duy nhất của $w$. |
| Đặt trực giác Bellman trước $A,b$ và thêm điều kiện trực giao. | chấp nhận | Thứ tự mới là `L07-21` hình học, `L07-22` trực giao và $Aw=b$, `L07-23` điểm cố định chiếu. Storyboard và câu nối đã đổi theo. |
| Làm hai trang điều kiện hội tụ dễ học hơn. | chấp nhận | `L07-17` và `L07-24` dùng hai khối điều kiện; định nghĩa ổn định của $A$ được nêu ngắn trên trang và giải thích trong ghi chú. |
| Tăng cỡ chữ hiệu dụng của giả mã và bảng. | chấp nhận | Bảng dùng $0.94$ em trong trang có cỡ nền $0.82$ em; giả mã `L07-29` dùng $0.94$ em, cho cỡ hiệu dụng trên $0.75$ em. |
| Ẩn đáp số hai bài tính. | chấp nhận | Return, trọng số và dự đoán ở `X02`–`X03` nằm trong fragment. |
| Dùng $x(S,A)$ cho cập nhật giá trị hành động và giải thích $\varepsilon$. | chấp nhận | `X02` dùng đúng $x(S,A)$; ghi chú `L07-29` và `X03` nêu $\varepsilon=0.25$ không tham gia số học khi chuỗi đã cho. |
| Thu hẹp deadly triad và không hứa hội tụ cho bài kế tiếp. | chấp nhận | `L07-32`–`L07-33` giới hạn kết luận vào thiết lập học giá trị TD liên quan; `L07-36` nói rõ bảo đảm tuyến tính không tự chuyển sang mạng nơ-ron. |

Không có đề xuất nghiêm trọng hoặc trung bình nào bị từ chối. Giữ 36 trang chính và ba trang dọc; không đổi mã trang. Hai trang lân cận của các vùng `L07-07`–`L07-10`, `L07-17`–`L07-24` và `L07-27`–`L07-36` đã được rà lại về câu nối, ký hiệu và phạm vi kết luận.

## Trạng thái sau chỉnh sửa độc lập

Mọi lỗi nghiêm trọng đã được xử lý. Các thay đổi công thức và thuật toán cần qua một lượt tái kiểm tra toán học trước kiểm định cuối.

## Tái kiểm tra toán học và thuật toán

Tác tử rà toán độc lập xác nhận không còn lỗi từ mức trung bình trở lên. Các nội dung sau đã được kiểm tra lại: thứ tự $e_a\otimes\phi(s)$; cập nhật MC và TD; phương trình $Aw=b$ và điểm cố định Bellman chiếu; giao diện SARSA; đích Q-learning ở chuyển tiếp thường và chuyển tiếp kết thúc; toàn bộ số học của ví dụ TD, Bài 7 và Bài 8.

## Kiểm định cuối

- 39 mã trang duy nhất, 39 khối ghi chú và 39 mục storyboard; độ sâu `<section>` lớn nhất là 2.
- KaTeX nghiêm ngặt đọc 194 biểu thức, không có lỗi phân tích.
- Tám SVG hợp lệ về XML, có `role="img"`, `title`, `desc`; nhãn nhỏ nhất là 30 px.
- HTML và tám SVG trả HTTP 200 tại cổng 8765.
- Không có ảnh raster, tài nguyên mạng cốt lõi, mã trang, nhãn phân tuyến hoặc thời lượng lộ trên mặt trang và ghi chú.
- Cỡ chữ hiệu dụng của bảng và giả mã là khoảng 0,77 em, cao hơn ngưỡng 0,75 em.
- Năm tệp HTML/quy trình trong dự án Codex Slides khớp từng byte với bản trong kho.

Codex Slides đã được dùng làm dự án bền vững và kho Design Files, nhưng Codex Browser trong trình soạn thảo không khả dụng trong phiên này. Vì vậy chưa thể tuyên bố đã duyệt trực quan bằng Codex Slides hoặc kiểm tra tràn trang bằng Browser. Các kiểm tra RevealJS cục bộ, cấu trúc, công thức, đường dẫn và tài sản đã được thực hiện đầy đủ; giới hạn trực quan này không được che giấu.

## Vòng writer theo brief chỉnh sửa

### Mô hình và nhà cung cấp

Runtime planner, source reader, storyboard reviewer, năm reviewer và writer đều dùng `requested_model=observed_model=z-ai/glm-5.3-flash`, provider OpenRouter.

### Tóm tắt năm báo cáo theo trường bắt buộc

| Báo cáo | Mức độ cao nhất | Phát hiện chính | Xử lý |
|---|---|---|---|
| Góc nhìn sinh viên | trung bình | Thiếu phần thưởng ở ví dụ, đáp án phân mảnh và giải thích hệ số 2 | Đã bổ sung ở `L07-06`, `L07-27`, `L07-36`, `X01`; giữ `L07-07` đúng vị trí nguồn |
| Chuyên gia Học tăng cường | trung bình | Thiếu dữ liệu tương quan/không dừng, đối chiếu độ chệch–phương sai và lý do lược bảng phân loại nguồn | Đã sửa `L07-04`, `L07-25` và ghi lý do trong outline |
| Toán học và thuật toán | nhẹ | Cần nói rõ $e=2$, thứ tự tích Kronecker và quy ước mọi-lần-ghé | Đã sửa `L07-06`, ghi chú `L07-10`, `L07-16`; toàn bộ số học đạt |
| Phản biện học thuật và giảng dạy | trung bình | Cần phân biệt đích SARSA/Q-learning trên mẫu cụ thể và nối $\Pi_I$ với $\Pi_D$ | Đã sửa `L07-21`, `L07-31`; bác phát hiện sai về X02 sau khi tính lại |
| Kết nối và mạch viết | trung bình | Bảy cụm chưa được ánh xạ rõ vào sáu mạch; ranh giới phần và bài tập dọc cần ghi tường minh | Đã lập bản đồ M1–M6 trong outline/storyboard và giữ X01–X03 dọc trong M6 |

### Hai dương tính giả

1. **Tổng phút:** reviewer báo bảng thời lượng sai, nhưng tổng đúng là $7+23+21+30+3+19+17=120$ và chữa bài $8+10+12=30$; bảng không cần sửa. Đây là dương tính giả.
2. **X02/HW7:** reviewer nghi sai đáp số, nhưng kiểm tra lại: $q(C,0;w_1)=2\cdot299{,}5+100{,}5+98{,}5=798$, nên $w_2=(339{,}7;120{,}6;118{,}6)$ và dãy hiện tại đúng. Đây là dương tính giả; đáp số X02 giữ nguyên. X03 cũng đúng với các sai số $-2;\,-1{,}2;\,14{,}52$.

### Nguồn tr. 42

Nguồn tr. 42 có nghi vấn về ký hiệu $H^3/H^4$ trong khai triển; deck đã lược phần này và không đưa khẳng định mới về nó lên mặt trang hay ghi chú.

### Kết quả writer

- HTML: đổi ranh giới sáu `<section>` ngoài thành sáu mạch M1–M6 đúng ranh giới brief; giữ 39 `data-slide-id` và thứ tự; sửa cục bộ `L07-02`, `L07-03`, `L07-04`, `L07-06`, `L07-10`, `L07-16`, `L07-17`, `L07-21`, `L07-25`, `L07-26`, `L07-27`, `L07-31`, `L07-34`, `L07-36`, `X01`; không đổi số học X02/X03; không tách `L07-29`; không di chuyển $J_\mu$ khỏi `L07-07`.
- Outline: sáu mạch đúng ranh giới, danh mục đủ 39 mã trang, tiên quyết đại số tuyến tính, lý do bỏ bảng phân loại tr. 4, bảy cụm trong sáu mạch.
- Storyboard: bản đồ sáu mạch với chức năng/kết nối vào/đầu ra/cụm/trang, hàng chữa bài 30 phút ngoài 120 phút, câu nối `L07-03` sửa theo ba trục, tổng 120+30 giữ đúng.
- Chưa tuyên bố render hoặc Codex Slides ở lượt writer.

## Tái kiểm và kiểm định bàn giao ngày 30-08-2026

- Hai tác tử chỉ đọc tái kiểm sau writer đều chạy qua OpenRouter với `requested_model=observed_model=z-ai/glm-5.3-flash`. Tác tử toán học tính lại độc lập X02, X03 và toàn bộ ví dụ số; không có lỗi chặn, nghiêm trọng hoặc trung bình. Tác tử kết nối xác nhận sáu mạch M1–M6, 39 mã trang, độ sâu 2 và các ranh giới phần đều nối được.
- Hai dương tính giả được giữ làm bằng chứng: tổng thời lượng chính bằng 120 phút; X02 đúng vì $q(C,0;w_1)=798$.
- Sau kiểm tra ảnh, `L07-27`, `L07-31` và `X01` được rút gọn cục bộ để chừa khoảng an toàn ở mép dưới. Không đổi công thức, kết quả số, thứ tự hoặc vai trò trong mạch.
- Kiểm tra tĩnh đạt: sáu `<section>` ngoài, 39 `data-slide-id` duy nhất, 39 ghi chú, đủ 39 mã trong outline và storyboard; tám SVG phân tích XML được, có `role="img"`, `title`, `desc`; mọi tham chiếu cục bộ tồn tại; không có ảnh raster hoặc phụ thuộc mạng cốt lõi.
- Lệnh `python3 -m reloadserver 8765` không khả dụng trong môi trường. Dùng bản sao webroot an toàn không chứa `.env` với `python3 -m http.server 8765`; Chromium duyệt đủ 39 trang ở 1280 × 720 và 800 × 600, tạo 78 ảnh kiểm tra, không có lỗi console, lỗi trang, yêu cầu hỏng hoặc lỗi điều hướng bàn phím. Cảnh báo hình học tự động còn lại chỉ đến từ hộp bao KaTeX và tiêu đề bị biến đổi theo tỉ lệ; đối chiếu trực tiếp toàn bộ ảnh không thấy tràn hoặc chồng lấn.
- Bản cuối đã được tự kiểm theo `no-ai-slop/eval.md`: không còn lời dẫn rỗng, câu hỏi tu từ, khẩu hiệu hoặc kết luận lặp. Rà theo Quill xác nhận thuật ngữ, ký hiệu và câu chuyển liên tục; không tạo `quill.json`.
- Dự án Codex Slides bền vững `20260824191033-chuy-n-lecture-7-h-m-x-p-x-trong-h-c-t-n-6jd4` vẫn ở trạng thái draft với 0 trang dựng. Năm Design Files `lecture-07-xap-xi-ham.html`, `outline.md`, `storyboard.md`, `review-log.md`, `note-for-author.md` đã được đồng bộ và đọc lại khớp chính xác với kho. Codex Browser không có trong phiên nên không thể duyệt trực quan bằng giao diện Codex Slides; kiểm tra Chromium cục bộ là bằng chứng trực quan chính.

## Giai đoạn ghi chú bài giảng — 03-09-2026

### Phạm vi và điều phối

- Ghi chú dùng nguồn chính `RL-hk2-2025-2026/lecture-07.pdf` (45 trang) và phiếu `resources/hw07-function-approximation.pdf` (8 bài). Không có code demo trong nguồn.
- Reader DeepSeek lập kế hoạch bằng `plan/12/600/16000`, phân tích nguồn bằng `source/20/600/20000`, và hợp nhất phạm vi bằng `recheck/8/600/16000`. Runtime thành công đều trả `requested_model=observed_model=deepseek/deepseek-v3.2`, provider `OpenRouter`.
- Writer GLM tạo bản đầu bằng `write/20/600/32000`; một phản hồi `finish_reason=error` được cầu nối phục hồi, rồi hoàn tất ở vòng 8. Runtime trả `requested_model=observed_model=z-ai/glm-5.3-flash`, provider `OpenRouter`.
- Phạm vi được chấp nhận gồm 16 chủ đề: 12 cốt lõi, một cầu nối Bài 06, hai chủ đề bổ sung và một chủ đề thực hành. Phần chính 120 phút; chữa bài 30 phút. Tr. 5–20 chỉ là cầu nối ngắn; kết quả MDP tuyến tính tr. 42 chỉ nêu hướng nghiên cứu; không thêm ví dụ ngoài nguồn.

### Năm báo cáo độc lập cho bản ghi chú đầu

| Vai rà | Mức độ cao nhất | Phát hiện và bằng chứng | Quyết định |
|---|---|---|---|
| Góc nhìn sinh viên — GLM | nghiêm trọng | Bài 8 sai ngay từ $w_1$; ký hiệu $v_{\hat{}}$, $q_{\hat{}}$ khó đọc; kết luận đứng trước phần thực hành. | Chấp nhận; tính lại toàn bộ Bài 8, chuẩn hoá thành $\hat v$, $\hat q$, chuyển kết luận xuống cuối. |
| Chuyên gia Học tăng cường — DeepSeek | nghiêm trọng | Cập nhật và đích điều khiển cần phân biệt đánh giá với cải thiện chính sách; phạm vi kết quả hiện đại bị nói rộng hơn thiết lập nguồn. | Chấp nhận; đổi tên Bài 7 thành một bước đánh giá trong quá trình điều khiển và thu hẹp kết quả hiện đại. |
| Toán học và thuật toán — DeepSeek | nghiêm trọng | Bài 8 sai số học; lời giải gradient có chỗ giữ ký hiệu tạm; số chiều lớp hàm thiếu điều kiện hạng. | Chấp nhận; tự tính lại từ mẫu gốc, viết gradient đầy đủ và sửa số chiều thành $\operatorname{rank}(\Phi)\le d$. Bác đáp số thay thế $w_3=(7.52,-2.24,1.04)$ vì không khớp phép cập nhật trực tiếp. |
| Phản biện học thuật và giảng dạy — DeepSeek | nghiêm trọng | Cầu nối giữa kết quả tuyến tính, thực hành và kết luận chưa đúng thứ tự; một số bảo đảm thiếu giới hạn thiết lập. | Chấp nhận; dùng thứ tự bộ ba bất ổn → MDP tuyến tính → thực hành → kết luận và gắn giả thiết vào từng bảo đảm. |
| Kết nối và mạch viết — GLM | nghiêm trọng | Trùng mã `lec-07-topic-05`, tên chủ đề và kết nối vào–ra của chủ đề 14–16 chưa khớp; tiếng Anh dày. | Chấp nhận; sửa thành 16 mã duy nhất, đồng bộ bản đồ chủ đề, câu nối và thuật ngữ tiếng Việt. |

Các lượt GLM hoàn tất ở vòng 3. Reviewer DeepSeek ban đầu đọc nhiều tệp đã chạm giới hạn gọi công cụ ở 5 hoặc 8 vòng. Lượt chạy lại chỉ cấp đúng một note và yêu cầu một lần đọc đã hoàn tất mà không đổi model. Không dùng worker mặc định thay thế.

### Chỉnh sửa và quyết định

- Bài 8 được tính lại: $w_1=(-0.2,0.6,-1.4)^\top$, $w_2=(-0.68,0.84,-1.64)^\top$, $w_3=(8.032,-2.064,1.264)^\top$; các giá trị cuối là $23.296$, $19.392$, $27.424$.
- Lời giải gradient TD dùng $e(w)=R_{t+1}+\gamma x(S_{t+1})^\top w-x(S_t)^\top w$; bước hạ gradient đầy đủ giữ $e(w)[x(S_t)-\gamma x(S_{t+1})]$, còn TD bỏ số hạng tại trạng thái kế.
- Bỏ khẳng định độ phức tạp mẫu $\tilde O(d/\varepsilon^2)$ và các suy rộng về tối ưu cực tiểu–cực đại vì nguồn không cung cấp thiết lập đủ.
- Đồng bộ ký hiệu đặc trưng thành $x$, chuẩn hoá $\hat v$, $\hat q$, và chuyển phần kết luận xuống sau hai bài tính tay.
- Hai lượt writer sửa rộng `write/20/600/20000` và `write/12/600/12000` dừng ở `finish_reason=length` trước khi ghi. Điều phối viên không tăng tiếp ngân sách; các sửa được chia thành khối hẹp, kiểm diff và giao reviewer độc lập tái kiểm. Kinh nghiệm này đã được mã hoá thành preset `patch/6/300/7000` trong commit `95169a3`.

### Tái rà sau chỉnh sửa

- Reviewer toán DeepSeek dùng nguyên preset `recheck/6/600/10000`, chỉ đọc note một lần và hoàn tất ở vòng 2 sau 128,6 giây. Runtime: `requested_model=observed_model=deepseek/deepseek-v3.2`, provider `OpenRouter`. Báo cáo xác nhận ký hiệu, gradient MC/TD, Bellman chiếu, giả thiết hội tụ và toàn bộ số học Bài 7–8 đúng; không còn lỗi chặn bàn giao hoặc nghiêm trọng.
- Reviewer mạch GLM dùng `recheck/6/600/10000`, chỉ đọc note một lần và hoàn tất ở vòng 2 sau 57,3 giây. Runtime: `requested_model=observed_model=z-ai/glm-5.3-flash`, provider `OpenRouter`. Báo cáo xác nhận 16 chủ đề, thứ tự, tổng 120 phút và kết luận sau thực hành; sáu lỗi nhẹ về tên, chỉ số và chính tả đã được sửa. Nhận xét ngày tháng là dương tính giả: tháng 4-2026 đã qua tại thời điểm rà tháng 9-2026.
- Bản cuối có 16 mã chủ đề duy nhất và 17 bộ `exercise`–`hint`–`solution`; chỉ dùng `$...$`, `$$...$$`. Nội dung đã tự kiểm theo `no-ai-slop/eval.md`; rà Quill xác nhận thứ tự và thuật ngữ liên tục, không tạo `quill.json`.

### Kiểm định trình xem ghi chú

- Lệnh bắt buộc `python3 -m reloadserver 8765` thất bại với `/usr/bin/python3: No module named reloadserver`.
- Dùng bản sao webroot cô lập trong `/tmp`, không chứa `.env`, và máy chủ `python3 -m http.server 8765 --bind 127.0.0.1` làm phương án dự phòng.
- Chromium duyệt từ liên kết duy nhất trên `index.html` ở 1280 × 720 và 390 × 844. Cả hai khung có 397 biểu thức KaTeX, 17 bài tập, 17 lời giải, 34 khối đóng/mở; không có lỗi KaTeX, console, trang, tài nguyên, tràn ngang hoặc phần tử tràn ngoài vùng chứa. Phím Enter mở được khối lời giải.
- Ảnh toàn trang ở hai kích thước đã được điều phối viên xem trực tiếp. Một công thức đặc trưng nội dòng ban đầu gây tràn ở 390 px; sau khi chuyển thành công thức khối và rút nhãn sang tiếng Việt, kiểm định chạy lại đạt.
- Codex Slides không chạy được trong môi trường hiện tại vì Node.js là `v18.19.1`, thấp hơn yêu cầu Node.js 20 của tiện ích. Vì vậy không tuyên bố đã rà bản ghi chú bằng Codex Slides; bằng chứng trực quan là hai lượt Chromium cục bộ.

## Đồng bộ deck sau khi chốt ghi chú — 03-09-2026

- Reviewer mạch GLM đối chiếu `lecture-note.md` với `lecture-07-xap-xi-ham.html` bằng `review/8/600/12000`, hoàn tất ở vòng 2 sau 166,5 giây. Runtime trả `requested_model=observed_model=z-ai/glm-5.3-flash`, provider `OpenRouter`. Công cụ đọc giới hạn 400 dòng mỗi lượt nên báo cáo chỉ bao phủ 400 dòng đầu của note nhưng đọc đủ deck; điều phối viên không dùng báo cáo này làm bằng chứng cho phần note còn lại.
- Báo cáo xác nhận toàn bộ số học trên 39 trang đúng. Một lỗi nghiêm trọng được chấp nhận: note phát biểu lại hội tụ dạng bảng rộng hơn phạm vi đã duyệt cho `L07-02`. Note đã được hạ thành cầu nối điều kiện, không lặp phác thảo tr. 5–20. Hai lỗi trung bình được sửa: phát biểu phương sai TD được giới hạn bằng “thường” trong thiết lập quen thuộc; ký hiệu chính sách tham lam ở `L07-26` đổi từ $g_w$ sang $\pi_w$ để khớp note. Hai lỗi nhẹ được sửa bằng cách thêm $\mu$ và dùng cùng mã hoá khối $e_a\otimes\psi(s)$.
- Reviewer toán/RL DeepSeek tái kiểm vùng note vừa đổi bằng `recheck/6/600/10000`, hoàn tất ở vòng 2 sau 63,0 giây. Runtime trả `requested_model=observed_model=deepseek/deepseek-v3.2`, provider `OpenRouter`; không còn lỗi nghiêm trọng. Đề xuất thêm một kết luận phương sai bị chặn không được áp dụng vì nguồn không cung cấp đủ giả thiết và phát biểu hiện tại đã đúng phạm vi.
- Không đổi số trang, thứ tự, ranh giới phần hoặc luận điểm trung tâm. Deck vẫn có sáu `<section>` ngoài, 39 mã trang duy nhất, 39 ghi chú và tám SVG. Tám SVG phân tích XML được, có `role="img"`, `title`, `desc`; không có ảnh raster hoặc tài nguyên mạng.
- Dùng lại webroot cô lập tại cổng 8765. Chromium duyệt đủ 39 trang ở 1280 × 720 và 800 × 600: không lỗi console, KaTeX, tràn chữ, chồng lấn hoặc phần tử vượt khung. Ảnh `L07-26` ở hai kích thước đã được điều phối viên xem trực tiếp; ký hiệu $\pi_w$ hiển thị đúng.
- `reloadserver` và Codex Slides có cùng giới hạn đã ghi ở pha note. Không tuyên bố đã rà thay đổi này bằng Codex Slides.

## Bổ sung ánh xạ ghi chú–trang chiếu — 04-09-2026

- Reader DeepSeek V4 Flash đề xuất ánh xạ 16 topic phủ đủ 39 slide. Runtime `requested_model=observed_model=deepseek/deepseek-v4-flash-0731`, provider `OpenRouter`, reasoning none.
- Writer GLM đã thêm cùng bảng ánh xạ vào outline/storyboard. Runtime `requested_model=observed_model=z-ai/glm-5.3-flash`, provider `OpenRouter`, reasoning minimal.
- HTML được gắn 39 `data-note-topic-id`, mỗi slide đúng một topic; cả 16 topic đều xuất hiện. Không đổi số trang, thứ tự, nội dung, công thức hoặc SVG.
- Tái rà mạch GLM: PASS, chỉ hai nhận xét nhẹ không cần sửa.
- Tái rà chuyên môn DeepSeek nêu một vấn đề trung bình ở `L07-34` vì mặt trang thiên về phạm vi lý thuyết/topic-12.
- Quyết định điều phối viên (không đổi): `data-note-topic-id` gắn cho toàn bộ slide kể cả notes; notes `L07-34` chứa duy nhất phần kết quả MDP tuyến tính và nguồn tr. 42–43, nên dùng topic-14 để giữ ánh xạ hai chiều; topic-12 đã có `L07-35`–`L07-36`; không thêm trang bổ sung vì sẽ mở rộng nhánh ngoài tuyến chính.
- Không còn lỗi chặn bàn giao hoặc nghiêm trọng.

## Tái kiểm cuối ánh xạ — 04-09-2026

- Chromium duyệt lại đủ 39 trang ở 1280×720 và 800×600: 39 mã trang duy nhất, 39 `data-note-topic-id`, đủ 16 chủ đề, không lỗi KaTeX, console, tài nguyên, bàn phím hoặc phần tử vượt khung trang hiện tại.
- Ba Design Files `lecture-07-xap-xi-ham.html`, `outline.md`, `storyboard.md` đã được ghi lại trong dự án Codex Slides `20260824191033-chuy-n-lecture-7-h-m-x-p-x-trong-h-c-t-n-6jd4` và đọc lại khớp từng byte với kho.
- Codex Slides trả handoff tới Design Files nhưng Codex in-editor Browser không có trong phiên này. Không tuyên bố đã rà trực quan bằng giao diện đó; ảnh Chromium cục bộ là bằng chứng hiển thị cuối.

## Rà soát từng trang và biên tập lại — 02-10-2026

Yêu cầu của người dùng: duyệt lần lượt từng trang Bài 07; với mỗi trang xác định trang muốn nói gì, vấn đề còn lại và đề xuất sửa; sửa để tiêu đề ngắn gọn, học thuật, mạch lập luận chặt, khái niệm không xuất hiện đột ngột; duyệt lại theo góc nhìn sinh viên; xong mỗi trang thì sửa mục ghi chú bài giảng tương ứng, gắn bài lên `index.html`, commit và push theo từng trang.

Vai trò (bằng chứng: lệnh gọi công cụ của phiên chính): điều phối là phiên chính, Claude Code, Opus 5.5, lập bảng rà soát sau khi đọc deck, ghi chú, dàn bài, storyboard, nguồn 45 trang và phiếu bài tập; biên tập là một Agent `fork` (kế thừa Opus 5.5 của phiên), tác tử duy nhất ghi tệp, được tiếp tục bằng SendMessage cho từng trang; hai tác tử rà soát chỉ đọc (Agent `fork`): toán học và RL; mạch lập luận, góc nhìn sinh viên kèm no-ai-slop Detect. Mức effort của phiên không xác nhận được từ trong phiên. Phiên điều phối khởi động lại trong lúc sửa L07-07: tác tử biên tập đầu bị ngắt (bốn sửa rà soát của L07-07 đã ghi vào cây làm việc), không tiếp tục được bằng SendMessage; từ đó dùng một tác tử biên tập fork mới (Opus 5.5) và hai tác tử rà soát fork mới cùng vai. Công cụ kiểm và ảnh chụp chuyển sang thư mục làm việc `.lec07-work/` ở gốc repo, bị `.gitignore` bỏ qua, xóa khi xong.

Quy ước dùng chung với Bài 05–06: "lợi tức" thay "return"; "mục tiêu" (mục tiêu cập nhật) thay "đích", giữ "chính sách đích"; "Sarsa", "$\varepsilon$-tham lam"; tiêu đề không viết tắt "MC"; trang kiểm tra có tiêu đề "Kiểm tra …"; trang thuật toán "Thuật toán …". Mỗi commit gồm deck, mục ghi chú bài giảng tương ứng và planning của đúng trang đó.

### Bước 0: chuyển sang hệ CSS dùng chung

Deck dùng `class="reveal lecture-deck"`; bỏ các luật CSS cục bộ trùng `lecture-slide.css` (cỡ chữ trang, màu tiêu đề, `.box`, `.grid2`, `.grid3`, `.card`, `.figure`, `.math-large`, `.check`, `.note-source`, bảng). Giữ tạm `.answer`, `.codebox`, `.compact`, `.warn`. Thêm `text-transform:none` cho KaTeX trong `h2` (tiêu đề L07-22 trước đó hiện "AW = B"). Bỏ plugin Markdown, giống Bài 06. L07-25 dùng `figure short`; X01 thu khoảng cách dọc cục bộ. Không đổi chữ.

Kiểm trình duyệt (Playwright, `reloadserver` cổng 8766, 39 trang, 1600×900 và 390×844): không lỗi console, không `.katex-error`, không yêu cầu mạng ngoài, không cuộn ngang. L07-32 hết tràn 46px nhờ luật `.figure` dùng chung. L07-17 còn đè chân trang 15px (trước là 7px), xử lý ở bước của trang này. Ảnh đã xem: L07-22, L07-32.

Quy ước số và vector của lượt này: dấu phẩy thập phân; vector có thành phần thập phân viết thành phần cách nhau bằng dấu chấm phẩy, ví dụ $(1;0{,}5)^T$; trong cùng một trang, mọi vector dùng cùng cách viết. Áp dụng từ L07-06; các trang còn dùng dấu phẩy phân tách (L07-14, L07-19, L07-30, X02, X03) được sửa khi tới lượt.

### Bảng từng trang

| Mã trang | Trang muốn nói gì | Vấn đề | Đề xuất và thay đổi | Quyết định | Thay đổi ghi chú bài giảng |
|---|---|---|---|---|---|
| L07-01 | Tên bài và nội dung chính | Thiếu dòng bài và học phần, tác giả nguồn, liên kết ghi chú như L06-A01; phụ đề liệt kê thuật ngữ rời ("sai phân thời gian và điều khiển") | Tiêu đề giữ "Xấp xỉ hàm trong Học tăng cường". Thêm "Bài 07 · Học tăng cường", dòng nội dung "Xấp xỉ tuyến tính theo đặc trưng, Monte Carlo, sai phân thời gian (TD), Sarsa và Q-learning", học kỳ, tác giả bài giảng nguồn, liên kết ghi chú bài giảng. Ghi chú diễn giả: một cập nhật đổi nhiều dự đoán; bảo đảm hội tụ dạng bảng phải xét lại; nguồn tr. 1, 21–23 (bỏ tr. 2–4 vì mục lục và bảng phân loại không dùng ở trang này). Thêm thẻ Bài 7 vào `index.html` với hai liên kết bài giảng và ghi chú | sửa | Tiêu đề "Bài 07. Xấp xỉ hàm trong Học tăng cường"; thêm dòng học phần và đoạn giới thiệu (lớp tuyến tính, MC và TD cho dự đoán, Sarsa và mục tiêu Q-learning, điều kiện bảo đảm) |
| L07-02 | Kết quả dạng bảng của Bài 05–06 và thay đổi khi dùng hàm tham số | Tiêu đề "Cầu nối từ bài toán dạng bảng" chung chung; câu "đã xây dựng … cùng các điều kiện phân tích riêng; tiên quyết gồm cả Q-learning" rối; ba điểm đối chiếu thuật toán của nguồn tr. 3 chỉ có trong ghi chú L07-03; ghi chú diễn giả là bình luận về nguồn | Cầu nối từ bài toán dạng bảng → Từ bảng giá trị đến hàm xấp xỉ. Thẻ "Bài 05–06": một giá trị riêng cho mỗi trạng thái hoặc cặp; hội tụ cần thăm mọi trạng thái (hoặc cặp) vô hạn lần, Robbins–Monro, GLIE với điều khiển Monte Carlo và Sarsa. Thẻ "Bài này": $\hat v$, $\hat q$ dùng chung $w$; một cập nhật đổi ước lượng ở nhiều trạng thái nên lập luận theo từng ô không áp dụng trực tiếp. Hộp: danh sách ba điểm đối chiếu theo tr. 3, bootstrap giải thích là mục tiêu chứa ước lượng hiện tại. Nhãn thẻ viết đậm đầu đoạn để trang vừa khung. Ghi chú diễn giả: lập luận dạng bảng dựa vào ước lượng riêng của từng cặp; dự đoán và điều khiển; bootstrap của TD(0) Bài 05; nguồn tr. 3, 5–20. Outline: ánh xạ tr. 3 sang trang này | sửa | Mục topic-13 thành "## 1. Mở đầu" với "### 1.1. Từ bảng giá trị đến hàm xấp xỉ"; viết lại theo mặt trang, thêm ba điểm đối chiếu và dự đoán/điều khiển; bỏ đoạn giới hạn bảng tra trùng mục sau; bài kiểm tra GLIE bỏ tham chiếu "Bước 1", "Bước 4" của phác thảo nguồn; bản đồ chủ đề đổi tên mục |
| L07-03 | Phạm vi và kết quả học tập của bài | Tiêu đề "Kết quả học tập" không có danh sách nội dung như L05-A02, L06-A02; bốn thẻ dùng viết tắt "MC", "SARSA" và mục tiêu chung chung ("Giải thích phương trình Bellman chiếu", "Triển khai SARSA"); ghi chú diễn giả lặp "ba trục" nay đã ở L07-02 | Kết quả học tập → Nội dung và mục tiêu. Bố cục theo L06-A02: trái danh sách sáu phần (năm phần nội dung và bài tập), phải thẻ "Mục tiêu học tập" với năm mục tiêu kiểm tra được. Ghi chú diễn giả: thứ tự dự đoán trước điều khiển, chuỗi năm trạng thái của Bài 06 cho ví dụ điều khiển và bài tập, phạm vi không chứng minh hội tụ Sarsa/Q-learning với xấp xỉ hàm và không xét actor-critic; nguồn tr. 2–4, 21–44. Outline: mục tiêu đổi thành năm mục khớp mặt trang | sửa | Chuyển mục "Mục tiêu và kiến thức tiên quyết" ở đầu ghi chú vào "### 1.2. Nội dung và mục tiêu" (cùng chỗ Bài 06 đặt mục tiêu, tránh hai danh sách mục tiêu); danh sách mục tiêu khớp mặt trang; tiên quyết ghi Bài 03–06, dùng "Sarsa" |
| L07-04 | Vì sao bảng tra không đủ khi không gian lớn | Tiêu đề dài, là câu khẳng định; bốn ý tách bộ nhớ và số mẫu thành hai dòng nhưng thiếu câu về ưu điểm của bảng (nguồn tr. 23); ý dữ liệu viết tắt "RL", "iid" chưa giải thích; câu hỏi trộn "trạng thái chưa từng gặp" với "lân cận"; ghi chú diễn giả chỉ một câu và dẫn "lecture-07.pdf" | Bảng tra không mở rộng theo không gian trạng thái → Giới hạn của bảng tra. Câu mở: bảng $V\approx v_\pi$, $Q\approx q_\pi$ dễ hiểu, dễ phân tích nhưng khó mở rộng (tr. 23). Ba ý theo tr. 22: không gian lớn hay liên tục; không tổng quát hóa; dữ liệu không độc lập cùng phân phối (iid) và không dừng, kèm lý do (mẫu trong lượt phụ thuộc nhau, phân phối trạng thái đổi theo chính sách). Câu hỏi: cập nhật ô của $s$ thay đổi gì ở ô của trạng thái gần $s$; đáp án "Không thay đổi; mỗi ô được cập nhật độc lập". Ghi chú diễn giả: phân biệt giới hạn bộ nhớ/số mẫu với thiếu tổng quát hóa; khó khăn thứ ba dẫn tới giả thiết lấy mẫu; câu nối sang hàm có tham số | sửa | Mục topic-01 thành "## 2. Nhu cầu xấp xỉ hàm" với "### 2.1. Giới hạn của bảng tra"; viết lại theo ba khó khăn trên mặt trang; chuyển đoạn hai lợi ích sang chủ đề chia sẻ tham số (đã có ở đó); bỏ "i.i.d."/"RL"; bài kiểm tra đổi thành so sánh số đại lượng cần học và cái giá của dùng chung tham số; bản đồ chủ đề đổi tên mục |
| L07-05 | Ý tưởng thay bảng bằng hàm có tham số | Tiêu đề "Một vector tham số thay cho nhiều ô" mô tả hình hơn là gọi tên khái niệm; mặt trang chưa viết $\hat v\approx v_\pi$, $\hat q\approx q_\pi$; thiếu ba lợi ích của nguồn tr. 23; hộp nói về "trạng thái chưa xuất hiện đúng dạng" mà không nêu hệ quả dẫn sang trang sau; alt hình chung chung | Một vector tham số thay cho nhiều ô → Hàm giá trị có tham số. Câu mở với $\hat v(s,w)\approx v_\pi(s)$, $\hat q(s,a,w)\approx q_\pi(s,a)$, $w\in\mathbb R^d$ dùng chung; giữ hình, alt mô tả hai khối; ba lợi ích theo tr. 23 thành hai dòng; hộp nối sang L07-06: một cập nhật có thể làm thay đổi dự đoán ở nhiều trạng thái. Ghi chú diễn giả: $x(s)$ định nghĩa ở trang sau; $d$ thường nhỏ hơn số trạng thái nhưng không bắt buộc; dự đoán ở trạng thái mới chưa chắc đúng; nguồn tr. 23. SVG `tabular-vs-parametric.svg` vẽ lại: nhãn lớn hơn, hộp "đặc trưng x(s)", nhãn $w$ trên mũi tên tới $\hat v(s,w)$, tiêu đề hộp "Hàm có tham số" | sửa | Mục topic-02 thành "## 3. Hàm có tham số dùng chung" với "### 3.1. Hàm giá trị có tham số"; ký hiệu $v_\pi$, $q_\pi$ thay $V^\pi$, $Q^\pi$; ba lợi ích, ghi chú về $x(s)$, $d$ và dự đoán ở trạng thái mới; câu về cập nhật làm đổi nhiều dự đoán và bộ ba bất ổn; bản đồ chủ đề đổi tên mục |
| L07-06 | Một cập nhật tại $s$ đổi dự đoán ở trạng thái khác qua $w$ dùng chung | Tiêu đề mô tả sự việc, không gọi tên khái niệm; quy tắc $\Delta w=\alpha e\,x(s)$ và "sai số mẫu giả định $e$" xuất hiện đột ngột; $\alpha=0{,}1$ không có trong dữ kiện; chưa nêu công thức mức lan; hình dùng $s_t$, $s_1$–$s_3$ không khớp ví dụ $s$, $s'$; ghi chú dẫn tr. 31 không liên quan | Một cập nhật đổi hai dự đoán → Tổng quát hóa qua tham số dùng chung. Câu mở nêu $\hat v(s,w)=x(s)^Tw$ và quy tắc sửa khi dự đoán thấp hơn mục tiêu một lượng $e$; dữ kiện đủ ($\alpha=0{,}1$); vector viết với dấu chấm phẩy; ba kết quả xếp dòng; hộp: $\Delta\hat v(s')=\alpha e\,x(s')^Tx(s)$ tỉ lệ với tích vô hướng. SVG `shared-parameter-effect.svg` vẽ lại theo đúng ví dụ (mẫu tại $s$, $e=2$, $\Delta w=\alpha e\,x(s)$, $w$ dùng chung, $\hat v(s)$: +0,4, $\hat v(s')$: +0,3), dạng dọc để đặt cạnh phép tính; nhãn khoảng 0,8 cỡ chữ thân. Ghi chú diễn giả: nguồn gốc quy tắc ở phần Monte Carlo, phép tính, sai lệch cũng lan, trường hợp trực giao; nguồn tr. 23, 32 | sửa | Thêm "### 3.2. Tổng quát hóa qua tham số dùng chung" với ví dụ và công thức lan truyền; bài kiểm tra $x(s_1)=x(s_2)$ (nhập nhằng, trùng L07-11) thay bằng bài tính $\Delta\hat v$ cho đặc trưng trực giao và tích vô hướng âm |
| L07-07 | Phát biểu bài toán dự đoán khi dùng hàm xấp xỉ | Tiêu đề "Thiết lập dự đoán theo chính sách" chung; $\mu$ gắn với "mục tiêu MC" trước khi có Monte Carlo; chưa nói $J_\mu$ dùng để làm gì và $v_\pi$ chưa biết; "quy trình quyết định Markov"; ghi chú dẫn tr. 32–36 rộng | Thiết lập dự đoán theo chính sách → Bài toán dự đoán với hàm xấp xỉ. Hai dòng thiết lập (MDP viết đầy đủ, phần thưởng bị chặn, $0\le\gamma<1$ hoặc mọi lượt kết thúc với xác suất 1; đặc trưng, tham số, dự đoán); "Chọn $w$ để $\hat v(\cdot,w)$ gần $v_\pi$" với $J_\mu$; $\mu$ là phân phối của các trạng thái dùng để học, thường là tần suất trạng thái khi chạy $\pi$; CSS cục bộ thu khoảng cách dọc để vừa khung; hộp: $v_\pi$ chưa biết nên phần sau thay $v_\pi(S_t)$ bằng mục tiêu cập nhật tính từ mẫu. Ghi chú diễn giả: đổi $\mu$ đổi nghiệm khi lớp hàm không chứa $v_\pi$; trường hợp liên tục; phân biệt $d_\pi$; nguồn tr. 23, 27, 34, $J_\mu$ bổ sung theo Sutton–Barto §9.2 | sửa | Mục topic-03 thành "## 4. Bài toán dự đoán và xấp xỉ tuyến tính" với "### 4.1. Bài toán dự đoán với hàm xấp xỉ"; nội dung cũ đặt dưới "### 4.2. Xấp xỉ tuyến tính" để viết lại ở bước L07-08; hai đoạn sẽ chuyển ở bước sau: khác biệt với học có giám sát sang mục của L07-12, mã hóa $e_a\otimes\psi$ sang mục của L07-10 (không dùng chú thích HTML vì trình xem hiển thị chúng thành chữ); bản đồ chủ đề đổi tên mục và nguồn |
| L07-08 | Định nghĩa xấp xỉ tuyến tính cho $\hat v$ và $\hat q$ | Thiếu $\hat q$ tuyến tính (nguồn tr. 24 có cả hai); không có câu nối từ tiêu chí $J_\mu$ sang chọn lớp hàm; ghi chú diễn giả chỉ nói kích thước; hình có nhiều lề trắng, nhãn kết quả "v̂" thiếu đối số | Giữ tiêu đề "Xấp xỉ tuyến tính". Câu mở: lớp hàm cho $\hat v$ là lớp tuyến tính theo tham số; công thức $\hat v=x(s)^Tw$, $\hat q=x(s,a)^Tw$; dòng kích thước $x(s),w\in\mathbb R^d$, tích là một số, $\nabla_w\hat v=x(s)$; gọi tên các lớp khác (nguồn tr. 25–26) không xét trong bài. `linear-pipeline.svg`: thu `viewBox` bỏ lề trắng, nhãn "v̂(s,w)", alt cụ thể. Ghi chú diễn giả: câu nối từ $J_\mu$, gradient không phụ thuộc $w$, lý do chọn lớp tuyến tính, $x(s,a)$ ở trang sau, không gian con $\{\hat v(\cdot,w)\}$, chi phí theo số thành phần khác 0. CSS cục bộ cỡ hình và khoảng cách | sửa | Viết lại "### 4.2. Xấp xỉ tuyến tính" khớp mặt trang (hai dạng, gradient, lý do chọn lớp, giới hạn không gian con); hai đoạn "Phân biệt với học có giám sát" và "Đặc trưng cho điều khiển" để cuối 4.2, sẽ chuyển ở bước L07-12 và L07-10; bài kiểm tra không gian con: lời giải dùng tổ hợp tuyến tính $aw_1+bw_2$ (bản cũ dùng tổ hợp lồi, không chứng minh được tính đóng) và định nghĩa $\Phi$ trước khi dùng |
| L07-09 | Đặc trưng phải được thiết kế theo miền bài toán | Tiêu đề "Đặc trưng phụ thuộc miền bài toán" là câu khẳng định; thiếu ví dụ vector đặc trưng và ba nhận xét của nguồn tr. 31; hộp dùng "return"; hình ba ô cao, chữ nhỏ | Đặc trưng phụ thuộc miền bài toán → Thiết kế đặc trưng. Ví dụ vector điều hướng (nguồn tr. 31) dạng cột, câu nêu vai trò thành phần hằng $1$; ba nhận xét theo tr. 31 ở cột phải; `feature-domains.svg` vẽ lại thành dải một hàng (`viewBox` 1120×200), nhãn lớn hơn, `desc`/alt nêu đại lượng từng miền. Ghi chú diễn giả: vai trò hệ số chặn, hình chỉ minh họa loại đại lượng (tr. 28–30), đặc trưng tốt giữ thông tin dự đoán lợi tức, nhập nhằng xét sau, câu nối sang đặc trưng cho $(s,a)$. CSS cục bộ: lưới .85fr/1.15fr, khối công thức cột ở .85em của `.math-large` (chữ KaTeX xấp xỉ cỡ chữ thân), hình cao tối đa 185px | sửa | Topic-04 thành "## 5. Đặc trưng và giới hạn biểu diễn" với "### 5.1. Thiết kế đặc trưng" (khớp tham chiếu "mục 5" ở 4.2): ví dụ vector, hệ số chặn, ba ví dụ miền, ba nhận xét, câu dẫn tới 5.2 và 5.3; bản đồ chủ đề đổi tên mục và kết nối ra |
| L07-10 | Đặc trưng cho cặp $(s,a)$ để xấp xỉ $\hat q$ | Tiêu đề "Một cách mã hóa giá trị hành động" chưa gọi tên khái niệm; deck thay định nghĩa nguồn $[\phi(s);\mathrm{onehot}(a);\phi(s)\otimes\mathrm{onehot}(a);1]$ bằng $e_a\otimes\phi(s)$ và ghi chú diễn giả nói hai thứ tự Kronecker "cho hai phân hoạch trọng số khác nhau" (sai: chỉ hoán vị tọa độ, cùng lớp hàm) | Một cách mã hóa giá trị hành động → Đặc trưng cho cặp trạng thái–hành động. Câu mở nối từ $\hat q=x(s,a)^Tw$; vector bốn khối theo nguồn tr. 31 kèm vai trò từng khối (phần chung, hằng số riêng của hành động, trọng số riêng trên $\phi(s)$, hệ số chặn chung); kích thước $p+m+mp+1$; ví dụ $\phi(s)\otimes e_1=(\phi_1;0;\phi_2;0)^T$ với $p=m=2$. Ghi chú diễn giả: tách $w$ thành bốn khối, $\hat q=\phi^T(w^{(1)}+u_a)+c_a+b$; không có khối Kronecker thì hành động tham lam như nhau ở mọi trạng thái; thứ tự Kronecker chỉ hoán vị tọa độ; đặc trưng ba chiều của ví dụ chuỗi; câu nối sang nhập nhằng | sửa (khôi phục định nghĩa nguồn) | Thêm "### 5.2. Đặc trưng cho cặp trạng thái–hành động" (định nghĩa, tích Kronecker, ví dụ, tách trọng số, vai trò khối, hoán vị tọa độ); bỏ đoạn $e_a\otimes\psi$ ở cuối 4.2. Outline hàng tr. 31 và note-for-author sửa theo |
| L07-11 | Nhập nhằng đặc trưng là giới hạn biểu diễn, không phải giới hạn dữ liệu | Tiêu đề "Nhập nhằng do đặc trưng" chưa kèm thuật ngữ nguồn; lập luận dừng ở hai trạng thái, chưa nối với lớp $\{\Phi w\}$ và khái niệm sai số xấp xỉ; ghi chú diễn giả một câu, thiếu câu nối sang phần Monte Carlo | Nhập nhằng do đặc trưng → Nhập nhằng đặc trưng (aliasing). Giữ phép suy $x(s_1)=x(s_2)\Rightarrow\hat v(s_1,w)=\hat v(s_2,w)\ \forall w$; thêm ví dụ đặc trưng hằng $x(s)=1$; hộp: mọi dự đoán nằm trong $\{\Phi w\}$ ($\Phi$ có hàng $x(s)^T$), sai số xấp xỉ là khoảng cách từ $v_\pi$ tới lớp này; câu hỏi giữ, đáp án thêm "muốn giảm phải đổi đặc trưng". Ghi chú diễn giả: chứng minh từ định nghĩa, $\Phi$ dùng lại ở phần Bellman chiếu; tách sai số xấp xỉ ($\min_w J_\mu$) với sai số ước lượng; câu nối sang mục tiêu cập nhật (nối hộp L07-07) | sửa | Thêm "### 5.3. Nhập nhằng đặc trưng (aliasing)" (phép suy, ví dụ, lớp $\{\Phi w\}$, hai loại sai số, câu nối) với bài kiểm tra mới: hai trạng thái cùng đặc trưng, $v_\pi=0$ và $2$, $\mu=\tfrac12$ mỗi trạng thái, dự đoán tốt nhất $c=1$, $J_\mu=\tfrac12$; bài $d_{\text{left}}$ chuyển về cuối 5.1; bản đồ chủ đề sửa kết nối ra |
| L07-12 | Thay $v_\pi$ chưa biết bằng mục tiêu tính từ mẫu; loại mục tiêu quyết định gradient đầy đủ hay bán gradient | Tiêu đề "Đích học quyết định loại gradient" là câu khẳng định, dùng "đích"; $y_t(w)$ xuất hiện không có lý do và không nêu hai mục tiêu cụ thể; hai thẻ nói về gradient trước khi có mục tiêu; hộp trừu tượng; chưa nối với điểm đối chiếu (1) ở L07-02; ghi chú diễn giả có bình luận về nguồn | Đích học quyết định loại gradient → Mục tiêu mẫu thay cho giá trị thật. Câu mở: $J_\mu$ cần $v_\pi(S_t)$ chưa biết, thay bằng mục tiêu cập nhật $y_t$ (nguồn tr. 27, 32); hai mục tiêu $y^{\mathrm{MC}}=G_t$, $y^{\mathrm{TD}}=R_{t+1}+\gamma\hat v(S_{t+1},w)$ và mất mát mẫu $\ell_t$; hai thẻ "Mục tiêu không chứa $w$" (Monte Carlo, gradient đầy đủ) và "Mục tiêu chứa $w$" (TD, bán gradient); dòng nhắc điểm đối chiếu thứ nhất; bỏ hộp. Ghi chú diễn giả: $G_t$ định nghĩa ở trang sau, bootstrap, dạng cập nhật chung, khác học có giám sát (tr. 27), tên gọi không phụ thuộc tính tuyến tính; câu hỏi "vì sao gọi là bán gradient" của nguồn tr. 32 để cho trang TD bán gradient. Sửa CSS cục bộ: KaTeX trong `h3` không viết hoa (trước đó $w$ hiện thành "W") | sửa | Topic-05 thành "## 6. Mục tiêu cập nhật", "### 6.1. Mục tiêu mẫu thay cho giá trị thật": hai mục tiêu, mất mát mẫu, dạng cập nhật chung và tuyến tính, hai trường hợp gradient, điểm đối chiếu, khác học có giám sát (đoạn chuyển từ cuối 4.2); lời giải bài kiểm tra $y^{\mathrm{TD}}$ dùng $\ell_t$ và "mục tiêu"; bản đồ chủ đề đổi tên và kết nối |
| L07-13 | Lợi tức là mục tiêu Monte Carlo, mẫu không chệch của $v_\pi(S_t)$ | Tiêu đề "Monte Carlo dùng return đã hoàn tất" dùng "return" và là câu khẳng định; "đích"; thiếu câu nối giải thích vì sao thay $v_\pi(S_t)$ bằng $G_t$ hợp lý; thiếu nhược điểm phương sai lớn của nguồn tr. 33 | Monte Carlo dùng return đã hoàn tất → Lợi tức làm mục tiêu Monte Carlo. Câu mở định nghĩa "mục tiêu Monte Carlo (MC) là lợi tức từ thời điểm $t$"; ba ý: không bootstrap, không chứa $w$, chờ hết lượt; $\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s)$ nên $G_t$ là mẫu không chệch của $v_\pi(S_t)$; phương sai lớn (tr. 33). Ghi chú diễn giả: điều kiện tồn tại lợi tức, đẳng thức là định nghĩa $v_\pi$, thay trong $J_\mu$ đúng theo kỳ vọng và TD không có tính chất này, đẳng thức không nói $w$ hữu hạn mẫu không chệch, $\mu$ do cách lấy mẫu, câu nối sang ví dụ số | sửa | Topic-06 thành "## 7. Monte Carlo với hàm xấp xỉ" (khớp tham chiếu ở 6.1), "### 7.1. Lợi tức làm mục tiêu Monte Carlo"; các đoạn cập nhật, gradient và điều kiện giữ tạm sau 7.1 để sắp xếp ở các bước L07-14–L07-17; bỏ đoạn ưu nhược điểm trùng; bản đồ chủ đề đổi tên |
| L07-14 | Một mẫu Monte Carlo cho hướng sửa $w$ | Tiêu đề "Một mẫu MC tạo hướng sửa" viết tắt, là câu; "Return"; vector dùng dấu phẩy lẫn dấu phẩy thập phân; không kiểm dự đoán sau cập nhật; ghi chú diễn giả có lời chỉ đạo "yêu cầu sinh viên kiểm tra dấu" | Một mẫu MC tạo hướng sửa → Một cập nhật Monte Carlo. Dữ kiện với vector dấu chấm phẩy; tính $\hat v=x^Tw=2-1=1$, $e_t=G_t-\hat v=4$; câu dẫn nối quy tắc $\Delta w=\alpha e_t x(S_t)$ của phần tổng quát hóa; $w_{t+1}=(1{,}8;-0{,}6)^T$; hộp: dự đoán mới $3$, sai lệch từ $4$ xuống $2$ (đã tính lại). Ghi chú diễn giả: giải thích dấu và mức tăng $\alpha e_t\|x\|^2=2$, lợi tức không tính lại khi $w$ đổi, câu nối sang gradient | sửa | Thêm "### 7.2. Một cập nhật Monte Carlo" với cùng ví dụ và phép kiểm; câu dẫn cho các đoạn còn chờ sắp xếp đổi thành "Các đoạn sau…" |
| L07-15 | Cập nhật Monte Carlo là bước hạ gradient đầy đủ của mất mát mẫu | Tiêu đề "MC dùng gradient đầy đủ" viết tắt, là câu; không có câu nối với quy tắc dùng ở L07-06 và L07-14; ký hiệu $\nabla$ thiếu chỉ số $w$; "SGD" chưa được gọi tên; ghi chú diễn giả có câu bình luận thuật ngữ | MC dùng gradient đầy đủ → Gradient của mất mát Monte Carlo. Câu mở: quy tắc ở ví dụ trước là bước hạ gradient trên mất mát một mẫu $(S_t,G_t)$; $\ell_t$ và $\nabla_w\ell_t$ (hai dòng); với $\hat v=x^Tw$, bước $w_{t+1}=w_t-\alpha_t\nabla_w\ell_t$ cho cập nhật tuyến tính; hộp: $G_t$ không phụ thuộc $w$ nên là gradient đầy đủ, mỗi bước một mẫu nên là hạ gradient ngẫu nhiên (SGD). Ghi chú diễn giả: quy tắc chuỗi, kiểm lại số của ví dụ, $\mathbb E[\nabla_w\ell_t(w)]=\nabla_wJ_\mu(w)$ khi $S_t\sim\mu$ (nối điều kiện hội tụ), câu nối sang TD | sửa | Thêm "### 7.3. Gradient của mất mát Monte Carlo" (đạo hàm, cập nhật tổng quát và tuyến tính, kiểm số, gọi tên SGD, kỳ vọng bằng $\nabla J_\mu$), thay đoạn chờ "chủ đề bổ sung 15" bằng tham chiếu mục 8; bài kiểm tra đổi "đích" thành "mục tiêu" |
| L07-16 | Đóng gói cập nhật Monte Carlo thành thuật toán có đầu vào, đầu ra, thứ tự thao tác | Tiêu đề "MC tuyến tính: thuật toán và kiểm tra" viết tắt; giả mã trong codebox thiếu khởi tạo, công thức tính lùi lợi tức, chỉ số $n$; câu hỏi dùng vector dấu phẩy và "ví dụ trước"; ghi chú diễn giả có mã trang "X02" và "first-visit" | MC tuyến tính: thuật toán và kiểm tra → Thuật toán Monte Carlo tuyến tính. Đầu vào thêm $w_0$, nêu "$n$: số lần cập nhật" (ghi chú 7.4 nói rõ $n$ khác thời điểm $t$); bốn bước đánh số (khởi tạo và lặp $K$ lượt; sinh lượt theo $\pi$; tính lùi $G_T=0$, $G_t=R_{t+1}+\gamma G_{t+1}$; cập nhật tuần tự mọi lần ghé, tăng $n$); câu hỏi nêu $\Delta w=(0{,}8;0{,}4)^T$ của ví dụ cập nhật Monte Carlo, đáp án $x^T\Delta w=0{,}8$ (đã tính lại). Ghi chú diễn giả: cập nhật tuần tự khác gom lô, lần ghé đầu như Bài 05, lợi tức không tính lại, câu hỏi minh họa tổng quát hóa, chi phí và bộ nhớ; bỏ mã trang và tiếng Anh | sửa | Thêm "### 7.4. Thuật toán Monte Carlo tuyến tính" (cùng thuật toán, nhận xét, ý hồi quy theo lô của nguồn tr. 33 chuyển vào đây, ví dụ tổng quát hóa, trỏ phần bài tập) |
| L07-17 | Điều kiện để SGD Monte Carlo hội tụ và nghiệm hội tụ là gì | Tiêu đề "Khi nào MC–SGD có bảo đảm" dạng câu hỏi, viết tắt; trang đè chân trang 15px; thiếu điều kiện "đặc trưng bị chặn" và "dữ liệu iid" đúng như nguồn tr. 34; chưa nói nghiệm hội tụ là gì và liên hệ với $J_\mu$; "return"; chi tiết chuỗi Markov, đủ hạng chiếm mặt trang | Khi nào MC–SGD có bảo đảm → Điều kiện hội tụ của Monte Carlo tuyến tính. Phát biểu theo nguồn tr. 34 (iid, đặc trưng bị chặn, Robbins–Monro với ý nghĩa hai tổng) và kết luận hội tụ tới cực tiểu sai số bình phương; dòng phân tích $\mathbb E[(G_t-\hat v)^2\mid S_t]=\mathrm{Var}(G_t\mid S_t)+(v_\pi-\hat v)^2$ nên cực tiểu trùng cực tiểu $J_\mu$; hộp giả thiết ($\pi,\mu$, đặc trưng cố định, $\mathbb E[G_t^2]<\infty$, lồi) và kết luận chỉ bằng $v_\pi$ khi lớp hàm chứa $v_\pi$. Ghi chú diễn giả: phương sai không phụ thuộc $w$, lồi, nối sai số xấp xỉ; mẫu cùng lượt tương quan nên cần định lý chuỗi Markov trộn; đủ hạng chỉ cho nghiệm tham số duy nhất (mã hóa bốn khối không đủ hạng); $\pi$, $\mu$ đổi thì không còn cùng bài toán; câu nối sang TD(0). Hết đè chân trang (đáy 674) | sửa | Topic-15 thành "## 8. Hội tụ của Monte Carlo tuyến tính" với "### 8.1. Điều kiện hội tụ của Monte Carlo tuyến tính" (chuyển đoạn chờ ở cuối mục 7, sửa "i.i.d.", $v^\pi$, thêm ví dụ lịch bước học) và "### 8.2. Bài tập: đạo hàm cập nhật Monte Carlo" (Bài tập 4 và 6, sửa thuật ngữ, ghi phiếu viết $\phi$); bản đồ chủ đề đổi tên và kết nối |
| L07-18 | Mục tiêu một bước của TD(0) thay lợi tức bằng dự đoán hiện tại | Tiêu đề "TD(0) dùng một bước và bootstrap" là câu; thiếu câu vấn đề nối từ Monte Carlo; $Y$ hoa khác $y$ ở L07-12; "đích"; chưa nói hệ quả của bootstrap (mục tiêu chệch, nguồn tr. 35); chưa gọi tên sai số TD | TD(0) dùng một bước và bootstrap → Mục tiêu TD(0) với hàm xấp xỉ. Câu mở: Monte Carlo chờ hết lượt để có $G_t=R_{t+1}+\gamma G_{t+1}$; như TD(0) dạng bảng ở Bài 05, thay $G_{t+1}$ bằng dự đoán hiện tại; công thức $y_t^{\mathrm{TD}}$, $\delta_t$; ba ý: cập nhật sau một chuyển tiếp và tên sai số TD, mục tiêu chứa $w_t$ nên không còn không chệch khi $\hat v\ne v_\pi$ (tr. 35), trạng thái kết thúc. Ghi chú diễn giả: chỉ số $R_{t+1}$, công thức độ chệch $\gamma\mathbb E[\hat v(S_{t+1})-v_\pi(S_{t+1})\mid S_t]$ (đã kiểm), phương sai thường nhỏ hơn (tr. 35) kèm giới hạn, câu nối sang ví dụ | sửa | Topic-07 thành "## 9. TD(0) với hàm xấp xỉ" (khớp tham chiếu ở 6.1), "### 9.1. Mục tiêu TD(0) với hàm xấp xỉ" với công thức độ chệch và phương sai; đoạn cập nhật tuyến tính và bán gradient giữ tạm sau 9.1 cho bước L07-19, L07-20; bỏ đoạn ưu nhược điểm trùng; bản đồ chủ đề đổi tên |
| L07-19 | Một cập nhật TD(0) bằng số, trước công thức tổng quát | Tiêu đề "Một chuyển tiếp TD sửa dự đoán" là câu; vector dùng dấu phẩy; thiếu bước tính mục tiêu và câu nối với quy tắc Monte Carlo; không kiểm dự đoán sau cập nhật; ghi chú diễn giả có bình luận quy trình và lời chỉ đạo "Hãy kiểm tra" | Một chuyển tiếp TD sửa dự đoán → Một cập nhật TD(0). Dữ kiện với vector dấu chấm phẩy; tính $\hat v(S_t,w_t)=2{,}5$, $\hat v(S_{t+1},w_t)=1$, $y^{\mathrm{TD}}=1{,}9$, $\delta_t=-0{,}6$; câu dẫn "quy tắc như Monte Carlo, với mục tiêu TD thay cho lợi tức"; $w_{t+1}=(0{,}44;0{,}88)^T$; hộp: dự đoán mới $2{,}2$, giảm về phía $1{,}9$ (đã tính lại). Ghi chú diễn giả: ba điểm dễ nhầm viết thành nội dung; mục tiêu đổi sau cập nhật ($0{,}88$, mục tiêu tính lại $1{,}792$), Monte Carlo không có hiện tượng này; câu nối sang bán gradient | sửa | Thêm "### 9.2. Một cập nhật TD(0)" với cùng ví dụ, phép cộng vector tường minh và nhận xét mục tiêu di chuyển; câu dẫn đoạn chờ đổi thành "Tổng quát, thay…" |
| L07-20 | Vì sao TD(0) là bán gradient, và quy tắc cập nhật tuyến tính | Tiêu đề "TD tuyến tính dùng bán gradient" là câu; "bán gradient" chỉ được khẳng định, chưa trả lời câu hỏi của nguồn tr. 32 bằng công thức; "đích"; giả mã trong codebox chung trang, khó đọc; ghi chú diễn giả dạng phủ định | TD tuyến tính dùng bán gradient → Bán gradient TD(0) tuyến tính. Mặt trang: $\delta_t(w)$, gradient đầy đủ $\delta_t(w)(\gamma x(S_{t+1})-x(S_t))$; TD(0) bỏ số hạng $\gamma x(S_{t+1})$, giữ mục tiêu cố định nên gọi là bán gradient; công thức $\delta_t$ và $w_{t+1}$ (hai dòng); hộp: không phải bước giảm của mất mát cố định, phần sau tìm điểm nó hướng tới. Ghi chú diễn giả: bước giảm đầy đủ, số hạng bị bỏ ứng với mục tiêu di chuyển ở L07-19, câu hỏi nguồn tr. 32, sai số TD bình phương là bài toán khác | sửa, tách | Thêm "### 9.3. Bán gradient TD(0) tuyến tính" thay đoạn chờ cũ; bài kiểm tra gradient đầy đủ thêm phần tính số với dữ liệu 9.2 (phần giữ $(-0{,}6;-1{,}2)$, số hạng bỏ $(1{,}08;0)$, tổng $(0{,}48;-1{,}2)$, đã tính lại), gợi ý đổi thành quy tắc chuỗi |
| L07-20b | Thuật toán TD(0) tuyến tính | Trang mới: giả mã TD(0) cũ nằm chung L07-20 trong codebox, không đủ chỗ cho câu trả lời "vì sao bán gradient" mà không giảm chữ | Thêm trang `L07-20b` (topic-07): đầu vào/đầu ra, năm bước đánh số (khởi tạo; lặp $N$ chuyển tiếp chọn $A\sim\pi$; mục tiêu với giá trị tiếp nối 0 khi kết thúc; $\delta$ và cập nhật; chuyển sang $S'$ hoặc trạng thái đầu mới); hộp: một chuyển tiếp mỗi bước, $y$, $\delta$ tính bằng cùng $w$. Ghi chú diễn giả: dừng theo ngân sách, $\delta$ nhỏ ở một mẫu không chứng minh hội tụ, dữ liệu theo $\pi$ cho bảo đảm ở phần sau, chi phí, bộ nhớ. Thời lượng: L07-20 4 → 3 phút, L07-20b 2 phút, lấy 1 phút linh hoạt từ `L07-23` (6 → 5); tổng 120 phút và tổng M4 không đổi; outline và storyboard cập nhật số trang (40), danh mục mã, ánh xạ topic-07 | thêm | Thêm "### 9.4. Thuật toán TD(0) tuyến tính" với cùng thuật toán và nhận xét |
| L07-21 | TD dừng ở đâu: ảnh Bellman ra ngoài lớp biểu diễn, TD chỉ khớp hình chiếu | Tiêu đề "Bellman có thể đi ra ngoài lớp biểu diễn" là câu; $\Phi$, $T_\pi$, $\Pi_I$ dùng trước định nghĩa; không có câu hỏi dẫn vào nối từ TD; hình vẽ điểm cố định (mũi tên chiếu quay về chính $\Phi w$) thay vì phép chiếu, nhãn $\Pi^D$ khi $D$ chưa định nghĩa, chữ nhỏ; ghi chú diễn giả có câu quy trình | Bellman có thể đi ra ngoài lớp biểu diễn → Ảnh Bellman và phép chiếu. Câu mở nối từ L07-20b và định nghĩa gọn $\mathcal S$ hữu hạn, $\Phi$, lớp $\{\Phi w\}$, $T_\pi$, điểm cố định $v_\pi$ (Bài 03–04); câu trực giác: trung bình mục tiêu TD là $T_\pi(\Phi w)$, nói chung ngoài lớp, TD chỉ khớp hình chiếu; hộp ví dụ với phép tính hình chiếu tường minh (đã tính lại); bỏ ký hiệu $\Pi_I$. `projected-bellman.svg` vẽ lại: $\Phi w$ trong lớp, $T_\pi(\Phi w)$ ngoài lớp, đường vuông góc tới $\Pi T_\pi(\Phi w)$ là điểm khác $\Phi w$, nhãn 36–44, alt cụ thể. Ghi chú diễn giả: $r_\pi$, $P_\pi$, phép tính kỳ vọng một bước cho thấy trung bình mục tiêu là $T_\pi(\Phi w)$, công thức hình chiếu lên đường thẳng, trọng số chiếu xuất hiện ở trang sau, tiên quyết đại số tuyến tính | sửa | Topic-08 thành "## 10. Điểm cố định Bellman chiếu", "### 10.1. Ảnh Bellman và phép chiếu" (định nghĩa, kỳ vọng một bước, ví dụ hình chiếu); đoạn cũ của topic-08 (phát biểu điểm cố định, Bài tập 5, giới hạn hội tụ) giữ sau 10.1 cho các bước L07-22–L07-24 |
| L07-22 | Trung bình cập nhật TD cho hệ $b-Aw$ và điều kiện trực giao | Tiêu đề "Trực giao dẫn đến $Aw=b$" là câu; $D=\operatorname{diag}(d_\pi)$ xuất hiện đột ngột; điều kiện trực giao được áp đặt, không nối với thuật toán TD; ý $\mathbb E[\delta x]=b-Aw$ chỉ có trong ghi chú; ghi chú diễn giả có câu quy trình | Trực giao dẫn đến $Aw=b$ → Hướng cập nhật trung bình của TD. Câu mở: $S_t$ theo phân phối dừng $d_\pi$ (tần suất dài hạn khi chạy $\pi$, $\mu=d_\pi$), $w$ cố định, dùng kỳ vọng một bước của L07-21; dẫn xuất ba dòng $\mathbb E[\delta_tx(S_t)]=\sum_sd_\pi(s)x(s)[\dots]=\Phi^TD(T_\pi\Phi w-\Phi w)=b-Aw$ (đã kiểm), $D=\operatorname{diag}(d_\pi)$; hộp: TD dừng về trung bình khi $b-Aw=0$, tức phần dư Bellman trực giao với mọi cột $\Phi$ theo $\langle u,v\rangle_D$. Ghi chú diễn giả: từng bước kỳ vọng, vì sao trọng số là $d_\pi$, câu nối sang điểm cố định. CSS cục bộ: khối công thức ở cỡ chữ thân để dẫn xuất ba dòng vừa ngang | sửa | Thêm "### 10.2. Hướng cập nhật trung bình của TD" (dẫn xuất kỳ vọng từng bước theo Bài tập 5, điều kiện trực giao, phép biến đổi sang $\Phi w_{\mathrm{TD}}=\Pi_DT_\pi(\Phi w_{\mathrm{TD}})$ để sắp xếp ở bước L07-23); thống nhất $T_\pi$, $v_\pi$, $d_\pi$ trong mục 10 và bài kiểm tra |
| L07-23 | Điểm cố định Bellman chiếu và ý nghĩa của nó | Phép chiếu theo $D$ chỉ cho bằng công thức, chưa nói là điểm gần nhất theo chuẩn nào; câu nối với điều kiện trực giao ở cuối trang; thiếu ý nghĩa: TD khác Monte Carlo ở điểm hội tụ (nguồn tr. 43 "objective mismatch") | Giữ tiêu đề. Câu mở định nghĩa phép chiếu theo $D$ là điểm gần nhất theo $\|v\|_D=\sqrt{v^TDv}$, công thức $\Pi_D$ khi $\Phi^TD\Phi$ khả nghịch; câu nối: hình chiếu là điểm có phần dư trực giao theo $D$, nên điều kiện dừng ở trang trước tương đương $\Phi w_{\mathrm{TD}}=\Pi_DT_\pi(\Phi w_{\mathrm{TD}})\iff Aw_{\mathrm{TD}}=b$; hộp: TD tìm điểm cố định của $\Pi_DT_\pi$, không phải $\Pi_Dv_\pi$ mà Monte Carlo hướng tới khi $\mu=d_\pi$ (tr. 43). Ghi chú diễn giả: chứng minh hai chiều (nhân trái $\Phi(\Phi^TD\Phi)^{-1}$ và $\Phi^TD$), liên hệ hình L07-21, Monte Carlo cực tiểu $\tfrac12\|v_\pi-\Phi w\|_D^2$, vai trò khả nghịch và giả nghịch đảo | sửa | Thêm "### 10.3. Điểm cố định Bellman chiếu" (định nghĩa phép chiếu, tương đương hai chiều có chứng minh Bài tập 5, ý nghĩa lệch mục tiêu, giả nghịch đảo); chuyển đoạn điểm cố định và bài kiểm tra sai số Bellman chiếu từ cuối 10.2 sang 10.3; đoạn giới hạn hội tụ giữ sau bài kiểm tra cho bước L07-24 |
| L07-24 | Điều kiện để TD tuyến tính hội tụ và đối tượng hội tụ | Tiêu đề "Khi nào TD tuyến tính có bảo đảm" dạng câu hỏi; "mômen phù hợp" mơ hồ; tính ổn định của $A$ chỉ được khẳng định, ghi chú diễn giả viết "thường được dùng để suy"; không dẫn kết quả cụ thể; ghi chú diễn giả có câu quy trình | Khi nào TD tuyến tính có bảo đảm → Điều kiện hội tụ của TD tuyến tính. Câu mở nối từ L07-23 và dẫn Tsitsiklis và Van Roy (1997, nguồn tr. 45); hai nhóm điều kiện thành danh sách (dữ liệu: $\pi$ cố định, chuỗi ergodic, $d_\pi>0$; hệ cập nhật: $\gamma<1$, đặc trưng bị chặn, $\Phi$ đủ hạng cột, Robbins–Monro); dòng $u^TAu\ge(1-\gamma)\|\Phi u\|_D^2>0$ nên hệ trung bình ổn định và $w_t\to w_{\mathrm{TD}}$ với xác suất 1; câu hỏi giữ, đáp án "Điểm cố định Bellman chiếu $w_{\mathrm{TD}}$ (nghiệm $Aw=b$), nói chung khác $v_\pi$". Ghi chú diễn giả: chứng minh bất đẳng thức từ $\|P_\pi v\|_D\le\|v\|_D$ (đã kiểm), mã hóa bốn khối không đủ hạng, phạm vi chỉ dự đoán theo chính sách, câu nối sang điều khiển và bộ ba bất ổn. Hai thẻ đổi thành danh sách để vừa khung | sửa | Thêm "### 10.4. Điều kiện hội tụ của TD tuyến tính" thay đoạn "Giới hạn hội tụ" cũ: hai nhóm điều kiện ($d_\pi>0$ cạnh $\Phi$ đủ hạng cột), kết luận, chứng minh ổn định, phạm vi; "SARSA" → "Sarsa", "đích" → "mục tiêu", bỏ gạch ngang dài |
| L07-25 | Đối chiếu hai mục tiêu dự đoán và nghiệm của chúng | Tiêu đề "MC và TD dùng hai đích khác nhau" là câu, viết tắt; bảng ba hàng bỏ các hàng kỳ vọng và phương sai của nguồn tr. 37 và không nêu nghiệm mỗi phương pháp hướng tới; "return", "đích"; ghi chú diễn giả có nhãn quy trình "Chỉ trong ghi chú:" | MC và TD dùng hai đích khác nhau → So sánh Monte Carlo và TD(0). Câu mở: hai mục tiêu cùng dự đoán $v_\pi$ với $\pi$ cố định; bảng sáu hàng (mục tiêu; thời điểm cập nhật; kỳ vọng mục tiêu; phương sai "thường"; gradient đầy đủ/bán gradient; nghiệm tuyến tính: cực tiểu $J_\mu$, $\Pi_Dv_\pi$ khi $\mu=d_\pi$ / điểm cố định Bellman chiếu). Bỏ hình `mc-vs-td-targets.svg`: đặt cùng bảng sáu hàng thì hình chỉ cao 170px, nhãn khoảng 0,4 cỡ chữ thân, không đọc được; nội dung hình trùng hàng "Mục tiêu" (tệp SVG xóa theo quyết định điều phối, xem bảng phát hiện). Ghi chú diễn giả: độ chệch TD, giới hạn của hàng phương sai, hai nghiệm khác nhau, tóm tắt nguồn có điều kiện, hàng khác chính sách để cho phần bộ ba bất ổn, câu nối sang điều khiển | sửa | Topic-09 thành "## 11. Hai mục tiêu dự đoán", "### 11.1. So sánh Monte Carlo và TD(0)" với bảng khớp mặt trang và nhận xét; bài tập 2 sửa thuật ngữ và lời giải theo các mục 8.1, 10.4; bản đồ chủ đề đổi tên và vai trò |
| L07-26 | Điều khiển cần giá trị hành động và chính sách thay đổi theo $w$ | Tiêu đề "Điều khiển cần xấp xỉ giá trị hành động" là câu; thiếu câu nối từ phần dự đoán; thiếu phát biểu vấn đề của nguồn tr. 39; chưa nhắc điểm đối chiếu thứ hai và thứ ba của L07-02; ghi chú diễn giả viết tắt "V sang Q" | Điều khiển cần xấp xỉ giá trị hành động → Giá trị hành động cho điều khiển. Câu mở nối từ phần dự đoán ($\pi$ cố định) và lý do cần giá trị hành động (chọn hành động không cần mô hình, như Bài 06, tr. 38); công thức $\hat q\approx q_\pi$ hoặc $q_*$, $\pi_w\in\arg\max\hat q$; hai ý: chính sách hành vi/đích (điểm đối chiếu thứ hai), chính sách cải thiện theo $\hat q$ (điểm đối chiếu thứ ba); hộp: vừa bootstrap vừa cải thiện chính sách nên mục tiêu đổi liên tục (tr. 39). Ghi chú diễn giả: $x(s,a)$ và quy tắc phá hòa, lý do cần $q$ (công thức chọn hành động với $v$ cần mô hình), điểm cố định Bellman chiếu không bảo đảm chính sách tốt, câu hỏi của nguồn tr. 39 viết thành thảo luận, câu nối sang ví dụ chuỗi | sửa | Topic-10 thành "## 12. Điều khiển với xấp xỉ hàm" (khớp tham chiếu ở 10.4), "### 12.1. Giá trị hành động cho điều khiển"; nội dung cũ (công thức Sarsa, Q-learning, bài kiểm tra) giữ sau 12.1 cho các trang sau; bản đồ chủ đề đổi tên, vai trò |
| L07-27 | Thiết lập ví dụ điều khiển: chuỗi năm trạng thái và đặc trưng ba chiều | Tiêu đề "Một đặc trưng nhỏ cho chuỗi điều khiển" mơ hồ; không nối với chuỗi của Bài 06; câu "không phải mã hóa khối" trên mặt trang; hình `five-state-features.svg` có cạnh đi ra từ trạng thái kết thúc A và E, không ghi phần thưởng trên cạnh, nhãn "d" chưa khớp ký hiệu $d_{\text{trái}}$; ghi chú diễn giả dùng "return" | Một đặc trưng nhỏ cho chuỗi điều khiển → Chuỗi năm trạng thái với đặc trưng tuyến tính. Câu mở nối Bài 06 (D bắt đầu, A và E kết thúc, $\gamma=1$, tối đa ba bước, tr. 40); đặc trưng viết nội dòng $x(s,a)=(d_{\text{trái}}(s);u(a);1)^T$; hộp: $\hat q(s,1,w)-\hat q(s,0,w)=-2w_2$ ở mọi $s$, hành động tham lam như nhau ở B, C, D (theo dõi từ L07-10). Vẽ lại `five-state-features.svg` theo hình chuỗi của L06-A03 (cạnh ghi "hành động · thưởng", trạng thái kết thúc viền kép không có cạnh ra) và thêm nhãn $d_{\text{trái}}=1,2,3$; nhãn cỡ 30–34; alt cụ thể; hình cũng dùng ở X02. Ghi chú diễn giả: ý nghĩa ba thành phần, khác mã hóa bốn khối, hạn chế chưa gây sai trong ví dụ, giới hạn ba bước, $\gamma=1$ hợp lệ, phần thưởng trên cạnh | sửa | Thêm "### 12.2. Chuỗi năm trạng thái với đặc trưng tuyến tính" (thiết lập, đặc trưng, phép tính $-2w_2$, trỏ mục 16) |
| L07-28 | Mục tiêu và quy tắc cập nhật Sarsa với $\hat q$ tuyến tính | Tiêu đề "SARSA theo chính sách hiện hành" viết hoa tên thuật toán, chưa gọi tên đối tượng; chưa nối với Sarsa dạng bảng; thiếu quy tắc cập nhật $w$ (gradient $x(S_t,A_t)$) và trường hợp kết thúc; "$\varepsilon$-greedy", "đích"; đáp án "đổi quy tắc SARSA" chưa nói đổi thành gì | SARSA theo chính sách hiện hành → Mục tiêu Sarsa với hàm xấp xỉ. Câu mở nối Bài 06 (thay $Q(S',A')$ bằng $\hat q$), chính sách $\varepsilon$-tham lam hiện hành, phá hòa cố định; hai dòng công thức $\delta_t$ và $w_{t+1}=w_t+\alpha\delta_tx(S_t,A_t)$; câu $A_{t+1}$ do chính sách hiện hành chọn (học theo chính sách) và giá trị tiếp nối 0 khi kết thúc; đáp án "khi đó mục tiêu thành mục tiêu Q-learning ở phần sau". Ghi chú diễn giả: gradient là $x(S_t,A_t)$, cùng $w_t$, chính sách đổi theo $w$ nên không còn dự đoán với chính sách cố định, không phát biểu hội tụ tổng quát (tr. 39), câu nối sang một bước số | sửa | Thêm "### 12.3. Mục tiêu Sarsa với hàm xấp xỉ" (công thức tổng quát và tuyến tính, học theo chính sách, trạng thái kết thúc, phạm vi bảo đảm), thay đoạn công thức cũ; công thức Q-learning bỏ khỏi mục 12 (đã có ở mục topic-11); bài kiểm tra "vì sao Sarsa dùng $A_{t+1}$" sửa thuật ngữ |
| L07-30 | Tính tay một bước Sarsa trên chuỗi trước khi nêu thuật toán | Đặt sau thuật toán L07-29, trái quy tắc tính tay một bước trước thuật toán; tiêu đề "Một bước SARSA trên chuỗi" viết hoa tên thuật toán; vector dấu phẩy; chưa giải thích thứ tự bộ năm; không có phép tính trung gian | Một bước SARSA trên chuỗi → Một cập nhật Sarsa trên chuỗi; đổi chỗ, đặt ngay sau L07-28 và trước L07-29 (thứ tự trình chiếu 28 → 30 → 29 → 31; mã trang giữ nguyên). Câu mở: $\gamma=1$, $w_0=(1;1;-1)^T$, $\alpha=0{,}2$, mẫu $(S_t,A_t,R_{t+1},S_{t+1},A_{t+1})=(D,0,-1,C,0)$, bộ năm cho tên Sarsa; phép tính $\hat q(D,0,w_0)=3$, $\hat q(C,0,w_0)=2$, $\delta_0=-2$, $w_1=(-0{,}2;0{,}6;-1{,}4)^T$ (đã tính lại). Ghi chú diễn giả: cách lấy đặc trưng, cùng $w_0$, vector cập nhật $x(D,0)$, dự đoán mới $-1{,}4$, vai trò $\varepsilon=0{,}25$, câu nối sang thuật toán | giữ, đổi chỗ, sửa | Thêm "### 12.4. Một cập nhật Sarsa trên chuỗi" (L07-29 sẽ là 12.5). Storyboard: đổi thứ tự hàng 30/29, câu nối 28 → 30 → 29 → 31, cột ví dụ của cụm điều khiển, ánh xạ topic-10; outline: danh mục mã M5 theo thứ tự trình chiếu và ánh xạ topic-10. Câu nối ở ghi chú L07-29 không sai sau đổi chỗ nên chưa sửa; L07-31 đang ghi "mẫu ở trang trước", sẽ sửa ở bước L07-31 |
| L07-29 | Đóng gói Sarsa với $\hat q$ tuyến tính thành thuật toán | Tiêu đề "SARSA với xấp xỉ hàm" viết hoa tên thuật toán, chưa nói là thuật toán; giả mã trong codebox; dòng cảnh báo đỏ dạng phủ định "Không suy hội tụ tổng quát…"; "$\varepsilon$-greedy"; ghi chú diễn giả dùng "control" | SARSA với xấp xỉ hàm → Thuật toán Sarsa với hàm xấp xỉ. Đầu vào/đầu ra một dòng; năm bước đánh số (lặp $K$ lượt, chọn $A$; thực hiện $A$; mục tiêu, chọn $A'$ bằng $w$ hiện tại hoặc $y=R$ khi kết thúc; cập nhật theo $x(S,A)$; chuyển sang $S',A'$); hộp phạm vi: bảo đảm TD tuyến tính cần chính sách cố định, ở Sarsa chính sách đổi theo $w$ nên cần giả thiết riêng (tr. 39, 45). Ghi chú diễn giả: $A'$ chọn bằng $w$ trước cập nhật, gradient $x(S,A)$, bán gradient, kết quả Zou–Xu–Liang cần giả thiết riêng, câu nối sang Q-learning. CSS cục bộ: bỏ `.codebox`, `.warn`, `.compact` vì không còn trang nào dùng | sửa | Thêm "### 12.5. Thuật toán Sarsa với hàm xấp xỉ" (thuật toán, thứ tự chọn $A'$, bán gradient, phạm vi, câu nối mục 13) |
| L07-31 | Mục tiêu Q-learning với $\hat q$ tuyến tính và học khác chính sách | Tiêu đề "Phân biệt đích Q-learning" dùng "đích", chưa gọi tên đối tượng; ký hiệu $Y_t^Q$ khác $y_t$ đã dùng; câu hỏi trỏ "mẫu ở trang trước" (sau đổi chỗ L07-30/29 thì trang trước là thuật toán Sarsa); đáp án dài, dùng "SARSA"; chưa gọi tên học khác chính sách trên mặt trang | Phân biệt đích Q-learning → Mục tiêu Q-learning với hàm xấp xỉ. Câu mở: thay $A_{t+1}$ trong mục tiêu Sarsa bằng hành động cực đại (Bài 06, tr. 38); mục tiêu $y_t$ hai trường hợp; câu "Cập nhật $w$ như Sarsa, với gradient $x(S_t,A_t)$" và gọi tên học khác chính sách (điểm đối chiếu thứ hai); câu hỏi nêu tường minh mẫu $(D,0,-1,C,0)$, $w_0=(1;1;-1)^T$; đáp án $\hat q(C,0,w_0)=2>\hat q(C,1,w_0)=0$, cả hai mục tiêu bằng 1 (đã kiểm). Ghi chú diễn giả: công thức cập nhật, kiểm số, hai quy tắc khác khi hành động kế tiếp không tham lam, không lấy cực đại ở trạng thái kết thúc, không khẳng định hội tụ (tr. 41), câu nối sang bộ ba bất ổn | sửa | Topic-11 thành "## 13. Q-learning và bộ ba bất ổn", "### 13.1. Mục tiêu Q-learning với hàm xấp xỉ" (mục tiêu, cập nhật, khác chính sách, ví dụ trên mẫu 12.4); nội dung cũ về bộ ba bất ổn đặt dưới "### 13.2. Bộ ba bất ổn" để viết lại ở bước L07-32; bản đồ chủ đề đổi tên |
| L07-32 | Bộ ba bất ổn: bootstrap, khác chính sách và xấp xỉ hàm cùng có mặt có thể gây phân kỳ | Thiếu câu nối từ Q-learning; hộp viết "lấy mẫu khác chính sách có thể tạo phân kỳ ở một số thuật toán" chưa theo phát biểu nguồn tr. 41; thiếu hướng khắc phục của nguồn và liên hệ Bài 08; hình: chữ nhỏ khoảng 0,6 cỡ chữ thân; ghi chú diễn giả dạng phủ định "không phải định lý" | Giữ tiêu đề. Bố cục hai cột: hình trái; phải câu nối "Q-learning tuyến tính có đủ ba yếu tố", phát biểu theo tr. 41 (ba yếu tố cùng có mặt thì TD và Q-learning có thể phân kỳ), và hệ quả "ngoài thiết lập theo chính sách cần điều kiện riêng"; hộp hướng khắc phục theo tr. 41 và Bài 08. `deadly-triad.svg` vẽ lại: vòng tròn lớn hơn, nhãn cỡ 38–44, không bị cắt viền; alt cụ thể. Ghi chú diễn giả: phát biểu phạm vi khẳng định, ví dụ Baird đọc thêm ở Sutton và Barto §11.2–11.3, đối chiếu bỏ một yếu tố thì có hội tụ (10.4, Bài 06, Monte Carlo), câu nối sang trang kiểm tra | sửa | Viết lại "### 13.2. Bộ ba bất ổn (deadly triad)" (ba yếu tố trong Q-learning tuyến tính, phát biểu nguồn, phạm vi, đối chiếu, hướng khắc phục tr. 41, nhận xét tr. 43); bài tập 3 đổi "tự khởi tạo" → "bootstrap", "đích" → "mục tiêu", lời giải nêu Q-learning dạng bảng và mục 10.4 |
| L07-33 | Kiểm tra bộ ba bất ổn bằng ba câu kiểm tra | Tiêu đề "Chẩn đoán theo ba câu kiểm tra" chưa nêu đối tượng; thẻ "Đích" lệch thuật ngữ "mục tiêu"; thẻ chưa nói câu nào ứng với yếu tố nào; câu hỏi trỏ "ở trang trước" và chỉ xét một quy tắc; ghi chú diễn giả không có lập luận, thiếu câu nối sang trang sau | Tiêu đề "Kiểm tra bộ ba bất ổn". Ba thẻ Biểu diễn, Mục tiêu, Phân phối, mỗi thẻ thêm dòng "Có: <yếu tố>". Câu hỏi nêu tên hai quy tắc (Q-learning tuyến tính, Sarsa tuyến tính); đáp án là bảng ngắn xuất hiện từng bước. Ghi chú diễn giả: ánh xạ câu → yếu tố, lập luận cho từng quy tắc (Sarsa theo chính sách nhưng chính sách đổi theo $w$ nên kết quả TD dự đoán không áp dụng trực tiếp), công cụ phân loại không phải phương thuốc, bước học không tạo định lý, nối sang phạm vi lý thuyết. CSS cục bộ chỉ cho lề thẻ và dòng nhãn; không giảm cỡ chữ | sửa | Thêm "### 13.3. Kiểm tra bộ ba bất ổn" (bảng ba câu kiểm tra, bảng áp dụng cho hai quy tắc, lập luận, giới hạn, câu nối); bài tập 3 giữ ở 13.2 vì nội dung bài (từng thành phần riêng lẻ) khớp phần đối chiếu ở 13.2 |
| L07-34 | Phạm vi các kết quả hội tụ đã dùng trong bài | Tiêu đề "Phạm vi của lý thuyết trong bài" chưa nêu loại kết quả; bảng viết tắt "MC"; dòng Monte Carlo chưa nêu điểm hội tụ; dòng TD viết "chuỗi dừng", chưa nêu điều kiện; dòng điều khiển không nêu thuật toán; ghi chú diễn giả là bình luận quy trình ("truy nguyên được thu hẹp", "không đưa regret lên mặt trang"), không có nội dung | Tiêu đề "Phạm vi các kết quả hội tụ". Bảng bốn dòng theo những gì bài đã nêu: Monte Carlo tuyến tính (hội tụ tới điểm cực tiểu $J_\mu$, điều kiện lấy mẫu và Robbins–Monro), TD tuyến tính theo chính sách (chuỗi ergodic, $d_\pi$, điều kiện Tsitsiklis–Van Roy), điều khiển (Sarsa) hoặc khác chính sách (Q-learning), xấp xỉ phi tuyến. Ghi chú diễn giả: phân biệt $\mu$ và $d_\pi$; lý do dòng ba cần giả thiết riêng; kết quả Jin và cộng sự (2020) cho MDP tuyến tính (tr. 42, danh mục tr. 45) nằm ngoài bảng; ba vấn đề mở (tr. 43); câu nối sang trang kiểm tra mạch | sửa | Topic-14 đổi thành "## 14. Phạm vi lý thuyết"; "### 14.1. Phạm vi các kết quả hội tụ" (bảng, phân biệt $\mu$/$d_\pi$, dòng ba, vấn đề mở); "### 14.2. Đọc thêm: kết quả cho MDP tuyến tính" (bỏ câu hỏi tu từ mở đầu, thuật ngữ); bài kiểm tra độ hối tiếc giữ, câu hỏi đổi sang dạng nhiệm vụ |
| L07-35 | Năm bước phân tích một quy tắc cập nhật, áp dụng cho TD(0) tuyến tính | Tiêu đề "Kiểm tra mạch suy luận" chưa nêu đối tượng kiểm tra; bước 2 dùng "đích" và chưa nói hệ quả (gradient đầy đủ hay bán gradient); bước 4 chưa phân biệt chính sách cố định với chính sách đổi theo $w$; bước 5 chưa trỏ tới bảng phạm vi; câu hỏi chỉ hỏi kết quả, không áp năm bước; ghi chú diễn giả quá ngắn | Tiêu đề "Kiểm tra phân tích một quy tắc cập nhật". Năm bước viết lại (mục tiêu chứa $w$ → gradient đầy đủ hay bán gradient; theo hay khác chính sách, cố định hay đổi theo $w$; khớp một dòng bảng phạm vi), mỗi bước một dòng (bước 4 hai dòng). Câu hỏi: áp năm bước cho TD(0) tuyến tính với $\pi$ cố định; đáp án ngắn: bán gradient, theo chính sách, $w_t$ hội tụ tới nghiệm của $\Phi w=\Pi_DT_\pi(\Phi w)$. Ghi chú diễn giả: ánh xạ bước 2, 4 sang ba điểm đối chiếu ở đầu bài; lời giải đủ năm bước với điều kiện Tsitsiklis–Van Roy; câu nối sang trang tổng kết. CSS cục bộ chỉ chỉnh lề; không giảm cỡ chữ | sửa | Topic-12 đổi tên "## 15. Kiểm tra tổng hợp và tổng kết"; thêm "### 15.1" (năm bước, ánh xạ ba điểm đối chiếu mục 1.1, bài kiểm tra có lời giải); nội dung cũ đặt dưới "### 15.2. Hạn chế lý thuyết và kết luận", để sửa ở `L07-36`. Topic-16 chuyển xuống sau topic-12 (thứ tự trình chiếu `L07-36` rồi `X01`–`X03`); đánh số khi làm `X02`. Bản đồ chủ đề: mục topic-12 đổi tên, vai trò và kết nối; topic-16 "sau phần tổng kết" |
| L07-36 | Tổng kết bài và nối sang Bài 08 | Tiêu đề "Từ đặc trưng tuyến tính đến học sâu" chưa cho biết đây là trang kết luận; thẻ "Đã xây dựng" liệt kê tên khái niệm, không nêu kết luận và giả thiết, không thu hồi vấn đề mở đầu; viết tắt "MC", "đích"; ghi chú diễn giả có phân tuyến ("HW1–3 và HW5–6 được giao tự học…") và câu phủ định "Không hứa hội tụ…" | Tiêu đề "Tổng kết và hướng tới Bài 08". Câu dẫn thu hồi vấn đề mở đầu (tham số dùng chung cho không gian lớn hoặc liên tục; mỗi kết luận đi kèm giả thiết). Bảng ba dòng: Monte Carlo (mục tiêu không chứa $w$, gần hồi quy, điểm cực tiểu $J_\mu$), TD(0) (bán gradient, theo chính sách, điểm cố định Bellman chiếu), Sarsa và Q-learning (chính sách đổi theo $w$; Q-learning đủ bộ ba bất ổn, cần giả thiết riêng). Hộp: Bài 08 thay $x(s,a)^Tw$ bằng mạng nơ-ron (Deep Q-Network); bảo đảm tuyến tính không tự chuyển sang; mạng mục tiêu và bộ nhớ phát lại thuộc Bài 08. Ghi chú diễn giả: thu hồi hai giới hạn của bảng tra; giả thiết từng dòng; kết luận nguồn tr. 44; phạm vi khẳng định (tr. 26); câu tự ôn "Bài 1–3 và 5–6 của phiếu bài tập tuần 7 dùng để tự ôn: …" kèm chủ đề từng bài | sửa | "### 15.2. Tổng kết và hướng tới Bài 08" viết lại: thu hồi vấn đề mở đầu (mục 2.1), bảng ba dòng có cột giả thiết (trỏ mục 8.1, 10.4, 12, 13), kết luận tr. 44 ("thường" cho phương sai), ba vấn đề mở tr. 43 chưa có ở 14.1 (học biểu diễn, thăm dò, ngoại tuyến), Bài 08 (tr. 26), câu tự ôn trỏ mục 2.1, 11.1, 13.2, 10.2–10.3, 8.2; bài kiểm tra xếp độ khó giữ, đổi "MC", "SARSA", "đích tự khởi tạo" sang Monte Carlo, Sarsa, mục tiêu bootstrap; câu cuối lời giải viết dạng khẳng định. Không còn $v^\pi$ trong mục 15 |
| X01 | Bài tập 4: đạo hàm cập nhật Monte Carlo | Tiêu đề viết tắt "MC"; ký hiệu $\phi$ lệch với $x$ của bài; "gradient descent" chưa dịch; câu 3 lệch đề phiếu ("lồi và SGD có bảo đảm hội tụ" thay vì "hội tụ về cực tiểu toàn cục"); đáp án 3 thiếu đặc trưng bị chặn; ghi chú diễn giả đọc công thức bằng chữ ("nhân phi"), không có lập luận | Tiêu đề "Bài tập: đạo hàm cập nhật Monte Carlo". Đề dùng $x(s)$, mất mát viết trong dòng; ba câu theo phiếu (câu 3: hội tụ về cực tiểu toàn cục). Ba đáp án là ba fragment riêng; đáp án 3 đủ điều kiện mục 8.1 ($\pi$, $\mu$ cố định; $\mathbb E[G_t^2]<\infty$; đặc trưng bị chặn; iid hoặc chuỗi Markov trộn; Robbins–Monro). Ghi chú diễn giả: "phiếu bài tập viết $\phi(s)$"; lời giải từng bước (quy tắc dây chuyền, gradient đầy đủ, Hessian $xx^T\succeq0$ nên lồi, đủ hạng chỉ cho tham số duy nhất). Bỏ CSS `.math-large` cục bộ không còn dùng | sửa | "### 8.2" chuyển Bài tập 4 sang dạng exercise–hint–solution, khớp đề, ký hiệu và đáp án mặt trang; bài kiểm tra Hessian riêng được gộp vào lời giải câu 3 (tránh trùng); đoạn Bài tập 6 (Robbins–Monro) giữ nguyên sau khối bài tập |
| X02 | Bài tập 7: Monte Carlo trên một lượt | Tiêu đề viết tắt "MC"; chưa ghi nguồn bài; vector viết dấu phẩy ($w_0=(1,1,-1)^T$, $G=(998,999,1000)$) lẫn với dấu phẩy thập phân; đề gộp thành một câu, chưa theo bốn yêu cầu của phiếu; đáp án thiếu $x(S_t,A_t)$, $w_1$, $w_2$; ghi chú diễn giả không có lời giải từng bước, chưa giải thích vì sao giá trị vượt lợi tức | Tiêu đề "Bài tập: Monte Carlo trên một lượt"; mở đề "Bài 7, phiếu bài tập tuần 7"; vector dùng dấu chấm phẩy, số thập phân dùng dấu phẩy; bốn yêu cầu đánh số (1)–(4); đáp án là bảng fragment ($(S_t,A_t)$, $G_t$, $x^T$, $w_{t+1}^T$) và dòng $\hat q$ cuối. Bỏ hình chuỗi (đã có ở `L07-27`), ghi "chuỗi và đặc trưng như phần điều khiển". Tính lại bằng phân số chính xác: $G=(998;999;1000)$, sai số $995$, $201$, $421{,}1$; $w_1$, $w_2$, $w_3$ và $\hat q(D,0)=1468{,}85$, $\hat q(C,0)=1087{,}04$, $\hat q(B,0)=705{,}23$ khớp. Ghi chú diễn giả: lời giải từng bước; chỉ là đánh giá, chưa cải thiện chính sách; vượt mục tiêu vì $\alpha\|x(D,0)\|^2=1{,}1>1$ ($\hat q(D,0,w_1)=1097{,}5$) và cập nhật lan qua tham số chung; phiếu ghi "semi-gradient" nhưng là gradient đầy đủ. CSS cục bộ chỉ chỉnh lề, đệm bảng | sửa | Topic-16 đổi thành "## 16. Thực hành: chuỗi năm trạng thái" (khớp tham chiếu "Mục 16" ở 7.4, 12.2, 12.4) với đoạn thiết lập chung ($d_{\text{trái}}$, $[w]_i$); "### 16.1" Bài tập 7 dạng exercise–hint–solution, dấu phẩy thập phân, nhận xét vượt mục tiêu; Bài 8 đặt dưới "### 16.2. Bài tập: Sarsa trên ba mẫu" (đổi SARSA → Sarsa, $\varepsilon$; số thập phân và trình bày sửa ở `X03`); "Phân loại đích" viết lại thành "### 16.3. Khung mục tiêu cập nhật" (bảng mục tiêu, sửa nhận định cũ "mọi thuật toán dùng $\hat q$" vì TD(0) dự đoán dùng $\hat v$; bài kiểm tra rút về so sánh mục tiêu Sarsa và Q-learning). Bản đồ chủ đề: mục topic-16 đổi tên, vai trò, kết nối |
| X03 | Bài tập 8: ba cập nhật Sarsa | Tiêu đề "ba bước SARSA" viết hoa sai tên thuật toán; chưa ghi nguồn bài; vector viết dấu phẩy lẫn dấu phẩy thập phân; "terminal" tiếng Anh; đề chưa nêu quy tắc cập nhật và $\hat q(E,\cdot)=0$; bảng đáp án thiếu $\delta_t$; ghi chú diễn giả không có lời giải từng bước | Tiêu đề "Bài tập: ba cập nhật Sarsa"; mở đề "Bài 8, phiếu bài tập tuần 7"; vector dấu chấm phẩy, dấu phẩy thập phân; "kết thúc"; yêu cầu (1) $\delta_t$ và $w_{t+1}=w_t+\alpha\delta_tx(S_t,A_t)$ theo thứ tự với $\hat q(E,\cdot)=0$, (2) $\hat q$ mới tại $(D,0)$, $(C,1)$, $(D,1)$. Đáp án là bảng fragment ($\hat q(S_t,A_t)$, $\hat q(S_{t+1},A_{t+1})$, $\delta_t$, $w_{t+1}$) và dòng $\hat q$ mới. Tính lại bằng phân số chính xác: $\delta=(-2;-1{,}2;14{,}52)$, $w_1$, $w_2$, $w_3$, $\hat q(D,0)=23{,}296$, $\hat q(C,1)=19{,}392$, $\hat q(D,1)=27{,}424$ khớp. Ghi chú diễn giả: công thức $\delta_t$; mỗi dòng dùng $w_t$ của dòng trước; $\varepsilon$ không vào số học; mẫu kết thúc bootstrap bằng 0; $\hat q(D,1)>\hat q(D,0)$ dù đi trái tối ưu, hiệu $-2[w_3]_2=4{,}128$, cập nhật cuối với $\alpha\|x(D,1)\|^2=2{,}2>1$. CSS cục bộ chỉ chỉnh lề, đệm bảng; các cụm tham số và mẫu kèm dấu phẩy giữ trên một dòng | sửa | "### 16.2. Bài tập: ba cập nhật Sarsa" viết lại dạng exercise–hint–solution: dấu phẩy thập phân, vector dấu chấm phẩy (bỏ `[a, b, c]^\top`), "kết thúc"; nhận xét thứ tự hai hành động trỏ mục 12.2; câu hỏi kiểm tra dùng $[w_3]_2$ và có gợi ý $u(1)-u(0)=-2$. Bản đồ chủ đề: vai trò topic-16 ghi "ba cập nhật Sarsa" |

### Phát hiện rà soát theo trang

| Mức độ | Trang | Vấn đề | Người rà | Quyết định | Trạng thái |
|---|---|---|---|---|---|
| trung bình | L07-01 (`index.html`, thẻ Bài 7) | Câu mô tả "Monte Carlo và TD(0) bán gradient" đọc thành Monte Carlo cũng dùng bán gradient | mạch (trung bình), toán (nhẹ) | "gradient Monte Carlo và bán gradient sai phân thời gian TD(0)" | đã sửa |
| nhẹ | L07-01 | Dòng nội dung thiếu Q-learning; "đặc trưng tuyến tính" dễ hiểu là đặc trưng là hàm tuyến tính | mạch | "Xấp xỉ tuyến tính theo đặc trưng, Monte Carlo, sai phân thời gian (TD), Sarsa và Q-learning" | đã sửa |
| trung bình | L07-02, ghi chú 1.1 | GLIE gán cho mọi phương pháp điều khiển; Q-learning dạng bảng chỉ cần thăm mọi cặp vô hạn lần và bước học Robbins–Monro | toán | "GLIE với điều khiển Monte Carlo và Sarsa" trên mặt trang và trong 1.1; ghi chú diễn giả nêu điều kiện của Q-learning dạng bảng | đã sửa |
| nhẹ | L07-02, ghi chú 1.1 | "thăm mọi cặp vô hạn lần" bỏ sót dự đoán theo trạng thái | toán, mạch | "thăm mọi trạng thái (hoặc cặp) vô hạn lần" | đã sửa |
| trung bình | L07-02 | Thẻ "Bài này": "Các bảo đảm hội tụ phải được xét lại" thiếu lý do | mạch | "Một cập nhật đổi ước lượng ở nhiều trạng thái, nên lập luận hội tụ theo từng ô không còn áp dụng trực tiếp" | đã sửa |
| nhẹ | L07-02, ghi chú 1.1 | Hộp ba điểm viết liền một đoạn, khó đọc; mục (2) diễn đạt khác thuật ngữ học theo/khác chính sách | mạch | Danh sách ba dòng mở bằng "Ba điểm đối chiếu Monte Carlo, TD, Sarsa và Q-learning trong bài:"; (2) "học theo chính sách hay khác chính sách". Để vừa khung, nhãn thẻ chuyển thành chữ đậm đầu đoạn và rút câu trong thẻ, không giảm cỡ chữ | đã sửa |
| nhẹ | Ghi chú 1 | Tên mục 1 trùng tên tiểu mục 1.1 | mạch | "## 1. Mở đầu", giữ "### 1.1. Từ bảng giá trị đến hàm xấp xỉ"; bản đồ chủ đề đổi theo | đã sửa |
| nhẹ | Ghi chú, phần tiên quyết | "quy trình quyết định Markov" sai thuật ngữ | mạch | "quá trình quyết định Markov" | đã sửa |
| nhẹ | L07-03, ghi chú 1.2, outline | Không có mục tiêu cho Q-learning | toán, mạch | Gộp mục tiêu cuối: "Phân biệt mục tiêu Sarsa và Q-learning; nhận diện bộ ba bất ổn (deadly triad)". Để vừa khung không giảm cỡ chữ, các mục tiêu trên mặt trang được rút còn một đến hai dòng ("trên ví dụ", "và giả thiết"); ghi chú 1.2 và outline giữ dạng đầy đủ | đã sửa |
| nhẹ | L07-03, ghi chú 1.2, outline | "gradient đầy đủ với bán gradient" chưa gắn với phương pháp | mạch | "gradient đầy đủ (Monte Carlo) với bán gradient (TD)" | đã sửa |
| nhẹ | L07-03 | Lần đầu "bộ ba bất ổn" trên mặt trang thiếu thuật ngữ gốc | mạch | Mục 5 danh sách xuống hai dòng khi thêm thuật ngữ, nên "(deadly triad)" đặt ở mục tiêu cuối trên mặt trang và trong ghi chú 1.2 | đã sửa |
| nhẹ | L07-04, ghi chú 2.1 | Ý 3 (dữ liệu không iid, không dừng) đặt cạnh hai giới hạn của bảng, dễ hiểu là khuyết điểm riêng của bảng | mạch | Mở ý bằng "Với mọi cách biểu diễn, dữ liệu…"; ghi chú 2.1 bỏ câu giải thích trùng | đã sửa |
| nhẹ | L07-04, ghi chú 2.1 | Câu mở dùng dấu hai chấm kiểu tiết lộ | mạch | "…cho từng trạng thái hoặc cặp trạng thái–hành động. Cách này dễ phân tích nhưng khó mở rộng." | đã sửa |
| nhẹ | L07-04, ghi chú 2.1 | "hai trạng thái gần nhau" chưa sát nguồn ("na ná nhau") | mạch | "hai trạng thái có tính chất giống nhau" | đã sửa |
| nhẹ | L07-05, ghi chú 3.1 | "một cập nhật làm thay đổi dự đoán ở nhiều trạng thái" phát biểu tuyệt đối; hộp trùng ý chia sẻ thông tin | toán, mạch | "có thể làm thay đổi"; ghi chú diễn giả và 3.1: xảy ra khi đặc trưng không trực giao, đặc trưng one-hot đưa mô hình về bảng tra; ý 2 đổi thành "Chia sẻ thông tin giữa các trạng thái", hộp giữ vai trò hệ quả nối sang trang sau | đã sửa |
| trung bình | L07-05 | Chữ trong hình khoảng 0.65 cỡ chữ thân | mạch | Vẽ lại SVG với nhãn 30–40 đơn vị trên khung 1060×280; hình cao tối đa 245px; ba lợi ích gộp thành hai dòng để lấy chỗ, không giảm cỡ chữ thân | đã sửa |
| trung bình | L07-05 | Hình không thể hiện $w$ trên đường tới $\hat v$; nhãn "x(s)" chưa gọi tên; tiêu đề hộp "Mô hình tham số" | mạch | Hộp "đặc trưng x(s)"; nhãn $w$ trên mũi tên tới $\hat v(s,w)$; tiêu đề "Hàm có tham số"; cập nhật `title`, `desc` và alt | đã sửa |
| nhẹ | Ghi chú 3.1 | Câu mở "Ý tưởng của nguồn…" vòng vo | mạch | "Thay bảng bằng một hàm có tham số (nguồn tr. 23):" | đã sửa |
| nhẹ | L07-06, ghi chú 3.2 | Sai lệch $e$ chỉ mô tả trường hợp dự đoán thấp hơn mục tiêu | mạch | "Với sai lệch $e$ = mục tiêu cập nhật − $\hat v(s,w)$, cộng vào $w$ lượng $\Delta w=\alpha e\,x(s)$"; ghi chú diễn giả nêu ví dụ $e=2>0$ | đã sửa |
| nhẹ | L07-06, ghi chú 3.2 | "tổ hợp tuyến tính của vector đặc trưng" chưa nói hệ số là $w$ | mạch | "tổ hợp tuyến tính các thành phần của $x(s)$ với hệ số $w$" | đã sửa |
| nhẹ | L07-06 và các trang có vector thập phân | Cách viết vector thập phân chưa thống nhất | mạch | Ghi quy ước dấu chấm phẩy ở đầu bảng từng trang; áp dụng dần ở L07-14, L07-19, L07-30, X02, X03 | đã ghi quy ước; các trang sau theo dõi |
| nhẹ | Ghi chú 3.1, 3.2 | Ý trực giao và one-hot đặt ở 3.1, trước ví dụ | mạch | Chuyển sang 3.2 sau công thức mức lan; 3.1 giữ một câu hệ quả | đã sửa |
| nhẹ | L07-06 (ghi chú diễn giả), ghi chú 3.2 | Câu chốt "Đó là cái giá của tổng quát hóa." | mạch | Gộp vào câu trước | đã sửa |
| nhẹ | L07-07, ghi chú 4.1 | Thiếu điều kiện để $v_\pi$ tồn tại; "lượt kết thúc với lợi tức hữu hạn" chưa chặt; dòng $S_t$, $R_{t+1}$, $\gamma$ dồn ý | toán, mạch | Ý 1 "…MDP có phần thưởng bị chặn"; ý 2 "$0\le\gamma<1$, hoặc mọi lượt kết thúc với xác suất 1"; bỏ dòng miền $S_t$, $R_{t+1}$ khỏi mặt trang (giữ trong 4.1); ghi chú nêu vai trò của điều kiện (nguồn tr. 7–8) | đã sửa |
| nhẹ | L07-07 (ghi chú diễn giả), ghi chú 4.1 | Dẫn Sutton–Barto chưa nói $J_\mu$ tương ứng đại lượng nào | toán | "tương ứng sai số giá trị $\overline{VE}$ ở Sutton và Barto, ấn bản 2, §9.2, thêm hệ số $\tfrac12$ để gọn đạo hàm" | đã sửa |
| trung bình | L07-07, ghi chú 4.1 | Không nói $\mu$ lấy từ đâu | mạch | "$\mu$ là phân phối của các trạng thái dùng để học, thường là tần suất trạng thái khi chạy $\pi$; $\mu(s)$ lớn được ưu tiên" | đã sửa |
| nhẹ | L07-07 (ghi chú diễn giả), ghi chú 4.1 | Thiếu câu nối vì sao cần $J_\mu$ | mạch | "Muốn sửa $w$ có hướng, cần một tiêu chí đo $\hat v$ gần $v_\pi$ đến đâu; $J_\mu$ là tiêu chí đó" | đã sửa |
| nhẹ | L07-08 | Câu mở chỉ nói lớp hàm cho $\hat v$ trong khi trang định nghĩa cả $\hat q$ | toán | "Lớp hàm cho $\hat v$ và $\hat q$ trong bài là lớp tuyến tính theo tham số…" | đã sửa |
| nhẹ | L07-08 | $x(s,a)$ xuất hiện trên mặt trang chưa có tên; ghi chú diễn giả trỏ "trang sau" trong khi đặc trưng cặp được xây dựng ở L07-10 | mạch | Dòng "$x(s),x(s,a),w\in\mathbb R^d$; $x(s,a)$ là đặc trưng của cặp trạng thái–hành động"; ghi chú diễn giả "được xây dựng ở phần thiết kế đặc trưng" | đã sửa |
| nhẹ | L07-08 | Đoạn cuối dồn kích thước, gradient và phạm vi các lớp khác | mạch | Gradient đưa vào dòng công thức lớn; dòng kích thước và dòng phạm vi tách riêng | đã sửa |
| nhẹ | L07-08 (ghi chú diễn giả) | Câu mở nói về trang ("Trang trước…; trang này…"); thiếu câu nối sang thiết kế đặc trưng | mạch (no-ai-slop) | "Sau tiêu chí $J_\mu$, cần chọn dạng của $\hat v$."; thêm câu: chất lượng xấp xỉ phụ thuộc việc đặc trưng $x$ được thiết kế theo miền bài toán | đã sửa |
| nhẹ | Ghi chú 4.2 | Tham chiếu "mục 5" cho thiết kế đặc trưng trong khi mục đó chưa đánh số | toán | Giữ; đánh số mục thiết kế đặc trưng là 5 ở bước L07-09 | theo dõi |
| trung bình | L07-09 | Câu mở chỉ giới thiệu ví dụ "của nguồn", chưa nêu luận điểm của trang | mạch | "Mô hình tuyến tính chỉ dùng thông tin trong $x(s)$, nên $x(s)$ phải chứa các đại lượng quyết định lợi tức. Ví dụ điều hướng (nguồn tr. 31):"; ý hệ số chặn chuyển vào ghi chú diễn giả | đã sửa |
| trung bình | L07-09 (`feature-domains.svg`) | Nhãn CartPole "x, ẋ, θ, θ̇" trùng ký hiệu vector đặc trưng $x$ | mạch | Nhãn chữ "vị trí, vận tốc xe; góc, vận tốc góc"; sửa `desc`, alt | đã sửa |
| nhẹ | L07-09 | "Nhập nhằng" chưa được giải thích trên mặt trang | mạch | Ba nhận xét rút thành một dòng mỗi ý để vừa khung, nên định nghĩa không đặt trên mặt trang; ghi chú diễn giả và ghi chú 5.1 nêu định nghĩa, trang L07-11 xét riêng | đã sửa (trong ghi chú) |
| nhẹ | L07-09 | Dải hình thiếu chú thích | mạch | Chú thích "Loại đại lượng thường dùng làm đặc trưng ở ba miền (nguồn tr. 28–30)."; hình cao tối đa 170px | đã sửa |
| nhẹ | review-log, hàng L07-09 | Mô tả "vẫn lớn hơn chữ thân" cho khối công thức .85em không đúng | toán | "chữ KaTeX xấp xỉ cỡ chữ thân" | đã sửa |
| trung bình | L07-10 | Hệ quả quan trọng (thiếu khối Kronecker thì hành động tham lam như nhau ở mọi trạng thái) chỉ có trong ghi chú diễn giả | mạch | Đưa lên mặt trang thành hộp; ví dụ $p=m=2$ chuyển vào ghi chú diễn giả (5.2 giữ ví dụ); kích thước $p+m+mp+1$ đưa vào câu mở | đã sửa |
| trung bình | L07-10 | Danh sách gán vai trò cho chính đặc trưng thay vì trọng số đi kèm | mạch | "$\phi(s)$ → trọng số $w^{(1)}$ dùng chung; $e_a$ → hằng số $c_a$; $\phi(s)\otimes e_a$ → trọng số $u_a$ riêng của $a$ trên $\phi(s)$; $1$ → hệ số chặn chung $b$"; thêm dòng $\hat q=\phi(s)^T(w^{(1)}+u_a)+c_a+b$ | đã sửa |
| nhẹ | L07-10 | Câu mở thiếu nghĩa của one-hot; vị trí dẫn nguồn | mạch | "mã one-hot $e_a$ (một thành phần bằng 1), nguồn (tr. 31) ghép bốn khối"; bỏ câu "Điều khiển cần $\hat q=x^Tw$" vì đã có ở L07-08, để vừa khung | đã sửa |
| nhẹ | L07-10 (ghi chú diễn giả), ghi chú 5.2 | Chưa nêu tính dư của mã hóa: khối $\phi(s)$ và $1$ là tổ hợp tuyến tính của khối Kronecker và $e_a$ | toán | Thêm: lớp hàm trùng với lớp của $[e_a;\phi(s)\otimes e_a]$, ma trận đặc trưng không đủ hạng cột, $w$ không duy nhất; hai khối dư giữ phần dùng chung | đã sửa |
| nhẹ | L07-27 (theo dõi) | Với đặc trưng $[d_{\text{trái}}(s);u(a);1]$, $\hat q(s,1)-\hat q(s,0)=-2w_2$ với mọi $s$, nên hành động tham lam như nhau ở B, C, D | toán | Nêu nhận xét này ở L07-27 và nối với hệ quả của L07-10 | theo dõi |
| nhẹ | L07-11 (ghi chú diễn giả), ghi chú 5.3 | "Sai số xấp xỉ là khoảng cách… tức $\min_w J_\mu$" đồng nhất khoảng cách với $J_\mu$ (thực ra $J_\mu$ là nửa bình phương khoảng cách) | toán | "được đo bằng $\min_w J_\mu(w)$, bằng một nửa bình phương khoảng cách (chuẩn trọng số $\mu$) từ $v_\pi$ tới lớp $\{\Phi w\}$"; lời giải bài kiểm tra nêu khoảng cách 1 | đã sửa |
| nhẹ | L07-11 | Câu hỏi nói "sai số này" chưa rõ loại; đáp án chưa đối chiếu với sai số ước lượng | mạch | "…có loại bỏ được sai số xấp xỉ không?"; đáp án "Không: đây là giới hạn của lớp hàm, khác sai số ước lượng vốn giảm khi thêm mẫu." ("muốn giảm phải đổi đặc trưng" chuyển vào ghi chú diễn giả) | đã sửa |
| nhẹ | L07-11 | Hộp chưa nói khoảng cách đo theo trọng số nào và $\Phi$ cần $\mathcal S$ hữu hạn | mạch | "($\mathcal S$ hữu hạn)" sau $\Phi$; "khoảng cách (theo trọng số $\mu$ của $J_\mu$)" | đã sửa |
| nhẹ | L07-11 (ghi chú diễn giả), ghi chú 5.3 | Câu nối mở bằng siêu ngôn ngữ ("Phần này đã xác định…", "Như hộp ở trang…") | mạch (no-ai-slop) | "Vì $v_\pi$ chưa biết, phần tiếp theo xác định mục tiêu cập nhật tính từ mẫu để học $w$." | đã sửa |
| nhẹ | L07-12 | Câu mở viết $J_\mu$ cần $v_\pi(S_t)$ trong khi $J_\mu$ lấy tổng trên mọi trạng thái; chưa nói $S_t$ là trạng thái mẫu | mạch | "$J_\mu$ cần $v_\pi$, nhưng $v_\pi$ chưa biết. Với trạng thái mẫu $S_t$, thay $v_\pi(S_t)$ bằng mục tiêu cập nhật $y_t$…" | đã sửa |
| nhẹ | L07-12 | $G_t$ xuất hiện trên mặt trang chưa được gọi tên | mạch | Thẻ trái: "Monte Carlo, $G_t$ là lợi tức từ $t$ đến cuối lượt: …"; công thức để trang sau | đã sửa |
| nhẹ | L07-12 | Dòng cuối là siêu ngôn ngữ ("Loại mục tiêu là điểm đối chiếu thứ nhất…") | mạch (no-ai-slop) | "Điểm đối chiếu thứ nhất: Monte Carlo dùng lợi tức đầy đủ, TD dùng mục tiêu bootstrap." | đã sửa |
| nhẹ | Ghi chú 6.1 | Tham chiếu "mục 7", "mục 9" trước khi các mục đó được đánh số | mạch | Giữ; đánh số đúng ở bước L07-13, L07-17, L07-18 | theo dõi |
| nhẹ | L07-13, ghi chú 7.1 | "nên có phương sai lớn" nêu như hệ quả tất yếu; lượt ngắn hoặc gần tất định thì phương sai nhỏ | toán | "nên thường có phương sai lớn" (điều phối sửa trực tiếp, một từ) | đã sửa |
| nhẹ | Ghi chú 7.1 | Nội dung cũ của các trang sau còn thuật ngữ cũ ("i.i.d.", $v^\pi$, "đích"); tham chiếu "mục 11" | mạch | Chia vào 7.2–7.5 và đổi thuật ngữ ở bước L07-14–L07-17; kiểm "mục 11" ở L07-25 | theo dõi |
| nhẹ | L07-14 (ghi chú diễn giả) | "chỉ đưa dự đoán đi một phần quãng đường" đúng khi $\alpha\|x\|^2<1$; với đặc trưng lớn bước vượt mục tiêu | toán | "Dự đoán dịch một phần $\alpha\|x(S_t)\|^2=0{,}5$ của sai lệch; khi $\alpha\|x(S_t)\|^2>1$, bước cập nhật vượt quá mục tiêu" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | L07-14, hộp | Dấu hai chấm kiểu tiết lộ trước kết luận | mạch | "…$=3$, nên sai lệch giảm từ 4 xuống 2" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | L07-15, hộp | Hộp chưa nối gradient mất mát mẫu với tiêu chí $J_\mu$ | mạch | Thêm "với $w$ cố định và $S_t\sim\mu$, trung bình của nó là hướng giảm của $J_\mu$"; phép tính ở ghi chú diễn giả | đã sửa |
| nhẹ | L07-15 | Dòng giữa viết $\hat v=x^Tw$ thiếu đối số | mạch | "Với $\hat v(s,w)=x(s)^Tw$ thì…" | đã sửa |
| nhẹ | L07-15 (ghi chú diễn giả), ghi chú 7.3 | Đẳng thức $\mathbb E[\nabla_w\ell_t(w)]=\nabla_wJ_\mu(w)$ thiếu điều kiện: $w$ cố định, $S_t\sim\mu$, $\mathbb E|G_t|<\infty$; mẫu cùng lượt tương quan | toán | Thêm "với $w$ cố định (không phụ thuộc mẫu đang dùng), $\mathbb E|G_t|<\infty$"; thêm câu: mẫu trong cùng lượt tương quan nên điều kiện hội tụ cần giả thiết lấy mẫu (độc lập hoặc chuỗi Markov trộn); hộp mặt trang thêm "với $w$ cố định" | đã sửa |
| trung bình | L07-16 (đáp án), ghi chú 7.4 | "$(1;0)\,(0{,}8;0{,}4)^T$" theo quy ước vector cột là tích ngoài, không phải tích vô hướng | toán, mạch | "$x^T\Delta w=1\cdot0{,}8+0\cdot0{,}4=0{,}8$" | đã sửa |
| nhẹ | L07-16 (ghi chú diễn giả), ghi chú 7.4 | Bài tập 7 cập nhật giá trị hành động trên một lượt cho sẵn, không đúng nguyên dạng thuật toán $\hat v$ | toán | "…theo cùng thuật toán, với $x(S_t,A_t)$ thay cho $x(S_t)$ để ước lượng giá trị hành động" | đã sửa |
| nhẹ | L07-16 | Câu hỏi trỏ "ví dụ trước" (trang liền trước là trang gradient) và không có $\Delta w$ | mạch | "với $\Delta w=(0{,}8;0{,}4)^T$ của ví dụ cập nhật Monte Carlo, dự đoán tại đặc trưng $(1;0)^T$ đổi bao nhiêu?"; đáp án chỉ còn phép tính | đã sửa |
| nhẹ | Ghi chú 7.4 | Tham chiếu "Mục 16" trước khi mục bài tập được đặt và đánh số | mạch | Giữ; đặt mục bài tập sau topic-12 khi làm L07-35/36, X02 | theo dõi |
| nhẹ | L07-16 | Số thứ tự danh sách nằm ngoài lề trái | mạch | `padding-left:1.2em` cho `ol` của trang | đã sửa |
| nhẹ | L07-17 (hộp), ghi chú 8.1 | "Mất mát lồi theo $w$" xếp vào danh sách giả thiết, trong khi đó là hệ quả của mô hình tuyến tính | toán, mạch | Hộp: "…; mất mát lồi theo $w$ là hệ quả của mô hình tuyến tính"; 8.1 nêu là hệ quả của Hessian $xx^\top\succeq0$ | đã sửa |
| nhẹ | L07-17, ghi chú 8.1 | Câu mở "Theo nguồn (tr. 34), nếu…" nói về nguồn trên mặt trang | điều phối | "Nếu … thì SGD hội tụ … (nguồn tr. 34)" | đã sửa |
| trung bình | L07-17 | Giả thiết iid không khớp cách lấy mẫu theo lượt của thuật toán vừa học, chỉ nêu trong ghi chú | mạch | Hộp thêm "Mẫu trong cùng lượt tương quan; khi đó cần phiên bản định lý cho chuỗi Markov."; câu giải thích hai tổng Robbins–Monro chuyển vào ghi chú diễn giả và hai tổng viết nội dòng để lấy chỗ; đẳng thức phương sai thành công thức riêng một dòng | đã sửa |
| nhẹ | L07-17, ghi chú 8.1 | Kết luận "là cực tiểu $J_\mu$" chưa nói đối tượng hội tụ | mạch | "Dự đoán hội tụ tới điểm cực tiểu $J_\mu$ trong lớp tuyến tính; điểm này bằng $v_\pi$ chỉ khi lớp hàm chứa $v_\pi$." | đã sửa |
| nhẹ | L07-17 | $\hat v$ thiếu đối số ở vế trái của đẳng thức phương sai | mạch | $\mathbb E[(G_t-\hat v(S_t,w))^2\mid S_t]$ | đã sửa |
| nhẹ | L07-18, ghi chú 9.1 | "khi $\hat v\ne v_\pi$, không còn là mẫu không chệch" quá mạnh: độ chệch $\gamma\mathbb E[\hat v(S_{t+1})-v_\pi(S_{t+1})\mid S_t]$ có thể bằng 0 dù $\hat v\ne v_\pi$ | toán, mạch | "nói chung không còn là mẫu không chệch" | đã sửa |
| nhẹ | L07-18 (ghi chú diễn giả) | Câu chốt kiểu "Đó là cái giá của bootstrap: …" | mạch (no-ai-slop) | "Bootstrap cho phép cập nhật mà không chờ hết lượt, nhưng làm mục tiêu phụ thuộc chính tham số đang học."; ghi chú 9.1 không có câu tương tự | đã sửa |
| nhẹ | L07-19, hộp | Hiện tượng mục tiêu di chuyển (1,9 → 1,792) chỉ có trong ghi chú diễn giả, trong khi đây là cầu nối sang bán gradient | mạch | Thêm vào hộp: "Mục tiêu cũng đổi: $\hat v(S_{t+1},w_{t+1})=0{,}88$ nên mục tiêu mới là $1{,}792$" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | L07-20b (ghi chú diễn giả), ghi chú 9.4 | Thiếu câu nối ra sang phần Bellman chiếu | mạch | Thêm: vì bán gradient không giảm một mất mát cố định, muốn biết $w$ dừng ở đâu khi lặp đủ lâu cần xét ảnh Bellman của $\hat v$ và lớp biểu diễn | đã sửa |
| nhẹ | L07-20, ghi chú 9.3 | "Bỏ số hạng $\gamma x(S_{t+1})$" thiếu $\delta_t$ và không nói số hạng đến từ đâu; ghi chú 9.3 viết dấu khác mặt trang | mạch | "TD(0) bỏ phần $\gamma\delta_t x(S_{t+1})$ đến từ mục tiêu, tức giữ mục tiêu cố định khi lấy đạo hàm"; 9.3 viết cùng dạng theo gradient | đã sửa |
| nhẹ | L07-20 (ghi chú diễn giả) | Câu "Đây là câu hỏi … của nguồn tr. 32" là siêu ngôn ngữ | mạch | Bỏ; dòng nguồn đã ghi tr. 32 | đã sửa |
| trung bình | L07-21 | $r_\pi$, $P_\pi$ chưa có nghĩa trên mặt trang (Bài 04 viết dạng tổng) | mạch | Câu mở thêm "($r_\pi$: phần thưởng kỳ vọng một bước; $P_\pi$: ma trận chuyển dưới $\pi$, Bài 04)"; để vừa khung, phép tính hình chiếu trong hộp chuyển vào ghi chú diễn giả, hộp còn một dòng kết quả, hình cao tối đa 205px | đã sửa |
| nhẹ | L07-21 (`projected-bellman.svg`) | Nhãn "lớp biểu diễn {Φw}" nhỏ hơn các nhãn khác; "Φw" xa chấm xanh | mạch | Nhãn lớp cỡ 44; "Φw" đặt ngay dưới phải chấm xanh, trong mặt phẳng | đã sửa |
| nhẹ | L07-21, ghi chú 10.1 | Câu giữa chưa nói hình chiếu là điểm gần nhất và chưa báo điều kiện dừng của TD | mạch | "…nói chung nằm ngoài lớp; gần nó nhất trong lớp là hình chiếu $\Pi T_\pi(\Phi w)$. Trang sau cho thấy TD dừng tại $w$ thỏa $\Phi w=\Pi T_\pi(\Phi w)$"; không khẳng định chiếu thường (10.1 ghi trọng số $D$) | đã sửa |
| nhẹ | L07-21 (ghi chú diễn giả) | Câu tiên quyết "Phần này dùng phép chiếu trực giao…" là siêu ngôn ngữ | mạch | Bỏ | đã sửa |
| nhẹ | L07-22 (ghi chú diễn giả), ghi chú 10.2 | Chưa nói $d_\pi$ và $P_\pi$ hiểu thế nào với bài toán theo lượt | toán | Thêm: $d_\pi$ là tần suất thăm dài hạn khi các lượt nối tiếp nhau; $P_\pi$ chỉ gồm chuyển giữa các trạng thái chưa kết thúc (giá trị tại trạng thái kết thúc bằng 0) | đã sửa |
| nhẹ | L07-22 | Dòng 2 của chuỗi đẳng thức kết thúc bằng định nghĩa $D$ rồi dòng 3 mở bằng "=", làm đứt chuỗi | điều phối | Định nghĩa $D=\operatorname{diag}(d_\pi)$ chuyển vào câu mở; chuỗi đẳng thức ba dòng liền mạch | đã sửa |
| nhẹ | L07-22, ghi chú 10.2 | Sự tồn tại của phân phối dừng $d_\pi$ được dùng mà không nêu là giả thiết | mạch | Mặt trang "(giả sử tồn tại; …)"; ghi chú diễn giả và 10.2: giả sử chuỗi dưới $\pi$ có phân phối dừng duy nhất, điều kiện nêu cùng giả thiết hội tụ | đã sửa |
| nhẹ | Ghi chú 10.2 | Đoạn điểm cố định và bài kiểm tra còn nằm cuối 10.2 | mạch | Chuyển sang 10.3 ở bước L07-23 | theo dõi |
| nhẹ | L07-23 (ghi chú diễn giả), ghi chú 10.3 | $\|\cdot\|_D$ chỉ là chuẩn khi $d_\pi(s)>0$ với mọi $s$ | toán | Thêm "$\|\cdot\|_D$ là chuẩn khi mọi trạng thái có $d_\pi(s)>0$ (chuỗi ergodic, giả thiết ở trang sau)" | đã sửa |
| nhẹ | Ghi chú mục 10, đoạn giới hạn hội tụ | Khi chuyển đoạn ở bước L07-24: nêu $d_\pi>0$ cạnh "$\Phi$ đủ hạng" để $\Phi^\top D\Phi$ khả nghịch; "SARSA" → "Sarsa" | toán | Làm ở bước L07-24 | theo dõi |
| nhẹ | L07-23 (ghi chú diễn giả), ghi chú 10.3 | Thiếu câu nối ra: phương trình chỉ mô tả điểm dừng về trung bình | mạch | "Phương trình chỉ mô tả điểm dừng về trung bình; trang sau nêu điều kiện để dãy cập nhật ngẫu nhiên thật sự hội tụ tới $w_{\mathrm{TD}}$." | đã sửa |
| nhẹ | L07-23 (hộp), ghi chú 10.3 | Khuôn "không X mà Y" | mạch (no-ai-slop) | "TD hướng tới điểm cố định của $\Pi_DT_\pi$; Monte Carlo với $\mu=d_\pi$ hướng tới hình chiếu $\Pi_Dv_\pi$ của giá trị thật. Hai điểm nói chung khác nhau, gần với ý lệch mục tiêu ở nguồn tr. 43." | đã sửa |
| nhẹ | L07-23 (ghi chú diễn giả), ghi chú 10.3 | So sánh với $\Pi_Dv_\pi$ được gán cho nguồn trong khi tr. 43 chỉ nêu ý lệch mục tiêu | mạch | Ghi rõ là diễn giải bổ sung từ ý ở tr. 43 | đã sửa |
| nhẹ | Ghi chú mục 10 | Đoạn "Giới hạn hội tụ" còn nằm sau bài kiểm tra 10.3 | mạch | Chuyển sang 10.4 ở bước L07-24 | theo dõi |
| trung bình | L07-24 (đáp án) | Đáp án gọi $w_{\mathrm{TD}}$ là điểm cố định Bellman chiếu, lẫn tham số với dự đoán | mạch | "Tham số $w_{\mathrm{TD}}$ (nghiệm $Aw=b$); $\Phi w_{\mathrm{TD}}$ là điểm cố định Bellman chiếu, nói chung khác $v_\pi$ và $\Pi_Dv_\pi$." | đã sửa |
| nhẹ | L07-24 (ghi chú diễn giả) | Thiếu câu nối sang trang so sánh | mạch | "Trang sau đặt cạnh nhau mục tiêu Monte Carlo và TD cùng nghiệm mà mỗi phương pháp hướng tới." | đã sửa |
| nhẹ | L07-24, ghi chú 10.4, tài liệu tham khảo | Năm Tsitsiklis–Van Roy: bản IEEE TAC là 1997, nguồn tr. 45 ghi 1996 | mạch, toán | Mặt trang giữ 1997; ghi chú diễn giả và 10.4 ghi "IEEE Transactions on Automatic Control, 1997"; mục tài liệu tham khảo sửa tên và năm, ghi rõ nguồn liệt kê 1996 | đã sửa |
| nhẹ | L07-24 (ghi chú diễn giả), ghi chú 10.4 | "Ergodic" chưa được giải nghĩa | mạch | Một câu: từ mọi trạng thái có thể tới mọi trạng thái khác và không lặp theo chu kỳ, nên tần suất thăm dài hạn tồn tại, duy nhất và dương | đã sửa |
| nhẹ | Ghi chú 10.4 | Tham chiếu "mục 12, 13" trước khi đánh số | mạch | Đánh số đúng ở L07-26, L07-31 | theo dõi |
| nhẹ | L07-24 (ghi chú diễn giả), ghi chú 10.4 | Bất đẳng thức $\|P_\pi v\|_D\le\|v\|_D$ chưa có lý do và chưa xét bài toán theo lượt | toán | Thêm hai bước Jensen theo hàng và $(d_\pi^TP_\pi)v^2\le d_\pi^Tv^2$; trong bài toán theo lượt $P_\pi$ dưới ngẫu nhiên, $d_\pi^TP_\pi\le d_\pi^T$ nên vẫn đúng | đã sửa |
| nhẹ | L07-25, ghi chú 11.1 (bảng và lời giải bài tập 2) | "lệch khi $\hat v$ sai" quá mạnh (độ chệch có thể bằng 0 dù $\hat v\ne v_\pi$) | toán | "nói chung lệch khi $\hat v$ sai" | đã sửa |
| nhẹ | L07-25 (ghi chú diễn giả), `img/lec-07/` | Dòng nguồn còn "hình vẽ lại" sau khi bỏ hình; tệp `mc-vs-td-targets.svg` không trang nào dùng | toán, mạch, điều phối | Bỏ "hình vẽ lại"; xóa tệp SVG (vẫn còn trong lịch sử git) sau khi grep không còn tham chiếu trong deck, ghi chú và trang chủ; outline mục "Tài sản trực quan" còn bảy SVG, ghi lý do | đã sửa |
| nhẹ | L07-25, ghi chú 11.1 | Hàng phương sai "thường cao" thiếu phép so sánh; ô nghiệm "cực tiểu $J_\mu$" chưa nói là điểm | mạch | "thường cao hơn"; "điểm cực tiểu $J_\mu$ ($\Pi_Dv_\pi$ khi $\mu=d_\pi$)" | đã sửa |
| nhẹ | L07-25 | Trang tổng hợp thiếu câu hỏi kiểm tra | mạch | Thêm "Câu hỏi: cùng đặc trưng, hai phương pháp hội tụ tới cùng dự đoán không?"; đáp án "Nói chung không: với $\mu=d_\pi$, $\Pi_Dv_\pi$ khác điểm cố định của $\Pi_DT_\pi$" (thêm điều kiện $\mu=d_\pi$ để đáp án đúng); để vừa khung, câu mở trên mặt trang chuyển vào ghi chú diễn giả; 11.1 viết câu tương ứng | đã sửa |
| nhẹ | L07-26 (hộp), ghi chú 12.1 | "Điều khiển vừa bootstrap…" gán bootstrap cho mọi phương pháp điều khiển, kể cả Monte Carlo | toán, mạch | "Điều khiển cải thiện chính sách trong lúc học; với TD (Sarsa, Q-learning), mục tiêu còn bootstrap. Vì vậy mục tiêu thay đổi liên tục…" | đã sửa |
| nhẹ | L07-26, ghi chú 12.1 | Chữ "hoặc" trong công thức hiển thị kiểu chữ toán | điều phối | Đưa "xấp xỉ $q_\pi$ … hoặc $q_*$" ra câu chữ; công thức $\pi_w(s)\in\arg\max_a\hat q(s,a,w)$ đặt nội dòng trong câu mở để vừa khung | đã sửa |
| nhẹ | L07-26, ghi chú 12.1 | Chưa nói $\hat q$ xấp xỉ $q_\pi$ hay $q_*$ trong trường hợp nào | mạch | "$\hat q$ xấp xỉ $q_\pi$ của chính sách đang chạy (Sarsa) hoặc $q_*$ (Q-learning)" ở câu mở và 12.1 | đã sửa |
| nhẹ | L07-26, ghi chú diễn giả, 12.1 | Chưa nói chính sách hành vi cần thăm dò | mạch | Ý 1: "chính sách hành vi (thường $\varepsilon$-tham lam theo $\hat q$) sinh dữ liệu"; ghi chú diễn giả và 12.1 câu tương ứng | đã sửa |
| nhẹ | L07-26 | Nhãn "(điểm đối chiếu thứ …)" dài | mạch | Nhãn đầu dòng "Theo/khác chính sách:", "Cải thiện chính sách:"; ghi chú diễn giả nêu ứng với điểm đối chiếu thứ hai, thứ ba; để vừa khung, rút câu mở và hộp | đã sửa |
| trung bình | L07-27 (hộp), ghi chú 12.2, bài kiểm tra Bài 8 (mục 16) | $w_2$ (thành phần thứ hai) trùng nghĩa với $w_t$ (tham số sau $t$ bước); ghi chú viết $w_{3,2}$ | mạch | Quy ước mới: $[w]_i$ là thành phần thứ $i$ của $w$. Hộp "$\hat q(s,1,w)-\hat q(s,0,w)=-2[w]_2$ ở mọi $s$ ($[w]_2$: hệ số của $u(a)$)…"; 12.2 và lời giải Bài 8 dùng $[w]_2$, $[w_3]_2$; ghi chú diễn giả nêu quy ước. Áp dụng ở X03 và mọi chỗ khác (theo dõi trong plan) | đã sửa |
| nhẹ | L07-27 | Hình thiếu chú thích cách đọc nhãn cạnh | mạch | Chú thích "Nhãn cạnh: hành động · phần thưởng; chuyển tất định."; để vừa khung, rút câu mở và hình cao tối đa 210px | đã sửa |
| nhẹ | L07-27, X02 (`five-state-features.svg`) | Nhãn "kết thúc", "bắt đầu" nhỏ hơn nhãn cạnh | mạch | Tăng lên cỡ 34; X02 vẫn vừa khung | đã sửa |
| nhẹ | L07-27 (ghi chú diễn giả) | Thiếu câu nối sang mục tiêu Sarsa | mạch | "Trang sau dùng chuỗi này để xây dựng mục tiêu Sarsa với $\hat q$ tuyến tính." | đã sửa |
| nhẹ | L07-28 (ghi chú diễn giả) | Chưa nói cập nhật Sarsa là bán gradient như TD(0) (điểm đối chiếu thứ nhất, thành phần bootstrap ở phần bộ ba bất ổn) | mạch | Thêm câu đầu ghi chú diễn giả: "Mục tiêu chứa $w_t$, nên đây là bán gradient như TD(0), với $x(S_t,A_t)$ thay cho $x(S_t)$" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | L07-28, câu mở | $S',A'$ và $S_{t+1},A_{t+1}$ cùng chỉ một đại lượng trên một trang | mạch | Câu mở viết $Q(S_{t+1},A_{t+1})$, $\hat q(S_{t+1},A_{t+1},w_t)$ (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | L07-30, ghi chú 12.4 | Không nhận xét kết quả: dự đoán vượt qua mục tiêu ($3\to-1{,}4$ trong khi mục tiêu là $1$) | mạch, toán | Hộp: "Mục tiêu $1$ nhỏ hơn dự đoán $3$; vì $\alpha\|x(D,0)\|^2=0{,}2\cdot11=2{,}2>1$, bước cập nhật vượt qua mục tiêu: $\hat q(D,0)$ từ $3$ thành $-1{,}4$" (đã kiểm: giảm $0{,}2\cdot2\cdot11=4{,}4$); ghi chú diễn giả và 12.4 nối với nhận xét $\alpha\|x\|^2$ ở L07-14 và thêm $\hat q(C,0,w_1)=-1{,}2$ (tổng quát hóa qua $w$ dùng chung) | đã sửa |
| nhẹ | L07-30, ghi chú 12.4 | Mẫu ghi chỉ số $t$ chung, chưa nói đây là mẫu đầu tiên | mạch | "mẫu đầu tiên ($t=0$): $(S_0,A_0,R_1,S_1,A_1)=(D,0,-1,C,0)$" | đã sửa |
| nhẹ | L07-29, ghi chú 12.5 | Bộ đếm $n$ của bước học không được khởi tạo và tăng | toán | Bước 1 "Đặt $w\leftarrow w_0$, $n\leftarrow1$"; bước cập nhật thêm "$n\leftarrow n+1$", như L07-16; để vừa khung, gộp "thực hiện $A$" với bước tính mục tiêu, thuật toán còn bốn bước | đã sửa |
| nhẹ | L07-29 | "$\varepsilon$-tham lam" ở dòng đầu ra bị ngắt tại gạch nối cuối dòng | điều phối | Bọc nowrap cụm này | đã sửa |
| nhẹ | L07-31, câu hỏi | "Hai mục tiêu" chưa gọi tên | mạch | "mục tiêu Sarsa và Q-learning có khác nhau không?" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | L07-31, câu sau công thức | Dấu hai chấm kiểu tiết lộ trước "học khác chính sách" | mạch | "…mục tiêu theo chính sách tham lam, nên Q-learning học khác chính sách"; nhãn "điểm đối chiếu thứ hai" chuyển vào ghi chú diễn giả để trang vừa khung (điều phối sửa trực tiếp) | đã sửa |
| L07-32 | toán | nhẹ | Ghi chú diễn giả, ghi chú 13.2: câu đối chiếu "bỏ một yếu tố thì có kết quả hội tụ" nói rộng hơn ba trường hợp nêu ra | Viết lại: "Bỏ một yếu tố thì nguồn bất ổn này không còn: TD tuyến tính theo chính sách hội tụ; Q-learning dạng bảng hội tụ; Monte Carlo không bootstrap, khi khác chính sách dùng lấy mẫu quan trọng nhưng phương sai có thể lớn" (ghi chú diễn giả dẫn "phần trước", ghi chú bài giảng dẫn "mục 10.4") | đã sửa |
| L07-32 | điều phối (no-ai-slop) | nhẹ | Mặt trang mở câu bằng siêu ngôn ngữ "Theo nguồn (tr. 41), …"; hộp "Hướng khắc phục trong nguồn:" | Đổi thành "Khi bootstrap, học khác chính sách và xấp xỉ hàm cùng có mặt, TD và Q-learning có thể phân kỳ (nguồn tr. 41)." và "Hướng khắc phục (nguồn tr. 41):"; ghi chú 13.2 đổi tương ứng | đã sửa |
| L07-32 | mạch | nhẹ | Mặt trang, đoạn 2: "Q-learning tuyến tính ngoài thiết lập theo chính sách cần điều kiện riêng" chưa nói điều kiện cho việc gì và so với gì | Đổi thành "Vì vậy bảo đảm hội tụ cho Q-learning tuyến tính cần điều kiện riêng, chặt hơn TD theo chính sách."; ghi chú 13.2 đổi tương ứng | đã sửa |
| L07-32 | mạch | nhẹ | Câu đối chiếu bỏ một yếu tố (trùng phát hiện toán ở trên) | Gộp với sửa toán; thêm "mỗi trường hợp dưới giả thiết riêng" cho TD tuyến tính theo chính sách và Q-learning dạng bảng, ở ghi chú diễn giả và ghi chú 13.2 | đã sửa |
| L07-32 | mạch | nhẹ | Ghi chú diễn giả thiếu thuật ngữ gốc cho các hướng khắc phục | Thêm câu: đổi trọng số cập nhật, mạng mục tiêu (target network), điều chuẩn (regularization), cắt ngưỡng (truncation/clipping); ghi chú 13.2 thêm thuật ngữ gốc tương ứng | đã sửa |
| nhẹ | L07-33, bảng đáp án; ghi chú 13.3 | Ô kết luận của Sarsa cụt ý | mạch | Ghi chú 13.3 viết đủ "chưa đủ ba; nhưng chính sách đổi theo $w$, nên vẫn cần giả thiết riêng". Trên mặt trang, ô dài hơn làm bảng giãn cột và tràn 55px, nên giữ ô ngắn; hệ quả nêu ở ghi chú diễn giả (điều phối) | đã sửa một phần |
| nhẹ | L07-33 (ghi chú diễn giả), ghi chú 13.3 | Khuôn "là X, không phải Y" | mạch | "Ba câu kiểm tra chỉ dùng để phân loại; cách khắc phục là các hướng ở trang trước (mục 13.2)" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | L07-33 (ghi chú diễn giả) | `^\top` và "ε" trần khác quy ước của deck | toán | Đổi sang `^T` và $\varepsilon$ (điều phối sửa trực tiếp) | đã sửa |
| L07-34 | mạch | nhẹ | Bản đồ chủ đề còn mục "Kết quả MDP tuyến tính" ở nhóm `bổ sung`, không khớp mục 14 mới | Quyết định điều phối: topic-14 chuyển sang nhóm `cốt lõi`, đổi tên "Phạm vi lý thuyết" (vai trò: bảng phạm vi các kết quả hội tụ; đọc thêm MDP tuyến tính), ghi rõ 14.2 là đọc thêm; đặt mục bản đồ trước topic-12; câu mô tả bốn nhóm sửa số lượng (cốt lõi 13 chủ đề, bổ sung chỉ topic-15). Theo dõi: đổi tên topic-12 ở L07-35/36 để không trùng | đã sửa |
| L07-34 | mạch | nhẹ | Mặt trang thiếu câu dẫn nêu ý của bảng | Thêm "Mỗi kết quả hội tụ trong bài chỉ đúng trong thiết lập của nó." trên bảng | đã sửa |
| L07-34 | mạch | nhẹ | Ghi chú diễn giả và 14.1: "TD … không trực tiếp tối ưu chất lượng điều khiển" diễn đạt chưa sát nguồn tr. 43 | Đổi thành "TD tìm điểm cố định Bellman chiếu; mục tiêu này không trực tiếp đo chất lượng điều khiển (nguồn tr. 43)." | đã sửa |
| L07-35 | mạch | nhẹ | Bước 1 "Miền đặc trưng (…)" chưa thành câu rõ nghĩa | Đổi thành "Đặc trưng xác định trên trạng thái hay cặp trạng thái–hành động; kích thước của $x$ và $w$." trên mặt trang và 15.1; mặt trang rút đuôi thành "kích thước $x$, $w$" để bước 1 giữ một dòng | đã sửa |
| L07-35 | mạch | nhẹ | Ghi chú diễn giả và 15.1: điểm đối chiếu thứ ba chưa gọi tên, chưa nói vì sao chính sách đổi theo $w$ | Đổi thành "điểm thứ ba (cách cải thiện chính sách): trong dự đoán, chính sách cố định; trong điều khiển, chính sách được cải thiện theo $\hat q$ nên đổi theo $w$." | đã sửa |
| L07-35 | mạch | nhẹ | 15.1: bài kiểm tra thiếu gợi ý | Thêm khối `hint`: "Đi lần lượt năm bước; ở bước 5, tìm dòng của bảng mục 14.1 có cùng thiết lập." | đã sửa |
| L07-36 | toán | trung bình | Bảng mặt trang nêu kết luận hội tụ mà không kèm giả thiết | Thêm cột "Giả thiết": Monte Carlo "$\pi$, $\mu$ cố định; Robbins–Monro"; TD(0) "$\pi$ cố định, ergodic, $\gamma<1$, $\Phi$ đủ hạng"; Sarsa, Q-learning "cần giả thiết riêng". Dòng Monte Carlo rút thành "gradient đầy đủ; hội tụ tới cực tiểu $J_\mu$" (lý do "mục tiêu không chứa $w$" chuyển vào ghi chú diễn giả và 15.2) để giữ một dòng; CSS cục bộ chỉ chỉnh lề và độ rộng cột, không giảm cỡ chữ | đã sửa |
| L07-36 | mạch | trung bình | Chưa thu hồi M2 (tổng quát hóa, vai trò đặc trưng) | Câu dẫn: "Tham số dùng chung $w$ cho phép tổng quát hóa và làm việc với không gian lớn hoặc liên tục; chất lượng xấp xỉ phụ thuộc đặc trưng." Ghi chú diễn giả và 15.2 thêm: cùng vector đặc trưng thì cùng dự đoán; sai số xấp xỉ không giảm khi thêm dữ liệu (mục 5.3) | đã sửa |
| L07-36 | mạch | nhẹ | Ô "Sarsa, Q-learning" gộp hai trường hợp khác nhau | Tách hai dòng: Sarsa "chính sách đổi theo $w$"; Q-learning "thêm khác chính sách: đủ bộ ba bất ổn"; 15.2 tách tương ứng | đã sửa |
| L07-36 | mạch | nhẹ | Chưa thu hồi khó khăn thứ ba ở đầu bài (dữ liệu không iid) | Ghi chú diễn giả và 15.2: dữ liệu không iid nằm trong giả thiết lấy mẫu; Monte Carlo theo lượt cần kết quả cho chuỗi Markov trộn, TD cần chuỗi ergodic | đã sửa |
| L07-36 | mạch | nhẹ | 15.2 lời giải: câu cuối chưa sát ý | Đổi thành "Thứ tự này đo độ khó của phân tích hội tụ, không xếp hạng hiệu quả thực nghiệm." | đã sửa |
| L07-36 | điều phối | nhẹ | Bản đồ chủ đề ghi thời lượng từng mạch và "SARSA" | Bỏ thời lượng (chỉ giữ trong planning), giữ tên sáu mạch; "SARSA" → "Sarsa" ở dòng mô tả và mục topic-11. Topic-16 để `X01`–`X03` | đã sửa |
| L07-36 | bố cục | nhẹ | Bảng ba cột và hộp hai câu làm trang tràn | Hộp Bài 08 rút còn một câu ("Bài 08 thay $x(s,a)^Tw$ bằng mạng nơ-ron (Deep Q-Network); bảo đảm tuyến tính không tự chuyển sang."); mạng mục tiêu và bộ nhớ phát lại nằm trong ghi chú diễn giả và 15.2 | đã sửa |
| nhẹ | L07-36, bảng | "cực tiểu $J_\mu$" (thống nhất "điểm cực tiểu" như L07-17, L07-25) và dấu hai chấm kiểu tiết lộ ở dòng Q-learning | điều phối | "hội tụ tới điểm cực tiểu $J_\mu$"; "thêm khác chính sách, nên đủ bộ ba bất ổn" | đã sửa |
| X01 | mạch | nhẹ | Ghi chú 8.2: Bài tập 6 là một đoạn văn, không theo dạng bài tập như Bài tập 4 | Chuyển thành khối `::: exercise Bài tập 6` (đề theo phiếu, ghi chú phiếu dùng chỉ số $t$), `hint` và `solution` riêng; lời giải giữ nội dung Robbins–Monro hiện có, nói rõ giả thiết độ lớn cập nhật bị chặn ở điều kiện thứ nhất, thêm ví dụ $1/n$ và $1/\sqrt n$ của mục 8.1 | đã sửa |
| X01 | mạch | nhẹ | Mặt trang chưa ghi nguồn bài tập | Mở đề bằng "Bài 4, phiếu bài tập tuần 7. Cho …" | đã sửa |
| nhẹ | X02, tiêu đề cột bảng đáp án | Tiêu đề cột ghi chuyển vị trong khi ô viết vector cột | mạch | Bỏ $^T$ ở "(2) $x(S_t,A_t)$", "(3) $w_{t+1}$" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | X02, đề bài | Câu (3) không ghi quy tắc cập nhật | mạch | "(3) cập nhật tuần tự $w\leftarrow w+\alpha[G_t-\hat q(S_t,A_t,w)]\,x(S_t,A_t)$", giữ công thức trên một dòng (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | X02, đề bài | Sau khi giữ công thức cập nhật trên một dòng, trang đè chân trang 6px (commit 3cb105c) | điều phối | Rút "(2) viết $x(S_t,A_t)$" và "(4) tính $\hat q$ tại ba cặp với $w_3$"; đáy 684, chân trang 704 | đã sửa |
| nhẹ | Toàn deck, bảng (`L07-25`, `L07-33`, `L07-34`, `L07-36`, `X02`, `X03`) | Chữ trong bảng 0,72em theo quy tắc chung `.reveal.lecture-deck table{font-size:.9em}` của `lecture-slide.css`, dưới mức 0,75em cho chữ thân | kiểm tra toàn deck | Giữ: 0,72em so với gốc bằng 0,9 cỡ chữ trang theo hệ CSS dùng chung, giống Bài 05–06; không sửa `lecture-slide.css` (quyết định điều phối) | giữ |
| nhẹ | `L07-09`, khối vector đặc trưng | CSS cục bộ `.math-large{font-size:.85em}` làm chữ trong ma trận còn 0,68em | kiểm tra toàn deck | Giữ: `.math-large` gốc là 1,12em, nhân 0,85 còn khoảng cỡ chữ thân sau hệ số KaTeX; chữ trong ma trận đọc được ở 16:9 (quyết định điều phối) | giữ |
| nhẹ | `L07-12` | Chỉ số trên $y_t^{\mathrm{MC}}$ xuất hiện trước khi `L07-13` định nghĩa "Monte Carlo (MC)" | kiểm tra toàn deck | Thêm "(MC)" ở lần đầu viết "Monte Carlo" trên mặt trang `L07-12` (thẻ "Mục tiêu không chứa $w$"); bỏ "(MC)" ở `L07-13` để chỉ định nghĩa một chỗ; khung `L07-12` đáy 698, `L07-13` đáy 682 | đã sửa |
| nhẹ | X03, đề bài | Hai cột $\hat q$ không cho biết dùng trọng số nào | mạch | Thêm vào câu (1): "(hai giá trị $\hat q$ cùng dùng $w_t$)" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | `L07-09`, `L07-27`, chú thích hình | Chú thích 0,656em so với gốc | kiểm tra toàn deck | Giữ: 0,656em gốc bằng 0,82 cỡ chữ trang, trên ngưỡng 0,75 so với chữ trang (quyết định điều phối) | giữ |
| nhẹ | Ghi chú bài giảng, toàn tệp | Còn "MC" ở bản đồ chủ đề và mục ký hiệu, "(MC)" định nghĩa hai lần, "nêu đích khác chính sách", vector mục 5.1 dùng dấu phẩy, "chuẩn hoá"; tên hai mục bản đồ ("Giới hạn của bảng tra", "Mở đầu: từ bảng giá trị…") lệch tiêu đề `##` | dọn cuối | Thay bằng "Monte Carlo" (định nghĩa "(MC)" chỉ ở đoạn mở đầu); "nêu mục tiêu khác chính sách"; vector dấu chấm phẩy; "chuẩn hóa"; mục bản đồ đổi thành "Nhu cầu xấp xỉ hàm", "Mở đầu". Đã quét: không còn "return", "tự khởi tạo", "ε-greedy", "i.i.d.", $v^\pi$, $V^\pi$, $Q^\pi$; "SARSA" chỉ còn trong tên bài báo; "semi-gradient" chỉ trong câu trích phiếu. 41 tiểu mục khớp tiêu đề trang theo thứ tự trình chiếu; mọi tham chiếu "mục N" trỏ tới mục có thật; mỗi `note-topic-id` đứng trước đúng một `##` chủ đề | đã sửa |
| nhẹ | `outline.md`, `storyboard.md` | Tên mạch và mô tả còn "MC", "SARSA", "return", "đích" (nghĩa mục tiêu), "$\varepsilon$-greedy"; hàng HW 1–3, 5–6 trỏ `note-for-author.md`; hàng chữa bài và HW 4, 7, 8, nguồn tr. 42–44 chưa theo deck hiện tại | dọn cuối | Thay thuật ngữ (giữ "chính sách đích", "tới đích", "Trang đích"); HW 1–3, 5–6 trỏ ghi chú diễn giả `L07-36` và các mục 2.1, 8.2, 10.2–10.3, 11.1, 13.2; chữa bài theo tên ba trang dọc; tr. 42–43 ghi kết quả LSVI ở ghi chú diễn giả và mục 14.2; tr. 44 trỏ `L07-36`. Đối chiếu: 40 mã đúng thứ tự deck; phút từng trang chính cộng 120 (111 cốt lõi, 9 linh hoạt), chữa bài 30; bảy SVG khớp `img/lec-07/` và các tệp deck dùng; ánh xạ 16 chủ đề khớp `data-note-topic-id` | đã sửa |

### Kiểm định cuối của điều phối — 03-10-2026

Phạm vi đã làm: bước 0 (chuyển sang `lecture-deck`) và 40 trang theo thứ tự trình chiếu, gồm trang thêm L07-20b và đổi chỗ L07-30 trước L07-29; mỗi trang một commit (deck, mục ghi chú bài giảng tương ứng, planning), push ngay sau commit; thẻ Bài 7 trên `index.html` thêm ở commit của L07-01. Mỗi trang qua: bảng rà soát của điều phối (`.lec07-work/plan-lec07.md`) → tác tử biên tập (no-ai-slop Edit, tự rà góc nhìn sinh viên và toán) → hai tác tử rà soát chỉ đọc chạy song song (toán–RL; mạch lập luận–góc nhìn sinh viên kèm no-ai-slop Detect) → áp phát hiện (một số sửa nhẹ do điều phối làm trực tiếp, đã ghi) → kiểm trình duyệt → commit, push. Không có phát hiện chặn bàn giao hoặc nghiêm trọng còn mở; mọi phát hiện trung bình đã sửa; các cờ cỡ chữ ghi "giữ" kèm lý do.

Kiểm của điều phối (Playwright Chromium, `reloadserver` cổng 8766, tắt hiệu ứng chuyển trang): 40 trang ở 1600×900 và 390×844, 80/80 đạt: không lỗi console hoặc trang, không `.katex-error`, không tài nguyên hỏng, không yêu cầu mạng ngoài, không cuộn ngang, không tràn khung hoặc đè chân trang; điều hướng bàn phím chạy. 40 `data-slide-id` duy nhất, sáu `<section>` ngoài; ghi chú diễn giả không chứa mã trang hay lời chỉ đạo giảng viên. Ảnh đã xem trực tiếp ở mỗi bước trang. Trình xem ghi chú: 1066 biểu thức KaTeX, 0 lỗi, không yêu cầu mạng ngoài; lỗi CSP về script nội dòng có sẵn ở trình xem. `index.html`: hai liên kết của thẻ Bài 7 (bài giảng, ghi chú) trả 200. Thư mục làm việc `.lec07-work/` (bị `.gitignore` bỏ qua) được xóa sau khi xong.

## Rút gọn chữ trên trang — 03-10-2026

Yêu cầu của người dùng: một số trang quá nhiều chữ, giải thích dài dòng; rút gọn theo `no-ai-slop` (Edit), giọng ngắn gọn, học thuật; dùng hình minh họa khi hợp lý; không tham chiếu "ví dụ/trang trước", thay bằng hình hoặc nêu lại dữ kiện.

Quy ước: mặt trang giữ luận điểm, công thức, dữ kiện và câu hỏi; lý giải, điều kiện phụ và liên hệ nguồn chuyển vào ghi chú diễn giả, không mất nội dung. Ghi chú bài giảng chỉ sửa khi nội dung hoặc hình trên mặt trang đổi. Mục tiêu khoảng ≤85 từ chữ (không tính công thức và tiêu đề) cho trang nội dung; không giảm cỡ chữ; giữ đúng toán và các sửa của lượt rà trước. Số từ đo bằng cùng một script trên mặt trang (bỏ ghi chú diễn giả, công thức `$…$`, `$$…$$` và tiêu đề `h2`).

Vai trò: biên tập là tác tử "Editor lượt hai" (fork, Opus 5.5, effort high), tác tử duy nhất ghi tệp; rà soát do hai tác tử rà soát cũ của lượt 02-10-2026 đảm nhận, theo phân công của điều phối.

### Bảng từng trang

| Trang | Vấn đề | Thay đổi | Ghi chú diễn giả/ghi chú bài giảng |
|---|---|---|---|
| L07-02 | 108 từ; thẻ "Bài 05–06" liệt kê đủ điều kiện hội tụ dạng bảng; thẻ "Bài này" hai câu | 74 từ. Thẻ trái còn một câu ("Mỗi trạng thái hoặc cặp có một giá trị riêng; chứng minh hội tụ xét từng ô"); thẻ phải còn một câu ("dùng chung $w$, nên một cập nhật đổi ước lượng ở nhiều trạng thái"); giữ hộp ba điểm đối chiếu, bỏ "trong bài" | Ghi chú diễn giả nhận điều kiện thăm vô hạn lần, Robbins–Monro, GLIE (Monte Carlo, Sarsa), Q-learning dạng bảng và câu "lập luận theo từng ô không còn áp dụng trực tiếp". Ghi chú bài giảng 1.1 đã có đủ, không sửa |
| L07-04 | 120 từ; câu mở có nhận xét "dễ phân tích nhưng khó mở rộng"; ý thứ ba kèm lý giải dài | 84 từ. Câu mở chỉ nêu bảng lưu gì; ba ý ngắn, mỗi ý một dòng; ý thứ ba giữ định nghĩa iid | Ghi chú diễn giả nhận "bảng dễ phân tích nhưng khó mở rộng" và lý giải "mẫu trong lượt phụ thuộc nhau, phân phối trạng thái đổi theo chính sách". Ghi chú bài giảng 2.1 đã có đủ, không sửa |
| L07-07 | Thiết lập dài; câu $\mu$ kèm "$\mu(s)$ lớn được ưu tiên"; câu dẫn "theo sai số bình phương có trọng số" lặp nghĩa công thức | 59 từ. Gộp thiết lập vào một ý; câu dẫn "Chọn $w$ để $\hat v(\cdot,w)$ gần $v_\pi$:"; câu $\mu$ chỉ còn định nghĩa; hộp viết lại gọn | Ghi chú diễn giả nhận "sai số bình phương có trọng số" và "trạng thái có $\mu(s)$ lớn được ưu tiên". Ghi chú bài giảng 4.1 đã có đủ, không sửa |
| L07-11 | 102 từ; ví dụ đặc trưng hằng và điều kiện "$\mathcal S$ hữu hạn" trên mặt trang; hộp mở bằng "Tổng quát hơn" | 81 từ. Bỏ ví dụ đặc trưng hằng và "Tổng quát hơn"; hộp một câu: lớp $\{\Phi w\}$ và sai số xấp xỉ là khoảng cách theo trọng số $\mu$ | Ghi chú diễn giả nhận ví dụ đặc trưng hằng (điều kiện $\mathcal S$ hữu hạn đã có trong ghi chú). Ghi chú bài giảng 5.3 đã có đủ, không sửa |
| L07-12 | 76 từ; câu mở hai câu; thẻ Monte Carlo dùng dấu hai chấm kiểu tiết lộ; dòng cuối "Điểm đối chiếu thứ nhất…" lặp ý hai thẻ | 54 từ. Câu mở một câu ("$J_\mu$ cần $v_\pi$ chưa biết; thay $v_\pi(S_t)$ bằng mục tiêu cập nhật $y_t$ tính từ mẫu"); thẻ Monte Carlo một câu kết bằng "gọi là gradient đầy đủ"; bỏ dòng đối chiếu | Ghi chú diễn giả mở bằng câu điểm đối chiếu thứ nhất. Ghi chú bài giảng 6.1 đã có đủ, không sửa |
| L07-14 | Câu dẫn tham chiếu "đã dùng ở phần tổng quát hóa"; câu dẫn chữ hai dòng trước công thức cập nhật | 35 → 13 từ. Bỏ câu dẫn chữ; công thức cập nhật ghi cả quy tắc: $w_{t+1}=w_t+\alpha e_t\,x(S_t)=w_t+0{,}1\cdot4\cdot(2;1)^T=(1{,}8;-0{,}6)^T$. Hàng cuối hai cột: hộp dự đoán mới và hình mới `mc-update-vector.svg` (gốc O, $w_t=(1;-1)$, $x(S_t)=(2;1)$ nét đứt, bước $0{,}4\,x(S_t)$ tới $w_{t+1}=(1{,}8;-0{,}6)$; `role="img"`, `title`/`desc`, alt cụ thể; nhãn khoảng 0,9 cỡ chữ thân) | Ghi chú diễn giả nhận câu "Lợi tức lớn hơn dự đoán, nên dự đoán được tăng theo hướng $x(S_t)$" kèm mô tả hình; câu về phần tổng quát hóa đổi thành "quy tắc cộng vào $w$ một bội của $x(S_t)$" (sửa toán 4). Ghi chú bài giảng 7.2 thêm một câu mô tả hình học của bước cập nhật (ghi chú chưa dùng ảnh) |
| L07-15 | Câu dẫn "Quy tắc ở ví dụ trước…"; hộp ba vế, có vế kỳ vọng theo $\mu$ | 57 → 42 từ. Câu dẫn nêu thẳng $\Delta w=\alpha e_t\,x(S_t)$; hộp hai câu ngắn (gradient đầy đủ; SGD) | Ghi chú diễn giả: thay "các số ở ví dụ trước" bằng dữ kiện $x(S_t)=(2;1)^T$, $w_t=(1;-1)^T$, $G_t=5$, $\alpha_t=0{,}1$; nhận vế "với $w$ cố định và $S_t\sim\mu$, trung bình của bước là hướng giảm của $J_\mu$". Ghi chú bài giảng 7.3 không đổi |
| L07-16 | Câu hỏi tham chiếu "của ví dụ cập nhật Monte Carlo" | 58 → 54 từ. Câu hỏi nêu thẳng dữ kiện: "một cập nhật cho $\Delta w=(0{,}8;0{,}4)^T$; dự đoán tại đặc trưng $(1;0)^T$ đổi bao nhiêu?" | Ghi chú diễn giả và ghi chú bài giảng 7.4 không đổi |
| L07-17 | 104 từ (theo script; 138 theo đếm của điều phối); hộp giả thiết bốn câu (lồi, chuỗi Markov, điểm cực tiểu, $v_\pi$) | 49 từ. Giữ phát biểu nguồn tr. 34 (bỏ định nghĩa lại iid, đã có ở `L07-04`), câu nối "Với $S_t\sim\mu$, đó cũng là cực tiểu của $J_\mu$:" và phân tích phương sai–độ lệch; hộp giả thiết một dòng | Ghi chú diễn giả nhận: tính lồi là hệ quả của mô hình tuyến tính; dự đoán hội tụ tới điểm cực tiểu $J_\mu$ trong lớp tuyến tính, bằng $v_\pi$ chỉ khi lớp hàm chứa $v_\pi$; mẫu trong lượt tương quan nên cần phiên bản định lý cho chuỗi Markov trộn. Ghi chú bài giảng 8.1 đã có đủ, không sửa |
| L07-18 | 73 từ; câu mở nhắc Bài 05; ý bootstrap dài; ý trạng thái kết thúc có giải thích | 46 từ. Câu mở một câu ("Monte Carlo chờ hết lượt…; TD(0) thay $G_{t+1}$ bằng dự đoán hiện tại"); ba ý ngắn, giữ nguồn tr. 35 | Ghi chú diễn giả nhận "giống TD(0) dạng bảng ở Bài 05" và "giá trị tiếp nối bằng 0". Ghi chú bài giảng 9.1 không đổi |
| L07-19 | Câu dẫn "Dùng quy tắc như Monte Carlo…" | 35 → 31 từ. "Cập nhật $\Delta w=\alpha\,\delta_t\,x(S_t)$, với mục tiêu TD thay cho lợi tức:" | Không đổi |
| L07-20 | 69 từ; câu mở hai câu; câu bán gradient kèm "tức giữ mục tiêu cố định…" và trích nguồn; hộp có vế so với SGD Monte Carlo | 42 từ. Câu mở một câu ("(mục tiêu chứa $w$)"); "TD(0) bỏ phần $\gamma\delta_tx(S_{t+1})$ đến từ mục tiêu, nên gọi là bán gradient:"; hộp một câu | Ghi chú diễn giả nhận "giữ mục tiêu cố định khi lấy đạo hàm (nguồn tr. 32, 35–36)" và vế "không phân tích được như SGD của Monte Carlo"; "ví dụ trước" đổi thành "ví dụ số TD(0)". Ghi chú bài giảng 9.3 không đổi |
| L07-20b | Hộp câu kết lặp nội dung các bước | 68 → 49 từ. Bỏ hộp | Ghi chú diễn giả mở bằng câu "Mỗi bước dùng một chuyển tiếp…; $y$ và $\delta$ tính bằng cùng $w$ trước khi cập nhật". Ghi chú bài giảng 9.4 không đổi |
| L07-21 | 73 từ; câu mở dài ("Để biết TD(0) dừng ở đâu…", định nghĩa $\Phi$, nhắc Bài 04); câu sau hình có "Trang sau cho thấy…" | 50 từ. Câu mở: lớp $\{\Phi w\}$, $T_\pi v=r_\pi+\gamma P_\pi v$ với chú thích ngắn $r_\pi$, $P_\pi$; câu sau hình bỏ vế dẫn trang sau | Ghi chú diễn giả nhận câu hỏi "TD(0) dừng ở đâu", hàng của $\Phi$, nhắc Bài 04, câu dẫn trang sau. Ghi chú bài giảng 10.1 không đổi |
| L07-22 | Câu mở trỏ "kỳ vọng một bước của trang trước"; dài | 52 → 30 từ. "Giữ $w$ cố định, lấy $S_t\sim d_\pi$ (phân phối dừng dưới $\pi$, giả sử tồn tại), $D=\operatorname{diag}(d_\pi)$. Vì $\mathbb E[y_t^{\mathrm{TD}}\mid S_t=s]=(T_\pi\Phi w)(s)$,"; hộp gọn | Ghi chú diễn giả: "dùng kết quả … ở trang trước" thay bằng lý do (kỳ vọng một bước của mục tiêu TD là ảnh Bellman); nhận "tần suất dài hạn", "$\mu=d_\pi$". Ghi chú bài giảng 10.2 không đổi |
| L07-23 | 73 từ; "điều kiện dừng ở trang trước"; hộp dài kèm trích nguồn | 52 từ. Định nghĩa $\Pi_D$ viết trong dòng; hàng hai cột: hình `projected-bellman.svg` (tái dùng, alt thêm "tại điểm cố định, hình chiếu này trùng Φw") và câu "Hình chiếu là điểm có phần dư trực giao…; vì vậy $b-Aw=0$ nghĩa là $\Pi_DT_\pi(\Phi w)$ trùng $\Phi w$:"; công thức tương đương giữ; hộp một câu so sánh TD và Monte Carlo | Ghi chú diễn giả mở bằng "$b-Aw=0$ là điều kiện dừng về trung bình", nhận câu so sánh đầy đủ; câu về hình đổi thành "Trên hình, … hình vẽ một điểm $\Phi w$ chưa là điểm cố định". Ghi chú bài giảng 10.3 thêm một câu: "Trên hình của mục 10.1, điểm cố định là trường hợp hình chiếu trùng $\Phi w$" |
| L07-24 | 96 từ; câu mở hai câu; ý dữ liệu lặp "phân phối dừng duy nhất" | 85 từ. Bỏ câu "$Aw=b$ chỉ mô tả điểm dừng về trung bình" (vào ghi chú); ý dữ liệu "chuỗi ergodic, $d_\pi$ duy nhất, $d_\pi(s)>0$ mọi $s$"; giữ đủ giả thiết: $\pi$ cố định, theo chính sách, ergodic, $d_\pi>0$, $\gamma<1$, đặc trưng bị chặn, $\Phi$ đủ hạng cột, Robbins–Monro | Ghi chú diễn giả mở bằng câu điểm dừng về trung bình. Ghi chú bài giảng 10.4 không đổi |
| L07-19, L07-25 (xem lại) | L07-25 không có tham chiếu ví dụ trước; bảng và câu hỏi gọn (80 từ) | L07-25 không đổi | — |
| L07-26 | 111 từ; đoạn mở dài (dự đoán so với điều khiển, Bài 06, $q_\pi$/$q_*$, $\pi_w$); hai ý đầu dòng và hộp về chính sách đổi, dữ liệu không dừng | 20 từ. Một câu: "$\hat q(s,a,w)$ xấp xỉ $q_\pi$ (Sarsa) hoặc $q_*$ (Q-learning); chính sách $\pi_w(s)\in\arg\max_a\hat q(s,a,w)$ đổi khi $w$ đổi (nguồn tr. 38–39)". Hình mới `control-loop.svg`: vòng sáu khối $w$ → $\hat q$ → chính sách $\varepsilon$-tham lam $\pi_w$ → dữ liệu $(S,A,R,S')$ → mục tiêu $y$ (TD: chứa $w$) → cập nhật $w$ theo $\delta=y-\hat q$; `role="img"`, `title`/`desc`, alt cụ thể; chữ khối 34–36 đơn vị (khoảng 0,9 cỡ chữ thân) | Ghi chú diễn giả nhận: dự đoán giữ $\pi$ cố định, Bài 06, mô tả vòng trên hình, chính sách hành vi/đích (điểm đối chiếu thứ hai), chính sách đổi theo $w$ (điểm thứ ba), câu hộp về mục tiêu thay đổi và dữ liệu không dừng (tr. 39). Ghi chú bài giảng 12.1 thêm một câu mô tả vòng học |
| L07-27 | Xem lại: 49 từ, không tham chiếu ví dụ trước | Không đổi | — |
| L07-28 | 83 từ; câu mở nhắc Bài 06 và "phá hòa cố định"; câu sau công thức hai câu kèm "(học theo chính sách)" | 63 từ. Câu mở một câu ("Thay $Q(S_{t+1},A_{t+1})$ của Sarsa dạng bảng bằng $\hat q(S_{t+1},A_{t+1},w_t)$; hành động chọn theo $\varepsilon$-tham lam của $\hat q(\cdot,\cdot,w_t)$:"); câu sau công thức một câu | Ghi chú diễn giả nhận Bài 06, quy tắc phá hòa, "Sarsa học theo chính sách". Ghi chú bài giảng 12.3 không đổi |
| L07-30 | 27 từ; câu dữ kiện dài; chuỗi chỉ nhắc bằng chữ | 19 từ. Hình mới `chain-strip-dc.svg` ở đầu trang (dải chuỗi một hàng, cạnh D → C nét đậm; cao 112 px); dữ kiện một dòng "mẫu đầu tiên $(D,0,-1,C,0)$"; hàng $\hat q(D,0,w_0)=3$, $\hat q(C,0,w_0)=2$, $\delta_0$ gộp một dòng; hộp bỏ "$0{,}2\cdot11$" | Ghi chú diễn giả nhận bộ năm $(S_0,A_0,R_1,S_1,A_1)$ (tên Sarsa), phép tính $3+1-1$, $2+1-1$; "như nhận xét ở ví dụ Monte Carlo" thay bằng dữ kiện ($x(S_t)=(2;1)^T$, $\alpha=0{,}1$, $\alpha\|x\|^2=0{,}5$). Ghi chú bài giảng 12.4 không đổi (12.2 đã mô tả chuỗi) |
| L07-29 | 78 từ; đầu vào liệt kê "quy tắc phá hòa"; bước 1–2 lặp "$\varepsilon$-tham lam của $\hat q(\cdot,\cdot,w)$"; hộp dài | 57 từ. Đầu vào bỏ "quy tắc phá hòa"; bước 1–2 gọn, giữ "Lặp $K$ lượt" và $\varepsilon$-tham lam; hộp "Chính sách đổi theo $w$, nên bảo đảm của TD tuyến tính không áp dụng trực tiếp (nguồn tr. 39)." | Ghi chú diễn giả nhận quy tắc phá hòa và câu "kết quả hội tụ cần giả thiết riêng (nguồn tr. 39, 45)". Ghi chú bài giảng 12.5 không đổi |
| L07-31 | 69 từ; câu "Cập nhật $w$ như Sarsa, với gradient $x(S_t,A_t)$" | 63 từ. Bỏ câu cập nhật (vào ghi chú); câu học khác chính sách giữ. Dải chuỗi: không áp dụng — thêm dải làm trang tràn 84 px kể cả khi rút câu; câu hỏi đã nêu đủ mẫu và $w_0$ | Ghi chú diễn giả mở đoạn kiểm số bằng câu cập nhật như Sarsa với gradient $x(S_t,A_t)$. Ghi chú bài giảng 13.1 không đổi |
| L07-32 | 89 từ; hộp hướng khắc phục kèm "quan trọng trong học sâu" | 84 từ. Đảo thứ tự hai câu (phát biểu nguồn tr. 41 trước, "Q-learning tuyến tính có đủ ba yếu tố" sau); hộp bỏ vế "quan trọng trong học sâu" | Ghi chú diễn giả nhận "đặc biệt quan trọng trong học sâu"; "(phần trước)" đổi thành "(điều kiện Tsitsiklis–Van Roy)". Ghi chú bài giảng không đổi |
| L07-33 | 104 từ; câu hỏi lặp "ba câu kiểm tra"; ghi chú diễn giả trỏ "trang trước", "phần trước" | 100 từ. Câu hỏi "áp dụng cho Q-learning tuyến tính và Sarsa tuyến tính"; ô kết luận dùng dấu chấm phẩy. Ba thẻ câu kiểm tra và bảng đáp án giữ (nội dung chính của trang kiểm tra) | Ghi chú diễn giả nêu thẳng các hướng khắc phục và "điều kiện Tsitsiklis–Van Roy". Ghi chú bài giảng không đổi |
| L07-34 | 119 từ; ô bảng dài | 92 từ. Ô bảng gọn: "SGD trên mất mát lồi; hội tụ tới điểm cực tiểu $J_\mu$ (lấy mẫu, Robbins–Monro)"; "TD tuyến tính theo chính sách, chuỗi ergodic ($d_\pi$)" / "hội tụ tới điểm cố định Bellman chiếu (điều kiện Tsitsiklis–Van Roy)"; "Sarsa, Q-learning với xấp xỉ hàm" / "không suy ra từ hai dòng trên; cần giả thiết riêng"; "cần phân tích riêng" | Ghi chú diễn giả và ghi chú bài giảng 14.1 đã có đủ, không đổi |
| L07-35 | 116 từ | 102 từ. Bước 5 "Chỉ nêu hội tụ khi giả thiết khớp một dòng của bảng phạm vi" (liệt kê lấy mẫu, hạng, bước học có trong lời giải ở ghi chú); câu hỏi và đáp án ngắn hơn. Năm bước giữ đủ ý | Ghi chú diễn giả và ghi chú bài giảng 15.1 không đổi |
| L07-36 | 106 từ | 101 từ. Câu dẫn gọn; bảng giữ đủ cột "Giả thiết" | Không đổi |
| X01 | Xem lại: 58 từ, không tham chiếu ví dụ trước | Không đổi | — |
| X02 | "Chuỗi và đặc trưng như phần điều khiển" | 35 → 31 từ. Thay bằng "$x(s,a)=(d_{\text{trái}}(s);u(a);1)^T$, $d_{\text{trái}}=1,2,3$ tại B, C, D, $u(0)=1$". Dải `chain-strip.svg`: không áp dụng — trang chỉ còn khoảng 20 px trống (khung 1280), dải cần khoảng 120 px; hạ dải dưới 112 px thì nhãn còn dưới 0,65 cỡ chữ thân | Ghi chú diễn giả: câu so sánh "giống ví dụ Sarsa trước đây… khác ví dụ Monte Carlo một bước" thay bằng nhận xét độc lập về $\alpha\|x\|^2$ |
| X03 | "Chuỗi và đặc trưng như phần điều khiển" | 35 → 30 từ. Thay bằng "$x(s,a)=(d_{\text{trái}}(s);u(a);1)^T$, $d_{\text{trái}}=2,3$ tại C, D, $u(0)=1$, $u(1)=-1$". Dải chuỗi: không áp dụng, cùng lý do X02 | Không đổi |
| `outline.md`, `storyboard.md` | Danh sách "Bảy SVG" lỗi thời; luận điểm trang có hình mới chưa ghi | `outline.md` "Tài sản trực quan": mười SVG deck dùng, kèm trang; ghi `chain-strip.svg` đã tạo nhưng không dùng. `storyboard.md`: dòng `L07-14`, `L07-23`, `L07-26`, `L07-30`, `L07-31`, `X02`, `X03` ghi hình hoặc dữ kiện mới | — |

### Phát hiện rà soát của đợt rút gọn

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa | trạng thái |
|---|---|---|---|---|---|
| nhẹ | L07-11, hộp | Bỏ "($\mathcal S$ hữu hạn)" khi $\Phi$ xuất hiện lần đầu | toán, mạch | Giữ lại "($\mathcal S$ hữu hạn)" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | L07-07, hộp | "mục tiêu tính từ mẫu" lệch thuật ngữ "mục tiêu cập nhật" | toán | "mục tiêu cập nhật tính từ mẫu" (điều phối) | đã sửa |
| nhẹ | L07-02, thẻ phải | Mất vế hệ quả nối hai thẻ | mạch | Thêm "; lập luận theo từng ô không còn dùng trực tiếp" (điều phối) | đã sửa |
| nhẹ | L07-04, ý 3 | Nhãn không iid thiếu lý do mà L07-17, L07-24 dựa vào | mạch | Thêm ": mẫu trong lượt phụ thuộc nhau" (điều phối) | đã sửa |
| trung bình | `L07-17` | Hộp giả thiết bỏ mất ý mẫu theo lượt tương quan | rà toán đợt 2 | Thêm "; mẫu theo lượt tương quan nên cần bản định lý cho chuỗi Markov trộn" | đã sửa |
| nhẹ | `L07-17` | "cực tiểu" chưa thống nhất với "điểm cực tiểu" | rà toán đợt 2 | "điểm cực tiểu" ở câu phát biểu nguồn và câu nối $J_\mu$ | đã sửa |
| nhẹ | `L07-15` | Câu mở chưa định nghĩa $e_t$ | rà toán đợt 2 | "Quy tắc $\Delta w=\alpha e_t\,x(S_t)$, với $e_t=G_t-\hat v(S_t,w_t)$, là hạ gradient trên mất mát mẫu $(S_t,G_t)$"; để vừa khung, câu nối rút thành "Với $\nabla_w\hat v(S_t,w)=x(S_t)$, bước … cho" (ý "mô hình tuyến tính $\hat v=x^Tw$" chuyển vào ghi chú diễn giả); đáy 673 | đã sửa |
| nhẹ | `L07-14`, ghi chú diễn giả | Còn tham chiếu "quy tắc đã dùng ở phần tổng quát hóa" | rà toán đợt 2; trùng phát hiện mạch 3 | "quy tắc $\Delta w=\alpha e_t\,x(S_t)$ cộng vào $w$ một bội của $x(S_t)$" | đã sửa |
| nhẹ | `L07-17` | Hộp chưa nêu kết quả hội tụ | rà mạch đợt 2; trùng phát hiện toán 1 | Thêm "Kết quả: điểm cực tiểu $J_\mu$, bằng $v_\pi$ chỉ khi lớp hàm chứa $v_\pi$."; 76 từ, đáy 650 | đã sửa |
| nhẹ | `L07-12` | Câu mở còn hai vế và trích nguồn trên mặt trang | rà mạch đợt 2 | "$v_\pi$ trong $J_\mu$ chưa biết; thay $v_\pi(S_t)$ bằng mục tiêu $y_t$ tính từ mẫu:"; "tr. 27, 32" đã có ở dòng nguồn ghi chú diễn giả; 48 từ | đã sửa |
| nhẹ | `L07-14` | Câu dẫn chữ có thể thay bằng hình nhỏ (tùy chọn) | rà mạch đợt 2 | Áp dụng: hình `mc-update-vector.svg` ở hàng cuối cạnh hộp dự đoán mới; trang vừa khung (đáy 682) | đã sửa |
| nhẹ | L07-23, đoạn cạnh hình | $b-Aw=0$ nêu như ký hiệu quen, chưa gọi là điều kiện dừng | mạch | "Vì vậy điều kiện dừng $b-Aw=0$ nghĩa là…" (điều phối sửa trực tiếp) | đã sửa |
| nhẹ | L07-23, hình; L07-19, hộp | Hình ghi $\Pi$ (dùng chung với L07-21, chưa có $D$); hộp L07-19 hai dòng là cầu nối số sang bán gradient | mạch | Giữ cả hai | giữ |
| nhẹ | L07-23, alt hình | Alt mô tả điểm cố định mà hình không vẽ | toán | "Hình vẽ một điểm Φw chưa là điểm cố định; tại điểm cố định, hình chiếu trùng Φw." (điều phối) | đã sửa |
| nhẹ | L07-23 | Chưa gọi $b-Aw=0$ là điều kiện dừng trung bình | toán, mạch | "điều kiện dừng trung bình $b-Aw=0$" (điều phối) | đã sửa |
| nhẹ | L07-20 (ghi chú diễn giả) | Hai câu trỏ ví dụ số trước | toán | "sau một cập nhật, $\hat v(S_{t+1},w)$ đổi nên mục tiêu đổi theo"; "Dạng tuyến tính là $\Delta w=\alpha\delta_tx(S_t)$" (điều phối) | đã sửa |
| trung bình | `L07-31` | Mặt trang thiếu dữ kiện đặc trưng để tự kiểm câu hỏi ($x(C,0)$, $x(C,1)$) | rà toán + mạch đợt 4 | Câu mở rút thành "Thay $A_{t+1}$ trong mục tiêu Sarsa bằng hành động cực đại:" (Bài 06, nguồn tr. 38 vào ghi chú diễn giả); câu học khác chính sách rút ngắn. Thử đặt `chain-strip.svg` (112 px) và dòng $x(s,a)=(d_{\text{trái}}(s);u(a);1)^T$: tràn 106 px, nên dùng phương án dự phòng: câu hỏi nêu thẳng $x(C,0)=(2;1;1)^T$, $x(C,1)=(2;-1;1)^T$; 51 từ, đáy 669 | đã sửa |
| nhẹ | `L07-26` | Thiếu ý dữ liệu không dừng trên mặt trang | rà toán đợt 4 | Chú thích dưới hình: "Chính sách và mục tiêu đổi theo $w$, nên dữ liệu không đến từ một phân phối cố định (nguồn tr. 39)."; 41 từ, đáy 651 | đã sửa |
| nhẹ | `L07-26`, ghi chú diễn giả | Kiểm điểm đối chiếu thứ hai còn trong ghi chú | rà mạch đợt 4 | Đã có: "chính sách đích xác định giá trị cần học, đó là điểm đối chiếu thứ hai (theo hay khác chính sách)" | không cần sửa |
| nhẹ | `control-loop.svg`, `chain-strip.svg`, `chain-strip-dc.svg` | `title`/`desc` cần khớp alt | rà toán đợt 4 | Ba tệp đã có `title` và `desc`; alt của các thẻ `img` dùng (`L07-26`, `L07-30`) đặt bằng đúng nội dung `desc` | đã sửa |
| nhẹ | `L07-29`, `L07-30`, ghi chú diễn giả | Còn trỏ "như trong ví dụ một cập nhật", "trong ví dụ Monte Carlo" | rà toán + mạch đợt 4 | `L07-29`: bỏ vế trỏ ví dụ; `L07-30`: thay bằng nhận xét độc lập "dự đoán dịch một phần $\alpha\|x(D,0)\|^2$ của sai số; lớn hơn 1 thì vượt mục tiêu, nhỏ hơn 1 thì chỉ tiến một phần" | đã sửa |
| nhẹ | `chain-strip.svg` | Chưa có trang dùng | rà mạch đợt 4 | Giữ; dùng ở `X02`, `X03` (đợt sau). `L07-31` không dùng vì tràn khung (xem dòng trên) | giữ |
| nhẹ | `L07-36` | Cột giả thiết thiếu điều kiện lấy mẫu (Monte Carlo) và Robbins–Monro (TD(0)) | rà toán đợt 5 | Thêm điều kiện lấy mẫu cho Monte Carlo ("$\pi$, $\mu$ cố định; mẫu iid hoặc chuỗi trộn") và Robbins–Monro cho cả hai. Ghi Robbins–Monro trong từng ô làm trang tràn 84 px, nên chuyển lên tiêu đề cột "Giả thiết (thêm Robbins–Monro)"; ô kết luận rút còn "gradient đầy đủ; điểm cực tiểu $J_\mu$", "bán gradient; điểm cố định Bellman chiếu", "khác chính sách, nên đủ bộ ba bất ổn"; chỉnh độ rộng cột cục bộ; đáy 686 | đã sửa |
| nhẹ | `L07-34` | Dòng Monte Carlo ghi chung "lấy mẫu" | rà toán đợt 5 | "(mẫu iid hoặc chuỗi trộn; Robbins–Monro)" | đã sửa |
| nhẹ | `L07-35` | Bước 5 và đáp án trỏ "bảng phạm vi", "dòng TD" | rà mạch đợt 5 | Bước 5 "Chỉ nêu hội tụ khi đủ giả thiết lấy mẫu, hạng và bước học."; đáp án "… dưới điều kiện Tsitsiklis–Van Roy, $w_t$ hội tụ tới nghiệm của $\Phi w=\Pi_DT_\pi(\Phi w)$"; ghi chú diễn giả nhận câu đối chiếu bảng phạm vi | đã sửa |
| nhẹ | `L07-35` | Bước 4 dài | rà mạch đợt 5 | "Theo hay khác chính sách; chính sách cố định hay đổi theo $w$."; tên hai chính sách (sinh dữ liệu, được đánh giá) vào ghi chú diễn giả | đã sửa |
| nhẹ | `L07-32` | Hai câu tách rời ý "đủ ba yếu tố" và hệ quả | rà mạch đợt 5 | Gộp: "Q-learning tuyến tính có đủ ba yếu tố, nên bảo đảm hội tụ cần điều kiện riêng, chặt hơn TD theo chính sách." | đã sửa |
| nhẹ | `L07-34` | Câu dẫn lặp ý tiêu đề | rà mạch đợt 5 | Bỏ câu dẫn; câu "Mỗi kết quả hội tụ trong bài chỉ đúng trong thiết lập của nó." mở đầu ghi chú diễn giả | đã sửa |

### Kiểm định cuối của lượt rút gọn — 03-10-2026

Năm đợt, mỗi đợt: biên tập (Agent fork, no-ai-slop Edit) → hai tác tử rà soát chỉ đọc mới (Agent fork, Opus 5.5; toán–RL; mạch lập luận–góc nhìn sinh viên kèm no-ai-slop Detect; tạo lại vì hai tác tử rà cũ không tiếp tục được sau khi phiên đổi) → áp phát hiện → kiểm trình duyệt → commit, push. Không còn phát hiện chặn bàn giao, nghiêm trọng hay trung bình mở. Mặt trang không còn câu trỏ "ví dụ/trang trước"; chỗ cần nhắc dùng hình (`mc-update-vector.svg` ở L07-14, `projected-bellman.svg` ở L07-23, `control-loop.svg` ở L07-26, `chain-strip-dc.svg` ở L07-30) hoặc nêu lại dữ kiện (L07-16, L07-22, L07-31, X02, X03). Kiểm của điều phối (Playwright, `reloadserver` cổng 8766): 40 trang ở 1600×900 và 390×844, 80/80 đạt, không lỗi console, không yêu cầu mạng ngoài, không tràn khung; trình xem ghi chú 1082 biểu thức KaTeX, 0 lỗi. Thư mục làm việc `.lec07-work/` (bị `.gitignore` bỏ qua) xóa sau khi xong.

## Bài thực hành: xấp xỉ hàm tuyến tính trên LunarLander không gió (2026-10-04)

### Phạm vi và quyết định

- Yêu cầu của người dùng: "làm bài thực hành cho bài 07, học xấp xỉ bằng hàm tuyến tính, không cần rời rạc hoá trạng thái nữa", sau đó "phần gợi mở có thể gợi mở về Double Q-Learning"; cùng các yêu cầu chung đã nêu cho thực hành Bài 04–06 (notebook standalone, ô Markdown giải thích bằng công thức trong bài, chú thích code, đánh giá qua nhiều lượt, trực quan hóa chính sách sau khi đánh giá kể cả baseline, gợi mở cuối bài, cột Thực hành trong `2627-1/index.html`). Đây là yêu cầu trực tiếp nên ngoại lệ "không tự tạo notebook" của AGENTS.md được áp dụng.
- Sản phẩm: `2627-1/materials/lec-07/thuc-hanh-lunarlander-xap-xi-tuyen-tinh.ipynb` (81 ô, 1,0 MB, lưu kèm output; ô code đầu `%pip install -q "gymnasium[box2d]>=1.0" numpy matplotlib`; chạy khoảng 7–8 phút trên CPU, bộ nhớ đỉnh đo được khoảng 0,5 GB).
- Nguồn: bài giảng gốc `lecture-07.pdf` tr. 24–26, 28–31 (ví dụ Lunar Lander tr. 29, mã hóa $x(s,a)$ tr. 31), 32–33, 37–39, 41, 43–45 (đối chiếu bằng pdftotext); ký hiệu và quy trình theo `materials/lec-07/lecture-note.md` (MC tuyến tính 7.4, TD(0) bán gradient 9.4, điểm cố định Bellman chiếu 10.3–10.4, Sarsa tuyến tính 12.5, Q-learning 13.1, bộ ba bất ổn 13.2, phạm vi 14); Sutton–Barto ấn bản 2 §6.7, §9.2, §9.4, §9.5.2, §9.5.4, §9.6, §9.8, §10.1, §11.2; Tsitsiklis–Van Roy (1997); Konidaris và cộng sự (2011); Lagoudakis–Parr (2003); van Hasselt (2010); Zou, Xu, Liang (2019) như bài giảng gốc tr. 45.
- Thiết kế: không rời rạc hóa; quan sát chuẩn hóa về $[0,1]$ (biên chọn không dùng tập kiểm tra); bốn họ đặc trưng (tuyến tính, đa thức bậc 2, Fourier bậc 2 và 3 với tối đa hai biến tương tác). Phần A dự đoán chính sách $\pi$ của Bài 05 (cùng dữ liệu, mốc bảng 9216 ô khớp 1627): MC tuyến tính, TD(0) bán gradient, MC theo lô, TD bình phương tối thiểu (LSTD) trên toàn bộ và trên đúng các lượt kết thúc. Phần B điều khiển: $x(s,a)$ bốn khối trên Fourier bậc 3 ($d=785$), Sarsa và Q-learning tuyến tính, $\alpha=0{,}1/\mathbb E\lVert x\rVert^2$, $K=3000$, $\varepsilon$ 1→0,05 trong 1500 lượt; đánh giá cuối trên `TEST_SEED` cùng quy ước Bài 06 (hai mốc trùng số, có `assert`).
- Chọn cấu hình: thử nghiệm ngoài notebook (60 cấu hình dự đoán; 18 cấu hình điều khiển × 3 hạt giống) đánh giá trên hạt giống 800000+$i$ tách khỏi `VALID_SEED`/`TEST_SEED`; bảng `TUNE_PRED`, `TUNE_CTRL`, `TUNE_WNORM` nhúng trong notebook; thiên lệch chọn cấu hình được công khai.
- Quy trình kỹ thuật: hai lần tác tử soạn đầu bị dừng do API hết thời gian chờ trước khi tạo file; công việc được chia giai đoạn (thử nghiệm → dựng phần A → dựng phần B) với giới hạn kích thước mỗi lần ghi file.
- Index: thẻ Bài 7 có link Colab và link tải `.ipynb` trong nhóm **Thực hành**.

### Tác tử

| Vai trò | Loại | Mô hình | Effort | Ghi file |
|---|---|---|---|---|
| Điều phối, chọn cấu hình từ thử nghiệm, kiểm tra cuối, index, nhật ký | phiên chính | claude-opus-5-5 | high | `index.html`, nhật ký này |
| Soạn (hai lần bị dừng do lỗi API, chưa tạo file) | fork (Agent tool) | claude-opus-5-5 (kế thừa) | high | không |
| Giai đoạn 1: thử nghiệm (dừng do lỗi API sau khi khởi chạy lưới; điều phối đọc kết quả) | fork | claude-opus-5-5 | high | tệp tạm |
| Giai đoạn 2a: dựng phần A | fork | claude-opus-5-5 | high | tệp tạm |
| Giai đoạn 2b: dựng phần B, hoàn tất, sau đó biên tập hai lượt | fork | claude-opus-5-5 | high | notebook |
| Rà soát học tăng cường và toán/thuật toán | fork | claude-opus-5-5 | high | không |
| Rà soát góc nhìn sinh viên | fork | claude-opus-5-5 | high | không |
| Rà soát sư phạm, mạch, văn phong (no-ai-slop Detect) | fork | claude-opus-5-5 | high | không |
| Rà soát lại (gộp toán và mạch/văn phong) | fork | claude-opus-5-5 | high | không |

### Phát hiện và quyết định (vòng rà soát 1)

Không có phát hiện chặn bàn giao hay nghiêm trọng.

| mức độ | vị trí | vấn đề | quyết định | trạng thái |
|---|---|---|---|---|
| trung bình | mục 8 | MC theo lô bỏ 42 lượt cắt ngắn, LSTD dùng cả → không cùng dữ liệu | Thêm LSTD trên lượt kết thúc; đọc bảng theo số cùng dữ liệu | đã sửa |
| trung bình | 12.1 | Điểm −12201 của Sarsa chưa nêu cơ chế | Số đo 94% bước vượt biên cắt $y$/$v_y$; "phù hợp với" nhập nhằng do cắt biên; nhiệm vụ nới biên | đã sửa |
| trung bình | 12.1–12.2 | Hai mốc heuristic (255,4 và 236,9) chưa giải thích | Nêu hai tập lượt khác nhau, so sánh chính thức trên `TEST_SEED` | đã sửa |
| trung bình | mục 8, ô 0, 24 | $P_\pi$, $r_\pi$, $T_\pi$, $\Pi_D$, $\overline{\mathrm{VE}}$, $\mu$ chưa định nghĩa; $D$ theo lượt | Bổ sung ký hiệu; $D$ là phân phối ghé theo lượt; chặn §9.4 ghi cho trường hợp liên tục | đã sửa |
| trung bình | mục 11 | Ví dụ tính tay đứng sau quy trình | Tính tay bằng số trước quy trình, có `assert` | đã sửa |
| trung bình | 12.3 | Câu "Sarsa nằm trong khoảng thử nghiệm" sai; số 58% không có trong output | Viết theo số; thêm cột cắt ngắn | đã sửa |
| trung bình | ô 0, 78 | TD, LSTD, LSPI, DQN chưa viết đầy đủ | Viết đầy đủ lần đầu | đã sửa |
| trung bình | nhiệm vụ 1 | Khung Double Q-learning chưa đủ để làm nhiệm vụ | `greedy_double`, ghi $\lVert w\rVert$, đánh giá định kỳ, độ lệch $\tfrac12(\hat q_1+\hat q_2)$, chi phí, bảng `TUNE_WNORM` | đã sửa |
| trung bình | ô 25 | `mean_sqnorm` tạo ma trận lớn (~1,5–2 GB) | Cộng dồn theo lượt, $\alpha$ không đổi; ghi yêu cầu bộ nhớ | đã sửa |
| nhẹ | nhiều ô | Phân rã $J$ không cần Markov; trích dẫn tr. 39/tr. 45; câu về heuristic và +100 chiết khấu; ô 31 cùng thang; ngoại suy LSTD; chú thích ô vẽ; thời gian mỗi thuật toán; `N_VALID`; trùng giá trị hạt giống | Sửa theo đề xuất | đã sửa |

### Rà soát lại

Không có phát hiện chặn, nghiêm trọng hay trung bình. Bảy mục nhẹ (chỉ ô Markdown) đã sửa: câu so sánh với heuristic; vị trí bảng `TUNE_WNORM`; số cập nhật lưu; MC theo lô hướng tới hình chiếu của $\bar g$; "có thể thấp hơn" cho Sarsa; "Double DQN (biến thể của mạng Q sâu)"; mục tiêu Q-learning không có bảo đảm điểm dừng với xấp xỉ hàm. Kiểm bằng python: chỉ 7 ô Markdown đổi, ô mã và output giữ nguyên.

### Kiểm tra

- `no-ai-slop`: tác tử soạn/biên tập dùng Edit và tự kiểm `eval.md` (đạt); hai vai rà soát dùng Detect trên toàn bộ ô Markdown, lời giải `<details>` và chú thích code.
- Chạy: nbclient chạy hết không lỗi, 440–454 giây; hai lần chạy trùng nhau (văn bản trừ số giây, HTML, PNG). Kiểm thử standalone trong venv mới chỉ có ipykernel/nbclient/nbformat: không lỗi, 482 giây kể cả cài gói; ô cài gói không đổi sau đó. Chưa chạy trên Colab.
- Trình phát canvas (Playwright Chromium): không lỗi console, không gọi mạng, 50 bước/s.
- Kiểm của điều phối: `nbformat.validate` đạt; không ô lỗi, ô chưa chạy, stderr, URL ngoài, dấu hỏi trong Markdown; công thức chỉ dùng `$...$`/`$$...$$`; đủ mục 0–16; đã xem bản đồ $\hat v$ (Fourier so với bảng), đường học, trình phát bốn ô, $\lVert w\rVert$.
- Index: Playwright Chromium 1600×900 và 390×844 trên server cổng 8766 (gốc repo): không lỗi console, không tài nguyên hỏng, không cuộn ngang; `.ipynb` trả HTTP 200.
- Kết quả chính: dự đoán $J$ trên tập kiểm tra (MC theo lô / LSTD trên lượt kết thúc): tuyến tính 2472,5 / 2569,5; Fourier bậc 3 1481,0 / 1622,2; mốc bảng 9216 ô 1626,8. Điều khiển trên `TEST_SEED`: Sarsa tuyến tính 200,9 ± 15,7; Q-learning tuyến tính 205,3 ± 8,4; heuristic 236,9; heuristic − Q-learning 31,6 ± 24,2; Sarsa − Q-learning −4,4 ± 36,1; $\max_a\hat q(S_0)-G_0$: Sarsa −7,9 ± 3,2, Q-learning +12,4 ± 2,2; $\lVert w\rVert$ không phân kỳ trong 3000 lượt. Thử nghiệm ngoài notebook: Q-learning Fourier bậc 3 có một hạt giống 25,2 (84% rơi).

### Sửa lỗi `AssertionError` ở mục 12.2 (2026-10-04)

- Phát hiện (người dùng báo): ô mã đánh giá cuối ở mục 12.2 dừng với `AssertionError` khi chạy ngoài môi trường soạn.
- Nguyên nhân: ô mã dùng `assert` so tổng thưởng của hai mốc trên `TEST_SEED` với số in ở notebook Bài 06 (−194,8; 236,9) với dung sai 0,06. Hai số chỉ tái lập với đúng phiên bản gymnasium 1.3.0, Box2D 2.3.10, numpy 2.5.3; phiên bản khác (vd trên Colab) làm mô phỏng lệch nhẹ.
- Quyết định: thay `assert` bằng phép so sánh có thông báo; khi trùng in đúng dòng cũ, khi khác in hai bộ số và ghi số Bài 06 chỉ để tham khảo. Ô Markdown 59 nêu điều kiện cùng phiên bản gói. Rà toàn bộ `assert` của bốn notebook thực hành: các `assert` còn lại kiểm tính nhất quán nội bộ hoặc dùng quan sát tự đặt; `assert` điểm cắt nằm giữa phân vị 5%–95% ở Bài 05 có biên độ khoảng 0,1 nên giữ.
- Kiểm tra: thử hai nhánh bằng dữ liệu giả; chạy lại toàn notebook bằng nbclient không lỗi, output mọi ô trùng bản trước trừ số giây; notebook trong repo chỉ đổi nguồn ô 59, 60, output giữ nguyên; `nbformat.validate` đạt.

## Bài thực hành thứ hai: điều khiển tuyến tính trên Flappy Bird (2026-10-04)

### Phạm vi và quyết định

- Yêu cầu của người dùng: "thêm 1 bài thực hành cho Bài 7, với Flappy Bird"; "chỉ cần phần điều khiển (tất nhiên vẫn có đánh giá và trực quan hoá sau khi huấn luyện)"; "thử một số họ đặc trưng để so sánh"; "có thể phối hợp các họ đặc trưng"; cùng các yêu cầu chung của bài thực hành (standalone, ô Markdown giải thích bằng công thức, chú thích code, trực quan hóa chính sách kể cả baseline, gợi mở, cột Thực hành).
- Sản phẩm: `2627-1/materials/lec-07/thuc-hanh-flappybird-dieu-khien-tuyen-tinh.ipynb` (54 ô, 1,14 MB, lưu kèm output; ô code đầu `%pip install -q "flappy-bird-gymnasium>=0.4" numpy matplotlib`; chạy khoảng 4 phút).
- Môi trường: `flappy-bird-gymnasium` 0.4.0, `FlappyBird-v0` với `use_lidar=False` (12 biến chuẩn hóa), thưởng +0,1 / +1 khi qua ống / −0,5 khi vượt mép trên (thay cho phần thưởng của bước) / −1 khi va chạm; không có giới hạn bước nên dùng `score_limit=50` làm cắt ngắn (bootstrap). Đã kiểm `reset(seed)` tái lập. Bài giảng gốc không có ví dụ Flappy Bird; môi trường là lựa chọn của người dùng.
- Thiết kế: chỉ phần điều khiển. Hai mốc: ngẫu nhiên $p=0{,}08$ và luật tay "vỗ khi $\Delta y>0{,}02$ và $v_y>0$" (đã thử 4 ngưỡng, công khai). Đặc trưng không rời rạc hóa: đại lượng dẫn xuất $\psi(s)$ (khoảng cách ngang tới ống, độ lệch dọc so với tâm khe, $v_y$, độ lệch với ống sau) từ quan sát hiện tại; bốn họ trong notebook: thô (13), dẫn xuất (5), Fourier bậc 3 trên dẫn xuất (256), họ ghép thô + Fourier (268); các họ khác (đa thức, Fourier bậc 4/5 trên 3 biến, các họ ghép khác) trong bảng thử nghiệm nhúng. $x(s,a)$ bốn khối, $d=3p+3$; $\alpha=\kappa/\mathbb E\lVert x\rVert^2$, $\kappa=0{,}5$; $K=4000$; $\varepsilon$ 1→0,01 trong 1200 lượt. So sánh họ bằng Q-learning trên `VALID_SEED`, chọn họ theo quy tắc đặt trước (chọn `four3`), huấn luyện thêm Sarsa, đánh giá cuối trên `TEST_SEED`.
- Chọn cấu hình: khoảng 210 lần chạy ngoài notebook (tổ hợp từ $\kappa\in\{0{,}05;0{,}2;0{,}5;1\}$, $K\in\{2000;3000;4000;8000\}$, nhiều họ, 3 hạt giống) đánh giá trên hạt giống 800000+$i$; bảng `TUNE` và `TUNE_OTHER` nhúng; thiên lệch chọn cấu hình (họ, $\kappa$, $K$, ngưỡng luật tay) được công khai.
- Index: thẻ Bài 7, nhóm **Thực hành** có hai nút "Lunar Lander" và "Flappy Bird" (mở Colab, có `title` và `aria-label`) cùng hai link tải `.ipynb`.

### Tác tử

| Vai trò | Loại | Mô hình | Effort | Ghi file |
|---|---|---|---|---|
| Điều phối, kiểm tra cuối, index, nhật ký | phiên chính | claude-opus-5-5 | high | `index.html`, nhật ký này |
| Giai đoạn 1: thử nghiệm | fork (Agent tool) | claude-opus-5-5 (kế thừa) | high | tệp tạm |
| Giai đoạn 2: dựng notebook, sau đó biên tập hai lượt | fork | claude-opus-5-5 | high | notebook |
| Rà soát học tăng cường và toán/thuật toán | fork | claude-opus-5-5 | high | không |
| Rà soát gộp góc nhìn sinh viên và sư phạm/văn phong (no-ai-slop Detect) | fork | claude-opus-5-5 | high | không |
| Rà soát lại (gộp toán và mạch/văn phong) | fork | claude-opus-5-5 | high | không |

### Phát hiện và quyết định

| mức độ | vị trí | vấn đề | quyết định | trạng thái |
|---|---|---|---|---|
| nghiêm trọng | Câu hỏi mục 6 | Lời giải nói lớp siêu phẳng của họ dẫn xuất không biểu diễn được luật tốt; sai — lớp này chứa luật tốt | Lời giải: Q-learning khớp $q$ (phi tuyến theo $z$), không tối ưu chính sách; thêm ô mã đánh giá hai luật afin trên `VALID_SEED` (35,20 và 32,65 ống so với 0,00) | đã sửa |
| trung bình | ô 0 | Công thức $d$ sai | $d=3p+3$ | đã sửa |
| trung bình | toàn bài | $c$, $d$, $u$ nhiều nghĩa | $\kappa$ cho bước học, $\psi(s)$ cho đại lượng dẫn xuất, $\Delta g_i$ cho hiệu ghép cặp; $c$, $c_a$, $u_a$ theo ghi chú | đã sửa |
| trung bình | mục 6, 10 | So $\lVert w\rVert$ giữa các họ khác thang | In $\max\lvert\hat q\rvert$; chỉ so trong cùng họ giữa Q-learning và Sarsa, viết "có thể" | đã sửa |
| trung bình | 9.3 | "vùng hiếm được ghé" chưa đo; mô tả hình chưa khớp | Đo tỉ lệ bước tâm chim cao hơn đỉnh khe (1,6% và 1,0%); mô tả theo hình | đã sửa |
| trung bình | bảng thử nghiệm | Chưa công khai lưới $\kappa$, $K$ | Bảng `TUNE_OTHER`, dẫn số nhạy với $\kappa$ | đã sửa |
| trung bình | họ ghép | Thiếu bước kiểm tra | Câu hỏi về họ ghép | đã sửa |
| nhẹ | nhiều ô | Chú giải đường nét đứt; cùng bước va chạm; ví dụ tính tay tách (a)/(b); tái lập LO/HI (không assert); suy ra 18 bước từ hằng số mã nguồn; TD, lidar viết đầy đủ; `key="score"`; −0,5 thay phần thưởng; "Bài học:"; câu nhân quả chưa đo; thời gian chạy; in $\lVert w\rVert$ cuối; kiểu nét | Sửa theo đề xuất | đã sửa |

### Kiểm tra

- `no-ai-slop`: tác tử soạn/biên tập dùng Edit và tự kiểm `eval.md` (đạt); hai vai rà soát dùng Detect.
- Chạy: nbclient chạy hết không lỗi, khoảng 241–249 giây; hai lần chạy trùng nhau trừ số giây. Kiểm thử standalone trong venv mới chỉ có ipykernel/nbclient/nbformat ở bản nháp: không lỗi, 259 giây kể cả cài gói; ô cài gói không đổi sau đó. Chưa chạy trên Colab.
- Trình phát canvas viết mới cho Flappy Bird (Playwright Chromium): không lỗi console, không gọi mạng, khoảng 31–32 bước/s.
- Kiểm của điều phối: `nbformat.validate` đạt; không ô lỗi, ô chưa chạy, stderr, URL ngoài, dấu hỏi trong Markdown; mọi `assert` chỉ kiểm nhất quán nội bộ hoặc với số tự đặt (không phụ thuộc phiên bản gói); đã xem trình phát bốn ô, đường học và $\lVert w\rVert$ của bốn họ, lát cắt chính sách.
- Index: Playwright Chromium 1600×900 và 390×844: không lỗi console, không tài nguyên hỏng, không cuộn ngang; hai `.ipynb` trả HTTP 200.
- Kết quả chính (gymnasium 1.3.0, flappy-bird-gymnasium 0.4.0): so sánh họ trên `VALID_SEED` (Q-learning, số ống): thô 0,40; dẫn xuất 0,00; Fourier bậc 3 34,70; ghép thô + Fourier 25,05. Đánh giá cuối 100 lượt `TEST_SEED`: ngẫu nhiên 0,03; luật tay 34,30; Sarsa tuyến tính 38,04; Q-learning tuyến tính 28,86; Sarsa − luật tay 3,74 ± 2,90; Q-learning − Sarsa −9,18 ± 4,50.

### Bổ sung mục 13: Double Q-learning tuyến tính trong notebook Flappy Bird (2026-10-04)

- Yêu cầu của người dùng: "thêm sau phần 12 của bài thực hành Flappy Bird sử dụng Double Q Learning (huấn luyện, đánh giá, trực quan hoá) dùng bộ đặc trưng tốt nhất từ các phần trước"; "làm xong commit và push".
- Thực hiện (tác tử biên tập Flappy Bird, fork, claude-opus-5-5, high): mục 13 sau phần 12, giữ nguyên mục 0–12 (output ô mã trùng commit `83110b2`, trừ ô khung Double Q ở phần 12 bỏ dòng in tổng thời gian). Nội dung: vấn đề dẫn từ số đo của notebook, trực giác $\mathbb E[\max]\ge\max\mathbb E$, quy tắc cập nhật theo Sutton–Barto §6.7 và van Hasselt (2010), tính tay có `assert`, `train_double` trên họ đặc trưng được chọn ở mục 7 (`four3`) với cùng $\kappa$, $K=4000$, lịch $\varepsilon$, $\gamma$, hạt giống; đánh giá cuối 100 lượt `TEST_SEED`, ba hiệu ghép cặp, độ lệch $\max_a\bar q(S_0)-G_0$; trình phát bốn ô, $\max_a\bar q$ so với $G_t$, lát cắt chính sách; đối chiếu lý thuyết và Câu hỏi; bảng `DOUBLE_TUNE` (12 lần chạy ngoài notebook, hạt giống 10⁶·s, đánh giá trên 800000+$i$). Tổng kết và nhiệm vụ 1 ở phần 12 trỏ tới mục 13.
- Kết quả (lần chạy này): Double Q-learning 0,06 ± 0,02 ống trên `TEST_SEED` (Q-learning 28,86; Sarsa 38,04; luật tay 34,30); Double Q − Q-learning −28,80 ± 3,89; ‖w⁽¹⁾‖, ‖w⁽²⁾‖ ≈ 2 so với 6,9. Thử nghiệm ngoài notebook: cùng $\alpha$, $K=4000$ chỉ 1/3 hạt giống đạt 20 ống; $K=8000$ hai hạt giống đạt 27 và 18; nhân đôi $\alpha$ cả sáu lần về 0. Notebook báo trung thực, kết luận trong phạm vi cấu hình được chọn theo Q-learning; giả thuyết "mỗi vector nhận khoảng một nửa số cập nhật" ghi là chưa đo.
- Rà soát lại (fork, claude-opus-5-5, high, chỉ đọc, gộp toán và văn phong): không có phát hiện chặn hay nghiêm trọng. Đã sửa: (trung bình) thêm ô Markdown quy trình trước ô `train_double`; (nhẹ) thời gian chạy 4–5 phút; dẫn nhập nêu hai độ lệch đo trên hai chính sách khác nhau; mô tả đường học "dưới 1 ống, tăng chậm từ khoảng lượt 2200"; mô tả lát cắt đầy đủ, "phù hợp với" thay cho câu nguyên nhân; chú thích code ô vẽ hình. Các sửa chỉ đổi Markdown và dòng chú thích; notebook được chạy lại để xác nhận.

### Huấn luyện Double Q-learning 8000 lượt (2026-10-04)

- Yêu cầu của người dùng: "hãy huấn luyện Double Q-learning 8000 lượt rồi commit và push".
- Thực hiện (tác tử biên tập Flappy Bird, fork, claude-opus-5-5, high): thêm `K_DOUBLE = 8000` cho `train_double`, giữ họ `four3`, $\alpha$ mỗi vector, `eps_fn` của mục 7 (chọn trước khi chạy để chỉ đổi số lượt), hạt giống không đổi; in số cập nhật thực tế của mỗi vector (552 057 và 551 143) cạnh Q-learning 4000 lượt (718 864); đường học trục tới 8000 có vạch lượt 4000; cập nhật mọi số liệu và lời đọc của mục 13, Tổng kết, nhiệm vụ 1 (đề xuất huấn luyện Q-learning 8000 lượt để tách hai yếu tố), thời gian chạy (khoảng 6–7 phút, 374–377 giây). Output ô 0–53 trùng commit `6ab245f`.
- Kết quả (lần chạy này): Double Q-learning 38,24 ± 1,79 ống trên `TEST_SEED` (56% đạt 50 ống); Double Q − Q-learning 9,38 ± 4,75; − Sarsa 0,20 ± 4,25; − luật tay 3,94 ± 4,06; $\max_a\bar q(S_0)-G_0=-1{,}15\pm0{,}27$. Notebook nêu Double Q dùng gấp đôi số lượt nên chênh lệch với Q-learning trộn bộ ước lượng kép và lượng dữ liệu; các lần thử khi soạn với $K=8000$ cho 26,9 / 17,8 / 0 ống, nên không kết luận chung.
- Rà soát lại nhanh (fork, claude-opus-5-5, high, chỉ đọc): không có phát hiện chặn, nghiêm trọng hay trung bình; bốn mục nhẹ (chỉ Markdown) điều phối đã sửa: bỏ câu "Theo yêu cầu của người dùng" khỏi văn bản cho sinh viên và viết "số cập nhật cùng cỡ" thay cho "xấp xỉ"; ghi "theo hình" cho các số đọc từ hình; ghi rõ số 0,06 thuộc phiên bản trước của notebook. `nbformat.validate` đạt; nbclient chạy hai lần không lỗi, tất định; trình phát không lỗi console, không gọi mạng.

## Đợt sửa 2026-10-12 — Giai đoạn I: ghi chú bài giảng

### Tác tử và phạm vi

| vai | loại | mô hình | mức | ghi tệp |
|---|---|---|---|---|
| Soạn ghi chú bài giảng Bài 07 (viết lại toàn bộ) | `general-purpose` (theo brief; bằng chứng lời gọi công cụ do điều phối viên ghi) | claude-opus-5-5 | high | `materials/lec-07/lecture-note.md`; hai SVG mới; mục này của review-log |

- Tệp đã đọc: `quyet-dinh-chuan-2026-10-12.md`, `revision-plan-2026-10-12.md` (mục A–D), các mục được giao của `AGENTS.md`, mẫu `materials/_templates/lecture-note.md`, mẫu math-4-AI Bài 07, ghi chú cũ (1 097 dòng), deck hiện tại, `note-for-author.md`, ô Markdown và output của hai notebook, Bài tập tuần 7 (2025–2026). Không có tệp đề bài tập tuần 8 trong `RL-hk2-2025-2026/resources/`.
- Tệp ghi: `2627-1/materials/lec-07/lecture-note.md` (viết lại); `2627-1/img/lec-07/chapter-map.svg` (cấu trúc chương, Mục 1) và `2627-1/img/lec-07/two-state-features.svg` (Ví dụ 07.11 và 07.15), cả hai có `<title>`, `<desc>`, nhãn chữ, nét liền/nét đứt kèm nhãn nên màu không là tín hiệu duy nhất. Không sửa SVG cũ, deck, outline, storyboard, index, CSS, viewer, notebook. Không commit.
- Độ dài: 19 878 từ (`wc -w`, kể cả ký hiệu công thức), dưới trần 20 000; bản cũ 15 777 từ.

### Cấu trúc và ánh xạ mạch

Sáu mục nội dung ứng với mạch 2–7 của deck bảy mạch (quyết định chung, mục 8); mạch 1 (mở đầu) ứng với Mục tiêu học tập, Kiến thức tiên quyết, Bảng ký hiệu và đoạn mở của Mục 1. Mục 1: hàm tuyến tính theo đặc trưng (mạch 2). Mục 2: Monte Carlo gradient (mạch 3). Mục 3: TD(0) bán gradient và điểm cố định Bellman chiếu (mạch 4). Mục 4: Sarsa bán gradient (mạch 5). Mục 5: Q-learning bán gradient và bộ ba bất ổn (mạch 6). Mục 6: phạm vi bảo đảm và năm bước phân tích (mạch 7, không đưa khái niệm mới). Có đủ 11 thành phần của chương.

`note-topic-id` (mỗi mã đúng một lần, viewer kiểm): 01 (1.1), 02 (1.2), 03 (1.3), 04 (1.4), 05 (2.1), 06 (2.2), 15 (2.3), 07 (3.1), 08 (3.2), 09 (3.3), 10 (4.1–4.2), 16 (4.3), 11 (5.1), 17 (5.2, mới), 14 (6.1), 12 (6.2), 18 (6.3, mới), 13 (Kiến thức tiên quyết). Đổi nhóm: `topic-15` từ bổ sung sang cốt lõi (trang 34 của nguồn phát biểu kết quả, mục tiêu học tập 3–4 cần nó); `topic-16` từ nhóm ngoài chuẩn "đọc thêm/thực hành" sang bổ sung (khoảng trống: tính tay trọn một lượt; nguồn: Bài tập tuần 7, bài 7–8); `topic-17` tách từ `topic-11`; `topic-18` (MDP tuyến tính, đọc thêm) tách từ `topic-14`. Deck giai đoạn II cần ánh xạ lại `data-note-topic-id` theo danh sách này.

### Giáo trình đã tham khảo theo mục (đối chiếu cách dẫn dắt, không dịch, không chép)

| Mục | Giáo trình và mục |
|---|---|
| Kiến thức tiên quyết, giọng kể | Giáo trình *Học máy thống kê*, chương 6 (giọng "chúng ta/ta", tương ứng ký hiệu $Q_w$, $\phi(s,a)$); ghi chú Bài 03–06 đang viết song song (đối chiếu số mục `##` qua bản đồ chủ đề của từng ghi chú tại thời điểm soạn) |
| 1.1–1.2 | Sutton và Barto (2018) §9.1 (tr. 198), §9.5 (Fourier, mã hóa lưới ô), §9.7 (mạng nơ-ron) |
| 1.3 | Sutton và Barto (2018) §9.2 (tr. 199): $\overline{\mathrm{VE}}$, phân phối theo chính sách, trường hợp theo lượt (9.2)–(9.3) |
| 1.4 | Bài giảng gốc trang 28–31; Sutton và Barto (2018) §9.5 |
| 2.1–2.3 | Sutton và Barto (2018) §9.3 (tr. 200–203): (9.7), hộp Gradient Monte Carlo tr. 202, điều kiện giảm bước; §9.6 cho bước học chuẩn hóa; Bertsekas và Tsitsiklis (1996) chương 4 (dẫn chương cho Bước 3 của chứng minh Định lý 07.17) |
| 3.1 | Sutton và Barto (2018) §9.3 (tr. 202–203): khái niệm bán gradient, hộp TD(0) bán gradient |
| 3.2–3.3 | Sutton và Barto (2018) §9.4 (tr. 204–209): (9.11)–(9.12), hộp chứng minh tr. 206–207 (cách lập luận cột tổng; ghi chú dùng lập luận Jensen–Cauchy–Schwarz khác), chặn (9.14) tr. 207, ghi chú về trường hợp theo lượt và điều kiện kỹ thuật tr. 208; §9.8 (LSTD) cho đoạn Trong thực hành; Tsitsiklis và Van Roy (1997); Bertsekas và Tsitsiklis (1996) chương 6 |
| 4 | Sutton và Barto (2018) §10.1 (tr. 243–244): (10.1)–(10.2), câu "với chính sách cố định hội tụ như TD(0)", hộp Sarsa bán gradient theo lượt |
| 5 | Sutton và Barto (2018) §11.2 (tr. 260): ví dụ $w\to2w$; §11.3 (tr. 264–265): định nghĩa bộ ba bất ổn, "hai trong ba thì tránh được", nguy cơ có ngay trong dự đoán; §6.7 cho Double Q-learning |
| 6 | Bài giảng gốc trang 41–45; Jin và cộng sự (2020) chỉ qua trang 42 của nguồn |

Số mục và chương của Bertsekas và Tsitsiklis (1996) ghi theo trí nhớ (chương 4: thuật toán lặp ngẫu nhiên; chương 6: quy hoạch động xấp xỉ, TD với xấp xỉ tuyến tính); kho không có bản sách để xác minh, nên chỉ dẫn chương, không dẫn trang.

### Số hiệu cuối cùng

- Bộ đếm chung (42): 07.1 Định nghĩa (hàm có tham số, xấp xỉ tuyến tính); 07.2 Mệnh đề (mức lan); 07.3 Hệ quả (đặc trưng chỉ thị); 07.4 Nhận xét (lớp hàm khác); 07.5 Định nghĩa (bài toán dự đoán, $J_\mu$); 07.6 Định nghĩa (ma trận đặc trưng, lớp biểu diễn); 07.7 Định nghĩa (bốn khối); 07.8 Mệnh đề (khối Kronecker); 07.9 Nhận xét (không đủ hạng cột); 07.10 Mệnh đề (nhập nhằng, cận (1.5)); 07.11 Định nghĩa (sai số xấp xỉ, ước lượng); 07.12 Định nghĩa (mục tiêu, mất mát mẫu, gradient đầy đủ); 07.13 Mệnh đề (lợi tức không chệch); 07.14 Mệnh đề (SGD trên $J_\mu$); 07.15 Thuật toán (Monte Carlo gradient); 07.16 Bổ đề (phương sai–độ lệch); 07.17 Định lý (hội tụ Monte Carlo tuyến tính); 07.18 Nhận xét (Robbins–Monro); 07.19 Định nghĩa (mục tiêu TD, sai số TD); 07.20 Mệnh đề (độ chệch mục tiêu TD); 07.21 Định nghĩa (bán gradient); 07.22 Thuật toán (TD(0) bán gradient); 07.23 Nhận xét (kết thúc, cắt ngắn, dừng); 07.24 Định nghĩa ($\Pi_D$, Bellman chiếu); 07.25 Mệnh đề ($b-Aw$); 07.26 Mệnh đề (điểm dừng là điểm cố định); 07.27 Bổ đề ($P_\pi$ không giãn); 07.28 Mệnh đề ($A$ xác định dương, $w_{\mathrm{TD}}$ duy nhất); 07.29 Định lý (Tsitsiklis–Van Roy); 07.30 Nhận xét (so sánh, chặn (9.14)); 07.31 Định nghĩa ($\pi_w$); 07.32 Mệnh đề ($-2[w]_2$); 07.33 Thuật toán (Sarsa); 07.34 Nhận xét (phạm vi Sarsa); 07.35 Định nghĩa (mục tiêu Q-learning); 07.36 Thuật toán (Q-learning, bổ sung); 07.37 Mệnh đề (phân kỳ hai trạng thái); 07.38 Định nghĩa (bộ ba bất ổn); 07.39 Nhận xét (đọc đúng khẳng định); 07.40 Nhận xét (bảng phạm vi); 07.41 Nhận xét (năm bước); 07.42 Nhận xét (MDP tuyến tính).
- Ví dụ (16): 07.1 Lunar Lander rời rạc hóa; 07.2 cập nhật lan; 07.3 hai trạng thái đổi trọng số; 07.4 đặc trưng Lunar Lander; 07.5 tích Kronecker; 07.6 hai quan sát cùng đặc trưng; 07.7 hai mục tiêu cho một mẫu; 07.8 một cập nhật Monte Carlo; 07.9 một cập nhật TD(0); 07.10 hình chiếu lên đường thẳng; 07.11 hai trạng thái đặc trưng 1 và 2; 07.12 chuỗi năm trạng thái; 07.13 một cập nhật Sarsa; 07.14 hai mục tiêu trên mẫu thứ hai; 07.15 phân kỳ $w\to2w$; 07.16 năm bước cho TD(0).
- Bài tập (19): 07.1–07.3 (Mục 1), 07.4–07.6 (Mục 2), 07.7–07.9 (Mục 3), 07.10–07.12 (Mục 4), 07.13 (Mục 5), 07.14–07.19 (Bài tập củng cố, hai bài mỗi mức). Tình huống 07.1, 07.2. Phương trình đánh số: (1.1)–(1.5), (2.1), (3.1)–(3.3), (5.1).
- Ánh xạ bài tập cũ: Bài tập 4 → 07.5; Bài tập 6 → 07.6; Bài tập 5 → Mệnh đề 07.26 và 07.8; bài 2 → 07.9; Bài tập 7 → 07.10; Bài tập 8 → 07.11; bài 3 → 07.13. Câu hỏi GLIE (dòng 167 cũ) và câu hỏi LSVI (dòng 895 cũ) bỏ, theo kế hoạch B2. Câu hỏi năm bước cho TD(0) (dòng 922 cũ) thành Ví dụ 07.16; câu hỏi xếp bốn phương pháp (dòng 955 cũ) thay bằng bảng Nhận xét 07.40 và Bài tập 07.18; câu hỏi "khi nào hai mục tiêu bằng nhau" (dòng 1075 cũ) gộp vào Ví dụ 07.14 và đoạn sau Định nghĩa 07.35.

### Sai khác so với kế hoạch B và lý do

1. Sáu mục thay năm (quyết định chung mục 8, brief); Mục 6 nhận Nhận xét 07.40–07.42 và Ví dụ 07.16.
2. Số hiệu lệch kế hoạch B2: gộp "hàm có tham số" và "xấp xỉ tuyến tính" thành Định nghĩa 07.1 vì Mệnh đề 07.2 cần dạng tuyến tính; hệ quả "$w_{\mathrm{TD}}$ duy nhất" gộp vào Mệnh đề 07.28; định lý TD thành 07.29; bộ ba bất ổn là Định nghĩa 07.38 (kế hoạch: nhận xét) vì là khái niệm trọng tâm cần định nghĩa có ba yếu tố; thêm Nhận xét 07.41 (năm bước, từ mục 15.1 cũ). Ví dụ có 16 thay 14: thêm 07.7 (bước ví dụ của chủ đề "mục tiêu cập nhật") và 07.16; Ví dụ 07.6 dùng nhập nhằng do cắt biên của notebook Lunar Lander vì số liệu hai trạng thái cùng đặc trưng đã ở Ví dụ 07.3.
3. Ký hiệu, để mỗi chữ một nghĩa: số chiều của $\phi(s)$ là $k$ (không dùng $p$, trùng $p(s',r\mid s,a)$); vector chỉ thị $\mathbf 1_a$ (không dùng $e_a$, trùng $e_t$); bốn khối tham số $w^{(1)},\dots,w^{(4)}$ với $w^{(3)}_a$ (không dùng $c_a$, $u_a$, $b$, trùng $u(a)$, $b$ của $Aw=b$); giữ $u(a)$ theo quyết định chung; $J_{\mathrm{kt}}$ cho thước đo của notebook; $\kappa$ cho hằng bước học; tên trạng thái chuỗi chữ đứng; `^\top` thống nhất. Giai đoạn II (deck: L07-10 viết $e_a$, $c_a$, $u_a$, $b$, $p$) và giai đoạn III (Markdown notebook: $p$, $c$, mục cũ) cần đồng bộ.
4. Định lý 07.17 thêm giả thiết $\Sigma_\mu$ xác định dương để kết luận "hội tụ tới điểm cực tiểu duy nhất"; nguồn trang 34 chỉ nêu iid, đặc trưng bị chặn, Robbins–Monro. Định lý 07.29 phát biểu cho bài toán không kết thúc; trường hợp theo lượt chỉ dẫn Sutton và Barto (2018, tr. 208).
5. Phần bổ sung đã được duyệt (quyết định chung mục 8): Thuật toán 07.36 (theo quy trình hai notebook, chọn hành động mới bằng $w$ đã cập nhật); Ví dụ 07.11 (Bellman chiếu hai trạng thái); Ví dụ 07.15 và Mệnh đề 07.37 ($w\to2w$, Sutton và Barto §11.2); Ví dụ 07.14 (hai mục tiêu trên mẫu thứ hai); số liệu notebook ở Ví dụ 07.1. Bổ sung thêm chưa có trong danh sách duyệt, cần điều phối viên xác nhận: Ví dụ 07.7 (số liệu sư phạm, dùng lại số của Ví dụ 07.8); Bài tập 07.8(b) (biến thể $r_\pi=(0;1)$ của Ví dụ 07.11); Bài tập 07.12, 07.15, 07.16, 07.17 (bài củng cố mới, tính trên dữ kiện đã có).
6. Ví dụ dự đoán giữ số cũ, chỉ gọi tên "trạng thái hai đặc trưng" (L07-06 → Ví dụ 07.2; L07-14 → 07.8; L07-19 → 07.9).
7. Độ dài 19 878 từ, cao hơn đích 18 000–19 500 của kế hoạch B1 nhưng dưới trần; để giữ trần, các đoạn diễn giải được viết gọn hơn dự tính.

### Số liệu đã tính lại (bằng tay và bằng phân số chính xác trong Python)

- Ví dụ 07.1: $1\,896/9\,216\approx0{,}206$; $9\,216-1\,896=7\,320$.
- Ví dụ 07.2: $\Delta w=(0{,}2;0{,}2)$; $+0{,}4$, $+0{,}3$. Bài tập 07.1: $0{,}2$; $0$; $-0{,}2$.
- Ví dụ 07.3, Bài tập 07.3, Mệnh đề 07.10: $c^*=2\mu_2$; $\tfrac12$ và $\tfrac38$; cận $\tfrac12\mu_1\mu_2(v_1-v_2)^2/(\mu_1+\mu_2)$; $2p(1-p)$.
- Ví dụ 07.4: $9$; $1+18+135+2=156$; $(1{,}403+0{,}25)/1{,}85\approx0{,}8935$, $2z-1\approx0{,}787$. Ví dụ 07.6: $1{,}054$, $1{,}108$.
- Ví dụ 07.7: $1{,}9$ và $2{,}62$. Ví dụ 07.8: $(1{,}8;-0{,}6)$, dự đoán $3$, mức tăng $2$.
- Ví dụ 07.9, Bài tập 07.7: $y=1{,}9$, $\delta=-0{,}6$, $(0{,}44;0{,}88)$, $2{,}2$, $1{,}792$; giữ lại $(-0{,}6;-1{,}2)$, bỏ $(-1{,}08;0)$, hướng đầy đủ $(0{,}48;-1{,}2)$.
- Ví dụ 07.11: $v_\pi=(5{,}5;4{,}5)$; $w_{\mathrm{MC}}=2{,}9$; $A=19/40=0{,}475$, $b=\tfrac12$, $w_{\mathrm{TD}}=20/19$; $2J_\mu$: $4{,}225$ và $18421/1444\approx12{,}757$, tỉ số $\approx3{,}02$; $T_\pi(\Phi w_{\mathrm{TD}})=(46/19;27/19)$, hệ số hình chiếu $20/19$; $A\ge0{,}25$. Bài tập 07.8: $v_\pi=(4{,}5;5{,}5)$, $w_{\mathrm{MC}}=3{,}1$, $w_{\mathrm{TD}}=40/19$, $T_\pi(\Phi w)=(54/19;73/19)$.
- Ví dụ 07.12–07.14, Bài tập 07.10, 07.11, 07.16: $\hat q(\cdot,\cdot,w_0)$; $w_1=(-0{,}2;0{,}6;-1{,}4)$; Monte Carlo $w_3=(381{,}81;162{,}71;160{,}71)$, giá trị $1\,468{,}85$, $1\,087{,}04$, $705{,}23$ (trùng `note-for-author.md`); Sarsa $w_2=(-0{,}68;0{,}84;-1{,}64)$, $w_3=(8{,}032;-2{,}064;1{,}264)$, giá trị $23{,}296$, $19{,}392$, $27{,}424$ (trùng); mẫu 2: Sarsa $-3{,}6$, $\delta=-1{,}2$; Q-learning $-2{,}4$, $\delta=0$; Q-learning $w_3=(7{,}36;-1{,}92;1{,}12)$, $21{,}28$, $25{,}12$.
- Ví dụ 07.15, Mệnh đề 07.37: $\delta=0{,}8w$, $w_t=1{,}08^t$, $w_2=1{,}1664$, $w_{30}\approx10{,}06$; $A_{\text{khác}}=1-2\gamma=-0{,}8$.
- Bài tập 07.14, 07.18: $8\,748$; $d=785$; $d=771=3k+3$. Bài tập 07.15: $(1\,000;999;998)$, $(8;9;10)$, $w=(-1;1\,001)$, $(1;7)$; $\gamma=0{,}5$: $(1\,000;499;248{,}5)$.
- Số liệu notebook (một lần chạy đã nhúng, đối chiếu output): Lunar Lander mục 5–8 ($J$: 5 797,1; 3 021,2; 1 626,8; 2 190,1; 1 855,2; 1 481,0; 1 622,2; hạng 156/156; 42 lượt cắt ngắn, 7,7%; $x(S_1)^\top w_1=0{,}5832$), mục 12.2 (200,9 ± 15,7; 205,3 ± 8,4; 236,9; Bài 06 gốc 26,2), mục 13.2 (−7,9 ± 3,2; +12,4 ± 2,2), mục 13.3 (42,3 → 52,2); Flappy Bird mục 6 (0,00; 0,40; 34,70; bảng thử nghiệm `poly2` 1 895,1 và 15,1; `four3` $K=4000$: 36,3 ± 1,4 và 35,0 ± 3,6), mục 7 (‖w‖ cuối 5,08 và 6,86), mục 8 (38,04 ± 1,61; 28,86 ± 1,98; 34,30 ± 1,30; −9,18 ± 4,50), mục 13 (38,24 ± 1,79).

### Chỗ cần tác tử rà toán soi

- Bước 3 của chứng minh Định lý 07.17: điều kiện "phương sai nhiễu bị chặn bởi hằng số nhân $1+\lVert w_n\rVert^2$" và việc dẫn chương 4 của Bertsekas và Tsitsiklis (1996) đủ cho kết luận hội tụ với xác suất 1.
- Bổ đề 07.27 và Mệnh đề 07.28 chỉ chứng minh cho bài toán không kết thúc; câu về bài toán theo lượt chỉ dẫn nguồn.
- Ví dụ 07.15: diễn đạt "chỉ chuyển $s_1\to s_2$ được cập nhật" như một phân phối cập nhật khác chính sách (theo Sutton và Barto §11.2, $\rho_t=1$ trên chuyển này).
- Bài tập 07.13(d) và Bài tập 07.19(b): phát biểu về Monte Carlo khác chính sách và về đích "hình chiếu của $\bar g$" khi quan sát không Markov.
- Nhận xét 07.34: câu "với chính sách cố định, Sarsa hội tụ như TD(0)" dựa trên Sutton và Barto (2018, §10.1, tr. 244).

### Tham chiếu chéo và giới hạn còn lại

- Kết quả của Bài 03–06 được dẫn theo "ghi chú Bài 0N, Mục k" kèm phát biểu lại (quyết định chung mục 4), chưa có số hiệu `0N.k`. Số mục dùng theo bản đồ chủ đề của các ghi chú đang viết song song lúc soạn: Bài 03 Mục 2 (lợi tức), Mục 3 (hàm giá trị), Mục 4–5 (Bellman, dạng ma trận); Bài 04 Mục 1 (đánh giá chính sách, $T_\pi$); Bài 05 Mục 2 (Monte Carlo), Mục 3 (TD(0)), Mục 4 (điều kiện hội tụ); Bài 06 Mục 1 (giá trị hành động, ε-tham lam), Mục 3 (Sarsa), Mục 4 (Q-learning), Mục 5 (điều kiện hội tụ). Đợt đồng bộ sau cần kiểm lại số mục và thay bằng số hiệu.
- Hai notebook còn dẫn số mục của ghi chú cũ (3.2, 10.4, 12.5, 13.1, 14, ...) và dùng $p$, $c$, $u_a$; cần sửa ở giai đoạn III.
- Thuật toán 07.36 là bổ sung ngoài bài giảng gốc; deck cần ghi sai khác khi đưa lên trang.

### Tự kiểm `no-ai-slop` (chế độ Edit) theo `eval.md`

Phạm vi: toàn bộ văn bản của ghi chú. Kết quả: các mục "Editing principles" 1–11 đạt (không thêm nhận định không nguồn; số liệu thực hành đều kèm "một lần chạy đã nhúng trong notebook" hoặc "bảng thử nghiệm khi soạn"; câu chủ động, chủ ngữ "chúng ta/ta" hoặc đối tượng toán học). "Words to cut" đạt (không có từ cấm; không "rất", "thực sự" dùng làm nhấn mạnh). "Patterns to cut": đã sửa 14 câu lấy tài liệu làm chủ ngữ ("Chương này…", "Mục này…") thành "chúng ta"; không câu hỏi tu từ, không dấu chấm than, không kết kịch tính; tương phản "có thể phân kỳ, không phải luôn phân kỳ" giữ vì là phân biệt toán học; gạch ngang dài chỉ ở tiêu đề chương và tên tài liệu nguồn. "Final read": đoạn kết mục cùng khuôn "Như vậy… Tuy nhiên… Trong Mục N+1…" theo yêu cầu của `AGENTS.md`. Không dùng điểm của bộ phát hiện AI.

Rà dàn ý theo `quill` (Outline, Threads, Concept; không tạo `quill.json`): mỗi khái niệm được định nghĩa trước lần dùng đầu ($\Phi$ ở 07.6 trước Mục 3; $d_\pi$ nêu ở Mục 1.3 trước 07.24; $\pi_w$ ở 07.31 trước 07.36); các "sợi" mở ở Mục 1 được đóng: mức lan (07.2) → phân kỳ (07.37); nhập nhằng (07.10) → Tình huống 07.2; không đủ hạng cột (07.9) → giả thiết 4 của 07.29 và Bài tập 07.18; hai đích (07.17, 07.29) → Ví dụ 07.11, Tình huống 07.1.

### Kết quả hai script

- `note_check.py`: 19 878 từ (lần chạy cuối); khối: 16 ví dụ, 12 định nghĩa, 11 mệnh đề, 16 chứng minh, 1 hệ quả, 10 nhận xét, 19 bài tập/gợi ý/lời giải, 4 thuật toán, 2 bổ đề, 2 định lý, 2 tình huống; số hiệu chung 42, ví dụ 16, bài tập 19, không khoảng trống, không trùng, không khối lạ, không khối chưa đánh số, không mẫu câu cấm.
- `check_note.py 07 lecture-07-xap-xi-ham.html` (cổng 8766): 1600×900 và 390×844 đều 0 lỗi KaTeX, 0 lỗi console, không tài nguyên ngoài, không tràn ngang (đã bỏ một công thức nội dòng dài ở Ví dụ 07.4 gây tràn ở màn hẹp). Đã xem ảnh chụp viewer các khối Định lý 07.29, Ví dụ 07.11, bảng Nhận xét 07.40 ở hai cỡ, và ảnh PNG của hai SVG mới.

### Rà soát giai đoạn I và sửa theo quyết định của điều phối viên (2026-10-12)

**Tác tử rà soát.** Vai A (độ chính xác toán học và thuật toán) và Vai B (mạch viết, chuẩn giáo trình, văn phong, `no-ai-slop` chế độ Detect), mỗi vai một tác tử Opus 5.5 (`claude-opus-5-5`), mức `high`, chỉ đọc, trên cùng bản ghi chú 19 878 từ. Báo cáo nằm ở scratchpad của phiên (`review-07-A.md`, `review-07-B.md`). Kết quả: 0 chặn bàn giao, 0 nghiêm trọng; Vai A 9 trung bình, 10 nhẹ; Vai B 18 trung bình, 17 nhẹ, 8 chỗ lặp. Tác tử sửa: chính tác tử soạn (vai soạn, Opus 5.5, `high`), chế độ Edit của `no-ai-slop`.

**Phát hiện và xử lý.** Mã A1–A19 theo thứ tự bảng của Vai A; B, C, L theo báo cáo Vai B.

| mã | mức | vị trí | vấn đề | quyết định | trạng thái |
|---|---|---|---|---|---|
| A1 | trung bình | Ví dụ 07.13–07.14, Bài tập 07.11, 07.13 | ba mẫu Sarsa không phải một quỹ đạo liên tiếp | giữ số; thêm câu "các mẫu được cho độc lập như phiếu bài tập" ở 4.3, Bài tập 07.11, Ví dụ 07.14; bỏ chỉ số $A_1$, $A_2$; sai lệch nguồn (hw07, bài 8 ghi "3 mẫu liên tiếp") ghi ở đây | đã sửa |
| A2 | trung bình | Ví dụ 07.15, đoạn đọc hình, chú thích hình | 07.15 khác mô hình, không chỉ khác phân phối | nêu rõ mảnh MDP của Sutton–Barto tr. 260 (một hành động ở $s_1$, tất định, thưởng 0, $\rho_t=1$), chỉ chung đặc trưng; sửa đoạn đọc hình, `alt`, `<desc>` và thêm dòng "s₁: một hành động, tất định, ρ = 1" trong `two-state-features.svg` | đã sửa |
| A3 | trung bình | Bài tập 07.19(b), Mục 1.3 | đích Monte Carlo theo lô | hình chiếu theo $\lVert\cdot\rVert_\mu$ của $\bar g$, $\mu$ là phân phối ghé trên lượt kết thúc thật; trùng $v_\pi$ chỉ khi Markov và không bỏ lượt; thêm "theo phân phối ghé" ở bảng ký hiệu và Mục 1.3 | đã sửa |
| A4 | trung bình | Bài tập 07.14(d) (số cũ 07.13) | kết luận không rõ | (d) chỉ nhận diện ba yếu tố, thêm câu Định lý 07.17 không áp dụng nguyên văn vì giả thiết 2, dẫn ghi chú Bài 06, Mục 6 | đã sửa |
| A5 | trung bình | Nhận xét 07.40, Ví dụ 07.16 | thiếu "không kết thúc", "phần thưởng bị chặn" | thêm vào hàng TD và dữ kiện, bước 5 của ví dụ | đã sửa |
| A6 | trung bình | Thuật toán 07.22, 07.33, 07.36 | không xử lý cắt ngắn | thêm "giới hạn số bước" vào đầu vào và bước sang lượt mới sau cập nhật có bootstrap; Thuật toán 07.15 bỏ lượt cắt ngắn ở bước 1 | đã sửa |
| A7 | trung bình | Bài tập 07.17 | kiểm tra lại sai chiều | "điều kiện là đủ, không phải cần" | đã sửa |
| A8 | trung bình | Mục 4.2, 5.1 | so sánh chọn lọc với Bài 06 | thêm 202,8 (Sarsa) và 235,5 (Q-learning) của bảng tinh chỉnh kèm lưu ý; "cùng lịch $\varepsilon_k$ và cùng $K$" | đã sửa |
| A9 | trung bình | Mục 1.4 | "cùng bước học" sai | "cùng hằng $\kappa$ của bước học chuẩn hóa" | đã sửa |
| A10 | nhẹ | Định lý 07.17, Bước 3 | thiếu câu nối dạng cận nhiễu | thêm $\lVert w\rVert^2\le c'(1+\lVert\nabla J_\mu\rVert^2)$, kết luận $\nabla J_\mu(w_n)\to0$ | đã sửa |
| A11 | nhẹ | đoạn mở Mục 1, kết Mục 2 | nói "chứng minh hội tụ" | "xác định điểm đích và phát biểu, kèm nguồn" | đã sửa |
| A12 | nhẹ | Nhận xét 07.40, Định lý 07.17 | "chuỗi có tính trộn" vượt phạm vi | bỏ; ghi "cần một phiên bản khác, không trình bày" | đã sửa |
| A13 | nhẹ | Mục 5.1 | ± là độ lệch chuẩn | ghi "(độ lệch chuẩn qua ba hạt giống)" | đã sửa |
| A14 | nhẹ | Ứng dụng | hai khẳng định quá mức | "phù hợp với"; "khi chính sách được giữ cố định" | đã sửa |
| A15 | nhẹ | Mục 2.3, Tình huống 07.1 | quy nguyên nhân 2 190,1 − 1 481,0 | "một lượt với bước hằng nhỏ chưa tới nghiệm; bước hằng cũng không thỏa Robbins–Monro" | đã sửa |
| A16 | nhẹ | Tình huống 07.1 | đếm sai giả thiết | "ba giả thiết không thỏa và một chưa chắc" | đã sửa |
| A17 | nhẹ | danh sách "Bỏ" của Định lý 07.29 | "$A$ có thể âm" | "không xác định dương; trong Ví dụ 07.15, $A=1-2\gamma<0$" | đã sửa |
| A18 | nhẹ | Định nghĩa 07.5 | điều kiện $v_\pi$ hữu hạn | "thời gian kết thúc kỳ vọng hữu hạn" | đã sửa |
| A19 | nhẹ | ký hiệu, thuật ngữ | $u_j,\ell_j$; $\mu=(p;1-p)$; $G_n$; $a=(1;1)$; "với xác suất 1"; "tổng thưởng" | $\underline o_j,\overline o_j$; $\mu=(\beta;1-\beta)$; $G^{(n)}$, $S^{(n)}$; "hầu chắc chắn (almost surely)" ở lần đầu; "tổng phần thưởng không chiết khấu của lượt" định nghĩa một lần ở Mục 4.2. Riêng $a=(1;1)$: **không đổi thành $e$** vì $e$, $e_t$ đã là sai lệch (Ví dụ 07.2, Mệnh đề 07.2); dùng $f=(1;1)$, $h=(2;0)$, hệ số $\lambda$ | đã sửa (lệch đề xuất về chữ $e$) |
| B1 | trung bình | các đoạn trực giác | thiếu câu "chưa phải định nghĩa" | thêm ở 1.1, 1.2, 1.3, 1.4, 2.1, 3.1, 3.2, 4.1, 5.1 | đã sửa |
| B2 | trung bình | nhiều đoạn | quá bốn câu, nhiều luận điểm | tách hoặc rút; đoạn thực hành 5.1 tách hiệu năng và đánh giá quá cao | đã sửa |
| B3 | trung bình | Mệnh đề 07.8, 5.2, đề bài tập | (a), (b) viết liền | danh sách; 5.2 dạng "Bỏ <yếu tố>: …" | đã sửa |
| B4 | trung bình | Ví dụ 07.1, 07.12, Bài tập 07.5, 07.6, 07.8, 07.9, 07.14 | ngoặc lồng, nhiều ngoặc | nguồn thành câu riêng | đã sửa |
| B5 | trung bình | sau Mệnh đề 07.25, trước 07.28 | thiếu câu đọc (3.3) và câu nối | thêm hai câu | đã sửa |
| B6 | trung bình | Công thức cần nhớ | ba khối liền nhau | thêm dòng gọi tên trước mỗi khối | đã sửa |
| B7 | trung bình | năm ranh giới mục | câu nối ở hai phía | giữ "Trong Mục N+1…" ở cuối mục; đoạn mở chỉ nêu thiếu hụt bằng số liệu và nhu cầu | đã sửa |
| B8 | trung bình | mở Mục 6 | bài toán mở không được trả lời | đổi bài toán mở cho khớp Ví dụ 07.16, Bài tập 07.18; "chưa được phân tích ở Mục 2–5" | đã sửa |
| B9 | trung bình | 6.3 | khái niệm mới ở mạch kết luận | bỏ 6.3 và Nhận xét 07.42; một câu đọc thêm có nguồn ở "Hướng dẫn đọc thêm", dùng $N$ thay $T$; `lec-07-topic-18` đặt trước mục đó | đã sửa |
| B10 | trung bình | = A11 | | | đã sửa |
| B11 | trung bình | Tóm tắt | chỉ liệt kê nhãn | mỗi kết quả một mệnh đề ngắn | đã sửa |
| B12 | trung bình | Bài tập 07.16 (số cũ 07.15) | không tự chứa | chép dữ kiện chuỗi | đã sửa |
| B13 | trung bình | tiên quyết, Định nghĩa 07.38 | chính sách hành vi/đích chưa nhắc lại | thêm vào tiên quyết (ghi chú Bài 06, Mục 1, 3, 4); câu quan hệ sau Định nghĩa 07.38 | đã sửa |
| B14 | trung bình | Nhận xét 07.18, Bài tập 07.6 | Robbins–Monro trình bày như mới | Nhận xét 07.18 thành "Nhắc lại (ghi chú Bài 05, Mục 2 và Mục 4)" kèm điểm mới (nhiễu vector, cận $C(1+\lVert w\rVert^2)$); bỏ 07.6(b) | đã sửa |
| B15 | trung bình | bảng ký hiệu, chỉ số | thiếu ký hiệu; $w_t$/$w_n$ lẫn | $w_n$, $\alpha_n$ theo số cập nhật, $t$ cho thời điểm mẫu, sửa (2.1), (3.1), (3.2), (5.1), các ví dụ, Bài tập 07.5, Định lý 07.29; thêm $w_{\mathrm{MC}}$, $\Sigma_\mu$, $J_{\mathrm{kt}}$, $\bar g$, $u(a)$, $d_{\text{trái}}$ vào bảng. Hình `mc-update-vector.svg` (cũ) vẫn ghi $w_t$; đoạn đọc hình nêu tương ứng | đã sửa |
| B16 | trung bình | Mục 4.2 | ± ba nghĩa | quy ước ở lần đầu (SE; nửa khoảng tin cậy 95 % cho hiệu ghép cặp); giải thích hiệu ghép cặp, hạt giống ngẫu nhiên (random seed); ghi độ lệch chuẩn ở chỗ dùng | đã sửa |
| B17 | trung bình | = A8 | | | đã sửa |
| B18 | trung bình | tiên quyết | chuỗi tối giản, lấy mẫu quan trọng chưa nhắc lại | thêm hai dòng tiên quyết (ghi chú Bài 03, Mục 5; ghi chú Bài 06, Mục 6); bỏ "có tính trộn" | đã sửa |
| C1 | nhẹ | thuật ngữ tiếng Anh | không ở lần đầu | semi-gradient, aliasing, deadly triad ở Mục tiêu; feature ở đoạn mở; SGD ở Mục 2.1; truncation ở Thuật toán 07.15; replay buffer ở kết Mục 6; bỏ lặp sau đó | đã sửa |
| C2 | nhẹ | = A19 "tổng thưởng" | | | đã sửa |
| C3 | nhẹ | nhiều chỗ | nguồn, notebook làm chủ ngữ | "Theo bài giảng gốc …", "Trong notebook …" | đã sửa |
| C4 | nhẹ | Nhận xét 07.9, Ví dụ 07.10, Định nghĩa 07.24, Ví dụ 07.4 | $b$, $u$, $a$, $c$ nhiều nghĩa | $a'$; $f$, $h$, $\lambda$; bỏ $u$ trong 07.24; Fourier dùng $\eta$; $c$ chỉ còn "dự đoán chung, hằng số" | đã sửa |
| C5 | nhẹ | Mệnh đề 07.13 | phần đầu là định nghĩa | ghi "nhắc lại từ ghi chú Bài 03, Mục 3" | đã sửa |
| C6 | nhẹ | Ví dụ 07.7 | $w'$ không nguồn | "tham số sau cập nhật của Ví dụ 07.8" | đã sửa |
| C7 | nhẹ | Bài tập 07.12, 07.13 | thiếu dữ kiện | thêm $x(s,a)$ và giá trị so sánh | đã sửa |
| C8 | nhẹ | Tình huống 07.1, 07.2 | đếm sai; dẫn sai Nhận xét 07.9 | sửa đếm; giả thiết 1 dẫn Nhận xét 07.34, Định nghĩa 07.38; giả thiết 4 dẫn 07.9 | đã sửa |
| C9 | nhẹ | 6.1, 6.2 | mở thẳng bằng khối | thêm câu dẫn | đã sửa |
| C10 | nhẹ | Tình huống 07.2, đoạn sau Định nghĩa 07.35 | câu kết lặp; chuỗi hai chấm | bỏ câu lặp; viết thành câu | đã sửa |
| C11 | nhẹ | kết Mục 3, Tóm tắt | nêu hội tụ không giả thiết | thêm "dưới giả thiết của Định lý 07.29", "khi mẫu độc lập và bước Robbins–Monro" | đã sửa |
| C12 | nhẹ | 91, 297, 409, 630, 1214, 1283 | "đã cho"; ký hiệu chưa gọi tên; thang 167,6; $C$; đồng vị ngữ; vì sao chỉ một chuyển được cập nhật | "sẽ cho"; gọi tên $\underline o_j$, $\overline o_j$, giải thích phép đếm 156; câu 167,6 bỏ khỏi bản cuối khi rút độ dài (Ví dụ 07.6 giữ ý nhập nhằng); "$C(1+\lVert w_n\rVert^2)$ với một hằng số $C$"; tách câu; giải thích tỉ số lấy mẫu quan trọng $0$/$1$ | đã sửa |
| C13 | nhẹ | sau Thuật toán 07.36 | thiếu khác biệt thời điểm chọn hành động | thêm | đã sửa |
| C14 | nhẹ | Ứng dụng | mục thứ tư chung chung | nêu kết quả cụ thể dùng trong hai notebook | đã sửa |
| C15 | nhẹ | độ dài | | rút: 19 895 từ | đã sửa |
| C16 | nhẹ | Mục 5.1 | không có bài tập sau mục | chuyển bài Q-learning ba cập nhật về cuối 5.1 | đã sửa |
| C17 | nhẹ | thuật ngữ | đồng nghĩa "chính sách sinh dữ liệu/hành vi" | dùng "chính sách hành vi" sau khi nhắc lại; "phân phối cập nhật" | đã sửa |
| L1 | lặp | năm ranh giới | = B7 | | đã sửa |
| L2 | lặp | Bài tập 07.6 | = B14 | lời giải dẫn Nhận xét 07.18 | đã sửa |
| L3 | lặp | Bài tập 07.8(a) | lặp chứng minh Mệnh đề 07.26 | đổi thành câu hỏi về vai trò khả nghịch của $\Phi^\top D\Phi$ | đã sửa |
| L4 | lặp | lời giải 07.9 | chép bảng | dẫn bảng Nhận xét 07.30 | đã sửa |
| L5 | lặp | `poly2` ở 5.2 và Tình huống 07.2 | | giữ ở 5.2; **vẫn chép lại** trong Tình huống 07.2 với ghi "chép lại từ Mục 5.2", vì khối `application` phải tự chứa dữ kiện (`AGENTS.md`, "Ví dụ và bài tập tự chứa tại chỗ") | lệch một phần |
| L6 | lặp | thực hành 2.3, 3.2 | lặp Tình huống 07.1, Bài tập 07.19(c) | bỏ câu lặp | đã sửa |
| L7 | lặp | ε-tham lam hai lần | | viết đủ ở tiên quyết; Định nghĩa 07.31 dẫn lại | đã sửa |
| L8 | lặp | "Monte Carlo là gradient đầy đủ" bốn lần | | giữ ở Mục 2.1 và Tóm tắt; bỏ ở 3.1 và gợi ý Bài tập 07.10 | đã sửa |

**Bổ sung của điều phối viên (thuật ngữ).** "lần ghé đầu tiên (first-visit)" và "mọi lần ghé (every-visit)" theo Định nghĩa 05.6; ghi chú dùng đúng hai cụm này, tiếng Anh ở lần đầu (đoạn trước Thuật toán 07.15 và đoạn sau thuật toán).

**Đổi số hiệu.** Nhận xét 07.42 bị bỏ (bộ đếm chung còn 07.1–07.41, không đổi số khối khác). Bài tập: 07.16 cũ (ba cập nhật Q-learning) → 07.13; 07.13 cũ (bộ ba bất ổn) → 07.14; 07.14 cũ → 07.15; 07.15 cũ → 07.16; 07.1–07.12 và 07.17–07.19 giữ số. Ví dụ, tình huống, phương trình (1.1)–(1.5), (2.1), (3.1)–(3.3), (5.1) giữ số. Kế hoạch C (`exercises.md`) cần cập nhật: bài trùng trang chiếu L07-33 nay là Bài tập 07.14.

**Chuyển sang danh sách cho `exercises.md`.** Bài tập 07.6(b) cũ (phân loại $\alpha_n=1/n$, $1/\sqrt n$, $0{,}01$, $1/n^2$ theo hai điều kiện Robbins–Monro); Bài tập 07.8(a) cũ (từ $b-Aw$ suy ra $\Phi w=\Pi_DT_\pi\Phi w$, nay là chứng minh Mệnh đề 07.26); Nhận xét 07.42 cũ (MDP tuyến tính) chỉ còn ở phần đọc thêm.

**Phần toán đã đổi, cần rà lại.** Bước 3 chứng minh Định lý 07.17; ký hiệu $w_n$, $\alpha_n$, $(S^{(n)},G^{(n)})$ trong (2.1), (3.1), (3.2), (5.1), Định nghĩa 07.19, 07.21, 07.35, Ví dụ 07.8, 07.9, 07.15, Định lý 07.17, 07.29, Mệnh đề 07.37; dữ kiện Ví dụ 07.15; Bài tập 07.8(a) mới; Bài tập 07.14(d), 07.17 (kiểm tra lại), 07.19(b); hàng TD của Nhận xét 07.40 và Ví dụ 07.16; bước cắt ngắn trong Thuật toán 07.15, 07.22, 07.33, 07.36; Định nghĩa 07.5; Nhận xét 07.18; ba dòng tiên quyết mới (chuỗi Markov, chính sách hành vi/đích, lấy mẫu quan trọng); Ví dụ 07.10 đổi tên biến.

**Tự kiểm `no-ai-slop` (Edit) theo `eval.md`.** Phạm vi: toàn bộ ghi chú sau sửa. Đạt: không thêm nhận định không nguồn; nguồn và notebook không còn làm chủ ngữ ở câu dẫn; không câu hỏi tu từ, không chấm than; tương phản "có thể phân kỳ / luôn phân kỳ" giữ vì là phân biệt toán học; đoạn kết mục giữ khuôn "Như vậy… Tuy nhiên… Trong Mục N+1…" theo `AGENTS.md`; câu nối chỉ ở một phía ranh giới. Một số đoạn diễn giải được rút gọn để giữ trần 20 000 từ.

**Kiểm tra sau sửa.** `note_check.py`: 19 895 từ; 41 khối bộ đếm chung, 16 ví dụ, 19 bài tập, không khoảng trống, không trùng, không mẫu câu cấm. Script kiểm tham chiếu chéo trong scratchpad: mọi "Định nghĩa/Định lý/Mệnh đề/Bổ đề/Hệ quả/Nhận xét/Thuật toán/Ví dụ/Bài tập 07.k" trỏ tới khối tồn tại; nhãn phương trình khớp. `check_note.py 07 lecture-07-xap-xi-ham.html`: 1600×900 và 390×844 đều 0 lỗi KaTeX, 0 lỗi console, không tài nguyên ngoài, không tràn ngang. Đã xem ảnh PNG của `two-state-features.svg` sau khi sửa. `git diff --check` sạch. Không commit.

### Rà lại vòng 2 và sửa (2026-10-12)

**Tác tử rà lại.** Vai A (toán, thuật toán) và Vai B (mạch viết, `no-ai-slop` Detect), Opus 5.5 (`claude-opus-5-5`), mức `high`, chỉ đọc, trên bản 19 895 từ. Báo cáo: `recheck-07-A.md` (3 trung bình, 7 nhẹ), `recheck-07-B.md` (R1–R3 trung bình, N1–N11 nhẹ); 0 chặn, 0 nghiêm trọng. Vai B chấp nhận hai chỗ lệch A19 ($f$, $h$, $\lambda$) và L5. Tác tử sửa: tác tử soạn, Opus 5.5, `high`, `no-ai-slop` Edit.

| mã | mức | vị trí | vấn đề | xử lý | trạng thái |
|---|---|---|---|---|---|
| A2-1 | trung bình | bảng ký hiệu, (2.1), Định nghĩa 07.19, 07.35, Định lý 07.17, các thuật toán, Ví dụ 07.16 | chỉ số lệch một bậc | bỏ "lần cập nhật thứ $n$", viết "lần cập nhật đưa $w_n$ thành $w_{n+1}$, với bước $\alpha_n$"; bảng: "$\alpha_n$: bước học của lần cập nhật từ $w_n$"; khởi tạo $n\leftarrow0$; Thuật toán 07.22 lặp $n=0,\dots,N-1$; $\alpha_n=1/(n+1)$ ở Ví dụ 07.16, Bài tập 07.6, tiên quyết; $1/(n+1)^2$ trong danh sách "Bỏ" | đã sửa |
| A2-2 | trung bình | 4.3, Bài tập 07.11, Ví dụ 07.14 | gán sai nguồn cho "độc lập" | câu "Phiếu bài tập gọi ba mẫu là liên tiếp; nhưng mẫu 1 … nên ở đây coi ba mẫu là độc lập" chuyển vào Bài tập 07.11; bỏ câu ở đầu 4.3; Ví dụ 07.14 "coi là độc lập như ở đó" | đã sửa |
| A2-3 = R1 | trung bình | tiên quyết | dẫn Bài 03 cho khái niệm không có ở đó | xem mục đồng bộ chéo dưới | đã sửa |
| A2-4 | nhẹ | Bài tập 07.11 | thay đặc trưng chỉ ở $x(S_t)$ | thay cả $x(S_t)$, $x(S_{t+1})$ | đã sửa |
| A2-5 | nhẹ | tiên quyết, hình hai trạng thái | $\rho$ chưa định nghĩa | thêm $\rho_t=\pi(A_t\mid S_t)/\pi_b(A_t\mid S_t)$ (Định nghĩa 06.24); Ví dụ 07.15 ghi $\rho_t$ | đã sửa |
| A2-6 | nhẹ | lời giải Bài tập 07.6 | cận phụ thuộc $\lVert w_n\rVert$ | thêm câu về lập luận $w_n$ không tiến ra vô cùng (Bước 3 của Định lý 07.17) | đã sửa |
| A2-7 | nhẹ | Bài tập 07.19(b) | "chỉ khi" sai chiều | "khi … ; bỏ lượt cắt ngắn có thể làm lệch phân phối ghé và $\bar g$" | đã sửa |
| A2-8 | nhẹ | mở Mục 2 | $G_t$ không có ở mọi thời điểm | "$546\,869$ chuyển, trong đó $504\,869$ thuộc lượt kết thúc thật" | đã sửa |
| A2-9 | nhẹ | Nhận xét 07.40 hàng Monte Carlo | thiếu "đặc trưng bị chặn" | thêm | đã sửa |
| A2-10 | nhẹ | `mc-update-vector.svg` | nhãn $w_t$ | đổi nhãn và `desc` thành $w_n$, $w_{n+1}$; sửa `alt`; bỏ câu đối chiếu chỉ số trong đoạn đọc hình | đã sửa |
| R2 | trung bình | mở Mục 4 | tham chiếu tiến | mô tả chuỗi $\mathrm A$–$\mathrm E$ tại chỗ | đã sửa |
| R3 | trung bình | 5.1, Ứng dụng | ± đọc sai nghĩa | ghi "hiệu ghép cặp trên cùng $100$ lượt, nửa khoảng tin cậy $95\%$" | đã sửa |
| N1 | nhẹ | mở Mục 6 | Double Q treo; câu siêu văn bản | thêm câu áp năm bước cho Double Q-learning cuối 6.2; bỏ "Không có khái niệm mới ở đây" | đã sửa |
| N2 | nhẹ | tiên quyết, 4.2 | $b$, $a\pm b$, $\varepsilon_k$ | chính sách hành vi $\pi_b$ (thêm vào bảng ký hiệu); quy ước "trung bình ± sai số chuẩn" bằng lời; "cùng lịch giảm $\varepsilon$ theo lượt và cùng số lượt" | đã sửa |
| N3 | nhẹ | 4.2 | quy ước ± khó tra | chép vào "Quy ước đọc"; 4.2 dẫn lại | đã sửa |
| N4 | nhẹ | 4.2 | vế mơ hồ | "chênh lệch không quy được riêng cho biểu diễn tuyến tính" | đã sửa |
| N5 | nhẹ | tiên quyết | thiếu thuật ngữ tiếng Anh | "(importance sampling)" | đã sửa |
| N6 | nhẹ | 2.1 | câu lặp với 3.1 | bỏ câu ở 2.1, giữ ở 3.1 | đã sửa |
| N7 | nhẹ | Bài tập 07.8(a) | đề khó đọc, nguồn sai | "Chỉ ra bước nào … cần $\Phi^\top D\Phi$ khả nghịch"; "dựa trên bài 5" | đã sửa |
| N8 | nhẹ | mở Mục 2 | = A2-8 | | đã sửa |
| N9 | nhẹ | 1.4, sau Định lý 07.29, Tình huống 07.1 | rút gọn làm mất ý | khôi phục lý do của `der`; nêu đích mới; "có $J_{\mathrm{kt}}$ thấp hơn" | đã sửa |
| N10 | nhẹ | bản đồ chủ đề | cột "vào → ra" mất vế | đổi tên cột thành "Vai trò; dẫn tới" | đã sửa |
| N11 | nhẹ | tài liệu tham khảo | mất ánh xạ mục–trang | khôi phục dòng ánh xạ | đã sửa |

Ngoài bảng: Nhận xét 07.41 bước 4 viết "chính sách hành vi" (C17 còn sót); bớt ngoặc ở đoạn thực hành 2.3 và Nhận xét 07.30 (B4 còn sót).

**Đồng bộ chéo.** Ghi chú Bài 03–06 không có khái niệm chuỗi tối giản, không tuần hoàn và phân phối dừng. Dòng tiên quyết nay chỉ dẫn ghi chú Bài 03, Mục 5.2 cho ma trận $P_\pi$ của chuỗi Markov cảm sinh; phần còn lại ghi là kiến thức xác suất tiên quyết bổ sung, nguồn Sutton và Barto (2018), §9.2 và §10.3, kèm câu "chỉ cần tối giản cho tính duy nhất; không tuần hoàn là giả thiết riêng của Định lý 07.29". Đợt đồng bộ sau có thể cân nhắc đưa các khái niệm này vào ghi chú Bài 03 hoặc Bài 05.

**Số từ.** Trước vòng 2: 19 895; sau: 20 196, trong giới hạn 20 300 điều phối viên cho phép. Không bỏ khối, không đổi số hiệu.

**Tự kiểm `no-ai-slop` (Edit).** Phạm vi: các câu đã sửa. Đã bỏ câu siêu văn bản, văn nói "thắng", vế mơ hồ; không thêm nhận định không nguồn; tiếng Anh ở lần đầu cho "importance sampling". Đạt theo `eval.md`.

**Kiểm tra.** `note_check.py`: 20 196 từ; bộ đếm chung 41, ví dụ 16, bài tập 19, không khoảng trống, không trùng, không mẫu câu cấm. Script tham chiếu chéo: không tham chiếu treo; không còn "$n\leftarrow1$", "thứ $n$", "$1/n$". `check_note.py`: 1600×900 và 390×844 đều 0 lỗi KaTeX, 0 lỗi console, không tài nguyên ngoài, không tràn ngang. Đã xem ảnh PNG của `mc-update-vector.svg` sau khi đổi nhãn. `git diff --check` sạch. Không commit.

## Đợt sửa 2026-10-12 — Giai đoạn II: bộ trang chiếu

### Tác tử và phạm vi

| vai | loại | mô hình | mức | ghi tệp |
|---|---|---|---|---|
| Sửa bộ trang chiếu Bài 07 (soạn, viết tệp) | `general-purpose` (theo brief; bằng chứng lời gọi công cụ do điều phối viên ghi) | claude-opus-5-5 | high | `lecture-07-xap-xi-ham.html`; `planning/lec-07/outline.md`, `storyboard.md` (viết lại); mục này của review-log |

- Tệp đã đọc: brief chung `brief_deck_writer.md`; `planning/quyet-dinh-chuan-2026-10-12.md`; `planning/lec-07/revision-plan-2026-10-12.md` (A1–A5, B6, C, D); các mục được giao của `AGENTS.md` và `CLAUDE.md`; ghi chú bài giảng đã commit (`7d686bf`, đọc toàn bộ); deck, outline, storyboard cũ; các mục "Đợt sửa 2026-10-12 — Giai đoạn I" của nhật ký này; `lecture-slide.css`; deck mẫu math-4-AI Bài 07; `no-ai-slop` (`SKILL.md`, `eval.md`); `quill/references/workflows.md`.
- Không sửa: ghi chú bài giảng, `lecture-slide.css`, `index.html`, viewer, notebook, mẫu, SVG (không SVG nào cần sửa hay thêm), tệp của bài khác. `note-for-author.md` của bài nằm ngoài phạm vi ghi của brief nên chưa thêm dòng "Hồ sơ lịch sử…" theo quyết định chung mục 5. Không commit.
- Bản deck trước khi sửa lưu ở scratchpad của phiên (`d07/deck07-before.html`).

### Kết quả

- 7 mạch (6 → 7), 70 trang (40 → 70; 64 trang trong 120 phút, 6 trang chữa bài `X01`/`X01b`, `X02`/`X02b`, `X03`/`X03b`). Trang tiêu đề mạch `L07-M2T`…`L07-M7T`, `id="mach-2"`…`"mach-7"`, số trong `span.strand-number` khớp trang "Nội dung" và `#/N`.
- Mạch mở đầu: `L07-01` (bìa, luận đề, đơn vị, năm học; bỏ tên tác giả nguồn khỏi mặt trang), `L07-01b` (Tiên quyết và quy ước), `L07-03` (sáu mục tiêu), `L07-03b` (Nội dung), `L07-03c` (Vấn đề trung tâm), `L07-02` (Khung chung của quy tắc cập nhật).
- Mạch kết luận: `L07-36`, `L07-36b` (bảng kết quả), `L07-36c` (bảng khung chung), `L07-34` (bảng phạm vi), `L07-35`/`L07-35b` (bài tập tổng hợp Flappy Bird, Bài tập 07.18), `L07-36d` (trả lời vấn đề trung tâm, dòng "Nguồn:"), `L07-36e` (Câu hỏi tự kiểm tra), `L07-36f` (Bài tập về nhà và tài liệu đọc, liên kết viewer, nối Bài 08).
- Bỏ toàn bộ khối `<style>` cục bộ (khoảng 100 luật, kể cả `.math-large{font-size:.85em}` ở `L07-09` và lớp `.answer`, `.figure.strip`, `.triad-tag`).
- Ký hiệu đồng bộ ghi chú: `^\top`; $\mathbf 1_a$; $k$; $w^{(1)}$–$w^{(4)}$; $w_n$, $\alpha_n$; tên trạng thái $\mathrm A$–$\mathrm E$ chữ đứng; dấu phẩy thập phân; "Monte Carlo gradient", "bán gradient (semi-gradient)", "hầu chắc chắn (almost surely)", "lần ghé đầu tiên (first-visit)", "mọi lần ghé (every-visit)". Trích dẫn nguồn dạng "bài giảng gốc (2025–2026), trang N", "Bài tập tuần 7 (2025–2026), bài k", chỉ trong ghi chú diễn giả (trừ dòng "Nguồn:" bắt buộc ở `L07-36d`).
- Số hiệu kết quả của ghi chú xuất hiện tối đa một lần mỗi mặt trang, sau phát biểu bằng lời.

### Bảng mã trang cũ → mới

| Cũ | Mới | Ghi chú |
|---|---|---|
| `L07-01` | `L07-01` | sửa |
| `L07-02` | `L07-01b` + `L07-02` | tách: phần nhắc lại sang `L07-01b`; `L07-02` thành khung chung, đặt sau `L07-03c` |
| `L07-03` | `L07-03` + `L07-03b` | tách mục tiêu và nội dung |
| — | `L07-03c`, `L07-M2T`…`L07-M7T` | thêm |
| `L07-04`–`L07-06` | giữ mã | sửa |
| `L07-07` | `L07-07` + `L07-07b` | tách (vấn đề và ví dụ; định nghĩa) |
| `L07-08` | `L07-08` | sửa, đặt trước `L07-07` |
| `L07-09` | `L07-09` | sửa |
| `L07-10` | `L07-10` + `L07-10b` | tách |
| `L07-11` | `L07-11` + `L07-11b` | tách |
| `L07-12`, `L07-13` | `L07-12`, `L07-13` | `L07-13` gộp định nghĩa mục tiêu cập nhật (Định nghĩa 07.12) với nội dung lợi tức cũ |
| `L07-14`–`L07-16` | giữ mã | sửa |
| `L07-17` | `L07-17` + `L07-17b` | tách |
| `L07-18`–`L07-20b` | giữ mã | sửa; `L07-20` đổi tên "Cập nhật bán gradient" |
| — | `L07-20c` | thêm (Bài tập 07.7) |
| `L07-21`–`L07-23` | giữ mã | sửa |
| — | `L07-23b` | thêm (Ví dụ 07.11) |
| `L07-24` | `L07-24` + `L07-24b` + `L07-24c` | tách; `L07-24c` là Bài tập 07.8 (b) |
| `L07-25`–`L07-30` | giữ mã | sửa; thứ tự `L07-27` → `L07-30` → `L07-28` → `L07-29` |
| `L07-31` | `L07-31` + `L07-31b` + `L07-31c` | tách; `L07-31c` là Thuật toán 07.36 (bổ sung) |
| `L07-32` | `L07-32b` + `L07-32` | thêm ví dụ phân kỳ trước định nghĩa |
| `L07-33` | `L07-33` + `L07-33b` | tách đề và lời giải |
| `L07-34` | `L07-34` | chuyển sang mạch 7, thành bảng phạm vi ba cột |
| `L07-35` | `L07-35` + `L07-35b` | thay câu hỏi TD(0) bằng Bài tập 07.18 (Flappy Bird) |
| `L07-36` | `L07-36`, `L07-36b`, `L07-36c`, `L07-36d`, `L07-36e`, `L07-36f` | tách theo mẫu mạch kết luận |
| `X01` | `X01` + `X01b` | chuyển về mạch 3, tách lời giải |
| `X02`, `X03` | `X02` + `X02b`, `X03` + `X03b` | chuyển về cuối mạch 5, tách lời giải |

Không trang nào bị bỏ hẳn. Không học liệu nào liên kết tới mã trang hay `#/` của deck (đã kiểm bằng `grep` trong `materials/`, `index.html`, notebook).

### Mật độ (script `density.py` của phiên)

- Trước: 40 trang; 36 trang trên 40 âm tiết, 21 trang trên 60; 31 dòng có cờ vượt (âm tiết, dòng, âm tiết/dòng hoặc công thức).
- Sau: 70 trang; 52 trang trên 40 âm tiết (đều ≤ 60 ở trang nội dung), 7 trang trên 60 (`L07-03` 74, `L07-03c` 67, `L07-36` 66, `L07-36b` 64, `L07-34` 72, `L07-36d` 74, `L07-36f` 67), đều là trang mục tiêu, tổng quan, tổng kết hoặc bảng với trần 80; 11 dòng có cờ, tất cả có ngoại lệ ghi trong `storyboard.md` (kể cả `L07-03b` 8 dòng, `L07-25` 7 dòng, hai dòng dẫn 22 âm tiết của trang tiêu đề mạch, trần dòng dẫn 25).
- Script đếm cả dấu câu đứng sau công thức và số trong bảng; nhiều danh sách ký hiệu được gộp vào một khối KaTeX để không tạo token dấu phẩy.
- Bảng trước/sau từng trang vượt trần ở `storyboard.md`, mục "Ngoại lệ mật độ".

### Sai lệch so với kế hoạch A và lý do

1. **Mã trang tiêu đề mạch:** `L07-M<k>T` theo quyết định chung mục 5, không dùng `L07-<chữ mạch>00` của kế hoạch A1.
2. **Tên mạch 3, 4, 6** theo tiêu đề Mục 2, 3, 5 của ghi chú đã commit: "Monte Carlo gradient với hàm xấp xỉ", "TD(0) bán gradient và điểm cố định Bellman chiếu", "Q-learning bán gradient và bộ ba bất ổn" (kế hoạch: "Bán gradient TD(0)…", "Học khác chính sách và bộ ba bất ổn").
3. **Thời lượng mạch 6–7:** 13 + 13 thay 12 + 14, vì mạch 6 có bảy trang nội dung (thêm thuật toán Q-learning và ví dụ phân kỳ).
4. **Sáu mục tiêu** (kế hoạch: năm) theo mục "Mục tiêu học tập" của ghi chú.
5. **Gộp để giữ 64 trang chính** (kế hoạch ước khoảng 66): ví dụ hai trạng thái đổi $\mu$ đặt cùng trang vấn đề `L07-07` (không có `L07-07b` ví dụ riêng; `L07-07b` là định nghĩa); ví dụ hai mục tiêu Sarsa/Q-learning đặt ở `L07-31` (kế hoạch `L07-31b`); Mệnh đề 07.20 (độ chệch mục tiêu TD) đặt ở `L07-18`; Mệnh đề 07.32 thành dòng "Diễn giải:" ở `L07-27`; `L07-13` cũ (lợi tức) gộp với Định nghĩa 07.12. Ví dụ hình chiếu Euclid giữ là một dòng "Ví dụ." ở `L07-21`.
6. **Thêm ngoài danh sách A3:** `L07-24c` (Bài tập 07.8 (b)) để cụm Bellman chiếu có bài tập với lời giải trên mặt trang; `L07-17b` và `L07-24b` theo A3.
7. **Ví dụ phân kỳ trước định nghĩa:** `L07-32b` đứng trước `L07-32` để cụm bộ ba bất ổn mở bằng vấn đề và ví dụ.
8. **`X02`, `X03` ở cuối mạch 5** (kế hoạch: `X02` ngay sau `L07-27`), theo thứ tự Mục 4.3 của ghi chú; so sánh Monte Carlo với Sarsa trên cùng chuỗi vẫn giữ.
9. **`L07-20c`:** phần bị bỏ là $\gamma\delta_tx(S_{t+1})=(-1{,}08;0)$ theo Bài tập 07.7 của ghi chú; kế hoạch A3 ghi $(1{,}08;0)$.
10. **Bài tập về nhà:** bảng `Mạch | Bài tập` dùng số hiệu Bài tập 07.1–07.19 của ghi chú (tệp `exercises.md` chưa có; kế hoạch C giữ số hiệu bài trùng ghi chú). Liên kết chỉ trỏ tới ghi chú bài giảng; "Bài tập" để chữ thường, chưa có liên kết vì `exercises.md` chưa tồn tại (cần thêm ở giai đoạn III).
11. **Không dùng `chapter-map.svg`** trên trang chiếu: nhãn "Mục 1–6" của ghi chú lệch một với số mạch của deck.
12. **Tiêu đề `L07-11` và `L07-32`** bỏ phần tiếng Anh trong ngoặc vì "nhập nhằng (aliasing)", "bộ ba bất ổn (deadly triad)" đã xuất hiện ở `L07-03`.

Phần bổ sung ngoài nguồn đã được duyệt (quyết định chung mục 8) và có trên trang: Thuật toán 07.36 (`L07-31c`), Ví dụ 07.11 (`L07-23b`), Ví dụ 07.15 (`L07-32b`), Ví dụ 07.14 (`L07-31`), số liệu notebook (`L07-04`, `L07-12`, `L07-18`). Bài tập 07.8 (b) ở `L07-24c` là bài củng cố của ghi chú (giai đoạn I ghi cần điều phối viên xác nhận).

### Số liệu đã tính lại

Bằng phân số chính xác (Python, scratchpad `d07/calc.py`): Ví dụ 07.11 ($v_\pi=(5{,}5;4{,}5)$, $w_{\mathrm{MC}}=2{,}9$, $A=19/40$, $b=\tfrac12$, $w_{\mathrm{TD}}=20/19$, $2J_\mu=4{,}225$ và $12{,}757$); Bài tập 07.8 (b) ($v_\pi=(4{,}5;5{,}5)$, $3{,}1$, $40/19$); Bài tập 07.10 ($w_3=(381{,}81;162{,}71;160{,}71)$; $1\,468{,}85$; $1\,087{,}04$; $705{,}23$); Bài tập 07.11 ($w_1$, $w_2$, $w_3=(8{,}032;-2{,}064;1{,}264)$; $23{,}296$; $19{,}392$; $27{,}424$); Ví dụ 07.14 và Bài tập 07.13 ($\delta=0$, $w_2=w_1$; $w_3=(7{,}36;-1{,}92;1{,}12)$); $1{,}08^{30}\approx10{,}06$; $1\,896/9\,216\approx0{,}206$; $156$, $771$, $785$. Tính tay: Ví dụ 07.2, 07.3, 07.7–07.9, Bài tập 07.3, 07.7. Mọi số khớp ghi chú.

### Đề nghị sửa ghi chú

Không phát hiện mâu thuẫn số liệu hay ký hiệu giữa deck mới và ghi chú. Hai đề nghị nhỏ cho đợt sau:
- `two-state-features.svg` ghi "Ví dụ 07.11", "Ví dụ 07.15" trong nhãn ô; khi hình dùng trên trang chiếu (`L07-32b`), nhãn này là số hiệu thứ hai trên mặt trang. Nếu cần, thay bằng "(a) Theo chính sách", "(b) Khác chính sách" và để số hiệu trong chú thích của ghi chú.
- `chapter-map.svg` đánh "Mục 1–6"; nếu muốn dùng trên deck cần một bản ghi số mạch 2–7.

### Đề nghị cho `lecture-slide.css`

- Thêm `.reveal ol[type="a"]{list-style-type:lower-alpha}`: chủ đề RevealJS đặt `list-style-type: decimal` nên thuộc tính `type="a"` không có tác dụng; deck hiện viết "(a)", "(b)" bằng chữ trong `<p>`.
- Cân nhắc một lớp chung cho dải hình thấp (như `.figure.strip` cũ, chiều cao khoảng 112 px) để không cần CSS cục bộ.

### Tự kiểm `no-ai-slop` (chế độ Edit) theo `eval.md`

Phạm vi: toàn bộ mặt trang và ghi chú diễn giả của 70 trang. Đạt: không thêm nhận định không nguồn (số liệu notebook ghi "một lần chạy đã nhúng trong notebook" hoặc "bảng thử nghiệm khi soạn"); không câu hỏi tu từ (câu hỏi chỉ ở trang "Câu hỏi:" và bài tập); không lời chỉ đường "trang sau", "phần sau", "tiếp theo" trong ghi chú diễn giả (đã thay câu "đó là trật tự của các phần sau" ở `L07-02`); không "ta thấy", "chúng ta", "rõ ràng", "hãy", "Đáp án"; không ghi chú mở bằng "Trang này"; không mã nội bộ hay mã trang trên mặt trang hoặc ghi chú. Đã sửa hai tương phản nhị phân không cần thiết (ghi chú `L07-35b`; câu lặp "bán gradient không phải tính chất của dạng hàm" ở ghi chú `L07-03`); giữ các phân biệt toán học ("có thể phân kỳ" so với "mỗi lần chạy phân kỳ", "giả thiết bị mất" so với "giả thiết đủ"). Nhãn chỉ trong danh sách cho phép, cộng "Nguồn:" bắt buộc ở `L07-36d` và dòng "Đọc trước" không in đậm ở `L07-03b`. Ghi chú diễn giả: 58/70 trang trong 40–150 âm tiết; 12 trang 151–200 (trang định nghĩa và bảng có số liệu notebook), chỉ là mức `nhẹ` theo `AGENTS.md`. Không dùng điểm của bộ phát hiện AI.

Rà theo `quill` (Outline, Threads, Concept, Revise; không tạo `quill.json`): mỗi ký hiệu xuất hiện sau định nghĩa hoặc dòng "Nhắc lại:" ($G_t$, $v_\pi$ ở `L07-01b`; $\Phi$ ở `L07-07b` trước mạch 4; $d_\pi$ ở `L07-22`; $\pi_w$ ở `L07-26` trước `L07-28`; $T_\pi$ ở `L07-21`); các sợi mở được đóng: mức lan (`L07-06`) → phân kỳ (`L07-32b`); nhập nhằng (`L07-11`) → `L07-36e`; bốn khối không đủ hạng (`L07-10b`) → `L07-35b`; hai đích (`L07-17`, `L07-24`) → `L07-23b`, `L07-24c`, `L07-25`; khung chung (`L07-02`) → `L07-36c`; vấn đề trung tâm (`L07-03c`) → `L07-36d`.

### Kiểm tra trình duyệt

Script Playwright Chromium (scratchpad `d07/check_deck07.py`), server `reloadserver` cổng 8766 tại gốc kho, duyệt mọi trang ngang và dọc bằng `Reveal.slide(h,v,99)`:
- 1600×900 và 390×844: 70 trang; 0 lỗi console hoặc trang; 0 `.katex-error`; 0 yêu cầu ra ngoài localhost; 0 phản hồi lỗi ≥ 400; không cuộn ngang; không tràn phải (đo theo hộp `.base` của KaTeX và mọi phần tử ngoài ghi chú); không phần tử nào cách đáy khung dưới 25 px trừ `L07-26` (cách 21 px, đã xem ảnh, không chồng chân trang); số trong `span.strand-number` khớp `#/N` và trang "Nội dung" ở cả bảy mạch.
- Bàn phím: từ `#/1`, ArrowDown, ArrowRight (tới `#/mach-2`), ArrowLeft hoạt động; `#/4` mở trang tiêu đề mạch 4.
- Đã xem ảnh của mọi trang ở 1600×900 (bảng ghép trong `d07/sheet-1600-*.png`), và ảnh 390×844 (`d07/sheet-390-*.png`). Ảnh từng trang ở `d07/all/`.
- `git diff --check` sạch.

### Chỗ cần rà soát soi

- `L07-32b`: hình hai ô ở chiều cao 260 px, nhãn trong ô (b) nhỏ; dữ kiện của ô (b) được nêu lại bằng chữ trên mặt trang.
- `L07-03c`, `L07-36d`: ngoại lệ trần 80 cho trang tổng quan/tổng kết.
- `L07-31c`: "Đầu vào: như Sarsa bán gradient" dẫn lại trang trước thay vì liệt kê.
- `L07-18`: độ chệch của mục tiêu TD (Mệnh đề 07.20) đặt cùng trang trực giác.
- Tóm tắt bước 4 của chứng minh ở `L07-17b`, `L07-24b` chỉ là ý tưởng, dẫn nguồn trong ghi chú diễn giả.

## Rà soát năm vai và biên tập (giai đoạn II), 2026-10-12 đến 2026-10-14

### Tác tử

| vai | loại | mô hình | mức | ghi tệp |
|---|---|---|---|---|
| Rà soát góc nhìn sinh viên và mật độ (SV) | `general-purpose` (theo brief; bằng chứng lời gọi công cụ do điều phối viên ghi) | claude-opus-5-5 | high | không |
| Chuyên gia Học tăng cường (RL) | như trên | claude-opus-5-5 | high | không |
| Toán và thuật toán (TOAN) | như trên | claude-opus-5-5 | high | không |
| Phản biện học thuật, sư phạm, `no-ai-slop` Detect (PB) | như trên | claude-opus-5-5 | high | không |
| Kết nối và mạch (MACH) | như trên | claude-opus-5-5 | high | không |
| Biên tập viên (gộp năm báo cáo, viết tệp; tiếp quản từ tác tử soạn đã dừng, một lần bị ngắt giữa chừng rồi tiếp tục) | như trên | claude-opus-5-5 | high | deck, `img/lec-07/`, `outline.md`, `storyboard.md`, mục này |

Năm báo cáo: 0 `chặn bàn giao`, 0 `nghiêm trọng`; trung bình SV 5, RL 2, TOAN 3, PB 12, MACH 6. Quyết định của điều phối viên (2026-10-12) được áp dụng nguyên văn trừ các chỗ ghi ở "Từ chối hoặc làm khác".

### Trang đổi, thêm, bỏ (để rà lại toán và mạch)

- **Thêm 5:** `L07-01c` (Tiên quyết và quy ước: ký hiệu), `L07-19b` (Độ chệch của mục tiêu TD, Mệnh đề 07.20), `L07-31d` (Bài tập 07.13: ba cập nhật Q-learning), `L07-32c` (phép tính phân kỳ, tách từ `L07-32b`). `L07-36b` giữ mã nhưng đổi nội dung. Không bỏ trang nào. Deck 70 → 74 trang (68 trong 120 phút).
- **Sửa mặt trang:** `L07-01`, `01b`, `03`, `03b`, `03c`, M2T–M7T (dòng dẫn không KaTeX), `04`, `07`, `07b`, `09`, `10`, `10b`, `11`, `12`, `14`, `16`, `17b`, `X01`, `X01b`, `18`, `19`, `20b`, `21`, `23`, `23b`, `24`, `24b`, `25`, `26`, `27`, `29`, `30`, `X03`, `X03b`, `31`, `31b`, `31c`, `32b`, `33`, `36`, `36b`, `36c`, `34`, `36d`, `36f`.
- **Chỉ sửa ghi chú diễn giả:** `L07-02`, `05`, `11b`, `13`, `17`, `20c`, `22`, `24c`, `28` (không đổi), `X02`, `32`, `33b`, `35`, `36e`.
- **Cấu hình:** `scrollActivationWidth:null` trong `Reveal.initialize`.
- **SVG:** thêm `two-state-offpolicy.svg` (một ô khác chính sách, chữ 32–34 trong viewBox 1200 × 210; ở 1600 × 900 nhãn hiển thị khoảng 0,8em); `two-state-features.svg` đổi nhãn ô thành "(a) Theo chính sách", "(b) Khác chính sách", bỏ số hiệu ví dụ (hình còn dùng trong ghi chú, không còn trên deck); `projected-bellman.svg` nhãn hình chiếu thành $\Pi_D T_\pi(\Phi w)$.

### Bảng phát hiện và xử lý

Trạng thái: **sửa** (theo đề xuất hoặc theo quyết định điều phối viên), **sửa khác** (giải pháp khác, có lý do), **từ chối** (có lý do).

| mã | trang | mức | xử lý |
|---|---|---|---|
| TOAN 1 | `L07-34`, `L07-36b` | tb | sửa: danh sách TD(0) thống nhất năm mục trên `L07-34`; hàng hội tụ TD bỏ khỏi `L07-36b` (MACH 1) nên chỉ còn một danh sách |
| TOAN 2 | `L07-32b`, `33b`, `34`, `36b` | tb | sửa: ghi "TD(0) dự đoán khác chính sách", $\rho=1$/$\rho=0$; dòng "Q-learning có cùng ba yếu tố; phản ví dụ tương tự (Sutton và Barto, 2018, §11.2)" ở `L07-32c`; ô `L07-34` "phản ví dụ của TD khác chính sách cùng bộ ba"; ghi chú `33b` (c) sửa |
| TOAN 3 | `L07-36b` | tb | sửa: hàng "Phân kỳ trong ví dụ hai trạng thái", giả thiết $\gamma\in(\tfrac12,1)$; chỉ cập nhật $s_1\to s_2$ |
| TOAN 4 | `L07-04` | nhẹ | sửa: "sáu biến liên tục và trạng thái chạm đất (3 mức)"; ghi chú $9\,216=3\cdot4^5\cdot3$ |
| TOAN 5 | `L07-18` | nhẹ | sửa: Mệnh đề 07.20 sang `L07-19b` với "$\pi$ cố định và $w$ cố định, không phụ thuộc chuyển" |
| TOAN 6 | `L07-23` | nhẹ | sửa: công thức với $w$ tổng quát |
| TOAN 7 | `L07-17b`, `24b` | nhẹ | sửa: "Ý tưởng (Bertsekas và Tsitsiklis, 1996):", "với $\alpha$ đủ nhỏ" |
| TOAN 8 | ghi chú `L07-35`, `10b` | nhẹ | sửa: Fourier đầy đủ bậc 3 trên 4 đại lượng dẫn xuất, $4^4=256$ |
| TOAN 9 | ghi chú `L07-36d` | nhẹ | sửa: câu liệt kê giả thiết đã rút gọn |
| TOAN 10 | `L07-01b` | nhẹ | sửa: giả thiết Q-learning dạng bảng lên mặt trang |
| MACH 1 | mạch 7 | tb | sửa: `L07-36`/`36b` chỉ còn kết quả không phải hội tụ; hội tụ ở `L07-34`. Thử một trang sáu hàng: tràn đáy 71 px, nên giữ hai trang ba hàng |
| MACH 2 | `L07-32b` | tb | sửa theo câu "Nhu cầu:" đề xuất |
| MACH 3 | `X03b`, storyboard | tb | sửa: "Diễn giải:" $998$ so với $1$; nhãn X02 "đối chứng Monte Carlo cho K8" |
| MACH 4 | `L07-07b` | tb | sửa: câu kết dẫn sang đặc trưng; câu "chưa tính được $J_\mu$" xuống ghi chú `L07-M3T` |
| MACH 5 | `L07-10`/`10b` | tb | sửa khác (quyết định điều phối viên): giữ thứ tự theo ghi chú §1.4; thêm "Nhắc lại:" bốn khối ở `L07-27` và dòng hệ quả ở `L07-10` |
| MACH 6 | `L07-01b` | tb | sửa: trang `L07-01c` "Ký hiệu:" $\hat v$, $\hat q$, $x(s)$, $\mathcal S$, $m$, $w\in\mathbb R^d$ |
| MACH 7 | `L07-01` | nhẹ | sửa: luận đề do điều phối viên chốt |
| MACH 8 | `L07-03c`, `36d` | nhẹ | sửa |
| MACH 9, 10 | `L07-M6T` | nhẹ | sửa: dòng dẫn "…dùng mục tiêu cực đại và nhận diện nguy cơ phân kỳ"; ghi chú "hàng Q-learning" |
| MACH 11 | `X03b` | nhẹ | sửa |
| MACH 12 | `X01` | nhẹ | sửa: (b) kiểm bằng số liệu `L07-14` |
| MACH 13 | ghi chú `L07-19` và các ghi chú gọi tên ví dụ | nhẹ | sửa: câu "mẫu mới"; gọi thống nhất "hai trạng thái cùng đặc trưng", "hai trạng thái với đặc trưng 1 và 2" |
| MACH 14–16 | ghi chú `L07-12`, `36`, `03b`, `03c`; đọc trước | nhẹ | sửa |
| MACH 17 | storyboard | nhẹ | sửa |
| PB 1, 2 | `L07-01b` | tb | sửa (`L07-01b`, `L07-01c`) |
| PB 3, 4 | `L07-10`, `27`, `X03b` | tb | sửa |
| PB 5 | `L07-11` | tb | sửa: "Định nghĩa." nhập nhằng, dòng sai số xấp xỉ/ước lượng, số hiệu sau phát biểu |
| PB 6 | `L07-18`, `25` | tb | sửa: "chệch" |
| PB 7 | `L07-18` | tb | sửa: trang `L07-19b` |
| PB 8 | `L07-23b` | tb | sửa: hai dòng trung gian trong cùng khối `aligned` (năm dòng) |
| PB 9 | `L07-23` | tb | sửa |
| PB 10 | `L07-31` | tb | sửa: `L07-31d` (Bài tập 07.13), đặt sau `L07-31c` |
| PB 11 | `L07-32b` | tb | sửa: dòng "Nhu cầu:" theo MACH 2 (quyết định điều phối viên), dòng $\rho$ |
| PB 12 | `L07-20b` | tb | sửa |
| PB 13 | `L07-34` | tb | sửa (TOAN 1) |
| PB nhẹ | `L07-01`, `12`, `21`, `22`, `07`, `07b`, Detect ghi chú (`01`, `02`, `03b`, `03c`, M2T–M7T, `25`, `36`, `36b`, `34`, `36f`, `05`, `13`, `17`, `24`, `23`), độ dài ghi chú, `01b` | nhẹ | sửa; ghi chú `L07-21` giữ một câu nối "$\Pi_D$ trong hình…" |
| RL 1 | ví dụ phân kỳ | tb | sửa theo phương án (a) (quyết định điều phối viên); phương án (b) (biến thể Q-learning với $x(s_2,c)=0$) ghi làm đề nghị bài tập |
| RL 2 | toàn deck | tb | sửa: function approximation, feature (`L07-01c`), temporal difference, full gradient (`L07-03`), value error (`L07-07b`), stationary distribution (`L07-01b`, nơi $d_\pi$ xuất hiện lần đầu, thay vì `L07-22`), projected Bellman operator (`L07-23`), behavior/target policy (`L07-31b`), irreducible/aperiodic (`L07-24`); bảng thuật ngữ outline cập nhật |
| RL 3 | `L07-34`, `36b` | nhẹ | sửa |
| RL 4, 6, 9 | ghi chú `L07-23b`, `30`, `25` | nhẹ | sửa |
| RL 5, 7, 8, 10 | `L07-01`, `18`, `01b`, `33`/`34` | nhẹ | sửa (RL 8 đưa lên mặt trang thay vì ghi chú) |
| RL 11 | thời lượng | nhẹ | sửa khác: khối 30 phút = chữa bài 22 phút + trình diễn notebook 8 phút; `L07-33`/`33b` 2 phút |
| RL 12, 13 | hình | nhẹ | sửa |
| SV 1 | `L07-32b` | tb | sửa: hình mới một ô chữ lớn, dòng $\rho$; tách `L07-32c` vì một trang tràn 140 px |
| SV 2 | `L07-35b`/`10b` | tb | sửa ("Lưu ý:" ở `L07-10b`) |
| SV 3 | `L07-24`, `01b` | tb | sửa |
| SV 4 | `L07-27`, `30` | tb | sửa: dòng "Nhãn cạnh: hành động, phần thưởng"; không đổi nhãn SVG (xem dưới) |
| SV 5 | `L07-11` | tb | sửa |
| SV nhẹ | `L07-09`, `18`, KaTeX chữ Việt (`12`, `14`, `19`, `31b`, `X03`), ngắt dòng (`36b`, `36c`, `16`, `04`, `27`, `31`, `14`, `31d`), `26`, `03b`, `31c`, ghi chú > 150 | nhẹ | sửa; ngắt dòng xử lý bằng nhóm `{…}` trong KaTeX, không thêm CSS |
| SV nhẹ | `p.strand-keys` 0,72em | nhẹ | từ chối trong phạm vi deck: CSS dùng chung; chuyển điều phối viên |

### Từ chối hoặc làm khác

- `d_{\text{trái}}` trong KaTeX giữ nguyên: ký hiệu của ghi chú (15 chỗ); "á" thuộc Latin-1, KaTeX không cảnh báo (console 0 cảnh báo ở hai cỡ). Mọi chữ Việt khác trong `\text{}` đã đưa ra ngoài.
- Nhãn cạnh "0 · 1000" trong `five-state-features.svg`, `chain-strip-dc.svg` không đổi: đổi sang dấu phẩy dễ đọc thành số thập phân ($0{,}1000$); thay bằng chú giải trên mặt trang.
- Hàng "Mạng nơ-ron" của `L07-34` chuyển vào ghi chú diễn giả: bảng năm hàng chạm đáy khung ở 16:9; Bài 08 đã có ở dòng nối của `L07-36f`.
- `L07-24c` giữ trong 120 phút như lời giải mẫu (2,5 phút) thay vì chuyển vào khối 30 phút (SV), vì cụm Bellman chiếu cần một bài có lời giải trên mặt trang.
- `L07-01b` tách thành `L07-01b` + `L07-01c` (cùng tiêu đề "Tiên quyết và quy ước"): một trang không chứa đủ nhắc lại và ký hiệu trong 6 dòng.

### Đề nghị sửa ghi chú (sau giai đoạn II)

| vị trí trong ghi chú | nội dung sửa | nguồn |
|---|---|---|
| dòng 99, 113 (Ví dụ 07.1) | "sáu biến liên tục và trạng thái chạm đất (3 mức)", $9\,216=3\cdot4^5\cdot3$ | TOAN 4, điều phối viên |
| dòng 1057 (bảng Nhận xét 07.30) | "lệch" → "chệch" | PB 6 |
| §5.2 câu mở, Ví dụ 07.15, dòng 1461 (Bài tập 07.14 (c)), 1484 (Nhận xét 07.40, hàng Q-learning), 1519, 1554, 1570 | Mệnh đề 07.37 là ví dụ TD(0) dự đoán khác chính sách; viết "Q-learning có cùng ba yếu tố; phản ví dụ tương tự (Sutton và Barto, 2018, §11.2)" thay cho "Q-learning có ví dụ phân kỳ" | TOAN 2, RL 1, MACH 2 |
| Ví dụ 07.11 (dòng 927–941) | thêm câu: chuỗi không kết thúc, $w_{\mathrm{MC}}=\arg\min J_{d_\pi}$ là đích Monte Carlo hướng tới nếu có lợi tức đầy đủ | RL 4 |
| bảng tiên quyết, Định lý 07.29 | "tối giản (irreducible), không tuần hoàn (aperiodic)" ở lần dùng đầu | SV |
| lời giải Bài tập 07.11 (§4.3) | thêm "Diễn giải": cùng chuyển $(\mathrm D,0,-1,\mathrm C)$, mục tiêu Monte Carlo $998$ đẩy $\hat q(\mathrm D,0)$ lên $1\,097{,}5$, mục tiêu Sarsa $1$ kéo xuống $-1{,}4$ | MACH 3 |
| dòng 870 (alt hình `projected-bellman.svg`) | "Π T_π(Φw)" → "Π_D T_π(Φw)" cho khớp nhãn hình mới | biên tập viên |

Chỗ lệch tạm thời deck–ghi chú: `L07-04` (3 mức chạm đất), `L07-19b`/`L07-25` ("chệch"), `L07-32b`/`32c`/`34`/`36b`/`33b` (ví dụ phân kỳ gọi là TD khác chính sách) đi trước ghi chú.

### Số dự kiến cho `exercises.md` (giai đoạn III)

Bộ đếm Bài tập dùng chung với ghi chú (07.1–07.19 đã dùng). Dự kiến: 07.20 phân loại $\alpha_n=1/n$, $1/\sqrt n$, $0{,}01$, $1/n^2$ theo hai điều kiện Robbins–Monro (07.6(b) cũ); 07.21 từ $b-Aw=0$ suy ra $\Phi w=\Pi_DT_\pi(\Phi w)$ (07.8(a) cũ); 07.22 biến thể Q-learning của ví dụ hai trạng thái với $x(s_2,c)=0$, hành vi luôn chọn $c$, cho $w_n=1{,}08^n$ (RL 1 phương án b). Trên deck chỉ ghi "Tệp bài tập: chưa có".

### Đề nghị cho `lecture-slide.css`

- `p.strand-keys` 0,72em, dưới 0,75em (SV); áp cho mọi deck.

### Số liệu đã tính lại (vòng biên tập)

$9\,216=3\cdot4^5\cdot3$, $3\cdot4^5=3\,072$; Bài tập 07.13: mẫu 1 $y=-1+\max(2;0)=1$, $\delta=-2$; mẫu 3 $\hat q(\mathrm D,1,w_2)=-0{,}6-0{,}6-1{,}4=-2{,}6$, $\delta=12{,}6$, $w_3=(-0{,}2;0{,}6;-1{,}4)+2{,}52\cdot(3;-1;1)=(7{,}36;-1{,}92;1{,}12)$, $\hat q(\mathrm D,\cdot,w_3)=(21{,}28;25{,}12)$, hiệu $3{,}84=-2[w_3]_2$; Sarsa hiệu $4{,}128$ nên cả hai tham lam chọn đi phải tại $\mathrm D$. Ví dụ 07.11: $\bar v=\tfrac12+0{,}9\bar v\Rightarrow\bar v=5$; $\gamma P_\pi\Phi=(1{,}35;1{,}35)$. Ví dụ 07.15: $\delta=0+0{,}9\cdot2w-w=0{,}8w$; $1{,}08^{30}\approx10{,}06$; với $\gamma\le\tfrac12$ hệ số $\le1$. $X02$: $3+1{,}1\cdot995=1\,097{,}5$.

### Mật độ

`density2.py` (âm tiết, bỏ token chỉ gồm dấu câu): 12 trang gắn cờ, đều có ngoại lệ ở `storyboard.md` (`L07-01` luận đề, `L07-03`, `03b`, `03c`, `25`, `34`, `36d`, `36f`, bốn dòng dẫn trang tiêu đề mạch 21–24 âm tiết). `density.py` gắn thêm 6 trang (`L07-11`, `X01`, `20b`, `24b`, `X03b`, `31b`) chỉ vì token dấu câu hoặc dòng 21–23 token; theo âm tiết đều ≤ 60 và ≤ 20/dòng. Không trang nội dung nào trên 60 âm tiết. Ghi chú diễn giả: 74/74 trang trong 40–150 âm tiết.

### Tự kiểm `no-ai-slop` (Edit) theo `eval.md`

Phạm vi: mặt trang và ghi chú của mọi trang đã sửa. Đạt: không thêm nhận định không nguồn (câu mới về quan sát Lunar Lander không Markov theo notebook, dòng 963; phản ví dụ Q-learning dẫn Sutton và Barto §11.2); ghi chú trang tiêu đề mạch mở bằng đối tượng hoặc kết quả kế thừa, cấu trúc câu khác nhau giữa sáu mạch; bỏ câu dẫn rỗng ("Mỗi giả thiết có vai trò riêng."), câu lặp nguồn, câu mở "Bài tập kiểm tra năng lực…", chỉ đường "ví dụ kế tiếp", "thuộc mạch sau", tài liệu hay bảng làm chủ ngữ; "Phần" → "mạch". Không câu hỏi tu từ; "Vì sao" chỉ trong câu hỏi tự kiểm tra có nhãn. Nhãn trong danh sách cho phép, cộng "Nguồn:" bắt buộc và "Ý tưởng (…)" không in đậm ở bước 4 hai chứng minh. Không dùng điểm của bộ phát hiện AI.

### Kiểm tra

- Server `reloadserver` cổng 8799 (cwd gốc kho), Playwright Chromium; yêu cầu thăm dò tải lại được trả 200 rỗng để không làm trang tải lại giữa chừng.
- `deck_check.py` (bản đổi cổng 8799), 1600×900 và 390×844: 74 trang, 0 lỗi hoặc cảnh báo console (kể cả KaTeX), 0 `.katex-error`, 0 yêu cầu ngoài localhost, 0 yêu cầu lỗi, không cuộn ngang, số trang tiêu đề mạch 2.–7. khớp `#/2`…`#/7`. Cờ "overflow" của script này đếm cả phần tử con của KaTeX (đã biết là giả, báo cáo SV).
- Script đo riêng (khung 1280×720, bỏ ghi chú và `.katex-mathml`): không trang nào tràn đáy hoặc phải; `L07-36c` cách đáy 11 px, `L07-27` 24 px (đã xem ảnh, không chồng chân trang).
- Đã tự xem ảnh 1600×900 của các trang đổi: `L07-01b`, `01c`, `10`, `11`, `14`, `19b`, `20b`, `21`, `23b`, `27`, `31b`, `31d`, `32b`, `32c`, `34`, `36b`, `36c`, `36d`. Ảnh ở scratchpad phiên, `d07e/shots/`.
- `git diff --check` sạch.

## Rà lại vòng 2 và sửa (giai đoạn II), 2026-10-14

### Tác tử

| vai | loại | mô hình | mức | ghi tệp |
|---|---|---|---|---|
| Rà lại toán và thuật toán (TOAN, `deckrecheck-07-TOAN.md`) | `general-purpose` (theo brief; bằng chứng lời gọi công cụ do điều phối viên ghi) | claude-opus-5-5 | high | không |
| Rà lại kết nối và mạch (MACH, `deckrecheck-07-MACH.md`) | như trên | claude-opus-5-5 | high | không |
| Biên tập viên (cùng tác tử vòng trước) | như trên | claude-opus-5-5 | high | deck, `outline.md`, `storyboard.md`, mục này |

Kết quả rà lại: 0 chặn, 0 nghiêm trọng; trung bình 2 (MACH R1, R2), nhẹ TOAN 10, MACH 9.

### Phát hiện và trạng thái

| mã | trang | mức | trạng thái |
|---|---|---|---|
| MACH R1 = TOAN 3 | `L07-32b`, `L07-33` | tb | sửa: "Tỉ số lấy mẫu quan trọng (importance sampling) $\rho=\pi/\pi_b$ (Bài 06): $1$ trên $s_1\to s_2$; $0$ tại $s_2$ vì hành vi chọn hành động đích không chọn; chỉ $s_1\to s_2$ được cập nhật", tách hai dòng cho trần 20 âm tiết/dòng (55 âm tiết); bỏ "(importance sampling)" ở `L07-33` |
| MACH R2 | `L07-31d` | tb | sửa: tách `L07-31d` (đề) và `L07-31e` (lời giải, fragment), mỗi trang 1 phút; storyboard, outline 75 trang, 69 trang trong 120 phút |
| TOAN 1 | `L07-23b`, `L07-24c` | nhẹ | sửa: $\bar v=\tfrac12(v_1+v_2)$ ở dòng dữ kiện `L07-23b` (đặt trong `aligned` làm tràn phải 326 px) và đầu lời giải `L07-24c` |
| TOAN 2 | ghi chú `L07-36d` | nhẹ | sửa: "dòng 2 và 3" |
| TOAN 4 | `L07-01b` | nhẹ | sửa: "$\pi$ cố định, $\mathcal S$ hữu hạn" |
| TOAN 5 | `L07-10b` | nhẹ | sửa: "mỗi cột của khối $\phi$ là tổng theo $a$ các cột tương ứng của khối Kronecker" |
| TOAN 6 | `L07-25` | nhẹ | sửa: "nói chung chệch (Mệnh đề 07.20)" (trang chưa có số hiệu khác) |
| TOAN 7 | `L07-36b` | nhẹ | sửa: "$\mathcal S$ hữu hạn; $S_t\sim d_\pi$, chuyển theo $\pi$; $w$ cố định" |
| TOAN 8 | ghi chú `L07-35` | nhẹ | sửa: thêm $\gamma=0{,}9$, phần thưởng bị chặn, cột của $\Phi$ độc lập |
| TOAN 9 | `L07-32c`, `L07-36b` | nhẹ | sửa: "$\lvert w_n\rvert\to\infty$ khi $w_0\ne0$" |
| TOAN 10 = MACH N5 | `L07-34` | nhẹ | sửa: "có thể phân kỳ, không bảo đảm chung; phản ví dụ: TD khác chính sách (§11.2)" |
| MACH N1 | `L07-01b` | nhẹ | sửa: "quá trình quyết định Markov (MDP) hữu hạn" |
| MACH N2 | `L07-12` và các trang sau | nhẹ | sửa: lần đầu "mục tiêu TD (còn gọi là mục tiêu một bước)" ở `L07-12`, sau đó chỉ "mục tiêu TD"; câu "Diễn giải:" viết gọn để không chạm đáy |
| MACH N3 | `L07-32c` | nhẹ | sửa: "Q-learning cũng có xấp xỉ hàm, mục tiêu bootstrap và dữ liệu khác chính sách." rồi dòng nguồn phản ví dụ |
| MACH N4 | `L07-03`, `L07-03c`, `L07-02` | nhẹ | sửa: "theo chính sách (on-policy)" ở `L07-03c`; "(projected Bellman fixed point)" ở mục tiêu 4 của `L07-03`; bỏ "(on-policy)" lặp ở `L07-02`; `L07-03` rút hai chữ để giữ 80 |
| MACH N6 | `L07-01b` | nhẹ | sửa: nhắc lại $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ |
| MACH N7 | storyboard | nhẹ | sửa: dòng K10 trong "Ghi chú về bước" |
| MACH N8 | storyboard | nhẹ | sửa: bỏ phương án chuyển vào khối 30 phút; khi thiếu giờ `L07-31d`/`31e` thành bài tự làm |
| MACH N9 | ghi chú `L07-19b` | nhẹ | sửa: "phương sai thường nhỏ hơn" |

Đề nghị sửa ghi chú bổ sung (MACH): thêm "(còn gọi là mục tiêu TD)" vào §3.1 cho cùng cặp tên với deck.

### Kiểm tra

- `density2.py` (âm tiết): cờ chỉ ở 12 trang đã có ngoại lệ trong storyboard; `L07-03` 80, `L07-34` 75, `L07-25` 51. `density.py` gắn thêm 8 trang chỉ vì token dấu câu (danh sách trong storyboard). Ghi chú diễn giả 75/75 trang trong 40–150 âm tiết.
- `deck_check.py` (cổng 8799), 1600×900 và 390×844: 75 trang, 0 lỗi hay cảnh báo console, 0 `.katex-error`, 0 yêu cầu ngoài, 0 yêu cầu lỗi, không cuộn ngang, sáu trang tiêu đề mạch đúng số.
- Script đo khung riêng: không trang nào tràn; sát đáy nhất `L07-36c` 11 px, `L07-27` 24 px.
- Đã xem ảnh 1600×900: `L07-12`, `23b`, `31d`, `31e`, `32b`, `32c`, `34`, `36b`.
- `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-14, giai đoạn II, deck)

- Tác tử: tác tử soạn kiêm biên tập (general-purpose, claude-opus-5-5, high) hai vòng, bị dừng một lần theo yêu cầu người dùng và nối lại sau khi rà trạng thái đĩa; rà lại toán và rà lại mạch (general-purpose, claude-opus-5-5, high, chỉ đọc); điều phối viên Claude Fable 5.1 (medium).
- Kiểm độc lập sau vòng 2: `density.py` chỉ gắn cờ các trang có ngoại lệ hoặc chỉ do token dấu câu, đều liệt kê trong `storyboard.md`; Playwright 1600×900 và 390×844: 75 trang, 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang, 6 trang tiêu đề mạch; ảnh L07-31d, 31e, 32b xem trực tiếp; bài tập ba cập nhật Q-learning tính lại đúng; `git diff --check` sạch. Ký hiệu `d_{\text{trái}}` giữ theo ghi chú (không sinh cảnh báo KaTeX), ghi nhận là ngoại lệ của quyết định 1 trong brief biên tập.
- Quyết định: **chấp nhận**; commit `fix(lecture-07)`.

## Đợt sửa 2026-10-14 — Sửa ghi chú sau giai đoạn II

### Tác tử

| vai | loại | mô hình | mức | ghi tệp |
|---|---|---|---|---|
| Biên tập ghi chú bài giảng (brief `brief_note_revision.md`) | `general-purpose` (bằng chứng lời gọi công cụ do điều phối viên ghi) | claude-opus-5-5 | high | `materials/lec-07/lecture-note.md`, mục này |

Danh sách việc: bảng "Đề nghị sửa ghi chú (sau giai đoạn II)", đề nghị bổ sung của MACH ở "Rà lại vòng 2 và sửa (giai đoạn II)", hai đề nghị nhỏ ở "Đề nghị sửa ghi chú" của giai đoạn II, và các sửa của `L07-01b` (TOAN 4, MACH N1, N6, RL 2) cần đồng bộ với ghi chú. Không đổi số hiệu kết quả, ví dụ, bài tập, `note-topic-id`; không sửa SVG.

### Từng đề nghị và trạng thái (số dòng theo tệp mới)

| đề nghị | trạng thái | vị trí mới và nội dung |
|---|---|---|
| Ví dụ 07.1: sáu biến liên tục và trạng thái chạm đất ($3$ mức), $9\,216=3\cdot4^5\cdot3$ (TOAN 4) | đã sửa | dòng 99: "sáu biến liên tục của Lunar Lander và số chân đang chạm đất ($3$ mức)"; dòng 113: "$3\cdot4^5=3\,072$ ô … ghép với số chân đang chạm đất ($0$, $1$ hoặc $2$, tức $3$ mức), được $9\,216=3\cdot4^5\cdot3$ ô"; dòng 121 kiểm tra $9\,216=3\,072\cdot3$. Đối chiếu notebook Bài 05: `grid_shape` thêm trục số chân $l_1+l_2\in\{0,1,2\}$, "$3\cdot4\cdot4\cdot4\cdot4\cdot4\cdot3=9216$" |
| Nhận xét 07.30: "lệch" → "chệch" (PB 6) | đã sửa | dòng 1057: "nói chung chệch (Mệnh đề 07.20)", trùng chữ của `L07-25` |
| §5.2, Ví dụ 07.15, Bài tập 07.14 (c), Nhận xét 07.40, các dòng 1519, 1554, 1570 cũ: Mệnh đề 07.37 là ví dụ TD(0) dự đoán khác chính sách; Q-learning có cùng ba yếu tố và phản ví dụ tương tự (Sutton và Barto, 2018, §11.2) (TOAN 2, RL 1, MACH 2) | đã sửa | dòng 1378 (câu mở §5.2: ví dụ dùng TD(0) dự đoán khác chính sách; Q-learning có cùng ba yếu tố, Sutton và Barto §11.2 dẫn phản ví dụ tương tự); dòng 1380 tiêu đề "Ví dụ 07.15 (TD(0) khác chính sách trên hai trạng thái, tham số tăng không chặn)", số hiệu giữ; dòng 1396 thêm "Quy tắc ở đây là TD(0) dự đoán, không có phép cực đại như mục tiêu Q-learning."; dòng 1408 Phạm vi Mệnh đề 07.37 "của TD(0) dự đoán khác chính sách"; dòng 1463 (Bài tập 07.14 (c)); dòng 1469 (đoạn kết §5, kéo theo: "trên một ví dụ TD(0) khác chính sách"); dòng 1486 (Nhận xét 07.40, hàng Q-learning: "phản ví dụ: TD(0) khác chính sách cùng ba yếu tố (Mệnh đề 07.37), phản ví dụ tương tự cho Q-learning (Sutton và Barto, 2018, §11.2)"); dòng 1521 (đoạn kết §6); dòng 1556 (Tình huống 07.2, Áp dụng); dòng 1572 (Tóm tắt chương). Nhận xét 07.39 giữ: câu nói về lớp phương pháp đủ ba yếu tố, đã đúng |
| Ví dụ 07.11: chuỗi không kết thúc, $w_{\mathrm{MC}}=\arg\min J_{d_\pi}$ là đích Monte Carlo hướng tới nếu có lợi tức đầy đủ (RL 4) | đã sửa | dòng 930 (Yêu cầu: $w_{\mathrm{MC}}=\arg\min_wJ_{d_\pi}(w)$); dòng 939 (Diễn giải: "Chuỗi không kết thúc nên không quan sát được lợi tức đầy đủ nào; $w_{\mathrm{MC}}$ là điểm mà Monte Carlo gradient hướng tới nếu có lợi tức đầy đủ với $S\sim d_\pi$ (Định lý 07.17 với $\mu=d_\pi$)") |
| Bảng tiên quyết, Định lý 07.29: "tối giản (irreducible), không tuần hoàn (aperiodic)" ở lần dùng đầu (SV) | đã sửa, làm khác ở Định lý 07.29 | dòng 23 (lần dùng đầu): "tối giản (irreducible)", "không tuần hoàn (aperiodic)". Dòng 1001 (Định lý 07.29, giả thiết 2) không lặp tên tiếng Anh vì quy tắc "tên tiếng Anh ở lần dùng đầu của tài liệu"; thêm "(theo nghĩa ở phần Kiến thức tiên quyết)" để người đọc nhảy thẳng vào định lý tìm được định nghĩa |
| Lời giải Bài tập 07.11: Diễn giải so mục tiêu Monte Carlo $998$ với mục tiêu Sarsa $1$ (MACH 3) | đã sửa | dòng 1257: cùng chuyển $(\mathrm D,0,-1,\mathrm C)$ và cùng $w_0$; Monte Carlo ($\alpha=0{,}1$) đẩy $\hat q(\mathrm D,0)$ từ $3$ lên $3+1{,}1\cdot995=1\,097{,}5$; Sarsa ($\alpha=0{,}2$) kéo xuống $3+2{,}2\cdot(-2)=-1{,}4$; mục tiêu bootstrap chưa mang thông tin về phần thưởng $1\,000$. Ghi rõ hai bước học khác nhau vì Bài tập 07.10 dùng $0{,}1$, Bài tập 07.11 dùng $0{,}2$ |
| Alt hình `projected-bellman.svg`: "Π T_π(Φw)" → "Π_D T_π(Φw)" (biên tập viên) | đã sửa | dòng 870; khớp nhãn "ΠD Tπ(Φw)" của SVG đã commit |
| §3.1 "(còn gọi là mục tiêu TD)" cho cùng cặp tên với deck (MACH, rà lại vòng 2) | đã sửa, làm khác về vị trí | Deck `L07-12` dùng "mục tiêu TD (còn gọi là mục tiêu một bước)". Lần dùng đầu trong ghi chú là dòng 480 (Ví dụ 07.7), nên cặp tên đặt ở đó theo đúng thứ tự của deck; tiêu đề §3.1 (dòng 742) đổi thành "Mục tiêu TD và cập nhật bán gradient" để sau đó chỉ dùng tên chính; dòng 744 thêm "mục tiêu nhận được là mục tiêu TD của Ví dụ 07.7". Đặt "mục tiêu một bước (còn gọi là mục tiêu TD)" ở §3.1 sẽ đảo thứ tự với deck và đến sau lần dùng đầu |
| `L07-01b` (TOAN 4, MACH N1, MACH N6, RL 2): "$\pi$ cố định, $\mathcal S$ hữu hạn", "phân phối dừng (stationary distribution)", MDP hữu hạn, nhắc lại $q_\pi$ | đã sửa phần thiếu | dòng 23: "Với $\pi$ cố định, chuỗi trạng thái …"; "Khi $\mathcal S$ hữu hạn, chuỗi tối giản có phân phối dừng (stationary distribution) duy nhất $d_\pi$". MDP hữu hạn (dòng 28) và $q_\pi$ (dòng 21) đã có, không đổi |
| Kéo theo: viết đầy đủ TD | đã sửa | dòng 24: "TD(0) là phương pháp sai phân thời gian (temporal difference, TD) một bước", vì tiêu đề §3.1 nay dùng "mục tiêu TD" và chữ viết tắt chưa được giải nghĩa trong ghi chú; cùng cách gọi với `L07-03` |
| `two-state-features.svg`: thay nhãn "Ví dụ 07.11/07.15" bằng "(a)/(b)" (giai đoạn II) | không cần sửa | SVG đã commit mang nhãn "(a) Theo chính sách", "(b) Khác chính sách"; đoạn văn sau hình đọc "Bảng trái … Ví dụ 07.11. Bảng phải … Ví dụ 07.15", vẫn đúng |
| `chapter-map.svg` đánh "Mục 1–6" (giai đoạn II) | không sửa | chỉ ghi chú dùng hình này, và ghi chú đánh mục 1–6; đề nghị chỉ áp dụng nếu deck dùng hình |

### Số liệu đã tính lại

$3\cdot4^5=3\,072$, $3\,072\cdot3=9\,216$, $9\,216-1\,896=7\,320$, $1\,896/9\,216\approx0{,}206$; Bài tập 07.10 lần 1: $3+0{,}1\cdot995\cdot11=3+1{,}1\cdot995=1\,097{,}5$ ($\lVert x(\mathrm D,0)\rVert^2=11$); Bài tập 07.11 mẫu 1: mục tiêu $-1+\hat q(\mathrm C,0,w_0)=-1+2=1$, $\delta=-2$, $3+0{,}2\cdot11\cdot(-2)=-1{,}4$, khớp $\hat q(\mathrm D,0,w_1)=-1{,}4$ của Ví dụ 07.13. Không số nào khác thay đổi.

### Độ dài

Số token khoảng trắng tăng từ $20\,196$ lên $20\,569$ (đã ở trên mốc thường gặp $20\,000$ trước đợt sửa). Phần tăng chủ yếu là câu dẫn nguồn phản ví dụ Q-learning ở bảy vị trí; mỗi vị trí nằm trong một khối đọc độc lập (lời giải, bảng phạm vi, đoạn kết mục, tình huống, tóm tắt) nên giữ, đã rút gọn bốn câu sau lần viết đầu.

### Tự kiểm `no-ai-slop` (Edit) theo `eval.md`

Phạm vi: mọi câu thêm hoặc sửa ở trên. Đạt: không thêm nhận định không nguồn (phản ví dụ Q-learning dẫn Sutton và Barto, 2018, §11.2; phân tích $9\,216$ ô đối chiếu notebook Bài 05); không câu hỏi tu từ, không "hãy", tài liệu không làm chủ ngữ; một tên cho một khái niệm ("mục tiêu TD" sau lần dùng đầu, "phản ví dụ tương tự" giữ nguyên chữ ở mọi vị trí thay vì đổi từ đồng nghĩa); bỏ câu thừa "ví dụ không phải một lần chạy Q-learning" ở bản nháp. Không dùng điểm của bộ phát hiện AI.

### Kiểm tra

- `note_check.py`: 41 kết quả đánh số liên tục (07.1–07.41), 16 ví dụ, 19 bài tập, không trùng, không khoảng trống; 0 dấu `\(`/`\[`.
- `check_note.py 07 lecture-07-xap-xi-ham.html` (viewer cổng 8766, cwd gốc kho), 1600×900 và 390×844: 0 `.katex-error`, 132 khối `:::` nhận diện, 0 lỗi console, 0 yêu cầu ngoài hoặc lỗi, không cuộn ngang.
- `git diff --check` sạch. Không commit.

### Rà lại sau đợt sửa và sửa bổ sung

Tác tử rà lại: rà lại toán và nhất quán (`noterecheck-07.md`), `general-purpose`, claude-opus-5-5, high, chỉ đọc. Kết quả: 0 chặn, 0 nghiêm trọng, 1 trung bình, 6 nhẹ. Đối chiếu sách: câu duy nhất về Q-learning ở §11.2 là "counterexamples similar to Baird's showing divergence for Q-learning" (tr. 263); Bài tập 11.3 (tr. 264) áp Q-learning vào phản ví dụ Baird. Biên tập viên: cùng tác tử của đợt sửa (general-purpose, claude-opus-5-5, high).

| mức | vị trí | vấn đề | trạng thái |
|---|---|---|---|
| trung bình | dòng 1521 (đoạn kết §6) | ghi "tương tự ví dụ TD(0) của Mệnh đề 07.37", sách so với phản ví dụ của Baird | đã sửa: "Q-learning có phản ví dụ phân kỳ tương tự phản ví dụ của Baird (Sutton và Barto, 2018, §11.2, tr. 263)" |
| nhẹ | dòng 1378 (mở §5.2) | thiếu trang; "dẫn các phản ví dụ" nói quá; "tương tự" dễ hiểu là tương tự ví dụ $w\to2w$ | đã sửa: "theo Sutton và Barto (2018, §11.2, tr. 263), Q-learning có phản ví dụ phân kỳ tương tự phản ví dụ bảy trạng thái của Baird" |
| nhẹ | dòng 1463, 1486, 1556, 1572 | thiếu trang; đối tượng của "tương tự" không rõ | đã sửa: mỗi chỗ ghi "tương tự phản ví dụ của Baird (Sutton và Barto, 2018, §11.2, tr. 263)" |
| nhẹ | dòng 1469 (đoạn kết §5) | cụm "trên một ví dụ TD(0) khác chính sách" lặp câu mở §5.2 và Bài tập 07.14 (c) | đã sửa: bỏ cụm, trở về câu trước đợt sửa (vẫn đúng: Mệnh đề 07.37 cho thấy tham số có thể tăng không chặn khi đủ bộ ba bất ổn) |
| nhẹ | dòng 937 (Ví dụ 07.11) | $J_\mu$ ở dòng Tính trong khi Yêu cầu viết $J_{d_\pi}$ | đã sửa: $2J_{d_\pi}(w_{\mathrm{MC}})$, $2J_{d_\pi}(w_{\mathrm{TD}})$ |
| nhẹ | dòng 1257 (Bài tập 07.11, Diễn giải) | "cuối chuỗi" không rõ đầu nào; dự đoán là của cặp $(\mathrm C,0)$ | đã sửa: "dự đoán hiện tại tại $(\mathrm C,0)$ … phần thưởng $1\,000$ khi vào $\mathrm A$" |
| nhẹ | dòng 3 và 24 | TD được giải nghĩa ở dòng 24, sau lần dùng đầu ở dòng 3 | đã sửa: dòng 3 "phương pháp sai phân thời gian (temporal difference, TD) TD(0)"; bỏ câu thêm ở dòng 24 |
| nhẹ | toàn chương | $20\,569$ từ, trên mốc thường $20\,000$ | ghi nhận; sau sửa bổ sung $20\,598$ (thêm số trang và tên Baird ở sáu chỗ, bỏ một cụm ở dòng 1469); quyết định thuộc điều phối viên |

Kiểm tra lại: `note_check.py` 41/16/19 số hiệu liên tục, không trùng, 0 `\(`/`\[`; `check_note.py 07 lecture-07-xap-xi-ham.html` (cổng 8766), 1600×900 và 390×844: 0 `.katex-error`, 132 khối, 0 lỗi console, 0 yêu cầu ngoài hoặc lỗi, không cuộn ngang; `git diff --check` sạch. `no-ai-slop` (Edit): các câu sửa giữ một cách gọi ("phản ví dụ của Baird"), có nguồn và số trang, không câu hỏi tu từ, tài liệu không làm chủ ngữ. Không commit.

### Quyết định của điều phối viên (2026-10-14, sửa ghi chú sau giai đoạn II)

- Kiểm độc lập: `note_check.py` sạch; viewer cổng 8766 ở 1600×900 và 390×844: 0 lỗi KaTeX, 132 khối, 0 lỗi console, không tải ngoài; `git diff --check` sạch. Rà lại toán (Opus 5.5 high, chỉ đọc, đối chiếu Sutton–Barto §11.2 tr. 260–264): 1 trung bình, 6 nhẹ, đã sửa.
- Quyết định: **chấp nhận**; commit `fix(materials-07)`.

## Đợt sửa 2026-10-12 — Giai đoạn III: bài tập

### Tác tử

| vai | loại | mô hình | mức | ghi tệp |
|---|---|---|---|---|
| Soạn bài tập (brief `brief_exercises_writer.md`, kể cả mục "Bổ sung 2026-10-14") | `general-purpose` (bằng chứng lời gọi công cụ do điều phối viên ghi) | claude-opus-5-5 | high | `materials/lec-07/exercises.md` (tệp mới), mục này |

Đầu vào: ghi chú và deck ở HEAD (`5a05404`), `quyet-dinh-chuan-2026-10-12.md`, kế hoạch C và D của `revision-plan-2026-10-12.md`, mục "Số dự kiến cho `exercises.md` (giai đoạn III)" ở trên, phiếu Bài tập tuần 7 (hw07, bài 1–8), hai notebook Bài 07, mẫu `materials/_templates/exercises.md`, sản phẩm mẫu math-4-AI lec-07 (chỉ cách trình bày). Không sửa ghi chú, deck, outline, storyboard, index, notebook. Không tạo SVG mới. Không commit.

### Danh sách bài

Theo quyết định chung 2026-10-14 trong brief: tệp chép các bài tập thân chương có trang "Bài tập: …" trên deck (giữ số hiệu, phát biểu lại đủ dữ kiện, kết quả giống deck) và thêm bài mới nối tiếp bộ đếm (07.19 là bài cuối của ghi chú). Bài thân chương không có trang deck (07.1, 07.2, 07.4, 07.6, 07.9, 07.12) chỉ ghi trong bảng `Mạch | Mở phần | Bài tập` dạng "ghi chú: 07.k" có liên kết tới ghi chú. Không chép "Bài tập củng cố" (07.15–07.19).

| số hiệu | mức | mạch | nguồn | mục tiêu học tập của ghi chú | trùng deck (`#/h/v`, kiểm bằng Reveal) |
|---|---|---|---|---|---|
| 07.20 | nhận biết | 3 | mở rộng Bài tập 07.6 (hw07 bài 6); danh sách 07.6(b) cũ chuyển sang tệp | 6 | không |
| 07.23 | nhận biết | 2 | hw07 bài 1; Ví dụ 07.1, notebook Lunar Lander mục 6, Flappy Bird $d=771$ | 1 | không |
| 07.3 | tính toán | 2 | ghi chú 07.3 | 1 | `L07-11b` `#/2/12` (đề và lời giải cùng trang) |
| 07.5 | tính toán, chứng minh | 3 | hw07 bài 4; ghi chú 07.5 | 3 | `X01` `#/3/9`, `X01b` `#/3/10` |
| 07.7 | tính toán | 4 | ghi chú 07.7 | 2, 3 | `L07-20c` `#/4/7` (cùng trang) |
| 07.8 | tính toán | 4 | hw07 bài 5 (câu a); ghi chú 07.8 | 4 | câu (b) trùng `L07-24c` `#/4/14` (cùng trang) |
| 07.10 | tính toán | 5 | hw07 bài 7; ghi chú 07.10 | 2 | `X02` `#/5/7`, `X02b` `#/5/8` |
| 07.11 | tính toán | 5 | hw07 bài 8; ghi chú 07.11 | 2 | `X03` `#/5/9`, `X03b` `#/5/10` |
| 07.13 | tính toán | 6 | ghi chú 07.13 (dữ kiện hw07 bài 8, mục tiêu Q-learning) | 2, 5 | `L07-31d` `#/6/5`, `L07-31e` `#/6/6` |
| 07.21 | chứng minh, tính toán | 4 | hw07 bài 5; 07.8(a) cũ chuyển sang tệp; dữ kiện câu (c) của Ví dụ 07.11 | 4 | không |
| 07.14 | vận dụng | 6 | hw07 bài 3; ghi chú 07.14 | 5 | `L07-33` `#/6/10`, `L07-33b` `#/6/11` |
| 07.22 | vận dụng | 6 | biến thể Q-learning của ví dụ $w\to2w$ (Sutton và Barto, 2018, §11.2, tr. 260), phương án (b) của RL 1 | 5, 6 | không (liên quan `L07-32b` `#/6/7`) |
| 07.24 | vận dụng [Lập trình] | 3, 4 | notebook Lunar Lander mục 6–8, gợi mở 5 của mục 16 | 4, 6 | không |
| 07.25 | vận dụng [Lập trình] | 5, 6 | notebook Flappy Bird mục 4–6, 10, bảng `TUNE` | 5, 6 | không |

Mỗi mức có ít nhất hai bài (2, 8, 4). Mạch 2–6 đều có bài; sáu mục tiêu học tập của ghi chú đều có bài. Phiếu hw07: bài 1, 3, 4, 5, 7, 8 có trong tệp; bài 2 và 6 là Bài tập 07.9, 07.6 của ghi chú (bảng dẫn tới ghi chú). Liên kết `#/N/1` tới sáu trang tiêu đề mạch và `#/1/1` kiểm bằng Playwright (cổng 8799): đúng `L07-M2T` … `L07-M7T`, `L07-01`.

### Sai lệch so với kế hoạch C và lý do

- Kế hoạch C chép 07.1 và 07.6; theo quyết định chung 2026-10-14 hai bài này không có trang deck nên chỉ ghi "ghi chú: 07.k" trong bảng.
- Số hiệu cũ của kế hoạch C ("07.13" bộ ba bất ổn) nay là 07.14; thêm 07.13 (ba cập nhật Q-learning), bài đã chuyển vào §5.1 và có trang `L07-31d`/`31e`.
- 07.20–07.22 theo "Số dự kiến cho `exercises.md`" của review-log, không theo bảng C: 07.20 là phân loại bốn dãy bước học (thêm câu (c) tổng bước hữu hạn, $w_n\to5$); 07.21 là hw07 bài 5 đầy đủ (câu a, b) cộng kiểm số bằng ma trận $\Pi_D$; 07.22 là biến thể Q-learning ($x(s_2,\mathrm{ra})=0$, hành vi luôn chọn $\mathrm{ra}$, $w_n=1{,}08^n$). Bài C cũ "miền $(\alpha,\gamma)$ gây phân kỳ, cập nhật theo $d_\pi$ thì ổn định" gộp vào 07.22 câu (b), (e), (f). Hai bài [Lập trình] của C đánh số 07.24, 07.25.
- Thêm 07.23 (hw07 bài 1): bài 1 chưa có trong ghi chú; cần thêm một bài nhận biết sau khi 07.1, 07.6 không chép.
- 07.24: bỏ câu "giải thích vì sao LSTD có $J$ lớn hơn" của C vì trùng Bài tập 07.19(c) (bài tập củng cố); thay bằng kiểm trị riêng của $\hat A$ và đọc sai số ước lượng.
- 07.25: bỏ phần "họ `der` so với `four3`" của C vì notebook Flappy Bird (ô sau mục 6, câu hỏi về lớp chính sách của `der`) đã có câu hỏi và lời giải; tập trung vào $\lVert w\rVert$, $\max\lvert\hat q\rvert$ và quy tắc phân loại đặt trước.
- Bài trùng ghi chú: đề giữ dữ kiện và kết quả; lời giải viết lại theo khuôn tệp bài tập ("**Câu (a).**", một bước mỗi dòng, "**Kiểm tra lại.**" nêu lỗi thường gặp). 07.5 thêm vào câu (b) phép kiểm số của `X01` ($w_{n+1}=(1{,}8;-0{,}6)$); 07.10 thêm cột "sai lệch" vào bảng của `X02b`; 07.7 tách câu hỏi gộp thành các câu (a)–(c); 07.3 viết câu (c) thành yêu cầu "Xác định … hay không" để không kết bằng dấu hỏi.
- Số bài là 14, trong khoảng thường gặp 8–15.

### Số liệu đã tính lại

Script `ex07/verify.py` trong scratchpad phiên (Python thuần, phân số chính xác khi cần). 07.3: $c^*=2(1-\beta)$, $\inf J=2\beta(1-\beta)$, $\tfrac12$ và $\tfrac38$. 07.5: $(1{,}8;-0{,}6)$. 07.7: $\delta=-0{,}6$, $(-0{,}6;-1{,}2)$, $(-1{,}08;0)$, $(0{,}48;-1{,}2)$. 07.8: $v_\pi=(4{,}5;5{,}5)$, $w_{\mathrm{MC}}=3{,}1$, $A=19/40$, $b=1$, $w_{\mathrm{TD}}=40/19$, $T_\pi\Phi w_{\mathrm{TD}}=(54/19;73/19)$; lỗi mẫu $A=0{,}25$, $w=4$. 07.10: ba hàng bảng, $(1\,468{,}85;1\,087{,}04;705{,}23)$; lỗi mẫu "dùng $w_0$ cho cả ba" cho $(598{,}8;300{,}1;298{,}1)$. 07.11: $w_3=(8{,}032;-2{,}064;1{,}264)$, $(23{,}296;19{,}392;27{,}424)$. 07.13: $w_3=(7{,}36;-1{,}92;1{,}12)$, $(21{,}28;25{,}12)$. 07.20: $w_n=10n/(n+1)$ ($5$; $20/3$) và $w_n=10-5(n+2)/(n+1)$ ($2{,}5$; $10/3$; giới hạn $5$, kiểm số $10^6$ bước cho $4{,}999995$); $\sum_{j\ge2}j^{-2}\approx0{,}645$. 07.21: $A=0{,}475$, $b=\tfrac12$, $w_{\mathrm{TD}}=20/19$, $\Pi_D=\begin{bmatrix}0{,}2&0{,}4\\0{,}4&0{,}8\end{bmatrix}$, $\Pi_DT_\pi\Phi w_{\mathrm{TD}}=(20/19;40/19)$, $b-A\cdot2{,}9=-0{,}8775$. 07.22: $1{,}08$; $1{,}1664$; $1{,}08^{30}\approx10{,}06$; $w_0=-1$: $-0{,}9$, $-0{,}81$, $-0{,}0424$; bảng $Q_k=1{,}8-0{,}8\cdot0{,}9^k$ ($1{,}08$; $1{,}152$); vòng theo chính sách $1{,}08\cdot0{,}78=0{,}8424$, mười vòng $\approx0{,}180$; $A=-0{,}4$ và $0{,}7$. 07.23: $2\cdot10^{12}$ ô, $2\cdot10^{13}$ chuyển, $\approx3{,}66\cdot10^7$ lần, $1{,}6\cdot10^{13}$ byte, $1\,896/9\,216\approx0{,}206$. 07.24 (a): $\sum\alpha_n^2\le c^2(1+n_0)$. 07.25: $\sqrt{32}\approx5{,}657$, ngưỡng $17{,}68$; $15{,}1\cdot5{,}657\approx85{,}4$; $1\,895{,}1\cdot5{,}657\approx10\,720$; $\sqrt{514}\approx22{,}67$, ngưỡng $4{,}41$. Số liệu notebook đối chiếu với output đã nhúng: $J_{\mathrm{kt}}$ $2\,190{,}1$, $1\,855{,}2$, $1\,481{,}0$, $1\,612{,}8$; $\kappa$ $0{,}01$ (MC), $0{,}03$ (TD); hạng $156/156$; $0{,}5832$; bảng `TUNE` (`poly2` $1\,895{,}1$/$15{,}1$; `four3` $8{,}8$/$6{,}9$, $36{,}6$/$29{,}7$ ống); $\max\lvert\hat q\rvert=14{,}4$.

### Chỗ cần rà toán soi

- 07.24 (b): áp Định lý 07.17 cho phân phối thực nghiệm (rút có hoàn lại từ $504\,869$ cặp), với giới hạn là nghiệm phương trình chuẩn; lập luận thay $v_\pi$ bằng trung bình có điều kiện thực nghiệm.
- 07.24 (c): khẳng định "mọi trị riêng của $\hat A$ có phần thực dương thì $w_n\to\hat A^{-1}\hat b$" với mẫu độc lập và bước Robbins–Monro, dẫn "theo cùng ý tưởng như chứng minh Định lý 07.29"; về hình thức cần một định lý xấp xỉ ngẫu nhiên (chẳng hạn Bertsekas và Tsitsiklis, 1996, chương 4) có điều kiện ổn định.
- 07.22: định nghĩa $A$ với hành động tham lam $a^*$ khi $w>0$ và $\mu=(\tfrac12;\tfrac12)$ trên hai cặp được cập nhật; câu (e) dùng phép tính trực tiếp vì chuỗi trên cặp có chu kỳ $2$ và chính sách đổi theo $w$.
- 07.25 (b): quy tắc phân loại là một lựa chọn hợp lệ, không phải tiêu chuẩn duy nhất; ngưỡng $100$ dựa trên $\lvert R\rvert\le1$ của Flappy Bird ($+0{,}1$, $+1$, $-0{,}5$, $-1$ theo mục 2 notebook).

### Đề nghị sửa deck

- `L07-36f` (Bài tập về nhà và tài liệu đọc): bảng `Mạch | Bài tập` đang dùng 07.1–07.19 của ghi chú và dòng "Tệp bài tập: chưa có". Đề nghị thêm các bài chỉ có trong tệp theo mạch: mạch 2: 07.23; mạch 3: 07.20, 07.24; mạch 4: 07.21, 07.24; mạch 5: 07.25; mạch 6: 07.22, 07.25; và thay "Tệp bài tập: chưa có" bằng liên kết `material-viewer.html?doc=materials/lec-07/exercises.md&deck=lecture-07-xap-xi-ham.html` (dòng "Ghi chú bài giảng · Bài tập").

### Đề nghị sửa ghi chú (đợt đồng bộ sau)

- Phần tài liệu tham khảo của ghi chú ghi "Bài tập tuần 7, bài 1–8: Bài tập 07.5, 07.6, 07.8–07.11, 07.14"; có thể thêm "bài 1: Bài tập 07.23, bài 5: Bài tập 07.21 (tệp bài tập)".
- Mục tiêu học tập 1, 4, 5, 6 có thể dẫn thêm 07.23, 07.21, 07.22, 07.20/07.24/07.25. Không bắt buộc.

### Tự kiểm `no-ai-slop` (Edit) theo `eval.md`

Phạm vi: toàn bộ `exercises.md`. Đạt: không thêm nhận định không nguồn (số liệu thực hành đều là output đã nhúng hoặc bảng thử nghiệm nhúng trong notebook; phản ví dụ Q-learning dẫn Sutton và Barto, 2018, §11.2, tr. 263; bài [Lập trình] nêu điều định lý dự đoán, không bịa kết quả chạy, cột "đo được" để trống); không câu hỏi tu từ, không "hãy", không "Đáp án", tài liệu không làm chủ ngữ; một tên cho một khái niệm ("mục tiêu TD", "sai lệch", "sai số TD", "phản ví dụ của Baird"); thuật ngữ tiếng Anh ở lần dùng đầu trong tệp (gồm truncation, random seed, irreducible, aperiodic, importance sampling, standard error); "Kiểm tra lại" kết thúc bằng phép kiểm cụ thể và lỗi thường gặp kèm kết quả sai, không câu kết khẩu hiệu. Gạch dài chỉ ở tiêu đề và tên phiếu bài tập. Không dùng điểm của bộ phát hiện AI.

### Kiểm tra

- `note_check.py` (đường dẫn tuyệt đối): 14 khối `exercise`, 14 `hint`, 14 `solution`, không khối lạ, không lồng, không trùng số; số hiệu 07.3–07.25 với các số vắng 07.1, 07.2, 07.4, 07.6, 07.9, 07.12, 07.15–07.19, đúng quyết định chung (bài thân chương không có trang deck và bài tập củng cố không chép); mẫu "trang chiếu" có 12 lượt, đều là dòng "Trùng trang chiếu" bắt buộc và đoạn mở; 0 dấu `\(`/`\[`; khoảng $10\,190$ từ.
- `check_note.py 07 lecture-07-xap-xi-ham.html exercises` (viewer cổng 8766), 1600×900 và 390×844: 0 `.katex-error`, 42 khối nhận diện, 0 lỗi console, 0 yêu cầu ngoài hoặc lỗi, không cuộn ngang.
- Script `ex07/links.py` (Playwright, cổng 8799): 21 liên kết `lecture-07-xap-xi-ham.html#/h/v` trỏ đúng trang (bảng trên); mọi liên kết trong viewer chỉ tới `lecture-07-xap-xi-ham.html` và `material-viewer.html`.
- Không có khoảng trắng cuối dòng; `git diff --check` sạch với các tệp đã theo dõi. Không commit.

## Rà soát ba vai và sửa (giai đoạn III, bài tập), 2026-10-14

### Tác tử

| vai | loại | mô hình | mức | ghi tệp |
|---|---|---|---|---|
| Rà toán và thuật toán (TOAN, `exrev-07-TOAN.md`) | `general-purpose` (bằng chứng lời gọi công cụ do điều phối viên ghi) | claude-opus-5-5 | high | không |
| Góc nhìn sinh viên (SV, `exrev-07-SV.md`) | như trên | claude-opus-5-5 | high | không |
| Sư phạm, văn phong, nguồn, `no-ai-slop` Detect (PB, `exrev-07-PB.md`) | như trên | claude-opus-5-5 | high | không |
| Biên tập (cùng tác tử soạn bài tập) | như trên | claude-opus-5-5 | high | `exercises.md`, mục này |

Kết quả: 0 chặn, 0 nghiêm trọng. TOAN 3 trung bình, 7 nhẹ; SV 2 trung bình (một ngoài tệp), 10 nhẹ; PB 5 trung bình (T3 trùng TOAN-2, T5 ngoài tệp), 20 nhẹ. Quyết định sửa của điều phối viên theo hai thông điệp ngày 2026-10-14.

### Đánh số lại các bài mới (theo thứ tự xuất hiện; ghi chú và deck chưa dẫn các số này)

| số cũ (mục Giai đoạn III ở trên) | số mới | bài |
|---|---|---|
| 07.23 | 07.20 | giới hạn của bảng tra (hw07 bài 1) |
| 07.20 | 07.21 | bốn dãy bước học |
| 07.21 | 07.22 | điểm dừng trung bình của TD(0) (hw07 bài 5) |
| 07.22 | 07.23 | Q-learning trên mảnh MDP hai trạng thái |
| 07.24, 07.25 | giữ | hai bài [Lập trình] |

Mức: nhận biết 07.20, 07.21; tính toán hoặc chứng minh 07.3, 07.5, 07.7, 07.8, 07.10, 07.11, 07.13, 07.22; vận dụng 07.14, 07.23, 07.24, 07.25. Mạch: 2 → 07.3, 07.20; 3 → 07.5, 07.21, 07.24; 4 → 07.7, 07.8, 07.22, 07.24; 5 → 07.10, 07.11, 07.25; 6 → 07.13, 07.14, 07.23, 07.25; 7 → ghi chú 07.18 (trang `L07-35` `#/7/6`, `L07-35b` `#/7/7`).

### Phát hiện và trạng thái (số bài theo số mới)

| mã | mức | vị trí | xử lý | trạng thái |
|---|---|---|---|---|
| TOAN-1 = SV-1 = PB N13 | tb | 07.24(c) | đề: "kiểm điều kiện của Mệnh đề 07.28 cho $\hat A$ bằng số"; gợi ý: $z^\top\hat Az=z^\top\tfrac12(\hat A+\hat A^\top)z$; lời giải tách bốn bước có nhãn (hướng trung bình; $\lambda_{\min}(\hat A_{\mathrm s})>0$; kết luận với hàm Lyapunov $\lVert w-w^*\rVert^2$, Bertsekas và Tsitsiklis 1996 ch. 4; vì sao kiểm bằng số); "Nhận xét" nêu điều kiện yếu hơn (phần thực trị riêng dương, phương pháp ODE, Borkar và Meyn 2000) và trường hợp phần thực âm hoặc bằng $0$; thêm Borkar và Meyn (2000) vào tài liệu tham khảo | đã sửa |
| TOAN-2 = PB T3 | tb | 07.24(d) | đề và lời giải: "sai lệch do thuật toán chưa tới điểm đích"; nêu hai lý do không đúng là sai số ước lượng (tập kiểm tra khác tiêu chí huấn luyện, hiệu có thể âm; hàng TD là khoảng cách tới điểm cố định Bellman chiếu thực nghiệm) | đã sửa |
| TOAN-3 = SV, PB N5 | tb | 07.21(b) | bỏ "để nhiễu tích lũy không tắt dần"; viết: hai dãy nằm ngoài giả thiết nên Định lý 07.17 không kết luận; bước hằng dao động; với $1/\sqrt{n+1}$ phương sai $\approx\alpha_n\sigma^2/2\to0$; thêm lỗi "coi Robbins–Monro là điều kiện cần" | đã sửa |
| TOAN nhẹ | nhẹ | 07.24(b) | thêm câu về trung bình có điều kiện thực nghiệm của $G$ và việc chứng minh chỉ dùng $\mathbb E[xx^\top]$, $\mathbb E[xG]$; năm gạch đầu dòng gắn số giả thiết; "$\to J_{\mathrm{kt}}$ của nghiệm phương trình chuẩn, xấp xỉ $1\,481{,}0$" | đã sửa |
| TOAN nhẹ | nhẹ | 07.24 đề | $J_{\mathrm{kt}}$ trên mọi thời điểm của các lượt kết thúc thật trong $500$ lượt kiểm tra ($7$ lượt cắt ngắn) | đã sửa |
| TOAN nhẹ | nhẹ | 07.23 | ký hiệu $w^{(k)}=w_{2k}$ (sau $k$ lượt), $Q^{(k)}$ | đã sửa |
| TOAN nhẹ | nhẹ | 07.23(f) | nêu $\mu=\tfrac12$ mỗi cặp (mỗi lượt hoặc vòng cập nhật mỗi cặp một lần), $a^*$ khi $w>0$; thêm trường hợp $w<0$: $A=\tfrac12$ | đã sửa |
| TOAN nhẹ = SV = PB N4, N7 | nhẹ | 07.20(c) | đề nêu thành phần của đặc trưng thô (hằng $1$, sáu biến chuẩn hóa về $[-1,1]$, hai cờ chân), $\alpha\approx0{,}00401$, $G_0=66{,}190$, hai ô khác nhau; câu (c) thành yêu cầu tính $x(S_1)^\top x(S_0)\approx2{,}2$; bỏ câu "Đó là tổng quát hóa: …"; thêm lỗi "chung một thành phần khác $0$ thì tích vô hướng khác $0$" | đã sửa |
| TOAN nhẹ | nhẹ | 07.25(a) | "trong cả ba lần chạy" | đã sửa |
| SV, PB N1, N2 | nhẹ | thứ tự, số hiệu | đánh số lại theo thứ tự xuất hiện (bảng trên); bài bảng tra đứng trước bài bước học; 07.21 ghi "nhận biết ở (a), (b); tính toán ở (c)" | đã sửa |
| SV | nhẹ | 07.8(a) | đề nêu ba dòng biến đổi của chứng minh và dẫn Bài tập 07.22(b); gợi ý chỉ "dòng thứ hai" | đã sửa |
| SV | nhẹ | 07.25 | đề giải thích $z(s)$ (bốn đại lượng dẫn xuất, chuẩn hóa về $[0,1]$); chép hai dòng Sarsa, Q-learning của Nhận xét 07.40; thêm độ lệch chuẩn $4{,}3$, $13{,}3$ vào đề | đã sửa |
| SV | nhẹ | 07.23 tên hành động | $\mathrm{di},\mathrm{ve},\mathrm{ra}$ → $a_0$ (đi sang $s_2$), $a_1$ (về $s_1$), $a_2$ (ra trạng thái kết thúc), chú giải bằng chữ trong đề | đã sửa |
| SV | nhẹ | hiển thị | tách dòng 07.23(b), (e), (f), 07.22(a), 07.24(a); đo lại: 1600×900 không khối công thức nào rộng hơn khung (trước đó 07.23(e)); 390×844 còn 19 khối cuộn ngang trong khung (trước 27), trang không tràn | đã sửa |
| SV | tb (ngoài tệp) | deck `L07-36f` | ghi đề nghị (mục dưới) | đề nghị |
| SV | nhẹ (ngoài tệp) | mục lục viewer đánh số chồng | ghi nhận cho điều phối viên | không sửa |
| PB T1 | tb | đoạn mở, bảng hàng mạch 7 | hàng 7: "ghi chú: 07.18 (Bài tập củng cố)" kèm liên kết `#/7/6`, `#/7/7` (kiểm bằng Reveal: `L07-35`, `L07-35b`); đoạn mở thêm một câu; nguồn 07.25 dẫn 07.18 | đã sửa |
| PB T2, N11 | tb, nhẹ | 07.25(b), (c) | quy tắc ba nhóm xét theo thứ tự, nhóm 3 là phần bù ("bị chặn, chính sách chưa tốt"), mỗi ngưỡng có lý do; đề (b) đòi phủ mọi lần chạy; (c) Sarsa/`poly2` chỉ là "ứng viên" | đã sửa |
| PB T4 | tb | Hướng dẫn, 07.8, 07.22(c) | Hướng dẫn nêu ba mô hình dùng bộ đặc trưng 1 và 2; 07.8 "Kiểm tra lại": $20/19$ là nghiệm của mô hình Ví dụ 07.11; 07.22(c) đổi sang chuỗi mới (từ $s_1$ đi đều, từ $s_2$ về $s_1$; $d_\pi=(\tfrac23;\tfrac13)$, $r_\pi=(1;0)$): $A=\tfrac12$, $b=\tfrac23$, $w_{\mathrm{TD}}=\tfrac43$, $\Pi_D=\begin{bmatrix}\frac13&\frac13\\ \frac23&\frac23\end{bmatrix}$, $T_\pi\Phi w_{\mathrm{TD}}=(2{,}8;1{,}2)$, phép chiếu Euclid cho $(1{,}04;2{,}08)$; (d) $v_\pi=(\tfrac{200}{29};\tfrac{180}{29})$, $w_{\mathrm{MC}}=\tfrac{380}{87}\approx4{,}368$, $b-Aw_{\mathrm{MC}}=-\tfrac{44}{29}$ | đã sửa; cần rà toán lại 07.22(c)(d) |
| PB T5 | tb (ngoài tệp) | deck `L07-36f` | đề nghị (mục dưới) | đề nghị |
| PB N8, N9, N10 | nhẹ | 07.24 | gợi ý: tự sinh tập tinh chỉnh $500$ lượt với hạt giống $800000+i$ (notebook không sinh sẵn); nguồn: gợi mở 5 của mục 16 là cho phần B, ở đây áp cho phần A; đề giải thích $1\,612{,}8$ (LSTD toàn bộ dữ liệu) so với $1\,622{,}2$ (lượt kết thúc thật) | đã sửa |
| PB N12 | nhẹ | 07.23(b) | đề hỏi mọi cặp $(\alpha,\gamma)$ để hệ số lớn hơn $1$; lời giải: mọi $\alpha>0$, $\gamma\in(\tfrac12,1)$ | đã sửa |
| PB N14 | nhẹ | 07.24(c) | tách bước có nhãn (cùng TOAN-1) | đã sửa |
| PB N15 | nhẹ | 07.25 gợi ý | sửa `train_linear` để tính $\max\lvert\hat q\rvert$ trên `OBS_REF` mỗi $500$ lượt; ước lượng $15$–$30$ phút từ mức $58$ giây/$4\,000$ lượt `four3` của mục 6, kèm lời khuyên đo một lần chạy trước | đã sửa |
| PB N16 | nhẹ | 07.24, 07.25 | thêm "[Lập trình]" vào tiêu đề `###` và tiêu đề khối | đã sửa |
| PB N17 | nhẹ | bảng mạch | thêm số mục cạnh "ghi chú: 07.k" | đã sửa |
| PB N6, N18 | nhẹ | 07.21(c), 07.24 | "dãy dừng ở giữa đường" → "bằng một nửa $w_{\mathrm{MC}}=10$"; "output" → "kết quả in ra" | đã sửa |
| PB N19 | nhẹ | 07.10 nguồn | ghi tên "Monte Carlo control with semi-gradient" của phiếu và quy ước của bài | đã sửa |
| PB N20 | nhẹ | 07.11, 07.14 | giữ câu "Bảng dùng cùng cột với trang lời giải của trang chiếu", vì nối với deck | giữ |

### Số liệu đã tính lại

Script phân số (Python thuần): 07.22(c) $d_\pi^\top P_\pi=d_\pi^\top$ với $d_\pi=(\tfrac23;\tfrac13)$; $P_\pi\Phi=(1{,}5;1)$; $A=\tfrac12$, $b=\tfrac23$, $w_{\mathrm{TD}}=\tfrac43$; $\Pi_D$ như bảng; $\Pi_DT_\pi\Phi w_{\mathrm{TD}}=(\tfrac43;\tfrac83)$; chiếu Euclid $(1{,}04;2{,}08)$; $\Pi_D^2=\Pi_D$; $v_\pi$ thỏa $v_1=1+0{,}9(\tfrac12v_1+\tfrac12v_2)$, $v_2=0{,}9v_1$; $w_{\mathrm{MC}}=\tfrac{380}{87}$; $b-Aw_{\mathrm{MC}}=-\tfrac{44}{29}\approx-1{,}517$. 07.20(c) $0{,}5832/(0{,}00401\cdot66{,}190)\approx2{,}197$. 07.23(f) với $w<0$: $A=\tfrac12$, khớp hệ số $0{,}9$ mỗi lượt. Các số khác không đổi.

### Đề nghị sửa deck (thay đề nghị ở mục Giai đoạn III, theo số mới)

- `L07-36f`: bảng `Mạch | Bài tập` thêm các bài chỉ có trong tệp: mạch 2: 07.20; mạch 3: 07.21, 07.24; mạch 4: 07.22, 07.24; mạch 5: 07.25; mạch 6: 07.23, 07.25; mạch 7 giữ 07.18. Thay "Tệp bài tập: chưa có" bằng liên kết `material-viewer.html?doc=materials/lec-07/exercises.md&deck=lecture-07-xap-xi-ham.html`; cập nhật ghi chú diễn giả. Theo PB T5, đây là điều kiện trước khi đưa nhóm "Bài tập" lên `index.html`.
- Đề nghị cho ghi chú ở mục Giai đoạn III đổi số theo bảng trên: bài 1 của phiếu là Bài tập 07.20, bài 5 là 07.22.

### Tự kiểm `no-ai-slop` (Edit) theo `eval.md`

Phạm vi: mọi đoạn sửa và viết lại (07.20, 07.21(b)(c), 07.8(a), 07.22, 07.23, 07.24, 07.25, đoạn mở, bảng, Hướng dẫn). Đạt: bỏ câu kết ẩn dụ và câu lộ ý sau dấu hai chấm mà PB nêu; không câu hỏi tu từ, không "hãy"; mỗi khẳng định hội tụ trong 07.24(c) có giả thiết và nguồn; ngưỡng của 07.25 được gọi là lựa chọn kèm lý do; không kết quả chạy nào bị bịa (cột "đo được" để trống). Không dùng điểm của bộ phát hiện AI.

### Kiểm tra

- `note_check.py`: 14 khối mỗi loại `exercise`/`hint`/`solution`, không khối lạ, không lồng, không trùng; số vắng 07.1, 07.2, 07.4, 07.6, 07.9, 07.12, 07.15–07.19 đúng quyết định chung; 12 lượt "trang chiếu" đều là dòng bắt buộc hoặc đoạn mở; 0 `\(`/`\[`; khoảng $11\,500$ từ.
- `check_note.py 07 lecture-07-xap-xi-ham.html exercises`, 1600×900 và 390×844: 0 `.katex-error`, 42 khối, 0 lỗi console, 0 yêu cầu ngoài, không cuộn ngang trang.
- `ex07/links.py` (Playwright, cổng 8799): 23 liên kết deck `#/h/v` trỏ đúng trang, gồm `#/7/6` `L07-35`, `#/7/7` `L07-35b`; mọi liên kết trong viewer chỉ tới `lecture-07-xap-xi-ham.html` và `material-viewer.html`.
- `git diff --check` sạch. Không commit.

### Quyết định của điều phối viên (2026-10-14, giai đoạn III, bài tập)

- Kiểm độc lập: `note_check.py` sạch (14 bài); viewer cổng 8766 ở 1600×900 và 390×844: 0 lỗi KaTeX, 42 khối, 0 lỗi console, không tải ngoài; tính lại chuỗi mới của 07.22 ($d_\pi=(\tfrac23;\tfrac13)$, $A=\tfrac12$, $b=\tfrac23$, $w_{\mathrm{TD}}=\tfrac43$, $v_\pi=(\tfrac{200}{29};\tfrac{180}{29})$, $w_{\mathrm{MC}}=\tfrac{380}{87}$, $b-Aw_{\mathrm{MC}}=-\tfrac{44}{29}$) đúng; `git diff --check` sạch. Ba vai rà soát chỉ đọc (Opus 5.5 high): 0 chặn, 0 nghiêm trọng; mọi mục trung bình đã sửa.
- Quyết định: **chấp nhận**; commit `feat(materials-07)`. Trang L07-36f của deck và nhóm "Bài tập" trên `index.html` cập nhật ở đợt sau.

## Đợt sửa 2026-10-14 — Đồng bộ trang bài tập về nhà

- Vai: biên tập deck (sửa nhỏ, có kiểm), tác tử `general-purpose`, `claude-opus-5-5`, mức `high`, theo brief `scratchpad/brief_deck_homework_sync.md` của điều phối viên. `no-ai-slop` Edit cho bảng, dòng liên kết và ghi chú diễn giả của `L07-36f`; tự kiểm theo `eval.md`: không câu dẫn rỗng, không mô tả quy trình, không câu hỏi tu từ, không câu kết khẩu hiệu, không thêm nhận định không có trong `exercises.md` hay ghi chú. Không commit. Bản deck trước đợt sửa lưu ở `scratchpad/lecture-07.before-hwsync.html`.
- Căn cứ: bảng `Mạch | Mở phần | Bài tập` và đoạn mở của `materials/lec-07/exercises.md` (đã commit, `db4b750`); mục "Đề nghị sửa deck (thay đề nghị ở mục Giai đoạn III, theo số mới)" ở trên.

| Mã | Mức | Trang | Trạng thái | Xử lý |
|---|---|---|---|---|
| HW-1 | tb (SV, PB T5) | `L07-36f` (`#/7/10`), bảng `Mạch \| Bài tập` | đã sửa | Mỗi hàng ghi số của `exercises.md` theo bảng mạch của tệp, rồi "ghi chú:" với bài thân chương không có trang deck: 2: 07.3, 07.20; ghi chú: 07.1, 07.2. 3: 07.5, 07.21, 07.24; ghi chú: 07.4, 07.6. 4: 07.7, 07.8, 07.22, 07.24; ghi chú: 07.9. 5: 07.10, 07.11, 07.25; ghi chú: 07.12. 6: 07.13, 07.14, 07.23, 07.25. 7: ghi chú: 07.18 (bài tổng hợp). Bỏ 07.15–07.17, 07.19 khỏi bảng vì `exercises.md` không dẫn các bài tập củng cố này; ghi chú diễn giả nêu chúng. Cột mạch chỉ ghi số (như `L06-G04`) để giữ trần 80 âm tiết; tên mạch có trên `L07-03b` |
| HW-2 | tb | `L07-36f`, dòng liên kết | đã sửa | "Tệp bài tập: chưa có" thay bằng liên kết viewer `material-viewer.html?doc=materials/lec-07/exercises.md&deck=lecture-07-xap-xi-ham.html`, dòng "Ghi chú bài giảng · Bài tập"; giữ liên kết ghi chú |
| HW-3 | nhẹ | `L07-36f`, ghi chú diễn giả | đã sửa | Đoạn 1 thay câu cũ (07.6, 07.19, 07.13, hai notebook): thành phần bộ bài tập (tám bài trùng trang bài tập đã giải, 07.20–07.23 mới, 07.24 và 07.25 lập trình trên hai notebook), nghĩa của nhãn "ghi chú", và 07.18 là bài tổng hợp thuộc Bài tập củng cố cùng 07.15–07.17, 07.19. Đoạn Bài 08 giữ nguyên. Dòng Nguồn thêm "tệp bài tập Bài 07". 88 + 60 âm tiết, không kể dòng Nguồn |
| HW-4 | — | đề nghị Giai đoạn III bản số cũ (07.23, 07.20, 07.21, 07.22 …) | thay bằng HW-1 | đã được bản theo số mới thay; áp dụng bản số mới |
| HW-5 | — | đề nghị sửa ghi chú (tài liệu tham khảo, mục tiêu học tập dẫn 07.20–07.25) | ngoài phạm vi | brief không cho sửa `lecture-note.md`; outline đã ghi số của tệp bài tập cạnh mục tiêu 1, 4, 5, 6 |
| HW-6 | — | `index.html`, nhóm "Bài tập" | ngoài phạm vi | việc của điều phối viên |

Không còn "Đề nghị sửa deck" mức nhẹ nào mở trong tệp này: đề nghị `two-state-features.svg` đã đóng ở mục "Sửa ghi chú sau giai đoạn II"; `chapter-map.svg` chỉ dùng trong ghi chú.

- Planning: `storyboard.md` (hàng `L07-36f` trong bảng trang: nội dung và nguồn `exercises.md`; hàng `L07-36f` của bảng ngoại lệ mật độ: 70 âm tiết, 10 dòng, trần 80 của trang tổng kết); `outline.md` (dòng "Nguồn chuẩn" thêm bộ bài tập chính thức; mục tiêu 1, 4, 5, 6 thêm "tệp bài tập: 07.20 / 07.22 / 07.23 / 07.21, 07.24, 07.25"; hàng HW 1–3 và HW 5–6 của bảng ánh xạ nguồn ghi 07.20 và 07.22).
- Kiểm:
  - `density.py`: `L07-36f` 70 → 70 âm tiết, 10 → 10 dòng, tối đa 10 âm tiết/dòng; trong trần 80 của trang tổng kết, ngoại lệ 10 dòng đã có trong storyboard. Các trang khác không đổi (so `density.py` trước và sau: không khác).
  - `deck_check.py` (cổng 8799), 1600×900 và 390×844: 75 trang, 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài hoặc hỏng, không cuộn ngang, 6 trang tiêu đề mạch. `L07-36f` không có cờ tràn; cờ tràn heuristic và cờ cỡ chữ nhỏ ở các trang khác là cờ có sẵn, không do đợt này. Đã xem ảnh `L07-36f` ở 1600×900 (bảng sáu hàng, ba dòng dưới, vừa khung, nhãn trang `7 . 10`) và 390×844 (thu nhỏ đều, không tràn).
  - Playwright (cổng 8766): hai liên kết của `L07-36f` mở viewer; tệp bài tập hiển thị tiêu đề "Bài tập Bài 07 — Xấp xỉ hàm trong Học tăng cường", 1 227 phần tử KaTeX, 0 `.katex-error`, 0 yêu cầu ngoài hoặc hỏng; ghi chú bài giảng hiển thị bình thường (0 `.katex-error`). Lỗi console duy nhất là CSP chặn script do `reloadserver` chèn, như các đợt trước.
  - `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-14, đồng bộ trang bài tập về nhà)

- Tác tử biên tập deck (general-purpose, claude-opus-5-5, high). Kiểm độc lập: trang L07-36f 70 âm tiết, 10 dòng (ngoại lệ có sẵn trong storyboard); Playwright 1600×900 và 390×844 toàn deck: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang; `git diff --check` sạch.
- Quyết định: **chấp nhận**; commit `fix(lecture-07)`.

## Đợt sửa 2026-10-14 — Đồng bộ chéo ghi chú

- Vai: biên tập ghi chú Bài 07 (sửa nhỏ), tác tử `general-purpose`, `claude-opus-5-5`, mức `high`, theo brief `scratchpad/brief_note_crosssync.md` của điều phối viên (bằng chứng lời gọi công cụ do điều phối viên ghi). `no-ai-slop` Edit cho mọi câu thêm hoặc sửa. Không commit. Bản ghi chú trước đợt sửa lưu ở `scratchpad/lec07-note-before-crosssync.md`.
- Căn cứ: `planning/quyet-dinh-chuan-2026-10-12.md` (mục 1–2), các đề nghị sửa ghi chú còn mở ở mục "Giai đoạn III: bài tập" (đã đổi số theo "Đánh số lại các bài mới"), HW-5 của "Đồng bộ trang bài tập về nhà", và `materials/lec-07/exercises.md` đã commit (`db4b750`). Các đề nghị đã làm ở "Sửa ghi chú sau giai đoạn II" không làm lại.

| mã | đề nghị | trạng thái | vị trí (số dòng theo tệp mới) và nội dung |
|---|---|---|---|
| CS-1 | Mục tiêu học tập 1, 4, 5, 6 dẫn bài của tệp bài tập (Giai đoạn III, đổi số; HW-5) | đã sửa | dòng 9, 12–14: thêm "tệp bài tập: 07.20" (mục tiêu 1), "07.22, 07.24" (4), "07.23, 07.25" (5), "07.21, 07.23, 07.24, 07.25" (6), theo dòng "Mức độ:" của từng bài trong `exercises.md`. Dòng 16: một câu dẫn liên kết viewer `material-viewer.html?doc=materials/lec-07/exercises.md&deck=lecture-07-xap-xi-ham.html` và nêu 07.20–07.25 chỉ có trong tệp. `outline.md` ghi tập con (mục tiêu 4: 07.22; 5: 07.23; 6: 07.21, 07.24, 07.25); ghi chú theo `exercises.md`, không sửa outline (ngoài phạm vi) |
| CS-2 | Dòng mở mục "Bài tập củng cố" dẫn tới `exercises.md` | đã sửa | dòng 1616: liên kết viewer; tệp giữ số hiệu và kết quả của tám bài thân chương 07.3, 07.5, 07.7, 07.8, 07.10, 07.11, 07.13, 07.14; thêm 07.20–07.25 kèm chủ đề từng bài theo tiêu đề trong tệp; không lặp 07.15–07.19. Bỏ cụm "có trang bài tập trên trang chiếu" ở bản nháp để ghi chú không dẫn người đọc sang deck (`note_check.py` gắn cờ mẫu "trang chiếu") |
| CS-3 | Tài liệu tham khảo: phiếu Bài tập tuần 7 dẫn thêm bài của tệp (Giai đoạn III, đổi số: bài 1 → 07.20, bài 5 → 07.22) | đã sửa | dòng 1730: "bài 1 và bài 5 còn là Bài tập 07.20 và 07.22 của tệp bài tập". Dòng 1738: mục "**Bài tập.**" với liên kết viewer, thành phần bộ bài (tám bài trùng thân chương, 07.20–07.25 mới, 07.24 và 07.25 lập trình), bảng mạch đầu tệp |
| CS-4 | Trích dẫn §11.2 còn thiếu trang | đã sửa | dòng 1442 (Nhận xét 07.39): "ví dụ của Baird ở Sutton và Barto, 2018, §11.2, tr. 261–262". Đối chiếu PDF (trang in = trang PDF − 22): phản ví dụ của Baird và Hình 11.1 ở tr. 261, Hình 11.2 ở tr. 262; câu về Q-learning ở tr. 263; ví dụ $w\to2w$ ở tr. 260. Các chỗ khác dẫn §11.2 đều đã có trang (dòng 1380, 1465, 1488, 1523, 1558, 1574); dòng tài liệu tham khảo dẫn mức mục, giữ |
| CS-5 | Ví dụ 07.11 ghi $J_{d_\pi}$ nhất quán | đã đúng, không sửa | dòng Yêu cầu và dòng Tính đều dùng $J_{d_\pi}$ (đã sửa ở "Rà lại sau đợt sửa và sửa bổ sung") |
| CS-6 | Ký hiệu theo tệp quyết định | đã đúng, không sửa | grep ghi chú: 0 lượt $P^\pi$, $r^\pi$, $T^\pi$, $V^\pi$ ngoài dòng tương ứng ký hiệu với *Học máy thống kê* (dòng 72, đúng chủ đích); $T_\pi$, $P_\pi$, $r_\pi$ chỉ số dưới; "hầu chắc chắn (almost surely)", "quá trình quyết định Markov (Markov decision process, MDP)", "quy tắc phá hòa (tie-breaking)"; tên trạng thái chuỗi $\mathrm A$–$\mathrm E$ chữ đứng; $s_1$, $s_2$ của ví dụ hai trạng thái là trạng thái đánh chỉ số, giữ như deck. Deck `lecture-07-xap-xi-ham.html`: 0 lượt dạng cũ, không có đề nghị sửa deck |

Không đổi số hiệu kết quả, ví dụ, bài tập, `note-topic-id`; không sửa deck, `exercises.md`, outline, storyboard, notebook, SVG.

Đề nghị sửa deck còn lại: không có.

Tự kiểm `no-ai-slop` (Edit) theo `eval.md`, phạm vi các câu thêm ở dòng 9–16, 1442, 1616, 1730, 1738: không thêm nhận định không nguồn (thành phần bộ bài, chủ đề và mục tiêu từng bài lấy từ `exercises.md`; số trang đối chiếu bản PDF của Sutton và Barto); một tên cho một đối tượng ("bộ bài giao chính thức", "tệp bài tập" ở mọi chỗ); không câu hỏi tu từ, không "hãy", tài liệu không làm chủ ngữ của động từ nhận thức; không câu kết khẩu hiệu. Không dùng điểm của bộ phát hiện AI.

Kiểm tra:
- `note_check.py`: 41 kết quả, 16 ví dụ, 19 bài tập, số hiệu liên tục, không trùng; 0 dấu `\(`/`\[`; khoảng $20\,806$ từ (trước đợt $20\,598$; phần tăng là ba câu dẫn bộ bài tập).
- `check_note.py 07 lecture-07-xap-xi-ham.html` (viewer cổng 8766, cwd gốc kho), 1600×900 và 390×844: 0 `.katex-error`, 132 khối `:::` nhận diện, 0 lỗi console, 0 yêu cầu ngoài hoặc lỗi, không cuộn ngang.
- Playwright (cổng 8766): ghi chú hiển thị 3 liên kết tới `material-viewer.html?doc=materials/lec-07/exercises.md&deck=lecture-07-xap-xi-ham.html`; `materials/lec-07/exercises.md` trả 200.
- `git diff --check` sạch; `git diff --stat` của Bài 07 chỉ gồm `lecture-note.md` và `review-log.md`.

### Quyết định của điều phối viên (2026-10-14, đồng bộ chéo ghi chú)

- Kiểm độc lập: `note_check.py` sạch; viewer 1600×900 và 390×844: 0 lỗi KaTeX, 0 lỗi console; `git diff --check` sạch. Quyết định: **chấp nhận**; commit `fix(materials-07)`.

## Đợt sửa 2026-10-14 — Khép đợt: outline mục tiêu

Vai: biên tập nhỏ kế hoạch (Agent `general-purpose`, Opus 5.5, effort high). Phạm vi ghi: các dòng mục tiêu học tập của `outline.md` và mục này. Không commit.

Đối chiếu dòng "Mức độ" của từng bài 07.20–07.25 trong `materials/lec-07/exercises.md` (dòng 33, 73, 432, 558, 647, 713) với danh sách "tệp bài tập:" ở mục tiêu học tập của `lecture-note.md` (dòng 9–14) và của `outline.md` (dòng 19–24):

| Mục tiêu | `exercises.md` | Ghi chú | Outline trước | Sửa outline |
|---|---|---|---|---|
| 1 | 07.20 | 07.20 | 07.20 | giữ |
| 2 | không có | không có | không có | giữ |
| 3 | không có | không có | không có | giữ |
| 4 | 07.22, 07.24 | 07.22, 07.24 | 07.22 | thêm 07.24 |
| 5 | 07.23, 07.25 | 07.23, 07.25 | 07.23 | thêm 07.25 |
| 6 | 07.21, 07.23, 07.24, 07.25 | 07.21, 07.23, 07.24, 07.25 | 07.21, 07.24, 07.25 | thêm 07.23 |

Ghi chú khớp `exercises.md`, không cần sửa. Outline không có số sai, chỉ thiếu ba số; đã thêm. Không đổi số bài trong thân chương, không đổi câu chữ mục tiêu (outline giữ dạng rút gọn, "07.1–07.3" tương đương "07.1, 07.2, 07.3" của ghi chú).

Kiểm tra: `git diff --check` sạch; `git diff --stat` chỉ gồm `outline.md` và `review-log.md`.

## Đợt sửa 2026-10-16 — Chủ đề mạch và gắn kết trang

Phạm vi: dòng dẫn và từ khóa của trang tiêu đề mạch, câu nối giữa các trang và nhãn, theo danh sách sửa S1–S15 do điều phối viên duyệt sau hai rà soát chỉ đọc. Không đổi vị trí trang, `data-slide-id`, số mạch, tên mạch (`h2` của trang tiêu đề mạch), tiêu đề `X02`/`X02b`; không sửa `lecture-note.md`, `exercises.md`, CSS, SVG, `index.html`. Không commit. Bản trước đợt sửa lưu trong scratchpad của phiên (`lecture-07.before.html`, `storyboard.before.md`).

| Vai | Loại tác tử | Mô hình | Mức | Ghi chú |
|---|---|---|---|---|
| Rà soát mạch lập luận (chỉ đọc) | Agent `general-purpose` | `claude-opus-5-5` | high | báo cáo cho điều phối viên |
| Rà soát sư phạm–sinh viên (chỉ đọc) | Agent `general-purpose` | `claude-opus-5-5` | high | báo cáo cho điều phối viên |
| Biên tập deck (tác tử duy nhất ghi tệp) | Agent `general-purpose` | `claude-opus-5-5` | high | đợt này |
| Điều phối viên | phiên chính | `claude-opus-5-5` | — | ngoại lệ: dùng Opus 5.5 thay Fable 5.1 theo yêu cầu rõ của người dùng ngày 2026-10-16 |

Kết luận rà soát: cả 7 mạch có chủ đề chính, không trang nào lạc hẳn; 0 chặn bàn giao, 0 nghiêm trọng. Trung bình: `X02`/`X02b` (vai trò trong mạch Sarsa chưa nói trên trang), `L07-10`/`L07-10b` (nhu cầu lấy từ mạch 5 chưa dạy), dòng dẫn `L07-M2T` (chưa nêu đủ chủ đề mạch), `L07-12` (dùng $w'$ chỉ tính ở `L07-14`). Các mục còn lại nhẹ.

| mã | trang | mức | trạng thái | xử lý |
|---|---|---|---|---|
| S1 | `L07-M2T` | trung bình | đã sửa | Dòng dẫn "Muốn ước lượng giá trị trên không gian trạng thái lớn, phải dùng tham số chung, chọn đặc trưng và tiêu chí sai số." (24 âm tiết; câu gợi ý của brief 26 âm tiết, vượt trần 25). Từ khóa "Tham số dùng chung · Mức lan · Sai số giá trị · Đặc trưng bốn khối · Nhập nhằng". Ghi chú 96 âm tiết, nêu đặc trưng bốn khối dùng lại ở mạch Sarsa và Q-learning |
| S2 | `L07-03c` | nhẹ | đã sửa | Dòng mạch 2 thêm "sai số xấp xỉ do đặc trưng quyết định", song song `L07-36d`; dòng 19 âm tiết, trang 75 (trần 80) |
| S3 | `L07-10`, ghi chú `L07-26` | trung bình | đã sửa | "Nhu cầu: Sarsa, Q-learning (Bài 06) cần $\hat q(s,a,w)=x(s,a)^\top w$; đặc trưng ${x(s,a)=(\phi(s);\mathbf 1_a)}$ cho cùng thứ tự hành động ở mọi trạng thái." Ghi chú `L07-26` thêm câu: đặc trưng của cặp lấy từ mạch 2, khối Kronecker cho phép thứ tự hành động đổi theo trạng thái; bỏ hai chú thích nguồn trong câu (đã ở dòng Nguồn) để giữ 144 âm tiết |
| S4 | `X02` | trung bình | đã sửa | "Câu hỏi: mục tiêu Monte Carlo làm đối chứng cho mục tiêu Sarsa trên cùng chuyển đầu $(\mathrm D,0,-1,\mathrm C)$." Dữ kiện sang dòng riêng; (a), (b) gộp một dòng; 6 dòng, 34 âm tiết. Dữ kiện, câu hỏi (a)–(d), lời giải `X02b` và "Diễn giải:" của `X03b` giữ nguyên |
| S5 | `L07-M4T` | nhẹ | đã sửa | "… và xác định điểm mà cập nhật hướng tới." Từ khóa "Sai số TD · Bán gradient · Điểm cố định Bellman chiếu · Tsitsiklis–Van Roy · So sánh với Monte Carlo"; bỏ "Phân phối dừng" (tiên quyết) |
| S6 | `L07-M6T` | nhẹ | đã sửa | "Muốn học giá trị tối ưu từ dữ liệu thăm dò, phải học khác chính sách bằng mục tiêu cực đại." (21 âm tiết). Ghi chú 98 âm tiết: ví dụ phân kỳ là TD(0) khác chính sách; ví dụ có xấp xỉ hàm, mục tiêu bootstrap, dữ liệu khác chính sách, đúng ba yếu tố Q-learning cũng có |
| S7 | `L07-M7T` | nhẹ | đã sửa | Từ khóa "Kết quả và giả thiết · Khung cập nhật · Phạm vi hội tụ · Bài tập tổng hợp · Mạng nơ-ron (Bài 08)". Ghi chú: "hai định lý hội tụ cho dự đoán, hai quy tắc điều khiển không có bảo đảm chung và một ví dụ phân kỳ" (khớp `L07-34`: Monte Carlo, TD(0) hội tụ; Sarsa, Q-learning không bảo đảm chung); câu siêu ngôn ngữ thay bằng "Bảo đảm chỉ phủ bài toán dự đoán với chính sách cố định." |
| S8 | `L07-12`, ghi chú `L07-14` | trung bình | đã sửa | Bỏ $w'$ và $y^{\mathrm{TD}}(w')=2{,}62$ khỏi mặt trang; giữ $y^{\mathrm{TD}}(w)=1{,}9$. "Nhu cầu: tính $J_\mu$ cần $v_\pi$; $504\,869$ chuyển thuộc lượt kết thúc của Lunar Lander chỉ cho $G_t$." "Diễn giải: mục tiêu TD (còn gọi là mục tiêu một bước) đổi theo $w$; lợi tức thì không." Tính lại: $w_{n+1}=(1;-1)+0{,}1\cdot4\cdot(2;1)=(1{,}8;-0{,}6)$; $1+0{,}9\cdot(1\cdot1{,}8+0\cdot(-0{,}6))=2{,}62$; $x(S_{t+1})^\top w=1$ nên $y^{\mathrm{TD}}(w)=1{,}9$. Ý "sau cập nhật mục tiêu TD thành $2{,}62$, $G_t$ vẫn bằng $5$" đặt ở ghi chú `L07-14`; ghi chú `L07-12` sửa theo |
| S9 | `L07-32c`, `L07-34` | nhẹ | đã sửa | `L07-32c` còn một dòng kết; dòng nguồn §11.2 bỏ khỏi mặt trang (ghi chú đã có nguồn). Ghi chú thêm: Q-learning không dùng $\rho$ nhưng cũng cập nhật theo phân phối của chính sách hành vi. `L07-34`: bỏ "(§11.2)" ở hàng Q-learning; ghi chú đã dẫn Sutton và Barto (2018, §11.2) |
| S10 | `L07-32` | nhẹ | đã sửa, một phần | Câu chốt "Khi đủ ba yếu tố, không có bảo đảm hội tụ chung." Vế "tham số có thể phân kỳ" của câu gợi ý không đặt lên mặt trang: trang lên 67 âm tiết, vượt trần 60; mọi cách rút khác đều phải sửa định nghĩa theo ghi chú (Định nghĩa 07.38). Hình tam giác đã ghi "có thể phân kỳ"; ghi chú nêu dấu hiệu phân kỳ. Trang 60 âm tiết |
| S11 | `L07-36c` | nhẹ | đã sửa | "Chung:" → "**Nhắc lại:**" |
| S12 | `L07-36`, `L07-36b` | nhẹ | đã sửa | "Kết quả và giả thiết: biểu diễn và Monte Carlo" (mức lan, nhập nhằng, Monte Carlo là SGD) và "Kết quả và giả thiết: TD(0) và phân kỳ" (hướng trung bình TD(0), Bellman chiếu, phân kỳ trong ví dụ hai trạng thái) |
| S13 | `L07-35` | nhẹ | đã sửa, một phần | "Câu hỏi: Q-learning, bốn khối, Fourier đầy đủ bậc 3 trên $4$ đại lượng (${k=4^4=256,\ m=2}$), bước hằng; áp năm bước:". Đối chiếu: ghi chú dòng 1687 ($k=256$), notebook Flappy Bird ô họ đặc trưng (`four3`, $c\in\{0,1,2,3\}^4$, "Cơ sở Fourier đầy đủ bậc 3 trên 4 biến có $4^4=256$ thành phần", bốn đại lượng dẫn xuất $(\Delta x,\Delta y,v_y,\Delta y_2)$); $156$ của Lunar Lander là họ rút gọn (`L07-09`). Bỏ "bán gradient" ở đề để giữ trần 60 (bước 2 của lời giải nêu lại). Không thêm cụm "năm bước dùng lại các phân biệt đã học": dòng đầu 18 âm tiết, trang đúng 60; ghi chú diễn giả đã có ý này |
| S14 | `L07-29` | nhẹ | đã sửa | Thêm "Flappy Bird, một lần chạy: Sarsa qua $38{,}04\pm1{,}61$ ống, luật tay $34{,}30\pm1{,}30$." Số khớp ghi chú diễn giả `L07-29` và ghi chú bài giảng dòng 1201 (100 lượt kiểm tra, ± là sai số chuẩn, một lần chạy). 46 → 56 âm tiết; số dòng đính chính ở bảng Rà lại (6 → 7, vì bước 4 toàn công thức không được script đếm) |
| S15 | `storyboard.md` | nhẹ | đã sửa | K1 kiểm tra: "trên trang: không áp dụng", kiểm bằng Bài tập 07.1 (ghi chú) và 07.20 (c) (`exercises.md`). K3 thêm `X03b` câu (b), `L07-35b` bước 1. K4: vấn đề theo "Nhu cầu:" mới, `L07-17` chuyển sang cột hình thức, ứng dụng ghi đúng là ghi chú `L07-16` kèm ngoại lệ; lý do giữ `L07-13` trước `L07-14` (thứ tự ghi chú §2.1–2.2, công thức đã có ở `L07-02`). K8: ứng dụng có dòng `L07-29`. K10: nguồn §11.2 ở ghi chú. Bản đồ mạch 2 nêu chủ đề; mục từng trang của 18 trang đã sửa; bảng ngoại lệ mật độ cập nhật. `outline.md` không có dòng dẫn mạch hay câu trả lời từng mạch tương ứng, không sửa |
| B1 | `L07-10`, `L07-10b` | — | bác | Chuyển sang mạch 5 hoặc đổi thứ tự trong mạch 2: lệch nguồn tr. 31 và ghi chú §1.4, gãy liên kết `exercises.md` |
| B2 | `X02`, `X03`, `X03b` | — | bác | Đổi thứ tự `X02`/`X03` hoặc chuyển "Diễn giải:" của `X03b`: lời giải 07.11 trong `exercises.md` (dòng 388) và ghi chú dùng đúng thứ tự và câu diễn giải này |
| B3 | `L07-11b` | — | bác | Thêm câu (d): lệch Bài tập 07.3 mà `exercises.md` liên kết tới `#/2/12` |
| B4 | mạch 4, mạch 6 | — | bác | Tách mạch: vượt 5–7 mạch; mỗi mạch đã có một chủ đề chung |
| B5 | `L07-13`, `L07-14` | — | bác | Đổi chỗ: thứ tự hiện tại theo ghi chú §2.1–2.2; lý do ghi trong storyboard (ghi chú về bước, K4) |

`no-ai-slop` (Edit) cho mọi câu viết mới hoặc sửa: dòng dẫn và từ khóa `L07-M2T`, `L07-M4T`, `L07-M6T`, `L07-M7T`; ghi chú diễn giả `L07-M2T`, `L07-M6T`, `L07-M7T`, `L07-12`, `L07-14`, `L07-26`, `L07-32c`; mặt trang `L07-03c`, `L07-10`, `L07-12`, `X02`, `L07-29`, `L07-32`, `L07-32c`, `L07-34`, `L07-35`, `L07-36`, `L07-36b`, `L07-36c`; các mục storyboard. Tự kiểm theo `eval.md`: không thêm nhận định không nguồn (số Flappy Bird, $k=4^4$, $2{,}62$ đều kiểm với ghi chú, notebook hoặc tính lại); thay câu siêu ngôn ngữ ở ghi chú `L07-M7T`; một tên cho một đối tượng ("ví dụ hai mục tiêu", "ví dụ một cập nhật Monte Carlo", "bộ ba bất ổn"); không câu hỏi tu từ, không "ta thấy"/"chúng ta" trên mặt trang, không câu kết khẩu hiệu; câu ghi chú `L07-26` dạng "X: giải thích" đổi dấu hai chấm thành chấm phẩy. Không dùng điểm của bộ phát hiện AI.

Kiểm tra:
- Mật độ (`scratchpad/density.py` của phiên, cùng quy tắc `density2.py`; trước → sau trong storyboard, mục "Ngoại lệ mật độ"): mọi trang sửa ≤ 6 dòng trừ `L07-29` (7 dòng, ngoại lệ ghi ở bảng Rà lại), ≤ 20 âm tiết/dòng (dòng dẫn ≤ 25), ≤ 60 âm tiết (`L07-03c` 75 và `L07-34` 74 thuộc trần 80 đã có ngoại lệ). Ghi chú diễn giả: trang tiêu đề mạch 88–98 âm tiết; trang nội dung 103–144, riêng `L07-35` 154 (không đổi, ghi chú lời giải). So toàn deck trước và sau: chỉ các trang trong danh sách đổi số đo.
- Playwright Chromium, server tĩnh cổng 8799 (gốc kho), 1600×900 và 390×844, duyệt cả 75 trang: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài hoặc hỏng, không cuộn ngang, phím mũi tên chuyển trang; đáy nội dung mọi trang ≤ 702 px trong khung 720 (`L07-12` 661, `L07-36c` 697, `L07-32` 677); sáu trang tiêu đề mạch mang số 2.–7. trùng chỉ số ngang `#/2`–`#/7` (nhãn trang `2 . 1` … `7 . 1`). Cờ rộng ở `L07-22`, `L07-23` là cờ heuristic có sẵn, trang không sửa. Đã xem ảnh 1600×900 của các trang sửa và ảnh 390×844 của `L07-M2T`, `L07-29`.
- `git diff --check` sạch; `git diff --stat`: deck, `storyboard.md`, `review-log.md`.

### Rà lại và vòng sửa 2 (2026-10-16)

Hai vòng rà lại chỉ đọc (toán–RL; mạch lập luận) không có phát hiện mức trung bình trở lên. Điều phối viên duyệt sáu mục nhẹ R1–R6 và bác hai mục. Biên tập viên vẫn là tác tử ở trên (Agent `general-purpose`, `claude-opus-5-5`, high), `no-ai-slop` Edit cho mọi câu sửa, tự kiểm theo `eval.md`. Không commit.

| nguồn | mã | trang | mức | trạng thái | trước → sau |
|---|---|---|---|---|---|
| toán–RL | — | `L07-29` | nhẹ | đã sửa (R4) | "Flappy Bird, một lần chạy: Sarsa qua … ống, luật tay …" → "Flappy Bird, một lần chạy, $100$ lượt (trung bình $\pm$ sai số chuẩn): Sarsa $38{,}04\pm1{,}61$ ống, luật tay $34{,}30\pm1{,}30$." Căn cứ: ghi chú bài giảng dòng 1197, 1201 (dấu ± là sai số chuẩn trên $100$ lượt kiểm tra; tên "luật tay" đúng như ghi chú và notebook) và notebook Flappy Bird ô 38 ("100 lượt mỗi chính sách, cùng tập hạt giống TEST_SEED; trung bình ± SE"). Viết "sai số chuẩn" thay "SE" vì trang không có chỗ giới thiệu chữ viết tắt. Để giữ 60 âm tiết: bước 3 "chọn $A'$ theo $\pi_w$ bằng $w$ hiện tại" → "chọn $A'$ theo $\pi_w$ hiện tại" (cùng nghĩa; ghi chú diễn giả nêu $A'$ chọn bằng $w$ trước cập nhật). Số đo: 1 dòng đầu vào + 5 bước giả mã + 1 dòng ứng dụng = 7 dòng, 60 âm tiết, tối đa 15/dòng. Đính chính S14: trước đợt 6 dòng (không phải 5), sau 7 dòng (không phải 6); ngoại lệ 7 dòng ghi trong storyboard (giả mã đủ 5 bước, dưới ngưỡng 8 dòng phải tách trang) |
| toán–RL | — | `L07-12` | nhẹ | bác | Giữ $x(S_t)=(2;1)$: cùng mẫu được `L07-14` dùng lại (ví dụ chạy suốt "trạng thái hai đặc trưng"); không thêm câu |
| toán–RL | — | `L07-32` | nhẹ | đã sửa (R6) | Đếm theo quy tắc CLAUDE.md (token cách trắng, bỏ token chỉ gồm dấu câu, trừ tiêu đề, KaTeX, nhãn hình, ghi chú): 16 + 7 + 8 + 17 + 12 = 60, đúng trần; con số 62 của người rà đến từ bộ đếm khác. Rút câu không thuộc định nghĩa: "Khi đủ ba yếu tố, không có bảo đảm hội tụ chung." → "Khi đủ ba yếu tố, không bảo đảm hội tụ chung." (cách nói như hàng Sarsa, Q-learning của `L07-34`); 59 âm tiết. Định nghĩa giữ khớp Định nghĩa 07.38 |
| toán–RL | — | `X02` | nhẹ | đã sửa (R2) | xem R2 |
| mạch | R1 | `L07-10` | nhẹ | đã sửa | "Nhu cầu: Sarsa, Q-learning (Bài 06) cần $\hat q(s,a,w)=x(s,a)^\top w$; đặc trưng … cho cùng thứ tự hành động ở mọi trạng thái." → hai dòng: "Nhu cầu: thay bảng $Q(s,a)$ của Sarsa, Q-learning (Bài 06) bằng ${\hat q(s,a,w)=x(s,a)^\top w}$." và "Với ${x(s,a)=(\phi(s);\mathbf 1_a)}$, thứ tự hành động như nhau ở mọi trạng thái." Câu gợi ý một dòng dài 22 âm tiết, vượt trần 20, nên tách. 51, 4, 19 → 53, 5, 18 |
| mạch | R2 | `X02` | nhẹ | đã sửa | "Câu hỏi: mục tiêu Monte Carlo làm đối chứng cho mục tiêu Sarsa trên cùng chuyển đầu …" → "Câu hỏi: tính mục tiêu Monte Carlo trên lượt chứa chuyển đầu $(\mathrm D,0,-1,\mathrm C)$ của ví dụ một cập nhật Sarsa." (19 âm tiết). Không thêm "để đối chiếu với mục tiêu Sarsa": dòng sẽ 24 âm tiết; vai trò đối chứng còn ở cụm "của ví dụ một cập nhật Sarsa" và ghi chú diễn giả. Dữ kiện, (a)–(d), lời giải không đổi. 34, 6, 17 → 36, 6, 19 |
| mạch | R3 | ghi chú `L07-M2T`, storyboard | nhẹ | đã sửa | Ghi chú: "… dùng lại ở mạch Sarsa và Q-learning." → "… dùng lại ở mạch Sarsa và bài tập tổng hợp." (99 âm tiết). Storyboard: mục `L07-M2T` nêu `L07-27` và `L07-35`, khớp bản đồ mạch ("dùng lại ở mạch 5 và 7", không đổi). Mục S1 ở trên ghi theo bản trước vòng sửa 2 |
| mạch | R4 | `L07-29` | nhẹ | đã sửa | xem dòng toán–RL `L07-29` |
| mạch | R5 | `L07-M4T` | nhẹ | đã sửa | Từ khóa "Điểm cố định Bellman chiếu" (lặp tên mạch) → "Toán tử Bellman chiếu"; dòng từ khóa 17 → 16 âm tiết |
| mạch | R6 | `L07-32` | nhẹ | đã sửa | xem dòng toán–RL `L07-32` |
| — | C8 | ghi chú bài giảng, Ví dụ 07.7 | nhẹ | bác | Không sửa ghi chú: deck là tóm tắt của ghi chú; việc `L07-12` bỏ $w'$ không tạo mâu thuẫn với Ví dụ 07.7 |

Bảng trạng thái C1–C12 (phát hiện vòng đầu của rà soát mạch lập luận), do điều phối viên điền theo báo cáo rà lại mạch:

| mã | trạng thái |
|---|---|
| C1 | đã xử lý theo phương án A (S1, S3, R1); phương án B, C bác (B1) |
| C2 | đã xử lý (S4, R2); đổi thứ tự X02/X03 bác (B2) |
| C3 | đã xử lý (S1, S2) |
| C4 | đã xử lý (S6) |
| C5 | đã xử lý (S5, R5) |
| C6 | xử lý một phần, chấp nhận: từ khóa M7T sửa (S7); câu nối năm bước không đưa lên L07-35 vì trang đúng trần 60, ý đã có trong ghi chú L07-35 và M7T |
| C7 | đã xử lý (S7) |
| C8 | trên deck đã xử lý (S8); không sửa Ví dụ 07.7 của ghi chú bài giảng (bác, xem bảng trên) |
| C9 | đã xử lý (S15) |
| C10 | bác, lý do ở storyboard (công thức đã có ở L07-02; thứ tự theo ghi chú §2.1–2.2) |
| C11 | đã xử lý (S9, S10, R6) |
| C12 | đã xử lý (S11) |

Kiểm sau vòng sửa 2:
- Mật độ (`scratchpad/density.py`): `L07-10` 53, 5, 18; `X02` 36, 6, 19; `L07-M2T` 40, dòng dẫn 24, ghi chú 99; `L07-M4T` 36; `L07-29` 60, 7 dòng (1 + 5 bước + 1), 15/dòng; `L07-32` 59, 5, 17.
- Playwright Chromium, cổng 8799, 1600×900 và 390×844, đủ 75 trang, đợi 1,2 s sau `Reveal.slide` trước khi chụp: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài hoặc hỏng, không cuộn ngang; đáy nội dung `L07-10` 647, `L07-29` 651, `X02` 595, `L07-32` 677 (khung 720); sáu trang tiêu đề mạch số 2.–7. trùng `#/2`–`#/7`. Đã xem ảnh 1600×900 của `L07-10`, `X02`, `L07-29`, `L07-M4T`, `L07-32` và 390×844 của `L07-29`.
- `git diff --check` sạch.

### Quyết định của điều phối viên (2026-10-16, chủ đề mạch và gắn kết trang)

- Tác tử (bằng chứng: lời gọi công cụ `Agent` của phiên chính, `subagent_type: general-purpose`, `model: opus`, `effort: high`): rà soát mạch lập luận và rà soát sư phạm–sinh viên (chỉ đọc, chạy song song; mỗi tác tử được nối lại bằng `SendMessage` cho vòng rà lại, rà mạch giữ vai mạch, rà sư phạm nhận vai toán–RL trên các trang đổi); biên tập viên (ghi tệp, hai vòng). Điều phối viên: phiên chính claude-opus-5-5, không phải Fable 5.1 medium như `CLAUDE.md` quy định; người dùng yêu cầu rõ ngày 2026-10-16 "cứ dùng Opus 5.5 làm điều phối", ghi là ngoại lệ.
- Duyệt của điều phối viên: đối chiếu các dòng deck mà hai báo cáo trích (26, 34, 42, 78, 81, 85, 92, 93) với tệp, khớp; đọc `git diff --word-diff` của deck sau vòng 1 và vòng 2; tính lại $1+0{,}9\cdot1{,}8=2{,}62$ và $k=4^4=256$ trùng báo cáo toán–RL. Kiểm Playwright độc lập (cổng 8799, đợi 1,2 s sau `Reveal.slide`): vòng 1 trên 16 trang đổi, vòng 2 trên `L07-10`, `X02`, `L07-29`, `L07-32`, `L07-M4T`, `L07-M2T`, cả 1600×900 và 390×844: 0 lỗi console, 0 `.katex-error`, 0 yêu cầu ngoài, không cuộn ngang, đáy nội dung ≤ 709/720 (`L07-36c`, có từ trước). Ảnh đã xem: `L07-M2T` (hai cỡ), `L07-10`, `L07-12`, `X02`, `L07-29`, `L07-32`, `L07-36c` ở 1600×900.
- Trả lời câu hỏi người dùng: cả 7 mạch có chủ đề chính; không trang nào lạc hẳn mạch; bốn trang phục vụ yếu (`L07-10`, `L07-10b`, `X02`, `X02b`) đã được nối rõ vào mạch bằng sửa chữ, không chuyển trang; trang tiêu đề mạch 2, 4, 6, 7 nêu lại chủ đề cho đúng.
- Ngoại lệ chấp nhận: `L07-29` 7 dòng (1 + 5 bước giả mã + 1 dòng ứng dụng), 60 âm tiết, ghi trong storyboard.
- Quyết định: **chấp nhận** cả hai vòng biên tập; vị trí trang, `data-slide-id`, liên kết `#/N/k` trong `exercises.md` không đổi; ghi chú bài giảng và bài tập không cần đồng bộ (không đổi ký hiệu, giả thiết, ví dụ hay thứ tự khái niệm). Chưa commit: chờ người dùng đồng ý (ngoài quy trình `prompt_lecture_note_deck.md`).

## Siết ghi chú theo chuẩn 2026-11 (2026-11-08)

Quy trình: `prompt_tighten_lecture_notes.md`. Chuẩn: `AGENTS.md`, `CLAUDE.md` học phần, `../CLAUDE.md` mục "The author's voice", `no-ai-slop` (Edit cho biên tập, Detect cho rà soát). Phạm vi ghi: `materials/lec-07/lecture-note.md`, `planning/lec-07/outline.md`, tệp này.

**Quyết định của người dùng ghi nhận ở đợt này:**

- Bỏ mục "Bản đồ chủ đề" khỏi ghi chú (2026-11-04; mở rộng cho mọi ghi chú và ghi vào nguyên tắc 2026-11-08, commit `87b8295`). Phân loại bốn nhóm chuyển sang `outline.md`, mục "Phân loại chủ đề (chuyển từ ghi chú, 2026-11-08)", 18 hàng.
- Trần độ dài nới từ 20 000 lên 30 000 từ (2026-11-08), thay mốc của `AGENTS.md`.

### Tác tử (theo lời gọi công cụ)

| Vai trò | Loại | Mô hình | Effort | Ghi tệp |
|---|---|---|---|---|
| Rà văn phong và giọng tác giả (`no-ai-slop` Detect) | general-purpose | opus (Opus 5.5) | high | không |
| Rà chuẩn giáo trình | general-purpose | opus | high | không |
| Rà độ chính xác toán học và Học tăng cường | general-purpose | opus | high | không |
| Biên tập viên duy nhất (`no-ai-slop` Edit), hai vòng | general-purpose | opus | high | ghi chú, outline |
| Kiểm tra lại độ chính xác | general-purpose | opus | high | không |
| Kiểm tra lại mạch viết và kết nối | general-purpose | opus | high | không |

Điều phối viên (phiên chính, Opus 5.5) không soạn, không rà, không biên tập.

### Phát hiện và quyết định

**Rà toán:** 0 chặn bàn giao, **2 nghiêm trọng**, 3 trung bình, 8 nhẹ.

Đã tính lại mọi $A$, $b$, $w_{TD}$, kiểm tra điểm cố định, chặn sai số ($3{,}02\le5{,}26\le10$ ở Ví dụ 07.11), Bổ đề 07.27, Mệnh đề 07.28, ví dụ phân kỳ kiểu Baird, mọi cập nhật tính tay và mọi số liệu notebook.

Tất cả **chấp nhận**:

- **M4 (nghiêm trọng): "1 896 ô được ghé".** Hai notebook đều đúng nhưng đếm trên dữ liệu khác nhau:
  - notebook Bài 07 (ô 23 lọc `e["terminated"]`) đếm $1\,896$ ô trên $1\,958$ lượt kết thúc thật;
  - notebook Bài 05 đếm $1\,935$ ô trên cả $2\,000$ lượt.

  Ghi chú sai ở chỗ ghép $1\,896$ với "2 000 lượt, 546 869 chuyển". Điều phối viên đã kiểm hai notebook và chọn **phương án B**: giữ $1\,896$ và $7\,320$, sửa phần mô tả dữ liệu (lượt kết thúc thật; "số ô không có lợi tức đầy đủ nào"), thêm một câu về con số $1\,935$ của Bài 05.
- **M2 (nghiêm trọng): quy tắc phá hòa của ε-tham lam.** Ghi chú dùng "quy tắc phá hòa cố định", trong khi Định nghĩa 06.3 và cả hai notebook chia đều $1-\varepsilon$ cho các hành động đồng hạng. Đã sửa nhất quán ở tiên quyết, Mệnh đề 07.8(b) (nay nói *tập* hành động tham lam như nhau ở mọi trạng thái), Định nghĩa 07.31, Mệnh đề 07.32, Thuật toán 07.33 và 07.36. Tiêu đề khối giữ nguyên.
- **M8 (trung bình):** lý do "bán gradient không phải gradient" sai cho Ví dụ 07.11 ($d=1$). Tiêu chí đúng: trường $w\mapsto b-Aw$ là gradient khi và chỉ khi $A$ đối xứng. Phản ví dụ chu trình ba trạng thái: $A_{12}=-0{,}3\ne0=A_{21}$. Đã sửa.
- **M1 (trung bình):** dẫn $q_*=\max_\pi q_\pi$ bằng Định nghĩa 04.19, Định lý 04.25(b), Mệnh đề 03.22, kèm điều kiện.
- **M3:** giữ $\pi_b$ (vì $b=\Phi^\top D r_\pi$ trong chương này) và ghi tương ứng với $b$ của Bài 06.
- **M10:** trọng số $d_\pi$, dữ liệu theo chính sách. Phần chứng minh tùy chọn **bị bác bỏ**.
- **Các mục nhẹ:** M5–M7, M9, M11–M13.

**Rà văn phong:** 90 phát hiện; 0 chặn bàn giao, 9 nghiêm trọng (câu "chưa phải định nghĩa" ở 132, 139, 264, 335, 473, 746, 858, 1093, 1292), 16 trung bình, 65 nhẹ.

- Các mẫu chính:
  - năm kết mục cùng khuôn "Như vậy … Tuy nhiên … Trong Mục N+1";
  - 23 dẫn chiếu "Mục k";
  - danh sách bài tập lặp ba lần;
  - "một lần chạy đã nhúng" lặp 13 lần;
  - nhãn quy trình "Bảng thử nghiệm khi soạn" hiện trên trang của sinh viên;
  - khẳng định Baird lặp bảy lần.
- Tất cả **chấp nhận**. Quyết định riêng:
  - Giữ tiêu đề "Tình huống áp dụng và ứng dụng" (AGENTS), chỉ đổi nhãn khối liên hệ.
  - Nhãn quy trình đổi thành "bảng thử nghiệm sơ bộ chọn cấu hình".

**Rà chuẩn giáo trình:** 52 phát hiện; 0 chặn bàn giao, 0 nghiêm trọng, 17 trung bình, 35 nhẹ. Tất cả **chấp nhận**.

- Các điểm chính:
  - dòng 27 và 686 dẫn sai "Bài 05, Mục 2" cho Robbins–Monro;
  - Ví dụ 07.13, 07.14 và Bài tập 07.11 chưa tự chứa dữ kiện;
  - Tình huống 07.1, 07.2 thiếu dữ kiện cấu hình ($J_{\mathrm{kt}}$, $c$, lịch $\varepsilon$, $\gamma$, $K$, $w_0$) và thiếu dòng kiểm tra lại;
  - tóm tắt theo mục chỉ ghi tên;
  - $y$, $z$, $K$ mang hai nghĩa, nay liệt kê ngoại lệ sau bảng ký hiệu.
- Số trang nguồn: giữ một chỗ cho mỗi kết quả phát biểu không chứng minh (AGENTS), bỏ các lần lặp.

**Kiểm tra lại, độ chính xác:** 0 chặn, **1 nghiêm trọng**, 1 trung bình, 9 nhẹ. Tất cả **chấp nhận** và đã sửa:

- **A1:** câu mới ở Tình huống 07.2 gán cấu hình của lần chạy `four3` ($K=4\,000$, $\varepsilon$ giảm trong $1\,200$ lượt) cho cả `poly2`. Các số của `poly2` thật ra lấy từ bảng thử nghiệm sơ bộ ($K=8\,000$, ba hạt giống). Đã tách hai cấu hình; điều phối viên đã kiểm ô 27 của notebook.
- **A2:** "số ô không có mẫu" thành "số ô không có lợi tức đầy đủ".
- **A4:** $J_{\mathrm{kt}}$ chỉ tính trên $493$ trong $500$ lượt kiểm tra kết thúc thật.
- **A3, A5–A11:** sửa nhẹ.

**Kiểm tra lại, mạch viết:** 0 chặn, 0 nghiêm trọng, 2 trung bình, 10 nhẹ. Tất cả **chấp nhận** và đã sửa, trừ **F12 bác bỏ** (tùy chọn, nội dung bảng của Nhận xét 07.40):

- **F1:** câu nối còn ở hai phía ranh giới Mục 1–2.
- **F2:** gạch Bài 08 nói các cơ chế của DQN "giảm bất ổn của bộ ba", trái với Bài 08: replay và mạng mục tiêu giữ nguyên cả ba yếu tố. Đã sửa.
- **F3–F11:** sửa nhẹ.

Không còn phát hiện chặn bàn giao hay nghiêm trọng nào mở.

**Độ lệch và nguồn, chuyển từ thân bài vào đây:**

- "Bài giảng gốc (trang 31) có một đặc trưng điều hướng cùng kiểu."
- "Định lý sau là phát biểu của bài giảng gốc (trang 34) với đủ giả thiết; nó cần Mệnh đề 07.14 cho hướng trung bình và Bổ đề 07.16 cho điểm đích."
- "Bài giảng gốc (trang 34) nêu ba điều kiện: iid, đặc trưng bị chặn, Robbins–Monro."
- "Phiếu bài tập gọi ba mẫu là liên tiếp; nhưng mẫu 1 có hành động kế tiếp $0$ tại $\mathrm C$, còn mẫu 2 thực hiện hành động $1$ tại $\mathrm C$, nên ở đây coi ba mẫu là độc lập."
- "Thuật toán sau được bổ sung theo quy trình của hai notebook; bài giảng gốc (trang 38) chỉ nêu mục tiêu."
- "Mục tiêu (5.1) không khẳng định $\hat q$ hội tụ tới $q_*$ (bài giảng gốc, trang 41)."
- "**Kiểm tra lại.** Chỉ (c) đủ ba yếu tố, phù hợp với bài giảng gốc (trang 37, 41)."
- "Với bài toán theo lượt có một kết quả tương tự với chặn khác (Sutton và Barto, 2018, §9.4, tr. 208; Bertsekas và Tsitsiklis, 1996)."
- Các ghi "Bài tập tuần 7" trong đề bài tập đã chuyển vào mục tài liệu tham khảo.

### Số liệu và đối chiếu

- Số từ (`count_note_words.py 07`, cột prose): **17 058 → 16 841** (raw 20 806 → 20 708).
- Khối có số hiệu: 94 dòng tiêu đề trùng khít trước và sau. 18 chú thích `note-topic-id` giữ nguyên. Số hiệu mục `## 1.`–`## 6.` không đổi. Tác tử mạch viết đã kiểm các dẫn chiếu từ Bài 08 ("Bài 07, Mục 1", "Mục 5"; 07.1, 07.2, 07.21, 07.29, 07.35–07.39) và Bài 09 (gạch "Xác suất").
- Grep "chưa phải", "đây mới là", "Bản đồ chủ đề": 0. `git diff --check`: sạch.

### Lệch cần đồng bộ (không sửa trong đợt này)

- **Mô tả dữ liệu của "1 896 ô"** (M4): con số giữ nguyên, chỉ phần mô tả dữ liệu cần sửa.
  - Deck, trang L07-04: mặt trang và ghi chú diễn giả.
  - `exercises.md`, dòng 38 và 53.
  - Ghi chú Bài 08, Ví dụ 08.1: ghi "Trên 2 000 lượt … 1 896 ô". Cần ghi là trên $1\,958$ lượt kết thúc thật, hoặc đổi sang $1\,935$ ô trên toàn bộ $2\,000$ lượt.
- **Deck, quy tắc phá hòa:** trang L07-26 (ghi chú diễn giả) và L07-10 vẫn mô tả "quy tắc phá hòa cố định" (M2).
- **Deck, bán gradient:** ba chỗ nói bán gradient "không giảm một mất mát cố định" mà thiếu "nói chung" (M8).
- **`outline.md`:** thuật ngữ "phá hòa" trong outline lệch với Định nghĩa 07.31 mới.
- **Tên tiếng Anh của bộ nhớ phát lại:** nay thống nhất "(replay memory, experience replay)" ở Bài 06 và 07; Bài 08 chỉ ghi "experience replay".

### Kiểm tra trình duyệt (điều phối viên)

Máy chủ tĩnh cổng 8782, Playwright, viewer `material-viewer.html?doc=materials/lec-07/lecture-note.md&deck=lecture-07-xap-xi-ham.html`:

- 1600×900, 390×844 và chế độ in: 0 lỗi console hoặc trang, 0 request lỗi hoặc ra ngoài, 0 `.katex-error`, không tràn ngang trang, không còn `:::` sót.
- Ở 390 px, 22 công thức hiển thị cuộn ngang trong khung (trước sửa: 26). Đó là quan hệ đơn, và phép tính có nhãn chữ.
- Nhãn `\tag` đè lên công thức rộng ở 390 px. Đây là lỗi CSS có sẵn của viewer, đã ghi ở Bài 03.
- Điều phối viên đã xem ảnh chụp.

`no-ai-slop`: biên tập viên tự kiểm `eval.md` (Edit) trên mọi câu sửa; tác tử mạch viết kiểm Detect trên câu mới.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-07)`.

## Rà soát ghi chú vòng hai (2026-11-08)

Goal của người dùng: "rà soát ghi chú các bài của rl-plan 01–10 về nội dung, bố cục, văn phong theo các nguyên tắc đã thiết lập". Người dùng chọn đi đủ vòng, commit và push từng bài. Trần độ dài của học phần là 30 000 từ prose (người dùng nới 2026-11-08).

**Tác tử** (lấy từ lời gọi công cụ): mọi vai đều là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Ba rà soát chỉ đọc, song song: văn phong (`no-ai-slop` Detect); chuẩn giáo trình; toán/RL.
- Một biên tập viên (`no-ai-slop` Edit).
- Hai kiểm tra lại chỉ đọc.

**Rà soát:**

| Vai | Chặn | Nghiêm trọng | Trung bình | Nhẹ |
|---|---:|---:|---:|---:|
| Văn phong | 0 | 0 | 7 | 41 |
| Chuẩn giáo trình | 0 | 0 | 9 | 19 |
| Toán/RL | 0 | 0 | 1 | 4 |

**Quyết định của điều phối viên:**
- **Chấp nhận mặc định** mọi phát hiện, trừ các mục dưới đây.
- **G14, chấp nhận:** viết $\hat A=\sum_t x(S_t)\big(x(S_t)-\gamma x(S_{t+1})\big)^\top$ và $\hat b=\sum_t R_{t+1}x(S_t)$ của LSTD tại chỗ được gọi tên. Điều phối viên đã đối chiếu dạng chuẩn; quy ước trạng thái kết thúc khớp notebook (kiểm tra lại đã xác nhận).
- **G20, chấp nhận:** Sarsa với chính sách cố định hội tụ như TD(0), dưới các giả thiết của Định lý 07.29 áp cho chuỗi cặp trạng thái–hành động.
- **Sửa câu "Bài 09–11 dùng TD":** câu này sai, vì Bài 09 không dùng TD.
- **Bổ sung:**
  - Lời giải Bài tập 07.9 trả lời đủ ba tiêu chí.
  - Chứng minh của Mệnh đề 07.26 và 07.28 chia thành bước có nhãn.
  - Công thức Sarsa bán gradient (4.1).
  - Câu đọc (1.4).
- **Lặp ý:** "Q-learning có phản ví dụ phân kỳ" (6 lần), "(3.2) không là hạ gradient" (3 lần), "sai số không giảm khi thêm dữ liệu" (3 lần). Mỗi ý giữ một lần đầy đủ.
- **"Bài tập tuần 7"** ở Ví dụ 07.12: đã chuyển vào tài liệu tham khảo.
- **S7, không áp dụng:** biên tập viên đã thử gộp, đo ở 390 px thấy tràn khung nên hoàn lại.
- **M4, M5:** chỉ ghi lệch.

**Kiểm tra lại:**
- Độ chính xác: 0 chặn, 0 nghiêm trọng, 2 trung bình, 3 nhẹ.
  - A3: hiệu $2\,190{,}1-1\,481{,}0$ "đến từ sai số ước lượng", không phải chính sai số ước lượng.
  - A4 (trùng F1): bỏ "(Thuật toán 07.15)" khỏi vế hội tụ khi mẫu độc lập.
- Mạch viết: 0 chặn, 0 nghiêm trọng, 1 trung bình, 6 nhẹ.
- Tất cả được chấp nhận và đã sửa.
- Các dẫn chiếu từ Bài 08–11 tới Bài 07 vẫn trỏ đúng.

**Số liệu:**
- Prose 16 841 → 16 923. Phần tăng đến từ lời giải 07.9, $\hat A$/$\hat b$, công thức (4.1) và các kết mục.
- 127 dòng tiêu đề khối và mục trùng khít trước và sau.
- 18 `note-topic-id` giữ nguyên. `git diff --check`: sạch.

**Lệch cần đồng bộ (không sửa):**
- Hai notebook Bài 07 dẫn số mục cũ của ghi chú ở 21 chỗ ("mục 12.5", "mục 10.4", …), trong khi ghi chú hiện chỉ có Mục 1–6 (M4).
- `exercises.md` dùng 1 612,8, ghi chú dùng 1 622,2; đây là hai cách tính LSTD khác nhau (M5).
- `exercises.md` Bài tập 07.11 còn ghi "Dùng (3.2)", ghi chú nay ghi "Dùng (4.1)".
- Ghi chú 07 L25 lệch nhẹ với Định nghĩa 03.26 sau sửa M2 của Bài 03.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8783, 1600×900, 390×844 và chế độ in.
- 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang.
- Lỗi CSP script nội tuyến đến từ môi trường kiểm tra (cũng có ở Bài 11, vốn không bị sửa). Ở 390 px, 22 công thức hiển thị cuộn trong khung.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-07)`.


## Rà câu rào đón và diễn giải (2026-11-09)

Yêu cầu của người dùng: "Duyệt xem còn câu rào đón nào không trong các ghi chú", "Hãy sửa", rồi "Đọc lại các phần diễn giải, ví dụ, xem có những giải thích lòng vòng, dài dòng, câu phủ định kép, … thì sửa luôn"; "Commit và push 1 lần thôi" (một commit chung cho mười bài, thay quy tắc mỗi bài một commit). Các nguyên tắc rà soát được ghi vào `../CLAUDE.md` mục "The author's voice" (2026-11-09); `AGENTS.md` dòng 410 sửa theo: đoạn quy ước đọc không ghi câu miễn trừ về nguồn số liệu.

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Rà rào đón chỉ đọc (`no-ai-slop` Detect), một tác tử cho hai bài.
- Rà diễn giải chỉ đọc (Detect), một tác tử cho mỗi bài.
- Biên tập viên (Edit): một tác tử cho câu rào đón của mọi bài, một tác tử cho diễn giải của mỗi bài.
- Kiểm tra lại chỉ đọc (độ chính xác, mạch, KaTeX), một tác tử cho mỗi bài.

**Câu rào đón đã sửa:** 2 (L86 câu "số liệu sư phạm tự xây dựng"; L1082 "xu hướng thường gặp").

**Diễn giải và ví dụ** (lòng vòng, dài dòng, phủ định kép, cấu trúc khó theo, lời thay công thức): 38 (10 trung bình, 28 nhẹ); C07-30 đã kiểm với notebook Flappy Bird (hàng `four3`: Q-learning 36,3 ± 1,4; Sarsa 35,0 ± 3,6). Điều phối viên chấp nhận mặc định câu thay; biên tập viên được điều chỉnh khi câu thay làm mất con số, điều kiện hay dẫn chiếu, hoặc thêm khẳng định.

**Kiểm tra lại:** 0 chặn bàn giao, 0 nghiêm trọng; 4 (1 trung bình về L86 bị bác, quyết định của người dùng; 3 nhẹ đã sửa).

**Nguồn số liệu tự xây dựng** (chuyển từ thân bài vào đây theo quy tắc mới): các bộ số của ví dụ không lấy từ bài giảng gốc hay notebook là do người soạn xây dựng để tính tay.

**Số liệu:** prose 16 923 → 16 840. Khối có số hiệu và tiêu đề mục trùng khít HEAD; `note-topic-id` giữ nguyên; `git diff --check` sạch.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8783, 1600×900, 390×844 và chế độ in: 0 `.katex-error`, 0 `:::` sót, 0 request lỗi hoặc ra ngoài, không tràn ngang trang; lỗi CSP script nội tuyến đến từ máy chủ xem trước.

Quyết định của điều phối viên: **chấp nhận**; commit chung `fix(materials): …`.


## Rà nhẹ theo quy tắc 2026-11-09 và làm lại tệp bài tập từ giáo trình (2026-11-12)

Yêu cầu của người dùng: "rà math-4-AI 10–14 và rl-plan 01–10: chỉ cần một lượt nhẹ, gồm rà theo quy tắc 09/11 và làm lại exercises.md từ giáo trình", rồi "chỉ làm lecture note và exercise" (không sửa deck).

**Tác tử** (lấy từ lời gọi công cụ): mọi vai là `Agent`, `subagent_type: general-purpose`, `model: opus` (Claude Opus 5.5), `effort: high`.
- Người rà chỉ đọc (`no-ai-slop` Detect), sau đó cũng tác tử đó làm biên tập viên (`no-ai-slop` Edit), tiếp tục bằng `SendMessage` để giữ ngữ cảnh.
- Người kiểm tra độc lập chỉ đọc (tác tử mới): đối chiếu đề với PDF, giải lại mọi bài trước khi đọc lời giải, rà các hunk đã đổi của ghi chú; sau đó kiểm lại phần đã sửa.

**Rà ghi chú:** 23 phát hiện (0 chặn bàn giao, 3 nghiêm trọng, 2 trung bình, 18 nhẹ). Nghiêm trọng: mục tiêu (dòng 9–14, 16) còn dẫn 07.20–07.25 của tệp cũ và nói tệp lặp bài của ghi chú; dòng 1782 dẫn phiếu tuần tới 07.20, 07.22 sẽ đổi nghĩa. Trung bình: dòng 284 "chỉ khi" trong khi tính Markov chỉ là điều kiện đủ (mâu thuẫn dòng 1771); bảng dòng 1078 rào đón "thường". Điều phối viên chấp nhận: cả 23; dòng 284 viết thành điều kiện đủ.

**Nguồn bài tập:** Sutton và Barto (2018), ấn bản 2 (PDF, SHA-256 2dd0d71d…), đề đối chiếu PDF. Chín bài 07.20–07.28: SB 9.1, 9.2, 9.3, 9.5, 9.6, 9.7, 11.4, 10.1, 10.2; 11.4 dẫn Bổ đề 07.16 ở bước trùng. SB 11.3 bị bỏ (sách không cho đặc trưng hành động của phản ví dụ Baird); 6.11, 6.12 thuộc Bài 06. Mọi bài cũ (8 bản lặp, 6 bài tự dựng) bị bỏ; không bài nào chuyển về ghi chú.

**Kiểm tra độc lập:** 0 chặn bàn giao, 0 nghiêm trọng, 2 trung bình (07.27(c): "một hành động hằng không thực hiện được hai giai đoạn" vượt mô tả sách, viết lại thành lập luận có điều kiện, đề chép thêm phương trình chuyển động SB tr. 245, kết luận ba hành động hằng không tới đích xác nhận bằng mô phỏng; ghi chú dòng 282/1764 thiếu "không bỏ lượt nào", 493/500 lượt), 9 nhẹ (07.23 thiếu số hạng $0{,}9^k\hat v_0$); không lời giải sai. Điều phối viên chấp nhận mọi phát hiện; biên tập viên sửa; kiểm lại: đạt sau hai lượt; lượt hai sửa $x$ hai nghĩa ở 07.27 (vị trí đổi thành $p_t$), khoảng $[-0{,}6,-0{,}4)$ như sách, và câu Kiểm tra lại.

**Mục tiêu chỉ có bài trong ghi chú:** mục tiêu 3 (gradient đầy đủ và bán gradient). **Ngoài phạm vi, chỉ ghi nhật ký:** `lec-08/exercises.md` cũ dẫn "Bài tập 07.20" (tệp đó được viết lại cùng lượt); deck trang `L07-36f` còn bộ 14 bài cũ, trang `L07-25` còn "Phương sai thường…".

Bản trước khi sửa: bản cũ trong lịch sử git, `scratchpad của phiên, rl-07-ex-before.md`.

### Số hiệu cũ → mới

| Cũ | Vị trí cũ | Mới |
|---|---|---|
| 07.1–07.19 | ghi chú | giữ nguyên số, vị trí, đề và lời giải |
| 07.3, 07.5, 07.7, 07.8, 07.10, 07.11, 07.13, 07.14 | bản chép lại trong `exercises.md` | bỏ khỏi `exercises.md`; bài gốc trong ghi chú giữ số |
| 07.20 Giới hạn của bảng tra và hai lợi ích của xấp xỉ hàm | `exercises.md` | bỏ (số 07.20 dùng lại) |
| 07.21 Bốn dãy bước học và tổng bước hữu hạn | `exercises.md` | bỏ (số dùng lại) |
| 07.22 Điểm dừng trung bình của TD(0) tuyến tính | `exercises.md` | bỏ (số dùng lại) |
| 07.23 Q-learning bán gradient trên mảnh MDP hai trạng thái | `exercises.md` | bỏ (số dùng lại) |
| 07.24 Bước học Robbins–Monro trên Lunar Lander [Lập trình] | `exercises.md` | bỏ (số dùng lại) |
| 07.25 Phân biệt phân kỳ với chính sách kém trên Flappy Bird [Lập trình] | `exercises.md` | bỏ (số dùng lại) |

Không bài nào chuyển về ghi chú.

### Tệp bài tập mới (Sutton và Barto, 2018)

| Số | Bài sách | Mục, trang | Mức | Mục tiêu |
|---|---|---|---|---|
| 07.20 | 9.1 | §9.4, tr. 209 | nhận biết | 1 |
| 07.21 | 9.2 | §9.5.1, tr. 211 | nhận biết | 1 |
| 07.22 | 9.3 | §9.5.1, tr. 211 | nhận biết | 1 |
| 07.23 | 9.5 | §9.6, tr. 223 (lưới ô §9.5.4, tr. 217) | tính toán | 1, 2 |
| 07.24 | 9.6 | §9.6, tr. 223 ((9.7) tr. 202) | chứng minh | 1, 2 |
| 07.25 | 9.7 | §9.12, tr. 237 (đơn vị logistic §9.7, tr. 224) | tính toán | 2 |
| 07.26 | 11.4 | §11.6, tr. 275 | chứng minh | 4 |
| 07.27 | 10.1 | §10.2, tr. 248 (Ví dụ 10.1, tr. 244–246) | vận dụng | 2, 6 |
| 07.28 | 10.2 | §10.2, tr. 248 ((6.9) §6.6, tr. 133) | vận dụng | 2, 5 |

Mục tiêu 3 không có bài sách trong tệp; dựa vào Bài tập 07.4, 07.5, 07.7 của ghi chú.

### Dẫn chiếu đã cập nhật trong phạm vi

- `lec-07/lecture-note.md` dòng 9–14 (danh sách "tệp bài tập:" của mục tiêu), dòng 16 (mô tả tệp bài tập), mục "Bài tập củng cố" (bỏ câu "Năm bài 07.15–07.19 …"), tài liệu tham khảo "Bài tập tuần 7" (bài 1 → Mục 1.1–1.2; bỏ "và 07.22").

### Dẫn chiếu ngoài phạm vi còn dùng số cũ (không sửa)

| Tệp | Dòng | Nội dung | Ghi chú |
|---|---|---|---|
| `2627-1/materials/lec-08/exercises.md` | 38, 39, 593, 910 | "Bài tập 07.20" (quan sát Lunar Lander, Flappy Bird) | Theo quyết định: không sửa, tệp đang được người khác viết lại. Nội dung tương ứng nay ở ghi chú Bài 07, Mục 1 (dòng 90) và Ví dụ 07.1, 07.4. Số 07.20 nay là SB 9.1. |
| `2627-1/lecture-07-xap-xi-ham.html` | 109 | Trang "Bài tập về nhà và tài liệu đọc": bảng `Mạch \| Bài tập` ("07.3, 07.20; …", "07.5, 07.21, 07.24; …", "07.7, 07.8, 07.22, 07.24; …", "07.10, 07.11, 07.25; …", "07.13, 07.14, 07.23, 07.25") và ghi chú diễn giả ("Bộ bài tập gồm mười bốn bài … 07.20–07.23 là bài mới; 07.24 và 07.25 là bài lập trình …") | Deck ngoài phạm vi; lệch với tệp mới. Bảng đúng theo tệp mới: mạch 2: 07.20–07.22; 3: 07.23–07.26; 5: 07.27, 07.28; 6: 07.28. |
| `2627-1/lecture-07-xap-xi-ham.html` | 20 | Ghi chú diễn giả mục tiêu: "Mục tiêu 4: Bài tập 07.8, 07.9, 07.17", "Mục tiêu 6: Bài tập 07.6, 07.19" | Lệch có sẵn với ghi chú (MT4 có 07.6; MT6 là 07.18, 07.19); không liên quan tới số mới. |
| `2627-1/planning/lec-07/outline.md` | 9, 19, 22, 23, 24, 68, 70 | mô tả "sáu bài mới 07.20–07.25"; "tệp bài tập: 07.20" …; "bài 1 là Bài tập 07.20", "bài 5 đầy đủ là Bài tập 07.22 của `exercises.md`" | planning, ngoài phạm vi. |
| `2627-1/planning/lec-07/storyboard.md` | 27 | "Bài tập 07.20 (c) của `exercises.md`" | planning, ngoài phạm vi. |
| `2627-1/planning/lec-07/review-log.md`, `revision-plan-2026-10-12.md` | nhiều dòng | nhật ký lịch sử dùng số cũ | không sửa (lịch sử). |

Các số hiệu khối khác trùng dạng 07.2x (Mệnh đề 07.20, 07.25; Định nghĩa 07.21, 07.24; Thuật toán 07.22; Nhận xét 07.23) dùng bộ đếm riêng, không đổi; lec-08, lec-10 dẫn chúng đúng.

**Số liệu:** ghi chú 20753 âm tiết (`wc -w`); `git diff --check` sạch; mỗi `exercise` có đúng một `hint` và một `solution`.

**Kiểm tra trình duyệt (điều phối viên):** cổng 8812, 1600×900 và 390×844, mở mọi khối khi đo: 0 `.katex-error`, 0 `:::` sót, 0 lỗi console (trừ CSP của reloadserver), 0 request lỗi, không tràn ngang trang. Tệp bài tập: 0/24 công thức tràn khung ở 390 px.

Quyết định của điều phối viên: **chấp nhận**; commit `fix(materials-07): rà theo quy tắc 2026-11-09, làm lại bài tập từ Sutton–Barto`.


## Rà soát deck theo quy tắc deck hiện hành và đối chiếu ghi chú bài giảng (2026-11-13)

**Bối cảnh.** Yêu cầu người dùng (2026-11-13): kiểm deck 01–10 xem deck nào chưa tuân thủ nguyên tắc deck mới và chưa khớp ghi chú bài giảng, ghi bảng phát hiện đầy đủ vào `review-log.md` của từng bài. Deck 07 sửa nội dung lần cuối ngày 2026-11-06; ghi chú được rà theo quy tắc 2026-11-09 và `exercises.md` được làm lại, đánh số lại ngày 2026-11-12. Đợt này chỉ đọc: kiểm deck theo `AGENTS.md` §"Mẫu RevealJS bắt buộc" đến §"Tiêu chuẩn trang chiếu và ghi chú", các mục "Course-specific rules", "Writing" và "Deck structure and content" của `CLAUDE.md` học phần, mục "The author's voice" của `../CLAUDE.md`, rồi đối chiếu với `materials/lec-07/`. Deck chưa được sửa.

**Tác tử (theo lời gọi công cụ).** Vai trò: rà soát chỉ đọc, gộp năm góc nhìn (sinh viên và mật độ, chuyên gia Học tăng cường, độ chính xác toán/thuật toán, phê bình học thuật–sư phạm với `no-ai-slop` chế độ Detect, mạch và liên kết); một tác tử cho Bài 07; loại `general-purpose`, mô hình `opus` (Opus 5.5), effort `high`. Không ghi tệp, không commit. Điều phối viên chạy trước một lượt quét cơ học (`deck_check.py`: mật độ, console, KaTeX, tràn khung ở 1600×900 và 390×844; script quét cấu trúc: số mạch, trang tiêu đề mạch, `<style>`, `style=""`, ghi chú diễn giả, dải số bài tập) và giao kết quả cho tác tử kiểm lại.

**Quét cơ học.** 75 trang, 7 mạch, mỗi mạch 2–7 có một trang tiêu đề mạch; 75/75 trang có ghi chú diễn giả; 0 `<style>`, 0 `style=""`; 0 lỗi console, 0 request lỗi, 0 `.katex-error`; cỡ chữ nhỏ nhất 0,94. Vượt trần: L07-03b (8 dòng), L07-03c (71), L07-29 (7 dòng), L07-36d (71, 7 dòng), đều có ngoại lệ trong storyboard; L07-34 (64) là bảng so sánh, trần 80. Cờ OVERFLOW ở L07-22, L07-23 (đuôi `\underbrace`, `\sqrt`): dương tính giả, ảnh chụp không thấy tràn.

**Kết luận:** cần sửa. Trang L07-36f giữ bảng `Mạch | Bài tập` và ghi chú diễn giả của bộ 14 bài cũ; hàng "Phương sai: thường lớn hơn / thường nhỏ hơn" của L07-25 trái Nhận xét 07.30; bốn lệch đã ghi ở bảng 2026-11-08 ("1 896 ô", "quy tắc phá hòa cố định", "không giảm mất mát cố định" thiếu "nói chung", ánh xạ mục tiêu → bài tập) chưa sửa trên deck.

**Điều phối viên kiểm lại:** bảng L07-36f (html:109) so với ex:8–13 (mạch 2 "07.20–07.22; ghi chú: 07.1–07.3" … mạch 7 "ghi chú: 07.15–07.19"); html:69 "Phương sai</td><td>thường lớn hơn" so với note:1076 "Nguồn nhiễu của mục tiêu" và note:1080 "hai mục tiêu không có thứ tự phương sai chung (Nhận xét 05.29)"; html:28 "chỉ ${1\,896}$ ô có mẫu, ${20{,}6\%}$" so với note:104. Đúng như báo cáo.

**Ghi chú của điều phối viên (liên bài).** Ghi chú 07 (note:104) gán $1\,896$ ô cho $1\,958$ lượt kết thúc thật, còn ghi chú 08 (Ví dụ 08.1) dùng $1\,935$ ô trên $2\,000$ lượt từ notebook Bài 05 và dẫn Ví dụ 07.1 làm nguồn. Hai ghi chú cần một con số và một nguồn thống nhất trước khi sửa deck 07 và 08 (xem bảng của Bài 08).

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| nghiêm trọng | L07-36f | Quy tắc (mạch kết luận; dẫn chiếu): bảng `Mạch \| Bài tập` không ánh xạ đúng `exercises.md`: (1) 07.3, 07.5, 07.7, 07.8, 07.10, 07.11, 07.13, 07.14 ghi như bài của tệp, nay chỉ thuộc ghi chú; (2) 07.21, 07.22 xếp vào mạch 3, 4, đúng ra mạch 2; (3) 07.23, 07.25 xếp vào mạch 6, 5, đúng ra mạch 3; (4) 07.24 xuất hiện hai lần; (5) thiếu 07.26–07.28 và ghi chú 07.15–07.17, 07.19 ở mạch 7. | html:109 "07.3, 07.20; ghi chú: 07.1, 07.2", "07.5, 07.21, 07.24; ghi chú: 07.4, 07.6", "07.7, 07.8, 07.22, 07.24; ghi chú: 07.9", "07.10, 07.11, 07.25; ghi chú: 07.12", "07.13, 07.14, 07.23, 07.25", "ghi chú: 07.18 (bài tổng hợp)"; ex:8–13 | Chép cột Bài tập của ex:8–13 (mạch 2–7); đếm lại âm tiết, cập nhật ngoại lệ ở storyboard:159 |
| nghiêm trọng | L07-36f (ghi chú diễn giả) | Quy tắc (dẫn chiếu): ghi chú diễn giả mô tả bộ bài tập cũ. | html:109 "Bộ bài tập gồm mười bốn bài. Tám bài 07.3, 07.5, … trùng các trang bài tập đã giải; 07.20–07.23 là bài mới; 07.24 và 07.25 là bài lập trình trên hai notebook"; ex:3 "Tệp gồm chín bài, Bài tập 07.20–07.28 … Không bài nào trùng bài tập trên bộ trang chiếu." | "Tệp bài tập gồm chín bài 07.20–07.28 lấy từ bài tập chương 9–11 của Sutton và Barto (2018). Các bài tập đã giải trên trang chiếu là bài của ghi chú." Giữ câu về 07.18 và câu nối Bài 08 |
| nghiêm trọng | L07-25 (mặt trang); L07-13, L07-18, L07-19b (ghi chú diễn giả) | Lệch ghi chú và Quy tắc (không khẳng định khi thiếu giả thiết): hàng "Phương sai: thường lớn hơn / thường nhỏ hơn"; ghi chú đã thay bằng "Nguồn nhiễu của mục tiêu" và nói không có thứ tự phương sai chung; "thường" là từ giảm nhẹ. | html:69 "Phương sai \| thường lớn hơn \| thường nhỏ hơn"; ghi chú diễn giả L07-25 "Hàng phương sai chỉ đúng trong các thiết lập thường gặp"; html:44 "Lợi tức cộng nhiều phần thưởng ngẫu nhiên nên thường có phương sai lớn"; html:56 "… có phương sai nhỏ hơn lợi tức"; html:58 "phương sai thường nhỏ hơn"; note:1076, note:1080; review-log:1817 | Thay hàng bằng "Nguồn nhiễu của mục tiêu \| mọi $R_{t+1},\dots,R_T$ \| một chuyển $(R_{t+1},S_{t+1})$"; ba ghi chú diễn giả: "mục tiêu TD chỉ phụ thuộc một chuyển, không mang nhiễu của $R_{t+2},\dots,R_T$" (note:791) |
| trung bình | L07-20, L07-21, L07-M4T | Lệch ghi chú: khẳng định tuyệt đối "không giảm (một) mất mát cố định"; ghi chú viết "nói chung", và khi $d=1$ hoặc $A$ đối xứng thì TD trung bình là hạ gradient của một hàm (M8 của bảng 2026-11-08). | html:59 "và không giảm một mất mát cố định"; html:62 "Nhu cầu: tìm điểm dừng của cập nhật bán gradient, vốn không giảm mất mát cố định."; html:55, 59 (ghi chú diễn giả); note:807 "nói chung không phải bước hạ gradient của một mất mát cố định"; note:915 | Thêm "nói chung" ở cả bốn chỗ |
| trung bình | L07-10, L07-26 | Lệch ghi chú (M2 của bảng 2026-11-08): ghi chú diễn giả dùng "quy tắc phá hòa cố định", trong khi Định nghĩa 07.31 chia đều phần $1-\varepsilon$ cho các hành động đạt cực đại; mặt trang L07-26 nêu $1-\varepsilon+\varepsilon/m$ không kèm "hành động tham lam duy nhất". | html:35 "với quy tắc phá hòa cố định, thứ tự các hành động không đổi theo $s$"; html:74 "dùng một quy tắc phá hòa (tie-breaking) cố định"; html:74 "chọn hành động tham lam với xác suất $1-\varepsilon+\varepsilon/m$"; note:1143, note:364, note:29 | L07-10: "nên tập hành động tham lam như nhau ở mọi trạng thái"; L07-26: "phần $1-\varepsilon$ chia đều cho các hành động đạt cực đại"; mặt trang thêm "khi hành động tham lam duy nhất" |
| trung bình | L07-04 | Lệch ghi chú (M4 của bảng 2026-11-08): gán $1\,896$ ô cho "2 000 lượt"; theo Ví dụ 07.1, đó là số ô mà $1\,958$ lượt kết thúc thật ghé. | html:28 "Sau $2\,000$ lượt (episode), chỉ ${1\,896}$ ô có mẫu, ${20{,}6\%}$."; note:104 "Trung bình lợi tức chỉ tính được trên $1\,958$ lượt kết thúc thật, và các lượt này ghé $1\,896$ ô"; note:106 | "$1\,958$ lượt kết thúc thật chỉ ghé ${1\,896}$ ô (${20{,}6\%}$)", sau khi thống nhất số liệu với ghi chú 08 |
| trung bình | L07-34 | Lệch ghi chú (mạch kết luận): cột "Giả thiết không được bỏ" thiếu giả thiết của Nhận xét 07.40 (Monte Carlo: đặc trưng bị chặn, $\mathbb E[G^2]<\infty$; TD: bài toán không kết thúc, phần thưởng bị chặn); các giả thiết này chỉ có trong ghi chú diễn giả. | html:104 "$\pi,\mu$ cố định; mẫu độc lập; $\Sigma_\mu\succ0$; Robbins–Monro" và "theo chính sách, $\pi$ cố định; tối giản, không tuần hoàn; $\gamma<1$; cột $\Phi$ độc lập; Robbins–Monro"; note:1519–1520; 64 âm tiết, trần 80 | Bổ sung bốn giả thiết (khoảng 12 âm tiết); kiểm lại ảnh 1600×900 |
| trung bình | L07-03 (ghi chú diễn giả) | Lệch ghi chú (dẫn chiếu): ánh xạ mục tiêu → bài tập lệch; 07.6 thuộc mục tiêu 4, mục tiêu 6 còn có 07.18; không có số nào của tệp bài tập mới. | html:20 "Mục tiêu 4: Bài tập 07.8, 07.9, 07.17 … Mục tiêu 6: Bài tập 07.6, 07.19"; note:12 "(Bài tập 07.6, 07.8, 07.9, 07.17; tệp bài tập: 07.26)"; note:14; review-log:1860 | Chép danh sách note:9–14, kể cả "tệp bài tập: …" |
| trung bình | (kế hoạch) | Quy tắc (đồng bộ kế hoạch): `outline.md` và `storyboard.md` còn số bài tập cũ và thuật ngữ "phá hòa". | outline:19 "tệp bài tập: 07.20"; outline:22–24; outline:68, 70; outline:103 "\| phá hòa \| tie-breaking \| ghi chú `L07-26` \|"; storyboard:27 "Bài tập 07.20 (c) của `exercises.md` (tích vô hướng suy từ mức lan)" | Đồng bộ với note:9–14 và ex:8–13; đổi mục thuật ngữ thành "chia đều khi hòa"; bước kiểm tra của K1 dùng bài kiểm mức lan có thật (ví dụ Bài tập 07.1) |
| nhẹ | L07-06, L07-07, L07-12, L07-14, L07-19, L07-23b (ghi chú diễn giả) | Quy tắc (văn phong tác giả: câu xuất xứ). | html:30 "Số liệu là số liệu sư phạm tự xây dựng."; html:32, 43, 57, 65 "Bộ số là số liệu sư phạm tự xây dựng."; html:45 "…; số liệu sư phạm tự xây dựng." | Xóa sáu câu |
| nhẹ | L07-05, L07-09, L07-17b, L07-24b, L07-03c, L07-36d (ghi chú diễn giả) | Quy tắc (văn phong tác giả: câu tự nói trạng thái). | html:29 "Mô tả này chưa phải định nghĩa;"; html:34 "chỉ loại đại lượng thường dùng, không phải bộ đặc trưng đầy đủ"; html:49 "Bước 4 chỉ là ý tưởng, không phải một bước suy luận đầy đủ."; html:67 "Bước 4 chỉ là ý tưởng:"; html:22 "Điều kiện ở dòng 3 và 4 chưa đầy đủ:"; html:107 "Điều kiện ở dòng 2 và 3 đã rút gọn:" | L07-05: mở thẳng "Mức thay đổi tại một trạng thái khác tỉ lệ với …"; L07-17b/24b: "Bước 4 dùng giả thiết …"; L07-03c/36d: "Định lý Monte Carlo còn cần …; định lý TD(0) còn cần …"; L07-09: "Ba ô trong hình nêu loại đại lượng theo bài giảng gốc, trang 28–30" |
| nhẹ | L07-01b, L07-06, L07-07b, L07-03c, L07-36d (ghi chú diễn giả) | Quy tắc (văn phong tác giả: chỉ dẫn điều hướng, dẫn theo số dòng, phủ định). | html:18 "Khái niệm này cho trọng số của phép chiếu ở mạch TD(0)."; html:30 "được suy ra ở mạch Monte Carlo …; ở đây chỉ dùng hướng sửa của nó"; html:33 "dùng ở mạch TD"; html:22 "Dòng 5 và 6 nêu sự vắng mặt của bảo đảm, không khẳng định mọi lần chạy đều thất bại."; html:107 "năm dòng ứng với mạch 2–6" | Bỏ các vế "ở mạch …"; "Với Sarsa và Q-learning, không có bảo đảm chung; một lần chạy cụ thể vẫn có thể hội tụ." |
| nhẹ | L07-21 (mặt trang); L07-01c, L07-05, L07-07 (ghi chú diễn giả) | Quy tắc (văn phong tác giả: "thường" không kèm điều kiện). | html:62 "Trung bình mục tiêu TD là $T_\pi(\Phi w)$, thường ngoài lớp"; html:19, 29 "Số tham số $d$ thường nhỏ hơn nhiều so với số trạng thái"; html:32 "làm đúng hơn ở một trạng thái thường làm sai hơn ở trạng thái khác"; note:240 | "…, nằm ngoài lớp khi $v_\pi\notin\{\Phi w\}$"; "$d\ll\lvert\mathcal S\rvert$ (Lunar Lander: $156$ so với $9\,216$ ô)"; "Khi số trạng thái lớn hơn số tham số, …" |
| nhẹ | L07-04, L07-07b, L07-12, L07-16, L07-18, L07-20b, L07-25, L07-29, L07-31c, L07-35b (ghi chú diễn giả) | Quy tắc (văn phong): "(một lần chạy đã nhúng trong notebook)" lặp ở mười trang; ghi chú nêu một lần (note:75). | html:43, 47, 56, 60, 69 | Giữ một lần (L07-04 hoặc L07-01c); giữ ở L07-29, L07-31c nơi cụm này phục vụ so sánh có số hạt giống |
| nhẹ | L07-23b (ghi chú diễn giả) | Lệch ghi chú: câu "Lý do" không có trong ghi chú và không giải thích tỉ số $3{,}02$ (biến thể có $v_\pi$ tăng ở L07-24c cho cùng tỉ số). | html:65 "… Lý do: $v_\pi$ giảm từ $s_1$ sang $s_2$ còn lớp biểu diễn chỉ chứa các vector tăng gấp đôi."; tính lại $3{,}6988/1{,}2250=3{,}019$ | Bỏ câu, hoặc "$v_\pi=(5{,}5;4{,}5)$ không thuộc lớp $\{(w;2w)\}$" |
| nhẹ | L07-22 | Quy tắc (phát biểu kết quả kèm giả thiết): thiếu "$(R_{t+1},S_{t+1})$ sinh theo $\pi$" trên mặt trang, đúng giả thiết mà L07-32b sẽ bỏ. | html:63 "Với $\mathcal S$ hữu hạn, $S_t\sim d_\pi$ …, $D=\operatorname{diag}(d_\pi)$ và $w$ cố định"; note:882 | Thêm "chuyển sinh theo $\pi$" |
| nhẹ | L07-24 | Lệch ghi chú: giả thiết bước học rút gọn. | html:66 "bước Robbins–Monro"; note:1022 "Bước học dương, không tăng, xác định trước, thỏa Robbins–Monro." | "bước xác định trước, không tăng, Robbins–Monro" |
| nhẹ | L07-28, L07-24 (ghi chú diễn giả) | Lệch ghi chú: kết quả thiếu giả thiết, hoặc không có trong ghi chú. | html:77 "với chính sách giữ cố định, Sarsa hội tụ như TD(0)"; note:1226; html:66 "Với bài toán theo lượt có kết quả tương tự với chặn khác (Sutton và Barto, 2018, §9.4)" | Thêm vế giả thiết như note:1226; bỏ câu về bài toán theo lượt hoặc đưa vào ghi chú |
| nhẹ | X03b | Lệch ghi chú: "Diễn giải" so hai mục tiêu mà không nêu hai bước học khác nhau. | html:82 "mục tiêu Monte Carlo $998$ đẩy $\hat q(\mathrm D,0)$ lên $1\,097{,}5$; mục tiêu Sarsa $1$ kéo nó xuống $-1{,}4$"; note:1291 | Chèn "($\alpha=0{,}1$)" và "($\alpha=0{,}2$)" |
| nhẹ | L07-31c, L07-32 (ghi chú diễn giả) | Lệch ghi chú: số liệu thử nghiệm không ghi số nào của thuật toán nào và thiếu "ba hạt giống". | html:89 "… $36{,}3\pm1{,}4$ và $35{,}0\pm3{,}6$ ống"; html:94; note:1386, 1481 | "Q-learning $36{,}3\pm1{,}4$, Sarsa $35{,}0\pm3{,}6$ ống (độ lệch chuẩn qua ba hạt giống)" |
| nhẹ | L07-07b (ghi chú diễn giả) | Lệch ghi chú: tập đo $J_{\mathrm{kt}}$. | html:33 "trên $500$ lượt kiểm tra"; note:282 "($493$ trong $500$ lượt)" | "trên các bước của $493$ lượt kiểm tra kết thúc thật (trong $500$)" |
| nhẹ | L07-04, 07b, 16, 24, 25, 26, 27, 28, 29, 31c, 32, 35, 36f; L07-M2T (ghi chú diễn giả) | Quy tắc (độ dài ghi chú diễn giả): trang thường > 150 âm tiết; trang tiêu đề mạch > 100. | 161, 154, 157, 157, 164, 157, 166, 154, 154, 156, 158, 161, 155; M2T 102 | Rút câu lặp và các câu nêu ở các dòng trên |
| nhẹ | (ghi chú) | Đề nghị sửa ghi chú: trong Nhận xét 07.40, ô "Giả thiết không được bỏ" của hàng Sarsa ghi một sự kiện, không ghi giả thiết; deck viết rõ hơn. | note:1521 "\| Sarsa bán gradient \| $\pi_w$ đổi theo $w$ \| …"; html:104 "thiếu: $\pi$ cố định ($\pi_w$ đổi theo $w$)" | Sửa ô thành "thiếu: $\pi$ cố định ($\pi_w$ đổi theo $w$)" |

**Đã kiểm, không lỗi (theo báo cáo, điều phối viên kiểm mẫu).** Cấu hình RevealJS, plugin cục bộ, footer "Học tăng cường · Học kỳ 1, 2026–2027 · Bài 07", thứ tự CSS, 0 `style=""`. Mở đầu đúng thứ tự (01b "Nhắc lại:", 01c "Ký hiệu:", mục tiêu, Nội dung 1–7, Vấn đề trung tâm, khung chung L07-02). Sáu trang tiêu đề mạch: markup đúng, dòng dẫn 20–24 âm tiết, ≤ 5 từ khóa. Mạch kết luận đủ thành phần trừ L07-36f. Mọi thuật toán có bước tính tay trước công thức và giả mã, ba bên khớp. Mọi số hiệu khối khác (Mệnh đề, Định nghĩa, Hệ quả 07.3, Bổ đề 07.16, 07.27, Định lý 07.17, 07.29, Nhận xét, Thuật toán 07.15, 07.22, 07.33, 07.36, Ví dụ 07.1–07.16, Tình huống 07.2, Bài tập 07.3–07.18) trỏ đúng; dẫn chiếu sang Bài 05, 06 khớp đề mục. Tính lại: $9\,216=3\cdot4^5\cdot3$; mức lan $0{,}4$, $0{,}3$; Monte Carlo $w_{n+1}=(1{,}8;-0{,}6)$; TD(0) $w=(0{,}44;0{,}88)$; hai trạng thái $w_{\mathrm{MC}}=2{,}9$, $w_{\mathrm{TD}}=20/19$, tỉ số $3{,}019$; Sarsa $w_1=(-0{,}2;0{,}6;-1{,}4)$, $w_3=(8{,}032;-2{,}064;1{,}264)$; Q-learning $w_3=(7{,}36;-1{,}92;1{,}12)$; phân kỳ $1{,}08^{30}=10{,}063$; Flappy Bird $d=771$. Ảnh chụp L07-22 (rộng, hẹp), L07-23, L07-23b, L07-34, L07-36f: không tràn.

**Quyết định của điều phối viên:** **chấp nhận** báo cáo làm danh sách việc cần sửa, sau khi kiểm lại trên tệp gốc các phát hiện ghi ở mục "Điều phối viên kiểm lại". Mọi phát hiện ở trạng thái **mở**; các dòng "Đề nghị sửa ghi chú" chờ người dùng quyết định, không phải lỗi deck.

## Sửa deck theo bảng phát hiện 2026-11-13

**Vai trò.** Người sửa (editor) deck Bài 07, một tác tử theo lời giao chung `editor-brief.md` và quyết định G1–G11, D07 của điều phối viên; `no-ai-slop` chế độ Edit, tự kiểm theo `eval.md`. Chuẩn nội dung: `materials/lec-07/lecture-note.md`, `exercises.md` (không sửa). Không commit.

**Phạm vi ghi.** `2627-1/lecture-07-xap-xi-ham.html`; `planning/lec-07/{storyboard.md, outline.md, review-log.md}`. Không sửa SVG, CSS, `materials/`, `index.html`. Sửa bằng script thay chuỗi duy nhất (mỗi chuỗi cũ phải xuất hiện đúng một lần), kiểm `deck_check.py` sau mỗi cụm.

**Kết quả.** 75 trang trước và sau, 7 mạch; không thêm, bỏ, tách hay gộp trang; không đổi `id`, `data-slide-id`, thứ tự trang (liên kết `#/N/1` của `exercises.md` giữ đúng). `deck_check.py` (2026-11-13): 0 lỗi console, 0 lỗi trang, 0 request lỗi, 0 `.katex-error`; cờ OVERFLOW ở `L07-22`, `L07-23` là đuôi `\underbrace`, `\sqrt` như trước (ảnh không tràn). Mặt trang đổi: `L07-04` 54 → 56 âm tiết, `L07-20` 37 → 39, `L07-21` 50 → 49, `L07-22` 31 → 33, `L07-24` 52 → 57, `L07-25` 38 → 40, `L07-26` 36 → 42, `L07-34` 64 → 71 (bảng so sánh, trần 80), `X03b` 34, `L07-36f` 32. Trang mục tiêu `L07-03` 75. Ghi chú diễn giả: mọi trang thường 73–149 âm tiết; trang tiêu đề mạch 70–98 (`L07-M2T` 102 → 93). Ảnh 1600×900 và 390×844 đã xem: `L07-04`, `L07-20`, `L07-21`, `L07-22`, `L07-24`, `L07-25`, `L07-26`, `X03b`, `L07-34`, `L07-36f`. Lần chụp đầu của `L07-34` cho bảng chạm chân trang (cờ OVERFLOW 6 px); lần đầu của `L07-21` cho dòng "Ví dụ." đè chân trang; cả hai đã sửa và chụp lại.

**Xuất xứ số liệu.** Các bộ số của `L07-06` (Ví dụ 07.2), `L07-07` (Ví dụ 07.3), `L07-12`, `L07-14` (Ví dụ 07.7, 07.8), `L07-19` (Ví dụ 07.9), `L07-23b` (Ví dụ 07.11) là số liệu sư phạm tự dựng của ghi chú, dùng để tính tay; câu xuất xứ đã bỏ khỏi ghi chú diễn giả và ghi tại đây. Số liệu thực hành (Lunar Lander, Flappy Bird) lấy từ một lần chạy đã nhúng trong notebook Bài 07, trừ bảng thử nghiệm sơ bộ (ba hạt giống); deck nêu điều này một lần ở ghi chú diễn giả `L07-01c` và giữ tại chỗ ở `L07-29`, `L07-31c`.

**Tính lại.** $2\,000-42=1\,958$ lượt kết thúc thật; $1\,896/9\,216=0{,}2057\approx20{,}6\%$; $9\,216-1\,896=7\,320$; $9\,216=3\cdot4^5\cdot3$. Tập đo $J_{\mathrm{kt}}$: $493$ trên $500$ lượt kiểm tra (ghi chú tr. 282). $v_\pi=(5{,}5;4{,}5)$ không thuộc $\{(w;2w)\}$ vì $4{,}5\ne2\cdot5{,}5$; tỉ số sai số $3{,}6988/1{,}2250=3{,}019$ (không đổi). Bước học ở `X03b`: Monte Carlo $\alpha=0{,}1$, $3+1{,}1\cdot995=1\,097{,}5$; Sarsa $\alpha=0{,}2$, $3+2{,}2\cdot(-2)=-1{,}4$ (khớp ghi chú tr. 1291). Bảng `L07-36f` chép từ `exercises.md` dòng 8–13; mỗi bài 07.20–07.28 xuất hiện ở đúng mạch của bảng đó (07.28 ở mạch 5 và 6 như tệp). Ánh xạ mục tiêu → bài tập ở `L07-03` chép từ ghi chú dòng 9–14.

| phát hiện | xử lý | trang | ghi chú |
|---|---|---|---|
| nghiêm trọng: bảng `Mạch \| Bài tập` sai ánh xạ | sửa: chép cột Bài tập của `exercises.md` dòng 8–13 (mạch 2–7) | `L07-36f` | 32 âm tiết, không đổi; storyboard ghi đợt sửa |
| nghiêm trọng: ghi chú diễn giả mô tả bộ 14 bài cũ | sửa: "Tệp bài tập gồm chín bài 07.20–07.28 lấy từ bài tập chương 9–11 của Sutton và Barto (2018)…"; bỏ câu "không có trang trên trang chiếu" (sai với 07.3, 07.5 …); giữ câu 07.18 và câu nối Bài 08 | `L07-36f` | ghi chú 155 → 140 |
| nghiêm trọng: hàng "Phương sai: thường lớn hơn / thường nhỏ hơn" | sửa: hàng "Nguồn nhiễu của mục tiêu \| mọi $R_{t+1},\dots,R_T$ \| một chuyển $(R_{t+1},S_{t+1})$"; ghi chú `L07-25` dẫn Nhận xét 05.29; ghi chú `L07-13`, `L07-18`, `L07-19b` thay câu phương sai bằng nguồn nhiễu (ghi chú tr. 791) | `L07-25`, `L07-13`, `L07-18`, `L07-19b` | — |
| trung bình: "không giảm mất mát cố định" tuyệt đối | sửa: thêm "nói chung" ở mặt trang `L07-20`, `L07-21` và ghi chú diễn giả `L07-M4T`, `L07-20` | `L07-20`, `L07-21`, `L07-M4T` | dòng Nhu cầu `L07-21` viết gọn "điểm dừng của TD(0) bán gradient" để không đè chân trang |
| trung bình: "quy tắc phá hòa cố định" | sửa: `L07-10` "tập hành động tham lam như nhau ở mọi trạng thái"; `L07-26` ghi chú "phần $1-\varepsilon$ chia đều cho các hành động đạt cực đại", mặt trang thêm "khi hành động tham lam duy nhất" | `L07-10`, `L07-26` | — |
| trung bình: $1\,896$ ô gán cho $2\,000$ lượt | sửa theo D07: "$1\,958$ lượt (episode) kết thúc thật chỉ ghé $1\,896$ ô ($20{,}6\%$)"; ghi chú diễn giả nêu $42$ lượt cắt ngắn; thêm "số chân chạm đất" theo ghi chú | `L07-04` | mâu thuẫn với Ví dụ 08.1 thuộc "Đề nghị sửa ghi chú" |
| trung bình: cột giả thiết thiếu giả thiết của Nhận xét 07.40 | sửa: Monte Carlo thêm "đặc trưng bị chặn; $\mathbb E[G^2]<\infty$"; TD thêm "không kết thúc; phần thưởng bị chặn"; câu tương ứng bỏ khỏi ghi chú diễn giả | `L07-34` | bảng chạm chân trang 6 px; hàng Q-learning đổi kết luận thành "không bảo đảm chung; phản ví dụ: TD khác chính sách" như ghi chú; 71 âm tiết |
| trung bình: ánh xạ mục tiêu → bài tập lệch | sửa: chép ghi chú dòng 9–14, tách "ghi chú" và "tệp bài tập" | `L07-03` (ghi chú diễn giả) | 88 → 101 âm tiết |
| trung bình: kế hoạch còn số bài tập cũ, "phá hòa" | sửa: `outline.md` dòng 9, mục tiêu 1–6, hàng HW 1–3 và HW 5–6, mục thuật ngữ thành "chia đều khi hòa"; `storyboard.md` hàng K1 dùng Bài tập 07.1 của ghi chú | kế hoạch | — |
| nhẹ: câu xuất xứ "số liệu sư phạm tự xây dựng" | sửa: xóa sáu câu; xuất xứ ghi ở mục này | `L07-06`, `L07-07`, `L07-12`, `L07-14`, `L07-19`, `L07-23b` | — |
| nhẹ: câu tự nói trạng thái | sửa: `L07-05` mở thẳng "Mức thay đổi …"; `L07-09` "Ba ô trong hình nêu loại đại lượng theo bài giảng gốc"; `L07-17b` "Bước 4 dùng giả thiết …"; `L07-24b` "Bước 4 viết cập nhật theo hướng trung bình …"; `L07-03c`, `L07-36d` "Định lý Monte Carlo còn cần …; định lý TD(0) còn cần …" (bổ sung đủ giả thiết theo Nhận xét 07.40) | `L07-05`, `L07-09`, `L07-17b`, `L07-24b`, `L07-03c`, `L07-36d` | — |
| nhẹ: chỉ dẫn điều hướng, dẫn theo số dòng | sửa: `L07-01b` "là trọng số của phép chiếu trong phân tích TD(0)"; `L07-06` thay vế "ở mạch Monte Carlo" bằng điều kiện "khi mục tiêu không chứa $w$, … là một bước hạ gradient của $\tfrac12e^2$"; `L07-07b` bỏ "dùng ở mạch TD"; `L07-03c` câu cuối "Với Sarsa và Q-learning, không có bảo đảm chung; một lần chạy cụ thể vẫn có thể hội tụ"; `L07-36d` bỏ "năm dòng ứng với mạch 2–6" | `L07-01b`, `L07-06`, `L07-07b`, `L07-03c`, `L07-36d` | thêm: `L07-19` "ở mạch Monte Carlo" → "của ví dụ hai mục tiêu"; `L07-26` bỏ "lấy từ mạch 2" |
| nhẹ: "thường" không kèm điều kiện | sửa: `L07-21` mặt trang "TD tiến về hình chiếu của nó lên lớp" (bỏ "thường ngoài lớp"), ghi chú "khi vector này nằm ngoài lớp …" (ghi chú tr. 857); `L07-01c`, `L07-05` "$d\ll\lvert\mathcal S\rvert$ (Lunar Lander: $156$ … so với $9\,216$ ô)"; `L07-07` "Khi số trạng thái lớn hơn số tham số, …" | `L07-21`, `L07-01c`, `L07-05`, `L07-07` | không dùng đề xuất "nằm ngoài lớp khi $v_\pi\notin\{\Phi w\}$": điều kiện này không suy ra $T_\pi(\Phi w)$ ngoài lớp với mọi $w$; hình chiếu lên lớp đúng trong cả hai trường hợp. Thêm: `L07-07b` "Thường chọn $\mu$" → "Sutton và Barto chọn $\mu$" |
| nhẹ: "(một lần chạy đã nhúng trong notebook)" lặp | sửa: nêu một lần ở ghi chú `L07-01c`; bỏ ở `L07-04`, `L07-07b`, `L07-12`, `L07-16`, `L07-18`, `L07-20b`, `L07-25`, `L07-35b`; giữ ở `L07-29`, `L07-31c` | các trang trên | — |
| nhẹ: câu "Lý do" của `L07-23b` | sửa: thay bằng "Ở đây $v_\pi=(5{,}5;4{,}5)$ không thuộc lớp $\{(w;2w)\}$." | `L07-23b` | — |
| nhẹ: thiếu "chuyển sinh theo $\pi$" | sửa: mặt trang thêm "$(R_{t+1},S_{t+1})$ sinh theo $\pi$"; bỏ vế lặp trong ghi chú diễn giả | `L07-22` | OVERFLOW `\underbrace` dương tính giả như trước |
| nhẹ: giả thiết bước học rút gọn | sửa: "bước xác định trước, không tăng, Robbins–Monro" | `L07-24` | 57 âm tiết |
| nhẹ: kết quả thiếu giả thiết hoặc ngoài ghi chú | sửa: `L07-28` thêm "dưới các giả thiết của Định lý 07.29 áp cho chuỗi cặp trạng thái–hành động", nguồn thêm Nhận xét 07.34; `L07-24` bỏ câu về bài toán theo lượt | `L07-28`, `L07-24` | — |
| nhẹ: "Diễn giải" không nêu hai bước học | sửa: chèn "($\alpha=0{,}1$)" và "($\alpha=0{,}2$)" | `X03b` | — |
| nhẹ: số thử nghiệm không gán thuật toán, thiếu "ba hạt giống" | sửa: `L07-31c` "Q-learning $36{,}3\pm1{,}4$ và Sarsa $35{,}0\pm3{,}6$ ống (độ lệch chuẩn qua ba hạt giống)"; `L07-32` thêm "(ba hạt giống)", "bảng thử nghiệm sơ bộ" | `L07-31c`, `L07-32` | — |
| nhẹ: tập đo $J_{\mathrm{kt}}$ | sửa: "trên các bước của $493$ lượt kiểm tra kết thúc thật (trong $500$)" | `L07-07b` | — |
| nhẹ: ghi chú diễn giả quá dài | sửa: cắt câu lặp mặt trang, câu xuất xứ và câu điều hướng; sau sửa `L07-04` 147, `L07-07b` 143, `L07-16` 142, `L07-24` 141, `L07-25` 149, `L07-26` 147, `L07-27` 148, `L07-28` 142, `L07-29` 147, `L07-31c` 149, `L07-32` 138, `L07-35` 145, `L07-36f` 140, `L07-M2T` 93 | các trang trên | `L07-28` bỏ câu "Thay $A_{t+1}$ … Q-learning" (định nghĩa ở `L07-31b`); `L07-31c` chuyển câu "bổ sung theo notebook" vào dòng Nguồn |
| nhẹ (đề nghị sửa ghi chú): ô Sarsa của Nhận xét 07.40 | không sửa ghi chú; deck giữ "thiếu: $\pi$ cố định ($\pi_w$ đổi theo $w$)" | `L07-34` | chuyển điều phối viên ở mục "Đề nghị sửa ghi chú" |

**Tự kiểm `no-ai-slop` (Edit).** Câu thay thế giữ mọi số, ký hiệu, điều kiện; không thêm khẳng định ngoài ghi chú; không còn "thường" giảm nhẹ (năm chỗ "Lỗi thường gặp" là nhãn), "phá hòa", "sư phạm", "chưa phải định nghĩa", "chỉ là ý tưởng", dẫn theo số dòng. `git diff --check` sạch.

### Sửa sau kiểm lại

Điều phối viên kiểm lại, kết luận "đạt" (xác nhận cách xử lý `L07-21`, `L07-34`) và giao bảy phát hiện nhẹ. `deck_check.py` sau sửa: 0 lỗi console, trang, request, KaTeX; ghi chú diễn giả `L07-05` 128, `L07-25` 150, `L07-28` 146, `L07-32` 148, `L07-35` 150; mặt trang `L07-21` 50 âm tiết, ảnh 1600×900 không đè chân trang.

| phát hiện | xử lý | trang |
|---|---|---|
| nhẹ: câu điều kiện ghép hai sự kiện ("Với $d\ll\lvert\mathcal S\rvert$, hàm vẫn cho dự đoán …") | sửa: "$d\ll\lvert\mathcal S\rvert$; vì $w$ dùng chung, hàm cho dự đoán cả ở trạng thái chưa gặp." | `L07-05` (ghi chú diễn giả) |
| nhẹ: vế "$4$ đại lượng dẫn xuất từ các biến đó" thiếu vị ngữ | sửa: "đặc trưng Fourier lấy trên $4$ đại lượng dẫn xuất từ các biến đó" | `L07-35` (ghi chú diễn giả) |
| nhẹ: câu tần suất cập nhật mất nối với học khác chính sách | sửa: "Với học khác chính sách, tần suất cập nhật các chuyển khác tần suất của chính sách đích và là trọng số trong $b-Aw$." | `L07-32` (ghi chú diễn giả) |
| nhẹ: "cũng" mất vế tương ứng | sửa: "cả Định lý 07.29 lẫn bảo đảm dạng bảng của Bài 06 đều không áp dụng" (Nhận xét 07.34) | `L07-28` (ghi chú diễn giả) |
| nhẹ: dẫn nguồn rút gọn "(9.14)" | sửa: "(Sutton và Barto, 2018, §9.4, công thức (9.14))", khớp ghi chú dòng 1080; bỏ "và" ở câu đầu để giữ 150 âm tiết | `L07-25` (ghi chú diễn giả) |
| nhẹ: dòng Nhu cầu mất "vốn" | sửa: "tìm điểm dừng của TD(0) bán gradient, vốn nói chung không giảm mất mát cố định."; ảnh 1600×900 không đè chân trang | `L07-21` (mặt trang) |
| nhẹ: storyboard `L07-M2T` mô tả ghi chú cũ | sửa: ghi chú nêu đặc trưng bốn khối là đầu vào của Sarsa và Q-learning | `storyboard.md` |

### Kiểm lại, kiểm định cuối và duyệt của điều phối viên (2026-11-13)

**Tác tử (theo lời gọi công cụ).**

| vai trò | loại | mô hình | effort | ghi tệp |
|---|---|---|---|---|
| rà soát chỉ đọc (bảng phát hiện) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |
| người sửa (deck, kế hoạch; tiếp tục bằng SendMessage cho vòng sửa sau kiểm lại) | `general-purpose` | `opus` (Opus 5.5) | `high` | có |
| kiểm lại chỉ đọc (vai trò A: độ chính xác toán và Học tăng cường; vai trò B: mạch, quy tắc deck, `no-ai-slop` Detect) | `general-purpose` | `opus` (Opus 5.5) | `high` | không |

Quyết định chung của đợt: G1–G11, D01–D10 (tệp quyết định của điều phối viên trong thư mục nháp của phiên, chép tóm tắt ở mục sửa phía trên).

**Kiểm lại.** Kết luận "đạt": 23/23 phát hiện xử lý đúng; hai chỗ chọn khác đề xuất được xác nhận đúng (L07-21: "nằm ngoài lớp khi $v_\pi\notin\{\Phi w\}$" sai, có phản ví dụ; L07-34: kết luận hàng Q-learning theo Nhận xét 07.40); 7 phát hiện nhẹ mới (L07-05, 35, 32, 28, 25 ghi chú diễn giả; L07-21 "vốn"; storyboard L07-M2T), đã sửa ở "Sửa sau kiểm lại".

**Kiểm định cuối của điều phối viên.** `deck_check` toàn deck: 75 trang, 0 lỗi console, lỗi trang, request lỗi, `.katex-error`; cờ OVERFLOW ở L07-22, L07-23 là dương tính giả (`\underbrace`, `\sqrt`); các trang vượt trần (L07-01 bìa, 03b, 03c, 29, 34 bảng, 36d) có ngoại lệ hoặc trần 80. 41 trang đổi, 10 đổi mặt trang; điều phối viên tự xem bảng ảnh hai cỡ: không tràn. Bảng L07-36f đối chiếu `exercises.md` dòng 8–13. `git diff --check` sạch.

**Đề nghị sửa ghi chú (chờ người dùng quyết định; không sửa `materials/` trong đợt này).** Ghi chú 07 (Ví dụ 07.1: $1\,958$ lượt kết thúc thật ghé $1\,896$ ô) và ghi chú 08 (Ví dụ 08.1: $1\,935$ ô trên $2\,000$ lượt, dẫn Ví dụ 07.1) cần thống nhất số liệu và nguồn; Nhận xét 07.40, ô giả thiết của hàng Sarsa: "thiếu: $\pi$ cố định ($\pi_w$ đổi theo $w$)".

**Quyết định của điều phối viên:** **chấp nhận** deck và các tệp kế hoạch; mọi phát hiện `nghiêm trọng` và `trung bình` của bảng 2026-11-13 và của lượt kiểm lại đã xử lý; phát hiện không sửa có lý do ghi ở bảng xử lý.

## Dựng lại 2026-12-31 (NT-RL-17)

| Giai đoạn / vai | Loại tác tử | Mô hình | Effort | Kết quả / quyết định |
|---|---|---|---|---|
| G1 người lập kế hoạch (aa1c…) | general-purpose | opus | high | outline.md (đang chạy, 01:37) |
| G1 người phân tích nguồn (a8e8…) | general-purpose | opus | high | scratchpad lec07/phan-tich-nguon.md (đang chạy) |
| G1 phân tích nguồn (a8e8…) | — | — | — | xong 9 mục; điều phối viên tính lại ví dụ xe đua dưới π_deu: v=(24/17;−84/17), μ=(3/4;1/4), w_MC=−96/119, w_TD=−36/35 — đúng. KN: hành vi $b$ (như Bài 06), vectơ hệ TD đổi tên $\mathbf c$; VE không hệ số ½; MC lần ghé đầu; phản ví dụ w→2w (S–B tr. 260). Gửi người lập kế hoạch. |
| G1 người lập kế hoạch (aa1c…) | — | — | — | outline 8 mục: 6 mạch 10+16+14+11+12+7 = 70 trang; ví dụ xe đua π_deu, x=(1;2), α=¼; cắt 16 804 → ≈12 800, Đọc thêm ≈2 350. Điều phối viên chấp nhận MC gradient mọi lần ghé (lần ghé đầu hội tụ về −144/85 do trọng số (½;½), điều phối viên tính lại), bỏ cận 1/(1−γ²) tự suy, chỉ trích (9.14). Commit G1; kiểm số độc lập đang chạy song song G2. |
| G2 người viết ghi chú (a7d3…) | general-purpose | opus | high | lecture-note.md (đang chạy) |
| G2 người viết mã (a3a1…) | general-purpose | opus | high | scratchpad lec07/code |
| G2 người vẽ (ae63…) | general-purpose | opus | high | img/lec-07 |
| G1 kiểm số độc lập (a78e…) | general-purpose | opus | high | scratchpad lec07/kiem-g1 (đang chạy) |
| G1 kiểm số độc lập (a78e…) | — | — | — | mọi số khớp (v, μ, w_MC, w_TD, A, c, 76/75, chạy tay, chỉ thị, Sarsa 743/729, 9/8). Lệch: D08 q=115/57… không là điểm dừng (tham lam là π₁) → dùng Ví dụ 06.12; rủi ro 4 còn sót cận 1/(1−γ²) → bỏ; dấu hướng TD; điều kiện tổng hàng dương; E06 phân bố trên cặp. Chấp nhận hết; gửi người viết ghi chú; outline sửa ở G4. |
| G2 người viết mã (a3a1…) | — | — | — | 12 hàm, mọi assert qua (w từng bước khớp outline; chỉ thị khớp 05.10/06.11/06.14; w_MC, w_TD đúng). KN: theo tên trong outline (mc_gradient, td0_semi_gradient) dù notebook dùng mc_linear/td0_linear; x_sa của ghi chú là x(s)⊗e_a, khác notebook → ghi vào đề xuất tác giả (đồng bộ notebook). |
| G2 người vẽ (ae63…) | — | — | — | 14 SVG (9 mới, 5 vẽ lại), số kiểm bằng fractions, chữ ≥ 15,3 px ở 800 px. KN: tệp cũ không dùng (chapter-map, five-state-features, chain-strip-dc, two-state-features…) để đến G5, xóa nếu deck mới và ghi chú không dùng (deck cũ còn dẫn). Ứng dụng Atari "q̂ tuyến tính" (S–B tr. 438) → vai độ chính xác kiểm. |
| G2 người viết ghi chú (a7d3…) | — | — | — | v1 1622 dòng; main 14 057 (trần 16 000), Đọc thêm 1 217, mã 1 074; viewer 0 lỗi; 6 chỉ đạo kiem-g1 đã áp. Đóng băng frozen/lecture-note-v1.md. |
| G2 năm vai rà ghi chú (sinh viên a994…, chuyên gia ad3b…, độ chính xác ad2d…, phê bình a8ea…, mạch a6ca…) | general-purpose | opus | high | báo cáo scratchpad lec07/ra/*.md (đang chạy) |
| G2 năm vai rà ghi chú v1 | — | — | — | sinh viên 0/3/14/11; chuyên gia 0/2/6/10; độ chính xác 0/1/3/12 (mọi số, 12 khối mã, 46 dẫn chiếu, số SVG khớp); phê bình 0/0/15/41; mạch 0/1/8/13. Nghiêm trọng chung: "không là gradient của hàm nào" sai (d=1 là đạo hàm hàm bậc hai; điều phối viên kiểm: c−Aw = −d/dw(35/64 w² + 9/8 w)); "không định lý nào" mâu thuẫn Melo 2008; thiếu "trường hợp riêng". Quyết định: xu-ly-ghi-chu-v1.md (14 mục). Biên tập viên = người viết ghi chú (a7d3…). |
| G2 biên tập ghi chú v1→v2 (a7d3…) | — | — | — | QĐ1–14 đã áp; main 13 598, Đọc thêm 1 200; viewer 0 lỗi. x_sa đổi sang e_a⊗x(s) → 3 tệp assert cần cập nhật (giao người viết mã). Hình "cuộn ngang" ở 1280 px là thiết kế cố ý của material-viewer-course.css (min-width 900 + cuộn) — không sửa, đã có trong đề xuất tác giả. Đóng băng v2; vai độ chính xác kiểm lại phần đổi. |
| G2 rà lại độ chính xác v2 (ad2d…) | — | — | — | QĐ1–14 đúng; 1 nghiêm trọng (Perkins–Precup mạnh hơn Szepesvári tr. 67) + 2 TB + 6 nhẹ → chấp nhận, biên tập viên sửa (lượt 2). Điều phối viên đọc dòng 1060 sau sửa; chạy lại 15 tệp code: qua. main 13 598, Đọc thêm 1 200. Commit G2 (ghi chú + 14 SVG). |
| G3 người viết bài tập (a770…) | general-purpose | opus | high | exercises.md 07.7–07.15 (đang chạy) |
| G4 người viết storyboard (a623…) | general-purpose | opus | high | storyboard.md (đang chạy) |
| G3 người viết bài tập (a770…) | — | — | — | 07.7–07.15, viewer 0 lỗi; số tính lại trong bai-tap/kiem_bai_tap.py. KN: giữ số theo outline, xếp theo mức (07.13 nhận biết đứng sau 07.7). Đóng băng exercises-v1; hai vai rà (độ chính xác a0de…, sinh viên aa3f…). |
| G3 rà bài tập v1: độ chính xác (a0de…, general-purpose, opus, high) | 0 | 0 | 3 | 6 | mọi số tính lại độc lập khớp |
| G3 rà bài tập v1: sinh viên (aa3f…, general-purpose, opus, high) | 0 | 2 | 6 | — | BT-RL-4 lỗi thường gặp; 07.7 trùng ghi chú |
| G3 xử lý | — | — | — | — | 11 quyết định trong scratchpad/lec07/xu-ly-bai-tap-v1.md (tóm: BT-RL-4 trên GC23; viết lại 07.7, 07.13 cũ để không trùng ghi chú; đánh số tăng dần; sửa ghi chú dòng 1296). Giao người viết bài tập (a770…). |
| QĐ7 bài tập → sửa ghi chú (a7d3…) | — | — | — | Tình huống 07.2: bậc tổng ≤ 2, 15 tích, d=3·15+3=48 (khớp mã hóa bốn khối ở Bài toán); Đọc thêm thêm (n+1)^k. Điều phối viên đọc diff: đúng; "Fourier bậc 3" của lần chạy chính đã nêu ở đoạn Bài toán. Commit fix(materials-07). |
| G3 sửa bài tập v1→v2 (a770…) | — | — | — | QĐ1–6, 8–11 đã áp: 9 bài có "Kiểm tra lại" với lỗi thường gặp; số tăng dần; 07.7(b) mới; kiem_bai_tap.py exit 0 (điều phối viên chạy lại). Đóng băng v2; vai độ chính xác kiểm lại (a0de…). |
| G4 storyboard v1 (a623…) | — | — | — | 72 trang (10/17/13/12/12/8), trung vị 35 (tự đo). Đóng băng storyboard-v1; cổng NT (ae50…, general-purpose, opus, high) ∥ chấm vòng 1 toàn bài + mạch 1–6 (run_review.sh, engine auto). |
| G3 rà lại v2 (a0de…) + sửa ba điểm nhẹ (a770…) | 0 | 0 | 0 | 3 | 07.7(b) đổi α=⅓ (điều phối viên tính lại: (7/12;−1/6), (2/9;−31/9) đúng); 07.13 1,3 SE; 07.8 hạt giống 7. kiem_bai_tap.py exit 0. Commit G3. |
| G4 cổng NT v1 (ae50…) | 0 | 3 | 14 | 11 | 0 lệch số; trung vị 35 = trần. Chấp nhận hết (xu-ly-sb-v1.md mục A). |
| G4 chấm storyboard vòng 1 | run_review.sh (codex; mạch 6 claude CLI) | — | — | toàn bài 8/8/7,5/8/7,5/7/8; m1 7,5/7,5/7/8/7,5/8/7,5; m2 8/7,5/7,5/8/8/7,5/7,5; m3 8,5/8/7,5/8/7,5/8/8; m4 8/8/7,5/7,5/8/7/8; m5 8/8/7,5/8/7,5/7/8; m6 7,5/7/7,5/7,5/7,5/7,5/8. Phân loại: scratchpad lec07/xu-ly-sb-v1.md mục B (chấp nhận điểm trừ, ưu tiên giả thiết đúng ghi chú; bác bỏ đổi cấu trúc, luận điểm bìa). Giao người viết storyboard (a623…). |
| G4 sửa storyboard vòng 1 (a623…) | — | — | — | 72 trang (10/17/13/12/12/8); điều phối viên đo lại (sb-sua/dem_mat_do.py, trần Hội tụ 40, tổng kết mạch 6 = 80): trung vị 32,5, 0 vượt trần; so_mach2–5.py chạy qua. Không làm: đổi 4-09 thành trang so sánh (đổi trần), phương án thứ tư 1-08 (trần) → chấp nhận lý do. 25 mục "Hình cần vẽ". Đóng băng storyboard-v2; chấm vòng 2 (--prev vòng 1) ∥ người vẽ hình bắt đầu theo "Hình cần vẽ". |
| G5 chuẩn bị: người vẽ hình đợt 2 (ae63…) | — | — | — | 37 tệp mới + 6 ghi đè (khớp ghi chú) cho H1–H25; chữ nhỏ nhất 15,1 px ở độ rộng storyboard; điều phối viên xem mẫu sarsa-consistency, greedy-classes, summary-l3: đạt. Tên tệp mới đưa vào storyboard/deck (danh-sach.md mục Đợt 2). Chưa commit (cùng deck). |
| G4 chấm storyboard vòng 2 | run_review.sh (codex; mạch 5–6 claude CLI) | — | — | toàn bài 8,5/8,5/8/8,5/8/8/8,5; m1 8,5/8/8/8,5/8/8,5/8; m2 8,5/8/8/8,5/8/8/8 (đứng điểm 1); m3 8,5/8,5/8/8,5/8/8,5/8,5 (đứng điểm 1); m4 8,5/8,5/8/8,5/8/8/8,5; m5 8,5/8,5/8/8,5/8/8/8,5; m6 8/7,5/8/8/8/7,5/8,5 (đứng điểm 1). Phân loại: scratchpad lec07/xu-ly-sb-v2.md. Quyết định ngân sách: sau lần sửa này vào thẳng G5 (không chấm storyboard vòng 3; góp ý còn lại chấm lại trên deck). |
| G4 sửa storyboard vòng 2 (a623…) | — | — | — | 72 trang; điều phối viên đo lại: trung vị 33, 0 vượt trần; so_v2.py qua. Chưa áp (cần thêm chữ/hình, vượt trần): 4-08, 2-08, 2-03, 2-13, 3-06, 5-03 → chuyển cho vòng deck. 22 sửa nhãn hình giao người vẽ ∥ dựng deck. Commit storyboard + 14 bản chấm. |
| G5 người viết deck A–E (ae1a…, a38d…, ae35…, a4e7…, a192…) | general-purpose | opus | high | A: phần đầu + mạch 1 vào lecture-07-xap-xi-ham.html; B: mạch 2; C: mạch 3; D: mạch 4; E: mạch 5–6 (tệp thử _lec07-phan-*.html), brief lec07/brief-deck.md + brief-deck-chia.md |
| G5 người vẽ hình (ae63…) | general-purpose | opus | high | 22 sửa nhãn theo storyboard 956e98f |
| G5 người vẽ hình sửa nhãn (ae63…) | — | — | — | 21 tệp đổi, tên/viewBox giữ; feature-columns-deck vẫn khớp ghi chú; chữ ≥ 15,1 px. Chấp nhận; xem lại trên ảnh deck. |
| G5 người viết A (ae1a…) | — | — | — | Phần đầu + mạch 1 (10 trang), trung vị mạch 35, 0 vượt trần; Playwright hai cỡ đạt. Phát hiện: brief ghi w in đậm sai — ghi chú chỉ in đậm A, c → đính chính gửi B–E. H9 ghi Flappy "đa thức ≤ 2" (sơ bộ) → người vẽ sửa theo lần chạy chính (Fourier bậc 3). NOTECOPY ở trang Nội dung: tên mạch trùng tên mục ghi chú, chấp nhận như Bài 06. |
| G5 người viết B (a38d…), C (ae35…), D (a4e7…) | — | — | — | m2 17 trang trung vị 35, order 8/8; m3 13 trang trung vị 34,5; m4 12 trang trung vị 35, 4-09 57/40 do 3 nhãn SVG 6 âm tiết (lint gộp dòng xếp chồng — đúng quy tắc) → người vẽ rút nhãn ở mọi hình m4–m5. H10 rút nhãn xong (ae63…). |
| G5 ghép deck v1 | — | — | — | 72 trang, 6 mạch; order_check 15/15; deck_lint: 0 chặn, 1 nghiêm trọng (NOTECOPY trang Nội dung, chấp nhận như Bài 06), trung vị 35; Playwright 1600/390: 72 trang, 0 tràn, 0 katex-error, 0 yêu cầu hỏng (ERR_FAILED là reloadserver bị chặn); footer_check: 4-06, 5-05 sát chân 2–3 px, không chồng; formula_overflow 0. Đóng băng deck-v1; chấm vòng 1 mạch 1–6 ∥ kiểm độ chính xác (ad2d…). Nhãn triad "khác chính sách / bỏ chuyển từ s₂" 7 âm tiết lint không gộp: giữ (nhẹ). |
| G5 kiểm độ chính xác deck v1 (ad2d…) | 0 | 0 | 1 | 8 | 35 nhóm số, số trên 42 SVG, assert mã, giả thiết: khớp. TB: listing Sarsa 4-06 lệch Thuật toán 07.23 (chữ ký, γ). Chấp nhận hết; gộp vào lượt sửa sau chấm vòng 1. |
| G5 chấm deck vòng 1 (đang về) | run_review.sh | — | — | m1 8/7,5/7,5/8/8/8,5/8; m2 8/8/7,5/8/8/8/8; m3 8/7,5/7,5/8/8/7,5/8. Phân loại chung: scratchpad lec07/xu-ly-deck-v1.md. Sửa song song theo tệp phần (_lec07-phan-mK.html), ghép bằng lec07/ghep.py. |
| G5 sửa vòng 1 mạch 1 (ae1a…) | — | — | — | 7 trang sửa; lint không vượt trần, trung vị 35; Playwright đạt. Không làm 1-03, 1-10 (NT3) → chấp nhận. Hình: H6, H8, H9 → gom hinh-sua-v1.md. |
| G5 chấm deck vòng 1 (đủ) | run_review.sh (Claude CLI thay Codex, hết hạn mức) | — | — | m1 8/7,5/7,5/8/8/8,5/8; m2 8/8/7,5/8/8/8/8; m3 8/7,5/7,5/8/8/7,5/8; m4 8/8/7,5/8/8/7,5/8; m5 8/8/7,5/8,5/7,5/8/8,5; m6 8/8/7,5/8,5/7,5/7,5/8,5. Báo cáo đổi tên nhan-xet-claude-*; đính chính đường dẫn gửi người sửa. |
| G5 sửa vòng 1 mạch 3 (ae35…) | — | — | — | lint 0 lỗi, trung vị 33,5; Playwright đạt. Không làm: tách 3-07, phụ lục (cấu trúc), hình bậc thang/Samuel/−7/3 (số chưa kiểm) → chấp nhận. Nhãn Bellman đã sửa (ae63…). H1 vẽ lại theo H6 (ae63…). |
| G5 sửa vòng 1 mạch 4 (a4e7…) | — | — | — | listing 4-06 theo Thuật toán 07.23; 4-09 38/40; trung vị 35; Playwright đạt; m4_v1.py chạy qua. Hình: v-vs-q (mũi tên ?), sarsa-consistency hàng 2 "giả sử π_deu" (không thêm lưới, giữ trần) → người vẽ. |
| G5 sửa vòng 1 mạch 2 (a38d…) | — | — | — | lint 0 nghiêm trọng, trung vị 34,5, order 8/8; mach2_v1.py qua. Không làm Lunar Lander (trần), phương sai 3,9/28,9 (ghi chú không có) → chấp nhận. Hình: sửa shared-parameter-effect, visit-distribution-deck-bar; bốn hình mới (2-10, 2-11, 2-13, 2-14) hoãn — ngân sách, xét lại sau vòng 2. |
| G5 sửa vòng 1 mạch 5–6 (a192…) | — | — | — | lint 0 nghiêm trọng, trung vị 33; e_m56_v1.py qua (07.6: w>10 ở cập nhật thứ 20, (9/8)^20≈10,5). 6-02↔6-03 đổi nội dung (bảng phương pháp trước) → cập nhật storyboard ở G6. |
| G5 ghép deck v2 | — | — | — | order 15/15; lint 0 chặn, 1 nghiêm trọng (NOTECOPY như cũ), trung vị 35; Playwright 72 trang 0 tràn 0 katex-error; footer sát 4-06, 4-09, 5-05 (2–3 px, không chồng); formula_overflow 390: L07-5-05 → sửa vòng sau. Đóng băng deck-v2; chấm vòng 2 (--prev 1) ∥ kiểm lại độ chính xác trang đổi. |
| G6 đồng bộ dẫn chiếu 07.k (a733…) | general-purpose | opus | high | Bài 08 (deck, ghi chú), Bài 10 ghi chú; chạy song song với chấm deck vòng 2 (tệp khác). |
| G5 kiểm lại độ chính xác v2 (ad2d…) | 0 | 0 | 1 | 2 | số mới, listing 4-06, 07.6, hình sửa: khớp; 9 phát hiện v1 đã sửa. TB: ghi chú diễn giả 5-04 "ε_k=1 thì không nhất quán" sai (đúng: đồng hạng, ε=½); nhẹ: 4-06/5-02 chú thích trỏ dòng đã xóa; 2-07 số tròn 7,60 trong đẳng thức → gộp vào sửa vòng 2. |
| G6 đồng bộ dẫn chiếu 07.k (a733…) | — | — | — | 39 dòng: Bài 08 (24 ghi chú + 10 deck), Bài 10 (5). Điều phối viên đối chiếu mẫu 07.3/07.14/07.15/07.21/07.25 với ghi chú: đúng. Notebook 08 (ô 64, 93, 94, 96) chưa sửa → đề xuất tác giả. Commit 45bf4c8 (08), 7504d19 (10). |
| G5 sửa vòng 2 mạch 1 (ae1a…) | — | — | — | 1-02, 1-05, 1-06 (dùng lại v-vs-q), 1-07, 1-08 (lời giải hiện shared-parameter-effect); lint không vượt trần, trung vị 35; Playwright đạt. Dùng lại hình ở 4-01/2-03 → chấp nhận (hình neo nhắc lại, giúp liên kết mạch). 1-03 giữ (mục tiêu ≤ 12 âm tiết). H7, H9 → người vẽ. |
| G5 hình vòng 2 (ae63…) | — | — | — | H7: 3·4⁵·3 = 9 216 (kiểm lại: 3·1024·3 = 9 216, khớp ghi chú), "sau 1 958 lượt"; H9 hình nhỏ sóng cos, lưới lệch. L07-1-05 = 40 (đúng trần). |
| G5 sửa vòng 2 mạch 2 (a38d…) | — | — | — | Mạch dẫn dắt: 2-03, 2-04, 2-10–2-15; 2-07 bỏ số tròn trong đẳng thức (lỗi nhẹ v2 đã sửa). Kiểm đạt. Bốn hình mới (2-10, 2-11, 2-13, 2-14) → giao người vẽ (Trực quan hóa 8,0 hai vòng liền; còn ~4 h 45). Người viết chèn sau, xóa chữ hình đã mang, giữ ≤ 40. |
| G5 bốn hình mới mạch 2 (ae63…) | — | — | — | Điều phối viên chạy so_mach2_hinh.py: κ=7/16, phần sửa Mát 1/4 Nóng 1, kéo +284/17 tại −2, −192/17 tại 0, trung bình lợi tức ở Mát 1,406 ≈ v(M)=24/17, trung bình w trên 20 000 lượt −0,778 ≈ w_MC=−96/119. → người viết mạch 2 chèn; kiểm độ chính xác ở v3. |
| G5 sửa vòng 2 mạch 3 (ae35…) | — | — | — | 3-01–3-10 sửa (3-07 dòng chứng minh, nghĩa Π; 3-08 A, c); kiểm đạt, trung vị 35. Không làm −7/3 (ghi chú chưa có), tách 3-07 (cấu trúc), Samuel (trần) → chấp nhận. Hình target-times, semi-full-gradient, td-pull, projected-bellman-l2 → người vẽ. |
| G5 chấm deck vòng 2 (đủ) | run_review.sh (Claude CLI) | — | — | m1 8,5/8/8,5/8/8,5/8,5/8,5; m2 8,5/8,5/8/8/8,5/8,5/8,5; m3 8,5/8/8/8/8/8/8,5; m4 8,5/8,5/8/8/8/8/8,5; m5 8,5/8,5/8/8,5/8/8,5/8,5; m6 8,5/8,5/8/9/8/7,5/8,5. So vòng 1: mọi mạch tăng (TB +0,4–0,6), chưa đứng điểm. |
| G5 sửa vòng 2 mạch 4 (a4e7…) | — | — | — | 4-06 chú thích sửa (lỗi nhẹ v2); 4-04, 4-07, 4-08, 4-09, 4-10. Lint không vượt trần, trung vị 35. Hình: sarsa-consistency ô 3 (A11=3/4, c1=7/8; điều phối viên kiểm số học 25/64+23/64=3/4, đối chiếu ghi chú do người vẽ) + hình mới dòng thời gian 4-08 → người vẽ. 5-02 "Đầu vào" → người viết E. |
| G5 hình mạch 3 vòng 2 (ae63…) | — | — | — | target-times, semi-full-gradient l1/l2, td-pull (nét đứt w_MC), projected-bellman-l2 (dời Bellman dưới cung); so_mach3_hinh.py. Alt → người viết C cập nhật. |
| G5 hình mạch 4 vòng 2 (ae63…) | — | — | — | sarsa-consistency A11=3/4, c1=7/8 khớp ghi chú (so_mach4_hinh.py), 4-09 = 34; sarsa-greedy-timeline mới khớp Ví dụ 07.14–07.16 → người viết D chèn ở 4-08. Mạch 3 alt + bớt chữ (ae35…) xong, lint 0 lỗi. |
| G5 chèn bốn hình mạch 2 (a38d…) | — | — | — | 2-10, 2-11, 2-13, 2-14 chèn, bớt chữ; lint ≤ 40, trung vị 34, order 8/8, footer 0. desc SVG dấu chấm thập phân + nhãn "10 lượt ngẫu nhiên" → người vẽ. |
| G5 chèn hình 4-08 (a4e7…) | — | — | — | sarsa-greedy-timeline 800 px; 4-08 = 35, 4-09 = 34, trung vị 35; Playwright đạt. |
| G5 sửa vòng 2 mạch 5–6 (a192…) | — | — | — | 5-04 bỏ câu ε=1 sai, dẫn μ_b, c1=7/8 trước w_ch=7/5; 5-02 đầu vào viết thẳng (hai lỗi v2 đã sửa); 6-01–6-05 viết lại. Lint 0 nghiêm trọng, trung vị 33. Hình 5-01/5-04/5-06/6-01 + parabol VE thật ở 6-04 → người vẽ. |
| G5 hình mạch 5–6 vòng 2 (ae63…) | — | — | — | 5-01, 5-04, 5-06, 6-01 sửa; ve-parabola mới (đáy 6,46, TD 6,55, 76/75 khớp ghi chú; 6,55/6,46 ≈ 1,014 ≈ 76/75 sau làm tròn) → người viết E chèn. |
| G5 sửa vòng 2 mạch 5–6 lần 2 (a192…) | — | — | — | parabol 6-04 600 px; 5-06 = 33; alt cập nhật. |
| G5 ghép deck v3 (trước sửa 5-05) | — | — | — | order 15/15; lint 0 chặn, 1 nghiêm trọng (NOTECOPY như cũ, chấp nhận), trung vị 35, 36 trang có hình (v2: 29); Playwright 72 trang 0 tràn 0 katex-error; footer 4-06, 5-05 sát 1–3 px; formula_overflow 390: L07-5-05 → người viết E sửa trước khi đóng băng. |
| G5 đóng băng deck v3 | — | — | — | sau sửa 5-05 (aligned ba dòng): formula_overflow [], footer chỉ còn 4-06 (1 px, không chồng), lint 0 chặn. → kiểm lại độ chính xác (ad2d…). |
| G5 kiểm lại độ chính xác v3 (ad2d…) | 0 | 0 | 0 | 5 | mọi số, hình mới đúng; 2-10 "kết thúc ở −5" đúng; 5-04 dẫn μ_b đúng; 2/3 phát hiện v2 sửa. Nhẹ: 5-04 nhãn "Sarsa: không nhất quán" + ghi chú ε=1 lặp ý sai; 4-10 thiếu ε=½; 2-10 thiếu α, w0; 2-14 "trung bình 8 bước"; 5-08 "thử nghiệm sơ bộ" → B, D, E sửa trước commit. |
| G5 sửa năm lỗi nhẹ v3 (a38d, a4e7, a192, ae63) | — | — | — | điều phối viên đọc diff v3→v3b (6 chỗ): 2-10 α, w0 trong bảng; 2-14 "trung bình 8 bước"; 4-10 ε=½; 5-04 ghi chú + nhãn "Sarsa, đồng hạng: lệch"; 5-08 "thử nghiệm sơ bộ" → chấp nhận. Kiểm lại: order 15/15, lint 0 chặn, trung vị 35, Playwright 72 trang sạch, formula_overflow [], footer 4-06 (1 px). Commit deck v3 (hết chu kỳ 1). |
| G5 commit deck chu kỳ 1 | — | — | — | 1516448 đã push (origin/main). Chấm vòng 3 (--prev 2). |
| G5 chấm vòng 3 mạch 1 | run_review.sh | — | — | 8,5 cả bảy (vòng 2 TB 8,36 → 8,5, +0,14, không tiêu chí +1) → đứng điểm lần 1; đổi chiến lược: lấp chỗ hổng trong lời kể lại (ae1a…). |
| G5 chấm vòng 3 mạch 2 | run_review.sh | — | — | 8,5 cả bảy (+0,14) → đứng điểm lần 1; đổi chiến lược lấp chỗ hổng lời kể lại (a38d…). |
| G5 sửa vòng 3 mạch 1 (ae1a…) | — | — | — | lấp chỗ hổng: 1-05 "trường hợp riêng… mỗi ô một tham số"; 1-03 lời thường; 1-04 chú thích bán gradient; 1-02 "bước học"; 1-09 "154 hàm cos và 2 cờ" (điều phối viên kiểm ghi chú dòng 216: 1+18+135=154, +2 = 156, khớp); 1-07. Lint trung vị 35. Hình 1-08, 1-04, 1-06 → người vẽ. |
| G5 hình mạch 1 vòng 3 (ae63…, ae1a…) | — | — | — | shared-parameter-effect-deck.svg bản riêng cho 1-08 (bản gốc giữ cho ghi chú, 2-03); anchor nhãn như 6-01; v-vs-q thêm v̂, chú giải "?". 1-08 đổi đường dẫn, alt; lint trung vị 35. |
| G5 chấm vòng 3 mạch 3 | run_review.sh | — | — | 8,5/8,5/8/8/8,5/8,5/9 (TB 8,14 → 8,43, +0,29, không tiêu chí +1) → đứng điểm lần 1; đổi chiến lược lấp chỗ hổng (ae35…). |
| G5 chấm vòng 3 mạch 4 | run_review.sh | — | — | 8,5/8,5/8/8,5/8,5/8/8,5 (+0,14) → đứng điểm lần 1; đổi chiến lược lấp chỗ hổng (a4e7…). |
| G5 sửa vòng 3 mạch 3 (ae35…) | — | — | — | lấp chỗ hổng: 3-03, 3-05, 3-06 (Aw=−15/17 → kiểm độ chính xác v4), 3-07 Φw=(w;2w), 3-08, 3-09 B xe đua. Lint 0 lỗi, trung vị 35. Không làm −7/3, hình phương sai (số chưa có), tách trang → chấp nhận. Elip chuẩn μ ở projected-bellman-l1 → người vẽ. |
| G5 chấm vòng 3 mạch 5 | run_review.sh | — | — | 8,5×6, 9,0 (+0,21) → đứng điểm lần 1; đổi chiến lược lấp chỗ hổng (a192…). |
| G5 hình projected-bellman-l1 elip μ (ae63…) | — | — | — | ba elip mức quanh v_π, elip ngoài tiếp xúc đường {w·x} tại MC (đúng: MC = Πv_π theo chuẩn μ); l2 chồng khớp. |
| G5 chấm vòng 3 (đủ) | run_review.sh (Claude CLI) | — | — | m6 8,5/8/8,5/9/8,5/8/8,5 (+0,14) → đứng điểm lần 1. Cả sáu mạch đứng điểm lần 1 → đổi chiến lược lấp chỗ hổng lời kể lại; vòng 4 là vòng cuối chu kỳ 2, đứng điểm lần 2 thì dừng. |
| G5 sửa vòng 3 mạch 2 (a38d…) | — | — | — | lấp chỗ hổng 2-03, 2-06, 2-07, 2-09–2-14 (κ trước, α=4κ/7: kiểm κ=7α/4, α=¼ → 7/16, khớp). Lint ≤ 40, trung vị 35; order 8/8. |
| G5 sửa vòng 3 mạch 4 (a4e7…) | — | — | — | lấp chỗ hổng: 4-09 "Sarsa là TD(0) trên chuỗi cặp", Aw=c đầy đủ; 4-10 trỏ hạng (1); 4-03→4-04 cầu nối; m định nghĩa. Gordon → ghi chú diễn giả (trần). Lint trung vị 35, 0 nghiêm trọng. Hình sarsa-consistency, flappy → người vẽ. |
| G5 hình mạch 4 vòng 3 (ae63…) | — | — | — | sarsa-consistency thêm điểm cố định TD, kết quả so, lưới μ, thừa số A11; 4-09 = 35. flappy "luật viết tay", chú thích hai nhãn 4+5 âm tiết (mỗi nhãn ≤ 5) → chấp nhận nếu lint sạch. |
| G5 sửa vòng 3 mạch 5–6 (a192…) | — | — | — | lấp chỗ hổng 5-01, 5-04–5-08, 5-11; 6-04 trả lời thẳng dự đoán/điều khiển, 6-03 lý do γ>½. Lint 0 nghiêm trọng, trung vị tệp 36. Hình: 6-04 parabol bỏ số (TB32: Tổng kết định tính; điều phối viên đã giao vẽ có số ở vòng 2, sai, sửa lại), 5-05 mũi tên vào ∅, 6-01 nhãn cạnh → người vẽ. Nhãn 5-04 đề nghị "Sarsa, cùng hành vi: không nhất quán" → bác bỏ (9 âm tiết; nhãn hiện tại đúng theo kiểm độ chính xác v3). |
| G5 ghép deck v4 | — | — | — | order 15/15; lint 0 chặn; DECKMED30 trung vị 36 > 35 (34 trang > 35) → bớt 2-09, 5-01, 4-02 (B, E, D); Playwright 72 trang sạch; footer 4-06, 6-04 sát 2–3 px; formula_overflow []. Đóng băng v4 → kiểm độ chính xác (ad2d…) song song. |
| G5 bớt chữ 2-09 (34), 4-02 (33), 5-01 (33) | — | — | — | v4b: trung vị deck 35 (đạt trần), lint 0 chặn, order 15/15, Playwright sạch, footer chỉ 6-04 (3 px), formula_overflow []. Chờ kiểm độ chính xác v4 rồi commit. |
| G5 kiểm lại độ chính xác v4 (ad2d…) | 0 | 0 | 0 | 4 | mọi số mới đúng (4-09 Aw=c nghiệm 743/729, −215/243), hình đúng; 5 phát hiện v3 giữ. Nhẹ: 2-07 lùi (7,60 trong đẳng thức); 2-10 "dự đoán tới −10"; 5-05 câu γ=½; 6-03 thiếu w_g(s) → B, E. |
| G5 sửa bốn lỗi nhẹ v4 (a38d, a192) | — | — | — | điều phối viên đọc diff v4b→v4c: 2-07 VE(0)−z²/Σ, 2-10 câu mới, 5-05, 6-03 w_g(s) → chấp nhận. Kiểm: order 15/15, lint 0 chặn, trung vị 35, Playwright sạch, footer 6-04 (3 px), formula_overflow []. Commit bản 4 (vòng 3). |
| G5 commit vòng 3 | — | — | — | 295d350 đã push. Chấm vòng 4 (--prev 3), vòng cuối chu kỳ 2. |
| G6 đồng bộ storyboard với deck (a623…) | general-purpose (tiếp tục) | opus | high | storyboard.md theo deck v4c (6-02↔6-03, 7 hình mới, 5-03 bỏ hình); chạy song song với chấm vòng 4 (tệp khác). |
| G6 đồng bộ storyboard (a623…) | — | — | — | 72 mục khớp deck v4c (tiêu đề, mặt trang, hình, câu hỏi, số đếm); 1-09 trước 1-08, 6-02/6-03, 7 hình mới; trung vị 35. Ghi chú diễn giả, §1.5, §1.7 chưa đồng bộ → chấp nhận (ghi chú diễn giả không thuộc storyboard; §1.5/§1.7 sửa sau vòng 4 nếu còn giờ). |
| G5 chấm vòng 4 mạch 1, 2 | run_review.sh | — | — | m1 8,5/8,5/9/9/8,5/8,5/9 (TB 8,5 → 8,71, +0,21, không tiêu chí +1) → đứng điểm lần 2, DỪNG mạch 1. m2 8,5×6, 9 (8,5 → 8,57, +0,07) → đứng điểm lần 2, DỪNG mạch 2. Đề xuất còn lại → tệp đề xuất tác giả (như Bài 06). |
| G5 chấm vòng 4 mạch 3 | run_review.sh | — | — | 8,5/8,5/8/8/8,5/8,5/9, y như vòng 3 (+0) → đứng điểm lần 2, DỪNG mạch 3. |
| G5 chấm vòng 4 mạch 4 | run_review.sh | — | — | 8,5/8,5/8/8,5/8,5/8,5/8,5 (8,36 → 8,43, +0,07) → đứng điểm lần 2, DỪNG mạch 4. |
| G5 chấm vòng 4 mạch 6 | run_review.sh | — | — | 8,5/8,5/8,5/9/8,5/8,5/8,5 (8,43 → 8,57, +0,14) → đứng điểm lần 2, DỪNG mạch 6. |
| G5 chấm vòng 4 mạch 5 | run_review.sh | — | — | y như vòng 3 (8,5×6, 9) → đứng điểm lần 2, DỪNG mạch 5. Cả sáu mạch dừng sau vòng 4; không mạch nào đủ 9. Sang G6. |
| G6 đóng bài | — | — | — | tệp đề xuất tác giả de-xuat-tac-gia-2026-12-31.md; xóa 9 SVG cũ không còn dùng (chỉ planning dẫn); xóa 5 tệp phần tạm; viewer ghi chú, bài tập: 0 katex-error, 0 hình lỗi. Liên kết "Mở phần" đúng (hashOneBasedIndex); thẻ index có sẵn. Bài 07 xong 10:2x, khoảng 8 giờ 45 phút. |
